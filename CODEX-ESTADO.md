# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 00:32** · publicado em **28/12/2026 00:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 00:32 · sessao 18e53232a096 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: abrir terceira e ultima volta | onde: x_1_aval.txt:1 [nao verificado]

ITENS: (1) verde — aval expresso; (2) verde — app/pautas/tests/test_contract_um_escritor.py:37; (3) verde — app/core/tests/test_selo_teste_sem_relogio.py:67; (4) verde — mesmo arquivo:72; (5) verde — app/core/tests/test_selo_diagrama_do_codigo.py:44.

**OBSERVACAO 1.** O aval amplia o teto de duas para três voltas exclusivamente para os cinco acertos, com releitura limitada a eles. O plano respeita esse alcance. (x_1_aval.txt:1; app/docs/CORTES.md:2295)

**OBSERVACAO 2.** A baixa da pendência está expressamente autorizada. Deve conservar motivo e ponteiro, conforme a O141. Todos os cinco acertos podem ser escritos pelo Codex construtor em cópia própria. (x_2_a_pergunta.txt:1; .claude/skills/relato-e-pendentes/SKILL.md:24-27; .claude/skills/codex-e-agentes/SKILL.md:36-44)

**OBSERVACAO 3.** O dublê de `ponto/` foi informado na pergunta que recebeu o aval. Registrar a exceção ao corte original. (x_2_a_pergunta.txt:1; app/docs/CORTES.md:2296)

**OBSERVACAO 4.** O gerador deve atualizar `ARQUITETURA.mmd` e `MAPA.md`. Os seis vermelhos correspondem aos cinco acertos descritos. (app/core/management/commands/gerar_diagrama.py:923; x_4_prova_do_core.txt:1-2)

**OBSERVACAO 5.** O rito inclui volta intermediária antes do verificador, checagem de import tardio antes da reserva da VM e certificação da inteira. (CLAUDE.md:150-153; app/docs/CORTES.md:2374; .claude/skills/paradas-e-avais/SKILL.md:16)

**OBSERVACAO 6.** A migration exige recibo `APROVA-DIFF` do opus final sobre a árvore juntada. A reversão, se necessária, inclui novo deploy. O opus final começa pela sonda do caso de origem na sombra. (.claude/skills/codex-e-agentes/SKILL.md:28-32; .claude/skills/raias-e-pouso/SKILL.md:62-64; CLAUDE.md:46-49)

**OBSERVACAO 7.** A cópia de leitura ainda contém a impressão antiga no template. A identidade da cópia 5a3405aec, a migration 0064, os resultados independentes das provas, o registro do novo aval nos documentos e o caso de produção ficam [nao verificado]. (app/templates/chamados/partials/_card_atendimento.html:53)

## 28/12 00:30 · sessao df371c4c1a69 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | proximo: Code acertar o registro CLASSIFICAR e certificar REDs, mutantes e suite | onde: app/core/tests/test_medida_turno_do_par.py:350

Construção dos quatro bloqueios entregue na cópia autorizada, sobre a BASE `9f55db86350908082c784790cc3899631b04cf0a`, sem commit.

## Decisões

- **D1 — B1.** Ocorrências independentes da sessão, gravadas pela porta `evento`. A integral confirma exclusivamente os UUIDs fotografados. `app/chamados/services/lista_resolver_lavrada.py:323–352,452–478`
- **D2 — B2.** HE dos recortes pendentes relida pela autoridade existente em cada GET autorizado. Recortes sem casos dispensam o enriquecimento. `app/chamados/services/resolver_lavrado.py:67–75`
- **D3 — B3.** Retirada de `AvisoResolver` da fotografia e das tabelas autorizadas para DML do E4B. `app/chamados/services/foto_e4b.py:18–27,220–223`
- **D4 — B4.** Empresas travadas em ordem crescente antes da propagação. A segunda trava ocupada produz recusa para tentar novamente. Fato e avisos permanecem no mesmo atomic. `app/chamados/services/limbo_folgas.py:94–122`
- **D5.** Testes vizinhos da cerca adequados ao corte x_1(4), conservando a recusa de DML próprio em terceiros. Censo estático conferido com 77 asserções. `app/chamados/tests/test_e4b_c4v7_memoria.py:434,503–528`

## REDs e mutantes literais

Motivos de queda previstos por leitura estática. Execução experimental **[nao verificado]**.

| RED | Queda esperada | Trecho vigente → mutante |
|---|---|---|
| B1 | A decisão da primeira aba reaparece após publicação intermediária. `app/chamados/tests/test_resolver_lavrado.py:440` | Substituir a condição de existência das falhas pendentes por `if False:`. `resolver_lavrado.py:134–137` |
| B1 — baixa | A fotografia intermediária confirma indevidamente a ocorrência posterior. Mesmo teste. | Substituir `falhas = list(falhas_resolver_pendentes().values_list('descricao', 'objeto_id')) if integral and aplicar else []` por `falhas = []` e o laço de baixa por `transaction.on_commit(lambda: [evento('resolver_aviso_confirmado', 'Resolver', uid, descricao=chave, estrito=True) for chave, uid in falhas_resolver_pendentes().values_list('descricao', 'objeto_id')])`. `lista_resolver_lavrada.py:452,475` | [nao verificado]
| B2 | HE ausente ou com 25 minutos diante do retrato confirmado de 35 minutos. `app/chamados/tests/test_resolver_lavrado.py:331` | Retorno atual → `return chamados + [l for l in linhas if l.tipo == 'he']`. `resolver_lavrado.py:75` |
| B3 — fotografia | Publicação concorrente causa recusa do ato legítimo. `app/chamados/tests/test_e4b_c4_orm.py:712` | Restaurar o import `AvisoResolver` e `guardar('avisos_resolver', AvisoResolver.objects.all(), lambda x: [])`. `foto_e4b.py:223,302` |
| B3 — DML | INSERT do próprio ato em aviso de terceiro deixa de causar rollback. Mesmo teste. | `('core', 'LogAuditoria'))}` → `('core', 'LogAuditoria'), ('chamados', 'AvisoResolver'))}`. `foto_e4b.py:27` | [nao verificado]
| B4 — dois aceites | Primeira empresa adquirida em ordem inversa. `app/chamados/tests/test_resolver_decide.py:1630` | `if len(empresas) > 1:` → `if False:`. `limbo_folgas.py:102` |
| B4 — editor | Espera concorrente introduz o ciclo de travas e compromete a recusa anterior à escrita. `app/chamados/tests/test_resolver_decide.py:1632` | `.select_for_update(no_key=True, nowait=True)` → `.select_for_update(no_key=True, nowait=False)`. `limbo_folgas.py:107` |

## Apetite conferido

| Arquivo sob `app/chamados/` | Linhas adicionadas |
|---|---:|
| `services/lista_resolver_lavrada.py` | 28 |
| `services/resolver_lavrado.py` | 19 |
| `services/foto_e4b.py` | 2 |
| `services/limbo_folgas.py` | 22 |
| **Produto** | **71/90** |
| `tests/test_resolver_lavrado.py` | 99 |
| `tests/test_e4b_c4_orm.py` | 55 |
| `tests/test_e4b_c4v7_memoria.py` | 15 |
| `tests/test_resolver_decide.py` | 86 |
| **Testes** | **255/255** | [nao verificado]

Contagem por `git diff --numstat`. AST dos oito arquivos e `git diff --check` conferidos.

## Leitores e escritores conferidos

