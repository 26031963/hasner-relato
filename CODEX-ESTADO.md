# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 16:56** · publicado em **20/12/2026 16:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 16:56 · sessao 7df16084bbac · Q-VIVAS-LEITORES-SEM-JUIZ · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: refazer a medida da frota na j3b e certificar a volta | onde: app/chamados/services/janela_colab.py:74

## 1. Bloqueios 1 e 2 — curados

**Bloqueio 1.** O contraexemplo da reabertura administrativa está coberto.

- A reabertura do chamado pode ser recusada por premissa regularizada. Mesmo assim, o produtor cria a conversa sem destino explícito. `app/chamados/models.py:1452-1454`, `app/chamados/services/acoes_disputa.py:275-283`.
- A pergunta original mantém o chamado entre as candidatas de `q_vivas`. A conversa entra pelo container na segunda seleção e recebe a âncora de `chamado_que_lista`. `app/chamados/services/janela_colab.py:74-94`.
- O C6 encontra a conversa viva e conserva o chamado, inclusive quando o limite de correções foi esgotado. O selo percorre o produtor administrativo real. `app/chamados/tests/test_c1_janela_colab.py:230-269`.

Toda pergunta do cartão de um chamado encerrado candidato participa da triagem, inclusive as que estão fora de `q_vivas`. A eleição e o recorte da disputa para correção também são compartilhados. `app/chamados/services/fio.py:330-349`, `app/chamados/services/janela_colab.py:86-103`, `app/chamados/models.py:2704-2706`.

Há uma conservação adicional deliberada no teste: uma pergunta viva de disputa fechada pode preservar o chamado, embora o fio do colaborador carregue as disputas abertas. Isso merece ser contado na medida da frota. `app/chamados/tests/test_c1_janela_colab.py:139-149`, `app/chamados/services/fio.py:323-334`.

**Bloqueio 2.** Curado nos três elos.

- Em 20/12/2026, a pergunta de 21/10 ainda encontra falta dentro da janela viva.
- Em 20/01/2027, o mesmo carimbo absolve a pergunta pela saída da janela viva.
- A correção passa a estar disponível porque recebe janeiro nos três elos até C6.

O teste congela dezembro e exige o resultado de janeiro. `app/chamados/juizes.py:649-687,783-798`, `app/chamados/services/janela_colab.py:103`, `app/chamados/models.py:2700-2706`, `app/chamados/services/fio.py:226-237`, `app/chamados/tests/test_c1_janela_colab.py:305-335`.

## 2. Bloqueio 3 — incompatibilidade da carga confirmada

Considere uma conversa sem resposta, nascida em 20/11, cuja competência foi posteriormente trancada, sem toque administrativo naquele dia.

| Julgamento | Resultado | Fundamento |
|---|---|---|
| Conversa pelo C6 avulso | Viva | `app/chamados/juizes.py:346-350,1111-1114,1678-1679` |
| Conversa pelo C6 com a carga | Morta | `app/chamados/services/carga_pergunta_viva.py:143-144`, `app/chamados/juizes.py:1605-1606` |
| Pergunta de fato daquele dia | Morta nas duas formas | `app/chamados/juizes.py:1092-1114`, `app/chamados/services/carga_pergunta_viva.py:143-144` |

O produtor grava precisamente o dia civil na conversa. O selo E1 existente confirma a distinção entre conversa e fato. `app/chamados/models.py:3443-3452`, `app/chamados/tests/test_e1_v9.py:421-432`.

**A incompatibilidade específica ainda não atinge os dois leitores de produção citados.**

| Leitor | Guarda existente |
|---|---|
| Calendário | Obtém as candidatas exclusivamente de `carga._perg`. `app/colaboradores/services/calendario.py:198-211` |
| Tarefa do dia | Constrói `_perg` com `conversa=False`. Tanto `candidatas` quanto `app` derivam desse conjunto. `app/chamados/services/tarefa_do_dia.py:576-585,643-684` |

Consequentemente, um erro atual nesses dois leitores causado pela tranca da conversa não foi demonstrado. Ocorrência de outras divergências entre julgamento carregado e avulso [nao verificado].

## 3. Custo — FILA 1

A parada D5 procede. Ela autoriza entregar D1 a D3 quando incorporar a carga exigiria alterar o resultado do juiz. `x_3_brief.md:24-26`.

### Consultas

Estimativa estática, com empresa carregada, uma competência destrancada e uma avaliação do queryset final.

| Caso | Consultas |
|---|---:|
| Sem candidata | 2 |
| Candidatas somente não encerradas | 2 |
| Encerrados que resolvem a triagem no degrau barato de vida | 5 |
| Encerrados mortos que exigem também eleição pelo destino | 7 |

Fundamento em `app/chamados/services/janela_colab.py:63-105`, `app/chamados/services/fio.py:137-182`, `app/chamados/juizes.py:1126-1151,1308-1332`.

O custo adicional por pergunta aparece quando falta resposta, falta veredito conclusivo da célula e o dia permanece dentro da janela viva, como no caso da entrada pendente do teste temporal. `app/chamados/tests/test_c1_janela_colab.py:312-327`, `app/chamados/juizes.py:1666-1674`.

- Quatro consultas adicionais num caso simples sem vínculo e sem histórico de batidas, considerando a célula da pergunta já carregada: ausência, célula para o vínculo, candidatos a vínculo e batidas. `app/escala/servico_jornada.py:41-66,349-365,401-405`, `app/ponto/turnos.py:3158-3193`.
- Com vínculo gerador diurno e histórico alcançado, o caminho comum passa por cinco consultas: ausência, vínculo pela célula, batidas, células do histórico e vínculos do histórico. `app/escala/servico_jornada.py:46-63,349-365,401-405`, `app/ponto/turnos.py:3158-3217`.
- A materialização pode repetir a classificação da falta e alcançar consultas adicionais de testemunhas. `app/chamados/juizes.py:789-798,806-831,883-891`.

A quantidade efetiva por pergunta na frota j3b [nao verificado].

A main já pagava esse tipo de custo na mesma tela. A API executava `consulta_do_app`, que consulta C6 por pergunta, e carregava os cartões separadamente. O PWA também consulta vida e disponibilidade de correção durante a montagem dos cartões. As novas instâncias carregadas pelo seletor não compartilham o memo por instância desses leitores. `app/api/views.py:989-1005,1151`, `app/chamados/services/pergunta_no_app.py:53-79`, `app/chamados/services/fio.py:539-541,601-602`, `app/chamados/juizes.py:956-977`.

**Juízo pelo PRINCÍPIO.** A frase aplicável é:

> Satisfeitos os demais portoes, a obra pousa com a lista do que falta.

`CLAUDE.md:170-171`.

O custo residual fica em FILA pela autorização expressa de D5. Dinheiro errado, alteração de competência exportada ou corrupção de dados provocados por esse custo [nao verificado]. `CLAUDE.md:162-171`, `x_3_brief.md:24-26`.

## 4. Portas do colaborador

| Ação | Veredito |
|---|---|
| Responder ou alterar resposta viva | Preservada dentro do universo da base, inclusive conversa pelo container. `app/chamados/services/janela_colab.py:86-94` |
| Responder pergunta morta | As portas já recusavam pelo C6. `app/chamados/views.py:1280-1287`, `app/api/views.py:2568-2575` |
| Solicitar correção e reabrir questionário | Preservada pelo mesmo juiz do cartão, eleição e limite de duas correções. `app/chamados/models.py:2700-2706,2775-2780` |
| Declarar horário ou não trabalho | Preservada nos estados `aberto` e `em_analise`, conservados entre as candidatas. `app/templates/chamados/partials/_card_atendimento.html:215-231,408-425` |
| Mensagem tardia | A porta continua acessível pelo detalhe do resolvido e pelo POST existente. `app/templates/chamados/detalhe_local.html:374-416`, `app/chamados/views.py:1087-1096` |
| Aceitar escala ou agenda | Ambas as portas já recusam `ENCERRADOS`. `app/chamados/services/acoes_chamado.py:89-94,132-137` |
| Anexar comprovante | O produtor normal conserva o chamado enquanto a ausência está aberta. `app/ponto/services/ausencia.py:986-1005,1014-1024` |

**Ressalva a incluir na medida da frota.** Um `ausencia_colab` encerrado, candidato, com ausência ainda aberta e sem documento, perderia o formulário do cartão se saísse da lista. A autorização de anexar depende do estado da ausência. A existência desse cruzamento na produção [nao verificado]. `app/templates/chamados/partials/_card_atendimento.html:67-74`, `app/api/views.py:1026-1040,3041-3047`.

Nenhuma perda de ação produzida pela j3b ficou demonstrada nos caminhos examinados.

## 5. Compatibilidade de `hoje`

Os chamadores anteriores conservam a chamada sem data explícita.

- Disponibilidade no cartão e na porta de reabertura. `app/chamados/services/fio.py:255-257`, `app/chamados/models.py:2725-2728`.
- Relatório, detalhe e montagem do fio. `app/chamados/relatorios_disputa.py:28`, `app/chamados/views.py:236`, `app/chamados/services/fio.py:602`.

`hoje=None` chega ao C6 com a semântica anterior, que resolve a data local quando precisa dela. O seletor fixa sua própria data uma vez e a compartilha entre vida e correção. `app/chamados/juizes.py:658-662,1719-1720`, `app/chamados/services/janela_colab.py:63,94,103`.

## 6. Eleição dentro do contexto da tranca

Confere. A eleição consulta disputas abertas, priorizando a própria do container e depois a aberta da pergunta de maior PK pelo destino. A propriedade `aberta` lê `fechada_em`. O contexto de tranca do C6 não interfere nessa eleição. `app/chamados/services/fio.py:137-182,260-276`, `app/chamados/models.py:2079-2080`.

O token de `TRANCA_DA_CONSULTA` é restaurado no `finally`, inclusive se a preparação, a eleição ou a correção levantar exceção. `app/chamados/juizes.py:1325-1332`.

Uma leitura concorrente durante alterações de estado em produção [nao verificado].

## 7. RED, mutantes e relógio

Os dezesseis mutantes aparecem vermelhos no placar fornecido. As mordidas abaixo conferem por inspeção das trocas propostas. `x_4_placar.txt:4-19`.

| Mutante | Mordida esperada em `test_c1_janela_colab.py` |
|---|---|
| M1 | Excluir encerrado morto, linha 133 |
| M2 | Preservar viva, linha 147 |
| M3 | Preservar aberto, linha 156 |
| M4 | Preservar corrigível, linha 169 |
| M5 | Respeitar limite, linha 172 |
| M6 | Dispensar C6 na janela, linha 194 |
| M7 | Igualdade de consultas, linha 228 |
| M8 | Entregar `hoje` ao C6, linha 149 |
| M9 | Eleição da própria aberta, linha 176 |
| M10 | Carregar pergunta validada adicional, linha 186 |
| M11 | Conversa ancorada preserva chamado, linha 266 |
| M12 | Conversa morta deixa sair, linha 289 |
| M13 | Correção recebe janeiro, linha 333 |
| M14 | Correção recebe janeiro, linha 333 |
| M15 | Correção recebe janeiro, linha 333 |
| M16 | Conversa isolada não amplia candidatas, linha 303 |

### FILA 2 — certificação dos REDs e da volta

- **RED main.** A exclusão do encerrado morto deve falhar pela seleção generosa da base. A prova da correção temporal tem um erro registrado, compatível com a assinatura antiga que não aceita `hoje=` na linha 335. O traceback efetivo [nao verificado]. `x_1_diff.patch`, `x_4_placar.txt:2`, `app/chamados/tests/test_c1_janela_colab.py:133,335`.
- **REDJ2.** Os dois testes que distinguem esta volta falham pelos nomes esperados. As mordidas são a inclusão da conversa na linha 266 e a correção em janeiro na linha 333. `x_4_placar.txt:3`, `app/chamados/tests/test_c1_janela_colab.py:266,333`.
- As trocas efetivamente executadas dos mutantes e as linhas exatas das falhas [nao verificado].

A j3 teve 21.088 testes com um vermelho, Ruff zero. A j3b teve 17 testes dirigidos verdes. `x_5_volta.txt:1-3`. [nao verificado]

A suíte completa verde no hash j3b [nao verificado]. Continua sendo condição do pouso pelo `CLAUDE.md:172`. [nao verificado]

### FILA 3 — alcance do selo estático do relógio

Os quatro testes acrescentados na j3 congelam o relógio. Os demais testes novos de vida passam `HOJE`, e os casos baratos de correção encerram o julgamento antes dos degraus temporais. `app/chamados/tests/test_c1_janela_colab.py:126-228,261-335`, `app/chamados/juizes.py:1619-1631`.

A retirada do arquivo da lista de exceções satisfaz mecanicamente o selo, pois seu scanner considera a presença de qualquer `freeze_time` suficiente para dispensar o arquivo inteiro. `app/core/tests/test_selo_teste_sem_relogio.py:28-35,72-74`.

Os testes antigos das linhas 58-81 continuam lendo o relógio real. Por exemplo, criar o chamado imediatamente antes da virada da competência e consultar a lista imediatamente depois pode mudar a asserção da linha 64. Essa fragilidade é anterior à j3b. `app/chamados/tests/test_c1_janela_colab.py:58-81`.

## 8. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Reutiliza C6, `ENCERRADOS`, âncora e eleição existentes. `app/chamados/services/janela_colab.py:56-60,79-103` |
| Derivação paralela | A âncora e a eleição são delegadas às autoridades existentes. `app/chamados/services/janela_colab.py:92,98-103` |
| Import circular | Imports novos dentro da função, como o import reverso existente. `app/chamados/services/janela_colab.py:54-61`, `app/chamados/services/fio.py:460-462` |
| Selo sem mordida | O teste de consultas morde a retirada do prefetch. A prova dos degraus caros ficou pendente pela D5, FILA 1. `app/chamados/tests/test_c1_janela_colab.py:196-228`, `x_4_placar.txt:10` |
| Órfão | Os métodos modificados possuem chamadores efetivos. A perda de porta da j2 foi curada. `app/chamados/services/janela_colab.py:94-103`, `app/chamados/services/fio.py:257,602` |
| Texto excedendo o código | Corrigida a identificação dos leitores. `api_disputa_perguntas` efetivamente lê `consulta_do_app`. `app/chamados/services/janela_colab.py:7-13`, `app/api/views.py:2454-2463` |

## 9. FILA 4 — medida da frota anterior à j3b

Os números precisam ser reconciliados.

| Medida | Quantidade |
|---|---:|
| Chamados identificados inicialmente | 774 |
| Encerrados entre esses chamados | 558 |
| Demais estados | 216 |
| Retirados na j1 | 613 |
| Diferença mínima a explicar | 55 |

`x_7_alcance.md`, seção A, `x_8_impacto.txt:1-2`.

Se o universo e a fotografia forem os mesmos, 613 retiradas são incompatíveis com o máximo inicial de 558 encerrados. A identificação dos conjuntos e a igualdade das fotografias [nao verificado].

**Refazer antes do pouso, sobre a mesma fotografia e o mesmo `hoje`, comparando main e j3b.** Contar: [nao verificado]

1. Chamados e colaboradores por estado, candidatas com destino explícito e IDs que entram ou saem. `app/chamados/services/janela_colab.py:63-82`.
2. Encerrados conservados por C6, incluindo os preservados exclusivamente pela conversa do container e os de disputa fechada. `app/chamados/services/janela_colab.py:86-94`.
3. Encerrados conservados por correção e respectiva disputa eleita. `app/chamados/services/janela_colab.py:95-103`.
4. Nos retirados, possíveis ações restantes, incluindo o cruzamento de ausência aberta sem documento. `app/chamados/models.py:2700-2706`, `app/api/views.py:1034-1040`.
5. Consultas e latência p50, p95 e máximo, tanto do seletor como das quatro portas completas. Contar separadamente as perguntas que atingem falta e materialização. `app/api/views.py:989-1005`, `app/chamados/services/fio.py:462-473`, `app/chamados/views.py:233-240`, `app/chamados/views_arquivar.py:207-220`, `app/chamados/juizes.py:1666-1687`.

O custo reportado da j1 já mostra p95 de 20 para 111 ms e de 2 para 20 consultas, inclusive colaboradores cuja lista permaneceu do mesmo tamanho. `x_8_impacto.txt:3-5`. O custo correspondente da j3b [nao verificado].

**Veredito:** cura funcional de D1 a D3 confirmada. D5 justifica a parada da integração da carga. Restam as quatro filas descritas, com nova medida da frota e certificação da suíte antes do pouso. `app/chamados/services/janela_colab.py:74-105`, `x_3_brief.md:21-26`, `CLAUDE.md:162-174`.

Correspondência Git do hash da cópia [nao verificado]. A verificação foi realizada somente por leitura.

## 20/12 16:56 · sessao 0fb8bb703bbb · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar a inversão Justificativa × Colaborador e conferir as cascatas de CelulaDia | onde: app/ponto/services/regularizacao.py:87–116 e app/ponto/services/justificativa.py:71–132

## MAPA-TRAVAS — chamados e API

**Resultado parcial da LEITURA.** Existe uma ordem explícita para as quatro entidades do atendimento. As portas examinadas também alcançam outras ordens de aquisição, inclusive uma inversão entre duas portas da API. A existência de uma ordem global abrangendo todas as entidades permanece [nao verificado].

### Referências comuns à tabela

| Entidade | Aquisição identificada |
|---|---|
| Colaborador (C) | `select_for_update(no_key=True)`, por PK crescente. `app/chamados/models.py:3304` |
| DisputaSupervisao (D) | `select_for_update`, por PK crescente. `app/chamados/models.py:3313–3316` |
| ChamadoColaborador (Ch) | `select_for_update`, por PK crescente. `app/chamados/models.py:3329–3332` |
| PerguntaDisputa (P) | `select_for_update(of=('self',))`, por PK crescente. `app/chamados/models.py:3336–3339` |
| Empresa | `select_for_update(no_key=True)`. `app/folha/export.py:611–618` |
| Guarda de C | `exigir_colaboradores_travados` confere o registro da transação corrente e levanta exceção se faltar algum dono. `app/chamados/services/trava_do_colaborador.py:92–100` |
| Releitura de C | `donos_relidos_sob_a_trava` exige a guarda e consulta Colaborador com Empresa. `app/chamados/services/trava_do_colaborador.py:103–123,135–151` |

Nas sequências abaixo, C, D, Ch e P remetem às aquisições acima. A abreviatura FK identifica a relação declarada pelo modelo. O instante efetivo de aquisição das travas implícitas dessas FKs depende das constraints instaladas no banco [nao verificado].

