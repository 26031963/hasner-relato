# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 21:56** · publicado em **30/12/2026 21:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 21:56 · sessao 5b961b50c2f4 · RETRATO-POR-EVENTO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e opus verificar | onde: app/folha/management/commands/lavrar_retrato_folha.py:33

**Entrega na cópia, sem commit.** Teto conferido pelo `git diff --numstat`, incluindo o arquivo novo. [nao verificado]

| | Entraram | Teto |
|---|---:|---:|
| Produto | 156 | 160 |
| Testes | 260 | 260 | [nao verificado]

Leitura estática dos oito arquivos Python concluída. Suite, RED e mutantes aguardam certificação pelo Code. [nao verificado] [nao verificado]

## R-1 a R-14

| Regra | Entrega |
|---|---|
| R-1 | Recorte por `colaborador_ids` antes de `classificar_export`. RED com três situações. `app/folha/fora_da_folha.py:158`, `app/folha/tests/test_retrato_por_fato.py:106` |
| R-2 | Rodada por fato no escritor original. Lavra matinal preservada. `app/folha/management/commands/lavrar_retrato_folha.py:33` e `:183` |
| R-3 | `refeita_em` e `visto` gravados na linha. `app/folha/management/commands/lavrar_retrato_folha.py:89` e `:117` |
| R-4 | Comparação por contagem e carimbo do fechamento, lidos antes da montagem. `app/folha/management/commands/lavrar_retrato_folha.py:63` e `:91` |
| R-5 | Fila viva ou conta vencida adiam a pessoa. `app/folha/management/commands/lavrar_retrato_folha.py:94` |
| R-6 | Descoberta em lote, uma consulta por fonte. A montagem conserva as leituras do juiz existente. `app/folha/management/commands/lavrar_retrato_folha.py:63` e `:71` |
| R-7 | Rodada dentro da trava, nos múltiplos de cinco minutos, com teto de 150 e prioridade por antiguidade. Erros propagam ao consumidor. `app/chamados/management/commands/consumir_eventos_celula.py:21` e `:41`, `app/folha/management/commands/lavrar_retrato_folha.py:111` |
| R-8 | Empresas visíveis, competências da manhã e fotos existentes. `app/folha/management/commands/lavrar_retrato_folha.py:54` |
| R-9 | Montagem fora da transação. Releitura travada, proteção contra a manhã concorrente e substituição seletiva. `app/folha/management/commands/lavrar_retrato_folha.py:117` a `:131` |
| R-10 | Frescor por pessoa, com projeção dos carimbos diretamente do JSON. Mantidas as três consultas previstas. `app/folha/retrato_folha.py:1665` e `:1680` |
| R-11 | Carimbo adicional nas duas barras. Os números continuam derivados das linhas gravadas. `app/templates/folha/_gestao_barra.html:7`, `app/templates/folha/_retrato_barra.html:24`, `app/folha/views_gestao.py:285`, `app/folha/views_retrato.py:354` |
| R-12 | Uma linha de saída com pessoas, fotos, espera e duração. `app/folha/management/commands/lavrar_retrato_folha.py:135` |
| R-13 | Os três fatos sem registro seguem aguardando a manhã. Fontes autorizadas em `app/folha/management/commands/lavrar_retrato_folha.py:63` e `:71`. |
| R-14 | Quarto fato identificado no código — publicação da foto de pendências de HE, detalhada abaixo. `app/ponto/services/he_pendente_lavrado.py:253` |

## R-14 — mudança sem fato

A retenção encontrada no anexo x_5 decorre do portão de HE. Ele combina os minutos da foto de pendências com as decisões vigentes e publica `he_sem_decisao`. `app/folha/export.py:1204`, `:1212` e `:1222`.

**Quarto fato sem gatilho:** a publicação integral da foto de pendências de HE grava `MetricaSnapshot` independentemente do fechamento mensal. `app/ponto/services/he_pendente_lavrado.py:235` e `:253`.

A execução específica que alterou a pendência de 364 minutos não consta do anexo. [nao verificado]

## Oito defeitos a plantar

Todos os resultados abaixo são REDs esperados, pendentes de execução.

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 1 | `app/folha/fora_da_folha.py:158` — `if f.colaborador_id in ids` | Retirar o filtro | `test_recorte_igual_a_foto_com_tres_situacoes`:106 |
| 2 | `app/folha/management/commands/lavrar_retrato_folha.py:92` — `if not mudou and not (cid in linhas and cid not in fechos):` | `if False:` | `test_sem_fato_nao_monta_nem_grava`:116 |
| 3 | Mesmo escritor, `:91` — `visto != anterior` | `visto['fechamento'] != anterior['fechamento']` | `test_fato_confirmado_depois_da_leitura_com_hora_anterior`:159 |
| 4 | Mesmo escritor, `:94` — guarda de fila e conta vencida | `if False:` | `test_conta_vencida_e_frescor_por_pessoa`:132, `test_evento_na_fila_espera_e_morto_nao_espera`:148 |
| 5 | Mesmo escritor, `:123` — `if atual.lavrado_em != foto.lavrado_em:` | `if False:` | `test_manha_no_meio_descarta_e_pendente_volta`:171 |
| 6 | Mesmo escritor, `:128` — cálculo de `pos` | `pos = len(linhas)` | `test_universo_pessoa_nova_e_pessoa_que_saiu`:185 |
| 7 | `app/folha/retrato_folha.py:1681` — comparação com o fechamento visto | Comparar apenas com `_lav` | `test_refeita_em_nao_substitui_o_fechamento_visto`, `app/folha/tests/test_frescor_do_retrato.py:165` |
| 8 | `app/chamados/management/commands/consumir_eventos_celula.py:41` — `if timezone.localtime(agora).minute % 5 == 0:` | `if True:` | `test_consumidor_aciona_na_borda_de_cinco_minutos`:228 |

Os demais REDs estão em `app/folha/tests/test_retrato_por_fato.py`. Suas mutações pontuais são retirar `[:150]` do escritor (`:111`), trocar `max` por `min` na hora das mudanças (`app/folha/views_retrato.py:215`), alargar a janela dos eventos ou introduzir leitura de fechamento por pessoa (`escritor:67` e `:86`).

**Perguntas de lei — 0.**

## 30/12 21:55 · sessao 5e07cbea2b9d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 9 | fila 3 | proximo: corrigir a cobranca e integrar os lancadores | onde: bin/selos_pouso.py:104

**1. Itens do aval**

- **b)** Parcial. Há 61 registros, todos com `anota: true`. Selos ausentes do mapa rodam sempre. Dependências incompletas, conforme item 10. `bin/selos_pouso.json:1-760`, `bin/selos_pouso.py:59-75`.
- **c)** Parcial. Compara o topo com o ar, incluindo exclusões e renomeações. Falta considerar alterações intermediárias dos elos e todas as peças da porta. `bin/selos_pouso.py:6,40-48`.
- **d)** Cumprido no seletor. Inteira obrigatória quando ausente ou vencida há mais de sete dias. `bin/selos_pouso.py:53-56`.
- **e)** Parcial. Grava resultados e motivos, mas a cobrança aceita recibos incompletos em relação ao elo efetivo. `bin/selos_pouso.py:78-114`.
- **f)** Cumprido para vermelhos dos selos no pouso. O laço continua após cada falha. `bin/suite_impacto_host.sh:481-503`.
- **g)** Os 61 necessariamente rodam na primeira subida, pois `anota: true` obriga `roda=True`, mesmo quando `dispensaria=True`. Os dois e cinco comboios efetivamente verdes estão [nao verificado]. `bin/selos_pouso.py:74`, `bin/selos_pouso.json:1-760`.

**2. Comboio de três elos**

- Base original no ar, árvores dos elos na cadeia registrada, recibo verde do topo: elo 1 = 0, elo 2 = 0, elo 3 = 0. `bin/selos_pouso.py:44,111-113`.
- Documentos intercalados, mantendo igualdade fora de `app/docs/`: os três devolvem 0. `bin/selos_pouso.py:108-113`.
- Elo 1 já no ar, inclusive com SHA de merge diferente: elo 2 e elo 3 devolvem 0 pela equivalência da árvore da base. A cobrança também aceitaria o elo 1 novamente. `bin/selos_pouso.py:111-113`.

**3. Bloqueios**

- **B1 — Primeira subida sem cobrança.** O wrapper executa o juiz do HEAD anterior. Sem o seletor naquele HEAD, a cobrança simplesmente não acontece. Exigir o recibo da primeira subida no lançador antes de abrir o merge. `bin/hooks.sh:87-88`, `bin/commit_msg.sh:51-60`.
- **B2 — Lançadores incompatíveis.** x_6 roda a ocasião antiga e x_7 exige pelo menos 140 verdes. Depois da instalação do juiz, o primeiro caso fica sem recibo. Quando houver dispensas suficientes, o segundo recusa uma bateria legítima. Corrigir ambos e a chamada de `suite.sh`. `x_6_lancador_da_bateria.sh:25-27`, `x_7_lancador_do_pouso.sh:27-28`, `bin/suite.sh:269`.
- **B3 — Documentos.** Alterar um documento efetivamente vigiado depois da bateria conserva o recibo verde. Um merge exclusivamente documental sem recibo equivalente também é recusado. Exigir igualdade nos documentos vigiados e escrever a saída mediante nova prova da árvore documental. `bin/selos_pouso.py:108-114`.
- **B4 — Prova dos elos.** Se um elo altera uma dependência e o seguinte desfaz a alteração, o diff final pode dispensar seu selo. Um selo apagado no topo também desaparece da prova dos elos inferiores. Considerar as alterações e os selos de cada elo certificado. `bin/selos_pouso.py:32-34,43-44,70,111`.
- **B5 — Recibo velho.** Um recibo verde antigo continua aceito enquanto a base e a árvore coincidirem, inclusive após tentativa posterior cuja gravação falhou. Fixar validade e registrar tentativa sem certificação que invalide a anterior. `bin/selos_pouso.py:112`, `bin/suite_impacto_host.sh:494-498`.
- **B6 — Conferência insuficiente.** `verde()` aceita nomes excedentes, motivo composto apenas de espaços e ignora o tipo Git do selo. Exigir conjunto exato, motivo após `strip()` e entradas regulares. `bin/selos_pouso.py:31-34`.
- **B7 — Mapa envelhecido.** A impressão cobre somente o selo. Alterar um módulo que ele executa para importar outra dependência faz o selo rodar nessa ocasião, mas a dependência nova pode ser dispensada no comboio seguinte. Vincular também as fontes transitivas e incluir as portas omitidas. `bin/selos_pouso.py:6,63-74`.
- **B8 — Vermelho em anotação esquecido.** Uma mudança na impressão permite liberar novamente um selo anteriormente vermelho. O próprio teste exige isso. Manter a obrigação até nova prova expressamente aprovada. `bin/selos_pouso.py:68`, `bin/tests/test_selos_pouso.sh:89-93`.
- **B9 — Import tardio com base errada.** Uma obra inferior acrescenta símbolo ainda ausente no ar e a superior o importa tardiamente. A volta pode ficar verde. Usar o commit efetivamente implantado. `bin/volta_intermediaria.sh:71`, `bin/import_tardio_contra_o_ar.py:45-56,169-198`.

**4. Emergência e documentos**

- `git revert -m 1` comum passa pela nova guarda sem cobrança, pois ela exige `MERGE_HEAD`. Os demais juízes continuam aplicáveis. `bin/commit_msg.sh:25-36,52-60`.
- Merge de documentos depende de recibo equivalente. Quando falta, `cobra` devolve 1. A saída própria para esse caso está [nao verificado]. `bin/selos_pouso.py:108-114`.

**5. Chamadas e leitores**

- `--somente-host <cópia>` conserva a execução antiga e sai antes de gravar recibo. x_6 precisa encaminhar `--pouso`. `bin/suite_impacto_host.sh:479`, `x_6_lancador_da_bateria.sh:25`.
- `suite.sh --volta ... --motivo "pouso OBRA"` precisa encaminhar a mesma ocasião. A volta completa com motivo pouso já o faz. `bin/suite.sh:266-269`, `bin/volta_intermediaria.sh:83`.
- x_6 procura qualquer contagem positiva e grava o retorno real. A linha verde pode aparecer em `r.rc` vermelho, mas o rc permanece vermelho. `x_6_lancador_da_bateria.sh:25-27`. [nao verificado]
- x_7 exige rc 0, censo integral e 140 verdes. Recusa dispensas legítimas abaixo desse mínimo. `x_7_lancador_do_pouso.sh:27-28`.
- `host_integral` exige rc verde da etapa, censo e total integral. Dispensas impedem renovar aquela prova, corretamente. `bin/tests/test_censo_antes_da_vaga.sh:242-267,325`.
- Os testes da porta antiga verificam a contagem e o diagnóstico. O pouso possui teste separado com o novo resumo. `bin/tests/test_suite_impacto.py:791-802,1118`, `bin/tests/test_suite_impacto_host_mundo.sh:454-456`.
- A última linha do pouso agora é `SELOS POUSO`. Outros leitores externos estão [nao verificado]. `bin/suite_impacto_host.sh:501-503`.

**6. Isolamento e tempo**

- **F1:** O MUNDO continua coletado uma vez e montado somente para leitura. Os tetos de 300/420 segundos e descontos permanecem. Cada selo ganha `/tmp`, `/run`, processos e montagem próprios. Resíduos desses espaços deixam de atravessar selos. O acréscimo de tempo por selo e dependências reais entre selos estão [nao verificado]. `bin/suite_impacto_host.sh:23-42,214-246,420-483`.

**7. Selos entre elos**

- Selo novo no topo tem execução obrigatória. Selo apagado no topo pode faltar na prova do elo inferior. Atalho no topo dá vermelho, mas atalho existente apenas num elo inferior pode escapar da conferência feita sobre o topo. `bin/selos_pouso.py:31-34,63-75,111`, `bin/suite_impacto_host.sh:24-27`.

**8. Import tardio**

- A base empilhada também pode produzir falso vermelho se removeu um símbolo que ainda existe no ar. O conferente examina todos os imports tardios da candidata. `bin/import_tardio_contra_o_ar.py:141-198`.
- Rc 1 dá `VOLTA_VERMELHA`. Rc 2 ou outro não zero dá `VOLTA_INFRA`, rc 71, salvo vermelho de outra etapa. Conferente ausente gera aviso. `bin/volta_intermediaria.sh:68-74,95-103`.
- **F2:** Exclusão isolada de `.py` pode pular o conferente porque `PY` inclui somente arquivos ainda existentes. `bin/volta_intermediaria.sh:50-55,68`.

