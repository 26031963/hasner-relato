# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 17:53** · publicado em **10/12/2026 17:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 17:53 · sessao 08c61dafac5d · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

A volta c25 faz o lastro, o carimbo `sem_par` e a leitura nominal de `hi`/`hf` consultarem a mesma lâmpada lavrada que o cartório lê. A prova nominal de plantio usa a lâmpada selecionada e a conversão de instante existente, inclusive na virada do dia. [lastro.py:165](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:165) · [juizes.py:1066](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1066) · [juizes.py:1547](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1547) · [juiz_batida.py:125](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/juiz_batida.py:125) · [cartorio.py:916](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:916)

### RED-CERTO

Na base `09785e07d`, a ata com as lâmpadas fora da ordem esperada reproduziu a divergência nas duas pontas. O carimbo e `insumos_da_ata` deram `True`, e o lastro deu `None`. Os quatro testes novos produziram cinco falhas de asserção na base e passaram após a cura. [test_atela_pergunta_sem_par.py:473](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:473)

| Mutante em memória | Asserção que falhou |
|---|---|
| **M1** restaurou a busca por posição em `_lastro_da_ponta`. | `None is not True` para `hi` e `hf`. [teste:497](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:497) | [nao verificado]
| **M2** restaurou `periodos_do_dia(conferir_tipo_nominal=True)` no carimbo `sem_par`. | `None is not True` para a resposta compatível com a luz. [teste:505](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:505) | [nao verificado]
| **M3** restaurou o mapeamento nominal que guarda a última lâmpada por `(hora, tipo)`. | `True is not False` quando a volta da pausa acesa tem a mesma hora da entrada apagada. [teste:517](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:517) | [nao verificado]
| **M4** restaurou a leitura por posição apenas na prova nominal de plantio. | `unexpectedly None` onde a saída lavrada deveria fornecer o instante em D+1. [teste:530](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:530) | [nao verificado]

### Quem mais lê

- **`marcos_acesos`** passa de `None` a `True` ou `False` quando a ponta fora de posição tem estado lavrado. Sem lâmpada identificável, devolve `None` antes e depois. O marcador `batida_sem_par` correspondente continua dando `False`. Leem esse resultado o fecho por evento, o cartório, o sinal de nascimento do chamado e o gate de reconciliação. A consulta diária também o leva à entrada sincronizada, à detecção de ausências e ao vigia. `True` permite avançar aos demais critérios de fecho. [lastro.py:165](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:165) · [lastro.py:197](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:197) · [lastro.py:482](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:482) · [lastro.py:517](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:517) · [cartorio.py:1133](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1133) · [cartorio.py:1714](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1714) · [cartorio.py:1854](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1854) · [signals.py:220](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/signals.py:220) · [models.py:1355](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/models.py:1355) · [entrada_sincronizada.py:31](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/entrada_sincronizada.py:31) · [detectar_ausencias.py:407](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/management/commands/detectar_ausencias.py:407)
- **`julgar` e `_texto_da_nota`** são os outros dois chamadores diretos do lastro da ponta. No inventário, uma ponta fora de posição sai de `sem_marco` para `furo_real` se apagada, ou segue para a apuração de lastro se acesa. Sem lâmpada, fica em `sem_marco` antes e depois. A nota passa a citar a hora, dispensa ou isenção da lâmpada localizada. Sem lâmpada, a chamada direta conserva o texto genérico, e a publicação exige `True` no fecho. [lastro.py:326](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:326) · [lastro.py:401](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:401) · [lastro.py:482](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:482)
- **Carimbo `sem_par`.** `_pergunta_viva_calc` pode encerrar a pergunta respondida quando a luz lavrada concorda com a resposta e o dia atende ao critério existente. Sem lâmpada ou sem `acesa`, o cotejo dá `None` antes e depois. A pergunta `sem_par` continua devolvendo `None` quando consultada como prova de plantio. [juizes.py:1057](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1057) · [juizes.py:1547](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1547) · [juizes.py:1582](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1582) · [juizes.py:1644](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1644)
- **Leitura nominal antes coberta por `_lamps`.** Sem lâmpada da ponta, devolve `None` antes e depois quando o par nominal está ausente. Se a lâmpada legada existe sem `acesa`, a leitura passa de `False` a `None`, sem instante de prova. Em caso de horário e tipo compartilhados, a contagem de ocorrências impede que a pausa responda pela ponta. Os consumidores do estado são a pergunta viva, a ressurreição, a rejunção, as guardas de materialização e o encerramento por fato. A prova de plantio ainda exige uma batida vinculada de mesmo tipo e instante. `_lamps` ficou restrito às pausas. [marcos.py:20](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/marcos.py:20) · [juizes.py:1066](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1066) · [juizes.py:1092](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1092) · [juizes.py:852](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:852) · [juizes.py:1660](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/juizes.py:1660) · [models.py:1580](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/models.py:1580) · [rejuncao.py:147](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/rejuncao.py:147) · [materializacao.py:279](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/services/materializacao.py:279) · [materializacao.py:1595](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/services/materializacao.py:1595) · [reconciliador.py:1287](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/reconciliador.py:1287) · [encerrar_perguntas_com_fato.py:44](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/chamados/management/commands/encerrar_perguntas_com_fato.py:44)

**Possível fatia do escritor.** O teste legado contém `hf=15:00` no DNA e `tipo='E'` na lâmpada nominal daquele horário. O leitor exige `S` e devolve `None` para essa ponta. A presença desse erro nominal em ata real de produção fica [nao verificado]. [test_atela_pergunta_sem_par.py:665](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par.py:665) · [cartorio.py:917](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:917) [nao verificado]

**Validação local.** O recorte dirigido passou com **117 testes sem banco**. O ampliado executou 666 testes, com zero falhas de asserção, quatro pulados e 40 erros de importação do Django, reproduzidos nos mesmos módulos contra a base. O Ruff 0.17.4 passou nos quatro arquivos tocados. ORM, suíte integral e certificação pelo Code e pelo opus ficam [nao verificado]. [test_os6_lastro_sem_banco.py:22](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_os6_lastro_sem_banco.py:22) · [test_atela_pergunta_sem_par_orm.py:5](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:5) · [requirements.txt:13](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/requirements.txt:13) · [ruff.toml:4](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ruff.toml:4) · [LEIS.md:147](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/docs/LEIS.md:147) [nao verificado]

