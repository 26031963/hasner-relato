# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 00:48** · publicado em **22/12/2026 00:50** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 00:48 · sessao 3b55f9205e82 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar o recorte, RED e mutantes da t8 | onde: app/ponto/services/fechamento.py:2007

[**r.md completo**](</tmp/tmp.Uc0GtaaoCu/r.md>), com a tabela D17, o comando do recorte e os 18 mutantes M59–M76 em diffs isolados.

## Entrega

- A composição existente conserva a passagem da O44 em competência trancada sem TXT. A F6 anterior permanece aplicável. `app/ponto/services/fechamento.py:2007`, `app/chamados/services/materializacao.py:921`.
- Migradas as portas de aprovação avulsa de justificativa e materialização de saída retroativa, incluindo oferta, escrita, célula e mensal. `app/ponto/views.py:1678`, `app/ponto/views.py:3375`, `app/ponto/services/justificativa.py:344`.
- Corrigidos os dublês da D19, a leitura em lote das folgas e a fixture C13. `app/ponto/tests/test_resolver_f1a_grade.py:171`, `app/chamados/tests/test_e4_backfill_porta_c3.py:561`, `app/escala/folgas.py:118`, `app/ponto/tests/test_revisar_par_relampago.py:40`.

O recorte local sem banco passou **188 testes**. O RED da validação em competência trancada sem TXT foi observado antes da cura. `app/ponto/tests/test_resolver_f1a.py:348`.

Suite ORM, certificação RED-CERTO e Opus [nao verificado]. [nao verificado]

## D17 — comparação com a base 7051de2c0

| Porta | Trancada sem TXT, base → t8 | Trancada com TXT, base → t8 | TXT sem tranca, base → t8 |
|---|---|---|---|
| Validação/materialização | Toque permitido → permitido, preservada F6 | K6/F6 nos ramos guardados → recusa humana com motivo | K6/F6 nos ramos guardados → ato avulso autorizado. `app/chamados/services/materializacao.py:921` |
| Declaração de folga | Declara e relavra → permitido | Foto escrita, célula protegida → recusa | Foto escrita, célula protegida → relavra avulsa. `app/ponto/services/declarar_dia.py:109` |
| Calendário de folga | Escolha e relavra → permitido | Foto escrita, célula protegida → recusa | Foto escrita, célula protegida → relavra. `app/escala/folgas.py:143` |
| Feriado vira trabalho | Edição permitida → permitida | K9 recusa → recusa com motivo | K9 recusa → edição e relavra. `app/ponto/portas/celula.py:767` |
| Cartório | Toque permitido → permitido | Guardas K6/K9 → recusa humana | Guardas K6/K9 → relavra humana. `app/ponto/services/cartorio.py:1107` |
| Regeneração | Permitida → permitida | K9 conserva → recusa humana | K9 conserva → relavra avulsa. `app/ponto/portas/celula.py:283` |
| Evento mensal | Evento L113 → evento legado | L113 fora da guarda → recusa da autorização nova | L113 fora da guarda → relavra e retrato no atomic. `app/ponto/services/fechamento.py:2257` |

Os selos O44 permaneceram sem edição. A execução integrada deles está [nao verificado].

## D19 e D21

O trace do backfill revelou primeiro a importação de `NAO_FECHADOS` no módulo dublado e, depois, o `TypeError` pelo argumento `ato_humano` ausente no lambda. Ambos corrigidos na fixture. `app/chamados/tests/test_e4_backfill_porta_c3.py:561`, `app/chamados/tests/test_e4_backfill_porta_c3.py:638`.

A catraca de folga passou na execução estrutural local. `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177`.

A restauração C13 ganhou o superusuário ativo e a asserção do nascimento da pauta DP. Os quatro testes ORM de x_9 após essa correção estão [nao verificado]. `app/ponto/tests/test_revisar_par_relampago.py:40`, `app/ponto/tests/test_revisar_par_relampago.py:299`.

## Mutantes

| Mutante | Regra retirada ou adulterada |
|---|---|
| M59 | Voltar a trancar sem TXT |
| M60 | Dispensar F6 sem TXT |
| M61 | Retirar a recusa da tranca com TXT |
| M62 | Apagar a recusa F6 anterior |
| M63 | Retirar o leitor de folgas da pessoa |
| M64 | Consultar folgas por opção de calendário |
| M65 | Apagar o veto da oferta de aprovação |
| M66 | Retirar a autorização do POST de aprovação |
| M67 | Oferecer saída retroativa mesmo com veto |
| M68 | Retirar a autorização do POST de saída |
| M69 | Pular a relavra das decisões DP |
| M70 | Pular a relavra da célula |
| M71 | Pular o recálculo mensal |
| M72 | Retirar a trava de Empresa anterior à do colaborador |
| M73 | Recolocar F6 na abertura autorizada pelo TXT |
| M74 | Retirar a proteção do holerite |
| M75 | Retirar GUARDA_COMPETENCIA |
| M76 | Confundir F6 anterior com veto prévio à validação |

Os diffs e as respectivas mordidas constam integralmente no [r.md](</tmp/tmp.Uc0GtaaoCu/r.md:107>).

M59–M62, M69–M71 e M73–M76 produziram falhas de asserção nos ensaios locais em memória. M63–M68 e M72 aguardam execução pelo Code [nao verificado].

M46–M58 conservam os sítios de aplicação. A execução deles e a correspondência exata dos diffs M1–M45 estão [nao verificado], pois os diffs numerados M1–M45 não vieram no brief.

## Portas pendentes

- Central, inclusive aceite avulso de folga. `app/chamados/services/acoes_disputa.py:19`.
- Correção do vínculo. `app/colaboradores/services/vinculo.py:358`.
- Cobrança humana. `app/chamados/services/cobrar_dia.py:41`.

LEI-AKITA: origem=app/ponto/services/fechamento.py:2007, testemunha=app/folha/export.py:709, RED=app/ponto/tests/test_resolver_f1a.py:348, quem-mais-le=app/escala/folgas.py:143 e app/ponto/portas/celula.py:283, juizes novos=0, padrao=Single Writer Principle

Nenhum commit, operação de banco ou deploy executado. [nao verificado]

## 22/12 00:44 · sessao c1ed1a881ad8 · TETO-PAUSA-POR-DURACAO · leitura · origem=Code

RESUMO: achado | proximo: conferir bases equivalentes na sonda e decidir o ! da BATIDA | onde: app/ponto/motor_calculo_v2.py:1334

A comp. 12 tem **9 pessoas, 58 dias e 1.469,94 minutos de excesso aritmético na 8069**, na geometria informada pelos anexos. A confirmação do valor final de folha exige conferir a pausa efetivamente descontada, os minutos fora da janela e os créditos parciais. Fonte: `x_1_teto_classes.md:20`, `x_2_dias.txt:178-334`, `app/ponto/services/fechamento.py:1264-1269`.

O sítio do teto foi confirmado na cópia. A correspondência do hash com a main de produção, a execução dos testes e a execução da sonda estão [nao verificado]. [nao verificado]

# A. TABELA COMPLETA DE CASOS

## Convenções

Para reduzir a extensão das referências nesta tabela:

- **M** = `app/ponto/motor_calculo_v2.py`
- **L** = `app/docs/LEIS.md`
- **C** = `app/docs/CORTES.md`
- **T** = `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`
- **B** = `app/ponto/tests/test_o280_bateria_da_lei.py`

A pausa tem duas dimensões independentes no cadastro:

- **Fixa ou duração** determina se existem horários declarados para o intervalo. `app/escala/models.py:241-259,335-354`.
- **Marca indenizável S/N** determina a intenção de indenizar a pausa não batida, sujeita à declaração com trilha. `L:79-80`, `C:828`, `T:60`.

A coluna MARCADA do anexo precisa ser conferida nessas duas dimensões. O próprio teste vivo contém escala por duração com marca indenizável verdadeira. `T:251-275`. [nao verificado]

## Regra da conta

Para dia previsto, com jornada bruta \(B\), pausa contratual devida \(D\), pausa efetivamente gozada \(G\), trabalho \(T_r\) e pontualidade apurada nas pontas \(R\):

- Previsto contratual = \(B-D\).
- Trabalhado = tempo efetivo do turno menos a pausa reconhecida e descontada.
- 8069 = \(\min(R,\max(0,B-D-T_r))\), considerando também a presença fora da janela prevista pela L-093.
- 0243 = suprimido integral quando \(D-G>10\), observadas as condições específicas do regime.
- HE respeita a jornada contratual, a autorização, o intervalo indenizado e a tolerância aplicável.

Fundamento: CLT arts. 58, 71 e 74, `L:79-82,113,117`, `M:1330-1345,2019-2057`, `C:938`.

Os horários abaixo são casos sintéticos de certificação, salvo aqueles expressamente identificados como medidos. A coluna main representa leitura estática e asserções dos testes existentes. A execução dos casos novos está [nao verificado]. Nos exemplos com compensação nas pontas, considera-se janela de HE autorizada ou desativada. [nao verificado]

### A.1. Pausa batida em jornada contínua

Todos os valores estão em minutos. A sequência numérica é **previsto / trabalhado / pausa / 8069 / HE / 0025 / 0243**.

| n | Cadastro | Batidas | Regra | Quanto o dia vale, com a conta | Main da cópia | Veredito e teste vivo | [nao verificado]
|---:|---|---|---|---|---|---|
| 1 | Comercial 08–17, CLT, duração 60, pré N | 08:30 E, 12 S, 12:40 E, 17 S | Art. 71 §4, L:80,82,113 | **480/470/40/10/0/0/20**. P=540−60; T=510−40; 8069=min(30,480−470); 0243=60−40 | 540/470/40/30/0/0/20. M:1334-1345,3599-3622 | **Muda −20 na 8069.** Teste análogo de intra: `app/ponto/tests/test_intervalo_universal.py:79`. Sem teste integrado exato |
| 2 | Comercial 08–17, CLT, duração 60, pré N | 07:40 E, 12 S, 13 E, 16:40 S | L:82,113,117 | **480/480/60/0/0/0/0**. T=540−60; min(20,0)=0 | 540/480/60/20/0/0/0. M:1334-1345 | **Muda −20.** `test_intervalo_universal.py:43` protege o gozo. Sem teste exato do teto | [nao verificado]
| 3 | Mesmo horário do caso 2, fixa 12–13, pré N | Mesmas batidas | L:82,113 | **480/480/60/0/0/0/0** | Igual. `app/escala/utils.py:2469-2485` | **NÃO PODE MUDAR.** T:292,524 |
| 4 | Comercial 08–17, CLT, duração 60, pré N | 08:30 E, 12 S, 12:50 E, 17 S | L:80,113 e C:938 | **480/460/50/20/0/0/0**. T=510−50; déficit=20; suprimido=10, tolerado | 540/460/50/30/0/0/0. M:1334,3612 | **Muda −10 na 8069.** T:517 protege 0243=0. Sem teste exato do teto | [nao verificado]
| 5 | Comercial 08–17, CLT, duração 60, pré N | 08 E, 12 S, 13:30 E, 17 S | L:80,82,113 | **480/450/90/0/0/0/0**. T=540−90; R=0 | 540/450/90/0/0/0/0. M:1334-1339 | **NÃO PODE MUDAR o dinheiro do dia.** Sem teste exato | [nao verificado]
| 6 | Comercial 08–17, CLT, duração 60, pré N | 08:30 E, 11 S, 11:30 E, 14 S, 14:30 E, 17:30 S | L:82,113 | **480/480/60/0/0/0/0**. T=540−30−30; min(30,0)=0 | 540/480/60/30/0/0/0, se ambas reconhecidas. M:1334 | **Muda −30.** `app/ponto/tests/test_r1_pausa_de_autoridade_mista.py:116` protege o trabalho entre as pausas. Sem teste exato |
| 7 | Comercial 08–19, duas fixas 12–13 e 16–16:15, pré N | E/S nos seis marcos | L:82,113 | **585/585/75/0/0/0/0**. 660−60−15 | Igual. `app/escala/utils.py:2469-2485` | **NÃO PODE MUDAR.** B:2039 |
| 8 | 12x36 diurno 07–19, CLT, duração 60, pré N | 07:30 E, 11:30 S, 12:30 E, 19:30 S | Art. 59-A, L:82,113 | **660/660/60/0/0/0/0**. 720−60; min(30,0)=0 | 720/660/60/30/0/0/0. M:3137-3162,1334 | **Muda −30.** T:292 protege a pausa fixa. Sem teste exato da duração | [nao verificado]
| 9 | 12x36 dia 07–19, duração 60, pré N | 07:20 E, 12 S, 13 E, 19 S | L:82,113 | **660/640/60/20/0/0/0**. T=700−60; min(20,20)=20 | 720/640/60/20/0/0/0 | **NÃO PODE MUDAR a cobrança legítima.** `app/ponto/tests/test_l093_teto_pontualidade.py:115` protege caso análogo fixo |
| 10 | 12x36 noturno 19–07, fixa 01–02, CLT, pré N | 19:20 E, 01 S, 02 E, 07 S | Arts. 59-A e 73, L:85,113,119 | **660/640/60/20/0/411,43/0**. Noturno=(420−60)×60/52,5 | Igual. M:1090-1126 | **NÃO PODE MUDAR.** `test_l093_teto_pontualidade.py:115` |
| 11 | 12x36 noturno 19–07, duração 60, CCT PR000251/2026, pré N, sem prorrogação cadastrada | 19:30 E, 23:30 S, 00:30 E, 07:30 S | CCT cl.38-d, L:86,113,119 | **660/660/60/0/0/360/0**. Noturno=420−60 | 720/660/60/30/0/360/0, se o pareador reconhece a pausa na mesma jornada. M:1334-1345,1090-1126 | **Muda −30.** `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:55` protege o fator. Interação com cura irmã em E |
| 12 | 12x36 07–19, duração 60, CLT, pré N | 07 E, 11 S, 11:49 E, 19 S | Art.71 §4, L:80 | **660/671/49/0/0/0/11**. 720−49; suprimido=11 | 720/671/49/0/0/0/11. M:3141-3162 | **NÃO PODE MUDAR a 0243.** T:517 protege fronteira de 10. Sem teste exato de 11 | [nao verificado]
| 13 | 6x1 07–13, duração 15, CLT, pré N | 07:20 E, 10 S, 10:15 E, 13 S | Art.71 §1, L:82,113 | **345/325/15/20/0/0/0**. 360−15; 340−15 | 360/325/15/20/0/0/0. M:3599-3622 | **NÃO PODE MUDAR a cobrança legítima.** Sem teste exato | [nao verificado]
| 14 | 12x36 07–19, fixa 12–13, CLT, turno interrompido, pré N | 09:30 E, 12 S, 13 E, 15 S | L:82,113 | **660/270/60/330/0/0/0**. T=330−60; min(150+240,390)=390, sujeito à régua de pontas; 8069 exata [nao verificado] | T=330, desconto intra=0 pelo gatilho de duração. M:3141-3155 | Defeito vizinho de valoração. Fora da BATIDA com pausa já retirada. B:2087 (`expectedFailure`) |

No caso 14, o valor de referência da pontualidade pelas pontas externas, se ambas forem julgadas integralmente, é 390 minutos. A geometria e o valor efetivamente emitido pelas pontas precisam ser confirmados. `L:113,118`, `M:2330-2535`.

### A.2. Pausa sem batida, jornada curta e partes abertas

| n | Cadastro | Batidas | Regra | Quanto o dia vale | Main da cópia | Veredito e teste vivo | [nao verificado]
|---:|---|---|---|---|---|---|
| 15 | 12x36 07–19, fixa 11–12, CLT, pré S | 07:30 E, 19 S | Art.74 §2, L:79,82,113 | **660/630/60/30/0/0/0**. 690−60; déficit=30 | Igual | **NÃO PODE MUDAR.** T:632-641 |
| 16 | 12x36 07–19, fixa 11–12, indenização declarada, pré N, supressão integral comprovada | 07 E, 19 S | Art.71 §4, L:79-82 | **660/720/0/0/0/0/60**. Presença integral; suprimido=60; limite HE=660+60 | Igual. M:2019-2057,3141-3162 | **NÃO PODE MUDAR.** T:321,466 |
| 17 | 12x36 07–19, duração 60, pré S, marca indenizável sem trilha | 07:30 E, 19 S | L:79,82,113, C:828 | **660/630/60/30/0/0/0**. 690−60 | 720/690/0/30/0/0/60 | Defeito conhecido de duração não batida. **8069 permanece 30 nesta cura.** T:251-275,617-631 |
| 18 | 6x1 sábado 07–11, duração padrão 60, pré N | 07 E, 10:40 S | Art.71, L:113, C:764 | **240/220/0/20/0/0/0**. Piso da jornada curta=0 | Igual | **NÃO PODE MUDAR.** `app/escala/models.py:6-19`; B:6058, caso análogo |
| 19 | 12x36 07–19, duração 60, interrompido, pré N | 07 E, 11 S | L:82,113,138, C:764 | **660/240/0/420/0/0/0** pela obrigação contratual e teto líquido. T integral=240 | 720/240/0/480/0/0/0 | Fora da BATIDA. Tensão com caracterização antiga do teto. B:6058-6098, T:380-401 |
| 20 | 6x1 07–13, duração 15, CLT, supressão comprovada, pré N | 07 E, 13 S | Art.71 §§1 e 4, L:80,82; `app/docs/BACKLOG.md:1761` | **345/360/0/0/0/0/15**. Suprimido de 15 | 360/360/0/0/0/0/0. M:3610 | Defeito O270. Fora do teto BATIDA. T:543 |
| 21 | 12x36 07–19, duração 60, pré N | 07 E, 11 S, 12 E, sem saída final | L:88,113, C:825 | **660/240/0/0/0/0/0** para a parte fechada. Pontualidade aguarda encerramento | Guarda zera 8069; crédito do trecho fechado. M:1233-1271,2841-2876 | **NÃO PODE MUDAR.** `app/ponto/tests/test_pontualidade_em_turno_aberto.py:78,143` |
| 22 | 12x36 07–19, duração 60, pré N, duas jornadas verdadeiras | 07 E, 08 S, 18 E, 19 S | L:82,113,118 | **660/120/0/0/0/0/0**. 60+60, vão=600 entre turnos; pontas externas cumpridas | 720/120/0/0/0/0/0, pela O73 em geometria confirmada. M:3023-3077 | **NÃO PODE MUDAR.** B:3796 e `app/ponto/tests/test_pausa_deslocada.py:46` |
| 23 | 12x36 07–19, duração 60, pré N, pausa interna de 2 min | 07 E, 12 S, 12:02 E, 19 S | Art.71, L:80,82 | **660/720/0/0/0/0/60**, pela valoração vigente da pausa abaixo do piso | 720/720/0/0/0/0/60 | **NÃO PODE MUDAR por esta cura.** `app/ponto/turnos.py:485-547`; `app/ponto/tests/test_bug100_intra_da_autoridade.py:87` |
| 24 | 12x36 07–19, fixa 11–12, pré S, parcial aprovada 07–07:15 | 07:30 E, 19 S | Lei 605/49 art.6, L:113 | **660/630/60/15/0/0/0**. Pontualidade 30−15 | Igual. M:1272-1311 | **NÃO PODE MUDAR.** T:687-733 |
| 25 | 12x36 19–07, duração 60, pré S, sem batida de pausa, cauda até 08 | 19 E, 08 S | L:82,85,117; C:825,828 | Com desconto primeiro na base e no trecho diurno, **660/720/60/0/0/480/0**, assumindo CLT, pré-assinalação e base encerrada às 07 | Previsto=720, trabalhado=780, intra=60, HE=0, noturno=480. T:456; M:1090-1126 | **NÃO PODE MUDAR o teto deste dia, que já é zero.** Valoração da duração sem batida é outra fatia |