- **B1:** GET passa de zero para um SELECT de ocorrências pendentes, acompanhado dos comandos de savepoint. O predicado utiliza os campos do índice existente de auditoria. A quantidade total de consultas do GET e o plano efetivo **[nao verificado]**. `app/core/models.py:349–376`, `app/chamados/services/resolver_lavrado.py:131–140`, `app/chamados/tests/test_resolver_lavrado.py:169`
- **B2:** GET conserva a leitura do resumo da Central e relê os retratos com pendentes, incluindo suas decisões atuais. `app/chamados/services/resolver.py:64–83`, `app/ponto/services/gestao_he.py:397–433,459–495`
- **B3:** a cerca continua usando o registro de DML da própria conexão. `app/chamados/services/foto_e4b.py:97–123`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:549–565`
- **B4:** a aquisição e o registro das travas usam a autoridade existente de entrega, antes de `salvar_tipo`. `app/folha/export.py:601–628`, `app/escala/services/cadastro_tipo.py:388–484`, `app/ponto/portas/celula.py:290–301`

## Adequações à proposta literal

O comparador existente fornece uma sessão como dicionário. Por isso a consulta B1 verifica `session_key` com `getattr`. O B2 também retorna antecipadamente quando a autoridade devolve zero casos, evitando apresentação desnecessária. `app/chamados/tests/test_resolver_lavrado.py:61`, `app/chamados/services/resolver_lavrado.py:67–75,131`

## Pendências da sessão

- **Registro estático:** `CLASSIFICAR` ainda enumera a conversão de datas retirada por B2. A igualdade exigida pelo selo prevê uma queda. O arquivo está fora dos oito autorizados nesta volta. `app/core/tests/test_medida_turno_do_par.py:350,631–633`
- Segurança concorrente quando também falha a auditoria de emergência **[nao verificado]**. `app/chamados/services/lista_resolver_lavrada.py:329–340`
- Certificação dos REDs, morte dos mutantes, suíte, paridade, rollback, matriz M04/M18/M22/M28 e custo efetivo dos GETs e decisões **[nao verificado]**. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:323, testemunha=app/chamados/services/resolver_lavrado.py:123, RED=B1–B4 conforme tabela, quem-mais-le=Central/cerca E4B/cadastro de escala, juizes novos=0, padrao=Single Source of Truth.

## 28/12 00:29 · sessao 43d2912b2a5b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | caso de origem: juiz sim, entrada nao, motor fora da entrada nao | leitores da entrada 27, mudam de numero 14 | produto 420 linhas, teste 380 | proximo: construtor da volta 1 | onde: app/ponto/turnos.py:1474 e app/ponto/motor_calculo_v2.py:3213

## 1. Caso de origem — col922, 20/12/2026

**A reunião correta da jornada permite que a conta atual do motor alcance 525,2 minutos trabalhados e zero de pausa paga.** A entrada ocorre depois do marco. Nenhum erro aritmético residual foi demonstrado para o par reunido. `app/ponto/motor_calculo_v2.py:1957,2016,3192-3232`.

### Da ata até o dinheiro

| Passo | Código | Consequência |
|---|---|---|
| 1 | `app/ponto/turnos.py:1669,1697` | A ata publica os papéis quando satisfaz suas guardas. |
| 2 | `app/ponto/turnos.py:873-895,1299` | O pareador recebe o papel e a indicação de borda externa. |
| 3 | `app/ponto/turnos.py:1474` | A ida à pausa, 06:05:33, está a 54min27s da saída prevista, 07:00. Falha a condição de distância superior a 90 min. |
| 4 | `app/ponto/turnos.py:1480` | O retorno, 07:05:05, também falharia, por estar a 5min05s da borda. |
| 5 | `app/ponto/turnos.py:1498` | Fecha o primeiro par às 06:05:33. |
| 6 | `app/ponto/turnos.py:308` | O retorno posterior às 07:00 deixa de receber o dia da véspera. |
| 7 | `app/ponto/motor_calculo_v2.py:556-563,587` | O motor recebe os papéis da ata e usa o mesmo pareador. |
| 8 | `app/ponto/adaptador_motor.py:80-81` | O período viaja com as pausas julgadas dentro dele. A pausa situada entre dois turnos fica fora. |
| 9 | `app/ponto/motor_calculo_v2.py:3206-3230` | O primeiro período ultrapassa seis horas e pode indenizar integralmente a pausa que ficou fora dele. |

O primeiro par mede 389min15s. É precisamente o trabalhado de 389,3 minutos informado para A. Sem intervalo reconhecido naquele par, o motor pode indenizar 60. `app/ponto/motor_calculo_v2.py:3210-3229`, dado x_6.

O candidato 2 continua sujeito à guarda `not borda_ata` introduzida em x_2, antes do trecho original de `turnos.py:1334`. Essa guarda impede a cura quando a ata chamou a ida à pausa de saída externa. O sinalizador efetivamente recebido nessa passagem está [nao verificado].

A conta B corresponde a 389min15s + 135min57s − 60min = **465min12s**. O desconto adicional está demonstrado pelo dado x_6. Seu ramo exato de execução, inclusive eventual pré-assinalação em `app/ponto/motor_calculo_v2.py:3197,2157-2217`, está [nao verificado].

### A conta de hoje com um único par

Adotando os marcos 23:00–07:00 informados nos anexos, pausa devida de 60 minutos, janela ativa, sem autorização adicional e a pausa real entregue pelo juiz:

| Operação | Resultado | Onde |
|---|---:|---|
| Entrada real e efetiva | 23:36:18 | `motor_calculo_v2.py:1957-1965` |
| Saída factual | 09:21:02 | `motor_calculo_v2.py:2016-2018` |
| Saída da base HE | 07:00:00 | `motor_calculo_v2.py:2016-2018` |
| Duração factual bruta | 584:44 | `motor_calculo_v2.py:3193` |
| Duração bruta da base | 443:42 | `motor_calculo_v2.py:3192` |
| Pausa factual | 59:32 | `motor_calculo_v2.py:3200-3210` |
| Pausa dentro da base | 54:27 | `motor_calculo_v2.py:3202,3211` |
| Trabalhado factual | **525:12** | `motor_calculo_v2.py:3220,3231` |
| Trabalhado da base HE | 389:15 | `motor_calculo_v2.py:3219,3232` |
| Suprimido calculado na base | 5:33 | `motor_calculo_v2.py:3213-3218` |
| Pausa indenizada, tolerância de 10 minutos | **0** | `motor_calculo_v2.py:3222-3229`, `app/docs/LEIS.md:80` |

A L-084 não afastaria a janela pelas duas pontas externas descritas, pois seus desvios são inferiores a três horas. `app/ponto/motor_calculo_v2.py:1808-1829,2321-2337`.

A configuração efetivamente utilizada na produção está [nao verificado].

**Há uma segunda guarda necessária na prova da origem.** Se `_periodos_pelo_marco` considerar válida uma ata encerrada às 06:05, poderá substituir novamente a jornada reunida. O filtro de `:726-744` examina apenas as marcas compreendidas no período que a ata declarou e a linha `:745` acrescenta esse período. Nesse cenário, reapareceria a conta de 389,3 minutos. A execução desse caminho na origem está [nao verificado]. `app/ponto/motor_calculo_v2.py:673-745`.

Por isso, o RED da origem deve passar pelo cálculo mensal real, além de testar o juiz isoladamente. Se a substituição pela ata persistir, a causa entra na lista do motor com essas linhas e a conta demonstrada. `app/ponto/motor_calculo_v2.py:2734-2742`.

## 2. Os cinco dias e os doze zerados

### Entrada antecipada

Os quatro dias de col923 demonstram a assimetria da janela. A cura é o quarto acerto do aval, em `_entrada_efetiva` e `_janela_do_par`. `app/ponto/motor_calculo_v2.py:1931-1969,2036-2044`.

| Dia | A | B | Gabarito | Causa de B |
|---|---:|---:|---:|---|
| col923 16/12 | 605,0 | 369,8 | 604:58 | Recorte de 235:12 até 23:30, mantendo pausa de 63 min. |
| col923 17/12 | 508,6 | 331,2 | 508:36 | 23:30–05:01:09. O período recortado fica abaixo de 360 min. |
| col923 18/12 | 494,8 | 340,1 | 494:49 | 23:30–05:10:05. Mesmo gatilho. |
| col923 19/12 | 523,6 | 337,4 | 523:39 | 23:30–05:07:26. Mesmo gatilho. |

Os números A e B são os fornecidos em x_6. As quatro contas reproduzem o mecanismo de `app/ponto/motor_calculo_v2.py:1969,3192-3221`. A confirmação do marco no DNA efetivo está [nao verificado].

A recuperação da entrada factual faz a duração integral voltar a ultrapassar 360 minutos. A pausa real volta a ser descontada pelo ramo existente, conservando a base financeira. `app/ponto/motor_calculo_v2.py:3206-3232`.

**col382, 20/12 — divergência entre anexos.**

- Gabarito: 573:58 brutos − 51:48 de pausa = **522:10**, indenização zero pela tolerância. `app/docs/LEIS.md:80,82`.
- Um par recortado pelo marco 23:50 produziria 303:58 até 04:53:58. É o mecanismo da entrada que o aval manda curar. `app/ponto/motor_calculo_v2.py:1969,3193,3206`.
- X_6 apresenta A = 304,0 e B = 522,2. X_7, caso 1, e `app/docs/RELATO.md:245` classificam o resultado em sentido contrário.
- Qual execução corresponde ao segundo candidato reancorado está [nao verificado]. O RED deve exigir o gabarito de 522:10 com um único par pertencente ao dia 20.

### Os doze dias zerados

| Pessoa | Dias | Trabalhado A informado |
|---|---|---|
| col499 | 17/09 | 720 |
| col642 | 15, 16 e 17/12 | 538, 533, 588 |
| col709 | 13/11 | 589 |
| col868 | 14, 16, 18, 22, 24, 26 e 28/11 | 741, 693, 703, 711, 567, 722, 708 |

Fonte dos valores: x_7, casos 2–6 e 9–15. O zero nasce pelo caminho abaixo.

1. X_2 acrescenta `_pausa_sem_batida.add(_d)` à guarda de abstinência de `app/ponto/turnos.py:1669`.
2. Publica essas datas em `out.atas_recusadas`, no trecho de `app/ponto/turnos.py:1741`.
3. O `__bool__` acrescentado após `:1559` deixa a recusa atravessar o `or None` de `app/ponto/motor_calculo_v2.py:559`.
4. `app/ponto/adaptador_motor.py:54-57,79-81` exclui o período inteiro.
5. `app/ponto/motor_calculo_v2.py:673,689-692` também descarta a recuperação pela ata.

**Cura dos doze:** retirar essas três adições do segundo candidato. Preservar a recusa verdadeira de propriedade concorrente em `app/ponto/turnos.py:1809-1816`.

O gabarito integral está [nao verificado] para dez desses dias. Para col868 em 16/11, o dado fornece 636:45 e pausa paga zero. Em 24/11, fornece 715:20 factuais e pausa paga zero. Recuperar o período é condição necessária para ambos. `app/docs/LEIS.md:80,82`, `app/ponto/adaptador_motor.py:79-81`.

## 3. Censo dos leitores da entrada efetiva

Contagem por unidade funcional de leitura ou publicação, agrupando as chamadas que produzem a mesma resposta. Inclui o escritor da janela e os consumidores até as rubricas financeiras.

**Exemplo comum aos dois motores:** turno cadastrado 23:00–05:00, batidas 22:30–04:30, previsto 360 min, sem pausa, sem feriado, sem HE autorizada ou declarada, piso inferior a 30. É o RED exigido pelo V2. `app/docs/CORTES.md:916`.

- T = trabalhado, 330 → 360 min.
- N = noturno relógio, 330 → 360 min.
- N legal, quando aplicável a hora reduzida, 377,14 → 411,43 min.
- H = base HE, 330 → 330 min.
- P = desconto de pontualidade, 0 → 0.
- E = pendência de HE, 30 → 30 min.

Essas respostas decorrem de `app/ponto/motor_calculo_v2.py:1931-2044,1400-1402,3188-3238,3647-3696`. Os valores são de leitura estática, execução [nao verificado].

| Nº | Leitor ou publicação | Onde | Hoje → depois |
|---:|---|---|---|
| 1 | Limite puro da entrada | `app/ponto/janela_he.py:107-136` | 23:00, 30 → iguais |
| 2 | `_entrada_efetiva`, limite financeiro | `app/ponto/motor_calculo_v2.py:1956-1969` | 23:00, 30 → iguais |
| 3 | `_janela_do_par` | `app/ponto/motor_calculo_v2.py:2036-2044` | **23:00 → 22:30, fora 30 → 0** |
| 4 | 12x36 | `app/ponto/motor_calculo_v2.py:3188-3238` | **T/N 330 → 360** |
| 5 | Comercial | `app/ponto/motor_calculo_v2.py:3647-3696` | **T/N 330 → 360** |
| 6 | Partido | `app/ponto/motor_calculo_v2.py:3336-3345` | 330 → 330 |
| 7 | Pontualidade por par | `app/ponto/motor_calculo_v2.py:3995-4006,3741,2441,2481` | P 0 → 0 |
| 8 | Carimbo do segmento efetivo | `app/ponto/motor_calculo_v2.py:2222-2230` | **23:00 → 22:30** |
| 9 | Base da HE | `app/ponto/motor_calculo_v2.py:289,2058-2063` | H 330 → 330, carimbo explícito |
| 10 | Split da HE noturna | `app/ponto/motor_calculo_v2.py:1144-1148` | HE 0 → 0 |
| 11 | Teto de pontualidade | `app/ponto/motor_calculo_v2.py:1400-1402` | Insumo 360 → 360 |
| 12 | HE e banco do Comercial | `app/ponto/motor_calculo_v2.py:3766,3899` | H 330 → 330 |
| 13 | Segmentos do calculador | `app/ponto/calculador/alimentacao.py:99,125,177-182` | **T 330 → 360**, H igual |
| 14 | Rubricas diárias | `app/ponto/calculador/alimentacao.py:625-635` e `app/ponto/calculador/regras.py:739-747` | **T/N 330 → 360**, H igual |
| 15 | Releitura do calculador | `app/ponto/calculador/periodo.py:664,778-797` | **T/N 330 → 360**, H/P iguais |
| 16 | Partição da folga | `app/ponto/calculador/regras.py:453` | Regra da folga igual |
| 17 | Recortes publicados | `app/ponto/janela_he.py:214-231` | **30 → 0** |
| 18 | Pontas exteriores | `app/ponto/janela_he.py:293,305-310` | E igual, **riscado 30 → 0** |
| 19 | Pontas vindas do relato | `app/ponto/janela_he.py:363-410` | Aviso por 30 min, 0 → 0 |
| 20 | Dias e resumo do espelho | `app/ponto/services/espelho.py:405-408,444,748-764` | E igual, **recorte 30 → 0** |
| 21 | Horas do espelho | `app/ponto/services/espelho.py:99-103,122-139` | **5,5 h → 6 h**, no recálculo |
| 22 | Calendário | `app/colaboradores/services/calendario.py:787-791,837-853` | **Riscado 30 → 0** |
| 23 | Gestão e decisão de HE | `app/ponto/services/he_pendente_lavrado.py:101-110`, `app/ponto/services/gestao_he.py:145-163`, `app/ponto/portas/he.py:178,297,317` | E 30 → 30 |
| 24 | Trava da folha por HE pendente | `app/folha/porta_export.py:192-203,548` | Mesma pendência e trava |
| 25 | Cadastro x realidade | `app/ponto/motor_calculo_v2.py:1910,1966-1968,3148` | 0 → 0, acima do teto segue o aviso |
| 26 | Tela do espelho e PDF | `app/templates/ponto/espelho.html:204,254`, `app/ponto/services/pdf_espelho.py:615-628,651-668` | **Riscado 30 → 0**, totais recalculados acompanham T/N |
| 27 | Folha e eventos | `app/ponto/services/fechamento.py:1233,1269`, `app/folha/export.py:461` | **T 5,5 h → 6 h**, N legal 6,29 h → 6,86 h |

**Saldo: 27 leitores/publicações, 14 com alteração numérica ou de sinalização.** A tabela identifica esses 14 em negrito. A apuração do que já está lavrado e exportado está [nao verificado].

O ponto delicado é o calculador: atualmente reconstrói a base da HE usando a entrada efetiva e a saída da base. Se só a entrada factual recuar, essa reconstrução incorpora os minutos recuperados à HE. `app/ponto/calculador/alimentacao.py:177-182`, `app/ponto/calculador/periodo.py:778-787`.

## 4. Os quatro acertos do candidato

### A1. Retirar a recusa introduzida no candidato 2

- `papel_por_minuto_da_ata`, `app/ponto/turnos.py:1669`. Hoje uma luz sem batida provoca `continue`. Preservar essa abstinência.
- `_PapeisDaAta`, `app/ponto/turnos.py:1556-1559`. Retirar o `__bool__` acrescentado em x_2.
- `app/ponto/turnos.py:1741`. Retirar a publicação de `_pausa_sem_batida` em `atas_recusadas`.
- Manter a recusa de propriedade real em `:1809-1816`.

### A2. Previsto mais 4 h vira aviso

| Função | Trecho atual | Mudança |
|---|---|---|
| `_teto_da_jornada` | `return (_prev_min * 60 + 4 * 3600, True)` | Número do aviso C9. `turnos.py:73-89` |
| `parear_turnos` | `if ... > _teto_fecho:` | Fechar até 26 h, com aviso quando exceder o previsto+4 h. `turnos.py:1440-1463` |
| `_fechar_aberto_com_saida_seguinte` | Limite de `_teto_s_da_jornada` | Empregar 26 h para o fechamento comprovado. `turnos.py:1071-1082` |
| `_fechar_aberto_na_pausa_sem_volta` | Mesmo limite | Empregar 26 h. `turnos.py:1162-1174` |
| `_cabe_na_jornada_da_vespera` | Limite consultado em `:237` | Ampliar associação somente quando houver prova de continuidade. `turnos.py:223-237,305-309` |

A última ressalva protege a associação da jornada diurna verdadeira de col616, que o teste de `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:77-84` mantém no dia correto.

Os limites menores que também interferem na continuidade são:

- 14 h alimentadas por `cont_max_s`, em `app/ponto/turnos.py:1329,1357,1481`, e na pré-marcação de `:393-465`.
- 90 min da borda, em `app/ponto/turnos.py:1417,1474,1480`.
- Saída absorvível como pausa, em `app/ponto/turnos.py:1482`, cuja função está em `:1234-1239`.
- Limites adicionais do próprio candidato, `min(cont_max_s, _teto_da_jornada(m, cont_max_s)[0])`, e o teto consumido pelo seu `segue`, em x_2.

O separador vigente é Base 3 h, Partido 0 h, Plantão 8 h. A pausa efetivamente declarada pela ata tem tratamento próprio, sem teto de pausa. O limite absoluto da jornada é 26 h. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.

O histórico, a consulta de turno vivo e `turnos_de_batidas` ainda alimentam defaults. Precisam consumir a classe pertinente, já selecionada pela geometria existente. `app/ponto/turnos.py:1544,1910,1962-1963,2315`, `app/ponto/motor_calculo_v2.py:835,3310,3956,4078-4155`.

O aviso C9 deve ler o carimbo do par fechado que ultrapassou o limite cadastral. Seu leitor atual procura um aberto e uma saída órfã. Corrigir também a descrição da lista. `app/ponto/turnos.py:172-222`, `app/ponto/services/teto_na_lista.py:68-105`, `app/escala/services/cadastro_realidade.py:105-107,431-443`.

### A3. Reconhecer a pausa que a ata marcou como borda

No candidato, substituir o veto absoluto:

```python
not borda_ata and not papeis[_i + 1][1]
```

A decisão deve acontecer antes do consumo de `_iv`, em `app/ponto/turnos.py:1334`, mediante a seguinte conjunção:

- Entrada comprovada, ida, retorno e saída posterior, em ordem estritamente crescente.
- Trabalho verificável antes da ida e depois do retorno.
- Vão interno positivo, dentro do separador da classe, ou pausa expressamente declarada.
- Mesma jornada e propriedade das marcas no vínculo pertinente.
- Extensão total até 26 h.
- Ausência de eco, par degenerado ou reivindicação concorrente verdadeira.
- Verificação das marcas seguintes, admitindo outra pausa antes da saída definitiva.

Essas condições usam as autoridades existentes de `app/ponto/turnos.py:124,393-465,1290-1334,1493-1498,1927-1963`, conforme `app/docs/PROMPTS.md:2852` e `app/docs/LEIS.md:119,121,155,158`.

Aplicar aos casos 86, 203 e 326, inclusive quando a ida foi chamada de saída externa. O fechamento posicional e os carimbos reconhecidos por `_pares_marcados` devem entregar a pausa ao adaptador. `app/ponto/turnos.py:621-684,781-870`.

Os nove vãos de aproximadamente dez horas já têm resposta em x_8: todos excedem os separadores da classe. Quatro reuniões integrais também ultrapassariam 26 h. A existência de uma pausa efetivamente declarada nesses dias está [nao verificado]. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.

### A4. Entrada simétrica à saída

Em `app/ponto/motor_calculo_v2.py:1969`, a entrada financeira ainda volta como `return marco, fora`.

Preservá-la para HE e pontualidade. Entregar a entrada factual, adicionalmente, aos cálculos de trabalhado e noturno, exclusivamente no 12x36 e Comercial cujo turno previsto cruza a meia-noite. `app/docs/CORTES.md:916`, `app/escala/servico_jornada.py:104`.

A base precisa representar suas duas pontas. Hoje o escritor deixa a base implícita quando `s_he == s`, o que também permitiria que uma antecipação recuperada virasse HE. `app/ponto/motor_calculo_v2.py:2047-2063`.

A recuperação factual e a base financeira devem descontar as respectivas partes da pausa, preservando os critérios existentes de indenização. O teto da pontualidade deve consumir o mesmo insumo anterior à cura. `app/ponto/motor_calculo_v2.py:1392-1402,3192-3232,3651-3692`.

## 5. Lista do motor, fora desta fatia

| Caso | Gabarito fornecido | Sítio do motor a investigar |
|---|---|---|
| col263 24/08 | Pausa gozada 59:48, paga zero | Gozo recortado pela base em `motor_calculo_v2.py:3211-3218,3676-3683`. |
| col911 08/09 | Devido 70, gozado 57:38, paga 12:22 | Mínimo cadastrado e recorte do gozo em `motor_calculo_v2.py:2129-2155,3213-3218`. |
| col788 19/12 | Gozo 47:33, paga aproximadamente 12,4 | Comercial testa seis horas após deduzir a pausa em `motor_calculo_v2.py:3677-3683`. |

O código do Comercial demonstra um defeito de gatilho possível: 400 minutos brutos menos 47:33 resultam em 352:27. A condição `duracao > 360` fica falsa, embora a jornada bruta ultrapasse seis horas. A duração bruta específica de col788 está [nao verificado].

Os valores devidos de col263 e col911 constam em x_3. Os marcos e a passagem efetivamente executada nesses dois dias estão [nao verificado].

Outros destinos:

- Eventual reencerramento da origem pela ata em `app/ponto/motor_calculo_v2.py:743-745`, se demonstrado após a cura do juiz.
- Os 14 lugares financeiros com reconstrução do dia e herança, incluindo `app/ponto/motor_calculo_v2.py:2798-2826`, conforme x_4 e x_5.
- Par contínuo atravessando vínculo, caso 185 de x_8. A lacuna já identificada fica pendente da decisão própria, pela L-085 e L-132. `app/docs/LEIS.md:119,155`.

## 6. BRIEF DO CONSTRUTOR

`PAPEL: construir`

`OBRA: DIA-DA-BATIDA-JUIZ-UNICO`

**APETITE:** volta 1 de 2. Teto de 420 linhas de produto e 380 de teste, contando adições e remoções desde BASE, inclusive o segundo candidato. É um orçamento proposto, tamanho final [nao verificado]. `CLAUDE.md:277-283`, x_1 item (4). [nao verificado]

`BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).`

Preencher os marcadores pela sessão construtora. A cópia de leitura fornecida não possui metadados Git acessíveis. HEAD e limpeza [nao verificado].

**CASO-DE-ORIGEM:** col922 em 20/12, 23:36:18–09:21:02, pausa 06:05:33–07:05:05. Um turno do dia 20, 525:12 trabalhados, zero de pausa paga. `app/docs/LEIS.md:80,82,119`.

**ARQUIVOS**

- `app/ponto/turnos.py`
- `app/ponto/motor_calculo_v2.py`, restrito à recuperação da entrada antes do marco e seus carimbos.
- `app/ponto/janela_he.py`, se a interface da janela exigir ajuste.
- `app/ponto/calculador/alimentacao.py` e `app/ponto/calculador/periodo.py`, para leitura das duas pontas.
- `app/ponto/services/teto_na_lista.py` e `app/escala/services/cadastro_realidade.py`, para o aviso C9.
- Testes abaixo. [nao verificado]

Escopo fundamentado em x_1 item (2), `app/docs/CORTES.md:911,916` e nos consumidores identificados na seção 3.

`leitores:`

Os 27 da seção 3. Os consumidores de C9 em `app/ponto/services/teto_na_lista.py:68-105` e `app/escala/services/cadastro_realidade.py:431-443`. Certificar os 14 leitores que mudam e a igualdade das respostas financeiras preservadas.

`escritores:`

- Papéis da ata: `app/ponto/turnos.py:1562,1741,1814`.
- Geometria, dia e carimbos da pausa: `app/ponto/turnos.py:319,1299,1498`.
- Aviso C9: `app/ponto/turnos.py:172`.
- Limite da entrada: `app/ponto/janela_he.py:107`.
- Segmentos factuais, base da HE e noturno: `app/ponto/motor_calculo_v2.py:2222,2047,1120`.

`decisoes:`

1. Aplicar x_2 e retirar sua publica

[truncado em 20000 de 28854 caracteres]

## 28/12 00:25 · sessao 73b611eb5402 · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal em 27 unidades funcionais, das quais 14 mudam o minuto, intervalo factual ou sinalização visual no exemplo controlado.

A alteração exige preservar a entrada financeira independente da entrada factual, incluindo os leitores do calculador e o saldo de banco do Comercial. `app/ponto/motor_calculo_v2.py:289,2037,2058,3766`, `app/ponto/calculador/alimentacao.py:177`, `app/ponto/calculador/periodo.py:778`.

O caso N12 exige preservar o insumo de 90 minutos da pontualidade e o desconto de 570 minutos quando o trabalhado passa de zero a 60. `app/ponto/motor_calculo_v2.py:1400`, `app/docs/RELATO.md:14003`.

Nenhuma construção ou execução de testes realizada. [nao verificado]

## 28/12 00:25 · sessao b48f9ee14da1 · - · - · origem=Ronald (tmux)

**Testes e sonda** [nao verificado]

- `test_janela_he_saida.py:82-105` altera 666→675 e 660→669 minutos trabalhados, preservando HE zero pela entrada antes do marco autorizada em `app/docs/CORTES.md:916`.
- `test_ramo2b_turno_que_cruza.py:109-117,291-302` altera 710→720, 746→748 e a soma de folha correspondente. `test_noturno_v4_janela_dia_do_turno.py:80-106` altera 720→725 e 746→748. Os controles diurnos permanecem.
- `test_ramo2b_c2h_saida.py:247-283` e `test_ramo2b_c2u_escopo.py:38-58` precisam distinguir trabalho factual, gozo de pausa e base financeira preservada. A volta anterior conservou os gatilhos 360/240 e o recorte da pausa em `_e_he` (`RELATO.md:4143`). A discrepância de pausa que exigir intervenção adicional pertence à lista do motor.
- `test_ramo2b_c2_base_da_he.py:492` precisa acompanhar eventual mudança de aridade, preservando as asserções. A ocorrência anterior produziu seis erros de fixture (`RELATO.md:4126`).
- N12: `test_o280_bateria_da_lei.py:5058-5078` verifica inversão e ausência de rubricas negativas. Acrescentar asserção explícita de antecipada 570 e trabalho factual 60. O teto anterior é 660−0−90=570 (`RELATO.md:14003`). O candidato anterior produziu indevidamente 600 (`RELATO.md:4186`).
- As catracas comparam contagens e sítios sem depender da linha física (`app/core/tests/test_medida_turno_do_par.py:558-577`, `app/ponto/tests/test_contract_no_batida_date.py:111-145,427-433`). Deslocamento simples passa.

**Medida:** `turnos_do_colab` (`turnos.py:1864`), `dia_das_batidas` (`:3041`), `intervalos_do_turno` (`:485`), `autoridade_do_periodo` (`services/espelho.py:1031,1262`) e `ResultadoMes.dia_da_jornada` (`motor_calculo_v2.py:321,3146`). Extrair trabalho, pausa descontada e indenizada por dia, incluindo `periodos_ft`. Comparar também `rubricas_por_dia` (`calculador/alimentacao.py:436`).

Para a frota, `recalcular_fechamento_mes` com `somente_leitura=True`, `lavrar_dias_pagos=False`, `propagar_falha=True` e mesmo `agora` nas duas versões (`services/fechamento.py:654-679`). Competência 09 excluída pelo aval. A execução em produção está [nao verificado].

BASE e estado limpo do Git estão [nao verificado]. A cópia fornecida não contém metadados Git acessíveis nesta leitura. Nenhum arquivo alterado.

## 28/12 00:25 · sessao 539b930d7b73 · - · - · origem=Ronald (tmux)

Leitura concluída, sem gravação.

- **Teto:** `app/ponto/turnos.py:73-89,1440-1463` transforma previsto+4 h em aviso C9, conservando 26 h. Os fechamentos posteriores em `:1071-1082,1162-1174` também precisam aplicar o limite de 26 h. A atribuição à véspera em `:237,305-309` exige preservar a guarda da jornada diurna de col616 (`test_o195_dia_do_turno_por_envelope.py:77-84`).
- **Continuidade:** retirar como separadores os vetos em `turnos.py:1329,1356-1362,1416-1418,1474,1480-1482`. Exigir quatro marcas ordenadas, trabalho antes e depois da pausa, separador por classe, vínculo único, 26 h e exclusão de ecos e pares degenerados. O candidato deve examinar eventual segunda pausa antes de determinar a saída definitiva.
- **Ata:** o candidato x_2 veta `not borda_ata`, impedindo 86, 203 e 326. A classificação atual está em `turnos.py:895,1299-1314`. Usar a prova completa de continuidade para reclassificar as marcas internas. Retirar a publicação adicional de `_pausa_sem_batida`, preservando a recusa de propriedade real em `:1809-1815`.
- **Classe:** o juiz histórico e vivo ainda recebem os defaults em `turnos.py:1910,1963,2315` e `:1544`. As classes e seus separadores já existem em `motor_calculo_v2.py:835,3310,3956`; a seleção por geometria está em `:4078-4155`.
- **C9:** adaptar o carimbo e seu leitor atual em `turnos.py:172-222` ao par fechado acima do previsto+4 h. A lista consome em `ponto/services/teto_na_lista.py:68-86`. Corrigir também os textos em `escala/services/cadastro_realidade.py:105-107,431-443`.
- **Testes que precisam revisão pela regra nova:** `test_col129_par_separado_pelo_teto.py:58-70,92-124`, `test_col129_teto_vira_lista.py:71-80,209-252`, `test_h_portao_teto_do_dia.py:32-36`, `test_o280_bateria_da_lei.py:2291-2320`, `test_saida_pela_posicao_entre_turnos.py:286-289`, `test_ultimo_dia_da_competencia.py:289-301`. As expectativas financeiras completas permanecem [nao verificado]. [nao verificado]
- **Guardas:** conservar `test_pausa_deslocada.py:46-66`, inclusive col301, cujo teste exige primeira saída fechada e admite uma jornada reunida fechada. Preservar `test_eco_flush_mesmo_turno.py:29-39`, pois o teto de identificação de eco não deve consumir a entrada verdadeira do dia seguinte. [nao verificado]

## 28/12 00:22 · sessao 78be514e4ee3 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: leitura da origem e brief do construtor | onde: x_1_aval.txt:5 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | QUEM E VEZ verde | ! DO MOTOR verde | EMENDA verde | Proibido verde. x_1_aval.txt:5-13. [nao verificado]

## DIVERGENCIA

Nenhuma regra viva não emendada apresentou conflito comprovado com o aval.

## OBSERVACAO

**1. Item (1) — verde.** Aproveitar o mapa, o parecer e os casos existentes é compatível com o DIA-TABELA-PAR-COM-DIA. Completar o censo dos leitores da entrada efetiva atende à LEI-AKITA 5. `app/docs/CORTES.md:1662`, `CLAUDE.md:22-23`.

**2. Item (2) — verde. Os cortes citados conferem.** [nao verificado]

- V6 mantém Base 3 h, Partido 0 h, Plantão 8 h e pausa declarada pela ata sem teto próprio. Previsto+4 h vira aviso e 26 h permanece como corte. `app/docs/PROMPTS.md:2852`.
- TETO-VIRA-AVISO reafirma essa regra mesmo após o encerramento da PAR. Nenhum corte posterior encontrado substitui esses limites. `app/docs/CORTES.md:911`.
- Os limites temporais valem dentro do mesmo vínculo. A troca de vínculo continua separando jornadas pela L-132. `app/docs/LEIS.md:155`.
- ENTRADA-IGUAL-SAIDA-V2 recupera trabalhado e noturno somente no 12x36 e Comercial que cruzam a meia-noite, preservando a regra de HE e pontualidade. `app/docs/CORTES.md:916`, `app/docs/PROMPTS.md:14`.
- A NOTURNO encerrou sem publicar essa cura. Seu encerramento não revogou a regra. `app/docs/BACKLOG.md:2165`, x_02_DUAS-RESPOSTAS-2612-0805.txt.

**3. Item (3) — verde.** Gabarito pela lei, frota pela função real, leitura cega das mudanças adicionais e exclusão da comp 09 são compatíveis com a L-110. O minuto de arredondamento vale para comparação, conforme o próprio aval. `CLAUDE.md:27-29,41-46`, `app/docs/LEIS.md:138`, `x_1_aval.txt:7`. A composição dos 174 casos está [nao verificado].

**4. Item (4) — verde.** O portão certifica o candidato em cópia. A origem que depender de intervenção no motor além da entrada exige causa demonstrada e registro. O portão do caso de origem para eventual pouso continua devido. `x_1_aval.txt:8,14`, `CLAUDE.md:47-49`. [nao verificado]

**5. Item (5) — verde.** Os lugares registrados somam 23: 2+1+14+3+1+1+1. A tolerância vem depois. Nenhuma dessas peças ganha construtor agora. `x_1_aval.txt:9`, `app/docs/BACKLOG.md:1870`.

**6. QUEM E VEZ e ! DO MOTOR — verdes. O Codex pode construir.**

- O aval explícito satisfaz a zona inviolável do motor. `CLAUDE.md:123`.
- O motor saiu expressamente da lista proibida ao Codex. `bin/codex_pergunta.sh:318-337`.
- O motor também está fora da lista fechada da cláusula pétrea. `CLAUDE.md:344-351`, `bin/codex_pergunta.sh:344-358`.
- O Codex construtor é o responsável pela implementação autorizada, inclusive em `janela_he.py` se necessário. `CLAUDE.md:329-335`, `x_1_aval.txt:6,11`.
- A precedência das obras em andamento e do ensaio da sombra permanece respeitada. `x_1_aval.txt:10`, `app/docs/BACKLOG.md:8-9`.

**7. Proibido — verde. Catracas.** [nao verificado]

- `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` conserva o nome antigo, mas compara contagens por função e padrão. O teste `test_MORDE_deslocar_ocorrencias_sem_mudar_contagem_passa` confirma expressamente que deslocar linhas passa. `app/core/tests/test_medida_turno_do_par.py:558-577`.
- A catraca de dia civil registra função, expressão AST e ordinal. Linhas físicas servem para diagnóstico. `app/ponto/tests/test_contract_no_batida_date.py:111-145,427-433`.
- A cópia deve preservar essas catracas. Se mudar efetivamente algum sítio registrado, composição ou contagem, o vermelho precisa ser apresentado ao Ronald. `app/core/tests/test_medida_turno_do_par.py:503-564`, `x_1_aval.txt:13`.
- O resultado dos testes sobre o candidato ainda está [nao verificado]. [nao verificado]

**8. EMENDA — verde. Registros anteriores encontrados:** [nao verificado]

- `app/docs/CORTES.md:1317,1330` devolvia herança à VAO e propositor à bateria V3. Emenda expressa em `x_1_aval.txt:12`.
- `app/docs/CORTES.md:1674` ainda menciona a herança com a VAO, no histórico da medida.
- `app/docs/BACKLOG.md:2441` já registra a transferência do sítio :2691 à DIA e mantém o restante da VAO condicionado ao 20/20. Compatível com a transferência parcial.
- A nova destinação consta no recorte vivo entregue. Outra linha vigente com comando contrário não foi encontrada. `x_13_recorte_vivo.md:2-7`.

**9. Efeito sobre outras obras.** A APOSENTA-ORACULO perde a espera pela INTERVALO e TOLERANCIA e passa a ser a peça posterior ao propositor. A parte restante da VAO conserva sua condição. Nenhuma outra construção é liberada ou estacionada pelo aval. `x_1_aval.txt:9,10,12`, `x_13_recorte_vivo.md:3-4`.

**10. Rito da execução.** Evidenciar RED antes da cura, executar a volta intermediária com os contratos estruturais e conferir o aviso C9, cujo leitor atual consome pares separados pelo teto. A suíte inteira e o opus final pertencem ao eventual pouso, sujeito a novo aval. `CLAUDE.md:22-23,150-154,176-177`, `app/docs/CORTES.md:910`, `app/ponto/services/teto_na_lista.py:68`, `x_1_aval.txt:14`.

## 28/12 00:21 · sessao 0418efc930d9 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

## TXT-RESCISAO-DOMINIO · E2a

**Implementação entregue na cópia, dentro do apetite.** Os itens A1–A7 estão contemplados no diff. A certificação fica pendente pelo rito RED-CERTO [nao verificado].

### Diff e inclusões

| Arquivo | Linhas incluídas |
|---|---:|
| `app/folha/models.py:270` | 3 |
| `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:120` | 2 |
| `app/folha/services/rescisao_veredito.py:60` | 87 |
| **Produto** | **92/200** |
| `app/folha/tests/test_rescisao_esquema.py:56` | 17 |
| `app/folha/tests/test_rescisao_veredito.py:41` | 10 |
| `app/folha/tests/test_rescisao_previa.py:1` | 165 |
| **Testes** | **192/200** | [nao verificado]

### Contrato entregue para E2b

- O participante guarda `recibo_previa` e tem unicidade condicional por pessoa, mês e ano. `app/folha/models.py:270-290`.
- `fotografia_rescisao(veredito)` devolve os valores cadastrais, recorte, linhas ordenadas, exclusões, situação e referências, normalizados para JSON. `app/folha/services/rescisao_veredito.py:60-98`.
- `recibo_da_previa(foto, *, correcao, confirmado, motivo)` conserva os cinco campos prescritos, incluindo o PK da versão-base ou `None`. `app/folha/services/rescisao_veredito.py:101-105`.
- A entrada travada aceita `conferir_acesso`, que recebe a pessoa relida e deve lançar exceção em caso de recusa. `app/folha/services/rescisao_veredito.py:223-244`.
- A opção interna `recibo_repeticao` recompõe a versão-base quando encontra o recibo completo no sucessor vigente. O retorno `sucessor_recomposto` identifica o participante cuja cópia guardada E2b poderá entregar após conferir a fotografia e `pode_gerar`. `app/folha/services/rescisao_veredito.py:146-156,215`.

### RED e mutantes literais

Motivos esperados por inspeção da base. Execução do RED e morte dos mutantes [nao verificado].

| Teste | RED esperado na BASE | Defeito a plantar | [nao verificado]
|---|---|---|
| `test_banco_recusa_duas_rescisoes_vigentes` | Admite 05/12 e 10/12 simultaneamente. | `fields=('colaborador', 'mes', 'ano')` → `fields=('colaborador', 'data_demissao')`. `app/folha/models.py:288`. |
| `test_migration_preserva_acervo_mensal` | Recibo ausente no esquema. | Retirar `('recibo_previa', models.JSONField(default=dict)),`. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:132`. |
| `test_foto_exclusoes_e_situacao` | Fotografia inexistente. | `return foto` → `return foto['linhas']`. As fotografias com exclusões diferentes ficam iguais. `app/folha/services/rescisao_veredito.py:98`. |
| `test_foto_preserva_identidade_e_ordem` | Fotografia inexistente. | `linhas=list(montagem['linhas'])` → `linhas=sorted(montagem['linhas'])`. Altera a ordem apresentada. `app/folha/services/rescisao_veredito.py:82`. |
| `test_recompor_primeira_emissao_respeita_marca` | Recomposição inexistente. | `correcao=recibo['correcao']` → `correcao=True`. A primeira solicitação passa indevidamente pelas condições de correção. `app/folha/services/rescisao_veredito.py:156`. |
| `test_recompor_versao_vencida` | Recomposição inexistente. | `vigente.pk == sucessor.pk` → `True`. Um recibo vencido volta a identificar sucessor recomposto. `app/folha/services/rescisao_veredito.py:149`. |
| `test_autorizacao_apos_releitura` | Entrada sem suporte à conferência de acesso. | Retirar o bloco `if conferir_acesso is not None:` com sua chamada. A ordem esperada falha. `app/folha/services/rescisao_veredito.py:242-243`. |

