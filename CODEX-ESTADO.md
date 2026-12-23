# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 12:49** · publicado em **23/12/2026 12:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 12:49 · sessao 718ad71f7918 · - · - · origem=Ronald (tmux)

API de sombra recomendada: `cartorio.julgar_colab(p, cels, hoje=hoje, agora=agora, apply_=False, emissor=None, out=cartorio.contadores(), forcar=False/True)`, com células ordenadas da janela inteira. `forcar` ignora a impressão, mas preserva as guardas de entrega. A execução sem `apply_` não lavra nem emite. Verificação em produção [nao verificado]. `app/ponto/services/cartorio.py:1015-1038,1130,1237,1680-1694,2204-2241`.

Para identificar a porta sem reproduzir predicados, `sys.settrace` pode registrar:

- `_julgar_colab_corpo`: linhas 1491, 1507, 1510, 1638, 1641, 1673, 1681, 1685, 1694 e 1777 identificam pulos. Linha 1815 já dispõe de `cods` e `_par_da_lavra`.
- `supra_juiz.classificar_dia`: evento `return` fornece os locais `sem_ancora`, `dia_encerrado`, `dia_de_cobranca`, `coberto_o_dia_inteiro`, `pre_adocao`, `_tem_fato_dia`, `_n_missing`, `real`, `prev`, `n_ok`, `batidas_no_dia` e `cobrancas_vivas`. `app/ponto/supra_juiz.py:255-531`.

O dado anterior conferia `ata.sem_ancora`, mas o classificador soma `folga_nao_definida`, que vem do vínculo. `app/ponto/supra_juiz.py:247-254,287`. Também conferia encerramento em `max(julgada_em,veredito_em)`, o que não exclui lavra inicial anterior ao fechamento [nao verificado]. Medir os dois instantes separadamente.

O admin não recebe `concorde` entre vereditos válidos. `VEREDITOS_ADMIN = ('trabalhou', 'faltou', 'justificado')`. `app/escala/models.py:1920`; `app/ponto/portas/celula.py:1756-1759`. A trilha de autoria está em `LogAuditoria`, ação `veredito_celula`, modelo `CelulaDia`; selecionar apenas ator, `usuario_id`, instante e campos controlados de veredito. `app/ponto/portas/celula.py:1784-1790`; `app/core/models.py:285-308`.

A API de calendário `decididos_do_periodo` lê ausências inclusive rejeitadas, enquanto `veredito_do_dia` traduz fatos para apresentação. `app/ponto/services/dia_decidido.py:358-433,588-622`.

Os chamados podem ser consultados por `dias_do_fato` e por `cartorio.chamados_que_falam_de_batida`, incluindo estados vivos e históricos. Campos úteis são `status_local`, `via_encerramento`, `respondido_por_id`, `resolvido_em`, `criado_em` e `superado_por_id`. `app/ponto/services/cartorio.py:133-159`; `app/chamados/models.py:41-82`.

## 23/12 12:49 · sessao 5c454e9875b3 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: corte sobre o papel da primeira S na sequência S/E/S | onde: app/escala/utils.py:527-555

## 1. A L-033 deixa passar por quê?

**O dia de x_1 não cabe materialmente na L-033.** A entrada foi esquecida, conforme `x_1_lista.md:3`.

A lei exige literalmente:

> dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL

`app/docs/LEIS.md:83`

A própria folha tem teste para a situação correta, com entrada apagada, pausa completa e saída acesa: [nao verificado]

```python
ata=_ata(None, '12:01', '13:02', '17:03')
self.assertEqual(['espelho_furo'], self._motivos())
```

`app/folha/tests/test_furo_so_intervalo_nao_retem.py:94-96`

O problema nasce no **casamento**. A folha consulta `periodos_do_dia`, reconhece a entrada acesa e aplica a isenção quando só há marco de pausa apagado. Seu contrato diz literalmente:

> Aqui so se LE a resposta dela (LEI-AKITA 2).

`app/folha/export.py:1299-1331`

O leitor já migrou para a autoridade declarada. A lacuna está na atribuição do papel da primeira batida. Portanto, a pergunta da LEI-AKITA 4 não resolve este caso. `CLAUDE.md:18-20`, `app/escala/utils.py:471,554-555`.

## 2. O alcance do corte de 28/10

O corte JUIZ-DO-PAR-CURA-NA-FONTE está expresso no sítio do casamento:

> a ENTRADA senta na VOLTA de uma pausa so quando essa volta e o marco MAIS PROXIMO dela [...] em qualquer outro caso ela e a CABECA do turno e senta no 1o marco

`app/escala/utils.py:527-535`

**O texto fala do papel de entrada atribuído pelo pareador.** A implementação alcança tanto E quanto S gravadas, pois atribui à primeira batida o papel:

```python
out = [(_ks[0], 'ent')]
```

`app/escala/utils.py:450-487`

Os testes examinados fixam os seguintes casos. [nao verificado]

| Fonte | Trecho literal ou condição fixada | Alcance |
|---|---|---|
| `app/escala/tests/test_ata_x_turno_entrada.py:108-125` | “entrada que nao cumpriu a VOLTA e a CABECA do turno” | Entrada gravada E, às 13:41. |
| `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:138-149` | “E 11:50 e S 19:00, sem par” | Cabeça atrasada permanece no `hi`. |
| `app/ponto/tests/test_o271_pontualidade_no_comercial.py:193-210` | Casos de entrada atrasada e volta da pausa | Controle do col060 e col345. |
| `app/ponto/tests/test_calculador_portoes_de_marco.py:54-63` | “EM CIMA de um marco dele -- so nao e o marco de entrada” | Volta da pausa sem atraso de entrada. |

Nenhum desses testes reproduz especificamente a primeira S na saída da pausa, seguida de E/S. A classificação desejada para essa sequência permanece [nao verificado]. [nao verificado]

O corte SAIDA-VALIDA-VIRA-ORFA protege a saída do turno fechado. O corte de concorrência entre marcos protege a batida mais próxima quando outras disputam o mesmo marco. Ambos pressupõem uma atribuição de papel ou uma disputa de marco já identificada. `app/escala/utils.py:527-535`, `app/docs/BACKLOG.md:1261`, `app/docs/CORTES.md:737`, `app/docs/CORTES.json:2112-2117`.

### O tipo gravado pode entrar na decisão?

A L-087 diz:

> O TIPO GRAVADO NAO DECIDE [...] o pareador nunca adivinha papel pelo campo `tipo`

`app/docs/LEIS.md:121`

O corte de 28/10 reafirma:

> o MARCO manda, nunca o tipo gravado

`app/docs/CORTES.md:632`, `app/docs/CORTES.json:1342`

**A lei veda dar autoridade decisória ao tipo gravado.** Usá-lo como evidência conjunta da sequência e da geometria dentro do próprio juiz não tem proibição literal identificada. A combinação específica dessas evidências ainda precisa de definição. `app/docs/LEIS.md:121,184`.

## 3. Saídas, da menor para a maior

| Opção | O que muda e quem mais lê | Consequência e autorização |
|---|---|---|
| **Menor — lista ao DP** | Confirmar e incluir a entrada pela regularização existente. `app/templates/chamados/regularizacao_editar.html:49-68` | Cabe hoje na L-099. Resolve individualmente, mediante confirmação. |
| **(i) Só folha** | Alterar a isenção em `nao_retem_pela_pausa`, lida também pelo vigia, prévia e fora da folha. `app/folha/export.py:1334-1349`, `app/folha/services/vigia_pausa.py:125-127`, `app/folha/previa.py:180`, `app/folha/fora_da_folha.py:125` | Criaria um segundo julgamento dos marcos. A cobrança continuaria errada. Uma exceção própria de retenção pediria corte. |
| **(ii) Só chamado** | Fazer a emissão pedir a entrada, usando, por exemplo, a contagem existente em `classificar_falta`. `app/escala/servico_jornada.py:480-489`, `app/chamados/services/disputa_emissao.py:1314-1342` | Criaria divergência com a ata e a folha. Alterar somente o texto também deixaria a ação vinculada ao marco errado. `app/chamados/services/tarefa_do_dia.py:301-354` |
| **(iii) Casamento** | A primeira batida ocupa `hii`, deixando `hi` apagado. A ata, o chamado e a folha passam a reconhecer a entrada faltante. `app/escala/utils.py:523-605`, `app/ponto/services/cartorio.py:2328-2354`, `app/folha/export.py:1324-1331` | Cura na fonte, mediante corte que delimite a classe. |

A opção (ii) conflita diretamente com o contrato do cartório:

> recasar aqui seria um segundo dono do mesmo fato

`app/ponto/services/cartorio.py:2287-2299`

A opção (iii) tem alcance maior. O juiz fornece a:

> MESMA resposta para a ata, para a Zona 5 e para cumpriu_a_volta

`app/escala/utils.py:617-627`

Uma alteração ampla quebraria o caso de cabeça realmente atrasada protegido pelo corte de 28/10. Também pode alterar os períodos considerados pelo cálculo, inclusive nos dias atualmente positivos. O impacto exato em minutos e rubricas está [nao verificado]. `app/ponto/motor_calculo_v2.py:689-692`.

## 4. ENTRADA-DE-OBRA

**(1) Já faz ou é produção?** A regularização individual existe. A identificação sistemática do marco faltante apresenta o defeito medido nos 36 dias. `x_1_lista.md:3-5`, `app/escala/utils.py:554-605`.

**(2) Quanto afeta?**

| Competência | Pessoas | Dias | Primeira perna prevista | Dias zerados |
|---|---:|---:|---:|---:|
| 11 | 12 | 12 | 3.660 min | 4 |
| 12 | 20 | 24 | ≈ 6.900 min | 6 |

`x_1_lista.md:7-51`. A soma dos valores exibidos na comp. 12 é 114,8 h, arredondada para 115 h.

As duas competências superam o limite de dez pessoas. A estratificação com falsos positivos e negativos zerados no universo inteiro está [nao verificado], conforme a exigência de `CLAUDE.md:263-268`. A ausência de TXT entregue é informação do enunciado [nao verificado na cópia].

**(3) Cabe em saída existente?** Sim, para resolver os casos conhecidos, pela lista ao DP e regularização. `x_1_lista.md:5`, `app/templates/chamados/regularizacao_editar.html:49-68`.

**(4) Depende de juiz em obra?** Sim.

JUIZ-DO-PAR-GRUPO-1 determina:

> migram para perguntar ao juiz (`escala/utils.py::_match_marcos`), um por vez, cada um com RED e DIFF

`app/docs/BACKLOG.md:958`