### A.3. Folga, feriado e tolerâncias

| n | Cadastro | Batidas | Regra | Quanto o dia vale | Main da cópia | Veredito e teste vivo | [nao verificado]
|---:|---|---|---|---|---|---|
| 26 | 6x1/comercial 08–17, fixa 12–13, CLT, folga comum trabalhada | 08 E, 12 S, 13 E, 17 S | L:113,118,120 | **0/480/60/0/0/0/0**, mais 480 de FT | Igual. M:373-386,2818-2839 | **NÃO PODE MUDAR.** B:4624 |
| 27 | Comercial 08–17, fixa 12–13, CLT, feriado sujeito à dobra | 08 E, 12 S, 13 E, 17 S | Súmula 146, L:119-120 e M:1018-1040 | **0/480/60/0/480/0/0**, supondo dia fora da escala | Igual | **NÃO PODE MUDAR.** `app/ponto/tests/test_feriado_sumula146.py:74,81`; B:6285 |
| 28 | 12x36 07–19, fixa 12–13, CLT, feriado previsto | 07 E, 12 S, 13 E, 19 S | Art.59-A, L:119-120 | **660/660/60/0/0/0/0** | Igual | **NÃO PODE MUDAR.** T:588 |
| 29 | Comercial 08–17, fixa 12–13, CLT, pré N | 08:05 E, 12 S, 13 E, 16:55 S | Art.58 §1, tolerância legal 5/10; L:113 | **480/470/60/0/0/0/0** | Igual. M:2324-2328 | **NÃO PODE MUDAR.** B:5689,5770 |
| 30 | Comercial 08–17, fixa 12–13, CCT PR000251/2026, pré N | 08:10 E, 12 S, 13 E, 16:50 S | CCT cl.37, L:692 | **480/460/60/0/0/0/0**. Tolerância 10 por marca e 20 por dia | Igual. M:60-61,2324-2328 | **NÃO PODE MUDAR.** B:5689,5770 |
| 31 | Comercial 08–17, fixa 12–13, CLT, pré N | 08:06 E, 12 S, 13 E, 16:55 S | Art.58 §1 | **480/469/60/11/0/0/0**. 6+5=11 | 480/469/60/0/0/0/0. M:60-61,2324-2328 | Divergência conhecida de tolerância por regime. Fora desta cura. `app/docs/BACKLOG.md:1857` |
| 32 | 12x36 07–19, fixa 12–13, CLT, pré N, HE autorizada | 07 E, 12 S, 13 E, 19:10 S | Art.58 §1, L:117 | **660/670/60/0/0/0/0**. Excedente de 10 tolerado | Igual. M:3218-3228 | **NÃO PODE MUDAR.** B:3906 |
| 33 | Mesmo cadastro do caso 32 | 07 E, 12 S, 13 E, 19:11 S | Art.58 §1, Súmula 366, L:117 | **660/671/60/0/11/0/0**. Excedeu 10, conta integral | Igual. M:3218-3228 | **NÃO PODE MUDAR.** B:3906 |

A tolerância de pontualidade, a tolerância diária de HE e a tolerância sobre intervalo suprimido são grandezas distintas. A main mantém 10/20 na conformidade, 10 na HE diária e 10 no suprimido. `M:47-69`. A confirmação de 21/12 trata especificamente da última. `C:938`.

### A.4. Cadastros impossíveis ou excepcionais

| Cadastro/caso | Resposta pela regra e pelo cadastro | Teste vivo | [nao verificado]
|---|---|---|
| Comercial novo cruzando a meia-noite | Cadastro recusado. A geometria deve receber base compatível. `app/escala/models.py:364-378`, L:126 | Legado caracterizado em T:47-66,575 |
| Ciclo 12x36 novo com base Comercial | Cadastro recusado. `app/escala/models.py:364-378` | T:47-66 caracteriza legado |
| Modo duração com horários fixos de intervalo simultaneamente declarados | O modo derivado passa a fixo. `app/escala/models.py:241-250` | `app/escala/tests/test_intervalo_piso_art71_cadastro.py:105` |
| Duas pausas fixas sobrepostas | Cadastro inválido pela geometria das pausas. `app/escala/models.py:730-756` | `test_intervalo_piso_art71_cadastro.py:439` |
| Pausa de 30 em jornada superior a 6h com ajuste CCT cl.35 | A L-031 admite o ajuste. A validação vigente impõe o piso de 60, configurando problema cadastral separado. L:80; `app/escala/models.py:6-19,598-607` | `test_intervalo_piso_art71_cadastro.py:45`; cobertura do ajuste CCT sem teste exato |
| SDF com pausa batida ou não batida | 0243=0 pela parcela fixa. A identificação cadastral necessária à regra ainda consta sem leitor. L:81 | Sem teste | [nao verificado]

### A.5. Propriedades obrigatórias

| Propriedade | Critério de aceite |
|---|---|
| Partes somam o total | Atraso + antecipada precisam somar exatamente o teto rateado. Cada pausa é retirada uma vez. L:113,154; M:1340-1345 |
| Idempotência | Segunda chamada deve produzir os mesmos minutos e alertas. O teto atual arredonda cada ponta separadamente, exigindo caso específico para resíduos de centésimo. M:1342-1354; T:687-733 |
| Previsto independente do realizado | Os casos com cadastro idêntico mantêm a mesma obrigação contratual. O reconhecimento da pausa determina a aplicabilidade da cura. L:82,113,138 |
| Mesmo número para todos os leitores | Motor, oráculo, lavratura, fechamento, espelho, cartão e TXT devem concordar após a cura. L:60,115,124 |

# B. SÍTIO ÚNICO DA CURA

**`app/ponto/motor_calculo_v2.py:1334-1345`, `_aplicar_teto_pontualidade`.**

A mudança é fazer o teto consumir a obrigação contratual líquida quando o cadastro é por duração e a autoridade já reconheceu e retirou a pausa batida do trabalhado.

A cadeia causal é verificável:

1. O modo duração deliberadamente deixa de emitir os marcos de intervalo. `app/escala/models.py:335-354`.
2. O juiz do previsto subtrai as janelas fixas e deixa o span bruto nos demais casos. `app/escala/utils.py:2395-2485`.
3. O motor efetivamente desconta a intrajornada batida e registra `intra_descontada`. `M:3137-3162,3599-3622`.
4. O teto compara esse trabalhado com o previsto que recebeu. `M:1330-1345`.

Portanto, o defeito nasce na incompatibilidade entre as bases entregues ao teto. Para a BATIDA reconhecida, o pareador já realizou o julgamento necessário. `app/ponto/turnos.py:485-530`.

A autoridade de cadastro existente é `intervalo_cadastrado`, em `app/ponto/juiz_batida.py:136-188`. A prova do desconto está em `PeriodoCalculo.intra_descontada` e no carimbo de pré-assinalação. `M:250-267`.

Há uma ressalva estrutural importante. **Trocar globalmente `minutos_previstos_do_dia` pelo líquido alcança também HE, piso da intrajornada, faltas, abonos e indicadores.** `M:1376-1468,2059-2085`. Além disso, o leitor do intervalo já descontado atualmente conhece apenas o primeiro par fixo. `app/escala/utils.py:2362-2393`.

O ajuste aritmético pode ter um único sítio. Seus insumos precisam atravessar a fronteira do calculador. A certificação global do previsto permanece [nao verificado] se a obra se limitar à 8069.

# C. QUEM MAIS LÊ

## Leitores localizados

| Leitor | Efeito da cura estrita |
|---|---|
| `app/ponto/motor_calculo_v2.py:3077,3548,3882` | Os três caminhos do motor passam pelo mesmo teto |
| `app/ponto/calculador/regras.py:115,281,968-972` | O calculador importa e chama o teto. Recebe o novo número |
| `app/ponto/calculador/alimentacao.py:249-325,607-625` | Precisa transportar os insumos da pausa reconhecida |
| `app/ponto/calculador/periodo.py:821-849` | Releitura e distribuição das pontas precisam concordar |
| `app/ponto/services/credito_parcial.py:80-101` | Pode consumir menos crédito parcial quando diminuir o atraso |
| `app/ponto/services/fechamento.py:1264-1269` | Altera o fechamento após recomposição |
| `app/ponto/services/dia_pago.py:200-210,292-298,1023-1024` | Altera a lavratura diária das pontas |
| `app/folha/export.py:400-416,461-466` | Altera a 8069 com composição e arredondamento vigentes |
| `app/ponto/services/espelho.py:117-118,479,854` | Altera totais e linhas do espelho |
| `app/templates/ponto/espelho.html:53-54,310-324` | Altera minutos e, quando zerados, alertas apresentados |
| `app/relatorios/cartao_pela_celula.py:96-97,175-176,264-267` | Altera cartão e conferência com TXT |
| `app/relatorios/pdf_espelho.py:468-469,547-560` | Altera a apresentação das pontas |
| `app/colaboradores/services/calendario.py:775,806-807` | Pode diminuir ou eliminar o badge diário de atraso |
| `app/relatorios/views.py:559-606` | Altera extrato |
| `app/ponto/services/autorizacao_he_periodo.py:49-50,174-175` | Recebe os valores corrigidos nas comparações |
| `app/inteligencia/management/commands/calcular_scores.py:20-27` | Pode melhorar o indicador de pontualidade |
| `app/ponto/services/esmeril_espelho.py:215-222` | Pode retirar ocorrência que deixa de satisfazer o limiar da assinatura |
| `app/api/views.py:1636-1657` | Pode alterar inconsistência visual. O resumo dessa porta não contém 8069 |
| `app/colaboradores/services/ficha.py:201-213` | Trabalhadas, extras e turnos independem das pontas |
| `app/ponto/management/commands/diff_calculador.py:292-293` | Mede a divergência ou a redução entre autoridades |

O censo completo de leitores indiretos e o impacto numérico de cada apresentação permanecem [nao verificado].

## Selos e catracas

| Selo | Consequência esperada |
|---|---|
| `app/ponto/tests/test_fronteira_pontualidade_completa.py:69-78` | Acusa imediatamente campo novo lido pelo teto e ausente na fronteira do calculador. Sua queda indica integração incompleta |
| T:617-641,647-733 | Caracteriza duração sem batida, fixa, aberto, parcial, previsto zero/None e idempotência. Deve permanecer verde no escopo BATIDA | [nao verificado]
| T:657 | Caracteriza dois períodos com previsto bruto de 720 e 30 de atraso. Pode cair se a cura passar a abranger o vão contratual. Exige confirmação dessa classe |
| `app/ponto/tests/test_l093_teto_pontualidade.py:90-115` | Protege teto, trabalhado intacto e atraso legítimo de 20. Pode permanecer verde com o defeito atual porque utiliza o previsto devolvido pelo juiz |
| `app/ponto/tests/test_l093_trabalhado_real.py:73-110` | Protege presença fora da janela, rateio e compartilhamento da função |
| B:5663,6058-6098 | Caracteriza previstos brutos e cobrança de turno curto. Uma alteração global do previsto alcançaria esses casos |
| `app/relatorios/tests/test_cartao_pela_celula.py:211,221,234` | Protege a composição da 8069 |
| `app/folha/tests/test_porta_do_export.py:425` | Protege linha × badge |
| `app/folha/porta_export.py:691-698,713-737,779-780` | Protege divergências de cartão, TXT e badge após recálculo |
| `app/core/tests/test_medida_leitor_do_dia.py:63` e `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:214` | Protegem a lavratura

[truncado em 20000 de 42078 caracteres]

## 22/12 00:44 · sessao ae23993944da · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: RED dos dois dias provados e conferencia dos quatro dias restantes da comp 12 | onde: app/ponto/motor_calculo_v2.py:2114-2128

## A. Tabela de casos

A referência é a regra aplicada ao cadastro e às batidas, conforme L-110. Os números da main estão em coluna própria. A identificação do commit da cópia e a execução dos testes estão [nao verificado]. [nao verificado]

### Convenções da tabela

