# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 08:30** · publicado em **18/12/2026 08:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 08:30 · sessao f2bc08d49606 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: curar as clausulas decididas, sondar a chegada à pausa e fechar a lacuna do desconto parcial | onde: app/docs/CORTES.md:708

## 0. Caso de origem

O corte `CASO-DE-ORIGEM-1812-0825` não consta da cópia disponível. A identificação exata da pessoa, do dia e da competência que motivaram a abertura da obra permanece [nao verificado].

O antecedente nominal comprovável é **col638, 13/08 e 18/08/2026**, escala 187, intervalo fixo de 90 minutos, flag False. O gabarito histórico é 451 e 448 minutos trabalhados, respectivamente, com zero HE e zero indenização. Competência individual [nao verificado]. `app/ponto/tests/test_juiz_batida.py:4-12,35-41,81-104`, `app/docs/BACKLOG.md:1507`.

A c62 tende a corrigir esse antecedente quando a janela cadastrada está integralmente dentro do par efetivo. A melhora individual na sombra permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2).

**Sonda necessária:** recuperar o caso nomeado no corte, ler o DNA do dia, vínculo, flag, pausa cadastrada, batidas reconhecidas, pares efetivos e comparar trabalhado, HE50, HE100, intra e pontualidade antes/depois, pela função real. `app/docs/LEIS.md:79-82,113,154`, `app/docs/BACKLOG.md:2903`.

## 1. Flag True, até 4 h, intervalo com horário

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710 + L-031: indenização zero quando o dia foi interrompido antes de chegar à pausa.** O piso legal é zero e nenhuma pausa exigível naquele dia foi suprimida. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`, `app/escala/models.py:6-20`.

**LACUNA residual:** pausa contratual com horário efetivamente alcançado dentro das quatro horas.

- L-031 manda indenizar somente o suprimido, mas não determina expressamente o devido nesse caso.
- O complemento da L-031 estabelece o devido cadastrado para pausa **batida a menor**.
- O corte de 17/12 responde expressamente à pausa sem horário e protege o dia interrompido que não chegou à pausa.

`app/docs/LEIS.md:79-80`, `app/docs/CORTES.md:708`.

**Motor:** a cópia anterior não indenizava esses pares curtos. A c62 restringe `dia_curto_sem_batida` à duração sem horário e pode calcular 60 minutos devidos mesmo com apenas 34 minutos trabalhados. `app/ponto/motor_calculo_v2.py:3068-3089,3530-3556` (cópia), `app/ponto/motor_calculo_v2.py:2033-2041,2123-2176` (x_2).

O anexo registra seis dias, dois colaboradores e 360 minutos acrescidos em intra. A possibilidade concreta de gozar a pausa nesses dias está [nao verificado]. `x_1_laudo_e1.md:14-22`.

**Cura mínima e RED:** garantir devido e indenização zero nos dias interrompidos antes da pausa, incluindo 34, 180 e exatamente 240 minutos, com cadastro fixo e flag True. Preservar o cálculo do déficit quando houve pausa batida. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-80`.

## 2. Pausa cadastrada fora do par ou parcialmente dentro dele

**DECIDIDO PELA LEI L-032: a parcela correspondente à pausa cadastrada nunca pode gerar HE por si mesma.** O excedente efetivo continua sendo apurado. `app/docs/LEIS.md:82`, `app/docs/BACKLOG.md:1507`, `app/ponto/motor_calculo_v2.py:2018-2056`.

### (a) O dia alcançou a pausa

**DECIDIDO PELA LEI L-032: descontar o cadastro integral quando a pausa era aplicável e havia possibilidade de gozá-la**, mesmo sem batida completa. `app/docs/LEIS.md:82`, `app/docs/BACKLOG.md:2903`, `app/docs/CORTES.md:708`.

**LACUNA:** quando o par começa depois da janela ou alcança somente parte dela, a geometria por si só não estabelece essa possibilidade.

- L-032 determina o desconto cadastrado, mas não define proporcionalidade.
- O corte de turno curto proíbe descontar a pausa impossível de gozar, mas não define a oportunidade parcial.
- L-093 limita a pontualidade, sem arbitrar a duração descontável.
- L-131 estabelece o destinatário do déficit, sem arbitrar a duração descontável.

`app/docs/LEIS.md:82,113,154`, `app/docs/CORTES.md:708`.

A c62 escolhe exclusivamente a interseção. Para intervalo cadastrado de 60 minutos e interseção de 30, desconta 30. Com intra zero, `_limite_com_suprimido` deixa de recompor o limite, permitindo HE indevida. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2), `app/ponto/motor_calculo_v2.py:2018-2056` (cópia).

### (b) A pessoa saiu antes da pausa

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710: não descontar a pausa que a pessoa não teve como tirar.** `app/docs/CORTES.md:708`.

A c62 já devolve interseção zero nesse caso. A eventual indenização da flag True segue a exigibilidade do intervalo naquele dia, conforme a resposta 1. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2).

**RED:** entrada 08h, saída 11h, pausa 12h–13h, flag False: 180 minutos trabalhados, zero desconto de intervalo e zero indenização. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`.

### (c) Dois pares com pausa no vão

**DECIDIDO PELA LEI L-031 + L-032 + L-131: quando o juiz reconhece o vão como pausa, contabilizar o gozo uma única vez e lançar eventual déficit no período sucessor ao último vão reconhecido.** `app/docs/LEIS.md:79-82,154`.

A c62 já utiliza os vãos reconhecidos para calcular o gozo e atribuir a indenização. A pausa situada em um vão que o juiz não reconheceu exige estabelecer sua natureza [nao verificado]. `app/ponto/motor_calculo_v2.py:2123-2176` (x_2).

**REDs:**

- 08–12 e 13–17, devido 60, vão reconhecido de 60: trabalhado 480, indenização zero.
- 08–12 e 12:20–16:20, devido 60, vão reconhecido de 20: trabalhado 480, indenização 40 no segundo período.
- Caso 15 da matriz: indenização distribuída em `0/0/30`.

`app/docs/LEIS.md:79-82,154`.

### Cura mínima de B2

Aplicar a regra da pausa no dia julgado, pelo escritor existente, conciliando desconto, previsto e realizado. O recorte geométrico existente continua necessário para pausas efetivamente batidas. `app/ponto/motor_calculo_v2.py:2098-2120,2018-2056`, `app/docs/LEIS.md:82`.

O anexo relata sete dias com aumento de HE50, 299 minutos, e 23 dias com desconto parcial, 897 minutos. A classificação individual entre pausa alcançada, saída precoce, vão e ausência de declaração permanece [nao verificado]. `x_1_laudo_e1.md:27-36`.

## 3. Flag False, até 4 h, pausa com horário

**DECIDIDO PELA LEI L-032 + INTERVALO-TURNO-CURTO-1712-1710:** se o dia terminou antes da pausa, conta inteiro. Se alcançou a pausa cadastrada e pôde gozá-la, desconta o cadastro. A oportunidade parcial permanece na lacuna da pergunta 2(a). `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

A c62 desconta a interseção independentemente das quatro horas quando existe horário fixo. O corte de quatro horas foi implementado exclusivamente para duração sem horário. `app/ponto/motor_calculo_v2.py:2123-2150` (x_2).

**REDs:**

- 09–13, pausa 13–14: 240 minutos.
- 09–13, pausa 10–11 aplicável: 180 minutos.
- Ambos com flag False e indenização zero.

`app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-82`.

## Fecho pela LEI-PELO-CODEX

A política da flag e do desconto cadastrado está decidida pelo V2 e pelo L031-E-PARADAS-0312-1150. `app/docs/PROMPTS.md:2901,3419`, `app/docs/BACKLOG.md:2903`.

O registro INTERVALO-LEIS-1-4-2611 confirma que as quatro perguntas foram respondidas, mas suas respostas literais estão [nao verificado]. `app/docs/PROMPTS.md:3026`.

Restam duas escolhas de alcance para decisão humana:

- Pausa fixa alcançada em jornada de até quatro horas com flag True: devido zero ou devido contratual. Dos seis dias apontados, quantos pertencem a essa hipótese [nao verificado].
- Pausa fixa parcialmente alcançada: desconto integral ou proporcional, preservada a proibição de HE decorrente da própria pausa. Custo individual de cada opção [nao verificado].

`app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`, `app/docs/PROMPTS.md:3719`.

Nenhum arquivo criado, editado ou apagado.

## 18/12 08:29 · sessao 67568ee3632d · ORDEM-VIVA-1712-1320 · leitura · origem=Code

RESUMO: achado | proximo: medir a entrada da O156 | onde: app/docs/BACKLOG.md:1605

**Uma candidata de produto com arquivos livres, mas nenhuma com entrada integralmente comprovada pelo dado recebido.** A O156 tem corte anterior e defeito ainda identificável. Falta confirmar o impacto atual exigido pela regra de entrada. `CLAUDE.md:233-239`.

## O156 — CARTÃO SOMA O EXIBIDO

1. **JÁ FAZ?** Parcialmente. A coluna Trabalhado inclui trabalho normal, folga trabalhada e folga-feriado. O badge Trabalhadas lê somente a parcela normal. A apresentação ainda arredonda cada linha separadamente. `app/ponto/services/dia_pago.py:944`, `app/relatorios/cartao_pela_celula.py:105`, `app/relatorios/pdf_espelho.py:438`, `app/relatorios/pdf_espelho.py:677`.

2. **QUANTO AFETA?** Medida registrada de 325/520 colaboradores, com diferença de 1.757,97 horas. Impacto atual [nao verificado]. `app/docs/BACKLOG.md:1605`.

3. **CABE NA ORIGEM?** Sim. Publicar os minutos de apresentação e sua soma na projeção do espelho, usando `pago_do_dia`, conforme o corte existente. `app/ponto/services/espelho.py:842`, `app/docs/PROMPTS.md:667`.

4. **ARQUIVOS:** `app/ponto/services/espelho.py`, `app/relatorios/pdf_espelho.py`, `app/relatorios/services.py` e `app/relatorios/tests/test_pdf_realizado_do_dia.py`. Nenhuma coincidência pelo x_2 recebido. Estado vivo das raias [nao verificado].

5. **! OU LEI NOVA?** Dispensáveis para o escopo de apresentação já autorizado. A condição de preservar os números existentes exige conferência antes da construção. `app/docs/BACKLOG.md:1605`, `app/docs/LEIS.md:67`.

6. **CENSO dos valores de apresentação envolvidos:**

Escritores da projeção:

- app/ponto/services/dia_pago.py:944 — composição do pago diário.
- app/ponto/services/espelho.py:842 — publicação de `pago_h`.
- app/ponto/services/espelho.py:940 — soma do relógio.
- app/relatorios/cartao_pela_celula.py:105 — total da folha.
- app/relatorios/cartao_pela_celula.py:165 — parcela de folga trabalhada.

Leitores:

- app/relatorios/pdf_espelho.py:438
- app/relatorios/pdf_espelho.py:677
- app/relatorios/services.py:167
- app/templates/ponto/espelho.html:50
- app/ponto/management/commands/e6_oraculo.py:266
- app/folha/porta_export.py:254
- app/folha/porta_export.py:557
- app/folha/porta_export.py:572

Consumidores do coletor:

- app/folha/services/rescisao.py:104
- app/relatorios/management/commands/cartao_x_txt_divergentes.py:63
- app/relatorios/management/commands/pdf_x_espelho_divergentes.py:73
- app/relatorios/management/commands/diff_pdf_x_espelho.py:75

Censo textual dos sítios identificados. Consumidores dinâmicos externos à cópia [nao verificado].

**RED pela regra**, derivados do corte `app/docs/CORTES.md:386` e de `app/docs/PROMPTS.md:667`:

- Dois dias de 1h01 exibidos devem totalizar 2h02.
- 8h normais, 2h de folga e 1h de folga-feriado devem totalizar 11h exibidas, preservando a classificação das parcelas.
- Dia sem lavratura sustentada conserva o traço. `app/ponto/services/dia_pago.py:935-938`.
- Conferir arredondamento único, igualdade entre PDF e drill e preservação dos números gravados. `app/relatorios/tests/test_pdf_realizado_do_dia.py:126`.

## Candidatas anteriores descartadas

| Obra | Motivo |
|---|---|
| HJ-091-REJEITADA-SOBREVIVE-A-JANELA | 18 candidatos, zero sequências comprovadas. Exclusão ainda ignora o estado. `app/docs/BACKLOG.md:743`, `app/ponto/services/ausencia.py:1641` |
| RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER | Informação incompleta, mas a origem consta no x_2. `app/ponto/services/ausencia.py:573` |
| COPIAR-TIPO-PERDE-HORARIO | Defeito persiste, zero perdas comprovadas nas 11 cópias. `app/escala/services/cadastro_tipo.py:391`, `app/docs/BACKLOG.md:828` |
| COBPARC-FILA-V8-PARCIAL-JUSTIF | Defeito persiste, impacto [nao verificado]. `app/escala/utils.py:1331`, `app/ponto/supra_juiz.py:419` |
| E3-GRADE-SUBTIPO-FOLGA | Subtipo ainda achatado, impacto [nao verificado]. `app/escala/utils.py:1342`, `app/ponto/status_dia.py:141` |

**JA FEITAS — baixáveis:** LEI-DESLIGADO-NAO-TRAVA (`app/folha/export.py:1341`) · RC1-3-FRACAO-14, texto (`app/templates/ferias/agendar.html:10`) · LANCAR-AUSENCIA-AFASTA-DESLIGADO (`app/ponto/views.py:2637`) · TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA (`app/escala/views_wizard.py:108`) · UI-EDITOR-CAL-REPETIR-CONFIRMA (`app/templates/escala/folga_calendario_editar.html:124`) · BUG-PAR-F6-EXPORTADO (`app/ponto/janelas.py:102`) · UI-VINCULO-MOSTRA-O-CALENDARIO (`app/colaboradores/views.py:311`) · AUSENCIA-EFEITO-PELO-ESTADO (`app/ponto/views.py:2420`) · TERMOMETRO-GRAVA-SEM-TRILHA (`app/colaboradores/services/vinculo.py:1094`) · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA (`app/ponto/admin.py:19`) · E4CAL-CARD-LE-NUCLEO (`app/templates/colaboradores/partials/_calendario_grade.html:176`) · GRUPO-1-DATA-SAIDA-ESPERADA (`app/escala/utils.py:1001`) · FASE-12X36-SEM-PAPEL-DA-ATA (`app/ponto/management/commands/censo_fase_12x36.py:180`) · API-NAO-TEM-PORTA-DE-ANEXAR-EM-AUSENCIA-EXISTENTE (`app/api/views.py:3109`) · O101 (`app/colaboradores/views.py:208`) · O12 (`app/relatorios/pdf_espelho.py:256`) · O13 (`app/ponto/services/espelho.py:483`) · O14 (`app/api/views.py:1418`) · O22 (`app/ponto/services/ausencia.py:1480`) · O25 (`app/ponto/services/espelho.py:45`) · O108 (`app/ponto/services/espelho.py:1165`) · O154 (`app/escala/views.py:241`) · O169 (`app/ponto/services/cluster_espurio.py:78`) · UI-PILULAS-QUEBRAM-LINHA (`app/templates/colaboradores/partials/_calendario_grade.html:84`).

**Decisão:** reservar a O156 como próxima candidata. Liberar o construtor após confirmar a medida de entrada. `CLAUDE.md:233-239`.

## 18/12 08:29 · sessao 0c76f7499af6 · CASO-DE-ORIGEM-1812-0825 · verificador · origem=Code

RESUMO: verde | proximo: Codex leitura das obras abertas de BO e DEPENDENCIA-PUXA para a frase da petrea | onde: CLAUDE.md:303 [nao verificado]

## 1. Compatibilidade com a lei viva

O corte complementa a LEI-AKITA 13, que já exige escrever o caso com a resposta pela regra antes do código. É autorizado pela L-117 por ser corte literal do Ronald. `CLAUDE.md:39-45`, `app/docs/LEIS.md:140`.

A ressalva é a L-114, que reserva à bateria pela regra a certificação do cálculo. A sonda específica do caso na sombra pode ser exigida como portão adicional de conduta, preservando a certificação pela bateria e pelas propriedades fixas. `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`.

A ordem passa a ser:

1. **PRONTO** — escrever o `CASO-DE-ORIGEM` com pessoa, dia, competência e resultado esperado pela regra, antes da construção. Nas obras abertas de BO, preencher agora por Codex leitura e listar no RELATO. `x_1_aval.txt:1` (anexo), `CLAUDE.md:39-45`.
2. **LACO (c)** — começar pela sonda do caso na sombra, medir se melhorou, medir QUANTO AFETA e então decidir entre continuar, reduzir ou redesenhar. Sem melhora, voltar ao caso antes de outra volta. `CLAUDE.md:212-221`, `app/docs/CORTES.md:706`.
3. **PERGUNTA DE DESENHO** — começar pela mesma sonda e depois formular a pergunta com números no topo do RELATO. `.claude/skills/paradas-e-avais/SKILL.md:20-28`, `x_1_aval.txt:1` (anexo).
4. **Opus final** — inteira verde primeiro. O opus começa pela sonda e prossegue com a conferência exigida. `.claude/skills/cura-e-selos/SKILL.md:50-57`, `x_1_aval.txt:1` (anexo).

## 2. Quem constrói a frase hoje

**O construtor designado é o Codex, mas a construção precisa esperar o pouso da PETREA-CODEX-1212-0945.** A VIGÊNCIA determina expressamente essa dependência. O opus confere pelo rito de mão única, com opus final completo e APROVA-DIFF. `CLAUDE.md:297-305`. [nao verificado]

A recusa ainda existe nesta cópia:

- `bin/codex_pergunta.sh:285` — `CLAUDE.md` consta em `PROIBIDOS`, tag `p_claudemd`.
- `bin/codex_pergunta.sh:355-366` — o inventário retorna rc 3 diante de caminho proibido.
- `bin/codex_pergunta.sh:1133-1139` — o wrapper recusa a volta.
- `app/docs/BACKLOG.md:2966` — a fatia do wrapper continua registrada como aberta.

Aplica-se `DEPENDENCIA-PUXA` à escrita da frase. O levantamento das obras abertas de BO pode andar imediatamente, conforme o aval. `.claude/skills/fila-e-dossie/SKILL.md:35`, `x_1_aval.txt:1` (anexo).

**Selos envolvidos**

| Selo | Risco |
|---|---|
| `bin/tests/test_claude_md_regras_preservadas.sh` | Vermelho se desaparecer nome ou linha de lei congelada. Atualizar as referências existentes no mesmo commit da nova regra. Linhas 10-11, 116-128. |
| `bin/tests/test_lei_akita.sh` | Vermelho se a seção deixar de ter 13 itens numerados ou perder a linha de conduta. Linhas 44-47. |
| Teto de tamanho | Há registro da meta de 45.500 bytes em `app/docs/BACKLOG.md:3383`. O selo de tamanho vigente é [nao verificado]. O ODOMETRO-DE-REGRAS consta como encerrado em `app/docs/BACKLOG.md:967`. |

Resultado de execução dos selos [nao verificado].

## 3. Frase proposta

Inserir **depois de `CLAUDE.md:45`**, dentro do item 13, antes do bloco L-110 literal para a troca de motor.

> Toda obra nascida de BO, laudo ou caso concreto tem no PRONTO a linha `CASO-DE-ORIGEM: <pessoa, dia, comp> -> <resultado pela regra>`, portao ate o pouso. O LACO (c), toda PERGUNTA DE DESENHO e todo opus final comecam pela sonda do caso de origem na sombra: melhorou? Se nao melhorou, a obra se afastou do problema e, antes de mais uma volta, volta-se ao caso. [nao verificado]

Fonte da redação — `x_1_aval.txt:1` (anexo).

## 4. Skills

Nenhuma das três exige duplicar a frase.

- **cura-e-selos** já remete ao LACO e ao PRINCIPIO. `.claude/skills/cura-e-selos/SKILL.md:50-57`.
- **paradas-e-avais** disciplina o registro e a liberação da pergunta de desenho. `.claude/skills/paradas-e-avais/SKILL.md:20-39`.
- **fila-e-dossie** disciplina a abertura do dossiê e seus pré-requisitos. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

O CLAUDE.md e as skills constituem um único texto de lei, cuja regra é atualizada onde mora. `CLAUDE.md:312-315`.

**Pronto efetivo:** frase pousada e casos registrados nas obras abertas de BO [nao verificado], conforme `x_1_aval.txt:1` (anexo).

Conferência somente em leitura. Uma janela de leitura do selo de regras preservadas excedeu o limite solicitado, alcançando 153 linhas.

## 18/12 08:25 · sessao 1dede19fa1bf · - · - · origem=Ronald (tmux)

Na faixa 924–1249, nenhuma obra de produto demonstrou simultaneamente defeito atual, impacto suficiente e liberdade de arquivos, conforme CLAUDE.md:233-239.

- **COBPARC-FILA-V8-PARCIAL-JUSTIF** — defeito presente, arquivos livres, impacto [nao verificado]. A cobertura impede o ramo da justificativa em `app/escala/utils.py:1331-1387`, e `app/ponto/supra_juiz.py:419-424` mantém a cobrança do restante.
- **E3-GRADE-SUBTIPO-FOLGA** — defeito presente, impacto [nao verificado]. `app/escala/utils.py:1342-1344` achata a ausência, `app/ponto/status_dia.py:141-142` devolve ausência, embora `app/ponto/precedencia.py:62-63` classifique ambos os subtipos como folga.

**JA FEITAS:** JUSTIFICATIVA-ADMIN-FORA-DA-PORTA (`app/ponto/admin.py:19`, `app/core/admin.py:59-65`); E4CAL-CARD-LE-NUCLEO (`app/templates/colaboradores/partials/_calendario_grade.html:176-212`); V-FASE-AS-OF-UNIVERSO (`app/ponto/management/commands/censo_fase_12x36.py:109-111`); FASE-12X36-SEM-PAPEL-DA-ATA (`app/escala/services/fase_12x36.py:68-75`, `app/ponto/management/commands/censo_fase_12x36.py:180`); GRUPO-1-DATA-SAIDA-ESPERADA (`app/escala/utils.py:1001-1004`, `app/escala/servico_jornada.py:508-509`); API-NAO-TEM-PORTA-DE-ANEXAR-EM-AUSENCIA-EXISTENTE (`app/api/urls.py:83`, `app/api/views.py:3109-3117`).