A obra dona é **DIA-DA-BATIDA-JUIZ-UNICO**, que já absorveu MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:959,1943`. Vale o comando:

> Se sim, nao abre: vira fatia k/N da dona.

`CLAUDE.md:273-275`

**(5) Apetite sugerido.** Zero voltas agora. Uma volta após o corte específico, respeitando o teto vigente da obra dona:

> construcao que estourar encerra com lista e volta ao chat, sem segunda volta

`app/docs/CORTES.md:1219`

O corte DIA-LISTA-UNICA-AO-DP-V3 de 23/12 reserva expressamente a decisão de construção ao Ronald. Seu alcance literal são as causas nele enumeradas. A sobreposição com os 36 dias está [nao verificado]. `app/docs/CORTES.md:1502-1512`, `app/docs/CORTES.json:3574`.

## 5. VEREDITO — FALTA LEI

A lacuna é distinguir **entrada realmente atrasada** de **entrada esquecida com a pausa batida** antes de atribuir o papel de cabeça.

As candidatas foram examinadas:

- **L-033** — determina a isenção conforme o furo identificado. Falta a classificação da primeira batida. `app/docs/LEIS.md:83`.
- **L-085** — “A JORNADA PERTENCE AO DIA DE INICIO”. Decide o dia da jornada. `app/docs/LEIS.md:119`.
- **L-087** — estabelece a autoridade do papel sobre o tipo gravado. Falta o critério para atribuir aquele papel nesta sequência. `app/docs/LEIS.md:121`.
- **L-032** — “batida de intervalo fora do horario exato mas dentro do envelope E o intervalo”. Pressupõe que a batida seja reconhecida como intervalo. `app/docs/LEIS.md:82`.
- **L-088** — “furo e marco nao cumprido, que e PERGUNTA em aberto e nao decisao”. Falta identificar qual marco. `app/docs/LEIS.md:122`.
- **L-115** — resolve a saída posicional depois de uma pausa fechada. Falta a regra da cabeça. `app/docs/LEIS.md:158`.
- **L-002, L-061 e L-099** — determinam autoridade única, coerência dos leitores e dono do defeito. A escolha do papel continua aberta. `app/docs/LEIS.md:60,97,124`.
- **Corte de 28/10** — protege a cabeça atrasada após seu reconhecimento como entrada. Os testes específicos não fixam a sequência de x_1. `app/escala/utils.py:527-535`, `app/escala/tests/test_ata_x_turno_entrada.py:108-125`.

### Duas opções para o corte

| Decisão | Comp. 11 | Comp. 12 |
|---|---:|---:|
| **A. Preservar o casamento vigente e encaminhar a classe ao DP.** | 0 novas retenções automáticas pela causa | 0 novas retenções automáticas pela causa |
| **B. Reconhecer a saída da pausa na fonte e deixar a entrada em aberto.** | Até 12 pessoas sujeitas à retenção | Até 20 pessoas sujeitas à retenção |

Custos calculados sobre `x_1_lista.md:7-51`, pela regra existente de `app/folha/export.py:1324-1349`. O incremento efetivo de pessoas retidas está [nao verificado], pois pode haver outras pendências ou isenções.

**Minha escolha submetida ao Ronald é B.** Ela permite que os consumidores reconheçam o mesmo furo pela autoridade existente, respeitando L-001, L-002 e L-061. `app/docs/LEIS.md:59-60,97`.

Nota de leitura: um explorador relatou ter solicitado uma janela de 152 linhas no teste `app/escala/tests/test_ata_x_turno_entrada.py`, acima da dieta sem justificativa prévia.

## 23/12 12:49 · sessao a428bf833f3c · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: 1 volta de construtor, exclusivamente de testes pela regra | onde: app/docs/BACKLOG.md:1779

## 1. Onde está a bateria

A bateria existe na cópia. O censo estático dos arquivos em `app/ponto/tests/` encontrou:

| Arquivo | Métodos de teste | [nao verificado]
|---|---:|
| `test_o280_bateria_da_lei.py:1110` | 180 |
| `test_o287_leg2_absurdos_do_esmeril.py:242` | 11 |
| `test_bob_dia_pago_se_contradiz.py:131` | 10 |
| `test_v3_dobra_sem_noturna.py:60` | 6 |
| `test_v3_dobra_split_noturno_porta.py:75` | 5 |
| `test_v3_parei_p5_parte_menor_que_todo.py:50` | 34 |
| `test_s6_intermitente_feriado.py:133` | 6 |
| `test_feriado_sem_limite_do_suprimido.py:31` | 33 |
| `test_inventario_escala.py:188` | 15 |
| `test_inventario_ausencia.py:27` | 12 |
| `test_bateria_lavratura.py:2` | 52 |

A O280 tem **152 casos catalogados**, 139 marcados como exercitáveis, 13 classificados como `fora`, 60 chaves na MATRIZ e 13 métodos com `expectedFailure`. Métodos, casos catalogados e subcasos são unidades distintas. (`test_o280_bateria_da_lei.py:199`, `:284`, `:1110-1139`).

**Propriedades fixas da L-110**

| Propriedade | Cobertura |
|---|---|
| Partes somam o total | Sim. Presença, trabalhadas, intervalo, HE e respectivas sub-rubricas. `test_o280_bateria_da_lei.py:2945-2980`. |
| Idempotência | Sim. `test_o280_bateria_da_lei.py:2872-2882`, `:5538-5565`. |
| Previsto independente do realizado | Sim. Muda as batidas e conserva 440 previstos. `test_bob_dia_pago_se_contradiz.py:236-244`. |
| Todo leitor lê o mesmo número | Parcial. Há provas entre fechamento, exportação, DiaPago e cartão para rubricas específicas. `test_feriado_um_juiz_porta.py:67-98`, `:220-242`. A propriedade geral nas quatro pontas permanece [nao verificado]. |

**BACKLOG velho:** os 174 testes OK, CASOS 151, MATRIZ 76 e a referência à `wt-v3` são registros históricos. A cobertura dos cinco casos originais pela porta real está distribuída entre arquivos, incluindo `test_inventario_escala.py:47-71`, `:252-292` e `test_prorrogacao_pos5h_por_cadastro.py:149-206`. A reunião dos cinco numa única bateria, o verde atual e a situação de commit estão [nao verificado]. (`app/docs/BACKLOG.md:1779`).

## 2. Casos pendentes

Os cadastros sintéticos abaixo são propostas de fixtures para o construtor. Os horários reais ausentes permanecem identificados como FALTA DADO.

| Caso | Teste existente | Cadastro mínimo, batidas e previsto | Resposta pela regra | [nao verificado]
|---|---|---|---|
| **col879, 16/10** | Não integralmente. `test_h_portao_teto_do_dia.py:32-36` cobre somente o fecho do par. | Fixture de x_2. CLT 12x36, 20–05, pausa 01–02, previsto 480, janela ativa. E19:55, S01, E02, S05, E08, S05:27 do dia 18. Recusa de 5 em D e autorização de 747 em D+1. FALTA DADO da CCT, pausa interna real, segundos e célula de D+1. | Vão de 180 < 360, pertence a D. Trabalhadas **545 − 60 + 1287 = 1772**. Noturnas **(360 + 420) × 8/7 = 891,428571**. HE e intra zero. D+1 recebe zero trabalhado. Os 1767 do laudo antecedem a emenda dos cinco minutos da entrada. L-085, L-097, L-035, L-031/032. `LEIS.md:79-85`, `:117-120`, `CORTES.md:818`, `:869`. |
| **S1 — Prorrogação após pausa** | Parcial. `test_o280_bateria_da_lei.py:1915`, `test_v3_dobra_split_noturno_porta.py:96`. | Sintético. CLT 6x1 noturno, E00 S04 E05 S08, previsto 420. FALTA DADO da geometria original. | **240 + 180 = 420** minutos noturnos de relógio. **420 × 8/7 = 480** legais. A pausa preserva a continuidade da jornada. L-035, `LEIS.md:85`. |
| **S2 — Intra normal + FT** | Parcial. `test_dia_pago_soma.py:273-297` tem dia misto, sem cobrar a soma da intra. | Sintético. Normal E07 S14, pausa preassinalada 11–12, previsto 360. FT classificada no mesmo dia, E15 S22, sem pausa gozada. FALTA DADO da geometria e classificação originais. | **0 + 60 = 60** de intra. Variante com normal suprimida de 40: **40 + 60 = 100**. L-031, `LEIS.md:79-80`, e FOLGA-TRABALHADA-NAO-APAGA-RUBRICA item 2, `PROMPTS.md:299`. Registro específico desse corte em LEIS/CORTES [nao verificado]. |
| **S3 — FT no teto L-093** | Não. `test_teto_pausa_batida.py:503` cobre outra condição envolvendo FT. | Previsto 660, trabalho normal 630, FT 420. Fixture sintética: 07–19, pausa 11–12, E07:30 S11 E12 S19, FT de 420 atribuída ao mesmo dia. `BACKLOG.md:2955`. | **SEM LEI:** o trabalhado do dia da L-093 inclui a FT do dia misto? Se inclui, `max(660 − 630 − 420, 0) = 0`. Se exclui, `660 − 630 = 30`. `LEIS.md:113`, `PROMPTS.md:4215`. |
| **S4 — col174, fator no 6x1** | Parcial. `test_cl38d_hora_reduzida_12x36.py:140`, `test_o280_bateria_da_lei.py:4440`. | Sintético. CCT Vigilantes, vínculo 12x36 no início da competência, mudança para 6x1. E22 S02 E03 S05, previsto 360. FALTA DADO de 07/11 e dos elementos necessários para fechar as rubricas de 14/11. `BACKLOG.md:2574`. | **420 − 60 = 360** de relógio. **360 × 60/52,5 = 411,428571** legais. Cl. 38-d afasta a redução exclusivamente no 12x36. L-036, `LEIS.md:86`. |
| **INTERVALO-REFATORA-NO-JUIZ** | Parcial. `test_intervalo_pre_assinalado_contrato.py:408-444` cobre a pausa parcialmente alcançada e a não alcançada. Falta a prova da autoridade única. | col1023, 06/11, escala 14:40–23, pausa fixa 18–19, preassinalada. E10 S18:20. Previsto 440. `RELATO.md:14756`, `:14760`. | **500 − 20 = 480** trabalhadas, **480 − 440 = 40** HE pendente, HE paga e intra zero. O juiz entrega o desconto de 20 uma única vez. L-031/032/097, `LEIS.md:79-82`, `:117`, `CORTES.md:859`. FALTA DADO dos sete casos c71 e dos 18 dias da medida, `CORTES.md:977`. |
| **col211, 03/09** | Não. `test_bateria_lavratura.py:919-971` cobre duas pausas adjacentes. | X_6 identifica pausa 21:01:59.219–22:00 e batida interior às 21:02:07.573. FALTA DADO das bordas, tipos, cadastro e previsto real. Sintético: 12x36 19–07, E19 S21, solta21:02, E22 S07, previsto 660. | **720 − 60 = 660**. A batida interior não desfaz a pausa externa nem cria segundo desconto. L-085/087, `LEIS.md:119`, `:121`. LEI-PAR-ANINHADO literal em `PROMPTS.md:2003`. Sua presença em LEIS/CORTES [nao verificado]. |
| **INTERVALO-FILA-DO-OPUS, item 3** | Parcial. `test_o62_pausa_sem_marco_no_dia.py:105-117`, `:190-221` cobre DNA sem pausa e fallback histórico, sem selar igualdade dos ramos. | X_4 mostra tipos 180 e 178, com declarado 0 no cadastro e 60 no histórico. FALTA DADO do HPD, modo, DNA, marcos, batidas e previsto dos seis casos. Sintético: 6x1 padrão 08–17, pausa 12–13, sábado fixo 08–12 sem pausa. E08 S12, previsto 240. | Para o sábado sintético, pausa declarada **0**, realizado **240 − 0 = 240**. O DNA do dia governa. L-020/032, `LEIS.md:71`, `:82`, `CORTES.md:811`. O devido dos dias reais depende da jornada e do cadastro faltantes. |

O item 3 reúne cinco pessoas na competência 11 e uma na 12, conforme o registro de encerramento. O anexo parcial identifica col028, col030 e col032. A identificação das outras três está [nao verificado]. (`BACKLOG.md:1779`, `:3003`, `RELATO.md:1559`).

## 3. O que cabe agora

| Caso | Arquivo indicado em `app/ponto/tests/` | Vermelho previsto pela leitura |
|---|---|---|
| col879 | `test_o280_bateria_da_lei.py:5251` | Sim. RED histórico registrado em `RELATO.md:3894`. |
| S1 | `test_v3_dobra_split_noturno_porta.py:96` | Sim. Perda da prorrogação no recorte. `ponto/calculador/regras.py:82-89`. |
| S2 | `test_v3_dobra_split_noturno_porta.py:150` | Sim. Falta da soma da intra no dia misto. `ponto/calculador/regras.py:885-896`, `:1006-1010`. |
| S3 | `test_o280_bateria_da_lei.py:284` | Skip com a pergunta de lei. |
| S4 | `test_inventario_escala.py:252` | Sim. A régua mensal conserva o fator após a troca do vínculo. `ponto/calculador/alimentacao.py:479-495`, `:597-608`, `:653`. |
| REFATORA | `test_intervalo_pre_assinalado_contrato.py:408` | RED estrutural previsto pelo contrato de autoridade única. `CORTES.md:859`. |
| col211 | `test_bateria_lavratura.py:919` | Sim. O consumidor exige adjacência das pontas. `app/escala/utils.py:467-487`. |
| Item 3 | `test_o62_pausa_sem_marco_no_dia.py:190` | Sim, no contrato da leitura da pausa declarada para o mesmo dia. `ponto/juiz_batida.py:153-189`. |

A execução desses REDs nesta cópia está [nao verificado].

**Como a casa guarda o vermelho conhecido.** A O280 usa `@unittest.expectedFailure`, com gabarito da lei intacto, dono da pendência e remoção obrigatória do pino quando ocorrer sucesso inesperado. O contrato do arquivo também exige o gêmeo medido, cuja caracterização não conta como caso pela L-110. Há precedente explícito em `test_o280_bateria_da_lei.py:50-67`, `:6225-6229` e `BACKLOG.md:2980`. Para S3, a regra específica é `skip` com a pergunta escrita (`BACKLOG.md:1779`).

## 4. Tamanho

**Sugestão: uma volta de construtor.** Sete casos com resposta normativa, utilizando fixtures sintéticas onde necessário, e uma pergunta pendente de lei registrada como skip. Reaproveitar os arquivos indicados no bloco 3, conforme o pedido atual.

Ficam fora:

- Cura de produção e certificação por comparação de motores. `LEIS.md:138`.
- Resolução numérica de S3. `BACKLOG.md:2955`.
- Reprodução integral dos casos reais cujos insumos faltam.
- Completar a propriedade geral das quatro pontas e recuperar os casos ausentes da antiga `wt-v3`. `BACKLOG.md:1779`.

Leitura concluída. Nenhum arquivo criado, editado ou apagado. Resultados de execução [nao verificado].

## 23/12 12:47 · sessao e024ecfd62c0 · - · - · origem=Ronald (tmux)

**FALTA LEI** para decidir se a primeira S, junto do marco de saída da pausa e seguida de E/S, deve deixar de receber o papel de entrada.

- O corte de 28/10 trata do papel atribuído pelo juiz. O teste usa E gravada, seguida de S: “E 11:50 e S 19:00, sem par”. Ele afirma que a entrada senta no `hi`. `app/docs/PROMPTS.md:1598`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:138-149`.
- A implementação generaliza a regra para qualquer tipo gravado ao atribuir `out = [(_ks[0], 'ent')]`. `app/escala/utils.py:471`.
- A L-087 diz “O TIPO GRAVADO NAO DECIDE”. O corte E3 reafirma “o MARCO manda, nunca o tipo gravado”, referindo-se ao conflito entre tipo e marco atribuído. A proibição de usar tipo como evidência adicional durante a atribuição está [nao verificado]. `app/docs/LEIS.md:121,184`, `app/docs/CORTES.md:576,632`.
- [nome] preserva ou retira casamentos segundo concorrência pelo marco. Não responde qual papel atribuir à primeira S quando a saída da pausa está vaga. `app/docs/CORTES.md:737`, `app/docs/CORTES.json:2112-2117`.
- O271 e col345 distinguem entrada atrasada de volta da pausa. Os testes específicos examinados usam pares ou timestamps, sem reproduzir a sequência S/E/S. `app/ponto/tests/test_o271_pontualidade_no_comercial.py:193-210`, `app/ponto/tests/test_calculador_portoes_de_marco.py:54-63`.