- **P** = previsto líquido. O previsto vem do cadastro do dia, conforme L-020 e L-024. `app/docs/LEIS.md:71,75`
- **T** = trabalhado, **G** = pausa gozada ou descontada, **A** = 8069, **H** = HE, **N** = 0025, **I** = 0243. Todos em minutos.
- **F** = pausa com horário fixo. **D** = pausa por duração. **Pre=S** significa `intervalo_indenizavel=False`. **Pre=N** significa `intervalo_indenizavel=True`. `app/docs/LEIS.md:79-82`
- **NV** = [nao verificado].
- **M** = `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.
- **O280** = `app/ponto/tests/test_o280_bateria_da_lei.py`.

### A.1. Dias dos anexos

As horas apresentadas nos anexos estão truncadas ao minuto. Os resultados exatos dependem dos segundos, dos marcos efetivos e da régua aplicável.

| n | Cadastro | Batidas | Regra | Quanto o dia vale | Main após recálculo | Decisão / teste | [nao verificado]
|---:|---|---|---|---|---|---|
| 1 | col474, 17/12. F, desconto de 60, Pre=S. Escala, horário e regime NV. | E19:35 S00:00 E01:00 S05:00 | L-031 complemento, L-032, L-085. CLT art. 71 e 74 §2. `LEIS.md:80,82,119` | T = 265 + 240 ≈ 505. Valor do laudo 504,9439. G≈60. A=0, N=411,3958, I=0. P,H absolutos NV. | T=444,9439, N=411,3958, A=I=0. `x_5_contagem_comp12.txt:2` | **MUDA — defeito provado.** +60 T, nenhuma rubrica TXT. Sem teste específico. `x_2_laudo_b1.md:23,35`, `BACKLOG.md:2940` | [nao verificado]
| 2 | col174, 14/11. 6x1, F, desconto de 60, Pre=S. Marcos exatos e regime NV. `BACKLOG.md:2945` | E18:31 S04:30 E05:30 S06:33 | L-031, L-032, L-035, L-085. `LEIS.md:80,82,85,119` | T bruto≈599+63=662, T efetivo do laudo=512,9277. G≈60,59, N≈390×60/52,5=445,71, A=I=0. P,H NV. | T452,9277, N377,4319, A=I=0. `x_6_contagem_comp11.txt:1` | **MUDA — defeito provado.** +60 T, +68,5714 N. I continua zero. Sem teste específico. `x_2_laudo_b1.md:24,33-36`, `BACKLOG.md:2940` | [nao verificado]
| 3 | col727, 25/11. F, Pre=S, demais dados NV. | E20:00 S21:00, E00:00 sem S apresentada | L-084, L-087, L-088, L-099. `LEIS.md:118,121-124` | Primeiro trecho ≈60. Vão=180,20445, acima do teto de 180. A segunda E está sem fechamento no dado. P,T efetivo,G,A,H,N,I finais NV. | T0,1911, A240,12, N=I=0. Desconto cadastrado 59,8795. `x_5_contagem_comp12.txt:11` | **CADASTRO provável.** A classificação definitiva precisa do DNA. A cura não pode somar a segunda entrada como trabalho por inferência. Sem teste específico. | [nao verificado]
| 4 | col922, 15/12. F, Pre=S, demais dados NV. | E23:11 S05:12, E07:09. Falta a S posterior e possivelmente outro turno. | L-087, L-088, L-099, L-115. `LEIS.md:121,122,124,158` | Primeiro par≈361. Vão=116,4948. O E07:09 sozinho não fecha outro trecho. P,T,G,A,H,N,I finais NV. | T1291,2278, N443,1116, A=0, I=60. `x_5_contagem_comp12.txt:12` | **BATIDA possivelmente trocada ou incompleta.** O total de 1291,23 demonstra que os três instantes apresentados são insuficientes para reconstruir o dia. Sem teste específico. | [nao verificado]
| 5 | col220, 19/12. F, Pre=S, demais dados NV. | E21:30 S03:08 S04:30 E07:00 | L-087 e L-115, papel pela ata e saída posicional depois de pausa fechada. `LEIS.md:121,158` | Se os papéis forem E/S/E/S, G≈82, T bruto≈338+150=488. Com fator reduzido e sem prorrogação, N bruto≈(308+30)×60/52,5=386,29. P,T efetivo,A,H,N definitivo,I NV. | T340,1445, N377,3080, A=I=0. `x_5_contagem_comp12.txt:9` | **TIPO POSSIVELMENTE TROCADO.** O vão de 150,1151 da sonda vai da saída da ata às 07:00, e não mede os 82 minutos da hipótese de descanso. Sem teste específico. | [nao verificado]
| 6 | col922, 20/12. F, Pre=S, demais dados NV. | E23:36 S06:05 E07:05 S09:21 | L-031, L-085, L-132. `LEIS.md:80,119,155` | T bruto≈389+136=525, G=59,5335. Se forem dois trechos da mesma jornada, T efetivo=525,2060. I=0 se devido=60, pois 60−59,5335=0,4665. P,A,H,N definitivos NV. | T465,2060, N301,3699, A=I=0. `x_5_contagem_comp12.txt:13` | **DEFEITO candidato forte.** Os tipos são coerentes com uma pausa batida. Conferir vínculo, DNA e jornada de D+1 antes de confirmar +60. Sem teste específico. | [nao verificado]
| 7 | col220, 10/11. F, Pre=S, demais dados NV. | E21:54 S03:35 S04:31 E06:00 | L-031, L-087, L-115. `LEIS.md:80,121,158` | Se E/S/E/S, T bruto≈341+89=430, G≈56, N=(420−56)×60/52,5=416, I=0. P,A,H,T efetivo NV. | T336,9572, N378,6438, A=I=0. `x_6_contagem_comp11.txt:6` | **TIPO POSSIVELMENTE TROCADO.** N condicional +37,4. `x_3_laudo_b1_lista.md:29-32`. Sem teste específico. | [nao verificado]
| 8 | col220, 12/11. F, Pre=S, demais dados NV. | E21:59 S04:01 S05:00 E06:00 | L-031, L-087, L-093, L-115. `LEIS.md:80,113,121,158` | Se E/S/E/S, T bruto≈362+60=422, G≈59, N≈(420−59)×60/52,5=412,57, I=0, A=0 conforme hipótese do laudo. P,H,T efetivo NV. | T361,6090, N411,4286, A58,39, I=0. `x_6_contagem_comp11.txt:7` | **TIPO POSSIVELMENTE TROCADO.** Tirar 58,39 de A se confirmado. N já próximo do devido. `x_3_laudo_b1_lista.md:29-32`. Sem teste específico. | [nao verificado]
| 9 | col820, 03/11. F, Pre=S, demais dados NV. | E16:53 S21:20, E00:32 | L-084, L-088, L-099. `LEIS.md:118,122,124` | Primeiro trecho≈267. Vão=192,1666, acima de 180. E posterior sem fechamento apresentado. P,T,G,A,H,N,I finais NV. | T207,0943, N=A=I=0. `x_6_contagem_comp11.txt:9` | **CADASTRO/BATIDA a conferir.** Sem prova de pausa batida pertencente à mesma jornada. Sem teste específico. | [nao verificado]

**Distinção essencial para os dias 4 e 5.** O laudo anterior mede uma queda de 68,6 minutos na 0025 e 60 na intrajornada para cada dia. Esses deltas históricos ainda dependem da interpretação das batidas. A última contagem apresenta I=60 para col922 e I=0 para col220. `x_3_laudo_b1_lista.md:34-36,48`, `x_5_contagem_comp12.txt:9,12`

### A.2. Vizinhos que a cura deve preservar

Os seguintes são cenários da bateria ou exemplos derivados da regra. As asserções identificadas são vivas no código da cópia. Sua execução nesta leitura está NV.

Para os exemplos diurnos sem variações de pontas, A=0 e N=0. Para as HE indicadas, considera-se janela desligada ou autorização aplicável, conforme L-097. `app/docs/LEIS.md:113,117`

| n | Cadastro | Batidas | Regra | Quanto o dia vale (P/T/G/A/H/N/I) | Main / teste vivo | Decisão | [nao verificado]
|---:|---|---|---|---|---|---|
| 10 | Comercial 6x1, CLT, 07–15:50, F13–14:30, 90, Pre=S | E06:56 S13:15 S15:57 | L-031/032/033, `LEIS.md:79-83` | 440 / 530−90=440 / 90 / 0 / 0 / 0 / 0 | T440, I0, H0. M:232 | **NAO PODE MUDAR** |
| 11 | Mesmo cadastro anterior | E06:52 S13:30 S15:50 | L-031/032/033, `LEIS.md:79-83` | 440 / 440 / 90 / 0 / 0 / 0 / 0 | M:241 | **NAO PODE MUDAR** |
| 12 | 12x36 diurno, CLT, 07–19, F11–12, 60, Pre=S | E07 S19 | L-031/032, `LEIS.md:79,82` | 660 / 720−60=660 / 60 / 0 / 0 / 0 / 0 | M:334 | **NAO PODE MUDAR** |
| 13 | Mesmo, Pre=N | E07 S19 | CLT art.71 §4, L-031, `LEIS.md:79-80` | 660 / 720 / 0 / 0 / 720−660−60=0 / 0 / 60 | M:466,588 | **NAO PODE MUDAR** |
| 14 | Mesmo, Pre=S | E07 S11 E11:20 S19 | L-031 complemento, `LEIS.md:80` | 660 / 720−20=700 / 20 / 0 / 0 / 0 / 60−20=40 | M:276 | **NAO PODE MUDAR** |
| 15 | Mesmo, Pre=N | E07 S11 E11:20 S19 | L-031 complemento, `LEIS.md:80` | 660 / 700 / 20 / 0 / 0 / 0 / 40 | M:284 | **NAO PODE MUDAR** |
| 16 | Mesmo, Pre=S | E07 S12 E13 S19 | L-032, CLT art.74 §2, `LEIS.md:82` | 660 / 660 / 60 / 0 / 0 / 0 / 0 | M:292 | **NAO PODE MUDAR** |
| 17 | Mesmo, Pre=N | E07 S12 E13 S19 | L-031/032, `LEIS.md:80,82` | 660 / 660 / 60 / 0 / 0 / 0 / 0 | M:524 | **NAO PODE MUDAR** |
| 18 | Mesmo, Pre=N ou S | E07 S11 E11:50 S19 | L-031 complemento, tolerância intra10, `LEIS.md:80` | 660 / 670 / 50 / 0 / 0 / 0 / 0, suprimido10 | M:515 | **NAO PODE MUDAR** |
| 19 | Mesmo, Pre=S | E07 S11 E11:49 S19 | L-031 complemento, `LEIS.md:80` | 660 / 671 / 49 / 0 / 0 / 0 / 11 | Regra explícita. Teste exato NV. `app/ponto/tests/test_intra_tolerancia.py:39` protege suprimido integral acima de 10 | **NAO PODE MUDAR** |
| 20 | Mesmo, Pre=S | E07 S11 E12:30 S19 | L-031/032, L-093, `LEIS.md:80,82,113` | 660 / 720−90=630 / 90 / 0 / 0 / 0 / 0 | `app/ponto/tests/test_motor.py:796` protege outro vão longo. Número exato NV | **NAO PODE MUDAR** |
| 21 | 12x36 noturno, CLT, 19–07, F01–02, 60, Pre=S | E19 S07 | CLT art.59-A, L-031/032/035/085, `LEIS.md:79,82,85,119` | 660 / 660 / 60 / 0 / 0 / (420−60)×60/52,5=411,4286 / 0 | M:302 | **NAO PODE MUDAR** |
| 22 | Mesmo, Pre=N | E19 S07 | L-031/035, `LEIS.md:79-80,85` | 660 / 720 / 0 / 0 / 0 / 420×60/52,5=480 / 60 | M:321 | **NAO PODE MUDAR** |
| 23 | Mesmo horário noturno, CCT vigilantes, Pre=S | E19 S07 | CCT PR000251 cl.38-d, L-036, `LEIS.md:86,693` | 660 / 660 / 60 / 0 / 0 / 420−60=360 / 0 | Teste exato NV | **NAO PODE MUDAR** | [nao verificado]
| 24 | 12x36 CLT, 19–07, F00–01, 60, Pre=S | E19 S00 E01 S07 | L-031/032/035/085 e aval x_1 item 1, `LEIS.md:80,82,85,119` | 660 / 300+360=660 / 60 / 0 / 0 / 411,4286 / 0 | Sem teste específico da volta separada em dois turnos | **MUDA se houver subtração duplicada** | [nao verificado]
| 25 | 12x36 diurno, 07–19, F11–12, 60, Pre=S | E07 S20 | L-031/032, CLT art.59, `LEIS.md:79,82,117` | 660 / 780−60=720 / 60 / 0 / 60 / 0 / 0 | M:328 | **NAO PODE MUDAR** |
| 26 | Comercial, 5x2, CLT, 08–19, F12–13 e 16–16:15, 75, Pre=S | E08 S12 E13 S16 E16:15 S19 | L-031/032/131, `LEIS.md:80,82,154` | 585 / 240+180+165=585 / 75 / 0 / 0 / 0 / 0 | O280:2039,3709 | **NAO PODE MUDAR** |
| 27 | 12x36/Comercial, 07–19, duas F10–11:25 e 14–15:25, 170, Pre=S | E07 S19 | L-031/032, `LEIS.md:79,82` | 550 / 720−170=550 / 170 / 0 / 0 / 0 / 0 | M:471 | **NAO PODE MUDAR** |
| 28 | Mesmo, Pre=S | E07 S20 | L-031/032, `LEIS.md:79,82` | 550 / 780−170=610 / 170 / 0 / 60 / 0 / 0 | M:476 | **NAO PODE MUDAR** |
| 29 | Mesmo, Pre=N | E07 S20 | L-031, `LEIS.md:79-80` | 550 / 780 / 0 / 0 / 780−550−170=60 / 0 / 170 | M:481. Comercial H60, 12x36 H145, saldo anterior | **NAO PODE MUDAR nesta cura** |
| 30 | 12x36, 07–19, F17–18, 60, Pre=S | E07 S16 | L-031/032/093, `LEIS.md:79,82,113` | 660 / 540 / 0 / min(180,120)=120 / 0 / 0 / 0 | M:434 assegura T/G/H/I. A NV | **NAO PODE MUDAR** |
| 31 | 12x36, 07–19, F08–09, 60, Pre=S | E07 S12 | L-031/032/093, `LEIS.md:79,82,113` | 660 / 300−60=240 / 60 / min(420,420)=420 / 0 / 0 / 0 | M:549. A NV | **NAO PODE MUDAR** |
| 32 | 12x36, 07–19, F11–12, 60, Pre=S | E11:15 S11:45 | L-032/084, `LEIS.md:82,118` | 660 / 30−30=0 / 30 / 0 pela L-084 / 0 / 0 / 0 | M:555. A NV | **NAO PODE MUDAR** |
| 33 | Comercial, 08–17, F12–13, 60, Pre=S | E09:30 S12 E13 S15 | L-031/032/093, `LEIS.md:80,82,113` | 480 / 330−60=270 / 60 / 90+120=210 / 0 / 0 / 0 | O280:2055,3718. A NV | **NAO PODE MUDAR** |
| 34 | 12x36, 07–19, F12–13, 60, Pre=S | E09:30 S12 E13 S15 | Mesmas leis, CLT art.71 | 660 / 270 / 60 / min(390,660−270)=390 / 0 / 0 / 0 | Main T330, G0. `motor_calculo_v2.py:3137-3152`; O280:2087, `expectedFailure` | **Saldo anterior, fora da cura** |
| 35 | 12x36, 07–19, F12–13, 60, Pre=S | E07 S08 E18 S19 | CLT arts.4 e 71, L-085/099, `LEIS.md:119,124` | 660 / 60+60=120 / 0, vão externo600 / A NV / 0 / 0 / 0 | O280:3796, dois turnos | **NAO PODE MUDAR** |
| 36 | Comercial, 08–17, F12–13, 60, Pre=S | E09:30, sem S | L-073/088, `LEIS.md:102,122` | 480 / 0 / 0 / A NV / 0 / 0 / 0, aberto | O280:3771 | **NAO PODE MUDAR** |
| 37 | Comercial, 08–17, F12–13, 60, Pre=S | E08:13 S12:06 E12:56, sem S final | L-073/088, `LEIS.md:102,122` | P480, T fechado233, G50 entre marcas, A/H/N/I do dia aberto NV | `app/ponto/tests/test_realizado_do_dia_autoridade.py:61` | **NAO PODE MUDAR** |
| 38 | 12x36 CLT, D60, Pre=N | E07 S19 | L-031/032, `LEIS.md:79,82` | P contratual660 / T720 / 0 / 0 / 0 / 0 / 60 | Main mantém limite legado720, T720/I60. M:251,260 | **NAO PODE MUDAR nesta cura** |
| 39 | 12x36 CLT, D60, Pre=S | E07 S19 | L-031/032, `LEIS.md:79,82` | P contratual660, T líquido660 pelo intervalo pré-assinalado, G60 sem posição conhecida, A/H/I=0, N=0 | Main T720, G0, I60. M:260 | **Saldo da duração, fora desta cura** |
| 40 | 12x36 CLT, D60, Pre=N | E07 S12:10 E13:10 S19 | L-031/032, `LEIS.md:80,82` | 660 / 660 / 60 / 0 / 0 / 0 / 0 | `app/ponto/tests/test_intervalo_universal.py:43` assegura I0. Demais NV | **NAO PODE MUDAR** |
| 41 | 12x36 CLT, D60, Pre=S | E07 S12 E12:40 S19:20 | L-031 complemento, `LEIS.md:80` | 660 / 740−40=700 / 40 / 0 / 700−660−20=20 / 0 / 20 | `app/ponto/tests/test_intervalo_universal.py:79` protege I20 | **NAO PODE MUDAR** |
| 42 | Comercial/12x36 legado, D60, Pre=N ou S, jornada realizada150/240 | Par único fechado | CLT art.71 §1, piso para a duração da jornada, `app/escala/models.py:593-606` | T150/240, G=I=H=0, P/A dependem do horário cadastrado | M:366,373,380,394 | **NAO PODE MUDAR** |
| 43 | Mesmo, realizado241 | Par único fechado | CLT art.71 §1, `app/escala/models.py:593-606` | Jornada acima de 4h requer observar o piso de intervalo. T bruto241, G0. P/A/I definitivos NV | Main T241, I0. M:387,401 | **NAO PODE MUDAR nesta cura** |
| 44 | Jornada prevista de 6h, 07–13, D15, Pre=N ou S | E07 S13 | CLT art.71 §1, L-031, `LEIS.md:79-80` | P contratual345. T bruto360; desconto ou indenização conforme marca. Posição da duração NV | Main T360, I0. M:537,543 | **Saldo da duração** |
| 45 | 12x36, 19–07, D60, Pre=N | E19 S07 | L-031/035, `LEIS.md:79,85` | 660 / 720 / 0 / 0 / 0 / 480 / 60, CLT | Main T720/I60/H0. M:575 | **NAO PODE MUDAR** |
| 46 | Comercial noturno legado, D60, Pre=N | E19 S07 | L-031/091, `LEIS.md:79,126` | P=720−60=660 se esse horário for a jornada declarada; excesso depende do regime de compensação. N depende da prorrogação | Main T720, I60, H240 pelo limite legado480. M:575 | **Saldo legado, fora da cura** |
| 47 | Comercial 6x1, feriado, 07–19, F11–12, Pre=S | E07 S19 | L-097, trabalho no feriado, `LEIS.md:117` | T660, G60, A0, H100=660, N=I=0. P da grade de feriado NV | M:588 | **NAO PODE MUDAR** |
| 48 | Mesmo, Pre=N | E07 S19 | L-031/097, `LEIS.md:79,117` | T720, G0, A0, H100=660, N0, I60 | M:588 | **NAO PODE MUDAR** |
| 49 | 12x36 CLT, feriado de plantão previsto, 07–19, F11–12, Pre=S | E07 S19 | Art.59-A e L-086, `LEIS.md:85,120` | 660 / 660 / 60 / 0 / 0 / 0 / 0 | M:588 | **NAO PODE MUDAR** |
| 50 | Mesmo, Pre=N | E07 S19 | L-031/086, `LEIS.md:79,120` | 660 / 720 / 0 / 0 / 0 / 0 / 60 | M:588 | **NAO PODE MUDAR** |
| 51 | 12x36, folga comum, P0, janela HE ativa, sem decisão | E06:30 S12 | L-093/097, `LEIS.md:113,117` | T real330, pago0, HE/FT pendente330, G=A=N=0, I NV | `app/ponto/tests/test_he100_dia_sem_previsto.py:69,76` | **NAO PODE MUDAR** |
| 52 | Mesma folga, autorizada | E06:30 S12 | L-097, `LEIS.md:117` | P0, T real/pago330, FT330, A=N=0, I NV | `app/ponto/tests/test_he100_dia_sem_previsto.py:83` | **NAO PODE MUDAR** |
| 53 | Comercial, 08–17, F12–13, Pre=S | E08 S12 E13 S17:08 | Tolerância diária de HE da casa, art.58 §1 e Súmula366. `motor_calculo_v2.py:48-60` | 480 / 488 / 60 / 0 / HE0 pela régua vigente / 0 / 0 | O280:3906 | **NAO PODE MUDAR** |
| 54 | Mesmo | E08 S12 E13 S17:15 | Art.58 §1, Súmula366, `motor_calculo_v2.py:48-60` | 480 / 495 / 60 / 0 / 15 integral / 0 / 0 | O280:3906 | **NAO PODE MUDAR** |
| 55 | 12x36, mudança de vínculo entre D e D+1 | E22 S02, E06 S11 | L-132, CLT art.66, `LEIS.md:155` | T240 em D e 300 em D+1. Vão240 é interjornada. P e rubricas conforme cada vínculo, NV | `app/ponto/tests/test_ramo2_heranca_vao.py:424-436` | **NAO PODE MUDAR** |
| 56 | Dia previsto, F60, Pre=S ou N | Nenhuma batida | L-088, `LEIS.md:122` | T=G=H=N=I=0. Falta/furo conforme encerramento e justificativa; A NV | M:602 | **NAO PODE MUDAR** |

### A.3. Cadastros impossíveis ou legados

| Caso | Regra e consequência |
|---|---|
| Horário comercial padrão atravessando meia-noite | O cadastro padrão tem validação impeditiva. Existem horários por dia e dados legados noturnos. `app/escala/models.py:366-379`, `app/ponto/tests/test_noturno_desconta_intervalo.py:133` |
| F18–19 em escala 10–18 | Cadastro novo recusado porque a pausa termina fora do turno. O legado é exercitado em M:408,421. `app/escala/models.py:624-676` |
| Duração de 30 minutos, jornada acima de 6h, Pre=S | A guarda atual pode recusar pelo piso60. A CCT permite 30 mediante ajuste individual. `app/escala/models.py:593-606`, `app/docs/LEIS.md:80,690`. Legado M:491 |
| Duração sem horário | Cadastro possível. A posição da pausa no relógio depende de evidência adicional. A ausência de horário impede recortar a pausa fixa por interseção. `app/escala/models.py:93-109`, `app/ponto/motor_calculo_v2.py:2133-2148` |

### A.4. Propriedades fixas

| Propriedade | Exigência para a cura | Teste existente | [nao verificado]
|---|---|---|
| Partes somam o total | Col474: dois trechos somam o trabalhado do dia, sem tirar a pausa duas vezes | O280:3709,3978; `app/ponto/tests/test_dia_pago_soma.py:79` |
| Idempotência | Reapurar e reler o mesmo fato entrega o mesmo valor | O280:3718; `app/ponto/tests/test_dia_pago_soma.py:160` |
| Previsto independente do realizado | O descanso batido modifica o realizado, preservando o previsto do DNA | L-024 `app/docs/LEIS.md:75`; O280:1339 |
| Todo leitor lê o mesmo número | Motor, período relido, DiaPago, fechamento e TXT precisam concordar dentro da mesma versão | L-095/114 `app/docs/LEIS.md:115,159`; M:133-210 |

A tolerância legal do art.58 §1 é de cinco minutos por marcação e dez no dia. O código documenta expressamente a régua empresarial de conformidade de dez por marcação e vinte no dia, a tolerância HE de dez por dia e a tolerância intrajornada de dez como decisões distintas. `app/ponto/motor_calculo_v2.py:48-69`

---

## B. Sítio único da cura

**Fonte financeira:** `app/ponto/motor_calculo_v2.py:2114-2128`, em `_pausa_pre_assinalada`.

**Mudança:** a decisão sobre descanso já batido deve consumir a evidência da jornada completa, incluindo os trechos posteriores à meia-noite que lhe pertencem, antes de descontar a pausa cadastrada.

O percurso atual explica o defeito:

1. A guarda procura turnos com `data_turno` igual ao dia em julgamento. `app/ponto/motor_calculo_v2.py:2114-2116`
2. A ata e as órfãs consultadas também se restringem àquele dia. `app/ponto/motor_calculo_v2.py:2121-2128`
3. O cálculo mensal junta trechos pela herança entre a saída anterior e a entrada seguinte de até seis horas, com exceções. `app/ponto/motor_calculo_v2.py:2725-2756,2772`
4. O cálculo do período acontece depois dessa atribuição. `app/ponto/motor_calculo_v2.py:2807-2809`

Há uma divergência adicional de alimentação. `_turnos_do_juiz` usa o pareamento sem o mapa de papéis da ata, enquanto `_periodos_via_autoridade` utiliza a autoridade que conhece esses papéis. `app/ponto/motor_calculo_v2.py:547-584,971-986`, `app/ponto/turnos.py:1526-1544`

**A causa financeira está na guarda. A causa geométrica que a alimenta precisa ser respeitada.** O separador de jornada não pode ser substituído pela mera presença de outro período em até seis horas. A regra vigente distingue Base, Partido, Plantão, pausa explícita da ata e mudança de vínculo. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:155`, `app/ponto/turnos.py:389,1464-1487,1798-1801,1830-1832`

O escritor único continua em `app/ponto/motor_calculo_v2.py:2147-2148`. Isso permite que os leitores recebam a mesma geometria e o mesmo valor.

A suficiência de uma alteração exclusivamente no motor depende de a autoridade existente disponibilizar a decisão necessária antes do primeiro período. [nao verificado]

---

## C. Quem mais lê

### C.1. Leitores diretos