## 18/12 08:25 · sessao 0b7a6d0da3bc · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: obter ! complementar para B e D | onde: CLAUDE.md:189-192

## 1. Alcance do aval

O trecho decisivo do aval é **“HE de jornada longa nasce pendente pela janela da HE (motor_calculo_v2.py:1748 e :1927, janela_he.py:173)”**. (`x_1_aval_literal.txt:1`)

| Sítio da t10 | Autorizado? | Fundamento |
|---|---|---|
| B — `janela_he.py:375` | **Não** | O aval nomeia `janela_he.py:173`. |
| D — Comercial `motor_calculo_v2.py:3636` | **Não** | O aval nomeia `:1748` e `:1927`. |
| D — Comercial `motor_calculo_v2.py:3712` | **Não** | Mesma delimitação literal. |
| D — Partido `motor_calculo_v2.py:3263` | **Não** | Mesma delimitação literal. |
| D — Partido `motor_calculo_v2.py:3440` | **Não** | Mesma delimitação literal. |

A LEI-AKITA 9 determina alcance literal. A PARADA 2 exige `!` para intervenção no motor e regra de negócio fora do pedido. (`CLAUDE.md:31-32`, `:119`, `:189-192`)

A expressão “(B) proibida” do aval refere-se à opção apresentada ao Ronald. O caso de teste B tem sua própria questão contratual. (`x_1_aval_literal.txt:1`, `x_2_diff_t10.txt`, teste `test_B_saida_desligada`) [nao verificado]

## 2. B — Saída desligada

**A ausência de pendência é o contrato escrito do cadastro.**

- O cadastro prevê ativação independente da janela de saída. (`app/colaboradores/models.py:94-107`)
- O leitor da célula atribuída e `pontas_do_relato` respeitam a saída desligada. (`app/ponto/janela_he.py:252-253`, `:284`, `:343-344`, `:368-369`)
- O teste existente exige ausência de pendência de saída quando desligada. (`app/ponto/tests/test_janela_he_saida.py:377-384`)

A L-097 estabelece que nenhuma HE nasce sozinha e corrige o padrão cadastral para piso zero e saída ligada. Registra expressamente o problema histórico dos 9 minutos de antecipação somados aos 6 de prorrogação. A janela continua sendo cadastro por empresa. (`app/docs/LEIS.md:117`)

A t10 cria uma incompatibilidade entre cálculo e publicação.

| Minutos | Caso B da t10 |
|---|---:|
| Trabalhados | 780 |
| Base da HE | 660 |
| HE paga | 0 |
| Pendência publicada | 0 | [nao verificado]
| **Excedente indisponível para decisão** | **120** |

Fonte: `x_3_r_construtor_t10.md:11`.

**Sim, os 120 minutos somem da vista do admin como HE decidível.** O trabalhado permanece registrado. O aviso CADASTRO x REALIDADE é insuficiente para alimentar os consumidores da pendência. (`app/ponto/services/espelho.py:746-762`, `:810`, `app/folha/porta_export.py:543-556`)

Também perdem essa informação:

- Retrato lavrado da HE pendente e Gestão de HE. (`app/ponto/services/he_pendente_lavrado.py:71`, `:96-115`, `app/ponto/services/gestao_he.py:9`)
- Contador `he_pendente`, classificação dos dias acima do limite sem decisão e portão do export, conforme seu cadastro. (`app/folha/porta_export.py:190-201`, `:556`, `:717-727`, `:781-788`, `:894-905`)

O x_5 informa zero minutos simulados pela causa janela desligada. A incidência efetiva dessa regressão na frota permanece [nao verificado].

## 3. D — Agregação diária do Comercial

**Sim. O Comercial compara a soma das bases dos dois pares com o previsto de um único dia.** (`app/ponto/motor_calculo_v2.py:3625`, `:3676-3701`)

A herança já atribui os dois pares ao dia 16. A candidata corrige a data consultada para autorização, mas cada par continua recebendo sua própria base de jornada. A classificação mensal recalcula a HE sobre a soma. (`app/ponto/motor_calculo_v2.py:2663-2691`, `:2742-2744`, `:3619-3633`)

Na fixture do x_3:

| Operação | Minutos |
|---|---:|
| Base do primeiro par | 480 |
| Base do segundo par | 480 |
| Soma das bases | 960 |
| Limite diário | 480 |
| **HE paga indevidamente** | **480** |

A divisão resultante é 120 HE50 e 360 HE100. (`x_3_r_construtor_t10.md:12`, `app/ponto/motor_calculo_v2.py:3701-3715`)

**Col879 passa pelo Comercial?** [nao verificado]. O x_5 descreve 480 + 1.287 = 1.767 minutos trabalhados, enquanto a fixture tem 1.707. O dado fornecido omite o `tipo_base` e a classe efetivamente instanciada. A fábrica determina o motor pelo cadastro e pela geometria. (`x_1_sonda.jsonl:1`, conforme x_5 fornecido, `app/ponto/motor_calculo_v2.py:3928-3994`)

### Cura mínima

A origem da duplicação está no acumulador diário e na comparação com o limite único, respectivamente `:3636` e `:3712` da t10 (`:3625` e `:3701` na cópia).

Com janela vigente e sem autorização do dia pago, a contribuição da base herdada deve consumir somente o saldo disponível da jornada diária. No exemplo, a primeira base já consumiu os 480 minutos. O saldo para a segunda é zero. (`app/ponto/motor_calculo_v2.py:3625`, `:3701`)

A cura precisa publicar também os 480 minutos excluídos adicionalmente. A pendência total da fixture passa de 747 para 1.227 minutos. Deve manter coerentes os minutos e o instante da base, pois existem leitores além das rubricas mensais, inclusive o banco de horas. (`app/ponto/motor_calculo_v2.py:1976-1992`, `:3734-3747`)

**Muda dias sem par herdado?** O predicado restrito à diferença entre dia do juiz e dia pago exclui esses dias da intervenção direta. Reflexos em totais semanais, DSR e banco precisam ser conferidos [nao verificado].

O Partido exige conferência própria, pois soma trabalhado integral e tem ramo semanal que também consome essa soma. (`app/ponto/motor_calculo_v2.py:3252`, `:3429`, `:3446-3476`)

## 4. D cabe integralmente nos sítios autorizados?

**Não**, preservando os contratos atuais.

A janela classifica cada par contra seus marcos. A duplicação nasce posteriormente, quando o Comercial agrega as bases pelo dia remunerado. (`app/ponto/motor_calculo_v2.py:1715-1737`, `:3625`, `:3701`)

Três alterações aparentemente pequenas seriam insuficientes:

- Trocar o marco geométrico pelo dia pago violaria a L-097, que fixa o marco no dia do turno do juiz. (`app/docs/LEIS.md:117`)
- Zerar toda base herdada poderia excluir minutos necessários para completar uma jornada cujo primeiro par foi parcial. (`app/ponto/motor_calculo_v2.py:3625`, `:3701`)
- Acumular a jornada dentro do clipador duplicaria o cálculo diário existente. (`CLAUDE.md:11-16`)

É necessário ampliar o `!` para alcançar a agregação na origem. (`CLAUDE.md:189-192`)

## 5. A, C, E e F podem pousar sozinhos?

**Não há fundamento para liberar o pouso parcial da t10.** [nao verificado]

O diff compartilhado cria a regressão demonstrada em B. Retira 120 minutos da HE paga sem disponibilizá-los para decisão. D continua pagando 480 minutos na fixture mensal. (`x_3_r_construtor_t10.md:11-12`)

Mesmo restaurando especificamente a guarda da saída desligada, há um contraexemplo de C a conferir:

- Marco às 23h50, saída às 01h30, janela ligada, teto cadastrado de 180 minutos. A cauda tem 100 minutos, abaixo do teto de jornada longa.
- A candidata recorta a base, preserva o trabalhado e pode deixar de emitir o relato necessário à publicação caso a célula de saída esteja fora do raio da grade.

Isso decorre do predicado de aviso da t10 e da exigência de uma célula ou relato para publicar a pendência. (`x_2_diff_t10.txt`, `motor_calculo_v2.py:1950-1957` da candidata, `app/escala/utils.py:660-668`, `:692-696`, `app/ponto/janela_he.py:279-280`, `:355-369`). Execução desse contraexemplo e sua incidência na frota [nao verificado].

O diagnóstico verde de A, C, E e F isoladamente não satisfaz o portão de pouso. O princípio bloqueia regressão criada pela volta, dinheiro errado e dúvida pendente. (`CLAUDE.md:162-174`) [nao verificado]

## 6. Pergunta ao Ronald

Ronald, B e D exigem ampliação do !. (`CLAUDE.md:189-192`)  
Opção 1 — Autoriza mudar o contrato da saída desligada, seus leitores e as agregações Comercial/Partido? Custo de novos REDs, censo e medição de impacto.  
Opção 2 — Mantém o aval literal e estaciona a t10 sem pouso? Custo de adiar a cura dos casos pendentes. [nao verificado]

---

**Conferência:** referências da cópia lida, com os deslocamentos da t10 identificados quando pertinentes. Hash Git da cópia, inteira, impacto em produção e competências exportadas [nao verificado].

## 18/12 08:24 · sessao 8f61de127069 · - · - · origem=Ronald (tmux)

Entre as linhas 825–923, nenhuma obra de produto comprovadamente livre para construção.

- UI-EDITOR-CAL-L7-TEXTO-FIXO ainda existe em `app/templates/escala/folga_calendario_editar.html:48,131,153`. A L7 exige texto proveniente da fonte do juiz (`app/docs/LEIS-UI.md:77`), envolvendo `app/escala/folgas.py:43` e `app/escala/views.py:330`, ambos no x_2.
- RECUSA-DO-ADMIN ainda devolve informação incompleta (`app/ponto/services/ausencia.py:573,756`), mas conflita com x_2 e aguarda outras obras (`app/docs/BACKLOG.md:826`).
- COPIAR-TIPO ainda perde campos (`app/escala/services/cadastro_tipo.py:391`), porém tem zero perdas comprovadas em 11 cópias e está absorvida (`app/docs/BACKLOG.md:828`).
- PENDENCIA-SEM-JUIZ-3 permanece parcialmente aberta (`app/chamados/services/painel.py:316,333`), dependente de QUARENTENA (`app/docs/BACKLOG.md:919-921`).

**JÁ FEITAS:** TELA-6X1 (`app/templates/escala/wizard_tipo_escala.html:263,482`, `app/escala/views_wizard.py:80,108`); UI-EDITOR-CAL-REPETIR-CONFIRMA (`app/templates/escala/folga_calendario_editar.html:124`, `app/templates/core/_dialogo.html:123`); BUG-PAR-F6-EXPORTADO (`app/ponto/janelas.py:102`, `app/ponto/registro_batida.py:208`, `app/chamados/services/validacao.py:689`); UI-VINCULO-MOSTRA-O-CALENDARIO (`app/colaboradores/views.py:311`, `app/templates/colaboradores/partials/painel_vinculo.html:198`); AUSENCIA-EFEITO-PELO-ESTADO (`app/ponto/services/dia_decidido.py:520`, `app/ponto/views.py:2271,2379,2420`); TERMOMETRO-GRAVA-SEM-TRILHA (`app/colaboradores/services/vinculo.py:1094,1102`).