### Guardas

- Contrato dos campos, substituição de data, unicidade física e reaplicação da migration. `app/folha/tests/test_rescisao_esquema.py:56-209`.
- Fixtures de x_7 adaptadas, incluindo preferência pela mesma data e outra competência. `app/folha/tests/test_rescisao_veredito.py:141-226`.
- Leitura repetível, ordem de trava e leitor E1 preservados. `app/folha/tests/test_rescisao_veredito.py:297-320`, `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:169-179`.

A análise sintática por AST dos seis arquivos e a conferência de espaços do diff passaram. Suíte, RED executado, mutantes, aplicação física da migration, acervo intermediário e os dois vermelhos herdados permanecem [nao verificado]. [nao verificado]

**Pendente de certificação pelo Code e pelo opus final**, conforme `app/docs/LEIS.md:149`.

## 28/12 00:20 · sessao bd4af40d637a · - · - · origem=Ronald (tmux)

RESUMO: achado | casos 31 | acerta 0 | erra 0 | so a medida 31 | sem resposta 0 | proximo: completar os insumos de D1 e D2 e conferir D8 e D9 | onde: app/ponto/turnos.py:1890

A prova aritmética foi possível em vários casos. A prova integral da atribuição, da pausa e dos minutos depende dos insumos indicados na última coluna. Os resultados dos candidatos anteriores constam de x_3. O resultado do desenho único em execução está [nao verificado].

## 1. Prova dos 31 casos

As respostas legais e as marcas foram extraídas dos anexos fornecidos. Os minutos precedidos de `≈` foram calculados pelas marcas sem segundos.

| ID | Pessoa | Dia | A lei manda | O desenho dá | Passo | Veredito | O que falta |
|---|---|---|---|---|---|---|---|
| 22 | col1069 | 08/12/26 | CADASTRO. Primeiro par em 08/12, retorno em 08 ou 09/12. LEIS.md:118–119 | Se contínuo, jornada de 08/12, pausa de 71 min e ≈643 min líquidos. | D1–D3, D6. turnos.py:1474 | SO A MEDIDA | DP: marcos reais, classe e papéis. |
| 23 | col1069 | 09/12/26 | CADASTRO. Retorno pertence a 08 ou 09/12. LEIS.md:118–119 | Se contínuo, 01:05–05:58 pertence a 08/12. Se separado, D6 julga o segundo par. | D1–D3, D6. turnos.py:308 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 24 | col1102 | 18/12/26 | BATIDA. Confirmar par de seis minutos e a propriedade do retorno. LEIS.md:78,119 | Par de seis minutos potencialmente válido. Vão de 8h15 até 18:56. Jornada noturna possível de ≈659 min, pausa 60. | D1–D3, D5–D6. turnos.py:124,1493 | SO A MEDIDA | DP: validade do par curto, ata, classe e marcos noturnos. |
| 25 | col1102 | 19/12/26 | CADASTRO. Retorno 01:00–06:55 pertence a 18 ou 19/12. LEIS.md:118–119 | Se contínuo, entrega os 355 min da segunda perna a 18/12. | D1–D3, D6. turnos.py:308,1474 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 26 | col1102 | 20/12/26 | CADASTRO. Dia do retorno pendente. Pausa paga 0. LEIS.md:80,119 | Se contínuo, reúne em 20/12. Gozo 59,4 min, indenização 0 se devido 60. Alvo trabalhado 654,7 min. | D3, D6–D9. motor_calculo_v2.py:3206–3230 | SO A MEDIDA | DP: cadastro real. Classe, devido e preservação de HE e descontos zerados. |
| 27 | col1102 | 22/12/26 | CADASTRO. Retorno pertence a 22 ou 23/12. LEIS.md:118–119 | Se contínuo, jornada de 22/12, pausa ≈61 min, líquido ≈654 min. | D1–D3, D6. turnos.py:1474 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 28 | col114 | 04/11/26 | DECIDIDO. Quatro marcas da jornada de 04/11. LEIS.md:82,119 | Se contínuo, um par 12:50–21:11, pausa 60 e líquido 441 min. | D1–D3, D6–D7. turnos.py:1474 | SO A MEDIDA | Classe e reconhecimento das marcas internas como pausa. |
| 43 | col174 | 24/10/26 | x_4: possível entrada esquecida, chamado pede entrada e folha segura após condição do DP. LEIS.md:652 | Jornada de 24/10 em aberto. Se confirmados os papéis, pausa 59:34, trecho comprovável 85:46, indenização 0. | D2–D4, D6–D7. turnos.py:1669 | SO A MEDIDA | DP: limpeza da lista, entrada real e confirmação dos papéis. |
| 44 | col174 | 25/10/26 | Trabalhado 0 de pares fechados, pausa indenizada 0. Entrada de 26/10 02:27:46 em aberto. LEIS.md:119,122,131 | Conserva a entrada aberta em 25/10 pelos marcos 21:00–05:00, se confirmada sua propriedade. | D2, D5–D7. turnos.py:308,1504 | SO A MEDIDA | Ata e confirmação de que as marcas vizinhas pertencem às outras jornadas. |
| 45 | col174 | 26/10/26 | x_4: entrada esquecida possível. A E de 26/10 pertence a 25/10. LEIS.md:119,652 | Se confirmada a entrada esquecida, jornada de 26/10 em aberto, pausa 60:43, trecho comprovável 80:44, indenização 0. | D2–D6. turnos.py:223,1669 | SO A MEDIDA | DP: entrada real, lista limpa e propriedade das marcas. |
| 46 | col174 | 01/11/26 | x_4: possível entrada esquecida. Cinco marcas anteriores pertencem a 31/10. LEIS.md:119,652 | Se confirmados os papéis, dia 01/11 em aberto, pausa 59:59, trecho comprovável 81:47, indenização 0. | D2–D4, D6–D7. turnos.py:1669 | SO A MEDIDA | DP: entrada real, lista limpa e papéis das duas E anteriores. |
| 47 | col174 | 14/11/26 | Madrugada seguinte pertence a 14/11. LEIS.md:119 | D3 elimina o veto C1. Pode reunir a cauda 05:30–06:33 no dia 14. | D3, D6. turnos.py:1474 | SO A MEDIDA | Entrada, demais marcas, classe e ata. |
| 50 | col220 | 10/11/26 | Trabalhado 430:26, pausa indenizada 0. LEIS.md:80,158 | Se aplicável a saída posicional, 486:04 − 55:38 = 430:26 no dia 10. | D3–D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Ata, classe, devido e alcance da janela. |
| 51 | col220 | 12/11/26 | Trabalhado 421:22, pausa indenizada 0. LEIS.md:80,158 | Saída posicional às 06:00:20, se comprovada. Líquido 481:09 − 59:47 = 421:22. | D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Papéis, classe, devido e marcos externos. |
| 52 | col220 | 19/12/26 | Trabalhado 487:56, pausa indenizada 0. LEIS.md:80,158 | Se reconhecida a saída posicional, 569:39 − 81:43 = 487:56 no dia 19. | D3–D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Ata, classe, marcos e propriedade das três marcas anteriores. |
| 56 | col278 | 06/11/26 | DECIDIDO. Quatro marcas no dia 06. Pausa paga 0. LEIS.md:80,82,158 | Se contínuo, pausa 60 e líquido factual ≈426. Pode retirar os 60 min indenizados indevidamente. | D3–D4, D7–D9. motor_calculo_v2.py:3673–3690 | SO A MEDIDA | Classe, devido, janela e preservação dos 410,5 min, HE e descontos zerados. |
| 71 | col474 | 17/12/26 | Trabalhado 504:56, pausa indenizada 0. Madrugada pertence a 17/12. LEIS.md:80,119 | Se contínuo, 564:58 − 60:02 = 504:56 no dia 17. | D3, D6, D8–D9. turnos.py:1474 | SO A MEDIDA | Classe, ata, devido e janela. |
| 72 | col474 | 18/12/26 | DECIDIDO. Madrugada pertence a 17/12. Noite pertence a 18/12. LEIS.md:82,119 | Se contínuo, separa as noites pelo vão de 14h34 e reúne cada pausa de 60 min. | D1–D3, D5–D6. turnos.py:1453,1474 | SO A MEDIDA | Classe e confirmação dos papéis internos nas duas noites. |
| 73 | col474 | 19/12/26 | Ficha: LEI NAO RESPONDE sobre união em folga. x_4: separador por classe resolve condicionalmente. PROMPTS.md:2852 | Em Base ou Plantão, jornada de 19/12, pausa 60 e líquido ≈509 min. Partido separa. | D1–D3, D6. turnos.py:1283 | SO A MEDIDA | Classe, papéis e vínculo da folga. |
| 74 | col474 | 20/12/26 | Ficha: LEI NAO RESPONDE sobre retorno da folga. Noite de 20/12 pertence a 20/12. LEIS.md:119, PROMPTS.md:2852 | Em classe contínua, madrugada em 19/12 e noite em 20/12, cada pausa de 60 min. | D1–D3, D6. turnos.py:1283,1474 | SO A MEDIDA | Classe, ata e vínculo da jornada anterior. |
| 75 | col474 | 21/12/26 | DECIDIDO. Madrugada pertence a 20/12, noite a 21/12. LEIS.md:82,119 | Se contínuo, duas jornadas separadas, cada uma com ≈506 min líquidos e pausa de 60. | D1–D3, D5–D6. turnos.py:1474 | SO A MEDIDA | Classe, ata e propriedade das marcas na virada da competência. |
| 76 | col474 | 22/12/26 | DECIDIDO. Marcas pertencem a 21/12. Nenhuma jornada iniciada em 22/12. LEIS.md:119 | Se contínuo, entrega 01:00–05:00 à jornada de 21/12, com pausa de 60. | D3, D6. turnos.py:308,1474 | SO A MEDIDA | Classe, ata e confirmação da continuidade. |
| 78 | col502 | 01/10/26 | Trabalhado 435, pausa 86, atraso 5, antecipada 0. LEIS.md:113,158 | Se contínuo, 521 − 86 = 435 min. D8 aplica teto da pontualidade. | D3–D4, D7–D9. motor_calculo_v2.py:1402 | SO A MEDIDA | Classe, marcos e previsto para provar atraso 5 e antecipada 0. |
| 79 | col502 | 01/12/26 | Trabalhado 599:41, pausa indenizada 0. Conta desde 07:00. LEIS.md:80,82,117 | Com janela diurna aplicável, 660:06 − 60:25 = 599:41. | D3–D4, D7–D9. motor_calculo_v2.py:1931,3673 | SO A MEDIDA | Classe, marco de saída, configuração da janela e apuração da pontualidade. |
| 80 | col532 | 26/09/26 | Trabalhado 285, pausa 0, atraso 0, antecipada 0. LEIS.md:121,158 | Par 07:00–11:45 mede 285 min se válido. D8 julga as pontas. | D2, D6, D8. motor_calculo_v2.py:1748 | SO A MEDIDA | Papéis, marcos e previsto do dia. |
| 134 | col820 | 31/08/26 | BATIDA. Jornada identificável em 31/08. Fronteira anterior incerta. LEIS.md:119,121–122 | E de 30/08 22:00 até 01/09 00:01 excede 26 h. Grupo de 31/08 pode formar 420 min líquidos, pausa 60. | D2–D3, D5–D6. turnos.py:390,1453 | SO A MEDIDA | DP: saída de 30/08 e confirmação da entrada de 31/08. Classe e ata. |
| 135 | col820 | 01/09/26 | DECIDIDO. Trabalhado 419:58, pausa indenizada 0, jornada de 01/09. LEIS.md:80,119 | Com D8 aplicável, 480:13 − 60:15 = 419:58. Separam os grupos vizinhos. | D3, D6, D8–D9. CORTES.md:916, motor_calculo_v2.py:3193 | SO A MEDIDA | Classe abrangida por D8, ata e devido. |
| 136 | col820 | 06/09/26 | DECIDIDO. Jornada de 06/09, folga trabalhada. LEIS.md:117,119 | Se contínuo, pausa ≈62 e líquido ≈408 min. Folga confirmada dispensa janela. | D1–D3, D6–D8. motor_calculo_v2.py:1778 | SO A MEDIDA | Classe, papéis e confirmação do previsto zero. |
| 139 | col849 | 13/12/26 | Trabalhado 263, pausa 54, atraso 0, antecipada 157. LEIS.md:113,158 | Se contínuo, 317 − 54 = 263 min. Teto seria 157 com previsto líquido de 420. | D3–D4, D8–D9. motor_calculo_v2.py:1402 | SO A MEDIDA | Classe, marcos, previsto e cálculo da antecipada. |
| 143 | col911 | 08/09/26 | DECIDIDO. Todas as marcas no dia 08. Pausa paga 12,4 min. LEIS.md:80,119,158 | Com devido 70 e gozo 57:38, D9 entrega 12:22, ou 12,4 min arredondados. | D3–D4, D7–D9. motor_calculo_v2.py:3681–3690 | SO A MEDIDA | Classe, ata, janela e preservação dos 461,2 min trabalhados, HE e descontos zerados. |
| 159 | col946 | 06/10/26 | CADASTRO. Jornada de 06/10. Faltam marcos reais da pausa. LEIS.md:119 | Se contínuo, grupo 12:57–21:23, pausa ≈71, líquido ≈435 min. | D1–D3, D6–D7. turnos.py:1474 | SO A MEDIDA | DP: marcos reais da pausa, classe e ata. |

