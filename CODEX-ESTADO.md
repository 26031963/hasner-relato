# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 07:18** · publicado em **31/12/2026 07:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 07:18 · sessao 507d21e6adb5 · O280 · leitura · origem=Code

RESUMO: achado | proximo: resolver as perguntas de lei, conferir as fatias 3 e 4 e acertar o teto da 7 | onde: app/ponto/calculador/pausa_janela.py:117-138 — estimativa de 170 linhas de produto e 176 de teste; produto excede o teto em 20 linhas [nao verificado]

# O280 — Dossiê da fatia 7

## A. Regras que a fatia fecha

O caso de origem tem uma resposta determinada: **480 minutos trabalhados, 480 minutos noturnos de relógio, 548,571428 minutos legais de adicional e 60 minutos de HE50 noturna de relógio.** A prorrogação pertence à jornada inteira, inclusive quando a pausa divide a hora extra em duas partes. `app/docs/BACKLOG.md:1136`, `app/docs/LEIS.md:85`, `app/docs/PROMPTS.md:1937`.

Para facilitar a leitura das referências:

- `C/` = `app/ponto/calculador/`.
- `M` = `app/ponto/motor_calculo_v2.py`.
- `T/` = `app/ponto/tests/`.
- `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`.
- `S/` = `app/ponto/services/`.
- `L` = `app/docs/LEIS.md`.
- `P` = `app/docs/PROMPTS.md`.
- `BL` = `app/docs/BACKLOG.md`.

### A.1. Matriz das regras

A numeração abaixo é a do mapa fornecido no anexo x_2.

| Mapa | Lei e lugar | Calculador atual | Entrega da fatia 7 |
|---|---|---|---|
| 5 | L-097, emenda de 28/12. Entrada antecipada em turno que cruza a meia-noite integra trabalho e noturno. `L:117` | A porta nova já recebe `trabalho` e `trabalho_base`, com diferenças entre ambos. `C/pausa_janela.py:103-118` [confere na 3] | Medir adicional sobre os trechos de trabalho admitidos pela lei. Usar a base autorizada para o recorte da HE. |
| 6 | L-097, emenda de 25/11. A cauda permanece no trabalho e no noturno. Autorização classifica a HE. `L:117` | Os campos da cauda existem. `C/pausa_janela.py:113-118` [confere na 3] | Preservar a prorrogação inclusive quando a cauda está excluída da base da HE. |
| 19 | CLT art. 73, §§ 2 e 5, L-035. Janela 22h–05h e prorrogação conforme regime. `L:85`; `app/core/regua_cct.py:159-174` | `noturnas_do_dia` importa a conta antiga. `C/regras.py:35-36,63-89` | Uma janela por jornada julgada, interseccionada com seus trechos trabalhados. |
| 20 | Súmula 60, II. Pausa julgada preserva a prorrogação da mesma jornada. `P:1937` | A releitura utiliza o envelope do par, enquanto outros caminhos recebem segmentos separados. `C/periodo.py:487-512`, `C/alimentacao.py:156-185` | A janela acompanha a jornada inteira e chega intacta a cada bloco, pausa e HE. |
| 21 | CLT art. 73, §1. Hora de 52min30s. L-036 e cláusula 38-d afastam a redução na 12x36 abrangida. `L:86` | Fator aplicado pela função antiga. `C/regras.py:88-89` | Relógio e minutos legais publicados separadamente, com fator do vínculo vigente no dia. |
| 22 | L-032 e corte V3-P5. A pausa consome a mesma janela de prorrogação da jornada. `L:82`, `P:1759` | Desconto por função importada. `C/regras.py:63,85-86` | Interseção com trabalho já líquido de pausas julgadas, preservando a janela da jornada. |
| 23 | CLT art. 73 e propriedade de que cada minuto conta uma vez. `BL:1142`, `P:1759` | Herda o zero acima de 26h e a dupla contagem da faixa 22h–24h em recortes longos. `M:94-118` | União das janelas, sem dupla contagem. Validade temporal recebida do juiz da jornada. |
| 24 | Súmula 264. A HE noturna recebe os adicionais cumulativos. Corte de 02/10 fixa a cauda de cada período, com transbordo reverso decidido em 31/10. `P:344,1744,1754` | Recebe quantidades e pontas da HE produzidas pelo motor antigo. `C/alimentacao.py:128-135`, `C/regras.py:956-971` | Interseccionar a janela da jornada com as peças de HE, conservando sua classificação 50%/100%. |
| 25 | Súmula 60, II. A HE depois das 05h integra a prorrogação devida. `L:85`, `BL:1136` | A HE isolada perde o trabalho anterior às 05h. `M:473-478` | O recorte da HE recebe a janela já determinada pela jornada completa. |
| 47 | L-034, L-035 e L-036. Empresa determina o regime, aplicação vigente determina a convenção. `L:84-86` | Existe alimentação cadastral por dia. `C/cadastro.py:48-55,88-91` [confere na 4] | Consumir a régua efetiva recebida, inclusive suas causas de cadastro. |
| 48 | L-021, L-034 e L-132. A vigência acompanha o dia do vínculo e a troca separa jornadas. `L:72,84,155` | A porta nova resolve vínculo e CCT por data. `C/cadastro.py:40,48-55,88-91` [confere na 4] | Aplicar o fator e a prorrogação do dia julgado, inclusive em competência com mudança de vínculo. |

As regras 43–45, sobre classificação de folga e dobra, fornecem a classe da HE que a fatia 7 precisa decompor em noturna e diurna. O fechamento integral dessas regras permanece na fatia 8 do mapa. `C/regras.py:418-475`, `x_2_mapa.md` fornecido, seção 6.1.

### A.2. Os dois abertos expressos

- **V3-HE-NOTURNA-POR-PECA**. A HE de 05h–07h perde o contexto anterior às 05h quando interrogada isoladamente. Cura pela interseção com a janela da jornada. `BL:1136`, `M:442-484`.
- **V3-NOTURNO-RECORTE-LONGO**. O recorte de 24h pode produzir 1.560 minutos em apenas 1.440 minutos disponíveis. Cura pela união dos intervalos noturnos. O limite de formação da jornada continua pertencendo ao juiz. `BL:1142`, `app/ponto/turnos.py:393-404`.

### A.3. Verificação preliminar

O aval fornecido autoriza somente a porta nova durante este bloco. O primeiro aval também está escrito em `app/docs/CORTES.md:3894-3902`. A exigência de prova pela lei, propriedades fixas e impacto separado está em `CLAUDE.md:39-60` e `.claude/skills/validacao-do-calculo/SKILL.md:14-16`.

O anexo x_5 registra reprovação da fatia 3. Na cópia examinada, já aparece a guarda de `intervalo_indenizavel`, mas permanece a exigência de geradora idêntica ao vínculo em `_ata_fecha`. A prova dessas correções continua pendente. `C/pausa_janela.py:34-41,80-89` [confere na 3].

Os arquivos x_1 a x_4 pedidos no início não existem como arquivos locais nesta cópia. Usei os respectivos textos fornecidos no pedido. A identidade Git da cópia também ficou [nao verificado].

---

## B. Casos pela regra

### B.0. Cadastro comum das provas

Todos os casos abaixo são sintéticos. As batidas são expressas em horário local. Salvo indicação específica, o cadastro da prova será:

- Empresa CLT declarada, escala comercial comum, Sindicato sem tolerância própria, portanto 5 minutos por marcação e 10 por dia. Vínculo vigente de 01/12/2026 a 31/01/2027. Corte da competência no dia 21. HE autorizada quando houver excedente. `L:84-85,117`, `P:3636`, `app/ponto/janelas.py:22-45`.
- Dia de trabalho, escala certa, pausa efetivamente julgada, nenhuma ausência ou crédito. A classe 50% decorre do piso legal nos casos simples. `L:82,84,117`, `app/escala/services/escala_certa.py:1-14`.

Abreviaturas:

- **T**: minutos trabalhados.
- **BH**: minutos da base da HE.
- **N**: minutos noturnos de relógio.
- **NL**: minutos legais de adicional noturno.
- **HN50/HN100**: minutos de relógio da respectiva HE noturna.

Conversão, quando há redução legal: `NL = N × 8/7`. Quando afastada pela convenção: `NL = N`. `L:86`, `M:1121-1123`.

### B01. Caso de origem — pausa dentro da HE prorrogada

Cadastro: 31/12/2026, competência 01/2027, escala comum, marcos 22h–06h, previsto 420, pausa declarada de 60 minutos por duração. HE autorizada. O envelope realizado termina às 07h. Cadastro comum de B.0. `BL:1136`, anexo x_1, caso de origem.

Batidas:

- 31/12/2026 22:00 — entrada.
- 01/01/2027 05:30 — saída para pausa.
- 01/01/2027 06:30 — volta.
- 01/01/2027 07:00 — saída final.

Conta:

- 22h–05h = 420 minutos normais.
- 05h–05h30 = 30 minutos extras.
- 05h30–06h30 = 60 minutos de pausa.
- 06h30–07h = 30 minutos extras.
- T = BH = 420 + 30 + 30 = **480**.
- HE50 = 480 − 420 = **60**.
- N = 420 + 30 + 30 = **480**.
- NL = 480 × 8/7 = **548,571428**.
- HN50 = 30 + 30 = **60**; HN100 = **0**.

Os 60 extras aparecem depois das 05h porque os primeiros 420 minutos efetivamente trabalhados se completam exatamente às 05h. A pausa consome tempo de relógio e obriga a cauda extraordinária a alcançar as 07h. `L:85,117`, `P:344,1937`, `BL:1136`.

### B02. Mesmo caso, pausa antes das 05h

Cadastro idêntico a B01, inclusive vínculo, sindicato, competência e autorização. Pausa julgada às 02h–03h.

Batidas: 31/12/2026 22:00; 01/01/2027 02:00, 03:00, 07:00.

Conta:

- 22h–02h = 240.
- 02h–03h = pausa de 60.
- 03h–05h = 120, acumulado normal 360.
- 05h–06h = 60, completando os 420 normais.
- 06h–07h = 60 extras.
- T = BH = N = **480**; NL = **548,571428**.
- HE50 = HN50 = **60**.

Muda a localização da HE. Ela passa a ser a peça contínua 06h–07h. O total permanece igual. `L:85`, `P:344,1759,1937`.

### B03. Saída exatamente às 05h e volta da pausa dentro da tolerância

Cadastro comum, 04/01/2027, marcos 22h–05h, pausa fixa 02h–03h, previsto 360.

Batidas: 04/01 22:00; 05/01 02:00, 03:05, 05:00.

Conta factual:

- 22h–02h = 240.
- Pausa = 65.
- 03h05–05h = 115.
- T real = **355**; HE = **0**.
- N sobre o trabalho efetivo = **355**; NL = **405,714285**.

O corte de 13/10 permitiria conservar os cinco minutos de adicional pela volta prevista. O corte de 23/11 exige o mesmo trecho para realizado e noturno. A aplicação conjunta desses cortes está na pergunta 1 da seção I. Em qualquer resposta, a saída às 05h exatas contém zero minuto prorrogado. `P:1205,2841`, `L:85`.

### B04. Cinco minutos numa marcação

Cadastro comum, 06/01/2027, 22h–06h, pausa 02h–03h, previsto 420.

Batidas: 06/01 22:00; 07/01 02:00, 03:00, 06:05.

- T = 240 + 185 = **425**.
- Variação da saída = 5; total diário = 5.
- HE50 = HN50 = **0**.
- N = **425**; NL = **485,714285**.

`P:3636`, `L:85,117`.

### B05. Seis minutos numa marcação

Mesmo cadastro de B04, dia 07/01/2027.

Batidas: 07/01 22:00; 08/01 02:00, 03:00, 06:06.

- T = 240 + 186 = **426**.
- Uma marcação excede a tolerância de 5.
- HE50 = **6**, integralmente.
- Peça HE = 06h–06h06, portanto HN50 = **6**.
- N = **426**; NL = **486,857142**.

`P:3636`, `C/periodo.py:393-400`, `L:85`.

### B06. Dez minutos no dia

Cadastro comum, 08/01/2027, 22h–06h, pausa 02h–03h, previsto 420.

Batidas: 08/01 21:55; 09/01 02:00, 03:00, 06:05.

- T = 245 + 185 = **430**.
- Desvios = 5 + 5 = 10, ambos dentro da tolerância.
- HE50 = HN50 = **0**.
- 21h55–22h são cinco minutos diurnos.
- N = 430 − 5 = **425**; NL = **485,714285**.

`P:3636`, `L:85,117`.

### B07. Onze minutos no dia

Mesmo cadastro de B06, dia 09/01/2027.

Batidas: 09/01 21:55; 10/01 02:00, 03:00, 06:06.

- T = 245 + 186 = **431**.
- Desvios = 5 + 6 = 11.
- HE50 = **11**, integralmente.
- Pelo ancoramento escrito, os 11 minutos extras ocupam 05h55–06h06.
- HN50 = **11**.
- N = 431 − 5 = **426**; NL = **486,857142**.

`P:344,1744,3636`, `L:85`.

### B08. Entrada e saída excedentes recusadas

Cadastro comum, 10/01/2027, marcos 23h–06h, pausa 02h–03h, previsto 360. Decisão de HE = não.

Batidas: 10/01 22:30; 11/01 02:00, 03:00, 07:00.

- 22h30–02h = 210.
- 03h–07h = 240.
- T = **450**.
- BH = 180 + 180 = **360**.
- Fora da base: 30 na entrada e 60 na saída.
- HE50 = HN50 = **0**.
- N = **450**; NL = **514,285714**.

A entrada antecipada e a cauda integram trabalho e noturno porque o turno cruza a meia-noite. `L:117`, `app/docs/CORTES.md:1015` [confere na 3].

### B09. Entrada depois das 22h e HE com uma peça no meio

Cadastro comum, 11/01/2027, marcos 23h–05h, pausa por duração de 60, previsto 300. HE autorizada, pausa efetiva julgada.

Batidas: 11/01 23:00; 12/01 06:00, 07:00, 08:00.

- 23h–04h = 300 normais.
- 04h–06h = 120 extras.
- 06h–07h = pausa de 60.
- 07h–08h = 60 extras.
- T = BH = **480**.
- HE = **180**, toda noturna.
- N = **480**; NL = **548,571428**.

Uma parte da HE está antes das 05h e outra depois. Cortar somente após o marco ou exigir entrada exatamente às 22h perderia minutos devidos. A classificação final dos 180 minutos pela régua da HE cabe à fatia 8. Para a prova da fatia 7, uma cota de 180 a 50% deve produzir HN50 = 180. `L:85,117`, `P:344,1744`, `C/periodo.py:375-400`.

### B10. Feriado previsto, 12x36 CLT

Cadastro: empresa CLT, escala 12x36, vínculo vigente 01/12/2026–31/01/2027, 19h–07h, pausa fixa 21h–22h, previsto 660. Feriado de 25/12 consta do calendário da prova.

Batidas: 25/12 19:00, 21:00, 22:00; 26/12 07:00.

- T = 120 + 540 = **660**.
- N = 22h–05h = **420**.
- NL = **480**.
- 05h–07h = 120 minutos diurnos.
- HE50 = HE100 = HN50 = HN100 = **0**.

CLT art. 59-A, parágrafo único, e L-035 compensam a prorrogação nesse regime. O feriado previsto da 12x36 fica simples pelo piso do ciclo. `L:85,120`, `app/core/regua_cct.py:159-174,504-507`.

### B11. Feriado previsto, 12x36 com cláusula de dobra

Cadastro: empresa CCT, aplicação vigente 01/12/2026–31/01/2027, vínculo e batidas iguais a B10. Sindicato da prova tem `hora_reduzida_afastada_12x36=True`, `prorrogacao_noturna_pos5h=False` e `feriado_12x36_em_dobra=True`.

- T = **660**.
- HE100 de feriado = **660**, conforme cláusula concedida.
- N = **420**; NL = **420**.
- HN100 = **420**; parte diurna da dobra = 240.
- HN50 = **0**.

`L:85-86,120`, `app/core/regua_cct.py:495-507`.

### B12. CCT que concede prorrogação e hora de 60 minutos

Cadastro: empresa CCT, aplicação e vínculo vigentes em 20/01/2027, escala 12x36, 19h–07h, pausa 01h–02h, previsto 660. Flags de hora simples e prorrogação ligadas. HE autorizada, dia comum.

Batidas: 20/01 19:00; 21/01 01:00, 02:00, 08:00.

- T = 780 − 60 = **720**.
- HE50 = 720 − 660 = **60**, de 07h–08h.
- N = 22h–08h − 60 = **540**.
- NL = **540**.
- HN50 = **60**.

Toda a jornada pertence a 20/01 e à competência 01/2027 quando o corte é 21, mesmo terminando em 21/01. `L:85-86,119`, `B:4511-4525`, `app/ponto/janelas.py:22-45`.

### B13. CCT de hora normal fora da 12x36

Cadastro: empresa CCT, aplicação vigente de PR000573/2026, escala 6x1, vínculo 01/12/2026–31/01/2027, 21h–05h, pausa 21h–22h, previsto 420. Origem e ocupação dos marcos julgadas no dado sintético.

Batidas: 12/01 21:00, 22:00; 13/01 05:00. Pausa confirmada de 21h–22h.

- T = **420**.
- N = **420**.
- NL pela cláusula 10 = **420**.
- HE = HN = **0**.

A cláusula vale de 01/03/2026 a 28/02/2028. A representação atual restrita à flag de 12x36 poderia entregar NL = 480, diferença de **60 minutos legais**. `L:982,990`, `P:1293`, `app/core/regua_cct.py:501-503` [confere na 4].

### B14. Recorte de 24h cruzando duas janelas

Cadastro sintético para a conta temporal: plantão 24x48, empresa CLT, vínculo vigente, marcos 00h–23h, pausa fixa 12h–13h, previsto 1.320, HE autorizada. O juiz entrega o envelope trabalhado até 00h do dia seguinte. A conformidade trabalhista desse modelo de escala específico está [nao verificado].

Batidas: 13/01 00:00, 12:00, 13:00; 14/01 00:00.

- 00h–05h = 300.
- 05h–22h = 1.020 prorrogados.
- 22h–24h = 120, já dentro da extensão.
- União antes da pausa = 1.440.
- T = N = 1.440 − 60 = **1.380**.
- NL = **1.577,142857**.
- HE = 1.380 − 1.320 = **60**, na peça 23h–24h.
- Com cota HE50 = 60, HN50 = **60**.

A faixa 22h–24h entra uma vez. O contrato temporal continua sendo julgado por `vao_da_jornada`, cujo limite de 26h está em `app/ponto/turnos.py:389-404`. A soma de recortes julgados pode ultrapassar 26h sem autorizar a função noturna a zerá-la. `BL:1142`, `P:1759`.

