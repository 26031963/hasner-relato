# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 14:10** · publicado em **31/12/2026 14:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 14:10 · sessao 842ed4738469 · SDF-CADASTRO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/escala/tests/test_sdf_cadastro.py:48

Diff entregue na cópia, sem commit. `git diff --check` limpo. Execução dos testes e certificação dos mutantes [nao verificado]. [nao verificado]

### Decisões

- **T-1.** `db_default=False` no modelo e na migration 0046. `app/escala/models.py:166`, `app/escala/migrations/0046_tipoescala_sdf.py:10`
- **T-2.** Campo ausente conserva a marca. Campo escondido precede a caixa e permite desmarcar explicitamente. `app/escala/views_wizard.py:67`, `app/templates/escala/wizard_tipo_escala.html:117`
- **T-3.** Ajuda corrigida com a frase integral aprovada. `app/templates/escala/wizard_tipo_escala.html:120`
- **T-4.** Provas de INSERT legado, conservação em formulário completo, desmarcação explícita e ajuda da tela. `app/escala/tests/test_sdf_cadastro.py:48,77,79,86,92`

### Teto contra `HEAD~1`

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/escala/migrations/0046_tipoescala_sdf.py:10` | 12 | |
| `app/escala/models.py:166` | 17 | |
| `app/escala/services/cadastro_tipo.py:256` | 5 | |
| `app/escala/views_wizard.py:42` | 1 | |
| `app/ponto/calculador/cadastro.py:15` | 3 | |
| `app/ponto/calculador/intrajornada.py:72` | 1 | |
| `app/ponto/management/commands/gerar_celulas.py:132` | 2 | |
| `app/templates/escala/_wizard_preview.html:12` | 1 | |
| `app/templates/escala/wizard_tipo_escala.html:117` | 7 | |
| `app/escala/tests/test_sdf_cadastro.py:48` | | 120 |
| `app/ponto/tests/test_v3_cadastro_por_dia.py:21` | | 20 |
| `app/ponto/tests/test_v3_intrajornada_julgada.py:51` | | 30 |
| **Total** | **49/90** | **170/170** |

### Quatro mutantes para plantar

| Defeito | Troca literal | RED esperado |
|---|---|---|
| 1. Perder padrão persistente | Trocar `default=False, db_default=False,` por `default=False,` no modelo e migration. | INSERT legado falha no banco e a asserção do modelo falha. `test_sdf_cadastro.py:48,117` |
| 2. Apagar marca pelo formulário antigo | Trocar `elif campo in ('noturno', 'permite_hora_extra'):` por `elif campo in ('noturno', 'permite_hora_extra', 'intervalo_pago_na_parcela_sdf'):` | Cadastro legado fica desmarcado. `test_sdf_cadastro.py:89` |
| 3. Perder envio explícito do desmarcado | Apagar `<input type="hidden" name="intervalo_pago_na_parcela_sdf" value="">`. | Subteste `envio do desmarcado pela tela`. `test_sdf_cadastro.py:77` |
| 4. Prometer efeito na folha atual | Trocar `A folha de hoje ainda não lê esta marca. O cálculo novo, quando entrar, deixa de indenizar de novo a pausa não dada.` por `Com a marca, a pausa não dada não é indenizada de novo.` | Subteste `ajuda sobre a folha atual`. `test_sdf_cadastro.py:79` |

Execução dos quatro mutantes [nao verificado].

**Teste antigo afetado.** `test_assistente_grava_conserva_desmarca_copia_e_recusa_tela_velha` usava `del dados[CAMPO]` na base (`app/escala/tests/test_sdf_cadastro.py:80`, HEAD). Agora envia `dados[CAMPO] = ''` e conserva a prova de desmarcação (`app/escala/tests/test_sdf_cadastro.py:92`).

LEI-AKITA: origem=app/escala/views_wizard.py:67, testemunha=TipoEscala, RED=app/escala/tests/test_sdf_cadastro.py:48, quem-mais-le=célula do dia, prévia e motor novo, juizes novos=0, padrao=Single Source of Truth.

## 31/12 14:09 · sessao 8a6ef6a219b4 · O280 · leitura · origem=Code

RESUMO: achado | proximo: aprovar teto maior, responder as perguntas de lei e autorizar a fatia 8 | onde: app/docs/BACKLOG.md:1056,1785; app/ponto/calculador/noturno.py:56-108

**O280 — Estudo da fatia 8**

O teto de 180 linhas de produto e 130 de teste é insuficiente. Estimo **278 linhas de produto e 218 de teste**, incluindo o cadastro do degrau, a atribuição das cotas e os selos. A contagem é estimada [nao verificado]. [nao verificado]

A declaração de HE na escala já tem resposta escrita. O bloqueio remanescente da fatia 7 pode ser resolvido pela lei existente. `app/docs/DOSSIES.md:180-189`, `app/docs/PROMPTS.md:1103`.

A medida fornecida no anexo x_5 encontrou zero dias com extra declarada, autorizada e trabalho julgado, nos seguintes universos.

| Competência | Pessoas | Dias | Ocorrências |
|---|---:|---:|---:|
| 10/2026 | 520 | 8.064 | 0 |
| 11/2026 | 527 | 8.362 | 0 |
| 12/2026 | 536 | 8.135 | 0 |

Fonte: anexo x_5 fornecido no pedido. Reexecução da sonda e impacto das demais regras [nao verificado].

Os anexos x_1, x_2 e x_4 foram lidos do próprio pedido. Eles não existem com esses nomes na raiz da cópia. A identificação independente do hash também fica [nao verificado]. Nenhum arquivo foi alterado.

Para as referências abaixo, `C/` significa `app/ponto/calculador/`, `T/` significa `app/ponto/tests/`, `M` significa `app/ponto/motor_calculo_v2.py` e `BL` significa `app/docs/BACKLOG.md`.

# A. Regras que a fatia fecha

| Nº do mapa | Lei e fonte | Motor novo hoje | Entrega da fatia 8 |
|---:|---|---|---|
| 13 | O limite da HE recebe somente a pausa indenizada que já saiu do previsto. L-031 e L-032, `app/docs/LEIS.md:79-82`. | Subtrai `intra.devolucao` do excesso. `C/noturno.py:66-74` [confere na 7]. | Conserva a devolução julgada, inclusive por jornada e no dia misto. |
| 14 | Art. 58, §1º, Súmula 366 e corte TOLERANCIA-PELO-CADASTRO-0712-1445. A tolerância é por marcação e por dia. `app/docs/PROMPTS.md:3636`. | Recebe `p.tolerada`; aplica guarda parcial. `C/noturno.py:65-81` [confere na 7]. | Uma decisão de tolerância para pontualidade e HE, com totalidade dos minutos quando ultrapassada. |
| 15 | L-006 e HE100-POR-REGIME. CLT paga o excedente a 50%; CCT usa o degrau da convenção. `app/docs/LEIS.md:64,84`, `app/docs/PROMPTS.md:1360`, `BL:1785`. | Reserva a classe acima de 120 min. `C/noturno.py:82-83` [confere na 7]. | Classifica todo excedente devido pela régua vigente, inclusive acima de 120. |
| 16 | A régua de minutos legais ou de relógio é própria do turno partido. `app/core/regua_cct.py:100-113,443-445`. | Reserva a HE legal do partido. `C/noturno.py:153-154` [confere na 7]. | Calcula o excedente diário na unidade escolhida, preservando a correspondência com os minutos físicos. |
| 18 | O previsto vem da grade. L-024, `app/docs/LEIS.md:75`. | Recebe `c.regua.previsto_min`. `C/cadastro.py:74-81`. | Usa esse previsto, mantendo separados o trabalho ordinário e a extra declarada. |
| 24 | A HE noturna pertence à jornada e ao período que a originaram, conforme Súmula 264 e corte de 02/10. `app/docs/PROMPTS.md:344`. | Distribui cotas de relógio, inclusive com recuo entre períodos. `C/noturno.py:88-108` [confere na 7]. | Entrega as cotas definitivas de HE50 e HE100, com origem, unidade e desempate definido. |
| 43 | Folga trabalhada com escala certa recebe 100%; a hora crua tem destino próprio quando a escala é incerta. `app/ponto/services/dia_pago.py:200-269`, `app/docs/PROMPTS.md:299`. | Reserva toda cota da folga. `C/noturno.py:58-60` [confere na 7]. | Classifica a hora na rubrica de folga, feriado ou trabalho cru conforme os juízos recebidos. |
| 44 | Feriado elegível paga diretamente pelo ciclo; recusa vigente prevalece. L-097 e emendas. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:3251`. | A janela já trata parte dessa liberação; o noturno reserva a HE. `C/pausa_janela.py:71-74`, `C/noturno.py:58-60` [confere na 7]. | Completa o valor diário com a decisão, o ciclo e a natureza da folga. |
| 45 | A dobra do feriado perde o suprimido indenizado, retirando primeiro o diurno. O trabalho permanece inteiro. `app/docs/PROMPTS.md:2956`, `M:788-828`. | Reserva a cota do feriado. `C/noturno.py:58-60` [confere na 7]. | Produz HE100 total, HE100 de feriado e sua parcela noturna, sem duplicar a indenização. |
| 49 | O intermitente apura trabalho conforme seu regime, excluindo o calendário de feriados dessa conta. `C/cadastro.py:82`, `C/regras.py:386-396`. | Recebe o calendário vazio e a classificação do dia. | Conserva essa exclusão ao completar a partição das rubricas. |

As regras 4, 5 e 6 do mapa também condicionam a entrega. A fatia 3 fornece as janelas e os recortes julgados; a 8 transforma o trabalho autorizado em HE devida. `app/docs/LEIS.md:117`, `C/pausa_janela.py:71-126`.

## O bloqueio da fatia 7

A extra declarada tem autorização própria. O previsto continua sendo o da jornada ordinária. O trabalho efetivamente realizado dentro da declaração gera HE. `app/docs/DOSSIES.md:180-189`, `app/docs/PROMPTS.md:1103`.

Hoje `_cotas` calcula `trabalho_base − previsto − devolucao`. Se uma hora ordinária faltar e uma hora declarada for trabalhada, o excedente líquido é zero. A extra declarada desaparece. `C/noturno.py:61-86` [confere na 7].

A cura precisa separar a cota declarada da apuração do excedente restante. A pontualidade conserva os seus próprios marcos, o atraso bruto e o teto da L-093. `app/docs/PROMPTS.md:1103`, `app/docs/LEIS.md:113,117`.

## Linhas do BACKLOG

| Linha na cópia | Destino |
|---|---|
| `BL:1056` DEGRAU-HE-100-CADASTRO | Encerra quando existir cadastro, nome, leitor e prova pela convenção aplicável. |
| `BL:1785` O280 | Fecha o complemento de HE diária da obra. A obra inteira fecha na troca. |
| `BL:1146` V3-RETOMA-FILA | Fecha as parcelas relativas à HE, folga e feriado; as demais seguem seus destinos no mapa. |
| `BL:1136` V3-HE-NOTURNA-POR-PECA | Consolida a HE definitiva sobre a janela noturna da fatia 7 [confere na 7]. |
| `BL:1787` saldo da bateria | Recebe os casos e propriedades desta fatia; encerramento integral na 13. |
| `BL:3468` AVISO-12X36-CLAUSULA-LIGADA | Contém uma pergunta ainda sem resposta para folga-feriado no 12x36 com cláusula de dobra. |

O mapa de 29/12 tem números de linha anteriores aos da cópia. As referências acima usam as linhas localizadas nesta leitura.

# B. Casos pela regra

Todos os casos abaixo são sintéticos. São **20 famílias de casos**, com variantes de fronteira na mesma família.

Convenções comuns do cadastro de teste: [nao verificado]

- Vínculo vigente de 01/12/2026 a 31/01/2027, escala certa, empresa com janela de HE ativa, piso zero, salvo indicação própria.
- Empresa CLT, sindicato sem regra mais benéfica, tolerância 5 por marcação e 10 no dia, hora noturna reduzida, prorrogação permitida nas jornadas comuns.
- Os casos são independentes. `D` é a data explicitada, e `D+1` é o dia seguinte.
- `T` = trabalho em minutos de relógio; `N` = noturno de relógio; `NL` = noturno legal; `I` = intra indenizada; `FT` = folga trabalhada remunerada a 100%; `H50/H100` = classes de HE; `F100` = subconjunto de HE100 de feriado. As parcelas noturnas são indicadas por `H50N/H100N`.

Essas unidades decorrem do contrato atual e das leis. `C/noturno.py:11-12,110-111`, `app/docs/LEIS.md:79-86,117`. Os cadastros e números específicos de B são propostas de teste, com execução [nao verificado].

### B01 — A HE declarada sobrevive ao atraso

Cadastro: D = 12/12/2026, escala comum 22h–06h, pausa 02h–03h, previsto 420, extra declarada de 60 depois, decisão autorizada.

Batidas: D 23:00, D+1 02:00, 03:00, 07:00.

```text
Trabalho ordinário = 180 + 180 = 360
Extra declarada trabalhada = 60
T = 360 + 60 = 420
H50 = 60
H100 = 0
N = 420
NL = 420 × 8/7 = 480
H50N = 60
Atraso bruto = 60
Teto L-093 = max(420 − 420, 0) = 0
Atraso líquido = 0
```

A HE devida é 60. A pontualidade é julgada separadamente. Seu teto escrito usa o trabalho real do dia. `app/docs/DOSSIES.md:180-189`, `app/docs/PROMPTS.md:14,1103`, `app/docs/LEIS.md:113,117`.

O zero de HE hoje é incorreto. `C/noturno.py:74-86` [confere na 7].

### B02 — Extra antes do marco, parcial e com ponta negada

Cadastro: D = 13/12/2026, ordinário 22h–06h, pausa 02h–03h, previsto 420, declaração de 60 antes.

Batidas:

- Consulta feita, sem decisão. D 21:30, D+1 02:00, 03:00, 06:00.
- Recusa da ponta adicional. D 20:50, D+1 02:00, 03:00, 06:00.

```text
Primeira variante:
T = 450
Declaração realizada = 30
H50 = 30

Segunda variante:
T = 490
Declaração realizada = 60
Ponta exterior recusada = 10
H50 = 60

Nas duas:
N = 420
NL = 480
H50N = 0
```

A hora entre 21h e 22h pertence à declaração. A antecipação exterior em turno que cruza a meia-noite permanece no fato trabalhado. `app/docs/DOSSIES.md:180-187`, `app/docs/LEIS.md:117`.

### B03 — Extra depois do marco, parcial, integral e sem execução

Cadastro: D = 14/12/2026, escala 22h–06h, pausa 02h–03h, previsto 420, declaração de 60 depois.

Batidas comuns: D 22:00, D+1 02:00, 03:00. Última batida em D+1:

| Saída | Decisão | T | H50 | H50N |
|---|---|---:|---:|---:|
| 06:00 | Ausente | 420 | 0 | 0 |
| 06:30 | Ausente | 450 | 30 | 30 |
| 07:00 | Autorizada | 480 | 60 | 60 |
| 07:07 | Ponta recusada | 487 | 60 | 60 |
| 07:30 | Autorizada | 510 | 90 | 90 |

`H100=0` e `I=0` em todas as variantes.

A última variante morde duas curas ingênuas. Somar a declaração ao excesso daria 150; limitar a HE à declaração daria 60. O devido é 90. `app/docs/DOSSIES.md:183-189`, `app/docs/LEIS.md:117`.

### B04 — Consulta de decisão falhou

Cadastro: D = 15/12/2026, mesmos marcos e pausa de B03, previsto 420, extra declarada de 60 depois, consulta indisponível.

Batidas: D 22:00, D+1 02:00, 03:00, 07:20.

```text
T = 500
N = 500
NL = 571,428571
Declaração efetivamente cumprida = 60
Ponta exterior = 20
Se autorizada, H50 total = 80
Se recusada, H50 total = 60
```

Os 60 declarados são conhecidos. A HE total fica indeterminada até conhecer a decisão dos 20. Se a saída fosse 07:00, a HE seria decidível em 60. `app/docs/DOSSIES.md:180-189`, `app/docs/LEIS.md:117`.

Consulta vazia e consulta falha são situações distintas. `C/dia_e_pares.py:87-94`.

### B05 — Fronteiras de 5, 6, 10 e 11 minutos

Cadastro: D = 16/12/2026, comercial 08h–17h, pausa 12h–13h, previsto 480, extra declarada zero, decisão autorizada.

Batidas intermediárias em D 12:00 e 13:00.

| Extremidades em D | T | Variações | HE50 |
|---|---:|---|---:|
| 08:00–17:05 | 485 | 0 + 5 | 0 |
| 08:00–17:06 | 486 | 0 + 6 | 6 |
| 07:55–17:05 | 490 | 5 + 5 | 0 |
| 07:55–17:06 | 491 | 5 + 6 | 11 |

Se o sindicato aplicável declarar 8/12, a última variante fica tolerada, com HE50 zero.

O limite por marca é exercido juntamente com o limite diário. Passando a tolerância, paga-se a totalidade. `app/docs/PROMPTS.md:3636`, `C/pontualidade.py:132-136` [confere na 5].

### B06 — Entrada antecipada exterior, sem declaração nem decisão

Cadastro: D = 17/12/2026, escala comum 22h–06h, pausa 02h–03h, previsto 420, declaração zero.

Batidas: D 21:30, D+1 02:00, 03:00, 06:00.

```text
T = 450
Base ordinária = 420
Ponta = 30
N = 420
NL = 480
Consulta vazia: HE exterior pendente, 30
Recusa: HE = 0
Autorização: H50 = 30, H50N = 0
```

Controle diurno: escala 08h–17h, pausa 12h–13h, batidas 07h30, 12h, 13h, 17h; sem autorização, a entrada exterior segue o marco, com T computável de 480 e ponta de 30. `app/docs/LEIS.md:117`.

### B07 — CLT, acima do limite de duas horas

Cadastro: D = 18/12/2026, comercial 08h–17h, pausa 12h–13h, previsto 480, autorização integral.