### Mensagem de commit [nao verificado]

O termo `single source of truth` consta no [PLANO-PADROES.md:55](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/docs/PLANO-PADROES.md:55).

```text
ATELA c25: ler a lâmpada lavrada das pontas hi/hf

Lastro, carimbo sem par e leitura nominal usam a ocorrência da ata
lida pelo cartório. A prova nominal reutiliza a conversão do instante
da luz e preserva a virada do dia.

LEI-AKITA: origem=L-061/DESENHO-ATELA-1012-1742, testemunha=lampada lavrada (marcos.lampada_da_ponta), RED=ata desalinhada diverge entre carimbo e lastro em 09785e07d, quem-mais-le=marcos_acesos/julgar/_texto_da_nota/C6/fato_do_marco_no_espelho, juizes novos=0, padrao=single source of truth
OBRA: ATELA-PERGUNTA-PROPRIA-SEM-PAR
```

## 10/12 17:49 · sessao ed7d71aed80b · - · - · origem=Ronald (tmux)

- O comando pode manter os helpers legados para seus leitores e chamar o novo cálculo antes de observar o espelho. `pautas_discordantes` usa `.horas`, `.fase()`, `.cxr()` e `.dono()`, e os censos usam `.dono()`. [pautas_discordantes.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/pautas_discordantes.py:85) [cadastro_realidade.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/escala/services/cadastro_realidade.py:1225)
- A publicação precisa do carimbo de versão. O novo comparador deve acusar a alteração no realizado mesmo com carimbo de janela e publicar `lei falta: realizado x pago` quando só houver pago. [PROMPTS.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/docs/PROMPTS.md:3609) [espelho.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/services/espelho.py:437)
- `padrao=selo` é termo aceito. Os 43 dias históricos têm distribuição 17/11/3/12. Contagens por motivo de `lei falta` nessa população ficam [nao verificado]. [PLANO-PADROES.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/docs/PLANO-PADROES.md:53) [GRADE-MESTRA.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/docs/GRADE-MESTRA.md:303)
- Localizei o Ruff 0.17.4 em cache para execução offline e informei ao construtor o caminho. Django real não foi localizado. A configuração de CI aponta para PostgreSQL e cria diretórios temporários, de modo que a suíte Django fica [nao verificado]. [ci.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/config/settings/ci.py:8) [nao verificado]

## 10/12 17:48 · sessao 68c83651ec7d · - · - · origem=Ronald (tmux)

O carregador pode projetar as identidades e os instantes de `Batida`, converter com `timezone.localtime` e aplicar a retratação pelo fato de origem. A célula prevalece pelo DNA congelado. A geradora só responde dentro da vigência e uma geradora inválida deixa o dia sem vínculo. O fallback aritmético parte do cadastro vigente quando falta célula. `ponto/models.py:25-32`, `ponto/models.py:67-70`, `escala/models.py:1692-1713`, `escala/alimentacao.py:281-298`, `../CLAUDE.md:123-130`.

O DNA do gerador congela modo, jornada e marcos, inclusive a segunda pausa, mas a duração e a flag de indenização históricas exigem evidência adicional. Para o fallback, a foto de `FolgaDia` prevalece sobre a âncora no mês e um override por dia da semana substitui as pausas do template. `ponto/management/commands/gerar_celulas.py:88-113`, `escala/models.py:298-307`, `escala/models.py:1282-1321`.

A aplicação convencional vigente segue o regime da empresa e a precedência da praça. O empate no nível mais específico usa piso legal e gera contador. `colaboradores/models.py:146-157`, `core/models.py:119-125`, `core/regua_cct.py:253-275`.

Django executável e Ruff ficaram [nao verificado]. A relação nominal completa dos 43 e a contagem de `lei falta` em produção permanecem [nao verificado].

## 10/12 17:48 · sessao e4965a7f7a24 · - · - · origem=Ronald (tmux)

- **Madrugada.** L-085 leva a saída ao dia de início. O plantão 19h–07h vale 720 minutos e a folga seguinte vale zero. BUG-145 cobre a entrada faltante com véspera que cruza a meia-noite, sem turno fechado, e marca a mais de 90 minutos do início. O caso O195 preserva os segundos e atribui as marcas da madrugada à véspera. `docs/LEIS.md:117`, `docs/TICKETS.md:1007`, `ponto/tests/test_bateria_lavratura.py:501`, `ponto/tests/test_o195_dia_do_turno_por_envelope.py:113`.
- **Pareamento.** L-087 decide pelo instante contra o marco. L-115 fecha na última marca após pausa fechada. Os gabaritos são 550 e 421 minutos, com 60 de pausa. A entrada solta sem pausa fechada mantém 480 minutos em aberto pelo BUG-144. `docs/LEIS.md:119`, `docs/LEIS.md:153`, `docs/TICKETS.md:1006`, `ponto/tests/test_bateria_lavratura.py:1324`.
- **Vão.** L-084 preserva o trabalhado e sinaliza cadastro quando ambas as pontas distam mais de três horas. O corte V6 desloca o teto previsto+4 h para C9 e preserva os recortes por classe. A cauda 20h–00h04, com marco 23h55, vale 244 minutos, com HE automática zero e pendência na Gestão. A autorização geral do corte 8/14 h permanece [nao verificado]. `docs/LEIS.md:116`, `docs/PROMPTS.md:2852`, `docs/PROMPTS.md:3667`, `ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:101`.
- **Pausa e precisão.** Os casos literais 541/545 e 434 exigem medir pelas pontas no minuto civil e preservar os segundos nas marcas de entrada. O62 distingue duração cadastrada de dia fixo sem janela. O aval de 10/12 inclui o default 60 quando há pausa declarada por duração. `ponto/tests/test_bateria_lavratura.py:77`, `ponto/tests/test_bateria_lavratura.py:158`, `ponto/tests/test_r1_pausa_de_autoridade_mista.py:73`, `ponto/tests/test_realizado_do_dia_autoridade.py:100`, `ponto/tests/test_o62_pausa_sem_marco_no_dia.py:10`, `docs/PROMPTS.md:3651`.
- **Contagem.** A classificação histórica é 17/11/3/12. Os 12 são atribuídos ao col252 e à L-032. A contagem de `lei falta` por classe em produção permanece [nao verificado]. `docs/GRADE-MESTRA.md:303`, `docs/RELATO-ARQUIVO.md:45488`.