### B15. Dia sem pausa batida, escala marcada para indenizar

Cadastro comum, 14/01/2027, 22h–07h, pausa fixa cadastrada de 60 minutos, previsto 480, `intervalo_indenizavel=True`. Turno fechado.

Batidas: 14/01 22:00; 15/01 07:00.

- Trabalho efetivo = 540.
- Pausa gozada = 0.
- Pausa suprimida = 60.
- T = N = **540**; NL = **617,142857**.
- Limite da HE = 480 + 60 = 540.
- HE = HN = **0**.
- Intrajornada indenizável = 60.

A pausa marcada indenizável permanece no trabalho quando suprimida. É a guarda correspondente ao B1 do laudo anexo x_5. `L:79-80`, `C/regras.py:726-730`, `C/pausa_janela.py:80-85` [confere na 3].

### B16. Pausa confirmada somente por duração

Cadastro: empresa CCT, aplicação e vínculo vigentes, escala comum, prorrogação desligada, fator reduzido mantido, marcos 20h–05h, pausa cadastrada de 60 por duração, previsto 480. Ata confirma a pausa e as pontas; HE autorizada.

Batidas: 15/01 20:00; 16/01 06:00.

- Bruto = 600.
- Pausa sem instante = 60.
- T = BH = **540**.
- Janela noturna 22h–05h = 420.
- Trecho diurno disponível = 120 antes das 22h + 60 depois das 05h.
- Corte manda descontar primeiro da base diurna.
- N = **420**; NL = **480**.
- HE50 = **60**.

Se o desconto consumir 20h–21h, a cauda extraordinária 05h–06h é diurna, HN50 = 0. Se consumir 05h–06h, a cauda dos últimos 60 minutos trabalhados fica 04h–05h, HN50 = 60. Ambas obedecem à prioridade escrita. A escolha residual é a pergunta 2. `app/docs/CORTES.md:1069`, `P:344`, `C/pausa_janela.py:128-138` [confere na 3].

### B17. Jornada em dúvida

Cadastro comum, 16/01/2027, 22h–06h, pausa 02h–03h, previsto 420.

Batida única: 16/01 22:00.

- Existe entrada.
- Saída inexistente.
- Minutos de trecho fechado = 0.
- T, N, NL e HE da jornada completa: **não decididos**, com causa de turno aberto.

A autoridade pode informar que nada ficou fechado. A duração integral da jornada permanece desconhecida. `L:122`, `C/dia_e_pares.py:58-68`, `C/periodo.py:350-354`.

### B18. Troca de vínculo no meio da competência

Cadastro: empresa CCT. Vínculo A, 12x36 com hora de 60 minutos e janela estrita, termina em 14/01/2027. Vínculo B, comum, hora reduzida legal, começa em 15/01/2027. Aplicações convencionais vigentes nas respectivas datas.

Batidas:

- 14/01 22:00; 15/01 02:00, primeiro turno interrompido, sem pausa.
- 15/01 06:00, 08:00, 08:15, 11:00, segundo turno, marcos 06h–11h e pausa 15, previsto 285.
- 19/01 22:00; 20/01 02:00, 03:00, 05:00, jornada seguinte do vínculo B, previsto 360.

Conta:

- Primeiro turno: T = N = NL = **240**, com fator do vínculo A.
- Segundo: T = 120 + 165 = **285**; N = NL = **0**.
- Terceiro: T = N = **360**; NL = **411,428571**.
- HE = HN = **0** nos três.

O vão de quatro horas entre os dois primeiros turnos não autoriza herança de jornada através da troca de vínculo. `L:155`, `C/cadastro.py:40,48-55,89-91`, `T/test_v3_fator_noturno_vinculo.py:50-61` [confere na 4].

### B19. Guarda contra prorrogação inventada

Cadastro: empresa CCT, vínculo vigente, 12x36, prorrogação concedida, fator reduzido mantido, marcos 19h–07h, previsto 660. Os dois blocos pertencem ao mesmo dia julgado, com vão reconhecido sem trabalho.

Batidas: 17/01 19:00, 23:30; 18/01 05:00, 07:00.

- Primeiro bloco = 270 minutos; noturno 22h–23h30 = 90.
- Vão 23h30–05h = 330 sem trabalho.
- Segundo bloco = 120 minutos diurnos.
- T = **390**.
- N = **90**; NL = **102,857142**.
- HE = HN = **0**.

O gatilho da prorrogação exige trabalho efetivo na faixa 00h–05h. Usar somente o envelope produziria prorrogação indevida. `B:1765-1781`, `L:85`.

### B20. Folga-feriado da 12x36 com cláusula de dobra

Cadastro: igual a B11, mas o calendário declara **folga em feriado**, sem autorização humana de HE e com escala certa.

Batidas: 25/12 19:00, 21:00, 22:00; 26/12 07:00.

- T = **660**.
- N = NL = **420**.
- Opção de aplicar diretamente a cláusula: HE100 = 660 e HN100 = 420.
- Opção de exigir autorização da folga: HE100 = HN100 = 0 enquanto ausente a autorização.

O próprio BACKLOG registra que a lei desse encontro entre cláusula ligada e folga-feriado permanece aberta. `BL:3468`, `L:117`, `app/docs/CORTES.md:1004`.

---

## C. Onde se mexe e quem mais lê

### C.1. Contratos atuais de escrita e leitura

Há três caminhos diferentes no código atual.

| Caminho | Escritor ou produtor | Leitores imediatos |
|---|---|---|
| Noturno do v2 | `MotorBase.calcular_noturnas` e `MotorBase._escrever_noturnas`. `M:1100-1136` | `Motor12x36`, `MotorTurnoPartido`, `MotorComercial`; selo `T/test_noturno_sitio_unico.py:107-155`. |
| HE noturna do v2 | `he_noturna` e `MotorBase._aplicar_he_noturna`. `M:442-484,1138-1162` | `C/regras.py:411-415,957-971`, inclusive import local com apelido `_he_not`. |
| Calculador lateral | `noturnas_do_dia`, `noturno_no_par`, `reler`, `do_dia`, `particionar_ft`. `C/regras.py:63-89,418-475,834-841,976-983`, `C/periodo.py:487-512,801-804` | Alimentação, releitura do espelho, c

[truncado em 20000 de 47311 caracteres]

## 31/12 07:17 · sessao 5763b63e2f90 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · leitura · origem=Code

RESUMO: achado | proximo: continuar com guarda por identidade do lote ou da praça e bloqueio do Enter repetido | onde: app/templates/core/partials/_supervisores_script.html:459

## 1. Mesma classe?

**Sim.** As duas leituras encontram a possibilidade de uma ativação repetida atingir postos diferentes após a atualização da tela.

- Primeira leitura, B1. “O segundo clique atrasado recolhe os postos da lista nova”. 
- Segunda leitura, B1. “A repetição do Enter pode então vincular Q”.

Nos dois casos, o pedido nasce com os donos da lista nova e passa pela conferência do servidor. `app/templates/core/partials/_supervisores_script.html:461–463`, `app/colaboradores/services/estrutura.py:331`.

## 2. Quanto afeta?

O dado disponível registra 216 postos ativos e cinco com dono em 29/12. O impacto declarado no aval é de zero colaboradores e zero minutos por competência. A incidência efetiva dos três restos em produção está [nao verificado]. `app/docs/CORTES.md:3953`.

| Resto | Quem e quando | Dano e volta |
|---|---|---|
| Enter segurado após recusa concorrente | Operador com permissão de edição, quando outro operador altera os donos durante a gravação. Frequência [nao verificado]. | Pode vincular os novos postos sem intenção. Desfazer depende de o ato continuar reversível. |
| Clique legítimo descartado | Operador que vincula postos nomeados sucessivamente e recebe `detail > 1`. Frequência [nao verificado]. | Perde uma gravação solicitada, silenciosamente. Resolve-se repetindo o clique. |
| Clique atrasado com `detail=1` | Operador que volta a ativar o botão após a releitura. Frequência e intenção efetiva [nao verificado]. | Pode gravar a lista nova. Desfazer sujeito às mesmas recusas. |

Fontes: `app/core/views_supervisao_campo.py:200`, `app/templates/core/partials/_supervisores_script.html:307–325`, `:459–463`, `app/colaboradores/services/estrutura.py:341–355`.

## 3. O que segura?

**Dois seguram. Um fica em fila.**

A frase decisiva do aval é:

> Seguram o pouso: posto que muda de dono sem alguem mandar; [...] clique perdido; o que funciona no ar e a obra quebrou. [nao verificado]

`app/docs/CORTES.md:3971`.

