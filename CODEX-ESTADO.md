# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 13:44** · publicado em **04/12/2026 13:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 13:44 · sessao 8f06d4069e95 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code incorporar ao mesmo commit da f11 e encaminhar à verificação do opus | onde: app/core/tests/test_medida_turno_do_par.py:570  
leis lidas: L-073 app/docs/LEIS.md:100, L-126 app/docs/LEIS.md:147

O diff contém só as três trocas em `LINHAS_REGISTRADAS`, após conferir as expressões na cópia.

- `_pares_marcados` (A1), `812 → 817`. O `zip` tem duas fatias de passo 2. `app/core/tests/test_medida_turno_do_par.py:262`, `app/ponto/turnos.py:817`.
- `dia_do_turno_da_batida` (B1), `2968 → 2972`, para `data_local(batida.timestamp)`. `app/core/tests/test_medida_turno_do_par.py:342`, `app/ponto/turnos.py:2972`.
- `julgar_evento_da_batida` (B1), `3104 → 3108`, para `data_local(anterior.timestamp)`. `app/core/tests/test_medida_turno_do_par.py:343`, `app/ponto/turnos.py:3108`.

**Runner em memória, 4/4, rc 0.** Passaram linhas, números e identidades (9 pareadores e 77 derivações), composição e classificação. `app/core/tests/test_medida_turno_do_par.py:31`, `:114`, `:527`, `:553`, `:570`, `:575`.

**RED e mutante.** O mutante desfaz as três trocas, restaurando `[812]`, `[2968]` e `[3104]`. Esse era o estado executado antes da edição. Só a igualdade das linhas falhou, com a mensagem `linhas mudaram: registrar no MESMO commit` e rc 1. `app/core/tests/test_medida_turno_do_par.py:262`, `:342`, `:343`, `:570`.

## 04/12 13:43 · sessao 1f6f93bf7b5d · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: devolver porta_c1 para corrigir o veto fora da guarda e testar lote com dias | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:338
leis lidas: QUATRO-0412-1310 item (2) `app/docs/PROMPTS.md:3494`, L-113 e DINHEIRO 2 `app/docs/LEIS.md:155-156`, FOLGA-ALCANCA-O-DIA e ESPELHO-VERDADE `app/docs/CORTES.md:660-662`, L-123 e LEI-AKITA `app/docs/LEIS.md:144` e `CLAUDE.md:8-65`.

**1. Bloqueia — a guarda é única na entrada, mas o apply ainda tem um veto autônomo por exportação.** O comando consulta `empresas_com_competencia_guardada` para as empresas visíveis pedidas, antes do censo e sem fallback para a janela corrente. A 09/2026 exportada pela empresa pedida é recusada ali, inclusive com lote vazio. Já uma 11/2026 exportada passa pela entrada, pois não tem linha na guarda, mas um dia elegível que chega ao plano sai em `bang:exportada`, sem ato ou reversão e com `rc=0`. Reproduzi esse caso em memória. O veto por entrega já existia e continua também na revalidação sob trava e na cerca de efeitos. Isso fere a exclusividade pedida para o apply efetivo. `app/ponto/services/fechamento.py:37-51,1688-1700` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:302-346,384-392,510` · `app/chamados/services/foto_e4b.py:145-163`.

**2. Bloqueia — RED certo na entrada, cobertura afrouxada no lote.** Os três testes novos passaram na cópia. Reverti em memória o delta do comando, conferi o blob anterior `8eea22f30` e obtive três falhas pela comparação antiga com `corrente=12/2026`. Nas duas permissões, ela impediu chegar ao censo. Na 09 exportada, ela recusou pelo motivo errado. A bateria selecionada de memória passou **77/77**. A execução no `HEAD~1` Git e a suíte ORM ficam **[nao verificado]**. `app/chamados/tests/test_e4_backfill_guarda_competencia.py:60-77` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:309` no blob anterior.

As nove linhas retiraram o teste de 10/2026, 12/2026 futura e 11/2025, sua asserção de que a porta de escrita não foi chamada e o mutante correspondente. A recusa por janela antiga deixou de ser a regra. O afrouxamento está na cobertura que a substitui: todos os casos novos usam censo vazio. Um mutante que recoloca a recusa por janela **só quando há dia no alvo** passou nos três testes novos e derrubou o apply sintético de novembro com um dia. O selo de `--hoje` para o recorte continua presente. `app/chamados/tests/test_e4b_c4v7_memoria.py:136,441` e remoções do delta nessas regiões · `app/chamados/tests/test_e4_backfill_guarda_competencia.py:42-49` · `app/chamados/tests/test_e4b_c11_memoria.py:41-53`.

**3. Janela e contraexemplos.** A comparação retirada era local a `handle`. A janela ainda alimenta o censo do vigia via `competencias_a_lavrar`, a lavra de HE, a lista do colaborador e a fila de fechamento. Com corte 21 em 04/12, uma futura `01/2027` e a `10/2026` passam na entrada, mas ficam fora do alvo do censo. Em memória, ambas deram `plano=0`, sem ato ou reversão, mesmo com linhas de outras competências. Em 11/11, a 10 não entregue é a anterior e um dia sintético chegou ao executor após a reversão. `app/ponto/services/he_pendente_lavrado.py:328-344` · `app/chamados/services/vigia_fio.py:573-583` · `app/ponto/management/commands/lavrar_he_pendente.py:34-38` · `app/chamados/services/janela_colab.py:40-54` · `app/chamados/services/fila_por_causa.py:375-378` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:319-346,358-407`.

**4. Commit e escopo.** `OBRA:` e `LEI-AKITA:` com `padrao=` no corpo de `d98e352b8` **[nao verificado]**. A cópia não trouxe os metadados Git. O padrão realizado na entrada é *Single Source of Truth / um juiz por pergunta*: o comando delega a decisão ao cadastro existente. Pelo delta anexado, a mudança usa o comando existente, sem porta nova, sem alteração em `ponto/janelas.py` ou no cadastro da 09, e sem `try/except` novo. `CLAUDE.md:57-65` · `app/docs/PLANO-PADROES.md:53-62` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:271-314,427,451` · `app/ponto/services/fechamento.py:37-51`.

Apply dos 42 da comp 11, saída da col407 da retenção, reversão em produção e entrega do DIFF à Pauta DP **[nao verificado]**. O aval registra esses resultados como condição de pronto. `app/docs/PROMPTS.md:3483,3494`.

## 04/12 13:40 · sessao 9544e2cd2482 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: registrar os três endereços no mesmo commit da f11 | onde: app/core/tests/test_medida_turno_do_par.py:570  
leis lidas: L-073 app/docs/LEIS.md:100

**1. A catraca encontrou três linhas deslocadas.** O censo AST manteve as mesmas identidades e os mesmos totais do pai da f11, 9 pareadores e 77 derivações de dia. A asserção falha na igualdade dos números de linha. `app/core/medida_turno_do_par.py:197`, `app/core/medida_turno_do_par.py:426`, `app/core/tests/test_medida_turno_do_par.py:570`.

| Sítio | Linha registrada | Linha medida na f11 |
|---|---|---|
| `_pares_marcados` (A1), `zip` com duas fatias de passo 2 | `812` em `app/core/tests/test_medida_turno_do_par.py:262` | `app/ponto/turnos.py:817` |
| `dia_do_turno_da_batida` (B1), `data_local(batida.timestamp)` | `2968` em `app/core/tests/test_medida_turno_do_par.py:342` | `app/ponto/turnos.py:2972` |
| `julgar_evento_da_batida` (B1), `data_local(anterior.timestamp)` | `3104` em `app/core/tests/test_medida_turno_do_par.py:343` | `app/ponto/turnos.py:3108` |

**2. A falha nasceu na f11 (`be9c228c4`).** No diff contra o pai `f1af41984`, a constante de 26 h acrescenta uma linha e a guarda da pré-marcação acrescenta quatro. Isso desloca o A1 em **+5**. Mais abaixo, a troca do envelope local pela constante elimina uma linha e deixa os dois B1 em **+4**. As três expressões mantêm o mesmo texto e a f11 deixou seus registros nos endereços do pai. `app/ponto/turnos.py:383`, `app/ponto/turnos.py:416`, `app/ponto/turnos.py:1438`, `app/core/tests/test_medida_turno_do_par.py:262`, `app/core/tests/test_medida_turno_do_par.py:342`, `app/core/tests/test_medida_turno_do_par.py:343`.

O censo em memória deu **zero divergências** na `main` local `0a1b59ab1`, na base comum `34be83b7b` e no pai da f11. No diff `main..be9c228c4`, o A1 parte de `812`, o B1 de `dia_do_turno_da_batida` já tinha sido registrado de `3021` para `2968` antes da f11, e o B1 de `julgar_evento_da_batida` entrou na obra e chegou ao pai com `3104` conferido. `main:app/ponto/turnos.py:812`, `main:app/ponto/turnos.py:3021`, `f1af41984:app/ponto/turnos.py:2968`, `f1af41984:app/ponto/turnos.py:3104`, `app/core/tests/test_medida_turno_do_par.py:570`.

**3. A cura é registrar `[817]`, `[2972]` e `[3108]` em `LINHAS_REGISTRADAS` no mesmo commit da f11.** O corte congela as ocorrências por igualdade e exige expressamente o registro no mesmo commit. A pré-marcação aplica o teto por instante, conforme a L-073. Pelo runner em memória do próprio arquivo, a cópia reproduziu a única falha em 35 testes. Com só os três endereços corrigidos em memória, passaram as quatro verificações de linhas, números e identidades, composição e classificação. `app/core/tests/test_medida_turno_do_par.py:28`, `app/core/tests/test_medida_turno_do_par.py:31`, `app/core/tests/test_medida_turno_do_par.py:527`, `app/core/tests/test_medida_turno_do_par.py:553`, `app/core/tests/test_medida_turno_do_par.py:570`, `app/core/tests/test_medida_turno_do_par.py:575`, `app/ponto/turnos.py:407`, `app/ponto/turnos.py:417`, `app/docs/LEIS.md:100`.

## 04/12 13:32 · sessao a6f6f01f2f11 · B3-NAO-SEI-TRIAGEM · leitura · origem=Code

RESUMO: achado | proximo: opus alinhar o contador da trilha vazia e isolar as voltas faltantes por obra | onde: bin/disjuntor.py:1425
leis lidas: P13 e Codex v2 #8/#9 (bin/disjuntor.py:1407), juiz unico (CLAUDE.md:14 e CLAUDE.md:35), escritor unico (CLAUDE.md:26 e app/docs/LEIS.md:65), RED e escopo literal (CLAUDE.md:22 e CLAUDE.md:31), petrea (CLAUDE.md:243), QUATRO-B-0412-1335 e desempate QUATRO-C-0412-1340 (/home/ronald/saas-hasner/app/docs/PROMPTS.md:3497–3498).

1. **Todos os `None` de `_triagens` hoje.**
   - **Trilha inteira, arquivo ausente:** `FileNotFoundError` devolve `None` se `n0 != 0` ou houver alguma volta gravada em `b3[obra].codex`. Só devolve `{}` se `n0 == 0` e não houver volta gravada. `bin/disjuntor.py:1411–1419`
   - **Trilha inteira, arquivo ilegível:** outra exceção ao abrir, ler ou decodificar UTF-8. **Escrita cortada:** conteúdo não vazio sem `\n` final. **Encolhimento:** quantidade de linhas completas menor que `n0`. `bin/disjuntor.py:1415–1426`
   - **Trilha inteira, linha malformada:** quantidade de campos TAB diferente de quatro, obra ou volta vazia, ou veredito fora de `procedente|descartado`. O primeiro campo não é validado como data. Cabeçalho em texto e linha em branco caem nessa guarda. `bin/disjuntor.py:148`, `bin/disjuntor.py:1427–1432`
   - **Por obra no aval, global hoje:** depois de ler e validar a trilha, basta faltar um par `(obra, volta)` gravado para devolver `None`. A guarda testa presença da volta. Uma linha `descartado` para o mesmo par satisfaz a presença. `bin/disjuntor.py:1414`, `bin/disjuntor.py:1432–1441`

2. **Chamadores e contrato.**
   - **`_triagem_sob_trava`**, de `--triagem`: `None` devolve rc 4 antes do append e do incremento. Uma trilha legível permite verificar idempotência pelo último veredito. `bin/disjuntor.py:1386–1398`, `bin/disjuntor.py:3855–3858`
   - **`decide_b3`**, inclusive na segunda transação quando há prova de solta: `None` registra `FALHA` e motivo global, conserva a lista Codex gravada e impede tanto a solta por aprovação como a liberação por `DESENHO`. Continua registrando reprovações finais e avaliando disparos. `bin/disjuntor.py:1524–1529`, `bin/disjuntor.py:1542–1593`, `bin/disjuntor.py:1612–1637`, `bin/disjuntor.py:1655–1673`
   - **`_rearma_sob`**, de `--rearma-b3`: `None` registra `FALHA` e retorna `False` antes de mexer na entrada. A CLI devolve rc 1. `bin/disjuntor.py:1863–1885`, `bin/disjuntor.py:1901–1905`, `bin/disjuntor.py:3877–3880`
   - **Leitores indiretos:** `julga_b3` entrega o motivo global a `estado_b3`, à leitura em lote `estados_b3` e ao Stop. Hoje `PARADA` tem prioridade sobre o `NAO_SEI` global. A porta de mão única recusa com rc 3 ou 4, respectivamente. O Stop avisa com `*` no caso global. O PreToolUse varre sem vetar o verificador ou a volta Codex por esse resultado. No commit, exige o recibo da gravação da reprovação. `bin/disjuntor.py:1750–1803`, `bin/disjuntor.py:2102–2109`, `bin/disjuntor.py:2139–2151`, `bin/disjuntor.py:3295–3329`, `bin/hook_stop_fila1.py:1625–1632`
   - **Contrato sugerido:** manter `None` para as falhas da trilha inteira e devolver `(out, nao_sei_obras)` quando a trilha passar nas guardas globais. Carregar o motivo por obra até o mesmo `estado_b3`, também na leitura em lote, e até o Stop. Para a obra marcada, o juiz dá `NAO_SEI` local, conserva o disparo gravado e bloqueia recálculo da lista Codex, solta, liberação, rearme e triagem. As demais usam `out`. A precedência atual de `PARADA` sobre o erro **global** continua. `bin/disjuntor.py:1387–1397`, `bin/disjuntor.py:1433–1436`, `bin/disjuntor.py:1570–1633`, `bin/disjuntor.py:1750–1803`, `bin/disjuntor.py:1867–1882`
   - **Selos:** `test_hook_stop_borda.sh` substitui `_triagens` diretamente por um `dict` e precisa acompanhar o contrato. `test_disjuntor.sh` lê o efeito pela porta e tem mutantes textuais nas guardas de ausência, encolhimento, malformação, quebra final, volta faltante e propagação do `NAO_SEI`. O selo do painel lê `disjuntor.log`. `bin/tests/test_hook_stop_borda.sh:244–266`, `bin/tests/test_disjuntor.sh:1552–1596`, `bin/tests/test_disjuntor.sh:1620–1630`, `bin/tests/test_disjuntor.sh:1796–1803`, `bin/tests/test_disjuntor.sh:1954–1969`