| Sítio | Efeito |
|---|---|
| `app/ponto/motor_calculo_v2.py:3128-3169` | Ramo 12x36. Trabalho, intra e noturno |
| `app/ponto/motor_calculo_v2.py:3595-3626` | Ramo Comercial, incluindo 6x1. Trabalho, intra e noturno |
| `app/ponto/motor_

[truncado em 20000 de 43370 caracteres]

## 22/12 00:39 · sessao 8ddd190905db · - · - · origem=Ronald (tmux)

**D/F entregues ao agente principal.**

- Comp. 12: 52 pessoas distintas, 157 dias, 6.750,05 min de 8069 na seleção fornecida. BATIDA representa 9 pessoas, 58 dias, 2.266,96 min lançados e 1.469,943453 min de excesso aritmético. Fonte: `x_2_dias.txt:178-334`.
- A pergunta de lei efetivamente pendente é a inclusão da folga trabalhada no teto da jornada normal do mesmo dia. O universo anteriormente medido apresentou zero dias mistos entre 950 dias carimbados nas competências 11 e 12. Fonte: `app/docs/BACKLOG.md:2945`.
- O RED da cura irmã na competência 12 está fora da seleção fornecida. A interseção completa permanece [nao verificado]. Fonte: `app/docs/BACKLOG.md:2940`.
- Sonda completa encaminhada ao principal, usando a autoridade mensal real e a carga coletiva do pareador. Runtime e resultado de execução [nao verificado]. Fonte: `app/ponto/services/espelho.py:1031`, `app/ponto/turnos.py:3295`.

Nenhum arquivo foi criado, alterado ou removido.

## 22/12 00:39 · sessao df6101752987 · - · - · origem=Ronald (tmux)

### C. Leitores e proteções

| Leitor | Efeito da cura seletiva |
|---|---|
| `app/ponto/motor_calculo_v2.py:373-386` | Reduz atraso e/ou antecipada. HE, noturno, intra e trabalhado são propriedades independentes, linhas 320–396. |
| `app/ponto/calculador/regras.py:115,281,968-972` | Usa o mesmo teto por importação direta. A fronteira precisa receber os dados necessários à decisão. |
| `app/ponto/calculador/periodo.py:821-849` | V3 redistribui a pontualidade pelo período portador. |
| `app/ponto/services/credito_parcial.py:80-101` | Menor atraso pode reduzir o crédito parcial consumido. |
| `app/ponto/services/fechamento.py:1264-1269,1416-1417` | Fechamento e fotografia mensal passam a registrar as pontas corrigidas. |
| `app/ponto/services/dia_pago.py:209,292-298,1023-1024` | Lavratura diária e seus leitores recebem as pontas corrigidas. |
| `app/folha/export.py:400-416,461-466` | Redução da 8069, sujeita ao crédito parcial e arredondamento do fechamento. As demais rubricas permanecem independentes. |
| `app/ponto/services/espelho.py:117-118,479,854` | Resumo e linhas da tela recebem os números corrigidos. |
| `app/templates/ponto/espelho.html:53-54,310-314` | Badges mensais e diários passam a exibir a redução. |
| `app/relatorios/cartao_pela_celula.py:96-97,175-176,264-267` | Cartão e verificação do TXT recebem a rubrica corrigida. |
| `app/relatorios/pdf_espelho.py:468-469,547-560` | Alteram-se as colunas e os totais das pontas. |
| `app/colaboradores/services/calendario.py:775,806-807` | Badge diário de atraso pode cair ou desaparecer. |
| `app/relatorios/views.py:559-606` | Extrato recebe o atraso corrigido. |
| `app/ponto/services/autorizacao_he_periodo.py:49-50,174-175` | Leitura das rubricas corrigidas na comparação. |
| `app/inteligencia/management/commands/calcular_scores.py:20-27` | Pontualidade pode melhorar se reduzir atraso mensal. |
| `app/ponto/services/esmeril_espelho.py:215-222` | Assinatura A1 pode desaparecer se deixar de haver três dias acima de 180 min. |
| `app/api/views.py:1636-1657` | Payload de resumo não contém 8069. Pode mudar a inconsistência visual proveniente dos alertas. |
| `app/colaboradores/services/ficha.py:201-213` | Sua seleção de trabalhadas, extras e turnos é independente das pontas. |
| `app/ponto/management/commands/diff_calculador.py:292-293` | DIFF mede a redução. |

A quantificação dos efeitos desses leitores depende dos créditos, do recálculo e da fotografia existente [nao verificado].

**Catracas e selos**

- `app/ponto/tests/test_fronteira_pontualidade_completa.py:69-78,92-100` acusa imediatamente novos campos lidos pelo teto e ausentes da fronteira. É proteção contra regressão.
- `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:617-641,647-733` caracteriza a main, incluindo teto bruto, pausa fixa, dia aberto, abono, previsto zero/None e repetição do teto. O partido caracterizado na linha 657 pode mudar se comprovado que seu vão é pausa contratual. Os controles sem pausa batida precisam ser preservados na cura BATIDA.
- `app/ponto/tests/test_l093_teto_pontualidade.py:90-104` limita a cobrança contra o previsto retornado pelo juiz. Esse teste pode continuar verde com o defeito atual. As linhas 106 e 115 protegem trabalhado intacto e atraso legítimo de 20 minutos.
- `app/ponto/tests/test_l093_trabalhado_real.py:73,82,92,101,110` protege o minuto bloqueado pela janela, o rateio e o compartilhamento da função.
- `app/relatorios/tests/test_cartao_pela_celula.py:211,221,234` protege a 8069 composta.
- `app/folha/tests/test_porta_do_export.py:425` protege a comparação linha × badge.
- `app/folha/porta_export.py:691-698,713-737,779-780` agrega divergências cartão/TXT e linha/badge. Divergência após recálculo conjunto significa regressão.
- `app/core/tests/test_medida_leitor_do_dia.py:63` e `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:214` protegem a lavratura única, L-095, `app/docs/LEIS.md:115`.

### Observações para B e E

A correção aritmética pertence a `_aplicar_teto_pontualidade`, `app/ponto/motor_calculo_v2.py:1334-1345`. A mesma função serve v2 e v3. A decisão necessita transportar o intervalo contratual e a prova de que o trabalhado perdeu a pausa batida.

O previsto público alimenta faltas, abonos, HE e piso legal, `app/ponto/motor_calculo_v2.py:1376-1468,2059-2085`. Mudá-lo globalmente amplia o alcance além da obra.

O leitor `_intervalo_descontado_no_dia`, `app/ponto/motor_calculo_v2.py:1480-1510`, consulta `app/escala/utils.py:2362-2393`, que conhece somente o primeiro par de marcos. Ele não representa o total das duas pausas. A autoridade cadastral está em `app/ponto/juiz_batida.py:136-188`.

A outra cura trabalha em `_pausa_pre_assinalada`, `app/ponto/motor_calculo_v2.py:2087-2149`. A correção chega ao teto por meio dos minutos trabalhados. O teste de interseção na competência 12 exige batidas, cadastro e carimbos completos [nao verificado].

Nenhum teste foi executado [nao verificado]. [nao verificado]

## 22/12 00:38 · sessao d619a86cebb9 · - · - · origem=Ronald (tmux)

C e a sonda D foram enviados ao agente principal. O censo confirma o escritor único e os sete sítios leitores do carimbo, além dos consumidores das rubricas gravadas.

A sonda usa a apuração real do fechamento em lotes de 100 IDs, transação somente leitura, captura em memória e comparação com o `DiaPago`. O tempo de execução e os resultados adicionais permanecem [nao verificado].

Nenhum arquivo foi criado ou alterado. Não houve execução de testes nem acesso à produção. [nao verificado]

## 22/12 00:38 · sessao e13307bf8809 · - · - · origem=Ronald (tmux)

### Casos para a tabela A

Valores em minutos. Nos casos sintéticos, a coluna main representa leitura estática do código, com execução [nao verificado].

| Caso | Cadastro e batidas | Pela regra: previsto / trabalhado / pausa / 8069 / HE / 0025 / 0243 | Main e efeito | Teste vivo | [nao verificado]
|---|---|---|---|---|
| 1 | Comercial 08–17, duração 60. E08:30 S12 E12:40 S17 | 480 / 470 / 40 / 10 / 0 / 0 / 20. `min(30,480−470)=10` | 8069 30 → 10 | `test_intervalo_universal.py:79` protege a indenização |
| 2 | Comercial 08–17, duração 60. E07:40 S12 E13 S16:40 | 480 / 480 / 60 / 0 / 0 / 0 / 0 | 8069 20 → 0 | Sem teste integrado encontrado. `test_intervalo_universal.py:43` protege o gozo | [nao verificado]
| 3 | Comercial 08–17, fixa 12–13, mesmas batidas | 480 / 480 / 60 / 0 / 0 / 0 / 0 | Igual | `test_intervalo_pre_assinalado_contrato.py:292,524` |
| 4 | Comercial 08–17, duração 60. E08:30 S12 E12:50 S17 | 480 / 460 / 50 / 20 / 0 / 0 / 0 | 8069 30 → 20. Tolerância intra preservada | `test_intervalo_pre_assinalado_contrato.py:517` |
| 5 | Comercial 08–17, duração 60. E08 S12 E13:30 S17 | 480 / 450 / 90 / 0 / 0 / 0 / 0 | 8069 já zero | Sem teste específico encontrado | [nao verificado]
| 6 | Comercial 08–17, duração 60. E08:30 S11 E11:30 S14 E14:30 S17:30 | 480 / 480 / 60 / 0 / 0 / 0 / 0 | 8069 30 → 0, reconhecidas ambas as pausas | `test_r1_pausa_de_autoridade_mista.py:116` protege trabalho entre pausas |
| 7 | Comercial 08–19, duas pausas fixas 12–13 e 16–16:15. Seis batidas nos marcos | 585 / 585 / 75 / 0 / 0 / 0 / 0 | Igual | `test_o280_bateria_da_lei.py:2039` |
| 8 | 6x1 sábado 07–11, duração padrão 60, E07 S10:40 | 240 / 220 / 0 / 20 / 0 / 0 / 0 | Igual | Art.71, `escala/models.py:6–19`, corte `CORTES.md:764` |
| 9 | 12x36 07–19, duração 60. E07 S11 | Trabalhado 240 integral. Previsto contratual 660 pela L-110. A aplicação do teto 420 versus cobrança preservada 480 exige delimitação do corte | 480 hoje | `test_o280_bateria_da_lei.py:6058` |
| 10 | 12x36 noturno CLT 19–07, fixa 01–02. E19:20 S01 E02 S07 | 660 / 640 / 60 / 20 / 0 / 411,43 / 0 | Igual | `test_l093_teto_pontualidade.py:115` |
| 11 | Comercial 08–17, fixa 12–13, folga comum. E08 S12 E13 S17 | 0 / 480 / 60 / 0 / 0 / 0 / 0. FT 480 | Igual | `test_o280_bateria_da_lei.py:4624` |
| 12 | 12x36 diurno, fixa 60, feriado previsto CLT. E07 S12 E13 S19 | 660 / 660 / 60 / 0 / 0 / 0 / 0 | Igual | `test_intervalo_pre_assinalado_contrato.py:588` |
| 13 | Comercial 08–17, fixa 60, feriado não previsto com dobra. E08 S12 E13 S17 | 0 / 480 / 60 / 0 / 480 / 0 / 0 | Igual | `test_o280_bateria_da_lei.py:6285` |
| 14 | Turno aberto. E07 S11 E12 | Trabalho fechado 240, pontualidade zero, HE e indenização zero até fato encerrado | Igual | `test_pontualidade_em_turno_aberto.py:78`, `motor_calculo_v2.py:2841–2876` |
| 15 | 12x36 07–19, duração 60. E07 S08 E18 S19, dois turnos distintos | 660 / 120 / 0 / 0 / 0 / 0 / 0. Vão de 600 entre turnos | Igual se confirmada essa geometria | `test_o280_bateria_da_lei.py:3796`, `motor_calculo_v2.py:3023–3077` |
| 16 | 12x36 curto, fixa 12–13, E09:30 S12 E13 S15 | T=330−60=270 pelo art.71 §2 | Main T330, pausa descontada zero. Defeito de outro gatilho | `test_o280_bateria_da_lei.py:2087` (`expectedFailure`), `motor_calculo_v2.py:3141–3155` |

Leis dos casos acima: L-024, L-031, L-032, L-035, L-036, L-093, L-084, L-085, L-086, L-110 (`app/docs/LEIS.md:75,79–86,113,118–120,138`). A pausa batida curta deve indenizar o suprimido integral quando superior a dez minutos (L-031 complemento, linha 80). A tolerância de pontualidade da empresa é dez minutos por marcação, distinta dos cinco por marcação/dez por dia previstos no art.58 §1 (`motor_calculo_v2.py:44–69,2324–2328`).

### Selos adicionais e limitações

- `test_intervalo_pre_assinalado_contrato.py:617–687` caracteriza duração não batida, fixa pré-assinalada, múltiplos períodos, aberto, abono e previsão zero/None.
- `test_o280_bateria_da_lei.py:5663` sela os previstos brutos 720 de cadastros sem janela. `:5755–5783` protege pontualidade comercial e fronteiras 10/11.
- `test_o280_bateria_da_lei.py:3858–3890` caracteriza dois turnos produzidos por pausa na borda e a discrepância já pinada por `expectedFailure`.
- Cadastro novo Comercial cruzando meia-noite ou ciclo 12x36 de base Comercial é recusado (`escala/models.py:364–378`). O legado cruzado existe na matriz (`test_intervalo_pre_assinalado_contrato.py:47–66,575`).
- A pausa inferior a 15 minutos continua na geometria e deixa de ser gozo financeiro (`turnos.py:485–547`, `test_bug100_intra_da_autoridade.py:87`).

### Cortes e fronteira do cálculo

O corte para duração sem batida até quatro horas está em `app/docs/CORTES.md:764`, o da parte fechada do aberto e ordem do desconto na base/trecho diurno em `:825`, a marca sem trilha em `:828`, e a confirmação da tolerância intrajornada em `:938`.

O cálculo da pontualidade compartilhado já existe em `motor_calculo_v2.py:1150–1344`. O calculador importa esse método, mas seu contexto mínimo recebe apenas o previsto e seus períodos não recebem o desconto da pausa (`calculador/regras.py:90–176`). A cura precisa alimentar a mesma decisão nos dois caminhos. Alterar globalmente a fonte de previsto alcançaria outras famílias (`escala/utils.py:2395–2485`).

A pergunta de lei sobre incluir folga trabalhada no teto em dia misto já consta em `BACKLOG.md:2945`, com exemplo de teto 0 ou 30 minutos. O registro informa zero dias mistos entre 950 dias carimbados das competências 11/12. A contagem do universo integral permanece [nao verificado].

## 22/12 00:37 · sessao 47ec2cd6f057 · - · - · origem=Ronald (tmux)

Seção A enviada ao agente principal, com regras, contas, testes vivos e saldos anteriores identificados. [nao verificado]

A cura tem dois RED previstos no `app/docs/BACKLOG.md:2940`. Os principais vizinhos estão protegidos pela matriz `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:232-643`, complementada pelos casos de pausa dividida, jornada curta, dois turnos, tolerância e invariantes de `app/ponto/tests/test_o280_bateria_da_lei.py`.

Nenhum arquivo foi criado ou alterado. Execução dos testes [nao verificado]. [nao verificado]

## 22/12 00:37 · sessao 85594e9b30fa · - · - · origem=Ronald (tmux)

**B. Sítio da cura** — `app/ponto/motor_calculo_v2.py:2114-2128`. A decisão sobre a pausa pre-assinalada precisa receber a evidência do descanso batido na jornada completa antes de descontar a janela cadastrada. O escritor único permanece em `:2147-2148`.

A divergência nasce porque o pareador atribui trechos distintos a dias diferentes, enquanto o motor reúne os trechos pela herança entre saída e entrada de até seis horas (`motor_calculo_v2.py:2725-2756,2772,2807-2809`). O limite de descanso inferido é três horas no motor contínuo, com exceção da pausa declarada pela ata (`turnos.py:389,1798-1801,1830-1832`; `PROMPTS.md:2852`). Troca de vínculo determina jornada nova pela L-132 (`LEIS.md:155`).

**E. Uma volta e independência** — Dois arquivos são suficientes se a autoridade existente entregar a jornada completa ao escritor. Se a classificação do pareador precisar mudar, serão pelo menos três arquivos [nao verificado]. Dois RED obrigatórios, conforme `BACKLOG.md:2940`, referentes aos dias provados de col174 e col474.

A cura irmã modifica o teto em `motor_calculo_v2.py:1335-1344`, em linhas distintas. Existe dependência aritmética, pois o teto lê o trabalhado. Recomenda-se curar primeiro o desconto duplicado. Nos dois casos provados a 8069 atual é zero (`x_5_contagem_comp12.txt:2`, `x_6_contagem_comp11.txt:1`). A interseção efetiva de casos das duas curas está [nao verificado].

O teste noturno existente cobre a pausa fixa sem marcações (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:302-319`), e o teste de virada de vínculo protege jornadas distintas (`app/ponto/tests/test_ramo2_heranca_vao.py:424-436`). A pausa deslocada que separa dois trechos continua sem o RED específico exigido pelo aval.

## 22/12 00:27 · sessao 2ae9fcf6af8d · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: aplicar o encerramento previsto pelo LACO | onde: app/ponto/services/vigia_pareador_celula.py:99

## 1. Cumprimento da decisão

O diff fornecido cumpre o recorte literal de x_6. Conserva disputa e vigia, retira a grade e recompõe suas catracas. `app/chamados/services/disputa_emissao.py:786`, `app/ponto/services/vigia_pareador_celula.py:37`, `app/ponto/tests/test_contract_no_batida_date.py:234`.

| Bloqueio da ga2 | Destino |
|---|---|
| B1 — autoridade da sobra | Retirado por decisão escrita. Dívida da grade preservada em `app/escala/utils.py:1969`. |
| B2 — mutantes | M_disputa executado. M_sobra e M_reconc saíram junto com a grade. `x_4_placar.txt:5`, `x_6_decisao_laco.md`, seção 3. |
| B3 — impacto da grade | O caminho de alteração foi retirado. DIFF efetivo das competências 10–12 [nao verificado]. |

A redução, entretanto, deixou uma incompatibilidade entre o vigia e a grade restaurada.

## 2. Disputa — confere

- O fechamento, as bordas, a virada e o dia vêm de `turnos_do_colab`. O limite legado de 26 horas permanece como condição da cobrança. `app/chamados/services/disputa_emissao.py:804-824`.
- A saída genuinamente órfã conserva a cobrança, mesmo diante de outro plantão fechado na virada. `app/chamados/services/disputa_emissao.py:806-813`.
- Deixa de ser elegível o falso órfão do plantão fechado com ambas as marcas na madrugada. Volta a ser elegível o órfão do dia seguinte anteriormente absolvido pelo plantão da véspera. `app/chamados/tests/test_cross_meianoite_nucleo.py:94-112`.

O efeito direto é sobre a elegibilidade para perguntas e repasses de chamados. Identidades e quantidades de colaboradores afetados em produção [nao verificado]. `app/chamados/services/disputa_emissao.py:1228-1256`.

## 3. Vigia — bloqueante

O mapa julgado continua com um escritor, `_dia_das_batidas_puro`. O vigia recebe corretamente `t.data_turno`. `app/ponto/turnos.py:3105-3114`, `app/ponto/services/vigia_pareador_celula.py:86-90`.

**A ata ainda pode guardar a órfã na data civil.** A grade restaurada publica marcas não consumidas nessa data, e o cartório transcreve suas órfãs para a ata. `app/escala/utils.py:1965-1985`, `app/ponto/services/cartorio.py:778-787`.

O caso anteriormente coberto pelo teste de banco demonstra a regressão: [nao verificado]

- Turno fechado em D, E 22:00 e S 06:10 de D+1.
- Marco final apagado na ata de D, saída órfã na ata de D+1.
- Com ambos os dias na competência, a ga5 deixa de contabilizar a discordância e pode devolver `cego=0`. `app/ponto/services/vigia_pareador_celula.py:75-101`.

A testemunha anterior foi modificada para guardar a órfã diretamente em D. O novo teste de memória chega a exigir lista vazia quando ela permanece em D+1. `app/ponto/tests/test_vigia_pareador_celula.py:41-44,108-116`.

É regressão no caminho da própria fatia, bloqueante pelo PRINCÍPIO. `CLAUDE.md:162-167`. Quantidade de alarmes efetivamente perdidos em produção [nao verificado].

## 4. Catracas e testes [nao verificado]

