# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 14:34** · publicado em **20/12/2026 14:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 14:34 · sessao ef1e49e9facb · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: continuar | proximo: medir o impacto e fechar a filiacao empresarial sob trava | onde: app/escala/services/cadastro_realidade.py:545

## 1. O bloqueio da m5 procede?

**SIM.** A m5 protege o cadastro da empresa, mas deixa a filiação empresarial do colaborador mudar entre duas consultas do predicado do beco. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–121`, `app/escala/services/cadastro_realidade.py:538–552`)

### Intercalação

Considere A com corte 21 e outubro pago exclusivamente por marca, B com corte 15 e novembro aberto, e C com um beco válido em 18/10.

| Passo | Pauta | Escritor cadastral |
|---|---|---|
| 1 | Trava A com `FOR NO KEY UPDATE`, relê Empresa e consulta K10 para outubro. | |
| 2 | Seleciona a célula de C enquanto ele pertence a A. Conserva PK, dia e janela. | |
| 3 | Continua segurando A. | `salvar_inteiro` trava C, altera `empresa_id` para B e confirma a transação. |
| 4 | Carrega C exclusivamente pelo PK. Recebe C pertencente a B. | |
| 5 | A tarefa do dia consulta a competência pela empresa atual de C. A janela do beco continua sendo a de A. | |
| 6 | Se o restante do predicado permanecer verdadeiro, escreve a pauta ancorada em A/outubro. | |

Travas e leituras de cada lado:

- Passos 1–2: `app/folha/export.py:599–618`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–121`, `app/escala/services/cadastro_realidade.py:538–542`.
- Passo 3: `app/colaboradores/views.py:1432`, `:1457–1464`, `app/colaboradores/services/colaborador.py:72–91`, `:152–160`.
- Passos 4–5: `app/escala/services/cadastro_realidade.py:545–560`, `app/chamados/services/tarefa_do_dia.py:608–624`.
- Passo 6: `app/escala/services/cadastro_realidade.py:579–608`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125–158`.

A trava de A protege alterações na própria linha de Empresa. A transferência modifica a linha de C e pode confirmar enquanto A permanece travada. (`app/folha/export.py:611–618`, `app/colaboradores/services/colaborador.py:84–91`, `:152–160`)

### O que sai errado?

| Objeto | Efeito |
|---|---|
| Pauta | Cabeça e filha contendo colaborador e dia atribuídos à empresa e competência indevidas. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:131–158` |
| Dinheiro | Nenhuma escrita monetária direta por esse gesto. `app/pautas/services.py:175–212` |
| Exportada | Nenhuma alteração direta do TXT. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149–160` |
| Célula | O predicado consulta a célula e suas autoridades. `app/escala/services/cadastro_realidade.py:538–608` |
| Efeito financeiro posterior por atuação do DP | [nao verificado] |

**A pauta errada permanece.** A reexecução encontra a cabeça existente pela âncora e considera o ato idempotente, inclusive quando a pauta já foi feita. A reversão explícita cancela as pautas registradas no manifesto, preservando a trilha, e pula as já feitas pelo destinatário. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:55–73`, `:140–148`, `app/pautas/services.py:303–321`)

A reprodução concorrente integral permanece [nao verificado].

## 2. Origem e classificação pelo PRINCÍPIO (7b)

**O alcance cresce com a obra.**

O laudo m4 e sua leitura comparada registram a existência anterior da pauta de folga para competências exportadas. A obra amplia essa entrada mediante K10, incluindo competências exclusivamente marcadas como pagas fora do sistema. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:108–121`, `app/folha/services/competencia_paga.py:52–68`, anexo x_3, seção 2)

Há duas situações:

- A com TXT vigente. O mecanismo é compatível com uma janela preexistente. A identidade exata dessa intercalação na main está [nao verificado].
- A somente marcada. O caminho da pauta passa a alcançar esse universo pela obra. (`app/folha/services/competencia_paga.py:64–68`)

**BLOQUEIA pelo PRINCÍPIO (7b)** por mistura silenciosa de dados e defeito no caminho da fatia com escritor cadastral de produção identificado. Mesmo uma confirmação posterior de que parte da janela existia na main manteria aplicável esse ramo do portão. (`CLAUDE.md:162–167`, `app/colaboradores/views.py:1432`, `:1461`)

## 3. QUANTO AFETA — LACO-MEDE-IMPACTO

A ocorrência depende da combinação de cinco condições.

- A competência de origem estar paga.
- Existir célula candidata ao beco.
- Ocorrer transferência empresarial no intervalo das leituras.
- O predicado continuar verdadeiro com o cadastro relido.
- Ainda existir possibilidade de escrever a pauta daquela âncora.

(`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:108–148`, `app/escala/services/cadastro_realidade.py:538–597`)

A medida somente de leitura deve percorrer as competências pela janela existente, consultar K10 e executar `dias_folga_nao_definida_sem_porta` ou o próprio comando em modo seco. (`app/ponto/janelas.py:48–72`, `app/folha/services/competencia_paga.py:23–35`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:120–150`)

| Medida por empresa e competência | Resultado disponível |
|---|---|
| Colaboradores distintos com beco nas competências pagas por TXT | [nao verificado] |
| Colaboradores distintos com beco nas competências somente marcadas | [nao verificado] |
| Pares colaborador-dia nos dois universos | [nao verificado] |
| Pautas existentes com filiação empresarial divergente | [nao verificado] |
| Transferências ocorridas durante a janela crítica | [nao verificado] |
| Minutos efetivamente afetados | [nao verificado] |

O predicado entrega colaboradores e dias. A escrita da pauta não altera minutos gravados diretamente. A medida de minutos associados aos dias exigiria consultar a lavratura existente. (`app/escala/services/cadastro_realidade.py:597–608`, `app/pautas/services.py:175–212`, `app/docs/LEIS.md:115`)

Uma contagem cadastral atual mede exposição. A incidência histórica da corrida depende de evidência temporal da transferência e da execução da pauta, indisponível neste pedido. [nao verificado]

Os números 1.134 e 620 mencionados no aval pertencem à medida prevista para a obra. A quantificação deste defeito específico continua [nao verificado]. (`app/docs/CORTES.md:636`)

O limite de redução exige menos de dez colaboradores e nenhuma exportada errada. Essa condição permanece sem prova. (`app/docs/CORTES.md:736`, `CLAUDE.md:233–238`)

## 4. Mesma classe dos bloqueios da m4?

**SIM.** A classe comum é a alimentação cadastral da decisão de escrita sem garantir sua consistência sob as travas pertinentes. (`app/docs/LEIS.md:146`)

| Laudo | Trecho determinante |
|---|---|
| m4, B1 | “O consumidor usa o zero anteriormente carregado, pula a HE e baixa o evento.” `app/chamados/reconciliador.py:1721` na m4, conforme x_2 |
| m4, B2 | “A consulta K10 e a criação da ausência continuam usando essa instância.” `app/ponto/management/commands/marcar_abandono_provisorio.py:99–105` |
| m4, B3 | “A pauta toma a trava e utiliza o corte antigo.” `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–117` na m4, conforme x_2 |
| m5, bloqueio novo | “A segunda consulta carrega C já pertencente a B. A janela conservada continua sendo a de A.” `app/escala/services/cadastro_realidade.py:545–552` |

B1 e B3 foram tratados na m5. O bloqueio novo é especialmente próximo de B2, pois ambos misturam a competência de uma empresa com a filiação atual do colaborador em outra. (`app/chamados/reconciliador.py:1722–1730`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–121`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99–105`)

O gatilho literal da PARADA 3(c) presente nesta cópia usa repetição do arquivo sem queda dos bloqueios ou repetição dos testes vermelhos. Os anexos mostram arquivos diferentes e queda de três para um bloqueio. O corte `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foi localizado nesta cópia, portanto seu teor literal está [nao verificado]. (`CLAUDE.md:212–219`, anexos x_1 e x_2) [nao verificado]

## 5. Caminho

**DECIDIDO PELA LEI L-001, L-002 e L-123 — CONTINUAR | contestável, condicionado à medida do impacto.** (`app/docs/LEIS.md:59–60`, `:146`, `app/docs/CORTES.md:736`)

A origem do defeito é identificável. Já existem a autoridade de pagamento, a autoridade da janela e as portas de trava e releitura necessárias à cura. (`app/folha/services/competencia_paga.py:23–68`, `app/ponto/janelas.py:48–72`, `app/chamados/services/trava_do_colaborador.py:103–123`)

A próxima intervenção deve fechar a classe inteira nos consumidores alcançados pela obra, incorporando o censo abaixo à junção e aos lotes restantes. O BACKLOG exige a migração integral no pouso. (`app/docs/BACKLOG.md:2546`)

**O que pesa contra continuar**

- A repetição da classe após duas curas pontuais. (`app/escala/services/cadastro_realidade.py:538–552`, `app/ponto/management/commands/marcar_abandono_provisorio.py:72–105`)
- O custo de manter a precedência de travas nas operações em lote. (`app/folha/export.py:650–665`)
- A existência de consumidores reservados para outros lotes e obras. (anexo x_4, D8, `app/docs/BACKLOG.md:2546`)
- Impacto produtivo ainda [nao verificado].

Se a medida exigida demonstrar o enquadramento abaixo do limite, a saída prevista pela lei é reduzir os casos residuais a cadastro, aviso ou lista ao DP. (`app/docs/CORTES.md:736`, `CLAUDE.md:233–238`)

## 6. Menor cura na origem

### Mudanças necessárias

1. Em `app/escala/services/cadastro_realidade.py:538–545`, conservar a empresa esperada de cada célula na primeira carga. A segunda carga deve conferir filiação e atividade. Em lote multiempresa, a comparação precisa ser por célula e empresa esperada.

2. No caminho de escrita da pauta, adquirir as travas dos colaboradores candidatos em ordem crescente, depois da trava da Empresa e antes da carga definitiva. Reutilizar `PerguntaDisputa.trava_na_ordem` e `donos_relidos_sob_a_trava`. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–121`, `app/chamados/models.py:3239`, `:3301–3306`, `app/chamados/services/trava_do_colaborador.py:103–123`)

3. Excluir os colaboradores que já tenham mudado de empresa ou deixado de estar ativos antes da aquisição. Manter as travas dos restantes até a confirmação das pautas. A guarda de precedência já existe em `app/folha/export.py:650–665`.

