# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 15:10** · publicado em **17/12/2026 15:10** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 15:10 · sessao 672f025e0e53 · LASTRO-PARTE-2-FILA-OPUS · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: corrigir a frase de sobras e testar os dois casos | onde: app/ponto/services/dia_do_colab.py:154

## BLOQUEIO

1. **A frase pode chamar de órfã a mesma batida que acendeu um marco.** Contraexemplo rastreado no produtor: DNA com `07:00` e `19:30`, régua com coluna só para `07:00`, entrada casada às `07:02` e uma sobra às `19:10`. Para o marco sem coluna, o cartório procura uma hora próxima entre as próprias órfãs e acende `19:30` com a luz `19:10`. A ata conserva `19:10` em `orfas`. A c3 publica duas batidas nos marcos e ainda afirma que uma batida “não casou com marco nenhum”. A base calava essa afirmação quando havia lâmpada acesa. A grade também põe em `orfas` batidas que casaram no alinhamento, mas perderam a coluna na projeção. A frase precisa preservar o significado de **sobra lavrada**. `app/ponto/services/cartorio.py:658`, `app/ponto/services/cartorio.py:687`, `app/ponto/services/cartorio.py:780`, `app/escala/utils.py:1849`, `app/escala/utils.py:1862`, `app/ponto/services/dia_do_colab.py:148`, anexo `x_1_diff.patch`, hunk de `_veredito_do_dia`.
2. **A frase perde a contagem que a ata antiga já declara.** `n_orfas` é uma forma legada de registrar sobras. O leitor da grade reconhece esse campo sozinho e conserva a multiplicidade, com hora desconhecida. Para uma ata agregada com `n_orfas=1`, sem `orfas` e sem lâmpada acesa, com uma batida civil, a base dizia uma órfã e a c3 cala mesmo com a contagem lavrada. Quando faltam **todos** os campos de sobras, o silêncio atende ao brief. O teste da véspera cobre lista vazia e chave ausente, ambos sem `n_orfas`. `app/escala/services/leitor_celula.py:242`, `app/escala/services/leitor_celula.py:247`, `app/escala/services/leitor_celula.py:267`, `app/ponto/services/dia_do_colab.py:154`, `app/api/tests/test_dia_do_colab.py:227`, anexo `x_1_diff.patch`, hunk de `_veredito_do_dia`.

## FILA

1. **Pendente vira falta e a frase pode deixar uma prevista sem parcela.** `acesa=None`, inclusive com `pendente=True`, sai como `bateu=false` e entra em `Faltou`. A pauta exige `False` explícito. Marco do DNA sem lâmpada sai com `bateu=null`, entra no total e fica fora da frase. A fixture fecha `5 = 1 batida + 1 dispensa + 2 faltas + 1 sem lâmpada`; a última parcela só aparece no JSON. A busca por hora também pode ocultar outra ocorrência prevista no mesmo minuto. `app/ponto/services/cartorio.py:970`, `app/ponto/services/lastro.py:401`, `app/ponto/services/dia_do_colab.py:32`, `app/ponto/services/dia_do_colab.py:148`, `app/pautas/services.py:462`, `app/api/tests/test_dia_do_colab.py:156`.
2. **Lâmpada acesa sem hora ou sem carimbo continua ambígua.** `acesa=True` sem luz nem carimbo dá `(true, batida, null)`. Uma isenção antiga sem carimbo e com luz na hora planejada dá `(true, batida, HH:MM)`. O produtor documenta a ambiguidade e tem fixture para acesa sem hora. Passar `None` evita publicar a hora planejada como marcação, mas o rótulo ainda afirma “batida”. No lastro nominal, julgamento e nota passam `hora` e usam esse fallback. Na ponta sem par, ambos passam `None` e a nota pode dizer apenas “consta acesa na ata”. `app/ponto/tests/test_t40_ata_lampadas.py:10`, `app/ponto/services/cartorio.py:612`, `app/ponto/services/lastro.py:331`, `app/ponto/services/lastro.py:350`, `app/ponto/services/lastro.py:394`, `app/ponto/services/lastro.py:413`, `app/ponto/services/lastro.py:424`.
3. **O diagnóstico ainda rederiva `tipo_trocado` pela primeira batida do minuto.** Duas ocorrências com tipos diferentes podem produzir a ação para a ocorrência errada. A ata já pode trazer `tipo_real` e o juiz de batida publica `tipo_divergente`. Em ata antiga sem `tipo_real`, a identidade só pelo minuto fica [nao verificado]. `app/ponto/services/diagnostico_escala.py:168`, `app/ponto/services/cartorio.py:744`, `app/ponto/juiz_batida.py:109`.
4. **A lista civil e a ata da jornada medem conjuntos diferentes.** Uma saída real `00:00` pode aparecer em `marcou_as` na véspera, na lista civil do dia seguinte e no diagnóstico da véspera. A lista civil também perde frações depois de `23:59:59`. Se a grade guarda uma sobra na linha do turno, a frase daquela linha pode contá-la com a batida fora da sua lista civil. A grade atribui sobras durante o alinhamento e coloca marcas ainda não consumidas na linha civil. Após retratação, as listas apuráveis excluem a batida, mas a lâmpada ainda pode dizer `bateu=true` enquanto a ata anterior for lida. A porta agenda a relavra. Publicar uma sobra antiga como batida atual é outra manifestação do bloqueio 1. `app/ponto/services/dia_do_colab.py:55`, `app/ponto/services/diagnostico_escala.py:140`, `app/escala/utils.py:1898`, `app/escala/utils.py:1958`, `app/ponto/turnos.py:3014`, `app/ponto/registro_batida.py:377`.
5. **Outros leitores conservam sentidos diferentes de `luz` e de presença.** A grade admite `luz` como fallback de `acesa` ausente e transporta o carimbo de isenção junto da hora sintética. A conferência de resposta e a materialização consultam a luz sem esse filtro. A contagem de batidas do status exclui isenção e dispensa, enquanto a conta correspondente do cartório exclui só dispensa. `app/ponto/marcos.py:20`, `app/escala/services/leitor_celula.py:177`, `app/escala/services/leitor_celula.py:199`, `app/chamados/juizes.py:1573`, `app/chamados/services/materializacao.py:471`, `app/ponto/status_dia.py:186`, `app/ponto/services/cartorio.py:1674`.
6. **O selo de relógio continua aceitando congelamento por arquivo.** Reintroduzir `timezone.localdate()` numa classe descongelada do mesmo arquivo ainda passa pelo atalho que encontra `freeze_time`. As três classes da c3 estão congeladas e usam datas explícitas. Os cenários mantêm os deslocamentos anteriores de três e cinco dias e a janela relativa do diagnóstico. Cobertura anterior específica de virada de relógio [nao verificado]. `app/core/tests/test_selo_teste_sem_relogio.py:28`, `app/api/tests/test_dia_do_colab.py:39`, `app/api/tests/test_dia_do_colab.py:56`, `app/api/tests/test_dia_do_colab.py:253`, `app/api/tests/test_dia_do_colab.py:279`, `app/api/tests/test_diagnostico_escala.py:28`, `app/api/tests/test_diagnostico_escala.py:80`, anexo `x_1_diff.patch`.

## Escrita, saídas e consumidores

| Campo da ata | Escritor e leitores |
|---|---|
| `acesa` | `lampadas_do_dia` escreve `True`, `False` ou `None`. A dispensa pode acender e o teto pode substituir `False` por `None` com `pendente=True`. A consulta compartilhada lê pelo estado lavrado. `app/ponto/services/cartorio.py:705`, `app/ponto/services/cartorio.py:744`, `app/ponto/services/cartorio.py:879`, `app/ponto/services/cartorio.py:979`, `app/ponto/services/lastro.py:403`. |
| `luz` | O cartório grava a hora da coluna ou a hora encontrada por proximidade. A grade fornece a hora planejada na isenção. A dispensa integral ou por justificativa limpa a luz. `como_acendeu` só lê `luz` depois dos carimbos. `app/ponto/services/cartorio.py:705`, `app/ponto/services/cartorio.py:744`, `app/escala/utils.py:914`, `app/ponto/services/cartorio.py:879`, `app/ponto/services/lastro.py:394`. |
| `isencao`, `dispensada` | A grade origina o crédito e a dispensa parcial. O cartório propaga ambos e escreve a dispensa integral ou por justificativa. A leitura dá precedência à dispensa se os dois carimbos estiverem presentes. A porta `lavrar_veredito` recebe e grava a ata. `app/escala/utils.py:914`, `app/escala/utils.py:1373`, `app/ponto/services/cartorio.py:621`, `app/ponto/services/cartorio.py:876`, `app/ponto/services/lastro.py:394`, `app/ponto/services/cartorio.py:2183`, `app/ponto/portas/celula.py:1282`. |

- **Saída por marco.** Luz real, inclusive `00:00`, dá `(true, batida, HH:MM)`. Dispensa e isenção carimbadas em lâmpada acesa dão `(false, dispensa|isencao, null)`. O motivo específico da dispensa fica fora do JSON. Apagada, indeterminada ou legada com luz sem `acesa` dá `(false, null, null)`. A base ainda publicava `marcou_as` na forma legada só com luz. Ata agregada ou vazia deixa o diagnóstico sem lâmpadas e o dia publica os marcos recuperáveis do DNA com `sem_lampada=true` e os três campos nulos. Após relavra por troca de marco, sai a nova hora prevista em `marco` e a hora real em `marcou_as` quando a batida acende o novo marco. `app/ponto/services/lastro.py:394`, `app/ponto/services/dia_do_colab.py:30`, `app/ponto/services/diagnostico_escala.py:155`, `app/ponto/portas/celula.py:527`, `app/ponto/services/cartorio.py:744`, anexo `x_1_diff.patch`.
- **Frase e bordas.** Sem célula, diz que nenhuma marca foi cobrada. Sem trabalho, diz que nenhuma era esperada e pode acrescentar dispensas e isenções. Na discordância, preserva o aviso, conta `len(marcos)` como cobradas e `len(batidas)` como batidas civis, depois acrescenta as duas categorias. Esses ramos retornam antes das sobras. O dia aceita data futura explícita, embora o cartório vede lavra futura. No dia em curso, o leitor usa a mesma frase e pode ler uma ata parcial ou ainda ausente. A API de diagnóstico limita a janela a hoje e exclui o último dia do indicador de trabalho sem turno. `app/ponto/services/dia_do_colab.py:121`, `app/api/views_mensageria.py:1752`, `app/api/views_mensageria.py:1976`, `app/api/views_mensageria.py:2022`, `app/ponto/services/cartorio.py:1591`, `app/ponto/services/cartorio.py:2415`, `app/ponto/services/diagnostico_escala.py:237`.
- **Quem recebe.** As duas APIs entregam os blocos, a ficha do copiloto inclui o dia em `hoje`, e `mensageria/nucleo` busca e injeta os blocos completos. O prompt manda usar a frase pronta, os marcos e, no diagnóstico, `tipo_trocado` e `acoes`. A c3 remove **Corrigir tipo** disparado por isenção ou dispensa. Também pode remover o dia da lista de discordâncias quando essa era a única causa e o dia não foi pedido. A tela de calendário lê a grade, a pauta lê as apagadas explícitas e os links de ação levam às telas existentes. Consumo direto dos cinco campos em template ou JavaScript e a resposta efetiva do copiloto [nao verificado]. `app/api/views_mensageria.py:1993`, `app/api/views_mensageria.py:2025`, `app/colaboradores/services/ficha.py:282`, `mensageria/nucleo/core_client.py:352`, `mensageria/nucleo/ferramentas.py:1062`, `mensageria/nucleo/copiloto.py:223`, `mensageria/nucleo/copiloto.py:239`, `app/ponto/services/diagnostico_escala.py:108`, `app/ponto/services/diagnostico_escala.py:220`, `app/ponto/services/diagnostico_escala.py:230`, `app/colaboradores/services/calendario.py:463`, `app/pautas/services.py:462`.

## C2 e provas

A cura da **leitura duplicada** está na origem. Os dois serviços delegam os três campos à mesma função. A **classe no relógio real** também foi curada na origem. Quanto à **falsa órfã da véspera**, a consulta deixou de deduzir casamento da lista civil. O teste confirma o dia do turno pela autoridade e preserva a saída civil no JSON. Os bloqueios acima ficam na transposição das sobras lavradas para a frase. O diff de produção é de leitura e apresentação, sem novo escritor ou alteração de cálculo, rubrica, TXT ou folha. `app/ponto/services/lastro.py:401`, `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/diagnostico_escala.py:162`, `app/api/tests/test_dia_do_colab.py:223`, `app/api/tests/test_dia_do_colab.py:253`, `app/docs/LEIS.md:97`, anexo `x_1_diff.patch`.

| Teste novo | O que morde | [nao verificado]
|---|---|
| Dispensa e isenção no dia | Na main, o primeiro erro de cada teste é `bateu=true`. Também cobram hora nula, categoria e frase. `app/api/tests/test_dia_do_colab.py:150`, `app/api/tests/test_dia_do_colab.py:178`. |
| Meia-noite no dia e no diagnóstico | A main já preservava `00:00` e a ação legítima. O primeiro RED é a ausência de `acendeu_por`. Os asserts de hora e ação protegem o comportamento anterior. `app/api/tests/test_dia_do_colab.py:199`, `app/api/tests/test_diagnostico_escala.py:181`, anexo `x_1_diff.patch`. |
| Isenção e dispensa no diagnóstico | A main encontra a saída real às `17:00` pela luz sintética da isenção e oferece **Corrigir tipo**. O teste exige que a saída continue na lista. `app/api/tests/test_diagnostico_escala.py:150`, `app/api/tests/test_diagnostico_escala.py:156`. |
| Véspera e órfã com outro marco batido | O mutante `m01` morde os dois lados da cura e `m02` morde o silêncio indevido. Contra a main, o teste da véspera chega primeiro à asserção de duas isenções, antes da frase indevida. O RED específico da véspera é contra a regra da c2. `app/api/tests/test_dia_do_colab.py:234`, `app/api/tests/test_dia_do_colab.py:248`, anexo `x_9_red.txt:2`. |
| Delegação dos dois leitores | Compara os valores e cobra uma chamada por lâmpada em cada serviço. `m03` e `m04` mordem a cópia local mesmo quando ela devolve os mesmos valores. `app/api/tests/test_diagnostico_escala.py:194`, `app/api/tests/test_diagnostico_escala.py:215`, anexo `x_9_red.txt:8`. |

Faltaram mutantes para **tratar toda sobra como falha de casamento**, **ignorar a forma legada `n_orfas`** e **reintroduzir relógio real só na segunda classe**. A prova da véspera planta as atas e a prova da órfã usa o mesmo dia civil. Nenhuma delas cobre uma sobra produzida pelo cartório e guardada em outra linha. `app/api/tests/test_dia_do_colab.py:217`, `app/api/tests/test_dia_do_colab.py:244`, `app/escala/utils.py:1898`, `app/core/tests/test_selo_teste_sem_relogio.py:34`, anexo `x_7_entrega_c3.md`, seção de mutantes.

O anexo registra `rc=0` em 1.536 testes e `rc=1` nos 15 mutantes. Conferi a árvore em leitura. Execução independente da suíte, identidade Git do hash, incidência em produção e efeito financeiro em produção [nao verificado]. Anexo `x_9_red.txt:1`. [nao verificado]

## 17/12 15:07 · sessao db75611b30fa · NOTURNO-FOLGA-E-ENTRADA-1712-1505 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a trava do item (5) e confirmar o alcance da entrada no chat | onde: app/docs/CORTES.md:688

**1. Divergência do aval.** O item (5) diz que a `MOTOR-LE-O-TURNO` segue travada pela PAR. O corte das 14:30 encerrou a PAR sem pouso, e o BACKLOG registra expressamente que ela deixou de travar a `MOTOR-LE-O-TURNO` às 14:35. Refazer o escopo sobre a main sem a PAR é coerente com esse estado. O D+1 continua com a `MOTOR-LE-O-TURNO`, e o `!` da linha 2691 já foi respondido com o sítio atribuído à `VAO-DA-JORNADA-JUIZ`. `x_aval.txt:1`, `app/docs/CORTES.md:688–689`, `app/docs/BACKLOG.md:2538`, `app/docs/PROMPTS.md:3609`.

Fora essa divergência e a emenda deliberada, o `!` delimitado, o RED, a mão única e o opus final são compatíveis com o rito. A linha antiga do RELATO já consta como `RESPONDIDA`. O TXT pelo fluxo vigente e a lista ao DP são compatíveis com manter o exportado intacto, desde que o fluxo preserve o portão de HE aplicável. O estado da comp 11 e a existência do `PROXIMO.md` fora da cópia ficam [nao verificado]. `CLAUDE.md:119`, `CLAUDE.md:159–164`, `CLAUDE.md:189–192`, `.claude/skills/cura-e-selos/SKILL.md:15–19`, `.claude/skills/codex-e-agentes/SKILL.md:28`, `app/docs/RELATO.md:10020`, `app/docs/LEIS.md:160–161`, `app/docs/CORTES.md:690`.

**2. Sítios e efeito no motor.**

- **Folga.** `motor_calculo_v2.py:1594` é o sítio certo. O mensal chama a guarda depois de calcular o par. Quando a guarda incide, ela publica os minutos para a Gestão de HE, zera trabalhado, noturno e outras rubricas, e colapsa o par efetivo. A lavratura já lê o adicional noturno da folga. Preservar esse adicional no ramo bloqueado tem efeito próprio, enquanto liberar o par inteiro também mudaria a rubrica da folga. `app/ponto/motor_calculo_v2.py:1620–1654`, `app/ponto/motor_calculo_v2.py:1655–1675`, `app/ponto/motor_calculo_v2.py:2741–2745`, `app/ponto/services/dia_pago.py:238–255`.
- **Entrada.** `janela_he.py:107` devolve o marco efetivo, os minutos de fora e o sinal de teto. O chamador direto é `MotorBase._entrada_efetiva`, que trata a autorização e acusa Cadastro x Realidade. Ele é chamado por `_janela_do_par` e também diretamente pelo `Motor12x36ComEscala`, para pontualidade. O import em `calculador/regras.py:30` existe para o selo. `app/ponto/janela_he.py:107–136`, `app/ponto/motor_calculo_v2.py:1875–1898`, `app/ponto/motor_calculo_v2.py:1965–1973`, `app/ponto/motor_calculo_v2.py:3845–3856`, `app/ponto/calculador/regras.py:30`.
- **Linhas com o mesmo efeito.** Hoje o 12x36 e o Comercial usam o mesmo `e` para o trabalhado integral e para a base da HE. Trocar só o retorno do recorte alargaria os dois. O ajuste precisa alcançar `_entrada_efetiva` e `_janela_do_par`, as contas e os recortes de pausa desses dois motores, e a gravação da base, que hoje só representa uma saída recortada. Se o alcance incluir o Partido, também entram a duração do par e a soma que alimenta a HE diária e semanal, inclusive o ganho noturno usado na base diária. O crédito de pares fechados no dia aberto e o leitor de segmentos do calculador também consomem a base existente e precisam ser conferidos se o contrato ganhar um marco de entrada. `app/ponto/motor_calculo_v2.py:1885–1898`, `app/ponto/motor_calculo_v2.py:1965–1992`, `app/ponto/motor_calculo_v2.py:3053–3063`, `app/ponto/motor_calculo_v2.py:3093–3101`, `app/ponto/motor_calculo_v2.py:3509–3527`, `app/ponto/motor_calculo_v2.py:3550–3555`, `app/ponto/motor_calculo_v2.py:3198–3208`, `app/ponto/motor_calculo_v2.py:3250–3252`, `app/ponto/motor_calculo_v2.py:3410–3429`, `app/ponto/motor_calculo_v2.py:3454–3464`, `app/ponto/motor_calculo_v2.py:2838–2854`, `app/ponto/calculador/alimentacao.py:167–175`.

**3. Virada ou todo par.** A lei escrita anterior **não resolve essa escolha para a entrada**. A L-097 e a resposta de 23/11 dizem que o trecho preservado é o **após a saída**. A V6 diz que antecipação e prorrogação pertencem à mesma jornada e remete a classificação à apuração. O `!` posterior limitou o pouso da cauda aos turnos que cruzam, no 12x36 e no Comercial. O novo literal manda contar o trecho antes do marco, sem escrever a condição de virada, e remete ao precedente da saída. Falta fixar se essa remissão também importa o limite do pouso. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:2846`, `app/docs/PROMPTS.md:2852`, `app/docs/PROMPTS.md:3052`, `app/docs/PROMPTS.md:3087`, `x_aval.txt:1`.

**4. Pontualidade.** Sim, uma troca ingênua pode reduzir indevidamente atraso ou saída antecipada. A L-097 preserva a vedação de compensação, e o corte de 01/10 já manda usar o trabalhado real no teto da L-093. Hoje o teto soma `minutos_trabalhados + minutos_fora_janela`. Na saída preservada, o motor devolve a batida para o trabalhado, **zero** para essa soma de fora e o marco para a base da HE. O julgamento das pontas usa as batidas cruas. Na entrada, manter o mesmo minuto nos dois termos reduziria artificialmente o teto. `app/docs/LEIS.md:113`, `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`, `app/ponto/motor_calculo_v2.py:1334–1344`, `app/ponto/motor_calculo_v2.py:1944–1948`, `app/ponto/motor_calculo_v2.py:2470`.

**5. Noturno em folga com HE recusada.** Para **folga comum efetivamente trabalhada**, os cortes são compatíveis. O de 30/09 manda pagar o adicional. O de 26/10 manda levar o dia inteiro sem previsto à Gestão de HE. Os cortes de 27–29/11 mantêm a pendência da folga comum e tratam da exceção e da recusa no fluxo de **feriado**. A pendência continua sujeita ao portão do TXT, cujo corte de 17/12 prevê reter só o colaborador acima do limite e sem decisão. A confirmação do trabalho em cada folga raspada e o valor devido por colaborador ficam [nao verificado]. `app/docs/PROMPTS.md:299`, `app/docs/PROMPTS.md:1494`, `app/docs/PROMPTS.md:3176`, `app/docs/PROMPTS.md:3251`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:690`.

## 17/12 15:06 · sessao 65c2c601c8b5 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: selar a transição da trilha antiga antes do pouso | onde: bin/acorda.py:484

## BLOQUEIO

1. **Reserva f2 sem inode pode prender a obra inteira.** Uma última tentativa com `RESERVADO` de três campos, `LANCADO` com executor e leitor, e sem `FIM` entra em `_reservas_abertas`. Mesmo depois de os dois processos saírem e a lease soltar, o cron exige quatro campos e a baixa agora recusa a reserva. O juiz barra até um gatilho independente da mesma obra. A f3 ainda permitia à sessão dar baixa nesse estado. Se o leitor original já saiu sem gravar `FIM`, falta uma porta de recuperação na cópia. Quantas reservas desse formato existem no pouso [nao verificado]. `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:390`, `bin/rc_sem_colher.py:493`, `bin/rc_sem_colher.py:744`, `bin/acorda.py:377`, `bin/acorda.py:427`, `bin/acorda.py:484`, `x_1_diff_f4.patch:6`

2. **O veto legado alcança um recibo comprovadamente novo.** O parser aceita `RESERVADO` com a identidade de A seguido de `LANCADO` com PID único. Publique B, de identidade diferente, no mesmo caminho, e aponte o plano para outro lançador elegível. A f4 ainda veta B pelo caminho do gatilho. A regra julgada pede a recusa quando a trilha deixa A e B indistinguíveis. O selo troca o recibo no mesmo caminho e confere só a listagem. Para conferir elegibilidade, troca também o caminho do gatilho. `x_5_julgamento.md:9`, `bin/tests/test_colher_rc.sh:172`, `bin/tests/test_colher_rc.sh:1360`, `bin/tests/test_colher_rc.sh:1369`, `bin/rc_sem_colher.py:489`, `bin/rc_sem_colher.py:550`, `bin/rc_sem_colher.py:740`

3. **A colheita passou a poder rearmar um recibo legado já disparado.** Sequência aceita pelo código: `LANCADO` PID único sem reserva vinculante, `FIM` correspondente, o mesmo verde ainda no caminho, V6 já gravada e `PROXIMO` ainda apontando ao lançador original. A sessão reapresenta a marca com outro lançador elegível. Na f3, o consumo pela hora classificava o plano anterior como armado e a colheita o preservava. Na f4, o `FIM` tira o gatilho do veto legado, o consumo perde o vínculo e a colheita pode instalar o novo plano. A próxima passagem pode dar o segundo GO. A presença dessa sequência na trilha viva [nao verificado]. `x_1_diff_f4.patch:46`, `bin/rc_sem_colher.py:418`, `bin/rc_sem_colher.py:489`, `bin/rc_sem_colher.py:640`, `bin/rc_sem_colher.py:793`, `bin/rc_sem_colher.py:990`, `bin/colher_rc.py:130`, `bin/colher_rc.py:169`, `bin/acorda.py:604`

## Julgamento e saída da sessão

- **x_5, item 1.** O mesmo gatilho com `LANCADO` legado sem `FIM` barra o GO pelo lançador alternativo e devolve a pendência. A cura na origem tem as duas bordas acima. Para PID único sem reserva, a sessão pode colher o resultado comprovado e publicar o passo seguinte com um gatilho genuinamente novo, ou registrar um plano terminal quando couber. Isso encaminha a obra. A entrada antiga continua na trilha e a baixa exige uma tentativa aberta. O julgamento relata 16 pares, sem as linhas necessárias para atribuir uma saída a cada um [nao verificado]. `x_5_julgamento.md:7`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:740`, `bin/rc_sem_colher.py:982`, `bin/rc_sem_colher.py:1095`, `bin/colher_rc.py:144`, `bin/acorda.py:480`
- **x_5, itens 2 e 3.** A baixa sem identidade foi curada na origem, sob `lanca.lock`, antes de abrir a etapa. Com identidade correta, executor ou leitor registrado vivo ou incerto barra a baixa. A lease original viva também barra, inclusive se a pasta foi movida. O leitor pode gravar `FIM`, o cron pode reconciliar com a prova exigida e a sessão pode usar `--baixa-manual` quando a lease soltar. O vínculo com o descritor do titular ficou fora da f4 por decisão do brief. `x_2_brief.md:27`, `bin/acorda.py:373`, `bin/acorda.py:419`, `bin/acorda.py:476`, `bin/acorda.py:484`, `bin/acorda.py:489`, `bin/acorda.py:499`, `bin/acorda.py:626`
- **Consumo armado.** Um verde legado efetivamente usado, sem vínculo demonstrável, pode reaparecer em consultas sucessivas. `RC SEM COLHER` tem corte de 24 h e respeita a marca V6. Só marcar `colhido` pode deixar `RC SEM PROXIMA` se o plano armado continuar sem prova de consumo. A sessão resolve a pendência pela colheita com um próximo válido. `bin/rc_sem_colher.py:156`, `bin/rc_sem_colher.py:258`, `bin/rc_sem_colher.py:793`, `bin/rc_sem_colher.py:931`, `bin/rc_sem_colher.py:1020`, `bin/colher_rc.py:121`

## FILA

- **A→B→A e morte falsa.** A ACORDA pode fotografar A, o titular confirmar e herdar B, e A voltar antes do segundo `lstat`. A reserva identifica A. Se executor e leitor saírem e um descendente mantiver B, a reconciliação ou a baixa pode fechar pela identidade errada. A f4 preserva essa fronteira. A porta que produz A→B→A na pasta da etapa em produção [nao verificado]. `bin/acorda.py:275`, `bin/acorda.py:436`, `bin/acorda.py:502`, `bin/acorda.py:567`, `bin/acorda.py:587`, `bin/codex_admissao.py:295`
- **Lease da substituta.** Com identidade válida na reserva, a baixa ainda pode tomar temporariamente a trava da pasta atual antes de comparar os inodes. Ela solta a trava ao sair. Esse caminho já existia na f3. `bin/acorda.py:493`, `bin/acorda.py:499`, `bin/acorda.py:502`, `bin/acorda.py:509`
- **Trilha nova, segundo GO após `FIM`.** Depois do fim, a reserva deixa o índice da obra. Uma republicação direta do mesmo recibo para outro lançador elegível consulta outro par e pode partir de novo. A deduplicação da f3 já tinha essa fronteira. `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:493`, `bin/rc_sem_colher.py:640`, `app/docs/RELATO.md:500`
- **Cinco itens herdados.** Tradução do `75` remoto da suíte, origem do marcador `LIMITE`, cauda incompleta, espera que só reconsulta diante de `.rc` e limitador de `RECUSA` por par. `bin/suite.sh:391`, `bin/codex_pergunta.sh:1142`, `bin/acorda.py:382`, `bin/disjuntor.py:4019`, `bin/rc_sem_colher.py:809`

**Mutante provável.** Retirar só a checagem do PID do leitor na baixa. O selo põe o executor vivo e o leitor em `0 ?`. O caso que deve matar o mutante tem executor morto, lease solta e leitor vivo aguardando `lanca.lock` para gravar `FIM`. Sobrevivência por execução [nao verificado]. `bin/acorda.py:367`, `bin/acorda.py:373`, `bin/acorda.py:489`, `bin/tests/test_colher_rc.sh:1282`

**Prova disponível.** Os cinco blobs conferem com os destinos dos diffs. O vínculo com o commit pedido [nao verificado]. `x_1_diff_f4.patch:2`, `x_7_diff_fatia.patch:2`. `x_9` registra três selos com rc 0. Nos três mutantes, a saída exibida é a falha injetada de publicação do caso `sem_marca_orfa`. A mordida na assertiva esperada de cada mutante [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:4`, `bin/tests/test_colher_rc.sh:841`, `bin/tests/test_colher_rc.sh:855`. A verificação foi estática e uma janela de leitura passou do limite, com 150 linhas [nao verificado].