## 10/12 17:44 · sessao dc862e33f523 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Entreguei a cura e a mensagem de commit proposta com `LEI-AKITA` e `OBRA` no [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md). [nao verificado]

- **Casos 1 e 2 — integração.** Reproduzi os dois erros em `c98970c44`. Os 10 testes da escala passaram com as fontes da main `3a19d37ec` em memória. O dublê intermitente agora atende ao contrato de `pausas_do_dia`, com os corpos dos testes idênticos aos da main por AST. [Classificação e cura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:7)
- **Caso 3 — base da main por comparação de código.** O teste e o caminho de reavaliação e fechamento coincidem nas árvores comparadas. A importação do Django bloqueou a execução do teste de feriado e dos demais módulos que dependem dele. O vermelho na main pura fica [nao verificado]. [Evidência do feriado](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:11) [nao verificado]
- **Verificações locais.** Passaram 51 testes C.1, 43 da catraca e 10 do contrato de data, todos com `rc=0`. O Ruff 0.17.4 também passou com `rc=0`. A versão fixada 0.16.4 fica [nao verificado]. [Resultados](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:22) [nao verificado]

**Mutantes.** Retirei isoladamente `pausas_do_dia`, cada um dos dois predicados do motor e `intervalo_indenizavel=True`. Cada remoção deu `rc=1` nos dois casos. Ao retirar a reserva das batidas fixas, os asserts originais falharam com entrada e saída invertidas. A certificação do Code e do opus fica [nao verificado]. [RED e mutantes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:35)

## 10/12 17:35 · sessao 367138a76135 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A integração em três vias da main `3a19d37ec` foi aplicada aos arquivos permitidos da cópia. Os quatro conflitos do anexo estão resolvidos. **PEDE !** O merge Git e o commit ficam com a sessão que pode escrever os metadados Git e integrar `.claude/`, `bin/disjuntor.py` e os três selos protegidos. A base da cópia segue em `3b1f4a4e9`, conforme as restrições do brief. [CLAUDE.md:224](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/CLAUDE.md:224) · [test_acorda.sh:764](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/bin/tests/test_acorda.sh:764) · [test_b3_solta_sozinho.sh:13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/bin/tests/test_b3_solta_sozinho.sh:13) · [test_rc_sem_colher.sh:3](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/bin/tests/test_rc_sem_colher.sh:3)

### Resolução dos conflitos

- **`materializacao.py`** — A main define os pares `(instante, pergunta)` e o dia do turno de cada plantio. A obra mantém K6 antes de F6 e reutiliza o memo da guarda no plantio simples e nas duas metades do intervalo. [materializacao.py:931](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/materializacao.py:931) · [materializacao.py:1036](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/materializacao.py:1036) · [materializacao.py:1061](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/materializacao.py:1061)
- **`test_bug_par_projetado.py`** — O dublê encaminha `data_turno` da main e `memo` da obra. A recusa usa a mensagem da guarda e o teste continua exigindo a reversão do par inteiro. [test_bug_par_projetado.py:724](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/tests/test_bug_par_projetado.py:724) [nao verificado]
- **`test_bug_par_sem_banco.py`** — A fixture da obra conserva a janela e a guarda reais. Os slots da main alimentam o teste que exige K6 primeiro e F6 no plantio. [test_bug_par_sem_banco.py:146](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/tests/test_bug_par_sem_banco.py:146) [nao verificado]
- **`janelas.py`** — A main define os dois dias consultados. A obra define o veto pelo corte da empresa, `GUARDA_COMPETENCIA` e TXT vigente, com memo por competência. [janelas.py:87](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/janelas.py:87) · [fechamento.py:1909](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/fechamento.py:1909)

Na revisão dos auto-merges, conferi a testemunha no fio, a âncora do passivo, o dia do evento no escritor de batida e o recálculo na aprovação de justificativas. A main termina em `0078`, portanto a migração da obra fica em `0079`, com a dependência existente. [fio.py:362](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/fio.py:362) · [passivo_validado.py:105](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/services/passivo_validado.py:105) · [registro_batida.py:208](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/registro_batida.py:208) · [views.py:1919](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/views.py:1919) · [0079_fechamentomensal_projecao_lavrada.py:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:5)

### Sombra

**PEDE !** A execução cabe à sessão operadora porque usa Docker, o banco lateral e os diretórios de montagem e saída. O lançador arquiva a main pelo hash fixo, prepara `app/logs` e `app/media`, usa a cópia integrada no lado `novo` e mantém a trava nas duas rodadas. Cada sonda grava seu próprio rc. Na simulação, o wrapper voltou zero sem JSON e o lançador gravou `c21.rc=1`. [folha_c21_sessao.sh:56](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c21_sessao.sh:56) · [folha_c21_sessao.sh:66](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c21_sessao.sh:66) · [folha_c21_sessao.sh:98](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c21_sessao.sh:98)

```bash
COPIA=/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708
bash "$COPIA/app/scripts/folha_c21_sessao.sh" \
  /home/ronald/saas-hasner "$COPIA"
```

