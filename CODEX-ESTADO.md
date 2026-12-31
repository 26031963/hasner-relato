# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 14:32** · publicado em **31/12/2026 14:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 14:32 · sessao ed54ef536bb2 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED e mutante | onde: app/chamados/tests/test_conversa_em_lote.py:213

- **N-1:** aplicado `pk__in` às dez perguntas. Todas têm data de turno, validação às 12h e ficam sem carimbo de materialização. Nenhuma outra condição as exclui do lote às 17h (`test_conversa_em_lote.py:193,213`, `fio.py:468`). [nao verificado]
- **N-2:** afirmação final preservada integralmente (`test_conversa_em_lote.py:217`).

**Mutante x_1:** substituir a condição de `fio.py:478` por `if False` mantém todas as cargas preenchidas. O `cargas.clear()` não dispara e a afirmação final deve falhar (`fio.py:479-481`, `test_conversa_em_lote.py:217`). Execução do mutante [nao verificado].

**Tamanho final:** 319 linhas. Diff de +1/-1, saldo zero. Somente `app/chamados/tests/test_conversa_em_lote.py:213` alterado.

Suíte e RED aguardam execução pela sessão [nao verificado]. [nao verificado]

## 31/12 14:31 · sessao ad54f1b476dc · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: trocar | onde: app/templates/chamados/partials/_lista_resumo.html:113

**1. A causa**

- O servidor pagina as 25 pessoas e depois reúne as retidas à página. O navegador recebe os 26 cartões já montados. `app/chamados/services/painel.py:505-509`
- O pedido de propostas recolhe todos os cartões e envia seus números. A view recusa acima de 25. `_lista_resumo.html:111-117`, `app/chamados/views.py:890-892`
- O dono reproduz entrando em Mensagens, abrindo uma pessoa, decidindo um chamado e deixando outro ativo. Se houver 25 outras pessoas não lidas, a lista refeita terá 26. `app/chamados/tests/test_smoke_central_limpa.py:276-294`
- Com somente 24 outras pessoas, cabem as 25. A troca de lista antes do `requestAnimationFrame` também pode impedir o pedido excedente. `_lista_resumo.html:114-115`. Motivo das aprovações anteriores [nao verificado].

**2. Bloqueia a subida?**

Sim. A retenção introduzida pela peça rompeu o limite que já existia no pedido de propostas. `x_1_peca.diff` (anexo), `app/chamados/services/painel.py:505-509`.

A reprodução ocorreu pela porta HTTP usada pela tela. O PRINCIPIO e a LEI-AKITA 6 obrigam a cura. `CLAUDE.md:24-25,166-171`.

**3. Cura na origem**

A pessoa retida precisa participar da conferência. O servidor não preenche `tem_proposta` na montagem dos grupos. `app/chamados/services/painel.py:475-554`, `_lista_resumo.html:73`.

Dividir o pedido em lotes de 25 preserva a retenção e o limite expressamente testado em `app/chamados/tests/test_central_rapida.py:231-241`.

Em `_lista_resumo.html:113`, substituir por

```javascript
    const lotes = [];
    for (let i = 0; i < linhas.length; i += 25) {
      lotes.push(new URLSearchParams(linhas.slice(i, i + 25).map(l => ['colab_id', l.dataset.colab]))); [nao verificado]
    }
```

Em `_lista_resumo.html:117-119`, substituir por

```javascript
        const respostas = await Promise.all(lotes.map(params => fetch(lista.dataset.propostasUrl + '?' + params)));
        if (respostas.some(r => !r.ok)) throw new Error('propostas');
        const dados = {propostas: (await Promise.all(respostas.map(r => r.json()))).flatMap(d => d.propostas)};
```

Sete linhas acrescentadas de produto. A atualização dos sinais e o aviso de falha continuam nas linhas 120-121. Total estimado de 93/95 pelo anexo x_3. Contagem independente por Git [nao verificado].

**4. A prova**

O teste atual depende do instante do pedido. Trocar a linha 292 de `app/chamados/tests/test_smoke_central_limpa.py` por uma espera que também exija a consulta de todos os cartões após o POST.

```javascript
await esperar('Lista e propostas refeitas', () => !g.isConnected && (f.lotado || pessoa(f.id)) && !um('#resumo-chamado-'+f.a) && (!f.lotado || [...document.querySelectorAll('.hx-grp')].every(l => performance.getEntriesByType('resource').some(e => e.startTime >= performance.getEntriesByName(new URL(f.href, location.href).href).at(-1)?.responseEnd && new URL(e.name).pathname === um('#lista-resumo').dataset.propostasUrl && new URL(e.name).searchParams.getAll('colab_id').includes(l.dataset.colab)))));
```

Zero linhas adicionais no teste da peça. O erro 400 derruba a conferência do console existente. `app/chamados/tests/test_smoke_central_limpa.py:114`. Execução da troca [nao verificado].

**5. DECIDIDO PELA LEI-AKITA 6 — opção (i), trocar agora.**

A cura pertence à mesma volta, ainda sem prova verde. O defeito provado no caminho deve ser corrigido imediatamente, dentro do aval vigente. `CLAUDE.md:24-25,166-176,231-234`. O teto continua 95/180 pelo anexo `x_4_aval_1235.txt:2`. [nao verificado]

Nenhum arquivo alterado. Os três anexos solicitados estavam ausentes da cópia e foram consultados pelo texto fornecido.

PERGUNTAS DE LEI: 0

## 31/12 14:22 · sessao 146aadb3e9c9 · O280 · leitura · origem=Code

RESUMO: achado | proximo: corrigir os casos, responder as lacunas restantes e aprovar a divisão da fatia 9 | onde: app/docs/CORTES.md:2446,3859; app/docs/PROMPTS.md:215

O estudo tem um erro importante na pausa indenizada, perguntas que a lei já respondeu e referências deslocadas. Recomendo dividir a construção entre excedente semanal e descanso, mantendo a regra 52 aberta. `app/docs/PROMPTS.md:215–216,2956` e `app/docs/CORTES.md:2446,3859`.

Os anexos foram examinados pelo texto fornecido. Não houve alteração de arquivos. A identidade do hash e a execução dos testes ficaram [nao verificado]. [nao verificado]

# A. As quinze perguntas

## F9-1 — Competência da semana cortada

**DECIDIDO PELA LEI EC141-PA9-PA10-1112-1250.**

> “o conhecido apos dia 20 vai uma vez na folha seguinte marcado origem dezembro”

`app/docs/PROMPTS.md:3751`.

L-026 determina a janela da empresa e L-085 conserva o dia da jornada para a contagem semanal. A aplicação conjunta dessas regras responde ao B09.

A semana de 18 a 24/01 tem 2.700 minutos trabalhados e limite de 2.520. Os 180 minutos adicionais são conhecidos após o fechamento da primeira competência e entram uma vez na competência 02/2027, com sua origem identificada. O rateio de 108 e 72 minutos é dispensável. `app/docs/LEIS.md:77,119,125` e `app/docs/PROMPTS.md:3751`.

## F9-2 — Troca de vínculo ou escala dentro da semana

**DECIDIDO PELA LEI EC141-PELO-CADASTRO-2612-1715 e L-132.**

> “a lista por pessoa, com nome, empresa e minutos a pagar, descontado o que ja saiu como HE, folga trabalhada ou feriado”

`app/docs/CORTES.md:2446`.

> “jornada nao atravessa troca de vinculo”

`app/docs/LEIS.md:155`.

A separação das jornadas preserva o cadastro vigente de cada dia. A apuração semanal acompanha a mesma pessoa no emprego contínuo.

B11:

- Primeiro vínculo: `2 × 540 = 1.080`.
- Segundo vínculo: `3 × 510 = 1.530`.
- Excedente: `1.080 + 1.530 − 2.520 = 90 minutos`.

Criar dois tetos integrais eliminaria os 90 minutos. `app/docs/CORTES.md:2442,2446`.

## F9-3 — Admissão ou desligamento no meio da semana

**DECIDIDO PELA LEI EC141.**

> “42 h de 16/12/2026 a 15/12/2027”

`app/docs/CORTES.md:2442`.

O limite estabelecido é semanal. No B12, os três dias efetivamente trabalhados totalizam 1.584 minutos.

`max(0, 1.584 − 2.520) = 0 minuto de HE semanal.`

O documento citado pelo estudo em `app/docs/RELATO-ARQUIVO.md:45652` pergunta pela proporcionalidade dos dias previstos **no banco de horas**. A referência não fundamenta a criação de 72 minutos de HE semanal.

O recorte posterior ao desligamento tem zero semanas de DSR preservado ou perdido. `app/docs/FILA.md:21`.

## F9-4 — Fração da carga semanal mista

**DECIDIDO PELA LEI EC141-SOLTA-E-MEDE-2112-0155.**

> “teto da semana mista (42h34, C1 do DOSSIE_v2)”

`app/docs/CORTES.md:1186`.

O limite daquela semana é expressamente 2.554 minutos. No B10, o excedente é de **146 minutos**.

A composição da carga pelas vigências deve usar os sete dias da semana. Conservar a fração durante a conta e convertê-la uma única vez evita arredondamentos acumulados. A referência de dezembro já estabelece o resultado inteiro. `app/docs/CORTES.md:1186,2442`.

A carga própria do posto vem de `cargas_nas_datas`. A eventual diferença de arredondamento em outros postos precisa ser demonstrada antes de justificar outra decisão financeira. `app/core/regua_cct.py:316–349`.

## F9-5 — Tolerância na semana

**DECIDIDO PELA LEI TOLERANCIA-PELO-CADASTRO-0712-1445.**

> “atraso e HE leem a MESMA regra do cadastro Sindicato.tolerancia_marcacao_min e tolerancia_dia_min (Art.58 par.1); Sindicato sem valor = lei (5/10), nunca zero nem 10/20”

`app/docs/PROMPTS.md:3636`.

O resultado da tolerância diária precisa ser respeitado na composição dos minutos candidatos a HE semanal. A soma do trabalho físico permanece conhecida.

| Caso | HE diária | HE semanal adicional |
|---|---:|---:|
| B02 — 5 minutos tolerados | 0 | 0 |
| B03 — 6 minutos | 6 | 0 |
| B04 — 10 minutos tolerados | 0 | 0 |
| B05 — 11 minutos | 11 | 0 |

O corte de 31/12 reafirma esses limites para o motor novo. O multiplicador semanal do motor antigo não constitui uma segunda tolerância autorizada. `app/docs/CORTES.md:4616` e `app/ponto/motor_calculo_v2.py:3625–3653`.

