# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 23:54** · publicado em **16/12/2026 23:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 23:54 · sessao 2c6d6a2a466d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 4 | proximo: corrigir a publicação V6 e a devolução do recibo, depois reconferir os sete bloqueios | onde: bin/colher_rc.py:168

Os seis arquivos conferidos na cópia batem com os blobs do diff fornecido. O HEAD da exportação e a execução em produção ficam [nao verificado]. O recorte registra `cand=0 base=1 vivos=0`. Os cinco mutantes saem com `rc=1` em `test_colher_rc` e `rc=0` em `test_rito`. O shell integral e os selos do Opus ficam [nao verificado]. [x_diff_inteiro.patch:1] [x_red.txt:1] [x_red.txt:15] [x_relatorio.md:7]

## BLOQUEIO

1. **O GO ainda abre a porta por caminho.** No caso anterior, cabeça e elo passam pelo filtro e o GO recebe o texto do `lanca.sh` já julgado. A confirmação continua sem fixar a identidade da porta chamada. Se a porta mudar entre a confirmação e a abertura pelo shell, roda a versão que estiver no caminho. Na variante da intermediária, a cópia e a saída continuam sem vínculo com a obra, e a intermediária já escreve e trabalha antes da guarda de SHA e geração da pista. [bin/acorda.py:93] [bin/acorda.py:150] [bin/acorda.py:178] [bin/acorda.py:303] [bin/acorda.py:359] [bin/rc_sem_colher.py:670] [bin/volta_intermediaria.sh:18] [bin/suite.sh:417] [nao verificado]

2. **O mesmo par ainda pode receber dois GOs.** Com trilha íntegra, os dois cron serializam, a reserva inconclusiva continua bloqueada depois de 180 s e a recusa explícita do titular permite gravar `SEM_GO`. Se o truncamento remover a tentativa em linhas inteiras, a conferência do último `\n` passa e o par volta a ficar livre. Mesmo com trilha íntegra, um `FIM` sem saída seguido de regravação do gatilho, ainda dentro da janela do mesmo plano, perde o vínculo em `_lancamento` e faz `_reservado` pular a tentativa concluída. [bin/acorda.py:186] [bin/acorda.py:296] [bin/acorda.py:333] [bin/acorda.py:361] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:535]

3. **O `FIM` ainda captura o arquivo que encontrou.** No caso anterior, uma troca antes da captura pode entrar como recibo daquele PID. Depois da captura, uma troca com os mesmos bytes e mtime conserva a identidade que vai para a trilha. Na triagem, a regra também alcança o laudo e o `.id`, e o `cat` reabre o laudo por caminho após o julgamento. O PID do `.id` é o do wrapper e o da trilha é o do executor. O vínculo entre ambos fica [nao verificado]. [bin/acorda.py:116] [bin/acorda.py:272] [bin/rc_sem_colher.py:284] [bin/rc_sem_colher.py:312] [bin/rc_sem_colher.py:492] [bin/rc_sem_colher.py:520] [bin/codex_pergunta.sh:1180]

4. **A espera pelo `FIM` corrige a foto comum e ainda tem uma corrida.** Com `LANCADO` correspondente e zero fixo de 10 s, a foto agora segura a saída até 179 s, sem liberar o elo, e deixa de segurá-la aos 180 s. Um `rc=1` no arquivo ou um `FIM ?` associado ao PID encerra essa supressão. A variante que ainda acorda cedo é o executor publicar `r.rc` após o GO e antes de a passagem gravar `LANCADO`. O leitor da espera dispensa `lanca.lock` e `_aguarda_fim` exige PID já registrado, apesar do comentário sobre a reserva. A morte da passagem antes de destacar o leitor também continua podendo deixar o término sem `FIM`. [bin/tests/test_colher_rc.sh:642] [bin/acorda.py:364] [bin/codex_admissao.py:295] [bin/rc_sem_colher.py:486] [bin/rc_sem_colher.py:655] [bin/rc_sem_colher.py:1177]

   **O que ainda pode ficar calado.** Um `FIM` de PID errado é ignorado, então um zero fica até 180 s como se o fim ainda estivesse pendente. Um zero escrito por outro produtor no caminho de uma etapa lançada também pode ser segurado nessa janela, pois a espera confere a identidade do **gatilho**, e da **saída** só usa zero, caminho e mtime. Para uma saída de passo sem `LANCADO` correspondente, `_aguarda_fim` não a segura. O retorno à lista continua sujeito à foto geral, que escolhe um recibo por obra e pode suprimir a linha por marca V6 ou escrita mais nova. O teto de 180 s limita a supressão pelo `FIM` para um mtime fixo. [bin/rc_sem_colher.py:379] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:655] [bin/rc_sem_colher.py:675] [bin/rc_sem_colher.py:276] [bin/rc_sem_colher.py:759]

5. **O histórico legado ainda muda o rearme e a colheita.** Um `RESERVADO` ou `LANCADO` antigo sem os campos novos pode vetar indefinidamente o par ou outro par que compartilhe um lado. Com plano armado, esse `LANCADO` não dá a prova nova de consumo. Sem plano reconhecido, vale o atalho por caminho e segundo, que pode calar um zero substituído no mesmo segundo. Esse atalho continua alcançando uma saída que já figurou como gatilho antigo, mesmo no cenário em que remover o plano desliga `_aguarda_fim`. Na cabeça mecânica, publicar plano fresco sobre zero velho continua suficiente para torná-lo elegível. [bin/rc_sem_colher.py:350] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:535] [bin/rc_sem_colher.py:563] [bin/rc_sem_colher.py:630] [bin/tests/test_colher_rc.sh:254] [bin/tests/test_colher_rc.sh:662]

6. **A porta passou a enxergar o aceite da chamada. Ainda pode publicar pela metade.** Eis o texto usado em cada ramo. [bin/colher_rc.py:104] [bin/colher_rc.py:120] [bin/colher_rc.py:132] [nao verificado]

   | Ramo | Texto julgado e efeito |
   |---|---|
   | Plano novo, chave inédita | Julga o RELATO com a linha fornecida já inserida em memória. O caso anterior da cabeça passa. Em caso de sucesso, a porta publica o plano e depois esse RELATO. [bin/colher_rc.py:104] [bin/colher_rc.py:114] [bin/colher_rc.py:168] [bin/tests/test_colher_rc.sh:611] |
   | Candidato idêntico ao instalado, chave inédita | Também julga o RELATO com a linha inserida. Conserva mtime e identidade do plano instalado e grava só o RELATO. O elo logo após o RED com `FIM` provado passa. [bin/colher_rc.py:114] [bin/colher_rc.py:168] [bin/tests/test_colher_rc.sh:575] [bin/tests/test_colher_rc.sh:615] |
   | Chave já colhida | Julga com o RELATO gravado. O `RED-CERTO` enviado só no argumento não completa a marca legada. Se ainda precisa armar o verificador, recusa com `aceite RED-CERTO sem prova`. Se o plano idêntico já tem `LANCADO` correspondente, a porta pode retornar sucesso por consumo, mesmo sem aceite gravado hoje. Nesse caso, ela reconhece o lançamento, e o sufixo do argumento continua descartado. [bin/colher_rc.py:104] [bin/colher_rc.py:121] [bin/rc_sem_colher.py:606] [bin/rc_sem_colher.py:829] [bin/tests/test_colher_rc.sh:619] |
   | Comparação com o plano anterior ao candidato | Julga o plano anterior com o RELATO gravado, inclusive quando julgou o candidato com a linha em memória. Preserva o anterior já colhido e válido ou recusa a troca se ele ainda tem passo utilizável. [bin/colher_rc.py:128] |

   No fluxo normal, nenhum ramo arma um verificador novo usando somente um aceite descartado. O caso de meia gravação é concreto: o plano novo já passou pelo `rename`, o produtor troca o `r.rc` antes da segunda confirmação, a porta sai com `rc=1` e o plano fica publicado sem a marca. Uma falha ao publicar o RELATO depois do primeiro `rename` tem a mesma janela, sem reversão. Também permanecem o reaproveitamento de aceite para outro recibo do mesmo caminho, minuto e SHA e a aprovação com um único token de teste `ok`, sem conferir o conjunto exigido. Na cabeça, o juiz usa o próprio gatilho como RED, sem provar que veio da etapa RED. [bin/colher_rc.py:74] [bin/colher_rc.py:168] [bin/colher_rc.py:190] [bin/rc_sem_colher.py:395] [bin/rc_sem_colher.py:606] [app/docs/PROMPTS.md:3225] [nao verificado]

7. **O laço ainda pode perder a devolução pelo relógio.** No caso anterior, a consulta de entrada segura o gatilho de um plano fresco. Se o `ctime` do recibo já era anterior à marca recuada e nenhum outro `.rc` muda, o `find` impede nova consulta. Aos 180 s o juiz devolveria o gatilho, mas a espera pode sair só aos 300 s, com sucesso por timeout e sem imprimir a devolução. Uma mudança apenas em `disparos.tsv` também não dispara consulta. Para uma saída recém-criada o `ctime` geralmente permite a reconsulta, mas o selo fornecido simula `timeout` com saída 124 imediata e mede só a entrada. [bin/rc_sem_colher.py:646] [bin/disjuntor.py:3918] [bin/disjuntor.py:3929] [bin/tests/test_colher_rc.sh:395]

## Leitores e mudanças de resposta

| Leitor | Efeito na candidata |
|---|---|
| Cron da ACORDA | O cron de minuto chama `--uma-vez`. A passagem lê `pendentes`, usa `vai_consumir` e reconfirma antes de GO. `_aguarda_fim` só atua na foto da colheita. Para o pré-verificador, o cron julga o RELATO gravado. [app/config/crons.py:346] [bin/acorda.py:333] [bin/acorda.py:359] [bin/rc_sem_colher.py:437] [bin/rc_sem_colher.py:675] |
| Disjuntor | `ESPERA_UNICA` recebe as listas novas e conserva o filtro de reconsulta por `ctime`. Na triagem, o juiz chama `_le_id` do disjuntor. `paradas()` pode agora imprimir o motivo de devolução em vez do caminho simples, quando a obra tem trava e nenhum job ou lease vivo. [bin/disjuntor.py:1562] [bin/disjuntor.py:3929] [bin/rc_sem_colher.py:497] [bin/rc_sem_colher.py:908] |
| `hook_stop_fila1` | Fornece `_estacionadas` à elegibilidade de GO e à lista de ociosas. O cron passa como universo a própria obra, usando o texto da sua foto. A resposta direta do Stop usa o juiz existente. A espera pela saída já lançada não consulta o estacionamento novamente. [bin/hook_stop_fila1.py:1732] [bin/rc_sem_colher.py:567] [bin/rc_sem_colher.py:655] [bin/rc_sem_colher.py:1086] |
| Rito | `colheita` recebe o novo julgamento da porta, `espera` executa `ESPERA_UNICA` e `estado` prepara o resumo do juiz e o comando `vercodex`. `abertura` agora exige `--encadeia` do construtor e o recusa nos demais papéis. O uso do flag na chamada direta da sessão real fica [nao verificado]. [bin/rito.py:41] [bin/rito.py:50] [bin/rito.py:88] [bin/rito.py:96] [bin/tests/test_rito.sh:191] |
| `ESTADO.md` | No gerador conferido, as seções de vagas e disjuntores leem as trilhas próprias. O resumo preparado por `rito estado` pode mudar pelos mesmos filtros da espera. O leitor `vercodex` do host e outros consumidores externos ficam [nao verificado]. [bin/gerar_estado.py:262] [bin/gerar_estado.py:276] [bin/rito.py:88] |

## FILA

1. **Opus — `test_acorda.sh`.** A lista anterior continua valendo, com a espera do `FIM` acrescentada aos controles de retorno. Prepare RELATO e lançadores canônicos. Conte GOs pelo efeito da fixture e confira as sete colunas, incluindo `FIM`, depois que o leitor destacado terminar. [bin/tests/test_acorda.sh:49] [bin/tests/test_acorda.sh:78] [bin/tests/test_acorda.sh:112] [bin/acorda.py:320]

   | Casos | Alteração para o selo |
   |---|---|
   | **1–3** | **1** um GO canônico. **2** zero GO com gatilho errado e um com o correto. **3** zero GO com vermelho e um após o zero. [bin/tests/test_acorda.sh:179] [bin/tests/test_acorda.sh:189] [bin/tests/test_acorda.sh:203] |
   | **4–6** | **4** dois cron do mesmo par dão um GO. Após `FIM`, teste par distinto com alvo livre. **5** preserve a queda antes do GO e confira separadamente o reinício, o vencimento sem prova e o `SEM_GO` comprovado. **6** cobre o órfão sem lançador e um GO depois do rearme. [bin/tests/test_acorda.sh:217] [bin/tests/test_acorda.sh:251] [bin/tests/test_acorda.sh:321] | [nao verificado]
   | **7, 8, 18, 19** | Mova a instrumentação do lançador para a fixture da rota. **7** sem ID, rc 71 e zero fallback. **8** pausa após GO, geração antiga recusada e nova aceita. **18** SHA do plano, executor e pedido iguais. **19** divergência com rc 71, zero pedido e zero fallback. [bin/tests/test_acorda.sh:409] [bin/tests/test_acorda.sh:480] [bin/tests/test_acorda.sh:495] [bin/tests/test_acorda.sh:683] [bin/tests/test_acorda.sh:699] |
   | **9–17** | **9–15**, na ordem: estado, dono, campo duplicado, pausa, saída preexistente, pasta repetida e symlink. Em cada um, zero reserva e GO antes da correção e um GO depois. **16–17** acrescentem o positivo em que só o SHA é corrigido. [bin/tests/test_acorda.sh:519] [bin/tests/test_acorda.sh:536] [bin/tests/test_acorda.sh:553] [bin/tests/test_acorda.sh:573] [bin/tests/test_acorda.sh:594] [bin/tests/test_acorda.sh:611] [bin/tests/test_acorda.sh:644] [bin/tests/test_acorda.sh:661] [bin/tests/test_acorda.sh:671] |
   | **20–24** | **20 e 23** produzam os recibos nos executores e aguardem os `FIM`. Preservem três pares e plano intacto. No **20**, grave o aceite do RED antes do pré-verificador. **21** faça mão única com aceite e diff válidos lançar a leitura. Para vermelho e tipos vedados, confira a devolução depois do `FIM`. **22** deixe faltar só a prova do lançamento manual e confira zero GO e nenhuma supressão pela espera de `FIM`. **24** produza 71 ou zero no executor e mantenha as contagens de GO para RED, mutantes, Opus e pouso. [bin/tests/test_acorda.sh:725] [bin/tests/test_acorda.sh:752] [bin/tests/test_acorda.sh:787] [bin/tests/test_acorda.sh:799] [bin/tests/test_acorda.sh:815] [bin/tests/test_acorda.sh:840] | [nao verificado]

2. **Opus — `test_rc_sem_colher.sh`.** Em **1042**, faça `_plano_armado` instalar uma porta mecânica elegível. Em **1059**, confirme que o laço consultou o juiz depois da chegada do zero e esperou até o teto. Em **1079**, preserve a entrada silenciosa e duas consultas, com a segunda depois do vencimento, e adicione a variante de `ctime` anterior ao recuo. Atualize os mutantes de zero, seleção de pendência e teto para que atinjam o código atual. Os controles históricos de `LANCADO`, vermelho e segundo anterior continuam exercitando o ramo legado. Para o caso novo de saída, use `LANCADO` com publicação e geração correspondentes e confira a lista inteira antes de `FIM`, com `FIM ?` e aos 179/180 s. [bin/tests/test_rc_sem_colher.sh:945] [bin/tests/test_rc_sem_colher.sh:1042] [bin/tests/test_rc_sem_colher.sh:1059] [bin/tests/test_rc_sem_colher.sh:1079] [bin/tests/test_rc_sem_colher.sh:1415] [bin/tests/test_rc_sem_colher.sh:1436] [bin/tests/test_colher_rc.sh:642]

3. **Provar os efeitos com o titular e o laço reais da fixture.** A chamada direta do selo do rito é montada pelo próprio teste. O selo de mão única substitui admissão, GO e leitor. A concorrência conta eventos. Acrescente o contador no executor e cubra sinal e as duas bordas entre GO, `LANCADO` e `FIM`. No selo da porta, provoque o conflito depois do primeiro `rename` e confira os dois arquivos e o retorno. [bin/tests/test_rito.sh:163] [bin/tests/test_rito.sh:191] [bin/tests/test_colher_rc.sh:449] [bin/tests/test_colher_rc.sh:561] [bin/tests/test_colher_rc.sh:568] [bin/colher_rc.py:168] [nao verificado]

4. **Fechar o aceite operacional.** O dado traz a régua anterior de 276 turnos e 1,208 ponto de `%COTA` em 99 min. `LANCADO > 0` real no `vercode` em mão única, com hora, SHA e PID, ausência de pouso ou `!` disparado e medida posterior comparável ficam [nao verificado]. [x_1_conferencia_verde.md:53] [x_2_texto_corrigido.md:12] [x_red.txt:15] [nao verificado]

## 16/12 23:54 · sessao 73a903ff7e80 · O10-D-PERMUTA-RECIPROCA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: registrar a fatia 2 no BACKLOG e corrigir a regra de datas | onde: app/docs/BACKLOG.md:2780

- **BLOQUEIA.** O aval exige registrar a tela admin como fatia 2. Na cópia, o BACKLOG omite esse registro e ainda diz `d1=d2 aceito`, embora a porta recuse datas iguais. A implementação da tela fica para a fatia 2. `x_aval_v2.txt:4`, `app/docs/BACKLOG.md:2780`, `app/ponto/portas/celula.py:1131`
- **FILA.** A j8 remove a ampliação da corrida da j7 ao repor a consulta por lado. A janela entre a consulta e a gravação da trilha segue em `O10-D-FERIAS-NO-MEIO-DA-PERMUTA`. O espelho pula a trava dos donos. Corrida e dano em produção [nao verificado]. `app/ponto/portas/celula.py:1036`, `app/ponto/portas/celula.py:1214`, `app/ponto/services/ausencia.py:441`, `app/ponto/services/ausencia.py:1574`

**Conferência da porta.** Com vínculo vencido e lavra juntos, prevalece o vínculo, como na j6, e a recusa inclui as ausências. Uma suspensão viva de 02 a 05/11 para cada dono cobre as quatro células de 03 e 04/11. Após cartas válidas, `igual`, aplicação e recusa consultam cada célula uma vez. Dois registros sobrepostos do mesmo tipo e status podem gerar texto idêntico para a mesma célula. Esse dado em produção [nao verificado]. `app/ponto/portas/celula.py:993`, `app/ponto/portas/celula.py:1014`, `app/ponto/portas/celula.py:1197`, `app/ponto/turnos.py:2976`, `app/ponto/models.py:843`