A sonda exige `sombra_db/sombra`, schema `juliani`. Ela aplica `0079` na mesma transação PostgreSQL da medição e confere que o catálogo ganhou exatamente a coluna e o registro esperados. O rollback desfaz ambos por serem escritas transacionais. No sucesso ele é explícito. Na exceção ele ocorre na saída do `atomic`. A sonda relê o catálogo após a transação, e a sessão compara os catálogos antes e depois por uma conexão independente. `--conferir` exige `diverge=0` no carimbo nas duas pontas. A igualdade do catálogo comprova o retorno ao retrato inicial da sombra. A comparação fresca com o catálogo de prod segue [nao verificado]. [folha_c20_custo_e_diff.py:232](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c20_custo_e_diff.py:232) · [folha_c20_custo_e_diff.py:256](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c20_custo_e_diff.py:256) · [folha_c21_sessao.sh:19](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c21_sessao.sh:19) · [sombra.sh:542](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/bin/sombra.sh:542)

### Testes e RED-CERTO [nao verificado]

A bateria abaixo passou com **198 testes**. A varredura por módulo da obra e da integração teve **722 testes em 57 módulos verdes**. Outros 67 módulos ficaram limitados por Django ou freezegun e três por Node. Ruff 0.17.4 e compilação em memória passaram nos **130 arquivos Python tocados**. [test_folha_online_defasagem.py:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem.py:5) · [test_flip_auto.py:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_flip_auto.py:1) · [test_smoke_feriado_encerramento.py:125](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/core/tests/test_smoke_feriado_encerramento.py:125) · [ruff.toml:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ruff.toml:1) [nao verificado]

```bash
cd /home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_folha_online_defasagem_{c10,c13,c14,c18,c21,c3_sem_banco,c5_sem_banco,c7} \
  ponto.tests.test_cadastro_futuro_{sem_banco,c3} \
  chamados.tests.test_{bug_par_sem_banco,dia_batida_c1,e4c_f8_competencia_guardada_do_dia} \
  ponto.tests.test_{dia_batida_c1,dia_batida_leitores_c4,dia_batida_leitores_c10,justificativa_entrada_c13}
```

- **Overnight.** Restringir o laço ao dia local ou ao dia do turno matou, por asserção, o subcaso em que só a outra competência estava guardada. [test_folha_online_defasagem_c7.py:190](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem_c7.py:190)
- **Snapshot.** Trocar `.values(*campos)` por `.values()` reintroduziu `projecao_lavrada` no retrato comum e matou o teste por diferença no conteúdo. [test_folha_online_defasagem_c21.py:13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem_c21.py:13) [nao verificado]
- **Migração temporária.** Remover `aplicar_migracao_temporaria()` matou os dois subcasos pela falta da coluna e do registro durante a medição. Remover `transaction.set_rollback(True)` matou o subcaso de sucesso pela divergência após a saída da transação. [test_folha_online_defasagem_c21.py:26](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem_c21.py:26)

**PEDE ! R6.** `N`, segundos, ms/colab, DIFF real, hash real de setembro, rollback no PostgreSQL da sombra e efeitos sobre sequências seguem [nao verificado]. A sessão coleta `C20 CUSTO template`. A certificação do RED-CERTO fica com o Code e o opus verificador. [cadastro_tipo.py:313](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/escala/services/cadastro_tipo.py:313) · [folha_c20_custo_e_diff.py:191](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/scripts/folha_c20_custo_e_diff.py:191)

## 10/12 17:20 · sessao 58381b63f4e2 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

A catraca mediu **54 derivações** na integração em memória, ante **70** na c33 e **55** na main. O relato traz as baixas de cada lado, a conferência dos três auto-merges e o patch da catraca pronto para aplicar. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:9)

Passaram em memória os **43 testes da catraca**, os **10 do contrato civil** e os recortes registrados no relato. O Ruff passou nos **89 Python** alterados pela integração e na sonda. O mutante que repõe a data civil da entrada no ramo que não cruza derrubou o teste existente: a antecipação passou de **0 para 1.405 min**. A suíte Django completa fica [nao verificado]. [Testes e RED](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:77) [nao verificado]

**PEDE ! para o merge e o commit**, porque o merge literal alcança `.claude/skills/infra-operacional/SKILL.md:14` e escreve metadados Git fora das raízes autorizadas. **PEDE ! para instalar a sonda em `logs/sombra/` pela sessão**, pois o destino é ignorado. A origem está em `bin/`, e o relato traz os comandos em ordem. O efeito na frota e a existência de um cadastro real nessa condição ficam **[nao verificado]**. [Bloqueios e comandos](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:3) · [Sonda](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/bin/intervalo_c35_efeito_2599.py:1)

## 10/12 17:11 · sessao 973726e12053 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Implementei a guarda comum para template e feriado. Se `medir_ato` falha, o savepoint desfaz a medição, o log registra a causa e a edição segue. [diff_frota.py:107](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/diff_frota.py:107)

- **RED-CERTO:** na c19, a exceção interrompe o admin e o wizard. Na c20, os três caminhos passam. O mutante retira `engolir(...)` e mantém `transaction.atomic(...)`. Com ele, a exceção interrompe também o feriado. [r.md:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:5)
- **Verificação local:** 106 testes sem banco e Ruff passaram. Cinco módulos pararam no import por falta de Django. [r.md:16](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:16) [nao verificado]
- **PEDE !** O `r.md` traz os comandos, na ordem, para a sessão instalar a sonda e gerar os JSONs de impacto e reversão. O número que completa o R6, o DIFF da frota e o hash real de 09/2026 seguem **[nao verificado]** até a rodada na sombra. [r.md:34](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:34)

## 10/12 17:08 · sessao 5f96fa4aa02e · PAR-PELO-TURNO · construtor · origem=Code

A c24 está na cópia, com o censo de C9, o mapa do aval e os mutantes em [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1). O motor consome o C9 julgado, o selo passou de oito achados para zero e o trecho vetado do Partido foi preservado. [Censo e escopo](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:5) [nao verificado]

Na sonda, o B-I28 publicou uma única linha de 4 min. A cauda isolada manteve 40 min pendentes na Gestão e zero HE. As provas falharam no HEAD c23 e com os mutantes descritos. A c24 passou em 140 testes com dublês. [RED-CERTO](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:38) · [Execução](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:86) [nao verificado]

O comando oficial dos oito módulos parou antes de carregar os testes por falta de `django.core`. A suíte oficial e a certificação pelo Code e pelo opus ficam [nao verificado]. [Bloqueio](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:61) [nao verificado]