Batidas: D 08:00, 12:00, 13:00 e saída:

| Saída | T | HE devida | H50 | H100 |
|---|---:|---:|---:|---:|
| 18:59 | 599 | 119 | 119 | 0 |
| 19:00 | 600 | 120 | 120 | 0 |
| 19:01 | 601 | 121 | 121 | 0 |
| 21:52 | 772 | 292 | 292 | 0 |

A última variante exige a jornada julgada como fechada. O excesso do teto temporal recebe seu sinal próprio. A hora já trabalhada e autorizada continua devida, conforme o corte do teto que virou aviso. `app/docs/CORTES.md:1010`, `app/docs/PROMPTS.md:1360`, `T/test_o280_bateria_da_lei.py:4011-4036`.

### B08 — CCT com degrau cadastral

Cadastro: D = 19/12/2026, escala e pausa de B07, sindicato sintético com cláusula vigente de 50% até 120 e 100% depois, decisão autorizada.

Batidas: D 08:00, 12:00, 13:00 e saída:

| Saída | T | Excesso | H50 | H100 total |
|---|---:|---:|---:|---:|
| 19:00 | 600 | 120 | 120 | 0 |
| 19:01 | 601 | 121 | 120 | 1 |
| 20:00 | 660 | 180 | 120 | 60 |
| 21:52 | 772 | 292 | 120 | 172 |

`F100=0` em todos os dias comuns.

Controle de cadastro: com degrau sintético de 90, o excedente de 180 resulta em 90/90, desde que essa cláusula esteja comprovada no cadastro. Com CCT vigente cujo degrau ainda não foi conferido, aplica-se a pergunta I.1. `BL:1056,1785`, `app/core/regua_cct.py:45-60`.

### B09 — Turno partido em minutos legais

Cadastro: D = 20/12/2026, empresa CCT, régua legal, marcos 22h–10h, vão declarado 02h–05h, previsto 540, prorrogação ativa, hora reduzida, degrau 120. Consulta de decisão feita e vazia.

Batidas: D 22:00, D+1 02:00, 05:00, 10:00. Uma jornada julgada com dois blocos.

```text
T = 240 + 300 = 540
N = 540
NL = 540 × 8/7 = 617,142857
Ganho da hora reduzida = 77,142857
Limite legal diário = min(540, 480) = 480
HE legal = 617,142857 − 480 = 137,142857
H50 legal = 120
H100 legal = 17,142857
Extensão física da HE noturna = 120 min
H50N físico = 105
H100N físico = 15
```

Todo trabalho está dentro dos marcos. O excedente nasce da régua legal da convenção. No controle pela régua de relógio, o excedente é zero.

A autoridade do partido é o vão declarado. A hora simples da cláusula específica do 12x36 não vale neste caso. `app/escala/servico_jornada.py:130-157`, `app/core/regua_cct.py:443-445,501-503`, `M:3588-3607`.

### B10 — 05h exatas e virada de competência

Cadastro: D = 31/12/2026, comum 22h–06h, pausa 05h30–06h30, previsto 420, autorização integral.

Batidas: D 22:00, 01/01/2027 05:30, 06:30, 07:00.

```text
T = 450 + 30 = 480
N = 480
NL = 548,571429
H50 = 480 − 420 = 60
H50N = 60
```

A jornada pertence a 31/12. A competência que contém esse dia é a da janela cadastrada da empresa.

Controle às 05h exatas: escala 22h–05h, pausa 02h–03h, previsto 360, batidas 31/12 22:00, 01/01 02:00, 03:00, 05:00.

```text
T = N = 360
NL = 411,428571
HE = 0
```

L-035, L-085 e Súmula 60-II. `app/docs/LEIS.md:85,119`, `BL:1136`.

### B11 — Dia sem pausa, com intervalo indenizável

Cadastro: D = 21/12/2026, comercial 08h–17h, pausa cadastrada 12h–13h, previsto 480, `intervalo_indenizavel=True`, autorização integral.

Batidas: D 08:00 e 18:00.

```text
T = 600
Pausa gozada = 0
Suprimido = 60
I = 60
Devolução = min(60, 60) = 60
Limite HE = 480 + 60 = 540
H50 = 600 − 540 = 60
```

Com a pausa batida das 12h às 12h50, a supressão de 10 é tolerada. Se a volta for às 12h49, indenizam-se os 11 minutos inteiros. `app/docs/LEIS.md:79-82`.

### B12 — Pausa confirmada, por duração, residual e cobrindo 00–05

Cadastro principal: D = 22/12/2026, comum CCT, 21h45–05h15, sem prorrogação, pausa confirmada por duração de 60, previsto líquido 390.

Batidas: D 21:45, D+1 05:15.

```text
Envelope = 450
Diurno = 15 + 15 = 30
Noturno bruto = 420
Desconto primeiro na base e no diurno = 30
Desconto residual noturno = 30
T = 390
N = 390
NL = 445,714286
HE = 0
```

Se houver marca de indenizável em pausa por duração sem batida, observar o corte específico de desconto, pergunta e ausência de indenização. `app/docs/CORTES.md:1069`, `app/docs/PROMPTS.md:4044`.

Controle de pausa confirmada abrangendo toda a madrugada: escala 22h–07h, pausa julgada 00h–05h, previsto 240, CLT com prorrogação. Batidas D 22:00, D+1 00:00, 05:00, 07:00.

```text
T = 120 + 120 = 240
N = 240
NL = 274,285714
HE = 0
```

A pausa comprovada preserva a identidade e a prorrogação da jornada. Se a própria pausa estiver indeterminada, os campos dependentes permanecem indeterminados. `app/docs/LEIS.md:82,85`, `C/noturno.py:126-140` [confere na 7].

### B13 — Folga trabalhada e negativa

Cadastro: D = 23/12/2026, escala comum, célula de folga, previsto zero, fora de feriado, escala certa, pausa não exigida.

Batidas: D 21:00, D+1 01:00.

```text
Trabalho de fato = 240
N = 180
NL = 205,714286

Autorizada: FT = 240; H50 = H100 = 0
Recusada: FT = 0
Sem decisão: FT pendente de 240
```

O adicional noturno de 180 minutos de relógio permanece devido nas três situações. A folga não tem atraso nem antecipada.

Controle de escala incerta, com trabalho liberado: 240 minutos crus, preservando a parcela noturna. Controle de intermitente: a mesma duração entra no trabalho comum, pelo próprio regime. `app/docs/CORTES.md:1004`, `app/docs/PROMPTS.md:299`, `app/ponto/services/dia_pago.py:200-269`, `C/regras.py:390-396`.

### B14 — Dia misto

Cadastro: D = 24/12/2026, CLT 12x36, marcos normais 07h–19h, pausa 12h–13h, previsto 660. Por hipótese de teste, o juiz fornece uma jornada normal e outra de folga, esta autorizada. [nao verificado]

Batidas:

- D 07:30, 12:00, 13:00, 19:00.
- D 20:00, D+1 03:00, sem pausa, com intervalo indenizável.

```text
Normal = 270 + 360 = 630
Folga = 420
Trabalho total = 1.050
I da normal = 0
I da folga = 60
FT = 420
HE ordinária = 0
N da folga = 300
Atraso bruto da normal = 30
```

A pontualidade final depende da pergunta I.2. A atribuição normal/folga depende da autoridade pedida em I.3. Os casos anteriores comprovam a conta quando essa partição está entregue. `BL:2976`, `T/test_v3_intra_dia_misto.py:47-90`, `C/pontualidade.py:123-126` [confere na 5].

### B15 — Feriado em dobra e intervalo suprimido

Cadastro: D = 25/12/2026, feriado carregado para o posto, jornada comum que dobra, marcos 18h–02h, pausa prevista de 60, indenizável, previsto 420.

Batidas: D 18:00, D+1 02:00.

```text
T = 480
N = 240
NL = 274,285714
I = 60
Diurno disponível = 240
HE100 de feriado = 480 − 60 = 420
H100N = 240
H50 = 0
```

Variante toda noturna, 22h–06h, com o mesmo previsto e sem pausa:

```text
T = N = 480
I = 60
HE100 de feriado = 420
H100N = 420
```

Variante de folga pelo feriado, com escala certa e ciclo elegível: consulta vazia permite a dobra. Recusa vigente bloqueia a rubrica remunerada de HE/folga; o noturno do trabalho julgado continua devido. `app/docs/PROMPTS.md:2956,3143,3251`, `app/docs/CORTES.md:1004`, `app/docs/LEIS.md:117,120`.

### B16 — Feriado já compensado no 12x36

Cadastro: D = 25/12/2026, 12x36, plantão previsto 19h–07h, pausa 23h–00h, previsto 660, empresa CLT.

Batidas: D 19:00, 23:00, D+1 00:00, 07:00.

```text
T = 660
N = 420 − 60 = 360
NL = 411,428571
HE50 = HE100 = F100 = 0
```

Controle CCT sintético com dobra expressamente cadastrada, hora simples e sem prorrogação:

```text
T = 660
N = NL = 360
HE100 = F100 = 660
H100N = 360
```

A folga verdadeira no feriado do 12x36 com essa cláusula ligada continua sendo pergunta I.4. `app/docs/LEIS.md:85-86,120`, `app/core/models.py:52-61`, `BL:3468`.

### B17 — Créditos integral, parcial e do dia vizinho

Cadastro: D = 26/12/2026, comercial 08h–17h, pausa 12h–13h, previsto 480, declaração autorizada de 20 depois.

Batidas: D 08:40, 12:00, 13:00, 17:20.

```text
Ordinário = 440
Extra declarada = 20
T = 460
H50 = 20
Atraso bruto = 40
Teto L-093 = 20

Crédito solto de 15 no próprio dia:
Atraso líquido = 20 − 15 = 5

O mesmo crédito solto no dia anterior:
Atraso líquido = 20

Abono integral aprovado:
Previsto descoberto = 480 − 460 = 20
H50 permanece 20
```

Controle de madrugada: jornada de 31/12 iniciada às 22h. Uma parcial de 01/01 às 15h–16h fica exterior à jornada encerrada pela manhã; uma parcial de 01/01 às 02h–04h pode cobrir a ponta efetivamente descoberta dessa jornada.

O crédito deve atingir a sua interseção própria. `app/ponto/services/dia_pago.py:280-285,386-421`, `app/ponto/services/credito_parcial.py:86-97`, `C/pontualidade.py:82-89,138-151` [confere na 5].

### B18 — Compensação

Cadastro: D = 27/12/2026, comercial CCT, 08h–17h, pausa 12h–13h, previsto 480, decisão autorizada; convenção admite compensação.

Batidas: D 08:00, 12:00, 1

[truncado em 20000 de 46222 caracteres]

## 31/12 14:09 · sessao 0605f12eaaf4 · O280 · leitura · origem=Code

RESUMO: achado | proximo: responder 15 perguntas, confirmar a fatia 8 e autorizar novo teto de 295 linhas de produto e 210 de teste | onde: app/docs/CORTES.md:2434,2438

O estudo encontrou três mudanças importantes em relação ao mapa de 29/12. A carga semanal passou a ter cadastro por vigência, o dono resolveu a exclusão da dobra de feriado do reflexo do DSR e o saldo de banco de horas continua tendo leitores. `app/ponto/calculador/cadastro.py:53–54`, `app/docs/CORTES.md:3851`, `app/relatorios/pdf_espelho.py:518–521`.

Os dois anexos foram lidos pelo texto fornecido. Os respectivos arquivos não estavam disponíveis na cópia. A confirmação independente do hash pelo Git também ficou [nao verificado].

Só houve leitura. Nenhum arquivo foi criado, editado ou apagado. Testes, impacto em produção e aprovação final das fatias 5, 6 e 7 [nao verificado]. [nao verificado]

# A. REGRAS QUE A FATIA FECHA

## Regra 17 — Excedente semanal

**Lei.** CLT, art. 59, convenção aplicável e EC141. A carga geral é de 2.640 minutos até 15/12/2026, 2.520 até 15/12/2027 e 2.400 daí em diante. Posto de contrato público pode ter carga própria cadastrada. A semana mista de 14 a 20/12/2026 tem referência escrita de 42h34. `app/docs/CORTES.md:1178,2434`.

O excedente semanal desconta os minutos já pagos em HE, folga trabalhada e feriado. `app/docs/PROMPTS.md:3341`, `app/docs/CORTES.md:2438`.

**Hoje.** O novo recebe a carga por dia, mas ainda não fecha a semana. A régua antiga `semanal_44` existe e o caminho cadastral de produção não a seleciona. `app/ponto/calculador/cadastro.py:53–54`, `app/core/regua_cct.py:46,113,445`, `app/docs/CORTES.md:1178`.

**Passa a fazer.** Apurar a semana completa das escalas semanais, com carga vigente e dedução das parcelas já pagas. Os ciclos que a EC141 manda medir pelo mês ficam fora dessa conta semanal. `app/docs/CORTES.md:1180,2434–2438`.

## Regra 50 — Descanso semanal perdido

**Lei.** Lei 605/49, art. 6, L-039 e L-088. Falta injustificada em dia obrigatório pode retirar o descanso. A falta precisa estar decidida. O furo sozinho permanece uma questão em aberto. `app/docs/LEIS.md:89,122`, `app/docs/CORTES.md:654`.

A suspensão desconta a jornada prevista e perde o DSR da semana. `app/docs/CORTES.md:684`.

**Hoje.** O calculador utiliza a falta e os ajustes provenientes do fechamento antigo. `app/ponto/calculador/regras.py:554–564`, `app/ponto/services/fechamento.py:1539–1544`.

**Passa a fazer.** Julgar a consequência semanal das faltas, coberturas e dias obrigatórios já decididos, preservando a dúvida quando faltar informação. `app/docs/LEIS.md:124`.

## Regra 51 — Reflexo das extras no descanso

**Lei.** Súmula 172, Lei 605/49 e REGRA-51-A-2912-2104. A dobra do feriado fica fora da base do reflexo. `app/docs/LEIS.md:869`, `app/docs/CORTES.md:3851`.

A bateria já contém a conta de 150 minutos de HE comum, cinco dias trabalhados e dois repousos, resultando em 60 minutos de reflexo. `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.

**Hoje.** O reflexo mensal continua sendo recebido pronto. `app/ponto/calculador/regras.py:561–562`.

**Passa a fazer.** Calcular o reflexo depois da HE diária e semanal definitivas, usando os dias trabalhados e os repousos reconhecidos. `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.

## Regra 52 — Banco de horas

**Lei.** CLT, art. 59, §2, e convenções aplicáveis. Compensação exige as condições do acordo. As convenções registradas incluem prazo, limites e fatores diferentes de crédito. `app/docs/LEIS.md:963,1004–1005,1066–1067`.

**Hoje.** O novo recebe o saldo mensal calculado pelo v2. `app/ponto/calculador/regras.py:563–564`, `app/ponto/services/fechamento.py:1544`.

**Passa a fazer.** Se autorizado, calcular o saldo pela base contratual e pelas condições de compensação comprovadas, retirando minutos já remunerados. A definição do saldo informativo atualmente exibido permanece uma pergunta de lei, seção I. `app/ponto/motor_calculo_v2.py:3910–3942`, `app/docs/LEIS.md:1004,1066`.

### BACKLOG

| Linha | Entrega da fatia 9 |
|---|---|
| `app/docs/BACKLOG.md:2049` | A parte do cálculo semanal da EC141 destinada à bateria do motor novo. O cadastro e as medidas próprias da EC141 têm vida separada. |
| `app/docs/BACKLOG.md:2452` | CMP-14, repouso indevidamente apurado após desligamento. |
| `app/docs/BACKLOG.md:2585` | Parcela referente ao banco e DSR comerciais por data civil. |
| `app/docs/BACKLOG.md:1787` | Casos semanais e mensais remanescentes da bateria, conforme a cobertura comprovada. |
| `app/docs/BACKLOG.md:1785,1796,1305,1133` | O280, O287, O-DIA-PAGO S5 e V3-RETOMA recebem avanço parcial. Seus encerramentos dependem das fatias posteriores. |

São quatro regras do mapa. A conclusão das quatro depende das respostas de lei, especialmente da regra 52. A aprovação de qualquer uma nesta cópia [nao verificado].

# B. OS CASOS PELA REGRA

Todos os exemplos abaixo são sintéticos, propostos para teste. Sua execução está [nao verificado]. [nao verificado]

## Cadastro comum dos exemplos

Salvo indicação diferente, empresa CLT, sindicato sem tolerância cadastrada, portanto 5 minutos por marcação e 10 no dia, corte da competência no dia 21, vínculo empregado vigente desde 01/11/2026, sem banco de horas pactuado. HE fora dos marcos expressamente autorizada quando indicada. `app/docs/PROMPTS.md:3636`, `app/docs/LEIS.md:77,84,117`.

Para evitar repetir quatro horários em cada linha, os seguintes são padrões completos de batida:

| Padrão | Marcos e batidas normais | Pausa | Previsto |
|---|---|---|---:|
| P1 | 08:00 E, 12:00 S, 13:00 E, 17:00 S | 12:00–13:00 | 480 |
| P2 | 08:00 E, 12:00 S, 13:00 E, 17:24 S | 12:00–13:00 | 504 |
| P3 | 08:00 E, 12:00 S, 13:00 E, 17:48 S | 12:00–13:00 | 528 |
| P4 | 08:00 E, 12:00 S, 13:00 E, 18:00 S | 12:00–13:00 | 540 |

Nos exemplos com jornadas distribuídas acima de oito horas, pressupõe-se o cadastro da escala e a classificação diária correspondente pela fatia 8. A jornada semanal acima da carga vigente não fica dispensada pelo fato de estar cadastrada. `app/docs/CORTES.md:2432–2438` [confere na 8].

## B01. Semana exata de 44 horas

Escala 6x1, semana 07–13/12/2026. Batidas P1 de 07 a 11/12. Em 12/12, 08:00 E e 12:00 S, sem intervalo cadastrado. Domingo repouso.