## 18/12 08:24 · sessao 7565203ddcd0 · - · - · origem=Ronald (tmux)

B é um contrato cadastral expresso. A saída desligada impede a publicação tanto na célula atribuída quanto no relato do motor. `app/ponto/janela_he.py:252-253,284,343-344,368-369` e `app/ponto/tests/test_janela_he_saida.py:377-384`.

O t10 rompe esse contrato ao retirar 120 minutos da HE paga sem publicá-los como pendência. A perda alcança o retrato lavrado, a Gestão de HE e o portão de exportação. `app/ponto/services/espelho.py:746-762,810`, `app/ponto/services/he_pendente_lavrado.py:71,96-115`, `app/folha/porta_export.py:556,717-727`.

Mesmo restaurando a guarda da saída desligada, C pode ocultar pendência quando a cauda excede o raio da grade, mas fica abaixo do teto de saída cadastrado e do teto de jornada longa. O leitor também conserva uma única ponta por sentido, podendo descartar a segunda cauda de um dia com dois pares. `app/escala/utils.py:660-668,692-696`, `app/ponto/turnos.py:73-91`, `app/ponto/janela_he.py:397-410`, diff x_2, `motor_calculo_v2.py:1950-1957`. Execução desses casos adicionais [nao verificado].

## 18/12 08:23 · sessao c9b5b64daf05 · - · - · origem=Ronald (tmux)

- **D permanece vermelho.** O Comercial agrega 480 + 480 na mesma data remunerada, zera a HE individual e recalcula 960 − 480 = 480 min de HE, distribuídos em 120 HE50 e 360 HE100. `app/ponto/motor_calculo_v2.py:3619-3633,3676-3715`, `x_3_r_construtor_t10.md`, teste D mensal.
- A cura começa no acumulador da base por dia e no limite diário, `app/ponto/motor_calculo_v2.py:3625,3701` (candidata `:3636,:3712`). Com janela vigente e decisão não autorizada, limitar a base herdada ao saldo da jornada ainda disponível. Preservar a autorização, a dobra e os demais dias. Os 480 min excedentes também precisam da testemunha e do recorte correspondente da base para evitar crédito indevido em banco e divergência com o oráculo. `app/ponto/motor_calculo_v2.py:1976-1992,3734-3747`, `app/ponto/calculador/alimentacao.py:169-175`.
- **Não existe cura integral apenas nos sítios nomeados**, preservando a lei e os contratos atuais. A L-097 manda situar o marco no dia do juiz. A janela trabalha por par e o Comercial recalcula a HE sobre a soma diária. Transferir o marco para a véspera alteraria essa autoridade, enquanto acumular a jornada nos clipadores duplicaria o juiz diário. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1715-1737,2659-2691,2742-2744,3625,3701`, `CLAUDE.md:11-16,31-32,189-192`.
- O Partido soma trabalhado integral e dispõe de classificação semanal que pula o limite diário. Uma alteração exclusivamente nas rubricas diárias deixaria esse caminho vivo. `app/ponto/motor_calculo_v2.py:3250-3252,3405-3429,3446-3476`.
- Col879 tem 1.767 min na sonda, enquanto a fixture tem 1.707 min. A passagem do caso real pelo Comercial permanece [nao verificado]. A fábrica distingue geometria (`tipo_base`) de ciclo, inclusive redirecionando partidos contínuos que cruzam a meia-noite ao `Motor12x36ComEscala`. `x_1_sonda.jsonl:1` conforme x5 fornecido, `app/ponto/motor_calculo_v2.py:3928-3994`.

## 18/12 08:23 · sessao a05110465aa4 · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: examinar a fila a partir da linha 825 | onde: app/docs/BACKLOG.md:824

**Nenhuma candidata livre entre as linhas 739 e 824.**

- HJ-091-REJEITADA-SOBREVIVE-A-JANELA: defeito potencial persiste. A exclusão por FK ignora o estado da ausência. São 18 colaboradores candidatos, zero sequências provadas. Preservar rejeição exige lei. `app/ponto/services/ausencia.py:1641`, `app/ferias/services.py:742`, `app/docs/BACKLOG.md:743`.
- CAL09-FILA: chaves sem consumidor de produção e comentário antigo. Impacto de produto [nao verificado]. `app/colaboradores/services/calendario.py:855`, `app/templates/colaboradores/partials/_calendario_grade.html:126`.
- FRAC5-MINIMO-5 aguarda corte Ronald. `app/docs/BACKLOG.md:799`.
- RC1-4, RC1-6 e JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO cruzam arquivos em voo, conforme x_2 e `app/docs/BACKLOG.md:801`, `app/docs/BACKLOG.md:803`, `app/docs/BACKLOG.md:784`.

**JA FEITAS:** LEI-DESLIGADO-NAO-TRAVA (`app/folha/export.py:1341`); RC1-3-FRACAO-14, texto (`app/templates/ferias/agendar.html:10`); LANCAR-AUSENCIA-AFASTA-DESLIGADO (`app/ponto/views.py:2610`, `app/ponto/views.py:2637`, `app/colaboradores/services/colaborador.py:67`); O-OUTBOX (`app/ponto/portas/celula.py:1499`, `app/chamados/reconciliador.py:1545`, `app/config/crons.py:429`); CONTRATO-20-LASTRO-E-ORFAS (`app/config/crons.py:781`, `app/config/crons.py:1662`).

PARIDADE-ABSOLVIDAS-168 tem comando de devolução pela porta (`app/chamados/management/commands/bug_par_103.py:53`, `app/chamados/management/commands/bug_par_103.py:106`). A execução efetiva do passivo permanece [nao verificado].

## 18/12 08:19 · sessao 3ef99ca23570 · MOTOR-LE-O-TURNO · construtor · origem=Code

**PAREI: ! MOTOR-LE-O-TURNO — t10**

A candidata está parcial. Dois bloqueios exigem ampliação do aval:

- **B:** HE paga zerada, mas o leitor descarta a pendência de 120 minutos com a janela de saída desligada (`app/ponto/janela_he.py:375`).
- **D:** a classificação mensal do Comercial ainda gera 120 min de HE50 e 360 min de HE100 na linha herdada (`app/ponto/motor_calculo_v2.py:3636`, `:3712`).

A herança de seis horas foi preservada (`app/ponto/motor_calculo_v2.py:2702`).

### Resultado diagnóstico

| Execução | Resultado |
|---|---|
| BASE | 10 falhas por asserção, controles E/F verdes |
| Candidata | 9 testes verdes, 2 vermelhos | [nao verificado]
| Mutantes | 16 falhas por asserção |
| Selos vizinhos | Bloqueados pela ausência de Django |

Evidências e diffs nomeados em [r.md](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:47).

Os mutantes restauram o pagamento automático pela L-084, as pontas cruas, o corte do trabalhado, a ausência do aviso, a base crua após a meia-noite, a autorização de D+1 sobre D e a alteração indevida do feriado. Também exercitam a propagação do dia remunerado, a pendência e a vigência. [Lista completa](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:121).

A proibição de `git commit` foi respeitada. Os hashes dos arquivos e a linha LEI-AKITA estão registrados em [r.md](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:26). [nao verificado]

**Certificação pelo Code e impacto em produção:** [nao verificado].

## 18/12 08:01 · sessao 17a838f9bc1c · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: localizar saída individualizada já existente da rodada 4, se houver [nao verificado] | onde: x_1_saida_rodada4.txt:3

**Bloqueio:** falta a chave individual `(competência, PK do colaborador)` nos objetos `2026-10.r4_residuo` e `2026-12.r4_residuo`. O JSON apresenta contagens, minutos e atributos agregados, sem identificação individual dos colaboradores ou respectivas empresas. (`x_1:3`)

| Comp. | ID do colaborador | Empresa | Minutos absolutos por campo (agregados) | Atributos presentes | Causa |
|---|---|---|---|---|---|
| 2026-10 — 13 FN (`x_1:3`) | [nao verificado] | [nao verificado] | `horas_trabalhadas`: 1.565,4 · `minutos_abonados`: 1.014 · `saldo_banco_horas`: 610,2 · `horas_saida_antecipada`: 570,6 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`: 236,4 cada · `horas_atraso`: 60,6 · `horas_intra_indenizada`: 60 · `horas_noturnas`: 0,6 | `regua_classe_do_vinculo_alterada`: 9 · `foto_de_vinculo_fora_dos_campos_comparados`: 9 · `ramo_executado_pontualidade_no_motor_comercial`: 9 · demais conforme contagens em `atributos_dos_falsos_negativos` | em aberto |
| 2026-12 — 4 FN (`x_1:3`) | [nao verificado] | [nao verificado] | `horas_trabalhadas`: 3.259,2 · `horas_intra_indenizada`: 14,4 | `regua_classe_do_vinculo_alterada`: 4 · `foto_de_vinculo_fora_dos_campos_comparados`: 4 · `ramo_executado_folga_trabalhada_sem_marco_da_janela`: 3 · `jornada_fechada_ate_4h_sem_pausa_batida`: 2 · demais conforme contagens em `atributos_dos_falsos_negativos` | em aberto |

**Conferência dos totais**

| Comp. | FN confirmados | Individualizados | Pendentes de identificação |
|---|---:|---:|---:|
| 10 (`x_1:3`) | 13 | 0 | 13 |
| 12 (`x_1:3`) | 4 | 0 | 4 |
| **Total** | **17** | **0** | **17** |

Os totais fecham quantitativamente. A lista individual ao DP permanece inviável com os anexos fornecidos, pois faltam as PKs e a associação dos minutos e atributos a cada pessoa-competência. (`x_1:3`, `x_2_le_estrat_4.md:8`, `x_2_le_estrat_4.md:10`)

## 18/12 08:00 · sessao aae67f435681 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: registrar os DESENHOS, ensaiar os dois pousos e despachar a opcao A ao Codex construtor | onde: .claude/skills/paradas-e-avais/SKILL.md:35

## (1) UI-SETAS-CLASSE — verde [nao verificado]

- **Solta o B3.** A linha literal `DESENHO` satisfaz o reconhecedor quanto à obra, à lei `juiz unico`, à pergunta e ao sítio existente. Deve entrar no topo do RELATO, com a parada marcada RESPONDIDA. (`bin/disjuntor.py:1122-1145`, `.claude/skills/paradas-e-avais/SKILL.md:35-38`)
- O juiz `destino_volta` existe, está declarado e recebe o Referer quando solicitado, submetendo-o à validação. A tag `voltar` consulta esse juiz. (`app/core/respostas.py:80-93`, `app/core/juizes.py:763-764`, `app/core/templatetags/nav_extras.py:41-45`, `app/docs/CORTES.md:689`)
- A explicação sobre a reprovação anterior ao CLEAR é compatível com a leitura dos verificadores da sessão pelo disjuntor. A cura efetiva de s4 a s11 permanece [nao verificado]. (`bin/disjuntor.py:1436-1454`)

## (2) PORTA-DO-EXPORT-SEM-BECO — verde [nao verificado]