## 10/12 16:49 · sessao 404f0f6689ce · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Entreguei a c33 na cópia. O diff ajusta três arquivos de teste e registra as regras, os resultados e os mutantes no [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1). [nao verificado]

| Classe | Resultado | RED → verde | [nao verificado]
|---|---|---|
| **1. HE e DSR no 12x36** | A c29 passou a ler os 240 min previstos do dia herdado. A saída às 05h dá zero HE e zero reflexo. Às 07h, são 120 min de HE e 2 h de reflexo. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:3281) · [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2_heranca_vao.py:490) | rc 1, 2 falhas → rc 0, 4 subcasos | [nao verificado]
| **1. Partido** | O aval V3 retirou da obra o desconto por duração. A segunda mede 532,6833 min até o marco e 36,65 min fora. A terça mede 537,95 min. [Regra e origem](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:7) · [Testes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2b_c2_base_da_he.py:222) | rc 1, 2 falhas → rc 0, 3 testes | [nao verificado]
| **2. Catraca** | Registrei 70 derivações e 125 ocorrências. Saíram as seis ocorrências de `_julgar_pontualidade`. `_previsto_do_dia` conserva uma. [Registro](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/core/tests/test_medida_turno_do_par.py:28) | rc 1, 5 falhas → rc 0, 43 testes | [nao verificado]
| **3. Selo de chamados** | A baixa do contador compartilhado causava o RED. Com o registro atualizado, o selo passa também pela asserção específica de `CargaDaVida.__init__`. [Selo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/chamados/tests/test_e3_c8c_sem_banco.py:153) | rc 1, 1 falha → rc 0, 9 testes | [nao verificado]

**Mutantes em memória.** Repor `_jornada_do_dia(e)` voltou a inflar HE e DSR nos quatro subcasos, rc 1. Repor o hunk do Partido com `somente_duracao=True` retirou 60 min do trabalhado e fez falhar as duas asserções, rc 1. [Evidência](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:26)

**Regressões.** Passaram em memória os 15 testes de `noturno_v4`, os 27 de `ramo2b_turno_que_cruza` e os dois de cobertura estática da O280. A execução integrada dos módulos parou na importação de `django.core`, rc 1. ORM, restante da O280 e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. [Execuções](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:31) [nao verificado]

**PEDE ! na fatia 600 × 540.** A troca do leitor do piso do Partido precisa conciliar o dia do juiz com o selo byte a byte, conforme o aval que reservou essa linha à fatia. [Linha do motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:3421) · [Registro](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:9)

## 10/12 16:49 · sessao 2936d6daace9 · PAR-PELO-TURNO · construtor · origem=Code

O B-I28 passou nos três subtestes na sonda, de `rc=1` no c22 para `rc=0` no c23, com as asserções intactas. A janela e a pontualidade passaram a ler o dia publicado pelo laço mensal. O segundo par manteve 11 min trabalhados, com base de HE zero, HE zero e sem os deltas falsos de pontualidade. [Motor](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:2713) · [RED-CERTO](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:26) [nao verificado]

Os três mutantes voltaram à data civil, um por vez. A troca na janela derrubou dois subtestes, a da pontualidade derrubou um e a da publicação mensal derrubou os três. Todos retornaram `rc=1` por asserção, com zero erros. [Mutantes](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:30)

**PEDE !** O relato bruto contém os 4 min da primeira saída e uma segunda linha de 43 min, gerada pela guarda vigente da cauda. A sonda de `pontas_do_relato` com a célula de saída ausente devolveu só os 4 min. Limitar o relato bruto exige aval para a guarda de publicação. Os quatro leitores de C9 também pedem aval para trocar a fonte do sinal, e o selo do índice privado segue vermelho. [PEDE !](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:18)

Na sonda, passaram 17 testes de RAMO2-B, 20 de Noturno V4, 27 de PAR e 43 da catraca. O diff registra **70 derivações de dia e B1 = 67**. O comando Django com os seis módulos parou no import de `django.core`, com `rc=1`. Suíte oficial e certificação Code/opus [nao verificado]. [Execuções](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:38) · [Mapa do aval](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:7) [nao verificado]

## 10/12 16:37 · sessao 889c2ed23ed7 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Corrigi o c19 na cópia. `Colaborador.empresa_id` vem da chave estrangeira de `Colaborador`, e `_ler_folha` usa esse campo para consultar a guarda. Os dublês de C11 e do PDF agora satisfazem esse contrato. O dublê de fechamento em C11 também expõe a função real de prontidão. [colaboradores/models.py:321](colaboradores/models.py:321) · [relatorios/cartao_pela_celula.py:61](relatorios/cartao_pela_celula.py:61) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:272](ponto/tests/test_razao_sobra_c11_sem_banco.py:272) · [relatorios/tests/test_ramo2_c15_pdf.py:186](relatorios/tests/test_ramo2_c15_pdf.py:186)

A leitura de `calendario_origem` ainda existia no escritor por meio dos apelidos `fotos_do_mes` e `foto`. A reconciliação agora usa a classificação do leitor mensal, que trava as linhas durante a exclusão. Removi a entrada obsoleta da `ALLOWLIST`. [escala/folgas.py:94](escala/folgas.py:94) · [escala/folgas.py:247](escala/folgas.py:247) · [ponto/tests/test_catraca_folga_lancada_um_juiz.py:147](ponto/tests/test_catraca_folga_lancada_um_juiz.py:147)

**Execução local**

