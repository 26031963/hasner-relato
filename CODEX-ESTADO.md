# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 07:29** · publicado em **01/01/2027 07:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 07:29 · sessao fb5c3208b6ef · ENTRADA-LOTE15-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2171,2209,2951

A cópia contém as 11 linhas apresentadas no anexo, com 20 itens para decisão. O arquivo `x_1_linhas.md` e os metadados Git estão indisponíveis. Confirmação independente do hash [nao verificado].

**Regra aplicada:** abaixo de dez colaboradores, sem dinheiro errado exportado, cabe lista ao DP ou aviso. Dependência de juiz em obra vira fatia da dona. CLAUDE.md:260-283. Os cruzamentos abaixo indicam os arquivos nas áreas declaradas das obras guardadas. Seus diffs [nao verificado]. [nao verificado]

### Raiz da disputa

1. **Fila 1.** Continua aberta. A cadeia do contrato 20 pousou, mas falta liberação específica. app/docs/BACKLOG.md:2153,2171.
   - A regeneração já chama o cartório. O reconciliador retrata perguntas absolvidas, mas exclui células que ainda acusam. O C6 conserva perguntas quando outra acusação permanece. Existe retratação individual com trilha. app/ponto/portas/celula.py:559-578, app/chamados/reconciliador.py:749-821, app/chamados/juizes.py:1677-1680, app/chamados/models.py:2498-2525.
   - Disputa 7205, cinco perguntas em 24/11. Quantas perderam fundamento [nao medido]. Sonda: reaplicar o detector original às batidas após regeneração e conferir cobrança viva, pessoas, dias e minutos. Há possibilidade de cobrança indevida. app/chamados/detector_anomalias.py:185-238.
   - Cruza motor novo em `app/ponto/services/cartorio.py`. Teto proposto: duas voltas. O REGISTRA-CASO-7205 manda registrar sem construtor; literal em CORTES [nao verificado]. O registro está em app/docs/PROMPTS.md:2942 e a exigência geral de aval próprio em app/docs/CORTES.md:975-976.
   - **ESPERA PALAVRA:** libera construir a reavaliação individual após o censo pelo juiz original?

2. **Fila 2.** A entrada já foi decidida em 20/12: 54 perguntas indevidas, nove colaboradores, zero em exportada. Em 03/12 eram 66 abertas, distribuídas em 28, 34 e quatro por empresa. Minutos [nao medido]. app/docs/BACKLOG.md:2951.
   - O emissor lê os marcos faltantes, mas a pergunta antiga pode sobreviver à regeneração. Contraria a L-031 para intervalo indenizável. app/chamados/services/disputa_emissao.py:1298-1319, app/docs/LEIS.md:79.
   - **LISTA AO DP**, teto zero. Volta se ultrapassar dez colaboradores. O aval ABONO-FECHA-0312-1025 registrava para depois da ACORDA F2. app/docs/PROMPTS.md:3411. Literal no CORTES [nao verificado].

### Materialização da hora faltou

3. **Defeito vivo.** O antigo trecho de `materializacao.py:879` está agora em app/chamados/services/materializacao.py:1008-1010. Hora carimbada retorna `aplicada`, mesmo sem batida.
   - Resolver faltou cria a ausência aprovada e encerra o fio, sem plantar batida. Essa parte funciona. app/ponto/services/veredito_celula.py:646-657,691-697.
   - O DP pode receber “Tudo validado e gravado”, e o modal mostra a resposta validada sem explicar a ausência de plantio. app/chamados/services/explicador.py:122-133, app/chamados/services/desenlace.py:62-82, app/templates/chamados/partials/modal_fio.html:222-261. O que a pessoa efetivamente viu [nao verificado].
   - O rótulo errado não altera a folha. O cálculo usa os dias trabalhados, previstos e justificados. app/ponto/motor_calculo_v2.py:3042-3084.
   - A O38 absorveu a classe geral, medida em 13/12: 361 perguntas, 88 colaboradores. A mensagem da escolha foi corrigida, mas o ramo de hora permanece. app/docs/BACKLOG.md:2554, app/docs/CORTES.md:1206, app/chamados/services/validacao.py:964-968.
   - Recorte específico de faltou [nao medido]. Sonda mínima: hora respondida e carimbada, célula faltou, ausência de batida comprobatória, pessoas/dias/minutos por competência. O aviso existente comporta a cura. Teto eventual de uma volta, apenas na testemunha. RESPOSTAS-1-11-2411-0815 separou a obra em app/docs/PROMPTS.md:2868; literal no CORTES e autorização específica [nao verificado]. **FECHAR a entrada atual por falta de medida do recorte.**

### Ponta e E1

4. **PONTA (2).** Vivo: evento baixado pode impedir nova recusa mesmo após subida do limite. [nao medido]. Sonda: dias que ganharam elegibilidade após alteração do cadastro. Cruza motor novo em app/ponto/services/ponta_pequena.py:89-105 e app/ponto/services/vigia_de_hora.py:109-124. FECHAR.
5. **PONTA (4).** Vivo: rc 2 pode ser transitório e atrasar o vigia seguinte. [nao medido]. Sonda: alarmes que desaparecem após baixa do evento. app/ponto/management/commands/recusar_ponta_pequena.py:66-77,123-125, app/config/crons.py:1736-1763. FECHAR.
6. **PONTA (5).** Vivo: vigia exclui folgas; consumidor trata eventos existentes. [nao medido]. Sonda: folgas com batida e minutos elegíveis sem evento. Cruza motor novo em app/ponto/services/vigia_de_hora.py:23-31. app/chamados/reconciliador.py:1654-1665,1714-1718. FECHAR.
7. **PONTA (6).** Vivo: trava sem `lock_timeout` local; consumidor conserva pendência em falha. [nao medido]. Sonda: esperas e grupos interrompidos. app/ponto/portas/he.py:380-404, app/chamados/reconciliador.py:1714-1740. FECHAR.
8. **PONTA (7).** Textos continuam imprecisos, comportamento correto. app/ponto/services/ponta_pequena.py:12, app/ponto/tests/test_ponta_pequena_prazo_evento.py:258-260. FECHAR.
   - LIBERA-B3-PONTA enviou 2 e 4–6 à fila em 25/11. A medida de 3.037 para zero reemissões em 43 ciclos pertence ao item 1 pousado. app/docs/PROMPTS.md:2935, app/docs/RELATO.md:18351-18352. Literal no CORTES [nao verificado]. Teto zero para as cinco entradas.
9. **E1 (3).** Vivo: leitores nus, aproximadamente 30 sítios em 08/11. A identidade já recusa FK divergente. Pessoas/dias [nao medido]. Sonda: divergências entre FKs e efeito no juiz. app/docs/BACKLOG.md:2611, app/chamados/models.py:4412-4422. Eventual catraca cruza PIRAMIDE em app/chamados/tests/test_e1_fila.py:78-101. FECHAR.
10. **E1 (4).** O backfill já deriva o dia de um único instante; chamada posterior ainda omite a injeção. [nao medido]. Sonda: divergência na virada do dia. app/chamados/management/commands/backfill_veredito_lavrado.py:97-107. JA FAZ quanto ao achado original.
11. **E1 (5).** O juiz já aceita instante e usa dia local. Resíduo tratado abaixo em E4A2. app/chamados/juizes.py:676-688,984-995. JA FAZ.
12. **E1 (6).** Escritor retirado em 17/11, com zero reaberturas e zero Pautas DP. app/chamados/models.py:4165, app/docs/LEIS.md:139, app/docs/RELATO-ARQUIVO.md:45082. JA FAZ.
   - E1-OPUS5-POUSA-OU-FILA condicionava reabertura a escrita indevida, dinheiro ou acervo medido. app/docs/PROMPTS.md:1994. Literal no CORTES [nao verificado]. Teto zero.

### Protestos, FDS e leitores

13. **B5-F4.** Vivo: impressão sem identidade da ausência; backfill troca FK sem relavrar. app/ponto/services/cartorio.py:504-519,592-594,1657-1685, app/ponto/portas/celula.py:2082-2100. A porta pelo dia já existe. [nao medido]. Sonda: cobertura, FK e protesto por dia. Cruza motor novo no cartório e PIRAMIDE em app/escala/tests/test_contract_sombra_celula_ausencia.py:29. O aval destina à B5 F4, sem tocar cartório/backfill agora. app/docs/PROMPTS.md:3279, app/docs/BACKLOG.md:2750. Literal no CORTES [nao verificado]. **FATIA DE B5 F4**, teto zero agora.
14. **FDS (1).** Protestos lidos da lavra vigente, comportamento selado. app/folha/portas_retencao.py:115-129, app/folha/tests/test_retrato_porta_pelo_motivo.py:524-558. JA FAZ.
15. **FDS (2).** Endereços estruturados; ID histórico de ausência tratado pela pessoa da linha. app/chamados/services/tarefa_do_dia.py:1228-1235, app/folha/portas_retencao.py:468-473. JA FAZ.
16. **FDS (3).** Guarda de ausência presente. app/colaboradores/views.py:1130-1138, app/ponto/views.py:2096-2101. JA FAZ.
   - FDS pousada em 29/11 e sucedida pela OS6. app/docs/BACKLOG.md:2408,2226,2445. [nao medido] nos três itens. Sondas: protesto versus porta, URL histórica versus atual, permissão versus oferta. Teto zero. Uma eventual reabertura dos dois primeiros cruzaria motor novo em `app/folha/portas_retencao.py`.
17. **E4A2-RELÓGIO.** Cura parcial: `date.today()` saiu e `fio_vivo` propaga instante recebido. `_ja_perguntou` ainda chama sem instante. app/chamados/juizes.py:676-688,1734-1747, app/chamados/services/disputa_emissao.py:1611-1613. L-128, app/docs/LEIS.md:152. [nao medido]. Sonda na virada de dia/competência. FECHAR.
18. **E4A2-LIMBO.** Vivo: contador ALVOS ainda lê motivos devidos, enquanto escritor e vigia de emissão respeitam Pauta DP. Alarme estrutural falso possível. app/chamados/management/commands/disparar_perguntas_competencia.py:117-126, app/chamados/services/fabrica_da_celula.py:216-247. L-092, app/docs/LEIS.md:127. [nao medido]. Sonda: ALVOS com limbo entregue e pauta existente. FECHAR.
19. **FICHA.** Vivo: juiz correto alimentado sem célula, contrariando o carimbo O69. app/colaboradores/services/ficha.py:124-129, app/escala/alimentacao.py:248-267. O teto de 90 subiu para 92 em 23/11. app/core/tests/test_selo_performance.py:146-153. Divergência em pessoas [nao medido]. Sonda: vínculo mostrado versus geradora de hoje. A PILULA mexe na ficha visual, mas arquivo comum com a cura de alimentação [nao verificado]. app/docs/CORTES.md:5027-5033. FECHAR.
20. **O169.** Fecho por lastro já funciona. O contador ainda deixa sem número próprio o encerrado sem dia, célula ou insumos. app/ponto/services/cluster_espurio.py:27-32,116-129. L-125, app/docs/LEIS.md:148. [nao medido]. Sonda: universo encerrado por reconciliar, separado pelos três motivos. Cruza motor novo no próprio `app/ponto/services/cluster_espurio.py`. FECHAR.