Filtrar somente a segunda consulta elimina a intercalação exata denunciada. Ainda seria possível transferir o colaborador após aquela consulta e antes da escrita. A trava dos donos fecha também essa variante. (`app/escala/services/cadastro_realidade.py:545–552`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121–158`)

### Quem mais lê o mesmo predicado

| Consumidor | Consequência |
|---|---|
| Pauta DP | Filiação confirmada sob trava até a escrita. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121–158` |
| Lista C11 do admin | Beneficia-se da conferência de filiação na segunda carga. Continua sendo leitura. `app/escala/services/cadastro_realidade.py:612–641`, `:1099–1105` |
| Reatar beco ao limbo | Beneficia-se da mesma conferência, mas precisa reconferir filiação e competência na fronteira de sua própria escrita. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–118` |

### RED proposto — T6d

Ampliar `PautaFolgaCadastroConcorrenteTest`, reutilizando as duas conexões e a confirmação de PIDs da testemunha existente. (`app/folha/tests/test_consumidores_competencia_paga.py:60–78`, `:584–605`)

- A, corte 21, outubro pago somente por marca.
- B, corte 15, novembro aberto.
- C em A com beco válido em 18/10, confirmado primeiro pelo predicado real.
- Intercalar o escritor cadastral **imediatamente depois da materialização das células em 538–542 e antes da carga dos colaboradores em 545**.
- Confirmar a transferência A→B na segunda conexão.
- Executar o comando real e exigir zero cabeça, zero filha e nenhum manifesto de reversão produzido nesse caso.
- Controle com B/novembro pago, exigindo a pauta na competência correta.

A asserção de ausência da pauta de A é a mordida sobre `app/escala/services/cadastro_realidade.py:545–552` e `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149–158`.

Uma segunda variante deve tentar transferir C depois de sua releitura protegida e antes da escrita da pauta, comprovando que o escritor espera a liberação da trava de C. (`app/colaboradores/services/colaborador.py:84–91`)

Execução do RED e produção integral do beco pelas portas reais [nao verificado].

## 7. Censo dos sítios ainda descobertos pela m5 e pelo brief m6

### Escritas e decisões anteriores à trava

| Sítio | Achado |
|---|---|
| **Abandono B2** | C anterior à trava determina K10 e a falta. Reservado à junção e explicitamente fora de m6. `app/ponto/management/commands/marcar_abandono_provisorio.py:42–78`, `:96–112` |
| **Pauta de folga** | Novo bloqueio confirmado. `app/escala/services/cadastro_realidade.py:538–552` |
| **Reatar beco ao limbo** | Seleciona o beco nas competências abertas e depois trava C e Chamado, reconferindo somente o pai na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–118` |
| Lavrador de HE | Seleciona competência e cadastro antes da apuração. Janela, limite e candidatos antecedem as travas de decisão e retrato. `app/ponto/management/commands/lavrar_he_pendente.py:31–38`, `app/ponto/services/he_pendente_lavrado.py:192–235`, `:268–283` |
| Revogação de recusa automática | Recebe limite e minutos externos, trava o dono e utiliza os valores recebidos. `app/ponto/portas/he.py:517–563` |
| Relavra parcial de HE | Utiliza empresa e janela recebidas antes da trava do retrato. `app/ponto/services/he_pendente_lavrado.py:286–301` |
| Cartório | Escolhe E pelo C recebido, toma E→C e relê células. Consultas posteriores utilizam a empresa da instância anterior. D8 reserva esse arquivo. `app/ponto/services/cartorio.py:1055–1113`, `:1296–1313`, `:1409–1417` |
| Encerramento humano de chamado | Consulta competência antes da trava de C na escrita de estado. D8 reserva esse arquivo. `app/chamados/models.py:180–203`, `:325–337`, `:397–416` |
| Reuso do fio | Veto anterior à aquisição da trava pela porta de escrita. D8 reserva esse arquivo. `app/chamados/services/fio.py:1339–1345`, `:1391–1414` |

Os sítios do cartório e do fio precisam entrar na conferência da junção. O próprio corte da competência paga condiciona o pouso à passagem da espinha por `chamados/models.py` e `fio.py`. (`app/docs/CORTES.md:636`, `app/docs/BACKLOG.md:2546`)

### Sítios adjacentes identificados

| Sítio | Achado |
|---|---|
| Selo de leitores de HE | Examina ativação antes da trava E e conserva a instância anterior na apuração e lavra. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–60` |
| Pauta pago versus devido | Fotografa empresa e competência antes da trava C. A conferência posterior protege o gravado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102–137`, `:163–168`, `:198–208` |
| Vigia seco da ponta pequena | Carrega empresa, limite e colaboradores antes da consulta seca. `app/ponto/management/commands/recusar_ponta_pequena.py:56–100` |
| Aplicação COL900 | Prepara a reversão pela resposta de K9 antes do ato. A m6 reconfere a escrita da célula, mas a intercalação exata da preparação permanece [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:56–89` |
| Outras guardas do fio | Memoizam empresa e veredito no escopo. Precedência das travas em todos os chamadores [nao verificado]. `app/chamados/services/fio.py:1702–1736`, `:1810–1825` |

A cobrança, a central de HE e a seleção de competências ainda apresentam leituras cadastrais sujeitas a mudanças concorrentes. São leitores ou seletores de operações posteriores. (`app/chamados/services/cobranca_folha.py:62–70`, `app/ponto/services/gestao_he.py:469–494`, `app/ponto/services/he_pendente_lavrado.py:330–346`)

O m6 declara cobertura da regeneração, edição e reversão de célula, universo de competências protegidas, exportação pela tela e fechamento em lote. A cura efetiva desses caminhos permanece [nao verificado], pois o anexo x_4 descreve construção em voo.

Exaustividade para além dos consumidores localizados [nao verificado].

## 8. FILAS 8, 9 e 10

| Fila | Obrigatória antes do pouso? | [nao verificado]
|---|---|
| **8 — aquisição tardia de Empresa** | Permanece em fila pela evidência disponível. A porta admite inversão sob atomic ancestral, mas os chamadores de produção identificados chegam pelo consumidor ordinário ou efeito pós-commit. Chamador produtivo com C previamente travado [nao verificado]. `app/ponto/services/fechamento.py:2261–2343`, `app/chamados/management/commands/consumir_eventos_celula.py:17–31` |
| **9 — espera de empresas com limite zero** | Obrigatória a conferência da regressão antes do pouso. A aquisição adicional é comprovada e necessária à cura de B1. A degradação efetiva da drenagem permanece [nao verificado]. Os contadores existentes permitem medir pendentes, idade e mortos. `app/chamados/reconciliador.py:1544–1576`, `:1696`, `:1725`, `:1749`, `app/chamados/management/commands/consumir_eventos_celula.py:32–38` |
| **10 — dublês residuais** | **Sim, quanto aos resíduos comprovadamente órfãos da volta.** O PRINCÍPIO determina sua retirada no mesmo marco. Preservar as asserções e os dublês que ainda tenham uso. `CLAUDE.md:168`, `app/chamados/tests/test_os6_relogio_memoria.py:749–750`, `app/ponto/tests/test_e4b_c5_sem_banco.py:243–248`, `app/ponto/tests/test_os6_turno_aberto_saida.py:468`, `:520` |

Caso a junção introduza um chamador real que concretize a FILA 8, ela passa ao portão de bloqueio. A FILA 9 exige a mesma classificação se for demonstrada regressão de drenagem. (`CLAUDE.md:162–174`)

**Conclusão:** manter o bloqueio da m5, medir o alcance, fechar a filiação empresarial na origem e levar os demais sítios da classe à certificação da obra inteira. (`CLAUDE.md:162–174`, `app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:2546`)

Leitura exclusivamente estática, sem alterações de arquivos. Hash independente, execução dos testes e impacto em produção [nao verificado]. Um dos explorers excedeu a janela de 120 linhas numa leitura de `app/escala/services/cadastro_realidade.py:492–642`, sem justificativa prévia, em desacordo com a dieta solicitada.

## 20/12 14:32 · sessao be8a20b52521 · - · - · origem=Ronald (tmux)

Censo da m5, além do bloqueio de pauta e dos três sítios de célula, exportação e fechamento em lote previstos na m6:

| Sítio | Situação |
|---|---|
| Abandono provisório | B2 continua aberto. Candidato materializado antes da trava de E, K10 consultado pela filiação antiga e falta gravada por C. `app/ponto/management/commands/marcar_abandono_provisorio.py:42–78,96–112`. |
| Lavrador de HE | Seleciona competências e cadastro antes das travas, conserva janela e limite durante revisão e publicação. `app/ponto/management/commands/lavrar_he_pendente.py:31–38`, `app/ponto/services/he_pendente_lavrado.py:192–235,268–283`. |
| Revogação automática de HE | A porta recebe minutos e limite anteriores à trava de C. Pode revogar decisão indevidamente e encaminhar recálculo financeiro. `app/ponto/portas/he.py:151–167,517–563`. |
| Relavra parcial de HE | Usa empresa e janela anteriores à trava do retrato. `app/ponto/services/he_pendente_lavrado.py:286–301`. |
| Selo de leitores | Usa ativação e cadastro anteriores à trava E, depois carrega colaboradores por PK sem conferir a filiação. Pode relavrar retrato de outra empresa. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–60`. |
| Cartório | Trava E escolhida pelo C antigo, trava C e relê células, mas conserva C na decisão K9 e K6. D1 da m6 estende indiretamente K10 ao K9 sem fechar a janela. `app/ponto/services/cartorio.py:1055–1113,1296–1313,1409–1417`. |
| Encerramento humano | A decisão sobre competência das ancoradas antecede a trava C do escritor. `app/chamados/models.py:180–203,231,325–337,397–416`. |
| Re-chaveamento pelo reuso | Veto de competência pela empresa anterior à trava C. A porta relê a pergunta sem repetir o veto. `app/chamados/services/fio.py:1339–1345,1403–1414`. |

Sítios adjacentes:

- Pauta pago versus devido, cuja âncora e filiação antecedem a trava C. O hash protege os valores gravados. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102–137,163–168,198–208`.
- Preparo de reversão pelo comando COL900 consulta K9 antes da escrita. Intercalação completa com `apesar_da_lavra` [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:56–89`.
- A costura já relê C sob trava, mas consulta competência sem aquisição demonstrada de E. `app/chamados/services/fio.py:1023–1058`.
- As guardas por escopo de escrita e coletor memoizam empresa e veredito. Travas de cada abridor [nao verificado]. `app/chamados/services/fio.py:1702–1736,1810–1825`.

Leitores com efeito de consulta e contagem, incluindo cobrança, central HE, seleção de competências e vigia seco, também podem observar cadastros de instantes distintos. `app/chamados/services/cobranca_folha.py:62–70`, `app/ponto/services/gestao_he.py:469–494`, `app/ponto/services/he_pendente_lavrado.py:330–346`, `app/ponto/management/commands/recusar_ponta_pequena.py:56–100`.

O `reatar_beco_folga_ao_limbo` foi solicitado posteriormente ao esgotamento dos 24 comandos delegados. Seu sítio e guarda estão [nao verificado] nesta leitura.

Nenhuma escrita executada.

## 20/12 14:32 · sessao eee732c82cdd · - · - · origem=Ronald (tmux)

- **Fila 8 — permanece em fila.** A porta composta permite aquisição tardia da Empresa e conserva travas sob atomic ancestral. Os chamadores produtivos identificados entram pelo cron ou pelo efeito pós-commit. Chamador produtivo com ordem invertida [nao verificado]. `app/ponto/services/fechamento.py:2261–2343`, `app/folha/export.py:599–618`, `app/chamados/management/commands/consumir_eventos_celula.py:17–31`. A E4B trata o efeito mensal diretamente, sem chamar a porta composta. `app/chamados/services/foto_e4b.py:75–80`.

- **Fila 9 — permanece em fila, condicionada à certificação.** Existe ampliação comprovada da espera por travas. A degradação efetiva da drenagem está [nao verificado]. Retirar a aquisição reabriria B1. Os indicadores existentes são pendentes, idade do mais velho e mortos. `app/chamados/reconciliador.py:1544–1576`, `:1696`, `:1725`, `:1749`, `app/chamados/management/commands/consumir_eventos_celula.py:32–38`. Dúvida sobre regressão bloqueia pelo `CLAUDE.md:162–167`.

- **Fila 10 — retirar os resíduos comprovadamente órfãos no mesmo marco.** A obrigação decorre de `CLAUDE.md:168`. A L-111 trata especificamente de funções sem chamador produtivo (`app/docs/LEIS.md:139`). Os dublês residuais merecem limpeza sem enfraquecer as testemunhas. `app/chamados/tests/test_os6_relogio_memoria.py:749–750`, `app/ponto/tests/test_e4b_c5_sem_banco.py:243–248`, `app/ponto/tests/test_os6_turno_aberto_saida.py:468`, `:520`. Bloqueio funcional independente por esses dublês [nao verificado].

Leitura estática, sem alteração de arquivos.

## 20/12 14:32 · sessao 29a6afb6f078 · - · - · origem=Ronald (tmux)

**22 comandos.** A leitura confirmou a intercalação da pauta e seus efeitos em `app/escala/services/cadastro_realidade.py:538–608` e `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101–160`.

O consumidor adicional é `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–118`. Ele seleciona o beco nas competências abertas, monta as perguntas por pai e depois trava Colaborador e Chamado, reconferindo somente o pai na fila. A filiação empresarial e a competência previamente selecionadas permanecem sem reconferência nesse trecho.

Aferir o universo afetado exige contar colaboradores distintos e pares colaborador-dia retornados pelo predicado real por empresa, competência e fonte de pagamento. A incidência histórica da intercalação permanece [nao verificado].

Ressalva da dieta de leitura, a janela `cadastro_realidade.py:492–642` excedeu inadvertidamente 120 linhas. Nenhuma janela foi relida e nenhum arquivo foi alterado.

## 20/12 14:31 · sessao ec67c0276b0d · REABRIR-QUESTIONARIO-DESTRUTIVO · leitura · origem=Code

RESUMO: continuar | proximo: rq6 fora da cj4, corrigir a seleção composta e congelar o arquivo de testes inteiro | onde: app/chamados/juizes.py:1965

**DECIDIDO PELA LEI CLAUDE.md:162-169 e app/docs/LEIS.md:153 — continuar | contestável.**

Os dois bloqueios se confirmam. O primeiro conserva um defeito anterior no caminho de produção da fatia. O segundo constitui uma regressão introduzida pela rq5. Ambos admitem cura localizada, pelas autoridades existentes.

## 1. B1 da rq5 — seleção de resposta pela coluna

**CONFIRMADO.**

Reconstrução do contraexemplo por leitura:

1. A supervisão reabre a pergunta A em T2 pela porta `reabrir_disputa_supervisao`. O escritor registra a REABERTURA e limpa a resposta. `app/chamados/views.py:1477-1479`, `app/chamados/services/disputa_emissao.py:1871-1892`.
2. Com o relógio do servidor recuado para T1, o colaborador responde pela API normal. O escritor grava texto, instante T1 e ato RESPOSTA. `app/api/views.py:2576-2585`, `app/chamados/services/disputa_emissao.py:1700-1740`.
3. A redução cronológica processa a RESPOSTA T1 antes da REABERTURA T2. Resultado: coluna respondida, composta pendente. O auxiliar do teste existente exercita precisamente essa divergência. `app/chamados/models.py:5064-5075`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87-99`.
4. A emissão permite agregar outra pergunta B, de outro dia, à disputa aberta. B recebe resposta vigente e fica aguardando validação. `app/chamados/services/disputa_emissao.py:1244-1246`, `app/chamados/services/disputa_emissao.py:1290-1307`, `app/chamados/models.py:2132-2136`.
5. A competência de A é trancada pela aprovação do fechamento. O C6 considera A morta pela leitura da tranca, preservando suas colunas. `app/ponto/views.py:1390`, `app/ponto/services/fechamento.py:1779-1799`, `app/chamados/juizes.py:1605-1606`, `app/chamados/services/competencia_trancada.py:131-152`.
6. B impede o fechamento da disputa. A está pendente morta e B está respondida. Logo, `pendentes_a_cobrar` devolve zero. `app/chamados/models.py:2132-2146`, `app/chamados/services/acoes_disputa.py:114-118`.
7. O seletor de corrigíveis consulta `q_respondida_com_texto`, que lê a coluna. A entra indevidamente porque tem instante e texto gravados e ausência de materialização. B também entra. `app/chamados/juizes.py:1694-1698`, `app/chamados/juizes.py:1777-1782`, `app/chamados/juizes.py:1962-1968`.
8. O anúncio oferece duas retiradas e o POST aceita duas. O escritor fotografa novamente A e limpa as duas perguntas. A cerca de competência não veta essa escrita fora de ato cercado. `app/chamados/templatetags/chamados_tags.py:270-275`, `app/chamados/views.py:1473-1479`, `app/chamados/services/disputa_emissao.py:1871-1892`, `app/chamados/services/fio.py:1717-1735`.

O efeito indevido é a inclusão de A numa operação de retirada de respostas vigentes, com nova escrita e nova fotografia sobre uma pergunta que a autoridade composta já considera pendente. `app/chamados/models.py:5066-5075`, `app/chamados/juizes.py:1965`.

**Execução integral do cenário e efeito financeiro efetivo:** [nao verificado].

### Nasce ou cresce com a obra?

O seletor já existia na rq3. O delta fornecido altera a seleção das pendentes, deixando o seletor de retiradas intacto. A rq5 elimina o contraexemplo anterior com pendente viva e conserva o residual com pendente morta. `app/chamados/services/acoes_disputa.py:105-133`, `app/chamados/juizes.py:1962-1968`, x_3, trecho de `acoes_disputa.py`.

O laudo anterior também descreve a retirada pela coluna no gesto histórico de Reabrir. A equivalência com a main atual, conferida diretamente em sua árvore, está [nao verificado].

**Enquadramento no PRINCÍPIO (7b):**

| Critério | Veredito |
|---|---|
| Dinheiro errado | [nao verificado] |
| Competência exportada alterada | [nao verificado] |
| Corrupção ou mistura silenciosa | Efeito sobre a trilha confirmado por leitura. Corrupção financeira [nao verificado]. `app/chamados/services/disputa_emissao.py:1871-1892` |
| Irreversibilidade | [nao verificado]. Há fotografia da resposta anterior. `app/chamados/services/disputa_emissao.py:1872-1875` |
| Regressão da rq5 | O defeito do seletor é anterior. `app/chamados/juizes.py:1965` |
| Bug no caminho da fatia | **Sim.** O POST passa diretamente pelo seletor defeituoso. `app/chamados/services/acoes_disputa.py:133-148`, `app/chamados/views.py:1473-1479` |

O último critério sustenta o bloqueio mesmo diante da anterioridade do seletor. `CLAUDE.md:162-167`, `CLAUDE.md:23-24`.

## 2. B2 da rq5 — falsa baixa do relógio solto

**CONFIRMADO.**

1. A rq3 mantinha `test_recobrar_questionario.py` na lista de relógio solto. A rq5 retirou sua entrada. x_3, trecho de `app/core/tests/testes_sem_relogio.txt:124`.
2. O `setUp` ainda lê `timezone.now()` e `timezone.localdate()` reais. Outros métodos também leem o relógio real. Há oito sítios explícitos fora do congelamento local. `app/chamados/tests/test_recobrar_questionario.py:63,70,98,112,181,191,209-210`.
3. O novo congelamento começa somente dentro do auxiliar dos casos FCM, após a própria leitura de `agora`. `app/chamados/tests/test_recobrar_questionario.py:112-134`.
4. O selo considera o arquivo inteiro congelado assim que encontra `freeze_time`, inclusive no import. `app/core/tests/test_selo_teste_sem_relogio.py:28-35`.
5. O arquivo desaparece do contador, embora o débito permaneça. Essa deficiência do selo já possui registro próprio no BACKLOG. `app/core/tests/test_selo_teste_sem_relogio.py:67-74`, `app/docs/BACKLOG.md:2298`.

A produção do estado ocorre pela alteração dos testes e da lista. Uma porta de aplicação que produza esse defeito em dados de colaboradores está [nao verificado]. [nao verificado]

**Enquadramento:** regressão da volta na cobertura e na contabilização do débito. A falsa baixa nasce na rq5, enquanto o relógio solto e a deficiência do selo são anteriores. Bloqueia pelo `CLAUDE.md:163-164`.

## 3. QUANTO AFETA — medida fornecida

| Estado medido | Quantidade | Colaboradores | Dias |
|---|---:|---:|---:|
| Universo de disputas abertas | 38.665 perguntas, 521 disputas | [nao verificado] | [nao verificado] |
| Divergência booleana ato × coluna | 0 perguntas | 0 | 0 no estado medido |
| Disputas mistas | 311 disputas | Pelo menos 18 | [nao verificado] |
| B3 da rq3, validada sem materialização com irmã pendente viva | 45 perguntas, 18 disputas | 18 | [nao verificado] |

Fonte da fotografia fornecida: `mede.py:10-28`.

**B1 da rq5:** zero ocorrências na fotografia, pois o contraexemplo exige divergência booleana, inexistente no universo medido. `mede.py:14-19`.

**B2 da rq5:** o defeito reside na suíte. Quantidade de colaboradores e dias prejudicados em produção está [nao verificado]. [nao verificado]

As 45 perguntas pertencem ao B3 da rq3. O dado demonstra o estado das perguntas, sem demonstrar perda de respostas, retirada efetiva ou dinheiro alterado. `mede.py:21-28`.

### Contagem somente de leitura que falta

No universo das disputas abertas, medir:

- As respostas selecionadas por `perguntas_corrigiveis` quando `pendentes_a_cobrar` devolve zero, confrontando-as com `pergunta_respondida(DecisaoPergunta.composta(p))`. Contar colaboradores distintos, perguntas e pares colaborador/dia de turno. `app/chamados/services/acoes_disputa.py:105-133`, `app/chamados/juizes.py:1092-1112`, `app/chamados/juizes.py:1962-1968`.
- As disputas mistas pelo universo efetivamente alcançável pelo Reabrir, contando colaboradores e dias das respostas cuja retirada a obra evita. `app/chamados/services/fio.py:121-134`, `app/chamados/services/acoes_disputa.py:129-148`.
- Distribuir o resultado por competência e verificar os efeitos em minutos e competências exportadas pelas autoridades existentes. `app/docs/CORTES.md:736`.

A ENTRADA-DE-OBRA determina que, abaixo de dez colaboradores e sem dinheiro errado já exportado, a saída é cadastro, lista ao DP ou aviso. O LACO-MEDE-IMPACTO estende expressamente essa peneira à decisão de laço. `CLAUDE.md:233-239`, `app/docs/CORTES.md:736`.

A obra principal possui registro de 198 pessoas e a fotografia fornecida demonstra pelo menos 18 colaboradores em disputas mistas. Há fundamento para conservar seu escopo principal. `app/docs/BACKLOG.md:3331`, `mede.py:21-28`.

## 4. Comparação das classes rq3 × rq5

| Bloqueio rq5 | Correspondência rq3 | Mesma classe? |
|---|---|---|
| B1 — seleção pela coluna | B2, seção 10: “O ramo em memória usa o instante composto. O SQL usa o instante da coluna.” A rq5, seção 4, encontra essa divergência na seleção de retirada. | **Sim**, derivação divergente do insumo do C21. `app/chamados/services/acoes_disputa.py:116-133`, `app/chamados/juizes.py:1965` |
| B2 — falsa baixa do relógio | B1, seção 5: “seu verde não cobre o primeiro contraexemplo”. A rq5, seção 9, afirma que o selo considera o arquivo inteiro curado pela expressão `freeze_time`. | **Sim**, na classe geral selo sem mordida. São defeitos em selos distintos. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100-126`, `app/core/tests/test_selo_teste_sem_relogio.py:28-35` |

Os quatro bloqueios anteriores tiveram estes destinos:

- **B1:** contrato de deploy corrigido. `app/chamados/templatetags/chamados_tags.py:263-278`.
- **B2:** cobrança unificada pela composta. Persiste a seleção de retirada pela coluna. `app/chamados/services/acoes_disputa.py:114-133`.
- **B3:** precedência da cobrança sustentada pelo aval de 20/10. `app/docs/BACKLOG.md:3331`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:287-311`.
- **B4:** retorno do FCM utilizado na nota, auditoria e mensagem da recobrança. `app/chamados/services/disputa_emissao.py:2015-2040`, `app/chamados/views.py:1483-1491`.

**Ressalva sobre o disparo do laço:** o CLAUDE.md disponível utiliza coincidência do arquivo do `onde:` e contagem sem redução, ou repetição de testes vermelhos da inteira. Nos dois laudos fornecidos, o arquivo mudou e os bloqueios caíram de quatro para dois. `CLAUDE.md:214-218`, resumos de x_1 e x_2. [nao verificado]

O corte específico **ENTRADA-E-LACO-POR-CLASSE-1912-1600** não foi localizado pelo identificador na cópia disponível. Seu teor está [nao verificado]. A comparação por classe acima permanece sustentada pelos laudos e pelo código.

## 5. Decisão de escopo e pouso [nao verificado]

**CONTINUAR, com rq6 limitada aos dois bloqueios.**

A obra tem uma finalidade expressamente autorizada: preservar as respostas e cobrar somente o que falta, com trilha. `app/docs/BACKLOG.md:3331`.

A origem do primeiro defeito está identificada num seletor compartilhado. A do segundo está delimitada a um arquivo de testes. A cura cabe no C21, na composta, no escritor e no mecanismo de relógio existentes. `app/chamados/juizes.py:1962-1968`, `app/chamados/models.py:5150-5163`, `app/chamados/tests/test_recobrar_questionario.py:36-38`.

**A rq5 deve sair da cj4.** O PRINCÍPIO impede o pouso com os bloqueios demonstrados. As três outras obras podem seguir conforme suas dependências e os portões aplicáveis à árvore sem a rq5. `CLAUDE.md:162-174`. [nao verificado]

Pesam a favor da preservação da rq5 como base da próxima volta os três contraexemplos anteriores corrigidos, o alcance da obra principal e a existência de uma cura localizada. `app/chamados/services/acoes_disputa.py:114-118`, `app/chamados/services/disputa_emissao.py:2015-2040`, `app/chamados/templatetags/chamados_tags.py:263-278`, `app/docs/BACKLOG.md:3331`.

A inteira verde da cj4 e a condição das três obras restantes foram informadas no pedido. A execução independente e as dependências entre seus diffs estão [nao verificado]. [nao verificado]

## 6. Menor cura na origem e RED necessário

### B1 — seleção composta

| Sítio | Mudança mínima |
|---|---|
| `app/chamados/juizes.py:1962-1968` | O seletor canônico deve aplicar C21 à composta, com prefetch de decisões. Pode aproveitar `q_texto_da_resposta` como pré-filtro pelo texto. Preservar o retorno queryset e os vetos existentes. |
| `app/chamados/views.py:1492-1497` | Corrigir também a contagem residual de perguntas sem resposta pela composta, para que A, quando isolada e morta, produza a recusa correta. |

A composta corrente utiliza texto da coluna e instante do ato. `app/chamados/models.py:5156-5163`. O pré-filtro pelo texto já existe para essa finalidade. `app/chamados/juizes.py:1785-1788`.

**RED proposto:** estender o cenário de `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87-99,264-285`:

1. Produzir A pela sequência T2/T1.
2. Acrescentar B de competência aberta e respondê-la pela API.
3. Trancar a competência de A pela porta existente.
4. Confirmar A morta, B vigente e disputa aberta.
5. Exigir que modal e detalhe anunciem uma retirada.
6. Fazer POST e comparar a fotografia completa de A antes e depois.
7. Confirmar somente a retirada de B.

Na rq5 a asserção da quantidade encontra dois candidatos pelo seletor atual. A execução do RED está [nao verificado]. `app/chamados/juizes.py:1965-1968`.

Exigir também o cenário com nenhuma resposta vigente corrigível, verificando a recusa adequada. `app/chamados/views.py:1492-1497`.

### B2 — relógio

Congelar `RecobrarQuestionarioTest` por inteiro, incluindo preparação da fixture e todos os métodos. Existe precedente funcional de congelamento de classe em `app/chamados/tests/_fixture_rota_b.py:18-20` e `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:21`.

**RED proposto:** no teste de renovação de prazo, exigir que a fixture tenha o prazo vencido correspondente ao instante fixo escolhido para a classe, que o teste esteja nesse instante e que o POST grave exatamente esse instante mais vinte minutos. A rq5 ainda depende do relógio real. `app/chamados/tests/test_recobrar_questionario.py:55-70,92-98`.

Execução do RED [nao verificado].

A baixa torna-se verdadeira quando a classe inteira estiver congelada. A deficiência geral do varredor conserva seu registro próprio em `app/docs/BACKLOG.md:2298`.

### Outros leitores da classe

O seletor de retirada alcança também a porta do colaborador, inclusive sua releitura sob trava. `app/chamados/models.py:2769-2783,2808-2813`. As portas HTML e API delegam a ela. `app/chamados/views.py:1375`, `app/api/views.py:2649`.

Os demais sítios localizados que ainda selecionam pelo instante da coluna são:

| Leitor | Local |
|---|---|
| Fila de respondidas a validar | `app/chamados/juizes.py:1971-1976` |
| Consumidores dessa fila, validação em lote e mensageria | `app/chamados/services/validacao.py:1392`, `app/api/views_mensageria.py:554` |
| Universo de ressuscitação | `app/chamados/models.py:1597-1609` |
| Pré-filtro SQL de vitalidade | `app/chamados/models.py:4260-4279` |
| Universo das prontas para materialização | `app/chamados/services/materializacao.py:2374-2384` |
| Métrica de respostas posteriores à cobrança | `app/chamados/services/verbos.py:343-358` |
| Crédito de perguntas no raio-X, ramo sem confirmação de vitalidade | `app/chamados/services/raiox.py:152-164` |
| Perguntas mudas com resposta no fio | `app/chamados/canal.py:65-69` |
| Auditoria I21 e C2 | `app/chamados/management/commands/auditar_invariantes_chamados.py:1604-1617,1633-1638` |
| Comando BUG PAR 103 | `app/chamados/management/commands/bug_par_103.py:73` |
| Reconciliação de órfãs | `app/ponto/management/commands/reconciliar_grade.py:459-461` |

Há ainda leitores intencionais da integridade da própria projeção, dos marcos de escrita e do passivo, em `app/chamados/services/vigia_fio.py:790-803`, `app/chamados/veredito_lavrado.py:206-208`, `app/chamados/management/commands/curar_perguntas_em_limbo.py:47,71` e `app/chamados/management/commands/estoque_l130_instante_sem_texto.py:37,97`.

A existência desses sítios está confirmada. A reprodução de um defeito por cada uma dessas portas está [nao verificado]. O PRINCÍPIO destina achados fora do marco ao ESMERIL. `CLAUDE.md:168-170`.

## 7. F1 a F5 — obrigatoriedade antes do pouso [nao verificado]

| Item | Decisão | Fundamento |
|---|---|---|
| F1 | Fila | A operação sem efeito recebe recusa. `app/chamados/views.py:1492-1497` |
| F2 | Fila | O escritor veta o desligado. Produtor residual pela porta normal [nao verificado]. `app/chamados/services/disputa_emissao.py:1850-1855`, `app/colaboradores/services/desligamento.py:230-250` |
| F3 | Fila | O contrato vigente compara disputa e quantidade. A identidade individual permanece fora desse contrato. `app/chamados/views.py:1470-1478` |
| F4 | Fila, com ampliação da janela registrada | O push foi antecipado em relação à gravação do prazo. A falha concreta que demonstraria uma regressão consumada está [nao verificado]. `app/chamados/services/disputa_emissao.py:2015-2028`, x_3 |
| F5 | Fila | Defeito anterior no ramo de reabertura integral. O trecho alterado pela rq5 é o da recobrança. `app/chamados/views.py:1483-1491,1505-1521` |

Com a prova fornecida, **nenhum dos cinco constitui bloqueio independente adicional**. F4 merece especial atenção pela alteração comprovada da ordem das operações. Se houver reprodução da nova falha pela porta de produção, o PRINCÍPIO exige sua cura antes do pouso. `CLAUDE.md:163-167`. [nao verificado]

**Fecho:** a rq6 tem dois bloqueios delimitados. O saldo fora do marco permanece sujeito ao destino previsto no PRINCÍPIO e na L-099. `CLAUDE.md:168-170`, `app/docs/LEIS.md:124`.

Verificação efetuada somente por leitura da cópia e dos anexos fornecidos. Execuções independentes, identidade Git da main e medidas adicionais de produção estão [nao verificado].

## 20/12 14:31 · sessao 05dfd11db605 · O38 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a contagem do inline por pergunta e a repeticao dos avisos | onde: app/chamados/views_cobrar.py:230

Os três contraexemplos originais da dz2 foram tratados. Restam dois defeitos demonstráveis no inline, envolvendo a validação conjunta do par de intervalo e a apresentação de recusas repetidas. `app/chamados/services/validacao.py:883`, `app/chamados/views_cobrar.py:230`, `app/templates/chamados/partials/_lista_chamados.html:174`.

## 1. Bloqueios encontrados

### B1 — BLOQUEIA — O inline deixa de contar uma metade do intervalo validada

Contraexemplo pela porta real.

1. O emissor produz duas perguntas do intervalo, uma de saída e outra de volta. Ambas estão respondidas e aguardando validação. `app/chamados/services/disputa_emissao.py:1289`.
2. O inline seleciona as duas. `app/chamados/views_cobrar.py:179`.
3. Ao validar a primeira, `_validar_o_par` carimba também a validação da irmã e materializa ambas. `app/chamados/services/validacao.py:684`.
4. O inline incrementa `validadas` uma vez. Na segunda iteração, a irmã já deixou de ser viva e o `continue` impede sua contagem. `app/chamados/views_cobrar.py:230`, `app/chamados/views_cobrar.py:235`, `app/chamados/juizes.py:1605`.

**Resultado:** duas perguntas validadas, duas batidas, JSON com `validadas=1` e `pendentes=0`. O teste existente do par comprova os dois carimbos e as duas batidas pela porta de validação. `app/chamados/tests/test_bug_par_projetado.py:108`, `app/chamados/tests/test_bug_par_projetado.py:138`.

Há também um contraexemplo de contagem duplicada entre momentos diferentes. Uma pergunta de posto cuja validação ficou é contabilizada. Enquanto outra pergunta respondida mantém a disputa aberta, a supervisão reabre o questionário e o colaborador responde novamente à primeira. A contagem final pode incluir essa mesma PK em `validadas`, `nao_gravados` e `pendentes`. A contagem acumulada e a recontagem final ocorrem em momentos distintos, fora de uma trava comum. `app/chamados/views_cobrar.py:221`, `app/chamados/views_cobrar.py:234`, `app/chamados/views_cobrar.py:242`, `app/chamados/views.py:1467`, `app/chamados/services/disputa_emissao.py:1704`.

Ocorrência concreta dessas sequências em produção [nao verificado].

### B2 — BLOQUEIA — A mesma irmã recusada pode aparecer duas vezes no aviso

Contraexemplo com três perguntas na mesma disputa.

- A, declaração de hora que grava.
- B, escolha respondida que será aceita.
- C, irmã anteriormente validada cuja competência aprovada recusa o plantio.

A agregação de motivos e a produção dos tipos envolvidos existem. `app/chamados/services/disputa_emissao.py:580`, `app/chamados/catalogo/perguntas.py:55`, `app/chamados/catalogo/perguntas.py:83`.

Ao validar A, o materializador tenta C e devolve sua recusa. Ao validar B, tenta novamente C, que continua validada e sem materialização. A casca concatena o resultado próprio com o aviso da irmã em cada chamada. `app/chamados/services/materializacao.py:2401`, `app/chamados/services/materializacao.py:2518`, `app/chamados/services/acoes_disputa.py:52`.

A tela recebe duas frases com prefixos diferentes e o mesmo aviso de C. O `Set` deduplica as frases inteiras. Portanto, conserva os dois avisos e repete o motivo de C. Isso descumpre a deduplicação exigida em D3. `app/chamados/views_cobrar.py:240`, `app/templates/chamados/partials/_lista_chamados.html:174`.

## 2. Os três bloqueios da dz2

| Bloqueio anterior | Conferência na origem |
|---|---|
| B1 — Reabertura durante o plantio | **Curado no contraexemplo original.** Ausência de desfecho e validação composta vazia devolvem `ok=False`, `reaberta`, sem registrar `val_perg_disp`. `app/chamados/services/validacao.py:883–913`. |
| B2 — Âncora validada contada como pendente | **Curado no contraexemplo original.** O inline conta a validação vigente e recalcula as pendências pelo C6 e L-130. Restam os casos do novo B1. `app/chamados/views_cobrar.py:234–244`. |
| B3 — Aviso da irmã desaparece quando `ok=True` | **Curado no contraexemplo original.** O JavaScript apresenta os avisos e motivos também no sucesso. Resta a repetição demonstrada no novo B2. `app/templates/chamados/partials/_lista_chamados.html:168–177`. |

## 3. `validar_pergunta` e a testemunha do desfecho

| Situação | Resultado pelo código |
|---|---|
| Reaberta no meio | `ok=False`, `reaberta`, `recusada`. A saída precede a trilha de validação. `app/chamados/services/validacao.py:888–913`. |
| Resolvida por outro ato | A releitura encontra `materializada_em` preenchido. Devolve `ja_materializada` e informa que outro ato resolveu a pergunta. `app/chamados/services/validacao.py:892`, `app/chamados/services/validacao.py:957–961`. |
| Validada, sem plantio e com erros apenas das irmãs | `ok=True`, `sem_plantio`, frase informando validação sem materialização. Os erros das irmãs permanecem separados. `app/chamados/services/validacao.py:918–964`. |
| Validação devolvida | `ok=False`, `nao_gravou`, `recusada`, `devolvida=True`. Conserva o motivo da própria pergunta. `app/chamados/services/validacao.py:893–897`, `app/chamados/services/validacao.py:928–932`. |
| Par do intervalo | O savepoint exige ambos os carimbos. Só depois agrega os desfechos. Havendo criação nas duas metades, a frase identifica o par. `app/chamados/services/validacao.py:683–706`, `app/chamados/services/validacao.py:949–953`. |
| Disputa fechada no meio | O S144 consulta o juiz do lastro e pode carimbar a pergunta. O retorno da validação distingue esse carimbo relido do plantio próprio. A porta de fechamento também reconfere a disputa sob trava. `app/chamados/signals.py:160–181`, `app/chamados/services/materializacao.py:2578`, `app/chamados/services/validacao.py:883–892`, `app/chamados/models.py:2322–2330`. |

A escolha de posto `posto_dropdown` conserva a validação, recebe `ok=False`, `estado='nao_gravou'` e `desfecho='recusada'`. O materializador não possui ramo de plantio para esse tipo e o catálogo traduz a causa como `NAO_GERA_BATIDA`. `app/chamados/services/materializacao.py:2204–2226`, `app/chamados/catalogo/recusa.py:59`, `app/chamados/tests/test_validar_diz_o_desfecho.py:525–528`.

A casca do detalhe e do fio apresenta essa recusa traduzida. O inline conta a validação composta que efetivamente ficou. A classificação do lote trata `posto_dropdown` separadamente. `app/chamados/services/acoes_disputa.py:47`, `app/chamados/views_cobrar.py:234`, `app/chamados/services/validacao.py:1375`.

Os dois significados de `ok` continuam existindo no contrato entre o serviço e o inline. A correção elimina a dependência daquela ambiguidade para contar uma pergunta individual. `app/chamados/services/validacao.py:933`, `app/chamados/views_cobrar.py:243`.

## 4. Contrato de `Resultado` e retornos positivos

| Ramo | Retorno positivo |
|---|---|
| `hora`, criação | `{p.pk: 'batida_criada'}`, somado aos desfechos das irmãs eventualmente gravadas. `app/chamados/services/materializacao.py:1692`, `app/chamados/services/materializacao.py:1778–1779`. |
| `hora`, reaproveitamento | Mesmo mapa, com `p.pk: 'batida_reaproveitada'`. `app/chamados/services/materializacao.py:1735`, `app/chamados/services/materializacao.py:1778–1779`. |
| `data_hora` | Mapa unitário de criação ou reaproveitamento pela marca emitida pelo escritor. `app/chamados/services/materializacao.py:1867`. |
| `escolha`, inclusive `declara_falta` | `{p.pk: 'resolvida_sem_batida'}`. `app/chamados/services/materializacao.py:1887–1890`. |

Todos os retornos positivos dos três ramos satisfazem a exigência nova da PK principal. A unidade verifica o mapa dentro do `atomic` e só retorna `Resultado(True, _batida_ok)` depois do carimbo bem-sucedido. A recusa sempre possui o mapa unitário correspondente. `app/chamados/services/materializacao.py:2138`, `app/chamados/services/materializacao.py:2227`, `app/chamados/services/materializacao.py:2258–2296`.

Os quatro consumidores do atributo o leem diretamente. O passivo conserva o consumo booleano. `app/chamados/services/materializacao.py:1993`, `app/chamados/services/materializacao.py:2519`, `app/chamados/services/validacao.py:706`, `app/chamados/services/validacao.py:858`, `app/chamados/services/passivo_validado.py:633`.

Pelo censo dos ramos, não encontrei retorno positivo legítimo que passe a provocar rollback pela exigência nova. Execução independente [nao verificado].

A transferência prematura do aviso de reuso, F2 da dz2, foi corrigida. O `finally` exige materialização bem-sucedida e o desfecho próprio de reaproveitamento. `app/chamados/services/materializacao.py:2282–2286`.

### FILA N1 — A frase da reprovação ainda presume criação

O RED de reuso força a reprovação de uma batida preexistente e confirma que ela permanece no espelho. Entretanto, `_causa_da_recusa` afirma que a batida criada foi desfeita no rollback, independentemente do desfecho de criação ou reaproveitamento. `app/chamados/tests/test_validar_diz_o_desfecho.py:383–402`, `app/chamados/services/materializacao.py:609`.

Reprodução com o juiz real, nas condições exatas desse RED [nao verificado].

## 5. Inline, releitura e selo

- Cada iteração selecionada incrementa `validadas` no máximo uma vez e acrescenta no máximo um registro próprio a `nao_gravados`. O par validado indiretamente escapa dessa contagem, conforme B1. `app/chamados/views_cobrar.py:212–239`.
- `pendentes` usa o mesmo C6, o mesmo juiz de resposta e a mesma disputa da seleção inicial. A eleição do cartão é repetida antes de cada ação, enquanto a recontagem final conserva o objeto `d` original. `app/chamados/views_cobrar.py:179`, `app/chamados/views_cobrar.py:229`, `app/chamados/views_cobrar.py:242`.
- A casca que devolve `None` por `AtoDoPlantioMudou` é absorvida pelo `or {}`. Seu aviso permanece disponível. `app/chamados/services/acoes_disputa.py:26–33`, `app/chamados/views_cobrar.py:233–241`.
- A lista inicialmente vazia possui retornos próprios para espera do colaborador e ausência de respostas aguardando validação. `app/chamados/views_cobrar.py:180–210`.
- Uma pergunta apagada antes da reconferência é pulada. Se desaparecer depois da ação e antes de `_validacao_ficou`, o `refresh_from_db()` pode levantar `DoesNotExist`. As decisões possuem FK `PROTECT`. Produtor real de exclusão nessa janela [nao verificado]. `app/chamados/views_cobrar.py:147`, `app/chamados/views_cobrar.py:230`, `app/chamados/models.py:4852`.

**Conferência da composta:** no serviço, a pergunta nasce de `objects.get`, sem prefetch, e é relida antes da validação. O registro do ato invalida eventual cache de decisões. No inline, o refresh integral descarta o prefetch anterior à ação. A composta chama `leitura`, que consulta `p.decisoes.all()`. `app/chamados/services/validacao.py:749`, `app/chamados/services/validacao.py:767`, `app/chamados/models.py:5343–5347`, `app/chamados/views_cobrar.py:144–148`, `app/chamados/models.py:5038`, `app/chamados/models.py:5157`.

A liberação nova da ALLOWLIST está restrita à função `_validacao_ficou`, conforme x_9. `app/chamados/tests/test_contract_leitores_vitalidade.py:300–301`.

### FILA N2 — A liberação do selo admite a regressão dentro da função

Contraexemplo de mutação localizada em `_validacao_ficou`, substituindo a leitura composta por `perg.validada_em is not None`.

A catraca de vitalidade aceita qualquer ocorrência detectada dentro de função presente na ALLOWLIST. A catraca de leituras compostas, por sua vez, não inclui `_validacao_ficou` em `FUNCOES`. A troca acima escaparia desses dois selos. `app/chamados/tests/test_contract_leitores_vitalidade.py:366–368`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:15–29`.

O código vigente usa corretamente a composta. Execução desse mutante adicional [nao verificado].

## 6. Tela e deploy [nao verificado]

Com cliente e servidor da dz4, uma escolha aceita isoladamente recebe toast verde. O desfecho `resolvida_sem_batida` está entre os aceites sem alerta de falta de gravação. `app/templates/chamados/partials/_lista_chamados.html:171–177`, `app/chamados/tests/test_validar_diz_o_desfecho.py:375–381`.

Motivo contendo HTML passa por `textContent`, portanto é exibido como texto. `app/templates/core/_dialogo.html:37`.

A deduplicação funciona para motivos integralmente iguais, inclusive o motivo da âncora presente em `avisos` e `nao_gravados`. A repetição parcial permanece no contraexemplo B2. `app/templates/chamados/partials/_lista_chamados.html:174–175`, `app/chamados/tests/test_validar_diz_o_desfecho.py:324–328`.

### FILA N3 — Compatibilidade durante o deploy [nao verificado]

| Combinação | Efeito |
|---|---|
| Página velha, servidor novo | O handler anterior continua omitindo os motivos quando `ok=True`. A proteção `if(!window.validarInline)` também conserva o handler carregado até renovação da página. `x_1_diff_dz4.patch`, `app/templates/chamados/partials/_lista_chamados.html:149`. |
| Página nova, servidor velho | O `nao_gravados` antigo não traz `desfecho`. Uma escolha aceita entra em `faltaGravar` e recebe toast amarelo. `x_1_diff_dz4.patch`, `app/templates/chamados/partials/_lista_chamados.html:171–177`. |

Sequência efetiva de publicação e duração da coexistência de versões [nao verificado].

## 7. Tradução e leitores das recusas antigas

A restrição a `posto_dropdown` preserva a tradução da recusa de posto produzida pelo código atual, cujo texto inclui o tipo da resposta. A reprovação de uma hora pelo juiz deixa de receber a explicação indevida de escolha de posto. `app/chamados/services/materializacao.py:2223–2226`, `app/chamados/catalogo/recusa.py:59`, `app/chamados/catalogo/recusa.py:95–105`.

Leitores relevantes do motivo persistido:

- Modal do fio e cartão de atendimento exibem `recusa_motivo`. `app/templates/chamados/partials/modal_fio.html:238`, `app/templates/chamados/partials/_card_atendimento.html:197`.
- Explicador lê o motivo registrado. `app/chamados/services/explicador.py:120`.
- Flip automático extrai o identificador da batida vizinha. `app/ponto/services/flip_auto.py:139`.
- Auditoria verifica a existência de motivo para recusas com dono. `app/chamados/management/commands/auditar_invariantes_chamados.py:1086`.
- Grade, aplicação de declaração e casca traduzem os erros devolvidos pelo serviço. `app/ponto/services/veredito_celula.py:317`, `app/chamados/services/declaracao_texto.py:750`, `app/chamados/services/acoes_disputa.py:48`.

O anexo fornecido não apresenta registros históricos de `recusa_motivo`. A existência de recusas legítimas antigas de posto contendo apenas a expressão removida, bem como a exposição efetiva de dados pessoais por mensagens de exceção, permanece [nao verificado].

## 8. RED e mutantes

O placar declara seis falhas no RED e os sete mutantes mortos. M4 derruba dois testes. `x_5_placar.txt:2–9`. [nao verificado]

| Mutante | Teste e asserção compatíveis com a alteração | [nao verificado]
|---|---|
| M1 | Reaberta no meio — `assertFalse(r['ok'])` e frase de reabertura. `app/chamados/tests/test_validar_diz_o_desfecho.py:261–265`. |
| M2 | Resolvida por outro ato — `assertTrue(r['ok'])`, `ja_materializada`, separação da irmã. `app/chamados/tests/test_validar_diz_o_desfecho.py:288–296`. |
| M3 | Âncora validada — `pendentes == 0`. `app/chamados/tests/test_validar_diz_o_desfecho.py:320`. |
| M4 | Âncora e irmã — presença única do motivo, aviso amarelo e aceite verde. `app/chamados/tests/test_validar_diz_o_desfecho.py:327–328`, `app/chamados/tests/test_validar_diz_o_desfecho.py:368–381`. |
| M5 | Reuso reprovado — lista `reusos` vazia, vínculo original preservado. `app/chamados/tests/test_validar_diz_o_desfecho.py:397–402`. |
| M6 | Reprovação do lastro — texto sem posto e código `OUTRO`. `app/chamados/tests/test_validar_diz_o_desfecho.py:469–488`. |
| M7 | Leitura crua — `assertEqual(vermelhos, [])` na catraca que inclui `validar_pergunta`. `app/chamados/tests/test_e4c_f5_selo_catraca.py:24`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:340–356`. |

O placar é coerente com as asserções esperadas. A linha exata da falha de cada execução e os patches efetivamente executados, exceto os apresentados no relato x_9, permanecem [nao verificado].

### Produzibilidade dos estados

- M1 admite a reabertura real entre os atos de validação e plantio. M2 admite outro plantio da disputa nesse intervalo. `app/chamados/services/validacao.py:825–879`, `app/chamados/views.py:1467`.
- M3 usa a emissão real da âncora. O hook do teste reabre seletivamente a irmã dentro do `atomic` do inline. A concorrência externa naquele ponto exato fica bloqueada pela trava. O estado final equivalente pode ser produzido pela recusa individual da irmã entre duas iterações. `app/chamados/tests/test_validar_diz_o_desfecho.py:85–108`, `app/chamados/tests/test_validar_diz_o_desfecho.py:304–313`, `app/chamados/views_cobrar.py:221–234`, `app/chamados/services/validacao.py:1089`.
- Os tipos e respostas de hora, GPS e foto usados em M1, M2 e M4 estão previstos no catálogo. As fixtures abreviam a criação das perguntas. `app/chamados/catalogo/perguntas.py:55–94`, `app/chamados/tests/test_validar_diz_o_desfecho.py:67–78`.
- M5 e M6 demonstram o tratamento de uma reprovação forçada do juiz, inclusive rollback. A produção natural do resultado `False` nas configurações exatas dessas fixtures permanece [nao verificado]. `app/chamados/tests/test_validar_diz_o_desfecho.py:390`, `app/chamados/tests/test_validar_diz_o_desfecho.py:463`, `app/chamados/tests/test_validar_diz_o_desfecho.py:476`.
- A âncora e a seleção de posto anteriormente artificiais passaram a nascer pelas portas reais, curando F5 da dz2. `app/chamados/tests/test_validar_diz_o_desfecho.py:85–108`, `app/chamados/tests/test_validar_diz_o_desfecho.py:515–528`.

## 9. Dublês ajustados

| Teste | Conferência | [nao verificado]
|---|---|
| `test_bug_par_sem_banco` | Carrega a classe real por AST e conserva o veto K6 e a exigência da trilha. `app/chamados/tests/test_bug_par_sem_banco.py:23–29`, `app/chamados/tests/test_bug_par_sem_banco.py:197–213`. |
| `test_fio_le_o_juiz` | A recusa simulada agora devolve motivo e `Resultado(False, ...)`. As asserções sobre devolução e disputa fechada permanecem. `app/chamados/tests/test_fio_le_o_juiz.py:253–264`. |
| `test_o317_passivo_pela_porta` | O dublê respeita o retorno. Continua exigindo zero chamadas de escrita no dry-run. `app/chamados/tests/test_o317_passivo_pela_porta.py:287–299`. |
| `test_saida_noturna_c45_sem_banco` | A irmã simulada recebe mapa positivo. Conserva a prova de isolamento da primeira recusa e do plantio posterior. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:232–261`. |
| `test_validacao_respeita_tranca` | O mapa positivo permite alcançar o teste da guarda do fechamento, conservando sua asserção de trilha. `app/chamados/tests/test_validacao_respeita_tranca.py:91–101`. |
| `test_e4c_f5_voltaB_sitios` | O recibo passa a persistir a validação que a contagem lê. Conserva as asserções de encaminhamento e contagem. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:180–191`. |
| `test_e4_backfill_porta_c3` | A marca de criação e a ContextVar com default correto foram acrescentadas. O teste conserva a prova de veto anterior ao escritor e de chamada no controle permissivo. `app/chamados/tests/test_e4_backfill_porta_c3.py:463`, `app/chamados/tests/test_e4_backfill_porta_c3.py:642`, `app/chamados/tests/test_e4_backfill_porta_c3.py:753–762`. |

### FILA N4 — Prova incompleta de criação nos dublês

O dublê de `test_dia_batida_c1` simula uma nova entrada com `SimpleNamespace(pk=97)`, sem `criada_neste_toque`. O ramo real, portanto, classifica essa entrada simulada como reaproveitamento. O teste afirma apenas a verdade booleana da materialização e a chamada ao escritor. `app/chamados/tests/test_dia_batida_c1.py:317–351`, `app/chamados/services/materializacao.py:1867`.

O dublê de backfill continua despachando diretamente ao ramo de materialização, sem executar a conferência do mapa e o carimbo da unidade real. Essa limitação já existia e persiste após a adaptação. `app/chamados/tests/

[truncado em 20000 de 21889 caracteres]

## 20/12 14:30 · sessao 4d10d54db6e9 · - · - · origem=Ronald (tmux)

**Bloqueio (c) confirmado.** A inversão da folga é anterior à or8, que adiciona o participante Empresa → Colaborador capaz de fechar o ciclo. O mensal pós-commit também merece comparação com a main para determinar se a mesma batida já adquiria ambas as travas. `app/ponto/services/declarar_dia.py:188-193`, `app/ponto/portas/celula.py:267-279`, `app/chamados/reconciliador.py:1982-1985`, `app/ponto/services/fechamento.py:2334-2341`.

A correção deve alcançar `validar_pergunta`, que toma a trava antes mesmo de descobrir a resposta de folga, e a declaração direta de folga. Uma guarda na aquisição comum deve verificar as sentinelas existentes de precedência, com releitura do colaborador e de sua empresa sob trava. `app/chamados/services/validacao.py:756-760`, `:799-800`, `app/ponto/services/declarar_dia.py:188-209`, `app/folha/export.py:621-640`, `app/ponto/services/fechamento.py:1115-1137`.

O teste concorrente deve exigir que a retratação espere **Empresa**, já adquirida pela declaração antes de Colaborador, usando dois PIDs e `pg_blocking_pids`. Ambas as operações precisam concluir corretamente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:437-469`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:140`, `app/ponto/tests/test_declarar_dia.py:144-157`.

Censo e ressalvas enviados ao agente principal. Incidência real, reprodução executada e equivalência integral com a main [nao verificado]. Nenhuma escrita realizada.

## 20/12 14:30 · sessao b78c45bce0b3 · - · - · origem=Ronald (tmux)

**(b) confirmado por leitura.** A segunda descoberta mantém Empresa e Colaborador, mas o INSERT pela porta de chão pode ocorrer entre a leitura das abertas e o carimbo. A prova concorrente existente demonstra que a marca pode ficar visível enquanto seu callback espera Colaborador. `app/chamados/reconciliador.py:1982-1992`, `app/ponto/registro_batida.py:222-229`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:494-503`.

Uma releitura adicional apenas desloca a janela. A origem que escapa à serialização é a criação de Batida. Anotação e exclusão já tomam Colaborador antes de Batida. `app/ponto/registro_batida.py:346-348`, `:433-442`.

**A cobrança pode nascer novamente.** `motivo_retratado` exclui a pergunta antiga da identidade, do índice de unicidade e do dedup da emissão. Uma emissão posterior que acuse a entrada B pode criar uma pergunta nova. A efetiva ocorrência dessa emissão e a permanência das condições de detecção estão [nao verificado]. `app/chamados/models.py:2992`, `:3394-3403`, `:4434-4440`, `app/chamados/services/disputa_emissao.py:335`, `:438-450`, `:811-827`, `app/chamados/detector_anomalias.py:29-53`.

O teste concorrente precisa suspender o segundo julgamento imediatamente após obter `abertas=set()`, registrar B retroativa do mesmo dia em conexão distinta, observar sua existência enquanto seu callback espera Colaborador e deixar o primeiro julgamento prosseguir. A pergunta deve seguir viva, sem carimbo nem decisão de retratação. O cenário sem B deve continuar retratando. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:260-274`, `:471-516`, `app/chamados/reconciliador.py:1885-1923`. Vermelho por execução [nao verificado].

A retirada do callback terminal e do histórico agregado permite preservar a correção da detecção e da emissão, mas devolve a corrida original da saída concorrente ao emissor. `app/chamados/services/disputa_emissao.py:758-796`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:471-516`. Um desenho apoiado no veredito existente da lâmpada preserva a autoridade da ata. Seu alcance para pergunta sem célula exige prova adicional. `app/chamados/reconciliador.py:1372-1418`.

## 20/12 14:30 · sessao 2a4baf2f62cc · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado 2 | proximo: completar a ordem das travas nos atos compostos e certificar pelo Code | onde: app/ponto/portas/celula.py:272

## 1. Entrega

| Decisão | Implementação |
|---|---|
| D1 | K9 consulta K10 com a fonte do pagamento e conserva a autoridade individual do holerite. `app/folha/export.py:728–740` |
| D2 | O universo de competências inclui marcas ativas. A frase identifica pagamento fora do sistema. `app/ponto/management/commands/gerar_celulas.py:172–214` |
| D3 | Regeneração autônoma, edição e reversão consultam a guarda sob as travas. Há ressalvas nos atos compostos, descritas abaixo. `app/ponto/portas/celula.py:272`, `:739`, `:1397` |
| D4 | A exportação relê Empresa após adquirir sua trava. `app/folha/views.py:157–159` |
| D5 | O lote protegido adquire as travas antes de materializar o universo. A escrita confere também a janela do cadastro relido. `app/ponto/services/fechamento.py:748–765`, `:1137–1142` |
| D6 | A migration 0014 exige as três FKs, conferindo coluna e destino. `app/folha/migrations/0014_competenciapagaforadosistema.py:40–45` |
| D7 | Retorno `paga`, motivo `competencia paga`, indicador `todas_pagas` e texto correspondente na tela. `app/ponto/portas/he.py:411`, `app/ponto/services/ponta_pequena.py:35`, `app/ponto/services/gestao_he.py:519`, `app/templates/relatorios/index.html:129` |

A guarda financeira continua consultando K6, conforme D5 e GUARDA-10-B-2511. `app/ponto/services/fechamento.py:1937–1949`

## 2. Achados restantes de D3

### ACHADO 1 — Regeneração composta

O cadastro futuro trava as células antes de chamar a regeneração. A aquisição incondicional de Empresa e Colaborador nesse ponto poderia inverter a ordem em relação à edição. `app/ponto/services/cadastro_futuro.py:30–65`, `app/ponto/portas/celula.py:732–762`

A regeneração adquire ambas as travas quando inicia seu próprio ato. Nos atos compostos, conserva a aquisição preexistente para cobrança viva. A guarda passa a ser consultada dentro do atomic. `app/ponto/portas/celula.py:272–294`

Chamadores identificados:

| Chamador | Situação |
|---|---|
| Cadastro futuro | Pode chegar com células travadas. `app/ponto/services/cadastro_futuro.py:32`, `:54–65` |
| Sincronização de calendário | Trava vínculo e células antes da relavra. `app/escala/folgas.py:668–688` |
| Restauração de vínculo | Trava referências de células antes de chamar o suplemento futuro. `app/colaboradores/services/vinculo.py:1061–1071` |
| Propagação de template | Uma regeneração anterior do lote pode ter registrado Colaborador antes de chegar à empresa seguinte. `app/escala/services/cadastro_tipo.py:342–372` |
| Gerador em lote | As regenerações compartilham o atomic do comando. `app/ponto/management/commands/gerar_celulas.py:327`, `:349–353` |

A proteção concorrente integral desses compositores permanece pendente.

### ACHADO 2 — Chamadores que chegam com Colaborador travado

| Chamador | Comportamento da porta |
|---|---|
| Troca de plantão | A edição relê a guarda sob Colaborador, sem adquirir Empresa tardiamente. `app/ponto/portas/celula.py:897`, `:933`, `:731–739` |
| Permuta de plantões | A permuta trava os donos antes de encaminhar à troca. A mesma ressalva alcança a edição. `app/ponto/portas/celula.py:1186`, `:1263` |
| Desligamento | A cascata trava colaboradores antes de fechar os vínculos e alcançar a regeneração futura. `app/colaboradores/services/desligamento.py:158–184`, `:232`, `app/colaboradores/services/vinculo.py:685–691` |

O Plano de Folgas já possui a aquisição correta de Empresa antes de Colaborador. `app/escala/views_plano_folgas.py:115–123`

## 3. RED-CERTO — testemunhas novas

Arquivo `app/folha/tests/test_competencia_paga_lote2.py`. Os casos concorrentes utilizam `TransactionTestCase` e o escritor real em outra conexão, com confirmação de PID distinto. `app/folha/tests/test_consumidores_competencia_paga.py:60–79`

| Teste | Motivo previsto do RED na BASE | Produção que deve matá-lo | [nao verificado]
|---|---|---|
| L1 regenerar, linha 83 | K9 ignora a marca ativa e a competência fica aberta. | `app/folha/export.py:731`, `app/ponto/management/commands/gerar_celulas.py:172` |
| L1 editar, linha 86 | A edição aceita o dia exclusivamente marcado. | `app/ponto/portas/celula.py:739–752` |
| L1 reverter, linha 89 | A reversão aceita restaurar o DNA anterior da competência marcada. | `app/ponto/portas/celula.py:1397–1399` |
| L2 regenerar, linha 134 | A marca confirma após a leitura aberta. O resultado anterior permite escrever. | `app/ponto/portas/celula.py:272–294` |
| L2 editar, linha 137 | A marca confirma entre a guarda e a trava. | `app/ponto/portas/celula.py:732–739` |
| L2 reverter, linha 140 | A marca confirma depois da guarda inicial. | `app/ponto/portas/celula.py:1391–1399` |
| L3, linha 168 | O TXT utiliza o corte 21 carregado antes da trava e inclui 18/10. | `app/folha/views.py:158` |
| L4, linha 189 | O lote usa a janela anterior e contabiliza a falta de 18/09. O teste exige a falta de 17/08 no mensal e no DiaPago. | `app/ponto/services/fechamento.py:748–765` |
| L4b, linha 210 | O avulso confirma apenas o identificador da empresa e grava a apuração anterior à mudança de corte. | `app/ponto/services/fechamento.py:1137–1142` |
| L5, linha 222 | Controle esperado verde na BASE. Uma competência somente marcada deve recalcular. | `app/ponto/services/fechamento.py:1937–1949` |
| L6, linha 235 | A migration aceita a tabela preexistente mesmo sem uma FK. Cada uma das três é retirada isoladamente no teste. | `app/folha/migrations/0014_competenciapagaforadosistema.py:40–45` |

Os resultados dos testes são previsões por leitura estática. Execução do RED e da suíte [nao verificado]. [nao verificado]

## 4. Oito mutantes para certificação

| Mutante | Arquivo e trecho original da cura | Trecho mutado | Teste que deve cair | [nao verificado]
|---|---|---|---|
| M1 | `app/folha/export.py:731` — `fonte = competencia_ja_paga(..., fonte=True)` | Restaurar a fonte calculada exclusivamente por K6. | L1 |
| M2 | `app/ponto/management/commands/gerar_celulas.py:172` — inclusão dos pares de marcas ativas | Suprimir essa inclusão. | L1 |
| M3 | `app/ponto/portas/celula.py:278` — `if ato_autonomo or tem_cobranca:` | `if tem_cobranca:` | L2 regenerar |
| M4 | `app/ponto/portas/celula.py:739` — leitura da guarda após E→C | Mover a leitura da guarda para antes das travas. | L2 editar |
| M5 | `app/ponto/portas/celula.py:1396–1399` — segunda consulta à guarda | Suprimir a segunda consulta e conservar a inicial. | L2 reverter |
| M6 | `app/folha/views.py:158` — `empresa = Empresa.objects.get(pk=empresa.pk)` | Suprimir a releitura. | L3 |
| M7 | `app/ponto/services/fechamento.py:748–765`, `:1139–1142` — aquisição antecipada e conferência da janela | Restaurar a aquisição posterior à materialização e conferir somente `empresa_id`. | L4 e L4b |
| M8 | `app/folha/migrations/0014_competenciapagaforadosistema.py:40–45` — conferência das FKs | Suprimir a conferência de `marcado_por`. | L6 |

Mortes dos mutantes [nao verificado].

## 5. Fila 6 e selos existentes

A busca alcançou os testes de ponta pequena e o card de Relatórios. O teste T3 também exige explicitamente o indicador `paga`. `app/ponto/tests/test_ponta_pequena_na_borda.py:107–110`, `app/ponto/tests/test_ponta_pequena_prazo_evento.py:321`, `app/relatorios/tests/test_index_enxuto.py:114–118`, `app/folha/tests/test_consumidores_competencia_paga.py:162`

Os leitores produtivos identificados usam o retorno internamente, na vigia, no comando e nos contextos renderizados. Exposição por API móvel ou persistência dessas chaves [nao verificado]. `app/ponto/services/vigia_de_hora.py:114`, `app/ponto/management/commands/recusar_ponta_pequena.py:94–109`, `app/chamados/views.py:797`, `app/relatorios/views.py:49`

O selo anterior que exige ausência de trava adicional na frota sem cobrança foi preservado. Seu mutante acompanha a condição atual. `app/ponto/tests/test_e4b_c5_sem_banco.py:1510–1512`, `app/chamados/tests/e4b_c7_mutantes.py:155–157`

## 6. Validação e conclusão

- `python3 -m py_compile` concluído com êxito nos 19 arquivos Python alterados.
- `git diff --check` concluído sem erros.
- Suíte Django, migrations em banco, mutantes e impacto em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** K9 compõe K10 e holerite. A aquisição e a releitura utilizam as portas existentes. Juízes novos, zero. `app/folha/export.py:728–740`, `app/ponto/portas/celula.py:278–294`

A entrega cobre as três corridas unitárias por construção. A certificação e a resolução dos dois achados de composição transacional permanecem abertas.

## 20/12 14:30 · sessao 9c9ed48a84fb · - · - · origem=Ronald (tmux)

**(a) Confirmado.** Há quatro caminhos de produção que podem sobrescrever o contexto recém-agregado: alerta diário, escalonamento N3, solicitação web de correção e upload de foto. Os três métodos vulneráveis são `anotar_contexto`, `renovar_contexto` e `aparar_motivo_respondido`. O agregador usa a trava do colaborador, mas os escritores externos preservam sua instância antiga até o `UPDATE`, perdendo silenciosamente informações recentes. `app/chamados/models.py:2422-2438`, `:2577-2625`, `app/chamados/services/disputa_emissao.py:579-634`.

A cura na origem exige releitura e reavaliação das guardas sob a ordem existente Colaborador → Disputa. Na foto, a consulta de vitalidade também deve acontecer sob essa proteção. Os testes de ausência de consultas na repetição da anotação exigem conciliação explícita com a nova necessidade de reler o estado corrente. `app/chamados/models.py:3240-3308`, `app/api/foto_recebida.py:117-129`, `app/chamados/tests/test_porta_anotacao_contexto.py:196-198`, `:220-223`.

**(b) A pergunta pode renascer.** `motivo_retratado` sai do domínio da identidade. Uma próxima emissão apta sobre o mesmo dia pode criar nova pergunta, inclusive dentro da mesma disputa. A ocorrência dessa próxima emissão e sua aceitação pelas demais guardas estão [nao verificado]. `app/chamados/models.py:2988-2992`, `:3394-3404`, `app/chamados/services/disputa_emissao.py:438-450`, `:811-835`.

**Desenho reduzido.** Retirar a retratação nova permite conservar o detector histórico e o refiltro durante a emissão, eliminando a evidência agregada e o segundo atomic. Permanece a corrida na qual a emissão lê aberta e a saída commita antes de nascer a pergunta. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470-516`.

Retratar genericamente pela ausência de entrada aberta em determinado dia é insuficiente. `orfao_14h` pertence à família MARCO e a fábrica também gera perguntas legítimas pela ata. A evidência compartilhada por dia pode alcançar essas perguntas. `app/chamados/catalogo/motivos.py:34`, `app/chamados/models.py:3038-3045`, `app/chamados/services/fabrica_da_celula.py:139-176`, `app/chamados/reconciliador.py:1872-1893`.

Análise exclusivamente por leitura, sem execução de testes nem alterações de arquivos. A correspondência exata com a main permanece [nao verificado]. [nao verificado]

## 20/12 14:29 · sessao ece5167872f3 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 1 | fila 10 | proximo: fechar a concorrencia da filiacao empresarial na pauta e certificar novamente | onde: app/escala/services/cadastro_realidade.py:545

## 1. Veredito de B1 e B3

| Bloqueio original | Veredito |
|---|---|
| B1 — Limite de HE anterior à trava | **Curado na origem.** A condição pelo limite antigo saiu. O decisor recebe o colaborador relido sob Empresa e Colaborador. O contraexemplo 0→15 está fechado. `app/chamados/reconciliador.py:1722–1730` |
| B3 — Corte anterior à trava | **Curado na origem.** A Empresa é relida antes da consulta K10 e do cálculo da janela. O contraexemplo 21→15 está fechado. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–121` |

A execução independente dos dois contraexemplos está [nao verificado]. O placar fornecido registra os respectivos REDs na base. `x_6_placar.txt:2`.

## 2. Achado bloqueante

### BLOQUEIA 1 — A pauta ainda pode misturar a empresa da competência com a empresa atual do colaborador

O comando protege o cadastro da Empresa. O predicado do beco materializa primeiro as células dos colaboradores daquela empresa e, em outra consulta, carrega os colaboradores exclusivamente pelos PKs selecionados. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104`, `app/escala/services/cadastro_realidade.py:538–545`.

Contraexemplo:

1. A tem outubro marcado como pago e corte 21. B tem novembro aberto e corte 15. C pertence a A e possui um beco válido em 18/10.
2. A pauta trava A e seleciona a célula de C. `app/escala/services/cadastro_realidade.py:538`.
3. O cadastro transfere C para B pela porta real `salvar_inteiro`. O escritor trava C e grava sua nova empresa. A trava de A não impede essa transferência. `app/colaboradores/views.py:1432`, `:1461`, `app/colaboradores/services/colaborador.py:84–91`, `:152–160`.
4. A segunda consulta carrega C já pertencente a B. A janela conservada continua sendo a de A. A carga da tarefa consulta a competência considerando a empresa atual de C. `app/escala/services/cadastro_realidade.py:545–552`, `app/chamados/services/tarefa_do_dia.py:612–624`.
5. Permanecendo verdadeiro o predicado do beco, C entra na pauta ancorada em A/outubro, embora seu cadastro relido corresponda a B/novembro, aberta. `app/escala/services/cadastro_realidade.py:579–597`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:131–158`.

A inconsistência está na alimentação do próprio consumidor desta volta. Existe escritor cadastral de produção capaz de produzir a intercalação. A reprodução integral do beco desde seu nascimento e a execução concorrente desse caso estão [nao verificado].

Classifico como bloqueante pela mistura de filiação empresarial durante a decisão de escrita. `CLAUDE.md:162–167`.

## 3. Outbox e porta composta

| Situação | Veredito |
|---|---|
| Caminho ordinário do cron | Reconciliação sob C, fábrica sob C em outro atomic, decisão sob E→C em terceiro atomic. `app/chamados/reconciliador.py:1706–1730` |
| Colaborador transferido duas vezes | A porta compara a empresa relida com a travada a cada tentativa. No atomic externo da execução ordinária, libera as travas da tentativa anterior antes de repetir. `app/ponto/services/fechamento.py:2332–2343` |
| Colaborador desaparece | O `DoesNotExist` da releitura durante a entrada na porta permite baixa normal, ressalvadas falhas anteriores. `app/chamados/reconciliador.py:1725–1744` |
| Colaborador inativo | O decisor utiliza a situação relida e veta a recusa antes do espelho. `app/ponto/services/ponta_pequena.py:49–56` |
| Exceção dentro da decisão | Sai do atomic da HE, alcança o tratamento externo e deixa o evento pendente com tentativa acrescida. `app/chamados/reconciliador.py:1730–1738` |
| `Empresa.DoesNotExist` ou de outro modelo | Propaga para o tratamento de falha. A captura interna é específica de `Colaborador.DoesNotExist`. `app/folha/export.py:614`, `app/chamados/reconciliador.py:1726–1733` |
| `Colaborador.DoesNotExist` nascido dentro da decisão | Também propaga. O `else` que executa o decisor está fora da captura da entrada. `app/chamados/reconciliador.py:1725–1733` |

### FILA 8 — A porta composta admite aquisição tardia de Empresa quando chamada sob Colaborador

Contraexemplo concreto de uso da porta:

- Um chamador abre atomic e trava C.
- Outro ato trava E e tenta adquirir C.
- O primeiro chama `_colaborador_do_evento_travado`, que tenta adquirir E sem conferir a ordem previamente.

As aquisições ficam invertidas. Se houver transferência durante um atomic ancestral, o `continue` também pode conservar as travas anteriores até o commit externo. `app/ponto/services/fechamento.py:2334–2342`, `app/folha/export.py:599–618`.

O chamador de produção localizado do consumidor é o management command, que chega pelo escopo de exclusividade, sem atomic externo declarado. Por isso, mantenho em fila. Chamador de produção do consumidor que já chegue com C travado [nao verificado]. `app/chamados/management/commands/consumir_eventos_celula.py:17–31`.

### FILA 9 — A espera pela entrega alcança agora empresas com limite zero

Contraexemplo concreto. Um lote contém primeiro um colaborador de empresa com limite zero cuja linha está travada por uma exportação, seguido de colaboradores de outras empresas. A m5 espera pela primeira Empresa antes de descobrir o zero. A m4 pulava essa aquisição. Os demais grupos aguardam, e o prazo de 45 segundos somente é conferido ao final do lote. `app/folha/views.py:126–157`, `app/chamados/reconciliador.py:1544`, `:1696`, `:1725`, `:1749`.

A exclusividade por schema impede que a próxima execução do cron ultrapasse a execução em espera. `app/chamados/reconciliador.py:1557–1576`.

A aquisição é parte expressa de D1. A degradação efetiva do tempo de drenagem, o volume afetado e a duração das esperas estão [nao verificado].

### Outro chamador da porta composta

O efeito mensal de `recalcular_por_evento` continua chamando a mesma porta através do efeito agendado após commit. Seu contrato permanece igual, pois a implementação da porta foi preservada. `app/ponto/services/fechamento.py:2261–2276`, `:2291–2298`, `:2323–2343`.

A releitura inclui todos os campos de C e E, incluindo situação, empresa, corte, limite, ativação, vigência e piso da janela de HE. As células, decisões, batidas e o espelho continuam consultados pelo decisor dentro do escopo protegido. `app/ponto/services/fechamento.py:2330–2342`, `app/ponto/services/ponta_pequena.py:49–110`, `app/ponto/services/espelho.py:437–443`.

## 4. Pauta

A instância anterior de **Empresa** fornece somente o PK necessário à aquisição e à releitura. Fonte, seleção de competências, janela, texto da cabeça e âncora utilizam a releitura. Resta o problema de filiação empresarial descrito no bloqueante. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101–152`.

| Efeito da desativação entre lista e trava | Resultado |
|---|---|
| Código de saída | O `continue` segue normalmente para a próxima empresa. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106–107` |
| Reversão | A empresa descartada não acrescenta PKs. Se nenhuma pauta for escrita, o arquivo não chega a ser criado. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:154–159` |
| Resumo | A empresa descartada não acrescenta dias, colaboradores nem cabeças. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:129–130`, `:163–164` |
| Modo seco | Continua sem `travar_entrega`. Com cadastro e dados estáveis, compartilha fonte, janela, predicado, textos e identidade da pauta. A diferença esperada é a escrita e seu contador. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–150` |

## 5. REDs e mutantes

O placar registra quatro falhas na base, seis mutantes mortos e controle verde. `x_6_placar.txt:1–8`. [nao verificado]

| Caso | Asserção discriminante identificada |
|---|---|
| RED T9a | Exige uma recusa após 0→15. `app/folha/tests/test_consumidores_competencia_paga.py:383` |
| RED T9c | Exige recusa sem falha e registro exclusivo de B antes de C. `app/folha/tests/test_consumidores_competencia_paga.py:433–434` |
| RED T6b | Exige zero cabeça e zero filha em outubro. `app/folha/tests/test_consumidores_competencia_paga.py:636–637` |
| RED T6c | Exige que somente o dry consulte a fonte da empresa desativada. `app/folha/tests/test_consumidores_competencia_paga.py:655` |
| M1 | Restaura seleção pelo limite antigo. T9a exige a recusa ausente. `app/folha/tests/test_consumidores_competencia_paga.py:383` |
| M2 | Entrega o cadastro antigo. T9a e T9b exigem resultados opostos após a alteração. T9c exige a Empresa correta. `app/folha/tests/test_consumidores_competencia_paga.py:383`, `:388`, `:433–434` |
| M3 | Trava A e relê C em B. T9c exige a decisão válida sob B. `app/folha/tests/test_consumidores_competencia_paga.py:433–434` |
| M4 | Suprime a releitura da Empresa. T6b e T6c discriminam corte e atividade antigos. `app/folha/tests/test_consumidores_competencia_paga.py:636`, `:655` |
| M5 | Suprime o descarte da inativa. T6c discrimina a consulta indevida. `app/folha/tests/test_consumidores_competencia_paga.py:655` |
| M6 | Engole a falha da recusa. T10 exige ausência de baixa, tentativa acrescida e reversão da decisão. `app/folha/tests/test_consumidores_competencia_paga.py:468–472` |

Todos os nomes de testes vermelhos do placar coincidem com as mordidas esperadas. Os tracebacks e a identificação da asserção que efetivamente encerrou cada execução estão [nao verificado]. [nao verificado]

**T9b é controle verde na base.** A m4 já entrava no segundo atomic quando o limite inicial era positivo e então relia o cadastro. O limite atualizado para zero interrompia o decisor. A ausência de T9b entre os quatro vermelhos é coerente com esse comportamento. `app/ponto/services/ponta_pequena.py:117`, `x_6_placar.txt:2`.

### Qualidade das testemunhas

- As duas conexões são comprovadas pela comparação de PIDs PostgreSQL, com confirmação do escritor antes de prosseguir. `app/folha/tests/test_consumidores_competencia_paga.py:60–78`.
- T9a–T9c utilizam registro real das batidas, cartório, leitura dos nove minutos e emissão real do evento. `app/folha/tests/test_consumidores_competencia_paga.py:318–342`.
- T9c prova a transferência **entre os atomics**. A transferência durante a aquisição da Empresa e a repetição dupla da porta continuam sem testemunha nesta volta. `app/folha/tests/test_consumidores_competencia_paga.py:409–419`.
- T6b e T6c usam escritor cadastral e comando reais. O beco continua montado diretamente pela fixture, inclusive ata e veredito. Essa ressalva integra a FILA 3 herdada. `app/folha/tests/test_consumidores_competencia_paga.py:584–628`, `app/escala/tests/test_f3_beco1_folga_na_lista.py:91–127`.

### Os três dublês ajustados

Preservaram suas asserções de relógio, retratação, carimbos, falha e reprocessamento. O `nullcontext` representa a entrada na porta composta, sem provar suas travas. A prova específica de precedência permanece no T9 e no T9c. `app/chamados/tests/test_os6_relogio_memoria.py:750–760`, `app/ponto/tests/test_e4b_c5_sem_banco.py:248`, `:443–452`, `app/ponto/tests/test_os6_turno_aberto_saida.py:520`, `:618–669`, `app/folha/tests/test_consumidores_competencia_paga.py:300–304`, `:434`.

### Asserção retirada do T9

**Retirada correta.** A ausência de aquisição da Empresa com limite zero era precisamente o atalho que permitia B1. Permanecem zero consulta ao espelho, zero recusa, zero falha e baixa do evento. `app/folha/tests/test_consumidores_competencia_paga.py:306–316`.

## 6. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum juiz adicional introduzido. K10 continua sendo consultado pelo decisor e pela pauta. `app/ponto/services/ponta_pequena.py:58–64`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:108` |
| Derivação paralela | Janela e minutos continuam saindo das autoridades existentes. `app/ponto/services/ponta_pequena.py:75–81`, `app/ponto/services/he_pendente_lavrado.py:90`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:120` |
| Ordem de trava | Correta na entrada ordinária da HE. Ressalvas das FILAS 8 e 9. `app/ponto/services/fechamento.py:2334–2342` |
| Órfão | A importação antiga de `travar_entrega` saiu do consumidor. `app/chamados/reconciliador.py:1675–1679` |
| Selo sem mordida | Os seis mutantes têm asserções discriminantes identificadas. A prova dos tracebacks está [nao verificado]. `x_6_placar.txt:3–8` |
| Texto que diz mais que código | O compromisso de uso da Empresa relida está atendido. A proteção integral da filiação empresarial na pauta permanece bloqueada. `app/escala/services/cadastro_realidade.py:538–545` |

### FILA 10 — Dublês residuais da aquisição antiga

Os três ambientes ainda fornecem `travar_entrega=Mock()` diretamente em `folha.export`, embora a nova porta simulada simplesmente devolva o colaborador por `nullcontext`. Esses atributos deixaram de representar a aquisição da etapa HE. `app/chamados/tests/test_os6_relogio_memoria.py:749–750`, `app/ponto/tests/test_e4b_c5_sem_banco.py:243–248`, `app/ponto/tests/test_os6_turno_aberto_saida.py:468`, `:520`.

## 7. Fila herdada da m4

Os sete achados anteriores permanecem contabilizados.

| Fila | Contraexemplo conservado |
|---|---|
| 1 — Migration | Tabela com índice correto e FK de autoria ausente passa na conferência. `app/folha/migrations/0014_competenciapagaforadosistema.py:21` |
| 2 — Catraca | Alias `f = form` seguido de `f.save()` escapa da conferência literal. `app/core/censo_escritas.py:609`, `:734` |
| 3 — Testemunhas | Publicação de holerite e produção integral do beco continuam sem testemunha de origem. `app/folha/tests/test_competencia_ja_paga.py:221`, `app/escala/tests/test_f3_beco1_folga_na_lista.py:91` |
| 4 — K10 em dois instantes | Marcar após a leitura da marca e invalidar o TXT antes da segunda leitura pode produzir falso negativo. Produtor real de invalidação sem substituta [nao verificado]. `app/folha/services/competencia_paga.py:52–68` |
| 5 — Retomada | Desfazer uma marca após a baixa do evento pode deixar o dia sem novo evento. `app/folha/services/competencia_paga.py:124`, `app/ponto/services/vigia_de_hora.py:108–124` |
| 6 — Vocabulário | Pagamento exclusivamente externo continua recebido como `entregue=True`. `app/ponto/portas/he.py:411`, `app/ponto/services/gestao_he.py:519` |
| 7 — Registro | K10 implementado permanece ausente do registro vivo. `app/folha/services/competencia_paga.py:37`, `app/core/juizes.py:185–188`, `:352–362` |

## 8. Certificação e limite do laudo

A volta fornecida registra o hash solicitado, **20.993 testes, zero vermelhos e Ruff verde**. `x_7_volta.txt:1`. [nao verificado]

A execução independente, a confirmação independente do hash, a incidência dos contraexemplos em produção e a comparação monetária da frota estão [nao verificado].

B2 permanece reservado à junção, conforme o escopo informado. Sua cura nessa junção está [nao verificado].

Laudo entregue em leitura estática, sem alterações de arquivos.

## 20/12 14:29 · sessao a05dfbc9871e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval corrigido ao chat | onde: app/chamados/tests/test_e1_v13_ordem.py:3

## DIVERGÊNCIAS

### 1. A ordem atribuída à E1 está errada

A **E1-ORDEM-POR-TRANSACAO** determina que toda transação que escreve Disputa, Chamado ou Pergunta trave antes o Colaborador dono. Havendo vários colaboradores, a aquisição ocorre por PK crescente. A ordem global dessas entidades é Colaborador → Disputa → Chamado → Pergunta. A regra está implementada e permanece vigente. (`app/chamados/tests/test_e1_v13_ordem.py:3-7`, `app/chamados/models.py:3241-3249`, x_2 `BACKLOG.md:2140`.)

A ordem Empresa → Colaborador pertence ao contrato da trava da entrega, inclusive ao aval **LEIS-MADRUGADA-2711-0825**, item 4. (`app/folha/export.py:599-604`, `app/chamados/tests/test_e4c_f5_c4_red.py:1128-1131`.)

**Frase corrigida:** “E1-ORDEM-POR-TRANSACAO (Colaborador antes de Disputa, Chamado e Pergunta, por transação, com os donos em ordem de PK); LEIS-MADRUGADA-2711-0825 item 4 (Empresa antes do Colaborador quando a trava da entrega for exigida).”

### 2. O aval da E4B citado foi substituído

O **E4B-RECALCULO-FORA-DA-TRAVA-0612-1200** foi substituído integralmente cinco minutos depois pelo PACOTE-0612-1205. A solução técnica do outbox foi posteriormente aprovada pelo **LIBERA-E4B-0612-1550**. (x_2 `PROMPTS.md:3574`, `RELATO.md:5621`, `RELATO.md:529`; `app/docs/PROMPTS.md:3591`.)

**Frase corrigida:** “PACOTE-0612-1205 item 3 e LIBERA-E4B-0612-1550 (recalculo da regen pelo outbox existente, com trilha do veto e sem travar a Empresa em toda regeneração).”

### 3. A proibição de `on_commit` está generalizada indevidamente

O **O-OUTBOX-CONTRATO-DE-ENTRADA** exige a gravação do `EventoCelula` no mesmo atomic do veredito. O consumidor executa o processamento posteriormente. O próprio `LEIS.md` classifica esse corte entre os atos. (`app/docs/CORTES.md:565`, `app/docs/LEIS.md:212`, `app/docs/LEIS.md:391`.)

Há usos existentes de `on_commit` amparados por decisões escritas.

- FECHAMENTO-ONLINE, para preservar a batida de chão diante de falha no recálculo. `app/ponto/services/fechamento.py:2184-2200,2282-2284`.
- CONTRATO-20-DOIS-EVENTOS, E2, para reavaliação após regeneração. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:1-9`, `app/ponto/portas/celula.py:626`.
- As próprias guardas citadas no aval utilizam sentinelas `on_commit` para acompanhar a duração das travas. `app/chamados/services/trava_do_colaborador.py:33-40,84`, `app/folha/export.py:583-586,618`.

**Frase corrigida:** “Nos fluxos sujeitos ao contrato do outbox, o evento durável nasce no atomic do fato e é processado pelo consumidor. Respeitar os usos de `on_commit` previstos nos desenhos aprovados.”

### 4. O modelo de brief versionado não foi localizado

A existência de um arquivo específico de modelo está **[nao verificado]**. A regra existente aponta briefs em `logs/<OBRA>/`, diretório ignorado pelo Git. A cópia disponível é produzida por `git archive`. (`bin/disjuntor.py:3253-3260`, `.gitignore:53-54`, `bin/codex_pergunta.sh:34`.)

O PRONTO pode ser cumprido alterando a conduta versionada que já rege os briefs e verificadores.

**Frase corrigida:** “Registrar a conduta no bloco CODEX item 5(a) da skill `cura-e-selos`, pelo rito da petrea.”

Fundamento: `.claude/skills/cura-e-selos/SKILL.md:38-45`, `CLAUDE.md:293-306`.

### 5. A medida de 48 verificadores e 30 bloqueados não confere com x_3

Na janela indicada, considerando as colheitas diretas de `verif_*/r.rc`, até 20/12 às 14h, a recontagem é:

| Resultado | Quantidade |
|---|---:|
| Laudos com bloqueio | 24 |
| Laudos sem bloqueio | 19 |
| RC 0 sem veredito informado | 1 |
| Verificadores não abertos | 7 |
| Verificador superado, RC 9 | 1 |
| Total de colheitas | **52** |

Prova da recontagem em x_3:

- Com bloqueio: RELATO:649, 668, 673, 702, 714, 739, 900, 992, 1021, 1025, 1040, 1067, 1109, 1131, 1219, 1225, 1233, 1306, 1333, 1339, 1341, 1376, 1384, 1401.
- Sem bloqueio: RELATO:631, 632, 675, 781, 786, 855, 859, 877, 919, 922, 923, 972, 987, 1058, 1080, 1108, 1182, 1362, 1444.
- Demais: RELATO:621, 704, 910, 1013, 1135, 1164, 1291, 1300, 1313.

Entre os 43 laudos com veredito conhecido, **24/43 = 55,8% com bloqueio**. O resumo adicional da pr3, com sete bloqueios, aparece em x_3 RELATO:21. Incluí-lo resulta em 25/44 = 56,8%.

A proporção alegada de 30/48 corresponde a 62,5%. A origem desses dois números e a atribuição de aproximadamente metade dos bloqueios à escrita concorrente permanecem **[nao verificado]**.

**Frase corrigida:** “Na amostra fornecida, 24 dos 43 laudos com veredito conhecido têm bloqueio; a medida integral e a distribuição por lei serão conferidas nos registros completos.”

### 6. O PRONTO precisa definir a unidade e a janela

A janela apresentada no aval tem 19 horas. A fórmula escrita conta verificadores de todas as voltas, inclusive de uma mesma obra. Por exemplo, ABONO tem a9 bloqueado e a10 e a11 verdes. (x_1; x_3 RELATO:649, 781, 1362.)

O rendimento por primeiro laudo de cada obra exigiria consultar seu histórico anterior. A cobertura desse histórico e as citações literais das leis nos laudos anteriores estão **[nao verificado]**.

**Frase corrigida:** “Medir a proporção de laudos concluídos sem bloqueio, em todas as voltas, nas 24 horas anteriores e posteriores à entrada em vigor da conduta. Contar as citações por lei nos laudos existentes, identificando lacunas de registro.”

## NOTAS

### ATOMICIDADE-DA-PORTA

Referência correta e vigente. O corte exige transação para a porta de escrita, verificação AST e prova em `TransactionTestCase`. O selo existe e a correção das violações consta como feita em 13/12. A dívida de testes continua regida pelo teto existente. (`app/docs/PROMPTS.md:1327`, `bin/tests/test_atomicidade_da_porta.sh:2-14,90-106`, `app/docs/BACKLOG.md:2689-2690`.)

### PORTA-CONFERE-TRAVA

Referência correta. A obra está fechada e arquivada como feita. A porta confere e entrega o dono relido sob a trava, conforme RESPOSTA-LEI-C20-PURO-2311-1450. (x_2 `BACKLOG.md:2140`, `CORTES.md:712`.)

Na cópia, as chamadas diretas de `exigir_colaboradores_travados` em produção são:

| Sítio | Referência |
|---|---|
| `DisputaSupervisao.remover_motivo` | `app/chamados/models.py:2501` |
| `PerguntaDisputa.descarimbar_em_lote` | `app/chamados/models.py:4094` |
| `DecisaoPergunta.registrar` | `app/chamados/models.py:5329` |
| `reabrir_para_correcao` | `app/chamados/services/disputa_emissao.py:1852` |
| `retratar_perguntas_absolvidas_por_celula` | `app/chamados/reconciliador.py:733` |
| Foto E4B | `app/chamados/services/foto_e4b.py:236` |
| `donos_relidos_sob_a_trava` | `app/chamados/services/trava_do_colaborador.py:112` |

A última função também atende indiretamente outras portas, inclusive fechamento de disputa, materialização e Resolver. (`app/chamados/models.py:2326`, `app/chamados/services/materializacao.py:1167,2481`, `app/ponto/services/veredito_celula.py:261,371`.)

A guarda cabe na porta que exige a trava do dono. Ela confere o registro e recusa a falta da trava. A releitura efetiva do cadastro cabe em `donos_relidos_sob_a_trava`. O juiz C20 recebe a instância, usando a estampa apenas como chave do memo. (`app/chamados/services/trava_do_colaborador.py:92-112`, `app/chamados/juizes.py:1157-1159,1234-1245`.)

**Existe guarda equivalente para Empresa.** `exigir_entrega_travada`, com possibilidade de conferir também a ordem pelo argumento `antes_de`. Já é chamada em `DecisaoPergunta._conferir_estoque`. (`app/folha/export.py:650-665`, `app/chamados/models.py:5423-5435`.)

### Lugar da conduta e rito

- `fila-e-dossie` já exige leis herdadas com arquivo:linha para mão única. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.
- `cura-e-selos` já exige que o pre-verificador receba as leis dos sítios tocados e examine a ordem das travas. É o ponto adequado para ampliar a conduta a todo brief de escrita. `.claude/skills/cura-e-selos/SKILL.md:38-45`.
- O disjuntor possui o leitor do conteúdo dos briefs. A pergunta de autoconferência deve ficar fora do campo `perguntas de lei`, cuja sintaxe exige resolução pelo Ronald. `bin/disjuntor.py:3153-3159,3203-3228`.
- O diff na skill é **petrea, mão única, com opus final completo e APROVA-DIFF**. `CLAUDE.md:293-306`.

### Os briefs recentes

O x_4 traz censo de escritores, mas declara que a volta não os modifica. Ainda assim, D2 altera a leitura decisória em `validar_pergunta`, cabendo conferir sua relação com a porta de escrita.

O x_5 já exemplifica grande parte da conduta pretendida. D3 exige ordem das travas e releitura, D4 exige releitura da Empresa e D5 exige releitura do corte. Os testes L2 a L4 verificam essas corridas. Falta citar nominalmente os cortes correspondentes. [nao verificado]

### Viabilidade

A conduta corrigida cabe no texto existente da skill, sem mudança de script, hook, selo ou teto. O ritual de verificação existente já comporta a conferência pretendida. (`.claude/skills/cura-e-selos/SKILL.md:38-45`, x_1 PROIBIDO.)

A medida posterior pode ser registrada após 24 horas usando as colheitas existentes. A disponibilidade integral dos laudos da janela anterior permanece **[nao verificado]**.

## Parágrafo proposto para o brief

> Todo diff que toca porta de escrita cita, com arquivo:linha, as leis e cortes aplicáveis. Conferir ATOMICIDADE-DA-PORTA, E1-ORDEM-POR-TRANSACAO, PORTA-CONFERE-TRAVA, a ordem da trava da entrega quando exigida e os contratos vigentes do outbox. Usar as guardas existentes onde cabem. O cadastro usado na decisão é relido sob a trava? O evento durável nasce no atomic do fato quando o contrato o exige? O verificador confere essas condições pelo diff e nomeia a lei ou o corte efetivamente violado em cada bloqueio correspondente.

Fundamento: `.claude/skills/cura-e-selos/SKILL.md:38-45`, `app/chamados/tests/test_e1_v13_ordem.py:3-7`, `app/folha/export.py:650-665`, `app/docs/CORTES.md:565` e x_2 `RELATO.md:529`.

## 20/12 14:29 · sessao 471023eea38e · Q-VIVAS-LEITORES-SEM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: devolver ao construtor para preservar a porta de resposta, propagar hoje e completar a prova de custo | onde: app/chamados/services/janela_colab.py:78

## 1. Perda de ações

**BLOQUEIA 1 — Pergunta viva sem destino explícito perde a porta que tinha na base.**

Contraexemplo concreto, percorrendo o produtor existente:

1. Chamado antigo de furo, fechado, com uma pergunta respondida que satisfaz `q_vivas`, mas está morta pelo C6, como a fixture do RED. (`app/chamados/tests/test_c1_janela_colab.py:86-130`)
2. O administrador reabre sua disputa. A reabertura do chamado pode ser recusada porque a premissa está regularizada. O chamador ignora esse retorno e cria uma nova pergunta de conversa sem `chamado_destino`. (`app/chamados/models.py:1452-1454`, `1505-1510`, `app/chamados/services/acoes_disputa.py:275-283`)
3. Essa conversa nasce viva e é exibida no cartão do container pela regra de `chamado_que_lista`. (`app/chamados/models.py:3443-3452`, `app/chamados/juizes.py:346-350`, `1678-1679`, `app/chamados/services/fio.py:117-118`)
4. Na base, a primeira pergunta assegura a presença do chamado. Na versão nova, ela morre no C6, a conversa fica fora da triagem inicial e sua presença impede a correção. O chamado inteiro sai. (`x_1_diff.patch`, `app/chamados/services/janela_colab.py:78-112`, `app/chamados/models.py:2700-2706`)
5. O detalhe deixa de oferecer **Responder em Meu Atendimento**, embora exista resposta admissível pela porta do colaborador. (`app/chamados/views.py:223-240`, `1280-1287`, `app/templates/chamados/detalhe_local.html:56-58`)

Há produtor para o contraexemplo no código corrente. Sua ocorrência entre os 613 chamados retirados [nao verificado].

| Ação | Efeito nos chamados retirados |
|---|---|
| Responder ou corrigir diretamente uma pergunta morta | HTML e REST já recusavam pelo C6. `app/chamados/views.py:1280-1287`, `app/api/views.py:2568-2575` |
| Responder pergunta viva ancorada pelo container | Regressão demonstrada no BLOQUEIA 1. |
| Solicitar correção/reabrir questionário | Preservada quando o predicado do cartão autoriza. A porta ainda exige respostas efetivamente corrigíveis. `app/chamados/models.py:2700-2706`, `2775-2784` |
| Declarar hora ou ausência | O formulário do cartão exige `aberto` ou `em_analise`. Esses estados permanecem entre as candidatas. `app/templates/chamados/partials/_card_atendimento.html:215-231`, `410-425` |
| Enviar mensagem | O resolvido mantém o formulário no detalhe. O fechado já não o oferecia. Os POSTs existentes continuam podendo receber mensagem tardia. `app/templates/chamados/detalhe_local.html:374-416`, `app/chamados/views.py:1087-1096` |
| Anexar atestado | O formulário do cartão independe do status do chamado. A autorização efetiva depende da ausência estar aberta. `app/templates/chamados/partials/_card_atendimento.html:67-74`, `app/api/views.py:3041-3047` |
| Aceitar escala ou agenda | Ambas as portas recusam chamados em `ENCERRADOS`. `app/chamados/services/acoes_chamado.py:89-94`, `132-137` |

O produtor normal de `ausencia_colab` mantém o chamado vivo enquanto a ausência está aberta. A existência, entre os retirados, de algum chamado encerrado com ausência ainda aberta, sem documento e com candidata de `q_vivas` [nao verificado]. (`app/ponto/services/ausencia.py:986-1005`, `1014-1024`)

A guarda do detalhe em `views.py:233` suprime a ação de resposta do contraexemplo, embora o detalhe em si continue acessível ao titular e pelo drawer. (`app/chamados/views.py:233-240`, `389-400`, `app/templates/chamados/partials/_meus_arquivados.html:28-38`)

## 2. Superado e cancelado

Permanecem fora da janela quando possuem candidata com destino explícito em `q_vivas`. A base fazia o mesmo. Sem candidata, continuam fora.

`ENCERRADOS` contém apenas `resolvido` e `fechado`. `cancelado` e `superado` pertencem ao conjunto mais amplo `TERMINAIS`. A implementação respeita literalmente D2. (`app/chamados/catalogo/motor.py:24-32`, `app/chamados/services/janela_colab.py:78-84`, `x_1_diff.patch`)

## 3. Eleição e universo da correção

**Conferem para o predicado de correção, com dados e relógio estáveis.**

| Degrau | Verificação |
|---|---|
| Eleição da disputa | Mesmas funções `_carga_disputas_do_fio` e `disputas_do_chamado_em_lote`. `app/chamados/services/janela_colab.py:94-97`, `app/chamados/services/fio.py:308-309`, `348-349` |
| Prioridade | Aberta própria primeiro, depois disputa aberta da pergunta de maior PK pelo destino. `app/chamados/services/fio.py:161-182` |
| Universo | Inclui perguntas fora de `q_vivas` e perguntas sem destino ancoradas pelo container. `app/chamados/services/janela_colab.py:99-108`, `app/chamados/services/fio.py:330-347` |
| Predicado | Filtra as perguntas da disputa eleita e chama o mesmo método do cartão. `app/chamados/models.py:2700-2706`, `app/chamados/services/fio.py:255-257`, `601` |

Contraexemplo de divergência entre **ações do cartão e visibilidade** demonstrado no BLOQUEIA 1. Uma divergência exclusivamente entre os dois predicados de correção, mantendo o mesmo estado e instante, [nao verificado].

## 4. Relógio

**BLOQUEIA 2 — D4 está incompleta no caminho da correção.**

A primeira avaliação entrega `hoje` ao C6, inclusive aos degraus da janela viva e da materialização. (`app/chamados/services/janela_colab.py:89`, `app/chamados/juizes.py:1667-1687`, `1719-1720`)

Na segunda avaliação, `permite_correcao_no_cartao` chama `aguarda_o_colaborador`, que chama `fio_vivo` sem `hoje`. (`app/chamados/services/janela_colab.py:112`, `app/chamados/models.py:2704-2706`, `app/chamados/services/fio.py:226-237`)

Contraexemplo: chamado de outubro com uma resposta morta e outra pergunta sem resposta, carimbada por `VIA_CELULA_ABSOLVEU`, cuja célula perdeu o veredito e cuja jornada apresenta falta. Para `hoje=20/01/2027`, o fato de outubro está fora da janela viva. Em 20/12/2026, ainda pode estar dentro. A primeira passagem pode considerar ambas mortas e a segunda considerar a pergunta pendente, impedindo a correção. (`app/chamados/juizes.py:649-687`, `783-798`, `1666-1687`)

Para leitores sem `hoje` explícito, o resultado do C6 coincide enquanto o dia local permanece o mesmo. A travessia da meia-noite pode produzir diferença, pois a primeira passagem fixa o dia e a segunda volta ao relógio corrente. (`app/chamados/services/janela_colab.py:62`, `app/chamados/juizes.py:658-662`)

O teste B verifica a propagação em seu ramo, sem alcançar a avaliação da correção. (`app/chamados/tests/test_c1_janela_colab.py:139-149`)

## 5. Custo nas quatro portas

**BLOQUEIA 3 — A prova de D7(f) cobre somente os degraus baratos.**

Existe carga integral em lote do C6 empregada por outros leitores, incluindo calendário e tarefa do dia. A implementação nova utiliza o lote da tranca e deixa a falta e a materialização no caminho avulso. A carga integral tem contrato temporal próprio, que precisa ser respeitado na integração. (`app/chamados/services/carga_pergunta_viva.py:67-175`, `app/colaboradores/services/calendario.py:210-211`, `app/chamados/services/tarefa_do_dia.py:677-684`)

### Consultas do seletor

Contagem estática, considerando empresa já carregada e uma avaliação do queryset devolvido.

| Candidatas fora da janela | Consultas |
|---|---:|
| Zero | 2 |
| Uma em chamado não encerrado | 3 |
| Muitas em chamados não encerrados | 3 |
| Uma ou muitas encerradas | 3 + tranca + degraus avulsos + eventual carga da correção |

Fundamento em `app/chamados/services/janela_colab.py:62-114`. A empresa com FK fria pode acrescentar uma consulta. (`app/chamados/services/janela_colab.py:42`)

A tranca consulta uma vez por empresa e competência, com consultas adicionais por etapas da trilha humana. A correção acrescenta a carga das disputas, eventual eleição pelo destino, complementação de perguntas e outra tranca. (`app/chamados/juizes.py:1197-1218`, `1403-1409`, `1448-1502`, `app/chamados/services/janela_colab.py:94-112`)

### Degraus que escapam do lote

- Decisões, célula e destino chegam carregados. A comparação resposta/lâmpada trabalha sobre esses dados. (`app/chamados/services/janela_colab.py:72-75`, `app/chamados/models.py:5038`, `app/chamados/juizes.py:1510-1569`)
- Degrau da falta consulta ausência, vínculo e turnos por pergunta. (`app/chamados/juizes.py:1667-1673`, `app/escala/servico_jornada.py:349-365`, `401-405`)
- Degrau da materialização pode repetir a classificação da falta e consultar batida plantada, batida no slot, turno e trilha de retratação. (`app/chamados/juizes.py:789-793`, `806-831`, `883-891`, `294-305`)

Contraexemplo para D7(f): dois versus dez chamados encerrados, cada qual com pergunta sem resposta, célula sem veredito e dia dentro da janela viva. A consulta de ausências do degrau da falta cresce com a quantidade de perguntas, mesmo na mesma competência. (`app/chamados/juizes.py:1666-1674`, `app/escala/servico_jornada.py:349-351`)

### Custo nos leitores

| Porta | Avaliação e trabalho adicional |
|---|---|
| API v2 | Seletor avaliado pelo `sorted`, prefetch de followups e nova carga dos cartões. Já consulta separadamente o C6 pelo `consulta_do_app`. `app/api/views.py:989-1005` |
| Meu Atendimento | Prefetch de followups e autores. Reavalia o queryset derivado `_vivos` e executa consultas de crédito. `app/chamados/services/fio.py:462-473`, `649-657`, `app/chamados/services/raiox.py:71-77` |
| Detalhe | Paga a triagem de todas as candidatas do colaborador para testar `.exists()` de um único chamado. Se positivo, carrega seu cartão. `app/chamados/views.py:233-236` |
| Arquivados | Materializa os IDs do seletor, consulta `count()` e busca até 50 registros do complemento. `app/chamados/views_arquivar.py:207-220` |

A reavaliação do queryset no fio não executa novamente o corpo Python do seletor. Ela reutiliza a restrição de IDs já calculada. (`app/chamados/services/janela_colab.py:114`, `app/chamados/services/fio.py:649-653`)

O total de consultas de cada endpoint completo [nao verificado].

## 6. Auditor I6

Preserva o sentido, em uma leitura estável. O I6 já exigia simultaneamente pergunta viva e destino alcançável. Toda pergunta viva com destino explícito que passava pela base continua protegida pela exceção do C6. (`app/chamados/management/commands/auditar_invariantes_chamados.py:530-548`, `app/chamados/models.py:4243-4250`, `app/chamados/services/janela_colab.py:78-89`)

O I6 continua recusando a existência de porta quando o destino é nulo. Portanto, ele não certifica a ausência da regressão do BLOQUEIA 1. (`app/chamados/management/commands/auditar_invariantes_chamados.py:530-532`, `540-547`)

## 7. RED, mutantes e volta

O RED A tem o motivo correto por inspeção. Uma resposta de 19:02 diante da luz de 19:00 passa por `q_vivas`, morre pelo C6 e, na base, mantém o chamado indevidamente na lista. (`app/chamados/tests/test_c1_janela_colab.py:86-137`, `app/chamados/juizes.py:1562-1569`, `1631`, `app/chamados/models.py:4277-4280`, `x_1_diff.patch`)

| Mutante proposto em x_2 | Mordida esperada e compatível com x_4 |
|---|---|
| M1 — aceitar todas as candidatas | A exige exclusão. `test_c1_janela_colab.py:133` |
| M2 — ignorar pergunta viva | B exige inclusão. `test_c1_janela_colab.py:147` |
| M3 — retirar proteção do aberto | C exige inclusão. `test_c1_janela_colab.py:156` |
| M4 — nunca preservar correção | D exige inclusão. `test_c1_janela_colab.py:169` |
| M5 — sempre preservar correção | D verifica limite e eleição. `test_c1_janela_colab.py:172-176` |
| M6 — consultar C6 dentro da janela | E exige ausência de chamadas ao juiz. `test_c1_janela_colab.py:194` |
| M7 — retirar prefetch | F compara consultas. `test_c1_janela_colab.py:222-228` |
| M8 — omitir `hoje` na primeira passagem | B inspeciona o argumento. `test_c1_janela_colab.py:149` |
| M9 — eleger a disputa da primeira candidata | D introduz a aberta própria. `test_c1_janela_colab.py:175-176` |
| M10 — omitir perguntas adicionais | D introduz a pergunta validada fora de `q_vivas`. `test_c1_janela_colab.py:178-186` |
| M11 | Troca literal e asserção que falhou [nao verificado]. |

**FILA 1 — Certificação incompleta dos mutantes.** O placar informa os nomes dos testes que falharam. As asserções efetivamente atingidas, as trocas executadas e a identificação de M11 [nao verificado]. (`x_4_placar.txt:2-13`) [nao verificado]

A volta fornecida declara 21.084 testes verdes e Ruff zero para o hash informado. A execução independente e a correspondência Git da cópia [nao verificado]. (`x_5_volta.txt:1`) [nao verificado]

## 8. Impacto em produção

**FILA 2 — O alcance das duas medidas não fecha aritmeticamente.**

| Medida | Resultado |
|---|---:|
| Alcance original | 774 |
| Encerrados no alcance original | 558 |
| Não encerrados, protegidos por D2 | 216 |
| Máximo retirável desse mesmo conjunto, antes das correções | 558 |
| Retirados em x_8 | 613 |
| Diferença mínima a explicar | 55 |

(`x_3_brief.md:13-17`, `x_8_impacto.txt:1-2`)

Se as duas medidas descrevem o mesmo universo e instante, 613 é impossível pela regra anunciada. As correções disponíveis ainda reduziriam o máximo de 558. A identidade dos conjuntos, os estados individuais, as correções e a eventual diferença de fotografia [nao verificado].

**FILA 3 — Custo observado da frota.** Segundo x_8, a mediana passou de 12 para 30 ms, o p95 de 20 para 111 ms e o p95 de consultas de 2 para 20. Os máximos novos foram 312 ms e 27 consultas. (`x_8_impacto.txt:3-5`) [nao verificado]

A medida isolada comprova o custo reportado do seletor por colaborador. A aceitabilidade nas quatro rotas completas, sob concorrência e frequência reais, [nao verificado]. O BLOQUEIA 3 decorre da garantia de lote incompleta, independentemente de um teto de latência.

## 9. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Reutiliza C6, `ENCERRADOS`, eleição e predicado de correção. `app/chamados/services/janela_colab.py:55-59`, `81-112` |
| Derivação paralela | A eleição é compartilhada. A triagem inicial deixa escapar a âncora pelo container, conforme BLOQUEIA 1. |
| Import circular | Imports adicionados dentro da função e import reverso do seletor dentro de `montar_chamados_fio`. `app/chamados/services/janela_colab.py:53-60`, `app/chamados/services/fio.py:460-462` |
| Selo sem mordida | F morde o prefetch, mas não os degraus caros do C6. BLOQUEIA 3. |
| Órfão | Perda da porta do container demonstrada no BLOQUEIA 1. |
| Dinheiro, exportada e corrupção de dados | Efeito concreto [nao verificado]. |

**FILA 4 — Texto excede o comportamento.** O docstring nomeia `api_disputa_perguntas` como consumidor do seletor. Essa API consulta `consulta_do_app`, com universo próprio. A imprecisão já existia na base. (`app/chamados/services/janela_colab.py:11-12`, `app/api/views.py:2454-2463`)

## 10. Volta j2

**A mudança de ordem preserva a mordida específica do teste F.** [nao verificado]

O sinal de nascimento do chamado fechado aciona a varredura que pode fechar disputas anteriores sem credor vivo. Criar todos os chamados antes das disputas evita essa interferência. (`app/chamados/signals.py:96-110`, `app/chamados/services/disputa_emissao.py:2390-2423`, `2453-2455`, `app/chamados/tests/test_c1_janela_colab.py:196-221`)

Os lotes continuam contendo dois e dez chamados, metade com correção disponível. O teste confirma no banco que as disputas corrigíveis permanecem abertas e verifica exatamente os IDs esperados. (`app/chamados/tests/test_c1_janela_colab.py:200-228`)

Retirar o prefetch continua fazendo `DecisaoPergunta.leitura` consultar decisões por pergunta. Assim, a ordem nova mantém o caso que detecta esse N+1. (`app/chamados/models.py:5038`, `app/chamados/services/janela_colab.py:75`)

A certificação específica do mutante após j2 [nao verificado]. O limite da prova permanece o descrito no BLOQUEIA 3.

Nenhum arquivo foi criado, editado ou apagado. A verificação utilizou somente a leitura da cópia e os anexos fornecidos.

## 20/12 14:24 · sessao a85536e47e8b · BUG-ORFAO-COM-PAR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 10 | proximo: corrigir a inversão de travas na declaração de folga e impedir a sobrescrita concorrente da evidência histórica | onde: app/ponto/services/declarar_dia.py:190

## 4. B2 — entrega concorrente e ordem de travas

A corrida original com a entrega do TXT está curada no caminho direto. O segundo ato adquire Empresa, depois Colaborador, relê as candidatas e executa a retratação pela cerca de competência. `app/chamados/reconciliador.py:1981-1995`, `app/chamados/services/fio.py:1711-1765`.

A prova concorrente verifica a espera pela Empresa e a preservação integral da pergunta, da disputa e das decisões após a entrega. O mutante M26 morreu nesse cenário. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:559-606`, `x_4_placar.txt` — M26.

### B-OR8-1 — BLOQUEIA. A declaração de folga conserva a ordem inversa

Existe um produtor de produção que adquire Colaborador e posteriormente solicita Empresa. A or8 acrescenta um novo participante capaz de fechar esse ciclo.

Contraexemplo concreto, com duas conexões e o mesmo colaborador:

1. A retratação encontra uma candidata e termina seu primeiro atomic, liberando Colaborador. `app/chamados/reconciliador.py:1967-1973`.
2. Um administrador aceita uma resposta de folga relativa a outro dia, ainda com chamado de batida vivo. A validação toma Colaborador. `app/chamados/services/validacao.py:590-597`, `:799-800`.
3. A retratação toma Empresa e fica esperando Colaborador. `app/chamados/reconciliador.py:1982-1985`.
4. A declaração prossegue por `_escrever_folga`, `lancar_folga` e `relavrar_celulas_da_foto`. Conserva a trava original do colaborador. `app/ponto/services/declarar_dia.py:179-193`, `app/escala/folgas.py:353-359`, `:308`.
5. A regeneração encontra a cobrança viva e solicita Empresa sem conferir se Colaborador já está travado. A segunda conexão passa a esperar pela primeira. `app/ponto/portas/celula.py:267-279`, `app/ponto/services/cartorio.py:133-156`.

Forma-se o ciclo Empresa → Colaborador → Empresa. Ambas as portas utilizam travas de linha reais. `app/folha/export.py:612-614`, `app/chamados/models.py:3290-3297`.

Se a retratação for abortada, o callback registra a exceção e abandona a tentativa. Se a declaração for abortada, o dia pode retornar recusado. `app/chamados/reconciliador.py:1997-1998`, `app/ponto/services/declarar_dia.py:164-173`.

Deadlock efetivamente ocorrido em produção [nao verificado].

### Censo dos caminhos que adquirem ambas as travas

| Caminho | Ordem encontrada |
|---|---|
| Retratação da or8 | Empresa → Colaborador. `app/chamados/reconciliador.py:1983-1985` |
| Mensal guardado | Empresa → Colaborador, com conferência explícita de precedência. `app/ponto/services/fechamento.py:1115-1137` |
| Mensal por evento | Empresa → Colaborador. `app/ponto/services/fechamento.py:2334-2341` |
| Ausência | Empresa → Colaborador. Evita adquirir Empresa quando já existe dono travado. `app/ponto/services/ausencia.py:85-94` |
| HE | Mesma precaução da ausência. `app/ponto/portas/he.py:155-167` |
| Revisão de batida | Empresas ordenadas → Colaborador → Batidas. `app/ponto/services/par_relampago_na_lista.py:172-187` |
| REGEN de exportada | Empresa → Colaborador. `app/ponto/portas/regen_exportada.py:146-150` |
| Plano de Folgas | Todas as Empresas → todos os Colaboradores. `app/escala/views_plano_folgas.py:115-124` |
| Regeneração de célula | Empresa → Colaborador localmente. Admite inversão quando chamada sob Colaborador, conforme B-OR8-1. `app/ponto/portas/celula.py:267-279` |
| Cartório | Empresa → Colaborador. O ato unitário dispõe de tratamento da ordem inversa. `app/ponto/services/cartorio.py:1055-1091`, `:2432-2453` |
| Backfill E4B | Empresas ordenadas antes dos colaboradores. `app/chamados/management/commands/backfill_fio_morto_e4b.py:467-475` |
| TXT e regeração do TXT | Empresa adquirida antes da entrega. `app/folha/views.py:157`, `:300`, `app/folha/management/commands/regerar_txt_dominio.py:67`, `:123` |

A ausência de outras inversões em todas as composições indiretas está [nao verificado].

### Callback e transações externas

| Produtor | Comportamento |
|---|---|
| Batida avulsa | Callback executado em autocommit, com seus próprios atos. `app/chamados/reconciliador.py:1967-2001` |
| Veredito em lote | As marcas são plantadas dentro do atomic do veredito. A retratação aguarda o commit exterior. `app/ponto/services/veredito_celula.py:365-371`, `:490-499` |
| Regularização externa | Os donos são travados no topo do lote. O callback aguarda seu commit. `app/chamados/services/regularizacao_ext.py:104-115`, `:165-211` |
| Consumidor de EventoCelula | Executa etapas específicas de reconciliação. A retratação por PK fechado não integra essas etapas diretamente. `app/chamados/reconciliador.py:1701-1718`, `:1772-1802` |
| Backfill E4B | O medidor recusa o callback desconhecido e desfaz a tentativa correspondente. `app/chamados/services/foto_e4b.py:55-92`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:545-576` |

Se o atomic exterior já possui Colaborador, o `on_commit` normal libera essa trava antes da execução do callback. Em uma execução manual antecipada, os dois atomics internos seriam savepoints e Colaborador continuaria retido quando o segundo solicitasse Empresa. O callback não possui a proteção explícita que o cartório usa contra essa execução antecipada. `app/chamados/reconciliador.py:1967-2001`, `app/ponto/services/cartorio.py:2437-2444`.

Produtor de produção que execute manualmente esse callback dentro do atomic [nao verificado].

## 5. Releitura entre os dois atos

O segundo ato descarta as candidatas anteriores e repete a descoberta com o colaborador relido e o relógio capturado sob ambas as travas. `app/chamados/reconciliador.py:1971-1992`.

| Alteração entre os atos | Tratamento |
|---|---|
| Saída retratada, entrada reaberta | O conjunto das abertas é recalculado. |
| Outra entrada aberta no mesmo dia | O dia permanece fora das candidatas. |
| Contexto agregado ou pergunta alterada | Nova consulta das perguntas e do contexto. |
| Resposta, materialização ou validação | Conferência da sequência de decisões e do C6 antes da escrita. |
| Célula, vínculo ou dia atribuído à batida | Nova carga histórica. |
| Competência entregue | A cerca consulta K6 sob Empresa. |
| Empresa alterada | Log e retorno, sem retratação. |

`app/chamados/reconciliador.py:1861-1893`, `:1907-1925`, `:1981-1992`, `app/ponto/turnos.py:3158-3231`.

Os testes de saída retratada e transferência de empresa exercitam especificamente alterações ocorridas durante a espera pela segunda trava. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:608-681`.

### Instância antiga e casos extremos

- A instância antiga `colab` ainda é utilizada para localizar a Empresa, adquirir Colaborador e identificar o dono nos logs. A descoberta e a retratação efetivas do segundo ato recebem `relido`. A porta de trava extrai o PK da instância. `app/chamados/reconciliador.py:1981-1998`, `app/chamados/models.py:3275-3297`.
- Empresa nula é incompatível com o campo cadastral normal. Caso esse valor chegasse à porta, `travar_entrega` levantaria `Empresa.DoesNotExist`, capturada pelo callback. `app/colaboradores/models.py:321`, `app/folha/export.py:612-615`, `app/chamados/reconciliador.py:1997-1998`.
- Colaborador apagado entre os atos produz ausência na consulta de Empresa ou na releitura do dono. Ambas interrompem o callback. A FK da pergunta também protege a exclusão normal de um colaborador que ainda tenha perguntas. `app/chamados/reconciliador.py:1981-1985`, `app/chamados/services/trava_do_colaborador.py:135-140`, `app/chamados/models.py:3036`.

A releitura completa ocorre depois da aquisição das travas. Ainda existe uma janela posterior à descoberta durante a qual a porta de batida pode inserir uma marca de chão, pois o INSERT não adquire essas mesmas travas. A demonstração de retratação indevida por essa janela específica está [nao verificado]. `app/ponto/registro_batida.py:222-229`, `app/chamados/reconciliador.py:1991-1992`.

### B-OR8-2 — BLOQUEIA. Um escritor externo consegue apagar a evidência preservada

O achado D2 do construtor é confirmado pelo código. O alerta diário carrega disputas e chama `renovar_contexto`, que grava o JSON integral da instância anteriormente carregada. O comando está cadastrado no cron. `app/ponto/management/commands/alertar_disputas_pendentes.py:34-48`, `app/chamados/models.py:2620-2625`, `app/config/crons.py:799`.

Contraexemplo concreto:

1. O alerta carrega uma disputa originalmente por `gps_mock`, cuja evidência contém somente B.
2. Uma emissão agrega A e B e cria a pergunta sobre A.
3. A saída fecha A. Outra emissão conserva A em `entradas_denunciadas` e passa a apresentar somente B.
4. O alerta grava `ultimo_alerta_diario` utilizando sua instância anterior. A evidência de A desaparece do JSON.
5. O callback relê somente B, que permanece aberta, e retorna sem retratar A.

`app/chamados/services/disputa_emissao.py:595-631`, `app/chamados/models.py:2620-2625`, `app/chamados/reconciliador.py:1872-1887`.

A escrita perde informação recém-persistida sem avisar. A segunda descoberta também fica sujeita a essa perda. O defeito da porta genérica passa a atingir a nova evidência que sustenta D1. Ocorrência do entrelaçamento na frota [nao verificado].

## 6. Custo real

Considere `H` uma carga histórica. Para histórico não vazio, são três SELECTs básicos, respectivamente batidas, células e vínculos, com possibilidade de um quarto para vínculos geradores faltantes. `app/ponto/turnos.py:3158-3214`, `app/escala/alimentacao.py:54-72`, `:146-159`.

| Caminho do callback | SELECTs de descoberta e aquisição |
|---|---:|
| Sem evidência | 2 |
| Evidência com todas as entradas abertas | 2 + H |
| Evidência fechada, porém sem candidata | 3 + H + H |
| Primeira descoberta com candidata | 3 + H + H |
| Segundo ato, empresa divergente | +4 |
| Segundo ato, descoberta integral repetida | +6 + H + H |

`app/chamados/reconciliador.py:1861-1893`, `:1967-1995`, `app/folha/export.py:612-614`, `app/chamados/services/trava_do_colaborador.py:135-140`.

Com histórias não vazias nos dois atos, a descoberta integral custa **21 a 25 SELECTs de carga e aquisição**, dos quais **12 a 14 são adicionais à or7**. Acrescenta também um segundo par BEGIN/COMMIT. A execução dos carimbos, decisões, cercas, travas de Disputa/Chamado/Pergunta e fechamento possui custo adicional. `app/chamados/reconciliador.py:1907-1933`, `:1967-1995`.

### F5 — FILA, agravada na or8

Contraexemplo: A já foi fechada e retratada, B continua aberta e sua pergunta permanece viva. A lista histórica conserva A. Uma batida posterior pode pagar duas cargas históricas para concluir que B ainda precisa ser cobrada. Na or7, com o envelope contendo somente B, a descoberta retornava após a carga das entradas abertas. `app/chamados/reconciliador.py:1874-1893`, `x_9_delta_or8.patch` — alteração da descoberta.

Portanto, o delta sem candidata é zero para a mesma ramificação, porém a população que alcança as ramificações mais caras aumentou. O custo SQL medido ponta a ponta em produção está [nao verificado].

### O selo de chokepoint

O selo conserva sua mordida sobre:

- Teto de SQL executado durante `registrar_batida`.
- Contagem exata dos callbacks registrados.
- Resultado funcional dos cenários de fechamento.

`app/ponto/tests/test_selo_chokepoint_escrita.py:301-361`, `:389-424`, `:497-539`.

O `TestCase` conserva os callbacks pendentes. Assim, a contagem mede registros, enquanto o trabalho dos dois atos pós-commit fica fora do teto capturado. O teste novo verifica ausência de trava de Empresa sem candidata, mas não estabelece teto para as consultas do callback. `app/ponto/tests/test_selo_chokepoint_escrita.py:301-312`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:570-574`.

Contraexemplo à generalização do selo: duplicar uma carga histórica dentro do segundo ato conservaria a quantidade registrada de callbacks. `app/chamados/reconciliador.py:1991-2001`.

## 8. Fila herdada da or7

| Achado | Situação na or8 e contraexemplo |
|---|---|
| F1 — FILA | Permanece. A saída registrada como E e interpretada como S pela ata ainda pode receber tratamento distinto na triagem web. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:129-145`, `app/ponto/services/triagem_batida.py:135-204`. |
| F2 — FILA | Permanece. Lista vazia, data antiga e `entrada_sem_saida` aberta em outro dia podem conservar a apresentação inconsistente. Produtor da combinação [nao verificado]. `app/chamados/services/disputa_emissao.py:760-800`. |
| F3 — FILA | Agravada. A testemunha histórica continua compartilhada entre perguntas de diferentes ocorrências. `app/chamados/reconciliador.py:1872-1893`. |
| F4 — FILA | Permanece. A descoberta das abertas utiliza `ate=agora`, enquanto a atribuição dos dias recarrega a história sem esse corte. Marca futura pode participar somente da segunda leitura. `app/ponto/utils_turno_orfao.py:16`, `app/ponto/turnos.py:3057-3061`. |
| F5 — FILA | Agravada pelo segundo ato e pela ampliação da evidência histórica. Contraexemplo demonstrado no item 6. `app/chamados/reconciliador.py:1874-1893`, `:1981-1992`. |
| F6 — FILA | Permanece. Uma justificativa pendente relativa a A pode silenciar a cobrança de B, ainda aberta e sem justificativa. `app/ponto/utils_turno_orfao.py:48-64`, `app/chamados/detector_anomalias.py:33-36`. |
| F7 — FILA | Permanece. O push enviado durante a emissão pode sobreviver à retratação posterior. A espera adicional por Empresa prolonga a janela possível. `app/chamados/services/disputa_emissao.py:833-835`, `app/chamados/reconciliador.py:1983-1995`. |
| F8 — FILA | Agravada. Além da exceção já tratada, a mudança de Empresa causa abandono da tentativa. Sem novo evento, a pergunta pode permanecer viva. `app/chamados/reconciliador.py:1986-1989`, `:1997-1998`. |
| F9 — FILA | Parcialmente melhorada. Os novos mutantes cobrem agregação, aquisição da Empresa e repetição da descoberta. A disputa da trava com declaração de folga e o escritor concorrente de contexto ficam descobertos. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:559-681`, `:751-829`, `x_4_placar.txt` — M24 a M29. |
| F10 — FILA | Permanece. Um veredito ou regularização já sob Colaborador pode receber `ordem_travas` ao solicitar o mensal guardado no atomic exterior. `app/ponto/services/fechamento.py:1115-1125`, `app/ponto/services/veredito_celula.py:365-371`, `app/chamados/services/regularizacao_ext.py:104-115`. |

### F3 — alcance adicional da evidência antiga

Há um contraexemplo de estado que merece selo próprio. A foi encerrada e retratada. B sustenta a disputa aberta. Posteriormente, a fábrica emite nova pergunta sobre o marco de saída do dia de A, com sua célula acusando. O histórico de A permanece disponível para a retratação da pergunta nova, mesmo que ela tenha nascido exclusivamente da ata. `app/chamados/services/fabrica_da_celula.py:139-175`, `app/chamados/models.py:3394-3404`, `app/chamados/reconciliador.py:1874-1924`.

A seleção associa a evidência por dia, e `carimbar_identidade` produz via terminal. A reprodução integral, pela lavra real, de uma nova cobrança legítima indevidamente retirada nesse cenário está [nao verificado]. `app/chamados/juizes.py:1607-1608`, `:1650-1653`, `app/chamados/models.py:3950-3983`.

### Classes históricas de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | F1 e risco adicional de autoridade em F3. |
| Segundo escritor fora da porta | **B-OR8-2**, atualização concorrente do JSON. |
| Relógio fora da borda | F4. O segundo ato usa relógio novo sob as travas, mas conserva a diferença de cortes históricos. |
| Derivação paralela | F1 e F3. |
| Selo sem mordida | F9. O contador de registros possui mordida, com alcance limitado sobre o custo pós-commit. | [nao verificado]
| Ordem de trava | **B-OR8-1**, ciclo com declaração de folga. |
| Campo com dois significados | F3. A chave histórica separa a apresentação da evidência, mas ainda associa a evidência ao dia da disputa agregada. |

`app/chamados/reconciliador.py:1861-1924`, `:1967-2001`, `app/ponto/services/declarar_dia.py:190-193`, `app/chamados/models.py:2620-2625`.

## Veredito

A or8 resolve o entrelaçamento original da entrega concorrente, mas introduz uma possibilidade concreta de deadlock com a declaração de folga. A conservação da evidência histórica também continua vulnerável à escrita concorrente do alerta diário. `app/chamados/reconciliador.py:1983-1992`, `app/ponto/portas/celula.py:267-279`, `app/chamados/models.py:2620-2625`.

O placar fornecido registra 20.975 testes, zero vermelhos, zero fora da catraca e ruff zero. Execução independente dos contraexemplos e incidência em produção [nao verificado]. `x_5_volta.txt:1`. [nao verificado]

## 20/12 14:22 · sessao 183e01936aba · BUG-ORFAO-COM-PAR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: serializar os escritores de contexto e fechar a janela entre a descoberta das abertas e a retratação | onde: app/chamados/models.py:2602-2625

## 1. B1 — verificação da cura

**A agregação da or8 cura o contraexemplo original do x_10.** Antes de substituir a evidência corrente, recolhe os PKs históricos, os pendentes anteriores e a entrada sem saída anterior. A retratação passa a consumir a união dessas evidências. `app/chamados/services/disputa_emissao.py:595-634`, `app/chamados/reconciliador.py:1872-1893`.

Refiz por leitura os seguintes cenários, considerando competência aberta e perguntas sem resposta.

| Cenário | Resultado |
|---|---|
| A e B denunciadas, A fecha, emissão atrasada apresenta somente B | Histórico `{A,B}`, abertas `{B}`. A é retratada e B permanece viva. |
| Três emissões sucessivas apresentando A, B e C | Após a terceira, histórico `{A,B}`, corrente `{C}`. As três evidências continuam disponíveis. |
| Contexto inicialmente nulo | A agregação parte de `{}` e incorpora a evidência recebida. Uma evidência anteriormente perdida não pode ser recuperada. |
| `merge_contexto=None` | A agregação conserva integralmente o contexto existente. |
| `merge_contexto` sem `orfao_14h` | Os PKs anteriores são recolhidos e preservados, inclusive quando muda exclusivamente `entrada_sem_saida`. |
| Disputa aberta primeiro por `gps_mock` | `motivos_atuais` recebe `orfao_14h` antes da condição que persiste o histórico. |

Todos esses resultados decorrem de `app/chamados/services/disputa_emissao.py:587-634`, `:698-702`, `:766-805` e `app/chamados/reconciliador.py:1872-1893`.

Os dois testes novos de agregação exercitam a disputa iniciada por `gps_mock`, a preservação de A após duas agregações adicionais de B e a substituição exclusiva de `entrada_sem_saida`. Exigem o carimbo de A, a vitalidade de B e a lista histórica deduplicada. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:751-830`.

**A cura integral de B1 permanece bloqueada pelos escritores concorrentes descritos abaixo.**

## 2. Escritores de contexto

### A1 — BLOQUEIA. Uma anotação concorrente pode apagar a evidência preservada pela or8

Censo dos chamadores das duas portas de `DisputaSupervisao`:

| Chamador | Chave | Trava efetiva |
|---|---|---|
| Alerta diário | `ultimo_alerta_diario` | Consulta e gravação sem trava explícita. `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48` |
| Escalonamento N3 | `incidente_operacional` | Consulta e anotação fora do atomic do N2. `app/ponto/management/commands/escalonar_chamados_supervisao.py:132-162` |
| Solicitação de correção web | `supervisao_omissa_escalado` | O ramo de limite atingido pode retornar antes de adquirir qualquer trava. `app/chamados/views.py:1365-1392`, `app/chamados/models.py:2774-2795` |

Os dois comandos estão declarados na programação de produção. `app/config/crons.py:404`, `:799`.

**Contraexemplo concreto:**

1. O alerta diário carrega uma disputa aberta por `gps_mock`, ainda sem perguntas órfãs, e permanece com essa instância em memória. `app/ponto/management/commands/alertar_disputas_pendentes.py:33-42`.
2. A API denuncia A e B. A emissão agrega as duas perguntas à mesma disputa. `app/api/views.py:439-440`, `:750-763`, `app/chamados/services/disputa_emissao.py:587-634`.
3. A fecha. Uma emissão atrasada apresenta B e grava `entradas_denunciadas=[A,B]`. O callback ainda aguarda execução. `app/chamados/services/disputa_emissao.py:595-634`, `app/chamados/reconciliador.py:1967-1971`.
4. O alerta retoma sua instância antiga e grava o JSON inteiro, acrescentando somente a data do alerta. Desaparecem a evidência corrente e a histórica. `app/chamados/models.py:2620-2625`.
5. O callback encontra as perguntas vivas, mas nenhuma evidência. Retorna sem retratar A. Sem célula, sem chamado correspondente e com pai de `gps_mock`, as outras passagens podem conservar A viva. `app/chamados/reconciliador.py:1860-1883`, `:402-404`, `:1083-1087`, `:1149-1150`, `app/chamados/juizes.py:1678-1679`, `app/chamados/catalogo/premissa.py:46-68`.

A perda é silenciosa. Os métodos modificam o dicionário da instância recebida e executam `save(update_fields=['contexto'])`, sem releitura. `app/chamados/models.py:2602-2607`, `:2620-2625`.

**A perda de outras chaves já existia antes da obra.** O mesmo entrelaçamento podia apagar `entradas_pendentes`, `ultima_batida`, `qtd` ou o contexto de um motivo recém-agregado. A or8 acrescenta ao conjunto vulnerável a evidência necessária à cura de B1. `app/chamados/models.py:2602-2625`, `app/chamados/services/disputa_emissao.py:609-627`.

### Demais escritores examinados

| Escritor | Veredito |
|---|---|
| `perguntar_entradas_pendentes` | Preserva a chave pelo desempacotamento do dicionário. Seus chamadores de emissão e repasse operam sob as respectivas travas. `app/chamados/services/disputa_emissao.py:298-308`, `:719-734`, `:1226-1234`, `:1297-1299`, `:1487-1489` |
| `gerar_perguntas_disputa` | Substitui o contexto de uma cópia transitória. `app/chamados/services/disputa_emissao.py:321-329` |
| `remover_motivo` | Na retratação individual retorna antes de salvar o contexto. Na coletiva, relê o contexto sob trava. `app/chamados/models.py:2516-2539`, `:2561-2567` |
| `aparar_motivo_respondido` | Apresenta a mesma vulnerabilidade de A1. Salva motivos e contexto inteiros da instância. `app/chamados/models.py:2431-2438` |

Há um quarto caminho para A1 pelo upload de foto. O kernel comum das APIs relê a disputa, consulta a vitalidade das perguntas de foto e chama `aparar_motivo_respondido`. Uma agregação ocorrida entre a releitura e essa última escrita pode perder tanto `entradas_denunciadas` quanto o motivo recém-agregado. A validação anterior da foto tem atomic próprio, encerrado antes desse trecho. `app/api/views.py:829-855`, `app/api/views_core.py:808-834`, `app/api/foto_recebida.py:92-99`, `:117-129`.

Agrupo esses caminhos em um bloqueio, pois compartilham o mesmo defeito de escrita do contexto.

Ocorrência na frota [nao verificado].

## 3. PK histórico e autorização da retratação

### Guardas em histórico estável

| Caso | Resultado por leitura |
|---|---|
| PK denunciado cuja batida foi retratada | A batida é excluída do histórico apurável. Seu dia resulta em `None`, portanto o PK não satisfaz a condição de retratação. `app/ponto/turnos.py:3014-3024`, `:3057-3061`, `app/chamados/reconciliador.py:1892-1893` |
| PK de outro dia do turno | O dia precisa coincidir com `p.data_evento`. `app/chamados/reconciliador.py:1892-1893` |
| Colaborador sem histórico apurável | O carregador retorna mapa vazio. Nenhum PK fornece dia válido. `app/ponto/turnos.py:3185-3193`, `:3057-3061` |
| Outra entrada aberta no mesmo dia | O dia pertence a `dias_abertos` e veta a retratação. `app/chamados/reconciliador.py:1885-1893` |
| Saída retratada que reabre a entrada | O PK volta ao conjunto das abertas e deixa de integrar `ids - abertas`. `app/ponto/utils_turno_orfao.py:9-16`, `app/chamados/reconciliador.py:1885-1893` |

A evidência inválida isoladamente não autoriza retratação nesses quatro casos. A autoridade continua sendo o histórico apurável. `app/chamados/reconciliador.py:1885-1893`.

### A2 — BLOQUEIA. Outra entrada pode abrir depois da última leitura das abertas

O segundo ato da or8 repete a descoberta sob as travas de Empresa e Colaborador. Entretanto, a inserção da batida de chão pode ocorrer enquanto o reconciliador detém essas travas. A própria prova da corrida anterior demonstra a batida já gravada enquanto seu callback espera Colaborador. `app/chamados/reconciliador.py:1982-1992`, `app/ponto/registro_batida.py:222-229`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:494-503`.

Contraexemplo por entrelaçamento:

1. A entrada A, do dia D, foi denunciada e fechada. O segundo ato lê `abertas=set()`. `app/chamados/reconciliador.py:1885-1887`.
2. Uma entrada retroativa B, posterior à saída de A e pertencente ao mesmo dia D, é inserida por outra requisição. A API admite marcações retroativas dentro de 48 horas. `app/api/hora_do_aparelho.py:63`, `:141-146`, `app/api/views.py:659-673`.
3. A consulta dos dias recebe os PKs da evidência anterior e das abertas anteriormente lidas. B é uma nova PK, ausente desse conjunto. Mesmo que o histórico atualizado já contenha B, `dias_abertos` permanece vazio. `app/chamados/reconciliador.py:1888-1893`, `app/ponto/turnos.py:3057-3061`.
4. A pergunta agora viva pela entrada B satisfaz a guarda de vitalidade. A retratação grava uma via terminal sem uma nova consulta das entradas abertas. `app/chamados/reconciliador.py:1916-1923`, `app/chamados/models.py:2561-2564`, `:3950-3956`.

A geometria de duas entradas no mesmo dia, com a primeira fechada e a segunda aberta, está demonstrada pela fixture existente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:260-274`.

É uma janela herdada da or7 que a segunda descoberta da or8 reduz, mas ainda permite violar D3. Execução independente desse entrelaçamento e consequência monetária [nao verificado].

### F1 — FILA. Crescimento da lista histórica sem limite funcional

A lista é deduplicada e ordenada, mas não possui expiração ou remoção dos PKs que perderam utilidade. A retratação individual também não modifica o contexto. `app/chamados/services/disputa_emissao.py:599-605`, `:628-634`, `app/chamados/models.py:2561-2564`.

Contraexemplo: uma disputa permanece aberta por `gps_mock` enquanto sucessivas entradas A, B, C e D são denunciadas e fechadas. Cada agregação acrescenta a evidência da emissão anterior. Mesmo as entradas posteriormente retratadas permanecem armazenadas. `app/chamados/services/disputa_emissao.py:587-634`.

O crescimento é proporcional ao número de PKs distintos acumulados durante a vida da disputa. Volume efetivo na frota [nao verificado].

## 7. RED7, mutantes e corridas

O placar fornecido registra controle com 288 testes, teto com 25 testes e volta com 20.975 testes, zero vermelhos, zero fora da catraca e ruff zero. `x_4_placar.txt:1-2`, `x_5_volta.txt:1`. [nao verificado]

### Mordida dos mutantes

| Mutante | Verificação |
|---|---|
| M24 | Coerente. Substituir o histórico pelos PKs novos elimina A nos dois cenários de agregação. Os testes exigem sua retratação e a lista preservada. `x_4_placar.txt:12`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:783-788`, `:825-830` |
| M25 | Coerente. Ignorar o histórico deixa somente B aberta como evidência corrente. A perde sua candidata à retratação. `x_4_placar.txt:13`, `app/chamados/reconciliador.py:1874-1893` |
| M26 | Coerente. A ausência da trava de Empresa é detectada pelos três testes que exigem espera real nessa tabela. `x_4_placar.txt:14`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:597`, `:632`, `:671` |
| M27 | Coerente. A candidata antiga sobrevive em memória enquanto a saída é retratada e a entrada reabre. O teste exige que a pergunta permaneça sem carimbo e viva. `x_4_placar.txt:15`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:633-644` |
| M28 | Coerente. O controle negativo captura o SELECT de trava de Empresa mesmo com a entrada ainda aberta. A falha adicional na corrida inversa é compatível com uma segunda descoberta indevida. `x_4_placar.txt:16`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:535-553`, `:570-574` |
| M29 | Coerente. O teste muda a empresa enquanto a conexão espera e exige a recusa registrada, com a pergunta preservada. `x_4_placar.txt:17`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:667-680` |

Os seis mutantes morreram nos testes pertinentes segundo o placar. A asserção exata responsável por cada falha e os respectivos tracebacks estão [nao verificado]. [nao verificado]

### RED7

As cinco falhas registradas correspondem aos cinco testes novos. As duas de agregação atingem B1. Os três testes de Empresa exigem uma espera que a or7 ainda não implementava. `x_4_placar.txt:4`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:559-680`, `:751-830`.

O erro adicional da corrida inversa é compatível com a referência à função `_candidatas_orfas_de_entradas_fechadas`, introduzida pela or8. Esse erro estrutural não constitui prova comportamental independente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:526`, `:546-547`. A exceção efetivamente registrada [nao verificado].

### Os testes podem passar sem exercer a corrida? [nao verificado]

Quando executados, os testes exigem conexões com PIDs distintos, consultam `pg_blocking_pids`, identificam o bloqueador e conferem a tabela e o `FOR NO KEY UPDATE`. Uma execução meramente sequencial falha nessa conferência. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:437-469`.

A corrida inversa ainda exige o evento `esperou` e o resultado `None` do emissor concorrente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:535-557`.

### F2 — FILA. Os testes negativos podem passar após falha interna posterior à espera [nao verificado]

Contraexemplo: depois de adquirir Empresa, a releitura lança `RuntimeError`. O callback captura e registra a exceção, preservando a pergunta. Os testes de entrega concorrente e de saída retratada podem satisfazer suas asserções finais de ausência de escrita, embora a releitura ou a cerca não tenham concluído o julgamento. `app/chamados/reconciliador.py:1982-1997`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:592-606`, `:627-644`.

A espera física está selada. A conclusão bem-sucedida do julgamento negativo merece também uma asserção de ausência de erro no callback. Os testes positivos de retratação reduzem essa lacuna. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:731-749`, `:781-788`.

## Veredito da metade A

A or8 demonstra a preservação da evidência pelo agregador, mas os escritores de contexto ainda conseguem apagá-la. A retratação também conserva uma janela em que uma entrada nova do mesmo dia pode escapar da última descoberta. Esses dois contraexemplos impedem o verde. `app/chamados/models.py:2602-2625`, `app/chamados/reconciliador.py:1885-1923`.

Verificação exclusivamente por leitura da cópia e dos anexos. Reprodução independente dos testes, certificação do hash e incidência em produção [nao verificado]. [nao verificado]

## 20/12 14:20 · sessao de8fff3afddc · REABRIR-QUESTIONARIO-DESTRUTIVO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir a selecao de respostas pela leitura composta e restaurar a cobertura do relogio | onde: app/chamados/juizes.py:1965

A volta fornecida registra 20.967 testes, zero vermelhos, zero ocorrências fora da catraca e Ruff verde. O controle dos 183 testes também passou. A verificação independente da execução está [nao verificado]. `x_5_volta.txt:1`, `x_4_placar.txt:1` [nao verificado]

## 1. B1, B2 e B4 da volta anterior

**B1 — FECHADO na origem.**

1. O template da volta anterior passava `com_pendentes=True` a uma tag cuja assinatura em produção desconhecia esse argumento.
2. Os dois templates voltaram à chamada histórica com um argumento.
3. A tag nova publica a existência de pendentes no contexto e devolve um inteiro.
4. A tag antiga também devolve inteiro. A variável ausente deixa o template novo mostrar o rótulo antigo.

O teste novo exercita as duas telas, com contagens zero e um, exige HTTP 200, campos ocultos e texto correspondente. `app/chamados/templatetags/chamados_tags.py:263`, `app/templates/chamados/detalhe_local.html:324`, `app/templates/chamados/partials/modal_fio.html:405`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100`

**B2 — FECHADO para o contraexemplo original.**

1. A supervisão registra REABERTURA em T2.
2. O colaborador responde pela API normal com relógio recuado para T1. A coluna recebe texto e instante T1.
3. A redução ordena os atos cronologicamente. A REABERTURA T2 elimina o instante da resposta vigente.
4. Agora tanto a carga do modal quanto a leitura do banco entregam a composta ao C21.
5. Encontrada a pendente viva, o seletor devolve queryset vazio.
6. O POST aceita zero retiradas e recobra uma pergunta. A eventual irmã respondida permanece intacta.

Os dois contraexemplos anteriores estão cobertos por GET e POST reais, incluindo a comparação das fotos completas das perguntas e seus atos. `app/api/views.py:2576`, `app/chamados/models.py:5066`, `app/chamados/services/acoes_disputa.py:105-133`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87-99`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247-285`

Há uma divergência residual no seletor de **retirada**, demonstrada no item 4.

**B4 — FECHADO para a recobrança.**

1. O logout limpa o token.
2. `push_fcm_colaborador` devolve `ok=False`. [nao verificado]
3. `recobrar_questionario` conserva `enviou=False`.
4. O prazo é renovado e a nota e a auditoria informam cobrança sem aviso.
5. O POST utiliza diretamente o resultado do serviço.

A atribuição incondicional de sucesso foi eliminada. `app/api/views.py:2414`, `app/chamados/fcm_utils.py:104`, `app/chamados/services/disputa_emissao.py:2015-2040`, `app/chamados/views.py:1483-1491`

## 2. Deploy [nao verificado]

Resultados para uma resposta corrigível e uma eventual pendente viva, considerando os formulários imediatamente anteriores à obra, fornecidos em x_1.

| Estado | Template novo + processo antigo | Template antigo + processo novo |
|---|---|---|
| Só respondida corrigível | Anuncia uma retirada. POST reabre uma. | Anuncia uma retirada. POST reabre uma. |
| Mista | Anuncia uma retirada, com confirmação. POST antigo retira a resposta. | Anuncia zero, com rótulo antigo. POST novo recobra a pendente. |
| Só pendente viva | Anuncia zero, com rótulo antigo. POST recobra. | Anuncia zero, com rótulo antigo. POST recobra. |
| Só pendente morta | Modal oferece Reabrir. POST recusa a cobrança. | Modal oferece Reabrir. POST recusa a cobrança. |

Fontes para o processo anterior, `app/chamados/templatetags/chamados_tags.py:252` e `app/chamados/views.py:1474` nas versões contidas em x_1. Fontes para o processo novo, `app/chamados/services/acoes_disputa.py:121`, `app/chamados/views.py:1473-1497`.

A janela com processo antigo conserva o comportamento anterior na disputa mista. Essa é a consequência do fallback solicitado em D1. A existência da janela de processos simultâneos está documentada em `bin/deploy.sh:4-14`.

**Contexto e vazamento.** A tag escreve `reabrir_tem_pendentes` em toda chamada, inclusive quando encontra a contagem no cache. O botão de cada cartão lê a variável após a própria chamada. O cache é indexado pelo PK da disputa e pertence ao contexto do render. Portanto, um cartão sem pendentes sobrescreve o `True` de um cartão anterior. `app/chamados/templatetags/chamados_tags.py:267-278`, `app/templates/chamados/partials/modal_fio.html:405-413`, `app/templates/chamados/detalhe_local.html:324-332`

O selo de deploy simula a tag antiga em um GET. A execução integral de um processo antigo durante o deploy está [nao verificado]. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100-126`

## 3. Anúncio x POST

| Estado | Anúncio e efeito efetivo | Fonte |
|---|---|---|
| Só respondidas corrigíveis | Anuncia N, confirma e retira N, com foto e autoria. | `app/chamados/views.py:1473-1481`, `app/chamados/services/disputa_emissao.py:1871-1892` |
| Mista | Zero retiradas, cobrança, preservação integral das respostas. | `app/chamados/services/acoes_disputa.py:129-133`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:166` |
| Só pendentes vivas | Cobra, renova prazo e registra trilha. | `app/chamados/services/disputa_emissao.py:2008-2040` |
| Só pendentes mortas | Modal oferece Reabrir. POST avisa que nenhuma está viva. | `app/templates/chamados/partials/modal_fio.html:405-413`, `app/chamados/views.py:1492-1497` |
| Tela velha, disputa ou contagem alterada | Recusa e pede recarga. | `app/chamados/services/acoes_disputa.py:142-148`, `app/chamados/views.py:1473-1476` |
| Dono desligado, resposta ainda selecionável | Anuncia retirada, escritor devolve zero, POST avisa. | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:216` |
| Ato pendente vivo, coluna respondida | Anuncia cobrança e preserva respostas. | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247-285` |
| Ato pendente morto, coluna respondida | Pode anunciar retirada indevida. | `app/chamados/juizes.py:1694-1698`, `app/chamados/juizes.py:1962-1968` |

**F1 — FILA. Anúncio de operação sem efeito.** Uma disputa aberta contendo apenas uma pendente morta oferece Reabrir no modal. O POST recusa corretamente. No detalhe, o filtro de perguntas vivas pode ocultar o formulário. Se a disputa contém apenas respostas protegidas por materialização, a mensagem de fallback pode ainda dizer que nenhuma pergunta foi cadastrada. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:78-83`, `app/chamados/services/acoes_chamado.py:358-368`, `app/templates/chamados/detalhe_local.html:321`, `app/chamados/views.py:1497`

**F2 — FILA. Dono desligado residual.** O teste reproduz a divergência entre anúncio de uma retirada e escrita de zero por atualização direta do cadastro. O desligamento normal encerra perguntas e disputas. A ocorrência desse residual pela porta normal está [nao verificado]. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:216`, `app/colaboradores/services/desligamento.py:230-250`

**F3 — FILA. Tela velha com mesma quantidade.** Se A deixa de ser corrigível e B passa a sê-lo, mantendo N=1 e a disputa eleita, a comparação aceita o formulário antigo e retira B. O contrato vigente verifica quantidade e disputa, sem identificar individualmente as respostas anunciadas. `app/templates/chamados/partials/modal_fio.html:409-410`, `app/chamados/views.py:1470-1478`

## 4. Zero pendentes pela composta e seleção pela coluna

**B1 NOVO — BLOQUEIA. O seletor pode retirar uma resposta que o próprio C21, pela leitura composta, considera inexistente como resposta vigente.**

Contraexemplo pela composição de portas reais:

1. Produzir a divergência T2/T1 do teste novo sobre uma pergunta A, sem materialização e de uma competência ainda aberta. A coluna fica respondida e o ato fica pendente. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87-99`
2. A mesma disputa contém uma irmã B de outra competência, respondida e aguardando validação. A emissão permite agregar perguntas de diferentes dias à disputa aberta. `app/chamados/services/disputa_emissao.py:1244-1246`, `app/chamados/services/disputa_emissao.py:1290-1307`
3. Trancar a competência de A. O C6 passa a considerá-la morta apenas por leitura da tranca. O encerrador da competência conserva as colunas da pergunta. `app/ponto/services/fechamento.py:1779-1799`, `app/chamados/juizes.py:1605-1606`, `app/chamados/services/competencia_trancada.py:131-152`
4. B conserva a disputa aberta por ser resposta sem veredito em competência aberta. `app/chamados/models.py:2132-2146`, `app/chamados/services/competencia_trancada.py:173-183`
5. `pendentes_a_cobrar` devolve zero. A não é viva e B está respondida. `app/chamados/services/acoes_disputa.py:116-118`
6. `perguntas_corrigiveis` inclui A pelo instante e texto da coluna. A ausência de materialização satisfaz `pergunta_sem_lastro_ou_viva`, mesmo morta. B também entra. `app/chamados/juizes.py:1694-1698`, `app/chamados/juizes.py:1962-1968`
7. O formulário pode anunciar duas retiradas. O escritor registra nova foto da resposta de A e limpa ambas as perguntas, embora a composta já considere A pendente. `app/chamados/views.py:1473-1478`, `app/chamados/services/disputa_emissao.py:1871-1892`

O defeito está na seleção da resposta a retirar. A correção da precedência da cobrança cobre o caso vivo, mas o caso morto continua selecionado pela coluna.

A direção inversa, ato respondido e coluna não respondida, exige texto presente com instante da coluna ausente. A porta normal veta esse par. Produtor atual dessa direção [nao verificado]. `app/chamados/models.py:5156-5163`, `app/chamados/services/fio.py:2071-2089`

A execução do contraexemplo completo, alteração de dinheiro ou de uma exportação vigente e ocorrência no estoque real estão [nao verificado]. O x_9 informa zero divergências booleanas na fotografia fornecida. `mede.py:14-19`

## 5. Chamadores e atomicidade da recobrança

O único chamador de produção localizado de `recobrar_questionario` é a view do Reabrir. Ela lê os dois campos do retorno. O teste direto do serviço lê `pendentes`, e os testes novos verificam o retorno completo. O dublê C45 também incorpora a função real. `app/chamados/views.py:1483-1491`, `app/chamados/tests/test_recobrar_questionario.py:127-141`, `app/chamados/tests/test_recobrar_questionario.py:211-215`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:366-369`

Na versão anterior, a view já condicionava a chamada à existência de pendentes. Nenhum chamador de produção localizado dependia de prazo, nota ou aviso com zero pendentes. O retorno antecipado está antes de todos esses efeitos. `app/chamados/views.py:1483` na versão anterior de x_1, `app/chamados/services/disputa_emissao.py:2008-2010`

**F4 — FILA. Push externo antes do commit.** Um FCM aceito pode ser seguido por falha na gravação do prazo ou por exceção no render HTMX. A transação é desfeita e o aviso externo já foi enviado. O render ocorre dentro do `atomic`, pois `_responder` é avaliado antes da saída do bloco. `app/chamados/fcm_utils.py:85-87`, `app/chamados/services/disputa_emissao.py:2016-2039`, `app/chamados/views.py:1441-1448`, `app/chamados/views.py:1469-1491`, `app/core/respostas.py:190`

O risco de rollback após push já existia na ordem anterior. A mudança amplia a janela para incluir falha na gravação do prazo. O teste M12 verifica a precedência do envio, sem exercitar rollback. A ocorrência real dessa falha está [nao verificado]. `app/chamados/services/disputa_emissao.py:2004` na versão anterior contida em x_1, `app/chamados/tests/test_recobrar_questionario.py:119-145`

## 6. Os quatro resultados do envio

| Resultado | Retorno | Mensagem, nota e auditoria |
|---|---|---|
| Sem token | `push=False` | Cobrança registrada, prazo renovado sem aviso | [nao verificado]
| FCM recusado | `push=False` | Mesma informação | [nao verificado]
| Exceção no envio | `push=False` | Mesma informação | [nao verificado]
| FCM aceito | `push=True` | Aviso reenviado e prazo renovado | [nao verificado]

Os quatro casos usam a mesma quantidade devolvida pelo serviço. O teste exige prazo de vinte minutos, autoria da nota, auditoria e mensagem coerentes. `app/chamados/services/disputa_emissao.py:2008-2040`, `app/chamados/views.py:1484-1491`, `app/chamados/tests/test_recobrar_questionario.py:140-175`

O resultado positivo comprova aceitação do envio pelo FCM. A recepção física no aparelho permanece [nao verificado]. `app/chamados/fcm_utils.py:85-87`

**F5 — FILA. A reabertura integral ainda afirma notificação sem conferir o retorno.** Com somente uma resposta corrigível e colaborador sem token, o POST reabre, recebe `ok=False` do FCM e informa que o colaborador foi notificado. É o outro ramo da view, anterior à obra e fora da alteração de recobrança pedida em D5. `app/chamados/views.py:1505-1521`, `app/chamados/fcm_utils.py:104-105`

## 7. B3 e o dado de produção

**B3 — ENCERRADO pelo aval de 20/10 quanto à precedência da cobrança.** A obra determina preservar as respostas enquanto houver pendente a cobrar. `app/docs/BACKLOG.md:3331`

O teste novo prova a volta da validada sem materialização para a seleção de retirada: [nao verificado]

- Confirma validação composta e `materializada_em=None`.
- Acrescenta irmã pendente, cobra com zero retiradas e compara a foto da validada.
- A irmã responde pela API.
- O modal passa a anunciar duas retiradas.
- O POST retira ambas e o teste confere o texto, a validação original e a autoria da foto da primeira. [nao verificado]

`app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:287-311`

A fixture prepara a validação pela porta interna `_carimbar_validacao`. O teste comprova o comportamento posterior do Reabrir sobre esse estado. A produção da falha de materialização pela porta completa de validação está [nao verificado] nesse teste. `app/chamados/tests/_ato_da_fixture.py:47-51`

O x_9 informa:

- 38.665 perguntas em 521 disputas abertas. `mede.py:10-18`
- Zero divergências booleanas entre ato e coluna. `mede.py:14-19`
- 311 disputas mistas. `mede.py:21-27`
- 45 perguntas validadas sem materialização, em 18 disputas de 18 colaboradores, com irmã pendente viva. `mede.py:21-28`

Esses números estabelecem a presença dos estados medidos na saída fornecida. O futuro retorno das 45 ao Reabrir, a existência de lastro material apesar da ausência do carimbo e os efeitos efetivos de uma retirada estão [nao verificado].

## 8. Custo do ramo do banco

O modal completo e o parcial usam `com_explicacao=True`. A carga agrupa as perguntas por disputa, complementa as disputas eleitas cujo universo falta e entrega a lista à tag. O anúncio é calculado uma vez por disputa durante aquele render. `app/chamados/views.py:924`, `app/chamados/services/fio.py:322-349`, `app/chamados/services/fio.py:486-505`, `app/chamados/services/fio.py:712`, `app/chamados/templatetags/chamados_tags.py:267-278`

O ramo do banco é utilizado pelo detalhe, uma vez para seu formulário, e pelo POST. Nenhuma chamada de produção por pergunta ao novo carregador foi localizada. No detalhe já existe uma carga anterior do universo da disputa, que o anúncio ainda busca novamente. `app/chamados/services/acoes_chamado.py:359`, `app/templates/chamados/detalhe_local.html:324`, `app/chamados/services/acoes_disputa.py:129-130`, `app/chamados/services/disputa_emissao.py:2008`

| Situação | Volta anterior | Volta atual |
|---|---:|---:|
| Carga avulsa, disputa vazia | 1 consulta | 1 consulta |
| Carga avulsa, coluna com pendentes | 2 consultas | 2 consultas |
| Carga avulsa, disputa não vazia, toda respondida na coluna | 1 consulta | 2 consultas |
| Cobrança comum, chamadas ao carregador no POST | 3 | 2 |
| Anúncio do modal com universo carregado | 0 consultas de carga | 0 consultas de carga |

A conta é das consultas de perguntas e prefetch de decisões. O C6 pode consultar outros relacionamentos e fatos por pergunta no caminho avulso. `app/chamados/services/acoes_disputa.py:114-118`, `app/chamados/models.py:5038`, `app/chamados/juizes.py:1599-1614`, `app/chamados/juizes.py:1666-1687`

O teto permanece 1238. O M5 derruba o teste de teto, e o teste HTTP exige zero consultas durante o anúncio carregado. O total absoluto medido na execução fornecida está [nao verificado]. `app/chamados/tests/test_selo_teto_modal.py:88-97`, `app/chamados/tests/test_selo_teto_modal.py:187`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:349-366`, `x_4_placar.txt:7`

## 9. RED, mutantes e dublês

Todos os 13 mutantes constam como mortos no placar. `x_4_placar.txt:3-15`

| Mutante | Mordida compatível com a finalidade | Testemunha |
|---|---|---|
| M1 | Disputa mista preserva respostas | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:166` |
| M2 | Morta não entra na cobrança | `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:71-83` |
| M3 | Contagem da cobrança exclui mortas | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:204` |
| M4 | Escritor zero recusa | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:216` |
| M5 | Reuso da carga e teto | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:362-366` |
| M6 | Universo inclui perguntas de outro destino | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:406` |
| M7 | C21 recebe leitura composta | `app/chamados/tests/test_e4c_f5_selo_chamada.py:189-193` |
| M8 | Preterida é carregada sem recarregar disputa | `app/folha/tests/test_os6_botao_do_dia_c2.py:329-350` |
| M9 | Os dois REDs HTTP de divergência ato x coluna | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247-285` |
| M10 | Ausência de token e recusa FCM | `app/chamados/tests/test_recobrar_questionario.py:164-168` |
| M11 | Incompatibilidade da assinatura da tag | `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100-126` |
| M12 | Nota inexistente no instante do envio | `app/chamados/tests/test_recobrar_questionario.py:142` |
| M13 | Validada sem materialização retorna à seleção | `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:299-311` |

Para M9–M13, os patches fornecidos permitem conferir a relação causal esperada entre a mutação e as asserções. Para M11, o argumento acrescentado à chamada é inválido pela própria assinatura atual. Para M12, a comparação `[(False, False)]` identifica diretamente a ordem invertida. `app/chamados/templatetags/chamados_tags.py:263`, `app/chamados/tests/test_recobrar_questionario.py:142`

Os patches de M1–M8 desta execução e os tracebacks individuais estão [nao verificado].

O RED apresenta seis falhas e seis erros. Os quatro erros de deploy, os dois testes HTTP de divergência e os quatro casos de envio correspondem aos contratos acrescentados. Os dois erros adicionais C55 são compatíveis com a exigência do novo campo no contexto. A causa precisa de cada erro está [nao verificado]. `x_4_placar.txt:2`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520-522`

### Dublês alterados

- **C45.** A composta continua sendo uma projeção de identidade no dublê. A segunda porta passa a utilizar fixture independente. Perde-se a sequência anterior colaborador → supervisão sobre o mesmo universo, embora haja cobertura nova da cobrança mista. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:360`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:456-470`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:166-178`
- **OS6.** O quinto elemento do dublê agora representa o universo por disputa. O teste da preterida recupera a prova da ausência de reconsulta. `app/folha/tests/test_os6_botao_do_dia_c2.py:61-71`, `app/folha/tests/test_os6_botao_do_dia_c2.py:329-350`
- **FCM.** Os dublês de sucesso passaram a retornar `{'ok': True}`. O teste novo de envio conserva a função real e substitui o transporte, permitindo verificar ausência de token e resultado recusado. `app/chamados/tests/test_recobrar_questionario.py:100-103`, `app/chamados/tests/test_recobrar_questionario.py:119-143`

**B2 NOVO — BLOQUEIA. Baixa indevida do arquivo na lista de relógio solto.**

O arquivo

[truncado em 20000 de 22736 caracteres]

## 20/12 13:57 · sessao 9ad65abc199b · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: opus final | onde: app/templates/ponto/ausencias.html:317

## 1. Bloqueio da g3 — RESOLVIDO

**Contraexemplo 1 — usuário com permissão apenas de visualização.**

A lista permite selecionar ausências. As três portas recusam a edição com HTTP 403, `ok=false` e `erro="Acesso negado."`. O middleware acrescenta `mensagem` com o mesmo texto. O tratador novo recupera esse texto, apresenta o toast vermelho, conserva a mensagem no histórico e recarrega. Nenhuma ausência é decidida. (`app/ponto/views.py:2185`, `:2360`, `:2415`, `:2455`, `app/core/middleware.py:19-42`, `app/templates/ponto/ausencias.html:317-326`)

**Contraexemplo 2 — cancelamento parcial.**

A está aprovada e B foi cancelada depois da abertura da lista. Ao enviar A+B:

- A passa pela porta de cancelamento e fica rejeitada.
- B permanece intacta e conta como falha.
- A resposta contém `ok=false`, `canceladas=1`, `falhas=1` e `msg="1 ausencia(s) cancelada(s). 1 ja rejeitada(s) ou nao encontrada(s)."`
- O cancelamento agora apresenta esse texto antes da recarga e o recupera depois.

(`app/ponto/views.py:2460-2487`, `app/templates/ponto/ausencias.html:292-295`, `:212-216`)

Os dois contraexemplos estão cobertos pelos REDs novos. (`app/ponto/tests/test_aviso_abono_portas_f2.py:500-524`, `:534-553`)

## 2. Respostas das três ações

Na tabela, **F** representa a mensagem genérica de possível gravação parcial. **E** representa o texto efetivamente devolvido pelo servidor. Os toasts persistidos reaparecem quando o GET entrega novamente a lista. (`app/templates/ponto/ausencias.html:212-216`, `:317-326`)

| Resultado | Aprovar | Rejeitar | Cancelar | Veracidade |
|---|---|---|---|---|
| 500 HTML | F, vermelho, recarga | Igual | Igual | Adequada à incerteza sobre gravação parcial |
| 403 JSON de permissão | E, vermelho, recarga | Igual | Igual | Recusa verdadeira |
| 403 HTML | F, vermelho, recarga | Igual | Igual | Genérica |
| Sessão expirada | F, tentativa de recarga | Igual | Igual | Lote barrado antes da decisão |
| Redirecionamento ao login HTML | F, tentativa de recarga | Igual | Igual | Lista pode ficar indisponível |
| Rede caída | F, tentativa de recarga | Igual | Igual | Resultado do pedido desconhecido |
| JSON `ok=false` | E, vermelho, recarga | Igual | Igual | Contadores e motivos preservados |
| JSON `ok=true`, sucesso inteiro | E, verde, recarga | Igual | Recarga imediata | Resultado verdadeiro | [nao verificado]
| JSON `ok=true`, com aviso | E completo, verde, recarga | Sem produtor de aviso adicional nessa porta | Sem produtor de aviso adicional nessa porta | Texto preservado onde existe | [nao verificado]

Fontes da tabela: `app/templates/ponto/ausencias.html:284-350`, `app/ponto/views.py:2357-2487`, `app/core/views.py:1210-1220`, `app/core/signals.py:46-53`, `app/config/settings/base.py:107`, `app/static/sw.js:28-49`.

Casos particulares:

- A aprovação pode devolver `ok=true` com itens bloqueados pelo gate. O texto informa quantos foram aprovados e quantos foram bloqueados, inclusive quando o total aprovado é zero. O verde segue o contrato anterior de `ok`, preservado pela D3. (`app/ponto/views.py:2375-2411`, `app/templates/ponto/ausencias.html:320-321`)
- Cancelamento com `ok=true` descarta somente a confirmação quantitativa de sucesso. Os textos de falha e recusa são condicionados aos mesmos valores que tornam `ok=false`. (`app/ponto/views.py:2480-2487`)
- Com sessão expirada ou falta de rede durante o GET, a apresentação posterior do toast depende da disponibilidade da lista. A execução desses cenários permanece [nao verificado]. São os limites já destinados ao ESMERIL em x_8.

## 3. Censo dos leitores

| Leitor ou escritor | Resultado |
|---|---|
| `aprovarLote` | Entrega o JSON e recupera rejeição da promessa. `app/templates/ponto/ausencias.html:329-337` |
| `rejeitarLote` | Mesmo contrato, preservando o motivo informado. `app/templates/ponto/ausencias.html:341-350` |
| `cancelarLote` | Sucesso inteiro recarrega imediatamente. Demais respostas usam o tratador comum. `app/templates/ponto/ausencias.html:284-295` |
| `falhaLoteERecarregar` | Entrega objeto com `ok=false` e `msg` preenchido. A recuperação por ausência de texto termina nessa mensagem. `app/templates/ponto/ausencias.html:317-326` |
| `history.state.ausenciaLote` | Gravado com texto e tipo, consumido e removido no `DOMContentLoaded`. `app/templates/ponto/ausencias.html:212-216`, `:321` |
| `ausenciaEditada` | Continua sendo consumida pela chave própria. O spread de `history.state` preserva as demais chaves. `app/templates/ponto/ausencias.html:205-221`, `:277`, `:321` |

O censo das referências no código encontrou esses consumidores. O adaptador `hxToast` e o `showToast` recuperado usam a mesma apresentação de sucesso ou erro. (`app/templates/core/_dialogo.html:26-45`, `:245`)

A restauração efetiva pelo BFCache permanece [nao verificado].

## 4. `lancar_ausencia` — quatro combinações

S representa a confirmação do lançamento, A o alerta anterior e B o aviso informativo de abono.

| Alerta anterior | Aviso de abono | Texto novo | Tipo | Recusas |
|---|---|---|---|---|
| Não | Não | S | sucesso | 0 |
| Não | Sim | S + B | sucesso | 0 |
| Sim | Não | S + A | aviso | 1, motivo S + A |
| Sim | Sim | S + A + B | aviso | 1, motivo S + A |

A lista explícita de recusas é formada antes de acrescentar B. O envelope respeita essa lista, preservando inclusive o motivo composto quando existem dois alertas anteriores. (`app/ponto/views.py:2598-2624`, `app/core/respostas.py:158-160`)

A consulta do aviso acontece na mesma transação da criação ou reabertura. Se falhar, a escrita é desfeita e a limpeza do anexo compara o nome com o registro sobrevivente ao rollback. (`app/ponto/views.py:2559-2592`)

O diff inteiro permanece correto nas quatro combinações. (`app/ponto/tests/test_aviso_abono_portas_f2.py:120-165`)

## 5. Escritores, leitores e significado dos campos

| Campo ou valor | Escritor/origem | Leitor |
|---|---|---|
| `status` | `criar_ausencia`, `mudar_estado` | Gate, aviso e folha. `app/ponto/services/ausencia.py:627-631`, `:1158-1177`, `:262` |
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Criação, edição e derivação do modelo | Cobertura, aviso, auditoria e folha. `app/ponto/services/ausencia.py:627`, `:803-824`, `:275`, `app/ponto/models.py:883-929` |
| `efeito`, `fim`, `medico` | Cadastro de tipos | Catálogo, juiz do aviso e alerta médico. `app/ponto/views_tipos_ausencia.py:67-94`, `app/ponto/models.py:855`, `app/ponto/services/alertas_ausencia.py:48` |
| `colaborador`, `nome` | Cadastro e criação da ausência | Agrupamento e identificação no aviso. `app/colaboradores/services/colaborador.py:126`, `app/ponto/views.py:2390-2409` |
| `timestamp`, `tipo`, `aprovada`, `retratada_em` da batida | Registro, triagem e retratação | Geometria e universo apurável. `app/ponto/registro_batida.py:171`, `:392-401`, `app/ponto/services/triagem_batida.py:716-728`, `app/ponto/turnos.py:2992-3025` |
| `data_turno` | Pareamento | `batidas_do_dia_turno`. `app/ponto/turnos.py:330`, `:3436-3444` |
| `situacao` | Porta do colaborador | Lançamento INSS. `app/colaboradores/services/colaborador.py:126`, `app/ponto/views.py:2579`, `:2601` |
| `documento`, `documento_referencia` | Criação, anexação, vínculo legado | Gate, grupo de irmãos e limpeza. `app/ponto/services/ausencia.py:635`, `:921-939`, `app/ponto/views.py:2584-2592`, `:2797-2800` |
| `hora_ini`, `hora_fim`, `aprovado_por`, `aprovada_em`, `descricao` | `decidir` | Decisão, fechamento e auditoria. `app/ponto/services/ausencia.py:1278-1328` |
| `_antes_do_ato` | Serviço de edição ou cancelamento | Auditoria da view. `app/ponto/services/ausencia.py:803`, `app/ponto/views.py:2476`, `:3015` |
| `ids`, `motivo` | Seleção e diálogo da tela | Portas dos lotes. `app/templates/ponto/ausencias.html:313-350`, `app/ponto/views.py:2366`, `:2421-2422`, `:2459` |
| `ok`, contadores e `msg` | Views dos lotes | Tratador JavaScript. `app/ponto/views.py:2410`, `:2444`, `:2486`, `app/templates/ponto/ausencias.html:317-321` |
| `mensagem`, `erro` | Middleware e portas de recusa | Tratador JavaScript. `app/core/middleware.py:19-42`, `app/ponto/views.py:2362`, `app/templates/ponto/ausencias.html:318` |
| `_avisos`, `_recusas`, `tipo` | Lançamento | Envelope e logger. `app/ponto/views.py:2616-2624`, `app/core/respostas.py:158-160` |
| `datas_aviso_abono` | Serviço do Resolver | Agregação das datas na view. `app/ponto/services/veredito_celula.py:540-546`, `app/ponto/views.py:3615`, `:3643` |
| `ausenciaLote.msg`, `ausenciaLote.tipo` | Tratador JavaScript | Toast recuperado. `app/templates/ponto/ausencias.html:321`, `:212-216` |

O Haiku e o vigia continuam consultando o mesmo juiz existente. O consumidor interno do Resolver, `_escrever_falta`, continua lendo `ok` e `erros`. Todos os retornos antecipados sem `datas_aviso_abono` são de falha. (`app/core/views_ia.py:1009`, `app/ponto/services/vigia_ausencia.py:62`, `app/ponto/services/declarar_dia.py:213-218`, `app/ponto/services/veredito_celula.py:364-523`)

**Significado de dia.**

- Aviso de abono: dia da jornada. Entrada em D às 19h e saída em D+1 às 07h pertencem ao turno D. (`app/ponto/services/ausencia.py:275-276`, `app/ponto/turnos.py:3416-3444`)
- Alerta médico: dias de cobertura dentro da competência da empresa. (`app/ponto/services/alertas_ausencia.py:36-54`)
- Log de recusa: dia civil local da tentativa, usado pelo contador. (`app/core/recusa_critica.py:108-123`)

As três semânticas permanecem distintas e coerentes com seus consumidores. (`app/api/views_mensageria.py:1886`, `app/ponto/views.py:2616-2624`, `:3615`)

## 6. REDs, mutantes e asserções

### Realidade dos estados dos REDs

| RED em `app/ponto/tests/test_aviso_abono_portas_f2.py` | Conferência |
|---|---|
| `:120` | Batida pendente, retratação e reabertura têm portas reais. A fixture simplifica a retratação, que normalmente também grava `aprovada=false`. `app/ponto/registro_batida.py:398`, `app/ponto/services/ausencia.py:575` |
| `:142` | Terceiro atestado aprovado pode resultar de lançamento administrativo. `app/ponto/views.py:2562-2569` |
| `:167` | Turno noturno e atribuição da saída ao turno anterior têm produtor e juiz reais. `app/ponto/turnos.py:3416-3444` |
| `:180` | Tipo com duração indeterminada é configurável no cadastro real. `app/ponto/views_tipos_ausencia.py:72-86` |
| `:200` | Lançamento real com documento, seguido de falha injetada na consulta. `app/ponto/views.py:2562-2592` |
| `:223`, `:243` | Aprovação real de irmãos. Existência atual em produção dos vínculos legados montados por ORM [nao verificado]. |
| `:265`, `:315` | Pendências têm produtor pela API e pelo estado inicial. A fixture de férias pendentes representa um estado legado ou artificial, pois o espelhamento atual nasce aprovado. `app/api/views.py:1791`, `app/ponto/services/ausencia.py:1085-1104`, `:1615-1621` |
| `:342`, `:358`, `:368` | Edição real com alteração de tipo, faixa e auditoria. `app/ponto/views.py:3004-3022` |
| `:393`, `:403` | Ausência parcial lançável e período editável pelas portas reais. `app/ponto/views.py:2562-2569`, `:2860-2865` |
| `:434`, `:447` | Células geráveis pela porta real e veredito por POST. `app/ponto/portas/celula.py:1468`, `app/ponto/services/veredito_celula.py:506-515` |
| `:479` | GET e POST reais, resposta transportada ao Chromium. `app/ponto/tests/test_aviso_abono_portas_f2.py:479-492`, `:613-651` |
| `:494`, `:497` | HTML 500 injetado e POST bloqueado pela rede do smoke. `app/ponto/tests/test_aviso_abono_portas_f2.py:641-648`, `app/core/tests/smoke_feriado_chromium.js:181-183` |
| `:500` | Permissões distintas reais, GET real e três respostas reais 403. `app/colaboradores/migrations/0038_acoes_classe2_residuais.py:8-9`, `app/ponto/tests/test_aviso_abono_portas_f2.py:500-524` |
| `:534` | A e B lançadas por porta real, B cancelada por porta real após o GET. `app/ponto/tests/test_aviso_abono_portas_f2.py:526-553` |
| `:578` | Casos sintéticos do contrato de precedência entre campos. Produtor real de todas essas combinações [nao verificado]. |

As limitações das fixtures anteriores permanecem identificadas no laudo de x_8. A matriz adicional do Resolver simula o retorno do juiz para testar a composição do texto. (`app/ponto/tests/test_resolver_passa_na_frente.py:548-560`)

### Mordida dos mutantes da g4

| Mutante | Motivo da morte pela leitura | Placar |
|---|---|---|
| M1 | Perde `mensagem` e `erro`. Falham três recusas de permissão e dois casos de precedência. `app/ponto/tests/test_aviso_abono_portas_f2.py:500-524`, `:578-593` | 5 falhas. `x_4_placar.txt:3` |
| M2 | Cancelamento volta a descartar o JSON. Falham a recusa de permissão no cancelamento e o cancelamento parcial. `app/ponto/tests/test_aviso_abono_portas_f2.py:523-524`, `:552-553` | 2 falhas. `x_4_placar.txt:4` |
| M3 | O toast imediato permanece, mas o documento recarregado perde o texto. A exigência de recuperação detecta a mutação. `app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:607` | 16 falhas. `x_4_placar.txt:5` |

As quantidades e nomes das falhas correspondem às mordidas previstas. A asserção efetivamente atingida em cada execução permanece [nao verificado], pois x_4 não contém tracebacks.

O delta x_7 conserva as asserções antigas de toast, consumo, pedido único e recarga. A caracterização do cancelamento inteiro acrescenta a exigência de ausência de toast novo. (`app/ponto/tests/test_aviso_abono_portas_f2.py:487-492`, `:555-576`, `:605-611`)

## 7. Classes de reprovação e exportadas

| Classe | Resultado |
|---|---|
| Segundo juiz | Mantido o juiz existente de abono com batidas. `app/ponto/services/ausencia.py:260-276` |
| Segundo escritor | Mantidas as portas de criação, decisão e edição. `app/ponto/views.py:86-90`, `:2562`, `:3004` |
| Relógio fora da borda | O teto da ausência aberta segue o relógio do juiz existente. Efeito de um lote atravessando meia-noite [nao verificado]. `app/ponto/services/ausencia.py:273` |
| Derivação paralela | Datas agregadas a partir dos resultados já julgados. `app/ponto/views.py:2388-2394`, `:3615`, `:3643` |
| Selo sem mordida | Os três mutantes têm resultados diferenciais compatíveis com os defeitos introduzidos. `x_4_placar.txt:3-5` |
| Ordem de trava | Os atomics externos envolvem as portas anteriores, que conservam aquisição dos donos e releitura sob trava. `app/ponto/services/ausencia.py:84-111`, `app/ponto/views.py:2385`, `:2559`, `:3003` |
| Campo com dois significados | Datas do aviso seguem a jornada. Datas da recusa conservam sua semântica própria. `app/ponto/services/ausencia.py:275-276`, `app/core/recusa_critica.py:108-123` |

**Competências exportadas.** O diff acrescenta consultas, composição de mensagens e recuperação do retorno da tela. As escritas de ausência continuam pelo caminho existente de invalidação, com a guarda de competência no respectivo escopo. (`app/ponto/services/ausencia.py:242`, `:260-276`, `app/ponto/services/fechamento.py:1932-1943`, `:2069-2078`)

Alteração efetiva de valores ou arquivos de competências exportadas em produção [nao verificado].

## Fechamento

D1, D2 e D3 foram cumpridas. O bloqueio da g3 está resolvido, sem novo bloqueio ou item de fila demonstrado nesta leitura. (`app/templates/ponto/ausencias.html:292-350`, `x_7_delta.patch:1`)

O placar fornecido registra 65 testes verdes no controle. A volta do hash informado registra **20.968 testes, zero vermelhos, zero fora da catraca e ruff zero**. (`x_4_placar.txt:1`, `x_5_volta.txt:1`) [nao verificado]

Identidade do HEAD por Git, reexecução independente e ocorrências efetivas em produção [nao verificado].

## 20/12 13:44 · sessao 68440e9693cb · O38 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir os RED, mutantes e suite inteira | onde: app/chamados/services/validacao.py:888

## Decisões executadas

- **D1:** `reaberta` incluído em `ESTADOS`, com comentário explicativo. `app/chamados/services/validacao.py:60`.
- **D2:** a validação relida passa por `DecisaoPergunta.composta(perg).validada_em`. Preservada a ordem dos três desfechos. `app/chamados/services/validacao.py:883-892`.
- **D3:** extraída `_validacao_ficou`, chamada por `validar_inline`. A ALLOWLIST recebe exclusivamente essa função, seguindo o precedente `_pela_decisao`. `app/chamados/views_cobrar.py:144-148`, `:234` e `app/chamados/tests/test_contract_leitores_vitalidade.py:298-301`.
- **D4:** adicionada `_BATIDAS_CRIADAS_NO_PAR` com `default=None`, conforme a declaração de produção. `app/chamados/tests/test_e4_backfill_porta_c3.py:642` e `app/chamados/services/materializacao.py:2073`.
- **D5:** diff restrito aos quatro arquivos autorizados, sem alteração de asserções ou escritores de banco. `git diff --check` passou. [nao verificado]

## Conferência do ambiente D4

O ambiente da linha 633 executa a materialização real pelo despacho da linha 662. O ramo `hora` consulta a ContextVar quando a batida declara `criada_neste_toque` (`app/chamados/services/materializacao.py:1692-1694`).

O ramo `data_hora` consome essa marca ao devolver o desfecho (`app/chamados/services/materializacao.py:1867`). O ambiente da linha 798 utiliza um dublê da materialização. Nenhuma segunda ContextVar foi necessária.

## RED-CERTO

| Cura | Mutação que desfaz a cura | Teste existente | [nao verificado]
|---|---|---|
| D1 | Remover `reaberta` de ESTADOS | `test_porta_validacao_pergunta.py:140` |
| D2 | Restaurar leitura da coluna crua (M7) | `test_e4c_f5_selo_catraca.py:340` |
| D3 | Restaurar o predicado dentro de `validar_inline` | `test_contract_leitores_vitalidade.py:366` |
| D4 | Remover a ContextVar do ambiente | `test_e4_backfill_porta_c3.py:753` |

Todos os testes acima estão em `app/chamados/tests/`. Execução após a cura e morte dos mutantes [nao verificado]. [nao verificado]

## Mutantes de x_2

Conferidos individualmente com `git apply --check --recount --unidiff-zero`.

| Mutante | Alteração | Aplica |
|---|---|---|
| M1 | Remover retorno `reaberta` (`app/chamados/services/validacao.py:888`) | Não, rc 1 |
| M2 | Restaurar desfecho antigo e ampliar condição de recusa (`app/chamados/services/validacao.py:892`, `:919`) | Sim, rc 0 |
| M3 | Restaurar cálculo antigo de pendentes (`app/chamados/views_cobrar.py:242`) | Sim, rc 0 |
| M4 | Remover motivos do aviso (`app/templates/chamados/partials/_lista_chamados.html:174`) | Sim, rc 0 |
| M5 | Informar reuso sem conferir materialização (`app/chamados/services/materializacao.py:2285`) | Sim, rc 0 |
| M6 | Ampliar classificação `NAO_GERA_BATIDA` (`app/chamados/catalogo/recusa.py:59`) | Sim, rc 0 |

### M1 atualizado

Aplicabilidade conferida, rc 0. Teste previsto `app/chamados/tests/test_validar_diz_o_desfecho.py:242`. Morte [nao verificado].

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -888,4 +887,0 @@
-        if DecisaoPergunta.composta(perg).validada_em is None:
-            _, irmas = separar_erros(erros, perg.pk)
-            return {'ok': False, 'estado': 'reaberta', 'desfecho': 'recusada',
-                    'msg': 'Pergunta reaberta: nada ficou validado.', 'erros': [], 'irmas': irmas}
```

### M7 — leitura crua da validação

Aplicabilidade conferida, rc 0.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -888 +888 @@
-        if DecisaoPergunta.composta(perg).validada_em is None:
+        if perg.validada_em is None:
```

Teste previsto para matar M7: `SeloCatracaTest.test_producao_sem_leituras_cruas`, em `app/chamados/tests/test_e4c_f5_selo_catraca.py:340`. A função `validar_pergunta` consta do universo do selo na linha 24. Morte [nao verificado].

## Prova

- Sintaxe por `ast.parse` nos quatro arquivos alterados: OK.
- `git diff --check`: OK.
- Suíte inteira e execução dos mutantes: [nao verificado]. [nao verificado]
- Certificação pelo Code e opus verificador: [nao verificado].

LEI-AKITA: origem=app/chamados/services/validacao.py::validar_pergunta, testemunha=DecisaoPergunta.composta, RED=app/chamados/tests/test_e4c_f5_selo_catraca.py:340, quem-mais-le=app/chamados/tests/test_porta_validacao_pergunta.py:164 e app/chamados/views_cobrar.py:144, juizes novos=0, padrao=juiz unico.

## 20/12 13:33 · sessao f20e5520e519 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir as duas candidatas com a sonda unica | onde: app/folha/fora_da_folha.py:141 e app/chamados/models.py:753

## 1. RAIOX-DIAS-DERIVA-FILA

### Já faz? Quanto afeta?

| Item de x_1:750 | Situação na cópia | Impacto por competência |
|---|---|---|
| Docstring | Desatualizada. Diz que `colabs` contém somente furos, mas inclui HE sem decisão. `app/folha/fora_da_folha.py:199,249-260` | Contar colaboradores e dias de HE retida. [nao verificado] |
| Relógio próprio | Persiste. `classificar_export` consulta a data corrente independentemente do `hoje` recebido pela segunda leitura. `app/folha/fora_da_folha.py:141-151,169`, `app/folha/export.py:1096,1433,1493` | Medir divergência na virada do dia pela função real `motivos_retencao_celula`. [nao verificado] |
| Leitura repetida | Persiste no preview, Raio-X e PDF. São duas chamadas à mesma autoridade. `app/folha/views.py:361,632,924`, `app/folha/fora_da_folha.py:125,151,169` | Contar colaboradores com `furo_espelho` e seus dias retidos. [nao verificado] |
| Legenda | Amarelo já significa outro dia retido. Vermelho ainda diz dia 100% em branco, embora o critério seja todos os marcos cobrados apagados. `app/folha/views.py:708,727`, `app/relatorios/furos.py:235-237` | Contar dias vermelhos com batida apurável na jornada. [nao verificado] |
| Dublê | Persiste. O teste fornece duas datas e simula contagem de sete dias. `app/folha/tests/test_raiox_dias_deriva.py:40-46` | Lacuna de teste. Impacto em produção [nao verificado]. |

### Origem, arquivos e veredito

- Docstring, legenda e dublê cabem em correções pequenas de documentação, apresentação e teste. `app/folha/fora_da_folha.py:199`, `app/folha/views.py:727`, `app/folha/tests/test_raiox_dias_deriva.py:40-46`.
- O relógio exige correção na autoridade do export. Já existe registro do mesmo defeito em **F5-RELOGIO-DO-EXPORT**. `app/docs/BACKLOG.md:1144`.
- A repetição pode ser eliminada fazendo a classificação devolver os dias que julgou. Cadastro não resolve essa duplicação. `app/folha/export.py:1096`, `app/folha/fora_da_folha.py:169`.

**Veredito: lista de ajustes pequenos e medição do relógio.** A abertura de obra depende do limiar de dez colaboradores ou de dinheiro incorretamente exportado, ambos [nao verificado].

Se atingir o limiar, incorporar a correção do relógio ao escopo já registrado de F5-RELOGIO-DO-EXPORT, coordenando com RC1-6-EXPORT-FILTRO-NO-JUIZ. `app/docs/BACKLOG.md:806,1144`.

## 2. O168-FILA-OPUS

| Item de x_1:1624 | Situação na cópia | Veredito individual |
|---|---|---|
| 1. Pai legado pula gate | Persiste. A categoria `disputa_supervisao` limita o gate. BUG31 ainda pode proteger os demais pais. `app/chamados/models.py:753-773`, `app/chamados/reconciliador.py:442-459` | Medir exposição e possibilidade real de fechamento. |
| 2. Conversa em dia trancado | Persiste. O juiz CSF usa `ignorar_tranca=True`. Existe encaminhamento para encerramento da competência. `app/ponto/supra_juiz.py:723-731`, `app/chamados/services/competencia_trancada.py:188-238` | Lista de passivo ao DP. |
| 3. Texto sem `respondida_em` | **Curado na cópia.** Retenção, validação e recusa compartilham o juiz que exige instante e texto. `app/chamados/models.py:2110-2134`, `app/chamados/juizes.py:1745-1754`, `app/chamados/services/validacao.py:774,987` | Fecha. |
| 4. Fix A rejeita justificativa pendente | Persiste como efeito possível da retratação CSF. `app/chamados/reconciliador.py:647-665`, `app/ponto/services/justificativa.py:453-482` | Medir e listar antes do `--executar`. |
| 5. `pais_segurados_pela_conversa` | Removido, conforme x_1 e lápide atual. `app/chamados/juizes.py:2813` | Fecha. |
| 6. Referência antiga | Sumiu do supra-juiz. Permanece nos registros de cortes. A referência funcional atual é `app/colaboradores/services/desligamento.py:285`. | Corrigir `app/docs/CORTES.md:587` e `app/docs/CORTES.json:1414`. |
| 7. Aval sem linha em CORTES | Continua sem registro pelo identificador informado em `x_1_backlog.txt:1624`. Conteúdo literal do aval [nao verificado]. | Pendência documental. |
| 8. Juiz sem linha própria | Registro canônico existe, mas a documentação contém apenas menção indireta. `app/core/juizes.py:317`, `app/docs/JUIZES.md:118` | Ajuste documental. |

O estado efetivamente implantado em produção, além do informado em x_1, é [nao verificado].

### Quanto afeta?

| Item | Dado disponível | Medição necessária |
|---|---|---|
| 1 | [nao verificado] | Pais legados vivos, conversa protegida e `reconciliaria()` verdadeiro, descontando a retenção BUG31. `app/chamados/models.py:712-716`, `app/chamados/reconciliador.py:442-459` |
| 2 | Quatro casos na frota v8 (`x_1_backlog.txt:1624`). Distribuição atual [nao verificado]. | Comparar `sem_veredito_entre` com e sem tranca e confirmar a competência trancada. `app/chamados/models.py:2102-2134`, `app/ponto/services/fechamento.py:1823` |
| 4 | 345 julgadas retratáveis, conforme `x_1_backlog.txt:1624`. Colaboradores, dias e rejeições efetivas [nao verificado]. | Cruzar `pode_executar_csf` com `pendentes_do_vinculo` e `retencao_da_retratacao`. `app/ponto/supra_juiz.py:777`, `app/ponto/services/justificativa.py:453`, `app/chamados/reconciliador.py:442` |

### Cabe na origem?

- **Item 1:** identificar corretamente o pai legado na origem do gate. `app/chamados/models.py:753-773`.
- **Item 2:** lista ao DP pela porta existente de competência trancada. `app/chamados/services/competencia_trancada.py:124-142,188-238`.
- **Item 3:** a origem já rejeita os pares ilegais. `app/chamados/services/fio.py:2065-2083`.
- **Item 4:** aviso de justificativas pendentes antes da execução. Eventual mudança de comportamento pertence à unidade de retratação. `app/chamados/reconciliador.py:562-665`.

**Veredito: lista/aviso para 1, 2 e 4, baixa de 3 e 5, documentação para 6, 7 e 8.** O limiar para obra envolvendo os itens 1 e 4 permanece [nao verificado].

## 3. Cruzamentos com obras vivas

| Arquivo solicitado | RAIOX | O168 | Obras com possível conflito na cópia |
|---|---|---|---|
| `app/folha/export.py` | Direto | — | COMPETENCIA-PAGA-UM-JUIZ, RC1-6-EXPORT-FILTRO-NO-JUIZ. `app/docs/BACKLOG.md:2546,806` |
| `app/folha/views.py` | Direto | — | RC1-6-EXPORT-FILTRO-NO-JUIZ. `app/docs/BACKLOG.md:806` |
| `app/ponto/services/fechamento.py` | — | Consulta da tranca | COMPETENCIA-PAGA-UM-JUIZ, INTERVALO-PRE-ASSINALADO-CONTRATO. `app/docs/BACKLOG.md:2546`, `app/docs/RELATO.md:3056` |
| `app/ponto/services/cartorio.py` | — | Consumidor do gate e da retratação CSF | DIA-DA-BATIDA-JUIZ-UNICO, ABONO-LE-O-CATALOGO. `app/ponto/services/cartorio.py:1139,1355-1365,1874`, `app/docs/RELATO.md:5141,1163` |

Demais arquivos que tocaria, conforme o resultado da medição:

- **RAIOX** — `app/folha/fora_da_folha.py` e `app/folha/tests/test_raiox_dias_deriva.py`.
- **O168** — `app/chamados/models.py`, `app/chamados/reconciliador.py`, `app/ponto/services/justificativa.py`, `app/docs/CORTES.md`, `app/docs/CORTES.json` e `app/docs/JUIZES.md`. APP-MENSAGENS-MSG-0 também tem alterações registradas no reconciliador e no serviço de justificativa. `app/docs/RELATO.md:1289,1609`.

A E4B-SCA-25-COBRANCA-INDEVIDA, relacionada à mesma unidade CSF, consta como pousada no registro da cópia. `app/docs/RELATO.md:2191`.

## 4. Sonda única

A sonda abaixo usa os juízes reais, agrupa pela competência da empresa e distingue exposição, divergência de relógio e justificativa potencialmente rejeitada. `app/ponto/services/passivo_s84.py:38-47`, `app/folha/export.py:879,1350`, `app/ponto/supra_juiz.py:777`.

Destinada a `bin/sonda_leitura.sh <arquivo.py>`, conforme `bin/sonda_leitura.sh:4-11,239-240`.

Adotei todo o estoque vivo para O168 e todas as competências com fechamento mensal para RAIOX, começando pelas mais recentes. O limite interno é de 450 segundos, com encerramento de emergência aos 495 segundos. Cobertura integral e duração real em produção [nao verificado]. Resultados parciais ficam identificados.

```python
import datetime as dt
import logging
import os
import re
import signal
import threading
from collections import Counter, defaultdict
from functools import cache

from django.db import connection
from django.db.models import Q, Count
from django.utils import timezone

from chamados.models import ChamadoColaborador, DisputaSupervisao
from chamados.catalogo.motor import VIVOS
from chamados.catalogo.furo_modulos import FURO_MODULES
from chamados.juizes import competencia_do_chamado, dia_do_fato
from chamados.reconciliador import retencao_da_retratacao

from escala.models import CelulaDia
from escala.services.regeneracao import janelas_de_regeneracao

from ponto.models import FechamentoMensal
from ponto.services.fechamento import periodo_trancado
from ponto.services.passivo_s84 import competencia_de
from ponto.services.justificativa import pendentes_do_vinculo
from ponto.supra_juiz import (
    _carregar_conversas_csf, pode_executar_csf,
)
from ponto.turnos import batidas_do_dia_turno

from folha.export import (
    classificar_export, janela_competencia,
    motivos_retencao_celula, competencia_entregue, partes_da_linha,
)
from relatorios.furos import furos_por_dia

logging.disable(logging.CRITICAL)

agora = timezone.now()
hoje = timezone.localdate(agora)
um_dia = dt.timedelta(days=1)

totais = defaultdict(lambda: (set(), set(), set()))
erros = Counter()
progresso = Counter()
falhas_globais = []
etapa = "inicio"


class Prazo(BaseException):
    pass


class SQLProibido(BaseException):
    pass


def somente_select(execute, sql, params, many, context):
    if (
        not re.match(r"^\s*SELECT\b", sql, re.I)
        or re.search(
            r"\bFOR\s+(UPDATE|NO\s+KEY\s+UPDATE|SHARE|KEY\s+SHARE)\b",
            sql, re.I,
        )
    ):
        raise SQLProibido()
    return execute(sql, params, many, context)


def prazo(*args):
    raise Prazo()


def prazo_duro():
    print("PARCIAL prazo_duro", dict(progresso), flush=True)
    os._exit(124)


def erro(fase, cid, exc):
    classe = type(exc).__name__
    erros[(fase, cid, classe)] += 1
    print("ERRO", fase, f"col{cid}", classe, flush=True)


def marca(tipo, cid, comp, dias=(), objetos=()):
    mes, ano = comp or (0, 0)
    colabs, colab_dias, ids = totais[(tipo, ano, mes)]
    colabs.add(cid)
    colab_dias.update((cid, d) for d in dias if d is not None)
    ids.update(objetos)


@cache
def trancada(emp_id, mes, ano):
    return periodo_trancado(emp_id, mes, ano) is not None


@cache
def matriculas_txt(emp_id, mes, ano):
    ed = competencia_entregue(emp_id, mes, ano, registro=True)
    return {
        p["matricula"]
        for linha in (ed.conteudo if ed else "").splitlines()
        if (p := partes_da_linha(linha)) and p["reg"] == "10"
    }


def consta_txt(c, comp):
    mes, ano = comp
    codigo = (c.codigo_dominio or "").strip()
    return (
        bool(codigo)
        and codigo.zfill(10) in matriculas_txt(c.empresa_id, mes, ano)
    )


def medir_o168():
    qs = ChamadoColaborador.objects.filter(
        status_local__in=VIVOS
    ).filter(
        Q(disputa_origem__isnull=False)
        | Q(categoria="disputa_supervisao")
        | Q(modulo_origem__in=FURO_MODULES)
    )
    cids = list(
        qs.order_by("colaborador_id")
        .values_list("colaborador_id", flat=True).distinct()
    )
    progresso["O168_colabs_universo"] = len(cids)

    for cid in cids:
        try:
            medir_o168_colab(qs, cid)
        except (Exception, SQLProibido) as exc:
            erro("O168", cid, exc)
        progresso["O168_colabs_tentados"] += 1


def medir_o168_colab(qs, cid):
    chs = list(
        qs.filter(colaborador_id=cid)
        .select_related("colaborador__empresa", "celula")
        .order_by("pk").distinct()
    )
    if not chs:
        return

    c = chs[0].colaborador
    pais = set(
        qs.filter(colaborador_id=cid, disputa_origem__isnull=False)
        .values_list("pk", flat=True)
    )
    conversas = _carregar_conversas_csf(
        [ch.pk for ch in chs], agora=agora
    )
    furos = [ch for ch in chs if ch.modulo_origem in FURO_MODULES]

    js_por_ch = defaultdict(set)
    for j, donos in pendentes_do_vinculo(furos).items():
        for ch in donos:
            js_por_ch[ch.pk].add(j.pk)

    dias = {ch.pk: dia_do_fato(ch, fortes=True) for ch in furos}
    celulas = {
        cel.data: cel
        for cel in CelulaDia.objects.filter(
            colaborador_id=cid,
            data__in={d for d in dias.values() if d is not None},
        )
    }
    regen = cache(lambda: janelas_de_regeneracao(cid))

    for ch in chs:
        pend = conversas[ch.pk]
        guarda = ch.tem_guarda_de_conversa_no_reconciliar()

        if pend and (ch.pk in pais or guarda):
            cc = competencia_do_chamado(ch)
            comp = (cc.mes, cc.ano) if cc else None
            dia = cc.dia if cc else None

            if ch.pk in pais and not guarda:
                marca("O1_pula_gate", cid, comp, [dia], [ch.pk])

                if ch.reconciliaria(agora=agora):
                    marca(
                        "O1_gate_fecha", cid, comp, [dia], [ch.pk]
                    )
                    ret = retencao_da_retratacao(
                        ch, via_reconciliar=True, agora=agora
                    )
                    if ret is None:
                        marca(
                            "O1_sem_retencao_BUG31",
                            cid, comp, [dia], [ch.pk],
                        )

            if guarda and comp and trancada(c.empresa_id, *comp):
                marca(
                    "O2_pai_trancado_com_conversa",
                    cid, comp, [dia], [ch.pk],
                )
                normais = DisputaSupervisao.sem_veredito_entre(
                    pend, ignorar_tranca=False, agora=agora
                )
                if not normais:
                    marca(
                        "O2_so_respostas_trancadas",
                        cid, comp, [dia], [ch.pk],
                    )

        if ch.pk not in dias or dias[ch.pk] is None:
            continue

        dia = dias[ch.pk]
        comp = competencia_de(dia, c.empresa)
        impedimentos = pode_executar_csf(
            ch, celulas.get(dia), agora=agora,
            janelas_regen=regen, motivos=True,
            quando_aplicavel=True,
        )

        if (
            impedimentos == ["CSF_COM_CONVERSA_PRESERVADO"]
            and trancada(c.empresa_id, *comp)
            and not DisputaSupervisao.sem_veredito_entre(
                pend, ignorar_tranca=False, agora=agora
            )
        ):
            marca(
                "O2_CSF_so_conversa_trancada",
                cid, comp, [dia], [ch.pk],
            )

        if impedimentos != []:
            continue

        marca("O4_CSF_elegivel", cid, comp, [dia], [ch.pk])

        js = js_por_ch[ch.pk]
        if not js:
            continue

        marca("O4_chamado_com_J_pendente", cid, comp, [dia], [ch.pk])
        marca("O4_justificativas_pendentes", cid, comp, [dia], js)

        if retencao_da_retratacao(
            ch, via_reconciliar=True, agora=agora
        ) is None:
            marca("O4_FixA_exposicao", cid, comp, [dia], js)
            if consta_txt(c, comp):
                marca("O4_exposicao_em_TXT", cid, comp, [dia], js)

            print(
                "LISTA_O4", f"col{cid}", dia.isoformat(),
                "ch", ch.pk, "just", sorted(js), flush=True,
            )


def classificar_lote(emp, mes, ano, fechs):
    """Bisseção apenas em caso de falha, para isolar o colaborador."""
    if not fechs:
        return

    try:
        itens = {
            i["colaborador_id"]: i
            for i in classificar_export(
                emp, mes, ano, fechamentos=fechs
            )
        }
    except (Exception, SQLProibido) as exc:
        if len(fechs) == 1:
            erro("RAIOX_classificar", fechs[0].colaborador_id, exc)
            progresso["RAIOX_tentados"] += 1
            return
        meio = len(fechs) // 2
        yield from classificar_lote(emp, mes, ano, fechs[:meio])
        yield from classificar_lote(emp, mes, ano, fechs[meio:])
        return

    for f in fechs:
        if f.colaborador_id not in itens:
            erro("RAIOX_item_ausente", f.colaborador_id, KeyError())
            progresso["RAIOX_tentados"] += 1
            continue
        yield f, itens[f.colaborador_id]


def medir_raiox():
    grupos = list(
        FechamentoMensal.objects
        .values("colaborador__empresa_id", "mes", "ano")
        .annotate(n=Count("pk"))
        .order_by("-ano", "-mes", "colaborador__empresa_id")
    )
    progresso["RAIOX_universo"] = sum(g["n"] for g in grupos)

    for g in grupos:
        mes, ano = g["mes"], g["ano"]
        fechs = list(
            FechamentoMensal.objects.filter(
                colaborador__empresa_id=g["colaborador__empresa_id"],
                mes=mes, ano=ano,
            ).select_related("colaborador__empresa").order_by("pk")
        )
        if not fechs:
            continue

        emp = fechs[0].colaborador.empresa
        ini, fim = janela_competencia(emp, mes, ano)

        for f, item in classificar_lote(emp, mes, ano, fechs):
            try:
                medir_raiox_item(f, item, ini, fim)
            except (Exception, SQLProibido) as exc:
                erro("RAIOX", f.colaborador_id, exc)
            progresso["RAIOX_tentados"] += 1


def medir_raiox_item(f, item, ini, fim):
    c = f.colaborador
    cid = c.pk
    comp = (f.mes, f.ano)
    motivo = item.get("motivo")

    marca("R_universo", cid, comp)

    if motivo == "he_sem_decisao":
        marca(
            "R_docstring_HE", cid, comp,
            [dt.date.fromisoformat(d["data"])
             for d in item["dias_he_sem_decisao"]],
        )

    borda = (
        ini <= hoje <= fim
        or ini <= hoje - um_dia <= fim
    )
    elegivel = (
        item["status"] == "entra"
        or motivo in ("furo_espelho", "nao_homologado", "he_sem_decisao")
    )
    if not elegivel or (motivo != "furo_espelho" and not borda):
        return

    motivos, dias = motivos_retencao_celula(
        c, ini, fim, hoje=hoje, com_dias=True
    )

    if motivo == "furo_espelho":
        marca(
            "R_leitura_repetida", cid, comp,
            [d["data"] for d in dias],
        )
        if dias:
            retidos = {d["data"] for d in dias}
            for dia, _, _, total in furos_por_dia(
                c, dias[0]["data"], dias[-1]["data"]
            ):
                if total and dia in retidos and batidas_do_dia_turno(c, dia):
                    marca("R_legenda", cid, comp, [dia])

    if set(item.get("motivos_espelho", ())) != set(motivos):
        marca(
            "R_divergencia_atual", cid, comp,
            [d["data"] for d in dias],
        )

    atual = {(d["data"], d["motivo"]) for d in dias}

    for nome, outro_hoje, dia_limite in (
        ("ontem", hoje - um_dia, hoje - um_dia),
        ("amanha", hoje + um_dia, hoje),
    ):
        if not ini <= dia_limite <= fim:
            continue

        outros_motivos, outros_dias = motivos_retencao_celula(
            c, ini, fim, hoje=outro_hoje, com_dias=True
        )
        outro = {(d["data"], d["motivo"]) for d in outros_dias}
        delta = {d for d, _ in atual.symmetric_difference(outro)}

        if delta:
            marca("R_relogio_" + nome, cid, comp, delta)
        if bool(motivos) != bool(outros_motivos):
            marca("R_gate_furo_" + nome, cid, comp, delta)
            if consta_txt(c, comp):
                marca("R_gate_em_TXT_" + nome, cid, comp, delta)


signal.signal(signal.SIGALRM, prazo)
signal.alarm(450)
vigia = threading.Timer(495, prazo_duro)
vigia.daemon = True
vigia.start()

try:
    with connection.execute_wrapper(somente_select):
        for etapa, medir in (
            ("O168", medir_o168),
            ("RAIOX", medir_raiox),
        ):
            try:
                medir()
            except (Exception, SQLProibido)

[truncado em 20000 de 21340 caracteres]

## 20/12 13:32 · sessao b547d27c4023 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar a sonda de impacto antes de decidir a jan4 | onde: app/docs/CORTES.md:744

O bloqueio é quantitativo. Os anexos contêm a decisão técnica e o diff da jan3, mas nenhuma contagem de colaboradores atingidos nas competências 10, 11 e 12 de 2026. O impacto em produção permanece [nao verificado].

## 1. D1 a D7 — produção e jan3

| Item | Comportamento da base atual | Efeito da jan3 e do contrato da jan4 |
|---|---|---|
| **D1 — atomicidade do dia** | Já existe transação por dia, mas o rollback exige `erros and not acoes`. Um ajuste parcialmente materializado pode sobreviver à recusa. `app/ponto/services/veredito_celula.py:365,490-535` | A jan3 transforma qualquer erro em rollback. A jan4 deve conservar essa garantia e a independência dos dias do lote. Anexo x_2, `app/ponto/views.py:3568-3580`. |
| **D2 — push à supervisão** | O detector envia sincronamente depois de abrir ou reencontrar o chamado. `app/ponto/management/commands/detectar_ausencias.py:749-799` | A jan3 amplia as situações de rollback, criando a possibilidade específica de desaparecer o chamado cujo endereço foi enviado. O `on_commit` pertence à jan4. Anexo x_2, `app/ponto/management/commands/detectar_ausencias.py:790-799`. |
| **D3 — push de disputa** | WebPush e FCM já são síncronos. O repasse pode notificar e a fábrica da célula silencia a emissão. `app/chamados/services/disputa_emissao.py:1148,1457-1459,2054-2086`, `app/chamados/services/fabrica_da_celula.py:219-222` | O rollback ampliado da jan3 alcança as escritas desse ato. A proteção dos dois transportes pertence à jan4. |
| **D4 — onboarding** | O sinal altera a instância do colaborador. A base já possui dois retornos com rollback e a view reutiliza a instância no lote. `app/colaboradores/signals.py:86-102`, `app/colaboradores/services/colaborador.py:126-135`, `app/ponto/services/veredito_celula.py:511-522`, `app/ponto/views.py:3568-3571` | A jan3 restaura os campos em um retorno. A jan4 completa a restauração no outro. Anexo x_2, hunk de `veredito_celula.py:509`. |
| **D5 — fixture real** | O produtor real já existe e se abstém nas condições previstas pela fábrica. `app/chamados/services/fabrica_da_celula.py:180-222` | Efeito direto em produção igual a zero. É correção da prova introduzida pela jan3. Anexo x_2, `test_guarda_f6_dia_julgado.py:73-93`. |
| **D6 — consulta por tentativa** | A testemunha consulta `competencia_fechada` com o dia declarado da pergunta. Na ausência dele, a guarda usa a competência física. `app/chamados/services/materializacao.py:913-934`, `app/chamados/juizes.py:346-350`, `app/ponto/janelas.py:87-104` | A jan3 consulta o juiz pela tentativa quando falta o dia declarado e recusa ajuste cujo dia continue desconhecido. A jan4 completa a prova desse ramo legado. Anexo x_2, hunks de `materializacao.py:924` e `janelas.py:84`. |
| **D7 — catraca** | `dia_posicional_completo` ainda seleciona marcas pelo dia civil. Seu consumidor produtivo é o reconciliador de turnos abertos. `app/ponto/propositor.py:341-369`, `app/chamados/reconciliador.py:84-116` | A jan3 passa a consultar o mapa do juiz e o universo apurável. A jan4 deve conferir a redução exata da catraca. Anexo x_2, hunk de `propositor.py:345`. |

### Catraca medida na cópia

Executei a função real `censo`, em leitura, sobre o código da cópia. [nao verificado]

| Contador | Resultado |
|---|---:|
| Pareadores fora do juiz | 9 |
| Derivações de dia fora do juiz | 47 |
| Derivação em `dia_posicional_completo` | 1 |

Fonte da medida executada: `app/core/medida_turno_do_par.py:425-453`, `app/ponto/propositor.py:364`.

O resultado esperado, se a jan3 remover exclusivamente aquele sítio, é **47 → 46** derivações, conservando 9 pareadores. A catraca da árvore com a jan3 aplicada permanece [nao verificado]. [nao verificado]

## 2. Medida de impacto

**Há uma trilha útil para D1.** O Resolver registra `acoes` e `erros` no mesmo registro de auditoria. Isso permite medir os atos parciais que sobreviveram na base atual. `app/ponto/services/veredito_celula.py:511-535`.

As recusas sem escrita ficam no log de arquivo, e os avisos de atos desfeitos carecem de trilha quantitativa. Portanto, os registros sobreviventes fornecem uma medida parcial do impacto histórico. `app/core/recusa_critica.py:16-22,65-78`, `app/docs/BACKLOG.md:2248`.

A sonda entrega, separadamente para cada competência:

| Item | Medida produzida | Limite e lacuna |
|---|---|---|
| D1 | Atos parciais persistidos, colaboradores, dias, minutos previstos e exposição à guarda F6 mista na virada | Universo de colaboradores, dias de competência e células existentes. Minutos efetivamente alterados por rollback [nao verificado]. |
| D2 | Chamados de batida ausente, colaboradores, dias e chamados sem dia forte | Chamados persistidos são o universo de URLs sobreviventes. Quantidade de envios, repetições e destinatários efetivamente atingidos [nao verificado]. |
| D3 | Disputas persistidas, perguntas datadas, órfãos que satisfazem hoje o predicado real de repasse e casos sem dia forte | Até dois acionamentos de transporte por execução do emissor, conforme `app/chamados/services/disputa_emissao.py:2074-2082`. Número histórico de execuções [nao verificado]. |
| D4 | Colaboradores com flag incompleta e login registrado, atos parciais que materializaram batida | Universo potencial do sinal. Alterações transitórias da instância após rollback [nao verificado]. |
| D5 | Zero efeito produtivo direto | Prova de teste, conforme anexo x_2. | [nao verificado]
| D6 | Acervo de perguntas de hora sem dia forte, perguntas vivas, consultas efetivamente alcançadas pela testemunha, resposta do juiz por tentativa e diferenças de veto | Universo das perguntas de hora existentes. Execuções anteriores do novo ramo da jan3 [nao verificado]. |
| D7 | Turnos atualmente abertos expostos ao coletor, completude atual, veto do reconciliador e minutos previstos dos dias envolvidos | Mudança de resposta produzida pelo coletor da jan3 [nao verificado]. |

Os minutos previstos são calculados pela função real `app/escala/utils.py:2395`. Eles expressam a jornada dos dias atingidos. O delta financeiro e os minutos efetivamente corrigidos permanecem [nao verificado].

## 3. Corte de 10 colaboradores

O corte exige menos de 10 colaboradores **e ausência de exportação errada** para reduzir a obra a lista ou aviso. `app/docs/CORTES.md:744`.

| Item | Decisão |
|---|---|
| D1 | Fica na jan4 se a medida atingir 10 colaboradores ou demonstrar exportação errada. |
| D2, D3 | Se D1 continuar, acompanham a cura do ato composto. O defeito preexistente também possui obra registrada, `O-OUTBOX-PUSH-ANTES-DO-COMMIT`. `app/docs/BACKLOG.md:2248`. |
| D4 | Acompanha D1 quando o rollback ampliado permanece no contrato. |
| D5 | Permanece como prova obrigatória das alterações correspondentes que forem mantidas. |
| D6 | Pode virar lista ao DP se o acervo efetivamente atingido estiver abaixo do corte e sem exportação errada. |
| D7 | Permanece como conferência estrutural da fatia que continuar. O objetivo vigente da DIA exige zerar a catraca. `app/docs/CORTES.md:778-784`. |

**Decisão quantitativa definitiva dos itens D1, D2, D3, D4 e D6 [nao verificado].** Encerrar o laço com uma classificação numérica agora seria preencher com suposição a lacuna que motivou esta leitura.

## 4. Sonda inteira

A porta correta é `bin/sonda_leitura.sh`, que configura a role `leitor` e executa o Django no schema `juliani`. O próprio wrapper mantém sua credencial e trilha de execução. `bin/sonda_leitura.sh:4-26,235-250`.

Salvando o bloco como `sonda_impacto_dia.py`, a execução é `timeout --kill-after=5s 525s bin/sonda_leitura.sh /tmp/sonda_impacto_dia.py`.

A sonda reserva 420 segundos para a leitura Python, limita cada consulta a oito segundos e informa cobertura incompleta quando interrompida. O tempo real sobre o banco de produção permanece [nao verificado].

```python
import datetime as dt
import hashlib
import json
import logging
import re
import signal
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from core.medida_turno_do_par import censo
from escala.models import CelulaDia
from escala.utils import minutos_previstos_do_dia

from chamados.catalogo.motor import COBRANCA
from chamados.juizes import (
    _dia_de_turno_da_pergunta,
    dia_do_fato,
    pergunta_respondida,
    pergunta_viva,
)
from chamados.models import (
    ChamadoColaborador,
    DecisaoPergunta,
    DisputaSupervisao,
    PerguntaDisputa,
)
from chamados.reconciliador import turnos_abertos_de
from chamados.services import materializacao
from chamados.services.disputa_emissao import (
    chamado_orfao_e_regularizavel,
)

from ponto import janelas
from ponto.models import Batida, FechamentoMensal, TurnoMaterializado
from ponto.propositor import dia_posicional_completo
from ponto.services.simular_dia import grade_dia, dia_perfeito
from ponto.services.veredito_celula import _marcos_do_dia, _abs_marcos
from ponto.turnos import dia_do_turno_da_batida


ANO = 2026
MESES = (10, 11, 12)
TZ = ZoneInfo("America/Sao_Paulo")
UM_DIA = dt.timedelta(days=1)
PRAZO = 420
MAX_IDS_ERRO = 3000

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
INICIO = time.monotonic()

# Formato realmente escrito pelo Resolver.
# app/ponto/services/veredito_celula.py:532-535
RE_AUDITORIA = re.compile(
    r"^veredito \S+ do colab #(\d+) em "
    r"(\d{4}-\d{2}-\d{2}):"
)

METRICAS_MINUTOS = {
    "D1_parcial",
    "D1_virada_guarda_mista_dia_incompleto",
    "D4_parcial_com_materializacao",
    "D6_tentativa_julgada",
    "D6_mudou_veto",
    "D7_turno_aberto",
    "D7_completo_hoje",
}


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
auditorias_invalidas = set()
avisos_internos = Counter()
cobertura = Counter()
contexto = [0, "inicio"]


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1
    if len(erros_colab) + len(auditorias_invalidas) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto
        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


# Evita que logs internos imprimam nomes, respostas ou outros textos.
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
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


def nova_metrica():
    return {
        "colabs": set(),
        "dias_fato": set(),
        "dias_referencia": set(),
        "registros": set(),
        "sem_dia_forte": set(),
    }


metricas = defaultdict(nova_metrica)
minutos = {}
cortes = {}
periodos = {}
fechamentos = {}
auditorias = defaultdict(list)
universo = defaultdict(Counter)
resultado_catraca = {}
total_colabs = 0
fim_normal = False
interrupcao = 0


def competencia(cid, dia):
    if dia is None:
        return None

    fim = janelas.periodo_apuracao_atual(
        dia, cortes[cid]
    )[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.month
    return None


def registrar(chave, cid, dia, registro, forte=True):
    mes = competencia(cid, dia)

    if mes is None:
        if forte:
            return
        # Coorte sem fato forte e sem referencia nas tres comps.
        mes = 0

    m = metricas[(mes, chave)]
    m["colabs"].add(cid)
    m["registros"].add(registro)

    if dia is not None:
        m["dias_referencia"].add((cid, dia))

    if forte and dia is not None:
        m["dias_fato"].add((cid, dia))
    else:
        m["sem_dia_forte"].add(registro)


def executar_etapa(cid, etapa, funcao, *args):
    contexto[:] = [cid, etapa]

    try:
        funcao(*args)
        cobertura[etapa] += 1
    except Exception:
        erro(cid, etapa)


def carregar_catraca():
    # Funcao real do detector estrutural.
    # app/core/medida_turno_do_par.py:447-453
    leitura = censo("/app")
    alvo = "ponto/propositor.py::dia_posicional_completo"

    for chave in ("pareadores", "derivacoes_de_dia"):
        itens = leitura[chave]["itens"]

        # A identidade ignora deslocamentos de linhas.
        # Conserva funcao, criterio, sitio e numero de ocorrencias.
        sem_alvo = sorted(
            (
                i["chave"],
                i["criterio"],
                i.get("sitio", ""),
                len(i["linhas"]),
            )
            for i in itens
            if i["chave"] != alvo
        )

        resultado_catraca[chave] = {
            "quantidade": leitura[chave]["numero"],
            "alvo": sum(i["chave"] == alvo for i in itens),
            "ocorrencias_alvo": sum(
                len(i["linhas"])
                for i in itens
                if i["chave"] == alvo
            ),
            "id_restante": hashlib.sha256(
                json.dumps(sem_alvo, sort_keys=True).encode()
            ).hexdigest(),
        }


def carregar_universo():
    global total_colabs, fechamentos

    cols = list(
        Colaborador.objects
        .select_related("empresa", "usuario")
        .order_by("pk")
    )
    total_colabs = len(cols)

    # Inclui inativos e vinculos antigos ainda existentes.
    # A view aceita datas explicitamente informadas.
    # app/ponto/views.py:3514-3543
    for c in cols:
        cid = c.pk
        corte = janelas.corte_da_empresa(c.empresa)
        cortes[cid] = corte

        periodos[cid] = {
            mes: janelas.periodo_apuracao(mes, ANO, corte)
            for mes in MESES
        }

        for mes, (ini, fim) in periodos[cid].items():
            n_dias = (fim - ini).days + 1
            universo[mes]["colabs_existentes"] += 1
            universo[mes]["colab_dias_calendario"] += n_dias

            # Coorte bruta atual do sinal S93, nao simulacao
            # de gravacao nem prova de que houve rollback.
            # app/colaboradores/signals.py:86-102
            if (
                not c.onboarding_completo
                and c.usuario_id
                and c.usuario.last_login
            ):
                universo[mes]["D4_flag_incompleta_com_login"] += 1
                universo[mes]["D4_dias_calendario_da_coorte"] += n_dias

    fechamentos = {
        (cid, ano, mes): status
        for cid, ano, mes, status in (
            FechamentoMensal.objects.filter(
                Q(ano=ANO, mes__in=MESES)
                | Q(ano=ANO + 1, mes=1)
            )
            .values_list("colaborador_id", "ano", "mes", "status")
        )
    }

    for (cid, ano, mes), status in fechamentos.items():
        if ano == ANO and mes in MESES and status == "exportado":
            universo[mes]["colabs_com_exportada_hoje"] += 1

    return cols


def carregar_auditorias():
    # Sem corte pelo instante do ato. Um ato posterior
    # pode referir-se a uma competencia anterior.
    qs = LogAuditoria.objects.filter(
        acao="veredito_celula",
        modelo="CelulaDia",
    ).order_by("pk").values_list(
        "pk", "descricao", "valor_depois"
    )

    for pk, descricao, depois in qs.iterator(chunk_size=500):
        cid = 0
        try:
            match = RE_AUDITORIA.match(descricao or "")
            if match is None:
                raise ValueError()

            cid = int(match.group(1))
            dia = dt.date.fromisoformat(match.group(2))

            if cid not in cortes:
                raise ValueError()

            if competencia(cid, dia) is None:
                continue

            if (
                not isinstance(depois, dict)
                or not isinstance(depois.get("acoes"), list)
                or not isinstance(depois.get("erros"), list)
            ):
                raise ValueError()

            auditorias[cid].append(
                (pk, dia, depois["acoes"], depois["erros"])
            )

        except Exception:
            auditorias_invalidas.add(pk)
            erro(cid, "auditoria")


def medir_d1(c):
    cid = c.pk

    # Efeito persistido, medido pela trilha do escritor.
    # app/ponto/services/veredito_celula.py:511-535
    for pk, dia, acoes, falhas in auditorias.get(cid, ()):
        registrar("D1_atos_auditados", cid, dia, pk)

        if acoes and falhas:
            registrar("D1_parcial", cid, dia, pk)

            if any(
                isinstance(a, str) and a.startswith("materializou ")
                for a in acoes
            ):
                registrar(
                    "D4_parcial_com_materializacao",
                    cid, dia, pk,
                )

    ini = periodos[cid][10][0]
    fim = periodos[cid][12][1]

    for pk, dia in CelulaDia.objects.filter(
        colaborador_id=cid,
        data__range=(ini, fim),
    ).values_list("pk", "data"):
        registrar("D1_celulas_existentes", cid, dia, pk)

    # Exposicao especifica a geometria de R1.
    # Usa os mesmos marcos, grade e F6 da producao.
    # Nao escolhe vencedor da simulacao nem escreve batida.
    for mes, (_, dia) in periodos[cid].items():
        if dia > HOJE:
            continue

        proxima = janelas.periodo_apuracao_atual(
            dia + UM_DIA, cortes[cid]
        )[1]

        status = fechamentos.get(
            (cid, proxima.year, proxima.month)
        )
        if status not in ("aprovado", "exportado"):
            continue

        _, marcos, pausas = _marcos_do_dia(c, dia)
        if not marcos:
            continue

        slots = _abs_marcos(dia, marcos, pausas=pausas)
        if not slots:
            continue

        vetos = [
            bool(janelas.competencia_fechada(
                c, ts, data_turno=dia
            ))
            for _, ts in slots
        ]

        if not any(vetos) or all(vetos):
            continue

        registrar("D1_virada_guarda_mista", cid, dia, dia)

        j0 = dt.datetime.combine(dia, dt.time.min, TZ)
        reais = list(
            Batida.objects.filter(
                colaborador_id=cid,
                timestamp__gte=j0,
                timestamp__lt=j0 + 2 * UM_DIA,
            ).order_by("timestamp")
        )

        marcas_grade, dd = grade_dia(
            c, reais, dia, agora=AGORA
        )

        if (
            dd.get("tipo_dia") == "trabalho"
            and not dia_perfeito(marcas_grade, dd)
        ):
            registrar(
                "D1_virada_guarda_mista_dia_incompleto",
                cid, dia, dia,
            )


def medir_d2_d3_chamados(c):
    cid = c.pk

    # Universo do detector e da cobranca atual.
    # app/ponto/management/commands/detectar_ausencias.py:790-831
    qs = ChamadoColaborador.objects.filter(
        colaborador_id=cid
    ).filter(
        Q(modulo_origem="batida_ausen

[truncado em 20000 de 34723 caracteres]

_5660 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