- `test_folha_online_defasagem_c1*.py` retornou `rc=0` com 37 testes. Com os dois módulos de regressão relacionados, foram 88 testes e `rc=0`. [ponto/tests/test_folha_online_defasagem_c18.py:21](ponto/tests/test_folha_online_defasagem_c18.py:21) · [ponto/tests/test_cadastro_futuro_sem_banco.py:725](ponto/tests/test_cadastro_futuro_sem_banco.py:725) · [escala/tests/test_escala_nao_descreve_c5_sem_banco.py:170](escala/tests/test_escala_nao_descreve_c5_sem_banco.py:170)
- Os quatro módulos solicitados retornaram `rc=1` na execução direta. C11 executou 33 testes, com dois erros de importação de `django.template`. PDF, catraca e Fatia 2 pararam na importação do Django. A execução completa com Django fica [nao verificado]. [requirements.txt:13](requirements.txt:13) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:731](ponto/tests/test_razao_sobra_c11_sem_banco.py:731) · [relatorios/tests/test_ramo2_c15_pdf.py:5](relatorios/tests/test_ramo2_c15_pdf.py:5) · [ponto/tests/test_catraca_folga_lancada_um_juiz.py:26](ponto/tests/test_catraca_folga_lancada_um_juiz.py:26) · [ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:52](ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:52)
- Os dois casos C11 que cobrem os oito subtestes retornaram `rc=0`. Em memória, o caso do relógio do PDF e a varredura real da catraca retornaram `rc=0`. O caso de registro da Fatia 2 retornou `rc=1` pela ausência de `url_autorizar_marcados` no relato. [ponto/tests/test_razao_sobra_c11_sem_banco.py:331](ponto/tests/test_razao_sobra_c11_sem_banco.py:331) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:476](ponto/tests/test_razao_sobra_c11_sem_banco.py:476) · [relatorios/tests/test_ramo2_c15_pdf.py:186](relatorios/tests/test_ramo2_c15_pdf.py:186) · [ponto/tests/test_catraca_folga_lancada_um_juiz.py:176](ponto/tests/test_catraca_folga_lancada_um_juiz.py:176) · [ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254](ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254)

**RED e mutantes observados em memória**

| Reversão | Resultado |
|---|---|
| Retirar a função de prontidão dos dois dublês C11 | `rc=1`, oito `ImportError`. [ponto/tests/test_razao_sobra_c11_sem_banco.py:277](ponto/tests/test_razao_sobra_c11_sem_banco.py:277) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:519](ponto/tests/test_razao_sobra_c11_sem_banco.py:519) |
| Retirar `empresa_id` dos dois colaboradores C11 | `rc=1`, seis `AttributeError` no caminho com fechamento online. [ponto/tests/test_razao_sobra_c11_sem_banco.py:197](ponto/tests/test_razao_sobra_c11_sem_banco.py:197) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:497](ponto/tests/test_razao_sobra_c11_sem_banco.py:497) |
| Retirar `empresa_id` do dublê do PDF ou suprimir a consulta à guarda do cartão | `rc=1` em cada execução. A primeira falhou por `AttributeError` e a segunda pela falta de chamada à guarda. [relatorios/tests/test_ramo2_c15_pdf.py:186](relatorios/tests/test_ramo2_c15_pdf.py:186) · [relatorios/tests/test_ramo2_c15_pdf.py:209](relatorios/tests/test_ramo2_c15_pdf.py:209) |
| Restaurar o escritor c18 com a leitura própria | O teste novo deu `rc=1` antes da cura e com o mutante. A leitura mensal recebeu zero chamadas. [ponto/tests/test_folha_online_defasagem_c18.py:53](ponto/tests/test_folha_online_defasagem_c18.py:53) |
| Recolocar a entrada removida na `ALLOWLIST` | `rc=1`. `test_so_encolhe` apontou a entrada excedente. [ponto/tests/test_catraca_folga_lancada_um_juiz.py:176](ponto/tests/test_catraca_folga_lancada_um_juiz.py:176) |
| Retirar o recorte da exclusão | `rc=1`. O teste acusou a perda da foto passada. [ponto/tests/test_cadastro_futuro_sem_banco.py:67](ponto/tests/test_cadastro_futuro_sem_banco.py:67) · [ponto/tests/test_cadastro_futuro_sem_banco.py:725](ponto/tests/test_cadastro_futuro_sem_banco.py:725) |

## 10/12 16:26 · sessao 792e07cf41e3 · PAR-PELO-TURNO · construtor · origem=Code

A c22 tratou oito das dez falhas da obra. Sete passaram em sondas locais. A oitava recebeu a anotação de tipo na origem e o mypy fica [nao verificado]. A classificação das dez falhas, os resultados e o mapa do aval estão no [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:4).

Os dois RED7 chegaram a **0 HE e 0 indenização** no motor e no DiaPago. As sondas também confirmaram **244 minutos no banco** e, em dia de dobra, **40 minutos trabalhados na cauda, 0 HE na cauda e 40 minutos pendentes na Gestão**. [app/r.md:32,38–39]

**PEDE !** Duas falhas seguem ativas. [app/r.md:19]

- **B-I28** ainda gera 11 minutos de HE50 e um falso Cadastro x Realidade. A janela e a pontualidade precisam receber o dia da jornada já resolvido pelo cálculo mensal. [app/ponto/motor_calculo_v2.py:1729,2321,2361,2386,2445–2480,2759–2761]
- **Selo C9** ainda detecta o índice privado. A migração exige aval para os leitores da ata, 12x36, Partido e Comercial por período. [app/ponto/motor_calculo_v2.py:737–742,3158–3161,3413–3415,3614–3618]

**Mutantes executados.** Repor o acesso direto à coleção de caudas restaurou o erro do Comercial. Voltar a consultar o intervalo no Flip e retirar a chamada L-084 da ata derrubaram os selos. Repor a guarda anterior do RED7 devolveu 60 minutos de indenização no motor e 1 hora no DiaPago. Omitir a função do cadastro da composição derrubou a catraca. Esvaziar a C9 mensal devolveu 288 minutos de HE. Ignorar a cauda no banco devolveu 235 minutos. Usar a batida como limite da HE ou voltar a exigir estouro do teto no relato derrubou as provas de dobra e pendência. [app/r.md:26–39]

A execução dos módulos pedidos parou no import de `django.core`. A suíte Django, a execução do mutante de tipagem e a certificação Code/opus ficam [nao verificado]. [app/r.md:49–51] [nao verificado]

## 10/12 16:25 · sessao 6ad99361c67b · - · - · origem=Ronald (tmux)