- **Enter repetido — segura.** Já possível no ar, segundo o dado fornecido. Permanece no caminho da cura do segundo Vincular. `app/templates/core/partials/_supervisores_script.html:321–325`, `:459`.
- **Clique legítimo perdido — segura.** Regressão introduzida pela guarda indiscriminada da volta. Contraria expressamente o item 6 do aval. `app/docs/CORTES.md:3960`, `app/templates/core/partials/_supervisores_script.html:459`.
- **Ativação com `detail=1` — fila.** A prova existente exige que uma nova ativação com essa contagem grave a lista nova. A ocorrência de um gesto involuntário indistinguível dessa ativação está [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:549`.

O PRINCÍPIO confirma os dois primeiros bloqueios ao mencionar “a regressao criada pela volta, o bug provado no caminho da fatia”. `CLAUDE.md:166–171`.

## 4. Menor desenho

A proposta precisa contemplar também o botão da praça. Ele recolhe vários postos, cuja composição pode mudar sem mudar o nome da praça. `app/templates/core/partials/_supervisores_script.html:132`, `:461–463`.

Proponho:

- Retirar a guarda indiscriminada da linha 459.
- Guardar a identidade do último botão coletivo acionado. Para Vincular N, o próprio lote. Para praça, o quadro e o identificador da praça.
- Recusar `detail > 1` quando repetir esse mesmo botão coletivo. Os cliques em postos individuais e em praças distintas seguem normalmente.
- Na escuta de teclado existente, cancelar `Enter` com `repeat` sobre os três tipos de botão de gravação.

Locais de alteração: `app/templates/core/partials/_supervisores_script.html:12`, `:457–463`, `:758`.

Estimativa de sete adições, substituindo a linha de guarda já contabilizada. **41 de 45 linhas de produto**. Medição do desenho implementado [nao verificado].

### Prova dentro das 120 linhas

- Parametrizar a prova existente para executar tanto o sucesso quanto a recusa concorrente. Na recusa, manter o foco, emitir Enter repetido pelo adaptador Chromium e exigir ausência de novo POST. Soltar e apertar novamente deve gravar. `app/core/tests/test_smoke_supervisao_campo.py:549–563`, `:135–159`.
- Na prova dos três postos enfileirados, usar contagens de clique consecutivas, preservando a quarta ativação duplicada e a conferência dos três pedidos. `app/core/tests/test_smoke_supervisao_campo.py:1518–1525`.

Há oito linhas aproveitáveis mediante junções, preservando as afirmações:

| Arquivo e linhas | Economia |
|---|---:|
| `test_smoke_supervisao_campo.py:536–537`, `:539–540` | 2 |
| `test_smoke_supervisao_campo.py:545–546`, `:547–548` | 2 |
| `test_smoke_supervisao_campo.py:554–555` | 1 |
| `test_supervisao_campo.py:828–829`, `:837–838`, `:850–851` — reunir as verificações em comparações de resultados | 3 |

Arquivos em `app/core/tests/`. Saldo projetado de **120 de 120**. RED, prova nova e contagem efetiva [nao verificado].

## 5. Decisão

**CONTINUAR**, com essa volta curta. Reduzir retirando toda a guarda deixaria aberto o segundo Vincular demonstrado na primeira leitura. `app/core/tests/test_smoke_supervisao_campo.py:549–559`.

DECIDIDO PELA LEI `CLAUDE.md:166–171` e `:277–281` | contestável.

Os quatro anexos pedidos por `cat` foram consultados pelo texto fornecido. A existência dos arquivos na cópia e a execução independente das provas estão [nao verificado]. Permanecem registrados os dois mutantes sobreviventes, g2 e n3, conforme o dado fornecido.

PERGUNTAS DE LEI: 0

## 31/12 07:16 · sessao a6e5804c715a · O280 · leitura · origem=Code

RESUMO: achado | proximo: fechar a prova da 3 e da 4, acertar o trabalho da entrada diurna e abrir a fatia 5 com teto estimado de 175/180 produto e 194/200 teste | onde: app/ponto/calculador/pausa_janela.py:112-118

# O280 — Dossiê da fatia 5

**Cópia:** 9468c4fed54be46851d4104917f0ebfe9e6a2b7c, conforme identificação recebida. Os anexos foram lidos pelo texto fornecido. A cópia não contém os arquivos de anexo nem metadados Git que permitam certificar o hash. [nao verificado]

**Limite da obra:** cálculo independente da pontualidade no caminho novo, exercitado pela bateria e pelo DIFF. A autorização está no aval V3-SEGUNDO-BLOCO-3112-0705, combinado com o item 5 do V3-PRIMEIRO-BLOCO-2912-2135. `x_1_aval.txt:5-9`, `x_4_primeiro_bloco.txt:9`, `app/ponto/management/commands/diff_calculador.py:64-86`.

Para encurtar as referências neste dossiê:

- `C/` = `app/ponto/calculador/`
- `M` = `app/ponto/motor_calculo_v2.py`
- `T/` = `app/ponto/tests/`
- `S/` = `app/ponto/services/`
- `L` = `app/docs/LEIS.md`
- `CT` = `app/docs/CORTES.md`
- `P` = `app/docs/PROMPTS.md`
- `BL` = `app/docs/BACKLOG.md`
- `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`

## A. Regras que a fatia fecha

A referência é a lei aplicada aos fatos. A prova do v2 serve para verificar a conservação do caminho que paga. `CLAUDE.md:39-60`, `L:138`. [nao verificado]

### A.1. Regras do mapa

| Nº | Regra e lastro | Motor novo hoje | Entrega da fatia 5 |
|---:|---|---|---|
| 26 | Art. 58 §1 da CLT, tolerância por marcação conforme cadastro. `P:3636` | Empresta a função do v2, com limite de 10 minutos. `C/regras.py:113-116`, `M:2431-2435` | Ler a tolerância vigente do Sindicato. |
| 27 | L-084, duas pontas a mais de 180 minutos recusam o cadastro. `L:118` | Empresta a decisão do v2. `C/regras.py:114,289` | Receber a decisão sobre o dia inteiro e identificar Cadastro x Realidade. |
| 28 | L-085, marcos pertencem à jornada. `L:119` | Ancora pelo dia publicado pelo motor antigo. `C/alimentacao.py:327-337` | Usar diretamente o dia julgado pela fatia 2. |
| 29 | O73/O271, a ida e a volta da pausa comum não são pontas externas do turno. `BL:1579,1776` | Usa proximidade, ocupação de marco e carimbo financeiro herdado. `C/regras.py:274-293` | Usar os papéis julgados, com as pontas próprias de cada período quando a jornada é efetivamente partida. |
| 30 | L-084 e T8, entrada distante sem marco de intervalo tem tratamento específico. `BL:1471-1472` | Retira o marco previsto de entrada. `C/regras.py:278-283` | Conservar a decisão de marco e declarar a causa da impossibilidade de julgar. |
| 31 | L-093, atraso e antecipada limitados ao tempo faltante, com proporção conservada. `L:113`, `P:14` | Empresta o método do v2. `C/regras.py:116,300-304` | Aplicar a conta sobre trabalho real e previsto próprios. |
| 32 | TETO-PAUSA-BATIDA, retirar do previsto a duração cadastrada da pausa elegível que já saiu do trabalhado. `CT:1218-1223` | Recebe a dedução carimbada no período antigo. `C/alimentacao.py:341-346` | Calcular a elegibilidade a partir dos fatos e cadastro das fatias 3 e 4. |
| 33 | Teto temporal, turno aberto e par relâmpago não se julgam por pontualidade. `L:102,122` | A guarda vem do teto importado. `C/regras.py:297-302`, `M:1282-1345` | Propagar o aberto e o par relâmpago julgados, conservando o trabalho fechado. |
| 34 | O304, cópia do mesmo par só conta uma vez. `BL:1813` | A alimentação antiga emite uma tupla por período, inclusive cópias. `C/alimentacao.py:295-347` | Eliminar a cópia antes de calcular trabalho, desvios, tolerância e créditos. |
| 41 | Crédito parcial abate atraso no próprio dia. `S/credito_parcial.py:1-10,86-97` | O cálculo da pontualidade deixa o crédito sem período à lavratura. `C/regras.py:203-208` | Entregar atraso bruto julgado, crédito utilizado e atraso líquido. |
| 63 | O316 item 4, par de zero ou um minuto é marca sobrando. `BL:1825` | A fatia 2 já chama a autoridade de formação. `C/dia_e_pares.py:53-68` | Completar a prova de ponta a ponta, inclusive a ausência de desconto indevido. |
| 64 | Art. 58 §1 e Súmula 366, tolerância diária conforme cadastro. `P:3636`, `B:3435-3443` | O teto diário antigo está declarado, sem leitor financeiro. `T/test_f0_conformidade.py:163-213` | Somar as variações das marcações julgadas do dia e aplicar o limite diário cadastrado. |

As regras 38, 39 e 40 fornecem condições para o abono e a justificativa. A fatia 5 consome somente fatos aprovados e seus efeitos sobre as pontas. A lavratura completa do abono fica na fatia 10. `S/dia_pago.py:386-421`, `CT:890`, `x_2_mapa.md:266-415`.

As regras 47 e 48 fornecem a régua vigente ao cálculo da tolerância. [confere na 4] `C/cadastro.py:40-54,86-91`.

### A.2. Os seis lugares do contrato

| Lugar | Origem atual | Resposta no motor novo |
|---|---|---|
| 304.1 | Consulta de marcos pela data da entrada efetiva. `M:2478` | Marcos do cadastro do dia julgado. `C/cadastro.py:48-74` [confere na 4] |
| 304.2 | Entrada prevista construída pela data civil. `M:2518` | Marco absoluto encadeado no dia da jornada. `app/escala/utils.py:331-354` |
| 304.3 | Volta do intervalo consultada pela data civil. `M:2543` | Papel da marca e ocupação do marco daquela jornada. `app/escala/utils.py:400-441` |
| 304.4 | Escolha da véspera pela hora da entrada. `M:2623` | Dia já atribuído pelo juiz. `C/dia_e_pares.py:37-43` |
| 304.5 | Escolha da data civil da entrada. `M:2625` | Mesmo dia julgado, com encadeamento dos marcos. `app/escala/utils.py:331-354` |
| 305 | Saída prevista ancorada pela data civil da entrada. `M:2635-2637` | Fim previsto da jornada, inclusive quando a hora final coincide com a inicial em plantão de 24 h. `app/escala/servico_jornada.py:104-111` |

### A.3. Tolerância e vigência

Os dois campos são:

- `Sindicato.tolerancia_marcacao_min`. `app/core/models.py:62-63`.
- `Sindicato.tolerancia_dia_min`. `app/core/models.py:64-65`.

**O caminho de leitura está praticamente pronto na fatia 4.**

1. Eleger o vínculo do dia pela célula e pela vigência. `C/cadastro.py:34-40`.
2. Ler a praça do posto desse vínculo. `app/core/regua_cct.py:391-402`.
3. Resolver a aplicação de convenção da empresa, praça e vigência da data, com a precedência já estabelecida. `app/core/regua_cct.py:240-249,276-294`.
4. Receber os dois campos em `CadastroDia.parametros`. `C/cadastro.py:51-54,91`. [confere na 4]

Empresa CLT, empresa sem regime declarado ou CCT sem aplicação aplicável recebe a régua legal. Empate de convenções também recebe o piso legal e a causa cadastral. `app/core/regua_cct.py:419-440`, `C/cadastro.py:69-70`. [confere na 4]

O valor ausente ou vazio usa `REGUA_LEGAL`, cujos valores são 5 e 10. A normalização precisa ocorrer no caminho novo, pois a leitura atual com `getattr` preserva um eventual zero ou `None` no objeto. `app/core/regua_cct.py:51-52,441`, `P:3636`.

O corte de 07/12 substitui o teto de 20 minutos do O316. Um valor maior expressamente cadastrado e válido segue a convenção aplicável. `P:3636`, `BL:1825`, `app/core/models.py:62-65,84-87`.

### A.4. O73 — quem produz o valor emprestado

O produtor é `MotorBase.calcular_mes`. Agrupa os períodos normais por dia, ordena as entradas e, quando o cadastro não declara marcos internos, conserva o atraso do primeiro período e a antecipada do último. `M:3129-3184`.

O teto grava o resultado financeiro final em `_pontas_parcial`. A alimentação transporta esse par de valores, inclusive os abatimentos já realizados. O calculador reconhece o caso O73 e utiliza esses valores prontos. `M:1437-1440`, `C/alimentacao.py:338-346`, `C/regras.py:234-236,289-302`.

A pergunta é **qual batida responde pela entrada do trabalho e qual responde pela saída**. O corte O73 responde pelas pontas externas quando o meio é pausa sem horário declarado. O turno partido tem marcos próprios para seus dois períodos. `BL:1579`, `M:3138-3141,3476-3549`.

O caminho novo tem os blocos, pares, abertos, marcas e dia julgado. A pontualidade deverá receber essa geometria, usar a ocupação dos marcos e calcular o desconto desde o começo. `C/dia_e_pares.py:14,37-69`, `app/escala/utils.py:617-659`.

### A.5. Créditos e ordem da conta

| Fonte existente | O que representa | Uso na pontualidade |
|---|---|---|
| Ausência integral aprovada | Dia explicado por ausência que abona. `app/ponto/turnos.py:2946-2963` | Zera o desconto do dia. |
| Parcial com período | `Ausencia.hora_ini/hora_fim`, além da situação aprovada. `app/ponto/models.py:765-781,819-830` | Abate a ponta efetivamente coberta, pela união dos períodos. `P:3031` |
| Parcial sem período | Minutos declarados em ausência parcial paga. `S/credito_parcial.py:14-50` | Abate exclusivamente o atraso restante do próprio dia. `S/credito_parcial.py:86-97` |
| Ata | Papéis das batidas, períodos e confirmação de fatos. `C/dia_e_pares.py:34-37`, `C/pausa_janela.py:34-41` | Alimenta a geometria e o trabalho comprovado. [confere na 3] |
| HE autorizada | Decisão vigente por dia, com distinção entre recusa, silêncio e consulta indisponível. `C/dia_e_pares.py:85-99` | Alimenta a janela e a base efetiva. Os minutos trabalhados participam uma vez do teto. [confere na 3] |
| Compensação pelo próprio trabalho | Tempo efetivamente trabalhado que reduz o déficit diário. `L:113`, `P:14` | Disso resulta o teto da L-093. |
| Compensação convencional | Campos de acordo e janela semanal/mensal no Sindicato. `app/core/models.py:68-72` | Estão declarados sem implementação de compensação. `app/core/regua_cct.py:83-84` |

A ordem da conta é:

1. Definir dia, previsto, papéis, fechamento dos pares e ausência integral. `L:75,119,121-122`.
2. Eliminar cópias e apurar as pontas que podem ser julgadas. `BL:1579,1813`.
3. Aplicar L-084 e tolerância por marcação e dia. `L:118`, `P:3636`.
4. Abater das pontas a união da cobertura dos abonos parciais com período. `P:3031`, `M:486-510`.
5. Limitar o resultado pelo teto da L-093, considerando a dedução específica da pausa por duração. `L:113`, `CT:1221`.
6. Abater o crédito sem período do atraso residual. `S/credito_parcial.py:86-97`, `S/dia_pago.py:278-285`.

Uma parcial com período fica excluída do crédito solto. A sobreposição de dois períodos de abono cobre cada minuto uma vez. `S/credito_parcial.py:34-69`, `M:486-510`.

A parcial da madrugada deve ser lida pelos instantes da sua data civil e aplicada à jornada que o juiz publicou. O corte já respondeu essa questão. `P:3074`, `BL:1358`. [nao verificado]

### A.6. Achado da fatia 3 que precede a soma

O caso 08 da bateria contém atualmente:

- Marco 08:00–17:00.
- Trabalho apresentado de 540 minutos.
- Base de 520 minutos.
- Entrada bloqueada de 20 minutos.

`B:6634`, `C/pausa_janela.py:112-118`. [confere na 3]

Pela L-097, o trabalho do turno previsto que não cruza a meia-noite começa no marco aplicável da janela. O resultado desse caso deve ser **520 minutos de trabalho**, com 20 minutos fora da entrada registrados separadamente. `L:117`.

Há uma distinção indispensável para a fatia 5. O teto da L-093 usa o **trabalho real anterior à janela**, por força do corte de 01/10. Nesse exemplo, são 540 minutos para o teto. `P:14`, `CT:1015`.

A correção fica no produtor `pausa_e_janela_dos_julgados`, nos segmentos e minutos publicados em `C/pausa_janela.py:112-138`. É preciso conferir também a distribuição da pausa sem instante, para conservar as somas.

Cabe no orçamento estimado da fatia 5. Preferencialmente, a fatia 3 entrega essa correção antes da sua prova final. Se a receber ainda aberta, a primeira alteração da fatia 5 será nesse produtor, antes da pontualidade. [confere na 3] [nao verificado]

---

## B. Casos escritos pela regra

São casos sintéticos. Os resultados abaixo são contas de papel, ainda sem execução. [nao verificado]

**Cadastro comum N**, salvo indicação diferente:

- Dia D = 15/12/2026.
- Escala 5x2, trabalho declarado das 08:00 às 17:00, pausa das 12:00 às 13:00.
- Previsto líquido de 480 minutos.
- Vínculo vigente de 01/12/2026 a 31/01/2027.
- Empresa CLT, sem Sindicato aplicável, tolerância 5/10.
- Janela de HE ativa, sem autorização, ausência ou crédito.

A fonte do previsto e dos marcos é o cadastro da jornada. `L:75,119`, `C/cadastro.py:72-86`. [confere na 4]

Nas contas, **A** é atraso, **S** é saída antecipada e **R** é trabalho real para o teto.

### B01 — Cinco minutos

Cadastro N. Batidas D: 08:05, 12:00, 13:00, 17:00.

- R = 235 + 240 = 475.
- A bruto = 5.
- 5 está dentro da tolerância.
- **A = 0, S = 0.**

`P:3636`, `B:3438-3443`.

### B02 — Seis minutos

Cadastro N. Batidas D: 08:06, 12:00, 13:00, 17:00.

- R = 234 + 240 = 474.
- A bruto = 6.
- Teto = 480 − 474 = 6.
- **A = 6, S = 0.**

`P:3636`, `L:113`.

### B03 — Dez minutos no dia

Cadastro N. Batidas D: 08:05, 12:00, 13:00, 16:55.

- R = 235 + 235 = 470.
- Variações = 5 + 5 = 10.
- As duas condições da tolerância são atendidas.
- **A = 0, S = 0.**

`P:3636`, `B:3438-3443`.

### B04 — Onze minutos no turno partido

Cadastro D: escala partida 5x2, marcos 08:00–12:00 e 15:00–19:00, vão declarado de 180 minutos, previsto 480. Sindicato e vínculo do cadastro comum.

Batidas D: 08:03, 11:57, 15:03, 18:58.

- R = 234 + 235 = 469.
- Variações = 3 + 3 + 3 + 2 = 11.
- Cada marcação está dentro de 5. O dia ultrapassa 10.
- Teto = 480 − 469 = 11.
- **A = 6, S = 5.**

`P:3636`, `B:3438-3443`, `app/escala/servico_jornada.py:130-156`, `M:3476-3549`.

### B05 — Virada do mês e 05:00 exatas

Escala noturna 22:00–05:00, pausa 01:00–02:00, previsto 360, vínculo e Sindicato do cadastro comum.

Batidas: 31/12/2026 22:06, 01/01/2027 01:00, 02:00, 05:00.

- Jornada = 31/12/2026.
- R = 174 + 180 = 354.
- A = 6.
- Teto = 360 − 354 = 6.
- Saída exatamente no marco.
- **A = 6, S = 0 no dia 31/12.**

`L:113,119`, `P:3636`.

### B06 — Mudança de vínculo dentro do mês

Empresa CCT. Escala 08:00–12:00, previsto 240, sem pausa.

- Vínculo V1 de 01/12 a 15/12, sem convenção aplicável, tolerância 5/10.
- Vínculo V2 a partir de 16/12, outra praça, convenção aplicável com tolerância expressa 8/12.

Batidas 15/12 e 16/12: 08:06, 12:00 em cada dia.

- R = 234 em cada dia.
- 15/12: 6 excede 5. **A = 6.**
- 16/12: 6 está dentro de 8. **A = 0.**
- S = 0 nos dois dias.

`app/core/models.py:62-65`, `app/core/regua_cct.py:276-294,391-441`, `L:155`. [confere na 4]

### B07 — Cópia do par e teto que mascara defeito

Cadastro N. Batidas D: 08:09, 12:00, 13:30, 17:00. O mesmo par 08:09–12:00 chega duas vezes pela alimentação.

- R = 231 + 210 = 441.
- A bruto de uma única entrada = 9.
- Teto = 480 − 441 = 39.
- **A = 9, S = 0.**

Uma implementação que some a cópia gera 18 de atraso, ainda abaixo do teto de 39. O caso distingue a eliminação da cópia do simples exercício do teto. `BL:1813`, `L:113`.

### B08 — Um minuto, relâmpago e sua fronteira

Escala 08:00–12:00, previsto 240, sem pausa, Sindicato e vínculo comuns. Três variações da mesma fronteira:

- D, 08:00–08:01: não forma par, **R = 0**, pendência de marca sobrando.
- D, 08:00–08:06: R = 6, **pontualidade não julgada**.
- D, 08:00–08:07: R = 7, teto = 233, **A = 0, S = 233**.

`BL:1825`, `app/ponto/turnos.py:111-138`, `app/ponto/management/commands/detectar_par_relampago.py:13-15`, `T/test_par_relampago_nao_se_julga.py:46-96`, `L:113`.

### B09 — Três parciais e crédito solto

Cadastro N. Batidas D: 08:25, 12:00, 13:00, 16:20.

Parciais aprovadas:

- 08:00–08:15.
- 16:20–16:40.
- 16:30–16:50.
- Mais 8 minutos de parcial sem período.

Conta:

- R = 215 + 200 = 415.
- Pontas brutas = A25 e S40.
- Cobertura de entrada = 15. Restam 10.
- União da cobertura de saída = 30. Restam 10.
- Teto = 480 − 415 = 65.
- Crédito solto utilizado = 8, exclusivamente sobre o atraso.
- **A = 2, S = 10.**

`P:3031`, `S/credito_parcial.py:34-69,86-97`, `L:113`.

### B10 — Cauda trabalhada e HE autorizada

Cadastro N. Batidas D: 08:20, 12:00, 13:00, 17:20.

- R = 220 + 260 = 480.
- A bruto = 20.
- Teto = 480 − 480 = 0.
- **A = 0, S = 0.**

Sem autorização, a base da janela é 460 e há 20 minutos de cauda fora dela. Com autorização, a base é 480. O trabalho real para a pontualidade é 480 nas duas condições. `L:117`, `P:14`.

### B11 — Entrada antecipada diurna: caso contra a cura ingênua

Cadastro N. Batidas D: 07:40, 12:00, 13:00, 16:25. Os 20 minutos antes do marco estão bloqueados pela janela.

- Trabalho da rubrica = 240 + 205 = 445.
- Entrada fora da janela = 20.
- R para a L-093 = 445 + 20 = 465.
- S bruto = 35.
- Teto = 480 − 465 = 15.
- **A = 0, S = 15.**

Somar novamente os 20 minutos a R produziria 485 e apagaria indevidamente o desconto. Usar somente a base produziria desconto de 35. `L:113,117`, `P:14`, `CT:1015`.

### B12 — Dia com dúvida e turno aberto

Cadastro N. Batidas D: 08:00, 12:00, 13:00. Sem saída final.

- Trabalho fechado comprovado = 240.
- A última entrada permanece aberta.
- **Pontualidade pendente, sem desconto julgado.**

`L:102,122`, `C/dia_e_pares.py:58-68`.

### B13 — Duas pontas distantes

Cadastro N. Batidas D: 12:00, 16:00, 17:00, 21:00. Pausa factual de 60 minutos reconhecida.

- Distância da entrada = 240.
- Distância da saída = 240.
- R = 240 + 240 = 480.
- **A = 0, S = 0, com causa Cadastro x Realidade.**

`L:118`. A existência da causa é parte da resposta esperada, mesmo com teto zero.

### B14 — Pausa por duração que altera o teto

Escala contínua 08:00–17:00, pausa por duração de 60 minutos, sem marcos internos. Grade fornece previsto bruto de 540, DNA com intervalo livre, jornada normal única fechada, pausa efetivamente descontada. Sindicato e vínculo comuns.

Batidas D: 08:10, 12:00, 12:30, 16:40.

- R = 230 + 250 = 480.
- Pontas brutas = A10 e S20.
- Previsto para o teto = 540 − 60 = 480.
- Teto = 480 − 480 = 0.
- **A = 0, S = 0.**

O mutante que esquecer a dedução cobrará 30. `CT:1218-1223`. [confere na 3] [confere na 4]

### B15 — Ausência integral com trabalho registrado

Cadastro N. Ausência de tipo abonador integral aprovada para D. Batidas D: 08:30, 12:00, 13:00, 17:00.

- R = 210 + 240 = 450.
- Pontualidade dispensada pela ausência integral.
- **A = 0, S = 0.**
- Trabalho conservado = 450. Parcela descobrindo o previsto = 30.

`app/ponto/turnos.py:2946-2958`, `P:1512`, `CT:890`.

### B16 — Crédito de outro dia e compensação convencional

Cadastro N, salvo empresa CCT com acordo de compensação declarado e tolerância 5/10.

Batidas D: 08:30, 12:00, 13:00, 17:00. Parcial sem período de 50 minutos aprovada para 16/12.

- R = 450.
- A = 30.
- Teto = 30.
- Crédito utilizado de outro dia = 0.
- **A = 30, S = 0.**

Se existir saldo autorizado de compensação de 20 minutos de outra jornada, seu uso como abatimento autônomo depende da pergunta I.1. A alternativa daria A = 10. `S/credito_parcial.py:86-97`, `app/core/regua_cct.py:83-84`. [nao verificado]

### B17 — Uma ponta distante

Escala contínua 08:00–18:00, pausa declarada 15:00–16:00, previsto 540. Sindicato e vínculo comuns.

Batidas D: 12:00, 15:00, 16:00, 18:00.

- R = 180 + 120 = 300.
- A bruto = 240, saída no horário.
- Teto = 540 − 300 = 240.
- **A = 240, S = 0.**
- Cadastro x Realidade pela L-084 = ausente.

`L:113,118`, `BL:1471-1472`.

### B18 — Dia sem pausa gozada

Cadastro N, com intervalo indenizável. Batidas D: 08:11, 17:00, jornada fechada.

- R = 529.
- A bruto = 11.
- Teto = max(0, 480 − 529) = 0.
- **A = 0, S = 0.**

A pausa devida permanece para a conta de intrajornada da fatia 6. `L:79-82,113`, `C/pausa_janela.py:80-82`. [confere na 3]

### B19 — Abono na madrugada de outra data civil

Escala 20:00–08:00, pausa prevista 04:00–05:00, indenizável, previsto 660. Vínculo de 01/12/2026 até 31/01/2027, tolerância 5/10.

Batidas 31/12/2026 20:00 e 01/01/2027 02:00. Parcial aprovada datada de 01/01, das 02:00 às 04:00.

- Jornada = 31/12/2026.
- R = 360.
- S bruto = 360.
- Parcial cobre 120.
- S restante = 240.
- Teto = 660 − 360 = 300.
- **A = 0, S = 240.**

`P:3031,3074`, `BL:1358`, `L:113,119`.

### B20 — O73 sem marcos internos de pausa

Escala contínua 08:00–17:00, pausa por duração cadastrada de 60 minutos, previsto bruto 540, pausa elegível para a dedução do teto

[truncado em 20000 de 39400 caracteres]

## 31/12 07:15 · sessao 079706bc714e · O280 · leitura · origem=Code

RESUMO: achado | proximo: responder as perguntas de lei e conferir a alimentação das fatias 3 e 4; estimativa integral de 154 linhas de produto e 192 de teste, acima do teto | onde: app/ponto/calculador/pausa_janela.py:49-77

# O280 — Dossiê da fatia 6

O principal impedimento é que a fatia 3 entrega pausas por bloco, mas escolhe o cadastro uma vez por dia. A fatia 4 também entrega um único vínculo e uma única convenção por pessoa e dia. Assim, falta a atribuição necessária para calcular dois blocos sujeitos a cadastros diferentes na mesma data. `app/ponto/calculador/pausa_janela.py:49-77`, `app/ponto/calculador/cadastro.py:40-48` [confere na 3] [confere na 4].

Os anexos foram lidos do texto fornecido, pois seus arquivos não existem na cópia. A identidade Git da cópia, a aprovação dos testes e os números atuais de produção permanecem [nao verificado]. [nao verificado]

## A. Regras que a fatia fecha

As abreviações abaixo identificam arquivos da cópia.

- **P** — `app/ponto/calculador/periodo.py`
- **R** — `app/ponto/calculador/regras.py`
- **PJ** — `app/ponto/calculador/pausa_janela.py`
- **CD** — `app/ponto/calculador/cadastro.py`
- **L** — `app/docs/LEIS.md`
- **PR** — `app/docs/PROMPTS.md`
- **Bateria** — `app/ponto/tests/test_o280_bateria_da_lei.py`

| Regra do mapa | Lei escrita | Motor novo na cópia | Entrega da fatia |
|---|---|---|---|
| **7. Recorte da pausa** | L-032 e DOIS-DAS-OITO, descontar somente o pedaço alcançado. L:82, PR:3990 | PJ:27-32,112-118 já separa a pausa integral da pausa dentro da base da HE. [confere na 3] | Consumir os dois recortes julgados. |
| **8. Pausa batida em jornada curta** | Art. 71, §2, e L-032. Bateria:3708-3730, L:82 | P:353-358 retira a pausa pelos segmentos. PJ:91-116 também fornece trabalho sem pausa reconhecida. [confere na 3] | Conservar o desconto independentemente da família de escala e do gatilho da indenização. |
| **9. Pré-assinalada** | L-031, L-032 e INTERVALO-RESPONDE-DESENHO. L:79-82, PR:4175,4201 | P:345-361 e R:884-894 ainda recebem indenização pronta. PJ:80-88 já prepara a pausa fixa. [confere na 3] | Fixa confirmada, não marcada, desconta e indeniza zero. Marcada sem batida conserva trabalho e indeniza o devido. |
| **10. Pausa devida** | Cadastro e piso do art. 71, ressalvada a cláusula própria da CCT. `app/docs/BACKLOG.md:1775`, PR:1221-1222, L:80,961 | P:196-210 e R:889-893 calculam o máximo. CD:76-86 já recebe o intervalo pelo leitor cadastral com data. [confere na 4] | Uma determinação do devido por jornada, usando o cadastro aplicável e a faixa legal correta. |
| **11. Duração que determina a pausa** | O270, art. 71, §§1 e 4. PR:1221-1222 | P:329-332 e R:891 impedem indenização quando a base líquida não supera 360 minutos. | Cumprir também a faixa acima de 240 até 360. Resolver as bases concorrentes explicitadas em I. |
| **12. Tolerância da supressão** | L-031, complemento de 21/12. Até 10 minutos, zero. Acima de 10, todo o suprimido. L:80, `app/docs/CORTES.md:1209` | P:332 e R:852,892 aplicam o limiar em corpos distintos. | Uma conta na porta nova, conservando segundos até depois da comparação. |
| **13. Devolução ao limite da HE** | BUG-HE-INTRA-DOBRADA manda devolver a pausa suprimida **indenizada** que o previsto líquido retirou. PR:215 | P:390-420 e R:898-902 já aplicam `previsto + min(indenizado, declarado)`. | Entregar essa devolução como resultado da conta única, para a fatia 8 consumir. |
| **35. Cadastro que não descreve o dia** | L-084 conserva o trabalho e acusa Cadastro x Realidade. L:118 | PJ:65-68,80 impede a pré-assinalação nesse cenário. [confere na 3] | Conservar o trabalho e a pendência. A ausência de confirmação precisa chegar explicitamente à indenização. |
| **46. Dia misto** | FOLGA-TRABALHADA-NAO-APAGA-RUBRICA garante intra na folga trabalhada. PR:299 | R:845-895 calcula a intra em ramos que podem apagar a parcela da folga. | Calcular as parcelas com seus respectivos cadastros e conservar a soma. |

### A.1. Decisões já escritas

- **DECIDIDO PELA LEI L-031 e O49:** a pausa de escala marcada como indenizável, ausente das batidas, permanece no trabalho e gera indenização. A opção de 19/12 foi revogada em 21/12, conforme o anexo x_5. O texto vigente encontra respaldo em L:79-80, PR:4175 e `app/docs/BACKLOG.md:1529`. O registro antigo em `app/docs/CORTES.md:1072` está desatualizado frente à revogação fornecida.

- **DECIDIDO PELA LEI O270:** até 240 minutos, piso zero. Acima de 240 até 360 inclusive, piso de 15. Acima de 360, piso de 60, observada a CCT aplicável. `app/escala/models.py:10-24`, PR:1221-1222.

- **DECIDIDO PELA LEI O270 e BLOCO-CONFERIDO-ITENS-1-2-4:** uma duração declarada de 60 minutos em jornada de seis horas continua valendo 60 enquanto o administrador não corrige o cadastro. O leitor `intervalo_cadastrado` determina o valor. PR:1222,3698.

- **DECIDIDO PELA LEI L-031:** a redução convencional para 30 minutos, mediante o ajuste exigido pela cláusula, produz devido de 30 minutos. A CCT PR000251/2026, cláusula 35, está registrada em L:80,961. A comprovação operacional desse ajuste permanece [nao verificado].

- **DECIDIDO PELA LEI L-131:** numa jornada dividida por vários intervalos reconhecidos, o déficit indenizado acompanha o período posterior ao último vão. L:154.

- **DECIDIDO PELA LEI INTERVALO-DUAS-LACUNAS:** na pausa declarada por duração, sem instante determinado, o desconto sai primeiro da base e do trecho diurno. `app/docs/CORTES.md:1069`.

### A.2. Precisão dos segundos

A soma dos segmentos usa `total_seconds()/60`. O limiar de dez minutos deve receber o valor integral dessa conta. `app/ponto/calculador/nucleo.py:123-136`, L:80.

| Pausa devida | Pausa gozada | Supressão | Indenização |
|---:|---:|---:|---:|
| 60 | 50min00s | 10 | 0 |
| 60 | 49min59s | 10min01s | 10min01s |

Arredondar 49min59s para 50 antes de aplicar a tolerância apaga toda a indenização da segunda linha. L:80.

Há também uma fronteira na escolha do piso. O v2 converte a duração bruta sem previsto para inteiro, enquanto a tabela do art. 71 aceita minutos fracionários. Uma duração de 360min01s pode, assim, cair indevidamente na faixa de 360. `app/ponto/motor_calculo_v2.py:2188`, `app/escala/models.py:17-24`.

## B. Os casos pela regra

Todos os casos abaixo são sintéticos. Os minutos esperados são contas de papel. A execução permanece [nao verificado].

**Cadastro comum**, salvo alteração expressa em cada caso

- Data 14/12/2026, horário local, vínculo de 01/12/2026 sem data final, posto A.
- Empresa CLT, sem CCT aplicável, sindicato com tolerâncias de 5 por marcação e 10 por dia.
- Comercial 5x2, marcos 08:00–17:00, pausa fixa 12:00–13:00, previsto 480, intervalo descontado no previsto 60, marca de indenizável desligada.
- Célula e ata confirmadas, dia de trabalho, HE autorizada quando necessária.

Esse cadastro de referência segue as fontes de `app/escala/models.py:10-24,159-166`, `app/core/models.py:62-67` e `app/docs/PROMPTS.md:3636`.

Nas contas, **T** é trabalho, **G** é pausa gozada ou pré-assinalada descontada, **D** é pausa devida, **S** é supressão e **I** é indenização. A devolução ao limite da HE é `min(I, pausa já descontada no previsto)`. PR:215, L:80, `app/escala/utils.py:2395-2427`.

### B01 — Quatro horas exatas

Cadastro comum, alterado para marcos 08:00–12:00, sem pausa declarada, previsto 240.

Batidas de 14/12: E 08:00, S 12:00.

- T = 240.
- D = 0.
- I = 0.

`app/escala/models.py:17-24`, PR:1221-1222.

### B02 — Seis horas exatas, sem pausa declarada

Cadastro comum, marcos 08:00–14:00, previsto 360, modo fixo sem intervalo declarado, marca indenizável ligada.

Batidas de 14/12: E 08:00, S 14:00.

- T = 360.
- D = 15.
- G = 0.
- S = 15.
- I = 15.

Este caso derruba tanto o portão antigo de seis horas quanto a leitura indiscriminada do valor padrão de 60. PR:1221-1222, `app/ponto/juiz_batida.py:136-164`, Bateria:3732-3777.

### B03 — Seis horas com duração expressamente cadastrada de 60

Cadastro B02, alterado para intervalo por duração de 60, indenizável.

Batidas de 14/12: E 08:00, S 14:00.

- T = 360.
- D = máximo de 60 cadastrado e 15 de piso = 60.
- G = 0.
- I = 60.
- O cadastro de 60 minutos segue para confirmação.

PR:1222,3698, `app/docs/BACKLOG.md:1775`.

### B04 — Duração real acima de seis horas por um segundo

Cadastro B01, previsto 240, HE expressamente autorizada, marca indenizável ligada.

Batidas de 14/12: E 08:00:00, S 14:00:01.

- T = 360min01s.
- Pela duração efetiva autorizada, D = 60 e I = 60.
- Pelo previsto de 240 minutos, D = 0 e I = 0.

A tabela legal está decidida. A escolha da base neste cenário vai à pergunta I.3. `app/escala/models.py:17-24`, PR:1222, P:199-203.

### B05 — Pré-assinalada fixa parcialmente alcançada

Cadastro comum, alterado para marcos 10:00–20:00, pausa 18:00–19:00, previsto 540, ata confirmando as pontas efetivamente trabalhadas.

Batidas de 14/12: E 10:00, S 18:20.

- Envelope = 500.
- Pausa alcançada = 20.
- T = 500 − 20 = 480.
- I = 0 pela pré-assinalação elegível.

PR:3990,4201. Há caso correspondente da alimentação da fatia 3 na Bateria:6636-6640. [confere na 3].

### B06 — Fixa marcada como indenizável, sem batida

Cadastro comum, marca indenizável ligada.

Batidas de 14/12: E 08:00, S 17:00.

- T = 540.
- G = 0.
- D = 60.
- I = 60.
- Limite da HE = 480 + 60 = 540.
- Excedente = 0.

L:79-80, PR:215, anexo x_5.

### B07 — Pausa batida de 20 minutos

Cadastro comum, marca indenizável desligada.

Batidas de 14/12: E 08:00, S 12:00, E 12:20, S 17:00.

- T = 540 − 20 = 520.
- D = 60.
- S = 60 − 20 = 40.
- I = 40.
- Limite da HE = 480 + 40 = 520.

A flag não impede a indenização da pausa efetivamente batida a menor. L:80, PR:215.

### B08 — Duas pausas, cinco minutos suprimidos em cada uma

Cadastro comum, duas pausas fixas de 11:00–11:30 e 14:00–14:30, previsto 480.

Batidas de 14/12: E 08:00, S 11:00, E 11:25, S 14:00, E 14:25, S 17:00.

- G = 25 + 25 = 50.
- T = 540 − 50 = 490.
- S = 5 + 5 = 10.
- I = 0.
- Devolução ao limite da HE = 0. Excedente aritmético antes da tolerância da HE = 10.

L:80,154, `app/docs/CORTES.md:1209`, PR:215.

### B09 — Duas pausas, cinco e seis minutos suprimidos

Cadastro B08.

Batidas de 14/12: E 08:00, S 11:00, E 11:25, S 14:00, E 14:24, S 17:00.

- G = 25 + 24 = 49.
- T = 491.
- S = 5 + 6 = 11.
- I = 11, atribuída ao período posterior ao último intervalo.
- Limite da HE = 480 + 11 = 491.

Este caso quebra uma conta que tolera cada intervalo isoladamente. L:80,154.

### B10 — Um segundo acima da tolerância

Cadastro comum.

Batidas de 14/12: E 08:00:00, S 12:00:00, E 12:49:59, S 17:00:00.

- G = 49min59s.
- T = 490min01s.
- S = 10min01s.
- I = 10min01s, ou 10,016666… minutos.

L:80, `app/ponto/calculador/nucleo.py:123-136`.

### B11 — 12x36 trabalhado somente em parte

Cadastro comum, alterado para 12x36, marcos 07:00–19:00, pausa 12:00–13:00, previsto 660.

Batidas de 14/12: E 09:30, S 12:00, E 13:00, S 15:00.

- Envelope = 330.
- G = 60.
- T = 270.
- I = 0.

A pausa deve sair mesmo nessa duração curta. L:82, Bateria:3708-3730.

### B12 — 12x36, bruto maior que seis horas e líquido de seis horas

Cadastro de 12x36, marcos normais 07:00–19:00, escala sem pausa expressamente declarada, indenizável, dia julgado como folga trabalhada. Previsto zero.

Batidas de 14/12: E 07:00, S 10:00, E 10:30, S 13:30.

- Bruto = 390.
- G = 30.
- T = 360.
- Pelo bruto, D = 60, S = 30, I = 30.
- Pelo líquido, D = 15, S = 0, I = 0.

Pergunta I.2. L:79-80,85,964, PR:299, P:199-203.

### B13 — Dia misto, normal pré-assinalado e folga trabalhada

Cadastro normal 6x1, marcos 07:00–14:00, pausa 11:00–12:00, previsto 360, não indenizável. Segundo bloco julgado como folga trabalhada, sem pré-assinalação.

Batidas de 14/12: E 07:00, S 14:00; E 15:00, S 22:00.

- Normal: T = 420 − 60 = 360, I = 0.
- Folga: T = 420, D = 60, G = 0, I = 60.
- T total = 780.
- I total = 60.

O vão de 14:00–15:00 separa os blocos julgados. PR:299, `app/ponto/tests/test_v3_intra_dia_misto.py:3-7,50-79`.

### B14 — Dia misto com dois postos e duas convenções

Cadastro hipotético por bloco. Empresa CCT, posto A com convenção vigente de intervalo de 60 e posto B com PR000251/2026, ajuste de 30 minutos válido na data. Marcos do primeiro bloco 07:00–14:00, pausa 10:00–11:00. Segundo bloco 15:00–22:00, pausa 18:00–18:30. Ambos em 14/12, atribuição de vínculo confirmada por bloco como premissa do teste. [nao verificado]

Batidas de 14/12: E 07:00, S 10:00, E 10:55, S 14:00; E 15:00, S 18:00, E 18:24, S 22:00.

- Bloco A: T = 420 − 55 = 365, S = 60 − 55 = 5.
- Bloco B: T = 420 − 24 = 396, S = 30 − 24 = 6.
- T total = 761.
- S total = 11.
- Pela tolerância diária conjunta, I = 11. Pela tolerância separada por jornada, I = 0.

Caso de lei I.4–I.6. A possibilidade de entregar essa atribuição pelos cadastros da cópia permanece [nao verificado]. L:80,961, CD:40-48,91.

### B15 — Dois blocos de cinco horas

Cadastro comercial, dois blocos distintos já julgados, com marcos 07:00–12:00 e 14:00–19:00, sem pausa declarada, indenizáveis. Posto A e posto B, com piso legal aplicável.

Batidas de 14/12: E 07:00, S 12:00; E 14:00, S 19:00.

- T = 300 + 300 = 600.
- Pela duração de cada jornada, D = 15 + 15 = 30, I = 30.
- Pela soma diária, D = 60, I = 60.

O vão de duas horas entre jornadas independentes não constitui gozo de intrajornada pelo próprio fato de existir. Bateria:3865-3882. A escolha do piso agregado é a pergunta I.1.

### B16 — Pausa por duração, virada do ano e 05:00 exatas

Cadastro 6x1, marcos 21:00–05:00, pausa de 60 por duração, não indenizável, ata confirmada, corte da competência no dia 21.

Batidas: 31/12/2026 E 21:00; 01/01/2027 S 05:00.

- Envelope = 480.
- Desconto por duração = 60.
- T = 420.
- I = 0.
- Dia da jornada = 31/12/2026, competência 01/2027.
- Todo o desconto pertence à mesma jornada. Nenhum minuto nasce novamente às 05:00.

L:77,82,119, `app/docs/CORTES.md:1069`, `app/ponto/janelas.py:22-46`. A valorização noturna pertence à fatia 7.

### B17 — Mudança de vínculo no meio do mês

Vínculo A vigente até 14/12/2026, escala 22:00–02:00, sem pausa. Vínculo B vigente a partir de 15/12/2026, outro posto, escala 06:00–11:00, sem pausa declarada, indenizável. Empresa CLT.

Batidas: 14/12 E 22:00; 15/12 S 02:00, E 06:00, S 11:00.

- Dia 14: T = 240, D = 0, I = 0.
- Dia 15: T = 300, D = 15, I = 15.
- Descanso entre jornadas = 240 minutos, sujeito ao alerta de interjornada existente.

L:72,119,155, PR:1221. A fatia 4 possui teste de troca nessa família. `app/ponto/tests/test_v3_cadastro_por_dia.py:29` [confere na 4].

### B18 — Cadastro que não descreve o dia

Cadastro comum, alterado para marcos 14:40–23:00, pausa fixa 18:00–19:00, previsto 440, não indenizável.

Batidas de 14/12: E 10:01, S 18:21.

- Distância das duas pontas superior a três horas.
- T = 500.
- Desconto de pausa presumida = 0.
- I = 0 pela ausência de pausa batida e pela classificação não indenizável.
- Pendência Cadastro x Realidade.

L:79,118, `app/ponto/tests/test_v3_pausa_l084.py:124-148`.

### B19 — Par de intervalo abaixo do piso

Cadastro comum, marca indenizável ligada. O juiz reconhece a continuidade do turno, mas classifica as marcas intermediárias abaixo do piso financeiro.

Batidas de 14/12: E 08:00, S 12:00, E 12:14:59, S 17:00.

- Pausa reconhecida financeiramente = 0.
- T = 540.
- D = 60.
- I = 60.
- Pendência de pausa abaixo do piso.

O juiz existente distingue a geometria do gozo financeiro de pelo menos 15 minutos. `app/ponto/turnos.py:493-563`, L:79-80, PJ:91-102 [confere na 3].

### B20 — A cura ingênua que apagaria HE verdadeira

Cadastro 12x36, marcos 07:00–19:00, sem pausa declarada, indenizável, previsto bruto de 720, HE autorizada.

Batidas de 14/12: E 07:00, S 20:00.

- T = 780.
- D = 60.
- I = 60.
- Pausa que o previsto descontou = 0.
- Limite = 720 + mínimo de 60 e 0 = 720.
- Excedente = 780 − 720 = 60.

Somar toda a indenização ao limite apagaria os 60 minutos de HE verdadeira. PR:215, `app/escala/utils.py:2395-2427`, `app/ponto/motor_calculo_v2.py:2153-2164`.

## C. Onde se mexe e quem mais lê

### C.1. Censo da porta exclusiva

Censo textual dos símbolos na cópia, incluindo referências por atributo, importações e testes. A execução dinâmica permanece [nao verificado]. [nao verificado]

| Símbolo | Escritor | Leitores encontrados |
|---|---|---|
| `DiaEPares` | `app/ponto/calculador/dia_e_pares.py:14,41` | Bateria:6620,6726 |
| `dia_e_pares_dos_juizes` | `app/ponto/calculador/dia_e_pares.py:16` | Mesmo arquivo:95, Bateria:83,6581,6595,6723, `test_v3_cadastro_por_dia.py:12,63` |
| `carga_dia_e_pares` | `app/ponto/calculador/dia_e_pares.py:71` | `diff_calculador.py:25,80`, Bateria:83,6576,6610 |
| `PausaJanela` | PJ:15-17,117-118,135-138 | `diff_calculador.py:82`, Bateria:6578,6612-6613,6730-6759 |
| `pausa_e_janela_dos_julgados` | PJ:44 | `dia_e_pares.py:10,99`, Bateria:6619,6728-6729 |
| `CadastroDia` | CD:15,91 | `diff_calculador.py:78-79`, `test_v3_cadastro_por_dia.py:64-128` |
| `cadastro_dos_dias` | CD:27 | `diff_calculador.py:26,77`, `test_v3_cadastro_por_dia.py:64,92,101,108,121,124,128` |
| `_dia_e_pares_v3` | `app/ponto/management/commands/diff_calculador.py:66` | Mesmo arquivo:85-86, pela opção da linha 64. |

Nos testes, `cadastro.cadastro_dos_dias` é uma chamada por atributo. Os quatro símbolos da alimentação exclusiva têm importação direta nas ocorrências acima. `app/ponto/tests/test_v3_cadastro_por_dia.py:11-12,64`, `app/ponto/management/commands/diff_calculador.py:25-26`.

Os outros usos encontrados do comando `diff_calculador` estão em `app/ponto/tests/test_instrumentos_dia_do_turno.py:89` e `app/ponto/tests/test_feriado_um_juiz_porta.py:350`, pela via anterior. Agendamento da porta nova em produção [nao verificado].

### C.2. Caminho da versão lateral

O fechamento chama `insumos_do_calculador` e `rubricas_por_dia`, que chega a `regras.do_dia` e grava `versao='oraculo'`. `app/ponto/services/fechamento.py:1525-1554`, `app/ponto/calculador/alimentacao.py:445,638-645`.

As funções antigas `periodo.intra_indenizada_do_dia`, `Regua.minimo_de_intervalo`, `periodo_do_dia`, `excesso_do_dia` e `regras.do_dia` conservam seus contratos até a troca. Os novos cálculos entram pela porta exclusiva autorizada no primeiro bloco. P:196-210,308-361,390-420, R:700-903, `app/docs/CORTES.md:3894` e anexo x_4.

Isso inclui os testes antigos de caracterização do dia misto, que ainda passam pela versão lateral e contêm gêmeos esperando zero. As provas da conta nova devem usar a nova porta. `app/ponto/tests/test_v3_intra_dia_misto.py:50-90`.

### C.3. Selos que leem código ou contam consultas

| Selo | O que guarda |
|---|---|
| `app/ponto/tests/test_s5b_porta_unica.py:33-74` | Exclusividade da porta, chamadas aos juízes, chamadas das cargas, retorno inicial do comando e conservação da porta lateral. |
| `app/ponto/tests/test_janela_he_regra.py:120-161` | Leitura da fonte e aplicação da autoridade da janela. |
| `app/ponto/tests/test_janela_he_saida.py:195-202` | Importação e uso da autoridade de saída efetiva. |
| `app/ponto/tests/test_dia_da_jornada_e_legivel.py:53-87` | Dia da jornada e distinção entre erro e ausência de períodos. |
| `app/ponto/tests/test_chamador_do_calculador_aplica_a_janela.py:64,125-175` | Chamadores que montam pares, inclusive aliases. |
| `app/core/tests/test_medida_turno_do_par.py:313-321` | Classificação dos leitores de períodos. |
| Bateria:6604-6613,6727 | Sete consultas da carga da fatia 3 e zero consultas na composição julgada. [confere na 3] |
| `app/ponto/tests/test_v3_cadastro_por_dia.py:121-128` | Seis consultas do lote de cadastro, independentemente da quantidade de pessoas e dias. [confere na 4] |
| `app/core/tests/test_contract_parametro_nao_mente.py:48-70,166-172` | Campos efetivos e ainda sem efeito na conta atual. |

O selo da porta única recolhe nomes de funções e atributos em AST, mas não resolve aliases de importação. A inclusão da fatia 6 deve cobrir também `from ... import intrajornada_dos_julgados as outra_coisa`. `app/ponto/tests/test_s5b_p

[truncado em 20000 de 37372 caracteres]

## 31/12 07:11 · sessao 72b319a49346 · - · - · origem=Ronald (tmux)

**Achados para o dossiê**

- A cópia já contém as duas correções aparentes aos bloqueios do laudo da fatia 3, em `pausa_janela.py:80,88-89`, com casos em `test_o280_bateria_da_lei.py:6642,6672-6675`. Aprovação [nao verificado] [confere na 3].
- A chegada antecipada diurna continua incorreta no caso 08, que espera 540 de trabalho e 520 de base. Pela L-097, são 520 de trabalho e 20 minutos fora da entrada, registrados como testemunha. A correção pertence ao produtor `pausa_janela.py:112-138`, antes da pontualidade. `LEIS.md:117`, `test_o280_bateria_da_lei.py:6634`.
- O caso discriminante é 08:00–17:00, pausa de 60 minutos, batidas 07:40, 12:00, 13:00, 16:45, HE antecipada sem autorização. Trabalho legal 465, previsto 480, antecipada 15. Somar a entrada bloqueada produziria 485 de trabalho e extinguiria indevidamente o desconto. `LEIS.md:113,117`.
- A dedução da pausa por duração exige conhecer sua modalidade cadastral e seu desconto efetivo. `PausaJanela.fonte` informa “batida”, perdendo a modalidade cadastral. `pausa_janela.py:74-76,100-118`, `CORTES.md:1221-1222`, `motor_calculo_v2.py:1164-1218` [confere na 3].
- A parcial registrada na madrugada D+1 precisa ser associada ao intervalo real da ponta pertencente a D. O defeito já consta em `BACKLOG.md:1358`. O carregador atual indexa pela data de lançamento em `credito_parcial.py:29-31,61-69`.
- O juiz da ocupação de marcos admite reaproveitamento, mas o adaptador de volta do intervalo conserva tolerância legada de dez minutos. `escala/regua_defesa.py:457-493`. Para duas pausas, a autoridade da ata já distingue seis marcos. `juiz_batida.py:225-234,261-271`.

Encaminhei ao agente principal 19 casos sintéticos, dez defeitos plantados, dependências, endereços dos juízes e detalhes da carga em lote. A leitura foi somente estática.

## 31/12 07:11 · sessao e45c56d7c859 · - · - · origem=Ronald (tmux)

Porta proposta em `app/ponto/calculador/noturno.py`, chamada pelo ramo exclusivo `diff_calculador.py:66-86` e pela bateria. Estimativa de 132 linhas de produto e 162 de teste [nao verificado].

Os seguintes pontos precisam integrar o dossiê:

- `app/docs/PROMPTS.md:1744,1754` determina o transbordo reverso da HE entre períodos.
- `app/docs/PROMPTS.md:1205` determina que o retorno da pausa dentro da tolerância não reduz o adicional noturno.
- `app/docs/PROMPTS.md:3636` substitui a tolerância anterior pela do Sindicato, com piso legal 5/10.
- `app/ponto/calculador/cadastro.py:15,92` ainda não entrega certeza da escala.
- `app/ponto/calculador/periodo.py:375-419` conserva o degrau fixo e a tolerância antiga. A nova porta precisa receber a quantidade de HE julgada ou calculá-la quando os insumos legais estiverem completos.
- Os contratos das funções antigas ficam protegidos pelos selos `test_s5b_regra_noturnas.py:113-129`, `test_s5b_split_noturno_tem_um_dono.py:293-307` e `test_noturno_sitio_unico.py:107-155`.

Censo dos leitores, unidades, comandos, selos e estimativa encaminhado ao agente principal. Nenhum arquivo alterado.

## 31/12 07:10 · sessao 73c2d4b83f40 · - · - · origem=Ronald (tmux)

### Achados da leitura

- Os testes de dia misto já definem 60 minutos de indenização quando a parte normal tem pausa pré-assinalada e a folga trabalhada suprime 60. Com pausa normal batida de 20 minutos, a resposta é 40 + 60 = 100. Ambos os testes da lei estão marcados com `expectedFailure`. `app/ponto/tests/test_v3_intra_dia_misto.py:77-90`
- A retirada ingênua do portão de seis horas transforma a indenização de 15 minutos em 60, devido ao valor padrão do modelo. O leitor cadastral novo diferencia janela declarada, duração e ausência de declaração. `app/ponto/tests/test_o280_bateria_da_lei.py:3751-3777`, `app/ponto/juiz_batida.py:136-160` [confere na 3] [confere na 4]
- A faixa acima de quatro horas até seis horas foi expressamente decidida pela O270, respeitando cadastro, piso, CCT aplicável e tolerância de dez minutos. `app/docs/PROMPTS.md:1221`, `app/docs/BACKLOG.md:1775`
- A devolução ao limite da HE considera apenas a parcela indenizada que o previsto efetivamente descontou. `app/docs/PROMPTS.md:215`, `app/ponto/motor_calculo_v2.py:2153-2164`
- O cadastro atual da fatia 4 entrega um vínculo por pessoa e dia. A fatia 3 publica a pausa cadastrada por dia e a replica pelos blocos. Falta autoridade demonstrada para atribuir dois postos, escalas e convenções diferentes aos blocos da mesma data. `app/ponto/calculador/cadastro.py:15,40-48`, `app/ponto/calculador/pausa_janela.py:47-75,121-124`, `app/escala/alimentacao.py:248-307` [confere na 3] [confere na 4]
- Vínculos intradiários distintos também não são representados pelas datas de vigência do modelo, que são `DateField`. `app/escala/models.py:1127-1132`
- O arredondamento deve ocorrer após a decisão pela duração: uma pausa de 49min59s deixa 10min01s suprimidos. Arredondar para 50 antes da comparação elimina a indenização de 10min01s. `app/docs/LEIS.md:80`, `app/ponto/calculador/nucleo.py:126`
- O caso já registrado sobre incluir folga trabalhada no teto da pontualidade do dia misto permanece pergunta da fatia 5. `app/docs/PROMPTS.md:4215`, `app/docs/BACKLOG.md:2976`

Matriz proposta de 18 a 20 casos, referências e cálculos enviados ao agente principal. Execução dos testes, comportamento em produção e aprovação final das fatias 3 e 4 [nao verificado]. [nao verificado]

## 31/12 07:10 · sessao f5037770c1fd · - · - · origem=Ronald (tmux)

**Tolerância decidida.** `Sindicato.tolerancia_marcacao_min` e `tolerancia_dia_min` (`app/core/models.py:62-65`). Piso legal 5/10 (`app/core/regua_cct.py:51-52`), pela convenção vigente na data da jornada, conforme `app/core/regua_cct.py:276-294,391-441` e `app/ponto/calculador/cadastro.py:40-52,86-91` [confere na 4]. O corte literal consta em `app/docs/PROMPTS.md:3636`. Sem data julgada, pendência, conforme `app/docs/PROMPTS.md:3698`.

**Ordem dos abatimentos.** Pontas efetivamente devidas, tolerância, cobertura parcial com período pela união das interseções, teto L-093 pelo trabalho real, crédito parcial sem período sobre atraso restante do mesmo dia (`app/docs/PROMPTS.md:14,3031`, `app/docs/LEIS.md:113`, `app/ponto/services/credito_parcial.py:34-69,86-97`). Parcial da madrugada segue a data civil do evento e a jornada julgada (`app/docs/PROMPTS.md:3074`, `app/docs/BACKLOG.md:1358`).

**O73 decidido.** Primeiro bloco responde pela entrada, último pela saída, pontas internas pela pausa (`app/docs/BACKLOG.md:1579`, `app/ponto/motor_calculo_v2.py:3129-3184`). Os créditos de trabalho efetivo já entram pelo teto real. Ata confirma geometria, HE autorizada classifica trabalho provado (`app/ponto/calculador/dia_e_pares.py:34-41,85-99`, `app/ponto/calculador/pausa_janela.py:34-41,65-118`).

**Única dúvida candidata.** Consumir saldo autônomo de compensação para abater 8069 no dia. As convenções permitem acordos específicos, mas a régua declara seus campos sem leitor e a justificativa de banco não fornece minutos (`app/docs/LEIS.md:963,1004-1005,1067`, `app/core/regua_cct.py:83-84`, `app/ponto/models.py:120-164`). A recomendação é preservar a compensação pelo trabalho real da L-093 nesta fatia, deixando o banco de horas à fatia 9. Caso se pretenda compensação autônoma, falta autoridade sobre saldo disponível e ordem de consumo [nao verificado].

## 31/12 07:10 · sessao 4fed8ceb7a66 · - · - · origem=Ronald (tmux)

### Leis verificadas

- **L-035** — CLT declarada, 12x36 sem prorrogação depois das 05h. Jornada comum com prorrogação. CCT conforme cadastro. `app/docs/LEIS.md:85`, `app/core/regua_cct.py:159-223`.
- **L-036** — Hora de 60 minutos na 12x36 da CCT PR000251/2026, cl. 38-d, preservado o adicional. Demais casos com redução legal conforme a régua aplicável. `app/docs/LEIS.md:86`, `app/core/regua_cct.py:135-157,500-503`.
- **L-097** — Saída excedente integra trabalho e noturno, independentemente da classificação da HE. Entrada antecipada também integra essas grandezas em turno que cruza a meia-noite. Feriado com escala certa paga conforme ciclo. `app/docs/LEIS.md:117`.
- **L-085 e L-132** — Jornada pertence ao dia inicial, inclusive para feriado. Mudança de vínculo separa jornadas. `app/docs/LEIS.md:119,155`.
- **L-086** — Feriado previsto dobra conforme cadastro do ciclo, com compensação legal para 12x36. `app/docs/LEIS.md:120`.
- **F7g está decidido** — Pausa fechada pelo pareador constitui intrajornada, e a prorrogação subsiste depois dela. `app/docs/PROMPTS.md:1937`. O teste ainda descreve pergunta aberta em `app/ponto/tests/test_o280_bateria_da_lei.py:1984-2008`. A guarda exige trabalho efetivo entre 00h e 05h, conforme o caso F10i, linhas 1765-1778.
- **Pausa por duração** — Desconto primeiro da base e trecho diurno. `app/docs/CORTES.md:1069`. A fatia 3 mede atualmente o diurno sem prorrogação e conserva os segmentos geométricos intactos ao descontar a duração numérica. `app/ponto/calculador/pausa_janela.py:133-137` [confere na 3].
- **Ancoramento** — Corte vigente de 02/10 manda ancorar a extra no fim de cada período. A distribuição pelo último par do dia permaneceu em aberto. `app/docs/PROMPTS.md:344`, `app/docs/BACKLOG.md:1314`. A repartição proporcional entre HE50 e HE100 está testemunhada em `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:79-83,119-127`.
- **Tolerância** — Cadastro do Sindicato, 5 por marcação e 10 no dia como piso quando ausente. `app/docs/PROMPTS.md:3636`. O caso antigo de 8 minutos tolerados em marcação única, `app/ponto/tests/test_o280_bateria_da_lei.py:3975-4005`, antecede esse corte.

### Questão de cadastro que exige resolução

PR000573/2026, cl. 10, estabelece hora de 60 minutos e ausência de prorrogação. `app/docs/LEIS.md:990`, `app/docs/PROMPTS.md:1292-1293`. A porta existente só oferece afastamento da redução especificamente para 12x36. `app/core/regua_cct.py:501-503`, `app/ponto/calculador/cadastro.py:89` [confere na 4].

Para um 6x1 com 420 minutos noturnos de relógio nessa convenção, a lei prevê 420 legais e o parâmetro atual produz 480. É preciso definir a autoridade cadastral capaz de representar a cláusula em todos os ciclos. Recomendo reaproveitar a régua convencional com parâmetro adequado, mediante autorização do escopo necessário [nao verificado]. O conflito inverso também está registrado para PR000687/2026, cl. 8, que remete à redução legal. `app/docs/LEIS.md:1034,1045`.

### Casos particularmente importantes

- Origem. 22h–05h = 420 minutos normais. HE de 05h–05h30 e de 06h30–07h, total 60 noturnos de relógio. Total noturno 480 de relógio, 548,571428 legais. `app/docs/BACKLOG.md:1136`, `app/docs/LEIS.md:85`.
- Pausa antes das 05h. Para pausa 01h–02h, os 420 normais completam às 06h. HE de 06h–07h = 60, toda noturna. Mesmas grandezas totais. `app/docs/LEIS.md:85`, `app/docs/PROMPTS.md:1937`.
- Recorte 00h–00h do dia seguinte, com prorrogação e pausa 22h30–23h30. 1.380 minutos noturnos de relógio, 1.577,142857 legais. Sem prorrogação, 360 de relógio. A união elimina duplicidade. `app/docs/BACKLOG.md:1142`, `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:151-179`.
- A HE noturna publicada conserva minutos de relógio; o adicional publica horas legais. `app/ponto/services/dia_pago.py:190-195`, `app/folha/export.py:503-522`.
- O teto de 26 horas é limite da autoridade da jornada, com dúvida encaminhada ao DP. `app/docs/LEIS.md:877`. A medida de noturno usa os recortes efetivamente validados.

Nenhum arquivo foi criado, editado ou removido. Nenhum teste ou consulta ao banco foi executado [nao verificado]. [nao verificado]

## 31/12 07:10 · sessao cceb1638c2c3 · - · - · origem=Ronald (tmux)

### Achados para o dossiê

- Origem: 22h–05h = 420 trabalhados. 05h–05h30 = 30 extras. 05h30–06h30 = pausa. 06h30–07h = 30 extras. Total de 480 minutos trabalhados e noturnos, 548,57 minutos legais de adicional e 60 de HE noturna em relógio. Antecipando a pausa para 02h–03h, os 420 normais completam-se às 06h e os 60 extras ficam entre 06h e 07h. `app/docs/BACKLOG.md:1136`, `app/docs/LEIS.md:85`.
- A lei de ancoramento existe literalmente e fixa a cauda de cada período. `app/docs/PROMPTS.md:344`. A distribuição das HE por período deve chegar à conta noturna. A lei da distribuição pelo último par do dia ficou aberta naquele corte.
- A pausa por duração desconta primeiro da base e do trecho diurno. `app/docs/CORTES.md:1069`. A fatia 3 mede esse trecho sem prorrogação e altera apenas totais escalares. `app/ponto/calculador/pausa_janela.py:130-138` [confere na 3].
- O 12x36 CLT não recebe prorrogação. A CCT decide pela cláusula cadastrada, inclusive fator e dobra de feriado. Na falta de CCT aplicável com CLT não declarado, permanece a prorrogação, com causa de cadastro. `app/docs/LEIS.md:84-86`, `app/core/regua_cct.py:190-221,495-507`.
- A troca de vínculo separa jornadas. `app/docs/LEIS.md:155`. O fator é do vínculo do dia julgado. `app/ponto/calculador/cadastro.py:48-55,89-92` [confere na 4].
- A pergunta sobre folga-feriado do 12x36 cuja CCT concede a dobra está explicitamente aberta. `app/docs/BACKLOG.md:3468`. Com 660 minutos trabalhados, 420 noturnos e fator 1, as opções são dobra de 660, com 420 de HE100 noturna, ou filtro da autorização da folga.
- A cláusula 10 do SINEEPRES prevê 60 minutos e ausência de prorrogação. Existe conflito documentado porque o cadastro só entrega fator 1 no 12x36. `app/docs/LEIS.md:990`, `app/docs/PROMPTS.md:1293-1294`, `app/core/regua_cct.py:501-503`.
- O TXT lê HE integral e adicional noturno legal, que já inclui as extras. O split de HE noturna é subconjunto em minutos de relógio, sem linha adicional. `app/folha/export.py:497-525`.

Os casos sintéticos e os demais pontos de lei foram enviados ao agente principal. Nenhum arquivo foi alterado, nenhum teste executado e nenhum dado de produção consultado. [nao verificado]

## 31/12 07:10 · sessao 5fa81a9c31eb · - · - · origem=Ronald (tmux)

**Leis confirmadas para a fatia 6**

- L-031 e complemento. Escala marcada indeniza a pausa não batida. Escala não marcada pré-assinala, desconta e abre pergunta. Pausa batida a menor indeniza a diferença, independentemente da marca. Até 10 minutos suprimidos não indeniza, acima de 10 indeniza tudo. `app/docs/LEIS.md:79-80`, `app/docs/CORTES.md:1209`, `app/docs/PROMPTS.md:4175`. A revogação literal de 21/12 consta no anexo x_5.
- L-032. Descontar somente a porção da pausa alcançada pelo período, conforme `app/docs/LEIS.md:82`, `app/docs/PROMPTS.md:3990,4201`.
- O270 e art. 71. Até 240 minutos, piso zero. Acima de 240 até 360 inclusive, 15. Acima de 360, 60. A faixa intermediária também indeniza a supressão. `app/escala/models.py:10-24`, `app/docs/BACKLOG.md:1775`, `app/docs/PROMPTS.md:1221`.
- CCT PR000251 cl. 35 permite 30 minutos mediante ajuste individual. Cl. 36 admite pré-anotação. Cl. 54 preserva condições mais vantajosas. `app/docs/LEIS.md:961-962,969`. A régua cadastral de intrajornada existe, mas está declarada sem efeito no cálculo. `app/core/regua_cct.py:53,82`, `app/core/models.py:66-67,88-89`.
- Folga trabalhada conserva a intra devida. `app/docs/PROMPTS.md:299`. O caso sintético de dia misto exige 60 minutos de FT mais 0 ou 40 do bloco normal, total 60 ou 100. `app/ponto/tests/test_v3_intra_dia_misto.py:1-10,76-85`.
- Virada segue o dia inicial, mas a troca de vínculo separa jornadas. `app/docs/LEIS.md:119,155`.
- Pausa reconhecida geometricamente abaixo de 15 minutos permanece pendente e não constitui descanso no juiz atual. `app/ponto/turnos.py:496,499-564`. A fatia 3 transporta essa lista e conserva o intervalo no trabalho. `app/ponto/calculador/pausa_janela.py:77-102` [confere na 3].

**Perguntas remanescentes**

1. Piso em dia de dois blocos inferiores a seis horas cuja soma ultrapassa seis. L-031, L-085, L-132 e o corte de FT não determinam se deve haver um piso agregado de 60 ou dois pisos individuais. Exemplo 240 + 180 sem pausa: 60 agregado ou 0 por bloco.
2. Duração que define faixa quando previsto, bruto e líquido divergirem. CCT PR000251 cl. 38, PR000573 cl. 64 e PR000687 cl. 38 tratam do regime 12x36, sem resolver a base da intrajornada. `app/docs/LEIS.md:964,1026,1074`. `app/ponto/calculador/periodo.py:199-203` expressamente registra a escolha como pergunta de lei. Exemplo bruto 390, pausa gozada 20, líquido 370: ambas as bases superam seis. Para distinguir, usar bruto 370, pausa 20, líquido 350 e cadastro sem pausa declarada: indenização 40 pelo bruto ou zero pelo líquido.
3. Retorno à HE de supressão tolerada. L-031 distingue suprimido de indenizado. O corpo atual devolve somente o indenizado limitado ao que o previsto descontou. `app/docs/LEIS.md:80`, `app/ponto/motor_calculo_v2.py:2126-2165`, `app/ponto/calculador/regras.py:891-902`. Caso previsto 480, pausa devida 60, gozada 50, trabalho 495: devolver 10 deixa excesso 5, devolver zero deixa excesso 15. O corte escrito que resolva especificamente essa diferença não foi localizado [nao verificado].

**Precisão**

`app/ponto/calculador/nucleo.py:126,135-136` mede segundos divididos por 60. Pausa devida 60 com gozo de 50:00 produz 10 suprimidos e zero de indenização. Com gozo 49:59 produz 10,0167 e indenização integral. `app/ponto/motor_calculo_v2.py:2188` trunca a duração bruta na ausência de previsto, gerando divergência potencial quando o bruto for 360min01s. A fatia nova deve comparar as fronteiras usando a precisão dos instantes julgados.

Nenhum arquivo criado, editado ou apagado. Nenhum teste executado. [nao verificado]

## 31/12 07:09 · sessao aa6b1ac3eda1 · - · - · origem=Ronald (tmux)

### Censo da porta exclusiva

| Símbolo | Escritor | Leitores encontrados |
|---|---|---|
| `DiaEPares` | `dia_e_pares.py:14,41` | Bateria `test_o280_bateria_da_lei.py:6620,6726` |
| `dia_e_pares_dos_juizes` | `dia_e_pares.py:16` | `dia_e_pares.py:95`, bateria `:83,6581,6595,6723`, `test_v3_cadastro_por_dia.py:12,63` |
| `carga_dia_e_pares` | `dia_e_pares.py:71` | `diff_calculador.py:25,80`, bateria `:83,6576,6610` |
| `PausaJanela` | `pausa_janela.py:15,117,135-138` | `diff_calculador.py:82`, bateria `:6578,6612-6613,6730-6759` |
| `pausa_e_janela_dos_julgados` | `pausa_janela.py:44` | `dia_e_pares.py:10,99`, bateria `:6619,6728-6729` |
| `CadastroDia` | `cadastro.py:15,91` | `diff_calculador.py:78-79`, `test_v3_cadastro_por_dia.py:64-128` |
| `cadastro_dos_dias` | `cadastro.py:27` | `diff_calculador.py:26,77`; chamador por atributo `cadastro.cadastro_dos_dias` em `test_v3_cadastro_por_dia.py:64,92,101,108,121,124,128` |

O símbolo `_dia_e_pares_v3` tem chamada única de produto em `diff_calculador.py:85-86`, pela opção definida em `:64`. Execuções do comando pela via anterior estão em `test_instrumentos_dia_do_turno.py:89` e `test_feriado_um_juiz_porta.py:350`. Uso em produção [nao verificado].

**Porta proposta:** `intrajornada_dos_julgados(julgado, cadastros_do_colab)` chamada em `diff_calculador.py:80-82`, dentro de `_dia_e_pares_v3`. A conta recebe exclusivamente as autoridades das fatias anteriores. A lateral percorre `insumos_do_calculador`, `rubricas_por_dia`, `regras.do_dia` e a lavra `versao='oraculo'` (`fechamento.py:1525-1556`, `alimentacao.py:638`). Alterar a indenização existente em `regras.py:845-899` alteraria essa rota.

### Selos

- `test_s5b_porta_unica.py:33-74` lê as árvores da alimentação e do comando, exige as chamadas das novas cargas, o retorno antecipado no `handle` e exclusividade. `_chamadas` reconhece nomes e atributos, mas não resolve apelidos de importação.
- `test_janela_he_regra.py:120-161` lê a fonte de `pausa_janela` e guarda o import e a ausência de deslocamento próprio de marco.
- `test_janela_he_saida.py:195-202` guarda o import de `saida_efetiva`.
- `test_dia_da_jornada_e_legivel.py:53-87` guarda a fonte do DIFF, a data da jornada e a distinção entre ausência de período e erro.
- `test_chamador_do_calculador_aplica_a_janela.py:64,125-175` guarda chamadores que montam pares e reconhece aliases.
- `app/core/tests/test_medida_turno_do_par.py:313-321` classifica `dia_e_pares_dos_juizes` e `segmentos_do_par`.
- Bateria `:6604-6613` exige sete consultas da carga 3. `:6727` exige cálculo sem consulta. `test_v3_cadastro_por_dia.py:121-128` exige seis consultas da carga 4.
- `app/core/tests/test_contract_parametro_nao_mente.py:48-70,166-172` mede o v2 e fixa os quatro parâmetros ativos e sete sem efeito na folha.

### Insumos e lacunas

- `CadastroDia.parametros` já carrega a régua completa do sindicato (`cadastro.py:90-91`, `core/regua_cct.py:426-447`). O campo `intrajornada_minima_min` está cadastrado em `core/models.py:66`, com mínimo 30 em `:88-89`. Seu valor padrão de 60 não pode transformar uma jornada curta CLT em obrigação de 60 minutos. O piso por faixa existe em `escala/models.py:10-24`. [confere na 4]
- `intervalo_cadastrado(cadastro=True)` permite distinguir ausência de janela `()` de duração declarada `None`, evitando inferir pausa a partir do valor padrão (`juiz_batida.py:136-164`). [confere na 3]
- `PausaJanela` entrega pausas recortadas, trabalho integral, base da HE, pausas sem horário, origem e pendências (`pausa_janela.py:15-17,117-138`). [confere na 3]
- O cadastro possui uma resposta por colaborador e data, enquanto a fatia 3 usa um único vínculo, escala, classificação e pausa devida para todos os blocos da data (`cadastro.py:27-47,91`, `pausa_janela.py:49-103`). [confere na 3] [confere na 4]
- A autoridade `vinculo_do_dia` resolve um vínculo por data e o `Turno` não contém vínculo (`escala/alimentacao.py:248-308`, `turnos.py:43`). Dois blocos realmente pertencentes a vínculos ou postos diferentes no mesmo dia precisam de atribuição julgada por bloco ou de declaração de dúvida.
- `minutos_do_oraculo(..., pares=...)` soma o vão entre pares do mesmo dia como pausa (`nucleo.py:108-136`). Por isso o gozo deve ser somado exclusivamente das pausas julgadas, sem transformar o vão entre blocos em intervalo.
- A precisão é de segundos convertidos em minutos fracionários (`nucleo.py:123-136`). Com 60 minutos devidos e 49min59s gozados, faltam 10min01s, ou 10,016666 minutos. Arredondar antes do limiar apaga toda a indenização devida pelo complemento L-031 (`LEIS.md:80`).

Nenhum arquivo foi criado ou modificado. Testes e impacto da folha [nao verificado]. [nao verificado]

## 31/12 07:09 · sessao 6a1337287b71 · - · - · origem=Ronald (tmux)

A porta deve ser `pontualidade_dos_julgados`, em módulo exclusivo do calculador, chamada pelo ramo `--dia-e-pares-v3` do DIFF e pela bateria. A escrita lateral continua pelas funções existentes. `diff_calculador.py:64-86`, `fechamento.py:1525-1556`.

**Selos conferidos**

- Exclusividade da nova porta e preservação da antiga. `test_s5b_porta_unica.py:49-116`.
- Identidade dos métodos antigos e atributos da fronteira. `test_s5b_regra_pontualidade.py:174-193`, `test_fronteira_pontualidade_completa.py:29-98`.
- Importação textual da constante antiga de HE. `test_calculador_regras.py:79-91`.
- Catraca de pareadores e derivações de dia, respectivamente 9 e 45. `app/core/tests/test_medida_turno_do_par.py:140-141,313-320,510-562,645-646`.
- Cadastro em seis consultas e carga dos pares em sete consultas. `test_v3_cadastro_por_dia.py:121-128`, `test_o280_bateria_da_lei.py:6609`.
- Cálculo puro da pausa sem consultas. `test_o280_bateria_da_lei.py:6727`.
- Cobertura declarada e exercitada dos casos da matriz. `test_o280_bateria_da_lei.py:1135-1152,1346`.

Estimativa de 149 linhas de produto e 182 de teste, com três voltas. [nao verificado] [nao verificado]

## 31/12 07:07 · sessao 90f1ebcaacd5 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: proteger a identidade dos postos entre ativações sem perder cliques legítimos | onde: app/templates/core/partials/_supervisores_script.html:459

## Bloqueios

**B1 — Cura parcial do clique tardio.**
- A sequência anterior fica protegida quando o segundo clique chega com `detail=2`. Durante a lista vazia, nenhum posto é recolhido. Depois da releitura, um clique com `detail=1` ou `0` ainda recolhe a lista nova. `_supervisores_script.html:459–463`.
- Pelo teclado, no caso anterior de gravação bem-sucedida, o botão desaparece e o foco passa ao quadro. A releitura preserva esse foco. `_supervisores_script.html:76,298–325`.
- Há outro caminho com Enter segurado. Outro operador vincula P primeiro e libera Q. A tentativa local recebe recusa por dono divergente. O botão continua focado, a releitura apresenta Q e devolve o foco ao novo Vincular. A repetição do Enter pode então vincular Q. `_supervisores_script.html:363,380–389,307–325,459–463`; `estrutura.py:330`.
- Espaço e leitor de tela também atravessam a guarda caso produzam uma ativação com `detail=0`. Reprodução com teclado real e leitor de tela [nao verificado].
- A possibilidade de gravar posto diferente do pretendido mantém B1 pelo `CLAUDE.md:166–171`.

**B2 — A volta pode perder um clique legítimo.**
- Dois postos em posições distintas, com `detail=1`, entram normalmente na fila. Porém, após o primeiro posto sair, o seguinte pode ocupar a mesma posição. Se o clique legítimo seguinte chegar com `detail=2`, será descartado. `_supervisores_script.html:97,345–355,379,459`.
- Tirar e depois Vincular funciona com contagens independentes. A guarda também descartaria o segundo ato caso chegasse com `detail>1`, independentemente da operação. `_supervisores_script.html:457–463`.
- O descarte é silencioso. Permanecem os números e o aviso do primeiro ato. A pessoa pode perceber o posto que ficou na lista. `_supervisores_script.html:459,385`; confirmação no navegador [nao verificado].
- Bloqueio por regressão introduzida pela volta e pelo requisito explícito de não perder cliques seguidos do aval, item 6. `CLAUDE.md:166–171`.

## Praça e arrasto

- **C-5 preservada.** A releitura só autoriza troca automática quando desaparece a praça selecionada. O recorte também precisa efetivamente mudar. A opção vazia sempre existe. `_supervisores_script.html:39–50,282–287`; `_supervisores_quadros.html:51`.
- A abertura inicial, a escolha manual da pílula e o atalho da barra continuam com suas respectivas mudanças de lado. `_supervisores_script.html:34,456,744–748`.
- **Arrasto curado.** Sem escolhido, o quadro direito recusa o destino visual e o drop. Com escolhido, tirar do quadro dele continua permitido, inclusive quando ele não pode receber. `_supervisores_script.html:340,510–517,532–543`.

## Testes da volta [nao verificado]

- `Posto Sul` restringe melhor a busca e preserva a afirmação sobre Desfazer. `test_smoke_supervisao_campo.py:546–562`.
- O caso novo falha pelo motivo certo sem a guarda. O `detail=2` inicia imediatamente outro POST, incrementando `pedidos`. O teste exige ausência desse pedido e depois exige o vínculo com `detail=1`. `test_smoke_supervisao_campo.py:39,549,559`. [nao verificado]
- A prova exercita contagens sintéticas. A origem dessas contagens em cliques reais e por teclado permanece [nao verificado].
- Férias terminadas ontem passam a ser exercitadas pela linha de Ana. Nenhuma afirmação retirada nessa volta. `test_supervisao_campo.py:51–57,813–829`.
- Censo atualizado na função que ganhou a consulta do dia civil. `test_medida_turno_do_par.py:370,645–647`.

## Proibido do aval

- Segunda gravação de dono ausente no diff fornecido. Escritor existente em `estrutura.py:359`.
- Gaveta do posto preservada. `views_supervisao_campo.py:115`.
- Elegibilidade para receber preservada. `estrutura.py:452–472`.
- Migration, estilo novo, mudanças em ponto, folha, escala ou aplicativo ausentes do diff integral fornecido. Conferência Git [nao verificado].
- Criação de conta ou alteração de posto em produção [nao verificado].

## Pronto do aval

- Caso de origem previsto em três larguras. Arrasto exercitado separadamente. Cobertura integral com teclado real e resultado verde da volta [nao verificado]. `test_smoke_supervisao_campo.py:724–759,795–854`. [nao verificado]
- Endereços antigos e desaparecimento da praça têm prova específica. `test_smoke_supervisao_campo.py:587–662`. Resultado da volta [nao verificado].
- Consultas constantes e consulta de férias em lote exigidas. `test_supervisao_campo.py:456,487–492,831–851`. Resultado da volta [nao verificado].
- Igualdade dos donos antes/depois do pouso e AVISO AO RONALD [nao verificado]. [nao verificado]
- **Teto:** 35 adições de produto e 120 de testes pelo anexo `x_5_obra_inteira.diff`. `git diff --numstat HEAD^ HEAD` falhou porque `HEAD^` está indisponível. Medição Git [nao verificado]. [nao verificado]
- Órfão ou função sem uso introduzidos pela volta: nenhum identificado. `pracaSumiu` é consumida em `_supervisores_script.html:287`. O comentário da guarda descreve uma possibilidade, mas a guarda não verifica a identidade da lista. `_supervisores_script.html:459`.

## Fila

1. Exercitar início e término hoje nas três portas, além da sobreposição de férias e afastamento. `ferias/services.py:53`; `test_supervisao_campo.py:804–851`.
2. Exigir na prova de arrasto sem escolhido também a ausência do realce de destino. Hoje a prova exercita o drop. `test_smoke_supervisao_campo.py:565–585`; `_supervisores_script.html:532–538`.

## 31/12 07:06 · sessao 5fc111a3d8d3 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: estudo da fatia 5 | onde: app/docs/CORTES.md:3901
1. Estudo antes da construção, com censo fechado e casos pela regra, conforme CLAUDE.md:39 e .claude/skills/fila-e-dossie/SKILL.md:32.
2. Perguntas de lei reunidas, com decisão pela lei escrita e números nas lacunas, conforme CLAUDE.md:197.
3. Construção encadeada e vaga exclusiva do motor, conforme app/docs/CORTES.md:3903 e app/docs/CORTES.md:3904.
4. Fatia 5 — tolerância legal de 5/10 confirmada; o teto de 20 do O316 foi expressamente emendado. app/core/regua_cct.py:51, app/docs/BACKLOG.md:1825.
5. Fatia 6 — pausa julgada pelo cadastro e supressão conforme app/docs/LEIS.md:79 e app/docs/LEIS.md:154.
6. Fatia 7 — caso de origem dos 60 minutos noturnos confirmado pela regra e pelo registro anterior. app/docs/LEIS.md:85, app/docs/BACKLOG.md:1136.
7. Proteção do v2, do dinheiro e da versão lateral preservada. app/docs/CORTES.md:3902.
8. Rito de prova, certificação, leitura final, B3 e pouso compatível com CLAUDE.md:175, .claude/skills/suite-e-pistas/SKILL.md:47 e .claude/skills/paradas-e-avais/SKILL.md:21.
9. Tetos, abertura das fatias e aviso final expressamente autorizados no novo aval fornecido. [nao verificado] na cópia.

**Observações**
- Manter o brief na pasta canônica DOSSIE, com contrato de entrada, padrão e matriz de casos. .claude/skills/fila-e-dossie/SKILL.md:32.
- Preservar a precedência do regime CLT na tolerância. O literal do corte de 07/12 está [nao verificado]. app/docs/LEIS.md:84.
- A prova do dinheiro também é exigida depois de cada pouso. app/docs/CORTES.md:3902.
- A fatia 2B guardada continua sendo condição da futura troca de autoridade. app/docs/BACKLOG.md:1785.
- Anexos foram conferidos pelo texto fornecido. Hash da cópia, impacto real e aprovação final das fatias 3 e 4 permanecem [nao verificado].

## 31/12 07:04 · sessao c76ff22fce6e · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · leitura · origem=Code

RESUMO: verde | proximo: seguir como está e registrar B2 remanescente em fila | onde: app/docs/LEIS.md:135

**1. Mesma classe? SIM.**

- Leitura 1, B2: “Incompatibilidade entre template novo e processo Python antigo.” (app/templates/escala/_tipos_resultado.html:106)
- Leitura 2, B2: “Se o segundo GET ainda for atendido pelo processo antigo, a navegação chega ao endereço correto, mas a gaveta continua sem abrir.” (app/templates/escala/tipos_lista.html:106)

O LAÇO dispara por classe, mesmo com arquivo diferente e redução dos bloqueios. (CLAUDE.md:222-227)

**2. Quanto afeta?**

- Quem: operadores autorizados que clicarem no contador durante a coexistência das versões. Quantidade de operadores efetivamente atingidos [nao verificado]. (app/escala/views.py:439)
- Duração: 14 a 49 segundos nos 13 pousos informados pela sessão. Medição independente [nao verificado].
- Dano: necessidade de repetir o clique depois da recarga. Pelo dado fornecido, zero colaboradores com dados alterados, zero minutos de folha, nenhuma competência atingida e nenhum erro 500. (app/docs/CORTES.md:4152; app/templates/escala/tipos_lista.html:106)

**3. SEGURA o pouso? NÃO. É fila.** [nao verificado]

A frase decisiva do PRINCÍPIO é “Satisfeitos os demais portoes, a obra pousa com a lista do que falta.” (CLAUDE.md:174)

O caso remanescente está restrito à transição da publicação, cuja coexistência de versões é expressamente reconhecida pela casa. A L-012 reconhece que o template muda imediatamente. A L-107 determina merge e recarga no mesmo ato. (app/docs/LEIS.md:70,135)

O próprio deploy verifica a substituição dos trabalhadores antigos e prova as rotas depois da recarga. Nenhuma exigência de compatibilidade integral durante esses segundos foi encontrada nas regras consultadas. (bin/deploy.sh:330-351,386-407)

**4. DECIDIDO PELA LEI L-107: seguir como está | contestável.**

Com 121/130 linhas de produto, 200/200 de testes e a volta consumida, nenhuma cura integral dentro das condições restantes foi demonstrada [nao verificado]. A view antiga sequer oferece o novo contrato da gaveta e do PDF. (app/escala/views.py:475-488)

Registrar B2 como saldo, com a janela medida e o efeito observado. Sem novo construtor. Pouso condicionado aos demais portões vigentes. (CLAUDE.md:174,250-253,277-283) [nao verificado]

**5. B1 segue dispensado? SIM.**

O item 7 determina expressamente a retirada do painel fixo e a abertura da gaveta pelo endereço antigo. A implementação cumpre essa abertura por `DOMContentLoaded`, com JavaScript. O aval não exige funcionamento sem JavaScript. (app/docs/CORTES.md:4162; app/templates/escala/tipos_lista.html:126-136)

PERGUNTAS DE LEI: 0

## 31/12 07:02 · sessao 0ba0fee80932 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar RED, mutante e suíte | onde: app/templates/core/partials/_supervisores_script.html:459

**C-1 a C-7 entregues.**

- C-1. `detail > 1` interrompe a gravação. `app/templates/core/partials/_supervisores_script.html:459`
- C-2. O segundo clique é descartado quando o navegador informa `detail > 1`, mesmo sobre outro botão. Comportamento físico no Chromium [nao verificado].
- C-3. Sem supervisor escolhido, o quadro direito não aceita o arrasto. `app/templates/core/partials/_supervisores_script.html:514`
- C-4. Praça desaparecida provoca mudança de recorte. `app/templates/core/partials/_supervisores_script.html:287`
- C-5. Busca corrigida para `Posto Sul`. `app/core/tests/test_smoke_supervisao_campo.py:546`
- C-6. Férias de Ana terminam ontem, com afirmação preservada. `app/core/tests/test_supervisao_campo.py:813`
- C-7. Censo atualizado. `app/core/tests/test_medida_turno_do_par.py:370`

**RED e defeito a plantar**

Remover a guarda da linha 459. O teste deve falhar com `Clique tardio gravou`, pois o segundo clique enviará o pedido para Norte antes do clique novo. `app/core/tests/test_smoke_supervisao_campo.py:549`

**Teto conferido pelo Git**

| | Entradas | Saídas |
|---|---:|---:|
| Produto | 5 | 3 |
| Testes | 6 | 3 | [nao verificado]

Diff entregue na cópia, sem commit. Execução do RED, mutante e suíte reservada à sessão [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 07:01 · sessao 78a9ae539fa1 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: devolver B2 remanescente ao dono | onde: app/templates/escala/tipos_lista.html:106

## 1. Página antiga, processo novo

**Esse sentido do B2 está curado.**

- Contador e botão de busca antigos recebem `HX-Redirect`, preservando integralmente os parâmetros do pedido. (`app/escala/views.py:442-444`)
- Filtros e busca comuns usam endereço explícito e campos do formulário. Mesmo que a barra de endereço contenha `painel`, esses pedidos continuam recebendo fragmentos. (`app/templates/escala/tipos_lista.html:52-57`, `app/templates/core/_filtro_campos.html:75-84,141-143`)
- Na página nova, os contadores pedem `formato=gaveta`, ficando fora do desvio. (`app/templates/escala/tipos_lista.html:115-120`)
- O redirecionamento passa pela autorização `ver_escalas`. O destino permanece na rota da casa, com o recorte reaplicado na segunda leitura. (`app/escala/views.py:438-450`, `app/escala/urls.py:12`)

## 2. Processo antigo, template novo

**Bloqueio 1 — B2 parcialmente curado.** Se o segundo GET ainda for atendido pelo processo antigo, a navegação chega ao endereço correto, mas a gaveta continua sem abrir. A view antiga fornece `grupos_painel`, enquanto o template novo exige `quem_usa` para disponibilizar o conteúdo. A prova nova simula a primeira resposta sem o conteúdo, porém usa o processo novo para atender a navegação seguinte. (`app/escala/views.py:425-430,455`, versão anterior em x_1; `app/templates/escala/_tipos_resultado.html:106`, `app/escala/tests/test_o122_etapa4_quem_usa.py:132-142`)

A ocorrência efetiva durante a subida está [nao verificado]. A incompatibilidade permanece demonstrável pelo código nas condições do B2 anterior, enquadrando-se no `CLAUDE.md:166-168`.

- Não há laço automático. A abertura pelo endereço inteiro depende de conteúdo já renderizado, sem novo fetch. (`app/templates/escala/tipos_lista.html:126-136`)
- Login redirecionado, HTTP 403 e erro de rede são tratados pela gaveta antes da chamada ao callback. A recusa de permissão que redireciona também segue esse tratamento. (`app/templates/core/_drawer_generico.html:25-52`, `app/colaboradores/mixins.py:382-385`)

## 3. Retirada de `abrirLegado()` do swap

Nenhuma regressão adicional encontrada.

- O endereço direto continua abrindo a gaveta no `DOMContentLoaded`. (`app/templates/escala/tipos_lista.html:126-136`)
- Após mudar o filtro, o pedido deixa de carregar `painel`. A chamada retirada não teria conteúdo legado para abrir. (`app/templates/escala/tipos_lista.html:52-57`, `app/escala/views.py:475,495`)
- A volta pelo navegador com página persistida recarrega o endereço. (`app/static/pwa.js:467`)

## 4. Provas alteradas

| Alteração | Conferência |
|---|---|
| Contagem de chamadas ao leitor | Equivalente. Uma chamada antes do PDF e duas acumuladas depois. `app/escala/tests/test_o122_etapa4_quem_usa.py:44,53` |
| Rótulos, grupos e pessoas do supervisor | As afirmações consolidadas são equivalentes. `app/escala/tests/test_o122_etapa4_quem_usa.py:54,75,96` |
| Endereço antigo | Acrescenta prova do cabeçalho, recorte e ausência de leitura antecipada. `app/escala/tests/test_o122_etapa4_quem_usa.py:102-110` |
| Navegador | Preserva mouse, Tab, Enter, Esc, foco e largura. Acrescenta navegação pelo endereço antigo nas três larguras, com a limitação do B2 descrita acima. `app/escala/tests/test_o122_etapa4_quem_usa.py:124-142` |
| Fragmento autorizado | Mantém a prova de fragmento normal e a recusa do pedido legado. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:916-925` |

O teste do orçamento de consultas chamado `fragmento` agora mede o redirecionamento seguido da página inteira. A gaveta propriamente dita perdeu essa cobertura direta. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:184-186,859`)

## 5. Proibido e Pronto

| Exigência | Resultado |
|---|---|
| Criar, mudar, arquivar ou excluir escala | Respeitada. `app/escala/views.py:410-487` |
| Wizard e cópia | Respeitada nos diffs fornecidos. `app/templates/escala/_tipos_resultado.html:25,38,48,62` |
| Recusas do Excluir | Preservadas. `app/escala/views.py:165,459,588` |
| Recorte por posto | Preservado. `app/escala/escopo.py:8-25` |
| Conta de pessoas | Mesmo leitor. `app/escala/views.py:448-450` |
| Migration, ponto, folha e motor | Nenhuma alteração nos diffs fornecidos. |
| Consulta por pessoa ou escala dentro de laço | Nenhuma introduzida pela volta. `app/escala/views.py:413-436` |
| Item 7 | B2 remanescente. `app/templates/escala/tipos_lista.html:106` |
| Item 8 | Atalho implementado, agrupado por escala. `app/escala/views.py:410-426,524-527` |
| Item 9 | PDF pelo componente da casa, com as mesmas linhas e ordem. `app/templates/escala/_quem_usa.html:3`, `app/escala/views.py:427,478-487` |
| Pronto | Provas escritas para origem, larguras, PDF e supervisor. Execução [nao verificado]. `app/escala/tests/test_o122_etapa4_quem_usa.py:38-100,112-142` |

Nenhum órfão adicional encontrado. `abrirLegado()` conserva seu chamador. (`app/templates/escala/tipos_lista.html:136`)

**Teto confere pelos anexos x_1 e x_2.**

- Produto — 55 + 20 + 12 + 34 = **121/130**.
- Testes — 3 + 37 + 14 + 4 + 142 = **200/200**. [nao verificado]

O aval original registra 150/200. A entrega cabe também no teto mais estrito solicitado de 130/200. (`app/docs/CORTES.md:4170`) Comparação independente contra o commit-base [nao verificado].

## Fila

1. PDF com nomes compridos e 577 pessoas. (`app/core/relatorio_pdf.py:79-98`)
2. Rótulo numérico de filtro ausente das opções. (`app/core/filtro.py:267`)
3. Foco após fechamento nos endereços legados `todos` e `busca`. (`app/templates/escala/tipos_lista.html:123-130`)
4. Medição direta do orçamento de consultas da gaveta. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:859`)

B1 acolhido conforme o aval do item 7. Suíte, fotos, bateria e provas em execução [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 07:00 · sessao 8ccc353f825f · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: a abertura do fio pede novamente a lista antes mesmo de conferir se a conversa recebida ainda é a atual | proximo: brief do construtor | onde: app/templates/chamados/painel_gestao.html:519-520

**CENTRAL-DE-ACAO-LISTA-F5 — Peça 1**

O arquivo `x_1_aval.txt` foi lido pelo anexo fornecido. As referências a ele abaixo usam a numeração das linhas desse anexo. A identificação do commit pelo Git não pôde ser confirmada na cópia [nao verificado]. [nao verificado]

## A. MAPA — O caminho atual

| Passo | Comportamento | Onde |
|---|---|---|
| 1 | Clicar no cabeçalho expande os chamados já presentes na página. | `_lista_resumo.html:61-62`, `painel_gestao.html:385-389` |
| 2 | Clicar em Abrir fio ou num chamado chama `abrirFio`, passando a pessoa, o chamado de destino e o endereço do modal. | `_lista_resumo.html:85-88` |
| 3 | `abrirFio` abre a gaveta, reduz a largura da lista em 472 px e pede a conversa por `fetch`. | `painel_gestao.html:489-517` |
| 4 | `modal_fio_colaborador` verifica o direito, marca as mensagens recebidas como lidas, monta a conversa e marca as aberturas como lidas. | `app/chamados/views.py:1023-1045` |
| 5 | O HTML da conversa retorna. A primeira ação do cliente é chamar `atualizarListaCentral()`. | `app/chamados/views.py:1112`, `painel_gestao.html:518-519` |
| 6 | Só depois o cliente verifica se a abertura ainda é a atual, injeta o HTML e leva a conversa ao chamado escolhido. | `painel_gestao.html:520-539` |
| 7 | `atualizarListaCentral` chama `pedirLista`, que faz outro GET ao painel, com os filtros e a página atual. | `painel_gestao.html:425-434` |
| 8 | O servidor devolve o partial correspondente ao modo. O HTMX substitui o conteúdo de `#lista-chamados`. | `app/chamados/views.py:844-880`, `painel_gestao.html:431` |
| 9 | O cliente restaura os grupos expandidos, o foco, a rolagem e os números das pílulas. | `painel_gestao.html:303-318,372,391-405` |

### De onde vem o desconto de Mensagens

A escrita no banco acontece no pedido da **conversa**. `marcar_lidas` preenche `lido_dp_em` dos followups ainda não lidos, e `marcar_aberturas_lidas` altera `abertura_lida_dp` de falso para verdadeiro. (`app/chamados/services/nota.py:131-139`, `app/chamados/models.py:1205-1206`.)

No pedido seguinte da lista, `pessoas_nao_lidas` é recalculado, contando pessoas distintas com abertura ou mensagem não lida. Mensagens recebe o tamanho desse conjunto. Ao selecionar essa pílula, a consulta também restringe a lista ao conjunto, razão pela qual a pessoa desaparece. (`app/chamados/services/painel.py:234-242,349-350`.)

Há dois escritores posteriores do número:

- `atualizarPlacar`, a cada 120 segundos, enquanto a página está visível. Para as pílulas, compara o carimbo do placar com o da última lista. (`painel_gestao.html:320-364,376-382`.)
- `aplicarFiltros`, que copia os `data-n-*` do partial recém-recebido, atualmente sem verificar se o número envelheceu. (`painel_gestao.html:391-393`, `_lista_resumo.html:2-8`, `_lista_chamados.html:2-8`.)

O `hx-swap-oob` existe no filtro universal da casa. Na Central desta cópia, o mecanismo correspondente é `aplicarFiltros`. O envelope das ações do fio publica `HX-Trigger` para o toast. (`app/templates/core/_filtro_estados.html:7-14`, `painel_gestao.html:372,391-393`, `app/core/respostas.py:195-207`.)

## B. CENSO

Os nomes abreviados abaixo correspondem aos arquivos em `app/templates/chamados/` e seus `partials/`.

### Escritores

| Estado | Sítios |
|---|---|
| Lista | Busca, urgência, empresa, praça — `painel_gestao.html:147-153,176-205`. |
| Lista | Paginação Resumo — `_lista_resumo.html:12,17`. Paginação Detalhada — `_paginacao_chamados.html:6,11`. |
| Lista | Pílulas, saída da aba de encerrados — `painel_gestao.html:172,435-445`. |
| Lista | Troca de modo, por navegação da página inteira — `painel_gestao.html:407-415`. |
| Lista | Atualização após cobrança em massa — `painel_gestao.html:85`. |
| Lista | Re-render de ação no fio ou lote — `painel_gestao.html:369-375`. |
| Lista | Entrada comum `pedirLista`/`atualizarListaCentral` — `painel_gestao.html:430-434`. |
| Lista | Sucesso do GET do fio — `painel_gestao.html:519`. |
| Lista | Filtrar pela pessoa e limpar esse filtro — `painel_gestao.html:655-669`. |
| Lista | Cobrança individual, devolução e validação na Detalhada — `_js_cobranca.html:56`, `_busca_arquivados.html:88`, `_lista_chamados.html:132`. |
| Pílulas | Render inicial da Fila de trabalho — `painel_gestao.html:46-53,94-100`. HE — `:121-129`. Equipe e robô — `:133-140`. |
| Pílulas | Atualizador JSON e números do partial da lista — `painel_gestao.html:320-363,391-393`. |
| Não lida no banco | Followups e aberturas — `app/chamados/services/nota.py:131-139`, `app/chamados/models.py:1205-1206`, `app/chamados/views.py:1032-1045`. |
| Não lida na tela | Render do negrito, ponto azul e texto para leitor de tela — `_lista_resumo.html:77-80`. Classes, badge e cor de mensagens da Detalhada — `_lista_chamados.html:34,50,89`. |
| Estado dos grupos | `toggleGrp` altera `hidden`, `aria-expanded` e a seta — `painel_gestao.html:385-389`. |
| Gaveta da conversa | `abrirFio`, `fecharFio` e respectivos `_fioAberto`, visibilidade e margem — `painel_gestao.html:489-504,555-560`. |
| Gaveta da conversa | HTML recebido, destino dentro do fio e cabeçalho — `painel_gestao.html:521-539,544-553`. |
| Rolagem | Restauração depois de swap — `painel_gestao.html:311-318`. Retorno após limpar filtro de pessoa — `:667-669`. |
| Rolagem | Restauração geral de contexto — `app/templates/core/_posicao_volta.html:116-131,144-170`. |
| Nome preso | A barra de filtros já é sticky. O cabeçalho da pessoa atualmente pertence ao grid comum do cartão. — `painel_gestao.html:146`, `_lista_resumo.html:30-46,61-86`. |

### Leitores e entradas

| Estado | Sítios |
|---|---|
| Filtros efetivos | Metadados da lista consumidos pelo placar, paginação e volta de contexto — `_lista_resumo.html:2-8`, `_lista_chamados.html:2-8`, `painel_gestao.html:325-330,651-654`, `app/templates/core/_posicao_volta.html:65-66`. |
| Filtros da tela | Os oito campos em `filtrosDaTela` — `painel_gestao.html:425-428`. |
| Não lida | `pessoas_nao_lidas`, contagem individual e projeção para os grupos — `app/chamados/services/painel.py:238-242,383-387,415-416,529-530`. |
| Gaveta | Abrir fio e chamado no Resumo — `_lista_resumo.html:85,88`. |
| Gaveta | Clique na pessoa na Detalhada, acompanhado de `filtrarPorColab` — `_lista_chamados.html:44`. |
| Gaveta | Endereço contendo `colab_id`, `chamado_id`, `pergunta_id`, `foco` ou `_abrir_volta`, respeitando `so_filtro` — `painel_gestao.html:447-465`. |
| Gaveta | Raio-X fecha a gaveta genérica e chama `abrirFio` — `painel_gestao.html:609-622`. |
| Gaveta | Botão de fechar — `painel_gestao.html:282`. |
| Gaveta | Ficha completa lê `_fioAberto`. A guarda da requisição também o lê — `painel_gestao.html:484-487,520,539`. |
| Rolagem da lista | `beforeSwap` guarda `scrollTop`, grupos e foco — `painel_gestao.html:303-309`. |
| Rolagem da lista | `filtrarPorColab` guarda página e rolagem — `painel_gestao.html:655-657`. |
| Rolagem da lista | Captura de todos os elementos `[data-volta-scroll][id]` — `app/templates/core/_posicao_volta.html:44,90-95`. |
| Contexto do fio | A âncora publica `data-volta-painel="fio-…"` e a captura produz `_abrir_volta`. — `modal_fio.html:77`, `app/templates/core/_posicao_volta.html:72-89`. |

O pedido de propostas após render altera apenas o indicador de proposta dos cartões existentes. Continua independente do fluxo de leitura. (`_lista_resumo.html:105-119`.)

## C. DESENHO

### 1.1 — Abrir sem refazer a lista

**Previsão de 24 linhas de produto [nao verificado].**

1. Condicionar o pedido da linha 519 ao modo Detalhada, identificável pelo `data-modo` da lista. Preservar o GET do fio e a guarda da abertura atual. (`painel_gestao.html:519-539`, `_lista_resumo.html:5`, `_lista_chamados.html:5`.)
2. Publicar no retorno bem-sucedido do GET um carimbo de leitura do servidor, por exemplo `X-Fio-Lido-Em`, obtido após as duas escritas de leitura. (`app/chamados/views.py:1032-1045,1112`.)
3. Quando a resposta chegar, procurar a `.hx-grp[data-colab]` correspondente. Retirar o peso 700 e os dois spans do indicador não lido, preservando mensagem, hora e demais informações. (`_lista_resumo.html:61,77-80`.)
4. Descontar uma pessoa quando ela estava não lida e integrava a lista exibida. A operação deve ser idempotente por leitura da pessoa. (`painel_gestao.html:47,391-393`, `_lista_resumo.html:77-78`.)

**Proteção temporal**

Os carimbos existentes são:

| Carimbo | Significado |
|---|---|
| `data-lido-em` | Instante inicial da leitura da lista. `app/chamados/services/painel.py:234`, `_lista_resumo.html:7`. |
| `lido_em` do JSON | Instante inicial do placar calculado diretamente. `app/chamados/views.py:1005-1016`. |
| `lavrado_em` | Instante inicial da fotografia lavrada utilizada pelo placar. `app/core/management/commands/lavrar_badge_navbar.py:39-42,92-94`. |
| `data-placar-em` | Último carimbo aceito pelo atualizador periódico naquele elemento de metadados. `painel_gestao.html:345-349`. |

O desenho deve guardar os carimbos das leituras locais por pessoa e o carimbo da última contagem absoluta aceita, fora de `#filtros-efetivos`, pois esse elemento é substituído. Ambas as fontes de atualização de Mensagens passam pela mesma verificação de frescor. (`painel_gestao.html:345-349,391-393`.)

Enquanto houver abertura pendente de pessoa visível e não lida, preservar o número de Mensagens perante fotografias concorrentes. Uma fotografia pode já incorporar a leitura no banco antes de o HTML do fio chegar. No sucesso, aplicar o desconto uma vez e aceitar posteriormente fotografias comprovadamente posteriores. Essa precaução evita tanto o retorno do desconto quanto o desconto em dobro. (`app/chamados/services/painel.py:234-242`, `app/chamados/views.py:1032-1045`.)

Quando chegar uma lista antiga, retirar novamente o indicador das pessoas cuja leitura confirmada é posterior à fotografia. Uma lista suficientemente recente pode apresentar uma mensagem nova e legitimamente voltar a indicar não lida. (`_lista_resumo.html:7,77-80`, `painel_gestao.html:372,391-393`.)

O efeito de leitura da pessoa A ocorre antes da guarda visual da linha 520, mesmo que B já esteja aberta. A guarda continua impedindo que a conversa atrasada de A substitua B. Pessoa ausente da lista, inclusive a aberta pelo Raio-X, aguarda o próximo placar para ajustar o número. (`painel_gestao.html:519-539,609-617`, `x_1_aval.txt:9`.)

Falha HTTP, rede interrompida ou redirecionamento para login preservam o estado local de leitura. Hoje o GET verifica apenas `r.ok`, insuficiente para distinguir um login retornado com HTTP 200 após redirecionamento. (`painel_gestao.html:517,539`, `app/config/settings/base.py:108`.)

### 1.2 — Quem foi aberto permanece em Mensagens

**Previsão de 16 linhas de produto [nao verificado].**

**Contrato proposto:** parâmetro GET repetido `abertos`, contendo IDs das pessoas abertas durante a permanência naquele filtro e página.

- Receber números decimais positivos de até 19 dígitos, dentro da faixa do identificador, deduplicados e limitados a 100 IDs. O teto de 100 é uma proposta para comportar mudanças de integrantes durante sucessivos refazimentos da página [nao verificado]. Reusar o padrão existente em `app/chamados/views.py:885-890`.
- Parâmetro ausente significa conjunto vazio. A interpretação vale exclusivamente para Resumo em Mensagens. (`app/chamados/views.py:844-870`, `app/chamados/services/painel.py:349-350`.)
- Aplicar a união `pessoas_nao_lidas | abertos` somente na restrição da lista. O conjunto original permanece sendo a fonte de `mensagens` e `g.nao_lido`. (`app/chamados/services/painel.py:238-242,350,530`.)

O ponto correto da união é a linha 350. Ali o queryset já sofreu os recortes existentes de direito, busca, colaborador, empresa, praça, urgência e estado. Assim, um ID aberto ou fornecido manualmente continua sujeito ao universo autorizado. (`app/chamados/services/painel.py:113-132,318-350`, `app/chamados/views.py:844-880`.)

Os grupos retidos recebem os chamados e as contagens recalculados pelo serviço atual. Entram na ordenação existente e depois na paginação de 25 pessoas. Caso uma ação retire todos os chamados daquela pessoa do recorte, ela sai. (`app/chamados/services/painel.py:474-504,518-543`.)

**Memória no cliente**

Reusar `htmx:configRequest`, que já intercepta os pedidos da lista e determina `paginaPedida`. A memória pertence à combinação normalizada dos oito filtros e página, considerando a equivalência entre o modo Resumo explícito e o padrão. (`painel_gestao.html:366-368,425-434`.)

Registrar a intenção de abrir antes do GET, pois uma decisão em outro fio pode pedir a lista enquanto aquela leitura ainda está em andamento. Na falha, retirar a tentativa que jamais teve abertura bem-sucedida. (`painel_gestao.html:516-539,369-375`.)

Trocar filtro, busca ou página limpa a memória de retenção. Respostas de um contexto anterior ficam impedidas de repovoá-la. Os carimbos da proteção contra fotografias antigas têm vida própria, pois trocar página não desfaz uma leitura confirmada. (`painel_gestao.html:366-368,425-445`, `x_1_aval.txt:9-10`.)

**Caso-limite:** uma requisição da lista já enviada antes do clique pode omitir a pessoa que acabou de ser lida. O partial sozinho não permite saber se ela desapareceu pela leitura ou pela saída real do recorte. Se o mesmo pedido explícito continuar válido, o construtor deve reconciliá-lo com os IDs agora conhecidos, repetindo somente essa intenção de atualização. A abertura ordinária permanece sem pedido adicional da Central. (`_lista_resumo.html:2-8,59-103`, `painel_gestao.html:366-375,430-434`.)

### 1.3 — Cartão e chamado marcados

**Previsão de 9 linhas de produto [nao verificado].**

Guardar a pessoa selecionada e, separadamente, o ID do chamado efetivamente clicado. O botão Abrir fio passa `g.fio_id` mesmo quando o usuário escolheu apenas a pessoa. Por isso, distinguir a origem do clique por um argumento opcional ou pelo ID do elemento de origem. (`_lista_resumo.html:85,88`.)

Uma única rotina aplica `#eff6ff` ao cartão correspondente e ao chamado escolhido, quando presente. Chamá-la na abertura, no fechamento e depois de restaurar os grupos expandidos durante um swap. (`_lista_resumo.html:30,46`, `painel_gestao.html:311-315,489-504,555-560`.)

Ao mudar de pessoa, a seleção anterior é retirada. Ao fechar, a seleção desaparece. Raio-X e endereço direto marcam os elementos encontrados. Uma busca por elemento inexistente termina sem erro. (`painel_gestao.html:447-465,609-617`, `x_1_aval.txt:11`.)

A marca antiga da Detalhada usa `r.dataset.colab`, enquanto o atributo daquela tabela é `data-colaborador-id`. A correção segue na fila indicada no aval. (`painel_gestao.html:493`, `_lista_chamados.html:36`, `x_1_aval.txt:8`.)

### 1.4 — Conservar a altura e o foco

**Previsão de 8 linhas de produto [nao verificado].**

A margem de 472 px altera a largura dos cartões e pode produzir quebras no nome, nos indicadores do cartão, nos três quadros superiores e na barra de filtros. Preservar apenas `scrollTop` deixa o elemento em outra altura da janela. (`painel_gestao.html:41,45,106,135,146,504`, `_lista_resumo.html:35,46,69`.)

A correção proposta é:

1. Guardar o ID do elemento clicado e seu `getBoundingClientRect().top` imediatamente antes da alteração de largura.
2. Alterar a largura e ajustar a barra superior.
3. Medir novamente a posição do mesmo elemento após o rearranjo.
4. Somar a diferença entre as duas medidas a `#lista-scroller.scrollTop`. Confirmar a compensação no próximo frame quando necessário.
5. Restaurar o foco com `preventScroll`, resolvendo o elemento pelo ID, inclusive depois de uma troca de HTML.

O ajuste deve ocorrer tanto na abertura quanto no fechamento. Pode alcançar o limite natural da rolagem. Nesse caso, o restante da diferença é a limitação expressamente prevista no aval. (`painel_gestao.html:260,303-318,503-504,555-560`, `x_1_aval.txt:12`.)

Caso o chamado tenha desaparecido numa decisão, reaproveitar a recuperação de foco pelo cabeçalho da pessoa e pelo alvo da lista. (`painel_gestao.html:314`.)

### 1.5 — Cabeçalho preso no alto

**Previsão de 7 linhas de produto [nao verificado].**

O ancestral de rolagem adequado já existe em `#lista-scroller`, com `overflow:auto`. Entre ele e o cabeçalho, os contêineres atuais do Resumo não estabelecem outro ancestral de rolagem. (`painel_gestao.html:260-263`, `_lista_resumo.html:30,58-62`.)

Hoje o botão do cabeçalho, telefone e Abrir fio são três irmãos do grid. Aplicar sticky somente ao botão deixaria os outros dois para trás. (`_lista_resumo.html:33,43-45,62-85`.)

Reunir os três elementos em um cabeçalho comum com as mesmas colunas e folgas. Em desktop, esse cabeçalho recebe `position:sticky;top:0`, fundo opaco herdado do cartão e camada superior ao corpo, cujo `z-index` atual é 1. O limite do próprio cartão faz o cabeçalho sair quando acabam seus chamados. Preservar a borda da esquerda, a separação do corpo e o fundo azul quando selecionado. (`_lista_resumo.html:30-46,61-100`.)

Reusar `toggleGrp` para o clique no espaço livre do novo cabeçalho, preservando telefone, botão Abrir fio e teclado. O arranjo de até 600 px pode conservar o grid atual mediante `display:contents` no wrapper. (`_lista_resumo.html:47-56,61-62,84-85`, `painel_gestao.html:385-389`.)

### 1.6 — Os três quadros na mesma linha

**Previsão de 11 linhas de produto [nao verificado].**

A gaveta retira 472 px da largura do painel esquerdo. A largura nominal disponível a 1920 é aproximadamente 1422 px, considerando as medidas da casca. (`painel_gestao.html:504`, `app/static/css/hasner-ponto.css:277-295`.)

**Quantos pixels faltam hoje:** [nao verificado]. O anexo não contém dimensões renderizadas, fonte efetivamente usada nem valores atuais dos contadores.

O construtor deve medir a soma das larguras necessárias aos três quadros, mais os dois intervalos de 10 px, descontando a largura disponível do contêiner. Medir antes e depois de recolher o robô. (`painel_gestao.html:41,43,104,133-140`.)

A parte cinza a recolher é o span que contém o ícone de robô, `#auto-hoje` e `#auto-7d`. Manter os dois números no DOM e usar a dica do quadro Equipe para apresentar seus valores e períodos enquanto estiver recolhido. (`painel_gestao.html:133-140`.)

Reusar o atualizador periódico, que já escreve os dois números, e a mesma rotina de dimensionamento depois do swap de lista, da abertura e do fechamento. O dimensionamento deve terminar antes da compensação de altura do item 1.4. (`painel_gestao.html:343-363,372,503-504,555-560`.)

Se ainda houver falta, preservar `flex-wrap:wrap` e registrar no AVISO AO RONALD o déficit medido à resolução de 1920. A 1366 a quebra está autorizada. (`painel_gestao.html:41`, `x_1_aval.txt:14,30`.)

## D. CORRIDAS

| Sequência | Resultado exigido do desenho | Referência |
|---|---|---|
| Abrir A e depois B, B responde primeiro | B continua sendo a conversa selecionada. Os sucessos de ambas retiram os respectivos indicadores e descontam cada pessoa uma vez. | `painel_gestao.html:519-539` |
| A responde depois de fechar a gaveta | A leitura confirmada ainda produz seu efeito na linha existente. A gaveta permanece fechada. | `painel_gestao.html:520,555-560` |
| Placar chega durante a abertura | Preservar Mensagens até ser possível aplicar o desconto sem duplicidade. | `painel_gestao.html:345-349`, `app/chamados/views.py:1032-1045` |
| Lista antiga chega depois da leitura | Reaplicar o estado lido e conservar o número atual. Reconciliar a retenção se o pedido explícito saiu antes do clique. | `painel_gestao.html:372,391-393`, `_lista_resumo.html:7,77-80` |
| Decisão em Mensagens | O pedido normal da ação inclui os abertos. A pessoa permanece se tiver chamados no recorte, com contagens atuais, sem contar a leitura antiga em Mensagens. | `painel_gestao.html:369-375`, `app/chamados/services/painel.py

[truncado em 20000 de 31850 caracteres]

## 31/12 06:57 · sessao ff79021c5284 · - · - · origem=Ronald (tmux)

**Frontend — referências consolidadas**

- O refazimento na abertura está em `app/templates/chamados/painel_gestao.html:519`, antes da guarda contra resposta atrasada na linha 520. A atualização por ações permanece nas linhas 369–374.
- O placar compara `lavrado_em` ou `lido_em` com a fotografia da lista nas linhas 345–350. A troca da lista escreve os números novamente nas linhas 391–393. A proteção precisa abranger ambos os escritores e preservar o tempo da última contagem absoluta aceita.
- O sinal não lido do resumo vem de `app/templates/chamados/partials/_lista_resumo.html:77–80`. O botão Abrir fio também passa um identificador de chamado na linha 85, portanto precisa distinguir a origem do clique para marcar apenas o cartão.
- O cabeçalho sticky exige reunir os três elementos irmãos das linhas 62–85 do resumo num cabeçalho comum. A lista já tem o ancestral de rolagem adequado em `app/templates/chamados/painel_gestao.html:260`. O corpo possui `z-index:1` em `app/templates/chamados/partials/_lista_resumo.html:45`, portanto o cabeçalho necessita camada superior e fundo opaco.
- A correção de altura deve medir o elemento clicado imediatamente antes de mudar `marginRight` e recalcular depois do rearranjo da barra e dos cartões. Restaurar foco por ID com `preventScroll`, reaproveitando as linhas 303–318 do painel.
- A largura nominal disponível a 1920 com a gaveta aberta é aproximadamente 1422 px, antes de eventual barra de rolagem, conforme `app/static/css/hasner-ponto.css:277–295` e `app/templates/chamados/painel_gestao.html:504`. A falta efetiva em pixels permanece [não verificado].
- O robô pode ser recolhido mantendo seus dois elementos numéricos no DOM, `app/templates/chamados/painel_gestao.html:140`. O atualizador periódico já escreve ambos nas linhas 343–363. A dica do quadro pode ler os mesmos valores.
- A marca temporal da leitura precisa nascer no servidor depois das escritas de leitura em `app/chamados/views.py:1035` e `:1045`. Uma resposta redirecionada para login não pode provocar alteração local.
- O envelope de ações pode devolver HTTP 200 também em recusas e publicar `HX-Trigger`, conforme `app/core/respostas.py:195–207`. O comportamento atual de refazer a lista após esse envelope está em `app/templates/chamados/painel_gestao.html:374`.
- Estimativa de 56–76 linhas de produto, incluindo retenção e carimbo do backend. A contagem definitiva exige o diff do construtor [não verificado]. Todas as referências e os pormenores do censo foram enviados ao agente principal.

_2416 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