Nos casos 73 e 74, o separador da V6 esclarece a pergunta registrada na ficha. A resposta individual depende da classe e dos papéis, conforme x_4, seção 4. Por isso ambos ficam em **SO A MEDIDA**. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:121`.

## 2. Conferência das contas financeiras

| Caso | Diferença que o desenho precisa resolver | Condição a conferir |
|---|---|---|
| 26 | Pausa paga 60 → 0. Trabalhado 654,7 preservado. | D9 recebe o gozo real e D8 conserva as pontas pertinentes. motor_calculo_v2.py:3193–3230 |
| 56 | Pausa paga 60 → 0. Trabalhado 410,5 preservado. | D9 reconhece a pausa deslocada. D8 mantém a janela diurna. motor_calculo_v2.py:3638–3690 |
| 79 | Pausa paga 60 → 0. Trabalhado 593 → 599,7. Desconto 9,8 → 3,1, conforme o candidato medido. | Entrada efetiva às 07:00 e recálculo da pontualidade. motor_calculo_v2.py:1969,1402 |
| 143 | Pausa paga 70 → 12,4. Candidato 1 entregou 21,2. Trabalhado de referência 461,2. | D9 utiliza os 57:38 efetivamente gozados. motor_calculo_v2.py:3681–3690 |

A confirmação desses valores para o desenho único está [nao verificado].

## 3. ERRA e PIORA

**Nenhum ERRA ou PIORA integral demonstrado neste lote.** As divergências numéricas dos candidatos estão em x_3. A execução dos nove passos ainda está [nao verificado].

## 4. Passos que ficaram ambíguos

| Passo | Ambiguidade encontrada no lote | Menor esclarecimento necessário |
|---|---|---|
| D1 | O separador depende da classe, ausente em numerosos casos. | Definir a classe pelo DNA do vínculo daquele dia. `app/escala/servico_jornada.py:130–166` |
| D2–D3 | Nos casos 43, 45 e 46, D3 começa pela entrada comprovada, mas ela pode estar faltando. | Explicitar a sequência saída da pausa, retorno e saída final, condicionada à limpeza pelo DP. `app/docs/LEIS.md:652` |
| D3–D4 | O critério posicional existente exige uma única borda fechada e nenhuma pausa previamente marcada. D3 pretende reconhecer a pausa antes. | Definir a passagem de D3 para D4 de modo compatível com as duas condições. `app/ponto/turnos.py:621–685` |
| D5–D6 | No caso 45, entre a E de 26/10 e a primeira marca de 27/10 decorrem 24h12min10s. O teto de 26 h admite essa extensão temporal. | Exigir prova positiva de continuidade antes de fechar com a marca da jornada seguinte. `app/ponto/turnos.py:1453`, `app/docs/LEIS.md:119` |
| D6 | Nos casos 43, 45 e 46, falta a entrada cujo dia D6 utilizaria. | Explicitar a atribuição da jornada incompleta pelos marcos da véspera, aproveitando o tratamento existente da saída órfã. `app/ponto/turnos.py:299–305` |
| D7 | O adaptador atual exclui turnos sem entrada dos períodos financeiros. | Definir como entregar o trecho comprovável posterior ao retorno junto do estado de entrada faltante. `app/ponto/adaptador_motor.py:60–70` |
| D8–D9 | O trabalho factual do caso 79 mede 656:53. A resposta legal após a janela diurna é 599:41. | Explicitar qual parcela D9 desconta do trabalhado apurado em turnos diurnos. `app/ponto/motor_calculo_v2.py:1931,3666–3690` |
| D9 | A pausa efetiva pode cair na cauda. O corte específico da cauda determina tratamento próprio. | Explicitar a precedência dessa exceção sobre a fórmula geral do suprimido. `app/docs/PROMPTS.md:3071` |

**Placar final conferido:** 0 + 0 + 31 + 0 = 31 casos. A certificação integral permanece pendente dos insumos individualizados na tabela. [nao verificado]

## 28/12 00:19 · sessao 97971c603151 · - · - · origem=Ronald (tmux)

RESUMO: achado | zeram fora do motor 3 | zeram com o motor 13 | zeram so com a saida do circulo 3 | ficam 4 | proximo: decidir a saida dos tres e conferir o contrato do fechamento | onde: app/ponto/tests/test_contract_no_batida_date.py:406

**Parecer:** o desenho pode eliminar 19 dos 23 lugares, mediante as condições abaixo. Os quatro restantes exigem solução própria para as causas F, H e E. Mesmo resolvido o círculo, o placar permanece em 19/20 enquanto houver dívida J. `app/docs/CORTES.md:1325-1330`, `app/core/contratos_estruturais.py:225-230`.

## 1. Os 23 lugares

A classificação considera o desenho completo de x_2 como hipótese. ZERA significa que existe um caminho identificado no código para eliminar a pergunta paralela. A prova de funcionamento permanece [nao verificado].

| J | Lugar atual e expressão | Pergunta que faz | Com o desenho |
|---|---|---|---|
| J01 | `app/chamados/services/disputa_emissao.py::_orfao_resolvido_cross_meianoite:810` — `_tz.localtime(t.entrada.timestamp).date()` | A entrada pertence à virada que resolve a cobrança? | **FICA.** H precisa identificar a jornada específica do chamado. |
| J02 | `app/chamados/services/disputa_emissao.py::_orfao_resolvido_cross_meianoite:811` — `_tz.localtime(t.saida.timestamp).date()` | A saída fecha aquela jornada através da meia-noite? | **FICA.** Deve ser resolvido junto com J01, preservando as cobranças legítimas. |
| J03 | `app/escala/utils.py::montar_grade_prevista_periodo_por_turno:1994` — `locs[_k][0].date()` | Em qual linha da grade colocar a marca que sobrou? | **FICA.** F precisa ler o dia julgado por PK e preservar a saída que fecha o turno. |
| J04 | `app/ponto/calculador/nucleo.py::minutos_do_oraculo:220` — `tu[0].date()` | Em qual dia agrupar os minutos do turno construído por sequência? | **FICA até resolver o círculo.** Depois, lê o dia entregue pelo juiz ou o ramo é aposentado. |
| J05 | `app/ponto/janelas.py::competencia_fechada:100` — `_tz.localtime(timestamp).date()` | A competência física da marca está protegida? | **FICA.** A guarda consulta deliberadamente o dia do turno e o dia físico. |
| J06 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:635` — `localizar(b.timestamp).date()` | Quais dias consultar para reconstruir períodos pela ata? | **ZERA com motor.** D1–D7 entregam períodos e ata já compostos. |
| J07 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:743` — `localizar(e).date()` | A qual dia pertence o período que será substituído? | **ZERA com motor.** Lê o dia do período julgado. |
| J08 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:744` — `localizar(k).date()` | A qual dia pertencem os intervalos que serão substituídos? | **ZERA com motor.** Recebe as pausas do mesmo período. |
| J09 | `app/ponto/motor_calculo_v2.py::MotorBase._dia_do_turno_do_par:1060` — `_ent.date()` | Qual dia governa a janela financeira do par quando falta resposta no mapa? | **ZERA com motor.** Recebe `dia_jornada` da autoridade. |
| J10 | `app/ponto/motor_calculo_v2.py::MotorBase._previsto_do_dia:1470` — `quando.date()` | Qual previsto líquido deve consultar? | **ZERA com motor.** Consulta o previsto do dia entregue. |
| J11 | `app/ponto/motor_calculo_v2.py::MotorBase._intervalo_descontado_no_dia:1556` — `quando.date()` | Qual intervalo já está descontado do previsto? | **ZERA com motor.** Consulta a declaração da jornada entregue. |
| J12 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2441` — `e.date()` | Qual DNA e vínculo fornecem os marcos? | **ZERA com motor.** Consulta os marcos da jornada julgada. |
| J13 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2481` — `e.date()` | Em qual data construir o marco de entrada? | **ZERA com motor.** Usa o marco do dia julgado. |
| J14 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2506` — `e.date()` | Qual dia governa a pontualidade da volta da pausa? | **ZERA com motor.** Usa a pausa e os marcos daquela jornada. |
| J15 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2586` — `e.date()` | Deve recuar um dia para construir o marco noturno? | **ZERA com motor.** A posição do marco vem do dia e DNA julgados. |
| J16 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2588` — `e.date()` | Qual data usar no outro ramo da mesma decisão? | **ZERA com motor.** Mesma fonte de J15. |
| J17 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2598` — `localizar(entrada).date()` | Em qual dia construir o marco de saída sem cruzamento previsto? | **ZERA com motor.** Usa o marco associado à jornada. |
| J18 | `app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes:2798` — `entrada_local.date()` | Qual dia atribuir ao par que não consta no mapa? | **ZERA com motor.** Todo período apurável recebe seu dia da autoridade. |
| J19 | `app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes:2826` — `data_jornada = _prev_dj` | O vão de até seis horas permite herdar o dia anterior? | **FICA até resolver o círculo.** A propriedade da jornada passa a ser decidida inteiramente pelo juiz. |
| J20 | `app/ponto/propositor.py::dia_posicional_completo:364` — `_tzp.localdate(b.timestamp)` | Quais marcas entram na prova posicional de completude? | **FICA até resolver o círculo.** Precisa selecionar as marcas pelo dia julgado e preservar a prova de completude. |
| J21 | `app/ponto/services/fechamento.py::apurar_por_fatia:255` — `_data_local(b.timestamp)` | Quais marcas entram na fatia de determinado vínculo? | **ZERA condicionalmente.** Recebe jornadas julgadas e depois recorta por vínculo e dia. |
| J22 | `app/ponto/services/fechamento.py::recalcular_fechamento_mes:1048` — `timezone.localtime(b.timestamp).date()` | Em quais dias existe presença sem cobertura das fatias? | **ZERA condicionalmente.** Lê presença pelo dia julgado das marcas. |
| J23 | `app/ponto/services/fechamento.py::recalcular_fechamento_mes:1094` — `timezone.localtime(_p_orf.entrada).date()` | Em qual dia publicar os minutos do período órfão? | **ZERA condicionalmente.** Lê o dia associado à identidade daquele período. |

Conferência da contagem: o registro expande os cinco ordinais de `e.date()` separadamente, produzindo os 23 lugares. `app/ponto/tests/test_contract_no_batida_date.py:173-339,387-406`.

## 2. Os 14 lugares do motor

### A entrada única que os antecede

A autoridade reúne as marcas apuráveis, ata, DNA, vínculos, jornadas vizinhas e instante de referência. Entrega dia, identidade do par, pausas efetivas e estado aberto ou fechado. Espelho, fechamento, histórico e C9 precisam consumir essa mesma geometria. `app/ponto/turnos.py:3154-3249,3309-3395`, `app/docs/CORTES.md:1005-1006`.

Hoje o adaptador entrega `(entrada, saída)` e perde o dia. O motor monta outro mapa posteriormente. `app/ponto/adaptador_motor.py:80-81`, `app/ponto/motor_calculo_v2.py:2734-2743`.

| Grupo | Quantidade | Condição que permite zerar |
|---|---:|---|
| B — J06, J07, J08, J18 | 4 | Ata e marcas compostas antes do motor, com dia por identidade do par e sem fallback civil. `motor_calculo_v2.py:635,743-744,993-1004,2798` |
| A — J09, J12–J17 | 7 | Janela e pontualidade recebem o dia julgado, com DNA e marcos daquele vínculo. `motor_calculo_v2.py:1060,2441-2598` |
| A — J10, J11 | 2 | Previsto, pausa devida e intervalo descontado recebem o mesmo dia, inclusive nas chamadas auxiliares. `motor_calculo_v2.py:1470,1556,2127,3214,3289,3681,3719` |
| Herança — J19 | 1 | O juiz distingue continuidade de jornada nova pela classe, ata e vínculo. A competência recorta depois dessa decisão. `motor_calculo_v2.py:2800-2851`, `app/docs/LEIS.md:119,155` |

**Os 13 primeiros zeram pela troca de origem e propagação do dia.** J19 também perde sua necessidade técnica, mas exige a decisão própria do item seguinte. `app/docs/CORTES.md:1321-1322,1330`.

Condições adicionais para proteger a conta:

- J06–J08 precisam preservar todas as pausas comprovadas, seus segundos e a propriedade das marcas. `app/ponto/motor_calculo_v2.py:689-778`.
- J09–J17 precisam distinguir trabalhado factual, base de HE e pontualidade. A propagação do dia, sozinha, não resolve a valoração da entrada e da pausa. `app/ponto/motor_calculo_v2.py:1931-1969,3196-3232,3663-3692`.
- J18 precisa reconhecer também entradas cujo tipo gravado não corresponde ao papel julgado. `app/ponto/motor_calculo_v2.py:993-1004`, `app/docs/LEIS.md:121`.
- J19 precisa conservar as caudas legítimas, separar vínculos e impedir pagamento duplicado na virada. `app/docs/LEIS.md:119,155`, `app/ponto/motor_calculo_v2.py:2800-2851`.

O portão do V4 permanece obrigatório. Os contraexemplos de borda da competência e turno vivo entram antes dos 14 lugares. A autorização para alterações financeiras exige decisão específica. `app/docs/CORTES.md:1000,1006,1317,1329-1331`, `CLAUDE.md:123`.

## 3. Saídas propostas para o círculo

### J19 — Herança

**Opção A — Recomendada.** Devolver J19 à fatia da DIA que troca a origem dos períodos, por aval próprio, após a entrada única estar provada. Já houve autorização nesse sentido, posteriormente substituída. `app/docs/CORTES.md:1078,1330`.

- Arquivos mínimos: `app/ponto/motor_calculo_v2.py:2764-2842` e `app/ponto/tests/test_ramo2_heranca_vao.py:424-464`.
- Estimativa de 25–50 linhas de motor e 15–30 de testes, uma volta conjunta com a troca de origem. [nao verificado] [nao verificado]
- Se os dois julgamentos da virada deixarem de existir, mais 15–35 linhas de `app/ponto/services/fechamento.py:355-417`, compartilhadas com J21. [nao verificado]

**Opção B.** Manter a VAO como dona e permitir expressamente sua fatia antes do 20/20, depois da convergência do juiz. A autorização também precisa rever a condição anterior de limpeza com valor igual. `app/docs/BACKLOG.md:2441`, `app/docs/CORTES.md:1330`.

- Mesmo custo de código, uma volta própria e uma integração adicional. Estimativa [nao verificado].
- Maior risco de convivência temporária entre a herança e a nova origem. `app/ponto/motor_calculo_v2.py:2800-2826`.

**Para o colaborador:** a cauda legítima continua no dia de início. A jornada independente pertence ao próprio dia, inclusive com efeito sobre feriado e DSR. Na troca de vínculo, o RED precisa exigir 240 minutos em D e 300 em D+1. O teste existente ainda espera ambos em D. `app/docs/LEIS.md:119,155`, `app/ponto/tests/test_ramo2_heranca_vao.py:437-464`.

**Risco e perda:** retirar cedo pode perder trabalho legítimo ou duplicar apuração. Deixar como está conserva a atribuição por distância. Dos 42 pares informados no parecer, a herança acertou 11, errou quatro e deixou 27 dependentes de outras informações. `x_5_parecer_de_2412.md:29`, `app/ponto/motor_calculo_v2.py:2800-2826`.

### J04 — Oráculo

O próprio calculador possui um ramo que recebe `pares` com dia declarado. O comando ainda usa o ramo que monta turnos por sequência e os agrupa pela primeira marca. `app/ponto/calculador/nucleo.py:101-122,196-220`, `app/ponto/management/commands/e6_oraculo.py:156-163`.

**Opção A — Recomendada.** Antecipar, por aval próprio, a liquidação da APOSENTA-ORACULO. Preservar os serviços necessários à classificação de divergências e substituir o critério independente pelos casos certificados pela regra, conforme o corte já existente. `app/docs/PROMPTS.md:3766`, `app/docs/BACKLOG.md:2969`.

- Núcleo, comando e oito arquivos importadores identificados, incluindo `app/ponto/management/commands/e6_oraculo.py:195-213`, `app/ponto/services/teto_na_lista.py:86` e `app/folha/portas_retencao.py:376-378`.
- Aproximadamente 100 linhas do ramo de sequência sujeitas à remoção. Demais linhas e total de arquivos da liquidação [nao verificado]. Proposta de duas fatias, uma volta cada. [nao verificado]

**Opção B.** Fazer uma ponte temporária. Alimentar os consumidores restantes com os pares e dias julgados. Retirar o ramo de sequência e seus testes agora, deixando a liquidação restante para a obra dona. `app/ponto/calculador/nucleo.py:120,132-236`.

- Dois arquivos centrais, testes e aproximadamente 20–50 linhas de alimentação, além da remoção do ramo antigo. Uma volta sugerida. Estimativa [nao verificado]. [nao verificado]