- Trabalho = 5 × 480 + 240 = **2.640**.
- Limite = 2.640.
- HE diária = 0.
- HE semanal = 0.
- Reflexo = 0.

`app/docs/CORTES.md:2434`, `app/escala/models.py:10`.

## B02. Cinco minutos em uma marcação

Cadastro e batidas de B01, exceto entrada de 07/12 às 07:55, autorizada.

- Variação = 5.
- Trabalho medido = 2.645.
- HE diária = 0.
- Excedente semanal bruto = 5.
- HE semanal = 0 ou 5, conforme a extensão da tolerância à semana.

A tolerância diária está decidida. A consequência semanal consta da pergunta I.5. `app/docs/PROMPTS.md:3636`, `app/ponto/tests/test_tolerancia_he.py:49–55`.

## B03. Seis minutos em uma marcação

B01, com entrada de 07/12 às 07:54, autorizada.

- Variação = 6, acima de 5.
- Trabalho = 2.646.
- HE diária integral = 6.
- Excedente bruto semanal = 6.
- HE adicional semanal = max(0, 6 − 6) = **0**.
- Reflexo da HE, com seis dias trabalhados e um repouso = 6 ÷ 6 = **1**.

`app/docs/PROMPTS.md:3636`, `app/docs/CORTES.md:2438,3851` [confere na 5 e na 8].

## B04. Dez minutos no dia

B01, com entrada 07:55 e saída 17:05 em 07/12, ambas autorizadas.

- Cada ponta = 5.
- Soma = 10.
- Trabalho = 2.650.
- HE diária = 0.
- Excedente semanal bruto = 10.
- HE semanal = 0 ou 10, pela questão I.5.

`app/docs/PROMPTS.md:3636` [confere na 5].

## B05. Onze minutos no dia

B01, com entrada 07:54 e saída 17:05 em 07/12, autorizadas.

- Variações = 6 + 5 = 11.
- Trabalho = 2.651.
- HE diária integral = 11.
- HE semanal adicional = max(0, 2.651 − 2.640 − 11) = **0**.

`app/docs/PROMPTS.md:3636`, `app/docs/CORTES.md:2438` [confere na 5 e na 8].

## B06. HE diária e semanal na mesma semana

Escala 5x2, P3, semana 04–10/01/2027. Batidas P3 de 04 a 08/01, exceto saída de 04/01 às 18:48, autorizada. Dois repousos.

- Trabalho = 5 × 528 + 60 = 2.700.
- Carga semanal = 2.520.
- Excedente bruto = 180.
- HE diária paga = 60.
- HE semanal adicional = 180 − 60 = **120**.
- Total de HE = 60 + 120 = **180**.
- Reflexo = 180 ÷ 5 × 2 = **72**.

A conta ingênua que paga os 180 novamente entregaria 240 minutos de HE. `app/docs/CORTES.md:2434,2438,3851` [confere na 8].

## B07. A última jornada já está paga como folga trabalhada

Mesmo cadastro P3 de B06. Batidas normais de 04 a 08/01. Em 09/01, folga reconhecida com trabalho autorizado 08:00–10:00, escala certa. Dia 10 repouso.

- Trabalho = 5 × 528 + 120 = 2.760.
- Excedente bruto = 2.760 − 2.520 = 240.
- Folga trabalhada paga = 120.
- HE semanal adicional = 240 − 120 = **120**.

Os 120 minutos adicionais precisam ser atribuídos a trabalho elegível ainda sem HE. Atribuí-los à última jornada repetiria minutos já pagos.

O reflexo será 20 minutos com um repouso e exclusão da folga paga da base. A quantidade de repousos e o tratamento dessa folga no reflexo são I.9 e I.13. `app/docs/CORTES.md:2438`, `app/folha/export.py:519–523`.

## B08. Feriado remunerado em dobro

Escala 5x2, P1, semana 09–15/11/2026, com feriado municipal hipotético em 13/11 e dobra aplicável.

- 09/11: P1, saída 18:00.
- 10/11: P1, saída 18:30.
- 11 e 12/11: P1.
- 13/11: 08:00 E, 12:00 S, 13:00 E, 14:00 S.
- 14 e 15/11: repousos.

Conta:

- HE comum = 60 + 90 = 150.
- Dobra de feriado = 300.
- HE semanal adicional = 0.
- Reflexo = 150 ÷ 5 × 2 = **60**.
- Reflexo indevido incluindo feriado = 450 ÷ 5 × 2 = 180.

