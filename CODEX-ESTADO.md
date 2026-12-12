# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 07:53** · publicado em **12/12/2026 07:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 07:53 · sessao b758d63f7418 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Corrigi o filtro do JV3 para `celula_id=cel.pk`, o campo inteiro declarado no modelo. O filtro inválido entrou na c81, e as asserções foram preservadas. [Teste](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:168) · [Modelo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/escala/models.py:1872) [nao verificado]

Só corrigir o filtro exporia a falha da asserção final. Por leitura, a pauta de cadastro exigia uma assinatura de TI que faltava na fixture, e a recusa revertia o carimbo. Cadastrei `sistema` no setor de TI da fixture para que o teste percorra a porta real. A cura ficou restrita ao teste, sem mutante de produção. [Fixture](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:126) · [Consumidor](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/reconciliador.py:1868) [nao verificado]

O censo lista os sítios examinados e encontrou apenas esse filtro inválido. O recorte c82 e o RED por asserção ficam para execução pelo Code [nao verificado]. [Relato e mensagem de commit](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:1) [nao verificado]

## 12/12 07:49 · sessao ad6f7c9403ac · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver ao chat as 5 divergencias antes da proxima volta do construtor | onde: x_avais.txt:4

# TOLERANCIA-SEM-LEITOR — CONFERE-RESPOSTAS-1112-0105

**Cinco divergências. Dos 13 achados anteriores, nove estão resolvidos pelo aval e quatro seguem abertos.** Uma divergência adicional é de referência à L-031. `x_avais.txt:1–7` · `x_confere_noite_r.md:8–13,33–37,43–44`

A conferência distingue a decisão normativa do aval da implementação na c10. A cópia está no diretório do hash informado, sem metadados Git para certificar sua identidade. A c10 é examinada pelo laudo anexado. Identidade Git, brief integral, árvore integrada, banco, logs e produção [nao verificado]. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3,52`

## 1. Divergências

### DIVERGENCIA 01 — referência ao adiamento da flag

- **Aval:** “a leitura da flag SEGUE ADIADA ate virar cadastro com trilha (LEIS.md:195, L-031 PELA-METADE)”. `x_avais.txt:2`
- **Lei citada:** “o cadastro TipoEscala.intervalo_indenizavel decidir; False = sem indenizacao”. A linha 195 registra a dívida. `x_leis_vivo.md:195`
- **Texto que efetivamente determina o adiamento:** “leitura da flag adiada ate virar cadastro com trilha”. `x_leis_vivo.md:79`

A decisão de adiar **CONFERE** com a L-031 vigente. A referência literal `:195` não contém a determinação atribuída a ela. O comentário do motor confirma o adiamento. `app/ponto/motor_calculo_v2.py:925–930`

### DIVERGENCIA 02 — corte 529 e condição do DIFF

- **Aval:** “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. `x_avais.txt:4`
- **Corte 529:** “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. `x_cortes_obra.txt:529` · `app/docs/CORTES.md:529`
- **Sequência nova:** “verificador sem bloqueio -> DIFF sombra comp 11 por empresa (2, 3, 4) -> opus final”. `x_avais.txt:7`

O aval mais novo distingue diferenças explicadas e inexplicadas. Pela hierarquia, essa decisão posterior prevalece. Entretanto, o corte 529 citado não contém essa distinção e exige medição **antes de curar**. O aval não esclarece se essa medição anterior permanece cumulativa com o DIFF posterior ao verificador. `x_avais.txt:1,4,7` · `app/docs/BACKLOG.md:798`

O exemplo semanal do dossiê movimenta **0 → 15 min de HE50**. A cópia aplica `10 × 5 = 50` minutos de tolerância semanal nesse cenário. `x_dossie.md:9–13` · `app/ponto/motor_calculo_v2.py:3462–3472`

### DIVERGENCIA 03 — garantia do universo mensal/TXT

- **Aval:** “dia sem julgamento nunca tira o colab do mensal nem do TXT; vira ‘nao sei’ e a porta do export barra com a lista”. `x_avais.txt:2–3`
- **Código:** `propagar_falha=False` e, diante da exceção por colaborador, `continue`. `app/ponto/services/fechamento.py:627–632,1529–1537`
- **Consumidor:** a view recebe somente `.values()` do recálculo e entrega esses mesmos objetos à classificação e à montagem do TXT. `app/folha/views.py:181–188,234–237`

O laudo da c10 confirma que a porta não consome `pendencias_apuracao`. A trava existente de HE consulta outra pendência, condicionada a cadastro e limite. O aval retirou a referência antiga à linha da view, mas a garantia continua sem correspondência no caminho examinado. `x_verif_c10_r.md:42–43` · `app/folha/porta_export.py:556,717–727,781–788`

Quantidade de colaboradores efetivamente omitidos em produção [nao verificado].

### DIVERGENCIA 04 — pendência parcial na mesma rubrica

- **Aval:** “dia sem julgamento [...] vira ‘nao sei’” e “ausencia = ‘nao sei’, nunca 0”. `x_avais.txt:2,4`
- **L-095:** “todo leitor le; ninguem recalcula”. `x_leis_vivo.md:115`
- **Laudo c10:** dois períodos no mesmo dia, **30 min de HE50 decididos**, outro período pendente, **0,5 h gravada** e `extras_50=None` no leitor. `x_verif_c10_r.md:11`

O aval trata o dia sem julgamento. Não explicita o alcance do “não sei” quando parte da mesma rubrica já foi decidida. O caso documentado continua contrariando a leitura do valor lavrado pela L-095 e a autoridade única da L-002. `x_leis_vivo.md:60,115` · `app/ponto/services/dia_pago.py:947–963`

### DIVERGENCIA 05 — endereço do diagnóstico no BACKLOG vivo

- **BACKLOG:** os dois campos não chegam ao cálculo, “declarado em `chamados/services/validacao.py:610`”. `x_backlog_linha.txt:1`
- **Código na linha citada:** `perg.fechar_por_admin(autor)`. `app/chamados/services/validacao.py:610`
- **Declaração localizada:** o comentário sobre a tolerância de marcação está em `app/chamados/services/validacao.py:1240–1242`. A declaração dos **dois campos** em `SEM_EFEITO_NO_CALCULO` está em `app/core/regua_cct.py:72–76`.

O diagnóstico da falta de leitor confere. O endereço permanece incorreto e o aval novo não o aborda. `x_avais.txt:4` · `app/docs/BACKLOG.md:1834`

## 2. Conferência dos demais itens do aval

| Item | Veredito e fundamento |
|---|---|
| Hierarquia e substituições | **CONFERE.** O 0105 substitui integralmente os três avais nomeados e preserva os quatro invariantes do 2130. A leitura do escopo é literal pela L-004. O texto integral original do 2130 [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:62` |
| Invariante (a), juiz único | **CONFERE.** O comando de um alinhamento pelo turno julgado preserva a distinção entre o juiz do turno, `_match_marcos` e `MotorBase.aplicar_tolerancia`. A segunda seleção medida na c10 continua sendo defeito de implementação. `x_avais.txt:4` · `x_leis_vivo.md:60,69,97` · `app/core/juizes.py:216–225` · `app/escala/utils.py:617–626` · `x_verif_c10_r.md:14` |
| Invariante (b), dia julgado | **CONFERE.** “sem mapa = ‘nao sei’” está de acordo com a L-085. A cópia ainda usa `_ent.date()` e `entrada_local.date()` como substitutos. A lavratura também conserva uma conversão civil na falta do mapa. `x_avais.txt:4` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1052–1054,2660–2663` · `app/ponto/services/dia_pago.py:126–132` |
| Invariante (b), ausência | **CONFERE** para ausência de julgamento. Continuam expressamente distintos o previsto zero decidido da L-093, o realizado zero declarado da L-103 e a tela sem número da L-102. A cópia ainda reúne ausência de vínculo, folga e template incompleto em zero. `x_avais.txt:4` · `x_leis_vivo.md:75,113,130–131` · `app/escala/utils.py:2417–2432` · `x_verif_c10_r.md:15–17` |
| Invariante (c), flag | **CONFERE** quanto ao mérito. A L-031 complemento determina indenização da batida a menor “qualquer que seja `TipoEscala.intervalo_indenizavel`”. A leitura da flag permanece adiada. Ressalva da divergência 01. `x_avais.txt:2,4` · `x_leis_vivo.md:79–80` |
| Invariante (c), tolerância | **CONFERE.** Os dois campos existem, com valores 5/10. O contrato preserva o piso legal quando falta valor, exclui tolerância por turno e mantém separadas as tolerâncias de classe A/B e intrajornada. `app/core/models.py:59–62` · `app/core/regua_cct.py:39–46` · `app/docs/PROMPTS.md:3635` · `x_cortes_obra.txt:529` |
| Invariante (c), C9 e escritor | **CONFERE** como direção de construção. `MotorBase.calcular_mes` existe, obtém os turnos do juiz e publica o mapa da jornada. `PeriodoCalculo` não declara `c9`, coerentemente com “sem campo novo”. A implementação específica do C9 com escritor único na integração [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:65` · `app/docs/PROMPTS.md:3658,3667` · `app/ponto/motor_calculo_v2.py:208–266,2518,2599–2602,2744,3011` |
| Invariante (d), DIFF | **DIVERGENCIA 02** quanto à atribuição ao corte 529 e à sequência de medição. O DIFF como medida de impacto confere com a L-114. `x_avais.txt:4,7` · `x_leis_vivo.md:156` · `app/docs/CORTES.md:529` |
| Célula soberana | **CONFERE.** O aval não autoriza reescrever DNA nem criar marcos. Há leitor das pausas do dia pelo DNA congelado e leitor dos overrides do cadastro. `x_avais.txt:2,4` · `x_leis_vivo.md:71,121` · `app/escala/models.py:281–308,1177–1200` |
| Escritor único de intervalo | **CONFERE.** INTERVALO recebe a autoria exclusiva. O teto de HE acionado pela pausa suprimida, introduzido na TOLERANCIA c10, permanece bloqueio documentado de implementação. `x_avais.txt:2–3` · `x_leis_vivo.md:65,82` · `x_verif_c10_r.md:13,31` |
| Regra (d), furo exclusivo de intervalo | **CONFERE.** A L-033 garante dia pagável com E/S batidas e pergunta aberta sem bloqueio. A porta exige que somente a pausa esteja faltando. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1274–1281,1295–1299` |
| Pergunta do miolo | **CONFERE** quanto à manutenção da pergunta. O corte existente prevê uma pergunta pelo sinal da célula e excepciona a pausa deslizante. A política indenizatória anterior cede à decisão posterior do 0105 no não batido. `app/docs/CORTES.md:424` · `x_avais.txt:1–2` · `x_leis_vivo.md:79,82–83` |
| Piso do par curto | **CONFERE** quanto à manutenção do filtro. O piso executável é **15 min**. O par S01:00/E01:02 não alcança esse piso. Resultado integrado de 60 min [nao verificado]. `x_avais.txt:2` · `app/ponto/turnos.py:478–482,488–493,525–529` |
| GUARDA_COMPETENCIA | **CONFERE.** A linha vigente é 09/2026. A entrada de 10 foi retirada. O laudo declara a guarda e seus guardas intactos na c10. `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53,747–779` · `x_verif_c10_r.md:50` |
| DINHEIRO e ESPELHO-ONLINE | **CONFERE.** O corte de 03/12 dispensa DIFF antecipado como trava de apply, prevê lista ao DP no ato e dispensa TXT de reposição fora da guarda. `--motivo-exportada` existe e é repassado ao serviço. A guarda conserva a exceção própria. `x_avais.txt:5` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| Pronto em cada uma | **CONFERE** como sequência de conferência, preservados o certificado pela bateria, os REDs com mutantes, a suíte verde e o opus final. O contrato da obra especifica DIFF de 8069 e HE. A sequência não declara dispensa dessas condições. `x_avais.txt:7` · `x_leis_vivo.md:138,149,156` · `app/docs/PROMPTS.md:3635` · `CLAUDE.md:154–161` |
| Parada e fila | **CONFERE.** A divergência estaciona somente a obra atingida. A fila continua. `x_avais.txt:7` · `x_leis_vivo.md:140` · `CLAUDE.md:168,174–177` |

## 3. Destino dos 13 achados da conferência anterior

| Nº | Situação | Confronto |
|---|---|---|
| 01 | **RESOLVIDO** | “flag so no nao batido”. O complemento prevalece sobre a redação anterior do 2130. `x_confere_noite_r.md:8` · `x_avais.txt:4` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO** | “a leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. O campo nasce `False` e o juiz repassa o booleano. A identificação de defaults antigos deixa de ser condição desta obra. Ressalva da nova divergência de referência. `x_confere_noite_r.md:33` · `x_avais.txt:2` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` |
| 03 | **RESOLVIDO** | “um alinhamento so, pelo juiz do turno”. A duplicidade da c10 fica expressamente vedada. `x_confere_noite_r.md:9` · `x_avais.txt:4` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO** | “sem data civil (sem mapa = ‘nao sei’)”. Abrange a atribuição do dia nas consultas ainda apontadas pelo laudo. `x_confere_noite_r.md:10` · `x_avais.txt:4` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO** | “ausencia = ‘nao sei’, nunca 0”. Os casos de **20 min de HE50 sem causa** e **HE50 zero sem causa** ficam identificados como inconformidades da c10. `x_confere_noite_r.md:11` · `x_avais.txt:4` · `x_verif_c10_r.md:15–17` |
| 06 | **RESOLVIDO** | “sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes”. Sai a exigência ambígua de `PeriodoCalculo.c9`. `x_confere_noite_r.md:12` · `x_avais.txt:4` · `app/ponto/motor_calculo_v2.py:208–266,2518` |
| 07 | **SEGUE ABERTO** | O critério posterior está expresso, mas o corte citado exige parada com diferença positiva e medição anterior à cura. Divergência 02. `x_confere_noite_r.md:13` · `x_avais.txt:4,7` · `x_cortes_obra.txt:529` |
| 08 | **RESOLVIDO** | “INTERVALO (escritor unico de intervalo no comboio)”. A autoria está definida. Retirada efetiva do teto introduzido na TOLERANCIA c10 [nao verificado]. `x_confere_noite_r.md:34` · `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| 09 | **SEGUE ABERTO** | “Universo do TXT pela regra (d), sem citar linha” elimina o endereço anterior. Persiste a possibilidade de omissão pelo recálculo e falta a ligação da lista ao export. Divergência 03. `x_confere_noite_r.md:35` · `x_avais.txt:2–3` · `x_verif_c10_r.md:43` |
| 10 | **RESOLVIDO** | “dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra”. A exceção está expressa. `x_confere_noite_r.md:36` · `x_avais.txt:2` · `x_leis_vivo.md:83` |
| 11 | **SEGUE ABERTO** | O aval não individualiza a pendência parcial da mesma rubrica. Permanecem os **30 min decididos** ocultados pelo leitor da c10. Divergência 04. `x_confere_noite_r.md:37` · `x_verif_c10_r.md:11` · `x_leis_vivo.md:115` |
| 12 | **RESOLVIDO** | “LEIS.md vivo > dossie/BACKLOG”. A L-093 limita os descontos do caso misto a **480 − 476 = 4 min**. A exigência de **8 min de atraso final** do dossiê cede. A L-093 não determina, isoladamente, a HE50. `x_confere_noite_r.md:43` · `x_avais.txt:1` · `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `app/ponto/motor_calculo_v2.py:1334–1344,3477–3480` |
| 13 | **SEGUE ABERTO** | Permanece a atribuição a `validacao.py:610`, onde o código fecha uma pergunta. Divergência 05. `x_confere_noite_r.md:44` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610,1240–1242` |

## 4. Fecho

**PAREI somente nesta obra, para devolução das cinco divergências ao chat.** O último verificador anexado registra três bloqueios da c10. A aprovação da próxima volta, a suíte com ORM, a integração, o DIFF sombra da competência 11 por empresa e o opus final permanecem [nao verificado]. `x_avais.txt:7` · `x_backlog_linha.txt:1` · `x_verif_c10_r.md:1–3,52` [nao verificado]

## 12/12 07:45 · sessao 8273b6a9c2a6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 11 | proximo: devolver ao chat antes da próxima volta do construtor | onde: x_avais.txt:1

**Conferência somente leitura.** A cópia local não tem metadados Git disponíveis, então sua identidade com o hash informado fica [nao verificado]. Não criei o `r.md`, conforme a regra de não criar arquivos; abaixo está o conteúdo do relatório. Referências aos anexos fornecidos apontam para o texto raspado, não para arquivos locais.

## Aval item a item

1. **CONFERE — hierarquia.** O aval declara `LEIS.md vivo > dossie/BACKLOG` e `corte mais novo > mais velho`. Isso corresponde à hierarquia informada e é compatível com a instrução de que divergências resolvidas pela hierarquia podem conferir. `x_avais.txt:1`

2. **DIVERGENCIA — pausa batida a menor e L-031.** O aval diz “devido = o cadastrado” e, em seguida, “cura o max(cadastro, piso)”. O texto vivo fornecido para L-031 complemento define o devido pelo cadastro; o aval não explica como aplicar o máximo quando cadastro e piso diferem. A relação entre essas duas instruções fica sem resolução explícita. `x_avais.txt:1` · `x_leis_vivo.md:80`

3. **CONFERE — referência L-031 em `LEIS.md:80`.** No LEIS vivo fornecido, a linha 80 existe e contém o complemento para intervalo batido a menor. O código local disponível documenta uso de `max(cadastro, piso)` em outro ponto, mas isso não comprova que a lei tenha esse texto nem substitui a referência ao LEIS vivo fornecido. `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/motor_calculo_v2.py:2051–2056`

4. **CONFERE — não batido, L-031 e L-032.** O aval mantém a leitura da flag adiada até cadastro com trilha e atribui ao não batido o pré-assinalado da L-032. Isso corresponde ao estado descrito para L-031 e ao texto da L-032 no LEIS vivo fornecido. No código, o motor ainda declara que não lê `intervalo_indenizavel`; o juiz apenas repassa a flag. `x_avais.txt:1` · `x_leis_vivo.md:79–80` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/juiz_batida.py:425–430`