**Para o colaborador:** podem mudar a classificação das divergências e as filas que dependem dela. O impacto financeiro direto dessa retirada está [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:195-213`.

**Risco e perda:** retirar o agrupador sem preservar seus consumidores pode alterar indevidamente listas de cadastro, retenções e diagnósticos. A aposentadoria também elimina uma comparação independente por sequência. A prova substituta precisa ter gabarito externo ao juiz. Mantendo o código antigo, J04 permanece pela L-111, inclusive se perder os chamadores. `app/docs/PROMPTS.md:3766`, `app/docs/LEIS.md:139`.

### J20 — Propositor

A completude posicional seleciona marcas pelo calendário, examina os marcos do vínculo e pode vetar uma cobrança apesar de o turno materializado continuar aberto. `app/ponto/propositor.py:277-368`, `app/chamados/reconciliador.py:84-117`.

**Opção A — Recomendada como primeiro passo.** Antecipar a fatia correspondente da bateria v3 mediante aval próprio. Selecionar as marcas apuráveis pelo dia julgado por PK, usando a mesma carga e preservando a prova posicional conservadora até completar a bateria. `app/ponto/turnos.py:3371-3387,3406-3409`.

- Arquivos centrais: `app/ponto/propositor.py`, `app/ponto/turnos.py` e `app/chamados/reconciliador.py`.
- Estimativa de 35–90 linhas e uma volta. Alcance das demais portas [nao verificado].
- Uma carga compartilhada é condição relevante. A tentativa anterior consumiu três voltas e foi bloqueada também pelo custo de consultas. `app/docs/RELATO.md:3869,3881,3899,3904`.

**Opção B.** Retirar definitivamente o veto e fazer o reconciliador consultar o fechamento da jornada específica pelo juiz, após certificar os casos que dependem exclusivamente do propositor. `app/ponto/propositor.py:341-368`, `app/chamados/reconciliador.py:84-117`.

- Dois arquivos centrais mais `turnos.py`, se precisar ampliar a entrega da autoridade.
- Retirada potencial de aproximadamente 90 linhas e acréscimo de 15–40. Duas voltas propostas, prova e substituição. Estimativa [nao verificado].

**Para o colaborador:** conforme o dado fornecido, o propositor segura 648 dos 3.847 turnos abertos. Em 401 deles é a única proteção. Dos 532 turnos com saída que escapam dessa proteção, o juiz resolve 499. A correção pela lei dos 401 exclusivos e dos 33 restantes está [nao verificado]. `x_5_parecer_de_2412.md:49`.

**Risco e perda:** a retirada prematura pode reabrir cobranças indevidas. Conservar a seleção civil pode continuar ocultando furos reais. O RED deve proteger tanto a jornada efetivamente completa quanto a incompleta. `app/chamados/tests/test_turno_aberto_veto_posicional.py:50-61`.

## 4. Causas F, H e B

As três seguem fechadas para construir. `app/docs/CORTES.md:1582`.

| Causa | O que o lugar precisa |
|---|---|
| F — J03 | Consumir corretamente a saída que fecha a jornada antes de destinar a sobra pelo dia julgado. Preservar a sobra genuinamente órfã. `app/escala/utils.py:1994-2012`, `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246` |
| H — J01/J02 | Ligações estáveis entre chamado e jornada, inclusive após correção do instante da entrada. Uma jornada vizinha fechada não basta para resolver o chamado. Conferir também a guarda de `app/escala/servico_jornada.py:245-260`. `app/chamados/services/disputa_emissao.py:802-814,872-882`, `app/docs/RELATO.md:369` |
| B — J06/J07/J08/J18 | Um mapa completo de períodos julgados, inclusive quando o papel da marca difere do tipo gravado. Preservar o caso dos 240 minutos e o feriado do dia da jornada, além dos 15 pares de outro dia exigidos como RED. `app/ponto/motor_calculo_v2.py:993-1004`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:214-219`, `app/docs/CORTES.md:1078,1322` |

## 5. A guarda e os três lugares do fechamento

**J05 FICA.** O dia físico serve à proteção da competência da marca. A guarda também precisa proteger a competência da jornada. A primeira entrada confirmada ainda exige separar a data declarada do formulário do dia julgado. Só depois da prova própria da causa E poderá reclassificar-se a projeção física como P. `app/ponto/janelas.py:87-112`, `app/chamados/services/materializacao.py:636-653,1874-1886`, `app/docs/CORTES.md:1325`.

**J21 ZERA** se a fatia receber jornadas completas, identificadas pelo vínculo e dia, antes de recortar. As duas bordas continuam necessárias para carregar marcas candidatas. `app/ponto/services/fechamento.py:255,369-420`.

**J22 ZERA** se a descoberta de presença fora das fatias usar o dia julgado e distinguir uma cauda pertencente à jornada anterior de uma presença realmente sem vínculo. `app/ponto/services/fechamento.py:1045-1052`.

**J23 ZERA** se cada período órfão carregar seu dia na origem. Existe mapa de dia por identidade do período publicado pelo motor, mas sua utilização depende da cura da origem. `app/ponto/services/fechamento.py:1093-1097`, `app/ponto/motor_calculo_v2.py:321,3146`.

Os três podem baixar pelo contrato externo se receberem diretamente a resposta única da autoridade. Caso J23 continue dependendo do mapa atual do motor, sua baixa terá de esperar a cura desse mapa. `app/ponto/turnos.py:3119-3127`, `app/ponto/motor_calculo_v2.py:2798-2826`.

## 6. A conta e o placar

| Destino pelo desenho | Lugares | Total |
|---|---|---:|
| Fora do motor, condicionado ao fechamento | J21–J23 | 3 |
| Motor, incluindo a futura solução de B | J06–J18 | 13 |
| Decisão sobre o círculo | J04, J19, J20 | 3 |
| Ficam com o desenho contratado | J01–J03, J05 | 4 |
| **Total** | | **23** |

Base da classificação: `app/ponto/tests/test_contract_no_batida_date.py:173-339`, `app/docs/CORTES.md:1321-1330,1582`.

| Cenário | J restantes | Placar resultante |
|---|---:|---:|
| Estado atual | 23 | 19/20 |
| Desenho externo completo | 20 | 19/20 |
| Externo + motor, mantendo B fechada | 11 | 19/20 |
| Externo + motor, incluindo B | 7 | 19/20 |
| Externo + motor + saída dos três do círculo | 4 | 19/20 |
| Também resolvidas F, H e E, com todas as provas | 0 | 20/20 condicionado |

Projeções condicionais à execução e ao portão estrutural, `app/core/contratos_estruturais.py:225-230,1061-1063`, `app/core/tests/test_selo_contratos_estruturais.py:81-98`.

Se o fechamento de J23 depender da futura troca do mapa do motor, a distribuição por etapa passa a ser dois externos e 14 dependentes do motor, conservando três do círculo e quatro restantes. `app/ponto/services/fechamento.py:1094`, `app/ponto/motor_calculo_v2.py:2798-2826`.

**Conclusão:** resolver o círculo é necessário, mas insuficiente para chegar ao 20/20. A decisão precisa considerar também os quatro lugares restantes e a condição de entrada única do fechamento. Nenhuma baixa está provada como pronta para pouso. `app/docs/CORTES.md:1006,1330,1582`, `app/ponto/tests/test_contract_no_batida_date.py:615-618`.

## 28/12 00:19 · sessao 951b20255bd8 · - · - · origem=Ronald (tmux)

RESUMO: achado | casos 31 | acerta 0 | erra 0 | so a medida 30 | sem resposta 1 | proximo: completar as atas, classes e marcos faltantes | onde: app/ponto/turnos.py:1177

A prova distingue a conta factual demonstrável do resultado que o desenho efetivamente entregaria após aplicar classe, ata, cadastro e janela financeira. Os dados faltantes estão identificados em cada caso. `app/ponto/motor_calculo_v2.py:1748,2129`

As referências a `x_3_casos.md` e `x_4_a_lei_respondida_de_novo.md` correspondem às linhas dos anexos fornecidos.

## 1. Prova dos 31 casos

| ID | Pessoa | Dia | A lei manda | O desenho dá | Passo | Veredito | O que falta |
|---:|---|---|---|---|---|---|---|
| 48 | col202 | 26/11 | Trabalhado 529, pausa 12, atraso 0, antecipada 0. `x_3_casos.md:4` | 07:00–16:01, menos 12 = 529 min factuais | D3/D7/D9, `turnos.py:527` | SO A MEDIDA | Classe, papéis e pontualidade [nao verificado] |
| 54 | col263 | 24/08 | Um grupo do dia 24, pausa paga 0. `x_3_casos.md:6-7` | 08:50–19:00, gozo 59,8 min, indenização zero se devido 60 | D3/D9, `motor_calculo_v2.py:3682` | SO A MEDIDA | Classe, devido e janela para conferir os 432,6 min [nao verificado] |
| 55 | col263 | 02/12 | Trabalhado 605, pausa 7, atraso 0, antecipada 0. `x_3_casos.md:9` | 08:50–19:02, menos 7 = 605 min factuais | D3/D7/D9, `turnos.py:527` | SO A MEDIDA | Classe, papéis e pontualidade [nao verificado] |
| 63 | col438 | 09/09 | Pausa paga 0, união em folga sem resposta. `x_3_casos.md:11-12` | Base ou Plantão admite reunião, Partido separa, gozo informado 58,5 min | D1/D3/D9, `PROMPTS.md:2852` | SEM RESPOSTA | Classe, ata e decisão integral da geometria [nao verificado] |
| 81 | col587 | 23/08 | CADASTRO, grupos 08:57–13:05 e 13:58–17:18. `x_3_casos.md:14` | Pode reunir com pausa de 53 min no dia 23 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 82 | col587 | 06/09 | CADASTRO, grupos 08:59–13:01 e 13:57–17:20. `x_3_casos.md:16` | Pode reunir com pausa de 56 min no dia 06 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 83 | col587 | 20/09 | CADASTRO, grupos 09:08–13:00 e 13:59–17:21. `x_3_casos.md:18` | Pode reunir com pausa de 59 min no dia 20 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 84 | col587 | 04/10 | BATIDA, saída às 14:59 ou 19:00. `x_3_casos.md:20` | Pausa possível de 57 min, fechamento ainda indeterminado | D2–D4, `turnos.py:665-685` | SO A MEDIDA | DP deve confirmar saída e papel da quinta marca [nao verificado] |
| 85 | col587 | 18/10 | CADASTRO, grupos 09:01–12:59 e 13:59–17:17. `x_3_casos.md:22` | Pode reunir com pausa de 60 min no dia 18 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 86 | col587 | 01/11 | CADASTRO, grupos 08:56–13:01 e 14:01–17:23. `x_3_casos.md:24` | Pode reunir com pausa de 60 min no dia 01 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 87 | col587 | 15/11 | CADASTRO, grupos 08:57–13:02 e 13:58–17:20. `x_3_casos.md:26` | Pode reunir com pausa de 56 min no dia 15 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 88 | col587 | 29/11 | CADASTRO, grupos 08:59–13:01 e 13:59–17:22. `x_3_casos.md:28` | Pode reunir com pausa de 58 min no dia 29 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 89 | col587 | 13/12 | CADASTRO, grupos 08:58–13:00 e 13:58–17:20. `x_3_casos.md:30` | Pode reunir com pausa de 58 min no dia 13 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 90 | col587 | 20/12 | CADASTRO, grupos 08:59–12:59 e 14:29–17:25. `x_3_casos.md:32` | Vão anterior de 11h01, possível jornada diurna com pausa de 90 min | D1–D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | DP deve confirmar marcos, classe e papel de 21:58 [nao verificado] |
| 122 | col707 | 03/10 | 10:00, 12:02, 13:03, 22:07 no dia 03, folga trabalhada. `x_3_casos.md:34` | Bordas 10:00–22:07, pausa de 61 min se confirmadas as marcas internas | D2/D3/D6, `LEIS.md:119` | SO A MEDIDA | Marcas internas, classe e papel de 09:56 do dia 04 [nao verificado] |
| 140 | col872 | 14/09 | 09:58, 13:08, 14:09, 18:31 no dia 14. `x_3_casos.md:36` | Bordas 09:58–18:31, pausa de 61 min se comprovada | D2/D7, `turnos.py:781` | SO A MEDIDA | As duas marcas internas não constam do campo marcas, falta ata e classe [nao verificado] |
| 144 | col915 | 12/10 | 13:03, 15:01, 15:57, 21:23 no dia 12. `x_3_casos.md:38` | Bordas 13:03–21:23, pausa de 56 min se comprovada | D2/D7, `turnos.py:781` | SO A MEDIDA | Marcas internas, ata e classe [nao verificado] |
| 145 | col915 | 15/10 | CADASTRO, 08:04, 12:15, 13:10, 16:23 no dia 15. `x_3_casos.md:40` | Bordas 08:04–16:23, pausa possível de 55 min | D1/D2/D7, `LEIS.md:118` | SO A MEDIDA | DP deve confirmar horário real diurno e marcas internas [nao verificado] |
| 146 | col922 | 18/12 | BATIDA, manhã anterior incerta, madrugada de 19 pertence ao dia 18. `x_3_casos.md:42-43` | Pode reunir 23:51–09:23 com pausa de 60 min, manhã anterior continua incerta | D2/D3/D6, `turnos.py:255` | SO A MEDIDA | DP deve confirmar papéis de 23:52 e 06:02, saídas e classe [nao verificado] |
| 147 | col922 | 19/12 | Nenhuma jornada nova, cauda pertence ao dia 18. `x_3_casos.md:45` | D6 mantém a cauda no dia 18 se D3 confirmar a jornada inteira | D3/D6, `LEIS.md:119` | SO A MEDIDA | Classe, ata e propriedade da cauda [nao verificado] |
| 148 | col922 | 20/12 | Uma jornada do dia 20, trabalhado 525:12, indenização 0. `x_3_casos.md:47-48` | 584:44 menos 59:32 = 525:12 factuais, zero se devido 60 min | D3/D6–D9, `LEIS.md:80,119` | SO A MEDIDA | Classe elegível de D8, marcos e devido cadastral [nao verificado] |
| 149 | col923 | 24/12 | 19:34, 01:01, 02:00, 05:06 no dia 24. `x_3_casos.md:50` | Jornada possível do dia 24, pausa de 59 min se comprovada | D2/D6/D7, `LEIS.md:119` | SO A MEDIDA | Marcas internas, classe e vínculo da virada [nao verificado] |
| 150 | col924 | 03/09 | CADASTRO, 13:01, 15:56, 16:57, 21:24 no dia 03. `x_3_casos.md:52` | Bordas 13:01–21:24, pausa possível de 61 min | D1/D2/D7, `LEIS.md:118` | SO A MEDIDA | DP deve confirmar célula, marcos e marcas internas [nao verificado] |
| 151 | col924 | 14/09 | CADASTRO, separação entre 13 e 14 dependente dos marcos. `x_3_casos.md:54` | Reunião integral 17:07–21:23 do dia seguinte teria 28h16 e é vedada por D5 | D2/D3/D5/D6, `turnos.py:390` | SO A MEDIDA | DP deve confirmar células dos dois dias e papéis da virada [nao verificado] |
| 152 | col924 | 15/09 | CADASTRO, 13:14, 16:09, 17:08, 21:19 no dia 15. `x_3_casos.md:56` | Vão anterior de 15h51, possível jornada do dia 15 com pausa de 59 min | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | DP deve confirmar célula, marcos e marcas internas [nao verificado] |
| 153 | col924 | 08/10 | Trabalhado 559, pausa 60, atraso 0, antecipada 0. `x_3_casos.md:58` | 12:01–22:20, menos 60 = 559 min factuais | D3/D8/D9, `motor_calculo_v2.py:1402` | SO A MEDIDA | Classe, marcos e previsto para demonstrar desconto zero [nao verificado] |
| 170 | col990 | 25/10 | Separar jornadas de 24/10 e 25/10 pelo vão de 10h. `x_4_a_lei_respondida_de_novo.md:21` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 171 | col990 | 08/11 | Separar jornadas de 07/11 e 08/11 pelo vão de aproximadamente 10h. `x_4_a_lei_respondida_de_novo.md:22` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 172 | col990 | 22/11 | Separar jornadas de 21/11 e 22/11 pelo vão de aproximadamente 9h59. `x_4_a_lei_respondida_de_novo.md:23` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 173 | col990 | 11/12 | Separar 10 e 11/12, pausa paga 0. `x_4_a_lei_respondida_de_novo.md:24`, `x_3_casos.md:66` | Vão de 10h, reunião integral vedada por 26h40, pausa de 60,4 min | D3/D5/D9, `turnos.py:390` | SO A MEDIDA | Devido, ata e conta dos 439,5 min [nao verificado] |
| 174 | col990 | 20/12 | Separar jornadas de 19/12 e 20/12 pelo vão de aproximadamente 9h59. `x_4_a_lei_respondida_de_novo.md:25` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |

## 2. ERRA e PIORA

**Nenhum ERRA demonstrado.** Nenhuma PIORA demonstrada. Os resultados dos candidatos antigos fornecidos em x_3 são insuficientes para estabelecer uma regressão do desenho único [nao verificado].

Três pontos financeiros merecem prova específica.

- **54:** a pausa de 59,8 min produziria indenização zero para devido de 60. Os 432,6 min trabalhados dependem da janela financeira. `app/ponto/motor_calculo_v2.py:1931,3682`
- **63:** os candidatos mostram HE passando de 0 para 180,4 min e pontualidade de 119,9 para 59,6 min. Se confirmada folga com previsto zero, o teto da pontualidade deve zerá-la. `x_3_casos.md:11`, `app/ponto/motor_calculo_v2.py:1205`
- **173:** a reunião integral de 26h40 fica proibida, mas a preservação de 439,5 min trabalhados e a indenização zero ainda dependem da conta de D9. `app/ponto/turnos.py:390`, `x_3_casos.md:66`

## 3. Passos do desenho que ficaram ambíguos

| Passo | Ambiguidade neste lote | Condição do código |
|---|---|---|
| D1/D3 | A mesma sequência de quatro marcas admite reunião em Base e Plantão e divisão em Partido. | Separadores de 3h, 8h e 0h em `app/ponto/motor_calculo_v2.py:835,3956,3310`. |
| D2 | Nos casos 122, 140, 144 e 149, marcas internas aparecem na resposta da lei, mas precisam de comprovação na entrada do juiz. | A pausa depende das marcas entregues a `app/ponto/turnos.py:781`. |
| D3/D4 | O caso 84 exige escolher entre duas possíveis saídas posteriores à pausa. | A condição posicional exige uma figura identificável em `app/ponto/turnos.py:665-685`. |
| D3/D5 | Nos cinco vãos respondidos novamente, a exceção da ata permanece relevante. No 173, o teto absoluto impede a reunião integral. | `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:390`. |
| D5/D6 | No caso 151, o teto de 26h impede o fechamento integral, mas a divisão correta depende dos papéis das marcas. | `app/ponto/turnos.py:1440-1463`. |
| D7/D9 | As pausas de 12 e 7 minutos dos casos 48 e 55 precisam chegar à conta pelo valor cru, apesar do piso atual de 15 minutos. | `app/ponto/turnos.py:482,527,781`. |
| D8 | A conta factual de 148 fecha em 525:12. A classe e o desenho cadastrado que autorizam essa conta financeira estão ausentes. | `app/docs/PROMPTS.md:3980`, `app/ponto/motor_calculo_v2.py:2021`. |
| D8 | O desconto zero dos casos 48, 55 e 153 depende do previsto e dos marcos. | `app/ponto/motor_calculo_v2.py:1205,1402`. |
| D9 | A indenização zero dos casos 54, 63, 148 e 173 depende do devido cadastral e do gozo reconhecido. | `app/ponto/motor_calculo_v2.py:2129,3682`. |

**Fecho do lote:** as contas factuais de 48, 55, 148 e 153 coincidem aritmeticamente com a lei fornecida. A aplicação financeira integral permanece SO A MEDIDA pelas condições de D8 e D9. `app/ponto/motor_calculo_v2.py:1931,2129,1205`

## 28/12 00:17 · sessao 2aa7f7fe0808 · - · - · origem=Ronald (tmux)

**J04 e J20 ficam com o desenho da parte 1.** Ambos podem zerar mediante aval próprio para resolver o círculo. `app/docs/CORTES.md:1330`.

- **J04** — `app/ponto/calculador/nucleo.py:220`, `tu[0].date()`. Agrupa períodos do oráculo pelo dia civil. O ramo `pares=` já aceita o dia julgado, mas o comando ainda utiliza o ramo independente. Recomendo antecipar a APOSENTA-ORACULO, preservando a soma dos pares e o classificador de divergência utilizado em produção. `app/ponto/calculador/nucleo.py:120`, `app/ponto/management/commands/e6_oraculo.py:163,195-213`.
- **J20** — `app/ponto/propositor.py:364`, `_tzp.localdate(b.timestamp) == dia`. Seleciona as marcas para testar a completude posicional. Recomendo carregar marcas apuráveis atribuídas ao dia pelo juiz, usando a mesma carga dos turnos e preservando o veto até testar os casos exclusivos. A retirada definitiva do veto depende da bateria. `app/ponto/propositor.py:277-368`, `app/chamados/reconciliador.py:84-117`, `app/ponto/turnos.py:3406-3409`.

O histórico de J20 demonstra o custo da carga duplicada: três voltas consumidas, regressão de consultas e fechamento sem pouso. `app/docs/RELATO.md:3869,3881,3899,3904`.

Qualquer J remanescente mantém o placar em 19/20. O 20/20 requer todas as exceções vazias e a declaração verde no pouso autorizado. `app/core/contratos_estruturais.py:225-230,1061-1063`, `app/core/tests/test_selo_contratos_estruturais.py:81-98`.

## 28/12 00:17 · sessao 4d94efff54b3 · - · - · origem=Ronald (tmux)

- J01/J02 — **FICAM** até solução própria da H. A guarda usa datas civis das duas pontas para silenciar cobrança de órfão. Precisa reconhecer a jornada específica do chamado, inclusive após correção da entrada, preservando órfãs verdadeiras. `app/chamados/services/disputa_emissao.py:786–814,872–882`, `app/docs/RELATO.md:369`. Há segunda guarda semelhante em `app/escala/servico_jornada.py:245–260`.
- J03 — **FICA** até solução própria da F. A sobra deve ler o dia julgado da marca por PK, preservando saída real na ponta da jornada e sobra genuinamente órfã. `app/escala/utils.py:1994–2012`, `app/ponto/turnos.py:3041–3061`, `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233–246`, `app/docs/RELATO.md:368`.
- J05 — **FICA**. É guarda de competência e protege tanto o dia julgado quanto o instante físico. Separar a entrada administrativa declarada da marca julgada permitiria reclassificação mediante prova própria. `app/ponto/janelas.py:87–112`, `app/ponto/registro_batida.py:182–183,208–215`, `app/chamados/services/materializacao.py:636–653,1874–1886`.
- J21 — **ZERA condicionalmente** se seleção da fatia ler jornada completa, dia e vínculo decididos antes de recortar. `app/ponto/services/fechamento.py:255,369–402,420`.
- J22 — **ZERA condicionalmente** se presença descoberta fora da cobertura das fatias usar dia julgado, preservando marca genuinamente sem vínculo. `app/ponto/services/fechamento.py:1045–1052`.
- J23 — **ZERA condicionalmente** se período órfão receber dia por identidade a partir do julgamento original, podendo ler o mapa publicado no resultado quando este tiver fonte única. `app/ponto/services/fechamento.py:1093–1097`, `app/ponto/motor_calculo_v2.py:321,3146`.

Contagem proposta para a hipótese com o fechamento devidamente integrado — três externos condicionais, treze do motor, três do círculo e quatro ainda dependentes de solução própria. A aprovação efetiva permanece [nao verificado].

## 28/12 00:17 · sessao bca7e02e6eb6 · - · - · origem=Ronald (tmux)

J06–J19 foram conferidos no código da cópia. As categorias são:

- **4 da causa B** — J06–J08 e J18. Dependem de uma única resposta do juiz, que preserve dia, identidade das marcas e pausas, sem fallback civil. `app/ponto/motor_calculo_v2.py:635,743–744,2798`.
- **9 da causa A** — J09–J17. Dependem de propagar o dia aos ajudantes, inclusive nas chamadas avulsas e na construção dos marcos de pontualidade. `app/ponto/motor_calculo_v2.py:1060,1470,1556,2441,2481,2506,2586,2588,2598`.
- **1 do círculo** — J19. A herança de seis horas desaparece quando a jornada chega julgada, com separação por classe e vínculo. Exige aval próprio. `app/ponto/motor_calculo_v2.py:2800–2842`, `app/docs/CORTES.md:1330`.

Recomendo incorporar J19 à fatia que substitui a origem dos períodos, com autorização específica após a convergência das portas. Antecipar a VAO constitui outra saída, com custo adicional de integração e medida e necessidade de alterar seu contrato de impacto zero. `app/docs/CORTES.md:1005–1006,1078,1330`, `app/docs/BACKLOG.md:2441`.

A prova indispensável da troca de vínculo precisa fixar 240 minutos em D e 300 em D+1, corrigindo a expectativa atual de 540 na véspera. `app/docs/LEIS.md:155`, `app/ponto/tests/test_ramo2_heranca_vao.py:437–464`.

As linhas individuais, condições de segurança, estimativas e opções foram encaminhadas ao agente principal.

## 28/12 00:16 · sessao d08a98e5c42d · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: achado | procedem 4 de 4 | bloqueiam 4 | conserto 67 linhas de produto, 255 de teste | proximo: construtor volta 1 | onde: app/chamados/services/lista_resolver_lavrada.py:321

Contagem proposta para construção. Contagem efetiva do diff, execução dos REDs, desempenho e identidade independente da main `952cabf7b` [nao verificado]. A comparação com a main usa o anexo x_3.

## 1. Bloqueios

### B1 — PROCEDE

**Bloqueia.** Regressão da F4 no caminho da decisão, pelo princípio de `CLAUDE.md:166–172`.

Sequência pela porta de produção:

1. Dois POSTs encerram chamados distintos pela transação de `app/chamados/views_resolver.py:417–448`.
2. O sinal tenta emitir o aviso, tenta gravar a falha e tenta invalidar o controle. Os três savepoints permitem conservar o ato. `app/chamados/signals.py:440–448`, `app/chamados/services/lista_resolver_lavrada.py:345–380`.
3. B confirma o ato, mas atrasa a gravação da sessão. O relógio fotografa B decidido e A ainda vivo. A confirma seu ato e grava sua sessão. B grava por último e apaga a marca de A. `app/chamados/services/lista_resolver_lavrada.py:328–332`, `app/config/settings/base.py:143`.
4. O relógio publica. O GET verifica B, encontra equivalência e elimina o marcador sobrevivente. A reaparece. `app/chamados/services/resolver_lavrado.py:34–61`.

**Precisão sobre a falha do banco.** Uma recusa de INSERT e UPDATE restrita à tabela `AvisoResolver`, SQLSTATE 42501, permite que o ato em outra tabela confirme. Outra combinação possível é a falha dos INSERTs com a linha de controle ocupada, cujo `nowait=True` produz 55P03. O mecanismo de erro SQL nos savepoints e a trava concorrente já têm testemunhas nos testes. Ocorrência concreta dessas falhas em produção [nao verificado]. `app/chamados/tests/test_avisos_resolver.py:49–96,140–165`, `app/chamados/services/lista_resolver_lavrada.py:338`.

**Main:** herdou-se a sessão gravada inteira. A F4 criou a dependência dessa sessão para impedir o reaparecimento de dados da tabela preparada. O x_3 mostra que a tela anterior chamava diretamente `resolver.fila`. `app/chamados/views_resolver.py:263–268`.

**Menor lugar existente para cada ocorrência independente:** `LogAuditoria`, pelo escritor único `evento`, que possui savepoint próprio. Há índice por modelo e objeto. `app/core/models.py:349–376`, `app/core/observ.py:94–153`.

#### Cura — 35 linhas de produto

Hoje, `app/chamados/services/lista_resolver_lavrada.py:328–332`:

```python
falhas = dict(request.session.get('resolver_leitura_viva', {}))
falhas[str(colaborador_id)] = agora.isoformat()
request.session['resolver_leitura_viva'] = falhas
```

Conservar esse retorno de emergência e acrescentar a ocorrência independente dentro do ato. Usar a mesma identidade do aviso.

```python
chave = uuid4()
if not emitir_aviso_resolver(tipo_ato=tipo_ato, colaborador_id=colaborador_id,
                             agora=agora, chave_evento=chave, **referencias):
    if request.session.session_key:
        evento('resolver_aviso_falhou', 'Resolver', request.user.pk,
               descricao=str(chave), ator=request.user,
               depois={'sessao': chave_sessao_resolver(request.session),
                       'colaborador_id': colaborador_id})
```

No mesmo serviço, acrescentar os leitores da ocorrência e da baixa, usando os imports correspondentes.

```python
def chave_sessao_resolver(sessao):
    return salted_hmac('resolver.aviso', sessao.session_key).hexdigest()


def falhas_resolver_pendentes():
    baixas = LogAuditoria.objects.filter(
        modelo='Resolver', acao='resolver_aviso_confirmado',
        descricao=OuterRef('descricao'), objeto_id=OuterRef('objeto_id'))
    return LogAuditoria.objects.filter(
        modelo='Resolver', acao='resolver_aviso_falhou').filter(~Exists(baixas))
```

Em `app/chamados/services/lista_resolver_lavrada.py:429–453`, capturar e confirmar exclusivamente as ocorrências enxergadas pela integral:

```python
falhas = list(falhas_resolver_pendentes().values_list(
    'descricao', 'objeto_id')) if integral and aplicar else []
```

Após `_confirmar_avisos(ids, agora)`:

```python
for chave, uid in falhas:
    evento('resolver_aviso_confirmado', 'Resolver', uid,
           descricao=chave, estrito=True)
```

Em `app/chamados/services/resolver_lavrado.py:151`, antes de aceitar a tabela:

```python
if sessao.session_key and lavra.falhas_resolver_pendentes().filter(
        objeto_id=user.pk,
        valor_depois__sessao=lavra.chave_sessao_resolver(sessao)).exists():
    return None, None
```

Isolar a consulta em savepoint. Se a consulta falhar, registrar e escolher leitura viva.

A baixa acompanha a fotografia que viu cada UUID, inclusive quando os commits chegam em ordem inversa. Usar apenas os instantes ou os maiores PKs perderia essa propriedade. `app/chamados/services/lista_resolver_lavrada.py:419–453`.

**Quem mais lê/escreve:** `app/core/observ.py:94–153`, `app/core/views.py:692–739`, `app/chamados/signals.py:478–489`. A ação nova fica fora dos ramos de emissão do sinal.

**Preço:** um SELECT na leitura preparada, um SELECT por integral e dois INSERTs por ocorrência, distribuídos entre falha e baixa. Tempo real [nao verificado]. A quarta falha, atingindo também a auditoria, conserva o retorno antigo pela sessão. Sua segurança concorrente permanece [nao verificado].

**RED — 80 linhas.** Em `app/chamados/tests/test_resolver_lavrado.py:376–398`, dois Clients com o mesmo cookie e terceiro trabalhador para o relógio. Usar o erro SQL efetivo do teste `app/chamados/tests/test_avisos_resolver.py:49–59`:

```python
execute('SELECT 1 / 0', None, False, context)
```

Reter o save da sessão de B após o commit, iniciar a integral, pausar `_persistir`, decidir A, liberar o save de B e publicar a integral. Conservar um terceiro caso vivo. Exigir A e B ausentes, a ocorrência de A ainda pendente e leitura viva. Na integral seguinte, exigir leitura preparada. [nao verificado]

Defeitos a plantar:

```python
if False:  # substitui a condição de existência de falhas pendentes
    return None, None
```

Substituir também a captura de `falhas` dentro da fotografia por uma consulta após a confirmação da integral. A prova deve acusar a baixa indevida de A.

### B2 — PROCEDE

**Bloqueia.** A F4 pode publicar uma lista curta com indicação de atualização, contrariando x_1(1) e (7). `CLAUDE.md:169–172`.

1. O comando de HE chama a publicação atômica do retrato. O carimbo nasce antes do commit. `app/ponto/management/commands/lavrar_he_pendente.py:27–39`, `app/ponto/services/he_pendente_lavrado.py:224–256`, `app/inteligencia/models.py:96`.
2. A integral da Resolver fotografa o retrato anterior em REPEATABLE READ. `app/chamados/services/lista_resolver_lavrada.py:419–432`.
3. O retrato novo confirma e a integral publica. O GET encontra o retrato novo, porém conserva as linhas antigas ao comparar o carimbo com a geração. `app/chamados/services/resolver_lavrado.py:88–100`.

**Main:** o carimbo anterior ao commit foi herdado. A reutilização condicional dos casos antigos foi criada pela F4. O x_3 mostra a leitura anterior pela autoridade viva. `app/chamados/services/resolver.py:64–83`.

**Não há maior atraso entre carimbo e commit provado.** Uma folga temporal suficiente [nao verificado]. [nao verificado]

#### Cura — 7 linhas de produto

Hoje, `app/chamados/services/resolver_lavrado.py:94`:

```python
if hora > geracao or (relavra is not None and relavra > geracao) or mudou_janela:
```

Substituir `_recorte_he` e `_he_atual`, em `app/chamados/services/resolver_lavrado.py:65–100`, por:

```python
def _he_atual(linhas, he_central, agora):
    chamados = [l for l in linhas if l.tipo == 'chamado']
    if he_central is None:
        return chamados
    casos = resolver.com_resposta(resolver.casos_de_he(he_central), agora=agora)
    return chamados + [lavra._linha(c, agora) for c in resolver_caso.enriquecer_casos(casos, agora=agora, dias={})]
```

Ajustar a chamada em `app/chamados/services/resolver_lavrado.py:160`.

A condição mínima é o recorte possuir pendentes, condição já presente em `app/chamados/services/resolver.py:69–83`. Contagem igual também admite pessoas, dias e minutos diferentes. `app/ponto/services/gestao_he.py:426–433,482–495`.

**Quem mais lê/escreve:** `app/chamados/services/resolver_caso.py:395–433`, `app/ponto/services/gestao_he.py:397–433`, `app/ponto/services/he_pendente_lavrado.py:238–256,286–310`.

**Preço:** leitura e apresentação dos recortes de HE pendentes em todo GET autorizado. O custo efetivo e a meta de 1 segundo [nao verificado].

**RED — 40 linhas.** `app/chamados/tests/test_resolver_lavrado.py:302–321`. Usar o escritor real da fixture em `app/chamados/tests/test_resolver.py:83–100`. Reter seu commit com `Event`, publicar a integral mantendo um chamado de Bia, confirmar o retrato de Ana e exigir:

```python
self.assertContains(tela, '35 min')
self.assertContains(tela, 'Atualizado às')
```

Repetir com retrato anterior de 25 minutos, conservando a cardinalidade.

Mutante literal no retorno:

```python
return chamados + [l for l in linhas if l.tipo == 'he']
```

### B3 — PROCEDE

**Bloqueia.** Regressão da cerca de produção, `CLAUDE.md:169–172`.

1. O E4B fotografa o colaborador, incluindo todos os avisos. `app/chamados/management/commands/backfill_fio_morto_e4b.py:505`, `app/chamados/services/foto_e4b.py:329–338`.
2. Outra conexão renova o controle, confirma avisos ou purga confirmados antigos. `app/chamados/services/lista_resolver_lavrada.py:384–394,450–453`.
3. A segunda fotografia acusa escrita de alcance indeterminado. O comando desfaz o ato legítimo. `app/chamados/services/foto_e4b.py:180–199`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:549–565`.

**Main:** pelo x_3, `AvisoResolver` estava fora da fotografia e da lista de tabelas permitidas. A F4 introduziu ambas as permissões. `app/chamados/services/foto_e4b.py:27,329`.

#### Cura — 2 linhas de produto

O comando E4B não é POST da Resolver. Todos os emissores legítimos passam pela seleção de requisição. `app/chamados/services/lista_resolver_lavrada.py:305–321`, `app/core/observ.py:19`, `app/core/middleware.py:76–82`.

Restaurar, em `app/chamados/services/foto_e4b.py:27`:

```python
('core', 'LogAuditoria'))}
```

E em `app/chamados/services/foto_e4b.py:248`:

```python
DecisaoPergunta, FollowupChamado)
```

Remover os blocos de atribuição derivados em `152–176` e captura global em `327–338`.

A cerca continua capturando o DML executado na própria conexão. Qualquer escrita do ato E4B em `AvisoResolver`, inclusive para a própria pessoa, fica proibida. `app/chamados/services/foto_e4b.py:97–123`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:493–495,558–565`.

