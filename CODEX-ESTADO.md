# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 19:41** · publicado em **29/11/2026 19:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 19:41 · sessao 02d1daa3ddce · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA a c16.** O caminho direto ganhou o par do cartório, mas ainda há decisões e uma relavra S2 que usam a hora da máquina dentro do ato. A cópia também falha em duas checagens da catraca do dia do turno e em três casos do S127. Execução ORM, resultado da pista, efeitos nos seis do retrato e efeitos em produção **[nao verificado]**. `app/ponto/services/cartorio.py:1426`, `app/chamados/models.py:3320`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`, `app/chamados/tests/test_disputa_s127.py:52`

### (a) BLOQUEIA — o relógio ainda escapa da borda

- **Cura direta confirmada.** Candidato e impressão passam `hoje` e `agora` ao C6. O E2 síncrono passa o par à seleção e `quando=agora` à porta do carimbo. O fecho passa o par ao gate, a `resolvido_em` e à relavra S2. O avulso deriva o dia civil do instante recebido e usa esse mesmo instante para comparar o fim do turno. `app/ponto/services/cartorio.py:985`, `app/ponto/services/cartorio.py:1069`, `app/ponto/services/cartorio.py:1480`, `app/chamados/reconciliador.py:699`, `app/chamados/reconciliador.py:708`, `app/chamados/models.py:256`, `app/chamados/models.py:325`, `app/chamados/models.py:710`, `app/ponto/services/cartorio.py:2157`, `app/ponto/services/cartorio.py:2186`
- **Ainda dentro do ato.** A fábrica recebe o par e o usa para desfazer carimbo, mas o perde ao abrir e gerar perguntas. No reuso, a costura chama C6 sem o par e a S2 lê `timezone.now()` em `julgado_em`. Na reabertura de chamado encerrado por admin, a guarda chama `houve_fato_novo` sem teto e este lê `now()`. Na emissão de furo, o gate de afastamento recebe o dia da máquina via `datetime.date.today()`. `app/ponto/services/cartorio.py:1116`, `app/chamados/services/fabrica_da_celula.py:170`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/fio.py:941`, `app/chamados/models.py:3296`, `app/chamados/models.py:3320`, `app/chamados/veredito_lavrado.py:272`, `app/chamados/models.py:1417`, `app/ponto/services/cartorio.py:396`, `app/ponto/services/cartorio.py:1429`, `app/ponto/services/afastado_avisa.py:39`, `app/ponto/turnos.py:2811`
- **O horizonte chega só a parte da decisão.** C6 retira resposta, validação e materialização futuras. O pré-filtro do E2 exige colunas nulas e o gate carrega as ancoradas pela validação atual da sequência, antes de C6. C7 e O168 também consultam `sem_veredito_entre` com a leitura atual. Em memória, uma resposta um minuto posterior ao ato apareceu como pendência desse juiz e foi retirada pela projeção do C6. `app/chamados/juizes.py:1479`, `app/chamados/reconciliador.py:678`, `app/chamados/reconciliador.py:756`, `app/chamados/models.py:364`, `app/chamados/models.py:2039`, `app/chamados/models.py:2051`, `app/ponto/supra_juiz.py:573`

### (b) BLOQUEIA — o par pode se separar

- O contrato das bordas principais é `agora` como instante com fuso, `hoje` como seu dia civil local, e `CelulaDia.data` como dia do turno julgado. O fuso configurado é `America/Sao_Paulo`. No julgamento com teto, `_hoje_j = hoje + 1` é uma data sintética passada ao classificador, enquanto o C6 recebe o dia civil. `app/config/settings/base.py:94`, `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:2159`, `app/ponto/services/cartorio.py:1480`, `app/ponto/services/cartorio.py:1520`, `app/ponto/services/cartorio.py:1439`
- `rejulgar_furos_do_vinculo` e `celula_veredito_velho` ainda montam o par com duas leituras. Uma virada de meia-noite entre elas produz um par incoerente que `julgar_colab` aceita. `_vivas_entre`, E2 e S2 descartam `hoje` quando `agora` falta. Em `carimbar`, omitir `quando` busca a hora da máquina, e omitir `hoje` deixa C6 e S2 sem o instante mesmo quando `quando` foi fornecido. O `--apply` do cluster é um chamador concreto que passa só o dia e chega ao fecho sem o par. `app/escala/regua_defesa.py:688`, `app/escala/regua_defesa.py:695`, `app/ponto/management/commands/celula_veredito_velho.py:87`, `app/ponto/services/cartorio.py:1044`, `app/chamados/models.py:373`, `app/chamados/models.py:3468`, `app/chamados/reconciliador.py:699`, `app/chamados/veredito_lavrado.py:261`, `app/ponto/management/commands/detectar_cluster_espurio.py:81`, `app/chamados/services/fecho_runtime.py:160`
- Defesa 1, S143 e S144 buscam o instante no contexto do cartório. Fora desse contexto, mesmo um `reconciliar` ou `fechar` com instante explícito pode gravar com um relógio e disparar receivers que usam outro. O consumidor também captura um instante para `processado_em` e chama E2 sem entregá-lo. `app/ponto/services/cartorio.py:101`, `app/chamados/signals.py:43`, `app/chamados/signals.py:119`, `app/chamados/signals.py:171`, `app/chamados/models.py:2198`, `app/chamados/reconciliador.py:1496`, `app/chamados/reconciliador.py:1524`, `app/chamados/reconciliador.py:1565`

### (c) BLOQUEIA — mordida em memória confirmada, regressão no S127

| RED | Resultado |
|---|---|
| **Relógio avulso, impressão e S2** | Os 21 testes do módulo passaram. Os mutantes em memória falharam nas asserções ao restaurar `localdate()` ou `now()` no avulso, omitir o par da impressão ou do juiz S2 e restaurar `now()` em `julgado_em`. R2, R4 e R5 também morderam com a composição retirada, os vetos alterados, o par omitido, o dia da célula retirado e o CSF reaproveitado na releitura. `app/ponto/tests/test_adesao_cartorio_memoria.py:217`, `app/ponto/tests/test_adesao_cartorio_memoria.py:223`, `app/ponto/tests/test_adesao_cartorio_memoria.py:270`, `app/ponto/tests/test_adesao_cartorio_memoria.py:273`, `app/ponto/tests/test_adesao_cartorio_memoria.py:296`, `app/ponto/tests/test_adesao_cartorio_memoria.py:300`, `app/ponto/tests/test_adesao_cartorio_memoria.py:341`, `app/ponto/tests/test_adesao_cartorio_memoria.py:602` |
| **Relógio do ato ORM** | Exige o par nas chamadas observadas e igualdade dos três carimbos com o instante do ato. A fixture usa pergunta sem carimbos futuros, então deixa escapar a diferença de horizonte nos filtros do E2 e do gate. No teste de impressão com materialização futura, o E2 é dublado. Execução e mordida ORM **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:89`, `app/ponto/tests/test_csf_turno_sem_marcos.py:236`, `app/ponto/tests/test_adesao_cartorio_memoria.py:413`, `app/ponto/tests/test_adesao_cartorio_memoria.py:534` |
| **R1/R3** | Agora exige segunda lavra, impressão nova, foto integral da pergunta legada até o consumo e processamento de cada ID novo. Depois do consumo, exige `celula_absolveu` nessa pergunta e preserva a foto dos registros próprios de setembro, do TXT e do retrato. São dois atos avulsos, portanto a prova contra memória **entre passadas do mesmo ato** está no R2 em memória. O teste congela a máquina em `agora2` durante o consumo, o que deixa passar a omissão do instante do consumidor ao E2. Execução e mordida ORM **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:362`, `app/ponto/tests/test_csf_turno_sem_marcos.py:411`, `app/ponto/tests/test_csf_turno_sem_marcos.py:419`, `app/ponto/tests/test_csf_turno_sem_marcos.py:430`, `app/ponto/tests/test_csf_turno_sem_marcos.py:444`, `app/ponto/tests/test_adesao_cartorio_memoria.py:602` |
| **R6** | A fixture nova tem uma única pergunta com destino direto. Exige fecho ordinário, E2 síncrono ausente, segunda lavra em `concorde` e S2 no instante do ato. Exige expressamente mudar `julgado_em` na pergunta cujo dia gravado é setembro. Execução e mordida dos mutantes de fecho e S2 **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:263`, `app/ponto/tests/test_csf_turno_sem_marcos.py:279`, `app/ponto/tests/test_csf_turno_sem_marcos.py:289` |

Os REDs mantêm as asserções sobre os efeitos centrais. A regressão reproduzida está no S127 existente. `fio_vivo` passou a enviar kwargs também no caminho legado, e o dublê de C6 aceita só a pergunta. Com os corpos reais extraídos por AST, os três casos com perguntas deram `TypeError` por `hoje`. A tentativa local do módulo ORM parou no import de `django.contrib`. `app/chamados/juizes.py:1622`, `app/chamados/juizes.py:2588`, `app/chamados/tests/test_disputa_s127.py:36`, `app/chamados/tests/test_disputa_s127.py:52`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5`

### (d) BLOQUEIA — catraca vermelha e mudança no contrato F5

- **Regressão confirmada.** A catraca B1 registra `[1278, 1448]`, mas encontra `[1279, 1449]`. A checagem do retrato B2 também falha, com quatro ocorrências novas na lista informativa. Os totais e a composição passaram. `app/core/tests/test_medida_turno_do_par.py:326`, `app/core/tests/test_medida_turno_do_par.py:552`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`, `app/ponto/services/cartorio.py:1279`, `app/ponto/services/cartorio.py:1449`, `app/ponto/services/cartorio.py:2159`, `app/ponto/management/commands/processar_cartorio.py:39`, `app/chamados/services/disputa_emissao.py:2041`, `app/chamados/services/materializacao.py:2361`
- **F5.** A ressuscitação passa a usar o instante de entrada do cartório como base de `ato_em`. O contrato documentado exige ler essa base sob a trava de escrita. O máximo com o último ato da pergunta continua na porta e preserva a ordem da sequência. `app/ponto/services/cartorio.py:1801`, `app/chamados/models.py:1716`, `app/chamados/models.py:1727`, `app/chamados/models.py:4463`, `app/chamados/models.py:4741`
- **C14 e c15 (a), (b), (e), (f).** A memória de CSF da c14 saiu. B5.3b e O222 voltam ao corpo com nova leitura de adesão e chamados, sem compor CSF, e as filas são limpas no `finally`. A guarda larga continua incluindo todas as perguntas da célula, os dias do F6 e o próprio dia da célula. Seguem em **FILA** a proteção geral no escritor e a sobra de `cods` no ramo sem adesão, onde a última passada grava protestos vazios e a fábrica ainda lê o mapa da primeira. A espinha desligada passou nos dois selos AST. `app/ponto/services/cartorio.py:1092`, `app/ponto/services/cartorio.py:1105`, `app/ponto/services/cartorio.py:1150`, `app/ponto/services/cartorio.py:1171`, `app/ponto/services/cartorio.py:1247`, `app/ponto/services/cartorio.py:1367`, `app/ponto/services/cartorio.py:1396`, `app/ponto/services/cartorio.py:1574`, `app/ponto/tests/test_adesao_cartorio_memoria.py:601`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`

### (e) FILA — escritores, leitores e limites da guarda

**Zero `except` novos** no diff fornecido. Continuam os `except` do E2, dos receivers e da S2. A composição seleciona candidatos com as autoridades existentes e chama o mesmo `classificar_dia` de novo. As escritas passam pelas portas existentes. A pré-carga tem dois fallbacks de consulta, anotação ausente no avulso e mapa `chamados=None` no corpo. Os fallbacks de relógio que perdem o par estão em (b). `diff.patch:1`, `app/chamados/reconciliador.py:709`, `app/chamados/reconciliador.py:731`, `app/chamados/signals.py:123`, `app/chamados/veredito_lavrado.py:267`, `app/ponto/services/cartorio.py:1019`, `app/ponto/services/cartorio.py:1397`, `app/ponto/services/cartorio.py:1565`, `app/ponto/services/cartorio.py:1582`

| Campos | Quem escreve → quem lê |
|---|---|
| `Batida.colaborador_id`, `tipo`, `timestamp`, `retratada_em`; primeira batida e adesão | Registro, retratação e restauração → `batidas_apuraveis` e `primeira_batida` → grade, impressão e suprajuiz. `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:287`, `app/ponto/registro_batida.py:305`, `app/ponto/turnos.py:2960`, `app/ponto/services/adesao.py:30`, `app/ponto/services/cartorio.py:1247`, `app/ponto/services/cartorio.py:1438` |
| Célula `pk`, colaborador, `data`, `dna`, `trabalha`, vínculo gerador; colaborador `empresa`, `situacao`, `data_demissao`, `isento_ponto`; corte e cobertura | Cadastro, geração/edição da célula e porta da ausência → cartório, juízes de cobertura e vínculo, janela/K6. `app/colaboradores/services/colaborador.py:126`, `app/colaboradores/services/estrutura.py:18`, `app/colaboradores/views.py:563`, `app/ponto/portas/celula.py:306`, `app/ponto/portas/celula.py:658`, `app/ponto/services/ausencia.py:262`, `app/ponto/services/cartorio.py:1217`, `app/ponto/services/cartorio.py:1447`, `app/chamados/services/vigia_fio.py:849` |
| Chamado `pk`, `celula_id`, `modulo_origem`, `subcategoria`, `contexto_json`, `prazo_sla`, `status_local`, `resolvido_em`, `via_encerramento`, `urgencia`, `urgencia_original`, `atualizado_em`; `_tem_chamado_vivo_de_batida` | Emissores, portas de nascimento e de campo, `_gravar_estado` e ritual de urgência → impressão, premissa, gate e S143. `atualizado_em` vem do `auto_now`. O `Exists` do avulso produz a anotação que governa a pré-carga. `app/ponto/management/commands/processar_alertas_avancados.py:121`, `app/ponto/management/commands/detectar_ausencias.py:544`, `app/chamados/models.py:80`, `app/chamados/models.py:240`, `app/chamados/models.py:481`, `app/chamados/models.py:595`, `app/chamados/signals.py:99`, `app/ponto/services/cartorio.py:1019`, `app/ponto/services/cartorio.py:2175` |
| Pergunta `pk`, `disputa_id`, `celula_id`, `chamado_destino_id`, `motivo`, `instancia_marco`, `conversa`, `tipo_resposta`, `data_evento` | Nascimento, reuso, costura e porta do dia do fato → candidato, F6, C6, gate e E2. `data_evento` guarda dia do turno no fato e dia civil na conversa. F6 discrimina os dois. O gate e o cálculo da janela S2 ainda leem a data crua, na fila já registrada. `app/chamados/models.py:3087`, `app/chamados/models.py:3105`, `app/chamados/models.py:3296`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1086`, `app/chamados/services/fio.py:1520`, `app/chamados/services/fio.py:1738`, `app/chamados/models.py:384`, `app/chamados/veredito_lavrado.py:273` |
| `materializada_em`, `materializada_por_id`, `via_resolucao`, `respondida_em`, `resposta_colab`, `validada_em`, `validada_por_id`, decisões e `ato_em`; `veredito_lavrado`, `julgado_em`, `janela_expira_em`; disputa `fechada_em`, `fechada_por`, `resolucao`, `motivo_fechamento` | Carimbo, descarimbo, validação, ressuscitação e `DecisaoPergunta.registrar` → C6, O168, E2 e S143. S2 → `esta_stale` e tarefa do dia. Fecho e reabertura da disputa → E2, Defesa 1 e S144. `app/chamados/models.py:3427`, `app/chamados/models.py:3532`, `app/chamados/models.py:3602`, `app/chamados/services/validacao.py:164`, `app/chamados/models.py:1733`, `app/chamados/juizes.py:1502`, `app/chamados/veredito_lavrado.py:213`, `app/chamados/veredito_lavrado.py:271`, `app/chamados/services/tarefa_do_dia.py:440`, `app/chamados/models.py:2198`, `app/chamados/models.py:2432`, `app/chamados/signals.py:171` |
| `cods`, `ata`, `veredito`, `veredito_via`, `veredito_em`, `protestos`, `status_dia`, `impressao`, `julgada_em`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | Suprajuiz e cartório → portas da célula → comparação da impressão, C6/E2 e retenção da folha. `o_que_segura` publica a retenção derivada. `app/ponto/supra_juiz.py:480`, `app/ponto/services/cartorio.py:1489`, `app/ponto/services/cartorio.py:1585`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1231`, `app/chamados/reconciliador.py:756`, `app/folha/export.py:1409`, `app/folha/fora_da_folha.py:302` |
| Relógio, memo K6, filas e contadores; eventos, trilha, TXT e retrato | Bordas/contexto → julgadores e carimbos. Corpo e vigia → memo, filas, `cods` e `csf_competencia_protegida`, que o orquestrador e o comando leem. A porta da célula insere `EventoCelula`; o consumidor lê pendentes e grava `processado_em`, `tentativas` ou `erro`. `evento` escreve a trilha, `ExportacaoDominio` escreve o TXT lido por K6 e o comando do retrato escreve `linhas`/`lavrado_em` lidos na foto do RED. `app/ponto/services/cartorio.py:1056`, `app/ponto/services/cartorio.py:1578`, `app/chamados/services/vigia_fio.py:853`, `app/ponto/management/commands/processar_cartorio.py:66`, `app/ponto/portas/celula.py:991`, `app/chamados/reconciliador.py:1557`, `app/core/observ.py:153`, `app/folha/models.py:174`, `app/folha/export.py:661`, `app/folha/management/commands/lavrar_retrato_folha.py:77` |

Por célula que chega à guarda, há uma consulta de perguntas, uma releitura dos dias gravados e até uma chamada K6 por competência distinta alcançada no corpo. O contador agrega entrega e dia indecidível, inclusive em dry-run. O E2 síncrono consulta o colaborador inteiro, enquanto a guarda de composição consulta a célula candidata. O fecho ordinário ainda alcança S2 por destino direto e o consumidor ainda pode carimbar o legado depois da segunda lavra. A impressão igual também pode pular a célula antes de consultar a composição e K6. Alcance dessas condições no estoque e custo em produção **[nao verificado]**. `app/ponto/services/cartorio.py:1443`, `app/ponto/services/cartorio.py:1500`, `app/ponto/services/cartorio.py:1574`, `app/chamados/services/fio.py:1479`, `app/chamados/services/fio.py:1514`, `app/chamados/reconciliador.py:756`, `app/chamados/models.py:315`, `app/chamados/reconciliador.py:1524`

### (f) SEM ACHADO — B2b

Os dois selos AST confirmaram **zero referências de produção ao coletor**, `RETIDA` e `reter_se_vetada` nas duas portas previstas, três leitores do F6 e seis chamadores de `registrar_retencao`, todos sem `alvo`. O cartório é o terceiro leitor de F6 pelo item 4 do aval 1630. A proteção geral no escritor segue na **FILA E4C-F1-B2b**. `leis_do_fim_da_tarde_2911_1630.txt:1`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:645`, `app/chamados/services/fio.py:1602`, `app/ponto/services/cartorio.py:1574`, `app/ponto/tests/test_adesao_cartorio_memoria.py:644`

## 29/11 19:39 · sessao e5c7d07225f7 · - · - · origem=Ronald (tmux)

**(a) BLOQUEIA.** A c16 passa o par para o candidato, a impressão, o E2 síncrono, o gate, `resolvido_em` e a S2 da transição. O avulso deriva o dia e compara o fim do turno pelo instante recebido. `app/ponto/services/cartorio.py:985`, `app/ponto/services/cartorio.py:1480`, `app/ponto/services/cartorio.py:1069`, `app/chamados/models.py:673`, `app/chamados/models.py:710`, `app/chamados/models.py:256`, `app/chamados/models.py:325`, `app/ponto/services/cartorio.py:2157`, `app/ponto/services/cartorio.py:2186`.

- Na fábrica do próprio julgamento, o par se perde ao abrir e gerar perguntas. O reuso com troca de vínculo chama a costura e a S2 sem o par, e a S2 lê `now()`. O agregado também usa a hora da máquina em `ultima_em` e no SLA. `app/ponto/services/cartorio.py:1116`, `app/chamados/services/fabrica_da_celula.py:171`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/disputa_emissao.py:453`, `app/chamados/models.py:3296`, `app/chamados/models.py:3320`, `app/chamados/veredito_lavrado.py:272`, `app/chamados/services/disputa_emissao.py:567`, `app/chamados/services/disputa_emissao.py:595`.
- O veto de emissão por afastamento lê `datetime.date.today()` no meio do julgamento. O consumidor de eventos captura seu próprio instante, chama E2 sem ele e o usa no carimbo de processamento. O RED congela a mesma hora para as duas leituras. `app/ponto/services/cartorio.py:1426`, `app/ponto/services/cartorio.py:1890`, `app/ponto/services/afastado_avisa.py:39`, `app/ponto/turnos.py:2811`, `app/chamados/reconciliador.py:1496`, `app/chamados/reconciliador.py:1524`, `app/chamados/reconciliador.py:1558`, `app/ponto/tests/test_csf_turno_sem_marcos.py:431`.
- C7 e O168 ainda usam `sem_veredito_entre` com a leitura composta atual. Em memória, uma resposta um minuto posterior entrou nessa guarda e saiu da projeção temporal do C6 para o mesmo instante. `app/chamados/models.py:2039`, `app/chamados/models.py:2051`, `app/chamados/models.py:2121`, `app/ponto/supra_juiz.py:573`, `app/chamados/juizes.py:1487`.

**(b) BLOQUEIA.** As bordas corrigidas usam dia civil local e instante com fuso, configurado em São Paulo. O dia do fato permanece dia do turno e o teto usa `hoje + 1` como data sintética do suprajuiz. `app/config/settings/base.py:94`, `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:2159`, `app/chamados/juizes.py:339`, `app/ponto/services/cartorio.py:1520`, `app/ponto/services/cartorio.py:1439`.

- Dois chamadores de produção montam o par em leituras separadas, que podem atravessar a meia-noite. O cron de cluster fornece só o dia. O `partial` não recebe nenhum membro do par sem `agora`. Confirmei em memória que `lavrar(hoje=dia)` descarta o dia no juiz e usa hora e data da máquina no carimbo e na janela. `app/ponto/management/commands/celula_veredito_velho.py:87`, `app/ponto/management/commands/celula_veredito_velho.py:172`, `app/escala/regua_defesa.py:688`, `app/escala/regua_defesa.py:695`, `app/ponto/management/commands/detectar_cluster_espurio.py:70`, `app/ponto/management/commands/detectar_cluster_espurio.py:81`, `app/chamados/services/fecho_runtime.py:159`, `app/chamados/veredito_lavrado.py:261`.
- `carimbar` chama a máquina sem `quando` e descarta `quando` no C6/S2 se faltar `hoje`. Receivers carregam só o instante da thread do cartório, inclusive quando `reconciliar` ou `fechar` recebeu um par explícito fora dela. `app/chamados/models.py:3468`, `app/chamados/models.py:3506`, `app/chamados/models.py:3525`, `app/chamados/signals.py:42`, `app/chamados/signals.py:118`, `app/chamados/signals.py:170`, `app/ponto/services/cartorio.py:101`.

**(d) BLOQUEIA.** Executei o censo AST local em leitura com `python3 -B` e um dublê de `django.test.SimpleTestCase`. Totais e composição passaram. A catraca de endereços falhou com `[1278, 1448]` no registro e `[1279, 1449]` no código. O teste de publicações também falhou. `B2_menos_B1` ganhou quatro sítios, sem retiradas. `app/core/tests/test_medida_turno_do_par.py:326`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`, `app/ponto/services/cartorio.py:1279`, `app/ponto/services/cartorio.py:1449`, `app/chamados/services/disputa_emissao.py:2041`, `app/chamados/services/materializacao.py:2361`, `app/ponto/management/commands/processar_cartorio.py:39`, `app/ponto/services/cartorio.py:2159`.