3. **Nascimento vazio e contador.** `est['b3_triagem_linhas']` fica na raiz do JSON, ao lado de `est['b3']`. `_triagens` registra o número de linhas lidas e `--triagem` incrementa o mesmo campo no append. Com 0 bytes e `n0=40`, a guarda global cai em `0 < 40`. Com `n0=0` e o leitor atual, ainda cai no `None` das voltas faltantes. `bin/disjuntor.py:1392–1397`, `bin/disjuntor.py:1411–1436`, `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`
   - No reinício autorizado, criar a trilha de 0 bytes quando ausente e, sob a trava do estado, alinhar **só** o contador global a 0 após confirmar a criação e o tamanho. Preservar `est['b3']` integralmente. A guarda `linhas < n0` continua operando depois do alinhamento. A criação vazia e o alinhamento são atos desse reinício, sem rebaixamento automático do contador pelo leitor. A limpeza fica registrada no RELATO, e as linhas da trilha seguem pelo escritor `--triagem`. `bin/disjuntor.py:147`, `bin/disjuntor.py:356–405`, `bin/disjuntor.py:1392–1397`, `bin/disjuntor.py:1424–1436`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3496–3498`

4. **Estado vivo e as sete antigas.** O estado lido foi `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json`, resolvido pelo caminho `logs/sessao/disjuntor_estado.json` sob a raiz da casa. O JSON tem uma linha e registra `n0=40`. `logs/codex/triagem.log` estava ausente na leitura. Portanto, nenhuma das nove voltas abaixo tem linha disponível na trilha viva. `bin/disjuntor.py:132–147`, `bin/disjuntor.py:204–205`, `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`, `app/docs/RELATO.md:5–9`
   - Uma volta cada em `A-TELA-DO-DIA-LE-UM-JUIZ`, `F1C4-3-EMISSORES`, `FRAC5-TEXTO`, `REVERTER-DIA-SEM-RECALCULO` e `SIMPLIFICA-2211-1040`. Duas cada em `NOTURNO-NAO-APURADO` e `PAUTA-SEM-TURNO-PREFIXO-RESERVADO`. As sete têm `disparado=false` e ficam bloqueadas pelo `NAO_SEI` das voltas faltantes. `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`, `bin/disjuntor.py:1575–1589`, `bin/disjuntor.py:1799–1803`
   - `RAMO2-HERANCA-VAO` tem `codex=[]`. `SUITE-POR-IMPACTO` tem `codex` ausente. As duas têm `disparado=true` e uma reprovação final cada. A falha global atinge a leitura e impede a avaliação de liberação, mas a porta de mão única já responde `PARADA`, rc 3. Com o isolamento, nenhuma das duas tem volta Codex faltante. O disparo continua valendo até uma liberação pelas regras existentes. `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`, `/home/ronald/saas-hasner/logs/sessao/disjuntor.log:3027–3028`, `/home/ronald/saas-hasner/logs/sessao/disjuntor.log:3088–3089`, `bin/disjuntor.py:1592–1637`, `bin/disjuntor.py:1799–1803`
   - `E4B-SCA-25-COBRANCA-INDEVIDA` não tem entrada `b3`. Na simulação, cai no erro global da trilha hoje. Com trilha vazia alinhada e as voltas faltantes restritas às sete, a porta do B3 fica livre para E4B. O RELATO registra a recusa rc 4 da cópia main+E4B. `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`, `/home/ronald/saas-hasner/app/docs/RELATO.md:18910`, `/home/ronald/saas-hasner/app/docs/RELATO.md:18914`, `bin/disjuntor.py:1799–1803`

5. **Simulação `--merge-obra`.** Com uma mensagem regular legível por obra, contendo uma linha `OBRA: <id>`, o comando é `HOOK_STOP_RAIZ="$RAIZ_DO_ESTADO" python3 -B bin/disjuntor.py --merge-obra "$MSG"`. Foi conferido em memória com o estado vivo e `merge_obra`, sem gravar arquivos. O depois foi projetado obra a obra com trilha de 0 bytes e contador 0. A CLI usa `merge_obra`, mas sua execução normal pode gravar estado e avisos. `bin/tests/test_disjuntor.sh:42–51`, `bin/disjuntor.py:356–405`, `bin/disjuntor.py:1655–1661`, `bin/disjuntor.py:3865–3876`

   | Obra | Antes, no estado lido | Depois, na projeção |
   |---|---|---|
   | `RAMO2-HERANCA-VAO` | rc 3, `DISJUNTOR B3 RAMO2-HERANCA-VAO: … obra PARADA` | rc 3, mesma mensagem. `bin/disjuntor.py:1799–1800`, `bin/disjuntor.py:2105–2107`, `bin/disjuntor.py:2284–2290` |
   | `SUITE-POR-IMPACTO` | rc 3, `DISJUNTOR B3 SUITE-POR-IMPACTO: … obra PARADA` | rc 3, mesma mensagem. `bin/disjuntor.py:1799–1800`, `bin/disjuntor.py:2105–2107`, `bin/disjuntor.py:2284–2290` |
   | `E4B-SCA-25-COBRANCA-INDEVIDA` | rc 4, `DISJUNTOR B3-NAO-SEI E4B-SCA-25-COBRANCA-INDEVIDA: …` | rc 0, `B3-MERGE livre: E4B-SCA-25-COBRANCA-INDEVIDA`. `bin/disjuntor.py:1811–1814`, `bin/disjuntor.py:2105–2109`, `bin/disjuntor.py:2151` |
   | Cada uma das sete do item 4 | rc 4, `DISJUNTOR B3-NAO-SEI <obra>: …`, causa global | rc 4, mesmo prefixo, causa daquela obra. `bin/disjuntor.py:1433–1434`, `bin/disjuntor.py:1811–1814`, `bin/disjuntor.py:2105–2109` |

   O `4 → 0` foi observado na projeção para E4B. RAMO2 e SUITE já saem com rc 3 no estado lido. Exigir `4 → 0` ou mesmo `4 → 3` para elas nessa mesma fotografia conflita com o juiz atual. No merge real, o hook passa `--arvore "$ARVORE"` e o diff pode tomar a saída `B3-MERGE mao dupla` antes do juiz, como registrado para SUITE. O rc 0 dessa saída não serve de prova do isolamento. `bin/disjuntor.py:1799–1803`, `bin/disjuntor.py:2085–2109`, `bin/mao_unica.py:261–277`, `bin/commit_msg.sh:39–41`, `/home/ronald/saas-hasner/app/docs/RELATO.md:18978`

6. **Casos RED para `bin/tests/test_disjuntor.sh`.**
   - **(a)** Trilha válida e `len >= n0`. A tem volta gravada faltante, B não tem volta gravada e C tem volta gravada presente. Esperar merge A rc 4, B/C rc 0 se livres. Conferir que a lista gravada de A permanece, que A não rearma nem aceita append e que B pode receber triagem legítima pelo sidecar. Usar uma volta de mesmo ID em B para provar que a chave inclui a obra. `bin/disjuntor.py:1376–1397`, `bin/disjuntor.py:1414–1436`, `bin/disjuntor.py:1570–1573`, `bin/disjuntor.py:1866–1882`, `bin/tests/test_disjuntor.sh:1580–1596`
   - **(b)** Com arquivo de 0 bytes e `n0>0`, esperar `None` global, recusa nas obras livres e contador intacto. Após o alinhamento autorizado a 0, a mesma trilha vazia deixa só as obras com volta faltante em `NAO_SEI`. Comparar `b3` antes e depois do alinhamento. Após a primeira triagem legítima de obra legível, conferir `n0=1` e que nova perda dessa linha volta a fechar a trilha globalmente. `bin/disjuntor.py:1392–1397`, `bin/disjuntor.py:1424–1436`, `bin/tests/test_disjuntor.sh:1503–1514`
   - **(c)** Com `len >= n0`, incluir uma linha malformada terminada em `\n`, inclusive a variante `# aviso`. Esperar `None` global, recusa também para a obra alheia e nenhum avanço do contador. **(d)** Após um `procedente`, deixar o `descartado` seguinte sem `\n`. Esperar `None` global e recusa de append, sem colar na escrita cortada nem aproveitar o `procedente` anterior. `bin/disjuntor.py:1387–1397`, `bin/disjuntor.py:1422–1436`, `bin/tests/test_disjuntor.sh:1489–1525`
   - **Contraexemplos:** arquivo realmente ausente com `n0=0` e volta herdada continua global. JSON ilegível continua rc 4. Linha `descartado` legível para o mesmo par satisfaz presença e altera a contagem pela regra do último veredito. Merge com uma obra livre e uma obra em `NAO_SEI` local recusa o conjunto em mão única. `bin/disjuntor.py:1414–1441`, `bin/disjuntor.py:1755–1765`, `bin/disjuntor.py:2102–2109`, `bin/disjuntor.py:2139–2151`, `bin/tests/test_disjuntor.sh:1552–1561`, `bin/tests/test_disjuntor.sh:1580–1596`

7. **Leis e cortes aplicáveis.**
   - **P13 e Codex v2 #8/#9:** ausência de fonte já conhecida, truncamento, corrupção e encolhimento continuam falhas da trilha inteira. O aval restringe por obra a falta identificável depois de uma leitura válida. `bin/disjuntor.py:1405–1436`, `bin/tests/test_disjuntor.sh:1476–1525`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3496–3498`
   - **Juiz único:** `decide_b3` faz a decisão e `estado_b3` responde por obra, inclusive na leitura em lote do merge. O corte retém o bloqueio na porta do merge e a classificação de mão única ou dupla pelo juiz existente. `CLAUDE.md:14–16`, `CLAUDE.md:35–36`, `app/docs/CORTES.md:637`, `bin/disjuntor.py:1447–1455`, `bin/disjuntor.py:1750–1803`, `bin/disjuntor.py:2064–2109`
   - **Escritor único e petrea:** `--triagem` é o escritor das linhas, com lastro da resposta e a mesma trava do estado. `bin/disjuntor.py` e os selos que o nomeiam estão na lista fechada do opus. `app/docs/LEIS.md:65`, `bin/disjuntor.py:1353–1356`, `bin/disjuntor.py:1376–1400`, `CLAUDE.md:243–249`, `bin/codex_pergunta.sh:278–285`
   - **Escopo e ordem:** o 1335 contém o literal solicitado. O desempate 1340 registra que, para o item (1), vale o 1330, com a mesma regra de triagem e execução antes da ARMA-NA-PORTA. O aviso da limpeza de 04/12 08:06–08:10 já consta do RELATO vivo. `CLAUDE.md:31–32`, `app/docs/PROMPTS.md:3476`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3496–3498`, `/home/ronald/saas-hasner/app/docs/RELATO.md:19616–19617`

## 04/12 13:30 · sessao fa8d4fc5c8a0 · RESOLVER-F1 · construtor · origem=Code

RESUMO: verde 5 | proximo: Code roda a suite na pista e opus verifica | onde: app/ponto/tests/test_resolver_f1a_grade.py:149

A grade e o drawer exibem a validação de horário por pergunta e instância. A oferta lê TT11, C6, C19 e a testemunha de aplicação. Pergunta muda mostra a espera sem ato avulso. C20 mostra o impedimento e retira o dia do Resolver e da seleção em lote. A resposta isolada segue no fio pelo C3. `app/colaboradores/services/calendario.py:107`, `app/templates/colaboradores/partials/_calendario_grade.html:139`, `app/ponto/tests/test_resolver_f1a_grade.py:228`

O formulário envia `colab`, `data`, `acao_f1a` e `alvo_f1a` à porta da c1. O ensaio confirmou a gravação de E08:12 e o fecho da pergunta selecionada pelo escritor existente. Com o DOM simulado, a volta preservou filtros, drawer, âncora e rolagem. `app/templates/ponto/partials/_veredito_dia.html:15`, `app/ponto/views.py:3559`, `app/ponto/tests/test_resolver_f1a_grade.py:181`, `app/templates/core/_posicao_volta.html:54`

**RED-CERTO.** Na base `93cc1068d`, G1–G5 deram cinco falhas de asserção e zero erros. Com a cura, os cinco passaram no ensaio local com persistência em memória e templates adaptados para Jinja. Outros 39 controles sem banco passaram. `app/ponto/tests/test_resolver_f1a_grade.py:149`, `app/ponto/tests/test_resolver_f1a.py:260`

| Mutante em memória | Asserção que matou |
|---|---|
| Retirar a ligação da grade com as autoridades da oferta. `app/colaboradores/services/calendario.py:930` | G1–G5 falharam por ausência da ação, da espera, do aviso C20, do POST e da oferta esperada pelo juiz. Cinco falhas, zero erros. `app/ponto/tests/test_resolver_f1a_grade.py:149` |
| Renderizar formulário para qualquer pergunta exibida. `app/templates/ponto/partials/_veredito_dia.html:14` | G2 encontrou um formulário na pergunta muda. Uma falha, zero erros. `app/ponto/tests/test_resolver_f1a_grade.py:158` |
| Remover o campo `alvo_f1a`. `app/templates/ponto/partials/_veredito_dia.html:20` | G4 recebeu alvo vazio no POST. Uma falha, zero erros. `app/ponto/tests/test_resolver_f1a_grade.py:181` |

Mensagem de commit preparada, sem commit. `app/msg_commit.c2:1` O wrapper aceitou o recorte em `--seco`, rc 0. `bin/suite.sh:330` Renderização pelo Django, navegador real, certificação oficial e smokes de col992 e col719 [nao verificado].

## 04/12 13:28 · sessao b78e503f846e · GRADE-FONTE-EM-DADOS · leitura · origem=Code

RESUMO: achado | proximo: migrar a fonte e ligar o inventario ao mesmo leitor pelo gatilho informado | onde: app/docs/PROMPTS.md:3495
leis lidas: L-001, L-002, L-003, L-004, L-007, L-099, L-105, L-106, L-108, L-116, L-123 (app/docs/LEIS.md:59, :60, :61, :62, :65, :122, :131, :132, :134, :152, :144)

### 1. Quem escreve hoje

| Tabela | Escritor e rito |
|---|---|
| ESPINHA-E | Sessão/Code edita as linhas à mão no marco. O retrato v0 documenta 25 atualizações de estado e a reescrita do cabeçalho. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:35`, `app/docs/RELATO.md:19021` |
| 20/20 | Mesmo rito. O RELATO registra a inclusão de `CADEIA-DO-CONTRATO-20` nessa tabela. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:117`, `app/docs/RELATO.md:4299` |
| LATERAL-ESTRUTURA | Mesmo rito. O RELATO registra a linha nova de RAIA-INTERVALO, o portão e a regeneração do cabeçalho. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:138`, `app/docs/RELATO.md:4332` |
| INSTRUMENTO | Mesmo rito. O RELATO registra a inclusão de `ORACULO-E6-43-DEFEITOS`. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:301`, `app/docs/GRADE-MESTRA.md:303`, `app/docs/RELATO.md:4874` |
| UI | Mesmo rito documental. Autor e comando da última alteração [nao verificado]. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:486` |
| CEREJA | Mesmo rito documental. Autor e comando da última alteração [nao verificado]. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:533` |
| `?` | Mesmo rito documental. As cinco linhas mantêm o motivo da classificação pendente. Autor e comando da última alteração [nao verificado]. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:537`, `app/docs/GRADE-MESTRA.md:539`, `app/docs/GRADE-MESTRA.md:541` |