Sondas sem banco concluídas. Nenhum arquivo editado.

- DSR Comercial reproduziu o `AttributeError` na c21, passou na cópia e voltou a falhar com o mutante que lê `_caudas_na_virada` diretamente. [ponto/tests/test_ramo2_heranca_vao.py:545] [nao verificado]
- Banco Comercial manteve 244 minutos. O mutante que ignora a cauda devolveu 235. [ponto/tests/test_motor_he_c9.py:134]
- As duas provas de dobra passaram na cópia. Devolver a batida como limite da HE causou duas falhas. Voltar a exigir que a cauda exceda o teto para registrar a pendência causou outras duas. [ponto/tests/test_noturno_v4_janela_dia_do_turno.py:443] [ponto/tests/test_noturno_v4_janela_dia_do_turno.py:482]
- A classe `ParPeloTurnoTest` passou com 27 testes. Apagar o índice C9 do cálculo mensal restabeleceu os 288 minutos de HE na prova de geometria. Os dois testes de integração ficam [nao verificado]. [ponto/tests/test_par_pelo_turno.py:417] [ponto/tests/test_par_pelo_turno.py:520] [nao verificado]
- B-I28 reproduziu `2 != 1` na c21. Na cópia, as três asserções ativas identificaram a acusação falsa de cadastro, a base da HE ausente e os 11 minutos de HE50. [ponto/tests/test_o280_bateria_da_lei.py:5135]

## 10/12 16:24 · sessao 89a887fd7879 · - · - · origem=Ronald (tmux)

Na cópia final, os 17 testes do módulo passaram em sonda com dublês de Django e ORM. Os dois RED7 falharam na c21 e no mutante que restaura a guarda anterior, com 60 minutos de indenização no período e 1 hora no DiaPago. A cura manteve zero HE e zerou a indenização. [app/ponto/tests/test_ramo2b_turno_que_cruza.py:266,294] [app/ponto/motor_calculo_v2.py:3093] [nao verificado]

O controle com intervalo explícito de 01:00–02:00 no template preservou 60 minutos de indenização mesmo quando a leitura do cadastro do dia devolveu zero. Retirar somente a condição `intrajornada_fonte != 'janela declarada'` zerou a indenização nesse controle. [app/ponto/juiz_batida.py:142] [app/ponto/motor_calculo_v2.py:3100]

## 10/12 16:23 · sessao 89a887fd7879 · - · - · origem=Ronald (tmux)

Reproduzi os dois RED7 da c21 em sonda com os métodos originais, motor, juiz e `dia_pago.lavrar` da cópia. A configuração de intervalo fixo sem marcos herdava 60 minutos do campo que serve ao modo duração, desativando a guarda. A cura preservou 746 minutos trabalhados e zero HE, zerou os 60 minutos de indenização e manteve 17,35 horas trabalhadas no DiaPago. Restaurar `and not self.intrajornada_minutos` fez as duas asserções falharem de novo. Os 17 testes do módulo passaram em sonda com dublês de Django e ORM. [app/escala/models.py:94,110] [app/ponto/motor_calculo_v2.py:3093] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:266,294] [nao verificado]

Reproduzi B-I28 com 735 minutos trabalhados, 11 minutos HE50 e dois relatos. A herança do cálculo mensal atribui os dois pares à mesma jornada, enquanto o mapa consultado pela janela dá o segundo ao dia seguinte e a pontualidade ancora no calendário civil. O pino de zero HE continuou falhando conforme esperado. [app/ponto/motor_calculo_v2.py:1049,1729,2321,2683] [app/ponto/tests/test_o280_bateria_da_lei.py:5213,5238]

Suíte Django e acesso a ORM real [nao verificado]. Nenhum arquivo editado nesta exploração. [nao verificado]

## 10/12 16:21 · sessao d69775d937a1 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**c32 entregue.** Os cinco leitores de pontualidade usam o dia do turno pelo juiz existente, consultado com a entrada original. O diff do motor ficou em `_julgar_pontualidade`. O `r.md` traz a linha LEI-AKITA e o mapa das alterações na c30 e na base `0ebeb40bd`. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2441) · [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1) · [Mapa de linhas](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:40)

| Caso | c30 | Cura |
|---|---:|---:|
| Entrada 00h10 no turno 23h30–07h30, Comercial e 12x36 com escala | `(0, 0)` | `(40, 0)` |
| Volta às 03h da pausa 02h–03h | `(120, 0)` | `(0, 0)` |
| Turno 23h30–00h05, par 00h10–00h25 | `(0, 0)` | `(40, 0)` |
| Cadastro 23h–23h50, classificado como não cruzando, com o turno atribuído à véspera | `(0, 0)` | `(70, 0)` |
| Controle 08h–17h | `(20, 20)` | `(20, 20)` |

Os pares acima são minutos de **(atraso, saída antecipada)**. No caso 23h–23h50, o pareador da cópia atribuiu a entrada de 06/11 ao turno de 05/11. Ocorrência em produção [nao verificado]. [Casos e asserções](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2b_turno_que_cruza.py:380) · [Medição do ramo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:19)

**Cinco mutantes isolados falharam por asserção.** Restaurar `e.date()` na consulta dos marcos ou na âncora da entrada derrubou o atraso de 40 para zero nos dois motores. Restaurá-lo na volta da pausa produziu 210 min de atraso. Restaurar a heurística civil da saída que cruza produziu 1.420 min de antecipação. Restaurar `localizar(entrada).date()` na saída que não cruza produziu 1.405 min de antecipação. [Mutantes e resultados](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:21)

As regressões executadas em memória passaram, incluindo os dois RED7, os quatro testes de escopo do c2u e o controle Comercial c25. Também atualizei as duas asserções mensais da virada para 5 min com abono e 12 min sem abono, e retirei do contrato estático as exceções dos leitores removidos. A suíte Django parou na importação de `django.core` [nao verificado]. A certificação cabe ao Code e ao opus verificador. [Regressões](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:31) · [Importação](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/manage.py:11) · [L-126](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/LEIS.md:147) [nao verificado]

