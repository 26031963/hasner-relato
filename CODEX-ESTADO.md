# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 05:43** · publicado em **19/12/2026 05:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 05:43 · sessao b89f190a83fd · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: completar a revalidacao sob C e isolar a releitura posterior a lavra | onde: app/chamados/reconciliador.py:1141-1170

## 1. Corrida que reprovou a j3

**Fechou para o contraexemplo de x_5.**

| Intercalamento | Resultado na c10 |
|---|---|
| C2 lê B vivo | Dispensa inicialmente os vetos exclusivos de emissão. |
| Outra transação encerra B por dedup, conservando T | C2 espera pela trava do colaborador. |
| Outra transação confirma | C2 relê B encerrado. |
| Os vetos de emissão permitem prosseguir | `_outra_cobranca_responde()` encontra T e devolve `False`. |

Fonte: `app/chamados/reconciliador.py:1111-1152`.

O sentido inverso também funciona quando alcança a trava. B encerrado na primeira leitura e vivo na segunda passa a ser destino da costura. Os testes A, B e C exigem, inclusive, o número de renascimentos registrado na trilha. `app/chamados/tests/test_emissao_reemite_c2.py:477-555`.

O placar fornecido em x_8 registra a aprovação do controle e a morte dos mutantes correspondentes. Execução independente [nao verificado].

### BLOQUEIA 1 — A autorização de emissão ainda pode estar vencida

Quando B está encerrado **nas duas leituras**, `_vetada(False)` roda somente antes da aquisição da trava. A condição `_era_costura and not _costura_no_vivo` impede sua reaplicação. Depois da lavra existe exatamente a mesma condição. `app/chamados/reconciliador.py:1114,1148,1167`.

Contraexemplo concreto:

1. Dia 25/08/2026, empresa com corte 21, B encerrado pelo sistema, régua válida e marco de saída apagado. O dia pertence à competência 09/2026 e passa pelo piso. `app/ponto/janelas.py:36-46`, `app/ponto/services/cartorio.py:324,366-379`.
2. C2 lê os vetos e recebe autorização. O administrador muda o corte da empresa para 28 pela porta existente. O mesmo dia passa à competência 08/2026, abaixo do piso. `app/colaboradores/views.py:550-578`, `app/colaboradores/services/estrutura.py:18-22`.
3. C2 adquire C, encontra B ainda encerrado e nenhuma outra cobrança viva. Continua sem reaplicar o piso. `app/chamados/reconciliador.py:1142-1152`.
4. Com competência destrancada e demais guardas satisfeitas, `abrir` pode renascer B. A porta de renascimento consulta tranca, régua e premissa, porém dispensa o piso da emissão. `app/chamados/models.py:1005-1024,1105-1126,1419-1464`.

O resultado é uma cobrança renascida abaixo do piso. O escritor de cadastro e o reate são caminhos de produção. Ocorrência efetiva desse intercalamento [nao verificado].

### Os sete vetos pedidos

Todos passam pela mesma janela quando B permanece encerrado.

| Veto | Alteração intermediária e consequência possível |
|---|---|
| Piso | Mudança do corte descrita acima. O nascimento ou renascimento pode prosseguir. `app/chamados/reconciliador.py:1043-1044` |
| Protesto | Cartório substitui protesto cobrável por `FURO_PRE_ADOCAO`, mantendo veredito `furo`. A porta de nascimento pode aceitar esse veredito, apesar da proibição do emissor. `app/ponto/supra_juiz.py:385-388`, `app/escala/models.py:1770,1927`, `app/chamados/reconciliador.py:1070-1074,1291-1295` |
| Parcial | A ata passa a declarar cobertura parcial destinada somente à lista. O cartório veta a emissão, mas C2 conserva a autorização anterior. `app/ponto/services/cartorio.py:450-455,2076-2095,2147-2152`, `app/chamados/reconciliador.py:1079-1089` |
| Ausência | Nasce ausência integral pendente. A regra de cobrança já suspende o dia, enquanto a premissa de renascimento pergunta pelo efeito de folha, que exige aprovação. `app/ponto/services/ausencia.py:466-478`, `app/ponto/turnos.py:2599-2608`, `app/chamados/models.py:1401-1403,1452-1454` |
| Isento | O DP liga o passe livre. C2 continua usando a instância antiga de `colab`. O receiver posterior silencia o chamado, preservando seu estado. `app/colaboradores/views.py:181-185`, `app/core/constants.py:13-19`, `app/chamados/services/silencio_isentos.py:44-50` |
| Veto de célula | A consulta anterior recebeu `None` e a célula passou a vetar. A porta de nascimento e a premissa de renascimento barram diversos desses casos. A equivalência integral entre essas guardas e `celula_veta_cobranca` [nao verificado]. `app/ponto/marcos.py:166-210`, `app/chamados/models.py:1204-1217,1376-1403` |
| Régua | A régua passa a degenerada ou suspeita. `abrir` e o renascimento consultam novamente o juiz canônico, protegendo o nascimento se o veto persistir. `app/chamados/models.py:1068-1072,1115-1120,1227-1244` |

A ausência integral **aprovada** também possui proteção posterior na premissa. A combinação de ausência pendente com ata ainda furada merece o RED específico. `app/chamados/juizes.py:520-546`.

Essa janela já existia na main, conforme o lado removido de x_1. A c10 acrescenta proteção à mudança de estado de B, mas deixa incompleto o compromisso D1 de decidir sob C para quem chega a `abrir`. Por isso considero o conjunto um único bloqueio. Dinheiro errado, minutos afetados e cobrança indevida efetivamente persistida em produção [nao verificado].

A cerca do alcance novo também continua antes da trava, inclusive com memo de instância para competência entregue. Uma exportação intermediária permanece uma janela possível. Efeito efetivo sobre gravado ou TXT [nao verificado]. `app/chamados/reconciliador.py:932-943,1118-1119`, `app/folha/views.py:157`.

## 2. Registro de colaboradores travados

| Situação | Resultado |
|---|---|
| Rollback de `atomic` aninhado | O registro acompanha o savepoint. Há selo específico. `app/chamados/services/trava_do_colaborador.py:32-41`, `app/chamados/tests/test_e1_v13_ordem.py:120-135` |
| Commit ou saída do atomic | O leitor devolve vazio fora de atomic e os sentinelas são funções sem efeito. `app/chamados/services/trava_do_colaborador.py:48-62` |
| Outra conexão ou alias | O registro pertence à conexão selecionada por `transaction.get_connection(using)`. As chamadas da c10 e da catraca utilizam o default. `app/chamados/services/trava_do_colaborador.py:55-84`, `app/chamados/models.py:3301-3306` |
| Colaborador inexistente | Pode constar como travado sem linha adquirida. O próprio contrato do registro documenta essa condição. `app/chamados/services/trava_do_colaborador.py:40-41,55-58` |

### FILA 13 — Savepoint manual

Contraexemplo: abrir um savepoint manual, adquirir C pela primeira vez dentro dele e executar `savepoint_rollback`. O Django não inclui o identificador desse savepoint manual na associação dos callbacks. O sentinela pode sobreviver à trava desfeita. A própria ferramenta de backfill documenta e trata essa diferença. `app/chamados/management/commands/backfill_fio_morto_e4b.py:573-576`.

Nos dois produtores de savepoint manual encontrados, os colaboradores são travados anteriormente ao savepoint. `app/chamados/services/limbo_folgas.py:267-270`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:322-336,475-489`.

Produtor pertinente de falso positivo que alcance C2 [nao verificado]. Troca de schema dentro da mesma transação com PK coincidente também permanece [nao verificado].

### Atomicidade de `_ja_travado`

Com registro válido, existe uma transação envolvente mantendo C. `abrir` possui atomic próprio e a costura toma novamente C e relê a pergunta e o destino. `app/chamados/models.py:998-1024`, `app/chamados/services/fio.py:1177-1188,1035-1050`.

A serialização do nascimento está protegida nesse ramo. O isolamento de falhas SQL apresenta a brecha abaixo.

## 3. Lavra do contexto e ordem das travas

A marca `tentou_lavrar` é colocada antes da chamada ao cartório. Depois dela, C2 atualiza a classificação nos dois sentidos. Se a lavra levantar exceção capturada e a conexão continuar utilizável, a releitura também acontece. `app/chamados/reconciliador.py:892-907,1153-1170`.

Permanece a autorização vencida quando B continua encerrado após a lavra, conforme BLOQUEIA 1.

### Ordem de aquisição

O cartório reconhece a chegada com C adquirido e Empresa ainda livre. Lavras ordinárias podem prosseguir. Quando a lavra exige Empresa, o cartório desfaz a unidade e agenda outra execução após commit. `app/ponto/services/cartorio.py:1055-1068,1082-1095,1735-1738,2421-2447,2495-2499`.

| Chamador | Conferência |
|---|---|
| Batida | Pode adquirir C previamente no retratador. `app/chamados/reconciliador.py:726-747,1830-1831` |
| Emissão | C precede o universo das disputas e chamados. Há savepoint envolvendo o reate. `app/chamados/services/disputa_emissao.py:490-504,704-720` |
| Encerramento do filho | Executa o reconciliador após commit. `app/chamados/signals.py:397-403` |
| Cron do reconciliador | Consulta as órfãs como vigia. `app/chamados/management/commands/reconciliar_chamados.py:113-114` |
| Reate | Captura exceções individualmente. `app/chamados/reconciliador.py:1953-1958` |

Ciclo novo demonstrado de Empresa contra Colaborador [nao verificado]. Há mudança real de caminho para a costura que chega sem C e precisa lavrar, pois agora pode cair no adiamento do cartório. Efeito prejudicial desse adiamento [nao verificado].

### BLOQUEIA 2 — Nova releitura SQL sem savepoint na batida

Contraexemplo condicionado a falha SQL:

1. A aprovação de justificativa toma C, trava J e registra a batida de saída dentro do mesmo atomic. `app/ponto/services/justificativa.py:283-318,362-367`.
2. O receiver alcança uma órfã de outro dia, com B vivo e ata sem lâmpadas. C2 entra em `nullcontext()` porque já possui C. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1141,1159`.
3. Após a tentativa de lavra, a **nova consulta** em `:1164` sofre erro SQL, por exemplo cancelamento da consulta pelo PostgreSQL.
4. O reate captura a exceção sem desfazer savepoint próprio. A transação da aprovação pode permanecer abortada. A próxima consulta da aprovação falha e o atomic devolve a batida junto com a aprovação. `app/chamados/reconciliador.py:1953-1958`, `app/ponto/services/justificativa.py:373-397`.

A classe de falha possui precedente e RED específico no reconciliador. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`.

O ponto de falha em `:1164` foi acrescentado pela c10. Classifico como bloqueio pela nova exposição no caminho da batida. Execução desse contraexemplo e frequência de erro SQL em produção [nao verificado].

## 4. BATIDA

- **Pode esperar.** Na costura sem C, a trava passou a anteceder a preparação do contexto. O alertador pode obrigá-la a esperar antes mesmo da lavra. `app/chamados/reconciliador.py:1141-1159`, `app/chamados/tests/test_emissao_reemite_c2.py:327-384`.
- **Pode falhar.** O BLOQUEIA 2 demonstra a nova fronteira de falha SQL quando existe atomic envolvente.
- **Pode perder a gravação da tentativa dentro do atomic.** A aprovação avulsa possui rollback integral diante da exceção. `app/ponto/services/justificativa.py:393-397`.
- Na costura sem posse anterior de C, o atomic acrescentado protege as consultas do novo bloco contra propagação de transação abortada. `app/chamados/reconciliador.py:1141-1184`.

Perda silenciosa de batida de chão causada pela volta, impasse observado e latência em produção [nao verificado].

## 5. Gerador da régua e selo AST

O gerador é uma adaptação explícita ao censo sintático. `_corpo_proprio` exclui funções aninhadas e inclui os nós da expressão geradora. `app/chamados/tests/test_o261_veto_na_porta.py:160-169`.

A cada `next(_reguas)`, Python avalia novamente `vinculo_do_emissor` e `motivo_do_veto`. A expressão não armazena a resposta anterior. Na costura viva, nenhum `next` é executado. `app/chamados/reconciliador.py:1036-1039,1103-1108`.

O import passou a acontecer antecipadamente. Fora essa diferença, o comportamento ordinário das consultas é equivalente ao da chamada direta. `app/chamados/reconciliador.py:1038-1039,1104`.

**A pergunta do selo continua respondida com verdade.** Existe uma cópia da consulta do veto antes de pedir `abrir`, exatamente o que a allowlist declara. O gerador mantém essa ocorrência visível ao contador. `app/chamados/tests/test_o261_veto_na_porta.py:52-53,203-232,292-295`.

O censo da parcial também enxerga a função local, pois usa `ast.walk` sobre a função externa. `app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:374-409`.

## 6. Comparação dos vetos com a main

Conferida a sequência removida de x_1 contra o corpo presente na cópia.

| Guarda | Emissão | Costura no vivo |
|---|---|---|
| Piso | Exigido | Dispensado |
| Isenção | Exigida | Exigida |
| Ausência | Exigida | Exigida |
| Protesto | Exigido | Dispensado |
| Parcial | Exigida | Dispensada |
| Célula | Exigida | Exigida |
| Régua | Exigida | Dispensada |

Fonte da sequência atual: `app/chamados/reconciliador.py:1042-1108`.

A ordem e os predicados são equivalentes em uma fotografia estável. A diferença na costura é a eliminação da consulta inútil de protestos que a main executava mesmo com B vivo. O motor e a cerca continuam depois desses vetos. A consulta de cobrança concorrente foi acrescentada pela obra. `app/chamados/reconciliador.py:1070-1074,1114-1152`.

A divergência temporal está concentrada no BLOQUEIA 1.

## 7. Testes, dublê e tetos [nao verificado]

**Os novos selos mordem pela regra que exercitam.**

- A exige fechamento por dedup e zero renascimento de B.
- B exige costura no renascido e exatamente um renascimento.
- C exige que o piso impeça o renascimento mesmo sem T.
- O selo da lavra exige fechamento síncrono de B, preservação de T e prova de que C estava registrada durante a tentativa.

`app/chamados/tests/test_emissao_reemite_c2.py:496-587`.

O placar fornecido registra quatro REDs correspondentes e a morte dos quatro mutantes. A lacuna é que nenhum deles mantém B encerrado nas duas leituras enquanto altera um veto de emissão. Tampouco o selo da lavra provoca exceção ou executa o cartório completo. `app/chamados/tests/test_emissao_reemite_c2.py:264,496-587`.

**Asserções antigas:** x_2 acrescenta testes e adapta o dublê, preservando as asserções anteriores. No diff inteiro, C14, C15 e o teste da API mudam expectativas conforme a eleição e o envelope aprovados. `app/ponto/tests/test_justificativa_celula_c14.py:47-74`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83-109`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113-173`.

**Dublê de memória:** continua exigindo passagem pelos protestos, chamada única de `abrir` e costura do destino. O `lambda *a, **kw` descarta o callback de lavra, portanto esse selo jamais certificará a revalidação posterior à lavra. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-121`.

**Tetos:** 224 e 32 continuam declarados, com o contador real em torno de `registrar_batida`. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296,404-414,519-534`.

A economia da consulta de protestos no vivo e o retorno barato anterior à trava são confirmados pelo código. Os números efetivamente medidos nesses dois casos [nao verificado]. `app/chamados/reconciliador.py:1070-1074,1114-1152`.

## 8. Restante do diff

Os 16 hashes de conteúdo calculados na cópia coincidem com os prefixos dos blobs finais de x_1. Identidade integral do commit e comparação direta com a árvore Git da main [nao verificado]. [nao verificado]

Conferidas as entregas principais:

- Escritor compartilhado pelas duas fronteiras. `app/api/views.py:1938-1944`, `app/ponto/views.py:1639-1648`.
- Eleição delegada ao C8 e envelope identificado pelo dia. `app/ponto/services/justificativa.py:29-40,105-121`.
- Releitura da pendente sob trava e rollback por vinculação incompleta. `app/ponto/services/justificativa.py:127-180`.
- Ícones e formulário direcionados às cobranças vivas. `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`, `app/ponto/views.py:1585-1614`.

O julgamento de x_6 sobre essas entregas permanece. Igualdade financeira antes/depois e suite integral da c10 [nao verificado]. [nao verificado]

## 9. Classes e filas

| Classe | Julgamento |
|---|---|
| Segundo juiz | Nenhum novo. Os predicados consultados continuam pertencendo aos juízes existentes. `app/chamados/reconciliador.py:1038-1108,1124-1137` |
| Segundo escritor | Nenhum novo na c10. Nascimento e costura continuam nas respectivas portas. `app/chamados/reconciliador.py:1171,1215` |
| Relógio fora da borda | A reaplicação do veto parcial lê o instante do julgamento em curso. Fora dele, conserva a leitura de relógio anterior. `app/ponto/services/cartorio.py:105-111,398,455` |
| Derivação paralela do dia | Nenhuma acrescentada pela c10. `app/chamados/reconciliador.py:1028-1033,1209-1215` |
| Órfão deixado pela volta | Sentido inverso corrigido quando chega à trava. Uma recusa barata anterior à trava continua possível pelo contrato D1. `app/chamados/reconciliador.py:1114-1119,1145-1152` |
| Comentário falso causado pela volta | A afirmação de que a leitura barata só autoriza recusa é contrariada pelo caso terminal → terminal. Integra BLOQUEIA 1. `app/chamados/reconciliador.py:1139-1149` |

**Mudança nas filas anteriores:**

- FILA 12 resolvida no intercalamento coberto por D3. `app/chamados/tests/test_emissao_reemite_c2.py:515-532`.
- FILA 7 permanece parcialmente, pois a lavra real continua sem certificação concorrente. `app/chamados/tests/test_emissao_reemite_c2.py:557-587`.
- A nova exposição SQL amplia o problema transacional anteriormente identificado na FILA 10, agora com um ponto introduzido pela volta, classificado como BLOQUEIA 2.
- Nenhuma outra fila anterior ganhou evidência suficiente de mudança de classe. A frequência de reenvio após rejeição continua [nao verificado], inclusive no anexo x_10.

A contagem do resumo considera dois bloqueios atuais e uma fila nova.

**Próximo passo:** manter a recusa barata e exigir autorização atualizada para emissão ou renascimento, inclusive após lavra com B terminal nas duas leituras. Selar a falha SQL no ramo pré-travado, preservando os tetos 224 e 32. `app/chamados/reconciliador.py:1114-1170`.

Verificação realizada somente por leitura da cópia e do material fornecido. Nenhum teste executado nesta revisão. Resultados independentes em PostgreSQL [nao verificado]. [nao verificado]

## 19/12 05:18 · sessao 6348eb2b9285 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | proximo: certificação Code e opus verificador | onde: app/ponto/turnos.py:1974.

### D1 e D2 — cura

- Os escritores passaram a usar `dono_aberto` e `dono_orfa`, e o leitor usa `dono_aberto`. O diff contém exclusivamente as três substituições de rótulo. `app/ponto/turnos.py:1974`, `:1976`, `:1988`.
- O registro passou para `_materializar_fecho_com_aviso`, preservando classe, expressão, ordinal e motivo. `app/ponto/tests/test_contract_no_batida_date.py:367`.
- A classe **P** continua correta. A função recebe `dia` já decidido e compara a data civil da saída para preencher `cross_meianoite`. `app/ponto/turnos.py:1178`, `:1182`, `:1559`.

### D3 — RED-CERTO

Executei os métodos originais dos selos sobre a árvore `app/`, carregados por AST com `unittest.TestCase`, sem importar Django. [nao verificado]

| Selo | Base | Cura | Mutante |
|---|---|---|---|
| Status literal (`app/chamados/tests/test_contract_status_literal.py:70`) | RED | Verde | RED |
| Registro por sítio (`app/ponto/tests/test_contract_no_batida_date.py:437`) | RED | Verde | RED |

**Mutantes executados em memória**

- D1. Restaurar os três rótulos antigos. O selo acusa novamente `app/ponto/turnos.py:1974` e `:1988`.
- D2. Restaurar o escopo `parear_turnos` no registro. O selo acusa um sítio sem registro e um registro obsoleto. `app/ponto/tests/test_contract_no_batida_date.py:367`, `:437`.

**Medição AST antes e depois**

| Contador | Antes | Depois |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações | 47 | 47 |
| Funções na composição | 60 | 60 |
| Arquivos examinados | 804 | 804 |
| Ilegíveis | 0 | 0 |

O resultado integral do censo apresentou SHA-256 idêntico nas duas medições. As três catracas existentes passaram. `app/core/medida_turno_do_par.py:335`, `app/core/tests/test_medida_turno_do_par.py:499`, `:525`, `:555`.

### D4 — censo de leitores

A busca textual na cópia localizou todos os usos de `votos` dentro de `_compor_fechos_adiados`. Nenhum outro leitor, teste ou mutante refere os rótulos antigos. As referências externas encontradas nomeiam a função. `app/ponto/turnos.py:1942`, `:2073`, `app/core/tests/test_medida_turno_do_par.py:158`.

### Entrega

- Diff restrito a quatro linhas nos dois arquivos autorizados. `app/ponto/turnos.py:1974`, `app/ponto/tests/test_contract_no_batida_date.py:367`.
- Juízes novos e testes novos = 0. LEI-AKITA preservada. [nao verificado]
- `git diff --check` limpo. HEAD conferido na base solicitada. Ausência de bytecode e `__pycache__` conferida por `find`.
- Suíte Django inteira após a cura e certificação final pelo Code e opus [nao verificado]. [nao verificado]

## 19/12 05:17 · sessao 6faea2b6b846 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 9 | proximo: executar a sonda de leitura na sombra | onde: app/docs/BACKLOG.md:2079,2137,2139,2141,2170,2410,2475,2512,2536

## Resultado da leitura

| Obra | BACKLOG atual | Sonda | Estado na main |
|---|---:|---|---|
| V3-ALIMENTACAO-VAZIA | 2079 | SIM | CURADA no caso original |
| NOTURNO-A-ACHADOS-OPUS-V10B | 2137 | SIM | Cura parcial |
| PARTIDO-HE-NOTURNA-SAIDA-BRUTA | 2139 | SIM | Aberta |
| INTERVALO-12X36-PAUSA-ENTRE-PARES | 2141 | SIM | Aberta |
| PORTA-DO-RESOLVER-CONFERE-OFERTA | 2170 | NÃO | Aberta |
| RELAVRA-11-DOS-50 | 2410 | NÃO | Reversão [nao verificado] |
| INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | 2475 | NÃO | Cura parcial |
| PORTA-EXPORT-FOTO-NAO-INVALIDA | 2512 | NÃO | Aberta |
| V2-I2-FILA | 2536 | SIM | Cura parcial |

Referências das linhas na tabela em `app/docs/BACKLOG.md`. As provas de código e testes seguem abaixo.

A cópia está identificada pelo hash informado. A confirmação independente do commit pelo Git ficou indisponível porque a cópia não contém os metadados do repositório. [nao verificado] [nao verificado]

As contagens atuais de colaboradores e dias das três competências ainda são [nao verificado]. Foram inspecionados os testes existentes, cuja execução também permanece [nao verificado]. [nao verificado]

## 1. V3-ALIMENTACAO-VAZIA

**BACKLOG:** `app/docs/BACKLOG.md:2079`.

**CURADA no caso original de ausência de pares.**

A validação de procedência passou a distinguir os dias com contribuições financeiras efetivas dos dias sem rubricas. A recusa de rubrica sem dono continua existindo. `app/ponto/services/dia_pago.py:285-338`.

O calculador também passou a visitar explicitamente os dias bloqueados pelo motor, incluindo-os no universo das rubricas. `app/ponto/calculador/alimentacao.py:533-544`.

**Provas:**

- O teste `test_c10_R5_sem_pares_grava_as_duas_linhas_de_ajuste` verifica rubricas vazias e a existência dos ajustes motor e oráculo, sem falha técnica. `app/ponto/tests/test_feriado_um_juiz.py:596-606`.
- O teste de saída antecipada sem procedência mantém a recusa. `app/ponto/tests/test_feriado_um_juiz.py:531-540`.

**Medir por competência:**

- Colaboradores para os quais `rubricas_por_dia` devolve vazio.
- Dias cobertos pela apuração desses colaboradores.
- Quantos desses colaboradores continuam sem linha de ajuste do oráculo.

**SIM.** As autoridades são `insumos_do_calculador` e `rubricas_por_dia`, alimentadas pelo resultado real do fechamento. `app/ponto/calculador/alimentacao.py:322,416`; `app/ponto/services/fechamento.py:1514-1524`.

A causa histórica da ausência de uma linha lavrada permanece [nao verificado].

## 2. NOTURNO-A-ACHADOS-OPUS-V10B

**BACKLOG:** `app/docs/BACKLOG.md:2137`.

**CURADA parcialmente.**

A grade passou a ler as pontas efetivamente recortadas pelo motor. O teste da cauda noturna confirma essa leitura. `app/ponto/janela_he.py:203-310`; `app/colaboradores/tests/test_relogio_riscado_calendario.py:127-163`.

A regra de feriado no cálculo mensal recebe o dia da jornada resolvido pelo motor. `app/ponto/motor_calculo_v2.py:1039-1054`; `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:305-315`.

Continua sendo necessário conferir a divergência entre o dia lido pela janela e o dia publicado após a resolução de herança e virada. `app/ponto/motor_calculo_v2.py:2663-2695,2744-2748`.

**Medir por competência:**

- Dias cuja data da janela diverge do mapa `dia_da_jornada`.
- Dias em que a janela recorreu à data civil por falta de resposta do juiz.
- Dias em que essa diferença de data altera a resposta do predicado da dobra.
- Dias com acusação L-084 e recorte efetivo simultâneos.

**SIM.** As funções reais são `MotorBase._dia_do_turno_do_par`, `MotorBase._feriado_dobra_no_dia` e `recortes_da_janela_por_dia`. `app/ponto/motor_calculo_v2.py:1017,1039,1797-1809`; `app/ponto/janela_he.py:203`.

O efeito financeiro de uma correção integral e a preservação do gravado durante REGEN permanecem [nao verificado].

## 3. PARTIDO-HE-NOTURNA-SAIDA-BRUTA

**BACKLOG:** `app/docs/BACKLOG.md:2139`.

**Aberta.**

O Partido calcula o trabalhado pelas pontas efetivas. O split da HE noturna utiliza a saída bruta quando não existe `saida_da_base_da_he`. `app/ponto/motor_calculo_v2.py:3198-3209,1138-1143`.

**Medir por competência:**

- Colaboradores e dias do Partido com cauda recortada e split de HE realizado.
- Desses, quantos apresentam diferença de HE noturna quando o mesmo juiz recebe as pontas efetivas.

**SIM.** Observar a chamada verdadeira de `_aplicar_he_noturna` e chamar `he_noturna` com os mesmos insumos, modificando somente as pontas da comparação. `app/ponto/motor_calculo_v2.py:430-471,1127-1147,3445`.

O teste existente comprova a permanência do recorte da cauda no Partido. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:141-152`.