A impressão é comparada antes da composição e da guarda K6. Se a impressão legada continuar igual, o lote padrão pula uma célula com CSF. O mesmo vale se mudar apenas K6 durante a invalidação de um TXT. O ORM novo força o julgamento, e a memória semeia uma impressão diferente. O alcance em produção é **[nao verificado]**. `app/ponto/services/cartorio.py:165`, `app/ponto/services/cartorio.py:504`, `app/ponto/services/cartorio.py:1489`, `app/ponto/services/cartorio.py:1504`, `app/ponto/services/cartorio.py:1561`, `app/ponto/management/commands/processar_cartorio.py:65`, `app/ponto/tests/test_csf_turno_sem_marcos.py:119`, `app/ponto/tests/test_adesao_cartorio_memoria.py:390`.

## 29/11 19:38 · sessao a03121cce769 · - · - · origem=Ronald (tmux)

**(d) FILA.** A memória da c14 e a escrita paralela saíram. B5.3b e O222 reabrem o corpo com nova leitura de adesão e chamados, sem composição de CSF. As filas saem no `finally`. A exceção herdada é o ramo sem adesão, que grava protestos vazios e conserva `cods` da primeira passada, embora a fábrica leia esse mapa e o contrato diga que a última passada vence. O teste afirma a divergência. `app/ponto/services/cartorio.py:1041`, `app/ponto/services/cartorio.py:1092`, `app/ponto/services/cartorio.py:1105`, `app/ponto/services/cartorio.py:1150`, `app/ponto/services/cartorio.py:1171`, `app/ponto/services/cartorio.py:1247`, `app/ponto/services/cartorio.py:1367`, `app/ponto/services/cartorio.py:1396`, `app/ponto/tests/test_adesao_cartorio_memoria.py:550`.

**(d) FILA.** A guarda larga consulta todas as perguntas ligadas à célula, reúne os dias pelo F6, acrescenta o dia da célula e pergunta ao veto K6. A guarda protege a composição. O gate ordinário ignora a pergunta de competência entregue e o fecho pode relavrar S2 com destino direto. Depois da segunda lavra, o consumidor pode carimbar o legado ligado à célula de novembro. Os testes especificam esses alcances. Execução ORM e efeitos em produção [nao verificado]. `app/ponto/services/cartorio.py:1574`, `app/chamados/services/fio.py:1471`, `app/chamados/services/fio.py:1502`, `app/chamados/models.py:315`, `app/chamados/models.py:384`, `app/chamados/reconciliador.py:1524`, `app/ponto/tests/test_csf_turno_sem_marcos.py:263`, `app/ponto/tests/test_csf_turno_sem_marcos.py:428`.

**(d) BLOQUEIA quanto ao contrato preexistente F5.** A base do `ato_em` da ressuscitação tinha borda de escrita sob trava. Agora o cartório fornece seu instante de entrada como base, inclusive quando anterior à aquisição da trava. O máximo com o último ato ainda preserva a ordem da sequência. `app/ponto/services/cartorio.py:1801`, `app/chamados/models.py:1716`, `app/chamados/models.py:1727`, `app/chamados/models.py:1733`, `app/chamados/models.py:4741`.

**(f) SEM ACHADO.** Executei os dois selos AST reais com `unittest.TestCase` e `python3 -B`, sem ORM. Confirmam zero referências produtivas ao coletor, duas portas do sentinela/julgador, três leitores de F6 e seis chamadores de `registrar_retencao` sem `alvo`. A chamada nova do cartório só lê F6 e K6. Os quatro abridores de cerca continuam nos atos existentes. `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:645`, `app/ponto/services/cartorio.py:1574`, `app/chamados/reconciliador.py:592`, `app/chamados/reconciliador.py:1820`, `app/chamados/services/disputa_emissao.py:2017`, `app/chamados/services/becos.py:67`.

## 29/11 19:35 · sessao 1ea92f9ee91c · PISTA3-NA-ESTEIRA · leitura · origem=Code

## PISTA3-NA-ESTEIRA | dossiê de leitura

**O pouso inteiro precisa entrar na seleção da pista3 e só retornar verde de pouso depois de certificado. O pre-push precisa enviar o `PUSH_SHA` à mesma rota para rodar o arsenal CI, com a execução local disponível pela trava.** O ponto de integração é a rota em `suite.sh`. A prova de pouso já tem um juiz em `pista_certifica.sh`, que recebe o SHA esperado, o log e o recibo bruto do job. (`bin/suite.sh:441–508`, `bin/pista_certifica.sh:13–29`, `bin/pre-push.sh:27–42`, `bin/pre-push.sh:159–199`)

### 1. Mapa e mudanças

| Sítio | Comportamento da cópia e mudança necessária |
|---|---|
| **Entrada do pouso** | `_GUARDA_MOTIVO` já aceita `pouso <OBRA>` e `pre-opus <OBRA>`. `_suite_inteira` olha a seleção efetiva, inclusive um `--only` que cubra os módulos. O `if` da rota só admite recorte ou inteira `pre-opus`. A **inteira de pouso** passa direto ao executor VM, sem `ROTA VM:`. O `case pouso*` imprime essa linha no **recorte com motivo de pouso**. A mudança é incluir a inteira de pouso com `--dir` na admissão e encaminhá-la a `_rota_pista`, preservando a guarda de motivo. (`bin/suite.sh:273–308`, `bin/suite.sh:501–525`) |
| **SHA e camadas** | Na VM, o SHA só é carimbado para uma raiz Git limpa. A medida é repetida sob a trava. O Docker roda pelo ID inspecionado e registra o digest das camadas desse mesmo ID. A rota atual da pista3 pode publicar uma foto sintética do `app/` sujo e confere o SHA no cabeçalho do recibo. Para pouso, exigir o commit exato e conferir o `AMBIENTE sha=` do log e as camadas contra a VM, pelo certificador. (`bin/suite.sh:109–149`, `bin/suite.sh:418–454`, `bin/suite.sh:459–479`, `bin/suite.sh:548–570`, `bin/pista_certifica.sh:41–60`) |
| **Inteira certificada** | A rota atual valida id, SHA, rc, `oom=0` e `Ran`/`OK` no log. O certificador também exige o mesmo `AMBIENTE job=`, todas as `LABELS` uma vez, sem seleção extra, e `Ran = Found − QUARENTENA-PODADO`. Ele recebe arquivos e independe do host. A integração precisa passar o log e o `espera` brutos, antes do prefixo `RECIBO PISTA:`. O `--only` do pedido SSH e o argv do Django são pontos distintos. O juiz lê o argv efetivo no log. Postgres, settings e `--parallel` ficam fora dos critérios do certificador. (`bin/suite.sh:441–499`, `bin/pista_certifica.sh:9–29`, `bin/pista_certifica.sh:51–100`, `app/core/tests/test_ambiente_do_run.py:43–56`) |
| **Staticfiles** | A VM consulta `arvore_do_push.sh --montagem`. Se o `app/staticfiles` da raiz da porta existe e está vazio, recusa. Se existe e tem arquivos, monta `:ro`. O `git archive` e a foto Git não fornecem a saída de `collectstatic`. A rota cliente da pista3 não confere o manifest nem a montagem remota. O BACKLOG registra staticfiles pelo manifest como pendência. Implementação e paridade no runner remoto **[nao verificado]**. (`bin/arvore_do_push.sh:28–56`, `bin/arvore_do_push.sh:94–118`, `bin/suite.sh:371–374`, `bin/suite.sh:418–446`, `app/docs/BACKLOG.md:2223`) |
| **Pre-push** | O hook lê o stdin do Git, resolve o `PUSH_SHA` e extrai o `app/` daquele commit por `git archive`. Chama Docker diretamente. Há `/tmp/regua.lock` com espera de 30 min ou trava herdada, e `trava_teste.sh` por execução local. O arsenal usa `config.settings.ci`, `LABELS` e paralelo 4. O control-plane roda `tenants` com `config.settings.teste_motor`, inclusive quando o arsenal é pulado. Para mover a **inteira**, reutilizar a rota por SHA explícito. Passar o archive atual como `--dir` cairia na VM por falta de raiz Git comum. Os portões de host e o control-plane têm suas próprias chamadas. Capacidade da pista3 para `teste_motor` **[nao verificado]**. (`bin/pre-push.sh:5–42`, `bin/pre-push.sh:76–90`, `bin/pre-push.sh:122–200`, `bin/suite.sh:355–368`, `app/config/settings/teste_motor.py:1–13`) |
| **Régua e árvore carimbada** | `regua.sh` escreve as `LABELS` e `.regua_stamp`, roda selos de host e executa a suite local na árvore viva pela trava. O pre-push só pula o arsenal com `REGUA_STATUS=OK`, `REGUA_FP` e `REGUA_ARVORE` iguais aos da árvore viva, mais `--igual "$PUSH_SHA"`. Essa última comparação cobre `.py` e `.html` de `app/`. Se o atalho for usado como prova do commit enviado, o vínculo de árvore completa precisa ser comparado com o próprio `PUSH_SHA`. O recibo da pista não alimenta o carimbo atual. (`bin/regua.sh:15–23`, `bin/regua.sh:97–103`, `bin/regua.sh:134–169`, `bin/regua.sh:180–203`, `bin/pre-push.sh:43–74`, `bin/arvore_do_push.sh:85–91`) |

### 2. Censo de escritores e leitores

- **Rota executável.** `suite.sh` escreve `ROTA VM:` em `_rota_vm` e lê a própria decisão por `_RP_VM`. Escreve `ROTA PISTA:` no aceite e no fim, e `RECIBO PISTA:` ao exibir a resposta de `espera`. O leitor do recibo **bruto** na rota é `_rota_pista`. O outro leitor do formato bruto é `pista_certifica.sh`, chamado à parte. `volta_intermediaria.sh` registra o stdout e decide pelo rc. (`bin/suite.sh:344–347`, `bin/suite.sh:446–508`, `bin/pista_certifica.sh:22–29`, `bin/pista_certifica.sh:51–60`, `bin/volta_intermediaria.sh:32–51`)
- **Deploy, commit e hooks.** `deploy.sh` tem portões de auth e sombra, prova de publicação e carimbo próprio. `commit_msg.sh` julga a árvore do índice com B3 e LEI-AKITA. Nessas portas, o código não consulta `ROTA PISTA:` nem `RECIBO PISTA:`. `bin/hooks.sh` instala o wrapper que delega para `bin/pre-push.sh`. A cópia em `app/core/hooks/pre-push.sh` tem execução local própria. Qual hook está instalado no ambiente real **[nao verificado]**. (`bin/deploy.sh:120–167`, `bin/deploy.sh:426–448`, `bin/commit_msg.sh:19–45`, `bin/hooks.sh:57–72`, `app/core/hooks/pre-push.sh:54–89`)
- **Disjuntor.** A regra de espera reconhece `ssh pista espera`, com exceção para coleta redirecionada a arquivo. O polling reconhece `ssh pista estado`. Ambos casam `pista` literalmente. É um leitor do comando, sem leitura do texto do recibo. O RELATO registra essa lacuna no dossiê antigo do pool. (`bin/disjuntor.py:2152–2159`, `bin/disjuntor.py:2347–2354`, `bin/disjuntor.py:2373–2389`, `app/docs/RELATO.md:15129`, `app/docs/RELATO.md:16125`)
- **Selos que fixam a rota.** `test_suite_rota_pista.sh` exige que a inteira de pouso vá à trava sem SSH, e que o recorte com motivo `pouso` imprima `ROTA VM:` e vá à trava. O mutante `pouso_vai_a_pista` fixa o segundo caso. O mesmo selo lê os três prefixos e cobre sucesso, recusa e falha após aceite. Para a nova inteira, o caso precisa provar pedido, recibo, certificação e fallback pelos efeitos. (`bin/tests/test_suite_rota_pista.sh:152–195`, `bin/tests/test_suite_rota_pista.sh:223–226`, `bin/tests/test_suite_rota_pista.sh:288–338`, `bin/tests/test_suite_rota_pista.sh:391–399`, `bin/tests/test_suite_rota_pista.sh:442–446`)
- **Selos vizinhos.** `test_suite_motivo.sh` exige trava para `pouso` **sem `--dir`**. `test_rm_com_guarda.sh` usa pouso com `--dir` para exercitar a VM, inclusive limpeza, rc e concorrência. `test_suite_sh.sh` cobra a porta canônica, a trava e o carimbo de ambiente. Para o hook, os selos cobram SHA enviado, montagem, rc do processo e reaproveitamento da régua. (`bin/tests/test_suite_motivo.sh:58–77`, `bin/tests/test_rm_com_guarda.sh:151–184`, `bin/tests/test_rm_com_guarda.sh:234–253`, `bin/tests/test_suite_sh.sh:33–87`, `bin/tests/test_prepush_testa_o_commit.sh:59–99`, `bin/tests/test_prepush_veredito_e_o_rc.sh:60–68`, `bin/tests/test_suite_uma_vez_por_arvore.sh:77–86`)
- **Prosa.** `CLAUDE.md` §3 põe inteira de pouso e pre-push na VM, descreve o fallback e documenta a certificação em separado. `MODO-CHAT-CODEX.md` já anuncia pista3 para aquele comando, em divergência com a cópia executável. A decisão anterior aparece também no contrato do RELATO, no registro de SUITE-ROTEIA-F2 e na regra histórica de pouso/push da VM. Esses são os pontos a reconciliar com a rota efetiva. (`CLAUDE.md:95–110`, `CLAUDE.md:122–131`, `app/docs/MODO-CHAT-CODEX.md:53–57`, `app/docs/RELATO.md:345–350`, `app/docs/BACKLOG.md:2276`, `app/docs/BACKLOG.md:2483`, `app/docs/GRADE-MESTRA.md:481`, `app/docs/CORTES.md:567`)

### 3. Lista fechada

- **Diretos:** `bin/pre-push.sh`, `bin/pista_certifica.sh`, `bin/deploy.sh`, `bin/commit_msg.sh`, `bin/hooks.sh`, `bin/disjuntor.py` e o próprio `bin/codex_pergunta.sh`. `bin/suite.sh`, `bin/regua.sh`, `bin/arvore_do_push.sh`, `bin/recursos.sh` e `bin/trava_teste.sh` estão fora da lista nominal. `CLAUDE.md` tem proibição própria no inventário. (`bin/codex_pergunta.sh:263–285`)
- **Selos fechados pelo texto:** `test_suite_rota_pista.sh` entra **pelo comentário da fixture que nomeia `pista_certifica.sh`**. Também entram `test_pista_certifica.sh`, `test_prepush_testa_o_commit.sh`, `test_prepush_veredito_e_o_rc.sh`, `test_suite_uma_vez_por_arvore.sh`, `test_labels_fonte_unica.sh`, `test_hook_nao_e_copia.sh` e, para o disjuntor, `test_agente_no_modelo.sh`. O juiz lê o texto da cópia **e** o da base. `test_suite_motivo.sh`, `test_suite_sh.sh`, `test_rm_com_guarda.sh`, `test_montagem_vem_do_arvore_do_push.sh` e `test_trava_teste.sh` ficam fora pelo texto disponível. Classificação da versão-base **[nao verificado]**. (`bin/codex_pergunta.sh:276–285`, `bin/codex_pergunta.sh:330–340`, `bin/tests/test_suite_rota_pista.sh:79`, `bin/tests/test_pista_certifica.sh:2`, `bin/tests/test_prepush_testa_o_commit.sh:59`, `bin/tests/test_prepush_veredito_e_o_rc.sh:60`, `bin/tests/test_suite_uma_vez_por_arvore.sh:78`, `bin/tests/test_labels_fonte_unica.sh:49`, `bin/tests/test_hook_nao_e_copia.sh:4`, `bin/tests/test_agente_no_modelo.sh:7`)

### 4. Fallback VM

1. **Antes do aceite:** `ping` sem resposta válida, `estado` falho ou ilegível, fila sem medida, estimativa acima do teto e `pede` sem id válido acionam `ROTA VM:`. Também caem incompatibilidades locais, falha de foto ou de publicação da ref. O teto é **1.800 s**, reduzível por `--espera`. É uma estimativa até a vaga, calculada com duas vagas e a maior duração de até cinco jobs concluídos. Um id válido conta como aceite mesmo se o SSH devolver rc diferente de zero. (`bin/suite.sh:352–450`)
2. **Depois do aceite:** rc 71 cai na VM apenas como recusa sem execução. Com cabeçalho, ele precisa ser do id/SHA pedido, com rc concordante e sem `imagem=`, `Ran` ou veredito. Sem cabeçalho, o rc 71 precisa vir sem esses sinais e sem qualquer linha `id=`. Transporte perdido ou prova inconsistente dá `ERRO-INFRA PISTA` rc 71. Job com recibo e falha conserva o veredito do job. (`bin/suite.sh:459–499`)
3. **Para pouso:** a nova admissão usa esses mesmos caminhos de queda e a trava local. Se a pista executar, o verde de rota ainda precisa da certificação. O `rc 1` do certificador declara que aquela rodada não certifica e aponta a VM para a suite de pouso. Uma falha de teste comprovada continua sendo falha, com a exceção de repetição do smoke prevista no aval. Uma queda de transporte com job possivelmente em voo continua sendo infra no código atual. Prova remota de cancelamento ou término nesse caso **[nao verificado]**. (`bin/suite.sh:469–508`, `bin/suite.sh:559–570`, `bin/pista_certifica.sh:94–100`, `pista3_pouso_na_frente_2911_1935.txt:1`)

### 5. Chromium até a correção