**Travas e RED.** A consulta roda no mesmo `atomic`, depois de donos, cartas e células. O selo intercepta as quatro consultas na aplicação, inclusive com célula faltante, e na repetição. As docstrings alteradas descrevem essa ordem. O recorte registra oito falhas na base, nos testes de acúmulo e de ordem, e os 19 mutantes falham em testes pertinentes. A asserção exata de cada morte, o traceback de M10 e o vínculo ao hash completo ficam [nao verificado]. `app/ponto/portas/celula.py:1098`, `app/ponto/portas/celula.py:1128`, `app/ponto/tests/test_o10d_permuta_reciproca.py:565`, `app/ponto/tests/test_o10d_permuta_reciproca.py:619`, `x_red.txt:2`, `x_red.txt:9`, `x_red.txt:17`, `x_red.txt:36`

## 16/12 23:45 · sessao 92e9968fda77 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: medir o alcance na sombra | onde: app/ponto/motor_calculo_v2.py:3248–3296

## 1. Já paga certo?

**Comercial e Plantão acertam a dobra quando a folga é promovida a HE100 de feriado. O Partido tem uma lacuna que chega ao mensal e ao DiaPago.** No Partido, os pares de folga ficam fora do laço que apura a intrajornada suprimida. A promoção consolida os pares pelo dia julgado, mas recebe a intrajornada zerada. O caso registrado sai com **470 min de HE100 feriado e zero de intra**, ante **440 min de HE100 feriado e 30 min de intra**. `app/ponto/motor_calculo_v2.py:2746–2778,3248–3296` · `app/ponto/services/dia_pago.py:139–157` · `app/docs/BACKLOG.md:2348`

- **Comercial.** `calcular_periodo` grava a dobra por par. O recálculo diário de `calcular_mes` percorre `resultado.periodos`. Para `periodos_ft`, `particionar_ft` recupera o subtotal noturno cheio na promoção e `dobra_da_folga_feriado` aplica o suprimido ao conjunto do dia. O teste escrito confere **450 min de dobra, 420 min de HE100 noturna e 60 min de intra** no mensal e no DiaPago. `app/ponto/motor_calculo_v2.py:3563–3570,3619–3653` · `app/ponto/calculador/regras.py:398–455` · `app/ponto/services/dia_pago.py:139–157` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:286–314,503–507`
- **Partido.** O cálculo por par entrega trabalhado e noturno. O cálculo mensal apura a intra e escreve a dobra sobre os períodos regulares. Os pares em `periodos_ft` seguem para a promoção compartilhada sem essa apuração. O RED está marcado como `expectedFailure` e força o despacho para o Partido no fixture. `app/ponto/motor_calculo_v2.py:3189–3209,3248–3296,3370–3389` · `app/ponto/tests/test_feriado_um_juiz_porta.py:386–400`
- **Plantão 24x48.** `MotorPlantao` reutiliza `Motor12x36.calcular_periodo` e grava por par. A promoção recompõe a dobra diária quando o dia entra em `_ft_feriado`. Com escala certa, o 24x48 segue para `horas_folga_trabalhada`, pois `feriado_vira_folga` atende aos ciclos semanais cadastrados. Com escala incerta, a partir da competência **11/2026** o juiz da dobra pode promover o 24x48 para HE100 feriado. No ramo histórico de **08–10**, a FT com escala incerta vai para trabalhadas. `app/ponto/motor_calculo_v2.py:3121–3128,3805–3834` · `app/escala/models.py:31,1512–1534` · `app/ponto/calculador/regras.py:370–376,398–455` · `app/folha/export.py:385` · `app/ponto/services/fechamento.py:1215–1225`

**Até a linha da folha.** As propriedades de HE do `ResultadoMes` somam os períodos regulares. O fechamento chama `particionar_ft`, soma a promoção em `FechamentoMensal.horas_extras_100_feriado`, `horas_extras_100` e `horas_extras_100_noturna`, e entrega a mesma partição e o mapa do dia julgado a `lavrar`. O `DiaPago` soma a dobra e o subtotal noturno na linha do dia. O TXT lê a linha mensal para emitir `hora_extra_feriado_diurna`. O subtotal de HE100 noturna integra a HE100, e o adicional noturno tem evento próprio. `app/ponto/motor_calculo_v2.py:344–365` · `app/ponto/services/fechamento.py:1191–1211,1423–1442` · `app/ponto/services/dia_pago.py:261–274,394–395` · `app/folha/export.py:437–462,841–845`

## 2. Quando diverge e em quanto?

A regra da cópia desconta o suprimido do total do **dia julgado**, consumindo primeiro os minutos diurnos, inclusive os de outro par. Os valores abaixo são em minutos de relógio. `app/ponto/motor_calculo_v2.py:774–812`

| Motor | Cadastro e batidas | Diferença |
|---|---|---|
| Comercial | Ciclo semanal, vínculo que folga no feriado, dois pares julgados no mesmo dia. **17h–18h30 e 22h–05h do dia seguinte**, com 60 min suprimidos no segundo par. | Por par, o motor grava **450 de dobra e 360 de HE100 noturna**. A regra diária dá **450 e 420**. A diferença de **−60 min noturnos** é recomposta na promoção do mensal e do DiaPago. `app/ponto/motor_calculo_v2.py:1994–2015,3563–3570` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:54–56,310–314,503–507` |
| Partido | A fábrica precisa selecionar o Partido. Com mínimo de intra de **60 min**, dois pares no mesmo dia julgado e pausa reconhecida de **30 min**, o caso escrito usa **10h–14h e 14h30–18h20** em folga-feriado promovida. | **+30 min de HE100 feriado** no mensal e no DiaPago, com **−30 min na intra**. O fixture força o despacho porque seu vão cadastrado é de 60 min e a fábrica também julga a geometria do cadastro. `app/ponto/motor_calculo_v2.py:3256–3296,3963–3992` · `app/ponto/tests/test_feriado_um_juiz_porta.py:386–400` · `app/docs/BACKLOG.md:2348` |
| Plantão 24x48 | `tipo_ciclo='24x48'`, base `plantao`, folga no feriado. Caso aritmético com **12h–13h30 e 22h–05h do dia seguinte**, quando o juiz entrega dois pares no mesmo dia, com 60 min suprimidos no segundo. O vão de 8h30 excede o teto de intra do Plantão. | A gravação por par dá **450 de dobra e 360 de HE100 noturna**. A regra diária dá **450 e 420**, uma diferença de **−60 min noturnos no motor**. Se a FT for promovida, a diferença é recomposta nos dois leitores. Na rota de FT comum com escala certa, os **510 min trabalhados** entram em `horas_folga_trabalhada`, com a intra em rubrica própria. `app/ponto/motor_calculo_v2.py:774–812,3044–3128,3805–3834` · `app/ponto/calculador/regras.py:370–376,425–455` · `app/ponto/services/dia_pago.py:249–269` |

## 3. Cabe na origem?

**A diferença demonstrada no Partido exige cálculo.** O cadastro fornece a geometria e o mínimo de intervalo. São as batidas julgadas que determinam os pares, a pausa gozada e a intra devida. A lacuna está em aplicar essa apuração aos períodos regulares e deixar de fora os pares de folga. Uma validação de cadastro pode corrigir um despacho incompatível e um aviso pode apontar o dia, mas a rubrica continua dependendo daquele cálculo. Para Comercial e Plantão, a diferença demonstrada está na gravação por par do motor. A promoção já consolida esses pares quando a rubrica é HE100 feriado. `app/escala/models.py:365–381` · `app/ponto/motor_calculo_v2.py:1994–2015,2058–2085,3256–3296` · `app/ponto/services/dia_pago.py:139–157`

Pela entrada de obra, **a decisão de abrir fica pendente da contagem de pessoas e dias e da prova sobre dinheiro já exportado**. O zero do anexo mede a cláusula do 12x36 nas datas consultadas. Alcance deste achado, dinheiro exportado e hash da cópia [nao verificado]. `CLAUDE.md:233–238` · `x_modelo_sonda.py:9–22`

## 4. Sonda de alcance

A sonda chama **`recalcular_fechamento_mes`**, com `somente_leitura=True`, `lavrar_dias_pagos=False` e `calcular_devido=True`. Assim usa a janela por empresa, a apuração por fatia e a partição real, inclusive para derivar em memória nas competências guardadas. Para o Partido, reaplica o próprio cálculo mensal sobre cópias dos pares de FT já julgados, na lista que o laço de intra percorre. Para Comercial e Plantão, usa o subtotal cheio do próprio motor e a conta diária `dobra_sem_o_suprimido`. `app/ponto/services/fechamento.py:627–652,716–725,766–782,835–842,971–975,1195–1209` · `app/ponto/motor_calculo_v2.py:1127–1146,1994–2015,3211–3296`

`delta_minutos` é **atual menos devido**. Para Comercial e Plantão é a diferença de **HE100 noturna no motor**. Para Partido é a diferença de **HE100 feriado na promoção** atribuível à intra omitida. A unidade é pessoa × dia julgado por motor, e cada pessoa é contada uma vez por competência e motor. O custo esperado é uma apuração em lote por competência, com uma passagem adicional pelo cálculo mensal nas fatias candidatas do Partido. O CSV informa a média em milissegundos por pessoa apurada. Tempo numérico e contagens reais [nao verificado]. `app/ponto/services/fechamento.py:413–419,1195–1209` · `app/ponto/motor_calculo_v2.py:3211–3296` · `app/scripts/medir_custo_frota_razao.py:44–64`

Da raiz de `app`, o bloco usa o banco `sombra`, o schema `juliani` e uma transação `READ ONLY`. A sintaxe foi conferida. A execução com Django e banco [nao verificado]. `app/config/settings/sombra.py:13–22,29–51` · `app/scripts/medir_custo_frota_razao.py:40–44`

```bash
DJANGO_SETTINGS_MODULE=config.settings.sombra python -B - <<'PY'
import logging
from collections import defaultdict
from copy import copy
from time import perf_counter
from unittest.mock import patch

import django
from django.conf import settings

settings.LOGGING_CONFIG = None
logging.disable(logging.CRITICAL)
django.setup()

from django.db import connection, transaction
from django_tenants.utils import schema_context
from ponto.calculador import regras
from ponto.motor_calculo_v2 import (
    MotorBase, MotorComercial, MotorPlantao, MotorTurnoPartido,
    _trabalhado_da_base_da_he, dobra_sem_o_suprimido,
)
from ponto.services.dia_pago import dobra_da_folga_feriado
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

particionar_real = regras.particionar_ft
partido_real = MotorTurnoPartido.calcular_mes
motores = ('Comercial', 'Partido', 'Plantão 24x48')


def familia(motor, escala):
    if escala.tipo_ciclo == '12x36':
        return None
    if isinstance(motor, MotorComercial):
        return 'Comercial'
    if isinstance(motor, MotorTurnoPartido):
        return 'Partido'
    if isinstance(motor, MotorPlantao) and escala.tipo_ciclo == '24x48':
        return 'Plantão 24x48'
    return None


def partido_com_referencia(motor, *args, **kwargs):
    atual = partido_real(motor, *args, **kwargs)
    motor._sonda_intra = {}
    por_dia = defaultdict(list)
    for p in atual.periodos_ft:
        dia = atual.dia_da_jornada[id(p)]
        if p.saida and p.minutos_trabalhados > 0 and motor._feriado_dobra_no_dia(dia):
            por_dia[dia].append(p)

    originais = [p for ps in por_dia.values() if len(ps) >= 2 for p in ps]
    if originais:
        contraprova = copy(atual)
        contraprova.periodos_ft = []
        contraprova.periodos = [copy(p) for p in originais]
        for p in contraprova.periodos:
            p.alertas = list(p.alertas)
        pares = list(zip(originais, contraprova.periodos))
        contraprova.dia_da_jornada = {
            id(novo): atual.dia_da_jornada[id(p)] for p, novo in pares
        }
        with patch.object(MotorBase, 'calcular_mes', return_value=contraprova):
            partido_real(copy(motor), *args, **kwargs)
        motor._sonda_intra = {
            id(p): novo.minutos_intrajornada_indenizada for p, novo in pares
        }
    return atual


def parte_cheia(p, motor):
    trecho = copy(p)
    base = _trabalhado_da_base_da_he(p)
    trecho.minutos_extra_100 = base
    trecho.minutos_extra_50 = trecho.minutos_extra_100_noturna = 0.0
    motor._aplicar_he_noturna(trecho)
    return base, p.minutos_intrajornada_indenizada, trecho.minutos_extra_100_noturna


def medir(mes):
    pessoas, dias = defaultdict(set), defaultdict(set)
    minutos = defaultdict(float)

    def contar(colab, resultado, contexto, cache, **vigencia):
        particao = particionar_real(colab, resultado, contexto, cache, **vigencia)
        mapa = resultado.dia_da_jornada
        promovidos = defaultdict(list)
        for f in particao[1]:
            promovidos[mapa[id(f.periodo)]].append(f)

        grupos = defaultdict(list)
        for p in resultado.periodos_ft:
            motor, vinculo = contexto[id(p)]
            nome = familia(motor, vinculo.tipo_escala)
            dia = mapa[id(p)]
            if nome and p.saida and p.minutos_trabalhados > 0 and motor._feriado_dobra_no_dia(dia):
                grupos[nome, dia].append((p, motor))

        for (nome, dia), pares in grupos.items():
            if nome == 'Partido':
                fs = promovidos[dia]
                intra = {
                    id(p): motor._sonda_intra[id(p)]
                    for p, motor in pares if id(p) in motor._sonda_intra
                }
                if not intra:
                    continue
                corrigidos, mapa_corrigido = [], {}
                for f in fs:
                    p = copy(f.periodo)
                    p.minutos_intrajornada_indenizada = intra.get(
                        id(f.periodo), p.minutos_intrajornada_indenizada
                    )
                    mapa_corrigido[id(p)] = dia
                    corrigidos.append(f._replace(periodo=p))
                atual = sum(he for _, he, _ in dobra_da_folga_feriado(fs, mapa))
                devido = sum(
                    he for _, he, _ in dobra_da_folga_feriado(corrigidos, mapa_corrigido)
                )
            else:
                pares = [(p, m) for p, m in pares if _trabalhado_da_base_da_he(p) > 0]
                if len(pares) < 2:
                    continue
                atual = sum(p.minutos_extra_100_noturna for p, _ in pares)
                partes = [parte_cheia(p, m) for p, m in pares]
                devido = sum(n for _, n in dobra_sem_o_suprimido(partes))

            delta = atual - devido
            if abs(delta) > 1e-6:
                pessoas[nome].add(colab.pk)
                dias[nome].add((colab.pk, dia))
                minutos[nome] += delta
        return particao

    universo = universo_da_competencia(mes, 2026).count()
    inicio = perf_counter()
    with (
        patch.object(regras, 'particionar_ft', contar),
        patch.object(MotorTurnoPartido, 'calcular_mes', partido_com_referencia),
    ):
        apurados = recalcular_fechamento_mes(
            mes, 2026, somente_leitura=True, lavrar_dias_pagos=False,
            calcular_devido=True, propagar_falha=True,
        )
    n = len(apurados)
    ms = round(1000 * (perf_counter() - inicio) / n, 2) if n else ''
    return [
        (f'2026-{mes:02d}', nome, universo, n, len(pessoas[nome]),
         len(dias[nome]), round(minutos[nome], 4), ms)
        for nome in motores
    ]


try:
    with schema_context('juliani'), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute('SET TRANSACTION READ ONLY')
            cursor.execute('SELECT current_database(), current_schema()')
            if cursor.fetchone() != ('sombra', 'juliani'):
                raise RuntimeError('alvo inesperado')
        linhas = [linha for mes in range(8, 13) for linha in medir(mes)]
except Exception:
    raise SystemExit('Sonda interrompida, sem contagens publicadas.') from None [nao verificado]

print('competencia,motor,universo,apurados,pessoas,dias_colab,delta_minutos,ms_por_apurado')
for linha in linhas:
    print(*linha, sep=',')
PY
```

## 16/12 23:45 · sessao 5daa05b5c59e · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suíte, os REDs e os mutantes, depois Opus verificar | onde: bin/tests/test_colher_rc.sh:611

A porta julga o candidato com o mesmo RELATO que publica sob `lanca.lock`. O plano instalado continua sendo julgado com o RELATO atual. Se a chave já foi colhida sem o aceite exigido, a porta recusa com `aceite RED-CERTO sem prova` e preserva os dois arquivos. [bin/colher_rc.py:104] [bin/colher_rc.py:133] [bin/colher_rc.py:161] [bin/rc_sem_colher.py:607] [bin/tests/test_colher_rc.sh:599]

O juiz cala o zero recente de um `LANCADO` da geração e da publicação vigentes até completar 180 s do mtime do recibo. Ao vencer, com rc vermelho ou com `FIM ?`, o recibo volta à lista. O próximo elo continua exigindo `FIM` válido. [bin/rc_sem_colher.py:158] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:492] [bin/rc_sem_colher.py:655] [bin/tests/test_colher_rc.sh:642]

Os cinco casos falharam na base (`rc=1`), passaram na candidata (`rc=0`) e cada um falhou com seu mutante (`rc=1`). Outras 16 regressões passaram no mesmo executor local. Rodei o bloco Python do selo com a porta e o juiz reais e redirecionei as pastas temporárias das fixtures para nomes fora do ignore. A suíte integral pelo shell, a certificação pelo Code, a verificação pelo Opus e a execução em produção ficam [nao verificado]. [bin/tests/test_colher_rc.sh:10] [bin/tests/test_colher_rc.sh:611] [bin/tests/test_colher_rc.sh:662] [.gitignore:53] [nao verificado]

### Mutantes contra a candidata

**A — Cabeça.** Julga o plano novo contra o RELATO anterior. A porta recusa o aceite entregue junto do plano. [bin/colher_rc.py:119] [bin/tests/test_colher_rc.sh:611]

```diff
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -118,5 +118,5 @@
     versao = juiz.versao_publicacao(versao_proximo, atual) if ja_instalado else None
     ac = juiz.Acorda(raiz, agora, trilha=trilha, publicacao=(plano, publicado_em, versao), [nao verificado]
-                     relato=novo_relato or texto_relato)
+                     relato=(novo_relato if ja_instalado else None) or texto_relato)
     classe = juiz.proximo_colhido(proximo, candidato, rc, info_rc.st_mtime, fornecidas, ac, publicado=ja_instalado) [nao verificado]
     if classe is None:
```

**B — Elo após o RED.** Julga o candidato idêntico ao plano instalado contra o RELATO anterior. A porta recusa a marca do RED cujo `FIM` já consta da trilha. [bin/colher_rc.py:119] [bin/tests/test_colher_rc.sh:575] [bin/tests/test_colher_rc.sh:615]