**Quem mais lê/escreve:** `app/chamados/management/commands/backfill_fio_morto_e4b.py:478–578`, `app/chamados/services/lista_resolver_lavrada.py:345–394`. O marcador B1, modelo `Resolver`, fica fora do recorte da auditoria fotografada. `app/chamados/services/foto_e4b.py:358–371`.

**Preço:** elimina a leitura global de avisos. Uma futura emissão legítima pelo E4B exigiria rever o contrato da cerca. `app/chamados/services/lista_resolver_lavrada.py:305–318`.

**RED — 75 linhas.** `app/chamados/tests/test_e4b_c4_orm.py:296–325`. Em TransactionTestCase, intercalar publicação integral real por outra conexão entre as fotos. Exigir ato e EventoCelula persistidos, controle renovado, aviso confirmado e antigo purgado. No caso negativo, inserir aviso de terceiro na conexão do ato e exigir rollback.

Mutantes literais, independentes:

```python
from chamados.models import AvisoResolver
guardar('avisos_resolver', AvisoResolver.objects.all(), lambda x: [])
```

```python
('core', 'LogAuditoria'), ('chamados', 'AvisoResolver'))}
```

Atualizar `app/chamados/tests/test_e4b_c4v7_memoria.py:441,503–527` para a cerca por conexão. Preservar a quantidade de asserções do censo 77 em `app/chamados/tests/test_e4c_f5_duble_conforme.py:35`. Corte x_1(4), avisos dos atos da Resolver.

### B4 — PROCEDE, COM CAUSA CORRIGIDA

**Bloqueia por dúvida no caminho da fatia.** A primeira leitura atribuiu ao novo atomic uma retenção de travas que já existia. `CLAUDE.md:169–172`, `app/escala/services/cadastro_tipo.py:388–444`.

1. Aceitar folga chama `aceitar_sugestao`, que chama `salvar_tipo`. `app/chamados/views.py:464–467`, `app/chamados/services/limbo_folgas.py:92–102`.
2. `salvar_tipo` já é `@transaction.atomic`. Percorre vínculos por PK de colaborador. `app/escala/services/cadastro_tipo.py:388–389,455–469`.
3. Havendo cobrança viva, a regeneração adquire Empresa e Colaborador. Dois templates com empresas em ordem inversa permitem o ciclo A→B e B→A. `app/ponto/portas/celula.py:266–301`, `app/folha/export.py:601–620`.
4. Outra porta de edição do template também chama `salvar_tipo`. `app/escala/views_wizard.py:132–133`.

**Main:** pelo x_3, o atomic interno e a ordem invertida são herdados. A F4 acrescentou a trava explícita do template e prolongou a retenção até a emissão dos avisos. Deadlock efetivamente ocorrido [nao verificado].

O corte x_1(4) exige fato e aviso juntos. A transação única de todos os vínculos não é exigência desse corte. Entretanto, retirar o atomic exterior da F4 não desfaz o atomic herdado. A separação por vínculo exigiria modificar a porta de escala. `app/escala/services/cadastro_tipo.py:388–484`.

#### Cura — 23 linhas de produto

Fixar a ordem das empresas no topo do ato. A concorrência com o editor legado exige também evitar espera pela segunda empresa quando já se possui a primeira.

Hoje, `app/chamados/services/limbo_folgas.py:94–96`:

```python
tipo = TipoEscala.objects.select_for_update(no_key=True).get(pk=tipo.pk)
antes = tipo.folga_dia_semana
```

Proposta para esse bloco, incluindo import de `OperationalError`:

```python
tipo = TipoEscala.objects.select_for_update().get(pk=tipo.pk)
antes = tipo.folga_dia_semana
empresas = list(EscalaColaborador.objects.filter(
    tipo_escala=tipo, colaborador__empresa_id__isnull=False
).order_by('colaborador__empresa_id').values_list(
    'colaborador__empresa_id', flat=True).distinct())
if len(empresas) > 1:
    from colaboradores.models import Empresa
    from folha.export import travar_entrega
    travar_entrega(empresas[0])
    try:
        with transaction.atomic():
            list(Empresa.objects.filter(pk__in=empresas[1:]).order_by('pk')
                 .select_for_update(no_key=True, nowait=True)
                 .values_list('pk', flat=True))
    except OperationalError as exc:
        causa = exc.__cause__
        if (getattr(causa, 'sqlstate', None) or getattr(causa, 'pgcode', None)) != '55P03':
            raise
        return False, 'Empresas em edição. Tente novamente.'
    for empresa_id in empresas[1:]:
        travar_entrega(empresa_id)
```

Usar `travar_entrega` para registrar as travas na autoridade existente. A regeneração consulta esse registro e aproveita a trava já adquirida. `app/folha/export.py:601–628`, `app/ponto/portas/celula.py:299–301`.

**Quem mais lê/escreve:** `app/escala/services/cadastro_tipo.py:388–484`, `app/escala/views_wizard.py:132`, `app/ponto/services/cadastro_futuro.py:37–67`, `app/chamados/services/limbo_folgas.py:99–115`.

**Preço:** consulta do universo das empresas, trava mais forte do template e possibilidade de recusa explícita antes da escrita sob concorrência com o editor legado. O custo de POST e a estabilidade do universo sob transferência concorrente de empresa precisam ser provados [nao verificado].

**RED — 60 linhas.** Em `app/chamados/tests/test_resolver_decide.py:1102`, acrescentar TransactionTestCase com duas empresas, quatro pessoas, dois templates e cobranças vivas. Usar ordem A1, B1 e B2, A2. Duas conexões reais e barreiras na aquisição das travas. Exercitar dois Aceitar folga e Aceitar folga concorrendo com `salvar_tipo`. Exigir regeneração completa, avisos, ou recusa antes da escrita com repetição bem-sucedida. A captura best-effort da regeneração em `app/escala/services/cadastro_tipo.py:440–442` torna insuficiente verificar apenas o retorno HTTP.

Mutantes literais:

```python
if False:  # substitui if len(empresas) > 1:
```

```python
.select_for_update(no_key=True, nowait=False)
```

## 2. Apetite e concentração das curas

| Bloqueio | Produto | Testes | [nao verificado]
|---|---:|---:|
| B1 | 35 | 80 |
| B2 | 7 | 40 |
| B3 | 2 | 75 |
| B4 | 23 | 60 |
| **Total** | **67** | **255** |

Estimativas do desenho [nao verificado]. Cabem no teto de 90 linhas de produto.

B1 e B3 são complementares, mas exigem alterações em lugares distintos. A auditoria independente resolve a perda de ocorrências. A captura SQL da própria conexão resolve a atribuição concorrente. `app/chamados/services/lista_resolver_lavrada.py:321–332`, `app/chamados/services/foto_e4b.py:97–123`.

O item de fila da primeira leitura permanece no ESMERIL, condicionada à ausência de produtor por porta de produção [nao verificado]. `app/chamados/services/resolver_lavrado.py:152–155`.

## 3. PEDIDO DO CONSTRUTOR

PAPEL: construir  
OBRA: CENTRAL-DE-ACAO-LISTA-F4 — volta 1  
APETITE: 90 linhas de produto, 255 de teste. Alvo de 67 linhas de produto.   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: corte RESOLVER-LE-A-TABELA-JA-2712-1800, `app/docs/CORTES.md:2843`. Resolver deve manter o resultado vivo das decisões após publicação concorrente, mostrar HE atual, conservar a cerca E4B e evitar a inversão de travas do Aceitar folga.

ARQUIVOS

- `app/chamados/services/lista_resolver_lavrada.py:321–453`
- `app/chamados/services/resolver_lavrado.py:65–169`
- `app/chamados/services/foto_e4b.py:27,152–176,248,327–338`
- `app/chamados/services/limbo_folgas.py:92–102`
- `app/chamados/tests/test_resolver_lavrado.py:302–398`
- `app/chamados/tests/test_e4b_c4_orm.py:296–325`
- `app/chamados/tests/test_e4b_c4v7_memoria.py:441,503–527`
- `app/chamados/tests/test_resolver_decide.py:1102`

leitores:
- Lista, avisos e sessão. `app/chamados/services/resolver_lavrado.py:34–61,147–169`.
- Autoridade da HE. `app/ponto/services/gestao_he.py:397–433`.
- Cerca e registro de escritas. `app/chamados/management/commands/backfill_fio_morto_e4b.py:549–565`.
- Travas adquiridas. `app/folha/export.py:623–628`.

escritores:
- Aviso e integral. `app/chamados/services/lista_resolver_lavrada.py:345–453`.
- Auditoria pela porta existente. `app/core/observ.py:94–153`.
- Cadastro do template. `app/escala/services/cadastro_tipo.py:388–484`.
- Regeneração. `app/ponto/portas/celula.py:270–301`.

decisoes:
- D1. B1 registra cada falha independentemente da sessão. O relógio baixa somente UUIDs fotografados. `app/chamados/services/lista_resolver_lavrada.py:321–453`.
- D2. B2 relê os recortes HE pendentes pela autoridade existente. `app/chamados/services/resolver.py:64–83`.
- D3. B3 retira AvisoResolver da fotografia E4B e da permissão de DML. `app/chamados/services/foto_e4b.py:27,329`.
- D4. B4 mantém fato e aviso juntos e ordena as travas anteriores à propagação. `app/chamados/services/limbo_folgas.py:92–102`.
- D5. Teste vizinho E4B muda exclusivamente pelo corte x_1(4), preservando a recusa de escrita do ato em terceiros. `app/chamados/tests/test_e4b_c4v7_memoria.py:503–527`.

RED: B1 duas sessões concorrentes e integral intermediária. B2 retrato confirmado depois da fotografia, com e sem cardinalidade alterada. B3 publicação concorrente e DML próprio proibido. B4 empresas inversas, editor concorrente e conservação dos fatos. Usar os trechos e mutantes desta leitura, nas referências acima.

GUARDA: x_1(4), (5), (7) e (8). Preservar rollback, alcance integral dos avisos, matriz x_4 M04/M18/M22/M28, controle válido, competência exportada e medição do custo de decisão. Preparar os casos para conferência pela sessão. `CLAUDE.md:166–179`.

perguntas de lei: 0

PROIBIDO: migration, tocar `ponto/`, `folha/`, gaveta, Central, alterar juiz, afrouxar teste vizinho sem o corte citado ou criar nova tabela. `app/docs/CORTES.md:2843`.

ENTREGA: diff dos arquivos autorizados, contagem de linhas a

[truncado em 20000 de 20246 caracteres]

## 28/12 00:16 · sessao ba447a5e1106 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 400 desde e83d56de4 de 400, teste 817 de 800 | proximo: Code executar RED-CERTO e conferir a pista | onde: app/colaboradores/services/estrutura.py:397

## Entrega

Diff gravado na cópia, com 15 arquivos alterados.

- **Produto:** 400 linhas, teto atingido.
- **Testes:** 803 linhas, mais 14 linhas de registro consumido pelo selo em `app/core/mapa_passivo.txt:45`. Excesso de 17 linhas.
- BASE `702b0c36fb448f6dcf1f5e04d81541a4d009dc8a` conferida pelo Git.

## As 159 quedas