`app/docs/CORTES.md:3851`, `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.

## B09. Semana atravessa o dia 20/21

Escala 5x2, P4. Vínculo A até 20/01/2027, vínculo B desde 21/01, no mesmo empregador e sem interrupção contratual. Batidas P4 de 18 a 22/01. Repousos em 23 e 24/01.

- Trabalho até dia 20 = 3 × 540 = 1.620.
- Trabalho após dia 20 = 2 × 540 = 1.080.
- Trabalho da semana = 2.700.
- HE diária = 0.
- HE semanal adicional = 2.700 − 2.520 = **180**.
- Reflexo = 180 ÷ 5 × 2 = **72**.

Pelo precedente PA10, recomendo que os 180 e o reflexo semanal pertençam à competência 02/2027, uma vez, com origem na semana de 18/01. A generalização do corte está em I.1. `app/docs/PROMPTS.md:3751`, `app/docs/LEIS.md:77,119,155`.

## B10. Mudança da carga legal dentro da semana

Escala 5x2, P4, vínculo contínuo. Batidas de 14 a 18/12/2026, repousos em 19 e 20/12.

- Trabalho = 5 × 540 = 2.700.
- Carga mista escrita = 42h34 = 2.554.
- HE diária = 0.
- HE semanal adicional = 2.700 − 2.554 = **146**.

A diferença de fração na proporcionalização geral fica em I.4. `app/docs/CORTES.md:1178,2434`.

## B11. Mudança de escala e vínculo no meio da semana

Semana 04–10/01/2027. Mesmo empregador, sem desligamento.

- Vínculo A até 05/01, escala 5x2 P4. Batidas em 04 e 05/01.
- Vínculo B desde 06/01, escala 5x2, marcos 08:00–17:30, pausa 12:00–13:00. Batidas nesses marcos de 06 a 08/01.
- Repousos em 09 e 10/01.

Conta:

- A = 2 × 540 = 1.080.
- B = 3 × 510 = 1.530.
- Semana = 2.610.
- Limite geral = 2.520.
- Excedente semanal = **90**, se a apuração acompanha o contrato contínuo.
- Reiniciar um teto integral por vínculo produziria 0.

`app/docs/LEIS.md:72,119,155`, `app/docs/CORTES.md:2434`. Decisão I.2.

## B12. Admissão na quarta-feira

Admissão e vínculo em 06/01/2027, escala 5x2 P3, trabalho de 06 a 08/01 exatamente nos marcos. Repousos em 09 e 10/01.

- Trabalho = 3 × 528 = 1.584.
- Aplicando teto semanal integral = max(0, 1.584 − 2.520) = 0.
- Aplicando teto proporcional aos três dos cinco dias = 2.520 × 3 ÷ 5 = 1.512.
- Excedente pela segunda interpretação = 1.584 − 1.512 = **72**.

Para um horista, a base ilustrativa do primeiro repouso seria 528 minutos por dia efetivamente trabalhado, ou 316,8 por cinco dias da escala.

Se o contrato terminar em 08/01, o recorte posterior ao desligamento tem zero DSR preservado, perdido ou reflexo. `app/docs/FILA.md:21,34–36`, `app/docs/RELATO-ARQUIVO.md:45652`. Decisões I.3 e I.11.

## B13. Falta integral decidida

Escala 5x2 P2, semana 11–17/01/2027.

- 11/01: P2, saída 18:24, HE autorizada.
- 12, 14 e 15/01: P2.
- 13/01: nenhuma batida, falta integral aprovada, sem cobertura.
- 16 e 17/01: repousos.

Conta:

- Trabalho = 4 × 504 + 60 = 2.076.
- Falta = **504**.
- HE diária = 60.
- HE semanal adicional = 0.
- Semana atingida pela perda de DSR = 1.
- Reflexo do repouso perdido = 0.

A extensão da perda aos dois repousos e o valor devido pelo outro estão em I.8. A variante com suspensão tem a perda semanal expressamente decidida. `app/docs/CORTES.md:654,684`, `app/docs/LEIS.md:89`.

## B14. Mesmo dia integralmente abonado

B13, com ausência integral aprovada que abona em 13/01 e vence a falta.

- Trabalho físico = 2.076.
- Abono = 504.
- Falta = **0**.
- Semana perdida pela falta anterior = 0.
- HE semanal adicional = 0.
- Reflexo pelos quatro dias trabalhados = 60 ÷ 4 × 2 = **30**.
- Reflexo contando o dia abonado no divisor = 60 ÷ 5 × 2 = **24**.

O abono não cria um terceiro repouso. A escolha do divisor consta de I.10. `app/docs/LEIS.md:839`, `app/docs/CORTES.md:890`, `app/ponto/catalogo/ausencias.py:9–19`.

## B15. Dia com dúvida

B13, substituindo a falta de 13/01 por uma única entrada às 08:00, sem saída nem ausência decidida.

- Trabalho dos outros dias = 2.076.
- HE conhecida dos outros dias = 60.
- Trabalho do turno aberto = indeterminado.
- Falta descontável decidida = 0.
- HE semanal e DSR da semana = **indeterminados**, com causa.

Conservar os 60 conhecidos. Uma cura que transforma todo dia sem par em falta inventaria 504 minutos de desconto e uma perda de DSR. `app/docs/LEIS.md:89,122,124`, `app/ponto/calculador/dia_e_pares.py:62–70`.

## B16. Dia sem pausa

Escala 5x2 P2, intervalo cadastrado de 60 minutos, indenizável. Semana 11–17/01/2027.

- 11/01: 08:00 E e 17:24 S, sem gozo da pausa, fato confirmado.
- 12 a 15/01: P2.
- 16 e 17/01: repousos.

Conta:

- Trabalho em 11/01 = 564.
- Suprimido = 60 − 0 = 60.
- Indenização = **60**.
- Limite diário com devolução = 504 + 60 = 564.
- HE diária = 0.
- Trabalho semanal = 564 + 4 × 504 = 2.580.
- Excedente semanal bruto = **60**.

A indenização permanece em sua rubrica. A questão I.14 trata da inclusão dos 60 minutos efetivamente trabalhados no excedente semanal e no saldo de compensação. `app/docs/LEIS.md:79–82`, `app/ponto/calculador/intrajornada.py:77–89` [confere na 6].

## B17. Noturno e 05:00 exatas

Escala semanal com dois repousos, sindicato sem afastamento da hora reduzida, jornada comum CLT. Vínculo contínuo. Semana 04–10/01/2027.

- 04/01: 21:00 E, 05/01 00:00 S e 01:00 E, 05:00 S.
- 05/01: 21:00 E, 06/01 00:00 S e 01:00 E, 05:00 S.
- 07, 08 e 09/01: 08:00 E, 12:00 S, 13:00 E, 19:00 S.
- 06 e 10/01: repousos da escala, sendo a saída de 06/01 pertencente à jornada do dia 05.

Marcos correspondentes às batidas, pausa de 60 minutos em cada jornada. Para o teste semanal, as cotas diárias definitivas são zero pela distribuição cadastrada [confere na 8]. [nao verificado]

- Cada noite = 420 minutos de relógio, dos quais 360 noturnos.
- Total diurno das três jornadas = 3 × 600 = 1.800.
- Semana de relógio = 2 × 420 + 1.800 = 2.640.
- Noturno legal = 720 × 8 ÷ 7 = 822,857.
- Semana em minutos legais = 2.640 − 720 + 822,857 = 2.742,857.
- Excedente por relógio = **120**.
- Excedente por minutos legais = **222,857**.

A saída às 05:00 encerra a janela, sem criar minuto posterior ou novo dia trabalhado. `app/docs/LEIS.md:85,119`, `app/ponto/calculador/noturno.py:23–34,144–160` [confere na 7]. Decisões I.6 e I.7.

## B18. 12x36 com semana de quatro plantões

Escala 12x36 diurna, vínculo contínuo, marcos 07:00–19:00, pausa 12:00–13:00. Batidas nesses marcos em 04, 06, 08 e 10/01/2027.

- Trabalho diário = 660.
- Trabalho semanal = 4 × 660 = 2.640.
- HE semanal pelo simples excesso de 42 horas = **0**.
- A cura que aplica indistintamente o teto das escalas semanais geraria 120 indevidos.

O regime tem referência própria. `app/docs/CORTES.md:1180,2436`, `app/docs/LEIS.md:964,1026,1074`.

## B19. Banco e jornada contratual inferior ao máximo legal

Escala comercial 5x2 P1, semana 07–13/12/2026, jornada contratual de 40 horas. Batidas P1 de 07 a 11/12, exceto saída de 07/12 às 18:00, autorizada. Sem acordo de banco comprovado.

- Trabalho = 2.400 + 60 = 2.460.
- HE já paga = 60.
- Trabalho restante = 2.400.
- Saldo pela referência contratual = 2.400 − 2.400 = **0**.
- Saldo pela referência fixa de 44 horas = 2.400 − 2.640 = **−240**.

O cadastro e as condições do acordo determinam se algum saldo pode ser utilizado como banco. `app/docs/LEIS.md:963,1004,1066`, `app/ponto/motor_calculo_v2.py:3910–3942`. Decisão I.15.

## B20. Atraso parcial e DSR

Escala 5x2 P2, semana 11–17/01/2027. Batidas P2 de 11 a 15/01, exceto entrada de 13/01 às 08:06. Atraso injustificado decidido como atraso, sem compensação.

- Trabalho = 5 × 504 − 6 = 2.514.
- Pontualidade descontável = 6.
- Falta integral ou parcial na rubrica de falta = **0**.
- HE semanal = 0.
- Efeito sobre DSR = objeto da pergunta I.12.

`app/docs/LEIS.md:907`, `app/docs/CORTES.md:4183–4188` [confere na 5].

# C. ONDE SE MEXE E QUEM MAIS LÊ

## O que os corpos antigos fazem

O `grep` inicial por funções com nomes de semana, DSR e banco retornou vazio. Os três cálculos estão dentro dos métodos mensais, com estes corpos:

| Corpo | Comportamento observado |
|---|---|
| `app/ponto/motor_calculo_v2.py:3032–3120` | DSR, ausência de trabalho nos dias obrigatórios e reflexo. Tem ramo de compatibilidade sem dias previstos. |
| `app/ponto/motor_calculo_v2.py:3583–3653` | No ramo `semanal_44`, deixa de fazer HE diária, agrupa segunda a domingo, exclui feriado, aplica tolerância multiplicada pelos dias e lança a HE no último período. |
| `app/ponto/motor_calculo_v2.py:3910–3942` | Saldo comercial, carga proporcional de 44 horas, menos extras remuneradas. |
| `app/ponto/motor_calculo_v2.py:3944–3990` | Recalcula o DSR comercial após preencher a HE diária. |

São informações sobre o funcionamento existente. A referência para aprovação é a lei escrita. `app/docs/LEIS.md:138`.

## Censo da mudança proposta

Universo da busca estática da cópia, arquivos Python e shell, incluindo referências de testes. Chamadas dinâmicas externas e uso efetivo em produção [nao verificado]. [nao verificado]

| Função ou contrato | Escritor e leitores |
|---|---|
| Nova `ajustes_semanais` | Uma definição proposta em `app/ponto/calculador/ajustes_semanais.py` e uma chamada de produto proposta no ramo `_dia_e_pares_v3` do DIFF. Testes próprios e selo de exclusividade. [nao verificado] |
| Nova alimentação complementar semanal | Uma definição proposta no mesmo módulo ou na alimentação exclusiva da V3. Uma chamada pelo DIFF novo. [nao verificado] |
| `Command._dia_e_pares_v3` | Uma definição em `app/ponto/management/commands/diff_calculador.py:69`. Uma chamada em `:101`, pelo retorno antecipado de `handle`. Três referências estruturais em `app/ponto/tests/test_s5b_porta_unica.py:58,62,78`. |
| `carga_dia_e_pares` | Definição em `app/ponto/calculador/dia_e_pares.py:73`. Uma chamada de produto, `diff_calculador.py:86`. Três sítios de chamadas de teste em `test_o280_bateria_da_lei.py:6587,6621,6627`. Guardas de fonte em `test_s5b_porta_unica.py:58,80,86–87` e `test_o273_recusa_do_sistema_envelhece.py:522`. |
| `DiaEPares` | Definição e construção em `dia_e_pares.py:15,42`. Construções nos testes em `test_o280_bateria_da_lei.py:6757,6818`, `test_v3_intrajornada_julgada.py:37` e `test_v3_noturno_dos_julgados.py:46`. | [nao verificado]

A adaptação da carga de pares precisa entregar o julgamento de encerramento no mesmo horizonte temporal. A assinatura e os retornos usados pelos leitores existentes precisam continuar válidos. `app/ponto/turnos.py:2228–2277`, `app/ponto/calculador/dia_e_pares.py:73–107`.

### Leitores da fonte e selos

| Selo | O que precisa continuar provando |
|---|---|
| `app/ponto/tests/test_s5b_porta_unica.py:38–87` | Chamadas diretas, por atributo e a

[truncado em 20000 de 46826 caracteres]

## 31/12 14:08 · sessao df6fdfc5748e · O280 · leitura · origem=Code

RESUMO: achado | proximo: pedir aval para 174 linhas de produto e 165 de teste, acima do teto de 150/120 | onde: app/docs/BACKLOG.md:1044,2117

# O280 — Estudo da fatia 10

**Conclusão do estudo:** a fatia 5 já calcula a pontualidade líquida dos créditos nos dias com pares julgados. A fatia 10 precisa levar essa resposta à lavratura nova e admitir dias cujo fundamento financeiro seja uma ausência ou uma decisão administrativa. A ausência de pares, por si só, não informa quanto deve ser descontado. `app/ponto/calculador/pontualidade.py:86-151`; `app/docs/LEIS.md:89,122`.

Os anexos `x_1_aval.txt` e `x_2_mapa.md` foram consultados pelo conteúdo fornecido no pedido. Sua existência como arquivos locais e a confirmação independente do hash ficaram [nao verificado].

Convenções das referências:

- `C/` = `app/ponto/calculador/`
- `S/` = `app/ponto/services/`
- `T/` = `app/ponto/tests/`
- `D/` = `app/docs/`

## A. REGRAS QUE A FATIA FECHA

São sete regras diretamente abrangidas pela entrega da fatia 10, conforme o mapa fornecido, seção 6.1.

| Regra do mapa | Lei escrita | O motor novo faz hoje | Entrega da fatia 10 |
|---|---|---|---|
| **36 — Falta decidida** | L-039 e L-088. Falta decidida custa o previsto do dia. `D/LEIS.md:89,122` | Ainda recebe a falta do fechamento, em fonte externa às rubricas. `C/regras.py:554-555`; `S/fechamento.py:1539-1546` | Recebe a decisão vigente, consulta o rateio existente e publica a própria linha diária, inclusive sem pares. |
| **37 — Falta coberta por abono** | Desde a competência 12/2026, o abono integral vencedor retira a falta daquele dia. `D/CORTES.md:3347-3355` | A regra está na fonte compartilhada da falta. `app/folha/export.py:149-170` | Consome essa mesma autoridade na porta nova, respeitando competência, guarda e vigência. |
| **38 — Abono limitado ao descoberto** | L-024 e regra B21. O abono completa o previsto ainda descoberto pelo trabalho. `D/LEIS.md:75`; `S/dia_pago.py:386-421` | Recebe os minutos da grade comum. `S/fechamento.py:1545-1546` | Publica o abono integral limitado ao saldo, distinguindo ausência integral de parcial. |
| **39 — Justificativa aprovada** | Completa até o previsto, com todo o trabalho do dia considerado. `D/CORTES.md:890` | A grade marca a justificativa, mas o redutor diário não a transforma expressamente em abono. `app/escala/utils.py:1387-1392`; `S/dia_pago.py:412-415` | Publica o complemento decidido, mantendo a causa e o trabalho efetivamente julgado. |
| **40 — Justificativa pendente ou rejeitada** | Somente a aprovação produz efeito financeiro. `S/dia_decidido.py:464-479`; `D/CORTES.md:890` | Depende dos mapas externos de cobertura. `S/fechamento.py:913-919,1545-1546` | Publica zero de abono aprovado e conserva a pendência correspondente. |
| **41 — Crédito parcial no próprio dia** | Corte de 17/09 e L-093. O crédito abate a pontualidade do dia correspondente. `S/credito_parcial.py:1-10,34-50,86-96`; `D/LEIS.md:113` | A fatia 5 já devolve atraso e antecipada líquidos, com a cobertura identificada. `C/pontualidade.py:139-151` [confere na 5] | Consome o líquido uma única vez e estende a lavratura ao crédito existente sem par fechado. |
| **42 — Furo após encerramento** | L-085, L-088 e teto temporal. Furo significa pergunta em aberto. `D/LEIS.md:119,122`; `app/ponto/turnos.py:2135-2194` | As funções novas percorrem principalmente dias que têm pares ou pendências provenientes deles. `C/pontualidade.py:90-95`; `C/intrajornada.py:52`; `C/noturno.py:114` [confere na 5] [confere na 6] [confere na 7] | Todo dia previsto é visitado. A dúvida recebe causa, e o encerramento vem do juiz existente. |

### As duas linhas do BACKLOG

- **V3-ALIMENTACAO-VAZIA**, `D/BACKLOG.md:2117`. Pede que dias cobertos, inclusive de pessoas sem qualquer par fechado, recebam lavratura com procedência declarada. A alimentação lateral atual parte dos minutos dos pares e dos dias bloqueados publicados pelo motor. `C/alimentacao.py:553-579`.
- **V3-LAVRAR-ATRASO-CREDITO**, `D/BACKLOG.md:1044`. Pede que o atraso líquido sobreviva à lavratura. Hoje a porta comum abate o crédito e depois permite substituir a rubrica pelo valor recebido do calculador. `S/dia_pago.py:278-285,341-350`.

A fatia 5 resolveu a aritmética do segundo problema na sua porta exclusiva, incluindo período declarado, crédito solto, tolerância, teto e deduplicação. Ainda falta a composição diária que utilize essa resposta. `C/pontualidade.py:86-151`; `app/ponto/management/commands/diff_calculador.py:89-97` [confere na 5].

### Efeito de cada decisão

| Situação | Previsto exigível | Falta descontada | Descanso semanal |
|---|---|---|---|
| Falta integral decidida | Conserva | Custa o dia previsto, observada a questão do rateio | Perde o repouso da semana quando falta injustificada. L-088, `D/LEIS.md:122`; Lei 605/49, `T/test_inventario_ausencia.py:35-47`. |
| Dia esperado sem decisão | Conserva | Zero de falta **decidida**, com saldo em dúvida | Assiduidade em aberto. `D/LEIS.md:89,122`. |
| Abono integral aprovado | Conserva | Zero, quando a cobertura vencedora abona integralmente e alcança o corte | Preserva por esse evento. `D/CORTES.md:3351-3355`. |
| Atestado aprovado | Conserva nos dias obrigatórios | Zero | Justifica a ausência. `D/LEIS.md:123`; `T/test_inventario_ausencia.py:53-62`. |
| Atestado aguardando documento ou decisão | Conserva | Nenhuma falta automaticamente decidida | Em aberto. `app/ponto/turnos.py:2733-2742`; `D/CORTES.md:4200-4210`. |
| Férias aprovadas | Previsto coberto pelo abono da grade | Zero | Nenhuma perda por falta. Pagamento das férias em módulo próprio. `app/ponto/catalogo/ausencias.py:100`; `S/dia_pago.py:386-421`; `T/test_inventario_ausencia.py:146-180`. |
| Suspensão disciplinar | Conserva | Desconta a jornada prevista | Perde o repouso semanal. Corte expresso em `D/CORTES.md:684`. |
| Folga trocada confirmada | Zero no dia cedido, jornada normal no assumido | Zero no cedido | Preserva a compensação e o repouso. `D/CORTES.md:662`; `D/PROMPTS.md:2015`. |

**Achado importante sobre suspensão.** A semente do catálogo ainda contém `SUPRIME`, embora o corte mande descontar a jornada e perder o descanso. O catálogo vigente é carregado do cadastro. Seu conteúdo efetivo em produção está [nao verificado]. `app/ponto/catalogo/ausencias.py:9-20,91`; `D/CORTES.md:684`.

Desde a competência 12/2026, atraso e saída antecipada aprovados também deixaram de produzir dia ou minuto de falta. Sua cobrança pertence à pontualidade. O caso sem par fechado segue para decisão do DP. `D/CORTES.md:4178-4188`.

---

## B. OS CASOS PELA REGRA

Todos os casos são sintéticos e independentes.

**Cadastro padrão dos casos**, salvo alteração expressa:

- Empresa CLT, competência do dia 21 ao dia 20, aberta e sem guarda.
- Sindicato sem tolerância cadastrada. Aplicam-se 5 minutos por marcação e 10 no dia. `D/PROMPTS.md:3636`.
- Escala 5×2, segunda a sexta, vínculo V1 de 01/12/2026 a 31/01/2027.
- Marcos 08:00–17:00, pausa 12:00–13:00, previsto de `540 − 60 = 480 min`. L-024, `D/LEIS.md:75`.
- Demais dias obrigatórios da semana cumpridos. Para expressar os exemplos de descanso em minutos, considera-se um repouso hipotético equivalente à jornada uniforme do caso. Sua conversão financeira efetiva pertence à fatia 9. `T/test_inventario_ausencia.py:35-47`; `app/ponto/models.py:470-471`.

Abreviações nas contas: **P** previsto, **R** realizado, **B** abono, **F** falta decidida, **A** atraso e **S** saída antecipada.

### B01 — Falta decidida

07/12/2026, cadastro padrão. Nenhuma batida. Falta aprovada de 480 minutos.

- P = 480.
- R = 0.
- B = 0.
- F = 480.
- A = S = 0.
- DSR = um repouso perdido, equivalente a 480 min no caso.

L-039, L-088, Lei 605/49, `D/LEIS.md:89,122`; `T/test_inventario_ausencia.py:35-47`.

### B02 — Dia vazio sem decisão

08/12/2026, cadastro padrão. Nenhuma batida e nenhuma decisão. Apuração depois do encerramento.

- P = 480.
- R = 0 declarado, com motivo `sem turno pareado`.
- B = 0 aprovado.
- F = 0 decidido.
- Saldo sem decisão = `480 − 0 − 0 = 480`.
- A, S e perda do DSR = indeterminados.
- Furo = verdadeiro, com causa.

L-039, L-088 e L-103. `D/LEIS.md:89,122,131`; `app/ponto/turnos.py:2135-2194`.

### B03 — Abono integral posterior à falta

09/12/2026, cadastro padrão. Nenhuma batida. Falta de 480 aprovada, seguida de abono integral aprovado na mesma data.

- P = 480.
- R = 0.
- B = `480 − 0 = 480`.
- F = 0 pela cobertura vencedora.
- A = S = 0.
- DSR perdido pelo evento = 0.

`D/CORTES.md:3347-3355`; `app/folha/export.py:149-170`.

### B04 — Atestado com documento e parte trabalhada

10/12/2026, cadastro padrão, atestado integral aprovado com documento.

Batidas em 10/12: 08:00 E, 12:00 S, 13:00 E, 15:00 S.

- R = `240 + 120 = 360`.
- P = 480.
- B = `480 − 360 = 120`.
- F = A = S = 0.
- DSR perdido pelo evento = 0.

`S/dia_pago.py:386-421`; `app/ponto/turnos.py:2946-2958`; `D/LEIS.md:123`.

### B05 — Atestado sem documento

11/12/2026, cadastro padrão. Nenhuma batida. Atestado aguardando documento.

- P = 480.
- R = 0.
- B = F = 0.
- Saldo em dúvida = 480.
- DSR = pendente de decisão.

Se o DP efetuar aprovação válida, inclusive sem documento mediante o procedimento autorizado, B passa a 480 e o saldo descoberto passa a zero. Enquanto houver espera de documento ou de decisão, não há pagamento pelo atestado. `S/ausencia.py:946-964,1080-1132`; `app/ponto/turnos.py:2733-2742`; `D/CORTES.md:4200-4210`.

### B06 — Férias

14/12/2026, cadastro padrão, férias concedidas abrangendo o dia. Nenhuma batida.

- P = 480 na jornada de referência.
- R = 0.
- B = 480 na composição do previsto coberto.
- F = A = S = 0.
- DSR perdido pelo evento = 0.

A rubrica financeira do gozo pertence ao módulo de férias. `app/ponto/catalogo/ausencias.py:100`; `S/dia_pago.py:386-421`; `T/test_inventario_ausencia.py:146-180`.

### B07 — Suspensão

15/12/2026, cadastro padrão. Suspensão aprovada de dia inteiro, com cadastro vigente conforme o corte. Nenhuma batida.

- P = 480.
- R = B = 0.
- F = 480.
- DSR perdido = um repouso, equivalente a 480 min no caso.

`D/CORTES.md:684`.

### B08 — Folga trocada

16/12/2026 cedido e 19/12/2026 assumido, troca confirmada com alteração da escala. Cadastro padrão com os dois dias alterados pelo ato.

- 16/12: sem batidas, P = R = B = F = 0.
- 19/12: E 08:00, S 12:00, E 13:00, S 17:00.
- R = `240 + 240 = 480`.
- P = 480.
- HE100 pela condição de folga = 0.
- F = 0 nos dois dias.
- DSR perdido pela troca = 0.

Um atestado lançado sobre o dia cedido também terá efeito de zero minutos, pela L-089. `D/CORTES.md:662`; `D/LEIS.md:123`; `app/ponto/portas/celula.py:965-976`.

### B09 — Justificativa aprovada

17/12/2026, cadastro padrão. E 08:00, S 10:00. Justificativa válida aprovada para completar o dia.

- R = 120.
- P = 480.
- B = `480 − 120 = 360`.
- F = 0.
- Desconto coberto pela justificativa = 0.
- DSR perdido por essa regra = 0.

`D/CORTES.md:890`.

### B10 — Justificativa sem aprovação

18/12/2026, cadastro padrão. Nenhuma batida. Justificativa pendente ou rejeitada.

- P = 480.
- R = 0.
- B = 0.
- F decidida = 0.
- Saldo em dúvida = 480.

A rejeição da justificativa, sozinha, não cria uma ausência aprovada de falta. `D/LEIS.md:89,122`; `S/dia_decidido.py:464-479`.

### B11 — Cinco minutos nas duas pontas, dez no dia

07/12/2026, cadastro padrão.

Batidas: 08:05 E, 12:00 S, 13:00 E, 16:55 S.

- R = `235 + 235 = 470`.
- Variações = `5 + 5 = 10`.
- A = S = 0 pela tolerância.
- B = F = 0.
- DSR perdido por essas variações = 0.

CLT art. 58, §1, `D/PROMPTS.md:3636`; `C/pontualidade.py:132-151` [confere na 5].

### B12 — Seis minutos, dia sem pausa e crédito solto

08/12/2026, vínculo V1 com jornada de quatro horas, 08:00–12:00, sem pausa prevista. P = 240.

Batidas: 08:06 E, 12:00 S. Declaração parcial paga de três minutos, sem período.

- R = `240 − 6 = 234`.
- Variação de seis excede a tolerância de cinco, embora seja inferior a dez.
- A bruto = 6.
- Crédito usado = `min(6,3) = 3`.
- A líquido = 3.
- B = 3 de crédito aprovado.
- S = F = 0.
- Assiduidade semanal recebe os três minutos líquidos.

`D/PROMPTS.md:3636`; `S/credito_parcial.py:34-50,86-96`; `app/escala/models.py::piso_intervalo_art71` [nao verificado quanto à linha exata].

### B13 — Onze minutos no dia, nenhuma marca acima de cinco

09/12/2026, cadastro padrão.

Batidas: 08:05 E, 12:02 S, 13:02 E, 16:58 S.

- R = `237 + 236 = 473`.
- Variações = `5 + 2 + 2 + 2 = 11`.
- A = 5.
- S = 2.
- Teto = `480 − 473 = 7`.
- Desconto líquido = `5 + 2 = 7`.
- F integral = 0.

`D/PROMPTS.md:3636`; `D/LEIS.md:113`; `C/pontualidade.py:132-151` [confere na 5].

### B14 — Crédito com período que também contém trabalho

10/12/2026, cadastro padrão.

Batidas: 08:30 E, 12:00 S, 13:00 E, 16:00 S. Parcial aprovada de 90 minutos, 15:30–17:00.

- R = `210 + 180 = 390`.
- P − R = 90.
- A bruto = 30.
- S bruta = 60.
- Cobertura da ponta de saída = 60.
- A líquido = 30.
- S líquida = 0.
- F integral = 0.

Os 30 minutos de 15:30–16:00 já foram trabalhados. A lei do abatimento da ponta impede utilizá-los novamente para apagar o atraso da manhã. A quantidade da rubrica de abono parcial, 60 ou 90, é a pergunta I-1. `D/PROMPTS.md:3031`; `S/credito_parcial.py:34-50`; `T/test_abono_parcial_abate_a_ponta.py:146-194`.

### B15 — Crédito parcial sem batidas

11/12/2026, cadastro padrão. Nenhuma batida. Declaração parcial aprovada, 08:00–09:00, 60 minutos.

- P = 480.
- R = 0 declarado.
- Crédito aprovado = 60.
- Saldo descoberto = `480 − 60 = 420`.
- F decidida = 0.
- A e S = indeterminadas.
- Furo permanece sobre o restante.

Sem período declarado, os 60 minutos permanecem registrados como crédito do dia, sem dispensa de uma ponta determinada. `S/credito_parcial.py:34-50,86-96`; `app/escala/utils.py:1365-1385`.

**Variação para a pergunta I-1:** parcial de 120 minutos entre 11:00 e 13:00. Apenas 60 minutos pertencem à jornada exigível, pois 12:00–13:00 é pausa. As alternativas deixam 420 ou 360 minutos descobertos.

### B16 — Crédito cruza meia-noite, saída às 05:00 exatas

31/12/2026, vínculo V1, turno comum previamente julgado como jornada de 31/12. Marcos 21:00–05:00, pausa 03:00–04:00. Parcial aprovada de 31/12, 21:00–00:00, 180 minutos.

Batidas:

- 01/01/2027, 00:00 E.
- 01/01/2027, 03:00 S.
- 01/01/2027, 04:00 E.
- 01/01/2027, 05:00 S.

Conta:

- P = `480 − 60 = 420`.
- R = `180 + 60 = 240`.
- A bruto = 180.
- Crédito da ponta = 180.
- A líquido = S = 0.
- B = 180, F = 0.
- Noturno de relógio = 240, legal = `240 × 8/7 ≈ 274,29 min`.
- A jornada e seu crédito pertencem a 31/12, competência 01/2027.

L-085, L-035, L-036, `D/LEIS.md:83-85,119`; `D/CORTES.md:805`; `app/ponto/janelas.py:20-43` [confere na 2] [confere na 7].

### B17 — Crédito registrado na madrugada da competência seguinte

20/12/2026, vínculo V1 em plantão 12×36 previsto, 19:00–07:00, pausa 21:00–22:00.

Batidas:

- 20/12, 19:00 E, 21:00 S, 22:00 E.
- 21/12, 01:00 S.

Declaração aprovada de 21/12, 01:00–03:00, 120 minutos.

- P = `720 − 60 = 660`.
- R = `120 + 180 = 300`.
- S bruta = 360.
- S líquida = `360 − 120 = 240`.
- B = 120.
- Crédito na competência 12/2026, dia da jornada 20/12.
- Crédito dessa mesma cobertura na competência 01/2027 = 0.

`D/LEIS.md:119`; `app/ponto/turnos.py:2838-2865`; `D/BACKLOG.md:1359` [confere na 2] [confere na 5].

**Variação para I-3:** sem batidas e com novo vínculo começando em 21/12, também prevendo 01:00–05:00. Há dois destinos possíveis para o período de 120 minutos enquanto a autoridade não identificar a jornada coberta.

### B18 — Mudança de vínculo no meio da competência

V1 encerra em 28/12/2026, com 08:00–17:00 e pausa de 60. V2 começa em 29/12, com 08:00–12:00 e sem pausa. Ambos CLT, sindicato sem valores próprios.

Nenhuma batida. Falta aprovada de 28 a 29/12, registro total de 720 minutos.

- P de 28/12 = 480.
- P de 29/12 = 240.
- P total = 720.
- R total = 0.
- Rateio uniforme existente = `720 ÷ 2 = 360` em cada dia.
- Custo pelo previsto diário da L-088 = 480 e 240, respectivamente.

O total coincide, mas a distribuição diverge. Pergunta I-2. `D/LEIS.md:75,122`; `app/folha/export.py:99-128`; `D/CORTES.md:3351`.

### B19 — Falta de vários dias, abono de apenas um

14, 15 e 16/12/2026, cadastro padrão. Nenhuma batida. Falta aprovada de 1.440 minutos abrangendo os três dias. Abono integral vencedor em 15/12.

- Rateio = `1.440 ÷ 3 = 480`.
- F de 14/12 = 480.
- F de 15/12 = 0.
- F de 16/12 = 480.
- F total = 960.
- B de 15/12 = 480.
- Um repouso semanal perdido pelas faltas descobertas.

A parcela retirada permanece retirada, sem redistribuir os 480 pelos outros dois dias. `D/CORTES.md:3351-3355`; `app/folha/export.py:99-128,149-170`.

### B20 — Pausa declarada por duração, sem batidas de pausa

17/12/2026, cadastro padrão, alterando para intervalo livre de 60 minutos, pré-assinalação válida e não indenizável. Justificativa aprovada. Batidas: 08:00 E, 15:00 S.

- P = 480.
- Realizado de fato = `420 − 0 = 420`.
- Trabalho da conta financeira, descontada a pausa válida = `420 − 60 = 360`.
- Complemento usando realizado de fato = `480 − 420 = 60`.
- Complemento usando trabalho financeiro = `480 − 360 = 120`.
- F = 0.
- DSR perdido pela justificativa = 0.

As duas medidas têm autoridades distintas. A escolha da base do complemento é a pergunta I-4. `app/ponto/turnos.py:704-716`; `C/pausa_janela.py:127-151`; `D/CORTES.md:890` [confere na 6].

---

## C. ONDE SE MEXE E QUEM MAIS LÊ

### Censo dos corpos propostos para alteração

| Corpo | Escritor atual | Leitores localizados |
|---|---|---|
| `carga_creditos_v3` | `C/pontualidade.py:20-36` | Importação e chamada direta em `app/ponto/management/commands/diff_calculador.py:27,82`. Alias de módulo `pontualidade_v3` em `T/test_o280_bateria_da_lei.py:95`, chamada em `:6643`. |
| `cadastro_dos_dias` | `C/cadastro.py:27-88` | Comando `diff_calculador.py:26,80`. Alias `cadastro` em `T/test_v3_cadastro_por_dia.py:65,98,107,114,127-134`. |
| `Command._dia_e_pares_v3` | `app/ponto/management/commands/diff_calculador.py:69-97` | `Command.handle`, retorno antecipado em `:99-101`. A opção pública do comando está em `:67`. |
| `carga_fatos_ausencia_v3` — proposta | Novo módulo `C/lavratura_dia.py` | Chamada direta proposta no ramo `_dia_e_pares_v3` e testes da fatia. [nao verificado] |
| `lavratura_dos_julgados` — proposta | Novo módulo `C/lavratura_dia.py` | Chamada direta proposta no mesmo ramo e testes da fatia. [nao verificado] |

O censo está fechado para as referências estáticas dos corpos atuais enumerados, incluindo os apelidos localizados. Chamadas dinâmicas externas à cópia estão [nao verificado].

### Leitores da porta pela fonte

- `T/test_s5b_porta_unica.py:49-87` verifica as chamadas exclusivas da V3, resolve apelidos de importação e exige retorno antecipado no comando.
- `T/test_s5b_porta_unica.py:100-173` verifica as portas existentes do DIFF, inclusive a alimentação lateral.
- `T/test_dia_da_jornada_e_legivel.py:52-87` lê a fonte do comando e protege a autoridade do dia contra regroupamento pela data civil.
- `T/test_o273_recusa_do_sistema_envelhece.py:510-540` contém o censo de chamadas da recusa de HE, inclusive a carga da fatia 2.
- `app/core/tests/test_medida_turno_do_par.py:557-579,645-647` protege as contagens de lugares que derivam o dia e os períodos.

### Selos de contagem

| Carga | Selo existente |
|---|---|
| Fatia 2, dia e pares | Sete consultas para 1 e 30 pessoas. `T/test_o280_bateria_da_lei.py:6615-6627` |
| Fatia 4, cadastro | Seis consultas para diferentes tamanhos de lote. `T/test_v3_cadastro_por_dia.py:127-134` |
| Fatia 5, créditos | Duas consultas para 1 e 30 pessoas. `T/test_o280_bateria_da_lei.py:6631-6645` [confere na 5] |
| Fatia 5, conta | Zero consultas durante o cálculo. `T/test_o280_bateria_da_lei.py:6832-6835` [confere na 5] |

A proposta é estender o selo da porta exclusiva com os dois novos nomes e provar as contagens da carga financeira em lote. O resultado real dos testes está [nao verificado]. [nao verificado]

### Contrato da alimentação

| Entrada | F

[truncado em 20000 de 37815 caracteres]

## 31/12 14:06 · sessao 68aa364e81ab · O280 · verificador · origem=Code

RESUMO: verde | fila 21 | proximo: certificar a prova dos 69 defeitos e leitura final | onde: app/ponto/calculador/pontualidade.py:57

**1. Empate.** Na escala 07–19, pausa 12–13, previsto 660, os atrasos são 269, 0, 0, 0 e 311 minutos, respectivamente às 12:29, 12:30, 12:31, 13:10 e 13:11. Antecipada zero em todos. `test_o280_bateria_da_lei.py:6844-6848`
- Partido 15:10 → 250; duas pausas 15:20 → 0 e 15:45 → 465; partido com segunda pausa → 305; noturno 02:30 → 210. Nenhuma regressão identificada nesses casos. `test_o280_bateria_da_lei.py:6849-6850`
- Ata sem confirmação continua indeterminada. O dia agora vem do chamador. `pontualidade.py:99-112,127`
 
**2. Destino.** Seguro. A guarda adicional exige um par e uma pausa coincidente com os marcos. O juiz só confirma volta com hfi presente. A cadeia contém E/S/E/S e o alinhamento tem somente entrada e saída ocupadas. O índice 2 existe e está livre. `escala/utils.py:66-81,354-364,551-582`; `regua_defesa.py:480-493`
 
**3. Rateio.** Com brutos (20,20), teto 10 → (5,5); teto zero → (0,0); teto 40 → (20,20). Parcela única recebe todo o teto. A subtração complementar garante partes não negativas e conservação antes do crédito. `pontualidade.py:139-151`
- Após crédito, igualdade binária universal ainda falha em frações de segundo. Exemplo na fila 19. `pontualidade.py:150-151`
 
**4. Três provas noturnas.**
- Noite inteira na pausa → 300 trabalhados, zero noturno. Confere com a exigência de trabalho efetivo para a prorrogação. `test_v3_noturno_dos_julgados.py:168-170`; `test_o280_bateria_da_lei.py:1777-1785`
- Extra declarada de 3 minutos tolerados → HE zero. Confere com a tolerância cadastrada. `test_v3_noturno_dos_julgados.py:172-175`; `core/regua_cct.py:51-52`
- Extra sem marcos → prova defensiva de indeterminação. O cadastro real já declara essa dúvida antes da conta. `test_v3_noturno_dos_julgados.py:177-180`; `cadastro.py:68-70`
 
**5. Fatia 8.** O caso autorizado fica registrado na fila 1. A medida encontrou zero em outubro (8.064 dias), novembro (8.362) e dezembro (8.135). O aval destina o saldo à fatia 8. `x_8_medida.txt:3-5`; `x_4_aval.txt:6`. Registro no BACKLOG [nao verificado].

**6. Isolamento.** O consumidor operacional identificado é o comparador, com saída em stdout. A versão lateral continua pela alimentação anterior. `diff_calculador.py:78-101`; `alimentacao.py:350-363`; `fechamento.py:1526-1555`

**7. Teto e Proibido.** Pontualidade 152 linhas; intrajornada 89; noturno 160; testes respectivos da intrajornada e noturna 169 e 180. A última volta acrescenta 14 linhas às três provas noturnas pedidas. Ampliação expressa do teto anterior de 166 para 180 no aval [nao verificado]. `x_2_so_a_volta.patch:1`; `x_4_aval.txt:6` [nao verificado]
- V2, folha, fechamento, espelho, PDF, TXT e escritores de cadastro estão fora dos caminhos alterados no diff fornecido. Integridade histórica sem metadados Git [nao verificado].
- Juízes existentes reutilizados; versão lateral isolada; nenhuma exceção individual identificada. `pontualidade.py:6-15`; `dia_e_pares.py:33-36,96-105`; `test_s5b_porta_unica.py:65-83`
- Prova campo a campo do dinheiro, desempenho, suíte e mutantes desta volta [nao verificado]. [nao verificado]

**Fila consolidada**

1. **Fatia 8, obrigatória.** 22–06, pausa 02–03, extra declarada 60 autorizada, batidas 23–02/03–07 → HE publicada zero; reconhecer 60 ou reservar a cota. `noturno.py:61-86`; `DOSSIES.md:180-187` [nao verificado]
2. Pausa deslocada invalida tolerância das pontas. `pontualidade.py:132-136`
3. Desvios 3+6 cobram 9; interpretação definitiva [nao verificado]. `pontualidade.py:132-139`
4. Consultas de escala no comparador. `dia_e_pares.py:96-105`
5. Chamadas indiretas escapam do selo. `test_s5b_porta_unica.py:76-83`
6. Frações de minuto na volta única e múltipla. `escala/utils.py:326`; `pontualidade.py:59-60`
7. Entrada antecipada sem decisão. `noturno.py:77`
8. Negativa com feriado, folga ou crédito. `noturno.py:60-65`
9. Régua legal do partido sem decisão. `noturno.py:153`
10. Limite de 120 minutos. `noturno.py:82`
11. Cota incompatível com a base. `noturno.py:101-102`
12. Asserção da HE100 total. `test_v3_noturno_dos_julgados.py:99`
13. Pausa residual. `noturno.py:36-54`
14. Empate de cotas. `noturno.py:90-107`
15. Crédito parcial no dia anterior. `diff_calculador.py:96`
16. Hora simples fora do 12x36. `core/regua_cct.py:501-503`
17. Juízo duplicado do par relâmpago e ausência artificial da intrajornada, respectivamente. `pontualidade.py:104-105`; `noturno.py:123`
18. Ausência artificial do mapa de intrajornada permitindo resultado numérico. `noturno.py:123-159`
19. Após crédito, 82,1 + 7/60 − 35 pode divergir por arredondamento binário da soma das parcelas. `pontualidade.py:150-151`
20. Prova sem marcos pela porta real do cadastro. `cadastro.py:68-70`
21. Confrontar prorrogação com o gabarito F10i, que exige trabalho entre 00h e 05h. `noturno.py:31`; `test_o280_bateria_da_lei.py:1777-1785`

## 31/12 14:06 · sessao 5b69a2f59f0d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 6 | proximo: executar RED-CERTO e suíte | onde: app/chamados/tests/test_smoke_central_limpa.py:259

**1. O ponto anterior vai para a fila.**

- Central: o único produtor de `fio_resumo` extrai os cinco filtros do recorte já renderizado. `painel_gestao.html:301,515-519,555`
- Retorno de contexto e favoritos da Central passam pelo mesmo render. Raio-X usa `abrirFio`; a gaveta de benefícios envia somente `modo=beneficio`. `views.py:853-877`, `painel_gestao.html:479-490,651-656`, `fila_solicitacoes_beneficio.html:119`
- Aplicativo: a porta publicada encaminha gestor à Central e colaborador ao próprio atendimento. `url_perfil.py:14-17`. APK externo à cópia [nao verificado]. [nao verificado]
- A lista calcula Mensagens antes de publicar o recorte. Os seis casos de falha da sonda morrem nessa etapa. `services/painel.py:200,235-242`, `_lista_resumo.html:2-8`, anexo x_7.
- Nenhum produtor alternativo encontrado na cópia. A exceção residual segue para a fila pelo critério de produção do `CLAUDE.md:166-171`.

**2. Quadro Equipe.** O recolhimento saiu integralmente. Os seis números permanecem visíveis e atualizáveis. `painel_gestao.html:41,133-140,366-386`. Desenho igual ao da base apresentada em x_1; conferência no ar [nao verificado]. O ID `quadro-equipe` tem uso no teste (`test_smoke_central_limpa.py:51,60`). Nenhuma sobra do recolhimento encontrada. [nao verificado]

**3. Marca azul.** Cura na origem: `data-aberto` está fora dos atributos restaurados pelo HTMX. `app/static/js/htmx-1.9.10.min.js:1`, `painel_gestao.html:512`.

- Os seletores vencem os fundos brancos em ambas as larguras. O cabeçalho herda o azul do cartão. `_lista_resumo.html:30,46-59`
- As escritas restantes de `style.background` pertencem à Detalhada. `painel_gestao.html:530,600`
- Ordem preservada: medir origem, alterar largura, marcar, compensar rolagem e devolver foco. Ao fechar, mesma sequência inversa. `painel_gestao.html:513-519,537-543,596-601`

**4. Outros estados sujeitos à restauração do HTMX.**

- Detalhada: fundo da linha ao abrir, fechar e passar o mouse; contorno temporário do foco. Preexistentes. `painel_gestao.html:530,600`, `_lista_chamados.html:36-43,148`
- Detalhada: classe `table-sm` da preferência de densidade. Preexistente, condicionada à preferência salva. `_lista_chamados.html:15`, `hasner-table.js:114-120,360-365`. Uso efetivo dessa preferência [nao verificado].
- No Resumo, o negrito fica em elemento sem ID; expansão utiliza `hidden` e `aria-expanded`. `painel_gestao.html:307-309,411-414`, `_lista_resumo.html:81,89`. Nenhum outro estado desta peça identificado com o mesmo defeito.

**5. Testes.** Os dois quadros aguardam a reposição de rolagem responsável pela corrida registrada em x_9. `painel_gestao.html:342`, `test_smoke_central_limpa.py:295`. A fotografia de outro recorte no instante exato da leitura derruba a remoção de `em <= ultimaLeitura`; um microssegundo depois verifica a aceitação legítima. `painel_gestao.html:304`, `test_smoke_central_limpa.py:259-260`. Execução dos mutantes [nao verificado]. [nao verificado]

**6. Teto.** Recontagem das linhas acrescentadas pelo diff integral x_1, que já contém os dois passos: **86/95 produto** (15+13+52+6) e **178/180 teste** (35+139+4). Conferência independente por Git [nao verificado]. [nao verificado]

**Fila**

1. Leitura sobreposta à troca de recorte. `painel_gestao.html:317-318`
2. Carimbos iguais. `painel_gestao.html:304`
3. Falha de transporte após escrita. `painel_gestao.html:580`
4. Recuperar a afirmação das cinco pílulas após leitura. `test_central_rapida.py:164-193`
5. Exceção residual da conta após marcar leitura. `views.py:1037,1047-1052`
6. Estados visuais preexistentes da Detalhada, conforme item 4.

Nenhum arquivo alterado. Uma janela excedeu a dieta solicitada (`painel_gestao.html:351-493`).

## 31/12 14:05 · sessao f7df8a1ab199 · VINCULAR-UI · leitura · origem=Code

RESUMO: 0 bloqueios, 2 provas pendentes | proximo: seguir | onde: app/docs/CORTES.md:4657

**1. Mesma classe? Não.**

- Leitura anterior: «Salvar escala depois de fechar» e «Aceite de A durante B». Eram defeitos de comportamento. `x_2_leitura_anterior.md:60-61`.
- Leitura nova: «não encontrei sequência que produza POST tardio» e «O teste atual verifica somente CID divergente». São lacunas de prova. `x_1_leitura_nova.md:25,35`. [nao verificado]

**2. Qual lei manda?**

- O aval manda subir com a lista do que falta quando o achado estiver fora dos bloqueios expressamente enumerados. As duas lacunas entram nessa fila. `app/docs/CORTES.md:4657`.
- O PRINCIPIO exige defeito provado pela porta de produção ou pelo dado real. `CLAUDE.md:166-174`.
- A LEI-AKITA 5 continua valendo. A pista registra RED para conteúdo mantido após fechar e confirmação de outra pessoa. `CLAUDE.md:22-23`, `x_5_prova.txt:23-24`.
- O aval específico decide o bloqueio desta peça. As duas provas adicionais ficam devidas, sem impedir o comboio. `app/docs/CORTES.md:4657`.

**3. Defeito v7**

Não encontrei sequência de cliques que grave depois de fechar com esse mutante isolado. A linha 147 retira o formulário, e o HTMX impede requisição iniciada por elemento desconectado. `_fase_12x36.html:82-87`, `vincular.html:143-147`, `app/static/js/htmx-1.9.10.min.js:1`.

As duas linhas devem ficar. Cancelam explicitamente a intenção e a requisição pendente. São precauções válidas, já autorizadas. `vincular.html:143-146`.

**4. Pergunta de A durante B**

Há dois lugares de proteção, com três condições.

- Cancelamento da pergunta ao fechar. `vincular.html:120-123`, `_dialogo.html:149-158,223-226`.
- Conferência da mesma abertura e do mesmo CID antes de gravar. `vincular.html:229-230`.

O teste atual prova apenas a condição do CID divergente. `test_vincular_gaveta.py:155-157`. [nao verificado]

**5. Teto e legibilidade**

Não encontrei substituição legível de até seis linhas que preserve as provas existentes. Uma divisão concreta dos roteiros propostos, com instruções separadas, pede:

| Linha substituída | Linhas legíveis | Acréscimo |
|---|---:|---:|
| 109 | 20 | 19 |
| 216 | 7 | 6 |
| 147 | 20 | 19 |
| 239 | 2 | 1 |
| Total | 49 | 45 |

Referência: `x_1_leitura_nova.md:26-38`, `test_vincular_gaveta.py:109,147,216,239`. Estimativa de uma implementação, execução [nao verificado].

**6. DECISÃO — (i) Seguir para o comboio como está, com as duas provas na fila.**

A autorização das 12:35 limita a volta às cinco trocas. Nenhuma nova autorização é necessária para seguir conforme o aval. Ampliar o teto posteriormente exige o dono. `x_4_avais.txt:40,51`, `app/docs/CORTES.md:4656-4657`.

A certificação do comboio continua devida. `CLAUDE.md:175-177`.

Os anexos foram lidos pelo texto fornecido. Seus arquivos avulsos estão ausentes na cópia. Execução independente das provas [nao verificado].

DECIDIDO PELA LEI seção 7b, PRINCIPIO, e pelo aval específico da peça 3 (`app/docs/CORTES.md:4657`).

PERGUNTAS DE LEI: 0

## 31/12 14:04 · sessao 6403dc4c4b46 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI**

- Extra declarada e efetivamente trabalhada é autorizada pela escala, ainda sem decisão do administrador. A ponta adicional segue L-097. Atraso equivalente não elimina os 60 minutos de HE declarada. `app/docs/DOSSIES.md:180–189`, `app/docs/LEIS.md:117`.
- CLT paga os 292 minutos de HE integralmente a 50%. CCT com degrau cadastrado em 120 paga 120 a 50% e 172 a 100%. O cadastro ainda precisa nascer. `app/docs/BACKLOG.md:1056,1785`.
- No feriado em dobra, o suprimido integral sai primeiro da parcela diurna, conservando o trabalho integral. `app/docs/PROMPTS.md:2956`, `app/ponto/motor_calculo_v2.py:788–828`.
- Pausa por duração sem horário sai primeiro da base e do trecho diurno. Jornada aberta com crédito recompõe a parte fechada. `app/docs/CORTES.md:1069`.
- Jornada não atravessa troca de vínculo. `app/docs/LEIS.md:155`.

**Perguntas recomendadas**

1. **Teto da pontualidade em dia misto.** L-093 diz trabalhado do dia, mas a inclusão da folga continua pendente. Com previsto 660, normal 630 e folga 420, incluir FT dá teto zero e excluir dá 30. Recomendo decisão explícita. `app/docs/BACKLOG.md:2976`, `app/docs/RELATO.md:2373`.
2. **CCT vigente com degrau não informado.** L-006, L-034 e o corte O280 distinguem a aplicação da convenção e o degrau cadastrado, sem definir a ausência desse campo dentro de CCT válida. Para 180 minutos, piso legal produz HE50 180, HE100 zero, ou se reservam ambas as classes até esclarecer o cadastro. Recomendo distinguir ausência confirmada de cláusula e cláusula ainda não conferida. `app/docs/LEIS.md:64,84`, `app/docs/BACKLOG.md:1056,1785`.
3. **Classificação por jornada em dia misto.** Há juiz do dia de trabalho, mas o contrato da porta nova não entrega a classificação normal/folga por bloco. Com 630 normais e segundo bloco de 420, tudo normal produz excedente 390 sobre previsto 660, enquanto classificação de folga preserva FT420 e normal630. Recomendo exigir atribuição da autoridade, sem derivação pelo calculador. `app/ponto/calculador/dia_e_pares.py:100–106`, `app/ponto/calculador/pontualidade.py:123–126`, `app/docs/LEIS.md:119`.
4. **Cotas independentes que terminam juntas.** Súmula 264 e a regra proporcional do período não determinam qual cota independente consome primeiro a faixa noturna. Com duas cotas de 30 e apenas 30 noturnos, cada ordem dá respectivamente HE50N30 ou HE100N30. Recomendo conservar a origem física e pedir critério explícito para empate verdadeiramente indistinguível. `app/ponto/motor_calculo_v2.py:442–484`, `app/ponto/calculador/noturno.py:88–107`.

A questão do desconto líquido do atraso na extra declarada deve ser conciliada com o teto L-093 e com os testes da fatia 5. Esses testes conservam atraso zero para excedente **não declarado** de igual duração. A HE declarada de 60 minutos já está decidida. `app/docs/LEIS.md:113,117`, `app/docs/DOSSIES.md:180–189`, `app/ponto/tests/test_o280_bateria_da_lei.py:6888–6902` [confere na 5].

## 31/12 14:03 · sessao 0107d23a65c7 · - · - · origem=Ronald (tmux)

A porta exclusiva é `diff_calculador.py:69-101`. A integração cabe nessa rota mediante uma carga em lote e uma função de lavratura em memória, preservando a versão lateral (`fechamento.py:1525-1556`).

Achado central: o realizado da grade tem juiz próprio, distinto dos minutos de trabalho da fatia 3. O intervalo livre sem batida distingue os dois números (`ponto/turnos.py:704-799`, `escala/utils.py:2234-2252`, `ponto/calculador/pausa_janela.py:127-151`). A fatia 10 deve respeitar essa distinção.

O censo de consumidores, os selos de fonte e contagem, contratos dos campos, proposta de carga e estimativa foram enviados ao agente principal. Estimativa de 148–174 linhas de produto e 150–180 de testes [nao verificado]. O teto de testes provavelmente exige revisão. [nao verificado]

## 31/12 14:03 · sessao 52b28b1517db · - · - · origem=Ronald (tmux)

**Fatia 8 recebe das anteriores**

- **Fatia 2:** dia julgado, blocos, pares, abertos, pendências, identidade das jornadas e mapa de PK. `app/ponto/calculador/dia_e_pares.py:15-71`.
- **Fatia 3:** envelope, base autorizada, trabalho real, pausas, minutos fora da janela, duração sem instante, decisão, declaração antes/depois e causas. `app/ponto/calculador/pausa_janela.py:16-19,59-78,115-149`.
- **Fatia 4:** vínculo vigente, ciclo, marcos, dia trabalhado, previsto, intervalo declarado e cadastrado, CCT, calendário e causas. `app/ponto/calculador/cadastro.py:15,40-88`.
- **Fatia 5:** pontualidade, variações por marcação, tolerância diária, crédito e cobertura por interseção temporal. `app/ponto/calculador/pontualidade.py:17,86-151` [confere na 5].
- **Fatia 6:** indenização e devolução de pausa, por jornada e por dia, em minutos de relógio. `app/ponto/calculador/intrajornada.py:7-10,49-89` [confere na 6].
- **Fatia 7:** janela noturna, trabalho, noturno legal e de relógio, cotas de HE50/100 e suas parcelas noturnas. `app/ponto/calculador/noturno.py:11-12,88-108,110-160` [confere na 7].

**Lacunas determinantes**

- Degrau remuneratório ausente do cadastro do Sindicato. O teto de prorrogação legal de 120 minutos responde a outra pergunta. `app/core/models.py:37-77,90-91`; `app/docs/BACKLOG.md:1056,1785`.
- Juiz para atribuir normal/folga individualmente a duas jornadas no mesmo dia [nao verificado]. A autoridade localizada responde pelo dia do vínculo. `app/core/juizes.py:191-218,1345-1350`. A prova anterior injeta a classificação pronta. `app/ponto/tests/test_v3_intra_dia_misto.py:47-70`.
- O crédito parcial precisa conservar sua extensão temporal e alcançar apenas as jornadas com interseção real, como já faz a pontualidade. `app/ponto/calculador/pontualidade.py:82-89,138-151` [confere na 5]. O comando atualmente abrange indiscriminadamente o dia anterior. `app/ponto/management/commands/diff_calculador.py:96`.
- A HE declarada possui autorização própria e previsto inalterado. `app/docs/DOSSIES.md:180-189`; `app/docs/BACKLOG.md:1344`. No caso de trabalho real igual ao previsto, a HE declarada permanece devida. O desconto líquido da pontualidade segue a conta independente da L-093. `app/docs/LEIS.md:113`.
- A régua legal do partido precisa distinguir minutos legais e relógio na atribuição das cotas. `app/core/regua_cct.py:443-445`; `app/ponto/motor_calculo_v2.py:3595-3607`; `app/ponto/calculador/noturno.py:110-111` [confere na 7].

## 31/12 14:03 · sessao 31a951a1ebea · - · - · origem=Ronald (tmux)

Leitura B/G concluída e encaminhada ao agente principal com 20 casos sintéticos, contas em minutos, fronteiras da pontualidade e dez defeitos a plantar.

Achados decisivos:

- A ausência parcial não abona o dia inteiro. O restante sem batida permanece em dúvida. `app/ponto/services/efeito_ausencia.py:19-24`, `app/escala/utils.py:1365-1385`.
- Crédito com período declarado abate somente a ponta coberta. Crédito sem período abate somente o atraso do próprio dia. `app/ponto/services/credito_parcial.py:34-50,86-96`.
- A suspensão desconta a jornada prevista e retira o descanso semanal. `app/docs/CORTES.md:684`.
- Atraso e saída antecipada aprovados não geram falta desde a competência 12/2026, respeitadas as guardas. `app/docs/CORTES.md:4178-4188`.
- A parcela de DSR do dia obrigatório ainda sem decisão permanece uma questão de lei, diante de `app/docs/LEIS.md:89,119,122` e do comportamento atual de `app/ponto/motor_calculo_v2.py:3058-3076`.

Nenhuma alteração ou execução de testes. [nao verificado]

## 31/12 14:03 · sessao 23b65c5984d0 · - · - · origem=Ronald (tmux)

### C/D. Porta exclusiva e censo

**Proposta:** ampliar `noturno_dos_julgados`, com a classificação por jornada, cadastro efetivo do dia, pontualidade e intrajornada completas. Manter `_cotas` como cálculo interno e `_he` como distribuidor das cotas. Se a complexidade exigir módulo `he_diaria.py`, seu único chamador será essa porta. `noturno.py:56-159`.

- **Chamador de produção único:** `diff_calculador.py:29,95-97`, exclusivamente pelo ramo `--dia-e-pares-v3`, linhas 70,72-102.
- **Testes diretos:** `test_v3_noturno_dos_julgados.py:14,64,148,151`. Indiretos por `cenario_noturno` e `conta_noturno`: `test_o280_bateria_da_lei.py:94,4531-4536`. [nao verificado]
- **Funções privadas:** `_cotas` tem chamador em `noturno.py:154`; `_he`, em :155; `_jornada`, em :143; `_pausa`, em :51,53. Nenhum chamador externo localizado pelo censo literal dessas funções. `Noturno` é escrito em :140,159 e lido nos testes citados. [nao verificado]
- **Selo de porta:** `test_s5b_porta_unica.py:48-87` exige as quatro portas no ramo exclusivo. Generalizar o resolvedor que o teste já possui em :627-690, incluindo captura de atributo e apelido transitivo, com mutante análogo a :1353-1393. [nao verificado]
- **Selo de contagem:** `core/tests/test_medida_turno_do_par.py:314-319` registra `_he` em A2−A1, cuja ocorrência é `cortes.append((de,z))`. Registro por função/ocorrência em :257-310,509-590. Manter a classificação ou recontar caso a forma mude.
- **Outros selos:** `test_o273_recusa_do_sistema_envelhece.py:509-545` limita os dois carregadores excepcionais de decisões, `test_contract_no_batida_date.py:430-452` protege o dia julgado, `test_v3_noturno_dos_julgados.py:67-79,143-158` protege invariantes e zero consultas.

**Contrato:** fatos de `DiaEPares` e `PausaJanela`, por dia julgado e identidade, cadastro por vigência, períodos autorizados, pausa e devolução da intra, tolerância da pontualidade e créditos atribuídos. Resultado diário por rubrica em minutos, distinguindo relógio e legal, HE50, HE100, HE100-feriado como subconjunto, folha de folga, parcelas noturnas e mapa explícito de causas. `dia_e_pares.py:15,41-71,73-106`, `pausa_janela.py:16-20`, `cadastro.py:15,51-88`, `pontualidade.py:17,132-151`, `intrajornada.py:8-10,66-89`, `noturno.py:11-12,110-159` [confere na 5] [confere na 6] [confere na 7].

**Reuso:** `_unir`, recorte por `segmentos_do_par`, janela noturna da jornada e trabalho já julgado. Para a dobra, `motor_calculo_v2.py:788-829` contém conta pura com a retirada diurna antes da noturna. `regras.py:390-396` contém partição pura da folga. Conservar as funções compartilhadas. A adaptação `dia_pago.py:126-145` lê `PeriodoCalculo` antigo. O juiz da escala certa existe em `escala/services/escala_certa.py:20-51`; `dia_e_pares.py:101-106` já consulta e precisa entregar sua resposta estruturada, hoje só refletida em pendências de `pausa_janela.py:57-64`.

**Cadastro do degrau:** falta campo no modelo. `REGUA_LEGAL` tem o teto de prorrogação, que é outra grandeza (`regua_cct.py:45-60,85`, `core/models.py:73,90-91`). O corte `BACKLOG.md:1785` resolve 292 extras em CLT a 50%, enquanto CCT com degrau de 120 resulta em 120/172. Proponho campo opcional no cadastro de sindicato, com tratamento explícito de cláusula ausente e seleção pela mesma aplicação vigente. `core/regua_cct.py:357-447`. Uma opção kw-only exclusiva da v3 preserva o contrato dos outros leitores, `regua_cct.py:541` e `folha/export.py:429,441`. O único novo consumidor será `cadastro.py:51-52`.

O cadastro demanda modelo/migração, formulário existente `core/views_config.py:264-343` e `templates/core/config/sindicato_form.html:49-85`, trilha de :223-259 e ajuste do contrato de efeito. O selo mantém **4 campos que chegam ao motor e 7 sem efeito**, `core/tests/test_contract_parametro_nao_mente.py:105-176`; `test_contract_configuracao_nao_mente.py:57-58` lê as declarações. Novo campo deve declarar efeito exclusivo na v3 e ter leitor provado. CCT vigente e conteúdo da cláusula em produção [nao verificado].

**Teto estimado:** a porta privada, acomodando todos os cruzamentos, mais cadastro completo, selos de exclusividade e testes pela regra, excede 180/130 [nao verificado]. Recomendo submeter a extensão documental ao dono antes da construção. Nenhum arquivo foi alterado. [nao verificado]

## 31/12 14:02 · sessao be345c6f2ab0 · - · - · origem=Ronald (tmux)

### Porta e censo

- A função nova `ajustes_semanais` (proposta) terá uma chamada de produto, dentro de `Command._dia_e_pares_v3`. Há hoje uma definição desse ramo, uma chamada em `handle` e três referências no selo estrutural. Seu acesso exige `--dia-e-pares-v3`. `app/ponto/management/commands/diff_calculador.py:67–101`, `app/ponto/tests/test_s5b_porta_unica.py:58,62,78`.
- O selo já procura chamadas diretas, por atributo e apelidos de importação. Acrescentar a nova porta ao conjunto de quatro portas exclusivas da V3 e manter a exclusão de todas as demais chamadas de produto. `app/ponto/tests/test_s5b_porta_unica.py:38–44,66–87`.
- O comando tem dois testes comportamentais no caminho anterior e dois mutantes associados ao `handle`. `app/ponto/tests/test_instrumentos_dia_do_turno.py:83–90`, `app/ponto/tests/test_feriado_um_juiz_porta.py:342–353`, `app/ponto/tests/feriado_um_juiz_mutantes.py:532,535`.
- Selos adicionais de fonte e contagem em `app/ponto/tests/test_dia_da_jornada_e_legivel.py:52–86`, `app/ponto/tests/test_chamador_do_calculador_aplica_a_janela.py:61–119`, `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:180–193,385–412`, `app/core/tests/test_medida_turno_do_par.py:313–323,521–591`, `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:508–540`.
- A versão lateral usa `insumos_do_calculador`, `rubricas_por_dia` e recebe DSR/banco do fechamento. Manter essa cadeia intacta. `app/ponto/services/fechamento.py:1525–1556`.

### Insumos e lacunas

| Fatia | Entrega existente | Lacuna para calcular a semana |
|---|---|---|
| 2 | Dia, blocos, pares, abertos, pendências, mapa por PK e identidade da jornada. `app/ponto/calculador/dia_e_pares.py:15,42–70` | Expandir janela às semanas completas. |
| 3 | Trabalho, base autorizada, pausas, minutos reais, fora de janela, decisão de HE e causas. `app/ponto/calculador/pausa_janela.py:16–19,115–149` | Classificação final das rubricas pela fatia 8. |
| 4 | Cadastro completo por pessoa/dia, vínculo, ciclo, previsto, carga semanal, repousos, régua, feriados e causas. `app/ponto/calculador/cadastro.py:15,27–89` | Distinguir vigência trabalhista de vínculo de escala. `app/colaboradores/models.py:326–327` |
| 5 | Pontualidade, trabalho real, créditos, tolerância conjunta por marca/dia. `app/ponto/calculador/pontualidade.py:17,86–152` [confere na 5] | A carga atual de créditos exclui falta e ausências sem abono. `app/ponto/calculador/pontualidade.py:20–40`, `app/ponto/turnos.py:2946–2958` |
| 6 | Trabalho, devido, gozado, suprimido, indenizado, devolução e causas. `app/ponto/calculador/intrajornada.py:7–10,49–89` [confere na 6] | Devolução só ajusta limite diário, sem somá-la novamente como trabalho. |
| 7 | Trabalho, noturno relógio/legal, HE50/100 e parcelas noturnas em relógio, causas por rubrica. `app/ponto/calculador/noturno.py:11–12,110–160` [confere na 7] | HE completa depende da fatia 8. O cálculo provisório já declara casos que não decide. `app/ponto/calculador/noturno.py:56–86,147–159` |

Reusar `noturno_dos_julgados` com cotas definitivas por período, na mesma porta exclusiva. `app/ponto/calculador/noturno.py:88–111,147–159`.

Reusar falta descontada pela fonte `app/folha/export.py:149–171,196–213` e encerramento pela autoridade registrada em `app/core/juizes.py:247`. O juiz aceita turnos já julgados com horizonte `agora` e células carregadas. `app/ponto/turnos.py:2228–2277`. A carga V3 atual busca batidas até três dias depois da janela e a última batida sem corte temporal. `app/ponto/calculador/dia_e_pares.py:73–86`, `app/ponto/turnos.py:3161–3167`. A adequação desse contrato para encerramento semanal precisa ser provada.

### Contagem proposta

- Módulo semanal novo: 165 linhas de produto.
- Comando DIFF: 25.
- Alimentação complementar exclusiva da V3: 40–55.
- Testes dos casos e propriedades: 160–180. [nao verificado]
- Selo de exclusividade: 1–6.

Total estimado de **230–245 linhas de produto e 161–186 de teste**, acima do teto em 10–25 e 11–36 respectivamente, condicionado às decisões de lei e entrega da fatia 8. [nao verificado] [nao verificado]

Não há execução de teste, escrita de arquivo ou consulta a produção. [nao verificado]

## 31/12 14:02 · sessao 603dc7e08d45 · - · - · origem=Ronald (tmux)

- **Falta decidida** custa o previsto do próprio dia, observados o rateio do registro e sua vigência. Furo sem decisão permanece em aberto. L-039 e L-088, `app/docs/LEIS.md:89,122`, `app/docs/CORTES.md:654`, `app/folha/export.py:103-170`.
- **Suspensão** conserva a obrigação, desconta a jornada e perde o DSR. O cadastro precisa refletir o corte posterior à semente. `app/docs/CORTES.md:684`, `app/folha/tests/test_falta_coberta_por_abono.py:47`.
- **Abono integral, férias e atestado aprovado** cobrem o previsto ainda descoberto pelo trabalho. Atestado aguardando documento ou decisão não paga. Aprovação sem documento pode decorrer de decisão humana explícita. `app/ponto/services/dia_pago.py:386-421`, `app/ponto/services/ausencia.py:946-964,1080-1130`.
- **Folga trocada confirmada** altera a escala efetiva. Dia cedido tem previsto zero e nenhum desconto, dia assumido tem previsto normal. A permuta deve preservar o DSR. `app/docs/CORTES.md:662`, `app/docs/PROMPTS.md:2015`, `app/ponto/portas/celula.py:870-879`.
- **Crédito parcial** sem período abate atraso no próprio dia. Com período, abate somente a ponta coberta, antes do teto L-093, sem reutilização do excedente. A madrugada segue o dia inicial. `app/ponto/services/credito_parcial.py:36-49,85-96`, `app/docs/PROMPTS.md:3031`, `app/docs/CORTES.md:794,805`.
- **Falta coberta e parcial descontante** seguem os cortes de 28 e 30/12, por competência, desde 12/2026, respeitando guardadas. Atraso e antecipada aprovados não produzem falta. `app/docs/CORTES.md:3347-3355,4178-4188`.
- **Justificativa aprovada** completa o previsto, descontando todo o trabalho realizado, sem perder DSR por essa regra. `app/docs/CORTES.md:890`.
- **Dúvida** deve acompanhar o zero declarado do realizado sem turno. L-103 não autoriza concluir falta ou ausência de pendência. `app/docs/LEIS.md:122,131`.
- **Achado adicional**. A grade converte dia de falta em `tipo_dia='falta'`, porém sua redução de minutos seleciona apenas trabalho e ausência. A mesma redução trata ausência parcial como cobertura integral. `app/escala/utils.py:1335-1386`, `app/ponto/services/dia_pago.py:397-418`.

**Pergunta de lei proposta**. Qual valor abonar quando duração aprovada e período declarado divergem? A porta aceita ambos sem verificar equivalência. `app/ponto/services/ausencia.py:1244-1254`. As leis fixam o previsto, a abrangência da ausência e o abatimento da ponta, mas não solucionam expressamente a divergência da rubrica diária. `app/docs/LEIS.md:75,113,123`, `app/docs/CORTES.md:794,805,890`, `app/docs/PROMPTS.md:3031`.

Exemplo sintético de jornada líquida de 480 minutos, pausa 12h–13h, ausência aprovada de 120 minutos entre 11h e 13h, sem batidas. Recomendo abonar os 60 minutos exigíveis contidos no período, preservando dúvida sobre 420. A alternativa abona os 120 declarados, deixando 360 em dúvida. [nao verificado]

Nenhum arquivo alterado.

## 31/12 14:02 · sessao 6ab5634f3763 · - · - · origem=Ronald (tmux)

## DSR

- Falta injustificada decidida em dia obrigatório elimina o DSR semanal. Furo sem decisão permanece em aberto. `app/docs/LEIS.md:89,122–123`; `app/docs/CORTES.md:654`; `app/docs/RELATO-ARQUIVO.md:48770`.
- Suspensão disciplinar desconta o previsto do dia e perde DSR. `app/docs/CORTES.md:684`.
- Abono inteiro vigente protege a falta coberta desde a competência 12/2026. Justificativa aprovada completa o previsto descoberto, sem provocar perda do DSR. `app/docs/LEIS.md:839`; `app/docs/CORTES.md:890`.
- Atraso e antecipada aprovados deixam de constituir falta desde 12/2026. A consequência específica de uma infração parcial sobre DSR permanece questão de lei. `app/docs/LEIS.md:907`.
- Dobra de feriado fica fora da base do reflexo. Os casos F12 e F12b já constam na bateria, atualmente pela porta antiga. `app/docs/CORTES.md:3851`; `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.

