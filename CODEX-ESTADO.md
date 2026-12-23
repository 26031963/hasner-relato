# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 11:53** · publicado em **23/12/2026 11:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 11:53 · sessao 763c481f861d · - · - · origem=Ronald (tmux)

- Universo e janela: `universo_da_competencia(mes, ano, emp.pk)` e `janela_fechamento(mes, ano, emp)`. O corte é específico da empresa. `app/ponto/services/fechamento.py:511-568`, `app/ponto/janelas.py:22-33,49-75`.
- Retenção: `_, dias = motivos_retencao_celula(p, ini, fim, hoje=timezone.localdate(agora), com_dias=True)`. Indexar os motivos por `x["data"]`. A função devolve somente dias retidos e usa consultas de leitura. `app/folha/export.py:1352-1388,1428-1486`.
- Horas pagas: carregar `DiaPago` em lote com `versao="motor"`, `tipo=DiaPago.TIPO_DIA`, mês/ano e janela. Indexar por `(colaborador_id, mes, ano, data)` e chamar `pago_do_dia(linha)`. `None` indica ausência de número sustentado pelas rubricas. A função pode devolver zero numérico. `app/ponto/models.py:387-395`, `app/folha/porta_export.py:74-75,120-123`, `app/ponto/services/dia_pago.py:964-989`.
- CONFERE deve apurar competências dos oito casos pela janela real da empresa, incluindo ausência do universo como divergência. `app/ponto/janelas.py:66-75`.
- Tempo de execução e pagamento efetivamente exportado [nao verificado].

## 23/12 11:52 · sessao 64381c29402c · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 9 | fila 3 | proximo: encerrar a tentativa sem pouso | onde: bin/registro_job.py:654

## 6. MEDIDA

**B1 — BLOQUEIA. O universo mistura tentativas, estados e linhas de trilha.**

- Uma admissão Codex gera `abriu` e `fechou` com o mesmo PID. A medida conta ambas como DESCOBERTO quando falta registro correspondente. Uma tentativa vira duas. `bin/codex_pergunta.sh:574,809` · `bin/registro_job.py:654-660`.
- Uma etapa preparada, ainda aguardando lançamento, também vira DESCOBERTO pela existência de `lanca.sh`. A preparação antecipada é parte explícita da cadeia. `bin/codex_pergunta.sh:1122-1134` · `bin/registro_job.py:624-625`.
- DONO MORTO integra simultaneamente `sem_final` e DESCOBERTO. Os descobertos da sombra também integram DESCOBERTO global. Portanto, essas parcelas não constituem uma soma de tentativas distintas. `bin/registro_job.py:683-684,737-757`.

**B2 — BLOQUEIA. O denominador dos vermelhos inclui recusa de vez.**

Uma suite que recebe rc 75 da trava termina com SEM CAUSA e entra em `vermelhos`. A própria porta estabelece que rc 75 significa vez indisponível. Na volta, o mesmo rc recebe AMBIENTE e aumenta também `com_causa`. Isso altera o indicador dos 42%. `bin/suite.sh:35,993-1055` · `bin/trava_teste.sh:291` · `bin/volta_intermediaria.sh:143-144,169-170` · `bin/registro_job.py:429-433,745-752`.

**B3 — BLOQUEIA. A cobertura da volta ainda perde evidência válida.**

Contraexemplo pela porta real, com `OUT="logs/OBRA/volta recente"`. O shell produz o log normalmente. `_referencia` recusa o espaço, o escritor substitui a evidência pela referência ao código e a medida contabiliza o log como descoberto. R16 ensaia caminhos absoluto e relativo, ambos sem esse problema. `bin/volta_intermediaria.sh:87,155,172-175` · `bin/registro_job.py:277-280,443-446,626-630` · `bin/tests/test_registro_job.sh:812-821`.

**B4 — BLOQUEIA. A atribuição por porta da sombra pode ser falsa.**

`bin/sombra.sh --com-a-sombra "simular_folha exemplo" -- true` aceita o rótulo e produz a trilha que a medida atribui a `simular_folha.sh`. A ambiguidade é declarada, porém a contagem continua sendo incrementada na porta errada. `bin/sombra.sh:587-596` · `bin/sombra_trava.sh:24-31` · `bin/registro_job.py:676-684,759`.

**B5 — BLOQUEIA. Perda conhecida de aviso pode desaparecer da contagem.**

Se o fechamento de uma suite exceder seu prazo aguardando a trava do registro, com o canal de aviso indisponível, a CLI incrementa `_avisos_perdidos` e termina. O shell ignora a falha. Existe registro aberto, mas a perda conhecida permanece exclusivamente na memória do processo encerrado. `bin/registro_job.py:59-60,437-438,861-864` · `bin/suite.sh:46-54,80-83`.

**Prazo da medida.** A cura de F9 está presente. Recuperação e varredura têm orçamentos independentes. O vencimento produz INDETERMINADA, progresso e contagens nulas de cobertura. `bin/registro_job.py:394-398,690-713`.

Recibos efetivos de hoje classificados incorretamente e dimensão real das divergências [nao verificado]. Os anexos fornecidos contêm ensaios e mutantes, sem o censo de recibos de produção. [nao verificado]

## 7. SEGREDO

**B6 — BLOQUEIA. Caminho livre chega ao JSON pela porta normal.**

`bin/suite.sh --dir "/tmp/nome ficticio"` encaminha o valor para `--arvore` antes da validação da candidata. `_arvore_pedida` transforma o caminho em relativo e conserva seus componentes, espaços e texto livre. O resultado entra em `declaracao.arvore`. A mesma passagem existe na volta e na bateria de host. `bin/suite.sh:61-68,265-266,282` · `bin/registro_job.py:283-299` · `bin/volta_intermediaria.sh:45-52` · `bin/suite_impacto_host.sh:45-47`.

O aviso do módulo usa a classe da exceção. Os avisos substitutivos das portas usam mensagem fixa. R8 e R19 mordem a exposição nos argumentos inválidos, mas deixam de ensaiar o caminho declarado acima. `bin/registro_job.py:63-65,766-768` · `bin/suite.sh:49-54` · `bin/tests/test_registro_job.sh:353-373,961-963`.

Exposição efetiva de dado pessoal [nao verificado].

## 8. CUSTO

- Cada tentativa concluída acrescenta **dois arquivos persistentes**, JSON e lock. São três publicações, com três sincronizações de arquivo e três de diretório, além das leituras e travas. `bin/registro_job.py:106-122,206-223,253-259,327-337,363-369` · `bin/colher_rc.py:66-83`.
- A abertura percorre o acervo inteiro para recuperação, dentro do orçamento de 1,8 s. O fechamento dispõe de outro orçamento de 1,8 s. Tempo adicional efetivamente medido [nao verificado]. `bin/registro_job.py:69,394-398,413-423,436-446`.
- Apenas a ACORDA representa 1.440 chamadas previstas por dia e, se todas registradas, **2.880 arquivos persistentes/dia**. `app/config/crons.py:346-347` · `bin/acorda.py:283,312` · `bin/registro_job.py:106-122`.

**F1 — FILA. Retenção e custo crescente.** A lista de produtores da retenção não contempla `registro_jobs`. Após 30 dias, apenas a ACORDA pode acumular 86.400 arquivos persistentes. O custo e a eventual saturação reais estão [nao verificado]. `bin/retencao_disco.py:529-541` · `bin/registro_job.py:394-398`.

## 9. PÉTREA

Nenhum dos arquivos alterados integra diretamente a lista fechada. O novo selo tampouco nomeia os integrantes que fariam incidir a regra de fechamento por conteúdo. `bin/codex_pergunta.sh:345-358` · `bin/tests/test_registro_job.sh:1-1196`.

Mudança direta de asserção de selo existente ausente do diff fornecido. Equivalência comportamental da bateria inteira [nao verificado].

## 10. SELO

Leitura das propriedades efetivamente cobradas:

| Caso | Mordida encontrada |
|---|---|
| R1 | RC bruto/final e sinal. `bin/tests/test_registro_job.sh:61-73` |
| R2 | Reserva concorrente exclusiva. `:76-83` |
| R3 | Declaração imutável e término idempotente. `:86-105` |
| R4 | Falha de escrita, trava ocupada e pipe cheio. `:108-143` |
| R5 | Recuperação condicionada à vida do executor. Ressalva B7. `:149-188` |
| R6 | Paternidade e subporta sem duplicação. `:195-208` |
| R7 | RC, argv, ordem e competição dos auxiliares. `:244-279` |
| R8 | Comando opaco e argumento inválido sanitizado. `:353-373` |
| R9 | Varredura textual do escritor. Ressalva F2. `:376-385` |
| R10 | Contagens, sombra e prazo ativo. Ressalva B7. `:388-461` |
| R11 | Interrupção anterior à decisão. `:534-546` |
| R12 | Decisão explícita no retorno verde. `:549-596` | [nao verificado]
| R13 | Fato bruto, trava real e canal original de RC. `:606-651` |
| R14 | Lançamento preservado sem escritor. `:658-700` |
| R15 | Prazo e transporte da perda de aviso. `:703-749` |
| R16 | Vínculo do recibo e evidência da volta. `:752-821` |
| R17 | Paternidade entre raízes diferentes. `:824-873` |
| R18 | Ausência do escritor e indisponibilidade do aviso. `:876-923` |
| R19 | Distinção entre falha de exec e retorno do comando. `:929-963` |
| R20 | RC bruto do host e decisão sem redirecionamento. `:966-982` |
| R21 | Ausência de registro automático da sombra. `:985-1039` |
| R22 | Posse do descritor pelo descendente. `:1051-1089` |
| R23 | Entrega ordenada dos três sinais. `:1092-1129` |
| R24 | Limpeza da decisão entre tentativas. `:1135-1176` |
| C4 | Opção declarada pela bateria de host. `:1179-1189` |

**B7 — BLOQUEIA. R5 e R10 dependem da velocidade da máquina.**

R5 mantém o executor vivo por apenas 30 segundos e pressupõe que a primeira recuperação acontece dentro desse intervalo. R10 exige varredura completa de 200 registros dentro do prazo real. Contenção suficientemente longa reprova código correto. Ambos entram na bateria de host. `bin/tests/test_registro_job.sh:152,164,175-184,388-401` · `bin/suite_impacto_host.sh:58-59,92-105`.

**B8 — BLOQUEIA. A certificação da morte pelo motivo correto está incompleta.**

O M1a deve atingir a comparação de IDs em R21. Existe uma asserção imediatamente anterior, também sem texto, cobrando o RC. O extrato de x_5 não identifica qual morreu. O mesmo problema documental ocorre no M7b. O julgador de x_6 aceita qualquer `AssertionError`. `bin/tests/test_registro_job.sh:1022-1023,451,459` · `x_6_mutantes.txt:11-15`.

Morte pelo motivo errado de M1a ou M7b [nao verificado]. As demais mensagens de x_5 são compatíveis com as propriedades pretendidas.

## 11. CLASSES RECORRENTES

**B9 — BLOQUEIA. Derivação paralela da decisão da volta.**

Contraexemplo com `OUT.log` gravável e `OUT.porque` sendo um diretório. A condição de preparação falha, a suite não é chamada, a volta decide INFRA e o instrumento declara decisão `suite`. A guarda nova comprova que o grupo chegou ao fim, mas a derivação posterior atribui a decisão a uma etapa que não executou. `bin/volta_intermediaria.sh:117-135,151-165`.

- **F2 — FILA. Segundo escritor.** R9 é uma busca textual. Um escritor que importe `pasta()` e publique diretamente no caminho retornado escaparia sem mencionar `registro_jobs`. Produtor desse tipo na cópia [nao verificado]. `bin/tests/test_registro_job.sh:376-385` · `bin/registro_job.py:96-97`.
- **F3 — FILA. Validação do recibo.** Um `r.rc` reescrito com RC divergente e o mesmo ID continua coberto, pois o vínculo exige somente ID, estado terminado e caminho. Produtor real dessa divergência [nao verificado]. `bin/registro_job.py:615-623` · `bin/tests/test_registro_job.sh:764-778`.

O escritor continua centralizado e reutiliza a publicação existente. Há leitor pela CLI `medida`. Efeito em produção [nao verificado]. `bin/registro_job.py:253-259,859-860`.

A ausência de instrumentação automática das três portas da sombra está autorizada. O encerramento decorre do teto desta última volta. `app/docs/CORTES.md:1482`.

## 23/12 11:52 · sessao a186e74979fa · PISTA-PESO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: registrar F10 e seguir o rito do pouso A | onde: bin/tests/test_pista_admissao.sh:46

## 1. Bloqueios da c11

| Bloqueio | Julgamento | Evidência |
|---|---|---|
| B1 — falhas anteriores ao lançamento | **Fechado** | `roda.out` é aberto antes do `Popen`. O NUL passa a produzir rc 71, seguido de limpeza e liberação da reserva. `bin/pista.sh:166-174`, `bin/pista_roda.sh:95-98,135-140`. |
| B2 — reutilização de ID na volta | **Fechado** | O `mkdir` exclusivo impede reutilizar o diretório e lançar outro executor sobre o recibo existente. `bin/pista_retorno.sh:24-27`. |
| B3 — `fim` truncado impede a volta | **Fechado** | A restauração confere colisões entre as raízes e realiza os renames sem interpretar datas. `bin/pista.sh:290-302`. |

Nenhuma regressão de produção identificada nas alterações da c12 sobre a c11. Há uma fragilidade nova na repetição da prova de calendário, registrada em F10. `bin/tests/test_pista_admissao.sh:46-50,1053-1076`.

## 2. Decisões do brief

| Decisão | Julgamento | Evidência |
|---|---|---|
| D1 | **Cumprida** | Abertura anterior ao lançamento, descritor entregue ao executor e retirada da abertura posterior. `bin/pista.sh:166-174`, `bin/pista_roda.sh:119-133`. |
| D2 | **Cumprida** | Captura estreita de `ValueError`, com limpeza antes do rc terminal. `bin/pista_roda.sh:95-104,135-145`. |
| D3 | **Cumprida** | Guarda exclusiva, instalação do arquivo versionado no selo e comparação byte a byte descontando a guarda. `bin/pista_retorno.sh:25`, `bin/tests/test_pista_admissao.sh:723-727,822-842`. |
| D4 | **Cumprida** | Retirada da inferência de calendário. `timedelta` continua necessário para a geração de IDs. `bin/pista.sh:151-159,295-302`. |
| D5 | **Cumprida** | Quatro casos com as testemunhas requeridas. F9 corrigido pela espera do conteúdo `1` de `rc`. `bin/tests/test_pista_admissao.sh:410-422,829-842,895-916,1053-1076`. |
| D6 | **Cumprida** | O censo literal solicitado consta da entrega. Os enumeradores genéricos também alcançam o arquivo novo, por exemplo `bin/tests/test_trava_teste.sh:41-64` e `bin/tests/test_recursos_sourced.sh:38-43`, sem identificar infração no servidor de retorno. `bin/pista_retorno.sh:1-56`, `x_a_entrega_c12.md:44`. |
| D7 | **Cumprida** | As quatro mutações estão especificadas na entrega e suas mortes constam do placar. `x_a_entrega_c12.md:37-40`, `x_b_placar.txt:7-11`. |

Existência física de `r.md` e instalação efetiva nas pistas [nao verificado].

## 3. Segurança de `roda.out`

- **Escrita antes da publicação:** possível e correta. O executor recebe stdout e stderr apontando para o arquivo já aberto no temporário. O rename conserva o inode e os descritores continuam válidos. `bin/pista.sh:162-174`.
- **Perda de saída em publicação bem-sucedida:** o caminho examinado preserva os bytes escritos antes e depois do rename. O arquivo é aberto em append e stderr compartilha stdout. `bin/pista.sh:166-174`.
- **Retenção do SSH ou da exclusão:** stdin aponta para `DEVNULL`, stdout e stderr para o arquivo, e o `Popen` usa o fechamento padrão dos demais descritores. A trava de admissão fica com o processo publicador. `bin/pista.sh:34-37,166-175`.
- **Falha na abertura:** ocorre antes do `Popen`, portanto deixa zero executor lançado e zero pedido publicado. `bin/pista.sh:162-174`.