As baixas estruturais da disputa são honestas. O registro J da grade e suas cinco ocorrências B1 foram preservados. `app/ponto/tests/test_contract_no_batida_date.py:234,427`, `app/core/tests/test_medida_turno_do_par.py:134-135,269`.

| Medida | Origem | ga5 |
|---|---:|---:|
| J | 30 | 28 |
| B1 | 44 | 43 |
| Derivações | 47 | 46 |
| Ocorrências | 99 | 97 |
| Pareadores | 9 | 9 |

Medições reportadas em x_2, compatíveis com os registros da cópia. `app/core/tests/test_medida_turno_do_par.py:134-135`.

- **M_disputa** morreu pelos motivos corretos, nas três testemunhas de cobrança. `app/chamados/tests/test_cross_meianoite_nucleo.py:85,98,111`.
- **M_vigia** morreu pela mudança de localização da órfã, mas suas testemunhas certificam uma ata cuja localização a grade restaurada ainda não garante. `app/ponto/tests/test_vigia_pareador_celula.py:40,116`.

O afrouxamento encontrado é semântico, na inversão da testemunha anterior do vigia. Nenhuma outra asserção antiga foi removida no diff fornecido. `app/ponto/tests/test_vigia_pareador_celula.py:108-116`.

A inteira fornecida registra 21.161 testes e zero vermelhos. `x_5_volta.txt:1`. [nao verificado]

## 5. Dinheiro e contraexemplo

A restauração byte a byte de `escala/utils.py` é declarada em x_2 e compatível com x_1. A comparação binária independente com a origem fica [nao verificado], pois a cópia disponível não contém o histórico Git.

O diff não apresenta alteração direta de cálculo ou exportação. A disputa altera intencionalmente o conjunto de pendências elegíveis à gravação de perguntas. `app/chamados/services/disputa_emissao.py:1228-1289`.

**Contraexemplo adicional por inspeção** — 12x36, previsão 19:00–07:00, entrada em D às 15:00 e saída em D+1 às 10:30. O par pode fechar dentro do teto de 26 horas pela exceção L-084, enquanto ambas as pontas ficam fora do envelope da grade. A saída pode permanecer órfã em D+1, pois a reconciliação também preserva a guarda das duas pontas distantes. O vigia novo perde essa borda. `app/ponto/turnos.py:1439-1452`, `app/escala/utils.py:665-670,1969,2144`, `app/ponto/services/vigia_pareador_celula.py:99`. Execução desse cenário [nao verificado].

Impacto efetivo em dinheiro, competência exportada e registros de produção [nao verificado].

## 6. Junção com gb3

As baixas precisam ser acumuladas nos dois registros compartilhados. `app/ponto/tests/test_contract_no_batida_date.py:427`, `app/core/tests/test_medida_turno_do_par.py:134-135`.

O saldo J esperado, considerando as três baixas autorizadas do grupo (b), é **30 − 2 − 3 = 25**. `app/docs/RELATO.md:6`, `app/docs/CORTES.md:931`.

O diff de `e703104b3` não está disponível no material fornecido. Conflito textual efetivo e números combinados de B1, derivações e ocorrências [nao verificado].

## Destino

- **Bloqueio 1** — regressão do vigia sobre atas publicadas pela grade ainda vigente. `app/ponto/services/vigia_pareador_celula.py:99`.
- **Fila 1** — dívida já nomeada da grade por turno, incluindo as duas testemunhas de tela. `app/ponto/tests/test_contract_no_batida_date.py:234`.

Aplica-se o encerramento determinado em x_6, seção 3, diante do bloqueio do saldo reduzido.

## 22/12 00:10 · sessao f8d68256c4a3 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar a revisao C13 | onde: app/ponto/services/par_relampago_na_lista.py:305

## Porta migrada

Revisão de par relâmpago, incluindo oferta, POST, trilha e relavra da restauração.

- Manter, ratificar e restaurar continuam disponíveis após o TXT. Os três fechos são consultados pela composição existente, inclusive nas empresas de origem e atual. `app/ponto/services/par_relampago_na_lista.py:327`
- A restauração relavra a célula e o mensal da pessoa dentro do atomic. Uma recusa posterior ao save desfaz o ato. `app/ponto/services/fechamento.py:2394`, `app/ponto/services/par_relampago_na_lista.py:529`
- O controle do detector automático permanece por K6. `app/ponto/services/par_relampago_na_lista.py:251`

## Portas pendentes por D15

| Porta | Selo que exige passagem em período trancado |
|---|---|
| Central, inclusive aceite avulso de folga | `app/chamados/tests/test_validacao_respeita_tranca.py:57`, `:68` |
| Vínculo | `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:252` |
| Cobrança humana | `app/chamados/tests/test_cobrar_dia.py:45` |
| Aprovação de justificativa | `app/ponto/tests/test_justificativa_caracterizacao.py:90` |
| Saída retroativa | `app/ponto/tests/test_materializar_saida_caracterizacao.py:120` |

D9 e D10 preservados. `app/ponto/portas/celula.py:862`, `:1157`, `app/escala/folgas.py:479`

## RED e verificação

- Caso de origem e controles da t6 preservados. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:139`, `:368`, `:453`
- Em memória, o recálculo contra a base retornou somente agosto, falhando na asserção que exige julho e agosto. A versão alterada passou. `app/ponto/tests/test_revisar_par_relampago.py:989`
- 120 testes sem banco passaram nos dois recortes executados. [nao verificado]
- A execução ampliada encontrou ausência de `django.db` em `app/ponto/tests/test_juiz_unico_eventos.py:468`.
- Os 13 mutantes abaixo produziram falhas de asserção em ensaios locais em memória. Certificação RED-CERTO pelo Code, suíte integrada e aprovação do opus [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/par_relampago_na_lista.py:305, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_revisar_par_relampago.py:338, quem-mais-le=app/escala/services/cadastro_realidade.py:416 e app/ponto/registro_batida.py:419, juizes novos=0, padrao=Single Writer Principle

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_contract_competencia_lavrada \
  escala.tests.test_foto_folga_continua \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_f1a_grade \
  ponto.tests.test_resolver_passa_na_frente \
  chamados.tests.test_e3_c8b_sem_banco \
  ponto.tests.test_cadastro_futuro_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  ponto.tests.test_saida_noturna_c48_sem_banco \
  chamados.tests.test_fio_k6_sem_banco \
  ponto.tests.test_revisar_par_relampago \
  ponto.tests.test_juiz_unico_eventos \
  ponto.tests.test_feriado_um_juiz \
  ponto.tests.test_lavrar_estoque_par_relampago \
  ponto.tests.test_par_relampago_v3
```

## Mutantes novos

### M46 — Retirar a autorização da oferta

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:338`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -396,5 +396,5 @@
         trilha = trilhas.get(sinal.get('trilha_pk'))
         verbos, rotulo, dia = verbos_do_sinal(colab, empresa_fato, sinal, marcas, sinal['data_ref'], trilha,
-                                              agora=agora, ato_humano=True)
+                                              agora=agora, ato_humano=False)
         if verbos is not None:
             # PAR-C7-RESPOSTAS-2611: (1) o fecho publica o destino Pauta DP; (2) sem dia vivo, o dia mostrado e o
```

### M47 — Retirar a autorização do POST

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:338`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -453,5 +453,5 @@
         trilha = trilhas_do_cron().filter(pk=item['trilha_pk'], objeto_id=item['batida_pks'][0]).first()
     verbos, rotulo, dia = verbos_do_sinal(colab, empresa_fato, item, batidas, dia_lavrado, trilha,
-                                          agora=agora, ato_humano=True)
+                                          agora=agora, ato_humano=False)
     if not verbos or verbo not in verbos:
         return rotulo or ENTREGUE, None
```

### M48 — Ignorar os três fechos

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:360`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -338,5 +338,5 @@
         for comp in dict.fromkeys(competencias):
             motivo = motivo_que_barra_ato_humano(colab, dia, lavrada=comp)
-            if motivo:
+            if False:
                 return motivo
         return ''
```

### M49 — Retirar a proteção da empresa de origem

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:509`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -323,5 +323,5 @@
         return None, erro, None
     eh_historico = item['ramo'] == 'historica'
-    empresas = (colab.empresa,) if colab.empresa_id == empresa_fato.pk else (empresa_fato, colab.empresa)
+    empresas = (colab.empresa,)

     def impedimento(dia, *, ate=None, lavrada=None):
@@ -334,5 +334,5 @@
         competencias = [(empresa.pk, comp) for empresa in empresas
                         for comp in competencias_do_intervalo(dia, ate if ate is not None else dia, empresa)]
-        if lavrada is not None:
+        if False:
             competencias.insert(0, (lavrada[0], tuple(lavrada[1])))
         for comp in dict.fromkeys(competencias):
```

### M50 — Ignorar o fecho no recorte da restauração

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:407`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -362,5 +362,5 @@
     ini, fim = janela_recompute_batida(min(dias), max(dias))
     veto = impedimento(ini, ate=fim)
-    if veto:
+    if False:
         return [VERBO_RATIFICAR], veto, dia
     return [VERBO_RATIFICAR, VERBO_RESTAURAR], '', dia
```

### M51 — Perder o encaminhamento à Pauta DP

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:915`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -402,3 +402,3 @@
             yield dict(sinal, verbos=verbos, rotulo=rotulo, dia=dia if dia is not None else sinal['data_ref'],
                        dia_lavrado=dia is None,
-                       encaminhamento=DESTINO_PAUTA_DP if not verbos and rotulo != COMPETENCIA_MUDOU else None)
+                       encaminhamento=DESTINO_PAUTA_DP if rotulo == ENTREGUE else None)
```

### M52 — Pular o mensal da competência entregue

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:989`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2403,5 +2403,5 @@
     for dia in dias:
         competencia = competencia_do_fato(atual, dia)
-        if competencia in feitas:
+        if competencia in feitas or competencia_exportada(empresas, dia):
             continue
         feitas.add(competencia)
```

### M53 — Conservar a célula anterior à restauração

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:257`, `:989`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2399,5 +2399,5 @@
         if competencia_exportada(empresas, dia):
             from ponto.services.cartorio import julgar_celula
-            julgar_celula(atual, dia, apply_=True, forcar=True, ato_humano=True)
+            pass
     feitas = set()
     for dia in dias:
```

### M54 — Retirar o retrato da competência entregue

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:989`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2407,6 +2407,5 @@
         feitas.add(competencia)
         if competencia_exportada(empresas, dia):
-            recalcular_por_evento(atual, dia, motivo='Batida restaurada após revisão da retratação do cron.',
-                                  ato_humano=True, no_atomic_do_ato=True)
+            recalcular_fechamento_mes(*competencia, colaborador_ids=[atual.pk], propagar_falha=True)
         else:
             recalcular_fechamento_mes(*competencia, colaborador_ids=[atual.pk], propagar_falha=True)
```

### M55 — Retirar a reconferência do recorte efetivo

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:211`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2393,5 +2393,5 @@
             comp = competencias_do_intervalo(dia, dia, empresa)[0]
             veto = motivo_que_barra_ato_humano(atual, dia, lavrada=(empresa.pk, comp))
-            if veto:
+            if False:
                 from ponto.services.par_relampago_na_lista import RevisaoBarrada
                 raise RevisaoBarrada(veto)
```

### M56 — Retirar o rollback da restauração recusada

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:211`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -528,5 +528,4 @@
                          empresas_da_revisao={empresa_fato.pk, colab.empresa_id}, dias_do_fato=(dia_turno,))
     except RevisaoBarrada as erro:
-        transaction.set_rollback(True)
         return False, str(erro)
     if not _decisoes().filter(modelo='Batida', acao=RESTAURAR, objeto_id=batida.pk,
```

### M57 — Ignorar a competência lavrada na composição

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:509`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2014,5 +2014,5 @@
     from folha.export import competencia_fechada_para_celula

-    if lavrada is None:
+    if True:
         mes, ano = competencia_do_fato(colaborador, dia)
         empresa_id = colaborador.empresa_id
```

### M58 — Retirar a proteção da empresa atual

Mordida esperada em `app/ponto/tests/test_revisar_par_relampago.py:509`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -323,5 +323,5 @@
         return None, erro, None
     eh_historico = item['ramo'] == 'historica'
-    empresas = (colab.empresa,) if colab.empresa_id == empresa_fato.pk else (empresa_fato, colab.empresa)
+    empresas = (empresa_fato,)

     def impedimento(dia, *, ate=None, lavrada=None):
```

**Pendências de certificação:** suíte integrada, caso de origem, sombra dos 959 dias, mutantes pelo Code e opus final [nao verificado]. [nao verificado]

## 22/12 00:05 · sessao 003d2dfc81fb · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: injetar DIV e ENTRA e executar a sonda | onde: app/folha/export.py:845

## 1. Rubrica 8792

A 8792 sai efetivamente no TXT quando configurada como `falta_diurna`. O registro 10 contém a quantidade de dias e os registros 11 discriminam as datas. A autoridade é a ausência aprovada cujo tipo desconta, conforme o catálogo vigente. `app/folha/export.py:169`, `app/folha/export.py:215`, `app/folha/export.py:845`.

Há uma diferença de universo importante. A x_1 percorre os fechamentos mensais, enquanto o emissor aplica também `ENTRA` e o filtro de status. `x_1_sonda_contraste.py:79`, `app/folha/export.py:799`, `app/folha/export.py:824`.

## 2. Unidades

| Rubrica | TXT | Holerite |
|---|---|---|
| 0025 | Horas decimais, com redução noturna ou hora cheia conforme a régua | [nao verificado] |
| 0150 | Horas decimais, HE 50% | [nao verificado] |
| 0200 | Horas decimais, HE 100%, feriado e folga trabalhada conforme mapeamento | [nao verificado] |
| 0243 | Horas decimais de intervalo indenizado | [nao verificado] |
| 8069 | Horas decimais de atraso e saída antecipada | [nao verificado] |
| 8792 | Dias | [nao verificado] |
| 0284, 0251, 0286 | Dependente do cadastro da rubrica | [nao verificado] |

Fontes das unidades e eventos: `app/folha/export.py:34`, `app/folha/export.py:400`, `app/folha/export.py:451`, `app/folha/pdf_export.py:34`, `app/ponto/motor_calculo_v2.py:1111`.

O formato de x_8 contém somente a referência numérica mensal. A unidade e o período efetivamente utilizados pelo DP estão [nao verificado].

## 3. Causas a investigar

| Rubrica | Regra e evidência disponível |
|---|---|
| 25 | Pausa descontada do noturno, redução e prorrogação conforme L-035 e L-036. O caso 868 tem excesso localizado de 1,0781 h em 16/11, sujeito à confirmação da lavratura atual. `app/docs/LEIS.md:85`, `app/docs/LEIS.md:86`, `x_saida_sonda.jsonl:29` |
| 150 | Excedente de jornada e autorização de HE. Zero divergências no agregado fornecido. `app/docs/LEIS.md:117`, `x_2_agregado.txt:3` |
| 200 | Folga trabalhada, feriado, segunda faixa de HE e decisão administrativa. A composição individual está [nao verificado]. `app/folha/export.py:455`, `app/docs/LEIS.md:120`, `app/ponto/calculador/regras.py:888` |
| 243 | Pausa efetivamente batida, cadastro do intervalo e tolerância de 10 min. Os candidatos G03 de x_7 perderam a condição de defeito pelo aval posterior. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:934`, `app/docs/RELATO.md:949` |
| 8069 | Cobrança indevida da pausa nos dias confirmados de x_5. Atrasos reais exigem confronto dos marcos externos com as batidas e aplicação do teto de pontualidade. `app/docs/BACKLOG.md:1774`, `app/docs/LEIS.md:113`, `app/ponto/calculador/regras.py:177` |
| 8792 | Falta decidida pelo DP. Há também uma condição verificável pela L-089, quando a data descontada pertence a uma folga efetivamente cadastrada. `app/folha/export.py:169`, `app/docs/LEIS.md:89`, `app/docs/LEIS.md:123` |
| 284, 251, 286 | Dez pares exclusivamente no Domínio. O lançamento avulso é a causa informada no enunciado. `x_2_agregado.txt:8`, `x_2_agregado.txt:9`, `x_2_agregado.txt:10` |

O universo esperado de x_2 é **292 DIV**, **142 iguais** e **15 registros sem correspondência**, considerando todas as rubricas. Os registros `SEM_PAR` carecem de identificador individual. `x_2_agregado.txt:2` a `x_2_agregado.txt:14`.

## 4. Conteúdo de `r.md`

Entrego o conteúdo abaixo para preservar a restrição de somente leitura. A fatia usa índice de zero a `n-1`. O resíduo é calculado sempre como Hasner menos Domínio. A sonda conserva todos os pares recebidos, inclusive os que estiverem fora de `ENTRA`.

A execução em PROD, o tempo de 60 segundos e a cobertura da lavratura atual estão [nao verificado]. A carga histórica do pareador pode exigir a divisão em fatias. `app/ponto/turnos.py:3140`.