## 17/12 15:05 · sessao 14ecac26c07e · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code roda a matriz e o RED integral | onde: bin/codex_runner_compara.py:616

O diff está na cópia em `64a783b51aa1a66dc11e0bbf3d41e8aa92e33ea6`. O runner monta o prompt a partir da pergunta e dos anexos resolvidos, chama o raspador existente e corta o dado raspado em 300.000 bytes. O rodapé começa logo depois do último byte, sem aviso adicional, como no wrapper. (`bin/codex_runner.py:234`, `bin/codex_runner.py:263`, `bin/codex_runner.py:313`, `bin/codex_pergunta.sh:884`, `bin/codex_pergunta.sh:911`)

O comparador ajusta o caminho da cópia no cabeçalho do oráculo e confronta os bytes do stdin. Em divergência, mostra tamanho, SHA-256 e a primeira posição diferente, com índice a partir de zero. O placar imprime o HEAD, os três SHA-256, a fixture e o par `abriu`/`fechou` filtrado por obra e PID. Conferi o placar com uma trilha sintética e confirmei que uma abertura sem fecho diverge. A trilha da matriz integral fica [nao verificado]. (`bin/codex_runner_compara.py:491`, `bin/codex_runner_compara.py:511`, `bin/codex_runner_compara.py:657`)

### Controles antes e depois

Antes, o laudo registrava 47 casos, 16 controles e sete `NAO COBERTO`. A seleção agora tem 54 casos, com sete sondas novas e zero promoções de `NAO COBERTO`. Compilei os 47 mutantes de caso. O resultado integral dos 47 casos anteriores fica [nao verificado]. (`x_4_matriz_e_red.txt:2`, `x_4_matriz_e_red.txt:19`, `bin/codex_runner_compara.py:104`, `bin/codex_runner_compara.py:131`, `bin/codex_runner_compara.py:958`)

Nas sondas locais, executei o trecho real de montagem do wrapper e o runner com replay falso. A resolução da origem foi simulada na fixture sem metadados Git. Os cinco casos de stdin deram bytes iguais com a cura e divergiram com seus mutantes. As duas recusas deram rc 4 e zero chamadas registradas, enquanto os mutantes deram rc 97 e uma chamada. (`bin/codex_pergunta.sh:873`, `bin/codex_runner_compara.py:328`, `bin/codex_runner_compara.py:758`, `bin/codex_runner_compara.py:1161`)

| Controle | Efeito observado com o mutante |
|---|---|
| Ordem dos anexos | Primeiro byte diferente `a` → `b`, com o mesmo tamanho. `bin/codex_runner_compara.py:758` |
| Raspagem | O bruto chega ao stdin, `[` → `N`, com 23 bytes a mais. `bin/codex_runner_compara.py:760` |
| 299.999 bytes | Limite de 299.998 perde um byte do dado. `bin/codex_runner_compara.py:763` |
| 300.000 bytes | Limite de 299.999 perde um byte do dado. `bin/codex_runner_compara.py:765` |
| 300.001 bytes | Limite de 300.001 inclui `0xa9`, o segundo byte do caractere cortado. `bin/codex_runner_compara.py:767` |
| Falha do envelope | Ignora o rc do falso e registra uma chamada. `bin/codex_runner_compara.py:769` |
| Falha da raspagem | Encaminha o bruto após a recusa e registra uma chamada. `bin/codex_runner_compara.py:771` |

### Comandos para o Code

A partir da raiz da cópia, o primeiro comando executa a matriz e o segundo acrescenta os controles e mutantes do RED. (`bin/codex_runner_compara.py:632`, `bin/codex_runner_compara.py:685`)

```bash
FIXTURE=$(mktemp -d "$PWD/app/esmeril-guarda3.XXXXXX")
export PYTHONDONTWRITEBYTECODE=1
args=(--pasta "$FIXTURE" --wrapper bin/codex_pergunta.sh --runner bin/codex_runner.py)
python3 -B bin/codex_runner_compara.py "${args[@]}"
python3 -B bin/codex_runner_compara.py "${args[@]}" --red
```

### Mutantes

Cada bloco se aplica separadamente à cura. Os sete passaram em `git apply --check`. (`bin/codex_runner_compara.py:758`, `bin/codex_runner_compara.py:841`)