**Falha depois do `Popen`.** Pode deixar transitoriamente um executor vivo sem pedido. A implementação não faz `kill` ou `wait` nesse caminho. Entretanto, antes de reservar peso ou executar Docker, o filho precisa adquirir a exclusão e conferir diretório, identidade e ausência de rc. Sem publicação válida, termina na guarda de autorização. `bin/pista.sh:167-174`, `bin/pista_roda.sh:27-28,119-132`.

Essa janela já existia na c11. Na c12, um executor suspenso pode adicionalmente conservar aberto o inode do `roda.out` removido com o temporário até sua saída. A consequência demonstrada é retenção temporária do arquivo, sem nova autorização para executar a suite. `bin/pista.sh:162-174`, `bin/pista_roda.sh:121-123`.

## 4. Servidor de retorno

A guarda cobre ID corrente, adiantado, aniversário, retrocesso de relógio e dois pedidos simultâneos que produzam o mesmo nome. A exclusividade é aplicada à criação do diretório efetivamente solicitado. `bin/pista_retorno.sh:24-27`.

O cliente trata corretamente rc 71 sem ID. Marca `_RP_SEM_ID`, tenta a outra pista elegível e, esgotadas as possibilidades, segue a política existente de rota. Pouso e ACORDA terminam com infraestrutura rc 71. `bin/suite.sh:638-656,669-677,399-410,825-831`.

Ainda impedem a volta:

- Pedido em `runs` sem `rc`, inclusive órfão legítimo produzido pelo predecessor que morreu entre a publicação e o lançamento. `x_5_servidor_atual.sh:24-27`, `bin/pista.sh:69-74,290-293`.
- Colisão efetiva de nomes entre `runs` e `runs_antigos`. A conferência precede todos os renames. `bin/pista.sh:295-302`.

Recibos terminais com `fim` vazio, truncado ou ausente podem ser restaurados pelo caminho atual. A ocorrência desses históricos nas pistas está [nao verificado]. `bin/pista.sh:295-302`.

## 5. Captura de `ValueError`

Para o NUL, a falha ocorre na validação local dos argumentos do `Popen`, antes de executar Docker. O caso18 exige ausência de lançamento, rc 71, peso zerado, remoção da cópia e conclusão do pedido seguinte. `bin/tests/test_pista_admissao.sh:64-65,895-916`.

O `wait`, o `inspect` e a confirmação de término continuam fora da captura estreita. Uma exceção nesses pontos conserva a reserva. Nenhum produtor de `ValueError` posterior ao lançamento foi identificado no código examinado. `bin/pista_roda.sh:95-104,135-145`. Comportamento de exceções internas de outras implementações do Python [nao verificado].

## 6. Selos e placar

Os quatro casos executam os scripts versionados pela porta de produção, usando `SSH_ORIGINAL_COMMAND` e dublês de infraestrutura. A instrumentação do caso07 delega ao código original por `runpy`. `bin/tests/test_pista_admissao.sh:145-152,176-201`.

| Caso | Testemunha conferida | RED e mutante no placar |
|---|---|---|
| 07 | Recusa sem ID, ausência de publicação e de tentativa de `Popen`, pedido seguinte concluído e stdout/stderr preservados. `bin/tests/test_pista_admissao.sh:410-422`. | RED07 e m1 morrem em `roda.out recusado publicou pedido`. `x_b_placar.txt:5,7`. |
| 16 | Drenagem do predecessor, migração, volta, colisão recusada com arquivos preservados e pedido seguinte concluído. `bin/tests/test_pista_admissao.sh:730-842`. | m3 morre em `colisao aceitou id na volta`. `x_b_placar.txt:11`. |
| 18 | NUL obtido da régua pelo pedido sem `--only`. Exige conclusão terminal e liberação do peso. `bin/tests/test_pista_admissao.sh:895-916`. | RED18 e m2 morrem em `labels_nul: falha anterior ao run prendeu pedido`. `x_b_placar.txt:8,10`. |
| 23 | Restauração do histórico truncado, preservação dos bytes e recusa posterior da colisão. `bin/tests/test_pista_admissao.sh:1053-1076`. | RED23 e m4 morrem em `fim truncado impediu a volta`, com erro de interpretação de data. `x_b_placar.txt:6,9`. |

Os quatro controles passaram e as sete execuções negativas atingiram as asserções esperadas no placar fornecido. `x_b_placar.txt:1-11`.

**Sob carga:** as esperas são orientadas por eventos, com prazos de 15 segundos. Uma máquina suficientemente carregada ainda pode provocar timeout. Oscilação efetivamente observada nesses quatro casos [nao verificado]. `bin/tests/test_pista_admissao.sh:128-132,196-204,743-745,837-839`.

As asserções retiradas também conferiam a integridade dos recibos durante as recusas temporais. Essa propriedade foi reancorada na recusa da publicação e na conferência dos arquivos restaurados. `bin/tests/test_pista_admissao.sh:730-749,813-842,1065-1076`.

## FILA — 1

**F10. A repetição do mutante D4 depende parcialmente do relógio real.**

A retirada do formato de `date` com ano é correta para a c12. Quando o mutante restaura o código da c11, entretanto, esse formato volta a ser chamado e passa para `/bin/date` real. Dependendo do instante, a guarda temporal pode recusar o primeiro recibo válido antes de alcançar o `fim` truncado. A asserção continuará vermelha por outra causa. `bin/tests/test_pista_admissao.sh:46-50,1055-1070`.

**Correção mínima:** fixar também o relógio com ano na preparação exclusiva do RED23/m4 e conferir o diagnóstico de `fromisoformat`. Na prova entregue, a causa correta está registrada. `x_b_placar.txt:6,9`.

## BLOQUEIO — 0

No diff inteiro, nenhum bloqueio adicional identificado. A decisão FIFO e a gravação da reserva continuam sob a mesma exclusão. O lançamento inconclusivo conserva o peso, e as consultas por ID preservam o acesso ao histórico. `bin/pista.sh:77-82,178-186`, `bin/pista_roda.sh:100-104,121-145`.

A barreira operacional nas duas pistas, as medições posteriores, a identidade Git da cópia e a execução independente dos selos permanecem [nao verificado]. Conferência realizada exclusivamente por leitura.

## 23/12 11:50 · sessao 9c9284800182 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: corrigir a montagem real e a validade da prova | onde: bin/tests/test_censo_antes_da_vaga.sh:277

### Achados

**BLOQUEIA 1. A cura continuará sem funcionar na bateria de host.**

O produtor real da montagem instala o Git comum em `/tmp/selos-git` e reescreve o ponteiro Git da candidata. `certificado()` exige que o diretório comum se chame `.git`. Portanto, a montagem real provoca recusa mesmo depois do pouso. (`bin/suite_impacto_host.sh:320-325`, `bin/tests/test_censo_antes_da_vaga.sh:277-279`)

R1 usa uma worktree convencional, fora desse isolamento. O verde da fixture deixa escapar precisamente o caminho utilizado pela bateria. (`bin/tests/test_censo_antes_da_vaga.sh:574-583`)

**BLOQUEIA 2. Recibos forjados ou reescritos podem conceder prova.**

O leitor aceita `r.rc` verde e combina linhas de host e Django encontradas em diferentes etapas da obra. Não vincula o SHA dos respectivos `r.rc` ao conteúdo dos logs. Uma colheita existente pode assim sustentar um certificado fabricado para uma árvore jamais certificada pelos produtores reais. (`bin/tests/test_censo_antes_da_vaga.sh:222-225`, `:238-267`, `:301-341`)

Há também uma janela de concorrência. O `r.rc` é conferido antes da leitura do log, sem reconferência posterior. As expressões aceitam linhas finais sem quebra de linha. Um recibo em reescrita pode apresentar temporariamente conteúdo aceito como verde. (`bin/tests/test_censo_antes_da_vaga.sh:242-257`, `:336-341`)

Produtores reais identificados: `bin/suite_impacto_host.sh:81-84` e `bin/pista_certifica.sh:113-115`. A colheita confere a versão do recibo durante sua publicação (`bin/colher_rc.py:157-168`). A atomicidade efetiva dos escritores dos recibos em produção é [nao verificado].