## F9-6 — Unidade da HE semanal noturna

**PERGUNTA DE LEI.**

Candidatas lidas:

- L-035 e L-036 definem a prorrogação e a hora noturna reduzida ou simples. Não fixam a unidade do excedente semanal. `app/docs/LEIS.md:85–86`.
- L-034 seleciona o regime aplicável. `app/docs/LEIS.md:84`.
- As convenções definem a conversão noturna conforme o regime. `app/docs/LEIS.md:998,1042`.
- EC141 fixa a carga e determina as deduções, sem explicitar a comparação semanal entre minutos legais e físicos. `app/docs/CORTES.md:2442,2446`.

**Situação:** quando alguém trabalha de noite, o limite da semana conta as horas do relógio ou as horas noturnas reduzidas?

- A. Relógio. B17 gera 120 minutos de HE.
- B. Minutos legais. B17 gera 222,857 minutos de HE.

**Recomendação:** B, quando incidir a hora reduzida. Todas as parcelas deduzidas precisam estar na mesma unidade. `app/docs/LEIS.md:85–86`.

**Medida:** pessoas e semanas elegíveis cujo excedente muda entre as duas contas, com a diferença em minutos. Resultado [nao verificado].

## F9-7 — Atribuição da HE semanal aos períodos

**PERGUNTA DE LEI.**

Candidatas lidas:

- L-085 identifica o dia da jornada. `app/docs/LEIS.md:119`.
- L-035 identifica o noturno. `app/docs/LEIS.md:85`.
- O corte de ancoramento determina “no fim da jornada de CADA PERIODO”, mas pressupõe que se conheça o período de origem da HE. `app/docs/PROMPTS.md:344`.
- EC141 impede pagar novamente as parcelas remuneradas, sem escolher o período do excedente residual. `app/docs/CORTES.md:2446`.

**Situação:** quando sobram horas extras da semana, elas pertencem ao trabalho adicional do fim da semana ou são distribuídas entre os horários trabalhados?

- A. Atribuição cronológica aos últimos trechos elegíveis. B17 teria 120 minutos de HE, dos quais zero noturno.
- B. Distribuição proporcional. B17 teria os mesmos 120 minutos de HE, dos quais `120 × 720 ÷ 2.640 = 32,727` noturnos.

**Recomendação:** A, preservando os trechos de origem e excluindo os minutos já remunerados. `app/docs/CORTES.md:2446`.

**Medida:** pessoas com excedente semanal residual e combinação de trabalho diurno e noturno. Resultado [nao verificado].

## F9-8 — Falta em semana com dois repousos

**PERGUNTA DE LEI.**

Candidatas lidas:

- L-039 define “FALTA TEM UM SIGNIFICADO = decidida”. `app/docs/LEIS.md:89`.
- L-088 exige dia previsto sem trabalho e sem justificativa. O furo permanece em aberto. `app/docs/LEIS.md:122`.
- L-091 determina o regime pelo desenho da escala. `app/docs/LEIS.md:126`.
- A suspensão “desconta a jornada prevista do dia + perde o DSR da semana”. `app/docs/CORTES.md:692`.
- EC141 estabelece dois repousos desde 16/12, sem determinar quantos deles uma falta elimina. `app/docs/CORTES.md:2442`.

**Situação:** quando uma pessoa tem dois descansos na semana e falta injustificadamente um dia, perde a remuneração dos dois descansos ou só de um?

- A. Perde ambos. Na referência ilustrativa de B13, 1.008 minutos de repouso e zero reflexo.
- B. Perde um. Na mesma referência, 504 minutos de repouso e conserva 15 minutos de reflexo.

**Recomendação:** B, enquanto falta fundamento expresso para retirar ambos. O valor efetivo do repouso depende do regime remuneratório. `app/docs/FILA.md:34–36,53`.

**Medida:** pessoas com dois repousos e falta ou suspensão decidida, encerrada e sem cobertura. Resultado [nao verificado].

## F9-9 — Juiz dos repousos remunerados

**PERGUNTA DE LEI.**

A identificação das datas já tem autoridade:

- `EscalaColaborador.eh_dia_trabalho` responde pelo dia conforme célula e escala. `app/core/juizes.py:193` e `app/escala/models.py:1336–1363`.
- `folga_lancada_do_dia` responde pela folga vigente da pessoa. `app/core/juizes.py:213` e `app/ponto/precedencia.py:244–271`.
- EC141 informa a quantidade geral de repousos. `app/docs/CORTES.md:2442`.

L-024, L-086 e REGRA-51-A disciplinam previsto, folga trabalhada e exclusão da dobra de feriado. Nenhuma dessas disposições define o multiplicador do reflexo quando um repouso previsto foi trabalhado. `app/docs/LEIS.md:75,120` e `app/docs/CORTES.md:3859`.

**Situação:** se a pessoa trabalha em um dos dois descansos previstos, sem outro descanso comprovado, o reflexo das extras considera um ou dois repousos?

- A. Um repouso. `120 ÷ 6 × 1 = 20 minutos`.
- B. Dois repousos. `120 ÷ 6 × 2 = 40 minutos`.

**Recomendação:** A. Quando faltar informação da compensação, o motor deve declarar a dúvida e encaminhar o cadastro ao DP, conservando os fatos conhecidos. `app/docs/LEIS.md:124`.

**Medida:** pessoas com dois repousos previstos, trabalho em um deles e situação da compensação identificada. Resultado [nao verificado].

## F9-10 — Divisor do reflexo com abono inteiro

**PERGUNTA DE LEI.**

Candidatas lidas:

- FALTA-COM-ABONO determina “O descanso semanal ja segue a cobertura”. Resolve a perda do descanso. `app/docs/CORTES.md:3359`.
- O catálogo considera o dia abonado cumprido. `app/ponto/catalogo/ausencias.py:9–19`.
- REGRA-51-A exclui a dobra de feriado da base. `app/docs/CORTES.md:3859`.
- F12 prova o divisor por dias trabalhados, sem caso equivalente de abono inteiro. `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.

**Situação:** um dia totalmente abonado entra na divisão das horas extras usadas para calcular o reflexo do descanso?

- A. Quatro dias efetivamente trabalhados. `60 ÷ 4 × 2 = 30 minutos`.
- B. Cinco dias cumpridos, incluindo o abonado. `60 ÷ 5 × 2 = 24 minutos`.

**Recomendação:** A, pelo critério de dias trabalhados da regra 51. `app/ponto/tests/test_o280_bateria_da_lei.py:1602`.

**Medida:** pessoas e semanas com HE, abono integral e repousos preservados. Resultado [nao verificado].

## F9-11 — Primeiro DSR do horista

**PERGUNTA DE LEI.**

Candidatas lidas:

- L-026 define a competência. `app/docs/LEIS.md:77`.
- L-095 define a autoridade da lavra. `app/docs/LEIS.md:115`.
- CMP-09, CMP-10 e CMP-11 registram expressamente a lacuna de base, divisor e arredondamento. `app/docs/FILA.md:34–36`.
- INVENTARIO-LEIS-2711-1935 destina esses casos para fora do TXT. `app/docs/PROMPTS.md:3170`.

**Situação:** como calcular o primeiro descanso remunerado de quem recebe por hora e começa a trabalhar na quarta-feira?

- A. Dividir pelos três dias do vínculo: `1.584 ÷ 3 × 2 = 1.056 minutos`.
- B. Dividir pelos cinco dias úteis da escala: `1.584 ÷ 5 × 2 = 633,6 minutos`.

**Recomendação:** A, confirmando o regime horista e a base remunerável. Esta questão pode permanecer aberta sem impedir a conta do excedente semanal. `app/docs/FILA.md:34–36`.

**Medida:** admissões de horistas no decorrer da semana, com diferença entre as duas bases. Resultado [nao verificado].

## F9-12 — Atraso parcial injustificado

**DECIDIDO PELA LEI PARCIAL-NAO-E-DIA-3012-1645, L-039 e L-088.**

> “ausencia aprovada de tipo atraso ou saida_antecipada nunca vira dia de falta nem minuto de falta”

> “As horas que faltaram saem pela pontualidade que o motor ja apura”

`app/docs/CORTES.md:4190`.

B20 tem seis minutos descontáveis de pontualidade, zero minuto de falta e zero perda de DSR **por falta**. O catálogo associa a perda à ausência que desconta como falta. `app/docs/LEIS.md:89,122` e `app/ponto/catalogo/ausencias.py:9–19`.

A L-091 trata da definição do regime pela geometria da escala e não estabelece consequência remuneratória para o atraso. `app/docs/LEIS.md:126`.

## F9-13 — Folga trabalhada na base do reflexo

**DECIDIDO PELA LEI REGRA-51-A-2912-2104 e L-095.**

> “A dobra do feriado nao entra na base do reflexo das extras no repouso”

`app/docs/CORTES.md:3859`.

A L-095 enumera HE50, HE100, HE de feriado e folga trabalhada como rubricas próprias. A EC141 também distingue expressamente “HE, folga trabalhada ou feriado”. `app/docs/LEIS.md:115` e `app/docs/CORTES.md:2446`.

Assim, o reflexo **das extras** usa os 120 minutos de HE comum do B07. A folga trabalhada conserva sua remuneração própria. O TXT confirma essa classificação no contrato de rubricas. `app/folha/export.py:519–523`.

Com um repouso reconhecido, o reflexo é `120 ÷ 6 = 20 minutos`. A quantidade de repousos continua sujeita à F9-9.

## F9-14 — Pausa indenizada, HE semanal e banco

**PERGUNTA DE LEI, exclusivamente quanto ao banco em dia comum.**

A parte da HE já está resolvida pelo corte BUG-HE-INTRA-DOBRADA:

> “no dia com intra suprimida indenizada o suprimido nao entra no excedente da HE”

> “nenhum minuto do dia pago em duas rubricas”

`app/docs/PROMPTS.md:215–216`.

A L-031 mantém a indenização e o corte de 31/12 conserva o intervalo indenizável no trabalho efetivo. `app/docs/LEIS.md:79–80` e `app/docs/CORTES.md:4571`.

A conta correta do B16 é:

- Trabalho: 2.580 minutos.
- Carga: 2.520 minutos.
- Indenização: 60 minutos.
- HE semanal residual: `max(0, 2.580 − 2.520 − 60) = 0`.

A recomendação do estudo de pagar outros 60 minutos de HE contraria o corte.

Quanto ao banco, FERIADO-C1-LEIS-2511 determina literalmente:

> “banco congela no dia em dobra (suprimido no dia comum vai a fila como pergunta)”

`app/docs/PROMPTS.md:2956`.

**Situação:** quando existe acordo de compensação, a hora da pausa trabalhada e já indenizada também gera crédito no banco de horas?

- A. Crédito adicional de 60 minutos.
- B. Crédito zero para essa parcela.

**Recomendação:** B. Manter a pergunta para quando a regra do banco for construída. `app/docs/PROMPTS.md:215–216,2956`.

**Medida:** pessoas com acordo comprovado, pausa indenizada em dia comum e diferença no saldo pelas duas opções. Resultado [nao verificado].

## F9-15 — Que banco de horas a fatia encerra?

**CADASTRO OU AVISO.**

A compensação convencional exige acordo e condições comprovadas. O simples cadastro da permissão sindical é insuficiente. `app/docs/LEIS.md:971,1012–1013,1074–1075` e `app/core/models.py:68–72`.

O destino do saldo atualmente exibido já tem decisões escritas:

> “Banco de horas segue como esta (sem lei; nao exportado)”

`app/docs/PROMPTS.md:1223`.

> “o banco de horas FICA como no main”

`app/docs/PROMPTS.md:3635`.

A rescisão deve ler o saldo gravado do último fechamento fechado, com indicação da competência. `app/docs/PROMPTS.md:3527`.

**Resposta do motor novo:** banco indeterminado, com a causa correspondente ao acordo ou às condições indisponíveis. A regra 52 fica aberta.

No B19, os 60 minutos de HE são devidos. O saldo aritmético pela carga contratual é zero, enquanto a referência fixa antiga produz −240 minutos. Sem acordo comprovado, esse último número não demonstra dívida do empregado. `app/ponto/motor_calculo_v2.py:3910–3942`.

O saldo ainda possui leitores:

| Leitor | Fonte |
|---|---|
| Fechamento | `app/ponto/services/fechamento.py:1384,1478,1544` |
| DiaPago e ajuste mensal | `app/ponto/services/dia_pago.py:42,371,578–591,613` |
| Rescisão | `app/folha/services/rescisao.py:108–123` |
| PDF e cartão | `app/relatorios/pdf_espelho.py:254,518–521` e `app/relatorios/cartao_pela_celula.py:111,187–188` |
| Painel e Gestão da Folha | `app/templates/ponto/partials/painel_fechamento.html:37–38` e `app/templates/folha/_gestao_pessoa.html:43` |

O uso efetivo desses leitores em produção está [nao verificado].

# B. O teto

## B.1. O menor recorte inteiro

O mapa fornecido, seção 6.1, prevê **220 linhas de produto, 150 de teste e duas voltas**. O estudo estima 295 e 210, uma diferença de 75 e 60 linhas. A contagem física da construção está [nao verificado]. [nao verificado]

Recomendo começar pela **regra 17 inteira**, o excedente semanal, condicionada às respostas F9-6 e F9-7.

Minha estimativa para esse recorte é:

| Entrega | Produto | Teste | [nao verificado]
|---|---:|---:|
| Conta semanal, unidade, deduções e origem | 95 | 90 |
| Alimentação e semanas completas | 45 | 30 |
| Porta de leitura e selo | 35 | 4 |
| **Total** | **175** | **124** |

Estimativa [nao verificado], apoiada nos corpos existentes de `app/ponto/calculador/dia_e_pares.py:73–107`, `app/ponto/calculador/noturno.py:88–159` e `app/ponto/management/commands/diff_calculador.py:69–101`.

Enquanto isso:

- Regra 50: perda de DSR ainda indeterminada.
- Regra 51: reflexo ainda indeterminado.
- Regra 52: banco indeterminado, conforme F9-15.

Esses ajustes continuam fora da nova conta até suas respectivas entregas. `app/ponto/calculador/regras.py:550–564`.

## B.2. O tamanho da fatia inteira

O código confirma que o problema ultrapassa a escrita de três fórmulas:

- A conta semanal antiga ocupa `app/ponto/motor_calculo_v2.py:3625–3653`.
- DSR e reflexo ocupam dois corpos, `app/ponto/motor_calculo_v2.py:3032–3120,3944–3990`.
- O saldo comercial tem outro corpo, `app/ponto/motor_calculo_v2.py:3910–3942`.
- A porta nova ainda precisa receber semanas completas e encerramento com horizonte uniforme. `app/ponto/calculador/dia_e_pares.py:73–86` e `app/ponto/turnos.py:2228–2277`.

Esses tamanhos sustentam a necessidade de um teto superior ao mapa, embora não comprovem a contagem exata proposta.

| Recorte | Regras | Produto | Teste | [nao verificado]
|---|---|---:|---:|
| Excedente semanal | 17 | 175 | 124 |
| Descanso e reflexo | 50 e 51 | 75 | 66 |
| Saldo informativo, sujeito à decisão própria | 52 | 45 | 20 |
| **Total** | | **295** | **210** |

Distribuição estimada [nao verificado]. O banco convencional completo exige outros cadastros e condições, portanto sua implementação integral não cabe asseguradamente nessas 45 linhas. `app/docs/LEIS.md:1012,1074`.

**Recomendação:** aprovar dois recortes de construção, totalizando provisoriamente 250 linhas de produto e 190 de teste. Deixar a regra 52 aberta. A separação permite provar a HE semanal antes de usá-la na base do reflexo. `app/docs/CORTES.md:2446,3859,3911`.

# C. O que depende da fatia 8

A fatia 9 precisa receber da 8:

- HE50 e HE100 definitivas, com o degrau aplicável, incluindo as extras declaradas. `app/ponto/calculador/noturno.py:56–86`.
- Separação entre HE comum, dobra de feriado e folga trabalhada, com os respectivos trechos. `app/ponto/calculador/noturno.py:58–63,110–111`.
- Unidade remuneratória e extensão física de cada parcela, para realizar as deduções sem misturar relógio e minutos legais. `app/ponto/calculador/noturno.py:88–108,144–159`.
- Identificação dos minutos já consumidos pelas cotas diárias. O distribuidor atual devolve totais e partes noturnas, porém não devolve os trechos consumidos necessários ao fechamento semanal independente. `app/ponto/calculador/noturno.py:88–108`.

Pode ser preparado antes da 8:

- Agrupamento de segunda a domingo pelo juiz existente e ampliação da janela de leitura. `app/escala/services/semana_do_posto.py:51–56` e `app/ponto/janelas.py:66–75`.
- Carga semanal por vigência e identificação do emprego contínuo. `app/core/regua_cct.py:316–349` e `app/colaboradores/models.py:326–327`.
- Alimentação das faltas decididas, coberturas e dias encerrados. `app/folha/export.py:149–213` e `app/ponto/turnos.py:2228–2277`.
- Casos da regra 50 que dependem somente dos dias obrigatórios, da falta decidida e da cobertura. `app/docs/LEIS.md:89,122` e `app/docs/CORTES.md:3359`.

A abertura antecipada da construção exige o corte do terceiro bloco. O corte anterior autoriza somente as fatias 5, 6 e 7 e mantém a corrente de dependências. `app/docs/CORTES.md:4611–4625`.

# D. Quatro contas refeitas à mão

## D.1. Semana mista de 14 a 20/12/2026 — B10

| Parcela | Minutos |
|---|---:|
| Dois dias pela carga de 44h | `2 × 2.640 = 5.280` |
| Cinco dias pela carga de 42h | `5 × 2.520 = 12.600` |
| Média pelos sete dias | `17.880 ÷ 7 = 2.554,2857` |
| Limite expressamente escrito | 2.554 |
| Trabalho | `5 × 540 = 2.700` |
| HE semanal | **146** |

**O estudo está certo.** A lei fixa expressamente 42h34 naquela semana. `app/docs/CORTES.md:1186,2442`.

## D.2. HE diária e semanal — B06

- Trabalho normal cadastrado: `5 × 528 = 2.640`.
- HE diária autorizada: 60.

[truncado em 20000 de 24418 caracteres]

## 31/12 14:20 · sessao dc2189630f1e · O280 · leitura · origem=Code

RESUMO: achado | proximo: dividir a fatia 8, acertar o teto da 10 e resolver duas perguntas de lei | onde: app/docs/BACKLOG.md:2976,3608; app/docs/PROMPTS.md:344,4215

**O280 — Conferência do bloco 3**

As dez perguntas dos estudos se reduzem a duas perguntas de lei. As demais têm resposta escrita, saída administrativa ou autoridade já existente.

Neste relatório, `D/` significa `app/docs/` e `C/` significa `app/ponto/calculador/`.

Os anexos foram lidos do pedido, pois os arquivos não existem na cópia. A confirmação independente do hash e a execução dos testes ficaram [nao verificado]. [nao verificado]

## A. As dez perguntas

### F8-1 — CADASTRO OU AVISO

O degrau da HE100 pertence ao cadastro da convenção. Já existe ordem expressa: “DEGRAU_HE_100_MIN vira cadastro por convencao, fila, nao trava a v3”. `D/PROMPTS.md:1702`.

Com 180 minutos de excedente e cláusula desconhecida, o motor novo informa os 180 minutos de HE devida, reserva a divisão entre HE50 e HE100 e encaminha a lacuna ao DP. A solução cadastral já está na fila. `D/BACKLOG.md:1056`; `D/LEIS.md:64`; `D/PROMPTS.md:1360`.

### F8-2 — PERGUNTA DE LEI

A folga trabalhada entra no teto da pontualidade do dia misto?

Candidatas lidas:

- L-093 usa “trabalhado do dia”, sem esclarecer a inclusão da folga trabalhada. `D/LEIS.md:113`.
- FOLGA-TRABALHADA-NAO-APAGA-RUBRICA preserva noturno e intrajornada e elimina a saída antecipada da própria folga. `D/PROMPTS.md:299`.
- Ronald retirou expressamente a afirmação de que 30 minutos eram a resposta da lei e encaminhou a pergunta ao BACKLOG. `D/PROMPTS.md:4215`.
- A decisão de 31/12 conserva o dia misto como dúvida até as fatias 8 e 11. `D/CORTES.md:4668`; `D/LEIS.md:896`.

**Situação:** uma pessoa chega meia hora atrasada ao plantão normal, mas trabalha sete horas adicionais durante sua folga no mesmo dia.

- **A:** contar todo o trabalho. `max(660 − 1.050, 0) = 0`. Desconto zero.
- **B:** contar somente o trabalho do plantão normal. `660 − 630 = 30`. Desconto de 30 minutos.

Recomendo A, pela redação diária da L-093. A pergunta permanece aberta em `D/BACKLOG.md:2976`.

**Medida:** contar pessoas com jornada normal incompleta, folga trabalhada no mesmo dia e desconto bruto positivo. Comparar os dois tetos. O BACKLOG registra zero mistos em 950 dias carimbados nas competências 11 e 12. A quantidade atual está [nao verificado].

### F8-3 — CADASTRO OU AVISO

Já existe resposta para a falta de classificação das jornadas: “o dia que mistura jornada normal e folga trabalhada como dúvida até as fatias 8 e 11”. `D/LEIS.md:896`.

A identidade da jornada já é fornecida. A classificação normal/folga ainda chega por dia. O motor conserva o trabalho conhecido e declara indeterminadas as rubricas dependentes da classificação por jornada. `C/dia_e_pares.py:41-49,98-106`; `C/pontualidade.py:123-126`.

Assim, B14 pode servir de teste com a classificação fornecida expressamente. A atribuição ausente fica em dúvida, sem presumir que os 420 minutos adicionais sejam HE ordinária. [nao verificado]

### F8-4 — CADASTRO OU AVISO

A L-097 manda pagar o feriado elegível pelo ciclo e preserva o tratamento específico do 12x36. A L-086 emendada condiciona a dobra à regra do ciclo. `D/LEIS.md:117,120`.

O caso excepcional já tem destino escrito: “aviso no cadastro do sindicato ao ligar a clausula, e so ai a pergunta vai ao Ronald”. `D/BACKLOG.md:3468`.

Enquanto isso, o motor novo conserva trabalho e noturno comprovados e reserva a classificação da folga-feriado. A fatia 7 já possui essa causa explícita. `C/noturno.py:151-159`.

### F8-5 — PERGUNTA DE LEI

Restrita ao empate genuíno entre cotas de **períodos independentes, válidos e comprovados**.

Candidatas lidas:

- O corte de 02/10 ancora a HE no fim de cada período e determina o uso da função `he_noturna`. `D/PROMPTS.md:344`.
- V3-HE-ANCORA determina o transbordo em ordem reversa dos períodos. `D/PROMPTS.md:1744,1754`.
- A L-110 exige resultado pela regra e independente da ordem dos dados. `D/LEIS.md:138`.

Essas regras não estabelecem prioridade entre dois períodos realmente simultâneos.

**Situação:** duas horas extras de percentuais diferentes disputam a mesma meia hora noturna.

- **A:** HE50 noturna de 30 minutos, HE100 noturna zero.
- **B:** HE50 noturna zero, HE100 noturna de 30 minutos.

Recomendo B, caso seja comprovada a existência das duas origens válidas. Até a resposta, a partição conflitante fica indeterminada.

**Atenção:** B20, como escrito, tem apenas um período físico. Nesse exemplo, o rateio já autorizado resolve tecnicamente a conta: `30 × 60/120 = 15` minutos para cada classe. `app/ponto/motor_calculo_v2.py:442-449,468-484`.

**Medida:** contar pessoas com duas identidades válidas de períodos autorizados, mesma saída, concorrência pelos mesmos minutos noturnos e diferença entre as duas prioridades. Ocorrência desse caso em produção [nao verificado].

### F10-1 — DECIDIDO PELA LEI ABONO-MOTOR-TETO-2611

“Parcial aprovada abate a ponta coberta; B = minutos do periodo declarado na ponta”. `D/PROMPTS.md:3031`.

O abono parcial é “limitado ao periodo parcial cadastrado”. A L-032 determina que “o intervalo CADASTRADO sempre sai da jornada”. `D/PROMPTS.md:3086`; `D/LEIS.md:82`.

- B14: abono de 60 minutos e atraso remanescente de 30.
- B15, variante 11h–13h: somente 60 minutos correspondem à jornada exigível. Restam 420 minutos descobertos.

O corte de 17/09 trata do crédito solto, sem período. Ele abate o atraso do próprio dia. O excedente continua registrado como abono, sem transferir crédito para outro dia. `app/ponto/services/credito_parcial.py:1-5,38-43,86-96`.

### F10-2 — DECIDIDO PELA LEI L-088

“Falta e dia previsto sem trabalho e sem justificativa (e custa o previsto DAQUELE dia)”. `D/LEIS.md:122`.

B18 custa 480 minutos no primeiro dia e 240 no segundo. A L-024 dá autoridade à grade e a L-091 manda ler o desenho efetivo da escala. `D/LEIS.md:75,126`.

O aval H06-FALTA-PELA-GRADE determina expressamente que a falta seja derivada da grade, inclusive em registros de vários dias. `D/PROMPTS.md:1861`.

O corte posterior que conserva a divisão dos minutos trata da retirada de uma parcela coberta por abono. Em B18, o abono do segundo dia deixa 480 minutos de falta. `D/CORTES.md:3359`.

### F10-3 — CADASTRO OU AVISO

O dia da parcial já tem autoridade: “parcial = instantes pela data civil, dia pelo _data_do_turno”. `D/PROMPTS.md:3074`.

Quando a jornada está identificada, o crédito pertence ao dia de início, inclusive atravessando competência. `D/LEIS.md:119,155`.

Se duas jornadas previstas disputarem os 120 minutos sem batidas que permitam identificar a jornada coberta, o motor conserva os 120 aprovados, declara o destino indeterminado e encaminha o caso ao DP. `D/CORTES.md:3501,4194`.

O registro CREDITO-PARCIAL-LE-O-DIA-DA-JORNADA confirma que o leitor deve consumir o dia publicado pelo juiz. Foi encerrado sem obra, com medida histórica de zero ocorrências. `D/BACKLOG.md:2401`.

### F10-4 — DECIDIDO PELA LEI JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO

“A justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto”. `D/CORTES.md:898`.

A pausa válida de 60 minutos sai da jornada pela L-032. Portanto, B20 apresenta:

- Realizado factual: 420.
- Trabalho financeiro: `420 − 60 = 360`.
- Abono: `480 − 360 = 120`.

As duas medidas já têm autoridades distintas. `D/LEIS.md:82`; `app/ponto/turnos.py:704-716`; `C/pausa_janela.py:127-149`.

### F10-5 — DECIDIDO PELA LEI L-039 e L-088

“FALTA TEM UM SIGNIFICADO = decidida” e “furo e marco nao cumprido, que e PERGUNTA em aberto e nao decisao”. `D/LEIS.md:89,122`.

B02 tem zero falta decidida, 480 minutos em dúvida e assiduidade semanal indeterminada.

Há precedente expresso da perda de cinco repousos decorrente de furos ainda sem decisão. Ronald determinou: “Primeiro o admin decide os 4 dias pela tela (Resolver dia); depois o FechamentoMensal [...] se recalcula”. `D/PROMPTS.md:1679`.

## B. O teto

Os números abaixo são estimativas de construção, conferidas contra os corpos existentes. A contagem efetiva permanece [nao verificado].

### Fatia 8

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Teto do mapa | 180 | 130 |
| Estudo integral | 278 | 218 |
| Excesso | 98 | 88 |
| Primeiro recorte proposto | 150 | 130 |

**Menor recorte inteiro:** HE diária de uma jornada ordinária CLT, em minutos de relógio.

Fecha as regras 13, 14 e 18 e a parte CLT das regras 15 e 24. Abrange extra declarada, autorização, negativa, consulta vazia ou falha, tolerância, devolução da pausa, HE acima de 120 minutos e atribuição noturna por período. `C/noturno.py:56-159`; `D/PROMPTS.md:1103,1360,1744`.

Estimativa do recorte:

- 90 linhas para completar as cotas de HE.
- 35 para integração e distribuição noturna.
- 10 para entrega dos fatos.
- 15 para a costura do comando.
- 130 de teste, aproveitando os cenários e o distribuidor existentes. [nao verificado]

[nao verificado]

Ficam para a segunda entrega o degrau CCT, o turno partido em minutos legais, folga, feriado, dia misto e partição definitiva do intermitente, abrangendo o restante das regras 15, 16, 24, 43–45 e 49. As rubricas afetadas permanecem indeterminadas com causa, preservando os valores já decididos. `C/noturno.py:56-65,140-159`.

**Fatia inteira:** as 278 linhas incluem 56 destinadas especificamente ao cadastro do degrau. O campo remuneratório ainda falta no sindicato e na saída da régua. `app/core/models.py:37-91`; `app/core/regua_cct.py:46-95`; `D/BACKLOG.md:1056`.

Recomendo **dividir a 8 em duas entregas**. A segunda tem saldo estimado de 128 linhas de produto e 88 de teste antes de recontar a integração. Caso se escolha construir tudo junto, o teto correspondente é 280/220. [nao verificado] [nao verificado]

### Fatia 10

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Teto do mapa | 150 | 120 |
| Estudo integral | 174 | 165 |
| Excesso | 24 | 45 |
| Primeiro recorte proposto | 150 | 120 |

**Menor recorte inteiro:** dias vazios, sem crédito parcial, e transporte da pontualidade líquida já conhecida nos dias pareados.

Fecha as regras 36, 37 e 42 e a parte administrativa das regras 38–41. Inclui falta decidida, abono integral vencedor, justificativa aprovada no dia vazio, dia encerrado sem decisão e respectiva causa. `C/pontualidade.py:86-151`; `app/folha/export.py:149-213`; `app/ponto/turnos.py:2208-2225`.

Deixa para completar o abono com trabalho, crédito parcial sem jornada identificada, complemento com pausa por duração e composição final das rubricas das fatias 8 e 9. Os respectivos saldos ficam em dúvida quando faltar autoridade. `D/CORTES.md:898,4194`; `D/PROMPTS.md:3074`.

Recomendo **uma única fatia 10**, com teto de **175/165**, aproveitando a carga e os juízes existentes. O acréscimo estimado é pequeno em relação ao custo de dividir novamente a lavratura diária. [nao verificado]

### O que os estudos precisam descontar da construção nova

| Proposta dos estudos | Já existente na cópia |
|---|---|
| F8, entrega da identidade da jornada | `C/dia_e_pares.py:41-49`. Falta transmitir a classificação individual. |
| F8, 12 linhas de janela | Declaração, decisão, base e trabalho exterior já estão em `C/pausa_janela.py:59-126`. |
| F8, 16 linhas de cadastro | Vínculo, previsto, régua e feriados já chegam por dia em `C/cadastro.py:51-88`. |
| F8, preparação de tolerância e créditos | `C/pontualidade.py:132-151`. |
| F8, partição da intrajornada | `C/intrajornada.py:49-89`. Falta ligar o cadastro por jornada no comando. |
| F8, 115 linhas de HE diária e 49 de noturno | `_cotas`, `_he` e a janela noturna já existem. Completar esses corpos ou extrair a conta sem duplicá-la. `C/noturno.py:56-159`. |
| F10, novo carregador de ausências | A fatia 5 já carrega ausências aprovadas, cobertura integral e parciais em lote. `C/pontualidade.py:20-41`. |
| F10, juiz do encerramento e realizado | Já existem em `app/ponto/turnos.py:2208-2225,704-769`. |
| F10, juiz da cobertura | `_cobertura_pura` em `app/ponto/turnos.py:3035-3053`. |

A carga administrativa da 10 deve aproveitar a mesma leitura de ausências e entregar os registros aos juízes existentes. O filtro de registros aprovados e descontáveis precisa acompanhar a injeção em `app/folha/export.py:149-170`.

## C. A ordem

O mapa fornecido, seção 6.1, estabelece:

| Fatia | Depende de | Entrega |
|---|---|---|
| 8 | 4, 6 e 7 | HE diária, folga, dobra, parcelas noturnas e suas causas. |
| 9 | 4 e 8 | Excedente semanal, DSR, reflexo e banco. |
| 10 | 2, 5, 8 e 9 | Composição diária completa, inclusive nos dias vazios. |

Referências do mapa local [nao verificado]. Os contratos de entrada estão em `C/cadastro.py:51-88`, `C/intrajornada.py:49-89` e `C/noturno.py:110-159`.

**A fatia 8 pode abrir primeiro.**

Há um cuidado com a fatia 9. Ela precisa conhecer faltas decididas, coberturas e assiduidade indeterminada antes de fechar o DSR. A fatia 10 pode disponibilizar essa alimentação administrativa antecipadamente. Depois, recebe da 9 os ajustes concluídos. `D/LEIS.md:89,122`; `D/CORTES.md:3359`; `D/PROMPTS.md:1679`.

A dobra do feriado precisa chegar identificada para que a 9 a exclua da base do reflexo, conforme a REGRA-51-A. `D/CORTES.md:3859`.

Recomendo a sequência **8 → alimentação administrativa da 10 → 9 → conclusão da 10**.

## D. Quatro casos refeitos à mão

### 1. F8 B01 — Extra declarada com atraso

- Ordinário: `180 + 180 = 360`.
- Extra declarada: 60.
- Trabalho total: `360 + 60 = 420`.
- HE50: 60.
- Noturno: 420.
- Noturno legal: `420 × 8/7 = 480`.
- Teto da pontualidade: `max(420 − 420, 0) = 0`.

**O estudo está correto.** A extra declarada tem autorização própria. A pontualidade segue o teto diário. `D/PROMPTS.md:1103`; `D/LEIS.md:85,113`.

A conta atual `420 − 420 − 0 = 0` para HE perde os 60 minutos declarados. `C/noturno.py:74-86`.

### 2. F8 B15 — Feriado em dobra com pausa suprimida

- Trabalho: 480.
- Diurno: 240.
- Noturno: 240.
- Intervalo indenizado: 60.
- HE100 de feriado: `480 − 60 = 420`.
- HE100 noturna: 240.
- Parcela diurna da dobra: `420 − 240 = 180`.

**O estudo está correto.** A supressão sai primeiro do diurno da dobra, conservando os 480 minutos trabalhados. `D/PROMPTS.md:2956`; `D/LEIS.md:79-82`.

Na variante integralmente noturna, restam 420 minutos de HE100 noturna e 480 minutos de adicional noturno sobre o trabalho.

### 3. F10 B14 — Crédito que contém trabalho

- Trabalho: `210 + 180 = 390`.
- Descoberto: `480 − 390 = 90`.
- Atraso bruto: 30.
- Saída antecipada bruta: 60.
- Parcial 15h30–17h: 90 minutos declarados.
- Interseção com a ponta descoberta 16h–17h: 60.
- Abono: 60.
- Atraso líquido: 30.
- Saída antecipada líquida: zero.

**A conta das pontas no estudo está correta.** A quantidade de abono também já está decidida pela lei. Os 30 minutos trabalhados entre 15h30 e 16h não podem abonar o atraso da manhã. `D/PROMPTS.md:3031,3086`.

### 4. F10 B18 — Falta em mudança de vínculo

- Primeiro dia: 480 minutos previstos.
- Segundo dia: 240 minutos previstos.
- Total: `480 + 240 = 720`.

Pela L-088, as parcelas são **480 e 240**. Com abono integral do segundo dia, restam 480 de falta.

**O estudo identificou corretamente a divergência, mas deixou uma pergunta que a lei já responde.** `D/LEIS.md:75,122,126`; `D/PROMPTS.md:1861`.

O rateio uniforme de 360/360 existente no código produziria a distribuição errada neste caso. `app/folha/export.py:99-128`.

## E. Erros e correções nos estudos

1. **F8 B20.** O teste fornece um único período físico. O resultado pela regra de rateio é 15/15. A prioridade entre períodos genuinamente independentes constitui outra situação, ainda sem caso válido demonstrado. `D/PROMPTS.md:344`; `app/ponto/motor_calculo_v2.py:442-449,468-484`.

2. **F8 B10.** O estudo mudou o horário do caso original de 22h–07h para 22h–06h, mantendo a pausa 05h30–06h30. Isso coloca parte da pausa fora dos marcos declarados. Recuperar o cadastro do caso escrito no aval. `D/CORTES.md:4614`.

3. **F8 B09.** A aritmética da HE legal confere sob a hipótese de limite diário de 480 minutos. A demonstração desse limite pela convenção aplicável ficou [nao verificado]. O estudo cita o corpo do motor antigo para fundamentar essa parte. A referência exigida é a regra da convenção. `D/LEIS.md:64,75,138`.

4. **F8 B17.** A porta do comando ainda considera indiscriminadamente a data anterior de cada parcial como dia de crédito. Isso pode reservar HE de jornada que a parcial jamais cobriu. `app/ponto/management/commands/diff_calculador.py:96`. Aplicar a autoridade do dia da jornada e a interseção conhecida. `D/PROMPTS.md:3074`; `D/BACKLOG.md:2401`.

5. **F10 B15 e B20.** As alternativas de 120 minutos abonados sobre apenas 60 exigíveis e de complemento de justificativa de apenas 60 devem ser corrigidas para 60 e 120, respectivamente. `D/LEIS.md:82`; `D/PROMPTS.md:3086`; `D/CORTES.md:898`.

6. **Suspensão.** A divergência apontada existe. A semente contém `SUPRIME`, enquanto o corte manda descontar a jornada prevista e perder o DSR. `app/ponto/catalogo/ausencias.py:89`; `D/CORTES.md:692`. Cadastro vigente de produção [nao verificado].

7. **Selo da porta única.** O selo das chamadas novas precisa cobrir atribuição indireta e captura de atributo. Há resolução existente que pode ser reaproveitada em `app/ponto/tests/test_s5b_porta_unica.py:627-660,1353-1393`. O saldo dessa deficiência está em `D/BACKLOG.md:3608`.

8. **A porta do dinheiro.** As funções das fatias 8 e 10 devem ser exercitadas pelo ramo exclusivo do `diff_calculador`. A versão lateral gravada pelo fechamento possui outra porta, que já alcança `DiaPago`. Uma alteração compartilhada pode atingir a folha atual. `app/ponto/management/commands/diff_calculador.py:69-102`; `app/ponto/services/fechamento.py:1525-1556`; `D/CORTES.md:3909`.

9. **Referências deslocadas.** Os estudos precisam acertar as seguintes linhas da cópia:

| Assunto | Referência correta |
|---|---|
| Justificativa completa até o previsto | `D/CORTES.md:898` |
| Parcial noturna | `D/CORTES.md:813` |
| Suspensão desconta jornada | `D/CORTES.md:692` |
| Noturno na folga recusada | `D/CORTES.md:1012` |
| Intervalo, duas lacunas | `D/CORTES.md:1077` |
| Falta coberta por abono | `D/CORTES.md:3355-3368` |
| Parcial deixa de ser falta | `D/CORTES.md:4186-4196` |
| Caso B17 da parcial na madrugada | `D/BACKLOG.md:1358` |

O dado fornecido relata zero ocorrências da combinação de extra declarada, autorizada e trabalho julgado nas três competências. O impacto das demais regras, a aprovação da bateria e a contagem real das linhas permanecem [nao verificado].

PERGUNTAS DE LEI: 2

## 31/12 14:19 · sessao 3920d3025c0f · - · - · origem=Ronald (tmux)

### F9-6 — PERGUNTA DE LEI

A L-035 e a L-036 decidem a conversão do noturno conforme o regime. A carga semanal e suas deduções estão no corte da EC141. Nenhuma candidata determina expressamente a unidade do excedente semanal. `app/docs/LEIS.md:85–86,998,1042`, `app/docs/CORTES.md:2442,2446`.

- Situação. Quem trabalha à noite ultrapassa o limite semanal pela duração do relógio ou pela duração legal da hora noturna?
- Relógio: 2.640 − 2.520 = 120 minutos.
- Legal: 2.640 − 720 + 720 × 8/7 − 2.520 = 222,857 minutos.
- Recomendo a segunda opção onde incidir a redução legal. Medir pessoas e semanas com diferença entre as duas contas, descontando HE diária na mesma unidade. Ocorrências [nao verificado].

### F9-7 — PERGUNTA DE LEI

A L-085 fixa o dia da jornada. O corte de 02/10 diz que a HE conhecida se ancora “no fim da jornada de CADA PERIODO”. Não determina a distribuição do excedente semanal entre períodos. `app/docs/LEIS.md:119`, `app/docs/PROMPTS.md:344`, `app/docs/CORTES.md:2446`.

- Situação. Quando sobra hora extra na semana, quais horas efetivamente trabalhadas recebem essa remuneração?
- B17, atribuição cronológica: 120 minutos de HE, zero noturnos adicionais.
- Proporcional: 120 minutos de HE, dos quais 120 × 720/2.640 = 32,727 noturnos.
- Recomendo atribuição cronológica aos trechos elegíveis ainda sem pagamento. Medir semanas com excedente residual e mistura de trabalho diurno e noturno. Ocorrências [nao verificado].

### F9-8 — PERGUNTA DE LEI

A L-039 decide a falta. A L-088 distingue falta de furo. A L-091 decide o regime pela geometria da escala. O corte da suspensão diz “perde o DSR da semana”. A EC141 estabelece duas folgas semanais, sem fixar a quantidade de repousos remunerados perdidos em uma falta. `app/docs/LEIS.md:89,122,126`, `app/docs/CORTES.md:662,692,2442`.

- Situação. Quando uma pessoa com dois dias de descanso falta injustificadamente, perde a remuneração de um ou dos dois?
- B13, ambos: perda ilustrativa de 1.008 minutos e reflexo zero.
- Um: perda ilustrativa de 504 minutos e reflexo de 60/4 = 15 minutos no restante.
- Recomendo perder um até haver fundamento escrito para os dois. Medir pessoas com duas folgas na semana, falta decidida ou suspensão sem cobertura. Ocorrências [nao verificado].

### F9-9 — PERGUNTA DE LEI

As datas previstas já têm juiz, `EscalaColaborador.eh_dia_trabalho`, que lê a célula ou a aritmética do vínculo. A folga lançada possui juiz próprio. Nenhum deles determina se um repouso trabalhado continua contado no multiplicador do reflexo. `app/core/juizes.py:193,213`, `app/escala/models.py:1336–1363`, `app/docs/LEIS.md:74–75,120`, `app/docs/CORTES.md:2442,3859`.

- Situação. Ao trabalhar em um dos dois dias de descanso, a pessoa recebe reflexo das extras por um ou pelos dois descansos?
- B07, admitindo base de 120: 120/6 × 1 = 20 ou 120/6 × 2 = 40 minutos.
- Recomendo contar repousos reconhecidos efetivamente gozados. Medir pessoas com trabalho em alguma das duas folgas e eventual compensação comprovada. Ocorrências [nao verificado]. Dúvida sobre a existência da compensação é cadastro.

### F9-10 — PERGUNTA DE LEI

O corte do abono diz “O descanso semanal ja segue a cobertura”. O catálogo informa que o dia abonado conta como cumprido. A regra 51-A decide a exclusão da dobra, enquanto F12 prova a conta com cinco dias trabalhados. Nenhum resolve expressamente o divisor com um dia abonado inteiro. `app/docs/CORTES.md:3359,3859`, `app/ponto/catalogo/ausencias.py:9–19`, `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.