A lista existente para regularização humana cabe na L-099. Mudar a atribuição comum exige decidir o critério que distingue a entrada realmente atrasada da entrada esquecida. `app/docs/LEIS.md:124`, `app/escala/utils.py:523-535`.

## 23/12 12:47 · sessao 52b9ad12d372 · - · - · origem=Ronald (tmux)

**Q1 — Falha no casamento.** A L-033 exige “dia com entrada E saida batidas” (LEIS.md:83). A entrada de x_1 está ausente. O exportador consulta corretamente a autoridade `periodos_do_dia` (export.py:1299-1306,1324-1331). Esta reconhece a ponta acesa pela ata (juiz_batida.py:341-360), que recebeu indevidamente a primeira S como cabeça (utils.py:471,554-555,580-605). A regra específica de casamento precisa de decisão.

**Alternativas:**

- **Menor, sem construção.** Lista ao DP com confirmação e inclusão da entrada pelo fluxo existente (regularizacao_editar.html:49-68). Zero retenções novas automáticas. Regularização efetiva [nao verificado].
- **Só folha.** A trava extra no exportador julgaria novamente os marcos, contrariando export.py:1299-1306. Afetaria também o vigia, prévia e fora da folha (vigia_pausa.py:62,125-127,157; previa.py:180; fora_da_folha.py:125). Não corrige o chamado.
- **Só chamado.** A contagem alternativa já detecta E faltante (servico_jornada.py:480-489), mas a emissão por ata foi deliberadamente separada desse caminho (disputa_emissao.py:1314-1318,1334-1340). A substituição criaria divergência. cartorio.py:2290-2293 diz “recasar aqui seria um segundo dono do mesmo fato”.
- **Casamento.** Atribuir a primeira S à ida e apagar `hi`. A folha retém pela regra existente, selada em test_furo_so_intervalo_nao_retem.py:94-96. O chamado aponta entrada via cartorio.py:2328-2354. Afeta também Zona 5 e `cumpriu_a_volta` (utils.py:622-627). O motor deixa o dia aberto seguir pelo pareamento geométrico (motor_calculo_v2.py:689-692). Efeito monetário [nao verificado].

A via `batida_sem_par` também existe, mas requer sobra `SAIDA_SEM_ENTRADA` com realizado positivo (orfa_classe.py:48-55) e todas as lâmpadas acesas para a nova ponta (supra_juiz.py:383-385). O caso medido tem a pausa apagada.

O teto conhecido de novas pessoas sujeitas à retenção é 12 na comp 11 e 20 na comp 12, pelo anexo x_1. Retenções incrementais efetivas [nao verificado], inclusive porque isentos e desligados são dispensados (export.py:1382-1388).

## 23/12 12:47 · sessao 3d11b80423c1 · - · - · origem=Ronald (tmux)

**ENTRADA-DE-OBRA**

1. Há defeito na identificação da falta, conforme x_1 e `app/escala/utils.py:554-605`. A regularização individual existe.
2. Comp. 11: 12 pessoas, 12 dias, 3.660 minutos previstos, quatro dias zerados. Comp. 12: 20 pessoas, 24 dias, aproximadamente 6.900 minutos previstos, seis dias zerados. Ambos superam o limiar de dez pessoas (`CLAUDE.md:263-268`). Validação de falsos positivos e negativos [nao verificado].
3. Cabe lista ao DP, com inclusão da entrada pela regularização existente (`app/templates/chamados/regularizacao_editar.html:43-68`). Essa solução depende da decisão individual.
4. A dona é a DIA-DA-BATIDA-JUIZ-UNICO. `app/docs/BACKLOG.md:958` manda os leitores consultar `_match_marcos` e declara “TRIPWIRE: selo AST casamento batida x marco fora do juiz = VERMELHO”. O item 4 determina “vira fatia k/N da dona” (`CLAUDE.md:273-275`).
5. Teto sugerido de zero voltas agora. Se houver corte para construção, uma volta pelo teto vigente: “construcao que estourar encerra com lista e volta ao chat, sem segunda volta” (`app/docs/CORTES.md:1219`).

**Cortes restantes.** `DIA-LISTA-UNICA-AO-DP-V3-2312-0935` prevê lista e desenho da regra fixa exclusivamente para as causas nomeadas, com decisão de construir reservada ao Ronald (`app/docs/CORTES.md:1502-1512`). A aplicação à classe S/E/S não está determinada nesse texto.