**9. Recibos e falhas**

- JSON ilegível ou pasta com acesso recusado produzem rc 1 na cobrança. Pasta ausente também termina em recusa. `bin/selos_pouso.py:22-27,114,124-125`.
- Relógio atrasado pode fazer o recibo mais recente parecer futuro e recusar. Após acertar o relógio, uma tentativa vermelha com horário inferior ao verde anterior pode perder a precedência. `bin/selos_pouso.py:27,112`.
- Dois recibos no mesmo segundo têm nomes distintos por microssegundos e arquivo temporário. Empate de horário exato carece de desempate definido. `bin/selos_pouso.py:27,98-101`.

**10. Cinco selos examinados**

- `medicao_de_cron_nao_expira` importa o pacote `config`, cujo `__init__.py` falta no mapa. `bin/tests/test_medicao_de_cron_nao_expira.sh:117-118`, `bin/selos_pouso.json:414-423`.
- `pista_admissao` lê também `/proc`, incluindo identidade do boot e dos processos. São dependências do ambiente. `bin/tests/test_pista_admissao.sh:247-275`, `bin/selos_pouso.json:458-469`.
- `suite_pista_c16` lê histórico Git nos modos RED opcionais. Essa dependência não está representada. `bin/tests/test_suite_pista_c16.sh:286-311`, `bin/selos_pouso.json:661-669`.
- `suite_pouso_na_pista` também lê objetos históricos nos RED opcionais. `bin/tests/test_suite_pouso_na_pista.sh:1003-1110`, `bin/selos_pouso.json:671-679`.
- `placar_grade` admite fonte externa pelo ambiente `GRADE_MESTRA`. Dependência versionada adicional na execução padrão [nao verificado]. `bin/tests/test_placar_grade.sh:6-11`, `bin/selos_pouso.json:482-494`.

**11. Seis defeitos silenciosos fora das provas entregues**

- Primeira subida sem juiz, B1. Docs vigiados alterados após a bateria, B3. Dependência desfeita entre elos, B4. Recibo antigo após tentativa sem gravação, B5. Motivo só com espaços, B6. Import disponível somente no elo inferior, B9. Os testes usam casos mais estreitos e dublês da cobrança e do conferente. `bin/tests/test_selos_pouso.sh:72-93`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:149-154`, `bin/tests/test_volta_intermediaria_rc.sh:145-164`.

**12. Tetos e entregas**

- Pelo patch raspado, ferramenta **199/200** e teste **199/200**, contando somente acréscimos e excluindo o mapa. A conferência contra o diff Git real está [nao verificado], pois a cópia não dispõe dos metadados Git. [nao verificado]
- **F3:** Falha na preparação do MUNDO pode encerrar a bateria antes do laço. Falha de gravação também pode trocar vermelho por infra. Preservar o diagnóstico agregado. `bin/suite_impacto_host.sh:422-425,496`.
- O patch fornecido não mostra alteração de produto, deploy, pista, Docker ou rotina nova. Bateria integral, certificação oficial e aprovação final estão [nao verificado]. `x_5_mudanca.patch`, `x_4_entregas.md`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 21:49 · sessao 1014941a6bad · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 8 | proximo: corrigir os quatro casos e acrescentar REDs | onde: app/ponto/calculador/pausa_janela.py:21

### 1. Conferência dos números

- **01:** 364 + 290 = 654 trabalhados; 654 − 3 = 651 na base. Correto. L-097, Art. 71 §2. `app/ponto/tests/test_o280_bateria_da_lei.py:6627`
- **08:** 570 − 30 = 540 trabalhados; 540 − 20 = 520 na base. Correto para o contrato P-6, que distingue trabalho factual da base. `app/ponto/tests/test_o280_bateria_da_lei.py:6634`
- **13:** 241 − 60 = 181. Correto. Acima de quatro horas desconta-se a duração declarada. `app/docs/CORTES.md:983`
- **16:** 621 trabalhados, 20 de extra declarada, 61 fora da janela, base 560. Teto de 60 excedido. Correto. `app/ponto/tests/test_o280_bateria_da_lei.py:6648`
- **19:** 733 + 11 = 744; base 720; fora 9 + 4 + 11 = 24. Correto. `app/ponto/tests/test_o280_bateria_da_lei.py:6652`
- **20:** 60 trabalhados integralmente antes do marco, base zero. Correto. `app/ponto/tests/test_o280_bateria_da_lei.py:6653`
- **21:** duas pontas distantes mais de 180 minutos, 500 min 50,412 s integralmente na base. Uma ponta distante, 780 factuais, 540 na base. Ambos corretos. `app/docs/LEIS.md:118` e `app/ponto/tests/test_o280_bateria_da_lei.py:6654`

### 2. Decisões P-1 a P-11

- P-1. Atendida. Porta em memória e decisão carregada em lote. `app/ponto/calculador/dia_e_pares.py:85`
- P-2. Atendida. Soma delegada às duas autoridades. `app/ponto/calculador/pausa_janela.py:24`
- P-3. Parcial. Perde trabalho fechado dentro de bloco aberto. `app/ponto/calculador/pausa_janela.py:21`
- P-4. Parcial. Guarda da duração indenizável contraria corte posterior. `app/ponto/calculador/pausa_janela.py:77`
- P-5. Atendida na aritmética. Falha transacional na fila. `app/ponto/calculador/dia_e_pares.py:90`
- P-6. Atendida para blocos fechados. `app/ponto/calculador/pausa_janela.py:103`
- P-7. Atendida quando ambas as pontas existem. `app/ponto/calculador/pausa_janela.py:62`
- P-8. Parcial. Escala incerta pode liberar integralmente uma folga. `app/ponto/calculador/pausa_janela.py:68`
- P-9. Atendida. `app/ponto/management/commands/diff_calculador.py:75`
- P-10. Atendida no patch fornecido. `x_1_fatia.patch:1` [nao verificado] contra a base Git.
- P-11. Nenhum juiz novo registrado. Execução do censo [nao verificado]. `app/core/medida_turno_do_par.py:197`

### Bloqueios

**B1. Parte fechada perdida.** Bloco aberto E08:00, S12:00, E13:00, com pausa marcada. A fatia 2 entrega 240 minutos fechados, mas `_medir` devolve zero pela ausência de saída. Usar os pares fechados já julgados, conservando a pendência. `app/ponto/calculador/dia_e_pares.py:51`, `app/ponto/calculador/pausa_janela.py:21`, `app/docs/CORTES.md:1044`.

**B2. Duração com marca indenizável.** Repetir caso 13 com `intervalo_indenizavel=True`: devolve 241, deveria devolver 181 e registrar pergunta. Corrigir a guarda da duração. `app/ponto/calculador/pausa_janela.py:77`, `app/docs/CORTES.md:1047`.

**B3. Desconto no bloco noturno.** Escala 03–10, blocos 03–05 e 06–10, duração declarada 60. O código devolve líquidos 60 e 240. Pelo corte, devem ser 120 e 180, descontando primeiro do trecho diurno da base. Corrigir a distribuição. `app/ponto/calculador/pausa_janela.py:116`, `app/docs/CORTES.md:1044`.

**B4. Folga liberada silenciosamente.** Caso 22 com classificação `(False, False, False)` e decisão vazia entrega base 240 sem pendência. Registrar a incerteza e preservar o bloqueio da folga comum. `app/ponto/calculador/pausa_janela.py:56`, `app/ponto/calculador/pausa_janela.py:68`, `app/docs/LEIS.md:117`.

### 3 a 10. Contratos e fronteiras

- **3.** As somas fecham algebricamente. Exemplo, escala 12–15, blocos 07–10 e 10:30–12:30, duração 60. Inicialmente 300 = 30 base + 270 fora. Após desconto, 240 = 0 base + 240 fora. Cada desconto reduz igualmente o total e sua parcela. `app/ponto/calculador/pausa_janela.py:118`
- **4.** L-032 e o corte de jornada acima de quatro horas sustentam a duração declarada. A dispensa específica da célula fechada carece de confirmação [nao verificado]. Havendo desconto, sai a pendência de duração sem instante. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:983`, `app/ponto/calculador/pausa_janela.py:120`
- **5.** ATA e DNA são lidos. Os papéis são dicionários novos. O cache da relação geradora é preenchido na cópia. Nenhuma alteração dos campos JSON identificada. Sem consulta por dia nesse caminho. `app/ponto/juiz_batida.py:109`, `app/ponto/juiz_batida.py:211`, `app/ponto/juiz_batida.py:261`
- **6. Fila 1.** Uma falha SQL pode invalidar a transação externa. Isolar a consulta em `atomic()` com savepoint e capturar fora dele. `app/ponto/calculador/dia_e_pares.py:85`, `app/core/observ.py:130`
- **6. Fila 2.** Pendências do dia reaparecem em cada bloco e na saída principal. Consolidar a apresentação pelo identificador da ocorrência. `app/ponto/calculador/pausa_janela.py:53`, `app/ponto/management/commands/diff_calculador.py:76`
- **7.** Último bloco aberto deixa marco do dia vazio e L-084 sem confirmação. Pausa batida do primeiro bloco continua descontada; presumida fica suspensa. Correto para P-4 e L-088, ressalvado B1. `app/ponto/calculador/pausa_janela.py:60`
- **8.** Pela L-085, bloco iniciado no último dia entra inteiro; iniciado na véspera do começo fica fora. O filtro usa `data_turno`, inclusive para decisões. `app/ponto/calculador/dia_e_pares.py:37`, `app/ponto/calculador/dia_e_pares.py:87`
- **9.** Os cinco campos antigos permanecem nas mesmas posições e nomes. Desempacotamento em cinco variáveis quebraria, mas nenhum leitor assim foi encontrado. `app/ponto/calculador/dia_e_pares.py:12`
- **10.** O modo V3 imprime PKs, instantes, valores e pendências. Nenhum nome ou CPF identificado. `app/ponto/management/commands/diff_calculador.py:76`

### 11. Cinco mutantes silenciosos adicionais

Morte dos cinco [nao verificado].

- Fila 3. Zerar `pausa_devida` quando a fonte for duração declarada. `app/ponto/calculador/pausa_janela.py:111`
- Fila 4. Trocar a fonte da duração por `sem pausa julgada`, mantendo os minutos. `app/ponto/calculador/pausa_janela.py:89`
- Fila 5. Publicar `None` no campo decisão quando houver recusa. `app/ponto/calculador/pausa_janela.py:111`
- Fila 6. Retirar a pendência `HE fora da janela`. `app/ponto/calculador/pausa_janela.py:108`
- Fila 7. Retirar a pendência L-084, preservando seus efeitos numéricos. `app/ponto/calculador/pausa_janela.py:65`

### 12. Teto e prova

- Produto **150/150**. Teste **140/140**, pelas inserções do patch fornecido. Medição Git independente [nao verificado]. [nao verificado]
- Fila 8. Falta identificar nominalmente os casos guardados da DIA omitidos por cadastro incompleto. `app/docs/CORTES.md:3876` [nao verificado] quanto ao cadastro desses casos.
- Prova dos 26 mutantes relatada em x_4. Consultas reais, suíte e identidade dos valores pagos [nao verificado]. [nao verificado]
- Pergunta 1. Duração sem célula pode dispensar a prova de fechamento? Recomendo exigir fechamento julgado e ausência de marca em dúvida antes do desconto. `app/ponto/calculador/pausa_janela.py:81`

PERGUNTAS DE LEI: 1

## 30/12 21:46 · sessao 4f0fd41098e4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: dossie e RED no mesmo construtor | onde: CLAUDE.md:175 [nao verificado]

- A fonte única respeita a LEI-AKITA e a troca do emoji cumpre a L10. CLAUDE.md:11; app/docs/LEIS-UI.md:121.
- Observação 1. Conferir família igual à do corpo e tamanho das pílulas de 11 px, conforme x_2. O corpo tem 13 px. app/static/css/hasner-ponto.css:50.
- Observação 2. O botão Painel Situacional também é compartilhado por Vincular e Painel Operacional. app/templates/colaboradores/vincular.html:27; app/templates/core/painel_operacional.html:139.
- Observação 3. O selo de navegador deve cobrir as duas cascas. .claude/skills/front-ui/SKILL.md:16.
- Observação 4. Registro dos dois avais no commit e aparência efetiva em produção [nao verificado]. Conferência feita pelos anexos colados. [nao verificado]

## 30/12 21:43 · sessao bbd07e33733b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: conferencia do Code e APROVA-DIFF do opus | onde: bin/volta_intermediaria.sh:67

### Decisões cumpridas

- **V-1** — Conferente em paralelo com a suíte, condicionado à volta do meio e a `.py` tocado. `bin/volta_intermediaria.sh:68-95`
- **V-2** — Retorno 1 vence a infra, demais retornos não zero dão 71, com `tardio_rc` no log. `bin/volta_intermediaria.sh:95-103`
- **V-3** — Conferente ausente gera aviso e preserva o retorno da volta. `bin/volta_intermediaria.sh:67-69`
- **V-4** — A acompanha a decisão. B e C preservados. `bin/tests/test_volta_intermediaria_rc.sh:116,165,171`
- **V-5** — Cabeçalho atualizado. `bin/volta_intermediaria.sh:3`
- **S-1** — Comparação da impressão removida. Existência dos caminhos, 61 registros e anotação preservadas. `bin/tests/test_selos_pouso.sh:105-107`
- **S-2** — SHA256 atualizado e conferido. `bin/selos_pouso.json:756`

### Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| `bin/volta_intermediaria.sh:3` | 14 |
| `bin/selos_pouso.json:756` | 1 |
| `bin/tests/test_volta_intermediaria_rc.sh:116` | 3 |
| `bin/tests/test_selos_pouso.sh:107` | 1 |

**Ferramenta 15/15. Testes 4/4.** [nao verificado]

### Execuções locais

- RED na base, rc 1. Os três casos novos falharam pela ausência da chamada ao conferente. `bin/tests/test_volta_intermediaria_rc.sh:164`
- Após a cura, os dois selos retornaram 0. `bin/tests/test_volta_intermediaria_rc.sh:177`, `bin/tests/test_selos_pouso.sh:108`

### Quatro defeitos plantados em cópias temporárias

| Defeito | Caso que caiu |
|---|---|
| Pular o conferente | 0:0, pela ausência da chamada |
| Descartar seu retorno | 1:1 e 2:71 |
| Classificar infra como vermelho | 2:71 |
| Restaurar a comparação da impressão | Registro com SHA256 divergente |

Os quatro testes mutantados retornaram 1. `bin/tests/test_volta_intermediaria_rc.sh:164`, `bin/tests/test_selos_pouso.sh:107`