```diff
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -118,5 +118,5 @@
     versao = juiz.versao_publicacao(versao_proximo, atual) if ja_instalado else None
     ac = juiz.Acorda(raiz, agora, trilha=trilha, publicacao=(plano, publicado_em, versao), [nao verificado]
-                     relato=novo_relato or texto_relato)
+                     relato=(novo_relato if not ja_instalado else None) or texto_relato)
     classe = juiz.proximo_colhido(proximo, candidato, rc, info_rc.st_mtime, fornecidas, ac, publicado=ja_instalado) [nao verificado]
     if classe is None:
```

**C — Marca legada.** Usa a marca fornecida apenas no julgamento quando a chave já existe. A porta devolve `rc=0` indevidamente. [bin/colher_rc.py:104] [bin/tests/test_colher_rc.sh:599]

```diff
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -118,5 +118,5 @@
     versao = juiz.versao_publicacao(versao_proximo, atual) if ja_instalado else None
     ac = juiz.Acorda(raiz, agora, trilha=trilha, publicacao=(plano, publicado_em, versao), [nao verificado]
-                     relato=novo_relato or texto_relato)
+                     relato=novo_relato or f'{marca}\n{texto_relato}')
     classe = juiz.proximo_colhido(proximo, candidato, rc, info_rc.st_mtime, fornecidas, ac, publicado=ja_instalado) [nao verificado]
     if classe is None:
```

**D — Janela sem `FIM`.** Retira a espera da colheita. O zero com 10 s aparece em `RC SEM COLHER`. [bin/rc_sem_colher.py:675] [bin/tests/test_colher_rc.sh:644]

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -680,5 +680,5 @@
         return (self.consumiu(
             rc, mtime, plano_publicado=plano, rc_txt=rc_txt,
-        ) or self.vai_consumir(rc) or self._aguarda_fim(rc, mtime, plano))
+        ) or self.vai_consumir(rc))
 
 
```

**E — Controle sem plano publicado.** Aceita a trilha sozinha para calar a saída. O recibo deixa de aparecer depois da remoção do `PROXIMO.md`. [bin/rc_sem_colher.py:655] [bin/tests/test_colher_rc.sh:662] [nao verificado]

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -655,6 +655,11 @@
     def _aguarda_fim(self, rc, mtime, plano):
         """Espera pelo FIM na foto da colheita, sem tornar a saida um gatilho."""
-        if plano is None or not self._na_janela(mtime):
+        if not self._na_janela(mtime):
             return False
+        if plano is None:
+            lanca = self._rel(rc.with_name('lanca.sh'))
+            return any(t.pid.isdigit() and not t.fim and t.geracao == self.geracao and t.instante <= mtime
+                       for (_gatilho, alvo), tentativas in self.trilha.tentativas.items() if alvo == lanca
+                       for t in tentativas)
         gatilho, primeiro, sha, cadeia = plano
         publicacao = self._armados[rc.parent.parent][1]
```

## 16/12 23:44 · sessao 0fe6a710b871 · DOBRA-FT-FORA-DO-12X36 · leitura · origem=Code

RESUMO: achado | proximo: medir o alcance na sombra | onde: app/ponto/motor_calculo_v2.py:3566

## 1. O sistema já paga certo?

**O Comercial e o Plantão calculam a dobra por par no motor. Quando a folga é promovida a HE 100% de feriado, o mensal e o `DiaPago` refazem a conta por dia julgado. No Partido, a promoção faz a conta da folga, mas o ramo histórico pode perder o componente noturno.** `app/ponto/motor_calculo_v2.py:3124` · `app/ponto/motor_calculo_v2.py:3566` · `app/ponto/calculador/regras.py:398–450` · `app/ponto/services/dia_pago.py:139–157`

| Motor | Caminho na cópia |
|---|---|
| Comercial | `calcular_periodo` grava a dobra em `[periodo]`. A consolidação diária e a base do banco semanal percorrem `resultado.periodos`. A folga foi para `periodos_ft`, então conserva a conta por par até a promoção. `app/ponto/motor_calculo_v2.py:2752–2778` · `app/ponto/motor_calculo_v2.py:3564–3566` · `app/ponto/motor_calculo_v2.py:3624–3653` · `app/ponto/motor_calculo_v2.py:3733–3747` |
| Partido | `calcular_periodo` entrega duração e adicional noturno. O escritor de dobra do mensal do motor recebe os períodos regulares. Para FT, até 2026-10, o leitor histórico parte de `minutos_extra_100_noturna`, que chega zerado nesse caminho. Desde 2026-11, a promoção calcula a noturna cheia do par antes de descontar o suprimido do dia. `app/ponto/motor_calculo_v2.py:3189–3209` · `app/ponto/motor_calculo_v2.py:3238–3252` · `app/ponto/motor_calculo_v2.py:3374–3389` · `app/ponto/calculador/regras.py:403–450` · `app/folha/export.py:385` |
| Plantão 24x48 | A base `plantao` seleciona `MotorPlantao`, que chama `Motor12x36.calcular_periodo` e grava a dobra por par. Com escala certa, o 24x48 fica na rubrica de FT comum, pois seu ciclo está fora de `feriado_vira_folga`. Com escala errada, o ramo desde 2026-11 pode promover a FT em feriado que dobra. No ramo histórico, essa FT com escala errada vai a trabalhadas. `app/ponto/motor_calculo_v2.py:3831–3834` · `app/ponto/motor_calculo_v2.py:3895–3899` · `app/ponto/motor_calculo_v2.py:3121–3124` · `app/escala/models.py:31` · `app/escala/models.py:1528–1534` · `app/ponto/calculador/regras.py:370–376` · `app/ponto/calculador/regras.py:409–432` |

Na promoção, `particionar_ft` entrega os pares e o fechamento chama `dobra_da_folga_feriado` com o mapa `dia_da_jornada`. O mensal soma os resultados em `horas_extras_100_feriado`, `horas_extras_100` e `horas_extras_100_noturna`. O `DiaPago` recebe a mesma partição e o mesmo mapa, chama a mesma função e persiste os valores na linha do dia. Para FT comum, os dois leitores lançam o trabalhado em `horas_folga_trabalhada`. `app/ponto/services/fechamento.py:1192–1217` · `app/ponto/services/fechamento.py:1425–1442` · `app/ponto/services/dia_pago.py:139–157` · `app/ponto/services/dia_pago.py:249–269` · `app/ponto/services/dia_pago.py:393–395`

No TXT, `montar_linhas_export` lê o `FechamentoMensal`, mapeia o evento à rubrica da empresa e chama `montar_linha_10`. O evento `hora_extra_feriado_diurna` recebe o **total** da HE 100% de feriado. `horas_extras_100_noturna` é um subconjunto apurado no mensal e no `DiaPago`. A linha `adicional_noturno` usa `horas_noturnas`. Portanto, uma diferença só no subconjunto não prova diferença de dinheiro no TXT. `app/folha/export.py:34–45` · `app/folha/export.py:437–462` · `app/folha/export.py:824–850`

## 2. Quando diverge e em quanto?

A regra tira o suprimido primeiro do diurno do próprio par, depois do diurno dos outros pares do mesmo dia e por último do noturno. A diferença aparece quando os pares ficam separados e o suprimido que consumiu noturno em um par poderia sair do diurno de outro. `app/ponto/motor_calculo_v2.py:774–812`

- **Comercial.** Vínculo 6x1 comercial, escala certa, `trabalha_em_feriado=False`, e dois pares julgados na mesma folga-feriado, `17:00–18:30` e `22:00–05:00`, com 60 min de suprimido no segundo. O motor dá **450 min de dobra, 360 noturnos**. O mensal e o `DiaPago` promovidos dão **450 min, 420 noturnos**. A diferença do motor é **60 min a menos no subconjunto noturno**. Há teste escrito para a promoção nas competências 10 e 11. `app/ponto/motor_calculo_v2.py:3538–3566` · `app/ponto/calculador/regras.py:409–418` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:467–507` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:533–544`
- **Partido.** Vínculo em ciclo que dobra, com motor Partido efetivo, escala certa e `trabalha_em_feriado=False`. Para os pares `21:00–00:00` e `03:00–07:00` julgados na mesma folga-feriado, com a prorrogação noturna ativa, a referência é **420 min de dobra, 360 noturnos**. Se promovido pelo ramo histórico, sai **420 min, zero noturno** no mensal e no `DiaPago`, diferença de **360 min a menos no subconjunto**. A promoção desde novembro calcula os 360 min. O teste escreve essa geometria para o ramo novo. O resultado histórico é dedução do código. `app/ponto/motor_calculo_v2.py:3189–3209` · `app/ponto/motor_calculo_v2.py:3238–3252` · `app/ponto/calculador/regras.py:407–418` · `app/ponto/calculador/regras.py:443–450` · `app/ponto/tests/test_feriado_um_juiz_porta.py:125–136`
- **Plantão.** Vínculo 24x48 com base `plantao`, folga da escala em feriado e mínimo de intra de 60 min. Um caso é `06:00–07:30` e `22:00–05:00`, **se o juiz devolver dois pares fechados no mesmo dia** e o segundo ficar com 60 min de suprimido. O motor dá **450 min de dobra, 360 noturnos**, ante **450 min, 420 noturnos** na conta diária. São **60 min a menos no motor**. Se promovida desde novembro, a conta diária é a que chega ao mensal e ao `DiaPago`. A geometria foi avaliada com esses insumos, sem execução das quatro batidas no juiz do Plantão [nao verificado]. `app/ponto/motor_calculo_v2.py:2660–2667` · `app/ponto/motor_calculo_v2.py:3068–3124` · `app/ponto/motor_calculo_v2.py:3805–3834` · `app/ponto/calculador/regras.py:425–450` · `app/ponto/services/dia_pago.py:149–157`

## 3. Cabe na origem?

**A diferença aritmética é de cálculo.** O cadastro decide o motor, o feriado, a folga e a classificação. A quantidade de diurno disponível para absorver o suprimido só aparece depois que as batidas viram pares do mesmo dia julgado. Validar o cadastro ou emitir um aviso não recalcula essa quantidade. No Comercial, a apuração diária da dobra da FT e a base semanal do banco são operações distintas no código. `app/escala/models.py:1208–1235` · `app/escala/models.py:1528–1534` · `app/ponto/motor_calculo_v2.py:2660–2744` · `app/ponto/motor_calculo_v2.py:774–812` · `app/ponto/motor_calculo_v2.py:3726–3747`

A decisão de abertura pela `ENTRADA-DE-OBRA` depende da contagem de pessoas e da existência de dinheiro errado já exportado. O zero do anexo mede outra condição, a cláusula do 12x36. Alcance desta obra e dinheiro errado exportado [nao verificado]. `CLAUDE.md:233–238` · `x_modelo_sonda.py:1`

## 4. Sonda de alcance

A sonda chama **`recalcular_fechamento_mes` em modo de leitura, com `calcular_devido=True`**, para passar pelo cálculo mesmo nas competências guardadas. O fechamento carrega as batidas, o vínculo e a régua por fatia, chama o `calcular_mes` do motor efetivo e entrega a FT a `particionar_ft`. A sonda observa essa chamada e devolve a partição original. `app/ponto/services/fechamento.py:627–652` · `app/ponto/services/fechamento.py:766–784` · `app/ponto/services/fechamento.py:842–869` · `app/ponto/services/fechamento.py:413–420` · `app/ponto/services/fechamento.py:935–967` · `app/ponto/services/fechamento.py:1195–1200`

Cada linha conta pessoas distintas e dias-pessoa por competência e motor. O delta é **devido menos atual**, em minutos, para a dobra total e seu subconjunto noturno. No Comercial e no Plantão, mede o valor bruto do motor. No Partido, mede a perda na promoção histórica. A classificação de FT comum fica fora do delta de promoção. `app/ponto/motor_calculo_v2.py:1994–2016` · `app/ponto/calculador/regras.py:398–455` · `app/ponto/services/dia_pago.py:139–157`

Cole no shell Django de um tenant da sombra. A transação é `READ ONLY` e a chamada desativa a lavratura. A saída contém apenas agregados. `bin/sombra.sh:504` · `app/config/settings/sombra.py:47–51` · `app/ponto/registro_batida.py:458–470` · `app/ponto/services/fechamento.py:718–720`

```python
from collections import defaultdict
from copy import copy
from math import fsum
from unittest.mock import patch
import logging

from django.conf import settings
from django.db import connection, transaction
from folha.export import _FERIADO_CLASSIFICADO_NO_MENSAL
from ponto.calculador import regras
from ponto.motor_calculo_v2 import (
    MotorComercial, MotorPlantao, MotorTurnoPartido,
    _trabalhado_da_base_da_he, dobra_sem_o_suprimido,
)
from ponto.registro_batida import exigir_banco_de_ensaio
from ponto.services.dia_pago import dobra_da_folga_feriado
from ponto.services.fechamento import recalcular_fechamento_mes

particionar = regras.particionar_ft
nomes = ("Comercial", "Partido", "Plantão 24x48")
afetados = defaultdict(dict)


def motor_alvo(motor, vinculo):
    ciclo = vinculo.tipo_escala.tipo_ciclo
    if ciclo == "12x36":
        return None
    if isinstance(motor, MotorComercial):
        return nomes[0]
    if isinstance(motor, MotorTurnoPartido):
        return nomes[1]
    if ciclo == "24x48" and isinstance(motor, MotorPlantao):
        return nomes[2]
    return None


def partes_da_dobra(p, motor):
    par = copy(p)
    base = _trabalhado_da_base_da_he(par)
    par.minutos_extra_50 = par.minutos_extra_100_noturna = 0.0
    par.minutos_extra_100 = base
    motor._aplicar_he_noturna(par)
    return base, par.minutos_intrajornada_indenizada, par.minutos_extra_100_noturna


def medir(colab, resultado, contexto, cache, *, competencia=None):
    particao = particionar(colab, resultado, contexto, cache, competencia=competencia)
    mapa = resultado.dia_da_jornada
    promovidos = {id(f.periodo): f for f in particao[1]}
    grupos = defaultdict(list)
    for p in resultado.periodos_ft:
        if p.saida is None or p.minutos_trabalhados <= 0:
            continue
        motor, vinculo = contexto[id(p)]
        nome = motor_alvo(motor, vinculo)
        dia = mapa[id(p)]
        if nome and motor._feriado_dobra_no_dia(dia):
            grupos[dia, nome].append((p, motor))

    for (dia, nome), pares in grupos.items():
        if len(pares) < 2:
            continue
        if nome == "Partido":
            if competencia >= _FERIADO_CLASSIFICADO_NO_MENSAL:
                continue
            fs = [(promovidos[id(p)], m) for p, m in pares if id(p) in promovidos]
            if len(fs) < 2:
                continue
            corr = [
                f._replace(minutos_noturnos=regras._noturna_da_dobra_cheia(
                    f.periodo, m, f.periodo.efetivo_entrada, f.periodo.efetivo_saida))
                for f, m in fs
            ]
            atual = [(he, n) for _, he, n in dobra_da_folga_feriado([f for f, _ in fs], mapa)]
            devido = [(he, n) for _, he, n in dobra_da_folga_feriado(corr, mapa)]
        else:
            elegiveis = [(p, m) for p, m in pares if _trabalhado_da_base_da_he(p) > 0]
            if len(elegiveis) < 2:
                continue
            atual = [(p.minutos_extra_100_feriado, p.minutos_extra_100_noturna) for p, _ in elegiveis]
            devido = dobra_sem_o_suprimido([partes_da_dobra(p, m) for p, m in elegiveis])

        total = fsum(he for he, _ in devido) - fsum(he for he, _ in atual)
        noturna = fsum(n for _, n in devido) - fsum(n for _, n in atual)
        if max(abs(total), abs(noturna)) > 1e-7:
            afetados[competencia, nome][colab.pk, dia] = total, noturna
    return particao


def rodar():
    exigir_banco_de_ensaio("sonda_dobra_ft")
    if settings.SETTINGS_MODULE != "config.settings.sombra" or connection.schema_name == "public":
        raise RuntimeError("Selecione um tenant da sombra.")
    for mes in range(8, 13):
        with transaction.atomic(durable=True):
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
            with patch.object(regras, "particionar_ft", medir):
                recalcular_fechamento_mes(
                    mes, 2026, somente_leitura=True, calcular_devido=True,
                    lavrar_dias_pagos=False, propagar_falha=True,
                )


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)
try:
    rodar()
except Exception:
    raise SystemExit("Sonda interrompida. Nenhum total publicado.") from None [nao verificado]
finally:
    logging.disable(nivel_anterior)

print("competencia | motor | pessoas | dias-pessoa | delta_HE100_min | delta_HE100_noturna_min")
for mes in range(8, 13):
    for nome in nomes:
        dias = afetados[(2026, mes), nome]
        print(f"2026-{mes:02d} | {nome} | {len({pk for pk, _ in dias})} | {len(dias)} | "
              f"{fsum(he for he, _ in dias.values()):.2f} | "
              f"{fsum(n for _, n in dias.values()):.2f}")
```

**Tempo esperado.** A cópia registra p50 de **122 ms** e p95 de **243 ms** para um fechamento de uma pessoa, em 12 amostras de 09/2026. Como ordem de grandeza, cinco competências dão **cerca de 0,6 s por pessoa** usando o p50 como referência. O tempo real da sonda em lote está [nao verificado]. `app/ponto/services/fechamento.py:2131–2139`

A aritmética dos três casos foi conferida em memória com a função da cópia. Execução integrada na sombra, contagens das 15 linhas e confirmação do hash Git [nao verificado]. `app/ponto/motor_calculo_v2.py:774–821`

## 16/12 23:43 · sessao b26368950e34 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: seguir com o núcleo no integrador | onde: x_texto_corrigido.md:8 [nao verificado]

**1. Os sete itens cabem no aval e na lei viva.** Os itens 1–3 mantêm a lista fechada. O R8 usa a janela provisória e as duas guardas existentes, preservando o alerta definitivo acima do teto na recusa ou no silêncio. A dobra do 12x36 elegível passa a uma única gravação por **dia julgado**, sob o juiz existente, somando os grupos antes de gravar, inclusive com um par só ou sem janela noturna unida. O item 7 mantém a vigência com a juíza, o `ValueError` na segunda aprovação e a prova concorrente da validade da decisão até a lavra. (`x_texto_corrigido.md:2–4`, `x_texto_corrigido.md:8`, `x_aval.txt:1`, `x_aval_v2.txt:1`, `app/ponto/motor_calculo_v2.py:2036`, `app/ponto/motor_calculo_v2.py:2094`, `app/ponto/motor_calculo_v2.py:3151–3169`, `app/ponto/motor_calculo_v2.py:3392–3396`, `app/ponto/motor_calculo_v2.py:3504–3507`, `app/docs/LEIS.md:115–120`)