**Caso sintético:** cinco dias trabalhados, dois repousos, HE comum de 150 minutos e dobra de feriado de 300 minutos. Reflexo = 150 ÷ 5 × 2 = 60 minutos. Incluir a dobra produziria 180 minutos. `app/docs/CORTES.md:3851`.

**Questão restante:** semana com quatro dias efetivamente trabalhados, um dia integralmente abonado, dois repousos e HE de 60 minutos. O divisor pelos dias efetivamente trabalhados produz 30 minutos. O divisor pelos dias cumpridos, incluindo o abono, produz 24 minutos. A lei encontrada qualifica o abono como dia cumprido, mas não resolve esse divisor. `app/ponto/catalogo/ausencias.py:9–13`; `app/ponto/tests/test_dsr_reflexo_sumula172.py:2–9`.

## Banco de horas

- Prazo cadastral da praça sem leitor financeiro, retirado da edição. `app/colaboradores/models.py:186`; `app/colaboradores/admin.py:49–54`.
- Compensação sindical tem campos próprios, declarados sem efeito financeiro no v2. A fatia 7 já lê autorização de compensação para declarar dúvida na HE, remetendo à fatia 8. `app/core/models.py:68–72`; `app/core/regua_cct.py:83–84`; `app/ponto/calculador/noturno.py:60–63` [confere na 7].
- O saldo mensal existente tem leitores efetivos em cartão, espelho, painel de fechamento, folha e posição da rescisão. `app/relatorios/cartao_pela_celula.py:111,187`; `app/relatorios/pdf_espelho.py:254,518–521`; `app/templates/ponto/partials/painel_fechamento.html:37–38`; `app/templates/folha/_gestao_pessoa.html:43`; `app/folha/services/rescisao.py:108–123`.
- O TXT não recebe banco nem reflexo de DSR. `app/docs/CORTES.md:1178`; `app/folha/export.py:514–536`.
- As convenções contemplam acordo, prazo e fatores de conversão que o saldo atual não representa. `app/docs/LEIS.md:963,1004–1005,1018,1066–1067,1083`.