Diff entregue na cópia, com HEAD na base solicitada. Certificação pelo Code, bateria inteira e revisão final do opus pendentes [nao verificado].

## 30/12 21:41 · sessao dab3091bd52a · O280 · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar Ruff, RED-CERTO e suíte | onde: app/ponto/tests/test_o280_bateria_da_lei.py:6664

- **A-1.** Variáveis vinculadas por argumentos padrão em `instante` e `julgar` (linhas 6670 e 6699).
- **A-2.** Caso 27 incluído, com 540 minutos trabalhados, 540 na base e nenhuma pausa (linha 6664).
- **A-3.** Juntei as duas linhas do comentário explicativo da tabela (linha 6625).
- **A-4.** Os três hashes de produto conferem exatamente com x_2 (`dia_e_pares.py:97`, `pausa_janela.py:78`, `diff_calculador.py:75`).

**Teto medido**

| Categoria | Inserções | Teto |
|---|---:|---:|
| Produto | 150 (19+129+2) | 150 |
| Teste | 140 (130+3+2+5) | 140 | [nao verificado]

Contagem por `git diff --numstat`, incluindo o arquivo novo medido separadamente (`app/ponto/calculador/pausa_janela.py:1`).

**Mutante d25.** Substituir a chamada de `_ata_fecha` por `fechada = True` em `app/ponto/calculador/pausa_janela.py:78`. RED esperado por descontar indevidamente 60 minutos, contrariando a asserção de pausas em `app/ponto/tests/test_o280_bateria_da_lei.py:6709`. Execução [nao verificado].

Diff entregue na cópia. Perguntas de lei 0.

## 30/12 21:38 · sessao 2ada1e6a4734 · UNIFORMES · leitura · origem=Code

RESUMO: verde | proximo: brief do construtor | onde: app/colaboradores/services/uniformes.py:53