5. **DIVERGENCIA — item (c), SDF.** O aval autoriza a lista SDF da competência 11 a usar o nome da escala para a homologação, mas diz que o motor só age pelo cadastro. O L-031 (SDF) fornecido exige cadastro com nome e leitor, e não reconhecimento por nome de texto. O aval não distingue como a lista pode usar o nome sem introduzir esse critério no julgamento da homologação. `x_avais.txt:1` · `x_leis_vivo.md:81`

6. **CONFERE — item (d), furo só de intervalo.** O aval diz que, com E/S batidas e furo somente de intervalo, o dia é pagável e não barra. Isso corresponde ao texto de L-033 fornecido. O código local contém isenção de retenção para furo somente de pausa. `x_avais.txt:1` · `x_leis_vivo.md:83` · `app/folha/export.py:1274–1281` · `app/folha/export.py:1284–1299`

7. **DIVERGENCIA — invariante (d) e corte 529.** O aval manda seguir a regra (d) para o universo do TXT, mas não dá o critério numérico que encerra a diferença do DIFF. O corte 529 fornecido diz “diferença > 0 = PAREI com número”; a regra do aval “diferença explicada por lei escrita segue com a lista” não esclarece se essa condição do corte foi alterada ou como se comparam os resultados. `x_avais.txt:1` · `x_cortes_obra.txt:529`

8. **DIVERGENCIA — uma seleção pelo juiz do turno.** O aval pede “um alinhamento só, pelo juiz do turno”. O laudo anterior reporta duas seleções em Comercial e alinhamento por posição em `variacoes_do_turno`; o aval não identifica a função ou a rota que elimina esses casos. A declaração de intenção não confirma que o código atende ao critério. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:14,50`

9. **DIVERGENCIA — nenhuma data civil como fallback.** O aval proíbe fallback por data civil, mas o código local ainda usa `entrada_local.date()` ao preencher `data_jornada` quando o mapa do juiz não tem a entrada. A consulta avulsa também retorna `_ent.date()` sem mapa. `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:1052–1054` · `app/ponto/motor_calculo_v2.py:2660–2663`

10. **DIVERGENCIA — ausência vira “não sei”.** O aval determina “sem julgamento nunca tira o colab do mensal nem do TXT”. O código de exportação recebe os fechamentos devolvidos pelo recálculo e monta o TXT a partir dessa mesma lista; o laudo anterior relata que exceção pode retirar o colaborador dessa lista. Assim, o texto do aval não confere com o caminho de código descrito. `x_avais.txt:1` · `x_verif_c10_r.md:1` · `app/folha/views.py:181–188,231–237` · `app/ponto/services/fechamento.py:627–632`

11. **DIVERGENCIA — “não sei” e dinheiro já decidido.** O aval define o caso do dia sem julgamento, mas não diz como a leitura diária deve conservar a parcela decidida de outro período na mesma rubrica quando um período tem pendência. O achado anterior reporta 0,5 h gravada e leitura `extras_50=None`; esse caso não é resolvido pelo trecho do aval citado. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:1`

12. **DIVERGENCIA — escritor único `MotorBase.calcular_mes`.** O aval diz que C9 é lido do juiz do turno e nomeia `MotorBase.calcular_mes` como escritor único, mas não esclarece se C9 é um campo novo ou uma decisão existente. `PeriodoCalculo` não declara campo C9 no código local. Fica uma decisão de integração para o construtor. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `app/ponto/motor_calculo_v2.py:208–266`

13. **DIVERGENCIA — conflito entre L-093, corte 529 e caso misto.** O dossiê pede resultado final de 8 min de atraso e 4 min de HE50 no caso misto; L-093 limita a soma dos descontos a previsto menos trabalhado, e o corte 529 estabelece a regra de 5/10 por marca e por dia. O aval não decide expressamente qual resultado prevalece para esse caso. `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_avais.txt:1`

14. **DIVERGENCIA — endereço do diagnóstico no BACKLOG.** O backlog fornecido atribui a falta de leitor a `chamados/services/validacao.py:610`; o código local e o achado anterior situam ali outro comando, enquanto a referência à tolerância está em outras linhas. O aval não corrige nem resolve esse endereço. `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240–1242`