**Ordem dos anexos** (`bin/codex_runner.py:294`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -293,3 +293,3 @@
                     raise Recusa(4, mensagem)
-            for nome_anexo, anexo in anexos:
+            for nome_anexo, anexo in reversed(anexos):
                 arquivo.write(os.fsencode(f"== anexo: {nome_anexo} ==\n"))
```

**Pular a raspagem** (`bin/codex_runner.py:297`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -296,2 +296,3 @@
                 arquivo.write(destinos.conferir(anexo, pasta).read_bytes())
+        return bruto.read_bytes()[:CORTE_PROMPT]
         raspador = destinos.conferir(fonte.with_name("raspar_publico.py"), pasta)
```

**Corte com 299.999 bytes** (`bin/codex_runner.py:308`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -307,3 +307,3 @@
             with (pub / "SESSAO.md").open("rb") as raspado:
-                return raspado.read(CORTE_PROMPT)
+                return raspado.read(CORTE_PROMPT - 2)
         except (OSError, subprocess.TimeoutExpired) as erro:
```

**Corte com 300.000 bytes** (`bin/codex_runner.py:308`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -307,3 +307,3 @@
             with (pub / "SESSAO.md").open("rb") as raspado:
-                return raspado.read(CORTE_PROMPT)
+                return raspado.read(CORTE_PROMPT - 1)
         except (OSError, subprocess.TimeoutExpired) as erro:
```

**Corte com 300.001 bytes** (`bin/codex_runner.py:308`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -307,3 +307,3 @@
             with (pub / "SESSAO.md").open("rb") as raspado:
-                return raspado.read(CORTE_PROMPT)
+                return raspado.read(CORTE_PROMPT + 1)
         except (OSError, subprocess.TimeoutExpired) as erro:
```

**Falha do envelope** (`bin/codex_runner.py:292`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -291,3 +291,3 @@
                     raise Recusa(4, mensagem) from erro
-                if resultado.returncode:
+                if False:
                     raise Recusa(4, mensagem)
```

**Falha da raspagem** (`bin/codex_runner.py:305`)

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -305,3 +305,3 @@
             if resultado.returncode:
-                raise Recusa(4, "codex: raspagem recusou (rc 4)")
+                return bruto.read_bytes()[:CORTE_PROMPT]
             with (pub / "SESSAO.md").open("rb") as raspado:
```

## 17/12 14:58 · sessao cd818c44b3b5 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: obter aval para preparar os pares por dia antes do cálculo | onde: app/ponto/motor_calculo_v2.py:2742

O laço mensal atribui o dia e já calcula cada par. Para cumprir a decisão de apurar o déficit uma vez por jornada e publicá-lo após o último vão reconhecido, preciso reunir os pares pelo dia já atribuído antes dessa chamada. O trecho `2697–2776` está fora do censo autorizado. A cura ficou pendente nesse ponto. [app/ponto/motor_calculo_v2.py:2697] [app/ponto/motor_calculo_v2.py:2742] [app/docs/LEIS.md:154]

Escrevi 14 métodos de teste, incluindo o caso 15, o controle `60/20 → 40` e a conferência de motor e oráculo no `DiaPago`. A sintaxe passou pela análise do Python. A suíte e os REDs por valor estão [nao verificado]. [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [app/ponto/tests/test_intervalo_pre_assinalado.py:77] [app/ponto/tests/test_intervalo_pre_assinalado.py:127] [app/ponto/tests/test_intervalo_pre_assinalado.py:215] [nao verificado]

A entrega desta volta contém somente o arquivo novo de testes. O motor e as expectativas vizinhas ficaram intactos. Os diffs aplicáveis dos mutantes dependem da cura pendente. [app/ponto/tests/test_intervalo_pre_assinalado.py:1] [app/ponto/motor_calculo_v2.py:2742] [nao verificado]

LEI-AKITA padrao=Single Writer Principle. [app/docs/LEIS.md:154]

## 17/12 14:56 · sessao 0ed960c58b16 · RECALCULO-APAGA-APROVACAO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar C2–C4 na base e verificar a suíte e os mutantes antes do opus | onde: app/ponto/tests/test_recalculo_apaga_aprovacao.py:201

O diff está na cópia, em [fechamento.py](/home/ronald/wt-codex-recalculo-apaga-aprovacao-144729/app/ponto/services/fechamento.py:1363) e [test_recalculo_apaga_aprovacao.py](/home/ronald/wt-codex-recalculo-apaga-aprovacao-144729/app/ponto/tests/test_recalculo_apaga_aprovacao.py:28).

- **Recálculo sem TXT vigente.** O mensal lido aberto usa a lista já existente de colunas calculadas. A criação continua pelo `get_or_create`, e a escrita mensal e a do `DiaPago` continuam na mesma transação. O recorte entregue conserva o escritor anterior, a guarda e o caminho de Pauta. `app/ponto/services/fechamento.py:1077` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1426` · `app/ponto/services/fechamento.py:1522`
- **Aprovação individual sem TXT vigente.** O `UPDATE` condicional por PK grava `status`, `aprovado_por`, `aprovado_em` e `atualizado_em`. A releitura devolve a linha gravada ou levanta `DoesNotExist` se ela sumiu. A segunda aprovação mantém o `ValueError` e a mensagem do modelo. O ramo entregue segue pelo `save()` anterior. `app/ponto/services/fechamento.py:1608` · `app/ponto/services/fechamento.py:1615` · `app/ponto/models.py:497`
- **Efeitos do `save()`.** Os dois escritores registram explicitamente `atualizado_em`, que vinha do `auto_now`. O recálculo continua registrando `derivado_em`. A inspeção do `save()` do modelo encontrou a recusa de segunda aprovação e a chamada a `super().save()`. A busca na cópia não encontrou receptor de `pre_save` ou `post_save` para o mensal. Receptores instalados em execução [nao verificado]. `app/ponto/models.py:484` · `app/ponto/models.py:497` · `app/ponto/apps.py:7` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1415` · `app/ponto/services/fechamento.py:1617`

Os oito casos foram escritos com o serviço ainda na base. As corridas usam POSTs em threads distintas, conferem os PIDs dos backends PostgreSQL e liberam o ato atrasado depois do retorno e da leitura pós-commit do primeiro. Os REDs esperados são a comparação final do carimbo em C2, do carimbo e da observação em C3 e das cifras e da derivação em C4. Sintaxe, diff e aplicabilidade dos mutantes abaixo passaram nas verificações estáticas. Execução em PostgreSQL, ponto efetivo de falha, morte dos mutantes e suíte [nao verificado]. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:118` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:212` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:230` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248`

**Mutantes independentes**

**(a)** Volta ao `save()` integral quando o recálculo leu aberto. C2 e C3 devem falhar na comparação final. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:212` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:230`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1360,7 +1360,7 @@
                     # `motivos_espelho`/`causa_espelho`/`previsto_em`. Nao ha segunda derivacao aqui: e a
                     # escolha entre entregar o objeto ou uma fatia dele.
                     leitura[colab.pk] = _forma_da_leitura(fechamento, retornar_objeto)
-                elif fechamento.status == 'aberto' and colab.empresa_id in _exportadas:
+                elif fechamento.status == 'aberto':
                     # O48 passo 6: o carimbo da lavra vai AQUI, no ramo que ESCREVE, e nao junto da
                     # derivacao do previsto (linha ~671), que mora dentro de um `try`: carimbar la daria
                     # registro gravado SEM carimbo quando a grade falha, que e exatamente a ambiguidade
```

**(b)** Restaura o `save()` integral da aprovação. C4 deve flagrar a reposição das cifras e da derivação antigas. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1602,26 +1602,7 @@
 def aprovar(fechamento, *, por):
-    """Carimba um mensal e devolve a linha gravada."""
-    from django.db import transaction
-    from folha.export import competencia_entregue
-    from ponto.models import FechamentoMensal
-
-    if competencia_entregue(fechamento.colaborador.empresa_id, fechamento.mes, fechamento.ano):
-        fechamento.status = 'aprovado'
-        fechamento.aprovado_por = por
-        fechamento.aprovado_em = timezone.now()
-        fechamento.save()
-        return fechamento
-
-    linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
-    with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
-        )
-        gravado = linha.get()
-        if not alterados:
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. '
-                'Reabra explicitamente antes de editar.'
-            )
-    return gravado
+    """Um colaborador (aprovar_colaborador): save inteiro, como sempre foi."""
+    fechamento.status = 'aprovado'
+    fechamento.aprovado_por = por
+    fechamento.aprovado_em = timezone.now()
+    fechamento.save()
+    return fechamento
```

**(c)** Retira a condição de estado. C5 deve falhar porque o segundo POST deixa de levantar `ValueError`. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:255`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1614,7 +1614,7 @@
 
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
+        alterados = linha.update(
             status='aprovado', aprovado_por=por,
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
```

**(d)** Omite `horas_trabalhadas` do recálculo. C1–C4 e C6 devem falhar na conferência da lavra. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:109`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1385,7 +1385,6 @@
                     # secao 4 do CLAUDE.md ja descreve ("a forense le a versao nova achando que le a original").
                     FechamentoMensal.objects.filter(pk=fechamento.pk).update(
                         atualizado_em=timezone.now(),
-                        horas_trabalhadas=fechamento.horas_trabalhadas,
                         horas_noturnas=fechamento.horas_noturnas,
                         horas_extras=fechamento.horas_extras,
                         horas_extras_50=fechamento.horas_extras_50,
```

**(e1)** Omite o autor. **(e2)** omite o instante. Cada variante deve derrubar C2, C4, C5 e C6 na comparação do carimbo. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:210` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:246` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:265` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:282`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1615,7 +1615,7 @@
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
+            status='aprovado',
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
         gravado = linha.get()
```

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1616,7 +1616,7 @@
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
             status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
+            atualizado_em=timezone.now(),
         )
         gravado = linha.get()
         if not alterados:
```

Para os controles, retirar a gravação na reabertura deve derrubar C6 na limpeza do carimbo. Dispensar `turno_aberto` na view deve derrubar C7 na resposta do POST. Retirar `(9, 2026)` da guarda deve derrubar C8 na contagem de processados. Execução desses mutantes [nao verificado]. `app/ponto/services/fechamento.py:1635` · `app/ponto/views.py:1533` · `app/ponto/services/fechamento.py:39` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:280` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:293` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:308`

LEI-AKITA padrao=Single Writer Principle `app/docs/GLOSSARIO.md:12` · `app/core/portas.py:505`

## 17/12 14:54 · sessao 008343ffc98b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code e opus verificarem a candidata pelo RED-CERTO | onde: bin/tests/test_colher_rc.sh:470

A tentativa adicional de rodar `reserva_pelo_par` criou `logs/acorda`, um caminho ignorado pelo Git, dentro da fixture temporária. A fixture foi removida ao fim do ensaio. Pela regra do brief, isso aciona o descarte da volta. O diff está nos três arquivos pedidos. `bin/tests/test_colher_rc.sh:134`, `bin/tests/test_colher_rc.sh:470`, `bin/acorda.py:636`

- **Legado pelo gatilho.** A reserva era consultada pelo par exato, e o consumo legado aceitava apenas a comparação de horários. Agora o `LANCADO` legado sem `FIM` impede nova partida pelo mesmo gatilho e devolve a obra à sessão. Com plano armado, o consumo exige vínculo com o recibo. A passagem lê as pendências, e o juiz lê o consumo e a devolução. `bin/rc_sem_colher.py:487`, `bin/rc_sem_colher.py:640`, `bin/rc_sem_colher.py:740`, `bin/rc_sem_colher.py:796`, `bin/rc_sem_colher.py:836`, `bin/rc_sem_colher.py:1095`, `bin/acorda.py:563`
- **Baixa sem identidade.** A baixa aceitava a reserva de três campos e podia tomar a lease da pasta substituta. Agora valida `dispositivo:inode` sob `lanca.lock`, antes de abrir a etapa ou escrever `FIM`. Identidade ausente ou inválida retorna rc 1 com motivo. O leitor do `FIM` e a reconciliação também leem a trilha. `bin/acorda.py:377`, `bin/acorda.py:419`, `bin/acorda.py:476`, `bin/acorda.py:484`, `bin/acorda.py:502`, `bin/acorda.py:634`

No ensaio focado com fixtures em `pistas/`, a base deu um GO pelo lançador alternativo e aceitou a baixa sem inode com rc 0. Os dois casos passaram com a correção, incluindo o outro gatilho elegível e a baixa com inode após soltar a lease. Cada mutante abaixo falhou na assertiva indicada, e os três patches passaram em `git apply --check`. Suíte completa e ocorrência em produção [nao verificado]. `bin/tests/test_colher_rc.sh:1324`, `bin/tests/test_colher_rc.sh:1332`, `bin/tests/test_colher_rc.sh:1354`, `bin/tests/test_colher_rc.sh:1365`, `bin/tests/test_colher_rc.sh:1371`

**Mutante 1.** Retira a recusa pelo gatilho. `lancado_legado_por_gatilho` detecta o GO pelo outro lançador. `bin/tests/test_colher_rc.sh:1354`

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -737,9 +737,6 @@
                     motivo = self._diagnostico(t.fim[0], t.motivo, t.reserva[2]) or f'executor encerrou com rc={t.fim[0]}'
                 self.devolvidos[obra] = rc, motivo
                 return None
-            if self._rel(rc) in self._gatilhos_legados:
-                self.devolvidos[obra] = rc, 'LANCADO legado sem FIM'
-                return None
             reserva = self._reservado(rc, lanca, foto, retry=recusa is not None)
             if self.trilha.incompleta or reserva or rc.parent.parent in self._reservas_abertas:
                 if not recusa and rc.parent.parent not in self._reservas_abertas and not (reserva and reserva.legado):
```

**Mutante 2.** Restaura o consumo legado pela hora. `lancado_legado_por_gatilho` acusa a ausência do recibo verde novo no juiz. `bin/tests/test_colher_rc.sh:1365`

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -793,7 +793,7 @@
         tentativas = self.trilha.tentativas.get((self._rel(rc), self._rel(lanca)), ())
         return (foto is not None and _zero(foto[2]) and float(foto[0] / 10**9) == mtime
                 and (self._lancamento(rc, lanca, plano_publicado[2], self._proximos[p][2], foto) is not None
-                     or any(t.legado and self._mesmo_recibo(t, foto) for t in tentativas)))
+                     or any(t.legado and t.lancado_em >= int(mtime) for t in tentativas)))
 
     def vai_consumir(self, caminho):
         """180 s a partir do plano na cabeca ou do recibo elegivel no elo."""
```

**Mutante 3.** Retira a exigência de identidade na baixa. `baixa_sem_inode` recebe rc 0 com a lease original ainda viva. `bin/tests/test_colher_rc.sh:1324`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -481,10 +481,6 @@
             if not tentativas or not tentativas[-1].aberta:
                 raise ValueError('par sem reserva aberta')
             t = tentativas[-1]
-            inode = t.reserva[3] if len(t.reserva) == 4 else ''
-            if (not re.fullmatch(r'(?:0|[1-9][0-9]{0,19}):[1-9][0-9]{0,19}', inode)
-                    or max(map(int, inode.split(':'))) >= 2**64):
-                raise ValueError('reserva sem dispositivo:inode valido')
             inicio, leitor, inicio_leitor = t.processos or ('?', '', '?')
             for pid, ini in ((t.pid, inicio), (leitor, inicio_leitor)):
                 if pid.isdigit() and int(pid) and _estado_pid(pid, ini, baixa=True) in ('vivo', 'incerto'):
@@ -499,7 +495,7 @@
                     if etapa.resolve() != etapa or not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
                         raise ValueError('lease da etapa viva ou incerta')
                     atual = _inode(os.fstat(lease))
-                if inode != atual and _flock_no_inode(inode):
+                if len(t.reserva) == 4 and t.reserva[3] != atual and _flock_no_inode(t.reserva[3]):
                     raise ValueError('lease do diretorio reservado ainda viva')
                 trilha.seek(0, os.SEEK_END)
                 detalhe = f'{t.pid or "0"} ? {time.time_ns()} - origem=manual justificativa={motivo.encode().hex()}'
```

## 17/12 14:52 · sessao eb4aa2c9f421 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: vincular o placar à cópia e à trilha da vaga | onde: bin/codex_runner_compara.py:604

**BLOQUEIO — 0.** Nos 40 casos cobertos, não encontrei caminho em que o comparador marque `IGUAL` apesar de uma diferença nas guardas 1 e 2. Ele confronta rc, saídas, marcador, chamadas ao executor, argv, timeout, afinidade e artefatos. O `124` é injetado pela fixture. O vencimento real do timeout fica [nao verificado]. (`bin/codex_runner_compara.py:85`, `bin/codex_runner_compara.py:506`, `bin/codex_runner_compara.py:515`, `bin/codex_runner_compara.py:529`, `x_4_matriz_e_red.txt:4`)

**Decisão 1 — os quatro itens foram cumpridos.**

| Item | Prova |
|---|---|
| Executor | Confere o caminho resolvido antes da primeira invocação e chama o falso pelo caminho absoluto. A sentinela fica ausente na cura e aparece no mutante com a mesma recusa. `bin/codex_runner_compara.py:275`, `bin/codex_runner_compara.py:979` |
| Fora do Git | Retorna rc 3 antes da fixture. A sonda registrou 47 `NAO EXECUTADO` na matriz inteira e dois na seleção de dois casos, com a pasta vazia nas duas provas. `bin/codex_runner_compara.py:572`, `bin/codex_runner_compara.py:588`, `x_4_matriz_e_red.txt:1` |
| RED do replay e do `LOGD` | Com fixtures completas e tetos próprios de 5 s e 15 s, as guardas recusam sem escrita nem registro de chamada. O mutante do replay grava a resposta e registra uma chamada. O de `LOGD` grava `limite.log`, registra uma chamada e retorna 75. `bin/codex_runner_compara.py:802`, `bin/codex_runner_compara.py:830`, `bin/codex_runner_compara.py:963`, `bin/codex_runner_compara.py:972`, `x_4_matriz_e_red.txt:2` |
| Tipo do artefato | `lstat` distingue ausência de diretório. O diretório indevido `exec.jsonl` deu `DIVERGENTE`, rc 2 e zero chamadas dos dois lados. `falha_abre_limite` exige o diretório plantado nos dois lados. `bin/codex_runner_compara.py:346`, `bin/codex_runner_compara.py:422`, `bin/codex_runner_compara.py:536`, `x_4_matriz_e_red.txt:17` |

- **Isolamento.** No caminho normal inspecionado, o wrapper encontra o replay no `PATH` da fixture e o runner recebe o falso por caminho conferido. A vaga e o `LOGD` derivam do repositório descartável. Os REDs de isolamento atravessam o limite do caso de propósito, para outro destino dentro da mesma pasta descartável. Não encontrei chamada ao CLI real, tomada de vaga viva ou escrita fora dessa pasta. (`bin/codex_runner_compara.py:214`, `bin/codex_runner_compara.py:242`, `bin/codex_runner_compara.py:329`, `bin/codex_runner_compara.py:874`, `bin/codex_runner_compara.py:1006`, `bin/codex_runner_compara.py:1013`, `bin/codex_runner.py:384`, `bin/codex_pergunta.sh:672`)
- **Placar.** Os sete casos marcados com `guarda` passam pelo wrapper, pulam o runner e entram em `NAO COBERTO`. O anexo registra 40 iguais, zero divergentes, sete não cobertos, zero não executados, 16 controles sem falha e 40 mutantes de runner mortos. (`bin/codex_runner_compara.py:102`, `bin/codex_runner_compara.py:495`, `bin/codex_runner_compara.py:543`, `bin/codex_runner_compara.py:610`, `x_4_matriz_e_red.txt:2`, `x_4_matriz_e_red.txt:19`)

**FILA — 1. Fechar a evidência da rodada.** O comparador imprime o caminho da fixture e filtra `vagas.log` por obra e PID. O extrato traz `+1` no RED e `+0` na matriz, sem as linhas `VAGA`. Caminho, autoria e par `abriu`/`fechou` da rodada [nao verificado]. A cópia está sem metadados Git e o blob lido começa com `096cbf8de1`, enquanto o índice do patch traz `96cbf8de1`. O vínculo do placar ao commit pedido [nao verificado]. (`bin/codex_runner_compara.py:477`, `bin/codex_runner_compara.py:604`, `x_4_matriz_e_red.txt:6`, `x_4_matriz_e_red.txt:16`, `x_1_diff.patch:2`)

**Próxima fatia — guarda 3, só em cópia.**

- **Guardas.** Montar o prompt no runner a partir da pergunta e dos caminhos resolvidos, preservar a ordem dos anexos, usar envelope falso, raspar com o leitor existente e reproduzir o corte de 300.000 bytes. Comparar os bytes no executor falso. (`bin/codex_pergunta.sh:125`, `bin/codex_pergunta.sh:162`, `bin/codex_pergunta.sh:873`, `bin/codex_pergunta.sh:888`, `bin/codex_runner_compara.py:497`)
- **CENSO FECHADO.** O envelope fornece a saída, o montador grava o bruto e o prompt, e `raspar_publico.py` lê a lista de nomes e o bruto e grava o raspado. O executor falso consome o prompt e registra stdin. O comparador lê esse registro. (`bin/codex_pergunta.sh:873`, `bin/codex_pergunta.sh:913`, `bin/raspar_publico.py:19`, `bin/raspar_publico.py:40`, `bin/codex_runner_compara.py:315`, `bin/codex_runner_compara.py:451`)
- **RED.** Trocar a ordem de dois anexos, pular a raspagem ou alterar um byte do corte deve mudar o stdin observado. Falha do envelope ou da raspagem deve dar rc 4 e zero chamadas. A troca do wrapper segue condicionada ao aval do Ronald. (`bin/codex_pergunta.sh:878`, `bin/codex_pergunta.sh:880`, `bin/codex_pergunta.sh:884`, `bin/codex_runner_compara.py:455`, `x_5_decisao_laco.md:3`)

## 17/12 14:51 · sessao 8dbb9c38882d · PORTA-DO-EXPORT-SEM-BECO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda somente leitura da competência 11 na sombra | onde: app/folha/porta_export.py:717

## 1. Entrada de obra

- **Já faz?** O código já identifica o dia de HE que exige decisão do admin. Hoje, com `he_pendente_trava_export` ligado, esse dia soma uma falha da empresa. `classificar_export` ainda pode devolver `entra` para essa pessoa, pois a cadeia de motivos termina em `nao_homologado`. O aval muda o ponto onde o efeito se aplica, da empresa para o colaborador. `app/folha/porta_export.py:205`, `app/folha/porta_export.py:717–727`, `app/folha/export.py:1093–1107`, `x_1_aval.txt:1`.
- **Quanto afeta?** A função real é `dias_acima_do_limite_sem_decisao(pendencias, limite, estados)`. Cada par devolvido conta um dia-colaborador. O número de IDs distintos dá os colaboradores. O aval menciona 18 dias da sonda das 14:36, mas o anexo fornecido traz apenas o aval. Quantidade medida de colaboradores, linhas por empresa, situação dos cadastros e efeito no TXT da 11 ficam **[nao verificado]**. A ENTRADA-DE-OBRA exige essa medida antes de concluir a abertura pelo critério de impacto. `app/folha/porta_export.py:205–242`, `CLAUDE.md:233–237`, `x_1_aval.txt:1`.
- **Cabe na origem?** Sim. O motivo entra em `classificar_export` e sua contribuição para `falhas_proprias` sai de `medir`. O cadastro pode alterar o alcance da regra, mas nenhum ajuste cadastral ou aviso produz hoje o resultado “reter esta pessoa e exportar as demais”. `app/folha/export.py:876–883`, `app/folha/views.py:185–190`, `app/folha/porta_export.py:723–727`, `app/docs/LEIS.md:59–61`, `x_1_aval.txt:1`.

O hash é o informado no pedido. A cópia disponível não tem metadados Git consultáveis. Correspondência com o hash e com a `main` **[nao verificado]**.

## 2. Os dois caminhos

| Caminho | Onde passa |
|---|---|
| **Do juiz ao TXT** | O POST `folha:gerar_txt` toma a trava de entrega, consulta `abrir_a_porta` e, se liberado, apura os fechamentos em leitura. Passa os objetos e os abertos gravados a `classificar_export`. Os mesmos itens alimentam o carimbo de aprovação e `montar_linhas_export`, que só monta para IDs `entra`, com fechamento em `STATUS_NO_TXT`. A view valida o layout, entrega os bytes e registra `ExportacaoDominio`. `app/folha/urls.py:21`, `app/folha/views.py:105–138`, `app/folha/views.py:181–225`, `app/folha/views.py:234–269`, `app/folha/export.py:799–856`. |
| **Da medição à recusa da empresa** | `medir` percorre os `entra`, lê o espelho e coleta `he_pendente` por ponta. Após o laço, lê o estado em lote e obtém `_he_trava_dias`. **A soma ocorre em `falhas_proprias`, nas linhas 723–727**, condicionada ao cadastro. `falhas` acrescenta `cartao_x_txt`. O selo chama `concluir`, que grava o carimbo da tentativa. `estado_da_porta` exige o carimbo de hoje, da empresa, competência e tentativa concluída. Valor positivo dá `DIVERGENTE`, e o POST recebe a recusa de `conferir`. `app/folha/porta_export.py:530–556`, `app/folha/porta_export.py:713–727`, `app/folha/porta_export.py:798–800`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220`, `app/folha/porta_export.py:1274–1318`, `app/folha/porta_export.py:1393–1471`, `app/folha/views.py:133–140`. |
| **Estado da decisão de HE** | `gestao_he.estado_por_dia` lê `DecisaoHE.objects.vigentes()` para o conjunto de IDs e as datas inclusivas. A chave é `(id, 'AAAA-MM-DD')`. A ausência de decisão vigente deixa a chave ausente, e tanto `autorizado` quanto `nao` retiram o dia do resultado do predicado. O estado gravado no retrato é a foto da lavratura. `app/ponto/services/gestao_he.py:69–107`, `app/ponto/models.py:1315–1320`, `app/folha/porta_export.py:225–242`. |

**Import e custo.** A dependência volta de `export.classificar_export` para `porta_export` se o juiz importar o predicado de HE. A volta existente está no import local de `classificar_export` dentro de `medir`. Mantenha essa fronteira local e chame as funções de coleta e predicado, sem chamar `medir` de dentro do juiz, o que voltaria ao classificador por execução. Um `espelho_do_colab` dentro do laço acrescenta uma apuração completa por candidato e o montador ainda consulta os estados uma vez por espelho com pontas. Na comparação da porta já há dois espelhos completos por colaborador. `app/folha/porta_export.py:2–12`, `app/folha/porta_export.py:155–242`, `app/folha/porta_export.py:389–395`, `app/folha/porta_export.py:530–537`, `app/ponto/services/espelho.py:943–957`, `app/ponto/services/espelho.py:1250–1319`.

**Lote.** Feche primeiro o universo pelos motivos atuais. Reaproveite os dias do espelho quando o ato já os tiver e passe a carga ao juiz. Colete as pontas uma vez por candidato quando precisar da leitura viva, faça **uma** chamada a `estado_por_dia(ids, ini, fim)` fora do laço e compartilhe o mapa com a montagem que já consulta estados. Passe o resultado por colaborador aos consumidores do mesmo ato, inclusive a `medir`, para a lista de HE sobreviver ao filtro `status != 'entra'`. A consulta de estados em lote já existe. Uma carga viva de espelhos para toda a empresa que elimine a apuração individual **[nao verificado]**. O retrato de HE serve às telas, mas sua defasagem torna insuficiente usá-lo sozinho no POST de geração. `app/folha/export.py:876–903`, `app/folha/porta_export.py:530–537`, `app/folha/porta_export.py:713–722`, `app/ponto/services/espelho.py:948–957`, `app/ponto/services/gestao_he.py:69–96`, `app/ponto/views.py:902–910`, `app/folha/views.py:181–187`.

## 3. Censo dos pontos de leitura e escrita

| Ponto | Escrita ou leitura |
|---|---|
| **Motivo do TXT e motivo de espelho** | `classificar_export` escreve `status`, `motivo` e `detalhe` do item. `motivos_retencao_celula` e `_dias_sem_decisao` produzem os motivos internos de célula. `recalcular_fechamento_mes` materializa `motivos_espelho` em `FechamentoMensal`. O motivo de HE pertence ao item do export. `app/folha/export.py:952–965`, `app/folha/export.py:980–1007`, `app/folha/export.py:1084–1107`, `app/folha/export.py:1311–1347`, `app/folha/export.py:1412–1454`, `app/ponto/services/fechamento.py:1313`, `app/ponto/services/fechamento.py:1412`. |
| **Tela da folha e PDF dos retidos** | `MOTIVO_RH`, `preview_exportacao`, `raiox_export`, `previa_proposta` e `retidos_pdf` leem o motivo. O agrupamento é aberto a chaves novas. A notificação do download seleciona só `furo_espelho`, e o PDF corta o detalhe em 220 caracteres. Ambos precisam levar os casos de HE completos pela representação de dias publicada pelo juiz. `app/folha/views.py:15–24`, `app/folha/views.py:226–229`, `app/folha/views.py:271–274`, `app/folha/views.py:318–398`, `app/folha/views.py:577–604`, `app/folha/views.py:721–798`, `app/folha/views.py:845–846`, `app/folha/previa.py:40–44`, `app/folha/previa.py:100`, `app/folha/retidos_pdf.py:30–42`, `app/folha/retidos_pdf.py:90–95`. |
| **Portas de retenção** | `PORTAS_POR_MOTIVO`, `telas_da_retencao`, `publicacao_da_retencao`, `link_da_publicacao` e `portas_da_retencao` transportam motivo e destino. `tarefa_do_dia.publicacao_do_bloqueio` lê o motivo e o dono para publicar a ação agregada. A HE precisa publicar o endereço focado por dia. A publicação agregada atual carrega o ID da empresa ou da pessoa. `app/folha/portas_retencao.py:39–76`, `app/folha/portas_retencao.py:287–311`, `app/folha/portas_retencao.py:317–360`, `app/chamados/services/tarefa_do_dia.py:1217–1232`. |
| **`fora_da_folha`** | `dias_que_seguram` agrupa qualquer motivo, mas abre a leitura diária apenas para `furo_espelho`. `quantidade_dias_retidos` lê dias do furo ou da lista de férias. `fora_da_folha` publica os dias e ações, e `o_que_segura` lê o item e produz a lista individual. A HE precisa entrar com os dias já julgados e a própria porta de decisão. `app/folha/fora_da_folha.py:147–187`, `app/folha/fora_da_folha.py:217–258`, `app/folha/fora_da_folha.py:308–343`. |
| **Retrato** | `montar_linhas` lê a lista uma vez e projeta motivo, fio, tipo, saldo, datas e ações. `_fio_cru` já atribui `admin` a bloqueio fora do furo e da rescisão. `TIPO_POR_MOTIVO` é exaustivo e o rótulo vem de `MOTIVO_RH`. `lavrar_retrato_folha --apply` escreve `RetratoFolha.linhas`. Lista, drawer, Raio-X e PDFs leem a projeção. `app/folha/retrato_folha.py:78–111`, `app/folha/retrato_folha.py:247–265`, `app/folha/retrato_folha.py:388–430`, `app/folha/retrato_folha.py:1068–1118`, `app/folha/retrato_folha.py:1214–1265`, `app/folha/management/commands/lavrar_retrato_folha.py:69–78`, `app/folha/views_retrato.py:194`, `app/folha/views_retrato.py:292`, `app/folha/views_retrato.py:446`, `app/folha/views_retrato.py:535`. |
| **Fechamento e relatórios** | A lista do fechamento traduz motivos em `_MOTIVO_NA_TELA`. Um código novo hoje cairia na pílula de furo, embora `motivo_juiz` preserve o valor original. O ranking e seu PDF leem o motivo na coluna Folha. `views_pend` tem uma lista própria de **cadastro**, e HE pertence à decisão do admin. Validação do PDF, comparadores cartão × TXT e PDF × espelho, e `dias_em_aberto` leem a elegibilidade. Os botões de aprovação leem `travas_aprovacao`. `app/ponto/services/fechamento_lista.py:22–41`, `app/ponto/services/fechamento_lista.py:70–76`, `app/templates/ponto/_fech_linha.html:15–20`, `app/relatorios/views.py:1719–1741`, `app/templates/relatorios/ranking_furos.html:78`, `app/relatorios/views_pend.py:48–66`, `app/folha/validacao_pdf.py:61–66`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:53`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58`, `app/ponto/services/dias_em_aberto.py:107`, `app/ponto/views.py:1313–1320`, `app/ponto/views.py:1431–1434`, `app/ponto/views.py:1529–1530`. |
| **Vigias, carimbos e ESTADO** | `vigia_txt` lê `status` e `motivo` para explicar diferenças. `vigia_pausa` lê a retenção de célula. `vigia_retido_calado` lê o retrato e o dono. `vigia_fio.censo_alcance` lê dias e `desligados_retidos`, hoje restrito a `furo_espelho`, e `vigiar_fio_morto` carimba. O ESTADO lê esse carimbo pelo `fio_estado` e as recusas da empresa por `recusa_estado`. Assim, a HE precisa aparecer com ação publicada no retrato, e uma retenção individual de HE deixa de gerar recusa crítica da empresa. `app/folha/services/vigia_txt.py:101–116`, `app/folha/services/vigia_txt.py:231–232`, `app/folha/services/vigia_pausa.py:48`, `app/folha/vigia_retido_calado.py:53–88`, `app/chamados/services/vigia_fio.py:584–587`, `app/chamados/management/commands/vigiar_fio_morto.py:303`, `bin/gerar_estado.py:237–256`, `bin/fio_estado.py:190–193`, `bin/recusa_estado.py:59–75`, `app/folha/porta_export.py:1110–1121`. |
| **Demais consumidores do veredito** | Prontidão e mensageria agrupam motivos dinamicamente. Simulação e comandos de diagnóstico leem o veredito ou montam o TXT pela mesma autoridade. São pontos para conferir efeito de universo e custo. `app/inteligencia/calculadores.py:208–232`, `app/inteligencia/calculadores.py:269–294`, `app/api/views_mensageria.py:257–301`, `app/folha/management/commands/simular_folha.py:133–146`, `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/ponto/management/commands/e6_oraculo.py:309`, `app/ponto/management/commands/folga_que_sumiu.py:82`, `app/ponto/management/commands/celula_veredito_velho.py:103`, `app/ponto/management/commands/diff_reclassificar_partido.py:177`, `app/ponto/management/commands/desvio_o68b.py:191`, `app/ponto/management/commands/aplicar_09_corte_b.py:211`. |
| **Testes que fecham o vocabulário** | A partição de motivos e aptos e o texto para motivo novo estão em `test_classificar_export`. A cadeia está em `test_contrato_export_um_juiz`. `MotivoExaustivoTest` cruza as atribuições do juiz com o mapa do retrato. Há selos de rótulos/destinos, tique do fechamento e mapa de motivos diários de célula. Os selos B1/O214 cobrem o cadastro e o predicado e precisam passar a distinguir retenção da pessoa de falha da empresa. `app/folha/tests/test_classificar_export.py:101–125`, `app/folha/tests/test_contrato_export_um_juiz.py:194`, `app/folha/tests/test_retrato_folha_quadros.py:256–332`, `app/folha/tests/test_codigo_dominio_invalido.py:163–200`, `app/folha/tests/test_retrato_destinos_no_core.py:145`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:314`, `app/folha/tests/test_retrato_por_que_por_dia.py:1086–1110`, `app/ponto/tests/test_fech_tique_pelo_juiz.py:51`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:24–44`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:90–97`, `app/folha/tests/test_o214_item3_trava_export.py:56–138`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:103–124`. |

**Censo exato das chaves HE.**

- **`he_pendente` no retorno da porta.** `medir` escreve a lista bruta e a usa para formar `he_pendente_trava_dias`. `lavrar` copia as duas listas e `he_pendente_trava` ao carimbo. `conferir` cruza as listas para a antiga recusa. O selo agregado lê as chaves, conta o comprimento das listas e exibe seus rótulos. O ESTADO da porta lê o valor do carimbo e a recusa crítica. `app/folha/porta_export.py:556`, `app/folha/porta_export.py:717–727`, `app/folha/porta_export.py:781–788`, `app/folha/porta_export.py:838–843`, `app/folha/porta_export.py:894–907`, `app/folha/porta_export.py:1424–1431`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:124–125`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:238–257`, `bin/recusa_estado.py:59–75`.
- **`he_pendente` como chave do retrato de HE.** O lavrador e a relavra escrevem pelo serviço `he_pendente_lavrado`. Leem o retrato a Gestão de HE, seu PDF e seus lotes, a Central de Relatórios e o vigia `recusar_ponta_pequena`. O placar consulta `fotos_paradas`. `app/ponto/services/he_pendente_lavrado.py:27`, `app/ponto/services/he_pendente_lavrado.py:236–257`, `app/ponto/services/he_pendente_lavrado.py:285–317`, `app/ponto/management/commands/lavrar_he_pendente.py:29`, `app/ponto/views.py:810`, `app/ponto/views.py:943`, `app/ponto/services/gestao_he.py:426–429`, `app/ponto/services/gestao_he.py:483–492`, `app/relatorios/views.py:43–50`, `app/ponto/management/commands/recusar_ponta_pequena.py:42–75`, `bin/placar_code.sh:188–191`.
- **`he_pendente_trava_export`.** Os dois usos de negócio na cópia estão em `medir`, na soma e no booleano publicado. O inventário cadastral descreve esse consumo. O modelo e a migração declaram o default, e o `EmpresaAdmin` oferece a edição genérica. B1, O214 e o teste do selo referenciam o contrato. `app/folha/porta_export.py:727`, `app/folha/porta_export.py:788`, `app/core/configuracao_efeito.py:234–235`, `app/colaboradores/models.py:108–115`, `app/colaboradores/migrations/0053_empresa_he_pendente_trava_export.py:15–16`, `app/colaboradores/admin.py:7–19`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:24`, `app/folha/tests/test_o214_item3_trava_export.py:4`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:124`.

## 4. Leis, cadastro e contrato de entrada

- **L-097 e O214.** Preserve a janela, a vigência, o tratamento de feriado e a leitura das decisões que a regra já aplica. O O214 separa dia pequeno do dia do admin com `minutos_do_dia > limite`, incluindo o limite zero. O aval transcrito emenda o efeito do item 2 da L-097 sobre o export. `app/docs/LEIS.md:117`, `app/docs/BACKLOG.md:1330`, `app/ponto/portas/he.py:297–313`, `x_1_aval.txt:1`.
- **Destino do cadastro.** **Fica.** B1 manda o portão nascer desligado por cadastro. O214 item 3 mantém o cadastro e delimita quais dias podem produzir o efeito. O aval emenda o alcance desse efeito. Ligado, a pendência retém a pessoa até decisão. Desligado, segue medida e a pessoa permanece elegível por HE. A L-006 exige que o cadastro tenha leitor. Atualize a descrição do campo e do inventário para esse sentido. `app/docs/PROMPTS.md:300`, `app/docs/BACKLOG.md:1330`, `app/docs/LEIS.md:64`, `app/colaboradores/models.py:108–115`, `app/core/configuracao_efeito.py:234–235`, `x_1_aval.txt:1`.
- **Dono e exclusões.** A decisão é do admin pela L-099 e pelo aval. A `LEI-DESLIGADO-NAO-TRAVA` exclui o desligado da retenção por dia, usando `esta_desligado`; a saída pelo módulo de rescisão continua regida pela data de demissão e pela janela. Na competência entregue, o novo crivo de HE fica fora do caminho do acervo. O K6 identifica a entrega pela existência de TXT vigente. `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:740`, `app/colaboradores/services/desligamento.py:26–44`, `app/folha/export.py:54–62`, `app/folha/export.py:975–985`, `app/folha/export.py:668–707`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160–161`, `x_1_aval.txt:1`.
- **Fonte, unidade, universo e chave.** Comece pelos colaboradores que passariam pelos motivos existentes da empresa e competência. Use `dia['he_fora_da_janela']` do espelho e as datas legíveis dentro de `janela_fechamento`, inclusive ambas as bordas. O total em **minutos inteiros** vem de `minutos_fora_do_dia`, somando as pontas. Exclua dia sem ponta, fora da janela ou sem data legível, dia até o limite, decisão vigente e desligado. A janela desativada, ou ainda fora da vigência, deixa a coleção vazia no montador. A chave é `(colaborador_id, dia ISO)`, dentro do recorte empresa/competência. `app/folha/porta_export.py:178–242`, `app/folha/porta_export.py:530–556`, `app/ponto/janelas.py:66–69`, `app/ponto/services/he_pendente_lavrado.py:58–71`, `app/ponto/services/espelho.py:736–768`, `app/ponto/services/espelho.py:810`, `app/docs/BACKLOG.md:740`.
- **Mensagem.** Nome completo de `item['nome'] = colab.nome`, dia da chave devolvida pelo predicado e minutos de `minutos_do_dia` da coleta. Use o endereço já emitido no espelho, `/ponto/gestao-he/?empresa=<id>&mes=<competência>&ano=<ano>&colab=<id>&dia=AAAA-MM-DD#foco-he`. `colab` aceita dígitos e recorta a lista. `dia` depende de `colab` e dá foco à célula. O mês e o ano são os da competência do dia, pelo fim da janela. A abertura exige `ver_folha` ou `autorizar_he`, e a ação de decisão exige `autorizar_he`. `app/folha/export.py:952–955`, `app/folha/porta_export.py:196–201`, `app/config/urls.py:29`, `app/ponto/urls.py:17`, `app/ponto/views.py:172–184`, `app/ponto/views.py:919–963`, `app/ponto/views.py:984`, `app/templates/ponto/gestao_he.html:261–263`.

## 5. Matriz de RED pela porta real

Use o POST `folha:gerar_txt`, o bloco `folha:estado_da_porta` e o preview da mesma empresa e competência. Prepare a medição pela porta e use a porta real de HE para os atos de decisão. Os casos de `sim`, `nao` e limite também são controles do predicado que já existe. `app/folha/urls.py:21–26`, `app/folha/tests/test_porta_sem_beco.py:58–69`, `app/folha/tests/test_porta_sem_beco.py:385–402`, `app/ponto/views.py:507–548`, `app/folha/tests/test_o214_item3_trava_export.py:56–126`.

| Caso | Asserção na porta |
|---|---|
| Um pendente e outros elegíveis | Com cadastro ligado e as demais conferências verdes, a porta libera. O TXT contém os demais, e o motivo próprio traz nome completo, dia, minutos e link da pessoa retida. A HE soma zero em `falhas_proprias`. `app/folha/porta_export.py:723–727`, `app/folha/views.py:234–241`, `x_1_aval.txt:1`. |
| Decidido **sim** | Autorize pelo ato de HE. Na próxima geração elegível, a pessoa volta pelo mesmo juiz e o dia some da retenção. `app/ponto/views.py:507–548`, `app/ponto/portas/he.py:214–251`, `app/folha/porta_export.py:232–242`, `x_1_aval.txt:1`. |
| Decidido **não** | Registre ciência pela porta. A pessoa volta à elegibilidade pelo mesmo juiz, e a recusa fica registrada como decisão. `app/ponto/views.py:554–573`, `app/ponto/portas/he.py:214–228`, `app/folha/porta_export.py:225–242`, `x_1_aval.txt:1`. |
| Até o limite | Teste 14 e 15 min com limite 15. A HE não retém a pessoa, mesmo antes da recusa automática. `app/ponto/portas/he.py:297–313`, `app/docs/BACKLOG.md:1330`. |
| Duas pontas no dia | Com 8 + 8 min e limite 15, a lista mostra um dia com 16 min, uma pessoa retida e zero falha empresarial de HE. `app/ponto/services/he_pendente_lavrado.py:58–71`, `app/folha/porta_export.py:232–242`, `x_1_aval.txt:1`. |
| Janela

[truncado em 20000 de 31960 caracteres]

## 17/12 14:50 · sessao efaf12ce822b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: receber a medição da competência 11 na sombra | onde: app/docs/BACKLOG.md:2900

O aval `REAPONTA-SEM-PAR-1712-1435` liberou a obra da dependência da PAR e manteve a medição do item 2 como condição para o construtor começar. A cópia registra a medição em andamento. Resultado da competência 11 [nao verificado]. [x_4_aval.txt:1] [app/docs/RELATO.md:13682]

O controle `540/0/540` também está [nao verificado]. Ele exige a porta real com banco de teste, e esta volta veda acesso a banco. Nenhum arquivo foi alterado, nenhuma linha do motor foi tocada e a cura, o RED e os mutantes ficam pendentes. [x_1_escopo.md:1] [app/docs/PROMPTS.md:3916] [nao verificado]

LEI-AKITA padrao=Single Writer Principle. Uma função apura o intervalo do dia e publica o déficit inteiro no período após o último vão reconhecido. [app/docs/LEIS.md:154]

## 17/12 14:49 · sessao 8017cefb00fd · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: app/folha/fora_da_folha.py:266

A lavra lê a tranca do dia na carga `_cg` já aberta para os retidos. O leitor consulta `_trancado` em memória e levanta `ValueError` para um par fora da carga. Dia trancado e competência entregue seguem sem orientação gravada. [Lavra](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/fora_da_folha.py:224) · [Carga](/home/ronald/wt-codex-bo-deise-destrava-144417/app/chamados/services/tarefa_do_dia.py:708) · [Casos da lavra](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:302)

- **RED na cópia inicial.** O teste novo encontrou `AttributeError` pela ausência de `dia_trancado`. No selo L-129, dois casos falharam pelo import direto e o caso que verifica o uso da carga e da porta passou. [Teste novo](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:313) · [Selo L-129](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79) [nao verificado]
- **Execução local.** Passaram os 16 testes do BO, os 39 casos de E3 e OS6 e os três casos do selo L-129. Executei o selo com `unittest.TestCase` como dublê de `django.test.SimpleTestCase`. Suíte integral com Django [nao verificado]. [BO](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:81) · [E3](/home/ronald/wt-codex-bo-deise-destrava-144417/app/chamados/tests/test_e3_r3_c6_sem_banco.py:61) · [OS6](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_os6_botao_do_dia_c2.py:240) · [Selo L-129](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:77) [nao verificado]

### Diff da cura

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -704,6 +704,13 @@
             if (cid, dia) not in self._inst:
                 self._inst[(cid, dia)] = instancias_do_turno(self.grade(cid)[0].get(dia), self._marcos_do_dia(cid, dia))
             return self._inst[(cid, dia)]
+
+        def dia_trancado(self, colab, dia):
+            """Devolve a tranca lida no lote para este colaborador e dia."""
+            cid = getattr(colab, 'pk', colab)
+            if cid not in self._cadastro or not (self.ini <= dia <= self.fim):
+                raise ValueError('CargaDaTarefa: tranca do colaborador %s no dia %s fora da carga' % (cid, dia))
+            return (cid, dia) in self._trancado
 
         def tarefa(self, colab, dia):
             """LU-03: memo da janela por colaborador; zero ou uma chamada plural ao calendario.
diff --git a/app/folha/fora_da_folha.py b/app/folha/fora_da_folha.py
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -217,20 +217,16 @@
     _u = dias_que_seguram(empresa, mes, ano, hoje=timezone.localdate(agora))
     itens, _entram, _fora_motivo, _ids_furo = _u['itens'], _u['entram'], _u['fora_por_motivo'], _u['furo']
     _colabs, _por_colab = _u['colabs'], _u['dias']
-    donos_folga, trancados = {}, set()
+    donos_folga = {}
     if com_motivos_por_dia:
         from escala.services.cadastro_realidade import folgas_indefinidas_do_mes
 
         donos_folga = folgas_indefinidas_do_mes(_colabs, _por_colab)
         if donos_folga:
-            from chamados.juizes import dias_trancados
             from folha.export import competencia_entregue
 
             if competencia_entregue(empresa.pk, mes, ano):
                 donos_folga = {}
-            else:
-                pares = [(_colabs[cid], dia) for cid, dias in donos_folga.items() for dia in dias]
-                trancados = {(c.pk, dia) for (c, dia), trancado in zip(pares, dias_trancados(pares)) if trancado}
     turnos_ferias = {}
     if com_itens and com_motivos_por_dia:
         turnos_ferias = {it['colaborador_id']: it['dias_do_turno_ferias_com_batida']
@@ -267,7 +263,7 @@
             _datas.append(_data)
             dono_folga = donos_folga.get(cid, {}).get(d['data'])
             if com_motivos_por_dia:
-                if dono_folga is not None and (cid, d['data']) not in trancados:
+                if dono_folga is not None and not _cg.dia_trancado(c, d['data']):
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
diff --git a/app/folha/tests/test_bo_deise_destrava.py b/app/folha/tests/test_bo_deise_destrava.py
--- a/app/folha/tests/test_bo_deise_destrava.py
+++ b/app/folha/tests/test_bo_deise_destrava.py
@@ -150,6 +150,7 @@
                 return tarefa_do_dia(c, dia)
 
             carga.return_value.tarefa = tarefa
+            carga.return_value.dia_trancado = lambda c, dia: dia in trancadas
             tem_acao = funcao('colaboradores/mixins.py', 'tem_acao')
             relogio = N(now=lambda: AGORA, localtime=lambda a: a, localdate=lambda a: a.date())
             consulta = Mock()
@@ -229,8 +230,6 @@
 
             with patch.dict(sys.modules, mods), \
                     patch.object(sys.modules['chamados.juizes'], 'ausencia_parcial_cobra_o_resto', create=True), \
-                    patch.object(sys.modules['chamados.juizes'], 'dias_trancados',
-                                 lambda pares: [dia in trancadas for _, dia in pares], create=True), \
                     patch.object(folha, 'dias_que_seguram', return_value=universo), \
                     patch.object(rf, '_causas_gravadas', return_value={}), \
                     patch.object(rf, '_informativo_rescisao', return_value={}):
@@ -311,6 +310,38 @@
             registro, = c.lavrar()['tarefas_retencao']
         self.assertNotIn('folga_do_mes', registro)
 
+    def test_tranca_da_carga_recusa_par_nao_lido(self):
+        class Janela:
+            def __init__(self, colaboradores, ini, fim):
+                self.ini, self.fim = ini, fim
+                self._colabs = {c.pk: c for c in colaboradores}
+
+        colab, sem_cadastro = N(pk=71), N(pk=72)
+        colaboradores = Mock()
+        colaboradores.select_related.return_value.in_bulk.return_value = {colab.pk: colab}
+        perguntas = Mock()
+        consulta = perguntas.filter.return_value.select_related.return_value.prefetch_related.return_value
+        consulta.order_by.return_value = []
+        juiz = Mock(return_value=[True, False])
+        tarefa = em_memoria('tarefa', 'chamados/services/tarefa_do_dia.py')
+        fatos = dict.fromkeys(('dec', 'retratada_depois', 'passivo', 'leituras', 'lavra', 'efeitos', 'fila'))
+        mods = {
+            'ponto.turnos': modulo('ponto.turnos', CargaDaJanela=Janela),
+            'django.db.models': modulo('django.db.models', Prefetch=Mock()),
+            'chamados.models': modulo('chamados.models', PerguntaDisputa=N(objects=perguntas),
+                                      DecisaoPergunta=N(objects=Mock())),
+            'colaboradores.models': modulo('colaboradores.models', Colaborador=N(objects=colaboradores)),
+            'chamados.juizes': modulo('chamados.juizes', dias_trancados=juiz),
+        }
+        with patch.dict(sys.modules, mods), patch.object(tarefa, '_fatos_das_perguntas', return_value=fatos):
+            carga = tarefa.carga_da_tarefa([colab, sem_cadastro], FOLGA, PARCIAL, AGORA)
+            for pessoa, dia in ((colab, FOLGA - dt.timedelta(days=1)), (colab, RESPOSTA), (sem_cadastro, FOLGA)):
+                with self.subTest(colab=pessoa.pk, dia=dia), self.assertRaises(ValueError):
+                    carga.dia_trancado(pessoa, dia)
+            self.assertIs(carga.dia_trancado(colab, FOLGA), True)
+            self.assertIs(carga.dia_trancado(colab, PARCIAL), False)
+        juiz.assert_called_once_with([(colab, FOLGA), (colab, PARCIAL)])
+
     def test_trancada_depois_da_lavra_perde_o_botao(self):
         with self.cena(FOLGA) as c:
             c.lavrar()
```

### Mutante A — gravar a orientação ignorando a tranca

`test_trancada_na_lavra_nao_ganha_orientacao` falhou porque `folga_do_mes` apareceu no registro do dia trancado. [Asserção](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:306)

```diff
diff --git a/app/folha/fora_da_folha.py b/app/folha/fora_da_folha.py
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -263,7 +263,7 @@
             _datas.append(_data)
             dono_folga = donos_folga.get(cid, {}).get(d['data'])
             if com_motivos_por_dia:
-                if dono_folga is not None and not _cg.dia_trancado(c, d['data']):
+                if dono_folga is not None:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
```

### Mutante B — tratar par não lido como livre

`test_tranca_da_carga_recusa_par_nao_lido` falhou nos três subcasos pela ausência de `ValueError`: antes da janela, depois da janela e colaborador sem cadastro na carga. [Asserção](/home/ronald/wt-codex-bo-deise-destrava-144417/app/folha/tests/test_bo_deise_destrava.py:338)

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -708,8 +708,6 @@
         def dia_trancado(self, colab, dia):
             """Devolve a tranca lida no lote para este colaborador e dia."""
             cid = getattr(colab, 'pk', colab)
-            if cid not in self._cadastro or not (self.ini <= dia <= self.fim):
-                raise ValueError('CargaDaTarefa: tranca do colaborador %s no dia %s fora da carga' % (cid, dia))
             return (cid, dia) in self._trancado
 
         def tarefa(self, colab, dia):
```

## 17/12 14:49 · sessao 4b565b792056 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os REDs e a suíte com Django | onde: app/ponto/services/esmeril_espelho.py:190

Os dez testes do arquivo passaram em memória, com a infraestrutura Django simulada e o motor, a composição e a regra de folgas da cópia. Na base e nos mutantes, os casos falharam pelos motivos abaixo. A suíte com Django real e a certificação por Code e Opus ficam [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:214`

- **A.** A base e M1 apuraram 120 minutos pelo vínculo desativado citado apenas no pad. A correção devolveu zero períodos. `app/ponto/tests/test_esmeril_regua_por_dia.py:223`
- **B.** A base e M2 classificaram 03, 05 e 07/12 como folga trabalhada. A correção classificou os três dias como trabalho, conforme a consulta sob demanda usada pela folha. `app/ponto/tests/test_esmeril_regua_por_dia.py:237` e `app/ponto/services/fechamento.py:944`
- **C.** A base e M3 engoliram as duas exceções de carga. A correção propagou ambas. A exceção no motor suprimiu A1 e A6 e preservou A5. `app/ponto/tests/test_esmeril_regua_por_dia.py:259`

## Diff da cópia

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
index 65436e2f8..85c5d344a 100644
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -184,8 +184,9 @@ def assinaturas_do_colab(c, ini, fim, so_escala=False, medida=None):
     from core.regua_cct import get_motor_cct
-    from escala.alimentacao import escalas_do_periodo, folgas_do_periodo
+    from escala.alimentacao import escalas_do_periodo
+    from ponto.calculador.nucleo import exige_memos
+    from ponto.services.fechamento import apurar_por_fatia
     from ponto.turnos import batidas_apuraveis, dias_com_ausencia_inteira_do_periodo
 
-    escalas = sorted(escalas_do_periodo(
-        c.pk, pad_ini, pad_fim, mais={cel.escala_geradora_id for cel in celulas_da_geometria.values()}),
-        key=lambda esc: esc.data_inicio)
+    geradoras = {cel.escala_geradora_id for cel in celulas.values() if cel.escala_geradora_id}
+    escalas = sorted(escalas_do_periodo(c.pk, ini, fim, mais=geradoras), key=lambda esc: esc.data_inicio)
     if escalas:
@@ -195,25 +196,20 @@ def assinaturas_do_colab(c, ini, fim, so_escala=False, medida=None):
             timezone.make_aware(datetime.datetime.combine(pad_fim, datetime.time.max))))
+        feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim, celulas=celulas_da_geometria)
+        ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
+
+        def montar_motor(esc, fatia_ini, _fatia_fim):
+            motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
+            exige_memos(motor)
+            motor.celulas_alimentadas = celulas_da_geometria
+            motor.dias_com_ausencia_inteira = ausencias_inteiras
+            return motor
+
         try:
-            from ponto.calculador.nucleo import exige_memos
-            from ponto.services.fechamento import apurar_por_fatia
-
-            feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim,
-                                         vinculos=escalas, celulas=celulas_da_geometria)
-            folgas = folgas_do_periodo([esc.pk for esc in escalas], pad_ini, pad_fim)
-            ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
-
-            def montar_motor(esc, fatia_ini, _fatia_fim):
-                motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
-                exige_memos(motor)
-                motor.celulas_alimentadas = celulas_da_geometria
-                motor.folgas_alimentadas = folgas
-                motor.dias_com_ausencia_inteira = ausencias_inteiras
-                return motor
-
-            r = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
-                                celulas_da_geometria=celulas_da_geometria).resultado
+            apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
+                                       celulas_da_geometria=celulas_da_geometria,
+                                       carregar_bordas_da_geometria=True)
         except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
-            r = None
-        if r is not None:
-            sig.update(_sinais_do_motor(r.periodos))
+            pass
+        else:
+            sig.update(_sinais_do_motor(apuracao.resultado.periodos))
     rep10 = collections.defaultdict(set)
diff --git a/app/ponto/tests/test_esmeril_regua_por_dia.py b/app/ponto/tests/test_esmeril_regua_por_dia.py
index 81b8a4448..e8d8b5cc7 100644
--- a/app/ponto/tests/test_esmeril_regua_por_dia.py
+++ b/app/ponto/tests/test_esmeril_regua_por_dia.py
@@ -35,2 +35,4 @@ class ReguaPorDiaTest(TestCase):
         self.cct = []
+        self.folgas = {}
+        self.enterContext(mock.patch('escala.models.FolgaDia.objects.filter', side_effect=self.consultar_folgas))
 
@@ -60,6 +62,6 @@ class ReguaPorDiaTest(TestCase):
         self.celulas[dia(n)] = SimpleNamespace(data=dia(n), colaborador_id=self.colab.pk, trabalha=True,
-                                               escala_geradora_id=ec.pk, escala_geradora=ec,
+                                               escala_geradora_id=ec.pk if ec is not None else None, escala_geradora=ec,
                                                ausencia_id=None, dna=None, ata=None)
 
-    def retrato(self, fim, **kw):
+    def retrato(self, fim, *, ini=INI, erro_feriados=None, erro_ausencias=None, **kw):
         from escala.alimentacao import vinculo_cobre_a_data
@@ -95,3 +97,2 @@ class ReguaPorDiaTest(TestCase):
             mock.patch('escala.alimentacao.escalas_do_periodo_por_colab', side_effect=carregar_vinculos),
-            mock.patch('escala.alimentacao.folgas_do_periodo', return_value={}),
             mock.patch('escala.models.CelulaDia.objects.filter') as celulas,
@@ -101,5 +102,6 @@ class ReguaPorDiaTest(TestCase):
             mock.patch('ponto.turnos.batidas_apuraveis', side_effect=carregar_batidas),
-            mock.patch('ponto.turnos.dias_com_ausencia_inteira_do_periodo', return_value={}),
+            mock.patch('ponto.turnos.dias_com_ausencia_inteira_do_periodo', return_value={},
+                       side_effect=erro_ausencias),
             mock.patch('ponto.turnos.ausencias_do_periodo', return_value=[]),
-            mock.patch('core.feriados._qs', return_value=[]),
+            mock.patch('core.feriados._qs', return_value=[], side_effect=erro_feriados),
             mock.patch('core.regua_cct.get_motor_cct', side_effect=montar),
@@ -110,3 +112,26 @@ class ReguaPorDiaTest(TestCase):
             colabs.return_value.first.return_value = self.colab
-            return assinaturas_do_colab(self.colab, INI, dia(fim), **kw)
+            colabs.return_value.select_related.return_value.first.return_value = self.colab
+            return assinaturas_do_colab(self.colab, ini, dia(fim), **kw)
+
+    def consultar_folgas(self, *, escala_colaborador=None, escala_colaborador_id__in=(), **filtros):
+        # Simula as linhas e o alcance da consulta, sem decidir se o dia e de trabalho.
+        ids = (escala_colaborador.pk,) if escala_colaborador is not None else escala_colaborador_id__in
+        linhas = [(pk, d) for pk in ids for d in self.folgas.get(pk, ())
+                  if filtros.get('data__gte', date.min) <= d <= filtros.get('data__lte', date.max)
+                  and d > filtros.get('data__gt', date.min)
+                  and d == filtros.get('data', d)
+                  and d.month == filtros.get('data__month', d.month)
+                  and d.year == filtros.get('data__year', d.year)]
+        consulta = mock.Mock()
+        consulta.exists.return_value = bool(linhas)
+        consulta.values_list.return_value = linhas
+
+        def ordenar(campo):
+            ordenadas = sorted((d for _, d in linhas), reverse=campo == '-data')
+            ordenada = mock.Mock()
+            ordenada.values_list.return_value.first.return_value = next(iter(ordenadas), None)
+            return ordenada
+
+        consulta.order_by.side_effect = ordenar
+        return consulta
 
@@ -188,2 +213,57 @@ class ReguaPorDiaTest(TestCase):
 
+    def test_geradora_apenas_no_pad_nao_apura_batidas_da_janela(self):
+        desativado = self.vinculo(tipo(), -2)
+        desativado.ativa = False
+        self.celula(-1, desativado)
+        self.celula(0, None)
+        self.marcar(0, '08:00', '10:00')
+
+        self.retrato(0)
+
+        self.assertEqual([], self.periodos())
+
+    def test_folga_mais_proxima_fora_do_pad_classifica_como_na_folha(self):
+        from escala.models import EscalaColaborador, TipoEscala
+
+        te = TipoEscala(**vars(tipo()))
+        ec = EscalaColaborador(pk=1, colaborador_id=self.colab.pk, tipo_escala=te, data_inicio=dia(0), ativa=True)
+        self.vinculos.append(ec)
+        self.folgas[ec.pk] = [date(2026, 11, 30), date(2026, 12, 29)]
+        self.celula(25, ec)  # 04/12. Os tres dias com batidas estao sem celula.
+        dias = [dia(n) for n in (24, 26, 28)]
+        for n in (24, 26, 28):
+            self.marcar(n, '08:00', '17:30')
+
+        # A folha pergunta ao mesmo vinculo sem alimentar um mapa de folgas.
+        esperado = {d: ec.eh_dia_trabalho(d, celulas={}) for d in dias}
+        self.retrato(28, ini=date(2026, 12, 3))
+
+        apurado = {}
+        for _, resultado in self.apuracoes:
+            apurado.update((resultado.dia_da_jornada[id(p)], True) for p in resultado.periodos)
+            apurado.update((resultado.dia_da_jornada[id(p)], False) for p in resultado.periodos_ft)
+        self.assertEqual(esperado, apurado)
+
+    def test_erros_de_carga_propagam_e_erro_do_motor_so_tira_a1_a6(self):
+        from ponto.motor_calculo_v2 import Motor12x36ComEscala
+
+        ec = self.vinculo(tipo(), 0)
+        self.celula(0, ec)
+        self.celulas[dia(0)].ata = {'orfas': ['06:00', '06:05', '06:10']}
+        for n in (0, 1, 2):
+            self.marcar(n, '08:00', '13:40')
+        for n in (3, 4, 5):
+            self.marcar(n, '08:00', '17:30')
+
+        normal = self.retrato(5)
+        self.assertEqual({'A1', 'A5', 'A6'}, set(normal))
+        with mock.patch.object(Motor12x36ComEscala, 'calcular_mes', side_effect=RuntimeError('motor')) as motor:
+            sem_motor = self.retrato(5)
+        motor.assert_called_once()
+        self.assertEqual({'A5': normal['A5']}, sem_motor)
+
+        for carga in ('feriados', 'ausencias'):
+            with self.subTest(carga=carga), self.assertRaisesRegex(RuntimeError, carga):
+                self.retrato(5, **{f'erro_{carga}': RuntimeError(carga)})
+
     def test_vinculo_unico_mantem_a6_e_os_480_minutos_do_turno_com_pausa(self):
```

## Mutantes

Cada bloco passou em `git apply --check` contra a cópia corrigida. `app/ponto/services/esmeril_espelho.py:184`

**M1** repõe as geradoras do pad na lista de candidatos da apuração. Derruba o caso A. `app/ponto/tests/test_esmeril_regua_por_dia.py:223`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -187,7 +187,7 @@
     from ponto.services.fechamento import apurar_por_fatia
     from ponto.turnos import batidas_apuraveis, dias_com_ausencia_inteira_do_periodo
 
-    geradoras = {cel.escala_geradora_id for cel in celulas.values() if cel.escala_geradora_id}
+    geradoras = {cel.escala_geradora_id for cel in celulas_da_geometria.values() if cel.escala_geradora_id}
     escalas = sorted(escalas_do_periodo(c.pk, ini, fim, mais=geradoras), key=lambda esc: esc.data_inicio)
     if escalas:
         primeiro_dia_batidas = ini - datetime.timedelta(days=1)
```

**M2** repõe o mapa mensal de folgas no motor. Derruba o caso B. `app/ponto/tests/test_esmeril_regua_por_dia.py:245`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -182,7 +182,7 @@
         sig['A9'] = a9
     from core.feriados import feriados_do_colab
     from core.regua_cct import get_motor_cct
-    from escala.alimentacao import escalas_do_periodo
+    from escala.alimentacao import escalas_do_periodo, folgas_do_periodo
     from ponto.calculador.nucleo import exige_memos
     from ponto.services.fechamento import apurar_por_fatia
     from ponto.turnos import batidas_apuraveis, dias_com_ausencia_inteira_do_periodo
@@ -196,11 +196,13 @@
             timezone.make_aware(datetime.datetime.combine(pad_fim, datetime.time.max))))
         feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim, celulas=celulas_da_geometria)
         ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
+        folgas = folgas_do_periodo([esc.pk for esc in escalas], pad_ini, pad_fim)
 
         def montar_motor(esc, fatia_ini, _fatia_fim):
             motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
             exige_memos(motor)
             motor.celulas_alimentadas = celulas_da_geometria
+            motor.folgas_alimentadas = folgas
             motor.dias_com_ausencia_inteira = ausencias_inteiras
             return motor
 
```

**M3** move as cargas de feriados e ausências para dentro do `try`. Derruba os dois subcasos de carga do caso C. `app/ponto/tests/test_esmeril_regua_por_dia.py:266`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -194,9 +194,6 @@
         bs = list(batidas_apuraveis(
             c, timezone.make_aware(datetime.datetime.combine(primeiro_dia_batidas, datetime.time.min)),
             timezone.make_aware(datetime.datetime.combine(pad_fim, datetime.time.max))))
-        feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim, celulas=celulas_da_geometria)
-        ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
-
         def montar_motor(esc, fatia_ini, _fatia_fim):
             motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
             exige_memos(motor)
@@ -205,6 +202,8 @@
             return motor
 
         try:
+            feriados = feriados_do_colab(c, primeiro_dia_batidas, pad_fim, celulas=celulas_da_geometria)
+            ausencias_inteiras = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
             apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
                                        celulas_da_geometria=celulas_da_geometria,
                                        carregar_bordas_da_geometria=True)
```

## 17/12 14:47 · sessao 44620237437a · HE-RETEM-SO-O-COLAB-1712-1445 · verificador · origem=Code

RESUMO: verde | proximo: abrir o PROXIMO e preparar o dossie da fatia | onde: .claude/skills/fila-e-dossie/SKILL.md:34

**1. Lei viva.** Fora da emenda expressa à L-097(2), não encontrei divergência. O aval mantém a decisão de HE com o admin, usa as autoridades existentes e respeita o escopo de mão única e a proteção da competência exportada. A PORTA-DO-EXPORT-SEM-BECO já está no BACKLOG, e o corte anterior devolve a primeira vaga da PAR à ordem viva. A abertura do construtor segue o rito de dossiê, verificador e opus final. `app/docs/LEIS.md:117` · `app/docs/LEIS.md:124` · `CLAUDE.md:14` · `CLAUDE.md:159` · `CLAUDE.md:172` · `app/docs/BACKLOG.md:2512` · `app/docs/CORTES.md:687` · `.claude/skills/fila-e-dossie/SKILL.md:34`

**2. Sítios e ordem.** Os três existem. `classificar_export` responde quem entra, com `status`, `motivo` e `detalhe`. `dias_acima_do_limite_sem_decisao` deduplica por colaborador e dia, usa o total diário estritamente acima do limite e consulta o mapa de decisões vigentes. Tanto “Sim” como “Não” retiram esse dia da lista na próxima leitura. A soma da porta acrescenta hoje esses dias às `falhas_proprias` quando o cadastro está ligado. `app/folha/export.py:876` · `app/folha/porta_export.py:205` · `app/folha/porta_export.py:231` · `app/ponto/portas/he.py:313` · `app/ponto/services/gestao_he.py:92` · `app/folha/porta_export.py:715`

O import de `classificar_export` em `medir` é local. O juiz pode chamar diretamente o predicado e seus leitores. Chamá-lo via `medir` criaria recursão, e reaproveitar a lista produzida depois do filtro `status == 'entra'` faria os próprios retidos sumirem da mensagem. O detalhe precisa vir do veredito antes desse filtro. `app/folha/porta_export.py:189` · `app/folha/porta_export.py:231` · `app/folha/porta_export.py:389` · `app/folha/porta_export.py:530` · `app/folha/porta_export.py:556`

**3. Motivo.** É um valor novo no campo existente `motivo`, com `status='fora'`, no juiz já registrado. A lista da emissão hoje só inclui `furo_espelho`, a lista do fechamento usa `furo_espelho` como padrão para motivo desconhecido e o retrato cai em `sem_causa`. São leitores a atualizar. Já existe link da Gestão de HE com colaborador e dia. `app/folha/export.py:951` · `app/core/juizes.py:338` · `app/folha/views.py:228` · `app/ponto/services/fechamento_lista.py:40` · `app/folha/retrato_folha.py:425` · `app/ponto/views.py:182`

**4. Cadastro.** `he_pendente_trava_export` nasce `False`. `medir` apura a pendência nos dois estados. Ligado, soma os dias à falha da empresa e grava a chave que `conferir` lê para exibir a recusa. Retirado esse efeito pelo corte, a L-006 e a LEI-AKITA 12 mandam retirar a chave sem leitor, junto da declaração de consumo. `app/colaboradores/models.py:113` · `app/folha/porta_export.py:715` · `app/folha/porta_export.py:838` · `app/folha/porta_export.py:894` · `app/core/configuracao_efeito.py:234` · `app/docs/LEIS.md:64` · `CLAUDE.md:37`

**5. TXT.** Para os casos do corte, os caminhos de geração conferidos passam pela mesma montagem, que só emite linhas de quem está `entra`. Isso inclui a tela, o comando de regeração e o TXT parcial. Na apuração, a janela já exclui da base de HE a ponta pendente. Feriado pago pelo ciclo é exceção expressa da L-097. O download histórico entrega os bytes já gravados. `app/folha/export.py:826` · `app/folha/export.py:838` · `app/folha/views.py:237` · `app/folha/management/commands/regerar_txt_dominio.py:90` · `app/chamados/management/commands/materializar_passivo_validado.py:293` · `app/ponto/motor_calculo_v2.py:1877` · `app/ponto/motor_calculo_v2.py:1932` · `app/docs/LEIS.md:117` · `app/folha/views.py:551`

**Nota de implementação.** A mensagem com nome, dia, minutos e link deve aparecer como aviso quando a porta liberar. Hoje um texto retornado por `conferir` recusa o clique. Um carimbo do dia já divergente só por HE também pode continuar barrando antes de o juiz rodar, pois o clique só pede medição em `SEM_MEDICAO` ou `FALHA`. Vale cobrir esse caso no RED. `app/folha/porta_export.py:857` · `app/folha/porta_export.py:1427` · `app/folha/porta_export.py:1467` · `app/folha/views.py:136` · `CLAUDE.md:22`

A lista dos 18 dias, o número de colaboradores distintos, os valores do cadastro em produção, a situação efetiva da vaga e do `PROXIMO.md` e o resultado do ensaio da comp. 11 ficam [nao verificado].

## 17/12 14:47 · sessao a63f1cab46c5 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: contar encerrados de cluster sem fato medido | onde: app/docs/BACKLOG.md:2743

Percorri o anexo vivo de **REGULARIZACAO-ORDEM-DE-TRAVA** até **SONDA-ESPURIAS-TXT11**, inclusive, nas linhas **2495–2884** do BACKLOG da cópia. Retomei a primeira linha conforme pedido e deixei os demais julgamentos da 1712ae fora da varredura. O diretório não tem metadados Git disponíveis, então a identidade exata da cópia com o hash informado ficou [nao verificado]. Na leitura de `cluster_espurio.py`, uma janela pedida ao `sed` passou do limite aproximado, de 13 a 154, com a saída filtrada. `app/docs/BACKLOG.md:2495,2884` · `x_lista_1712ae.md:3` · `app/ponto/services/cluster_espurio.py:13–154`

A entrada exige defeito atual, alcance em colaboradores e dias, e avaliação da saída na origem. Abaixo de 10 colaboradores, a exceção exige dinheiro errado já exportado. O placar registrado é **19/20**. O corte preserva a exceção de bug provado em produção. A moratória geral de ferramenta caiu, com congelamentos específicos ainda registrados e pouso de instrumento separado pelo L-105. B3 armado bloqueia o merge de mão única. O estado de B3 sem registro individual fica [nao verificado]. `CLAUDE.md:233–238` · `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/CORTES.md:530,645–647` · `app/docs/RELATO.md:4498` · `app/docs/PROMPTS.md:3502` · `app/docs/LEIS.md:133` · `bin/mao_unica.py:10`

### Triagem na ordem do anexo

Os intervalos abaixo são do `app/docs/BACKLOG.md`. Onde a linha mede perguntas, chamados, células ou lançamentos, mantenho a unidade registrada. Pessoas, dias ou efeito que não constam do dado ficam [nao verificado]. `CLAUDE.md:233–238`

| Linhas | Julgamento |
|---|---|
| **2495** | **REGULARIZACAO-ORDEM-DE-TRAVA** permanece na ordem inversa registrada. A regularização grava `Justificativa` dentro do `atomic`, e o `post_save` chama o julgamento que chega ao fecho. A porta do DP toma os chamados primeiro. O caminho de cura cruza `justificativa.py` e `cartorio.py` da **FOLHA-ONLINE**, além de `justificativa.py` do **DESLIGADO**. Incidência, colaboradores e dias [nao verificado]. `app/docs/BACKLOG.md:2495` · `app/ponto/services/regularizacao.py:87–107` · `app/ponto/signals.py:197–204` · `app/ponto/services/cartorio.py:1091,1128` · `app/ponto/services/justificativa.py:118–134` · `x_arquivos_em_voo.md:88,155,161` |
| **2496–2503** | **TREM** é comboio, com ESPÚRIA fora por B3 e vagões com esperas próprias. **QUEIMA** é leitura e certificação. **DP-SEM-INSTANTE** já tem `entrada_em`. **F2** é complemento no mesmo construtor, condicionado a lei zero. **F1** já tem construtor no registro e `!` próprio para 141 entregues. Os dois **CONSTRUIR-R3** organizam vagas. **RETOMA** já registra os pousos. `app/docs/BACKLOG.md:2496–2503` · `app/chamados/models.py:4708–4727` |
| **2504–2506** | **ROTULO-APLICADA** ainda retorna `aplicada` pelo carimbo. O anexo mede **361 perguntas/88 colaboradores**, dias distintos [nao verificado]. Cabe **aviso na testemunha**, já decidido no RELATO, com `materializacao.py` ocupado por **DESLIGADO** e **FOLHA-ONLINE**. **LOGIN** herda `SessionAuthentication` nos dois kernels, está atrás da espinha e cruza as duas views do **DESLIGADO**. Colaboradores/dias de login recusado [nao verificado]. **APP-LE-PROXIMA-BATIDA** é da próxima versão do app. A sombra mede **89–167 batidas/dia** com campos discordantes e **0 tipos gravados errados** entre 04 e 16/12. Colaboradores distintos [nao verificado]. `app/docs/BACKLOG.md:2504–2506` · `app/chamados/services/materializacao.py:978–993` · `app/docs/RELATO.md:4474,8272` · `app/config/settings/base.py:33–41` · `app/api/views.py:208–213` · `app/api/views_core.py:192–197` · `x_arquivos_em_voo.md:55–56,71,116` |
| **2507–2514** | **CORTES-LOTE7** é ordem com dependência da R3. **CLASSE-D** registra abertura própria. **EXPORT-UM-JUIZ** fechou com **6 colaboradores**, por cadastro. **PISTA-PLACAR** é medida. **FOTO** é registro e cruza `porta_export.py` da **FOLHA-ONLINE**. **SEM-BECO** pede novo aval. **PORTA-MEDE-A-QUE-VAI-SAIR** confirma a lacuna na origem, pois `--rollout` só seleciona a corrente. Está registrada fora da ordem citada e a validação depende também do custo do cron. Colaboradores/dias [nao verificado]. **PORTA-TELA** tem pouso registrado. `app/docs/BACKLOG.md:2507–2514` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:37–57` · `x_arquivos_em_voo.md:140` |
| **2515–2521** | **S6-CURA-A** pousou e **R1** é medida. **S6-V3** já trata como trabalho normal o caso intermitente sem trabalho previsto com feriado classificado, com teste do ramo. **PARÂMETRO** cabe em rótulo de contrato. **PROSA** depende do aval de escopo. **ORÁCULO** pede aval próprio e cruza `fechamento.py`. **F5-BECO** fica depois do pouso da F5 e tem **37 pendências/16 colaboradores**, dias distintos [nao verificado]. `app/docs/BACKLOG.md:2515–2521` · `app/ponto/calculador/regras.py:779–793,874–885` · `app/ponto/tests/test_feriado_um_juiz.py:802` · `x_arquivos_em_voo.md:159` |
| **2522–2529** | Os resíduos de **PORTA-ESTADO**, **VIGIA**, **DOIS-CRIADORES** e **RELÓGIO** ficam no caminho de `porta_export.py` em voo. **VIGIA** ainda tem alcance registrado como inacessível. **GUARDA-DOMÍNIO** fechou com **0 pedidos** nas quatro empresas recusadas. **PORTA-INSTRUMENTO** tem cadeia e pouso próprios. **EMPRESAS-EM-OPERAÇÃO** é saída simples pela autoridade do cadastro. **QUEIMA-ÚTIL** é coordenação. `app/docs/BACKLOG.md:2522–2529` · `app/folha/porta_export.py:1132,1173,1378` · `x_arquivos_em_voo.md:140` |
| **2530–2536** | **COMPETÊNCIA-PAGA** perdeu a trava da PAR e segue esperando **FOLHA-ONLINE** em `fechamento.py`, `fio.py`, `export.py` e `portas/celula.py`. **CARTÓRIO-CALLBACK** já faz. **PAGA-COM-CHAMADO** é registro de **13 chamados de 1 pessoa**, dias [nao verificado]. **JUSTIFICATIVA-PAGA** pede DIFF e `!` do motor, com um caso de prova. **FÉRIAS-2X** é saída simples no recorte com **0 trilhas** e os outros itens cruzam `ausencia.py`. **V2-I2** cruza export, espelho em voo e motor protegido. **COL270** segue sem dono para o previsto, com **1 pessoa/1 dia** registrado. `app/docs/BACKLOG.md:2530–2536` · `app/ponto/services/cartorio.py:2428–2435` · `x_arquivos_em_voo.md:24,113,139,151,153,159,189` |
| **2537–2548** | **MOTOR-LE-O-TURNO** perdeu a trava da PAR. `_vespera` ainda contém a lógica anterior, e `turnos.py` consta no anexo de arquivos da **ACORDA**. O fim da linha também registra o corte de escopo, o caso de cadastro que vai ao admin e a medida de **23 pessoas/62 dias** do complemento espelho. O recorte que toca motor pede `!`. **MOTOR-INSTRUMENTO** já pousou. **CATRACA** já registra construtor. **CONTRATO** é leitura. **TRIAGEM-B** foi retirada e cruza `suite.sh`. **SELOS-ORIGIN** cruzam os censos da ACORDA. **MOTOR-INSTR-FILA** espera a fatia 1. **ACORDA F2** e **DISJUNTOR-B3-TARDIO** têm congelamento próprio. **USO** está no ar no anexo vivo, e a **ARMA** está coberta pela F1. **CLAUDE-ENXUTO** está em voo e cruza `CLAUDE.md` da **PETREA**. `app/docs/BACKLOG.md:2537–2548` · `app/ponto/turnos.py:1241–1262` · `CLAUDE.md:146–159` · `x_arquivos_em_voo.md:5,7–13,177` |
| **2549–2560** | **RESOLVER-F1**, **HOLERITE-ZIP**, **FIO-E1** e **BUG-DEPLOY** têm pouso ou baixa. **HOLERITE-CAMPO-MATCH** já valida CPF ou nome completo no motor, inclusive no uso direto do campo. A medida antiga era **14 lotes**, todos Domínio. **PLACAR-LIVENESS** é contrato de instrumento. **FIO-V3/V4** são leituras concluídas. **DEPLOY-RESPAWN** pede número de reinícios por dia antes do desenho. O deploy documenta reciclagem dos workers, mas incidência do defeito no dado [nao verificado]. **ATOMICIDADE-DÍVIDA** e **SIGPIPE** fecharam. `app/docs/BACKLOG.md:2549–2560` · `app/holerite/motor.py:172–188,213–218` · `bin/deploy.sh:5–8` |
| **2561–2577** | **E1-FILA** tem saldos de leitores, relógio e trava. As portas em `disputa_emissao.py`, `declaracao_texto.py`, `fio.py` e `chamados/models.py` cruzam obras em voo. **DEPLOY-RESTOS** é saldo de forma/selos, e **EXCLUSÃO** pede contrato e ordem própria. **E2** está no ar e **E3** foi absorvida. **MATRIZ-DA-RESPOSTA** tem corte próprio, nos escritores em voo. **RAIOX** ainda credita o pai se o destino ficou fora do conjunto vivo, ao passo que o fio prefere o destino. A diferença de contrato precisa ser decidida, e o alcance [nao verificado]. **ARQUIVAR-PRESCRITOS** está desligado por ordem do cliente. **X1** já faz. **V15** cruza a tarefa em voo. **CADASTRO-ADMIN** vai ao DP. **X2** tem dois colaboradores no recorte das **26 células**, um deles teste, e **34 dias retidos** para um deles. **COL962** tem um caso e falta medida. `app/docs/BACKLOG.md:2561–2577` · `app/chamados/services/raiox.py:65–89,166–175` · `app/chamados/services/fio.py:98–118` · `app/config/crons.py:1561` · `x_arquivos_em_voo.md:19,61,66–67,70` |
| **2578–2596** | **VERIFICADOR** tem baixa, **RAIZ-F0F1** tem leitura pronta e **ORDEM-ATÉ-O-ZERO** dita sequência. **INTERMITENTE-SEM-CONVOCAÇÃO** tem questão de desenho compartilhada com O10. **E4-ESCRITORES** está fatiada e cruza emissores em voo. **PRÉ-MAPA** e **ESPÚRIAS-PRÉ-MAPA** fecharam. **RETIRADA-FÍSICA** espera o fim da série E e zero leitores. **A03/A05/A06/A17/A18/A20** esperam E4d, com medida antes de A20. **E4A-2/E4B** pousaram. **C12** era condição do pouso anterior. **OPUS-C14** é POS-20, e **SC-A** tem contrato e cadeia E4B próprios, com **25 dias-colab**, pessoas distintas [nao verificado]. `app/docs/BACKLOG.md:2578–2596` · `x_arquivos_em_voo.md:61,67,71,105,109,111` |
| **2597–2617** | **BO-0611-05** pousou. **BO-DISPUTA** e **BUG-PAR-FROTA** esperam **RAIZ**, que conserva perguntas de lei e cruza os escritores de chamados. **MATRIZ**, **MAPA-BO** e **COMPLEMENTO-POUSO** são provas do dono. **DESLIGADO-FÉRIAS** espera duas respostas do DP. **REGULARIZAR-TRAVA** e **EM-DISPUTA** são fatias da RAIZ e cruzam `regularizacao_ext.py` e as views da API. **PORTA-QUE-NÃO-AGE** foi absorvida. **SAÍDA-NOTURNA** tem B3 liberado no registro, com rito próprio. **SAÍDA-24H** fechou com **0 casos em 1.475 perguntas**, **33 sem pontas aferíveis**. **RESPOSTAS** tem baixa. **DECLARADO-X-GRAVADO** cruza `materializacao.py`, e o passivo parou no `!` da porta. **P0**, **RELAVRA** e a lista **CADASTRO** têm destinos registrados. **DXG-ESTRUTURA** nomeia **3 pessoas**, dias [nao verificado]. **FOLHA-ONLINE** segue na c95, com aplicação do passivo esperando O317 pelo anexo vivo. `app/docs/BACKLOG.md:2597–2617,1808` · `x_arquivos_em_voo.md:55–56,61,67,71–72,76,116` |
| **2618–2634** | **FERIADO-TESTE** já faz. **CLAUDE-LINHA** cruza a **PETREA**. **TOLERÂNCIA** foi substituída pelo **BLOCO**, com núcleo congelado. **ACORDA-MÃO-ÚNICA** integra **ESMERIL**, e **MAPA-FOLHA** e as **QUEIMAS** são leitura. **TELA-DIZ**, **PWA-SYNC** e **TIPO-DO-TOQUE** têm baixa, saída simples ou correção na origem. Na web, a confirmação já usa o tipo e a mensagem devolvidos pela API, com a hora na mensagem. **ANDROID** é registro, com a casca nativa fora da cópia. **R3-G4** teve **0 de 8** recortes sem foto. **DIFF** é instrumento. **RETRATOS-ÓRFÃO** e **BACKFILL-RELÓGIO** cruzam arquivos ocupados. **RELÓGIO-BORDA** é POS-20. `app/docs/BACKLOG.md:2618–2634` · `app/templates/ponto/bater_ponto_v2.html:169–180` · `app/api/views.py:803–809` · `x_arquivos_em_voo.md:18,31,105,177` |
| **2635–2657** | As três **UI** são POS-20, com alcance **0** nas medidas do anexo. **ALCANCE-X-RETRATO** espera lei. **PREDESENHO**, **MATRIZ**, **PRE-DESENHO-BUG-PAR** e **CENSO** são leituras. **L2** espera JUIZ-RESPONDIDA. **PERÍODO-TRÊS-LEITURAS** cruza `porta_export.py`. As três linhas da **VOLTA-BUG-PAR** têm pouso, condição de R3/F1 ou absorção. **GRADE** e **POLÍTICA** são documento e conduta. **E3-10** mede **143 perguntas/17 colaboradores**, dias [nao verificado], com lista ao admin no passivo e cura no escritor em voo. **MATRIZ**, **D04/D05**, **FORMA-SQL**, **ESCADA** e **IMPACTO** são complementos dos respectivos donos, cruzando chamados em voo. **PAR-RELÂMPAGO** e **O168-GUARDA** têm pouso registrado. `app/docs/BACKLOG.md:2635–2657` · `x_arquivos_em_voo.md:19,57,61,70–71,140` |
| **2658–2684** | **HOOK** e **ESPERADOR** pedem contrato. As linhas **PISTA** são registro, conduta, medida, absorção ou instrumento condicionado. **ROTA/ESCOLHE** cruzam `suite.sh`. **ATESTADOS** pede lançamento expresso. **O30-F3** tem cadeia própria. Seu **ACHADO-D** e a **FILA-ATOMICIDADE** cruzam arquivos de ausência ou fechamento em voo. **LOST-UPDATE**, **ATOMICIDADE-MAIN** e **PISTA-CAMADAS** pousaram. **PARCIAL-BORDA** é ajuste de texto na origem. **RECONCILIADOR** está sem vez e cruza `reconciliador.py`. **AMBIENTE** tem pré-requisito. **MAPAS**, **LEITURAS**, **MAPA-20** e **GABARITO** são provas ou leituras. **F4** pertence à RAIZ. **RAIA-2** é sequência de obras. **BO-ROTULO-ENCERRADO** fechou. `app/docs/BACKLOG.md:2658–2684` · `x_arquivos_em_voo.md:13,24,110,153,159,161,163` |
| **2685–2705** | **SONDA3** segue como medida, pois a primeira contou universo. **DISPUTA-ZUMBI** espera RAIZ, com **18** fechados pela porta no registro e contador pendente. **DUPLICATA** e **PADRÃO-NA** fecharam. **RESTO-DA-CLASSE** pertence à apuração de turno. **TRIAGEM-OFFLINE** foi revertida e pede classe e RED. **MSG-0**, **MSG-1..4** e **BECO-ACEITE** têm dependências ou cruzam API, ações e templates em voo. **MODO** e **VIGILANTES** são conduta. **B5**, **GUARDA-09**, **FDS** e **FERIADO-L097** cruzam cartório, célula, retenção, fechamento ou motor protegido. **WRAPPER** e **CODEX-SONDA** são resíduos de instrumento. Os dois **GABARITOS** são medida. **PROPORÇÃO** tem pouso. `app/docs/BACKLOG.md:2685–2705` · `x_arquivos_em_voo.md:44,55–56,63,76,82–84,151,155,159,179` |
| **2706–2727** | **DATA-EVENTO** é censo, com corte para catraca. **BATIDA-ID** pede medida e cruza `registro_batida.py`. **DEDUP** já faz, e os resíduos cruzam API e triagem. **MAPA-DERIVADO** foi substituído. **GLPI-SELETOR** exige aval e cruza views/templates. **REABRIR** é saída simples POS-20, com **29.292 chamados/977 pessoas**, cliques e dias [nao verificado]. **TERCEIRO-VOCABULÁRIO** está em voo. **FORMA** é saída simples. **OFFLINE-FILA** tem resíduos de foto/GPS/câmera, volume [nao verificado]. **PRONTO-AUSENTE** é leitura. **GPS-LEITORES/ESTADO** têm dependências e leitores ocupados. **ADMIN-SEM-MOTIVO** é registro com **18 dias**. **BRIEF**, **BO-10** e **LAVRA** têm baixa. **PLANTIO**, **ABSOLVIDA**, **LOTE**, **PREVIEW** e **BO-07** esperam obra dona, `!` ou ordem registrada. `app/docs/BACKLOG.md:2706–2727` · `x_arquivos_em_voo.md:42–44,55–56,70–71,87,89,152` |
| **2728–2742** | **HOOK**, **PLACAR-MTIME** e **FIO-ESTADO** são saldos de instrumento. **CARIMBO** pede medida e dono. **VIGIA-FÁBRICA** é achado da E4a-1, com **111 perguntas/39 células** no último ponto registrado. **MODO-COMUM** pousou. **C6-X-PASSADO** ficou no CONTRACT com **0** no predicado do achado. **RELÓGIO-FIO** cruza emissores em voo. **PLACAR-PNA** fechou. **O169-JUIZES-760** pede alcance e cruza `chamados/juizes.py`. As três primeiras **REVERTER** fecharam com uso **0** na medida. **IDA-TRILHA** e **ANTES-LOG** são saldos do comando, com ocorrência atual [nao verificado]. `app/docs/BACKLOG.md:2728–2742` · `x_arquivos_em_voo.md:57,67,111,135–136,151` |
| **2743–2756** | **O169-NAO-MEDIDO-ESCAPA** é a candidata à contagem abaixo. **RC2** e **PLACAR-A5** têm diferença confirmada entre o estado `ALARME` e a lista de alarmes. Falta o corte sobre qual efeito o rc 2 deve produzir e a medida da incidência. **TESTE-ORM**, **SEM-TESTE-CONCORRENTE**, **DONO-VOCABULÁRIO**, **CRONS-MD**, **PLACAR-UNIDADE** e **SELO-SUBSTRING** são provas, rótulos ou texto de origem. **GRAVAR-ESTADO** já faz. **PERGUNTA-VIVA** registra **1 pessoa/1 dia** e cruza reconciliador e emissão. **JANELA** fechou com **0**. **LIMBO-EXPORTADO** ainda pode entrar em `ALVOS`, cuja saída já declara o encaminhamento a Pauta DP. Cabe acertar a indicação na origem, com incidência [nao verificado]. **O169-FECHADA** tem B3 de desenho registrado. `app/docs/BACKLOG.md:2743–2756` · `app/core/services/crons_quebrados.py:16,46–48` · `app/core/management/commands/pipeline_placar.py:125–146` · `app/chamados/management/commands/disparar_perguntas_competencia.py:77–85,116–126` · `x_arquivos_em_voo.md:110–111` |
| **2757–2781** | **SELO-MENSAGEM**, **PAUTA-PREFIXO**, **REVERTER-DIA**, **ACHADO-POR**, **BUG-PAR** e **G6** têm baixa, pouso ou absorção. **PAUTA-SEM-TURNO** segue congelada por B3 de desenho. **PASSADO-SEM-PAUTA** cruza a fábrica do **DESLIGADO**. **ENTRADA-ÓRFÃ** vai ao DP pela porta nomeada. **SONDA-SEM-GRANT** tem rito próprio de instrumento, **MATRIZ** espera **CODEX-2-RAIAS**, e **AUDITORIA**, **SEGREDO-ARGV** e **SOMBRA-CARIMBO** seguem a dependência registrada. **SOMBRA-HOJE** e **PLACAR-LASTRO** são saldos de instrumento sem incidência atual medida. **PORTÃO-CPU** é saída simples e cruza o wrapper. **ALIVIA-1** e **PEÇAS** foram absorvidas, e **ALIVIA-3** espera a fila de instrumento. **PLANTIO-SILÊNCIO** espera desenho e cruza os emissores. **PLANTIO-DIA-CIVIL** já faz. **PWA-400** ainda pede corte de desfecho visível, com alcance [nao verificado]. **CXR** é medida. `app/docs/BACKLOG.md:2757–2781` · `x_arquivos_em_voo.md:55–56,67–68,89,179` |
| **2782–2814** | **O10** tem porta pousada e saldo C na lista do admin. **DIA-CONVOCADO** mede **19 células em 2 datas exportadas**, sem dono medido. **TRABALHA-FERIADO** é registro. **O10-B** cruza a porta de célula. **O10-D** tem porta e carta no ar, com condição de sombra e decisão antes da tela. **O10-D-FÉRIAS** depende desse dono e cruza `ausencia.py`. **RETRATO-POR-EVENTO** cruza `retrato_folha.py` em voo. **AKITA**, **G2**, **E-SEM-VIVA** e **G1** têm baixa, prova ou medida. **H12H06** cruza ausência e fechamento. **C20-O168** e **F3-VOLTA-3** têm execução ou pouso registrados. **F3-BECO-2** nomeia **2 pessoas**, com valor errado exportado [nao verificado]. **CRONS-RELÓGIO** é saída simples. **FUNIL**, **DONO**, **RED-POR-EXEMPLO** e **PRÉ-CÓDIGO** são medidas, cortes ou instrumentos. **F-346-FILA**, **JV1**, **TOAST-B** e **SELOS-HOST** ainda pedem recorte, medida ou prova. **BUG-SW** já está no ar. `app/docs/BACKLOG.md:2782–2814` · `x_arquivos_em_voo.md:24,31,151,153,159` |
| **2815–2839** | **E4-8-FORA-VÍNCULO** tem dono cadastro. **COMP-ANTIGA** pede contagem antes de uso. Hoje o leitor D4 mostra `sem_certidao` sem lavra, e o relatório só cobra `irregular`. Uso antigo e cobrança errada [nao verificado]. **FORMA** é ESMERIL. **RÓTULO-OK** exige relavra pela porta em voo. **TIMEOUT**, **TOAST-APELIDO** e **OTIMIZA-DUPLA** fecharam. **OTIMIZA-WRAPPER** está parada. **O261-F3** tem matriz antes da construção. **CORTES-JSON**, **CICLO-C-CEL**, **FAIXA**, **FALLBACK**, **LASTRO-FILA**, **REABRIR**, **PROPORÇÃO** e os resíduos tipados marcados no bloco ficam POS-20, absorvidos ou em arquivos ocupados. **CONGELA** é o corte. **PAI-TERMINAL** foi descartada pelo desenho. **V3-E1**, **O10-C** e **OTIMIZA-1** seguem as interrupções registradas. `app/docs/BACKLOG.md:2815–2839` · `app/ponto/status_dia.py:285–294` · `app/relatorios/furos.py:145–154` · `x_arquivos_em_voo.md:27,42–44,124,134–138,151,159,179` |
| **2840–2865** | **ATA-A/B**, **DNA**, **CONTRACT** e **V5** seguem a sequência do item 3. **ACESA-ÓRFÃ** tem **2 pessoas/4 dias** e o cartório em voo. **TRANCA** registra **0 resgatadas**. **NÃO-LAVRADA** tem **75 células**, pessoas/dias distintos [nao verificado], e contador condicionado ao marco do item 3. **PENDENTE-NÃO-BOOL** mediu **0 valores inválidos**. **SOMBRA-COM-TETO** confirma ausência de `--memory` e registra **8,6 GB RSS com 3 GB livres**. Falta o contrato nomeado na linha. **SOMBRA-LEITURA** tem duas versões reprovadas e contrato pendente, com `--lavra` ainda fora da trava. **SETNULL** é saída simples com **0 geradoras nulas** na medida. **CONTRATO-FIO** já faz. **CENSO**, **ESPINHA**, **PRODUÇÃO**, **V0–V4**, 

[truncado em 20000 de 24473 caracteres]

## 17/12 14:46 · sessao fd34c2c0fb9f · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: devolver o item 4 ao chat com os 13 cortes do teto e repetir a medida pela regra vigente | onde: app/docs/PROMPTS.md:2852

## 1. De onde vem a diferença de noturno

A concentração em dias com `nao` se confirma para **109 jornadas identificadas, cerca de +7.278,83 min**, incluindo as duas de col174 sem período atribuído. A soma por linha fica em **114 altas, 29 colaboradores, +8.160,42 min**. O total publicado indica **116 altas e +8.160,57 min**. Faltam no raspado duas altas que somam cerca de **+0,15 min**, com grupo e colaboradores [nao verificado]. A única queda é **−64,69 min**, em um colaborador. `x_2_diferencas.txt:9`, `x_2_diferencas.txt:12–174`. [nao verificado]

| Grupo | Jornadas / colabs | Minutos | Código e diagnóstico |
|---|---:|---:|---|
| Folga com `nao` | 15 / 13 | **+5.445,28** | A main calcula o par, depois `_dia_sem_previsto_fora_da_janela` transfere o trabalhado para fora da janela, zera o noturno e colapsa o par quando incidem as guardas de folga, previsto zero e falta de autorização. A pendência de HE cumpre a L-097. O zero de adicional em folga **efetivamente trabalhada** conflita com o aval de 30/09. A confirmação do trabalho em cada folga fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1612–1675`, `app/ponto/motor_calculo_v2.py:2740–2776`, `app/docs/PROMPTS.md:299`, `x_2_diferencas.txt:16–131`. |
| Folga, decisão `null`, main zero, col97 | 1 / 1 | **+420,00** | O mesmo bloqueio opera com decisão ausente. `null` na sonda significa ausência na consulta a `vigentes()` para o dia recomposto. O motor também lê recusas do sistema, e o estado que ele leu naquele dia fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1574–1592`, `app/ponto/motor_calculo_v2.py:1623–1663`, `x_2_diferencas.txt:12`. |
| Folga, decisão `null`, main positiva, col85 | 2 / 1 | **+21,05** | Os dois **617,1** equivalem a **540 min de relógio × 8/7**. A sonda usou o trecho efetivo com prorrogação. O escritor da main usa as pontas efetivas, os intervalos que recebeu e a régua do motor. Qual dessas entradas limitou os dois períodos a 540 fica [nao verificado]. `app/ponto/motor_calculo_v2.py:82–118`, `app/ponto/motor_calculo_v2.py:1103–1125`, `app/core/regua_cct.py:153–168`, `x_2_diferencas.txt:152–153`. |
| Dia de trabalho com `nao`, main zero e par presente | 3 / 3 | **+659,50** | col516, col727 e col37 têm par na main com dia **D+1**, enquanto a sonda usa **D**. A janela usa o dia julgado pela main. Se o recorte elimina toda a interseção noturna, o escritor devolve zero. As pontas efetivas e a decisão lida em D+1 ficam [nao verificado]. Conferir a atribuição pela L-085 na `MOTOR-LE-O-TURNO`. `app/ponto/motor_calculo_v2.py:1830–1837`, `app/ponto/motor_calculo_v2.py:1950–1973`, `app/ponto/motor_calculo_v2.py:82–118`, `app/docs/BACKLOG.md:2537`, `x_2_diferencas.txt:80`, `x_2_diferencas.txt:91`, `x_2_diferencas.txt:174`. |
| Dia de trabalho com `nao`, main positiva | 89 / 9 | **+862,48** | A main recorta a entrada sem autorização e calcula noturno sobre `e, s`. A saída também pode ser recortada quando o ramo deixa de preservar a cauda. A sonda calculou noturno antes do recorte de HE. Em col343, por exemplo, a diferença de **+11,34** é compatível com **9,9 min × 8/7**. A emenda à L-097 protege a **saída** trabalhada. A regra de entrada explica parte do saldo. A divisão exata entre entrada, saída e erro de âncora fica [nao verificado]. `app/ponto/janela_he.py:107–137`, `app/ponto/motor_calculo_v2.py:1875–1948`, `app/ponto/motor_calculo_v2.py:3101`, `app/docs/LEIS.md:117`, `x_2_diferencas.txt:26–148`. |
| `main=[]` | 3 / 2 | **+547,00** | col174, **+311,58** em duas jornadas com `nao`, e col302, **+235,42** com `null`. `atribuir_main` e `medir_col` da sonda produzem zero pela soma vazia de períodos atribuídos. A main calcula por fatia e exclui o dia julgado fora do recorte. O anexo não distingue descarte, pareamento diferente e período que a sonda deixou de atribuir. O BACKLOG já registra divergência de pareamento para col174 em 26/10. `x_3_roteiro.py` (`atribuir_main`, `medir_col`), `app/ponto/services/fechamento.py:394–418`, `app/ponto/motor_calculo_v2.py:2713–2716`, `app/docs/BACKLOG.md:2537`, `x_2_diferencas.txt:13–14`, `x_2_diferencas.txt:32`. |
| col200, mesmo período e mesma fatia duas vezes | 1 / 1 | **+205,12** | A composição concatena períodos e o leitor os entrega à sonda, que soma ambos. Os dois somam **zero**, de modo que a repetição, por si, não explica a falta de adicional. A sonda ancora em 29/10 e mede 02h–05h em 30/10 com hora reduzida. A origem dos dois períodos, as pontas efetivas e o motivo do zero ficam [nao verificado]. `app/ponto/services/fechamento.py:423–436`, `app/ponto/calculador/nucleo.py:367`, `app/ponto/motor_calculo_v2.py:1103–1125`, `x_2_diferencas.txt:17`. |
| col868, 16/11 | 1 / 1 | **−64,69** | **480 = 420 × 8/7**. A sonda chegou a **415,31** ao tirar cerca de **56,6 min de pausa noturna**. O escritor da main também desconta a pausa **julgada que recebe**. O número é compatível com a janela cheia sem esse desconto. Qual juiz aceitou ou descartou as duas marcas de pausa fica [nao verificado]. Se a pausa foi efetivamente gozada e reconhecida, deve sair do noturno. `app/ponto/motor_calculo_v2.py:121–148`, `app/ponto/motor_calculo_v2.py:1103–1125`, `app/ponto/motor_calculo_v2.py:2742–2743`, `app/docs/LEIS.md:82`, `x_2_diferencas.txt:172`. |

## 2. Noturno sobre hora recusada ou pendente

**Na saída trabalhada, sim.** A L-097 emendada diz que o trecho após o marco de saída “conta no trabalhado e no noturno” e que a janela “só classifica a HE”. O `nao` tem o efeito numérico do padrão e registra ciência. A decisão de HE, portanto, não retira o adicional desse trecho comprovado. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:2846`, `app/docs/PROMPTS.md:2869`.

**Na folga comprovadamente trabalhada, há regra expressa para pagar o adicional.** O aval diz “hora noturna em dia de folga paga o adicional noturno”. O corte posterior diz “dia sem previsto inteiro é ponta fora da janela” e manda a HE à Gestão. A exceção de feriado e a recusa vigente tratam do bloqueio daquele fluxo. Nessas candidatas, a precedência sobre o **adicional de folga comum comprovada com `nao` ou pendência** fica [nao verificado]. Essa é a pergunta de lei, em especial se `nao` registra recusa de HE ou rejeição do fato trabalhado. `app/docs/PROMPTS.md:299`, `app/docs/PROMPTS.md:1494`, `app/docs/PROMPTS.md:1514`, `app/docs/PROMPTS.md:3176`, `app/docs/PROMPTS.md:3251`.

**Na entrada antecipada, o texto original da L-097 conta do marco e a emenda é expressa para a saída.** A L-085 fixa o dia da jornada. A regra de 23/11 inclui antecipação e prorrogação na mesma jornada, com classificação pela apuração vigente. O art. 73 da CLT trata da remuneração superior do trabalho noturno, da hora de **52min30s** e da prorrogação. A L-035 registra o tratamento da prorrogação pelo ciclo e pelo art. 59-A. A L-036 e a CCT PR000251/2026, cl. 38-d, fixam hora de **60 min** no 12x36, “garantido, sempre, o adicional noturno respectivo”. A cl. 10 prevê **20% entre 22h e 05h**. Essas candidatas dão a base do adicional, mas a aplicação ao trecho de **entrada** excluído pela L-097 e a CCT específica de cada linha raspada ficam [nao verificado]. `app/docs/LEIS.md:85–86`, `app/docs/LEIS.md:117–119`, `app/docs/LEIS.md:598`, `app/core/regua_cct.py:129–168`, `app/docs/PROMPTS.md:2852`.

## 3. HE100 de −80,73 min

**Tirar da dobra o suprimido indenizado é regra escrita.** O aval FERIADO-C1-LEIS-2511 manda tirar da HE100 primeiro o diurno. A main já faz essa conta em `dobra_sem_o_suprimido`, sobre o suprimido apurado, e preserva o adicional noturno como rubrica própria. O fundamento registrado é a dobra do trabalho em feriado pela Súmula 146 e a indenização do período suprimido pelo art. 71, §4º. `app/docs/PROMPTS.md:2956`, `app/ponto/motor_calculo_v2.py:774–812`, `app/ponto/motor_calculo_v2.py:1994–2016`, `app/docs/BACKLOG.md:2141`.

**O valor de −80,73 min é resultado da sonda.** Ela estima `suprimido` pelo mínimo parametrizado e pela pausa recomposta, depois o subtrai integralmente na dobra. Em col200, por exemplo, tira **60 min** de um par de cerca de **239,7 min**. Na main, o ramo 12x36 só calcula o suprimido nessa conta com base acima de **360 min**. O piso geral do art. 71 é zero até **240 min**, e a cláusula aplicável a col200 fica [nao verificado]. Há ainda **−2,64 min** de col923 em 24/10 com `dobra=false`, pelo excedente comum. As linhas identificam **9 quedas em dobra, 7 colabs, −77,13 min**, e **1 fora da dobra, 1 colab já contado, −2,64 min**. Faltam **7 quedas, cerca de −0,95 min**, com causa e colabs [nao verificado]. `app/escala/models.py:6–20`, `app/ponto/motor_calculo_v2.py:3065–3089`, `app/ponto/motor_calculo_v2.py:3145–3167`, `x_2_diferencas.txt:8`, `x_2_diferencas.txt:18–21`, `x_2_diferencas.txt:94–144`.

## 4. As 13 jornadas separadas pelo teto

São **13 jornadas de 7 colaboradores**. Todas aparecem com entrada e sem saída na main. O pareador abre o turno e deixa a saída órfã quando passa do teto do dia. No cálculo observado, **noturno, HE100 e DSR somam zero**. A **HE50 soma 96,5 min**, todos de **col988 em 30/10**. O ramo de período aberto nasce zerado e pode receber crédito de pares fechados. A origem dos 96,5 min e os valores efetivamente pagos em folha ficam [nao verificado]. A sonda V2 deixou as quatro rubricas sem comparação nas 13. `app/ponto/turnos.py:1430–1463`, `app/ponto/motor_calculo_v2.py:2840–2861`, `app/ponto/motor_calculo_v2.py:3044–3049`, `x_2_diferencas.txt:15`, `x_2_diferencas.txt:51–52`, `x_2_diferencas.txt:134`, `x_2_diferencas.txt:156–173`.

**Entre V2 e V3, vale a mudança da V3.** A V2 do anexo mantinha `previsto + 4h` até haver cadastro. A V3 retirou esse cadastro e tornou o teto um sinal. O último contrato de 23/11, **V6**, manteve esse ponto como **C9**, preservou a guarda de **26 h** e os separadores de pausa por classe. A jornada reconhecida inclui as pontas e os intervalos efetivos, vai à Gestão de HE e passa pela classificação vigente. O encerramento sem pouso deixou o corte antigo na cópia. Troca confirmada de vínculo abre nova jornada pela L-132. `x_4_lei_2311.txt:1`, `app/docs/PROMPTS.md:2829`, `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:155`, `app/docs/BACKLOG.md:2164`.

As amplitudes vão de **722,4 a 1.447,2 min**, somam **11.198,1 min** e excedem os tetos V2 em **1.212,1 min** ao todo. Limites aritméticos para as 13, condicionados a trabalho dentro das pontas mostradas e às rubricas da sonda:

| Rubrica | Faixa em jogo |
|---|---|
| Noturno | **0 a cerca de 7.462 min legais** no cenário-limite com prorrogação, fator 8/7 e nenhuma pausa deduzida. Só na janela 22h–05h, as pontas contêm cerca de **4.994 min de relógio brutos** antes de pausas. `app/ponto/motor_calculo_v2.py:82–118`, `app/ponto/motor_calculo_v2.py:1103–1111`, `x_2_diferencas.txt:15–173`. |
| HE50 | **0 a 1.560 min calculáveis** pelo limite de 120 por jornada, diante dos **96,5 min** observados na main. `app/ponto/motor_calculo_v2.py:3145–3167`, `x_2_diferencas.txt:134`. |
| HE100 | **0 a cerca de 12.131 min** como limite bruto, admitindo toda a amplitude e eventual ganho da hora reduzida. Previsto, pausas, autorização e ciclo definem o devido [nao verificado]. `app/ponto/motor_calculo_v2.py:1994–2016`, `app/ponto/motor_calculo_v2.py:3145–3167`, `x_2_diferencas.txt:15–173`. |
| DSR | A contribuição direta vai de **zero a seis vezes a HE elegível**, pelo máximo aritmético de seis repousos para um dia trabalhado. O efeito nas outras parcelas da semana e o valor devido ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:2923–2945`, `app/ponto/motor_calculo_v2.py:3772–3794`, `app/folha/export.py:468`. |

## 5. Onde a falta de medida pode esconder jornada partida

Das **33 entradas da classe c**, **3 foram medidas com zero nas quatro rubricas**, col219, col347 e col511. **12** também são classe `a`, já incluídas no item 4. As outras **18 entradas** são **9 pares de grupos** com ponta incompleta ou período da main sem atribuição única. São **col334 03/11, col827 20/11, col841 15/11, col988 25/10, col1040 13/11, col112 19/11, col749 31/10, col769 03/11 e col829 11/11**. O risco é de atribuição ou recomposição, sobretudo no pernoite de col841, no crédito parcial de col827 e nas duas marcas de col1040 exibidas às 17h03. `x_2_diferencas.txt:5`, `x_2_diferencas.txt:20`, `x_2_diferencas.txt:33–37`, `x_2_diferencas.txt:79`, `x_2_diferencas.txt:95–98`, `x_2_diferencas.txt:132–171`.

Para esses **9 dias**, a distância entre as marcas extremas soma cerca de **5.588 min de relógio**. Dentro dessas pontas, cabem até **1.080 min de HE50** para nove jornadas, cerca de **5.700 min de HE100** num limite bruto com ganho noturno e cerca de **675 min legais de noturno**, com prorrogação e fator 8/7. São limites para o trecho visível. Pontas ausentes, valores da main sem atribuição e reflexos nas demais jornadas da semana deixam o teto do **delta** [nao verificado]. `x_2_diferencas.txt:33–34`, `x_2_diferencas.txt:95–98`, `x_2_diferencas.txt:132–171`, `app/ponto/motor_calculo_v2.py:82–118`, `app/ponto/motor_calculo_v2.py:2923–2945`, `app/ponto/motor_calculo_v2.py:3157–3166`.

As **39 sem noturno, 96 sem HE por rubrica e 351 sem DSR** são contagens sobrepostas. A sonda veta DSR quando a semana tem presença, base ou atribuição incerta. As **1.038 batidas** são marcas sem classe, e o roteiro inclui nesse contador marcas sem grupo e grupos sem classe com problema. Quantas jornadas partidas há nessas marcas e o teto em minutos ficam [nao verificado]. `x_2_diferencas.txt:7–11`, `x_3_roteiro.py` (`dsr_da_regra`, `medir_col`), `app/ponto/turnos.py:2992`.

## 6. Decisão para o item 4 do aval

**Exclusividade demonstrada nas jornadas medidas: 0 jornadas, 0 colabs e 0 min em HE50, HE100, noturno e DSR.** HE50 e DSR ficaram iguais em suas amostras. As diferenças identificadas de noturno e HE100 admitem causas na janela, na atribuição do par, no reconhecimento de pausa ou na conta da sonda. Os **13 cortes em 7 colabs** provam que é preciso reconstruir a jornada para medir a lei de 23/11. Os minutos devidos por rubrica e a necessidade de um **apurador isolado** ficam [nao verificado]. O próprio BACKLOG já tem o caso de HE e DSR por previsto descontado duas vezes em `HE-12X36-DOIS-PARES`, ainda sem valor medido ali. `x_1_aval.txt:1`, `x_2_diferencas.txt:7–11`, `app/ponto/turnos.py:1453–1460`, `app/docs/BACKLOG.md:2438`.

- **Obras existentes.** Encaminhar zeros com período e divergências de dia a `NOTURNO-NAO-APURADO` e `MOTOR-LE-O-TURNO`, conforme a causa confirmada. Preservação da cauda segue na família `RAMO2-B`. A diferença de HE100 vai à bateria da `FERIADO-SEM-LIMITE-DO-SUPRIMIDO`, conferindo primeiro o intervalo que cada lado indenizou. `app/docs/BACKLOG.md:2128`, `app/docs/BACKLOG.md:2141`, `app/docs/BACKLOG.md:2326`, `app/docs/BACKLOG.md:2537`.
- **Lista mensal ao DP e bateria v3.** Levar os 13 cortes, os nove dias de atribuição ambígua e os casos cuja decisão dependa de cadastro ou batida, com a rubrica observada e o motivo da falta de medida. Os casos resolvidos pela regra viram gabaritos da bateria. `x_1_aval.txt:1`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1762`.
- **Lei e retorno ao chat.** Fechar o alcance do `nao` sobre a folga comprovada e sobre o adicional da entrada antecipada. Para decidir o apurador, a próxima leitura precisa usar o teto como sinal, reconciliar os períodos da main e trazer as linhas individuais que faltam no raspado. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:299`, `app/docs/PROMPTS.md:2852`, `x_1_aval.txt:1`, `x_2_diferencas.txt:7–11`.

## 17/12 14:43 · sessao 8c1cbc402027 · RECALCULO-APAGA-APROVACAO · censo · origem=Code

RESUMO: achado | proximo: medir a exposição em leitura e rodar os REDs dos dois sentidos em PostgreSQL de teste | onde: app/ponto/services/fechamento.py:1370

## A. ENTRADA-DE-OBRA

**Já faz? A proteção é parcial.** Na cópia, o recálculo lê o mensal aberto com `get_or_create` sem trava nessa linha e depois chama `save()` integral. Entre os dois passos, o POST individual pode confirmar `status`, `aprovado_por` e `aprovado_em`. A instância antiga do recálculo ainda tem `status='aberto'`, passa pela proteção do modelo e repõe os três valores antigos. Quando o recálculo já encontra o mensal aprovado, o ramo de `update()` preserva o carimbo. `app/ponto/services/fechamento.py:1165` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1386` · `app/ponto/models.py:497`

**O sentido inverso também está na cópia.** O POST individual lê a linha, consulta o juiz com o objeto derivado em memória e passa a primeira instância ao escritor. Se o recálculo confirmar no meio, o `save()` integral da aprovação pode repor rubricas, previsto e carimbo da derivação antigos. A releitura sob trava citada em B8 no laudo pertence à candidata descrita ali. Na cópia recebida, a view usa `get_object_or_404` e o serviço salva o objeto recebido. `app/ponto/views.py:1494` · `app/ponto/views.py:1504` · `app/ponto/views.py:1530` · `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1602`

**Quanto afeta?** Mensais e colaboradores que já sofreram B8, exposição atual e efeito sobre dinheiro entregue em produção: **[nao verificado]**. O dado raspado descreve a sequência alcançável e não traz um caso de produção identificado como B8. A linha atual é uma fotografia mutável. A aprovação individual termina sem trilha nominal própria, a trilha de aprovação pelo TXT é agregada e `carimbo_gravado` exclui autor e instante da aprovação. Uma linha aberta com carimbo vazio também pode resultar de reabertura legítima. `x_1_laudo.md:55` · `app/ponto/views.py:1539` · `app/folha/views.py:223` · `app/ponto/management/commands/carimbo_gravado.py:29` · `app/ponto/services/fechamento.py:1611` · `app/ponto/services/fechamento.py:1755`

**Cabe na origem? Sim.** O recálculo já tem uma lista explícita das colunas que deriva. A aprovação em lote já mostra como escrever apenas o ato e verificar o estado no `UPDATE`. Para esses dois sentidos, reaproveitar essas formas nos escritores existentes resolve o cruzamento. Um aviso posterior chegaria depois da perda, e uma trava apenas no POST deixaria os comandos e eventos no escritor antigo. `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1590` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/services/fechamento.py:2195` · `app/docs/LEIS.md:59`

### Sonda de exposição e incidência

1. **Exposição atual.** Usar as linhas `aberto` sem TXT vigente, em todas as competências representadas. Contar o universo alcançável pelo escritor e, dentro dele, as linhas aptas pelo POST individual. A janela corrente é marcada pelo calendário de cada empresa. Contar mensais por PK e pessoas por colaborador distinto, inclusive no total geral. A aptidão é uma observação da foto atual, e a exposição não mede quantas corridas aconteceram. `app/ponto/services/fechamento.py:505` · `app/ponto/services/fechamento.py:723` · `app/folha/export.py:668` · `app/ponto/janelas.py:72` · `app/ponto/views.py:1504` · `app/ponto/views.py:1533`
2. **Incidência retrospectiva.** Para cada intervalo histórico que venha a ser fornecido, cruzar em memória as versões da mesma linha. Uma foto `aprovado → aberto` é candidata. Para confirmar B8, exigir a leitura do recálculo com `aberto`, o commit da aprovação depois dessa leitura e o commit do próprio recálculo limpando o carimbo dessa aprovação. Conferir autor, instante e identidade da linha entre as versões, e verificar as reaberturas e restaurações no intervalo. Para o inverso, exigir leitura antiga da aprovação, commit de cifras novas e commit da própria aprovação repondo os valores antigos. Deduplicar por mensal e por colaborador, inclusive casos que foram reaprovados depois. Sem histórico que observe a ordem e a autoria das versões, devolver total histórico `null` e cobertura histórica desconhecida. A disponibilidade desse histórico é **[nao verificado]**. `app/ponto/models.py:415` · `app/ponto/models.py:476` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1602` · `app/ponto/services/fechamento.py:1686` · `app/ponto/views.py:1477` · `app/ponto/views.py:1569`
3. **Execução posterior.** Usar uma sessão Django já provisionada como `leitor` no schema `juliani`, pela configuração SaaS da cópia. O trecho imprime um JSON de agregados ou um código genérico de falha. O envelope `bin/sonda_leitura.sh` também tem operações de provisionamento e trilha próprias, por isso o roteiro abaixo usa uma sessão já disponível. Sonda e contadores em produção **[nao verificado]**. `bin/sonda_leitura.sh:42` · `bin/sonda_leitura.sh:96` · `bin/sonda_leitura.sh:142` · `bin/sonda_leitura.sh:239` · `bin/sonda_leitura.sh:246`

```python
import io
import json
import logging
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout

from django.db import connection, transaction
from django.utils import timezone

from folha.export import classificar_export, competencia_entregue
from ponto.janelas import janela_atual
from ponto.models import FechamentoMensal
from ponto.services.fechamento import fechamento_lido, universo_da_competencia
from ponto.views import IGNORA_NO_SELECIONADO


def resumir(chaves):
    return {
        "mensais": len({mensal for mensal, _ in chaves}),
        "colabs": len({colab for _, colab in chaves}),
    }


def medir(historico_confirmado=None):
    # Quando houver evidência já conferida pelo roteiro, cada classe recebe
    # pares (mensal_id, colaborador_id). None representa fonte indisponível.
    historico = {
        classe: (resumir(historico_confirmado[classe])
                 if historico_confirmado is not None
                 and classe in historico_confirmado else None)
        for classe in ("aprovacao_perdida", "cifras_repostas_pela_aprovacao")
    }
    abertos = defaultdict(list)
    for mensal in (FechamentoMensal.objects.filter(status="aberto")
                   .select_related("colaborador__empresa")
                   .order_by("pk").iterator(chunk_size=500)):
        empresa = mensal.colaborador.empresa
        abertos[empresa.pk, mensal.mes, mensal.ano].append(mensal)

    agora = timezone.now()
    agregados = defaultdict(set)

    for (empresa_id, mes, ano), mensais in abertos.items():
        if competencia_entregue(empresa_id, mes, ano):
            continue
        empresa = mensais[0].colaborador.empresa
        fim_atual = janela_atual(timezone.localdate(agora), empresa)[1]
        recorte = "corrente" if (mes, ano) == (fim_atual.month, fim_atual.year) else "demais"
        ids = {mensal.colaborador_id for mensal in mensais}
        universo = set(universo_da_competencia(mes, ano, empresa_id)
                       .filter(pk__in=ids).values_list("pk", flat=True))
        for mensal in mensais:
            chave = mensal.pk, mensal.colaborador_id
            agregados["abertos_sem_txt", recorte].add(chave)
            if mensal.colaborador_id not in universo:
                continue
            agregados["no_universo_do_recalculo", recorte].add(chave)
            lido = fechamento_lido(mensal.colaborador, mes, ano, agora=agora)
            if lido is None:
                agregados["sem_resposta_do_leitor", recorte].add(chave)
                continue
            itens = classificar_export(empresa, mes, ano, fechamentos=[lido])
            travas = {item["colaborador_id"]: item["travas_aprovacao"] for item in itens}
            if not set(travas[mensal.colaborador_id]).difference(IGNORA_NO_SELECIONADO):
                agregados["aptos_tambem_no_post_individual", recorte].add(chave)

    saida = {}
    for classe in ("abertos_sem_txt", "no_universo_do_recalculo",
                   "sem_resposta_do_leitor", "aptos_tambem_no_post_individual"):
        corrente = agregados[classe, "corrente"]
        demais = agregados[classe, "demais"]
        saida[classe] = {
            "corrente": resumir(corrente),
            "demais": resumir(demais),
            "total": resumir(corrente | demais),
        }
    return {"exposicao": saida, "historico_observado": historico}


logging.disable(logging.CRITICAL)
try:
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        with connection.cursor() as cursor, transaction.atomic(durable=True):
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute(
                "SELECT current_user, current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cursor.fetchone() != ("leitor", "saas_hasner", "juliani", "on"):
                raise RuntimeError("envelope divergente")
            resultado = medir()
except Exception:
    print('{"sonda_incompleta": 1}')
    raise SystemExit(1) from None
print(json.dumps(resultado, sort_keys=True))
```

## B. CENSO FECHADO

O recorte cobre `status`, `aprovado_por_id`, `aprovado_em` e `observacao`, que o recálculo pode repor, mais as rubricas, os campos do previsto e os carimbos `previsto_em`, `derivado_em` e `atualizado_em`, que a aprovação integral pode repor ou avançar. `DiaPago` entra na prova da lavra conjunta. `app/ponto/models.py:415` · `app/ponto/models.py:417` · `app/ponto/models.py:437` · `app/ponto/models.py:469` · `app/ponto/models.py:476` · `app/ponto/services/fechamento.py:1417`

### Leitores

| Leitor | Campos e efeito |
|---|---|
| Modelo e escritor mensal | O modelo compara o `status` persistido com o pretendido. O recálculo lê a instância, escolhe o ramo pelo `status`, e o modo de leitura copia também os campos de fato. `app/ponto/models.py:502` · `app/ponto/services/fechamento.py:1153` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:2088` |
| Admin operacional do Ponto | Painel, lista paginada, tela mensal e botões de aprovar, reavaliar e reabrir leem a linha, o estado ou o lido. O painel exibe a data de aprovação. `app/ponto/views.py:1012` · `app/ponto/views.py:1102` · `app/ponto/views.py:1159` · `app/ponto/views.py:1181` · `app/ponto/views.py:1294` · `app/ponto/views.py:1435` · `app/ponto/views.py:1465` · `app/ponto/views.py:1494` · `app/templates/ponto/_fech_linha.html:2` · `app/templates/ponto/partials/painel_fechamento.html:43` |
| Admin Django | O cadastro local de `ModelAdmin` do Ponto contém Batida, Justificativa, Importação AEJ, AlertaGeofence e Ausência. Registro direto do mensal em outro admin ou instalação: **[nao verificado]**. `app/ponto/admin.py:11` · `app/ponto/admin.py:18` · `app/ponto/admin.py:25` · `app/ponto/admin.py:30` · `app/ponto/admin.py:37` |
| Folha, TXT, rescisão, retrato | A geração consulta `aberto`/`aprovado`, elegibilidade e turnos abertos gravados. O montador usa a faixa de status e as rubricas. O juiz de aprovação usa os dados do mensal recebido. Rescisão lê o saldo do último `aprovado`/`exportado`. Prontidão usa `previsto_em`; retrato consulta `atualizado_em`; certificação da exportação lê mensal e diária. `app/folha/views.py:156` · `app/folha/views.py:186` · `app/folha/export.py:799` · `app/folha/export.py:830` · `app/folha/export.py:898` · `app/folha/export.py:1176` · `app/folha/services/rescisao.py:71` · `app/folha/retrato_folha.py:1427` · `app/folha/porta_export.py:392` |
| Portas de competência, batida e chamados | O marco de aprovação usa `aprovado`/`exportado`; K6 consulta o TXT vigente. `competencia_fechada` lê o status do mensal no seu recorte e alimenta registro de batida, flip, plantio e cron de foto de folgas. A medição do passivo lê também o estado `exportado`. `app/ponto/services/fechamento.py:1842` · `app/folha/export.py:668` · `app/ponto/janelas.py:87` · `app/ponto/registro_batida.py:208` · `app/ponto/services/flip_batida.py:43` · `app/chamados/services/materializacao.py:948` · `app/escala/management/commands/lavrar_foto_folgas.py:95` · `app/chamados/management/commands/medir_passivo_slot_celula.py:134` |
| Rubricas e frescor fora do Ponto | Detalhe do colaborador, dashboard, cartão e relatórios, ranking de HE, painel de inteligência e foto E4B consomem o mensal ou seu equivalente lido. `app/colaboradores/services/detalhe.py:115` · `app/core/views.py:418` · `app/relatorios/cartao_pela_celula.py:51` · `app/relatorios/cartao_pela_celula.py:238` · `app/relatorios/views.py:74` · `app/relatorios/views.py:145` · `app/folha/services/ranking_he.py:206` · `app/inteligencia/views.py:360` · `app/chamados/services/foto_e4b.py:339` |
| Comandos e crons leitores | `pre_fechamento` lê os marcos; `calcular_scores` e `gerar_alertas` leem o mensal para seus próprios resultados. Estão na grade. `materializar_turnos` também lê os marcos. `projecoes_vencidas` consulta `derivado_em`. `lavrar_status_competencia` verifica o estado de competência por sua própria porta. `app/folha/management/commands/pre_fechamento.py:74` · `app/inteligencia/management/commands/calcular_scores.py:91` · `app/inteligencia/management/commands/gerar_alertas.py:122` · `app/config/crons.py:438` · `app/config/crons.py:447` · `app/config/crons.py:800` · `app/ponto/management/commands/materializar_turnos.py:37` · `app/ponto/services/fechamento.py:2049` · `app/ponto/management/commands/lavrar_status_competencia.py:13` |
| Foto, comparação e perícia | `carimbo_gravado`, hash e valores da REGEN, Pauta pago × devido, simulação, DIFF de frota/calculador/janela HE, checagens de lavratura e snapshots de reversão leem colunas do mensal. O hash da REGEN e a foto de `carimbo_gravado` excluem autor e data de aprovação. `app/ponto/management/commands/carimbo_gravado.py:29` · `app/ponto/management/commands/carimbo_gravado.py:53` · `app/ponto/portas/regen_exportada.py:37` · `app/ponto/portas/regen_exportada.py:71` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:124` · `app/folha/management/commands/simular_folha.py:107` · `app/ponto/services/diff_frota.py:77` · `app/ponto/management/commands/diff_calculador.py:126` · `app/ponto/management/commands/diff_janela_he.py:77` · `app/ponto/management/commands/lavrar_dias_pagos.py:121` · `bin/snapshot_relavratura_10_2026.py:29` · `bin/snapshot_o263_comp10.py:54` |

### Escritores

| Escritor | Campos, portas e disparos |
|---|---|
| Recálculo mensal | Cria aberto ou atualiza linha existente. `save()` integral no ramo aberto; colunas calculadas e carimbos de lavra/toque no `update()` do outro ramo. Entram o POST Recalcular, o POST Gerar TXT, o comando `recalcular_fechamento --apply` e a REGEN. `app/ponto/services/fechamento.py:1165` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1386` · `app/ponto/views.py:1276` · `app/folha/views.py:181` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/portas/regen_exportada.py:274` |
| Eventos que chegam ao recálculo | Batida aceita ou excluída, revisão de batida, célula, decisões e revogações de HE, folga ou complemento validado, revisão de chamados e passivo chegam ao mesmo escritor. Na grade, `gerar_celulas` chega pela porta de célula e `lavrar_he_pendente --apply` pode chegar pela revogação. `recalcular_fechamento` figura como comando sob demanda. Instalação efetiva dos crons em produção **[nao verificado]**. `app/ponto/registro_batida.py:254` · `app/ponto/registro_batida.py:404` · `app/ponto/registro_batida.py:431` · `app/ponto/portas/celula.py:1396` · `app/ponto/portas/celula.py:1546` · `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/chamados/services/validacao.py:635` · `app/chamados/services/validacao.py:816` · `app/chamados/reconciliador.py:1650` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/services/fechamento.py:2195` · `app/config/crons.py:467` · `app/config/crons.py:1234` · `app/config/crons.py:1691` |
| Aprovação | Individual escreve a instância inteira e avança o toque via `auto_now`. Lote e Gerar TXT escrevem os três campos do carimbo, com `observacao` quando fornecida pelo lote. Ambos os chamadores de lote filtram `aberto` no ato do `UPDATE`. `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:484` · `app/ponto/services/fechamento.py:1590` · `app/ponto/views.py:1386` · `app/folha/views.py:215` |
| Reabertura | Individual limpa os três campos com `update_fields`. Reavaliar vazios limpa em lote após o filtro da view. Reabrir período limpa os três e avança `atualizado_em` nos aprovados do período. `app/ponto/views.py:1447` · `app/ponto/views.py:1476` · `app/ponto/views.py:1567` · `app/ponto/services/fechamento.py:1611` · `app/ponto/services/fechamento.py:1616` · `app/ponto/services/fechamento.py:1755` |
| Invalidação, reparo e exclusão | Vínculo invalida `previsto_em`; justificativa, ausência e célula alcançam a invalidação de `derivado_em`; ambos avançam o toque. REGEN exata repõe previsto e toque. `restaurar_fechamento` atualiza campos solicitados e pode repor colunas do recorte. A exclusão de usuário pode limpar a FK do aprovador via `SET_NULL`, inclusive na via administrativa de usuário. O reset de ensaio apaga linhas pela porta. `app/escala/signals.py:146` · `app/ponto/services/justificativa.py:242` · `app/ponto/services/ausencia.py:233` · `app/ponto/portas/celula.py:131` · `app/ponto/services/fechamento.py:1954` · `app/ponto/services/fechamento.py:2001` · `app/ponto/portas/regen_exportada.py:177` · `app/ponto/services/fechamento.py:1696` · `app/ponto/models.py:476` · `app/config/settings/base.py:10` · `app/ponto/services/fechamento.py:2115` · `app/ponto/management/commands/zerar_dados_operacionais.py:92` |
| Outros comandos e scripts com escrita | `simular_folha --recalcular`, `folga_que_sumiu`, `desvio_o68b`, `diff_reclassificar_partido`, `celula_veredito_velho`, `aplicar_09_corte_b`, `aplicar_09_he_intra`, `aplicar_janela_he_total` e instrumentos de medição que entram no escritor, inclusive os que revertem o ensaio. Os dois scripts de restauração da 10 escrevem rubricas diretamente e podem apagar mensais. `lavrar_dias_pagos` pede explicitamente somente leitura do mensal com lavra diária. `app/folha/management/commands/simular_folha.py:122` · `app/ponto/management/commands/folga_que_sumiu.py:70` · `app/ponto/management/commands/desvio_o68b.py:94` · `app/ponto/management/commands/desvio_o68b.py:197` · `app/ponto/management/commands/diff_reclassificar_partido.py:194` · `app/ponto/management/commands/diff_reclassificar_partido.py:285` · `app/ponto/management/commands/celula_veredito_velho.py:176` · `app/ponto/management/commands/aplicar_09_corte_b.py:230` · `app/ponto/management/commands/aplicar_09_he_intra.py:147` · `app/ponto/management/commands/aplicar_janela_he_total.py:138` · `app/ponto/management/commands/plano_b_no_dinheiro.py:110` · `app/ponto/management/commands/medir_p95_juiz_unico.py:62` · `bin/restore_relavratura_10_2026.py:81` · `bin/restore_o263_comp10.py:50` · `app/ponto/management/commands/lavrar_dias_pagos.py:108` |

## C. Matriz e código pela porta real

| Caso | Resposta da regra e asserção |
|---|---|
| C1. Sem mensal → Recalcular | Cria uma linha aberta, com cifras e lavra diária correspondentes. Controle de criação. `app/ponto/models.py:490` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1426` |
| C2. Recálculo lê aberto → individual confirma → recálculo confirma | Preserva status, autor e instante já confirmados, junto com as cifras novas. RED esperado na base pela perda do carimbo. `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fech

[truncado em 20000 de 42490 caracteres]

## 17/12 14:42 · sessao e7c483d036dd · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: selar as três recusas na origem | onde: bin/rc_sem_colher.py:637

### 1. Mesmo recibo, outro `lanca.sh` — bloqueia

**Porta.** A sessão escreve e pode sobrescrever `lanca.sh` pelos dois `cat >` do roteiro. A cópia também registra uma troca de comando num lançador ainda por rodar. Para mudar o destino de um gatilho, a sessão pode republicar `PROXIMO.md` diretamente ou usar `colher_rc.py`, cujo veto à substituição depende de o plano anterior ainda ter passo utilizável. O terceiro escritor do plano é `_enc_grava`, de `--encadeia`, que referencia lançadores já preparados e só arma sobre o `construindo` da própria volta. O caso do mesmo recibo com outro destino cabe na porta de colheita porque o legado trava o par anterior e deixa o novo par elegível. `app/docs/MODO-CHAT-CODEX.md:24`, `app/docs/MODO-CHAT-CODEX.md:43`, `app/docs/RELATO.md:500`, `app/docs/RELATO.md:553`, `bin/colher_rc.py:130`, `bin/colher_rc.py:170`, `bin/codex_pergunta.sh:593`, `bin/codex_pergunta.sh:599`, `bin/codex_pergunta.sh:1057`, `bin/rc_sem_colher.py:637`

**Decisão.** Bloqueia pela porta de publicação e pelo dado dos 16 pares PID único sem `FIM`. `aberta` exclui o legado do índice da obra, `_reservado` consulta o par exato e `consumiu` aceita a hora do `LANCADO` legado como prova para o plano armado. A ocorrência exata no host é [nao verificado]. **Medir:** entre os 16 pares, algum `PROXIMO.md` passou a apontar o mesmo gatilho e a mesma identidade de `r.rc` para outro `lanca.sh`? Para cada caso, qual porta publicou, quais eram os dois caminhos e quais eram o mtime do recibo e a hora do `LANCADO`? `x_5_principio.txt:4`, `x_2_brief.md:34`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:487`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:787`

**Cura e RED.** Em `Acorda._proximo_passo`, procure o `LANCADO` legado sem `FIM` pelo caminho do **gatilho**, antes de oferecer `Pendencia`. Se a trilha não permite distinguir o recibo atual do já disparado, registre a devolução pelo caminho existente de `devolvidos` e recuse o GO. Em `consumiu`, no ramo do plano armado, exija vínculo com o recibo para calá-lo. No selo, preserve o mesmo `r.rc` e troque só o lançador para outro caminho que execute o mesmo elo. Exija zero GO e devolução. Depois publique um verde novo no caminho antigo com mtime anterior ao `LANCADO` legado e exija que o juiz o mostre. Use outro caminho de gatilho como controle elegível. `bin/rc_sem_colher.py:547`, `bin/rc_sem_colher.py:681`, `bin/rc_sem_colher.py:737`, `bin/rc_sem_colher.py:774`, `bin/rc_sem_colher.py:1089`, `bin/tests/test_colher_rc.sh:1291`

### 2. Pasta registrada difere da pasta travada — bloqueia por dúvida

**Porta.** A lease em questão é a de `logs/<OBRA>/<etapa>`, passada como `lanca.parent` ao titular. A cópia documenta criação de `wt-*` por `git worktree add`, mudança de nome pela sessão com `git worktree move` depois de `PRE_CHECK` e descarte por `git worktree remove` sob `flock`. A limpeza da suíte remove apenas pontos de montagem vazios em `app/<nome>`. O rename com retorno da retenção atua em `~/codex_ws/<hash>`. Nenhuma dessas portas da cópia faz a sequência A→B→A **na pasta da etapa**. O único escritor dessa troca encontrado na etapa é o selo, que faz uma troca após a admissão. `bin/rc_sem_colher.py:519`, `bin/acorda.py:264`, `app/docs/MODO-CHAT-CODEX.md:19`, `app/docs/RELATO.md:6465`, `app/docs/RELATO.md:6467`, `bin/codex_pergunta.sh:1139`, `bin/suite.sh:63`, `bin/suite.sh:75`, `bin/retencao_disco.py:308`, `bin/retencao_disco.py:530`, `bin/tests/test_colher_rc.sh:1229`

**Decisão.** A ausência ficou demonstrada para as portas acima. A operação manual sobre `logs/` e o script externo do despertador ficam [nao verificado]. Sem fechar essas portas, a dúvida bloqueia. **Medir:** qual comando da sessão, do despertador ou da manutenção pode mover, substituir e devolver ao mesmo caminho uma pasta `logs/<OBRA>/<etapa>` entre o primeiro `lstat` e o GO? Para uma ocorrência, trazer caminho canônico, comando e `dev:ino` no primeiro `lstat`, no descritor do titular durante `CONFERE` e imediatamente antes do GO. `x_5_principio.txt:4`, `app/config/crons.py:345`, `bin/acorda.py:563`, `bin/acorda.py:582`, `bin/codex_admissao.py:276`, `bin/codex_admissao.py:294`

**Cura e RED.** Em `acorda._admissao`, leve o `dev:ino` esperado no `CONFERE` que já existe. Em `codex_admissao.titular`, faça o aceite da ACORDA depender do `fstat(fd_wt)` coincidir com esse valor e com o caminho. Grave na reserva a identidade que o titular confirmou. Reconfira o caminho contra o mesmo descritor antes de subir o executor. Divergência antes da reserva recusa a admissão e deixa o recibo para a sessão pelo juiz existente. Divergência no GO usa a resposta já tratada como `SEM_GO`. O RED sincroniza A→B→A com o titular real, mantendo igual o texto do lançador, e exige recusa sem executor e sem `FIM` de morte. Cubra também a troca após `CONFERE`, que deve dar `SEM_GO`, e a pasta estável, que deve dar um único GO. O titular está na lista fechada e entra pelo rito pétreo. `bin/acorda.py:275`, `bin/acorda.py:518`, `bin/acorda.py:588`, `bin/acorda.py:601`, `bin/acorda.py:605`, `bin/rc_sem_colher.py:830`, `bin/codex_admissao.py:207`, `bin/codex_admissao.py:288`, `bin/codex_pergunta.sh:297`, `CLAUDE.md:301`

### 3. Baixa de reserva f2 sem inode — bloqueia

**Porta.** O escritor histórico é `acorda._passagem` da f2. O lado base do diff monta `publicação identidade papel`, grava `RESERVADO` com esses três campos e depois grava `LANCADO` com executor e leitor. Na candidata, o único `RESERVADO` executável encontrado acrescenta o inode antes de gravar. A entrada periódica declarada é `acorda.py --uma-vez`. A baixa da candidata aceita a tentativa f2 aberta, tenta a lease do caminho atual e só procura a lease deslocada em `/proc/locks` se a reserva tem o quarto campo. `bin/acorda.py:496`, `bin/acorda.py:509`, `bin/acorda.py:521` (lado base de `x_4_diff.patch`), `bin/acorda.py:570`, `bin/acorda.py:588`, `bin/acorda.py:601`, `app/config/crons.py:346`, `bin/acorda.py:480`, `bin/acorda.py:489`, `bin/acorda.py:498`

**Decisão.** Bloqueia pelo escritor histórico e pela baixa que aceita seu formato, com a presença desse formato misto no host [nao verificado]. O dado dos 16 pares comprova `LANCADO` PID único. **Medir:** quantas últimas tentativas por par têm `RESERVADO` de três campos, `LANCADO` de quatro ou cinco campos na mesma geração e nenhum `FIM` ou `SEM_GO`? Para cada uma, qual versão escreveu a reserva e há prova do inode original ou de lease herdada ainda viva? `x_5_principio.txt:4`, `x_2_brief.md:34`, `bin/rc_sem_colher.py:381`, `bin/rc_sem_colher.py:390`, `bin/acorda.py:498`

**Cura e RED.** Em `_baixa_manual`, sob `lanca.lock`, recuse com rc 1 e motivo explícito se a reserva aberta não traz `dev:ino` válido. Faça isso antes de abrir a pasta atual ou escrever `FIM`. No RED, use o formato f2, executor e leitor mortos e um descendente segurando a lease da pasta movida, com substituta livre no caminho. Exija rc 1, trilha idêntica e tentativa ainda aberta. Use a reserva com quatro campos como controle de baixa após soltar a lease original. `bin/acorda.py:476`, `bin/acorda.py:483`, `bin/acorda.py:489`, `bin/acorda.py:502`, `bin/acorda.py:629`, `bin/tests/test_colher_rc.sh:1243`, `bin/tests/test_colher_rc.sh:1269`

Identidade Git da cópia no hash pedido e execução dos RED [nao verificado]. Fila de cinco itens herdada do laudo. `x_1_laudo_f3b.md:1`

## CENSO FECHADO

**Leitores**

- Plano e lançador na ACORDA, com nova leitura antes da reserva. `bin/acorda.py:42`, `bin/acorda.py:101`, `bin/rc_sem_colher.py:519`, `bin/rc_sem_colher.py:825`
- Trilha, vínculo de recibo, deduplicação, consumo e devolução à sessão. `bin/rc_sem_colher.py:356`, `bin/rc_sem_colher.py:547`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:774`, `bin/rc_sem_colher.py:1089`, `bin/disjuntor.py:4019`
- Colheita antes de publicar o plano. `bin/rito.py:43`, `bin/colher_rc.py:113`, `bin/colher_rc.py:130`
- Titular, conferência de inode, reconciliação, leitor de `FIM` e baixa. `bin/codex_admissao.py:179`, `bin/codex_admissao.py:194`, `bin/acorda.py:377`, `bin/acorda.py:419`, `bin/acorda.py:456`, `bin/acorda.py:480`
- Selos da trilha e das três fronteiras. `bin/tests/test_acorda.sh:175`, `bin/tests/test_rc_sem_colher.sh:1139`, `bin/tests/test_colher_rc.sh:1215`, `bin/tests/test_colher_rc.sh:1243`, `bin/tests/test_colher_rc.sh:1291`

**Escritores**

- Sessão para `lanca.sh` e `PROXIMO.md`, mais `colher_rc` e `--encadeia` para `PROXIMO.md`. `app/docs/MODO-CHAT-CODEX.md:24`, `app/docs/MODO-CHAT-CODEX.md:43`, `app/docs/RELATO.md:500`, `bin/colher_rc.py:170`, `bin/codex_pergunta.sh:611`
- Sessão para criação, mudança de nome e descarte de `wt-*`. A retenção renomeia cópias de leitura sob `codex_ws`. Escritor da troca A→B→A na pasta da etapa em produção [nao verificado]. `app/docs/MODO-CHAT-CODEX.md:19`, `app/docs/RELATO.md:6465`, `bin/codex_pergunta.sh:1139`, `bin/retencao_disco.py:308`, `bin/retencao_disco.py:530`
- `_passagem` da f2 para a reserva de três campos e `_passagem` da candidata para `RECUSA`, `SHA_PLANO`, `RESERVADO`, `SEM_GO` e `LANCADO`. Leitor, reconciliação e baixa escrevem `FIM`. `bin/acorda.py:509` (lado base de `x_4_diff.patch`), `bin/acorda.py:580`, `bin/acorda.py:600`, `bin/acorda.py:605`, `bin/acorda.py:612`, `bin/acorda.py:379`, `bin/acorda.py:446`, `bin/acorda.py:502`

**DECISOES:**

1. Recusar repetição ambígua pelo gatilho legado e devolver o verde cujo consumo carece de vínculo. Selar troca de lançador com o mesmo recibo e recibo novo com relógio recuado. `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:774`, `bin/tests/test_colher_rc.sh:1291`
2. Vincular a reserva ao descritor confirmado pelo titular e recusar a troca antes de subir o executor. Selar A→B→A e a troca no GO pelo rito pétreo. `bin/acorda.py:275`, `bin/acorda.py:601`, `bin/codex_admissao.py:276`, `bin/codex_admissao.py:294`, `CLAUDE.md:301`
3. Recusar baixa sem identidade da pasta reservada. Selar a lease herdada no diretório movido com uma linha f2. `bin/acorda.py:483`, `bin/acorda.py:498`, `bin/tests/test_colher_rc.sh:1243`

perguntas de lei: 0 (`x_5_principio.txt:4`)

## 17/12 14:42 · sessao 7f084a46ff72 · O317 · censo · origem=Code

RESUMO: achado | proximo: registrar o RED do comando com commit real e uma lavra por pessoa e competência | onde: app/ponto/portas/regen_exportada.py:274

## A. ENTRADA-DE-OBRA

**Já faz duas lavras? O caminho existe na cópia.** O comando agrupa por pessoa e competência. Uma batida nova planta pelo escritor oficial e agenda o mensal no `on_commit`. Se a competência foi entregue e o lote registrou plantio, o mesmo ato chama a REGEN, que recalcula antes do commit. Fora da GUARDA, os dois caminhos chegam ao mesmo escritor de mensal e `DiaPago motor`. A segunda passagem pode substituir as mesmas linhas mesmo quando o valor fica igual. Dobro de pagamento e ocorrência efetiva em produção [nao verificado]. `app/chamados/management/commands/materializar_passivo_validado.py:113` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:526` · `app/ponto/registro_batida.py:223` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1425` · `app/ponto/services/fechamento.py:2195`

**Diferença entre o laudo e a cópia.** Nesta cópia, a REGEN chama `regenerar_celulas_vinculo` sem `apos_julgar`. Se a célula muda, ela também pode pedir o mensal. Com cobrança viva, a porta pode encaminhar o pedido pelo evento durável da célula. O RED precisa contar lavras efetivas de qualquer desses caminhos. A ocorrência desse disparo adicional no dado fornecido [nao verificado]. `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/celula.py:265` · `app/ponto/portas/celula.py:454` · `app/ponto/portas/celula.py:565` · `app/chamados/reconciliador.py:1591`

**Quanto afeta?** O BACKLOG registra **121 perguntas em 64 mensais entregues** no recorte da PAR. O histórico da O317 registra **735 perguntas em exportadas** e um ensaio de **381 plantas e 638 recusas** no universo de **1.019**. São recortes diferentes. O número de colaboradores distintos entre os 64, o estoque atual e os números de mensais e colaboradores que efetivamente sofreram duas lavras estão [nao verificado]. A linha do BACKLOG dá a medida de exposição anotada. A trilha da REGEN guarda os dois hashes dessa porta, enquanto o evento registra `processados` em log e a diária guarda a última lavra com rótulo genérico do escritor. Um snapshot do banco pode contar REGENs históricas e exposição atual. Para contar incidentes consumados, falta correlação histórica entre as duas lavras do mesmo ato, inclusive quando a segunda preservou o hash. `app/docs/BACKLOG.md:1808` · `app/docs/BACKLOG.md:3337` · `app/ponto/portas/regen_exportada.py:293` · `app/ponto/services/fechamento.py:1462` · `app/ponto/services/fechamento.py:2202` · `app/ponto/services/dia_pago.py:393`

**Cabe na origem? Sim.** A porta do lote já conhece o ato, o titular, a competência e os plantios aceitos. Um aviso ajuda a medir o problema. A trava existente ajuda a serializar atos concorrentes. A unicidade exige que o próprio ato atribua a lavra de cada chave a um único caminho. Entra como fatia da O317, seguindo o requisito de RED pela porta real e a classificação de mão única. `CLAUDE.md:159` · `CLAUDE.md:233` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:515` · `app/ponto/services/fechamento.py:2185` · `app/docs/BACKLOG.md:3337`

### Sonda de leitura

Executar futuramente sobre uma sessão `juliani` já provisionada com a role `leitor`, usando o código desta cópia. O envelope do repositório monta o `app/` em leitura, mas o próprio wrapper provisiona permissões e grava trilha. Para uma execução sem criar ou editar arquivo algum, usar a sessão leitora já existente e passar o bloco inline. O script emite só agregados. Ele usa o universo inteiro do classificador e permite recortar pela competência da empresa. Mede exposição de hora avulsa e conta à parte candidatos `data_hora`, que têm outro ramo no escritor. O filtro é uma prévia: a admissão final depende da conferência sob trava, do juiz pós-plantio e da geometria do dia. Execução e resultado [nao verificado]. `bin/sonda_leitura.sh:28` · `bin/sonda_leitura.sh:232` · `bin/sonda_leitura.sh:245` · `app/chamados/services/vigia_carimbo.py:82` · `app/chamados/services/materializacao.py:996` · `app/chamados/services/materializacao.py:2202` · `app/chamados/services/passivo_validado.py:439` · `app/chamados/services/passivo_validado.py:626`

```python
import io
import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from functools import lru_cache

from django.db import connection, transaction

from chamados.juizes import pergunta_respondida
from chamados.models import DecisaoPergunta
from chamados.services.materializacao import (
    _batidas_na_janela_do_plantio,
    _competencia_que_barra,
    _dia_do_plantio,
    _estado_pelo_derivador,
)
from chamados.services.passivo_validado import (
    MOTIVO,
    _competencia,
    _dia_admitido_no_lote,
)
from chamados.services.vigia_carimbo import classificar
from core.models import LogAuditoria
from folha.export import competencia_entregue
from ponto.models import FechamentoMensal
from ponto.registro_batida import colisoes_tipo_oposto
from ponto.services.fechamento import GUARDA_COMPETENCIA, universo_da_competencia

# Vazio = todas. Para reproduzir o recorte do anexo, {(11, 2026), (12, 2026)}.
COMPETENCIAS = set()
PREFIXO = re.compile(r"^REGEN-EM-EXPORTADA competencia (\d{2})/(\d{4}),")


def totais(chaves):
    return {"mensais": len(chaves), "colabs": len({cid for cid, _, _ in chaves})}


def contar():
    entregue = lru_cache(None)(competencia_entregue)

    @lru_cache(None)
    def no_universo(empresa, cid, mes, ano):
        return universo_da_competencia(mes, ano, empresa).filter(pk=cid).exists()

    grupos = defaultdict(set)
    recusas = Counter()
    for p, classe, slot in classificar(com_slot=True):
        if classe != "sem_plantio_nenhum":
            continue
        composta = DecisaoPergunta.composta(p)
        if composta.validada_em is None or not pergunta_respondida(composta):
            recusas["sem_anuencia_e_validacao_vigentes"] += 1
            continue
        c = p.disputa.colaborador
        dia, veto = _dia_admitido_no_lote(p, _dia_do_plantio(p, slot.ts), slot)
        if veto or dia is None:
            recusas["ancora_ou_dia_recusado"] += 1
            continue
        mes, ano = _competencia(dia, c.empresa)
        if COMPETENCIAS and (mes, ano) not in COMPETENCIAS:
            continue
        if not entregue(c.empresa_id, mes, ano):
            continue
        chave = (c.pk, mes, ano)
        if (mes, ano) in GUARDA_COMPETENCIA:
            grupos["entregue_guardada"].add(chave)
            continue
        if _competencia_que_barra(c, (slot.ts, p), perguntas=(p,)):
            recusas["veto_k6_ou_f6"] += 1
            continue
        existente, retratada = _batidas_na_janela_do_plantio(c, slot.ts, slot.tipo)
        _, opostas = colisoes_tipo_oposto(c, slot.ts, slot.tipo, com_batidas=True)
        if existente is not None or retratada or opostas:
            recusas["sem_plantio_novo_no_slot"] += 1
            continue
        if not no_universo(c.empresa_id, c.pk, mes, ano):
            recusas["fora_do_universo_do_mensal"] += 1
            continue
        if p.tipo_resposta != "hora":
            grupos["data_hora_a_conferir"].add(chave)
            continue
        if _estado_pelo_derivador(p.disputa, p)["estado"] != "aplicavel":
            recusas["derivador_de_hora_recusou"] += 1
            continue
        status = FechamentoMensal.objects.filter(
            colaborador_id=c.pk, mes=mes, ano=ano,
        ).values_list("status", flat=True).first()
        if status in (None, "aberto"):
            grupos["hora_avulsa_exposta"].add(chave)
            grupos["mensal_existente" if status else "mensal_a_criar"].add(chave)

    historico = set()
    atos_regen = 0
    trilhas = LogAuditoria.objects.filter(
        modelo="FechamentoMensal", acao="regen_em_exportada",
        descricao__contains=MOTIVO[:200], objeto_id__isnull=False,
    ).values_list("objeto_id", "descricao")
    for cid, descricao in trilhas.iterator(chunk_size=500):
        m = PREFIXO.match(descricao)
        if m:
            mes, ano = map(int, m.groups())
            if not COMPETENCIAS or (mes, ano) in COMPETENCIAS:
                historico.add((cid, mes, ano))
                atos_regen += 1

    return {
        "exposicao_hora_avulsa": totais(grupos["hora_avulsa_exposta"]),
        "exposicao_mensal_existente": totais(grupos["mensal_existente"]),
        "exposicao_mensal_a_criar": totais(grupos["mensal_a_criar"]),
        "data_hora_a_conferir": totais(grupos["data_hora_a_conferir"]),
        "entregues_guardadas_triadas": totais(grupos["entregue_guardada"]),
        "perguntas_em_recortes_de_recusa": dict(recusas),
        "historico_com_trilha_regen_o317": {**totais(historico), "atos": atos_regen},
        "historico_dupla_lavra_confirmada": {
            "mensais": None, "colabs": None, "estado": "[nao verificado]",
        },
    }


logging.disable(logging.CRITICAL)
try:
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        with transaction.atomic(durable=True):
            with connection.cursor() as cur:
                cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cur.execute(
                    "SELECT current_user, current_database(), current_schema(), "
                    "current_setting('transaction_read_only')"
                )
                if cur.fetchone() != ("leitor", "saas_hasner", "juliani", "on"):
                    raise RuntimeError("envelope divergente")
            resultado = contar()
except Exception:
    print(json.dumps({"sonda_incompleta": 1}))
    raise SystemExit(1) from None

print(json.dumps(resultado, sort_keys=True))
```

Para preencher o histórico confirmado, usar somente trilha preexistente que identifique **o mesmo ato**, a mesma pessoa e competência, uma lavra efetiva da REGEN e uma lavra efetiva de evento após o commit daquele ato. Agrupar primeiro por ato e chave, depois contar chaves distintas e pessoas distintas. Preservar `null` sem essa correlação. Proximidade de horário, Pauta de diferença e hash igual são insuficientes. A disponibilidade dessa trilha [nao verificado]. `app/ponto/portas/regen_exportada.py:293` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2202` · `app/ponto/services/fechamento.py:2216`

## B. CENSO FECHADO

O fechamento do censo é pela cadeia B1: resposta/validação e lastro, criação e alteração da batida, célula e despacho, competência entregue e estado do mensal, mensal/diária gravados, Pauta e trilha do ato. Os pontos abaixo identificam as portas e seus consumidores diretos na cópia. Instalação efetiva dos crons, acessos manuais ao banco e árvores das obras em voo [nao verificado]. `app/chamados/services/passivo_validado.py:354` · `app/chamados/services/passivo_validado.py:515` · `app/ponto/services/fechamento.py:627` · `app/config/crons.py:945`

**Leitores**

| Superfície | Leitores |
|---|---|
| Resposta, validação, via e lastro | `DecisaoPergunta.composta`, classificador do passivo, testemunha do fio do admin, conferência do lote sob trava. O classificador também alimenta `vigiar_carimbo_sem_registro` e o vigia de fio morto. `app/chamados/models.py:5003` · `app/chamados/services/vigia_carimbo.py:65` · `app/chamados/services/materializacao.py:968` · `app/chamados/services/passivo_validado.py:490` · `app/chamados/management/commands/vigiar_carimbo_sem_registro.py:63` · `app/chamados/services/vigia_fio.py:309` · `app/config/crons.py:1894` |
| Batida, célula, vínculo e dias atingidos | Django admin de Batida, dedup e colisão, juiz de dias do save, geometria do lote, regeneração por vínculo do dia, evento da batida e evento da célula. `app/ponto/admin.py:11` · `app/ponto/registro_batida.py:186` · `app/ponto/registro_batida.py:213` · `app/ponto/turnos.py:3281` · `app/chamados/services/passivo_validado.py:606` · `app/ponto/portas/regen_exportada.py:233` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/celula.py:1387` |
| Entrega, status e GUARDA | Juiz K6 lê o TXT vigente e sua invalidação. F6 lê estado dos mensais do dia de turno e do instante. Lote, escritor, tela e POST do TXT leem esses estados pelas respectivas portas. `app/folha/export.py:668` · `app/ponto/janelas.py:87` · `app/chamados/services/passivo_validado.py:438` · `app/ponto/services/fechamento.py:1827` · `app/ponto/services/fechamento.py:1867` · `app/ponto/views.py:1159` · `app/folha/views.py:156` |
| Mensal e diária | REGEN e Pauta pago × devido, TXT e sua porta, retificação parcial da O317, retrato, espelho/cartão/calendário, ranking e inteligência. Leituras de diagnóstico incluem `carimbo_gravado`, `diff_frota` e os comandos que conferem ou reconstroem diária. `app/ponto/portas/regen_exportada.py:62` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:101` · `app/folha/export.py:832` · `app/folha/porta_export.py:74` · `app/chamados/management/commands/materializar_passivo_validado.py:291` · `app/folha/retrato_folha.py:1171` · `app/ponto/views.py:1015` · `app/relatorios/cartao_pela_celula.py:238` · `app/colaboradores/services/calendario.py:411` · `app/folha/services/ranking_he.py:202` · `app/inteligencia/resumo.py:36` · `app/ponto/management/commands/carimbo_gravado.py:53` · `app/ponto/services/diff_frota.py:62` · `app/ponto/management/commands/lavrar_dias_pagos.py:73` |
| Pauta, trilha e vigias do gravado | O passivo consulta a cabeça da Pauta para idempotência. `medir_ramo_slot_celula` lê trilhas de Batida. O vigia de TXT compara com o vigente; o retrato de folha vem na mesma cadeia de crons. `app/chamados/services/passivo_validado.py:178` · `app/chamados/management/commands/medir_ramo_slot_celula.py:173` · `app/folha/management/commands/vigiar_txt_dominio.py:52` · `app/config/crons.py:1729` · `app/config/crons.py:1769` |

**Escritores e entradas que os acionam**

| Estado | Escritores e portas |
|---|---|
| Pergunta e validação | Declaração do colaborador, `validar_pergunta` e seu carimbo; carimbo de materialização, recusa e descarimbo nas portas da pergunta. Entradas do admin de negócio pelo card/fio/ação da disputa; comandos `validar_classe_a`, `backfill_fio_morto_e4b` e lote O317. O lote e o laço do admin compartilham `_materializar_uma`. `app/chamados/services/declaracao_texto.py:738` · `app/chamados/services/validacao.py:164` · `app/chamados/services/validacao.py:704` · `app/chamados/models.py:3671` · `app/chamados/models.py:3856` · `app/chamados/services/materializacao.py:1905` · `app/chamados/views.py:502` · `app/chamados/services/fio.py:941` · `app/chamados/services/acoes_disputa.py:146` · `app/chamados/management/commands/validar_classe_a.py:132` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:235` · `app/chamados/services/passivo_validado.py:617` |
| Batida e origem | `registrar_batida` cria; `anotar` liga `pergunta_origem`; portas de retratação, restauração e exclusão alteram a marca e têm efeitos próprios. Entram app/API, ajuste humano, regularização, veredito e os ramos `hora`/`data_hora` da materialização. O Django admin de Batida veda adicionar, mudar e apagar. `app/ponto/registro_batida.py:223` · `app/chamados/services/materializacao.py:1763` · `app/chamados/services/materializacao.py:1827` · `app/ponto/registro_batida.py:315` · `app/ponto/registro_batida.py:377` · `app/ponto/registro_batida.py:389` · `app/ponto/registro_batida.py:409` · `app/api/views_core.py:649` · `app/ponto/services/triagem_batida.py:699` · `app/chamados/services/regularizacao_ext.py:67` · `app/ponto/services/veredito_celula.py:490` · `app/ponto/admin.py:12` · `app/core/admin.py:59` |
| Célula e pedidos de mensal | REGEN chama a regeneração; a porta da célula julga, agenda ou entrega os dias ao chamador. A REGEN da cópia ainda pode passar pelo consumidor da célula. `gerar_celulas` e `consumir_eventos_celula` estão agendados; `reconciliar_chamados` e `reavaliar_ausencias_feriado` aparecem como vigias. `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/celula.py:265` · `app/ponto/portas/celula.py:454` · `app/ponto/portas/celula.py:565` · `app/chamados/reconciliador.py:1641` · `app/config/crons.py:429` · `app/config/crons.py:430` · `app/config/crons.py:467` · `app/config/crons.py:660` |
| Mensal e diária | `recalcular_fechamento_mes` grava mensal aberto ou atualiza cifras do já carimbado. `dia_pago.lavrar` substitui diária e ajuste; `retratar_exportada` complementa a projeção de grade. Entram REGEN, eventos de Batida/Célula/HE, POST Recalcular, comandos `recalcular_fechamento`, `lavrar_dias_pagos`, `apurar_furo_da_exportada` e `regen_previsto_exato`. O cron de HE pode chegar ao escritor por revogação. Aprovação, reabertura, restauração e invalidação têm escritores próprios para seus campos. `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/dia_pago.py:393` · `app/ponto/services/dia_pago.py:571` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/management/commands/lavrar_dias_pagos.py:108` · `app/ponto/services/dia_pago.py:710` · `app/ponto/management/commands/regen_previsto_exato.py:67` · `app/config/crons.py:1691` · `app/ponto/services/fechamento.py:1590` · `app/ponto/services/fechamento.py:1611` · `app/ponto/services/fechamento.py:1645` · `app/ponto/services/fechamento.py:1954` |
| TXT, Pauta e auditoria | `ExportacaoDominio.registrar` e `invalidar` escrevem a entrega pelo POST e pelo comando de regeração. O TXT parcial da O317 é arquivo e hash. A REGEN audita, o passivo escreve a Pauta própria e o evento pode publicar Pauta por movimento do gravado. A persistência da auditoria passa por `core.observ.evento`. O comando O317 está no catálogo de atos sob aval, fora da rotina de aplicação. `app/folha/models.py:143` · `app/folha/models.py:174` · `app/folha/views.py:105` · `app/folha/management/commands/regerar_txt_dominio.py:141` · `app/chamados/management/commands/materializar_passivo_validado.py:276` · `app/ponto/portas/regen_exportada.py:293` · `app/chamados/services/passivo_validado.py:538` · `app/ponto/services/fechamento.py:613` · `app/core/observ.py:152` · `app/config/crons.py:945` |

## C. Matriz de transições e RED

| Caso | Resposta pela regra e prova |
|---|---|
| C1. Entregue fora da GUARDA, mensal aberto, plantio novo | **Uma** lavra do mensal e **uma** do `DiaPago motor` ao fim do comando e dos callbacks. Uma trilha de REGEN e uma Pauta do ato. TXT vigente íntegro. RED principal de B1. `app/docs/LEIS.md:115` · `app/docs/LEIS.md:161` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/services/fechamento.py:2216` |
| C2. Dois dias aceitos no mesmo grupo livre | Duas batidas, uma lavra, zero REGEN. Nova execução sem fato novo acrescenta zero lavras. `app/docs/GLOSSARIO.md:30` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/vigia_carimbo.py:70` |
| C3. Mensal aprovado ou competência entregue sob GUARDA | F6 preserva o aprovado e recusa o plantio. A GUARDA preserva mensal e diária na competência protegida. Cada caminho tem seu próprio controle. `app/ponto/janelas.py:87` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1867` · `app/docs/LEIS.md:161` |
| C4. Rollback depois de plantar e passar pela REGEN | O banco volta ao estado anterior e o evento da batida não lavra depois do rollback. A recusa da REGEN também desfaz o plantio do par. `app/chamados/services/passivo_va

[truncado em 20000 de 39115 caracteres]

## 17/12 14:41 · sessao bb9b05ab9750 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: medir a comp 11 na sombra e rodar o controle 540/0/540 no banco de teste | onde: x_1_aval.txt:1 [nao verificado]

O item 2 do aval retira a espera pela PAR. Nesta obra ficam o desconto pré-assinalado, a indenização da pausa e a atribuição da indenização já apurada. O fecho oficial C9 e a HE por jornada saem do escopo. A medida da comp. 11 segue como condição para o construtor. O controle de troca de vínculo serve para encaminhar eventual divergência ao DP ou ao chat. [x_1_aval.txt:1] [app/docs/PROMPTS.md:3916] [app/docs/RELATO.md:1961]

## 1. Casos do contrato

**Régua aplicada.** Pela CLT art. 71 como registrada na cópia, acima de 6 h o piso geral é 60 min e acima de 4 h até 6 h é 15 min. O § 4º indeniza o intervalo suprimido com acréscimo de 50%. A L‑031 distingue a pausa sem batida, para a qual importa o cadastro, da pausa batida curta, que indeniza o déficit nas duas flags. O complemento admite 30 min quando há ajuste aplicável. A L‑032 rege o desconto e a L‑131 põe o déficit inteiro no período após o último vão reconhecido. A pausa daquele dia vem do vínculo e do DNA congelado. Uma ponta isolada segue o corte do miolo. [app/escala/models.py:6] [app/docs/LEIS.md:71,79–82,154] [app/docs/RELATO.md:1792] [app/docs/PROMPTS.md:3718] [nao verificado]

### Bateria da PAR

A matriz integral e os insumos dos casos estão [nao verificado]. Para os nove controles, o aval registra que batiam na main na conferência de 11/12. O destino abaixo preserva esse veredito documentado. Os valores individuais e a repetição sobre esta cópia estão [nao verificado]. [app/docs/PROMPTS.md:3756] [app/docs/RELATO.md:2243–2244]

| Caso | Resposta da regra | O que a cópia faz ou documenta | Destino |
|---|---|---|---|
| 1 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 2 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 3 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 4 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 5 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 6 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 7 | A saída órfã herda a véspera quando o juiz a atribui à jornada. [app/docs/PROMPTS.md:3025] | A divergência registrada é D−1 × D com mapa vazio. O adaptador leva `data_turno` da autoridade à anomalia. Resultado desta cópia com a fixture original [nao verificado]. [app/docs/RELATO.md:2243] [app/ponto/adaptador_motor.py:61–69] | lista ao DP |
| 8 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 9 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 10 | Cauda do Partido. Gabarito histórico de 583 min trabalhados, com a cauda comprovada e HE pela porta vigente. [app/docs/PROMPTS.md:3756] [app/docs/CORTES.md:654] | O cotejo histórico registrou 540 × 583. O Partido calcula o trecho que recebe de `_janela_do_par`. Resultado da fixture original na cópia [nao verificado]. [app/docs/RELATO.md:2243] [app/ponto/motor_calculo_v2.py:3189–3209] | lista ao DP |
| 11 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 12 | Pré-assinalação válida sem pausa batida, flag `False`. Descontar o cadastrado e publicar `I=0`. [app/docs/LEIS.md:79,82] | O caso registrou `I=30` contra `0`. Os ramos calculam o suprimido a partir do gozo medido e a flag fica fora da decisão. [app/docs/RELATO.md:2243] [app/ponto/motor_calculo_v2.py:925–935,3072–3092,3533–3549] | fica na obra |
| 13 | `08:09 E`. Aplicar a tolerância do cadastro do sindicato. O controle distingue `0 × 9` min. [x_2_reaponta4.md:7] [app/docs/PROMPTS.md:3921] | O motor usa a constante 10. `09` de desvio dá `0` nesse ramo mesmo quando o cadastro deveria produzir `9`. [app/ponto/motor_calculo_v2.py:60,2259–2263] | lista ao DP para o resíduo medido. Ligação da régua à conta é da TOLERÂNCIA. [x_1_aval.txt:1] |
| 14, intervalo | Se existe par efetivo elegível de 540 min, devido `60` pelo art. 71. No controle de pré-assinalação com flag `False`, `I=0`. [app/docs/RELATO.md:2263] [app/docs/LEIS.md:79] [app/escala/models.py:6] | O mínimo pode sair `0` com previsto de `240` e cadastro `0`. O fato só substitui previsto vazio na função atual. Se o juiz não fecha o par, o período aberto retorna antes dessa conta. [app/ponto/motor_calculo_v2.py:2077–2084,3044–3049] | fica na obra para valorar o par efetivamente entregue |
| 14, fecho | O contrato antigo pedia par fechado e sinalizado acima do teto do dia, dentro de 26 h, com C9 `540/480`. [app/docs/PROMPTS.md:2852,3756] | O pareador ainda pode separar pelo teto do dia. A matriz registrou `0 × 540` no fecho. [app/ponto/turnos.py:1430–1458] [app/docs/RELATO.md:2243] | lista ao DP para os pares separados e seu efeito |
| 15 | `T=240/105/135`, devido `60`, gozado `30`, `I=0/0/30`. [app/docs/LEIS.md:154] | Comercial com um par e dois vãos internos pode dar `T=480, I=30` no próprio par. No Partido, o laço pode cobrar o mínimo por vão e creditar cada sucessor. Com dois vãos de 15 reconhecidos nesse laço e mínimo 60, seriam `0/45/45`. Saída mensal desta fixture [nao verificado]. [app/ponto/motor_calculo_v2.py:3269–3295,3525–3551] | fica na obra |

### Métodos do x_5

As referências aos métodos históricos abaixo são as origens indicadas no anexo x_5. Os julgamentos da coluna «Cópia» vêm do código atual. Execução dos métodos históricos nesta árvore [nao verificado]. [x_5_metodos.md:1–5]

| Método ou cenário | Gabarito recalculado pela regra | Cópia e destino |
|---|---|---|
| p25 `pre_assinalada_sai_da_jornada_sem_indenizacao` | `T/D/I=660/60/0` com pré-assinalação válida. [app/docs/LEIS.md:79,82] | 12x36 desconta pausa julgada. Sem ela, grava déficit de 60 na figura. **Fica na obra.** [app/ponto/motor_calculo_v2.py:3068–3093] |
| p25 `pausa_do_dia_vence_template_e_preserva_piso` | Com os 30 min do dia sob ajuste válido, `devido/gozado/I=30/30/0`. Se o dia está sob piso geral de 60, `60/30/30`. A validade do ajuste na fixture [nao verificado]. [app/docs/LEIS.md:71,80] [app/docs/RELATO.md:1792] | A inicialização lê o template e o mínimo pode usar seus 90 min. **Fica na obra.** [app/ponto/motor_calculo_v2.py:935–950,2077–2084] |
| p25 `partido_publica_intervalo_no_par_unico_do_c9` | Preservar `T=530` e o noturno de relógio `410` se as pontas forem aquelas e o vão de 10 min ficar entre jornadas. O `I=60` do anexo exige que o dia e o déficit tenham sido julgados. [app/docs/LEIS.md:79,117] [app/ponto/turnos.py:482,527] [app/ponto/tests/test_par_pelo_turno_p25.py:51, anexo x_5] | O Partido calcula por bloco e apura déficit no laço mensal. **Lista ao DP** para par único, cauda de 290 e C9 histórico. **Fica na obra** a valoração da pausa que a porta atual reconhecer. [app/ponto/motor_calculo_v2.py:3189–3209,3253–3295] [x_1_aval.txt:1] |
| p25 `falha_da_pausa_sobe_sem_consultar_template` | Fonte do dia indisponível deve ficar explícita. O método histórico exige o mesmo `RuntimeError`. [app/docs/LEIS.md:71] [app/ponto/tests/test_par_pelo_turno_p25.py:72, anexo x_5] | O leitor apanha a exceção e segue ao template. **Fica na obra**, no leitor de origem. [app/ponto/juiz_batida.py:165–180] |
| p30 `o_12x36_desconta_a_pausa_batida_do_par_curto` | `270/60/0`. A pausa reconhecida sai do trabalho e cobre o mínimo aplicável. [app/docs/LEIS.md:80,82] [app/escala/models.py:6] | O desconto só roda com par integral `>360`. Com 330 brutos, o ramo deixa `330/0/0`. **Fica na obra.** [app/ponto/motor_calculo_v2.py:3057–3093] |
| p30 `duracao_do_template_desconta_sem_posicionar_a_pausa` | `660/60/0`, sem inventar janela para a duração. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_par_pelo_turno_p30.py:37, anexo x_5] | Lê a duração declarada para o mínimo. A soma do gozado usa janelas julgadas. **Fica na obra.** [app/ponto/motor_calculo_v2.py:935–950,2145–2164,3072–3093] |
| p30 `janela_pre_assinalada_so_desconta_dentro_do_par` | `525/75/0`, `345/30/0`, `540/0/0`, com interseção da janela fixa. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_par_pelo_turno_p30.py:51, anexo x_5] | O Comercial já recorta intervalos recebidos. Falta entregar a janela pré-assinalada como desconto sem batida. **Fica na obra.** [app/ponto/motor_calculo_v2.py:2134–2142,3525–3551] |
| p36 `pausa_batida_de_45_min...` | `T=675, devido=60, gozado=45, I=15` em ambas as flags. [app/docs/LEIS.md:80] | 12x36 e Comercial atingem `I=15` se entregues um par e um vão de 45. A rota Partido deve provar os mesmos totais pela geometria disponível. **Fica na obra** como controle da pausa. **Lista ao DP** para o subcaso que exige C9 e par único. [app/ponto/motor_calculo_v2.py:3072–3093,3269–3295,3533–3551] [x_1_aval.txt:1] |
| p36 `pausa_cadastrada_so_por_duracao...` | `False` pré-assinalado `660/60/0`. `True` com supressão comprovada `720/0/60`. As duas figuras têm `intervalos_do_motor=()`. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_par_pelo_turno_p36.py:118, anexo x_5] | O escritor ignora a flag e caminha para o segundo resultado nas duas figuras. **Fica na obra.** [app/ponto/motor_calculo_v2.py:925–935,3072–3093] |
| `test_l131_publica_os_30_min_apos_o_ultimo_vao` | `T=240/105/135`, `I=0/0/30`. [app/docs/LEIS.md:154] | Mesma divergência do caso 15. Repetir pela porta real sem HE por jornada. **Fica na obra.** [app/ponto/motor_calculo_v2.py:3253–3295] |
| p27 `he_com_pausa_suprimida_sem_indenizacao...` | O método antigo esperava acusar `HE=60, teto=0` com `intra_suprimida=60` e `I=0`. [app/folha/tests/test_par_pelo_turno_p27.py:9, anexo x_5] | O vigia atual soma I e pula o dia se I é zero. A regra de intervalo fecha o caso pré-assinalado pelo desconto na origem. O pedido de mudar o vigia para consumir supressão sem I **volta ao chat** se ainda houver HE indevida após o desconto. [app/docs/LEIS.md:79,82] [app/folha/porta_export.py:344–367] |
| `test_janela_pre_assinalada_com_cadastro_false` | `devido/D/T/I/HE=60/60/660/0/0`. [app/docs/LEIS.md:79,82] | O teste vizinho da main espera I de 60 sem batida e HE zero. **Fica na obra.** [app/ponto/tests/test_he_intra_dobrada.py:77–87] | [nao verificado]
| `test_sem_pausa_com_cadastro_false_nao_indeniza` | `devido/I=60/0` se houver pré-assinalação válida. [app/docs/LEIS.md:79,82] | O controle atual desse cenário exige I positiva. **Fica na obra.** [app/ponto/tests/test_bug100_intra_da_autoridade.py:128–136] |
| `test_lavra_zero_intra_com_cadastro_false` | `DiaPago.motor.horas_intra_indenizada=0` no dia pré-assinalado. [app/docs/LEIS.md:79,82] | A lavra soma I do período, portanto reproduz o erro do escritor. **Fica na obra** como prova de ponta a ponta. [app/ponto/services/dia_pago.py:197–210,228–240] |
| `test_pausa_pre_assinalada_sai_do_noturno...` | Janela de pausa dentro da noturna `N/D/I=360/60/0`. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_noturno_desconta_intervalo.py:50–62] | O controle atual mede `420` quando não há batida de pausa. **Fica na obra.** [app/ponto/tests/test_noturno_desconta_intervalo.py:57–62] |
| `test_dobra_com_cadastro_false_desconta_pausa_sem_indenizar` | `D/I=60/0` e `HE100 noturna=8 h` na fixture histórica. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_v3_dobra_split_noturno_porta.py:97, anexo x_5] | Pode haver coincidência de rubrica com desconto e I errados. O teste vizinho sem batida retira 60 como **suprimido** da dobra. **Fica na obra.** [app/ponto/tests/test_v3_dobra_split_noturno_porta.py:85–94] [app/ponto/motor_calculo_v2.py:1994–2015] | [nao verificado]
| `test_V1_cadastro_false_dobra_sem_indenizar` | `540−60=480` trabalhados, `HE100 feriado=8 h`, `I=0`. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:381, anexo x_5] | O controle atual passa com `540` trabalhados, `480` de HE100 e `60` de I. **Fica na obra.** [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:367–378] |
| `test_12x36_em_dobra_com_cadastro_false_tem_intra_zero` | `devido/suprimido/I=60/0/0` com pré-assinalação válida. [app/docs/LEIS.md:79,82] | A dobra consome I já gravada pelo 12x36. **Fica na obra.** [app/ponto/motor_calculo_v2.py:1994–2015,3072–3093] |
| `test_o_cadastro_false_chega_sem_indenizacao_somente_no_dia_dele` | Nas duas fatias da fixture, `I=0/2 h`, cada qual com seu cadastro. [app/docs/LEIS.md:71,79] [app/ponto/tests/test_s5b_vinculo_do_dia_efeito.py:110, anexo x_5] | O calculador seleciona o vínculo por dia, mas ainda deriva a indenização por mínimo e gozo. **Fica na obra** como controle contra vazamento da régua da última fatia. [app/ponto/calculador/alimentacao.py:492–502] [app/ponto/calculador/regras.py:850–865] |

Controles adicionais do complemento L‑031, com pausa julgada e ambas as flags. `60/20 → 40` já bate no ramo de par longo e deve entrar como regressão. `30/20 → 10` com ajuste válido pode hoje virar `40` pelo piso aplicado sobre o cadastro. `60/50 → 10` hoje vira `0` pelo corte de 10 min. Os dois últimos **ficam na obra**. O piso que o pareador usa para **reconhecer** um vão curto é outra decisão. O corte mandou medir esse universo e preservar o piso nesta obra. [app/docs/LEIS.md:80] [app/ponto/motor_calculo_v2.py:69,2077–2084,3075–3092] [app/ponto/turnos.py:482,527] [app/docs/PROMPTS.md:3709,3715] [nao verificado]

## 2. Controle 540/0/540 pela porta real

São os dois pares `20/11 22:00 → 21/11 02:00` e `21/11 06:00 → 11:00`, com virada em 21/11. Os três resultados são **comp. 11, comp. 12 e janela conjunta**. O teste exige também as pontas e o dia publicado de cada par. A fixture sem células reproduz as duas direções do controle histórico. A apuração vai por `apurar_por_fatia`, usada pelo fechamento, com a fábrica real `get_motor_cct`, vínculos do ORM e batidas persistidas pela porta de semeadura de teste. [app/ponto/tests/test_ramo2_heranca_vao.py:397–451] [app/ponto/services/fechamento.py:935–967] [app/ponto/registro_batida.py:458–480] [nao verificado]

No ambiente da suíte, com o PostgreSQL de teste `juliani_db_test` disponível e as credenciais `DB_USER` e `DB_PASSWORD` da suíte, cole o bloco a partir da raiz da cópia. O runner usa um banco descartável com nome próprio. A conexão, as migrations e a execução do roteiro estão [nao verificado]. [app/config/settings/ci.py:6–18,35–41] [nao verificado]

```bash
cd app
DB_HOST=juliani_db_test REGUA_DB="test_intervalo_540_$$" \
DJANGO_SETTINGS_MODULE=config.settings.ci python -B - <<'PY'
from datetime import date, datetime, time

import django
django.setup()

from django.test import TestCase
from django.test.runner import DiscoverRunner
from colaboradores.models import Colaborador, Empresa, Posto, Praca
from core.regua_cct import get_motor_cct
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo
from escala.models import EscalaColaborador, TipoEscala
from ponto.janelas import periodo_apuracao
from ponto.motor_calculo_v2 import localizar
from ponto.registro_batida import semear
from ponto.services.fechamento import apurar_por_fatia
from ponto.turnos import batidas_apuraveis

D = date(2026, 11, 20)
D1 = date(2026, 11, 21)
NOV = periodo_apuracao(11, 2026, 21)
DEZ = periodo_apuracao(12, 2026, 21)
TOTAL = (NOV[0], DEZ[1])

def instante(dia, hora):
    return localizar(datetime.combine(dia, time.fromisoformat(hora)))

class Virada540(TestCase):
    def test_troca_nas_duas_direcoes(self):
        empresa = Empresa.objects.create(
            razao_social="Ensaio 540", cnpj="11222333000424",
            dia_inicio_competencia=21, janela_he_ativa=False,
        )
        praca = Praca.objects.create(nome="Ensaio 540")
        posto = Posto.objects.create(nome="Ensaio 540", praca=praca, empresa=empresa)
        # Cadastros sintéticos sem pausa, como no controle de herança.
        noturno, diurno = TipoEscala.objects.bulk_create([
            TipoEscala(
                codigo=codigo, descricao=codigo, tipo_base="12x36",
                tipo_ciclo="12x36", hora_inicio=time.fromisoformat(inicio),
                hora_fim=time.fromisoformat(fim), minutos_jornada=720,
                intervalo_modo="duracao", intervalo_duracao_min=0,
            )
            for codigo, inicio, fim in (
                ("ENSAIO-540-N", "19:00", "07:00"),
                ("ENSAIO-540-D", "06:00", "11:00"),
            )
        ])
        marcas = (
            (instante(D, "22:00"), "E"), (instante(D1, "02:00"), "S"),
            (instante(D1, "06:00"), "E"), (instante(D1, "11:00"), "S"),
        )
        esperados = [
            (marcas[0][0], marcas[1][0], D, 240),
            (marcas[2][0], marcas[3][0], D, 300),
        ]

        for nome, antigo, novo, cpf in (
            ("noturno→diurno", noturno, diurno, "[cpf]"),
            ("diurno→noturno", diurno, noturno, "[cpf]"),
        ):
            with self.subTest(direcao=nome):
                colab = Colaborador.objects.create(
                    nome="Ensaio " + nome, cpf=cpf, empresa=empresa, posto=posto,
                    situacao="ativo", data_admissao=NOV[0],
                )
                EscalaColaborador.objects.create(
                    colaborador=colab, posto=posto, tipo_escala=antigo,
                    data_inicio=NOV[0], data_fim=D, ativa=False,
                    data_ancora_colaborador=D,
                )
                EscalaColaborador.objects.create(
                    colaborador=colab, posto=posto, tipo_escala=novo,
                    data_inicio=D1, ativa=True, data_ancora_colaborador=D1,
                )
                semear([
                    dict(colaborador=colab, timestamp=ts, tipo=tipo,
                         origem="app", aprovada=True)
                    for ts, tipo in marcas
                ], comando="ensaio_intervalo_540")

                lote = list(batidas_apuraveis(colab))
                vinculos = escalas_do_periodo(colab.pk, *TOTAL)
                celulas = celulas_do_periodo([colab.pk], *TOTAL)
                self.assertEqual(4, len(lote))
                self.assertEqual(2, len(vinculos))
                self.assertFalse(celulas, "A fixture sem DNA ganhou células")

                def montar(vinculo, inicio, fim):
                    motor = get_motor_cct(
                        colab, inicio, tipo_escala=vinculo.tipo_escala, feriados=set(),
                    )
                    motor.celulas_alimentadas = celulas
                    return motor

                linhas = []
                for janela, comp in ((NOV, (2026, 11)), (DEZ, (2026, 12)), (TOTAL, None)):
                    resultado = apurar_por_fatia(
                        colab, *janela, lote, vinculos, celulas, montar,
                        competencia=comp, carregar_bordas_da_geometria=True,
                    ).resultado
                    pares = sorted(resultado.periodos + resultado.periodos_ft,
                                    key=lambda par: par.entrada)
                    linhas.append([
                        (par.entrada, par.saida, resultado.dia_da_jornada.get(id(par)),
                         par.minutos_trabalhados)
                        for par in pares if par.saida is not None
                    ])
                totais = tuple(sum(linha[3] for linha in janela) for janela in linhas)
                print(nome, totais, linhas, flush=True)
                self.assertEqual((540, 0, 540), totais)
                self.assertEqual([esperados, [], esperados], linhas)

raise SystemExit(bo

[truncado em 20000 de 31951 caracteres]

## 17/12 14:41 · sessao cd6c110beef5 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir a seleção das fatias, a carga de folgas e o alcance do except | onde: app/ponto/services/esmeril_espelho.py:188

## BLOQUEIO

1. **Um candidato da borda pode virar dono de dias sem vínculo.** O Esmeril inclui no `mais=` as geradoras do pad. Um vínculo desativado sem `data_fim`, citado só por uma célula da borda, entra por essa via. Se dentro da janela houver célula sem geradora e nenhum dia com dono, `apurar_por_fatia` usa o intervalo inteiro da fatia, pois `_julgados` fica vazio. A base, sem vínculo no fim, pulava o motor. A mesma guarda permite que duas vigências sobrepostas recebam as mesmas batidas quando nenhuma célula atribui os dias. A composição concatena os períodos, e A6 pode contar a mesma data duas vezes. `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:188`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:213`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:297`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:423`, `app/ponto/services/esmeril_espelho.py:88`, anexo `x_1_diff.patch`.

2. **A carga de folgas pode mudar A1 e A6 com vínculo único e sem feriado.** A folha e a base deixam a busca da folga mais próxima consultar datas fora da janela. O mapa novo só carrega os meses do pad. Exemplo pela regra do código, com um único 12x36, janela começando em 03/12, dias 03, 05 e 07 sem célula e folgas em 30/11 e 29/12. A busca direta escolhe 30/11 e classifica os três dias como trabalho. A carga nova começa em 01/12, escolhe 29/12 e classifica os três como folga. Isso move os períodos para `periodos_ft`, que A1 e A6 deixam de fora. `app/ponto/services/esmeril_espelho.py:121`, `app/ponto/services/esmeril_espelho.py:202`, `app/ponto/turnos.py:1848`, `app/escala/alimentacao.py:83`, `app/escala/models.py:1419`, `app/escala/models.py:1490`, `app/ponto/services/fechamento.py:959`, `app/ponto/motor_calculo_v2.py:2731`, `app/ponto/motor_calculo_v2.py:2776`, `app/ponto/services/esmeril_espelho.py:218`.

3. **O `except` ganhou operações que podem apagar A1 e A6 da janela inteira.** Na base, a resolução do vínculo final, o acesso a `ec.tipo_escala` na guarda e a consulta de batidas ficavam fora. Na cópia, a carga de células, a busca de vínculos e a consulta inicial de batidas continuam propagando erro. O acesso ao tipo que passou para dentro de `apurar_por_fatia`, a carga de feriados e folgas, a preparação das atas e a composição agora caem no `except`. Uma falha numa fatia posterior também descarta os sinais das fatias anteriores. O erro no motor e na ausência inteira já era tolerado. `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/services/esmeril_espelho.py:196`, `app/ponto/services/esmeril_espelho.py:215`, `app/ponto/services/fechamento.py:334`, `app/ponto/services/fechamento.py:404`, anexo `x_1_diff.patch`.

## FILA

1. **Data publicada e recorrência.** A1 e A6 continuam exibindo a data civil da entrada. A6 continua contando períodos, inclusive mais de um na mesma data. A composição disponibiliza `dia_da_jornada`, e a L-085 define a jornada pelo dia de início. A extração de `_sinais_do_motor` preservou a regra anterior. `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/services/fechamento.py:434`, `app/docs/LEIS.md:119`, anexo `x_1_diff.patch`.
2. **Último segundo da borda.** O Esmeril continua incluindo frações de segundo após `23:59:59` no dia seguinte ao fim. A folha encerra em `23:59:59`. Impacto observado em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:192`, `app/ponto/janelas.py:12`, `app/ponto/turnos.py:3022`, anexo `x_1_diff.patch`.
3. **Teto de SQL por pessoa e efeito na frota** [nao verificado]. A sonda do anexo `x_3_entrega.md` mediu chamadas simuladas. A lavra executa a entrada completa dentro do laço de colaboradores. `app/ponto/tests/test_esmeril_regua_por_dia.py:93`, `app/ponto/services/esmeril_espelho.py:258`.

## Alimentação e comportamento

| Campo | Comparação com a folha |
|---|---|
| Células e vínculos | A folha usa o envelope da frota, com geradoras da janela individual em `mais=`. O Esmeril carrega uma pessoa em `ini−2…fim+1`, recorta as células da fatia para `ini…fim` e entrega o mapa ampliado ao motor e à geometria. A folha liga `carregar_bordas_da_geometria`; o Esmeril resolve as bordas com o mapa e os candidatos já carregados. O DNA pode mudar o pareamento e, portanto, A1/A6. `app/ponto/services/fechamento.py:814`, `app/ponto/services/fechamento.py:865`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/esmeril_espelho.py:121`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/motor_calculo_v2.py:970`. |
| Folgas | O Esmeril injeta o mapa mensal. A folha deixa o motor consultar sob demanda. A diferença de alcance muda a classificação no caso do bloqueio 2. `app/ponto/services/esmeril_espelho.py:202`, `app/ponto/services/esmeril_espelho.py:209`, `app/ponto/services/fechamento.py:959`, `app/escala/models.py:1490`. |
| Feriados | Ambos usam `feriados_do_colab`, pelo posto do vínculo de cada dia. A folha reaproveita as linhas de feriado do envelope e resolve seus candidatos. O Esmeril carrega as linhas de `ini−1…fim+1` e passa os candidatos e as células do pad. A diferença de universo pode aparecer na borda. `app/core/feriados.py:124`, `app/core/feriados.py:150`, `app/ponto/services/fechamento.py:804`, `app/ponto/services/fechamento.py:859`, `app/ponto/services/esmeril_espelho.py:200`. |
| Ausências, previstos e justificativas | A ausência inteira abonada vem da mesma cobertura `para='folha'` e zera a pontualidade nos dois caminhos. A folha também fornece justificativas aprovadas, efeitos de supressão e datas previstas. As justificativas entram no DSR. O conjunto de previstos também pode interferir no ramo de folga semanal sem resposta direta do vínculo. Nos vínculos comuns, trabalho ou folga vem de `eh_dia_trabalho`. Diferença observada em A1/A6 por essas listas [nao verificado]. `app/ponto/turnos.py:2813`, `app/ponto/turnos.py:2827`, `app/ponto/services/fechamento.py:871`, `app/ponto/services/fechamento.py:904`, `app/ponto/services/fechamento.py:935`, `app/ponto/motor_calculo_v2.py:1056`, `app/ponto/motor_calculo_v2.py:1187`, `app/ponto/motor_calculo_v2.py:2731`, `app/ponto/motor_calculo_v2.py:2874`. |
| CCT e memos | Ambos montam o motor pelo tipo e pela data inicial da fatia e chamam `exige_memos` antes de alimentar. A porta confere os atributos. `autoridade_do_periodo` acrescentaria previstos, justificativas e o preenchimento antecipado dos memos de previsto e intervalo. `app/ponto/services/esmeril_espelho.py:205`, `app/ponto/services/fechamento.py:935`, `app/ponto/calculador/nucleo.py:478`, `app/ponto/services/espelho.py:1162`, `app/ponto/services/espelho.py:1191`. |
| Batidas | Ambos consultam `batidas_apuraveis`, excluem retratadas e carregam um dia civil de cada lado, com a diferença de frações de segundo já em fila. A porta reaplica o filtro em memória e recorta as batidas por dia local para cada fatia. `app/ponto/services/esmeril_espelho.py:192`, `app/ponto/services/fechamento.py:842`, `app/ponto/services/fechamento.py:252`, `app/ponto/services/fechamento.py:394`, `app/ponto/turnos.py:3014`. |

**Decisão de feriado.** Vale o item 2. As leis e cortes localizados tratam do dia de início da jornada e da precedência da dobra por ciclo. Nenhum deles contraria o feriado pelo vínculo do dia. A L-095 rege o dinheiro lavrado. A1/A6 são sinais diagnósticos. O anexo relata HE `30/30/30 → 30/510/30`, com perda de A6 no feriado municipal. Fora do feriado, além do bloqueio 2, um vínculo único iniciado dentro da janela muda a data da consulta CCT e deixa de apurar os dias anteriores à vigência. Efeito nominal desse segundo caso [nao verificado]. `app/docs/LEIS.md:115`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:632`, `app/ponto/services/esmeril_espelho.py:15`, `app/ponto/services/fechamento.py:278`, anexo `x_3_entrega.md`.

**Universo das células.** O filtro novo traz a mesma pessoa e preserva células com geradora nula. Depois do recorte inclusivo, há uma célula por pessoa e dia. A5, a medida de órfãs, A9 e A2/A8 recebem os mesmos dias e a mesma chamada de turnos. `so_escala` conserva o filtro direto e retorna antes das novas cargas. `app/escala/alimentacao.py:75`, `app/escala/models.py:1831`, `app/escala/models.py:1975`, `app/ponto/services/esmeril_espelho.py:66`, `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:145`.

**Encerrado, LIMBO e intermitente.** Um vínculo encerrado com data de fim dentro da janela pode gerar A1/A6 nos dias da sua vigência. Na base, sem vínculo no dia final, esses sinais ficavam ausentes. Encerrado antes da janela é pulado. Sem vínculo válido em dia algum, vale a ressalva do bloqueio 1. A11 continua vindo do LIMBO no dia final, inclusive sem célula, e LIMBO por si só não impede o motor. A fatia intermitente usa `MotorIntermitente`, que apura o par sem atraso ou HE por estouro de jornada. Na base, se o vínculo final fosse de outro ciclo, o tipo final julgava também os dias intermitentes. A lavra da frota exige vínculo vigente hoje. `app/ponto/services/esmeril_espelho.py:114`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:314`, `app/ponto/motor_calculo_v2.py:3868`, `app/colaboradores/queries.py:50`, anexo `x_1_diff.patch`.

**Consumidores.** O copiloto calcula o retrato individual e lê a lavra para a frota. Tela e PDF do Cadastro x Realidade exibem os sinais da lavra, e a prévia do DP inclui seus códigos no texto de cadastro. A lavra grava diagnóstico em snapshot e arquivo. A1/A6 não entram nas pautas automáticas nem no juiz do 100% da folga, que lê A2/A8. Há efeito indireto possível: se A1/A6 forem os únicos sinais, sua presença pode fazer a lavra gerar proposta. Aplicá-la requer POST de gestor, que grava o vínculo, regenera células e pode disparar recálculo. `mensageria/nucleo/ferramentas.py:1043`, `app/api/views_mensageria.py:1808`, `app/escala/views.py:526`, `app/escala/services/cadastro_realidade.py:1141`, `app/chamados/services/validacao.py:1349`, `app/ponto/services/esmeril_espelho.py:268`, `app/ponto/services/esmeril_espelho.py:350`, `app/ponto/services/pautas_do_esmeril.py:15`, `app/escala/services/escala_certa.py:42`, `app/escala/views.py:489`, `app/colaboradores/services/vinculo.py:324`, `app/ponto/portas/celula.py:554`.

**Custo por pessoa.** A consulta inicial de vínculo em A11 custa 2–3 SQL nos dois lados. A carga inicial de células continua sendo uma consulta. No caminho completo, a segunda resolução de vínculo no fim, de 2–3 SQL, dá lugar à carga de candidatos do período, de 1–2. Com candidatos, entram um lote de feriados e um de folgas. A fábrica CCT passa de uma montagem para uma por fatia e ainda consulta o switch a cada montagem. Previsto e intervalo ainda podem buscar colaborador e vínculo por dia. O anexo mediu células `11→2`, feriados `6→1` ou `15→1`, fábrica CCT `1→1` ou `1→2`. O laço da frota multiplica o custo por pessoa e pode chamar o propositor quando sobra algum sinal. `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:301`, `app/ponto/services/esmeril_espelho.py:188`, `app/core/feriados.py:157`, `app/core/regua_cct.py:441`, `app/ponto/motor_calculo_v2.py:1410`, `app/ponto/motor_calculo_v2.py:1493`, `app/ponto/services/esmeril_espelho.py:258`, anexo `x_3_entrega.md`.

## REDs e selos

| Teste | O que a falha demonstra | [nao verificado]
|---|---|
| Tipos diferentes | A6 na base já tinha as mesmas datas. O RED exige os tipos e períodos certos. M03 derruba também o sinal quando o limiar passa a valer por fatia. `app/ponto/tests/test_esmeril_regua_por_dia.py:135`, anexos `x_3_entrega.md` e `x_5_red_c2.txt`. |
| Mesmo tipo, fases diferentes | A1 agrega três saídas antecipadas de duas fases. Vínculo final e limiar por fatia quebram a expectativa. `app/ponto/tests/test_esmeril_regua_por_dia.py:147`, anexo `x_5_red_c2.txt`. |
| CCT no corte | M02 usa a data inicial errada e volta a gerar A6, conforme a entrega. A CCT do teste é simulada. `app/ponto/tests/test_esmeril_regua_por_dia.py:78`, `app/ponto/tests/test_esmeril_regua_por_dia.py:159`, anexos `x_3_entrega.md` e `x_5_red_c2.txt`. |
| Virada na volta da pausa | O RED cobra um período de 660 min no vínculo antigo. M05 volta a separar 570 e 90 min segundo a entrega. `app/ponto/tests/test_esmeril_regua_por_dia.py:170`, anexos `x_3_entrega.md` e `x_5_red_c2.txt`. |
| Buraco de duas horas | M04 inclui o par. A asserção que morde é a ausência de períodos. A1/A6 já ficavam vazios com um único par. `app/ponto/tests/test_esmeril_regua_por_dia.py:180`, anexos `x_3_entrega.md` e `x_5_red_c2.txt`. |
| Vínculo único | É controle verde na base e na candidata. A fixture fornece folgas e feriados vazios. `app/ponto/tests/test_esmeril_regua_por_dia.py:93`, `app/ponto/tests/test_esmeril_regua_por_dia.py:189`, anexo `x_3_entrega.md`. |
| Intermitente | Cobra a classe do motor, os três períodos e a ausência de folga trabalhada. M01/M05 falham nesse contrato. `app/ponto/tests/test_esmeril_regua_por_dia.py:200`, anexo `x_5_red_c2.txt`. |

Os testes antigos do Esmeril usam registros ORM e exercitam a entrada real, sem mock de `get_motor_cct` ou `batidas_apuraveis`. Os REDs novos simulam as portas de origem. O mock de batidas aceita também a chamada `batidas=` que a composição passou a fazer. Faltou um mutante que retire o feriado local mantendo a apuração por fatia, com um RED de vínculo único que exija a divergência aprovada. Faltaram também casos para folga mais próxima fora da carga, geradora apenas no pad e erro de carga dentro do `except`. `app/ponto/tests/test_esmeril_espelho.py:21`, `app/ponto/tests/test_esmeril_espelho.py:48`, `app/ponto/tests/test_esmeril_regua_por_dia.py:64`, `app/ponto/tests/test_esmeril_regua_por_dia.py:93`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/services/esmeril_espelho.py:200`.

O anexo da c2 registra 32 testes verdes e o mutante que repõe o Esmeril no censo S3 falhando no selo da lista. O anexo da c3 registra 65 testes verdes e a volta do registro antigo falhando no contrato por sítio. A árvore traz `_sinais_do_motor` nos registros, com duas ocorrências B1. Falha isolada ao reverter apenas o registro B1, execução independente da suíte, identidade Git do hash nesta cópia e alcance em produção [nao verificado]. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:262`, `app/ponto/tests/test_contract_no_batida_date.py:364`, `app/ponto/tests/test_contract_no_batida_date.py:466`, `app/core/tests/test_medida_turno_do_par.py:240`, `app/core/tests/test_medida_turno_do_par.py:305`, anexos `x_5_red_c2.txt` e `x_9_red.txt`.

_3821 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