- **Solta o B3 pelo DESENHO do Ronald.** A aprovação automática de árvore anteriormente reprovada sofre veto, enquanto a liberação literal por DESENHO dispensa a vinculação à árvore. (`bin/disjuntor.py:1595-1604`, `bin/disjuntor.py:1993-2013`)
- O sítio `app/docs/LEIS.md:117` existe. Seu item 2 ainda contém a redação anterior. O corte posterior determina expressamente a retenção exclusiva do colaborador com HE acima do limite e sem decisão. A emenda F8 deve entrar com o pouso. (`app/docs/CORTES.md:703`, `app/docs/BACKLOG.md:2513`)
- Os juízes indicados pelo corte existem. `classificar_export` decide a entrada no TXT e `dias_acima_do_limite_sem_decisao` identifica os dias pendentes. (`app/folha/export.py:876-885`, `app/folha/porta_export.py:205-239`)
- Aprovação c9b, identidade da árvore e os 18 dias retidos constam do dado fornecido [nao verificado].

### Rito de pouso dos itens (1) e (2) [nao verificado]

- Registrar as liberações no topo, observando a condição de linha nova e posterior ao disparo. A soltura efetiva do estado do B3 permanece [nao verificado]. (`bin/disjuntor.py:1993-2013`)
- Ensaiar sobre a main, resolver conflitos e certificar a árvore resultante pela inteira do pouso, com comparação antes do commit. (`.claude/skills/raias-e-pouso/SKILL.md:18-19`, `:41-50`, `.claude/skills/suite-e-pistas/SKILL.md:18`)
- Fazer o opus final da UI-SETAS após a inteira, por ser mão única segundo o escopo informado em `folha/`. (`CLAUDE.md:159-174`, `.claude/skills/cura-e-selos/SKILL.md:50-57`)
- Exigir `APROVA-DIFF` se o diff final alcançar caminhos guardados ou a pétrea. A incidência concreta depende dos diffs das duas raias [nao verificado]. (`bin/disjuntor.py:2567`, `:2578-2590`, `CLAUDE.md:301-307`)
- Cumprir o smoke de clique do Ronald nas duas cascas quando incidente a L-072, e registrar o smoke após o deploy. (`app/docs/LEIS.md:101`, `.claude/skills/front-ui/SKILL.md:15-16`, `.claude/skills/raias-e-pouso/SKILL.md:74-77`)

## (3) MOTOR-LE-O-TURNO — verde para a opção A [nao verificado]