| Quantidade | Causa | Classificação e conserto |
|---:|---|---|
| 38 | Preparo dos colaboradores | Teste. Ator superusuário próprio no preparo compartilhado. `app/core/tests/test_painel_campo.py:55` |
| 112 | Mesmo preparo no core | Teste. Reutiliza a mesma correção. `app/colaboradores/tests/test_ligacao_conta.py:40,59,63` |
| 1 | Travas excedentes na recusa por posto | Produto. A guarda da conta passa para depois da recusa por postos. `app/colaboradores/services/estrutura.py:451-456` |
| 1 | Deadlock | Produto. A ligação precede a trava da conta, com `FOR NO KEY UPDATE`. `app/colaboradores/services/estrutura.py:397-399,448-456` |
| 1 | Âncora muda durante desligamento | Produto. Reutiliza o colaborador já relido sob trava e confere a conta depois da recomposição. `app/colaboradores/services/desligamento.py:174,186` |
| 1 | Quatro sítios da AplicacaoConvencao | Produto. Admin usa seu queryset existente. `app/core/admin.py:136-138` |
| 1 | Replay de credenciais | Teste. Relógio congelado, com avanço explícito antes da troca da senha. Causa temporal exata da queda [nao verificado]. `app/core/tests/test_replay_credenciais.py:52-62` |
| 1 | Relógio solto | Teste. Congelamento da classe nova. `app/core/tests/test_chave_contas.py:25` |
| 1 | Mapa de contrato | Registro. Censo confirmou os 13 escritores preexistentes em e83d56de4. `app/core/mapa_passivo.txt:45` |
| 1 | Prazo do Chromium | Indício de interferência do relógio no ambiente de teste. Origem [nao verificado]. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:150-181` |
| 1 | R6, console após veredito | Indício de relógio congelado no ambiente de teste. Origem [nao verificado]. `app/core/tests/test_smoke_veredito_encerra.py:233-238` |
| **159** | | **157 encaminhadas por alterações; 2 dependem de investigação na pista.** Resultado efetivo [nao verificado]. |

Os POSTs reservados do smoke usam o superusuário do preparo. O caso que mede a releitura das permissões continua com ator comum e conta-alvo comum. `app/core/tests/test_smoke_supervisao_campo.py:1552-1568`.

## RED 56

A tela oferece contas editáveis conforme a autoridade vigente. A ligação superusuária permanece visível para a conta comum, com seus controles de troca e exclusão retirados.

- Contexto e opções — `app/core/views_painel_campo.py:116-117,165`.
- Linha do supervisor — `app/templates/core/partials/_supervisores_linha.html:7-15`.
- Gaveta — `app/templates/core/partials/_supervisor_gaveta.html:34-43`.
- RED nas duas cascas, incluindo POST forjado e preservação dos controles da conta comum — `app/core/tests/test_chave_contas.py:488-525`.

## Defeitos a plantar pelo Code

| Sítio | Mutante literal | RED esperado |
|---|---|---|
| `estrutura.py:399` | `no_key=True` → `no_key=False` | Conferência SQL em `test_ligacao_conta.py:153-163`. |
| `estrutura.py:455-456` | Mover o bloco `for conta_id in sorted(...)` com `_conferir_conta_protegida(conta_id, ator)` para antes de `ligacao = next(...)`. | Recusa por posto e ordem das travas. |
| `views_supervisao_campo.py:232` | `travar=False` → `travar=True` | Ordem Posto → LigacaoConta na exclusão. |
| `desligamento.py:174` | `credenciais._travar_alvo(dono.usuario_id, ator)` → `pass` | RED do agendamento protegido. |
| `desligamento.py:186` | A mesma chamada → `pass` | RED 22, desligamento protegido antes da escrita. |
| `desligamento.py:186` | Restaurar `credenciais._travar_alvo_colaborador(dono, request)` antes de `sob_c = fecho_do_repasse(dono, ())`. | RED da recomposição da âncora. |
| `admin.py:138` | `self.get_queryset(request)` → `User.objects` | Selo dos quatro sítios. |
| `admin.py:144` | Retirar individualmente `'groups'` ou `'user_permissions'` do conjunto comparado ao POST. | RED 30 e 31. |
| `views_supervisao_campo.py:89` | `ligacao.usuario.is_superuser` → `False` | RED 56. |
| `views_supervisao_campo.py:124` | Retirar `if incluir_super or not conta.is_superuser`. | RED 56, conta protegida oferecida à conta comum. |
| `views_painel_campo.py:116` | `incluir_super=tem_acao(request.user)` → `incluir_super=True` | RED 56. |
| `views_painel_campo.py:117,165` | `tem_acao(request.user)` → `True`, individualmente. | RED 56, controles expostos. |
| `_supervisores_linha.html:7,15` e `_supervisor_gaveta.html:34` | `{% if pode_escrever_privilegios or not carga.conta_protegida %}` → `{% if True %}`, individualmente. | RED 56. |
| Mesmos três sítios | Retirar `or not carga.conta_protegida`. | Contraprova dos controles comuns. |

Execução e mordida dos mutantes **[nao verificado]**.

## Conferências realizadas

- AST dos 12 arquivos Python modificados, sem erro de sintaxe.
- Censo estático de privilégios retornou zero escritas fora do registro. `app/core/censo_escritas.py:886-901`.
- Mapa de contrato com 91 módulos, zero novos sem registro e zero sobras indevidas no passivo. `app/core/mapa/contrato.py:180`.
- `git diff --check` sem apontamentos.

## O que ficou de fora

- Diagnóstico da interferência do relógio nos dois smokes de encerramento. Custo da eventual correção [nao verificado].
- Conferência da promoção concorrente do alvo entre a conferência inicial da exclusão e a escrita dos postos. A releitura protegida no desligamento ocorre dentro da transação atômica. A antecipação dessa releitura, depois das travas das ligações e antes da escrita dos postos, custaria aproximadamente três linhas adicionais de produto. `app/core/views_supervisao_campo.py:232-261`.
- Suite inteira, comprovação dos REDs, mutantes, verificador e APROVA-DIFF [nao verificado]. [nao verificado]
- Igualdade dos 891 booleanos de produção para as 27 contas [nao verificado]. A fixture sintética do caso JSP06 permanece em `app/core/tests/test_chave_contas.py:686`.

**Parei no teto de produto.** O diff segue para o Code.

## 28/12 00:15 · sessao f5e98c9fe8d0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | passos 9 | serve sem tocar o motor: nao | os 19 primeiros: certos 5, so a medida 14, errados 0 | proximo: conferir o desenho unico no papel | onde: app/ponto/motor_calculo_v2.py:1931

**O contrato inteiro depende de novo ! do Ronald para o motor.** Reunir a jornada, atribuir seu dia e reconhecer a pausa resolve a geometria. Recuperar a entrada antecipada e valorar corretamente a pausa exige mudar a conta. A autorização atual permite escrever o contrato. `CLAUDE.md:123`, `app/docs/CORTES.md:916,2239`, x_1.

A conferência do aval consta como verde em x_8. Nesta leitura, os endereços foram conferidos na cópia. A numeração de algumas referências dos anexos deslocou-se. [nao verificado]

## 1. Por que os dois candidatos se estragaram

### 1.1. Os quatro defeitos de geometria

| Causa | Condição atual que parte a jornada | Local |
|---|---|---|
| C1 | A ida à pausa está a até 90 min de uma borda externa | `app/ponto/turnos.py:1474` |
| C2 | A volta está a até 90 min de uma borda externa | `app/ponto/turnos.py:1480` |
| C3 | A saída final ainda seria absorvível como intervalo | `app/ponto/turnos.py:1482` |
| C4 | A ata se abstém e a inversão dos tipos gravados governa o pareamento | `app/ponto/turnos.py:1389,1697` |

Uma vez separados os fragmentos, três condições podem atribuir a cauda ao dia seguinte. Entrada depois do `hf`, véspera ocupada por um fragmento anterior ou véspera sem marcos. `app/ponto/turnos.py:308,1283-1289`.

### 1.2. Candidatos 1 e 2 — perda de trabalhado

Os dois candidatos acrescentam, antes da alimentação de `_iv`, uma condição que reconhece quatro marcas e carimba as duas internas como pausa. A saída final passa a ter papel S compulsório. Referência ao código original em `app/ponto/turnos.py:1333,1362,1389`, diff de x_6.

O resultado chega ao motor como um único período. Isso modifica três perguntas financeiras.

| Pergunta | Dois pares separados | Um par com pausa |
|---|---|---|
| Janela de HE | Cada par passa pelo julgamento das pontas, podendo obter respostas diferentes da L-084 | As duas pontas externas governam a janela da jornada |
| Entrada antecipada | Uma perna pode escapar ao recorte pela L-084 ou por ausência de marco aplicável | Se a janela se aplica, a entrada efetiva é deslocada ao marco |
| Pausa | O vão entre pares fica fora dos períodos. Cada período pode indenizar uma pausa aparentemente ausente | A pausa entra na conta, sofre recorte financeiro e pode deixar de alcançar o gatilho da indenização |

`app/ponto/motor_calculo_v2.py:1748-1864,1931-1969,3188-3232,3647-3692`.

A perda da antecipação acontece precisamente se `_janela_do_dia` devolve uma janela aplicável, inexiste autorização e `entrada_efetiva` devolve minutos exteriores. A linha 1969 devolve o marco em lugar da batida.

**Essa condição contraria o ENTRADA-IGUAL-SAIDA-V2 quando aplicada ao trabalhado e noturno dos turnos contínuos que cruzam a meia-noite.** `app/docs/CORTES.md:916`.

| Caso | Trabalhadas pela lei | Mecanismo da perda dos candidatos |
|---|---:|---|
| col923 16/12 | 604:58 | Recorte da entrada antecipada após reunião |
| col923 17/12 | 508:36 | Mesmo recorte, com pausa efetiva submetida à janela |
| col923 18/12 | 494:49 | Mesmo mecanismo, pausa efetiva de 82:26 |
| col923 19/12 | 523:39 | Mesmo mecanismo, pausa efetiva de 58:24 |
| col382 20/12 | 522:10 | Reunião das duas pernas e recorte contra o `hi` cadastrado de 23:50 |

Fontes dos gabaritos e das divergências, x_7 casos 1 e 16–19. Mecanismo em `app/ponto/motor_calculo_v2.py:1957-1969,3192-3221`. Valores individuais perdidos e respostas efetivas da janela nos candidatos [nao verificado].

Há uma confirmação aritmética adicional em col382 **19/12**. O par reunido, recortado entre 23:50 e 05:01:21, mede 311:21. Como fica abaixo de 360 minutos, o ramo 12x36 sequer desconta a pausa. Isso explica os 311,4 minutos apresentados pelo candidato, contra os 491,6 factuais. `app/ponto/motor_calculo_v2.py:3193,3206-3221`, x_7 caso 61.

### 1.3. Candidato 2 — os 12 dias zerados

A causa está na combinação de três alterações ou leitores existentes.

1. O candidato acrescenta `_pausa_sem_batida` quando as bordas possuem batida real, mas existe luz interna sem batida correspondente. Publica o dia em `atas_recusadas`. Diff x_6 sobre `app/ponto/turnos.py:1669,1741`.
2. Seu novo `__bool__` mantém verdadeiro o mapa vazio com recusas, permitindo que a recusa atravesse `... or None` no motor. `app/ponto/motor_calculo_v2.py:556-559`.
3. O adaptador marca a entrada daquele turno em `entradas_recusadas` e exclui seu período inteiro. A tentativa posterior de recuperação pela ata também recebe `ata_recusada=True`, resulta em `desalinhado` e é descartada. `app/ponto/adaptador_motor.py:54-81`, `app/ponto/juiz_batida.py:348-350`, `app/ponto/motor_calculo_v2.py:673,689-692`.

Essa combinação explica a exclusão dos períodos informada para col499, col642, col709 e col868. A confirmação de cada luz que acionou a recusa está [nao verificado].

A condição de recusa que protege a propriedade de uma batida foi reutilizada para denunciar uma pausa ausente da ata. As consequências são diferentes. A primeira protege contra duplicidade. A segunda precisa conservar o trabalho comprovado. `app/ponto/juiz_batida.py:348-350`, `app/docs/LEIS.md:79-83`.

### 1.4. col859 — 25 e 26/08

O candidato 1 permite fechar a jornada na quarta marca, mesmo havendo seis marcas pertencentes ao turno. A quarta marca é 05:00 e as duas seguintes são 05:10 e 07:09. A seleção usa somente `b`, `_i+1` e `_i+2` e grava o fechamento em `saidas_continuas`. Diff x_6 sobre `app/ponto/turnos.py:1333`.

O fechamento em 05:00 deixa a entrada de 05:10 exposta à atribuição de outro dia por `_vespera` e `_data_do_turno`. `app/ponto/turnos.py:308,1283-1289`.

O candidato 2 acrescenta `segue`, que impede aquela decisão quando a marca seguinte é E, o vão cabe no limite da pausa e o total permanece dentro do teto. Isso explica a proteção pretendida para col859. Diff x_6.

O dado confirma que o candidato 1 deslocou 05:10 e 07:09 para 26/08 e que o candidato 2 preservou o dia. Os tipos completos, a ata e a confirmação de que `segue` foi o ramo decisivo estão [nao verificado]. x_7 casos 7–8.

## 2. O desenho único

### D1 — Uma entrada, com classe e vínculo do dia

Carregar as marcas apuráveis, em ordem de instante, DNA congelado, ata, vínculos vigentes e última batida, sob o mesmo instante de referência.

Determinar a classe pelo desenho da escala. A classe fornece o separador vigente:

- Base, inclusive 12x36 e Comercial contínuo — 3 h.
- Partido — 0 h, seus blocos são separados.
- Plantão — 8 h.
- Pausa declarada pela ata — sem teto próprio de pausa.

Regra PAR-PELO-TURNO-V6, `app/docs/PROMPTS.md:2852`, L-091, `app/docs/LEIS.md:126`.

Uma troca de vínculo separa as jornadas que pertencem aos dois vínculos. O exemplo 22–02 e 06–11 produz 240 minutos em D e 300 em D+1, com alerta de interjornada. L-132, `app/docs/LEIS.md:155`.

**Onde mora:** `app/ponto/turnos.py::_turnos_do_colab_puro:1890`, com `CargaDaJanela:3309` e a autoridade de vínculo já utilizada em `:1927`.

Limite do passo: nenhuma alteração de cadastro, batida ou separador por classe.

### D2 — A ata atribui papéis às marcas comprovadas

Uma luz pode atribuir papel quando corresponde a uma batida real, identificada sem ambiguidade, no vínculo e no dia da ata. A resolução do instante utiliza a própria marca, com seus segundos.

Se uma ata disputa a propriedade de uma marca pertencente a outra jornada, aplica-se a recusa de propriedade existente. Se falta correspondência de uma luz interna, conserva-se a geometria comprovada e a pergunta da pausa faltante, quando cabível.

Uma luz interna inválida, por si, jamais apaga um par externo comprovado.

**Onde mora:** `app/ponto/turnos.py::papel_por_minuto_da_ata:1562,1669-1697`, `app/ponto/juiz_batida.py::periodos_do_dia:225`.

Mandam L-087, L-030, L-033 e L-088. `app/docs/LEIS.md:78,83,121-122`.

Limite: preservar a proteção contra dupla reivindicação e distinguir abstensão sobre a pausa de recusa de propriedade.

### D3 — Formar a jornada inteira antes de fechar seus fragmentos

Partir da entrada comprovada e examinar a sequência completa de marcas pertencentes ao mesmo vínculo.

1. Uma pausa fechada declarada pela ata torna-se miolo.
2. Sem declaração, uma ida seguida de retorno, com trabalho comprovado depois do retorno, torna-se pausa quando o vão é positivo e cabe no separador da classe de D1.
3. Repetir o exame se houver outra pausa. A quarta marca pode ser a ida de uma segunda pausa.
4. No Partido, as bordas dos blocos continuam formando seus próprios pares.
5. Vão superior ao separador da classe, ou mudança de vínculo segundo D1, separa jornadas.
6. Vão de aproximadamente 10 h separa pelas três classes citadas, salvo uma pausa efetivamente declarada pela ata.

As quatro marcas da forma E–S–E–S, com uma pausa interna comprovada em escala contínua, cabem nessa decisão mesmo quando a ida ou a volta está próxima do início ou fim previsto. Desaparecem os vetos C1 e C2 como critérios de separação.

**Onde mora:** `app/ponto/turnos.py::parear_turnos:1177,1320-1333,1416-1420,1474-1487`.

Mandam PAR-PELO-TURNO-V6 e L-032. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:82`.

Limite: preservar órfãs, ecos, pares degenerados e perguntas de marcas faltantes. Uma sequência com papéis sem solução pela ata ou pelas regras posicionais continua exigindo confirmação. `app/ponto/turnos.py:1425,1493-1496`, `app/docs/LEIS.md:122`.

### D4 — Fechar pela saída posicional, quando a pausa já fechou

Se existe pausa fechada e uma última marca comprovada depois dela, dentro da jornada determinada por D1 e D3, essa marca é a saída. Vale inclusive para última E gravada.

Na configuração E–S–S–E, quando a ata se abstém, o critério posicional existente de pausa interior única permite reconhecer a ida e a volta e aplicar L-115 à última E.

Uma saída final absorvível pelo horário da pausa declarada permanece saída quando a pausa já está fechada. Resolve C3 e C4.

**Onde mora:** `app/ponto/turnos.py::_borda_posicional:621`, integrado à decisão de `parear_turnos:1365-1389,1482`.

Mandam L-115 e L-087. `app/docs/LEIS.md:158,121`.

Limite: L-115 continua sem alcance sobre a última E solta sem pausa fechada. O raio de 90 minutos permanece na atribuição de marcos da ata.

### D5 — O previsto mais 4 h vira aviso

Com as marcas da jornada determinadas pelos passos anteriores:

- Duração de até 26 h permite o fechamento pelas provas de continuidade.
- Exceder o previsto mais 4 h produz o aviso C9.
- Exceder 26 h continua separando a entrada e a saída.

O limite de 14 h existente em outros ramos precisa deixar de impedir a mesma jornada quando sua única justificativa é o teto antigo de continuidade.

**Onde mora:** `app/ponto/turnos.py::_teto_da_jornada:73`, `parear_turnos:1357,1440-1463`, `_cabe_na_jornada_da_vespera:223`, `_fechar_aberto_com_saida_seguinte:1071`, `_fechar_aberto_na_pausa_sem_volta:1162`.

Mandam TETO-VIRA-AVISO e PAR-PELO-TURNO-V6. `app/docs/CORTES.md:912`, `app/docs/PROMPTS.md:2852`.

Limite: o aviso fica vinculado ao par apurado. A expiração de um turno ainda aberto, em `turnos.py:1972-1990`, conserva sua pergunta própria.

### D6 — Atribuir um dia à jornada, uma única vez

A jornada fechada recebe o dia da entrada. A entrada atrasada que efetivamente cumpre o turno noturno da véspera conserva o dia previsto de início.

A associação à véspera consulta o vínculo, os marcos daquele dia e a continuidade já demonstrada. Uma vez reunida, toda a madrugada recebe a mesma `data_turno`.

A folga sem marcos pode conter uma jornada completa. A ausência de previsão nessa data deixa de separar suas próprias pernas.

**Onde mora:** `app/ponto/turnos.py::_data_do_turno:255`, `_mk:319`, `_vespera:1241`.

Manda L-085, subordinada à troca de vínculo da L-132. `app/docs/LEIS.md:119,155`.

Limite: as guardas que preservam uma jornada diurna verdadeira em D+1 permanecem necessárias. A herança financeira por seis horas deixa de participar dessa decisão.

### D7 — Entregar a pausa real junto com o par

O resultado do juiz contém:

- Dia da jornada e vínculo.
- Entrada e saída, identificadores das marcas e instantes reais.
- Pausas fechadas, com seus instantes.
- Estado aberto ou fechado, recusas de propriedade e aviso C9.
- Informação da pausa declarada e da pausa efetivamente batida.

`_pares_marcados` já reconhece pares internos. A duração crua deve viajar inclusive quando a valoração existente rejeita uma pausa abaixo do piso de 15 minutos.

**Onde mora:** `app/ponto/turnos.py::_pares_marcados:781`, `intervalos_do_turno:485`, `app/ponto/adaptador_motor.py::periodos_de_turnos:36`.

Mandam L-031, L-032 e L-087. `app/docs/LEIS.md:79-82,121`.

Limite: nenhuma janela financeira é aplicada pelo juiz ou pelo adaptador. [nao verificado]

### D8 — O motor aplica entrada e saída simétricas

Para 12x36 ou Comercial cujo desenho cruza a meia-noite, havendo entrada antes do marco ou saída posterior ao marco:

- Trabalhado e noturno leem o intervalo factual, descontando as pausas efetivas nele.
- A base de HE continua limitada pela janela e pelas decisões de HE.
- A pontualidade aplica a L-084 e o teto da L-093 ao trabalhado real do dia.
- Partido e turnos diurnos conservam a janela vigente.

Uma única consulta à janela fornece as pontas financeiras usadas nas três contas.

**Onde mora:** `app/ponto/motor_calculo_v2.py::_janela_do_dia:1748`, `_entrada_efetiva:1931`, `_janela_do_par:2021`, `_aplicar_teto_pontualidade:1205`, `Motor12x36.calcular_periodo:3179`, `MotorComercial.calcular_periodo:3638`.

Mandam ENTRADA-IGUAL-SAIDA-V2, L-097, L-084, L-093 e L-TETO-USA-O-TRABALHADO-REAL. `app/docs/CORTES.md:916`, `app/docs/LEIS.md:113,117-118`, `app/docs/PROMPTS.md:14`.

Limite: nenhuma HE automática pela recuperação da antecipação. O RED 23h–05h, batidas 22h30–04h30, continua com desconto zero.

### D9 — Valorar a pausa por sua duração efetiva

Separar três parcelas aritméticas.

- Trabalho factual, com as pausas efetivas descontadas uma vez.
- Trabalho dentro da base da HE, com a interseção das pausas e dessa base.
- Gozo efetivo da pausa batida, usado para calcular o suprimido.

Para a pausa batida a menor, `suprimido = máximo(0, devido − batido)`. Até 10 minutos, indenização zero. Acima de 10 minutos, indenização integral do suprimido. O devido vem do cadastro pertinente.

O gatilho da pausa devida precisa ser julgado sobre a jornada pertinente antes de descontar a própria pausa, incluindo o caso col788 já respondido em x_3.

**Onde mora:** `app/ponto/motor_calculo_v2.py::_intra_minima:2129`, `_pausa_pre_assinalada:2157`, `Motor12x36.calcular_periodo:3196-3230`, `MotorComercial.calcular_periodo:3663-3690`.

Mandam L-031 e seu complemento, L-032 e TOLERANCIA-INTRA-10. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:1110`.

Limite: preservar a pausa pré-assinalada, a regra SDF por cadastro e os casos especiais já decididos para a pausa na cauda. `app/docs/PROMPTS.md:3071`. A extensão do gatilho de jornada superior a seis horas a outras situações limítrofes exige a conferência do contrato e da bateria.

## 3. Um lugar só

O caminho proposto é:

```text
CargaDaJanela
    -> turnos_do_colab / corpo puro existente
        -> parear_turnos: D1 a D6
        -> resultado completo da jornada: D7
            -> histórico, presença, espelho, C9
            -> adaptador_motor -> motor: D8 e D9
```

Hoje o motor monta a geometria em `turnos_via_autoridade`, perde o dia no adaptador, monta outro pareamento para obter o mapa do dia e ainda substitui períodos pela ata. `app/ponto/motor_calculo_v2.py:509-588,668-780,2734-2742`, `app/ponto/adaptador_motor.py:80`.

### Fora do motor

- D1–D7, incluindo a composição da ata com as marcas e o separador correto.
- Entregar a jornada completa por resultado da autoridade existente, com identidade pelo par e dia.
- Eliminar a perda de dia no adaptador e a recusa indevida de períodos.
- Uniformizar a alimentação das portas e a leitura do aviso C9.

`app/ponto/turnos.py:1890,3309`, `app/ponto/adaptador_motor.py:36-82`.

### Dentro do motor — somente com !

- Consumir o par, dia e pausa provenientes do mesmo julgamento.
- Retirar o segundo pareamento e a substituição posterior pela ata.
- Fazer os 14 lugares lerem a resposta entregue, incluindo a retirada da herança.
- Aplicar D8 e D9.

`app/ponto/motor_calculo_v2.py:587,668-780,976-1004,2798-2826,1931-2044,3196-3232,3663-3692`, `CLAUDE.md:123`.

## 4. A entrada única antes dos 14 lugares

Os contraexemplos da MOTOR demonstraram duas falhas anteriores à conta.

| Contraexemplo | Defeito demonstrado | Exigência do desenho |
|---|---|---|
| `verif_n1v`, borda da competência | Par de mais de 24 h muda conforme a janela | Mesma carga das duas pontas e mesmo julgamento dos 26 h |
| `verif_n1y`, borda da competência | Espelho omite célula da véspera e fecha par que fechamento e histórico separam | Carregar DNA, ata e vínculo também da jornada vizinha |
| `verif_n1v`, turno vivo | Turno diurno muda de tipagem | Mesma geometria e mesmo instante de referência |
| `verif_n1y`, turno vivo | Mapa do teto passa a decidir véspera, presença e próximo tipo | O aviso C9 lê o resultado de D5. Dia e presença vêm do juiz |

`app/docs/RELATO.md:6054,6199`, `app/docs/CORTES.md:1005-1006`.

A carga precisa ser completa para a decisão e recortada **depois** pelo dia e vínculo da jornada. Espelho e fechamento podem exibir ou apurar janelas distintas da mesma resposta.

- Histórico já recebe marcas, células, vínculos e DNA em `_turnos_do_colab_puro`. `app/ponto/turnos.py:1890-1969`.
- Espelho carrega células ampliadas, mas recorta parte dos insumos. `app/ponto/services/espelho.py:1105-1115`.
- Fechamento carrega marcas e células em lote e ainda recorta as batidas por fatia. `app/ponto/services/fechamento.py:849-886,400-424`.
- Turno vivo utiliza outra montagem pela escala vigente. `app/ponto/turnos.py:2245-2315`.
- C9 lê atualmente os pares separados pelo teto. Passa a ler os pares fechados com aviso, pelo carimbo existente adaptado à regra vigente. `app/ponto/turnos.py:172-222`, `app/ponto/services/teto_na_lista.py:68-69`.

Só depois dessa convergência é possível retirar a herança sem perder caudas ou duplicar pagamentos na virada. `app/ponto/motor_calculo_v2.py:2798-2850`, `app/docs/CORTES.md:1006`.

## 5. Por que a obra anterior fechou

**NOTURNO-NAO-APURADO**, fechada em 21/12/2026 às 12:04 pela opção (b) do NOTURNO-2A-VOLTA-2112-1035. `app/docs/BACKLOG.md:2165`.

- A volta e5b apresentou 14 regressões na inteira, sendo oito FAIL e seis ERROR. A autópsia atribuiu os seis a fixtures e os oito a expectativas anteriores ao V2. `app/docs/RELATO.md:531`.
- Ronald concedeu mais uma volta, e5c, mantendo a condição de recuperar minutos em trabalhado e noturno, com pontualidade preservada. `app/docs/PROMPTS.md:4170`.
- A medida da e5c bloqueou pelo caso N12. Escala 19h–07h e batidas 17h30–18h30, com trabalhado aumentando 60 minutos e saída antecipada passando de 570 para 600. `app/docs/RELATO.md:4186`.
- A lista final da competência 12 ficou com 91 dias para o DP e 22 para o admin. A cura da entrada ficou sem pouso. `app/docs/RELATO.md:4194`, `app/docs/CORTES.md:2239`.

D8 conserva simultaneamente o trabalhado factual, a base financeira e o insumo da pontualidade. A prova N12 entra no portão da cura conjunta, junto com a prova 22h30–04h30. A preservação dos valores de pontualidade na frota continua **SO A MEDIDA**.

## 6. Prova no papel

A classificação **certo** nesta seção significa que a resposta pedida de dia, trabalhado ou pausa é derivável dos fatos fornecidos e dos passos. A apuração integral das rubricas permanece [nao verificado].

### 6.1. Os 19 primeiros

Fontes de cada linha são os respectivos casos de x_7. Regras aplicáveis em `app/docs/LEIS.md:80,82,119,121,155,158`, `app/docs/CORTES.md:916`.

| Caso | O que a lei manda | O que o desenho dá | Passos |
|---|---|---|---|
| 1 col382 20/12 | 522:10, pausa paga 0, di

[truncado em 20000 de 27343 caracteres]

## 28/12 00:14 · sessao 9453d5687ab5 · - · - · origem=Ronald (tmux)

B1 procede e bloqueia. A regressão exige que o último marcador da sessão sobreviva para um ato já observado pelo relógio, enquanto outro ato confirmado depois da fotografia perde o marcador. Nesse cenário, `_reconciliar` elimina o marcador sobrevivente e devolve o caso antigo. `app/chamados/services/resolver_lavrado.py:34–61`.

A cura recomendada é uma ocorrência independente em `LogAuditoria`, usando o escritor existente `core.observ.evento`, com confirmação também independente pelo relógio, dentro da mesma fotografia e transação que publica os casos. `app/core/observ.py:95–153`, `app/chamados/services/lista_resolver_lavrada.py:421–453`.

O RED precisa de dois POSTs, uma sessão compartilhada, três falhas SQL seletivas e uma publicação entre os commits. A última gravação da sessão deve sobrescrever precisamente o marcador do ato que o relógio ainda não observou. `app/chamados/tests/test_resolver_lavrado.py:376–398`, `app/chamados/tests/test_avisos_resolver.py:49–59`.

Execução, custo efetivo e ocorrência em produção [nao verificado]. Nenhum arquivo alterado.

## 28/12 00:14 · sessao a61251393dd0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: separador por classe supera a regra das 11 h | dos 9 vaos: 9 respondidos pelo separador, com ressalva da ata | dos 3 dias: 0 respondidos integralmente | das 4 perguntas: 3 respondidas pela regra, 1 para o Ronald | proximo: confirmar os dados faltantes com o DP e decidir o par continuo na troca de vinculo | onde: app/docs/PROMPTS.md:2852, app/docs/LEIS.md:155

## 1. Os nove vãos

**A regra vigente**

- O previsto mais 4 h vira aviso. As 26 h continuam cortando. `app/docs/CORTES.md:911`.
- O separador é Base 3 h, Partido 0 h, Plantão 8 h. A pausa reconhecida pela ata não tem esse teto. `app/docs/PROMPTS.md:2852`.
- A jornada pertence ao dia em que começou, pela L-085. `app/docs/LEIS.md:119`.
- A V3 dizia que somente vão de 11 h ou mais separava jornadas. A V4 substituiu a V3, a V5 substituiu a V4 e a V6 substituiu integralmente a V5. `app/docs/PROMPTS.md:2829,2839,2844,2852`.
- Embora o aval de 17/12 às 17:05 ainda citasse a V3, o das 18:05 determinou expressamente a prevalência da V6 como regra de negócio. `app/docs/CORTES.md:908,911`.

**Aplicação aos casos do anexo x_3.** Todos os nove vãos superam 8 h. Portanto, pelo separador exclusivamente por duração, todos separam nas três classes. As duas jornadas abaixo são a resposta para esse enquadramento. Os papéis individuais das marcas, a classe cadastrada, a existência de pausa reconhecida pela ata e eventuais divisões internas adicionais estão [nao verificado]. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:119,121`.