- Situação. Um dia abonado sem trabalho entra na divisão usada para calcular o reflexo das extras?
- B14: 60/4 × 2 = 30 ou 60/5 × 2 = 24 minutos.
- Recomendo quatro dias efetivamente trabalhados. Medir semanas com HE, abono integral e repousos preservados. Ocorrências [nao verificado].

### F9-11 — PERGUNTA DE LEI

A L-026 recorta a competência. A L-095 fixa a autoridade da lavra. A lacuna de base, divisor e arredondamento do primeiro DSR horista já está documentada. O aval posterior manda CMP-09/10/11 ficar fora do TXT. Isso resolve sua emissão, sem determinar o cálculo interno. `app/docs/LEIS.md:77,115`, `app/docs/FILA.md:34–36`, `app/docs/PROMPTS.md:3170`.

- Situação. Quem começou a trabalhar no meio da semana recebe o primeiro repouso pela média dos dias desde a admissão ou pela semana inteira?
- B12: 1.584/3 × 2 = 1.056 ou 1.584/5 × 2 = 633,6 minutos.
- Recomendo dias do vínculo. Medir admissões de horistas no meio da semana e publicar ambas as contas. Ocorrências [nao verificado].

### F9-12 — DECIDIDO PELA LEI PARCIAL-NAO-E-DIA, L-039 e L-088