Aval e desenho lidos dos anexos reproduzidos no pedido. A construção cabe, em estimativa, no teto de 380 linhas de produto e 340 de teste [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 1. AS DUAS CASCAS

- App 35: recebe o endereço da página em `/api/me/`, pede um token WebView autenticado por JWT e entra por `/webview/entrar/`. A entrada consome o token, cria sessão Django e redireciona. `app/api/painel_do_app.py:1-6`, `app/api/views.py:3020-3056`, `app/core/views.py:1253-1295`.
- PWA: usa a sessão Django do login normal. `app/core/views.py:49-77`.
- A escolha entre `base.html` e `base_app.html` vem de `base_tpl`. O carimbo do app persiste na sessão e no cookie, inclusive quando desaparece `?app=1`. `app/core/context_processors.py:200-216`, `app/core/utils.py:46-92`.
- A PWA tem cabeçalho da casa e menu. A casca do app tem espaçador e conteúdo. O cabeçalho nativo do aparelho [nao verificado]. `app/templates/base.html:112-132`, `app/templates/base_app.html:83-95`.
- Holerite é o melhor molde para titular, página única, estado vazio e ausência de ficha. `app/holerite/views.py:1218-1234`, `app/templates/holerite/meus.html:1-45`.
- Escala oferece outro molde para conteúdo ausente. Avisos oferece formulário na própria página e guarda do titular. `app/escala/views.py:28-41`, `app/templates/escala/minha_escala.html:1-15`, `app/chamados/views.py:660-698`.
- Atenção ao Voltar: o partial atual consulta `GET.app`. Na página nova, usar a decisão de casca existente para a volta principal e links internos para Pedir/Meus pedidos. `app/templates/core/_voltar.html:6-11`.
- `/api/me/` é servido pelo `saas_core`. A página e o handshake WebView são servidos pelo `saas_ui`. `Caddyfile:8-18`, `bin/deploy.sh:388-396`.
- Conta pessoal com vínculo de supervisão continua titular. Conta de gestão real sofre as restrições atuais de acesso móvel. Sem ficha, `/api/me/` responde 404 e a página pessoal deve seguir a guarda do Holerite. `app/api/login_helpers.py:95-106,156-183`, `app/api/views_core.py:282-288`, `app/holerite/views.py:1218-1234`.

## 2. ROTAS

- Proposta de entrada `/colaboradores/uniformes/meus/`, com POST próprio para Pedir e Recebi e porta de foto por ID. Registrar em `app/colaboradores/urls.py:8-15`.
- O aplicativo `colaboradores` já está incluído nas rotas da UI real e de teste. O core conhece somente API e saúde. `app/config/urls.py:28-41`, `app/config/urls_ci.py:5-20`, `app/config/urls_core.py:4-7`.
- No painel Android, escrever literalmente o caminho, pois `reverse` da página falharia no core. Usar desenho `pessoas`, já aceito pelo app. `app/api/painel_do_app.py:3-6,53-61`, `app/api/tests/test_painel_do_app.py:43-44`.
- Atualizar as enumerações `QUADROS` e `VIEWS` do painel e `TELAS` do teste das cascas. `app/api/tests/test_painel_do_app.py:29-44`, `app/core/tests/test_casca_telas_colab.py:13-20`.
- As portas privadas entram automaticamente no censo de sessão e de escrita. A prova de navegador deve identificar seus nomes de rota. `app/core/tests/test_rota_pede_sessao.py:235-268`, `app/core/portas_da_tela.py:130-153`.
- A autorização pessoal deve aproveitar a identidade da sessão. A autorização da central continua pelo recorte existente de postos e ações. `app/holerite/views.py:1218-1234`, `app/colaboradores/services/uniformes.py:30-45`.

## 3. DIVERSOS NA PWA

- Mudar o quadro Financeiro para Diversos, inserir Uniforme antes de Holerites, ocupando o espaço livre. A PWA hoje tem somente Holerites nesse quadro. `app/templates/core/dashboard_colaborador_v2.html:94-104`.
- Copiar o badge de Avisos/Chamados: posição relativa no desenho, número vermelho no canto superior direito, borda branca e exibição quando positivo. `app/templates/core/dashboard_colaborador_v2.html:76,81`.
- Hoje ambos os números chegam de `projecao_do_app`, por meio da view do dashboard. `app/chamados/services/pergunta_no_app.py:154-172`, `app/core/views.py:240-259,269-282`.
- Uniforme terá uma função compartilhada de contagem dos pedidos próprios em `separado`. Usar `.count()`, com falha isolada e retorno zero. O `try` atual de montagem do painel inteiro derrubaria os quadros se a contagem falhasse dentro dele. `app/colaboradores/models.py:1186-1197`, `app/api/painel_do_app.py:84-95`.
- Chamar essa função dentro de `tela_do_app` e no dashboard, preservando a assinatura dos dois kernels. `app/api/views.py:394`, `app/api/views_core.py:373`, `app/core/views.py:255-282`.

## 4. A PÁGINA DE PEDIR

- Uma página com `extends base_tpl`, escolhas grandes e Meus pedidos acessível. Molde das cascas em `app/templates/holerite/meus.html:1-7`.
- Grade com seleção única por radio, rótulos clicáveis e indicação da escolha. A casa já usa `required` e `checked`. `app/templates/chamados/partials/_formulario_pergunta.html:39-61`.
- Mostrar peças ativas, nomes e tamanhos do cadastro. Excluir Primeira entrega da escolha pessoal e da validação do POST pessoal. `app/colaboradores/views_uniformes.py:165-168`, `app/colaboradores/models.py:1167-1184`.
- Associar os oito SVGs aprovados pelo nome normalizado da peça: Camisa, Jaqueta, Calça, Calçado, Crachá, Lanterna, Óculos e Capacete. Para nomes novos, desenho comum. As sementes coincidem com esses nomes. `app/colaboradores/migrations/0066_uniformes.py:8-14`.
- Último tamanho vem da última entrega da pessoa daquela peça. Pré-marcar se ainda existir no cadastro. Para peça sem tamanhos, omitir a escolha. `app/colaboradores/views_uniformes.py:110-112`, `app/colaboradores/services/uniformes.py:71-72`.
- Formulário multipart com CSRF. Trava HTMX `hx-disabled-elt="find button"` e indicador Enviando, ou trava de formulário normal já existente. `app/templates/colaboradores/uniformes/_pedir.html:9-21`, `app/templates/chamados/partials/_script_formulario_pergunta.html:145-183`.
- O servidor obtém a pessoa da sessão e chama a porta existente. Preservar trava, regra de atividade, tamanho, motivo e unicidade de pedido aberto. `app/colaboradores/services/uniformes.py:53-78`, `app/colaboradores/models.py:1195-1197`.
- Pedido repetido mostra o existente, com acesso a Meus pedidos. Sem peça ativa, mensagem explícita e ausência do botão Pedir. `app/colaboradores/services/uniformes.py:62-70`, `app/docs/LEIS-UI.md:39-54`.
- Internet indisponível: sinalizar na tela, impedir envio naquele instante e tratar falha da requisição. A casa já ouve `online/offline`. Pedido de uniforme não entra na fila offline de batidas, conforme aval. `app/static/pwa.js:356-357`, `app/templates/ponto/bater_ponto_v2.html:376-426`.

## 5. FOTO NO CELULAR

- Atestado usa formulário multipart e seletor de imagens/arquivo do aparelho, sem compressão nessa página. `app/templates/ponto/submeter_ausencia.html:16,52`.
- Bater ponto usa `getUserMedia`, alternativa pelo seletor do sistema com `capture` e prévia da imagem. `app/templates/ponto/bater_ponto_v2.html:89-93,263-305`.
- O canvas existente comprime para JPEG 0,7, com alternativa `toDataURL` e limite de espera. Mantém as dimensões originais. `app/templates/ponto/bater_ponto_v2.html:311-321`.
- Uniforme deve permitir câmera traseira e galeria. Aplicar redução de dimensões no canvas antes da compressão, inclusive ao arquivo escolhido da galeria. Molde de compressão em `app/templates/core/onboarding.html:190-206`.
- O aplicativo antigo tem redução nativa documentada. A abertura de câmera dentro da WebView 35 [nao verificado]. `app/docs/APP-ATESTADO.md:168-172`, `app/docs/CORTES.md:1913`.
- No servidor, aplicar `tipo_real_documento`, restringindo o resultado a JPG/PNG e verificando tamanho máximo de 8 MB, conforme aval. A função reconhece outros formatos e reposiciona o arquivo para leitura. `app/ponto/services/ausencia.py:893-925`.
- Gravar o pedido pela porta existente. Isolar a gravação opcional da foto, informar falha e limpar eventual arquivo órfão. Moldes em `app/api/views.py:780-788`, `app/ponto/services/ausencia.py:349-386`.
- Porta de foto por ID, autorizada pelo próprio titular ou pelo recorte da central. Molde de entrega de arquivo e MIME em `app/ponto/views.py:2148-2172`.
- Recusar a pasta de fotos de Uniformes na porta geral antes da autorização `is_staff`. `app/core/media_protegida.py:7-17`.
- Acrescentar o campo da foto ao mapa `MARCADOR` da sombra, junto aos outros caminhos pessoais. `bin/sombra_regras_pessoais.py:76-84`.

## 6. MEUS PEDIDOS E RECEBI

- Ler somente pedidos do titular. Abertos primeiro, depois encerrados. Usar `select_related` e prefetch dos passos, seguindo `app/colaboradores/services/uniformes.py:142-164`.
- Exibir Pedido, Separado e Entregue, com datas dos passos efetivamente registrados. Os dados já estão em `app/colaboradores/models.py:1199-1209`.
- **Atenção à recusa antiga:** hoje ela já guarda motivo obrigatório. Para cumprir o aval, acrescentar marcador de publicação com padrão falso, verdadeiro nas recusas novas. As antigas aparecem apenas como Recusado. `app/colaboradores/services/uniformes.py:90-95`, `app/colaboradores/tests/test_uniformes.py:76-85`.
- Recebi aparece em Separado ou Entregue sem confirmação. Proposta de campos aditivos `confirmado_por` e `confirmado_em` no pedido. `app/colaboradores/models.py:1181-1204`.
- No Separado, registrar Entregue pela porta canônica e a confirmação sob a mesma transação/trava. No Entregue pela central, gravar somente a confirmação. Dois toques retornam o resultado já registrado. `app/colaboradores/services/uniformes.py:81-114`.
- Os passos novos da central disparam aviso após commit e somente quando `novo=True`. O `on_commit` deve despachar trabalho em segundo plano. Moldes em `app/chamados/services/acoes_chamado.py:125`, `app/holerite/views.py:653-676`.
- Usar `push_fcm_colaborador` com o endereço em `data` e `push_web_colaborador` com `url`, seguindo a preferência de canais do holerite. Registrar a falha. `app/holerite/servicos.py:24-49`, `app/chamados/fcm_utils.py:108-113`, `app/ponto/webpush.py:24-45`.
- Texto termina com “toque em Uniforme”. O clique da notificação conserva o destino atual. `app/docs/CORTES.md:2009`, `app/static/sw.js:102-110`.

## 7. GAVETA DA CENTRAL

- Inserir a foto com endereço da porta própria ao lado dos dados da peça. `app/templates/colaboradores/uniformes/_gaveta.html:1-4`.
- Após o histórico e a última entrega, mostrar autor e data/hora da confirmação, ou informação de que ainda não houve confirmação. `app/templates/colaboradores/uniformes/_gaveta.html:5-10`.
- Acrescentar “A pessoa vai ler isto” junto ao campo Motivo da recusa. `app/templates/colaboradores/uniformes/_gaveta.html:20-22`.
- A gaveta e a foto devem respeitar a mesma autorização de leitura. `app/colaboradores/views_uniformes.py:108-113`, `app/colaboradores/services/uniformes.py:30-45`.

## 8. LEIS DE TELA

- Contador e lista pela mesma autoridade, botão e ato pela mesma regra, apresentação do estado mais avançado. `app/docs/LEIS-UI.md:12-37`.
- Botão somente com ação possível, trava e feedback durante envio lento. `app/docs/LEIS-UI.md:39-66`.
- Ajuda de origem única, sem diálogos nativos, SVG com `currentColor` e título. `app/docs/LEIS-UI.md:77-93,121-145`.
- Título da página pelo bloco `title` e título visível como no Avisos. `app/templates/base.html:7`, `app/templates/base_app.html:7`, `app/templates/chamados/avisos.html:2-5`.
- Em 375 px, seguir o desenho aprovado: letras de 17–20 px nas escolhas, voltar de 44 px e Pedir/Recebi de 60 px, sem rolagem lateral. São medidas específicas da tela [nao verificado em arquivo]. O CSS padrão é compacto. `app/static/css/hasner-ponto.css:49-50,296-301,342-379`.
- Usar as cores escuras e fundos aprovados, indicando seleção também pela borda e pelo estado do controle. Régua numérica de contraste [nao verificado].
- HTMX herda atributos do ancestral. Declarar alvo e troca onde necessário para evitar substituir outra região. `app/templates/colaboradores/partials/_fase_12x36.html:1-3`, `app/templates/colaboradores/uniformes/_pedir.html:9,15`.
- CSP efetiva de produção [nao verificado]. O smoke local com política de conteúdo tem molde em `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:38-42`.
- Renderizar as duas cascas e conferir JS próprio com `bin/node_check.sh`. `.claude/skills/front-ui/SKILL.md:14-17`.

## 9. TESTE NO NAVEGADOR [nao verificado]

- Reaproveitar o cenário e as verificações de geometria do smoke de Uniformes. Ele hoje testa 1920/1366 e simula respostas HTMX. `app/colaboradores/tests/test_smoke_uniformes.py:73-150`.
- Para este percurso, usar Chromium com HTTP local ligado ao Client Django e POST multipart real. `app/core/tests/navegador_com_portas.py:111-179`.
- App 35: percorrer o handshake, inclusive o redirecionamento sem `?app=1`. PWA: login normal e clique no dashboard. `app/core/tests/test_app_35.py:18-24,66-93`, `app/core/tests/test_casca_telas_colab.py:36-61`.
- Executar ambos em 375 px: Uniforme, Camisa, Rasgou, G, foto, Pedir, Meus pedidos, Separar na central, Recebi, confirmação na gaveta.
- O teste já tem molde de arquivo injetado pelo navegador com `DataTransfer` e `File`. `app/core/tests/test_smoke_resolver_lista.py:665-668`.
- Guardar evidências em `logs/UNIFORMES/`, conforme aval e `app/docs/CORTES.md:3831`. O smoke atual usa pasta temporária descartável. `app/colaboradores/tests/test_smoke_uniformes.py:101-105`.
- Medir `/api/me/` antes/depois e exigir uma consulta adicional de contagem, sem crescimento pelo número de pedidos. Molde em `app/api/tests/test_painel_do_app.py:250-253`. Tempos reais [nao verificado].

## 10. CENSO DOS LEITORES E ESCRITORES

- `app/api/painel_do_app.py:41,84` — montagem dos quadros do Android.
- `app/api/views.py:394` — leitor do painel, kernel UI.
- `app/api/views_core.py:373` — leitor do painel, kernel core.
- `app/core/views.py:234-282` — contexto do dashboard PWA.
- `app/templates/core/dashboard_colaborador_v2.html:76-104` — números, ícones e quadro.
- `app/colaboradores/models.py:1167-1209` — cadastro, pedido, estado e passos.
- `app/colaboradores/services/uniformes.py:39` — recorte de leitura.
- `app/colaboradores/services/uniformes.py:53` — escritor de pedido.
- `app/colaboradores/services/uniformes.py:81-114` — escritor de passos.
- `app/colaboradores/services/uniformes.py:118-134` — escritor de catálogo.
- `app/colaboradores/services/uniformes.py:142-164` — leitor da lista, gaveta e histórico.
- `app/colaboradores/services/uniformes.py:166-172` — leitor da pílula central.
- `app/colaboradores/views.py:3069` — consumidor da pílula.
- `app/colaboradores/views_uniformes.py:42-102` — lista e PDF.
- `app/colaboradores/views_uniformes.py:108-113` — gaveta.
- `app/colaboradores/views_uniformes.py:130-139` — atos da central.
- `app/colaboradores/views_uniformes.py:144-168` — Pedir da central.
- `app/colaboradores/views_uniformes.py:174-197` — catálogo.
- `app/templates/colaboradores/uniformes/lista.html:20-28` — abre gaveta e oferece próximo ato.
- `app/templates/colaboradores/uniformes/_gaveta.html:1-24` — histórico e formulários.
- `app/core/portas.py:94,486-488` — registro dos três modelos e escritor canônico.
- `app/core/media_protegida.py:7-49` — porta geral de arquivos.
- `bin/sombra_regras_pessoais.py:79-111` — inventário dos dados pessoais.

**Testes atuais que enumeram esses comportamentos:** [nao verificado]

- `app/api/tests/test_painel_do_app.py:29-44,90-126,146-179` — FINANCEIRO, desenhos aceitos, caminhos, formato e números.
- `app/core/tests/test_dashboard_badge.py:36-81,83-138` — Mensagens, textos e números.
- `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37-56` — Holerites, Atestados e ausência de links antigos.
- `app/core/tests/test_tela_do_colab_navegador.py:35-55` — ícones de ponto e escala.
- `app/chamados/tests/test_avisos.py:62-92` — Avisos nas duas cascas.
- `app/chamados/tests/test_chamado_interno_fatia2.py:328-356` — comparação do painel.
- `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:163-188` — chamada e paridade dos kernels.
- `app/ponto/tests/test_envio_justificativa_unico.py:666-684,728-731` — percurso Avisos e dashboard antigo.
- `app/colaboradores/tests/test_uniformes.py:55-110,138-276,343-424` — estados, permissões, recorte, consultas e concorrência.
- `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:93` — escritor único.

## 11. DEFEITOS A PLANTAR

1. Contador inclui Pedido ou pessoa alheia → teste de paridade PWA/dois kernels com estados mistos. [nao verificado]
2. Porta de pedido/foto ignora titular ou posto → teste de acessos próprios, alheios, central fora do recorte e media geral. [nao verificado]
3. Pedir permite duplicação → teste concorrente, uma linha de pedido e um passo. [nao verificado]
4. Recebi regrava Entregue → teste concorrente, confirmação única e preservação do passo da central. [nao verificado]
5. Falha da foto cancela pedido → teste com arquivo inválido e falha de armazenamento, pedido persistente. [nao verificado]
6. Falha do aviso derruba passo ou gera reenvio no Recebi → teste com os dois canais falhando e confirmação pessoal. [nao verificado]

São testes propostos [nao verificado]. Moldes de concorrência e rollback em `app/colaboradores/tests/test_uniformes.py:110-115,361-424`.

## 12. ORÇAMENTO

Estimativa de linhas novas ou alteradas, incluindo servidor [nao verificado].

| Produto — arquivo | Linhas |
|---|---:|
| `dashboard_colaborador_v2.html` | 8 |
| `_gaveta.html` | 7 |
| Novo `uniforme_colab.html` | 90 |
| Novo JS da página | 32 |
| `services/uniformes.py` | 78 |
| `views_uniformes.py` | 75 |
| `models.py` e migration nova | 23 |
| `colaboradores/urls.py` | 4 |
| `media_protegida.py` | 3 |
| `sombra_regras_pessoais.py` | 1 |
| `painel_do_app.py` | 10 |
| `core/views.py` | 5 |
| Command de aviso em segundo plano | 35 |
| **Total** | **371/380** |

Testes [nao verificado]: smoke 70, cascas 2, dashboard 15, painel atual 3, novo `test_uniformes_colab.py` 140, concorrência 45, aviso 35 e paridade/contagem 25. **Total 335/340.** [nao verificado]

O que mais pesa é a autenticação das fotos, a confirmação concorrente e o envio em segundo plano com isolamento de tenant. A folga estimada é de nove linhas de produto e cinco de teste [nao verificado]. [nao verificado]

## 13. PERGUNTAS DE LEI

Nenhuma encontrada. O aval resolve as mudanças de direito pessoal, recusa antiga, foto opcional, confirmação, canais de aviso e câmera não comprovada. A fatia anterior permanece como autoridade nos demais pontos. `app/docs/CORTES.md:3817-3831`, `CLAUDE.md:10-33`.

PERGUNTAS DE LEI: 0

## 30/12 21:37 · sessao cd6c978812f6 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar | onde: app/chamados/tests/test_resolver_texto_em_portugues.py:24

- Hora fixada em 23/12/2026, 12h UTC, conforme `Cena` (`app/chamados/tests/test_resolver.py:28-38`).
- Diff conferido. Uma linha substituída, zero linhas de produto (`app/chamados/tests/test_resolver_texto_em_portugues.py:24`).
- Mutante do RED: restaurar `agora = timezone.now()`. O selo deve acusar o arquivo (`app/core/tests/test_selo_teste_sem_relogio.py:69`).

Selo e dois testes funcionais [nao verificado]. Nenhuma suíte executada. [nao verificado]

## 30/12 21:37 · sessao 0a7d9aff422f · RESOLVER-CONFIRMAR-DIZ-QUANTAS · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: seguir para o pouso | onde: app/chamados/services/resolver_caso.py:124

**1. Conjunto contado.** Correto. A gaveta usa o mesmo seletor da gravação, excluindo a própria pergunta. Vale para disputa aberta, fechada e confirmação implausível. `resolver_caso.py:125`, `materializacao.py:2450`, `validacao.py:914`, `fio.py:1112`.

O par de intervalo pode gravar uma metade ainda não aceita. Esse efeito já tem aviso próprio. O fechamento também pode carimbar outras pendências aprovadas pelo juiz. Ambos estão fora do conjunto de respostas previamente aceitas. `validacao.py:689`, `materializacao.py:1078`, `materializacao.py:2586`.

**2. Botões.** A frase acompanha o Confirmar individual quando existem outras prontas. A folga é a exceção intencional ao percurso coletivo, embora possa fechar pendências do próprio dia. `resolver_caso.py:112–134`, `validacao.py:817`, `validacao.py:607`.

**Fila 1:** “Confirmar todas as respostas apresentadas” continua com aviso genérico, sem quantidade e dias. Limitação anterior à peça. `_resolver_pessoa.html:156–157`.

**3. Avisos anteriores.** Preservados. O acréscimo mantém o texto existente e respeita a guarda de conferência. `resolver_caso.py:116–134`, `fio.py:486–492`.

**4. Clareza.** O DP entenderá que confirmar a resposta escolhida também pode tentar aplicar outras duas anteriormente aceitas. Dias ordenados, distintos e conversa identificada como sem dia. O verbo “tentar” contempla recusas. `resolver_caso.py:127–134`, `juizes.py:373–377`, `materializacao.py:2197–2202`.

**5. Consultas.** Mais uma por pergunta aberta elegível, zero na lista. `_da_pergunta` tem um único chamador de produção, fora de laço. `resolver_caso.py:125,443,512–563`. O teto de 75 continua exigido em `test_resolver.py:653–654` e `test_resolver_decide.py:478`. Resultado executado [nao verificado].

**6. Troca de versão.** Compatível. Os dois símbolos importados já existiam, e nenhuma assinatura mudou. `juizes.py:373`, `validacao.py:515`, `resolver_caso.py:23,103`.

**7. Dados pessoais.** Sem vazamento identificado. A seleção permanece na mesma disputa e no mesmo colaborador. A recusa de área substitui o aviso. `materializacao.py:2445–2458`, `models.py:4417–4421`, `resolver_caso.py:479–480`.

**8. Tetos.** 13 linhas de produto e 40 de teste acrescentadas. Dentro do aval. `resolver_caso.py:23,103,124–134`, `test_resolver_confirmar_diz_quantas.py:1–40`. O teste usa o POST real e confere exatamente os quatro registros materializados. `test_resolver_decide.py:48–66`, `test_resolver_confirmar_diz_quantas.py:22–23`. Execução [nao verificado]. [nao verificado]

A sonda fornecida relata 85 Confirmar com respostas adicionais. Gravações efetivas em produção e registro da medida no RELATO [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 21:37 · sessao 5b3807083a2a · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | proximo: brief do construtor | onde: app/colaboradores/tests/test_uniformes.py:343

**1. Telas alcançadas pela regra**

| Tela | Endereço | Direito e referência |
|---|---|---|
| Painel situacional | `/colaboradores/painel-situacional/` | `ver_painel_situacional` — app/colaboradores/views.py:2938 |
| Central | `/chamados/`, `/chamados/painel/` | Staff ou grupos DP/RH, Gestor e TI — app/chamados/views.py:40,844 |
| Resolver | `/chamados/resolver/` | Central + `ver_saude_sistema` — app/chamados/views_resolver.py:47 |
| Folha | `/folha/gestao/` | `ver_folha` — app/folha/views_gestao.py:31 |
| Retrato da Folha | `/folha/exportar/retrato/` | `ver_folha` — app/folha/views_retrato.py:297 |
| Supervisão de campo | `/gestao-de-campo/` | `ver_gestao_de_campo` — app/core/views_painel_campo.py:91 |
| Contas e setores | `/configuracoes/contas-setores/` | Superusuário ativo — app/colaboradores/mixins.py:348 |
| Tipos de escala | `/escala/tipos/` | `ver_escalas` — app/escala/views.py:349 |
| Furos | `/relatorios/ranking-furos/` | Staff — app/relatorios/views.py:1662 |
| Holerites | `/holerite/` | `ver_folha` — app/holerite/views.py:40 |
| Fechamento | `/ponto/fechamento/` | `ver_folha` — app/ponto/views.py:1122 |
| Painel Operacional | `/painel/` | `ver_painel_situacional` — app/core/views.py:638 |
| **Uniformes** | `/colaboradores/uniformes/` e histórico | `ver_postos`, exceto conta de campo — app/colaboradores/urls.py:8,10 e app/colaboradores/services/uniformes.py:30 |
| **Vínculos** | `/colaboradores/vincular/` | `editar_cadastro`; botão situacional para staff/super — app/colaboradores/views.py:42 e app/templates/colaboradores/vincular.html:27 |
| Dashboard | `/` | `ver_dashboard_gestao`; hospeda o situacional — app/core/views.py:230 e app/templates/core/dashboard2.html:19 |

Uniformes e Vínculos entram pela regra do aval. O Dashboard também entra como superfície do situacional. Direitos efetivamente concedidos em produção [nao verificado].

**2. Onde a medida está escrita**

- app/static/css/hasner-ponto.css:535 — altura 30, letra 11, padding lateral 12, gap 6. Substituir pela medida única.
- app/static/css/hasner-ui.css:1394-1398 — medida repetida e hover duplicado. Retirar esse bloco.
- app/templates/core/_barra_gestao.html:68 — atalho com `padding:5px 10px`, letra 11, peso 600 e gap 6. Transferir essas propriedades. Preservar bordas, cores e comportamento.
- app/templates/chamados/painel_gestao.html:49,52,95,99,107,109,124,128 — gap próprio de 5. Retirar.
- app/templates/core/painel_operacional.html:120,140 e app/templates/colaboradores/partials/botao_painel_situacional.html:3 — padding, letra, gap e line-height próprios. Retirar.
- app/templates/core/partials/_supervisores_quadros.html:48-49 — padding próprio de 2/10 e classe `hx-btn`. Retirar padding local.
- app/templates/ponto/fechamento.html:106 — gap próprio de 4. Retirar. Os submits também recebem padding e letra globais de app/static/css/hasner-ponto.css:369-382.
- app/templates/core/config/contas_setores.html:19-20,45 — exceções de quebra de texto expressamente preservadas pelo aval.
- app/templates/relatorios/ranking_furos.html:104 e app/templates/ponto/fechamento.html:121 — JS modifica o contorno de seleção. Preservar.
- As duas cascas carregam `hasner-ponto.css` na linha 17, antes do estilo local da linha 21. Todas as telas enumeradas recebem esse CSS. Login usa somente `hasner-ui.css` (app/templates/login.html:8).

**3. Regra proposta** — em app/static/css/hasner-ponto.css:535.

```css
:is(.hx-stat,.hx-stat-fx,.hx-atalho-fx,button.hx-atalho-fx){
  display:inline-flex;align-items:center;gap:6px;
  font-size:11px;font-weight:600;line-height:1;
  height:auto;min-height:26px;padding:0 10px;box-sizing:border-box;
  max-width:100%;white-space:normal;overflow-wrap:anywhere;
}
@media(any-pointer:coarse){
  :is(.hx-stat,.hx-stat-fx,.hx-atalho-fx,button.hx-atalho-fx){min-height:30px}
}
```

- A borda entra nos 26 px pelo `border-box`. Sombra e contorno ficam fora da medida da caixa (app/static/css/hasner-ponto.css:535-548). Texto maior pode aumentar a altura.
- A especificidade cobre os submits **Reavaliar vazios** e **Recalcular**, preservando suas cores calculadas e envio. O botão comum continua sob sua regra (app/templates/ponto/fechamento.html:95,106 e app/static/css/hasner-ponto.css:369).
- Preservar a família tipográfica atual. A O122 demonstrou diferença de largura entre botão e link (app/templates/core/_barra_gestao.html:33-40).

**4. Uniformes**

- Mover de Operação para o fim de Atalhos, mantendo o dicionário recebido e acrescentando `icone='uniformes'`. Usar o ramo de pílula, que desenha ícone, número e cor (app/colaboradores/views.py:2893,2925 e app/templates/core/_barra_gestao.html:68).
- `app/colaboradores/services/uniformes.py:166-172` permanece integral. Mantém autorização, quantidade de pedidos, vermelho por atraso e destino `?estado=pedido`.
- **Achado:** o desenho do menu está ausente nesta cópia. O item foi deliberadamente adiado e há teste exigindo sua ausência (app/docs/PROMPTS.md:4664 e app/colaboradores/tests/test_uniformes.py:343-357). O SVG exato a reutilizar em app/templates/core/_icone_barra.html:8 está [nao verificado].

**5. Zero**

- Somente APK e PWA-A recebem classe condicional `hx-stat-zero` quando o contador é zero. CSS central `display:none!important` vence o display inline. Os dois itens continuam no HTML (app/colaboradores/views.py:2904-2907 e app/templates/core/_barra_gestao.html:68).
- A resposta do servidor recalcula os números e o navegador substitui o fragmento. Assim a próxima resposta positiva os mostra novamente (app/colaboradores/views.py:3037,3051 e app/templates/colaboradores/partials/painel_situacional.html:162-184).
- A legenda conserva números e clique, inclusive para desligar filtro ativo em zero (app/templates/colaboradores/partials/painel_situacional.html:42-72,209-214,269-271).
- Manter a igualdade entre as quatro contagens da barra e da legenda, inclusive os zeros (app/colaboradores/tests/test_situacional_um_montador.py:251-283). Atualização autônoma sem nova resposta do servidor [nao verificado].

**6. Conta da largura**

- Pelo aval fornecido, 1.770 + 96 = 1.866 px. Excesso de 40 sobre os 1.826 disponíveis. Medição independente [nao verificado].
- Hoje, acesso integral, 10 pílulas e 6 atalhos. Quadros 66 + gaps exteriores 20 + gaps interiores 78 + 10×32 + 6×48 + textos = 772 + textos (app/templates/core/_barra_gestao.html:63-68 e app/colaboradores/views.py:2888-2925).
- Depois, 8 pílulas e 6 atalhos. `66+20+66+8×28+6×48+26` = 690 + textos restantes, incluindo o novo ícone de Uniformes. Pelos valores fornecidos, largura **≤1.784 px**, portanto cabe em 1.826 (mesmas referências).
- Em 1.366 px, disponibilizar a quebra exterior com `barra_quebra=True`, além da interna existente. A distribuição exata dos quadros exige navegador [nao verificado]. app/templates/colaboradores/partials/painel_situacional.html:228 e app/templates/core/_barra_gestao.html:63-67.

**7. Testes encontrados** [nao verificado]

- app/escala/tests/test_o122_etapa1_barra_em_tipos.py:60,203-211 — preservar 1 atalho/0 pílulas; trocar defeito de padding por `min-height:27px` inline e exigir divergência de altura.
- app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:216-223,394-441 — preservar 9+5 no retrato e 10+6 na rota real. SVGs passam de 6 para 7.
- app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:239-259,522-535 — recalibrar bytes e preservar igualdade dos ramos.
- app/colaboradores/tests/o122_antes/painel_barra_bloco.html:22-26 e app/colaboradores/tests/o122_antes/core/_barra_gestao.html:38 — retirar somente as medidas inline transferidas. Ambos os lados já usam CSS vivo.
- app/colaboradores/tests/test_uniformes.py:339-341 — comparar último quadro, último item, incluindo ícone e mesmos dados do serviço.
- app/colaboradores/tests/test_situacional_um_montador.py:254-304 — preservar contagens e acrescentar visibilidade 0→1→0.
- app/holerite/tests/test_selo_barra_drawer.py:312-315,563 — preservar 7 pílulas e 4 atalhos.
- app/holerite/tests/test_selo_sem_notificacao.py:285-304 — preservar contagens mínimas e tooltips.
- app/folha/tests/test_retrato_folha_smoke_chromium.py:84,167,451-469 — atualizar referência aos 30 px fixos. Preservar contagens, geometria e antitransbordo.
- app/folha/tests/test_smoke_gestao_folha.py:308-346,961-974 — preservar verificações de largura e PDF de 30 px.
- app/folha/tests/test_retrato_raiox.py:352-360 — preservar contagem.
- app/folha/tests/test_retrato_pdf.py:276-284 — preservar contagem.
- app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:250-258 — preservar exclusão do botão comum.
- app/folha/tests/test_retrato_folha_legenda_na_barra.py:164-172 — preservar exclusão da legenda.
- app/chamados/tests/test_atalho_he_na_central.py:76,119-126 e app/chamados/tests/test_central_rapida.py:65,216 — preservar números, ordem e ícone.
- app/core/tests/test_contas_setores_atividades.py:170-178, test_contas_setores_tela.py:208-211 e test_supervisao_campo.py:158,274 — preservar contagens.
- O retrato O122 continua comparando as 15 propriedades calculadas no Chromium, conforme app/docs/CORTES.md:692.

**8. Teste que guarda** [nao verificado]

Varrer tags reais pelas três classes, atributos `style`, bloco `{% with est %}`, seletores CSS e escritas JS. Proibir altura, padding, letra, line-height e gap próprios, inclusive quando repetem o valor certo. Reutilizar o leitor de app/core/tests/test_contract_template_bem_formado.py:35-92.

Aceitar somente as exceções exatas de Contas e setores, bordas existentes, cores, seleção, SVGs e medidas dos filhos. A prova geométrica complementa a guarda para seletores indiretos (app/templates/core/config/contas_setores.html:20,45 e app/templates/core/_barra_gestao.html:68). Zero falso positivo após execução [nao verificado].

**9. Censo de leitores e escritores**

Cada linha identifica o consumidor da barra e seu montador:

- Situacional — app/templates/colaboradores/partials/painel_situacional.html:228 ← app/colaboradores/views.py:2861.
- Resolver — app/templates/chamados/resolver.html:34-35 ← app/chamados/views_resolver.py:284,502.
- Tipos — app/templates/escala/tipos_lista.html:20 ← app/escala/views.py:429.
- Holerite — app/templates/holerite/_barra_holerite.html:7 ← app/holerite/views.py:104,805.
- Campo — app/templates/core/painel_campo.html:16 ← app/core/views_painel_campo.py:49,131.
- Contas — app/templates/core/config/contas_setores.html:47 e `_contas_setores_contas.html:37` ← app/core/views_contas_setores.py:164,412.
- Folha — app/templates/folha/_gestao_barra.html:9 e `_retrato_barra.html:120` ← app/folha/retrato_folha.py:964,1068.
- Uniformes — app/templates/colaboradores/uniformes/lista.html:6 ← app/colaboradores/views_uniformes.py:97.
- Leitores diretos adicionais — app/templates/core/_filtro_estados.html:17,21; app/templates/holerite/_drawer_celula.html:36; app/templates/core/config/_contas_setores_atividades.html:5-6; `_contas_setores_conta.html:21,44-46`; `_contas_setores_modulo.html:30-31`; `_contas_setores_contas.html:19,31`.
- Escritores de medida atuais — todos os enumerados no item 2. O escritor único proposto é app/static/css/hasner-ponto.css:535.

**10. Conflito com ACABAMENTO**

Mesmos arquivos, sem linha comum prevista. A Central terá alteração dimensional nas linhas 49-128, enquanto ACABAMENTO modifica `abrirResolver`, linhas 613-625. Resolver recebe o CSS pelo partial, enquanto ACABAMENTO trata o vazio na linha 130 (app/docs/CORTES.md:4290-4291). Diff efetivo do construtor [nao verificado].

**11. Cache**

O endereço recebe hash pelo manifesto do WhiteNoise (app/config/settings/saas.py:109-111). O deploy roda `collectstatic` antes da prova de casca (bin/deploy.sh:242-255). Aba antiga com fragmento novo pode perder a folga dos atalhos. HTML antigo com CSS novo pode conservar padding inline antigo. Ambos precisam de conferência visual [nao verificado].

**12. Defeitos plantados e teto**

1. Padding próprio em pílula → guarda de medida.
2. Padding próprio no `{% with est %}` → guarda e O122 etapa 1 (app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203).
3. Altura desktop incorreta ou toque sem 30 → prova geométrica nova.
4. Submit voltando a 12,5 px → prova dos dois envios do Fechamento (app/templates/ponto/fechamento.html:95,106).
5. Uniformes novamente em Operação ou sem ícone → app/colaboradores/tests/test_uniformes.py:339.
6. Servidor omitindo zero ou peça nunca reaparecendo → app/colaboradores/tests/test_situacional_um_montador.py:254-283 e prova 0→1→0.

Orçamento estimado de produto, por arquivo [nao verificado]: CSS ponto 6, CSS UI 6, `_barra_gestao` 4, `colaboradores/views.py` 8, `_icone_barra` 2, situacional 2, Central 16, Operacional 4, botão situacional 2, supervisores 4, Fechamento 2. **56/60**.

Orçamento estimado de teste [nao verificado]: guarda 55, O122 etapa 0 e retratos 12, etapa 1 4, Uniformes 5, situacional 35, comentários Folha 3. **114/120**. [nao verificado]

**13. Fecho**

O aval emenda expressamente Uniformes e O122, mantendo a autoridade dos contadores e o filtro comum (app/docs/CORTES.md:3823,692 e app/docs/LEIS-UI.md:12,68). Cabe ao construtor provar o caso dos 559 ativos, fotografar as telas antes/depois e executar os testes. O rito de mão única e APROVA-DIFF aplica-se pelo caminho do Fechamento (CLAUDE.md:163-178). Execução e fotos [nao verificado].

A referência ausente do ícone é uma pendência técnica de desenho, sem necessidade de lei nova.

PERGUNTAS DE LEI: 0

## 30/12 21:37 · sessao 0710a6fd096c · UNIFORMES · leitura · origem=Code

RESUMO: verde | proximo: brief do construtor | onde: app/colaboradores/services/uniformes.py:53

## 1. MAPA da porta única

- `exigir` mantém os direitos da central e a recusa da conta de campo. `recorte` respeita o posto congelado no pedido, inclusive as regras para posto desativado ou ausente. `app/colaboradores/services/uniformes.py:30-45`.
- `pedir` já resolve posto, trava o colaborador, procura pedido aberto da mesma peça, valida a entrada e grava pedido e primeiro passo atomicamente. `app/colaboradores/services/uniformes.py:53-78`.
- `_passar` trava o pedido, reconhece repetição, valida a transição e grava estado e trilha. `app/colaboradores/services/uniformes.py:82-114`.
- Proposta: acrescentar modo próprio explícito, escolhido pela view, em `pedir`, `recorte` e `_passar`. Reutilizar o miolo das gravações. A identidade vem de `Colaborador.usuario`, ligada ao usuário autenticado. `app/colaboradores/models.py:353`.
- Conferir usuário ativo, colaborador ativo e identidade dentro da porta. Em Recebi, adquirir a trava do colaborador antes da do pedido, como no desligamento. `app/api/login_helpers.py:128-134`, `app/colaboradores/services/desligamento.py:141-166`.
- Primeira entrega continua exclusiva da central. A porta própria rejeita esse motivo mesmo quando enviado diretamente ao servidor. Aval 2, item 2. `app/colaboradores/models.py:1182`.
- Meus pedidos usa o recorte do dono, abertos primeiro, com passos carregados em lote. Tamanho inicial vem da última entrega da peça, aproveitando a leitura existente da gaveta. `app/colaboradores/views_uniformes.py:109-113`.
- Universo informado de 566 ativos em 216 postos, sem impacto em folha. `app/docs/CORTES.md:3815`.

## 2. ESTADO NOVO

| Campo proposto | Modelo | Padrão no banco |
|---|---|---|
| `recebido_em` | PedidoUniforme | NULL |
| `recebido_por` | PedidoUniforme, FK User | NULL |
| `foto` | PedidoUniforme, FileField | vazio |
| `motivo_recusa_publico` | PassoPedidoUniforme | false |

- Os quatro campos completam os modelos existentes. O motivo da recusa já está gravado na linha do passo. Só as recusas novas recebem a marca de publicação. Isso preserva o histórico da central. `app/colaboradores/models.py:1181-1208`.
- Confirmação em campos próprios evita alterar a data do último passo Entregue e a leitura do prazo. `app/colaboradores/services/uniformes.py:142-163`.
- Uma migration aditiva, candidata `0067_uniformes_recebi.py`, dependente de `0066_uniformes`. Usar `db_default`, sem preenchimento do estoque. Repetir `SET LOCAL lock_timeout = '4s'`. `app/colaboradores/migrations/0066_uniformes.py:20-53`.
- Colaboradores 0066 é a última migration da cópia. Colisão com outra cópia em voo [nao verificado]. O cuidado com o horário da migration consta em `app/docs/RELATO.md:30597-30599`.

## 3. MATRIZ DE TRANSIÇÕES — cada linha é RED

| Toque | Gravação e resposta esperadas |
|---|---|
| Pedir | Pedido + passo Pedido. Retorna o novo pedido. `services/uniformes.py:75-78` |
| Pedir repetido | Retorna pedido aberto existente. Preserva passos e foto. `services/uniformes.py:62-67` |
| Separar | Pedido → Separado, autor/data, aviso após commit. `services/uniformes.py:100-102` |
| Entregar | Separado → Entregue, autor/data, aviso após commit. `services/uniformes.py:106-108` |
| Recusar | Pedido ou Separado → Recusado, motivo obrigatório e publicado, aviso. `services/uniformes.py:89-114` |
| Ato central repetido | Retorna passo já registrado, autor/data originais, sem novo aviso. `services/uniformes.py:85-87` |
| Recebi no Separado | Entregue pela pessoa + confirmação, atomicamente, sem aviso. Aval 2, item 5. `services/uniformes.py:82-96` |
| Recebi no Entregue | Apenas confirmação, preservando entrega e autor originais. Aval 2, item 5. `models.py:1199-1208` |
| Recebi duas vezes | Uma confirmação, preservando instante e autor do primeiro toque. `services/uniformes.py:83-87` |
| Recebi ganha corrida com Entregar | Pessoa grava entrega e confirmação. Central recebe passo já registrado. `services/uniformes.py:82-96` |
| Entregar ganha a corrida | Central grava entrega e aviso. Pessoa grava apenas confirmação. `services/uniformes.py:82-108` |
| Recebi no Pedido/Recusado | Recusa, zero gravações. Aval 2, item 5. `models.py:1182-1190` |
| Recebi ou consulta de outra pessoa | 404 pelo recorte próprio, zero gravações. `models.py:353`, `services/uniformes.py:83-84` |
| Pessoa desligada | Porta própria recusa. Central ainda pode concluir pedido existente. `app/api/login_helpers.py:128-134`, `app/colaboradores/tests/test_uniformes.py:87-108` |

Os caminhos abreviados da matriz pertencem a `app/colaboradores/`. A matriz reúne comportamento atual e o autorizado pelo aval 2. Respostas existentes da central usam mensagem com autor/data, 302 convencional ou 204 HTMX. `app/colaboradores/views_uniformes.py:116-139`, `app/core/respostas.py:163-192`.

## 4. FOTO

- `tipo_real_documento` lê 12 bytes e restaura a posição. Retorna extensão e MIME. Aceita também outros formatos, portanto Uniformes restringe a JPG/PNG e 8 MiB. `app/ponto/services/ausencia.py:886-914`.
- Proposta de armazenamento: `MEDIA_ROOT/uniformes/fotos/<uuid>.<extensão detectada>`, sem nome original, CPF ou nome da pessoa. `app/config/settings/base.py:103-104`.
- Porta própria sugerida `/colaboradores/uniformes/foto/<pk>/`. Recebe ID do pedido, confere dono ou `exigir` + `recorte` da central e entrega pelo nome gravado. `app/colaboradores/urls.py:14-15`, `app/colaboradores/views_uniformes.py:106-112`.
- A porta geral precisa recusar todo o namespace reservado, com caminho normalizado, antes da autorização de staff. `app/core/media_protegida.py:9-17`. A resposta própria pode usar FileResponse, conforme `app/ponto/views.py:2148-2172`.
- Caddy serve mídia pelo X-Accel recebido do servidor. O caminho direto `/plano/` possui raiz própria. As duas URLconfs apontam para a porta protegida. `Caddyfile:11-18,34-37`, `app/config/urls.py:40-42`, `app/config/urls_ci.py:19-21`.
- Sombra usa mídia em tmpfs. Cópias de código excluem mídia. A retenção preserva a pasta. `bin/sombra.sh:180-189`, `bin/isolamento.sh:29-30`, `bin/retencao_disco.py:35-36,78`.
- Backup encontrado é pg_dump. O PDF da central exporta a seleção de pedidos. Backup físico, montagem real e exportação dos bytes de fotos em produção [nao verificado]. `scripts/backup_tenant.sh:10`, `app/colaboradores/views_uniformes.py:60-66`.
- Gravar o pedido primeiro. Só pedido novo tenta gravar foto, em operação separada na mesma porta de serviço. Falha deixa pedido válido, campo vazio e mensagem para a pessoa. Limpar eventual arquivo recém-criado seguindo `app/ponto/services/ausencia.py:349-387`.

## 5. ÍCONE

- Os dois `/api/me/` usam a mesma `tela_do_app`. `app/api/urls.py:64`, `app/api/urls_core.py:13`, `app/api/views.py:394`, `app/api/views_core.py:373`.
- PWA: `app/core/views.py:240-278` e `app/templates/core/dashboard_colaborador_v2.html:94`. Casca escolhida por `app/core/context_processors.py:207-216`, conforme o sinal de `app/core/utils.py:84-91`.
- Hoje Avisos e Chamados recebem seus números de `app/chamados/services/pergunta_no_app.py:143-172`. A exceção geral do painel é isolada em `app/api/painel_do_app.py:84-95`.
- Criar contador partilhado com a lista própria, `.filter(colaborador_id=colab.pk, estado='separado').count()`. Uma consulta, sem carregar passos. A FK já é indexada e existe índice único parcial para pedidos abertos. `app/colaboradores/models.py:1185-1196`, `app/colaboradores/migrations/0066_uniformes.py:41-42`.
- Isolar a falha do contador em seu próprio try/except, registrar e devolver zero, preservando quadros. `app/api/painel_do_app.py:75-95`, `app/core/observ.py:73-92`. Plano SQL e tempo antes/depois [nao verificado].
- DIVERSOS com Uniforme na frente. Endereço literal da página comum em `_painel`. App 34 ignora `painel` e conserva as demais chaves. `app/api/painel_do_app.py:41-60`, `app/docs/CORTES.md:1913,1917,1925`.
- Desenhos aceitos: espelho, escala, confirmar, chamados, atestados, holerites, justificar, beneficios, ferias, avisos, gestao, historico, pessoas, mapa, relatorio, telefone, ajuda. Sugestão `historico`, disponível e ainda sem uso no painel. `app/api/tests/test_painel_do_app.py:43-44`, `app/api/painel_do_app.py:43-59`.

## 6. AVISO

- `push_fcm_colaborador(colaborador,titulo,corpo,tipo='geral',data=None,ttl=None)` retorna `ok`, `motivo`, `token_invalido`, `nao_envio_comprovado` e eventualmente `message_id`. `app/chamados/fcm_utils.py:49-113`.
- `push_web_colaborador(colab,titulo,corpo,url=None)` percorre assinaturas ativas, retorna `ok/motivo` e desativa assinaturas vencidas. `app/ponto/webpush.py:24-76`.
- Ambos fazem rede síncrona, sem timeout explícito na cópia. Tempo máximo [nao verificado]. `app/chamados/fcm_utils.py:88`, `app/ponto/webpush.py:49-55`.
- Seguir a escolha do holerite. FCM primeiro, WebPush quando o primeiro falha. Se ambos falham, registrar o resultado. `app/holerite/servicos.py:24-48`.
- `on_commit` lança processo separado, com schema e ID do passo, sem aguardar rede. O molde da casa usa Popen e trata a falha de lançamento. `app/folha/porta_export.py:1458-1509`, `app/holerite/views.py:653-677`.
- Registrar exceção e resultado negativo, inclusive falta de token/assinatura, com ID do pedido e passo. `app/core/observ.py:73-92`. Disparar exclusivamente quando a transição foi criada pela central.
- FCM recebe `data={'url': caminho}` conforme `app/chamados/views_cobrar.py:109-110`. WebPush recebe `url=caminho`. O SW dá foco à janela ou abre `/`. Navegação nativa efetiva [nao verificado]. `app/static/sw.js:89-110`, `app/docs/CORTES.md:2010`.

## 7. QUEM MAIS LÊ E ARQUIVOS QUE MUDAM

- `app/core/portas.py:94,486-488` já registra os três modelos e o escritor. Preservar registro. O selo que morde escrita externa é `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:92-96`.
- Atualizar o contrato de entrada e recorte em `app/colaboradores/services/uniformes.py:3-7`. Padrão escritor único, `app/docs/GLOSSARIO.md:12`.
- Juiz existente: `app/core/juizes.py:772`, `app/docs/MAPA-JUIZES.md:174`. Zero juízes novos.
- Registrar foto em MARCADOR de `bin/sombra_regras_pessoais.py:75-88`. Motivo já está em TEXTO, linha 111. Selos em `bin/inventario_pessoal_dos_modelos.py:52-92`, `bin/sombra_selo_pessoal.py:23-48`.
- Novos POST entram no censo de rotas. Provar clique e regenerar MAPA e ARQUITETURA pelo gerador. `app/core/portas_da_tela.py:130-153`, `app/core/tests/test_contract_portas.py:45-51`, `app/core/management/commands/gerar_diagrama.py:911-934`.
- Manter os selos de consultas da central, `app/colaboradores/tests/test_uniformes.py:253-275`, contagem de configurações, `app/core/tests/test_contract_configuracao_nao_mente.py:255-259`, e datas civis, `app/core/tests/test_medida_turno_do_par.py:373-380`.
- Alterar o contrato do painel somente nos pontos autorizados e acrescentar testes próprios. `app/api/tests/test_painel_do_app.py:29-44,119-126,181`, `app/api/tests/test_contract_paridade_kernels.py:26`.
- Atenção à obra de arquivos do ESCOPO-POR-BASE, que também prevê alterações na porta geral. Compatibilizar no pouso. `app/docs/CORTES.md:3750`. Diff em voo [nao verificado].

## 8. CENSO FECHADO DA CÓPIA

**Escritores**

- Migration, cadastro inicial de peças. `app/colaboradores/migrations/0066_uniformes.py:6-15`.
- Pedido e primeiro passo. `app/colaboradores/services/uniformes.py:75-78`.
- Transições e trilha. `app/colaboradores/services/uniformes.py:82-96`.
- Cadastro de peças e auditoria. `app/colaboradores/services/uniformes.py:118-133`.
- Máscara dos dados na sombra. `bin/sombra_mascara_pessoal.py:22-26,44-65`.

**Leitores**

- Recorte, pedido repetido, peça e posto. `app/colaboradores/services/uniformes.py:39-73`.
- Lista, prazo e pílula. `app/colaboradores/services/uniformes.py:142-172`.
- Lista central e PDF. `app/colaboradores/views_uniformes.py:42-104`.
- Gaveta e última entrega. `app/colaboradores/views_uniformes.py:106-113`.
- Ato, formulário de pedido e cadastro. `app/colaboradores/views_uniformes.py:128-197`.
- Painel situacional. `app/colaboradores/views.py:35,2893,3069`.
- Distribuição das rotas. `app/colaboradores/urls.py:8-15`.
- Lista central. `app/templates/colaboradores/uniformes/lista.html:20-26`.
- Gaveta. `app/templates/colaboradores/uniformes/_gaveta.html:1-23`.
- Formulários. `app/templates/colaboradores/uniformes/_pedir.html:3`, `app/templates/colaboradores/uniformes/_pecas.html:3`.
- Testes de domínio e concorrência. `app/colaboradores/tests/test_uniformes.py:55-357,405-427`.
- Smoke da central. `app/colaboradores/tests/test_smoke_uniformes.py:128,135,173`.
- Núcleo, sombra e contratos enumerados no item 7. Leitores externos à cópia [nao verificado].

## 9. OITO DEFEITOS A PLANTAR

1. Aceitar identidade enviada pela tela → cai RED de pedido/foto/Recebi alheios. `app/colaboradores/models.py:353`.
2. Retirar trava do Pedir → cai RED de dois pedidos simultâneos. `app/colaboradores/tests/test_uniformes.py:405-410`.
3. Retirar trava do Recebi → cai RED de duplo Recebi e corrida com Entregar. `app/colaboradores/services/uniformes.py:83-96`.
4. Publicar motivo antigo → cai RED de recusa anterior versus nova. `app/colaboradores/models.py:1199-1208`.
5. Confiar no MIME declarado ou ignorar limite → cai RED de conteúdo inválido e arquivo maior que 8 MiB. `app/ponto/services/ausencia.py:893-914`.
6. Liberar pasta pela porta geral a staff → cai RED de foto pela porta geral, incluindo central sem posto visível. `app/core/media_protegida.py:15-17`.
7. Deixar exceção do contador derrubar o painel → cai RED dos quadros intactos com número zero nos dois kernels e PWA. `app/api/painel_do_app.py:84-95`.
8. Enviar aviso antes do commit → cai RED de rollback sem disparo, concorrência sem repetição e falha do aviso com passo preservado. `app/folha/porta_export.py:1471-1509`.

## 10. ORÇAMENTO DO SERVIDOR

Estimativa de linhas acrescentadas/alteradas, ainda sem implementação [nao verificado].

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| colaboradores/models.py | 5 | |
| colaboradores/migrations/0067_*.py | 20 | |
| colaboradores/services/uniformes.py | 98 | |
| colaboradores/views_uniformes.py | 47 | |
| colaboradores/urls.py | 4 | |
| core/media_protegida.py | 2 | |
| bin/sombra_regras_pessoais.py | 1 | |
| api/painel_do_app.py | 11 | |
| core/views.py | 3 | |
| services/avisos_uniformes.py, proposto | 25 | |
| management/commands/avisar_uniforme.py, proposto | 25 | |
| MAPA/ARQUITETURA, gerados | 4 | |
| colaboradores/tests/test_uniformes.py e testes de foto/aviso | | 195 |
| api/tests/test_painel_do_app.py | | 25 |
| **Total servidor** | **245** | **220** |
| **Disponível para telas** | **135** | **120** |

O aperto está na redução da foto no celular, página compartilhada, histórico, feedback de rede e smoke nas duas cascas. Fechamento conjunto nos tetos 380/340 [nao verificado].

## 11. PERGUNTAS DE LEI

Conferência do aval com `CLAUDE.md:10-39,63-76`, `.claude/skills/front-ui/SKILL.md:14-17`, `app/docs/LEIS-UI.md:12-66`, `app/docs/CORTES.md:3813-3830,2010`. O aval 2 autoriza as exceções de escrita própria e aviso. As decisões restantes são de implementação.

PERGUNTAS DE LEI: 0

## 30/12 21:36 · sessao 3528d7cd50f3 · - · - · origem=Ronald (tmux)

- App 35 abre caminhos escritos do painel pelo handshake autenticado JWT → sessão Django → redirect interno, com carimbo persistente. A PWA usa sessão Django de login. `app/api/painel_do_app.py:1-61`, `app/api/views.py:3020-3056`, `app/core/views.py:49-77,1253-1295`.
- A casca única vem de `base_tpl`, conforme `modo_app`, inclusive sem `?app=1`. `app/core/utils.py:46-92`, `app/core/context_processors.py:200-216`. Holerite é o molde simples de titular, lista vazia e redirecionamento sem ficha. `app/holerite/views.py:1218-1234`, `app/templates/holerite/meus.html:1-45`.
- PWA tem navbar e seta. App tem spacer/main, e a seta do partial existente só se oculta com GET.app. Na nova tela usar a decisão de casca já feita. `app/templates/base.html:112-132,303-331`, `app/templates/base_app.html:83-95`, `app/templates/core/_voltar.html:6-11`.
- Conta pessoal com vínculo de supervisão continua titular. Gestão real em mobile é bloqueada. Sem ficha, `/api/me/` dá 404. `app/api/login_helpers.py:95-106,156-183`, `app/api/views.py:301-307`, `app/api/views_core.py:282-288`.
- Caddy encaminha `/api/me/` ao core e handshake/páginas à UI. Endereços novos em `colaboradores/urls.py`, já incluídos nas UI real/CI. `Caddyfile:8-18`, `bin/deploy.sh:388-396`, `app/config/urls.py:28`, `app/config/urls_ci.py:7`, `app/colaboradores/urls.py:8-15`.
- Cadastros de rotas a atualizar: painel e seu teste, teste de casca. Censo POST descobre automaticamente a rota e o smoke. Rotas públicas e gate conservam as regras atuais. `app/api/painel_do_app.py:53-61`, `app/api/tests/test_painel_do_app.py:29-44,90-126`, `app/core/tests/test_casca_telas_colab.py:13-20`, `app/core/portas_da_tela.py:130-153`, `app/core/middleware.py:275-316`.
- PWA altera quadro Financeiro, usando o espaço livre para inserir Uniforme antes de Holerites. Badge igual a Avisos/Chamados. `app/templates/core/dashboard_colaborador_v2.html:76,81,94-104`. Contagens atuais vêm de `projecao_do_app`, usadas nos dois kernels e no dashboard. `app/chamados/services/pergunta_no_app.py:154-172`, `app/core/views.py:240-259,269-282`.
- Desenho `pessoas` consta no conjunto aceito e corresponde à referência visual. Helper de contagem de Uniforme compartilhado por app/PWA, com fallback próprio para zero antes de montar painel. `app/api/tests/test_painel_do_app.py:43-44`, `app/api/painel_do_app.py:84-95`, `app/docs/CORTES.md:1916-1917,2004-2014`.
- Testes existentes que leem quadro, ícones, texto e links: `app/api/tests/test_painel_do_app.py:29-44,90-126,146-179`, `app/core/tests/test_dashboard_badge.py:36-81,83-138`, `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37-56`, `app/core/tests/test_tela_do_colab_navegador.py:35-55`, `app/chamados/tests/test_avisos.py:62-92`, `app/chamados/tests/test_chamado_interno_fatia2.py:328-356`, `app/chamados/tests/test_e3_app_orm.py:28-47`. Somente expectativa do quadro/rota nova precisa mudar.

## 30/12 21:36 · sessao 44ddc2bbee82 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: liberar a gaveta pelo rito do pouso | onde: app/chamados/services/fio.py:986

**1. Os três bloqueios de x_2**

- B1 fechou. Posto, coordenadas, raio, tipo, hora e situação das batidas integram a assinatura. `app/chamados/services/acoes_chamado.py:371–377`
- B2 fechou. Tela e registro da recusa usam `_frase_alerta`, inclusive o aviso de obsolescência. `app/chamados/services/acoes_chamado.py:337–340,412–426`
- B3 fechou na gaveta. Sem batidas de pé, desaparecem os atos de GPS e entra a resposta livre. `app/chamados/services/resolver_caso.py:439–462`

**2. Entre abrir e clicar na gaveta**

- Batida retirada ou devolvida: recusa. `app/chamados/services/acoes_chamado.py:372`
- Nova batida agregada: recusa. `app/ponto/services/geofence.py:358–367`
- Tipo invertido ou hora alterada: recusa. `app/chamados/services/acoes_chamado.py:372`
- Pessoa transferida: recusa, inclusive se a transferência ocorrer enquanto espera pela trava. `app/chamados/services/acoes_chamado.py:61–72`
- Posto com raio efetivo, coordenadas ou nome alterados: recusa. `app/chamados/services/acoes_chamado.py:371`
- Alerta tornado obsoleto: recusa. `app/chamados/services/acoes_chamado.py:374`
- Todas essas recusas precedem os atos e desfazem a transação. `app/chamados/services/fio.py:986–993`, `app/chamados/views_resolver.py:697–708`

**3. Entre conferir e gravar**

- As travas de posto, colaborador, chamados e alertas duram até o fim da transação. As portas examinadas de alteração de batidas também travam o colaborador. `app/chamados/services/acoes_chamado.py:61–65,353–356`, `app/ponto/registro_batida.py:354,441`
- Entre duas decisões GPS, a ordem não forma ciclo. O mesmo posto serializa os atos e uma transferência detectada impede tomar um segundo posto. `app/chamados/services/acoes_chamado.py:59–72`
- Outra porta capaz de alterar o quadro durante esse intervalo [nao verificado]. Há teste com duas conexões para posto e alerta, sem execução nesta leitura. `app/chamados/tests/test_resolver_atos.py:530–562`

**4. Chamados sem batida de pé**

- Gaveta: responder e encerrar funciona. Se uma batida voltar antes do encerramento, a resposta é recusada. `app/chamados/services/fio.py:1292–1304`
- **Fila 1:** fio e detalhe ainda permitem aceitar com advertência sem batidas de pé. Comportamento anterior à peça, fora do recorte da gaveta. `app/chamados/services/fio.py:983–993`, `app/chamados/views.py:600–604`, `app/chamados/services/acoes_chamado.py:253–283`
- Aplicativo: a API de chamados recebe mensagens do colaborador, sem ato administrativo de aceite ou encerramento. `app/api/views.py:985–1001`

**5. GPS ausente** — Com batida de pé, conserva os dois atos de aceite e passa pela conferência do quadro. Sem batida, oferece responder. `app/chamados/tests/test_resolver_decide.py:626–633`, `app/chamados/services/fio.py:984–993`

**6. Compatibilidade** — Outros módulos conservam a assinatura anterior. A gaveta GPS antiga recebe “O caso de GPS mudou. Abra a gaveta de novo”, preservando o formulário na tela. `app/chamados/services/acoes_chamado.py:35–45`, `app/chamados/services/fio.py:987–988`, `app/templates/chamados/partials/_js_resolver_gaveta.html:184–187`

**7. Custo** — Duas consultas em lote para montar o quadro, uma de batidas e outra de alertas. A leitura comum não toma travas. O teste compara 3 e 33 batidas. `app/chamados/services/resolver_caso.py:418–425`, `app/chamados/services/acoes_chamado.py:351–358`, `app/chamados/tests/test_resolver_gaveta.py:71–90`

**8. Aval e tetos**

- A reavaliação automática permanece fora da peça fornecida. `app/ponto/signals.py:330–348`, `app/ponto/services/geofence.py:417–463`
- Contagem das linhas acrescentadas no diff fornecido, **163/165 de produto e 220/220 de teste**. Conferência independente pelo Git [nao verificado]. [nao verificado]
- **Fila 2:** postos homônimos e alertas históricos indisponíveis. `app/templates/chamados/partials/_resolver_pessoa.html:78`, `app/chamados/services/acoes_chamado.py:337–340`
- **Fila 3:** janela de versões misturadas durante a subida. `bin/deploy.sh:2–12`

Classificação conforme `CLAUDE.md:166–171`. Execução da suíte e dados de produção [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 21:36 · sessao fb55ddb4aa69 · - · - · origem=Ronald (tmux)

- Leis aplicáveis: contador e lista com a mesma origem, uma função para tela e ação, estado mais adiantado, botão somente quando pode agir, trava e indicador para ação lenta, ajuda de fonte única, sem diálogo nativo, SVG com `currentColor` e título. `app/docs/LEIS-UI.md:12-93,121-145`.
- HTMX herda atributos. O alvo explícito evita substituir a região errada da página. `app/templates/colaboradores/partials/_fase_12x36.html:1-3`.
- A folha padrão é compacta, com corpo de 14px, título de 16px e campos de 12px. A tela precisa dos tamanhos maiores aprovados no desenho. `app/static/css/hasner-ui.css:53-56,1386-1391`. Contraste numérico obrigatório [nao verificado].
- Ambas as cascas devem ser testadas. `app/core/tests/test_casca_telas_colab.py:13-61`. Usar Chromium HTTP local sobre as portas Django, largura 375 e arquivos multipart. `app/core/tests/navegador_com_portas.py:111-179`. O molde de foto usa `DataTransfer` e `File`. `app/core/tests/test_smoke_resolver_lista.py:665-668`.
- O smoke existente de Uniformes usa 1920 e 1366, valida botões, sequência de passos e ausência de corte. `app/colaboradores/tests/test_smoke_uniformes.py:69,88-150`. As evidências visuais devem ir a `logs/UNIFORMES/`. `app/docs/CORTES.md:3831`.
- Headless é prova parcial, inclusive quanto à política de conteúdo efetiva. `app/core/tests/test_smoke_chromium.py:23-37`. CSP de produção [nao verificado]. Exigência das duas cascas e verificação JS em `.claude/skills/front-ui/SKILL.md:14-17`.
- Testes que enumeram telas ou ícones: `app/api/tests/test_painel_do_app.py:29-44,90-126,146-159`; `app/core/tests/test_dashboard_badge.py:36-51,71-81`; `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37-56`; `app/core/tests/test_tela_do_colab_navegador.py:35-55`; `app/ponto/tests/test_envio_justificativa_unico.py:666-684,728-731`.
- Recusas antigas possuem motivo obrigatório gravado. A publicação para o colaborador precisa de identificação explícita da recusa posterior à fatia. `app/colaboradores/tests/test_uniformes.py:76-85`; `app/colaboradores/models.py:1204`.
- Orçamento estimado de telas [nao verificado]: dashboard +8, gaveta +7, template novo +90, JS +32. Total 137 de produto. Testes de navegador 70, enumeração de cascas 2 e contador PWA 15. Total 87 de testes. [nao verificado]
- Seis mutações propostas [nao verificado]: contador incorreto, acesso a pedido/foto alheios, Pedir duplicado, Recebi duplicado, falha de foto cancelando pedido, falha de aviso cancelando passo. Cada uma deve derrubar seu teste de comportamento correspondente. [nao verificado]

## 30/12 21:35 · sessao 092202248d76 · ACABAMENTO-DO-LAUDO-3012 · leitura · origem=Code

RESUMO: achado | proximo: fechar o pedido | onde: app/ponto/services/espelho.py:609,799

**1. Valores de `dispensada`**

- A grade grava o tipo da ausência parcial. O cartório grava o tipo da ausência aprovada ou `justificativa`. O leitor recupera a marca. `app/escala/utils.py:1379`; `app/ponto/services/cartorio.py:857,886,891`; `app/escala/services/leitor_celula.py:208`.
- Falta lançada: tipos aprovados cujo efeito é `DESCONTA`. Na semente, `falta`, `atraso`, `saida_antecipada`. `app/ponto/catalogo/ausencias.py:88–91`; `app/docs/LEIS.md:89`.
- Cobertura: `justificativa`, atestado, declaração, abono, férias, licenças, folgas, treinamento e demais dispensas abonadas ou suprimidas. `app/ponto/catalogo/ausencias.py:89–104`; `app/ponto/services/cartorio.py:886`.
- O catálogo é editável. Inclui historicamente folga, folga abonada e troca de plantão. Lista completa dos tipos vigentes em produção [nao verificado]. `app/ponto/catalogo/ausencias.py:239`; `app/ponto/precedencia.py:80–83`.

**2. Qual palavra vence**

- O crachá mostra a ausência atual, inclusive atestado ou troca de plantão. A palavra coerente para uma cobertura integral aprovada é **coberto**. `app/ponto/services/espelho.py:603,609,882`; `app/templates/ponto/espelho.html:206`.
- O juiz é `cobertura_ausencia_periodo`, para folha. `ausencia_explica_o_dia_inteiro` distingue a cobertura integral. `app/ponto/turnos.py:2733,2936,3001`.
- Ressalva decisiva: x_4 consulta a primeira ausência encontrada, sem filtrar aprovação nem usar o desempate do juiz. O verdadeiro selo desses dias está [nao verificado]. `x_4_como_se_mediu.txt:35–36`; `app/ponto/turnos.py:3001–3025`.

**3. Marco sem marca**

- O marco pendente tem `dispensada` ausente, `acesa=None`, `pendente=True` na ata. O leitor perde `pendente`. `app/ponto/services/cartorio.py:979–989`; `app/escala/services/leitor_celula.py:185–209`.
- Distinguir pelo juiz `marco_vencido`, respeitando a madrugada. `app/ponto/marcos.py:117–151`.
- Há cinco pessoa-dias sem marca na sonda. Ela não guarda data nem vencimento individual. Existência de marco passado vencido sem marca [nao verificado]. `x_3_medida.txt:6,22,37–39`; `x_4_como_se_mediu.txt:36`.

**4. Combinações consolidadas de x_3** — palavra esperada se a ausência indicada for a cobertura vencedora aprovada. Confirmação individual [nao verificado].

- 4/4 · falta · minutos · falta → **falta** (42). `x_3_medida.txt:1,11,25`
- 2/2 · falta · minutos · falta → **falta** (13). `x_3_medida.txt:2,23,28`
- 4/4 · atestado · inteiro · atestado → **coberto** (12). `x_3_medida.txt:3,17,26`
- 4/4 · falta · inteiro · atestado → **coberto** (11). `x_3_medida.txt:4,20,27`
- 1/4 · declaração · parcial · declaração → **coberto** (1). `x_3_medida.txt:5`
- 1/4 · None · sem ausência → nenhuma se pendente (3). `x_3_medida.txt:6,22,39`
- 2/2 · falta · inteiro · atestado → **coberto** (2). `x_3_medida.txt:7,33`
- 4/4 · atestado · minutos · falta → **falta** (3). `x_3_medida.txt:8,15,34`
- 2/2 · atestado · inteiro · atestado → **coberto** (11). `x_3_medida.txt:10,30`
- 4/4 · falta · inteiro · férias → **coberto** (6). `x_3_medida.txt:12`
- 4/4 · abono · inteiro · abono → **coberto** (6). `x_3_medida.txt:13`
- 4/4 · atestado · inteiro · abono → **coberto** (1). `x_3_medida.txt:14`
- 4/4 · atestado · inteiro · troca de plantão → **coberto** (1). `x_3_medida.txt:16`
- 4/4 · falta · inteiro · folga abonada → **coberto** (1). `x_3_medida.txt:18`
- 2/2 · abono · inteiro · abono → **coberto** (2). `x_3_medida.txt:19,32`
- 4/4 · folga · minutos · falta → **falta** (1). `x_3_medida.txt:21`
- 2/2 · troca de plantão · inteiro · troca → **coberto** (3). `x_3_medida.txt:29`
- 2/2 · troca de plantão · inteiro · atestado → **coberto** (1). `x_3_medida.txt:31`
- 1/4 · atestado · parcial · atestado → **coberto** (1). `x_3_medida.txt:35`
- 4/4 · falta · inteiro · troca de plantão → **coberto** (1). `x_3_medida.txt:36`
- 1/4 · None · inteiro · atestado → **coberto** (1). `x_3_medida.txt:37`
- 2/4 · None · sem ausência → nenhuma se pendente (1). `x_3_medida.txt:38`

**5. Cura única proposta**

- Transportar `dispensada` em `montar_realizado_grade`. Criar `palavra_do_marco` no montador do espelho, publicando `palavra_marco` pela cobertura aprovada atual, marca da célula e vencimento. `app/escala/utils.py:1207`; `app/ponto/services/espelho.py:609,712`.
- Os dois desenhos imprimem `hora_marco` quando `hora` é nula e a palavra pronta. `app/templates/ponto/espelho.html:158,254`.
- A reconstrução perde inclusive a célula inteira. Preservar também os marcos com hora nula. `app/ponto/services/espelho.py:792–799`.

**6. Demais leitores.** Contadores de faltantes leem `missing`, HE lê `delta`, calendário lê faltantes e batidas reais, PDF e API leem batidas reais. O campo adicional preserva esses contratos. `app/ponto/views.py:172`; `app/ponto/janela_he.py:267`; `app/colaboradores/services/calendario.py:637`; `app/relatorios/pdf_espelho.py:581`; `app/api/views.py:1470`.

**7. Teto estimado.** Produto: `app/escala/utils.py:1207` +1, `app/ponto/services/espelho.py:792` +12, `app/templates/ponto/espelho.html:158,254` +2. Teste: três arquivos abaixo, +45. Somado aos reservados, **60/150**. Contagem após implementação [nao verificado].

**8. RED e defeitos a plantar**

- +10 em `app/escala/tests/test_realizado_grade.py:8` — preservar marca, previsto, hora nula, delta e batida real.
- +19 em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:447` — conflitos nos dois sentidos, cobertura parcial, marco pendente, passado desconhecido e sobra sobreposta.
- +16 em `app/ponto/tests/test_impar_tela.py:58` — conferir calendário e cartão, nas duas cascas, com as três apresentações e ausência do literal None.
- Quatro defeitos: descartar `dispensada`, dar prioridade à marca antiga, chamar marco pendente de falta, apagar marco sem batida na reconstrução. `app/escala/utils.py:1207`; `app/ponto/services/espelho.py:609,799`; `app/ponto/services/cartorio.py:989`.

**Lei pendente:** se houver marco passado vencido sem marca nem decisão, autoriza mostrar somente a hora também? Falta exige decisão humana e cobertura exige prova. `app/docs/LEIS.md:89`; `app/ponto/services/cartorio.py:715`.

PERGUNTAS DE LEI: 1

## 30/12 21:35 · sessao 67004c4e1fbe · - · - · origem=Ronald (tmux)

- Pedir e Recebi devem usar a porta única, com identidade própria determinada no servidor, recorte por colaborador e as travas existentes. A central conserva o recorte de postos. `app/colaboradores/services/uniformes.py:30-114`.
- Peças, tamanhos e motivos vêm do cadastro. Os oito nomes semeados correspondem aos desenhos fornecidos. Excluir Primeira entrega da escolha pessoal. `app/colaboradores/models.py:1167-1185`, `app/colaboradores/migrations/0066_uniformes.py:8-14`.
- Moldes de seleção única, campos grandes, proteção contra duplo envio e indicador HTMX. `app/templates/chamados/partials/_formulario_pergunta.html:39-61`, `app/templates/chamados/partials/_script_formulario_pergunta.html:145-183`, `app/templates/colaboradores/uniformes/_pedir.html:9-21`.
- Atestado usa multipart e seletor de arquivo. Ponto, onboarding e triagem comprimem JPEG via canvas, mantendo dimensões originais. A redução efetiva de dimensões precisa ser acrescentada à nova página. `app/templates/ponto/submeter_ausencia.html:16`, `:52`, `app/templates/ponto/bater_ponto_v2.html:311-321`, `app/templates/core/onboarding.html:190-206`, `app/templates/ponto/triagem/apto.html:167-186`.
- Câmera por getUserMedia e fallback do sistema já têm molde. Funcionamento dentro da WebView 35 [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:263-305`.
- Foto opcional validada pelo conteúdo, JPG/PNG e limite indicado no aval. Serviço já identifica MIME e restaura posição do arquivo. Falha de storage deve preservar o pedido, registrar erro e informar a pessoa. `app/ponto/services/ausencia.py:893-925`, `:349-386`, `app/api/views.py:780-788`.
- Porta própria de foto por ID pode usar FileResponse e MIME identificado, com recorte próprio. Recusar pasta na porta geral antes da autorização staff. `app/ponto/views.py:2148-2172`, `app/core/media_protegida.py:7-17`.
- Gaveta recebe foto acessível, confirmação com autor/data depois da última entrega e texto ao lado do campo de recusa. `app/templates/colaboradores/uniformes/_gaveta.html:1-22`.
- Meus pedidos usa os três passos pelos carimbos existentes. Recebi é idempotente sob a trava do pedido, gravando confirmação sem repetir Entregue. `app/colaboradores/models.py:1181-1209`, `app/colaboradores/services/uniformes.py:81-114`.
- Censo de leitores/escritores enviado ao responsável, incluindo cadastros de portas e texto pessoal. `app/core/portas.py:94`, `:486-488`, `bin/sombra_regras_pessoais.py:111`.

## 30/12 21:35 · sessao e51f604594fb · - · - · origem=Ronald (tmux)

- `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:216-441` — conservar 9 pílulas, 5 atalhos e comparação das 15 propriedades. Na rota real, conservar 10 pílulas e 6 atalhos no HTML. SVGs passam de 6 a 7.
- `app/colaboradores/tests/o122_antes/painel_barra_bloco.html:22-26` e `app/colaboradores/tests/o122_antes/core/_barra_gestao.html:38` — retirar somente as medidas inline transferidas ao CSS. Recalibrar bytes em `test_o122_etapa0_barra_e_a_mesma.py:239-259`. Os dois retratos já carregam o CSS vivo.
- `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203-211` — substituir o defeito de padding por `min-height:27px` aplicado somente ao atalho testado. A comparação deve acusar a altura.
- `app/colaboradores/tests/test_uniformes.py:339-341` — procurar o item no último quadro, acrescentar prova do ícone, conservar número e cor.
- `app/colaboradores/tests/test_situacional_um_montador.py:254-288` — conservar as quatro contagens no contexto e na legenda, inclusive zero.
- `app/folha/tests/test_retrato_folha_smoke_chromium.py:84,167,451` — atualizar comentários da altura fixa. As provas de geometria, contagem e antitransbordo permanecem.
- `app/holerite/tests/test_selo_barra_drawer.py:312-315,355,563` — conservar 7 pílulas, 4 atalhos e SVGs.
- `app/holerite/tests/test_selo_sem_notificacao.py:285-304` — conservar contagens mínimas e tooltips.
- `app/folha/tests/test_smoke_gestao_folha.py:308-346,961-974` — preservar PDF de 30px e demais verificações.
- `app/folha/tests/test_retrato_raiox.py:352-360`, `test_retrato_pdf.py:276-284`, `test_o48_passo6_menu_abre_o_retrato.py:250-258`, `test_retrato_folha_legenda_na_barra.py:164-172` — conservar proteção das contagens contra classes indevidas.

Guarda proposta com `HTMLParser` e limpeza de comentários já existente em `app/core/tests/test_contract_template_bem_formado.py:35-92`. Conferir atributos da própria tag e o bloco `{% with est %}` do partial. Exceções pontuais para os textos de Contas e setores em `app/templates/core/config/contas_setores.html:20,45`.

Seis mutantes e orçamento enviados ao agente principal. A execução dos testes permanece [não verificado]. [nao verificado]

## 30/12 21:35 · sessao c2a5c2c884c3 · - · - · origem=Ronald (tmux)

**Ícone.** Os dois kernels usam `tela_do_app`, preservando a paridade e as chaves legadas. A PWA lê uma projeção compartilhada, mas mantém o próprio menu. Criar um contador de Uniformes com uma consulta `.filter(colaborador_id=colab.pk, estado='separado').count()`, isolando sua exceção com `registrar_engolido` e retorno zero. O índice parcial dos pedidos abertos já existe, e o desempenho efetivo em produção é [nao verificado]. `app/api/views_core.py:373`, `app/api/views.py:394`, `app/core/views.py:259`, `app/colaboradores/migrations/0066_uniformes.py:41`, `app/api/painel_do_app.py:84`.

App 34 ignora `painel`. App 35 aceita espelho, escala, confirmar, chamados, atestados, holerites, justificar, beneficios, ferias, avisos, gestao, historico, pessoas, mapa, relatorio, telefone e ajuda. `historico` está disponível e ainda não aparece no painel. `app/docs/CORTES.md:1913`, `app/api/tests/test_painel_do_app.py:43`, `app/api/painel_do_app.py:41`.

**Aviso.** FCM recebe colaborador, título, corpo, tipo, data e TTL. Retorna `ok`, `motivo`, `token_invalido`, `nao_envio_comprovado` e eventualmente `message_id`. WebPush recebe colaborador, título, corpo e URL, retornando `ok` e `motivo`. Ambos fazem chamadas de rede síncronas, sem timeout explícito na cópia. A duração máxima é [nao verificado]. `app/chamados/fcm_utils.py:49`, `app/ponto/webpush.py:24`.

O holerite tenta FCM primeiro e, em toda resposta sem sucesso, tenta WebPush. Se ambos falham, preserva o motivo FCM quando disponível. Enviar pelo mesmo padrão, com URL no `data` do FCM e no argumento `url` do WebPush. `app/holerite/servicos.py:38`, `app/chamados/views_cobrar.py:109`.

Usar `on_commit` para lançar um processo separado com o schema e ID do passo, conforme molde existente. Registrar falha de lançamento, exceção e resultado negativo, inclusive ausência dos dois canais. O WebPush mantém a URL na notificação, mas o toque dá foco a uma janela existente ou abre `/`. Comportamento nativo é [nao verificado]. `app/folha/porta_export.py:1471`, `app/folha/porta_export.py:1490`, `app/core/observ.py:73`, `app/static/sw.js:89`, `app/docs/CORTES.md:2010`.

Estimativa de servidor nesta parte de 68 linhas de produto e 60 de testes, mais aproximadamente 12 linhas de teste PWA, [nao verificado]. [nao verificado]

## 30/12 21:35 · sessao 47a6deb8c47c · - · - · origem=Ronald (tmux)

Censo concluído, referências enviadas ao agente principal. Entram também Uniformes (lista e histórico), Vínculos e o Dashboard que hospeda o Painel Situacional. O catálogo de peças é gaveta sem essas classes. As duas cascas usam `hasner-ponto.css` com versionamento por manifesto. O ACABAMENTO não toca as linhas previstas para as medidas.

## 30/12 21:34 · sessao 4a7da62b65b4 · - · - · origem=Ronald (tmux)

- Foto validada por `tipo_real_documento`, aceitando JPG/PNG por conteúdo e até 8 MiB. Guardar em pasta exclusiva com UUID e extensão detectada, por `FileField`. A porta própria recebe apenas o ID do pedido e confere dono ou direito e recorte da central. A porta geral recusa a pasta antes do bypass de staff. `app/ponto/services/ausencia.py:886-914`, `app/core/media_protegida.py:9-17`, `app/colaboradores/views_uniformes.py:106-112`.
- Declarar `/uniformes/foto/<int:pk>/` ou a rota de foto antes da rota genérica de ação. `app/colaboradores/urls.py:14-15`.
- Foto gravada depois do pedido, em operação separada. Limpar somente arquivo recém-criado se a escrita falhar. `app/ponto/services/ausencia.py:349-387`.
- Caddy serve mídia pelo X-Accel e tem caminho direto restrito a `/plano/*`. Sombra usa tmpfs, cópias excluem mídia, retenção preserva mídia e backup encontrado copia só banco. `Caddyfile:11-18,34-37`, `bin/sombra.sh:180-189`, `bin/isolamento.sh:29-30`, `bin/retencao_disco.py:35-36`, `scripts/backup_tenant.sh:10`. Backup físico e montagem em produção [nao verificado].
- Registrar foto em `MARCADOR`, mantendo motivo em `TEXTO`. `bin/sombra_regras_pessoais.py:75-88,111`. Inventário e selos automáticos `bin/inventario_pessoal_dos_modelos.py:52-92`, `bin/sombra_mascara_pessoal.py:22-26`, `bin/sombra_selo_pessoal.py:23-48`.
- Porta única dos três modelos mantém registro atual. `app/core/portas.py:94,486-488`, `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52-55,92-96`. Juiz de dias úteis permanece. `app/core/juizes.py:772`.
- Novos POST aparecem no censo automático. Acrescentar prova de clique e trilha, regenerar MAPA e ARQUITETURA. `app/core/portas_da_tela.py:130-153`, `app/core/management/commands/gerar_diagrama.py:841-844,911-934`, `app/core/tests/test_selo_diagrama_do_codigo.py:305-313`.
- Obra de arquivos concorrente prevista no `app/docs/CORTES.md:3750`, item 2. Reconciliar mudanças na porta de mídia.
- Orçamento isolado da foto estimado em 40–60 linhas de produto e 55–75 de teste [nao verificado]. [nao verificado]

_8973 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