**BLOQUEIA 3. A prova pode sobreviver à alteração das entradas após sua concessão.**

A igualdade é conferida uma vez. Depois, o pai distribui o SHA aos lotes, que ainda copiarão as entradas para execução. A candidata pode mudar nesse intervalo. A reconferência final de identidade só ocorre no caminho integral. (`bin/tests/test_censo_antes_da_vaga.sh:212-219`, `:351-353`, `:1001-1017`, `:3094-3095`)

`main` também pode perder o SHA certificado após a última conferência de ancestralidade. Uma alteração concorrente de caminho após `regular()` pode escapar à conferência de symlink. (`bin/tests/test_censo_antes_da_vaga.sh:153-157`, `:213-217`, `:273`, `:324-341`)

Ocorrência dessas corridas em produção [nao verificado].

**FILA 1. Cobertura incompleta das fronteiras de P-3.**

Os controles `git-link` e `git-separado` consultam a principal diretamente. Falta exercitar essas condições pela worktree vinculada, além de outro repositório e ambiente Git contaminado. (`bin/tests/test_censo_antes_da_vaga.sh:582`, `:593-606`, `:793-795`)

### Contrato e mutantes

- **P-2 preservado:** as 17 entradas, módulos concorrentes e caches continuam conferidos na candidata. O RELATO vem do commit de `main`, portanto alterações não gravadas na principal não alteram essa leitura. `GIT_DIR` e `GIT_COMMON_DIR` são removidos pelo leitor Python. (`bin/tests/test_censo_antes_da_vaga.sh:133-219`, `:293`, `:351-352`)
- **P-3 parcial:** links estáveis nas entradas e nos caminhos retornados são recusados. A resolução de links intermediários pelo próprio Git é [nao verificado]. (`bin/tests/test_censo_antes_da_vaga.sh:153-157`, `:277-286`)
- **P-4 preservado no diff fornecido:** as oito famílias de origem e oito de controle continuam obrigatórias, inclusive com prova. A ocasião integral continua sem dispensa. (`bin/tests/test_censo_antes_da_vaga.sh:345-347`, `:398-408`, `:3082-3115`)

| Caso | Resultado exigido no código |
|---|---|
| R1 igual | SHA |
| R2 byte alterado | Vazio |
| R3 módulo novo | Vazio |
| R4 sem logs | Vazio |
| R5 principal | SHA |
| R6 recibo na cópia | Vazio |

Todos estão implementados e chamados (`bin/tests/test_censo_antes_da_vaga.sh:574-606`, `:793-795`).

Os dois mutantes novos atacam as condições corretas. O primeiro deve morrer em R1 e R6, o segundo em R2 e R3. Cada testemunha precisa produzir sua própria `AssertionError`. (`bin/tests/test_censo_antes_da_vaga.sh:753-763`, `:807-811`). Execução independente [nao verificado].

### Placar e condição de fecho

O x_4 mostra 143 selos verdes, 21.525 testes, 168 mutantes executados, zero pela prova e censo em 206 s. (`x_4_placar.txt:1-11`) [nao verificado]

Antes do primeiro pouso, zero pela prova é esperado caso o novo blob do selo esteja ausente do histórico de `main`. (`bin/tests/test_censo_antes_da_vaga.sh:289-292`). A situação efetiva desse histórico é [nao verificado]. O bloqueio 1 persistirá após o pouso no caminho de montagem identificado.

A volta seguinte ao pouso precisa demonstrar, pela bateria real: [nao verificado]

- `origem=8 controle=8 mutantes_executados=0 mutantes_por_prova=168 prova=<SHA certificado>` (`bin/tests/test_censo_antes_da_vaga.sh:404-407`).
- Censo em até 200 s, conforme o contrato fornecido (`x_2_contrato.md:6`).

### Fallback

Git sem árvore de trabalho, principal sem logs e clone sem recibos conduzem à prova vazia. Com o selo disponível, o pai segue pelo caminho integral e exige os 168 mutantes executados. (`bin/tests/test_censo_antes_da_vaga.sh:277-286`, `:345-356`, `:1001-1006`, `:3110-3126`).

Execução desses fallbacks em ambiente real [nao verificado].

## 23/12 11:50 · sessao 76c3e87cb6e1 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: medir a classe e submeter a regra ao juiz em obra | onde: app/escala/utils.py:554

**1. MECANISMO**

O comportamento decorre de regra escrita. O corte JUIZ-DO-PAR-CURA-NA-FONTE manda a entrada reconhecida pelo pareador ocupar `hi`, salvo quando o marco mais próximo é a volta da pausa. `app/escala/utils.py:527-535`

Nos oito casos, o casamento deduzido pelo código é:

| Caso | Entrada acesa por | Pausa apagada | Volta acesa por | Fim aceso por | Dado |
|---|---|---|---|---|---|
| col37 14/11 | S 02:00 | 02:00 | E 03:00 | S 07:01 | x_1_oito_dias.json:1 |
| col37 14/12 | S 02:00 | 02:00 | E 03:00 | S 07:01 | x_1_oito_dias.json:2 |
| col200 29/10 | S 02:00 | 02:00 | E 03:00 | S 06:00 | x_1_oito_dias.json:3 |
| col272 03/12 | S 00:42 | 01:00 | E 01:37 | S 05:54 | x_1_oito_dias.json:4 |
| col515 06/12 | S 01:51 | 02:00 | E 02:50 | S 06:59 | x_1_oito_dias.json:5 |
| col727 10/11 | S 01:00 | 01:00 | E 02:00 | S 07:07 | x_1_oito_dias.json:6 |
| col852 15/12 | S 01:00 | 01:00 | E 01:55 | S 06:57 | x_1_oito_dias.json:7 |
| col857 05/12 | S 00:59 | 01:00 | E 02:01 | S 06:57 | x_1_oito_dias.json:8 |

A leitura confere nos oito. A atribuição individual é deduzida de `_papeis_do_turno` e `_alinhar_por_papel`. Os campos `luz` e `tipo_real` efetivamente lavrados em produção estão [nao verificado]. `app/escala/utils.py:450-487`, `app/escala/utils.py:554-605`

No col515:

- O turno fechado começa às 01:51. `_papeis_do_turno` dá à primeira batida o papel `ent`.
- `_alinhar_por_papel` verifica que o marco mais próximo é a ida da pausa e coloca a batida em `hi`. A guarda não a retira porque a ida permanece desocupada.
- `lampadas_do_dia` leva esse casamento à ata. O cartório nomeia a pausa como faltante, e a tarefa publica sua ação de validação. `app/escala/utils.py:471`, `app/escala/utils.py:554-605`, `app/ponto/services/cartorio.py:751-788`, `app/ponto/services/cartorio.py:2328-2354`, `app/chamados/services/tarefa_do_dia.py:301-354`

**Atinge também a folha.** O furo permanece, mas pode ser dispensado da retenção pela L-033, caso o único protesto seja `FURO_PARCIAL` e as pontas estejam acesas. Retenção efetiva dos oito [nao verificado]. `app/folha/export.py:1324-1349`

**2. JÁ FAZ OU É PRODUÇÃO?**

Existe outro caminho. `classificar_falta` reconhece a falta de E pela contagem dos tipos. Porém a emissão por marcos nomeados segue a ata. `app/escala/servico_jornada.py:478-489`, `app/chamados/services/disputa_emissao.py:1314-1342`

O DP vê pergunta, resposta e efeito da validação. Se validar a S prevista das 02:00 do col515, reutiliza a S das 01:51 pela tolerância de 20 minutos, sem criar batida. Outra hora pode produzir outro efeito. Resposta e contexto reais [nao verificado]. `app/templates/chamados/partials/modal_fio.html:267-325`, `app/chamados/juizes.py:241-253`, `app/chamados/services/materializacao.py:1616-1637`

**3. QUANTO AFETA?**

Percorrer as janelas reais das comps 11 e 12 com `janela_fechamento`, `batidas_do_dia_turno` e `periodos_do_dia`. Contar um dia-colab quando houver turno noturno de quatro marcos, três batidas S/E/S, `hi` aceso pela primeira S, `hii` apagado e as duas últimas luzes correspondentes às demais batidas. Agregar dias e colaboradores distintos por competência, sem selecionar IDs. `app/ponto/janelas.py:66-75`, `app/ponto/turnos.py:3442-3468`, `app/ponto/juiz_batida.py:109-122`