```python
DIV_TXT = """__DIV__"""
ENTRA = set()
FATIA = (0, 1)

import json
import re
from collections import Counter, defaultdict
from datetime import date, datetime, time
from decimal import Decimal

from django.utils import timezone

from colaboradores.models import Colaborador
from escala.models import CelulaDia
from escala.services.leitor_celula import grade_da_celula
from folha.export import (
    _feriado_no_mensal,
    _rubricas_map,
    datas_no_periodo,
    eventos_do_fechamento_da_competencia,
    janela_competencia,
    montar_linha_10,
    partes_da_linha,
)
from folha.pdf_export import _fmt
from ponto.calculador.regras import (
    do_dia,
    noturnas_do_dia,
    pontualidade_do_dia,
)
from ponto.catalogo.ausencias import descontam_vigentes
from ponto.janela_he import marco_de_saida, marco_no_dia
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.models import DecisaoHE, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import TOLERANCIA_INTRA_MIN
from ponto.services.cxr_na_lista import cxr_lavrado
from ponto.turnos import (
    CargaDaJanela,
    ausencias_vigentes,
    batidas_apuraveis,
    intervalos_do_turno,
    janela_com_pad,
    pausas_abaixo_do_piso,
)

ANO, MES, COMP = 2026, 11, "202611"
RUBRICAS = {25, 150, 200, 243, 8069, 8792, 284, 251, 286}
AVULSAS = {284, 251, 286}
TIPOS = {"dif", "so_dominio", "so_hasner"}

ZERO = Decimal("0")
EPS = Decimal("0.01")
N60 = Decimal("60")
NV = "[nao verificado]"

LEIS = {
    25: "L-035,L-036,L-087 app/docs/LEIS.md:85,86,121",
    150: "L-097 app/docs/LEIS.md:117",
    200: "L-086,L-097 app/docs/LEIS.md:120,117",
    243: "L-031 app/docs/LEIS.md:79,80",
    8069: "L-084,L-093 app/docs/LEIS.md:118,113",
    8792: "L-039,L-088,L-089 app/docs/LEIS.md:89,122,123",
}

EVENTOS_TXT = {
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
    "folga_trabalhada_diurna",
    "adicional_noturno",
    "intrajornada_diurna",
    "atraso_diurno",
    "falta_diurna",
}

# Somente parte 1 do x_5, dias confirmados.
# id, data, atraso lancado, antecipada lancada, excesso em minutos.
# x_5_diferencas_conhecidas_8069.md:28-84
# app/docs/BACKLOG.md:1774
X5_TXT = """
87 25/10 23.94 0 4.66
87 27/10 0 68.71 58.33
87 30/10 0 60.62 60.62
87 31/10 0 63.85 63.85
87 09/11 0 33.31 33.31
87 15/11 0 12.82 4.74
255 25/10 28.02 0 0.19
255 31/10 40.58 0 10.05
282 18/11 14.71 0 2.37
327 10/11 0 55.01 6.58
327 15/11 50.40 0 50.40
522 21/10 0 14.91 13.96
522 22/10 0 14.94 14.94
522 24/10 0 14.89 14.89
522 25/10 0 14.93 7.71
522 26/10 0 14.93 14.93
522 27/10 0 14.93 14.93
522 28/10 0 14.93 14.93
522 29/10 0 14.93 14.93
522 31/10 0 14.94 14.94
522 01/11 0 14.93 14.93
522 02/11 0 14.93 14.93
522 03/11 0 14.93 14.70
522 05/11 0 14.87 14.87
522 07/11 0 14.84 14.84
522 08/11 0 14.89 12.93
522 09/11 0 14.93 10.02
522 10/11 0 8.98 8.98
522 11/11 0 14.93 14.93
522 12/11 0 14.90 11.53
522 14/11 0 14.31 14.31
522 16/11 0 14.94 14.71
522 17/11 0 14.91 12.69
522 18/11 0 14.94 12.87
522 19/11 0 14.92 14.92
819 23/10 66.41 0 0.93
865 22/10 17.24 0 15.91
865 19/11 14.76 0 14.76
885 28/10 139.60 0 4.49
885 29/10 24.13 0 1.62
885 06/11 22.89 0 1.97
885 16/11 28.32 0 5.62
885 17/11 23.70 0 4.32
885 18/11 21.59 49.39 0.67
932 23/10 42.69 0 42.69
932 25/10 79.14 0 60.00
933 21/10 54.31 0 54.31
933 22/10 59.53 0 58.06
933 04/11 58.45 0 58.45
933 06/11 96.46 0 11.64
933 08/11 44.07 0 0.81
933 11/11 57.51 0 57.51
933 12/11 48.67 0 48.67
933 17/11 51.69 0 4.97
933 19/11 60.05 0 60.00
933 20/11 53.53 0 3.18
934 03/11 17.16 0 6.74
"""


def D(valor):
    return Decimal(str(valor or 0))


def numero(valor):
    if valor is None:
        return NV
    return format(D(valor), ".6f").rstrip("0").rstrip(".") or "0"


def q(valor):
    return json.dumps(valor, ensure_ascii=False, separators=(",", ":"))


def seguro(valor):
    # Somente campos enumerados/codigos; nunca texto livre de cadastro.
    texto = str(valor or "")
    return texto if re.fullmatch(r"[a-zA-Z0-9_?.|=-]{1,64}", texto) else NV


def emitir(tipo, **campos):
    print(tipo, " ".join(
        f"{chave}={valor}" for chave, valor in campos.items()
    ))


def ler_x5():
    dados = {}
    for linha in X5_TXT.strip().splitlines():
        cid, dia_mes, atraso, antecipada, excesso = linha.split()
        dia, mes = map(int, dia_mes.split("/"))
        dados[int(cid), date(ANO, mes, dia)] = (
            D(atraso), D(antecipada), D(excesso),
        )
    return dados


X5 = ler_x5()


def ler_entrada():
    if DIV_TXT.strip() == "__DIV__":
        raise SystemExit("ERRO DIV nao injetado")

    div, iguais, sem_par = {}, set(), Counter()
    for n, linha in enumerate(DIV_TXT.splitlines(), 1):
        partes = linha.split()
        if not partes:
            continue
        tag = partes[0]
        if tag not in {"DIV", "IGUAL", "SEM_PAR"}:
            continue

        try:
            campos = dict(p.split("=", 1) for p in partes[1:])
            if len(campos) != len(partes) - 1:
                raise ValueError()

            if tag == "SEM_PAR":
                emp = campos["empresa"]
                if emp not in {"ja", "jsp", "g3"}:
                    raise ValueError()
                sem_par[emp] += int(campos["n"])
                continue

            r, cid = int(campos["rubrica"]), int(campos["colab_id"])
            par = (r, cid)
            if r not in RUBRICAS or cid <= 0:
                raise ValueError()
            if par in div or par in iguais:
                raise ValueError()

            if tag == "IGUAL":
                if not Decimal(campos["valor"]).is_finite():
                    raise ValueError()
                iguais.add(par)
                continue

            dom = Decimal(campos["dom"])
            has = Decimal(campos["has"])
            tipo = campos["tipo"]
            if (
                tipo not in TIPOS
                or not dom.is_finite()
                or not has.is_finite()
                or (tipo == "so_hasner" and dom != 0)
                or (tipo == "so_dominio" and has != 0)
            ):
                raise ValueError()

            div[par] = (dom, has, tipo)

        except (KeyError, ValueError, ArithmeticError):
            raise SystemExit(f"ERRO entrada_invalida linha={n}") from None

    if not div and not iguais:
        raise SystemExit("ERRO nenhuma linha DIV ou IGUAL")

    k, n = FATIA
    if not 0 <= k < n:
        raise SystemExit("ERRO FATIA invalida")

    return div, iguais, sem_par


# app/folha/export.py:34,224; app/folha/pdf_export.py:34
# Representacao em memoria, com identificadores ficticios.
def referencia_txt(rubrica, valor):
    linha = montar_linha_10(
        "0", COMP, rubrica.codigo_fopag, rubrica.tipo,
        float(valor), "0",
    )
    partes = partes_da_linha(linha)
    return D(_fmt(partes["valor"], rubrica.tipo).split()[0].replace(",", "."))


# app/folha/export.py:388,419,1154
def eventos(obj, feriado):
    if obj is None:
        return {}
    return {
        ev: D(v) for ev, v in eventos_do_fechamento_da_competencia(
            obj, feriado_no_mensal=feriado,
        ) if v
    }


def eventos_da_rubrica(ev, rubrica, mapa):
    return {
        nome: valor for nome, valor in ev.items()
        if nome in mapa and int(mapa[nome].codigo_fopag) == rubrica
    }


def total_txt(ev, rubrica, mapa):
    return sum((
        referencia_txt(mapa[nome], valor)
        for nome, valor in eventos_da_rubrica(ev, rubrica, mapa).items()
    ), ZERO)


def segundos_min(inicio, fim):
    return D((fim - inicio).total_seconds()) / N60


def local(instante):
    return timezone.localtime(instante)


def minuto_local(instante):
    return local(instante).replace(second=0, microsecond=0, tzinfo=None)


# app/ponto/turnos.py:3295,2992,1848
# app/escala/services/leitor_celula.py:494
# app/ponto/models.py:286
# app/folha/export.py:63,146,169
def carregar(ids):
    colabs = Colaborador._base_manager.select_related("empresa").in_bulk(ids)

    mensais = {}
    for f in FechamentoMensal.objects.filter(
        colaborador_id__in=colabs, ano=ANO, mes=MES,
    ).order_by():
        f.colaborador = colabs[f.colaborador_id]
        mensais[f.colaborador_id] = f

    lavras = defaultdict(dict)
    for l in DiaPago.objects.filter(
        colaborador_id__in=colabs, ano=ANO, mes=MES, versao="motor",
    ).order_by():
        l.colaborador = colabs[l.colaborador_id]
        if l.tipo == DiaPago.TIPO_DIA:
            lavras[l.colaborador_id][l.data] = l

    config = {}
    janelas = defaultdict(list)
    for c in colabs.values():
        emp = c.empresa_id
        if emp not in config:
            config[emp] = (
                _rubricas_map(c.empresa),
                _feriado_no_mensal(MES, ANO, emp),
                janela_competencia(c.empresa, MES, ANO),
            )
        janelas[config[emp][2]].append(c)

    descontam = set(descontam_vigentes())
    lista_cxr = cxr_lavrado()
    contextos = {}

    for (ini, fim), membros in janelas.items():
        cids = [c.pk for c in membros]
        carga = CargaDaJanela(membros, ini, fim)

        pad_ini, pad_fim = janela_com_pad(ini, fim)
        lo = timezone.make_aware(datetime.combine(pad_ini, time.min))
        hi = timezone.make_aware(datetime.combine(pad_fim, time.max))

        batidas = defaultdict(list)
        for b in batidas_apuraveis(None, lo, hi).filter(
            colaborador_id__in=cids,
        ).order_by("colaborador_id", "timestamp", "pk"):
            batidas[b.colaborador_id].append(b)

        ausencias = defaultdict(lambda: defaultdict(list))
        for a in ausencias_vigentes(ini, fim).filter(
            colaborador_id__in=cids, status="aprovada",
        ).order_by("data", "pk"):
            for dia in datas_no_periodo(a, ini, fim):
                ausencias[a.colaborador_id][dia].append(a)

        # app/ponto/models.py:1301,1322
        decisoes = {
            (h.colaborador_id, h.data): h
            for h in DecisaoHE.objects.vigentes().filter(
                colaborador_id__in=cids, data__range=(ini, fim),
            )
        }

        for c in membros:
            cid = c.pk
            mapa, feriado, _ = config[c.empresa_id]
            cels = carga.celulas_de(cid, ini, fim)
            vinculos = carga.vinculos_de(cid)
            grade = grade_da_celula(
                c, ini, fim,
                celulas={d: cel for (_, d), cel in cels.items()},
                escalas=vinculos,
            )

            turnos_dia = defaultdict(list)
            todas = {b.pk: b for b in batidas[cid]}
            for t in carga.turnos(c):
                if ini <= t.data_turno <= fim:
                    turnos_dia[t.data_turno].append(t)
                    todas.update((b.pk, b) for b in t.batidas)

            dias_batidas = carga.dia_das_batidas(c)
            batidas_dia = defaultdict(list)
            for pk, b in todas.items():
                d = dias_batidas.get(pk)
                if d is not None and ini <= d <= fim:
                    batidas_dia[d].append(b)

            cxr = lista_cxr(cid, ini)
            dias = {}
            ev_mes = eventos(mensais.get(cid), feriado)

            for g in grade["dias"]:
                d = g["data"]
                linha = lavras[cid].get(d)
                cel = cels.get((cid, d))
                ec = carga.vinculo(c, d)
                aus = ausencias[cid][d]
                faltas = [a for a in aus if a.tipo in descontam]

                # Reutiliza o mesmo projetor do export.
                # Na comp 11 o feriado ja esta classificado no gravado.
                ev = eventos(linha, True) if feriado else {}
                if faltas:
                    ev["falta_diurna"] = D(len(faltas))
                    if cid in mensais:
                        ev_mes["falta_diurna"] = (
                            ev_mes.get("falta_diurna", ZERO)
                            + D(len(faltas))
                        )

                dias[d] = {
                    "c": c,
                    "d": d,
                    "g": g,
                    "cel": cel,
                    "ec": ec,
                    "linha": linha,
                    "aus": aus,
                    "faltas": faltas,
                    "he": decisoes.get((cid, d)),
                    "cxr": None if cxr is None else d.isoformat() in cxr,
                    "batidas": sorted(
                        batidas_dia[d],
                        key=lambda b: (b.timestamp, b.pk),
                    ),
                    "turnos": turnos_dia[d],
                    "vinculos": {e.pk: e for e in vinculos},
                    "ev": ev,
                }

            contextos[cid] = {
                "dias": dias,
                "mensal": mensais.get(cid),
                "mapa": mapa,
                "ev_mes": ev_mes,
                "janela": (ini, fim),
                "feriado": feriado,
            }

    return colabs, contextos


# app/escala/models.py:1831
# app/ponto/juiz_batida.py:136,225
# app/ponto/turnos.py:485,532
def geometria(x):
    if "geo" in x:
        return x["geo"]

    geo = None
    x["geo"] = None

    cel, ec, g = x["cel"], x["ec"], x["g"]
    linha, bs, ts = x["linha"], x["batidas"], x["turnos"]

    if (
        not cel or not ec or not linha
        or cel.trabalha is not True
        or g["tipo_dia"] != "trabalho"
        or g.get("veredito") != "concorde"
        or g.get("orfas") or g.get("sem_ancora")
        or x["aus"] or x["he"]
        or len(ts) != 1
        or ec.tipo_escala.tipo_ciclo == "intermitente"
        or x["c"].isento_ponto
    ):
        return None

    t = ts[0]
    if t.aberto or not t.entrada or not t.saida:
        return None

    if {b.pk for b in bs} != {b.pk for b in t.batidas}:
        return None

    j = periodos_do_dia(
        cel, ec.tipo_escala, vinculos_por_id=x["vinculos"],
    )
    if j["em_aberto"] or j["desalinhado"] or j["orfas"] or j["nao_sei"]:
        return None

    e, s = local(t.entrada.timestamp), local(t.saida.timestamp)
    if (
        minuto_local(t.entrada.timestamp) != j["entrada"]
        or minuto_local(t.saida.timestamp) != j["saida"]
    ):
        return None

    pausas = [(local(a), local(z)) for a, z in intervalos_do_turno(t)]
    if pausas_abaixo_do_piso(t):
        return None

    # Confere a concordancia entre a ata e os instantes apuraveis.
    pausas_ata = (j["intervalo"] or {}).get("pausas", [])
    if [
        (minuto_local(a), minuto_local(z)) for a, z in pausas
    ] != list(pausas_ata):
        return None

    if len(bs) != 2 + 2 * len(pausas):
        return None

    dna = cel.dna or {}
    m = dna.get("marcos") or {}
    if not m.get("hi") or not m.get("hf"):
        return None

    hi, hf = time.fromisoformat(m["hi"]), time.fromisoformat(m["hf"])
    ps = tuple(
        (time.fromisoformat(m[a]), time.fromisoformat(m[z]))
        for a, z in CelulaDia.PARES_PAUSA_DNA
        if m.get(a) and m.get(z)
    )
    if not ps and dna.get("intervalo_livre") is None:
        return None

    cad, fonte = intervalo_cadastrado(
        ec.tipo_escala, x["d"], cadastro=True,
        pausas=ps if ps else (None if dna.get("intervalo_livre") else ()),
    )

    gozado = sum((segundos_min(a, z) for a, z in pausas), ZERO)
    trabalhado = segundos_min(e, s) - gozado

    # app/ponto/janela_he.py:20,42
    me = marco_no_dia(e, hi, dia=x["d"])
    ms = marco_de_saida(s, hi, hf, e, dia=x["d"])

    geo = {
        "e": e, "s": s, "me": me, "ms": ms,
        "pausas": pausas, "gozado": gozado,
        "cad": D(cad), "fonte_cad": fonte,
        "prev": g["minutos_previstos"],
        "trabalhado": trabalhado,
        "marcos_pausa": ps,
    }
    x["geo"] = geo
    return geo


def fato(classe, causa, devido, impacto, regra):
    return {
        "classe": classe, "causa": causa,
        "devido": devido, "impacto": impacto, "regra": regra,
    }


# app/ponto/calculador/regras.py:66
# app/core/regua_cct.py:396
# x_saida_sonda.jsonl:27-34
def contraprova_868(x, v):
    if (
        x["c"].pk != 868
        or x["d"] != date(2026, 11, 16)
        or abs(v - D(8)) > E

[truncado em 20000 de 37293 caracteres]

## 21/12 23:58 · sessao c00fac51a82a · - · - · origem=Ronald (tmux)

- A memória diária gravada está em `DiaPago`, distinguindo `versao='motor'`, dia e ajuste mensal. O leitor `rubricas_do_dia` fornece os campos que a tela e o papel usam. `app/ponto/models.py:286`, `app/ponto/services/dia_pago.py:1007`.
- `CargaDaJanela` fornece as células, os vínculos, os turnos, o mapa de batidas por jornada e a ausência aprovada em lote. A grade deve ser lida com `grade_da_celula`, alimentada pelo dicionário de células e pela lista inteira de vínculos. `app/ponto/turnos.py:3295`, `app/escala/services/leitor_celula.py:494`.
- `periodos_do_dia`, `intervalos_do_turno` e `pausas_abaixo_do_piso` permitem verificar bordas e pausas sem executar o motor mensal. `app/ponto/juiz_batida.py:225`, `app/ponto/turnos.py:485`, `app/ponto/turnos.py:532`.
- Para cálculo independente do noturno, `noturnas_do_dia` reutiliza as funções reais do motor e recebe os parâmetros históricos da régua registrados em `DiaPago.versao_motor`. A janela de HE e demais condições devem ser demonstradas. `app/ponto/calculador/regras.py:66`, `app/core/regua_cct.py:403`.
- O aval vivo confirma a tolerância de 10 minutos. A leitura posterior ainda registra zero defeito de indenização entre os 13 dias acima de 10 minutos examinados. `app/docs/CORTES.md:934`, `app/docs/RELATO.md:949`.
- As frações de tempo e a adequação do custo para 319 pessoas dependem do histórico carregado. Execução e desempenho em PROD [nao verificado]. `app/ponto/turnos.py:3140`.

## 21/12 23:58 · sessao c1aa80407ce8 · - · - · origem=Ronald (tmux)

- **0025**. A referência é a janela noturna, a prorrogação e a hora legal definida pelo regime vigente. `noturnas_do_dia()` aplica as funções reais e retorna minutos de relógio e legais. O carimbo `DiaPago.versao_motor` informa os flags utilizados na lavratura. `app/docs/LEIS.md:84-86`, `app/ponto/calculador/regras.py:66`, `app/core/regua_cct.py:396`.
- **0150/0200**. Verificar excedente, decisões de HE, partição de folga trabalhada e feriados. A segunda faixa do excedente é acima de 120 minutos. `app/docs/LEIS.md:117-120`, `app/ponto/calculador/regras.py:888-931`.
- **0243**. A tolerância de 10 minutos é conhecida e reafirmada. Acima dela, indeniza-se integralmente o suprimido pela L-031, mediante cadastro e pausa reconhecida. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:934`, `app/ponto/motor_calculo_v2.py:69`, `app/ponto/turnos.py:485`.
- **8069**. A pontualidade utiliza os marcos externos e está limitada pelo tempo efetivamente faltante. Os 57 dias da parte 1 de x5 possuem causa conhecida registrada no BACKLOG. `app/docs/LEIS.md:113,118`, `app/ponto/calculador/regras.py:177`, `app/docs/BACKLOG.md:1774`.
- **8792**. Falta decidida e furo representam estados distintos. A lavratura das horas de falta não constitui a contagem de dias do TXT. `app/docs/LEIS.md:89,122-123`, `app/ponto/models.py:361-375`.
- **Período divergente**. Uma soma mensal coincidente em janela alternativa é indício. A janela efetivamente utilizada pelo DP permanece [nao verificado].

As assinaturas e critérios de uso das funções puras foram encaminhados ao agente principal. Nenhum arquivo foi alterado.

## 21/12 23:58 · sessao 0eb7459d2451 · - · - · origem=Ronald (tmux)