**Recomendação:** pedir autorização expressa para adiar a regra 52, mantendo o ajuste informativo como pendência. Ausência de leitor do prazo cadastral não equivale à ausência de leitores do saldo. Um banco convencional completo exige fonte de acordo e critérios que o cadastro atual não demonstra. A pergunta sobre vínculo iniciado no meio da semana já consta sem decisão em `app/docs/RELATO-ARQUIVO.md:45652`.

Nenhum arquivo alterado e nenhum teste executado. [nao verificado]

## 31/12 14:01 · sessao 2265560614f0 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: conferir os mutantes e a suíte | onde: app/chamados/tests/test_conversa_em_lote.py:215

**1. Relógio da carga mista**

- Às 17:59:59, o carimbo das 18h exclui uma pergunta do lote. Às 18:00:01, a cura esvazia todas as cargas e apaga os memos produzidos pelo lote. `app/chamados/services/fio.py:464-483`.
- Isso acontece antes da seleção dos cartões e da explicação. No cenário plantado pelo RED, todos voltam a julgar depois das 18h. `fio.py:484-503,714-746`.
- O memo apagado cobre inclusive perguntas históricas e externas usadas pelo explicador. São as mesmas instâncias, agrupadas antes do recorte dos cartões. `fio.py:447-464`, `app/chamados/juizes.py:1376-1395`.
- O `viva` volta ao juiz avulso, cuja chave deixa de encontrar o resultado anterior. `app/chamados/models.py:4327`, `app/chamados/juizes.py:991-1004`.