Totais, minutos afetados e dinheiro exportado [nao verificado].

**4. CABE EM SAÍDA EXISTENTE?**

Sim, lista ao DP com aviso para conferir a entrada e utilizar a regularização externa, que admite inclusão explícita de E. Alterar somente o texto deixa o casamento intacto. `app/templates/chamados/regularizacao_editar.html:43-68`, `app/chamados/services/tarefa_do_dia.py:301-354`

**5. DEPENDE DE JUIZ EM OBRA?**

Sim. `JUIZ-DO-PAR-GRUPO-1` unifica consumidores de `_match_marcos`. Eventual mudança deve integrar a obra dona. `app/docs/BACKLOG.md:958`, `app/docs/BACKLOG.md:1943`, `CLAUDE.md:273-275`

**6. LEI**

O corte JUIZ-DO-PAR-CURA-NA-FONTE prevê esse casamento pelo papel do pareador. A L-087 estabelece que o tipo gravado não decide o papel. A regra específica sobre promover a primeira S da pausa quando falta a entrada merece decisão de lei. `app/escala/utils.py:527-535`, `app/docs/LEIS.md:121`

**7. TETO**

Sugestão: zero voltas agora. Se a medição e a decisão de lei justificarem construção, duas voltas na obra dona. `CLAUDE.md:263-282`, `app/docs/BACKLOG.md:1943`

## 23/12 11:50 · sessao d961a90eb480 · - · - · origem=Ronald (tmux)

3. **QUANTO AFETA?** Por empresa, usar `janela_fechamento(11/12, 2026, empresa)` e percorrer as células da competência. `batidas_do_dia_turno` fornece as marcas apuráveis da jornada, inclusive após meia-noite. `periodos_do_dia` fornece os papéis lavrados, com tipo real e hora da batida. Contar uma vez cada dia-colab noturno com quatro marcos, três batidas S/E/S, patamar `hi` aceso pela primeira S, `hii` apagado, `hfi` e `hf` acesos pelas restantes. Publicar totais por competência, sem identificação. Número efetivo [nao verificado]. `app/ponto/janelas.py:66-75`, `app/ponto/turnos.py:3442-3468`, `app/ponto/juiz_batida.py:109-122,225-247,321-339`.

O contador `vigia_entrada` atual lê `any(E acesa)` e `any(S acesa)`, portanto essa assinatura cairia em `tudo_aceso`. `app/ponto/services/vigia_entrada.py:45-62`.

## 23/12 11:49 · sessao d35cf8067473 · - · - · origem=Ronald (tmux)

**2.** O juiz `classificar_falta` identifica a entrada pela contagem de tipos. Com 1 E e 2 S frente a 2 E e 2 S previstos, devolve `saida_sem_entrada`, superadas as guardas. O repasse comum usa esse resultado. Para chamado passado `batida_ausente` com marcos nomeados, porém, prevalece a ATA, produzindo pergunta sobre a pausa apagada. `app/escala/servico_jornada.py:478-489`, `app/chamados/services/disputa_emissao.py:817-842,1314-1342,1366-1381`.

O DP vê pergunta, data, resposta e efeito previsto da validação. Validar a S 02:00 de col515 reutilizaria a S 01:51, dentro dos 20 minutos, encerrando a pendência sem nova batida. A resposta efetivamente registrada não consta no anexo, portanto o resultado real é `[nao verificado]`. `app/templates/chamados/partials/modal_fio.html:159-186,220-224,267-325`, `app/chamados/juizes.py:241-253,334-342`, `app/chamados/services/materializacao.py:1043-1049,1616-1630`.

**4.** A lista ao DP pode encaminhar a conferência e regularização pela porta existente, que aceita inclusão explícita de entrada mediante confirmação do colaborador. Disputa aberta impede a materialização até sua resolução. `app/templates/chamados/regularizacao_editar.html:43-68`, `app/chamados/services/regularizacao_ext.py:37-78,117-125,183-185`, `app/docs/LEIS.md:124`. Mudar o texto da pergunta isoladamente deixa o marco apagado e a seleção de ações conforme a ATA. `app/chamados/services/disputa_emissao.py:978-987`, `app/chamados/services/tarefa_do_dia.py:301-360`.

## 23/12 11:49 · sessao e881e80272d7 · - · - · origem=Ronald (tmux)

5. `JUIZ-DO-PAR-GRUPO-1` migra leitores para `_match_marcos`, com primeiro pouso publicado e segundo pendente no registro. `DIA-DA-BATIDA-JUIZ-UNICO` unifica a entrada do juiz do turno. Eventual mudança deve integrar a obra dona. `app/docs/BACKLOG.md:958`, `app/docs/BACKLOG.md:1943`, `CLAUDE.md:271-274`.

6. **A lei manda fazer assim.** O corte `JUIZ-DO-PAR-CURA-NA-FONTE` determina que o papel de entrada reconhecido pelo pareador ocupe o primeiro marco, salvo quando o retorno da pausa for o marco mais próximo. L-087 confirma que o tipo gravado não decide o papel. `app/docs/PROMPTS.md:1598`, `app/escala/utils.py:527-535`, `app/escala/utils.py:554-555`, `app/docs/LEIS.md:121`.

7. Teto sugerido de zero voltas agora. Encaminhar ao DP e medir a classe. Se a medida e eventual revisão da lei justificarem construção, duas voltas na obra dona, seguindo o precedente do ensaio. `CLAUDE.md:263-282`, `app/docs/BACKLOG.md:1943`.

## 23/12 09:29 · sessao 3653a650bf76 · O121 · verificador · origem=Code

RESUMO: vermelho | bloqueia 1 | fila 2 | proximo: esclarecer D-2, concluir suite completa, medir frota e conferir Ruff | onde: app/colaboradores/services/calendario.py:733

1. **B1 fechado.** Ambas as leituras convertem a exceção em conjunto vazio. O comportamento sem carga permanece igual ao da base. `app/escala/utils.py:1323-1331`.

2. **D-2 bloqueia por dúvida.** Quando a base consulta a foto histórica, ambas propagam a falha e a diferença é o aviso. Porém, sem vínculo elegível, a base dispensava a consulta. A carga consulta inclusive vínculos antigos fora da janela. Uma falha específica nessa leitura pode derrubar uma abertura anteriormente válida. Incidência real [nao verificado]. `app/ponto/precedencia.py:397`, `app/ponto/turnos.py:3392-3424`, `CLAUDE.md:166-171`.

3. Nenhum outro deslocamento de tratamento introduzido pela volta 2. `app/escala/utils.py:1323-1331`.

4. **M11 morto pelo motivo certo.** O teste compara grades integrais, verifica o abono sem falha e a preservação dos furos com falha. M11 falha pela propagação indevida da exceção. `app/ponto/tests/test_resolver_f1a.py:93-113`, `x_6_placar.txt:2`.

5. O restante do veredito anterior permanece. Controle de 409 testes verde. `x_6_placar.txt:1`. Permanecem as duas filas anteriores, custo e qualidade de M2/M10. `app/ponto/turnos.py:3336-3386`, `app/ponto/tests/test_resolver_f1a.py:941-1027`.

Suite integral, paridade da frota, teto de 3 segundos e Ruff [nao verificado]. [nao verificado]

## 23/12 09:14 · sessao c97d7d4057bd · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: decidir incompatibilidade R1/R5/teto e certificar RED-CERTO | onde: app/folha/export.py:702

Retirada construída. Os oito casos RED e os dez patches de mutação estão no [r.md](/tmp/tmp.OY918xfg8Y/r.md). Todos os patches passaram em `git apply --check`. Execução comportamental [nao verificado].

### Bloqueios encontrados

1. Restaurar K6 byte a byte reintroduz sua segunda consulta. Com a consulta adicional do K10, o total previsto é três, enquanto o selo exige duas. `app/folha/export.py:702`, `app/folha/services/competencia_paga.py:32`, `app/folha/tests/test_competencia_ja_paga.py:138`.
2. A restituição também retira a otimização de leitura que sustentava dois testes anteriores de concorrência. `app/folha/tests/test_competencia_ja_paga.py:103`, `app/folha/tests/test_competencia_ja_paga.py:107`.