## 10/12 16:19 · sessao 6795cb40f8fc · - · - · origem=Ronald (tmux)

O Flip falha na c21 porque o extrator AST do teste deixa fora `cadastro_nao_descreve` e o limiar da L-084. A sonda em memória com `AmbienteDaFonte` passou nos dois testes. Trocar `com_intervalo=False` por `True` matou o teste com uma chamada a `intervalo_cadastrado`, uma falha e zero erros. [ponto/tests/test_flip_auto_relogio.py:35] [chamados/tests/e4_apoio.py:52] [ponto/turnos.py:1691] [ponto/juiz_batida.py:343] [nao verificado]

O selo da ata procura a constante pelo nome, enquanto o leitor aplica a L-084 pela função compartilhada. A sonda reproduziu a falha da c21, passou com a âncora atualizada e voltou a falhar ao retirar a chamada. A âncora deve verificar a chamada pelo AST. [docs/LEIS.md:116] [docs/GLOSSARIO.md:15] [ponto/turnos.py:1754] [ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:233] [nao verificado]

As sondas usaram a cópia sem editar arquivos. Suíte Django e certificação [nao verificado]. [nao verificado]

## 10/12 16:09 · sessao c92c542bd588 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c18 entregue na cópia, sem commit.** Na base `6c0e95da1`, os quatro testes novos falharam por asserção, com zero erros. Com a cura, os quatro passaram. Os seis mutantes abaixo voltaram a falhar, cada um por asserção. [r.md:12](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:12)

1. **Foto de folgas.** `--apply` preservou a foto do calendário anterior, inseriu uma data e contou uma inclusão. O mutante que passou `manda` ao reconciliador no ramo aditivo voltou a substituir a foto e contar duas inclusões. [escala/folgas.py:234](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/escala/folgas.py:234) [nao verificado]
2. **Salvar feriado sem mudar data ou praça.** O `pre_save` agora chama o DIFF com o mesmo seletor futuro usado no `post_save`. O mutante que pôs `_medir_feriado` dentro de `if mudou` voltou a regenerar com zero chamadas à medição. [core/signals.py:62](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/core/signals.py:62)
3. **Feriado nacional com geradora vencida.** O nacional chega ao mensal sem praça, e a célula conserva a geradora nomeada. Estadual e municipal ficam fora. Exigir vínculo para selecionar o dia voltou a produzir zero alvos. Retirar `tocados.update(dias)` preservou o alvo e suprimiu a entrega ao mensal. [ponto/services/cadastro_futuro.py:88](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/cadastro_futuro.py:88)
4. **Cartão e K3.** O cartão lê `sem_foto` do K3 para limpar previsto e saldo na guardada. O mutante que voltou a testar `minutos_previstos is None` fez zero chamadas ao juiz. Na competência liberada, a foto anterior à 0079 com previsto gravado e os dois carimbos nulos já recebe `projecao_vencida`, com `pct=None`. Retirar `or tem_foto` fez o caso cair em `legado`. [relatorios/cartao_pela_celula.py:61](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/relatorios/cartao_pela_celula.py:61) · [ponto/services/fechamento.py:630](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/fechamento.py:630)

**Testes locais.** Passaram 160 testes em memória, incluindo os módulos tocados, c13 e c14. Os seis casos de `test_e4c_f5_duble_conforme` passaram com as declarações do modelo extraídas por AST. A execução direta parou no import de `django.test`. `ASSERTS_MAIN` ficou em 81 para `test_e4b_c4v7_memoria`. [r.md:13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:13) · [r.md:14](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:14) [nao verificado]

O resumo e a linha LEI-AKITA estão no [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:1). DIFF da frota, efeito monetário em produção, igualdade da 09/2026 no banco e certificação pelo Code e pelo opus [nao verificado].

## 10/12 16:01 · sessao e7452c54f41d · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: verde | bloqueia 0 | proximo: encerrar o smoke de leitura | onde: app/ponto/turnos.py:3077

1. **`ERRO` ou `None`.** Nenhum aparece na saída fornecida. `281 delta_0 + 261 delta_1 = 542`, o total de noturnas informado no anexo. O tratamento de falhas pelo `smoke_dia.py` e a correspondência entre a revisão da cópia e o deploy [nao verificado]. Na cópia, o juiz retorna `None` se a batida gravada vier sem PK ou se a PK faltar no mapa, como pode ocorrer com uma retratada. [app/ponto/turnos.py:3092](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/ponto/turnos.py:3092), [app/ponto/turnos.py:3101](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/ponto/turnos.py:3101)

2. **`delta_1` é coerente com a L-085.** Nos exemplos do anexo, as marcas de 08/12 entre 00:00 e 00:59 receberam 07/12, o dia do turno informado. A regra atribui a madrugada ao dia em que o turno começou. O anexo só mostra `{0,1}`. Fora desse conjunto, o delta por si só não comprova defeito. Um ensaio em memória com o juiz da cópia retornou `delta=2` para uma entrada às 23:30 e saída 25 horas depois, dentro do limite de 26 horas aplicado sem marcos. [app/docs/LEIS.md:117](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/docs/LEIS.md:117), [app/ponto/turnos.py:390](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/ponto/turnos.py:390), [app/ponto/turnos.py:1440](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/ponto/turnos.py:1440)

3. **As duas portas consultam o mesmo juiz.** Quando as guardas de E ou S chegam a `_motivo_da_lei`, ambas passam o dia devolvido por `dia_do_turno_da_batida(colab, tentativa=(ts_efetivo, tipo))`. Os 12 testes locais da classe passaram, incluindo consultas noturnas de E e S nas duas portas. Para os exemplos reais, se a consulta chegou a ocorrer e recebeu 07/12 no momento da tentativa [nao verificado]. A sonda informa o dia das batidas já gravadas. [app/api/views.py:628](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/views.py:628), [app/api/views.py:645](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/views.py:645), [app/api/views_core.py:617](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/views_core.py:617), [app/api/views_core.py:634](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/views_core.py:634), [app/api/tests/test_dia_batida_c1.py:15](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/tests/test_dia_batida_c1.py:15)

_11409 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
