# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 09:06** · publicado em **06/12/2026 09:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 09:06 · sessao 0867bccec22c · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: unificar a classe no T4.2 e inverter o RED da lavra fechada | onde: app/chamados/tests/test_o66_classe_c_memoria.py:291-317

leis lidas: LEI-AKITA 2/5/9/11 `CLAUDE.md:14-36`, O66-CURA e GRADE-E-O66 item 2 `app/docs/PROMPTS.md:3550-3551`, LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO `app/docs/BACKLOG.md:732-733`, juiz `esta_desligado` `app/docs/CORTES.md:524`, GRADE-SEM-VÍNCULO (b) `app/docs/PROMPTS.md:1437-1438`, DINHEIRO 1 `.claude/skills/dinheiro-e-exportacao/SKILL.md:15-29`, REGEN `app/ponto/portas/regen_exportada.py:2-19`, TRES-DA-MANHA-0612-0905 item 3 no enunciado, localização na cópia [nao verificado].

### 1. T4.2 hoje

`_fora` é uma variável local de `grade_da_celula(colab, ini, fim, *, celulas=None, escalas=None)`. Com `d` = dia, `D` = demissão, `A` = admissão e `F` = `_teve_fato`, o predicado exato é `(D and (d > D or (d == D and not F))) or (A and d < A and not F)`. `F` é `bool(ata.get('minutos_realizados')) or int(n_celulas or 0) - int(n_missing or 0) > 0`. Lâmpada dispensada lavrada pode satisfazer `F`. O predicado dispensa `esta_desligado` e `n_bat`. Depois de `D`, dá `fora_vinculo` mesmo com fato e devolve a base com minutos zerados. `app/escala/services/leitor_celula.py:350-393`

Quem executa `_fora` é o próprio laço da grade. O cartório chama a grade para um dia com a ata **desta lavra**. Folha, tarefa do dia e supra-juiz de comando também leem a porta pública. `app/ponto/services/cartorio.py:1459-1466` · `app/folha/export.py:329-338` · `app/chamados/services/tarefa_do_dia.py:696` · `app/ponto/management/commands/supra_juiz.py:129`

### 2. GRADE-E-O66-LEI-0512-2045, item 2 literal

> (2) Resposta a lei O66 das 20:23: DECIDIDO PELA LEI-DESLIGADO-NAO-TRAVA + DESLIGAR-LIQUIDA-TUDO (13/11): a demissao manda, lida pelo juiz esta_desligado; dia depois da demissao SEM batida nao e exigivel (col970: 0 batidas depois de 18/10). Desligado COM batida depois da demissao e cadastro errado, nao codigo: col510 emp4 tem 237 batidas depois de 06/02 -> nenhuma cura por codigo nele, linha para o DP (readmissao) e medir se as horas dele estao fora do TXT. Medir a comp 11 (78 sem canal) separando: desligado sem batida (cura) x desligado com batida (DP) x outros. Proibido: mexer em vinculo ou demissao (! e do DP), barrar batida. Segue a fila; PAREI so em lei ou !.

`app/docs/PROMPTS.md:3551` · `app/docs/BACKLOG.md:1521`

A classe DP é do desligado com batida posterior. Uma célula sem batida própria pode pertencer à classe DP, como a fixture que julga `D+1` com batida em `D+6`. `app/docs/PROMPTS.md:3551` · `app/chamados/tests/test_o66_classe_c_memoria.py:291-310`

### 3. Os três predicados e seus consumidores

| Sítio | Predicado e diferença exata | Consumo |
|---|---|---|
| K9 | Retorna `False` em D5, sem dispensa, em `d >= D` com `esta_desligado=False`, em aberta ou em `d > D` com alguma batida apurável desde 00h civil de `D+1`, sem limite superior. Nos demais casos retorna `True`. Assim, um `fora_vinculo` do T4.2 só congela se passar por todos esses filtros. A batida posterior pode estar fora da janela julgada. `app/ponto/services/cartorio.py:1170-1203` | O `continue` pula julgamento e carimbo. A guarda conta o bloqueio mesmo na relavra forçada. `app/ponto/services/cartorio.py:1172-1175,1200-1203,1468-1469,1952-1975` |
| `:1467` | Dispensa = `fora_vinculo and not n_bat`. Diverge do `fora_vinculo` exatamente quando este é verdadeiro e `n_bat > 0`. `n_bat` conta marcas da grade do turno sem `missing` nem `dispensada`, mais órfãs. A ata do T4.2 conta dispensadas como fato e seu `_teve_fato` não testa órfãs diretamente. `app/ponto/services/cartorio.py:1433-1467` · `app/escala/services/leitor_celula.py:380-389` | Alimenta K9, `falta_batida_exigivel` no classificador e o ramo `cobrado` com chamado vivo. O `fora_vinculo` bruto entra na impressão. `app/ponto/services/cartorio.py:1468,1492,1553-1563` |
| Supra | Só com `ec is None`, `_apos_demissao = D is not None and d > D`. Nesse ramo coincide com o pós-demissão do T4.2, inclusive com fato ou estado ativo. Deixa de fora os outros dois casos do T4.2, `d == D` sem fato e pré-admissão sem fato. Com `ec` presente, nem faz a comparação. `app/ponto/supra_juiz.py:194-214` · `app/escala/services/leitor_celula.py:385-393` | Veta somente `sem_vinculo_em_dia_de_trabalho`. `sem_vinculo_no_dia` segue verdadeiro quando `ec is None`. O insumo chega aos ramos de `PREVISTO_COM_DIA_INDEFINIDO` e ao oráculo E6. `app/ponto/supra_juiz.py:208-210,259-268,421-424,466-471` · `app/ponto/management/commands/e6_oraculo.py:98,187-188` |

### 4. Censo fora dos quatro sítios

| Sítio | Perguntar ao T4.2? |
|---|---|
| `raiox_export` recorta os dias de furo em `D`, inclusive. `app/folha/views.py:595,632-647` | **Sim**, para exigibilidade diária. `furos_por_dia` já lê `grade_da_celula`. `app/relatorios/furos.py:200` |
| `prontidao` compara `D` com o início para rotular rescisão e encurta `fim` no caminho sem resumo. O acumulador já lê a grade da janela inteira. `app/folha/export.py:1187-1229` | **Sim** para o previsto por dia, que já vem da grade. A classificação mensal de rescisão continua na folha. `app/folha/export.py:54-60,1219-1232` |
| `_dias_sem_decisao` recorta `[ini, fim]` por `A/D` para retenção e informativo de rescisão. Tem também isenção específica de `sem_celula` em `d == D`. `app/folha/export.py:1335-1351,1376-1400,1417-1434` | **Sim** para exclusão por exigibilidade diária, em revisão própria de folha. Retenção pelo veredito lavrado e a exceção de rescisão têm contratos próprios. `app/folha/export.py:1300-1327,1422-1432` |
| Outros comparadores de data encontrados: rescisão do TXT, universo mensal, disponibilidade para cobertura, efetivação agendada e contagem diagnóstica de células posteriores. `app/folha/export.py:54-60` · `app/ponto/services/fechamento.py:550-562` · `app/ponto/utils.py:141-181` · `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:39-41` · `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:35-47` | **Não.** São perguntas sobre roteamento, seleção, execução cadastral ou posição no calendário. A vigência da escala geradora também tem autoridade própria. `app/escala/alimentacao.py:213-224,240-245,281-297` |

### 5. Contrato da c81 e portão de pouso [nao verificado]

O mesmo T4.2 precisa entregar uma resposta que distinga **pós-demissão em cura** de **pós-demissão classe DP**, além da dispensa diária que `:1467` consome. Para classificar DP, perguntar a `esta_desligado` e à fonte `batidas_apuraveis` no recorte pós-`D` do colaborador, inclusive fora da janela. Preservar o fato da ata nas bordas de admissão e no próprio dia da demissão. O supra lê a condição pós-demissão dessa mesma resposta para a restrição E1. `app/docs/PROMPTS.md:3551` · `app/colaboradores/services/desligamento.py:25-39` · `app/ponto/turnos.py:2908-2939` · `app/escala/services/leitor_celula.py:380-393` · `app/ponto/supra_juiz.py:194-214`

K9 precisa decidir o congelamento da célula fechada **antes da lavra**, tanto para a cura quanto para DP, inclusive com `n_bat > 0`. A dispensa O66 da classe DP fica desligada também na aberta. Prova da falha atual: o teste fechado com batida em outro dia espera `concorde`, contador de bloqueio zero e carimbos novos. O RED deve exigir `furo`, ata, impressão e carimbos preservados. `app/ponto/services/cartorio.py:1174-1203,1465-1469,1553-1563,1947-1975` · `app/chamados/tests/test_o66_classe_c_memoria.py:291-317` · `app/docs/PROMPTS.md:3551`

A leitura de fechada usa o mês/ano do **fim da janela da empresa**, com cache por competência no ato. `competencia_fechada_para_celula` responde verdadeiro com TXT vigente ou holerite do próprio colaborador em lote publicado. Antes do pouso, o aval do enunciado exige DINHEIRO 1 e a lista de células fechadas candidatas a `furo → concorde`, com mudança só pela REGEN mediante `!` do Ronald. Resultado de DINHEIRO 1, lista, contagem e impacto no TXT de produção [nao verificado]. `app/ponto/services/cartorio.py:1166-1168,1180-1189` · `app/ponto/janelas.py:71-74` · `app/folha/export.py:695-733` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:15-36` · `app/ponto/portas/regen_exportada.py:87-121`

### 6. Matriz RED para a c81

Usar o ramo normal com adesão anterior, célula previamente em `furo` nos casos de cura/DP e turno encerrado. No supra, exercitar também `ec=None` com `cel.trabalha=True` para alcançar a guarda E1. `app/chamados/tests/test_o66_classe_c_memoria.py:38-47,291-317` · `app/ponto/supra_juiz.py:194-214,466-471`

| Caso | T4.2 | K9 / `:1467` | Supra |
|---|---|---|---|
| Desligado sem batida pós-`D`, **aberta** | Fora, elegível à cura | K9 deixa passar, dispensa ativa, `furo → concorde` na fixture de furo puro | Sem furo por falta e sem acusação E1 pelo pós-`D`. `app/docs/PROMPTS.md:3551` · `app/ponto/supra_juiz.py:347-385,466-471` |
| Mesmo caso, **fechada** | Mesma classe | K9 congela mesmo com `forcar=True`, dispensa fica como insumo | O cartório sai antes de classificar. `app/ponto/services/cartorio.py:1170-1203,1465-1469` · `app/chamados/tests/test_o66_classe_c_memoria.py:291-314` |
| Desligado com batida pós-`D`, **aberta** | DP. Testar marca no dia e só em outro dia | K9 sem bloqueio de competência, dispensa inativa e sem cura O66 | Lê pós-`D` do T4.2, preserva a restrição E1 e encaminha a classe ao DP. `app/docs/PROMPTS.md:3551` · `app/ponto/supra_juiz.py:206-210` |
| Mesmo caso, **fechada** | DP nas duas variantes | K9 congela nas duas, dispensa inativa e gravado íntegro | O cartório sai antes de classificar. `app/ponto/services/cartorio.py:1465-1469,1947-1975` · `app/chamados/tests/test_o66_classe_c_memoria.py:291-317` |
| Pré-admissão | Fora sem fato. Com fato de ata, conserva o dia | Com EC vigente na fixture, dispensa no primeiro caso, K9 congela a fechada elegível. Com fato, sem dispensa O66 | Pré-admissão por si só não aciona a restrição **pós**-`D` do E1. `app/escala/services/leitor_celula.py:380-393` · `app/ponto/supra_juiz.py:194-214` · `app/chamados/tests/test_o66_classe_c_memoria.py:175-187,291-314` |
| Férias integrais, dentro do vínculo | Conserva `ausencia` | Sem dispensa O66 e sem bloqueio K9 por O66 | Cobertura integral cala falta. Férias com fato mantêm o ramo próprio. `app/escala/utils.py:1195-1203` · `app/escala/services/leitor_celula.py:389-398` · `app/ponto/supra_juiz.py:282-283,327-330,415-420` |
| Ativo, dia de trabalho encerrado, sem cobertura e sem batida | Dentro. Incluir `d > D` com data cadastrada e desligamento ainda não efetivado | Sem dispensa O66 e sem bloqueio K9 por O66 | Continua elegível a `FURO_SEM_COBRANCA` com os demais insumos satisfeitos. `app/docs/PROMPTS.md:3551` · `app/colaboradores/services/desligamento.py:25-39,95-98` · `app/ponto/supra_juiz.py:327-330,375-385` |

RED de borda adicional: no próprio dia `D`, preservar a distinção entre zero fato, batida e lâmpada dispensada. O aval transcrito fala de **depois** de `D`. `app/docs/PROMPTS.md:3551` · `app/chamados/tests/test_o66_classe_c_memoria.py:156-173,189-219`

### 7. Arquivos e obras em voo

Núcleo da c81: `app/escala/services/leitor_celula.py:350-393`, `app/ponto/services/cartorio.py:1170-1203,1459-1469`, `app/ponto/supra_juiz.py:155-214` e o RED em `app/chamados/tests/test_o66_classe_c_memoria.py:291-317`. Se mudar a assinatura dos carregadores do supra, os demais chamadores estão em `app/escala/services/cadastro_realidade.py:201`, `app/ponto/management/commands/emitir_furo_retroativo.py:70-73`, `app/ponto/management/commands/supra_juiz.py:175-178` e `app/ponto/management/commands/e6_oraculo.py:187-188`.

Interseção direta com os quatro arquivos de EXPIRAÇÃO informados no enunciado: **nenhuma no núcleo**. Há dependência de leitura de `batidas_apuraveis` em `turnos.py`. A lista efetiva de arquivos modificados pelas outras obras em voo [nao verificado]. `app/docs/BACKLOG.md:1220` · `app/ponto/services/cartorio.py:1242-1244` · `app/ponto/turnos.py:2908-2939`

### 8. Lateral de custo

**Uma chamada de grade por célula do ramo normal, zero consultas extras a `EscalaColaborador` por essa chamada no caminho atual.** O cartório fornece `celulas=` e `ata_do_dia` sempre põe `minutos_previstos` como inteiro, inclusive zero. A dispensa e o teto preservam a chave. A consulta citada no laudo só roda se a célula trabalha, o previsto da ata é `None` e a lista de escalas ainda não foi alimentada. Nesse caminho do leitor, é uma carga por chamada, reutilizada pelos demais dias da mesma janela. Tempo e custo de frota [nao verificado]. `app/ponto/services/cartorio.py:753-763,823-836,930-940,1459-1465` · `app/escala/services/leitor_celula.py:361-374,399-412`

## 06/12 07:46 · sessao 986deb419df2 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Corrigi o driver CDP para descartar apenas a interceptação cancelada do auxiliar do documento anterior. O sucesso exige o aceite do GET esperado e a medição do novo documento. Falhas do GET ou de recursos necessários trazem o `requestId`, e o driver emite um único resultado. [Driver CDP](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/core/tests/smoke_feriado_chromium.js:38)

No ensaio auxiliar em V8, a base devolveu a foto antiga com `Invalid InterceptionId.` e a cura devolveu a lista recarregada com `pronto:true`. A ordem inversa passou nas duas versões. O mutante que remove o registro da rejeição em `rejeicoes` restaurou a falha original. Os mutantes que removem a comparação do contexto ou a guarda de encerramento devolveram, respectivamente, a foto antiga e dois resultados. [RED](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/core/tests/test_smoke_chromium_interceptacao.py:135) · [Mutantes e censo](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:9) [nao verificado]

**Bloqueio de ambiente.** O `unittest` parou por falta de `node` na cópia. Chromium e `django.core` também estavam indisponíveis. O RED em Node, o recorte com Chromium e a certificação seguem [nao verificado]. [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:21)

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest core.tests.test_smoke_chromium_interceptacao
PYTHONDONTWRITEBYTECODE=1 TMPDIR="$PWD" python3 manage.py test --settings=config.settings.ci --noinput core.tests.test_smoke_clique_ausencia_efeito core.tests.test_smoke_clique_feriado_vira_trabalho
```