- **Falha identificada:** `core.tests.test_smoke_clique_feriado_vira_trabalho.SmokeCliqueFeriadoViraTrabalhoTest.test_MORDE_gatilho_ausente`. O BACKLOG registra duas saídas antecipadas do Chromium na pista3 e passagem na pista 2 com o mesmo código de app. O teste espera a mensagem do mutante de gatilho ausente. A saída prematura é detectada no instrumento Node e o teste exige rc, saída e medição. A classe tem dez testes, incluindo clique nas duas cascas, histórico HTMX, rolagem do drawer e os mutantes. Outros smokes com dependência de staticfiles estão documentados em `quadro_setores_api` e `wizard_preview`. Causa da saída na pista3 **[nao verificado]**. (`app/docs/BACKLOG.md:2704`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–625`, `app/core/tests/smoke_feriado_chromium.js:18–41`, `bin/arvore_do_push.sh:104–109`)
- **Caminho temporário com o juiz atual:** repetir a inteira no **mesmo SHA**, mantendo a prova de cada tentativa. Também dá para repetir o módulo na VM pela trava: `--dir <copia> --only core.tests.test_smoke_clique_feriado_vira_trabalho -- --verbosity 2` usa uma flag aceita localmente que força `ROTA VM:` na rota atual. Esse recorte serve para julgar o smoke. Para liberar o pouso, usar uma inteira verde certificada na pista3 ou a inteira verde na VM. O certificador atual exige uma execução inteira com rc 0 e não soma um recorte verde da VM a uma inteira vermelha da pista3. (`bin/suite.sh:233–249`, `bin/suite.sh:352–356`, `bin/suite.sh:559–570`, `bin/pista_certifica.sh:51–60`, `bin/pista_certifica.sh:67–100`, `pista3_pouso_na_frente_2911_1935.txt:1`)

### 6. Perguntas de lei

**0 para abrir a fatia descrita** com pista3 primeiro, fallback VM pela regra existente, certificação da inteira e repetição do smoke no mesmo SHA. O dossiê anterior registrou quatro questões para o **pool de dois hosts**. O aval fornecido agenda a fatia de **pouso + pre-push** na próxima vaga de opus, à frente de ENXUTO-2 e ACORDA c5, preserva a L097 em curso e pede o recibo e o tempo da próxima inteira ao lado do tempo da VM no RELATO. (`app/docs/RELATO.md:16125`, `bin/suite.sh:379–416`, `bin/suite.sh:469–508`, `bin/pista_certifica.sh:94–100`, `pista3_pouso_na_frente_2911_1935.txt:1`)

A cópia traz o ponteiro da ORDEM-VIVA em `2911-1700`. O texto-base `2911-1910`, a aplicação da troca no mesmo commit, o estado atual da L097 e a próxima inteira com recibo ficam **[nao verificado]**. (`app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:1940`, `pista3_pouso_na_frente_2911_1935.txt:1`)

## 29/11 19:33 · sessao 1803ebe26dae · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei a c16 sobre `6c76be40d298e10135c84ed5f52fd9770a684704`. O cartório passa `hoje` e `agora` do candidato à impressão, ao E2, ao gate, ao carimbo de estado e à S2. O avulso deriva o dia civil e compara o fim do turno pelo mesmo instante. A guarda interina continua usando `dias_das_perguntas` e `veto_de_competencia`. O diff tem **zero `except` novos** e alterações só em `app/`. `app/ponto/services/cartorio.py:985`, `app/ponto/services/cartorio.py:1069`, `app/ponto/services/cartorio.py:1480`, `app/ponto/services/cartorio.py:1575`, `app/ponto/services/cartorio.py:2151`, `app/chamados/models.py:256`, `app/chamados/veredito_lavrado.py:254`

### RED → mutante

| RED | Motivo da falha na c15 e mutante |
|---|---|
| **Relógio · avulso** | A c15 descarta a célula como futura. Repor `localdate()` sem argumento ou comparar o fim do turno com `_tz.now()` reproduz a falha. Executei a base e os dois mutantes em memória. `app/ponto/tests/test_adesao_cartorio_memoria.py:273` |
| **Relógio · impressão** | A materialização futura tira o fio da impressão na c15, embora o candidato ainda veja a pergunta viva. O mutante omite `hoje` e `agora` da chamada a `fio_vivo`. Base e mutante deram `fio=0` onde o RED exige `1`. `app/ponto/tests/test_adesao_cartorio_memoria.py:296`, `app/ponto/services/cartorio.py:1480` |
| **Relógio · S2** | A c15 perde a testemunha no instante recebido. Omitir o par na chamada ao juiz faz a lavra voltar a `nao`. Repor `timezone.now()` em `julgado_em` grava a hora da máquina. Executei a base e os dois mutantes em memória. `app/ponto/tests/test_adesao_cartorio_memoria.py:300`, `app/chamados/veredito_lavrado.py:264` |
| **Relógio · ato ORM** | Com a máquina 35 dias à frente, exige o mesmo par no candidato, na impressão, no E2 e no gate, além de `materializada_em`, `resolvido_em` e `julgado_em` no instante do ato. Mutantes para a pista: omitir o par no E2 ou no gate, omitir `quando` no E2 ou repor `_tz.now()` em `resolvido_em`. `app/ponto/tests/test_csf_turno_sem_marcos.py:236` [nao verificado] |
| **R1/R3 · segunda lavra e consumo** | Com o relógio da máquina na véspera, a c15 pula a segunda lavra. O mutante repõe `localdate()` na borda. Para o consumo, o mutante exclui do E2 as perguntas sem destino direto. O RED exige IDs novos processados e o carimbo `celula_absolveu` na pergunta legada ligada à célula de novembro. A foto da célula, chamado, pergunta, TXT e retrato de setembro é conferida após o consumo. `app/ponto/tests/test_csf_turno_sem_marcos.py:408`, `app/ponto/tests/test_csf_turno_sem_marcos.py:430`, `app/chamados/reconciliador.py:749` [nao verificado] |
| **R6 · fecho ordinário** | A disputa da fixture tem uma única pergunta com destino direto. O RED exige o fecho ordinário, a segunda passada em `concorde` e a relavra S2 no instante do ato. A c15 usaria a hora da máquina nos carimbos. Mutantes para a pista: retirar a transição do ramo ordinário ou voltar a ler a hora da máquina na S2. `app/ponto/tests/test_csf_turno_sem_marcos.py:263`, `app/ponto/services/cartorio.py:1696`, `app/chamados/veredito_lavrado.py:274` [nao verificado] |

**Rodado sem banco.** Passaram 143 testes de adesão e impressão, regressões E3, alcance e fecho E4B, e catracas O168 e E1, com dublês mínimos nas bordas que importam Django. Passaram também os dois testes AST da espinha desligada. `git diff --check` passou. `app/ponto/tests/test_adesao_cartorio_memoria.py:190`, `app/ponto/tests/test_e3_nb_impressao_memoria.py:187`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:21`, `app/chamados/tests/test_e4b_classe_e_memoria.py:43`, `app/chamados/tests/test_e4b_c12_memoria.py:31`, `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:169`, `app/chamados/tests/test_e1_v7_catracas.py:385`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:614`

**Pista.** O módulo ORM inteiro fica para a pista, incluindo R-relógio, R1/R3, R6 e os REDs anteriores desse módulo. A tentativa local parou no import de `django.contrib`. A execução ORM, a mordida dos mutantes ORM e os efeitos em produção ficam **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:5`

### Quem escreve e quem lê

| Campos | Escritor → leitor |
|---|---|
| `hoje`, `agora`, `quando` | Lote e avulso fornecem o par → candidato, impressão, E2, gate e S2. Os receivers síncronos reutilizam o instante já disponível durante o julgamento. `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:2157`, `app/ponto/services/cartorio.py:1480`, `app/chamados/reconciliador.py:696`, `app/chamados/signals.py:43`, `app/chamados/signals.py:119`, `app/chamados/signals.py:171` |
| `status_local`, `resolvido_em`, `via_encerramento`, `urgencia`, `urgencia_original`, `atualizado_em` | `_gravar_estado` e o ritual de urgência escrevem a transição. `atualizado_em` é `auto_now`. Gate, cartório e S143 leem o estado. `app/chamados/models.py:80`, `app/chamados/models.py:240`, `app/chamados/models.py:481`, `app/chamados/models.py:766`, `app/ponto/services/cartorio.py:1491`, `app/chamados/signals.py:97` |
| `chamado_destino_id`, `data_evento`, `celula_id`, `motivo`, `conversa`, `tipo_resposta` | Nascimento, costura e porta do dia do fato escrevem os vínculos e a identidade → C6, gate, guarda e E2. `app/chamados/models.py:3087`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1086`, `app/chamados/models.py:381`, `app/chamados/juizes.py:339`, `app/chamados/juizes.py:1431`, `app/ponto/services/cartorio.py:1575`, `app/chamados/reconciliador.py:749` |
| `materializada_em`, `materializada_por_id`, `via_resolucao`, `respondida_em`, `resposta_colab`, `validada_em`, `validada_por_id`, decisões e `ato_em` | Carimbo, validação, ressuscitação e `DecisaoPergunta.registrar` escrevem → projeção temporal do C6, guarda de resposta, E2 e S143. `app/chamados/models.py:3427`, `app/chamados/models.py:3483`, `app/chamados/models.py:1727`, `app/chamados/models.py:4798`, `app/chamados/services/validacao.py:711`, `app/chamados/juizes.py:1479`, `app/chamados/models.py:2018`, `app/chamados/services/disputa_emissao.py:2050` |
| `veredito_lavrado`, `julgado_em`, `janela_expira_em`; `fechada_em`, `fechada_por`, `resolucao`, `motivo_fechamento` | S2 escreve os três campos da lavra → `esta_stale` e tarefa do dia. `DisputaSupervisao.fechar` escreve o fecho → E2, Defesa 1 e S144. `app/chamados/veredito_lavrado.py:213`, `app/chamados/veredito_lavrado.py:273`, `app/chamados/services/tarefa_do_dia.py:440`, `app/chamados/models.py:2198`, `app/chamados/reconciliador.py:717`, `app/chamados/signals.py:27`, `app/chamados/signals.py:159` |
| `cods`, `ata`, `veredito`, `veredito_em`, `veredito_via`, `protestos`, status da célula, `impressao`, `julgada_em`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | Suprajuiz produz os códigos, cartório compõe a impressão e as portas da célula lavram → comparação da impressão, C6, E2 e retenção da folha. `app/ponto/supra_juiz.py:482`, `app/ponto/services/cartorio.py:1489`, `app/ponto/services/cartorio.py:1499`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1231`, `app/chamados/juizes.py:1556`, `app/folha/export.py:1422` |
| `EventoCelula.celula_id`, `colaborador_id`, `data`, `processado_em`, `tentativas`, `erro`; TXT e retrato | A porta da célula insere os eventos → o consumidor lê os pendentes e grava o resultado. `ExportacaoDominio` registra o TXT → K6 lê a vigência. O comando do retrato grava `linhas` e `lavrado_em` → R1/R3 compara a foto integral. `app/ponto/portas/celula.py:981`, `app/chamados/reconciliador.py:1398`, `app/chamados/reconciliador.py:1558`, `app/folha/models.py:174`, `app/folha/export.py:661`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/ponto/tests/test_csf_turno_sem_marcos.py:439` |

**FILA.** O consumidor de `EventoCelula`, a reconciliação acionada por batida ou pelo pai após commit, a relavra avulsa e a varredura de cluster têm bordas de produção próprias. A proteção geral da pergunta legada no escritor segue na E4C-F1-B2b. O cenário R1/R3 documenta esse limite ao exigir o efeito do consumidor depois da segunda lavra. `app/chamados/reconciliador.py:1496`, `app/chamados/reconciliador.py:1524`, `app/ponto/signals.py:220`, `app/chamados/signals.py:382`, `app/chamados/services/relavra_via.py:106`, `app/ponto/management/commands/detectar_cluster_espurio.py:81`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/ponto/tests/test_csf_turno_sem_marcos.py:430`

**Arquivos tocados**

- `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:944`, `app/ponto/services/cluster_espurio.py:176`
- `app/chamados/juizes.py:1612`, `app/chamados/models.py:213`, `app/chamados/reconciliador.py:629`, `app/chamados/signals.py:42`, `app/chamados/veredito_lavrado.py:254`
- `app/chamados/services/disputa_emissao.py:1917`, `app/chamados/services/fabrica_da_celula.py:160`, `app/chamados/services/fecho_runtime.py:147`, `app/chamados/services/fio.py:901`, `app/chamados/services/materializacao.py:2333`, `app/chamados/services/relavra_via.py:187`
- `app/ponto/tests/test_adesao_cartorio_memoria.py:273`, `app/ponto/tests/test_csf_turno_sem_marcos.py:236`, `app/chamados/tests/e4c_f5_volta3_mutantes.py:101`, `app/chamados/tests/test_e1_fila.py:558`, `app/chamados/tests/test_e4b_classe_e_memoria.py:43`, `app/chamados/tests/test_o261e_f1_porta_encerramento.py:309`

## 29/11 19:23 · sessao 823cf7a1a341 · CUSTO-DE-COORDENACAO · leitura · origem=Code

## Item (3) — CLEAR

**Hoje.** O Stop recebe `transcript_path` e chama o orçamento depois da prova do RELATO e do B4. O PreToolUse entra por `disjuntor.py pretool`, lê o payload e, numa chamada comum como `Read`, passa pelo retorno rápido de `_pretool`. Esse caminho explica por que um turno longo fica sem atualizar a medida. O anexo informa última medida às 17:10, compacts às 17:10 e 19:12 e zero disparos em 18 h. `.claude/settings.json:3`, `.claude/settings.json:62`, `bin/hook_stop_fila1.py:1642`, `bin/hook_stop_fila1.py:1684`, `bin/disjuntor.py:2446`, `bin/disjuntor.py:2512`, `b3_solta_e_clear_2911_1915.txt:1` (anexo fornecido).

**Medida e estado.** O avaliador lê a cauda de 4 MiB do JSONL e soma `input_tokens`, `cache_read_input_tokens` e `cache_creation_input_tokens` do último turno principal do assistente. O C1-PISO dispara em `tokens >= (piso + 200000) // 2`, com o piso do primeiro turno após o compact mais recente. Piso ausente ou ≥ 200 mil desliga o C1. Percentual, horas e marcos de deploy são medidas de painel. O Stop grava `ultima_medida` em `logs/sessao/orcamento_estado.json`, apenda os eventos em `orcamento.log` depois da gravação e chama o escritor de `pisos.log`. O `SessionStart` de clear ou compact grava `ultimo_clear.json`. `bin/orcamento_contexto.py:114`, `bin/orcamento_contexto.py:223`, `bin/orcamento_contexto.py:250`, `bin/orcamento_contexto.py:290`, `bin/orcamento_contexto.py:346`, `bin/hook_stop_fila1.py:915`, `bin/hook_stop_fila1.py:1089`, `bin/hook_stop_fila1.py:1269`, `.claude/settings.json:34`, `bin/marco_de_clear.py:55`.

**Ponto seguro.** O Stop registra `PENDENTE` enquanto houver espera provada, `PAREI` comum, suite/régua/push, agente de fundo sem entrega ou DIFF/apply. Em borda livre grava um `DISPARO` por ciclo. O handoff novo testemunha o fim do marco. O par handoff + `PAREI: ! CLEAR` passa novamente pela guarda e vale por 10 min. Marco novo encerra o ciclo e rearma. Sem operador, o caminho atual pede `AVISO`. A guarda de DIFF/apply tenta `flock` compartilhado sem espera em `logs/sombra.lock`, cuja trava exclusiva é tomada por `trancar_sombra`. `bin/hook_stop_fila1.py:1138`, `bin/hook_stop_fila1.py:1243`, `bin/hook_stop_fila1.py:1287`, `bin/hook_stop_fila1.py:1342`, `bin/hook_stop_fila1.py:1396`, `bin/hook_stop_fila1.py:1409`, `bin/orcamento_contexto.py:56`, `bin/disjuntor.py:415`, `bin/sombra_trava.sh:21`.

**Desenho do diff.** Chamadas admitidas da sessão principal entregam o recado em `additionalContext`, sem decisão de permissão pelo orçamento. A escolha é medir a cada 15 s por transcript enquanto o ciclo estiver estável, com uma tentativa sem espera na trava do orçamento. A queda da trava da sombra permite reexaminar imediatamente um pendente de DIFF sem reler a medida. O throttle importa porque, além da cauda, o avaliador percorre o histórico de deploy e a obtenção do piso pode ler o JSONL inteiro. No ramo que tenta armar, reservei o topo ocupado e limitei o `ps` a 250 ms. O recado remete ao handoff e ao Stop já existentes. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:436`, `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:1151`, `bin/hook_stop_fila1.py:1409`, `bin/orcamento_contexto.py:192`, `bin/orcamento_contexto.py:265`, `bin/orcamento_contexto.py:346`.

### Diff unificado

`git apply --check` retornou 0 sobre os arquivos da cópia. Os dois Python compilaram em memória e o diff acrescenta zero linhas `except`. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:1151`, `bin/hook_stop_fila1.py:1457`.

```diff
diff --git a/bin/disjuntor.py b/bin/disjuntor.py
--- a/bin/disjuntor.py
+++ b/bin/disjuntor.py
@@ -2514,2 +2514,3 @@
     cru, payload, lida = '', None, {}          # `lida`: a fila 1 desta chamada, UMA leitura (Codex ver2 #8)
+    medindo_clear = False
     try:
@@ -2532,3 +2533,16 @@
             relato_negacao(neg, payload, agora)
+        else:
+            tp = payload.get('transcript_path')
+            if isinstance(tp, str) and tp and not payload.get('agent_id'):
+                medindo_clear = True
+                from hook_stop_fila1 import _orcamento_contido
+                recado = _orcamento_contido(tp, pretool=True)
+                if recado:
+                    print(json.dumps({'hookSpecificOutput': {'hookEventName': 'PreToolUse',
+                                                             'additionalContext': 'PREPARA-CLEAR: ' + recado[1]}},
+                                     ensure_ascii=False))
     except Exception as e:                     # noqa: BLE001 -- FALHA ABERTO, salvo no ramo B3 e no CENSO
+        if medindo_clear:
+            trilha('FALHA', 'orcamento pretool (%s: %s)' % (e.__class__.__name__, e))
+            return 0
         try:
diff --git a/bin/hook_stop_fila1.py b/bin/hook_stop_fila1.py
--- a/bin/hook_stop_fila1.py
+++ b/bin/hook_stop_fila1.py
@@ -435,3 +435,3 @@
 
-def _tem_trabalho_em_curso():
+def _tem_trabalho_em_curso(timeout=10, indisponivel=False):
     """Ha suite, regua ou push RODANDO agora? -> bool [nao verificado]
@@ -443,3 +443,3 @@
 
-    FALHA PARA O LADO DE "NAO HA": se nao consigo olhar, respondo False (o ORCAMENTO entao nao adia o gatilho).
+    Se nao consigo olhar, respondo `indisponivel` (True no PreToolUse).
     """
@@ -447,5 +447,8 @@
     try:
-        _ps = subprocess.run(['ps', '-eo', 'args'], capture_output=True, text=True, timeout=10).stdout
+        _ps = subprocess.run(['ps', '-eo', 'args'], capture_output=True, text=True, timeout=timeout)
     except Exception:                                       # noqa: BLE001 -- nao pude olhar: conta
-        return False
+        return indisponivel
+    if _ps.returncode and indisponivel:
+        return True
+    _ps = _ps.stdout
     for _ln in _ps.splitlines():
@@ -916,2 +919,4 @@
 ORC_TRILHA = os.path.join(RAIZ, 'logs', 'sessao', 'orcamento.log')
+_ORC_PRETOOL_S = 15
+_DIFF_CLEAR = 'DIFF/apply em curso (logs/sombra.lock tomada)'
 _CLEAR_FORMA = 'PAREI: ! CLEAR'
@@ -1143,3 +1148,3 @@
     if DJ.diff_apply_em_curso(RAIZ):
-        return 'DIFF/apply em curso (logs/sombra.lock tomada)'
+        return _DIFF_CLEAR
     ags = DJ.agentes_sem_entrega(transcript_path) if transcript_path else None
@@ -1150,3 +1155,3 @@
 
-def _orcamento(transcript_path, backlog=None):
+def _orcamento(transcript_path, backlog=None, *, pretool=False):
     """-> None (segue o caminho de hoje) | ('libera', motivo) | ('siga', recado).
@@ -1161,2 +1166,4 @@
     if os.environ.get('ORCAMENTO_CONTEXTO') == '0':
+        if pretool:
+            return None
         # o CORTE vem antes da trava (achado 3 da volta 3): desligado nao depende de conseguir a vez. A trilha do
@@ -1176,3 +1183,3 @@
     try:
-        for _ in range(10):
+        for _ in range(1 if pretool else 10):
             try:
@@ -1181,2 +1188,4 @@
             except BlockingIOError:
+                if pretool:
+                    return None
                 time.sleep(0.1)
@@ -1185,3 +1194,3 @@
             return None
-        return _orcamento_travado(transcript_path, backlog)
+        return _orcamento_travado(transcript_path, backlog, pretool=pretool)
     finally:
@@ -1211,3 +1220,3 @@
 
-def _orcamento_travado(transcript_path, backlog=None):
+def _orcamento_travado(transcript_path, backlog=None, *, pretool=False):
     import time
@@ -1216,3 +1225,3 @@
     del _ORC_EVENTOS[:]
-    agora = time.time()                                     # a BORDA: o relogio do Stop, passado ao avaliador
+    agora = time.time()                                     # a borda da medida, sob a trava
     janela = OC.EXPIRA_CLEAR_MIN * 60
@@ -1268,9 +1277,18 @@
             est['aviso_desde'] = _av
-    # C1-PISO: o 1o Stop de cada ciclo (marco de clear ou compact novo) REGISTRA o piso antes de avaliar, entao o
-    # gatilho deste ciclo ja nasce acima dele. Uma vez por ciclo, com ou sem medida (o 2o Stop nao e o 1o).
-    # So no Stop que VIU o marco novo (piso_pendente): o estado que ja estava no ciclo ao instalar nao registra o
-    # meio do ciclo como piso.
+    medir = True
+    if pretool and est.get('pretool_transcript') == transcript_path and not _ORC_EVENTOS:
+        ultima = est.get('ultima_medida')
+        hora = ultima.get('hora') if isinstance(ultima, dict) else None
+        if isinstance(hora, (int, float)) and 0 <= agora - hora < _ORC_PRETOOL_S:
+            if not (est.get('pendente') and est.get('pendente_diff')):
+                return None
+            import disjuntor as DJ
+            if DJ.diff_apply_em_curso(RAIZ):
+                return None
+            medir = False                   # a trava da sombra caiu: reexamina o pendente sem medir de novo
+    # C1-PISO: a primeira borda capaz de medir o piso do ciclo registra-o antes de avaliar.
+    # A pendencia so nasce ao ver um marco novo, nunca ao instalar no meio do ciclo.
     if marco and est.get('piso_pendente'):
         # o PISO e o 1o TURNO do assistente depois do marco (definicao Ronald 23:4x), nao este Stop. A pendencia so
-        # se consome quando MEDIU (P18): Stop sem o 1o turno ainda (ou sem usage) espera o Stop seguinte
+        # se consome quando MEDIU (P18): sem o 1o turno ou sem usage, espera a proxima borda
         _tk = OC.piso_do_ciclo(transcript_path, marco['origem'])
@@ -1280,6 +1298,15 @@
             _orc_evento('PISO', '%s %d tokens no 1o turno do ciclo' % (marco['origem'], _tk))
-    gatilho, motivo, med = OC.avaliar(RAIZ, transcript_path, agora, marco=marco)
-    est['ultima_medida'] = dict(med.get('contexto') or {}, hora=agora, base=med.get('base'),
-                                base_epoch=med.get('base_epoch'), gatilho=med.get('gatilho'),
-                                gatilho_motivo=med.get('gatilho_motivo'))
+    gatilho, motivo = False, ''
+    if medir:
+        gatilho, motivo, med = OC.avaliar(RAIZ, transcript_path, agora, marco=marco)
+        est['ultima_medida'] = dict(med.get('contexto') or {}, hora=agora, base=med.get('base'),
+                                    base_epoch=med.get('base_epoch'), gatilho=med.get('gatilho'),
+                                    gatilho_motivo=med.get('gatilho_motivo'))
+    if pretool:
+        est['pretool_transcript'] = transcript_path
+        if est.get('disparo') or (est.get('piso_pendente') and (marco or {}).get('origem') == 'compact'):
+            _orc_salva(est)
+            return None
+        return _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, None, pretool=True)
+    est.pop('pretool_transcript', None)
     linha = _linha_do_topo() or ''
@@ -1408,3 +1435,7 @@
         return None
-    # PENDENTE SOBREVIVE ate o 1o Stop sem produtor (achado 3 do Codex): o gatilho registrado durante a espera
+    return _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, fora)
+
+
+def _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, fora, *, pretool=False):
+    # PENDENTE SOBREVIVE ate a primeira borda livre: o gatilho registrado durante a espera
     # entra quando a espera acaba, mesmo que a medida de agora tenha caido abaixo do limiar.
@@ -1418,8 +1449,22 @@
     # (`_tem_trabalho_em_curso`; achado 4 do Codex). Libera ou segue como hoje e
-    # registra PENDENTE; o PREPARA-CLEAR entra no 1o Stop em que nenhum vale.
-    _declarou, _sem, _lin = _esperando_uma_vez()
-    _quem = ('ESPERANDO com prova' if (_declarou and not _sem) else
-             'PAREI comum' if _relato_parou(_texto_do(backlog)) else
-             'suite/regua/push em curso' if _tem_trabalho_em_curso() else [nao verificado]
-             _guarda_clear(transcript_path))
+    # registra PENDENTE; o PREPARA-CLEAR entra na primeira borda livre.
+    if pretool:
+        import disjuntor as DJ
+        _quem = _guarda_clear(transcript_path)
+        if not _quem:
+            topo = _topo()
+            if (topo is None or topo[0]
+                    or (topo[1] and topo[1][0].startswith(('ESPERANDO:', 'PAREI:', 'lei:', '!:')))):
+                _quem = 'topo reservado ou ilegivel'  # nao consome a prova de mtime que cabe ao Stop
+            elif _tem_trabalho_em_curso(timeout=0.25, indisponivel=True):
+                _quem = 'suite/regua/push em curso ou sem prova de ociosidade' [nao verificado]
+            elif DJ.diff_apply_em_curso(RAIZ):
+                _quem = _DIFF_CLEAR
+        est['pendente_diff'] = _quem == _DIFF_CLEAR
+    else:
+        _declarou, _sem, _lin = _esperando_uma_vez()
+        _quem = ('ESPERANDO com prova' if (_declarou and not _sem) else
+                 'PAREI comum' if _relato_parou(_texto_do(backlog)) else
+                 'suite/regua/push em curso' if _tem_trabalho_em_curso() else [nao verificado]
+                 _guarda_clear(transcript_path))
     if _quem:
@@ -1427,3 +1472,3 @@
             est['pendente'] = motivo
-            _orc_evento('PENDENTE', '%s; o gatilho espera o 1o Stop sem ele (%s)' % (_quem, motivo))
+            _orc_evento('PENDENTE', '%s; o gatilho espera uma borda livre (%s)' % (_quem, motivo))
         _orc_salva(est)
@@ -1434,3 +1479,7 @@
     est.pop('pendente', None)
+    est.pop('pendente_diff', None)
     _orc_evento('DISPARO', motivo)
+    if pretool:
+        import orcamento_contexto as OC
+        fora = OC.janela_ausente(transcript_path, agora, hora_local=_hora_do_selo())
     if fora:
@@ -1456,6 +1505,6 @@
 
-def _orcamento_contido(transcript_path, backlog=None):
+def _orcamento_contido(transcript_path, backlog=None, *, pretool=False):
     """O ORCAMENTO nunca derruba nem abre a porta por bug proprio: excecao -> trilha + caminho de hoje."""
     try:
-        return _orcamento(transcript_path, backlog)
+        return _orcamento(transcript_path, backlog, pretool=pretool)
     except Exception as e:                                  # noqa: BLE001
@@ -1465,2 +1514,4 @@
         _orc_trilha('FALHA', 'orcamento falhou (%s: %s); caminho de hoje (AVISO)' % (e.__class__.__name__, e))
+        if pretool:
+            return None
         # P14 (volta FINAL): o `PAREI: ! CLEAR` nao e PAREI generico (`_relato_parou` o exclui), entao com o orcamento
```

### Selo proposto — `bin/tests/test_clear_sem_stop.sh`

**RED e mutante.** Em memória, a base e o mutante `recado = None` no lugar de `recado = _orcamento_contido(tp, pretool=True)` falharam por falta de medida. O diff mediu 150 mil, segurou `PENDENTE` com a trava simulada, disparou uma vez ao soltá-la e adiou o `PAREI` no Stop com a trava novamente tomada. O selo abaixo passou na checagem de sintaxe. A execução dele com `flock` real ficou [nao verificado]. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:1358`, `bin/hook_stop_fila1.py:1409`, `bin/tests/test_disjuntor.sh:218`.

```bash
#!/usr/bin/env bash
set -euo pipefail
python3 -B - "${1:-$(cd "$(dirname "$0")/../.." && pwd)}" <<'PY'
import datetime, fcntl, json, os, pathlib, subprocess, sys, tempfile, time

hook = pathlib.Path(sys.argv[1]).resolve() / 'bin' / 'disjuntor.py'
with tempfile.TemporaryDirectory() as tmp:
    raiz = pathlib.Path(tmp)
    sessao = raiz / 'logs/sessao'
    docs = raiz / 'app/docs'
    sessao.mkdir(parents=True)
    docs.mkdir(parents=True)
    relato = docs / 'RELATO.md'
    relato.write_text('# RELATO\n\nTopo neutro\n')
    ps = raiz / 'ps'
    ps.write_text('#!/bin/sh\nexit 0\n')
    ps.chmod(0o700)
    env = dict(os.environ, PATH=f"{raiz}:{os.environ['PATH']}", HOOK_STOP_RAIZ=tmp,
               HOOK_STOP_HORA_LOCAL='12', ORCAMENTO_CONTEXTO='1')
    (sessao / 'ultimo_clear.json').write_text(json.dumps(
        dict(hora=time.time(), origem='compact', session_id='selo')))
    fala = datetime.datetime.now(datetime.timezone.utc).isoformat()
    tp = raiz / 'principal.jsonl'
    linhas = [dict(type='system', subtype='compact_boundary')]
    for tokens in (100_000, 150_000):
        linhas.append(dict(type='assistant', message=dict(model='claude-opus-5-5',
                                                           usage=dict(input_tokens=tokens))))
    linhas.append(dict(type='user', timestamp=fala, message=dict(content='aval de selo')))
    tp.write_text(''.join(json.dumps(e) + '\n' for e in linhas))
    payload = json.dumps(dict(tool_name='Read', tool_input=dict(file_path=str(relato)),
                              session_id='selo', transcript_path=str(tp)))
    estado = sessao / 'orcamento_estado.json'

    def pretool():
        r = subprocess.run([sys.executable, '-B', str(hook), 'pretool'], input=payload,
                           env=env, text=True, capture_output=True, check=True)
        return json.loads(r.stdout or '{}').get('hookSpecificOutput', {})

    with (raiz / 'logs/sombra.lock').open('w') as trava:
        fcntl.flock(trava, fcntl.LOCK_EX | fcntl.LOCK_NB)
        assert pretool() == {}, 'CLEAR_SEM_STOP: recado ou deny durante DIFF'
        est = json.loads(estado.read_text()) if estado.exists() else {}
        medida = est.get('ultima_medida', {})
        assert medida.get('tokens') == 150_000, 'CLEAR_SEM_STOP: sem medida PreToolUse'
        assert medida['gatilho'] == 150_000 and est.get('pendente') and not est.get('disparo')
    out = pretool()
    assert 'PREPARA-CLEAR' in out.get('additionalContext', '') and 'permissionDecision' not in out
    assert json.loads(estado.read_text()).get('disparo') and pretool() == {}
    assert 'PAREI:' not in relato.read_text() and not (docs / 'HANDOFF-SESSAO.md').exists()
    trilha = (sessao / 'orcamento.log').read_text()
    assert trilha.count(' DISPARO ') == 1 and ' CLEAR-LIBERA ' not in trilha
PY
```

### Leitores e limite da prova

- **Estado direto.** O Stop relê JSON e marco sob a trava. `gerar_estado.py` chama `orcamento_contexto.ler` para o painel e `disjuntor.ler` para a última medida, pisos e eventos `ATENDIDO`/`CLEAR-NOITE`. `bin/hook_stop_fila1.py:1174`, `bin/hook_stop_fila1.py:1219`, `bin/gerar_estado.py:288`, `bin/orcamento_contexto.py:377`, `bin/disjuntor.py:2588`, `bin/disjuntor.py:2640`.
- **Handoff e tmux.** O handoff lê o topo do RELATO e a trava da sombra. O `keepalive.sh` lê o painel. O registro do vigia tmux o marca congelado. O registro do `clear_auto` descreve consumo do topo `PAREI: ! CLEAR` com a sessão parada e relata uma execução com jobs destacados. `bin/handoff_sessao.sh:94`, `bin/handoff_sessao.sh:267`, `bin/keepalive.sh:5`, `app/docs/CORTES.json:2398`, `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:47`.
- **Limite importante.** Com um `PAREI ! CLEAR` já no topo e a mesma guarda ainda ativa, o Stop manda retirar a linha uma vez. Na repetição, devolve ao fluxo comum. A proteção ponta a ponta nesse caso depende da guarda do executor externo. `bin/hook_stop_fila1.py:1358`, `bin/hook_stop_fila1.py:1693`, `bin/hook_stop_fila1.py:1719`, `app/docs/PROMPTS.md:3275`.

**[nao verificado]** SHA por metadados Git dessa cópia, custo em produção, entrega de `additionalContext` pelo harness, execução do selo de host e rechecagem de DIFF/apply pelo `clear_auto` no instante do `/clear`.

## 29/11 19:21 · sessao 1cf5d9dfd28d · E4C-F8 · leitura · origem=Code

## 1. Mapa — E4C-F8

**3 de 9 unidades já leem o instante da resposta pelo ato: U3, U7 e U8. U6 migrou o juiz, mas seu pré-filtro ainda lê a coluna. O saldo de migração está em U1, U2 e U6.** U4 conserva a via. U5 e U9 já usam o texto corrente exigido pelo corte. `app/ponto/services/cartorio.py:1690`, `app/colaboradores/services/ficha.py:169`, `app/folha/previa.py:139`, `app/colaboradores/services/calendario.py:498`, `app/chamados/juizes.py:1679`, `app/docs/CORTES.md:587`.

| Unidade | Leitura hoje | Quem chama ou consome |
|---|---|---|
| **U1** `procedencia` | Validação e materialização, ambas por autor e instante da coluna. Falta a validação pelo ato. `app/ponto/services/procedencia_batida.py:69` | Calendário, espelho e PDF. `app/colaboradores/services/calendario.py:651`, `app/ponto/services/espelho.py:770`, `app/relatorios/pdf_espelho.py:956` |
| **U2** `fila_flip_recusas` | Via, motivo técnico e corte de dias pela coluna de validação. Falta o instante vigente de validação. `app/ponto/services/flip_auto.py:126` | `fila_flip` → `avaliar_fila` → tela e cron. O cron com `--apply` chega a `flip_tipo`. `app/ponto/services/flip_auto.py:148`, `app/ponto/services/flip_auto.py:268`, `app/ponto/views.py:3510`, `app/config/crons.py:707`, `app/ponto/management/commands/flip_automatico.py:68` |
| **U3** `_tem_resposta_do_colab` | C21 sobre `DecisaoPergunta.composta`, já migrada. `app/ponto/services/cartorio.py:1690` | Isenção no laço e no dedup C8. `app/ponto/services/cartorio.py:1703`, `app/ponto/services/cartorio.py:1720` |
| **U4** FIO-DUP | `via_resolucao == duplicata`, exceção A06. `app/ponto/services/cartorio.py:1705`, `app/docs/BACKLOG.md:2415` | Cartório → `transicionar_com_pauta` → `reconciliar`. `app/ponto/services/cartorio.py:1706`, `app/chamados/services/fecho_runtime.py:146` |
| **U5** `fechar_o_fio_do_dia` | `q_vivas` seleciona, C6 confirma sob trava. SILÊNCIO usa texto corrente e instante do carimbo do mesmo ato. `app/ponto/services/veredito_celula.py:180`, `app/ponto/services/veredito_celula.py:189`, `app/ponto/services/veredito_celula.py:200` | Veredito, declaração do dia e validação. `app/ponto/services/veredito_celula.py:352`, `app/ponto/services/declarar_dia.py:206`, `app/chamados/services/validacao.py:577` |
| **U6** `contexto_calendario` | C21 em SQL lê as duas colunas. C6 lê o ato com `agora`. Falta julgar a **resposta** no mesmo horizonte antes de bloquear Resolver dia. `app/colaboradores/services/calendario.py:498`, `app/colaboradores/services/calendario.py:774`, `app/chamados/juizes.py:1486`, `app/chamados/juizes.py:1502`, `app/chamados/juizes.py:1679` | Tela, drawer, relatório de furos, ponto e carga da tarefa. `app/colaboradores/views.py:2018`, `app/colaboradores/services/drawer.py:123`, `app/relatorios/furos.py:164`, `app/ponto/views.py:3624`, `app/chamados/services/tarefa_do_dia.py:758` |
| **U7** `ficha_do_colab` | Sem veredito e sem resposta pela composta. Entrega contagens e ações. `app/colaboradores/services/ficha.py:166`, `app/colaboradores/services/ficha.py:192`, `app/chamados/models.py:2024` | Cabeçalho e ficha do copiloto. `app/colaboradores/services/ficha.py:271`, `app/colaboradores/services/ficha.py:277` |
| **U8** `_material` | C21 pela composta, com decisões pré-carregadas. Entrega rótulo de material da prévia. `app/folha/previa.py:64`, `app/folha/previa.py:139` | `montar_previa` e tela da folha. `app/folha/previa.py:95`, `app/folha/views.py:740` |
| **U9** `dia_do_colab` | Texto corrente no JSON e C6 em `ainda_viva`. `app/ponto/services/dia_do_colab.py:64` | Ficha do copiloto e API de mensageria. `app/colaboradores/services/ficha.py:282`, `app/api/views_mensageria.py:1979` |

**Pousos registrados na cópia.** E3-R3 `f8ee770a5`, F1 B1 `3adf703e3`, F1 B2a `4eb10f99f`, F2 P2 `8ae23ad62`, F5-INSTANTE `eb3611186`. Para a base recente, constam FDS `2ec3775a5`, AUSÊNCIA `e62b7091c` e pouso da RAIZ a partir de `66008373a`. A cópia é um `git archive`; `git log`, confirmação do SHA informado e ancestralidade [nao verificado]. `app/docs/BACKLOG.md:772`, `app/docs/CORTES.md:569`, `app/docs/RELATO.md:3047`, `app/docs/BACKLOG.md:2698`, `app/docs/BACKLOG.md:2272`, `app/docs/BACKLOG.md:2237`, `app/docs/BACKLOG.md:847`, `app/docs/RELATO.md:16576`, `CLAUDE.md:381`.

**Sonda, sem rodar.** `bin/sonda_leitura.sh --sombra <sonda_f8.py>`. Medir U1 por batida retornada por `procedencia`, U2 por linha e batida distinta em `fila_flip_recusas(30)`, U6 por colab-dia em `resolver_dia_oferecido_nas_datas` e pela saída de `tarefa_do_dia`. Comparar texto e instantes pelos vigias existentes. Para o caminho completo do flip, o comando existente é `cd app && python manage.py flip_automatico --dias 30`, sem `--apply`. `bin/sonda_leitura.sh:55`, `app/ponto/services/procedencia_batida.py:54`, `app/ponto/services/flip_auto.py:116`, `app/colaboradores/services/calendario.py:125`, `app/chamados/services/tarefa_do_dia.py:764`, `app/chamados/services/vigia_texto_resposta.py:11`, `app/chamados/services/vigia_ato_x_coluna.py:12`, `app/ponto/management/commands/flip_automatico.py:14`, `app/ponto/management/commands/flip_automatico.py:51`.

## 2. Censo de leitura e escrita

Os leitores e chamadores das nove unidades estão na tabela acima. Abaixo estão as portas dos campos que entram nesses caminhos. `app/core/portas.py:388`, `app/core/censo_escritas.py:67`.

| Campo | Escritores e autoridades lidas |
|---|---|
| **R** `resposta_colab`, `respondida_em` | Nascimento assinado e carimbo. Resposta humana, automática e pela trilha. Limpeza por reabertura, ressuscitação e L-130. A composta lê instante do ato e texto corrente. C6 e C21 recebem essa leitura nos pontos migrados. `app/chamados/models.py:3322`, `app/chamados/models.py:3481`, `app/chamados/services/disputa_emissao.py:1532`, `app/chamados/services/disputa_emissao.py:1665`, `app/chamados/services/disputa_emissao.py:1762`, `app/chamados/services/disputa_emissao.py:1798`, `app/chamados/models.py:1730`, `app/chamados/services/validacao.py:489`, `app/chamados/models.py:4660` |
| **V** `validada_em`, `validada_por` | Validação e carimbo. Limpam V a resposta humana, reabertura, ressuscitação, L-130 e as duas devoluções. U1/U2 ainda leem a coluna. `leitura` entrega o instante, e a face SQL entrega presença. O autor está na linha real ou na síntese do passivo. A face pública atual não o retorna. `app/chamados/services/validacao.py:164`, `app/chamados/models.py:3487`, `app/chamados/services/disputa_emissao.py:1544`, `app/chamados/services/disputa_emissao.py:1665`, `app/chamados/models.py:1730`, `app/chamados/services/validacao.py:310`, `app/chamados/services/validacao.py:388`, `app/chamados/services/validacao.py:489`, `app/chamados/models.py:3727`, `app/chamados/models.py:4521`, `app/chamados/models.py:4573` |
| **C** `materializada_em`, `materializada_por` e **via** | Carimbo e descarimbo, individual e em lote. Via também tem as portas de fato no espelho e relavra. U1 lê C, U5 usa o instante recém-carimbado, U2/U4 leem via. `app/chamados/models.py:3386`, `app/chamados/models.py:3541`, `app/chamados/models.py:3587`, `app/chamados/models.py:3673`, `app/chamados/models.py:3684`, `app/chamados/services/relavra_via.py:125` |
| **`recusa_motivo`** | Cinco origens: escape na resposta humana, pendência técnica, `_carimbar_recusa`, duplicata e recusa do admin. `carimbar_identidade` também persiste o motivo recebido da porta. U2 lê a recusa técnica que identifica a batida vizinha. `app/chamados/services/disputa_emissao.py:1561`, `app/chamados/services/materializacao.py:1482`, `app/chamados/services/materializacao.py:1800`, `app/chamados/services/fio.py:1755`, `app/chamados/services/validacao.py:1016`, `app/chamados/models.py:3570`, `app/ponto/services/flip_auto.py:132` |
| **Ato** `ato`, `ato_em`, `ato_por`, `ato_texto`, `ato_motivo` | Inserção só por `DecisaoPergunta.registrar`. U5 fornece SILÊNCIO pela porta do carimbo. A redução lê a sequência e conserva o passivo. Há outro produtor de SILÊNCIO em `DisputaSupervisao.fechar`, fora de U5, que hoje tira o texto de `leitura`. `app/chamados/models.py:4347`, `app/chamados/models.py:4788`, `app/chamados/models.py:4827`, `app/chamados/models.py:4548`, `app/chamados/models.py:2182`, `app/ponto/services/veredito_celula.py:200` |

## 3. Leis herdadas

- **L-130 e juiz único.** C21 exige instante e texto após trim. C6 decide vitalidade. A célula fornece a lâmpada. Uma porta grava o ato, com RED e mutante antes da cura. `app/docs/LEIS.md:65`, `app/docs/LEIS.md:95`, `app/docs/LEIS.md:151`, `app/core/juizes.py:298`, `app/core/juizes.py:313`, `CLAUDE.md:20`, `CLAUDE.md:28`, `CLAUDE.md:182`.
- **Dois cortes F8.** Validação legada sobrevive a resposta sintética posterior. Leitores e SILÊNCIO usam o texto corrente da pergunta. A via de identidade e a recusa técnica têm exceções declaradas. [CORTES.md:565](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/docs/CORTES.md:565) [CORTES.md:587](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/docs/CORTES.md:587) `app/docs/BACKLOG.md:2415`, `app/docs/BACKLOG.md:2417`.
- **Efeito de folha.** U2 alimenta a porta que pode alterar tipo de batida e recomputar turnos. Valem a guarda de competência, a medida do efeito e a proteção do gravado exportado. `app/ponto/services/flip_batida.py:37`, `app/ponto/services/flip_batida.py:46`, `app/ponto/services/flip_batida.py:55`, `app/docs/LEIS.md:112`, `app/docs/LEIS.md:125`, `CLAUDE.md:35`.

## 4. Contrato de entrada

**Fonte e unidade.** Uma pergunta com sequência ordenada por `ato_em, pk`, mais R/V sem linha correspondente. U1 conta batidas fora do relógio, com ou sem pergunta de origem. U2 seleciona recusas de paridade no corte inclusivo de dias e só emite candidato quando encontra a batida vizinha. U6 conta colab-dia na janela solicitada, com `agora` da borda. U5 seleciona perguntas do fato no dia do turno, exclui conversa e confirma C6 sob trava. U8 limita a prévia aos dias anteriores a hoje, dentro do vínculo, com lâmpada apagada e hora, excluído art. 62. `app/chamados/models.py:4491`, `app/chamados/models.py:4584`, `app/ponto/services/procedencia_batida.py:54`, `app/ponto/services/flip_auto.py:126`, `app/colaboradores/services/calendario.py:498`, `app/ponto/services/veredito_celula.py:178`, `app/ponto/services/veredito_celula.py:189`, `app/folha/previa.py:74`.

**Escala do anexo de 15/11.** Foram relatadas 50.042 perguntas, 8.157 textos conservados com zero divergências, 187 validações legadas com resposta posterior, seis batidas ligadas a essas perguntas e zero delas com via `paridade_recusada`. O anexo relata 40 candidatas d30 pela projeção e 12 pela leitura crua antiga. O conteúdo do motivo técnico é mascarado. O corte vigente manda conservar as 187 validações, e o código atual já aplica essa regra. `brief.md` anexo, §§3–4 [nao verificado]. `bin/sombra_regras_pessoais.py:85`, `app/docs/CORTES.md:565`, `app/chamados/models.py:4513`, `app/chamados/models.py:4569`.

## 5. Matriz RED

| Caso | Regra e asserção | Mutante que deve morrer |
|---|---|---|
| **U1 — V real, V legada e devolução** | V real fornece instante e autor da mesma linha. V legada `T1` sobrevive a R sintética `T2`. Devolução posterior faz a procedência recorrer a C. Manter o selo de uma consulta para cinco batidas. `app/chamados/models.py:4520`, `app/chamados/models.py:4588`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:112`, `app/ponto/tests/test_procedencia_batida.py:117` | Ler V da coluna, usar autor de V derrubada, limpar V por R sintética ou consultar decisões por batida. |
| **U2 — janela e vizinha** | V vigente exatamente no corte entra. V antiga ou compensada sai. Motivo técnico com vizinha existente funciona mesmo sem ato RECUSA. `app/ponto/services/flip_auto.py:126`, `app/chamados/models.py:3727`, `app/chamados/tests/test_a27_recusa_com_dono.py:81` | Filtrar V pela coluna, usar só a presença de V, trocar `>=` por `>` ou buscar motivo no ato RECUSA. |
| **U3/U7/U8 — passivo e compensação** | R legada com instante e texto conta. RECUSA ou REABERTURA posterior derruba o instante vigente mesmo com texto residual. R posterior conservada volta a contar. FIO-DUP preserva a cobrança protegida, ficha e prévia classificam pelo mesmo C21. `app/ponto/tests/test_fechar3_troca_escala_gate.py:342`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:532`, `app/chamados/models.py:4513`, `app/chamados/models.py:4590` | Ignorar o passivo, usar texto isolado ou usar instante antigo da coluna. |
| **U4 — duplicata** | Fio morto, sem resposta vigente, com via duplicata, passa pelo gate de transição. No dedup C8 sobrevive a cobrança apontada pelo juiz. `app/ponto/services/cartorio.py:1700`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:305` | Fechar pela ordem do laço ou ignorar a via. |
| **U5/U9 — corrente e histórico** | Com textos diferentes, U5 grava e U9 exibe o texto corrente. SILÊNCIO leva o instante do mesmo carimbo, uma única vez. Conversa e pergunta morta pelo C6 ficam fora do fechamento. `app/docs/CORTES.md:587`, `app/ponto/services/veredito_celula.py:178`, `app/ponto/services/veredito_celula.py:200`, `app/ponto/services/dia_do_colab.py:70`, `app/chamados/tests/test_e4c_f5_c4_red.py:728` | Copiar o texto histórico, gerar outro relógio ou gravar a partir da seleção SQL sem conferir C6. |
| **U6 — resposta no horizonte** | Pergunta viva com texto corrente e instante vigente no ato bloqueia Resolver dia mesmo sem instante na coluna. Resposta futura, compensada ou só de brancos não bloqueia. Medir 1 e N perguntas na mesma janela. `app/colaboradores/services/calendario.py:498`, `app/colaboradores/services/calendario.py:774`, `app/chamados/juizes.py:1486`, `app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:51` | Manter o pré-filtro pela coluna, consultar C6 sem conferir a resposta no horizonte ou buscar decisões por pergunta. |

## 6. Padrão

**Parallel Change / Expand-Contract**, com **Single Writer Principle** na sequência e **Clock Injection** na consulta temporal do calendário. `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:19`, `app/docs/GLOSSARIO.md:20`, `app/docs/PLANO-PADROES.md:88`.

## 7. Mão única, arquivos e vez

**MÃO ÚNICA.** O saldo direto aponta para `procedencia_batida.py`, `flip_auto.py` e `calendario.py`, mais selos. Se a autoria de V exigir ampliar a leitura comum, `chamados/models.py` entra no cruzamento. A comparação de raias é por arquivo. `bin/mao_unica.py:23`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `CLAUDE.md:323`, `app/chamados/models.py:4573`, `app/core/tests/test_medida_turno_do_par.py:336`.

| Obras pedidas | Cruzamento registrado ou ponto a conferir |
|---|---|
| **RAMO2-HERANCA-VAO**, **FERIADO-L097-MOTOR**, **PAR-PELO-TURNO** | Motor e pareamento são vizinhos funcionais. Espelho é chamador de U1 e aparece em L097 c15 e na PAR. Conferir se entrar no diff F8. A PAR tem sua própria cadeia RAMO2-B + HERANÇA. `app/docs/BACKLOG.md:1940`, `app/docs/BACKLOG.md:2220`, `app/docs/BACKLOG.md:2230`, `app/docs/RELATO.md:16517`, `app/docs/RELATO.md:14904`, `app/ponto/services/espelho.py:770` |
| **FIM-DE-SEMANA-JA-OS-6-DO-RETRATO**, **RAZAO-DA-SOBRA** | `cartorio.py` aparece em ambas e contém U3/U4. U6 alimenta a oferta usada pela tarefa. O backlog atribui dois `FURO_PARCIAL/passivo_sem_linha` à F8. O efeito atual nesses casos [nao verificado]. `app/docs/RELATO.md:16409`, `app/docs/RELATO.md:16439`, `app/docs/BACKLOG.md:2236`, `app/chamados/services/tarefa_do_dia.py:764` |
| **DESLIGADO-PORTA-DO-CHAMADO** | Conferir `chamados/models.py` se mudar a face de autoria e `test_medida_turno_do_par.py` se mover pinos do flip. `app/docs/RELATO.md:16109`, `app/docs/RELATO.md:16111`, `app/core/tests/test_medida_turno_do_par.py:336` |
| **N-PELA-MEDIDA**, **CUSTO-DE-COORDENACAO** | Perímetro registrado de instrumento e selos. N4 é pré-requisito da vaga, junto da sequência do aval. `app/docs/BACKLOG.md:2205`, `app/docs/BACKLOG.md:2285`, `app/docs/RELATO.md:16562`, `app/docs/RELATO.md:16573` |

**Trava de abertura.** A cópia ainda tem `vagas_codex=3` e marcador `1700`. O aval anexo manda N4 primeiro, B3-SOLTA em paralelo sem arquivo em comum, publicação da `1910` com o marcador no mesmo commit e **vaga 4 exclusiva: CLASSE-D → F8 → E4C-F1-B2b**. O coletor, a guarda OS6(a) e o CENSO-F0 seguem na B2b. As vagas 1–3 seguem PRODUTO. `bin/codex_vagas.conf:1`, `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:1940`, `CLAUDE.md:436`, `CLAUDE.md:469`, `app/docs/RELATO.md:13`, `app/docs/RELATO.md:14`, `app/chamados/services/fio.py:1666`. `espinha_na_vaga_4_2911_1910.txt` anexo [nao verificado].

## 8. Perguntas de lei

**0 — abre pela lei, na vez da vaga 4.** A pergunta de validação que ainda consta na Grade-Mestra foi respondida pelo item 8 do corte. A pergunta do texto foi respondida pelo item 4 do segundo corte. Autoria de V, corte d30 e custo de consulta são desenho e prova do construtor. `app/docs/GRADE-MESTRA.md:1858`, `app/docs/CORTES.md:565`, `app/docs/CORTES.md:587`, `app/chamados/models.py:4573`, `app/ponto/services/flip_auto.py:126`, `app/ponto/tests/test_procedencia_batida.py:126`, `CLAUDE.md:469`.

**Pendências de verificação.** Uso e impacto atuais por função, execução dos REDs, diffs integrais das oito raias, `verordem` da 1910 e abertura efetiva da vaga 4 [nao verificado].

## 29/11 19:20 · sessao d456f5c0af85 · E4C-F1-B2b · leitura · origem=Code

## E4C-F1-B2b · Dossiê de leitura · Vaga 4

**A F0 está na cópia e o coletor segue desligado.** A fila da OS6 já tem decisão de lei. A abertura do construtor depende da vaga 4 e da sequência da Espinha. A cópia ainda declara `vagas_codex=3` e aponta `ORDEM-VIVA-2911-1700`. `app/docs/RELATO.md:13–15,708` · `bin/codex_vagas.conf:1` · `app/docs/BACKLOG.md:8,1940`

### 1. Mapa

- **Já pousou.** B2a `4eb10f99f`, da raia `c26d0941f`, trouxe a cerca de quatro atos. F0, da raia `f3bac95b7`, trouxe a leitura única dos dias, o coletor, `RETIDA` nas duas portas e a trilha por item. Os SHAs vêm do RELATO. `git log`, a ancestralidade e o SHA do merge da F0 estão [nao verificado]. `app/docs/RELATO.md:3047,708` · `app/chamados/services/fio.py:1562,1625,1666,1696` · `app/chamados/reconciliador.py:466,512`
- **CENSO-F0.** `coletor_de_retidas` mora em `fio.py:1666` e tem **0 referências de produção** no censo AST. `dias_das_perguntas` tem **2** chamadas na cópia, pela guarda e pelo julgador do coletor. `logs/E4C-F1-B2b/F0` é o rebrief e a revisão de 19/11. `logs/E4C-F1-B2b-F0` é o brief e censo fechados de 24/11. Os diretórios são referenciados na cópia, com conteúdo integral [nao verificado]. `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600,620–640` · `app/chamados/services/fio.py:1614,1704` · `app/docs/PROMPTS.md:2634,2636` · `app/docs/RELATO.md:714–715`
- **FILA OS6-GUARDA-X-ESCRITOR (a).** O BACKLOG registra a B2b e as condições para ligar. O RELATO detalha a fila: ligar o coletor em volta do **E2**, limitar a guarda do CSF ao **K6 da data da célula** e retirar o terceiro leitor de dias. A OS6 interina recebeu aval para consultar as perguntas ligadas à célula antes da lavra, com terceiro leitor somente de leitura e selo motivado. Ele ainda não aparece na cópia. A queda da retenção do CSF no segundo ato também entrou na fila. `app/docs/BACKLOG.md:829,2313` · `app/docs/RELATO.md:13–15,16570–16575` · `app/ponto/services/cartorio.py:1016–1045`
- **Travessia e uso.** Cartório → lavra da célula → E2 em Chamados → porta de carimbo → janela da empresa → K6 em Folha. A F7 alcança também o app/API do colaborador, a validação do gestor e card/modal. A sonda histórica de 18/11 registrou **3.056/11.381** vivas em entregue e destrancada, todas na 09, e **79** respostas posteriores ao TXT em 60 dias, com um erro por falta de dia. Uso atual e impacto da OS6 na frota [nao verificado]. `app/ponto/services/cartorio.py:1020–1034` · `app/chamados/reconciliador.py:695–707` · `app/chamados/services/vigia_fio.py:833–855` · `app/api/views.py:2549–2553,2609` · `app/docs/RELATO.md:2817,13`

**Sonda proposta, sem rodar.** Em ambiente de leitura já configurado, conta candidatas do E2 e quantas a porta reteria na fotografia consultada. `app/chamados/reconciliador.py:740–794` · `app/chamados/services/fio.py:1666–1678,1696–1711` · `bin/sonda_leitura.sh:238–240`

```bash
cd app && python manage.py tenant_command shell --schema=juliani --command '
from collections import Counter
from django.db.models import Exists, OuterRef
from colaboradores.models import Colaborador
from chamados.reconciliador import qs_perguntas_absolviveis, perguntas_absolvidas_pela_celula
from chamados.services.fio import coletor_de_retidas, reter_se_vetada

donos = Colaborador.objects.filter(Exists(qs_perguntas_absolviveis(OuterRef("pk"))))
with coletor_de_retidas():
    print(Counter("retida" if reter_se_vetada(p) else "passa"
                  for c in donos.iterator() for p in perguntas_absolvidas_pela_celula(c)))
'
```

### 2. Censo de escritores e leitores

| Campo ou função | Escritores e leitores na cópia |
|---|---|
| Coletor, `RETIDA`, guarda | O coletor abre e restaura o contexto. `reter_se_vetada` é o único que anota `(pk, alvo)`. `carimbar` e `carimbar_identidade` são os dois chamadores e produtores de `RETIDA`, com zero consumidores explícitos do sentinela em produção. A guarda da cerca é chamada por `save` de existente e `descarimbar_em_lote`. Os quatro abridores estão em `app/chamados/reconciliador.py:592,1812`, `app/chamados/services/becos.py:67` e `app/chamados/services/disputa_emissao.py:2013`. `app/chamados/services/fio.py:1666–1711` · `app/chamados/models.py:3510–3513,3562–3564,3667,3866` · `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620–640` |
| Trilhas e motivo da recusa | `registrar_retencao` tem seis chamadores e zero com `alvo`. O ramo por item lê a última trilha, deduplica pelos PKs e pelo motivo e grava em `LogAuditoria`. Leitores de `recusa_do_carimbo` a conferir antes de ligar: materialização `1125,2118,2378–2384` e passivo `151`. `app/chamados/reconciliador.py:466–529,541,590,595,1815` · `app/chamados/services/becos.py:71` · `app/chamados/services/disputa_emissao.py:2017` · `app/chamados/services/materializacao.py:1125,2118,2378–2384` · `app/chamados/services/passivo_validado.py:151` |
| Dia, conversa, destino e dono | `data_evento` passa por `gravar_dia_do_fato`, chamado no nascimento e nas costuras. `conversa` é persistida no nascimento. `chamado_destino` é escrito no nascimento, reuso e reaponte, com `SET_NULL` na exclusão do destino. A guarda lê o dia corrente e o gravado, discriminados por `conversa`, e busca a empresa por `disputa.colaborador_id`. Os três nascimentos encontrados de `DisputaSupervisao` estão em `disputa_emissao.py`. `app/chamados/services/fio.py:962–995,1147–1149,1258–1264,1575–1594` · `app/chamados/models.py:3305–3325,3827–3833` · `app/chamados/services/disputa_emissao.py:601–602,1137–1138,1372–1373` |
| Carimbo, resposta e lavra | O trio `materializada_em/por/via` passa pelas portas do modelo, incluindo o descarimbo unitário e em lote. C6, E2 e a projeção do ato leem o estado. B6 grava os três **campos da lavra** por `bulk_update`, fora da guarda. O `force_insert` também fica fora por regra de nascimento. A migração histórica `0051` atualiza identidade diretamente. `app/chamados/models.py:3419–3423,3522,3574,3596,3673–3675,3684–3685,3862–3871,4660` · `app/chamados/juizes.py:914` · `app/chamados/reconciliador.py:740–794` · `app/chamados/veredito_lavrado.py:237–250` · `app/chamados/migrations/0051_decisao_pergunta.py:25–27` |

O censo de funções F0 fecha dentro do escopo do selo. Rodei também o scanner estático da casa, que atribuiu **19 sítios de escrita** a `PerguntaDisputa`. O scanner deixa casos sem atribuição, e o mapa de leitores de `data_evento` registra exceções. A exaustividade dos leitores de todos os campos e das escritas fora da guarda está [nao verificado]. `app/core/censo_escritas.py:43–56,720–743` · `app/chamados/services/fio.py:1783–1804`

### 3. Leis herdadas

- **R2 por item** nos atos de sistema fora de cerca. Na cerca, o abridor externo desfaz o ato mesmo se um receiver capturar a exceção. Portas humanas têm regra própria. `app/docs/PROMPTS.md:2493` · `app/chamados/services/fio.py:1597–1653`
- **K6** é o TXT vigente e não invalidado por empresa e competência. L-092/L-113 preservam a foto entregue e a trilha, com a recusa específica dada pelo aval da porta. L-061 manda ler a lâmpada. L-130 exige instante e texto na resposta, com os dois limpos na reabertura. `app/docs/CORTES.md:418,643` · `app/docs/LEIS.md:95,125,151,155` · `app/folha/export.py:661–696`
- **F7 vigente** é o corte de 24/11. Recusar, Conferir data e Aceitar folga barram em entregue e sem dia, para todo motivo. Entregue sai da lista do colaborador, resposta tardia vai à Pauta DP e a tela lê a própria decisão da porta. Isso substitui os ramos de 19/11 que liberavam Recusar e Conferir sem dia. `app/docs/PROMPTS.md:2870` · `app/docs/BACKLOG.md:830`
- Um juiz por pergunta, um escritor por estado, RED antes da cura, escopo literal e dossiê antes do construtor. `CLAUDE.md:17–39,180–183,455–457,467–470`

### 4. Contrato de entrada

**Fonte e unidade.** Pergunta existente e alvo da escrita, pelo dia do turno em memória e pelo dia persistido. A empresa vem do dono da disputa. A guarda CSF usa célula/dia. K6 usa empresa/mês/ano pela janela da empresa. `app/chamados/services/fio.py:1562–1594,1696–1711` · `app/chamados/services/vigia_fio.py:833–855` · `app/docs/RELATO.md:15`

**Universo, exclusões e escala.** Atos de sistema classe (ii) fora de cerca, com E2 relido sob trava. Conversa pura dá conjunto vazio, dia indecidível veta, e uma mudança de dia consulta as duas pontas. A busca dos dias persistidos é uma consulta **por chamada**. Hoje o julgador do coletor chama por pergunta, com memo de dono e competência. A escala de frota e de consultas do E2 ligado está [nao verificado]. `app/chamados/juizes.py:339–343` · `app/chamados/services/fio.py:1531–1541,1562–1585,1696–1711` · `app/chamados/reconciliador.py:673–704`

### 5. Matriz de transições e sítios abertos

O código ainda registra **39 abertos**. A lista abaixo reconstitui os IDs do brief retirando X1 duplicado de A9c, P14 duplicado de P13 e B8 já na B2a. A reconciliação histórica também exclui P21, B9a e B9b da lista bruta. A tabela canônica e a confirmação individual dos 39 na árvore atual estão [nao verificado]. Os REDs abaixo são propostos, salvo o selo F0 já existente. `app/chamados/services/fio.py:1605–1609,1633–1635` · `app/docs/RELATO.md:2727,3043,3060` · `app/chamados/tests/test_e4c_b2b_f0_espinha.py:518–530`

| Fatia e IDs reconstituídos | RED pela regra → mutante que deve cair |
|---|---|
| **F1 (9)** A9c/X1, A9d, B1a, B1b, B2a, B3a, B3b, X13, X14 | Fecho misto preserva a pergunta vetada, grava a aberta e diz a retenção por item. No E2, célula aberta com pergunta vetada e célula entregue exercitam guardas distintas, incluindo o segundo julgamento. → Ignorar `RETIDA`, voltar à guarda larga ou perder a retenção na segunda passada. `app/chamados/reconciliador.py:695–715,1267–1291` · `app/chamados/signals.py:150–167` · `app/docs/RELATO.md:13–15,16571` |
| **F2 (7)** A4–A7, B5–B7 | Relavra mista conserva a transição e só atualiza a lavra elegível, inclusive no lote B6. → Vetar a transição inteira ou deixar `bulk_update` gravar a vetada. `app/chamados/models.py:319–325,661–675,1770–1805` · `app/chamados/veredito_lavrado.py:240–250` · `app/chamados/services/relavra_via.py:106–127` · `app/docs/RELATO.md:3133` |
| **F3 (9)** B4, B2b, B2d, X6–X10, X12 | Reaponte que toca entregue em qualquer ponta preserva dia e destino. Retratação retida não conta como feita. → Olhar só o dia novo ou X6 devolver `True` apesar da retenção. `app/chamados/services/fio.py:983–1004,1147–1149,1740–1758` · `app/chamados/reconciliador.py:1812–1823` |
| **F4 (4)** P11, P12, P13/P14, P15 | No laço misto, a retida fica intacta, a vizinha segue e a trilha corresponde ao resultado. → `finally` regravar a retida ou saída anunciar sucesso. `app/chamados/services/materializacao.py:1477–1483,2116–2141` · `app/ponto/services/veredito_celula.py:200–203` |
| **F5 (9)** A8, P1, P3–P5, P17–P20 | Exercitar lote misto e releitura concorrente no A8, reuso versus nascimento no P1 e par de resposta legal nos avulsos. → Escrever o conjunto pré-trava, vetar o nascimento como alteração ou limpar meia resposta. O resultado por ID nos demais avulsos está [nao verificado]. `app/chamados/models.py:1671,1730,3305–3327,3636–3675,3862–3871` · `app/docs/LEIS.md:151` |
| **F6 (1)** X15 | Callback após a cerca exercita o veto do seu próprio ato. → Executar com o contexto anterior ainda ativo. O callback correspondente em código está [nao verificado]. `app/docs/RELATO.md:2727,3124` · `app/chamados/services/fio.py:1640–1653` |
| **F7** portas humanas | Para **cada** porta, testar entregue com motivo fora do intervalo, sem dia e controle em aberta. Testar lista do app, POST tardio e igualdade card/modal. → Remover a guarda de uma porta, deixar o atalho da folga passar ou esconder só o botão. `app/chamados/services/validacao.py:549–561,792–799,969–987,1052–1102` · `app/chamados/services/materializacao.py:819–836` · `app/docs/PROMPTS.md:2870` |

Antes de ligar, o pouso da F0 deixou quatro retornos diretos de `carimbar_identidade` ignorados, leitores sem ramo `RETIDA`, recusa antiga sem reset na porta de identidade e dedup em dois corpos. Esses são casos de RED da ativação, além do E2. `app/docs/RELATO.md:708` · `app/chamados/models.py:2323,3452,3541–3564` · `app/chamados/services/fio.py:1754–1758` · `app/chamados/services/materializacao.py:1591,1816–1820` · `app/chamados/reconciliador.py:505–529`

### 6. Padrão

**Policy Enforcement Point.** A porta de escrita aplica o veto de competência. K6 continua sendo a autoridade consultada. O coletor registra a retenção em memória e quem o abre publica a trilha pela porta existente. `app/docs/GLOSSARIO.md:33` · `app/core/juizes.py:350` · `app/chamados/services/fio.py:1656–1661,1696–1711`

### 7. Mão, arquivos em comum e pré-requisitos

**MÃO ÚNICA no escopo integrado**, pelo `app/ponto/services/cartorio.py`. O juiz estático deu **MÃO DUPLA** para `models.py`, `fio.py`, `reconciliador.py` e `materializacao.py` isolados. O diff de cada fatia determina o resultado. A regra de concorrência é por arquivo. `bin/mao_unica.py:199–237` · `CLAUDE.md:256–264,323–325`

| Obras | Cruzamento com o escopo |
|---|---|
| **OS6**, **DESLIGADO**, **RAZÃO** | OS6 cruza `cartorio.py` e o E2 de `reconciliador.py`. DESLIGADO cruza `chamados/models.py` e tem pontos documentados em `fio.py` e `acoes_disputa.py`. Na RAZÃO, c7 cruzava `cartorio.py`, `fio.py` e `reconciliador.py`. A cerca saiu para obra própria, c10 ainda tocava comentário em `models.py` e o diff c11 está [nao verificado]. `app/ponto/services/cartorio.py:1026–1027` · `app/docs/RELATO.md:16033,16099,16301,16439,16452,16506,16527,16571` |
| **RAMO2-HERANÇA**, **L097**, **PAR** | Os recortes documentados são motor/fechamento/espelho para HERANÇA, motor e selos para L097, e pareamento para PAR. A interseção literal com o diff a abrir está [nao verificado]. PAR tem dependência própria de RAMO2-B e HERANÇA. `app/docs/RELATO.md:1,11–12,16205,16539,16569,16574` · `app/docs/BACKLOG.md:1940,2066,2220,2230` |
| **N-PELA-MEDIDA**, **CUSTO** | N4 é o pré-requisito instrumental da vaga. `ca25f1051` está registrado na raia, com teste integral em timeout. CUSTO e B3-SOLTA têm escopo instrumental documentado. Interseção dos diffs vivos e estado atual do B3 [nao verificado]. `app/docs/RELATO.md:16508,16562–16573` · `app/docs/BACKLOG.md:2285` |

O aval fornecido reserva a vaga 4 para **CLASSE-D → F8 → B2b** após N4. O RELATO registra um pouso de CLASSE-D em `16630e80c`. F8 ainda consta aberta e é a fatia de leitores de ponto, colaboradores e folha. A cópia ainda tem a ordem 1700, portanto o marcador 1910, `verordem` verde e o atendimento dos pré-requisitos da nova puxada estão [nao verificado]. `app/docs/RELATO.md:632,2565,16562` · `app/docs/BACKLOG.md:8,830,1940,2314` · `bin/codex_pergunta.sh:542–543,934–935`

### 8. Perguntas de lei

**0 para OS6(a), CENSO-F0 e F7.** Os cortes disponíveis já decidem esses pontos. Para a abertura integral, ainda faltam a conferência da tabela canônica por sítio, o fecho do censo ampliado, a identificação de X15 e a confirmação da vaga e dos pousos precedentes. `app/docs/RELATO.md:13–15,2727,3043` · `app/docs/PROMPTS.md:2870` · `CLAUDE.md:467–470` · [nao verificado]

## 29/11 19:20 · sessao 5ce2f0ff5a17 · - · - · origem=Ronald (tmux)

- A F0 consta como pousada em `f3bac95b7`. O coletor está em `app/chamados/services/fio.py:1666`. O censo AST da cópia confirmou zero chamadores de produção do coletor, dois leitores de `dias_das_perguntas`, dois de `reter_se_vetada` e seis chamadores de `registrar_retencao`, nenhum com `alvo`. `app/docs/BACKLOG.md:2313`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600–639`.
- Os 39 da classe (ii) permanecem declarados abertos. Reconstrução dos anexos por fatia: F1 A9c/X1, A9d, B1a, B1b, B2a, B3a, B3b, X13, X14; F2 A4–A7, B5–B7; F3 B4, B2b, B2d, X6–X10, X12; F4 P11, P12, P13/P14, P15; F5 A8, P1, P3–P5, P17–P20; F6 X15. A fonte canônica e a correspondência integral de cada ID ao código atual ficam [nao verificado]. `app/docs/BACKLOG.md:829`, `app/docs/RELATO.md:2727`, `app/docs/RELATO.md:3043`, `app/chamados/services/fio.py:1605–1609`.
- OS6 (a) liga o coletor em volta do E2 e reduz o veto do CSF à data da própria célula. O terceiro leitor do censo, somente leitura e autorizado para a guarda larga interina da OS6, sai no pouso da B2b. A cópia tem dois leitores. `app/docs/RELATO.md:13–15`, `app/ponto/services/cartorio.py:1020–1027`, `app/chamados/services/fio.py:1614`, `app/chamados/services/fio.py:1704`.
- A regra vigente das portas humanas é o aval de 24/11. K6 para todos os motivos, com recusa também quando faltar dia, encaminhamento à Pauta DP e mesmo bloqueio nas telas. Hoje Corrigir grava nota e resposta antes de validar, logo o RED precisa testar o POST direto e as duas escritas. `app/docs/BACKLOG.md:830`, `app/docs/PROMPTS.md:2870`, `app/chamados/services/acoes_disputa.py:385–423`.
- Antes de ligar o coletor, os quatro retornos de `carimbar_identidade` ignorados, os leitores de `recusa_do_carimbo`, a limpeza do motivo em memória e a deduplicação da trilha continuam na fila da F0. Os pontos atuais são `app/chamados/models.py:2323`, `app/chamados/models.py:3452`, `app/chamados/models.py:3553–3564`, `app/chamados/services/fio.py:1754`, `app/chamados/services/materializacao.py:1125`, `app/chamados/services/materializacao.py:1591`, `app/chamados/services/materializacao.py:1816`, `app/chamados/services/materializacao.py:2118`, `app/chamados/services/materializacao.py:2378`, `app/chamados/services/passivo_validado.py:151` e `app/chamados/reconciliador.py:505–529`. `app/docs/RELATO.md:708`.
- O histórico `git`, os logs F0, a identidade canônica de X15 e o uso real em produção ficam [nao verificado].

## 29/11 19:20 · sessao 646e3d4161a6 · - · - · origem=Ronald (tmux)

- `coletor_de_retidas` tem 0 referências estáticas de produção. `reter_se_vetada` e `RETIDA` têm dois usos, nas portas `carimbar` e `carimbar_identidade`. `dias_das_perguntas` tem dois, na guarda e no julgador do coletor. `registrar_retencao` tem seis, todos sem `alvo`. O AST puro da própria catraca confirmou o inventário. `app/chamados/services/fio.py:1614`, `:1666`, `:1704`, `app/chamados/models.py:3510`, `:3562`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600`, `:620`.
- O CENSO-F0 foi registrado em `logs/E4C-F1-B2b-F0/brief_2411.md` e `censo.r`. A revisão e o brief inicial estão referenciados em `logs/E4C-F1-B2b/F0/revisao_1315/` e `brief_1911.md`. O corte F0 fixou dois chamadores. O aval posterior permite um terceiro de leitura no cartório da OS6 até a B2b. Essa chamada ainda falta no código da cópia. O merge F0 `f3bac95b7` consta no registro de pouso. `app/docs/RELATO.md:13`, `:14`, `:708`, `:714`, `:715`, `app/docs/PROMPTS.md:2636`, `app/docs/CORTES.md:643`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:13`.
- OS6(a) manda ligar o coletor em volta do E2, reduzir a guarda CSF a K6 da data da célula e retirar o terceiro chamador. A interina lê todas as perguntas por `celula_id`. A queda de CSF no segundo ato após resolver o chamado foi acrescentada à fila da B2b. Hoje o cartório lava, chama `_e2(c)` e reconcilia. O E2 relê o universo do colaborador sob trava própria e carimba por item. `app/docs/RELATO.md:13`, `:15`, `:16570`, `:16571`, `app/ponto/services/cartorio.py:1016`, `:1027`, `:1034`, `app/chamados/reconciliador.py:673`, `:695`, `:699`. Sonda sem rodar `cd app && python3 manage.py reconciliar_chamados --colab <PK>` mede `perguntas_absolvidas_pela_celula` no recorte sem evento pendente. Para impacto K6, aplicar `reter_se_vetada` com coletor em memória às candidatas da função de leitura. `app/chamados/management/commands/reconciliar_chamados.py:38`, `:89`, `app/chamados/reconciliador.py:765`, `app/chamados/services/fio.py:1696`.
- `data_evento` é atribuído por `gravar_dia_do_fato`, chamado no nascimento, reaponte e rechaveamento. `conversa` persiste no nascimento, com `abrir` e `abrir_conversa` como entradas. O veto lê os dois campos em memória e no banco. `chamado_destino` é gravado por nascimento/reuso e reaponte, com `SET_NULL` na FK. `materializada_em/por/via` são atribuídos em `_escrever_carimbo`, persistidos nas duas portas e em `descarimbar`, e limpos no update em lote. `DisputaSupervisao.colaborador` tem três criações encontradas e é lido pelo veto para resolver `empresa_id`. `app/chamados/services/fio.py:962`, `:1078`, `:1147`, `:1258`, `:1575`, `:1591`, `app/chamados/models.py:3093`, `:3105`, `:3305`, `:3322`, `:3419`, `:3522`, `:3574`, `:3596`, `:3673`, `:3827`, `app/chamados/services/disputa_emissao.py:601`, `:1137`, `:1372`.
- Leitores diretos fora do veto incluem C6 e projeção temporal, identidade/horizonte, dono do chamado, outbox, E2, frescor da lavra e tarefa da célula. Censo global completo de leitores e caminhos dinâmicos [nao verificado]. `app/chamados/juizes.py:339`, `:1479`, `:1502`, `:2417`, `app/chamados/models.py:3050`, `:3604`, `app/chamados/services/fio.py:97`, `:1783`, `app/chamados/reconciliador.py:740`, `app/chamados/veredito_lavrado.py:202`, `app/chamados/services/tarefa_do_dia.py:577`.
- Para ligar F0, o opus pede tratar recusas RETIDA nos leitores, quatro retornos ignorados, reset de recusa na porta de identidade e deduplicação da trilha. Há falso sucesso adicional no fecho do dia que acrescenta `acoes` sem checar `fechar_por_admin`. B6 grava os três campos da lavra por `bulk_update`; a migration 0051 escreve `colaborador_id` e `instancia_marco`. `app/docs/RELATO.md:708`, `app/chamados/services/materializacao.py:1125`, `:1591`, `:1816`, `:2118`, `:2141`, `:2378`, `app/chamados/services/passivo_validado.py:151`, `app/chamados/models.py:2316`, `:2323`, `:3556`, `app/chamados/services/fio.py:1754`, `app/chamados/reconciliador.py:505`, `:525`, `app/ponto/services/veredito_celula.py:200`, `app/chamados/veredito_lavrado.py:237`, `:250`, `app/chamados/migrations/0051_decisao_pergunta.py:25`.
- A F7 mais recente barra recusar, conferir data e aceitar folga por K6 para todo motivo e sem dia do fato, retira a pergunta entregue da lista do colaborador, encaminha a resposta tardia à Pauta DP e exige que card e modal leiam o mesmo bloqueio. A regra está registrada, com divergência em relação à matriz antiga. `app/docs/PROMPTS.md:2870`, `app/docs/BACKLOG.md:830`, `app/chamados/services/validacao.py:219`, `:520`, `:923`, `:1052`.

## 29/11 19:20 · sessao 37c7ade61b93 · - · - · origem=Ronald (tmux)

- F0 pousou de `f3bac95b7`, segundo `app/docs/RELATO.md:708` e `app/docs/BACKLOG.md:2313`. O coletor vive em `app/chamados/services/fio.py:1662-1678`; tem zero referências de produção no selo AST. `dias_das_perguntas` tem dois chamadores na cópia, a guarda e o julgador do coletor. `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600-636`; `app/chamados/services/fio.py:1614,1704`.
- A fila OS6 (a) liga o coletor em volta do E2, reduz a guarda do CSF à competência da célula e elimina o terceiro chamador interino de `dias_das_perguntas`. O interino (b) consulta todas as perguntas com `celula_id=cel.pk`. O CENSO-F0 autoriza essa terceira leitura temporária e exige retorno a duas no pouso da B2b. A perda de CSF no segundo ato também entra na fila; a solução de memória do ato foi recusada. `app/docs/RELATO.md:13-15,16564,16570-16571`; `app/docs/BACKLOG.md:829,2313`; `app/docs/CORTES.md:643`.
- Os dois destinos de F0 são documentados como revisão/brief em `logs/E4C-F1-B2b/F0/` e censo/brief posterior em `logs/E4C-F1-B2b-F0/`. Conteúdo dos diretórios [nao verificado]. `app/docs/RELATO.md:715,2558,2565`; `app/chamados/tests/test_e4c_b2b_f0_espinha.py:13`; `.gitignore:53`.
- Sonda proposta, sem executar, `bin/sonda_leitura.sh --sombra <script_da_sonda.py>`. Ler `perguntas_absolvidas_pela_celula`, o seletor do escritor real E2, e compor `dias_das_perguntas` + `veto_de_competencia`; comparar candidatos/vetados com a guarda da data da célula por empresa, competência e colab-dia. Para o F7, `perguntas_do_app` / `pergunta_viva` + `competencia_do_fato` e K6/K7. Uso de produção [nao verificado]. `bin/sonda_leitura.sh:4-5,56`; `app/ponto/services/cartorio.py:1021-1027`; `app/chamados/reconciliador.py:695-707,765-794`; `app/chamados/services/fio.py:1531,1562`; `app/docs/RELATO.md:2817`.
- Contrato da guarda: uma pergunta existente e alvo por unidade; dia de turno atual e anterior persistido, ignorando cada versão que é conversa, veto por dia indefinido ou por TXT vigente em qualquer dia; empresa vem do colaborador da disputa; carga por lote e memo da janela da empresa. `app/chamados/services/fio.py:1531-1541,1562-1594,1696-1711`; `app/chamados/services/vigia_fio.py:833-855`; `app/folha/export.py:661-679`.
- O brief de 19/11 caiu para o F7 onde diverge do aval de 24/11: Recusar, Conferir data e Aceitar folga barram para qualquer motivo em entregue e sem dia de fato; tela lê o bloqueio, pergunta entregue sai da lista do colaborador e resposta tardia vai à Pauta DP. `app/docs/PROMPTS.md:2870`; `app/docs/BACKLOG.md:830`; portas atuais `app/chamados/services/validacao.py:520,923,1052`.
- A B2b integrada é mão única por `app/ponto/services/cartorio.py:1026`, com núcleo restrito aos caminhos verificados de `chamados` classificando mão dupla isoladamente. Sobreposição direta com OS6 e Razão da Sobra (`cartorio.py`, `reconciliador.py`, `fio.py`) e Desligado (`chamados/models.py`, potencial em `acoes_disputa.py` e `fio.py`). HERANÇA, L097, PAR, N4 e CUSTO têm perímetros documentados sem interseção demonstrada com esse núcleo; diffs correntes [nao verificado]. `bin/mao_unica.py:199-237,281`; `CLAUDE.md:323-325`; `app/docs/RELATO.md:1,9,16033,16099,16301,16327,16439,16503,16510,16517,16562,16569,16575`.
- CLASSE-D anterior registra pouso `16630e80c`; a cauda segue o aval anexo. E4C-F8 aparece aberta, nove unidades de ponto/colaboradores/folha. O marcador da cópia ainda é 1700 e o teto de configuração é 3; o N4 `ca25f1051` corresponde à worktree reportada. Estado vivo, verordem 1910 e disponibilidade da vaga 4 [nao verificado]. `app/docs/RELATO.md:632,16562`; `app/docs/BACKLOG.md:8,830,2314`; `bin/codex_vagas.conf:1`; `bin/codex_pergunta.sh:542-543`.
- Padrão `Policy Enforcement Point` na porta do escritor, aplicado ao K6 existente. A matriz F0 já declara os mutantes de escopo, reset, dedup por PK, hooks, consulta sob cerca e data indefinida. Caso OS6 proposto: lote misto preserva pergunta entregue, carimba vizinha aberta, registra uma trilha e continua; mutantes desligam coletor, restauram guarda larga ou engolem `RETIDA`. Caso independente do segundo ato exige corte sobre qual fato preserva o CSF depois do fechamento ordinário. `app/docs/GLOSSARIO.md:33`; `app/core/juizes.py:341-350`; `app/chamados/tests/test_e4c_b2b_f0_espinha.py:518-531`; `app/ponto/services/cartorio.py:1016-1049`; `app/docs/RELATO.md:16564,16570-16571`.

## 29/11 19:19 · sessao 62e9d7277dae · CLASSE-D-NA-FRENTE-DA-E4D · leitura · origem=Code

1. **Mapa.** `E4C-CLASSE-D` corresponde a `CLASSE-D-NA-FRENTE-DA-E4D`. `FIO-MORTO-CLASSE-D` foi a leitura histórica de 212 dias. `CLASSE-D-FILA-OPUS-2411` é a fila de oito pendências, sem vez. O RELATO registra **R1 + LU2-07 fechada em 24/11**, merge `16630e80c` de `803b8f8e8`, com árvore certificada `adf6c752d`. A cópia contém a implementação. A ancestralidade do hash-base via `git log` é [nao verificado]. `app/docs/BACKLOG.md:2166,2342` · `app/docs/RELATO.md:632–646,3837` · `app/escala/services/cadastro_realidade.py:205–243` · `app/chamados/services/vigia_fio.py:554–560`

   **Causa d hoje: [nao verificado].** Os **31** de 24/11 eram 7 da emp1, 2 C5, 2 `fato_em_ausencia` e 20 `indefinida`. **22** era a projeção C1 para a mesma fotografia. O RELATO deixou a sonda pós-P2 incompleta. A medida é `censo_alcance(agora=...)['alcance_d']`, pois ela parte dos dias que seguram a **Folha**. O `censo()` parte de chamados vivos com célula. Os 21 do FDS são `fio_ninguem_nao_sei` no recorte J.A. `brief.md:53` · `app/docs/RELATO.md:646,699` · `app/docs/BACKLOG.md:2236` · `app/chamados/services/vigia_fio.py:477–478,569–583,680–699`

   O caminho é **Ponto/cartório → `CelulaDia.veredito` → Escala/C5 por dia → lista do admin → Chamados/vigia**. A Folha fornece os dias retidos e a tarefa publica a porta. A tela e o PDF leem a lista. A ação C5 abre a ficha da pessoa para adesão ou ausência. Sonda descrita, sem execução: `SONDA_ARVORE="$PWD/app" bash bin/sonda_leitura.sh --sombra /caminho/sonda_censo_alcance.py`. O script captura `agora` uma vez, chama `censo_alcance` sob `tranca_em_lote()` e imprime `alcance_d`, `alcance_universo`, `fio_morto_alcance`, `alcance_competencias` e `alcance_cego`. `app/ponto/services/cartorio.py:1320–1328` · `app/escala/services/cadastro_realidade.py:239–243,757–759,1318–1328` · `app/escala/views.py:524–540` · `app/chamados/services/vigia_fio.py:569–587,630–649` · `app/chamados/management/commands/vigiar_fio_morto.py:178–193` · `bin/sonda_leitura.sh:67–94,227–240`

2. **Censo dos campos e funções da fatia.**
   - **Lâmpada C5 e dono.** O cartório produz `nunca_bateu` pela porta de lavra. `colabs_nunca_bateu` lê `veredito`, `data` e `colaborador_id`. Seus consumidores diretos são `_nunca_bateu`, `contador_nunca_bateu` e `vigia_retido_calado`. `_nunca_bateu` escreve `codigo`, `data`, `detalhe` e `dono_do_dia` em memória. `InsumosDoDono.dono` consulta o juiz E6. `um_dono_por_dia` normaliza donos divergentes e `_dono_resolvido` lê `DONO_PELO_JUIZ`. O cartório é produtor da lâmpada. `app/ponto/services/cartorio.py:1320–1328` · `app/ponto/portas/celula.py:1069,1130` · `app/escala/services/cadastro_realidade.py:139–175,221–243,1181–1246` · `app/chamados/management/commands/disparar_perguntas_competencia.py:52–71` · `app/folha/vigia_retido_calado.py:71–80` · `app/ponto/management/commands/e6_oraculo.py:182–195`
   - **Lista.** `lista()` monta assinaturas, `postos`, `linhas` e `por_assinatura`. Leitores diretos são tela/PDF, `ListaDoAdmin` via `dias_na_lista` e `dias_da_pauta_dp`, e os fechadores de C7/C8. `dias_na_lista` lê `colab_id`, `data`, `codigo`, `dono_do_dia` e `encaminhamento`. C5 tem N assinaturas por pessoa, `colabs` distintos e `ocorrencias` por assinatura. A ordenação usa carga e nome. `app/escala/services/cadastro_realidade.py:1104–1126,1151–1174,1249–1282,1318–1328` · `app/templates/escala/cadastro_x_realidade.html:20,31` · `app/chamados/services/vigia_fio.py:185–245` · `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27–34` · `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31–42`
   - **`Empresa.em_rollout`.** O formulário grava pela porta `estrutura`; o Django Admin também deixa o campo editável. Leitores encontrados são o próprio formulário, `_em_operacao`, consultas e painel de colaboradores, painel de chamados, apurador de furos, vigia de cobrança e selo de relatórios. O recorte entra dentro de `censo_alcance` e na chamada de `censo` pelo alarme. A lista conserva a visibilidade da tela, e `censo()` conserva as empresas dadas pelo ensaio de materialização. `app/colaboradores/models.py:45` · `app/colaboradores/views.py:519,545–564,2658` · `app/colaboradores/services/estrutura.py:13–22` · `app/colaboradores/admin.py:7–19` · `app/templates/colaboradores/empresa_form.html:34` · `app/colaboradores/queries.py:65` · `app/chamados/services/painel.py:411` · `app/escala/management/commands/apurar_furos_diarios.py:9` · `app/ponto/services/furos_sem_cobranca.py:59` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:51` · `app/chamados/services/vigia_fio.py:185–198,282–293,319–325,554–560` · `app/chamados/management/commands/vigiar_fio_morto.py:192–193` · `app/chamados/management/commands/materializar_passivo_validado.py:204`
   - **Saída do alcance.** `censo_alcance` produz contadores e `alcance_dias`. O command imprime e carimba, e `fio_estado` lê o carimbo. O backfill E4b lê `sem_porta` e pode escrever pelas portas após revalidar K6. Empresa fora de operação sai desse seletor. O diagnóstico separado de exportadas classe e ainda pode listá-la em `BANG`. O delta da emp1 e a paridade das empresas em operação são [nao verificado]. `app/chamados/services/vigia_fio.py:622–628,698–710` · `app/chamados/management/commands/vigiar_fio_morto.py:220–221,273–307` · `bin/fio_estado.py:148–161` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:79–82,175–202,316–343,383–404`

3. **Leis herdadas.** L-061 manda ler a lâmpada. L-099 destina CADASTRO/BATIDA à mesa do admin e reserva cura estrutural para ESTRUTURA. L-006 e LU2-07 dão a `Empresa.em_rollout` a autoridade sobre operação. O corte de 17/11 já dá `FATO_EM_AUSENCIA` a CADASTRO. Valem ainda origem, um juiz por pergunta, RED primeiro, escopo literal, proteção do gravado exportado e pouso da raia verde. O aval original exige porta existente e publicação junto com o censo. `app/docs/LEIS.md:59,64,95,122,125,131` · `app/docs/CORTES.md:576,587` · `CLAUDE.md:17–37,173–183,278–281,467–470` · `classe_d_na_frente_da_e4d.txt:1`

4. **Contrato de entrada.** Fonte: `dias_que_seguram`, com retenção `furo_espelho`, e porta publicada por `tarefa_do_dia`. Unidade: `(colab_id, data ISO)` deduplicado. Universo: empresas ativas, visíveis e em operação, na competência corrente mais a anterior se K6 disser que ainda não foi entregue. Para cair em **d**, o dia é passado, tem célula, chega sem porta nem destino anterior pela regra, está sem pergunta viva e falta na lista, embora o colaborador esteja nela. C5 lê a janela anterior até ontem, exclui desligados e carrega por janela. A escala é em dias-colab, inteira; `limite` abrevia outras linhas e preserva todos os `sem_porta`. `app/folha/fora_da_folha.py:134–174` · `app/colaboradores/queries.py:78–87` · `app/ponto/services/he_pendente_lavrado.py:215–231` · `app/chamados/services/vigia_fio.py:554–593,622–687` · `app/escala/services/cadastro_realidade.py:139–175,229–240`

5. **Matriz de REDs da fatia pousada.** O resultado histórico dos testes e mutantes está registrado no RELATO. `app/docs/RELATO.md:646,659`

   | Transição | RED, motivo e mutante |
   |---|---|
   | C5 por pessoa → C5 por dia | Data ISO, dois dias distintos e um colab no agregado. A lista precisa nomear o dia. Mata tirar `data`, voltar a um item por pessoa ou retirar C5 do ramo de dono. `app/escala/tests/test_classe_d_c5_por_dia.py:103–140` |
   | Sem porta + CADASTRO/BATIDA → `fio_do_admin` | A mesa lê o dono do dia pela L-099. Mata ignorar data/dono ou recusar BATIDA. `app/escala/tests/test_classe_d_c5_por_dia.py:275–280` · `app/chamados/tests/test_o261e_f5_alcance.py:257–266` |
   | Dia listado + `None`/ESTRUTURA → `e`; só colaborador listado → `d` | Preserva a distinção entre dia presente e ausente. Mata CADASTRO fixo ou classificar pelo colaborador sozinho. `app/escala/tests/test_classe_d_c5_por_dia.py:283–287` · `app/chamados/tests/test_o261e_f5_alcance.py:251–266` |
   | Fora de operação → fora do alarme; tela e ensaio preservados | Mata trocar rollout por visibilidade, retirar o corte da borda, recortar a tela ou filtrar dentro de `censo()`. | `app/escala/tests/test_classe_d_c5_por_dia.py:290–303` · `app/chamados/tests/test_o261_vigia_fio.py:204–248` |
   | Falha C5 → `lista_sem_resposta`, dia contado e inelegível | Falha de leitura preserva o dia no contador. Mata engolir a falha para o vigia ou ignorar o papel no backfill. `app/escala/tests/test_classe_d_c5_por_dia.py:187–201` · `app/chamados/tests/test_e4_backfill.py:149–181` |
   | Janela corta ontem; mais dias usam o mesmo lote | Mata fim integral, carga C5/C11 duplicada ou consulta por dia. `app/escala/tests/test_classe_d_c5_por_dia.py:142–186,219–228` |

6. **Padrão.** `lampada`. O C5 lê o veredito lavrado, e o vigia lê a porta publicada pela tarefa e o dia publicado pela lista. `app/docs/GLOSSARIO.md:13` · `app/docs/RELATO.md:3805` · `app/escala/services/cadastro_realidade.py:168–174` · `app/chamados/services/vigia_fio.py:196–198,633–648`

7. **Mão e pré-requisito.** **Mão dupla** nos nove caminhos identificados e classificados por `bin/mao_unica.py`: `cadastro_realidade.py`, `vigia_fio.py`, commands `vigiar_fio_morto.py` e `backfill_fio_morto_e4b.py`, e testes C5, O261, E4 backfill e E3 C5/C6. O cruzamento comprovado para eventual reedição é **PAR-PELO-TURNO**, em `cadastro_realidade.py`. Os perímetros documentados das demais são RAMO2-HERANCA-VAO no motor, FERIADO-L097-MOTOR em motor/espelho/lavra de HE, OS6 em cartório/lavra, RAZAO-DA-SOBRA em sua própria cura após separar o desenho A, DESLIGADO-PORTA-DO-CHAMADO na porta do chamado, N-PELA-MEDIDA no teto e selos, e CUSTO-DE-COORDENACAO no instrumento e teste de vocabulário. A interseção integral dos diffs em voo é [nao verificado]. `bin/mao_unica.py:199–237` · `app/docs/RELATO.md:16257–16260,16288,16452,16510,16517,16559,16562,16573–16574` · `app/docs/BACKLOG.md:2229–2230`

   O pré-requisito da vaga 4 é **N4 pousada e teto efetivo 4**. A cópia tem teto 3 e marcador 1700. O anexo 1910 reserva a quarta vaga à Espinha, na ordem CLASSE-D → F8 → B2b, com coletor de retidas, OS6(a) e CENSO-F0 na B2b. `bin/codex_vagas.conf:1` · `app/docs/BACKLOG.md:8–9,830,2205` · `app/docs/RELATO.md:13–14,16562` · `espinha_na_vaga_4_2911_1910.txt:1`

8. **Perguntas de lei.** **0 na fatia entregue. 1 de escopo para abrir novo construtor.** `app/docs/RELATO.md:632,646,699` · `CLAUDE.md:35–38,467–470`

   1. O item `E4C-CLASSE-D` da 1910 dá a fatia já pousada por cumprida e passa a vez à F8, ou designa uma fatia residual nominal para a vaga 4? D1 ainda precisa de sonda para ligar os dias remanescentes ao produtor datado e ao dono. O C11 exige pergunta viva. D2 e LU2-08 ficaram fora de R1/LU2-07, e o dono de `FATO_EM_AUSENCIA` já foi cortado. `espinha_na_vaga_4_2911_1910.txt:1` · `app/docs/RELATO.md:632,699` · `app/escala/services/cadastro_realidade.py:554–558` · `app/docs/CORTES.md:587`

   `alcance_d` de hoje, composição nominal da cauda, ancestralidade Git, `verordem` verde na 1910 e vaga 4 efetiva [nao verificado]. [nao verificado]

## 29/11 19:19 · sessao a6abf2eeb541 · - · - · origem=Ronald (tmux)

**Mão única.** O juiz retorna `MAO UNICA: ponto/: app/ponto/services/procedencia_batida.py` para os oito arquivos do brief. O código também classifica todo caminho em `folha/`. A abertura exige dossiê, vaga e pré-requisito pousado. `bin/mao_unica.py:23,199,220,281`; `CLAUDE.md:257,323,436,469,470`.

**Vaga 4.** A cópia traz marcador 1700 e três vagas, com teto três na admissão. O aval fornecido determina N4 primeiro e, na vaga 4, CLASSE-D → F8 → B2b. A regra de cruzamento usa caminhos de arquivos. `app/docs/BACKLOG.md:8,1940`; `bin/codex_vagas.conf:1`; `bin/codex_admissao.py:55,68`; `espinha_na_vaga_4_2911_1910.txt:1`; `CLAUDE.md:323`.

- HERANÇA tem motor, fechamento e espelho no perímetro documentado. `espelho.py` é consumidor de U1, portanto um cruzamento dependeria de incluí-lo no diff F8. `app/docs/BACKLOG.md:2230`; `app/docs/PROMPTS.md:3303,3307`; `app/ponto/services/fechamento.py:176`; `app/ponto/services/espelho.py:770`.
- L097 tem motor no perímetro documentado. PAR tem pareamento e Gestão HE, com RAMO2-B e HERANÇA como pré-requisitos próprios. `app/docs/BACKLOG.md:2220,1940,2066`; `app/ponto/motor_calculo_v2.py:1587`; `app/ponto/turnos.py:1192`.
- OS6 cruza o fluxo por calendário → tarefa do dia → retrato. A guarda (a) e o CENSO-F0 seguem para B2b. RAZÃO aponta para classificador de órfãs, porta HE e vigia de hora. `app/docs/PROMPTS.md:3293,3303`; `app/colaboradores/services/calendario.py:125`; `app/chamados/services/tarefa_do_dia.py:764`; `app/docs/BACKLOG.md:2139`.
- DESLIGADO engloba `chamados/models.py`, arquivo potencialmente comum se F8 ampliar a face de autoria V. N4 usa conf, admissão, wrapper e selo. CUSTO cobre `bin/`, `CLAUDE.md` e selo de vocabulário, conforme as fatias documentadas. `app/docs/BACKLOG.md:2229,2205,2285`; `app/docs/PROMPTS.md:3064,3066,3200,3201,3309`. Interseção dos diffs completos das oito raias [nao verificado].

**Leis e deltas decisivos.** O corte F8 preserva a validação legada quando a resposta posterior é sintética. O código já a preserva e tem teste que distingue a resposta humana posterior. A Grade-Mestra conserva a pergunta antiga. O segundo corte fixa texto corrente para leitores e SILÊNCIO. `app/docs/CORTES.md:565,587`; `app/docs/GRADE-MESTRA.md:1858`; `app/chamados/models.py:4513,4533,4567`; `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:112,118`. A composta entrega os instantes do ato e o texto corrente da projeção, considerado no RED da resposta existente somente no ato. A face `leitura` entrega três valores e não expõe autoria V. `app/chamados/models.py:19,4548,4573,4660`; `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:496,532`. Padrão **Parallel Change / Expand-Contract**. `app/docs/GLOSSARIO.md:19`; `app/docs/PLANO-PADROES.md:88`; `app/docs/LEIS.md:148`.

**Pousos documentados.** E3-R3 `f8ee770a5`, F1 B1 `3adf703e3`, B2a `c26d0941f` como ponta da raia, F2 P2 `8ae23ad62`, F4 `b9ba42282`, F5-INSTANTE `eb3611186`, FDS `2ec3775a5`, AUSÊNCIA `e62b7091c`. `app/docs/BACKLOG.md:772,827,2698,2272,2237,847`; `app/docs/CORTES.md:571`. Histórico Git indisponível nesta cópia fornecida por `git archive`. `CLAUDE.md:381`; `bin/codex_pergunta.sh:34`.

**Sonda sem executar.** `python manage.py flip_automatico --dias 30`, no diretório `app`, usa `avaliar_fila` e retorna antes de aplicar. Para a fonte exata U2, o corpo da sonda futura chama `fila_flip_recusas(30)` e conta itens e batidas distintas. `app/ponto/management/commands/flip_automatico.py:14,32,50`; `app/ponto/services/flip_auto.py:116`; `bin/sonda_leitura.sh:55`.

## 29/11 19:19 · sessao e6bacaf31ced · - · - · origem=Ronald (tmux)

**Lei 0 para F8.** A validação humana do passivo permanece quando a resposta posterior é sintética. O texto corrente é a fonte para leitores e SILÊNCIO. A foto do ato fica no histórico. `app/docs/CORTES.md:565`, `app/docs/CORTES.md:587`, `app/chamados/models.py:4513–4522`, `app/chamados/models.py:4548–4573`, `app/chamados/models.py:4660–4668`.

**3/9 migraram o instante no ponto antigo, 4/9 já nomeiam C21.** U3, U7 e U8 usam a leitura composta. U6 chama C21 pela face SQL de duas colunas e depois C6, que lê o ato. U1 e U2 ainda leem validação da projeção. U4 conserva a via pela exceção A06. U5 já usa C6 sob trava e grava SILÊNCIO com texto corrente e carimbo do mesmo ato. U9 exibe o texto corrente e calcula `ainda_viva` por C6. `app/ponto/services/cartorio.py:1690–1705`, `app/colaboradores/services/ficha.py:166–173`, `app/folha/previa.py:139–147`, `app/colaboradores/services/calendario.py:498–508`, `app/chamados/juizes.py:1502–1524`, `app/chamados/juizes.py:1679–1684`, `app/ponto/services/procedencia_batida.py:65–76`, `app/ponto/services/flip_auto.py:126–140`, `app/docs/BACKLOG.md:2415`, `app/ponto/services/veredito_celula.py:180–202`, `app/ponto/services/dia_do_colab.py:62–71`.

**REDs do saldo.** U1 precisa provar instante e autor da mesma validação, queda para C quando há ato compensador e preservação do limite de uma query. A face pública atual devolve instante e texto, sem autor. Em U2, a fronteira de dias precisa ler o instante vigente e manter a recusa técnica. Em U6, o mutante que mantém o pré-filtro cru perde a resposta do ato sem carimbo. Em U5 e U9, uma foto histórica com texto diferente deve morder o mutante que a exibe ou grava como texto corrente. `app/chamados/models.py:17–25`, `app/chamados/models.py:3727–3749`, `app/ponto/tests/test_procedencia_batida.py:117–128`, `app/chamados/tests/test_a27_recusa_com_dono.py:73–87`, `app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:51–71`, `app/chamados/tests/test_e1_v5_portas_backfill.py:85–94`, `app/docs/CORTES.md:587`.

**Sonda proposta.** `SOMBRA_ARVORE=<copia>/app bin/sombra.sh --rodar <script_f8.py> f8` com `procedencia`, `fila_flip_recusas` e `avaliar_fila`, a oferta pelo `contexto_calendario` e a propagação por `tarefa_do_dia`. `vigia_texto_resposta.contar` mede divergência de texto em lote. Resultados atuais, custo SQL, tamanho real da fila e existência do script proposto [nao verificado]. `bin/sombra.sh:13–16`, `bin/sombra.sh:483–493`, `app/ponto/services/procedencia_batida.py:54`, `app/ponto/services/flip_auto.py:116`, `app/ponto/services/flip_auto.py:250`, `app/colaboradores/services/calendario.py:188`, `app/chamados/services/tarefa_do_dia.py:748–769`, `app/chamados/services/vigia_texto_resposta.py:11–25`.

## 29/11 19:18 · sessao ef3ee4682567 · - · - · origem=Ronald (tmux)

R1 e LU2-07 já estão na cópia. O pouso registrado foi `16630e80c`, merge de `803b8f8e8`, e a fila de oito achados do opus é separada. A cópia veio sem `.git`, portanto a filiação ao HEAD informado está [nao verificado]. `app/docs/RELATO.md:632-646`, `app/docs/BACKLOG.md:2166`, `app/escala/services/cadastro_realidade.py:205-243`, `app/chamados/services/vigia_fio.py:554-583`.

**Censo.** O cartório grava `nunca_bateu` pela porta da célula. `colabs_nunca_bateu` lê essa lâmpada e os três leitores diretos são `_nunca_bateu`, o contador de disparo e o vigia da folha. `lista()` monta a assinatura em memória, `um_dono_por_dia` normaliza divergências e `dias_na_lista` projeta dia e dono. `ListaDoAdmin` lê a projeção para os dois censos, e tela, PDF e fechadores C7/C8 leem a lista. `app/ponto/services/cartorio.py:1320-1328`, `app/ponto/portas/celula.py:1069-1130`, `app/escala/services/cadastro_realidade.py:139-243,1044-1053,1104-1126,1181-1271,1315-1328`, `app/chamados/management/commands/disparar_perguntas_competencia.py:52-71`, `app/folha/vigia_retido_calado.py:71-80`, `app/chamados/services/vigia_fio.py:185-241`, `app/templates/escala/cadastro_x_realidade.html:20,31`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27-34`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31-42`.

`censo_alcance` é lido pelo vigia e pelo backfill E4b. O backfill executa atos pelas portas após revalidar K6, e o ramo complementar de exportadas ainda pode exibir emp1 como diagnóstico BANG. `censo` simples conserva o universo do reparo, e o command recorta somente seu uso de alarme. `app/chamados/management/commands/vigiar_fio_morto.py:184-193,273-307`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82,175-202,316-343,383-404`, `app/chamados/services/vigia_fio.py:282-293`, `app/chamados/management/commands/materializar_passivo_validado.py:204`.

**Contrato.** Um colab-dia retido por `furo_espelho`, em empresa ativa, visível e em rollout, na competência corrente ou anterior enquanto K6 disser que falta entregar. O juiz publica a porta. `alcance_d` requer dia passado com célula, sem porta, sem balde legal, sem véu nem pergunta viva, colaborador presente e dia ausente da lista. `limite` abrevia apenas a amostra de outras rotas. O C5 lê as duas janelas até ontem e exclui desligados. `app/folha/fora_da_folha.py:134-174`, `app/colaboradores/queries.py:78-87`, `app/ponto/services/he_pendente_lavrado.py:215-231`, `app/chamados/services/vigia_fio.py:550-589,622-706`, `app/escala/services/cadastro_realidade.py:139-175`.

**REDs.** Em `app/escala/tests/test_classe_d_c5_por_dia.py`, `:103` mata tirar data ou publicar uma assinatura por pessoa, `:112,119` matam dono fixo, `:134` mata tirar ramo/C5 do conjunto do juiz, `:142,167` matam fim integral ou carga paralela C5/C11, `:187` mata engolir falha da C5 no vigia, `:219` mata consultas por dia, `:275` exige CADASTRO na mesa do admin, `:283` exige None em causa e, `:290,300` matam recorte por visibilidade ou recorte na tela. `app/chamados/tests/test_o261e_f5_alcance.py:251-266,523-526` fecha causa d, BATIDA, ESTRUTURA e ausência de dono. `app/chamados/tests/test_o261_vigia_fio.py:204,225,235` fecha o alarme, o universo vazio e o censo do reparo. `app/chamados/tests/test_e4_backfill.py:149-181` mata transformar erro de lista em candidato ao backfill. O RED/GREEN histórico está registrado em `app/docs/RELATO.md:646`. Execução nesta cópia [nao verificado].

**Número.** `31` é a recontagem de 24/11. `22` é o critério de projeção no mesmo snapshot, pelo recorte de sete dias emp1 e a datação de dois C5. Hoje é [nao verificado]. A sonda usa `SONDA_ARVORE="$PWD/app" bash bin/sonda_leitura.sh --sombra <arquivo.py>`, chamando `censo_alcance(agora=timezone.now())` e imprimindo `alcance_d`, `fio_morto_alcance`, `alcance_universo` e `alcance_cego`. `app/docs/RELATO.md:699`, `app/chamados/services/vigia_fio.py:524,698-706`, `bin/sonda_leitura.sh:225-240`.

## 29/11 19:18 · sessao 322a6f8dcea8 · - · - · origem=Ronald (tmux)

- **Identidade e estado.** `E4C-CLASSE-D` é a obra `CLASSE-D-NA-FRENTE-DA-E4D`. `FIO-MORTO-CLASSE-D` foi a leitura de 212 dias e `CLASSE-D-FILA-OPUS-2411` é a fila sem vez de oito achados do pouso. R1 + LU2-07 constam fechadas no merge `16630e80c` de `803b8f8e8`. A cópia veio sem metadados Git e esses hashes são do relato. `app/docs/BACKLOG.md:2342`, `app/docs/BACKLOG.md:2166`, `app/docs/RELATO.md:632`, `app/docs/RELATO.md:633`, `app/docs/RELATO.md:3777`.
- **Leis e padrão.** L-099 determina CADASTRO/BATIDA à lista do admin e ESTRUTURA como cura. L-006 e CORTE-LU2-07 dão `Empresa.em_rollout` como autoridade, pela UI. L-061 fixa a leitura da lâmpada e L-007 preserva o escritor canônico. `lampada` é o padrão nominal, registrado no brief antigo. Leitura da fonte, RED e escopo literal em `CLAUDE.md:17`, `CLAUDE.md:28`, `CLAUDE.md:35`, `CLAUDE.md:37`. `app/docs/LEIS.md:122`, `app/docs/LEIS.md:64`, `app/docs/CORTES.md:576`, `app/docs/LEIS.md:95`, `app/docs/LEIS.md:65`, `app/docs/GLOSSARIO.md:13`, `app/docs/RELATO.md:3805`.
- **Mão e voo.** Mão dupla, rc 0 do classificador estático nos sete caminhos identificados desta fatia, `cadastro_realidade.py`, `vigia_fio.py`, `vigiar_fio_morto.py`, `backfill_fio_morto_e4b.py` e seus três testes. PAR é conflito nominal comprovado em `cadastro_realidade.py::lista`, C9 após `um_dono_por_dia`. Núcleos documentados das demais obras são RAMO2-HERANÇA e FERIADO no motor, FERIADO também espelho/lavra de HE, OS6 no cartório/CSF, RAZÃO na sobra lavrada, DESLIGADO em modelos/ações, N4 em admissão/configuração e CUSTO F4 em `app/pautas/tests/test_contract_vocabulario.py`. Interseção integral com essas wts [nao verificado]. `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `app/docs/RELATO.md:16257`, `app/docs/RELATO.md:16288`, `app/docs/RELATO.md:16574`, `app/docs/RELATO.md:16474`, `app/docs/RELATO.md:16517`, `app/docs/RELATO.md:16559`, `app/docs/RELATO.md:16467`, `app/docs/BACKLOG.md:2229`, `app/docs/RELATO.md:16562`, `app/docs/RELATO.md:16503`.
- **Pré-requisito e perguntas.** A cópia marca 1700 e `vagas_codex=3`; N4 está documentada na wt `ca25f1051`. Vaga 4 depende de N4 pousada e publicação da ordem 1910. Há zero lei para refazer a fatia fechada. A questão operativa é corrigir a primeira puxada para F8 ou obter escopo nominal para um residual que uma sonda confirme; a fila do opus tem estado próprio. D1/D2/LU2-08 ficaram fora da fatia. Já há lei para `FATO_EM_AUSENCIA` e parcial sem período como CADASTRO. O Retrato projeta destinos por motivo, mas isso independe de colocar o dia na CxR. `app/docs/BACKLOG.md:8`, `bin/codex_vagas.conf:1`, `app/docs/RELATO.md:16562`, `CLAUDE.md:436`, `CLAUDE.md:470`, `app/docs/RELATO.md:699`, `app/docs/CORTES.md:587`, `app/docs/CORTES.md:462`, `app/folha/portas_retencao.py:37`, `app/folha/portas_retencao.py:96`, `app/escala/services/cadastro_realidade.py:554`.
- **Medida.** 31 foi a medição de 24/11 pré-cura. A projeção de 22 pertence àquele mesmo snapshot. Os 21 `fio_ninguem_nao_sei` do FDS diferem em universo e métrica. O valor atual de `censo_alcance(..., agora=...)['alcance_d']` [nao verificado]. `app/docs/RELATO.md:699`, `app/docs/RELATO.md:15043`, `app/chamados/services/vigia_fio.py:524`, `app/chamados/services/vigia_fio.py:680`.

## 29/11 19:18 · sessao 2131fd6e8c1c · - · - · origem=Ronald (tmux)

**Censo da cópia.** Três das nove unidades já leem o instante da resposta pelo ato composto. U3, U7 e U8 conservam o texto corrente, conforme o corte. U6 usa o C6 pelo ato para vitalidade, com pré-filtro da resposta pela coluna. U5 e U9 também consultam C6 para seleção ou vitalidade. (`app/chamados/models.py:4660–4668`, `app/chamados/juizes.py:1502–1505`, `app/docs/CORTES.md:587`)

| Unidade | Leitura atual |
|---|---|
| U1 Procedência | V e C por autor/instante da coluna. A interface pública do ato hoje devolve o instante de V, e a redução interna mantém a linha efetiva. (`app/ponto/services/procedencia_batida.py:69–76`, `app/chamados/models.py:4572–4595`) |
| U2 Flip | Via, janela de V e motivo técnico da coluna. A face SQL de V devolve presença, portanto o corte de dias exige o instante vigente. (`app/ponto/services/flip_auto.py:126–140`, `app/chamados/models.py:3727–3749`) |
| U3 Cartório | Isenção da resposta usa C21 sobre a composta. (`app/ponto/services/cartorio.py:1690–1696`) |
| U4 FIO-DUP | Via `duplicata` da coluna, decisão pela transição existente. (`app/ponto/services/cartorio.py:1700–1706`) |
| U5 Fechamento | C6 seleciona sob trava. `SILENCIO` grava o texto corrente e `ato_em` do mesmo carimbo. (`app/ponto/services/veredito_celula.py:189–202`, `app/chamados/models.py:3553–3574`) |
| U6 Calendário | SQL lê resposta da coluna. C6 lê vitalidade no `agora`. RED já indicado: resposta futura ainda qualifica no pré-filtro e a pergunta pode continuar viva sem resposta naquele horizonte. (`app/colaboradores/services/calendario.py:498–511`, `app/chamados/juizes.py:1486–1524`, `app/chamados/juizes.py:1679–1684`, `app/docs/RELATO.md:3011`) |
| U7 Ficha | `respostas_sem_veredito` e C21 sobre a composta. (`app/colaboradores/services/ficha.py:166–173`, `app/chamados/models.py:2024–2036`) |
| U8 Prévia | C21 sobre a composta, com prefetch. (`app/folha/previa.py:64–67`, `app/folha/previa.py:139–147`) |
| U9 Dia do colaborador | Texto corrente para exibição e C6 para `ainda_viva`. (`app/ponto/services/dia_do_colab.py:64–71`) |

**Escritores.** A sequência tem uma porta de inserção, `DecisaoPergunta.registrar`. R nasce assinada ou no carimbo, passa pelas portas humana, automática e da trilha e limpa por reabertura, ressuscitação e devolução L-130. V passa pela validação, carimbo e devoluções, com as limpezas de R pertinentes. C/via passam pelo carimbo e pelo descarimbo individual ou em lote. As escritas só de via incluem fato no espelho e relavra. O motivo técnico tem escritores adicionais ao par do brief, incluindo `carimbar_identidade` para dedup/materializador, pendência do materializador e resposta humana de escape. (`app/chamados/models.py:3322–3327`, `app/chamados/models.py:3421–3423`, `app/chamados/models.py:3481–3522`, `app/chamados/models.py:3565–3596`, `app/chamados/models.py:3673–3685`, `app/chamados/models.py:4788–4827`, `app/chamados/models.py:1681–1731`, `app/chamados/services/disputa_emissao.py:1532–1571`, `app/chamados/services/disputa_emissao.py:1665–1718`, `app/chamados/services/disputa_emissao.py:1762–1802`, `app/chamados/services/validacao.py:171–178`, `app/chamados/services/validacao.py:310–316`, `app/chamados/services/validacao.py:388–396`, `app/chamados/services/validacao.py:485–490`, `app/chamados/services/validacao.py:1013–1021`, `app/chamados/services/fio.py:1754–1757`, `app/chamados/services/materializacao.py:1482–1483`, `app/chamados/services/materializacao.py:1800–1824`, `app/chamados/services/relavra_via.py:125–127`)

**Lei 0.** O passivo com R sintética posterior mantém V. Resposta humana posterior derruba V, com RED no teste da face. Leitores F8 e seu `SILENCIO` mantêm o texto corrente mesmo se a foto do último ato divergir. A Grade-Mestra ainda registra a pergunta de V antiga. (`app/docs/CORTES.md:565`, `app/docs/CORTES.md:587`, `app/chamados/models.py:4513–4522`, `app/chamados/models.py:4533–4545`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:112–135`, `app/docs/GRADE-MESTRA.md:1858`)