“ausencia aprovada de tipo atraso ou saida_antecipada nunca vira dia de falta nem minuto de falta”. O caso B20 registra seis minutos de pontualidade, zero falta e nenhuma perda **por falta**. A L-091 determina o regime pela geometria, sem alargar as hipóteses de falta. `app/docs/CORTES.md:4190–4194`, `app/docs/LEIS.md:89,122,126`, `app/ponto/catalogo/ausencias.py:9–19`.

### F9-13 — PERGUNTA DE LEI

A REGRA-51-A exclui expressamente a dobra do feriado. A L-095 enumera as rubricas separadas. O corte da folga trabalhada assegura adicional noturno e intra. Nenhuma dessas candidatas determina expressamente se a folga trabalhada própria integra a base do reflexo. `app/docs/CORTES.md:3859`, `app/docs/LEIS.md:115`, `app/docs/PROMPTS.md:299`.

- Situação. As horas já pagas por trabalhar no dia de descanso também geram reflexo das extras no descanso restante?
- B07: 120/6 = 20 ou 240/6 = 40 minutos.
- Recomendo excluir a folga própria. Medir semanas com folga paga, HE comum e repouso reconhecido. Ocorrências [nao verificado].

### Recontas e erros

- B06 correto nas hipóteses do estudo: 2.700 − 2.520 = 180, menos 60 de HE diária = 120 semanal. Total de 180 e reflexo de 72 minutos. `app/docs/CORTES.md:2442,2446`, `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.
- B13: 4 × 504 + 60 = 2.076 trabalhados. Falta 504, HE diária 60 e semanal zero. Perda de uma semana, quantidade de repousos remunerados afetados ainda aberta. `app/docs/CORTES.md:662,692,2442`.
- B08 correto: 150 de HE comum, 300 de feriado em dobro. Reflexo 150/5 × 2 = 60. Incluir a dobra daria 180. `app/docs/CORTES.md:3859`, `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.
- Referências do estudo deslocadas na cópia: regra 51-A está em `app/docs/CORTES.md:3859`, suspensão em `:692`, FALTA-UM-SIGNIFICADO em `:662`, PARCIAL-NAO-E-DIA em `:4186–4196` e `app/docs/LEIS.md:915`.
- A referência do estudo ao precedente da última jornada em `app/docs/RELATO.md:17657` não contém decisão sobre HE semanal.
- Na rescisão, o saldo bancário informativo já tem decisão de leitura do último fechamento gravado, rotulado. `app/docs/PROMPTS.md:3561`.