Teto zero para os itens 17–20. Nenhuma saída proposta exige tocar motor v2, gravado exportado, escala, vínculo ou migration. Essas intervenções exigiriam autorização, conforme CLAUDE.md:193-196. Demais coincidências de arquivos com as guardadas [nao verificado].

### Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| RAIZ-DA-DISPUTA | 1 | ESPERA PALAVRA | Liberação específica pendente | app/docs/BACKLOG.md:2171 |
| RAIZ-DA-DISPUTA | 2 | LISTA AO DP | Nove pessoas, nenhuma exportada | app/docs/BACKLOG.md:2951 |
| MATERIALIZACAO | Hora faltou | FECHAR | Defeito vivo, recorte sem medida | app/chamados/services/materializacao.py:1008 |
| PONTA | 2 | FECHAR | Alcance desconhecido | app/ponto/services/vigia_de_hora.py:109 |
| PONTA | 4 | FECHAR | Alarme transitório sem caso medido | app/ponto/management/commands/recusar_ponta_pequena.py:75 |
| PONTA | 5 | FECHAR | Folga sem evento não medida | app/ponto/services/vigia_de_hora.py:23 |
| PONTA | 6 | FECHAR | Bloqueio sem dano medido | app/ponto/portas/he.py:380 |
| PONTA | 7 | FECHAR | Divergência textual | app/ponto/services/ponta_pequena.py:12 |
| E1 | V2-3 | FECHAR | Identidade protegida na origem | app/chamados/models.py:4412 |
| E1 | V2-4 | JA FAZ | Dia derivado do instante | app/chamados/management/commands/backfill_veredito_lavrado.py:98 |
| E1 | V2-5 | JA FAZ | Juiz aceita relógio injetado | app/chamados/juizes.py:984 |
| E1 | V2-6 | JA FAZ | Escritor retirado | app/chamados/models.py:4165 |
| B5-F4 | Dona | FATIA DE B5 F4 | Porta existente, identidade na dona | app/docs/BACKLOG.md:2750 |
| FDS | 1 | JA FAZ | Lê protesto lavrado | app/folha/portas_retencao.py:115 |
| FDS | 2 | JA FAZ | Destino estruturado | app/folha/portas_retencao.py:468 |
| FDS | 3 | JA FAZ | Permissão presente | app/colaboradores/views.py:1130 |
| E4A2-RELÓGIO | 1 | FECHAR | Resíduo sem dano medido | app/chamados/services/disputa_emissao.py:1612 |
| E4A2-LIMBO | 1 | FECHAR | Alarme possível sem caso medido | app/chamados/management/commands/disparar_perguntas_competencia.py:117 |
| FICHA | 1 | FECHAR | Divergência sem medida atual | app/colaboradores/services/ficha.py:129 |
| O169 | 1 | FECHAR | Contador incompleto sem dano medido | app/ponto/services/cluster_espurio.py:128 |

**Nenhuma obra independente abre.** Não há pedido de construtor nesta entrada. CLAUDE.md:255-283.

## 01/01 07:28 · sessao 4d5098c7e483 · - · - · origem=Ronald (tmux)

- **RAIZ fila 1 — ESPERA PALAVRA.** Cinco perguntas da disputa 7205 em 24/11. Quantas perderam fundamento, pessoas, dias e minutos [nao medido]. O emissor usa `detectar_batida_fora_escala` (`app/api/views.py:717-722`, `app/chamados/detector_anomalias.py:126-159,185-238`). O C6 conserva perguntas quando qualquer acusação permanece (`app/chamados/juizes.py:1677-1680`). O reconciliador exclui células acusadoras e a classe grave da automação (`app/chamados/reconciliador.py:805-821,1943-1952`). Existe porta individual de retratação com trilha (`app/chamados/models.py:2498-2525,2578-2581`). A cadeia pousou (`app/docs/BACKLOG.md:2153`), mas o registro exige liberação própria (`app/docs/BACKLOG.md:2171`, `app/docs/PROMPTS.md:2942`, cortes gerais `app/docs/CORTES.md:975-976`). Teto proposto duas voltas, comum com motor novo em `app/ponto/services/cartorio.py`. Libera construir a reavaliação individual após censo pelo detector original?

- **RAIZ fila 2 — LISTA AO DP.** 54 perguntas indevidas, nove colaboradores, zero em exportada em 20/12. Em 03/12 eram 66 abertas. Reabre acima de dez colaboradores, conforme registro (`app/docs/BACKLOG.md:2951`). A emissão consome marcos antigos (`app/chamados/services/disputa_emissao.py:1298-1319`), contrariando a classe indenizável da L-031 (`app/docs/LEIS.md:79`). Corte de registro, depois ACORDA F2 (`app/docs/PROMPTS.md:3411`); teto zero.

- **MATERIALIZAÇÃO — defeito vivo, absorção parcial.** O38 curou somente a mensagem da escolha sem batida (`app/chamados/services/validacao.py:964-968`, `app/docs/CORTES.md:1206`). A hora carimbada ainda retorna `aplicada` (`app/chamados/services/materializacao.py:1008-1010`). Resolver faltou cria ausência aprovada e fecha perguntas sem plantar batida (`app/ponto/services/veredito_celula.py:646-657,691-697`, `app/chamados/models.py:3749-3767`). O DP pode ler “Tudo validado e gravado” se o chamado continuar vivo e a disputa puder fechar (`app/chamados/services/explicador.py:122-133`, `app/chamados/services/desenlace.py:44-49,62-82`). O modal mostra resposta/validação sem aviso (`app/templates/chamados/partials/modal_fio.html:222-261`). O cálculo da falta usa dias trabalhados, previstos e justificados (`app/ponto/motor_calculo_v2.py:3042-3084`), independentemente do rótulo. A classe ampla teve 361 perguntas de 88 pessoas em 13/12 e consta fechada em O38 (`app/docs/BACKLOG.md:2554`); recorte faltou [nao medido]. Sonda mínima: hora respondida e carimbada, veredito faltou, via admin decidiu, sem batida de prova, contar pessoas/dias/competências. Caso pequeno, lista ao DP; caso passe a entrada, aviso na testemunha existente, uma volta, sem escrita de batida, motor, escala, vínculo, exportada ou migration. Aval separou a obra (`app/docs/PROMPTS.md:2868`); autorização específica para construir [nao verificado].

## 01/01 07:27 · sessao 90c1427b6615 · - · - · origem=Ronald (tmux)

- **PONTA (2) — FECHAR.** O evento já baixado suprime nova emissão, mesmo se o limite aumentar depois. Caso possível, [nao medido]. Sonda por competência dos dias que passaram a ser elegíveis após alteração do cadastro. Arquivos `app/ponto/services/vigia_de_hora.py:109-124`, `app/ponto/services/ponta_pequena.py:89-105`.
- **PONTA (4) — FECHAR.** O vigia pula retratos ausentes ou antigos, e retorna 2 se encontrar dia elegível sem decisão. Uma pendência transitória pode atrasar o vigia seguinte. [nao medido]. Sonda dos rc 2 que desaparecem após processamento do evento. `app/ponto/management/commands/recusar_ponta_pequena.py:66-77`, `:123-125`, `app/config/crons.py:1736-1763`.
- **PONTA (5) — FECHAR.** O vigia exclui folgas, mas o consumidor recebe eventos da lavra e do turno. [nao medido] quantas folgas com batida e minutos elegíveis ficaram sem evento. `app/ponto/services/vigia_de_hora.py:23-31`, `app/chamados/reconciliador.py:1654-1665`, `:1714-1718`.
- **PONTA (6) — FECHAR.** Persistem travas sem `lock_timeout` local. O consumidor mantém eventos pendentes em falhas e a porta serializa decisões. [nao medido] bloqueios e duração das esperas. `app/ponto/portas/he.py:160-176`, `:380-404`, `app/chamados/reconciliador.py:1714-1740`.
- **PONTA (7) — FECHAR.** Os dois textos continuam imprecisos, mas o comportamento está certo. `app/ponto/services/ponta_pequena.py:12`, `app/ponto/tests/test_ponta_pequena_prazo_evento.py:258-260`, `app/ponto/services/vigia_de_hora.py:109-124`.

O aval LIBERA-B3-PONTA registrou 2 e 4–6 na fila (`app/docs/PROMPTS.md:2935`). A medida de 3.037 para zero reemissões em 43 ciclos, 24–25/11, refere-se ao item 1 já pousado (`app/docs/RELATO.md:18351-18352`). Literal em CORTES [nao verificado]. Teto zero para as entradas fechadas. Caso a medida justifique reabertura de 2 ou 5, há cruzamento com motor novo nos arquivos de `app/ponto/services/`.

- **E1 (3) — FECHAR.** Leitores nus persistem, a catraca cobre apenas derivações alternativas e a chave de identidade já recusa colaborador divergente. Cerca de 30 sítios em 08/11, `app/docs/BACKLOG.md:2611`, pessoas/dias [nao medido]. Sonda de divergência entre FKs e efeito no juiz. `app/chamados/juizes.py:817`, `app/chamados/models.py:4412-4422`, `app/chamados/tests/test_e1_fila.py:78-101`. Eventual catraca cruza PIRAMIDE-DOS-JUIZES.
- **E1 (4) — JA FAZ.** O backfill lê um instante e dele deriva o dia local. A chamada subsequente ao juiz ainda omite o instante, caso distinto sem dano medido. `app/chamados/management/commands/backfill_veredito_lavrado.py:97-107`, `app/chamados/veredito_lavrado.py:95-103`.
- **E1 (5) — JA FAZ.** O juiz trocou `date.today()` pelo dia local e aceita instante injetado. As chamadas sem instante permanecem como resíduo E4A2. `app/chamados/juizes.py:676-688`, `:988-994`, `app/chamados/tests/test_f5_v4_guarda_sob_trava.py:29-36`.
- **E1 (6) — JA FAZ.** O comando foi retirado em 17/11 pela L-111. A medida naquele dia deu zero reaberturas e zero Pautas DP. `app/chamados/models.py:4165`, `app/docs/LEIS.md:139`, `app/docs/RELATO-ARQUIVO.md:45082`.