## 29/11 19:17 · sessao d36c08dc82d1 · - · - · origem=Ronald (tmux)

- **Identidade e pouso.** `E4C-CLASSE-D` aponta para `CLASSE-D-NA-FRENTE-DA-E4D`. A leitura `FIO-MORTO-CLASSE-D` apurou 212, e `CLASSE-D-FILA-OPUS-2411` reúne oito itens residuais sem vez. R1 + LU2-07 estão na cópia e o RELATO registra a obra fechada, merge `16630e80c` de `803b8f8e8`, deploy rc 0. Sem `.git` na cópia, HEAD e git log [nao verificado]. `app/docs/BACKLOG.md:2166,2342`, `app/docs/RELATO.md:632–635,646,3837`, `app/escala/services/cadastro_realidade.py:205–243`, `app/chamados/services/vigia_fio.py:554–560`.
- **Número.** 31 foi o resultado pré-cura de 24/11, decomposto em 7 emp1, 2 C5, 2 `fato_em_ausencia` e 20 `indefinida`. 22 é a expectativa do brief para a mesma fotografia. A volta 3 declara a sombra pós-P2 incompleta. Os 21 `fio_ninguem` da J.A são outro recorte. `alcance_d` hoje [nao verificado]. `app/docs/RELATO.md:646,699,15043–15045`, `app/docs/BACKLOG.md:2236`, `brief.md:38–42`.
- **Medida e mapa.** `censo_alcance(agora=agora)` mede `alcance_d` em dia-colab retido por `furo_espelho` na Folha, com célula, sem porta publicada, sem pergunta viva e sem item para o dia de um colaborador presente na lista. A Escala fornece C5 pela lâmpada `CelulaDia.veredito`, com o dono de `InsumosDoDono`; Chamados consome `ListaDoAdmin` e a porta publicada de `tarefa_do_dia`; o backfill consome `sem_porta` e marca lista sem resposta como inelegível. `app/folha/fora_da_folha.py:134–174`, `app/escala/services/cadastro_realidade.py:168–174,205–243`, `app/chamados/services/vigia_fio.py:185–216,524–537,554–593,630–705`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:79–82,335–341`.
- **Sonda descrita.** `SONDA_ARVORE=/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app bash bin/sonda_leitura.sh --sombra <sonda_censo_alcance.py>`. O script lê o relógio uma vez, chama a função sob `tranca_em_lote()` e imprime `alcance_d`, `alcance_universo`, `fio_morto_alcance`, `alcance_competencias` e `alcance_cego`. O wrapper monta a cópia e requer arquivo do chamador. `bin/sonda_leitura.sh:56,67,84–94,227–240`, `app/chamados/management/commands/vigiar_fio_morto.py:178–193`, `app/chamados/services/vigia_fio.py:561–587,698–705`.
- **Abertura.** A cópia ainda tem topo 1700 e três vagas. O aval 1910 exige a quarta vaga após N4. O escopo de uma nova cura precisa ser identificado porque R1/LU2-07 já fechou e a fila do opus está sem vez. Se a nova fatia tocar `cadastro_realidade.py`, há interseção comprovada com PAR-PELO-TURNO. Dono de `FATO_EM_AUSENCIA` já é CADASTRO pelo corte. `app/docs/BACKLOG.md:8–9,2166`, `bin/codex_vagas.conf:1`, `espinha_na_vaga_4_2911_1910.txt:2`, `app/docs/RELATO.md:632,16260,16529,16562`, `app/docs/CORTES.md:587`.

## 29/11 19:14 · sessao 8ab42f9e4968 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA a c15 em (c) e (d).** O candidato a CSF recebe o relógio do ato, mas a leitura do fio que alimenta a impressão, o E2 e o fecho ainda usam relógios próprios. Os REDs de banco também deixam de fora o fecho ordinário com destino direto e o consumo dos eventos da segunda lavra. `app/ponto/services/cartorio.py:985`, `app/ponto/services/cartorio.py:1479`, `app/chamados/reconciliador.py:783`, `app/chamados/models.py:256`, `app/ponto/tests/test_csf_turno_sem_marcos.py:325`, `app/ponto/tests/test_csf_turno_sem_marcos.py:342`.

Rodei em somente leitura. Passaram os **18 testes de adesão**, os **31 testes do recorte sem banco com dublês mínimos de Django** e o **selo AST da espinha desligada**. A execução local do módulo ORM parou no import de `django.contrib`. O `OK, Ran 12950` foi informado no enunciado. A confirmação independente desse resultado, a mordida ORM e os efeitos em produção ficam **[nao verificado]**. `app/ponto/tests/test_adesao_cartorio_memoria.py:32`, `app/ponto/tests/test_e3_nb_impressao_memoria.py:187`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:123`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5`.

### (a) FILA — proteção geral depois do fecho

A c15 retirou `_tl.csf_vetado`, o `append` de `veto_anterior`, o `continue` especial, `pergunta_vetada_no_csf` e o retorno antecipado de S2. O memo K6 é local ao corpo. B5.3b e O222 reabrem o corpo com nova leitura de adesão e chamados e com `compor_csf=False`. As filas do ato são drenadas e limpas no `finally`. Há uma sobra observável entre passadas: se a segunda lavra cair em `nunca_bateu`, ela grava protestos vazios e deixa o `out['cods'][dia]` da primeira passada. O teste afirma expressamente essa divergência. `app/ponto/services/cartorio.py:993`, `app/ponto/services/cartorio.py:1091`, `app/ponto/services/cartorio.py:1149`, `app/ponto/services/cartorio.py:1170`, `app/ponto/services/cartorio.py:1366`, `app/ponto/services/cartorio.py:1395`, `app/ponto/services/cartorio.py:1442`, `app/chamados/veredito_lavrado.py:254`, `app/ponto/tests/test_adesao_cartorio_memoria.py:535`.

O fecho ordinário pode retirar o CSF **no mesmo ato**. O gate pula a pergunta de competência entregue. Se o chamado fechar, B5.3b relê os vivos e o suprajuiz deixa de emitir CSF quando perde o último protestante. Com destino direto, `_gravar_estado` também pode chamar S2 e salvar os três campos da lavra da pergunta. Se uma lavra posterior deixar a célula em `concorde`, o consumidor pode voltar a selecionar a pergunta para `celula_absolveu`, conforme C6, C20 e a porta de carimbo. É a lacuna da proteção no escritor. Gravação efetiva nesses casos em produção **[nao verificado]**. `app/chamados/models.py:315`, `app/chamados/models.py:383`, `app/chamados/veredito_lavrado.py:270`, `app/ponto/services/cartorio.py:1693`, `app/ponto/services/cartorio.py:1091`, `app/ponto/supra_juiz.py:480`, `app/chamados/reconciliador.py:695`, `app/chamados/reconciliador.py:747`, `app/chamados/reconciliador.py:783`.

### (b) SEM ACHADO — guarda larga e lavra ordinária

Encontrado um candidato, a consulta usa só `celula_id`. Ela inclui perguntas validadas, materializadas e de outras disputas ligadas à célula. F6 reúne o dia da pergunta e o dia gravado para perguntas de fato. O cartório acrescenta `cel.data` e chama **um** `veto_de_competencia`, que delega a K6. Entregue ou indecidível mantém a classificação ordinária e incrementa o contador. A lavra do dia aberto segue, inclusive a das demais células do lote, conforme L-124. `app/ponto/services/cartorio.py:1561`, `app/ponto/services/cartorio.py:1573`, `app/ponto/services/cartorio.py:1973`, `app/chamados/services/fio.py:1470`, `app/chamados/services/fio.py:1501`, `app/chamados/services/vigia_fio.py:845`, `app/docs/LEIS.md:145`, `app/ponto/tests/test_adesao_cartorio_memoria.py:273`, `app/ponto/tests/test_adesao_cartorio_memoria.py:542`.

**Custo contado pelo código.** Por célula que chega à guarda, há uma leitura de todas as perguntas e uma releitura dos dias gravados. Cada competência distinta alcançada antes do curto-circuito custa uma chamada a K6 por corpo. K6 faz uma consulta ao TXT e, se houver registros, outra para anotar a vigência. Antes da guarda, cada chamado examinado pode carregar as ancoradas e suas decisões, além das leituras condicionais de C6, premissa e O168. Tempo e volume em produção **[nao verificado]**. `app/ponto/services/cartorio.py:1442`, `app/ponto/services/cartorio.py:1564`, `app/chamados/services/fio.py:1513`, `app/chamados/models.py:361`, `app/chamados/reconciliador.py:287`, `app/ponto/supra_juiz.py:573`, `app/chamados/services/vigia_fio.py:849`, `app/folha/export.py:693`, `app/folha/models.py:207`.

### (c) BLOQUEIA — relógio fora da borda

A chamada nova passa `hoje` e `agora` ao C6, que os usa na projeção temporal, na janela e na classificação da falta. Antes dela, `fio_vivo` chama C6 sem os dois argumentos e seu resultado entra na impressão, que pode pular a célula antes de chegar à composição. Depois da lavra, o E2 chamado pelo cartório volta a consultar C6 sem o instante e chama `carimbar` sem `quando`. O gate repete C6 sem relógio, `_gravar_estado` lê `_tz.now()` e S2 lê `timezone.now()`. No avulso, `localdate()` e o teto do turno também podem usar a hora corrente mesmo com `agora` fornecido. O R4 cobre a chamada direta do candidato com dublês para as dependências. `app/ponto/services/cartorio.py:985`, `app/chamados/juizes.py:1505`, `app/chamados/juizes.py:1571`, `app/ponto/services/cartorio.py:1479`, `app/ponto/services/cartorio.py:1503`, `app/chamados/juizes.py:1622`, `app/ponto/services/cartorio.py:1068`, `app/chamados/reconciliador.py:699`, `app/chamados/reconciliador.py:783`, `app/chamados/models.py:3461`, `app/chamados/models.py:387`, `app/chamados/models.py:256`, `app/chamados/veredito_lavrado.py:271`, `app/ponto/services/cartorio.py:2152`, `app/ponto/services/cartorio.py:2179`, `app/ponto/tests/test_adesao_cartorio_memoria.py:239`, `app/docs/PLANO-PADROES.md:97`.

### (d) BLOQUEIA — mordida e alcance dos REDs

| RED | Verificação |
|---|---|
| **R2** | Em memória, composição desligada e veto liberado falharam no contador. O mutante que repõe CSF na releitura falhou na sequência das duas lavras. `app/ponto/tests/test_adesao_cartorio_memoria.py:217`, `app/ponto/tests/test_adesao_cartorio_memoria.py:530`. |
| **R4** | O mutante que omite os dois argumentos falhou por chamada a `localdate()`. A prova direta confere a janela e o `agora` entregue à falta. `app/ponto/tests/test_adesao_cartorio_memoria.py:260`. |
| **R5** | Composição desligada e veto sempre ligado falharam em `cods == []`. Retirar o dia da célula também matou o RED específico de K6 pela data da célula. `app/ponto/tests/test_adesao_cartorio_memoria.py:270`, `app/ponto/tests/test_adesao_cartorio_memoria.py:289`, `app/ponto/tests/test_adesao_cartorio_memoria.py:522`. |
| **R1/R3** | A segunda lavra exige impressão nova, `cods=[]`, protestos vazios e ausência de retenção. A pergunta tem foto integral, decisões, `materializada_em=None` e zero `save`. A âncora pela disputa, com destino nulo, tira a pergunta do alvo de S2. O teste não consome os eventos da segunda lavra. A memória da c14 já era reiniciada entre atos, portanto o mutante proposto de reaproveitar o CSF persistido cobre outro mecanismo. Execução e mordida ORM **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:234`, `app/ponto/tests/test_csf_turno_sem_marcos.py:342`, `app/ponto/tests/test_csf_turno_sem_marcos.py:368`, `app/chamados/models.py:315`, `c14/opus/laudo.md:4`. |
| **R6** | As duas variantes conferem `cods`, protestos relidos, retenção, IDs novos, chamada ao E2 real e `processado_em` para cada ID da primeira lavra. O segundo `cods` é a leitura do mesmo `out`. A pergunta aberta adicional segura o chamado no gate, retirando o fecho ordinário que os casos da c14 exigiam. A cobertura desse fecho passou ao dublê de R2. Execução e mordida ORM **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:271`, `app/ponto/tests/test_csf_turno_sem_marcos.py:308`, `app/ponto/tests/test_csf_turno_sem_marcos.py:325`, `app/ponto/tests/test_adesao_cartorio_memoria.py:329`, `c14/opus/laudo.md:4`. |

### (e) FILA — `cods` pode descrever a passada anterior

**Zero `except` novos** no diff fornecido. O erro da consulta nova propaga. Os fallbacks novos são de carregamento: anotação ausente permite pré-carregar chamados, e `chamados=None` leva à consulta no corpo quando há adesão. `None` no veto já significa dia indecidível. Os predicados novos selecionam candidatos com autoridades existentes, e a reclassificação volta ao mesmo suprajuiz. As escritas persistidas passam pelas portas existentes. `app/ponto/services/cartorio.py:1016`, `app/ponto/services/cartorio.py:1396`, `app/ponto/services/cartorio.py:1564`, `app/chamados/services/fio.py:1470`, `app/ponto/services/cartorio.py:1581`, `app/ponto/services/cartorio.py:1976`, `app/chamados/reconciliador.py:699`.

| Campo | Quem escreve → quem lê |
|---|---|
| `Batida.colaborador_id`, `timestamp`, `retratada_em`; primeira batida e `adesao` | Registro, retratação e restauração → `batidas_apuraveis` → `primeira_batida` → cartório e suprajuiz. `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:287`, `app/ponto/registro_batida.py:305`, `app/ponto/turnos.py:2960`, `app/ponto/services/adesao.py:30`, `app/ponto/services/cartorio.py:1278`, `app/ponto/services/cartorio.py:1434`. |
| Célula `pk`, colaborador, `data`, `dna`, `trabalha`, vínculo; colaborador `empresa`, `data_demissao`, `isento_ponto`; corte da empresa | Cadastro e portas de geração/edição → cartório, juiz do fato, classificador e janela de K6. `app/colaboradores/services/colaborador.py:126`, `app/colaboradores/views.py:182`, `app/colaboradores/views.py:556`, `app/ponto/portas/celula.py:293`, `app/ponto/portas/celula.py:655`, `app/ponto/services/cartorio.py:1216`, `app/ponto/services/cartorio.py:1561`, `app/chamados/juizes.py:100`, `app/ponto/janelas.py:36`. |
| Chamado `pk`, `celula_id`, `modulo_origem`, `subcategoria`, `contexto_json`, `status_local`, `resolvido_em`, `via_encerramento`; `_tem_chamado_vivo_de_batida` | Emissor/portas de nascimento e atualização de marcos gravam os insumos. `_gravar_estado` grava a transição. Catálogo, cartório, gate e S143 leem. O `Exists` do avulso produz a anotação transitória que `julgar_colab` lê. `app/ponto/management/commands/processar_alertas_avancados.py:121`, `app/ponto/management/commands/detectar_ausencias.py:544`, `app/chamados/models.py:233`, `app/ponto/services/cartorio.py:132`, `app/ponto/services/cartorio.py:964`, `app/chamados/models.py:683`, `app/chamados/signals.py:91`, `app/ponto/services/cartorio.py:2163`, `app/ponto/services/cartorio.py:1020`. |
| Pergunta `pk`, `disputa_id`, `celula_id`, `chamado_destino_id`, `motivo`, `instancia_marco`, `conversa`, `data_evento`; disputa `fechada_em` | Nascimento, reuso, reaponte, rechaveamento e `DisputaSupervisao.fechar` → candidato, F6, gate, E2 e S143. `data_evento` tem dois significados declarados: dia do turno no fato e dia civil na conversa. F6 exclui a data da conversa. `app/chamados/models.py:2191`, `app/chamados/models.py:3271`, `app/chamados/models.py:3318`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1084`, `app/chamados/services/fio.py:1194`, `app/chamados/juizes.py:339`, `app/ponto/services/cartorio.py:982`, `app/chamados/services/fio.py:1517`, `app/chamados/services/disputa_emissao.py:2044`. |
| Resposta, validação, `materializada_em`, `materializada_por_id`, `via_resolucao`, decisões e `veredito_lavrado`/`julgado_em`/`janela_expira_em` | Emissão/validação e carimbo gravam a projeção pela porta da pergunta e `DecisaoPergunta.registrar`. S2 calcula seus três campos e grava por `save` ou pela porta de lote. C6, O168, E2 e a tarefa do dia leem. `app/chamados/services/disputa_emissao.py:1532`, `app/chamados/services/validacao.py:164`, `app/chamados/models.py:3420`, `app/chamados/models.py:3523`, `app/chamados/veredito_lavrado.py:240`, `app/chamados/veredito_lavrado.py:254`, `app/chamados/juizes.py:1502`, `app/ponto/supra_juiz.py:573`, `app/chamados/reconciliador.py:747`, `app/chamados/services/tarefa_do_dia.py:440`. |
| `cods`, `ata`, `veredito`, `veredito_via`, `veredito_em`, `protestos`, status, `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | Suprajuiz → cartório → `lavrar_veredito`/`carimbar`. O cartório usa `cods` para classificação e para escolher dias da fábrica. C6/E2 leem a célula; a folha deriva a retenção de veredito/protestos e `o_que_segura` a publica. A divergência de `cods` no ramo sem adesão está em (a). `app/ponto/supra_juiz.py:480`, `app/ponto/services/cartorio.py:1104`, `app/ponto/services/cartorio.py:1584`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1231`, `app/folha/export.py:1409`, `app/folha/fora_da_folha.py:302`. |
| `hoje`/`agora`, memo K6, filas e contador de proteção | Bordas fornecem os instantes. Corpo e vigia alimentam o memo. O corpo escreve `julgadas`, `reconciliados`, `rejulgar`, `_adiados_pela_lampada` e `csf_competencia_protegida`; o orquestrador consome as filas, o comando e os REDs leem os contadores. O contador agrega veto por entrega ou por data indecidível e pode subir em dry-run. `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:1061`, `app/ponto/services/cartorio.py:1576`, `app/ponto/services/cartorio.py:1645`, `app/ponto/services/cartorio.py:1695`, `app/chamados/services/vigia_fio.py:849`, `app/ponto/management/commands/processar_cartorio.py:66`. |
| TXT, retrato, trilha, `EventoCelula` e `processado_em` | `ExportacaoDominio.registrar`/`invalidar` → K6. Comando do retrato → `linhas`/`lavrado_em`. `core.observ.evento` → auditoria. A porta da célula insere os eventos; o consumidor lê os pendentes e atualiza `processado_em` ou `tentativas`/`erro`. Os REDs fotografam esses registros. `app/folha/views.py:305`, `app/folha/models.py:143`, `app/folha/export.py:685`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/core/observ.py:94`, `app/ponto/portas/celula.py:981`, `app/chamados/reconciliador.py:1389`, `app/chamados/reconciliador.py:1547`, `app/ponto/tests/test_csf_turno_sem_marcos.py:261`. |

### (f) SEM ACHADO — antecipação da B2b

O selo executado confirmou **zero referências de produção ao coletor**, `RETIDA` e `reter_se_vetada` nas duas portas previstas, três chamadores de F6 e seis de `registrar_retencao`, todos sem `alvo`. O cartório é o terceiro leitor de F6, conforme o item 4 do aval. O E2 mantém a assinatura `(colab)` e o cartório usa a chamada existente, sem abrir cerca própria. Ligar o coletor segue na **FILA E4C-F1-B2b**. `leis_do_fim_da_tarde_2911_1630.txt:1`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/ponto/tests/test_adesao_cartorio_memoria.py:292`, `app/ponto/tests/test_adesao_cartorio_memoria.py:582`, `app/ponto/services/cartorio.py:1068`, `app/chamados/reconciliador.py:629`.