- **8792 efetivamente sai no TXT** por `montar_linhas_export`, mediante `datas_falta` e `montar_bloco_falta`. O registro 10 conta dias, seguido de um registro 11 por data de falta aprovada. `app/folha/export.py:845-857`, `app/folha/export.py:169-185`, `app/folha/export.py:215-222`.
- **Unidades.** 150, 200, 243 e 8069 são horas centesimais. A 25 também usa horas centesimais, mas representa horas noturnas legais, cujo fator depende da régua CCT. A 8792 usa dias inteiros. A unidade efetiva das referências do holerite está [nao verificado]. `app/folha/export.py:34-44`, `app/folha/pdf_export.py:34-40`, `app/ponto/motor_calculo_v2.py:1090-1113`, `app/core/regua_cct.py:428-474`.
- **Carga em lote das faltas.** Usar `ausencias_vigentes(ini,fim).filter(colaborador_id__in=ids,status='aprovada',tipo__in=descontam_vigentes())`, expandindo cada ausência com `datas_no_periodo(a,ini,fim)` e preservando dias repetidos. `app/ponto/turnos.py:3474-3495`, `app/folha/export.py:63-93`, `app/folha/export.py:146-162`, `app/ponto/catalogo/ausencias.py:336-338`.
- **Memória diária.** `eventos_do_fechamento(diapago)` aceita os campos do DiaPago. Na competência 11, o ramo de feriado classificado permite a chamada pura. Somar os dias sem arredondá-los individualmente e conferir contra a emissão mensal arredondada por evento. `app/ponto/models.py:321-344`, `app/folha/export.py:388-397`, `app/folha/export.py:419-475`, `app/ponto/services/fechamento.py:39-54`.
- **Universo.** A x_1 inclui todos os fechamentos mensais encontrados. O export usa adicionalmente `STATUS_NO_TXT=('aberto','aprovado')` e `entra_set`. Os 292 pares DIV do agregado fornecido precisam permanecer contabilizados, identificando sua participação no TXT. A x_1 também informa 15 linhas sem correspondência de cadastro, sem IDs para a memória individual. `app/folha/export.py:799`, `app/folha/export.py:824-857`, anexos x_1 e x_2.
- **G03/G04.** A decisão posterior à medição x_7 confirma a tolerância de 10 minutos e os retira da conta de defeitos. `app/docs/CORTES.md:934`, `app/docs/RELATO.md:949`.

## 21/12 23:58 · sessao b8fa4f8054cf · O121 · leitura · origem=Code

RESUMO: verde | proximo: preservar os dois selos O44 e limitar a abertura da O121 à recusa por entrega | onde: app/docs/BACKLOG.md:1413

## 1. Lei viva, em ordem cronológica

| Data | Corte e texto literal |
|---|---|
| 25/09/2026, 10:0x | **O44 (a)** — “arquivado = unico silencio”; **(b)** — “toque do admin num (colab, dia) desarquiva so os itens daquele (colab, dia)”; **(c)** — “nada tranca”. `app/docs/BACKLOG.md:1510` |
| 25/09, 10:3x | **Grupo C** — “sem aviso = SEM FRONTEIRA”; “Dia exportado segue EDITAVEL, celula soberana, folha/TXT recalcula online.” `app/docs/CORTES.md:446` |
| 25/09, 10:3x | **Passivo** — permanece “INTOCADO como historia”; nenhuma pergunta nova nasce com a via `competencia_trancada`. `app/docs/CORTES.md:447` |
| 30/09, ~19:2x e ~19:3x | **O100** — “correcao provada em QUALQUER competencia, a qualquer momento”, sem trava e sem aviso de tela. Gerar novamente substitui o TXT vigente, preservando os anteriores. `app/docs/BACKLOG.md:1436` |
| 05/10, 12:2x | **Ratificação da O44**, incluindo expressamente o caso de cobrar dia em competência **TRANCADA**, validar e recalcular. `app/docs/BACKLOG.md:1510` |
| 07/10, 19:xx | **L-113** — “O sistema calcula o que tem”; “Se o export ficou diferente, refaz.” Revoga a recusa de recálculo em exportada e a guarda de regeneração como trava. `app/docs/LEIS.md:160` |
| 25/11, 13:4x | **L-113 x DINHEIRO 2** — “A L-113 VENCE FORA DA GUARDA”. Preserva o gravado das competências protegidas pela `GUARDA_COMPETENCIA`. `app/docs/LEIS.md:161` |
| 21/12, 11:40 | **O121** — “! so do gravado da pessoa tocada pelo ato do admin em mes com TXT gerado e nao trancado”. `app/docs/BACKLOG.md:1413` |

O censo original da O44 distingue ainda nove recusas que morrem, quatro consumidores que viram arquivo, três leitores da fronteira do exportado e seis de exibição. A baixa registra nove sítios do grupo A retirados e dois mantidos. `app/docs/BACKLOG.md:1510`

**Relação entre os cortes:** a O121 convive com a O44 nas portas legadas e delimita a autorização nova de escrita do gravado. O aval de 21/12 restringe essa autorização aos meses não trancados. A revogação das permissões anteriores da O44 nessas duas portas careceria de corte específico. `app/docs/BACKLOG.md:1413`, `app/docs/BACKLOG.md:1510`

## 2. A O121 manda endurecer?

**A abertura autorizada é a da recusa causada pelo TXT.** O aval restringe o novo efeito financeiro e o D2 do brief dirige a composição dos três fechos ao *leitor migrado*. `app/docs/BACKLOG.md:1413`, dado fornecido `x_2_brief_t1.md`, D2.

Existe uma distinção decisiva entre as entradas das duas ações:

| Entrada | Contrato vigente |
|---|---|
| Aprovação pela tela legada | Passa com `PeriodoFechado`, conforme selo O44. `app/ponto/views.py:1918`, `app/ponto/tests/test_justificativa_caracterizacao.py:90` |
| Materialização pela tela legada | Passa com `PeriodoFechado`, conforme selo O44. `app/ponto/views.py:3367`, `app/ponto/tests/test_materializar_saida_caracterizacao.py:120` |
| As mesmas ações pelo Resolver dia | Recusam dia trancado por corte próprio de **03/12/2026, 13:25**. `app/docs/CORTES.md:738`, `app/ponto/services/veredito_celula.py:269`, `app/ponto/tests/test_resolver_f1a.py:709` |

Há, porém, uma recusa indireta relevante nas portas legadas. Gerar TXT pode carimbar o fechamento como aprovado, e `registrar_batida` recusa fechamento aprovado ou exportado pelo F6. `app/folha/views.py:241`, `app/ponto/registro_batida.py:208`, `app/ponto/janelas.py:87`

Portanto, cabe abrir essa recusa quando decorrer da geração do TXT e completar célula e mensal pelo caminho autorizado, respeitando os três fechos na autorização nova. Os dois selos de passagem pela tranca continuam cobrando o contrato legado. `app/docs/BACKLOG.md:1413`, `app/docs/BACKLOG.md:1510`

## 3. Endurecimentos encontrados na cópia t1–t6

`motivo_que_barra_ato_humano` consulta diretamente a tranca viva, o holerite da pessoa e a guarda. Seu predicado de tranca é `PeriodoFechado` com `reaberto_em` nulo. `app/ponto/services/fechamento.py:2007`, `app/ponto/services/fechamento.py:1832`

| Porta | Antes → comportamento da cópia | Selo |
|---|---|---|
| Validar pergunta e materializar resposta | O44 permitia o toque trancado. Com `ato_humano=True`, a composição recusa antes da validação ou materialização. `app/chamados/services/validacao.py:817`, `app/chamados/services/materializacao.py:888` | O44 `app/chamados/tests/test_validacao_respeita_tranca.py:57`, `:68`; O121 `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:453` |
| Declarar folga | A recusa por entrega ganhou consulta incondicional aos três fechos, inclusive com `ato_humano=False`. `app/ponto/services/declarar_dia.py:109` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:325` |
| Vincular calendário de folga | A oferta e a confirmação passam a vetar competências atingidas pela tranca. `app/escala/folgas.py:133`, `app/colaboradores/services/vinculo.py:510` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:169` |
| Feriado vira trabalho | Guarda anterior de lavra K9, composta por TXT e holerite, passa aos três fechos na edição humana. `app/folha/export.py:709`, `app/ponto/portas/celula.py:767`, `app/colaboradores/services/calendario.py:845` | `app/ponto/tests/test_kaua_feriado_pela_tela.py:322` |
| Cartório e regeneração da célula | A relavra explicitamente humana passa a recusar pela tranca. `app/ponto/services/cartorio.py:1108`, `app/ponto/portas/celula.py:283` | O44 `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:331`; O121 `app/ponto/tests/test_contract_competencia_lavrada.py:123` |
| Recálculo por evento | Quando declarado humano e em competência entregue, passa a consultar os três fechos. `app/ponto/services/fechamento.py:2245` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:453` |

A recusa no Resolver já tinha autorização própria anterior à O121. A expansão para os demais caminhos merece confronto com seus contratos anteriores, especialmente a declaração de folga que consulta a composição mesmo com `ato_humano=False`. `app/docs/CORTES.md:738`, `app/ponto/services/declarar_dia.py:109`

A atribuição de cada mudança especificamente a t1, t2, ... t6 e a execução dos respectivos selos estão [nao verificado].

## 4. Decisão para D15

**Preservar as duas caracterizações O44 e concluir a migração da recusa por TXT com a relavra da célula e do mensal da pessoa.** A autorização nova deve respeitar tranca, holerite próprio publicado e guarda. `app/docs/BACKLOG.md:1413`, `app/docs/BACKLOG.md:1510`

O próprio código já distingue os chamadores legados dos chamadores do Resolver nas duas ações. `app/ponto/services/justificativa.py:378`, `:708`

**Perguntas de lei necessárias para D15: zero.** A lei escrita responde pelo alcance do corte. Inverter indiscriminadamente os dois selos exigiria uma nova decisão de Ronald ampliando esse alcance. `app/docs/BACKLOG.md:1413`, `app/docs/LEIS.md:140`

## 21/12 23:51 · sessao 91dc8d2b0dab · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: registrar a ressalva de cobertura do DIFF e seguir ao opus final | onde: app/ponto/management/commands/diff_calculador.py:273

**1. Núcleo e catracas — aprovado.**

O ramo dos pares exige o terceiro elemento preenchido e usa exclusivamente `str(_dia_do_par)` para agrupar a jornada. A data civil permanece no contador `brutas` e no ramo por sequência. (`app/ponto/calculador/nucleo.py:112-120`, `:220`)

A baixa das catracas é honesta. Sai uma ocorrência J e uma ocorrência B1, permanecendo a função no B1. Os mecanismos de comparação exata continuam intactos. (`app/ponto/tests/test_contract_no_batida_date.py:254`, `:430`; `app/core/tests/test_medida_turno_do_par.py:273`, `:547-553`)

**2. Chamadores e destino da recusa — aprovado, com ressalva.**

| Chamador | Comportamento |
|---|---|
| `fechamento.py:1500-1546` | Recusa registrada com colaborador, competência e motivo. Incrementa contador próprio. O savepoint preserva o mensal e a lavratura motor. |
| `diff_calculador.py:448-460` | A exceção, quando levantada, escapa do comando. A chamada está fora do `try` encerrado na linha 348. |
| `alimentacao.py:524,528` | Soma os pares integrais e a base da HE após a guarda de cobertura. |
| `e6_oraculo.py:163` | Usa o ramo por sequência. |
| `periodo.py:350` | Usa segmentos com dia explícito, no caminho de ensaio documentado em `periodo.py:537-542`. |

**Fila 1 — alcance da guarda no DIFF.** Existe um caminho anterior à guarda que exclui períodos normais sem dia recuperável e constrói `_resultado_medida` com os períodos restantes. Assim, a guarda pode receber cobertura aparentemente completa enquanto a comparação é parcial. A perda é declarada pelos contadores `periodos_motor_sem_dia` e `minutos_trabalhados_motor_sem_dia`, impressos no resumo. Trata-se de comportamento preexistente, inclusive coberto por teste. (`app/ponto/management/commands/diff_calculador.py:267-299`, `:586`; `app/ponto/tests/test_instrumentos_dia_do_turno.py:150-167`)

**3. Restaurações e dívida — aprovado.**

Os três arquivos estão ausentes do diff ORIGEM..entrega fornecido em x_1. A identidade byte a byte foi declarada em x_2. A comparação independente dos blobs está [nao verificado], pois a cópia disponível não contém o repositório Git.

A dívida nomeada corresponde aos sítios existentes:

- Lavratura com atribuição civil residual (`app/ponto/services/dia_pago.py:132`).
- Testemunhas de soma diária e teto de HE dependentes dessa atribuição (`app/folha/porta_export.py:108`, `:346`).
- Adesão pela primeira batida apurável em data civil (`app/ponto/services/cartorio.py:1435-1437`).
- Ramo por sequência e crédito parcial (`app/ponto/calculador/nucleo.py:220`; `app/ponto/services/credito_parcial.py:73`).

**4. Testes e mutantes — aprovado.** [nao verificado]

- `test_calculador_regras.py:171-190` — acrescenta o dia às fixtures, preservando as asserções.
- `test_feriado_um_juiz.py:917-938` — acrescenta o contador vazio à fixture, preservando as três combinações e respectivas asserções.
- `test_e6_oraculo_julga_impar.py:151-214` — substitui a antiga aceitação de entrada incompleta pela recusa exigida em D3. Preserva os controles de 667 minutos, 60 de pausa e jornada aberta.

O placar x_4 coincide com as falhas esperadas:

| Mutante | Falhas | Motivo |
|---|---:|---|
| Civil | 2 | Dia do plantão e dia ímpar incorretos (`test_e6_oraculo_julga_impar.py:151`, `:207`) |
| Sem dia | 2 | Ausência da recusa esperada (`:172`, `:182`) |
| Alimentação | 1 | Ausência de `RecusaDeProcedencia` (`:188`) |

Os nomes das falhas conferem. Tracebacks individuais [nao verificado]. Os anexos registram 1.026 testes verdes no recorte e 21.158 na volta inteira. [nao verificado]

**5. Dinheiro, exportada e silêncio — nenhum bloqueador demonstrado.**

O motor atribui o dia antes de inserir o período nas listas normal e FT. A composição das fatias preserva as identidades e mescla os mapas. Não localizei produtor real de período sem dia nesse caminho. (`app/ponto/motor_calculo_v2.py:2744-2778`, `:3011`; `app/ponto/services/fechamento.py:421-438`)

Um contraexemplo condicional adicional seria o DIFF receber dois períodos, perder o dia de um deles e comparar somente o outro. A limitação é contabilizada, conforme o achado da fila 1. Ocorrência real [nao verificado]. (`app/ponto/management/commands/diff_calculador.py:267-299`, `:586`)

A recusa do oráculo deixa de certificar a lavra completa e registra o motivo. Havendo lavra anterior do oráculo, ela pode permanecer desatualizada com a falha declarada. (`app/ponto/services/fechamento.py:1505-1555`; `app/ponto/services/dia_pago.py:394`)

Impacto efetivo em dinheiro, competência exportada ou dados de produção [nao verificado].

**Juízo final:** nenhum achado satisfaz o critério de bloqueio demonstrado pelo PRINCÍPIO. A ressalva fica na fila, conforme o tratamento do saldo previsto em `CLAUDE.md:163-171`.

## 21/12 23:51 · sessao c8d2a8c9dede · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code executar o recorte D14 e ampliar ARQUIVOS para D15 | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:252

## D14 — Nove vermelhos

| Teste | Correção | [nao verificado]
|---|---|
| `gera_valida_define_folga` | Furo de ponta e jornada efetivamente divergente. |
| `gera_valida_declara_folga` | Mesma fixture corrigida. |
| `gera_valida_vincula_calendario` | Mesma fixture, relógio congelado desde o setUp. |
| `tranca_recusa_validacao` | Pergunta respondida com outros marcos pendentes. |
| `holerite_proprio_recusa_validacao` | Mesma correção de oferta. |
| `guarda_recusa_validacao` | Mesma correção de oferta. |
| `calendario_recusa_os_tres_fechos` | Reutilização da linha `PeriodoFechado`. |
| `MORDE_a_assinatura` | Defaults fechados, condição disjuntiva, veto e trilha exigidos. |
| `gerar_foto_folgas_so_e_chamado` | Allowlist atualizada e escritor interno selado. |

Referências: `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:27`, `:45`, `:221`, `:252`, `:453`, `app/ponto/tests/test_contract_competencia_lavrada.py:123`, `app/escala/tests/test_foto_folga_continua.py:264`.

As asserções de retenção passaram a exigir também o motivo `furo_espelho`. Histórico do TXT, segundo TXT e controles negativos continuam cobrados. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:280`, `:299`, `:476`.

## Verificação

- 118 testes sem banco passaram. [nao verificado]
- Quatro verificações estruturais passaram em memória.
- Seis testes da grade encontraram ausência de `django.template`. `app/ponto/tests/test_resolver_f1a_grade.py:25`.
- Sete cenários integrados corrigidos, RED-CERTO e certificação pelo Code [nao verificado].

## D15 — Bloqueio de escopo

Nenhuma porta nova migrada. A primeira porta possui dois selos fora de ARQUIVOS que exigem aprovação e materialização de saída com período trancado. Precisam acompanhar a inversão da lei:

- `app/ponto/tests/test_justificativa_caracterizacao.py:90`
- `app/ponto/tests/test_materializar_saida_caracterizacao.py:120`

Pendentes também Central, vínculo, revisão de par relâmpago e cobrança humana. `app/chamados/services/acoes_disputa.py:19`, `app/colaboradores/services/vinculo.py:199`, `app/ponto/services/par_relampago_na_lista.py:323`, `app/chamados/services/cobrar_dia.py:16`.

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_contract_competencia_lavrada \
  escala.tests.test_foto_folga_continua \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_f1a_grade \
  ponto.tests.test_resolver_passa_na_frente \
  chamados.tests.test_e3_c8b_sem_banco \
  ponto.tests.test_cadastro_futuro_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  ponto.tests.test_saida_noturna_c48_sem_banco \
  chamados.tests.test_fio_k6_sem_banco
```

**Mutantes novos:** nenhum. Nenhuma porta de produção alterada nesta volta.

LEI-AKITA: origem=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:252, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:280, quem-mais-le=app/ponto/portas/celula.py:251, juizes novos=0, padrao=Single Writer Principle

## 21/12 23:35 · sessao 8255596a55ec · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 4 | proximo: executar sonda na comp 11/2026 | onde: app/ponto/motor_calculo_v2.py:2019-2055

A sonda compara a contribuição diária gravada ao TXT, confere sua soma contra o mensal e resolve os códigos das rubricas pelo cadastro de cada empresa. (`app/ponto/services/dia_pago.py:635-653`; `app/folha/export.py:437-462,1154-1161`)

A diferença é **lançado − devido**. Quantidades em produção [nao verificado].

```python
import logging
from collections import Counter, defaultdict
from datetime import date, timedelta
from unittest.mock import patch
from django.db import connection, transaction
from django.utils import timezone
from core.constants import isento_ponto
from core.feriados import feriados_do_colab
from escala.alimentacao import folgas_do_periodo
from escala.utils import minutos_previstos_do_dia, intervalo_declarado_do_dia
from folha.export import _rubricas_map
from ponto.janelas import janela_fechamento
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.calculador.periodo import Regua
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import (get_motor, MotorComercial, Motor12x36,
    Motor12x36ComEscala, TOLERANCIA_INTRA_MIN, TOLERANCIA_HE_MIN_DIA)
from ponto.turnos import CargaDaJanela, intervalos_do_turno, pausas_abaixo_do_piso, _pks_do_turno
PARTE, PARTES = 1, 1
DATA_LAVRA, EPS = date(2026, 12, 21), 0.000001
DEFEITOS = ("F06", "G03", "G04", "Q06")
EVENTOS = ("hora_extra_diurna", "hora_extra_100_diurna", "intrajornada_diurna")
CAMPOS = ("horas_extras_50", "horas_extras_100", "horas_intra_indenizada")
avaliados, candidatos, duvidas = Counter(), Counter(), Counter()
pessoas, dias, saldos = defaultdict(set), Counter(), Counter()
class Duvida(Exception): pass
def minentre(a, b): return (b - a).total_seconds() / 60
def minuto(t): return timezone.localtime(t).replace(second=0, microsecond=0)
def igual(a, b): return abs(a-b) < EPS
def carimbo(t): return t is not None and timezone.localdate(t) == DATA_LAVRA
def he(t, limite):
    h = max(0, t-limite)
    h = h if h > TOLERANCIA_HE_MIN_DIA else 0
    return min(h, 120), max(0, h-120)
def log_seguro(logger, registro):
    if registro.levelno >= logging.ERROR: raise RuntimeError("log_interno")