Preservei R5 e os tetos existentes. A resolução desses conflitos exige decidir qual contrato prevalece.

### Lista final contra `9298e0799`

```text
app/chamados/services/cobranca_folha.py
app/chamados/views_cobrar.py
app/core/censo_escritas.py
app/core/juizes.py
app/core/portas.py
app/folha/admin.py
app/folha/migrations/0014_competenciapagaforadosistema.py
app/folha/models.py
app/folha/services/competencia_paga.py
app/ponto/management/commands/materializar_turnos.py
app/ponto/services/fechamento.py
app/templates/chamados/painel_gestao.html
```

Foram verificadas 44 restituições byte a byte. A lista de produção respeita o recorte autorizado. HEAD permanece `844af4df68f22ca1102f92fe95ffef399d0df765`.

### RED e mutantes

Referências às asserções que devem falhar:

| Caso | Testemunha | Mutante |
|---|---|---|
| a | `test_consumidores_competencia_paga.py:690` | M1 |
| b | `test_consumidores_competencia_paga.py:733` | M1 |
| c | `test_consumidores_competencia_paga.py:245`, `:267` | M2, M3, M4 |
| d | `test_consumidores_competencia_paga.py:772` | M2 |
| e | `test_consumidores_competencia_paga.py:807` | M6 |
| f | `test_consumidores_competencia_paga.py:374` | M5 |
| g | `test_consumidores_competencia_paga.py:184` | M7 |
| h | `test_consumidores_competencia_paga.py:974` | M8 |
| Cobrança | `test_consumidores_competencia_paga.py:150` | M9 |
| Marco pago | `app/ponto/tests/test_marco_da_competencia.py:88` | M10 |

Os patches integrais, as respostas esperadas, o censo dos leitores e os controles estão documentados no [r.md](/tmp/tmp.OY918xfg8Y/r.md).

**Pendente:** decisão dos dois bloqueios, RED-CERTO, execução dos mutantes e suíte pela sessão. [nao verificado] [nao verificado]

## 23/12 09:09 · sessao 1810e1ce0eac · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: executar leitura do aval V3 | onde: app/docs/LEIS.md:124

**1. Bloqueio anterior fechado.** O item (3) exige julgamento por dono, «sem veredito automatico». Respeita a L-085, «hora depois da meia-noite herda o dia em que o plantao COMECOU», e a L-099, «Divergencia tem DONO» (app/docs/LEIS.md:119, :124).

**2. Nenhuma divergência bloqueante.**

- Os cortes permanecem respeitados. «juiz novo; afrouxar a catraca» são proibidos, F e H estão encerradas e B fechada sem abrir (app/docs/CORTES.md:846, :1231, :1482).
- O item (6) autoriza somente leitura preparatória. A eventual construção depende de decisão posterior do Ronald, observadas a ENTRADA-DE-OBRA, a MENOS-E-MAIS, a TRAVA JUIZ-NOVO e a L-117 (CLAUDE.md:255-283, :179-184, :74-76, app/docs/LEIS.md:140).
- Opus verificador autorizado para «so a leitura que nao alimenta portao», com `PAPEL: verificar` e sem contagem inline pela sessão (app/docs/CORTES.md:1112, CLAUDE.md:295, :338).

**3. Referências conferem.**

- MAPA-JUIZES.md existe e declara «cada pergunta tem UM dono» (app/docs/MAPA-JUIZES.md:7-11).
- L-085 e L-099 estão nas linhas citadas.
- Os 23 lugares correspondem ao agrupamento original, «23 em sete causas, 2 numa oitava» (app/docs/CORTES.md:1220).
- Retenção tem regras específicas, incluindo «isencao L-033» e «desligado = conjunto vazio» (app/docs/CORTES.md:725, :650).

**Fila:** as formas do item (3) são indícios. O juiz de dono admite dia sem batidas como ESTRUTURA quando o fato foi atribuído a outro dia (app/ponto/management/commands/e6_oraculo.py:74-77). Emissor aplicável, situação atual dos dias, totais, impacto e causa do col922 [nao verificado].

## 23/12 09:09 · sessao 297aa70fd049 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: encerrar sem pouso, saida (3) | onde: app/chamados/services/disputa_emissao.py:261

**1. Mesma classe? Sim.** Ocupação desatualizada durante a derivação.

- Volta 1: “a cópia conserva a leitura anterior”. `x_3_concorrencia_volta1.md:14`
- Volta 2: “C permanece elegível pelo dia memorizado”. `x_1_bloqueio.md:6`

**2. Quanto afeta?** As 68 batidas economizaram 7.490 consultas. As 7.653 derivações produziram os mesmos 224 destinos. Quantidade de candidatos compatíveis por derivação, colaboradores afetados e minutos por competência [nao verificado]. `x_4_provas.txt:77–81`

Há portas concorrentes para o mesmo colaborador. Uma batida deriva sem trava, outra pode materializar B e uma emissão pode ocupar C. A emissão trava o colaborador antes de derivar, mas o reatamento da batida deriva antes de adquirir essa trava. A unicidade da batida por colaborador/timestamp também não serializa essas operações. `app/chamados/reconciliador.py:726–788,2022–2137`, `app/chamados/services/disputa_emissao.py:731–798`, `app/ponto/models.py:111`. Ocorrência concreta do entrelaçamento A/B/C [nao verificado].

**3. Efeito.** A costura confere o destino, mas não reconfere sua ocupação. Duas perguntas do mesmo motivo podem permanecer no mesmo chamado, pois a unicidade é por identidade do fato. A pergunta reatada sai da seleção de órfãs. Existe reversão pelo reapontamento. `app/chamados/services/fio.py:1270–1354`, `app/chamados/models.py:4434–4447`, `app/chamados/reconciliador.py:1966–1983`. Dinheiro errado e mistura efetiva de dados em produção [nao verificado].

**4. Main.** Também tem a janela após consultar A, enquanto pergunta o dia de B. A cópia deixa a janela **maior para C na ordem apresentada**, embora a releitura reduza outras janelas. A divergência em relação à main permanece. Sua reprodução por porta de produção [nao verificado]. A exceção de saldo exige ausência demonstrada de produtor, condição que a leitura não estabeleceu. `x_1_bloqueio.md:5–10`, `app/chamados/services/disputa_emissao.py:212–266`, `CLAUDE.md:166–171`.

**5. DECIDIDO PELA LEI CLAUDE.md:166–171,277–283: (c) | contestavel.** Encerrar sem pouso, com aviso simples e registro do saldo. O teto acabou e o PRONTO exige bloqueia 0. O recorte de lote somente sob trava foi rejeitado pelo contrato, e sua economia mínima permanece [nao verificado]. `x_5_contrato.md:6,13–14`, `CLAUDE.md:270–283`. A lei escrita resolve a decisão. [nao verificado]

## 23/12 09:08 · sessao cd460d02f6ef · - · - · origem=Ronald (tmux)

- Reatamento deriva antes da trava e depois grava o destino. A costura relê a pergunta, recusa desligamento, colisão ao datar, dia incompatível e destino terminal. Pergunta já datada passa sem dedup da ocupação. `app/chamados/reconciliador.py:2022–23,2133–37`; `app/chamados/services/fio.py:1270–1314,1342–54`.
- Identidades diferentes podem compartilhar destino e motivo. Os índices únicos são parciais e por fato, e a seleção de órfãs exclui perguntas já reatadas. `app/chamados/models.py:4434–47`; `app/chamados/reconciliador.py:1966–72`.
- É possível persistir duas perguntas no cartão. A materialização tem guardas de anuência, paridade e reuso, mas utiliza o marco do destino. Dinheiro errado efetivo [nao verificado]. `app/api/views.py:1013–20,1133–55`; `app/chamados/services/materializacao.py:742–72,1592–1637`.
- O ponteiro é reversível pela costura existente, inclusive com destino nulo. Cura automática da dupla ocupação [nao verificado]. `app/chamados/juizes.py:2555–56`; `app/chamados/services/fio.py:1336–54`.

## 23/12 09:08 · sessao 2f5c09c371d8 · - · - · origem=Ronald (tmux)