**2. Os pontos vermelhos têm destino.** As mudanças de assinatura da 19a2 saem e a escrita por par cede à consolidação do dia no núcleo. No item 4, a guarda e a classificação da folga-feriado 12x36 sem C9 ficam juntas na fila aberta. A sonda aponta zero pessoas com a cláusula ligada nas quatro datas e nos dois sindicatos consultados. Se surgir o caso, sobem os dois trechos ao Ronald. A baixa depende da prova sobre dinheiro exportado e do registro da saída no RELATO e no BACKLOG. Nos itens 5–6, a **fatia 6/6 da própria PAR** dá destino à dobra legada, inclui o 6x1 com geometria 12x36 e os demais caminhos que chegam a `3507`, cobre os dois leitores e deixa o `!` do motor pendente no `lei:` anexado. O caso escrito exige **450 min de dobra, 420 noturnos**. (`x_conferencia_lista_1.md:1`, `x_conferencia_lista_4.md:3–6`, `x_texto_corrigido.md:3–7`, `x_laudo_tres_trechos.md:5`, `x_lei_no_topo.txt:1`, `x_lei_no_topo.txt:6`, `x_lei_no_topo.txt:10`, `CLAUDE.md:233–238`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:54–56`)

**3. Nenhum dos ciclos legados dos itens 5–6 entra no núcleo.** O núcleo exige ciclo 12x36, `Motor12x36ComEscala` e versão vigente desde 2026-11. A fatia 2 leva a lei de 23/11 e o C9 de **Partido e Comercial**. A fatia 6/6 cobre a dobra legada, incluindo o Comercial, o 24x48 com motor Plantão e a promoção compartilhada da folga no Partido. Em `x_texto_corrigido.md:6`, alinhe a referência `2/5` a `2/6`, como já consta no BACKLOG anexado. A divergência é de numeração, com o mesmo escopo e destino. (`x_aval_reduz_b.txt:1`, `x_backlog_fatia2.txt:1`, `x_lei_no_topo.txt:5–6`, `x_texto_corrigido.md:6–7`, `app/ponto/motor_calculo_v2.py:904–908`, `app/ponto/services/cartorio.py:162–167`)

O blob do motor da cópia coincide com a origem do patch. (`x_diff_motor_19a2.patch:2`) O commit completo, os registros vivos, o alcance fora da sonda, a existência de dinheiro errado já exportado, a implementação final, a prova em duas transações, os REDs, a matriz, o impacto em 09/11, ruff e mypy ficam [nao verificado]. [nao verificado]

## 16/12 23:41 · sessao e293b48659c7 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: registrar a dobra legada como fatia numerada da PAR ou encaminhá-la à obra dona já registrada, e seguir com o núcleo | onde: x_texto_corrigido.md:6

- **Itens 1–3 verdes.** A lista de linhas coincide com o aval. O R8 cabe no dicionário da janela e nas duas guardas existentes, com alerta definitivo acima do teto na recusa ou no silêncio. A dobra fica em uma chamada por dia julgado, depois de somar os grupos do mesmo dia, inclusive com um só par ou sem janela noturna unida. Isso resolve as objeções sobre as assinaturas da 19a2 e a escrita por par ou por grupo. `x_texto_corrigido.md:2–4` · `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2036,2094,3151–3169,3393–3396,3504–3507` · `app/docs/LEIS.md:115,119–120`
- **Item 4 verde, com a fila aberta.** A guarda e a classificação têm o mesmo destino. A sonda reporta zero pessoas em quatro datas e dois sindicatos. Se aparecer folga-feriado 12x36 sem C9 com a cláusula ligada, sobem os dois trechos. A baixa exige verificar a ausência de dinheiro errado já exportado e registrar a saída simples no RELATO e no BACKLOG. Essa ausência está [nao verificado]. `x_texto_corrigido.md:5` · `x_lei_no_topo.txt:5` · `x_laudo_tres_trechos.md:5` · `CLAUDE.md:233–238` [nao verificado]
- **Itens 5 e 6 vermelhos no destino da dobra legada.** A fatia 2/5 está correta e leva somente a lei de 23/11 e o C9 de Partido e Comercial. O núcleo desta volta exige ciclo 12x36, `Motor12x36ComEscala` e versão vigente desde 2026-11. Corrija a expressão “obra própria” e o registro correspondente para identificar uma **fatia numerada da PAR** ou a **obra dona já registrada**, como exige o V2. Inclua expressamente os demais ciclos que chegam à escrita legada de `:3507`, como 6x1 com geometria 12x36. A linha do BACKLOG no anexo enumera Comercial, Plantão e Partido. `x_texto_corrigido.md:6–7` · `x_lei_no_topo.txt:4` · `x_aval_v2.txt:1` · `x_aval_reduz_b.txt:1` · `x_backlog_fatia2.txt:1` · `app/ponto/motor_calculo_v2.py:905–908,3507,4293–4299` · `app/ponto/services/cartorio.py:162–167`
- **Item 6 verde quanto às linhas e ao motivo do `!`.** O pedido anexado identifica a escrita por par e a exclusão de `periodos_ft` no Comercial, além do caminho do Plantão. O texto inclui os dois leitores e localiza a conta de FT do Partido na promoção compartilhada. O caso escrito exige **450 min de dobra, 420 noturnos**. O trecho anexado documenta o pedido e permite seguir com o núcleo independente. `x_lei_no_topo.txt:1,4` · `x_texto_corrigido.md:7` · `app/ponto/motor_calculo_v2.py:3757–3772,3949,4007,4023,4216` · `app/ponto/calculador/regras.py:440–457` · `app/ponto/services/dia_pago.py:154–160` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:54–56`
- **Item 7 verde no texto.** Seguem a vigência pela juíza, o `ValueError` na segunda aprovação e a garantia da decisão até a lavra. A triagem dos testes precede a rodada. A cópia tem um teste com intercalação por mock. Implementação final, prova em duas transações, REDs, matriz, impacto em 09/11, ruff, mypy e efeito em produção estão [nao verificado]. O blob do motor coincide com a origem do patch. O commit completo e o estado dos registros vivos estão [nao verificado]. `x_texto_corrigido.md:8` · `x_aval_v2.txt:1` · `app/escala/alimentacao.py:284–296` · `app/folha/tests/test_porta_folha.py:58–65` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243–263` · `x_diff_motor_19a2.patch:2`

## 16/12 23:40 · sessao f988913ca1f0 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: corrigir o destino dos itens 5 e 6 e seguir com o núcleo independente | onde: x_texto_corrigido.md:6

**Itens 1–3 — verdes no texto.** A lista do motor coincide com o aval. O item 2 resolve o R8 nas duas pontas com `not autorizado` e preserva o alerta definitivo acima do teto com recusa ou silêncio. O item 3 resolve a objeção da conferência anterior ao exigir uma única materialização por **dia julgado**, com os grupos do mesmo dia consolidados antes da escrita, sob o juiz existente. O blob do motor coincide com a origem do patch. O SHA completo, a implementação e a execução dos testes estão [nao verificado]. `x_texto_corrigido.md:2–4` · `x_aval.txt:1` · `x_conferencia_lista_2.md:3–5` · `x_diff_motor_19a2.patch:2` · `app/ponto/motor_calculo_v2.py:2036` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3151` · `app/ponto/motor_calculo_v2.py:3507` · `app/docs/LEIS.md:115` · `app/docs/LEIS.md:119`

**Item 4 — destino admitido, com baixa condicionada.** O texto vincula a guarda do motor e a classificação do leitor ao mesmo encaminhamento. Se surgir folga-feriado 12x36 sem C9 com a cláusula ligada, leve ao Ronald os dois sítios e o motivo. A sonda reporta zero pessoas com a cláusula ligada nas quatro datas e nos dois sindicatos consultados. A baixa pela ENTRADA-DE-OBRA exige também ausência de dinheiro errado já exportado. Essa condição, o alcance fora da sonda e os registros no RELATO e no BACKLOG estão [nao verificado]. `x_texto_corrigido.md:5` · `x_laudo_tres_trechos.md:3–5` · `CLAUDE.md:233–238` · `app/ponto/motor_calculo_v2.py:1792` · `app/ponto/calculador/regras.py:425`

**Item 5 — vermelho em `x_texto_corrigido.md:6`.** Restrinja o destino já avalizado na fatia 2/5 à aplicação da lei de 23/11 e do C9 a **Partido e Comercial**. O 24x48 com motor Plantão e os demais caminhos legados precisam de destino expresso em fatia da própria PAR ou em obra dona já registrada. Todos os caminhos legados citados nos itens 5 e 6 ficam fora do núcleo. O núcleo exige ciclo 12x36, `Motor12x36ComEscala` e a versão vigente desde 2026-11. `x_aval_reduz_b.txt:1` · `x_backlog_fatia2.txt:1` · `x_aval_v2.txt:1` · `app/ponto/motor_calculo_v2.py:905` · `app/ponto/motor_calculo_v2.py:4216` · `app/ponto/services/cartorio.py:162–167`

**Item 6 — vermelho em `x_texto_corrigido.md:7`.** Dê à **dobra legada** um destino expresso pelo V2. A fatia 2/5 já registrada cobre a extensão de 23/11 e do C9. No `lei:` do topo do RELATO, discrimine o pedido de `!` do Comercial em `:3949` e nos pontos de consolidação de `periodos_ft` em `:4007` e `:4023`, preservando a base semanal. Registre também o caminho do Plantão de `:4216` a `:3507` e o do Partido, cuja conta de folga-feriado nasce na promoção compartilhada, enquanto `:3772` recebe os períodos regulares. Mantenha os dois leitores no encaminhamento, pois `regras.py:440–457` deriva a noturna e `dia_pago.py:154–160` refaz a conta sem C9. O teste escrito confirma o gabarito de **450 min de dobra, 420 noturnos**. O registro efetivo no RELATO e pagamento duplicado em produção estão [nao verificado]. `x_aval.txt:1` · `x_aval_v2.txt:1` · `x_backlog_fatia2.txt:1` · `app/ponto/motor_calculo_v2.py:3507` · `app/ponto/motor_calculo_v2.py:3757–3772` · `app/ponto/motor_calculo_v2.py:3949` · `app/ponto/motor_calculo_v2.py:4007–4035` · `app/ponto/motor_calculo_v2.py:4216` · `app/ponto/calculador/regras.py:440` · `app/ponto/services/dia_pago.py:154` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:54–56`

**Item 7 — verde no texto.** O núcleo independente pode seguir com a vigência pela juíza, o `ValueError` na segunda aprovação e a garantia da decisão até a lavra. A triagem dos testes precede a rodada. A cópia tem teste com intercalação por mock. A prova em duas transações, a matriz, o impacto em 09 e 11, ruff e mypy estão [nao verificado]. `x_texto_corrigido.md:8` · `x_aval_v2.txt:1` · `app/escala/alimentacao.py:284–296` · `app/folha/tests/test_porta_folha.py:58–65` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243–263`

## 16/12 23:35 · sessao 66be984e03d3 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o destino dos itens 5 e 6 e seguir com o núcleo independente | onde: x_texto_corrigido.md:6

**Itens 1–3 — verdes no texto.** O item 1 reproduz a lista fechada. O item 2 resolve o R8 nas duas pontas com a chave `not autorizado`, nas guardas existentes, mantendo o alerta definitivo acima do teto com recusa ou silêncio. O item 3 resolve a objeção da conferência anterior ao exigir uma única gravação por **dia julgado**, somando os grupos antes da chamada ao escritor existente, inclusive com um só par ou sem janela noturna unida. O blob do motor coincide com o do patch. O commit completo, a implementação e a execução dos REDs estão [nao verificado]. `x_texto_corrigido.md:2–4` · `x_aval.txt:1` · `x_conferencia_lista_2.md:3–5` · `x_diff_motor_19a2.patch:2` · `app/ponto/motor_calculo_v2.py:2036` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3151` · `app/ponto/motor_calculo_v2.py:3504` · `app/docs/LEIS.md:115`

**Item 4 — destino admitido, com baixa condicionada.** A guarda do motor e a classificação do leitor ficam vinculadas ao mesmo encaminhamento. Se surgir folga-feriado 12x36 sem C9 com a cláusula ligada, suba a lacuna com `motor_calculo_v2.py:1792–1795` e `regras.py:425–438`. A sonda reporta zero pessoas com a cláusula ligada nas quatro datas e nos dois sindicatos consultados. A baixa pela ENTRADA-DE-OBRA exige também ausência de dinheiro errado já exportado. Essa condição e os registros no RELATO e no BACKLOG estão [nao verificado]. `x_texto_corrigido.md:5` · `x_laudo_tres_trechos.md:3–5` · `CLAUDE.md:233–238` · `app/ponto/motor_calculo_v2.py:1792` · `app/ponto/calculador/regras.py:425`

**Item 5 — vermelho em `x_texto_corrigido.md:6`.** Restrinja o destino já avalizado na fatia 2/5 à lei de 23/11 e ao C9 de **Partido e Comercial**. O 24x48 com motor Plantão e os demais caminhos legados ficam fora do núcleo e precisam de destino expresso em fatia da própria PAR ou em obra dona já registrada. Reusar o cálculo 12x36 por geometria é insuficiente para entrar no núcleo, que exige ciclo 12x36, `Motor12x36ComEscala` e versão vigente desde 2026-11. `x_aval_reduz_b.txt:1` · `x_backlog_fatia2.txt:1` · `x_aval_v2.txt:1` · `app/ponto/motor_calculo_v2.py:905` · `app/ponto/motor_calculo_v2.py:4216` · `app/ponto/services/cartorio.py:162–167`

**Item 6 — vermelho em `x_texto_corrigido.md:7`.** O texto já inclui os dois leitores e identifica a dependência do Comercial. Corrija a linha `lei:` para pedir o `!` de `:3949` e da consolidação da dobra dos `periodos_ft`, hoje excluídos em `:4007` e `:4023`, preservando a base semanal. O caso escrito confirma **450 min de dobra, 420 noturnos**. Para o Plantão, registre o caminho próprio por `:4216` → `:3507`. Para o Partido, registre que a conta de FT nasce na promoção compartilhada e que o escritor do motor em `:3772` recebe os períodos regulares. O aval da fatia 2 decide a espera da extensão de 23/11 e do C9. A cura da dobra legada ainda precisa de destino expresso e de `!` para os sítios adicionais do motor. A linha no topo do RELATO e pagamento duplicado em produção estão [nao verificado]. `x_aval.txt:1` · `x_aval_reduz_b.txt:1` · `x_backlog_fatia2.txt:1` · `app/ponto/motor_calculo_v2.py:3507` · `app/ponto/motor_calculo_v2.py:3757–3772` · `app/ponto/motor_calculo_v2.py:3949` · `app/ponto/motor_calculo_v2.py:4007–4035` · `app/ponto/motor_calculo_v2.py:4216` · `app/ponto/calculador/regras.py:440–457` · `app/ponto/services/dia_pago.py:154–160` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:54–56`

**Item 7 — verde no texto.** Podem seguir a vigência pela juíza, o `ValueError` na segunda aprovação e a garantia transacional até a lavra. A triagem dos testes precede a rodada. A cópia tem teste com intercalação por mock. A prova em duas transações, a matriz, o impacto em 09 e 11, ruff e mypy estão [nao verificado]. `x_texto_corrigido.md:8` · `x_aval_v2.txt:1` · `app/escala/alimentacao.py:284–296` · `app/folha/tests/test_porta_folha.py:58–65` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243–263`

## 16/12 23:35 · sessao aeac7e3078f5 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 4 | proximo: corrigir a candidata e reconferir antes do selo do Opus | onde: bin/acorda.py:150

## BLOQUEIO

1. **O GO fixa o texto do `lanca.sh`, mas executa as portas por caminho.** Com as portas intactas, cabeça e elo passam pelo mesmo filtro, que recusa as chamadas diretas vedadas, inclusive quando rotuladas como `red`. A troca do próprio `lanca.sh` depois da confirmação também fica fora do GO, que recebe o texto já lido. A brecha é a porta chamada por esse texto. A confirmação compara a pendência, sem fixar a identidade de `bin/suite.sh`, `bin/volta_intermediaria.sh` ou `bin/codex_pergunta.sh`. Uma porta substituída entre a confirmação e a abertura pelo shell roda sob o rótulo permitido. Além disso, `volta_intermediaria.sh` recebe cópia e saída sem vínculo com a obra e começa a escrever e trabalhar antes da guarda de SHA e geração da pista. [bin/acorda.py:93] [bin/acorda.py:135] [bin/acorda.py:303] [bin/acorda.py:359] [bin/rc_sem_colher.py:653] [bin/volta_intermediaria.sh:18] [bin/volta_intermediaria.sh:71] [bin/suite.sh:417]

2. **A trava serializa dois cron, mas a deduplicação depende de a trilha conservar o histórico.** Com a trilha íntegra, há `RESERVADO` persistido antes do GO. Reinício entre reserva e PID deixa tentativa inconclusiva, bloqueada mesmo depois de 180 s. Só a recusa explícita do titular grava `SEM_GO`. Já um truncamento que retire linhas inteiras e deixe `\n` passa na conferência. Se sumir a tentativa e a saída ainda estiver ausente, outra passagem pode dar GO para o mesmo par. Há também repetição dentro do mesmo plano fresco se a tentativa terminou sem saída e o gatilho foi reescrito com outro mtime. `_lancamento` perde o vínculo e `_reservado` pula o `FIM` anterior, embora o GO anterior esteja provado. [bin/acorda.py:186] [bin/acorda.py:296] [bin/acorda.py:333] [bin/acorda.py:361] [bin/codex_admissao.py:288] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:535]

3. **O `FIM` prova o que estava no caminho quando o leitor olhou.** Se outro produtor substituir o `r.rc` entre a escrita pelo executor e a captura, o leitor pode carimbar a substituição como recibo daquele PID. Depois do `FIM`, uma regravação com os mesmos bytes e mtime também conserva a identidade usada pelo juiz. `ctime` e inode só entram na conferência da leitura, sem chegar à trilha. Na triagem, o mesmo problema alcança o laudo e o `.id`. A validação exige um PID numérico no `.id`, enquanto o laudo lido pelo `cat` é aberto novamente por caminho. O `.id` do wrapper registra o PID do wrapper, e a trilha registra o PID do executor. O vínculo entre os dois fica [nao verificado]. [bin/acorda.py:272] [bin/acorda.py:307] [bin/rc_sem_colher.py:284] [bin/rc_sem_colher.py:312] [bin/rc_sem_colher.py:492] [bin/rc_sem_colher.py:520] [bin/codex_pergunta.sh:1180]

4. **A saída normal de `--uma-vez` preserva a lease. A janela entre PID e leitor destacado ainda perde o término.** No fluxo normal, o executor herda os descritores da lease, o leitor mantém o pipe aberto, e o titular converte `SIGTERM` do executor em `RC 143`. O leitor fecha o pipe antes de disputar `lanca.lock` para gravar `FIM`. Se a passagem morrer depois do GO e antes de destacar o leitor, o EOF pode fazer o titular matar o executor sem emitir `RC`. Se o leitor já estiver vivo e perder o titular, pode gravar `?`, que não libera elo. Também dá para a sessão acordar cedo no fluxo normal. Um `r.rc` intermediário já visível, sem `FIM`, fica fora de `pendentes` e pode aparecer como `RC SEM COLHER` antes de o leitor gravar a conclusão. [bin/acorda.py:272] [bin/acorda.py:320] [bin/acorda.py:364] [bin/acorda.py:383] [bin/codex_admissao.py:135] [bin/codex_admissao.py:148] [bin/codex_admissao.py:295] [bin/rc_sem_colher.py:276] [bin/rc_sem_colher.py:574] [bin/rc_sem_colher.py:738]

5. **Trilha antiga pode bloquear o rearme e mudar a colheita.** Um `RESERVADO` ou `LANCADO` antigo sem os detalhes novos pode vetar indefinidamente o par e outro par que compartilhe o gatilho ou o lançador. Com `PROXIMO` armado, o mesmo `LANCADO` antigo deixa de provar consumo. Sem plano reconhecido, continua valendo o atalho por caminho e segundo, que pode calar um zero reescrito naquele mesmo segundo. Um plano recém-publicado também pode armar a cabeça com um zero antigo. Para cabeça mecânica, a janela usa a publicação e o juiz só pede que o gatilho existente seja zero. [bin/rc_sem_colher.py:350] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:535] [bin/rc_sem_colher.py:563] [bin/rc_sem_colher.py:628] [bin/rc_sem_colher.py:650] [nao verificado]

6. **A porta V6 pode exigir o aceite que a própria chamada precisa publicar.** Na cabeça de pré-verificador, ou no elo logo após o RED, a colheita julga a pendência com o RELATO anterior à marca fornecida. Se o `RED-CERTO` ainda estiver só no argumento, o plano pode cair como inválido antes de a linha ser escrita. Se já houver `colhido` legado da mesma chave, a porta também não o complementa. O leitor novo reaproveita o parser e o cálculo de hora V6, mas aceita um único teste `ok`, sem conferir o conjunto de testes exigido pela regra de aceite, e pode reaproveitar uma marca do mesmo caminho, minuto e SHA para um recibo novo. O pré-verificador usa `_name_status` para legibilidade do diff. A decisão de mão única para Opus final continua na regra existente. [bin/colher_rc.py:94] [bin/colher_rc.py:104] [bin/colher_rc.py:129] [bin/rc_sem_colher.py:395] [bin/rc_sem_colher.py:606] [app/docs/PROMPTS.md:3225] [.claude/skills/cura-e-selos/SKILL.md:56] [nao verificado]

7. **A janela de elegibilidade tem um predicado compartilhado, mas a espera ainda tem um segundo `180` literal.** Caso concreto: a sessão começa a esperar com um `PROXIMO` fresco, gatilho com `ctime` de mais de 180 s e nenhuma outra mudança de `.rc`. A consulta inicial pode calar o gatilho. Quando vence o plano, o `find` ainda não autoriza nova consulta, e a devolução pode ficar até o teto de 300 s. O selo novo substitui `timeout` por um retorno imediato de 124, então suas três fotos verificam o juiz na entrada e não esse comportamento no laço. [bin/rc_sem_colher.py:563] [bin/rc_sem_colher.py:644] [bin/disjuntor.py:3918] [bin/disjuntor.py:3929] [bin/tests/test_colher_rc.sh:394]

## Censo da trilha e da reserva

| Campo | Escrita e leitura |
|---|---|
| Hora, evento, `acorda:PID`, gatilho, lançador, geração | `_registra` mantém sete colunas. `_trilha` agrupa por par, lê a geração e usa a hora de `RESERVADO` e `LANCADO`. Lê o campo `acorda:PID` como `_quem`, sem usá-lo como prova. [bin/acorda.py:186] [bin/rc_sem_colher.py:350] |
| `SHA_PLANO`, publicação, identidade do gatilho, papel | A passagem grava SHA e os três valores de `RESERVADO`. A publicação contém mtime, ctime, dispositivo, inode e hash do texto. O gatilho contém mtime em ns e SHA-256. `_trilha` monta a tentativa. `_lancamento`, `_reservado`, `_proximo_passo` e `_laudo` usam esses campos. [bin/acorda.py:361] [bin/rc_sem_colher.py:284] [bin/rc_sem_colher.py:353] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:497] [bin/rc_sem_colher.py:535] [bin/rc_sem_colher.py:583] |
| `LANCADO`, `SEM_GO`, `FIM` | O titular fornece o PID e o RC. A passagem grava o PID e, na recusa explícita, repete os dados da reserva em `SEM_GO`. O leitor destacado grava PID, RC, instante em ns e identidade do recibo ou `-`. Para verificador, acrescenta caminho do laudo em hex e identidades do laudo e do `.id`. `_trilha` associa a conclusão por par, geração e PID. `_recibo_do_fim` e `_laudo` conferem os arquivos vivos. [bin/codex_admissao.py:298] [bin/acorda.py:272] [bin/acorda.py:364] [bin/rc_sem_colher.py:367] [bin/rc_sem_colher.py:492] |
| Pausa, Stop, disjuntor e ESTADO | `pausar.sh` escreve geração e pausa sob `lanca.lock`; a passagem e o juiz leem ambas, e a pista reconfere a geração. O Stop fornece o juiz de estacionamento. O disjuntor chama `rc_sem_colher.py` na espera e fornece o leitor do `.id`. A colheita lê `_trilha` pelo juiz. No gerador de ESTADO conferido, vagas e disjuntores vêm de trilhas próprias. Leitores operacionais fora da cópia ficam [nao verificado]. [bin/pausar.sh:34] [bin/pausar.sh:74] [bin/acorda.py:336] [bin/rc_sem_colher.py:439] [bin/suite.sh:417] [bin/hook_stop_fila1.py:1732] [bin/disjuntor.py:1562] [bin/disjuntor.py:3929] [bin/colher_rc.py:104] [bin/gerar_estado.py:262] | [nao verificado]

## FILA

1. **Opus, atualizar o selo legado.** A quebra abaixo é por leitura estática. `_arvore` não prepara RELATO, o lançador comum só incrementa contador e `_rastro` exclui apenas `SHA_PLANO`, portanto um `FIM` válido também muda a asserção. Prepare RELATO e portas fictícias com a forma real de chamada. Conte GO e valide os detalhes das sete colunas, inclusive `FIM`, em vez de apagar o evento da verificação. [bin/tests/test_acorda.sh:49] [bin/tests/test_acorda.sh:78] [bin/tests/test_acorda.sh:112] [bin/rc_sem_colher.py:563]

   | Casos | Quebra e cobrança a preservar |
   |---|---|
   | **1, 2, 3** | O controle positivo nunca sai com o lançador-contador. Preserve, respectivamente, um GO canônico, zero GO com gatilho errado e zero GO com recibo vermelho. [bin/tests/test_acorda.sh:179] [bin/tests/test_acorda.sh:189] [bin/tests/test_acorda.sh:203] |
   | **4, 5, 6** | **4** perde o GO concorrente e espera exclusão permanente por caminho; exercite dois leitores do mesmo par e, após `FIM`, um par distinto com alvo livre. **5** não chega à queda de borda; preserve a queda entre reserva e GO e teste, em separado, reinício, vencimento e `SEM_GO` comprovado. **6** preserva a cobrança do órfão sem lançador, mas perde o controle que rearma; restaure um GO válido após armar. [bin/tests/test_acorda.sh:217] [bin/tests/test_acorda.sh:251] [bin/tests/test_acorda.sh:321] | [nao verificado]
   | **7, 8, 18, 19** | O lançador de suite tem instrumentação antes e depois da chamada e é recusado antes de `geracao.shell`. Mova a barreira para a fixture da rota e preserve: **7** sem ID, rc 71 e zero fallback; **8** pausa entre GO e pedido, geração antiga recusada e nova aceita; **18** SHA do plano, do executor e do pedido iguais; **19** SHA divergente, rc 71, zero pedido e zero fallback. [bin/tests/test_acorda.sh:409] [bin/tests/test_acorda.sh:442] [bin/tests/test_acorda.sh:480] [bin/tests/test_acorda.sh:495] [bin/tests/test_acorda.sh:683] [bin/tests/test_acorda.sh:699] | [nao verificado]
   | **9 a 15** | Caem nos controles positivos depois de corrigir, na ordem, estado, dono, campo duplicado, pausa, recibo de saída preexistente, pasta repetida e symlink. Mantenha zero GO e zero reserva antes de cada correção e um GO depois. **16 e 17** seguem negativos por SHA inválido; dê a eles uma fixture elegível que dispare quando só o SHA é corrigido. [bin/tests/test_acorda.sh:519] [bin/tests/test_acorda.sh:536] [bin/tests/test_acorda.sh:553] [bin/tests/test_acorda.sh:573] [bin/tests/test_acorda.sh:594] [bin/tests/test_acorda.sh:611] [bin/tests/test_acorda.sh:644] [bin/tests/test_acorda.sh:661] [bin/tests/test_acorda.sh:671] |
   | **20 a 24** | **20 e 23** perdem o primeiro GO e depois dependeriam de recibos escritos à mão; faça os executores produzirem os recibos, aguarde os `FIM` e preserve os três pares e o plano intacto. **21** precisa de controles com aceite e diff válidos: mão única deve admitir o pré-verificador de leitura, e rc vermelho e tipos vedados devem devolver à sessão. **22** fica verde por motivos extras; torne os lançadores elegíveis e deixe faltar só a prova do passo manual. **24** precisa produzir 71 ou zero dentro do executor e manter a contagem exata para falha no RED, falha nos mutantes, Opus e pouso. [bin/tests/test_acorda.sh:725] [bin/tests/test_acorda.sh:752] [bin/tests/test_acorda.sh:787] [bin/tests/test_acorda.sh:799] [bin/tests/test_acorda.sh:815] [bin/tests/test_acorda.sh:840] | [nao verificado]

2. **Cobrir também o selo externo da espera.** `test_rc_sem_colher.sh` arma a cabeça com um arquivo que só tem shebang. Isso compromete o controle pendente e faz o caso de vencimento poder acordar já na entrada. Use uma porta mecânica elegível e preserve a exigência de duas consultas, com a segunda após o vencimento. [bin/tests/test_rc_sem_colher.sh:1042] [bin/tests/test_rc_sem_colher.sh:1059] [bin/tests/test_rc_sem_colher.sh:1079]

3. **Fazer os mutantes morderem pelo efeito observado.** M1 remove o flag de uma chamada escrita no próprio teste e prova o duplo, deixando a chamada direta da sessão [nao verificado]. O controle de mão única substitui admissão, GO e leitor de término. A concorrência conta eventos e merece também um contador no executor. Exercite o titular real em fixture, conte o efeito de cada GO e mantenha o caso de sinal do Opus, cuja execução está [nao verificado]. [bin/tests/test_rito.sh:163] [bin/tests/test_rito.sh:191] [bin/tests/test_colher_rc.sh:449] [bin/tests/test_colher_rc.sh:519] [bin/tests/test_colher_rc.sh:561] [nao verificado]

4. **Fechar a evidência de aceite.** O recorte fornecido registra `cand=0 base=1 vivos=0`. O relato fornecido declara a volta inválida e situa as fixtures sob diretórios atingidos pelo ignore. O caminho efetivo dessas execuções, a suíte completa da candidata final, o `LANCADO > 0` real em mão única com hora, SHA e PID, e a medida posterior ficam [nao verificado]. A régua anterior fornecida é de 276 turnos e 1,208 ponto de `%COTA` em 99 min. [x_red.txt:19] [x_relatorio.md:3] [.gitignore:53] [bin/tests/test_colher_rc.sh:6] [bin/tests/test_rito.sh:32] [nao verificado]

## 16/12 23:33 · sessao e45fa71bcb61 · TESTE-RETRATADA-INTERMITENTE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: alinhar docstring | onde: app/core/tests/test_contract_fuso_uma_fonte.py:21

**BLOQUEIO 0**

- **Fuso.** Continua caindo com `America/Sao_Paulo` fixo. Antes e agora a prova compara `BRT_TZ` com `Pacific/Kiritimati`. A candidata acrescenta a checagem de identidade de `Marcacoes`. A sonda anexada registra base 3 falhas, candidata 0 e mutante 5, incluindo a falha de identidade. Runner Django [nao verificado]. `x_diff.patch:20` `x_red.txt:1` `x_relatorio.md:5` `app/core/tests/test_contract_fuso_uma_fonte.py:81`
- **Processo.** O alias isolado fica fora de `sys.modules`. O corpo do espelho consulta o cache de `ZoneInfo` e não registra fonte nem conecta signal diretamente. `override_settings` dispara `setting_changed` na entrada e na saída. Efeitos efetivos dos receptores sobre `TZ` e caches, e mudanças internas no ReportLab [nao verificado]. `app/core/tests/test_contract_fuso_uma_fonte.py:78` `app/relatorios/pdf_espelho.py:14` `app/relatorios/pdf_espelho.py:38`
- **Produção.** O `[]` da sonda vem do `isinstance` do teste. O PDF instancia `Marcacoes` e desenha os pares diretamente. Ocorrência em produção [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:24` `app/ponto/tests/test_retratada_um_jeito.py:111` `app/relatorios/pdf_espelho.py:595` `app/relatorios/pdf_espelho.py:157`

**FILA 2**

1. **Docstring.** A do arquivo promete conferir a hora impressa. A do método descreve a constante, e as mensagens correspondem às duas asserções. `app/core/tests/test_contract_fuso_uma_fonte.py:21` `app/core/tests/test_contract_fuso_uma_fonte.py:76` `app/core/tests/test_contract_fuso_uma_fonte.py:85`
2. **Ordem em `app/`.** `test_juiz_unico_eventos` reimporta módulos com restauração e importa `escala.alimentacao` dentro do `patch.dict`. Se for a primeira carga, a referência pode ficar no pacote após a saída do patch. Queda de vizinho [nao verificado]. O A16 restaura `sys.modules` em `finally`, e a troca de `leitor_celula` no C11 fica dentro do patch de apoio. Outro `reload` direto em Python em `app/` não apareceu na busca. `app/ponto/tests/test_juiz_unico_eventos.py:151` `app/ponto/tests/test_juiz_unico_eventos.py:167` `app/core/tests/test_contract_direcao_a16.py:149` `app/core/tests/test_contract_direcao_a16.py:167` `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:538` `app/chamados/tests/e3_lu3_apoio.py:167`

O blob do teste confere com o índice da candidata. O commit completo [nao verificado]. `x_diff.patch:17` [nao verificado]

## 16/12 23:32 · sessao 76b8db2a2418 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: registrar no topo do RELATO o pedido de ! da dobra legada e completar os destinos dos itens 4–6 | onde: x_texto_corrigido.md:7

**Itens 1–3. A cura do núcleo cabe na lista.** O item 1 reproduz os sítios do aval. O hash do arquivo do motor coincide com o blob de origem do patch. A identidade do commit completo está [nao verificado]. No item 2, a chave da cópia provisória deve receber `not autorizado`. As duas guardas podem lê-la com padrão `True`, preservando as assinaturas. Isso cala a medição provisória quando há autorização e conserva o alerta definitivo com recusa ou silêncio, quando passa do teto. A execução do R8 está [nao verificado]. `x_texto_corrigido.md:2` · `x_texto_corrigido.md:3` · `x_aval.txt:1` · `x_diff_motor_19a2.patch:2` · `app/ponto/motor_calculo_v2.py:2036` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3392` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:129`

No item 3, a saída antecipada da passagem `he_por_jornada` tira a primeira escrita por par. A escrita consolidada cabe em `3152–3169`, sob o juiz positivo, inclusive com um só par ou sem janela noturna unida. Explicite que a unidade da dobra é o **dia julgado**. A chave atual do grupo inclui a identidade da jornada, de modo que uma chamada por grupo pode repetir a materialização se dois grupos tiverem o mesmo dia. A ocorrência desse caso na população dada está [nao verificado]. `x_texto_corrigido.md:4` · `x_aval_v2.txt:1` · `app/docs/LEIS.md:115` · `app/docs/LEIS.md:119` · `app/ponto/motor_calculo_v2.py:3151` · `app/ponto/motor_calculo_v2.py:3504`

- **Item 4 — vermelho no destino.** Manter a guarda nesta volta cabe no aval. A sonda reporta zero pessoas com a cláusula ligada nas quatro datas e nos dois sindicatos consultados. Dinheiro errado já exportado e alcance fora desse recorte estão [nao verificado]. Corrija a baixa para registrar a saída no **RELATO e no BACKLOG**, com correção de cadastro ou lista ao DP se a condição sobre dinheiro exportado se confirmar. Se aparecer folga-feriado 12x36 com a cláusula ligada, a lacuna sobre o desbloqueio sobe ao Ronald com `motor_calculo_v2.py:1792–1795` e o motivo. `x_texto_corrigido.md:5` · `x_laudo_tres_trechos.md:3` · `x_laudo_tres_trechos.md:5` · `CLAUDE.md:233` · `CLAUDE.md:238` · `app/ponto/motor_calculo_v2.py:1792`
- **Item 5 — vermelho por deixar parte do ponto sem destino.** Para o 12x36 sem C9 e com CCT ligada, vincule `regras.py:425–438` ao mesmo encaminhamento do item 4. Para os ciclos do item 6, inclua `regras.py:440–457` na conferência do leitor. Esse trecho ainda deriva a noturna da dobra nos caminhos sem C9, e trocar só `dia_pago.py:154–160` deixa essa derivação ativa. `x_texto_corrigido.md:6` · `app/ponto/calculador/regras.py:425` · `app/ponto/calculador/regras.py:440` · `app/ponto/services/dia_pago.py:154` · `app/docs/LEIS.md:115`
- **Item 6 — vermelho. A linha fora da lista já é identificável.** No Comercial, `:3949` grava a dobra por par, e o fechamento do motor agrupa apenas `resultado.periodos`, deixando os pares de folga em `periodos_ft`. O caso de regra com 90 minutos diurnos num par e 420 noturnos com 60 de suprimido no outro dá **450 de dobra, dos quais 420 noturnos**. Somar as dobras gravadas separadamente dá 450, dos quais **360 noturnos**. Para fechar esse caminho com uma única conta de origem, é preciso suprimir a escrita em `:3949` para os pares que serão consolidados e incluir os pares de folga na consolidação. O texto já manda parar nesse ponto e entregar o restante. Falta nomear agora a dependência em `lei:` no topo do RELATO, com linha e motivo, e encaminhar a cura do outro motor a uma fatia da própria obra ou à obra dona já registrada, conforme o V2. Pagamento duplicado em produção [nao verificado]. `x_texto_corrigido.md:7` · `x_aval.txt:1` · `x_aval_v2.txt:1` · `app/ponto/motor_calculo_v2.py:3053` · `app/ponto/motor_calculo_v2.py:3949` · `app/ponto/motor_calculo_v2.py:4007` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:54`
- **Item 7 — o núcleo independente pode seguir.** A vigência fica com a juíza existente, inclusive para a geradora encerrada. A segunda aprovação volta a levantar `ValueError`. A aceitação das rubricas novas depende da dobra corrigida e da conferência dos consumidores. A garantia até a lavra continua exigindo teste concorrente reproduzível. A cópia tem releitura sob trava e um teste com intercalação por mock. A prova em duas transações, a matriz de isolamento, ruff, mypy e o impacto nas competências 09 e 11 estão [nao verificado]. `x_texto_corrigido.md:8` · `x_aval_v2.txt:1` · `app/escala/alimentacao.py:284` · `app/ponto/services/fechamento.py:389` · `app/ponto/services/fechamento.py:1387` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243` · `app/folha/tests/test_porta_folha.py:58` · `x_avais_motor.txt:7`

## 16/12 23:30 · sessao bef14b971142 · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code confere RED na base, cura e mutante | onde: app/ponto/services/vigia_ausencia.py:58

Incluí `status` no `.only()` do vigia. Era o único campo lido que faltava. `efeito` é calculado a partir de `tipo`, que já era carregado. ([vigia_ausencia.py:58](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/services/vigia_ausencia.py:58), [ausencia.py:253](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/services/ausencia.py:253), [models.py:854](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/models.py:854))

O teste usa data fixa, cria um abono aprovado com batidas, confirma a ocorrência e rejeita consultas que recarreguem a mesma ausência pela chave primária. Na base e com o mutante, a leitura de `status` adiado deve disparar essa recarga e fazer falhar a última asserção. ([test_a6_vigia_familia_ausencia.py:236](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/tests/test_a6_vigia_familia_ausencia.py:236), [test_a6_vigia_familia_ausencia.py:258](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/tests/test_a6_vigia_familia_ausencia.py:258), [ausencia.py:253](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/services/ausencia.py:253)) [nao verificado]

A sintaxe dos dois arquivos e `git diff --check` passaram. RED na base, teste com a cura, mutante e suíte com banco ficaram [nao verificado]. [nao verificado]

**Mutante**

```diff
diff --git a/app/ponto/services/vigia_ausencia.py b/app/ponto/services/vigia_ausencia.py
--- a/app/ponto/services/vigia_ausencia.py
+++ b/app/ponto/services/vigia_ausencia.py
@@ -55,7 +55,7 @@ def _contador_abonos_em_dias_trabalhados(hoje):
     fim = inicio + datetime.timedelta(days=6)
     aprovadas = (ausencias_vigentes(inicio, fim).filter(status='aprovada')
                  .select_related('registrado_por')
-                 .only('tipo', 'data', 'data_fim', 'colaborador_id', 'registrado_por__username', 'status')
+                 .only('tipo', 'data', 'data_fim', 'colaborador_id', 'registrado_por__username')
                  .order_by('data', 'pk'))
     ocorrencias = []
     exemplo = ''
```

## 16/12 23:28 · sessao 87936aa0e8ca · PAR-PELO-TURNO · sonda · origem=Code

RESUMO: achado | proximo: seguir com R8 e levar a dobra legada ao integrador | onde: app/ponto/services/dia_pago.py:157

**`app/ponto/motor_calculo_v2.py:1792–1795` — FORA DESTA VOLTA.** O comentário de `:1787` e o teste que força a CCT ligada registram a escolha do construtor de bloquear pelo ciclo. O aval de 27/11 remete aos cortes vigentes. Fica **LACUNA** para a CCT ligada. A L-085 e o RAMO2 fixam o dia da jornada. A L-086 emendada e o FERIADO-UM-JUIZ regem a dobra, e a CCT liga essa dobra no motor. A L-097 ressalva o 12x36. O corte do SDF trata do intermitente, os de recusa e consulta tratam da decisão de HE, e o de 12/12 fixa a vigência. Entre esses cortes, nenhum resolve expressamente o desbloqueio com CCT ligada. Opções: manter a guarda, com custo de revisão manual se surgir caso, ou pedir `!` para liberar pelo juiz existente, com teste de recusa e DIFF por rubrica. `app/ponto/tests/test_feriado_um_juiz_porta.py:652–664` · `app/docs/LEIS.md:117–120` · `app/docs/PROMPTS.md:1231,3143,3176,3251,3303,3474,3841` · `app/core/regua_cct.py:481–482` · `x_aval.txt:1`

**Entrada de obra.** O raspado mostra **0 pessoas com a cláusula ligada em cada uma das quatro datas**, entre dois sindicatos consultados (`sonda.py`, linha [nao verificado]). Abaixo de 10 e sem dinheiro errado já exportado, o CLAUDE manda encaminhar cadastro ou lista ao DP, registrar no RELATO e no BACKLOG e fechar. Dinheiro errado já exportado e alcance fora dessas datas [nao verificado]. `CLAUDE.md:233–238`

**`app/ponto/calculador/regras.py:425–457` — FORA DESTA VOLTA para o 12x36 da sonda.** A versão da comp. 11 ativa HE por jornada só no 12x36 com `Motor12x36ComEscala`. Sem C9, o filtro genérico exclui esse ciclo mesmo com CCT ligada. Se o par passa pela guarda e conserva minutos, segue para folga trabalhada com escala certa ou para horas trabalhadas com escala incerta. Com escala certa, `feriado_vira_folga` também é restrito a 6x1, 5x2 e semanal. `app/ponto/services/cartorio.py:162–167` · `app/ponto/motor_calculo_v2.py:905–908,1784–1804` · `app/ponto/calculador/regras.py:313–321,370–376,425–461` · `app/escala/models.py:31,1528–1534`

**`app/ponto/services/dia_pago.py:154–160` — DECIDIDO pela L-095 e pelo V2.** Nos demais ciclos sem C9, o caminho é `periodos_ft` → juiz positivo → `_ft_feriado` → cálculo no mensal e na lavra diária. Com escala certa, o feriado precisa ser a causa da folga. Com escala incerta, basta o juízo positivo. Intermitente fica fora dessa rubrica. `app/ponto/motor_calculo_v2.py:3029–3055` · `app/ponto/calculador/regras.py:370–376,425–457` · `app/ponto/services/fechamento.py:1490–1504` · `app/ponto/services/dia_pago.py:154–160,284–291` · `app/docs/LEIS.md:115` · `x_aval_v2.txt:1`

- **Partido** tem uma conta de origem na promoção da folga. O escritor mensal do motor percorre só `periodos`. Para esses pares, o requisito de uma única conta de origem já está satisfeito. `app/ponto/motor_calculo_v2.py:3572–3592,3755–3772` · `app/ponto/services/dia_pago.py:139–160`
- **Comercial, 24x48 com motor Plantão e outros ciclos com base 12x36** podem gravar a dobra no par antes de ele virar FT. A promoção sem C9 recalcula o mesmo par. Os totais regulares excluem FT, portanto isso prova duas apurações, e pagamento duplicado em produção fica [nao verificado]. Consumir a dobra pronta resolve o caso de par único com resultado publicado. Para vários pares, só trocar o leitor é insuficiente, pois o suprimido pode sair de outro par e o motor já escreveu por par. `app/ponto/motor_calculo_v2.py:404–409,835–867,3504–3507,3947–3949,4007–4015,4214–4217,4293–4299` · `app/ponto/services/dia_pago.py:154–160,220–230,284–291`

**R8 — DECIDIDO, cabe na lista.** Em `:3393`, a cópia `padrao` leva a chave de publicação com valor `not autorizado`. As guardas em `:2036` e `:2094` leem a chave com padrão `True`. As assinaturas ficam intactas, e `_janela_do_par` e a releitura de pontualidade continuam com o comportamento atual porque usam a janela sem essa chave. Execução [nao verificado]. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:1972–1978,2001,2036,2041,2094,2118–2120,3392–3396,4234–4235`

## 16/12 23:27 · sessao a94778a7c496 · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code validar a suite, o RED e o mutante | onde: app/ponto/services/vigia_ausencia.py:58

`datas_de_abono_com_batidas` agora devolve `[]` para qualquer status diferente de `aprovada`. Conferi que a reabertura atualiza e grava o status na mesma instância que o Resolver e o Haiku passam à consulta. [Filtro](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/services/ausencia.py:253) · [Gravação](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/services/ausencia.py:1160) · [Resolver](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/services/veredito_celula.py:538) · [Haiku](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/core/views_ia.py:1009)

Os dois testes usam datas fixas e exigem que o mesmo atestado rejeitado volte como `aguardando_documento`, com batida apurável. O mutante remove apenas o `if` novo e seu `return []`. Na base e no mutante, a falha esperada é o aviso indevido no toast do Resolver e no JSON do Haiku. [Asserção do Resolver](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/tests/test_veredito_view.py:149) · [Asserção do Haiku](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/core/tests/test_haiku_cirurgico.py:175) [nao verificado]

O Vigia filtra por `aprovada` no SELECT e deixa `status` fora do `.only()`. A nova leitura pode acrescentar uma consulta por linha. O custo real fica [nao verificado]. [Consulta do Vigia](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-232444/app/ponto/services/vigia_ausencia.py:56)

A sintaxe dos três arquivos e `git diff --check` passaram. Suite, RED e mutante com banco [nao verificado]. [nao verificado]

## 16/12 23:27 · sessao df909511f3e5 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: vermelho | proximo: Code retomar a verificação em uma volta válida | onde: .gitignore:53

Os testes criaram `logs/` em fixtures temporárias sob `bin/tests/`, alcançadas pela regra de ignore. Removi as fixtures. Pela regra de escopo do brief, essa execução invalida a volta com rc 3. A candidata ficou nos seis arquivos autorizados para inspeção. `.gitignore:53`, `bin/tests/test_colher_rc.sh:6`, `bin/tests/test_rito.sh:32`

| Decisão | Causa, alteração e leitores |
|---|---|
| **1. Armação** | A abertura do construtor agora exige a cadeia preparada pela sessão e imprime `--encadeia`. O selo executa o comando impresso e a chamada direta contra a mesma porta fictícia e confere plano, SHA e gatilho. A chamada direta real fica por conduta da sessão. `bin/rito.py:50`, `bin/rito.py:74`, `bin/codex_pergunta.sh:587`, `bin/tests/test_rito.sh:163` |
| **2. Relógio** | O mtime do plano limitava também os elos tardios. O predicado compartilhado usa a publicação na cabeça e o recibo elegível no elo. Cron, colheita e espera passam pelo mesmo juiz. A fixture cobre o recorte aos 270 s e as bordas de 179 e 180 s. `bin/rc_sem_colher.py:563`, `bin/rc_sem_colher.py:644`, `bin/acorda.py:333`, `bin/colher_rc.py:104`, `bin/disjuntor.py:3929`, `bin/tests/test_colher_rc.sh:369` |
| **3. Continuidade** | O leitor destacado descartava o rc do titular. Agora registra `FIM` sob `lanca.lock`, pelo escritor da trilha, com o mesmo par, geração, PID, rc e identidade do recibo ou sua ausência. O juiz cruza esses dados com a publicação, o SHA e o recibo vivo. Fim ainda ausente fica pendente. Reescrita, geração ou publicação divergente, pausa, estacionamento e morte por sinal devolvem à sessão. `bin/codex_admissao.py:135`, `bin/codex_admissao.py:301`, `bin/acorda.py:186`, `bin/acorda.py:272`, `bin/acorda.py:320`, `bin/rc_sem_colher.py:478`, `bin/rc_sem_colher.py:563`, `bin/rc_sem_colher.py:881`, `bin/tests/test_colher_rc.sh:421` |
| **4. Reserva** | A deduplicação isolada por lançador confundia pares distintos. A reserva agora identifica par e recibo, e a retomada após o vencimento exige `SEM_GO`. A passagem grava a reserva antes do GO sob a trava existente. O selo cobre par distinto, reserva inconclusiva e duas passagens concorrentes. `bin/acorda.py:333`, `bin/rc_sem_colher.py:335`, `bin/rc_sem_colher.py:535`, `bin/tests/test_colher_rc.sh:449` |
| **5. Papel e execução** | A cabeça legada passava sem julgamento da execução. Cabeça e elo agora passam pelo mesmo reconhecimento de chamadas literais às portas conhecidas. Essa foi uma escolha de implementação para devolver à sessão qualquer lançador cuja execução a cópia não permita provar, inclusive um rótulo mecânico com comando vedado. Cron, colheita e espera herdam o resultado. `bin/acorda.py:93`, `bin/rc_sem_colher.py:563`, `bin/tests/test_colher_rc.sh:494` |
| **6. Pré-verificador** | O pré-verificador Codex de leitura pode sair em mão única com diff legível e aceite da volta. O juiz usa a V6 `colhido` do recibo vivo do RED e exige, na mesma linha, `RED-CERTO <obra> <teste> ok` e o SHA completo recebido pelo wrapper. Aceite ausente, abreviado, divergente ou contraditório, diff ilegível e rota com sonda devolvem à sessão. `app/docs/PROMPTS.md:3225`, `bin/acorda.py:145`, `bin/rc_sem_colher.py:395`, `bin/rc_sem_colher.py:607`, `bin/tests/test_colher_rc.sh:519` |
| **7. Triagem** | A colheita precisava distinguir a publicação instalada do candidato para validar a cabeça separada de leitura. Por isso `colher_rc.py` passou a fornecer essa identidade ao juiz. A leitura exige recibo ligado ao verificador e laudo e `.id` da mesma execução. O selo confere que um achado chega à sessão sem promover a inteira nem gravar veredito. `bin/colher_rc.py:104`, `bin/colher_rc.py:139`, `bin/rc_sem_colher.py:497`, `bin/disjuntor.py:1603`, `bin/tests/test_colher_rc.sh:568` |

Nas execuções locais, observei os sete casos falharem na base e sob os mutantes pelas asserções esperadas. A checagem final de sintaxe, `git diff --check` e a consulta à guarda dos seis arquivos passaram. A suíte completa da candidata final, a certificação pelo Code e pelo Opus, o disparo real em mão única no vercode e a medição posterior ficam [nao verificado]. A régua anterior fornecida foi de 276 turnos e 1,208 ponto de `%COTA` em 99 min. `bin/tests/test_rito.sh:163`, `bin/tests/test_colher_rc.sh:369`, `bin/tests/test_colher_rc.sh:893`, `bin/disjuntor.py:4007`, `x_3_contrato_3b.md:49`

### Mutantes contra a candidata

**1. Omitir `--encadeia` da chamada direta.** A porta fictícia fica sem plano armado. `bin/tests/test_rito.sh:163`

```diff
--- a/bin/tests/test_rito.sh
+++ b/bin/tests/test_rito.sh
@@ -190,5 +190,5 @@
         comando = saida.getvalue().partition(' comando=')[2]
         direto = ['env', f'CODEX_OBRA={OBRA}', 'CODEX_PAPEL=construtor', self.produtor,
-                  '--construtor', self.copia, '--encadeia', CADEIA, HASH, self.pergunta, resposta]
+                  '--construtor', self.copia, HASH, self.pergunta, resposta]
         esperado = (f'- estado: armada\n- quem: pista\n- sha: {HASH}\n'
                     '- travada por: construtor-v1/r.rc\n- lanca: red-v1/lanca.sh\n'
```

**2. Manter a publicação como origem do elo tardio.** O recorte de 270 s perde o próximo GO. `bin/tests/test_colher_rc.sh:369`

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -586,5 +586,5 @@
                     self.devolvidos[obra] = saida, 'leitura e decisao da sessao'
                     return None
-                rc, origem = saida, recibo[0] / 10**9
+                rc = saida
                 continue
             if self.pausada or estacionada:
```

**3. Aceitar o zero vivo como prova de término.** O recibo reescrito volta a avançar. `bin/tests/test_colher_rc.sh:421`

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -491,7 +491,5 @@
 
     def _recibo_do_fim(self, t, foto):
-        return (foto is not None and _zero(foto[2]) and len(t.fim) >= 3 and t.fim[0] == '0'
-                and t.fim[1].isdigit() and t.fim[2] == self._chave_recibo(foto)
-                and t.lancado_em * 10**9 <= foto[0] <= int(t.fim[1]))
+        return foto is not None and _zero(foto[2])
 
     def _laudo(self, rc, foto, laudo, sha, publicacao):
```

**4. Deduplicar pelo lançador.** O histórico de um par bloqueia outro gatilho. `bin/tests/test_colher_rc.sh:449`

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -535,4 +535,6 @@
     def _reservado(self, rc, lanca, foto):
         par = self._rel(rc), self._rel(lanca)
+        if par[1] in self.trilha.lancas:
+            return True
         tentativas = self.trilha.tentativas.get(par, ())
         chave = self._chave_recibo(foto)
```

**5. Restaurar a exceção da cabeça.** A cabeça com execução vedada fica elegível para GO. `bin/tests/test_colher_rc.sh:494`

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -599,4 +599,6 @@
                 return None
             execucao = AC._passo(self.raiz, lanca, sha, tipo)
+            if i == 0 and execucao is None and AC._arquivo(lanca):
+                execucao = AC.Execucao('red', lanca.read_text())
             if execucao is None or (execucao.tipo == 'triagem' and (
                 cadeia or not self._laudo(rc, foto, execucao.laudo, sha, versao)
```

**6. Voltar a exigir mão dupla.** O controle com diff identificado e aceite válido perde o GO. `bin/tests/test_colher_rc.sh:519`

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -607,5 +607,5 @@
                 red = (rc, foto[0] / 10**9) if i == 0 else red
                 if (red is None or not _aceite_red(self.relato, *red, sha, self.agora)
-                        or M._name_status(str(self.raiz), 'HEAD...' + sha) is None):
+                        or M.mao_unica(M._name_status(str(self.raiz), 'HEAD...' + sha))[0]):
                     self.devolvidos[obra] = rc, 'diff ou aceite RED-CERTO sem prova'
                     return None
```

**7. Dispensar o vínculo do laudo.** A colheita aceita a leitura com laudo trocado. `bin/tests/test_colher_rc.sh:568`

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -599,7 +599,5 @@
                 return None
             execucao = AC._passo(self.raiz, lanca, sha, tipo)
-            if execucao is None or (execucao.tipo == 'triagem' and (
-                cadeia or not self._laudo(rc, foto, execucao.laudo, sha, versao)
-            )):
+            if execucao is None or (execucao.tipo == 'triagem' and cadeia):
                 self.devolvidos[obra] = rc, 'execucao ou laudo sem prova'
                 return None
```

### Patch para o Opus

O caso 25 complementa a decisão 3. Usa o titular real sobre uma fixture para conferir lease, PID, `RC 143` e identidade do recibo verde deixado pelo executor morto por sinal. O mutante 3 permite o segundo GO. O patch passou por `bash -n` em memória. A execução do caso fica [nao verificado]. Os casos legados que publicam o recibo à mão depois da saída do lançador precisam de revisão para o vínculo novo. `bin/tests/test_acorda.sh:78`, `bin/tests/test_acorda.sh:725`, `bin/tests/test_acorda.sh:869`, `bin/codex_admissao.py:135`

```diff
--- a/bin/tests/test_acorda.sh
+++ b/bin/tests/test_acorda.sh
@@ -869,8 +869,64 @@
   _para pouso 'mutantes=mut_c5/lanca.sh pouso=fim_c5/lanca.sh' mut_c5 0 "$(_par c5 red_c5)" "$(_par red_c5 mut_c5)" [nao verificado]
 )
 
+# F1c: o titular conserva a lease depois do --uma-vez. Um zero escrito antes
+# de o executor morrer por sinal nao e prova para o proximo elo.
+caso_25() (
+  set -e
+  _arvore 25
+  mkdir -p "$A/app/docs" "$O/executor" "$O/candidato"
+  printf '# RELATO — esteira saas-hasner\n' > "$A/app/docs/RELATO.md"
+  cat > "$A/bin/suite.sh" <<'SUITE' [nao verificado]
+#!/bin/bash
+printf 'disparo\n' >> "$SELO_CONTADOR"
+[[ "$4" != mutante ]] || exit 0
+for _ in {1..150}; do
+  if [[ -f "${SELO_CONTADOR%/*}/libera" ]]; then
+    printf 'rc=0\n' > "$PWD/logs/OBRA-SELO/executor/r.rc"
+    kill -TERM "$PPID"
+    exit 0
+  fi
+  sleep 0.02
+done
+exit 70
+SUITE [nao verificado]
+  chmod +x "$A/bin/suite.sh" [nao verificado]
+  cat > "$O/executor/lanca.sh" <<'LANCA'
+bin/suite.sh --dir . --only core [nao verificado]
+rc=$?
+echo "rc=$rc" > logs/OBRA-SELO/executor/r.rc
+exit "$rc"
+LANCA
+  printf 'exec bin/suite.sh --dir . --only mutante\n' > "$O/candidato/lanca.sh"
+  _publica red 0
+  _plano red executor "$SHA" 'mutantes=candidato/lanca.sh'
+  _passa
+  _espera_contador 1
+  if flock -n "$A/logs/vagas/vaga.1" true; then
+    printf 'lease saiu com o --uma-vez\n' >&2
+    exit 1
+  fi
+  : > "$A/libera"
+  prazo=$((SECONDS + 4))
+  until grep -q $'\tFIM\t' "$D"; do
+    (( SECONDS < prazo )) || { printf 'FIM ausente apos sinal\n' >&2; exit 1; }
+    sleep 0.02
+  done
+  pid=$(awk -F '\t' '$2 == "LANCADO" {print $7}' "$D")
+  hash=$(sha256sum "$O/executor/r.rc"); hash=${hash%% *}
+  mtime=$(python3 -B -c 'import pathlib,sys; print(pathlib.Path(sys.argv[1]).stat().st_mtime_ns)' "$O/executor/r.rc")
+  awk -F '\t' -v pid="$pid" -v id="$mtime:$hash" '
+    $2 == "FIM" { split($7, d, " "); ok = NF == 7 && d[1] == pid && d[2] == 143 && d[4] == id }
+    END { exit !ok }
+  ' "$D"
+  _passa
+  _quieto 1
+  _igual lancamentos 1 "$(awk -F '\t' '$2 == "LANCADO" {++n} END {print n+0}' "$D")"
+)
+
+if (( $# == 0 )); then set -- {1..25}; fi
 falhou=0
-for n in {1..24}; do
+for n in "$@"; do
   "caso_$n"
   rc=$?
   if (( rc == 0 )); then
```

## 16/12 23:24 · sessao 7327b9dd7962 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: confirmar o registro real do subagente e corrigir a excecao por idade | onde: bin/disjuntor.py:652

**BLOQUEIA**

1. **Falta a confirmação exigida no subagente real.** O escritor demonstrado é `_lanca`, do teste. O B1 espera `toolUseResult.backgroundOutputPath` no mesmo registro que um `tool_result`. Retomar com o mesmo JSONL preserva o vínculo. Se o fork copiar o resultado, o B1 aceita o caminho herdado. Se o resultado ficar fora do arquivo, perde o vínculo e pode cortar com filho vivo. Formato do harness, retomada e fork reais [nao verificado]. O B1 lê o JSONL inteiro do agente. A cauda é do transcript da sessão e, se truncada, deixa o Stop sem candidato a `TaskStop`. `x_brief.md:19`, `bin/tests/test_disjuntor.sh:314`, `bin/disjuntor.py:628`, `bin/disjuntor.py:652`, `bin/disjuntor.py:689`, `bin/disjuntor.py:516`, `bin/hook_stop_fila1.py:1714`.
2. **Idade descarta opacidade contra a decisão 5.** Zumbi e PID que sumiu podem ser descartados. Nascer antes do lançamento deixa aberta a possibilidade de receber o FD depois. Mesmo assim, o código descarta o PID ilegível. As três releituras respeitam a decisão enquanto o erro persistente continuar em `nao sei`. Um filho permanente com FD correspondente segura o B1 enquanto o mantiver aberto. Um opaco persistente do mesmo UID, inclusive um `sshd` novo que caia depois do corte temporal, pode segurar também agentes alheios indefinidamente. O brief aceita a proteção pelo vínculo e pelo `nao sei`. Ocorrência em SSH real [nao verificado]. `x_brief.md:20`, `x_brief.md:22`, `bin/disjuntor.py:565`, `bin/disjuntor.py:581`, `bin/disjuntor.py:599`, `bin/disjuntor.py:617`, `bin/disjuntor.py:679`.

**FILA**

1. **Prazo.** O PreToolUse reavalia por agente a cada 60 s, sob a trava do estado. Só varre no limiar do disparo e com saídas registradas. Repete só os PIDs opacos, com 150 ms de espera programada e sem teto para o trabalho total. Mediana comum 82,1 → 83,3 ms. Maior varredura medida 169,7 ms. Prazo efetivo e estouro [nao verificado]. `bin/disjuntor.py:150`, `bin/disjuntor.py:396`, `bin/disjuntor.py:604`, `bin/disjuntor.py:667`, `bin/disjuntor.py:698`, `.claude/settings.json:68`, `x_duracao.txt:4`, `x_taxa.txt:3`.
2. **Mutantes.** O sem-filho caiu pelas duas bordas (`rc=3`). O de qualquer agente tem controle pertinente, mas `rc=4` também pode vir de opacidade. O de citação altera junto o corte para `ini`, o que já torna elegível o opaco da própria prova. O segundo controle sobrescreve `rc=3` com `rc=4`, e a repetição depende do momento em que nasce o opaco alheio. `x_mutantes.txt:6`, `x_mutantes.txt:8`, `bin/tests/test_disjuntor.sh:370`, `bin/tests/test_disjuntor.sh:381`, `bin/tests/test_disjuntor.sh:387`, `bin/tests/test_disjuntor.sh:393`, `bin/tests/test_disjuntor.sh:2165`.
3. **Docstring.** O corte descrito como hora do primeiro lançamento pode vir da primeira linha datada, com um segundo de folga. A afirmação de que todo processo em saída fica ilegível está [nao verificado]. `bin/disjuntor.py:560`, `bin/disjuntor.py:594`, `bin/disjuntor.py:599`, `bin/disjuntor.py:658`.

## 16/12 23:23 · sessao a15466c4ccb3 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o diff 19a2 e encaminhar o núcleo independente ao integrador | onde: app/ponto/motor_calculo_v2.py:3169

### 1. Aval, base e lei

Os três sítios conferem na cópia. O alerta tem as guardas da entrada e da saída em `:2036` e `:2094`, chamadas com a janela provisória em `:3393–3396`. O fechamento do grupo está em `:3152–3169`, com uma chamada de dobra por par em `:3169`. A primeira dobra por par está em `:3504–3507`. O blob do motor coincide com a origem declarada no patch. A identidade do commit completo `309f5bca4` está [nao verificado]. `app/ponto/motor_calculo_v2.py:2036` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3393` · `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/motor_calculo_v2.py:3504` · `x_diff_motor_19a2.patch:2`

O aval novo resolve a ambiguidade apontada na conferência anterior. Para esta cura, vale a lista fechada da cópia indicada, com o restante do V2 preservado. No recorte, a L-085 dá o dia de início julgado, a L-086 emendada e a L-097 dão a dobra pelo ciclo, e a L-095 sustenta uma única materialização do resultado. O V2 manda calar a medição provisória e fechar a dobra depois de consolidar. A regra de domingo previsto da L-086 segue vigente. `x_conferencia_v2.md:1` · `x_avais_motor.txt:9` · `x_aval.txt:1` · `x_aval_v2.txt:1` · `LEIS.md:115` · `LEIS.md:117` · `LEIS.md:119` · `LEIS.md:120`

### 2. R8 nas duas pontas

**Cabe inteiro na lista.** Em `:3393`, o dicionário `padrao` pode carregar a permissão de publicar, derivada de `autorizado`. As guardas de `:2036` e `:2094` leem essa chave com publicação habilitada por padrão para os outros chamadores. Assim, o recorte usado só para medir fica mudo quando há autorização. Com `não` ou silêncio, o recorte é definitivo e acusa quando passa do teto. As assinaturas atuais já recebem o dicionário por `_j`. `app/ponto/motor_calculo_v2.py:2001` · `app/ponto/motor_calculo_v2.py:2036` · `app/ponto/motor_calculo_v2.py:2041` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3392` · `app/ponto/motor_calculo_v2.py:3412`

**Fora da lista no desenho da 19a2:** `:2001` acrescenta o parâmetro à entrada e `:2041` acrescenta o mesmo parâmetro à saída. As duas mudanças são dispensáveis pelo caminho acima. A releitura da entrada para pontualidade em `:4234` é outra passagem. O R8 existente verifica o alerta da **saída**, com 800 min trabalhados, 420 noturnos, HE50 de 80 min e HE100 zero no autorizado. Execução do R8 e cobertura equivalente da entrada [nao verificado]. `app/ponto/motor_calculo_v2.py:2001` · `app/ponto/motor_calculo_v2.py:2041` · `app/ponto/motor_calculo_v2.py:4234` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:129` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:232`

### 3. Dobra no fechamento do grupo

**A mudança no motor da passagem `he_por_jornada` cabe na lista.** Em `:3504–3507`, devolver o par elegível em dia de dobra com a partição já medida, antes do escritor por par e do anúncio de pagamento. Em `:3152–3169`, preparar a janela noturna e chamar `_escrever_dobra_do_dia(pares, janelas=janelas)` uma vez, sob o `if` positivo do juiz existente e antes do banco. O anúncio, se emitido, usa o total devolvido pelo escritor do grupo. A saída antecipada no ramo elegível deixa `:3508–3511` no caminho anterior. A guarda do laço em `:3168–3169` pode reservar o split de `:3170–3171` para o feriado simples. O selo exige a chamada sob o juízo positivo do dia. `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/motor_calculo_v2.py:3170` · `app/ponto/motor_calculo_v2.py:3182` · `app/ponto/motor_calculo_v2.py:3474` · `app/ponto/motor_calculo_v2.py:3504` · `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:164`

| Passagem | Resultado exigido |
|---|---|
| Um par, com ou sem prorrogação | Uma chamada no grupo. Com `janelas=None`, o split usa a regra noturna do próprio par. `app/ponto/motor_calculo_v2.py:3155` · `app/ponto/motor_calculo_v2.py:1248` |
| Dois pares, sem prorrogação | Uma chamada com ambos. O suprimido pode alcançar o diurno do outro par, por isso duas chamadas com `[p]` são insuficientes. `app/ponto/motor_calculo_v2.py:835` · `app/ponto/motor_calculo_v2.py:2213` |
| Dois pares, com prorrogação | Unir as janelas quando houver trechos, atualizar o noturno trabalhado e usar a janela unida na única dobra do grupo. A chamada de dobra também precisa alcançar o caso em que não se formou janela unida. `app/ponto/motor_calculo_v2.py:3155` · `app/ponto/motor_calculo_v2.py:3167` |
| Feriado sem C9 | Um par pago do caminho elegível entra na dobra pelo juiz do feriado. O escritor exclui `he_retida_c9` e bases sem minutos. O feriado simples conserva seus ramos próprios. A folga-feriado tem a ressalva abaixo. `app/ponto/motor_calculo_v2.py:2200` · `app/ponto/motor_calculo_v2.py:3173` · `app/ponto/motor_calculo_v2.py:3496` |
| Fora de `he_por_jornada` | A saída antecipada deve ser condicionada à versão elegível. O 12x36 anterior e os reutilizadores do cálculo por par chegam a `:3507`. Partido e Comercial têm chamadas próprias, fora deste aval. `app/ponto/motor_calculo_v2.py:905` · `app/ponto/motor_calculo_v2.py:3507` · `app/ponto/motor_calculo_v2.py:3772` · `app/ponto/motor_calculo_v2.py:3949` · `app/ponto/motor_calculo_v2.py:4035` · `app/ponto/motor_calculo_v2.py:4216` |

**Fora da lista, para fechar também a folga-feriado sem C9:**

- `app/ponto/calculador/regras.py:425–438` usa C9 ou a regra genérica do ciclo para classificar a folga. No 12x36 sem C9, essa regra genérica é simples mesmo quando a CCT habilitou a dobra no motor. Nos caminhos sem C9 que chegam à rubrica, `:440–457` ainda deriva o noturno. `app/ponto/calculador/regras.py:321` · `app/ponto/calculador/regras.py:425` · `app/ponto/calculador/regras.py:440` · `app/ponto/motor_calculo_v2.py:4308` · `app/core/regua_cct.py:481`
- `app/ponto/services/dia_pago.py:154–160` lê a dobra publicada quando há C9 e deriva a dobra dos demais. Mensal e diária chamam esse helper. Isso prova a derivação residual onde o ramo é alcançado. Pagamento duplicado em produção [nao verificado]. `app/ponto/services/fechamento.py:1497` · `app/ponto/services/dia_pago.py:154` · `app/ponto/services/dia_pago.py:284`
- `app/ponto/motor_calculo_v2.py:1792–1795` também exclui o ciclo 12x36 da exceção ao bloqueio de dia sem previsto, inclusive quando a CCT liga a dobra. Se a folga elegível sem C9 cai nessa guarda, o par pode chegar zerado à consolidação. A ocorrência na população dada está [nao verificado]. `app/ponto/motor_calculo_v2.py:1764` · `app/ponto/motor_calculo_v2.py:1787` · `app/ponto/motor_calculo_v2.py:1792` · `app/ponto/motor_calculo_v2.py:3016`

**Lei para Ronald.** A L-086 emendada e a L-097 respondem pelo ciclo, e a L-095 responde pela leitura da dobra já materializada. O que volta ao chat é a autorização dos sítios adicionais. Frase para decidir **“Autoriza nesta volta ajustar `motor_calculo_v2.py:1792–1795`, `calculador/regras.py:425–457` e `services/dia_pago.py:154–160` para a folga-feriado elegível sem C9 consumir a dobra consolidada do ciclo/CCT, preservando a recusa vigente e o caminho legado?”** `LEIS.md:115` · `LEIS.md:117` · `LEIS.md:120` · `app/docs/PROMPTS.md:3251` · `x_aval.txt:1`

### 4. Blocos do diff 19a2, numerados pela base

| Bloco | Conferência |
|---|---|
| `:1995–2007` | **Fora.** Altera a assinatura em `app/ponto/motor_calculo_v2.py:2001`. |
| `:2030–2047` | **Misto.** Guarda de `:2036` dentro, assinatura de `:2041` fora. `app/ponto/motor_calculo_v2.py:2036` · `app/ponto/motor_calculo_v2.py:2041` |
| `:2088–2100` | **Dentro.** Altera a guarda em `app/ponto/motor_calculo_v2.py:2094`. |
| `:3162–3174` | **Dentro.** Altera `:3168`, mas `:3169` ainda escreve por par e `:3507` continua sendo a primeira chamada. `app/ponto/motor_calculo_v2.py:3168` · `app/ponto/motor_calculo_v2.py:3507` |
| `:3388–3402` | **Dentro.** Altera as chamadas em `:3394–3396`; o parâmetro depende das duas assinaturas fora da lista. `app/ponto/motor_calculo_v2.py:3394` · `app/ponto/motor_calculo_v2.py:2001` · `app/ponto/motor_calculo_v2.py:2041` |

### 5. O que pode seguir ao integrador

- **Vínculo canônico, par certificado, jornada dona e crédito único pelos mesmos PKs.** Seguem os trechos de alimentação e composição. A comparação própria de `data_fim` em `fechamento.py:389` tem resposta escrita: a juíza resolve a vigência, inclusive a da geradora encerrada. O teste dos mesmos PKs confere 240 min nas duas ordens de vínculos. `x_aval_v2.txt:1` · `app/escala/alimentacao.py:240` · `app/escala/alimentacao.py:294` · `app/ponto/services/fechamento.py:385` · `app/ponto/services/fechamento.py:389` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:101` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:118`
- **Apuração definitiva e validade da decisão até a lavra.** Seguem a trava do colaborador, a releitura e a reapuração quando a foto muda, mais o teste concorrente exigido pelo V2. O teste localizado intercala a mudança por mock. A prova em duas transações está [nao verificado]. `x_aval_v2.txt:1` · `app/ponto/portas/he.py:219` · `app/ponto/services/fechamento.py:1380` · `app/ponto/services/fechamento.py:1387` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243`
- **Lavra e leitura do resultado, versão de HE da comp. 11, transporte e leitura do C9 já julgado, bloqueio mínimo do export sem certificação e segunda aprovação com `ValueError`.** Essas frentes podem ser integradas contra os contratos existentes. A aceitação das rubricas novas de feriado depende da correção do motor e da conferência dos consumidores. A segunda aprovação tem resposta expressa no V2 e teste do contrato anterior. `x_aval_v2.txt:1` · `app/ponto/services/cartorio.py:162` · `app/ponto/turnos.py:73` · `app/ponto/services/teto_na_lista.py:93` · `app/ponto/services/fechamento.py:1719` · `app/folha/porta_export.py:1641` · `app/ponto/services/fechamento.py:1923` · `app/folha/tests/test_porta_folha.py:58`

A triagem dos testes e a preparação da matriz de isolamento também podem seguir. Resultado da matriz, teste concorrente, ruff, mypy, impacto nas competências 09 e 11 e efeito em produção [nao verificado]. `x_aval_v2.txt:1` · `x_avais_motor.txt:7` · `x_avais_motor.txt:8` [nao verificado]

## 16/12 23:23 · sessao 36a0f4d45065 · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: exigir status aprovado na consulta e testar a reabertura nas duas portas | onde: app/ponto/services/ausencia.py:258

**BLOQUEIO**

1. **Ausência pendente recebe aviso de abono.** Um atestado rejeitado no mesmo dia pode passar pela prévia e ser reaberto como `aguardando_documento` ou `aguardando_decisao`. As duas portas chamam a consulta sobre essa linha. A consulta lê o efeito do tipo e, havendo batida, mostra um aviso reservado a abono aprovado. O defeito novo é o aviso na reabertura. Ocorrência em produção [nao verificado]. `app/ponto/turnos.py:2972` `app/ponto/services/ausencia.py:563` `app/ponto/services/ausencia.py:1524` `app/ponto/services/ausencia.py:1080` `app/ponto/services/ausencia.py:258` `app/ponto/services/veredito_celula.py:538` `app/core/views_ia.py:1009`

**FILA**

1. **Custo e leitores.** O contador mede a semana ISO anterior. Os demais têm recortes próprios e o teto da pauta usa a semana da execução. Soma um SELECT de aprovadas e até sete releituras do histórico de batidas por abono, com cargas adicionais de células e vínculos. A API do DP ganha uma linha e pode subir `total_aceso`. A revisão geral e o command ganham uma linha e somam em `acesos` quando ela acende. Custo aceitável em produção [nao verificado]. `app/ponto/services/vigia_ausencia.py:54` `app/ponto/services/vigia_ausencia.py:88` `app/ponto/turnos.py:3167` `app/ponto/turnos.py:3211` `app/pautas/semanal.py:213` `app/api/views_mensageria.py:1427` `app/api/views_mensageria.py:2229` `app/ponto/management/commands/vigiar_familia_ausencia.py:24`
2. **Pauta recorrente.** Pode nascer toda semana com “sem mudança”, mesmo com outros casos. O resumo pode omitir a linha, a frase cita só o primeiro registrador e as APIs descartam `ocorrencias`. Mantém-se na fila da revisão semanal. `x_brief_c4.md:7` `app/pautas/semanal.py:174` `app/pautas/semanal.py:245` `app/ponto/services/vigia_ausencia.py:67` `app/api/views_mensageria.py:1428` `app/api/views_mensageria.py:2232`
3. **Relógio e mutantes.** As asserções antigas ficaram. A data fixa deixa de passar pelo ajuste de `d_rec` junto ao corte do dia 21. O recorte registra a queda dos mutantes nos testes esperados. M2 mistura retratação e dia civil, mas cai também no caso de só retratadas. `app/ponto/tests/test_veredito_view.py:16` `app/ponto/tests/test_veredito_view.py:38` `app/colaboradores/models.py:46` `x_red.txt:6` `x_red.txt:14`
4. **Rótulos.** Vigia e command dizem oito e 08:42, conforme o cron. Ainda há cinco ou sete nas APIs, na ferramenta e no teste. A API do DP ainda anuncia 07:30. `app/ponto/services/vigia_ausencia.py:3` `app/ponto/management/commands/vigiar_familia_ausencia.py:3` `app/config/crons.py:790` `app/api/views_mensageria.py:1411` `app/api/views_mensageria.py:1432` `app/api/views_mensageria.py:2209` `mensageria/nucleo/ferramentas.py:1680` `app/ponto/tests/test_a6_vigia_familia_ausencia.py:15`

**Portas, c4 e c6**

- Os cinco casos têm testes HTTP e a candidata do anexo passou. Na leitura das variantes, sem fim vale um dia para tipo comum e vai até hoje para tipo aberto. Minutos e a flag de parcial seguem o critério de batida no dia do turno. Marca de outro posto ou empresa entra se for do mesmo colaborador e o juiz a atribuir ao turno. A consulta reutiliza os juízes de dia, batida e efeito vigente. Execução das variantes [nao verificado]. `x_red.txt:1` `app/ponto/tests/test_veredito_view.py:83` `app/ponto/tests/test_veredito_view.py:110` `app/ponto/tests/test_aviso_abono_dia_trabalhado.py:36` `app/core/tests/test_haiku_cirurgico.py:107` `app/ponto/services/ausencia.py:258` `app/ponto/turnos.py:2931` `app/ponto/turnos.py:3167` `app/ponto/models.py:854`
- A c4 fecha o bloqueio transacional da c3. A exceção sobe e desfaz o dia no `atomic` do Resolver, depois do fecho do fio e do log. No Haiku, desfaz lançamento e auditoria no novo `atomic`. Em sucesso, o aviso só chega à cópia de `acoes` usada na resposta e ao texto do JSON. O comparador lê a chave na auditoria, e a trilha do Haiku lê `motivo`. `app/ponto/services/veredito_celula.py:365` `app/ponto/services/veredito_celula.py:524` `app/ponto/services/veredito_celula.py:532` `app/core/views_ia.py:998` `app/core/views_ia.py:887` `app/chamados/juizes.py:1513`
- No Haiku, o `on_commit` da ausência passa a rodar depois da consulta e é descartado no rollback. A invalidação de folha continua síncrona, sem recálculo. O cartório tem caminho de push síncrono antes do commit. Disparo desse ramo no cenário de falha [nao verificado]. `app/ponto/signals.py:179` `app/ponto/signals.py:311` `app/ponto/services/ausencia.py:729` `app/ponto/services/fechamento.py:1963` `app/ponto/services/cartorio.py:2154` `app/ponto/management/commands/detectar_ausencias.py:790`
- **C6 pega o segundo e o terceiro dia.** Qualquer trilha nova de veredito nas duas células derruba o teste. No primeiro, exige uma linha do Resolver pela chave `acoes`. O anexo registra a queda do mutante por tirar a consulta do `atomic`. O lote ainda consulta por dia, e o texto do aviso no lote segue para a fatia 2. `app/ponto/tests/test_veredito_view.py:187` `app/ponto/tests/test_veredito_view.py:193` `x_red.txt:11` `app/ponto/views.py:3653` `app/ponto/views.py:3679` `x_brief_c4.md:7`

## 16/12 23:20 · sessao 27728af08432 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir os dois selos por fase e devolver a cura ao opus construtor | onde: bin/suite_impacto_host.sh:28

### 1. Vigência em 16/12

A volta r3 parou em `test_codex_pergunta.sh`. O executor cortou o selo aos 300 s com rc `124` e devolveu `71/VOLTA_INFRA`. O `FALHA IMPACTO` do anexo é a mensagem do agregador. O resultado integral do selo no SHA r3 é [nao verificado]. A inteira `pre-opus` e a de `pouso` também exigem rc `0` da bateria de host para começar. `x_volta_r3.txt:2`, `x_volta_r3.txt:6`, `bin/suite_impacto_host.sh:24–37`, `bin/suite_impacto.py:301–306`, `bin/volta_intermediaria.sh:74–82`.

| Corte | Vigência e condição literal |
|---|---|
| **SELOS-LENTOS-TETO-1312-1115** | Vigente na cópia. Só `test_censo_antes_da_vaga.sh` tem **420 s**. `test_codex_n_vagas.sh`, `test_b3_solta_sozinho.sh` e os demais têm **300 s**. A fatia 2/2 fica sem vez até 16/12 às 18h e deve trazer os 168 mutantes de volta aos 300 s. Esse horário é o fim da espera da fatia. A remoção do teto de 420 s depende da entrega dela. `app/docs/BACKLOG.md:1524–1525`, `bin/suite_impacto_host.sh:8–17`. |
| **TETO-HOST-1212-0715** | Encerrado com SELOS-LENTOS no comboio de 13/12 às 14h22. O limite externo era 15/12 às 07h15. Só cobria `test_codex_n_vagas.sh`, `test_censo_antes_da_vaga.sh` e `test_b3_solta_sozinho.sh`, na volta e na inteira do comboio, com **rc 124 e zero `FALHA` até o corte**. Exigia prova integral verde dos três, sem teto, uma vez em separado no SHA de cada pouso. `app/docs/CORTES.md:317`, `app/docs/CORTES.md:674`, `app/docs/BACKLOG.md:1524`, `app/docs/RELATO.md:4444–4445`. |
| **COMBOIO-POUSA-JA-V2-1312-1306** | Consumido no mesmo pouso. Acrescentava `test_codex_pergunta.sh`, `test_suite_motivo.sh` e `test_disjuntor.sh` à regra anterior **só naquele pouso**, com corte em 300 s, zero `FALHA` do selo e prova integral verde sem teto no SHA que pousasse. Mantinha bateria, inteira verde, opus final completo por obra e `APROVA-DIFF`. Substituiu inteiro o 1300. `x_aval_comboio_v2.txt:1`, `app/docs/PROMPTS.md:3880`, `app/docs/BACKLOG.md:3313–3314`, `app/docs/RELATO.md:4444–4445`. |
| **VERMELHO-DE-BASE-HOST-1312-0010** | Venceu, no máximo, em 15/12 às 07h15. Valia na bateria **de pouso**, para vermelho real com mesmo selo, montagem, rc e saída byte a byte na main que era base do pouso. Exigia gravar os dois SHAs, rc e saídas, e mostrar por arquivo que o diff poupava tudo o que o selo lia ou testava. Excluía `124` expressamente. O pai `0612-2210` era nominal para `Fatia2RegistroTest` e `test_alarme_vigia_a_sessao.sh`, com expiração por item no pouso da dona. A remoção do alarme pousou. Para `Fatia2RegistroTest`, a comparação é pelo mesmo teste e assert. `app/docs/PROMPTS.md:3613–3614`, `app/docs/PROMPTS.md:3617`, `app/docs/BACKLOG.md:2897`, `app/docs/BACKLOG.md:3312`. |

**Nenhum aval vigente libera esta volta ou dá passagem geral a uma obra que toque `bin/`.** `SELO-SO-QUANDO-MUDA` delimita a volta. Toque em `bin/`, `.claude/`, `CLAUDE.md` ou `app/docs/` aciona a bateria. No anexo, o próprio executor anunciou `app/docs/BACKLOG.md`. O rito desta obra exige volta verde, inteira verde, opus final completo para a pétrea e `APROVA-DIFF` do diff guardado por obra antes do merge. O digest cobre o diff inteiro, exceto `app/docs/`. `x_volta_r3.txt:1`, `app/docs/CORTES.md:678`, `CLAUDE.md:146–150`, `CLAUDE.md:301–307`, `.claude/skills/cura-e-selos/SKILL.md:38–54`, `bin/disjuntor.py:2488–2499`, `bin/disjuntor.py:2549–2589`.

### 2. Encurtar ou repartir, e quem constrói

**É permitido como cura técnica**, com cada caso, controle e mutante preservado e com veredito obrigatório pela bateria normal. Ela descobre cada `test_*.sh` e aplica o teto por arquivo. `SO_CASOS` é uma sonda de RED/GREEN que sai `3` quando verde e omite a bateria de mutantes. O selo irmão usa esse modo e exige os dois nomes atuais na lista fechada. Uma repartição precisa preservar esses contratos. `CLAUDE.md:22–32`, `CLAUDE.md:189–192`, `.claude/skills/paradas-e-avais/SKILL.md:40–49`, `bin/suite_impacto_host.sh:8–37`, `bin/tests/test_codex_pergunta.sh:1325–1330`, `bin/tests/test_wrapper2_lista_fechada.sh:39–43`, `bin/tests/test_wrapper2_lista_fechada.sh:65–70`.

**Nesta obra, constrói o opus, em `wt-*`.** A obra abriu em 05/12, antes do corte 0950 de 12/12, e os dois selos são pétreos pela `JUIZ-FECHADA`. O despacho anterior para repartir o selo B3 na mesma obra aplicou esse rito. Em obra pétrea aberta depois do 0950, os itens entregues e seus selos, inclusive mistos, passam ao Codex após o pouso da adaptação do wrapper e do disjuntor. O opus constrói `deploy.sh`, `raspar_publico.py`, seus selos exclusivos e `.git*`. A guarda desta cópia ainda recusa caminhos da lista fechada no inventário do Codex. `app/docs/BACKLOG.md:2539`, `app/docs/CORTES.md:681–682`, `app/docs/RELATO.md:5427`, `CLAUDE.md:280–284`, `CLAUDE.md:293–305`, `bin/codex_pergunta.sh:293–302`, `bin/codex_pergunta.sh:347–357`.

### 3. Onde vai o tempo e qual é o menor desenho

- **`test_codex_pergunta.sh`.** A forma relê o wrapper por ocorrência de `python3 -I`. O corpo roda quatro papéis de leitura e **171 casos** contra o original. `_nova_wt` faz `git worktree add` e `_roda` abre o wrapper em outro processo, com Codex falso. `c_lista_grande` cria 900 entradas Git. Revalidação e pausa sondam a cada 50 ms, com até 200 iterações nas esperas limitadas. Os testes de FIFO usam `timeout 20` como limite de guarda. Depois, cada uma das **178 linhas de mutação** abre um Python, relê o original, regrava o wrapper e repete o caso associado. A r3 imprimiu a prova de forma e cortou antes do placar final de mutantes. `bin/tests/test_codex_pergunta.sh:58–76`, `bin/tests/test_codex_pergunta.sh:124–161`, `bin/tests/test_codex_pergunta.sh:287–295`, `bin/tests/test_codex_pergunta.sh:328–342`, `bin/tests/test_codex_pergunta.sh:622–631`, `bin/tests/test_codex_pergunta.sh:1005–1011`, `bin/tests/test_codex_pergunta.sh:1290–1338`, `bin/tests/test_codex_pergunta.sh:1514–1545`, `x_volta_r3.txt:2–5`.
- **`test_disjuntor.sh`.** Há provas iniciais de espelho e cópia fiel, **47 casos normais, 44 controles e 200 mutantes declarados**. Cada controle e mutante prepara uma raiz gravável, copia os instrumentos e consulta a base do checador. Cada mutante ainda lança Python para aplicar a edição e repete o caso inteiro. Casos como `b3_codex` repetem triagens e merges Git reais. Entre as esperas, `trilha_relato` exercita o prazo do escritor sob trava, `b3cx_trava` o prazo do estado, e `b3cx_resposta_trava` espera **4 s** sondando que a resposta ainda não apareceu, além de duas pausas de 0,3 s. Os `sleep 15/30` dos detentores de trava são interrompidos nos caminhos normais desses casos. `bin/tests/test_disjuntor.sh:741–750`, `bin/tests/test_disjuntor.sh:1223–1233`, `bin/tests/test_disjuntor.sh:1349–1368`, `bin/tests/test_disjuntor.sh:1537–1546`, `bin/tests/test_disjuntor.sh:1780–1793`, `bin/tests/test_disjuntor.sh:1855–1870`, `bin/tests/test_disjuntor.sh:1925–2006`, `bin/tests/test_disjuntor.sh:2319–2326`, `bin/disjuntor.py:375–386`, `app/core/esteira_vigia.py:850–863`.

**Menor repartição a ensaiar, sem contar com ganho de otimização.** Dois selos para `codex_pergunta`, frente aos 348–363 s históricos. Três para `disjuntor`, frente aos 613–661 s históricos, porque dois de 300 s sequer comportam essa carga serial. Distribuir por **tempo medido**, mantendo cada cenário inteiro, fixture gravável própria e um inventário que confira a união de casos, controles e mutantes. Preservar os nomes atuais e a interface `SO_CASOS`. Para tentar reduzir antes de repartir, os primeiros pontos a medir são a geração em lote das mutações do wrapper e a preparação de uma cópia fiel reutilizável como molde para as raízes descartáveis do disjuntor. `app/docs/RELATO.md:5325`, `app/docs/RELATO.md:5556`, `app/docs/RELATO.md:5796`, `x_aval_comboio_v2.txt:1`, `bin/tests/test_codex_pergunta.sh:1520–1539`, `bin/tests/test_disjuntor.sh:1925–1943`, `bin/tests/test_disjuntor.sh:1979–2006`.

**Caber com folga no r3 está [nao verificado].** Falta cronometrar, na mesma montagem de host e sem bateria concorrente, preparação, casos originais, controles, cópia/aplicação por mutante e execução de cada caso associado. Depois, medir cada arquivo proposto no SHA da cura, pela bateria normal, com o inventário completo e rc `0`. Usaria **270 s por arquivo** como meta de engenharia para deixar 30 s de margem. `app/docs/PROMPTS.md:3870`, `bin/suite_impacto_host.sh:8–37`, `bin/suite_impacto_host.sh:57–75`.

### 4. Outros selos acima de 300 s nos anexos

- `test_suite_motivo.sh`: **368 s**, verde sem teto na árvore anterior do comboio. `x_aval_comboio_v2.txt:1`, `app/docs/PROMPTS.md:3880`.
- `test_censo_antes_da_vaga.sh`: **362,8 s** na o10, com 168 mutantes mortos. Tem teto próprio de 420 s. `x_aval_selos_lentos.txt:1`, `app/docs/BACKLOG.md:1524`.
- `test_b3_solta_sozinho.sh`: **332 s** na medida j7, dos quais **208 s** antes do primeiro mutante. Também há medidas abaixo do teto, **296 s** na base anterior e **270 s** na j19. `app/docs/RELATO.md:5325`, `app/docs/RELATO.md:5427`, `app/docs/RELATO.md:5796`.

Tempo integral desses três no SHA r3 e medida anexa acima de 300 s para `test_codex_n_vagas.sh` [nao verificado]. O `test_ensaio_fora_do_postgres_de_prod` aparece como vermelho de montagem na vp2, sem duração acima do teto demonstrada. `app/docs/RELATO.md:5850`.

### 5. O que exigiria decisão nova

A lei escrita resolve o **rito atual**. A lacuna só surge se a pergunta for **autorizar passagem excepcional com o timeout ainda presente**. O PRINCÍPIO e a L-105 exigem suite verde. A L-074 define o veredito pelo rc. `SELO-SO-QUANDO-MUDA` define quando a bateria entra. `TETO-HOST-ESCOPO` liberava alterações do executor fora do teto. `SELOS-LENTOS-TETO` só cobre o censo. `0715` e `1306` encerraram. `0010` venceu e excluía `124`, e `2210` tem outros nomes. O contrato v2 exige a volta verde antes da inteira. Nenhum desses textos dá o novo `!`. `CLAUDE.md:162–174`, `app/docs/LEIS.md:103`, `app/docs/LEIS.md:133`, `app/docs/CORTES.md:674–678`, `app/docs/BACKLOG.md:1524–1525`, `app/docs/BACKLOG.md:2539`, `app/docs/PROMPTS.md:3613–3614`, `app/docs/PROMPTS.md:3880`.

- **A. Curar os selos sob o teto vigente.** Custo de perfil, construção pétrea e nova prova no SHA da cura, seguida de volta, inteira e opus final. É o caminho já autorizado. `CLAUDE.md:293–307`, `.claude/skills/paradas-e-avais/SKILL.md:40–49`, `.claude/skills/cura-e-selos/SKILL.md:49–54`.
- **B. Pedir `!` literal e temporário para os nomes comprovados.** Fixar escopo, dono, expiração, `124` com zero `FALHA` até o corte e prova integral verde sem teto no SHA de cada pouso, mantendo os demais portões. Custo de conferência e prova adicional por SHA. Só `codex_pergunta` e `disjuntor` já somavam **15 min 46 s** na árvore anterior do comboio. O custo na r3 é [nao verificado]. `CLAUDE.md:189–203`, `CLAUDE.md:219–226`, `app/docs/CORTES.md:674`, `x_aval_comboio_v2.txt:1`.

_3471 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