| Caso | Jornada anterior | Jornada seguinte | Vão |
|---|---|---|---|
| 158 col944 | 26/10 — 13:57, 20:58 | 27/10 — 07:11, 12:54, 13:54, 15:21 | 10h13 |
| 160 col962 | 26/09 — 12:42, 17:00, 18:00, 21:01 | 27/09 — 07:18, 12:50, 13:51, 15:23 | 10h17 |
| 161 col962 | 21/11 — 12:46, 17:01, 18:01, 21:00 | 22/11 — 07:53, 13:01, 14:00, 15:28 | 10h53 |
| 162 col962 | 05/12 — 12:53, 17:13, 21:02 | 06/12 — 07:55, 13:04, 14:06, 15:20 | ≈10h53 |
| 170 col990 | 24/10 — 12:40, 17:04, 18:01, 21:00 | 25/10 — 07:00, 12:00, 13:03, 14:00 | 10h |
| 171 col990 | 07/11 — 12:40, 17:11, 18:11, 21:00 | 08/11 — 07:00, 11:38, 12:38, 14:00 | ≈10h |
| 172 col990 | 21/11 — 12:40, 17:30, 18:30, 21:01 | 22/11 — 07:00, 11:17, 12:16, 14:00 | ≈9h59 |
| 173 col990 | 10/12 — 12:40, 17:43, 18:43, 21:00 | 11/12 — 07:00, 13:19, 14:19, 15:20 | 10h |
| 174 col990 | 19/12 — 12:40, 17:01, 18:00, 21:01 | 20/12 — 07:00, 11:00, 12:00, 14:02 | ≈9h59 |

Fonte de todas as linhas: marcas do anexo x_3; separação pela V6 (`app/docs/PROMPTS.md:2852`) e atribuição do dia pela L-085 (`app/docs/LEIS.md:119`).

**Conferência adicional das 26 h.** A reunião integral dos casos 160, 161, 162 e 173 produziria jornadas de, respectivamente, 26h41, 26h42, 26h27 e 26h40, pelas marcas fornecidas. O limite absoluto também impede essas reuniões integrais. `app/docs/CORTES.md:911`.

Nos outros cinco, a reunião cabe nas 26 h, mas encontra o separador por classe. Para afastar definitivamente a exceção da ata, falta a própria ata desses dias [nao verificado]. `app/docs/PROMPTS.md:2852`.

**Consequência para o contrato:** a atribuição ao dia seguinte, nesses nove vãos, deixa de ser automaticamente um erro dos candidatos. Os demais papéis e valores precisam de prova própria. `app/docs/LEIS.md:138`.

## 2. Os três dias das horas — col174

A regra ENTRADA-ESQUECIDA-OPCAO-B determina que, havendo três marcas correspondentes à saída da pausa, retorno e saída final, a entrada fica faltando, o chamado pede a entrada e a folha segura. Sua aplicação foi condicionada à limpeza da lista pelo DP. `app/docs/LEIS.md:652`, `app/docs/CORTES.md:1618`.

Pelos marcos cadastrados no anexo x_6 (21:00–05:00, pausa 02:00–03:00), as três sequências são compatíveis com essa figura. A L-087 permite corrigir os papéis pelo marco. `app/docs/LEIS.md:121`.

| Caso | Dia da jornada | Marcas da madrugada seguinte | Pausa observável | Trecho após retorno |
|---|---|---|---|---|
| 43 | 24/10 | 02:32:15, 03:31:49, 04:57:35 | 59min34s | 85min46s |
| 45 | 26/10 | 02:39:56, 03:40:39, 05:01:23 | 60min43s | 80min44s |
| 46 | 01/11 | 02:47:25, 03:47:24, 05:09:11 | 59min59s | 81min47s |

Fonte: anexo x_6, interpretação pela `app/docs/LEIS.md:119,121,652`.

- **43:** as quatro marcas anteriores pertencem à jornada de 23/10. A entrada de 24/10 continua faltando. `app/docs/LEIS.md:119,652`.
- **45:** a marca de 26/10 às 02:27:46 pertence à jornada anterior, conforme o anexo x_3. Sua utilização como entrada da jornada de 26/10 contraria a atribuição informada. `app/docs/LEIS.md:119`.
- **46:** as cinco marcas anteriores pertencem à jornada de 31/10. O papel das duas entradas iniciais continua [nao verificado]. `app/docs/LEIS.md:121`.

Se confirmada a figura da entrada esquecida, a pausa indenizada é zero nos três casos, pois a supressão fica dentro dos 10 minutos de tolerância. `app/docs/LEIS.md:80`.

**Resultado:** 248min17s observáveis após os retornos, condicionados à confirmação dos papéis. A duração integral das três jornadas continua [nao verificado].

Faltam as entradas reais e a confirmação da limpeza da lista pelo DP. Os três casos permanecem sem resposta integral das horas, embora a conduta esteja decidida pela regra. `app/docs/LEIS.md:88,124,652`, `app/docs/CORTES.md:1618`.

## 3. As quatro perguntas do parecer de 24/12

### Pergunta 1 — Dois plantões completos com menos de 11 h entre eles

**Regra responde.**

| Candidata | Resposta |
|---|---|
| L-085 | Determina o dia depois de estabelecida a separação. `app/docs/LEIS.md:119` |
| L-031 e L-032 | Determinam o tratamento da pausa reconhecida. Dependem de sua identificação. `app/docs/LEIS.md:79,80,82` |
| L-115 | Determina a saída depois de pausa fechada. Não determina a união dos dois plantões. `app/docs/LEIS.md:158` |
| L-132 | Depende de troca de vínculo, ausente na descrição desses casos. `app/docs/LEIS.md:155` |
| ENTRADA-IGUAL-SAIDA-V2 | Determina o tratamento dos minutos antecipados. `app/docs/CORTES.md:916` |
| TETO-VIRA-AVISO | Responde que previsto mais 4 h não separa e que 26 h continuam cortando. `app/docs/CORTES.md:911` |
| Separador V6 | Responde diretamente pela classe e pela pausa da ata. `app/docs/PROMPTS.md:2852` |

**Caso a caso, pelo anexo x_5:**

- **63 — col129:** jornada de 31/10, 21:34–06:34; jornada de 01/11, 17:30–06:30. Vão de 10h56, superior aos três separadores. A reunião integral teria 32h56. Separam também pelas 26 h. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.
- **66 — col129:** jornada descrita de 13/12, 17:30–06:32; outra de 14/12, 21:33–06:33. Separam pelo vão de 15h01. As marcas do plantão de 12/12 faltam, portanto a separação entre 12 e 13/12 permanece [nao verificado]. `app/docs/PROMPTS.md:2852`.
- **68 — col131:** jornada de 12/12, 21:26–08:02; jornada de 13/12, 18:26–06:26. Vão de 10h24. A reunião integral teria 33 h. Separam pelas duas condições. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.
- **239 — col627:** 17/12, 18:56, 02:00, 03:00, 06:56; 18/12, 07:06, 13:03, 14:03, 19:00. Vão de 10 minutos. A extensão total de 24h04 cabe nas 26 h. Em Base ou Plantão o separador por duração admite reunião, enquanto Partido separa os blocos. A ata pode determinar o papel dessas marcas. Classe e ata [nao verificado]. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`, `app/docs/LEIS.md:121`.

No caso 239, a regra está determinada. Falta o cadastro para aplicá-la conclusivamente. `app/docs/LEIS.md:124,126`.

### Pergunta 2 — Papéis trocados em folga sem marcos e troca de vínculo

**Regra responde ao encaminhamento. A atribuição final depende dos papéis reais.**

| Candidata | Resposta |
|---|---|
| L-085 | Responde pelo dia de início da jornada identificada. `app/docs/LEIS.md:119` |
| L-087 | Exige a ata contra o DNA para determinar papéis. Sem esses elementos, não permite deduzi-los pelo tipo gravado. `app/docs/LEIS.md:121` |
| L-031 e L-032 | Dependem da pausa identificada e do cadastro correspondente. `app/docs/LEIS.md:79,80,82` |
| L-115 | Responde se houver pausa fechada comprovada. `app/docs/LEIS.md:158` |
| L-132 | Responde que um par iniciado depois da troca pertence à jornada nova. `app/docs/LEIS.md:155` |
| V6 e TETO-VIRA-AVISO | Respondem à separação temporal, mas dependem dos papéis e da classe para aplicá-la. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911` |
| ENTRADA-IGUAL-SAIDA-V2 | Depende de marco de entrada e turno identificado. `app/docs/CORTES.md:916` |

**Caso a caso, pelo anexo x_5:**

- **122 — col297:** se 20/09 às 22:56 for a entrada e 02:26–03:26 a pausa, com saída às 06:56, existe uma jornada de 20/09 com 420 minutos. O grupo iniciado em 21/09 às 23:15 fica incompleto. Papéis e instante da troca [nao verificado]. `app/docs/LEIS.md:119,121,122,155`.
- **123 — col297:** a mesma condição atribui o primeiro grupo a 20/09. O grupo de 22/09, 23:28–09:28, com pausa 02:06–03:06, pertence a 22/09 e representa 540 minutos, se confirmados os papéis. `app/docs/LEIS.md:119,121,155`.

O que falta confirmar pertence ao dado BATIDA/CADASTRO e segue ao DP pela L-099. A regra de atribuição já existe. `app/docs/LEIS.md:124`.

### Pergunta 3 — Único par contínuo atravessando a troca de vínculo

**Lacuna de lei no caso 185, col451.**

| Candidata | Resposta |
|---|---|
| L-085 | Manda atribuir a jornada ao dia de início. `app/docs/LEIS.md:119` |
| L-132 | Proíbe atravessar a troca de vínculo. Seu exemplo trata de dois pares distintos, com o segundo iniciado depois da troca. Não especifica como atribuir um único par contínuo que atravessa a troca. `app/docs/LEIS.md:155` |
| L-031, L-032 e L-115 | Tratam de pausa e saída posicional. O caso contém um par contínuo. `app/docs/LEIS.md:79,82,158` |
| V6 e TETO-VIRA-AVISO | Tratam de duração e separação de jornadas. Não resolvem a atribuição do par contínuo entre vínculos. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911` |
| ENTRADA-IGUAL-SAIDA-V2 | Determina quais minutos antecipados entram nas horas. `app/docs/CORTES.md:916` |

O teste existente de troca de vínculo também usa dois pares separados. `app/ponto/tests/test_ramo2_heranca_vao.py:437`.

**Pergunta ao Ronald, pelo rito de `CLAUDE.md:235`:**

Uma pessoa, uma jornada contínua, dois dias civis envolvidos e 723 minutos entre 18:55 e 06:58, conforme anexo x_5, caso 185.

- **Opção A:** atribuir os 723 minutos integralmente ao dia e vínculo de início, pela L-085. Custo: esclarecer a exceção à L-132 para o par contínuo.
- **Opção B:** distribuir o trabalho entre os vínculos no instante da troca. Se a troca ocorreu à meia-noite, seriam 305 minutos no primeiro e 418 no segundo. Custo: deslocar 418 minutos para o outro dia e definir o tratamento do par sem fabricar batidas.

Instante efetivo da troca, datas exatas do primeiro par e impacto nas rubricas [nao verificado]. A vedação à fabricação de batidas consta em `app/docs/LEIS.md:78`.

### Pergunta 4 — Par curto isolado no mesmo dia civil

**Regra responde se o par for válido e seu dia de início estiver identificado.**

- A V6 separa jornadas pelo vão. Um vão de 11 h ou mais supera os três separadores. `app/docs/PROMPTS.md:2852`.
- A L-085 atribui cada jornada ao seu próprio dia de início. `app/docs/LEIS.md:119`.
- O realizado do dia seleciona todos os turnos pelo `data_turno` e soma os minutos líquidos dos fechados. `app/ponto/turnos.py:690,705,753`.
- Existe regra específica para par de zero ou um minuto, que o considera marco sobrando. `app/docs/PROMPTS.md:1259`, `app/ponto/turnos.py:124,1493`.
- L-031/L-032 decidem o desconto das pausas; L-115 decide a última saída após pausa fechada; L-132 depende da troca de vínculo; ENTRADA-IGUAL-SAIDA-V2 e L-097 tratam dos minutos nas pontas. Nenhuma dessas disposições cria exclusão geral de um segundo par válido do mesmo dia de jornada. `app/docs/LEIS.md:79,80,82,117,155,158`, `app/docs/CORTES.md:916`.

| Caso | Pessoa | Resposta |
|---|---|---|
| 413 | col451 | Soma se for par válido com início no mesmo dia da outra jornada. |
| 414 | col455 | Mesma regra. |
| 415 | col467 | Mesma regra. |
| 450 | col824 | Mesma regra. |

Para as quatro linhas: `app/docs/LEIS.md:119`, `app/ponto/turnos.py:705,753`, `app/docs/PROMPTS.md:1259`.

O anexo x_4 identifica os quatro casos, mas não fornece datas, marcas nem duração dos pares. O anexo x_5 reproduz somente os sete casos sem lei dos 346. A aplicação individual e os minutos dos quatro restantes estão [nao verificado].

## 4. Os seis casos da ficha, em folga sem marcos

O separador V6 permite resolver a geometria mesmo sem uma pausa declarada, se a classe e os papéis forem conhecidos. A L-085 determina o dia. A L-087 exige cuidado com papéis indeterminados. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:119,121`.

| Pessoa e dia | Resposta pelo dado disponível |
|---|---|
| col382 17/12 | 19:24:21 E → 00:07:54 S → 00:58:59 E → 04:58:53 S. Vão interno de 51min05s. Em Base ou Plantão, uma jornada de 17/12. |
| col382 18/12 | 19:25:15 E → 00:47:37 S → 01:27:32 E → 05:03:05 S. Vão interno de 39min55s. Em Base ou Plantão, uma jornada de 18/12. |
| col438 09/09 | Marcas e cadastro [nao verificado]. |
| col444 06/12 | Marcas e cadastro [nao verificado]. |
| col474 19/12 | O anexo x_5 informa a cauda de 20/12 às 01:00 e 05:00 atribuída a 19/12. Sequência integral [nao verificado]. |
| col474 20/12 | O anexo x_5 informa a cauda de 21/12 às 01:00 e 05:00 atribuída a 20/12. Sequência integral [nao verificado]. |

Para as duas primeiras linhas, dados do anexo x_6 e aplicação de `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:119`. Para as quatro restantes, faltam os fatos necessários à aplicação das mesmas regras.

**Divergência no dado:** col382 em 18/12 possui marcos cadastrados 23:50–07:50, com pausa 03:50–04:50, no anexo x_6. Portanto, sua descrição como folga sem marcos precisa ser conferida. O fundamento para identificar esses papéis está em `app/docs/LEIS.md:121`.

**Saldo dos seis:** duas respostas condicionadas à classe, duas com atribuição anterior informada pelo anexo e duas sem marcas disponíveis. Nenhuma decisão integral adicional certificável pelo material recebido. `app/docs/LEIS.md:138`.

## 5. Fecho da parte zero

- Os nove vãos têm resposta pelo separador vigente, ressalvada a identificação de pausa pela ata. `app/docs/PROMPTS.md:2852`.
- Os três dias de entrada esquecida têm conduta definida e horas totais dependentes do DP. `app/docs/LEIS.md:652`.
- Das quatro perguntas, três têm regra de encaminhamento ou decisão aplicável. Somente a atribuição do par contínuo entre vínculos exige esclarecimento de lei. `app/docs/LEIS.md:119,124,155`, `app/docs/PROMPTS.md:2852`.

**A prova integral do contrato permanece pendente dos dados faltantes e da resposta sobre o caso 185.** `app/docs/LEIS.md:138`, `CLAUDE.md:235`.

## 28/12 00:12 · sessao 56251cae78d9 · - · - · origem=Ronald (tmux)

**B3 — PROCEDE e bloqueia.** A F4 introduziu a captura global de avisos na fotografia E4B. A publicação concorrente altera controle, confirma avisos e purga os antigos. A cerca atribui essas alterações ao ato fotografado, encontra alcance indeterminado e desfaz o savepoint. `app/chamados/services/foto_e4b.py:154–190,327–338`, `app/chamados/services/lista_resolver_lavrada.py:268–280,384–394,450–453`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:505,549–565`.

**Cura mínima — duas linhas de produto que entram.**

- Restaurar `('core', 'LogAuditoria'))}` em `foto_e4b.py:27`.
- Restaurar `DecisaoPergunta, FollowupChamado)` em `foto_e4b.py:248`.
- Remover os blocos `152–176` e `327–338`.

O E4B é um comando sob ordem, sem requisição HTTP. As emissões legítimas exigem POST da Resolver. A retirada simultânea da fotografia e da lista de tabelas permitidas mantém qualquer DML do próprio ato em `AvisoResolver` proibido pelo coletor da conexão, inclusive em terceiro. `app/config/crons.py:910–912`, `app/core/observ.py:19`, `app/core/middleware.py:76–82`, `app/chamados/services/lista_resolver_lavrada.py:305–318`, `app/chamados/services/foto_e4b.py:97–123`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:493–495,558–565`.

**RED e mutantes**

- `test_e4b_c4_orm.py:309–325`. Reutilizar a fixture E4B em `TransactionTestCase` e a porta `emitir_evento_celula`. Intercalar publicação integral em outra conexão entre fotografias. Exigir evento persistido, controle renovado, aviso pendente confirmado e antigo purgado.
- Mutante: reintroduzir `from chamados.models import AvisoResolver` e `guardar('avisos_resolver', AvisoResolver.objects.all(), lambda x: [])` antes do bloco das pautas.
- `test_e4b_c4_orm.py:296–307`. Injetar emissão para terceiro pelo próprio ato e exigir rollback por `escrita_fora_da_foto:chamados_avisoresolver`.
- Mutante: substituir `('core', 'LogAuditoria'))}` por `('core', 'LogAuditoria'), ('chamados', 'AvisoResolver'))}`.
- Atualizar os testes sintéticos de `test_e4b_c4v7_memoria.py:441,503–527` preservando os cinco asserts e o total 77 de `test_e4c_f5_duble_conforme.py:35`. Corte x1(4), aviso dos atos na Resolver. O comando E4B continua sem emissor legítimo. [nao verificado]

O marcador de auditoria proposto para B1, com modelo `AvisoResolver`, fica fora da fotografia seletiva dos sujeitos E4B e não aciona novamente o receiver de avisos. `foto_e4b.py:358–371`, `signals.py:478–489`.

Estimativa de 60–80 linhas de teste. Contagem final e execução [nao verificado]. O diff x3 comprova a introdução da captura global pela F4. Identidade independente da main 952cabf7b [nao verificado].

_7762 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