O `CORTE-FOLHA-UNIDADE-1711` preserva a “isencao L-033 pelo leitor nao_retem_pela_pausa” (`app/docs/CORTES.md:727`). O corte do contador exige “furo_so_intervalo que bloqueia apto = 0” (`app/docs/CORTES.json:669`). Ambos dependem da classificação correta do furo. A classificação desta primeira S continua sem decisão específica.

O último estado nominal de JUIZ-DO-PAR-GRUPO-1 é “pouso 1 NO AR 9ed75130 29/10 20:1x (DIFF ZERO); pouso 2 (detector) a seguir” (`app/docs/BACKLOG.md:958`). Fechamento posterior [nao verificado].

## 23/12 12:47 · sessao 9c7737d9114b · - · - · origem=Ronald (tmux)

**Bateria O280** — 180 métodos de teste, 13 com `expectedFailure`. O catálogo possui 152 IDs, dos quais 139 exercitáveis e 13 classificados como `fora`. A matriz possui 60 chaves. São contagens estáticas, distintas dos 174 testes históricos do BACKLOG. (`app/ponto/tests/test_o280_bateria_da_lei.py:199-284,1110-6300`; `app/docs/BACKLOG.md:1779`).

Extensões diretamente relacionadas, com contagem por métodos declarados:

| Arquivo em `app/ponto/tests/` | Métodos |
|---|---:|
| `test_o287_leg2_absurdos_do_esmeril.py:64-523` | 11 |
| `test_bob_dia_pago_se_contradiz.py:131-244` | 10 |
| `test_v3_dobra_sem_noturna.py:60-116` | 6 |
| `test_v3_dobra_split_noturno_porta.py:75-150` | 5 |
| `test_v3_parei_p5_parte_menor_que_todo.py:50-531` | 34 |
| `test_s6_intermitente_feriado.py:133-168` | 6 |
| `test_feriado_sem_limite_do_suprimido.py:31-541` | 33 |
| `test_inventario_escala.py:188-473` | 15 |
| `test_inventario_ausencia.py:27-263` | 12 |

**Propriedades** — partição e idempotência cobertas no cálculo e releitura (`test_o280_bateria_da_lei.py:2872,2945,5538,5594`). Previsto independente do realizado em `test_bob_dia_pago_se_contradiz.py:236`. Igualdade entre fechamento, DiaPago motor, DiaPago oráculo e motor direto em casos de pontualidade (`test_abono_parcial_abate_a_ponta.py:79-127`). Igualdade geral entre espelho, fechamento, exportação e DiaPago [nao verificado].

**RED conhecido** — `@unittest.expectedFailure`, preservando o gabarito normativo e identificando o dono da pendência. A bateria documenta também o gêmeo medido e a remoção obrigatória do pino quando a lei passar a ser atendida (`test_o280_bateria_da_lei.py:50-67,6225-6229`, `app/docs/BACKLOG.md:2980`). Dúvida de lei usa `skip` com pergunta escrita (`app/docs/BACKLOG.md:1779`, `test_inventario_escala.py:381`).

Os 174 testes OK, 151 IDs, 76 itens de matriz e o estado de `wt-v3` são registros históricos (`app/docs/BACKLOG.md:1779`). Execução atual e situação de commit [nao verificado].

## 23/12 12:46 · sessao c28c139aa6b2 · - · - · origem=Ronald (tmux)

- **S1:** cobertura parcial em `app/ponto/tests/test_o280_bateria_da_lei.py:1915` e `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:96`. Fixture proposta, CLT 6x1, E00 S04 E05 S08, previsto 420. Pela L-035, 240 + 180 = 420 minutos-relógio, equivalentes a 480 legais. Vermelho previsto em `app/ponto/calculador/regras.py:82-89`. Lei em `app/docs/LEIS.md:85`. Horários do caso original [nao verificado].
- **S2:** cobertura parcial em `app/ponto/tests/test_dia_pago_soma.py:273-297`. Fixture proposta, normal E07 S14 com pausa preassinalada 11–12, previsto 360, intra 0, mais período classificado como FT E15 S22, intra 60. Resultado 0 + 60 = 60. Também cabe caso de intra normal positiva. Fundamento em `app/docs/LEIS.md:79-80` e `app/docs/PROMPTS.md:299`. Vermelho previsto em `app/ponto/calculador/regras.py:885-896` e `app/ponto/calculador/alimentacao.py:390-435`.
- **S3:** SEM LEI. O trabalhado da L-093 inclui a FT do dia misto? Previsto 660, normal 630 e FT 420 dão teto 30 ou máximo de 660 − 1.050 e zero, conforme a resposta. `app/docs/BACKLOG.md:2955`, `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:4215`. Teste próximo em `app/ponto/tests/test_teto_pausa_batida.py:503` cobre apenas a exclusão da FT da cura do desconto da pausa. Destino skip com a pergunta.
- **S4:** cobertura parcial do fator em `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:140`. Fixture proposta, empresa CCT Vigilantes, início da competência em 12x36, troca para 6x1, E22 S02 E03 S05, previsto 360. Regra 360 × 60/52,5 = 411,428571 legais (`app/docs/LEIS.md:86`). Vermelho previsto pela retenção do fator mensal em `app/ponto/calculador/alimentacao.py:479-495,597-608,653`. Cadastro e batidas de 14/11 em `app/docs/BACKLOG.md:2574` trazem ressalva de pertença e C9. FALTA DADO de 07/11; os minutos absolutos dos dias reais permanecem [nao verificado].
- **REFATORA:** `app/docs/CORTES.md:859,977` determina autoridade única no juiz e consumo em um sítio pelo motor. col1023 E10 S18:20, escala 14:40–23, pausa 18–19 preassinalada, previsto 440, trabalho 500 − 20 = 480, HE pendente 40, intra e HE paga zero (`app/docs/RELATO.md:326,14756,14760`, `app/docs/LEIS.md:79-82,117-119`). Cobertura numérica parcial em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:408-444`, inclusive pausa não alcançada. Faltam a prova do juiz único, o cadastro específico do col1023 e os dados dos sete casos c71 e dos 18 dias da medida.

S1 e S2 cabem na porta real de `test_v3_dobra_split_noturno_porta.py`, S4 na bateria de troca de vínculo e CCT, REFATORA em `test_intervalo_pre_assinalado_contrato.py`, S3 como pergunta pendente. As execuções permanecem [nao verificado].

## 23/12 12:46 · sessao d203c2f84b49 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar recorte_k1r2 e mutante | onde: app/folha/models.py:233

**Cura entregue**

- A eleição por `(gerado_em, pk)` voltou para dentro de `anotar_vigencia`, preservando `acervo_completo` e as consultas. A auxiliar saiu. `app/folha/models.py:233-260`
- Removidos exclusivamente a classe `PautaFolgaCadastroConcorrenteTest`, seu auxiliar de concorrência e os dois imports exclusivos. `app/folha/tests/test_consumidores_competencia_paga.py:519` (BASE).
- Conferência estática confirmou os 28 testes restantes com AST idêntica à base. Somente os dois arquivos autorizados foram modificados. [nao verificado]

**RED de x_2**

| Teste | Resultado esperado | [nao verificado]
|---|---|
| `test_juiz_K6_com_e_sem_carga_e_leituras_constantes` | A função carregada isoladamente passa a conter toda a eleição. `app/chamados/tests/test_e3_c8b_sem_banco.py:505` |
| `test_T6h_lista_admin_descarta_transferencia_entre_cargas` | Retirado conforme S-2. `app/folha/tests/test_consumidores_competencia_paga.py:588` (BASE) |
| `test_T6h_lote_multiempresa_confere_a_empresa_de_cada_celula` | Retirado conforme S-2. Mesmo arquivo, linha 604 (BASE). |
| `test_T6h_lista_admin_descarta_inativacao_entre_cargas` | Retirado conforme S-2. Mesmo arquivo, linha 622 (BASE). |

**Mutante:** extrair novamente o laço de eleição para `_ultimos_por_competencia` e chamá-lo de `anotar_vigencia`. O teste de K6 reproduzirá o `NameError` de x_2. `app/folha/models.py:250`, `app/chamados/tests/e4_apoio.py:14`.

**Outras sobras encontradas e preservadas**

- `app/folha/tests/test_consumidores_competencia_paga.py:290` — comentário ainda atribui ao K10 a leitura do dia.
- `app/folha/tests/test_consumidores_competencia_paga.py:434` e `:473` — testes B4 de idempotência da pauta com TXT, independentes da marca.
- `app/folha/services/competencia_paga.py:30` — `tripla_da_competencia` ficou sem chamador de produção. Restaram seu teste em `app/folha/tests/test_competencia_ja_paga.py:342` e seu dublê em `app/folha/tests/test_consumidores_competencia_paga.py:95`.
- `app/folha/services/competencia_paga.py:43` — docstring ainda menciona consumidores nas fronteiras das portas de escrita.
- `app/docs/MAPA-JUIZES.md:128` e `app/docs/MAPA.md:215` — descrição antiga do K9 contradiz `app/folha/export.py:734`.

**Validação:** `git diff --check` passou. Suíte e mutante [nao verificado], reservados ao Code. [nao verificado]

## 23/12 12:45 · sessao 39cc4d950344 · - · - · origem=Ronald (tmux)

**Col879 — não coberto integralmente.**

- `app/ponto/tests/test_h_portao_teto_do_dia.py:32-36` cobre somente o fechamento de três batidas. A autorização em D+1 estava em teste de uma cópia que não pousou (`app/docs/RELATO.md:3894`, `app/docs/BACKLOG.md:2574`).
- Fixture do anexo x2, CLT 12x36, 20h–05h, pausa 01h–02h, previsto 480, janela ativa piso zero/teto 60, recusa de 5 min em D e autorização de 747 min em D+1. Batidas E 16/10 19:55, S 17/10 01:00, E 02:00, S 05:00, E 08:00, S 18/10 05:27.
- Vão 180 < 360, jornada pertence a D. Trabalhadas `(545−60)+1287=1772`, noturnas `(360+420)×8/7=891,428571`, HE zero, intra zero. Trabalhadas em D+1 zero. O gabarito anterior encaminhado ao DP é 1767 min, sem os cinco minutos da entrada antecipada. (`app/docs/LEIS.md:79-85,117,119-120`, `app/docs/CORTES.md:786,813,818,869`). FALTA DADO da pausa real, segundos exatos, CCT real e confirmação do previsto D+1 [nao verificado].
- Novo caso em `test_o280_bateria_da_lei.py`, no molde de `:5251-5272`. RED histórico em `RELATO.md:3894`, execução atual [nao verificado].

**Col211 — não coberto integralmente.**

- Casos próximos em `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:106-131` e `app/ponto/tests/test_bateria_lavratura.py:919-971`. O teste de origem da cópia não pousada consta em `app/docs/RELATO-ARQUIVO.md:47278-47279`.
- X6 dá a pausa julgada 21:01:59.219–22:00 e marca interior 21:02:07.573, além da marca 20:00:20.402 na ata. Realizado de folha pela regra 660, pausa em minutos inteiros 59. FALTA DADO de bordas do turno, tipos, cadastro e previsto para fechar a conta real. A sonda limita o realizado de folha ao previsto (`app/ponto/services/dia_pago.py:386-421`).
- Fixture sintética possível, 12x36 19h–07h, cadastro pausa 21–22, previsto 660. E19:01, solta20:00:20.402, S21:01:59.219, solta21:02:07.573, E22:00, S07:00 D+1. Conta `719−59=660`. Fixar os papéis julgados das pontas externas, com duas soltas sem par (`app/ponto/turnos.py:781-798`). Acrescentar variante de pausa interna inteiramente aninhada, absorvida pela externa.
- L-085, L-087 (`app/docs/LEIS.md:119,121`), juiz único da ata (`app/docs/CORTES.md:632`). A resposta explícita LEI-PAR-ANINHADO está em `app/docs/PROMPTS.md:2003`, sua presença em LEIS/CORTES [nao verificado].
- Novo caso preferencialmente em `app/ponto/tests/test_bateria_lavratura.py`, pela ata e minuto; teste direto do consumidor no arquivo específico em escala referido acima. RED estrutural comprovado pela exigência de adjacência em `app/escala/utils.py:467-487` e pelo encerramento sem pouso em `app/docs/BACKLOG.md:1378`.

Exemplo do padrão para guardar número decidido e cura pendente `app/ponto/tests/test_o280_bateria_da_lei.py:2290-2319,5251-5272`, com `@unittest.expectedFailure`. O sucesso inesperado exige retirar o pino após a cura (`:2314-2317`).

## 23/12 11:56 · sessao 2ac5c54e2106 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/ponto/juiz_batida.py:225

```python
import sys
sys.dont_write_bytecode = True