## 29/11 19:08 · sessao 9b12905a03ce · RAMO2-HERANCA-VAO · leitura · origem=Code

A lista mensal inclui os IDs com virada em qualquer lado. Quando falta o registro do outro lado, a contagem é zero. Os diagnósticos por colaborador exibem IDs e contagens. `logs/sombra/herancadiff_compara_c7.py:40`, `logs/sombra/herancadiff_compara_c7.py:87`, `logs/sombra/herancadiff_compara_c7.py:91`, `logs/sombra/herancadiff_compara_c7.py:93`

O tamanho do universo com virada e o RC da nova versão com os dumps reais seguem [nao verificado].

```python
import argparse
import json
from pathlib import Path

ANO = 2026
MESES = (11, 12)
EMPRESAS = [2, 3, 4]
ARQUIVO_MOTOR = "/app/ponto/motor_calculo_v2.py"
MD5_C7 = "3a972f6d7a7d17aeb1c258330ff4be43"


def ler(rotulo, mes):
    caminho = Path("logs/sombra") / f"herancadiff_{rotulo}_{mes:02d}.json"
    with caminho.open(encoding="utf-8") as entrada:
        dump = json.load(entrada)
    if (dump["rotulo"], dump["ano"], dump["mes"], dump["empresas"]) != (
        rotulo, ANO, mes, EMPRESAS,
    ):
        raise ValueError(f"Identificação incorreta: {caminho}")
    if dump["banco"] != "sombra" or dump["arquivo"] != ARQUIVO_MOTOR:
        raise ValueError(f"Banco ou módulo fora da sombra: {caminho}")
    if dump["colabs"] != len(dump["dados"]) or not dump["dados"]:
        raise ValueError(f"Universo vazio ou contagem inválida: {caminho}")
    return dump


def comparar(mes, antes, depois):
    dados_a = antes["dados"]
    dados_d = depois["dados"]
    ids_a, ids_d = dados_a.keys(), dados_d.keys()
    mesmo_universo = ids_a == ids_d
    ids_virada_a = {
        cid for cid, dado in dados_a.items()
        if dado["dias_virada"] or dado["virada_borda_seguinte"]
    }
    ids_virada_d = {
        cid for cid, dado in dados_d.items()
        if dado["dias_virada"] or dado["virada_borda_seguinte"]
    }
    ids_virada = ids_virada_a | ids_virada_d
    fm_a = antes["fm_antes"] == antes["fm_depois"]
    fm_d = depois["fm_antes"] == depois["fm_depois"]
    mesmo_fm_base = antes["fm_antes"] == depois["fm_antes"]
    motores_diferem = antes["motor_md5"] != depois["motor_md5"]
    c7_confere = depois["motor_md5"] == MD5_C7

    print(f"\n{mes:02d}/{ANO}")
    print(f"FM intacto ANTES={fm_a} DEPOIS={fm_d} FM-base igual={mesmo_fm_base}")
    print(f"motor_md5 ANTES={antes['motor_md5']} ({antes['arquivo']}) "
          f"DEPOIS={depois['motor_md5']} ({depois['arquivo']}) "
          f"diferem={motores_diferem} c7_confere={c7_confere}")
    print(f"Universo ANTES={len(ids_a)} DEPOIS={len(ids_d)} IDs iguais={mesmo_universo}")
    if not mesmo_universo:
        print(f"IDs só ANTES={sorted(ids_a - ids_d, key=int)} "
              f"só DEPOIS={sorted(ids_d - ids_a, key=int)}")
    print(f"Universo COM virada ANTES={len(ids_virada_a)} "
          f"DEPOIS={len(ids_virada_d)} IDs iguais={ids_virada_a == ids_virada_d}")

    grupos = {"SEM virada": [], "COM virada": []}
    metadados = ("empresa", "janela", "dias_virada", "virada_borda_seguinte")
    contexto_divergente = []
    campos_comparados = {}
    ausente = {"campo_ausente": True}

    for cid in sorted(ids_a & ids_d, key=int):
        a, d = dados_a[cid], dados_d[cid]
        contexto_a = {chave: a[chave] for chave in metadados}
        contexto_d = {chave: d[chave] for chave in metadados}
        if contexto_a != contexto_d:
            contexto_divergente.append(int(cid))

        campos_a, campos_d = a["campos"], d["campos"]
        campos = campos_a.keys() | campos_d.keys()
        campos_comparados[cid] = len(campos)
        mudancas = 0
        for campo in sorted(campos):
            valor_a = campos_a.get(campo, ausente)
            valor_d = campos_d.get(campo, ausente)
            if json.dumps(valor_a, sort_keys=True) != json.dumps(valor_d, sort_keys=True):
                mudancas += 1

        if mudancas:
            grupo = "COM virada" if cid in ids_virada_d else "SEM virada"
            grupos[grupo].append((int(cid), mudancas))

    for cid in sorted(ids_virada, key=int):
        print(f"COM virada id={int(cid)} campos_comparados={campos_comparados.get(cid, 0)}")
    for grupo, colaboradores in grupos.items():
        print(f"{grupo}: {len(colaboradores)} colaboradores com mudança")
        for cid, mudancas in colaboradores:
            print(f"id={cid} campos_com_mudanca={mudancas}")
    for cid in contexto_divergente:
        print(f"Contexto de vínculo divergente id={cid}")

    valido = all((fm_a, fm_d, mesmo_fm_base, motores_diferem, c7_confere, mesmo_universo,
                  not contexto_divergente, not grupos["SEM virada"]))
    return valido, bool(ids_virada)


parser = argparse.ArgumentParser()
parser.add_argument("antes")
parser.add_argument("depois")
args = parser.parse_args()

resultados = []
universos_com_virada = []
motores = set()
for mes in MESES:
    a, d = ler(args.antes, mes), ler(args.depois, mes)
    valido, tem_virada = comparar(mes, a, d)
    resultados.append(valido)
    universos_com_virada.append(tem_virada)
    motores.add((a["motor_md5"], d["motor_md5"]))
if len(motores) != 1:
    print("Os MD5 de um mesmo lado variam entre competências.")
    resultados.append(False)
if not any(universos_com_virada):
    print("Universo COM virada vazio em todas as competências.")
    resultados.append(False)

raise SystemExit(0 if all(resultados) else 1)
```

_9328 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