- A carga inicial veio de leitura Codex do BACKLOG, conferida por amostra pelo Code. A segunda passada abasteceu os complementos e as obsoletas. A sessão também registrou a lista do RESCALDO a partir de censo e acrescentou os ponteiros de Ausência. `app/docs/GRADE-MESTRA.md:4`, `app/docs/GRADE-MESTRA.md:6`, `app/docs/BACKLOG.md:2545`, `app/docs/RELATO.md:8067`, `app/docs/RELATO.md:1727`
- `placar_grade.py --cabecalho` reescreve o bloco de contagem. `relato.sh:112` chama `--placar` para escrever o PLACAR temporário, depois raspa e publica os dois Markdown no `hasner-relato`. `pos_push.sh` regenera e commita o topo de `TICKETS.md`, a exceção nominal da L-106. `bin/placar_grade.py:198`, `bin/relato.sh:112`, `bin/relato.sh:125`, `bin/relato.sh:138`, `bin/relato.sh:156`, `bin/pos_push.sh:18`, `bin/pos_push.sh:29`, `app/docs/LEIS.md:132`

### 2. Quem lê hoje

| Leitor | O que extrai |
|---|---|
| `placar_grade.py --placar` | Lê as obras e os complementos de 10 colunas. Produz contagem por balde e estado, LEDs e percentuais da grade, dependências/travas, recusas, cobertura de `resolve` e ranking de `fecha BO` com portão. A métrica ESTRUTURA sem obra vem do quadro de GRADE-RESOLVE. A regra da vaga vazia consulta o ranking pelo portão livre. `bin/placar_grade.py:69`, `bin/placar_grade.py:135`, `bin/placar_grade.py:244`, `bin/placar_grade.py:256`, `bin/placar_grade.py:267`, `app/docs/GRADE-MESTRA.md:8` |
| `--cabecalho` e `--conferir` | Ambos usam o mesmo leitor. O primeiro deriva obras e faltantes por balde, estados, recusas, `fecha BO` e `resolve` preenchido. O segundo compara o bloco marcado com a derivação e retorna 1 por recusa ou divergência. `bin/placar_grade.py:173`, `bin/placar_grade.py:198`, `bin/placar_grade.py:215` |
| `relato.sh` e `raspar_publico.py` | O primeiro aciona a leitura do placar. O segundo lê e raspa o texto integral da apresentação para publicação. `bin/relato.sh:112`, `bin/relato.sh:125`, `bin/relato.sh:138`, `bin/raspar_publico.py:23` |
| Inventário e censos | O v0 extraiu estado, rito, dependências e tamanho da ESPINHA-E para o retrato MD/JSON. O censo X2 leu as nascentes da Grade. Para o gerador em voo, o contrato registrado combina etiquetas, última suíte e DIFF DP, e o anexo demonstra recusas da Grade exercitadas por `--check` e em cenário de deploy novo. A chamada exata e todos os campos consumidos pelo gerador em voo [nao verificado]. `app/docs/RELATO.md:19013`, `app/docs/RELATO.md:19021`, `app/docs/RELATO.md:16799`, `app/docs/BACKLOG.md:2313`, `bin/tests/test_inventario_gerador.sh:807` (anexo c11) |
| `hook_stop_fila1.py` e handoff | A fila vem do `BACKLOG.md`, pelo marcador da ordem viva e pelo estado das obras. O Stop também consulta o `PAREI` do RELATO. O handoff usa o leitor do hook, o RELATO, PROMPTS e o R6 de `app/core/placar_estrutural.py`. Os hooks de compactação geram e exibem o handoff. `bin/hook_stop_fila1.py:31`, `bin/hook_stop_fila1.py:368`, `bin/hook_stop_fila1.py:521`, `bin/hook_stop_fila1.py:1651`, `bin/handoff_sessao.sh:58`, `bin/handoff_sessao.sh:101`, `bin/handoff_sessao.sh:161`, `bin/handoff_sessao.sh:214`, `.claude/settings.json:14`, `.claude/settings.json:34` |
| Selos | `test_placar_grade.sh` prova leitura, recusas, mutante de linha apagada, campos de BO, cabeçalho vivo e publicação. O selo `GRADE-RECUSA-LINHA-SEM-DESTRAVA` está registrado para a lista do RESCALDO, com `DESTRAVA` e `MATERIAL` como alvos. O selo do inventário em voo aparece no anexo. `bin/tests/test_placar_grade.sh:2`, `bin/tests/test_placar_grade.sh:207`, `app/docs/BACKLOG.md:3235`, `app/docs/RELATO.md:8077`, `bin/tests/test_inventario_gerador.sh:1224` (anexo c11) |

### 3. Colunas e auxiliares

- **Oito colunas de dado** `id`, `balde`, `entrega`, `resolve`, `depende de`, `grade`, `estado`, `fonte`. **Dez** nas três primeiras tabelas, com `fecha BO` e `portao`. `fecha BO` distingue coluna ausente, `?` e `N (fonte)`, inclusive zero medido. Portão com `lei`, `arquivo congelado` ou `colisao com` exige identificação. A leitura atual de estado é por prefixo nas tabelas de oito e por valor inteiro ou seguido de espaço nas de dez. `app/docs/GRADE-MESTRA.md:8`, `bin/placar_grade.py:38`, `bin/placar_grade.py:54`, `bin/placar_grade.py:96`
- **Auxiliares de obra** usam a mesma base, com `complemento` ou `obsoleta` no lugar de `id`. A obra-mãe está no título do grupo. Medidas na cópia, há 487 complementos de oito colunas, 67 de dez e 141 obsoletas de oito. Os complementos de dez entram nos totais e no ranking de `fecha BO`. As 469 obras são as linhas das sete tabelas `id`. `app/docs/GRADE-MESTRA.md:579`, `app/docs/GRADE-MESTRA.md:733`, `app/docs/GRADE-MESTRA.md:889`, `app/docs/GRADE-MESTRA.md:1611`, `bin/placar_grade.py:69`, `bin/placar_grade.py:267`
- **Esquema proposto**, com a ordem das linhas preservada no array: `tipo`, `id`, `obra_mae`, `balde`, `balde_nota`, `entrega`, `resolve`, `depende_de`, `grade`, `estado`, `estado_nota`, `fonte`, `fecha_bo`, `fecha_bo_fonte`, `portao`. `tipo` vale `obra`, `complemento` ou `obsoleta`. Guardar o texto histórico em `estado_nota` quando o estado auxiliar estiver fora dos seis canônicos. Manter `null`, `?` e zero distintos em `fecha_bo`, a fonte da medição em campo próprio e o texto completo do portão. Cabeçalhos, separadores, rótulos de contagem, LEDs, percentuais e `[+N compl.]` são apresentação derivável dos registros. `app/docs/GRADE-MESTRA.md:6`, `app/docs/GRADE-MESTRA.md:12`, `app/docs/GRADE-MESTRA.md:541`, `app/docs/GRADE-MESTRA.md:1613`, `bin/placar_grade.py:54`, `bin/placar_grade.py:118`, `bin/placar_grade.py:161`
- **Outras seções** cabem em metadados e listas próprias no mesmo JSON. Preservar a perspectiva de 17/11 e o rodapé como registro histórico. Ausência guarda `fatia`, `papel`, `onde esta`, `fonte`. RESCALDO guarda `obra`, `estado`, `destrava`, `dono`, `material`, `proxima acao`, `itens do quadro`. Referenciar IDs onde o vínculo estiver comprovado e conservar o texto dos demais ponteiros. O quadro do RESCALDO contém 53 linhas na cópia, embora seu texto histórico declare 51. `app/docs/GRADE-MESTRA.md:127`, `app/docs/GRADE-MESTRA.md:551`, `app/docs/GRADE-MESTRA.md:565`, `app/docs/GRADE-MESTRA.md:1755`, `app/docs/GRADE-MESTRA.md:1803`, `app/docs/GRADE-MESTRA.md:1807`, `app/docs/GRADE-MESTRA.md:1860`

### 4. Onde fica a fonte e quem escreve

- **Proposta** `app/docs/GRADE-MESTRA.json`, versionado ao lado da apresentação, com um objeto por linha no array de registros e leitura por `json.load`. O precedente é `CORTES.json` → `gerar_cortes.py` → `CORTES.md`. A sessão/Code, que hoje mantém as linhas da Grade, assume como escritora única dos dados no mesmo rito de marco. `placar_grade.py` assume a geração integral do Markdown pela via existente de `--cabecalho` e continua gerando o placar. `relato.sh` usa os dados para pedir o placar e publica as apresentações pela raspagem existente. `--conferir` pode comparar o arquivo gerado com a saída esperada sem interpretar suas tabelas. `app/docs/GRADE-MESTRA.md:5`, `bin/fabricante_alvo.py:207`, `bin/gerar_cortes.py:23`, `bin/gerar_cortes.py:31`, `bin/gerar_cortes.py:97`, `bin/placar_grade.py:198`, `bin/relato.sh:112`, `app/docs/PROMPTS.md:3495`

### 5. Contagem de controle

Matriz recalculada com `placar_grade.ler` na cópia. `--conferir` retornou 0, com 469 lidas, zero recusas e cabeçalho igual ao derivado. A seção 2 do laudo `ver_c11`, o hash Git da cópia e o selo completo nesta leitura [nao verificado]. O selo completo cria arquivos temporários. `bin/placar_grade.py:69`, `bin/placar_grade.py:215`, `app/docs/GRADE-MESTRA.md:13`, `app/docs/GRADE-MESTRA.md:24`, `bin/tests/test_placar_grade.sh:24`, `app/docs/RELATO.md:19002`

| Balde | EM VOO | BRIEF PRONTO | REGISTRADA | INTERROMPIDA | PARADA | NO AR hoje | Total | Fonte |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| ESPINHA-E | 0 | 0 | 42 | 0 | 14 | 21 | 77 | `app/docs/GRADE-MESTRA.md:35` |
| 20/20 | 1 | 0 | 4 | 0 | 0 | 1 | 6 | `app/docs/GRADE-MESTRA.md:117` |
| LATERAL-ESTRUTURA | 3 | 0 | 133 | 3 | 19 | 0 | 158 | `app/docs/GRADE-MESTRA.md:138` |
| INSTRUMENTO | 0 | 0 | 162 | 3 | 14 | 1 | 180 | `app/docs/GRADE-MESTRA.md:301` |
| UI | 0 | 0 | 33 | 0 | 9 | 0 | 42 | `app/docs/GRADE-MESTRA.md:486` |
| CEREJA | 0 | 0 | 1 | 0 | 0 | 0 | 1 | `app/docs/GRADE-MESTRA.md:533` |
| `?` | 0 | 0 | 5 | 0 | 0 | 0 | 5 | `app/docs/GRADE-MESTRA.md:539` |
| **Total** | **4** | **0** | **380** | **6** | **56** | **23** | **469** | `app/docs/GRADE-MESTRA.md:22`, `app/docs/GRADE-MESTRA.md:24` |

Para o antes = depois, conferir também igualdade por ID e campo, contagem de auxiliares e os indicadores atuais de BO e `resolve`. O «depois» [nao verificado]. `app/docs/GRADE-MESTRA.md:26`, `app/docs/GRADE-MESTRA.md:28`, `app/docs/PROMPTS.md:3495`

### 6. Destino da INVENTARIO-GERADOR c11

- Pelo bloqueio de tabela informado no pedido, **incorporar a integração do inventário a esta obra e superar a parte da c11 que reconhece tabelas Markdown**. Preservar a regeneração após pouso, a retenção da saída diante de fonte inválida e as provas correspondentes, exercitando-as sobre o leitor de dados. O anexo c11 altera a heurística de largura e cabeçalho colado e acrescenta três testes. A cópia local tem outra numeração, com a divisão de colunas em `:50` e a leitura de `sem obra` em `:143`. O RELATO registra o commit `a694289ac` e o despacho do verificador, cujo laudo detalhado está [nao verificado]. Se o veredito foi de aprovação, o aval manda pousar o inventário primeiro e registrar a fonte em dados como fatia pós-pouso. `app/docs/BACKLOG.md:2313`, `app/docs/PROMPTS.md:3495`, `app/docs/RELATO.md:18948`, `app/docs/RELATO.md:19002`, `bin/placar_grade.py:50`, `bin/placar_grade.py:143`, `bin/placar_grade.py:140` (anexo c11), `bin/tests/test_inventario_gerador.sh:807` (anexo c11)