import json
import logging
import traceback
from collections import Counter, defaultdict
from datetime import date, time, timedelta

logging.disable(logging.CRITICAL)

from django.utils import timezone
from django_tenants.utils import schema_context

PARTE = "0/4"  # "k/n": pk % n == k; somar os contadores das partes
COMPS = ((10, 2026), (11, 2026), (12, 2026))
NV = "[nao verificado]"
ERROS = []

# Conferencia independente da condicao, x_2_oito_dias.json:1-8
DEVE_PEGAR = {
    (cid, date.fromisoformat(d)) for cid, d in (
        (37, "2026-11-14"),
        (37, "2026-12-14"),
        (200, "2026-10-29"),
        (272, "2026-12-03"),
        (515, "2026-12-06"),
        (727, "2026-11-10"),
        (852, "2026-12-15"),
        (857, "2026-12-05"),
    )
}

# app/escala/models.py:1810-1827
OUTROS = {
    "hii": "saida_da_pausa",
    "hii2": "saida_da_pausa",
    "hfi": "volta_da_pausa",
    "hfi2": "volta_da_pausa",
    "hf": "saida_final",
}


def col(cid):
    return "col%03d" % cid


def hora(b):
    return timezone.localtime(b.timestamp).strftime("%d/%m %H:%M") if b is not None else None


def sai(rotulo, **dados):
    print(rotulo, json.dumps(dados, ensure_ascii=False, default=str, sort_keys=True), flush=True)


def erro(quem, etapa):
    tipo, _, tb = sys.exc_info()
    onde = ["%s:%d:%s" % (f.filename.rsplit("/", 1)[-1], f.lineno, f.name)
            for f in traceback.extract_tb(tb)[-4:]]
    ERROS.append(quem)
    sai("ERRO", quem=quem, etapa=etapa, tipo=tipo.__name__, onde=onde)


def marca(b, gravadas):
    return dict(id=b.pk, tipo=gravadas.get(b.pk, NV),
                tipo_turno=b.tipo, hora=hora(b),
                instante=timezone.localtime(b.timestamp).isoformat())


def minutos(b, marco):
    instante = timezone.localtime(b.timestamp).replace(tzinfo=None)
    return abs((instante - marco["instante_marco"]).total_seconds()) / 60


def cobranca(ch):
    marcos = []
    for m in (ch.contexto_json or {}).get("marcos_faltantes") or []:
        if not isinstance(m, dict):
            continue
        try:
            h = time.fromisoformat(str(m.get("hora"))).strftime("%H:%M")
        except ValueError:
            h = None
        marcos.append(dict(
            tipo=m.get("tipo") if m.get("tipo") in ("E", "S") else None,
            hora=h,
            motivo=m.get("motivo") if m.get("motivo") in (
                "saida_sem_entrada", "intervalo_saida", "intervalo_volta",
                "orfao_14h",
            ) else None,
            sem_par=m.get("marco") == "batida_sem_par"))
    return dict(id=ch.pk, status=ch.status_local, categoria=ch.categoria,
                modulo=ch.modulo_origem, marcos_cobrados=marcos)


def caso_do_dia(cel, bs, vinculos, gravadas, conta):
    from ponto.juiz_batida import periodos_do_dia

    if cel is None:
        conta["sem_celula"] += 1
        return None

    # Autoridade da ata, app/ponto/juiz_batida.py:225-371
    leitura = periodos_do_dia(
        cel, None, com_intervalo=False, vinculos_por_id=vinculos)
    papeis = leitura.get("papeis") or []
    hi = next((m for m in papeis if m["chave"] == "hi"), None)

    if hi is None or hi["instante_marco"] is None:
        conta["sem_papel_da_entrada"] += 1
        return None
    if hi["acesa"] is not True or not hi["luz"]:
        return None

    apagados = [
        m for m in papeis
        if m["chave"] in OUTROS and m["acesa"] is False
        and m["instante_marco"] is not None
    ]
    if not apagados:
        return None

    # A ata identifica a luz pelo minuto, app/ponto/services/cartorio.py:751-755.
    # Ambiguidade de identidade, app/ponto/turnos.py:1618-1629.
    candidatas = [
        b for b in bs
        if timezone.localtime(b.timestamp).strftime("%H:%M") == hi["luz"]
    ]
    if len(candidatas) != 1:
        conta["luz_inconclusiva"] += 1
        return None

    b = candidatas[0]
    if b.pk not in gravadas or (
        hi.get("tipo_real") is not None
        and hi["tipo_real"] not in (gravadas[b.pk], b.tipo)
    ):
        conta["luz_inconclusiva"] += 1
        return None

    dist_hi = minutos(b, hi)
    outros = []
    for m in apagados:
        dist = minutos(b, m)
        if dist < dist_hi:
            outros.append(dict(
                marco=m["chave"], classe=OUTROS[m["chave"]],
                previsto=m["instante_marco"], distancia_min=round(dist, 2)))

    if not outros:
        return None

    return dict(
        marcos_previstos=[
            dict(marco=m["chave"], tipo=m["tipo"],
                 previsto=m["instante_marco"], acesa=m["acesa"],
                 luz=m["luz"], tipo_real=m.get("tipo_real"))
            for m in papeis
        ],
        batidas=[marca(x, gravadas) for x in bs],
        entrada_acesa_por=marca(b, gravadas),
        distancia_entrada_min=round(dist_hi, 2),
        outros_marcos_apagados=outros,
        veredito=cel.veredito,
        chamados=None,
        tarefa=NV,
        retem=NV,
        motivo_retencao=NV,
        dia_pago_lavrado=NV,
        pago_h=NV,
    )


def total(c, regs, esperado, conta):
    casos = {(r["cid"], r["dia"]) for r in regs}
    pegos = esperado & casos
    faltam = esperado - casos

    classes = {
        classe: sum(
            any(m["classe"] == classe for m in r["outros_marcos_apagados"])
            for r in regs
        )
        for classe in sorted(set(OUTROS.values()))
    }

    sai("TOTAL", comp="%02d/%d" % c,
        dias=len(regs), pessoas=len({r["cid"] for r in regs}),
        **classes,
        com_chamado=sum(bool(r["chamados"]) for r in regs),
        sem_chamado=sum(r["chamados"] == [] for r in regs),
        chamado_nao_lido=sum(r["chamados"] is None for r in regs),
        retidos=sum(r["retem"] is True for r in regs),
        nao_retidos=sum(r["retem"] is False for r in regs),
        retencao_nao_lida=sum(r["retem"] == NV for r in regs),
        sem_hora_paga=sum(r["pago_h"] in (None, 0) for r in regs),
        pago_zero=sum(r["pago_h"] == 0 for r in regs),
        pago_nao_sustentado=sum(r["pago_h"] is None for r in regs),
        pago_nao_lido=sum(r["pago_h"] == NV for r in regs),
        sem_linha_dia_pago=sum(r["dia_pago_lavrado"] is False for r in regs),
        x2_esperados=len(esperado), x2_pegos=len(pegos),
        x2_faltantes=[(col(cid), str(d)) for cid, d in sorted(faltam)],
        CONFERE="igual" if not faltam else "DIFERENTE",
        cobertura=dict(conta))