A diferença medida nesse split isolado ainda precisa ser confrontada com a rubrica final da jornada para quantificar a correção financeira. [nao verificado]

## 4. INTERVALO-12X36-PAUSA-ENTRE-PARES

**BACKLOG:** `app/docs/BACKLOG.md:2141`.

**Aberta.**

O `Motor12x36.calcular_periodo` calcula a intrajornada suprimida por par, considerando a pausa interna. `app/ponto/motor_calculo_v2.py:3044,3072-3093`.

O teste F10h caracteriza dois pares, 660 minutos trabalhados, 60 minutos suprimidos e 600 minutos de HE 100 de feriado. O teste que exige a correção para 660 minutos de HE continua marcado como `expectedFailure`. `app/ponto/tests/test_o280_bateria_da_lei.py:1625-1677`.

**Medir por competência:**

- Universo de dias 12x36 com par fechado.
- Dias com dois ou mais pares fechados, pausa entre pares reconhecida pelo núcleo e intrajornada indenizada pelo motor.

**SIM.** O motor fornece os períodos e a intrajornada. `minutos_do_oraculo` reconhece a pausa entre pares pertencentes ao mesmo dia da jornada. `app/ponto/calculador/nucleo.py:42,120-158`.

Essa contagem identifica candidatos ao defeito. O direito à pausa e o valor integral da correção precisam ser confirmados para cada caso. [nao verificado]

## 5. PORTA-DO-RESOLVER-CONFERE-OFERTA

**BACKLOG:** `app/docs/BACKLOG.md:2170`.

**Aberta. NÃO para reprodução integral.**

O POST delega diretamente para `veredito_celula`, que verifica impedimentos e pode materializar batidas ou ausências. `app/ponto/views.py:3651-3665`; `app/ponto/services/veredito_celula.py:349-384,480-508`.

O teste demonstra a ausência de oferta em dia sem pergunta e o sucesso do POST direto em dias sem pergunta. `app/ponto/tests/test_resolver_passa_na_frente.py:332-347,531-543`.

**Medida de leitura mais próxima:**

- Dias passados materializados, por colaborador.
- Dias com oferta atual falsa, sem tranca.
- Dias cuja oferta é desconhecida.

A autoridade é `resolver_dia_oferecido_nas_datas`, combinada com `dias_trancados(..., acervo=True)`. `app/colaboradores/services/calendario.py:218-265`; `app/chamados/juizes.py:1126-1135`.

A sonda reutiliza a apuração mensal quando o calendário solicita o motor. A reprodução exata da oferta histórica e a aceitação efetiva do POST continuam [nao verificado].

## 6. RELAVRA-11-DOS-50

**BACKLOG:** `app/docs/BACKLOG.md:2410`.

**NÃO.** A prova exigida envolve fotografia anterior à relavratura, execução e reversão. O comando fotografa os campos do mensal e recalcula. A lavratura substitui linhas de `DiaPago`. `app/ponto/management/commands/recalcular_fechamento.py:54-71,121-146`; `app/ponto/services/dia_pago.py:394`.

A lista completa dos 47 colaboradores e a conclusão da reversão estão [nao verificado].

**Medida de leitura mais próxima, nas três competências:**

- Colaboradores cujo fechamento recalculado diverge do mensal gravado.
- Dias com divergência de abono, previsto ou realizado onde existe resposta da grade.
- Dias cujo furo lavrado diverge do furo afirmável calculado.
- Dias com furo afirmável sem a correspondente linha lavrada.

As autoridades são `recalcular_fechamento_mes`, seu parâmetro `coletar_furos` e `por_dia_da_grade`. `app/ponto/services/fechamento.py:648-653,684-696,1140-1145`; `app/ponto/services/dia_pago.py:399-439`.

A identidade do TXT 11, os hashes 09/10, o INSS da relavratura e a reversão dos 47 permanecem [nao verificado].

## 7. INVALIDAR-PREVISTO-ALCANCA-EXPORTADA

**BACKLOG:** `app/docs/BACKLOG.md:2475`.

**CURADA parcialmente. NÃO para reprodução integral.**

`invalidar_previsto` passou a excluir as competências guardadas. A guarda depende também da presença da competência em `GUARDA_COMPETENCIA`. `app/ponto/services/fechamento.py:39-53,1932-1944,2019-2031`.

**Provas:**

- A edição real preserva o mensal e o hash da competência guardada. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99-120`.
- O teste da competência de outubro exportada fora da guarda confirma a invalidação de `previsto_em` e `derivado_em`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:145-156`.

**Medida de leitura mais próxima:**

- Colaboradores com mensal exportado fora da guarda.
- Desses, quantos possuem carimbo preenchido e quantos já estão sem carimbo.
- Dias da janela potencialmente alcançada pelo carimbo mensal.

As autoridades são `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`. `app/ponto/services/fechamento.py:1867-1889,1932-1944`.

O número de dias cujo valor efetivamente mudou após a edição e a causa do carimbo ausente estão [nao verificado].

## 8. PORTA-EXPORT-FOTO-NAO-INVALIDA

**BACKLOG:** `app/docs/BACKLOG.md:2512`.

**Aberta. NÃO para reprodução da mutação.**

`estado_da_porta` verifica o dia, a tentativa e o carimbo correspondente. A resposta `PRONTA` deriva dessa fotografia. `app/folha/porta_export.py:1367-1407`.

A medição real dos insumos está em `medir`. Ela executa testemunhas do espelho, PDF e TXT, incluindo uma conferência que percorre a frota. `app/folha/porta_export.py:374-378,532-554,690-701`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-78`.

**Medida de leitura próxima incluída na sonda:**

- Colaboradores em empresas cuja porta está `PRONTA`.
- Colaboradores cujo mensal foi tocado depois do carimbo.
- Colaboradores e dias cujo `DiaPago` foi lavrado depois do carimbo.

A sonda usa `estado_da_porta` e os timestamps dos registros, evitando outra apuração completa da frota. `app/folha/porta_export.py:1367-1407`; `app/inteligencia/models.py:81-96`; `app/ponto/models.py:385,483-484`.

Uma nova chamada de `medir` permitiria confrontar a fotografia com as falhas atuais. O toque posterior isoladamente não comprova alteração dos valores nem a permanência indevida do verde. [nao verificado] [nao verificado]

## 9. V2-I2-FILA

**BACKLOG:** `app/docs/BACKLOG.md:2536`.

**CURADA parcialmente.**

| Achado | Prova da cura na cópia |
|---|---|
| Esmeril contava períodos como dias | `app/ponto/services/esmeril_espelho.py:185-207`; `app/ponto/tests/test_esmeril_espelho.py:170-206` |
| Duplicação da dobra | `app/ponto/motor_calculo_v2.py:1994-2017`; `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385-395` |
| Predicado de dobra na releitura V3 | `app/ponto/calculador/periodo.py:794-796`; `app/ponto/tests/test_o280_bateria_da_lei.py:4542-4558` |
| Testemunha por data civil | `app/folha/porta_export.py:103-126`; `app/folha/tests/test_porta_do_export.py:362-423` |
| Banco e DSR comerciais | `app/ponto/motor_calculo_v2.py:3735-3795`; `app/ponto/tests/test_ramo2_heranca_vao.py:532-557` |
| Espelho e PDF por jornada | `app/ponto/services/espelho.py:54-88,360-366`; `app/relatorios/pdf_espelho.py:176-179`; `app/relatorios/tests/test_ramo2_c15_pdf.py:63-67` |

**SIM para os seguintes pontos:**

- Divergências do split entre as pontas brutas e as efetivas, usando `he_noturna`. `app/ponto/motor_calculo_v2.py:430,1127-1147`; `app/ponto/calculador/alimentacao.py:83-125`.
- Exposição ao guarda das 26 horas, usando `minutos_noturnos` e `MAX_TURNO_MIN`. `app/ponto/motor_calculo_v2.py:82-95,204`.
- Divergências entre o motor recalculado e o `DiaPago`, usando `dias_fora_do_dia_pago` e `he_acima_do_teto_por_dia`. `app/folha/porta_export.py:26-126,319-372`.
- Assinaturas A1/A6 do esmeril, alimentadas com o resultado mensal já calculado. `app/ponto/services/esmeril_espelho.py:79,165-207`.
- Ausência de dias do oráculo correspondentes aos do motor e diferenças em `horas_extras_100_noturna` nas datas comuns. `app/ponto/models.py:317-350`.

O limite de 26 horas também atua antes do cálculo, rejeitando o fechamento de determinados pares. `app/ponto/turnos.py:1430-1463`; `app/ponto/tests/test_o280_bateria_da_lei.py:2349-2366`. O alcance dos pares descartados antes de chegar ao motor permanece [nao verificado].

A causa das 184 falhas históricas de lavratura permanece [nao verificado].

## Sonda única

A sonda abaixo conserva a proteção transacional do anexo x_3. Calcula o fechamento uma vez por empresa e competência, reaproveitando resultados, fatias, splits e grade nas nove seções. A entrada utilizada admite explicitamente leitura sem lavratura. `app/ponto/services/fechamento.py:648-678,746,1383-1389`.

As testemunhas do espelho, calendário e esmeril alimentadas pela apuração mensal são identificadas como aproximações quando a chamada original possui outra janela ou alimentação. `app/folha/porta_export.py:76`; `app/ponto/services/espelho.py:388-406`; `app/ponto/services/esmeril_espelho.py:165-183`.

Execução e validação integral da sonda na sombra [nao verificado].

```python
import logging
import math
import traceback
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, datetime, timedelta
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa
from colaboradores.services.calendario import (
    resolver_dia_oferecido_nas_datas,
)
from chamados.juizes import dias_trancados
from escala.models import CelulaDia
from escala.utils import (
    intervalo_declarado_do_dia,
    minutos_previstos_do_dia,
)
from folha import export as folha_export
from folha import porta_export
from ponto import motor_calculo_v2 as mv
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    rubricas_por_dia,
)
from ponto.calculador.nucleo import (
    minutos_do_oraculo,
    periodos_do_resultado,
)
from ponto.calculador.regras import particionar_ft
from ponto.janela_he import recortes_da_janela_por_dia
from ponto.janelas import janela_fechamento
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import espelho, fechamento
from ponto.services.dia_pago import por_dia_da_grade
from ponto.services.esmeril_espelho import assinaturas_do_colab
from ponto.management.commands.recalcular_fechamento import RUBRICAS

ALVOS = ((2026, 10), (2026, 11), (2026, 12))
AGORA = datetime.fromisoformat("2026-12-19T02:00:00-03:00")
HOJE = AGORA.date()
UM_DIA = timedelta(days=1)

OBRAS = (
    "V3-ALIMENTACAO-VAZIA",
    "NOTURNO-A-ACHADOS-OPUS-V10B",
    "PARTIDO-HE-NOTURNA-SAIDA-BRUTA",
    "INTERVALO-12X36-PAUSA-ENTRE-PARES",
    "PORTA-DO-RESOLVER-CONFERE-OFERTA",
    "RELAVRA-11-DOS-50",
    "INVALIDAR-PREVISTO-ALCANCA-EXPORTADA",
    "PORTA-EXPORT-FOTO-NAO-INVALIDA",
    "V2-I2-FILA",
)

logging.disable(logging.CRITICAL)


def dia(valor):
    return date.fromisoformat(valor) if isinstance(valor, str) else valor


def janela(ini, fim):
    return {
        ini + timedelta(days=i)
        for i in range(max(0, (fim - ini).days + 1))
    }


def numero(valor):
    if valor is None:
        return None
    if isinstance(valor, bool):
        raise TypeError("valor_numerico")
    n = Decimal(str(valor))
    if not n.is_finite():
        raise ValueError("valor_finito")
    return n


def diferentes(a, b):
    return numero(a) != numero(b)


def ler(funcao):
    try:
        with transaction.atomic():
            return funcao()
    except Exception as erro:
        return erro


def exigir(valor):
    if isinstance(valor, Exception):
        raise valor
    return valor


class Medicao:
    def __init__(self):
        self.universo = set()
        self.medidas = defaultdict(lambda: [set(), set()])
        self.erros = Counter()

    def contar(self, nome, cid, universo, casos):
        universo = {(cid, d) for d in universo}
        casos = {(cid, d) for d in casos}
        if not casos <= universo:
            raise ValueError("casos_fora_do_universo")
        self.medidas[nome][0] |= universo
        self.medidas[nome][1] |= casos

    def mensal(self, nome, cid, caso):
        self.contar(nome, cid, [None], [None] if caso else [])

    def erro(self, nome, exc):
        quadros = traceback.extract_tb(exc.__traceback__)
        local = (
            f"{quadros[-1].filename}:{quadros[-1].lineno}"
            if quadros else "[nao verificado]"
        )
        self.erros[(nome, type(exc).__name__, local)] += 1

    def executar(self, nome, funcao):
        resultado = ler(funcao)
        if isinstance(resultado, Exception):
            self.erro(nome, resultado)

    def imprimir(self, ano, mes):
        print(f"COMPETENCIA {mes:02d}/{ano}")
        print("UNIVERSO_OFICIAL_COLABS", len(self.universo))
        if not self.universo:
            print("UNIVERSO_OFICIAL", "nao sei")

        amostra = set()

        for nome, (u, a) in sorted(self.medidas.items()):
            uc = {cid for cid, d in u}
            ac = {cid for cid, d in a}
            ud = {(cid, d) for cid, d in u if d is not None}
            ad = {(cid, d) for cid, d in a if d is not None}
            amostra |= ac

            print(
                nome,
                "universo_colabs", len(uc),
                "casos_colabs", len(ac) if uc else "nao sei",
                "universo_dias", len(ud),
                "casos_dias", len(ad) if ud else "nao sei",
            )

        if not self.medidas:
            print("RESULTADO", "nao sei")

        for (nome, tipo, local), quantidade in sorted(self.erros.items()):
            print("ERRO", nome, tipo, local, "quantidade", quantidade)

        if self.erros:
            print("COBERTURA", "PARCIAL; resultados faltantes nao sei")

        return amostra