- O caminho API da batida deriva antes de adquirir a trava da costura. Não há mutex abrangendo a batida. A chave única limita duplicatas de timestamp, não eventos do mesmo colaborador. `app/api/views.py:657–673`; `app/ponto/models.py:111`; `app/chamados/reconciliador.py:2022–2023,2132–2137`.
- Outra batida pode liberar B carimbando uma pergunta absolvida pela célula. Outra emissão pode ocupar C pelo nascimento de pergunta. Ambas adquirem a trava do colaborador, que o primeiro derivador não detém. `app/chamados/reconciliador.py:726–753,788`; `app/chamados/services/disputa_emissao.py:731–745,769–798,498–506`.
- A sequência completa A/B/C, distribuição de candidatos compatíveis, colabs atingidos e minutos por competência são [nao verificado]. Ausência de produtor nas portas reais também [nao verificado].

## 23/12 09:05 · sessao a43e874fe5dd · O121 · leitura · origem=Code

RESUMO: achado | proximo: encerrar pela saída (3) | onde: CLAUDE.md:282

1. **Alcance de leitura.** A linha 3341 determina os extremos da carga de células e vínculos. Nenhum dia de turno, hora ou soma é decidido diretamente nela. Diapuração ocorre no julgamento posterior. `app/ponto/turnos.py:3341-3355`, `:3247-3255`.

2. **Reuso indisponível.** `_carregar_dias_das_batidas` calcula os extremos internamente, mas devolve turnos e dias julgados. `app/ponto/turnos.py:3202-3216`, `:3243-3256`.

   - Marca anterior ou posterior à janela pode ficar sem contexto. `:3205-3210`.
   - Histórico vazio ainda exige reserva na carga. `:3342-3346`.
   - Plantio em D+1 exige extensão mesmo sem marca existente. `:3343`.

3. **Subir para 46 é proibido.** A catraca registra 45 e exige igualdade. A lei veda seu afrouxamento. `app/core/tests/test_medida_turno_do_par.py:140`, `:485-493`; `CLAUDE.md:11-23`, `:163-178`; `app/docs/CORTES.md:840-845`.

4. **Decisão (b).** Executar novo recorte, volta e verificador após 2/2 exige autorização expressa do Ronald. Há precedente dessa exceção em `app/docs/CORTES.md:1368`. O rito vigente determina encerramento pelo teto gasto. `CLAUDE.md:277-283`.

5. A troca exata por leitura de função existente permanece [nao verificado]. O teste curto que cobra a catraca é `test_selo_turno_sem_derivacao_nova`. `app/chamados/tests/test_e3_c8c_sem_banco.py:164-175`.

## 23/12 09:05 · sessao 12c237218e3e · - · - · origem=Ronald (tmux)

- A catraca deve permanecer em 45. O afrouxamento é expressamente proibido. `CLAUDE.md:11-23`, `app/docs/CORTES.md:845`, `app/core/tests/test_medida_turno_do_par.py:140`.
- Com duas voltas consumidas, uma terceira exige autorização expressa de Ronald. O precedente está em `app/docs/CORTES.md:1368`. O teto da O121 consta em `app/docs/BACKLOG.md:1415`.
- A saída (3) encerra a obra independente, registra o saldo e utiliza uma saída existente quando aplicável, sem publicar a regressão. `CLAUDE.md:166-178`, `CLAUDE.md:270-283`.

## 23/12 09:01 · sessao b5569c977e42 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver item (3) ao chat | onde: app/docs/LEIS.md:119

**1. Bloqueio.** O item (3) afirma automaticamente «ai e codigo, nao producao». A L-085 determina que «hora depois da meia-noite herda o dia em que o plantao COMECOU» (app/docs/LEIS.md:119). Existe contraexemplo no teste de retorno do intervalo noturno (app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:86-89). Portanto, a desigualdade entre dia civil e dia do juiz pode ser legítima. A atribuição automática contraria também a L-099, «Divergencia tem DONO» (app/docs/LEIS.md:124).

Os demais itens respeitam:

- V3 e DIVIDA-A-ZERO, «juiz novo» e «afrouxar a catraca» proibidos (app/docs/CORTES.md:1231, :846).
- F/H encerradas e B fechada sem abrir (app/docs/CORTES.md:1482).
- Leitura sem vaga do Codex, «so a leitura que nao alimenta portao» (app/docs/CORTES.md:1112). Permanecem obrigatórios `PAPEL: verificar` e a proibição de contagem inline pela sessão (CLAUDE.md:294, :338).

**2. OMITI correto.**

- D cumprido pelo ramo de encerramento, «ENCERRA com a divida registrada» (app/docs/RELATO.md:1279), com lista ao DP (:1349).
- B cumprido, medida registrada e conclusão «cura de POUCOS CASOS» (app/docs/RELATO.md:1365-1377).
- V2 expressamente «substitui inteiro» pelo V3 (app/docs/CORTES.md:1216).

**3. Dado pessoal.** Permitido manter a lista interna em `logs/` (`.gitignore:53`) e apresentar números e `colNNN`. Há precedente literal «so o id colNNN» e proibição de nome ou CPF no chat (app/docs/CORTES.md:1165, :1168). Rege «Dado pessoal: nao exportar» (CLAUDE.md:159).

**Fila:** conteúdo integral das listas, situação atual dos dias, quantidade de resolvidos e causa do col922 em dezembro [nao verificado].

## 23/12 09:01 · sessao cc9803945da2 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 1 | fila 0 | proximo: fechar concorrência e concluir volta completa | onde: app/chamados/services/disputa_emissao.py:261

1. **BLOQUEIA.** R1 e R2 foram corrigidos, mas resta uma janela maior quando um chamado liberado precisa ter seu dia perguntado na segunda passada. Considere A, B e C, nessa ordem, com B inicialmente ocupado.

   - **Main:** consulta A → dia A (B libera) → consulta B → dia B (C ocupa) → consulta C (exclui C).
   - **Cópia:** lote → dia A (B libera) → dia C → releitura → dia B (C ocupa) → C permanece elegível pelo dia memorizado.

   O inverso também ocorre se C ficar livre durante o dia de B. Sem dias novos na segunda passada, a releitura ocorre mais tarde que as consultas da main. Duração efetiva [nao verificado]. `app/chamados/services/disputa_emissao.py:212–266` (main conforme x_1).

   A trava do reatamento continua posterior à derivação, e a costura não reconfere essa ocupação. A dúvida concorrente bloqueia pelo princípio. `app/chamados/reconciliador.py:2022–2133`, `app/chamados/services/fio.py:1270–1314`, `CLAUDE.md:166–171`

2. **Verde.** Com dados estáveis, preserva ordem, desempate, aviso, candidato sem dia e filtro dos vivos. A costura continua conferindo o estado terminal. `app/chamados/services/disputa_emissao.py:202–285`, `app/chamados/services/fio.py:1136–1139`

3. **Verde.** A exceção do juiz propaga nas duas passadas quando chamado. `app/chamados/services/disputa_emissao.py:212–216,264–266`

4. **Verde.** Teto justificado, asserções funcionais preservadas e tetos de uma e zero consultas garantidos. M1 e M11 morreram por asserção. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:86–90,175–180,198–199`, `x_6_provas.txt:20–22,74–76`

5. **Pronto parcial.** Dois REDs corretos, 276 testes verdes, onze mutantes mortos, economia de 7.490 consultas nas 68 batidas e 7.653 destinos iguais. `x_6_provas.txt:2–19,77–81`. Falta fechar o bloqueio concorrente. Volta completa [nao verificado], fora da contagem de bloqueios. [nao verificado]

## 23/12 08:58 · sessao 2a22c1549ad7 · INTERVALO-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | proximo: rodar | onde: app/escala/models.py:370

### 1. Obrigação real

A validação recusa `comercial` em duas situações:

- Qualquer ciclo com início posterior ao fim.
- Ciclos `12x36` e `24x48`, independentemente do horário.

O modelo admite outras bases, inclusive `12x36` para ciclos 5x2/6x1. O wizard permite escolhê-las na criação sem pai. Na edição e criação sob pai, o canônico fica travado. `app/escala/models.py:158-174,370-381` · `app/templates/escala/wizard_tipo_escala.html:25-61`

### 2. Sonda

A candidata segue o mapeamento geométrico já existente: contínuo noturno → `12x36`, contínuo diurno → `comercial`, partido → `turno_partido`. `app/ponto/management/commands/diff_reclassificar_partido.py:12-18` · `app/ponto/motor_calculo_v2.py:4139-4144`

OBRIGADO significa candidata recusada com base original válida. As pessoas são as do anexo x₁ (54 tipos, 36 pessoas). A validação é o `full_clean()` usado pelo modelo. `app/escala/models.py:934-935`. Execução [nao verificado].

```python
from collections import Counter, defaultdict
from django.core.exceptions import ValidationError
from escala.models import TipoEscala
from escala.servico_jornada import (
    eh_turno_partido_do_tipo, turno_cruza_meia_noite,
)