def main():
    from django.db import connection
    from chamados.catalogo.motor import VIVOS
    from chamados.juizes import dias_do_fato, dia_do_fato
    from chamados.models import ChamadoColaborador
    from chamados.services.tarefa_do_dia import carga_da_tarefa
    from colaboradores.models import Empresa, Colaborador
    from folha.export import competencia_entregue, motivos_retencao_celula
    from ponto.janelas import janela_fechamento
    from ponto.models import Batida, DiaPago
    from ponto.services.dia_pago import pago_do_dia
    from ponto.services.fechamento import universo_da_competencia
    from ponto.turnos import CargaDaJanela

    k, n = (int(x) for x in PARTE.split("/"))
    assert 0 <= k < n
    agora = timezone.now()
    um_dia = timedelta(days=1)
    ultima = Batida.objects.order_by("-criado_em").values_list(
        "criado_em", flat=True).first()

    sai("CABECALHO", parte=PARTE, banco=connection.settings_dict.get("NAME"),
        agora=timezone.localtime(agora),
        ultima_batida_gravada=timezone.localtime(ultima) if ultima else None)

    tudo = defaultdict(list)
    contas = defaultdict(Counter)
    esperados = defaultdict(set)
    pendentes = {(cid, d) for cid, d in DEVE_PEGAR if cid % n == k}
    empresas_x2 = dict(Colaborador.objects.filter(
        pk__in={cid for cid, _ in pendentes}
    ).values_list("pk", "empresa_id"))
    lidos = set()

    for emp in Empresa.objects.filter(pk__in=(1, 2, 3, 4)).order_by("pk"):
        janelas = {c: janela_fechamento(c[0], c[1], emp) for c in COMPS}
        pessoas, comps_de = {}, defaultdict(list)

        for c in COMPS:
            ini, fim = janelas[c]
            da_comp = {
                (cid, d) for cid, d in pendentes
                if empresas_x2.get(cid) == emp.pk and ini <= d <= fim
            }
            esperados[c].update(da_comp)
            pendentes.difference_update(da_comp)

            for p in universo_da_competencia(
                c[0], c[1], emp.pk
            ).select_related("empresa"):
                if p.pk % n == k:
                    pessoas.setdefault(p.pk, p)
                    comps_de[p.pk].append(c)

            sai("COMP", comp="%02d/%d" % c, empresa=emp.pk,
                ini=ini, fim=fim,
                txt_entregue=bool(competencia_entregue(emp.pk, *c)))

        if not pessoas:
            continue

        ini0 = min(j[0] for j in janelas.values())
        fim0 = max(j[1] for j in janelas.values())
        ids = list(pessoas)

        gravadas = dict(Batida.objects.filter(
            colaborador_id__in=ids,
            timestamp__date__range=(ini0 - um_dia, fim0 + 3 * um_dia)
        ).values_list("pk", "tipo"))

        carga = CargaDaJanela(list(pessoas.values()), ini0, fim0)
        regs = []

        for cid, p in sorted(pessoas.items()):
            try:
                por_dia = defaultdict(dict)
                for t in carga.turnos(p):
                    if t.data_turno is not None:
                        por_dia[t.data_turno].update(
                            {b.pk: b for b in t.batidas})

                vinculos = carga.vinculos_por_id(cid)

                for c in comps_de[cid]:
                    ini, fim = janelas[c]
                    contas[c]["pessoas_no_universo"] += 1
                    contas[c]["dias_no_universo"] += (fim - ini).days + 1

                    for d, batidas in sorted(por_dia.items()):
                        if not ini <= d <= fim or not batidas:
                            continue
                        contas[c]["dias_com_batida"] += 1
                        try:
                            bs = sorted(batidas.values(), key=lambda b: b.timestamp)
                            r = caso_do_dia(
                                carga.celula(cid, d), bs, vinculos,
                                gravadas, contas[c])
                            if r is not None:
                                r.update(cid=cid, dia=d, comp=c)
                                regs.append(r)
                        except Exception:
                            contas[c]["dias_com_erro"] += 1
                            erro(col(cid), "marcos %s" % d)

                lidos.add(cid)
            except Exception:
                erro(col(cid), "turnos da janela")

        if not regs:
            continue

        alvo = sorted({r["cid"] for r in regs})
        por_chave = defaultdict(list)
        por_pago = {}
        por_pessoa = defaultdict(list)

        for r in regs:
            cid, d, c = r["cid"], r["dia"], r["comp"]
            por_chave[(cid, d)].append(r)
            por_pago[(cid, c[0], c[1], d)] = r
            por_pessoa[(cid, c)].append(r)

        # Chamados vivos, juiz do dia do fato em lote.
        try:
            chamados = list(ChamadoColaborador.objects.filter(
                colaborador_id__in=alvo, status_local__in=VIVOS
            ).select_related("celula").order_by("pk"))
            dias = dias_do_fato(chamados)
            sem_dia = Counter(ch.colaborador_id for ch in chamados
                              if dias.get(ch.pk) is None)

            for r in regs:
                r["chamados"] = []
                r["chamados_vivos_sem_dia"] = sem_dia[r["cid"]]

            for ch in chamados:
                d = dias.get(ch.pk)
                for r in por_chave.get((ch.colaborador_id, d), ()):
                    item = cobranca(ch)
                    item["dia_forte"] = dia_do_fato(ch, fortes=True) == d
                    r["chamados"].append(item)
        except Exception:
            for r in regs:
                r["chamados"] = None
            erro("empresa%d" % emp.pk, "chamados vivos")

        # O pedido atual publicado pela tarefa. [nao verificado]
        try:
            carga_t = carga_da_tarefa(
                [pessoas[cid] for cid in alvo], ini0, fim0, agora)
            for r in regs:
                try:
                    t = carga_t.tarefa(pessoas[r["cid"]], r["dia"])
                    r["tarefa"] = dict(
                        rota=t.get("rota"), fio=t.get("fio"), acao=t.get("acao"),
                        pedidos=[
                            dict(instancia=i.get("instancia"), tipo=i.get("tipo"),
                                 hora=i.get("hora"), motivo=i.get("motivo"),
                                 razao=i.get("razao"),
                                 acoes=[(a.get("acao"), a.get("de"), a.get("porta"))
                                        for a in i.get("acoes") or []])
                            for i in t.get("instancias") or []
                            if i.get("acoes")
                        ])
                except Exception:
                    erro(col(r["cid"]), "tarefa %s" % r["dia"])
        except Exception:
            erro("empresa%d" % emp.pk, "carga da tarefa")

        # Retencao pela porta da folha, somente nas pessoas com casos.
        for (cid, c), dela in sorted(por_pessoa.items()):
            try:
                _, dias = motivos_retencao_celula(
                    pessoas[cid], *janelas[c],
                    hoje=timezone.localdate(agora), com_dias=True)
                motivos = {x["data"]: x["motivo"] for x in dias}
                for r in dela:
                    r["retem"] = r["dia"] in motivos
                    r["motivo_retencao"] = motivos.get(r["dia"])
            except Exception:
                erro(col(cid), "retencao da folha")

        # Horas pela lavra do motor da propria competencia.
        try:
            linhas = list(DiaPago.objects.filter(
                colaborador_id__in=alvo,
                versao="motor", tipo=DiaPago.TIPO_DIA,
                ano=2026, mes__in=(10, 11, 12),
                data__range=(ini0, fim0)))

            for r in regs:
                r["dia_pago_lavrado"] = False
                r["pago_h"] = None

            for lin in linhas:
                r = por_pago.get(
                    (lin.colaborador_id, lin.mes, lin.ano, lin.data))
                if r is None:
                    continue
                r["dia_pago_lavrado"] = True
                try:
                    r["pago_h"] = pago_do_dia(lin)
                except Exception:
                    r["pago_h"] = NV
                    erro(col(lin.colaborador_id), "horas pagas")
        except Exception:
            erro("empresa%d" % emp.pk, "carga do dia pago")

        for r in regs:
            tudo[r["comp"]].append(r)
            sai("DIA", col=col(r["cid"]), empresa=emp.pk,
                comp="%02d/%d" % r["comp"],
                **{x: v for x, v in r.items() if x not in ("cid", "comp")})

    for c in COMPS:
        total(c, tudo[c], esperados[c], contas[c])

    for cid, d in sorted(pendentes):
        sai("CONFERE", col=col(cid), dia=d, comp=NV,
            resultado="DIFERENTE", motivo="fora das janelas das empresas 1 a 4")

    sai("LEITURA", parte=PARTE, pessoas_lidas=len(lidos),
        erros=len(ERROS), quem=sorted(set(ERROS)))


from django.db import connection, transaction

try:
    with schema_context("juliani"):
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
            main()
except Exception:
    erro("lote", "leitura")
print("FIM")
```

- Universo e competência — `universo_da_competencia` e `janela_fechamento`. `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`
- Turno e batidas — `CargaDaJanela.turnos`, agrupando pelo dia-turno. `app/ponto/turnos.py:3384`, `app/ponto/turnos.py:3442`
- Marcos e luzes — `periodos_do_dia`. Distâncias calculadas sobre os instantes previstos fornecidos pelo juiz. `app/ponto/juiz_batida.py:109-122`, `app/ponto/juiz_batida.py:225`
- Veredito — `CargaDaJanela.celula`, campo `veredito` lavrado. `app/ponto/turnos.py:3309`, `app/folha/export.py:1352`
- Chamado e pedido — `VIVOS`, `dias_do_fato` e `carga_da_tarefa`. `app/chamados/catalogo/motor.py:24`, `app/chamados/juizes.py:177`, `app/chamados/services/tarefa_do_dia.py:1274`
- Retenção e horas — `motivos_retencao_celula` e `pago_do_dia`. `app/folha/export.py:1352`, `app/ponto/services/dia_pago.py:964`
- A ata guarda luz por minuto. Identidade ambígua fica inconclusiva. `app/ponto/services/cartorio.py:751-755`, `app/ponto/turnos.py:1618-1629`
- Hora efetivamente exportada, tempo de execução inferior a três minutos por parte e conferência real dos oito casos [nao verificado].

## 23/12 11:56 · sessao 4193a9c0d8ae · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/folha/services/competencia_paga.py:23

**Construção concluída.** O verde corresponde às verificações estáticas. Execução comportamental [nao verificado]. [nao verificado]

### Cura

- `competencia_ja_paga` delega ao lote de uma tripla e preserva a assinatura e as fontes. `app/folha/services/competencia_paga.py:23`
- O lote carrega TXT e marca ativa, entregando ao K6 as linhas já anotadas. `app/folha/services/competencia_paga.py:56`
- Os sete casos exigem duas consultas, tanto para fonte quanto para booleano. `app/folha/tests/test_competencia_ja_paga.py:129`
- O censo por AST confirmou os mesmos dois pontos de escrita da BASE. `app/folha/services/competencia_paga.py:116` e `:142`

Somente os arquivos do serviço e do teste receberam diff. Os dois leitores continuam em `app/chamados/services/cobranca_folha.py:78` e `app/ponto/services/fechamento.py:1920`.

### RED na BASE

| Asserção | Motivo previsto do RED |
|---|---|
| `test_competencia_ja_paga.py:141` | A BASE executa uma consulta sem TXT e três com TXT. |
| `test_competencia_ja_paga.py:106` | O substituto intercalado deixa o TXT anteriormente lido sem vigência. |
| `test_competencia_ja_paga.py:116` | A chamada individual da BASE omite `exportacoes`. |

RED por execução e morte dos mutantes [nao verificado].

### Lista de produção contra `9298e0799`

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

### Mutantes

Os 12 patches passaram individualmente em `git apply --check` sobre a cópia corrigida. As testemunhas abaixo são as asserções previstas para matá-los [nao verificado].

**M1 — K9 volta a ler a marca**

Testemunhas em `app/folha/tests/test_consumidores_competencia_paga.py:690` e `:733`.

```diff
diff --git a/app/folha/export.py b/app/folha/export.py
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -730,5 +730,8 @@
     """
+    from folha.services.competencia_paga import competencia_ja_paga
+
     _f = []
-    if competencia_entregue(empresa_id, mes, ano):
-        _f.append('exportacao')
+    fonte = competencia_ja_paga(empresa_id, mes, ano, fonte=True)
+    if fonte:
+        _f.append(fonte)
     if colaborador_id:
```

**M2 — Composição partilhada volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:772`.

```diff
diff --git a/app/chamados/services/vigia_fio.py b/app/chamados/services/vigia_fio.py
--- a/app/chamados/services/vigia_fio.py
+++ b/app/chamados/services/vigia_fio.py
@@ -852,3 +852,3 @@
         return None
-    from folha.export import competencia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga
     from ponto import janelas
@@ -857,5 +857,5 @@
     if memo is None:
-        return bool(competencia_entregue(*k))
+        return competencia_ja_paga(*k)
     if k not in memo:
-        memo[k] = bool(competencia_entregue(*k))
+        memo[k] = competencia_ja_paga(*k)
     return memo[k]
```

**M3 — Ponta pequena volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:245`.

```diff
diff --git a/app/ponto/services/ponta_pequena.py b/app/ponto/services/ponta_pequena.py
--- a/app/ponto/services/ponta_pequena.py
+++ b/app/ponto/services/ponta_pequena.py
@@ -43,3 +43,3 @@
     `competencia_do_dia_entregue` para quem pergunta varios dias da mesma competencia."""