# app/ponto/services/fechamento.py:167,342,413,991,1389
# app/ponto/motor_calculo_v2.py:1127-1147
def calcular_frota_empresa(s, colaboradores):
    aps = {}
    grades = {}
    furos = {}

    apurar_real = fechamento.apurar_por_fatia
    grade_real = folha_export.grade_do_fechamento
    juiz_split = mv.he_noturna

    def observar_grade(mensal):
        grade = grade_real(mensal)
        grades[mensal.colaborador_id] = grade
        return grade

    def observar(
        colab, ini, fim, batidas, escalas, celulas, montar_motor, **kwargs
    ):
        fatias = []
        splits = {}
        defaults = montar_motor.__kwdefaults__ or {}

        with ExitStack() as pilha:

            def montar(esc, inicio_fatia, fim_fatia):
                motor = montar_motor(esc, inicio_fatia, fim_fatia)
                calcular_real = motor.calcular_mes
                split_real = motor._aplicar_he_noturna

                def calcular(*args, **kw):
                    resultado = calcular_real(*args, **kw)
                    fatias.append((motor, esc, resultado))
                    return resultado

                def observar_split(periodo):
                    def julgar(**insumos):
                        resposta = juiz_split(**insumos)
                        splits[id(periodo)] = SimpleNamespace(
                            motor=motor,
                            entrada=periodo.efetivo_entrada,
                            saida=periodo.efetivo_saida,
                            saida_bruta=periodo.saida,
                            fim_base=periodo.saida_da_base_da_he,
                            insumos=dict(insumos),
                            resposta=resposta,
                        )
                        return resposta

                    with patch.object(mv, "he_noturna", n

[truncado em 20000 de 43082 caracteres]

## 19/12 05:11 · sessao d5877b5064b1 · - · - · origem=Ronald (tmux)

- **INTERVALO-12X36-PAUSA-ENTRE-PARES — SIM, aberta.** A medição por leitura conta colaboradores e dias de motor `Motor12x36` com múltiplos pares fechados, pausa entre pares reconhecida por `minutos_do_oraculo` e intrajornada indenizada pelo motor. O teste F10h caracteriza 60 minutos indevidamente indenizados e a diferença entre 600 e 660 minutos de HE 100 de feriado. O teste da correção permanece `expectedFailure`. `app/docs/BACKLOG.md:2141`, `app/ponto/motor_calculo_v2.py:3044`, `app/ponto/motor_calculo_v2.py:3072`, `app/ponto/calculador/nucleo.py:156`, `app/ponto/tests/test_o280_bateria_da_lei.py:1665`. O valor da correção na frota permanece [nao verificado].

- **V2-I2-FILA — parcialmente curada.** Permanecem mensuráveis divergência do split com pontas efetivas, divergência entre versões lavradas e exposição ao guarda de 26 horas. `app/docs/BACKLOG.md:2536`, `app/ponto/motor_calculo_v2.py:1127`, `app/ponto/calculador/alimentacao.py:83`, `app/ponto/motor_calculo_v2.py:94`.

- Curas comprovadas por código e testes existentes: [nao verificado]
  - Esmeril conta dias únicos pelo juiz. `app/ponto/services/esmeril_espelho.py:185`, `app/ponto/tests/test_esmeril_espelho.py:170`.
  - Dobra centralizada em um escritor. `app/ponto/motor_calculo_v2.py:1994`, `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385`.
  - Testemunha agrupa por dia da jornada. `app/folha/porta_export.py:106`, `app/folha/tests/test_porta_do_export.py:362`.
  - Banco e DSR comercial leem o dia publicado. `app/ponto/motor_calculo_v2.py:3737`, `app/ponto/motor_calculo_v2.py:3780`, `app/ponto/tests/test_ramo2_heranca_vao.py:532`.
  - Espelho e PDF reutilizam a apuração por dia. `app/ponto/services/espelho.py:54`, `app/relatorios/pdf_espelho.py:176`, `app/relatorios/tests/test_ramo2_c15_pdf.py:63`.
  - Releitura v3 lê a dobra do período. `app/ponto/calculador/periodo.py:794`, `app/ponto/tests/test_o280_bateria_da_lei.py:4542`.

As 184 recusas históricas dependem de logs indisponíveis [nao verificado]. A leitura próxima compara as linhas `DiaPago` de ambas as versões, contando ausências e divergências nas datas comuns, sem atribuir motivo à ausência. `app/ponto/services/fechamento.py:1507`, `app/ponto/services/dia_pago.py:583`.

Os testes foram inspecionados no código. Resultado de execução [nao verificado]. [nao verificado]

## 19/12 05:10 · sessao db56136a3ec4 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar REDs, mutantes e inteira | onde: app/ponto/juiz_batida.py:285

## D1 e D3 — Cura

Retirei o import de `TOLERANCIA_INTRA_MIN` e simplifiquei o ramo `UMA_PONTA` sem `valoracao_main` para `deficit = devido_total if base > 360 else 0.0`. `app/ponto/juiz_batida.py:286,318`.

## D2 — Prova da comparação morta em produção

**Há uma distinção importante entre jornada cadastral e base efetiva.**

As duas chamadas de `_valorar_pausa` obtêm o devido por `_devido_intervalo`, que consulta o piso da jornada **cadastral**. `app/ponto/juiz_batida.py:458,514,853,856`.

| Jornada cadastral | Menor devido positivo aceito |
|---|---:|
| Até 240 min | 1 min |
| 241–360 min | 15 min |
| Acima de 360 min | 60 min |

Fonte: `app/escala/models.py:6,594,713`, `app/ponto/juiz_batida.py:275-283`.

Acima de 360 minutos **cadastrais**, a prova fecha:

- Nominal de pelo menos 60 minutos retorna o próprio nominal.
- Nominal inferior a 30 minutos, pausa única e violação comprovada do piso de 60 retornam 60.
- Os demais cadastros sublegais retornam `None` e entram em conservação.
- Perfil divergente do nominal entra em conservação antes da valoração.

`app/ponto/juiz_batida.py:275-301,804,972`, `app/escala/models.py:594-607`.

A segurança da retirada em produção decorre também dos caminhos de chamada:

| Caminho | `valoracao_main` | Estado `UMA_PONTA` |
|---|---|---|
| Motor mensal | Presente | Possível |
| Composição aberta | Ausente | Inalcançável |
| Ata com contexto fornecido diretamente nos testes | Ausente | Possível | [nao verificado]

O motor mensal fornece a valoração completa. A composição aberta usa `contextos_abertos`, acrescenta `parcelas_fechadas` e chega obrigatoriamente à geometria pela presença de `evidencia_composicao`. A geometria produz `B1`, `BATIDA` ou `ABAIXO_PISO`. `app/ponto/motor_calculo_v2.py:2138,2841-2852,2979-2984`, `app/ponto/juiz_batida.py:829-856,940-965,1051`.

**Ressalva numérica.** Cadastro de 240 minutos, pausa nominal de 1 minuto e presença de 361 minutos podem produzir devido de 1 minuto. No motor mensal, a valoração histórica recebe a tolerância como dado e entrega déficit zero. Acrescentei esse controle. Num contexto fornecido diretamente sem `valoracao_main`, esse mesmo caso passaria de zero para 1 minuto pela f11. Execução [nao verificado]. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:242-251`, `app/ponto/juiz_batida.py:275,316-318,778-782`.

Adotei, portanto, a prova de inalcançabilidade do ramo em produção como fundamento da cura. A hipótese numérica isolada seria insuficiente.

## D5 — Controles construídos

| Base efetiva | Trabalhado | Desconto | Déficit esperado |
|---:|---:|---:|---:|
| 241 | 241 | 0 | 0 |
| 355 | 355 | 0 | 0 |
| 360 | 360 | 0 | 0 |
| 361 | 361 | 0 | 60 |
| 720 | 720 | 0 | 60 |

Todos os casos usam `UMA_PONTA`, cadastro com pausa de 60 minutos e contexto sem `valoracao_main`. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217-240`.

O segundo teste prende o mínimo cadastral com jornada de 361 minutos, nominais de 1, 10, 29 e 60 minutos e perfil correspondente. Em cada caso, exige devido de 60, desconto zero, trabalhado de 361 e uma hora indenizada tanto na decisão quanto na rubrica lavrada. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:97-125`.

Execução dos controles [nao verificado].

## D6 — Selos conferidos

| Selo | Conferência por fonte |
|---|---|
| `test_juiz_batida.py:222` | Nenhum nome proibido na AST entregue. |
| `test_c19_pergunta_propria.py:124` | Zero leituras cruas de `acesa`. |
| `test_e3_metade_intervalo_cadastrado.py:202` | `minimo_intervalo_legado` continua consultando `piso_intervalo_art71`. |
| `test_contract_juiz_batida.py:68,161` | Autoridade `periodos_do_dia` presente. |
| `core/tests/test_medida_turno_do_par.py:537` | Composição idêntica de 82 funções, oito pareadores e 53 derivações de dia, medida antes e depois. |
| `core/tests/test_medida_leitor_do_dia.py:39-55` | Resultados dos detectores de status e dinheiro idênticos para a fonte alterada. |
| `test_tripwire_b5j_universo_de_apuracao.py:206` | AST das chamadas idêntica. |
| `bin/esmeril_batida_censo.py:181,214` | Chamadas e nomes das funções idênticos. |

Os carregadores de fonte em `app/ponto/tests/test_atela_pergunta_sem_par.py:596` e `app/ponto/tests/test_resolver_f1a.py:408` também foram localizados. Execução dos respectivos testes [nao verificado].

## RED-CERTO — Mutantes sobre a entrega

### 1. Tolerância de volta ao juiz

Deve morrer `test_o_juiz_NAO_paga_nada`, pela presença do nome proibido. Conferi o predicado da AST na f10, na entrega e no mutante em memória. `app/ponto/tests/test_juiz_batida.py:233-242`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -283,7 +283,7 @@
 
 
 def _valorar_pausa(pausa, pecas, devido_total, quantidade, contexto):
-    from ponto.motor_calculo_v2 import MotorBase, minutos_noturnos_dos_intervalos
+    from ponto.motor_calculo_v2 import MotorBase, TOLERANCIA_INTRA_MIN, minutos_noturnos_dos_intervalos
 
     e, s, s_he, bruto, base, _ = _medidas_intervalo(contexto)
     recorte = MotorBase._intervalos_na_janela(e, s, pecas)
@@ -315,7 +315,7 @@
         if legado is not None:
             deficit = _valoracao_intervalo_main(contexto)['deficit']
         else:
-            deficit = devido_total if base > 360 else 0.0
+            deficit = devido_total if base > 360 and devido_total > TOLERANCIA_INTRA_MIN else 0.0
     noturno = minutos_noturnos_dos_intervalos(
         e, s, recorte, prorrogacao=contexto['prorrogacao_pos5h'])
     pausa.update(segmentos=recorte, desconto=desconto, desconto_base=desconto_base,
```

### 2. Déficit zerado sem `valoracao_main`

Devem morrer:

- `test_uma_ponta_sem_valoracao_main_preserva_minutos`, nos casos de 361 e 720 minutos. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217`.
- `test_uma_ponta_sem_valoracao_main_minimo_do_cadastro_acima_de_seis_horas`, pela perda dos 60 minutos de déficit. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:97`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -315,7 +315,7 @@
         if legado is not None:
             deficit = _valoracao_intervalo_main(contexto)['deficit']
         else:
-            deficit = devido_total if base > 360 else 0.0
+            deficit = 0.0
     noturno = minutos_noturnos_dos_intervalos(
         e, s, recorte, prorrogacao=contexto['prorrogacao_pos5h'])
     pausa.update(segmentos=recorte, desconto=desconto, desconto_base=desconto_base,
```

## Entrega

Somente os três arquivos autorizados foram alterados. Parse AST dos três arquivos e `git diff --check` concluídos. REDs, execução dos mutantes, inteira e certificação final **[nao verificado]**.

**LEI-AKITA:** origem=`app/ponto/juiz_batida.py:285`, testemunha=decisão da pausa, RED=`app/ponto/tests/test_juiz_batida.py:222`, quem-mais-le=`app/ponto/motor_calculo_v2.py:2153`, `app/ponto/calculador/regras.py:869` e `app/ponto/calculador/periodo.py:357`, juízes novos=0, padrão=juiz único.

## 19/12 05:10 · sessao f1dad9b9e8e8 · - · - · origem=Ronald (tmux)

- **PORTA-DO-RESOLVER-CONFERE-OFERTA, NAO.** O POST delega diretamente para `veredito_celula`, que confere tranca e perguntas e materializa batidas ou ausências. A oferta do calendário é outro juiz. Os testes demonstram dias sem oferta e POST em dias sem perguntas com sucesso. Proxy de leitura, por competência e colaborador, contar dias materializados sem oferta atual e sem tranca, usando `resolver_dia_oferecido_nas_datas` e `dias_trancados(..., acervo=True)`. Oferta `None` significa desconhecida. Oferta no instante histórico e êxito de POST direto permanecem [nao verificado]. `app/docs/BACKLOG.md:2170`; `app/ponto/views.py:3651-3665`; `app/ponto/services/veredito_celula.py:349-384,480-508,532-534`; `app/colaboradores/services/calendario.py:218-265`; `app/chamados/juizes.py:1092-1106,1126-1131`; `app/ponto/tests/test_resolver_passa_na_frente.py:332-347,531-543`.

- **RELAVRA-11-DOS-50, NAO.** `foto()` lê exclusivamente FechamentoMensal e o comando fotografa novamente após recalcular. `DiaPago.lavrar` apaga linhas existentes. Não há prova da foto anterior ao apagamento, reversão nem preservação de TXT e hashes nos dados fornecidos. Proxy comparar as rubricas canônicas atuais com a apuração mensal reutilizada, preservando `None`, e os dias de furo com o `coletar_furos` do mesmo cálculo, que aplica o teto temporal real. Os únicos IDs excluídos do grupo de 47 constam do BACKLOG; a lista completa de candidatos está [nao verificado]. `app/docs/BACKLOG.md:2410`; `app/ponto/management/commands/recalcular_fechamento.py:54-71,121-146`; `app/ponto/services/dia_pago.py:394`; `app/ponto/services/fechamento.py:648-653,684-696,1140-1145`; `app/ponto/models.py:358-376`.

- **INVALIDAR-PREVISTO-ALCANCA-EXPORTADA, NAO, cura parcial.** A main preserva as competências guardadas; a guarda exige chave em `GUARDA_COMPETENCIA` e exportação vigente. A chave da 10 saiu. O teste de edição real preserva linha e hash da 09 guardada; o teste de exportada fora da guarda confirma invalidação de outubro. Proxy contar mensais exportados não guardados com `previsto_em` preenchido e mensais sem carimbo, com a autoridade `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`. O carimbo é mensal; dias de alteração de valores e causa de carimbo ausente ficam [nao verificado]. `app/docs/BACKLOG.md:2475`; `app/ponto/services/fechamento.py:39-53,1867-1889,1932-1944,2019-2031`; `app/escala/signals.py:137-146`; `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99-120,145-156`.

- **PORTA-EXPORT-FOTO-NAO-INVALIDA, NAO para reprodução da mutação.** O leitor `estado_da_porta` confere dia, tentativa e carimbo, sem reconsultar os insumos. A leitura mais direta é `medir`, que pode confrontar `falhas` atuais com carimbo verde vigente, mas roda espelho e PDF por pessoa, incluindo comando global `cartao_x_txt_divergentes` em cada empresa. Proxy de menor custo usar `estado_da_porta`, selecionar `PRONTA` e contar colaboradores com FechamentoMensal tocado ou DiaPago lavrado depois de `carimbo.calculado_em`, contando também os dias do DiaPago. Identifica toque posterior observável, perda de linhas e alteração dos valores continuam [nao verificado]. `app/docs/BACKLOG.md:2512`; `app/folha/porta_export.py:374-378,532-554,690-701,716-780,784-821,1367-1407`; `app/inteligencia/models.py:81-96`; `app/ponto/models.py:385,483-484`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-78`.

As APIs e os testes foram inspecionados na cópia. Resultados de produção e execução da sonda estão [nao verificado]. [nao verificado]

## 19/12 05:09 · sessao b738a14bc663 · - · - · origem=Ronald (tmux)

- **V3-ALIMENTACAO-VAZIA — CURADA no caso original sem pares.** A validação exige procedência para dias com rubricas ou contribuições não nulas de períodos, e continua recusando rubricas sem dono. O teste de ausência de pares exige as duas linhas de ajuste, motor e oráculo. A recusa quando há antecipação sem rubrica permanece testada. `app/ponto/services/dia_pago.py:285-338`, `app/ponto/tests/test_feriado_um_juiz.py:597-606`, `:531-540`. A leitura pode medir os colaboradores cujo `rubricas_por_dia` retorna vazio e a ausência do ajuste oráculo persistido, sem atribuir causalidade histórica. `app/ponto/calculador/alimentacao.py:416`, `:522-544`, `app/ponto/models.py:317`.

- **NOTURNO-A-ACHADOS-OPUS-V10B — cura parcial.** A marcação visual agora lê o recorte publicado pelo motor, com teste do cenário da cauda noturna trabalhada. `app/ponto/janela_he.py:203-231`, `:234-310`, `app/colaboradores/tests/test_relogio_riscado_calendario.py:127-163`. A janela ainda pode ler o dia cru do juiz ou a data civil, enquanto o dia publicado pela apuração considera herança e virada. Medir por fatia as diferenças entre `motor._dia_do_turno_do_par(p.entrada)` e `resultado.dia_da_jornada[id(p)]`, o retorno sem juiz, diferenças do predicado `_feriado_dobra_no_dia` entre as datas e coincidências dos recortes com dias acusados. `app/ponto/motor_calculo_v2.py:1039-1054`, `:2663-2695`, `:2744-2748`, `:1797-1809`. O impacto financeiro histórico permanece [nao verificado].

- **PARTIDO-HE-NOTURNA-SAIDA-BRUTA — SIM, permanece aberta.** O período partido calcula trabalho entre pontas efetivas, enquanto o split usa a saída bruta quando o campo da base é ausente. Medir na mesma apuração, nos eventos reais de `_aplicar_he_noturna`, o split de `he_noturna` com a saída bruta e com a efetiva, mantendo extras, intervalos e prorrogação. Agrupar diferenças por dia de jornada e colaborador. `app/ponto/motor_calculo_v2.py:3198-3209`, `:1127-1147`, `:3445`, `:430-471`. O caso de teste mantém a cauda do Partido recortada. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:141-152`.

Backlog atual em `app/docs/BACKLOG.md:2079`, `:2137`, `:2139`. Nenhum resultado de execução da sonda em sombra verificado.

## 19/12 05:06 · sessao 24b66e5aa9fa · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/colaboradores/views.py:3107

**Entrega construída. Verificação estática concluída.** Execução Django e homologação [nao verificado].

## 1. Mudanças

- x_1 aplicado integralmente por `git apply`. O blob de `drawer.py` corresponde a `82d37b010076c19264c888300b985ebbc9ddf903`. Os testes de x_1 foram preservados integralmente, com o blob original `db4d5c20365eb3d6b5b250c5a959a5eb77ca7c0d` conferido antes dos acréscimos.
- A view exige `ACAO_ABRIR_CALENDARIO`, devolvendo 403 quando ausente. Busca o colaborador no queryset de `get_colaboradores_visiveis`, devolvendo 404 fora do escopo. `app/colaboradores/views.py:3107-3113`.
- Supervisão e DP possuem `ver_cadastro` no catálogo existente. Os novos testes utilizam setores reais, com permissões semeadas pelo signal. `app/colaboradores/mixins.py:355-368`, `app/colaboradores/signals.py:24-33`.
- D4 conserva a condição original para janela invertida, exercitada pelo controle que espera o calendário do mês civil. `app/colaboradores/services/drawer.py:115-118`, `app/colaboradores/tests/test_drawer_caracterizacao.py:97-103`.

`git diff --check`, análise sintática via AST e conferência dos blobs passaram. A identidade da base foi confirmada como `1cce2d11c5e377bf164361cfffc323869b6d8038`.

## 2. Censo D9

| Leitor | Acesso conferido pelo código |
|---|---|
| `test_guarda_views_smoke.py:24,34,60` | Superusuário |
| `test_volta_calendario_chamado.py:25,140` | Superusuário e renderização direta do parcial |
| `test_chip_ausencia_duas_linhas.py:146,168,403` | Superusuário |
| `test_kaua_feriado_pela_tela.py:46,115` | Superusuário |
| `test_kaua_feriado_pela_tela.py:47,125-126,139` | Staff com `ver_cadastro` explícito, perfil legado `dp_rh` |
| `test_selo_volta_ao_contexto.py:557-575` | Renderização direta do parcial |

O perfil legado `dp_rh` possui visibilidade integral. D9 não encontrou impedimento na leitura estática. `app/colaboradores/mixins.py:177-178,248-250`.

## 3. REDs

Respostas previstas pela leitura da base. Resultados efetivos [nao verificado].

Todos os testes pertencem a `app/colaboradores/tests/test_drawer_caracterizacao.py`.

| Caso | Linha | Base esperada | Entrega esperada |
|---|---:|---|---|
| A — Encerrado com batidas | 125 | `cal=None` | Calendário contém D |
| B — Encerrado sem batidas | 137 | `cal=None` | Calendário contém D |
| C — Sem vigência declarada | 142 | `cal=None` | `cal=None` |
| D — Ativo | 73 | Calendário presente | Calendário presente |
| E — Troca com geradora válida | 155 | Aviso verdadeiro | Calendário presente, aviso falso |
| F — Lote | 216 | Nenhuma chamada à autoridade em lote | Uma chamada para toda a janela, consultas constantes |
| Personalizado encerrado | 194 | Aviso falso | Aviso verdadeiro |
| Ativo fora da janela | 203 | Calendário presente | `cal=None` |
| G — Colaborador comum | 252 | HTTP 200 | HTTP 403 |
| H — Supervisão fora da empresa | 269 | HTTP 200 | HTTP 404 |
| I — Supervisão dentro da empresa | 298 | HTTP 200 | HTTP 200 |
| J — DP e superusuário | 292 | HTTP 200 | HTTP 200 |

G e H verificam o status, a ausência do nome e posto do colaborador, a ausência do marcador do drawer e a ausência de renderização do parcial. `app/colaboradores/tests/test_drawer_caracterizacao.py:264-267,303-306`.

## 4. Mutantes

Os sete diffs abaixo passaram em `git apply --check` sobre a entrega. A morte efetiva de cada mutante permanece [nao verificado].

### M1 — Voltar a decidir pelo vínculo ativo

Devem morrer A, B, E, personalizado encerrado, ativo fora da janela e F.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -112,16 +112,7 @@
     if _ini < _floor:
         _ini = _floor
 
-    if _ini > _fim:
-        # D4: conserva a condicao original para a janela invertida, que o
-        # contexto_calendario ja interpreta como mes civil.
-        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
-    else:
-        # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+    tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
```

### M2 — Substituir a autoridade por filtro próprio

Deve morrer E na primeira consulta, pois o candidato encerrado com blocos passa a abrir o calendário mesmo quando o ativo sem blocos vence. `app/colaboradores/tests/test_drawer_caracterizacao.py:168-173`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -118,10 +118,14 @@
         tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        from django.db.models import Q
+        candidatos = EscalaColaborador.objects.filter(
+            colaborador=colab, data_inicio__lte=_fim,
+        ).filter(
+            Q(ativa=True) | Q(data_fim__isnull=False),
+            Q(data_fim__isnull=True) | Q(data_fim__gte=_ini),
+        ).select_related('tipo_escala')
+        tipos = [v.tipo_escala for v in candidatos]
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
```

### M3 — Ignorar o tipo do vínculo do dia

Devem morrer E, personalizado encerrado e F, pela abertura indevida da grade quando todos os tipos são personalizados sem blocos. `app/colaboradores/tests/test_drawer_caracterizacao.py:172,200-201,242-243`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -123,7 +123,7 @@
         )
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
 
-    _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
+    _posicionavel = bool(tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
     cal = None
     if _posicionavel:
```

### M4 — Retirar a ação da view

Deve morrer G. O escopo restante devolve 404, contrariando o 403 obrigatório. `app/colaboradores/tests/test_drawer_caracterizacao.py:264`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3104,8 +3104,6 @@
 @login_required
 def colab_diagnostico_drawer(request, cid):
     """Diagnostico seco para o drawer (casca F2.3/F5)."""
-    if not tem_acao(request.user, ACAO_ABRIR_CALENDARIO):
-        return HttpResponse(status=403)
     from colaboradores.mixins import get_colaboradores_visiveis
     colab = get_object_or_404(get_colaboradores_visiveis(request.user), pk=cid)
     from colaboradores.services.drawer import contexto_drawer
```

### M5 — Retirar o escopo de visibilidade

Deve morrer H, recebendo HTTP 200 da outra empresa. `app/colaboradores/tests/test_drawer_caracterizacao.py:303`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3107,7 +3107,7 @@
     if not tem_acao(request.user, ACAO_ABRIR_CALENDARIO):
         return HttpResponse(status=403)
     from colaboradores.mixins import get_colaboradores_visiveis
-    colab = get_object_or_404(get_colaboradores_visiveis(request.user), pk=cid)
+    colab = get_object_or_404(Colaborador.objects, pk=cid)
     from colaboradores.services.drawer import contexto_drawer
     return render(request, 'colaboradores/partials/_drawer_diagnostico.html',
                   contexto_drawer(colab, request.user))
```

### M6 — Consultar um dia por vez

Deve morrer F, pela multiplicação das consultas e das chamadas. `app/colaboradores/tests/test_drawer_caracterizacao.py:248-250`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -118,9 +118,9 @@
         tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
+        vinculos = {}
+        for i in range((_fim - _ini).days + 1):
+            vinculos.update(vinculos_dos_dias([(colab.pk, _ini + timedelta(days=i))]))
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

### M7 — Apagar a preservação da janela invertida

Deve morrer o controle D4. `app/colaboradores/tests/test_drawer_caracterizacao.py:102`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -115,7 +115,7 @@
     if _ini > _fim:
         # D4: conserva a condicao original para a janela invertida, que o
         # contexto_calendario ja interpreta como mes civil.
-        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
+        tipos = []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
         vinculos = vinculos_dos_dias(
```

## 5. Comandos para a sessão

Executar na raiz da cópia de verificação, com os testes da entrega preservados. A porta de recorte aceita labels pontuados. `bin/suite.sh:26,226-231`.

**RED contra a base**

```bash
patch_red="$(mktemp /tmp/vinculo-red.XXXXXX)"
git diff 1cce2d11c5e377bf164361cfffc323869b6d8038 \
  -- app/colaboradores/views.py \
     app/colaboradores/services/drawer.py > "$patch_red"

git apply -R "$patch_red"
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" \
  --only colaboradores.tests.test_drawer_caracterizacao --parallel 1
git apply "$patch_red"
```

**Entrega e leitores**

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" --parallel 1 --only \
"colaboradores.tests.test_drawer_caracterizacao \
colaboradores.tests.test_guarda_views_smoke \
colaboradores.tests.test_volta_calendario_chamado \
colaboradores.tests.test_chip_ausencia_duas_linhas \
ponto.tests.test_kaua_feriado_pela_tela \
core.tests.test_selo_volta_ao_contexto \
ponto.tests.test_e3_badge_chamado \
ponto.tests.test_o137_esmeril_ausencia_le_o_cadastro \
chamados.tests.test_e3_r3_c16_sem_banco \
escala.tests.test_semselo5_ativo_nao_responde_por_dia"
```

Para cada mutante, aplicar seu diff individualmente, executar `test_drawer_caracterizacao` pelo mesmo recorte, conferir o motivo da falha e reverter com `git apply -R`.

**Inteira**

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" \
  --motivo "pre-opus VINCULO-DE-HOJE-FORA-DO-CENSO"
```

## 6. Pendências de prova

- Motivos efetivos dos REDs, morte dos mutantes, controles HTTP e suíte inteira [nao verificado]. [nao verificado]
- Igualdade efetiva das consultas em F [nao verificado].
- Permanecem as ressalvas de x_2 sobre o piso visual em trocas normais e o relógio dos testes. `app/ponto/services/espelho.py:44-51`, `app/colaboradores/tests/test_drawer_caracterizacao.py:40,225-250`.
- O anexo x_3 informa oito acessos, todos de `admin_ti`, zero fora do escopo. Conferência independente em produção [nao verificado].

**LEI-AKITA:** origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=casos a, b, e de D5 e g, h de D8, quem-mais-le=colaboradores/views.py e o parcial do drawer, juizes novos=0, padrao=juiz unico.

A entrega contém alterações nos três arquivos autorizados. Nenhum commit foi criado e nenhum Django foi executado. [nao verificado]

## 19/12 04:57 · sessao b9338f63e5bb · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir o escopo de acesso e repetir os REDs HTTP | onde: app/colaboradores/views.py:3107

## 1. Autoridade — conforme

- A entrega consulta `vinculos_dos_dias` uma única vez, incluindo ambas as extremidades da janela. A decisão de abertura do calendário usa exclusivamente os tipos dos vínculos devolvidos pela autoridade. `app/colaboradores/services/drawer.py:119-128`.
- A vigência é inclusiva. Sem geradora, vence o vínculo ativo mais recente que cobre o dia. Com geradora válida, prevalece o vínculo que gerou a célula. `app/escala/alimentacao.py:213-225,281-298`.
- A janela invertida conserva a condição da MAIN, conforme D4. Na implementação atual, o piso é limitado a hoje e a competência corrente contém hoje. `app/colaboradores/services/drawer.py:106-118`, `app/ponto/services/espelho.py:44-51`, `app/ponto/janelas.py:36-45`.

**Ressalva sobre a troca normal:** o produtor encerra o vínculo anterior em D−1 e o novo começa em D. O piso visual pode excluir D−1. Portanto, uma troca normal para personalizado sem blocos pode continuar sem calendário. A MAIN já apresenta esse comportamento e D4 determina a conservação do piso. O teste E exercita especificamente a sobreposição inclusiva. `app/colaboradores/services/vinculo.py:241-247`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`.

## 2. Leitores

| Leitor | Resultado da conferência |
|---|---|
| View do diagnóstico | Consome diretamente `contexto_drawer`. `app/colaboradores/views.py:3105-3110` |
| Casca da gaveta | Aceita `cal=None` e apresenta o rótulo independentemente da grade. `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-39` |
| Calendário do perfil | Consome `contexto_calendario` diretamente. `app/colaboradores/views.py:2081-2116` |
| Ficha | Possui leitura própria do vínculo vigente. `app/colaboradores/services/ficha.py:121-129` |
| Componente compartilhado | As cascas usam a mesma grade, nos layouts fita e mês. `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/colaboradores/calendario_partial.html:72` |

A combinação de rótulo atual vazio com calendário histórico é compatível com D1 e D2. O envelope de retorno aceita filtros vazios quando `cal=None`. `app/core/templatetags/nav_extras.py:60-72`.

### BLOQUEIA 1 — Ampliação da exposição de dados entre empresas

A rota do diagnóstico exige autenticação e busca o colaborador por PK, sem aplicar o escopo de colaboradores visíveis. Esse escopo já existe e restringe a supervisão às suas empresas e o colaborador comum à própria pessoa. `app/colaboradores/views.py:3104-3110`, `app/colaboradores/mixins.py:238-267`.

**Contraexemplo:** usuário comum da empresa A consulta o diagnóstico de um colaborador da empresa B cujo vínculo terminou há 14 dias, dentro da janela. Na MAIN, esse encerramento impedia a abertura da grade. Na entrega, a grade pode revelar marcações históricas anteriores aos sete dias já exibidos. `app/colaboradores/services/drawer.py:24-30,40-42,121-136`, `app/templates/colaboradores/partials/_calendario_grade.html:141`.

**Produtor existente:** a porta de desvinculação grava o encerramento, assim como o fluxo de desligamento. `app/escala/views.py:490-505`, `app/colaboradores/services/desligamento.py:232`.

A falha de autorização já existia na MAIN. O dado histórico adicional exposto é consequência da entrega. Ocorrência efetiva de acesso indevido em produção [nao verificado].

### FILA 1 — Controle de retratação sem motivos

A grade oferece retratação de marcações, mas o contexto da gaveta não fornece `motivos_retratacao`. O servidor exige um motivo válido. Um gestor pode abrir o formulário de uma batida histórica e encontrar o seletor vazio. A MAIN já apresentava essa deficiência nos calendários que abria. `app/templates/colaboradores/partials/_calendario_grade.html:141`, `app/colaboradores/services/drawer.py:153-174`, `app/ponto/services/retratar_humano.py:175-183`.

## 3. Ativo fora da janela — conforme

Com início em `_fim + 1 dia`, o vínculo ativo continua fornecendo o rótulo atual, mas nenhum dia da janela lhe pertence. `cal=None` e aviso falso cumprem D1–D3. A alteração em relação à MAIN é intencional e está coberta pelo RED. `app/colaboradores/services/drawer.py:28-38,119-128`, `app/colaboradores/tests/test_drawer_caracterizacao.py:203-214`.

## 4. Custo

| Caminho | Variação estrutural |
|---|---|
| Calendário presente antes e depois | +2 a +3 consultas |
| Calendário ausente antes e depois | +3 a +4 consultas, mais uma se a empresa precisar ser carregada |
| Calendário passa a aparecer | Custo anterior, acrescido da execução do calendário |
| Calendário deixa de aparecer | +2 a +3 consultas, descontado o custo do calendário dispensado |

A autoridade executa uma consulta às células, uma aos vínculos candidatos e, quando necessário, outra às geradoras faltantes. O piso custa uma consulta. `app/escala/alimentacao.py:76-79,149-162,364-370`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/services/drawer.py:107-124`.

### FILA 2 — Consultas por dia preexistentes na grade

A nova decisão de abertura possui custo constante em consultas. O calendário compartilhado consulta a trilha de inversões por dia com batida. Assim, abrir uma grade histórica de dez dias com marcações pode acrescentar dez consultas dessa espécie. A MAIN já tinha esse custo quando montava a grade. `app/colaboradores/services/calendario.py:722-731`, `app/ponto/services/flip_batida.py:77-89`.

O teste F isola corretamente o custo da nova decisão, mantendo o calendário dispensado. O total efetivo de consultas HTTP com calendário aberto permanece [nao verificado]. [nao verificado]

## 5. Testes [nao verificado]

- A, B, C e D exercitam as expectativas do brief pela porta HTTP, incluindo a ausência de batidas e a falta de vigência declarada. `app/colaboradores/tests/test_drawer_caracterizacao.py:68-103,125-153`.
- E distingue candidato, vínculo escolhido e geradora fora da vigência. `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`.
- F verifica chamada única, conjunto completo de dias e igualdade das contagens. A captura de `perguntas` por argumento default mantém o registro da iteração correspondente. `app/colaboradores/tests/test_drawer_caracterizacao.py:233-250`.
- As asserções antigas de caracterização foram conservadas no diff fornecido. `app/colaboradores/tests/test_drawer_caracterizacao.py:73-115`.

### FILA 3 — Relógio solto nos testes [nao verificado]

O serviço preserva um único instante para a janela e entrega esse mesmo instante ao calendário. `app/colaboradores/services/drawer.py:24-25,135-136`.

Os testes capturam `cls.hoje` durante a preparação, enquanto a requisição consulta o relógio real. Contraexemplo: preparação no dia 20 e execução após a meia-noite do dia 21, quando muda a competência. As datas esperadas pelo teste F podem divergir da janela real. A MAIN já utilizava datas relativas ao relógio real. `app/colaboradores/tests/test_drawer_caracterizacao.py:40,56,225-250`, `app/ponto/janelas.py:36-45`.

O placar fornecido registra 59 testes de controle aprovados, seis falhas no RED e a morte dos quatro mutantes. Execução independente, motivos exatos das falhas, comparação integral entre a1 e a2 e suíte inteira [nao verificado]. [nao verificado]

## 6. Classes de reprovação

| Classe | Parecer |
|---|---|
| Segundo juiz | Ausente na nova decisão. `app/colaboradores/services/drawer.py:121-127` |
| Segundo escritor | Ausente no trecho alterado. `app/colaboradores/services/drawer.py:106-136` |
| Derivação paralela de dinheiro | Nenhuma introduzida. As rubricas seguem a linha lavrada. `app/colaboradores/services/calendario.py:769-773` |
| `except` que engole | Nenhum introduzido na nova decisão. `app/colaboradores/services/drawer.py:106-136` |
| Vínculo de outro colaborador | A autoridade agrupa os vínculos pelo colaborador proprietário e consulta somente o balde correspondente. `app/escala/alimentacao.py:152-162,366-370` |
| Dado de outra empresa | **Bloqueio 1**, pela ampliação da exposição na porta HTTP. `app/colaboradores/views.py:3107` |

**Parecer:** a alteração da autoridade satisfaz D1–D4. O bloqueio está na exposição do calendário histórico pela rota sem controle de escopo. `app/colaboradores/services/drawer.py:106-136`, `app/colaboradores/views.py:3107`.

A identidade Git da cópia e a confirmação independente do hash da MAIN permanecem [nao verificado]. A comparação utilizou o código disponível e o diff fornecido.

## 19/12 04:53 · sessao 2ba81e9407d5 · LASTRO-FAIXA-SEM-DEFAULT · construtor · origem=Code

RESUMO: achado 0 | proximo: Code certificar os RED, os mutantes e a volta inteira | onde: app/ponto/services/cartorio.py:2498

## 1. Entrega

Corrigi os dublês, as fixtures incompatíveis com o contrato A2 e a borda unitária do cartório. O mapa explícito e a recusa `TipoSemFaixa` continuam sendo a autoridade da precedência. `app/ponto/precedencia.py:50–109`

Foram executados **57 testes em memória, todos passando**, com o `Q` de teste do próprio repositório. A certificação pelo Code, os três casos dependentes de banco e a volta inteira permanecem [nao verificado]. [nao verificado]

A comparação por AST confirmou as asserções existentes idênticas nos oito arquivos de teste alterados. Os nove arquivos modificados passaram pela compilação sintática. [nao verificado]

## 2. Pré-conferência do cartório — D2

A pré-conferência precisa detectar qualquer ausência não rejeitada com tipo sem faixa, inclusive quando outra ausência vence a disputa. A grade recebe somente a cobertura aprovada vencedora. `ausencia_cobre` também devolve uma única linha. Esses insumos são insuficientes para responder à pergunta da A2. `app/escala/utils.py:1274–1310`, `app/ponto/turnos.py:2599–2608,2625–2644,2867–2920`

**Conta de consultas:** uma consulta adicional de `Ausencia` por passada do corpo do cartório em relação à main, já introduzida pela h4. Até três passadas possíveis por ato. O catálogo pode exigir uma leitura adicional quando seu cache estiver frio. A contagem SQL efetiva permanece [nao verificado]. A entrega preserva a consulta da h4. `app/ponto/services/cartorio.py:1113,1148,1205,1286–1293`, `app/ponto/precedencia.py:291–331`, `app/ponto/catalogo/ausencias.py:257–281`

## 3. Censo individual das falhas — D1

### Cartório C13

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_ata_nominal_sem_carimbo_e_lavrada_com_dono_travado` | Importação antecipada de `registrar_engolido` | (a) Restaurar a borda `engolir` | `app/ponto/tests/test_cartorio_c13_sem_banco.py:88` |
| `test_RED_lavra_ordinaria_acontece_no_ato_com_dono_travado` | Mesma importação | (a) Mesma cura | `app/ponto/tests/test_cartorio_c13_sem_banco.py:69` |

A cura utiliza `engolir` para falhas ordinárias e propaga a recusa A2 após a saída do savepoint, permitindo o rollback do ato. `app/ponto/services/cartorio.py:2498–2513`

### O66

O dublê passa a fornecer as ausências descritas pelos próprios casos, inclusive declaração aprovada e férias integrais. `app/chamados/tests/test_o66_classe_c_memoria.py:162–174,271–275,315–319`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_cura_pos_demissao_aberta` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:200` |
| `test_RED_d5_em_entregue_encontra_status_completavel_nos_dois_ramos` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:415` |
| `test_RED_demissao_sem_situacao_desligada_pergunta_ao_t42` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:258` |
| `test_RED_ferias_integrais_dentro_do_vinculo_conservam_ausencia` | Dublê sem a ausência de férias | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:315` |
| `test_RED_k9_congela_cura_dp_e_bordas` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:390` |
| `test_RED_k9_nao_congela_reativacao_que_voltou_ao_vinculo` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:339` |
| `test_RED_pos_demissao_aberta_com_batida_no_dia_e_dp` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:296` |
| `test_RED_pos_demissao_com_batida_apuravel_em_outro_dia_pergunta_ao_t42` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:279` |
| `test_RED_pos_demissao_sem_desligamento_efetivado_continua_exigivel` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:306` |
| `test_RED_sem_adesao_com_veredito_canonico_recebe_primeiro_carimbo` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:360` |
| `test_RED_t42_conta_lampada_dispensada_nos_limites_do_vinculo` | Dublê sem a declaração | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:271` |
| `test_demissao_com_batida_preserva_o_fio` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:247` |
| `test_demissao_sem_batida_apuravel` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:209` |
| `test_dia_antes_da_admissao` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:228` |
| `test_reativacao_relavra_na_competencia_aberta` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:352` |

Os erros de serialização dos subtestes aparecem subsequentemente ao `ImportError` nas pilhas de x_1. A correção da alimentação passou pelos subtestes na execução em memória. [nao verificado]

### C7

O modelo de ausência recebe a consulta vazia correspondente aos casos de sobra, com suporte ao conjunto de tipos em aberto. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:115–116`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_primeiro_supra_le_a_ata_em_curso_com_a_razao_da_sobra` | Dublê sem `TIPOS_EM_ABERTO` | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:169` |
| `test_fato_novo_rejulga_antes_do_horizonte_pela_v4` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:176` |
| `test_foto_antes_do_horizonte_com_impressao_vencida_sem_fato_novo` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:150` |
| `test_horizonte_invalida_a_impressao_v4_e_lavra_a_razao` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160` |

### E4B

A alimentação compartilhada passou a fornecer `Ausencia`. No caso de cobertura pendente, escolhi `atestado`, faixa declarada, conservando a pendência descrita pelo teste. `app/ponto/tests/test_e4b_c5_sem_banco.py:1200–1203,1238–1239,1553–1555`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_c21_cartorio_respeita_as_guardas_do_classificador` | Falta de modelo e alimentação da cobertura pendente | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1553` |
| `test_RED_c21_folga_editada_com_admin_trabalhou` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1562` |
| `test_RED_c21_folga_sem_admin_lavra_pelo_escritor_unico` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1535` |
| `test_RED_c32_carimbo_nao_decide_despacho_da_folga` | Falha da pré-conferência durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1515` |
| `test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` | Mesma falha | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1528` |
| `test_RED_cartorio_conserva_conversa_com_e_sem_fio` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1644` |
| `test_RED_cartorio_lavra_e_baixa_cobranca_com_dia_so_na_fk` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1571` |
| `test_RED_cartorio_ordinario_le_lavra_gravada_antes_do_fecho` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1592` |
| `test_RED_cartorio_preserva_nota_do_marco_aceso_no_dia_da_fk` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1580` |
| `test_RED_cartorio_reclassifica_antes_de_tentar_fechar_lavra_existente` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1653` |
| `test_RED_com_recalculo_reescrita_lavra_antes_do_evento` | Falha da pré-conferência durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1508` |
| `test_RED_csf_baixa_a_ancora_sem_resposta_antes_do_fecho` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1601` |
| `test_RED_folga_conta_apenas_cobrancas_legadas_da_fila` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1542` |
| `test_RED_folga_legada_lavra_antes_do_c6_e_fecha_antes_de_reler` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1666` |
| `test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` | ImportError capturado durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1490` |

### A tela sem par

Os seis testes compartilham a alimentação corrigida em E4B. `app/ponto/tests/test_e4b_c5_sem_banco.py:1238–1239`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_c10_B5_o_cartorio_lavra_o_furo_classificado_fora_da_cobertura` | Falta de `Ausencia` em E4B | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` |
| `test_RED_reserva_csf_le_a_lavra_deste_julgamento` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:29` |
| `test_RED_B3_entrega_com_impressao_igual_preserva_a_ata_gravada` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:105` |
| `test_RED_c10_B3_instancia_do_lote_anterior_a_lavra_e_entrega` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:82` |
| `test_RED_c11_B3_unitaria_e_vinculo_releem_a_ata_sob_a_trava` | Mesma falta nas três portas | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:67` |
| `test_RED_c9_B3_entrega_entre_leitura_e_lavra_preserva_a_fotografia` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:94` |

### OS6 — exame específico de D4

Reproduzi os oito RED da h4 em memória. Em todos, o receiver registrou o `ImportError` de `Ausencia`. A saída ficava registrada, porém o julgamento conservava o furo anterior. A seleção de perguntas absolvíveis exclui células que acusam. `app/ponto/signals.py:97–114`, `app/ponto/tests/test_os6_turno_aberto_saida.py:164–171`, `app/chamados/reconciliador.py:798–825`

A alimentação foi completada com a coleção vazia de ausências que o caso já descrevia. Os oito testes passaram posteriormente em memória. `app/ponto/tests/test_os6_turno_aberto_saida.py:504–506,528`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | Total 5 contra 4, uma falha adicional do receiver | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:103,668` |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | Total 12 contra 11, mesma operação adicional | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:106,668` |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | Outbox com zero falhas porque a pergunta ficou fora do caminho de C7 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:109,632` |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | Mesmo impedimento anterior à falha preparada em C6 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:112,632` |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | Carimbo preparado para falhar ficava fora da execução | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:115,632` |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | A cópia da célula de setembro herdava o veredito acusador | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:118,581–591` |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | A mesma exclusão impedia chegar à retenção K6 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:121,591` |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | A fábrica falhava posteriormente, mas a materialização anterior continuava `None` | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:124,622` |

**Relógio 13:59 contra 14:00.** Reproduzi também os dois subcasos da frota na h4. A regeneração registrava 14:00, o rejulgamento encontrava o mesmo `ImportError` e a captura em `salvar_tipo` deixava persistir a lavra de 13:59. Com a alimentação corrigida, ambos passaram. `app/ponto/tests/test_e4b_c5_sem_banco.py:37,989,1366`, `app/escala/services/cadastro_tipo.py:328`

### Calendário, R6, inventário e RC1

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_pedido_da_competencia_corrente_le_c6_e_d4_em_um_lote_sem_calendario` | Dublê D4 sem `fonte`, exigida pelo leitor | (b) Completar com `lavrado` | `app/chamados/tests/test_e3_r3_c5_sem_banco.py:282,298–299` |
| `test_MORDE_tipo_novo_que_desconta_e_falta_na_tela` | `desconto_teste` sem faixa | (c) `abono` com efeito `desconta` | `app/colaboradores/tests/test_calendario_ausencia_pela_autoridade.py:52–60` |
| `test_AUS_10_licenca_casamento_tres_dias` | `licenca_casamento_inventario` sem faixa | (c) `abono`, efeito `abona`, documento e três dias preservados | `app/ponto/tests/test_inventario_ausencia.py:229–254` |
| `test_recebimento_anexo_e_lancamentos_administrativos` | `comprovante_rc1` e `sem_exigencia_rc1` sem faixa | (c) `abono` e `treinamento`, ambos com efeito `desconta` e respectivas exigências documentais | `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37–84` |

A escolha de `abono` no calendário conserva a capacidade de detectar uma implementação que decide falta pelo código cru. O código continua diferente de `falta`, com efeito cadastrado `desconta`. `app/ponto/status_dia.py:323–325`

Em RC1, `desconta` era o efeito padrão das fixtures inventadas. Os códigos substitutos têm faixa declarada e cadastro semeado. `app/ponto/models.py:586`, `app/ponto/precedencia.py:50–75`, `app/ponto/migrations/0052_seed_tipoausencia.py:24–25`

Os três casos dependentes de banco permanecem [nao verificado].

## 4. Mutantes para certificação

### M1 — Reintroduzir a dependência antecipada de `registrar_engolido`

Reproduz o defeito da h4. Na execução diagnóstica em memória, os dois testes C13 abaixo morreram por `ImportError`. [nao verificado]

- `test_RED_lavra_ordinaria_acontece_no_ato_com_dono_travado`
- `test_RED_ata_nominal_sem_carimbo_e_lavrada_com_dono_travado`

`app/ponto/tests/test_cartorio_c13_sem_banco.py:37,69,88`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -2495,22 +2495,19 @@
             relida = selecao.celula
             if (apply_ and not out.get('lavras_o66_bloqueadas_competencia_fechada')
                     and relida is not None and getattr(relida, 'data', None) is not None):
-                from core.observ import engolir
+                from core.observ import registrar_engolido
                 from ponto.precedencia import TipoSemFaixa
 
                 # Só abre savepoint se o julgamento iniciou a transação da lavra.
                 savepoint = _tx_fecho.atomic() if selecao.em_transacao else nullcontext()
-                # A recusa sai do savepoint com rollback e chega à transação
-                # do ato após a borda best-effort dos demais erros.
-                recusa = None
-                with engolir('ponto.cartorio', 'aplicar_precedencia_na_celula', colab=colaborador.pk, data=data):
-                    try:
-                        with savepoint:
-                            aplicar_precedencia_na_celula(relida)
-                    except TipoSemFaixa as exc:
-                        recusa = exc
-                if recusa is not None:
-                    raise recusa
+                try:
+                    with savepoint:
+                        aplicar_precedencia_na_celula(relida)
+                except TipoSemFaixa:
+                    raise
+                except Exception as exc:
+                    registrar_engolido('ponto.cartorio', 'aplicar_precedencia_na_celula', exc,
+                                       colab=colaborador.pk, data=data)
     except LavraRequerTravaDaEntrega:
         # O savepoint saiu com rollback. Só a unidade inteira volta após o commit. [nao verificado]
         _linhas.clear()
```

### M2 — Suprimir a propagação da recusa

Teste que deve morrer: `test_legado_recusa_no_carimbo_unitario_desfaz_o_ato`. A recusa deixaria de chegar à transação do ato. `app/ponto/tests/test_faixa_sem_default.py:325–342`

Execução desse selo com o mutante [nao verificado].

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -2510,7 +2510,7 @@
                     except TipoSemFaixa as exc:
                         recusa = exc
                 if recusa is not None:
-                    raise recusa
+                    pass
     except LavraRequerTravaDaEntrega:
         # O savepoint saiu com rollback. Só a unidade inteira volta após o commit. [nao verificado]
         _linhas.clear()
```

## 5. Fecho

- A reprodução diagnóstica confirmou a causa dos oito RED de OS6 e dos dois subcasos do relógio da frota.
- Os 57 testes em memória passaram após a correção. Durante a construção, identifiquei e corrigi uma colisão entre o nome do módulo de precedência e o mock local de E4B. `app/ponto/tests/test_e4b_c5_sem_banco.py:28,1239`
- A entrega contém uma alteração de produção e oito arquivos de teste. As asserções preexistentes foram preservadas, conforme comparação por AST. [nao verificado]
- Não identifiquei conflito entre as asserções de x_1 e o contrato de x_3 após a adequação das fixtures. A confirmação dos três casos com banco permanece [nao verificado].
- Volta inteira, teto efetivo de consultas e homologação dos mutantes pelo Code e pelo opus verificador [nao verificado].

## 19/12 04:49 · sessao 505750383689 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 5 arquivaveis | proximo: arquivar 5 e manter os restos de ORFAS e E4B | onde: app/docs/CORTES.md:745, app/docs/GRADE-MESTRA.md:765.

Leitura da cópia indicada. Execução dos testes, logs externos, produção e confirmação independente do hash [nao verificado]. As provas abaixo são do código e das asserções existentes nos testes. [nao verificado]

## 1. QUEIMA-ATE-1800

Anexo BACKLOG.md:2168; cópia `app/docs/BACKLOG.md:2160`.

| Item pedido | Estado | Prova |
|---|---|---|
| FERIADO-SEM-LIMITE | **FEITO** | Motor corrige a dobra e o vigia consulta o cálculo corrigido. `app/ponto/motor_calculo_v2.py:774`, `app/folha/porta_export.py:341`. Testes `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:172`, `:367`. |
| E4d matriz e respostas de lei | **SUPERADO** | Aval E4D-MATRIZ-RESPOSTAS-2511 encaminhou à E4D-CONTRATO-ROTA-B. `app/docs/PROMPTS.md:2950`, `app/docs/BACKLOG.md:841`. Implementação e teste da reabertura em `app/chamados/views.py:1459`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:121`. |
| DXG apply33 e col516 | **SUPERADO** | O despacho v11g passou à DXG-R1-RODA-2511, v11k. `app/docs/PROMPTS.md:2961`, `app/docs/BACKLOG.md:2153`. Cura efetiva, rollback e apply [nao verificado]. |

**Destino: ARQUIVA SUPERADA.** A ordem de abertura paralela foi absorvida pelas linhas das três obras. A pendência DXG permanece na sua linha própria. `app/docs/PROMPTS.md:2946`, `app/docs/BACKLOG.md:2142`, `:841`, `:2153`.

## 2. GUARDA-LE-O-JUIZ

Anexo BACKLOG.md:2175; cópia `app/docs/BACKLOG.md:2167`.

- **SUPERADO — substituir cadastro manual pelo juiz das exportadas.** LEI-EXPORTADA-B-2511 e DINHEIRO-2-x-L113-2511 mantiveram a guarda nas competências cadastradas. Código `app/ponto/services/fechamento.py:39`, `:1867`, `:1932`. Aval `app/docs/PROMPTS.md:2957`, `:2958`. Lei `app/docs/LEIS.md:161`.
- **SUPERADO — incluir 06/07/08.** O aval determina expressamente que essas competências não pousam na guarda. Outubro também saiu pelo GUARDA-10-B. O teste demonstra recálculo de outubro exportada sem chave de guarda. `app/docs/PROMPTS.md:2957`, `:2967`, `app/ponto/tests/test_guarda_10_b.py:152`.

**Destino: ARQUIVA SUPERADA.** `app/docs/PROMPTS.md:2957`.

## 3. ORFAS-VOLTOU

Anexo BACKLOG.md:2255; cópia `app/docs/BACKLOG.md:2247`. O prefixo FATIA 2 NO AR e a fila ORFAS-FILA-DO-VERIFICADOR constam do anexo. Deploy informado [nao verificado].

| Item pedido | Estado | Prova |
|---|---|---|
| Reatar pela porta existente | **FEITO** | `app/chamados/reconciliador.py:1890`, `app/chamados/services/disputa_emissao.py:490`. Teste `app/chamados/tests/test_reconciliar_pergunta_orfa.py:53`, `:114`. |
| Trilha de nascimento e tentativa de reate | **FEITO** | `app/chamados/models.py:3690`, `app/chamados/services/disputa_emissao.py:492`. Teste `app/chamados/tests/test_emissao_reata_orfa.py:57`, `:123`, `:294`. Registro `app/docs/RELATO.md:10386`. |
| Vigia da frota | **FEITO** | `app/chamados/reconciliador.py:1842`, `app/chamados/management/commands/reconciliar_chamados.py:113`. Teste `app/chamados/tests/test_selo_universo_reconciliador.py:70`. |
| Publicação do contador | **ABERTO** | Fila VIGIA-ORFAS-NO-ESTADO, `app/docs/BACKLOG.md:2192`. |
| Estancar a causa na emissão | **ABERTO** | Continua possível nascer com destino nulo. O teste admite permanência da órfã após tentativa. `app/chamados/models.py:3679`, `app/chamados/tests/test_emissao_reata_orfa.py:137`. |
| Destino terminal e coerência pai/disputa | **ABERTO** | Existe tratamento da premissa morta, mas o teste preserva pergunta viva sem destino. `app/chamados/reconciliador.py:1968`, `app/chamados/tests/test_raiz_disputa_acervo.py:174`. Acervo pai/disputa em `app/docs/BACKLOG.md:2348`. |
| Retenção do colaborador | **FEITO** | Regra de retenção implementada e testada. `app/folha/export.py:1096`, `app/folha/tests/test_classificar_export.py:55`. Aval `app/docs/PROMPTS.md:3197`. |
| Layout TXT e casos sem porta | **SUPERADO** | CODIGO-DOMINIO-VALIDO, OS6 e RAIZ-DA-DISPUTA-17-SEM-PORTA. `app/docs/BACKLOG.md:2179`, `:2181`, `:2187`. |

**Aceite ainda pendente:**

- Queda dos 4.758 registros do anexo [nao verificado]. Função `app/chamados/reconciliador.py:1842`, `perguntas_orfas_reatavies`.
- Validação das perguntas 72012 a 72015 na tela [nao verificado]. Função `app/chamados/services/fio.py:380`, `pode_validar_pergunta_no_fio`. Caminho testado em `app/chamados/tests/test_raiz_disputa_acervo.py:133`.
- DIFF de dinheiro [nao verificado]. Funções `app/folha/services/vigia_txt.py:120`, `diff_de_linhas`, e `app/folha/export.py:802`, `montar_linhas_export`.

**Destino: ABERTA COM RESTO.**

Estancar nascimento sem destino, destinar estoque, alinhar pai/disputa, publicar vigia e provar queda, validação dos quatro casos e DIFF.

`app/docs/CORTES.md:745`, `app/docs/BACKLOG.md:2192`.

## 4. E4C-F5-FILA-OPUS

Anexo BACKLOG.md:2474; cópia `app/docs/BACKLOG.md:2465`.

| Item pedido | Estado | Código e teste | [nao verificado]
|---|---|---|
| Unificar três fontes de respondida | **FEITO** | `app/chamados/models.py:5150`, `:4450`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/fio.py:240`. Testes `app/chamados/tests/test_e4c_f5_voltaA_sitios.py:45`, `test_e4c_f5_opus_models.py:88`. |
| Iterator no vigia | **FEITO** | `app/chamados/services/vigia_texto_resposta.py:11`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:89`. |
| Contador sem leitor | **FEITO** | Retirado de `app/chamados/management/commands/vigiar_fio_morto.py:294`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:55`. |
| Selo dependente do nome `p` | **FEITO** | Selo deriva parâmetro e alvo. Mutantes de renomeação em `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:155`, `:222`, `:232`. |
| Casefold | **FEITO** | Comparação literal em `app/chamados/services/vigia_texto_resposta.py:21`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:52`. |

Registros complementares em `app/docs/RELATO.md:11852`, `:11982`, `:13205`, `app/docs/RELATO-ARQUIVO.md:44490`.

**Destino: ARQUIVA FEITA.**

## 5. FIO-E0-V4-E4B

Anexo BACKLOG.md:2603; cópia `app/docs/BACKLOG.md:2594`.

- **FEITO — backfill pela porta canônica e append-only.** Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:79`, `:202`, `:241`. Testes `app/chamados/tests/test_e4_backfill.py:117`, `:167`, `app/chamados/tests/test_e4_passivo.py:57`.
- **FEITO — DRY padrão, competência, DIFF e lista de exportadas.** Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:358`, `:435`, `:594`, `:646`. Teste `app/chamados/tests/test_e4b_classe_e_memoria.py:733`. Ordem executada em produção [nao verificado].
- **SUPERADO — divergência tarefa/vigia de 116+112.** E3-TROCA-PELO-DIFF. Vigia consulta a tarefa em `app/chamados/services/vigia_fio.py:644`. Teste `app/chamados/tests/test_e3_leitores_c17_chamadores.py:174`. Aval `app/docs/PROMPTS.md:2078`.
- **SUPERADO — lei dos 42+3 sem porta.** E4B-CLASSE-E-ALCANCE. `app/docs/PROMPTS.md:2075`, `app/chamados/services/disputa_emissao.py:2102`, `app/chamados/tests/test_e4_passivo.py:74`.
- **ABERTO — itens 18–19.** Permanecem expressamente no fim do programa. `app/docs/PROMPTS.md:2141`, `:2320`, `:2326`, `app/docs/GRADE-MESTRA.md:765`. Apply dos 24 condicionado à COMP-PAGA, `app/docs/BACKLOG.md:2411`. Execução, push e números atuais [nao verificado].

**Destino: ABERTA COM RESTO.**

Itens 18–19: DIFF das exportadas, autorização ! e apply/recálculo.

`app/docs/GRADE-MESTRA.md:765`, `app/docs/PROMPTS.md:2320`.

## 6. GRADE-MESTRA

Anexo BACKLOG.md:2659; cópia `app/docs/BACKLOG.md:2650`.

- **FEITO — grade por obra, nove casas, contagem, complementos e obsoletas.** `app/docs/GRADE-MESTRA.md:1`, `:574`, `:1608`. Gerador `bin/placar_grade.py:32`, `:415`, `:443`. Teste `bin/tests/test_grade_fonte_em_dados.py:146`.
- **SUPERADO — Markdown como fonte e ausência de montador.** Aval GRADE-FONTE-EM-DADOS tornou o JSON a fonte e o Markdown uma projeção. `app/docs/PROMPTS.md:3495`, `:3551`, `app/docs/GRADE-MESTRA.json:3`, `bin/placar_grade.py:520`.
- **FEITO — escritor único do PLACAR e cabeçalho, selo e publicação.** `bin/placar_grade.py:520`, `:722`, `bin/relato.sh:114`, `:224`. Testes `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_fonte_em_dados.py:289`.
- **FEITO — estrutura da segunda passada e manutenção prevista pela L-106.** `app/docs/GRADE-MESTRA.md:7`, `app/docs/LEIS.md:134`. Amostras históricas, publicação externa e cumprimento em cada commit [nao verificado].

**Destino: ARQUIVA FEITA.** A entrega material existe na forma aprovada pela GRADE-FONTE-EM-DADOS. `bin/placar_grade.py:520`, `bin/tests/test_grade_fonte_em_dados.py:146`.

## 7. E3-10-CURA-NO-ESCRITOR

Anexo BACKLOG.md:2661; cópia `app/docs/BACKLOG.md:2652`.

- **SUPERADO — censo do escritor pela trilha.** O registro da apuração encaminhou a cura às duas portas candidatas, `_nascer` e `responder_automaticamente`. `app/docs/RELATO-ARQUIVO.md:46486`. Atribuição individual das 143 perguntas [nao verificado].
- **FEITO — cura nas portas.** Ambas recusam o par ilegal através de `recusa_par_ilegal`. `app/chamados/models.py:3492`, `app/chamados/services/disputa_emissao.py:1910`, `app/chamados/services/fio.py:2075`. REDs em `app/chamados/tests/test_e3_10_cura_no_escritor.py:55`, `:96`, `:162`. Selo de escritores com mutantes em `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:261`. Resultado histórico dos mutantes M1–M3 [nao verificado].
- **FEITO — respostas_sem_veredito consulta o predicado vigente.** Delega a `pergunta_respondida` da L-130. `app/chamados/models.py:2103`, `app/chamados/juizes.py:1745`. Teste `app/chamados/tests/test_e3_10_cura_no_escritor.py:127`.
- **SUPERADO — 142 passivas na lista do admin sem zerar carimbo.** L-130 e F5-L1-VALE-L130-1811 determinam pendência no app para instante sem texto em disputa aberta. `app/docs/LEIS.md:153`, `app/docs/CORTES.md:649`. Código `app/chamados/services/pergunta_no_app.py:106`. Teste `app/chamados/tests/test_o261e_f5_alcance.py:184`.
- **SUPERADO — tratamento do estoque pelo critério anterior.** L-130 define devolução com trilha das abertas e autorização própria para entregues. Porta `app/chamados/services/validacao.py:442`, comando `app/chamados/management/commands/estoque_l130_instante_sem_texto.py:31`, teste `app/chamados/tests/test_f1nova_b2_leitores.py:258`. Apply efetivo e situação atual de #22394 [nao verificado].

**Destino: ARQUIVA SUPERADA.** Cura na origem implementada. O estoque segue o corte posterior L-130. `app/docs/LEIS.md:153`, `app/docs/CORTES.md:649`.

## 19/12 04:48 · sessao 91c211756336 · - · - · origem=Ronald (tmux)

### E4C-F5-FILA-OPUS — ARQUIVA FEITA

Todos os cinco itens têm implementação e testes na cópia. [nao verificado]

- **FEITO:** três fontes unificadas por `DecisaoPergunta.composta`. `app/chamados/models.py:4450,5150`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/fio.py:240`. Testes `app/chamados/tests/test_e4c_f5_voltaA_sitios.py:45,55,67` e `test_e4c_f5_opus_models.py:88`.
- **FEITO:** iteração em lotes com prefetch. `app/chamados/services/vigia_texto_resposta.py:11`, teste `app/chamados/tests/test_e4c_f5_contador_texto.py:89`.
- **FEITO:** campo sem leitor removido. `app/chamados/management/commands/vigiar_fio_morto.py:294`, teste de ausência `app/chamados/tests/test_e4c_f5_contador_texto.py:71`.
- **FEITO:** selo identifica variáveis renomeadas. `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:155,222,232`.
- **FEITO:** comparação literal de caixa e espaços. `app/chamados/services/vigia_texto_resposta.py:23`, testes `app/chamados/tests/test_e4c_f5_contador_texto.py:41,52`.

Avais e decisões registrados em `app/docs/RELATO-ARQUIVO.md:44476,44490` e `app/docs/RELATO.md:11852,13205,13214`. Execução das suítes [nao verificado].

### ORFAS-VOLTOU — ABERTA COM RESTO

- **FEITO:** trilhas do nascimento e reate. `app/chamados/models.py:3690`, `app/chamados/services/disputa_emissao.py:492`, testes `app/chamados/tests/test_emissao_reata_orfa.py:57,137,151,230,257,294,303`.
- **FEITO:** porta canônica de reate e contador. `app/chamados/reconciliador.py:1842,1890`, `app/chamados/management/commands/reconciliar_chamados.py:113,132`, testes `app/chamados/tests/test_reconciliar_pergunta_orfa.py:53,61,114` e `test_selo_universo_reconciliador.py:70`.
- **ABERTO:** publicação do contador no estado e RELATO. `app/docs/BACKLOG.md:2192`.
- **SUPERADO:** layout inválido pela CODIGO-DOMINIO-VALIDO. `app/docs/BACKLOG.md:2181`, `app/folha/export.py:993`, `app/folha/tests/test_codigo_dominio_invalido.py:90,96`. Correção cadastral individual [nao verificado].
- **ABERTO:** estancar o nascimento sem destino. `app/chamados/services/disputa_emissao.py:490`, teste que conserva órfã `app/chamados/tests/test_emissao_reata_orfa.py:137`.
- **FEITO:** validação pela porta existente, inclusive órfã no cartão do pai. `app/chamados/services/fio.py:845`, teste `app/chamados/tests/test_raiz_disputa_acervo.py:133`.
- **ABERTO:** destino terminal de todo estoque residual. `app/chamados/tests/test_raiz_disputa_acervo.py:174`, `app/chamados/services/vigia_fio.py:210`.
- **ABERTO:** alinhamento do acervo pai/disputa. `app/docs/BACKLOG.md:2348`. Guarda existente em `app/chamados/models.py:185`, teste `app/chamados/tests/test_disputa_s127.py:58`.
- **ABERTO:** critérios do corte de reabertura, queda do contador, quatro perguntas 72012–72015 validáveis e DIFF de dinheiro [nao verificado]. Funções reais `app/chamados/reconciliador.py:1842`, `app/chamados/services/fio.py:380`, `app/folha/services/vigia_txt.py:120`.

**Resto:** Estancar nascimento sem destino, dar destino terminal ao estoque, alinhar pai/disputa, publicar vigia e provar queda, quatro validações e DIFF. `app/docs/CORTES.md:745-750`.

## 19/12 04:48 · sessao 39dbc46812d9 · - · - · origem=Ronald (tmux)

### FIO-E0-V4-E4B — ABERTA COM RESTO

- **FEITO** — backfill pela porta canônica, com planejamento pelo C19, reabertura pelo S143, registro append-only e fábrica/materializador. Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-121,202-238`. Testes `app/chamados/tests/test_e4_backfill.py:117-145,167-184` e `test_e4_passivo.py:57-97`. Aval `app/docs/PROMPTS.md:2042,2075`.
- **FEITO** — DRY padrão por competência, rollback, DIFF, relação de exportadas, guarda e revalidação. Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:358-405,435-446,509-510,594-613,646-656`. Testes `app/chamados/tests/test_e4b_classe_e_memoria.py:733-798` e `test_e4b_c4_orm.py:668-687`.
- **SUPERADO** — divergência de 116+112 dias entre tarefa e vigia, pela E3-TROCA-PELO-DIFF (`app/docs/PROMPTS.md:2078`, `app/docs/BACKLOG.md:2570`). O vigia consulta a tarefa em `app/chamados/services/vigia_fio.py:644-654`, testado em `app/chamados/tests/test_e3_leitores_c17_chamadores.py:174-198`. Contagem atual [nao verificado].
- **SUPERADO** — pergunta de lei dos 42+3 dias pelo aval E4B-CLASSE-E-ALCANCE (`app/docs/PROMPTS.md:2075`, `app/docs/RELATO-ARQUIVO.md:46969`). Implementação `app/chamados/services/disputa_emissao.py:2102-2150`, testes `app/chamados/tests/test_e4_passivo.py:74-97`.
- **ABERTO** — itens 18–19 permanecem no fim do programa, expressamente em `app/docs/PROMPTS.md:2141,2320,2326` e `app/docs/GRADE-MESTRA.md:765`. O apply dos 24 depende da COMP-PAGA (`app/docs/BACKLOG.md:2411`). Execução produtiva, DIFF atual, push e números atuais [nao verificado]. Funções reais `app/chamados/services/vigia_fio.py:524`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:365`.

**Resto** — Itens 18–19 no fim do programa: DIFF das exportadas, autorização ! e apply/recalculo. (`app/docs/GRADE-MESTRA.md:765`, `app/docs/PROMPTS.md:2320,2326`)

### GRADE-MESTRA — ARQUIVA FEITA

- **FEITO** — documento por obra, nove casas, estados, contagem por balde, complementos por mãe e obsoletas separadas. `app/docs/GRADE-MESTRA.md:1-30,574,1608`, `bin/placar_grade.py:32-45,72-85,415-511`. Testes `bin/tests/test_grade_fonte_em_dados.py:146-175,608-656`.
- **SUPERADO** — Markdown como fonte, pelo aval GRADE-FONTE-EM-DADOS (`app/docs/PROMPTS.md:3495,3551`). JSON com um registro por linha (`app/docs/GRADE-MESTRA.json:3-8`), Markdown gerado (`bin/placar_grade.py:520-550`). MAPA-20-DERIVADO declarado obsoleto em `app/docs/GRADE-MESTRA.md:1674`.
- **FEITO** — escritor único do cabeçalho e placar, selo e caminho de publicação. `bin/placar_grade.py:520-550,722-746`, `bin/relato.sh:114-127,224,246,260-262`, `bin/tests/test_placar_grade.sh:8-21`, `bin/tests/test_grade_fonte_em_dados.py:289-332`.
- A segunda passada histórica está registrada em `app/docs/GRADE-MESTRA.md:7`. O instrumento prova a existência das categorias, a amostra histórica, os logs e a publicação externa permanecem [nao verificado]. A manutenção em cada commit é conduta pela L-106, `app/docs/LEIS.md:134`. Cumprimento em todos os commits [nao verificado].

## 19/12 04:47 · sessao bbe992f5a8be · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, R1–R4, tetos e suite | onde: app/chamados/reconciliador.py:1141

## 1. Cura entregue

- **D1.** A posse da trava é consultada antes da primeira leitura de `_ex`. Quem chega a `abrir` sem essa posse adquire a trava e relê o chamado. A recusa barata antecede o atomic. `app/chamados/reconciliador.py:1111-1152`.
- **D2.** A função local `_vetada` reúne os vetos existentes. Quando B perde a condição de vivo, eles voltam a valer sob a trava, seguidos da consulta de cobrança viva. `app/chamados/reconciliador.py:1042-1108,1144-1152`.
- **D3.** A classificação é atualizada nos dois sentidos. Se B passou a vivo, a costura prossegue pelo destino vigente. `app/chamados/reconciliador.py:1145-1152`.
- **D6.** R1–R3 foram preservados integralmente. Os testes novos foram acrescentados depois deles. `app/chamados/tests/test_emissao_reemite_c2.py:402-441,496-587`.

A chamada da régua permanece na origem, avaliada sob demanda, para preservar o censo AST existente. A conferência isolada desse censo em memória encontrou a ocorrência esperada. `app/chamados/reconciliador.py:1039,1104`, `app/chamados/tests/test_o261_veto_na_porta.py:186,292`.

`abrir` continua sendo a porta de nascimento e renascimento. O reaponte permanece posterior ao atomic da emissão. `app/chamados/models.py:998-1024`, `app/chamados/reconciliador.py:1171,1215`.

## 2. D5 — lavra no mesmo ato

**A lavra pode invalidar a classificação mesmo com o Colaborador travado.**

`julgar_celula` admite julgamento síncrono sob essa trava e o cartório pode executar `reconciliar` por dedup. `app/ponto/services/cartorio.py:2426-2447,2482,1113,1966`.

Por isso, `_ctx_c2` registra a tentativa de lavra. Depois dela, o C2 relê B e recompõe a autorização, inclusive quando a tentativa levantou uma exceção capturada pelo contexto. `app/chamados/reconciliador.py:865,895,1162-1170`.

Acrescentei um RED específico que simula a chamada síncrona do cartório utilizando as portas reais de lavra e encerramento. `app/chamados/tests/test_emissao_reemite_c2.py:557-587`. Execução PostgreSQL [nao verificado].

## 3. D4 — conta de consultas

Convenções da conta estática:

- **G** — consultas dos gates comuns.
- **E** — consultas adicionais dos vetos de emissão.
- **V** — custo de reaplicar `_vetada(False)`.
- **Q** — consulta C8 e eventual busca das outras cobranças.
- **A** — preparação do contexto, `abrir` e costura, quando autorizados.

`app/chamados/reconciliador.py:1042-1137,1159-1215`.

| Caminho | Base | Entrega | Delta |
|---|---:|---:|---:|
| Recusa barata de emissão | Mesmo prefixo de gates | Mesmo prefixo | 0 |
| B vivo, C já travado | 1 + G + 1 + A | 1 + G + A | −1 |
| B continua vivo, C ainda livre | 1 + G + 1 + A | 1 + G + 4 + A | +3 |
| Emissão, C já travado | 1 + G + E + 3 + Q + A | 1 + G + E + 2 + Q + A | −1 |
| Emissão, C ainda livre | 1 + G + E + 3 + Q + A | 1 + G + E + 4 + Q + A | +1 |

A conta considera uma execução sem tentativa de lavra, com o custo transacional equivalente ao caminho medido no anexo x_3. A consulta de protestos anteriormente feita na costura viva foi dispensada. `app/chamados/reconciliador.py:1068-1075,1141-1152`.

Nos caminhos de mudança de estado:

- **Vivo → terminal:** a emissão passa a pagar V e, se autorizada, Q.
- **Terminal → vivo:** a releitura acrescenta uma consulta e dispensa Q.
- **Tentativa de lavra:** acrescenta uma releitura, com reposição dos vetos se B perdeu a condição de vivo.

`app/chamados/reconciliador.py:1144-1170`.

**Teto 224:** a fixture cria os chamados pela porta que registra C antes da medição. A costura ordinária reutiliza essa posse, com delta estático de −1 por costura. `app/ponto/tests/test_selo_chokepoint_escrita.py:512-534`, `app/chamados/models.py:1157-1165`, `app/chamados/services/trava_do_colaborador.py:55-84`.

**Teto 32:** o veto barato permanece anterior à aquisição da trava, com delta estático zero. `app/ponto/tests/test_selo_chokepoint_escrita.py:404-414`, `app/chamados/reconciliador.py:1111-1118`.

Os dois tetos permanecem intactos. Resultado medido [nao verificado].

## 4. RED-CERTO

| Teste | Resultado exigido | Mutante | [nao verificado]
|---|---|---|
| RED A — B fecha por dedup | False, B resolvido, T único vivo, zero renascimentos | M1 |
| RED B — B renasce durante a espera | True, pergunta costurada em B | M3 |
| Controle — B continua vivo | Costura mesmo abaixo do piso e com T vivo | Controle |
| RED C — B fecha sem T | False, B terminal, zero renascimentos | M2 |
| RED da lavra síncrona | B terminal, T único vivo, zero renascimentos | M4 |

`app/chamados/tests/test_emissao_reemite_c2.py:496,515,534,547,557`.

O intercalador existente confirma a espera pela trava através de `pg_blocking_pids`. O primeiro encerramento permanece sem commit enquanto a segunda conexão lê o estado anteriormente confirmado. A trilha de renascimento é conferida diretamente em `LogAuditoria`. `app/chamados/tests/test_emissao_reemite_c2.py:327-384,466-493`.

Os REDs A e C também verificam que o próprio gate admitiria o renascimento pelo marco de saída, evitando um teste verde por recusa independente da cura. `app/chamados/tests/test_emissao_reemite_c2.py:466-475`.

Execução dos REDs e morte dos mutantes [nao verificado].

## 5. Mutantes sobre a entrega

Os quatro textos mutantes foram compilados em memória. Execução ORM [nao verificado].

### M1 — retira a releitura sob C

RED esperado em `test_RED_A_b_fecha_por_dedup_entre_leitura_e_trava`, pela transição indevida de renascimento. `app/chamados/tests/test_emissao_reemite_c2.py:486,496`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1142,8 +1142,6 @@
         if not _ja_travado:
             PerguntaDisputa.trava_do_colaborador(colab)
             _era_costura = _costura_no_vivo
-            _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
             # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
             if _era_costura and not _costura_no_vivo and _vetada(False):
                 return False
```

### M2 — relê sem repor os vetos de emissão

RED esperado em `test_RED_C_b_fecha_sem_outra_cobranca_e_o_piso_veta_renascimento`. A consulta C8 encontra o dia sem cobrança viva e o piso deixa de impedir o renascimento. `app/chamados/tests/test_emissao_reemite_c2.py:547`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1144,9 +1144,6 @@
             _era_costura = _costura_no_vivo
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
             _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
-            # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
-            if _era_costura and not _costura_no_vivo and _vetada(False):
-                return False
         if not _costura_no_vivo and _outra_cobranca_responde():
             return False
 
```

### M3 — elimina o sentido inverso

RED esperado em `test_RED_B_b_renasce_entre_leitura_e_trava`, porque C8 veta a costura no próprio B renascido. `app/chamados/tests/test_emissao_reemite_c2.py:515`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1143,7 +1143,7 @@
             PerguntaDisputa.trava_do_colaborador(colab)
             _era_costura = _costura_no_vivo
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
+            _costura_no_vivo = _era_costura and _ex is not None and _ex.status_local in VIVOS
             # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
             if _era_costura and not _costura_no_vivo and _vetada(False):
                 return False
```

### M4 — elimina a revalidação após a lavra

RED esperado em `test_RED_lavra_do_contexto_fecha_b_sob_a_trava`, pela possibilidade de renascimento de B após o encerramento síncrono. `app/chamados/tests/test_emissao_reemite_c2.py:557`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1159,15 +1159,6 @@
         contexto = _ctx_c2(colab, dia, data_ctx, ao_tentar_lavra=_avisar_lavra)
         # A lavra pode emitir ou reconciliar chamados no proprio ato, mesmo sob C.
         # Revalida apos a tentativa, inclusive se a nomeacao do marco falhou.
-        if tentou_lavrar:
-            _era_costura = _costura_no_vivo
-            _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
-            if not _costura_no_vivo:
-                if _era_costura and _vetada(False):
-                    return False
-                if _outra_cobranca_responde():
-                    return False
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

## 6. Verificações realizadas

- Compilação em memória dos três arquivos alterados: OK.
- Selo de memória: 2 testes OK, com ajuste exclusivo dos dublês. `app/chamados/tests/test_e4b_c4v11_memoria.py:89,115`.
- Censo AST isolado da régua: ocorrência esperada preservada. `app/chamados/tests/test_o261_veto_na_porta.py:186,292`.

Django, PostgreSQL, R1–R4, REDs ORM, mutantes executados, tetos medidos, suite integral e causalidade em produção [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=`app/chamados/reconciliador.py:953`, testemunha=`_ex` lido sob a trava em `:1145`, RED=`app/chamados/tests/test_emissao_reemite_c2.py:496`, quem-mais-le=reates por batida, emissão e encerramento de filho (`app/ponto/signals.py:245`, `app/chamados/services/disputa_emissao.py:498`, `app/chamados/signals.py:383`), juízes novos=0, padrão=escritor único.

## 19/12 04:47 · sessao 1c0b80c038fe · - · - · origem=Ronald (tmux)

## QUEIMA-ATE-1800

- **FEITO — FERIADO-SEM-LIMITE.** O motor desconta a intra indenizada da dobra, e o vigia usa a mesma função. Testes reproduzem a geometria dos dois casos e demonstram que o vigia aceita o cálculo corrigido e acusa o anterior. `app/ponto/motor_calculo_v2.py:774`, `:1994`, `app/folha/porta_export.py:341`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:172`, `:367`. Pouso registrado em `app/docs/BACKLOG.md:2142`. DIFF e contador atual em produção [nao verificado].
- **SUPERADO — E4d matriz.** Os nove grupos receberam resposta pelo aval E4D-MATRIZ-RESPOSTAS-2511 e passaram à E4D-CONTRATO-ROTA-B. `app/docs/PROMPTS.md:2950`, `app/docs/BACKLOG.md:841`. A reabertura pelo caminho autorizado está implementada e testada em `app/chamados/views.py:1459`, `app/chamados/services/acoes_disputa.py:105`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:121`. Resultados integrais da matriz [nao verificado].
- **SUPERADO — despacho DXG v11g.** A continuidade passou a DXG-R1-RODA-2511, versão v11k. `app/docs/PROMPTS.md:2961`, `app/docs/BACKLOG.md:2153`. Cura de apply33:709, causa dos pushes do col516 e COMMIT [nao verificado]. O relato registra 516 ainda barrado e rollback falso. `app/docs/RELATO.md:11243`. O teste anterior do col516 trata da recusa por paridade de outubro. `app/chamados/tests/test_o261_recusa_fala.py:1`.

**Destino: ARQUIVA SUPERADA.** O despacho de abertura paralela foi absorvido pelas linhas próprias das três obras. `app/docs/PROMPTS.md:2946`, `app/docs/BACKLOG.md:2142`, `:841`, `:2153`. A pendência DXG continua na última.

## GUARDA-LE-O-JUIZ

- **SUPERADO — substituir cadastro manual pelo juiz de exportação.** Os avais LEI-EXPORTADA-B-2511 e DINHEIRO-2-x-L113-2511 restringiram a guarda às competências cadastradas. `app/docs/PROMPTS.md:2957`, `:2958`, `app/docs/LEIS.md:161`. O código mantém apenas setembro e consulta as empresas exportadoras dentro dessa competência. `app/ponto/services/fechamento.py:39`, `:1867`, `:1932`. O teste prova que outubro com TXT e sem chave recalcula, com zero barrados. `app/ponto/tests/test_guarda_10_b.py:152`.
- **SUPERADO — incluir 06/07/08.** O aval posterior determina expressamente que essas competências não pousam na guarda. `app/docs/PROMPTS.md:2957`. Outubro também saiu pelo GUARDA-10-B. `app/docs/PROMPTS.md:2967`, `app/ponto/services/fechamento.py:39`.

**Destino: ARQUIVA SUPERADA**, pelo aval LEI-EXPORTADA-B-2511. `app/docs/PROMPTS.md:2957`.

## 19/12 04:38 · sessao 4980c40b9d9b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 7 | proximo: Code certificar os REDs, mutantes e inteira | onde: app/ponto/juiz_batida.py:285

## D1 a D3 — Valoração da pausa

O juiz existente passa a distinguir `ABAIXO_PISO` de `UMA_PONTA`. A reserva do dia curto incide sobre o déficit antes da valoração histórica da ponta única. `app/ponto/juiz_batida.py:285-324`.

| Caso | Trabalhado (min) | Desconto (min) | Indenização (min) |
|---|---:|---:|---:|
| D1 — 07h–19h, pausa batida de 2 min | 720 | 0 | 60 |
| D2 — 07h–11h, uma ponta | 240 | 0 | 0 |
| D3 — B5, 07h–12h55, uma ponta | 355 | 0 | 0 |
| D3 — 07h–19h, uma ponta | 720 | 0 | 60 |

- **D1.** Os 2 minutos ficam abaixo do piso de reconhecimento de 15 minutos. Gozo zero, déficit de 60. Acrescentei a cobrança explícita do desconto zero ao RED existente. `app/ponto/turnos.py:482`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217-223`.
- **D2.** Base de 240 minutos com déficit potencial de 60 publica `DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA`. Reforcei o teste com o estado `UMA_PONTA` e os minutos conservados. `app/ponto/juiz_batida.py:311-312`, `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:258-261`.
- **D3.** Os contratos B5 são compatíveis com D1 e D2 pela leitura da regra. A jornada de 355 minutos conserva indenização zero e a de 720 conserva os 60 minutos históricos. `app/ponto/juiz_batida.py:313-318`, `app/ponto/tests/test_intervalo_reducao_f9.py:96`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:210`. Execução [nao verificado].

## D4 — Os cinco casos corrigidos

| Caso | Conta pela regra | Esperado | Onde |
|---|---|---|---|
| 37 — API | 721 − 60 = 661 min | 11,0 h online, fotografia 12,0 h | `app/api/tests/test_espelho_app_fonte_e_geometria.py:92-125` |
| 38 — G03 | Assumido: 420 − 60 = 360 min noturnos. Folga: 420 min noturnos | 6,857142… h e 8,00 h legais | `app/ponto/tests/test_o10b_editar_dia_troca.py:171-198` |
| 39 — Régua por fatia | A: 540 − 60 = 480 min noturnos. B: 420 min noturnos, pausa no diurno | 9,14 + 8,00 = 17,14 h | `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-100` |
| 40 — PDF | Mesmos 480 + 420 min noturnos de relógio | 17,14 h legais | `app/ponto/tests/test_regua_por_fatia_na_janela.py:212-224` |
| 42 — O317 | Prorrogação ligada: 480 min noturnos. Desligada: 420 min | 9,14 h e depois 8,00 h | `app/chamados/tests/test_o317_b1_lavra_unica.py:627-709` |

A duração de 60 minutos e a flag `False` estão explícitas nos cadastros corrigidos. A régua CLT está explícita no G03, que ganhou também o controle do plantão normal de 05/11 com os mesmos marcos. `app/api/tests/test_espelho_app_fonte_e_geometria.py:59`, `app/ponto/tests/test_o10b_editar_dia_troca.py:76-82,191-198`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:129-133`, `app/chamados/tests/test_o317_b1_lavra_unica.py:629`.

Ajustei ainda a alimentação do controle **isolado** das duas réguas, pois o juiz exige o vínculo e as células da fatia para decidir a pausa. A chamada continua pelo motor real e conserva sua asserção. `app/ponto/juiz_batida.py:879-882`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:170-191`.

A rejeição dos 16,00 h, as tolerâncias originais e as cobranças da lavra única foram preservadas. `app/ponto/tests/test_regua_por_fatia_na_janela.py:203-224`, `app/chamados/tests/test_o317_b1_lavra_unica.py:698-712`.

## RED-CERTO — Mutantes sobre a entrega

Os três patches abaixo foram gerados sobre o arquivo entregue e conferidos sintaticamente em memória. Aplicação e morte dos mutantes [nao verificado].

### 1. ABAIXO_PISO volta à conservação histórica

Deve morrer `test_red_10_duas_marcas_abaixo_do_piso`, pelo retorno aos 718 minutos trabalhados e 58 indenizados informados no brief. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -293,5 +293,5 @@
     deficit = 0.0
     legado = contexto.get('valoracao_main')
-    if pausa['estado'] == 'UMA_PONTA':
+    if pausa['estado'] in ('UMA_PONTA', 'ABAIXO_PISO'):
         # Uma pausa sem par não permite recompor o déficit de várias pausas.
         if quantidade != 1 or (legado is not None and legado['intervalos']):
@@ -301,5 +301,5 @@
         pausa['devido'] = devido_total
         deficit = max(0.0, devido_total - desconto_base)
-    elif pausa['estado'] in ('BATIDA', 'ABAIXO_PISO'):
+    elif pausa['estado'] == 'BATIDA':
         # L-031: duas marcas abaixo do piso comprovam supressão integral do gozo.
         if contexto['familia'] == '12x36' and bruto <= 360 and desconto > 0:
@@ -311,5 +311,5 @@
     if deficit > 0 and base <= 240:
         return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
-    if pausa['estado'] == 'UMA_PONTA':
+    if pausa['estado'] in ('UMA_PONTA', 'ABAIXO_PISO'):
         # B5: a indenização da pausa sem par conserva a valoração histórica.
         if legado is not None:
```

### 2. UMA_PONTA cria déficit indevido

Deve morrer `test_B5_uma_ponta_curta_preserva_valor_historico`, pela criação de 60 minutos de indenização no dia de 355 minutos. `app/ponto/tests/test_intervalo_reducao_f9.py:96`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -311,10 +311,4 @@
     if deficit > 0 and base <= 240:
         return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
-    if pausa['estado'] == 'UMA_PONTA':
-        # B5: a indenização da pausa sem par conserva a valoração histórica.
-        if legado is not None:
-            deficit = _valoracao_intervalo_main(contexto)['deficit']
-        else:
-            deficit = devido_total if base > 360 and devido_total > TOLERANCIA_INTRA_MIN else 0.0
     noturno = minutos_noturnos_dos_intervalos(
         e, s, recorte, prorrogacao=contexto['prorrogacao_pos5h'])
```

### 3. Dia curto perde a classe reservada

Deve morrer `test_conservacao_sem_pausa_dia_curto_e_ajuste_nao_comprovado`, pela publicação de `DETERMINADO` no lugar da classe exigida. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:229,256`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -309,6 +309,4 @@
         pausa['devido'] = devido_total if quantidade == 1 else pausa['nominal']
         deficit = max(0.0, pausa['devido'] - desconto_base)
-    if deficit > 0 and base <= 240:
-        return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
     if pausa['estado'] == 'UMA_PONTA':
         # B5: a indenização da pausa sem par conserva a valoração histórica.
```

## D5 — Conferências

- Parse AST concluído nos sete arquivos entregues.
- Censo AST antes e depois com composição idêntica de **82 funções**, oito pareadores e 53 derivações de dia. A condição para registrar alteração da composição no `r.md` ficou ausente. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:134-136`.

**LEI-AKITA** — origem `app/ponto/juiz_batida.py:285`. Testemunha da decisão da pausa consumida pelo motor e pelo calculador. Juízes novos = 0. `app/ponto/motor_calculo_v2.py:2120`, `app/ponto/calculador/regras.py:866`.

REDs, controles, mutantes executados, mypy, inteira, DIFF sombra e opus final **[nao verificado]**. A certificação cabe ao Code e ao verificador.

## 19/12 04:37 · sessao 74d619c3a4f6 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado | proximo: medir os reenvios antes do pouso | onde: app/api/views.py:1992-1993.

## 1. As duas portas

**FILA 11 confirmada por leitura.**

| Porta | Main | Versão nova (x_2) |
|---|---|---|
| Aplicativo | Cria outra justificativa pendente, ignora a recusa do vínculo e retorna sucesso. `app/api/views.py:1972-1993` | Desfaz a gravação quando o vínculo falha. O 400 é informado pelo x_1, que cita `app/ponto/services/justificativa.py:172-178`. |
| Web | Desfaz a gravação e informa que não conseguiu vincular. `app/ponto/views.py:1714-1735` | A mesma recusa passa pelo serviço compartilhado, conforme x_1, `app/ponto/views.py:1639-1648`. |

A causa é a regra **PRIMEIRO VALE**. O escritor do vínculo recusa qualquer substituição de justificativa já apontada, inclusive quando rejeitada. `app/chamados/services/vinculos.py:81-90`.

O teste existente confirma que a rejeição pelo DP conserva o chamado vivo. `app/ponto/tests/test_justificativa_encerra_origem.py:131-139`.

Há outros caminhos de contato:

- Aplicativo permite enviar mensagem no chamado pelo POST de `chamados/v2/`. `app/api/views.py:955-985`.
- Web permite declarar horário ou motivo de não trabalho nas cobranças de furo e enviar mensagens nos demais chamados. `app/chamados/views.py:1079-1143`.
- Ambas as portas permitem responder perguntas de disputa que continuem vivas. `app/api/views.py:2616-2638`, `app/chamados/views.py:1278-1320`.

Portanto, perde-se o caminho de reenvio formal da justificativa pelo aplicativo. A disponibilidade efetiva desses outros caminhos para cada colaborador rejeitado permanece [nao verificado].

A cópia fornecida não contém metadados Git para conferir o hash, nem as views novas completas. A tradução HTTP da recusa nova foi informada pelo x_1. [nao verificado]

## 2. Lei e contrato escrito

- `app/docs/PROMPTS.md:2105` determina serviço único, vínculo pelo dia do fato e abertura de envelope quando não houver cobrança.
- `app/docs/PROMPTS.md:1616`, combinado com `app/ponto/services/justificativa.py:37-55`, registra a obra que atribui à **aprovação** o efeito de encerrar o chamado.
- `app/docs/LEIS.md:153` (L-130) disciplina a resposta e a reabertura de **PerguntaDisputa**.
- `app/docs/LEIS.md:143` (L-120) exige ausência de travas sem saída decorrentes de defeito do sistema.

Não encontrei nos três documentos decisão explícita sobre o direito de reenviar uma justificativa rejeitada. O contrato D5/R4 mencionado pelo x_1 não está disponível para conferência. [nao verificado]

## 3. Sonda somente leitura

A unidade é a rejeição datada desde 01/10/2026. O mesmo dia de trabalho significa igualdade de `data_turno`, independentemente da data civil do reenvio. `app/ponto/models.py:149,169`.

Campos e autoridades utilizados:

| Campo ou regra | Fonte |
|---|---|
| Justificativa: colaborador, entrada, dia, saída | `app/ponto/models.py:141-157` |
| Status, autor e instante da decisão | `app/ponto/models.py:164-170` |
| Chamado de origem e criação | `app/ponto/models.py:178-185` |
| Chamado: colaborador, módulo, célula, estado e ponteiro | `app/chamados/models.py:52-87` |
| Módulos de cobrança e estados vivos | `app/chamados/catalogo/modulos.py:83`, `app/chamados/catalogo/motor.py:24` |
| Dia canônico | `app/chamados/juizes.py:90-141` |
| Trilha histórica de estado | `app/core/models.py:296-307`, `app/chamados/models.py:330-333,1319-1322` |

A sonda imprime totais, contagens mensais e IDs internos. Reconstrói o estado histórico pela trilha e apresenta os casos indeterminados. Execução prevista por `bin/sonda_leitura.sh <arquivo.py>`, conforme `bin/sonda_leitura.sh:3-5,239-240`.

```python
import logging
from collections import defaultdict
from datetime import datetime

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.modulos import COBRANCAS_DO_TURNO
from chamados.catalogo.motor import VIVOS
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from core.models import LogAuditoria
from ponto.models import Justificativa

inicio = timezone.make_aware(datetime(2026, 10, 1))
agora = timezone.now()

medidas = defaultdict(lambda: defaultdict(set))
reenvios_por_mes = defaultdict(set)

def registrar(mes, campo, identificador):
    medidas["TOTAL"][campo].add(identificador)
    medidas[mes][campo].add(identificador)

def mes_de(instante):
    return timezone.localtime(instante).strftime("%Y-%m")

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    rejeitadas = list(
        Justificativa.objects.filter(
            status="rejeitada",
            aprovada_em__gte=inicio,
            aprovada_em__lte=agora,
        ).values_list(
            "pk", "colaborador_id", "data_turno",
            "aprovada_em", "aprovada_por_id",
        )
    )

    chaves = {(r[1], r[2]) for r in rejeitadas}
    colabs = {r[1] for r in rejeitadas}
    dias = {r[2] for r in rejeitadas}

    cobrancas = ChamadoColaborador.objects.filter(
        colaborador_id__in=colabs,
        modulo_origem__in=COBRANCAS_DO_TURNO,
    ).select_related("celula")

    por_dia = defaultdict(list)

    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        for ch in cobrancas.iterator(chunk_size=500):
            chave = (ch.colaborador_id, dia_do_fato(ch))
            if chave in chaves:
                por_dia[chave].append(ch)
    finally:
        logging.disable(nivel_log)

    ids_ch = {ch.pk for cs in por_dia.values() for ch in cs}
    trilhas = defaultdict(list)

    for cid, instante, antes, depois in (
        LogAuditoria.objects.filter(
            modelo="ChamadoColaborador",
            objeto_id__in=ids_ch,
            acao__in=("estado_chamado", "nascimento_chamado"),
        ).order_by("criado_em", "pk").values_list(
            "objeto_id", "criado_em",
            "valor_antes__status_local",
            "valor_depois__status_local",
        ).iterator(chunk_size=2000)
    ):
        trilhas[cid].append((instante, antes, depois))

    estados = set(dict(ChamadoColaborador.STATUS_CHOICES))

    def viva_em(ch, instante):
        if ch.criado_em > instante:
            return False

        anterior = None
        posterior = ch.status_local

        for em, antes, depois in trilhas[ch.pk]:
            if em <= instante:
                anterior = depois
            else:
                posterior = antes
                break

        if anterior is None:
            if trilhas[ch.pk] and posterior in estados:
                return posterior in VIVOS
            return None

        if anterior not in estados or anterior != posterior:
            return None

        return anterior in VIVOS

    posteriores = defaultdict(list)

    for linha in Justificativa.objects.filter(
        colaborador_id__in=colabs,
        data_turno__in=dias,
        criado_em__gt=inicio,
        criado_em__lte=agora,
    ).values_list(
        "pk", "colaborador_id", "data_turno", "criado_em",
        "chamado_origem_id", "batida_entrada_id",
        "saida_informada",
    ).iterator(chunk_size=1000):
        posteriores[(linha[1], linha[2])].append(linha)

    for jid, colab, dia, rejeicao, autor in rejeitadas:
        mes = mes_de(rejeicao)
        registrar(mes, "rejeitadas_datadas", jid)

        if autor is None:
            registrar(mes, "rejeitadas_sem_autor", jid)

        cs = por_dia[(colab, dia)]
        estados_rejeicao = {ch.pk: viva_em(ch, rejeicao) for ch in cs}

        if any(v is True for v in estados_rejeicao.values()):
            registrar(mes, "rejeitadas_com_viva_pela_trilha", jid)
        elif not cs or any(v is None for v in estados_rejeicao.values()):
            registrar(mes, "rejeitadas_estado_indeterminado", jid)
        else:
            registrar(mes, "rejeitadas_sem_viva_pela_trilha", jid)

        if any(ch.status_local in VIVOS for ch in cs):
            registrar(mes, "rejeitadas_com_viva_hoje", jid)

        por_id = {ch.pk: ch for ch in cs}

        for novo, _, _, criado, origem, entrada, saida in (
            posteriores[(colab, dia)]
        ):
            if novo == jid or criado <= rejeicao:
                continue

            registrar(mes, "colabs_com_nova_justificativa", colab)

            ch = por_id.get(origem)
            if ch is None:
                continue

            if ch.justificativa_relacionada_id != jid:
                continue

            if entrada is not None or saida is not None:
                continue

            registrar(mes, "colabs_compativeis_app", colab)
            registrar(mes, "pares_compativeis_app",
                      (jid, novo, ch.pk))

            if (
                estados_rejeicao[ch.pk] is True
                and viva_em(ch, criado) is True
            ):
                registrar(mes, "colabs_compativeis_app_viva", colab)
                registrar(mes, "pares_compativeis_app_viva",
                          (jid, novo, ch.pk))

            reenvios_por_mes[mes_de(criado)].add(colab)

campos = (
    "rejeitadas_datadas",
    "rejeitadas_sem_autor",
    "rejeitadas_com_viva_pela_trilha",
    "rejeitadas_estado_indeterminado",
    "rejeitadas_sem_viva_pela_trilha",
    "rejeitadas_com_viva_hoje",
    "colabs_com_nova_justificativa",
    "colabs_compativeis_app",
    "pares_compativeis_app",
    "colabs_compativeis_app_viva",
    "pares_compativeis_app_viva",
)

medidas["TOTAL"]

for periodo, grupos in sorted(medidas.items()):
    print(periodo)
    for campo in campos:
        ids = sorted(grupos[campo])
        print(campo, len(ids), ids)

for mes, ids in sorted(reenvios_por_mes.items()):
    print("mes_do_reenvio", mes, len(ids), sorted(ids))
```

**Limites da medida:**

- O modelo não grava a porta de envio. Outra justificativa posterior, sem entrada e saída informadas, vinculada à cobrança que conserva o ponteiro rejeitado é compatível com o comportamento da API. Sua origem efetiva permanece [nao verificado]. `app/ponto/models.py:141-185`, `app/api/views.py:1982-1993`.
- Reenvios que apenas atualizaram uma pendente existente não são individualizáveis pelo registro atual. `app/api/views.py:1975-1980`.
- Rejeições automáticas não necessariamente gravam instante de decisão. `app/ponto/services/justificativa.py:329-340`.
- A trilha de estado é best effort e teve um defeito de ordenação identificado antes da correção de 26/10. `app/core/observ.py:94-110`, `app/chamados/models.py:313-333`. A situação histórica exata de todos os chamados permanece [nao verificado].
- A sonda não foi executada em produção. Frequência e quantidade real de colaboradores [nao verificado].

## 4. Recomendação

**Manter o 400**, com a mensagem “O DP já rejeitou a justificativa desta cobrança. Para complementar, envie uma mensagem no atendimento desse dia.” Menor diff: especializar a mensagem quando o ponteiro estiver rejeitado, preservando a recusa genérica nos demais casos. `app/ponto/services/justificativa.py:172-178` (x_2), `app/chamados/services/vinculos.py:81-90`.

## 19/12 04:30 · sessao 61ab63526d11 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: verificação pelo Code e opus | onde: app/core/tests/test_medida_turno_do_par.py:518

**D1 — Registro corrigido**

Os quatro nomes de `x_1` foram acrescentados em ordem, com o comentário da causa. Todos integram o juiz do turno.

- `_compor_fechos_adiados` — exige concordância dos dois donos. `app/ponto/turnos.py:1942`
- `_compor_fechos_adiados.assinatura` — identifica as peças do fecho. `app/ponto/turnos.py:1947`
- `_materializar_fecho_com_aviso` — efetiva o fecho autorizado. `app/ponto/turnos.py:1178`
- `_pks_do_turno` — identifica as batidas para verificar exclusividade. `app/ponto/turnos.py:1958`

**D2/D3 — Censo AST após a edição**

| Registro | Registrado | Medido | Local |
|---|---:|---:|---|
| Pareadores | 9 | 9 | test_medida_turno_do_par.py:131 |
| Derivações de dia | 54 | 54 | test_medida_turno_do_par.py:131 |
| A1 | 6 | 6 | test_medida_turno_do_par.py:132 |
| B1 | 51 | 51 | test_medida_turno_do_par.py:132 |
| Composição | 60 | 60 | test_medida_turno_do_par.py:133 |
| Identidades de REGISTRO | 63 | 63 | test_medida_turno_do_par.py:198 |
| Contagens por ocorrência | 117 | 117 | test_medida_turno_do_par.py:263 |
| CLASSIFICAR | 135 | 135 | test_medida_turno_do_par.py:327 |

Igualdade integral dos registros, inclusive identidades e contagens individuais. O diff contém somente quatro entradas e um comentário. `app/core/tests/test_medida_turno_do_par.py:157`

**RED-CERTO**

- Antes da edição, 3 verdes e 1 RED por ausência dos quatro nomes.
- Depois da edição, 4 verdes.
- Mutante equivalente ao estado anterior — retirar as quatro entradas acrescentadas de `COMPOSICAO_REGISTRADA`. O RED reproduzido foi `composicao mudou: registrar no MESMO commit`. `app/core/tests/test_medida_turno_do_par.py:515`

Execução em memória, sem Django e com bytecode desabilitado. `app/core/tests/test_medida_turno_do_par.py:44`

Suite completa de 131 testes e certificação pelo Code e opus: [nao verificado]. [nao verificado]

## 19/12 04:28 · sessao c5463220c830 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 5 | proximo: corrigir os cinco casos pela regra, certificar os REDs e medir na sombra | onde: app/docs/LEIS.md:82

# INTERVALO-PRE-ASSINALADO-CONTRATO

**DECIDIDO PELA LEI:** as cinco asserções precisam de correção nos casos de teste. A duração de 60 minutos integra o cadastro vigente. No G03, a célula do dia assumido declara pausa, enquanto a célula de folga carece desse marco. A distinção tem fundamento em decisões anteriores à obra. `app/docs/LEIS.md:71,82,138`, `app/docs/BACKLOG.md:1270,1669`.

A execução dos testes, a incidência atual em produção e a identidade Git do hash informado permanecem [nao verificado]. A cópia disponibilizada não oferece metadados Git. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 1. As cinco asserções pela regra

Para a conversão noturna, uma hora legal corresponde a 52,5 minutos de relógio, salvo afastamento pela CCT cadastrada. A distribuição da pausa por duração segue a resposta do Ronald na pergunta 2, com prioridade para a base e o trecho diurno. `app/docs/LEIS.md:85-86`; anexo `x_2_respostas_ronald.txt:3`.

### 37 — API, fonte dos totais

`app/api/tests/test_espelho_app_fonte_e_geometria.py:120`

**Cadastro e batidas**

- Ciclo 12x36, entrada prevista 19h, saída prevista 07h, `minutos_jornada=660`. `app/api/tests/test_espelho_app_fonte_e_geometria.py:56-65`.
- Modo derivado `duracao`, duração 60, flag `False`, sem marcos internos de pausa. `app/escala/models.py:51-56,105-109,241-251,928-932`.
- Entrada em 01/09 às 19h00 e saída em 02/09 às 07h01. A fotografia do fechamento declara 11 horas. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96-99`.

**Conta**

| Parcela | Minutos |
|---|---:|
| 19h–00h | 300 |
| 00h–07h01 | 421 |
| Presença bruta | 721 |
| Pausa cadastrada | −60 |
| Trabalhado líquido | **661** |
| Intrajornada indenizada | **0** |

A L-032 determina a dedução do cadastro. O minuto posterior ao marco integra o trabalhado pela emenda da L-097. O corte do turno curto permite o desconto nessa jornada. `app/docs/LEIS.md:82,117`, `app/docs/CORTES.md:719`.

661 ÷ 60 = 11,016666… horas. Na precisão de uma casa decimal do leitor, o resultado é **11,0 horas**. `app/api/views.py:1411`.

**Veredito:** a fixture perdeu a capacidade de distinguir a fotografia da apuração online. A asserção de diferença ficou errada porque os dois valores passaram a coincidir. A lei exige a leitura online da célula. `app/api/tests/test_espelho_app_fonte_e_geometria.py:103-124`, `app/docs/CORTES.md:361,699`.

**Correção do caso:** declarar `intervalo_duracao_min=60` e `intervalo_indenizavel=False` explicitamente. Gravar fotografia de 12,0 horas e exigir:

- Rótulo `folha`.
- Autoridade online igual a 11,0 na precisão do leitor.
- Autoridade diferente da fotografia de 12,0.
- Payload igual à autoridade.

Isso conserva o teste contra a leitura da fotografia e a igualdade exata na precisão publicada. `app/api/tests/test_espelho_app_fonte_e_geometria.py:100-124`, `app/api/views.py:1411`.

### 38 — G03, troca de plantão

`app/ponto/tests/test_o10b_editar_dia_troca.py:187`

**Cadastro e batidas**

- Mesmo tipo 12x36 para substituto e controle, 19h–07h, pausa fixa 23h–00h, duração escalar padrão 60, flag `False`, jornada cadastrada de 660 minutos. `app/ponto/tests/test_o10b_editar_dia_troca.py:79-89`, `app/escala/models.py:105-109`.
- Ambos batem entrada em 03/11 às 19h00 e saída em 04/11 às 07h00. `app/ponto/tests/test_o10b_editar_dia_troca.py:172-173`.
- O substituto assume o plantão por ato de troca. O controle permanece em folga trabalhada. `app/ponto/tests/test_o10b_editar_dia_troca.py:175-185`.

Considerando a régua noturna estrita de 22h–05h com hora reduzida:

| Trecho | Dia assumido | Folga trabalhada |
|---|---:|---:|
| 19h–22h | 180 | 180 |
| 22h–23h | 60 | 60 |
| 23h–00h | 0 | 60 |
| 00h–05h | 300 | 300 |
| 05h–07h | 120 | 120 |
| Trabalhado, minutos | **660** | **720** |
| Noturno de relógio, minutos | **360** | **420** |
| Noturno legal, horas | **6,857142857…** | **8,0** |

A diferença vem da pausa declarada no dia assumido e da ausência de marco de pausa na célula de folga. `app/docs/LEIS.md:71,82,85`, `app/escala/models.py:1282-1305,1349-1355`.

**Há também uma omissão na fixture:** a empresa nasce com regime trabalhista vazio. Para certificar literalmente os dois valores acima, o caso deve declarar CLT, conforme exige a L-035 para afastar a prorrogação no 12x36. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-76`, `app/colaboradores/models.py:150-157`, `app/docs/LEIS.md:85`.

**Veredito:** a igualdade antiga está errada. O fundamento e o destino preciso do caso estão na seção 3 deste relatório.

### 39 — Régua por fatia

`app/ponto/tests/test_regua_por_fatia_na_janela.py:198`

**Cadastro**

A empresa declara CLT. A primeira escala é 6x1 e a segunda 12x36, ambas com geometria 22h–07h, `tipo_base='12x36'`, modo duração derivado, duração 60, ausência de marcos internos e flag `False`. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-132`, `app/escala/models.py:105-109,241-251`.

**Batidas**

- Fatia A: E23/09 22h00, S24/09 07h00.
- Fatia B: E10/10 22h00, S11/10 07h00.

`app/ponto/tests/test_regua_por_fatia_na_janela.py:140-152`.

**Conta pela regra**

| Parcela, minutos | A — 6x1 | B — 12x36 CLT |
|---|---:|---:|
| 22h–05h | 420 | 420 |
| 05h–07h | 120 | 120 |
| Presença | 540 | 540 |
| Noturno antes da pausa | 540 | 420 |
| Diurno antes da pausa | 0 | 120 |
| Pausa retirada do diurno | 0 | 60 |
| Pausa retirada do noturno | 60 | 0 |
| Trabalhado líquido | **480** | **480** |
| Noturno líquido de relógio | **480** | **420** |
| Intrajornada indenizada | **0** | **0** |
| Noturno legal, horas | **9,142857…** | **8,0** |

Fundamento: L-032, L-035, CLT art. 73, §§ 1º e 5º, art. 59-A, parágrafo único, e a resposta 2 do Ronald. `app/docs/LEIS.md:79-82,85`; `x_2_respostas_ronald.txt:3`.

A soma devida é **17,142857… horas noturnas**, publicada como **17,14**. Os antigos 18,29 correspondem à ausência de dedução da pausa na fatia A. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99`.

**Veredito:** asserção errada.

**Correção do caso:** explicitar duração 60 e flag `False` nos dois tipos. Alterar `NOT_FATIA_A` para `round(480 / 52.5, 2)`, conservar `NOT_FATIA_B=8` e atualizar os casos dependentes para 17,14. Manter a rejeição de 16,00, que continua sendo o resultado da aplicação da régua 12x36 às duas fatias. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,124-132,160-201`.

### 40 — PDF

`app/ponto/tests/test_regua_por_fatia_na_janela.py:214`

Utiliza exatamente o cadastro, os dois turnos e a conta da asserção 39. O total devido é **17,14 horas noturnas**, resultante de 9,142857… + 8. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-152,204-216`.

**Veredito:** asserção errada.

**Correção do caso:** compartilhar o valor corrigido `NOT_PELA_REGRA`. Preservar a cobrança de que o PDF apresenta a mesma apuração da tela e a precisão de duas casas decimais. A pergunta continua sendo a da L-095, um dinheiro para todos os leitores. `app/docs/LEIS.md:115`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:204-216`.

### 42 — O317, alteração da CCT após a lavra coberta

`app/chamados/tests/test_o317_b1_lavra_unica.py:671`

**Cadastro e batidas**

- CCT da fixture com prorrogação inicialmente ligada, escala 6x1 de base 12x36, 22h–07h, modo duração, 60 minutos por default, flag `False`, sem marcos internos. `app/chamados/tests/test_o317_b1_lavra_unica.py:615-633`, `app/escala/models.py:105-109,241-251`.
- E02/07 às 22h00, S03/07 às 07h00. `app/chamados/tests/test_o317_b1_lavra_unica.py:634-638`.
- O passivo adicional é diurno. `app/chamados/tests/test_o317_passivo_pela_porta.py:58-63,93-97,130-139`.

| Parcela, minutos | Prorrogação ligada | Prorrogação desligada |
|---|---:|---:|
| Presença | 540 | 540 |
| Noturno bruto | 540 | 420 |
| Diurno bruto | 0 | 120 |
| Desconto no diurno | 0 | 60 |
| Desconto no noturno | 60 | 0 |
| Trabalhado líquido | 480 | 480 |
| Noturno líquido de relógio | 480 | 420 |
| Noturno legal, horas | **9,142857…** | **8,0** |

`app/docs/LEIS.md:82,85`, `x_2_respostas_ronald.txt:3`, `app/chamados/tests/test_o317_b1_lavra_unica.py:674-685`.

**Veredito:** asserção errada.

**Correção do caso:** cadastrar explicitamente duração 60 e flag `False` no tipo noturno. Trocar 10,29 por **9,14** na primeira lavra. Conservar as verificações de baixa do pedido coberto, ausência de nova apuração ao consumi-lo e o valor 8,00 quando ocorre o novo fato que exige apuração pela régua alterada. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,656-712`.

## 2. Os 60 minutos por default são cadastro?

**SIM, para a aplicação da regra financeira vigente.** Há decisão anterior específica sobre o comportamento do campo vazio. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

### Origem e significado do valor

| Evidência | Resultado da leitura |
|---|---|
| Modelo | O comentário define duração deduzida das batidas. O campo possui `default=60` e a flag possui `default=False`. `app/escala/models.py:93-109`. |
| Derivação do modo | Sem par de marcos fixos escalares ou no horário por dia, o modo torna-se `duracao`. `app/escala/models.py:241-251,928-932`. |
| Migration | A `0018` introduz duração 60, flag False e modo inicialmente fixo. O preenchimento automático alcança registros preexistentes. `app/escala/migrations/0018_escala_universal_intervalo.py:12-27`. |
| Tela | A duração é campo opcional. A ajuda declara que vazio na criação grava 60, vazio na edição conserva a duração anterior e zero declara zero minutos, sujeito à validação. `app/templates/escala/wizard_tipo_escala.html:95-99`. |
| Escritor | Atribui duração recebida quando o valor contém dígitos. A omissão conserva o valor anterior ou o default na criação. `app/escala/services/cadastro_tipo.py:240-248`. |
| Validação | O cadastro verifica o piso legal aplicável à jornada. O teste O235 exige que vazio crie 60, edição vazia conserve 90 e zero seja recusado na jornada de nove horas. `app/escala/models.py:594-623`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:29-55`. |

### A decisão escrita que responde à dúvida

O aval **BO-WIZARD-DIZ-O-QUE-GRAVA**, de 10/10, reconheceu precisamente o problema do campo vazio. A tela antiga prometia ausência de desconto, embora o vazio gravasse 60. Ronald determinou acertar a informação da tela. A O235 consta concluída em 13/12. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

Consequentemente, o valor armazenado representa a duração declarada pelo cadastro para o cálculo. A intenção individual de quem criou um cadastro sob o rótulo antigo permanece [nao verificado]. `app/docs/LEIS.md:82,124`.

### O que a main já descontava

É necessário distinguir as rubricas.

- Na criação de escalas comerciais ou partidas, a derivação de `minutos_jornada` já retirava a duração quando o bruto ultrapassava seis horas e faltavam marcos de pausa. `app/escala/services/cadastro_tipo.py:271-301`.
- O previsto diário pela geometria desconta as pausas com marcos. A duração escalar, isoladamente, fica fora desse desconto. `app/escala/utils.py:2358-2395,2466-2481`.
- Desde E3-METADE, o motor já utilizava a duração cadastrada para o mínimo de indenização, substituindo o antigo 60 cravado. `app/docs/PROMPTS.md:38`, `app/ponto/motor_calculo_v2.py:922-956,2094-2118`.
- No universo R2 do dado fornecido, a main conservava no trabalhado os 60 minutos agora deduzidos. A sonda informa reduções de 58.260, 61.560 e 51.360 minutos em 971, 1.026 e 856 dias, respectivamente. Anexo x_4, seção 2, que referencia `x_1_custo.txt:170,175-176,340,345-346,510,515-516`.

A comparação independente com os bytes da main está [nao verificado]. Pelo dado fornecido, a mudança de trabalhado é precisamente a aplicação da nova política aos casos R2.

### Invariante (b) do motor

O 60 vindo de `intervalo_duracao_min` **satisfaz a invariante quanto à decisão da pausa**. O corte designa o leitor cadastral `intervalo_cadastrado`, e o juiz recebe o valor existente e determina o desconto. `app/docs/PROMPTS.md:3700`, `app/docs/CORTES.md:767`, `app/ponto/juiz_batida.py:136-157,262-272,797-830`.

O aval E3-METADE distingue expressamente a duração cadastrada da ativação financeira da flag histórica. A flag aguarda cadastro com trilha. A substituição do 60 cravado pela duração cadastral foi autorizada. `app/docs/PROMPTS.md:38`, `app/docs/LEIS.md:79`.

Existe uma ressalva registrada sobre converter o default em sentença de **indenização**, especialmente nas jornadas de quatro a seis horas. Separar 60 digitado de 60 automático foi identificado como predicado novo nessa discussão. `app/ponto/calculador/periodo.py:315-327`.

### Leis candidatas e alcance

| Lei | Resposta à dúvida |
|---|---|
| L-006 | Requer cadastro pela UI e leitor. A duração dispõe de ambos. `app/docs/LEIS.md:64`. |
| L-020 | Estabelece a soberania dos marcos do dia, indispensável diante de pausa fixa ou célula de folga. `app/docs/LEIS.md:71`. |
| L-031 | Decide indenização por intervalo não batido e registra a reserva da flag histórica. `app/docs/LEIS.md:79`. |
| L-031 complemento | Define devido cadastral de 30 ou 60 e indenização exata do suprimido batido. `app/docs/LEIS.md:80`. |
| L-031 SDF | Exceção de indenização mediante identificação cadastral própria do SDF. `app/docs/LEIS.md:81`. |
| L-032 / CLT art. 74 §2 | **Responde diretamente:** o intervalo cadastrado sai da jornada. `app/docs/LEIS.md:82`. |
| L-033 | Autoriza pagar dia com entrada e saída e furo de pausa. Seu objeto é a retenção da folha. `app/docs/LEIS.md:83`. |
| CLT art. 71 | Determina o piso de zero, 15 ou 60 minutos conforme a jornada. O piso sozinho é insuficiente para demonstrar pré-assinalação ou gozo. `app/escala/models.py:6-20`. |
| CCT PR000251/2026, cl. 35, 36 e 37 | Autoriza ajuste de 30 minutos, pré-anotação e disciplina tolerâncias de desconto e HE. A procedência individual dos 60 minutos continua indeterminada. `app/docs/LEIS.md:649-651`. |
| CCT PR000573/2026 e PR000687/2026, cl. 35 | Condicionam a pré-assinalação a ACT. A existência desses acordos nos registros de produção está [nao verificado]. `app/docs/LEIS.md:697,759`. |
| CORTE INTERVALO-TURNO-CURTO | Determina que duração cadastrada incida acima de quatro horas, preservando o dia interrompido até quatro horas. `app/docs/CORTES.md:719`. |
| O235 | **Responde diretamente à omissão:** vazio na criação grava 60 e a tela deve informar esse comportamento. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`. |
| Resposta 2 do Ronald | Determina a distribuição do desconto cadastrado, primeiro da base e do diurno. Anexo `x_2_respostas_ronald.txt:3`. |
| L-099 | Determina coerência com o cadastro existente e encaminhamento de dado incorreto ao administrador. `app/docs/LEIS.md:124`. |
| L-110 | Determina a construção do esperado pela regra aplicada ao cadastro e às batidas. `app/docs/LEIS.md:138`. |

A conferência dos instrumentos originais da CLT e das CCTs ficou limitada às disposições reproduzidas e citadas no repositório. A aplicabilidade convencional individual está [nao verificado].

## 3. G03 — por que 6,857 e 8 horas?

**DECIDIDO PELA L-020 E PELA R4.**

O tipo de escala é comum aos dois colaboradores. O cadastro efetivo dos dias difere.

- A troca escreve o dia assumido como trabalho e congela sua geometria, incluindo a pausa 23h–00h. `app/ponto/portas/celula.py:736,752-758,903-907`.
- A célula de folga possui `marcos=None`. A geração distingue expressamente trabalho de folga. `app/ponto/management/commands/gerar_celulas.py:73-93,104-112`.
- O leitor da pausa respeita a célula existente sem marcos e devolve ausência de pausa declarada. `app/escala/models.py:1282-1305,1349-1355`.

### Sítio exato da diferença

1. O motor alimenta o contexto com a condição de folga. `app/ponto/motor_calculo_v2.py:2841-2846`.
2. O juiz devolve `FOLGA_SEM_MARCO`. `app/ponto/juiz_batida.py:892-893`.
3. A decisão reservada recebe a valoração conservada. `app/ponto/juiz_batida.py:1128-1129`.
4. A valoração desconta os segmentos de pausa reconhecidos. Na ausência deles, o desconto é zero. `app/ponto/juiz_batida.py:755-780`.
5. O escritor noturno consome o abatimento decidido. `app/ponto/motor_calculo_v2.py:1110-1147`.

### A decisão anterior

A R4 corrigiu justamente a herança indevida da pausa do template em dia cuja célula existente carecia de marcos. O caso registrado passou de 661 para 721 minutos. `app/docs/PROMPTS.md:197`, `app/docs/BACKLOG.md:1270`.

Além disso:

- O contrato da troca estabelece dia assumido normal, com adicional noturno e intrajornada, sem HE100 pela troca. `app/docs/CORTES.md:374`.
- A lei da folga trabalhada assegura adicional noturno sobre as horas trabalhadas e indenização do intervalo suprimido. `app/docs/PROMPTS.md:299`, `app/docs/CORTES.md:715`.
- A reserva `FOLGA_SEM_MARCO` já possui caso específico de conservação na fatia 2. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:178-186,217-227`.

**Conclusão:** a folga trabalhada deve conservar os 60 minutos de trabalho correspondentes a 23h–00h diante daquela célula e daquelas batidas. A indenização da pausa suprimida é rubrica própria. A igualdade do adicional noturno exigida pelo G03 carece de fundamento nas leis acima. `app/docs/LEIS.md:71,82`, `app/docs/PROMPTS.md:299`.

A reserva está decidida anteriormente. A diferença de adicional noturno respeita o contrato da pausa aplicado ao dia. `app/docs/BACKLOG.md:1270`.

### Como conservar a pergunta do G03

Manter todas as verificações da troca, do status e das HE, e substituir a igualdade da linha 187 por cobranças exatas dos dois valores. `app/ponto/tests/test_o10b_editar_dia_troca.py:175-187`.

Com CLT explicitamente cadastrada:

- Assumido: `360 * (60 / 52.5) / 60`.
- Controle em folga: `420 * (60 / 52.5) / 60`.

Essas expressões preservam a precisão integral do `DiaPago`, que guarda horas em campo float e recebe minutos legais divididos por 60. `app/ponto/models.py:332`, `app/ponto/services/dia_pago.py:203,239`.

A comparação de adicional noturno com um dia normal sem troca pode ser conservada mediante um controle adicional que possua os mesmos marcos efetivos do dia assumido. `app/docs/CORTES.md:374`, `app/docs/LEIS.md:71,82`.

## 4. Destino consolidado

| Nº | Destino | Alteração |
|---|---|---|
| 37 | Corrigir caso | Duração explícita 60, fotografia 12,0, leitor 11,0. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96-124`. |
| 38 | Corrigir caso | Régua CLT explícita, cobrança da pausa efetiva do dia, AN 6,857142857… e 8,0. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-89,187`. |
| 39 | Corrigir caso | Duração explícita 60 nas duas fatias, AN total 17,14, preservando a rejeição de 16,00. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,198`. |
| 40 | Corrigir caso | PDF exige os mesmos 17,14. `app/ponto/tests/test_regua_por_fatia_na_janela.py:214`. |
| 42 | Corrigir caso | Duração explícita 60, primeira lavra 9,14, nova apuração 8,00, conservação do selo de lavra única. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,671,706-712`. |

Os cinco destinos conservam as perguntas originais e suas demais asserções. Nenhum exige ampliar a tolerância. Execução dos casos corrigidos [nao verificado].

## 5. Consulta de contagem, somente leitura

### A. Estoque cadastral

Contar tipos distintos com `intervalo_duracao_min=60`, modo `duracao`, vinculados a `EscalaColaborador.ativa=True`. Contar colaboradores distintos desses vínculos e publicar também o recorte de situação ativa. `app/escala/models.py:93-109,1007-1013`, `app/colaboradores/models.py:295-300,321-325`.

Essa população constitui o teto cadastral da exposição. A origem automática comprovada exige evidência adicional. `app/docs/BACKLOG.md:1669`.

### B. Dias das competências 10, 11 e 12

Para cada empresa e competência de 2026:

1. Usar a janela de fechamento da empresa. `app/ponto/janelas.py:65-70`.
2. Resolver o vínculo vigente no dia da jornada, incluindo os vínculos encerrados que

[truncado em 20000 de 23515 caracteres]

## 19/12 04:25 · sessao 788d1c2de1d3 · - · - · origem=Ronald (tmux)

### Questão 2 — os 60 minutos são cadastro

**DECIDIDO PELA LEI.** O valor armazenado de 60 minutos no modo duração integra o cadastro financeiro. O juiz aplica a L-032 à duração cadastral em jornadas acima de quatro horas. A existência desse valor não comprova que o administrador o digitou pessoalmente. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:719`, `app/docs/BACKLOG.md:1669`.

- O modelo define duração mínima de intervalo deduzido, com `default=60`, e flag `False`. A ausência de marcos escalares ou por dia determina o modo duração. `app/escala/models.py:93-109,241-250,914-935`.
- A migration introduziu duração 60, flag False e modo fixo como defaults dos campos adicionados. `app/escala/migrations/0018_escala_universal_intervalo.py:12-27`.
- A tela atual declara expressamente que vazio na criação grava 60, vazio na edição conserva o valor e zero declara ausência de pausa sujeita à validação. `app/templates/escala/wizard_tipo_escala.html:95-99`.
- O POST encaminha o campo e o serviço só atribui um novo valor quando recebe dígitos. O comentário antigo promete `None`, mas a implementação mantém o default. `app/escala/views_wizard.py:30-34`, `app/escala/services/cadastro_tipo.py:177-180,240-248`.
- A validação exige piso legal segundo a jornada. O teste existente exige que vazio na criação grave 60, que vazio na edição conserve 90, que zero em quatro horas seja aceito e zero em nove horas seja recusado. `app/escala/models.py:594-623`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:29-55`.

**Existe decisão anterior diretamente aplicável.** O235, `BO-WIZARD-DIZ-O-QUE-GRAVA`, reconheceu em outubro que a tela prometia ausência de desconto quando o vazio gravava 60. Ronald determinou corrigir a explicação da tela. A obra consta como concluída em 13/12. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

O que já havia na main tem três consequências distintas:

- O cadastro de comercial/partido derivava `minutos_jornada` deduzindo a duração quando bruto >360. `app/escala/services/cadastro_tipo.py:271-301`.
- O previsto diário desconta somente pausas com marcos, sem consultar `intervalo_duracao_min`. O auxiliar que informa quanto o previsto já descontou retorna zero na ausência de marcos. `app/escala/utils.py:2358-2388,2391-2395,2466-2481`.
- O motor desde E3-METADE já lia a duração como mínimo de indenização. A política de desconto de duração sem batida ficou pendente. `app/docs/PROMPTS.md:38`, `app/ponto/motor_calculo_v2.py:922-956`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:1-23,63-66`.

A sonda fornecida demonstra que a alteração do trabalhado em 2.853 dias R2 é exatamente −60 minutos por dia. Ronald autorizou na resposta 2 dedução primeiro da base e do diurno. `x_4_leitura_das_lacunas.md`, seção 2, e `x_2_respostas_ronald.txt`, pergunta 2, transcritos no enunciado.

**A invariante (b) permanece satisfeita quanto ao campo.** O valor armazenado chega pelo leitor único designado e a decisão financeira é feita no juiz. O antigo número de 60 cravado no motor foi expressamente substituído pelo cadastro. `app/docs/PROMPTS.md:38,3700`, `app/docs/CORTES.md:767`, `app/ponto/juiz_batida.py:136-157,185-188,262-272`.

Leis candidatas:

| Lei | Resposta |
|---|---|
| L-032, CLT art. 74 §2 | Determina a dedução do cadastrado. `app/docs/LEIS.md:82`. |
| L-031 | Governa indenização. A ativação da flag histórica foi adiada até existir declaração com trilha. A reserva expressa incide na flag. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:38`. |
| L-031 complemento, CLT art. 71 §4 | Define montante devido e déficit batido, independentemente da flag. `app/docs/LEIS.md:80`. |
| Art. 71 | Piso zero até 240 minutos, 15 até 360 e 60 acima. O piso sozinho não prova pré-assinalação ou gozo. `app/escala/models.py:6-20`. |
| CCT PR000251, cl. 35/36/37 | Autoriza ajuste de 30 minutos, pré-anotação e tolerância de marcações de desconto/HE. Não resolve a procedência de um valor omitido. `app/docs/LEIS.md:649-651`. |
| CCT PR000573 cl. 35 e PR000687 cl. 35 | Exigem ACT para substituir marcação pela pré-assinalação. Existência do ACT aplicável [nao verificado]. `app/docs/LEIS.md:697,759`. |
| Corte do turno curto | Autoriza a duração cadastrada acima de 240 minutos, preservando os dias interrompidos até quatro horas. `app/docs/CORTES.md:719`. |
| L-099 | O sistema deve ser coerente com o cadastro que tem. Erro do dado vai ao administrador. `app/docs/LEIS.md:124`. |

A distinção entre 60 digitado e automático foi reconhecida como predicado novo para indenização, com o risco de converter o default em sentença. `app/ponto/calculador/periodo.py:315-327`. A intenção individual dos administradores sob a tela antiga permanece [nao verificado]. A lei interna autoriza calcular pelo valor cadastral existente.

### Questão 5 — consulta de exposição e procedência

1. Contar IDs distintos de tipos com `intervalo_duracao_min=60`, `intervalo_modo='duracao'`, vinculados a `EscalaColaborador.ativa=True`. Contar colaboradores distintos desses vínculos, publicando também o recorte `situacao='ativo'`. `app/escala/models.py:93-109,1007-1013`, `app/colaboradores/models.py:295-300,321-325`.
2. Para as competências 10/11/12, usar a janela de fechamento de cada empresa e o vínculo válido no dia da jornada, incluindo vínculos encerrados cuja vigência atravessa a competência. `app/folha/export.py:47-51`, `app/escala/alimentacao.py:240-298`.
3. Em leitura, apurar por fatia com a classe efetiva do motor. Contar separadamente exposição cadastral e dias efetivos com pausa duração B1 determinada, sem pares internos reconhecidos e desconto positivo de 60. Dias de até quatro horas e respostas reservadas integram contadores próprios. Agrupar por empresa, competência, tipo distinto, colaborador distinto e dia-colaborador distinto. `app/core/regua_cct.py:428-479`, `app/ponto/services/fechamento.py:167-223`, `app/ponto/juiz_batida.py:255-272,783-830`.
4. Consultar `LogAuditoria` por modelo/objeto e campos antes/depois, eventual registro de criação ou ato explícito relativo ao valor. `app/core/models.py:285-316`. O wizard salva e retorna sem registro específico de procedência do campo. `app/escala/views_wizard.py:101-126`. O histórico do vínculo registra escala, posto, âncora e folgas, sem campo de procedência da duração. `app/colaboradores/models.py:548-585`. O DNA congela modo livre e marcos, sem duração ou origem da atribuição dos minutos. `app/ponto/management/commands/gerar_celulas.py:104-132`.
5. Publicar somente “explicitamente comprovado”, “automático comprovado” e “origem indeterminada”, utilizando eventual documentação positiva. A ausência de auditoria não prova omissão. A cópia de tipo também omite a atribuição explícita da duração. `app/escala/services/cadastro_tipo.py:391-412`.

O registro histórico O235 já constatou que o valor não é nullable e que o tipo não tinha campo de criação nem trilha apta a separar vazio de 60 digitado. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`. Contagem efetiva de dezembro e procedência individual [nao verificado]. Nenhum arquivo alterado.

_4816 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