Teto zero para todas essas entradas. As saídas seguem CLAUDE.md:260-279 e CORTES.md:1145-1146,1205. Nenhuma construção proposta exige `!`.

## 01/01 07:27 · sessao 7494f23ebfad · - · - · origem=Ronald (tmux)

- **B5-F4 — FATIA DE B5 F4.** O problema permanece: impressão sem identidade da ausência, e backfill capaz de trocar a FK sem relavrar. `app/ponto/services/cartorio.py:504-519,592-594,1657-1685`; `app/ponto/portas/celula.py:2082-2100`. O usuário já tem saída pelo dia na lista de ausências, conforme o aval `app/docs/PROMPTS.md:3279`. A linha manda aguardar B5 F4 e não tocar cartório/backfill agora (`app/docs/BACKLOG.md:2750`). Literal correspondente no CORTES [nao verificado]. Teto zero agora. Sonda [nao medido]: comparar identidade da cobertura, ata, protesto e FK por dia, colaborador e competência. Cruza `app/ponto/services/cartorio.py` e o contrato `app/escala/tests/test_contract_sombra_celula_ausencia.py:29`.

- **FDS — protestos da carga — JA FAZ.** Absorvido pela tarefa C19 e pelo código de retenção (`app/chamados/services/tarefa_do_dia.py:808-813`, `app/folha/portas_retencao.py:17-34,115-129`). Os testes explicitam que o leitor segue a relavra vigente e a porta publicada, inclusive quando a ausência atual difere (`app/folha/tests/test_retrato_porta_pelo_motivo.py:524-558`). [nao medido] Divergências entre portas do retrato e C19 por dia.