-    from chamados.services.vigia_fio import competencia_do_dia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga, tripla_da_competencia
     from escala.models import CelulaDia
@@ -57,3 +57,8 @@
         return MOTIVO_SEM_CELULA
-    if competencia_do_dia_entregue(data, colaborador.empresa, memo):
+    tripla = tripla_da_competencia(data, colaborador.empresa)
+    if memo is None:
+        memo = {}
+    if tripla not in memo:
+        memo[tripla] = competencia_ja_paga(*tripla)
+    if memo[tripla]:
         return MOTIVO_ENTREGUE
```

**M4 — Porta de HE volta ao K10**

Testemunhas em `app/folha/tests/test_consumidores_competencia_paga.py:257` e `:267`.

```diff
diff --git a/app/ponto/portas/he.py b/app/ponto/portas/he.py
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -385,3 +385,3 @@
 
-    from chamados.services.vigia_fio import competencia_do_dia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga, tripla_da_competencia
     if not dry_run:
@@ -396,3 +396,3 @@
             cursor.execute(f'LOCK TABLE {tabela} IN SHARE MODE')
-    if competencia_do_dia_entregue(data, colaborador.empresa):
+    if competencia_ja_paga(*tripla_da_competencia(data, colaborador.empresa)):
         return {'recusada': False, 'ja_decidido': None, 'minutos': _min, 'entregue': True}
```

**M5 — Abandono volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:374`.

```diff
diff --git a/app/ponto/management/commands/marcar_abandono_provisorio.py b/app/ponto/management/commands/marcar_abandono_provisorio.py
--- a/app/ponto/management/commands/marcar_abandono_provisorio.py
+++ b/app/ponto/management/commands/marcar_abandono_provisorio.py
@@ -23,3 +23,4 @@
     def handle(self, *args, **opts):
-        from folha.export import competencia_entregue, travar_entrega
+        from folha.export import travar_entrega
+        from folha.services.competencia_paga import competencia_ja_paga
         from ponto.services.fechamento import competencia_do_fato
@@ -98,3 +99,3 @@
                     mes, ano = competencia_do_fato(colab, dia)
-                    if competencia_entregue(colab.empresa_id, mes, ano):
+                    if competencia_ja_paga(colab.empresa_id, mes, ano):
                         ignorados_entregue += 1
```

**M6 — Materializar volta a recusar pela marca**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:807`.

```diff
diff --git a/app/ponto/management/commands/materializar_turnos.py b/app/ponto/management/commands/materializar_turnos.py
--- a/app/ponto/management/commands/materializar_turnos.py
+++ b/app/ponto/management/commands/materializar_turnos.py
@@ -42,2 +42,4 @@
                     motivos.append("paga")
+                if marcos["fonte_pagamento"] == "paga_fora_do_sistema":
+                    motivos.append("paga fora do sistema")
                 if motivos:
```

**M7 — Retrato de HE volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:184`.

```diff
diff --git a/app/ponto/services/he_pendente_lavrado.py b/app/ponto/services/he_pendente_lavrado.py
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -338,3 +338,3 @@
     """
-    from folha.export import competencia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga
     from ponto import janelas
@@ -343,3 +343,3 @@
     _ini_a, _fim_a = janelas.janela_anterior(hoje, empresa)
-    if not competencia_entregue(empresa.pk, _fim_a.month, _fim_a.year):
+    if not competencia_ja_paga(empresa.pk, _fim_a.month, _fim_a.year):
         out.append((_fim_a.month, _fim_a.year))
```

**M8 — Tarefa do dia volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:974`.

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -624,14 +624,6 @@
                 return barrados
-            from folha.models import ExportacaoDominio, anotar_vigencia
-            from folha.export import competencia_entregue
+            from folha.services.competencia_paga import competencias_ja_pagas
             triplas = {(c.empresa_id, f.month, f.year) for c, d in pares if c.empresa_id
                        for f in [janela_atual(d, c.empresa)[1]]}
-            if not triplas:
-                return set()
-            linhas = list(ExportacaoDominio.objects.filter(
-                empresa_id__in={e for e, m, a in triplas},
-                mes__in={m for e, m, a in triplas}, ano__in={a for e, m, a in triplas}))
-            anotar_vigencia(linhas)  # uma leitura para TODAS as triplas
-            entregues = {t for t in triplas if competencia_entregue(*t, exportacoes=[
-                x for x in linhas if (x.empresa_id, x.mes, x.ano) == t])}
+            entregues = {t for t, paga in competencias_ja_pagas(triplas).items() if paga}
             return {(c.pk, d) for c, d in pares if c.empresa_id
```

**M9 — Cobrança deixa de ler a marca**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:150`.

```diff
diff --git a/app/chamados/services/cobranca_folha.py b/app/chamados/services/cobranca_folha.py
--- a/app/chamados/services/cobranca_folha.py
+++ b/app/chamados/services/cobranca_folha.py
@@ -46,3 +46,3 @@
     from ponto.janelas import janela_atual
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
 
@@ -77,3 +77,3 @@
     if chave not in cache:
-        cache[chave] = competencia_ja_paga(*chave, fonte=True)
+        cache[chave] = 'exportacao' if competencia_entregue(*chave) else None
     if cache[chave]:
```

**M10 — Marco deixa de mostrar a marca**

Testemunha em `app/ponto/tests/test_marco_da_competencia.py:88`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1916,6 +1916,6 @@
     from django.db.models import Q
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
     from holerite.models import Holerite
     from ponto.models import FechamentoMensal
-    fonte = competencia_ja_paga(empresa_id, mes, ano, fonte=True)
+    fonte = 'exportacao' if competencia_entregue(empresa_id, mes, ano) else None
     m = {
```

**M11 — Individual volta a consultar K6 sem as linhas lidas**

Testemunhas em `app/folha/tests/test_competencia_ja_paga.py:106`, `:116` e `:141`.

```diff
diff --git a/app/folha/services/competencia_paga.py b/app/folha/services/competencia_paga.py
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -26,3 +26,9 @@
     tripla = _tripla(empresa_id, mes, ano)
-    return competencias_ja_pagas([tripla], fontes=fonte)[tripla]
+    from folha.export import competencia_entregue
+
+    if competencia_entregue(*tripla):
+        return 'exportacao' if fonte else True
+    marca = CompetenciaPagaForaDoSistema.objects.filter(
+        empresa_id=tripla[0], mes=tripla[1], ano=tripla[2], ativo=True).exists()
+    return ('paga_fora_do_sistema' if marca else None) if fonte else marca
 
```

**M12 — Individual ignora a marca**

Testemunhas em `app/folha/tests/test_competencia_ja_paga.py:143` e `:294`.

```diff
diff --git a/app/folha/services/competencia_paga.py b/app/folha/services/competencia_paga.py
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -26,3 +26,6 @@
     tripla = _tripla(empresa_id, mes, ano)
-    return competencias_ja_pagas([tripla], fontes=fonte)[tripla]
+    origem = competencias_ja_pagas([tripla], fontes=True)[tripla]
+    if origem == 'paga_fora_do_sistema':
+        origem = None
+    return origem if fonte else origem is not None
 
```

### Fila

A janela das duas leituras do K6 na main segue aberta. O selo exclusivo dessa janela saiu conforme C-3. A cura desta volta passa pelas linhas previamente carregadas pelo K10. `app/folha/export.py:702` e `app/folha/services/competencia_paga.py:68`.

Pendente de certificação pelo Code e opus verificador. Suíte, RED por execução e morte dos 12 mutantes [nao verificado]. [nao verificado]

## 23/12 11:54 · sessao 359b1b01594a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 8 | fila 1 | proximo: encerrar a tentativa pelo teto do aval | onde: bin/registro_job.py:458

## 1. Os nove bloqueios

| Nº | Julgamento | Fundamentação |
|---|---|---|
| 1 | Fecha a classe | A raiz é exportada antes das chamadas filhas e respeitada pelo escritor. `bin/suite.sh:39`, `bin/volta_intermediaria.sh:17,124`, `bin/suite_impacto_host.sh:18`, `bin/acorda.py:276`, `bin/registro_job.py:90,488`. |
| 6 | **BLOQUEIA B1** | Fecha a espera bloqueante ordinária, mas perde contagens de avisos entre processos. `bin/registro_job.py:35-60,458-470,548-586`. |
| 7 | **BLOQUEIA B2** | Corrige o redirecionamento externo da volta e limpa a decisão antes da segunda pista. Permanece decisão atribuída a etapa que não executou. `bin/volta_intermediaria.sh:117-175`, `bin/suite.sh:708-722`. |
| 8 | Fecha a classe | A declaração da bateria inclui a opção que seleciona o comportamento especial do selo. `bin/suite_impacto_host.sh:46,92-94`. |
| 9 | **BLOQUEIA B3** | Os fatos auxiliares passaram para pipe, porém o registro durável continua disputando recursos do canal original. `bin/suite.sh:282,993-1006`, `bin/registro_job.py:206-224,302-319`. |
| 10 | **BLOQUEIA B4** | Corrige caminhos absolutos e relativos convencionais. Caminhos válidos rejeitados pelo filtro continuam descobertos. `bin/registro_job.py:268-280,436-446,627-632`. |
| 11 | **BLOQUEIA B5** | Conta os rastros disponíveis, mas pode atribuí-los à porta errada. `bin/registro_job.py:663-686`. |
| 12 | Fecha a classe do prazo | Recuperação e varredura têm orçamentos independentes. O vencimento produz situação indeterminada e progresso. R10 conserva o prazo ativo. `bin/registro_job.py:690-714`, `bin/tests/test_registro_job.sh:388-403,441-462`. |
| 13 | **BLOQUEIA B6** | O parser e os chamadores instrumentados sanitizam seus erros. A entrada CLI direta permanece exposta à falha anterior ao carregamento do módulo. `bin/registro_job.py:1,766-823`, `bin/suite.sh:44-56`, `bin/volta_intermediaria.sh:20-32`, `bin/suite_impacto_host.sh:21-33`, `bin/acorda.py:249-289`. |