## 1. Tabela das portas de chamados

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `abrir_chamado` (`app/chamados/views.py:147`) | C → INSERT Ch. FK para C e CelulaDia, `models.py:52,64,1164,1196`. Ramo DP também trava C em `services/abertura.py:166` | `models.py:1156`; ramo DP `services/abertura.py:159` | Parcial. Situação relida pela recusa de nascimento. Empresa e Posto usados no contexto da instância recebida, `services/abertura.py:61–62,190–192` | Push e GLPI depois do nascimento local, `services/abertura.py:71–118,209–211` | `recusa_nascimento`, `services/trilha_reabertura.py:8–26` | Pessoa |
| `adicionar_followup` (`views.py:304`) | Escrita no GLPI, `views.py:333–334` | [nao verificado] | Não. Autorização consultada em `views.py:315–320` | Chamada direta ao GLPI, `views.py:333–334` | Autorização da view, `views.py:311–320` | Pessoa |
| `detalhe_chamado_local` (`views.py:389`) | Despacha validação, recusa, correção, regularização, declaração e ações de chamado, `views.py:458–560`. Na validação, C → D → Ch → P, `services/materializacao.py:2353–2354` | `services/validacao.py:756` para validação. Demais ramos [nao verificado] | Parcial. Validação relê pergunta e resposta, `services/validacao.py:760–804` | Mensal agendado, `services/validacao.py:818–825`. Demais efeitos [nao verificado] | Guarda de C na decisão, `models.py:5329` | Pessoa |
| `fio_colaborador` (`views.py:694`) | Despacho para `processar_post_fio`, `views.py:704`. Aquisições de C e C → Ch identificadas em `services/fio.py:874,1045`. Sequência por ramo [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `modal_fio_colaborador` (`views.py:907`) | Mesmo despacho `processar_post_fio`, `views.py:991`; demais ramos [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `abrir_chamado_rapido` (`views.py:999`) | Abertura e nota, `views.py:1024–1026`. Caminho completo [nao verificado] | [nao verificado] | [nao verificado] | Push, `views.py:1029`; momento [nao verificado] | [nao verificado] | Pessoa | [nao verificado]
| `atribuir_chamado` (`views.py:1049`) | C → Ch → UPDATE responsável, `services/vinculos.py:131–135`, `models.py:529–540` | `services/vinculos.py:131` | Não. Compara o responsável anterior antes do atomic, `services/vinculos.py:129` | Nota chamada pela view, `views.py:1059`; sequência restante [nao verificado] | Trava de campo `models.py:540`; recusa de área `views.py:1055` | Pessoa |
| `responder_chamado_colaborador` (`views.py:1082`) | Followup e ramos de declaração de hora/ausência, `views.py:1106,1130,1144`. Cascata [nao verificado] | [nao verificado] | [nao verificado] | Push, `views.py:1111,1135,1147`; momento [nao verificado] | [nao verificado] | Pessoa | [nao verificado]
| `marcar_lido_colaborador` (`views.py:1169`) | UPDATE Followup, `services/nota.py:126–133`; chamada candidata `views.py:1175` | UPDATE próprio | Não. Predicado de nota ainda não lida no UPDATE, `services/nota.py:132` | [nao verificado] | Idempotência pelo predicado do UPDATE | Pessoa |
| `marcar_lidos_colaborador` (`views.py:1180`) | UPDATE Followup, `services/nota.py:126–133`; chamada candidata `views.py:1190` | UPDATE próprio | Não. Predicado de nota ainda não lida | [nao verificado] | Predicado `services/nota.py:132` | Pessoa |
| `responder_pergunta_disputa` (`views.py:1269`) | C → Ch (pai e destino) → escrita de P/DecisaoPergunta, `services/disputa_emissao.py:1657–1670`, `models.py:5329–5335`. Materialização posterior [nao verificado] | `services/disputa_emissao.py:1654` | Sim para situação, pergunta, tipo e opções. `services/disputa_emissao.py:1658–1690` | Cascata de materialização [nao verificado] | `exigir_colaboradores_travados`, `dono_desligado_sob_trava`, `services/disputa_emissao.py:1658,1671` | Pessoa |
| `conferir_data_pergunta` (`views.py:1328`) | C → UPDATE P, `services/validacao.py:1101,1115` | `services/validacao.py:1100` | Parcial. Relê P e divergência da data, `services/validacao.py:1102–1112` | Auditoria dentro do atomic, `services/validacao.py:1116–1121` | Encerramento por desligamento e divergência, `services/validacao.py:1105–1112` | Pessoa |
| `solicitar_correcao_disputa` (`views.py:1357`) | Serviço/modelo de reabertura não seguido integralmente [nao verificado] | [nao verificado] | [nao verificado] | Push e nota, `views.py:1397,1408` | [nao verificado] | Pessoa | [nao verificado]
| `reabrir_disputa_supervisao` (`views.py:1419`) | C → D → Ch, `services/acoes_disputa.py:111`; depois reabertura de perguntas, `views.py:1484`, `services/disputa_emissao.py:1851–1852` | `views.py:1475` | Parcial. Relê disputa eleita, dono e quantidade de respostas, `services/acoes_disputa.py:112–117`, `views.py:1479–1484` | Nota e push depois do atomic, `views.py:1503–1518`. Ramo de recobrança chamado dentro dele, `views.py:1492–1494` | Conferência de disputa anunciada e conjunto corrigível. Exigência de C na reabertura | Pessoa |
| `ir_para_ausencia` (`views.py:1560`) | Possível escrita de nota, `views.py:1581`; restante [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `arquivar_chamado` (`views_arquivar.py:26`) | Em autocommit, UPDATE Ch → INSERT Followup, `services/arquivo.py:170–173`, `models.py:538–540`, `services/nota.py:103` | Sem atomic explícito abrangendo a operação na view, `views_arquivar.py:26–50` | Não. Usa Ch recebido, `services/arquivo.py:161–172` | Trilha e nota, `services/arquivo.py:173`, `views_arquivar.py:46–49` | Recusa de área e idempotência. Trava C condicional a atomic | Pessoa |
| `desarquivar_chamado` (`views_arquivar.py:56`) | C de todo o fecho → D → Ch → P, `services/disputa_emissao.py:1114–1129`; UPDATE Ch, `services/arquivo.py:209–210` | `views_arquivar.py:54` | Sim para dono e situação, `models.py:1565–1567` | Nota dentro do atomic, `views_arquivar.py:99–100` | `donos_relidos_sob_a_trava`, conferência de crescimento do fecho | Pessoa |
| `arquivar_lote` (`views_arquivar.py:105`) | **C1 → Ch1 → C2 → Ch2 → ...** quando alcança colaboradores diferentes. Travas por item, `views_arquivar.py:146–159`, `services/arquivo.py:170`, `models.py:540` | Um atomic para todo o lote, `views_arquivar.py:146` | Não para eleição do verbo e filtros iniciais, calculados antes, `views_arquivar.py:127–139` | Trilha dentro do atomic, `services/arquivo.py:173` | Permissão por chamado, `views_arquivar.py:149`; ausência de conferência do conjunto de donos no topo | Pessoa |
| `cobrar_chamado` (`views_cobrar.py:24`) | INSERT Followup, FK Ch, `services/nota.py:103–107`, `models.py:1894`; possível limpeza de token C pelo caminho FCM, `fcm_utils.py:30–42` | Savepoint da nota quando há chave, `services/nota.py:106` | Não. Consulta cobrança anterior antes do envio, `views_cobrar.py:34–44` | Push direto antes da nota, `views_cobrar.py:44–56` | Throttle por consulta, `views_cobrar.py:36–43` | Pessoa |
| `cobrar_massa` (`views_cobrar.py:61`) | Por item, mesmo caminho de push e Followup, `views_cobrar.py:116–133` | Atomic da nota, `services/nota.py:106` | Não. Monta seleção antes dos envios, `views_cobrar.py:77–97` | Push direto, `views_cobrar.py:123–129` | Área, folha e throttle, `views_cobrar.py:91–97,117–121` | Pessoa |
| `cobrar_dia_view` (`views_cobrar.py:326`) | Delega a `cobrar_dia`, `views_cobrar.py:332`, `services/cobrar_dia.py:16`; travas [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `validar_inline` (`views_cobrar.py:145`) | C → D → Ch → P, `views_cobrar.py:218`, `services/materializacao.py:2353–2354` | Por pergunta, `views_cobrar.py:214` | Parcial. Reexecuta seleção da disputa e da pergunta; validação relê P, `views_cobrar.py:222–223`, `services/validacao.py:760` | Mensal agendado, `services/validacao.py:818–825` | Conferência de disputa/cartão e C na decisão, `models.py:5329` | Pessoa |
| `validar_lote` (`views_cobrar.py:250`) | C → D → Ch → P por item, `services/validacao.py:1199,1208`, `services/materializacao.py:2353–2354` | Por item, `services/validacao.py:1196` | Parcial. Relê resposta validada e classe A, `services/validacao.py:1200–1207` | Mensal agendado, `services/validacao.py:818–825` | Guarda da classe A e registro de C | Pessoa |
| `validar_lote_tela` (`views_cobrar.py:396`) | Mesmo serviço `validar_lote_classe_a`, `views_cobrar.py:403` | `services/validacao.py:1196` | Parcial, `services/validacao.py:1200–1207` | Mesmo caminho da validação, `services/validacao.py:818–825` | Mesma guarda do lote | Pessoa |
| `encerrar_disputa_admin` (`views_disputa_admin.py:63`) | Chama `admin_encerra`, `views_disputa_admin.py:77`, `models.py:2410`; aquisição completa [nao verificado] | [nao verificado] | [nao verificado] | Auditoria após retorno, `views_disputa_admin.py:88–100` | Admin e `RecusaDaPorta`, `views_disputa_admin.py:64,78` | Pessoa |
| `regularizacao_criar` (`views_regularizacao.py:42`) | C → INSERT Ch → INSERT RegularizacaoExterna, `services/regularizacao_ext.py:321,240,252`. FKs C e Ch, `models.py:5473,5493` | `services/regularizacao_ext.py:320,239` | Parcial. Situação e dedup relidos; nome vem do objeto recebido, `services/regularizacao_ext.py:322–327,246–247` | [nao verificado] | `recusa_nascimento` | Pessoa |
| `regularizacao_add_item` (`views_regularizacao.py:78`) | `get_or_create` de RegularizacaoItemBatida, `services/regularizacao_ext.py:337–339`, FK regularização e batidas, `models.py:5524,5534,5538,5547` | Atomic interno do nascimento [nao verificado] | Não no serviço, `services/regularizacao_ext.py:334–340` | [nao verificado] | Dedup pelo `get_or_create` | Pessoa |
| `regularizacao_del_item` (`views_regularizacao.py:141`) | DELETE item, `services/regularizacao_ext.py:347` | [nao verificado] | Não no serviço, `services/regularizacao_ext.py:343–348` | [nao verificado] | Teste de PK | Pessoa |
| `regularizacao_enviar` (`views_regularizacao.py:158`) | UPDATE RegularizacaoExterna, se necessário, `services/regularizacao_ext.py:353–355` | Sem atomic explícito no serviço | Não. Status da instância recebida | Push chamado em `views_regularizacao.py:174,181` | Comparação de status | Pessoa |
| `regularizacao_colab_responder` (`views_regularizacao.py:192`) | Confirmação: UPDATE RegularizacaoExterna; depois C do fecho → D → Ch → P → batidas/itens → UPDATE regularização, `services/regularizacao_ext.py:364–368,104–127,192–209`. Recusa: UPDATE regularização → Followup, `services/regularizacao_ext.py:268–277` | Materialização `services/regularizacao_ext.py:104`; confirmação anterior | Parcial. Disputa aberta relida; status inicial da regularização recebido da borda | Nota e transição dentro da materialização, `services/regularizacao_ext.py:205–209`; push da view `views_regularizacao.py:212` | Conferência do conjunto de donos e disputa aberta, `services/regularizacao_ext.py:111–125` | Pessoa |

## 2. Tabela das portas da API

`app/api/urls.py:59–106` e `app/api/urls_core.py:8–19` declaram dois conjuntos de rotas. A configuração efetivamente utilizada em produção permanece [nao verificado].

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `views.api_bater_ponto` (`app/api/views.py:394`) | INSERT Batida, `app/ponto/registro_batida.py:223`. Signal alcança cartório, `app/ponto/signals.py:168–171`. Cartório toma Empresa → C ou adia a lavra condicionada, `cartorio.py:1064–1102,2444–2470`. Depois, chamados e disputas em C → D → Ch, `views.py:709,756–759`, `disputa_emissao.py:704–715`. Foto opcional C → Batida, `registro_batida.py:347–348` | Atomic dos atos posteriores. Mensal `fechamento.py:2322` | Parcial. Mensal relê Empresa/C, `fechamento.py:2324–2328`; anomalia vem das leituras da API, `views.py:700–717` | Mensal por `on_commit`, `fechamento.py:2282–2284`; emissão chama push dentro do atomic, `disputa_emissao.py:718,779–782` | Dedup e colisão na gravação, `registro_batida.py:186–220`. Guarda de nascimento nos chamados | Pessoa |
| `views_core.api_bater_ponto` (`app/api/views_core.py:378`) | Mesmo núcleo `registrar_batida`, `views_core.py:648`; emissão `views_core.py:698,745–748`; foto `views_core.py:752–754`. Sequência adicional de entrada sincronizada `views_core.py:772` [nao verificado] | Mesmos serviços acima | Parcial, pelos mesmos serviços | Mesmo agendamento mensal, `registro_batida.py:267–277`, `fechamento.py:2284` | Mesmas guardas do núcleo | Pessoa |
| `views.api_upload_foto` (`views.py:828`) | C → Batida → UPDATE, atomic separado. Depois FotoBatida `update_or_create`. Depois C → decisão automática; C → D → Ch → P na validação. `registro_batida.py:346–380,464–468`, `api/foto_recebida.py:75–96` | `registro_batida.py:346`; `api/foto_recebida.py:75,92`; `validacao.py:756` | Sim para seleção da foto/pergunta nas duas transações, `api/foto_recebida.py:64–77,93–95` | Arquivo da selfie gravado pelo save dentro do atomic. Materialização e fechamento posterior, `api/foto_recebida.py:121–132` | Releitura da seleção, guarda da validação | Pessoa |
| `views_core.api_upload_foto` (`views_core.py:807`) | Mesmo caminho, `views_core.py:819,828–830` | Mesmos atomics da porta anterior | Sim para seleção, `api/foto_recebida.py:64–95` | Mesmos efeitos | Mesmas guardas | Pessoa |
| `views.api_chamados_v2` (`views.py:954`) | Caminho de nota/resposta, `views.py:971,1015,1054`. Travas completas [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `views.api_abrir_chamado` (`views.py:2042`) | C → INSERT Ch → INSERT Followup, `models.py:1164,1196`, `views.py:2105–2106` | `models.py:1156`; nota conforme `services/nota.py:103–107` | Parcial. Situação relida pelo nascimento; Empresa usada posteriormente no push vem de `colab`, `views.py:2113` | Push após retorno da criação, `views.py:2108–2120` | `recusa_nascimento`, `models.py:1165` | Pessoa |
| `views.api_ausencias` (`views.py:1657`) | Empresa → C → Ausencia existente/INSERT nova, `ausencia.py:115–125,499–509,541,732`. Signal de Ausencia alcança cartório, `ponto/signals.py:179–183`. Depois, outro ato C → Ch, `views.py:1827`, `ausencia.py:986`, `models.py:998–1001` | `ausencia.py:499`; anexo complementar `ausencia.py:376`; nascimento do chamado `models.py:998` | Parcial. Empresa escolhida da instância recebida, `ausencia.py:503`; fato de ausência consultado sob trava, `ausencia.py:541–550` | Storage dentro do ato com limpeza em falha, `ausencia.py:510–514,714–735`. Push DP depois do chamado, `ausencia.py:1007–1010` | Sobreposição, dedup e admissão. Usa registro de C/Empresa para evitar inversão | Pessoa |
| `views.api_ausencia_documento` (`views.py:3023`) | Empresa → C → Ausencia → UPDATE documento/estado, `ausencia.py:135–140,376–377,1223–1236`. Depois escreve contexto, texto e nota Ch, `views.py:3086–3097` | `ausencia.py:376` | Parcial. Relê ausência e status sob trava, `ausencia.py:140,1224`; Empresa inicial vem da instância, `ausencia.py:136` | Storage no atomic, `ausencia.py:1229–1230`; atualização do chamado depois do anexo | Guarda de ausência aberta e vedação de férias derivadas | Pessoa |
| `views.api_justificativas` (`views.py:1914`) | **C → D → Ch → Justificativa** existente com `select_for_update`, ou INSERT, `justificativa.py:72,132,168`. Depois vincula Ch à justificativa, `justificativa.py:178–183` | `justificativa.py:71` | Parcial. Relê situação pelo nascimento e elegibilidade do turno/cobrança, `justificativa.py:73–91`; Justificativa pendente sob lock | [nao verificado] | `recusa_nascimento`; guardas de origem e entrada, `justificativa.py:139–153` | Pessoa |
| `views.api_regularizar_turno` (`views.py:2783`) | **Justificativa INSERT/UPDATE → Empresa → C → Ausencia**, no ramo com dias intermediários. `regularizacao.py:87–116`, `ausencia.py:115–125,503,541`. Depois chamados em análise, `regularizacao.py:134–139`. Cascata de signals anterior à ausência pode adquirir travas adicionais [nao verificado] | `regularizacao.py:87` abrangendo o ato | Não para eleição do turno órfão, `regularizacao.py:52–66` | Nota e auditoria dentro do atomic, `regularizacao.py:136–152` | Validação anterior à transação; guardas das ausências delegadas | Pessoa |
| `views_core.api_regularizar_turno` (`views_core.py:1118`) | Mesmo candidato a caminho inverso pelo serviço importado em `views_core.py:1134`; chamada integral [nao verificado] | Serviço `regularizacao.py:87` | [nao verificado] para a borda | [nao verificado] | [nao verificado] | Pessoa |
| `views.api_disputa_responder` (`views.py:2540`) | C → Ch → escrita P/DecisaoPergunta no núcleo de resposta, `disputa_emissao.py:1654–1670`, `models.py:5329–5335` | `disputa_emissao.py:1654` | Sim para pergunta, situação, tipo e opções, `disputa_emissao.py:1661–1690` | Materialização e demais efeitos [nao verificado] | `_exigir`, guarda de vitalidade e de desligamento | Pessoa |
| `views.api_solicitar_correcao_disputa` (`views.py:2628`) | Modelo de disputa chamado pela borda. Caminho completo [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `views.api_regularizacao_responder` (`views.py:2943`) | Importa confirmação/materialização e recusa, `views.py:2946–2947`, caminho descrito na regularização web, `regularizacao_ext.py:265–278,359–368,104–209` | Materializador `regularizacao_ext.py:104` | Parcial | [nao verificado] para efeitos específicos da API | Conferência de donos e disputa aberta no materializador | Pessoa |
| `views_core.api_regularizacao_responder` (`views_core.py:1278`) | Mesmo serviço `confirmar_e_materializar`, `views_core.py:1282` | `regularizacao_ext.py:104` | Parcial | [nao verificado] | Mesma guarda do materializador | Pessoa |
| `views.api_registrar_fcm` (`views.py:2377`) | UPDATE C dos antigos donos do token, depois UPDATE C do solicitante, `views.py:2395–2399`, `colaboradores/fcm.py:49–62`, `colaboradores/services/colaborador.py:173,136` | Sem atomic comum explícito, `views.py:2395–2401`; escritor sem `situacao` usa `nullcontext`, `colaborador.py:105–107,130` | Não | Auditoria da retirada do token, `colaborador

[truncado em 20000 de 40720 caracteres]

## 20/12 16:56 · sessao 6affbb3abb45 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: concluir o mapa das travas transitivas e conferir os ciclos Colaborador × VinculoEscala e Colaborador × CelulaDia | onde: app/colaboradores/services/vinculo.py:244,313,425 e app/colaboradores/services/desligamento.py:158,232

## 1. Mapa de travas

**Existe inversão de ordem entre o desligamento e o vínculo com aceite.** O desligamento trava primeiro o Colaborador. O executor do vínculo pode escrever vínculos e células antes de adquirir explicitamente a trava do Colaborador no aceite. `app/colaboradores/services/desligamento.py:156–184,230–232`, `app/colaboradores/services/vinculo.py:198–244,313–329,358–366,411–425`.

### Convenções da tabela

Os caminhos abaixo são relativos a `app/`. As referências abreviadas conservam o arquivo e a linha.

| Sigla | Entidade ou operação |
|---|---|
| C | Colaborador |
| V | VinculoEscala, implementado como EscalaColaborador |
| CD | CelulaDia |
| E | Empresa |
| P | Posto |
| A | Ausencia |
| F | FechamentoMensal |
| D, Ch, Q | DisputaSupervisao, ChamadoColaborador, PerguntaDisputa |
| CP | ContadorPauta |
| SFU | `select_for_update()` |
| U | Escrita de linha por `UPDATE` ou `save()` |
| NV | [nao verificado] |

As sequências seguintes são reutilizadas na tabela, com as respectivas linhas de aquisição.

| Referência | Ordem comprovada |
|---|---|
| **T1** | C por PK crescente, SFU `no_key=True`. `chamados/models.py:3301–3306`. |
| **T2** | C → D → Ch → Q, quando solicitados pelo chamador. `chamados/models.py:3304,3315,3331,3338`. |
| **T3** | E, SFU `no_key=True` → C, quando há cobrança viva no intervalo da regeneração → CD por INSERT/UPDATE. `folha/export.py:612–618`, `ponto/portas/celula.py:267–282,345–356`. |
| **T4** | CD futura, SFU por `(colaborador_id,data)` → regeneração e respectivas escritas. `ponto/services/cadastro_futuro.py:30–33,52–67`. |
| **T5** | V por PK, SFU → CD referenciando a geradora, SFU → exclusão/restauração de V. `colaboradores/services/vinculo.py:1053–1068,1168–1174`. |
| **T6** | CP do DP, SFU → advisory locks das âncoras ordenadas → escrita de Pauta, quando a transição produz recusas ancoradas. `chamados/services/fecho_runtime.py:86–92,118–142`, `pautas/services.py:373–376`. |
| **T7** | Na gravação de Colaborador sem matrícula Hasner, C da maior matrícula, pela T1, seguido de releitura da maior matrícula e `super().save()`. `colaboradores/models.py:427–439`. |

Há FKs de C para E e P, de V para C e P, de CD para C e V. Inserções e mudanças dessas referências podem demandar trava no pai. O momento efetivo e o modo das verificações das constraints nesta instalação são [nao verificado]. `colaboradores/models.py:321–322`, `escala/models.py:1008–1010,1839–1854`.

A compatibilidade entre `FOR NO KEY UPDATE` de P e `KEY SHARE` da FK é explicitamente considerada pela porta de feriado. `colaboradores/services/feriado_do_posto.py:321–324`.

### 1.1. Serviços públicos de Colaborador

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `gravar` | Com situação, T1 → C U. Sem situação, C U. T7 condicional antes do save. `colaboradores/services/colaborador.py:126–136`, `colaboradores/models.py:427–439` | `colaborador.py:131` condicional | Parcial. Situação gravada, quando a guarda precisa consultá-la. `:55–69,130–133` | Signals do save, cadeia completa NV | Campos permitidos e `DesligadoSemReadmissao`, `:110–115,133` | Pessoa/sistema |
| `salvar_campos` | Com situação, T1 → C U. Demais campos, C U. T7 condicional. `colaboradores/services/colaborador.py:140–148` | `:145` condicional | Parcial, apenas situação. `:144–148` | Signals NV | Campos e situação, `:143–147` | Pessoa/sistema |
| `salvar_inteiro` | T1 → eventual T7 → C U completo. `colaboradores/services/colaborador.py:158–160`, `colaboradores/models.py:427–439` | `colaborador.py:158` | Parcial. Consulta situação, grava objeto inteiro. `:159–160` | Signals NV | `DesligadoSemReadmissao`, `:84–91` | Pessoa/sistema |
| `atualizar_em_lote` | Sem situação, C U em lote. Com situação, T1 do conjunto → C U. `colaboradores/services/colaborador.py:172–181` | `:174`, com situação | Parcial. Situação do conjunto delimitado pelos PKs. `:177–181` | UPDATE sem signal, `:165` | Campos, proibição de posto e guarda de situação, `:169–180` | Pessoa/sistema |
| `salvar_reativacao` | T1 → eventual T7 → C U completo. `colaboradores/services/colaborador.py:193–200` | `:193` | Parcial. Confere desligamento gravado e destino ativo. `:195–200` | Signals NV | `DesligadoSemReadmissao`, `:196–199` | Pessoa |
| `criar_colaborador` | T7 → INSERT C → possíveis FKs E/P. `colaboradores/services/colaborador.py:206`, `colaboradores/models.py:321–322,427–439` | Model `:429`, atomic externo depende do chamador | Parcial. Relê maior matrícula. `models.py:437` | Signals NV | Nenhuma guarda de ordem da porta comprovada, `colaborador.py:204–206` | Pessoa/comando |
| `conferir_situacao_antes_do_ato` | T1, sem escrita própria. `colaboradores/services/colaborador.py:90–102` | Exige atomic do chamador, `:100` | Sim, quanto à situação que pode ser escrita. `:55–69,91` | Nenhum próprio, `:102` | Atomic e situação | Pessoa |

`colaborador_em_memoria` apenas instancia um objeto, sem escrita. `colaboradores/services/colaborador.py:209–212`.

### 1.2. Serviços públicos de VinculoEscala

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `executar_vinculo`, direto | V U de anteriores → T4 → V U de sobrepostos → T4 → V U de posteriores → V U/INSERT → regenerações T3/T4 condicionais. `colaboradores/services/vinculo.py:244–287,313–329,358–366,669,690,827` | `:198,226` | Não. Recebe veredito e objetos anteriores à trava. `:209–218,297–328` | Signals, histórico, auditoria e pós-vínculo dentro do atomic externo. `:313,339–409` | Validação de vigência e guardas das células. Guarda C no começo, ausente. | Pessoa/comando |
| `executar_vinculo`, aceite | Sequência anterior → T1 → fechamento de chamados → eventual T6 → criação Ch. `colaboradores/services/vinculo.py:411–457`, `chamados/models.py:1164,1196` | `vinculo.py:198,416` | Parcial. C relido somente no estágio de aceite. `:425` | Push em `on_commit`, `:460–465` | `donos_relidos_sob_a_trava` e veto desligado, `:53–61` | Pessoa |
| `trocar_calendario_de_folga` | V U → V SFU → CD SFU → T4. `colaboradores/services/vinculo.py:488–493`, `escala/folgas.py:667–690` | `vinculo.py:488`, `folgas.py:667` | Não quanto ao calendário anterior. `vinculo.py:487`, `folgas.py:668,675` | Foto e auditoria dentro do atomic, `vinculo.py:493–499` | Comparação de calendário, `:491` | Pessoa |
| `fechar_vigencia` | V U em lote → T4. `colaboradores/services/vinculo.py:669,687–692` | `:668` | Parcial. O UPDATE repete o filtro de vigência, a foto anterior é obtida antes. `:650,666–669` | Auditoria e suplemento futuro dentro, `:674–692` | `data_inicio__lte=data_fim` no UPDATE | Pessoa/comando/sistema |
| `reabrir_vigencia_impossivel` | V U → T4. `colaboradores/services/vinculo.py:758,777–780` | `:757` | Não, valida o objeto anterior ao UPDATE. `:739–758` | Auditoria, histórico e regeneração dentro, `:759–780` | Vigência impossível, motivo, validade do novo fim, `:734–756` | Comando |
| `absorver_vigencias_posteriores` | V U por conjunto de PKs, ordem SQL NV. `colaboradores/services/vinculo.py:822–827` | `:826` | Não. Seleciona candidatos antes e atualiza por PK. `:816–827` | Auditoria e histórico dentro, `:832–848` | Filtros anteriores ao UPDATE | Pessoa/comando |
| `encerrar_vinculo` | V U → signals de vigência → T3/T4. `colaboradores/services/vinculo.py:873`, `escala/signals.py:56–83` | `vinculo.py:870` | Não, valida vigência antes. `:863–869` | Regeneração e trilha síncronas, `:873–879`, `signals.py:69–83` | `validar_vigencia` | Pessoa/comando |
| `fechar_vinculos_ativos` | V U → T4, pela `fechar_vigencia`. `colaboradores/services/vinculo.py:890–893,669,690` | `:668` ou atomic externo | Parcial, tal como `fechar_vigencia` | Suplemento futuro e auditoria, `:670–692` | Filtro de vigência | Desligamento |
| `marcar_trabalha_em_feriado` | V U → T3 condicional → CD U/INSERT → T4. `colaboradores/services/vinculo.py:930,943–952` | `:896` | Não. Usa EC recebida, chave e empresa da instância. `:926–939` | Auditoria e regeneração dentro, `:931–952` | Comparação do valor e relógio, `:924–927` | Pessoa/comando |
| `reavaliar_pela_troca_de_municipio` | Por vínculo, T3 condicional → T4. `colaboradores/services/vinculo.py:989–998` | Portas de célula, `ponto/portas/celula.py:267`, `ponto/services/cadastro_futuro.py:52` | Não quanto ao cadastro dos vínculos usados na regeneração, `vinculo.py:989–998` | Regenerações, `recalculo=False` | Cobertura de vigência e guardas de célula, `:991–998` | Pessoa/comando |
| `criar_trecho_retroativo` | INSERT V com FKs C/P. `colaboradores/services/vinculo.py:1005–1009` | Sem atomic próprio explícito | Não | Signals de criação, extensão NV | `validar_vigencia`, `:1004` | Comando |
| `corrigir_vinculo_retroativo` | V U → signals T3/T4 condicionais. `colaboradores/services/vinculo.py:1014–1018`, `escala/signals.py:73–83,125–134` | Sem atomic próprio explícito | Não | Signals síncronos | `validar_vigencia` | Comando |
| `invalidar_ancoras_incoerentes` | V U em lote. `colaboradores/services/vinculo.py:1025–1030` | Sem atomic próprio explícito | Parcial. Filtro no UPDATE | Sem signal por UPDATE | Predicados SQL, nenhuma guarda C | Pós-vínculo |
| `reverter_para_snapshot` | T5 → T4 → agendamento mensal. `colaboradores/services/vinculo.py:1056–1073` | `:1053` | Parcial. Relê células referenciadas travadas; snapshot vem do chamado. `:1041–1064` | Regeneração dentro, mensal por `on_commit`, `:1069–1073`, `ponto/services/fechamento.py:2282–2284` | Valida vigência e veta remoção de geradora de célula editada, `:1051,1063` | Pessoa |
| `gravar_regua` | V U, `colaboradores/services/vinculo.py:1108` | `:1106` | Não. SELECT da trilha precede UPDATE. `:1107–1108` | Auditoria dentro, `:1109–1118` | Comparação para trilha, sem guarda C | Pessoa/cron |
| `ajustar_vinculo_pelo_sistema` | V U → T4 → INSERT V com FKs C/P. `colaboradores/services/vinculo.py:1146–1154` | Atomic de `fechar_vigencia` e do chamador | Não. Herda campos da EC de entrada. `:1149–1154` | Signals e trilha da chave, `:1128–1136` | `fechar_vigencia` e juiz da chave | Comando |
| `desfazer_ajuste_do_sistema`, ainda futuro | T5 → mensal. `colaboradores/services/vinculo.py:1168–1177` | `:1168` | Parcial. Relê CD referenciada sob trava, decide ramo antes, `:1163,1170` | Mensal `on_commit`, `ponto/services/fechamento.py:2282–2284` | Veto de célula editada | Comando |
| `desfazer_ajuste_do_sistema`, já vigente | V U do novo → T4 → INSERT V antigo composto da instância recebida. `colaboradores/services/vinculo.py:1179–1189` | Atomic de `fechar_vigencia` e do chamador | Não | Signals e trilha | Vigência e juiz da chave | Comando |

**Particularidade importante de T5.** Os dois `select_for_update()` de CelulaDia não declaram `of=('self',)` nem ordenação explícita. O próprio código de cadastro futuro documenta que a ordenação padrão de CelulaDia pode produzir JOIN com Colaborador e travar também C. Assim, a abrangência exata dessas duas consultas é uma pendência adicional. `colaboradores/services/vinculo.py:1061–1062,1170`, `ponto/services/cadastro_futuro.py:11–17,32`.

### 1.3. Chamadores com atos compostos

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `vincular_escala` | Sequência de `executar_vinculo` | `colaboradores/services/vinculo.py:198` | Não inicial, parcial no aceite. `colaboradores/views.py:441,466,478` | Conforme direto/aceite | Juiz anterior à execução, `:466–478` | Pessoa |
| `trocar_escala_porta` | Sequência direta de `executar_vinculo`. `colaboradores/services/troca_pelo_chat.py:72–75` | `vinculo.py:198` | Não quanto ao veredito | Conforme executor | Juiz de vínculo | Pessoa, chat |
| Correção de escala pela régua | Sequência de `executar_vinculo`. `escala/regua_defesa.py:298,314` | Atomic externo NV | NV | Conforme executor | NV | Pessoa |
| `censo_fase_12x36` | Sequência de `executar_vinculo`. `ponto/management/commands/censo_fase_12x36.py:428` | Atomic externo NV | NV | Conforme executor | NV | Comando |
| `executar_desligamento`, agendamento | T1 → C U de data e motivo → histórico com FKs. `colaboradores/services/desligamento.py:158–174,201–205` | `:156` | Sim, relê dono e refaz juiz. `:159–169` | Histórico/auditoria dentro | `donos_relidos_sob_a_trava` | Pessoa |
| `executar_desligamento`, efetivação | T1 do conjunto → D → Ch → Q → C U → V U → T4 → escritas Q/D/Ch → eventual T6. `colaboradores/services/desligamento.py:157–184,230–254` | `:156` | Sim. Relê dono, recalcula universo e confere expansão. `:159,169,176–183` | Push DP `on_commit`, `:267–269` | Donos relidos e `UniversoMudouSobATrava` | Pessoa/cron |
| `desligar_colaborador` | Sequência anterior. `colaboradores/views.py:1574` | `desligamento.py:156` | Sim no executor | Conforme executor | Conforme executor | Pessoa |
| `efetivar_desligamentos_agendados` | Sequência de efetivação. `colaboradores/management/commands/efetivar_desligamentos_agendados.py:45` | `desligamento.py:156` | Sim. Confere intenção vencida, `:160–169` | Conforme executor | Conforme executor | Comando/cron, instalação NV |
| `executar_reativacao` | T1 → eventual T7 → C U → histórico/credencial. `colaboradores/services/desligamento.py:321–339`, `colaborador.py:194–200` | `desligamento.py:321` | Parcial, situação relida | Histórico e acesso dentro | Guarda de reativação | Pessoa |
| `reativar_colaborador` | Sequência de `executar_reativacao`. `colaboradores/views.py:1557` | `desligamento.py:321` | Parcial | Conforme executor | Conforme executor | Pessoa |
| `lancar_ausencia`, INSS | T1 → chamada escritora A → C U. Demais travas da ausência NV. `ponto/views.py:2547–2567` | `:2547` | Parcial. Confere situação antes da ausência | Anexo e limpeza em falha, `:2574–2579`; demais efeitos NV | `conferir_situacao_antes_do_ato` | Pessoa |
| `reverter_situacao_afastado` | T1 → C U. `ponto/management/commands/reverter_situacao_afastado.py:73` | `colaborador.py:131` | Parcial, pelo serviço | NV | Guarda de situação | Cron indicado em `ponto/views.py:2563–2565`, instalação NV |
| `acao_responder_escala`, recusa | T5 → T4 → ocorrência e transição Ch → eventual T6. `chamados/services/acoes_chamado.py:142–155` | `:142` | Não quanto a status/contexto do chamado. `:132–149` | Push DP após atomic local, `:156–166` | Categoria, status, pertencimento, snapshot e célula editada | Pessoa |
| `acao_responder_escala`, aceite | Ocorrência e transição Ch → eventual T6. Trava interna da ocorrência NV. `chamados/services/acoes_chamado.py:153–155` | `:142` | Não quanto ao status inicial, `:134` | Push DP após atomic local, `:160–166` | Categoria, status e pertencimento | Pessoa |
| `aplicar_no_vinculo` | V U → T4 → INSERT V → regeneração explícita CD. `escala/services/escala_auto_executor.py:101–108` | `:101` | Não quanto às entradas de EC, `:98–103` | Histórico dentro, `:110–113` | Aval, classe automática, data futura, `:96–100` | Comando |
| `desfazer`, escala automática | Ramo de `desfazer_ajuste_do_sistema` → regeneração CD. `escala/services/escala_auto_executor.py:137–151` | `:144` | Não quanto à identificação do ajuste ainda válido | Histórico dentro | Prazo, marca e identificação anterior ao atomic, `:128–143` | Pessoa/comando |
| `ajustar_escalas_auto` | Sequência de `aplicar_no_vinculo`. `escala/management/commands/ajustar_escalas_auto.py:95` | `escala_auto_executor.py:101` | Conforme executor | Conforme executor | Conforme executor | Comando |
| `aplicar_marca`, propagação | P SFU `no_key=True` → V U → T3 condicional → T4. `colaboradores/services/feriado_do_posto.py:365–372` | `:365` por vínculo | Parcial. Relê P e seleciona novamente vínculo elegível | Auditoria/regeneração dentro | Marca ainda igual à intenção e elegibilidade | Pessoa/comando |
| `aplicar_marca`, retração | P SFU `no_key=True` → transição Ch → eventual T6. `colaboradores/services/feriado_do_posto.py:347–361` | `:347` por chamado | Parcial. Relê P e vivos do posto | Nota dentro, `:356–360` | Marca vigente e feriado do posto | Pessoa/comando |
| `reaplicar_marca` | Segmentos de `aplicar_marca`. `colaboradores/services/feriado_do_posto.py:377–379` | `:325,347,365` | Parcial | Conforme marca | Conforme marca | Pessoa/comando |
| `marcar_feriado_do_posto` | Segmentos de `aplicar_marca`. `colaboradores/management/commands/marcar_feriado_do_posto.py:122` | Conforme marca | Parcial | Conforme marca | Conforme marca | Comando |
| `sincronizar_feriado_admin --apply` | V U → T3/T4. `colaboradores/management/commands/sincronizar_feriado_admin.py:45–73`, `vinculo.py:930–952` | `vinculo.py:896` por vínculo | **Não.** Materializa lista de decisões antes das escritas. | Conforme marca do vínculo | Filtra vínculos da marca antes do apply | Comando |
| `atualizar_posto` | P U → regeneração T3/T4 dos vínculos. `colaboradores/services/estrutura.py:74–78,59–63` | `:66` | Não quanto ao município anterior, `:74` | Evento do município dentro | Proíbe escrita da marca de feriado, `:71–73` | Pessoa |
| `definir_municipio_posto` | P U → relê P → T3/T4. `colaboradores/services/estrutura.py:102–106` | `:98` | Parcial. Município anterior lido antes do UPDATE | Evento dentro | Comparação de município | Comando |
| `backfill_municipio_posto` | Sequência anterior. `colaboradores/management/commands/backfill_municipio_posto.py:93` | `estrutura.py:98` | Parcial | Conforme serviço | Conforme serviço | Comando |
| `avaliar_e_gravar_regua` | V U, possivelmente duas escritas. `escala/regua_defesa.py:740,763` | `vinculo.py:1106` por escrita | Não quanto ao diagnóstico e histerese, `regua_defesa.py:733–762` | Auditoria por escrita | Regra de escore, nenhuma guarda de trava C | Cron/sistema |
| `corroborar_regua` | V U → eventual nota Ch. `escala/regua_defesa.py:660–671` | `vinculo.py:1106` | Não, `regua_defesa.py:655` | Nota depois da gravação, atomic externo NV | Corroboração anterior | Pessoa |
| Desfazer corroboração | V U → rejulgamento de furos, travas posteriores NV. `escala/regua_defesa.py:717–724` | `vinculo.py:1106` | Não, `regua_defesa.py:709–713` | Rejulgamento depois da escrita | Motivo e corroboração existente | Pessoa |
| `termometro_regua` | V U pelas avaliações. `escala/management/commands/termometro_regua.py:43` | `vinculo.py:1106` | Não, pelo avaliador | Conforme avaliador | Conforme avaliador | Cron indicado em `escala/models.py:1014–1017` |

### 1.4. Outras entradas de Colaborador e vínculo localizadas

Nestes chamadores, a sequência interna do serviço foi lida. Quando o contexto inteiro da view, API ou comando ficou fora das janelas, atomic externo, guarda adicional, releitura própria e efeitos externos permanecem [nao verificado].

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `passe_livre` | C U, `colaboradores/views.py:184` | NV | NV | NV | Campos de cadastro | Pessoa |
| `vincular_posto` | T1 → C U → histórico/FKs P. `colaboradores/views.py:376–379` | `:376` | Parcial. Situação apenas no serviço | Histórico dentro | Guarda de situação | Pessoa |
| `posto_add_colab` | C U → FK P. `colaboradores/views.py:710` | `:708` | NV | NV | Campos da operação posto | Pessoa |
| `posto_remove_colab` | C U. `colaboradores/views.py:737` | `:735` | NV | NV | Campos da operação posto | Pessoa |
| `admitir_colaborador` | T7 → INSERT C → C U complementar. `colaboradores/views.py:1291–1304,1331` | `:1291` | Parcial quanto à matrícula | Criação de usuário dentro, `:1292–1295` | Guarda de criação e campos, demais NV | Pessoa |
| `editar_colaborador` | T1 → C U completo. `colaboradores/views.py:1460–1461` | `:1460` | Pa

[truncado em 20000 de 43736 caracteres]

## 20/12 16:55 · sessao 3eaae4225e9d · - · - · origem=Ronald (tmux)

**Serviço público `recalcular_fechamento_mes`**

| Porta | Ordem de aquisição | Atomic | Releitura | Efeitos | Guarda |
|---|---|---|---|---|---|
| Recálculo mensal | No lote de competência guardada, `travar_entrega` por Empresa em ordem crescente, quando nenhum Colaborador está registrado (`app/ponto/services/fechamento.py:773–791`) → Colaborador (`:1132`, anexo x_2) → FechamentoMensal (`:1192`, anexo x_2). Escrita por `save()` ou `UPDATE` (`:1385`, `:1405`). | `:1104`, `:1191`, `:1500` (anexo x_2) | Cadastro, células, janela, feriados e batidas são inicialmente lidos antes da trava. Revalidação posterior [nao verificado]. | Pautas DP no atomic do mensal, conforme contrato documentado (`:677–679`). Implementação [nao verificado]. | Verificação de competência guardada (`:773–791`, `:855–857`). Demais guardas [nao verificado]. |

**Leituras anteriores à trava**

- Universo e empresas (`app/ponto/services/fechamento.py:749–757`).
- Cadastro com `posto__praca` e `empresa` (`app/ponto/services/fechamento.py:771`).
- Feriados (`app/ponto/services/fechamento.py:825–831`).
- Células com `escala_geradora` (`app/ponto/services/fechamento.py:839–848`).
- Janela pelo cadastro da Empresa (`app/ponto/services/fechamento.py:854–861`).
- Batidas e consulta de ausências (`app/ponto/services/fechamento.py:868–877`).

A possibilidade de persistir números calculados com cadastro vencido depende das verificações posteriores [nao verificado].

A guarda `exigir_colaboradores_travados` confere o registro da transação corrente e recusa colaboradores ausentes do registro (`app/chamados/services/trava_do_colaborador.py:92–100`). `donos_relidos_sob_a_trava` chama essa guarda e entrega cadastro com Empresa relida (`app/chamados/services/trava_do_colaborador.py:103–123`, `:135–138`). Sua adequação em cada ramo do recálculo permanece [nao verificado].

**Cobertura**

- Lidos `app/ponto/services/fechamento.py:636–884`, `:1579–1620`.
- Lidos `app/chamados/models.py:3234–3274` e `app/chamados/services/trava_do_colaborador.py:87–138`.
- A saída da leitura de `app/ponto/services/fechamento.py:885–1578` foi truncada. Permanecem pendentes as verificações posteriores à trava, escritas intermediárias e implementação de `travar_entrega` e da aquisição de Colaborador [nao verificado].

## 20/12 16:55 · sessao a92f33fd656a · - · - · origem=Ronald (tmux)

`regenerar_futuras_do_cadastro` trava **CelulaDia primeiro**, em ordem `(colaborador_id, data)`, dentro do `atomic`, e só então consulta os vínculos donos dos dias, quando `substitui_dono=False`. A instância enviada pelo chamador continua sendo usada na regeneração. `app/ponto/services/cadastro_futuro.py:23-33,52-66`.

| Porta | Ordem confirmada | Atomic | Releitura | Guarda |
|---|---|---|---|---|
| Regeneração futura | CelulaDia → regenerar_celulas_vinculo [não verificado] | cadastro_futuro.py:52 | Parcial, dono em :58-62 | Origem gerada e dia futuro :23, dono :58-62 |
| Feriado, save/delete | CelulaDia :31-33, via core/signals.py:28-43 | cadastro_futuro.py:52 por grupo | Parcial, geradora selecionada antes em :82-92 | Dia futuro :78, dono :58-62 |
| Vigência de vínculo, post_save | Vínculo já salvo → regeneração retroativa → CelulaDia | escala/signals.py:34-83, cadastro_futuro.py:52 | Não relê dono, `substitui_dono=True` :83 | Mudança de vigência :54-63 |
| Restauração de snapshot | Vínculo `FOR UPDATE` → CelulaDia `FOR UPDATE` → DELETE/UPDATE de vínculo → CelulaDia futura | colaboradores/services/vinculo.py:1053-1073 | Relê vínculos :1070 | Recusa célula editada :1063-64 |
| Troca de município | Leitura de vínculos → regeneração hoje → CelulaDia futura | colaboradores/services/vinculo.py:989-998, cadastro_futuro.py:52 | Parcial | Cobertura :991 e dono cadastro_futuro.py:58-62 |
| Correção retroativa | Cria/atualiza vínculo → regeneração retroativa → CelulaDia futura | colaboradores/services/vinculo.py:1005-1018, colaboradores/management/commands/corrigir_escala_retroativa.py:194-245 | [não verificado] | Piso da regeneração :225-234 |

A consequência potencial do cadastro anterior à trava é regenerar células com atributos da instância desatualizada. O efeito sobre valores e o restante da ordem dentro de `regenerar_celulas_vinculo` permanecem [não verificado]. `app/ponto/services/cadastro_futuro.py:54-66,82-96`.

Chamadores adicionais identificados, com corpo não confirmado pela truncagem da leitura:

- `app/escala/signals.py:131-132`
- `app/escala/services/cadastro_tipo.py:365,372`
- `app/escala/folgas.py:292,313,391,418,663,671,688`
- `app/colaboradores/services/vinculo.py:363-364,685-690,777-778,948-952`

O arquivo `cadastro_futuro.py` foi lido integralmente. A investigação dos chamadores restantes, efeitos externos e guardas de travamento depende das janelas não retornadas e da leitura da porta de célula.

## 20/12 16:53 · sessao 462df74b7142 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar a leitura das travas transitivas e dos chamadores | onde: app/ponto/services/ausencia.py:115–142 e app/ponto/services/justificativa.py:276–320

# MAPA-TRAVAS — LEITURA

**Escopo:** `ausencia.py`, `justificativa.py` e seus chamadores.

Foram lidos integralmente os dois serviços e a implementação central de `PerguntaDisputa.trava_na_ordem`. A leitura dos chamadores ficou parcial.

## 1. Sequências comuns de aquisição

Nas tabelas, `ausencia.py` e `justificativa.py` referem-se aos arquivos de `app/ponto/services/`.

| Referência | Ordem constatada |
|---|---|
| T | Colaborador `FOR NO KEY UPDATE`, por PK crescente → DisputaSupervisao `FOR UPDATE` → ChamadoColaborador `FOR UPDATE` → PerguntaDisputa `FOR UPDATE OF self`, conforme os argumentos recebidos. `app/chamados/models.py:3304–3338`. |
| D | Trava de entrega da Empresa, condicionalmente → Colaborador pela chamada de T sem argumentos adicionais. `ausencia.py:115–125`. Implementação e modalidade da trava de entrega da Empresa [nao verificado]. |
| A | D → Ausencia `FOR UPDATE OF self` → atualização da instância e conferência do colaborador proprietário. `ausencia.py:128–142`. |
| F | Invalidação de fechamento chamada pela projeção. `ausencia.py:232–273`. SQL e ordem interna de aquisição [nao verificado]. |

A trava central T registra os colaboradores travados em `app/chamados/models.py:3304–3306`. Com o universo aberto solicitado pelo chamador, ela seleciona as disputas e os chamados por PK crescente em `app/chamados/models.py:3307–3333`. Existe tratamento específico de reentrada durante a cascata de desligamento em `app/chamados/models.py:3267–3272`.

## 2. Tabela de escritores — ausência

| Porta | Entidades travadas na ordem constatada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Ator |
|---|---|---|---|---|---|---|
| `criar_ausencia` (`ausencia.py:388`) | D (`:503`) → Ausencia existente `FOR UPDATE OF self` (`:541–562`) → TipoAusencia `FOR SHARE` (`:563`, `:91–103`) → INSERT Ausencia (`:731–732`) ou reabertura (`:603`) → F (`:770`). | `:499`, `:731` | **Parcial.** Tipo relido, mas data final calculada antes (`:449–462`). Colaborador recebido utilizado em `:503–509`. | Upload dentro (`:714–732`). `on_commit` sinaliza confirmação (`:502`). Limpeza em falha (`:513`, `:735`). | `_travar_donos`, admissão do tipo vivo, tratamento de constraint (`:115–125`, `:91–103`, `:736–750`). | Pessoa ou serviço (`:485–487`). |
| `garantir_ausencia` (`ausencia.py:779`) | Mesma sequência de `criar_ausencia`, com retorno do existente (`:787`). | `:499` | Parcial (`:462`, `:563`). | Idem criação (`:787`). | Idem criação (`:787`). | Serviço automático (`:591–595`). |
| `editar_ausencia_registro` (`ausencia.py:792`) | A (`:801`) → TipoAusencia `FOR SHARE` (`:805`, `:91–103`) → UPDATE Ausencia (`:838`) → rejulgamento ou F (`:839–844`). | `:791` | **Parcial.** Relê Ausencia, confere colaborador e recalcula fim (`:139–142`, `:805–809`). | Invalidação dentro (`:843–844`). | Identidade do dono, admissão e validações (`:141–142`, `:803–821`). | Pessoa/DP (`:812`). |
| `rejulgar_status_pelo_tipo` (`ausencia.py:849`) | A (`:863`), salvo ato previamente aberto → mudança de estado (`:871–872`) → UPDATE prazo (`:878`). | `:848` | Parcial. Estado relido. Catálogo consultado sem `FOR SHARE` próprio (`:863–866`, `:1119–1126`). | Pela mudança de estado (`:871`). | Verificação do estado (`:862–869`). | Serviço; comando identificado abaixo. |
| `abrir_decisao_individual` (`ausencia.py:1147`) | A (`:1149`). Porta preparatória da escrita subsequente. | Exigido do chamador (`:133–134`). | Parcial (`:140–142`). | Nenhum efeito próprio identificado (`:1147–1151`). | Exige estado aberto (`:1150–1151`). | Pessoa, pelos chamadores encontrados em `app/ponto/views.py:2754`, `:2845`. |
| `mudar_estado` (`ausencia.py:1155`) | A (`:1171–1172`), salvo ato aberto → UPDATE Ausencia (`:1196`) → F (`:1200–1202`). | `:1154` | Parcial. Estado relido e transição validada (`:1173–1180`). | Projeção e log dentro (`:1200–1206`). Efeitos dos sinais [nao verificado]. | Validação de transição e dono (`:1173–1180`, `:141–142`). | Serviço. |
| `anexar_documento` (`ausencia.py:1213`) | A pelo `_ato_com_anexo` (`:369–376`, `:1223`) → UPDATE Ausencia (`:1230`) → mudança de estado (`:1234–1236`). | `:376` | Parcial. Confere ausência aberta e sem documento após abrir o ato (`:1224–1228`). | Escrita de anexo e observação (`:1230–1233`). Modalidade da entrega externa [nao verificado]. | Estado, documento e restrição de férias (`:1218–1228`). | Pessoa. |
| `decidir` (`ausencia.py:1259`) | A (`:1271`) → mudança de estado ou UPDATE Ausencia (`:1327–1330`) → F (`:1349–1350`). | `:1258` | Parcial. Revalida estado e gate. A intenção foi calculada antes (`:1263–1291`). | Projeção dentro (`:1349–1350`). | Conferência da intenção, estado e gate (`:1272–1291`). | Pessoa/serviço. |
| `abrir_chamado_ausencia_colab` (`ausencia.py:963`) | ChamadoColaborador pela abertura (`:986`). Travas internas [nao verificado]. | Chamador [nao verificado]. | **Não**, localmente. Usa a ausência recebida (`:976–1009`). | `push_dp` chamado diretamente (`:1009`). Implementação do push [nao verificado]. | Gate delegado à abertura (`:986–1006`). | Pessoa, pela web/API. | [nao verificado]
| `fechar_chamado_da_ausencia` (`ausencia.py:1014`) | Transição de Chamado/Pauta (`:1023`) → ocorrência (`:1026`). Aquisições internas [nao verificado]. | [nao verificado]. | Não há releitura própria do estado da Ausencia (`:1021–1023`). | Ocorrência de decisão (`:1026–1029`). | Teste de estado (`:1021`). | Evento de ausência (`:1017`). | [nao verificado]
| `fechar_chamados_ausencia_decidida` (`ausencia.py:1050`) | Consulta dos alvos (`:1033–1047`) → fechamento anterior (`:1058`). | [nao verificado]. | Não há trava explícita na seleção (`:1038–1046`). | Pela transição (`:1058`). | Seleção por estado (`:1045`). | Evento; cron descrito como vigia (`:1054–1055`). |
| `escalonar_aguardando_documento` (`ausencia.py:1375`) | Por linha, A (`:1440`) → mudança de estado (`:1444–1446`) → Pauta (`:1447`, `:1489–1494`). Trava de ContadorPauta [nao verificado]. | `:1438`, `:1489` | Parcial. Revalida ação após a trava (`:1440–1442`). | Pauta dentro. Push de cobrança após o retorno da transação local (`:1409–1410`, `:1453–1460`). | Revalidação da fila (`:1441–1442`). | Cron/comando (`:1451`, `app/ponto/management/commands/escalonar_documentos_ausencia.py:25`). |
| `reverter_rejeicao` (`ausencia.py:1518`) | A pela reabertura (`:1544–1553`) → UPDATE Ausencia (`:1566`, `:1570`) → mudança de estado (`:1571`) → UPDATE prazo (`:1576`). | `_ato_com_anexo`, `:376`. | Parcial. Relê estado e valida motivo (`:1554–1563`). | Documento e mudanças dentro do ato (`:1566–1576`). | Estado e motivo (`:1554–1563`). | Pessoa. |
| `espelhar_ferias` (`ausencia.py:1589`) | D (`:1625`) → DELETE Ausencia (`:1635`) ou `criar_ausencia` (`:1645–1650`) → DELETE (`:1657`) → F (`:1659`) → eventual Pauta (`:1661`, `:1669–1692`). | `:1588`, `:1669` | Parcial. Relê Ausencias (`:1626`), usa agendamento recebido para decidir (`:1608–1622`). | Projeção e Pauta dentro (`:1659–1661`). | Donos e classificação das linhas (`:1625–1657`). | Serviço de férias. |
| `apagar_ausencias_de_ferias` (`ausencia.py:1710`) | D (`:1721`) → DELETE Ausencia (`:1724`) → F (`:1726`). | `:1709` | Não relê agendamento localmente (`:1715–1721`). | Projeção dentro (`:1726`). | `_travar_donos` (`:1721`). | Serviço de férias. |
| `rejeitar_ausencias_de_ferias` (`ausencia.py:1731`) | D (`:1750`) → Ausencia `FOR UPDATE OF self` por PK (`:1754`) → UPDATE (`:1762`) → F (`:1772`). | `:1745` | Parcial. Relê ausências vivas, proprietário vem do agendamento recebido (`:1749–1754`). | Trilha dentro, com aborto em falha (`:1763–1771`). | Trava/releitura das linhas vivas (`:1750–1754`). | Serviço de férias. |
| `vincular_ausencias_ferias` (`ausencia.py:1904`) | AgendamentoFerias e PeriodoAquisitivo, por `FOR UPDATE` com join (`:1939–1940`) → Ausencia `FOR UPDATE` por PK (`:1941–1942`) → UPDATE FK do agendamento (`:1958–1959`, `:1873–1874`). | `:1935` | Sim, quanto às fontes classificadas (`:1943–1948`). | Arquivo de reversão e trilha dentro (`:1952–1953`, `:1963–1964`). | Identificação do operador e recusa de mudança das fontes (`:1925`, `:1944–1947`). | Comando operacional. |
| `reverter_vinculo_ausencias_ferias` (`ausencia.py:1972`) | UPDATE condicional Ausencia (`:1985`, `:1873–1874`). Trava decorrente da FK [nao verificado]. | `:1983` | Parcial. Condição no UPDATE verifica vínculo anterior; arquivo lido antes (`:1980–1985`). | Trilha dentro (`:1986`). | Carimbo e condição do UPDATE (`:1979`, `:1985`). | Comando operacional. |
| `apagar_ausencias_em_ensaio` (`ausencia.py:1990`) | DELETE Ausencia (`:2001`) → consulta Colaborador → projeção (`:2002–2003`). | Externo [nao verificado]. | Não há releitura sob trava explícita (`:1998–2003`). | Projeção (`:2003`). | `exigir_banco_de_ensaio` (`:1992–1993`). | Comando de ensaio. |
| `rederivar_fim` (`ausencia.py:2008`) | A (`:2012`) → UPDATE Ausencia (`:2019`) → F (`:2020–2021`). | `:2007` | Parcial. Relê e revalida a ausência (`:2013–2016`). | Projeção dentro (`:2020–2021`). | Validação do ato (`:2012–2016`). | Comando operacional. |
| `gravar_tipo_ausencia` (`ausencia.py:2026`) | TipoAusencia `FOR UPDATE` na edição (`:2040`) → consulta às Ausencias sem trava explícita (`:2045–2051`) → UPDATE TipoAusencia (`:2052`). Na criação, INSERT TipoAusencia (`:2036–2038`). | `:2025` | Parcial. Tipo relido, referências consultadas (`:2040–2051`). | [nao verificado]. | Validação de referências (`:2045–2051`). | Pessoa/admin. |

**FKs:** a criação de ausência preenche referências a Colaborador, chamado de origem, agendamento e usuários (`ausencia.py:653–667`). A presença, modalidade e momento das travas efetivas dos pais por essas FKs permanecem [nao verificado].

## 3. Tabela de escritores — justificativa

| Porta | Entidades travadas na ordem constatada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Ator |
|---|---|---|---|---|---|---|
| `enviar_justificativa_colaborador` (`justificativa.py:47`) | T com universo aberto (`:72`) → eventual abertura de Chamado (`:106–124`) → Justificativa `FOR UPDATE` pendente (`:128–137`) → UPDATE/INSERT Justificativa (`:154–177`) → apontamento no vínculo do chamado (`:178–183`). | `:71` | Parcial. Relê turnos, cobrança e justificativa (`:77–137`). Usa objeto Colaborador recebido (`:114–115`). | Contexto de cartório condicionado (`:64–71`). Outbox transitivo [nao verificado]. | `leitura_de_donos_do_ato`, `recusa_nascimento`, conferência da origem e condição pendente (`:71–73`, `:138–153`). | Pessoa/colaborador. |
| `aprovar_justificativa_dp` (`justificativa.py:323`) | T (`:332`, `:300–319`) → Justificativa `FOR UPDATE` (`:333–335`) → `registrar_batida` (`:378–385`) → UPDATE Justificativa (`:396–399`) → invalidação de Fechamento (`:405–407`) → fechamento de chamados (`:217`, `:265`, `:225–230`, `:272`). | `:331` | Parcial. Relê Justificativa, mas não confere dono/origem/dia perante o retrato anterior (`:276–319`, `:332–335`). | Log, follow-up, push e FCM após atomic local (`:416–447`). | `no_ato_de_aprovar`, condição pendente, horário, deduplicação e retenção (`:331–351`, `:375–390`, `:225–230`). | Pessoa/DP. | [nao verificado]
| `rejeitar_justificativa_pendente` (`justificativa.py:507`) | T (`:513`, `:300–319`) → Justificativa `FOR UPDATE` (`:514–516`) → UPDATE Justificativa (`:523`, `:491–504`). | `:512` | Parcial. Confere dono relido (`:521–522`). Dia e origem não são conferidos nessa comparação. | UPDATE interno (`:523`). Efeitos transitivos [nao verificado]. | Estado pendente e identidade do dono (`:514–522`). | Pessoa/serviço. |
| `rejeitar_justificativa_dp` (`justificativa.py:615`) | Sequência da rejeição pendente (`:624–627`) → criação de Chamado (`:634–652`). | `:512`, pelo serviço chamado. | Parcial (`:521–522`). | Chamado, push, FCM e follow-up após atomic local (`:634–672`). | Guarda da rejeição pendente (`:624–627`). | Pessoa/DP. | [nao verificado]
| `materializar_saida_dp` (`justificativa.py:678`) | T com cascata (`:690`, `:300–319`) → Justificativa `FOR UPDATE` (`:691`) → `registrar_batida` (`:706–715`) → UPDATE Justificativa (`:727–733`) → invalidação de Fechamento (`:736–738`) → fechamento de chamados (`:741–754`). | `:689` | Parcial. Relê justificativa, sem conferir identidade do universo pré-travado (`:690–703`). | Auditoria dentro (`:756–761`). Efeitos da batida [nao verificado]. | `no_ato_de_aprovar`, batida gerada, horário, deduplicação e retenção (`:689`, `:693–703`, `:716–721`, `:747`). | Pessoa/DP. |
| `rejeitar_justificativas_dos_chamados` (`justificativa.py:527`) | Espera T já adquirido (`:541–544`) → Justificativa `FOR UPDATE` por PK (`:572`, `:475–482`) → UPDATE Justificativa (`:586`, `:504`). | Atomic externo esperado (`:541–544`), interno `savepoint=False` (`:481`). | Parcial. Relê estado pendente, usa os chamados e ponteiros recebidos (`:471–482`). | UPDATE e sinal indicado pelo serviço (`:538–539`, `:586`). | Exclusão das justificativas em aprovação e portão de retenção (`:475–477`, `:578–585`). | Sistema/reconciliador/cartório. |
| `pendentes_do_vinculo(travar=True)` (`justificativa.py:453`) | Justificativa `FOR UPDATE` por PK (`:475–482`). | `:481` | Parcial. Relê pendentes (`:471–482`). | Porta preparatória (`:453–484`). | Exclusão das justificativas em aprovação (`:475–477`). | Serviço. |
| `encerrar_chamado_de_origem` (`justificativa.py:189`) | T (`:217`) → transição de Chamado (`:225`, `:230`). | Chamador (`:202–203`). | Parcial. Chamado relido, mas usa justificativa recebida (`:209–218`). | Retração e fechamento pelos serviços chamados (`:225–230`). | Aprovação e origem existente; retenção (`:209`, `:225–230`). | Serviço. |
| `travar_origem_antes` (`justificativa.py:276`) | T (`:319`). Porta preparatória. | Chamador (`:291`). | Parcial. Lê dono, origem e dia antes de T (`:300–319`). A função pública descarta o dono originalmente encontrado (`:276–278`). | Nenhum efeito próprio identificado (`:276–320`). | Universo pré-calculado. | Serviço. |

As travas internas de `registrar_batida`, da invalidação de fechamento e das transições de chamados posteriores às operações acima permanecem [nao verificado]. A batida aparece como chamada nas portas `justificativa.py:378–385` e `:706–715`.

## 4. Chamadores externos identificados

Esta tabela registra as referências encontradas na varredura. A posição das transações externas, as travas anteriores à chamada e a montagem integral de cada porta permanecem [nao verificado]. Assim, as sequências das tabelas anteriores são os trechos internos comprovados.

| Porta externa | Serviço chamado ou importado | Atomic e travas anteriores | Releitura, efeitos e guarda | Ator |
|---|---|---|---|---|
| Web, `app/ponto/views.py:87` | `decidir` | [nao verificado] | Conforme `ausencia.py:1258–1350`; entorno [nao verificado]. | Pessoa |
| Web, `app/ponto/views.py:1599` | `enviar_justificativa_colaborador` | [nao verificado] | Conforme `justificativa.py:47–183`; entorno [nao verificado]. | Pessoa |
| Web, `app/ponto/views.py:1779` | `encerrar_chamado_de_origem`, `travar_origem_antes` | [nao verificado] | Conforme `justificativa.py:189–320`; entorno [nao verificado]. | Pessoa |
| Web, `app/ponto/views.py:1872` | `rejeitar_justificativa_pendente` | [nao verificado] | Conforme `justificativa.py:507–523`; entorno [nao verificado]. | Pessoa |
| Web, `app/ponto/views.py:1917` | `aprovar_justificativa_dp` | [nao verificado] | Conforme tabela anterior. | DP |
| Web, `app/ponto/views.py:1929` | `rejeitar_justificativa_dp` | [nao verificado] | Conforme tabela anterior. | DP |
| Web, `app/ponto/views.py:2163` | `anexar_documento` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| Web, `app/ponto/views.py:2529` | `criar_ausencia` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| Web, `app/ponto/views.py:2682`, `:2695` | `criar_ausencia`, `abrir_chamado_ausencia_colab` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| Web, `app/ponto/views.py:2728` | `reverter_rejeicao` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| Web, `app/ponto/views.py:2754` | `abrir_decisao_individual` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| Web, `app/ponto/views.py:2845` | `abrir_decisao_individual` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| Web, `app/ponto/views.py:2929` | `editar_ausencia_registro` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| Web, `app/ponto/views.py:3321` | `materializar_saida_dp` | [nao verificado] | Conforme tabela anterior. | DP |
| Web, `app/ponto/views_tipos_ausencia.py:80` | `gravar_tipo_ausencia` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| API, `app/api/views.py:1782`, `:1822`, `:1826` | `criar_ausencia`, `anexar_documento`, `abrir_chamado_ausencia_colab` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| API, `app/api/views.py:1936` | `enviar_justificativa_colaborador` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| API, `app/api/views.py:3073` | `anexar_documento` | [nao verificado] | Conforme tabela anterior. | Pessoa |
| Materialização, `app/chamados/services/materializacao.py:1068` | `criar_ausencia` | [nao verificado] | Conforme tabela anterior. | Sistema/serviço |
| Materialização, `app/chamados/services/materializacao.py:1118` | `criar_ausencia` | [nao verificado] | Conforme tabela anterior. | Sistema/serviço |
| Veredito de célula, `app/ponto/services/veredito_celula.py:500` | `criar_ausencia` | Trava anterior de CelulaDia [nao verificado]. | Conforme criação. | Pessoa/serviço [nao verificado] |
| Reconciliador, `app/chamados/reconciliador.py:662` | `rejeitar_justificativas_dos_chamados` | [nao verificado] | Expectativa de T prévio em `justificativa.py:541–544`. | Sistema |
| Cartório, `app/ponto/services/cartorio.py:1043` | `rejeitar_justificativas_dos_chamados` | [nao verificado] | Idem. | Sistema |
| Cartório, `app/ponto/services/cartorio.py:1289` | `rejeitar_justificativas_dos_chamados` | [nao verificado] | Idem. | Sistema |
| Sinal, `app/ponto/signals.py:305` | `fechar_chamados_ausencia_decidida` | [nao verificado] | Execução dentro da transação ou `on_commit` [nao verificado]. | Sistema |
| Modelo Férias, `app/ferias/models.py:393` | `espelhar_ferias` | [nao verificado] | Conforme tabela anterior. | Serviço |
| Modelo Férias, `app/ferias/models.py:452` | `apagar_ausencias_de_ferias` | [nao verificado] | Conforme tabela anterior. | Serviço |
| Serviço Férias, `app/ferias/services.py:690` | `rejeitar_ausencias_de_ferias` | [nao verificado] | Conforme tabela anterior. | Serviço |
| Serviço Férias, `app/ferias/services.py:722` | `apagar_ausencias_de_ferias` | [nao verificado] | Conforme tabela anterior. | Serviço |
| Comando `fechar_chamados_ausencia`, `app/ponto/management/commands/fechar_chamados_ausencia.py:25` | Fechamento de chamados decididos | [nao verificado] | Vigia descrito em `ausencia.py:1054–1055`. | Comando |
| Comando `escalonar_documentos_ausencia`, `app/ponto/management/commands/escalonar_documentos_ausencia.py:25` | `escalonar_aguardando_documento` | [nao verificado] | Conforme tabela anterior. | Cron/comando |
| Comando `vincular_ausencias_ferias`, `app/ponto/management/commands/vincular_ausencias_ferias.py:36` | Backfill de férias | [nao verificado] | Conforme tabela anterior. | Operador |
| Comando `rejulgar_status_por_tipo`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:21` | `rejulgar_status_pelo_tipo` | [nao verificado] | Conforme tabela anterior. | Operador |
| Comando `rederivar_minutos_h06_comp11`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:132` | `_abrir_ato`, `editar_ausencia_registro` | [nao verificado] | Conforme tabela anterior. | Operador |
| Comando `curar_ausencia_sem_fim`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:46` | `rederivar_fim` | [nao verificado] |

[truncado em 20000 de 32175 caracteres]

## 20/12 16:51 · sessao 8ddd40901c2a · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code executar T4, conferir mutantes e suite | onde: app/ponto/tests/test_intervalo_identidade_f21d.py:423

## Construção f21f

- T4 usa `sem_celula=True`, preservando o vínculo partido, os horários internos e as quatro batidas. `app/ponto/tests/test_intervalo_identidade_f21d.py:424`
- `conferir_publicacao` alimenta `{}` quando `self.cel is None`. `app/ponto/tests/test_intervalo_identidade_f21d.py:376`
- `ast.parse` passou. A comparação das árvores sintáticas confirmou a preservação das 114 asserções do arquivo. `app/ponto/tests/test_intervalo_identidade_f21d.py:374`
- O defeito financeiro anterior permanece registrado. `app/docs/BACKLOG.md:2328`

## Diff aplicado [nao verificado]

```diff
diff --git a/app/ponto/tests/test_intervalo_identidade_f21d.py b/app/ponto/tests/test_intervalo_identidade_f21d.py
--- a/app/ponto/tests/test_intervalo_identidade_f21d.py
+++ b/app/ponto/tests/test_intervalo_identidade_f21d.py
@@ -22,7 +22,7 @@
 from ponto.calculador.alimentacao import (
     insumos_do_calculador, periodos_bloqueados_do_motor, rubricas_por_dia, tem_decisao_do_dia,
 )
-from ponto.management.commands.gerar_celulas import _marcar_cobrancas_orfas, montar_dna
+from ponto.management.commands.gerar_celulas import _marcar_cobrancas_orfas
 from ponto.management.commands.reconciliar_grade import Command as ReconciliarGrade
 from ponto.models import Batida
 from ponto.motor_calculo_v2 import MotorTurnoPartido, get_motor
@@ -373,7 +373,7 @@
                    and id(p) not in bloqueados]
         self.assertEqual(len(normais), 2)
         self.assertFalse(resultado.periodos_ft)
-        cels = {(self.c.pk, self.DIA): self.cel}
+        cels = {(self.c.pk, self.DIA): self.cel} if self.cel is not None else {}
         insumos = insumos_do_calculador(self.c, resultado, self.DIA, self.DIA, celulas=cels)
         decididos = insumos['periodos_com_decisao_intervalo'].get(self.DIA, ())
         # Observa a chamada real do consumidor, inclusive a distinção entre
@@ -421,20 +421,17 @@
         self.conferir_publicacao(resultado, com_decisao=True)

     def test_T4_turno_partido_com_dois_periodos_sem_publicacao_parcial(self):
-        self.preparar('07:00', '19:00', [], familia='comercial')
+        self.preparar('07:00', '19:00', [], familia='comercial', sem_celula=True)
         te = self.ec.tipo_escala
         te.tipo_base = 'turno_partido'
         te.hora_inicio_intervalo, te.hora_fim_intervalo = dt.time(12), dt.time(15)
         te.minutos_jornada = 540
         te.save()
-        CelulaDia.objects.filter(pk=self.cel.pk).update(dna=montar_dna(self.ec, self.DIA, True))
-        self.cel.refresh_from_db()
         self.assertIsInstance(get_motor(te), MotorTurnoPartido)
         for hora, tipo in [('07:00', 'E'), ('12:00', 'S'), ('15:00', 'E'), ('19:00', 'S')]:
             self.bs.append(Batida.objects.create(
                 colaborador=self.c, tipo=tipo, origem='app', aprovada=True,
                 timestamp=timezone.make_aware(dt.datetime.combine(self.DIA, dt.time.fromisoformat(hora)))))
-        self.emitir()
         self.conferir_publicacao(self.apurar(), com_decisao=False)

     def test_T4_ACHADO_sobreposicao_sem_celula_publica_he_mista(self):
```

## Caminho dos dois períodos

1. `sem_celula=True` define `self.cel = None`. A apuração alimenta o motor com `{}`. `app/ponto/tests/test_intervalo_regressoes_f17.py:51,71`
2. O vão de 180 minutos supera o teto de 120 minutos do juiz do Partido. `app/escala/servico_jornada.py:114,156`
3. `MotorTurnoPartido` declara `AUT_INTRA_MAX_S = 0` e `AUT_MARCOS_INTERVALO = False`. `app/ponto/motor_calculo_v2.py:3384`
4. A montagem retira os marcos internos e mantém `_papel = None` diante do mapa vazio de células. `app/ponto/motor_calculo_v2.py:528,547`
5. O pareador desativa a absorção por duração e recupera o tipo gravado das batidas. `app/ponto/turnos.py:394,879,1389`
6. Pela leitura estática, as quatro batidas formam dois pares independentes, 07:00–12:00 e 15:00–19:00. O adaptador entrega um período por par e o Partido conserva esse resultado. `app/ponto/turnos.py:1426,1498`, `app/ponto/adaptador_motor.py:80`, `app/ponto/motor_calculo_v2.py:625`

## RED-CERTO

O RED fornecido em `x_2_traceback.txt` apresenta `AssertionError: 1 != 2` na asserção correspondente a `app/ponto/tests/test_intervalo_identidade_f21d.py:374`.

### Mutante 1 — publicação indevida de HE

Autoriza a publicação de HE pela mera existência de períodos normais. T4 deve falhar em `self.assertIsNone(publicada)`, mesmo quando os valores publicados forem zero. `app/ponto/tests/test_intervalo_identidade_f21d.py:400`

```diff
diff --git a/app/ponto/calculador/alimentacao.py b/app/ponto/calculador/alimentacao.py
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -718,7 +718,7 @@
         regua_noturna = (decisao['regua_noturna'] if decisao is not None and not decisao['conservar_main']
                          else (_cct_pro, _cct_hr))
         he_publicada = None
-        if tem_decisao_do_dia(p.decisao_intervalo for p in periodos_intervalo) or k in _bloq:
+        if tem_decisao_do_dia(p.decisao_intervalo for p in periodos_intervalo) or k in _bloq or k in _periodos_normais:
             he_publicada = {
                 campo: sum(getattr(p, atributo) for p in _periodos_normais.get(k, ())) / 60
                 for campo, atributo in (
```

### Mutante 2 — absorção indevida do vão do Partido

Substitui o teto zero pelo teto de três horas. As batidas internas passam a satisfazer a absorção por duração. T4 deve falhar com `1 != 2`. `app/ponto/turnos.py:389,436`, `app/ponto/tests/test_intervalo_identidade_f21d.py:374`

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1202,6 +1202,7 @@
     """
     batidas = list(batidas)
     bs = sorted(batidas, key=lambda b: b.timestamp)
+    intra_max_s = intra_max_s or TETO_PAUSA_SEGUNDOS
     # aceita 2 pares (duplo-intervalo, 6 marcos): tupla de N horas
     _ivm = [m for m in (marcos_intervalo or ()) if m]
     _bm_all = [m for m in (marcos_borda or ()) if m]
```

## Limites da verificação

- Sintaxe do arquivo alterado e dos dois mutantes conferida por `ast.parse`, com `PYTHONDONTWRITEBYTECODE=1`. `app/ponto/tests/test_intervalo_identidade_f21d.py:423`, `app/ponto/calculador/alimentacao.py:721`, `app/ponto/turnos.py:1204`
- T4 corrigido, execução dos mutantes e suite inteira — [nao verificado]. [nao verificado]
- Identidade do hash da cópia — [nao verificado].
- Algumas janelas de leitura ultrapassaram aproximadamente 120 linhas. `app/ponto/calculador/alimentacao.py:20`, `app/ponto/motor_calculo_v2.py:506`

O resumo verde refere-se à construção e à validação sintática. A certificação permanece a cargo do Code e do opus verificador. [nao verificado]

## 20/12 16:50 · sessao 998886575777 · - · - · origem=Ronald (tmux)

**Ausência, linhas 1–1153.** Referências `A` abaixo correspondem a `app/ponto/services/ausencia.py`.

| Porta | Ordem de aquisição | Atomic | Relê cadastro | Efeitos | Guarda | Ator |
|---|---|---|---|---|---|---|
| `criar_ausencia` (A:388) | Entrega Empresa, condicionalmente (A:122–123) → Colaborador via `PerguntaDisputa.trava_na_ordem` (A:124–125,503) → Ausência existente `FOR UPDATE OF self` (A:541–562) → TipoAusencia `FOR SHARE` (A:91–103,563) → INSERT Ausência (A:731–732) ou reabertura (A:603) → invalidação FechamentoMensal (A:273,770). FK informadas em A:653–667, ordem efetiva [nao verificado]. | A:499,731 | Parcial. Tipo vivo relido explicitamente, mas `data_fim` derivado antes (A:462) e Colaborador recebido usado diretamente (A:503–509). | Upload no save (A:714–718,732), limpeza em falha (A:513,735), `on_commit` só marca confirmação (A:502), auditoria interna (A:758), invalidação (A:770). Sinais e outbox [nao verificado]. | Donos previamente travados (A:120–125), admissão viva (A:91–103), constraint (A:736–750). | Pessoa ou automático (A:485–487). |
| `garantir_ausencia` (A:779) | Mesma sequência de criar com `se_existir='retornar'` (A:787). | A:499 | Parcial, idem criar. | Idem criar (A:787). | Idem criar (A:787). | Automático (A:591–595). |
| `editar_ausencia_registro` (A:792) | Entrega Empresa condicional → Colaborador (A:115–125,801) → Ausência `FOR UPDATE OF self` (A:137–140) → TipoAusencia `FOR SHARE` (A:805,99–103) → UPDATE Ausência (A:838) → rejulgamento ou invalidação Fechamento (A:839–844,273). | A:791,137 | Parcial. Atualiza Ausência e Colaborador relacionado (A:139–140), confere identidade do Colaborador (A:141), relê admissão e deriva fim depois da trava (A:805–809), empresa selecionada antes (A:136). | Invalidação interna (A:843–844). Sinais/outbox [nao verificado]. | A:120–125,141–142,803–805,814–821. | Pessoa, admin (A:812). |
| `rejulgar_status_pelo_tipo` (A:849) | Entrega Empresa condicional → Colaborador → Ausência (A:863,115–140), salvo ato já aberto (A:862) → mudança de estado (A:871–872) → UPDATE prazo (A:878). | A:848 | Parcial. Estado relido (A:863–866); leitura de `TIPOS_EXIGEM_DOC` pelo catálogo (A:1119–1126), sem `FOR SHARE` próprio. | Mudança de estado delegada (A:871); efeitos posteriores [nao verificado]. | A:862–869,115–142. | [nao verificado]. |
| `abrir_decisao_individual` (A:1147) | Entrega Empresa condicional → Colaborador → Ausência (A:1149,115–140). | Exige atomic do chamador (A:133–134). | Parcial. Relê Ausência e verifica estado (A:140,1150–1151). | Escrita posterior do chamador [nao verificado]. | A:141–142,1150–1151. | [nao verificado]. |
| `abrir_chamado_ausencia_colab` (A:963) | Chamado via `ChamadoColaborador.abrir` (A:986). Aquisição interna [nao verificado]. | Do chamador [nao verificado]. | Não há refresh próprio, usa estado, nome, tipo e documento recebidos (A:976–1009). | `push_dp` chamado diretamente (A:1009), implementação [nao verificado]. | Gate de abertura delegado (A:986–1006). | [nao verificado]. | [nao verificado]
| `fechar_chamado_da_ausencia` (A:1014) | `transicionar_com_pauta` (A:1023) → `anexar_ocorrencia` (A:1026). Ordem interna [nao verificado]. | [nao verificado]. | Usa status previamente recebido (A:1021–1023). | Nota de decisão (A:1026–1029). Outbox [nao verificado]. | Teste de status (A:1021). Guarda de trava [nao verificado]. | Evento e vigia no desenho (A:1017). | [nao verificado]
| `fechar_chamados_ausencia_decidida` (A:1050) | Lê alvos (A:1033–1047) → chama fechamento anterior (A:1058). | [nao verificado]. | Não há trava explícita na seleção dos alvos (A:1038–1046). | Pela transição (A:1058). | Teste de status (A:1045,1021). | Consumidor de evento, cron descrito como vigia apenas (A:1054–1055). | [nao verificado]

**Cadastro anterior à trava.** `criar_ausencia` deriva `data_fim` antes de adquirir a trava do TipoAusencia (A:462,276–288,563). Se a configuração de tipo aberto mudar nesse intervalo, pode persistir o fim calculado pelo cadastro anterior (A:654–655,732). O `empresa_id` do objeto Colaborador fornecido determina a entrega travada, sem releitura nessa porta (A:503–509). `_abrir_ato` determina empresa antes das travas (A:135–138) e verifica identidade do colaborador após refresh, sem verificar a identidade da empresa (A:139–142).

**Guarda.** Os caminhos que passam por `_travar_donos` podem conferir o Colaborador após A:125, pois a função adquire ou reconhece a trava anterior (A:120–125). Compatibilidade com a implementação concreta de `exigir_colaboradores_travados` [nao verificado]. As portas de chamados em A:986 e A:1023 delegam aquisição e escrita, então o ponto seguro depende dessas implementações [nao verificado].

**Ordem invertida.** Entre criação e edição, a ordem explícita donos → Ausência existente → TipoAusencia coincide (A:503,539–563,801–805). A entrega Empresa é condicional aos donos já travados (A:122–123), portanto a sequência completa depende do chamador [nao verificado]. Simultaneidade e impactos reais em produção [nao verificado].

**Leitura realizada:** A:1–1153, com dois comandos. Chamadores externos, implementações de `travar_entrega`, `trava_na_ordem`, `invalidar_fechamento`, `ChamadoColaborador.abrir`, `transicionar_com_pauta`, modelos, sinais e catálogo [nao verificado nesta leitura].

## 20/12 16:50 · sessao 68da31f5a749 · - · - · origem=Ronald (tmux)

Leitura integral de `app/ponto/services/justificativa.py:1–763`, em dois comandos. Resultados e referências encaminhados ao agente principal.

O principal ponto encontrado é que aprovação e materialização travam o universo calculado antes da releitura da justificativa, mas descartam o dono originalmente identificado (`app/ponto/services/justificativa.py:276–320,332–335,690–691`). A rejeição pendente verifica expressamente a identidade do dono após a trava (`app/ponto/services/justificativa.py:521–523`).

A possibilidade de alteração concorrente desse dono e a ocorrência efetiva de inversões em produção permanecem [nao verificado].

## 20/12 16:50 · sessao 6a8b8a4e54db · - · - · origem=Ronald (tmux)

Leitura concluída em `app/ponto/services/ausencia.py:1141–2053`, com os resultados enviados ao agente principal.

Destacam-se o backfill, que trava AgendamentoFerias e PeriodoAquisitivo antes de Ausencia (`1939–1942`), e as portas de férias que recebem o cadastro do agendamento antes de travar os donos (`1608–1625`, `1720–1724`, `1749–1754`).

A ordem interna dos auxiliares, as travas dos sinais e a simultaneidade em produção dependem da consolidação das demais leituras. Nenhum arquivo foi alterado.

## 20/12 16:48 · sessao 5a9a0f6ca04f · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | próximo: completar as cadeias de escrita indireta e confrontar as ordens com as demais partes da MAPA-TRAVAS | onde: app/ponto/services/cartorio.py:1084, app/ponto/services/cartorio.py:2449

## 1. Mapa das travas

**Entrega parcial dentro do teto de oito comandos.** A leitura encontrou caminhos distintos para a lavra conforme as travas existentes no momento da chamada. A ordem global de todos os escritores ainda está [nao verificado].

### Sequências de referência

As sequências abaixo integram a tabela. As travas condicionais dependem do ramo efetivamente executado.

| Referência | Entidades na ordem de aquisição |
|---|---|
| **J — julgamento ordinário com `reler_lote=True`** | Empresa (`select_for_update(no_key=True)`, `app/folha/export.py:612`) → Colaborador (`select_for_update(no_key=True)`, `app/chamados/models.py:3304`) → releitura das células (`app/ponto/services/cartorio.py:1101`) → escritas condicionais de CelulaDia e chamados durante o julgamento (`app/ponto/services/cartorio.py:1122`, `app/ponto/portas/celula.py:1564`). |
| **I — julgamento unitário com ordem inversa detectada** | Colaborador previamente travado → julgamento ordinário sem adquirir Empresa, quando admitido (`app/ponto/services/cartorio.py:1067`, `1090`, `2449`). Se a lavra exigir a trava da entrega, retorna pelo `on_commit` para uma nova execução (`app/ponto/services/cartorio.py:2458`, `2468`, `2528`). |
| **F — fechamento do fio** | Colaborador → DisputaSupervisao → ChamadoColaborador, por PK dentro de cada grupo (`app/chamados/models.py:3304`, `3315`, `3331`). A PerguntaDisputa é travada explicitamente quando informada (`app/chamados/models.py:3338`). Em `fechar_o_fio_do_dia`, a chamada inicial não informa `perguntas`, e o fechamento destas ocorre depois, por `fechar_por_admin` (`app/ponto/services/veredito_celula.py:200`, `218`). SQL terminal desse fechamento [nao verificado]. |
| **P — pauta decorrente de fechamento recusado** | Após a transição do chamado, ContadorPauta do DP (`app/pautas/services.py:374`, `375`) → advisory transacional das âncoras ordenadas (`app/chamados/services/fecho_runtime.py:130`, `133`, `92`) → INSERT Pauta (`app/pautas/services.py:203`) → UPDATE do ContadorPauta já travado (`app/pautas/services.py:392`). |
| **M — efeito mensal da lavra** | Após commit, Empresa → Colaborador → releitura do colaborador, repetindo a aquisição se a empresa mudou (`app/ponto/services/fechamento.py:2282`, `2324`, `2325`, `2326`). Em seguida, recálculo mensal, com `select_for_update` de FechamentoMensal no ramo indicado em `app/ponto/services/fechamento.py:1192`. Demais escritas terminais do mensal [nao verificado]. |

Dentro de **J**, a ordem relativa entre CelulaDia e os escritores de chamados varia. Há fechos antes da lavra (`app/ponto/services/cartorio.py:1872`, `1900`) e fechos ou fabricação de perguntas depois da lavra (`app/ponto/services/cartorio.py:1137`, `1180`, `2235`, `2260`).

### Tabela por porta de entrada

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos externos e outbox | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `julgar_celula` | **J** ou **I**, com CelulaDia por UPDATE e fechos/emissões condicionais. | `cartorio.py:1073`, `1091`, `2504`, `2516` | Parcial. Relê célula, conserva a instância de Colaborador recebida (`1100–1102`, `1122`). | EventoCelula e UPDATE juntos (`app/ponto/portas/celula.py:1563–1566`), efeito **M**, adiamento `on_commit` (`2458`). Push [nao verificado]. | Registro de C e Empresa, detecção da ordem inversa (`2449`), precedência (`1299`). | Serviço público, ambos (`app/ponto/signals.py:114`, `app/ponto/services/vigia_de_hora.py:183`). |
| `julgar_colab` com `reler_lote=True` | **J**, podendo acrescentar **F** e **P**. Não possui a mesma proteção de **I** quando chamado diretamente com uma lista comum (`cartorio.py:1080`, `1090–1102`). | `cartorio.py:1073`, `1277` | Parcial (`1101`, `1337`). | Outbox e efeito **M** pela escrita de célula. Fechos em atomic (`1137`, `1872`, `1900`, `2004`, `2260`). | Registro de C/Empresa e precedência (`1075`, `1099`, `1299`). | Serviço público, ambos (`app/ponto/management/commands/processar_cartorio.py:69`, `app/escala/regua_defesa.py:690`). |
| `julgar_colab` com `reler_lote=False`, padrão | Pode começar por UPDATE CelulaDia, por fecho de chamado, ou adquirir Empresa posteriormente quando necessário à competência (`cartorio.py:1016`, `1122`, `1422`, `1872`, `2235`). | Atomic da aquisição da Empresa, dos fechos e da escrita de célula (`1073`, `1137`, `app/ponto/portas/celula.py:1563`). | Não, quanto à seleção recebida. Insumos são consultados no corpo, sem aquisição inicial obrigatória de C (`1084`, `1337`). | Outbox, efeito **M** e **P** condicionais. | Precedência (`1299`). Guarda inicial obrigatória de C ausente neste ramo (`1084`). | Serviço público. Chamador concreto em `app/ponto/management/commands/celula_veredito_velho.py:172`. |
| `aplicar_precedencia_na_celula` | UPDATE CelulaDia → INSERT EventoCelula (`cartorio.py:2408–2416`, `app/ponto/portas/celula.py:1852`, `1564–1566`). | Atomic do escritor de célula (`app/ponto/portas/celula.py:1563`). Na chamada unitária, savepoint em `cartorio.py:2516`. | Não como garantia própria. Lê `cel.colaborador` recebido (`2408`). | Outbox e efeito **M**, conforme campos escritos (`app/ponto/portas/celula.py:1562–1577`). | Sem conferência própria de C (`2407–2417`). | Serviço. Chamador produtivo localizado em `cartorio.py:2523`. |
| Cron `processar_cartorio --apply` | **J**, fechos **F/P** e efeito **M** condicionais. | `cartorio.py:1073`, `1277`, por chamada de colaborador. | Parcial. Colaborador e seleção prévios à trava, células relidas (`app/ponto/management/commands/processar_cartorio.py:62–71`, `cartorio.py:1101`). | Outbox e efeito mensal. | `reler_lote=True` (`processar_cartorio.py:71`). | Cron declarado em `app/config/crons.py:671`. |
| Cron `vigia_de_hora` | Advisory de sessão por empresa (`app/ponto/services/vigia_de_hora.py:146–149`) → **J** por unidade julgada. | Atomic da unidade em `cartorio.py:1073`; advisory liberado em `vigia_de_hora.py:189`. | Parcial. Filtros de desligamento, isenção e marcos anteriores ao julgamento (`vigia_de_hora.py:166–183`). | Outbox, efeito mensal e `_emitir_no_prazo` (`186`). Cadeia terminal deste último [nao verificado]. | Exclusão entre execuções do vigia e guardas de J. | Cron de dez em dez minutos (`app/config/crons.py:402`). |
| Comando `lavrar_status_competencia` | UPDATE CelulaDia, quando o status falta e a impressão coincide (`cartorio.py:1009`, `1666–1668`, `app/ponto/portas/celula.py:1717`, `1564`). | Atomic da escrita da célula (`app/ponto/portas/celula.py:1563`). | Não sob trava inicial de C. Lê colaborador e células antes da chamada (`app/ponto/management/commands/lavrar_status_competencia.py:53–57`). | Alteração exclusiva de status não acorda consumidor (`app/ponto/portas/celula.py:1714–1717`). | Comparação de impressão, status ausente (`cartorio.py:1002–1011`, `1665`). | Comando registrado em `app/config/crons.py:1515`. Disparo efetivo [nao verificado]. |
| Comando `celula_veredito_velho` | Sequência variável de `julgar_colab` sem releitura inicial. Pode acumular travas de células, chamados e Empresa dentro do atomic externo (`app/ponto/management/commands/celula_veredito_velho.py:155`, `172–173`). | Atomic externo em `155`. | Não quanto à seleção recebida (`168–173`). | Intercepta a lavra (`152`), chama recálculo da frota (`176`). Efeitos finais e rollback do comando [nao verificado]. | Ordena colaboradores por PK (`166`). | Comando. Execução produtiva [nao verificado]. |
| Comando `rejulgar_ausencia_em_folga` | **J/I**, conforme contexto recebido. | `cartorio.py:2504–2508`. | Parcial, conforme J/I. | Outbox e M. | `forcar=True` (`app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`). | Comando. Cron [nao verificado]. |
| Comando `curar_residuo_bug115` | **J/I**. | `cartorio.py:2504–2508`. | Parcial. Passa `ch.colaborador` (`app/ponto/management/commands/curar_residuo_bug115.py:146`). | Outbox e M. | `forcar=True` (`146`), guardas de J/I. | Comando. Cron [nao verificado]. |
| `furos_sem_cobranca.cobrar`, via `cobrar_furos_sem_cobranca` | **J/I** por dia (`app/ponto/services/furos_sem_cobranca.py:128`). | Atomic do julgamento unitário. | Parcial. Seleção anterior à chamada [nao verificado]. | Outbox, M e emissões. | `forcar=True` (`128`), guardas de J/I. | Comando localizado em `app/ponto/management/commands/cobrar_furos_sem_cobranca.py:18`. |
| `regua_defesa.rejulgar_furos_do_vinculo`, chamado por `desfazer_corroboracao` | **J** direto, usando `reler_lote=True`. Travas herdadas do escritor da régua [nao verificado]. | `cartorio.py:1073`, `1277`. | Parcial. Seleção dos furos pelo vínculo anterior à trava (`app/escala/regua_defesa.py:684–691`). | Outbox, M e cobranças. | `reler_lote=True` (`691`). | Pessoa, pela desfazenda da corroboração (`723`). |
| `cobrar_dia`, pela view de cobrança | Trilha → **J/I** → eventual repasse de órfãos a disputa (`app/chamados/services/cobrar_dia.py:39–49`). Travas terminais do repasse [nao verificado]. | Atomic do julgamento. Atomic do repasse [nao verificado]. | Parcial. Consulta o dia novamente após a lavra e o repasse (`45`, `53`). | Outbox, M, repasse com `notificar=True` (`49`). Momento da notificação [nao verificado]. | Toque explícito `forcar=True, toque=True` (`41`). | Pessoa (`app/chamados/views_cobrar.py:347`). |
| `reconciliar_apos_vinculo` | **J/I** (`app/colaboradores/services/pos_vinculo.py:80`). | Atomic da unidade. Contexto externo [nao verificado]. | Parcial. | Outbox e M. | `forcar=True` (`80`). | Pessoa e comando, chamadas em `app/ponto/views.py:3578`, `app/colaboradores/services/vinculo.py:373`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:238`. |
| `_o_chao_do_dia_mudou`, reescrita de célula | Escritas anteriores da grade → **J/I** (`app/ponto/portas/celula.py:547`). Travas acumuladas anteriormente dependem do escritor. | A lavra integra a reescrita (`544–549`); atomic completo de cada origem [nao verificado]. | Parcial. | Rejuncão e reavaliação por `on_commit` (`619–626`). | Exclusão de decisões humanas em determinados ramos (`538–542`), guardas J/I. | Ambos [nao verificado quanto à enumeração completa das origens]. |
| Signal `post_save` de Batida | INSERT/UPDATE Batida → **J/I** (`app/ponto/registro_batida.py:223`, `app/ponto/signals.py:167–171`). Trava de FK do INSERT e momento da validação [nao verificado]. | Atomic da unidade; pode herdar atomic do escritor. | Parcial. A instância vem do signal (`171`). | `engolir`, outbox e efeito mensal (`app/ponto/signals.py:102–114`, `app/ponto/registro_batida.py:239–241`). | Evita julgamento recursivo (`signals.py:104`). | Batida de chão e demais escritores de Batida (`signals.py:90–95`). |
| Signal `post_delete` de Batida | DELETE anterior → **J/I** (`app/ponto/signals.py:174–176`). | Atomic herdado, se existir, e atomic da lavra. | Parcial. | `engolir`, outbox e M (`102–114`). | Evita recursão (`104`). | Origem exata [nao verificado]. |
| Signal `post_save` de Ausencia | Escrita Ausencia anterior → **J/I**, conforme as travas do escritor (`app/ponto/signals.py:179–183`). | Atomic herdado e atomic da lavra. | Parcial. | `engolir`, outbox e M (`102–114`). | Registro de travas consultado pela unidade (`cartorio.py:2449`). | Origem humana/automática do save [nao verificado por porta]. |
| Signal `post_delete` de Ausencia | DELETE anterior → **J/I** (`app/ponto/signals.py:186–188`). | Atomic herdado e atomic da lavra. | Parcial. | `engolir`, outbox e M. | Evita recursão (`104`). | Origem [nao verificado]. |
| Signal `post_save` Justificativa | Escrita Justificativa → **J/I** (`app/ponto/signals.py:197–204`). | Pode abrir savepoint quando rejeição do DP (`108–112`, `202–204`). | Parcial. | `engolir`, outbox e M. | Evita recursão, isolamento condicional. | Pessoa ou automático (`201`). |
| Signal de ChamadoColaborador | Escrita Chamado → **J/I** (`app/chamados/signals.py:234–241`). | Atomic herdado [nao verificado], atomic da lavra. | Parcial. | Outbox/M; demais efeitos do receiver [nao verificado]. | Guarda da unidade (`cartorio.py:2449`). | Signal disparado por escrita de chamado. |
| `chamados.reconciliador` | **J/I** (`app/chamados/reconciliador.py:899`, `901`). Travas anteriores e posterior sequência do reconciliador [nao verificado]. | Atomic da unidade. | Parcial. | Outbox/M. | Guardas J/I. | Origem do chamador [nao verificado]. |
| View `veredito_celula_view`, ação `trabalhou` | Colaborador → Batida, se flip (`app/ponto/services/flip_batida.py:23–24`), ou INSERT Batida (`app/ponto/registro_batida.py:223`) → recompute → **F** → CelulaDia, se lavra humana → fechos **P**. Julgamentos por signal podem intercalar-se (`app/ponto/services/veredito_celula.py:367`, `484`, `490`, `498`, `524`, `236`, `241`). | `veredito_celula.py:365`, por dia da view (`app/ponto/views.py:3566`). | Parcial. Empresa e situação relidas, célula e marcos consultados depois de C (`371`, `384`, `app/chamados/services/trava_do_colaborador.py:146–151`). | Outbox/M, trilha dentro do atomic (`532`). | `empresa_relida_na_instancia`, tranca do dia (`371–374`). | Pessoa (`app/ponto/views.py:3518`, `3567`). |
| View `veredito_celula_view`, `faltou/justificado` | Colaborador → Ausencia existente (`select_for_update`, `app/ponto/services/ausencia.py:541`, `549`, `562`) ou criação → signal **I/J** → **F** → CelulaDia e **P** condicionais (`veredito_celula.py:367`, `505`, `524`). | `veredito_celula.py:365`, `ausencia.py:499`. | Parcial. Empresa/situação e marcos relidos. Ausência existente consultada sob trava (`ausencia.py:541–563`). | Outbox/M e trilha. | `empresa_relida_na_instancia`; `_travar_donos` reconhece C preexistente e evita adquirir Empresa depois dele (`ausencia.py:120–125`). | Pessoa (`app/ponto/views.py:3567`). |
| Serviço público `veredito_celula` | Mesmas sequências dos dois ramos anteriores, conforme veredito (`349`, `385`, `499`). | `365`. | Parcial (`371`, `384`). | Outbox/M e trilha (`532`). | `empresa_relida_na_instancia`. Guarda de tranca e motivo condicionada a `motivo is not None` (`372–383`). | Chamador humano ou interno (`app/ponto/views.py:3567`, `app/ponto/services/declarar_dia.py:215`). |
| View `veredito_celula_view`, ação de horário | Colaborador → escritores de validação, correção, recusa, encerramento ou justificativa (`veredito_celula.py:260`, `289`, `300`, `305`, `310`, `333`, `345`). Ordem terminal completa [nao verificado]. | `veredito_celula.py:259`. | Parcial. Relê Empresa/situação, pergunta e justificativa após C (`261`, `269`, `322`). | Nota no encerramento (`293`). Outros efeitos [nao verificado]. | `empresa_relida_na_instancia`, tranca e competência entregue (`261–267`), validação de pergunta viva (`278`). | Pessoa (`app/ponto/views.py:3535–3551`). |
| Serviço público `resolver_horario` | Mesma sequência da ação de horário acima (`veredito_celula.py:249–346`). | `259`. | Parcial. | Conforme escritor despachado [nao verificado]. | Guardas em `261–279`, `322–329`. | Chamado pela view (`app/ponto/views.py:3551`). |
| `fechar_o_fio_do_dia` | **F** → fechamento das perguntas → CelulaDia, se recebe veredito → transição dos chamados, eventualmente **P** (`veredito_celula.py:193`, `200`, `218`, `236`, `241`). | Atomic do chamador exigido pela trava (`app/chamados/models.py:3290`). | Parcial. Consulta candidatas após C e relê vivos após fechar perguntas (`195`, `199`, `208`, `240`), sem reler cadastro completo do colaborador. | Nota e lavra dentro do ato (`233–244`); outbox/M e P condicionais. | Trava explícita de C e `pergunta_viva` sob trava (`193`, `208`). | Serviço chamado pelo Resolver, declaração e validação (`524`, `app/ponto/services/declarar_dia.py:206`, `app/chamados/services/validacao.py:571`). |
| `declarar_dia`, falta | Colaborador → Ausencia → sequência de veredito e **F/P** (`app/ponto/services/declarar_dia.py:215`). | `veredito_celula.py:365`. | Parcial. Pré-checagem do lote antes da escrita (`declarar_dia.py:160`); veredito relê Empresa/situação. | Outbox/M e trilha. | Guardas do veredito, com `motivo` omitido (`215–216`). | Serviço de declaração. Chamador HTTP/API de falta [nao verificado]. |
| `declarar_dia`, folga | Colaborador → FolgaDia por `get_or_create` → relavra da grade → **F/P** (`declarar_dia.py:190–206`, `app/escala/folgas.py:356–360`). Trava FK do vínculo e travas da regeneração [nao verificado]. | `declarar_dia.py:188`, `app/escala/folgas.py:353`. | Parcial. Vínculo escolhido antes da trava (`declarar_dia.py:182`). | Escrita de folga e fecho do fio no mesmo atomic (`188–209`); efeitos da relavra condicionais. | Veto de precedência (`app/escala/folgas.py:354`), trava C e guardas do fio. | Serviço chamado pela validação (`app/chamados/services/validacao.py:596`). |
| Validação de resposta indicando folga | Colaborador → Disputa → Chamado → carimbo de Pergunta → `fechar_o_fio_do_dia`, quando já folga. Caso contrário, carimbo seguido de `declarar_dia` e relavra (`app/chamados/services/validacao.py:555–571`, `589–604`). | `validacao.py:556`, `589`. | Parcial. Teste de folga anterior à aquisição de C (`555`). | Fecho e eventual P no ato; trilha em `572` ou `605`. | `trava_na_ordem`, universo de abertas (`560–562`, `592–594`). | Validação humana ou automática [nao verificado quanto aos chamadores desta função]. |

Os nomes abreviados `cartorio.py` e `veredito_celula.py` na tabela remetem aos dois arquivos de `app/ponto/services/` definidos no escopo.

## 2. Pares com ordem invertida

### A. Empresa × Colaborador

| Porta A | Porta B | Situação |
|---|---|---|
| `julgar_celula` ordinário, Empresa → Colaborador (`cartorio.py:1093–1100`). | `julgar_colab` direto, com Colaborador já adquirido pelo chamador ou por fecho anterior, seguido de aquisição tardia de Empresa (`cartorio.py:1080`, `1067–1076`, `1422`, `1872`). | Inversão condicional. O tratamento de `ordem_inversa` depende da seleção unitária. Confirmar os chamadores que mantêm C ao entrar no lote direto. Concorrência efetiva em produção [nao verificado]. |
| `julgar_celula` ordinário, Empresa → Colaborador (`1093–1100`). | `veredito_celula` e `resolver_horario` começam por Colaborador (`veredito_celula.py:367`, `260`). | A sequência inversa completa C → Empresa não está demonstrada por essas duas portas. A lavra unitária detecta a situação (`cartorio.py:2449`), e a criação de ausência evita aquisição tardia de Empresa (`app/ponto/services/ausencia.py:122`). Demais subchamadas [nao verificado]. |

### B. Colaborador × CelulaDia

| Porta A | Porta B | Situação |
|---|---|---|
| `processar_cartorio`, Colaborador → UPDATE CelulaDia (`cartorio.py:1100`, `2235`, `app/ponto/portas/celula.py:1564`). | `celula_veredito_velho`, possível UPDATE CelulaDia → Colaborador em fechamento posterior à lavra, dentro do atomic externo (`app/ponto/management/commands/celula_veredito_velho.py:155`, `172`; `cartorio.py:1125–1139`, `2235`). | Caminho candidato à inversão. Depende de alcançar escrita de célula sem aquisição anterior de C e depois alcançar o fecho. Execução concorrente em produção [nao verificado]. |
| `julgar_celula`, Colaborador → CelulaDia (`cartorio.py:1100`, `2235`). | Reescrita da grade → julgamento síncrono (`app/ponto/portas/celula.py:356`, `547`). | A reescrita pode anteceder o julgamento. Falta certificar a trava de C na entrada de cada reescritor e a duração do atomic. Inversão efetiva [nao verificado]. |

### C. ContadorPauta × Pauta

No agrupador do fechamento recusado, a ordem demonstrada é ContadorPauta → advisory por âncora → Pauta → atualização do contador já adquirido (`app/chamados/services/fecho_runtime.py:130–141`, `app/pautas/services.py:203–211`, `375`, `392`).

O confronto com chamadores diretos de `escrever`, que faz INSERT Pauta antes de `lavrar` o contador, depende da leitura dos demais escritores de Pauta e das FKs. Uma inversão conflitante entre as mesma

[truncado em 20000 de 30627 caracteres]

## 20/12 16:48 · sessao f55f057c2b4c · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: Code executar teste e mutante | onde: app/ponto/tests/test_tela_gestao_he_filtros.py:397

### D1 — Correção

```diff
diff --git a/app/ponto/tests/test_tela_gestao_he_filtros.py b/app/ponto/tests/test_tela_gestao_he_filtros.py
--- a/app/ponto/tests/test_tela_gestao_he_filtros.py
+++ b/app/ponto/tests/test_tela_gestao_he_filtros.py
@@ -394,5 +394,5 @@
         ExportacaoDominio.registrar(self.emp, 8, 2026, self.admin, '08.txt', 'TXT\n')
         relatorios = self.client.get(reverse('relatorios:index'))
         self.assertContains(relatorios, f'href="{reverse("ponto:gestao_he")}"')
-        self.assertContains(relatorios, 'As competências corrente e anterior já foram entregues.')
+        self.assertContains(relatorios, 'As competências corrente e anterior já foram pagas.')
         self.assertNotContains(relatorios, 'Nenhum dia sem decisão')
```

Preservadas a exigência da frase completa e a asserção negativa da linha 398.

### D2 — Censo literal

Busca executada em `app/`:

```bash
rg -n -F 'As competências corrente e anterior já foram entregues.' .
```

- Antes da cura: uma ocorrência, `app/ponto/tests/test_tela_gestao_he_filtros.py:397`.
- Depois da cura: zero ocorrências.

### D3 — Prova

- `ast.parse` com `PYTHONDONTWRITEBYTECODE=1`: OK.
- `git diff --check`: OK.
- Diff restrito a uma substituição na linha 397 de `app/ponto/tests/test_tela_gestao_he_filtros.py`.

### Mutante de produção

Restaurar a expressão antiga no template. Bloco conferido com `git apply --check`.

```diff
diff --git a/app/templates/relatorios/index.html b/app/templates/relatorios/index.html
--- a/app/templates/relatorios/index.html
+++ b/app/templates/relatorios/index.html
@@ -126,7 +126,7 @@
             {% for recorte in he.recortes %}
               {% if recorte.pendentes %}<br><b style="color:#b91c1c;">{{ recorte.pendentes }} dia(s) sem decisão</b> em {{ recorte.rotulo }}{% endif %}
             {% endfor %}
-          {% elif he.todas_pagas %}<br>As competências corrente e anterior já foram pagas.
+          {% elif he.todas_pagas %}<br>As competências corrente e anterior já foram entregues.
           {% elif he.tem_retrato %}<br><b style="color:#166534;">Nenhum dia sem decisão</b> nos retratos das competências ainda não pagas.{% endif %}
           {% if he and he.sem_retrato %}<br><span style="color:#92400e;">Não lavrado ainda:
             {{ he.sem_retrato|join:", " }}</span> — isto não é zero pendência.{% endif %}
```

**Teste que deve cair:** `GestaoHEFiltrosTest.test_RED_relatorios_limita_o_zero_ao_retrato_da_competencia_nao_entregue`, na asserção literal da linha 397. [nao verificado]

**Execução:** GREEN, morte do mutante e suíte inteira [nao verificado]. Certificação a cargo do Code e do verificador. [nao verificado]

## 20/12 16:47 · sessao 122b249c5be6 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as cadeias de escrita e confrontar com os escritores de cadastro e ponto | onde: app/chamados/services/contexto.py:70-78; app/chamados/services/abertura.py:166-198; app/chamados/services/fio.py:1847-1850

# MAPA-TRAVAS — LEITURA

**Entrega parcial após os 14 comandos autorizados.** Há uma ordem explícita das entidades de atendimento, portas que a respeitam localmente e decisões que continuam usando instâncias anteriores à aquisição da trava. A existência de uma ordem global abrangendo todas as entidades da obra permanece [nao verificado].

## 1. Convenções da tabela

Os caminhos abaixo são relativos a `app/`. Os nomes abreviados das entidades correspondem às seguintes aquisições efetivas.

| Entidade | Trava efetiva |
|---|---|
| Empresa (E) | `select_for_update(no_key=True)` — `folha/export.py:612` |
| Colaborador (C) | `select_for_update(no_key=True)`, por PK crescente — `chamados/models.py:3304` |
| DisputaSupervisao (D) | `select_for_update`, por PK crescente — `chamados/models.py:3313-3316` |
| ChamadoColaborador (Ch) | `select_for_update`, por PK crescente — `chamados/models.py:3329-3332` |
| PerguntaDisputa (P) | `select_for_update(of=('self',))`, por PK crescente — `chamados/models.py:3336-3339` |
| ContadorPauta (CP) | `select_for_update` — `pautas/services.py:375`. Também é travado pelo UPDATE de `pautas/services.py:392` |
| Ausencia (A) | `select_for_update(of=('self',))` — `ponto/services/ausencia.py:541` |
| FechamentoMensal (FM) | `select_for_update().get_or_create()` no ramo indicado em `ponto/services/fechamento.py:1192` |

Na tabela, `C → D → Ch → P` referencia as aquisições acima. A chamada correspondente de cada porta está indicada na própria linha.

**Guardas**

- `G` = `exigir_colaboradores_travados`, que confere o registro da transação corrente (`chamados/services/trava_do_colaborador.py:92-100`).
- `R` = `donos_relidos_sob_a_trava`, que executa G e relê Colaborador com Empresa (`chamados/services/trava_do_colaborador.py:103-143`).
- `R` também é alcançada por `dono_desligado_sob_trava` (`chamados/services/trilha_reabertura.py:8-15`).
- `Cerca` = veto de escrita de pergunta em competência entregue quando o ato cercado estiver ativo (`chamados/services/fio.py:1711-1759`).
- `NV` = [nao verificado].

**FKs relevantes**

| Escrita | Pais referenciados |
|---|---|
| Nascimento de Ch | C e, quando preenchida, CelulaDia (`chamados/models.py:51,65`) |
| Nascimento de D | C e Ch (`chamados/models.py:1970-1987`) |
| Nascimento de P | CelulaDia, D, C, Batida e Ch destino (`chamados/models.py:3013-3036,3043,4303`) |
| Reapontamento/rechaveamento de P | CelulaDia e Ch destino (`chamados/services/fio.py:1086-1105,1250-1265,1366-1377`) |
| EventoCelula | Identificadores inteiros de célula e colaborador (`escala/models.py:2018-2020`) |

As FKs acima identificam os pais sujeitos à conferência referencial. O modo, o momento efetivo da aquisição e a ordem das travas referenciais no banco implantado são [nao verificado]. Em particular, o INSERT no outbox EventoCelula possui IDs inteiros (`ponto/portas/celula.py:1515-1517`, `escala/models.py:2018-2020`).

## 2. Tabela de escritores e portas

### 2.1. Abertura, contexto e becos

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `abrir_chamado_local` | C pelo `criar`, seguido de INSERT Ch e FKs. Depois C → Ch nas escritas do ticket e contexto (`abertura.py:47,117-118`, `chamados/models.py:1165,1193`, `vinculos.py:114-117`, `contexto.py:101-104`) | Depende do chamador para `criar`; este serviço não abre atomic próprio (`abertura.py:19-121`, `chamados/models.py:3287-3290`) | Parcial. Situação conferida no nascimento, nome/empresa/posto vêm da instância recebida (`abertura.py:44,60-62`) | Push direto e GLPI direto; grava ticket após retorno (`abertura.py:76-118`) | R indireta por recusa de nascimento (`chamados/models.py:1166`) | Pessoa |
| `abrir_chamado_para_colaborador` | C → INSERT Ch; FKs conforme nascimento (`abertura.py:166,177`, `chamados/models.py:1193`) | `abertura.py:159-208` | Parcial. Dedup depois de C; nome, empresa e posto da instância recebida (`abertura.py:170-198`) | Auditoria dentro; toque após bloco local (`abertura.py:201-211`) | R indireta, dedup, catálogo (`abertura.py:151-155,168-175`) | Pessoa/DP |
| `anotar_contexto` | C → Ch → UPDATE Ch (`contexto.py:77-78`, `chamados/models.py:529-541`) | `contexto.py:75` | Não. JSON e chaves faltantes calculados antes (`contexto.py:70-74`) | Save; signals herdados, extensão NV (`contexto.py:78`) | Chaves e idempotência (`contexto.py:69-73`) | Serviço |
| `renovar_contexto` | C → Ch → UPDATE Ch (`contexto.py:103-104`, `chamados/models.py:541`) | `contexto.py:101` | Não. JSON e comparação antes (`contexto.py:97-100`) | Save; extensão NV (`contexto.py:104`) | Chaves, `decide_por` (`contexto.py:89-100`) | Serviço |
| `retirar_contexto` | C → Ch → UPDATE Ch (`contexto.py:126-127`, `chamados/models.py:541`) | `contexto.py:124` | Não. Presença e retirada antes (`contexto.py:118-123`) | Save; extensão NV (`contexto.py:127`) | Presença da chave (`contexto.py:119-121`) | Serviço |
| `fundir_contexto` | C → Ch → UPDATE Ch (`contexto.py:162-163`, `chamados/models.py:541`) | `contexto.py:160` | Não. União inteira antes (`contexto.py:144-159`) | Save; extensão NV (`contexto.py:163`) | União e ausência de chave (`contexto.py:146-157`) | Serviço |
| `fechar_beco` | C → D → Ch, incluindo disputas abertas e chamados vivos; depois escritas do resolver e fecho (`becos.py:53-61`, `disputa_emissao.py:2194-2201`) | `becos.py:43`; Cerca em `:67` | Parcial. D relida, lista `res` escolhida antes da trava (`becos.py:44-59`) | Resolvers e retenções dentro (`becos.py:57-71`) | Cerca e `pode_fechar` (`becos.py:60,67`) | Cron/evento (`becos.py:5-9`) |
| `fechar_beco_da_disputa` | Mesma cadeia de `fechar_beco` (`becos.py:86-92`) | Do serviço chamado (`becos.py:43`) | Parcial. Classificação antecede chamada (`becos.py:86-92`) | Entrada por evento pós-commit (`chamados/signals.py:253-265`) | `_EM_CURSO`, classificação, Cerca (`becos.py:84-92,67`) | Evento |

### 2.2. Ações humanas de disputa

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `acao_validar_pergunta` | C → D → Ch → P no plantio. Continuação para ponto/ausência NV (`acoes_disputa.py:20-24`, `materializacao.py:2353-2354`) | `validacao.py:748-800` | Sim para pergunta, resposta, cartão e universo do plantio; cadastro integral NV (`materializacao.py:2356-2368`, `validacao.py:755-789`) | Plantio e efeitos seguintes NV | Conferência do plantio; resposta esperada (`validacao.py:755-789`) | Pessoa |
| `acao_recusar_pergunta` | C; reabertura e UPDATE P pelo lote (`acoes_disputa.py:93-95`, `validacao.py:1007-1008`, `disputa_emissao.py:1851,1890`, `chamados/models.py:4104-4106`) | `validacao.py:1007`, `disputa_emissao.py:1847` | Parcial; restante da releitura da recusa NV | Outbox pelo lote (`disputa_emissao.py:1891`) | G no lote (`disputa_emissao.py:1852`) | Pessoa |
| `corrigiveis_sob_a_trava` | C → D → Ch (`acoes_disputa.py:111`) | Exige atomic do chamador (`acoes_disputa.py:105-108`) | Sim quanto à disputa anunciada (`acoes_disputa.py:112-117`) | A função devolve queryset/recusa (`acoes_disputa.py:114-117`) | Identidade da disputa | Pessoa |
| `acao_regularizar_disputa` | C → D → Ch → P por pergunta; plantio/fecho seguintes NV (`acoes_disputa.py:140-148`, `materializacao.py:2353-2354,2473-2494`) | Atomic por pergunta (`materializacao.py:2473`) | Parcial. Primeira guarda feita antes; pergunta e Empresa relidas no plantio (`acoes_disputa.py:140`, `materializacao.py:2479-2483`) | Log e pushes após serviço (`acoes_disputa.py:153-170`) | Conferência universo, R no plantio | Pessoa | [nao verificado]
| `nucleo_pedir_confirmacao_ancora` / `acao_pedir_confirmacao_ancora` | C → D → Ch → P pelo repasse; INSERT/UPDATE de D e nascimento P (`acoes_disputa.py:196,214`, `disputa_emissao.py:1493,1534-1554`) | `disputa_emissao.py:1492` | Parcial. Status do chamado relido, categoria inicialmente lida antes (`disputa_emissao.py:1486-1498`) | Push no bloco do serviço; log na casca (`disputa_emissao.py:1560`, `acoes_disputa.py:199`) | R e confirmação do universo | Pessoa | [nao verificado]
| `acao_iniciar_disputa_orfaos` | C → D → Ch → P pelo repasse (`acoes_disputa.py:229-231`, `disputa_emissao.py:1114-1121`) | `disputa_emissao.py:1174` | Parcial. Candidatos selecionados antes (`acoes_disputa.py:225-226`); filtros posteriores no serviço (`disputa_emissao.py:1191-1198`) | Push no repasse; auditoria na casca (`disputa_emissao.py:1458`, `acoes_disputa.py:237`) | R e confirmação do universo | Pessoa | [nao verificado]
| `acao_reabrir_disputa_admin` | C → D → Ch → P pelo repasse; reabertura D/Ch, INSERT P (`acoes_disputa.py:273-282`, `disputa_emissao.py:1114-1121`) | `acoes_disputa.py:272-284` | Parcial. Ch relido; disputa fechada escolhida antes (`acoes_disputa.py:258-274`); interior de `reabrir_admin` NV | Nota, pushes e log depois do bloco (`acoes_disputa.py:290-317`) | Admin, motivo, justificativa, universo | Pessoa | [nao verificado]
| `acao_corrigir_resposta` | C → D → Ch; resposta C → Ch → escrita P. Plantio posterior C → D → Ch → P (`acoes_disputa.py:410-427,438-443`, `disputa_emissao.py:1669,1734-1740`, `materializacao.py:2353`) | `acoes_disputa.py:406-429`, depois atomic da validação | Sim para pergunta e recusa da correção; cadastro integral NV (`acoes_disputa.py:412-415`) | Nota e resposta juntas; validação posterior (`acoes_disputa.py:420-443`) | Guarda repetida; G/R no core | Pessoa |

### 2.3. Emissão e resposta de disputa

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `disputa_para_declaracao` | C → D abertas → Ch vivos; UPDATE D ou nascimento Ch/D (`disputa_emissao.py:577,619,643,683`) | `disputa_emissao.py:575` | Parcial. Situação pela R, disputa consultada depois de C (`disputa_emissao.py:578-582`) | Restante da cascata NV | R indireta | Pessoa/declaração (`disputa_emissao.py:665`) |
| `criar_ou_atualizar_disputa` | C → D → Ch, ou C → D → Ch → P no ramo de estoque/repasse (`disputa_emissao.py:708-714,1114-1121`); UPDATE D/INSERT D, emissão P (`disputa_emissao.py:748-775`) | Decorador `disputa_emissao.py:718` | Parcial. R atualiza dono, motivos e contexto chegam prontos (`disputa_emissao.py:720,742-769`) | Push chamado dentro do atomic (`disputa_emissao.py:779-782`) | R, universo, rollback de emissão recusada | Cron/evento/serviço | [nao verificado]
| `gerar_perguntas_disputa` | Cada nascimento/reuso pega C; dependendo do reuso, D → Ch → P (`chamados/models.py:3501-3507,3614-3617`). Reate posterior tem atomic próprio (`disputa_emissao.py:497-500`) | `chamados/models.py:3468,3501`; reate em `disputa_emissao.py:497` | Parcial. Opções de Posto/Escala montadas antes da porta de nascimento (`disputa_emissao.py:351-362,466-480`) | Escrita de P; outbox e reate (`chamados/models.py:4331-4347`, `disputa_emissao.py:489-500`) | R no nascimento, dedup, contrato de saída | Serviço |
| `perguntar_entradas_pendentes` | Cadeia de geração por dia; UPDATE D do contexto ao final (`disputa_emissao.py:287-305`) | Atomic próprio do nascimento; atomic externo para todo conjunto NV | Parcial. Classificação da falta antecede chamada de geração (`disputa_emissao.py:290-303`) | Emissão e contexto | Guardas de geração; G local ausente (`disputa_emissao.py:287-305`) | Serviço |
| `criar_disputa_a_partir_de_chamados_orfaos` | C → D → Ch → P, por conjuntos; UPDATE D/INSERT Ch,D/P e análise dos chamados (`disputa_emissao.py:1114-1121,1275-1312,1419`) | `disputa_emissao.py:1174` | Parcial. Universo relido e conferido; filtro administrativo anterior e parte das instâncias recebidas (`disputa_emissao.py:1115-1125,1169,1191-1205`) | Push dentro do atomic (`disputa_emissao.py:1458`) | R e `UniversoMudouSobATrava`, rollback de repasse sem perguntas | Cron/pessoa | [nao verificado]
| `criar_disputa_ancora_de_chamado` | C → D → Ch → P no repasse; INSERT ou UPDATE D, INSERT P, UPDATE Ch (`disputa_emissao.py:1493,1534-1558`) | `disputa_emissao.py:1492` | Parcial. Status, disputa aberta e dedup relidos (`disputa_emissao.py:1494-1510`) | Push dentro (`disputa_emissao.py:1560`) | R e universo | Pessoa/serviço | [nao verificado]
| `responder_pergunta_disputa_core` | C → Ch destino/pai → UPDATE P e INSERT Decisão (`disputa_emissao.py:1657,1669,1734-1740`, `chamados/models.py:5331-5335`). Escape de ausência segue E → C → A quando ato independente, ou C já retida → A quando atomic externo (`materializacao.py:1127-1136`, `ponto/services/ausencia.py:115-125,499-504,541`) | Resposta em `disputa_emissao.py:1654`; ausência em `ponto/services/ausencia.py:499` | Sim quanto à pergunta, opções e vitalidade exigida; parcial para a ausência posterior (`disputa_emissao.py:1661-1690`, `materializacao.py:1123-1136`) | Outbox no registrar; resgate, ausência e nota depois do bloco local (`disputa_emissao.py:1765-1787`, `chamados/models.py:5351-5354`) | G, R, H4 opcional, vitalidade opcional | Pessoa |
| `responder_pergunta_disputa_core_da_entrada` | Mesma cadeia do core (`disputa_emissao.py:1791-1798`) | Do core | Igual ao core | Igual ao core | H4 ligado (`disputa_emissao.py:1797`) | Web/API/declaração |
| `reabrir_para_correcao` | Lote C por PK → INSERT decisões → UPDATE P em lote (`disputa_emissao.py:1850-1852,1872-1891`, `chamados/models.py:5335,4104-4106`) | `disputa_emissao.py:1847` | Parcial. Queryset reavaliado sob C, universo inicialmente escolhido antes (`disputa_emissao.py:1846-1868`) | Outbox dentro (`disputa_emissao.py:1891`) | G explícita; exclusão de desligados e vias terminais | Serviço |
| `responder_automaticamente` | C → UPDATE P/INSERT decisões pelo registrar (`disputa_emissao.py:1922-1937`, `chamados/models.py:5331-5335`) | `disputa_emissao.py:1917` | Sim quanto à pergunta e fechamento da disputa (`disputa_emissao.py:1924,1930`) | Outbox do registrar | G explícita (`disputa_emissao.py:1923`) | Evento/upload |
| `carimbar_resposta_pela_trilha` | C → escrita P/decisão (`disputa_emissao.py:1961-1972`, `chamados/models.py:5331-5335`) | `disputa_emissao.py:1958` | Sim quanto à pergunta (`disputa_emissao.py:1963`); cadastro integral NV | Outbox do registrar | G explícita (`disputa_emissao.py:1962`) | Serviço |
| `recobrar_questionario` | UPDATE Ch do prazo; C → Ch se atomic externo pelo gate de campo (`disputa_emissao.py:2015`, `chamados/models.py:529-541,645`) | Chamador NV | NV | Nota, FCM direto, auditoria (`disputa_emissao.py:2016-2034`) | Guarda de pendentes; extensão NV | Pessoa/supervisão |
| `reabrir_credor_de_pergunta_viva` | Invoca reabertura Ch e nota; aquisição depende do universo C/D/Ch externo (`disputa_emissao.py:2106-2110,2163-2175`) | Do chamador, conforme contrato local | Parcial. Credor consultado; pergunta recebida (`disputa_emissao.py:2121-2133`) | Nota no ato | C6, K6, limbo e guarda de competência (`disputa_emissao.py:2134-2162`) | Evento/backfill |
| `resolver_perguntas_por_chamado_resolvido` | C → D abertas → Ch chamados do universo; escritas P e fechamento posterior (`disputa_emissao.py:2194-2201`) | `disputa_emissao.py:2193`, herdado ou próprio | Parcial. Via de encerramento consultada antes (`disputa_emissao.py:2188-2190`); resto NV | Cerca e retenções dentro (`disputa_emissao.py:2201-2206`) | Cerca | Evento/cron/admin (`disputa_emissao.py:2183-2184`) |

### 2.4. Fábrica da célula

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `perguntar` | C → D → P no descarimbo; depois cadeia de emissão C/D/Ch/P (`relavra_via.py:234`, `fabrica_da_celula.py:170-176`, `disputa_emissao.py:708-714`) | Das portas chamadas | Parcial. Motivos recebidos como argumento (`fabrica_da_celula.py:160-176`) | Emissão e descarimbo | R/G das portas; extensão NV | Julgamento/lote |
| `perguntar_pela_celula` | Conforme ramo: descarimbo, C → CP/Pauta, ou emissão C → D → Ch → P (`fabrica_da_celula.py:203-222,383-394`) | Dos chamadores e portas | Parcial. Usa célula, situação e motivos disponíveis na entrada (`fabrica_da_celula.py:184-215`) | Push de disputa silenciado (`fabrica_da_celula.py:220-222`) | Adesão, vencimento, limbo exportado | Julgamento/evento | [nao verificado]
| `perguntar_por_eventos` | C já adquirida pelo consumidor → cadeia de `perguntar_pela_celula` (`chamados/reconciliador.py:1713-1717`, `fabrica_da_celula.py:299-303`) | `chamados/reconciliador.py:1713` | Sim para C e células atuais; demais inscrições cadastrais NV | Outbox e eventuais pautas, push silenciado na fábrica | Guardas da fábrica | Consumidor de eventos |
| `pauta_dp_do_limbo_exportado` | INSERT Pauta → CP pelo `lavrar` (`fabrica_da_celula.py:280-287`, `pautas/services.py:203-212,392`) | `pautas/services.py:175` | Não na própria porta quanto ao cadastro e dedup (`fabrica_da_celula.py:279-282`) | Pauta e contador na transação | `motivos_sem_pauta_do_limbo` | Julgamento/evento |
| `pauta_cadastro_sem_turno` | C → INSERT Pauta → CP UPDATE (`fabrica_da_celula.py:384-394`, `pautas/services.py:203-212,392`) | `fabrica_da_celula.py:383` | Parcial. Dedup relido; nome da instância recebida, falta de turno/premissa decidida antes (`fabrica_da_celula.py:386-393`) | Pauta e contador dentro | Dedup por colaborador/data | Julgamento/comando `lavrar_previsto_cego` (`escala/management/commands/lavrar_previsto_cego.py:82`) |

### 2.5. Fio

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `processar_post_fio`: validar | C → D → Ch → P, seguido do plantio (`fio.py:874-883`, `materializacao.py:2353-2354`) | `fio.py:870` | Sim para listagem, dono, fechamento e vitalidade (`fio.py:875-882`) | Validação dentro; auditoria da fechada depois (`fio.py:883-891`) | Conferência de cartão e disputa | Pessoa |
| `processar_post_fio`: recusar/corrigir/reabrir admin/âncora/órfãos | Delegação às portas da tabela 2.2 (`fio.py:781-783,807-809,837-840,910-913`) | Das portas delegadas | Conforme porta | Conforme porta | RBAC e guardas delegadas | Pessoa |
| `processar_post_fio`: regularizar | C → D → Ch → P por plantio (`fio.py:942`, `materializacao.py:2353-2354`) | Por pergunta (`materializacao.py:2473`) | Parcial. Resolução e resposta inicialmente conferidas antes (`fio.py:917-942`) | Push direto após serviço (`fio.py:950-966`) | Respostas presentes e universo do plantio | Pessoa | [nao verificado]
| `processar_post_fio`: resposta rápida DP | Nota; se houver transição terminal, cadeia do gate de Ch seguida de CP → advisory por âncora → INSERT Pauta (`fio.py:986-998`, `fecho_runtime.py:180-186,130-141,92`) | `fecho_runtime.py:180` para transição terminal; restante NV | NV para a transição; RBAC antes (`fio.py:986-990`) | Push direto depois (`fio.py:1001-1010`) | RBAC, gate de transição, coleta de recusas | Pessoa | [nao verificado]
| `processar_post_fio`: proposta de escala | Delega aplicação/recusa (`fio.py:768-779`) | NV | NV | NV | NV além do contrato da casca | Pessoa |
| `processar_post_fio`: geofence | Delega autorização/recusa (`fio.py:791-803`) | NV | NV | NV | RBAC antes da delegação (`fio.py:799-801`) | Pessoa |
| `reapontar_resolvedora` | C; sem colisão, Ch → UPDATE P. Com colisão, C → D → Ch → P; alteração das FKs conforme necessidade (`fio.py:1185,1220-1222,1045,1259-1265`) | `fio.py:1177`, sem savepoint | Sim para P e estado do destino; R para dono quando passa pela costura (`fio.py:1186,1049-1053`) | Save/lavra e outbox de célula anterior e nova (`fio.py:1262-1269`) | Dono do destino, fato livre, C6, R, não desligado | Serviço |
| `salvar_costura` | UPDATE P por `save`; FKs alteradas conforme campos (`fio.py:1104-1105`) | Atomic próprio quando religa célula; atomic exte

[truncado em 20000 de 34800 caracteres]

## 20/12 16:45 · sessao bece380863fc · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar o rastreio dos chamadores que conservam ContadorPauta travado depois de escrever Pauta | onde: app/chamados/services/fecho_runtime.py:130-142

# MAPA-TRAVAS — ORDEM-GLOBAL-CONTADORPAUTA

## 1. Resultado

**Existe inversão da ordem de aquisição entre Pauta e ContadorPauta.**

- Escrita comum de Pauta: Pauta → ContadorPauta. `app/pautas/services.py:203,211,238,270,295,317,392`.
- Fechamento E4B com recusas: ContadorPauta → advisory por competência → INSERT de Pauta. `app/chamados/services/fecho_runtime.py:130-142`.
- Emissão de pauta por cadastro sem turno: Colaborador → Pauta → ContadorPauta. `app/chamados/services/fabrica_da_celula.py:383-396`.
- A inversão envolvendo **o mesmo registro de Pauta**, necessária para caracterizar determinado ciclo de espera entre essas portas, permanece [nao verificado].
- Aquisição de Colaborador novo depois de adquirir ContadorPauta, considerando todos os chamadores externos do fechamento: [nao verificado].

Portanto, a existência de uma ordem global válida para todos esses escritores permanece [nao verificado].

## 2. Ordem central e alcance da guarda existente

Abreviações utilizadas nas tabelas:

| Símbolo | Entidade | Aquisição explícita pela porta central |
|---|---|---|
| C | Colaborador | `app/chamados/models.py:3304` |
| D | DisputaSupervisao | `app/chamados/models.py:3315-3319` |
| Ch | ChamadoColaborador | `app/chamados/models.py:3331-3333` |
| Q | PerguntaDisputa | `app/chamados/models.py:3338-3340` |
| P | Pauta | UPDATE/INSERT indicado em cada porta |
| CP | ContadorPauta | `app/pautas/services.py:375,392` |

`PerguntaDisputa.trava_na_ordem` exige transação aberta pelo chamador, admite uma trava anterior opcional de retrato HE e adquire C → D → Ch → Q, ordenando por PK dentro de cada classe. C usa `select_for_update(no_key=True)`. `app/chamados/models.py:3287-3342`.

A ordem está implementada dentro de cada chamada. A preservação dessa mesma ordem durante toda transação que realiza chamadas sucessivas depende do universo previamente travado. `app/chamados/models.py:3267-3272,3302-3340`.

### O que exatamente a guarda exige

| Função | Contrato constatado |
|---|---|
| `_registrar_travados` | Registra os C solicitados depois da aquisição central, por sentinela na fila `on_commit` da conexão. `app/chamados/models.py:3304-3306`; `app/chamados/services/trava_do_colaborador.py:74-84`. |
| `colaboradores_travados` | Recupera os IDs registrados na transação corrente. Fora de atomic, conjunto vazio. `app/chamados/services/trava_do_colaborador.py:55-62`. |
| `estampa_das_travas` | Distingue aquisições de transações diferentes, inclusive para o mesmo C. `app/chamados/services/trava_do_colaborador.py:65-71`. |
| `exigir_colaboradores_travados` | Confere inclusão dos IDs solicitados no registro corrente. Recusa por exceção quando falta algum. Conjunto vazio passa. `app/chamados/services/trava_do_colaborador.py:92-100`. |
| `donos_relidos_sob_a_trava` | Confere a guarda e entrega C com Empresa relida. Recusa também ID registrado cuja linha está ausente. `app/chamados/services/trava_do_colaborador.py:103-143`. |
| `empresa_relida_na_instancia` | Atualiza Empresa e situação na instância de C recebida. `app/chamados/services/trava_do_colaborador.py:146-151`. |
| `entregar_dono_relido` | Atualiza a FK de C em cache ou entrega a instância relida integralmente. `app/chamados/services/trava_do_colaborador.py:154-159`. |
| `leitura_de_donos_do_ato` | Compartilha releituras por aquisição durante o ato. `app/chamados/services/trava_do_colaborador.py:20-30,113-123`. |

A guarda verifica o registro de C. A ordem relativa de CP, P, Empresa, CelulaDia e demais entidades está fora das verificações executadas por ela. `app/chamados/services/trava_do_colaborador.py:92-100`.

## 3. Tabela de escritores

### 3.1. Pauta e ContadorPauta

Nesta tabela, referências `services.py` e `models.py` sem outro diretório correspondem respectivamente a `app/pautas/services.py` e `app/pautas/models.py`.

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| View `escrever` / serviço `escrever` | INSERT P `services.py:203` → CP get_or_create e UPDATE `:390-395` | `services.py:175` | Não. Remetente e contexto `:180,191,449-471` | Auditoria síncrona `:407-411` | Validações `:180-188` | Pessoa, `app/pautas/views.py:72-82`; também serviço de máquina |
| View `responder` / serviço `responder` | INSERT P filha `services.py:203` → CP UPDATE `:392`. FK P pai `models.py:101`, momento de aquisição [nao verificado] | `services.py:175` | Não. Pai previamente lido `:217-223` | Auditoria síncrona `:407-411` | Validações de escrita `:180-188` | Pessoa, `app/pautas/views.py:109-115` |
| View `lida` / `marcar_lida` | UPDATE P `services.py:238` → UPDATE CP `:392` | `services.py:226` | Não. Decisão `:236`, refresh posterior `:239` | Auditoria síncrona `:407-411` | `e_destinatario` `:245-252` | Pessoa, `app/pautas/views.py:93-95` |
| View `feita` / `marcar_feita` | UPDATE P `services.py:270` → UPDATE CP `:392` | `services.py:255` | Não. Decisão `:263-268`, refresh posterior `:272` | Auditoria síncrona `:407-411` | `e_destinatario` `:263` | Pessoa, `app/pautas/views.py:101-103` |
| `marcar_feita_pelo_sistema` | UPDATE P `services.py:295` → UPDATE CP `:392` | `services.py:278` | Não. Estado prévio `:292-296`, refresh posterior `:297` | Auditoria síncrona `:407-411` | Idempotência por `feito_em` `:292` | Máquina `:279-286` |
| View `cancelar` / serviço `cancelar` | UPDATE P `services.py:317` → UPDATE CP `:392` | `services.py:303` | Não. Decisão `:311-316`, refresh posterior `:318` | Auditoria síncrona `:407-411` | Autoria `:311` | Pessoa, `app/pautas/views.py:120-123` |
| `lavrar` | CP get_or_create `services.py:390` → UPDATE CP `:392` | Sem atomic próprio `:382-397` | Não. COUNT calculado antes do UPDATE `:394-395` | Escrita do contador `:392-395` | Validação do alvo `:384-385` | Cron, `app/config/crons.py:417` |
| Comando `lavrar_pautas` | CP get_or_create e UPDATE `services.py:390-395` | `services.py:382-397`, externo [nao verificado] | Não, mesma leitura de COUNT | Banco | Validação do alvo `:384-385` | Cron, `app/pautas/management/commands/lavrar_pautas.py:23-51`; `app/config/crons.py:417` |
| Serviço `travar_contador` | CP get_or_create `services.py:374` → CP FOR UPDATE `:375` | `services.py:373`, savepoint=False | Sim, linha do contador `:375-376` | Banco | Existência `:377` | Chamado por E4B `app/chamados/services/fecho_runtime.py:131` |
| `pauta_cadastro_sem_turno` | C `app/chamados/services/fabrica_da_celula.py:384` → INSERT P `services.py:203` → CP UPDATE `:392` | `app/chamados/services/fabrica_da_celula.py:383` | Parcial. Dedup relido `:386`, nome da instância recebida `:392` | Escrita e auditoria no atomic | `trava_na_ordem` e dedup `:384-386` | Fábrica e comando `app/escala/management/commands/lavrar_previsto_cego.py:82` |
| `pauta_dp_do_limbo_exportado` | INSERT P `services.py:203` → CP UPDATE `:392`; travas anteriores [nao verificado] | `services.py:175` | Não. Célula/motivos recebidos `app/chamados/services/fabrica_da_celula.py:278-286` | Auditoria síncrona | Dedup `:279` | Máquina, `app/chamados/services/fabrica_da_celula.py:217,281` |
| `resposta_tardia.receber` | Nota → auditoria → eventual P → CP. `app/chamados/services/resposta_tardia.py:53-66`; `services.py:203,392`. Travas anteriores [nao verificado] | `services.py:175`; externo [nao verificado] | Não, status/CelulaDia `app/chamados/services/resposta_tardia.py:35-46` | Nota e auditoria `:53-55` | Status/veredito `:35-46` | Colaborador `:31-71` |
| `competencia_trancada.encerrar` | Transições Ch e D → eventual pauta final P → CP. `app/chamados/services/competencia_trancada.py:207-261`; `services.py:203,392` | `app/chamados/services/competencia_trancada.py:207,222`; `services.py:175` | Parcial [nao verificado]. Pauta usa relatório `:190,247-253` | Pauta síncrona `:236-261` | Dedup `:247-249` | Serviço público `:188`; origem [nao verificado] |
| `passivo_validado._trabalhar_o_par` | Plantio → regeneração → eventual P → CP. `app/chamados/services/passivo_validado.py:542-562`; `services.py:203,392`. Ordem anterior [nao verificado] | Externo [nao verificado] | [nao verificado] | Pauta `:555-562` | [nao verificado] | Serviço `:521-565` |

**FK relevantes.** As âncoras de Pauta são campos textuais. Portanto, o INSERT de Pauta por âncora de colaborador ou competência, por si só, não referencia C ou Ch por FK. Existem FK de pai-Pauta e usuário, e FK de usuário em ContadorPauta. O instante efetivo das travas dessas FK permanece [nao verificado]. `app/pautas/models.py:78,82-87,101,106,159`.

### 3.2. Fechamento E4B

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `transicionar_com_pauta`, com `ato=` | Travas do ato primeiro → CP → advisory por competência em ordem crescente → INSERT P. `app/chamados/services/fecho_runtime.py:164-171,130-142`. C/D/Ch/Q dependem do ato | `fecho_runtime.py:164` | Parcial. Competência calculada a partir da Empresa da instância da pergunta `:118-127` | P escrita na transação do ato `:171` | Contexto de recusas e dedup `:161-171,135-142` | Humano ou automático conforme chamador |
| `transicionar_com_pauta`, sem `ato=` | C → D → Ch no caminho de gravação de estado → CP → advisory → P. `app/chamados/models.py:315-337`; `app/chamados/services/fecho_runtime.py:181-188,130-142` | `fecho_runtime.py:181` | Parcial. Decisão de transição e cálculo da competência `app/chamados/models.py:164-231`; `fecho_runtime.py:118-127` | P síncrona `fecho_runtime.py:188` | Gate da transição e dedup `:176-188,135-142` | Humano ou automático conforme chamador |
| `_escrever_pautas` | CP FOR UPDATE `app/pautas/services.py:375` → advisory `fecho_runtime.py:92` → INSERT P `app/pautas/services.py:203` → UPDATE CP reentrante `:392` | `fecho_runtime.py:130` | Não localmente quanto à Empresa. Lê `p.disputa.colaborador.empresa` antes do atomic local `:118-127` | Banco, síncrono `:130-142` | Dedup de lote vivo `:135-137` | Interno ao fechamento `:171,188` |

A função `_escrever_pautas` retorna antes de adquirir CP quando não há recusa com competência ancorada. `app/chamados/services/fecho_runtime.py:128-129`.

O advisory é transacional e usa chave derivada do marcador e da competência. `app/chamados/services/fecho_runtime.py:86-92`.

Dentro do trecho CP → advisory → P, a resolução da competência já ocorreu. Não foi constatada chamada de aquisição nova de C ou Ch nesse corpo. `app/chamados/services/fecho_runtime.py:118-142`. A sequência posterior no atomic de cada chamador continua [nao verificado].

### 3.3. Escritores de ChamadoColaborador

As referências `M:N` nas próximas três tabelas significam `app/chamados/models.py:N`. Cada seta C/D/Ch/Q adquirida pela autoridade central corresponde às linhas 3304, 3315, 3331 e 3338 desse mesmo arquivo.

| Porta | Ordem real | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `fechar` | Delega ao fechamento com Pauta `M:505-508` | `fecho_runtime.py:181` | Conforme transição | Eventual Pauta síncrona `fecho_runtime.py:188` | Gate | Pessoa/sistema [nao verificado] |
| `transicionar` | C → D → Ch `M:325-326` → UPDATE Ch `M:337` | `M:142,315` | Parcial. Terminal decide antes da trava `M:164-231` | Trilha e signals `M:330-337` | Gate de transição `M:164-231` | Pessoa/sistema [nao verificado] |
| `_gravar_estado` | C → D → Ch `M:325-326` → UPDATE Ch `M:337` → eventual relavra Q `M:350-357` | `M:315` | Parcial. Pergunta viva consultada antes do atomic próprio `M:240-260` | Evento e signals síncronos `M:330-337` | Ordem central e veto `M:240-260` | Interno |
| `reconciliar` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:705` | Estado sim `M:718-727,798`; cadastro integral [nao verificado] | Signals | Gate `M:718-727` | Sistema/pessoa [nao verificado] |
| `cancelar` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:874` | Estado relido `M:866-881,798` | Signals | Gate | [nao verificado] |
| `analisar` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:896` | Estado relido `M:893-902,798` | Signals | Gate | [nao verificado] |
| `encerrar` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:1837` | Estado relido; cadastro [nao verificado] | Signals | Pergunta viva `M:1843` | Cascata/ajuste `M:1831` |
| `encerrar_por_competencia_trancada` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:1854` | Estado relido; cadastro [nao verificado] | Signals | Pergunta viva `M:1863` | Serviço |
| `abrir` | C `M:1001` → eventual INSERT Ch `M:1070`; ramo renascer `M:1020-1024` | `M:998` | Parcial. Veto recebe C anterior `M:1060-1066,1244-1245` | Trilha e evento de célula no atomic `M:1072-1079` | Recusa de nascimento/dedup `M:1003-1005` | Emissor/cron `M:955-956` |
| `criar` | C `M:1164` → INSERT Ch `M:1196` | `M:1156` | Parcial. Instância anterior no veto `M:1177-1182,1244-1245` | Evento de célula `M:1197-1200` | Recusa de nascimento `M:1165` | Humano/auditoria `M:1158-1161` |
| `renascer` | Ordem do repasse → ordem central da gravação de estado. `M:1105`; `app/chamados/services/disputa_emissao.py:1098-1129` | `M:1082` | Sim, Ch e C `M:1560-1567` | Nota `M:1124-1125` | Situação/cascata/tranca/veto `M:1106-1119` | Automático `M:1113-1116` |
| `reabrir` | C → D → Ch → Q pelo repasse, seguido de gravação Ch e eventual ressurreição Q. `M:1476,1547,1557,1560-1567`; `app/chamados/services/disputa_emissao.py:1114-1129` | `M:1466` | Sim `M:1477-1493,1567` | Nota/trilha e signals `M:1531-1547` | `donos_relidos_sob_a_trava` `M:1567` | Humano/automático `M:1472` |
| `ressuscitar_perguntas` | C → D → Ch → Q `M:1712` → Decisão `M:1741,1788` → UPDATE Q `M:1790-1791` → UPDATE D `M:1798-1800` | `M:1707` | Sim, universo relido `M:1735-1740` | Outbox `M:1793`, auditoria `M:1812-1824` | Desligamento, conferência de universo e guardas do lote `M:1713,1729-1740` | Reabertura/cartório `M:1655-1663` |
| `definir_prazo_sla` | C → Ch `M:540,644` → UPDATE Ch `M:645` | Chamador [nao verificado] | Não demonstrada. Decisão anterior `M:632-640` | Banco; signals [nao verificado] | `trava_a_ordem_para_escrever` `M:644` | [nao verificado] |
| `marcar_escalonado_dp` | C → Ch `M:540,663` → UPDATE Ch `M:664` | Chamador [nao verificado] | Não demonstrada. Estado anterior `M:657` | Push pelo chamador `M:651-653` | `trava_a_ordem_para_escrever` `M:663` | [nao verificado] | [nao verificado]
| `rebaixar` | Helper central C → Ch `M:540`; restante [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| `escalar_urgencia` | Corpo `M:567` localizado; ordem [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| `_rebaixar_sem_post_save` | Escritor localizado `M:672-679`; ordem completa [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| `anexar_ocorrencia` | Delega à porta de nota `M:1869-1880`; trava [nao verificado] | [nao verificado] | [nao verificado] | Nota | [nao verificado] | [nao verificado] |
| `apagar_em_ensaio` | DELETE Ch `M:623-625` | [nao verificado] | [nao verificado] | Banco | `exigir_banco_de_ensaio` `M:623` | Ensaio `M:620-625` |

FK de Chamado para C e CelulaDia localizadas em `app/chamados/models.py:52,64`. Momento efetivo de aquisição por FK [nao verificado].

### 3.4. Escritores de DisputaSupervisao

| Porta | Ordem real | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `fechar` | C → D → Ch `M:2314-2316` → destinos adicionais Ch `M:2348` | `M:2309` | Sim `M:2321-2326,2338` | Signal de fechamento `M:2168` | `entregar_dono_relido` `M:2326` | Sistema/admin `M:2156-2161` |
| `remover_motivo` | C previamente registrado exigido `M:2497-2501`; demais aquisições [nao verificado] | `M:2516` no trecho seguinte, associação integral [nao verificado] | [nao verificado] | [nao verificado] | `exigir_colaboradores_travados` `M:2501` | [nao verificado] |
| Escritor do trecho `M:2516-2522` | C → D → Ch conforme `trava_na_ordem` | `M:2516` | [nao verificado] | [nao verificado] | Ordem central `M:2518-2522` | Nome integral da porta [nao verificado] |
| `reabrir_admin` | C → D `M:2696` → UPDATE D `M:2669` | `M:2628` | Sim `M:2697-2698` | [nao verificado] | `dono_desligado_sob_trava` `M:2698` | Admin `M:2631-2639` |
| `reabrir_sistema` | C → D `M:2696` → UPDATE D `M:2687` | `M:2671` | Sim `M:2697-2698` | Nota síncrona `M:2688-2690` | `dono_desligado_sob_trava` `M:2698` | Sistema `M:2673` |
| `reabrir_por_colab` | C → D → Ch `M:2791` → reabertura Q `M:2811` → UPDATE D `M:2815` | `M:2788` | Sim `M:2795-2809` | Nota após atomic local `M:2816-2819` | Desligamento `M:2798` | Pessoa, HTML/API mencionados `M:2735-2738` |
| `anotar_contexto` | UPDATE D `M:2607` | Externo [nao verificado] | Não `M:2602-2607` | Banco | Condição em memória `M:2603` | Views/crons `M:2580-2585` |
| `renovar_contexto` | UPDATE D `M:2625` | Externo [nao verificado] | Não `M:2620-2625` | Banco | Condição em memória `M:2621` | [nao verificado] |
| `limpar_resolucao_residual` | UPDATE D `M:2841` | Externo [nao verificado] | Não `M:2837-2841` | Nota `M:2842-2848` | Condição em memória | Comando de passivo `M:2828-2831` |

### 3.5. Escritores de PerguntaDisputa e DecisaoPergunta

| Porta | Ordem real | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `PerguntaDisputa.abrir` | C `M:3501` → eventual D → Ch → Q no rechaveamento `M:3608-3611` → INSERT Q e Decisão `M:3685-3687` | `M:3468,3497` | Parcial `M:3503-3505,3555,3566-3567`; destino recebido `M:3547` | Auditoria síncrona `M:3691-3696` | Desligamento/dia do fato `M:3504,3534` | [nao verificado] |
| `abrir_conversa` | C `M:3501` → INSERT Q → Decisão `M:3685-3687` | `M:3468,3497` | Parcial | Auditoria síncrona | Contrato de saída `M:3472` | Admin `M:3444` |
| `carimbar` | UPDATE Q `M:5309,5331` → eventual INSERT Decisão `M:5335` | `M:3930,5322,4343` | Não demonstrada. Julgamento em memória `M:3904-3915` | Outbox `M:5354,4332-4336` | Exigência C no lote não vazio `M:5329` | [nao verificado] |
| `carimbar_identidade` | UPDATE Q via `M:3983,5309,5331` → eventual Decisão `M:5335` | `M:5322,4343` | Não demonstrada. Vetos `M:3967-3973` | Outbox `M:5354` | Exigência C no lote não vazio `M:5329` | Admin/dedup `M:3951-3953` |
| `fechar_por_admin` | Delega a carimbo de identidade `M:3741-3742` | Conforme carimbo | [nao verificado] | Outbox | Conforme carimbo | Admin |
| `fechar_por_desligamento` | Delega a carimbar `M:3753` | `M:3930` | [nao verificado] | Outbox | Cascata `M:3833-3835` | Sistema `M:3745` |
| `descarimbar` | UPDATE Q `M:4005,4347` | `M:4343` | Não `M:3999` | Outbox `M:4332-4336` | Estado em memória | [nao verificado] |
| `descarimbar_em_lote` | C já registrado `M:4093-4095` → UPDATE Q `M:4105-4107` | Chamador `M:4093-4095` | Parcial, filtros `M:4099,4105` | Eventos pelo chamador [nao verificado] | `exigir_colaboradores_travados`, cerca `M:4094,4097-4100` | [nao verificado] |
| `encerrar_por_fato_no_espelho` | UPDATE Q `M:4117,4347` | `M:4343` | Não `M:4114` | Outbox `M:4332-4336` | Via em memória | [nao verificado] |
| `encerrar_fantasma` | Delega carimbar `M:4128` | `M:3930` | [nao verificado] | Outbox | Via em memória/C6 `M:4125-4128` | Consumidor de evento `M:4122-4123` |
| `reabrir_por_competencia` | C `M:4156` → UPDATE Q `M:4161,4005` | `M:4150` | Parcial. Dono conferido, via em memória `M:4157-4159` | Outbox `M:4332-4336` | Desligamento `M:4157` | DP `M:4152` |
| `PerguntaDisputa.save` | UPDATE/INSERT Q `M:4347` | `M:4343` | Leitura simples do par resposta/carimbo `M:4365-4370` | Outbox síncrono `M:4332-4336` | Cerca somente quando ativa `M:4338-4342` | [nao verificado] |
| `DecisaoPergunta.registrar`, lote não vazio | C já travado `M:5329` → eventual UPDATE Q `M:5331` → INSERT Decisão `M:5335` | `M:53

[truncado em 20000 de 44383 caracteres]

## 20/12 16:42 · sessao bc0b7b96dd19 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: corrigir a fixture do T4 e encaminhar o defeito financeiro ja registrado ao dono do motor | onde: app/docs/BACKLOG.md:2328

## 1. Por que a célula transforma dois períodos em um?

A causa apresentada na D4 do construtor confere com a implementação atual.

1. A fixture configura uma escala `turno_partido`, com marcos 07:00, 12:00, 15:00 e 19:00. O `save()` deriva o modo de intervalo fixo pela presença dos dois horários internos. `app/ponto/tests/test_intervalo_identidade_f21d.py:423`, `app/escala/models.py:241`, `app/escala/models.py:928`

2. O vão de 180 minutos supera o limite de 120 minutos que caracteriza o turno partido. A escolha de `MotorTurnoPartido` é coerente com esse cadastro. `app/escala/servico_jornada.py:114`, `app/escala/servico_jornada.py:155`, `app/ponto/motor_calculo_v2.py:4151`

3. O motor declara `AUT_INTRA_MAX_S = 0` e `AUT_MARCOS_INTERVALO = False`. Retira os marcos internos da geometria entregue ao pareador, tanto do template quanto do DNA. `app/ponto/motor_calculo_v2.py:3384`, `app/ponto/motor_calculo_v2.py:528`

4. Entretanto, o fechamento entrega também os papéis publicados pela ata. `app/ponto/services/fechamento.py:404`, `app/ponto/motor_calculo_v2.py:553`

5. As duas luzes internas acesas recebem o papel `Xi`, independentemente do teto de duração. `app/ponto/turnos.py:1841`

6. O pareador transforma `Xi` em `_intra_dur=True`, `_intra_ata=True` e `_intra_declarado=True`. As batidas internas são consumidas pelo turno corrente. `app/ponto/turnos.py:1305`, `app/ponto/turnos.py:1378`

O resultado é:

| Batida | Com ata concorde | Sem célula |
|---|---|---|
| 07:00 E | Abre | Abre P1 |
| 12:00 S | Interna `Xi` | Fecha P1 |
| 15:00 E | Interna `Xi` | Abre P2 |
| 19:00 S | Fecha | Fecha P2 |

Essa diferença decorre diretamente da prioridade do papel da ata e da desativação da inferência de pausa por duração no Partido. `app/ponto/turnos.py:394`, `app/ponto/turnos.py:1305`, `app/ponto/turnos.py:1389`, `app/ponto/turnos.py:1409`

O adaptador entrega um período por turno pareado. A exclusão do Partido em `_periodos_pelo_marco` acontece depois desse pareamento e, portanto, conserva o período já fundido. `app/ponto/adaptador_motor.py:36`, `app/ponto/motor_calculo_v2.py:583`, `app/ponto/motor_calculo_v2.py:614`

O `1 != 2` do traceback fornecido é compatível com essa cadeia. A execução independente do teste permanece [nao verificado]. [nao verificado]

## 2. Origem histórica

Há evidência documental de que esse mecanismo antecede a obra.

- A R2b registra a introdução da cura `7b8329a1`, em 27/09, para uma noite contínua cuja pausa de 181 minutos excedia o teto de 180 minutos. `app/docs/BACKLOG.md:1267`
- O relato histórico atribui àquela cura a publicação dos papéis `Xi`, comparando-a com `7b8329a1~1`. `app/docs/RELATO-ARQUIVO.md:5576`
- O próprio Partido já descreve expressamente a exceção em seu comentário de implementação: *“marco de intervalo declarado segue absorvendo”*. `app/ponto/motor_calculo_v2.py:3397`

**Há ainda um registro específico do defeito financeiro anterior**, datado de 26/11:

> pausa Xi dentro do periodo do Partido conta como trabalhado

O item `PAUSA-INTERNA-NO-PARTIDO` registra inclusive um RED anterior e a decisão de manter somente o registro porque a sonda encontrara zero colaboradores nessa família. `app/docs/BACKLOG.md:2328`

A R2b foi motivada pela jornada contínua. Sua implementação atual aplica a absorção por `Xi` também ao Partido. O texto do corte apresentado no registro da R2b carece de decisão expressa sobre essa segunda família. `app/docs/BACKLOG.md:1267`, `app/ponto/turnos.py:1569`, `app/ponto/turnos.py:1841`

**Limite da prova histórica:** a cópia disponibilizada não possui metadados Git. A comparação direta com a BASE `5140f952b0851c62ee9f7da728ddbd1a40c54fcd`, o conteúdo exato do commit `7b8329a1b2` e a identidade do hash atual permanecem [nao verificado].

## 3. Qual lei determina a quantidade de períodos?

Encontrei as seguintes candidatas.

| Fonte | Texto | Questão que permanece |
|---|---|---|
| L-091 | “o motor e a geometria saem do DESENHO (vao entre blocos, cruza a meia-noite, jornada)” | Define o regime. Falta resolver a precedência da ata sobre a divisão dos blocos. `app/docs/LEIS.md:126` |
| L-087 | “o papel (E/S) sai da ata contra o DNA congelado” | Define a autoridade do papel. Falta definir se os marcos internos do Partido são bordas ou pausa. `app/docs/LEIS.md:121` |
| R2b | “ata com `hii` E `hfi` acesos = o par E a pausa, o teto NAO se aplica” | Resolve a pausa declarada no caso da noite contínua. Falta explicitar o conflito com o desenho partido. `app/docs/BACKLOG.md:1267` |
| L-032 | “o intervalo CADASTRADO sempre sai da jornada” | Determina o desconto financeiro, sem determinar a quantidade de períodos. `app/docs/LEIS.md:82` |
| L-131 | “todo o deficit de intra indenizada vai no periodo apos o ultimo vao reconhecido” | Determina o destinatário da indenização depois do reconhecimento dos períodos. `app/docs/LEIS.md:154` |
| Corte JUIZ-EH-TURNO-PARTIDO-ASSINADO | “juiz eh_turno_partido nasce” | Autoriza o juiz que identifica o regime. `app/docs/CORTES.md:422` |

Há uma contradição dentro da própria documentação do motor. A classe declara “Cada par E→S é independente” e “NÃO funde períodos do mesmo dia”, enquanto o método de montagem admite absorção da pausa declarada. `app/ponto/motor_calculo_v2.py:3388`, `app/ponto/motor_calculo_v2.py:3397`

**Não encontrei lei escrita que resolva expressamente essa colisão.** O veredito normativo de um ou dois períodos quando o Partido possui ata concorde permanece [nao verificado].

## 4. Dinheiro

Considerando o dia da fixture, em horário diurno, sem feriado, com a régua `relogio` utilizada por padrão. `app/ponto/tests/test_intervalo_regressoes_f17.py:70`, `app/ponto/motor_calculo_v2.py:4119`

O previsto líquido é:

**720 − 180 = 540 minutos.**

O juiz do previsto desconta integralmente a pausa fixa cadastrada. `app/escala/utils.py:2365`, `app/escala/utils.py:2499`

O ponto financeiro decisivo é que `MotorTurnoPartido.calcular_periodo` grava a duração entre as pontas efetivas como tempo trabalhado. A pausa reconhecida entra no segmento e no cálculo noturno, mas a duração trabalhada permanece bruta. `app/ponto/motor_calculo_v2.py:3412`, `app/ponto/motor_calculo_v2.py:3417`

### Resultado do motor, calculado estaticamente

| Rubrica | Um período absorvido | Dois períodos | Diferença |
|---|---:|---:|---:|
| Trabalhadas | 720 min | 300 + 240 = 540 min | +180 min |
| HE 50% | 120 min | 0 | +120 min |
| HE 100% normal | 60 min | 0 | +60 min |
| HE 100% feriado | 0 | 0 | 0 |
| Noturnas, relógio e legais | 0 | 0 | 0 |
| HE noturnas | 0 | 0 | 0 |
| Intrajornada indenizada | 0 | 0 | 0 |

Fundamentos da conta:

- **Trabalhadas:** `19 − 07 = 12 h`, contra `12 − 07 + 19 − 15 = 9 h`. `app/ponto/motor_calculo_v2.py:3412`, `app/ponto/motor_calculo_v2.py:3417`
- **HE:** `720 − 540 = 180 min`, distribuídos em 120 a 50% e 60 a 100%. Com dois períodos, `540 − 540 = 0`. `app/ponto/motor_calculo_v2.py:3463`, `app/ponto/motor_calculo_v2.py:3627`, `app/ponto/motor_calculo_v2.py:3641`
- **Noturno:** todos os horários estão fora de 22:00–05:00. `app/ponto/motor_calculo_v2.py:82`, `app/ponto/motor_calculo_v2.py:1114`
- **Intrajornada:** com um período, o laço de indenização do Partido ignora o dia. Com dois, o vão reconhecido de 180 minutos satisfaz o mínimo cadastrado de 180 minutos. `app/ponto/motor_calculo_v2.py:3474`, `app/ponto/motor_calculo_v2.py:3486`, `app/ponto/motor_calculo_v2.py:3500`, `app/ponto/juiz_batida.py:180`
- **Interjornada:** os dois períodos pertencem ao mesmo dia de jornada. A guarda de 11 horas encontrada pertence à permuta de turnos. Não identifiquei rubrica de indenização de interjornada nesse caminho de cálculo. `app/ponto/motor_calculo_v2.py:3463`, `app/ponto/portas/celula.py:1070`, `app/folha/export.py:455`

Existe também uma divergência potencial com o calculador. Sem decisão publicada e com a pausa absorvida sem desconto, ele recebe 720 minutos trabalhados e zero de pausa efetivamente descontada. Sua regra histórica pode então calcular 180 minutos de intra indenizada e zero de HE, porque o limite passa a 720. `app/ponto/calculador/alimentacao.py:35`, `app/ponto/calculador/regras.py:823`, `app/ponto/calculador/regras.py:903`, `app/ponto/calculador/regras.py:921`

São valores derivados por leitura, cuja confirmação executada permanece [nao verificado].

### Existe pagamento errado hoje?

A sonda fornecida, na janela de 21/09/2026 a 20/12/2026, informa:

| Motor | Vínculos |
|---|---:|
| Motor12x36ComEscala | 646 |
| MotorComercial | 315 |
| MotorIntermitente | 11 |
| MotorTurnoPartido e PartidoNoturno | 0 |

**Colaboradores alcançados pelo mecanismo específico do Partido nessa janela = 0**, segundo o dado fornecido.

Valores efetivamente pagos, exportados ou afetados fora da janela da sonda estão [nao verificado]. O precedente de novembro também ficou somente registrado pelo alcance zero. `app/docs/BACKLOG.md:2328`

## 5. O que T4 protege e qual fixture usar?

O contrato exercitado pelo T4 contém duas situações:

- Quando existe decisão válida de intervalo, `he_publicada` deve conter a soma integral dos períodos normais do dia.
- Quando nenhum período possui decisão, `he_publicada` deve ser `None`.

O consumidor implementa essa distinção ao reunir os períodos normais e somar suas cinco rubricas de HE. `app/ponto/calculador/alimentacao.py:611`, `app/ponto/calculador/alimentacao.py:720`

A asserção de dois períodos é importante porque obriga o teste a exercitar uma publicação composta. `app/ponto/tests/test_intervalo_identidade_f21d.py:370`

A bateria já possui também um cenário de decisões mistas, que exige a contribuição de todos os períodos, inclusive daqueles sem decisão própria. `app/ponto/tests/test_intervalo_identidade_f21d.py:466`, `app/ponto/tests/test_intervalo_identidade_f21d.py:477`

Quanto à produção observada:

- `Motor12x36ComEscala` herda o cálculo que consome e grava a decisão.
- `MotorComercial` consome essa decisão diretamente.
- `MotorIntermitente` herda o cálculo do 12x36, inclusive a resposta de conservação destinada à família fora da fatia.

`app/ponto/motor_calculo_v2.py:3350`, `app/ponto/motor_calculo_v2.py:3712`, `app/ponto/motor_calculo_v2.py:4030`, `app/ponto/motor_calculo_v2.py:4059`, `app/ponto/juiz_batida.py:1079`

Uma decisão conservada pode ser insuficiente para autorizar a publicação financeira. A lista de períodos com decisão, porém, contém os períodos cujo campo `decisao_intervalo` foi preenchido. `app/ponto/calculador/alimentacao.py:59`, `app/ponto/calculador/alimentacao.py:134`

Ocorrência real de dois períodos com `decisao_intervalo=None` entre os colaboradores da sonda está [nao verificado].

### Fixture proposta

Usar o Partido **sem célula**, caminho já suportado pela fixture compartilhada. `app/ponto/tests/test_intervalo_regressoes_f17.py:29`, `app/ponto/tests/test_intervalo_regressoes_f17.py:70`

Em `test_intervalo_identidade_f21d.py`:

1. Preparar com `sem_celula=True`.
2. Conservar o vínculo partido, horários internos e quatro batidas originais.
3. Suprimir a atualização do DNA e a emissão da ata nesse cenário.
4. Em `conferir_publicacao`, alimentar `{}` quando `self.cel` for `None`.
5. Conservar as asserções de dois períodos, ausência de FT, ausência de decisões e `he_publicada is None`.

Os dois sítios da alteração seriam `app/ponto/tests/test_intervalo_identidade_f21d.py:376` e `app/ponto/tests/test_intervalo_identidade_f21d.py:423`.

Essa fixture exercita a ramificação sem ata documentada pelo próprio pareador. Os parâmetros do Partido impedem a absorção por duração. `app/ponto/motor_calculo_v2.py:542`, `app/ponto/turnos.py:394`

A passagem do teste após essa alteração permanece [nao verificado]. [nao verificado]

## 6. Veredito e encaminhamento

**Classificação recomendada: (b), defeito anterior documentado, com alcance zero na produção medida.** A origem está na combinação da absorção por `Xi` com o cálculo bruto do período partido. O registro específico do defeito financeiro já existe desde novembro. `app/ponto/turnos.py:1305`, `app/ponto/motor_calculo_v2.py:3417`, `app/docs/BACKLOG.md:2328`

A classificação cronológica perante a BASE exata permanece [nao verificado]. O material disponível sustenta a anterioridade histórica do mecanismo e do relato do defeito.

Para a conclusão desta obra, cabe também o encaminhamento descrito em **(a)** quanto à fixture, pois a família escolhida pelo T4 tem zero representantes na produção medida.

| Arquivo | Encaminhamento |
|---|---|
| `app/ponto/tests/test_intervalo_identidade_f21d.py:423` | Corrigir a fixture conforme descrito, preservando integralmente a asserção. |
| `app/docs/BACKLOG.md:2328` | Complementar o registro existente com o cenário 720/540, a nova sonda de zero colaboradores e a pergunta sobre a geometria do Partido. |
| `app/ponto/turnos.py:1841` | Sítio da decisão de absorção a examinar após resposta da lei. |
| `app/ponto/motor_calculo_v2.py:3417` | Sítio do defeito financeiro. Eventual alteração depende de aval explícito do Ronald. |
| `app/ponto/calculador/alimentacao.py:720` | Manter o contrato de publicação integral de HE protegido pelo T4. |

A pergunta ao Ronald fica delimitada:

> Em turno partido com vão cadastrado superior a 120 minutos e `hii`/`hfi` acesos na ata, devem existir dois períodos independentes ou um período com pausa descontada?

As duas respostas precisam preservar os 540 minutos efetivamente trabalhados neste exemplo. A determinação dos períodos ainda carece de corte específico. `app/escala/utils.py:2499`, `app/docs/BACKLOG.md:1267`, `app/docs/LEIS.md:126`

**Execução:** somente leitura. Nenhum arquivo foi criado, editado ou apagado. Uma janela inicial de leitura excedeu as aproximadamente 120 linhas pedidas.

## 20/12 16:41 · sessao 7244149ecc6d · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: achado | proximo: continuar com a cura da asserção literal | onde: app/ponto/tests/test_tela_gestao_he_filtros.py:397

## 1. Causa dos dois vermelhos

| Volta | Causa |
|---|---|
| m6 | A asserção da linha 392 esperava “ainda não entregues”, enquanto a tela passou a dizer “ainda não pagas”. Diagnóstico sustentado pelo diff x_1 e pela localização da falha em x_2. | [nao verificado]
| m7c | A linha 392 foi corrigida, mas a linha 397 continuou esperando “já foram entregues”. A tela diz “já foram pagas”. Falha confirmada pelo traceback de x_2 e por `app/templates/relatorios/index.html:129`. |

**Mesma origem nas duas voltas.** A migração de K6 para K10 alterou o vocabulário do produto, e a atualização das asserções ficou incompleta. Os dois vermelhos apresentados têm causa textual. (`app/ponto/services/gestao_he.py:475–478`, `app/templates/relatorios/index.html:129–130`).

O traceback completo de m6 está [nao verificado].

### Conferência de todas as asserções até o fim do método

Arquivo `app/ponto/tests/test_tela_gestao_he_filtros.py`.

| Linha | Asserção | Conferência |
|---|---|---|
| 387 | Total de um dia sem decisão na Gestão de HE | Compatível com o retrato de 9 minutos preparado nas linhas 378–381. |
| 389 | Link para Gestão de HE | Presente em `app/templates/relatorios/index.html:113`. |
| 390 | Ausência de “no que já foi lavrado.” | Compatível com `app/templates/relatorios/index.html:130`. |
| 392 | “nos retratos das competências ainda não pagas.” | Correspondência literal em `app/templates/relatorios/index.html:130`. |
| 396 | Link para Gestão de HE após a segunda exportação | Presente em `app/templates/relatorios/index.html:113`. |
| 397 | “As competências corrente e anterior já foram entregues.” | **Vermelho.** A linha 129 do template emprega “pagas”. |
| 398 | Ausência de “Nenhum dia sem decisão” | Compatível. O ramo `todas_pagas` da linha 129 exclui o `elif` da linha 130. |

**Terceira falha textual previsível: nenhuma.** A linha 398 é a última asserção do método e está coerente com o template. Sua aprovação em execução permanece [nao verificado]. (`app/ponto/tests/test_tela_gestao_he_filtros.py:398`, `app/templates/relatorios/index.html:129–130`).

## 2. A frase nova diz a verdade?

Sim, nos três casos, conforme o significado de pagamento estabelecido pelo K10.

| Situação | K10 | Efeito sobre o card |
|---|---|---|
| TXT vigente | Paga, fonte `exportacao` | Competência excluída da leitura. |
| Marca externa ativa | Paga, fonte `paga_fora_do_sistema` | Competência excluída da leitura. |
| Nenhum dos dois | Ainda não paga | Competência elegível para leitura do retrato. |

Fundamento em `app/folha/services/competencia_paga.py:52–69`, `app/ponto/services/he_pendente_lavrado.py:341–346` e `app/ponto/services/gestao_he.py:475–497`.

A declaração de que ambas foram pagas exige empresas visíveis e ausência de competências elegíveis. Retrato ausente recebe aviso próprio. (`app/ponto/services/gestao_he.py:495–519`, `app/templates/relatorios/index.html:129–132`).

Já existe teste que exercita pagamento externo, TXT vigente, ausência de pagamento, TXT revogado e desfazimento da marca, inclusive para a corrente e a anterior. (`app/folha/tests/test_consumidores_competencia_paga.py:44–59`, `:119–147`).

### Lei viva

- **L-002:** tela e contador devem ler a mesma autoridade. `app/docs/LEIS.md:60`.
- **CORTE-LU2-06-PAGA:** a competência 10/2026 das empresas 2, 3 e 4, paga externamente, deve ser tratada como paga pelo sistema. `app/docs/CORTES.md:636`.
- **COMPETENCIA-PAGA-UM-JUIZ:** paga significa exportação vigente **ou** marca de pagamento externo. A obra exige migração integral. `app/docs/BACKLOG.md:2546`.

Consequentemente, as duas frases corretas são as que já estão na tela. A redação decorre da definição da lei, embora a lei não prescreva literalmente as frases do card. (`app/docs/BACKLOG.md:2546`, `app/templates/relatorios/index.html:129–130`).

## 3. Censo dos resíduos

### Asserção que ficaria vermelha

Encontrei uma ocorrência da expectativa literal antiga ainda exigida por teste. [nao verificado]

- `app/ponto/tests/test_tela_gestao_he_filtros.py:397`.

### Terminologia antiga em testes relacionados [nao verificado]

| Arquivo e linha | Resíduo |
|---|---|
| `app/ponto/tests/test_tela_gestao_he_filtros.py:373,391` | Nome do método e mensagem diagnóstica empregam “entregue”. |
| `app/relatorios/tests/test_index_enxuto.py:109` | Nome antigo do teste. As asserções das linhas 114–119 já acompanham K10. |
| `app/chamados/tests/test_atalho_he_na_central.py:130,137,182,186,301,305,401` | Nomenclatura de entrega nos cenários de seleção. |
| `app/ponto/tests/test_retrato_he_competencia_anterior.py:2,7–8,25–36` | Descrição do universo ainda baseada em exportação. |
| `app/ponto/tests/test_foto_x_vivo.py:2,6,9,50` | Descrição anterior à ampliação para pagamento externo. |
| `app/ponto/tests/test_ponta_pequena_na_borda.py:7–15,83–112` | Documentação antiga de K6. A asserção da linha 107 já emprega `competencia paga`. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:9,162–173` | Descrição antiga do juiz e dos cenários. |

Esses resíduos incluem nomes e mensagens diagnósticas de casos que efetivamente utilizam TXT. Sua presença, isoladamente, não demonstra uma nova falha de execução. (`app/chamados/tests/test_atalho_he_na_central.py:298–305`, `app/ponto/tests/test_retrato_he_competencia_anterior.py:25–36`).

### Textos de produto e operação

- `app/templates/relatorios/index.html:112,129–130` — terminologia corrigida.
- `app/templates/chamados/painel_gestao.html:108–119` — utiliza os atalhos e números preparados pelo serviço, sem repetir a frase antiga.
- `app/ponto/management/commands/lavrar_he_pendente.py:22` — ajuda do comando ainda descreve a anterior como “enquanto nao exportada”.
- `app/ponto/management/commands/recusar_ponta_pequena.py:34,55` — mesma descrição antiga.
- `app/chamados/services/vigia_fio.py:487–488` e `app/escala/services/cadastro_realidade.py:122` — comentários desatualizados sobre a seleção das competências.
- `app/ponto/management/commands/marcar_abandono_provisorio.py:100–101,122` — conta competências pagas pelo K10, mas imprime “competencia entregue”. A expectativa correspondente permanece em `app/ponto/tests/test_abandono_nucleo.py:114`.
- `app/chamados/views_cobrar.py:95,109–114` — a prévia exclui pagamentos externos pelo consumidor K10, mas a resposta JSON omite a contagem específica `paga_fora`, produzida em `app/chamados/services/cobranca_folha.py:68–70`. Seu impacto visual está [nao verificado].

As referências a exportação em `app/templates/ponto/gestao_he_periodo_previa.html:31–35` e `app/templates/escala/plano_folgas.html:169–170` correspondem a consultas específicas sobre exportação e guarda. Suas fontes são `app/ponto/services/fechamento.py:1894–1916` e `app/escala/folgas.py:745–755`.

Nenhuma outra ocorrência literal da frase antiga ou de `todas_entregues` foi localizada nos templates e JS pesquisados. Exaustividade semântica para textos com outras formulações em toda a cópia [nao verificado].

## 4. Decisão do LAÇO

**DECIDIDO PELA LEI L-001/L-002/L-110: continuar com a cura do teste | contestável.** (`app/docs/LEIS.md:59–60,138`, `CLAUDE.md:212–219`).

### Alteração exata proposta

`app/ponto/tests/test_tela_gestao_he_filtros.py:397`

```diff
-        self.assertContains(relatorios, 'As competências corrente e anterior já foram entregues.')
+        self.assertContains(relatorios, 'As competências corrente e anterior já foram pagas.')
```

A asserção continua exigindo a frase completa, inclusive a identificação de ambas as competências. A verificação negativa da linha 398 continua exigindo a ausência da mensagem de zero pendências. (`app/ponto/tests/test_tela_gestao_he_filtros.py:397–398`).

A redução de escopo contrariaria a migração integral estabelecida no `app/docs/BACKLOG.md:2546`. O redesenho carece de defeito demonstrado nos dois vermelhos fornecidos, pois a seleção já consulta K10. (`app/ponto/services/gestao_he.py:475–478`).

**Quanto afeta:** a fixture reproduz uma empresa, um colaborador e nove minutos. (`app/ponto/tests/test_tela_gestao_he_filtros.py:378–385`). O impacto real em colaboradores e minutos por competência, exigido pelo corte LACO-MEDE-IMPACTO, permanece [nao verificado]. (`app/docs/CORTES.md:736`).

**Próximo passo:** corrigir a linha 397, executar o método inteiro e, após aprovação, repetir a suíte. O verde efetivo deverá ser comprovado pela execução. (`CLAUDE.md:212–219`). [nao verificado]

Leitura concluída sem alteração de arquivos. Suíte posterior à cura e estado de produção [nao verificado]. [nao verificado]

## 20/12 16:36 · sessao 14b333c7a67b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar REDs e mutantes e encaminhar D4 ao dono do motor | onde: app/ponto/turnos.py:1841

## 1. Construção

| Decisão | Resultado |
|---|---|
| D1 | Proteção da ata entregue limitada à mudança de duração comprovada pela impressão. `app/ponto/services/cartorio.py:1478` |
| D2 | Impressão escalar de 64 caracteres com dois componentes verificáveis. `app/ponto/services/cartorio.py:595` |
| D3 | Reprodução da impressão anterior à f21d, inclusive na versão 6. `app/ponto/services/cartorio.py:1486` |
| D4 | **Achado no produto.** Expectativa de dois períodos confirmada pelo contrato do motor. `app/ponto/motor_calculo_v2.py:3383` |
| D5 | Dependências incluídas na bancada em memória. `app/ponto/tests/test_e3_nb_impressao_memoria.py:182` |
| D6 | Composição medida registrada. Contadores preservados em 8 e 46. `app/core/tests/test_medida_turno_do_par.py:139,189` |

### D1–D3 — Impressão e proteção da ata

A representação escolhida contém 47 caracteres hexadecimais do hash dos insumos comuns, um separador `:` e 16 caracteres hexadecimais do hash da duração. A família e o DNA integral participam do componente comum. O separador permite distinguir o formato anterior. `app/ponto/services/cartorio.py:595,607`

A comparação preserva a foto entregue quando o componente comum coincide e a duração mudou. Mudanças nos demais insumos seguem pelos portões existentes da lavra. `app/ponto/services/cartorio.py:1473,1487,1742`

A reprodução anterior à f21d utiliza a mesma função de impressão, na mesma versão, sem o argumento da duração. Fora do recorte escalar, permanece a representação histórica de SHA-256. `app/ponto/services/cartorio.py:608,1486`

A prova de compatibilidade do carimbo antigo alcança os insumos que ele efetivamente registrava. Uma alteração de duração em carimbo monolítico produzido pela própria f21d não pode ser identificada separadamente a partir daquele hash. Sua ocorrência em produção está **[nao verificado]**.

A fonte da duração continua sendo `insumos_intervalo_duracao`, compartilhada com o juiz que publica as faltas escalares. `app/ponto/juiz_batida.py:342,848` e `app/ponto/services/cartorio.py:1448`

### D4 — Achado no turno partido

Para E07:00, S12:00, E15:00 e S19:00, o comportamento declarado pelo `MotorTurnoPartido` é produzir dois períodos independentes, de 300 e 240 minutos. O motor declara `AUT_INTRA_MAX_S = 0` e `AUT_MARCOS_INTERVALO = False`. `app/ponto/motor_calculo_v2.py:3383,3401`

A fixture efetivamente configura uma janela fixa. O `save()` deriva esse modo da presença dos dois horários. `app/ponto/tests/test_intervalo_identidade_f21d.py:423,429` e `app/escala/models.py:241,928`

A divergência está na alimentação do pareador:

1. O motor retira os marcos internos da geometria utilizada pelo pareador. `app/ponto/motor_calculo_v2.py:528`
2. A apuração também alimenta os papéis das batidas fornecidos pela ata. `app/ponto/services/fechamento.py:404,408`
3. As duas luzes internas acesas recebem o papel `Xi`, inclusive com teto de duração zero. `app/ponto/turnos.py:1841`
4. O pareador carimba `Xi` como batida interna e a absorve no período corrente. `app/ponto/turnos.py:1305,1378`

Isso explica o único período observado no traceback fornecido. O T4 conserva sua exigência de dois períodos. A D4 fica pendente de cura do produto, conforme o limite do brief. `app/ponto/tests/test_intervalo_identidade_f21d.py:374,438`

### D5 — Bancada em memória

Incluídas as constantes `VERSAO_INTERVALO_ESCALAR`, `VERSAO_RAZAO_SOBRA` e `REGRA_VERSOES`. O extrator passou a aceitar também `ast.AnnAssign`, forma utilizada pela declaração de `REGRA_VERSOES`. Todas as asserções existentes foram preservadas. `app/ponto/tests/test_e3_nb_impressao_memoria.py:56,65,182`

### D6 — Catraca

Medição realizada pela função real `censo`, que examina a composição estática do juiz. `app/core/medida_turno_do_par.py:344,380,447`

| Medida | Registrada na BASE | Medida atual |
|---|---:|---:|
| Composição | 97 | 98 |
| Pareadores | 8 | 8 |
| Derivações de dia | 46 | 46 |

- `insumos_intervalo_duracao` entrou por ser chamado na publicação das faltas escalares. Compõe o leitor da família e o leitor do intervalo cadastrado. `app/ponto/juiz_batida.py:342,848`
- `turnos_do_colab` já figurava como autoridade registrada e como membro de `COMPOSICAO_REGISTRADA`. Delega a carga e o julgamento ao carregador existente. O último elemento mostrado no traceback decorre do deslocamento da lista pela entrada adicional. `app/core/medida_turno_do_par.py:344`, `app/core/tests/test_medida_turno_do_par.py:241` e `app/ponto/turnos.py:1864,1876`

Nenhuma nova derivação de turno foi introduzida por essas funções. A composição registrada agora coincide integralmente com a medida. `app/core/tests/test_medida_turno_do_par.py:189`

## 2. REDs e controles

Todos em `app/ponto/tests/test_intervalo_identidade_f21d.py`.

| Caso | Resultado exigido e comportamento esperado na BASE |
|---|---|
| R1 — `test_R1_RED_volta_autorizada_entregue_relavra_o_dna` | Reversão pela porta real restaura DNA e ata de 240 minutos. A proteção ampla da BASE deixa a ata em 480. `:124,150` |
| R2 — `test_R2_RED_batida_nova_entregue_invalida_a_impressao` | Nova batida com duração, DNA e carimbos de regeneração e edição iguais exige relavratura. Na BASE, a proteção ampla impede o novo carimbo. `:153,168` |
| R3 — `test_T1_controle_entregue_conserva_a_foto` | Mudanças exclusivamente de duração preservam a foto integral. Controle da BASE. `:111,121` |
| R4 — `test_R4_carimbo_anterior_a_f21d_protege_so_com_os_mesmos_insumos` | Preserva o carimbo legado enquanto os demais insumos coincidem. Após batida nova, exige relavratura. A segunda etapa deve falhar na BASE. `:182,193` |
| R5 — `test_T1_RED_editar_duracao_invalida_a_ata_ordinaria` | Competência aberta relavra, publica as duas identidades e emite as perguntas. Controle da BASE. `:77,98` |
| R5 complementar — `test_R5_controle_aberta_com_carimbo_anterior_a_f21d_relavra` | Exige o mesmo resultado com carimbo anterior à f21d. `:196,204` |

A confirmação executada dos REDs, seus motivos e a morte dos mutantes permanece **[nao verificado]**.

## 3. Mutantes para o Code

Aplicação individual sobre a construção entregue. Execução **[nao verificado]**.

### M1 — D1 — Restaurar a proteção ampla

Matadores esperados: R1, R2 e a segunda etapa de R4. `app/ponto/tests/test_intervalo_identidade_f21d.py:150,168,193`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1484,7 +1484,7 @@
                 # O carimbo anterior à f21d já continha os demais insumos.
                 # Reproduzi-lo na mesma versão prova a compatibilidade legada.
                 reproduz = reproduz or cel.impressao == imprimir(regra=regra, intervalo_duracao=None)
-            if not reproduz:
+            if not reproduz and not intervalo_escalar:
                 return False
         if not _competencia_entregue(cel.data, exigir_trava=tinha_sem_hora):
             return False
```

### M2 — D2 — Restaurar a impressão monolítica

Matador esperado: R3, pela alteração indevida da foto entregue quando passam a valer 300 minutos de duração. `app/ponto/tests/test_intervalo_identidade_f21d.py:118`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -594,17 +594,7 @@
         partes.append('fora_vinculo:dp' if not classe_vinculo.dispensa_falta_de_batida else 'fora_vinculo:1')
     if (intervalo_duracao is not None and (dna or {}).get('intervalo_livre') is True
             and regra is not None and regra >= VERSAO_INTERVALO_ESCALAR):
-        import json
-
-        # A competência entregue precisa provar que só a duração mudou.
-        # A família e o DNA inteiro pertencem aos demais insumos. O separador
-        # distingue este carimbo de 64 caracteres do SHA-256 integral legado.
-        familia, duracao = intervalo_duracao
-        partes.append('familia_intervalo:%s' % familia)
-        partes.append('dna:%s' % json.dumps(dna, sort_keys=True, separators=(',', ':')))
-        comum = hashlib.sha256('|'.join(partes).encode()).hexdigest()
-        duracao_hash = hashlib.sha256(str(duracao).encode()).hexdigest()
-        return f'{comum[:47]}:{duracao_hash[:16]}'
+        partes.append('intervalo_duracao:%s' % (intervalo_duracao,))
     return hashlib.sha256('|'.join(partes).encode()).hexdigest()[:64]
 
 
```

### M3 — D3 — Suprimir a reprodução do carimbo legado

Matador esperado: primeira etapa de R4, que exige conservar a foto integral. `app/ponto/tests/test_intervalo_identidade_f21d.py:189`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1483,7 +1483,6 @@
                             and cel.impressao.startswith(comum + separador))
                 # O carimbo anterior à f21d já continha os demais insumos.
                 # Reproduzi-lo na mesma versão prova a compatibilidade legada.
-                reproduz = reproduz or cel.impressao == imprimir(regra=regra, intervalo_duracao=None)
             if not reproduz:
                 return False
         if not _competencia_entregue(cel.data, exigir_trava=tinha_sem_hora):
```

### M4 — D5 — Restaurar a extração incompleta da bancada

Matador esperado: `test_F1_costura_do_isento_e_unica`, pelo `NameError` já observado no anexo. `app/ponto/tests/test_e3_nb_impressao_memoria.py:213`

```diff
--- a/app/ponto/tests/test_e3_nb_impressao_memoria.py
+++ b/app/ponto/tests/test_e3_nb_impressao_memoria.py
@@ -62,8 +62,6 @@
         elif isinstance(no, ast.Assign) and any(
                 isinstance(alvo, ast.Name) and alvo.id in nomes for alvo in no.targets):
             nos.append(no)
-        elif isinstance(no, ast.AnnAssign) and isinstance(no.target, ast.Name) and no.target.id in nomes:
-            nos.append(no)
     exec(compile(ast.Module(body=nos, type_ignores=[]), str(ROOT / rel), 'exec'), ambiente)
 
 
@@ -179,7 +177,6 @@
             _completar_status=lambda *a: self.chamadas.append('completar_status'))
         extrair(CARTORIO, {'_julgar_colab_corpo', '_dia_novo_no_ato', 'impressao_insumos',
                           '_reescrita_da_folga_cobrada',
-                          'VERSAO_INTERVALO_ESCALAR', 'REGRA_VERSOES', 'VERSAO_RAZAO_SOBRA',
                           'HORIZONTE_SEM_ADESAO', 'sem_adesao_no_horizonte',
                           '_cob_parcial_da_impressao', 'dispensar_por_ausencia',
                           'DISPENSA_POR_JUSTIFICATIVA'},
```

### M5 — D6 — Retirar o registro da composição

Matador esperado: `test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit`. `app/core/tests/test_medida_turno_do_par.py:539`

```diff
--- a/app/core/tests/test_medida_turno_do_par.py
+++ b/app/core/tests/test_medida_turno_do_par.py
@@ -186,7 +186,6 @@
     'ponto/juiz_batida.py::_valorar_duracao_b1',
     'ponto/juiz_batida.py::_valorar_pausa',
     'ponto/juiz_batida.py::duracao_descontada_do_dia',
-    'ponto/juiz_batida.py::insumos_intervalo_duracao',
     'ponto/juiz_batida.py::intervalo_cadastrado',
     'ponto/juiz_batida.py::periodos_do_dia',
     'ponto/management/commands/gerar_celulas.py::_hhmm',
```

### M6 — Controle de alcance da D3 — Proteger também a competência aberta

Matador esperado: R5 complementar, pela ausência de relavratura do carimbo legado em competência aberta. `app/ponto/tests/test_intervalo_identidade_f21d.py:202`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1486,8 +1486,6 @@
                 reproduz = reproduz or cel.impressao == imprimir(regra=regra, intervalo_duracao=None)
             if not reproduz:
                 return False
-        if not _competencia_entregue(cel.data, exigir_trava=tinha_sem_hora):
-            return False
         if dias_entregues is not None:
             dias_entregues.add(cel.data)
         return True
```

D4 e D7 permanecem fora dos mutantes por ausência de construção nesses sítios.

## 4. Ramo `tinha_sem_hora`

**Sim.** A volta autorizada de um dia entregue cuja ata contém `marcos_intervalo_faltantes` também fica presa na fotografia anterior.

- A presença dessas faltas torna `tinha_sem_hora` verdadeiro e dispensa a comparação das impressões. `app/ponto/services/cartorio.py:1469,1471`
- A competência entregue determina o retorno que protege a ata. `app/ponto/services/cartorio.py:1489`
- A autorização `apesar_da_lavra` abre a porta da reversão do DNA. A chamada subsequente ao cartório recebe `forcar=True` e continua sujeita à proteção da ata. `app/ponto/portas/celula.py:1344,1393,547`

A repercussão financeira desse caso específico permanece **[nao verificado]**. O ramo foi preservado conforme a instrução de responder sem construir.

## 5. Verificações e entrega

- Base conferida pelo `git rev-parse HEAD`.
- Sintaxe conferida por `compile()` em memória, com `PYTHONDONTWRITEBYTECODE=1`, nos quatro arquivos alterados.
- `git diff --check` passou. [nao verificado]
- Composição AST medida e registro conferido. `app/core/medida_turno_do_par.py:447`
- Suíte, REDs executados, mutantes e homologação dos dois testes financeiros preexistentes **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/ponto/services/cartorio.py:507,1467, testemunha=app/ponto/juiz_batida.py:342,848, RED=app/ponto/tests/test_intervalo_identidade_f21d.py:124,153,182, quem-mais-le=cartório e recálculo disparado pela reversão (`app/ponto/portas/celula.py:547,1393`), juizes novos=0, padrao=fonte unica.

**Parecer do construtor:** D1–D3, D5 e D6 construídas. D4 permanece como achado de produto, com a asserção original preservada. A homologação cabe ao Code e ao verificador.

## 20/12 16:36 · sessao 6f18698c4f35 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as chamadas transitivas de escrita para fechar a ordem global | onde: app/chamados/services/limbo_folgas.py:267,313–324; app/chamados/services/regularizacao_ext.py:110,204,367–368

## 1. Mapa das portas de escrita

**Resultado parcial, dentro do teto de 14 comandos de leitura.** Há uma ordem explícita para as quatro entidades de atendimento em `app/chamados/models.py:3304–3338`. A ordem global envolvendo as demais entidades permanece [não verificado].

Para leitura da tabela, as referências com nomes abreviados de arquivos correspondem aos arquivos de `app/chamados/services/`, salvo `models.py`, `juizes.py`, `reconciliador.py` e `rejuncao.py`, que ficam em `app/chamados/`.

| Entidade | Aquisição na rotina comum `PerguntaDisputa.trava_na_ordem` |
|---|---|
| C — Colaborador | `select_for_update(no_key=True)`, por PK crescente. `models.py:3304` |
| D — DisputaSupervisao | `select_for_update()`. `models.py:3315` |
| Ch — ChamadoColaborador | `select_for_update()`. `models.py:3331` |
| P — PerguntaDisputa | `select_for_update(of=('self',))`. `models.py:3338` |

Cada ocorrência dessas entidades em uma sequência da tabela remete às aquisições acima, pela chamada indicada na respectiva linha. A aquisição depende dos argumentos efetivamente fornecidos à rotina (`models.py:3301–3338`). O registro do colaborador travado ocorre em `models.py:3306`.

### Limbo de folgas, materialização e passivo validado

| Porta | Entidades travadas/escritas na ordem encontrada | Atomic | Relê cadastro sob a trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `aplicar_sugestao` | Escrita de contexto/texto do Ch (`limbo_folgas.py:60–62`). Aquisições anteriores [não verificado]. | Sem atomic próprio no trecho `:50–63`. | Não, lê sugestão e contagem de escala antes da escrita (`:50–61`). | Atualização de contexto/texto (`:60–62`). Despacho externo [não verificado]. | Guarda C local [não verificado]. | [não verificado]. |
| `aceitar_sugestao` | Escrita de tipo de escala pela chamada `salvar_tipo` → Ch/Pauta por transição (`limbo_folgas.py:74–96`). Travas internas [não verificado]. | Atomic transitivo [não verificado]. | Não no corpo lido. Usa sugestão e TipoEscala de `:74–84`. | Auditoria `:87–89`, transição e nota `:91–96`. Outbox [não verificado]. | Guarda interna de `salvar_tipo` e transição [não verificado]. | Pessoa (`app/chamados/views.py:468`). |
| `reatar_perguntas_ao_limbo` | P/Ch pela chamada `reapontar_resolvedora` (`limbo_folgas.py:231–237`). Trava efetiva da chamada [não verificado]. | [não verificado]. | Não localmente. Seleciona e verifica se já está reatada antes da chamada (`:218–237`). | Reapontamento `:231–237`. | Elegibilidade e vínculo existente (`:218–237`). Guarda C transitiva [não verificado]. | Comando (`app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:118`). |
| `agrupar_furo` | C → D abertas → Ch pai/furo (`limbo_folgas.py:267`) → contexto `:268` → reapontamento de P `:274–275` → transição Ch/Pauta `:276–279`. Travas das últimas chamadas [não verificado]. | `:263`, savepoint `:270–281`. | Não. Decisão `agrupado_em` anterior (`:244–246`). | Nota após atomic próprio (`:284–286`). Outbox [não verificado]. | Trava C/D/Ch (`:267`). Guarda downstream [não verificado]. | Serviço chamado pelo agrupamento (`:295–324`). |
| `agrupar_furos_sob_limbo` | Seleção de pais/furos e chamadas a `agrupar_furo` (`limbo_folgas.py:295–324`). Ordem por furo conforme linha anterior. | Atomic de `agrupar_furo` (`:263`). | **Não.** Usa escala vigente, defeito e decisão de calar antes da trava (`:313–324`). | Conforme agrupamento (`:268–286`). | Predicados de elegibilidade e defeito (`:295–324`). | Comando (`app/escala/management/commands/apurar_furos_diarios.py:19`). |
| `devolver_absorvidas_da_ausencia_rejeitada` | C → D → Ch → P (`materializacao.py:1349–1353`) → reabertura P/D (`:1365–1372`). Trava própria de Ausencia [não verificado]. | `:1345`. | Parcial. Relê Ausencia, cobertura e perguntas (`:1355–1364`). Motivo construído antes (`:1343–1344`). | Evento dentro do ato (`:1373–1376`). | Interseção de perguntas e nova leitura da cobertura (`:1355–1364`). | Signal (`app/ponto/signals.py:301`), gesto DP descrito em `materializacao.py:1308–1323`. |
| `materializar_perguntas_validadas_da_disputa` | C → D → Ch → P (`materializacao.py:2474,2353`) → ramo Batida (`:1685–1693,1809–1821`) ou Ausencia (`:1882,1087–1095`) → P (`:2240`) → Ch/Pauta (`:1468–1471`) → fechamento final D (`:2492`). Aquisições transitivas [não verificado]. | Por P `:2472`, unidade de plantio `:2183`; cauda `:2492`. | Parcial. Relê P e entrega dono relido (`:2478–2487`), verifica universo/irmãs (`:2356–2366`). VinculoEscala e Posto integralmente relidos [não verificado]. | Auditoria/notas (`:1750–1773,1835,1930`); efeitos externos transitivos [não verificado]. | Entrega de dono relido, universo do plantio e reprovação com rollback (`:2481,2356–2366,2198–2201,2238`). | Administrativo (`:2430,2457`). |
| Ramo `_materializar_ausencia_de_resposta` | Criação de Ausencia (`materializacao.py:1126–1134`) → C no processamento de irmã (`:1164`) → decisão/carimbo P (`:1196,1217–1224`) → Ch/D (`:1247–1251`). Ordem anterior do chamador e trava de Ausencia [não verificado]. | Atomic por irmã `:1163`. Atomic abrangente anterior [não verificado]. | Parcial. Tipo/data definidos antes do atomic local (`:1121–1134`); relê dono, grupo e irmã (`:1167–1181`). | Evento após atomic interno (`:1235`). | Entrega de dono relido e nova conferência de escape (`:1167,1217–1224`). | [não verificado]. |
| `materializar_pendentes_aprovadas` | Carimbo de P (`materializacao.py:2539–2551`), evento `:2557`. Travas internas [não verificado]. | Sem atomic próprio demonstrado (`:2504–2557`). | Leitura local anterior ao carimbo (`:2539–2551`); eventual releitura na porta escritora [não verificado]. | Evento `:2557`. | Predicado/juiz da materialização (`:2539–2551`). Guarda C transitiva [não verificado]. | Signal (`app/chamados/signals.py:179`). |
| `reparar` — passivo validado | C → D → Ch → P (`passivo_validado.py:437`, `materializacao.py:2353`) → plantio (`passivo_validado.py:633`) → regeneração FechamentoMensal (`:549–551`) → escrita Pauta (`:554–565`). Travas reais dos três últimos estágios [não verificado]. | Por C/competência `:431–449,523–528`; cauda própria `:485`. | Sim para P/D/C/Empresa, classificação, dia e competência (`:438–445,496–510`). Cadastro completo de vínculo/posto [não verificado]. | Plantio, regeneração e pauta dentro do ato (`:431–449,523–565`). Outbox [não verificado]. | Universo do ato e `AtoDoPlantioMudou` (`:622–661`). | Comando (`app/chamados/management/commands/materializar_passivo_validado.py:68`). |
| `pauta_de_quem_saiu` | Porta localizada em `passivo_validado.py:266`. Ordem efetiva [não verificado]. | [não verificado]. | [não verificado]. | [não verificado]. | [não verificado]. | [não verificado]. |

### Regularização externa

| Porta | Entidades travadas/escritas na ordem encontrada | Atomic | Relê cadastro sob a trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `materializar_regularizacao_externa` | C, conjunto de donos (`regularizacao_ext.py:110`) → D → Ch → P (`:115`) → registrar/apagar/anotar Batida (`:67,139,157`) → UPDATE Item (`:144,167,192`) → UPDATE Regularização (`:204`) → Ch/Pauta (`:205–209`). Travas internas da Batida e Pauta [não verificado]. | `:104`. | Parcial. Relê conjunto dos donos, disputa e itens (`:111–127`); estado de `reg` consultado antes (`:53`). | Auditoria interna (`:82–94`), nota/transição (`:205–209`). Outbox [não verificado]. | Comparação de donos (`:112–114`), disputa aberta (`:121`). | Confirmação humana (`:98–102`). |
| `retomar_regularizacoes_confirmadas` | Por regularização, chama sequência da linha anterior (`regularizacao_ext.py:228`). | `:104`, por regularização. | Parcial. Seleção por estado e materialização anterior à chamada (`:222–228`). | Conforme materializador `:228`. | Conforme materializador `:228`. | [não verificado]. |
| `criar_regularizacao_externa` | Chamado.criar (`regularizacao_ext.py:240–249`) → INSERT Regularização com referência C/Ch (`:252–255`) → INSERT Item (`:257–261`). Ordem interna de `criar` e trava FK efetiva [não verificado]. | `:239`. | Não no trecho. Usa nome da instância (`:246–247`). | [não verificado]. | Aquisição/guarda C interna do chamado [não verificado]. | Serviço público (`:234`). |
| `abrir_lote` | C (`regularizacao_ext.py:321`) → criação da regularização (`:330`), conforme linha anterior. | `:320`. | Parcial. Relê lote (`:324–329`); entrega C recebido (`:330`). | [não verificado]. | `recusa_nascimento` (`:322`). | Supervisão (`:314`). |
| `recusar_regularizacao_externa` | UPDATE Regularização (`regularizacao_ext.py:271`) → nota Ch (`:277`). Travas da nota [não verificado]. | Sem atomic local em `:265–278`. | Não. Consulta estado recebido (`:268`). | Nota `:277`. Outbox [não verificado]. | Idempotência pelo estado (`:268`). | Colaborador (`:266`). |
| `adicionar_item` | Item `get_or_create` (`regularizacao_ext.py:337–339`). Trava FK de pai/alvo [não verificado]. | [não verificado]. | Consulta existência do item (`:337–339`); releitura de cadastro sob trava [não verificado]. | [não verificado]. | Guarda C local ausente no corpo `:334–340`. | [não verificado]. |
| `remover_item` | DELETE Item (`regularizacao_ext.py:347`). | [não verificado]. | Não. Usa PK recebido (`:345`). | [não verificado]. | Verificação do PK (`:345`). | [não verificado]. |
| `enviar_lote` | UPDATE Regularização (`regularizacao_ext.py:355`). | Sem atomic próprio em `:351–356`. | Não. Usa estado recebido (`:353`). | [não verificado]. | Estado recebido (`:353`). | [não verificado]. |
| `confirmar_e_materializar` | UPDATE Regularização (`regularizacao_ext.py:367`) → materializador (`:368`) → C (`:110`) → D/Ch/P (`:115`) → escritas do materializador. | UPDATE anterior ao atomic do materializador (`:367–368,104`). Atomic externo [não verificado]. | Não para o estado inicial (`:364`); parcial no materializador. | Conforme materializador (`:368`). | Checagem de estado (`:364`), trava C posterior (`:110`). | Pessoa, web/API (`:360–362`). |

### Relavra e validação

| Porta | Entidades travadas/escritas na ordem encontrada | Atomic | Relê cadastro sob a trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `relavrar` | UPDATE P (`relavra_via.py:127–128`). Aquisições anteriores [não verificado]. | Sem atomic próprio em `:106–139`. | Não localmente. Usa P fornecida e juiz `:117–126`. | Evento `:132–138`. Outbox [não verificado]. | Compara via derivada e mudança (`:118–122`). | Serviço público (`:106`). |
| `relavrar_dia` | Consulta P/Ch/D (`relavra_via.py:153–156`) → `relavrar` (`:157`) → UPDATE P (`:127`). | Sem atomic próprio em `:142–157`. | Não sob trava local (`:153–157`). | Evento `:132–138`. | Guarda C transitiva [não verificado]. | Serviço reativo (`:143`); origem efetiva [não verificado]. |
| `desfazer_carimbo_sem_lastro` | C dos dois donos → D → P (`relavra_via.py:234`) → descarimbar P (`:259`) → reabrir D (`:274`). Travas adicionais da reabertura [não verificado]. | Por P `:223`. | Sim, relê P/D/C/Empresa e CelulaDia (`:238–255`). Trava própria de CelulaDia [não verificado]. | Evento interno (`:261–265`). | `leitura_de_donos_do_ato` (`:223`), `donos_relidos_sob_a_trava` (`:249`), desligamento (`:250`). | [não verificado]. |
| `devolver_validacao_recusada` | C → D → Ch → P (`validacao.py:284–285`) → decisão/projeção P (`:309–313`) → eventual reabertura D (`:324`). | `:274` se necessário, `:306`. | Parcial. Relê campos da P e composição (`:286–297`), D (`:320`). | Evento dentro do ato (`:329–337`). | Resposta de hora, ausência de materialização e composição da validação (`:288–301`). | Validação/acervo (`:248–250`). |
| `devolver_paridade_bug_par_103` | C → D → Ch → P (`validacao.py:365`) → decisão/projeção P (`:387–392`). | `:364`. | Sim para P/D/C e reavaliação K6 (`:366–373`). Trava de Empresa/Fechamento [não verificado]. | Evento interno obrigatório (`:393–404`). | Predicado e K6 (`:367,371–373`). | Serviço de acervo (`:341–354`). |
| `devolver_instante_sem_texto_l130` | C → D → Ch → P (`validacao.py:466`, anexo x_2). Escrita da resposta descrita em `:448–451`. Continuação [não verificado]. | `:465`, anexo x_2. | [não verificado]. | Trilha descrita em `:449–451`. | `impedimento_estoque_l130` (`:415–439`). Aplicação final [não verificado]. | Comando de estoque (`:410–411`). |
| `validar_pergunta` | C/D/Ch/P pela trava do plantio (`validacao.py:759`, `materializacao.py:2353`) → decisão/carimbo P (`validacao.py:809,177–180`) → recálculo fechamento (`:820`) → par ou materialização (`:837–841`) → possível devolução/fechamento D (`:847–852`). Nova materialização após atomic (`:862`). Travas transitivas [não verificado]. | `:756`; savepoint do par `:683`; carimbo `:174`; recusa pós-rollback `:856`. | Parcial. Refresh P (`:760`), reavalia estado, cartão, resposta, implausibilidade e K6 (`:765–802,843`). | Beco e recálculo por `on_commit` descritos em `:748–752`. Chamada de recálculo interna `:820–821`; logs após atomic `:872,885,898`. | `travar_o_ato_do_plantio` (`:759`), guardas de cartão/resposta/K6 (`:765–802`). | Admin (`:717,795`). |
| Ramo `_aceitar_a_folga` | Aquisições C/D/Ch/P nas chamadas `validacao.py:560,592` do anexo x_2. Recálculo `:635–636`. Ordem completa e escritas intermediárias [não verificado]. | `:556,589`, anexo x_2. | [não verificado]. | Recálculo `:635–636`; demais [não verificado]. | [não verificado]. | Ramo de validação humana (`:799–800`). |
| `recusar_pergunta` | C (`validacao.py:1008`) → UPDATE P (`:1029`) → reabertura para correção (`:1032–1033`) → nota Ch (`:1037`). Travas da reabertura [não verificado]. | `:1007`. | Sim para P/C e reavaliação de cartão/disputa (`:1012–1024`). | Nota/evento/log `:1037–1049`; push FCM direto após atomic local `:1051–1054`. Atomic externo [não verificado]. | `_guarda` (`:980–998,1022`), cartão e D (`:1013–1021`). | Admin (`:935`). | [nao verificado]
| `conferir_data_do_fato` | C (`validacao.py:1101`) → UPDATE P (`:1115`). | `:1100`. | Sim para P (`:1102`), fato e desligamento (`:1105–1107`). Cadastro integral [não verificado]. | Log dentro (`:1116–1121`). | Justificativa, divergência e idempotência (`:1096–1112`). | Humano, view descrita em `:1071–1078`. |
| `validar_lote_classe_a` | C (`validacao.py:1199`) → ação de validar (`:1208`). Travas da ação conforme ramo de validação efetivamente chamado [não verificado]. | Por item (`:1196`). | Sim para P/D/decisões e reclassificação (`:1200–1207`). VinculoEscala/Posto [não verificado]. | Ação/log/nota descritos dentro do atomic (`:1198`). | Reclassificação sob C (`:1202–1207`). | Botão de tela e confirmação por admin (`:1147–1150`). |

### Reconciliador e rejunção

| Porta | Entidades travadas/escritas na ordem encontrada | Atomic | Relê cadastro sob a trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `retratar_com_motivo` | C → D → Ch (`reconciliador.py:580`); ramo CSF chama D/Ch/P (`:630`) → transição/Pauta (`:640,654`). Travas posteriores [não verificado]. | `:571,634`. | Parcial. Refresh do ponteiro de justificativa (`:589–593`), célula CSF (`:627–628`). | Rejeição de justificativas, resolução P e ocorrência (`:662–669`). | Retenção, cerca, CSF (`:593,599,628`). | Serviço alcançado pela batida/outbox (`:1881–1886`). |
| `retratar` | Entrada pública da retratação (`reconciliador.py:673–677`). Sequência do ato de retratar acima (`:580,630`). | `:571,634`. | Parcial (`:589–593,627–628`). | Conforme retratação (`:662–669`). | Conforme retratação (`:593,599,628`). | Batida/outbox (`:1881–1886`). |
| `retratar_perguntas_absolvidas_por_celula` | C (`reconciliador.py:732`) → D → Ch → P (`:739–747`) → carimbo (`:753`) → fechamento (`:773–777`). | `:726,752`. | Sim para seletor, C/Empresa, célula e decisões (`:734–736,749`). | Carimbo/fecho e signal (`:765–777`). Falha reaproveitada pelo outbox (`:721–725`). | **`exigir_colaboradores_travados`** (`:733`), tranca em lote (`:748`). | Batida (`:721–725,1868`) e cron outbox (`:1783`). |
| `reemitir_chamado_do_dia` | C (`reconciliador.py:1179`), ou trava preexistente (`:1133`) → abertura Ch (`:1209`) → costura (`:1253`). Travas de abertura/costura [não verificado]. | `:1177,1201`; costura após atomic próprio (`:1253`). | **Parcial.** Nova foto C/Empresa (`:1055,1183`); situação e alcance anteriores (`:1023,1153`). | Tentativa de lavra (`:1194`), abertura (`:1209`), costura (`:1253`). | `colaboradores_travados` (`:1133`), vetos (`:1056–1129,1183,1205`). | Serviço alcançado pela batida (`:1005,2087`). |
| `encerrar_orfas_pela_lampada` | C (`reconciliador.py:1458`) → `encerrar_fantasma` (`:1480`) → fechamento D (`:1504`). Travas internas [não verificado]. | Por item (`:1457`); fechamento posterior (`:1491–1505`). Atomic externo pelo consumidor (`:1703–1707`). | Parcial. Empresa relida (`:1464`), P e veredito frescos (`:1465–1469`). | Trilha interna (`:1482–1488`), fechamento posterior (`:1504`). | `empresa_relida_na_instancia` (`:1464`), veredito/teto (`:1469–1474`). | Cron outbox (`:1430,1795`). |
| `consumidor_exclusivo` | Advisory lock de sessão por chave derivada do schema (`reconciliador.py:1554,1568`), unlock `:1575`. | Sessão `:1567–1575`. | [não verificado]. | [não verificado]. | `pg_try_advisory_lock` (`:1568`). | Exclusão entre consumidores descrita em `:1557–1559`. Chamada efetiva [não verificado]. |
| `consumir_eventos_celula` | **Atomic 1:** EventoCelula SFU (`reconciliador.py:1754`) → recálculo financeiro (`:1760`). **Atomic 2:** C (`:1704`) → rejunção/retratações (`:1780–1803`). **Atomic 3:** C (`:1714`) → fábrica/HE (`:1717–1718`). **Depois:** UPDATE EventoCelula (`:1726,1732`) e DELETE (`:1740`). Travas internas financeiras [não verificado]. | `:1753` durable, `:1703,1713,1723`. | Parcial. C/Empresa lidos na etapa financeira (`:1758–1759`); C fresco nas etapas seguintes (`:1705,1715`). | Consumo de outbox, tentativa ou baixa (`:1723–1732`). | Falhas preservam eventos (`:1720–1732`); aquisição C nas etapas `:1704,1714`. | Cron por minuto (`:1281–1284`). |
| `semear_eventos_celula` | Emissão EventoCelula (`reconciliador.py:1636,1649`). Travas internas [não verificado]. | Sem atomic explícito no corpo `:1617–1651`. | Não sob C no trecho `:1628–1649`. | Outbox (`:1625,1636,1649`). | Deduplicação de pendente (`:1634,1647`). | Semeadura única (`:1618`). |
| `rejuntar_celula_dos_vivos` | Escrita da FK Ch→CelulaDia por `apontar_celula` (`rejuncao.py:107`, `vinculos.py:100–101`). Ordem da rotina interna de trava e aquisição efetiva do pai CelulaDia [não verificado]. | `vinculos.py:98`. | Não há releitura explícita dos candidatos/célula após trava nos trechos (`rejuncao.py:78–95`, `vinculos.py:96–101`). | Save FK dentro do atomic (`vinculos.py:101`). | Escopo dia, chamado vivo e célula existente (`rejuncao.py:59–62,88–95`). | Cron outbox (`reconciliador.py:1780`), regeneração (`rejuncao.py:36–42`). |
| `rejuntar_perguntas_dos_eventos` | C (`rejuncao.py:139`) → costura P (`:152–153`). Travas internas da costura [não verificado]. | `:138`. | Sim para célula, P, D e C/Empresa (`:140–149`). | Escrita de costura (`:153`). | Marco no espelho, competência e pergunta viva (`:144–150`). | Cron outbox (`reconciliador.py:1781`). |
| `lavrar_sem_turno_aberto` | Carimbo P (`reconciliador.py:410`) → fechamento D (`:417`). Travas internas [não verificado]. | Sem atomic próprio no corpo `:343–419`. | Decide antes da chamada escritora (`:365–403`). Releitura interna [não verificado]. | Carimbo e fechamento (`:410–418`), signal descrito em `:412–414`. | Motivo, resposta, materialização, turno e pergunta viva (`:365–403`). | Serviço alcançado pela batida (`:399–400,2085`). |
| `encerrar_com_retencao` | Transição Ch/Pauta (`reconciliador.py:547`). Travas internas [não verificado]. | Sem atomic próprio em `:536–551`. | Decisão de retenção anterior à transição (`:5

[truncado em 20000 de 39859 caracteres]

## 20/12 16:35 · sessao f1977a7bc4a3 · - · - · origem=Ronald (tmux)

**Achado principal:** há inversão entre Pauta → ContadorPauta nas escritas comuns (`app/pautas/services.py:238,270,295,317,392`) e ContadorPauta → Pauta no agrupador E4B (`app/chamados/services/fecho_runtime.py:131`, `app/pautas/services.py:375,203`). O conflito sobre a mesma linha de Pauta e a ocorrência simultânea em produção são [nao verificado]. As âncoras de Pauta são campos textuais (`app/pautas/models.py:82–87`).

### Tabela

Todos os caminhos seguintes chegam a `lavrar`, que obtém ou cria ContadorPauta e executa UPDATE (`app/pautas/services.py:390–395`). A trilha das escritas comuns é síncrona, por INSERT de LogAuditoria no atomic (`app/pautas/services.py:407–411`, `app/core/observ.py:137,152`).

| Porta | Ordem real | Atomic | Releitura | Guarda | Origem |
|---|---|---|---|---|---|
| `views.escrever` / `services.escrever` | INSERT Pauta :203 → ContadorPauta :390,392 | services.py:175 | Não. Cadastro do remetente :180,42–68; contexto C/CelulaDia :191,449–471 sem trava | Validação :180–188 | Pessoa, views.py:72–82; máquina também |
| `views.responder` / `services.responder` | INSERT Pauta filha :203 → Contador :392; FK pai models.py:101, momento da trava [nao verificado] | services.py:175 | Não, destino/âncora vêm do pai lido antes :217–223 | Validações de escrever :180–188 | Pessoa, views.py:109–115 |
| `views.lida` / `marcar_lida` | UPDATE Pauta :238 → Contador :392 | :226 | Não, decisão :236, releitura lido_em após UPDATE :239 | `e_destinatario` :245–252 | Pessoa, views.py:93–95 |
| `views.feita` / `marcar_feita` | UPDATE Pauta :270 → Contador :392 | :255 | Não, decisão :263–268, usa lido_em prévio :271, relê depois :272 | `e_destinatario` :263 | Pessoa, views.py:101–103 |
| `marcar_feita_pelo_sistema` | UPDATE Pauta :295 → Contador :392 | :278 | Não, feito_em e lido_em prévios :292–296, refresh posterior :297 | Idempotência por feito_em :292 | Máquina :279–286 |
| `views.cancelar` / `services.cancelar` | UPDATE Pauta :317 → Contador :392 | :303 | Não, decide autor/feito/cancelado :311–316, relê depois :318 | Autoria :311 | Pessoa, views.py:120–123 |
| `lavrar` / comando `lavrar_pautas` | Contador get_or_create :390 → UPDATE :392 | Sem atomic próprio :382–397 | COUNT em :394–395 antes da aquisição pelo UPDATE :392 | [nao verificado] além do alvo :384–385 | Cron `app/config/crons.py:417`, `app/pautas/management/commands/lavrar_pautas.py:23–51` |
| `travar_contador` | Contador get_or_create :374 → `SELECT FOR UPDATE` :375 | :373, savepoint=False | Relê linha do contador :375–376 | Existência :377 | E4B, fecho_runtime.py:131 |
| `fabrica_da_celula.pauta_cadastro_sem_turno` | C `app/chamados/services/fabrica_da_celula.py:384` → Pauta :394 / services.py:203 → Contador services.py:392 | fábrica :383 | Parcial, dedup :386, nome do objeto prévio :392 | `trava_na_ordem` :384 e dedup :386 | Chamador fábrica :206 e comando `app/escala/management/commands/lavrar_previsto_cego.py:82` |
| `fabrica_da_celula.pauta_dp_do_limbo_exportado` | Pauta fábrica :281 / services.py:203 → Contador services.py:392 | escrever services.py:175, externo [nao verificado] | Não, cel/motivos recebidos fábrica :278–286 | Dedup :279 | Máquina fábrica :217 |
| `resposta_tardia.receber` | Nota :53, auditoria :55, eventual Pauta :66 / services.py:203 → Contador :392; locks anteriores [nao verificado] | escrever :175; externo [nao verificado] | Não, status e CelulaDia :35–46 | Status/veredito :35–46 | Colaborador `app/chamados/services/resposta_tardia.py:31–71` |
| `competencia_trancada.encerrar` | Transições Ch :209, D :232; eventual `_pauta_do_dp` :236–261 após os atomics de cada Ch/D → Pauta services.py:203 → Contador :392 | competencia_trancada.py:207,222; escrever :175 | Parcial [nao verificado]; última pauta usa relatório prévio :190,247–253 | Dedup :247–249 | Serviço público :188; pessoa/cron [nao verificado] |
| `passivo_validado._trabalhar_o_par` | Plantio :542 → regen :549 → pauta :555/562, travas anteriores [nao verificado]; Pauta services.py:203 → Contador :392 | Atomic do chamador [nao verificado] | [nao verificado] | [nao verificado] | Serviço `app/chamados/services/passivo_validado.py:521–565` |

As linhas abreviadas `:N` da tabela referem-se a `app/pautas/services.py`, salvo indicação explícita de outro arquivo.

### Decisões anteriores à trava

- `marcar_lida`, `marcar_feita`, `cancelar` e `marcar_feita_pelo_sistema` decidem pelo estado recebido. Escritas simultâneas podem substituir horário prévio de leitura, dupla marcação de feita, ou cancelamento posterior a uma feita concorrente (`app/pautas/services.py:236–241,263–274,292–299,311–320`). Ocorrência real [nao verificado].
- `lavrar` calcula COUNT como argumento do UPDATE. Contagens de `nao_lidas` e `atrasadas` podem ficar obsoletas enquanto aguardam a trava do contador existente (`app/pautas/services.py:390–395`). Ocorrência real [nao verificado].
- `pauta_cadastro_sem_turno` relê a deduplicação, mas usa `colaborador.nome` previamente entregue pelo chamador (`app/chamados/services/fabrica_da_celula.py:382–396`).
- A guarda `exigir_colaboradores_travados` cabe após a aquisição de C nessa última porta (`fabrica_da_celula.py:384`). Nas escritas genéricas de Pauta/Contador a guarda alteraria o contrato das portas sem C previamente travado e das âncoras que não identificam colaboradores (`app/pautas/services.py:175–321,367–397`, `app/pautas/models.py:82–87`).

### Cobertura

Quatro comandos usados. Lidos integralmente `app/pautas/services.py`, `app/pautas/models.py`, `app/pautas/views.py`, `app/pautas/management/commands/lavrar_pautas.py`. Janelas lidas `app/core/observ.py:80–162`, `app/chamados/services/fabrica_da_celula.py:265–289,314–397`, `resposta_tardia.py:31–71`, `competencia_trancada.py:188–261`, `passivo_validado.py:516–568`.

Chamadores localizados por `rg`, corpos pendentes [nao verificado]:

- `app/pautas/semanal.py:213`, comandos `pauta_pago_x_devido_exportada.py:151,271`, `pauta_dia_em_aberto.py:81`, `pauta_folga_nao_definida_exportada.py:50,84`, `suporte_hasner.py:128,144`.
- `app/ferias/management/commands/pautas_de_ferias.py:147`, `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:88`.
- `app/core/services/crons_quebrados.py:62,78`, `app/core/management/commands/alarme_arvore.py:28`, `alarme_esteira.py:27`.
- `app/ponto/services/pautas_do_esmeril.py:56`, `autorizacao_he_periodo.py:170`, `pautas_dos_deslogados.py:59`, `afastado_avisa.py:61`, `pautas_dos_discordantes.py:186`, `ausencia.py:1487,1673`, `cobertura.py:312,340`.
- `app/folha/management/commands/pre_fechamento.py:87`, `app/escala/folgas.py:799`.

A busca localizou `fecho_runtime.py:131` como única chamada produtiva direta a `travar_contador`. Exaustividade de chamadas dinâmicas [nao verificado].

## 20/12 16:34 · sessao bc664f95002f · - · - · origem=Ronald (tmux)

**Resultado da leitura de `app/chamados/models.py`, depois da linha 1854.**

Nenhuma operação direta sobre ContadorPauta foi localizada nessa parte do arquivo. A referência direta à Pauta DP está em `app/chamados/models.py:2113`. A integração com `transicionar_com_pauta` pertence à primeira parte do arquivo, nas linhas 507–508.

| Porta | Ordem comprovada | Atomic | Releitura | Efeito/guarda | Origem |
|---|---|---|---|---|---|
| Disputa.fechar | Colaborador → Disputa → Chamado, `2314–2316`; destinos adicionais `2348` | `2309` | Sim, `2321–2326`, `2338` | `entregar_dono_relido`, `2326`; signal do pai, `2168` | Sistema/admin, `2156–2161` |
| Disputa.reabrir_admin | Colaborador → Disputa, `2696`; UPDATE Disputa, `2669` | `2628` | Sim, `2697–2698` | `dono_desligado_sob_trava`, `2698` | Admin, `2631–2639` |
| Disputa.reabrir_sistema | Colaborador → Disputa, `2696`; UPDATE Disputa, `2687` | `2671` | Sim, `2697–2698` | Nota síncrona, `2688–2690`; guarda `2698` | Sistema, `2673` |
| Disputa.reabrir_por_colab | Colaborador → Disputa → Chamado, `2791`; delega Pergunta `2811`; UPDATE Disputa `2815` | `2788` | Sim, `2795–2809` | Guarda desligamento `2798`; nota após atomic local `2816–2819` | Pessoa, HTML/API conforme `2735–2738` |
| Disputa.anotar_contexto | UPDATE Disputa `2607` | [nao verificado] | Não, `2602–2607` | Guarda valor em memória, `2603` | View/crons mencionados em `2580–2585` |
| Disputa.renovar_contexto | UPDATE Disputa `2625` | [nao verificado] | Não, `2620–2625` | Guarda valor em memória, `2621` | [nao verificado] |
| Disputa.limpar_resolucao_residual | UPDATE Disputa `2841` | [nao verificado] | Não, `2837–2841` | Guarda estado em memória; nota `2842–2848` | Comando de passivo mencionado `2828–2831` |
| Pergunta.abrir | Colaborador `3501`; ramo rechaveamento Disputa → Chamado → Pergunta `3608–3611`; INSERT Pergunta `3685` → Decisão `3687` | `3468`, `3497` | Parcial, `3503–3505`, `3555`, `3566–3567`; destino recebido `3547` | Guarda desligamento `3504`, dia do fato `3534`, auditoria interna `3691–3696` | [nao verificado] |
| Pergunta.abrir_conversa | Colaborador `3501` → INSERT Pergunta `3685` → Decisão `3687` | `3468`, `3497` | Parcial, `3503–3505` | Mesma guarda e contrato de saída `3472` | Admin, `3444` |
| Pergunta.carimbar | UPDATE Pergunta via Decisao.registrar `3931`, `5309`/`5331`; eventual INSERT Decisão `5335` | `3930`, `5322`/`4343` | Cadastro [nao verificado]; julgamento em memória `3904–3915` | Guarda C somente no lote não vazio `5329`; outbox `5354`/`4332–4336` | [nao verificado] |
| Pergunta.carimbar_identidade / fechar_por_admin | UPDATE Pergunta via `3983`, `5309`/`5331`; eventual INSERT Decisão `5335` | `5322`/`4343` | Cadastro [nao verificado]; vetos `3967–3973` | Guarda C somente no lote não vazio `5329`; outbox `5354` | Admin/ dedup, `3951–3953` |
| Pergunta.fechar_por_desligamento | Delega carimbar `3753`, conforme acima | `3930` | [nao verificado] | Guarda cascata `3833–3835` | Sistema, `3745` |
| Pergunta.descarimbar | UPDATE Pergunta `4005`/`4347` | `4343` | Não, `3999` | Guarda estado em memória; outbox `4332–4336` | [nao verificado] |
| Pergunta.descarimbar_em_lote | C previamente travado `4093–4095` → UPDATE Pergunta `4105–4107` | Transação do chamador, `4093–4095` | Parcial, filtros `4099`, `4105` | `exigir_colaboradores_travados`, `4094`; cerca `4097–4100` | [nao verificado] |
| Pergunta.encerrar_por_fato_no_espelho | UPDATE Pergunta `4117`/`4347` | `4343` | Não, `4114` | Guarda via em memória; outbox `4332–4336` | [nao verificado] |
| Pergunta.encerrar_fantasma | Delega carimbar `4128` | `3930` | [nao verificado] | Guarda via em memória `4125`; C6 `4128` | Consumidor de evento, `4122–4123` |
| Pergunta.reabrir_por_competencia | Colaborador `4156` → UPDATE Pergunta `4161`/`4005` | `4150` | Parcial, dono `4157`; via em memória `4159` | Guarda desligamento `4157`, outbox `4332–4336` | DP, `4152` |
| Pergunta.save | UPDATE/INSERT Pergunta `4347` | `4343` | Par resposta consultado sem trava `4369–4370` | Cerca somente em ato cercado `4338–4342`; outbox `4332–4336`; sem exigência C local | [nao verificado] |
| Decisao.registrar | C previamente travado `5329` → eventual UPDATE Pergunta `5331` → INSERT Decisão `5335` | `5322`; lote vazio usa `4343` | Eventos/donos `5328` | Exige C `5329`; outbox `5354`, `4043–4064`; lote vazio sem exigência `5305–5310` | [nao verificado] |

Todas as linhas da tabela referem-se a `app/chamados/models.py`.

**Achados adicionais.**

- `anotar_contexto` e `renovar_contexto` podem sobrescrever alterações concorrentes no JSON, pois salvam o dicionário existente na instância. `app/chamados/models.py:2602–2607`, `2620–2625`.
- `limpar_resolucao_residual` pode apagar a resolução caso outra operação feche a disputa depois da leitura anterior. `app/chamados/models.py:2837–2841`.
- `reabrir_por_competencia` trava o dono, mas consulta a via da instância sem refresh demonstrado. `app/chamados/models.py:4156–4161`.
- A corrida entre dois saves de Pergunta, potencialmente formando par ilegal de resposta e instante, está expressamente registrada em `app/chamados/models.py:4365–4368`. Ocorrência em produção [nao verificado].
- A exigência de Colaborador já travado é compatível localmente depois das aquisições em `2314`, `2696`, `2791`, `3501`, `4156`. A compatibilidade universal dos outros chamadores permanece [nao verificado].
- O ramo vazio de `DecisaoPergunta.registrar` é mencionado como caminho usado pela batida em `app/chamados/models.py:5305–5310`. O alcance da batida em todos os guardas permanece [nao verificado].

**Limite de leitura.** Três comandos utilizados. A saída de uma ferramenta truncou parte de `2344–2543`. O anexo fornece as ocorrências `2348`, `2497–2522`, mas o corpo integral dessas operações permanece [nao verificado]. As janelas `1930–2147`, `2852–3229`, `3345–3423`, `3703–3723`, `3776–3795`, `4165–4330`, `4378–5295` e `5358–fim` ficaram sem leitura integral. A janela `4018–4164` excedeu inadvertidamente 120 linhas. Nenhum arquivo foi alterado.

_5788 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