## 31/12 14:18 · sessao e0b74ead9741 · - · - · origem=Ronald (tmux)

**B — Recortes e tetos**

- **Fatia 8:** dividir em duas entregas. A primeira fecha HE diária de jornada ordinária CLT em minutos de relógio, autorização, declaração, tolerância, devolução da pausa e cotas noturnas. Estimativa de 135–157 linhas de produto e 120–130 de testes [nao verificado]. A segunda fecha CCT, degrau cadastral, minutos legais do partido, folga, feriado e dia misto. Até lá, preservar trabalho e noturno conhecidos, declarando indeterminadas as rubricas afetadas. `app/ponto/calculador/noturno.py:56–159`. O teto integral de 278/218 permanece estimativo. Aceitar 280/220 se a construção inteira for autorizada em uma entrega [nao verificado].

- **Fatia 10:** primeiro recorte fecha dias vazios sem parcial, falta decidida, abono integral vencedor, justificativa e furo, preservando pontualidade líquida já calculada. Estimativa 140–150/120 [nao verificado]. Complemento com trabalho, parcial sem jornada identificada e composição final ficam pendentes com causa. Recomendo manter uma fatia integral com teto de 175/165, dada a possibilidade de reaproveitar a carga e os juízes existentes. `app/ponto/calculador/pontualidade.py:20–41,86–151`; `app/folha/export.py:149–213`; `app/ponto/turnos.py:2208–2225,3035–3053`.

Os estudos precisam descontar da construção nova a identidade de jornada, janela e declaração, cadastro por vigência, tolerância, crédito, cálculo de intra por parcela e distribuidor de cotas físicos já existentes. `app/ponto/calculador/dia_e_pares.py:41–49,99–107`; `pausa_janela.py:59–78,94–126`; `cadastro.py:51–88`; `pontualidade.py:132–151`; `intrajornada.py:49–89`; `noturno.py:88–159`.

**C — Ordem**

Abrir a 8 primeiro. A 8 entrega trabalho e HE por jornada, folga e subconjunto de dobra. A 9 calcula excedente semanal, banco e DSR, excluindo a dobra da base do reflexo (`app/docs/LEIS.md:869`). Antes de concluir a 9, disponibilizar os fatos administrativos da 10, incluindo ausência decidida, cobertura e dúvida. A 10 conclui a composição diária após receber os ajustes da 9. Dependências do mapa fornecido, seção 6.1, com arquivo local [nao verificado].

O ramo novo permanece exclusivamente no diagnóstico `app/ponto/management/commands/diff_calculador.py:69–102`. A folha lateral chama a lavratura anterior em `app/ponto/services/fechamento.py:1525–1556`.