### Contraexemplos

**B1 — BLOQUEIA, nº 6.** Executar pela CLI um comando inexistente com `REGISTRO_JOB_AVISO_FD=-1`. O filho incrementa `_avisos_perdidos` ao falhar o aviso e termina com `os._exit`. O pai recebe apenas `E`, publica o resultado AMBIENTE e conserva contagem zero. O escritor conseguiu concluir o registro, embora a perda conhecida tenha desaparecido. R19 verifica a recusa do executável, mas omite a contagem. `bin/registro_job.py:54-60,257,458-470,548-586`, `bin/tests/test_registro_job.sh:929-943`.

**B2 — BLOQUEIA, nº 7.** Volta com árvore válida, sem Python tocado, `OUT.log` gravável e `OUT.porque` indisponível para escrita. A suite não é chamada, `testes_rc` conserva 71 e o registro recebe `decisao=suite` com evidência. A proteção `etapa_decidida` confirma somente que o grupo externo chegou ao final. R20 cobre a falha do redirecionamento externo. `bin/volta_intermediaria.sh:92-118,119-135,154-175`, `bin/tests/test_registro_job.sh:978-982`.

**B3 — BLOQUEIA, nº 9.** Suite com `TMPDIR` no mesmo filesystem do acervo e disponibilidade de inodes suficiente apenas para a execução original. A abertura pode consumir os últimos inodes com o JSON e o lock permanente, inclusive quando `rodando` falha. O `mktemp` original passa a falhar por interferência do registro, produzindo rc 3. O pipe elimina os dois auxiliares específicos, enquanto a precedência contratual de `_RCF` continua ausente. `bin/suite.sh:282,993`, `bin/registro_job.py:115-122,206-224,302-338`. Disponibilidade real do filesystem [nao verificado].

**B4 — BLOQUEIA, nº 10.** Chamar a volta com `OUT="$RAIZ/logs/OBRA/volta com espaco"`. A porta aceita o caminho, produz o log e entrega sua referência absoluta. O filtro rejeita o espaço e substitui a evidência por `bin/volta_intermediaria.sh#decisao`. A própria medida classifica o log válido como descoberto. R16 prova apenas caminhos aceitos pelo filtro. `bin/volta_intermediaria.sh:87,155-175`, `bin/registro_job.py:268-280,443-445,627-632`, `bin/tests/test_registro_job.sh:812-823`.

**B5 — BLOQUEIA, nº 11.** A chamada válida `sombra.sh --com-a-sombra 'simular_folha foto teste' -- true` produz um rastro atribuído a `simular_folha.sh`. O total global permanece correto, mas o total por porta exigido em F8 fica errado. A ressalva publicada reconhece a ambiguidade. `bin/sombra.sh:587-591`, `bin/sombra_trava.sh:22-31`, `bin/registro_job.py:676-684,759`.

**B6 — BLOQUEIA, nº 13.** A invocação direta do escritor para `medida`, diante de módulo indisponível ou falha de inicialização do interpretador, carece da proteção externa usada pelas três portas Bash. A sanitização depende de Python alcançar o parser. O diagnóstico bruto nessa condição é justamente o comportamento exercitado por R18/M8b no dado fornecido. `bin/registro_job.py:1,766-823,867-868`, `bin/tests/test_registro_job.sh:887-897`. Incidência efetiva dessa falha pela CLI direta [nao verificado].

## 2. Resto do transporte

A busca na árvore não encontrou chamadas produtivas a `abre-adiado`, `fecha-adiado` ou `_recolhe_adiados`. As transições comuns e a CLI permanecem em `bin/registro_job.py:302-457,771-868`. As referências a `abre-adiado` nos selos são as guardas negativas substitutivas autorizadas. `bin/tests/test_registro_job.sh:989,1039,1054`.

As três portas apresentam o protocolo original de aquisição e herança da sombra, sem dependência do escritor de registro. `bin/sombra.sh:571-629`, `bin/simular_folha.sh:61-104`, `bin/diff_janela_he_total.sh:12-42`.

**F1 — FILA.** R23 ainda desativa o prazo para a ação `anota`, que inexiste na CLI atual. O ramo é órfão no selo. Sua origem específica no transporte adiado [nao verificado]. `bin/tests/test_registro_job.sh:1110-1112`, `bin/registro_job.py:771-818`.

**B7 — BLOQUEIA a certificação de F2.** A cópia disponível não contém metadados Git utilizáveis. A comparação independente das três portas com a main está [nao verificado]. A ausência delas no diff fornecido é compatível com a restauração, mas não comprova a identidade exigida.

## 3. Travas do registro

- **Mesmo ID.** A reserva exclusiva usa lock estável e publicação por link exclusivo. A segunda reserva recebe recusa. `bin/registro_job.py:110-122,206-224,302-319`.
- **Pai e filhos.** A abertura libera sua trava antes da execução das filhas. O vínculo pelo `id_pai` é declarativo e dispensa adquirir a trava do pai. `bin/registro_job.py:289-319,413-427`.
- **Recuperador e titular.** A recuperação relê o estado e testa novamente a morte do titular sob a mesma trava do ID. Uma conclusão já publicada impede recuperação posterior. `bin/registro_job.py:363-411`.
- **Ordem operacional.** A suite recolhe o processo da vez antes do fechamento durável. ACORDA fecha o registro após sair de `_passagem`. Nessas ordens não encontrei ciclo de aquisição. `bin/suite.sh:1036-1055`, `bin/acorda.py:218-246,297-313`.

**B8 — BLOQUEIA por perda de registro na transição.** Dois processos usam o mesmo ID. A reserva de A conclui, B toma a trava desse ID e demora na publicação temporária anterior à recusa por colisão. O prazo de A pode vencer em `rodando`. A libera o filho com `S`, que executa sem ID, deixando no acervo a reserva com `nascimento=nao_nascido`. Depois da morte do titular, o recuperador encerra essa reserva como SEM CAUSA, embora o comando tenha executado. R16 verifica a remoção do ID diante da falha, sem verificar a verdade da reserva sobrevivente. `bin/registro_job.py:206-224,302-319,385-411,482,541-569`, `bin/tests/test_registro_job.sh:797-804`.

O dado x_5 informa 35/35 resultados esperados. Esses ensaios foram considerados na leitura. Reexecução independente, equivalência com a main e ocorrência efetiva dos contraexemplos em produção [nao verificado].

## 23/12 11:53 · sessao f86fdd30f346 · - · - · origem=Ronald (tmux)

- Chamado vivo pelo critério de x3 resulta de `VIVOS` e `dia_do_fato(ch, fortes=True)`. A pergunta pode estar vinculada a chamado de outro dia pela autoridade `chamado_que_lista`. `app/chamados/catalogo/motor.py:24`, `app/chamados/juizes.py:90-139`, `app/chamados/services/fio.py:98-119`.
- Pedido gravado pode ser lido pelos campos `tipo`, `hora`, `motivo` de `contexto_json.marcos_faltantes`. O pedido atual vem de `carga_da_tarefa(...).tarefa(p,d)`, projetando `instancias`, `motivo`, `hora`, `razao`, `acoes`, `rota`, `fio` e `verbos`. `app/ponto/management/commands/detectar_ausencias.py:480-502`, `app/chamados/services/tarefa_do_dia.py:44-70`, `app/chamados/services/tarefa_do_dia.py:301-354`.
- A tarefa declara zero escritores. O crédito de perguntas deixou de relavrar durante leitura e o cache do catálogo de ausências reside em memória. Há handlers que escrevem logs em arquivo. Recomendo desabilitar logging na sonda independente. `app/chamados/services/tarefa_do_dia.py:1280-1289`, `app/chamados/services/raiox.py:65-166`, `app/ponto/catalogo/ausencias.py:240-287`, `app/config/settings/saas.py:138-176`. Ausência absoluta de efeitos transitivos e duração real [nao verificado].

## 23/12 11:53 · sessao bfdcbdcd4051 · - · - · origem=Ronald (tmux)

- Lâmpadas e marcos previstos: `periodos_do_dia(cel, None, com_intervalo=False, vinculos_por_id=carga.vinculos_por_id(cid))`. Os `papeis` retornam `chave`, `acesa`, `luz`, `tipo_real` e `instante_marco`. `app/ponto/juiz_batida.py:109-122,225-371`
- Agrupar `carga.turnos(p)` pela `data_turno`, deduplicando batidas pelo PK e ordenando pelo timestamp, conforme a autoridade. `app/ponto/turnos.py:3384,3442-3468`
- Identificar a batida pelo único HH:MM correspondente no turno e conferir `tipo_real` quando disponível. A ata carece de PK e minutos ambíguos são inconclusivos. `app/ponto/services/cartorio.py:751-755`, `app/ponto/turnos.py:1618-1629`
- Comparar o timestamp real local com `instante_marco`, preservando a data do turno noturno. `app/ponto/turnos.py:873-888`, `app/ponto/management/commands/gerar_celulas.py:36-69`
- Classificar as pausas por `CelulaDia.PARES_PAUSA_DNA` e a saída final por `hf`. `app/escala/models.py:1810-1827`
- O mapa `papel_por_minuto_da_ata` exclui dias sem uma das pontas, portanto perderia a classe de saída final apagada. `app/ponto/turnos.py:1699-1700`

Tempo efetivo e cobertura dos oito casos [nao verificado].

## 23/12 11:53 · sessao 3beeefc86548 · ESMERIL-DA-FABRICA · verificador · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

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

_6795 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