## 06/12 07:35 · sessao 44a589c7c563 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado 1 | proximo: tratar no driver o ID cancelado e provar a corrida com RED deterministico | onde: app/core/tests/smoke_feriado_chromium.js:62

**O c36 falhou no driver CDP.** Nenhuma mudança funcional dos cinco diffs alcança o POST ou o GET dessa fixture de modo a alterar as requisições do Chromium, o HTML medido ou o resultado HTTP do Django. O c36 chegou à asserção de `motivo` após o POST `204` com toast de sucesso, a confirmação de `falta/aprovada` e a preparação do GET `200`. A execução parou antes das asserções sobre a lista recarregada. A existência de algum erro apenas registrado no servidor fica [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:119`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184`, `app/core/observ.py:85`.

## 1. Alcance do diff

O POST Django salva a ausência e dispara o cartório síncrono. A fixture cria um colaborador novo e uma ausência aprovada, sem célula para o dia. `julgar_celula` consulta a célula e retorna antes de `julgar_colab`. O outro receiver registra `_depois` em `on_commit`. O smoke usa `TestCase` e deixa esse callback na fila, sem executá-lo. `app/core/tests/test_smoke_clique_ausencia_efeito.py:97`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/ponto/services/ausencia.py:659`, `app/ponto/signals.py:97`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:2162`, `app/ponto/services/cartorio.py:2181`, `app/ponto/signals.py:277`, `app/ponto/signals.py:299`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301`.

| Mudança do diff | Roda no caminho do smoke? |
|---|---|
| `silencio_ausencia`: import local, guarda de perguntas e passagem de `agora` no fecho | **Não.** A chamada viria do callback pendente. `app/chamados/services/silencio_ausencia.py:59`, `app/chamados/services/silencio_ausencia.py:102`, `app/chamados/services/silencio_ausencia.py:105`, `app/ponto/signals.py:290`. |
| `chamados/signals`: filtro de chamados vivos com célula, emissão no nascimento com lastro e emissão na volta a vivos | **Não.** É `post_save` de `ChamadoColaborador`. O save da fixture é de `Ausencia`, e o cartório retorna antes de poder gravar um chamado. `app/chamados/signals.py:195`, `app/chamados/signals.py:202`, `app/chamados/signals.py:217`, `app/ponto/services/cartorio.py:2162`. |
| `detectar_ausencias`: `select_related`, dia forte, consulta de lastro para fecho e passagem de `agora`; guarda da cobertura e alteração de `_fechar_chamado` | **Não.** O cartório importa `Command`, mas retorna antes de instanciá-lo. Os trechos alterados pertencem ao `handle` e aos métodos que ele chama. `app/ponto/services/cartorio.py:2150`, `app/ponto/services/cartorio.py:2162`, `app/ponto/services/cartorio.py:2181`, `app/ponto/management/commands/detectar_ausencias.py:61`, `app/ponto/management/commands/detectar_ausencias.py:345`, `app/ponto/management/commands/detectar_ausencias.py:382`, `app/ponto/management/commands/detectar_ausencias.py:404`, `app/ponto/management/commands/detectar_ausencias.py:415`, `app/ponto/management/commands/detectar_ausencias.py:836`, `app/ponto/management/commands/detectar_ausencias.py:851`. |
| `ausencia`: `_campos_do_ato`, união dos campos no save e reordenação dos carimbos em `_decidir_no_ato` | **Não.** A edição salva diretamente. O rejulgamento por tipo retorna porque `aprovada` está fora de `ABERTAS`, e a edição segue sem chamar `decidir`. `app/ponto/services/ausencia.py:659`, `app/ponto/services/ausencia.py:674`, `app/ponto/services/ausencia.py:687`, `app/ponto/services/ausencia.py:912`, `app/ponto/services/ausencia.py:955`, `app/ponto/services/ausencia.py:989`, `app/ponto/services/ausencia.py:1077`, `app/ponto/services/ausencia.py:1087`, `app/ponto/services/ausencia.py:1102`. |
| `cartorio`: import de `conversas_csf_em_lote` no topo | **Sim, no carregamento do módulo.** O símbolo existe e o import só o disponibiliza. A primeira carga pode ter ocorrido no save inicial da fixture. O instante efetivo da carga no c36 fica [nao verificado]. `app/ponto/services/cartorio.py:39`, `app/ponto/supra_juiz.py:685`, `app/ponto/signals.py:100`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:105`. |
| `cartorio`: consulta de chamados por dia forte, FK, prefetch e opção `somente_vivos`; import local e fechos adiados com trava, guarda, `agora` e lastro | **Não.** O retorno por falta de célula antecede esses caminhos. `app/ponto/services/cartorio.py:132`, `app/ponto/services/cartorio.py:143`, `app/ponto/services/cartorio.py:989`, `app/ponto/services/cartorio.py:1019`, `app/ponto/services/cartorio.py:1031`, `app/ponto/services/cartorio.py:2162`. |
| `cartorio`: cache das janelas, motivo do fim do turno, execução de CSF e classificador compartilhado; consulta, classificação e lavra do ramo `nunca_bateu` | **Não.** O corpo do julgamento fica fora do caminho da fixture. `app/ponto/services/cartorio.py:1162`, `app/ponto/services/cartorio.py:1188`, `app/ponto/services/cartorio.py:1197`, `app/ponto/services/cartorio.py:1235`, `app/ponto/services/cartorio.py:1274`, `app/ponto/services/cartorio.py:1333`, `app/ponto/services/cartorio.py:1361`, `app/ponto/services/cartorio.py:2162`. |
| `cartorio`: fila pós-lavra, import de lastro, classificação normal e reserva de candidatos; fechos por marco, remoção do fecho direto por códigos, restrição à ressurreição e deduplicação | **Não.** São mudanças do corpo do julgamento. `app/ponto/services/cartorio.py:1425`, `app/ponto/services/cartorio.py:1516`, `app/ponto/services/cartorio.py:1544`, `app/ponto/services/cartorio.py:1593`, `app/ponto/services/cartorio.py:1617`, `app/ponto/services/cartorio.py:1632`, `app/ponto/services/cartorio.py:1658`, `app/ponto/services/cartorio.py:1678`, `app/ponto/services/cartorio.py:1699`, `app/ponto/services/cartorio.py:1744`, `app/ponto/services/cartorio.py:1752`, `app/ponto/services/cartorio.py:1762`, `app/ponto/services/cartorio.py:2162`. |
| `cartorio`: carimbo de folga, E2 antes dos fechos, CSF pós-lavra e helper de reescrita da folga | **Não.** A fixture retorna antes da lavra. `app/ponto/services/cartorio.py:1960`, `app/ponto/services/cartorio.py:1985`, `app/ponto/services/cartorio.py:1988`, `app/ponto/services/cartorio.py:1997`, `app/ponto/services/cartorio.py:2205`, `app/ponto/services/cartorio.py:2162`. |

O Django prepara o POST e o HTML de depois antes de iniciar o Chromium. No clique, a sonda entrega o painel inicial e o `204` em memória. O JS chama `location.reload()` uma vez, e o driver serve o GET da URL esperada com o HTML já preparado. A lista e os chips medidos saem de tipo, status e efeito da ausência. No recorte `abona`, a falta sai da lista e a ausência da linha impede o GET de reabertura do painel. A ordem efetiva dos recursos auxiliares no c36 fica [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:68`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:154`, `app/templates/ponto/ausencias.html:214`, `app/templates/ponto/ausencias.html:261`, `app/templates/ponto/ausencias.html:272`, `app/core/tests/smoke_feriado_chromium.js:83`, `app/ponto/views.py:2314`, `app/ponto/services/dia_decidido.py:511`.

## 2. Corrida, cura de origem e RED

O driver pausa todas as requisições e envia `Fetch.fulfillRequest` ou `Fetch.failRequest` com o `requestId` da pausa. Se um recurso auxiliar ainda pendente do documento anterior for cancelado pelo `location.reload()`, o Chromium pode rejeitar o comando referente àquele ID. Um candidato é o favicon da página inicial. O `requestId`, a URL, o comando e o motivo da invalidação no c36 ficam [nao verificado]. O POST do clique é respondido em memória. `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:110`, `app/templates/base.html:9`, `app/templates/ponto/ausencias.html:272`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:68`.

A corrida está entre dois emissores de `fim`. A medição `pronto:true` emite pela linha 56. A rejeição de qualquer interceptação cai no `.catch`, que chama `falha`, limpa todos os comandos pendentes e emite a última medição com `motivo`. O primeiro `fim` resolve o `once`. O c36 devolveu a foto antiga com `pronto:false`, que é o resultado esperado quando o erro ganha essa corrida. A URL já estava no histórico, e `recargaSolicitada` é marcada na pausa do GET, antes do aceite de `fulfillRequest`. A chegada desse GET no c36 fica [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:83`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:67`.

**Cura de origem.** Associar cada comando de interceptação à sessão, ao `requestId`, à URL, ao tipo de recurso e ao documento. Para `Invalid InterceptionId.` de um recurso auxiliar identificado como cancelado do documento anterior, retirar só aquela interceptação e continuar aguardando a medição. Se a identificação ainda estiver pendente, manter o erro associado ao ID até poder classificá-lo. O GET principal esperado precisa ter seu `fulfillRequest` aceito e produzir a medição do documento certo. Falhas desse GET e de outras requisições necessárias devem sair com o contexto do ID. Selecionar o resultado uma única vez. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:70`, `app/core/tests/smoke_feriado_chromium.js:83`.

**RED determinístico.** Usar um transporte CDP controlado para entregar a foto antiga, pausar um recurso auxiliar daquele documento e pausar o GET esperado da recarga. Manter pendente a confirmação do GET. Injetar `Invalid InterceptionId.` na resposta ao comando do recurso antigo, marcado como cancelado. Usar uma barreira que deixe o `.catch` rodar antes de liberar, em outra entrega, a confirmação do GET e o `smokeRegistra` com `pronto:true`. A barreira importa porque o `bindingCalled` é processado no laço síncrono do pipe e pode ganhar se os dois quadros chegarem na mesma entrega. Pelo código atual, a ordem forçada encerra com a foto antiga e `motivo`. Com a cura, deve devolver a medição pronta e satisfazer as asserções originais de `abona`. Repetir com a ordem inversa e usar a rejeição do próprio GET esperado como controle de falha real. Execução do RED [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:43`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184`.

## 06/12 07:35 · sessao b62a05a1a704 · - · - · origem=Ronald (tmux)

Nenhum dos blocos que examinei roda no POST efetivo ou no GET recarregado. A mudança em `silencio_ausencia` depende do callback `_depois`, registrado pelo `post_save` via `on_commit`. Este smoke usa `TestCase` e chama o POST sem executar o callback. O gancho alterado em `chamados/signals.py` requer o save de um `ChamadoColaborador`. A fixture só cria usuário, empresa, colaborador e ausência aprovada, e o cartório retorna antes do julgamento por falta de célula. `app/ponto/signals.py:281`, `app/ponto/signals.py:290`, `app/ponto/signals.py:299`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:97`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:99`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301`, `app/chamados/services/silencio_ausencia.py:59`, `app/chamados/services/silencio_ausencia.py:102`, `app/chamados/services/silencio_ausencia.py:105`, `app/chamados/signals.py:195`, `app/chamados/signals.py:202`, `app/ponto/services/cartorio.py:2162`.

O cartório importa `Command`, mas as alterações na busca e nos fechos estão em `handle` e nos seus dois auxiliares. Para a ausência aprovada, editar chama o `save()` e o rejulgamento retorna pelo estado antes de `mudar_estado`. O ato `decidir` fica fora da rota. `app/ponto/services/cartorio.py:2150`, `app/ponto/management/commands/detectar_ausencias.py:61`, `app/ponto/management/commands/detectar_ausencias.py:345`, `app/ponto/management/commands/detectar_ausencias.py:382`, `app/ponto/management/commands/detectar_ausencias.py:404`, `app/ponto/management/commands/detectar_ausencias.py:415`, `app/ponto/management/commands/detectar_ausencias.py:836`, `app/ponto/management/commands/detectar_ausencias.py:851`, `app/ponto/services/ausencia.py:659`, `app/ponto/services/ausencia.py:674`, `app/ponto/services/ausencia.py:687`, `app/ponto/services/ausencia.py:912`, `app/ponto/services/ausencia.py:955`, `app/ponto/services/ausencia.py:989`, `app/ponto/services/ausencia.py:1078`, `app/ponto/services/ausencia.py:1102`.

A sonda já tinha obtido o `204`, o toast de sucesso, a falta aprovada persistida e a renderização do GET antes de iniciar o Chromium. O GET mede campos derivados da ausência e do catálogo. A navbar também pode contar chamados, por um caminho de leitura próprio, sem chamar os hunks examinados. O anexo c36 chegou à asserção de `motivo`, antes do HTML final. `app/core/tests/test_smoke_clique_ausencia_efeito.py:119`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/ponto/views.py:2314`, `app/ponto/views.py:2324`, `app/ponto/services/dia_decidido.py:511`, `app/templates/base.html:173`, `app/core/context_processors.py:59`, `app/core/context_processors.py:88`.

O erro de uma interceptação pendente entra numa continuação assíncrona, enquanto o `Runtime.bindingCalled` emite o resultado imediatamente. Um RED determinístico entrega o erro do ID comprovadamente cancelado da página anterior em um turno, espera a continuação do erro rodar e só então libera a medição da recarga. Pode usar o favicon como subrecurso acessório. O controle deve manter fatal o erro do `Document` ativo. A cura é vincular cada erro à interceptação e à navegação correspondente, encerrar só a operação cancelada antiga e preservar a medição corrente. A identidade do ID de c36 fica [nao verificado]. `app/templates/base.html:9`, `app/templates/ponto/ausencias.html:272`, `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:84`, `app/core/tests/smoke_feriado_chromium.js:113`.

## 06/12 07:34 · sessao 7552291bff6e · - · - · origem=Ronald (tmux)

A corrida está no driver. Um `Fetch.requestPaused` é respondido com `Fetch.fulfillRequest` ou `Fetch.failRequest` pelo `requestId` da pausa. Qualquer rejeição dessas operações durante a recarga chama `falha`, limpa todos os comandos pendentes e emite `fim` com a última medição e o erro. A medição pronta também emite `fim`, e o `once` aceita a primeira emissão. No c36, o resultado ainda era o da página antiga. O ID, a URL e o comando que falhou ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `falha_c36.txt:20`.

Um candidato é o `requestId` da pausa do favicon da página anterior, se a recarga cancelou a requisição antes de o Chromium aceitar o `fulfillRequest`. É uma hipótese [nao verificado]. O POST do clique é respondido em memória pela sonda. A URL já estava no histórico e a flag de recarga é marcada na pausa do documento, antes da confirmação do protocolo. `app/templates/base.html:9`, `app/templates/ponto/ausencias.html:272`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:66`, `app/core/tests/smoke_feriado_chromium.js:83`.

A cura proposta é vincular cada operação CDP à sessão, ao `requestId`, ao documento e à função da requisição. Para `Invalid InterceptionId.` confirmado em uma requisição cancelada ou superada do documento anterior, descartar só aquela operação e continuar aguardando a medição do documento atual. As falhas do GET necessário e erros de transporte seguem como diagnóstico. A saída terminal deve ser decidida uma vez, no ponto em que aceita a medida ou uma falha relevante. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:70`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/smoke_feriado_chromium.js:128`.

RED proposto [nao verificado]. Usar transporte CDP controlado para emitir uma pausa auxiliar da página antiga, iniciar o GET esperado e responder `Invalid InterceptionId.` à operação auxiliar. Drenar o callback do pipe e a rejeição da promessa por barreira de eventos antes de entregar o binding `pronto:true` da lista. No driver atual, o caminho da rejeição emite `fim` com a medida antiga. O driver corrigido deve preservar as asserções da lista recarregada. Fazer o controle que atribui o erro ao GET necessário para detectar supressão indiscriminada. `app/core/tests/smoke_feriado_chromium.js:43`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184`.

## 06/12 07:34 · sessao 0fdb9e1f3ef0 · - · - · origem=Ronald (tmux)

O POST Django salva a ausência e chama `julgar_celula`. A fixture cria um colaborador e uma ausência aprovada, sem criar célula para o dia. O cartório retorna na consulta de `CelulaDia`, antes de `julgar_colab` e antes de instanciar o emissor. O import de `conversas_csf_em_lote` é alcançável no primeiro carregamento do módulo. As mudanças no julgamento, na lavra e nos fechos ficam depois do retorno. `app/core/tests/test_smoke_clique_ausencia_efeito.py:97`, `app/ponto/services/ausencia.py:659`, `app/ponto/signals.py:97`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:39`, `app/ponto/services/cartorio.py:2162`, `app/ponto/services/cartorio.py:2181`.

O segundo receiver apenas registra o callback de chamados no `TestCase`, que não captura nem executa os callbacks. A guarda da ausência já aprovada impede `mudar_estado`. O import de `Command` precede a guarda de célula, mas os hunks do comando pertencem ao `handle` e aos dois auxiliares de fecho. `app/ponto/signals.py:277`, `app/ponto/signals.py:299`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:97`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/chamados/tests/test_pvmuda_carimbo_em_voo.py:17`, `app/ponto/services/ausencia.py:687`, `app/ponto/services/cartorio.py:2150`, `app/ponto/management/commands/detectar_ausencias.py:345`, `app/ponto/management/commands/detectar_ausencias.py:402`, `app/ponto/management/commands/detectar_ausencias.py:836`, `app/ponto/management/commands/detectar_ausencias.py:851`.

No c36, chegar à asserção de `motivo` implica que o POST retornou `204`, a ausência estava `falta/aprovada` e o GET Django retornou `200` antes de iniciar o Chromium. Uma exceção absorvida pelo cartório permanece [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:119`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/ponto/signals.py:100`, `app/core/observ.py:85`.

O RED determinístico entrega ao driver um erro de interceptação de recurso acessório cancelado do documento anterior, deixa a reação da promessa rodar, e só então entrega a medição pronta do documento esperado. O erro e a medição precisam chegar em entregas separadas do pipe, pois o laço processa todos os quadros de uma entrega antes da reação de `.catch`. O driver atual encerra com a medição antiga. A cura trata o erro na interceptação cancelada e conserva as validações para o GET de documento e recursos indispensáveis à medição. O ID efetivo do c36 permanece [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:43`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:83`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/templates/ponto/ausencias.html:272`.

## 06/12 07:32 · sessao 5e0d92c80b41 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter o diff exato d7b42e7ce..52455a2b9 | onde: app/core/tests/smoke_feriado_chromium.js:58

**Veredito.** O c36 falhou no driver CDP, antes das asserções sobre a lista recarregada. O driver tem uma corrida entre a medição final e o erro de qualquer interceptação pendente. Qual requisição perdeu o ID no c36 e se o diff da obra expôs essa corrida ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184`.

### 1. De onde vem `Invalid InterceptionId.`

- `Fetch.enable` pausa todas as requisições no estágio `Request`. Para cada `Fetch.requestPaused`, o driver envia `Fetch.fulfillRequest` para um GET da origem virtual ou `Fetch.failRequest` nos demais casos. O erro indica que o Chromium rejeitou o `requestId` enviado. O driver tem uma operação por evento e nenhum `continueRequest`. Duas pausas com IDs distintos são tratadas separadamente. Cancelamento na navegação ou uma segunda operação sobre o mesmo ID são hipóteses para o c36 [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:108`.
- O driver copia `mensagem.error.message` para `motivo` e conserva a última medição. **“Aguardando o GET após o clique” é o rótulo da página antiga.** A URL esperada já havia sido posta no histórico antes do clique. O driver marca `recargaSolicitada` ao ver a pausa do GET de documento, antes de o Chromium aceitar o `fulfillRequest`. A etapa e a URL do anexo, portanto, deixam em aberto se o GET chegou a ser interceptado [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:66`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:83`, `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:83`.

### 2. O caminho do clique na cópia

- **Requisições.** O formulário chama `salvarAusencia`, que cancela o submit nativo e faz um POST com `HX-Request: true`. A view retorna `204` com `HX-Trigger: showToast`. O JS lê o toast e chama `location.reload()` uma vez, na mesma URL. No fluxo do smoke com `efeito=abona`, o painel só faria outro GET se a linha ainda estivesse na lista recarregada. `app/templates/ponto/partials/painel_ausencia.html:148`, `app/ponto/views.py:2999`, `app/core/respostas.py:159`, `app/templates/ponto/ausencias.html:204`, `app/templates/ponto/ausencias.html:246`, `app/templates/ponto/ausencias.html:261`.
- **Save e tempo.** A view chama `editar_ausencia_registro`, que salva e invalida a projeção da folha. O `post_save` chama o cartório e registra o consumidor de chamados via `on_commit`. Para a ausência já `aprovada` da fixture, o rejulgamento por tipo retorna antes de `mudar_estado`. `_decidir_no_ato` pertence à porta `decidir`, fora desse clique. Mesmo que o save tivesse ficado mais lento, o POST Django e a renderização pós-save já terminaram quando o Chromium inicia. No clique, a sonda fornece o `204` em memória. `app/ponto/views.py:2978`, `app/ponto/services/ausencia.py:658`, `app/ponto/services/ausencia.py:680`, `app/ponto/services/ausencia.py:912`, `app/ponto/services/ausencia.py:1078`, `app/ponto/signals.py:170`, `app/ponto/signals.py:277`, `app/ponto/signals.py:302`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:67`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`.
- **HTML esperado.** O GET aplica os filtros de status e efeito à lista e calcula os contadores. O smoke espera linha ausente, chips `[0, 1, 0]`, zero aprovadas, chip `Abona` ativo, mensagem de lista vazia e painel fechado. O c36 parou na asserção de `motivo`, antes de verificar esse HTML. `app/ponto/views.py:2314`, `app/templates/ponto/ausencias.html:187`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184`.

### 3. O que falta para atribuir a causa

A cópia foi entregue sem `.git` e o comando retornou `Not a git repository`. Assim, mudanças do diff na ordem ou no número de requisições, no trabalho do save ou no HTML ficam [nao verificado].

A corrida está em `app/core/tests/smoke_feriado_chromium.js:54`: a medição pronta e o erro de qualquer `Fetch.requestPaused` disputam o mesmo `fim`, consumido uma vez. Para fechar a causa do c36, falta o diff exato e uma sequência CDP da falha que ligue `sessionId`, `requestId`, URL, tipo de recurso, comando e erro à navegação. Isso distinguiria o GET da lista de um recurso cancelado e de uma segunda operação sobre o mesmo ID. A linha de origem a corrigir fica [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:70`, `app/core/tests/smoke_feriado_chromium.js:113`.

Conteúdo do `r.md` entregue nesta resposta, conforme a regra de somente leitura.

## 06/12 07:20 · sessao 42e5287b9654 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Removi `snapshot_guarda_competencia.py`. A busca em `app/` e `bin/` encontrou duas referências restantes, a entrada de `FORA_DE_PIPELINE` reservada ao opus e o registro da remoção em `r.md`. Nenhum teste citava os termos pesquisados. [app/config/crons.py:771](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/config/crons.py:771) · [app/r.md:5](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:5) [nao verificado]

Para a **09/2026**, `carimbo_gravado` recebe `--empresa`, `--mes` e `--ano`. Com `config.settings.sombra` e o tenant `juliani`, consulta o banco `sombra` e grava o JSON em `logs/carimbo_gravado/`. A PRE fornece os valores anteriores no universo do carimbo para o item **(a)**. A POS compara esses valores campo a campo com a última foto para o item **(b)**. A interface cobre captura e comparação, com restauração e emissão de hash PRE fora desse escopo. Os comandos exatos estão em `r.md`. Execução na sombra e resultado PRE × POS [nao verificado]. [app/r.md:13](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:13) · [app/r.md:21](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:21)

A checagem estática de ausência passou na c37 e falhou na base e no mutante. O mutante repõe em memória o arquivo original no mesmo caminho, fazendo a checagem encontrar o comando duplicado. Suite, RED de certificação e laudo final [nao verificado]. [app/r.md:47](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:47) [nao verificado]

## 06/12 06:06 · sessao cc289107b817 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

A c35 está no diff da cópia, sem commit. Os rótulos `--only`, a linha `leis lidas:` e o bloco `MSG:` com LEI-AKITA estão em [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:1). [nao verificado]

- **Porta.** Passei `motivo_recalculo='c32'` e reproduzi o RED com a fonte de c27 em memória. O filtro antigo pula os dois dias com `justificado`, então `julgar.assert_called_once_with(colab, DIA, apply_=True, forcar=True)` falha com zero chamadas. O mutante `c32_porta_volta_a_ler_o_rotulo` restaura esse filtro e derruba a mesma asserção. c27 `app/ponto/portas/celula.py:406` e `:474`, [asserção](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_e4b_c5_sem_banco.py:1488), [mutante](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/e4b_c7_mutantes.py:139).
- **Frota.** Os dois testes passaram com os trechos de c27 e foram renomeados para `test_CONTROLE_…`. `regen_julga_folga_sem_cobranca` despacha a folga ao cartório sem cobrança viva e falha nos dois cenários de vigência. `regen_trava_sem_cobranca` volta a travar o colaborador quando `recalculo=False` e derruba a asserção de ausência de trava. [Controles](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_e4b_c5_sem_banco.py:1262), [mutante do despacho](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/e4b_c7_mutantes.py:114), [mutante da trava](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/e4b_c7_mutantes.py:151). [nao verificado]

**Execução local:** 131 testes sem banco passaram e o executor reportou 56/56 mutantes mortos. Django com banco, os mutantes P1 e a certificação da volta ficam [nao verificado]. [Registro da execução](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:13) [nao verificado]

## 06/12 06:02 · sessao 6d96d27dccc4 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado 3 | proximo: corrigir a chamada do subcaso porta e registrar os dois REDs que c27 já satisfaz | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:1483

Os 10 `FAIL` do recorte B são falhas por asserção de regra. Dos três `ERROR`, um é um RED mal formado e dois são artefatos esperados da troca de código sob os mutantes P1. A tabela segue a ordem do anexo `red_B.log` e cita a linha de cada ocorrência. O `OK, Ran 180` em c34 consta do enunciado. O conteúdo de `only_c34.log` [nao verificado].

| Teste | Commit que criou ou alterou | RED-CERTO | ARTEFATO | SUSPEITO | [nao verificado]
|---|---|---|---|---|
| `test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana` (`leitor='porta'`) | c32 `d03c5af1d` | — | — | `TypeError` ao omitir `motivo_recalculo`. A chamada para antes da asserção de despacho. `app/ponto/tests/test_e4b_c5_sem_banco.py:1483` |
| `test_MUTANTE_localdate_no_rabo_morre` | Criado em `58de06922`, âncora alterada em c33 `5637f6735` | — | A troca de `hoje` por `timezone.localdate()` procura o literal de c32. Em c27, o corte usa `_hoje_j`. O `RuntimeError` ocorre ao instalar o mutante. `app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `app/colaboradores/tests/test_feriado_matriz_p1.py:86`, c27 `app/ponto/portas/celula.py:478` | — |
| `test_MUTANTE_maior_vira_maior_igual_morre` | Criado em `58de06922`, âncora alterada em c33 `5637f6735` | — | A troca de `>` por `>=` procura o mesmo literal de c32. Em c27, a contagem da âncora dá zero e o cenário fica sem execução. `app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `app/colaboradores/tests/test_feriado_matriz_p1.py:86`, c27 `app/ponto/portas/celula.py:478` | — |
| `test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio` | c28 `71185a8c4` substituiu o teste anterior. c34 `523eaed5a` ajustou o carregador. | O consumidor deve ler a folga sem despachar ao cartório. O mock recebeu uma chamada, contra zero esperadas. `app/ponto/tests/test_e4b_c5_sem_banco.py:225`, `app/ponto/tests/test_e4b_c5_sem_banco.py:426` | — | — |
| `test_RED_c32_frota_lavra_folga_com_carimbos_iguais` | c32 `d03c5af1d` | Com `julgada_em == regenerada_em`, a folga publicada deve trazer a lavra com o chamado. Saiu `None`, esperado `[5]`. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:335`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:337` | — | — |
| `test_red_2_intervalo_frota_sem_recalculo` | Já presente em `1992f7a41`. c28 `71185a8c4` mudou a regra esperada. c34 `523eaed5a` acrescentou a asserção que falhou. | A frota deve julgar a folga antes do consumo, mesmo com `recalculo=False`. `julgada_em` veio `None`. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:290`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293` | — | — |
| `test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana` (`leitor='pos_vinculo'`) | c32 `d03c5af1d` | Só o dia com via `admin` deve ser pulado. c27 pulou os dois dias pelo rótulo `justificado`, dando `2 != 1`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1464`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1489`, c27 `app/colaboradores/services/pos_vinculo.py:68` | — | — |
| `test_RED_c32_carimbo_nao_decide_despacho_da_folga` (`julgada_em_anterior=14:00:00 UTC`) | c32 `d03c5af1d` | Com carimbo igual ao da reescrita, a lavra já deve existir quando o evento sai. Saiu `[None]`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1281`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1288` | — | — |
| `test_RED_c32_carimbo_nao_decide_despacho_da_folga` (`julgada_em_anterior=14:00:01 UTC`) | c32 `d03c5af1d` | Com carimbo um segundo posterior ao da reescrita, vale a mesma ordem. O evento saiu com `[None]` em vez da lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1281`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1288` | — | — |
| `test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` | c32 `d03c5af1d` | A folga com cobrança e decisão humana deve chegar ao juiz, preservando `trabalhou/admin`. A asserção que falhou foi a do despacho, com zero chamadas em vez de uma. `app/ponto/tests/test_e4b_c5_sem_banco.py:1294`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1295`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1296` | — | — |
| `test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` (`fim_vinculo=None`) | c28 `71185a8c4`. Fixture compartilhada ajustada em c29, c30 e c32. | A frota deve julgar a folga reescrita antes do consumo. A célula ficou com o julgamento das 13:59, anterior à reescrita das 14:00 UTC. `app/ponto/tests/test_e4b_c5_sem_banco.py:1209`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1257` | — | — |
| `test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` (`fim_vinculo=2026-12-02`) | c28 `71185a8c4`. Fixture compartilhada ajustada em c29, c30 e c32. | A folga cobrada fora da vigência também deve receber o carimbo da reescrita. `regenerada_em` veio `None`. c27 grava `trabalha` e `dna` nesse ramo do passado. `app/ponto/tests/test_e4b_c5_sem_banco.py:1206`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1258`, c27 `app/ponto/portas/celula.py:272`, c27 `app/ponto/portas/celula.py:279` | — | — |
| `test_RED_com_recalculo_reescrita_lavra_antes_do_evento` | c29 `9704418a6`. Fixture compartilhada ajustada em c30 e c32. | Com recálculo, o evento deve sair depois do julgamento da reescrita. O evento capturou 13:59 em vez de 14:00 UTC. `app/ponto/tests/test_e4b_c5_sem_banco.py:959`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1276` | — | — |

**Subcaso `porta`.** c29 tornou `motivo_recalculo` opcional. c32 escreveu a chamada usando esse default, disponível em c34. Em c27, o argumento é obrigatório. Em c35, passar `motivo_recalculo='c32'` na chamada do teste. Pela leitura do código, c27 então filtraria os dois dias por `justificado`, faria zero chamadas ao cartório e chegaria à asserção que exige uma chamada só para `DIA`. Essa execução após o ajuste [nao verificado]. O `FAIL` de `pos_vinculo` comprova a regra naquele leitor. c29 `app/ponto/portas/celula.py:431`, c34 `app/ponto/portas/celula.py:429`, c27 `app/ponto/portas/celula.py:406`, c27 `app/ponto/portas/celula.py:474`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1483`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1485`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1489`.

**Mutantes P1.** Ronald ajustou as duas âncoras em c33 para acompanhar o corte direto em `hoje` introduzido por c32. O literal `if _d > hoje or _d in _humanas:` existe em c32 e c34. Em c27 há `_hoje_j = hoje` e a condição usa `_hoje_j`. O `RuntimeError` é o comportamento esperado do recorte B e antecede a asserção `MORDE` que demonstraria a morte de cada mutante. `app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `app/colaboradores/tests/test_feriado_matriz_p1.py:84`, `app/colaboradores/tests/test_feriado_matriz_p1.py:149`, c27 `app/ponto/portas/celula.py:473`, c27 `app/ponto/portas/celula.py:478`, c34 `app/ponto/portas/celula.py:501`.

**Cobertura do rito.** Nenhuma das 13 ocorrências é de teste intocado pela obra. Os dois métodos P1 já existiam, mas c33 alterou a mutação que cada um aplica. Dois REDs novos do módulo de frota ficaram fora do vermelho. O de c29 exige que a frota sem cobrança viva preserve o julgamento anterior e dispense o cartório, comportamento que c27 já tem com `recalculo=False`. O de c30 exige ausência de trava nessa frota, e o trecho correspondente de c27 já entra na regeneração sem essa trava. São lacunas do RED contra **c27**. Os mutantes da obra explicitam as regressões que esses testes cobrem. `app/colaboradores/tests/test_feriado_matriz_p1.py:153`, `app/colaboradores/tests/test_feriado_matriz_p1.py:162`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1262`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1269`, c27 `app/escala/services/cadastro_tipo.py:353`, c27 `app/ponto/portas/celula.py:225`, c27 `app/ponto/portas/celula.py:469`, `app/chamados/tests/e4b_c7_mutantes.py:114`, `app/chamados/tests/e4b_c7_mutantes.py:151`.

A leitura literal de “todo teste alterado” também alcança o controle de paridade que c34 renomeou e os três testes que passaram a gravar a via `admin` na fixture, preservando as asserções anteriores. O recorte não certifica que todo teste alterado tenha um RED contra c27. Resultados fora dos nove módulos [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:1516`, `app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:123`, `app/ponto/tests/test_porta_celula_dia.py:282`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:245`.

```text
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana[porta] volta — passar motivo_recalculo para chegar à asserção em c27. app/ponto/tests/test_e4b_c5_sem_banco.py:1483
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_MUTANTE_localdate_no_rabo_morre artefato — âncora de c32 ausente em c27. app/colaboradores/tests/test_feriado_matriz_p1.py:59
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_MUTANTE_maior_vira_maior_igual_morre artefato — âncora de c32 ausente em c27. app/colaboradores/tests/test_feriado_matriz_p1.py:71
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio ok — app/ponto/tests/test_e4b_c5_sem_banco.py:426
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_frota_lavra_folga_com_carimbos_iguais ok — app/chamados/tests/test_e2_celula_regenerada_reavalia.py:337
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_red_2_intervalo_frota_sem_recalculo ok — app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana[pos_vinculo] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1489
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_carimbo_nao_decide_despacho_da_folga[14:00:00 UTC] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1288
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_carimbo_nao_decide_despacho_da_folga[14:00:01 UTC] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1288
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_folga_com_decisao_humana_chega_ao_juiz ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1295
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo[fim_vinculo=None] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1209
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo[fim_vinculo=2026-12-02] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1206
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_com_recalculo_reescrita_lavra_antes_do_evento ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1276
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio volta — registrar que a asserção já passa em c27 e demonstrar a regressão de c29 contra o pai imediato ou o mutante. app/ponto/tests/test_e4b_c5_sem_banco.py:1266
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_frota_sem_cobranca_viva_nao_trava_colaborador volta — registrar que a asserção já passa em c27 e demonstrar a regressão de c30 contra o pai imediato ou o mutante. app/ponto/tests/test_e4b_c5_sem_banco.py:1271
```

## 06/12 05:53 · sessao 422453c473d7 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

A c34 está na cópia de trabalho, sem commit. O `MSG:` traz a LEI-AKITA com os leitores por arquivo e linha e a medida fornecida da `sonda_universo_c33` de 0 mudanças em 839 células, sendo 0 em 191 na 09/2026. [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:5) [nao verificado]

Os **112 testes sem banco passaram**. Com as fontes do pai de c28 em memória, o RED do evento chegou a `cartorio.assert_not_called()` e acusou uma chamada. O cenário `furo` passou no pai e ficou como controle de paridade. O teste ORM agora afirma a presença do julgamento antes de comparar os carimbos. [Prova local](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:16) · [Asserção ORM](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293) [nao verificado]

O executor local registrou **56/56 mutantes mortos por asserção**. `evento_volta_a_despachar` recoloca o despacho do consumidor ao cartório. `regen_sem_julgar_folga` remove a lavra anterior à emissão. `resposta_depende_do_chamador` permite que só o consumidor aceite a folga sem a lavra exigida pelos outros leitores. [Mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:19)

O instrumento de leitura da SOMBRA grava a foto integral de `FechamentoMensal` da 09/2026 e calcula o SHA-256 do arquivo gravado. Os comandos exatos de PRE e POS, os rótulos `--only` e os híbridos c28, c29, c30, c32 e c33 estão no relato. A execução com Django, os hashes reais e a certificação pelo Code e pelo opus ficam [nao verificado]. [Comandos PRE/POS](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:46) · [Rótulos e RED por commit](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:24) [nao verificado]

## 06/12 05:43 · sessao 97e3afa5c680 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir a prova de RED em c34 | onde: app/ponto/tests/test_cadastro_futuro_sem_banco.py:400

Usei `git show --stat`, os diffs dos commits e a busca `-S` para conferir os nomes introduzidos. `NAO-TOCADO` indica corpo de teste intacto, inclusive quando o commit alterou o carregador compartilhado. As linhas da triagem apontam para a versão do teste usada em cada execução. Os vereditos cobrem os módulos do anexo. Suíte integral e execução dos mutantes externos ao recorte ficam [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:400`, `app/chamados/tests/e4b_c7_mutantes.py:337`.

### c28 · 71185a8c4

O pai ainda chama `_julgar_folgas_reescritas_do_lote` antes das etapas de retenção e retratação. Os dois carregadores AST de c28 deixaram de incluir essa função. O consumidor captura a exceção e contabiliza `falhas=1`, por isso a quebra aparece como `FAIL`. O teste do evento isolado substitui `test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf` e tem nome e expectativa novos. `app/chamados/reconciliador.py:1640`, `app/chamados/reconciliador.py:1605` (pai), `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_os6_turno_aberto_saida.py:337`, `app/ponto/tests/test_e4b_c5_sem_banco.py:416` (c28).

O `TypeError` vem da comparação de `julgada_em=None` com `regenerada_em=FakeDatetime`. A chamada de regeneração chegou ao fim e a célula já estava de folga. A ausência de julgamento é relevante para a regra, mas a comparação precisa produzir uma falha de asserção quando o carimbo estiver ausente. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:289`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293` (c28).

```text
c28 | test_red_2_intervalo_frota_sem_recalculo | ALTERADO-em-c | não | TypeError ao comparar None com FakeDatetime | — | app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293
c28 | test_RED_36424_o_evento_executa_csf_uma_vez_com_premissa_viva | NAO-TOCADO | não | carregador omite _julgar_folgas_reescritas_do_lote, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:254
c28 | test_RED_conversa_impede_retratacao_generica_do_turno (premissa_morta=False) | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:320
c28 | test_RED_conversa_impede_retratacao_generica_do_turno (premissa_morta=True) | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:320
c28 | test_RED_conversa_redirecionada_impede_fecho_por_lastro | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:278
c28 | test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio | NOVO-em-c | não | mesmo NameError, para em falhas=1 antes de cartorio.assert_not_called() | — | app/ponto/tests/test_e4b_c5_sem_banco.py:429
c28 | test_RED_evento_executa_csf_antes_da_absolvicao_generica | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:347
c28 | test_RED_folga_de_hoje_reentrega_amanha_e_fecha | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:402
c28 | test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa | NAO-TOCADO | não | NameError de _julgar_folgas_reescritas_do_lote registrado no evento | — | app/ponto/tests/test_os6_turno_aberto_saida.py:100, app/ponto/tests/test_os6_turno_aberto_saida.py:620
c28 | test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha | NAO-TOCADO | não | o evento registra NameError antes da falha injetada em C7 | — | app/ponto/tests/test_os6_turno_aberto_saida.py:106, app/ponto/tests/test_os6_turno_aberto_saida.py:610
c28 | test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele | NAO-TOCADO | não | o evento registra NameError antes da falha injetada no carimbo | — | app/ponto/tests/test_os6_turno_aberto_saida.py:112, app/ponto/tests/test_os6_turno_aberto_saida.py:610
c28 | test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir | NAO-TOCADO | não | o evento registra NameError antes da falha injetada em C6 | — | app/ponto/tests/test_os6_turno_aberto_saida.py:109, app/ponto/tests/test_os6_turno_aberto_saida.py:610
c28 | test_RED_e2_retem_setembro_entregue_e_processa_novembro | NAO-TOCADO | não | NameError de _julgar_folgas_reescritas_do_lote registrado no evento | — | app/ponto/tests/test_os6_turno_aberto_saida.py:115, app/ponto/tests/test_os6_turno_aberto_saida.py:620
c28 | test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho | NAO-TOCADO | não | o evento registra NameError antes da falha injetada na fábrica | — | app/ponto/tests/test_os6_turno_aberto_saida.py:121, app/ponto/tests/test_os6_turno_aberto_saida.py:596
c28 | test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa | NAO-TOCADO | não | a chamada ao nome omitido precede o INSERT K6, e a lista de inserções ficou vazia | erro do evento nesse subcaso [nao verificado] | app/ponto/tests/test_os6_turno_aberto_saida.py:606, app/chamados/reconciliador.py:1640 (pai)
c28 | test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada | NAO-TOCADO | não | NameError de _julgar_folgas_reescritas_do_lote registrado no primeiro evento | — | app/ponto/tests/test_os6_turno_aberto_saida.py:103, app/ponto/tests/test_os6_turno_aberto_saida.py:620
c28 | test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo (fim_vinculo=None) | NOVO-em-c | sim, julgamento 13:59 anterior à reescrita 14:00 | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1189
c28 | test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo (fim_vinculo=2026-12-02) | NOVO-em-c | sim, a reescrita saiu sem regenerada_em, pré-condição da lavra | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1186, app/ponto/portas/celula.py:277 (pai)
```

Também houve um teste alterado que passou no pai. `test_RED_juiz_responde_igual_para_os_tres_chamadores` acrescentou o cenário `furo`, que o juiz do pai já barrava pelo veredito. Esse cenário não demonstrou RED para c28. `app/ponto/tests/test_e4b_c5_sem_banco.py:1426` (c28), `app/ponto/supra_juiz.py:603` (pai).

### c29 · 9704418a6

Os 22 `NameError` são de `_reescrever_grade_gerada`. A função já existe no pai c28, nascido ali segundo `-S`, e o pai a chama nas linhas 274 e 304 mostradas no traceback. c29 removeu a função e suas chamadas do código regular e também retirou o nome da lista do carregador AST. No híbrido, o carregador de c29 seleciona o corpo do pai, mas deixa sua dependência de fora. O erro antecede as asserções dos 22 testes. `app/ponto/portas/celula.py:112`, `app/ponto/portas/celula.py:274`, `app/ponto/portas/celula.py:304` (pai), `app/ponto/tests/test_cadastro_futuro_sem_banco.py:27`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:400` (c29).

```text
c29 | test_admin_tipo | NAO-TOCADO | não | AST omite _reescrever_grade_gerada | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:541
c29 | test_calendario_alcanca_gerada_alem_da_janela_e_so_ela | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:698
c29 | test_calendario_preserva_foto_manual_e_passado | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:684
c29 | test_corrigir_escala_retroativa_com_piso_amanha | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:666
c29 | test_executar_vinculo | NAO-TOCADO | não | mesmo NameError do AST, no ramo de fim de vínculo | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:480
c29 | test_fechar_vigencia | NAO-TOCADO | não | mesmo NameError do AST, no ramo de fim de vínculo | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:505
c29 | test_feriado_excluido | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:578
c29 | test_feriado_movido_atualiza_data_antiga | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:585
c29 | test_feriado_nao_escolhe_outra_geradora_sobreposta | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:752
c29 | test_feriado_salvo | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:572
c29 | test_foto_mensal_inclui_folga_sem_celula_fora_da_janela | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:787
c29 | test_futuro_sem_lacunas_novas | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:523
c29 | test_marcar_trabalha_em_feriado | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:488
c29 | test_propagar_regeneracao_template | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:498
c29 | test_reavaliar_pela_troca_de_municipio | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:493
c29 | test_regeneracao_idempotente | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:722
c29 | test_relavrar_foto_futura_so_alcanca_existentes | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:744
c29 | test_reverter_para_snapshot | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:592
c29 | test_salvar_calendario | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:654
c29 | test_signal_ancora_futura_so_reescreve_existentes | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:729
c29 | test_signal_vigencia_futura_so_reescreve_existentes | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:737
c29 | test_trocar_calendario | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:646
c29 | test_RED_com_recalculo_reescrita_lavra_antes_do_evento | NOVO-em-c | sim, evento emitido com julgamento 13:59 em vez de 14:00 | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1269
c29 | test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio (fim_vinculo=None) | NOVO-em-c | sim, julgar.assert_not_called() viu 1 despacho | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1263
c29 | test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio (fim_vinculo=2026-12-02) | NOVO-em-c | sim, julgar.assert_not_called() viu 1 despacho | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1263
```

### c30 · 4f06df941

```text
c30 | test_RED_frota_sem_cobranca_viva_nao_trava_colaborador | NOVO-em-c | sim, cadastro.travar.assert_not_called() viu 1 chamada | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1270
```

Os dois testes citados de c27 mordem nos pais próprios pela asserção da regra. O de despacho morde nos dois subcasos em c29. O de trava morde em c30, cujo pai travava no ramo `recalculo=False` mesmo sem cobrança viva. Em c30, o teste de despacho passou no pai com as mesmas expectativas, agora acessando o mock pelo retorno `cadastro.julgar`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1263` (c29), `app/ponto/portas/celula.py:235` (pai de c30), `app/ponto/tests/test_e4b_c5_sem_banco.py:1264`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1270` (c30).

### c32 · d03c5af1d

```text
c32 | test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana (leitor=porta) | NOVO-em-c | sim, o dia sem via humana deveria ser julgado e teve 0 chamadas | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1489
c32 | test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana (leitor=pos_vinculo) | NOVO-em-c | sim, o placar pulou 2 dias por decisão humana em vez de 1 | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1493
c32 | test_RED_c32_frota_lavra_folga_com_carimbos_iguais | NOVO-em-c | sim, a lista de chamados da lavra ficou ausente | — | — | app/chamados/tests/test_e2_celula_regenerada_reavalia.py:336
c32 | test_RED_c32_carimbo_nao_decide_despacho_da_folga (carimbo igual) | NOVO-em-c | sim, o evento saiu com lavra_ao_emitir=None | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1292
c32 | test_RED_c32_carimbo_nao_decide_despacho_da_folga (carimbo posterior) | NOVO-em-c | sim, o evento saiu com lavra_ao_emitir=None | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1292
c32 | test_RED_c32_folga_com_decisao_humana_chega_ao_juiz | NOVO-em-c | sim, a folga com decisão humana teve 0 consultas ao juiz em vez de 1 | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1299
```

O teste existente `test_celula_com_veredito_HUMANO_nao_e_rejulgada` passou com ajuste de fixture. Agora registra `justificado` via `admin` e continua esperando zero chamadas. O pai já excluía `justificado` pelo rótulo. A âncora `desfazer_apaga_admin` também foi ajustada no catálogo de mutantes. A execução dessa variante fica [nao verificado]. `app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:118`, `app/ponto/portas/celula.py:502`, `app/colaboradores/services/pos_vinculo.py:15` (pai), `app/ponto/tests/test_cadastro_futuro_c5.py:38`, `app/ponto/tests/test_cadastro_futuro_c5.py:75`.

### c33 · 5637f6735

O anexo registra 34 testes passando no pai. O diff mostra dois corpos de teste ajustados e duas âncoras compartilhadas atualizadas, sem teste novo. Os quatro casos afetados são ajustes de fixture ou de âncora. `app/ponto/tests/test_porta_celula_dia.py:276`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:243`, `app/colaboradores/tests/test_feriado_matriz_p1.py:58`.

- `test_reverter_nao_julga_dia_futuro_nem_veredito_humano` congela o relógio em 30/09 para lavrar `trabalhou` via `admin`. O pai já usa a via humana para decidir se deve rejulgar. As expectativas continuam sendo zero chamadas nos dois cenários. `app/ponto/tests/test_porta_celula_dia.py:276`, `app/ponto/portas/celula.py:498` (pai).
- `test_veredito_humano_preserva_ata_mas_dispara_dinheiro` passa a lavrar `justificado` via `admin`. O pai já grava `veredito_via` pela lavra e usa essa via na exclusão do rejulgamento. As asserções existentes de reversão, ata e dinheiro continuam valendo. `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:220`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:243`, `app/ponto/portas/celula.py:498`, `app/ponto/portas/celula.py:1207` (pai).
- `test_MUTANTE_localdate_no_rabo_morre` e `test_MUTANTE_maior_vira_maior_igual_morre` mantêm os cenários e a asserção que exige a morte do mutante. As duas âncoras agora apontam para `if _d > hoje or _d in _humanas`, trecho que já existe no pai c32 e permite aplicar ambas as substituições. `app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `app/colaboradores/tests/test_feriado_matriz_p1.py:148`, `app/ponto/portas/celula.py:501` (pai).

### Volta c34

```text
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_red_2_intervalo_frota_sem_recalculo volta | afirmar a presença do julgamento antes de comparar os carimbos | app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_36424_o_evento_executa_csf_uma_vez_com_premissa_viva volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_conversa_impede_retratacao_generica_do_turno volta | carregar a dependência nos dois subcasos | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_conversa_redirecionada_impede_fecho_por_lastro volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio volta | corrigir o carregador para a prova chegar à asserção de despacho | app/ponto/tests/test_e4b_c5_sem_banco.py:430 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_evento_executa_csf_antes_da_absolvicao_generica volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_folga_de_hoje_reentrega_amanha_e_fecha volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_os6_turno_aberto_saida.py:337 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha volta | remover o NameError que intercepta a falha C7 | app/ponto/tests/test_os6_turno_aberto_saida.py:610 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele volta | remover o NameError que intercepta a falha de carimbo | app/ponto/tests/test_os6_turno_aberto_saida.py:610 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir volta | remover o NameError que intercepta a falha C6 | app/ponto/tests/test_os6_turno_aberto_saida.py:610 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_e2_retem_setembro_entregue_e_processa_novembro volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_os6_turno_aberto_saida.py:337 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho volta | remover o NameError que intercepta a falha da fábrica | app/ponto/tests/test_os6_turno_aberto_saida.py:596 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa volta | corrigir o carregador antes de aferir o INSERT K6 | app/ponto/tests/test_os6_turno_aberto_saida.py:337 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_os6_turno_aberto_saida.py:337 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo ok | asserções de reescrita e julgamento mordem nos dois subcasos | app/ponto/tests/test_e4b_c5_sem_banco.py:1186 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_juiz_responde_igual_para_os_tres_chamadores volta | o cenário novo já passa no pai, tratar como controle ou demonstrar a diferença de regra na asserção | app/ponto/tests/test_e4b_c5_sem_banco.py:1430 (c28), app/ponto/supra_juiz.py:606 (pai)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_admin_tipo volta | carregar _reescrever_grade_gerada do pai | app/ponto/tests/test_cadastro_futuro_sem_banco.py:541 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_calendario_alcanca_gerada_alem_da_janela_e_so_ela volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:698 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_calendario_preserva_foto_manual_e_passado volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:684 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_corrigir_escala_retroativa_com_piso_amanha volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:666 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_executar_vinculo volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:480 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_fechar_vigencia volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:505 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_feriado_excluido volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:578 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-IN

[truncado em 20000 de 25064 caracteres]

## 06/12 05:35 · sessao 9449b075c249 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · sonda · origem=Code

RESUMO: achado 1 | proximo: registrar 1 batida com mudança de data_turno em 129.923 apuráveis, 0 de 26.799 em 09/2026 e 0 de 4.631 em 12/2026 (DADO RASPADO:3) | onde: app/ponto/turnos.py:308

```json
{
  "competencia_corrente": "2026-12",
  "competencia_exportada_guardada": "2026-09",
  "destaques_por_competencia_e_empresa": {
    "2026-09": {
      "1": {
        "apuraveis": {"batidas": 59, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 59, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 13, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 13, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2": {
        "apuraveis": {"batidas": 20914, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 505, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 432, "data_turno_diferente": 0}, "igual_hf": {"batidas": 48, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15170, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1610, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1488, "data_turno_diferente": 0}, "igual_hf": {"batidas": 188, "data_turno_diferente": 0}, "sem_hf": {"batidas": 159, "data_turno_diferente": 0}}
      },
      "3": {
        "apuraveis": {"batidas": 4785, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 83, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 106, "data_turno_diferente": 0}, "igual_hf": {"batidas": 10, "data_turno_diferente": 0}, "sem_hf": {"batidas": 3433, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 330, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 415, "data_turno_diferente": 0}, "igual_hf": {"batidas": 48, "data_turno_diferente": 0}, "sem_hf": {"batidas": 74, "data_turno_diferente": 0}}
      },
      "4": {
        "apuraveis": {"batidas": 1041, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 38, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 28, "data_turno_diferente": 0}, "igual_hf": {"batidas": 2, "data_turno_diferente": 0}, "sem_hf": {"batidas": 648, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 97, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 74, "data_turno_diferente": 0}, "igual_hf": {"batidas": 10, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "20": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "21": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "29": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      }
    },
    "2026-12": {
      "1": {
        "apuraveis": {"batidas": 15, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2": {
        "apuraveis": {"batidas": 3742, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 87, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 88, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2660, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 249, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 276, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 1, "data_turno_diferente": 0}}
      },
      "3": {
        "apuraveis": {"batidas": 737, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 11, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 20, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 507, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 43, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 48, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "4": {
        "apuraveis": {"batidas": 137, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 7, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 7, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 67, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 13, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 13, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "20": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "21": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "29": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      }
    }
  },
  "fuso": "UTC-03:00",
  "por_empresa_e_competencia": {
    "1": {
      "2026-07": {
        "apuraveis": {"batidas": 2, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2, "data_turno_diferente": 0}}
      },
      "2026-09": {
        "apuraveis": {"batidas": 59, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 59, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 13, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 13, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2026-10": {
        "apuraveis": {"batidas": 115, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 115, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 32, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 32, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2026-11": {
        "apuraveis": {"batidas": 104, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 104, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 26, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 24, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2026-12": {
        "apuraveis": {"batidas": 15, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      }
    },
    "2": {
      "2026-04": {
        "apuraveis": {"batidas": 2, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2, "data_turno_diferente": 0}}
      },
      "2026-05": {
        "apuraveis": {"batidas": 30, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 29, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 5, "data_turno_diferente": 0}, "igual_hf": {"batidas": 1, "data_turno_diferente": 0}, "sem_hf": {"batidas": 1, "data_turno_diferente": 0}}
      },
      "2026-06": {
        "apuraveis": {"batidas": 154, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 5, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 6, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 118, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 14, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 9, "data_turno_diferente": 0}, "igual_hf": {"batidas": 4, "data_turno_diferente": 0}, "sem_hf": {"batidas": 40, "data_turno_diferente": 0}}
      },
      "2026-07": {
        "apuraveis": {"batidas": 7315, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 182, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 133, "data_turno_diferente": 0}, "igual_hf": {"batidas": 10, "data_turno_diferente": 0}, "sem_hf": {"batidas": 5369, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 594, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 489, "data_turno_diferente": 0}, "igual_hf": {"batidas": 47, "data_turno_diferente": 0}, "sem_hf": {"batidas": 108, "data_turno_diferente": 0}}
      },
      "2026-08": {
        "apuraveis": {"batidas": 20772, "data_turno_diferente": 1},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 582, "data_turno_diferente": 1}, "hf_1min_a_10min": {"batidas": 430, "data_turno_diferente": 0}, "igual_hf": {"batidas": 52, "data_turno_diferente": 1}, "sem_hf": {"batidas": 14890, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1695, "data_turno_diferente": 1}, "hf_1min_a_10min": {"batidas": 1482, "data_turno_diferente": 0}, "igual_hf": {"batidas": 146, "data_turno_diferente": 1}, "sem_hf": {"batidas": 133, "data_turno_diferente": 0}}
      },
      "2026-09": {
        "apuraveis": {"batidas": 20914, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 505, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 432, "data_turno_diferente": 0}, "igual_hf": {"batidas": 48, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15170, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1610, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1488, "data_turno_diferente": 0}, "igual_hf": {"batidas": 188, "data_turno_diferente": 0}, "sem_hf": {"batidas": 159, "data_turno_diferente": 0}}
      },
      "2026-10": {
        "apuraveis": {"batidas": 21887, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 571, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 446, "data_turno_diferente": 0}, "igual_hf": {"batidas": 61, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15823, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1662, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1429, "data_turno_diferente": 0}, "igual_hf": {"batidas": 189, "data_turno_diferente": 0}, "sem_hf": {"batidas": 28, "data_turno_diferente": 0}}
      },
      "2026-11": {
        "apuraveis": {"batidas": 21082, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 549, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 501, "data_turno_diferente": 0}, "igual_hf": {"batidas": 33, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15017, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1573, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1527, "data_turno_diferente": 0}, "igual_hf": {"batidas": 128, "data_turno_diferente": 0}, "sem_hf": {"batidas": 73, "data_turno_diferente": 0}}
      },
      "2026-12": {
        "apuraveis": {"batidas": 3742, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 87, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 88, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2660, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 249, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 276, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 1, "data_turno_diferente": 0}}
      }
    },
    "3": {
      "2026-05": {
        "apuraveis": {"batidas": 97, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 4, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 4, "data_turno_diferente": 0}, "sem_hf": {"batidas": 46, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 4, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 4, "data_turno_diferente": 0}, "sem_hf": {"batidas": 32, "data_turno_diferente": 0}}
      },
      "2026-06": {
        "apuraveis": {"batidas": 1900, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 19, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 52, "data_turno_diferente": 0}, "igual_hf": {"batidas": 8, "data_turno_diferente": 0}, "sem_hf": {"batidas": 1250, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 94, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 163, "data_turno_diferente": 0}, "igual_hf": {"batidas": 34, "data_turno_diferente": 0}, "sem_hf": {"batidas": 96, "data_turno_diferente": 0}}
      },
      "2026-07": {
        "apuraveis": {"batidas": 5537, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 93, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 118, "data_turno_diferente": 0}, "igual_hf": {"batidas": 10, "data_turno_diferente": 0}, "sem_hf": {"batidas": 3772, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 313, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 458, "data_turno_diferente": 0}, "igual_hf": {"batidas": 46, "data_turno_diferente": 0}, "sem_hf": {"batidas": 147, "data_turno_diferente": 0}}
      },
      "2026-08": {
        "apuraveis": {"batidas": 4959, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 81, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 130, "data_turno_diferente": 0}, "igual_hf": {"batidas": 14, "data_turno_diferente": 0}, "sem_hf": {"batidas": 3442, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s":

[truncado em 20000 de 35352 caracteres]

## 06/12 05:32 · sessao f7037a2789bc · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 19 | proximo: validar a base com fixtures compatíveis e confirmar a coleta dos dois REDs ausentes | onde: app/ponto/tests/test_os6_turno_aberto_saida.py:337

Das 27 ocorrências, **8 atingem a asserção da regra e 19 são artefatos da execução mista**. Entre os artefatos, 17 ocorrências são de métodos antigos e 2 de métodos novos. A origem de cada método foi apurada com `git log -S 'def test_…('` na ancestralidade de `5637f6735`. As linhas abaixo seguem a ordem do anexo e citam o ponto da falha.

### 27 ocorrências

`test_red_2_intervalo_frota_sem_recalculo` | ANTIGO `1992f7a41` | ARTEFATO — c28 trocou a expectativa anterior por uma comparação que levanta `TypeError` com `julgada_em=None`. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293`, `c27:app/chamados/tests/test_e2_celula_regenerada_reavalia.py:290`  
`test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana` (`leitor='porta'`) | NOVO `d03c5af1d` | ARTEFATO — a chamada omite `motivo_recalculo`, obrigatório na assinatura c27. `app/ponto/tests/test_e4b_c5_sem_banco.py:1487`, `c27:app/ponto/portas/celula.py:406`  
`test_MUTANTE_localdate_no_rabo_morre` | ANTIGO `58de06922` | ARTEFATO — a âncora de texto atualizada em c33 procura `hoje` onde c27 usa `_hoje_j`. O mutante aborta antes do cenário. `app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `app/colaboradores/tests/test_feriado_matriz_p1.py:86`, `c27:app/ponto/portas/celula.py:478`  
`test_MUTANTE_maior_vira_maior_igual_morre` | ANTIGO `58de06922` | ARTEFATO — a mesma incompatibilidade de âncora impede aplicar a troca de `>` por `>=`. `app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `app/colaboradores/tests/test_feriado_matriz_p1.py:86`, `c27:app/ponto/portas/celula.py:478`  
`test_RED_36424_o_evento_executa_csf_uma_vez_com_premissa_viva` | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no consumidor montado por AST com o auxiliar ausente. `app/ponto/tests/test_e4b_c5_sem_banco.py:254`  
`test_RED_conversa_impede_retratacao_generica_do_turno` (`premissa_morta=False`) | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no mesmo consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:320`  
`test_RED_conversa_impede_retratacao_generica_do_turno` (`premissa_morta=True`) | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no mesmo consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:320`  
`test_RED_conversa_redirecionada_impede_fecho_por_lastro` | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no mesmo consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:278`  
`test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio` | NOVO `71185a8c4` | ARTEFATO — o contador cai antes de `cartorio.assert_not_called()`, que verifica a regra. `app/ponto/tests/test_e4b_c5_sem_banco.py:429`, `app/ponto/tests/test_e4b_c5_sem_banco.py:430`  
`test_RED_evento_executa_csf_antes_da_absolvicao_generica` | ANTIGO `5710be966` | ARTEFATO — `falhas=1` no consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:347`  
`test_RED_folga_de_hoje_reentrega_amanha_e_fecha` | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:402`  
`test_RED_c32_frota_lavra_folga_com_carimbos_iguais` | NOVO `d03c5af1d` | RED-CERTO — os carimbos estão iguais e a folga está gravada, mas falta a lavra do chamado. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:334`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:336`  
`test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana` (`leitor='pos_vinculo'`) | NOVO `d03c5af1d` | RED-CERTO — c27 pula as duas células pelo veredito, embora só uma tenha via humana. `app/ponto/tests/test_e4b_c5_sem_banco.py:1467`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1493`, `c27:app/colaboradores/services/pos_vinculo.py:68`  
`test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | ANTIGO `941570863` | ARTEFATO — `NameError` registrado no evento. `app/ponto/tests/test_os6_turno_aberto_saida.py:100`, `app/ponto/tests/test_os6_turno_aberto_saida.py:620`  
`test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | ANTIGO `941570863` | ARTEFATO — o evento registra `NameError` antes da falha de C7 injetada pelo teste. `app/ponto/tests/test_os6_turno_aberto_saida.py:106`, `app/ponto/tests/test_os6_turno_aberto_saida.py:610`  
`test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | ANTIGO `941570863` | ARTEFATO — o evento registra `NameError` antes da falha de carimbo esperada. `app/ponto/tests/test_os6_turno_aberto_saida.py:112`, `app/ponto/tests/test_os6_turno_aberto_saida.py:610`  
`test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | ANTIGO `941570863` | ARTEFATO — o evento registra `NameError` antes da falha de C6 injetada pelo teste. `app/ponto/tests/test_os6_turno_aberto_saida.py:109`, `app/ponto/tests/test_os6_turno_aberto_saida.py:610`  
`test_RED_e2_retem_setembro_entregue_e_processa_novembro` | ANTIGO `941570863` | ARTEFATO — `NameError` registrado no evento. `app/ponto/tests/test_os6_turno_aberto_saida.py:115`, `app/ponto/tests/test_os6_turno_aberto_saida.py:620`  
`test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | ANTIGO `f733f25c4` | ARTEFATO — o evento registra `NameError` antes da falha de fábrica esperada. `app/ponto/tests/test_os6_turno_aberto_saida.py:596`, `c27:app/chamados/reconciliador.py:1593`  
`test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | ANTIGO `96dc3ea35` | ARTEFATO — a chamada ao auxiliar ausente precede o INSERT. A lista vazia é verificada antes da leitura do erro do evento. `c27:app/chamados/reconciliador.py:1640`, `c27:app/chamados/reconciliador.py:1644`, `app/ponto/tests/test_os6_turno_aberto_saida.py:606`  
`test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | ANTIGO `acd0e673c` | ARTEFATO — `NameError` no evento da rodada. `app/ponto/tests/test_os6_turno_aberto_saida.py:103`, `app/ponto/tests/test_os6_turno_aberto_saida.py:620`  
`test_RED_c32_carimbo_nao_decide_despacho_da_folga` (`julgada_em_anterior=14:00:00`) | NOVO `d03c5af1d` | RED-CERTO — com carimbos iguais, o evento sai sem a lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1292`  
`test_RED_c32_carimbo_nao_decide_despacho_da_folga` (`julgada_em_anterior=14:00:01`) | NOVO `d03c5af1d` | RED-CERTO — com julgamento anterior à operação mas carimbo maior que o da reescrita, o evento também sai sem a lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1284`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1292`  
`test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` | NOVO `d03c5af1d` | RED-CERTO — o juiz recebe zero chamadas para a folga com decisão humana. `app/ponto/tests/test_e4b_c5_sem_banco.py:1299`  
`test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` (`fim_vinculo=None`) | NOVO `71185a8c4` | RED-CERTO — a folga reescrita mantém o julgamento anterior à reescrita. `app/ponto/tests/test_e4b_c5_sem_banco.py:1213`  
`test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` (`fim_vinculo=2026-12-02`) | NOVO `71185a8c4` | RED-CERTO — a célula vira folga, mas c27 grava só `trabalha` e `dna` nesse ramo e deixa `regenerada_em=None`. A asserção do carimbo falha antes da checagem da lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1210`, `c27:app/ponto/portas/celula.py:272`, `c27:app/ponto/portas/celula.py:279`  
`test_RED_com_recalculo_reescrita_lavra_antes_do_evento` | NOVO `9704418a6` | RED-CERTO — o evento é emitido com a hora do julgamento anterior à reescrita. `app/ponto/tests/test_e4b_c5_sem_banco.py:1280`, `c27:app/ponto/portas/celula.py:328`

### Por que o `NameError` aparece

**A omissão veio de c28 `71185a8c4`.** O teste extrai funções individuais do fonte por AST e as executa no dicionário `rec`. Em c27, o OS6 incluía `_julgar_folgas_reescritas_do_lote` nessa lista. C28 retirou a inclusão junto com a chamada e a definição no reconciliador. Na combinação do anexo, a função continua definida no arquivo c27, mas o carregador dos testes c33 executa apenas os nós da lista e deixa esse nome fora de `rec`. A chamada c27 então levanta `NameError`. `app/chamados/tests/e4_apoio.py:8`, `app/chamados/tests/e4_apoio.py:14`, `c27:app/ponto/tests/test_os6_turno_aberto_saida.py:340`, `app/ponto/tests/test_os6_turno_aberto_saida.py:337`, `c27:app/chamados/reconciliador.py:1640`, `c27:app/chamados/reconciliador.py:1666`.

O consumidor captura a exceção, grava `evento.erro` e soma `falhas`. O carregador de `EntregaCsfTest` perdeu a mesma inclusão em c28. Isso explica estaticamente os sete `falhas=1` dessa classe e o INSERT ausente no caso K6. A mensagem interna desses oito casos é [nao verificado], pois o anexo mostra apenas o contador ou a lista vazia. Com os testes próprios de c27, o nome é carregado e esse `NameError` específico fica explicado pela mistura de versões. O resultado de uma execução de c27 com seus próprios testes é [nao verificado]. `c27:app/chamados/reconciliador.py:1605`, `c27:app/chamados/reconciliador.py:1612`, `c27:app/chamados/reconciliador.py:1620`, `c27:app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_os6_turno_aberto_saida.py:606`.

### Novos ausentes dos `ERROR` e `FAIL`

- `test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio` | NOVO `9704418a6` (c29). Os dois subcasos retornam após `salvar_tipo`. A frota de c27 já chama a regeneração com `recalculo=False`, e o julgamento nessa base depende de `recalculo`. A expectativa de zero despachos já é satisfeita em c27. `app/ponto/tests/test_e4b_c5_sem_banco.py:1206`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`, `c27:app/escala/services/cadastro_tipo.py:353`, `c27:app/ponto/portas/celula.py:469`.
- `test_RED_frota_sem_cobranca_viva_nao_trava_colaborador` | NOVO `4f06df941` (c30). A regeneração de c27 já entra no bloco de escrita sem essa trava. A trava que o teste verifica existia em c29 para o caminho com `recalculo=False`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1273`, `c27:app/ponto/portas/celula.py:225`, `c29:app/ponto/portas/celula.py:235`.

Os nove módulos de teste alterados somam 180 métodos, o total informado no anexo. Os dois métodos ausentes pertencem à mesma classe que aparece entre as falhas, e a leitura do caminho executado sustenta que ambos **não mordem em c27**. A lista literal dos nove labels e o resultado individual dos testes que passaram são [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:941`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1273`.

## 06/12 05:31 · sessao 82a168bb074b · - · - · origem=Ronald (tmux)

O `NameError` é um artefato do ensaio misto. No c27, o teste OS6 carregava `_julgar_folgas_reescritas_do_lote` no dicionário `rec`. O c28 `71185a8c4` tirou essa entrada da lista de extração, e o c33 herdou a remoção. `funcao()` compila uma função por vez com `rec` como namespace, de modo que uma definição presente no arquivo pode faltar no namespace. O c27 chama o nome em `:1640` e o define em `:1666`. A fixture do próprio c27 inclui o nome e usa uma célula de trabalho sem carimbo de reescrita, que o helper descarta. O resultado integral de c27 com seus próprios testes segue [nao verificado]. `c27:app/ponto/tests/test_os6_turno_aberto_saida.py:160`, `c27:app/ponto/tests/test_os6_turno_aberto_saida.py:340`, `app/ponto/tests/test_os6_turno_aberto_saida.py:337`, `app/chamados/tests/e4_apoio.py:8`, `c27:app/chamados/reconciliador.py:1640`, `c27:app/chamados/reconciliador.py:1666`, `c27:app/chamados/reconciliador.py:1676`.

| Teste OS6 | Origem e classificação | [nao verificado]
|---|---|
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:620` |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:610` |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:610` |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:610` |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:620` |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | ANTIGO `f733f25c4` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:596` |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | ANTIGO `96dc3ea35` · ARTEFATO · `[] != [23]` em `app/ponto/tests/test_os6_turno_aberto_saida.py:606`. A chamada do helper ausente antecede `registrar_retencao` em `c27:app/chamados/reconciliador.py:1640` e `c27:app/chamados/reconciliador.py:1644`. Erro interno desta ocorrência [nao verificado]. |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | ANTIGO `acd0e673c` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:620` |

A fixture de `EntregaCsfTest` perdeu a mesma entrada em `71185a8c4`. Isso explica estaticamente as sete ocorrências de `falhas=1` na classe. O log só imprime o contador para elas, então a exceção interna individual segue [nao verificado]. `c27:app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `c27:app/chamados/reconciliador.py:1605`, `c27:app/chamados/reconciliador.py:1620`.

Dois métodos adicionados ficaram fora da lista de falhas: `test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio` (`9704418a6`, c29) e `test_RED_frota_sem_cobranca_viva_nao_trava_colaborador` (`4f06df941`, c30). Ambos pertencem à classe com falhas registradas no anexo. A passagem individual é inferida pela ausência de falhas, já que o anexo não lista os sucessos nominalmente. `app/ponto/tests/test_e4b_c5_sem_banco.py:939`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1273`.

## 06/12 05:31 · sessao 06d01f0536f9 · - · - · origem=Ronald (tmux)

A faixa introduz 9 nomes de teste, incluindo uma substituição em c28. Os únicos ausentes das ocorrências ERROR/FAIL são: [nao verificado]

- `test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio` — c29 `9704418a6`, confirmado por `git log -S`. Os dois subcasos verificam ausência de despacho e preservação do carimbo anterior. `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`
- `test_RED_frota_sem_cobranca_viva_nao_trava_colaborador` — c30 `4f06df941`, confirmado por `git log -S`. Verifica ausência da trava. `app/ponto/tests/test_e4b_c5_sem_banco.py:1273`

Os nove módulos `test_*.py` tocados somam 180 métodos, exatamente a contagem do anexo. A classe inclui quatro métodos novos que constam do log e os dois acima, todos coletáveis e sem marca de skip. O comando literal dos nove labels está [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:941`

Ambos os testes entram no ramo `legada=False` e param depois de `salvar_tipo`. A frota c27 usa `recalculo=False` e, portanto, pula o julgamento. A porta de regeneração c27 também não chama a trava introduzida no intervalo. Isso explica por que as duas asserções já são satisfeitas na base comum. `app/ponto/tests/test_e4b_c5_sem_banco.py:1206`, `5710be966:app/escala/services/cadastro_tipo.py:355`, `5710be966:app/ponto/portas/celula.py:225`, `5710be966:app/ponto/portas/celula.py:469`

## 06/12 05:31 · sessao a4bd8bad978d · - · - · origem=Ronald (tmux)

As sete ocorrências de `EntregaCsfTest` são artefatos do carregamento por AST. O c28 `71185a8c4` retirou `_julgar_folgas_reescritas_do_lote` da lista de funções que o teste carrega. A rotina c27 ainda chama o nome no namespace isolado e converte a exceção em `falhas=1`. O anexo imprime apenas o contador para esses sete casos, mas o encadeamento explica a falha antes das asserções de regra. `c33:app/ponto/tests/test_e4b_c5_sem_banco.py:217–229`, `app/chamados/tests/e4_apoio.py:8–20`, `c27:app/chamados/reconciliador.py:1593`, `:1605–1620`, `:1640`.

- `test_RED_36424_o_evento_executa_csf_uma_vez_com_premissa_viva` | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:254`.
- `test_RED_conversa_impede_retratacao_generica_do_turno` (`premissa_morta=False`) | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:320`.
- `test_RED_conversa_impede_retratacao_generica_do_turno` (`premissa_morta=True`) | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:320`.
- `test_RED_conversa_redirecionada_impede_fecho_por_lastro` | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:278`.
- `test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio` | NOVO `71185a8c4` | ARTEFATO, global omitida no carregamento AST. A execução para no contador em `app/ponto/tests/test_e4b_c5_sem_banco.py:429`, antes de `cartorio.assert_not_called()` em `:430`.
- `test_RED_evento_executa_csf_antes_da_absolvicao_generica` | ANTIGO `5710be966` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:347`.
- `test_RED_folga_de_hoje_reentrega_amanha_e_fecha` | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:402`.
- `test_MUTANTE_localdate_no_rabo_morre` | ANTIGO `58de06922` | ARTEFATO, o padrão atualizado em c33 aborta a aplicação do mutante. `c33:app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `:86`, `:153`, `c27:app/ponto/portas/celula.py:473`, `:478`.
- `test_MUTANTE_maior_vira_maior_igual_morre` | ANTIGO `58de06922` | ARTEFATO, o padrão atualizado em c33 aborta a aplicação do mutante. `c33:app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `:86`, `:162`, `c27:app/ponto/portas/celula.py:478`.

O carregador original de c27 inclui o auxiliar tanto em Entrega quanto em OS6. O c28 remove a inclusão dos dois testes junto com a definição e a chamada do código. O `NameError` específico está explicado pela combinação do carregador novo com a chamada antiga. O resultado de uma execução integral do próprio c27 é [nao verificado]. `c27:app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `c27:app/ponto/tests/test_os6_turno_aberto_saida.py:340`, `c33:app/ponto/tests/test_os6_turno_aberto_saida.py:337–343`, `c27:app/chamados/reconciliador.py:1640`, `:1666`. [nao verificado]

No K6, a chamada ao auxiliar precede o trecho que coleta e registra a retenção, o que explica estaticamente a lista sem INSERT. O anexo traz `[] != [23]`; a exceção individual de K6 é [nao verificado]. `c27:app/chamados/reconciliador.py:1640–1644`, `c33:app/ponto/tests/test_os6_turno_aberto_saida.py:437–443`, `:603–610`.

## 06/12 05:22 · sessao bf9fbf7e0f8d · E4B-SCA-25-COBRANCA-INDEVIDA · sonda · origem=Code

RESUMO: verde | proximo: usar 0 de 191 na GUARDA 09/2026 | onde: app/docs/RELATO.md:403

1. **O universo é plausível e não vazio.** O JSON traz `"celulas_total": 159152`, `"celulas_com_veredito": 148886` e `"celulas_veredito_no_alvo": 839`. A distribuição `{"faltou": 108, "justificado": 57, "trabalhou": 674}` soma `839` e coincide com os valores de `VEREDITOS_ADMIN` e `_HUMANOS`. Dentro do alvo, o filtro `veredito_via IS NULL OR veredito_via <> 'admin'` deveria retornar **0**, pois `"alvo_por_via": {"admin": 839}` cobre o alvo inteiro. (`app/escala/models.py:1772`, `app/colaboradores/services/pos_vinculo.py:15`, `app/docs/RELATO.md:403`)
2. **O zero da `sonda_via_c33` se confirma no JSON fornecido.** São **0 de 839** no total e **0 de 191** em `2026-09`, onde o JSON traz `"c32_rejulgaria": 0`. A execução em PROD e o código da sonda que gerou este JSON ficam [nao verificado]. (`app/docs/RELATO.md:403`)
3. **Impacto do achado 2 na GUARDA 09/2026: 0 células do alvo com via diferente de `admin` e 0 com via nula.** O JSON traz `"alvo_09_2026_por_via": {"admin": 191}`. Na cópia, a lavra do cartório preserva o veredito quando a via é `admin`. (`app/ponto/portas/celula.py:1114`, `app/ponto/portas/celula.py:1121`)

## 06/12 05:21 · sessao c7b8d3af385a · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: achado 1 | proximo: revisar a SONDA corrigida | onde: sonda_falhou.py:143

### Causas e caminhos de falha

1. **`TypeError` confirmado no anexo.** `contar_faixas` exige `mudou`. A chamada da faixa civil passa esse argumento e a chamada da véspera noturna o omite. A primeira batida que chegar à segunda chamada encerra a sonda, inclusive quando `hf_noturno` é `None`. A exceção que efetivamente produziu o `rc=1` em PROD é [nao verificado]. `sonda_falhou.py:91`, `sonda_falhou.py:137`, `sonda_falhou.py:143`.

2. **Envelope e guarda de transação.** Em PROD, o wrapper monta a árvore em `/app:ro`, usa `config.settings.saas` e chama `python manage.py tenant_command shell --schema=juliani --command "exec(...)"` com a role `leitor`. O envelope inicia um processo de shell Django e o `atomic()` explícito está na sonda. O settings da cópia usa o backend PostgreSQL de `django-tenants` com o autocommit padrão do Django. Se a conexão chegar com `in_atomic_block=True` ou autocommit desligado, o anexo levanta seu próprio `RuntimeError`. Se `get_autocommit()` falhar ao obter a conexão, a exceção também escapa. O estado da conexão na execução de PROD é [nao verificado]. `bin/sonda_leitura.sh:93`, `bin/sonda_leitura.sh:128`, `bin/sonda_leitura.sh:140`, `bin/sonda_leitura.sh:232`, `bin/sonda_leitura.sh:235`, `bin/sonda_leitura.sh:239`, `app/config/settings/saas.py:83`, `sonda_falhou.py:147`.

3. **`SET TRANSACTION` e `.iterator()`.** O anexo pede `REPEATABLE READ, READ ONLY` antes da primeira consulta ORM explícita do seu `atomic()`. Uma consulta que já tenha fixado o snapshot **na mesma transação** pode fazer o `SET` falhar. O `.iterator()` aparece depois do `SET` e é consumido dentro do `atomic()`, portanto sua posição no anexo não causa um `SET` tardio. Falhas do cursor ou do banco durante a leitura também escapam no original. O SQL emitido pelas dependências e o estado do cursor naquela execução são [nao verificado]. A correção usa o cursor do driver para o `SET` antes do primeiro cursor ORM da transação e materializa páginas por colaborador. `sonda_falhou.py:152`, `sonda_falhou.py:154`, `sonda_falhou.py:158`, `sonda_falhou.py:163`, `app/requirements.txt:16`, `app/requirements.txt:21`.

4. **Vínculo, aridade e chaves conferem.** `celulas_do_periodo` retorna `dict[(colaborador_id, data), CelulaDia]`. Cada valor tem `escala_geradora_id`, que pode ser nulo e é aceito em `mais=`. `vinculo_do_dia` recebe o mesmo mapa e devolve `EscalaColaborador` ou `None`. `EscalaColaborador.marcos_do_dia` aceita `celulas=` e devolve quatro itens. Seu fallback chama `TipoEscala.marcos_do_dia(data)`, que aceita só `data` e também devolve quatro itens. O anexo passa a keyword ao vínculo, como exige o contrato. `app/escala/alimentacao.py:54`, `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:157`, `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/escala/models.py:1703`, `app/escala/models.py:1109`, `app/escala/models.py:1144`, `app/escala/models.py:326`.

5. **Horários e dados inválidos podem derrubar a leitura.** Os campos do template são `TimeField`. Os overrides e o DNA são convertidos para `time` antes do retorno normal. Um override malformado pode falhar no `.get`, no índice ou na conversão. Um `dna` ou `marcos` com estrutura inesperada pode falhar no `.get`, e um marco fora de `HH:MM` pode falhar no `.split`, no desempacotamento ou em `time(...)`. Isso alcança tanto a leitura das faixas como a carga histórica. Se um `str` chegar diretamente aos consumidores, há caminhos para `TypeError` em `combine` e nas comparações, e para `AttributeError` em `hi.hour`. Timestamp ingênuo também pode falhar em `localtime`. A presença desses dados em PROD é [nao verificado]. `app/escala/models.py:50`, `app/escala/models.py:214`, `app/escala/models.py:224`, `app/escala/models.py:337`, `app/escala/models.py:1135`, `app/escala/utils.py:19`, `app/escala/utils.py:103`, `app/escala/servico_jornada.py:111`, `app/ponto/turnos.py:55`, `app/ponto/turnos.py:236`, `app/ponto/turnos.py:343`, `app/ponto/turnos.py:3076`, `sonda_falhou.py:45`, `sonda_falhou.py:48`, `sonda_falhou.py:95`.

6. **O histórico cobre as PKs apresentadas na mesma fotografia.** Nesta chamada sem recorte, evento ou `ate`, a carga usa o mesmo `batidas_apuraveis(None)`, filtrado pelos colaboradores do lote. Inicializa `dias` com a data civil de cada PK e sobrescreve as reclamadas por turno. A forma é `{cid: (turnos, dias)}`. Os acessos diretos do anexo poderiam levantar `KeyError` se faltasse `cid` ou `pk`. Com carga concluída, mesmos IDs e mesmo snapshot, a cobertura decorre desse código, inclusive para batida sem turno reclamante. `app/ponto/turnos.py:2932`, `app/ponto/turnos.py:2998`, `app/ponto/turnos.py:3019`, `app/ponto/turnos.py:3043`, `app/ponto/turnos.py:3079`, `app/ponto/turnos.py:3085`, `sonda_falhou.py:126`, `sonda_falhou.py:132`.

7. **O patch alcança o juiz nesta cópia.** A carga chama `_turnos_do_colab_puro`, que chama `parear_turnos`, que chama `_mk`. `_mk` resolve `_data_do_turno` no próprio módulo `ponto.turnos`, onde a sonda aplica o patch. O predicado da cópia usa `<`; a variante inclusiva troca essa comparação por `<=`. `app/ponto/turnos.py:3077`, `app/ponto/turnos.py:1963`, `app/ponto/turnos.py:1498`, `app/ponto/turnos.py:325`, `app/ponto/turnos.py:308`, `sonda_falhou.py:62`.

O wrapper registra o `rc` do `docker run` e encaminha a saída filtrada ao terminal. A linha da trilha, por si só, não distingue falha de inicialização de exceção no anexo. A árvore efetivamente montada e a causa da saída em PROD são [nao verificado]. `bin/sonda_leitura.sh:232`, `bin/sonda_leitura.sh:235`, `bin/sonda_leitura.sh:241`, `bin/sonda_leitura.sh:249`.

### SONDA

O JSON mantém as chaves e faixas do anexo. Uma batida observada continua em `batidas`. Quando falta o veredito, ela soma em `nao_julgado_data_turno` e fica fora de `data_turno_diferente`. Falha de leitura de marco soma no `nao_julgado_*` do eixo. Os contadores de conexão, abertura e enumeração contam falhas da etapa, pois o número de batidas pendentes pode ser desconhecido. Os históricos que falham em lote são tentados em lotes menores na mesma fotografia. Validação sintática feita em memória. Execução e contagens em PROD [nao verificado]. `sonda_falhou.py:67`, `sonda_falhou.py:76`, `sonda_falhou.py:176`, `app/ponto/turnos.py:3010`.

```python
import json
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta, timezone as datetime_timezone
from functools import lru_cache, partial
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from escala.servico_jornada import turno_cruza_meia_noite
from ponto import turnos


SCHEMA = "juliani"
FUSO = datetime_timezone(timedelta(hours=-3))
UM_DIA = timedelta(days=1)
COMPETENCIA_EXPORTADA = "2026-09"
TAMANHO_LOTE = 16
CIVIL = "hf_do_dia_civil"
VESPERA = "hf_da_vespera_noturna"
FAIXAS = ("sem_hf", "igual_hf", "hf_0s_a_59s", "hf_1min_a_10min")


def hora(valor):
    if valor is None:
        return None
    if isinstance(valor, str):
        valor = time.fromisoformat(valor)
    if not isinstance(valor, time) or valor.tzinfo is not None:
        raise ValueError("Marco sem hora local valida")
    return valor


def data_do_turno(entrada, vespera, saida=None, cont_max_s=14 * 3600, *, inclui_hf):
    referencia = entrada if entrada is not None else saida
    dia = turnos.data_local(referencia.timestamp)
    if not vespera:
        return dia
    hi, hf = map(hora, vespera)
    if not turno_cruza_meia_noite(hi, hf):
        return dia
    if entrada is None:
        cabe = turnos._cabe_na_jornada_da_vespera(dia, hi, hf, saida, cont_max_s)
        return dia - UM_DIA if cabe else dia
    t = timezone.localtime(entrada.timestamp).time()
    minuto = t.hour * 60 + t.minute
    minuto_hi = hi.hour * 60 + hi.minute
    dentro = t <= hf if inclui_hf else t < hf
    longe = (minuto_hi - minuto) % 1440 > turnos.VESPERA_LONGE_DO_INICIO_MIN
    if dentro and longe:
        if saida is not None and not turnos._cabe_na_jornada_da_vespera(
            dia, hi, hf, saida, cont_max_s
        ):
            return dia
        return dia - UM_DIA
    return dia


def julgar(ids, inclui_hf):
    predicado = partial(data_do_turno, inclui_hf=inclui_hf)
    with patch.object(turnos, "_data_do_turno", predicado):
        return turnos._carregar_dias_das_batidas(ids)


def mapa_de_dias(resultado, cid):
    item = resultado.get(cid) if isinstance(resultado, dict) else None
    if isinstance(item, tuple) and len(item) == 2 and isinstance(item[1], dict):
        return item[1]
    return None


def historicos(ids):
    etapa = "historico_exclusivo"
    try:
        with transaction.atomic():
            base = julgar(ids, False)
            etapa = "historico_inclusivo"
            inclusivo = julgar(ids, True)
            etapa = "savepoint_historico"
    except Exception:
        if len(ids) == 1:
            yield ids[0], None, None, etapa
        else:
            meio = len(ids) // 2
            yield from historicos(ids[:meio])
            yield from historicos(ids[meio:])
        return
    for cid in ids:
        yield cid, mapa_de_dias(base, cid), mapa_de_dias(inclusivo, cid), None


def preparar_bordas(ids, inicio, fim):
    try:
        with transaction.atomic():
            inicio -= UM_DIA
            celulas = celulas_do_periodo(ids, inicio, fim)
            escalas = escalas_do_periodo_por_colab(
                ids, inicio, fim,
                mais=[c.escala_geradora_id for c in celulas.values()],
            )
    except Exception:
        return None

    @lru_cache(maxsize=None)
    def bordas(cid, dia):
        try:
            vinculo = vinculo_do_dia(cid, dia, escalas.get(cid, ()), celulas=celulas)
            if vinculo is None:
                return None, None
            hi, hf, _, _ = vinculo.marcos_do_dia(dia, celulas=celulas)
            return hi, hf
        except Exception:
            return None

    return bordas


def contagem():
    return {"batidas": 0, "data_turno_diferente": 0}


def contagem_competencia():
    return {
        "apuraveis": contagem(),
        CIVIL: {faixa: contagem() for faixa in FAIXAS},
        VESPERA: {faixa: contagem() for faixa in FAIXAS},
    }


def incrementar(contador, chave):
    contador[chave] = contador.get(chave, 0) + 1


def registrar(contador, mudou):
    incrementar(contador, "batidas")
    if mudou is None:
        incrementar(contador, "nao_julgado_data_turno")
    else:
        contador["data_turno_diferente"] += mudou


def faixas_da_batida(local, hf):
    if hf is None:
        return ("sem_hf",)
    marco = datetime.combine(local.date(), hf, tzinfo=FUSO)
    segundos = (local - marco).total_seconds()
    if segundos == 0:
        return ("igual_hf", "hf_0s_a_59s")
    if 0 < segundos < 60:
        return ("hf_0s_a_59s",)
    if 60 <= segundos <= 600:
        return ("hf_1min_a_10min",)
    return ()


def contar_hf(linha, eixo, bordas, cid, local, mudou, falhas):
    motivo = "carga_bordas_" + eixo
    try:
        if bordas is not None:
            motivo = eixo
            dia = local.date() - UM_DIA if eixo == VESPERA else local.date()
            par = bordas(cid, dia)
            if par is not None:
                hi, hf = par
                hf = hora(hf)
                if eixo == VESPERA and not turno_cruza_meia_noite(hora(hi), hf):
                    hf = None
                for faixa in faixas_da_batida(local, hf):
                    registrar(linha[eixo][faixa], mudou)
                return
    except Exception:
        pass
    falhas[motivo] += 1
    incrementar(linha, "nao_julgado_" + eixo)


def contar_lote(marcas, por_empresa, falhas):
    por_colab = defaultdict(list)
    datas = set()
    for cid, empresa, pk, timestamp in marcas:
        try:
            if not isinstance(timestamp, datetime):
                falhas["timestamp"] += 1
                continue
            local = timezone.localtime(timestamp)
        except (TypeError, ValueError, OverflowError):
            falhas["timestamp"] += 1
            continue
        por_colab[cid].append((empresa, pk, local))
        datas.add(local.date())
    if not por_colab:
        return

    ids = list(por_colab)
    bordas = preparar_bordas(ids, min(datas), max(datas))
    for cid, base, inclusivo, erro in historicos(ids):
        for empresa, pk, local in por_colab[cid]:
            linha = por_empresa[empresa][local.strftime("%Y-%m")]
            mudou = None
            if erro is not None:
                falhas[erro] += 1
            elif base is None or inclusivo is None:
                falhas["historico_sem_mapa"] += 1
            elif base.get(pk) is None or inclusivo.get(pk) is None:
                falhas["historico_sem_pk"] += 1
            else:
                mudou = base[pk] != inclusivo[pk]
            registrar(linha["apuraveis"], mudou)
            contar_hf(linha, CIVIL, bordas, cid, local, mudou, falhas)
            contar_hf(linha, VESPERA, bordas, cid, local, mudou, falhas)


def sondar():
    por_empresa = defaultdict(lambda: defaultdict(contagem_competencia))
    falhas = Counter()
    empresas = []
    corrente = datetime.now(FUSO).strftime("%Y-%m")
    etapa = "conexao"
    try:
        if connection.in_atomic_block or not connection.get_autocommit():
            falhas["transacao_externa"] += 1
        elif getattr(connection, "schema_name", None) != SCHEMA:
            falhas["schema"] += 1
        else:
            etapa = "snapshot"
            with timezone.override(FUSO), transaction.atomic():
                # O SET precede o primeiro cursor ORM da transacao.
                with connection.connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                    )
                etapa = "consulta_empresas"
                empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
                universo = turnos.batidas_apuraveis(None)
                ultimo = None
                while True:
                    etapa = "enumeracao_batidas"
                    pagina = universo
                    if ultimo is not None:
                        pagina = pagina.filter(colaborador_id__gt=ultimo)
                    ids = list(
                        pagina.order_by("colaborador_id")
                        .values_list("colaborador_id", flat=True).distinct()[:TAMANHO_LOTE]
                    )
                    if not ids:
                        break
                    marcas = list(
                        universo.filter(colaborador_id__in=ids)
                        .order_by("colaborador_id", "timestamp", "pk")
                        .values_list("colaborador_id", "colaborador__empresa_id", "pk", "timestamp")
                    )
                    etapa = "lote"
                    contar_lote(marcas, por_empresa, falhas)
                    ultimo = ids[-1]
                etapa = "fim_snapshot"
    except Exception:
        falhas[etapa] += 1

    destaques = {
        competencia: {empresa: por_empresa[empresa][competencia] for empresa in empresas}
        for competencia in (COMPETENCIA_EXPORTADA, corrente)
    }
    print(json.dumps({
        "schema": SCHEMA,
        "fuso": "UTC-03:00",
        "competencia_exportada_guardada": COMPETENCIA_EXPORTADA,
        "competencia_corrente": corrente,
        "destaques_por_competencia_e_empresa": destaques,
        "por_empresa_e_competencia": por_empresa,
        **{"nao_julgado_" + motivo: total for motivo, total in falhas.items()},
    }, sort_keys=True))


sondar()
```

## 06/12 05:06 · sessao 5bc5338a067d · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: achado 1 | proximo: medir a incidencia por empresa e competencia com a sonda de leitura | onde: app/ponto/turnos.py:309

## 1. O que muda e quem lê

- **Base 328bc5142 e `main` local usam `t < hf`. O HEAD a17934199 usa `t <= hf`.** A alteração só faz diferença direta quando a hora local da batida que o pareador escolheu como **entrada** é exatamente igual ao `hf` da véspera, incluindo segundos e microssegundos. Com `hf=07:00`, `07:00:00.000000` entra no ramo do HEAD. `07:00:00.000001`, `07:00:17` e `07:03` ficam fora desse ramo nas duas versões. O teste do c6 usa a entrada solta no instante exato. `328bc5142:app/ponto/turnos.py:308`, `main:app/ponto/turnos.py:308`, `app/ponto/turnos.py:306–317`, `app/ponto/tests/test_colabs_em_turno_stored.py:183–190`, `logs/EXPIRACAO-DA-ABERTA-COPIA-ANTIGA/final/laudo_c6.md:4`
- **Entrada solta ou turno aberto.** Se o pareador fornecer as bordas da véspera, elas cruzarem a meia-noite e `(m_hi - m) % 1440 > 90`, a entrada exata em `hf` passa do dia civil `D` para `D−1`. O pareador pode suprimir as bordas da véspera se ela já tiver um turno aberto ou encerrado naquele dia. Cadastro diurno **da véspera**, com `hf > hi`, sai antes da comparação. Bordas iguais contam como travessia de 24 h, mas na igualdade a distância em minutos é zero. Uma entrada de trabalho diurno real também pode cair no ramo se o **cadastro da véspera** for noturno. `app/ponto/turnos.py:62`, `app/ponto/turnos.py:292–317`, `app/ponto/turnos.py:1284–1291`, `app/escala/servico_jornada.py:104–111`, `logs/EXPIRACAO-DA-ABERTA-COPIA-ANTIGA/final/laudo_c6.md:5`
- **Par fechado e saída órfã.** Se a entrada do par cai exatamente em `hf`, a troca para `D−1` ainda exige que a saída caiba no envelope da véspera, ancorado em `hi` e calculado pela duração prevista mais 4 h nesse caso. Uma `S` efetiva sem entrada usa o ramo do envelope que vem antes da comparação alterada. Uma `S` efetiva que fecha um par pode mudar de dia **junto com a entrada**, assim como as demais marcas do turno. O que vale para essa distinção é o papel atribuído pelo pareador, que pode vir da ata. Uma saída real gravada como `E` pode, portanto, virar a entrada solta do caso acima. Há ainda efeitos indiretos possíveis em marcas fora de `hf`, pois o pareador consulta o `data_turno` já atribuído ao julgar marcas seguintes e ao tentar fechar uma aberta. `app/ponto/turnos.py:85–89`, `app/ponto/turnos.py:236–238`, `app/ponto/turnos.py:300–332`, `app/ponto/turnos.py:1070–1087`, `app/ponto/turnos.py:1284–1291`, `app/ponto/turnos.py:1385–1390`, `app/ponto/turnos.py:1498–1509`, `app/ponto/tests/test_colabs_em_turno_stored.py:183–190`
- **Dinheiro e espelho.** `_mk` é o chamador direto. No histórico, `turnos_do_colab` chega a `_carregar_dias_das_batidas` e a `_turnos_do_colab_puro`, que chama `parear_turnos` e recorta por `data_turno`. O espelho web usa esses turnos para o realizado por dia, e o PDF os lê para o resumo. O motor também tem caminho próprio até o mesmo pareador, por `turnos_de_batidas`, e usa o dia retornado ao atribuir o período à jornada. O fechamento chama `motor.calcular_mes` e usa os períodos resultantes na lavra de `DiaPago`. Impacto monetário ou sobre a exportada de 09/2026 [nao verificado]. `app/ponto/turnos.py:320–332`, `app/ponto/turnos.py:1543–1545`, `app/ponto/turnos.py:1874–1878`, `app/ponto/turnos.py:1964–1969`, `app/ponto/turnos.py:3144–3147`, `app/ponto/services/espelho.py:584–590`, `app/ponto/services/espelho.py:648`, `app/relatorios/pdf_espelho.py:251–254`, `app/ponto/motor_calculo_v2.py:975–997`, `app/ponto/motor_calculo_v2.py:2660–2663`, `app/ponto/services/fechamento.py:412–417`, `app/ponto/services/fechamento.py:1360–1367`
- **Presença.** `turno_aberto_de` e `turnos_abertos_de` chegam a `_turno_aberto_puro`, que pareia e consulta a expiração usando o fim previsto do `data_turno` mais 4 h. Para uma entrada solta às `07:00` em escala `19:00–07:00`, a troca da âncora de `D` para `D−1` antecipa a expiração de `D+1 11:00` para `D 11:00`. Leem o lote o dashboard e seu polling, o supervisor, a TV, a tela de turnos abertos, o painel operacional e o situacional. Entre os leitores singulares estão `api_me`, o ping geográfico, a triagem e as verificações de entrada ou saída sem par da API. `app/ponto/turnos.py:1972–2002`, `app/ponto/turnos.py:2245–2260`, `app/ponto/turnos.py:2314–2336`, `app/ponto/turnos.py:2431–2435`, `app/ponto/selecao_periodo.py:43`, `app/core/views.py:122`, `app/core/views.py:366`, `app/core/views.py:770`, `app/core/views.py:1147`, `app/ponto/views.py:391`, `app/core/services/painel_op.py:80`, `app/colaboradores/services/situacional.py:155`, `app/api/views_core.py:299`, `app/api/views_core.py:914`, `app/ponto/services/geofence.py:219`, `app/ponto/services/triagem_batida.py:650`, `app/api/views.py:621–643`

**Critério da sonda.** A competência é o mês civil da batida em UTC−3. A empresa é o `empresa_id` do cadastro do colaborador no snapshot. O JSON traz o `hf` cadastrado para o dia civil e, em contadores próprios, o `hf` da véspera quando suas bordas cruzam meia-noite. A igualdade também entra na faixa `[0, 60 s)`, e a segunda faixa vai de `+60 s` até `+600 s`, inclusive. A diferença de `data_turno` é medida por PK sobre todo o histórico apurável reprocessado com os dois predicados, usando o mesmo mapa que atribui o dia civil a uma marca sem turno reclamante. `app/ponto/models.py:25–27`, `app/colaboradores/models.py:321`, `app/escala/alimentacao.py:240–245`, `app/escala/models.py:1109–1114`, `app/ponto/turnos.py:2976–3008`, `app/ponto/turnos.py:3011–3038`, `app/ponto/turnos.py:3066–3075`

SONDA:
```python
import json
from collections import defaultdict
from datetime import datetime, timedelta, timezone as datetime_timezone
from functools import lru_cache, partial
from itertools import groupby, islice
from operator import itemgetter
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from escala.servico_jornada import turno_cruza_meia_noite
from ponto import turnos


UM_DIA = timedelta(days=1)
FUSO = datetime_timezone(timedelta(hours=-3))
COMPETENCIA_EXPORTADA = "2026-09"


def data_do_turno(entrada, vespera, saida=None, cont_max_s=14 * 3600, *, inclui_hf):
    referencia = entrada if entrada is not None else saida
    dia = turnos.data_local(referencia.timestamp)
    if not vespera or not vespera[0] or not vespera[1]:
        return dia

    hi, hf = vespera
    if not turno_cruza_meia_noite(hi, hf):
        return dia

    if entrada is None:
        if turnos._cabe_na_jornada_da_vespera(dia, hi, hf, saida, cont_max_s):
            return dia - UM_DIA
        return dia

    t = timezone.localtime(entrada.timestamp).time()
    minuto = t.hour * 60 + t.minute
    minuto_hi = hi.hour * 60 + hi.minute
    # Base 328bc5142 e main local: app/ponto/turnos.py:308.
    # HEAD a17934199: app/ponto/turnos.py:309.
    dentro_da_fronteira = t <= hf if inclui_hf else t < hf
    longe_do_inicio = (minuto_hi - minuto) % 1440 > turnos.VESPERA_LONGE_DO_INICIO_MIN
    if dentro_da_fronteira and longe_do_inicio:
        if saida is not None and not turnos._cabe_na_jornada_da_vespera(
            dia, hi, hf, saida, cont_max_s
        ):
            return dia
        return dia - UM_DIA
    return dia


def julgar_historicos(ids, *, inclui_hf):
    # Troca a função só em memória durante a leitura histórica do MAIN.
    # main:app/ponto/turnos.py:3010 e :3076–3086.
    predicado = partial(data_do_turno, inclui_hf=inclui_hf)
    with patch.object(turnos, "_data_do_turno", predicado):
        return turnos._carregar_dias_das_batidas(ids)


def contagem():
    return {"batidas": 0, "data_turno_diferente": 0}


def registrar(contador, mudou):
    contador["batidas"] += 1
    contador["data_turno_diferente"] += mudou


def faixas_vazias():
    return {
        chave: contagem()
        for chave in ("sem_hf", "igual_hf", "hf_0s_a_59s", "hf_1min_a_10min")
    }


def contagem_competencia():
    return {
        "apuraveis": contagem(),
        "hf_do_dia_civil": faixas_vazias(),
        "hf_da_vespera_noturna": faixas_vazias(),
    }


def contar_faixas(faixas, local, hf, mudou):
    if hf is None:
        registrar(faixas["sem_hf"], mudou)
        return
    marco = datetime.combine(local.date(), hf, tzinfo=FUSO)
    segundos = (local - marco).total_seconds()

    if segundos == 0:
        registrar(faixas["igual_hf"], mudou)
    if 0 <= segundos < 60:
        registrar(faixas["hf_0s_a_59s"], mudou)
    elif 60 <= segundos <= 600:
        registrar(faixas["hf_1min_a_10min"], mudou)


def contar_lote(lote, por_empresa):
    ids = [cid for cid, _ in lote]
    inicio = min(timezone.localtime(marcas[0][3]).date() for _, marcas in lote) - UM_DIA
    fim = max(timezone.localtime(marcas[-1][3]).date() for _, marcas in lote)
    celulas = celulas_do_periodo(ids, inicio, fim)
    escalas = escalas_do_periodo_por_colab(
        ids, inicio, fim, mais=[celula.escala_geradora_id for celula in celulas.values()]
    )

    @lru_cache(maxsize=None)
    def bordas(cid, dia):
        vinculo = vinculo_do_dia(cid, dia, escalas.get(cid, ()), celulas=celulas)
        if vinculo is None:
            return None, None
        hi, hf, _, _ = vinculo.marcos_do_dia(dia, celulas=celulas)
        return hi, hf

    base = julgar_historicos(ids, inclui_hf=False)
    head = julgar_historicos(ids, inclui_hf=True)
    for cid, marcas in lote:
        _, dias_base = base[cid]
        _, dias_head = head[cid]
        for _, empresa_id, pk, timestamp in marcas:
            local = timezone.localtime(timestamp)
            dia = local.date()
            competencia = dia.strftime("%Y-%m")
            mudou = dias_base[pk] != dias_head[pk]
            linha = por_empresa[empresa_id][competencia]
            registrar(linha["apuraveis"], mudou)

            _, hf = bordas(cid, dia)
            contar_faixas(linha["hf_do_dia_civil"], local, hf, mudou)

            hi_anterior, hf_anterior = bordas(cid, dia - UM_DIA)
            hf_noturno = (
                hf_anterior if turno_cruza_meia_noite(hi_anterior, hf_anterior) else None
            )
            contar_faixas(linha["hf_da_vespera_noturna"], local, hf_noturno)


def sondar():
    if connection.in_atomic_block or not connection.get_autocommit():
        raise RuntimeError("A sonda exige transação externa própria de leitura.")

    por_empresa = defaultdict(lambda: defaultdict(contagem_competencia))
    # app/chamados/tests/cef_c3_sonda.py:16–25.
    with schema_context("juliani"), timezone.override(FUSO), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        corrente = timezone.localdate().strftime("%Y-%m")
        competencias_em_destaque = (COMPETENCIA_EXPORTADA, corrente)
        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
        marcas = (
            turnos.batidas_apuraveis(None)
            .order_by("colaborador_id", "timestamp", "pk")
            .values_list("colaborador_id", "colaborador__empresa_id", "pk", "timestamp")
            .iterator(chunk_size=2000)
        )
        grupos = ((cid, list(grupo)) for cid, grupo in groupby(marcas, key=itemgetter(0)))
        while lote := list(islice(grupos, 16)):
            contar_lote(lote, por_empresa)

        destaques = {
            competencia: {
                empresa_id: por_empresa[empresa_id][competencia]
                for empresa_id in empresas
            }
            for competencia in competencias_em_destaque
        }

    print(json.dumps({
        "schema": "juliani",
        "fuso": "UTC-03:00",
        "competencia_exportada_guardada": COMPETENCIA_EXPORTADA,
        "competencia_corrente": corrente,
        "destaques_por_competencia_e_empresa": destaques,
        "por_empresa_e_competencia": por_empresa,
    }, sort_keys=True))


sondar()
```

_10873 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