### 7. Leis e cortes

- **L-001/L-002/L-003/L-007/L-123** fundamentam a cura na fonte, a autoridade compartilhada, a contagem pelo leitor real, o escritor único e o padrão `projecao reconstruivel`. **L-004** dá força à condição literal do aval. `app/docs/LEIS.md:59`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:61`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:144`, `app/docs/PLANO-PADROES.md:56`, `app/docs/CORTES.md:461`
- **L-105/L-106/L-108/L-116** regem pouso próprio do instrumento, dados e docs no commit do marco, handoff depois do marco e prova medida no RELATO. O corte **DOCS-NO-MARCO** nomeia a exceção de `pos_push`. A lista fechada da classe B inclui `app/docs/*.md`, e o JSON proposto cai na classe A pela regra atual de caminho. `app/docs/LEIS.md:131`, `app/docs/LEIS.md:132`, `app/docs/LEIS.md:134`, `app/docs/LEIS.md:152`, `app/docs/CORTES.md:388`, `app/docs/CORTES.md:389`, `app/docs/CORTES.json:499`, `app/docs/CORTES.md:518`, `bin/selo_proporcao.py:110`
- **GRADE-MESTRA**, **PLACAR-DA-GRADE**, **[nome]-ANDAM-JUNTO**, **GRADE-RESOLVE** com **L-099**, e **RESCALDO-CORTE-1511** fixam, respectivamente, unidade obra, projeções, `fecha BO` e portão, dono ESTRUTURA e lista de paradas. **INVENTARIO-ONLINE** e **GRADE-FONTE-EM-DADOS** fixam regeneração após pouso e os critérios da troca: 469 obras, zero recusas, selo verde, aprovação do verificador e prova no RELATO. `app/docs/PROMPTS.md:2252`, `app/docs/PROMPTS.md:2254`, `app/docs/GRADE-MESTRA.md:8`, `app/docs/PROMPTS.md:2273`, `app/docs/LEIS.md:122`, `app/docs/PROMPTS.md:2371`, `app/docs/PROMPTS.md:3459`, `app/docs/PROMPTS.md:3495`

## 04/12 13:26 · sessao 7efc89e47627 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A porta `--aplicar` passou a consultar o juiz existente da `GUARDA_COMPETENCIA` antes do censo, do plano e da reversão. Nos testes em memória, 11/2026 chegou ao censo, 09/2026 exportada foi recusada mesmo com lote vazio, e 09/2026 sem exportação na empresa selecionada chegou ao censo. [backfill_fio_morto_e4b.py:302](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/management/commands/backfill_fio_morto_e4b.py:302) · [test_e4_backfill_guarda_competencia.py:60](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/tests/test_e4_backfill_guarda_competencia.py:60) [nao verificado]

**RED-CERTO.** Os três testes novos falharam na base pela recusa de janela e passaram com a cura. Passaram também 74 testes de regressão em memória. [r.md:11](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:11) [nao verificado]

- **Mutante da janela corrente.** Restaurou `janela_atual` como critério de recusa. Os três testes falharam pela mensagem `corrente=12/2026`. [r.md:44](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:44) [nao verificado]
- **Mutante do predicado copiado.** Consultou diretamente o cadastro da guarda e as exportações. Preservou as saídas, mas os três testes falharam ao verificar que o juiz teve zero chamadas. [r.md:45](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:45) [nao verificado]

Ajustei a validação de `MM/AAAA` antes da conversão e retirei os testes que exigiam a janela corrente. O módulo ORM parou na importação de `django.contrib`. O commit ficou pendente pela proibição do despacho. A linha `LEI-AKITA` está no relatório. Apply em banco, DIFF da 11 e certificação pelo Code e pelo opus [nao verificado]. [r.md:9](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:9) · [r.md:38](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:38) · [r.md:49](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:49) [nao verificado]

## 04/12 13:25 · sessao 6f43603aee8b · PUSH-0412 · verificador · origem=Code

RESUMO: verde | proximo: citar as quatro leis no corpo de um commit do range e rodar o portão | onde: bin/tests/test_lei_protege_sitio.sh:200
leis lidas: L-085, L-112, L-113, L-129
L-085 | A jornada pertence ao dia de início, inclusive para domingo, feriado, semana e DSR (`app/docs/LEIS.md:117`). | `96dc3ea35` acrescenta o corte inclusivo `ate` às batidas de `turnos_do_colab` (`commits.txt:10`). | RESPEITA (`app/ponto/turnos.py:1870`, `app/ponto/turnos.py:1928`).
L-112 | O admin declara o início e o dia de plantão, inclusive antes da primeira batida. A data derivada é sugestão (`app/docs/LEIS.md:157`). | `5bfb8cb76` troca a comparação de situação por `esta_desligado(colaborador)` dentro de `julgar_vinculo` (`commits.txt:7`). | RESPEITA (`app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/desligamento.py:35`).
L-113 | Exportada recalcula pela via comum fora da guarda, com trilha, TXT anterior intacto e DIFF prévio em ato de frota. A Pauta DP acompanha o ato (`app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`). | `97a6e2e66`, incorporado em `315a4a194`, acrescenta `calcular_devido` em `recalcular_fechamento_mes` (`commits.txt:1`, `commits.txt:2`). | RESPEITA (`app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:659`).
L-129 | O colab-dia pertence ao colaborador enquanto ele deve resposta, mesmo com validação disponível ao admin. A Folha lê o fio único da tarefa (`app/docs/LEIS.md:149`). | `34bdaf567`, na mudança recomposta em `94acd67ca`, amplia quando `porta_da_tarefa` publica `dia_do_turno` (`commits.txt:3`, `commits.txt:5`). | RESPEITA (`app/chamados/services/tarefa_do_dia.py:886`, `app/folha/fora_da_folha.py:83`).