O `!` é explícito e cobre os três sítios nomeados. A opção A cumpre a L-097 e o corte que transforma jornada longa em aviso. O novo aval autoriza a intervenção no motor dentro desse escopo. (`CLAUDE.md:119`, `:189-192`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:710`)

**Cura mínima por sítio**

| Sítio | O que deve fazer |
|---|---|
| `app/ponto/motor_calculo_v2.py:1748-1758` | Impedir que a saída da janela pela L-084 transforme jornada longa em HE automática. Preservar trabalhado, dispensa de penalidade de pontualidade e aviso CADASTRO x REALIDADE. Conferir também a saída equivalente em `:1790-1813`. |
| `app/ponto/motor_calculo_v2.py:1927-1934` | Impedir o escape das pontas cruas pela janela de saída desligada e assegurar que a autorização corresponda ao dia da jornada efetivamente remunerada. Preservar as decisões válidas e a vigência do cadastro. |
| `app/ponto/janela_he.py:173-191` | Preservar a saída real após a meia-noite para trabalhado e noturno, classificando como pendente a HE excedente sem decisão. A base da HE precisa respeitar essa separação no chamador (`app/ponto/motor_calculo_v2.py:1944-1948`, `:1975-1992`). |

A cura cabe na MENOS-E-MAIS mediante correção dos caminhos existentes da janela, aproveitando a base de HE, as decisões e os avisos existentes. (`CLAUDE.md:175-180`, `app/ponto/motor_calculo_v2.py:1825-1837`, `:1975-1992`)

**Alcance sobre as causas de x_4**

| Causa informada [nao verificado] | Alcance da opção A |
|---|---|
| L-084 — col988, 1.185,43 min | Coberta pelo caminho `motor_calculo_v2.py:1746-1758`. |
| RAMO2 (b) — col924 e col934, 1.443,51 min | Coberta pela separação de trabalhado e HE em `janela_he.py:183-191` e `motor_calculo_v2.py:1944-1948`. |
| DecisaoHE — col879, 747 min | Coberta pelo objetivo do aval, com ressalva obrigatória sobre o dia da decisão. |
| Dobra de feriado — col129, 1.296 min | Fora da cura. A L-097 tem emenda expressa para pagamento direto do feriado pelo ciclo. (`app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1037`, `:2002-2016`) |

**Ressalva do col879:** a janela consulta a decisão pelo dia do juiz, enquanto o cálculo mensal pode mudar o dia remunerado pela herança de até seis horas. O RED precisa provar a coerência entre autorização e dia remunerado. Corrigir apenas os retornos das pontas cruas pode deixar essa causa viva. Se a cura exigir ampliar o escopo para a herança do dia, cabe delimitar o `!`. (`app/ponto/motor_calculo_v2.py:1719`, `:1837`, `:2663-2691`, `:2742-2744`, `CLAUDE.md:189-192`, `app/docs/BACKLOG.md:2538`)

A sonda informa zero minutos pela causa janela desligada. Os minutos de x_4 são simulados e sua condição de minutos efetivamente novos permanece [nao verificado].

**Quem constrói:** Codex construtor, em cópia própria, com RED, mutantes, verificação, inteira e opus final independente. O motor saiu expressamente dos proibidos do wrapper. Eventual correção de `app/config/crons.py` pertence ao opus. (`CLAUDE.md:278-284`, `:293-307`, `bin/codex_pergunta.sh:270-292`, `app/docs/LEIS.md:149`)

A opção B é incompatível com o princípio que bloqueia pouso com dinheiro errado. (`CLAUDE.md:162-167`) [nao verificado]

## (4) FOLHA-ESTRATIFICA — verde [nao verificado]

O corte literal novo autoriza encerrar a investigação com os 17 resíduos explicitamente registrados. A L-117 reconhece a autoridade do corte do Ronald, e o rito do LAÇO admite decisão dele sobre o escopo. (`app/docs/LEIS.md:140`, `CLAUDE.md:204-210`, `app/docs/CORTES.md:706`)

- **L-099:** os resíduos devem permanecer identificados como causa em aberto. As causas conhecidas conservam suas respectivas donas. (`app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2619`)
- **L-117:** a decisão é do Ronald e resolve a lacuna deixada pelo aval anterior, que mandava investigar os 17 FN. (`app/docs/PROMPTS.md:3982`, `app/docs/LEIS.md:140`)
- **Dinheiro:** encaminhar a lista ao DP atende ao destino previsto. A competência 09 segue guardada e qualquer alteração nela exige `!`. (`app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:39-45`, `CLAUDE.md:189`)

O encerramento deve registrar os 17 FN históricos, seus minutos, a causa incompleta e o controle da 09 indeterminado. A dispensa do PRONTO anterior de FP/FN zero decorre deste corte específico. (`app/docs/CORTES.md:713`, `app/docs/LEIS.md:140`) Os números da R4, a perda da fotografia histórica e a entrega efetiva da lista ao DP permanecem [nao verificado].

**Correção de referência:** nesta cópia, TETO-VIRA-AVISO-1712-1805 está em `app/docs/CORTES.md:710`.

## 18/12 07:37 · sessao bec68e0ce0e9 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

Entregue em [app/r.md](./r.md:1).

- Caso (j) atualizado para `lampadas.[].hora`, preservando ambas as condições (`bin/tests/test_leitores_de_chave.sh:112-121`).
- Bateria completa **verde**, rc 0 em 139 segundos. [nao verificado]
- **DG = `[]`, DL = `1`** (`app/r.md:33`).
- Os dois mutantes falharam como esperado, ao remover a leitura de `hora` e ao introduzir a leitura de `entrada` (`app/r.md:18-19`).

Sem commit. Certificação pelo Code e opus verificador [nao verificado]. [nao verificado]

## 18/12 06:58 · sessao 066b57d3134a · O317 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: certificar os dois mutantes isoladamente | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:504

## 1. Porta de produção — conforme

Os dois testes novos alcançam a conferência real pelo seguinte caminho. [nao verificado]

- O auxiliar chama o comando real com `--apply` e exige uma batida plantada. `app/chamados/tests/test_o317_b1_lavra_unica.py:78-91`
- O passivo compartilha o mapa de lavras, planta pela porta oficial e executa a REGEN. `app/chamados/services/passivo_validado.py:533-551,633` · `app/chamados/services/materializacao.py:1703-1711`
- O registro da batida encaminha o mapa ao callback. A REGEN preenche esse mapa com os insumos efetivamente lavrados. `app/ponto/registro_batida.py:228-278` · `app/ponto/portas/regen_exportada.py:283-305`
- Após o commit, o callback relê o colaborador sob trava e chama `_insumos_da_lavra_conferem`. O observador do teste executa a função original e preserva seu retorno. `app/ponto/services/fechamento.py:2214-2238,2252-2257,2283-2303` · `app/chamados/tests/test_o317_b1_lavra_unica.py:473-484`

A fixture monta as precondições do passivo. A prova de lavra é produzida pelo escritor real. `app/chamados/tests/test_o317_b1_lavra_unica.py:66-91,309-326` · `app/ponto/services/fechamento.py:1553-1559`

**Corrida alcançável em produção.** O cadastro de feriado e a alteração do corte possuem escritores reais capazes de gravar entre o commit do par e a releitura do callback. O teste força essa sequência registrando previamente o callback da alteração. `app/core/views_config.py:83-86` · `app/colaboradores/views.py:564-566` · `app/colaboradores/services/estrutura.py:18-22` · `app/chamados/tests/test_o317_b1_lavra_unica.py:485-500`

Ocorrência efetiva dessa corrida em produção [nao verificado].

## 2. Expectativas pela regra — conforme

| Expectativa | Fundamento |
|---|---|
| Nova lavra | A prova anterior perdeu validade pela alteração de um insumo financeiro. `app/docs/LEIS.md:115,147` |
| HE de feriado positiva | Jornada diurna de 02/07, com quatro batidas, escala 6x1 e cadastro nacional posterior. L-085 e L-086 emendada. `app/docs/LEIS.md:119-120` · `app/chamados/tests/test_o317_passivo_pela_porta.py:59-65` · `app/chamados/tests/test_o317_b1_lavra_unica.py:391-398,514-529` |
| Retirada de 20/07 | O corte passa de 21 para 20. Julho passa a terminar em 19/07, conservando a competência da batida de 08/07. `app/docs/LEIS.md:77,125` · `app/chamados/tests/test_o317_b1_lavra_unica.py:536-558` |

O uso de `_feriados_da_lavra` em R11 serve para controlar a igualdade do calendário. A expectativa financeira e as datas da janela são independentes dessa comparação. `app/chamados/tests/test_o317_b1_lavra_unica.py:550-558`

Relógio fixado em 09/07/2026, fuso explícito e ordem dos callbacks controlada dentro do próprio teste. Nenhuma dependência de ordem entre testes identificada. `app/chamados/tests/test_o317_b1_lavra_unica.py:41-57,483-500`

## 3. Preservação dos R10/R11 originais — conforme

Comparação com o delta x_3.

| Trecho b9 | Trecho b10 | Resultado |
|---|---|---|
| 390–399 | 389–398 | Preparação extraída, preservadas as duas asserções das batidas. |
| 401–441 | 405–445 | R10 preservado integralmente, incluindo pendência, conteúdo do pedido, ausência de lavra pelo cadastro, baixa, contagem de lavras e HE positiva. |
| 443–466 | 447–470 | R11 preservado integralmente, incluindo limites, pendência, duas lavras, retirada da ponta e baixa. |

Referência de conferência na cópia: `app/chamados/tests/test_o317_b1_lavra_unica.py:388-470`. Nenhuma asserção antiga afrouxada.

## 4. BLOQUEIO — certificação dos mutantes

A análise estática indica que ambos os mutantes, aplicados conforme as substituições descritas em x_4, devem cair por `AssertionError` fora do callback. [nao verificado]

| Mutante | Teste | Falha prevista | [nao verificado]
|---|---|---|
| `b4_m_i_feriado_r10` | R10 novo, linha 509 | `assertFalse(confere)` na linha 504, pois a janela confere e o mutante aceita o calendário alterado. |
| `b4_m_j_r11` | R11 novo, linha 531 | `assertFalse(confere)` na linha 504, pois o calendário confere e o mutante aceita a janela alterada. |

`app/ponto/services/fechamento.py:636-645` · `app/chamados/tests/test_o317_b1_lavra_unica.py:502-558`

O anexo x_9 registra candidata `rc=0`, 189 testes, e um RED com `failures=1` identificado como R10 novo. Falta a identificação inequívoca do mutante executado e o resultado individual de R11. `x_9_red.txt:1-3` [nao verificado]

**Certificação individual dos dois mutantes por FAIL, sem ERROR, [nao verificado].** Esse é o único bloqueio desta volta. A prova por mutantes é obrigatória em mão única. `CLAUDE.md:163-173`

## FILA — 2 achados anteriores

1. **Recusa tardia do emissor.** O evento é criado antes da validação de `agora` pela porta de baixa. `app/ponto/portas/celula.py:1517-1545`
2. **Baixa com grade incompleta.** A falha de grade pode deixar campos nulos e ainda contabilizar o mensal como processado. O consumidor decide a baixa por `lavrados`. `app/ponto/services/fechamento.py:1360-1372,1552-1559` · `app/chamados/reconciliador.py:1651-1656`

Ambos são anteriores à b10 e permanecem fora do delta de testes apresentado em x_3. [nao verificado]

**Parecer:** construção estática aprovada. Certificação final pendente dos dois resultados individuais de mutação. `app/chamados/tests/test_o317_b1_lavra_unica.py:472-558` · `CLAUDE.md:163-173`

## 18/12 06:42 · sessao b2130e0c2e29 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: certificar RED de k7_m6 | onde: app/ponto/tests/test_f4e_ordem_batida.py:319

## BLOQUEIO — 0

**1. k7_m6 — morte por asserção demonstrada estaticamente.**

- O teste executa `_Sessao._rastrear` e `_espera_ou_insert` reais. Registra a trava concluída, inicia o UPDATE e fornece ao observador o SQL anterior (`app/ponto/tests/test_f4e_ordem_batida.py:299-317`).
- GREEN retorna `('UPDATE', BATIDA)`. O mutante retorna `('trava', CHAMADO)`. Ambos chegam à asserção da linha 319, que falha no mutante (`app/ponto/tests/test_f4e_ordem_batida.py:90-97,139-154,270-282,319`).
- O relógio monotônico e a espera do evento estão controlados pelo teste (`app/ponto/tests/test_f4e_ordem_batida.py:315-317`).

A execução efetiva do mutante k7_m6 e sua inclusão na certificação PostgreSQL permanecem [nao verificado].

**2. k7_m3 — equivalente.**

A relação reversa `disputas` corresponde ao FK `colaborador`, com `fechada_em` anulável (`app/chamados/models.py:1970-1991`). Na variante descrita, as duas condições sobre `disputas` incidem sobre a mesma linha relacionada.

Para colaborador desligado, sem chamado em `NAO_FECHADOS`, a comparação resulta em:

| Disputas | Subconsulta | Join reverso |
|---|---|---|
| Nenhuma | Exclui | Exclui |
| Somente fechadas | Exclui | Exclui |
| Somente abertas | Inclui | Inclui |
| Aberta e fechada | Inclui | Inclui |

O `OR` inclui também quem possui chamado não fechado. `distinct()` elimina a multiplicação de linhas e `order_by('pk')` garante a mesma ordem dos donos (`app/chamados/management/commands/reparar_passivo_desligamento.py:32-38`). O filtro de desligamento é idêntico (`app/colaboradores/services/desligamento.py:39-50`).

Equivalência demonstrada para um estado fixo dos dados. Custo das consultas [nao verificado].

**3. k7_m2 — órfão removido, via preservada.**

- Todos os retornos do juiz estão enumerados explicitamente e nenhum devolve `cascade`. A guarda consumidora agora verifica somente `desligado` (`app/chamados/models.py:1440-1464,1492-1495`).
- O repasse acrescenta apenas os motivos próprios de limbo, exportação e `porta_nao_reabriu` ao vocabulário do juiz (`app/chamados/services/disputa_emissao.py:2134-2155`).
- O backfill consome esses resultados. Suas recusas adicionais dizem respeito à empresa, ao universo sob trava e à classe da exceção (`app/chamados/management/commands/backfill_fio_morto_e4b.py:94-101,219-226,281,343-351,500-501,530-532,567-570`).

Nenhum caminho produtor de `cascade` como motivo de recusa da reabertura foi encontrado nesses fluxos.

A via `VIA_CASCADE` continua cadastrada, gravada por `encerrar` e tratada no renascimento e na adesão (`app/chamados/catalogo/motor.py:88-96`, `app/chamados/models.py:1108-1110,1839-1846`, `app/chamados/services/adesao.py:93-98`). Os testes preservam a reabertura direta após readmissão e com premissa viva (`app/chamados/tests/test_desligado_porta_do_chamado.py:135-165`).

**4. AST — contrato estrutural adequado para L-111.**

Inspeciona comparações da porta real e rejeita a reintrodução do literal `cascade` na guarda mutada (`app/chamados/tests/test_contract_recusa_reabertura.py:8-23`). O RED fornecido registra uma falha nesse teste (`x_9_red.txt:2-3`).

Seu alcance é específico. Comparações invertidas ou motivos introduzidos por constantes indiretas escapariam ao filtro AST. A prova do vocabulário continua fundamentada nos retornos do juiz (`app/chamados/tests/test_contract_recusa_reabertura.py:15-23`, `app/chamados/models.py:1440-1464`).

## FILA — 1

- A docstring do juiz omite `desligado` da enumeração dos motivos, embora ele seja o primeiro retorno possível. Divergência anterior à cura k16 (`app/chamados/models.py:1422-1423,1440-1441`, `x_2_delta_k15_k16.patch`).

## Limites da verificação

Hash e diff integral contra a main [nao verificado]. A cópia está sem metadados Git. O parecer fundamenta-se nos arquivos disponíveis e nos anexos fornecidos. Nenhum arquivo foi alterado.

## 18/12 06:18 · sessao 35960d302eb0 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

**k16 entregue** em [app/r.md](/home/ronald/wt-codex-desligado-porta-do-chamado-061326/app/r.md:5), com diff, censo e verificações.

- Guarda corrigida para `if _rec == 'desligado':` (`app/chamados/models.py:1494`).
- Nenhum outro leitor órfão encontrado (`app/r.md:11-23`).
- Teste estrutural novo com RED e GREEN locais (`app/r.md:52-65`).

**Mutante:** restaurar `if _rec in ('desligado', 'cascade'):` na linha 1494. O teste falha por `AssertionError` (`app/chamados/tests/test_contract_recusa_reabertura.py:23`).

HEAD preservado, sem commit (`app/r.md:70-77`). Certificação pelo Code e Opus [nao verificado].

## 18/12 06:16 · sessao a099fa6ee43b · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: 8 dias com HE positiva identificados na sonda, somando 4.671,94 min | proximo: Ronald, pode enviar x_2, x_4 e o restante de x_1? | onde: x_1_sonda.jsonl:1-8

O dado recebido termina durante o JSONDUMP de col155 em 14/11. A comparação com os valores anteriores depende dos anexos x_2 e x_4 [nao verificado].

### Tabela de classificação

Os minutos abaixo são os valores simulados. A numeração de x_1 começa no primeiro JSONDUMP recebido.

| Colab | Dia | Rubrica | Min | Causa | Linha x_1 | Arquivo:linha | Dono muda? | Minuto novo ou mudança de dia? |
|---|---|---|---:|---|---|---|---|---|
| col879 | 16/10 | HE50 + HE100 | 120 + 627 | **4 — DecisaoHE autorizada de 17/10** | 1 | app/ponto/motor_calculo_v2.py:1881,1933,2691 | Sim, juiz 17→pago 16 | Pagamento anterior [nao verificado] |
| col924 | 21/09 | HE50 + HE100 | 120 + 665,90 | **3 — RAMO2(b)** | 2 | app/ponto/janela_he.py:183-191 | Juiz e pago em 21/09 | [nao verificado] |
| col934 | 16/10 | HE50 + HE100 | 120 + 537,61 | **3 — RAMO2(b)** | 3 | app/ponto/janela_he.py:183-191 | Batida de 17 absorvida como saída de 16 | [nao verificado] |
| col988 | 16/10 | HE50 + HE100 | 120 + 324,62 | **2 — L-084** | 4 | app/ponto/motor_calculo_v2.py:1746-1758,2691 | Sim, juiz 17→pago 16 | [nao verificado] |
| col988 | 29/10 | HE50 + HE100 | 120 + 620,81 | **2 — L-084** | 5 | app/ponto/motor_calculo_v2.py:1746-1758,2691 | Período aberto de 30→29, com zero trabalhado | [nao verificado] |
| col129 | 02/11 | HE100 feriado | 432 | **5 — Dobra de feriado** | 6 | app/ponto/motor_calculo_v2.py:1037,2002-2016 | Juiz e pago em 02/11 | [nao verificado] |
| col129 | 08/11 | HE100 feriado | 432 | **5 — Dobra de feriado** | 7 | app/ponto/motor_calculo_v2.py:1037,2002-2016 | Juiz e pago em 08/11 | [nao verificado] |
| col129 | 15/11 | HE100 feriado | 432 | **5 — Dobra de feriado** | 8 | app/ponto/motor_calculo_v2.py:1037,2002-2016 | Juiz e pago em 15/11 | [nao verificado] |

A coluna de dono descreve a relação entre o juiz e o dia pago na própria simulação. A mudança histórica em relação ao DIFF permanece [nao verificado].

### Conferência dos dois casos do laudo

**col879 — 16/10, 1.767 minutos**

A sonda confirma dois períodos pagos no dia 16.

- 16/10, 20h até 17/10, 05h — 480 min trabalhados.
- 17/10, 08h até 18/10, 05h27 — 1.287 min trabalhados, dos quais 747 de HE.

Total de **1.767 min**, com intervalo de três horas entre os períodos. O segundo herda o dia do primeiro pela regra de até seis horas. A janela de 17/10 retorna `autorizado=true`, enquanto a decisão de 16/10 é `nao`. Isso explica por que a autorização de outro dia produz HE na linha do dia 16. `x_1_sonda.jsonl:1`, `app/ponto/motor_calculo_v2.py:1837,1933-1934,2663-2691`.

Se os 747 minutos já estavam pagos em 17/10 anteriormente, [nao verificado].

**col934 — desaparecimento de 17/10**

A batida PK 129443, de 17/10 às 06h56, gravada como `E`, aparece no juiz como saída do turno iniciado em 16/10. O motor recebe essa saída e consolida o período em 16/10, com 1.377,61 min trabalhados e 657,61 min de HE. `x_1_sonda.jsonl:3`, `app/ponto/adaptador_motor.py:71-81`, `app/ponto/janela_he.py:183-191`.

Isso explica a absorção da batida de 17/10. O desaparecimento efetivo da linha de pagamento anterior e seu saldo dependem de x_4 [nao verificado].

### Minutos por causa

| Causa | HE simulada (min) | Fonte |
|---|---:|---|
| 1 — Janela desligada | 0 | x_1_sonda.jsonl:1-8 |
| 2 — L-084 | 1.185,43 | x_1_sonda.jsonl:4-5 |
| 3 — RAMO2(b) | 1.443,51 | x_1_sonda.jsonl:2-3 |
| 4 — DecisaoHE autorizada | 747,00 | x_1_sonda.jsonl:1 |
| 5 — Dobra de feriado | 1.296,00 | x_1_sonda.jsonl:6-8 |
| **Total simulado** | **4.671,94** | x_1_sonda.jsonl:1-8 |

A HE100 feriado é contabilizada uma única vez, pois integra HE100 (`app/ponto/motor_calculo_v2.py:2012`).

**Total de minutos NOVOS pagos: [nao verificado].** Faltam os deltas de x_4 para descontar os minutos anteriormente pagos em outros dias.

## 18/12 06:12 · sessao dfb932ebf9ba · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

Entregue em [app/r.md](r.md:3).

- **x_1 — equivalente.** `cascade` é uma recusa inalcançável. Sai da bateria. [Prova](r.md:5)
- **x_2 — equivalente.** Ambas as consultas produzem o mesmo lote de donos. Sai da bateria. [Prova](r.md:13)
- **x_3 — teste entregue.** Restaurar `_operacao(sql)` provoca o FAIL esperado ao confundir a trava anterior com o UPDATE em execução. [Teste](ponto/tests/test_f4e_ordem_batida.py:299)

Certificação RED-CERTO pelo Code [nao verificado].

## 18/12 06:12 · sessao a125f7599dc8 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: script | proximo: rodar na sombra | onde: logs/sombra/causas_he_t9.py

ARQUIVO: logs/sombra/causas_he_t9.py

```python
import sys

sys.dont_write_bytecode = True

import io
import json
import logging
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from unittest.mock import Mock, patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from core.feriados import feriados_do_colab
from escala.servico_jornada import escala_vigente
from ponto import janela_he as jh
from ponto.janelas import janela_fechamento
from ponto.models import DecisaoHE, DiaPago
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import dia_pago
from ponto.services.fechamento import (
    apurar_por_fatia,
    recalcular_fechamento_mes,
)
from ponto.turnos import turnos_do_colab


ANO = 2026
UM_DIA = timedelta(days=1)

# Alvos do anexo x_1 e competencias do x_2.
# Col155: dia especifico [nao verificado].
ALVOS = {
    (879, 10): [date(ANO, 10, 16)],
    (924, 10): [date(ANO, 9, 21)],
    (934, 10): [date(ANO, 10, 16)],
    (988, 10): [date(ANO, 10, 16)],
    (988, 11): [date(ANO, 10, 29)],
    (129, 11): [date(ANO, 11, d) for d in (2, 8, 15)],
    (155, 11): None,
}


def minuto_relogio(t):
    return (
        t.hour * 60 + t.minute
        + t.second / 60 + t.microsecond / 60000000
    )


def serializar(obj):
    if isinstance(obj, datetime):
        local = timezone.localtime(localizar(obj))
        return {
            "dia": local.date().isoformat(),
            "min": minuto_relogio(local),
        }
    if isinstance(obj, date):
        return obj.isoformat()
    if isinstance(obj, time):
        return minuto_relogio(obj)
    if isinstance(obj, Decimal):
        return str(obj)
    raise TypeError(type(obj).__name__)


def batida(b):
    if b is None:
        return None
    return {
        "pk": getattr(b, "pk", None),
        "local": timezone.localtime(b.timestamp),
        "tipo": b.tipo,
        "intervalo": getattr(b, "is_intervalo", None),
    }


# app/ponto/motor_calculo_v2.py:1544-1567
def cadastro_janela(emp):
    if emp is None:
        return None
    return {
        "empresa_pk": emp.pk,
        "ativa": emp.janela_he_ativa,
        "desde": emp.janela_he_desde,
        "saida_ativa": emp.janela_he_saida_ativa,
        "piso_min": emp.janela_he_piso_min,
        "teto_entrada_min": emp.janela_he_teto_min,
        "teto_saida_min": emp.janela_he_saida_teto_min,
    }


# Distancias assinadas, com os helpers reais da janela.
# app/ponto/janela_he.py:44-68,139-147
# app/ponto/motor_calculo_v2.py:1746-1749
def distancias(entrada, saida, marcos, dia_juiz):
    if entrada is None or not marcos or marcos[0] is None:
        return None

    hi, hf = marcos[:2]
    e, s = localizar(entrada), localizar(saida)
    ms = jh.marco_de_saida(s, hi, hf, e, dia_juiz)

    return {
        "entrada_min": -jh.minutos_ate_o_marco(e, hi, dia_juiz),
        "saida_min": (
            -jh.minutos_apos_o_marco(s, ms)
            if ms is not None else None
        ),
        "marco_saida": ms,
    }


# app/ponto/turnos.py:43,1840-1855
def turno(t, marcos):
    return {
        "dono": t.data_turno,
        "entrada": batida(t.entrada),
        "saida": batida(t.saida),
        "aberto": t.aberto,
        "cruza_meia_noite": t.cross_meianoite,
        "batidas": [batida(b) for b in t.batidas],
        "distancias_min": distancias(
            t.entrada.timestamp if t.entrada else None,
            t.saida.timestamp if t.saida else None,
            marcos,
            t.data_turno,
        ),
    }


def batidas_proximas(batidas, dia):
    return [
        batida(b) for b in batidas
        if dia - UM_DIA
        <= timezone.localtime(b.timestamp).date()
        <= dia + UM_DIA
    ]


# Observa os retornos REAIS durante a apuracao da folha.
# app/ponto/services/fechamento.py:965-967,410-442
# app/ponto/services/espelho.py:1212-1220
def criar_trace(fatias, batidas_competencia):
    metodos = (
        "calcular_mes",
        "_empresa_da_janela_do_dia",
        "_janela_do_dia",
        "_saida_efetiva",
        "_feriado_dobra_no_dia",
        "_dia_sem_previsto_fora_da_janela",
    )
    codigos = {
        getattr(MotorBase, nome).__code__: nome
        for nome in metodos
    }
    codigos[jh.saida_efetiva.__code__] = "janela_he.saida_efetiva"

    codigo_fatia = apurar_por_fatia.__code__
    codigo_fechamento = recalcular_fechamento_mes.__code__

    def trace(frame, event, arg):
        if event != "call":
            return None

        if (
            frame.f_code == codigo_fatia
            and frame.f_back.f_code == codigo_fechamento
        ):
            batidas_competencia[:] = list(frame.f_locals["batidas"])
            return None

        nome = codigos.get(frame.f_code)
        if nome is None:
            return None

        ancestral = frame.f_back
        while ancestral is not None:
            if ancestral.f_code == codigo_fatia:
                break
            ancestral = ancestral.f_back

        if (
            ancestral is None
            or ancestral.f_back.f_code != codigo_fechamento
        ):
            return None

        contexto = ancestral.f_locals
        motor = frame.f_locals.get("self")

        if nome == "janela_he.saida_efetiva":
            motor = frame.f_back.f_locals.get("self")

        if not isinstance(motor, MotorBase):
            return None

        fatia = fatias.setdefault(id(motor), {
            "motor": motor,
            "escala_pk": contexto["esc"].pk,
            "ini": contexto["fatia_ini"],
            "fim": contexto["fatia_fim"],
            "dias": set(contexto["_dias_da_fatia"]),
            "eventos": [],
            "turnos": [],
            "batidas": [],
        })

        if nome == "calcular_mes":
            fatia["batidas"] = list(frame.f_locals["batidas"])

        def retorno(f, evento, valor):
            if evento != "return":
                return retorno

            v = f.f_locals
            linha = f.f_lineno

            if nome == "calcular_mes":
                # app/ponto/motor_calculo_v2.py:2656-2657
                fatia["turnos"] = list(
                    getattr(motor, "_turnos_juiz_calc", ())
                )
                return retorno

            pai = (
                f.f_back.f_locals
                if nome == "janela_he.saida_efetiva"
                else v
            )

            entrada = pai.get("entrada")
            saida = pai.get("saida")
            if nome == "_dia_sem_previsto_fora_da_janela":
                saida = v["periodo"].saida

            dia = v.get("dia")
            dia_juiz = None

            if entrada is not None:
                # app/ponto/motor_calculo_v2.py:1039-1054
                dia_motor, dia_juiz = motor._dia_do_turno_do_par(
                    entrada
                )
                if dia is None:
                    dia = dia_motor

            dia_pago = None
            anterior = f.f_back
            while anterior is not None and anterior is not ancestral:
                if anterior.f_code.co_name == "calcular_periodo":
                    dia_pago = anterior.f_locals.get("dia_jornada")
                if anterior.f_code == MotorBase.calcular_mes.__code__:
                    dia_pago = (
                        dia_pago
                        or anterior.f_locals.get("data_jornada")
                    )
                    break
                anterior = anterior.f_back

            registro = {
                "funcao": nome,
                "linha_retorno": linha,
                "dia": dia,
                "dia_juiz": dia_juiz,
                "dia_pago": dia_pago,
                "entrada": entrada,
                "saida": saida,
            }

            if nome == "_empresa_da_janela_do_dia":
                registro.update({
                    "vigente_no_dia": valor is not None,
                    "cadastro": cadastro_janela(
                        getattr(motor, "_empresa_da_janela", None)
                    ),
                })

            elif nome == "_janela_do_dia":
                # app/ponto/motor_calculo_v2.py:1711-1837
                registro.update({
                    "janela": valor,
                    "marcos_lidos": v.get("_marcos"),
                    "dist_entrada_par_min": v.get("_dist_e"),
                    "dist_saida_par_min": v.get("_dist_s"),
                    "dist_entrada_dia_min": v.get("_de_b"),
                    "dist_saida_dia_min": v.get("_ds_b"),
                    "entrada_do_dia": v.get("_ed_b"),
                    "saida_do_dia": v.get("_sd_b"),
                    "L084_excluiu_janela": linha in (1758, 1813),
                    "folga_do_par": getattr(
                        motor, "_folga_do_par", {}
                    ).get(entrada),
                })

            elif nome == "_saida_efetiva":
                # app/ponto/motor_calculo_v2.py:1927-1948
                registro["retorno"] = valor

            elif nome == "janela_he.saida_efetiva":
                # app/ponto/janela_he.py:183-191
                registro.update({
                    "marco_saida": v["marco_saida"],
                    "ramo2_b": linha == 191 if valor is not None else None,
                    "retorno": valor,
                })

            elif nome == "_feriado_dobra_no_dia":
                # app/ponto/motor_calculo_v2.py:1017-1037
                registro["dobra"] = valor

            elif nome == "_dia_sem_previsto_fora_da_janela":
                # app/ponto/motor_calculo_v2.py:1608-1676
                registro.update({
                    "folga": v.get("_por_folga"),
                    "minutos_bloqueados": v.get("_m"),
                })

            fatia["eventos"].append(registro)
            return retorno

        return retorno

    return trace


def apurar(colab, mes):
    fatias = {}
    batidas_competencia = []
    linhas = {}
    periodos = []
    chamadas_lavra = 0

    lavrar_real = dia_pago.lavrar

    # Mesmo mecanismo de interceptacao do anexo x_3.
    # app/ponto/services/dia_pago.py:160-396
    # app/ponto/services/fechamento.py:1423-1515
    def capturar(c, mes_lavra, ano_lavra, **kwargs):
        nonlocal chamadas_lavra

        if kwargs.get("versao") == "oraculo":
            return 0

        if (c.pk, mes_lavra, ano_lavra) != (colab.pk, mes, ANO):
            raise RuntimeError("lavra divergente")

        chamadas_lavra += 1

        # Le a classificacao e o dono publicados pelo motor. [nao verificado]
        # app/ponto/services/dia_pago.py:109-127,198-278
        mapa = kwargs["dia_da_jornada"]

        grupos = {
            "normal": kwargs["periodos"],
            "ft_certa": kwargs["ft_certa"],
            "ft_sem_escala": kwargs["ft_sem_escala"],
            "ft_feriado": [f[0] for f in kwargs["ft_feriado"]],
        }

        for grupo, lista in grupos.items():
            for p in lista:
                periodos.append({
                    "dia_pago": dia_pago._dia_de(p, mapa),
                    "dia_motor": mapa.get(id(p)),
                    "grupo": grupo,
                    "entrada": p.entrada,
                    "saida": p.saida,
                    "entrada_efetiva": p.efetivo_entrada,
                    "saida_efetiva": p.efetivo_saida,
                    "saida_base_he": p.saida_da_base_da_he,
                    "trabalhado_min": p.minutos_trabalhados,
                    "base_he_min": p.minutos_base_da_he,
                    "fora_janela_min": p.minutos_fora_janela,
                    "HE50_min": p.minutos_extra_50,
                    "HE100_min": p.minutos_extra_100,
                    "HE100_feriado_min": p.minutos_extra_100_feriado,
                    "intra_min": p.minutos_intrajornada_indenizada,
                })

        destino = Mock()
        destino.delete.return_value = (0, {})

        with patch.object(
            DiaPago.objects, "filter", return_value=destino
        ) as filtro, patch.object(
            DiaPago.objects, "bulk_create",
            side_effect=lambda novas: novas,
        ) as gravacao:
            quantidade = lavrar_real(
                c, mes_lavra, ano_lavra, **kwargs
            )

        filtro.assert_called_once_with(
            colaborador=c, mes=mes, ano=ANO, versao="motor"
        )
        destino.delete.assert_called_once_with()
        gravacao.assert_called_once()

        novas = gravacao.call_args.args[0]
        if quantidade != len(novas):
            raise RuntimeError("lote incompleto")

        # app/ponto/services/dia_pago.py:202-207,261-267,368-390
        for linha in novas:
            if linha.tipo != DiaPago.TIPO_DIA:
                continue

            if linha.data in linhas:
                raise RuntimeError("dia duplicado")

            linhas[linha.data] = {
                "trabalhado_min": Decimal(str(linha.horas_trabalhadas)) * 60,
                "HE50_min": Decimal(str(linha.horas_extras_50)) * 60,
                "HE100_min": Decimal(str(linha.horas_extras_100)) * 60,
                "HE100_feriado_min": (
                    Decimal(str(linha.horas_extras_100_feriado)) * 60
                ),
            }

        return quantidade

    trace_anterior = sys.gettrace()

    with patch.object(dia_pago, "lavrar", new=capturar):
        try:
            sys.settrace(criar_trace(fatias, batidas_competencia))

            # app/ponto/services/fechamento.py:627-651,720-727
            fechamentos = recalcular_fechamento_mes(
                mes,
                ANO,
                colaborador_ids=[colab.pk],
                somente_leitura=True,
                lavrar_dias_pagos=True,
                retornar_objeto=True,
                propagar_falha=True,
            )
        finally:
            sys.settrace(trace_anterior)

    if set(fechamentos) != {colab.pk} or chamadas_lavra != 1:
        raise RuntimeError("apuracao incompleta")

    return fatias, batidas_competencia, linhas, periodos


def sondar(colab, mes, datas):
    # app/ponto/janelas.py:66-69
    ini, fim = janela_fechamento(mes, ANO, colab.empresa)

    if datas is None:
        datas = [
            ini + timedelta(days=i)
            for i in range((fim - ini).days + 1)
        ]

    fatias, batidas, linhas, periodos = apurar(colab, mes)

    # Juiz historico real do pareamento.
    # app/ponto/turnos.py:1840-1938
    historico = turnos_do_colab(colab, ini, fim + UM_DIA)

    # app/core/feriados.py:135-167
    feriados = feriados_do_colab(colab, ini, fim + UM_DIA)

    cache_marcos = {}

    def marcos_ec(dia):
        if dia not in cache_marcos:
            # app/escala/servico_jornada.py:15-60
            # app/escala/models.py:1237-1272
            ec = escala_vigente(colab, dia)
            cache_marcos[dia] = (
                ec.pk if ec else None,
                ec.marcos_do_dia(dia) if ec else None,
            )
        return cache_marcos[dia]

    for fatia in fatias.values():
        m = fatia["motor"]

        fatia["janela_lida_na_apuracao"] = getattr(
            m, "_janela_lida", False
        )
        fatia["decisoes_lidas_na_apuracao"] = getattr(
            m, "_he_decisoes_lidas", False
        )

        # Consulta pelo carregador REAL, inclusive recusas do sistema.
        # app/ponto/motor_calculo_v2.py:1569-1593
        m._carregar_decisoes_he()

    for dia in datas:
        dias_turnos = (dia, dia + UM_DIA)
        ec_pk, marcos = marcos_ec(dia)

        # app/ponto/models.py:1315-1320,1347-1365
        decisoes = list(
            DecisaoHE.objects.vigentes().filter(
                colaborador_id=colab.pk, data=dia
            ).values(
                "pk", "estado", "origem", "minutos_na_decisao"
            )
        )

        dump = {
            "empresa_pk": colab.empresa_id,
            "colaborador_pk": colab.pk,
            "ano": ANO,
            "mes": mes,
            "dia": dia,
            "competencia": [ini, fim],
            "escala_pk": ec_pk,
            "marcos_hi_hf_hii_hfi_min": marcos,
            "cadastro_empresa": cadastro_janela(colab.empresa),
            "decisoes_vigentes": decisoes,
            "feriado": dia in feriados,
            "dia_pago_simulado_min": linhas.get(dia),
            "batidas_apuraveis": batidas_proximas(batidas, dia),
            "periodos": [
                p for p in periodos if p["dia_pago"] == dia
            ],
            "turnos_do_colab": [
                turno(t, marcos_ec(t.data_turno)[1])
                for t in historico if t.data_turno in dias_turnos
            ],
            "fatias": [],
        }

        for fatia in fatias.values():
            m = fatia["motor"]

            eventos = [
                e for e in fatia["eventos"]
                if dia in (e["dia"], e["dia_pago"], e["dia_juiz"])
            ]

            turnos = [
                t for t in fatia["turnos"]
                if t.data_turno in dias_turnos
            ]

            if dia not in fatia["dias"] and not eventos and not turnos:
                continue

            # Consultas diagnosticas nas instancias REAIS da fatia.
            # app/ponto/motor_calculo_v2.py:1544-1593,2543-2544
            emp_vigente = m._empresa_da_janela_do_dia(dia)
            mapa_decisoes = getattr(m, "_he_decisoes", None)
            md = getattr(m, "_marcos_do_dia_fn", None)

            marcos_motor = md(dia) if callable(md) else None

            for e in eventos:
                if e["funcao"] == "_janela_do_dia":
                    mk = (
                        md(e["dia"])
                        if callable(md) and e["dia"] is not None
                        else None
                    )
                    e["distancias_consulta_min"] = distancias(
                        e["entrada"], e["saida"], mk, e["dia_juiz"]
                    )

            ramo2 = [
                e["ramo2_b"] for e in eventos
                if e["funcao"] == "janela_he.saida_efetiva"
                and e["ramo2_b"] is not None
            ]

            dump["fatias"].append({
                "escala_pk": fatia["escala_pk"],
                "inicio": fatia["ini"],
                "fim": fatia["fim"],
                "dia_coberto": dia in fatia["dias"],
                "janela_lida_na_apuracao": (
                    fatia["janela_lida_na_apuracao"]
                ),
                "janela_vigente_no_dia": emp_vigente is not None,
                "janela_do_motor": cadastro_janela(
                    getattr(m, "_empresa_da_janela", None)
                ),
                "decisoes_lidas_na_apuracao": (
                    fatia["decisoes_lidas_na_apuracao"]
                ),
                "leitura_decisoes_ok": mapa_decisoes is not None,
                "estado_decisao_motor": (
                    mapa_decisoes.get(dia)
                    if mapa_decisoes is not None else None
                ),
                "marcos_motor_min": marcos_motor,
                # app/ponto/motor_calculo_v2.py:1017-1037,1076-1087
                "feriado_motor": m.eh_feriado(dia),
                "feriado_em_dobra": bool(m.feriado_em_dobra),
                "dobra_motor": m._feriado_dobra_no_dia(dia),
                "ramo2_b": any(ramo2) if ramo2 else None,
                "batidas_da_fatia": batidas_proximas(
                    fatia["batidas"], dia
                ),
                "turnos_juiz_motor": [
                    turno(
                        t,
                        md(t.data_turno) if callable(md) else None,
                    )
                    for t in turnos
                ],
                "eventos_motor": eventos,
            })

        yield dump


def cole

[truncado em 20000 de 21822 caracteres]

## 18/12 06:09 · sessao aa61f99609a0 · O317 · construtor · origem=Code

O317 b10 entregue em [app/r.md](/home/ronald/wt-codex-o317-060257/app/r.md).

A causa foi identificada. Os testes anteriores exercitavam a reapuração pelo consumidor de pedidos pendentes, que contorna a conferência dos insumos. [reconciliador.py:1635](/home/ronald/wt-codex-o317-060257/app/chamados/reconciliador.py:1635) [nao verificado]

Acrescentei dois testes pelo callback real da REGEN. [nao verificado]

- **x_1** — substituir a conferência de feriados por `return True`. [R10](/home/ronald/wt-codex-o317-060257/app/chamados/tests/test_o317_b1_lavra_unica.py:509)
- **x_2** — remover a conferência da janela. [R11](/home/ronald/wt-codex-o317-060257/app/chamados/tests/test_o317_b1_lavra_unica.py:531)

Compilação, `diff --check` e verificação isolada dos mutantes passaram. A execução Django e os REDs integrais permanecem [nao verificado], reservados ao Code. [Relato da verificação](/home/ronald/wt-codex-o317-060257/app/r.md:30)

Código de produção intacto. Sem commit. [nao verificado]

_4121 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