def avaliar(c, d, carga, cels, ecs, folgas, feriados, ts, pks, dp):
    if not ts and not pks: return []
    if not ts or any(t.entrada is None for t in ts): raise Duvida("sem_par")
    if any(t.aberto or t.saida is None for t in ts): raise Duvida("aberto")
    if len(ts) != 1: raise Duvida("partido")
    t = ts[0]
    # Autoridade das batidas: ponto/turnos.py:485-548,2160,3342-3390.
    its = intervalos_do_turno(t)
    if set(pks) != set(_pks_do_turno(t)) or len(pks) != 2+2*len(its):
        raise Duvida("sem_par")
    if pausas_abaixo_do_piso(t): raise Duvida("pausa_abaixo_piso")
    cel, ec = carga.celula(c.pk, d), carga.vinculo(c, d)
    if not cel or not ec or not (cel.dna or {}).get("marcos"): raise Duvida("cadastro")
    te = ec.tipo_escala
    # Ata e DNA: ponto/juiz_batida.py:225,344-442; escala/models.py:1245-1355.
    ata = periodos_do_dia(cel, te)
    e, s = t.entrada.timestamp, t.saida.timestamp
    if not ata["desalinhado"]:
        if ata["em_aberto"]: raise Duvida("aberto")
        if (minuto(e), minuto(s)) != (minuto(ata["entrada"]), minuto(ata["saida"])):
            raise Duvida("ata_divergente")
        if {(minuto(a), minuto(b)) for a,b in its} != set(ata["intervalo"]["pausas"]):
            raise Duvida("ata_divergente")
    fixas = ec.pausas_do_dia(d, celulas=cels)
    modo = cel.dna.get("intervalo_livre")
    if not fixas and modo is None: raise Duvida("modo_indeterminado")
    duracao = modo is True and not fixas
    cad, _ = intervalo_cadastrado(te, d, cadastro=True, pausas=None if duracao else fixas)
    # Previsto e pausa devida: escala/utils.py:2395-2485;
    # ponto/calculador/periodo.py:185-208; juiz_batida.py:136-157.
    prev = minutos_previstos_do_dia(c, d, celulas=cels, folgas=folgas, escalas=ecs)
    if not prev: raise Duvida("folga_ou_sem_previsto")
    bruto = minentre(e, s)
    gozo = sum(minentre(a,b) for a,b in its)
    trab = bruto-gozo
    devido = Regua(previsto_min=prev, intra_cadastrada_min=cad).minimo_de_intervalo(bruto)
    supr = max(0, devido-gozo)
    marca = bool(te.intervalo_indenizavel)  # escala/models.py:107
    if marca and len(fixas) == 2 and not its and bruto > 360: defeito = "F06"
    elif its and 0 < supr <= TOLERANCIA_INTRA_MIN: defeito = "G04" if marca else "G03"
    elif marca and duracao and cad == 15 and not its and 240 < bruto <= 360 and 240 < prev <= 360:
        defeito = "Q06"
    else: return []
    motor = type(get_motor(te))  # motor_calculo_v2.py:4008-4088
    emp = c.empresa
    if (motor not in (Motor12x36, Motor12x36ComEscala, MotorComercial) or d in feriados
        or (emp.janela_he_ativa and emp.janela_he_desde and d >= emp.janela_he_desde)):
        raise Duvida("fora_matriz_ordinaria")
    if dp is None or not igual(dp.horas_trabalhadas*60, trab):
        raise Duvida("lavra_ou_geometria_divergente")
    lanc = [getattr(dp, campo)*60 for campo in CAMPOS]
    if dp.horas_extras_100_feriado: raise Duvida("feriado_gravado")
    fixo = cad if fixas else 0
    primeira = intervalo_declarado_do_dia(c, d, celulas=cels, folgas=folgas, escalas=ecs)
    # Matriz F06: devolver TODAS as pausas retiradas do previsto.
    # G03/G04/Q06: indenizar devido-gozo, sem tolerancia (LEIS.md:79-82).
    corretas = he(trab, prev + min(supr, fixo))
    if defeito == "F06":
        if not igual(lanc[2], supr): raise Duvida("intra_divergente")
        hi, hf, _, _ = ec.marcos_do_dia(d, celulas=cels)
        if minuto(e).date() != d or (motor is MotorComercial and hf <= hi):
            raise Duvida("limite_fora_matriz")
        base = prev + fixo-primeira if motor is MotorComercial else prev
        antigas = he(trab, base + min(supr, primeira))
        if not any(all(igual(a,b) for a,b in zip(lanc[:2], v)) for v in (antigas, corretas)):
            raise Duvida("he_sem_assinatura")
        valores = list(zip(EVENTOS[:2], lanc[:2], corretas))
    else:
        if defeito != "Q06" and (bruto <= 360 or motor is MotorComercial and trab <= 360):
            raise Duvida("outra_porta_intra")
        if not (igual(lanc[2], 0) or igual(lanc[2], supr)):
            raise Duvida("intra_sem_assinatura")
        valores = [(EVENTOS[2], lanc[2], supr)]
    candidatos[defeito] += 1
    return [(defeito, ev, a, b) for ev,a,b in valores if not igual(a,b)]

with patch.object(logging.Logger, "callHandlers", log_seguro), transaction.atomic(durable=True):
    with connection.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    frota = [(f, *janela_fechamento(11, 2026, f.colaborador.empresa))
             for f in FechamentoMensal.objects.filter(ano=2026, mes=11)
             .select_related("colaborador__empresa").order_by("colaborador_id")]
    parte = frota[PARTE-1::PARTES]
    print("UNIVERSO", len(frota), sum((z-a).days+1 for _,a,z in frota),
          "PARTE", PARTE, PARTES, len(parte), sum((z-a).days+1 for _,a,z in parte))
    for f, ini, fim in parte:
        c, feitos, erros = f.colaborador, 0, 0
        try:
            with transaction.atomic():
                rows = list(DiaPago.objects.filter(colaborador=c, ano=2026, mes=11, versao="motor"))
                if not rows or not carimbo(f.derivado_em) or any(not carimbo(r.lavrado_em) or r.evento_origem!="recalcular_fechamento_mes" for r in rows):
                    raise Duvida("lavra_21_12")
                if any(abs(sum(getattr(r,k) for r in rows)-float(getattr(f,k))) > .005000001 for k in CAMPOS):
                    raise Duvida("mensal_diverge")
                if isento_ponto(c): raise Duvida("isento")
                dp = {r.data:r for r in rows if r.tipo == DiaPago.TIPO_DIA}
                carga = CargaDaJanela([c], ini, fim)
                ecs, cels = carga.vinculos_de(c.pk), carga.celulas_de(c.pk, ini, fim)
                folgas = folgas_do_periodo([ec.pk for ec in ecs], ini, fim)
                feriados = feriados_do_colab(c, ini, fim, vinculos=ecs, celulas=cels)
                turnos, marcas = defaultdict(list), defaultdict(list)
                for t in carga.turnos(c): turnos[t.data_turno].append(t)
                for pk,d in carga.dia_das_batidas(c).items(): marcas[d].append(pk)
                rubricas = _rubricas_map(c.empresa)
                for i in range((fim-ini).days+1):
                    d = ini + timedelta(days=i)
                    try:
                        ach = avaliar(c,d,carga,cels,ecs,folgas,feriados,turnos[d],marcas[d],dp.get(d))
                        if any(ev not in rubricas or rubricas[ev].tipo!="horas" for _,ev,_,_ in ach): raise Duvida("rubrica")
                        avaliados.update(DEFEITOS)
                        for def_,ev,a,b in ach:
                            cod = rubricas[ev].codigo_fopag.zfill(4)
                            print(c.pk,d,def_,cod,round(a,4),round(b,4),f"{a-b:+.4f}")
                            pessoas[def_].add(c.pk)
                            saldos[def_,cod,"mais" if a>b else "menos"] += a-b
                        dias.update({x[0] for x in ach})
                    except Duvida as exc: duvidas[str(exc)] += 1
                    feitos += 1
        except Duvida as exc: duvidas[str(exc)] += (fim-ini).days+1-feitos
        except Exception:
            erros += 1
            duvidas["erro"] += (fim-ini).days+1-feitos
        print("ERROS", c.pk, erros)
for def_ in DEFEITOS:
    print("RESULTADO", def_, "avaliados", avaliados[def_], "candidatos", candidatos[def_],
          "pessoas", len(pessoas[def_]), "dias", dias[def_],
          "minutos", {f"{cod}/{s}":round(v,4) for (dd,cod,s),v in saldos.items() if dd==def_})
print("DUVIDAS", dict(duvidas))
print("RESULTADO UNIAO", len(set().union(*pessoas.values())))
```

**Alcance.** F06 mede HE50 e HE100. G03, G04 e Q06 medem a intrajornada indenizada. Eventuais repercussões adicionais de G03/G04 sobre HE, efeitos no banco de horas e a elegibilidade final ao TXT ficam [nao verificado].

Dias abertos, sem par, partidos, com geometria divergente ou fora das condições ordinárias da matriz entram em `DUVIDAS`. (`app/ponto/turnos.py:43,485-548`; `app/ponto/motor_calculo_v2.py:3122-3225,3581-3612`)

Execução, duração e disponibilidade histórica dos cadastros [nao verificado]. Se necessário, usar `PARTES=10`, variando `PARTE` de 1 a 10. As pessoas são distribuídas em partes disjuntas.

## 21/12 23:35 · sessao 806ccffb0429 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir o Resolver e ampliar ARQUIVOS para a Central | onde: app/chamados/services/fio.py:463

## D12 — Resolver

Migrados os cinco atos avulsos restantes.

- Corrigir horário — `app/chamados/services/acoes_disputa.py:464`.
- Devolver horário — `app/ponto/services/veredito_celula.py:323`.
- Encerrar silêncio — `app/ponto/services/veredito_celula.py:315`.
- Aprovar justificativa — `app/ponto/services/justificativa.py:377`.
- Materializar saída retroativa — `app/ponto/services/justificativa.py:714`.

Os atos consultam a composição dos três fechos e utilizam a relavra existente da célula e do mensal. A saída overnight também consulta a competência do instante físico. `app/ponto/services/veredito_celula.py:269`, `:275`, `app/ponto/services/justificativa.py:379`, `:716`.

## RED e contraexemplos

Cinco testes novos executados em memória contra a base. Todos falharam por asserção, inclusive pela recusa indevida **Competência do dia do turno entregue**. `app/ponto/tests/test_resolver_f1a.py:420`, `:423`, `:426`, `:455`, `:475`.

- Recorte final sem banco: 134 testes passaram. [nao verificado]
- Doze mutantes novos executados em memória, todos com falhas de asserção.
- Certificação RED-CERTO pelo Code, suíte integrada, gravado real e sombra dos 959 dias permanecem [nao verificado]. [nao verificado]

O selo de origem permanece em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:134`.

## Portas pendentes

Parei na fronteira da Central. A oferta do fio consulta a testemunha sem declarar o contexto humano, em arquivo fora de ARQUIVOS. `app/chamados/services/fio.py:463`.

- Central, inclusive aceite avulso de folga. `app/chamados/services/acoes_disputa.py:19`.
- Vínculo. `app/colaboradores/services/vinculo.py:199`.
- Revisão de par relâmpago. `app/ponto/services/par_relampago_na_lista.py:323`.
- Cobrança humana. `app/chamados/services/cobrar_dia.py:16`.

A oferta existente do Resolver continua sendo a validação de horário. As outras cinco ações possuem entrada POST no despachante. `app/templates/ponto/partials/_veredito_dia.html:14`, `app/ponto/views.py:3596`.

As entradas próprias de aprovação de justificativa e saída retroativa ainda precisam de migração integral, incluindo sua oferta. `app/ponto/views.py:1918`, `:3367`, `app/templates/ponto/partials/painel_justificativa.html:51`.

D9 e D10 conservados. `app/ponto/portas/celula.py:862`, `:1157`, `app/escala/folgas.py:473`.

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_f1a_grade \
  ponto.tests.test_resolver_passa_na_frente \
  ponto.tests.test_justificativa_caracterizacao \
  ponto.tests.test_justificativa_encerra_origem \
  ponto.tests.test_materializar_saida_caracterizacao \
  ponto.tests.test_site_saida_retroativa_chokepoint \
  ponto.tests.test_f9a2_erro_pos_escrita \
  ponto.tests.test_declarar_dia \
  core.tests.test_ia_declarar_dia \
  ponto.tests.test_o198_falta_em_dia_sem_jornada \
  chamados.tests.test_o199_aceite_de_folga_decide_o_dia \
  ponto.tests.test_kaua_feriado_pela_tela \
  ponto.tests.test_contract_no_batida_date \
  core.tests.test_medida_turno_do_par \
  chamados.tests.test_e3_c8b_sem_banco \
  ponto.tests.test_cadastro_futuro_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  ponto.tests.test_saida_noturna_c48_sem_banco \
  chamados.tests.test_fio_k6_sem_banco
```

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:269, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_resolver_f1a.py:420, quem-mais-le=app/chamados/services/acoes_disputa.py:367 e app/ponto/views.py:1918 e :3367, juizes novos=0, padrao=Single Writer Principle

## Mutantes novos

### M34 — Restaurar a recusa por TXT nas cinco ações

Mordida em `app/ponto/tests/test_resolver_f1a.py:420`, `:423`, `:426`, `:455`, `:475`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -272,4 +272,7 @@
         if motivo:
             return False, motivo
+
+        if acao != 'validar_hora' and competencia_entregue(empresa_id, janela_atual(data, colaborador.empresa)[1].month, janela_atual(data, colaborador.empresa)[1].year):
+            return False, 'Competência do dia do turno entregue.'

         def concluir_ato(ok, msg, motivo):
```

### M35 — Perder a autorização na correção de horário

Mordida em `app/ponto/tests/test_resolver_f1a.py:426`.

```diff
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -462,5 +462,5 @@
         escopo = {'somente_pergunta': True} if pergunta_id is not None else {}
         if ato_humano:
-            escopo['ato_humano'] = True
+            escopo['ato_humano'] = False
         r = validar_pergunta(perg.pk, request.user, disputa=perg.disputa,
                              request=request, resposta_esperada=hora, cartao_esperado=cartao_esperado, **escopo)
```

### M36 — Devolver a resposta sem relavrar

Mordida em `app/ponto/tests/test_resolver_f1a.py:455`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -321,5 +321,5 @@
                     resultado = recusar_pergunta(p.pk, request.user, request.POST.get('recusa_motivo'),
                                                  disputa=p.disputa, request=request, cartao_esperado=cartao)
-                    return concluir_ato(resultado['ok'], resultado['msg'], 'resposta devolvida #%s' % p.pk)
+                    return resultado['ok'], resultado['msg']
                 from chamados.services.acoes_disputa import acao_corrigir_resposta

```

### M37 — Encerrar silêncio sem relavrar

Mordida em `app/ponto/tests/test_resolver_f1a.py:475`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -313,5 +313,5 @@
                 if chamado_id:
                     nota.anexar_ocorrencia(chamado_id, trilha, tipo='dia_decidido_pelo_admin', autor_user=request.user)
-                return concluir_ato(True, 'Pergunta encerrada pelo supervisor.', 'silêncio encerrado #%s' % p.pk)
+                return True, 'Pergunta encerrada pelo supervisor.'
             if acao in ('corrigir_hora', 'devolver_hora'):
                 cartao = chamado_que_lista(p)
```

### M38 — Retirar a autorização da aprovação

Mordida em `app/ponto/tests/test_resolver_f1a.py:420`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -354,5 +354,5 @@
             if j.saida_informada is None:
                 return False, 'A justificativa não contém saída informada.'
-            ok, _, msg = aprovar_justificativa_dp(request, j.pk, ato_humano=True)
+            ok, _, msg = aprovar_justificativa_dp(request, j.pk, ato_humano=False)
             if not ok:
                 transaction.set_rollback(True)
```

### M39 — Retirar a autorização da saída retroativa

Mordida em `app/ponto/tests/test_resolver_f1a.py:423`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -368,5 +368,5 @@
         instante = timezone.make_aware(datetime.datetime.combine(data, datetime.time.fromisoformat(hora)))
         instante = _ajustar_saida_overnight(colaborador, data, instante, 'S')
-        ok, _, msg, _ = materializar_saida_dp(request, j.pk, instante, motivo, ato_humano=True)
+        ok, _, msg, _ = materializar_saida_dp(request, j.pk, instante, motivo, ato_humano=False)
         if not ok:
             transaction.set_rollback(True)
```

### M40 — Aprovar saída sem consultar a competência civil

Mordida em `app/ponto/tests/test_resolver_f1a.py:420`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -378,6 +378,5 @@
                 if ato_humano:
                     from ponto.services.fechamento import motivo_que_barra_ato_humano
-                    veto = (motivo_que_barra_ato_humano(j.colaborador, j.data_turno)
-                            or motivo_que_barra_ato_humano(j.colaborador, ts_saida))
+                    veto = motivo_que_barra_ato_humano(j.colaborador, j.data_turno)
                     if veto:
                         return (False, None, veto)
```

### M41 — Materializar saída sem consultar a competência civil

Mordida em `app/ponto/tests/test_resolver_f1a.py:423`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -715,6 +715,5 @@
         if ato_humano:
             from ponto.services.fechamento import motivo_que_barra_ato_humano
-            veto = (motivo_que_barra_ato_humano(j.colaborador, j.data_turno)
-                    or motivo_que_barra_ato_humano(j.colaborador, ts_saida))
+            veto = motivo_que_barra_ato_humano(j.colaborador, j.data_turno)
             if veto:
                 return (False, None, veto, 'form')
```

### M42 — Autorizar aprovação por default

Mordida em `app/ponto/tests/test_resolver_f1a.py:420`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -321,5 +321,5 @@


-def aprovar_justificativa_dp(request, jid, *, ato_humano=False):
+def aprovar_justificativa_dp(request, jid, *, ato_humano=True):
     """DP aprova justificativa e cria batida de saida (chokepoint S148)."""
     from django.utils import timezone as tz
```

### M43 — Autorizar saída retroativa por default

Mordida em `app/ponto/tests/test_resolver_f1a.py:423`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -686,5 +686,5 @@


-def materializar_saida_dp(request, jid, ts_saida, motivo, *, ato_humano=False):
+def materializar_saida_dp(request, jid, ts_saida, motivo, *, ato_humano=True):
     """F8-3B: juiz+executor de materializar_saida_retroativa (move literal).
     Contrato selado: test_materializar_saida_caracterizacao (9) +
```

### M44 — Conservar a célula anterior ao ato

Mordida nos cinco testes novos. `app/ponto/tests/test_resolver_f1a.py:335`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -279,5 +279,5 @@
             _, fim = janela_atual(data, colaborador.empresa)
             entregue = competencia_entregue(colaborador.empresa_id, fim.month, fim.year)
-            if entregue or acao == 'validar_hora':
+            if acao == 'validar_hora':
                 from ponto.services.cartorio import julgar_celula
                 julgar_celula(colaborador, data, apply_=True, forcar=True, ato_humano=True)
```

### M45 — Conservar o mensal anterior ao ato

Mordida nos cinco testes novos. `app/ponto/tests/test_resolver_f1a.py:338`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -282,5 +282,5 @@
                 from ponto.services.cartorio import julgar_celula
                 julgar_celula(colaborador, data, apply_=True, forcar=True, ato_humano=True)
-            if entregue:
+            if entregue and acao == 'validar_hora':
                 from ponto.services.fechamento import recalcular_por_evento
                 recalcular_por_evento(colaborador, data, motivo=motivo, ato_humano=True)
```

Certificação dos mutantes pelo Code e aprovação do opus [nao verificado].

_6338 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