L-085 — “hora depois da meia-noite herda o dia em que o plantao COMECOU” (`app/docs/LEIS.md:117`). O diff acrescenta `timestamp__lte=ate`, usa o mesmo recorte no `Max('timestamp')` e aplica o teto à reapresentada. O pareador ainda atribui o dia por `_data_do_turno` e a janela seleciona por `t.data_turno` (`app/ponto/turnos.py:1871`, `app/ponto/turnos.py:1907`, `app/ponto/turnos.py:1923`, `app/ponto/turnos.py:318`, `app/ponto/turnos.py:2008`).
L-112 — “inclusive antes da primeira batida” (`app/docs/LEIS.md:157`). O diff troca `colaborador.situacao == 'desligado'` por `esta_desligado(colaborador)`, que verifica o mesmo estado. `data_inicio` e `data_ancora` continuam vindo do POST (`app/colaboradores/services/vinculo.py:55`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/desligamento.py:34`).
L-113 — “A L-113 VENCE FORA DA GUARDA” (`app/docs/LEIS.md:156`). O diff acrescenta `and not calcular_devido` ao `elif not grava`. A opção calcula o devido em memória na guardada. Escrita e lavratura de `DiaPago` seguem pelo predicado `grava`, com a guarda e a trilha nesse caminho (`app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:625`, `app/ponto/services/fechamento.py:640`, `app/ponto/services/fechamento.py:659`, `app/ponto/services/fechamento.py:1292`).
L-129 — “dia em que o colab deve resposta a uma pergunta e do colab” (`app/docs/LEIS.md:149`). O novo `or any(... 'resolver_dia' ...)` só acrescenta `dia_do_turno`. A tarefa dá precedência a `colab`, publica `porta_app` e retorna essa porta antes da ação direta do DP. A Folha lê o `fio` publicado (`app/chamados/services/tarefa_do_dia.py:833`, `app/chamados/services/tarefa_do_dia.py:842`, `app/chamados/services/tarefa_do_dia.py:777`, `app/chamados/services/tarefa_do_dia.py:888`, `app/folha/fora_da_folha.py:91`).
Atribuições baseadas nos anexos. Patch individual dos commits e efeitos em produção [nao verificado]. [nao verificado]

## 04/12 13:22 · sessao 43bd42abb9b3 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o reconhecimento de tabelas e selar os contraexemplos de transição | onde: bin/placar_grade.py:52, bin/placar_grade.py:143

**1. Os dois casos do ver_c10 fecharam com selos que mordem.** Reproduzi as três asserções novas em memória, com entrada e saída de arquivos simuladas. Todas falharam na c10 reconstruída pelo delta e passaram na c11. [app/docs/INVENTARIO-GERADOR/r.md:5] [bin/tests/test_inventario_gerador.sh:810] [bin/tests/test_inventario_gerador.sh:827] [bin/tests/test_inventario_gerador.sh:840]

- **Recusa indevida de auxiliar.** A c10 recusou `R1` e o inventário retornou `75`. Na c11, as variantes de 8 e 10 colunas deram 3 obras, 0 recusas e `--check` com `rc 0`, preservando bytes e mtimes nas saídas simuladas. Repor a inspeção de todo dado auxiliar derruba a asserção. [bin/tests/test_inventario_gerador.sh:823] [bin/tests/test_inventario_gerador.sh:824]
- **Perda na transição.** A c10 devolveu 0 obras e 0 recusas no primeiro caso. A c11, após `obsoleta` de 8 ou 10 colunas ou `complemento` de 8, diagnosticou `L6 O2: obra sem cabeçalho`. O inventário retornou `75` e preservou a rodada simulada. Repor o `continue` para auxiliares de esquema conhecido derruba a asserção. [bin/tests/test_inventario_gerador.sh:831] [bin/tests/test_inventario_gerador.sh:836] [bin/tests/test_inventario_gerador.sh:144]

**2. Grade real da cópia.** Rodei `ler` sobre `app/docs/GRADE-MESTRA.md`, a fonte que esse parser lê em `app/docs`. A c10 reconstruída bateu com o blob-base do relato. As duas versões devolveram os mesmos registros, na mesma ordem, com **469 obras, 0 recusas e 67 complementos**. A c11 também saiu `rc 0` em `--conferir`. [app/docs/INVENTARIO-GERADOR/r.md:5] [bin/placar_grade.py:4] [bin/placar_grade.py:83] [bin/placar_grade.py:284]

| Balde | EM VOO | BRIEF PRONTO | REGISTRADA | INTERROMPIDA | PARADA | NO AR hoje | Obras | Recusas | Fonte |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| ESPINHA-E | 0 | 0 | 42 | 0 | 14 | 21 | 77 | 0 | `app/docs/GRADE-MESTRA.md:35` |
| 20/20 | 1 | 0 | 4 | 0 | 0 | 1 | 6 | 0 | `app/docs/GRADE-MESTRA.md:117` |
| LATERAL-ESTRUTURA | 3 | 0 | 133 | 3 | 19 | 0 | 158 | 0 | `app/docs/GRADE-MESTRA.md:138` |
| INSTRUMENTO | 0 | 0 | 162 | 3 | 14 | 1 | 180 | 0 | `app/docs/GRADE-MESTRA.md:301` |
| UI | 0 | 0 | 33 | 0 | 9 | 0 | 42 | 0 | `app/docs/GRADE-MESTRA.md:486` |
| CEREJA | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | `app/docs/GRADE-MESTRA.md:533` |
| ? | 0 | 0 | 5 | 0 | 0 | 0 | 5 | 0 | `app/docs/GRADE-MESTRA.md:539` |
| **Total** | **4** | **0** | **380** | **6** | **56** | **23** | **469** | **0** | `app/docs/GRADE-MESTRA.md:22`, `app/docs/GRADE-MESTRA.md:24` |

**3. A classe segue aberta. Dois bloqueios reproduzidos.**

- **Tabela legítima some pela forma.** Retirei em memória apenas o `|` inicial de cada linha da primeira tabela real, da linha 35 à 113. O renderizador Markdown continuou reconhecendo uma tabela. O parser passou de 469 para **392 obras, 0 recusas e 67 complementos**. Em outra sonda, anexei à grade intacta uma tabela de uma obra com ID novo e sem barras iniciais. A obra sumiu e `--conferir` retornou `0`. A regex exclui essas linhas antes de examinar o cabeçalho. [app/docs/GRADE-MESTRA.md:35] [app/docs/GRADE-MESTRA.md:113] [bin/placar_grade.py:52] [bin/placar_grade.py:108] [bin/placar_grade.py:284] [nao verificado]
- **O corpo da auxiliar pode gerar recusa falsa ou esconder uma obra inválida.** Usei uma `obsoleta` de 8 colunas com separador, pus o cabeçalho canônico como primeira linha de dados, sem separador depois dele, e pus `ARQUIVADA` com grade `+........` e estado `REGISTRADA` na linha 4. O Markdown reconheceu uma única tabela auxiliar. A c10 deu 0 recusas. A c11 recusou `ARQUIVADA` como `obra sem cabeçalho` e, ao anexar o trecho à grade real em memória, o inventário passou de `rc 0` a `75`. Na direção inversa, deixei o cabeçalho canônico colado com seu separador e pus `O2` com grade `inválida` e estado `DESCONHECIDO`. A c11 devolveu **0 obras e 0 recusas** no trecho. A mesma classificação por campos permite os dois erros. [bin/tests/test_inventario_gerador.sh:831] [bin/placar_grade.py:88] [bin/placar_grade.py:143] [bin/gerar_inventario.py:336] [nao verificado]

**4. Os três mutantes declarados morreram por `AssertionError`.**

| Mutante reexecutado | Asserção que falhou |
|---|---|
| Inspecionar toda linha auxiliar | Recusas indevidas de `R1` e `ARQUIVADA`. [app/docs/INVENTARIO-GERADOR/r.md:17] [bin/tests/test_inventario_gerador.sh:823] [bin/tests/test_inventario_gerador.sh:836] |
| Pular auxiliares de esquema conhecido | `O2` sumiu, com 0 obras e 0 recusas. [app/docs/INVENTARIO-GERADOR/r.md:18] [bin/tests/test_inventario_gerador.sh:836] |
| Trocar `and` por `or` na largura declarada | `SO-GRADE` e `SO-ESTADO` entraram indevidamente nas recusas, junto com `O2`. [app/docs/INVENTARIO-GERADOR/r.md:19] [bin/tests/test_inventario_gerador.sh:849] |

**5. Demais leitores.** Na grade real, `--placar` e `--cabecalho` produziram bytes iguais entre c10 e c11, com relógio fixo e escrita em memória. `--conferir` deu `0` em ambas. O inventário leu os mesmos 77 registros atuais de ESPINHA-E. `relato.sh` chama o PLACAR e o inventário. Diante de uma recusa, o PLACAR lista o diagnóstico e o inventário retorna `75`, acionando a retenção dessa rodada no RELATO. Foto oficial de 17/11, publicação integral, logs externos e efeito em produção [nao verificado]. [bin/placar_grade.py:267] [bin/placar_grade.py:284] [bin/placar_grade.py:343] [bin/gerar_inventario.py:336] [bin/gerar_inventario.py:443] [bin/relato.sh:112] [bin/relato.sh:117] [bin/relato.sh:160]

**6. Delta.** Zero `try/except` novos nos dois arquivos. Nenhuma ocorrência adicionada de `fallback`, `por enquanto`, `acerta o caso comum` ou `trocar arriscaria quebrar`. Os dois `try/except` do parser já estavam na c10. Vínculo dos blobs ao commit HEAD e ao pai informado [nao verificado]. [CLAUDE.md:11] [bin/placar_grade.py:208] [bin/placar_grade.py:306] [bin/tests/test_inventario_gerador.sh:810] [nao verificado]

## 04/12 13:21 · sessao c48a55c3fe46 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A cura da volta c15 está na cópia. O selo classifica a cadeia inteira do shell, lê `executable` em `**kwargs` e acusa valores sem resolução. A porta exige sessão própria, `SIGKILL` alcançável no callback vinculado a `threading.Timer` e `.start()` antes da espera. [Classificação do comando](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:195) · [Prova da porta](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:419)

Os **sete testes novos falharam na base** pelos motivos registrados. Na cópia, **23 testes passaram**, incluindo o teste do neto que mantém o pipe aberto. O censo leu **3.683 fontes e registrou zero acusações**. [Comandos e resultados do RED-CERTO](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4) [nao verificado]

| Mutante | Regra removida |
|---|---|
| `MUT_SELO_SEM_SIGKILL` | Exigência de `SIGKILL` em `killpg`. |
| `MUT_SELO_SEM_ORIGEM_TIMER` | Origem comprovada em `threading.Timer`. |
| `MUT_SELO_SEM_START` | Partida do Timer vinculado antes da espera. |
| `MUT_SELO_SEM_SESSAO_PROPRIA` | Exigência de `start_new_session=True`. |
| `MUT_SELO_KILL_INALCANCAVEL` | Interrupção da busca quando um desvio pode impedir o `killpg`. |
| `MUT_SELO_SHELL_SO_PRIMEIRA_PALAVRA` | Análise da cadeia do shell depois da primeira palavra. |
| `MUT_SELO_KWARGS_EXECUTABLE` | Leitura de `**kwargs`, inclusive de mapas sem resolução. |
| `MUT_SELO_SEM_VINCULO_TIMER` | Vínculo com o callback que executa o encerramento. Acrescentei este mutante para testar o vínculo isoladamente. |

Os oito retornaram **rc=1 por falha de assert**. [Mutantes e acusações que desapareceram](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:50)

O controle completo retornou **rc=2** porque `node` estava ausente. Os dois mutantes de execução Node e a suíte inteira ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [Limite da execução local](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:65) [nao verificado]

A restrição de escrita em `.git` deixou o HEAD na base. A mensagem de commit está em [msg_c15.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c15.txt:5), com `LEI-AKITA` na última linha. [nao verificado]

## 04/12 13:16 · sessao 62b4375f2176 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: aval ! para nomear o vao no motor | onde: app/ponto/motor_calculo_v2.py:2607

A f12 parou no passo 0. A MotorBase compara `0 <= _gap_h <= 6` diretamente. O censo encontrou um único sítio executável para esse limite, com borda inclusiva. [motor_calculo_v2.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/motor_calculo_v2.py:2607)

O [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:7) é a única alteração e traz o censo dos sítios e de quem os lê. O RED, os mutantes e as suítes ficam [nao verificado].

## 04/12 13:13 · sessao 9fa220894a94 · RESOLVER-F1 · construtor · origem=Code

Implementei a **F1-a na cópia `0412f05ca`**. O ato avulso aplica a pergunta selecionada e, quando o juiz admite, a outra metade da mesma pausa. A pausa vinculada à célula usa a hora declarada. A testemunha exige batida apurável, e o histórico publica o silêncio da C7 até o fim da competência da decisão. [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/docs/RESOLVER-F1/DOSSIE/r.md:30)

**RED-CERTO local.** Na base, `Ran 15`, 17 falhas de asserção em 13 testes, zero erros, rc 1. Na cópia, `Ran 28`, `OK`, rc 0. Os controles legados C3 e O44 passaram em execução separada. [Resultados](/home/ronald/wt-codex-resolver-f1-124621/app/docs/RESOLVER-F1/DOSSIE/r.md:7) [nao verificado]

Os quatro mutantes principais falharam por asserção:

- Restaurar a varredura da disputa carimbou a irmã pronta em R1. [R1](/home/ronald/wt-codex-resolver-f1-124621/app/ponto/tests/test_resolver_f1a.py:260)
- Restaurar a hora da escala trocou as horas declaradas em R4 e R5. [R4](/home/ronald/wt-codex-resolver-f1-124621/app/ponto/tests/test_resolver_f1a.py:355)
- Usar a marca bruta como lastro devolveu `ja_satisfeita` para uma retratada em R9. [R9](/home/ronald/wt-codex-resolver-f1-124621/app/ponto/tests/test_resolver_f1a.py:490)
- Retirar o silêncio C7 da consulta esvaziou o histórico de R10 antes do corte. [R10](/home/ronald/wt-codex-resolver-f1-124621/app/ponto/tests/test_resolver_f1a.py:508)

A oferta na grade ficou para a próxima volta. `git add` e commit ficaram pendentes pelas restrições do brief. O wrapper dos três labels rodou em `--seco`, rc 0. A suíte oficial, os cinco smokes e o impacto no acervo já materializado e ligado à célula ficam [nao verificado]. [Pendências e texto do commit](/home/ronald/wt-codex-resolver-f1-124621/app/docs/RESOLVER-F1/DOSSIE/r.md:43) [nao verificado]

## 04/12 13:13 · sessao b2e80e2bd45e · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code nomear o expectedFailure no GREEN da suite | onde: app/ponto/tests/test_feriado_um_juiz.py:1091

O **Extrato parcial** agora lê `turnos_abertos` pelo mesmo espelho da tela, no mês civil selecionado. O espelho usa o total gravado quando a janela coincide com a competência e o total do juiz nas demais janelas. O RED rodado antes da cura devolveu `1` nos dois cenários em que o espelho publicava `0` e `3`. Depois da cura, os dois passaram. [View do Extrato](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/views.py:563) · [Regra do espelho](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/espelho.py:1332) · [Asserção do RED](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/tests/test_razao_sobra_extrato_sem_banco.py:47)

**Mutantes.** Sete substituições isoladas em memória produziram 13 `AssertionError`. [Laudo com os blocos literais e as respectivas asserções](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:11)

| Mutante | Substituição |
|---|---|
| c8 · publicador do calendário | Apagar a chamada `_publicar_abertos_apurados(resumo, resultado, periodos, sobras_por_data, turnos, inicio, fim_apurado)`. [Espelho](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/espelho.py:411) | [nao verificado]
| c8 · zero gravado | Trocar `abertos_gravados = _turnos_abertos_gravados(colaborador, *_comp)` por `abertos_gravados = None`. [Ramo `somente_abertos`](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/cartao_pela_celula.py:322) |
| c9 · API → mês | Trocar `_esp = _espelho_do_mes(colab, mes, ano, agora)` por `_esp = {}`. [Endpoint](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:1366) |
| c9 · mês → espelho | Trocar `return espelho_do_colab(colab, agora.date(), apur_ini, apur_fim, ano=ano, agora=agora)` por `return {}`. [Porta do mês](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:1334) |
| c9 · montador → publicador | Trocar a atribuição com `_publicar_abertos_apurados(...)` por `entradas_abertas_por_data = {}`. [Montador](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/espelho.py:647) | [nao verificado]
| c9 · publicador → juiz | Trocar a atribuição com `dia_aberto_descontada_a_sobra(...)` por `abertos = ()`. [Publicador](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/espelho.py:385) | [nao verificado]
| c13 · contagem própria | Substituir o bloco de leitura do espelho por `from ponto.selecao_periodo import montar_periodos_de`, `periodos, _ = montar_periodos_de(batidas, None)` e `turnos_abertos = sum(1 for entrada, saida in periodos if saida is None)`. [Extrato](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/views.py:563) |

**GREEN.** `test_RED_c7_borda_20_21_com_troca_6x1_para_12x36` é o `@expectedFailure` preexistente de `FERIADO-L097-MOTOR`. Na execução isolada com dublês de Django, ele chegou à asserção de rubricas: a competência 12 retornou `{}` nos dois cenários. A identidade do `x` no recibo histórico `GREEN_c11` segue **[nao verificado]**. No recorte local, 39 testes passaram e dois testes de HTML pararam por falta de `django.template`. A certificação da suite fica com o Code e o opus. [Caso nomeado](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_feriado_um_juiz.py:1090) · [Asserção das rubricas](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_feriado_um_juiz.py:1106) · [Resultado local](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:44) [nao verificado]

O `r.md` contém o censo **Quem mais lê**, com arquivo e linha para cada caminho encontrado. A mensagem de commit foi gravada em `app/msg_commit.c13`, conforme a alternativa prevista para o sandbox. [Censo](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:50) · [Mensagem de commit](/home/ronald/wt-codex-razao-da-sobra-181451/app/msg_commit.c13:1)

leis lidas: LEI-AKITA 2, DESENHO-RAZAO-0412-0850, L-095 e PLACAR-DA-S3. [Referências no laudo](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:5)

## 04/12 13:07 · sessao d24840ee2710 · ACORDA-NA-PORTA · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: opus fechar o contrato de prontidão da volta e liberar mutantes no ENCADEIA | onde: bin/codex_pergunta.sh:282

leis lidas: ACORDA-NO-CRON-0312-1605 (`logs/AVAIS-0303/acorda_no_cron_0312_1605.txt:1`), ACORDA-ARMA-0412-1140 (`app/docs/PROMPTS.md:3489`), CLÁUSULA PÉTREA (`CLAUDE.md:243–252`). Aval da F1 conferido em `app/docs/PROMPTS.md:3493`.

### 1. Porta e cláusula pétrea

A porta comum é **`bin/codex_pergunta.sh --construtor <wt>`**, com `CODEX_PAPEL=construtor`. O `lanca.sh` de cada volta chama o wrapper e publica `r.rc`. O wrapper valida a worktree e dá `GO` ao titular da lease, que sobe o executor Codex. `logs/SUITE-POR-IMPACTO/c11/lanca.sh:1–4`, `bin/codex_pergunta.sh:99–109`, `bin/codex_pergunta.sh:534–577`, `bin/codex_pergunta.sh:967–984`.

**Só Opus constrói esta F1 e o Opus final completo carimba.** O wrapper consta em `FECHADA`. `bin/disjuntor.py::juiz_fechada` executa o próprio bloco do wrapper. O código da F1 tocaria `bin/codex_pergunta.sh` e `bin/acorda.py`. Desse par, o wrapper é pétreo. Para o RED, `bin/tests/test_codex_pergunta.sh` também é pétreo pelo conteúdo. `logs/<OBRA>/PROXIMO.md` é a saída operacional. `bin/codex_pergunta.sh:278–287`, `bin/disjuntor.py:3062–3076`, `bin/tests/test_wrapper2_lista_fechada.sh:42`, `CLAUDE.md:243–252`, `app/docs/PROMPTS.md:3493`.

### 2. ENCADEIA e disparo

`bin/acorda.py::_plano` lê cinco campos obrigatórios: `- estado: armada`, `- quem: pista`, `- travada por: <etapa>/r.rc`, `- lanca: <etapa>/lanca.sh`, `- sha: <40 hex minúsculos>`. O sexto é opcional: `- cadeia: <tipo>=<etapa>/lanca.sh ...`. Os caminhos são relativos à obra e todas as etapas têm diretórios distintos. Campo reconhecido duplicado ou token malformado invalida o plano. Exemplo aceito pelo parser em memória: `- cadeia: mutantes=mut_c1/lanca.sh inteira=inteira_c1/lanca.sh`. `bin/acorda.py:26–66`.

`_passagem` chama `_plano` e `_passo`. `_passo` procura o primeiro lançamento sem `r.rc` e exige que o recibo anterior comece com `rc=0` ou `0`. Para o primeiro `- lanca`, basta esse gatilho e um script regular no caminho canônico. Para os seguintes, exige também `RESERVADO` do lançamento anterior e tipo mecânico. O comando é `/bin/bash <caminho-absoluto-do-lanca.sh>`, com `cwd` na raiz, `ACORDA_SHA` e `ACORDA_GERACAO`. A trilha grava `RESERVADO` antes de subir o filho e `LANCADO` depois. `bin/acorda.py:69–94`, `bin/acorda.py:114–145`.

**Bloqueio 1.** `mutantes=...` é sintaticamente válido e **fica parado**. `_mecanico` só libera `inteira` e `verificador` Codex em mão dupla. `RED-CERTO` cabe no primeiro `- lanca`; mutantes em etapa própria exigem mudança no seletor. `bin/acorda.py:56–61`, `bin/acorda.py:73–93`.

### 3. Escritores, leitores e métricas

| Componente | O que faz hoje |
|---|---|
| Sessão | É a escritora operacional documentada. Arma com `estado: armada` e `quem: pista`, atualiza a trava e regrava o próximo passo na colheita. O armamento de `TELA-LINK-CALENDARIO` e a retirada posterior de `lanca:` estão no RELATO. `app/docs/PROMPTS.md:3489`, `app/docs/RELATO.md:907`, `app/docs/RELATO.md:18910`, `app/docs/RELATO.md:18921`. |
| Escrita por código | O escritor explícito dos dois campos encontrado no hash é a fixture `_plano` do selo. O wrapper pode promover uma resposta para um caminho dado sob `logs/`, mas o despacho normal entrega `r.md` e `r.rc`. Outro escritor automático dedicado de `PROXIMO.md` fora do censo: [nao verificado]. `bin/tests/test_acorda.sh:66–74`, `bin/codex_pergunta.sh:217–235`, `bin/codex_pergunta.sh:993–1003`, `logs/SUITE-POR-IMPACTO/c11/lanca.sh:3–4`. |
| ACORDA e `rc_sem_colher` | A ACORDA lê o plano e escreve a trilha. `rc_sem_colher.a_lancar` reaproveita `_plano` e `_passo`, `_fim_no_proximo` lê encerramento e `_travada_por` lê a trava. `colheu` considera o zero já `LANCADO` ou elegível por até 180 s. `bin/acorda.py:114–145`, `bin/rc_sem_colher.py:134`, `bin/rc_sem_colher.py:252–307`, `bin/rc_sem_colher.py:421–453`. |
| `gerar_estado` e `verordem` | `gerar_estado` compõe o painel por outros leitores e grava no destino recebido. `verordem` abre `PROXIMO.md` para detectar **FATIA ESQUECIDA**. O contador `LANCADO` está no `vercode`. `bin/gerar_estado.py:213–229`, `bin/gerar_estado.py:275–287`, `bin/gerar_estado.py:411–423`, `/home/ronald/.local/bin/verordem:114–146`. |
| `vercode` e `vercota` | `vercode` chama `~/olha_code.sh`, lista os oito últimos `LANCADO` e conta os do dia em `disparos.tsv`. `vercota` conta mensagens `assistant` deduplicadas em `TURNOS`, destaca `SUB` e conta `ini` do Codex em `CON`, `VER`, `OUT` por hora. Para aproximar os turnos principais por chamada, use `(TURNOS − SUB)/(CON + VER + OUT)` na mesma janela. O painel agrega projetos Claude e a coluna `%/CH` divide **cota Codex** pelas chamadas. `/home/ronald/.bashrc:143`, `/home/ronald/olha_code.sh:26–34`, `/home/ronald/vercota.py:41–67`, `/home/ronald/vercota.py:113–126`, `/home/ronald/vercota.py:280–315`. |

### 4. De onde viriam os comandos

`bin/suite.sh` é o executor reutilizável. A inteira já tem uma chamada uniforme, `bash bin/suite.sh --dir <wt> --motivo "pre-opus <OBRA>"`. Os REDs e mutantes variam por obra. TELA faz três recortes em cópias diferentes. SUITE-POR-IMPACTO monta a base e aplica três mutações próprias. O gerador `molde_fatia` recebe os insumos explicitamente e gera scripts de outro fluxo. Um gerador comum para traduzir o despacho Codex nesses três lançadores por obra ficou [nao verificado]. `bin/suite.sh:26–31`, `logs/TELA-LINK-CALENDARIO/inteira_c3/lanca.sh:1–3`, `logs/TELA-LINK-CALENDARIO/red_c3/lanca.sh:1–6`, `logs/SUITE-POR-IMPACTO/red_c11/lanca.sh:2–23`, `bin/molde_fatia/gerar.py:10–35`.

**Bloqueio 2.** Falta um contrato de entrada que ligue a volta aos lançadores, ao recibo e ao **SHA da cura**. Na admissão, o wrapper tem o SHA da **base** e exige a worktree limpa nesse SHA. O construtor entrega sem commitar. No caso real, a sessão commitou a cura depois de colher `c3/r.rc` e só então armou. A suite sob ACORDA exige o SHA da requisição igual a `ACORDA_SHA` e devolve `71` por cópia suja. O RED de TELA também ilustra o risco de reaproveitar o script cru: ele aceitaria `71` como qualquer outro `!= 0` nos controles base e mutante. `bin/codex_pergunta.sh:651–656`, `bin/codex_pergunta.sh:805–811`, `app/docs/RELATO.md:18899`, `app/docs/RELATO.md:18910`, `bin/suite.sh:398–408`, `bin/suite.sh:549–553`, `logs/TELA-LINK-CALENDARIO/red_c3/lanca.sh:2–6`.

### 5. Contraexemplos

- **Sem wt ou volta de verificador.** Construtor sem `--construtor <wt>` válida recebe `2`. O verificador usa o ramo de leitura e tem `r.rc` próprio. A F1 deve armar somente na admissão efetiva do construtor. `bin/codex_pergunta.sh:534–577`, `bin/codex_pergunta.sh:937–989`, `logs/TELA-LINK-CALENDARIO/ver_c3/lanca.sh:1–3`.
- **Construtor com rc diferente de zero.** O gatilho é `cN/r.rc` com `rc=` como primeiro token. O sidecar `r.md.rc` do wrapper começa com `chamada=`. Preservar o rc final e deixar o juiz expor a falha à sessão. Caminhos únicos por volta evitam que um `r.rc` posterior velho faça `_passo` pular a falha. `logs/SUITE-POR-IMPACTO/c11/lanca.sh:3–4`, `bin/codex_pergunta.sh:715–744`, `bin/acorda.py:69–93`, `bin/rc_sem_colher.py:222–227`, `bin/rc_sem_colher.py:291–293`.
- **PROXIMO de outra volta já armado.** A trava e a deduplicação atuais protegem o disparo por caminho. Para a escrita, comparar e publicar sob o mesmo `lanca.lock`, com renomeação atômica. Repetição do mesmo plano preserva o arquivo, plano concorrente fica com o dono atual. A garantia depende de os escritores concorrentes respeitarem a trava. `bin/acorda.py:104–139`, `bin/tests/test_acorda.sh:66–74`.
- **Mão única, opus e pouso.** Mão única ou diff ilegível barra o verificador encadeado. Opus e pouso ficam com a sessão. A F1 precisa validar também o primeiro `- lanca`, que hoje está fora do filtro de tipos de `_mecanico`. O opus final desta própria F1 é obrigatório pela pétrea. `bin/acorda.py:73–93`, `bin/mao_unica.py:220–229`, `bin/tests/test_acorda.sh:738–745`, `CLAUDE.md:248–250`, `app/docs/PROMPTS.md:3493`.

### 6. Proposta mínima

1. **Opus**, em `bin/codex_pergunta.sh::_arma_proximo` (proposta), recebe os lançadores de pista declarados pelo despacho existente e publica o plano no `GO`, sob `lanca.lock`, com diretório canônico, identidade da volta e renomeação atômica. `bin/codex_pergunta.sh:967–982`, `bin/acorda.py:104–106`.
2. Fechar primeiro a origem do SHA da cura. Proposta: o plano sai no despacho e só fica executável quando o ato existente de preparar o commit publica a prontidão da mesma volta. O parser atual exige SHA literal, portanto esse contrato precisa ser definido antes de habilitar o disparo. `bin/acorda.py:45–55`, `app/docs/RELATO.md:18899`, `app/docs/RELATO.md:18910`.
3. Em `bin/acorda.py::_passo` e `_mecanico`, validar RED-CERTO como primeiro lançamento da F1, permitir `mutantes` e `inteira` com prova de pista compatível com o SHA, e parar na primeira falha. `bin/acorda.py:69–94`, `bin/suite.sh:398–408`.
4. RED nos selos existentes, sem `try/except` novo. Construtor falso com prontidão válida gera um plano e três `LANCADO` na ordem. Negativos cobrem sem wt, verificador, rc não zero, `71` em controle, repetição, disputa entre voltas, mão única, opus e pouso. `bin/tests/test_codex_pergunta.sh:1`, `bin/tests/test_acorda.sh:674–758`.
5. Medir F1 por `LANCADO` crescente e menos de 15 turnos por chamada Codex. RED de integração e efeito em produção [nao verificado]. `app/docs/PROMPTS.md:3493`, `/home/ronald/olha_code.sh:26–34`, `/home/ronald/vercota.py:280–315`.

## 04/12 13:07 · sessao 39f368d35c05 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar as brechas do selo, completar os mutantes e conferir diff e mensagem do commit antes do opus final | onde: app/core/tests/test_selo_smoke_processo.py:248

leis lidas: LEI-AKITA 1, 5, 8, 9 e 10, PADRAO-NA-CURA (L-123) e rito de MÃO ÚNICA. `CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:57`, `CLAUDE.md:155`, `app/docs/LEIS.md:144`, `.claude/skills/cura-e-selos/SKILL.md:38`.

### 1. Comando e porta do helper

**Bloqueio 1 — falso negativo no comando.** O selo acusa parâmetro, ambiente, constante importada sem origem e f-string dinâmica quando reconhece a API lançadora. Confirmei em memória que `subprocess.run('$CHROMIUM_BIN', shell=True)` passa sem acusação, assim como `subprocess.run('true && chromium --headless', shell=True)`. A classificação para na primeira palavra. Também passa `subprocess.run(['grep'], **{'executable': '/usr/bin/chromium'})`, pois a extração exige `executable=` explícito. `app/core/tests/test_selo_smoke_processo.py:133`, `app/core/tests/test_selo_smoke_processo.py:231`, `app/core/tests/test_selo_smoke_processo.py:302`, `app/core/tests/test_selo_smoke_processo.py:493`, `app/core/tests/test_selo_smoke_processo.py:503`, `app/core/tests/test_selo_smoke_processo.py:519`, `app/core/tests/test_selo_smoke_processo.py:528`.

**Bloqueio 2 — a declaração identifica a porta, mas o selo aceita encerramento inalcançável.** Em memória, renomear a função preservou a isenção e retirar a docstring gerou acusação. Inserir `return` no callback imediatamente antes do `killpg` preservou a isenção. O selo aceita a presença sintática do `SIGKILL` e do `Timer.start()`. `app/core/tests/smoke_processo.py:13`, `app/core/tests/smoke_processo.py:20`, `app/core/tests/test_selo_smoke_processo.py:274`, `app/core/tests/test_selo_smoke_processo.py:286`.

### 2. Quem mais lança

O censo executado na cópia leu **3.683 fontes e acusou zero**. A busca independente por Chromium, Pexpect, PTY e `child_process` não encontrou outro chamador real de Chromium ou Pexpect sem caminho de encerramento. `abre()` usa o helper. O driver JS fica fora do AST Python, encerra o filho no evento `fim` e roda pelo helper nos smokes de feriado e ausência e no teste com dublê. O helper envia `SIGKILL` ao grupo quando vence o prazo. O universo automático se limita a `.py` elegíveis em `app/`. A identidade dos seis chamadores citados no pedido segue [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:387`, `app/core/tests/test_selo_smoke_processo.py:624`, `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/smoke_feriado_chromium.js:18`, `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:181`, `app/core/tests/smoke_processo.py:16`.

### 3. Mutantes

O anexo transcrito registra intacto `rc=0` e 13 mutantes `rc=1`. Reproduzimos em memória as falhas de assert dos dez casos ligados ao selo. Os três casos de execução de processos ficam sustentados pelo anexo fornecido. `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c14/r.rc:1` (transcrição), `app/core/tests/smoke_feriado_chromium_mutantes.py:122`, `app/core/tests/smoke_feriado_chromium_mutantes.py:162`.

| Mutante | O que exercita | Fonte |
|---|---|---|
| `MUT_SELO_SEM_REFERENCIAS` | Reconhecimento de APIs e apelidos | `app/core/tests/smoke_feriado_chromium_mutantes.py:123` |
| `MUT_SELO_SEM_PEXPECT_PTY` | APIs de Pexpect e PTY | `app/core/tests/smoke_feriado_chromium_mutantes.py:128` |
| `MUT_SELO_SEM_GETATTR_DINAMICO` | Atributo dinâmico de módulo lançador | `app/core/tests/smoke_feriado_chromium_mutantes.py:129` |
| `MUT_SELO_SEM_REEXPORTACOES` | Origem de lançador reexportado | `app/core/tests/smoke_feriado_chromium_mutantes.py:132` |
| `MUT_SELO_SEM_CENSO_AMPLO` | Inclusão de fontes sem `smoke` no caminho | `app/core/tests/smoke_feriado_chromium_mutantes.py:135` |
| `MUT_SELO_SEM_FILTRO_DE_COMANDO` | Distinção pelo executável | `app/core/tests/smoke_feriado_chromium_mutantes.py:136` |
| `MUT_SELO_SEM_VARIAVEL_NOMEADA` | Resolução de comando por variável | `app/core/tests/smoke_feriado_chromium_mutantes.py:140` |
| `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO` | Acusação diante de valor desconhecido | `app/core/tests/smoke_feriado_chromium_mutantes.py:143` |
| `MUT_SELO_PORTA_POR_NOME` | Critério da docstring da porta | `app/core/tests/smoke_feriado_chromium_mutantes.py:74` |
| `MUT_LANCAMENTO_FORA` | Assert global com fonte injetada | `app/core/tests/smoke_feriado_chromium_mutantes.py:85` |
| `MUT_SEM_ERRORTEXT` | Erro de navegação vira veredito e encerra o filho | `app/core/tests/smoke_feriado_chromium_mutantes.py:151` |
| `MUT_LE_FETCH_APOS_FIM` | Driver descarta Fetch entregue após o fim | `app/core/tests/smoke_feriado_chromium_mutantes.py:152` |
| `MUT_SEM_KILLPG` | Helper mata o neto que mantém o pipe aberto | `app/core/tests/smoke_feriado_chromium_mutantes.py:153` |

**Bloqueio 3 — regras estruturais sem mutante.** `MUT_LANCAMENTO_FORA` repete o lançamento de `SEM_REFERENCIAS` e exercita outro nível, o assert global, com a lista de fontes substituída. Os três últimos exercitam comportamento de execução. Faltam mutantes específicos do selo para sessão própria, sinal correto no callback e vínculo e início do `Timer`. Remover isoladamente a exigência de `SIGKILL`, a origem `threading.Timer` ou a chamada `.start()` deixou os 15 testes do selo verdes em cada rodada em memória. A sessão própria tem caso negativo na suíte. `app/core/tests/smoke_feriado_chromium_mutantes.py:85`, `app/core/tests/smoke_feriado_chromium_mutantes.py:111`, `app/core/tests/test_selo_smoke_processo.py:265`, `app/core/tests/test_selo_smoke_processo.py:283`, `app/core/tests/test_selo_smoke_processo.py:290`, `app/core/tests/test_selo_smoke_processo.py:551`.

### 4. Produto e LEI-AKITA

**Produto.** O diff contra `995bbfbbe` e a contagem de 45 arquivos seguem [nao verificado]. A cópia disponível veio sem metadados Git, conforme o mecanismo de `git archive`. Há um leitor fora de `tests/` que merece comparação com a base: `portas_do_codigo()` lê o texto dos smokes para calcular a flag `smoke`, usada pelo comando `censo_portas`. Mudança dessa flag ou de outro comportamento de produto [nao verificado]. `bin/codex_pergunta.sh:775`, `app/core/portas_da_tela.py:74`, `app/core/portas_da_tela.py:110`, `app/core/portas_da_tela.py:124`, `app/core/management/commands/censo_portas.py:15`.

**Padrão.** A linha `LEI-AKITA` e o valor de `padrao=` no corpo de `4b5d4e903` seguem [nao verificado]. O código disponível realiza um **Architecture Conformance Test** por AST para concentrar lançamentos numa porta com prazo por grupo. A porta e o veredito único estão na cópia, com os limites demonstrados acima. O caminho `app/ponto/tests/test_smoke_clique_tipo_ausencia.py` enquadra a obra em MÃO ÚNICA quando consta do diff. Após tratar os bloqueios e conferir o diff e o corpo do commit, segue a inteira da árvore e depois o **opus final obrigatório**. `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:310`, `app/core/tests/smoke_processo.py:13`, `app/core/tests/smoke_feriado_chromium.js:39`, `bin/mao_unica.py:23`, `bin/mao_unica.py:205`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 13:07 · sessao 93694885acf1 · - · - · origem=Ronald (tmux)

- O censo real, executado em memória e somente por leitura, percorreu 3.683 fontes e retornou zero acusações. A busca independente encontrou o `spawn` real de Chromium no driver JavaScript, fora do AST Python. O driver encerra o filho ao publicar e os três leitores encontrados — feriado, ausência e RED com dublê — passam pelo helper com encerramento do grupo no prazo. Não encontrei outro chamador Chromium/pexpect sem encerramento. [app/core/tests/test_selo_smoke_processo.py:387](app/core/tests/test_selo_smoke_processo.py#L387) · [app/core/tests/smoke_feriado_chromium.js:18](app/core/tests/smoke_feriado_chromium.js#L18) · [app/core/tests/smoke_feriado_chromium.js:37](app/core/tests/smoke_feriado_chromium.js#L37) · [app/core/tests/smoke_processo.py:16](app/core/tests/smoke_processo.py#L16) · [app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566](app/core/tests/test_smoke_clique_feriado_vira_trabalho.py#L566) · [app/core/tests/test_smoke_clique_ausencia_efeito.py:161](app/core/tests/test_smoke_clique_ausencia_efeito.py#L161) · [app/core/tests/test_smoke_feriado_chromium_encerramento.py:181](app/core/tests/test_smoke_feriado_chromium_encerramento.py#L181)
- O censo atual encontra dezenas de chamadas com executável resolvido fora da classe. São exemplos `grep`, Python/Django, `nice` e `bash`. A identidade dos seis alterados, o delta em `app/` fora de `tests/` e a mensagem do commit são [nao verificado]. O procedimento local documenta que `codex_ws/<hash>` é exportado por `git archive`, e esta cópia não tem os metadados Git. [app/core/tests/test_arvore_vermelha.py:61](app/core/tests/test_arvore_vermelha.py#L61) · [app/chamados/services/competencia_trancada.py:326](app/chamados/services/competencia_trancada.py#L326) · [app/folha/porta_export.py:1463](app/folha/porta_export.py#L1463) · [app/core/esteira_vigia.py:801](app/core/esteira_vigia.py#L801) · [.claude/skills/codex-e-agentes/SKILL.md:16](.claude/skills/codex-e-agentes/SKILL.md#L16)
- Dois contraexemplos deram `[]` no selo em memória. `subprocess.run('true && chromium --headless', shell=True)` é classificado pelo primeiro executável. `import_module('pexpect').spawn('chromium')` não chega à classificação porque o selo desconhece a origem do lançador. [app/core/tests/test_selo_smoke_processo.py:231](app/core/tests/test_selo_smoke_processo.py#L231) · [app/core/tests/test_selo_smoke_processo.py:310](app/core/tests/test_selo_smoke_processo.py#L310)
- Outro leitor dos smokes é o censo de portas, que usa o conteúdo textual para preencher a flag `smoke`. Alteração da flag contra a base fica [nao verificado]. [app/core/portas_da_tela.py:74](app/core/portas_da_tela.py#L74) · [app/core/portas_da_tela.py:123](app/core/portas_da_tela.py#L123)

## 04/12 13:07 · sessao 774f9e9a6828 · - · - · origem=Ronald (tmux)

Os 10 mutantes ligados a `SmokeProcessoTest` produziram falhas de assert sem erros em execução em memória. Os três restantes foram ligados aos testes de comportamento do encerramento pelo executor, com resultado informado pelo anexo raspado. [app/core/tests/smoke_feriado_chromium_mutantes.py:122] [nao verificado] [nao verificado]

| Mutante | Regra ou propriedade |
|---|---|
| `SEM_REFERENCIAS` | Reconhecer APIs de lançamento e seus apelidos. `app/core/tests/smoke_feriado_chromium_mutantes.py:25` |
| `SEM_PEXPECT_PTY` | Reconhecer as APIs de `pexpect` e `pty`. `app/core/tests/smoke_feriado_chromium_mutantes.py:29` |
| `SEM_GETATTR_DINAMICO` | Conservar a classificação do módulo em `getattr` com atributo dinâmico. `app/core/tests/smoke_feriado_chromium_mutantes.py:38` |
| `SEM_REEXPORTACOES` | Rastrear o lançador através de reexportações. `app/core/tests/smoke_feriado_chromium_mutantes.py:42` |
| `SEM_CENSO_AMPLO` | Incluir fontes mesmo sem `smoke` ou `tests` no caminho. `app/core/tests/smoke_feriado_chromium_mutantes.py:46` |
| `SEM_FILTRO_DE_COMANDO` | Filtrar pela classe do executável. `app/core/tests/smoke_feriado_chromium_mutantes.py:53` |
| `SEM_VARIAVEL_NOMEADA` | Resolver o comando vinculado a nome. `app/core/tests/smoke_feriado_chromium_mutantes.py:57` |
| `SEM_COMANDO_NAO_RESOLVIDO` | Acusar resolução estática incompleta. Os quatro testes selecionados falharam. `app/core/tests/smoke_feriado_chromium_mutantes.py:69` `app/core/tests/smoke_feriado_chromium_mutantes.py:143` |
| `PORTA_POR_NOME` | Exigir declaração no corpo da função. `app/core/tests/smoke_feriado_chromium_mutantes.py:74` |
| `LANCAMENTO_FORA` | Acusar lançamento injetado pela entrada do selo global. A injeção repete o espécime `getattr(..., 'Popen')` e substitui a fonte por uma lista manual. Verifica a integração sem representar regra independente. `app/core/tests/smoke_feriado_chromium_mutantes.py:85` `app/core/tests/test_selo_smoke_processo.py:448` |
| `SEM_ERRORTEXT` | Usar o `errorText` de navegação no veredito. `app/core/tests/smoke_feriado_chromium_mutantes.py:103` |
| `LE_FETCH_APOS_FIM` | Ignorar entrega Fetch posterior ao fim. `app/core/tests/smoke_feriado_chromium_mutantes.py:107` |
| `SEM_KILLPG` | Matar o grupo quando o neto mantém o stdout aberto. Substitui somente a função do teste de comportamento. `app/core/tests/smoke_feriado_chromium_mutantes.py:111` |

**Achado de cobertura.** Em execução independente, todos os 15 testes do selo continuaram verdes, com zero erros, depois de cada um destes enfraquecimentos isolados em memória. Dispensa da chamada `.start()`, dispensa da origem `threading.Timer` e aceitação de qualquer sinal no lugar de `SIGKILL`. A exigência `start_new_session=True` tem caso negativo, mas o `mut_c14` não inclui um mutante dedicado à sua omissão. [app/core/tests/test_selo_smoke_processo.py:265] [app/core/tests/test_selo_smoke_processo.py:283] [app/core/tests/test_selo_smoke_processo.py:293] [app/core/tests/test_selo_smoke_processo.py:296] [app/core/tests/test_selo_smoke_processo.py:551] [app/core/tests/smoke_feriado_chromium_mutantes.py:122] [nao verificado]

A cópia implementa um `Architecture Conformance Test`, termo do glossário que alerta para a distinção entre forma e significado. O nome declarado pelo commit e o diff contra a base ficam [nao verificado]. A cópia de leitura nasce de `git archive`. [app/docs/GLOSSARIO.md:15] [app/core/tests/test_selo_smoke_processo.py:310] [app/core/tests/test_selo_smoke_processo.py:624] [bin/codex_pergunta.sh:779] [nao verificado]

leis lidas: LEI-AKITA 5 e 8, L-123, verificação de obra e SUITE-ANTES-DO-OPUS. [CLAUDE.md:22] [CLAUDE.md:29] [CLAUDE.md:57] [app/docs/LEIS.md:144] [.claude/skills/cura-e-selos/SKILL.md:35] [.claude/skills/cura-e-selos/SKILL.md:44] [nao verificado]

## 04/12 13:06 · sessao 76bfb202b1d7 · - · - · origem=Ronald (tmux)

O selo acusa parâmetro, variável de ambiente, constante importada sem origem e f-string dinâmica quando reconhece a API lançadora. Confirmei os quatro casos em memória pelo próprio censo. As regressões ficam em `app/core/tests/test_selo_smoke_processo.py:493`, `app/core/tests/test_selo_smoke_processo.py:503`, `app/core/tests/test_selo_smoke_processo.py:519` e `app/core/tests/test_selo_smoke_processo.py:528`.

- `subprocess.run('$CHROMIUM_BIN', shell=True)` e `subprocess.run(['sh', '-c', 'chromium --headless'])` passam sem acusação. O selo classifica a primeira palavra ou o primeiro argumento, deixando a expansão e o comando do shell fora da análise. `app/core/tests/test_selo_smoke_processo.py:231–249`.
- `subprocess.run(['grep'], **{'executable': '/usr/bin/chromium'})` também passa sem acusação. A extração só reconhece `executable=` como argumento nomeado explícito. `app/core/tests/test_selo_smoke_processo.py:133–142`.
- A porta exige a docstring exata e busca `Popen` com sessão própria, `SIGKILL` de grupo e início do temporizador. Inserir `return` no callback antes de `killpg` passa sem acusação, pois o selo verifica presença sintática. Inserir `alarme.cancel()` logo após `start()` também passa. `app/core/tests/test_selo_smoke_processo.py:274–299`, `app/core/tests/smoke_processo.py:13–32`.
- A matriz de mutação não isola a exigência de sessão própria nem a de início do temporizador. `MUT_SEM_KILLPG` exercita o teste de execução do helper, enquanto `MUT_SELO_PORTA_POR_NOME` troca apenas o critério da docstring. `app/core/tests/smoke_feriado_chromium_mutantes.py:74–82`, `app/core/tests/smoke_feriado_chromium_mutantes.py:111–153`.

leis lidas: `CLAUDE.md:8–65`, `app/docs/LEIS.md:144`, `.claude/skills/cura-e-selos/SKILL.md:31–51`, `.claude/agents/verificador.md:7–15`.

## 04/12 12:59 · sessao 559fec130d7f · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: comprovar os contratos de c8/c9, identificar a falha esperada do GREEN e sanar a derivacao dos abertos por dia | onde: app/ponto/services/espelho.py:385

O bloqueio de `final_espelho_c10` **continua aberto**. A c12 comprovou as 15 quedas do `RED_base` e as 35 quedas dos **17 mutantes**. Restam três pontos: cobertura dos contratos de c8/c9, identificação da falha esperada do `GREEN_c11` e leitura dos abertos por dia a partir da apuração. `laudo.md:7` · `RED_base.log:5` · `mut.json:3–19` · `GREEN_c11.log:20` · `app/docs/PROMPTS.md:3225` · `app/ponto/services/espelho.py:381`

### 1. RED_base — 15 de 15 quedas pela asserção esperada

O recibo executou 12 testes e registrou 15 falhas, contando os subtestes. Cada traceback termina em `AssertionError` na asserção abaixo. São zero quedas por `ImportError`, `AttributeError` ou `TypeError`. A foto `59b24407` parte de `51d0eb9fd` e repõe nos 24 caminhos alterados o conteúdo ou a ausência da base `0d867ae71`, preservando os testes do HEAD. `RED_base.log:2–18` · `placar_red_c11.txt:1–16`

| Teste ou subteste | Quedas | Asserção que caiu | [nao verificado]
|---|---:|---|
| `test_RED_carimbo_txt_le_turnos_gravados_em_ambos_os_sentidos` | 1 | Travas de aprovação invertidas em relação ao gravado. `test_razao_sobra_c6_txt_sem_banco.py:59` |
| `test_RED_card_diario_le_o_espelho_com_zero_gravado_e_com_ft` | 2 | Card marca aberto com `publicado=False` e fechado com `publicado=True`. `test_espelho_app_aberto_publicado_sem_banco.py:64` | [nao verificado]
| `test_RED_justificativas_le_os_abertos_publicados_em_cada_mes` | 1 | Lista traz a entrada de dezembro no lugar da publicada em novembro. `test_espelho_app_aberto_publicado_sem_banco.py:101` | [nao verificado]
| `test_grava_so_o_turno_que_a_sobra_nao_cobre` | 1 | Gravou 2, esperado 1. `test_razao_sobra_fechamento.py:98` |
| `test_v3_cartao_da_celula_le_sobras_pela_porta` | 1 | O cartão acessa a chave crua `orfas`. `test_razao_sobra_porta_pdf.py:177` · `test_razao_sobra_porta_pdf.py:180` |
| `test_v3_coletor_pdf_le_ocorrencias_em_vez_das_horas_cruas` | 1 | O coletor do PDF acessa a chave crua `orfas` em dois pontos. `test_razao_sobra_porta_pdf.py:177` · `test_razao_sobra_porta_pdf.py:183` |
| `test_RED_classificador_por_hora_foi_aposentado` | 1 | A inspeção da árvore sintática encontra `classificar_orfas`. `test_razao_sobra_c11_sem_banco.py:671` |
| `test_RED_espelho_repassa_a_folha_o_mesmo_agora_de_montar_dias` | 1 | A folha recebe `None` no lugar do mesmo `agora`. `test_razao_sobra_c11_sem_banco.py:687` |
| `test_foto_antes_do_horizonte_com_impressao_vencida_sem_fato_novo` | 1 | Ata e impressão foram alteradas antes do horizonte, sem fato novo. `test_c7_razao_sobra_sem_banco.py:142` |
| `test_horizonte_invalida_a_impressao_v4_e_lavra_a_razao` | 1 | Lavrou 0 vezes, esperado 1 após o horizonte. `test_c7_razao_sobra_sem_banco.py:150` |
| `test_coletores_deixam_o_gravado_prevalecer` | 3 | A inspeção encontra derivação antecipada do total em `montar_dias`, `espelho_do_colab` e `_coletar_dados_espelho`, cada qual em seu subteste. `test_selo_turnos_abertos_gravados.py:88` |
| `test_so_o_escritor_deriva_o_total_mensal` | 1 | O escritor atribui `turnos_abertos` sem passar pelo juiz único. `test_selo_turnos_abertos_gravados.py:128` |

### 2. Mutantes e cobertura das curas

Conferi os 17 commits dos recibos contra o HEAD. Os diffs correspondem às substituições de `mut.json`, inclusive a volta literal do cadastro de c10. O total correto é **17**, com **35 `AssertionError`** nos testes nomeados. Os cinco `REC_*` são rodadas adicionais e somam oito falhas pela asserção esperada. `mut.json:3–19` · `placar_red_c11.txt:17–30` · `MUT_pendente_tela_impressao_antiga.log:2–3` [nao verificado]

| Recibo `MUT_*.log` | Falhas | Alteração conferida e asserção que a matou |
|---|---:|---|
| `MUT_export_le_online` | 1 | Export ignora o mapa gravado. O teste do TXT vê as travas invertidas. `app/folha/export.py:934` · `test_razao_sobra_c6_txt_sem_banco.py:59` |
| `MUT_views_sem_gravados` | 1 | View deixa de passar o mapa ao export. Cai a mesma asserção do TXT. `app/folha/views.py:222` · `test_razao_sobra_c6_txt_sem_banco.py:59` |
| `MUT_cartao_zero_ignorado` | 1 | Zero deixa de limpar as datas candidatas. O PDF mantém um dia em aberto. `app/relatorios/cartao_pela_celula.py:354` · `test_razao_sobra_c11_sem_banco.py:248` |
| `MUT_cartao_sem_fe_perde_gravados` | 2 | Sem rubricas online, perde o total gravado. Tela e PDF devolvem 1 nos cenários de 0 e 3. `app/relatorios/cartao_pela_celula.py:65` · `test_razao_sobra_c11_sem_banco.py:244` |
| `MUT_calendario_sem_abertos` | 1 | Calendário descarta a lista publicada. A FT chega à palavra do dia com `em_aberto=False`. `app/colaboradores/services/calendario.py:586` · `test_razao_sobra_c11_sem_banco.py:310` |
| `MUT_espelho_zero_nao_limpa` | 3 | Zero deixa de vetar as marcações do dia. Caem tela, PDF e o cenário sem rubricas online. `app/ponto/services/espelho.py:1336` · `test_razao_sobra_c11_sem_banco.py:386` · `test_razao_sobra_c11_sem_banco.py:248` |
| `MUT_montador_ignora_grade_viva` | 6 | Some a sobra da grade quando falta foto. Caem o veto no escritor e nos leitores, o vínculo por PK, a recuperação após remapeamento, os dois formatos de ata e a marcação de órfã no PDF. `app/escala/services/leitor_celula.py:267` · `test_razao_sobra_c11_sem_banco.py:421` · `:755` · `:651` · `:461` · `:449` |
| `MUT_cartao_total_do_online` | 6 | O total online `2` substitui o gravado `0` ou `3`. Caem os seis subtestes de cartão, tela e PDF, pela linha aberta ou pelo total. `app/relatorios/cartao_pela_celula.py:67` · `test_razao_sobra_c11_sem_banco.py:386` · `:390` |
| `MUT_cartao_descarta_total_sem_rubricas_online` | 2 | A falta de rubricas descarta o gravado. Tela e PDF devolvem `(1, 1)` para gravado `0` e `3`. `app/relatorios/cartao_pela_celula.py:348` · `test_razao_sobra_c11_sem_banco.py:244` |
| `MUT_pdf_total_so_das_linhas` | 3 | PDF reconta as linhas impressas. Devolve 1 onde o resumo publicado pede 2 ou o gravado pede 3. `app/relatorios/pdf_espelho.py:522` · `test_razao_sobra_c11_sem_banco.py:264` · `:390` · `:244` |
| `MUT_pdf_datas_sem_recorte` | 2 | Datas de turno aberto e de furo entram sem linha impressa. Os dois testes acusam a data extra. `app/relatorios/pdf_espelho.py:526` · `test_razao_sobra_c11_sem_banco.py:265` · `:288` |
| `MUT_api_card_le_geometria` | 2 | Card volta à geometria. Os dois subtestes acusam a inversão do publicado. `app/api/views.py:1393` · `test_espelho_app_aberto_publicado_sem_banco.py:64` |
| `MUT_api_kpi_reconta_periodos` | 1 | API reconta `periodos + periodos_ft`. O KPI devolve 1 com publicação zero. `app/api/views.py:1442` · `test_espelho_app_aberto_publicado_sem_banco.py:63` |
| `MUT_api_justificativas_so_mes_atual` | 1 | A janela começa no mês atual. A entrada publicada no mês anterior some. `app/api/views.py:2023` · `test_espelho_app_aberto_publicado_sem_banco.py:101` |
| `MUT_calendario_nao_repassa_carga` | 1 | A grade deixa de receber a carga da janela. A chamada registrada mantém o instante e perde `carga`. `app/colaboradores/services/calendario.py:354` · `test_razao_sobra_c11_sem_banco.py:56` |
| `MUT_carga_sem_vespera` | 1 | A carga perde a véspera. A consulta começa em 08/11, esperado 07/11. `app/ponto/turnos.py:3069` · `test_razao_sobra_c11_sem_banco.py:90` |
| `MUT_pendente_tela_impressao_antiga` | 1 | O cadastro volta a apontar para uma expressão removida. O teste acusa a referência obsoleta. É a regra estrutural de c10. `app/core/juizes.py:911` · `app/core/tests/test_contract_juiz_tela.py:34–38` |

**BLOQUEIA 1 — contratos de c8/c9 sem mutante comprovado.**

- **c7.** Há mutante morto para card da API, recorte das datas do PDF e preservação do total publicado. O C15 exige o total gravado mesmo quando a sobra veta o aviso da linha. `app/api/views.py:1399` · `app/relatorios/pdf_espelho.py:522–527` · `app/ponto/tests/test_razao_sobra_leitores.py:187–201`
- **c8.** Há prova para justificativas entre meses, recorte do PDF e consumo da lista pelo calendário. `REC_calendario` também restaura a chamada anterior e cai na asserção da FT. A retirada isolada da chamada ao publicador comum `_publicar_abertos_apurados` e da leitura do zero gravado no ramo `somente_abertos` do calendário segue **[nao verificado]**. O teste da FT força `competencia_do_periodo` a devolver `None`, então a queda dele não prova esse ramo com fechamento. `mut.json:7–18` · `REC_calendario.log:5` · `app/ponto/services/espelho.py:400–412` · `app/ponto/services/espelho.py:647` · `app/relatorios/cartao_pela_celula.py:319–322` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:290–311`
- **c9.** A volta ajustou testes. `MUT_api_card_le_geometria` comprova a regra funcional do card no teste sem banco. A morte dos próprios contratos ajustados em c9 para `api_espelho_v2 → _espelho_do_mes → espelho_do_colab` e `montar_dias → _publicar_abertos_apurados → juiz` segue **[nao verificado]**. `MUT_api_card_le_geometria.log:7` · `app/api/tests/test_r4_par6_app_le_a_tela.py:62–70` · `app/ponto/tests/test_impar_em_aberto.py:87–101`
- **c10.** Coberta. `REC_cadastro` e `MUT_pendente_tela_impressao_antiga` restauram a âncora antiga e caem no contrato de que a impressão cadastrada deve existir no código. `REC_cadastro.log:5` · `MUT_pendente_tela_impressao_antiga.log:7` · `app/core/juizes.py:911` · `app/core/tests/test_contract_juiz_tela.py:34–38`

### 3. GREEN_c11

**BLOQUEIA 2 — identidade e causa da falha esperada.** O recibo do HEAD registra 470 testes, `rc=0` e um `expected failure` anônimo. O candidato no código é `test_RED_c7_borda_20_21_com_troca_6x1_para_12x36`, um `@expectedFailure` preexistente de `FERIADO-L097-MOTOR`. Ele cobra a atribuição das horas e da dobra do feriado na fronteira entre as competências 11 e 12, quando a escala muda de 6x1 para 12x36. É uma falha esperada documentada. Que seja o `x` desta execução e que tenha caído na asserção de rubricas segue **[nao verificado]**. `GREEN_c11.log:2–3` · `GREEN_c11.log:18–27` · `app/ponto/tests/test_feriado_um_juiz.py:1090–1107` · `app/docs/RELATO.md:16032`

### 4. Leitores no HEAD

**BLOQUEIA 3 — marcações por dia ainda derivadas.** O fechamento conta `periodos + periodos_ft` pelo juiz e persiste o inteiro `FechamentoMensal.turnos_abertos`. Para a competência com registro, o cartão lê esse inteiro, a tela o aplica, o PDF o copia da tela e a API lê o mesmo resumo. Para janela livre ou sem registro, a tela soma os abertos apurados na janela. `app/ponto/services/fechamento.py:1152–1158` · `app/ponto/services/fechamento.py:1308` · `app/ponto/models.py:432` · `app/relatorios/cartao_pela_celula.py:50–67` · `app/relatorios/cartao_pela_celula.py:348–350` · `app/ponto/services/espelho.py:1332–1344` · `app/relatorios/pdf_espelho.py:522` · `app/api/views.py:1442`

As **datas e entradas** vêm de uma nova apuração pelo mesmo juiz. O zero gravado limpa as marcações da competência. Com gravado positivo, a tela mantém as entradas apuradas e o PDF e a API as consomem. O calendário também chama `autoridade_do_periodo` pela porta do espelho e usa o gravado como veto quando é zero. O próprio C15 cobra um cenário com **total gravado 1 e aviso diário ausente**. A ocorrência dessa divergência em produção segue **[nao verificado]**. `app/ponto/services/espelho.py:381–412` · `app/ponto/services/espelho.py:1336–1344` · `app/relatorios/pdf_espelho.py:497–502` · `app/api/views.py:1393–1400` · `app/api/views.py:2026–2035` · `app/colaboradores/services/calendario.py:580–586` · `app/relatorios/cartao_pela_celula.py:319–322` · `app/relatorios/cartao_pela_celula.py:354–355` · `app/ponto/tests/test_razao_sobra_leitores.py:187–201`

Há ainda uma contagem independente na tela **Extrato parcial**. Ela monta pares de batidas e conta os pares sem saída para exibir `turnos_abertos`. Esse caminho já existe na base. `app/relatorios/urls.py:18` · `app/relatorios/views.py:574–580` · `app/relatorios/views.py:598` · `app/templates/relatorios/extrato_parcial.html:79–80`

## 04/12 12:59 · sessao d3bca49a10cf · SUITE-POR-IMPACTO · construtor · origem=Code

A cura c11 está na cópia. `classe_inteira` encaminha à INTEIRA arquivos do app que não são Python quando o mapa aponta um leitor exato ou curinga. O teste reproduz a retirada da entrada da quarentena citada no laudo. O mapa agora registra `F *` para `call_command`, rejeita `impacto-v5` e gera `concurrency = multiprocessing,thread`. [Seleção](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:119) · [Quarentena](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:401) · [Mapa](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto_mapa.py:257) · [Coverage](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto_mapa.py:465) [nao verificado]

**RED-CERTO local.** Oito casos falharam no HEAD `889706b69c5eca22909ee81953637c1ba7f1c9ee`. Com a cura, os 63 testes do selo passaram pela raiz da cópia. [r.md](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:13)

- Apagar a classificação nova e restaurar a continuação antiga fez seis testes voltarem a receber recorte, incluindo a quarentena. [r.md](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:17) [nao verificado]
- Retirar `call_command` da emissão de `F *` voltou a dispensar o manual. Remover `,thread` fez o teste do rc falhar. Voltar para `impacto-v5` fez o seletor aceitar o mapa antigo. Os três mutantes deram `rc=1`. [r.md](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:18) [nao verificado]
- Apagar a linha `LEI-AKITA` da mensagem proposta fez a checagem local de formato falhar. A mensagem completa cita o c5. [r.md](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:9) · [Mensagem do commit](/home/ronald/wt-codex-suite-por-impacto-075316/bin/msg_commit.c11:10) [nao verificado]

**Bloqueia 1.** O commit c11 ficou pendente pela restrição do brief e pelo diretório Git fora das raízes graváveis. A suíte inteira e a certificação ficam com a sessão [nao verificado]. O item `mapa.tsv` sem escritor está registrado na fila. [Pendência](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:24) · [Fila](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:26) [nao verificado]

_10290 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