ids = [
    189,194,198,226,259,272,292,318,328,398,401,409,413,426,
    428,440,446,467,468,473,475,479,482,495,499,500,510,513,
    514,515,522,523,524,533,534,535,536,538,539,549,552,557,
    558,563,570,571,576,579,591,592,598,600,613,614,
]
pessoas = {
    189:[81,522,819], 194:[118], 198:[129,155], 328:[857],
    398:[922,992], 401:[879], 409:[245,988], 482:[235],
    499:[256,257,266,493,1042], 500:[131], 510:[598],
    513:[648], 515:[218], 522:[382], 523:[474], 524:[491],
    536:[923], 552:[369], 558:[212], 563:[1105], 576:[297],
    591:[220,489], 592:[200], 598:[217], 614:[415,788],
}
P = "BASE_PARTIDA_DESENHO_CONTINUO"
N = "BASE_NAO_PARTIDA_DESENHO_PARTIDO"
cont = Counter()
afetados = defaultdict(set)
erros = Counter()

for pk in ids:
    sentido = N if pk in (194, 539) else P
    cols = {f"col{n:03d}" for n in pessoas.get(pk, [])}
    try:
        t = TipoEscala.objects.get(pk=pk)
        base, ciclo = t.tipo_base, t.tipo_ciclo
        hi, hf = t.hora_inicio, t.hora_fim
        partido = eh_turno_partido_do_tipo(t)
        if (base.startswith("turno_partido") != (sentido == P)
                or partido != (sentido == N)):
            raise ValueError("Divergencia com x_1")

        a, b = t.hora_inicio_intervalo, t.hora_fim_intervalo
        vao = ((b.hour*60+b.minute)-(a.hour*60+a.minute)) % 1440 \
            if a and b else "-"
        candidata = "turno_partido" if partido else (
            "12x36" if turno_cruza_meia_noite(hi, hf) else "comercial"
        )
        t.tipo_base = candidata
        try:
            t.full_clean()
        except ValidationError:
            t.tipo_base = base
            t.full_clean()
            classe = "OBRIGADO"
        else:
            classe = "EVITAVEL"
        finally:
            t.tipo_base = base

        print("TIPO", pk, classe, base, ciclo, hi or "-", hf or "-",
              vao, "pessoas", ",".join(sorted(cols)) or "-")
    except Exception as exc:
        classe = "ERRO"
        nome = type(exc).__name__
        erros[nome] += 1
        print("ERRO", nome, "tipo", pk, "contagem", erros[nome])

    for s in (sentido, "TOTAL"):
        cont[classe, s] += 1
        afetados[classe, s].update(cols)

for classe in ("OBRIGADO", "EVITAVEL", "ERRO"):
    for s in (P, N, "TOTAL"):
        print("RESUMO", classe, s, "tipos", cont[classe, s],
              "pessoas", len(afetados[classe, s]))
for nome, quantidade in sorted(erros.items()):
    print("RESUMO ERRO", nome, quantidade)
print("FIM")
```

### 3. Minutos da folha

- **Partido gravado, contínuo desenhado:** com início e fim declarados, o motor já corrige o roteamento pela geometria. `app/ponto/motor_calculo_v2.py:4111-4143`
- **Contínuo gravado, partido desenhado:** pode alterar minutos. A fábrica mantém a classe indicada pela base, mudando o tratamento das pausas e o acesso ao juiz da ata. `app/ponto/motor_calculo_v2.py:4144,835-837,3310-3311,616-629`

A base também influencia a jornada na criação e o padrão de feriado de novos vínculos. `app/escala/services/cadastro_tipo.py:285-301` · `app/escala/models.py:1041-1064`

Minutos efetivamente afetados nos 54 tipos [nao verificado].

### 4. Corte da obra

- **Abaixo de 10 pessoas**, sem dinheiro errado já exportado, lista ao DP, correção cadastral ou aviso.
- **A partir de 10**, segue o rito vigente. Aviso simples cabe quando resolve.

O corte numérico determina a redução de escopo. A escolha entre aviso e lista depende de qual saída resolve o caso. `CLAUDE.md:179-183,250-272`

## 23/12 08:57 · sessao 745bb6fcf838 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar B1 e verificador avaliar D-2 | onde: app/colaboradores/services/calendario.py:733

**B1 corrigido.** As duas leituras de justificativas compartilham o tratamento de exceção existente. `app/escala/utils.py:1323-1331`.

**RED-CERTO**

- BASE: `FAILED (failures=1)` por asserção, na falha da leitura com carga. `app/ponto/tests/test_resolver_f1a.py:112`.
- Cópia: `Ran 45 tests — OK`, incluindo o controle da justificativa aprovada. `app/ponto/tests/test_resolver_f1a.py:63-113`.
- Mutante: `FAILED (failures=1)`, pela mesma asserção. `app/ponto/tests/test_resolver_f1a.py:112`.
- Ruff: [nao verificado]. Módulo indisponível nesta máquina.

**D-2 — achado fora do arquivo autorizado.** A foto histórica de folgas passou a ser carregada antes do `try` do calendário. No caso sem vínculo ativo, mas com vínculo histórico, a leitura anteriormente ocorria dentro de `fatos_do_periodo`. Uma falha pode escapar sem o registro previsto pelo tratamento original, que já propagava a exceção. `app/colaboradores/services/calendario.py:733,753,759-763`, `app/ponto/precedencia.py:380-397`. Incidência real [nao verificado]. PAREI nesse achado conforme D-2.

LEI-AKITA: origem=app/escala/utils.py:1323, testemunha=app/ponto/turnos.py:3443, RED=app/ponto/tests/test_resolver_f1a.py:63, quem-mais-le=app/escala/utils.py:856,1104,2038, juizes novos=0, padrao=Identity Map

CASO-DE-ORIGEM: col926, comp 12/2026 → abertura abaixo de 3 s com as mesmas ofertas [nao verificado].

**Mutante M1**

Recoloca a leitura pela carga fora do tratamento. Morto por `ResolverJustificativaGradeTest.test_RED_justificativa_com_carga_tem_a_mesma_grade_inclusive_na_falha`, pela asserção da linha 112. Aplicabilidade conferida com `git apply --check`.

```diff
diff --git a/app/escala/utils.py b/app/escala/utils.py
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1320,15 +1320,17 @@ def _marcar_ausencias(colab, dias_out, ref, dias, deslocamentos=None, direcoes_d
                         _parte(a, parciais=parciais), linha[0] if linha else None)
     # Justificativa aprovada (esqueci_saida etc) ABONA o dia: limpa o furo
     # (missing/orfa) sem mudar o tipo_dia. Marco o dia como justificado.
-    try:
-        if carga is None:
+    if carga is not None:
+        just_dias = carga.justificativas_aprovadas(colab)
+    else:
+        just_dias = set()
+        try:
             from ponto.models import Justificativa
             jq = Justificativa.objects.filter(colaborador=colab, status='aprovada',
                                               data_turno__gte=ini, data_turno__lte=ref)
-        just_dias = (set(jq.values_list('data_turno', flat=True)) if carga is None
-                     else carga.justificativas_aprovadas(colab))
-    except Exception:
-        just_dias = set()
+            just_dias = set(jq.values_list('data_turno', flat=True))
+        except Exception:
+            just_dias = set()
     if not cobertura and not just_dias:
         return
     for i, dia in enumerate(dias_out):
```

Certificação pelo Code e opus verificador pendente [nao verificado].

_6779 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