**2. Quando perde o lote**

- Basta uma pergunta sem data, uma pergunta de conversa com data civil, uma projeção temporal divergente ou uma batida apurável futura nas condições da carga. `fio.py:454-483`, `app/chamados/juizes.py:2728-2735`.
- Reabertura administrativa e confirmação de âncora são produtores reais de perguntas com data civil. Até uma pergunta histórica pode provocar a volta completa. `app/chamados/services/acoes_disputa.py:356`, `app/chamados/services/disputa_emissao.py:1558`, `fio.py:447-451`.
- Frequência na frota e perda efetiva de desempenho [nao verificado].

**3. Conta de furos**

- Falhando o segundo de três julgamentos, todos permanecem falsos. A conta é zero e o botão desaparece. `fio.py:807-814,904`, `app/chamados/views.py:1048`, `app/templates/chamados/partials/modal_fio.html:654-667`.
- O registro ERROR conserva operação e traceback. `fio.py:837-841`, `app/core/observ.py:73-84`.
- Pelo código anterior do anexo x_1, o no-ar repetia o julgamento no contador, fora da proteção. Uma falha persistente podia derrubar a abertura. Comportamento efetivo em produção [nao verificado].

**4. Outros leitores**

- O atributo alimenta o desenlace e os dois contextos administrativos. A carga dos cartões também atende aplicativo, detalhe do chamado, correção pelo colaborador e disponibilidade da Resolver, sem os novos parâmetros. `fio.py:578,834,904`, `views.py:256,1048`, `models.py:2750`, `app/chamados/services/janela_colab.py:98`.

**5. REDs**

- Por leitura, os dois mutantes devem cair. O primeiro conserva a explicação anterior às 18h. O segundo deixa um órfão verdadeiro e conta parcial. `app/chamados/tests/test_conversa_em_lote.py:215-227,288-297`. Execução [nao verificado].
- A antiga proibição de cálculo avulso virou exigência de cálculo avulso para todas as instâncias. É coerente com a pergunta sem data do cenário. Permanecem a paridade e a exigência de zero consultas na releitura do memo. `test_conversa_em_lote.py:91-110`.

**6. Teto e Proibido**

- Contagem das entradas do anexo x_2: **7/10 de produto e 30/30 de teste**. Conferência Git [nao verificado]. [nao verificado]
- Pelo aval `app/docs/CORTES.md:4507`, as seguintes restrições estão atendidas no diff desta volta.
  - Validar, cobrar e decidir: preservados. `fio.py:480-483,812-814`.
  - Pílulas e palavra da linha: preservadas. Direitos: preservados. Informações e aparência da lista: preservadas. JS, ponto, folha e migrations: sem entradas no anexo x_2.
  - Aplicativo, Resolver, Gestão de Campo e página comum conservam seus caminhos. `janela_colab.py:98`, `fio.py:578,651-652`, `views.py:713,803`, `app/core/views_gestao_campo.py:175`. Paridade integral do copiloto [nao verificado].

**Fila**

1. Medir frequência do descarte completo e tempo nas 40 conversas. `fio.py:480-483`, `app/docs/CORTES.md:4508`.
2. A virada durante os próprios avulsos continua possível, pela semântica anterior de leitura. A cura fecha a virada entre lote e avulsos. `explicador.py:208-216`, `fio.py:714-746`.
3. Falha persistente na carga das batidas pode repetir consultas por cartão. `fio.py:737-751`.
4. A prova anterior de resposta atrasada continua com ordem adversa de entrega menos garantida. `app/chamados/tests/test_smoke_central_limpa.py:279`, `app/core/tests/navegador_com_portas.py:167-175`.

## 31/12 14:01 · sessao 2f46866df48b · - · - · origem=Ronald (tmux)

**Excedente semanal**

- Regra 17 do mapa precisa considerar as cargas da EC141 por vigência: 2.640, 2.520 e 2.400 minutos e repousos de 1, 2 e 2, respectivamente. Posto de contrato público pode ter carga particular. `app/docs/CORTES.md:2434`, `app/core/migrations/0018_carga_semanal.py:13-25`, `app/core/regua_cct.py:316-354`.
- Semana mista de 14–20/12/2026 tem teto de 42h34 segundo corte escrito. O cálculo proporcional é `(2×2640+5×2520)/7 = 2554,2857`. Critério geral de arredondamento [nao verificado]. `app/docs/CORTES.md:1178`.
- Cobertura integra o trabalho efetivo semanal. Minutos já pagos em HE diária, feriado e folga trabalhada devem ser deduzidos uma vez. `app/docs/PROMPTS.md:3341`, `app/docs/CORTES.md:2438`, `app/docs/BACKLOG.md:2399`.
- A régua `semanal_44` não é escolhida pelo caminho cadastral atual. CLT recebe relógio, CCT recebe `legais`, e o efeito dessa chave está restrito ao turno partido. `app/core/regua_cct.py:45-59,100-113,420-447`. A conta antiga usa semana segunda–domingo, exclui feriados, multiplica tolerância diária pelo número de dias e lança HE50 no último período. Serve para o censo, não como lei. `app/ponto/motor_calculo_v2.py:3583-3653`.
- 12x36, 24x48 e demais ciclos pertinentes dependem da referência mensal da EC141, não de semana fixa de 48h. `app/docs/CORTES.md:1180,2436`. Convenções 12x36 também afastam HE semanal pelo regime. `app/docs/LEIS.md:964,1026,1074`.

**Casos sintéticos**

1. 5x2, 18–22/01/2027, vínculo vigente desde 01/01, CLT, marcos 08–18, pausa 12–13; batidas exatamente nos marcos. `2700−2520=180`, HE diária zero. Semana termina 24/01. Recomendo levar 180 à competência 02/2027 uma única vez, conforme precedente PA10, sujeito à pergunta de generalização. `app/docs/PROMPTS.md:3751`.
2. Mesmo cadastro nos dias 14–18/12/2026, vínculo A termina 15/12, B começa 16/12. `2×540+3×540=2700`; teto misto 2554; HE semanal residual de aproximadamente 146 minutos. Reiniciar a semana por vínculo pode zerar os 146 minutos. A L-132 separa jornadas na troca, mas não define divisão da semana. `app/docs/LEIS.md:155`, `app/docs/CORTES.md:1178`.
3. Semana com trabalho de 2.760 minutos e HE diária de 90 já paga, teto 2.640. `max(0,2760−2640)=120`; `max(0,120−90)=30` residual. Total de HE `90+30=120`. O defeito que paga novamente os 120 dá 210. `app/docs/PROMPTS.md:3341`, `app/docs/CORTES.md:2438`.
4. Em CLT comum, turno iniciado 19/01 às 22:00, encerrado 20/01 às 05:00, efetivamente trabalhados 420 minutos, 480 legais. A jornada inteira pertence ao dia 19. Se o restante da semana já soma 2.100 minutos, teto semanal 2.520, relógio dá HE zero, hora legal dá HE 60. A unidade geral semanal requer decisão. `app/docs/LEIS.md:85,119`, `app/ponto/motor_calculo_v2.py:3624-3653`.

**Questões**

- Generalizar para todas as semanas o corte PA10, conhecido depois do dia 20 paga uma vez na folha seguinte com origem. O corte está escrito para EC141/dezembro. `app/docs/PROMPTS.md:3751`. L-026 e L-090 definem as janelas, sem decidir o destino de ajuste descoberto depois. `app/docs/LEIS.md:77,125`.
- Semana com mudança de posto, escala e/ou vínculo. L-021, L-085, L-132 e EC141 definem dia, vigência e semana mista legal, mas não encontrei regra geral de proporcionalização de vínculos e regimes. `app/docs/LEIS.md:72,119,155`, `app/docs/CORTES.md:1178,2434`.
- Tolerância semanal. TOLERANCIA-PELO-CADASTRO decide os limites por marca e dia, não multiplicador semanal. `app/docs/PROMPTS.md:3636`. Recomendo usar o fato diário já julgado, sem perdão adicional semanal. 
- Unidade e identificação temporal do excedente semanal para adicional noturno. Atribuição ao último período tem precedente pontual em `app/docs/RELATO.md:17657` e `app/ponto/tests/test_motor_partido_dia_do_turno.py:161-166`, mas regra geral quando o último período tem outro turno/vínculo [nao verificado]. A função isolada da fatia 7 aceita cotas por período em minutos de relógio. `app/ponto/calculador/noturno.py:110-165` [confere na 7].