Contagens efetivas de alteração e aprovação dos testes [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 31/12 14:17 · sessao 1cd0f39071c1 · - · - · origem=Ronald (tmux)

### F10-1 — DECIDIDO PELA LEI ABONO-MOTOR-TETO-2611 e L-032

“Parcial aprovada abate a ponta coberta; B = minutos do periodo declarado na ponta”. `app/docs/PROMPTS.md:3031`. O abono fica “limitado ao periodo parcial cadastrado”. `app/docs/PROMPTS.md:3086`. A L-032 determina que “o intervalo CADASTRADO sempre sai da jornada”. `app/docs/LEIS.md:82`.

- B14: 60 minutos de saída cobertos, 30 de atraso permanecem.
- B15: 120 minutos declarados, dos quais 60 correspondem ao previsto exigível. Restam 420 minutos em dúvida.
- O crédito sem período segue o corte de 17/09. O excedente do crédito permanece como abono, mas seu abatimento não atravessa dias. `app/ponto/services/credito_parcial.py:1-5,38-43,86-96`.

### F10-2 — DECIDIDO PELA LEI L-088

“Falta e dia previsto sem trabalho e sem justificativa (e custa o previsto DAQUELE dia)”. `app/docs/LEIS.md:122`.

B18 custa 480 e 240 minutos, respectivamente. Abono posterior do segundo dia deixa 480 de falta. O corte de abono mantém a divisão original ao retirar o dia coberto, impedindo redistribuição. `app/docs/CORTES.md:3359`.

A L-091 determina a geometria conforme o desenho efetivo da escala. `app/docs/LEIS.md:126`. O aval H06-FALTA-PELA-GRADE especifica a derivação pela grade, inclusive para registros abrangendo vários dias. `app/docs/PROMPTS.md:1861`. O rateio uniforme existente diverge da regra neste caso. `app/folha/export.py:99-128`.

### F10-3 — CADASTRO OU AVISO

O corte ABONO-ITEM3-RESPOSTA-2611-1615 determina “parcial = instantes pela data civil, dia pelo _data_do_turno”. `app/docs/PROMPTS.md:3074`. O juiz existente depende das pontas identificadas. `app/ponto/turnos.py:255-295`.

Se duas jornadas esperadas disputam o mesmo período sem batidas, conservar os 120 minutos aprovados, reservar o destino e encaminhar a inconsistência ao DP. A atribuição segue L-085 e L-132 quando identificada. `app/docs/LEIS.md:119,155`. A lei já manda manter uma ponta disputada em aberto para o DP. `app/docs/CORTES.md:3501`.

### F10-4 — DECIDIDO PELA LEI JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO

“A justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto [...] todo trabalho do dia entra na soma”. `app/docs/CORTES.md:898`.

A L-032 retira a pausa cadastrada da jornada. B20 entrega realizado factual de 420, trabalho de 360 e complemento financeiro de `480 − 360 = 120`. `app/docs/LEIS.md:82`.

### F10-5 — DECIDIDO PELA LEI L-039 e L-088

“FALTA TEM UM SIGNIFICADO = decidida” e “furo e marco nao cumprido, que e PERGUNTA em aberto e nao decisao”. `app/docs/LEIS.md:89,122`.

B02 apresenta 480 minutos em dúvida, zero falta decidida e assiduidade semanal indeterminada. Existe precedente explícito: uma perda de cinco repousos decorrente de furos ainda não decididos ficou aguardando decisão administrativa. “Primeiro o admin decide os 4 dias pela tela (Resolver dia); depois o FechamentoMensal [...] se recalcula”. `app/docs/PROMPTS.md:1679`.

### Achados adicionais

- `CORTES.md:890` citado pelo estudo corresponde efetivamente a `:898`, e a parcial noturna está em `:813`, não `:805`. O caso exato B17 consta em `app/docs/BACKLOG.md:1358`.
- A carga de créditos e o abatimento temporal existem na fatia 5. `app/ponto/calculador/pontualidade.py:20-39,82-91,132-151`. A união dos períodos antes de separar os dias pede uma guarda de atribuição em jornadas concorrentes.
- A regra de atraso ou saída antecipada sem par fechado manda encaminhar os dias ao DP, sem regra nova. `app/docs/CORTES.md:4190-4194`.
- Quantidade de pessoas atingidas pelos cinco casos [nao verificado].

**PERGUNTAS DE LEI NA FATIA 10: 0**

## 31/12 14:17 · sessao e9d300ed2732 · - · - · origem=Ronald (tmux)

### F9-1 — DECIDIDO PELA LEI EC141-PA9-PA10-1112-1250

“o conhecido apos dia 20 vai uma vez na folha seguinte marcado origem dezembro” (`app/docs/PROMPTS.md:3751`). L-026 fornece o corte da empresa e L-085 conserva o dia da jornada (`app/docs/LEIS.md:77,119`).

B09 resulta em `2.700 − 2.520 = 180` minutos, conhecidos no fechamento da semana, atribuídos uma vez à competência seguinte. A aplicação geral além do precedente de dezembro é a única ressalva interpretativa [nao verificado].

### F9-2 — DECIDIDO PELA LEI EC141-PELO-CADASTRO-2612-1715

O corte determina “a lista por pessoa […] minutos a pagar, descontado o que ja saiu como HE, folga trabalhada ou feriado” (`app/docs/CORTES.md:2446`). L-132 estabelece que “jornada nao atravessa troca de vinculo” (`app/docs/LEIS.md:155`).

A unidade semanal é a pessoa. Cada jornada lê seu vínculo vigente. B11 resulta em `2 × 540 + 3 × 510 − 2.520 = 90` minutos.

### F9-3 — DECIDIDO PELA LEI EC141

O teto estabelecido é “42 h de 16/12/2026 a 15/12/2027” (`app/docs/CORTES.md:2442`). B12 resulta em `max(0, 1.584 − 2.520) = 0`. A proporcionalidade proposta para a admissão acrescentaria 72 minutos sem fundamento localizado na lei.

A lacuna citada pelo estudo em `app/docs/RELATO-ARQUIVO.md:45652` pergunta expressamente pelo **banco de horas**, e a do primeiro DSR do horista encontra-se em `app/docs/FILA.md:34–36`.

### F9-4 — DECIDIDO PELA LEI EC141-SOLTA-E-MEDE-2112-0155

O corte fala em “teto da semana mista (42h34, C1 do DOSSIE_v2)” (`app/docs/CORTES.md:1186`).

- Segunda e terça: `2 × 2.640`.
- Quarta a domingo: `5 × 2.520`.
- Média: `17.880 ÷ 7 = 2.554,285714`.
- Teto escrito: 2.554 minutos.
- HE semanal: `2.700 − 2.554 = 146`.

A fração pode ser preservada até a conversão para minuto inteiro. Com a carga em minutos inteiros, divisor sete e trabalho em minuto inteiro, arredondar o teto ou o excedente dá o mesmo minuto. O corte de arredondamento do PDF (`app/docs/CORTES.md:693`) é específico da apresentação.

### F9-5 — DECIDIDO PELA LEI TOLERANCIA-PELO-CADASTRO-0712-1445

“atraso e HE leem a MESMA regra do cadastro Sindicato.tolerancia_marcacao_min e tolerancia_dia_min (Art.58 par.1); Sindicato sem valor = lei (5/10), nunca zero nem 10/20” (`app/docs/PROMPTS.md:3636`). O motor novo deve respeitar o julgamento diário dos minutos tolerados, com B02 e B04 produzindo zero HE semanal. B03 e B05 produzem 6 e 11 minutos de HE diária respectivamente, sem excedente semanal residual.

O corte EC141 reconhece a tolerância como uma das causas do excesso de trabalho observado (`app/docs/CORTES.md:2439`) e determina sua medida. Isso não cria outra franquia semanal nem alteração da tolerância já decidida.

**Correções de referências.** Nesta cópia, EC141 encontra-se em `app/docs/CORTES.md:1186,1188,2438–2447`. As linhas 1178 e 2434 citadas no estudo pertencem a outros cortes. L-113, em `app/docs/LEIS.md:160`, também modifica a leitura da L-092 sobre competências exportadas.

## 31/12 14:17 · sessao 275500958d15 · - · - · origem=Ronald (tmux)

**F9-14 — DECIDIDO PELA LEI BUG-HE-INTRA-DOBRADA e L-031 para a HE.** O corte determina que “o suprimido nao entra no excedente da HE (limite = previsto liquido + suprimido indenizado), em TODOS os motores que indenizam” e estabelece “nenhum minuto do dia pago em duas rubricas” (`app/docs/PROMPTS.md:215–216`). A pausa mantém-se no trabalhado e é indenizada (`app/docs/CORTES.md:4571`). B16 resulta em 2.580 minutos trabalhados, 60 indenizados e HE semanal residual de `max(0,2580−2520−60)=0`. A recomendação A do estudo duplica a remuneração.

Para o banco em dia comum, há lacuna expressamente registrada: “banco congela no dia em dobra (suprimido no dia comum vai a fila como pergunta)” (`app/docs/PROMPTS.md:2956`). Com acordo comprovado, as alternativas seriam creditar 60 ou zero minutos neste exemplo. Recomendo manter a questão na fila do banco, medir pessoas com acordo vigente e pausa indenizada em dia comum. Ocorrências [nao verificado].

**F9-15 — CADASTRO OU AVISO.** A nova conta deve declarar o banco indeterminado na ausência de acordo comprovado. As CCTs exigem acordo homologado e condições específicas (`app/docs/LEIS.md:971,1012–1013,1074–1075`). O cadastro sindical prevê a compensação, mas exige acordo escrito (`app/core/models.py:68–72`). O v2 declara os parâmetros sem efeito (`app/core/regua_cct.py:83–84`).

O saldo informativo tem destino escrito:

- “Banco de horas segue como esta (sem lei; nao exportado)” (`app/docs/PROMPTS.md:1223`).
- “o banco de horas FICA como no main” (`app/docs/PROMPTS.md:3635`).
- A rescisão lê o saldo gravado do último fechamento fechado e proíbe recalculá-lo até a data (`app/docs/PROMPTS.md:3527`, `app/folha/services/rescisao.py:108–123`).

Em B19, 60 minutos de HE, saldo aritmético pela carga contratual zero e saldo antigo pela referência fixa −240 minutos (`app/ponto/motor_calculo_v2.py:3910–3942`). Sem acordo, esse saldo não demonstra dívida. Recomendo deixar a regra 52 aberta, preservar o valor gravado nos leitores e medir quantos têm saldo diferente de zero e acordo comprovado (`app/docs/CORTES.md:1186`). Uma nova fórmula do saldo informativo exigiria decisão própria.

**Leitores:** fechamento e lavratura (`app/ponto/services/fechamento.py:1384,1478,1544`), DiaPago (`app/ponto/services/dia_pago.py:42,371,578–591,613`), rescisão (`app/folha/services/rescisao.py:108–123`), PDF (`app/relatorios/pdf_espelho.py:254,518–521`), cartão (`app/relatorios/cartao_pela_celula.py:111,187–188`), painel (`app/templates/ponto/partials/painel_fechamento.html:37–38`) e gestão da Folha (`app/templates/folha/_gestao_pessoa.html:43`). Uso efetivo em produção [nao verificado].

**Erros adicionais:** referências LEIS:963,1004,1066 do estudo apontam para assuntos diferentes do banco. A fonte de falta proposta é compartilhada com o escritor pago, que já invoca `minutos_de_falta_por_dia` (`app/folha/export.py:196–213`, `app/ponto/services/fechamento.py:1181–1184`). O corpo de encerramento também é compartilhado, inclusive com a rescisão (`app/ponto/turnos.py:2256–2277,3529–3533`, `app/folha/services/rescisao_txt.py:130`). A alimentação nova deve reutilizar essas autoridades pela porta exclusiva de leitura do DIFF (`app/ponto/management/commands/diff_calculador.py:69–101`).

## 31/12 14:17 · sessao 346ed6695820 · - · - · origem=Ronald (tmux)

- **F8-1 — CADASTRO OU AVISO.** O aval determina que o degrau “vira cadastro por convencao, fila, nao trava a v3” (`app/docs/PROMPTS.md:1702`). Excesso comprovado de 180 minutos, classes pendentes de verificação da cláusula pelo DP. Fundamentos adicionais em `app/docs/LEIS.md:64,84`, `app/docs/PROMPTS.md:1360` e `app/docs/BACKLOG.md:1056`.
- **F8-2 — PERGUNTA DE LEI.** A L-093 usa “trabalhado do dia”, sem especificar a inclusão da folga trabalhada (`app/docs/LEIS.md:113`). O corte da folga preserva rubricas próprias (`app/docs/PROMPTS.md:299`). Ronald retirou a afirmação de que 30 era a resposta legal (`app/docs/PROMPTS.md:4215`). A pergunta permanece expressa no `app/docs/BACKLOG.md:2976`. Opções: incluir a folga, desconto zero; excluí-la, desconto de 30. Recomendo a primeira pela redação diária. Medir pessoas com trabalho normal abaixo do previsto, folga trabalhada e pontualidade bruta positiva, comparando os dois tetos.
- **F8-3 — CADASTRO OU AVISO.** O corte manda manter “o dia que mistura jornada normal e folga trabalhada como dúvida até as fatias 8 e 11” (`app/docs/LEIS.md:896`, `app/docs/CORTES.md:4668`). O carregador já identifica jornadas, mas a classificação chega por dia (`app/ponto/calculador/dia_e_pares.py:41-49,98-106`). Deve preservar os fatos conhecidos e declarar indeterminadas as rubricas dependentes da classificação, como já faz a pontualidade (`app/ponto/calculador/pontualidade.py:123-126`).
- **F8-4 — CADASTRO OU AVISO.** A ordem específica é “aviso no cadastro do sindicato ao ligar a clausula, e so ai a pergunta vai ao Ronald” (`app/docs/BACKLOG.md:3468`). As emendas L-097 e L-086 condicionam a dobra ao ciclo (`app/docs/LEIS.md:117,120`). A fatia 7 já produz a causa explícita e conserva trabalho e noturno (`app/ponto/calculador/noturno.py:151-159`).
- **F8-5 — PERGUNTA DE LEI**, restringindo-a ao empate genuíno entre períodos independentes e válidos. Os cortes ancoram a HE por período e determinam transbordo reverso (`app/docs/PROMPTS.md:344,1744,1754`), sem prioridade entre períodos simultâneos. L-110 exige invariantes, sem fixar uma divisão do dinheiro (`app/docs/LEIS.md:138`). Opções: 30 minutos HE50 noturna e zero HE100 noturna, ou zero e 30, respectivamente. Recomendo a segunda se a coexistência de origens válidas for comprovada. Medir pessoas com períodos independentes de mesma saída, concorrência pela parcela noturna e diferença entre as duas divisões. Produção [nao verificado]. **O caso B20 fornecido tem apenas um período físico e comporta solução técnica de 15/15**, pelo rateio da função expressamente autorizada no corte de 02/10 (`app/ponto/motor_calculo_v2.py:442-449,468-484`, `app/ponto/calculador/noturno.py:88-108`).

Total sugerido da fatia 8: duas perguntas genuínas, F8-2 e F8-5.

## 31/12 14:16 · sessao 628a0e62a67e · SDF-CADASTRO · verificador · origem=Code

RESUMO: verde | fila 7 | proximo: colher os 18 mutantes e a inteira | onde: app/escala/tests/test_sdf_cadastro.py:48

**1. Banco e subida**

- INSERT legado omitindo a coluna nasce `False`. SELECT antigo com colunas explícitas continua funcionando. Django 5.2.14, padrão persistente declarado. SQL executado [nao verificado]. `app/requirements.txt:13`, `app/escala/migrations/0046_tipoescala_sdf.py:10`
- O deploy normal migra antes do HUP. A reciclagem automática por quantidade de requisições está desativada nas duas cascas. `bin/deploy.sh:295,338`, `app/gunicorn.conf.py:36`, `app/gunicorn.core.conf.py:20`

**2. Formulário — cinco casos** (`app/templates/escala/wizard_tipo_escala.html:117`, `app/escala/views_wizard.py:42,67`, `app/escala/services/cadastro_tipo.py:256`)

| Caso | POST.get | Gravado |
|---|---|---|
| Nova marcada | `'on'` | `True` |
| Nova desmarcada | `''` | `False` |
| Antiga completa, campo ausente | `None` | Conserva |
| Parcial, campo ausente | `None` | Conserva |
| Criação, campo ausente | `None` | `False` |

- Tela antiga com `visto` anterior à mudança do hash pode ter a edição recusada integralmente. A marca permanece protegida. `app/escala/services/cadastro_tipo.py:370,400,404`

**3. Prévia e cópia.** Prévia e salvar compartilham o payload e `preparar_tipo`. Cópia explícita reproduz o booleano. `app/escala/views_wizard.py:132,252,255`, `app/escala/services/cadastro_tipo.py:403,525`

**4. Admin.** Comportamento habitual do checkbox do ModelForm. Campo ausente equivale a desmarcado, inclusive em tela antiga. Permanece na fila. `app/escala/admin.py:8,24`

**5. Aviso.** Correto no escopo da convenção indicado pelo próprio texto. A dispensa no motor novo pressupõe jornada julgada e cadastro aplicável. `app/templates/escala/wizard_tipo_escala.html:120`, `app/ponto/calculador/intrajornada.py:23,40,72`
- Folha e espelho seguem pelo V2. PDF consome o espelho. TXT consome a indenização lavrada. Nenhum desses cálculos consulta SDF. `app/core/regua_cct.py:517`, `app/ponto/services/fechamento.py:988,1290`, `app/ponto/services/espelho.py:1198`, `app/relatorios/pdf_espelho.py:180`, `app/folha/export.py:523`

**6. RED por inspeção.** Sem as curas, INSERT legado falha pela coluna obrigatória, POST completo apaga a marca, ausência do hidden viola o regex e promessa antiga viola o texto esperado. `app/escala/tests/test_sdf_cadastro.py:52,78,80,89,117`
- Nenhuma exigência antiga retirada. Desmarcação continua testada mediante envio explícito, preservação da editada e recusa de tela vencida. `app/escala/tests/test_sdf_cadastro.py:92,98,99,100`. RED executado [nao verificado].

**7. Teto e Proibido.** 49/90 linhas de produto, 170/170 de teste, pelas adições de x_1. Comparação Git independente [nao verificado]. [nao verificado]
- Intervalo não batido fora do SDF: ramo e flag conservados. `app/ponto/calculador/intrajornada.py:39–45`
- Base em reais/Domínio: arquivos intactos no anexo x_1. `app/folha/export.py:523`
- Piso de par interno curto: constante e geometria intactas. `app/ponto/turnos.py:496`, `app/ponto/calculador/intrajornada.py:65`

**Fila numerada**

1. Dia passado sem célula pode receber a marca vigente. `app/escala/models.py:1522`
2. `DNA_CHAVES` e censo por marcos ainda não contemplam SDF. `app/ponto/management/commands/gerar_celulas.py:17`, `app/ponto/management/commands/censo_col900.py:118`
3. Ajuste A4 impõe duração mínima própria. `app/escala/services/escala_auto_executor.py:78`
4. Prova integrada de SDF com pausa pendente na ata. `app/ponto/calculador/pausa_janela.py:134`
5. Resultado dos mutantes, RED e inteira [nao verificado].
6. Admin legado ainda pode apagar a marca. `app/escala/admin.py:24`
7. Janela residual de importação prematura por reinício imprevisto ou novo processo no bind-mount. Ocorrência nesta subida [nao verificado]. `bin/deploy.sh:4,305`

## 31/12 14:12 · sessao 637eb5f78d20 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e mutantes | onde: app/ponto/tests/test_v3_noturno_dos_julgados.py:121

- **N-1:** duas provas incorporadas à tabela, com os valores e comentários preservados (`:121-122`).
- **N-2:** prova sem marcos removida e reservada à fatia 8 (`cadastro.py:68-70`).
- **N-3:** duas linhas em branco removidas entre métodos (`:84`, `:141`).

**Tamanho final:** 166 linhas. Único arquivo alterado: `app/ponto/tests/test_v3_noturno_dos_julgados.py`.

**Linhas novas (121–122)**

```python
            ('noite inteira na pausa','19:00 07:00 22:00 05:00','19:00 22:00 +05:00 +07:00',300,(300,0,0,0,0,0,0),{},None),  # 180 min antes das 22h + 120 depois das 5h, sem trabalho noturno a prorrogar.
            ('extra declarada com variação tolerada','08:00 17:00 12:00 13:00','08:00 12:00 13:00 17:03',480,(483,0,0,0,0,0,0),{'extra_depois':60,'decisao':None},None),  # 483 - 480 = 3 min dentro da extra declarada e da tolerância de marcação de 5.
```

**Mutantes para certificação**

- `noturno.py:31` — retirar a exigência de trabalho efetivamente noturno para prorrogar.
- `noturno.py:61` — retirar a proteção da variação tolerada na extra declarada.

Suíte, RED e morte dos mutantes: [nao verificado]. [nao verificado]

## 31/12 14:12 · sessao d76ebf7a577b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar suíte e mutante x_1 | onde: app/chamados/tests/test_conversa_em_lote.py:97

- **M-1:** Quatro cenários cobertos, às 23h59 e 00h01, com todas as perguntas julgadas avulsamente na carga mista e zero na carga íntegra. `test_conversa_em_lote.py:97–111`
- **M-2:** O cenário já possui carimbo anterior aos dois instantes e nenhuma batida futura. A pergunta sem data é removida. `test_conversa_em_lote.py:86–100`
- **M-3:** Preservadas a paridade, zero consultas na releitura e a chave do memo. `test_conversa_em_lote.py:103–113`

**RED esperado:** O mutante x_1 troca o último `None` por `agora` em `fio.py:475`. A chave diverge em `juizes.py:991–995`, provoca julgamento avulso e viola a exigência de conjunto vazio em `test_conversa_em_lote.py:111`. Execução [nao verificado].

**Tamanho final:** 319 linhas. Diff de +17/−14, crescimento líquido de 3 linhas no único arquivo alterado.

Suíte e mutante reservados à sessão. [nao verificado]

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

_2559 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