15. **CONFERE — guarda de competência e dinheiro, quanto ao texto do aval.** O aval mantém 09 sob guarda e manda usar o caminho genérico para exportada fora da guarda, com aviso ao DP. A lei fornecida distingue a guarda de competência e o tratamento fora dela. A execução real e qualquer DIFF de produção ficam [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:1541–1549`

16. **CONFERE — instrumento do oráculo fora do pacote.** O aval classifica o oráculo como instrumento, com pouso próprio após o comboio, em linha com L-105. Se a implementação ou o pouso ocorreu fica [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:149` [nao verificado]

17. **CONFERE — “Pronto em cada uma”.** A sequência declarada é verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4, e opus final. É uma ordem explícita no aval. A execução dessas etapas fica [nao verificado]. `x_avais.txt:1`

## Achados da conferência anterior

- **Achado 01 — SEGUE ABERTO.** A regra nova limita a flag ao não batido, mas não resolve a discrepância identificada entre o invariante do 2130 (“só pela flag”) e o tratamento de pausa batida a menor; há ainda a divergência entre “devido cadastrado” e “max(cadastro, piso)”. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:80`
- **Achado 02 — RESOLVIDO pelo aval.** O aval manda adiar a leitura da flag até cadastro com trilha e descarta o “True indeniza” do 0015. A existência de trilha no estoque antigo segue [nao verificado]. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:79`
- **Achado 03 — SEGUE ABERTO.** “Um alinhamento só” é a regra escrita, mas o laudo anterior registra duas seleções no Comercial e seleção por posição. O aval não demonstra a correção dessas rotas no código. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:14,50`
- **Achado 04 — SEGUE ABERTO.** O aval proíbe data civil como fallback, mas a cópia ainda usa `entrada_local.date()` e `_ent.date()` nesses caminhos. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:1052–1054` · `app/ponto/motor_calculo_v2.py:2660–2663`
- **Achado 05 — SEGUE ABERTO.** O aval exige “não sei”, porém o código local mantém inicialização em zero para a pausa e a conversão da ausência de previsto em zero reportada no laudo anterior. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:1` · `app/ponto/motor_calculo_v2.py:1479–1507`
- **Achado 06 — SEGUE ABERTO.** O aval nomeia um escritor para C9, mas não define se C9 precisa de campo; a classe local não o declara. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:208–266`
- **Achado 07 — SEGUE ABERTO.** O aval não define como conciliar a regra do DIFF com a parada numérica do corte 529. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_cortes_obra.txt:529`
- **Achado 08 — RESOLVIDO pelo aval.** O aval devolve os casos de intervalo à base e os retira dos testes desta obra. `x_confere_noite_r.md:1` · `x_avais.txt:1` [nao verificado]
- **Achado 09 — SEGUE ABERTO no código.** O aval estabelece que o TXT segue a regra (d) e que ausência não tira o colaborador. O fluxo local ainda passa ao classificador e à montagem somente os objetos devolvidos pelo recálculo; a garantia de lista de pendências não aparece nessas chamadas. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/folha/views.py:181–188,231–237`
- **Achado 10 — RESOLVIDO pelo aval.** O aval explicita que, com E/S batidas e furo somente de intervalo, o dia é pagável e não barra, como L-033. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:83`
- **Achado 11 — SEGUE ABERTO.** “Não sei” no dia não define como preservar no leitor a parcela já decidida de outro período da mesma rubrica, o conflito específico relatado no laudo. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:1`
- **Achado 12 — SEGUE ABERTO.** O aval não arbitra o resultado misto de 8 min de atraso frente ao teto da L-093 e ao corte 529. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529`
- **Achado 13 — SEGUE ABERTO.** O aval não corrige a referência incorreta de linha no BACKLOG. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_backlog_linha.txt:1`

**Resultado:** 7 achados anteriores seguem abertos (03, 04, 05, 06, 07, 09, 11, 12 e 13: são 9); há divergências no texto ou na compatibilidade com o código nos itens 2, 5 e 7–14. A quantidade indicada na primeira linha é **11 achados não resolvidos**: 9 anteriores em aberto e 2 divergências adicionais do item a item que não estavam resolvidas pelo aval. Os pontos sobre execução, dados de produção, identidade Git e integração final permanecem [nao verificado].

## 12/12 07:43 · sessao f02fae884623 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_cortes_obra.txt:529

**DIVERGENCIA 1 — momento do DIFF.** O corte 529 manda, para `aplicar_tolerancia`, “antes de curar” fazer DIFF na sombra da competência 11; o aval ordena “verificador sem bloqueio → DIFF sombra comp 11 por empresa → opus final”. Como o verificador examina a obra construída, a ordem do aval coloca esse DIFF depois da cura, enquanto o corte o coloca antes. A frase posterior sobre diferença explicada por lei resolve o critério de parada do DIFF, mas não diz que substitui a exigência anterior quanto ao momento. `x_cortes_obra.txt:529` · `x_avais.txt:8` · `x_avais.txt:11`

**DIVERGENCIA 2 — caso misto e L-093.** O dossiê exige resultado final de **8 min de atraso e 4 min de HE50** para previsto 480 e trabalhado 476; a L-093 limita atraso mais saída antecipada ao déficit, aqui **4 min**. O aval declara que o LEIS vivo prevalece sobre o dossiê, mas não trata desse caso nem retira expressamente o resultado de 8 do contrato; o corte 529 citado pelo dossiê estabelece 5/10 e não contém essa exceção à L-093. A hierarquia identifica qual texto prevalece, mas o RED conflitante continua no contrato entregue ao construtor. `x_dossie.md:30` · `x_dossie.md:37` · `x_dossie.md:53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_avais.txt:1`

**DIVERGENCIA 3 — dinheiro decidido ocultado.** O aval exige “não sei” para dia sem julgamento; a L-095 exige que todo leitor leia o dinheiro lavrado. O laudo c10 registra, no mesmo dia e rubrica, **0,5 h de HE50 gravada** e `extras_50=None` no leitor, porque a pendência de outro período ocultou a parcela decidida. O aval não esclarece esse caso nem há prova de que a c10 o tenha corrigido. `x_avais.txt:4` · `x_avais.txt:8` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11`

**DIVERGENCIA 4 — endereço do diagnóstico.** O BACKLOG atribui a declaração de falta de leitor a `chamados/services/validacao.py:610`; nessa linha da cópia há `perg.fechar_por_admin(autor)`. A declaração sobre a tolerância de marcação está em `validacao.py:1240`, e a lista dos dois campos sem efeito está em `regua_cct.py:74`. O aval não corrige o endereço. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74`

## Conferência do aval

- **CONFERE — hierarquia e escopo.** O aval declara LEIS vivo acima de dossiê/BACKLOG e corte mais novo acima de mais velho. Assim, a previsão do dossiê de zero para pausa batida a menor cede à L-031 complemento: devido cadastrado menos batido, sem tolerância, qualquer que seja a flag. A leitura direta da CCT e do brief integral está [nao verificado]. `x_avais.txt:1` · `x_avais.txt:2` · `x_leis_vivo.md:80`

- **CONFERE — flag, não batido e pergunta.** A L-031 diz que a leitura da flag foi adiada até cadastro com trilha; a L-032 manda descontar o intervalo cadastrado; a L-033 mantém pagável o dia com entrada e saída batidas e somente furo de intervalo, com a pergunta aberta. O aval reproduz essas decisões e retira o “True indeniza” do texto substituído. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83`

- **CONFERE — SDF e par curto.** A L-031 SDF exige reconhecimento por cadastro da escala, nunca pelo nome textual, e prevê zero de indenização para SDF reconhecido; o aval reserva o nome à lista de homologação. O piso do par curto consta do pareador da cópia. A lista real e o cadastro SDF de produção estão [nao verificado]. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:81` · `app/ponto/turnos.py:478` · `app/ponto/turnos.py:527`

- **CONFERE — invariantes de juiz e dia.** Um alinhamento pelo juiz do turno, ausência de fallback civil e “não sei” sem resposta são compatíveis com a autoridade única e o dia de início. A cópia ainda contém fallback civil; o laudo aponta duas seleções e defaults sem causa na c10. O aval define o resultado exigido, mas a correção na próxima árvore está [nao verificado]. O texto integral original do 2130, além dos trechos reproduzidos na conferência anterior, está [nao verificado]. `x_avais.txt:8` · `x_leis_vivo.md:60` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:14`

- **CONFERE — C9 e escritor.** O aval esclarece que não pede campo novo: C9 vem do juiz do turno e o escritor indicado é `MotorBase.calcular_mes`. A classe `PeriodoCalculo` da cópia não declara `c9`; a existência do método indicado e a direção de ler o C9 do juiz conferem. A integração e a unicidade efetiva depois da alteração estão [nao verificado]. `x_avais.txt:8` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` · `app/docs/PROMPTS.md:3667`

- **CONFERE — regra (d), como contrato.** O aval manda conservar o colaborador no mensal e no universo do TXT, apresentar “não sei” e barrar na porta com lista; excetua o furo exclusivo de intervalo, conforme L-033. Na cópia, a view usa a lista devolvida pelo recálculo, e o tratamento de exceção pode pular colaborador; o laudo também não encontrou ligação da lista nova à porta. Portanto, a regra está esclarecida, mas sua implementação e a população efetiva de produção estão [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:83` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43`

- **CONFERE — guarda e ESPELHO-ONLINE.** A cópia declara somente 09/2026 na `GUARDA_COMPETENCIA`; ESPELHO-ONLINE estende à exportada fora da guarda a lista no ato, sem DIFF antecipado como portão e sem TXT de reposição. Isso sustenta a frase do aval, inclusive diante do texto anterior de DIFF e TXT na L-113 x DINHEIRO 2. O serviço existente aceita `motivo_exportada`; uma opção literal `--motivo-exportada` existe em comando específico, mas o comando genérico pretendido pelo aval está [nao verificado]. Estado de exportação em produção está [nao verificado]. `x_avais.txt:9` · `x_leis_vivo.md:158` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:628` · `app/ponto/management/commands/aplicar_09_corte_b.py:170`

- **CONFERE — instrumento e pronto, com a ressalva da divergência 1.** A L-105 separa pouso de instrumento e produto; o aval põe ORÁCULO em pouso próprio, depois do comboio. Verificador, DIFF por empresa 2, 3 e 4 e opus são exigências expressas do aval; seus resultados estão [nao verificado]. A L-114 também exige bateria pela regra para certificar cálculo; o aval não declara sua dispensa. `x_avais.txt:10` · `x_avais.txt:11` · `x_leis_vivo.md:135` · `x_leis_vivo.md:154` [nao verificado]

- **CONFERE — célula soberana e escritor do intervalo, no texto.** O aval não autoriza reescrever DNA da célula e atribui intervalo a um escritor; isso é compatível com a L-020 e com a regra de escritor único. A c10 ainda contém alteração de teto acionada por pausa, apontada no laudo; sua retirada na integração está [nao verificado]. `x_avais.txt:2` · `x_avais.txt:6` · `x_leis_vivo.md:65` · `x_leis_vivo.md:70` · `x_verif_c10_r.md:13`

## Cada achado anterior

“Resolvido” abaixo significa **resolvido no texto do aval**, não prova de código corrigido.

| Achado | Situação |
|---|---|
| **01 — alcance da flag** | **RESOLVIDO:** “01 flag só no não batido”; complemento prevalece sobre a formulação do 2130. `x_avais.txt:8` · `x_leis_vivo.md:80` |
| **02 — flag e default antigo** | **RESOLVIDO:** leitura segue adiada até cadastro com trilha; não batido segue pré-assinalado. `x_avais.txt:3` |
| **03 — duas seleções** | **RESOLVIDO no contrato:** “um alinhamento só, pelo juiz do turno”. Correção da c10 [nao verificado]. `x_avais.txt:8` · `x_verif_c10_r.md:14` |
| **04 — data civil** | **RESOLVIDO no contrato:** “sem data civil (sem mapa = ‘não sei’)”. Correção da cópia [nao verificado]. `x_avais.txt:8` · `app/ponto/motor_calculo_v2.py:1054` |
| **05 — ausência vira zero** | **RESOLVIDO no contrato:** “ausência = ‘não sei’, nunca 0”. Os resultados da c10 continuam registrados no laudo. `x_avais.txt:8` · `x_verif_c10_r.md:15` |
| **06 — campo e escritor C9** | **RESOLVIDO:** “sem campo novo”, leitura do juiz e escritor `MotorBase.calcular_mes`. `x_avais.txt:8` |
| **07 — critério numérico do DIFF** | **RESOLVIDO quanto ao critério:** diferença explicada por lei segue com lista; diferença sem lei para. A **divergência 1** acima permanece quanto ao momento da medição. `x_avais.txt:8` · `x_cortes_obra.txt:529` |
| **08 — escritor único da pausa** | **RESOLVIDO no contrato:** o aval nomeia INTERVALO como escritor único. A alteração da c10 apontada no laudo ainda precisa ser retirada ou conferida na integração [nao verificado]. `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| **09 — mensal e TXT** | **RESOLVIDO no contrato:** ninguém sai do mensal ou TXT por dia sem julgamento; a porta barra com lista. A ligação efetiva da c10 continua sem prova. `x_avais.txt:5` · `x_verif_c10_r.md:43` |
| **10 — quais pendências barram** | **RESOLVIDO:** furo só de intervalo com entrada e saída batidas é pagável e não barra. `x_avais.txt:5` · `x_leis_vivo.md:83` |
| **11 — pendência apaga decidido** | **SEGUE ABERTO:** o aval não responde à coexistência de valor decidido e pendência na mesma rubrica; ver divergência 3. `x_avais.txt:5` · `x_verif_c10_r.md:11` |
| **12 — resultado final misto** | **SEGUE ABERTO:** o RED de 8 min continua em conflito com o teto de 4 min da L-093; ver divergência 2. `x_dossie.md:30` · `x_leis_vivo.md:113` |
| **13 — endereço no BACKLOG** | **SEGUE ABERTO:** o aval não corrige a referência incorreta; ver divergência 4. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` |

A identidade Git da cópia não pôde ser conferida: `git rev-parse HEAD` informou que o diretório não é um repositório; a correspondência dos arquivos ao hash informado fica **[nao verificado]**. Nenhum arquivo foi criado, editado ou apagado.

## 12/12 07:42 · sessao 432693d0baaa · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver os achados ao chat antes da proxima volta de TOLERANCIA | onde: x_avais.txt:7

Conferência do aval `CONFERE-RESPOSTAS-1112-0105` para **TOLERANCIA-SEM-LEITOR** e os itens comuns. Dos 13 achados anteriores, **6 foram resolvidos pelo texto e 7 seguem abertos**. A contagem inclui **3 divergências novas**. As referências `app/...` são da cópia; os resultados da c10 vêm do laudo. A identidade Git da cópia, o brief integral, a árvore integrada e o estado de produção ficam [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:3`

## Conferência do aval

| Item | Veredito |
|---|---|
| Hierarquia e quatro invariantes | **CONFERE** a hierarquia declarada e o pouso de TOLERANCIA depois de PAR+INTERVALO. Juiz único e escritor único têm lastro literal na L-002, “leem a MESMA autoridade”, e na L-007, “1 escritor canonico”. O dia julgado tem lastro na L-085, “A JORNADA PERTENCE AO DIA DE INICIO”. A exceção à flag está expressa no aval. Para ausência de julgamento e DIFF, ver 15 e 07. O literal integral do 2130 [nao verificado]. `x_avais.txt:1` · `x_avais.txt:4` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:60` · `x_leis_vivo.md:65` · `x_leis_vivo.md:119` | [nao verificado]
| INTERVALO (a), cadastro e piso | **CONFERE.** A L-031 complemento diz “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. Assim, 5 min suprimidos dão 5 min indenizados. A própria lei aponta os dois desvios da cópia, `max(cadastro, piso)` e o zero até 10 min. Para julgar cada pausa, existe a lista do dia em `EscalaColaborador.pausas_do_dia`, com precedência do DNA congelado conforme a L-020. `intervalo_cadastrado` retorna um total quando há várias pausas, portanto seu número agregado não distingue cada uma. O piso de reconhecimento do par é **15 min**, e o teste do par de 2 min registra **60 min indenizados** no caso de 60 devidos. `x_avais.txt:2` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/escala/models.py:1177` · `app/ponto/juiz_batida.py:153` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084` · `app/ponto/turnos.py:482` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:19` |
| INTERVALO (b), flag e pergunta | **CONFERE** o adiamento. A decisão literal “leitura da flag adiada ate virar cadastro com trilha” está na **L-031, linha 79** do vivo. A linha 195 é o índice da dívida. A flag `TipoEscala.intervalo_indenizavel` existe e nasce `False`; o juiz a repassa e o motor documenta o adiamento. A L-032 manda descontar o cadastrado. A L-033 mantém a pergunta aberta e o dia pagável. O conflito sobre indenização enquanto a pergunta está aberta ou recusada está no achado 14. `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` · `x_leis_vivo.md:195` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` · `app/ponto/motor_calculo_v2.py:925` |
| INTERVALO (c), SDF | **CONFERE.** A L-031 SDF diz “0 min de intrajornada indenizada” e “reconhecido por CADASTRO da escala [...] nunca por nome de texto”. O aval permite o nome na lista de homologação e exige cadastro no motor. Cadastro implantado, lista da comp. 11 e PDF da CCT [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:81` |
| Regra (d) e PAR | **CONFERE** a exceção expressa para E/S batidas com furo só de intervalo. A L-033 diz “PAGAVEL” e “sem bloquear”, e o retentor da cópia tem essa exceção. O universo mensal tem autoridade existente em `universo_da_competencia`. A preservação do universo na montagem, o dinheiro já decidido e as demais isenções estão nos achados 09, 11 e 17. A devolução das regras de pausa à INTERVALO preserva o escritor único. Os resultados citados da c36 e a reversão efetiva na PAR [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_leis_vivo.md:83` · `app/folha/export.py:1299` · `app/ponto/services/fechamento.py:505` |
| TOLERANCIA 01, 03, 04, 05, 06 e 07 | **CONFERE** a flag só para o não batido como regra com leitura adiada, um alinhamento pelo juiz do turno, a chave do dia pelo juiz e o C9 sem campo novo. `MotorBase.calcular_mes` existe. A cópia declara `PeriodoCalculo` sem `c9`; o corte já manda ler C9 do juiz do turno. O contrato de cadastro segue dois campos do Sindicato, **5/10** se faltarem valores e tolerância por turno em outra fatia. Para os zeros previstos em lei e o DIFF, ver 15 e 07. `x_avais.txt:4` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `app/docs/PROMPTS.md:3635` · `app/docs/PROMPTS.md:3658` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` |
| FOLHA e guarda | **CONFERE.** A linha 158 do vivo e a cópia registram **09/2026** na guarda. Fora dela, o corte mais novo ESPELHO-ONLINE diz “Medir impacto ANTES do pouso nao e portao” e manda lista ao DP no ato, “sem TXT de reposicao”; DINHEIRO explicita que vale também para exportada sem guarda. O comando genérico aceita `--motivo-exportada`, repassa o motivo ao serviço, e o serviço publica antes/depois na Pauta DP quando o gravado muda. A c27 e aplicação efetiva [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:1521` |
| ORACULO e “Pronto em cada uma” | **CONFERE** o pouso próprio do instrumento após o produto. A L-105 diz “produto pousa primeiro, instrumento em pouso proprio”. O aval fixa verificador → DIFF sombra comp. 11, empresas 2/3/4 → opus final, com devolução ao chat antes de executar e parada só da obra. Ver 16 sobre o requisito da bateria. `verif_c24`, DIFF e opus realizados [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_leis_vivo.md:133` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` | [nao verificado]

## Divergências e achados que seguem abertos

| Nº | Textos em conflito e efeito |
|---|---|
| **07** | **DIVERGENCIA — DIFF.** O aval diz “diferenca explicada por lei escrita segue com a lista” e atribui o critério ao corte 529. O corte manda DIFF **“antes de curar”** e **“diferenca > 0 = PAREI com numero”**. O dossiê espera **0 → 15 min HE50**. O aval muda o gatilho e põe o DIFF depois do verificador, sem dizer se ainda há a medição anterior à cura do corte citado. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` · `x_dossie.md:9` |
| **08** | **DIVERGENCIA — escritor único na c10.** O aval declara INTERVALO “escritor unico de intervalo no comboio” e manda explicitamente a **PAR** devolver seus casos à base. O laudo registra na **TOLERANCIA c10** um teto de HE acionado pela pausa suprimida, ausente da base, com **15 → 0 min HE50** no caso da pausa de 45 min. A retirada desse teto da TOLERANCIA [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| **09** | **DIVERGENCIA — universo e porta do TXT.** O aval diz “nunca tira o colab do mensal nem do TXT” e “a porta do export barra com a lista”. A view monta o TXT só com os objetos devolvidos pelo recálculo, cujo `propagar_falha=False` permite pular o colaborador em caso de exceção. O laudo da c10 também registra que a porta não consome `pendencias_apuracao`. A exceção da L-033 foi esclarecida, mas a ligação da lista bloqueante com a porta segue aberta. `x_avais.txt:2` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:630` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| **11** | **DIVERGENCIA — dinheiro decidido na mesma rubrica.** O aval manda publicar “nao sei” para o dia sem julgamento. A L-095 manda que “todo leitor le” o dinheiro lavrado. Na c10, uma pendência em outro período fez o leitor diário exibir `extras_50=None` apesar de **0,5 h de HE50 gravada**. O aval não diz como preservar esse valor quando a pendência atinge a mesma rubrica. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| **12** | **DIVERGENCIA — caso misto e L-093.** O dossiê exige **8 min de atraso e 4 min de HE50 nas rubricas finais**. A L-093 diz que atraso mais saída antecipada “nunca passam de” previsto menos trabalhado. Na fixture, **480 − 476 = 4 min**, teto que a cópia aplica. O aval declara a precedência geral do vivo, mas não reconcilia o RED que o dossiê ainda chama de decidido por C. O literal de C que mudaria a L-093 [nao verificado]. `x_avais.txt:1` · `x_avais.txt:4` · `x_dossie.md:37` · `x_dossie.md:53` · `x_leis_vivo.md:113` · `app/ponto/motor_calculo_v2.py:1334` |
| **13** | **DIVERGENCIA — endereço do diagnóstico.** O BACKLOG vivo atribui a falta de leitor a `validacao.py:610`. Ali há `perg.fechar_por_admin(autor)`. A declaração sobre a tolerância de marcação está na linha 1240, e os **dois** campos aparecem juntos em `SEM_EFEITO_NO_CALCULO`. O aval não corrige a referência. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:72` |
| **14** | **DIVERGENCIA — indenização com pergunta de intervalo.** O aval diz “nao batido = pre-assinalado [...] 0 indenizado” e manda deixar a pergunta “como esta”, citando o corte do miolo. Esse corte diz “sem resposta ou recusada, segue a politica decidida [...] indeniza”. A L-032 determina o desconto do cadastrado, e a L-033 determina pagamento do dia e pergunta aberta. Nenhuma dessas duas frases decide a indenização nesse cruzamento. `x_avais.txt:2` · `app/docs/CORTES.md:424` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` |
| **15** | **DIVERGENCIA — alcance de “ausencia = ‘nao sei’, nunca 0”.** A L-093 prescreve teto zero para previsto zero, incluindo folga e ausência de escala vigente. A L-103 prescreve **zero declarado** para o realizado sem par no juiz do fechamento, enquanto a L-102 manda exibir palavra sem número na tela para o seu caso. O aval não delimita o “nunca 0” por pergunta e consumidor. Hoje o mesmo leitor de previsto devolve zero tanto para folga quanto para vínculo ou template ausentes. `x_avais.txt:2` · `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:130` · `x_leis_vivo.md:131` · `app/escala/utils.py:2422` |
| **16** | **DIVERGENCIA — condição de pronto.** A lista “verificador sem bloqueio → DIFF sombra → opus final” não diz se “sem bloqueio” exige a **bateria de cenários pela regra em banco de teste**, que a L-114 chama de “o unico criterio de PRONTO” para cálculo. O contrato específico também pede RED com mutante. Os 46 casos exercitados da família no laudo usaram dublês nas fronteiras do Django. Bateria exigida [nao verificado]. `x_avais.txt:7` · `x_leis_vivo.md:156` · `app/docs/PROMPTS.md:3635` · `x_verif_c10_r.md:49` |
| **17** | **DIVERGENCIA — alcance do bloqueio da regra (d).** “Dia sem julgamento [...] a porta do export barra com a lista” só explicita a exceção de furo de intervalo. O corte do desligado manda o retentor devolver conjunto vazio, e a porta documenta que esses dias vão ao DP como informativo. A mesma porta preserva a isenção de Art. 62. O aval não delimita se a lista bloqueante respeita essas isenções. `x_avais.txt:2` · `app/docs/CORTES.md:525` · `app/folha/export.py:1322` · `app/folha/export.py:1332` |

## Destino dos 13 achados anteriores

| Nº | Situação |
|---|---|
| **01** | **RESOLVIDO pelo aval.** “L-031 complemento vence o ‘so pela flag’ do 2130”. A pausa batida a menor independe da flag. `x_avais.txt:4` · `x_leis_vivo.md:80` |
| **02** | **RESOLVIDO pelo aval.** “A leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. Sai a decisão baseada no booleano antigo. A indenização no corte do miolo é o achado 14. `x_avais.txt:2` · `x_leis_vivo.md:79` · `app/escala/models.py:108` |
| **03** | **RESOLVIDO pelo aval.** “Um alinhamento so, pelo juiz do turno” fecha a escolha de autoridade. O laudo ainda registra dois alinhamentos na c10. Cura posterior [nao verificado]. `x_avais.txt:4` · `x_verif_c10_r.md:14` |
| **04** | **RESOLVIDO pelo aval.** “Sem data civil (sem mapa = ‘nao sei’)” fecha a regra do fallback. Os conversores ainda existem na cópia e aparecem no laudo da c10. Cura posterior [nao verificado]. `x_avais.txt:4` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44` |
| **05** | **SEGUE ABERTO.** “Nunca 0” rejeita o default acidental, mas deixa indefinido o alcance diante dos zeros declarados das L-093 e L-103. Contado no 15. `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` |
| **06** | **RESOLVIDO pelo aval.** “Sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes”. A integração desse caminho [nao verificado]. `x_avais.txt:4` · `app/docs/PROMPTS.md:3658` · `app/ponto/motor_calculo_v2.py:2518` |
| **07** | **SEGUE ABERTO.** O critério citado e o momento da medição divergem do corte 529. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` |
| **08** | **SEGUE ABERTO.** A exclusividade está escrita. O laudo ainda registra o teto de pausa introduzido pela TOLERANCIA c10. `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| **09** | **SEGUE ABERTO.** O caminho pode perder o colaborador antes da montagem, e o laudo aponta a lista de pendências sem ligação à porta. `x_avais.txt:2` · `app/folha/views.py:182` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| **10** | **RESOLVIDO pelo aval.** “Dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra.” `x_avais.txt:2` · `x_leis_vivo.md:83` |
| **11** | **SEGUE ABERTO.** O aval não cobre os **30 min decididos** ocultados pela pendência de outro período na mesma rubrica. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| **12** | **SEGUE ABERTO.** O RED final do misto continua pedindo **8 min** onde a L-093 limita o desconto a **4 min**. `x_dossie.md:37` · `x_leis_vivo.md:113` · `x_avais.txt:4` |
| **13** | **SEGUE ABERTO.** A linha viva ainda aponta `validacao.py:610` para o diagnóstico dos dois campos. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/core/regua_cct.py:74` |

## 12/12 07:38 · sessao 68322192b66c · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver os achados ao chat antes da proxima volta de TOLERANCIA | onde: x_avais.txt:4

Conferi o aval **CONFERE-RESPOSTAS-1112-0105** por leitura dos anexos e da cópia. Dos 13 achados anteriores, 6 foram resolvidos pelo texto do aval e 7 seguem abertos. A conferência acrescenta 3 divergências. Os resultados da c10 são os do laudo anexado. A identidade Git da cópia, o brief integral e a árvore integrada ficam [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:3`

## Achados anteriores, item por item

| Nº | Veredito | Confronto |
|---|---|---|
| 01 | **CONFERE · RESOLVIDO** | O 2130 dizia “indenizacao SO pela flag”. O novo aval diz “01 flag so no nao batido” e declara que o complemento vence a frase do 2130. O complemento manda indenizar a batida a menor “qualquer que seja” a flag. `x_confere_noite_r.md:8` · `x_avais.txt:2` · `x_avais.txt:4` · `x_leis_vivo.md:80` |
| 02 | **CONFERE · RESOLVIDO quanto à regra** | O aval diz “a leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. O estado da L-031 adia a leitura até haver “cadastro com trilha”, e a L-032 manda descontar o cadastrado. A cópia confirma o `default=False`, o repasse booleano e o adiamento no motor. A remissão literal do aval fica no achado 14. `x_confere_noite_r.md:33` · `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` · `app/ponto/motor_calculo_v2.py:925` |
| 03 | **CONFERE · RESOLVIDO pelo aval** | “Um alinhamento so, pelo juiz do turno” responde à segunda seleção. A L-002 manda ler a mesma autoridade, e o registro do juiz aponta `turnos_do_colab`. O laudo ainda registra dois alinhamentos no Comercial da c10. `x_avais.txt:4` · `x_leis_vivo.md:60` · `app/core/juizes.py:216` · `x_verif_c10_r.md:14` |
| 04 | **CONFERE · RESOLVIDO pelo aval** | “Sem data civil (sem mapa = ‘nao sei’)” fecha a escolha pelo dia julgado da L-085. A cópia usa `_ent.date()` e `entrada_local.date()` quando o mapa falha. São os caminhos que o aval manda curar. `x_avais.txt:4` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44` |
| 05 | **DIVERGENCIA 05 · SEGUE ABERTO** | O aval diz “ausencia = ‘nao sei’, nunca 0”. A L-093 escreve “Previsto **0** (folga, sem escala vigente) = teto ZERO”, e a L-103 preserva o zero **declarado** do realizado no juiz do fechamento. O texto deixa ao construtor distinguir, em cada consumidor, falta de resposta, zero decidido e falta de vínculo para o teto. A cópia devolve `0` para folga, falta de escala e template incompleto, e o laudo registra **20 min de HE50 sem causa** com folga ausente. O vazio dos campos do Sindicato segue com **5/10**, conforme o contrato. `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` · `app/escala/utils.py:2391` · `x_verif_c10_r.md:15` · `app/docs/PROMPTS.md:3635` |
| 06 | **CONFERE · RESOLVIDO pelo aval** | “Sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes” responde à dúvida sobre criar `PeriodoCalculo.c9`. A classe da cópia não declara esse campo, `MotorBase.calcular_mes` existe e o corte anterior manda ler o C9 do juiz em todos os consumidores. A ligação na árvore integrada fica [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` · `app/docs/PROMPTS.md:3658` · `app/docs/PROMPTS.md:3667` |
| 07 | **DIVERGENCIA 07 · SEGUE ABERTO** | O aval diz “diferenca explicada por lei escrita segue com a lista” e atribui o critério ao corte 529. O corte escreve “antes de curar” e “diferenca > 0 = PAREI com numero”. O aval mais novo autoriza seguir com diferença explicada, mas deixa sem resposta qual comparação aciona a parada e se o DIFF posterior ao verificador cumpre também a medição anterior à cura. O dossiê espera **0 → 15 min de HE50** na semana. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` · `x_dossie.md:11` |
| 08 | **DIVERGENCIA 08 · SEGUE ABERTO** | O aval dá a INTERVALO o papel de “escritor unico de intervalo no comboio” e manda a **PAR** devolver “tudo de intervalo” à base. A devolução na **TOLERANCIA** fica sem decisão expressa. Nela, a c10 acrescentou um teto acionado pela pausa suprimida e mudou **15 → 0 min de HE50** no caso de 45 min de pausa. O contrato de TOLERANCIA escopa a mudança à régua de marcação e dia. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` · `app/docs/PROMPTS.md:3635` |
| 09 | **DIVERGENCIA 09 · SEGUE ABERTO** | “Nunca tira o colab do mensal nem do TXT” e “a porta do export barra com a lista” repetem a garantia que faltava. A view entrega à classificação e à montagem somente os objetos devolvidos pelo recálculo. A captura externa pode pular um colaborador com `propagar_falha=False`, e o laudo registra que a porta da c10 não consome `pendencias_apuracao`. O aval ainda deixa sem resposta como identificar na porta quem ficou sem objeto no recálculo. `x_avais.txt:2` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:630` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| 10 | **CONFERE · RESOLVIDO** | O aval explicita que “dia com E/S batidas e furo SO de intervalo e pagavel [...] e nao barra”. É o literal da L-033. A porta existente consulta o juiz da batida e isenta o `FURO_PARCIAL` restrito à pausa. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1274` · `app/folha/export.py:1299` |
| 11 | **DIVERGENCIA 11 · SEGUE ABERTO** | O aval manda publicar “nao sei” no dia. A L-095 manda todo leitor ler o dinheiro lavrado. Na c10, a pendência de um período fez o leitor devolver `extras_50=None` na mesma rubrica em que outro período tinha **0,5 h gravada**. O aval deixa aberta a publicação conjunta da pendência e dos **30 min decididos**. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **DIVERGENCIA 12 · SEGUE ABERTO** | O dossiê exige **8 min de atraso e 4 de HE50 nas rubricas finais**. A L-093 limita a soma dos descontos a `previsto − trabalhado`, **480 − 476 = 4 min** nessa fixture. O laudo da c10 registra atraso de **4 min** no caso misto. O corte 529 escreve **5/10** e o aval não decide o resultado final desse caso. O literal de B/C que alteraria a L-093 fica [nao verificado]. `x_dossie.md:30` · `x_dossie.md:37` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_verif_c10_r.md:38` · `app/ponto/motor_calculo_v2.py:1336` |
| 13 | **DIVERGENCIA 13 · SEGUE ABERTO** | O BACKLOG vivo remete a `chamados/services/validacao.py:610` para o diagnóstico dos campos sem leitor. Essa linha contém `perg.fechar_por_admin(autor)`. A declaração sobre marcação no lote está na linha 1240, e a dos dois campos está em `regua_cct.py:74–75`. O aval não corrige o endereço. `x_backlog_linha.txt:1` · `x_avais.txt:4` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` |

## Divergências novas

- **DIVERGENCIA 14 — endereço literal do adiamento.** O aval aponta `LEIS.md:195` para “adiada ate virar cadastro com trilha”. A linha 195 registra a dívida “o cadastro TipoEscala.intervalo_indenizavel decidir”. O literal do adiamento está na coluna ESTADO da L-031, na linha 79 do vivo. `x_avais.txt:2` · `x_leis_vivo.md:195` · `x_leis_vivo.md:79`
- **DIVERGENCIA 15 — “leitor existente”, overrides e pausa individual.** O aval pede “o cadastrado do dia pelo leitor existente (overrides inclusive)” e “cada pausa cadastrada [...] sozinha”. Na cópia, `periodos_do_dia` chama `intervalo_cadastrado(tipo_escala)` sem passar o dia. Esse leitor devolve um total quando encontra múltiplas pausas e, com uma só, segue para os campos gerais do template. Há também `EscalaColaborador.pausas_do_dia`, que entrega as pausas individuais pelo DNA congelado. O aval deixa a referência ao leitor indeterminada, com efeito sobre qual cadastro chega ao cálculo. `x_avais.txt:2` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:147` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:169` · `app/ponto/juiz_batida.py:367` · `app/escala/models.py:1177`
- **DIVERGENCIA 16 — alcance da trava da regra (d).** O aval diz que “dia sem julgamento” faz a porta barrar com a lista. O corte vigente dos desligados manda que o retentor devolva “conjunto vazio, a forma do isento”, e o código explicita que o desligado não retém em **nenhum dia da competência**. O aval ressalva o furo só de pausa e deixa indefinido o alcance da nova trava diante dessa outra isenção. `x_avais.txt:2` · `app/docs/CORTES.md:525` · `app/folha/export.py:1322` · `app/folha/export.py:1332`

## Demais itens do aval

- **CONFERE — hierarquia, juiz e escritor.** O complemento vivo da L-031 sustenta “devido = cadastro” e “suprimido = devido − batido, sem tolerancia”, inclusive **60/59 → 1 min**. A cópia confirma os dois comportamentos a curar, `max(cadastro, piso)` e o zero até 10 min. O dossiê cede à lei nesse ponto. Juiz único, célula soberana e escritor único têm lastro nas L-002, L-011, L-020 e L-007. A autorização do motor continua pelo escopo da obra, cuja ordem de pouso vem depois de PAR+INTERVALO. O literal integral do 2130 fica [nao verificado]. `x_avais.txt:1` · `x_avais.txt:2` · `x_leis_vivo.md:60` · `x_leis_vivo.md:65` · `x_leis_vivo.md:69` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084` · `x_backlog_linha.txt:1`
- **CONFERE — pergunta, SDF e par curto.** A L-033 mantém a pergunta aberta, e o corte do miolo a faz nascer da lâmpada, com exceção da pausa deslizante. A L-031 SDF exige cadastro para o motor e prevê **0 min indenizado**. A lista por nome fica como leitura de homologação no aval. Para **S01:00/E01:02**, a cópia conserva o piso de **15 min** na valoração, e o teste do caso com cadastro de 60 exige **60 min indenizados**. Lista SDF e resultado integrado [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:81` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/ponto/turnos.py:520` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:87`
- **CONFERE — mão única da PAR e universo do TXT.** O texto devolve à base os casos de intervalo da PAR e mantém dia do par, falta/DSR, pendência no partido e publicação sem veredito. A regra (d) mantém o colaborador no universo mesmo quando a emissão fica bloqueada. Os três números atribuídos à c36 e a devolução efetiva à base ficam [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:119` · `x_leis_vivo.md:122`
- **CONFERE — GUARDA_COMPETENCIA e DINHEIRO no ponto comum com FOLHA.** A linha 158 do vivo existe e limita a guarda a **09/2026**, como a cópia. O corte posterior **ESPELHO-ONLINE** manda, para exportada fora da guarda, publicar a lista ao DP no ato, sem TXT de reposição e sem DIFF prévio como porta do apply. A cópia declara `--motivo-exportada`, repassa o motivo ao recálculo e publica a diferença pela Pauta DP. A vez efetiva da c27 e o estado de exportação da competência 11 ficam [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:613` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127`
- **CONFERE — ORACULO e “Pronto em cada uma”.** A L-105 manda o produto pousar primeiro e o instrumento ter pouso próprio. A sequência verificador → DIFF sombra da 11 por empresa **2, 3 e 4** → opus é compatível com a bateria pela regra como certificado na L-114 e com o opus final da L-126. A parada por divergência fica na obra e a fila segue, conforme a L-004 e a L-117. A execução dessa sequência, a colheita de `verif_c24` e os resultados do DIFF ficam [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_leis_vivo.md:62` · `x_leis_vivo.md:133` · `x_leis_vivo.md:140` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` [nao verificado]

## 12/12 07:34 · sessao 08ea28b82a36 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: definir escritor unico de periodo.c9 e conferir base main | onde: x_leis.txt:2

## 1. `piso_sem_lastro` e `intervalo_cadastrado`

**O defeito está presente. O leitor existe, com ressalva.**

- O motor consulta diretamente `TipoEscala._meta.get_field('intervalo_duracao_min').get_default()` e exclui esse valor da duração declarada. `app/ponto/motor_calculo_v2.py:3069-3071`.
- O default é 60. O `save()` deriva automaticamente o modo duração na ausência de marcos declarados. `app/escala/models.py:110,790-794`.
- O veto pode impedir o cálculo da intrajornada suprimida quando satisfeitas as demais condições do ramo. `app/ponto/motor_calculo_v2.py:3062-3087`.

**O leitor existente** é `ponto.juiz_batida.intervalo_cadastrado(tipo_escala, dia=None)`. Devolve `(minutos, fonte)` e aceita o dia do turno. `app/ponto/juiz_batida.py:109-153,389`.

`core/juizes.py` expressamente o classifica como leitor único do cadastro, fora do registro de juízes de domínio. `app/core/juizes.py:1214-1221`.

**Ressalva de desenho:** ele responde quanto o cadastro declara, mas não distingue 60 deliberadamente informado de 60 herdado do default. Ambos podem resultar em `(60, 'duracao declarada')`. `app/ponto/juiz_batida.py:142-153`, `app/escala/models.py:110`.

Além disso, o motor atualmente consulta esse leitor sem fornecer o dia e guarda o resultado na inicialização. `app/ponto/motor_calculo_v2.py:942-943,956-958`.

**Conclusão:** existe leitor para a pergunta de cadastro prevista no aval. A distinção de intenção do preenchimento não está disponível nessa interface. `app/ponto/juiz_batida.py:109-153`, `x_aval.txt:1`.

## 2. Origem do defeito — main versus c29

| Árvore | Resultado |
|---|---|
| `dee0fb5ec` fornecida | Defeito presente. `app/ponto/motor_calculo_v2.py:3069-3071` |
| `0cf69a849` main | [nao verificado] |
| Introdução pela obra c29 | [nao verificado] |

A cópia disponibilizada não contém repositório Git acessível. As duas tentativas de `git show` retornaram `fatal: not a git repository`. Comparação histórica [nao verificado].

**Se já existe no main, o aval manda fatia separada**, sem segurar o pouso da PAR por essa classe. Se nasceu na PAR, a correção pertence à PAR. `x_leis.txt:4`, `x_aval.txt:1`. [nao verificado]

Não é possível escolher entre essas duas hipóteses com a evidência disponível. [nao verificado]

## 3. Escritores de `periodo.c9`

**DIVERGÊNCIA.** Foram encontrados dois escritores diretos no código de produção.

| Escritor | Local da escrita |
|---|---|
| `MotorBase.calcular_mes` | `app/ponto/motor_calculo_v2.py:2721-2725` |
| `publicar_c9_nos_periodos` | `app/ponto/turnos.py:250-257`, chamado em `app/ponto/services/fechamento.py:419-422` |

O segundo percorre tanto `periodos` quanto `periodos_ft`. `app/ponto/turnos.py:255-257`.

Os dois obtêm o sinal pelo índice `c9_por_par`. `app/ponto/motor_calculo_v2.py:2633-2636`, `app/ponto/turnos.py:244-256`.

A declaração do campo com `default=None` e a construção de `Turno.c9` são operações distintas da publicação do sinal em `periodo.c9`. `app/ponto/motor_calculo_v2.py:212`, `app/ponto/turnos.py:367-380`.

**Qual escritor a LEI-DO-C9-1657 nomeia? Nenhum.** A lei determina que C9 venha do juiz do turno e libera os leitores abrangidos. Não elege qual dos dois escritores deve permanecer. `x_leis.txt:2`, `app/docs/PROMPTS.md:3658`.

O aval exige escritor único remetendo a uma lei que não resolve essa escolha. `x_aval.txt:1`, `x_leis.txt:2`.

## 4. DIFF de folha na sombra

**CONFERE a existência do mecanismo.**

- `bin/sombra.sh --cobre INI FIM` verifica a cobertura do período e retorna 0 ou 1. `bin/sombra.sh:219-234,596`.
- `--cobre-competencia` determina a janela da competência e chama a mesma verificação. `bin/sombra.sh:597-607`.
- `bin/simular_folha.sh` exige cobertura antes de recalcular e gravar as fotos JSON. `bin/simular_folha.sh:67-77`.
- O modo `par` produz as fotos antes/depois e realiza a comparação. `bin/simular_folha.sh:91-101`.
- O comparador emite `DIFF_FOLHA` e retorna código 3 quando há diferença. `app/folha/management/commands/simular_folha.py:224-226,243-250`.

O laudo registra ausência de DIFF posterior a c20–c29. `x_laudo_c29.md:3`. Existência de DIFF posterior ao laudo [nao verificado].

## 5. Contradições e pendências

| Verificação | Resultado |
|---|---|
| Linhas 3062–3082 existem | CONFERE. `app/ponto/motor_calculo_v2.py:3062-3082` |
| Leitor `intervalo_cadastrado` existe | CONFERE. `app/ponto/juiz_batida.py:109-153` |
| Default fora do leitor no vivo | PRESENTE. `app/ponto/motor_calculo_v2.py:3069-3071` |
| Lei nomeia escritor único de C9 | **DIVERGE.** `x_leis.txt:2` |
| Defeito preexistente no main | [nao verificado] |
| Competência exportada tocada pelo c29 | [nao verificado]. O laudo registra ausência de conferência por hash. `x_laudo_c29.md:3` |

## Veredito final

**DIVERGE — item 3 desta conferência, correspondente ao item (1) do aval.**

A LEI-DO-C9-1657 estabelece a origem única do sinal, mas deixa indeterminado o escritor único de `periodo.c9`. Há dois escritores vivos. `x_leis.txt:2`, `app/ponto/motor_calculo_v2.py:2725`, `app/ponto/turnos.py:257`.

**Volta ao chat sem executar**, conforme `x_aval.txt:1`. Permanece pendente a comparação com o main para decidir a fatia do default de 60. [nao verificado]

## 12/12 07:32 · sessao bc48286c73b8 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho 3 | proximo: resolver a divergencia do escritor C9 | onde: app/ponto/motor_calculo_v2.py:2721-2725

1. **DIVERGE.** O piso lê o default do campo em `app/ponto/motor_calculo_v2.py:3069-3071`; não consulta `intervalo_cadastrado` nesse trecho. A função existe em `app/ponto/juiz_batida.py:109-122`, e recebe `tipo_escala` e `dia` para devolver minutos e fonte. Porém, o registro de juízes diz que ela “não responde pergunta de domínio” e não a inclui entre os juízes registrados (`app/core/juizes.py:1214-1218`). Assim, o vivo não confirma o desenho descrito no aval.

2. **[nao verificado].** Não consegui comparar `0cf69a849` com a cópia: este diretório não tem metadados Git disponíveis. O código vivo contém a leitura do default em `app/ponto/motor_calculo_v2.py:3067-3071`; se ela já existia no main, a regra citada manda tratá-la como fatia separada (`x_leis.txt`, PAR-PELA-REGRA-1012-1827). Se nasceu na obra, isso fica **[nao verificado]**.

3. **DIVERGE.** Há duas atribuições a `periodo.c9`: `calcular_mes` atribui o sinal em `app/ponto/motor_calculo_v2.py:2721-2725`; `publicar_c9_nos_periodos` também o atribui em `app/ponto/turnos.py:250-257`, chamado pelo fechamento em `app/ponto/services/fechamento.py:419-422`. A lei fornecida diz que “C9 vem do juiz do turno” e cita leitores e a guarda de publicação, mas não nomeia qual desses dois é o escritor único (`x_leis.txt`, LEI-DO-C9-NO-COMBOIO-1012-1657). Portanto, o requisito de escritor único não está demonstrado.

4. **CONFERE PARCIALMENTE.** `bin/sombra.sh` documenta `--cobre INI FIM` e informa que o DIFF de folha só roda se a sombra cobrir o período (`bin/sombra.sh:9-10`); o comando despacha para `cobre "$2" "$3"` (`bin/sombra.sh:596`). Que esse uso efetivamente “guarda DIFF de folha” antes do próximo opus final fica **[nao verificado]**: essas linhas comprovam cobertura e execução condicional, não a gravação do DIFF de uma folha.

5. **Há contradição no item 1 do aval:** o trecho vivo lê o default, contrariando “lê o juiz … nunca o default” (`app/ponto/motor_calculo_v2.py:3067-3071`). O juiz existe, mas seu próprio registro diz que não responde pergunta de domínio (`app/core/juizes.py:1214-1218`). Se o c29 tocou competência exportada, fica **[nao verificado]**: a árvore sem Git não permite comparar o diff da obra, e o laudo fornecido diz que essa competência não foi conferida por hash (`x_laudo_c29.md`, seção 8).

**Veredito: DIVERGE — itens 1 e 3.**

## 12/12 07:32 · sessao b1ca5c09db49 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: voltar ao chat para resolver as divergencias dos itens 1 e 3 | onde: app/ponto/motor_calculo_v2.py:3069

**Veredito: DIVERGE, nos itens 1 e 3.** Não executei a obra nem criei `r.md`, conforme a regra de somente leitura. [nao verificado]

1. **Piso e leitor de cadastro.** Sim: `piso_sem_lastro` lê o default do campo e considera duração declarada apenas um valor diferente de zero e desse default; o default do modelo é 60 minutos. Isso contradiz a instrução transcrita do aval de usar `intervalo_cadastrado` e não consultar o default nesse ponto. [motor_calculo_v2.py:3062](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062), [motor_calculo_v2.py:3069](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3069), [models.py:110](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/escala/models.py:110); aval: **[não verificado em arquivo físico; texto fornecido na pergunta]**.

   `intervalo_cadastrado` existe em `ponto/juiz_batida.py`: recebe a escala e opcionalmente o dia, consulta pausas e devolve minutos e fonte; uma duração de 60 é devolvida como duração declarada. Portanto, responde à leitura do intervalo cadastrado, embora seu retorno não prove, por si só, que o valor 60 foi escolhido deliberadamente em vez de recebido como default. O catálogo de `core/juizes.py` o descreve como leitor único do cadastro, não como juiz de domínio registrado. [juiz_batida.py:109](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:109), [juiz_batida.py:129](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:129), [juiz_batida.py:150](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:150), [juizes.py:1214](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/core/juizes.py:1214).

2. **Origem no main ou na obra.** **[não verificado]** A cópia acessível não tem metadados Git: `git show 0cf69a849:app/ponto/motor_calculo_v2.py` não pôde ser comparado ao código vivo. Não há base para atribuir o defeito ao main ou ao c29. Se a comparação demonstrar que já existia no main, o aval transcrito manda tratá-lo como **fatia separada**; essa condição ainda não foi demonstrada. Aval e regra: **[não verificado em arquivo físico; textos fornecidos na pergunta]**.

3. **Escritores de `periodo.c9`.** Foram encontrados dois pontos explícitos de atribuição:

   - `calcular_mes` escreve `periodo.c9` após ler o sinal do par. [motor_calculo_v2.py:2721](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2721)
   - `publicar_c9_nos_periodos` escreve o atributo nos períodos da fatia; o fechamento chama essa função após `calcular_mes`. [turnos.py:250](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:250), [fechamento.py:413](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/services/fechamento.py:413).

   Outros escritores dinâmicos: **[não verificado]**. Na transcrição fornecida, a LEI-DO-C9-1657 determina a fonte do sinal e cobre leitores e guarda de publicação, mas **não nomeia um escritor único de `periodo.c9`**. Isso diverge da premissa do aval. Lei e aval: **[não verificado em arquivo físico; textos fornecidos na pergunta]**.

4. **Sombra.** Sim, existe `bin/sombra.sh --cobre INI FIM`; ele verifica se a sombra cobre o período. O script de simulação de folha usa a verificação de cobertura da competência antes de tirar fotos e compará-las. A existência de um DIFF posterior ao c29 é **[não verificado]**. [sombra.sh:9](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/sombra.sh:9), [sombra.sh:596](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/sombra.sh:596), [simular_folha.sh:67](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:67), [simular_folha.sh:96](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:96).

5. **Outras contradições.** As referências ao bloco `piso_sem_lastro` existem e o leitor chamado `intervalo_cadastrado` existe, com a distinção de catálogo descrita no item 1. Se o c29 tocou competência exportada ou se houve alteração de arquivo em relação ao main é **[não verificado]**: não há acesso aos dados de produção nem ao histórico Git nesta cópia. [motor_calculo_v2.py:3062](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062), [juiz_batida.py:109](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:109).

## 12/12 07:31 · sessao 35227e81b1c9 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: voltar ao chat com os itens 1 e 3 antes de executar | onde: app/ponto/motor_calculo_v2.py:3069 e app/ponto/turnos.py:257

1. **DIVERGE.** O `piso_sem_lastro` lê `TipoEscala._meta.get_field('intervalo_duracao_min').get_default()` e usa o valor para excluir 60 minutos de `duracao_declarada`. O campo tem `default=60`, e o `save()` escolhe o modo `duracao` quando faltam marcos de intervalo. Assim, nesse ramo, 60 minutos cadastrados deliberadamente podem cair no veto. `app/ponto/motor_calculo_v2.py:3062–3082` · `app/escala/models.py:110` · `app/escala/models.py:790–799`

   `intervalo_cadastrado(tipo_escala, dia=None)` existe em `ponto/juiz_batida.py`. O registro em `core/juizes.py` o descreve como leitor único do cadastro. Ele devolve `(minutos, fonte)`, consulta as pausas do dia quando recebe `dia`, soma quando há mais de uma e, nos demais casos, recorre à janela geral ou à duração. Qualquer duração positiva, inclusive 60, sai como `duracao declarada`. Portanto, ele responde quanto consta no cadastro, mas sua resposta atual é insuficiente para distinguir 60 explícitos de 60 herdados do default. O motor o chama sem `dia` na inicialização e faz a distinção pelo default dentro do veto, contrariando o aval. `app/ponto/juiz_batida.py:109–153` · `app/core/juizes.py:1214–1221` · `app/ponto/motor_calculo_v2.py:942–957` · `app/ponto/motor_calculo_v2.py:3069–3071` · `x_aval.txt:1` (anexo colado)

2. **O defeito nasceu na PAR, na c25.** Conferi os dois blobs com `git show`. No main `0cf69a849`, o gatilho era `if duracao > 360`, sem `piso_sem_lastro` nem consulta ao default nesse trecho. A consulta entrou em `7f7bd7510` (c25) e está em `dee0fb5ec` (árvore c29). **A condição de fatia separada do aval não se aplica a esse defeito.** `0cf69a849:app/ponto/motor_calculo_v2.py:3068–3080` · `7f7bd7510:app/ponto/motor_calculo_v2.py:3062–3082` · `dee0fb5ec:app/ponto/motor_calculo_v2.py:3062–3082` · `x_leis.txt:4` (anexo colado)

3. **DIVERGE.** Há duas atribuições ao sinal em `periodo.c9` na cópia.

   - `MotorBase.calcular_mes` lê o índice do juiz por par, passa `c9=` a `calcular_periodo` e grava `periodo.c9` no retorno. A atribuição está em `calcular_mes`. `app/ponto/motor_calculo_v2.py:2633–2636` · `app/ponto/motor_calculo_v2.py:2721–2725`
   - `publicar_c9_nos_periodos` grava em `periodos` e `periodos_ft`. O fechamento chama o publicador em `r_fatia` após o cálculo, usando os turnos do motor. O teste também chama o mesmo publicador. `app/ponto/turnos.py:244–257` · `app/ponto/services/fechamento.py:413–422` · `app/ponto/tests/test_motor_he_c9.py:39–47`

   A LEI-DO-C9-1657 nomeia o **juiz do turno como fonte do sinal**, que o pareador grava em `Turno.c9`. O texto libera leitores do motor a consumir esse sinal e deixa sem designação o escritor único de `PeriodoCalculo.c9`. `x_leis.txt:2` (anexo colado) · `app/docs/PROMPTS.md:3658` · `app/ponto/turnos.py:367–380`

4. **CONFERE a existência da guarda de cobertura.** `bin/sombra.sh --cobre INI FIM` lê o carimbo, informa se a sombra cobre a janela e devolve o status. `bin/simular_folha.sh` usa `--cobre-competencia` para barrar a simulação sem cobertura, grava as fotos e imprime o DIFF na comparação. DIFF de folha posterior à c29 **[nao verificado]**. `bin/sombra.sh:219–233` · `bin/sombra.sh:596–607` · `bin/simular_folha.sh:67–99`

5. **As contradições do item (1) do aval são as dos itens 1 e 3 acima.** O endereço `3062–3082` confere. No item (2) do aval, fora desta liberação, `:2836` existe e é o `else` da escrita da base de HE do turno aberto. Se o c29 tocou uma competência exportada **[nao verificado]**. O laudo colado registra que a competência exportada ou guardada ficou sem conferência por hash. `app/ponto/motor_calculo_v2.py:3062–3082` · `app/ponto/motor_calculo_v2.py:2832–2837` · `x_aval.txt:1` · `x_laudo_c29.md:3` (anexos colados)

**Veredito: DIVERGE nos itens 1 e 3.** O aval manda devolver a divergência ao chat antes da execução. `x_aval.txt:1` (anexo colado)

## 12/12 07:29 · sessao c9b897a7d58b · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: voltar ao chat antes de executar | onde: app/ponto/motor_calculo_v2.py:3069, app/ponto/turnos.py:257

1. **DIVERGE — piso sem lastro.** O c29 lê `TipoEscala._meta.get_field('intervalo_duracao_min').get_default()` dentro do veto. O default é `60`. A comparação exclui também os 60 minutos cadastrados deliberadamente, permitindo que o veto pule o cálculo da supressão. `app/escala/models.py:110`, `app/ponto/motor_calculo_v2.py:3057-3087`.

   `intervalo_cadastrado(tipo_escala, dia=None)` existe em `app/ponto/juiz_batida.py:109`. O catálogo o descreve como leitor único do cadastro. Ele devolve minutos e fonte, mas devolve `(60, 'duracao declarada')` tanto para o default quanto para 60 explícitos. Também só usa o retorno de `pausas_do_dia(dia)` quando há mais de uma pausa. Portanto, a função existe, mas a resposta atual não resolve integralmente o lastro cadastral por dia. Nesse caminho, o motor a chama no init sem passar o dia. `app/core/juizes.py:1214-1218`, `app/ponto/juiz_batida.py:124-153`, `app/ponto/motor_calculo_v2.py:942-957`.

2. **O defeito aparece na obra, não na base main.** No trecho equivalente do `0cf69a849`, `duracao > 360` chama `_intra_minima` diretamente. O veto por default aparece no c29. **A regra da fatia separada não se aplica a esse defeito.** Como o `git show` falhou nas cópias sem metadados Git, comparei os arquivos das duas cópias locais identificadas pelos hashes. `0cf69a849/app/ponto/motor_calculo_v2.py:3068-3080`, `app/ponto/motor_calculo_v2.py:3062-3083`, `x_leis.txt:4`.

3. **DIVERGE — `periodo.c9`.** Há dois pontos de escrita do sinal em produção.

   - `MotorBase.calcular_mes` passa `c9=` a `calcular_periodo` e depois grava `periodo.c9 = c9`. `app/ponto/motor_calculo_v2.py:2494`, `app/ponto/motor_calculo_v2.py:2721-2725`.
   - Após o cálculo da fatia, `fechamento.py` chama `publicar_c9_nos_periodos`, que grava o campo em `periodos` e `periodos_ft`. O teste também chama esse mesmo publicador. `app/ponto/services/fechamento.py:413-422`, `app/ponto/turnos.py:250-257`, `app/ponto/tests/test_motor_he_c9.py:39-46`.

   `PeriodoCalculo.c9` tem valor inicial `None`. A LEI-DO-C9-1657 e o QUATRO item 3 nomeiam o juiz do turno como **fonte do sinal**, gravado em `Turno.c9`. Nenhum deles nomeia um escritor único de **`PeriodoCalculo.c9`**. `app/ponto/motor_calculo_v2.py:208-212`, `app/ponto/turnos.py:372-380`, `x_leis.txt:2`, `app/docs/PROMPTS.md:3658`.

4. **A sombra tem a checagem e a ferramenta de DIFF.** `bin/sombra.sh --cobre INI FIM` lê o carimbo e informa se a janela está coberta. `bin/simular_folha.sh` exige cobertura, guarda as fotos antes/depois em JSON e imprime o DIFF. O DIFF do c29 antes do próximo opus final está **[nao verificado]**. O laudo fornecido relata apenas o DIFF antigo, da cadeia c2/c3. `bin/sombra.sh:219-233`, `bin/sombra.sh:596-607`, `bin/simular_folha.sh:67-101`, `x_laudo_c29.md:3`.

5. **Demais checagens.** As linhas `3062-3082` existem. A referência `:2836`, no item (2) do aval, cai no `else` do crédito de dia aberto nesta cópia. A chamada a `calcular_periodo` está em `:2820-2821`. Quanto à competência exportada, o código barra a escrita para empresas abrangidas pela guarda. Se o c29 alterou alguma competência exportada em produção está **[nao verificado]**. O laudo informa que o gravado da exportada/guardada não foi conferido por hash. `app/ponto/motor_calculo_v2.py:3062-3082`, `app/ponto/motor_calculo_v2.py:2820-2821`, `app/ponto/motor_calculo_v2.py:2834-2837`, `app/ponto/services/fechamento.py:751-753`, `app/ponto/services/fechamento.py:832-835`, `x_laudo_c29.md:3`.

**Veredito: DIVERGE nos itens 1 e 3.** Volta ao chat antes de executar. Conferência feita em leitura, com o conteúdo do `r.md` entregue aqui. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:3069`, `app/ponto/motor_calculo_v2.py:2725`, `app/ponto/turnos.py:257`.

## 12/12 07:27 · sessao af690cb94262 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: construtor_c30 e DIFF na sombra antes do opus | onde: app/ponto/motor_calculo_v2.py:3062–3082

**CONFERE — item 1 do aval 2120, no escopo da PAR.** A decisão sobre o valor devolvido pelo leitor resolve a divergência do 2110. A política da flag de indenização continua pertencendo à obra INTERVALO. `x_aval.txt:1–2` · `app/docs/PROMPTS.md:3419,3651`

### 1. Lastro do piso — CONFERE

O motor já chama `_int_cad(tipo_escala)` na inicialização. O leitor aceita `dia` e devolve `(minutos, fonte)`. O cálculo mensal já entrega `dia_jornada` ao período. `app/ponto/motor_calculo_v2.py:942–943,2721–2725` · `app/ponto/juiz_batida.py:109–153`

A chamada para o veto deve ser:

```python
minutos_cadastro, _ = intervalo_cadastrado(self.escala, dia=dia_jornada)
```

O lastro passa a ser o valor positivo devolvido pelo leitor. Saem o `get_default()`, a comparação com o padrão e a classificação própria por modo e fonte. Permanecem as demais condições do veto e o cálculo existente do mínimo. `app/ponto/motor_calculo_v2.py:3057–3087,2094–2096` · `app/core/juizes.py:1214–1218`

**Limite existente:** com uma única pausa, o leitor retorna à janela ou duração geral da escala. O aval manda aceitar a resposta desse leitor. `app/ponto/juiz_batida.py:129–153` · `x_aval.txt:2`

### 2. RED7 — duas expectativas precisam mudar

| Teste | Atual | Pelo aval 2120 | Evidência | [nao verificado]
|---|---:|---:|---|
| RED7, duração padrão | 0 min | **60 min** | `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267–271` |
| RED7, duração cadastrada de 90 | 90 min | **90 min** | `app/ponto/tests/test_ramo2b_turno_que_cruza.py:272–275` |
| RED7, testemunha DiaPago | 0 h | **1 h** | `app/ponto/tests/test_ramo2b_turno_que_cruza.py:301–313` |

O campo tem padrão 60 e o leitor devolve essa duração. Sem pausa julgada, o suprimido corresponde ao mínimo. O `DiaPago` soma os minutos indenizados divididos por 60. `app/escala/models.py:108–110` · `app/ponto/juiz_batida.py:150–153` · `app/ponto/motor_calculo_v2.py:3082–3099` · `app/ponto/services/dia_pago.py:197–210`

**Sim, outro teste afirma o contrário:** a testemunha da linha 313 exige zero. Deve acompanhar a mudança, preservando as expectativas de trabalhado e HE. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:301–313`

### 3. Escala com intervalo indenizável — CONFERE com ressalva

O cadastro contém `intervalo_indenizavel` e `intervalo_duracao_min`. O leitor existente fornece os minutos da própria escala. `periodos_do_dia` também entrega a flag em `intervalo['indenizavel']`. `app/escala/models.py:103–110` · `app/ponto/juiz_batida.py:109–153,405–412`

O motor já consulta `periodos_do_dia` e `intervalo_cadastrado`, mas expressamente deixa de consumir a flag para decidir a indenização. Existe teste estrutural que proíbe essa leitura direta. `app/ponto/motor_calculo_v2.py:669,745–750,933–943` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

Portanto, seguir **a duração do próprio cadastro** é possível sem juiz novo. Fazer a flag decidir o pagamento é matéria da INTERVALO-PRE-ASSINALADO-CONTRATO, conforme a decisão L-031. `app/docs/LEIS.md:79–80,193–194` · `app/docs/PROMPTS.md:3419,3651`

### 4. PeriodoCalculo.c9 — CONFERE

O motor deve ficar como escritor único. Ele recebe o sinal do juiz, carimba o período e depois o encaminha para `periodos` ou `periodos_ft`. `app/ponto/motor_calculo_v2.py:2633–2636,2721–2725,2758–2760`

A segunda escrita ocorre em `publicar_c9_nos_periodos`, chamado pelo fechamento. A publicação pode consumir `ler_c9(periodo)` ou ser retirada quando redundante. O leitor e a inicialização com `None` já existem. `app/ponto/turnos.py:214–221,244–257` · `app/ponto/services/fechamento.py:419–434` · `app/ponto/motor_calculo_v2.py:212`

**Achado adicional:** o mutante `publicacao_sem_c9` depende literalmente da segunda escrita. Deve acompanhar a transferência para o escritor único, preservando a capacidade de detectar a perda do sinal. `app/ponto/tests/test_par_pelo_turno.py:823–826,875–877` · `app/ponto/tests/test_motor_he_c9.py:39–47,314–326`

### 5. DIFF na sombra — CONFERE

- `bin/sombra.sh --cobre INI FIM` verifica a cobertura pelo carimbo e retorna 0 ou 1. `bin/sombra.sh:219–233,596`
- `bin/simular_folha.sh par <rotulo> <arvore_antes> <arvore_depois>` produz duas fotos sob a mesma trava e compara. Cada foto exige cobertura da competência. `bin/simular_folha.sh:67–77,91–101`
- O laudo c29 registra somente o DIFF anterior da cadeia c2/c3. `x_x_final_laudo_c29.md:3`

Cobertura atual, DIFF da c30 e efeitos em competência exportada ou guardada: **[nao verificado]**.

### 6. Contradições e arquivos da c30

Não identifiquei impedimento ao item 1 no escopo do lastro. A distinção entre padrão e cadastrado foi expressamente superada. A leitura da flag como decisão financeira permanece separada. `x_aval.txt:2` · `app/docs/PROMPTS.md:3419,3651`

| Arquivo do construtor | Linhas e intervenção |
|---|---|
| `app/ponto/motor_calculo_v2.py` | `3057–3087` — substituir o predicado do lastro. `2633–2636,2721–2725` — preservar o escritor canônico de C9. |
| `app/ponto/turnos.py` | `250–257` — eliminar a segunda escrita, aproveitando o leitor de `214–221`. |
| `app/ponto/services/fechamento.py` | `419–422` — retirar a republicação redundante. |
| `app/ponto/tests/test_ramo2b_turno_que_cruza.py` | `267–275,301–313` — adequar as duas expectativas. |
| `app/ponto/tests/test_motor_he_c9.py` | `39–47` — verificar o resultado diretamente do motor. |
| `app/ponto/tests/test_par_pelo_turno.py` | `823–826` — redirecionar o mutante ao escritor canônico. |

Sem necessidade identificada de alterar juiz, constantes, cadastro ou GUARDA_COMPETENCIA. `x_aval.txt:2,5` · `app/core/juizes.py:1214–1218`

**Conferência exclusivamente estática.** Execução da suíte e resultado financeiro da cura: [nao verificado]. [nao verificado]

## 12/12 07:25 · sessao d9cddfef6c49 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho 1 | proximo: voltar ao chat antes de executar | onde: app/ponto/motor_calculo_v2.py:3062-3071

**DIVERGE — item 1:** o vivo não usa `intervalo_cadastrado` no piso. O motor obtém o cadastro pelo leitor na inicialização, mas a chamada ali é `intervalo_cadastrado(tipo_escala)` sem o dia; no piso, compara o valor com `get_default()` e só considera declarado o valor diferente do padrão. Portanto, não implementa a regra do aval de usar o valor devolvido pelo leitor sem distinguir default de cadastrado. `app/ponto/motor_calculo_v2.py:942-957,3062-3071` · `app/ponto/juiz_batida.py:109-122`

**Item 2:** pela regra do aval, RED7 passa a esperar o valor devolvido pelo leitor: **60 minutos** com o padrão do campo, e **90 minutos** com 90 cadastrados. O teste vivo exige **0** no primeiro caso e **90** no segundo; portanto afirma expectativa contrária para o padrão. `x_aval.txt:1` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267-275` · `app/ponto/juiz_batida.py:150-153`

**Item 3:** o cadastro existente inclui `TipoEscala.intervalo_indenizavel`; o leitor `intervalo_cadastrado` devolve o valor e a fonte do cadastro, e o juiz já consulta esse leitor. Assim, “segue o próprio cadastro” é compatível com o código sem juiz novo. `app/escala/models.py:106-110` · `app/ponto/juiz_batida.py:109-122,346-375`

**Item 4:** o vivo ainda tem dois escritores de `PeriodoCalculo.c9`: o motor carimba o período durante o cálculo, e `publicar_c9_nos_periodos` também o grava; o fechamento chama esse publicador. O código não confirma um escritor único. `app/ponto/motor_calculo_v2.py:2721-2725` · `app/ponto/turnos.py:250-257` · `app/ponto/services/fechamento.py:419-422`

**Item 5:** `bin/sombra.sh --cobre INI FIM` está disponível. A linha despacha a opção para `cobre "$2" "$3"`. `bin/sombra.sh:596`

**Item 6:** o aval diz que `PeriodoCalculo.c9` terá um escritor, mas o vivo mostra dois; isso contradiz o item 4 do aval. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2721-2725` · `app/ponto/services/fechamento.py:419-422`

Arquivos que o construtor toca: **[não verificado]**. `x_aval.txt` e os anexos fornecidos não listam esses arquivos.

## 12/12 07:24 · sessao e8c32278917b · SELOS-LENTOS · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o brief e conferir os recibos integrais dos tres selos por SHA | onde: logs/SELOS-LENTOS/brief.md:8

**1. Executor — confere.** Os três selos existem na cópia. `selos_host()` percorre `bin/tests/test_*.sh`, chama cada selo com `timeout --foreground -k 5 300 bash` e retorna `1` no primeiro não zero. São 300 s até o primeiro sinal, com mais 5 s até o sinal forçado. O executor publica o nome e a saída do selo, mas devolve `1` tanto para timeout quanto para falha real. `bin/tests/test_codex_n_vagas.sh:1`, `bin/tests/test_censo_antes_da_vaga.sh:1`, `bin/tests/test_b3_solta_sozinho.sh:1`, `bin/suite_impacto_host.sh:5–16`.

Na volta intermediária, `executar()` aborta quando a bateria de host retorna erro. Na inteira chamada por `volta_intermediaria.sh`, a suite só começa se a bateria passar. Portanto, o `!` só produz efeito por uma conferência separada que identifique o timeout e prove o resultado do restante. A execução desse restante, com os demais selos verdes, está [nao verificado]. `bin/volta_intermediaria.sh:39–51`, `bin/suite.sh:265–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:267–279`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`.

**2. Medições de 12/12 — o anexo comprova partes diferentes.**

| Selo | Evidência no anexo |
|---|---|
| `test_codex_n_vagas.sh` | Recibo com `rc=124`, `falhas=0`, às 07:19:13. Os **2401 s**, o teto dessa execução e o SHA aparecem sem recibo que os amarre à medição [nao verificado]. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1`, `app/docs/RELATO.md:17` do anexo. |
| `test_censo_antes_da_vaga.sh` | `rc=124` aos **3602 s**, teto de 3600 s, mutantes ainda rodando e zero falhas até o corte aparecem só no relato [nao verificado]. A cópia tem 168 chamadas de `_mutante` e calcula a contagem a partir do próprio arquivo. `app/docs/RELATO.md:17` e `:2494` do anexo, `bin/tests/test_censo_antes_da_vaga.sh:1980–1986`. |
| `test_b3_solta_sozinho.sh` | Recibo avulso com `rc=0`, **302 s**, às 03:58:34. O outro recibo traz apenas `rc=1` da volta às 03:51:52. O SHA `47b0257ab` e a conclusão de que a volta caiu só por esse selo e só por teto vêm do relato [nao verificado]. `logs/ATOMICIDADE-PORTA-NO-MAIN/medida_b3_solta_v5/r.rc:1`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5/r.rc:1`, `app/docs/RELATO.md:2496–2497` do anexo. |

**3. Lei — o `!` cabe no escopo literal.** A L-009 exige `!` do Ronald para o atalho, e a L-004 faz valer suas condições. O literal nomeia **só os três selos**, **só na volta intermediária e na inteira do comboio**, **só com `rc=124` e zero `FALHA` até o corte**. Exige uma prova integral separada dos três, sem teto, **uma vez no SHA de cada pouso**, e vermelho nessa prova barra o pouso. Proíbe mudar `bin/suite_impacto_host.sh`, mudar teto de outro selo e pular falha real. Expira no primeiro evento entre o pouso que deixar os três abaixo de 300 s e 72 h, com limite registrado em **15/12 às 07:15**. `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/BACKLOG.md:1519` do anexo, `CLAUDE.md:31`, `CLAUDE.md:176–197`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:67`.

O SIMPLIFICA-V3 preserva os `!` e a suite verde no pouso. A L-074 preserva o veredito pelo rc do processo, a L-105 mantém a exigência de verde, e a L-070 preserva a prova de que o caso morde. Os avais antigos de vermelho de base têm escopos próprios. O registro deste novo `!` no `CORTES.md` vivo está [nao verificado]. A regra de registro consta na cópia, e o próprio disjuntor explica por que os docs vivos e os recibos vêm no anexo. `app/docs/CORTES.md:3–7`, `app/docs/CORTES.md:638`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:101`, `app/docs/LEIS.md:131`, `app/docs/PROMPTS.md:3184`, `app/docs/PROMPTS.md:3613`, `.claude/skills/paradas-e-avais/SKILL.md:11–17`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `bin/disjuntor.py:3793–3803`.

**4. Fatia e brief — escopo conforme, duas divergências no brief.** A fatia da CUSTO-DE-COORDENACAO limita a escrita aos três selos, preserva casos, controles e mutantes e exige diff das listas, mesma falha de cada mutante, tempo e rc. Os três entram no `JUIZ-FECHADA`, o que confirma o despacho para opus. `app/docs/BACKLOG.md:1519` e `app/docs/RELATO.md:2502` do anexo, `logs/SELOS-LENTOS/brief.md:1–7`, `CLAUDE.md:280–289`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_codex_n_vagas.sh:3`, `bin/tests/test_censo_antes_da_vaga.sh:25`, `bin/tests/test_b3_solta_sozinho.sh:23`.

- **Vermelho no recorte.** O brief manda usar `SO_CASOS` enquanto a volta disputa os vCPU. `n_vagas` e `censo` têm esse modo de diagnóstico. Na cópia, `b3_solta` percorre todos os casos mesmo com `SO_CASOS` no ambiente e, na chamada normal, entra nos mutantes. O recorte curto de B3 e o `lanca.sh` citado estão [nao verificado]. `logs/SELOS-LENTOS/brief.md:8`, `bin/tests/test_codex_n_vagas.sh:1138–1144`, `bin/tests/test_censo_antes_da_vaga.sh:1624–1629`, `bin/tests/test_b3_solta_sozinho.sh:1637–1647`.
- **Vermelho na referência da régua.** `bin/regua.sh:128` comenta a guarda do hook. A chamada dos selos está em `bin/regua.sh:138–143` e usa `bash` diretamente. `logs/SELOS-LENTOS/brief.md:18`, `bin/regua.sh:128–143`.

Os três alvos de otimização têm base no código. `_roda` grava o rc em `RC`, `_prende` grava `rc_<obra>` e `_solta_todas` usa `cap_*` para disparar esperas de até 30 s por entrada. B3 recria o repositório em `_arv`. O censo roda famílias e controles em série, e `_mutante` reutiliza `$_tmp/mut.out` e o escritor sob `$_tmp/app/core`. O isolamento dos lotes e a preservação após a cura estão [nao verificado]. `bin/tests/test_codex_n_vagas.sh:233–253`, `bin/tests/test_codex_n_vagas.sh:284–288`, `bin/tests/test_b3_solta_sozinho.sh:37–62`, `bin/tests/test_censo_antes_da_vaga.sh:1630–1670`, `logs/SELOS-LENTOS/brief.md:5–7`.

**Falha real encontrada por leitura.** A cópia tem `#V:enc_limpa` no wrapper e a tabela do selo não tem esse mutante. Se a execução integral chegar à checagem de cobertura, `_falha` registra a guarda descoberta e o selo termina em `rc=1`. Zero falhas antes do timeout não resolve esse vermelho. A cura atribuída a `c39b68025`, o vínculo Git da cópia ao HEAD declarado e as provas integrais por SHA estão [nao verificado]. `bin/codex_pergunta.sh:637–638`, `bin/tests/test_codex_n_vagas.sh:1148–1240`, `bin/tests/test_codex_n_vagas.sh:1274–1276`, `app/docs/RELATO.md:2501` do anexo, `logs/SELOS-LENTOS/brief.md:2`.

**5. Alarme — registro, sem decisão de pouso.** A cópia confirma que o selo lê `crontab -l` e que o executor usa `bwrap`. A data, o diff, o estado ainda não pousado de `c22a2e0ce` e a ausência de mudança no teto desse commit estão [nao verificado]. Pela letra de **“Proibido: mudar bin/suite_impacto_host.sh”**, se o pouso incorporar a alteração descrita enquanto o aval vigorar, ele incide no veto ao arquivo. A anterioridade do commit e a preservação dos 300 s não criam exceção ao veto. `bin/tests/test_alarme_vigia_a_sessao.sh:30–38`, `bin/suite_impacto_host.sh:13`, `bin/suite_impacto_host.sh:36–55`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `CLAUDE.md:31`.

## 12/12 07:24 · sessao b7211c01867d · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: encaminhar c30 ao construtor com DIFF na sombra | onde: app/ponto/juiz_batida.py:109

**Veredito: CONFERE o item 1 do aval 2120 com as interfaces da cópia.** O aval resolve a divergência apontada na conferência do 2110: o valor devolvido pelo leitor é lastro mesmo quando coincide com o default. O comportamento atual ainda precisa ser alterado, e o teste RED7 precisa refletir a nova regra. `x_aval.txt:1` · `x_confere_2110_r.md:1` · `app/ponto/motor_calculo_v2.py:3069` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267`

1. **Lastro.** Cabe chamar o leitor existente com a escala e o dia, por exemplo `intervalo_cadastrado(self.escala, dia=dia_jornada)`, e usar seu valor no veto. O motor já recebe `dia_jornada`; hoje, porém, compara a duração com `get_default()` e trata o valor igual ao padrão como sem lastro. A mudança retira essa distinção e a chamada a `get_default()` do motor. O leitor pode devolver 60 tanto para o padrão quanto para um 60 preenchido; com o aval 2120, essa igualdade deixa de impedir o uso como lastro. `app/ponto/juiz_batida.py:109` · `app/ponto/juiz_batida.py:150` · `app/ponto/motor_calculo_v2.py:2722` · `app/ponto/motor_calculo_v2.py:3062`

2. **RED7.** Para o subcaso do padrão, a expectativa passa de **0 para 60 minutos**, valor devolvido pelo leitor para o campo padrão; o subcaso de 90 permanece com expectativa de 90. Outro teste exigindo zero para **o mesmo cenário** está [nao verificado]; há testes que exigem zero em cenários diferentes, o que por si só não contradiz o aval. `app/escala/models.py:110` · `app/ponto/juiz_batida.py:150` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267` · `app/ponto/tests/test_ramo2b_c2_base_da_he.py:397`

3. **Intervalo indenizável.** O cadastro tem a flag `TipoEscala.intervalo_indenizavel` e os campos de duração e modo; o juiz expõe a flag na resposta, enquanto o motor já usa `intervalo_cadastrado` para obter minutos e fonte. Assim, seguir **o valor de intervalo do próprio cadastro** é possível pelo leitor existente, sem juiz novo. Isso não demonstra que o motor deva passar a ler a flag: há uma proibição expressa dessa leitura no código e um teste que a protege. O significado de qualquer mudança de política específica para a flag está [nao verificado]. `app/escala/models.py:103` · `app/ponto/juiz_batida.py:405` · `app/ponto/motor_calculo_v2.py:933` · `app/ponto/motor_calculo_v2.py:942` · `app/ponto/tests/test_e3_completa_o_marco_manda.py:176`

4. **C9.** Hoje há dois escritores: o motor carimba `periodo.c9` e `publicar_c9_nos_periodos` volta a gravá-lo após o cálculo. A escolha indicada pela conferência anterior é manter o motor como escritor e fazer o publicador ler o carimbo existente por `ler_c9`, sem introduzir default. A alteração e sua cobertura ainda estão [nao verificado]. `app/ponto/motor_calculo_v2.py:2721` · `app/ponto/services/fechamento.py:413` · `app/ponto/turnos.py:214` · `app/ponto/turnos.py:250` · `x_confere_2110_r.md:1`

5. **DIFF.** `bin/sombra.sh --cobre INI FIM` verifica o carimbo de cobertura. Para o DIFF, `bin/simular_folha.sh par` tira as duas fotos e compara; cada foto exige cobertura da competência. Cobertura atual e resultado de um DIFF da c30 estão [nao verificado], inclusive porque não há acesso ao banco ou aos logs no dado fornecido. `bin/sombra.sh:219` · `bin/sombra.sh:596` · `bin/simular_folha.sh:67` · `bin/simular_folha.sh:91`

6. **Contradições.** O código vivo ainda contradiz o comportamento **a implementar** no veto e a expectativa nova do RED7; isso é o objeto da cura, não uma impossibilidade da solução aprovada. A ressalva sobre a flag do item 3 continua relevante. Fora desses pontos, outra contradição do item 1 com a cópia está [nao verificado]. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:3069` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267`

Para a c30, os arquivos identificados para o construtor são `app/ponto/motor_calculo_v2.py` — especialmente o veto em `:3062` e o carimbo C9 em `:2721` —, `app/ponto/turnos.py:250`, `app/ponto/services/fechamento.py:419` e `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267`. Ajustes adicionais de testes ou arquivos necessários estão [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

## 12/12 07:23 · sessao 167d109b5a19 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: construir c30 e medir o DIFF na sombra antes do opus | onde: app/ponto/motor_calculo_v2.py:3062

**CONFERE — item 1 do aval 2120, no escopo do lastro do piso.** O leitor já recebe o dia e devolve os minutos que o aval autoriza usar. Isso resolve a divergência da conferência do 2110. `x_aval.txt:3` · `app/ponto/juiz_batida.py:109–153`

1. **Lastro.** A chamada é `intervalo_cadastrado(self.escala, dia=dia_jornada)`. O motor já usa esse leitor na inicialização e já entrega `dia_jornada` a `calcular_periodo`. No veto, os minutos devolvidos passam a dar lastro quando positivos. Sai a comparação com `get_default()` que hoje exclui 60 min mesmo quando informados no cadastro. Ao liberar o cálculo do mínimo, use o valor lido para o dia, pois `_intra_minima` hoje usa o valor guardado na inicialização. `app/ponto/motor_calculo_v2.py:942–958,2089–2096,2721–2725,3062–3087`

2. **RED7.** A expectativa passa de **0 para 60 min de intrajornada indenizada** no subteste do padrão do campo. A fixture deixa a duração a cargo do modelo, cujo padrão é 60, e o leitor devolve `(60, 'duracao declarada')`. O subteste com 90 continua esperando **90 min**. Há outro teste do mesmo cenário, `test_RED7_a_cauda_chega_ao_DiaPago`, que exige **0 h** na rubrica. Pela soma que `lavrar` já faz, a nova expectativa dessa rubrica é **1,0 h**. `app/escala/models.py:108–110` · `app/ponto/juiz_batida.py:150–153` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:118–122,185–190,267–275,301–313` · `app/ponto/services/dia_pago.py:197–210`

3. **Escala com intervalo indenizável.** A duração e a flag estão em `TipoEscala`. Para seguir os **minutos** do próprio cadastro, basta o leitor `intervalo_cadastrado` que o motor já usa. A flag `intervalo_indenizavel` sai de `periodos_do_dia`; o cálculo ainda não a consome e há um teste estrutural que cobra essa restrição. A L-031 registra que a leitura da flag foi adiada até haver cadastro com trilha. `app/escala/models.py:103–110` · `app/ponto/motor_calculo_v2.py:928–943` · `app/ponto/juiz_batida.py:405–411` · `app/docs/LEIS.md:79–80` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

4. **C9.** O escritor fica em `MotorBase.calcular_mes`, que já grava `periodo.c9` antes de encaminhar o período à lista normal ou à de folga trabalhada. Hoje `publicar_c9_nos_periodos` reindexa os turnos e grava de novo. Ele pode passar a usar `ler_c9(periodo)`, e o fechamento já concatena os objetos recebidos. O campo e o leitor já tratam a ausência do sinal com `None`. `app/ponto/motor_calculo_v2.py:207–212,2633–2636,2721–2725,2758–2760` · `app/ponto/turnos.py:214–221,250–257` · `app/ponto/services/fechamento.py:413–434`

5. **DIFF.** `bin/sombra.sh --cobre INI FIM` verifica no carimbo se a sombra cobre a janela pedida. A comparação roda por `bin/simular_folha.sh par`, que mantém a mesma trava para as duas fotos e exige cobertura da competência em cada uma. O laudo raspado registra DIFF de c2/c3. Cobertura atual, DIFF da c30, efeito nas competências exportadas ou guardadas e o caso de 07/12 em produção estão [nao verificado]. `bin/sombra.sh:219–233,596–607` · `bin/simular_folha.sh:67–77,91–101` · `x_x_final_laudo_c29.md:3`

6. **Limite do leitor vivo.** Com uma única pausa em `pausas_do_dia(dia)`, o leitor recorre aos campos gerais da escala. A chamada com o dia atende ao aval de usar **o valor que o leitor devolve**, com esse limite. Os zeros dos dois testes e a dupla escrita de C9 são as divergências atuais que a c30 precisa corrigir. `app/ponto/juiz_batida.py:129–153` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:271,313` · `app/ponto/turnos.py:250–257`

**Arquivos para o construtor**

- `app/ponto/motor_calculo_v2.py:3062–3087` para o lastro. `:2089–2096` é o ponto de passagem do valor do dia ao mínimo. `:2633–2636,2721–2725` localizam o escritor de C9.
- `app/ponto/turnos.py:250–257` e `app/ponto/services/fechamento.py:419–434` para retirar a segunda gravação de C9. A GUARDA fica fora do recorte. `app/ponto/services/fechamento.py:39,751–770`
- `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267–275,301–313` para as duas expectativas de intrajornada e `app/ponto/tests/test_motor_he_c9.py:39–47` para aferir o carimbo que já sai do motor.

## 12/12 07:22 · sessao 2fe912172fb9 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat para conciliar o RED7 com a L-031 | onde: app/docs/LEIS.md:79

**DIVERGE no item (1) do aval 2120.** A troca da fonte do lastro cabe no código vivo. Aplicada isoladamente, ela leva o RED7 a **60 min de indenização**, mas a escala da fixture tem `intervalo_indenizavel=False`. A L-031 manda tratar esse cadastro como pré-assinalado, com **0 min de indenização**. O DOIS-BANG-V3 também exige zero nos dois testes desse caso. `app/ponto/motor_calculo_v2.py:3062–3099` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:185–190` · `app/escala/models.py:108–110` · `app/docs/LEIS.md:79–80` · `app/docs/PROMPTS.md:3667`

1. **Lastro do piso.** A chamada cabe como `minutos, _ = intervalo_cadastrado(self.escala, dia=dia_jornada)`. O motor já recebe `dia_jornada` do cálculo mensal e já usa esse leitor no construtor, ali sem dia. No veto, `minutos > 0` pode substituir o teste de modo e a comparação com `get_default()`. O leitor devolve `(60, 'duracao declarada')` para a duração padrão e para 60 preenchidos. Com uma única pausa do dia, a implementação atual ainda cai nos campos gerais da escala. `app/ponto/motor_calculo_v2.py:899,942–957,2721–2725,3062–3083` · `app/ponto/juiz_batida.py:109–153` · `app/escala/models.py:110`

2. **RED7 e DiaPago.** Pela troca de lastro pedida, a expectativa passa de **0 para 60 min** no subcaso padrão e fica em **90 min** no subcaso de 90 cadastrados. Essa é a consequência de liberar `_intra_minima` no cálculo atual, com zero minutos de pausa na base. O teste `test_RED7_a_cauda_chega_ao_DiaPago` usa a mesma fixture e exige `horas_intra_indenizada == 0`. O lavrador soma os minutos do período divididos por 60, portanto a troca isolada levaria **1 h** à rubrica. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:114–122,267–275,301–313` · `app/ponto/motor_calculo_v2.py:2089–2096,3055–3099` · `app/ponto/services/dia_pago.py:197–210`

3. **Cadastro de indenização.** `TipoEscala.intervalo_indenizavel` é a flag que a L-031 usa para decidir a rubrica. O motor já chama `periodos_do_dia`, que entrega `resp['intervalo']['indenizavel']`. Há, portanto, um caminho pelo leitor existente para seguir a flag sem criar juiz. Hoje o cálculo da supressão usa os minutos e um teste estrutural veda a leitura direta da flag no motor. `app/escala/models.py:106–110` · `app/docs/LEIS.md:79` · `app/ponto/motor_calculo_v2.py:669,3062–3099` · `app/ponto/juiz_batida.py:405–412` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

4. **`PeriodoCalculo.c9`.** O motor já carimba o campo com o sinal do juiz antes de encaminhar o período para `periodos` ou `periodos_ft`. `publicar_c9_nos_periodos` é o segundo escritor hoje. Pode passar a ler com `ler_c9(periodo)`, como o calculador já faz, usando o `None` que o campo já tem. O fechamento já encaminha os próprios objetos da fatia. `app/ponto/motor_calculo_v2.py:212,2633–2636,2721–2725,2758–2760` · `app/ponto/turnos.py:214–221,244–257` · `app/ponto/services/fechamento.py:119–121,413–434` · `app/ponto/calculador/alimentacao.py:93–102`

5. **DIFF na sombra.** `bin/sombra.sh --cobre INI FIM` consulta o carimbo e retorna falha se a janela pedida estiver descoberta. `bin/simular_folha.sh par` tira as duas fotos sob a mesma trava, exige cobertura da competência em cada foto e então compara. Cobertura atual, DIFF da c30 e efeito em competência exportada ou guardada seguem [nao verificado]. `bin/sombra.sh:219–233,596–607` · `app/core/sombra_cobertura.py:32–49` · `bin/simular_folha.sh:67–87,91–101`

A decisão pendente é se o RED7 deve lançar **1 h de indenização apesar da flag `False`**, ou se os **60 min** entram como pausa pré-assinalada e a rubrica fica em **0**. O valor do leitor está determinado nos dois casos. A conferência foi somente leitura. Resultado de execução dos testes e confirmação do hash pelo Git [nao verificado]. `app/ponto/juiz_batida.py:150–153` · `app/docs/LEIS.md:79–80` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267–275,301–313`

## 12/12 07:20 · sessao de5c0504dff6 · SELOS-LENTOS · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a espera falsa de N-vagas e reconciliar a guarda enc_limpa com o inventario | onde: bin/tests/test_codex_n_vagas.sh:249

A guarda `#V:enc_limpa` já existe no wrapper e falta na tabela atual. A checagem soma uma falha mesmo se os 87 mutantes morrerem. A cura de tempo com inventário idêntico deixa esse bloqueio de base. Os tempos informados no pedido e os tempos após as curas ficam [nao verificado]. `bin/codex_pergunta.sh:638` · `bin/tests/test_codex_n_vagas.sh:1149–1239,1275–1276` · `app/docs/RELATO.md:1476`

### 1. Entrada de obra

- **Já faz.** N-vagas prepara um Git uma vez e já roda só o caso designado por mutante. B3 também recorta por caso e guarda um rastro de controle por caso. Censo roda a família inteira por mutante e já tem seis filhos concorrentes *dentro* da prova de topo. Os despachos de mutantes são seriais. `SO_CASOS` já serve ao diagnóstico em N-vagas, Censo e no vizinho `test_codex_pergunta.sh`. `test_mao_unica.sh` tem o molde de controle e mutante por caso. Cache reutilizável entre selos [nao verificado]. `bin/tests/test_codex_n_vagas.sh:60–72,1138–1146,1242–1267` · `bin/tests/test_b3_solta_sozinho.sh:1852–1903` · `bin/tests/test_censo_antes_da_vaga.sh:1278–1283,1624–1670` · `bin/tests/test_codex_pergunta.sh:1314–1317` · `bin/tests/test_mao_unica.sh:225–240`
- **Raio.** A volta intermediária roda a pasta da candidata mesmo quando o seletor recorta o Django. A inteira chamada por `volta_intermediaria.sh --motivo` também passa pela pasta antes de rodar. A inteira chamada diretamente por `suite.sh --motivo`, sem `--volta`, segue para a rota da suíte. Na bateria de host, `timeout --foreground -k 5 300` vale por arquivo e o primeiro vermelho encerra a bateria. A régua também percorre a pasta, em série e sem esse teto no laço. O pre-push chama três selos pelo nome, usa o carimbo da régua e tem arsenal próprio. `bin/volta_intermediaria.sh:37–50` · `bin/suite.sh:255–277,821–827,886–896` · `bin/vizinhos_da_volta.py:27–33` · `bin/suite_impacto.py:267–285` · `bin/suite_impacto_host.sh:5–23` · `bin/regua.sh:128–149` · `bin/pre-push.sh:13–19,37–38,65–73,142–145`

### 2–3. Custo, cura na origem e prova de identidade

**N-vagas — 57 casos, 87 mutantes.** Cada mutante restaura três arquivos, sobe um `python3 -I` para a troca e roda o caso indicado. As chamadas normalmente criam worktrees no Git já montado. M6 faz também `cp -a` para provar a troca de inode. O gargalo visível é a limpeza. `_roda` cria `cap_*` e guarda o retorno em `RC`, `_bg` grava `rc_bg`, e só `_prende` produz `rc_<obra>`. `_solta_todas` usa a captura como se fosse uma chamada presa e pode pagar `300 × sleep 0.1`, cerca de 30 s por captura sem produtor de `rc_<obra>`. Isso acontece também na limpeza após cada mutante. `bin/tests/test_codex_n_vagas.sh:60–72,217–253,276–288,743–769,843–851,1134–1149,1235–1271`

- **Relógios.** Shims com `1800 × 0.1`, sondagens de `0.05` e `0.1`, saúde com `SONO_X=9` e `timeout 5` mutado para `20`, dois FIFOs com `sleep 20`, tetos `45` e `25` e asserção `<15`. Meta de `30` s por padrão, `1` e `2` em casos, e pares prazo/holder `2/8` e `8/2` com `flock -w 60`. Slot `3`, resposta `2`, sleeps de `1.5` e `1`, TERM `1` e coproc `0.5`. No wrapper, o padrão do construtor é `1929` s, as fatias de `flock` são de `1` s e `_KILL_S=30`. `bin/tests/test_codex_n_vagas.sh:102–171,276–280,383–390,462–477,502–510,663–697,753–827,868–880,1088,1124–1129,1190` · `bin/codex_pergunta.sh:158–161,721,919–987,1069–1074`
- **Cura local.** Registrar cada lançamento de `_prende` e limpar pelas chamadas registradas. Vincular a espera ao lançamento evita que um `rc` antigo da mesma obra masque uma trava viva. Conferir os 57 corpos de caso e as 87 tuplas `(tag, de, para, caso, FALHA esperada)` com multiplicidade, além dos 87 executados, das solturas reais e de `teto_estourado` vazio. `bin/tests/test_codex_n_vagas.sh:233–253,276–288,303–1137,1149–1275`

**Censo — 8 famílias na origem, 8 no controle, 168 mutantes.** São 111 `rc`, 21 `pretool`, 7 `topo`, 1 `papel`, 3 `import`, 6 `linha`, 10 `pertenca` e 9 `caminho`. O total de subcasos em unidade única fica [nao verificado]. Cada mutante copia `bin/` inteiro, sobe Python para aplicar a âncora, roda a família inteira e restaura `esteira_vigia.py` compartilhado. O maior multiplicador visível são as 111 repetições de `rc`. Uma passagem verde dessa família lança 201 `--censo`, 48 `--grava-confere` e 14 `git init`, além das consultas Git do pouso. A divisão do tempo por operação fica [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:63–104,136–154,193–356,376–909,1630–1670,1672–1980` · `bin/disjuntor.py:3350–3367`

- **Relógios.** `timeout 20` no pretool, injeções e caminho, `timeout 30` nos três `--linha`, `sleep 1` no wrapper falso e `sleep 0.3` em cada um dos quatro papéis. A trava do RELATO tenta `40 × time.sleep(0.05)` sob contenção, e o Git tem prazo `10` s por consulta. `bin/tests/test_censo_antes_da_vaga.sh:924–925,1049,1067,1078,1195–1204,1325,1362,1386,1529` · `app/core/esteira_vigia.py:850–863` · `bin/disjuntor.py:1388–1407`
- **Cura com cobertura integral.** Distribuir as famílias completas e os mutantes em lotes no `TESTE_CPUSET`, padrão `4-7`, com base Git imutável para as montagens repetidas. Cada lote precisa de raiz, `.git`, recibos, saídas e `../app/core` privados. Dois mutantes escrevem nesse último caminho. Manter juntos os seis filhos que disputam o mesmo RELATO. Provar as 184 execuções por família e tupla `(ID, arquivo, âncora, troca, família)`, com a ordem interna, a mesma falha causal e os controles verdes. Manter o código que cita `confere.rc` no arquivo atual, que tem a exceção nominal da guarda de escritor único. Uma mudança simples suficiente para 300 s [nao verificado]. `bin/recursos.sh:41` · `bin/tests/test_censo_antes_da_vaga.sh:29–37,63–104,903–906,1265–1283,1630–1670,1745–1755`

**B3 — 82 casos, 82 controles, 102 mutantes e 26 chamadas de autoprova.** Cada chamada do executor copia os Python de `bin/`, o wrapper, a fixture e `esteira_vigia.py`. A mutação e a comparação sobem um Python cada, além das portas instrumentadas. Cada `_arv` monta Git com 17 invocações, e há uma reinicialização SHA-256 específica. A repetição de Git, Python e instrumentação é a principal hipótese de custo. Sua participação no tempo fica [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:37–62,322–337,1351–1359,1636–1645,1755–1778,1852–1903,1905–2298`

- **Relógios e cura local.** Estado sob contenção paga `20 × time.sleep(0.05)` e RELATO paga `40 × time.sleep(0.05)`. O Git tem prazo `10` s, e a autoprova injeta `exit 124`. O orçamento de pretool `30` é exercitado com `touch -d '-1 min'`. Preparar uma vez o esqueleto Git comum e copiá-lo com refs, índice e permissões privados. Preservar o Git real dos passos sob shim e a reinicialização SHA-256. Conferir os 82 casos e 82 controles e todas as 128 chamadas de mutantes e sondas por tupla completa, incluindo passo, regra, eventos esperados e veredito do comparador. `bin/tests/test_b3_solta_sozinho.sh:37–62,334,504,553,613–623,769,1852–1903,2137–2146,2245–2298` · `bin/disjuntor.py:379–386,1388–1407` · `app/core/esteira_vigia.py:850–863` · `bin/hook_stop_fila1.py:1053`

### 4. Censo fechado

- **Arquivos a tocar nas curas de tempo.** `bin/tests/test_codex_n_vagas.sh:233–288`, `bin/tests/test_censo_antes_da_vaga.sh:63–104,1630–1670` e `bin/tests/test_b3_solta_sozinho.sh:37–62`. **Os três são JUIZ-FECHADA, opus constrói.** Os três nomeiam `disjuntor.py` e também nomeiam o wrapper ou o hook. A regra lê o texto da candidata e da base. `bin/tests/test_codex_n_vagas.sh:26–29` · `bin/tests/test_censo_antes_da_vaga.sh:24–26` · `bin/tests/test_b3_solta_sozinho.sh:22–25` · `bin/codex_pergunta.sh:293–302,347–357` · `bin/disjuntor.py:4087–4099`
- **Referências literais em código.** `bin/disjuntor.py:171,3343,3755–3756`, `bin/hook_stop_fila1.py:612` e `bin/tests/test_codex_pergunta.sh:155`. Os três também caem na JUIZ-FECHADA, os dois primeiros diretamente e o último por citar o wrapper. Autorreferências em `bin/tests/test_codex_n_vagas.sh:1275–1276` e `bin/tests/test_censo_antes_da_vaga.sh:905`. `bin/codex_pergunta.sh:297–302` · `bin/tests/test_codex_pergunta.sh:16`
- **Referências literais em skills e documentos.** `.claude/skills/codex-e-agentes/SKILL.md:55`, `.claude/skills/fila-e-dossie/SKILL.md:34`, `app/docs/PROMPTS.md:3113,3185`, `app/docs/BACKLOG.md:810,1984,2424`, `app/docs/RELATO.md:745,1127,1271` e `app/docs/RELATO-ARQUIVO.md:44486,55943,58480`.

## 12/12 07:19 · sessao c5ab92211118 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde 0 | proximo: construtor_c30 e DIFF na sombra antes do opus | onde: app/ponto/motor_calculo_v2.py:3062

# PAR-PELO-TURNO — confere do aval 21:10

**Veredito: CONFERE o item (1) do BLOCO-CONFERIDO-1012-2110.** Os dois defeitos apontados no laudo existem e admitem a correção autorizada pelos Proibidos. `x_aval.txt:1` · `x_final_laudo_c29.md:4–5`

A árvore recalculada em memória coincide com a do laudo, `91f03d3b87777d866b6c5baeb3f6e2579a32beb0`. `x_final_laudo_c29.md:2`

## 1. Leitor do cadastro — CONFERE

Existe `intervalo_cadastrado(tipo_escala, dia=None)`. Recebe o dia do turno e devolve `(minutos, fonte)`. O registro o identifica expressamente como **leitor único do cadastro**, excluído do rol de juízes. `app/ponto/juiz_batida.py:109–153` · `app/core/juizes.py:1214–1218`

Já existe precedente de chamada com dia, `intervalo_cadastrado(tipo_escala, dia=celula.data)`. `app/ponto/juiz_batida.py:389`

O motor dispõe de ambos os argumentos necessários:

- `self.escala` recebe o tipo de escala. `app/ponto/motor_calculo_v2.py:899`
- `calcular_mes` entrega `data_jornada` a `calcular_periodo`, e o próprio veto exige `dia_jornada is not None`. `app/ponto/motor_calculo_v2.py:2721–2725,3027,3063`

**Cura possível:** consultar `intervalo_cadastrado(self.escala, dia=dia_jornada)` no veto e consumir a resposta, retirando a classificação local por `get_default()`, modo e comparação com o padrão. Preservar a precedência do perfil e as condições geométricas do veto. `app/ponto/motor_calculo_v2.py:969–976,3058–3083`

Não precisa mudar a assinatura para receber o dia. Eventual aperfeiçoamento da leitura dos campos pertence à função existente. Criar outra autoridade para decidir se houve cadastro contrariaria o aval. `app/core/juizes.py:1214–1218` · `x_aval.txt:1`

**Ressalva de implementação:** o leitor soma diretamente as pausas do dia quando há mais de uma. Com uma ou nenhuma, consulta os campos gerais. Além disso, duração positiva de 60 recebe a fonte `duracao declarada`, sem distinguir preenchimento deliberado de valor automático. Essa distinção histórica permanece [nao verificado]. O aval permite consumir a resposta existente sem inventar essa distinção. `app/ponto/juiz_batida.py:132–153` · `app/escala/models.py:110,298–308,790–794`

## 2. Origem do piso — CONFERE pela comparação das cópias

| Árvore | Evidência |
|---|---|
| main `0cf69a849` | Chama `_intra_minima(e, duracao)` diretamente quando `duracao > 360`, sem `piso_sem_lastro`. `0cf69a849/app/ponto/motor_calculo_v2.py:3072–3080` |
| PAR c29 `dee0fb5ec` | Introduz `piso_sem_lastro`, a consulta ao default e o veto ao mínimo. `app/ponto/motor_calculo_v2.py:3058–3087` |

O defeito está na diferença da PAR contra a base. Cabe a cura na própria PAR pela regra de origem. `x_confere_c30_x_leis.txt:4` · `x_aval.txt:1`

**Confirmação por `git show`: [nao verificado].** As tentativas nas duas cópias retornaram `fatal: not a git repository`. A comparação direta confirma a diferença entre as árvores. O primeiro commit exato que introduziu o veto permanece [nao verificado]. [nao verificado]

## 3. PeriodoCalculo.c9 — CONFERE

O censo estático encontrou **dois escritores efetivos**.

| Escritor | Evidência |
|---|---|
| `MotorBase.calcular_mes` | Obtém o sinal pelo índice, passa-o ao cálculo e grava `periodo.c9 = c9`. `app/ponto/motor_calculo_v2.py:2633–2636,2721–2725` |
| `publicar_c9_nos_periodos` | Reconstrói o índice e grava `periodo.c9 = sinal` nos períodos normais e de folga trabalhada. `app/ponto/turnos.py:250–257` · `app/ponto/services/fechamento.py:419–422` |

Outras ocorrências relevantes:

- `PeriodoCalculo.c9` declara `None` com `init=False`. É a inicialização do campo. `app/ponto/motor_calculo_v2.py:207–212`
- `_mk` produz `Turno.c9`, fonte original do sinal. `app/ponto/turnos.py:352,367–380`
- O cálculo auxiliar do dia aberto passa `c9=` como argumento, sem atribuir o campo. `app/ponto/motor_calculo_v2.py:2820–2826`
- O auxiliar dos testes repete a chamada ao publicador. `app/ponto/tests/test_motor_he_c9.py:39–47`

**Escolha recomendada para justificar no commit: manter o motor como escritor único de `PeriodoCalculo.c9`.** [nao verificado]

O motor já possui o sinal quando cria o período, antes de separá-lo entre `periodos` e `periodos_ft`. `app/ponto/motor_calculo_v2.py:2721–2725,2758–2760`

A evidência decisiva é o Comercial. Ele chama `super().calcular_mes()` e já lê `ler_c9(p)` para recalcular a HE diária, antes de retornar ao fechamento. Deixar exclusivamente a publicação posterior chegaria tarde para esse consumidor. `app/ponto/motor_calculo_v2.py:3630,3663–3672` · `app/ponto/services/fechamento.py:413–422`

Para tornar o outro lado leitor, retirar a republicação no fechamento e aposentar a atribuição duplicada do publicador. O fechamento compõe os períodos recebidos, e os consumidores já dispõem de `ler_c9(periodo)`. `app/ponto/services/fechamento.py:423–434` · `app/ponto/turnos.py:214–221` · `app/ponto/calculador/alimentacao.py:100–102,416`

A solução conserva o juiz do turno como fonte, sem constante nova ou default adicional. `app/docs/PROMPTS.md:3658` · `x_confere_c30_x_leis.txt:2` · `app/ponto/turnos.py:214–247`

## 4. DIFF na sombra — CONFERE

Existe `bin/sombra.sh --cobre INI FIM`. A função consulta o carimbo e retorna código zero quando há cobertura. `bin/sombra.sh:9–10,219–233,596`

O fluxo `bin/simular_folha.sh par` exige cobertura da competência, produz as duas fotos e executa a comparação. `bin/simular_folha.sh:68–76,91–101`

O laudo registra somente o DIFF antigo de c2/c3. Cobertura atual, DIFF de c29/c30 e integridade da competência guardada ou exportada permanecem [nao verificado]. `x_final_laudo_c29.md:3`

## 5. Contradição com o aval

Nenhuma contradição impeditiva encontrada no item (1) vigente. A leitura do default e os dois escritores são precisamente os defeitos cuja correção foi autorizada. A conferência anterior examinava o aval substituído. `x_aval.txt:1` · `x_confere_c30_x_leis.txt:6` · `x_final_laudo_c29.md:4–5`

### Arquivos previstos para o construtor

| Arquivo | Intervenção prevista |
|---|---|
| `app/ponto/motor_calculo_v2.py:3058–3083` | Corrigir a leitura diária do cadastro e retirar o predicado sobre o default. |
| `app/ponto/motor_calculo_v2.py:2721–2725` | Preservar o escritor único escolhido. |
| `app/ponto/turnos.py:250–257` | Aposentar a escrita duplicada. |
| `app/ponto/services/fechamento.py:419–422` | Retirar a republicação posterior. |
| `app/ponto/tests/test_motor_he_c9.py:39–47,141–150,360–379` | Retirar a republicação do auxiliar e comprovar o sinal diretamente no resultado do motor, inclusive em folga trabalhada. |
| `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:181–207` | Reforçar a cobertura estrutural do leitor único no veto. |
| `app/ponto/juiz_batida.py:109–153` | Condicional, somente se necessário aperfeiçoar a leitura diária existente. |

Preservar os resultados exigidos pelo B-I28, inclusive os 60 minutos de intra indenizada, o relato único de quatro minutos e a HE zerada. `app/ponto/tests/test_o280_bateria_da_lei.py:5149–5166`

**VEREDITO FINAL: CONFERE — item (1).** Segue para construtor_c30, com escolha do motor justificada no commit e DIFF na sombra antes do opus. Sem juiz novo, constante nova, default fora do juiz ou intervenção na GUARDA_COMPETENCIA. `x_aval.txt:1` [nao verificado]

## 12/12 07:18 · sessao b7d341021f33 · - · - · origem=Ronald (tmux)

- **Censo.** Oito famílias rodadas na origem, as mesmas oito no controle e 168 mutantes. A distribuição é 111 `rc`, 21 `pretool`, sete `topo`, um `papel`, três `import`, seis `linha`, dez `pertenca` e nove `caminho`. Os alvos são 160 em `disjuntor.py`, seis em `hook_stop_fila1.py` e dois em `esteira_vigia.py`. `bin/tests/test_censo_antes_da_vaga.sh:1630-1649,1653-1672,1745-1755,1980`
- **Subcasos e custo.** Uma execução verde da família `rc` lança 201 avaliações `--censo`, 48 escritas `--grava-confere` e 14 `git init`, além de consultas Git reais do pouso. Cada mutante copia `bin/` inteiro, roda Python para exigir uma única ocorrência da âncora, executa a família inteira e restaura o escritor compartilhado. A amplificação do `rc` é o custo dominante inferido, sem perfil medido. `bin/tests/test_censo_antes_da_vaga.sh:63-104,136-154,193-356,376-909,1653-1670`; `bin/disjuntor.py:3350-3367`
- **Outras unidades.** `pretool` tem 41 chamadas, `topo` tem 13 chamadas `pretool` e dois handoffs, `papel` tem quatro wrappers vivos e uma prova de gramática, `import` tem seis chamadas, `linha` tem três, `pertenca` tem 11 CLI e cinco `pretool` além de duas sondas compostas, `caminho` exige 19 `ok`. `bin/tests/test_censo_antes_da_vaga.sh:982-1162,1196-1208,1217-1283,1302-1318,1323-1390,1406-1522,1546-1620`
- **Prazos.** `timeout 20` em `pretool`, injeções e caminho, `timeout 30` em três `--linha`, `sleep 1` no falso wrapper vivo e `sleep 0.3` nos quatro papéis. `topo` dispara seis negativas simultâneas com `wait`. O escritor tenta a trava 40 vezes com `time.sleep(0.05)` só em contenção. O Git do pouso usa o prazo de 10 s por consulta. Os valores 300 e 600 do juiz do censo são janelas de timestamps. `bin/tests/test_censo_antes_da_vaga.sh:924-925,1049,1067,1078,1195-1204,1278-1283,1325,1362,1386,1529`; `app/core/esteira_vigia.py:850-863`; `bin/disjuntor.py:1388-1407,3315,3547,4488,4572`
- **Cura e isolamento.** `SO_CASOS` já recorta famílias para diagnóstico, sem mutantes e com saída 3. O estado-base já é montado uma vez, vive na raiz mutável e é recomposto pelos casos Git e de recibo. Para preservar a matriz integral, ponha famílias completas e tuplas de mutantes em lotes isolados na mesma origem, com `A`, `.git`, recibos, contador, `mut.out` e layout `../app/core` privados. Preserve o grupo de seis filhos usando o mesmo RELATO na prova concorrente. Uma base Git imutável pode economizar preparação para variantes repetidas. Recortar por caso-alvo muda a matriz de execução por mutante e requer preservar a prova, seus pré-requisitos e todos os controles. Compare os IDs dos casos e a tupla completa `(ID, alvo, âncora, substituição, família)`, mais a falha causal de cada mutante e os controles verdes. O tripwire só exclui este nome e `bin/disjuntor.py`, portanto mantenha os literais `confere.rc` no selo atual. Tempo abaixo de 300 s [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:29-37,63-104,116-154,672-733,903-906,1278-1283,1624-1670,1745-1755`; `bin/hook_stop_fila1.py:867-904`

_12576 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