Regra 51 recebeu corte posterior ao mapa. Dobra do feriado não entra na base do reflexo, decisão em `app/docs/LEIS.md:869`, `app/docs/CORTES.md:3851`, `app/docs/PROMPTS.md:4645`. A bateria já contém F12/F12b em `app/ponto/tests/test_o280_bateria_da_lei.py:324-328,1597-1616`. Nenhum arquivo foi alterado e nenhum teste executado.

## 31/12 13:58 · sessao bb403b93196e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e suíte | onde: app/templates/chamados/painel_gestao.html:512

**Decisões implementadas**

- M-1. A marca usa `data-aberto` e CSS, preservando a herança do cabeçalho. `painel_gestao.html:512`, `_lista_resumo.html:47-48`.
- M-2. Lista detalhada preservada. `painel_gestao.html:530,600`.
- M-3. Dois quadros de `requestAnimationFrame` antes da paginação. `test_smoke_central_limpa.py:295`.
- M-4. Fotografias de outro recorte testadas no instante da leitura e um microssegundo depois, com restauração da pílula. `test_smoke_central_limpa.py:259-260`.
- M-5. Afirmações anteriores integralmente preservadas. `test_smoke_central_limpa.py:259-305`.

**`git diff --numstat HEAD`**

```text
3  1  app/chamados/tests/test_smoke_central_limpa.py
1  1  app/templates/chamados/painel_gestao.html
1  0  app/templates/chamados/partials/_lista_resumo.html
```

Teto cumprido. Produto 3 linhas, teste 4 linhas. [nao verificado]

**Três mutantes**

1. `painel_gestao.html:512` — substituir

   ```javascript
   el.toggleAttribute('data-aberto', el.closest('.hx-grp').dataset.colab === String(_fioAberto) && (el.classList.contains('hx-grp') || el.id === 'resumo-chamado-' + fioChamado))
   ```

   por

   ```javascript
   el.style.background = el.closest('.hx-grp').dataset.colab === String(_fioAberto) && (el.classList.contains('hx-grp') || el.id === 'resumo-chamado-' + fioChamado) ? '#eff6ff' : ''
   ```

   RED esperado em `test_decisoes_restauram_retencao_e_marca`, linha 305, pela perda da cor após a decisão.

2. `painel_gestao.html:304` — apagar `em <= ultimaLeitura ||`. RED esperado em `test_leituras_em_ordem_inversa_e_fotografias`, linha 259, pela aceitação da fotografia velha.

3. `painel_gestao.html:304` — trocar `(fotoMensagens.recorte === recorte && em <= fotoMensagens.em)` por `(em <= fotoMensagens.em)`. RED esperado em `test_leituras_em_ordem_inversa_e_fotografias`, linha 260, pela rejeição da fotografia válida de outro recorte.

`git diff --check HEAD` passou. Suíte, navegador, caso de origem e execução dos mutantes [nao verificado]. Diff entregue na cópia, sem commit. [nao verificado]

## 31/12 13:58 · sessao cab8cf838967 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 2 | fila 9 | proximo: devolver ao Ronald as duas provas faltantes, com substituições sem aumentar o teto | onde: app/colaboradores/tests/test_vincular_gaveta.py:137

**1. As cinco trocas**

- **V1 — Curada na origem.** Salvar posto, servidor gravar e devolver 500: aparece a mensagem de incerteza, surge Recarregar, outro salvamento fica impedido e fechar recarrega a lista. `views.py:429-465`, `vincular.html:153-169,221,238`.
- **V2 — Curada no código, sem prova adversarial.** Digitar data, salvar enquanto calcula, fechar: cancela a intenção, aborta a projeção e retira o formulário. Nenhuma escala é gravada. `vincular.html:135-147`, `_fase_12x36.html:82-97`.
- **V3 — Curada no código, prova parcial.** Perguntar aceite de A, fechar, abrir B: Cancelar resolve a pergunta anterior com `false`. A função de gravação também exige a mesma abertura e o mesmo CID. `vincular.html:120-123,229-230`, `_dialogo.html:149-158,223-226`.
- **V4 — Curada na origem.** Adicionar 08:00–12:00, POST bem-sucedido, GET do editor falhar: fica um bloco gravado, horas vazias e erro de releitura. Repetir Adicionar informa que faltam horas. `agenda_edit_dia.html:163-192,217-228`.
- **V5 — Curada na origem.** Toda resposta de gravação recusada ou incerta disponibiliza Recarregar, inclusive quando traz motivo específico. Recusa certa, sem gravação anterior, permite fechar sem recarga automática. `vincular.html:149-156,218-221,237-239`.

**2. Bloco em dobro**

- Adicionar durante a gravação fica impedido em Vincular. Na Folha e no aplicativo, dois cliques antes da primeira resposta ainda podem gerar dois POSTs. É comportamento anterior à peça. `vincular.html:161-165,229-230`, `agenda_edit_dia.html:163-188`.
- Colar, falhar a releitura e repetir Colar também pode duplicar blocos: o DOM antigo desconhece a inclusão anterior. Vale nas três portas que executam esse editor. O serviço cria cada bloco recebido, sem deduplicação. `agenda_edit_dia.html:261-282`, `views.py:2638-2654`, `app/escala/services/agenda.py:21`.

**3. Fechamento, pessoa e recarga**

- A gravação já enviada pode terminar após o fechamento liberado pelo prazo. Nenhum novo envio pela confirmação aposentada ou projeção cancelada foi encontrado no código atual. `vincular.html:143-147,165-169,229-239`.
- Folha e aplicativo conservam os escritores anteriores, usando diretamente as funções compartilhadas. Mudaram a releitura do editor, a mensagem de falha e as camadas. Equivalência em produção [nao verificado]. `agenda_edit_dia.html:163-228`, `agenda_modal.html:201`, `app/templates/folha/_retrato_o_que_fazer.html:78-86`.
- Foco retorna ao nome antes da eventual navegação. A recarga conserva endereço e posições, respeitando a canonicalização quando a pessoa deixa o filtro. Foco no nome após a navegação [nao verificado]. `vincular.html:76-79,128-150`, `_posicao_volta.html:116-130`.
- A linha permanece azul e marcada durante a abertura. Fecha removendo `ativo`. `vincular.html:11,112-113,142`, `test_vincular_linha.py:84-97`.

**4. As duas provas que faltam**

- **Bloqueio 1.** Sem as duas linhas apontadas pela pista, o cálculo pode terminar depois de fechar, mas o formulário continua retirado pelo seletor da linha 147. O HTMX também recusa iniciar requisição de elemento fora do documento. Portanto, não encontrei sequência que produza POST tardio *somente* com esse mutante. A retirada isolada dessas proteções permanece sem prova exigida pelo rito. `vincular.html:143-147`, `_fase_12x36.html:82-87`, `app/static/js/htmx-1.9.10.min.js:1`, `CLAUDE.md:22`.
- Substituir `test_vincular_gaveta.py:109` pela linha abaixo. O aborto simulado deixa a resposta chegar e permite verificar separadamente a limpeza da intenção.

```javascript
  await abrir(); { um('[name=modo_inicio][value=declarada]').click(); const d=await esperar('declarada',()=>um('[data-inicio-apuracao=declarada] [name=data_declarada]')), form=d.form; d.value='2027-01-04'; d.dispatchEvent(new Event('input',{bubbles:true})); htmx.trigger(d,'data-digitada'); um('#botao-salvar-vinculo-'+f.cid).click(); const xhr=form.projecaoData?.xhr; confere(xhr && form.dataParaSalvar===d.value,'intenção pendente'); let abortou=false; xhr.abort=()=>{abortou=true;}; fecharDrawer(); confere(abortou && form.dataParaSalvar===null && !form.isConnected,'projeção cancelada'); await liberar(); await esperar('resposta tardia',()=>xhr.readyState===4); await pausa(); } await abrir();
```
- Substituir também `test_vincular_gaveta.py:216` pela linha abaixo. A contagem exclui qualquer POST de escala adicional. Execução das substituições [nao verificado].
```python
        pedidos = self.navegar(RASCUNHO, reter=lambda p: p.metodo=='GET' and p.campos.get('data_declarada')=='2027-01-04', liberar=lambda p: p.campos.get('smoke_liberar')=='1'); self.assertEqual([p.rota.rsplit('/',2)[-2] for p in pedidos if p.metodo=='POST'], ['posto','folga','folga','escala'])
```
- **Bloqueio 2.** O teste atual verifica somente CID divergente. Falta provar cancelamento da pergunta real e aposentadoria da função de A. `test_vincular_gaveta.py:155-157`, `CLAUDE.md:22`. [nao verificado]
- Substituir `test_vincular_gaveta.py:239` por `AgendaDia.objects.create(colaborador=self.pessoa, data=date(2027,1,20), status='rascunho'); pedidos = self.navegar(CAMADAS)`, mantendo a indentação. Isso disponibiliza uma pergunta real antes da primeira gravação. Substituir a linha 147 pela seguinte, mantendo a contagem de POSTs da linha 241.
```javascript
  um('[onclick^="abrirModalAgenda("]').click(); await esperar('agenda A',()=>topo('agenda-modal')); const enviarA=enviarAgendaAceiteGo, b=lista.querySelector('.vinc-row:not(#row-'+f.cid+')'), cidB=Number(b.id.slice(4)); um('[onclick^="enviarAgendaAceite"]').click(); confere(!um('#hx-confirma-fundo').hidden,'pergunta A'); fecharDrawer(); confere(um('#hx-confirma-fundo').hidden,'pergunta cancelada'); b.querySelector('.vinc-nome').click(); await esperar('B',()=>um('[data-painel-vinculo="'+cidB+'"]')); um('[onclick^="abrirModalAgenda("]').click(); await esperar('agenda B',()=>topo('agenda-modal')); um('#hx-confirma-sim').click(); await enviarA(f.cid); confere(!resultado(),'nenhuma gravação de A em B'); fecharDrawer(); await abrir(); um('[onclick^="abrirModalAgenda("]').click(); await esperar('agenda',()=>topo('agenda-modal'));
```

**5. Testes, teto e Proibido** [nao verificado]

- Na última volta, as conjunções preservam as condições anteriores. A prova antiga de clique após swap da linha foi retirada na peça 3. `test_vincular_gaveta.py:68-73,110-133`, `test_vincular_linha.py:80-97`, anexo `x_1_peca.patch`.
- Teto informado contra `HEAD~2`: produto 190/190, testes 260/260. Contam entradas, inclusive substituições, sem crédito pelas saídas. As quatro substituições propostas acrescentam zero linhas ao total. Medição independente da base [nao verificado]. `CORTES.md:4656`, anexo `x_3_construtor.md:13-20`. [nao verificado]
- Proibido mudar gravação, recusa ou pergunta: o diff do escritor acrescenta o cabeçalho de confirmação após a transação. `views.py:429-465`.
- Proibido tocar em escala, posto ou folga de alguém: alteração real de cadastro [nao verificado].
- Proibido mudar aparência de outra tela: alteração compartilhada de camadas expressamente autorizada em 3.5. Comparação visual externa [nao verificado]. `CORTES.md:4650`.
- Proibido atualizar lista ou barra por trás: busca abortada e resposta aposentada descartada antes do swap. `vincular.html:114-118,195-228`.
- Proibido tocar `ponto/`, `folha/` ou migrations: nenhum desses caminhos aparece no diff fornecido. Anexo `x_1_peca.patch`.

**Fila 9:** (1) clique duplo na Folha/app, (2) colagem repetida após falha, (3) perda de horas ainda não enviadas ao remover bloco (`agenda_edit_dia.html:163-282`), (4) login injetável em GET de agenda, (5) aviso tardio de abertura aposentada (`agenda_modal.html:220-280`), (6) prazo mistura gravação e releitura (`vincular.html:161-170`), (7) foco inicial e pós-recarga, (8) projeção preservada potencialmente desatualizada (`vincular.html:173-180`), (9) alvo HTMX ainda aponta à linha (`painel_vinculo.html:127-154`).

Suíte inteira, demais mutantes e RED das substituições [nao verificado]. [nao verificado]

## 31/12 13:58 · sessao a628299e701a · O280 · construtor · origem=Code

RESUMO: achado | proximo: certificar RED-CERTO na sessão | onde: app/ponto/calculador/pontualidade.py:58

Diff entregue na cópia, com os três arquivos autorizados.

## P-1 a P-7

- **P-1** — O juiz da casa passa a decidir também quando a entrada ocupa o índice zero, havendo um único par e uma única pausa. `app/ponto/calculador/pontualidade.py:57-62`
- **P-2** — Preservada a consulta anterior para índices positivos, inclusive com múltiplos pares. `app/ponto/calculador/pontualidade.py:58-64`
- **P-3** — No partido, o atraso bruto de 430 minutos recebe o teto de 480 − 230 = **250 minutos**, com antecipada zero exato. `app/ponto/tests/test_o280_bateria_da_lei.py:6849`
- **P-4** — O caso 12:30 substitui o de 12:58, que permanece coberto por `test_i26_E3_a_volta_vence_a_distancia_da_cabeca`. Acrescentados os controles dos dois lados do empate. `app/ponto/tests/test_o280_bateria_da_lei.py:6034-6039,6844-6848`
- **P-5** — Corrigido o rateio na fonte. Uma parcela isolada recebe o total inteiro. Acrescentada a prova de rateio simultâneo, com bruto (20, 20), teto 10 e resultado exato (5, 5). `app/ponto/calculador/pontualidade.py:145-149` e `app/ponto/tests/test_o280_bateria_da_lei.py:6914-6917`
- **P-6** — `_pontas` recebe `dia` do chamador. Eliminada a derivação por `.date()`. `app/ponto/calculador/pontualidade.py:47,59,127`
- **P-7** — Acrescentados os três testes da fatia 7. `app/ponto/tests/test_v3_noturno_dos_julgados.py:168-180`

## Conta à mão

Jornada 07:00–19:00, pausa 12:00–13:00, previsto 660 minutos e saída às 19:00.

| Entrada | Trabalhado | Juiz | Teto | Atraso base → cura |
|---|---:|---|---:|---:|
| 12:00 | 420 | hii | 240 | 240 → 240 |
| 12:15 | 405 | hii | 255 | 255 → 255 |
| 12:29 | 391 | hii | 269 | 269 → 269 |
| 12:30 | 390 | hfi −30 | 270 | **270 → 0** |
| 12:31 | 389 | hfi −29 | 271 | 0 → 0 |
| 12:50 | 370 | hfi −10 | 290 | 0 → 0 |
| 13:10 | 350 | hfi +10 | 310 | 0 → 0 |
| 13:11 | 349 | hfi +11 | 311 | 311 → 311 |

Antecipada zero em todos os casos indenizáveis. Nos correspondentes sem confirmação da ata, permanece a causa `('pausa não confirmada pela ata',)`. Contas por leitura de `app/escala/utils.py:217-251,554-555`, `app/escala/regua_defesa.py:488-493` e `app/ponto/tests/test_o280_bateria_da_lei.py:6844-6859`.

## P-2 — Conferência contra a base

| Caso de dois pares | Base | Cura |
|---|---:|---:|
| B01 — entrada 08:05 | (0, 0) | (0, 0) |
| B02 — entrada 08:06 | (6, 0) | (6, 0) |
| B03 — duas pontas toleradas | (0, 0) | (0, 0) |
| B04 — partido | (6, 5) | (6, 5) |
| B05 — noturno | (6, 0) | (6, 0) |

Conferência estática dos gabaritos. `app/ponto/tests/test_o280_bateria_da_lei.py:6841-6843`

Com duas pausas cadastradas, permanece a decisão anterior, inclusive para a segunda volta. A abertura adicional da guarda exige exatamente um par e uma pausa. `app/ponto/calculador/pontualidade.py:57-64`

## Cinco defeitos para plantar

| Nº | Trecho literal → mutante | RED esperado |
|---|---|---|
| 1 | `if idx or (idx == 0 and len(pares) == 1 and pausa_unica):` → `if idx:` | I26-E3, 12:30, volta a cobrar 270. `app/ponto/tests/test_o280_bateria_da_lei.py:6848` |
| 2 | Restaurar `atraso *= teto/(atraso+antecipada)` e `antecipada = total-atraso` | Partido, volta a produzir `(250.00000000000003, -2.8e-14)`. `app/ponto/tests/test_o280_bateria_da_lei.py:6849` |
| 3 | `_dentro(trabalho, ((zero-timedelta(hours=2),cinco),))` → `(inicio < cinco and fim > zero)` | `test_noite_inteira_na_pausa`, produz 120 minutos noturnos em vez de zero. `app/ponto/tests/test_v3_noturno_dos_julgados.py:168` |
| 4 | Apagar `not (p and p.tolerada) and` | `test_extra_declarada_com_variacao_tolerada`, transforma HE zero em dúvida. `app/ponto/tests/test_v3_noturno_dos_julgados.py:172` |
| 5 | `not cadeia or` → `cadeia and` | `test_extra_declarada_sem_marcos`, perde a causa da extra declarada na escala. `app/ponto/tests/test_v3_noturno_dos_julgados.py:177` |

Contas da fatia 7:

- **a:** 180 + 120 = 300 minutos trabalhados, todos diurnos.
- **b:** 483 − 480 = 3 minutos tolerados, HE zero.
- **c:** 240 minutos diurnos, HE indeterminada com causa da escala.

`app/ponto/calculador/noturno.py:31,61,75-80`

## Diff

`git diff --numstat HEAD`

```text
9   9   app/ponto/calculador/pontualidade.py
7   7   app/ponto/tests/test_o280_bateria_da_lei.py
14  0   app/ponto/tests/test_v3_noturno_dos_julgados.py
```

Tamanhos finais respectivos de **152, 6939 e 180 linhas**. `git diff --check HEAD` sem ocorrências.

Suíte, execução dos mutantes e certificação RED-CERTO [nao verificado], conforme o rito solicitado. [nao verificado]

_2546 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