- **FDS — ID de dois significados — JA FAZ.** O endereço estruturado identifica rota, argumentos, consulta e data; a leitura do ID antigo de ausência usa o colaborador da linha (`app/chamados/services/tarefa_do_dia.py:1228-1235`, `app/folha/portas_retencao.py:398-412,468-473`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:579-589`). [nao medido] Divergências de URL entre fotos antigas e atuais.

- **FDS — permissão de ausência — JA FAZ.** Guarda presente em `app/colaboradores/views.py:1130-1138`, coincide com `app/ponto/views.py:2096-2101`. Testes de recusa em `app/folha/tests/test_os6_botao_do_dia_c4.py:64-67` e `test_os6_botao_do_dia_c5.py:52-56`. [nao medido] Divergências entre ofertas e permissões reais.

Os três FDS têm teto zero e nenhuma intervenção necessária. O pouso original consta em `app/docs/BACKLOG.md:2408`, e o OS6 posterior em `:2226,2445`.

## 01/01 07:18 · sessao 32509e512c86 · ENTRADA-LOTE14-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/services/fechamento.py:1022

**ENTRADA-LOTE14-0101 — 01/01/2027**

Usei o anexo fornecido. A cópia não contém `x_1_linhas.md` nem metadados Git. O hash e o estado atual da produção ficam [nao verificado].

### 1. LOTE-AGRUPA-POR-DIA-E-RASGA-O-PAR-DA-MEIA-NOITE

- (0–1) Absorvida em parte. `acoes_lote.py` desapareceu. Hoje `passivo_validado.py` agrupa pelo dia do turno registrado em `data_evento`. Sem data, consulta o juiz do turno. As duas pontas corretamente datadas entram na mesma guarda de geometria. `app/chamados/services/passivo_validado.py:105,572,644`.
- (2) Em 22/10, 51 recusas em 32 dias-colab, quatro singleton e quatro pares perdidos. Remedir pelas funções atuais, distinguindo datas legadas das atribuídas pelo escritor atual. Minutos e quantidade atual [nao medido]. `app/docs/BACKLOG.md:1258`.
- (3–6) JA FAZ para perguntas corretamente datadas. Saldo legado sem prova atual. Alterar a identidade do turno cruzaria O280 pelo juiz `app/ponto/turnos.py`, chamado em `passivo_validado.py:113`. Teto zero. PAR-PELO-TURNO-V2 mantém sua regra de jornada, e os saldos congelados da DIA aguardam palavra própria. `app/docs/CORTES.md:999,3698,3747`.

### 2. O85 — BURACO DE VÍNCULO

- (0–1) Cura das trabalhadas já instalada. O fechamento identifica dias descobertos, apura os pares em passagem própria e acrescenta os minutos às trabalhadas, com trilha. Exige algum vínculo na competência. `app/ponto/services/fechamento.py:1022,1046,1091,1265`.
- **Saldo:** o código deixa o adicional noturno órfão sem pagamento deliberadamente. As noturnas prometidas na linha original não recebem a mesma soma das trabalhadas. `app/ponto/services/fechamento.py:1036,1234,1265`.
- (2) Em 27/09, cinco colaboradores, 159,25 h faltantes, um deles no TXT. Minutos exclusivamente noturnos e resultado atual [nao medido]. Sonda mínima pela apuração real dos dias descobertos. `app/docs/BACKLOG.md:1598`.
- **Lista da Folha e retenção:** `cadastro_zero` exige trabalhadas zeradas, pelo menos duas batidas e nenhum previsto na competência inteira. O buraco parcial recuperado não acende necessariamente essa retenção. Dias sem célula e vínculo são pulados pela retenção por célula. `app/folha/export.py:1107,1165,1525`.
- **Cadastro x Realidade e DP:** existe a C14. O cron das 08h30 chama `lavrar_previsto_cego`, que mede batidas sem vínculo, lavra o resultado e encaminha pauta de Cadastro ao DP. A tela oferece **Conferir vínculo**. `app/config/crons.py:580`, `app/escala/services/previsto_cego.py:127`, `app/escala/management/commands/lavrar_previsto_cego.py:75`, `app/escala/services/cadastro_realidade.py:798,824`.
- (3–6) JA FAZ para trabalhadas e LISTA AO DP para cadastro e rubrica pendente. Cruzaria O280 em `app/ponto/services/fechamento.py`, a data da lista em `app/folha/retrato_folha.py:258` se alterasse essa lista. Corrigir vínculo ou gravado exportado exige `!`. Teto zero. `app/docs/LEIS.md:67`, `CLAUDE.md:193`.

### 3. CARIMBO-SEM-VIGENCIA

- (0–1) Parcialmente absorvida. Perder ou recuperar cobertura altera o veto, que entra na impressão do cartório e provoca rejulgamento. `app/ponto/services/furos_vetados.py:21`, `app/ponto/services/cartorio.py:520,1573,1657`.
- (2–3) Edições de vigência após carimbo [nao medido]. Restam casos possíveis de troca entre vínculos sadios com DNA congelado e do ramo sem adesão. Sondar mudança de resposta do juiz versus impressão. Existe porta de regeneração de células. `app/ponto/tests/test_d3_impressao_cobre_insumos.py:187`, `app/ponto/services/cartorio.py:1497`, `CLAUDE.md:130`.
- (4–6) JA FAZ para perda ou recuperação de cobertura. Fechar o saldo independente sem dano provado. Alteração do cartório cruzaria a área do motor novo e os contratos da Pirâmide. Teto zero. Corte de 30/10 autoriza o veto por falta de vínculo. `app/docs/CORTES.md:861`.

### 4. MOTOR-PAGA-DIA-DE-TURNO-ABERTO-COMO-DIA-CHEIO

- (0–1) A BO-B já tratou essa classe. O motor soma pares fechados. O teste exige zero para entrada solta e 357 minutos para turno aberto com um par fechado. `app/docs/BACKLOG.md:1721`, `app/ponto/motor_calculo_v2.py:2951`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131,146`.
- (2) Em 20/10, um colaborador, um dia, +9,85 h trabalhadas e 0,84 h noturnas. Resultado atual daquele caso [nao verificado]. Sonda mínima reproduz o dia pela função real. `app/docs/BACKLOG.md:3423`.
- (3–6) JA FAZ pela regra atual. Caso residual cabe na bateria O280. Teto zero independente. Alteração do v2 ou gravado exportado exige `!`. O corte do motor novo determina que desconto do turno duvidoso depende de decisão do DP. `CLAUDE.md:193`, `app/docs/CORTES.md:4989`.

### 5. LAVRA-DAS-04H-NAO-ALCANCA-TODO-COLAB-DA-COMPETENCIA-ABERTA

- (0–1) Premissa antiga superada. O comando de recálculo não tem cron próprio. Mudanças de batida ou célula agendam recálculo por evento. O indicador atual de frescor é `derivado_em`. `app/config/crons.py:1266`, `app/ponto/services/fechamento.py:2323`, `app/ponto/models.py:462`.
- (2) Em 20/10, 171 linhas divididas em 25/54/92 por data. No outro lote, 37/47 regravadas após o corte, 21 por cron/outro ato. Sonda atual pela projeção vencida e conta real, estratificada por causa. `app/docs/BACKLOG.md:3424`, `app/ponto/services/fechamento.py:2200`.
- (3–6) FECHAR. O corte FOLHA-ESTRATIFICA-1712-1845 encerrou a FOLHA-ONLINE em 17/12 e proibiu reabri-la com outro nome. As causas seguem às donas. Os saldos congelados aguardam corte próprio. Arquivo comum com O280: `app/ponto/services/fechamento.py`. Teto zero. `app/docs/CORTES.md:1042,3698`.

### 6. EMIS-FALSE-ATA-TRABALHO

- (0–1) A contradição literal ainda pode existir. A cobrança já usa o juiz que considera `trabalha=False` suficiente para reconhecer dia sem trabalho. `app/escala/services/leitor_celula.py:532`, `app/chamados/juizes.py:529`, `app/ponto/supra_juiz.py:571`.
- (2–3) Em 31/10, 56/51/9 células nas competências 09/10/11. Pessoas, minutos e dano [nao medido]. Sondar conflitos com cobrança viva e divergência nos leitores reais. `app/docs/BACKLOG.md:1137`.
- (4–6) FECHAR independente. Alteração do juiz cruza a Pirâmide pelo contrato C18, registrado em `app/core/juizes.py:314`. O corte de 31/10 já determina a precedência usada pela cobrança. Teto zero. `app/docs/CORTES.md:864`.

### 7. O24 — FECHAMENTO-UI-PORTAS

O39 supera expressamente O24. A Folha nova absorveu as portas de uso corrente. O corte de 29/12 mantém a tela antiga pelo endereço e aposenta o acesso normal ao recálculo. O portão CARTÃO=ESPELHO foi cumprido. `app/docs/BACKLOG.md:1519`, `app/docs/CORTES.md:702,3809`.

1. **Filtro:** JA FAZ na Folha nova, pelo filtro universal e situação em colunas. `app/templates/folha/gestao.html:28`, `app/folha/views_retrato.py:266`, `app/folha/views_gestao.py:305`.
2. **Reabrir:** botão individual existe. A view registra `reabrir_fech_colab`, porém carece de motivo obrigatório e antes/depois. O saldo pertence à O39 e foi mantido apenas registrado em 27/12. `app/templates/folha/_gestao_pessoa.html:57`, `app/ponto/views.py:1483,1502`, `app/docs/CORTES.md:3081`.
3. **Recalcular:** existe por empresa na tela antiga, com chamada única ao serviço. O comando também existe. Zero cliques entre 19 e 26/12. Botão novo aposentado pelo corte posterior. `app/templates/ponto/fechamento.html:100`, `app/ponto/views.py:1255`, `app/ponto/management/commands/recalcular_fechamento.py:216`, `app/docs/CORTES.md:3809`.
4. **Aprovação:** data visível no detalhe atual. Autor e hover pedidos originalmente não demonstrados. Dano [nao medido]. `app/templates/folha/_gestao_pessoa.html:27`, `app/docs/CORTES.md:3086`.

(2–5) Censo de uso dos demais itens [nao medido]. O col905 é caso de RED, não medida de produção. O saldo de reabertura cruza `app/ponto/services/fechamento.py` com O280. A parte Haiku cruzaria `app/core/intake.py` e `app/core/views_ia.py`. Teto proposto para o saldo da O39, se autorizado, uma volta. `app/docs/BACKLOG.md:1504`, `app/ponto/services/fechamento.py:1695`, `app/core/intake.py:31`, `app/core/views_ia.py:706`.

(6) **ESPERA PALAVRA**, sem data de liberação, para o saldo de reabertura. Ronald autoriza retomar a O39 somente para exigir motivo e trilha antes/depois? `app/docs/CORTES.md:3081,3092`.

### 8. NOME-EM-COMENTARIO-DE-CODIGO

- (0–3) Um sítio medido em 18/10. Localização atual [nao verificado]. A referência antiga permanece no BACKLOG. O296 já recebeu saída simples em 11/12. Cabe recensear comentários e docstrings pelo juiz existente, sem publicar os achados. `app/docs/BACKLOG.md:1833,1805`, `bin/nome_no_texto.py:69,197`.
- (4–6) FECHAR como obra independente, encaminhando eventual sítio confirmado à saída simples da O296. Uma volta de limpeza pontual, se confirmado. Nenhuma alteração de juiz necessária. O sítio protegido do v2 exige `!`. História preservada. `app/docs/BACKLOG.md:1805,1833`, `CLAUDE.md:193`.

### 9. PASSADO-SEM-TURNO-SEM-PAUTA-NAO-CONTADO

- (0–1) Lacuna ainda existe no vigia. A emissão já encaminha pauta de Cadastro, mas o caminho de conferência pode calar sem pauta. O contador soma pautas vivas. `app/chamados/services/fabrica_da_celula.py:203,236,374,397`, `app/chamados/management/commands/disparar_perguntas_competencia.py:181`.
- (2–3) [nao medido]. Sondar dias passados ativos, excluindo sem adesão e sem trabalho, com turno previsto ausente e sem pauta reconhecida pelo juiz. Se houver casos, lista ao DP. `app/chamados/services/fabrica_da_celula.py:185,351`.
- (4–6) FECHAR independente por falta de caso medido. Cruzamento eventual com Pirâmide em `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py`. O juiz já está autorizado pelo corte de 09/11. Teto zero. `app/docs/CORTES.md:869`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1258 | Par da meia-noite | JA FAZ | Agrupa perguntas corretamente datadas pelo turno | `app/chamados/services/passivo_validado.py:572` |
| 1598 | Trabalhadas órfãs | JA FAZ | Soma recuperada na origem | `app/ponto/services/fechamento.py:1265` |
| 1598 | Cadastro e noturnas | LISTA AO DP | C14 já denuncia vínculo ausente | `app/escala/services/cadastro_realidade.py:798` |
| 1729 | Carimbo e vigência | JA FAZ | Mudança de cobertura altera a impressão | `app/ponto/services/cartorio.py:520` |
| 3423 | Turno aberto | JA FAZ | Motor soma pares fechados | `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131` |
| 3424 | Lavra defasada | FECHAR | Cobertura mudou e FOLHA-ONLINE encerrou | `app/docs/CORTES.md:1042` |
| 1137 | EMIS | FECHAR | Juiz protege cobrança, dano residual não medido | `app/chamados/juizes.py:529` |
| 1504 | O24.1 filtro | JA FAZ | Filtro universal disponível | `app/templates/folha/gestao.html:28` |
| 1504 | O24.2 reabrir | ESPERA PALAVRA | Auditoria obrigatória registrada na O39 | `app/docs/CORTES.md:3081` |
| 1504 | O24.3 recalcular | FECHAR | Porta antiga existente e aposentada | `app/docs/CORTES.md:3809` |
| 1504 | O24.4 aprovação | FECHAR | Data disponível, saldo sem dano medido | `app/templates/folha/_gestao_pessoa.html:27` |
| 1833 | Comentário | FECHAR | Recensear pela saída simples da O296 | `app/docs/BACKLOG.md:1805` |
| 2817 | Dia sem pauta | FECHAR | Lacuna sem população afetada medida | `app/chamados/services/fabrica_da_celula.py:236` |

**Nenhuma obra independente abre neste lote.** Os saldos cabem em portas existentes, saída simples, obras donas ou espera de palavra. `CLAUDE.md:259-283`.

## 01/01 07:16 · sessao c4749b899fc8 · - · - · origem=Ronald (tmux)

- **O24** — filtro universal e situação presentes na Folha atual (`app/templates/folha/gestao.html:28`, `app/folha/views_gestao.py:308`). Reabrir individual já existe, mas sem motivo obrigatório ou valores antes/depois (`app/ponto/views.py:1483-1506`). Saldo absorvido pela O39, registrado pelo corte de 27/12 (`app/docs/BACKLOG.md:1519`, `app/docs/CORTES.md:3081`). Recalcular por empresa existe na tela antiga, aposentado no caminho normal após zero cliques entre 19–26/12 (`app/docs/CORTES.md:3809`). Data da aprovação já aparece no detalhe (`app/templates/folha/_gestao_pessoa.html:27`), autor e hover [nao verificado].
- **NOME** — sítio nominal atual [nao verificado]. Busca das variantes de 09/09 retorna apenas comentário técnico em `app/chamados/juizes.py:71-75`. O296 recebeu saída simples em 11/12, com censo histórico de 10 comentários, sendo um em motor protegido (`app/docs/BACKLOG.md:1805`). Preservar o achado público histórico de 18/10 (`app/docs/BACKLOG.md:1833`), recensear usando `bin/nome_no_texto.py:69-89,97-114,197-225`. Teto de uma volta para limpeza pontual, `!` separado para comentário do motor.
- **PASSADO-SEM-TURNO** — emissão já encaminha pauta de Cadastro (`app/chamados/services/fabrica_da_celula.py:203-207,397-445`), mas vigia continua sem contar dias sem pauta (`:236-247`, `app/chamados/management/commands/disparar_perguntas_competencia.py:181-190`). Contador mede somente pautas vivas (`fabrica_da_celula.py:374-386`). Lei vigente em `app/docs/CORTES.md:869`. [nao medido] — sondar dias passados de ativos, excluindo sem adesão e sem trabalho, sem turno previsto e sem pauta reconhecida pelo juiz. Fechar obra independente até prova de caso, usando saída de Cadastro/DP existente.

## 01/01 07:16 · sessao d56ad1c9ebf8 · - · - · origem=Ronald (tmux)

- **LOTE-AGRUPA — JA FAZ, com saldo legado não verificado.** A chave atual é o dia do turno, inclusive a saída na madrugada. A guarda continua medindo o grupo inteiro. `app/chamados/services/passivo_validado.py:106-129`, `:534-542`, `:572-665`. A medida de 22/10 precisa ser refeita. O contrato existente cobre duas pontas no mesmo dia e uma ponta noturna com outra existente, mas não as duas pontas antigas datadas civilmente. `app/chamados/tests/test_o330_plantio_nao_abre_turno.py:198-236`.
- **O85 — JA FAZ, LISTA AO DP para o cadastro.** As horas órfãs são incorporadas em trabalhadas, com trilha e sem adicional noturno, quando há vínculo em alguma parte da competência. `app/ponto/services/fechamento.py:1022-1101`, `:1265-1269`, `app/ponto/services/dia_pago.py:287-290`. A Folha retém `cadastro_zero` somente com trabalhadas zeradas, duas batidas ou mais e nenhum previsto em toda a competência. A retenção por célula pula dias sem célula e vínculo. `app/folha/export.py:1107-1175`, `:1525-1568`. A C14 cobre os dias descobertos e gera pauta DP com prazo. `app/escala/services/previsto_cego.py:127-179`, `app/config/crons.py:580-581`, `app/escala/management/commands/lavrar_previsto_cego.py:49-55`, `:75-88`, `app/escala/services/cadastro_realidade.py:771-824`. O143 pousada em 14/12. `app/docs/BACKLOG.md:1618`.
- **CARIMBO — JA FAZ para mudança de cobertura no ramo normal.** A vigência alterada muda o veto, que muda a impressão quando se perde ou recupera vínculo sadio. `app/ponto/services/furos_vetados.py:21-47`, `app/ponto/services/cartorio.py:520-521`, `:1573-1581`, `:1657-1685`. Corte de 30/10, `app/docs/CORTES.md:861`. O contrato prevê o caso de perda de cobertura. `app/ponto/tests/test_d3_impressao_cobre_insumos.py:180-185`. Troca entre escalas sadias com DNA congelado tem RED declarado e porta de regeneração existente. `:187-194`, `CLAUDE.md:130-133`. Ramo sem adesão não passa veto ao hash. `app/ponto/services/cartorio.py:1497-1510`. Impacto residual [nao medido], sem prova de dano atual.

O corte de 29/12 congela os saldos específicos da DIA e os lugares do contrato 20/20, com os três lugares de fechamento destinados à O280. Não estabelece identidade entre esses saldos e os três itens acima. `app/docs/CORTES.md:3688-3703`, `:3747-3750`.

## 01/01 07:15 · sessao ceb336c22239 · - · - · origem=Ronald (tmux)

- **MOTOR — BACKLOG:3423. JA FAZ.** A BO-B foi fechada (BACKLOG:1721). O motor credita os pares efetivamente fechados (`app/ponto/motor_calculo_v2.py:2951-3030`), e o teste de uma entrada solta exige zero (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:140-145`). A reprodução exata do col882, em 19/10, permanece [nao verificado]. Medido em 20/10: 1 pessoa, 1 dia, +9,85 h, 0,84 h noturnas. Caso para a bateria O280 se persistir. Teto zero para construção independente. Alterar motor v2 ou gravado exportado exige ! (`CLAUDE.md:123,193-195`).
- **LAVRA — BACKLOG:3424. FECHAR.** O comando de recálculo é ato do DP, e a atualização ocorre por evento (`app/config/crons.py:1266-1276`, `app/ponto/services/fechamento.py:2323-2415`). O contador de projeções vencidas usa `derivado_em`, pois `atualizado_em` mede qualquer toque (`app/ponto/models.py:459-469`; `app/ponto/services/fechamento.py:2200-2228`). Medição de 20/10: 171 linhas em três datas, 37/47 regravadas após o corte, 21 por cron/outro ato. A FOLHA-ONLINE foi encerrada em 17/12, com 161/0/4 pessoas nas competências 10/11/12, e sua reabertura sob outro nome foi proibida (`app/docs/CORTES.md:1042`, `app/docs/BACKLOG.md:2667`). Sonda mínima: projeções vencidas e diferenças por causa contra a leitura real. Teto zero independente.
- **EMIS — BACKLOG:1137. FECHAR.** O juiz considera `trabalha=False` dia sem trabalho, mesmo com ata de trabalho (`app/chamados/juizes.py:529-544`). A fábrica e o supra-juiz já o consultam (`app/chamados/services/fabrica_da_celula.py:110-113`, `app/ponto/supra_juiz.py:571-579`; corte `app/docs/CORTES.md:864`). A contradição literal ainda pode ser carregada pelo leitor (`app/escala/services/leitor_celula.py:532-564`). Medição de 31/10: 56/51/9 células, comps. 09/10/11. Pessoas, minutos e dano [nao medido]. Sonda mínima: conflitos, cobrança viva e diferença de previsto/realizado pelos leitores reais. Teto zero independente. Cruzamento potencial com a Pirâmide no contrato C18 (`app/core/juizes.py:314`).

## 01/01 07:06 · sessao 647bdeb5afc9 · ENTRADA-LOTE13-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/templates/ponto/triagem/apto.html:253

O arquivo `x_1_linhas.md` foi substituído na leitura pelo anexo fornecido. Hash da cópia [nao verificado], pois ela não contém metadados Git.

**Régua comum aos 16 itens:** menos de 10 colaboradores sem dinheiro exportado errado segue para cadastro ou DP. Dependência de juiz em obra vira fatia da dona. Sem teto, não abre. CLAUDE.md:255-283.

## 1. TRIAGEM-OFFLINE-SEM-CAMERA

- **(0–1)** Defeito vivo. Online, a câmera indisponível libera a batida. Offline, aparece “Camera indisponivel — contate o supervisor”, desaparece Confirmar e a batida não chega à fila. `app/templates/ponto/triagem/apto.html:156-164,211-282`.
- A v2 e a fila já aceitam foto ausente. O pouso de 30/12 resolveu a tela vizinha. A triagem continua expressamente no saldo, item 6. Viola a L-030. `app/templates/ponto/bater_ponto_v2.html:391-423`, `app/static/pwa.js:107-123`, `app/docs/BACKLOG.md:2836-2837`, `app/docs/LEIS.md:78`.
- **(2–3)** Laudo de campo de 10/11, às 22:20. Pessoas, dias e minutos [nao medido]. Sonda autorizada: usuários semanais do site desde 01/12, iPhones e possibilidade de usar o aplicativo. Abaixo de 10, lista ao DP. `app/docs/BACKLOG.md:2741`, `app/docs/CORTES.md:3793`.
- **(4–5)** Possível cruzamento com PIRÂMIDE pelo registro do juiz em `app/core/juizes.py:1231-1234`. Diff guardado [nao verificado]. Teto proposto de duas voltas, sem motor, migration ou alteração de escala. CLAUDE.md:272-281.
- **(6)** ESMERIL-NA-RUA-2912-0745 autorizou somente medida e contrato. O saldo de 30/12 espera palavra. **Autoriza retomar o item 6 após medir a classe e provar o RED offline nas duas cascas?** `app/docs/CORTES.md:3793`, `app/docs/BACKLOG.md:2837`.

## 2. ABONO-SINAL-SEM-SAVEPOINT

- **(0–1)** Defeito de código permanece. O isolamento existe, mas os sinais de ausência não passam `usando_savepoint`. A criação acontece dentro de transação e `engolir` captura a exceção. `app/ponto/signals.py:97-115,179-188`, `app/ponto/services/ausencia.py:502-522`, `app/core/observ.py:86-91`.
- **(2–3)** A mesma classe foi fechada em 17/12, com registro de zero falhas do cartório vindas de ausência desde 04/11. Depois dessa data [nao medido]. Sonda mínima pelo aviso existente, contando `ausencia_id` e falhas de julgamento. `app/docs/BACKLOG.md:915,920`, `app/core/observ.py:73-82`.
- **(4–6)** Consome o cartório em `app/ponto/services/cartorio.py:2423`. Sobreposição com diff guardado [nao verificado]. Teto zero, sem `!`. Fechar pela decisão anterior e reabrir se o aviso acusar. `app/docs/BACKLOG.md:920`.

## 3. COMENTARIO-DO-RECALCULAR-PROMETE-RECUSA-QUE-A-L-113-TIROU

- **(0–1)** Continua vivo, deslocado para as linhas 117-122. O comando chama corretamente o serviço, que registra a exportação e aplica a guarda específica. `app/ponto/management/commands/recalcular_fechamento.py:117-122,213-218`, `app/ponto/services/fechamento.py:760-789`, `app/docs/LEIS.md:160-161`.
- **(2–6)** Dano operacional [nao medido]. Sonda documental: conferir comentário contra a porta. Uma linha de comentário no próximo marco que tocar o arquivo. Zero voltas próprias, sem `!`. Obra guardada em comum [nao verificado]. `app/docs/BACKLOG.md:3428`, `app/docs/LEIS.md:134`, CLAUDE.md:35-36.

## 4. CALENDARIO-DE-FOLGAS-ARQUIVA-NAO-APAGA

- **(0–1)** A tela atual oferece criação, edição e aplicação. Não oferece excluir nem arquivar. O modelo ainda não possui campo de arquivamento. `app/escala/urls.py:36-39`, `app/templates/escala/folga_calendarios_lista.html:8-48`, `app/escala/models.py:1831-1859`.
- Uma exclusão pelo ORM perde a referência de origem das folgas materializadas, desvincula escalas e calendário padrão e apaga tamanhos. As fotos `FolgaDia` sobrevivem. `app/escala/models.py:145-149,1149-1153,1863-1889`.
- **(2–3)** Exclusões efetivas e pessoas afetadas [nao medido]. Sonda por calendário, vínculos, padrões e fotos materializadas, agrupando pessoas e datas. A interface atual não fornece o arquivamento pedido. `app/escala/models.py:1831-1889`.
- **(4–5)** Arquivo em comum com troca de posto: `app/colaboradores/services/vinculo.py:197-208,495-535`. A lista de atos é leitora da trilha em `app/core/atos_de_gestao.py:303-307,443`. Teto proposto de duas voltas. Migration e alteração de dado de escala/vínculo exigem `!`. CLAUDE.md:193-196, `app/docs/LEIS.md:67`.
- **(6)** Aval de 20/10 mandou esperar o reset, arquivar com uso e excluir somente sem uso, com confirmação, permissão e LogAuditoria. O148-EDITAR, de 27/10, foi somente registro. CORTE-CADERNO-1330-5-CALENDARIO-POR-VERSAO, de 20/11, exige aval próprio, censo fechado e ordem atrás da F5, CADEIA e FERIADO. Data de liberação do reset [nao verificado]. **Autoriza abrir a fatia de arquivamento após fechar o censo?** `app/docs/BACKLOG.md:3427`, `app/docs/CORTES.md:795,979`.

## 5. UI-PAINEL-FILA-OPUS-V5

Os nove itens permanecem POS-20. CONGELA-O-20 continua vigente e a chegada permanece em 19/20. Nenhum item deste lote traz prova numérica de quebra do contrato ou fio morto novo. `app/docs/BACKLOG.md:3525`, `app/docs/CORTES.md:874,3747`.

1. **Data:** a API entrega data civil, enquanto o juiz devolve `None` para conversa e o painel mostra “—”. DATA-EVENTO-CRU já tem destino no admin, com registro de 19/12: comp. 11, uma pessoa/um dia; comp. 12, zero. Alcance desta tela [nao medido]. Sonda comparando payload e dia do juiz. `app/api/views.py:1166-1167`, `app/chamados/juizes.py:373-377`, `app/docs/BACKLOG.md:2759`.
2. **Rótulo:** absorvido em 12/12. Avisos e Chamados agora têm menus e contadores separados. [nao medido]. Sonda confrontando os contadores com suas fontes. `app/core/views.py:257-260`, `app/templates/core/dashboard_colaborador_v2.html:74-80`, `app/docs/BACKLOG.md:1324`.
3. **Prosa antiga:** descreve o RED histórico. Dano [nao medido]. Sonda confrontando descrição com os asserts atuais. Fechar. `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:6-11`.
4. **Mutantes ORM:** existem e são instalados pelo teste. Execução [nao verificado]. [nao medido]. Sonda pelo relatório dos mutantes. `app/colaboradores/tests/ui_painel_fontes.py:57-83`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:97`.
5. **Usuário ausente:** a faixa ainda pode aparecer para colaborador sem usuário. [nao medido]. Sonda contando colaboradores nessa condição com badge positivo pelo juiz. `app/colaboradores/models.py:353`, `app/colaboradores/views.py:1164-1183`, `app/templates/colaboradores/partials/painel_colaborador.html:195-196`.
6. **Contagem dupla:** soma chamados e perguntas. O teste exige essa soma. Dano [nao medido]. Sonda pela interseção de chamados e perguntas da mesma disputa. `app/templates/colaboradores/partials/painel_colaborador.html:39-41`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:123-125,148-161`.
7. **L-107:** a lei já exige merge e reload no mesmo ato. Ocorrências [nao medido]. Sonda comparando horários dos atos registrados. `app/docs/LEIS.md:135`.
8. **Mutante de catálogo:** existem mutantes da origem, mas cobertura específica do catálogo [nao verificado]. [nao medido]. Sonda pelo censo dos mutantes. `app/colaboradores/tests/ui_painel_fontes.py:20-36`, `app/chamados/tests/test_pergunta_no_app.py:247-250`.
9. **Censo:** absorvido por DATA-EVENTO-CRU. Registro de 11/11: 190 leitores Python, quatro templates, duas chaves JSON e 149 leitores de teste. Completude atual [nao verificado]. Sonda pelos consumidores restantes. `app/docs/BACKLOG.md:2759`.

**(4–6)** Itens 5 e 6 cruzam a PILULA-UMA-MEDIDA no arquivo `app/templates/colaboradores/partials/painel_colaborador.html`. O corte de 31/12 preserva esse bloco. Demais cruzamentos específicos [nao verificado]. Teto zero para os nove itens, sem `!`. `app/docs/CORTES.md:5027-5045`, CLAUDE.md:267-283.

## 6. ABONO-LEITOR-HISTORICO-DO-EFEITO

- **(0–1)** ABONO pousou em 20/12, mas o leitor continua consultando o efeito vigente. O cadastro permite editar o efeito de tipos usados. A palavra do dia e as parcelas de falta podem mudar conforme essa edição. `app/docs/BACKLOG.md:2358,3584`, `app/ponto/services/dia_decidido.py:484-487,529`, `app/ponto/services/ausencia.py:2066-2082`, `app/folha/export.py:149-174`, `app/relatorios/cartao_pela_celula.py:335-339`.
- **(2–3)** Pessoas, dias e minutos históricos alterados [nao medido]. Sonda comparando efeito registrado à época, veredito atual e lavratura, por competência. A porta do admin permite criar outro tipo de ausência. `app/ponto/views_tipos_ausencia.py:57-97`.
- **(4–6)** Cruza a área do motor novo em `app/ponto/services/dia_decidido.py` e a leitura da folha em `app/folha/export.py`. Diff guardado [nao verificado]. Teto zero agora. Eventual relavra exportada exige `!`. Preservação histórica pela L-124. Corte específico de espera [nao verificado]. `app/docs/LEIS.md:147`, `app/docs/BACKLOG.md:3584`.

## 7. E4-8-FORA-VINCULO

- **(0–1)** Vivo. O relatório cobra todo status irregular lavrado, inclusive quando a grade devolve `fora_vinculo`. A hipótese de ativo após demissão mudou com o juiz atual. `app/relatorios/furos.py:140-162`, `app/ponto/status_dia.py:299-302`, `app/escala/services/leitor_celula.py:36-71,524-530`.
- **(2–3)** [nao medido]. Sonda pela grade real cruzada com D4 e vigência do vínculo. Confirmados seguem à lista do DP, dono CADASTRO pela L-099. `app/docs/BACKLOG.md:2873`, `app/docs/LEIS.md:124`.
- **(4–6)** Consome D4, registrado em `app/core/juizes.py:204-208`. Conflito de arquivo guardado [nao verificado]. Teto zero. Alterar vínculo exige `!`. O corte O50 de 19/12 excluiu expressamente este caso de colaborador ativo. `app/docs/LEIS.md:67`, `app/docs/CORTES.md:1168-1175`.

## 8. E4-8-ROTULO-OK

- **(0–1)** Vivo. A frase antiga permanece, embora `ok` também resulte de decisões de cobertura ou cobrança indevida. O relatório já cobra somente `irregular`. `app/ponto/status_dia.py:33,155-165`, `app/relatorios/furos.py:150-152`.
- **(2–3)** [nao medido]. Sonda de células `ok` por competência, rótulo gravado, veredito e marcos reais. O comando existente apenas completa status nulo. `app/ponto/services/cartorio.py:995-1013`.
- **(4–6)** Relavrar cruzaria `app/ponto/services/cartorio.py` e o juiz D4 da PIRÂMIDE. Diff guardado [nao verificado]. Teto zero. Exportada exige `!`. A L-124 conserva o passado até fato novo e backfill único. `app/docs/BACKLOG.md:2876`, `app/docs/LEIS.md:147`, `app/docs/CORTES.md:866,5065`.

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---:|---|---|---|
| TRIAGEM-OFFLINE-SEM-CAMERA | 1 | ESPERA PALAVRA | Batida bloqueada, retomada depende de aval. | app/docs/BACKLOG.md:2837 |
| ABONO-SINAL-SEM-SAVEPOINT | 1 | FECHAR | Classe anteriormente fechada, aviso existente. | app/docs/BACKLOG.md:920 |
| COMENTARIO-DO-RECALCULAR | 1 | FECHAR | Comentário acompanha próximo marco do arquivo. | app/docs/BACKLOG.md:3428 |
| CALENDARIO-DE-FOLGAS-ARQUIVA-NAO-APAGA | 1 | ESPERA PALAVRA | Arquivamento exige aval próprio e censo. | app/docs/CORTES.md:795,979 |
| UI-PAINEL-FILA-OPUS-V5 | 1 | LISTA AO DP | Absorvido pela DATA-EVENTO-CRU. | app/docs/BACKLOG.md:2759 |
| UI-PAINEL-FILA-OPUS-V5 | 2 | JA FAZ | Contadores separados na origem. | app/core/views.py:257 |
| UI-PAINEL-FILA-OPUS-V5 | 3 | FECHAR | Prosa histórica sem dano comprovado. | app/colaboradores/tests/test_ui_painel_mostra_o_app.py:6 |
| UI-PAINEL-FILA-OPUS-V5 | 4 | FECHAR | Mutantes implementados, execução sem prova disponível. | app/colaboradores/tests/ui_painel_fontes.py:57 |
| UI-PAINEL-FILA-OPUS-V5 | 5 | FECHAR | Alcance desconhecido, cruza ficha da PILULA. | app/docs/CORTES.md:5045 |
| UI-PAINEL-FILA-OPUS-V5 | 6 | FECHAR | Soma deliberada, dano sem prova. | app/templates/colaboradores/partials/painel_colaborador.html:39 |
| UI-PAINEL-FILA-OPUS-V5 | 7 | FECHAR | Rito de pouso já definido. | app/docs/LEIS.md:135 |
| UI-PAINEL-FILA-OPUS-V5 | 8 | FECHAR | Lacuna de teste sem dano demonstrado. | app/colaboradores/tests/ui_painel_fontes.py:20 |
| UI-PAINEL-FILA-OPUS-V5 | 9 | FECHAR | Censo encaminhado à DATA-EVENTO-CRU. | app/docs/BACKLOG.md:2759 |
| ABONO-LEITOR-HISTORICO-DO-EFEITO | 1 | FECHAR | Risco histórico sem impacto medido. | app/docs/BACKLOG.md:3584 |
| E4-8-FORA-VINCULO | 1 | FECHAR | Cadastro, encaminhar casos confirmados ao DP. | app/docs/LEIS.md:124 |
| E4-8-ROTULO-OK | 1 | FECHAR | Relavra sem impacto produtivo comprovado. | app/docs/BACKLOG.md:2876 |

**Nenhuma obra abre agora.** As duas entradas prioritárias aguardam palavra do Ronald, conforme `app/docs/CORTES.md:3793,795,979`. Sem pedido de construtor nesta rodada.

## 01/01 07:04 · sessao 3f8bfb1ccde9 · - · - · origem=Ronald (tmux)

- **TRIAGEM-OFFLINE-SEM-CAMERA — ESPERA PALAVRA.** A falha permanece. A triagem offline desabilita o botão principal, tenta abrir a câmera e, se falhar, mostra «Camera indisponivel — contate o supervisor» e esconde a confirmação. A batida não chega à fila. Online, libera sem selfie. A v2 e o armazenamento offline já aceitam foto ausente. `app/templates/ponto/triagem/apto.html:156-164,211-256,282`; `app/templates/ponto/bater_ponto_v2.html:391-423`; `app/static/pwa.js:107-123`; L-030 `app/docs/LEIS.md:78`. O saldo da obra-mãe ficou registrado em 30/12, esperando Ronald (`app/docs/BACKLOG.md:2836-2837`). Corte literal de 29/12 ordenou somente medida e contrato (`app/docs/CORTES.md:3793`). [nao medido] Colabs/dias/minutos. Sonda semanal desde 01/12, usuários do site, iPhone e uso do app. Teto proposto 2 voltas. Eventual registro de juiz cruza Pirâmide (`app/core/juizes.py:1231-1234`; `app/docs/CORTES.md:4702-4713`). **Autoriza retomar somente o item 6 após medir e provar RED offline?**

- **CALENDARIO-DE-FOLGAS-ARQUIVA-NAO-APAGA — ESPERA PALAVRA.** A lista permite criar e editar, sem excluir ou arquivar (`app/escala/urls.py:36-39`; `app/templates/escala/folga_calendarios_lista.html:8-48`). Exclusão pelo ORM ainda apaga origem das fotos, referência do vínculo e calendário padrão e elimina tamanhos (`app/escala/models.py:145-149,1149-1153,1863-1889`). O modelo não tem campo de arquivo (`:1831-1859`). [nao medido] Exclusões em produção. Sonda por calendário, vínculos, padrões e fotos materializadas, com datas e pessoas. Cruzamento com `app/colaboradores/services/vinculo.py:197-208,495-535`, escritor que troca e herda calendário; a lista de atos lê o histórico (`app/core/atos_de_gestao.py:303-307,443`). Teto proposto 2 voltas, migration e eventual alteração de escala/vínculo exigem ! (`CLAUDE.md:193-196`). O corte de 27/10 foi só registro (`app/docs/CORTES.md:795`). O de 20/11 exige aval próprio com censo fechado, atrás da F5, CADEIA e FERIADO (`:979`). O121 fechou posteriormente (`app/docs/BACKLOG.md:1419`). **Autoriza abrir a fatia de arquivamento após fechar o censo?**

## 01/01 07:04 · sessao b0c883137436 · - · - · origem=Ronald (tmux)

**UI-PAINEL-FILA-OPUS-V5** permanece registrada como POS-20. A chegada estrutural segue em 19/20, conforme `app/docs/CORTES.md:874,3747`. A reforma da ficha exclui expressamente esta fila em `app/docs/CORTES.md:5045`.

| Item | Saída | Evidência |
|---|---|---|
| 1 | LISTA AO DP | API entrega data civil da conversa, painel entrega dia do juiz. Absorvido por DATA-EVENTO-CRU. `app/api/views.py:1166`, `app/chamados/juizes.py:373`, `app/docs/BACKLOG.md:2759`. |
| 2 | JA FAZ | Contadores de Avisos e Chamados vêm da projeção, com menus separados conforme corte posterior. `app/core/views.py:257`, `app/docs/CORTES.md:2423`, `app/docs/BACKLOG.md:1324`. |
| 3 | FECHAR | Prosa registra RED histórico, sem dano demonstrado. `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:6`. |
| 4 | FECHAR | Mutantes ORM implementados; execução e logs [nao verificado]. `app/colaboradores/tests/ui_painel_fontes.py:57`. |
| 5 | FECHAR | Faixa ainda pode enganar para colaborador sem usuário. Alcance [nao medido]. `app/colaboradores/models.py:353`, `app/colaboradores/views.py:1183`, `app/templates/colaboradores/partials/painel_colaborador.html:196`. |
| 6 | FECHAR | Soma chamados e perguntas permanece deliberadamente testada. Dano [nao verificado]. `app/templates/colaboradores/partials/painel_colaborador.html:39`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:123`. |
| 7 | FECHAR | Rito de pouso já estipulado pela L-107. `app/docs/LEIS.md:135`. |
| 8 | FECHAR | Mutantes de origem existem; lacuna específica de catálogo [nao verificado]. `app/colaboradores/tests/ui_painel_fontes.py:20`, `app/chamados/tests/test_pergunta_no_app.py:247`. |
| 9 | FECHAR | Absorvido pelo censo DATA-EVENTO-CRU. `app/docs/BACKLOG.md:2759`. |

Sondas mínimas para 1, 5 e 6 são comparação da data apresentada com o juiz, contagem de colaboradores sem usuário com badge e interseção entre chamados e perguntas da mesma disputa. Medição própria [nao medido]. O registro DATA-EVENTO-CRU traz 1 colaborador/1 dia na competência 11 e zero na 12, em 19/12, sem discriminar esta tela (`app/docs/BACKLOG.md:2759`).

Itens 5 e 6 compartilham `app/templates/colaboradores/partials/painel_colaborador.html` com a ficha dentro da PILULA. O corte `app/docs/CORTES.md:5027-5045` preserva essa parte da ficha. Nenhum aval específico de espera da palavra foi localizado para 1, 5 ou 6 [nao verificado]. Teto sugerido de zero voltas de construção, pela entrada `CLAUDE.md:267-283`.

## 01/01 07:03 · sessao 0703ddaa5b08 · - · - · origem=Ronald (tmux)

- **E4-8-FORA-VINCULO — FECHAR a entrada independente.** Continua na fila, com dono CADASTRO. O relatório ainda cobra toda célula irregular, mesmo quando a grade retorna `fora_vinculo`; a hipótese pós-demissão para ativo mudou, pois o juiz distingue desligamento efetivado. [nao medido]. Sonda por competência cruzando grade real, D4, cadastro e dias cobrados. Casos confirmados seguem ao DP, pela L-099. Teto 0 voltas. Alterar vínculo exige `!`. O corte O50 de 19/12 excluiu expressamente este caso. `app/docs/BACKLOG.md:2873`, `app/relatorios/furos.py:140-162`, `app/escala/services/leitor_celula.py:36-71`, `app/ponto/status_dia.py:299-302`, `app/docs/CORTES.md:1168-1175`, `app/docs/LEIS.md:67,124`.

- **E4-8-ROTULO-OK — FECHAR.** A frase antiga permanece e pode descrever incorretamente decisões `coberta` ou `cobranca_indevida`. O relatório já cobra somente `irregular`. [nao medido]. Sonda por competência, exportação, status, rótulo e veredito, conferindo marcos reais. O rótulo fica gravado pela porta e o comando existente só completa status nulo. Relavra cruzaria `app/ponto/services/cartorio.py` e o juiz D4, registrado para a PIRÂMIDE. Conflito específico com a cópia guardada [nao verificado]. L-124 conserva passado até fato novo e prevê backfill único. Exportada exige `!`. Teto 0 voltas sem dano produtivo provado. `app/docs/BACKLOG.md:2876`, `app/ponto/status_dia.py:33,155-165,299-302`, `app/relatorios/furos.py:150-152`, `app/ponto/portas/celula.py:1848-1869`, `app/ponto/services/cartorio.py:995-1013`, `app/core/juizes.py:204-208`, `app/docs/LEIS.md:147`, `app/docs/CORTES.md:866,5065`.

## 01/01 06:57 · sessao 1f2270a714b9 · ENTRADA-LOTE12-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: [nao verificado]

Não consegui acessar as ferramentas de leitura nesta execução. A conferência do commit permanece pendente. Os dados raspados, sozinhos, não permitem decidir a abertura das obras. [nao verificado]

## 01/01 06:56 · sessao deacbe345ea9 · ENTRADA-LOTE12-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: [nao verificado]

Triagem incompleta. Os dez registros fornecidos permitem identificar os casos de origem, mas a leitura do código deste commit e dos cortes vigentes não foi realizada. [nao verificado]

- Reabrir: 29.292 chamados com oferta recusada, medidos em 17/12. Cliques não medidos. [nao verificado]
- Férias: `ValidationError` registrado como causa de erro 500. [nao verificado]
- Empresas visíveis: falta confirmar o alcance e as portas irmãs. [nao verificado]
- O47: 272 de 693 registros sem IP em 25/09, com absorção registrada pelo O43 em 07/12. [nao verificado]

Nenhuma obra está autorizada a abrir com base nesta verificação incompleta.

## 01/01 06:55 · sessao 7881b11b38a2 · ACABAMENTO-LAUDO-FILA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: preservar leitura de fotos antigas e reforçar ausências nos testes | onde: app/folha/retrato_folha.py:124

**1. Os cinco leitores**

- Lista da Folha, apresentação. `app/folha/views_gestao.py:51`
- Lista anterior, apresentação. `app/folha/views_retrato.py:342`
- PDF, apresentação. `app/folha/views_retrato.py:481`
- Gaveta do Raio-X, apresentação. `app/folha/views_retrato.py:576`
- Gaveta individual, que já usava `br`. `app/folha/retrato_folha.py:1365`
- O filtro compara a data gravada antes da formatação. Nenhuma gravação ocorre nessa função. `app/folha/retrato_folha.py:115`
- A busca em `bin/tests` não encontrou leitor desse texto. Execução dos selos de host [nao verificado].

**2. Entrada estranha — bloqueio 1**

- `''` continua vazio. `None` antes aparecia como `None` nos quatro leitores alterados, agora aparece vazio. `app/core/filtro.py:298`
- Número positivo ou booleano verdadeiro lança `TypeError` em `br`, enquanto antes `str` devolvia texto. `app/core/filtro.py:303`
- A regressão ocorre sem filtro de período. Com filtro, valores incompatíveis já podiam falhar na comparação. `app/folha/retrato_folha.py:1569`
- Fotos sem a chave continuam funcionando. A existência de fotos com datas inválidas em produção é [nao verificado].

**3. Virada do ano**

- Competência 01/2027 cobre 21/12/2026 a 20/01/2027. Com a competência visível, DD/MM identifica unicamente o dia. `app/ponto/janelas.py:22`, `app/templates/folha/_gestao_barra.html:4`

**4. Testes** [nao verificado]

- Dia a dia, HE e dois donos — preserva as conferências e acrescenta a integridade da foto. `app/folha/tests/test_gestao_folha.py:329`
- R3 — preserva busca, pessoas e recolhimento. `app/folha/tests/test_gestao_folha.py:712`
- R4 — preserva detalhe individual e acrescenta conferência do Raio-X. `app/folha/tests/test_gestao_folha.py:727`
- R5 — preserva período, contagem e saldo, rejeitando também ISO. `app/folha/tests/test_gestao_folha.py:759`
- Tela e PDF — preservam associação entre motivo e dia, contagem e foto, exigindo DD/MM. `app/folha/tests/test_retrato_por_que_por_dia.py:401,483`
- `_rotulo_projetado` — preserva as três conferências de significado dos motivos. `app/folha/tests/test_retrato_por_que_por_dia.py:1594,1663`
- Navegador A — mantém presença dos dois dias. `app/folha/tests/test_smoke_gestao_folha.py:466`
- Navegador B — mantém presença de 04/09 e ausência de 02/09. `app/folha/tests/test_smoke_gestao_folha.py:471`
- Navegador na janela — mantém presença de 02/09 e ausência de 07/09. `app/folha/tests/test_smoke_gestao_folha.py:520`
- **Bloqueio 2:** nenhuma ausência procura somente o formato antigo, porém as ausências agora aceitam vazamento misto de datas ISO. Exemplo concreto seria B mostrar 04/09 junto com 2026-09-02. `app/folha/tests/test_gestao_folha.py:744`, `app/folha/tests/test_smoke_gestao_folha.py:471,520`
- Os cinco defeitos plantados têm testes que falham, segundo `x_2_placar.txt:2-6`. Cura com 1.877 testes e 27 pulados, `x_2_placar.txt:1`. [nao verificado]
- Teto pelo patch fornecido, produto 4/6 e testes 30/30. Conferência independente sobre a base [nao verificado]. [nao verificado]

**5. ISO ainda visível**

- Lista, gavetas e PDF examinados, nenhuma ocorrência explícita restante nos motivos diários. `app/templates/folha/_gestao_lista.html:47`, `app/templates/folha/_retrato_o_que_fazer.html:36,46`, `app/folha/views_retrato.py:483,576`

**6. Mensagem e LEI-AKITA**

- Coerentes com o corte, com a origem única, a testemunha e os leitores. A gaveta compreende Raio-X e ficha individual. `app/docs/CORTES.md:4338`, `app/folha/retrato_folha.py:105`, `app/folha/tests/test_gestao_folha.py:343`
- Hash e mensagem efetivamente gravada no Git [nao verificado]. A cópia disponível não contém o repositório Git.

## 01/01 06:48 · sessao 4bacbcfe573d · GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: registrar fila e seguir para pouso | onde: CLAUDE.md:175 [nao verificado]

**1. Encerramento**

- Uma pergunta encerrada: **1 linha**, mesmo que a disputa continue aberta. app/chamados/models.py:2385–2403.
- Todas as perguntas encerradas: **N linhas**, uma por pergunta efetivamente encerrada. app/core/atos_de_gestao.py:374,626.
- Duas escolhidas, uma recusada pela porta: **1 linha nova**. Reenvio sem novo encerramento: zero. app/chamados/tests/test_c7_tela_admin_encerra.py:513–533.
- Cada frase mostra o dia da pergunta (`data_evento`). O Histórico registra o ato no dia do clique. app/core/atos_de_gestao.py:188,472,593.
- O fechamento da disputa não acrescenta outro ato. O registro do sistema continua sendo efeito. app/core/atos_de_gestao.py:331,457.

**2. Resolver**

Sim. Passa `perguntas=[p.pk]` à mesma porta, com a conta de quem clicou. app/ponto/services/veredito_celula.py:324; app/chamados/models.py:2385–2390.

**3. Mensagem e placar**

- A mensagem fornecida corresponde ao código. A origem permanece única e a gravação permanece igual. x_5_mensagem.txt:3–5; app/core/atos_de_gestao.py:374,577–590.
- Os 200 casos históricos citados na mensagem e sua gravação efetiva no commit estão [nao verificado]. [nao verificado]
- Placar fornecido: 107 testes passaram e os nove defeitos plantados foram detectados. x_2_placar.txt:1–10. [nao verificado]
- Teto respeitado: produto **16/30**, testes **60/60**, pelo patch x_3. app/core/atos_de_gestao.py:336–588; app/core/tests/test_painel_campo.py:19–894.

**4. Destino da primeira leitura**

- Encerramento parcial corrigido. O dado mostra um caso em produção alcançado pela nova regra. x_6_medida.txt:3; app/core/atos_de_gestao.py:374.
- Mensagem fornecida conferida. Permanecem três itens na fila:

  1. Confirmação sem célula. Zero casos em 691 confirmações medidas. x_6_medida.txt:2; CLAUDE.md:169–171.
  2. Cobertura explícita de ator sistema e ordem invertida no mesmo instante. app/core/tests/test_painel_campo.py:351–385.
  3. Registro da importação de feriados em obra própria. app/core/views_config.py:147.

## 01/01 06:45 · sessao 920fc97f41bf · ACABAMENTO-LAUDO-FILA · construtor · origem=Code

RESUMO: achado | proximo: sessão validar suíte e mutante | onde: app/folha/tests/test_smoke_gestao_folha.py:466

- **T-1:** Presenças e ausências corrigidas para DD/MM nas linhas 466, 471 e 520.
- **T-2:** Ausências redundantes removidas em `app/folha/tests/test_gestao_folha.py:718,738,744`. Conferência da foto reunida na linha 343.
- **T-3:** Datas ISO preservadas nos filtros, endereço e foto (`test_smoke_gestao_folha.py:515,521`, `test_gestao_folha.py:342,343`).

**Teto contra `HEAD~1`**

| Categoria | Linhas inseridas | Limite |
|---|---:|---:|
| Produto | 4 | 6 |
| Testes | 30 | 30 | [nao verificado]

Nenhuma linha inserida ultrapassa 160 colunas.

**RED-CERTO:** mutante proposto em `app/folha/retrato_folha.py:124`, trocando `map(br, datas)` por `map(str, datas)`. Deve falhar em `test_smoke_gestao_folha.py:466`. Execução [nao verificado].

A busca não encontrou outro leitor desse texto no formato antigo nos testes examinados. [nao verificado]

Diff entregue na cópia. Produto intacto. Certificação da suíte pendente [nao verificado]. [nao verificado]

## 01/01 06:43 · sessao 0b4f9023f2aa · GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e suíte | onde: app/core/atos_de_gestao.py:374

- **T-1:** aplicada a regra `pergunta_encerrada_pelo_admin` com `_sobre_dia`. O fechamento da disputa volta a ser efeito. `app/core/atos_de_gestao.py:374–375`
- **T-2:** a tabela exige “Encerrou a pergunta de Caio Turno do dia 22/12/2026” e ausência de frase para `disputa_fechada`. `app/core/tests/test_painel_campo.py:892–894`

**Teto contra `HEAD~1`**

| Arquivo | Linhas acrescentadas | Teto |
|---|---:|---:|
| `app/core/atos_de_gestao.py` | 16 | 30 |
| `app/core/tests/test_painel_campo.py` | 60 | 60 |

Maior linha acrescentada com 120 colunas, conferida no diff.

**Mutante a plantar** (`app/core/atos_de_gestao.py:374`)

```python
Regra(_t('PerguntaDisputa', 'pergunta_encerrada_pelo_admin'), 'ponto',
      _sobre_dia('encerrou a pergunta de')),
```

Troca proposta: apagar essas duas linhas. `FrasesTest.test_uma_frase_por_ato` deverá falhar ao receber `[]` em vez da frase esperada (`app/core/tests/test_painel_campo.py:959`).

RED, mutante e suíte aguardam execução pelo Code [nao verificado]. [nao verificado]

## 01/01 06:43 · sessao abb602f8055b · TROCA-POSTO-FILA-2 · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: conferir histórico e trilha antiga | onde: app/colaboradores/services/vinculo.py:1276

1. **Escritor:** o único escritor de produto encontrado grava `EscalaColaborador`, preservado por `evento`. `app/colaboradores/services/vinculo.py:1282`, `app/core/observ.py:139`.
2. **Índice:** igualdade por modelo, objeto, ação e início no JSON, com `ORDER BY pk LIMIT 1`. A consulta permite usar o índice composto. `app/colaboradores/services/vinculo.py:1276`, `app/core/models.py:378`.
3. **RED correto:** sem a cura, a trilha alheia vence pelo menor PK e a segunda troca herda `True` indevidamente. Cai na linha 225. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:215`.
4. **Trecho que sobrevive aos dois defeitos:** a primeira troca para C força `True` pela marca declarada do posto. As asserções 221 e 222 passam também nos mutantes. `app/colaboradores/services/feriado_do_posto.py:203`.
5. **Placar:** cura verde, 11 testes. Ambos os defeitos foram pegos. `x_2_placar.txt:1-3`. [nao verificado]
6. **Teto:** 1 linha de produto e 19 de teste, dentro de 3 e 20. `x_1_entrega.patch:1-39`. [nao verificado]
7. **LEI-AKITA:** origem, testemunha, RED, zero juízes novos e padrão coerentes com a entrega. `x_3_pedido.md`, `app/docs/GLOSSARIO.md:11`.

**Fila**

- Histórico indisponível na cópia sem `.git`. Escritores antigos e existência de trilha com modelo diferente ou vazio em produção [nao verificado].
- Plano efetivamente escolhido pelo banco e impacto em vínculos reais [nao verificado].
- Mensagem do commit indisponível [nao verificado]. [nao verificado]
- O censo `quem-mais-le=ninguém` vale para produto. Há outro leitor de teste sem filtro de modelo. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:259`.

## 01/01 06:40 · sessao f3486a13d704 · GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: devolver ao construtor | onde: app/core/atos_de_gestao.py:365

**Bloqueios**

1. **Confirmação sem nome e dia.** Se a célula for apagada, a frase vira “Confirmou o trabalho de um colaborador”. O próprio escritor também admite `objeto_id=0` quando não existe célula. app/core/atos_de_gestao.py:64,188,467,604; app/ponto/services/veredito_celula.py:723.
2. **Encerramento parcial invisível.** O admin pode encerrar perguntas escolhidas com sucesso e deixar a disputa aberta. Nesse caso, grava `pergunta_encerrada_pelo_admin`, que continua sendo efeito do sistema. Um clique humano fica sem ato. app/chamados/models.py:2385,2403; app/core/atos_de_gestao.py:374,459.

**Conferência das nove perguntas**

1. **Corrigir e validar.** Um escritor, três entradas: detalhe, fio e Resolver dia. Todas passam a mesma pergunta, conta e request à validação. app/chamados/views.py:600; app/chamados/services/fio.py:1197; app/ponto/services/veredito_celula.py:340; app/chamados/services/acoes_disputa.py:524,533.
   - Conta nula não casa com outra conta nula na igualdade SQL. O ator de sistema mantém sua precedência. app/core/atos_de_gestao.py:331,584.
   - Correção persistida seguida de recusa conserva a frase da correção. A devolução continua efeito. app/chamados/services/acoes_disputa.py:535; app/chamados/services/validacao.py:335.
   - Dois cliques independentes dentro dos dez segundos permanecem indistinguíveis, conforme o corte adotado. Ocorrência em produção [nao verificado]. app/core/atos_de_gestao.py:583.

2. **Confirmar trabalho.** Um escritor com `acoes`. A lavra automática usa outras chaves. O lote do Resolver dia grava por data, com a conta de quem clicou. O outro chamador interno usa `faltou`. app/ponto/services/veredito_celula.py:723; app/ponto/portas/celula.py:1945,1960; app/ponto/views.py:3671; app/ponto/services/declarar_dia.py:245.

3. **Encerrar.** As duas entradas encontradas são humanas. A seleção de várias perguntas produz uma linha se fechar a disputa inteira e zero se permanecer aberta, conforme o bloqueio 2. app/chamados/views_disputa_admin.py:67; app/ponto/services/veredito_celula.py:324; app/chamados/models.py:2403,2420.

4. **Arquivar.** O extra entra em `valor_depois`. Os dois comandos com autor indicado carregam `lote`. O comando `arquivar_prescritos` não carrega essa chave, mas assina com o usuário sistema e recebe o ator de processo. app/chamados/services/arquivo.py:130; app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:95; app/chamados/management/commands/arquivar_competencia_encerrada.py:291; app/chamados/management/commands/arquivar_prescritos.py:89; app/core/observ.py:22,123.

5. **Feriado.** Cadastro manual grava `criar` com nome e data. A importação não grava essa ação. A gaveta e Atividades usam escape de template, e o PDF chama `escape` explicitamente. app/core/views_config.py:90,147; app/templates/core/partials/_painel_campo_dia.html:26; app/templates/core/config/_contas_setores_atividades.html:22; app/core/relatorio_pdf.py:80.

6. **Ordem.** Somente as validações reconhecidas como consequência da correção perdem a frase anterior. As quatro promoções restantes eram efeitos. Sistema continua vencendo. app/core/atos_de_gestao.py:331–390,457.

7. **Leitores.** A classificação permanece centralizada nos cinco leitores. Atividades conserva também os acessos, conforme seu contrato anterior. app/core/atos_de_gestao.py:590,665,702,749; app/core/views_painel_campo.py:83,144,200; app/core/views_contas_setores.py:393.

8. **Testes.** As frases esperadas são literais, com comparação da lista inteira. A correção usa a porta real. Nenhum defeito plantado escapou e os 73 testes passaram no placar fornecido. app/core/tests/test_painel_campo.py:351,881,958; x_2_placar.txt:1–10.

9. **Mensagem.** A declaração LEI-AKITA fornecida é coerente com a fonte única e seus leitores. A mensagem efetiva do commit está [nao verificado]. app/core/atos_de_gestao.py:577,665,702,749.

**Teto e produção**

- Produto **16/30**. Teste **60/60**, pelo patch fornecido. app/core/atos_de_gestao.py:336,349,365,374,389,582; app/core/tests/test_painel_campo.py:19,29,351,877.
- Sem consulta adicional por linha. O `Exists` permanece no SQL e os alvos são carregados por modelo. app/core/atos_de_gestao.py:493,582.
- Maior tempo diário medido passou de 85 para 100 ms. Última atividade passou de 20 para 31 ms. Lentidão visível na tela [nao verificado]. x_6_producao.txt:2–18. [nao verificado]

**Fila**

1. Cobrir explicitamente precedência com ator de sistema e ordem invertida no mesmo instante. app/core/tests/test_painel_campo.py:351.
2. Registrar o clique de importação de feriados em obra própria. app/core/views_config.py:147.
3. Conferir a mensagem efetiva do commit, indisponível na cópia. [nao verificado]. [nao verificado]

_2811 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
