# CODEX-ESTADO

> Ultima resposta processada: **24/12/2026 01:24** · publicado em **24/12/2026 01:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 24/12 01:24 · sessao 6c44148528ad · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code roda a prova na VM e opus verifica o diff | onde: bin/tests/test_tentativa.sh:246

### Diff e verificação local

- `bin/tentativa.py` ficou com **220 linhas**. A unidade executa `pai -- /bin/bash …` com `OOMPolicy=stop`. O pai adota os órfãos, mantém o objeto `Popen` vivo, espera todos os descendentes e devolve o código da porta ou `128 + sinal`. A regra `verde` e a gravação do fechamento seguem nos mesmos pontos. `bin/tentativa.py:73`, `bin/tentativa.py:83`, `bin/tentativa.py:124`, `bin/tentativa.py:157`.
- `bin/tests/test_tentativa.sh` ficou com **290 linhas**. C9 passou a exigir `timeout killed TERM`. O selo local passou em **6,49 s**, com rc 0 em C10, C12, C14, C15 e C19. O selo completo na VM, a inteira e a bateria de host completa ficam [nao verificado]. `bin/tests/test_tentativa.sh:5`, `bin/tests/test_tentativa.sh:214`, `bin/tests/test_tentativa.sh:282`.

### RED por caso

| Caso | Resultado |
|---|---|
| C16 | A prova fornecida registra falso verde na base para `stop`, `TERM` e `KILL`. O selo espera a porta sumir e comprova que o filho está vivo antes de parar a unidade. Confere rc 90, vermelho, duas linhas e o fim cru de cada parada. Execução na VM [nao verificado]. `x_2_prova.txt:6`, `bin/tests/test_tentativa.sh:162`, `bin/tests/test_tentativa.sh:169`, `bin/tests/test_tentativa.sh:246`. |
| C17 | Controle positivo. O selo confere uma linha enquanto o filho está bloqueado e exige que o fechamento seja posterior à marca final do filho. Execução na VM [nao verificado]. `bin/tests/test_tentativa.sh:247`, `bin/tests/test_tentativa.sh:252`. |
| C18 | O aval registra falso verde na base com `DefaultOOMPolicy=continue`. O selo aplica 64 MiB e swap zero pelo `systemd-run` de fachada e exige `oom-kill`, vermelho e rc 90. Execução na VM [nao verificado]. `x_1_aval.txt:2`, `bin/tests/test_tentativa.sh:256`. |
| C19 | Na base, a primeira porta esperava rc 0 e recebeu rc 2 porque `pai` não existia. Na cópia, passaram as 100 portas instantâneas, a prova com a porta já coletável e a espera pelo filho tardio. `bin/tests/test_tentativa.sh:261`. |

### Mutantes

Os seis patches passaram em `git apply --check` sobre a cópia. P3, P4 e P6 foram executados em cópias temporárias. `bin/tentativa.py:124`, `bin/tentativa.py:157`, `bin/tests/test_tentativa.sh:261`.

**P1 — A unidade executa a porta diretamente.** Deve derrubar C16 na VM [nao verificado]. `bin/tentativa.py:160`, `bin/tests/test_tentativa.sh:246`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -157,8 +157,7 @@
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60', '-p', 'OOMPolicy=stop',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
         '-p', f'ExecStopPost={gancho}', *[f'--setenv={nome}' for nome in args.env],
-        f'--setenv=PATH={caminho}', '--', '/usr/bin/python3', '-B', str(SCRIPT), 'pai', '--',
-        '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
+        f'--setenv=PATH={caminho}', '--', '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
     _, fechamentos, integro = le(tentativa)
     if verde(fechamentos, integro): [nao verificado]
```

**P2 — A unidade perde `OOMPolicy=stop`.** Deve derrubar C18 na VM [nao verificado]. `bin/tentativa.py:157`, `bin/tests/test_tentativa.sh:256`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -154,7 +154,7 @@
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
-        '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60', '-p', 'OOMPolicy=stop',
+        '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
         '-p', f'ExecStopPost={gancho}', *[f'--setenv={nome}' for nome in args.env],
         f'--setenv=PATH={caminho}', '--', '/usr/bin/python3', '-B', str(SCRIPT), 'pai', '--',
```

**P3 — O pai guarda só o PID e solta `Popen`.** C19 falhou com rc 90 onde esperava 0. `bin/tentativa.py:127`, `bin/tests/test_tentativa.sh:261`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -124,14 +124,14 @@
 def pai(comando):
     if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
         return 90
-    porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
+    porta_pid = subprocess.Popen(comando).pid
     codigo = 90
     while True:
         try:
             pid, status = os.waitpid(-1, 0)
         except ChildProcessError:
             return codigo  # so volta quando nenhum descendente sobrou
-        if pid == porta.pid:
+        if pid == porta_pid:
             codigo = os.waitstatus_to_exitcode(status)
             codigo = codigo if codigo >= 0 else 128 - codigo
 
```

**P4 — O pai retorna assim que colhe a porta.** C19 falhou com `pai voltou antes do filho`. C16 na VM [nao verificado]. `bin/tentativa.py:134`, `bin/tests/test_tentativa.sh:246`, `bin/tests/test_tentativa.sh:278`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -133,7 +133,7 @@
             return codigo  # so volta quando nenhum descendente sobrou
         if pid == porta.pid:
             codigo = os.waitstatus_to_exitcode(status)
-            codigo = codigo if codigo >= 0 else 128 - codigo
+            return codigo if codigo >= 0 else 128 - codigo
 
 def lanca(args):
     if (RAIZ / '.git').is_file():
```

**P5 — O pai deixa de adotar órfãos.** Deve derrubar C16 na VM [nao verificado]. `bin/tentativa.py:125`, `bin/tests/test_tentativa.sh:246`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -122,8 +122,6 @@
 
 
 def pai(comando):
-    if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
-        return 90
     porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
     codigo = 90
     while True:
```

**P6 — O pai devolve sempre zero ao terminar a espera.** C19 falhou com rc 0 onde esperava 1. `bin/tentativa.py:133`, `bin/tests/test_tentativa.sh:264`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -130,7 +130,7 @@
         try:
             pid, status = os.waitpid(-1, 0)
         except ChildProcessError:
-            return codigo  # so volta quando nenhum descendente sobrou
+            return 0  # so volta quando nenhum descendente sobrou
         if pid == porta.pid:
             codigo = os.waitstatus_to_exitcode(status)
             codigo = codigo if codigo >= 0 else 128 - codigo
```

O selo continua como único leitor externo encontrado para o registro. `suite_impacto_host.sh` repassa a linha pelo prefixo `DISPENSADOS `, e seu teste usa um selo sintético. `bin/tests/test_tentativa.sh:34`, `bin/tests/test_tentativa.sh:123`, `bin/suite_impacto_host.sh:75`, `bin/tests/test_suite_impacto.py:761`.

LEI-AKITA: origem=supervisão da unidade (`bin/tentativa.py:124`), testemunha=estado bruto do systemd (`bin/tentativa.py:83`), RED=C19 local e C16/C18 na VM [nao verificado] (`bin/tests/test_tentativa.sh:246`), quem-mais-le=selo e repasse de `DISPENSADOS` (`bin/tests/test_tentativa.sh:34`, `bin/suite_impacto_host.sh:75`), juizes novos=0 (`bin/tentativa.py:73`), padrao=n/a (instrumento).

## 24/12 01:16 · sessao 5a97217da3ce · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar a leitura pela lei escrita e cumprir o portao de conferencia antes da vaga | onde: CLAUDE.md:238 [nao verificado]

**1. Reabertura.** O corte literal pode reabrir esta fatia por uma volta. O desenho anterior dizia “Encerra sem nova pergunta”, e o novo corte diz “volta por UMA volta” e “Muda o encerramento das 18:40”. A PARADA 3 dá força de ordem a `corte Ronald` “nos seus limites”. Sem esse corte, o LAÇO com teto estourado só poderia “reduzir ao que cabe no teto ou encerrar”. O 2110 autorizou a prova e disse “Este aval nao reabre a construcao”. A autorização da volta vem do 0115. Anexo x_4_desenho_e_bloqueios.md:19–23, anexo x_1_aval.txt:1,6, anexo x_3_avais_citados.txt:15–16, CLAUDE.md:212–215,231–235.

A ENTRADA-DE-OBRA exige resposta para obra nova. Aqui o texto retoma a mesma fatia. (1) “JA FAZ OU E PRODUCAO?” A prova mostra falha do registro de tentativas. (2) “QUANTO AFETA?” Há 12 cenários de VM. Colabs, dias e minutos por competência estão [nao verificado]. (3) “CABE EM SAIDA QUE JA EXISTE?” O texto reutiliza o registro e a bateria. Outra saída que resolva a falha está [nao verificado]. (4) “DEPENDE DE JUIZ EM OBRA?” O escopo declarado fica na fatia do registro. Dependência adicional está [nao verificado]. (5) “APETITE” está escrito em uma volta, com teto e encerramento. A moratória diz “nenhum instrumento novo ate 2 curas de produto no ar”. O 1305 traz “excecao a moratoria de ferramenta so para esta fatia”, que é a fatia retomada. CLAUDE.md:255–283, app/docs/PROMPTS.md:1640, anexo x_3_avais_citados.txt:6–7, anexo x_1_aval.txt:1–8, anexo x_2_prova.txt:3–16.

**2. Pronto.** A semana era requisito do pouso e já segurava o orquestrador. O item (5) muda expressamente o primeiro requisito e mantém a semana antes do orquestrador. O 1345 proíbe “comecar antes do registro do job pousar”. A leitura conjunta exige pouso **e** semana antes de começar o orquestrador. O PRINCÍPIO ainda cobra “o PRONTO da fatia” e “suite verde antes de todo pouso”. A fila de redação é distinguir `r.rc` de pouso de instrumento **FEITO**. A regra “so e FEITA com o PRIMEIRO EFEITO REAL medido em producao” manda registrar `NO AR SEM EFEITO` até haver efeito real no RELATO, com arquivo e hora. A prova da VM não documenta esse efeito. Anexo x_4_desenho_e_bloqueios.md:23,30,48, anexo x_1_aval.txt:7,10–12, app/docs/CORTES.md:827–830, CLAUDE.md:166–177, .claude/skills/raias-e-pouso/SKILL.md:67–72, anexo x_2_prova.txt:1–21.

**3. Teto e escopo.** “So em `bin/tentativa.py`”, “so em `bin/tests/test_tentativa.sh`” e “uma volta, 220 linhas de codigo e 290 de teste” são compatíveis como limites do trabalho novo. O teto anterior era 200/250, e o laudo anterior registrou 200/254. A leitura literal permite levar `bin/suite_impacto_host.sh` e `bin/tests/test_suite_impacto.py` como já vierem do guardado. Editá-los nesta volta excederia o escopo. O conteúdo de `refs/guardado/esmeril-tentativa-r4`, suas contagens e o diff de pouso estão [nao verificado]. A dispensa da bateria vale para os 11 casos **na bateria**. O corte diz que “os 11 rodam na prova da VM em todo pouso que tocar o registro”. Anexo x_1_aval.txt:1,4–6, anexo x_4_desenho_e_bloqueios.md:19–22,40, anexo x_3_avais_citados.txt:12–13, CLAUDE.md:31–32.

**4. Pétrea e rito.** Os quatro caminhos nomeados estão fora da lista por nome. Para `bin/tests/`, a guarda também lê se o conteúdo da base ou da candidata “NOMEIA” um item da lista. O conteúdo final dos selos está [nao verificado]. Para o escopo descrito vale “`bin/` comum e migration sao do Codex construtor”. A guarda da escrita do construtor exclui `logs/`, e a prova é da sessão. CLAUDE.md:325–335,344–353, bin/codex_pergunta.sh:328–358, anexo x_3_avais_citados.txt:15–16.

O rito inclui RED-CERTO, volta do meio com bateria de host, verificador Codex, inteira verde e **opus final**. O PRINCÍPIO torna o opus obrigatório em “concorrencia”, que é o comportamento de pai e filhos sob teste. Além disso, a L-126 exige para “todo MERGE que toca `bin/`” o `APROVA-DIFF <OBRA> guardado=<sha256>` do opus final, em `logs/<OBRA>/final/laudo_*.md`, sobre o diff que pousa, incluindo o que vier do guardado. O pouso de instrumento é próprio. Anexo x_1_aval.txt:4–7, CLAUDE.md:150–154,175–178, app/docs/LEIS.md:133,149, .claude/skills/cura-e-selos/SKILL.md:50–57, bin/disjuntor.py:2563–2574.

**5. Prova.** A repetição das 01:11:12, `rc=0`, mostra 12 casos com cinco execuções cada. Em `stop`, `TERM` e `KILL` após a porta sair 0 com filho vivo, o verde caiu de 5/5 para 0/5 em cada caso. Com o pai, somente os dois casos que deviam dar verde deram 5/5. Isso sustenta “HA REGRA” para os cenários da tabela. Anexo x_2_prova.txt:1–17. [nao verificado]

Para memória, o recorte mostra `oom-kill exited 0` e `DefaultOOMPolicy desta VM: continue`. “Estoura o teto” na tabela aparece como `timeout killed TERM`. Os dois resultados de 3/3 alegados, a política aplicada àquela unidade, a saída integral das 01:07, o ensaio intermitente sem guardar o objeto e as 100 portas instantâneas estão [nao verificado]. O trecho de `pai.py` mostra que o objeto é guardado. O anexo também não demonstra a conferência verde prévia nem a ausência de bateria de host rodando, condições do complemento do 2110. Portanto, “cumprido” fica [nao verificado] no alcance integral. A frase “nao precisa [...] reconferir” refere-se ao 2110 e não dispensa a conferência do 0115. Se o AVAL-CONFERIDO for exigível e houver correção, vale “reconferencia verde” com chamada real e recibo do escritor existente, ou dispensa literal. Anexo x_1_aval.txt:2–5,12, anexo x_2_prova.txt:12–13,19–30, anexo x_3_avais_citados.txt:25–27, CLAUDE.md:238–242. [nao verificado]

**6. Omitidos.** O FECHA-CONTRATO consta como “cumprido 22/12 21:19” e confirma “o orquestrador so comeca com o registro do job no ar”. A cópia registra a versão antiga encerrada às **11:54**. As **11:53** do aval estão [nao verificado]. Os dois HOOK aparecem só como títulos em x_3. Na cópia, o 1705 “substitui [...] HOOK-VOLTA-A-FILA-1112-1700 inteiros” e foi por sua vez substituído pelo HOOK-9G-FINALIZA. O motivo da omissão confere quanto à configuração do gerenciador e dos hooks, embora os cortes também tratassem de fila e pouso. O 0115 limita `OOMPolicy=stop` à unidade da tentativa. Anexo x_1_aval.txt:4,14, anexo x_3_avais_citados.txt:18–23, app/docs/BACKLOG.md:3018, app/docs/PROMPTS.md:3771,3774,3790.

Na cópia, o corte omitido que importa é **FATIA-B-CONSTROI-JA**. Ele diz “proibido de comecar antes de a fatia b estar no ar”. O portão da semana se soma a essa condição enquanto ela vigorar. Seu estado posterior está [nao verificado] em x_3. A “primeira vaga livre” é a primeira vaga elegível, com os portões atendidos. A retirada de 23/12 diz “Vale a regra de vaga que ja valia antes”. A troca de palavra em `LEITOR` não comprova dispensa de leitor independente. O enquadramento desse texto pela regra de aval pesado está [nao verificado]. App/docs/CORTES.md:1345–1352,1357,1471–1475, app/docs/LEIS.md:634, anexo x_3_avais_citados.txt:1–27, anexo x_1_aval.txt:9,15–16, CLAUDE.md:193–196,238–242.

## 24/12 01:15 · sessao f925a802f6e9 · RECONCILIAR-SEM-GATILHO · leitura · origem=Code

RESUMO: achado | proximo: confirmar a precedência entre cobrança de selfie e absolvição pelo C6 | onde: app/chamados/juizes.py:1664

### 1. Quem abre e sobre que dia

- O emissor retroativo da cópia é `marcar_foto_ausente_retro --apply`, agendado diariamente às **08:25**, depois de `flip_automatico`. Varre as últimas **72 horas** de batidas de aparelho ainda não retratadas. Consulta `selfie_ausente` com o canal gravado, a presença de `FotoBatida` ou `Batida.foto` e o tempo decorrido. O prazo é zero para PWA e 90 minutos para APK ou canal desconhecido. Os dois kernels de `api_bater_ponto` também podem abrir no ato pelo PWA. [app/config/crons.py:733] [app/ponto/management/commands/marcar_foto_ausente_retro.py:45] [app/ponto/management/commands/marcar_foto_ausente_retro.py:63] [app/ponto/registro_batida.py:101] [app/api/views.py:454] [app/api/views_core.py:438]
- O retro passa `ultima_batida.id`, tipo e hora à porta de emissão, com origem `cron_foto_ausente`. A pergunta datada fica no **dia do turno da batida**, que pode ser a véspera da data civil. A porta busca a célula desse dia para ligar a FK. O veredito da célula e o C6 ficam fora do critério de nascimento de uma nova `foto_ausente`. [app/ponto/management/commands/marcar_foto_ausente_retro.py:94] [app/chamados/services/disputa_emissao.py:408] [app/chamados/services/disputa_emissao.py:768] [app/chamados/models.py:3525] [app/chamados/models.py:3557] [app/chamados/models.py:3674]
- As 18 da amostra são do dia **22/12/2026**, competência `202701`. O emissor, o canal e a hora de abertura de cada PK estão **[nao verificado]**. A distribuição dos motivos nos PKs vizinhos também não identifica o emissor. [x_1_medida.txt:3] [x_1_medida.txt:23]

### 2. Como o C6 julga

**Morta no ramo geral do veredito da célula**, quando a pergunta está sem resposta e a célula tem veredito que não acusa, com a ata sem marcos pendentes. O C6 lê `celula.veredito`. O rótulo `status_dia='ok'`, sozinho, é insuficiente: `cobranca_indevida`, por exemplo, pode produzir `ok` e consta de `VEREDITOS_ACUSAM`. Se há marco pendente na ata, o ramo só absolve com prova do próprio marco. `foto_ausente` não está no mapa de marcos e não ganha um ramo próprio de selfie no C6. [app/chamados/juizes.py:1619] [app/chamados/juizes.py:1649] [app/chamados/juizes.py:996] [app/chamados/juizes.py:1020] [app/escala/models.py:1927] [app/ponto/status_dia.py:161]

Para as 18 medidas, a evidência de morte é **causa 21, estado 1**. O seletor exige célula julgada com veredito que não acusa e pergunta sem carimbo de materialização. A função real exige C6 falso e exclui dia trancado. O valor literal de `veredito` e a ata de cada linha estão **[nao verificado]**. [x_1_medida.txt:39] [x_3_legenda_da_sonda.txt:11] [app/chamados/reconciliador.py:798] [app/chamados/reconciliador.py:829]

### 3. O que aparece enquanto a disputa está aberta

| Superfície | Efeito da pergunta morta pelo C6 e ainda sem carimbo |
|---|---|
| **App do colaborador e painel dele** | Fica fora do questionário pendente, do histórico servido por essa consulta e das perguntas do cartão nativo de chamados. Não soma em `questionarios_pendentes` nem no badge **Responder DP**. O chamado ainda pode aparecer pelo próprio estado e contar como não lido se tiver nota do DP nas condições do contador. O POST direto da pergunta devolve 404. [app/chamados/services/pergunta_no_app.py:46] [app/chamados/services/pergunta_no_app.py:116] [app/chamados/services/pergunta_no_app.py:131] [app/api/views.py:1008] [app/api/views.py:2471] [app/api/views.py:2577] |
| **Web/PWA do colaborador** | O cartão só renderiza o formulário para `p.viva`, e o POST também consulta o C6. O espelho ainda pode exibir **Em revisão pela supervisão**, e a API do espelho ainda pode servir `em_disputa=true`, pois ambos leem a disputa aberta. A guarda do PDF também consulta a disputa aberta. [app/templates/chamados/partials/_card_atendimento.html:75] [app/chamados/models.py:4284] [app/chamados/views.py:1279] [app/templates/ponto/espelho.html:14] [app/api/views.py:1326] [app/api/views.py:1659] [app/relatorios/pdf_espelho.py:822] |
| **Detalhe do chamado, ficha e calendário** | O detalhe do gestor filtra as perguntas pelo C6, mas conserva o cabeçalho e os motivos da disputa aberta. A ficha, o destaque de motivo no drawer, o calendário e a tarefa do dia usada pela folha também consultam o C6 para suas pendências. [app/chamados/services/acoes_chamado.py:353] [app/templates/chamados/detalhe_local.html:276] [app/colaboradores/services/ficha.py:166] [app/colaboradores/services/drawer.py:101] [app/colaboradores/services/calendario.py:700] [app/chamados/services/tarefa_do_dia.py:689] [app/folha/fora_da_folha.py:72] |
| **Modal do fio e tela de disputas do admin** | O modal carrega todas as perguntas das disputas abertas. Pode mostrar **“Confirme a presença no posto”** e **“Aguardando resposta do colaborador”** na linha, sem botão de validar para a pergunta muda. O explicador pode dizer **“Tudo resolvido — a disputa pode fechar”** se o C7 liberar o conjunto. A tela de disputas do admin também lista a linha, com checkbox e estado **Pendente** enquanto está muda e sem carimbo. O POST por pergunta relê o C6 e recusa a seleção se nenhuma escolhida estiver viva. [app/chamados/services/fio.py:403] [app/chamados/catalogo/perguntas.py:94] [app/templates/chamados/partials/modal_fio.html:159] [app/templates/chamados/partials/modal_fio.html:360] [app/chamados/services/fio.py:476] [app/chamados/services/explicador.py:183] [app/templates/chamados/disputa_admin.html:20] [app/chamados/models.py:3714] [app/chamados/models.py:2342] |
| **Fila do DP, cobrança e contadores** | Em **Pendências de disputas**, a linha não gera `AGUARDA_COLAB`. Se o resto da disputa permitir, ela entra em `PRONTA_FECHAR`, exibida como **Falta materializar**, e conta no total de disputas. A fila de respostas a validar, a validação inline e a cobrança de quem ainda deve resposta consultam C6. Já a Central e suas pílulas por verbo usam `creditos_perguntas` com `q_vivas()` em SQL, sem executar o C6 por linha. Para a muda com célula definitivamente absolutória, o próprio SQL exclui o crédito. Um chamado acionável ainda pode aparecer em **Decidir**, conforme seu estado e as demais perguntas. Os contadores de chamados ativos e de disputas abertas no modal usam o estado dos respectivos registros. [app/chamados/relatorios_disputa.py:11] [app/chamados/relatorios_disputa.py:48] [app/colaboradores/views.py:3217] [app/chamados/juizes.py:1971] [app/chamados/views_cobrar.py:184] [app/chamados/services/cobranca.py:237] [app/chamados/services/painel.py:229] [app/chamados/services/raiox.py:147] [app/chamados/models.py:4273] [app/chamados/catalogo/natureza.py:41] [app/chamados/views.py:939] |

O emissor também pode pedir push **“Toque para responder”** ao abrir a disputa ou agregar motivo novo, sem filtrar pelo C6. Entrega efetiva do push, telas abertas e contadores vistos pelos 15 colaboradores ou pelo DP estão **[nao verificado]**. [app/chamados/services/disputa_emissao.py:779] [app/chamados/services/disputa_emissao.py:2054] [x_1_medida.txt:23] [nao verificado]

### 4. Quem fecha e o que acontece com a foto tardia

- **Pergunta.** O consumidor de `EventoCelula`, agendado a cada minuto, chama `retratar_perguntas_absolvidas_por_celula`. A mesma porta é alcançada pelo reconciliador do signal de batida e pelo evento do filho que morre. Ela grava `via_resolucao='celula_absolveu'`, `materializada_em` e `materializada_por` com o usuário de sistema, sem criar resposta ou validação. A porta relê o C6 e respeita o veto de competência. O receiver de outbox da pergunta pula `created=True`. `reconciliar_chamados --alarme` só conta. O que aconteceu com o evento de cada PK da amostra está **[nao verificado]**. [app/config/crons.py:429] [app/chamados/reconciliador.py:1783] [app/chamados/reconciliador.py:1864] [app/chamados/reconciliador.py:731] [app/chamados/reconciliador.py:748] [app/chamados/models.py:3854] [app/chamados/models.py:3918] [app/chamados/signals.py:279] [app/chamados/management/commands/reconciliar_chamados.py:105]
- **Disputa.** Depois do carimbo, o reconciliador fecha pelo C7 se não houver pergunta viva nem resposta sem veredito. Grava autor de sistema, motivo `veredito` e a resolução de absolvição pela célula. O signal tenta reconciliar o chamado-pai pela própria porta. [app/chamados/reconciliador.py:758] [app/chamados/models.py:2137] [app/chamados/models.py:2301] [app/chamados/models.py:2390] [app/chamados/signals.py:35]
- **Upload tardio.** Com a disputa ainda aberta, o motivo presente e a FK `batida_origem` casando, o upload ainda acha a pergunta mesmo após `celula_absolveu`. O seletor exclui `duplicata` e `motivo_retratado`, sem exigir C6 vivo ou materialização nula. Tenta gravar a resposta automática preservando texto existente e chama `validar_pergunta`. Se a disputa já fechou, perdeu o motivo ou a pergunta é legada sem o episódio, ela fica fora da seleção. A foto é anexada à batida antes dessa busca. [app/api/views.py:833] [app/api/views.py:849] [app/api/foto_recebida.py:28] [app/api/foto_recebida.py:64] [app/api/foto_recebida.py:86] [app/api/foto_recebida.py:102] [app/chamados/models.py:2992]

### 5. O que está decidido pela lei

**A abertura está decidida.** O corte de `x_2` diz **“foto ausente e COBRANCA (abre disputa, como hoje)”** para batida de aparelho sem as duas formas de foto depois do prazo do canal. O aval posterior confirma PWA no ato, APK em 90 minutos e os três chamadores. [x_2_cortes_selfie.txt:1] [app/docs/CORTES.md:561] [app/docs/LEIS.md:282] [app/docs/PROMPTS.md:1523]

**A permanência da cobrança quando a célula absolve está [nao verificado].** A L-020 trata da soberania do dia e dos marcos. A L-061, o tabuleiro 4a e `FIO-MORTO-E-ESTRUTURAL` tratam do lastro da cobrança pelos marcos da ata, sem nomear selfie como marco. O C7 manda fechar com C6 vazio e nenhuma resposta sem veredito, sem decidir o que o C6 deve fazer nesse cruzamento. Os contratos vivos de juiz único, escritor único e delegação do prazo identificam as autoridades e as portas. `COMP11-SEM-TRAVA` trata de recálculo de competência. Nenhum desses textos fixa a precedência entre o corte específico de selfie e a absolvição geral da célula. [app/docs/LEIS.md:71] [app/docs/LEIS.md:97] [.claude/skills/crons-e-tabuleiro/SKILL.md:11] [app/docs/CORTES.md:531] [app/docs/CORTES.md:550] [app/core/contratos_estruturais.py:265] [app/core/contratos_estruturais.py:501] [app/config/crons.py:2297] [app/docs/CORTES.md:817]

### 6. Testes que travam os comportamentos [nao verificado]

- **Abre pelo retro.** `test_MORDE_batida_de_app_sem_selfie_passado_o_prazo_e_marcada` exige disputa, pergunta, FK da batida e dia do turno. `test_T1_retro_nasce_com_batida_e_dia_do_juiz_e_repete_sem_duplicar` fixa também a repetição sem duplicar. [app/ponto/tests/test_bug126_selfie_invisivel.py:65] [app/chamados/tests/test_cef_c1_episodios.py:56]
- **Morre e recebe carimbo pelo ramo geral.** `test_3_celula_que_absolve_mata` fixa C6 falso com `concorde`. `test_morta_por_celula_ganha_via_propria` fixa `celula_absolveu` com uma fixture `orfao_14h`. `test_T3_foto_tardia_primeira_batida_nao_extingue_segunda` fixa o upload por episódio. Um teste que fixe especificamente **`foto_ausente` + `status_dia='ok'`** ou a precedência entre as duas regras está **[nao verificado]**. [app/chamados/tests/test_pergunta_viva.py:38] [app/chamados/tests/test_selo_celula_absolveu.py:60] [app/chamados/tests/test_selo_celula_absolveu.py:66] [app/chamados/tests/test_cef_c1_episodios.py:114] [nao verificado]

### 7. ENTRADA-DE-OBRA

1. **Já faz ou é produção?** A cópia já abre a pergunta e já tem porta para carimbar a absolvida. Em produção, a amostra confirma o estoque sem pendente no instante da leitura. A falha de gatilho por PK e a necessidade de mudar o comportamento dependem da atribuição do ato e da precedência acima. [CLAUDE.md:260] [x_1_medida.txt:1] [x_1_medida.txt:23] [app/chamados/reconciliador.py:748]
2. **Quanto afeta?** **18 perguntas, 15 colaboradores e 15 dias-colab**, em `202701`, todos em 22/12. O limiar de dez se aplica aos afetados confirmados pela causa. Falta medir a classe no universo da competência e da anterior, quantos ficaram efetivamente expostos ou sem saída, minutos por competência e eventual valor errado já exportado. As funções reais são `qs_perguntas_absolviveis` e `perguntas_absolvidas_pela_celula` para o estoque, `consulta_do_app` para exposição acionável, `DisputaSupervisao.pode_fechar` para a saída e `recalcular_fechamento_mes(..., somente_leitura=True)` para os números da folha. Esses resultados estão **[nao verificado]**. [x_1_medida.txt:39] [CLAUDE.md:263] [app/chamados/reconciliador.py:798] [app/chamados/reconciliador.py:829] [app/chamados/services/pergunta_no_app.py:73] [app/chamados/models.py:2137] [app/ponto/services/fechamento.py:654]
3. **Cabe em saída existente?** Sim, para tratar o estoque. A lista ao DP e a ação **Regularizar disputa** no chamado-pai já existem. A ação passa pela materialização e pelo C7. A tela de encerrar perguntas marcadas exige uma pergunta viva na seleção. O conjunto de disputas que o C7 liberaria hoje está **[nao verificado]**. [CLAUDE.md:270] [app/chamados/views.py:502] [app/chamados/services/acoes_disputa.py:160] [app/chamados/models.py:2342]
4. **Depende de juiz em obra?** Se o recorte mexer na atribuição do dia da batida ou nos insumos de turno e célula, a dona viva é **DIA-DA-BATIDA-JUIZ-UNICO**, que absorveu **MOTOR-LE-O-TURNO**. A unificação do critério de prazo da selfie já está implementada. A atribuição de uma mudança só de precedência selfie/C6 a uma obra viva específica está **[nao verificado]**. [CLAUDE.md:273] [app/docs/BACKLOG.md:1943] [app/docs/BACKLOG.md:2574] [app/ponto/registro_batida.py:110]
5. **Menor escopo e teto.** A entrada fica sem obra independente por ora. Se a precedência for decidida e a medida confirmar mudança necessária, o menor escopo é a interação já existente entre emissão, vitalidade e fecho da `foto_ausente` sem resposta, com célula absolutória. **Uma volta** é o teto sugerido para esse recorte, condicionado a contrato escrito. Teto aprovado **[nao verificado]**. [CLAUDE.md:273] [CLAUDE.md:277] [app/chamados/services/disputa_emissao.py:768] [app/chamados/juizes.py:1649] [app/chamados/reconciliador.py:748]

### 8. Os quatro chamados da causa 20

Os PKs **37191, 38034, 43342 e 47339** passam pela leitura `_absolvido_pela_celula`, ficam sem pendente na célula e recebem **estado 5**, porta seca recusada. `absolvidos_sem_evento` conta pelo predicado da célula e pela ausência de pendente. `reconciliaria()` vai além: exige transição `RECONCILIAR` permitida, premissa regularizada para a folha ou exceção de agrupamento/dedup, guarda de conversa do pai quando aplicável e possibilidade de fechar sem deixar pergunta viva ancorada sem reata. Por exemplo, a guarda da premissa lê a ata do dia forte e pode encontrar uma lâmpada apagada mesmo com o veredito aceito pelo primeiro predicado. O ramo que recusou **cada um dos quatro** está **[nao verificado]**. [x_1_medida.txt:35] [x_1_medida.txt:49] [x_3_legenda_da_sonda.txt:20] [app/chamados/reconciliador.py:1321] [app/chamados/reconciliador.py:1604] [app/chamados/models.py:712] [app/chamados/models.py:810] [app/chamados/models.py:1374] [app/chamados/juizes.py:562] [app/chamados/models.py:462]

A saída existente é **lista ao DP para revisar a guarda de cada chamado** e usar a porta humana do chamado quando o fato permitir. Ela também tem guarda de furo. O outbox já tem `--semear`, mas a retratação automática que ele acorda passa pelo mesmo `reconciliar()`. Novos eventos, por si, não liberam uma recusa que persiste. Minutos e dinheiro errado já exportado desses quatro estão **[nao verificado]**. [CLAUDE.md:263] [CLAUDE.md:270] [app/chamados/services/acoes_chamado.py:325] [app/chamados/models.py:205] [app/chamados/management/commands/consumir_eventos_celula.py:14] [app/chamados/reconciliador.py:1304] [app/chamados/reconciliador.py:647]

## 24/12 01:05 · sessao 286474e03216 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergência sobre a linha do RELATO | onde: anexo:x_1_aval.txt:7

**1. Moratória e encerramento.** A prova cabe no corte. O aval diz “Este aval nao reabre a construcao: diz se vale reabrir” e reserva a volta do registro à decisão do Ronald. A moratória veda “nenhum instrumento novo”, a L-008 autoriza “medir, provar na sombra” e a ENTRADA-DE-OBRA incide quando “obra nova abre”. Com o teto estourado, a PARADA 3 limita a decisão a “reduzir ao que cabe no teto ou encerrar”. O laudo manda “encerrar pelo teto do desenho avalizado”, e o aval relata “encerrar sem pouso”. O literal “sem pergunta” da colheita das 18:40 está [nao verificado]. `anexo:x_1_aval.txt:1,7`, `anexo:x_2_verif_reg4.txt:1,5`, `anexo:x_4_avais_citados.txt:44–48`, `app/docs/PROMPTS.md:1640`, `app/docs/LEIS.md:66`, `CLAUDE.md:231–234,255–259,277–283`

**2. Ordem.** A dependência confere. O orquestrador vem “logo depois do registro do job” e é proibido “comecar antes do registro do job pousar”. A cópia põe ESMERIL no `TEMPO2` e O121 no `TEMPO3`. O complemento resolve a precedência deste passo: a conferência abre “JA no Codex, primeira da fila”, sem esperar O196 ou O121, que o complemento declara encerrada. A prova na VM continua condicionada a “conferencia verde e sem bateria de host rodando” e preserva a vez da K1. A posição atual de K1 e O196 na fila completa está [nao verificado]. `app/docs/CORTES.md:828–830`, `app/docs/BACKLOG.md:8–10`, `CLAUDE.md:212–215`, `anexo:x_1_aval.txt:1`, `anexo:x_5_complemento.txt:2`

**3. Fatos.** A medida mostra `MainPID=0 TasksCurrent=1` antes de cada parada e `lanca_rc=0 estado=verde` em `parada`, `term` e `kill`, sempre com `success/exited/0`. O controle `sozinho` deu `timeout/exited/0`, vermelho. Os comandos efetivamente usados e o tempo decorrido até cada parada estão [nao verificado]. No aval, B3 aparece pelo comportamento, sem a sigla. B1 “Teto excedido”, B2 “Verde sem prova da identidade do escritor”, B4 “Campo com dois significados” e B5 “Pronto pendente” ficaram sem nome sob “OS OUTROS BLOQUEIOS do verif_reg4”. Isso fica na fila de redação. `anexo:x_3_medida_b3.txt:2–9`, `anexo:x_1_aval.txt:2,5`, `anexo:x_2_verif_reg4.txt:5,7,9,11,13` [nao verificado]

**4. Omitidos.**

- **ESMERIL-ANDA:** confere. O corte diz “segura-se so o pouso” e “a troca so com aval meu”. A prova fica dentro desses limites. `anexo:x_4_avais_citados.txt:2`, `anexo:x_1_aval.txt:1,10` [nao verificado]
- **FATIA-B-CONSTROI-JA:** o motivo serve para esta prova, com uma precisão na fila. O corte permite abrir o construtor com “volta e verificador verdes, sem esperar a inteira, a leitura final nem o pouso” da a16c. “A fatia b nao abre sem o registro” descreve o efeito do encerramento da a16c, registrado às 11:53. `anexo:x_4_avais_citados.txt:30–35`, `anexo:x_1_aval.txt:10`, `app/docs/RELATO.md:1596`
- **RUNNER-FECHA-CONTRATO:** confere para a sequência da versão antiga, “a16c, fatia b, orquestrador”. O requisito geral continua valendo: “o orquestrador so comeca com o registro do job no ar”. O RELATO confirma que a fatia a “ENCERRA sem pouso” às 11:53. `anexo:x_4_avais_citados.txt:14–19`, `app/docs/RELATO.md:1596`
- **Fora de PROCUREI e OMITI:** faltaram o aval do registro novo, que fixa “o teto, os casos vermelhos e o pronto”, o aval da bateria, que exige os 11 casos “em todo pouso que tocar o registro”, e os cortes de fila e exclusividade da VM. A prova avulsa preserva esses limites e o complemento explicita sua vez. A alteração do selo às 19:51 e o efeito da extensão do arquivo estão [nao verificado]. `anexo:x_1_aval.txt:9–12`, `anexo:x_4_avais_citados.txt:44–48`, `app/docs/CORTES.md:1411`, `app/docs/PROMPTS.md:4199`, `anexo:x_5_complemento.txt:2`

**5. Proibido e pronto.** O vermelho está na entrega. O texto diz “nenhum arquivo de bin/ ou de app/ muda” e exige “uma linha no topo do RELATO”. O leitor abre `app/docs/RELATO.md`. Gravar a linha viola a proibição literal. Pela PARADA 1, a linha informativa “ha regra” ou “nao ha regra” cabe no topo sem estacionar a obra. O estacionamento lê `PAREI:` com `!` ou `lei:`. A unidade transitória é compatível com “unidade ou timer permanente” proibidos, e o texto permite expressamente “ler e rodar em copia descartavel”. A disponibilidade da referência guardada está [nao verificado]. `anexo:x_1_aval.txt:1,6–7`, `CLAUDE.md:31–32,191–192`, `bin/hook_stop_fila1.py:33,1760–1776`

**6. Casos.** Os dez cobrem a distinção pedida no cenário medido: dois fins naturais elegíveis a verde, três paradas depois da saída zero com filho vivo, três com o principal ainda vivo, um teto e uma saída diferente de zero. Fica na fila a corrida entre o fim natural do filho e a parada externa. A tabela de cinco execuções por caso e a existência do fato que os separa estão [nao verificado]. `anexo:x_1_aval.txt:3–4,7`, `anexo:x_3_medida_b3.txt:2–9` [nao verificado]

## 24/12 01:01 · sessao 894554ad8966 · RECONCILIAR-SEM-GATILHO · censo · origem=Code

RESUMO: achado | proximo: medir com a sonda de leitura | onde: app/chamados/management/commands/reconciliar_chamados.py:20

```python
import logging
import signal
import sys
from collections import defaultdict, namedtuple
from functools import cache
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.db import connection
from django.db.models import Exists, OuterRef, Prefetch
from django.utils import timezone

from chamados import reconciliador as rec, rejuncao
from chamados.catalogo import premissa
from chamados.catalogo.furo_modulos import FURO_MODULES
from chamados.catalogo.motor import VIVOS
from chamados.juizes import (
    _dia_de_turno_da_pergunta, dias_do_fato, pergunta_respondida,
    pergunta_viva, tranca_da_consulta, tranca_em_lote,
    um_colaborador_por_identidade,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, PerguntaDisputa
from chamados.services import becos
from chamados.services.fio import dias_das_perguntas, veto_de_competencia
from colaboradores.models import Colaborador, Empresa
from escala.models import EventoCelula
from escala.services.regeneracao import janelas_de_regeneracao
from ponto.janelas import janela_anterior, janela_atual
from ponto.supra_juiz import perguntas_que_seguram_csf

# 0 = todos; 1 = chamados e rejuncao; 2 = perguntas; 3 = becos e outbox.
PARTE = 0
EMPRESA = 0
LOTE = 500
CAUSAS_PREMISSA = {
    premissa.FATO_TURNO_ABERTO: 11,
    premissa.FATO_ANCORA_AUSENTE: 12,
    premissa.FATO_FILHOS_VIVOS: 13,
    premissa.FATO_PAR_INTEGRO: 14,
    premissa.FATO_VINCULO_DIVERGENTE: 15,
}
Linha = namedtuple("Linha", "tipo pk colab empresa comp dia causa estado fila alarme dias evento espera")
local = [0, 0]


class Falha(BaseException):
    pass


def prazo(_sig, _frame):
    raise Falha(1)


def log_da_sonda(_logger, registro):
    if registro.exc_info or registro.levelno >= logging.ERROR:
        raise Falha(2)


def sql_de_leitura(execute, sql, params, many, context):
    comando = sql.lstrip().upper()
    if many or not comando.startswith(("SELECT ", "WITH ")):
        raise Falha(3)
    if any(marca in comando for marca in (" FOR UPDATE", " FOR NO KEY UPDATE", " FOR SHARE", " FOR KEY SHARE")):
        raise Falha(3)
    return execute(sql, params, many, context)


def blocos(itens):
    for inicio in range(0, len(itens), LOTE):
        yield itens[inicio:inicio + LOTE]


def competencia(fim):
    return fim.year * 100 + fim.month


def faixa(dias):
    if dias < 0:
        return -1
    return sum(dias >= limite for limite in (1, 3, 8, 15, 31, 61))


def medir(agora):
    hoje = timezone.localtime(agora).date()
    linhas = []
    local[:] = [25, 0]
    qs_empresas = Empresa.objects.only("dia_inicio_competencia")
    qs_colabs = Colaborador.objects.select_related("empresa", "posto")
    if EMPRESA:
        qs_empresas = qs_empresas.filter(pk=EMPRESA)
        qs_colabs = qs_colabs.filter(empresa_id=EMPRESA)
    empresas = qs_empresas.in_bulk()
    if EMPRESA and EMPRESA not in empresas:
        raise Falha(5)
    colabs = qs_colabs.in_bulk()
    donos_do_recorte = qs_colabs.order_by().values("pk")

    def recorte(qs, campo="colaborador_id"):
        return qs.filter(**{campo + "__in": donos_do_recorte}) if EMPRESA else qs
    por_colab, por_celula, mortes_colab, mortes_celula = {}, {}, {}, {}
    fila_lida = []
    for causa, qs, donos, celulas in (
        (28, rec.eventos_pendentes(), por_colab, por_celula),
        (25, EventoCelula.objects.filter(rec.filtro_evento_morto()), mortes_colab, mortes_celula),
    ):
        for pk, cid, cel, dia, criado in recorte(qs).order_by("criado_em", "pk").values_list(
            "pk", "colaborador_id", "celula_id", "data", "criado_em"
        ).iterator(chunk_size=LOTE):
            donos.setdefault(cid, (criado, pk))
            celulas.setdefault(cel, (criado, pk))
            if PARTE in (0, 3):
                fila_lida.append((causa, pk, cid, dia, criado))

    def fila_de(cid, cel=None):
        for codigo, chave, mapa in (
            (2, cel, por_celula), (1, cid, por_colab),
            (4, cel, mortes_celula), (3, cid, mortes_colab),
        ):
            if chave in mapa:
                return codigo, mapa[chave]
        return 0, None

    @cache
    def janela(eid, dia):
        return competencia(janela_atual(dia, empresas.get(eid))[1]) if dia else 0

    def idade(instante):
        return (hoje - timezone.localtime(instante).date()).days if instante else -1

    def add(tipo, pk, cid, dia, causa, estado=0, fila=-1, alarme=0, desde=None, evento=None):
        colab = colabs.get(cid)
        eid = (colab.empresa_id or 0) if colab is not None else 0
        linhas.append(Linha(tipo, pk, cid or 0, eid, janela(eid, dia), dia,
                            causa, estado, fila, int(alarme), idade(desde),
                            evento[1] if evento else 0, idade(evento[0]) if evento else -1))

    def estado_do_chamado(ch, resposta=False):
        if resposta and perguntas_que_seguram_csf(ch, agora=agora):
            return 4
        if rec.retencao_da_retratacao(ch, via_reconciliar=True, agora=agora) is not None:
            return 2
        if ch.tem_guarda_de_conversa_no_reconciliar() and perguntas_que_seguram_csf(ch, agora=agora):
            return 4
        return porta_do_chamado(ch.pk)

    @cache
    def porta_do_chamado(pk):
        return 1 if chamados_por_pk[pk].reconciliaria(agora=agora) else 5

    @cache
    def janelas_regen(cid):
        return janelas_de_regeneracao(cid)

    if PARTE in (0, 1):
        local[:] = [11, 0]
        chamados = list(recorte(ChamadoColaborador.objects.filter(status_local__in=VIVOS))
                        .select_related("celula", "justificativa_relacionada").order_by("pk"))
        chamados_por_pk = {ch.pk: ch for ch in chamados}
        dias_chamados = dias_do_fato(chamados)
        for ch in chamados:
            local[1] = ch.pk
            cid = ch.colaborador_id
            if cid is not None:
                ch.colaborador = colabs[cid]
            dia = dias_chamados[ch.pk]
            fila, evento = fila_de(cid)
            base = (1, ch.pk, cid, dia)
            add(*base, 1)
            vd = rec._veredito_premissa(ch)
            if vd is None or vd.viva:
                continue
            causa = CAUSAS_PREMISSA[premissa.fato_da_classe(ch.modulo_origem, ch.subcategoria)]
            csf = None
            if ch.modulo_origem in FURO_MODULES:
                _, csf = rec.consultar_csf_da_premissa_morta(
                    ch, agora=agora, janelas_regen=lambda: janelas_regen(cid)
                )
            if csf is False:
                estado = 4 if perguntas_que_seguram_csf(ch, agora=agora) else 6
            else:
                estado = estado_do_chamado(ch)
            add(*base, causa, estado, fila, cid not in por_colab and estado == 1, ch.criado_em, evento)
            if csf is True and estado == 5:
                add(*base, 27, 11, fila, desde=ch.criado_em, evento=evento)

        local[:] = [20, 0]
        for pk in recorte(rec._chamados_de_turno_vivos()).values_list("pk", flat=True).iterator(chunk_size=LOTE):
            local[1] = pk
            ch = chamados_por_pk[pk]
            cid = ch.colaborador_id
            add(1, pk, cid, dias_chamados[pk], 2)
            achado = rec._absolvido_pela_celula(ch)
            if achado is None:
                continue
            dia, cel = achado
            fila, evento = fila_de(cid, cel.pk)
            estado = estado_do_chamado(ch, resposta=True)
            add(1, pk, cid, dia, 20, estado, fila, cel.pk not in por_celula, ch.criado_em, evento)

        local[:] = [22, 0]
        candidatos = rejuncao.qs_candidatos(OuterRef("colaborador_id")).filter(pk=OuterRef("pk"))
        com_rejuncao = set()
        for pk, cid in recorte(ChamadoColaborador.objects.filter(Exists(candidatos))).values_list("pk", "colaborador_id"):
            add(1, pk, cid, dias_chamados[pk], 7)
            com_rejuncao.add(cid)
        for cid in sorted(com_rejuncao):
            local[1] = cid
            for ch, cel in rejuncao._candidatos(colabs[cid]):
                fila, evento = fila_de(cid)
                add(1, ch.pk, cid, cel.data, 22, 8, fila, cid not in por_colab,
                    chamados_por_pk[ch.pk].criado_em, evento)

    if PARTE in (0, 2):
        local[:] = [21, 0]
        cid_externo = OuterRef("disputa__colaborador_id")
        candidatas = rec.qs_perguntas_absolviveis(cid_externo).filter(pk=OuterRef("pk"))
        perguntas = recorte(PerguntaDisputa.objects.filter(Exists(candidatas)), "disputa__colaborador_id").order_by("pk")
        perguntas = list(perguntas.select_related("disputa", "celula", "chamado_destino")
                         .prefetch_related("decisoes").iterator(chunk_size=LOTE))
        memo_veto = {}
        for lote in blocos(perguntas):
            lote = list(um_colaborador_por_identidade(lote, colabs))
            por_dono = defaultdict(list)
            for p in lote:
                por_dono[p.disputa.colaborador_id].append(p)
            with tranca_da_consulta(lote):
                aprovadas = {}
                for cid, do_colab in por_dono.items():
                    local[1] = cid
                    aprovadas.update((p.pk, p) for p in rec.perguntas_absolvidas_pela_celula(
                        colabs[cid], perguntas=do_colab, estrito=True
                    ))
                dias_por_pk = {p.pk: dias for p, dias in dias_das_perguntas(aprovadas.values())}
                for p in lote:
                    local[1] = p.pk
                    cid = p.disputa.colaborador_id
                    dia = _dia_de_turno_da_pergunta(p)
                    add(2, p.pk, cid, dia, 3)
                    fila, evento = fila_de(cid)
                    if p.pk in aprovadas:
                        veto = veto_de_competencia(colabs[cid].empresa_id, dias_por_pk[p.pk], memo_veto)
                        estado = 10 if veto is None else 3 if veto else 1
                        add(2, p.pk, cid, dia, 21, estado, fila,
                            cid not in por_colab, p.disputa.aberta_em, evento)
                    elif pergunta_respondida(DecisaoPergunta.composta(p)) and pergunta_viva(p):
                        add(2, p.pk, cid, dia, 21, 4, fila,
                            desde=p.disputa.aberta_em, evento=evento)

        local[:] = [23, 0]
        orfas = list(recorte(rec._orfas_abertas(), "disputa__colaborador_id").iterator(chunk_size=LOTE))
        for lote in blocos(orfas):
            lote = list(um_colaborador_por_identidade(lote, colabs))
            with tranca_da_consulta(lote):
                for p in lote:
                    local[1] = p.pk
                    cid = p.disputa.colaborador_id
                    dia = _dia_de_turno_da_pergunta(p)
                    add(2, p.pk, cid, dia, 4)
                    fila, evento = fila_de(cid)
                    v = rec.veredito_orfa(p, agora=agora)
                    if v == rec.ENCERRA:
                        add(2, p.pk, cid, dia, 23, 1, fila,
                            cid not in por_colab, p.disputa.aberta_em, evento)
                    elif v == rec.TETO:
                        add(2, p.pk, cid, dia, 23, 7, fila,
                            desde=p.disputa.aberta_em, evento=evento)
                    elif pergunta_respondida(DecisaoPergunta.composta(p)):
                        add(2, p.pk, cid, dia, 23, 4, fila,
                            desde=p.disputa.aberta_em, evento=evento)

        local[:] = [26, 0]
        reataveis = rec.perguntas_orfas_reatavies(cid_externo).filter(pk=OuterRef("pk"))
        universo = recorte(PerguntaDisputa.objects.filter(Exists(reataveis)), "disputa__colaborador_id")
        for p in universo.select_related("disputa", "celula", "chamado_destino").iterator(chunk_size=LOTE):
            local[1] = p.pk
            p.disputa.colaborador = colabs[p.disputa.colaborador_id]
            add(2, p.pk, p.disputa.colaborador_id, _dia_de_turno_da_pergunta(p), 26,
                desde=p.disputa.aberta_em)

    if PARTE in (0, 3):
        local[:] = [24, 0]
        perguntas_beco = PerguntaDisputa.objects.select_related("chamado_destino", "celula").prefetch_related("decisoes")
        abertas = recorte(DisputaSupervisao.objects.filter(fechada_em__isnull=True)).select_related(
            "chamado__celula"
        ).prefetch_related(Prefetch("perguntas", queryset=perguntas_beco)).order_by("pk")
        for lote in blocos(list(abertas.iterator(chunk_size=LOTE))):
            dias_pais = dias_do_fato(d.chamado for d in lote if d.chamado_id)
            ps = []
            for d in um_colaborador_por_identidade(lote, colabs, disputas=True):
                for p in d.perguntas.all():
                    p.disputa = d
                    ps.append(p)
            with tranca_da_consulta(ps):
                for d in lote:
                    local[1] = d.pk
                    dia = dias_pais.get(d.chamado_id)
                    add(3, d.pk, d.colaborador_id, dia, 5)
                    classe = becos.classificar(d)
                    if classe in (becos.FECHAVEL, becos.BARRADA):
                        fecha = classe == becos.FECHAVEL
                        add(3, d.pk, d.colaborador_id, dia, 24, 1 if fecha else 4,
                            alarme=fecha, desde=d.aberta_em)

        local[:] = [25, 0]
        for causa, pk, cid, dia, criado in fila_lida:
            add(4, pk, cid, dia, causa, 9 if causa == 25 else 0,
                3 if causa == 25 else 1, causa == 25, desde=criado)

    return linhas, empresas, hoje


def imprimir(linhas, empresas, hoje):
    agregados = defaultdict(list)
    uniao_vigia = set()
    unioes = defaultdict(set)
    candidatos = {}
    sem_pendente = {}
    sem_evento = {}
    retidos = set()
    idades = defaultdict(set)
    for l in linhas:
        chave = l.tipo, l.pk
        agregados[l.empresa, l.comp, l.causa, l.estado, l.fila, l.alarme].append(l)
        if l.causa >= 11:
            dia = l.dia.year * 10000 + l.dia.month * 100 + l.dia.day if l.dia else 0
            print(1, l.causa, l.estado, l.fila, l.alarme, l.tipo, l.pk, l.colab, l.empresa,
                  l.comp, dia, -1, l.dias, faixa(l.dias), l.evento, l.espera, faixa(l.espera))
            idades[l.causa, l.estado, l.fila, faixa(l.dias), faixa(l.espera)].add(chave)
        if l.alarme:
            vigia = 2 if l.causa == 23 else 3 if l.causa == 24 else 1
            unioes[vigia].add(chave)
            uniao_vigia.add(chave)
        if l.estado in (2, 3, 4, 5, 6, 7, 10):
            retidos.add(chave)
        if l.tipo == 1 and l.causa in (11, 12, 13, 14, 15, 20) and l.estado == 1:
            candidatos.setdefault(l.pk, l)
            if l.fila in (0, 3, 4):
                sem_pendente.setdefault(l.pk, l)
            if l.fila == 0:
                sem_evento.setdefault(l.pk, l)

    def totais(rows):
        return (len({l.colab for l in rows if l.colab}),
                len({(l.colab, l.dia) for l in rows if l.colab and l.dia}), len(rows))

    por_causa = defaultdict(list)
    for chave, rows in sorted(agregados.items()):
        print(2, *chave, *totais(rows))
        por_causa[chave[2:]].extend(rows)
    for chave, rows in sorted(por_causa.items()):
        print(3, *chave, *totais(rows))

    for chave, objetos in sorted(idades.items()):
        print(7, *chave, len(objetos))

    for vigia in (1, 2, 3, 0):
        for tipo, pk in sorted(uniao_vigia if vigia == 0 else unioes[vigia]):
            print(4, vigia, tipo, pk)

    for sinal, grupo in ((1, candidatos), (2, sem_pendente), (3, sem_evento)):
        grupos = defaultdict(list)
        for l in grupo.values():
            grupos[l.empresa, l.comp].append(l)
            print(5, sinal, l.pk)
        for eid, empresa in sorted(empresas.items()):
            for _, fim in (janela_atual(hoje, empresa), janela_anterior(hoje, empresa)):
                grupos.setdefault((eid, competencia(fim)), [])
        for (eid, comp), rows in sorted(grupos.items()):
            print(6, sinal, eid, comp, *totais(rows))
        print(6, sinal, -1, -1, *totais(grupo.values()))

    print("FIM OK", PARTE, EMPRESA, len(linhas), len(unioes[1]), len(unioes[2]), len(unioes[3]),
          len(uniao_vigia), *totais(candidatos.values()), *totais(sem_pendente.values()), *totais(sem_evento.values()), len(retidos))


def executar():
    if PARTE not in (0, 1, 2, 3) or EMPRESA < 0:
        raise Falha(5)
    connection.set_autocommit(False)
    try:
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        agora = timezone.now()
        with patch.object(timezone, "now", lambda: agora), patch.object(logging.Logger, "handle", log_da_sonda):
            with connection.execute_wrapper(sql_de_leitura):
                colab_sistema = get_user_model().objects.values_list("pk", flat=True).get(username="sistema")
                with tranca_em_lote(sistema_pk=colab_sistema):
                    resultado = medir(agora)
        connection.commit() [nao verificado]
    finally:
        connection.close()
    imprimir(*resultado)


signal.signal(signal.SIGALRM, prazo)
signal.setitimer(signal.ITIMER_REAL, 55)
try:
    executar()
except Falha as falha:
    print(0, falha.args[0], *local, file=sys.stderr)
    raise SystemExit(1) from None
except Exception as falha:
    tb = falha.__traceback__
    while tb.tb_next is not None:
        tb = tb.tb_next
    print(0, 4, *local, tb.tb_lineno, file=sys.stderr)
    raise SystemExit(1) from None
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
```

**Resultado de hoje.** Os 112 são o registro de 27/11. O recorte raspado de 24/12 registra o pedido de medição. Quantidade atual, idade da pendência e causa de cada PK em produção estão **[nao verificado]**. Entrego o conteúdo de `r.md` nesta resposta. Conferi as 409 linhas da sonda com `ast.parse` em memória, sem rodar ou simular a sonda e sem criar arquivo. [app/docs/BACKLOG.md:943] [x_1_linhas.md:1]

### Funções chamadas e leitura da saída

| Causa | O que a sonda lê |
|---|---|
| `11–15` | `_veredito_premissa` recolhe o fato e chama o catálogo. `fato_da_classe` identifica, na ordem, turno aberto, âncora ausente, filhos vivos, par íntegro e vínculo divergente. `consultar_csf_da_premissa_morta`, `retencao_da_retratacao` e `reconciliaria` aplicam as leituras usadas pelo vigia. `janelas_de_regeneracao` alimenta a consulta de CSF e `perguntas_que_seguram_csf` identifica respostas sem veredito. [app/chamados/reconciliador.py:246] [app/chamados/reconciliador.py:442] [app/chamados/reconciliador.py:1926] [app/chamados/models.py:712] [app/ponto/supra_juiz.py:784] [app/chamados/management/commands/reconciliar_chamados.py:69] |
| `20` | `_chamados_de_turno_vivos` e `_absolvido_pela_celula` dão os PKs por trás de `absolvidos_sem_evento`. O alarme usa ausência de pendente **da célula**. A fila de outro dia do mesmo colaborador aparece à parte, pois o consumidor também percorre seus chamados. A sonda consulta ainda as guardas lidas pelo escritor. [app/chamados/reconciliador.py:1297] [app/chamados/reconciliador.py:1534] [app/chamados/reconciliador.py:1604] [app/chamados/reconciliador.py:1786] |
| `21` | `qs_perguntas_absolviveis` seleciona e `perguntas_absolvidas_pela_celula` julga com `estrito=True`. `dias_das_perguntas` e `veto_de_competencia` leem o veto direto da pergunta candidata. `DecisaoPergunta.composta`, `pergunta_respondida` e `pergunta_viva` identificam a resposta preservada pelo C6. [app/chamados/reconciliador.py:798] [app/chamados/reconciliador.py:829] [app/chamados/services/fio.py:1724] [app/chamados/services/fio.py:1755] [app/chamados/services/fio.py:1889] [app/chamados/juizes.py:1595] |
| `22`, `26` | `qs_candidatos` e `_candidatos` devolvem o universo da rejunção e os pares que `pendentes` conta. A rejunção liga uma FK. `p

[truncado em 20000 de 30906 caracteres]

## 24/12 01:00 · sessao aba4fa110181 · ESCRITOR-UNICO-DE-CHAMADO · censo · origem=Code

RESUMO: achado | proximo: medir o estoque com a sonda de leitura | onde: app/ponto/services/lastro.py:100

O anexo registra seis chamados de cinco colaboradores na amostra de 24/11. O total atual da frota, a causa atual de cada um dos seis e o tempo de execução em produção ficam [nao verificado]. O bloco é o conteúdo de `r.md`, entregue aqui em respeito à regra de só leitura. `ast.parse` aceitou o bloco em memória.

```python
from collections import defaultdict
from functools import cache
from types import SimpleNamespace

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.furo_modulos import FURO_MODULES
from chamados.catalogo.motor import COBRANCA
from chamados.juizes import (
    alimentar_fila, dias_do_fato, fio_vivo, q_respondida_com_texto, tranca_em_lote,
)
from chamados.models import ChamadoColaborador, PerguntaDisputa
from chamados.reconciliador import eventos_pendentes, retencao_da_retratacao
from chamados.services.carga_pergunta_viva import carga_da_vida
from chamados.services.painel import qs_na_fila
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa, tarefa_do_dia
from chamados.services.verbos import VERBOS_DO_ADMIN
from colaboradores.models import Empresa
from escala.alimentacao import celulas_do_periodo
from escala.services.regeneracao import cobranca_orfa, janelas_de_regeneracao
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.janelas import janela_anterior, janela_atual
from ponto.services.lastro import _marcos_cobrados, marcos_acesos, marcos_inexistentes
from ponto.supra_juiz import _carregar_conversas_csf, pode_executar_csf
from ponto.turnos import CargaDaJanela


SEIS = (40589, 40588, 37336, 36687, 35243, 34070)
ESTADO = {v: n for n, (v, _) in enumerate(ChamadoColaborador.STATUS_CHOICES, 1)}
IMPEDIMENTOS = {
    'CSF_SEM_LAVRA_DO_CARTORIO': 1,
    'CSF_LAVRA_SEM_CODIGO': 2,
    'CSF_MARCO_PENDENTE': 4,
    'CSF_AGUARDA_RELOGIO': 8,
    'CSF_DIA_NAO_ENCERRADO': 16,
    'COBRANCA_ORFA_REGENERACAO': 32,
    'CSF_COM_CONVERSA_PRESERVADO': 64,
}


def medidas(linhas, dias):
    return (len({ch.colaborador_id for ch in linhas}),
            len({(ch.colaborador_id, dias[ch.pk]) for ch in linhas if dias[ch.pk] is not None}),
            len(linhas))

def fios_da_marca(casos, marca, agora):
    por_mes = defaultdict(list)
    perguntas_da_marca = (PerguntaDisputa.objects
                          .filter(q_respondida_com_texto(), chamado_destino_id__in=casos.keys() & marca)
                          .select_related('disputa__colaborador__empresa', 'celula', 'chamado_destino')
                          .prefetch_related('decisoes').order_by('pk'))
    for p in perguntas_da_marca:
        dia = p.data_evento
        por_mes[(dia.year, dia.month) if dia else (0, 0)].append(p)
    vivos = set()
    for (ano, _), perguntas in por_mes.items():
        corte = {'agora': agora}
        if ano:
            colabs = {p.disputa.colaborador_id: p.disputa.colaborador for p in perguntas}
            datas = [p.data_evento for p in perguntas]
            lote = carga_da_tarefa(colabs.values(), min(datas), max(datas), agora)
            corte['carga'] = carga_da_vida(lote, perguntas)
        for p in perguntas:
            pk = p.chamado_destino_id
            if pk not in vivos and fio_vivo((p,), **corte):
                vivos.add(pk)
    return vivos


def contar(agora):
    hoje = timezone.localtime(agora).date()
    estados = ChamadoColaborador.objects.filter(pk__in=SEIS).values_list('pk', 'status_local')
    seis = {pk: ESTADO[status] for pk, status in estados}
    base = ChamadoColaborador.objects.filter(modulo_origem__in=FURO_MODULES)
    abertos = list(base.filter(status_local__in=COBRANCA)
                   .select_related('colaborador__empresa', 'celula', 'justificativa_relacionada')
                   .order_by('pk'))
    dias = dias_do_fato(abertos)
    fila = set(qs_na_fila(_base=base, agora=agora).values_list('pk', flat=True))
    janelas_atuais, por_comp, chaves = {}, defaultdict(list), {}
    referencias = []
    por_mes_civil = defaultdict(set)
    for empresa in Empresa.objects.only('dia_inicio_competencia'):
        janelas_atuais[empresa.pk] = janela_atual(hoje, empresa)
        for ref, (_, fim) in enumerate(
                (janelas_atuais[empresa.pk], janela_anterior(hoje, empresa)), 1):
            chave = (empresa.pk, fim.year, fim.month)
            por_comp[chave] = []
            referencias.append((*chave, ref))

    for ch in abertos:
        dia, empresa = dias[ch.pk], ch.colaborador.empresa
        if dia is None:
            chave = (empresa.pk, 0, 0)
        else:
            _, fim = janela_atual(dia, empresa)
            chave = (empresa.pk, fim.year, fim.month)
            por_mes_civil[(dia.year, dia.month)].add((ch.colaborador_id, dia))
        por_comp[chave].append(ch)
        chaves[ch.pk] = chave

    celulas = {}
    for pares in por_mes_civil.values():
        datas = [d for _, d in pares]
        lote = celulas_do_periodo({cid for cid, _ in pares}, min(datas), max(datas))
        celulas.update((par, cel) for par, cel in lote.items() if par in pares)

    grupos = defaultdict(list)
    casos, extincao, marca = {}, {}, set()
    for ch in abertos:
        dia = dias[ch.pk]
        cel = celulas.get((ch.colaborador_id, dia))
        contexto = ch.contexto_json or {}
        if contexto.get('orfa_regeneracao'):
            marca.add(ch.pk)
        if dia is None:
            extincao[ch.pk] = -3
        elif cel is None:
            extincao[ch.pk] = -2
        elif marcos_inexistentes(ch, cel):
            extincao[ch.pk] = 2
        elif any(marcos_inexistentes(SimpleNamespace(contexto_json={'marcos_faltantes': [mk]}), cel)
                 for mk in (contexto.get('marcos_faltantes') or ())):
            extincao[ch.pk] = 1
        elif not (cel.ata or {}).get('lampadas') or not any(
                tipo for _, tipo in _marcos_cobrados(contexto)):
            extincao[ch.pk] = -1
        else:
            extincao[ch.pk] = 0
        if extincao[ch.pk] > 0:
            casos[ch.pk] = (ch, cel)
            grupos[chaves[ch.pk]].append(ch)

    triplas = {(e, m, a) for (e, a, m) in grupos}
    exportacoes = defaultdict(list)
    if triplas:
        registros = list(ExportacaoDominio.objects.filter(
            empresa_id__in={e for e, _, _ in triplas},
            mes__in={m for _, m, _ in triplas}, ano__in={a for _, _, a in triplas}
        ).only('empresa_id', 'mes', 'ano', 'gerado_em', 'invalidada_em'))
        for reg in anotar_vigencia(registros, acervo_completo=True):
            exportacoes[reg.empresa_id, reg.mes, reg.ano].append(reg)
    entregues = {k: competencia_entregue(*k, exportacoes=exportacoes[k]) for k in triplas}

    @cache
    def janelas(cid):
        return janelas_de_regeneracao(cid)

    def janelas_se_precisar(cid):
        yield from janelas(cid)

    sistema_pk = get_user_model().objects.values_list('pk', flat=True).get(username='sistema')
    admin_painel, admin_tarefa = set(), {}
    detalhe = {}
    eventos = set(eventos_pendentes().filter(colaborador_id__in={
        ch.colaborador_id for ch, _ in casos.values()
    }).values_list('colaborador_id', 'data'))
    colabs_com_evento = {cid for cid, _ in eventos}
    with tranca_em_lote(sistema_pk=sistema_pk):
        if casos:
            portas = alimentar_fila({cel.pk for _, cel in casos.values()}, agora=agora,
                                    colab_ids={ch.colaborador_id for ch, _ in casos.values()})
            admin_painel = {pk for pk in casos if pk in portas['fila_ids']
                            and portas['verbo'].get(pk) in VERBOS_DO_ADMIN}
        conversas = _carregar_conversas_csf(tuple(casos), agora=agora) if casos else {}
        fio_da_marca = fios_da_marca(casos, marca, agora) if casos.keys() & marca else set()

        for (emp, ano, mes), linhas in sorted(grupos.items()):
            colabs = {ch.colaborador_id: ch.colaborador for ch in linhas}
            datas = [dias[ch.pk] for ch in linhas]
            ini, fim = min(datas), max(datas)
            entregue = entregues[emp, mes, ano]

            @cache
            def carga_turno():
                return CargaDaJanela(colabs.values(), ini, fim)

            @cache
            def encerramento(cid):
                return carga_turno().dias_encerrados(colabs[cid], agora, motivos=True)

            atual_ini, atual_fim = janelas_atuais[emp]
            carga_admin = (carga_da_tarefa(colabs.values(), ini, fim, agora)
                           if atual_ini <= ini <= fim <= atual_fim else None)

            for ch in linhas:
                _, cel = casos[ch.pk]
                acesos = marcos_acesos(ch, cel)
                bloqueios = pode_executar_csf(
                    ch, cel, agora=agora, quando_aplicavel=True, motivos=True,
                    janelas_regen=lambda: janelas(ch.colaborador_id),
                    motivo_dia_encerrado=lambda dia: encerramento(ch.colaborador_id)[dia],
                )
                mascara = -1 if bloqueios is None else sum(IMPEDIMENTOS[b] for b in bloqueios)
                resposta = bool(conversas[ch.pk])
                k6_sem_par = entregue and bool((cel.ata or {}).get('batida_sem_par'))
                orfa = bool(cobranca_orfa(
                    janelas_se_precisar(ch.colaborador_id), ch,
                    regenerada_em=cel.regenerada_em, editada_em=cel.editada_em,
                ))
                gate = -1
                retencao = (retencao_da_retratacao(ch, via_reconciliar=True, agora=agora)
                            if bloqueios == [] else None)
                tentar_gate = (bloqueios == [] and retencao is None) or (
                    bloqueios is None and ((ch.pk in fila and acesos is True) or extincao[ch.pk] == 2)
                )
                if not resposta and tentar_gate:
                    gate = int(ch.reconciliaria(agora=agora))

                if bloqueios is None and ch.pk in fila and acesos is True and gate == 1:
                    causa = 1
                elif k6_sem_par:
                    causa = 3
                elif (retencao and retencao[0] == 'irma_orfa') or (
                        resposta and (bloqueios is None or 'CSF_COM_CONVERSA_PRESERVADO' in bloqueios)):
                    causa = 4
                elif bloqueios is None and acesos is not True and extincao[ch.pk] == 1:
                    causa = 2
                else:
                    causa = 5
                detalhe[ch.pk] = (
                    causa, -1 if acesos is None else int(acesos), mascara, int(entregue),
                    int(resposta), int(ch.pk in fila), gate, int(orfa), int(ch.pk in marca), int(k6_sem_par),
                    int(ch.pk in fio_da_marca), int(ch.colaborador_id in colabs_com_evento),
                    int((ch.colaborador_id, cel.data) in eventos),
                )

                if carga_admin is not None:
                    tarefa = tarefa_do_dia(ch.colaborador, dias[ch.pk], agora, carga=carga_admin)
                    porta = porta_da_tarefa(tarefa)
                    admin_publicado = bool(porta and porta['rota'] and porta['fio'] == 'admin')
                    admin_tarefa[ch.pk] = -1 if not admin_publicado and tarefa['nao_sei'] else int(admin_publicado)

    for ref in sorted(referencias):
        print(14, *ref)

    globais = None
    for chave, universo in [((0, 0, 0), abertos), *sorted(por_comp.items())]:
        recorte = [ch for ch in universo if ch.pk in casos]
        admin = [ch for ch in recorte if ch.pk in admin_painel or admin_tarefa.get(ch.pk) == 1]
        admin_ids = {ch.pk for ch in admin}
        causas = {n: [] for n in range(1, 6)}
        for ch in recorte:
            causas[detalhe[ch.pk][0]].append(ch)
        if sum(map(len, causas.values())) != len(recorte):
            raise RuntimeError('10')

        print(10, *chave, 0, *medidas(universo, dias))
        print(10, *chave, 1, *medidas(recorte, dias))
        print(10, *chave, 2, *medidas([ch for ch in recorte if extincao[ch.pk] == 2], dias))
        print(10, *chave, 3, *medidas([ch for ch in universo if extincao[ch.pk] == -3], dias))
        print(10, *chave, 4, *medidas([ch for ch in universo if extincao[ch.pk] == -2], dias))
        print(10, *chave, 5, *medidas([ch for ch in universo if ch.pk in marca], dias))
        print(10, *chave, 6, *medidas(admin, dias))
        print(10, *chave, 7, *medidas([ch for ch in recorte if detalhe[ch.pk][3]], dias))
        print(10, *chave, 8, *medidas([ch for ch in recorte if detalhe[ch.pk][7]], dias))
        print(10, *chave, 9, *medidas([ch for ch in universo if extincao[ch.pk] == -1], dias))
        print(10, *chave, 10, *medidas([ch for ch in recorte if detalhe[ch.pk][10]], dias))
        print(10, *chave, 11, *medidas([ch for ch in recorte if detalhe[ch.pk][2] == 0], dias))
        print(10, *chave, 12, *medidas([ch for ch in recorte
                                      if ch.pk not in admin_ids and admin_tarefa.get(ch.pk, -1) == -1], dias))
        for n, linhas in causas.items():
            print(11, *chave, n, *medidas(linhas, dias))
        if chave == (0, 0, 0):
            globais = (*medidas(universo, dias), *medidas(recorte, dias), len(admin),
                       *(len(causas[n]) for n in range(1, 6)))

    for pk, (ch, cel) in casos.items():
        print(12, pk, ch.colaborador_id, cel.pk, *chaves[pk], extincao[pk], *detalhe[pk],
              int(pk in admin_painel), admin_tarefa.get(pk, -1))
    for pk in SEIS:
        print(13, pk, seis.get(pk, 0), int(pk in extincao), extincao.get(pk, -4),
              detalhe[pk][0] if pk in detalhe else 0, int(pk in admin_painel), admin_tarefa.get(pk, -1))
    abertos_dos_seis = sum(seis.get(pk) in {ESTADO[v] for v in COBRANCA} for pk in SEIS)
    return (*globais, abertos_dos_seis)


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY')
    totais = contar(timezone.now())
print('FIM OK', *totais)
```

O bloco acima usa o shell Django e a conexão que `bin/sonda_leitura.sh` já prepara, como no `x_2`. A transação acrescenta `REPEATABLE READ` ao modo somente leitura para manter a mesma fotografia nas consultas sucessivas. A validação de sintaxe foi feita em memória. Execução em produção [nao verificado]. [bin/sonda_leitura.sh:235] [bin/sonda_leitura.sh:239]

### Como ler a saída

- **`10 empresa ano mês rubrica colabs dias-colab linhas`**. Rubricas `0` universo de abertos de furo antes do filtro, `1` algum marco extinto, `2` todos extintos pelo juiz original, `3` sem dia, `4` sem célula, `5` marca `orfa_regeneracao` ainda gravada, `6` porta de admin confirmada pelas leituras feitas, `7` competência entregue no recorte, `8` órfã pelo juiz da regeneração no recorte, `9` sem lâmpadas ou sem marco tipado demonstrável, `10` fio respondido e vivo sob a marca do E2, `11` CSF sem impedimentos declarados e `12` sem porta de admin confirmada e com a tarefa indisponível ou indeterminada. `0 0 0` na chave é a frota. `14 empresa ano mês referência` marca a competência corrente (`1`) e a anterior (`2`). [app/chamados/catalogo/motor.py:29] [app/ponto/janelas.py:72] [app/ponto/janelas.py:78] [app/ponto/services/lastro.py:100] [app/escala/services/regeneracao.py:141] [app/ponto/management/commands/reconciliar_grade.py:444] [app/chamados/services/tarefa_do_dia.py:1213]
- **`11 empresa ano mês causa colabs dias-colab linhas`**. Os cinco totais de **linhas** somam a rubrica `1`. Um colaborador ou dia-colab com mais de um chamado pode aparecer em mais de uma causa. `FIM OK` traz as três medidas do universo, as três do recorte, as linhas com porta confirmada, as linhas das causas `1` a `5` e quantos dos seis seguem em estado de cobrança. [app/chamados/catalogo/motor.py:29] [app/ponto/services/lastro.py:100]
- **`12`** detalha cada chamado do recorte na ordem `chamado colaborador célula empresa ano mês extinção causa acesos CSF entregue resposta_sem_veredito na_fila gate órfã marca K6_sem_par fio_da_marca evento_do_colab evento_do_dia admin_painel admin_tarefa`. Extinção `2` é o `True` do juiz para o chamado inteiro e `1` é pelo menos um marco extinto sem esse `True` global. `acesos` usa `-1` para `None`. CSF usa `-1` para inaplicável, `0` para sem impedimentos e soma dos valores no bloco para os impedimentos presentes. `gate` e `admin_tarefa` usam `-1` quando a leitura correspondente ficou sem resposta. [app/ponto/services/lastro.py:100] [app/ponto/services/lastro.py:180] [app/ponto/supra_juiz.py:678] [app/ponto/supra_juiz.py:807] [app/chamados/models.py:712] [app/chamados/services/tarefa_do_dia.py:1213]
- **`13 chamado estado no_universo extinção causa admin_painel admin_tarefa`** sempre traz os seis PKs. Estado `0` é PK ausente, `1` aberto, `2` em análise, `3` resolvido, `4` fechado, `5` cancelado, `6` registrado e `7` superado. Extinção `-4` é fora do universo, `-3` sem dia, `-2` sem célula, `-1` sem base para o teste e `0` sem extinção demonstrada. Causa `0` é fora do recorte. O estado atual de cada PK fica [nao verificado]. [app/chamados/models.py:41] [app/docs/BACKLOG.md:854] [app/docs/BACKLOG.md:855] [nao verificado]

### Causas e funções reais

| Causa | O que a leitura demonstra |
|---|---|
| **1 — Fecharia pelo lastro comum** | `qs_na_fila`, `marcos_acesos`, `pode_executar_csf`, `_carregar_conversas_csf` e `reconciliaria()` dão os resultados necessários ao fecho comum sobre a célula gravada. `eventos_pendentes()` mostra se há evento habilitado para o colaborador ou o dia nessa fotografia. A execução efetiva do consumidor fica [nao verificado]. [app/ponto/services/lastro.py:482] [app/ponto/services/lastro.py:489] [app/ponto/services/lastro.py:499] [app/chamados/models.py:712] [app/chamados/reconciliador.py:1579] [app/chamados/reconciliador.py:1802] |
| **2 — `marcos_acesos` diferente de `True`** | Há pelo menos um extinto, o juiz do chamado inteiro ficou sem confirmar que todos sumiram, o CSF é inaplicável e o lastro comum para no primeiro teste. O resultado se refere a esse caminho. [app/ponto/services/lastro.py:100] [app/ponto/services/lastro.py:180] [app/ponto/services/lastro.py:489] | [nao verificado]
| **3 — Competência entregue** | `anotar_vigencia` e `competencia_entregue` confirmam a entrega. A ata gravada também traz `batida_sem_par`, entrada do veto explícito do cartório. A rubrica `7` conta a entrega separadamente, inclusive quando o veto específico ficou [nao verificado]. A cerca do CSF julga a competência da pergunta que o ato chegaria a escrever. [app/folha/models.py:233] [app/folha/export.py:670] [app/ponto/services/cartorio.py:1674] [app/chamados/services/fio.py:1737] |
| **4 — Resposta do colaborador preservada** | `_carregar_conversas_csf` usa o juiz `sem_veredito_entre` nas perguntas de origem e destino. No CSF liberado, `retencao_da_retratacao` também lê a retenção por irmã respondida sem consumo. O fio da re-lavra do E2 tem universo próprio, lido por `q_respondida_com_texto` e `fio_vivo` sobre o destino, com `carga_da_vida`. [app/ponto/supra_juiz.py:735] [app/ponto/supra_juiz.py:753] [app/chamados/models.py:2102] [app/chamados/reconciliador.py:442] [app/ponto/management/commands/reconciliar_grade.py:455] [app/chamados/juizes.py:1707] [app/chamados/juizes.py:1777] [app/chamados/services/carga_pergunta_viva.py:67] |
| **5 — Outra guarda ou caminho sem conclusão pela fotografia** | A linha `12` conserva o impedimento do CSF e o resultado do gate quando consultado. Com todos os marcos extintos e `gate=1`, o gate aceitou o chamado na ata gravada. A entrada efetiva no ramo do cartório depende da ata e da classificação da própria passada. CSF sem impedimentos também é uma permissão do juiz, anterior à baixa das perguntas e à cerca do ato. [app/ponto/supra_juiz.p

[truncado em 20000 de 24066 caracteres]

## 24/12 00:58 · sessao 8a23ff390b36 · QUARENTENA-DO-COLAB · censo · origem=Code

RESUMO: achado | proximo: rodar a sonda de leitura em producao | onde: app/chamados/services/painel.py:328

Na cópia, o juiz aceita o silêncio vencido. A lista padrão exclui o chamado quando a partição lhe dá `HISTORICO`, e a janela do colaborador exige `silenciado_ate` nulo. O anexo registra 12 vencidos omitidos da lista e 34 ainda silenciados exibidos em 28/10. Os totais de hoje, depois da K1, são [nao verificado]. [app/chamados/services/painel.py:188] [app/chamados/services/painel.py:328] [app/chamados/services/verbos.py:47] [app/chamados/services/janela_colab.py:69] [x_1_linhas.md:1, anexo]

```python
from bisect import bisect_left
from collections import defaultdict
import signal
import sys
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from chamados import juizes
from chamados.catalogo.motor import COBRANCA
from chamados.models import ChamadoColaborador
from chamados.services import silencio_ausencia
from chamados.services.cobranca_folha import dia_do_chamado, muda_a_folha
from chamados.services.janela_colab import chamados_visiveis_colab
from chamados.services.painel import qs_na_fila, qs_vivos
from chamados.services.verbos import FORA_DA_LISTA_PADRAO, particionar_verbos
from colaboradores.models import Empresa
from colaboradores.services.desligamento import esta_desligado
from folha.services.competencia_paga import competencias_ja_pagas
from ponto import janelas, supra_juiz, turnos
from ponto.models import Ausencia


def cartoes(colaborador, pks, hoje, *, sem_silencio=False):
    gerente = ChamadoColaborador.objects
    recorte = gerente.filter(pk__in=pks)

    def filtrar(*args, **kw):
        if kw.get("colaborador") != colaborador or kw.get("silenciado_ate__isnull") is not True:
            raise RuntimeError(90)
        if sem_silencio:
            del kw["silenciado_ate__isnull"]
        return recorte.filter(*args, **kw)

    with patch.object(gerente, "filter", new=filtrar):
        ids = chamados_visiveis_colab(colaborador, hoje=hoje)
        return set(ids.values_list("pk", flat=True))


def ausencia_reconciliavel(chamados, dias, agora):
    por_colab = defaultdict(set)
    modulos = silencio_ausencia.universo()
    for ch in chamados:
        if dias[ch.pk] is not None and ch.modulo_origem in modulos:
            por_colab[ch.colaborador_id].add(dias[ch.pk])
    if not por_colab:
        return set()

    ini = min(min(ds) for ds in por_colab.values())
    fim = max(max(ds) for ds in por_colab.values())
    linhas = turnos._pelo_efeito(
        Ausencia.objects.filter(colaborador_id__in=por_colab), "cobranca"
    ).filter(turnos._q_cobertura(ini, fim)).order_by("colaborador_id", "data", "pk")
    por_ausencia = defaultdict(list)
    for ausencia in linhas:
        por_ausencia[ausencia.colaborador_id].append(ausencia)
    cobertura = {
        cid: turnos._cobertura_pura(por_ausencia[cid], min(ds), max(ds))
        for cid, ds in por_colab.items()
    }
    candidatos = {}
    for ch in chamados:
        if ch.modulo_origem in modulos:
            a = cobertura.get(ch.colaborador_id, {}).get(dias[ch.pk])
            if a is not None:
                candidatos[ch.pk] = a

    conversas = supra_juiz._carregar_conversas_csf(
        [pk for pk, a in candidatos.items() if a.status == "aprovada"], agora=agora
    )

    def ausencia_lida(colab, dia, *, para):
        if para != "cobranca":
            raise RuntimeError(92)
        return cobertura[colab.pk].get(dia)

    def conversas_lidas(ch, *, agora):
        return [p.pk for p in conversas[ch.pk]]

    with patch.object(juizes, "dia_do_fato", new=lambda ch: dias[ch.pk]), \
         patch.object(turnos, "ausencia_cobre", new=ausencia_lida), \
         patch.object(supra_juiz, "perguntas_que_seguram_csf", new=conversas_lidas):
        return {
            ch.pk for ch in chamados if ch.pk in candidatos
            and silencio_ausencia.reconciliar_por_ausencia(ch, aplicar=False, agora=agora)
            in ("silenciou", "renovou", "fechou")
        }


def competencia(dia, empresa):
    return int(janelas.janela_atual(dia, empresa)[1].strftime("%Y%m")) if dia else 0


def tarja(_, pk, _valor):
    print(91, pk, file=sys.stderr)


def medir(agora):
    hoje = agora.date()
    empresas = Empresa.objects.only("pk", "dia_inicio_competencia").in_bulk()
    universo = ChamadoColaborador.objects.filter(
        status_local__in=COBRANCA, silenciado_ate__isnull=False
    ).order_by()
    dados = {
        ch.pk: ch for ch in universo.select_related("colaborador", "celula").only(
            "pk", "colaborador_id", "colaborador__empresa_id", "colaborador__situacao",
            "colaborador__isento_ponto", "celula_id", "celula__data", "contexto_json",
            "modulo_origem", "subcategoria", "status_local", "silenciado_ate",
            "silenciado_motivo",
        )
    }
    todos = set(dados)
    fila = set(qs_na_fila(_base=universo, agora=agora).values_list("pk", flat=True))
    mapa = particionar_verbos(qs_vivos(), agora=agora)["mapa"]
    lista = {pk for pk in todos if mapa[pk] not in FORA_DA_LISTA_PADRAO}
    vencidos = {pk for pk, ch in dados.items() if ch.silenciado_ate <= agora}
    vigentes = todos - vencidos
    vencidos_na_fila = fila & vencidos
    b = vencidos_na_fila - lista
    d = vigentes & lista

    por_colab = defaultdict(set)
    for pk in vencidos_na_fila:
        por_colab[dados[pk].colaborador_id].add(pk)
    visiveis = set()
    fora_sem_silencio = set()
    for pks in por_colab.values():
        colab = dados[min(pks)].colaborador
        vistos = cartoes(colab, pks, hoje)
        visiveis.update(vistos)
        ocultos = pks - vistos
        if ocultos:
            fora_sem_silencio.update(ocultos - cartoes(colab, ocultos, hoje, sem_silencio=True))
    c = vencidos_na_fila - visiveis
    divergentes = b | c

    with patch.object(juizes.logger, "warning", new=tarja):
        dias = juizes.dias_do_fato(dados.values())
    afetados = [dados[pk] for pk in sorted(divergentes)]
    desligados = esta_desligado(lote={ch.colaborador_id: ch.colaborador.situacao for ch in afetados})
    por_ausencia = ausencia_reconciliavel(afetados, dias, agora)

    janela_atual = janelas.janela_atual
    triplas = set()
    for ch in afetados:
        dia = dia_do_chamado(ch)
        if dia is not None:
            emp = ch.colaborador.empresa_id
            fim = janela_atual(dia, empresas[emp])[1]
            triplas.add((emp, fim.month, fim.year))
    pagas = competencias_ja_pagas(triplas, fontes=True)
    causas = defaultdict(int)
    with patch.object(janelas, "janela_atual", new=lambda dia, emp: janela_atual(dia, empresas[emp])):
        for ch in afetados:
            por_pagamento = {}
            muda_a_folha(ch, contador=por_pagamento, cache=pagas)
            causas[ch.pk] = (
                1 * bool(por_pagamento.get("exportada"))
                + 2 * bool(por_pagamento.get("paga_fora"))
                + 4 * (ch.colaborador_id in desligados)
                + 8 * ch.colaborador.isento_ponto
                + 16 * (ch.pk in por_ausencia)
                + 32 * (ch.pk in fora_sem_silencio)
                + 64 * (dias[ch.pk] is None)
                + 128 * bool(por_pagamento.get("sem_data"))
            )

    outra = {pk for pk in divergentes if causas[pk] & 31}
    incertos = {pk for pk in divergentes if causas[pk] & 192}
    saldo_b = b - outra
    saldo_c = c - outra - fora_sem_silencio
    metricas = (
        todos, vencidos, vigentes, vencidos_na_fila, b, c, b & c, d,
        b & outra, c & outra, saldo_b - incertos, saldo_b,
        saldo_c - incertos, saldo_c, divergentes & outra,
        {pk for pk in todos if dias[pk] is None},
    )

    idades = [set() for _ in range(5)]
    for pk in vencidos:
        idade = (hoje - timezone.localtime(dados[pk].silenciado_ate).date()).days
        idades[bisect_left((0, 7, 30, 90), idade)].add(pk)

    grupos = defaultdict(set)
    correntes, anteriores = {}, {}
    for emp, empresa in empresas.items():
        fim_atual = janela_atual(hoje, empresa)[1]
        fim_anterior = janelas.janela_anterior(hoje, empresa)[1]
        correntes[emp] = int(fim_atual.strftime("%Y%m"))
        anteriores[emp] = int(fim_anterior.strftime("%Y%m"))
        grupos[emp, correntes[emp]] = set()
        grupos[emp, anteriores[emp]] = set()
    for pk, ch in dados.items():
        emp = ch.colaborador.empresa_id
        grupos[emp, competencia(dias[pk], empresas[emp])].add(pk)

    def conta(pks):
        colabs = {dados[pk].colaborador_id for pk in pks}
        dias_colab = {(dados[pk].colaborador_id, dias[pk]) for pk in pks if dias[pk] is not None}
        return len(colabs), len(dias_colab), len(pks)

    def emitir(escopo, pks):
        estratos = defaultdict(set)
        for pk in pks:
            porta = 1 * (pk in b) + 2 * (pk in c) + 4 * (pk in d)
            estratos[(1 if pk in vencidos else 2), porta, causas[pk]].add(pk)
        for i, ids in enumerate(metricas):
            print(2, *escopo, i, *conta(ids & pks))
        for chave, ids in sorted(estratos.items()):
            print(3, *escopo, *chave, *conta(ids))
        for i, ids in enumerate(idades):
            for j in (1, 4, 5):
                print(4, *escopo, i, j, *conta(ids & metricas[j] & pks))

    print(1, int(agora.strftime("%Y%m%d%H%M%S")))
    emitir((0, 0, 0), todos)
    for (emp, comp), pks in sorted(grupos.items()):
        emitir((1, emp, comp), pks)
    for codigo, comps in ((2, correntes), (3, anteriores)):
        pks = set().union(*(grupos[emp, comp] for emp, comp in comps.items()))
        emitir((codigo, 0, 0), pks)
        if codigo == 2:
            possiveis = pks | metricas[15]
            print(5, *conta(metricas[10] & pks), *conta(metricas[11] & possiveis),
                  *conta(metricas[12] & pks), *conta(metricas[13] & possiveis))
    return [n for ids in metricas for n in conta(ids)]


def prazo_esgotado(_sinal, _quadro):
    raise TimeoutError(93)


tratador_anterior = signal.signal(signal.SIGALRM, prazo_esgotado)
signal.setitimer(signal.ITIMER_REAL, 55)
try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '12s'")
        agora = timezone.localtime(timezone.now())
        with patch.object(timezone, "now", return_value=agora):
            totais = medir(agora)
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, tratador_anterior)
print("FIM OK", *totais)
```

### Funções reais e alcance

- **Fila e lista.** `qs_na_fila` dá o pertencimento à fila. `particionar_verbos(qs_vivos())` lê todo o universo vivo para preservar o crédito de perguntas entre chamados. A sonda usa o mapa e `FORA_DA_LISTA_PADRAO` no universo `COBRANCA`, como faz a lista padrão antes da paginação. [app/chamados/services/painel.py:135] [app/chamados/services/painel.py:188] [app/chamados/services/painel.py:230] [app/chamados/services/painel.py:316] [app/chamados/services/painel.py:328] [app/chamados/services/verbos.py:18] [app/chamados/services/verbos.py:30] [app/chamados/services/raiox.py:65]
- **Cartões do app.** `chamados_visiveis_colab` é a leitura usada pelo GET. A sonda limita a consulta aos PKs em cobrança do colaborador e passa a data local do mesmo `agora`. Para os cartões ocultos, faz uma segunda leitura sem o predicado de silêncio para saber quais continuariam fora pela janela ou pelo módulo. Perguntas avulsas, drawer e acesso com credenciais já emitidas ficam [nao verificado]. [app/chamados/services/janela_colab.py:49] [app/chamados/services/janela_colab.py:66] [app/chamados/services/janela_colab.py:77] [app/api/views.py:994] [app/api/login_helpers.py:114]
- **Pagamento, desligamento e isenção.** `dia_do_chamado` e `muda_a_folha` leem o dia e a decisão da porta **Cobrar**. `competencias_ja_pagas` alimenta essa decisão em lote e distingue TXT vigente de marca externa. `esta_desligado` julga o mapa de situações já carregado. A isenção vem de `isento_ponto`, a mesma flag lida por `silencio_isentos.alvos`. Essas marcas explicam por que dispensar a cobrança. A ocultação efetiva em cada tela vem das leituras acima. [app/chamados/views_cobrar.py:34] [app/chamados/views_cobrar.py:96] [app/chamados/services/cobranca_folha.py:29] [app/chamados/services/cobranca_folha.py:39] [app/folha/services/competencia_paga.py:30] [app/colaboradores/services/desligamento.py:27] [app/chamados/services/silencio_isentos.py:20]
- **Ausência.** `silencio_ausencia.universo` limita os módulos. `_pelo_efeito`, `_q_cobertura` e `_cobertura_pura` carregam o mesmo resultado de `ausencia_cobre` em lote. `_carregar_conversas_csf` carrega os impedimentos ao fechamento. `reconciliar_por_ausencia(aplicar=False)` decide se suspenderia, renovaria ou fecharia. A leitura singular do veredito da célula fica restrita ao ramo aprovado que a função alcançar. [app/chamados/services/silencio_ausencia.py:22] [app/chamados/services/silencio_ausencia.py:29] [app/chamados/services/silencio_ausencia.py:52] [app/ponto/turnos.py:2604] [app/ponto/turnos.py:2631] [app/ponto/turnos.py:2898] [app/ponto/turnos.py:2906] [app/ponto/supra_juiz.py:753]
- **Competência e limites.** `dias_do_fato` dá o dia em lote. `janela_atual` e `janela_anterior` usam o corte da empresa. A competência anterior é o controle sobre os registros atuais, com o mesmo relógio. A sonda deixa de fora minutos, dinheiro errado já exportado e contraprova histórica antes da K1. Essas medidas ficam [nao verificado]. [app/chamados/juizes.py:90] [app/chamados/juizes.py:177] [app/ponto/janelas.py:72] [app/ponto/janelas.py:78] [CLAUDE.md:263]

### Leitura da saída

Cada tripla contém **colabs distintos, dias-colab distintos e linhas**, nessa ordem. O escopo `0 0 0` é o total, `1 EMP AAAAMM` é empresa e competência, `2 0 0` reúne as correntes e `3 0 0` reúne as anteriores. Competência `0` indica dia do fato desconhecido. Os totais deduplicam colabs e dias-colab em cada recorte. [app/chamados/juizes.py:177] [app/ponto/janelas.py:72] [app/ponto/janelas.py:78]

| Registro | Leitura |
|---|---|
| `2` | Métrica `0` é o universo marcado antes dos filtros. `1` e `2` são vencidos e vigentes. `3` é vencidos na fila. `4` é **(b)**, `5` é **(c)**, `6` é a interseção e `7` é **(d)**. `8`, `9` e `14` contam **(e)** em (b), em (c) e na união. `10`–`13` são os limites inferior e superior do saldo da lista e do app. `15` conta linhas sem dia do fato. [app/chamados/services/painel.py:188] [app/chamados/services/painel.py:328] [app/chamados/services/janela_colab.py:69] [app/chamados/juizes.py:177] |
| `3` | Estratos exclusivos por prazo, telas e causas. Some **linhas** para fechar o universo. Os bits de tela `1`, `2` e `4` indicam (b), (c) e (d). Na causa, `1` é TXT, `2` é paga fora, `4` é desligado, `8` é isento, `16` é ausência, `32` é app ainda oculto sem o silêncio, `64` é dia do fato desconhecido e `128` é dia desconhecido na porta Cobrar. A soma dos bits preserva as sobreposições em uma única linha por estrato. [app/folha/services/competencia_paga.py:30] [app/chamados/services/cobranca_folha.py:64] [app/colaboradores/services/desligamento.py:27] [app/chamados/services/silencio_isentos.py:20] [app/chamados/services/silencio_ausencia.py:52] [app/chamados/services/janela_colab.py:69] |
| `4` | Idade em dias civis locais nas faixas `0`, `1–7`, `8–30`, `31–90` e `91+`, para todos os vencidos, (b) e (c). Faixas escolhidas para esta sonda. [app/chamados/models.py:104] [app/chamados/services/painel.py:190] |
| `5` e `FIM OK` | `5` imprime os limites inferior e superior da lista corrente e depois os do app corrente. O limite superior inclui os casos sem competência atribuível que ainda poderiam entrar. `FIM OK` traz as triplas globais das métricas `0` a `15`, na mesma ordem. [app/chamados/juizes.py:177] [app/chamados/services/cobranca_folha.py:64] |

**Entrada de obra.** Use o número de **colabs distintos** nos dois primeiros trios do registro `5`, que medem o saldo da lista pedido em `x_1`. Com **10 ou mais no limite inferior**, o critério quantitativo é atingido. Com **menos de 10 no limite superior e pelo menos 1 confirmado**, cabe a saída reduzida prevista em 7b, condicionada à ausência de dinheiro errado já exportado. Com **zero no limite superior**, o saldo corrente da lista é zero. Se os limites atravessarem 10 ou deixarem a decisão entre zero e algum caso, a saída fica [nao verificado]. O app tem seus próprios dois trios, e o controle anterior sai com as mesmas métricas. [x_1_linhas.md:1, anexo] [CLAUDE.md:251] [CLAUDE.md:263] [CLAUDE.md:270]

Conferi as 247 linhas com `ast.parse` em memória. A execução e a duração em produção ficam [nao verificado]. O preparo segue o `tenant_command shell` da porta e a transação somente leitura do anexo. A janela é chamada por colaborador porque o leitor aceita um colaborador por vez. A classificação de ausência roda apenas sobre as divergências cobertas. A sonda limita a execução a cerca de um minuto e propaga o erro se estourar o prazo. [bin/sonda_leitura.sh:235] [x_2_sonda_exemplo.txt:6, anexo] [app/chamados/services/janela_colab.py:49] [app/chamados/services/silencio_ausencia.py:52]

## 24/12 00:53 · sessao d93381eed872 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: achado | proximo: Code roda RED, mutantes e suite nas pistas, com verificacao final do opus | onde: app/colaboradores/services/estrutura.py:205

## Diff

- Atribuir trava o colaborador pela porta canônica e depois os postos em ordem de PK, com `FOR NO KEY UPDATE`. A situação do colaborador é lida depois da trava, por consulta simples. A precedência das recusas segue a mesma: posto inativo, colaborador inativo, posto que já ganhou supervisor. A trava do colaborador é exclusiva de atribuir. `app/colaboradores/services/estrutura.py:205`, `app/colaboradores/services/estrutura.py:212`, `app/colaboradores/services/estrutura.py:220`, `app/chamados/models.py:3239`.
- A busca da gaveta usa `qs_colaborador` para nome sem acento e em qualquer ordem, matrícula ou CPF. Filtra ativos, ordena por nome e PK e lê até 31 pessoas para exibir até 30. A contagem de consultas em execução fica [nao verificado]. `app/core/busca.py:116`, `app/core/views_supervisao_campo.py:144`, `app/core/views_supervisao_campo.py:147`.
- O teste do hub confere os três botões vizinhos do cartão. O teste do quadro junta os espaços antes de procurar `1 pessoa ativa`. `app/core/tests/test_supervisao_campo.py:63`, `app/core/tests/test_supervisao_campo.py:230`.

## RED por teste [nao verificado]

| Caso | Motivo do RED na base |
| --- | --- |
| `test_zero_trava_fora_de_trava_na_ordem` | O anexo registra a trava direta do colaborador em `_executar_supervisao`. `app/chamados/tests/test_e1_v7_catracas.py:387`. |
| `test_atribuir_trava_colaborador_antes_dos_postos_e_rele_situacao` | A primeira trava esperada é a do colaborador. Na base, a primeira é a do posto. O caso captura o SQL do ato e usa a guarda de suporte a `FOR NO KEY UPDATE`. Execução [nao verificado]. `app/colaboradores/tests/test_porta_posto_supervisor.py:73`. |
| `test_entrada_entre_passe_livre_e_auditoria_e_duas_cascas` | O anexo registra que a comparação encontrava Auditoria no menu lateral, antes do cartão. `app/core/tests/test_supervisao_campo.py:63`, `app/templates/base.html:210`, `app/templates/core/config/hub.html:14`. |
| `test_quadro_e_gaveta_tem_consultas_fixas_e_pessoas_ativas` | O anexo registra a falha da comparação literal. O HTML quebra a linha entre o número e o rótulo. `app/core/tests/test_supervisao_campo.py:216`, `app/templates/core/config/supervisao_campo.html:51`. |
| `test_MORDE_o_numero_de_buscas_a_mao_nao_cresce` | O anexo registra `0 -> 1` por causa de `nome__icontains` na view. A lista de referência do censo segue como na base. `app/core/tests/test_contract_busca.py:34`, `app/core/tests/test_contract_busca.py:66`, `app/core/views_supervisao_campo.py:144`. |
| `test_busca_da_gaveta_acha_nome_sem_acento_e_fora_de_ordem_so_ativo` | A busca literal por `simoes lucia` não encontra `Lúcia Simões`. O caso exige que o único botão leve à pessoa ativa entre as duas homônimas. Execução [nao verificado]. `app/core/tests/test_supervisao_campo.py:121`. |

O AST dos quatro arquivos passou, `git diff --check` saiu limpo e `find app -name __pycache__` voltou vazio. Os seis patches passaram em `git apply --check` na raiz da cópia. Django, banco e navegador ficaram sem execução local. O RED dos casos novos, o verde da suíte e as falhas sob mutação ficam [nao verificado]. `app/colaboradores/services/estrutura.py:205`, `app/colaboradores/tests/test_porta_posto_supervisor.py:74`, `app/core/views_supervisao_campo.py:144`, `app/core/tests/test_supervisao_campo.py:121`.

## Quem mais lê

- A parcial da gaveta lê `pessoas` e `mais_pessoas` para montar os botões e o aviso de refinamento. A tela abre a busca geral, por praça ou por posto. `app/templates/core/config/partials/_supervisao_campo_gaveta.html:23`, `app/templates/core/config/partials/_supervisao_campo_gaveta.html:42`, `app/templates/core/config/supervisao_campo.html:12`.
- As três rotas chegam a `gravar`, que chama a porta de cada gesto. O quadro e a gaveta consultam os donos, e o escritor os relê para a trilha. A busca central também atende à busca formatada, à IA e à mensageria. `app/core/urls.py:48`, `app/core/views_supervisao_campo.py:156`, `app/core/views_supervisao_campo.py:25`, `app/core/views_supervisao_campo.py:138`, `app/colaboradores/services/estrutura.py:293`, `app/core/busca.py:152`, `app/core/views_ia.py:244`, `app/api/views_mensageria.py:813`.

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:182 e app/core/views_supervisao_campo.py:128, testemunha=app/chamados/models.py:3239 e app/core/busca.py:116, RED=app/colaboradores/tests/test_porta_posto_supervisor.py:74 e app/core/tests/test_supervisao_campo.py:121, quem-mais-le=app/core/urls.py:45 e app/templates/core/config/partials/_supervisao_campo_gaveta.html:23, juizes novos=0, padrao=single source of truth

## Mutantes

### M1

`test_atribuir_trava_colaborador_antes_dos_postos_e_rele_situacao` deve acusar a falta da trava dos postos. `app/colaboradores/tests/test_porta_posto_supervisor.py:81`.

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -208,5 +208,5 @@
 
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
-        postos = dict(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
+        postos = dict(Posto.objects.filter(pk__in=ids)
                       .order_by('pk').values_list('pk', 'ativo'))
         if len(postos) != len(ids) or not all(postos.values()):
```

### M10

O mesmo caso deve acusar a primeira trava na tabela dos postos. `app/colaboradores/tests/test_porta_posto_supervisor.py:85`.

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -203,11 +203,11 @@
         if not ids:
             raise SupervisaoRecusada('Escolha pelo menos um posto.')
+        # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
+        postos = dict(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
+                      .order_by('pk').values_list('pk', 'ativo'))
+
         if acao == _POR_SUPERVISAO:
             from chamados.models import PerguntaDisputa
             PerguntaDisputa.trava_na_ordem(supervisor_id)
-
-        # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
-        postos = dict(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
-                      .order_by('pk').values_list('pk', 'ativo'))
         if len(postos) != len(ids) or not all(postos.values()):
             motivo = _CONFLITO_DESFAZER if eventos else 'Um posto não está mais ativo.'
```

### M11

O mesmo caso deve acusar `FOR UPDATE` na segunda trava. `app/colaboradores/tests/test_porta_posto_supervisor.py:87`.

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -208,5 +208,5 @@
 
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
-        postos = dict(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
+        postos = dict(Posto.objects.select_for_update().filter(pk__in=ids)
                       .order_by('pk').values_list('pk', 'ativo'))
         if len(postos) != len(ids) or not all(postos.values()):
```

### M12

O mesmo caso deve acusar a leitura de situação antes da primeira trava. `app/colaboradores/tests/test_porta_posto_supervisor.py:95`.

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -205,4 +205,5 @@
         if acao == _POR_SUPERVISAO:
             from chamados.models import PerguntaDisputa
+            recebedor_ativo = Colaborador.objects.filter(pk=supervisor_id, situacao='ativo').exists()
             PerguntaDisputa.trava_na_ordem(supervisor_id)
 
@@ -218,5 +219,5 @@
             destinos = _destinos_do_desfazer(eventos, donos)
         elif acao == _POR_SUPERVISAO:
-            if not Colaborador.objects.filter(pk=supervisor_id, situacao='ativo').exists():
+            if not recebedor_ativo:
                 raise SupervisaoRecusada('O colaborador precisa estar ativo para receber postos.')
             if so_sem_supervisor and donos:
```

### M13

`test_busca_da_gaveta_acha_nome_sem_acento_e_fora_de_ordem_so_ativo` deve receber também o botão da pessoa desligada. `app/core/tests/test_supervisao_campo.py:129`.

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -142,5 +142,5 @@
     pessoas = ()
     if q and not aviso:
-        pessoas = list(qs_colaborador(q).filter(situacao='ativo').order_by('nome', 'pk')[:31])
+        pessoas = list(qs_colaborador(q).order_by('nome', 'pk')[:31])
     return render(request, _GAVETA, {
         'buscando': True, 'url_painel': request.get_full_path(),
```

### M14

O mesmo caso deve perder o nome ativo com acento quando a consulta inverte as palavras. A catraca da busca também deve acusar `0 -> 1`. `app/core/tests/test_supervisao_campo.py:128`, `app/core/tests/test_contract_busca.py:66`.

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -14,5 +14,4 @@
 from colaboradores.services import estrutura
 from core import filtro
-from core.busca import qs_colaborador
 
 _TEMPLATE = 'core/config/supervisao_campo.html'
@@ -142,5 +141,6 @@
     pessoas = ()
     if q and not aviso:
-        pessoas = list(qs_colaborador(q).filter(situacao='ativo').order_by('nome', 'pk')[:31])
+        pessoas = list(Colaborador.objects.filter(situacao='ativo', nome__icontains=q)
+                       .select_related('empresa').order_by('nome', 'pk')[:31])
     return render(request, _GAVETA, {
         'buscando': True, 'url_painel': request.get_full_path(),
```

## 24/12 00:47 · sessao 84488a2d5389 · ENTRADA-LOTE6-2412 · leitura · origem=Code

RESUMO: achado | proximo: RECONCILIAR-SEM-GATILHO — abrir a sonda de leitura dos três vigias por causa e nomear o produtor | onde: app/docs/BACKLOG.md:943

A primeira abertura é de **leitura**. O número histórico de 112 chamados ainda precisa virar colabs, dias e minutos por competência. O caso com diferença monetária comprovada neste lote é col211 na 09/2026: 599 min no recálculo, 660 pela regra e 660 no gravado. O destino registrado em 23/12 é lista ao DP e caso na V3-BATERIA. [app/docs/RELATO-ARQUIVO.md:56771] [app/docs/RELATO.md:1529] [app/docs/BACKLOG.md:1779]

**Base da leitura.** Usei a cópia indicada e o anexo `x_1_linhas.md`. A identidade Git da cópia e os arquivos brutos em `logs/` ficam [nao verificado]. As datas e números abaixo são os registrados no anexo ou na documentação da cópia. Onde a linha raspada de 23/12 acrescenta informação, indico a diferença. [x_1_linhas.md:943] [app/docs/BACKLOG.md:943]

**Régua comum.** A sonda proposta em cada item usa a função real e agrupa por empresa e competência, com colabs distintos, dias-colab distintos e minutos por rubrica quando houver impacto apurável. O filtro é pela causa, confrontado com o universo inteiro e conferido na competência anterior. Os tetos abaixo são propostas para esta entrada, salvo quando há corte citado. Alterar `motor_calculo_v2.py`, o gravado de exportada ou dado de escala/vínculo exige `!` do Ronald. [CLAUDE.md:29] [CLAUDE.md:193] [CLAUDE.md:255] [app/docs/CORTES.md:816] [app/docs/CORTES.md:979] [app/docs/PROMPTS.md:4131]

### 1. COBPARC-ATA-DEFASADA-09

- **(0) Estado.** A linha antiga segue aberta no BACKLOG. O resíduo que ela nomeia, col211 ESTRUTURA, foi tratado em `PAR-NAO-ADJACENTE`, encerrada em 23/12 sem pouso. A cobertura parcial pousou em separado. O caso col926, dono BATIDA e dependente do bump, tem linha própria. Col638, col749 e col900 deixaram de reproduzir na árvore viva segundo o censo registrado. [app/docs/BACKLOG.md:931] [app/docs/BACKLOG.md:936] [app/docs/BACKLOG.md:1015] [app/docs/BACKLOG.md:1378] [nao verificado]
- **(1) Hoje.** O pago de col211 está certo. A adjacência exigida por `_papeis_do_turno` ainda derruba o par com batida solta entre as pontas. A guarda da 09 protege o gravado. Valem L-085/L-087, o corte do par aninhado e a guarda L-092/L-113. [app/escala/utils.py:468] [app/escala/utils.py:480] [app/ponto/services/fechamento.py:39] [app/docs/LEIS.md:161] [app/docs/LEIS.md:183] [app/docs/LEIS.md:184] [app/docs/PROMPTS.md:2003]
- **(2) Medida e sonda.** Controle de 01/11 13:48: FM09 íntegro. Em 23/12 08:34, abertas 10–01: 6 colabs, 7 dias, **0 min**. Na 09: 1 colab, 1 dia, **−61 min só no recálculo**. Na 08, 13 dos 14 dias careciam de valor diário gravado para a comparação. Para repetir, chamar `dono_da_divergencia` por dia, `apurar_por_fatia` para o realizado diário e `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)` para as rubricas mensais, confrontando ata, `DiaPago` e mensal gravados. [app/docs/RELATO-ARQUIVO.md:55024] [app/docs/RELATO.md:1529] [app/ponto/management/commands/e6_oraculo.py:195] [app/ponto/services/fechamento.py:167] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** **LISTA AO DP**, já registrada, e caso na V3-BATERIA. A pauta de pago x devido tem leitura seca. Zero voltas e zero arquivos de produto para a saída atual. Uma eventual cura de pareamento teria de passar pela DIA-DA-BATIDA-JUIZ-UNICO, com `escala/utils.py` e prova pela regra. Mudança no motor ou no gravado da 09 exige `!`. [app/docs/RELATO.md:1529] [app/docs/BACKLOG.md:1779] [app/docs/CORTES.md:1502] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:64] [CLAUDE.md:193] [CLAUDE.md:273]

### 2. RECONCILIAR-SEM-GATILHO

- **(0–1) Estado e caminho.** Viva como registro. O anexo acrescenta a ordem de 23/12 14:33 de sondar três vigias antes de nomear o dono. A cópia mantém o registro original de 27/11. O fluxo já trata a batida, a morte do filho e o consumidor de `EventoCelula` no evento. O vigia `reconciliar_chamados` ainda enumera premissa morta sem evento e distingue a retenção e a recusa de fechamento. [x_1_linhas.md:943] [app/docs/BACKLOG.md:943] [app/docs/RELATO-ARQUIVO.md:56771] [app/chamados/management/commands/reconciliar_chamados.py:5] [app/chamados/management/commands/reconciliar_chamados.py:71]
- **(2) Medida e sonda.** **112 chamados** em 27/11, 17:22. Colabs, dias e minutos por competência [nao medido]. Os três candidatos na cópia são `reconciliar_chamados` pela sequência `_veredito_premissa` → retenção → `reconciliaria`, `reconciliar_perguntas_orfas` por `orfas_pela_lampada_sem_evento` e `fechar_becos_disputa --alarme` por `becos.classificar`. A identidade dos três citados na sonda raspada fica [nao verificado]. Colher PK e causa, deduplicar os resultados, separar evento pendente de falta de produtor e confrontar os dias com retenção e minutos da folha. [app/docs/RELATO-ARQUIVO.md:56771] [app/chamados/management/commands/reconciliar_chamados.py:69] [app/ponto/management/commands/reconciliar_perguntas_orfas.py:29] [app/chamados/management/commands/fechar_becos_disputa.py:27] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** Primeira volta de leitura, zero arquivos tocados. Caso individual com ação cabe na porta alcançável do admin. A classe sem produtor continua candidata a **OBRA**, condicionada à medida. Se for premissa de turno, consome o juiz da DIA. Se for lâmpada ou âncora, conferir a dona O261/Contrato 20. **Lei falta**, se sobrar causa sem produtor: qual ato acorda a reconciliação nessa causa? Candidatas lidas: evento na origem pelo O-OUTBOX, escritor de estado único e vigia que conta. O arquivo de uma eventual cura depende dessa resposta: `chamados/signals.py`, `chamados/reconciliador.py` ou o emissor do evento são os pontos a conferir. Teto de construção [nao verificado]. [app/chamados/juizes.py:1913] [app/chamados/management/commands/reconciliar_chamados.py:5] [app/docs/BACKLOG.md:1040] [app/docs/BACKLOG.md:1943] [app/docs/CORTES.md:629] [CLAUDE.md:26] [CLAUDE.md:197] [CLAUDE.md:277]

### 3. E1-ACERVO-5-GRUPOS-09

- **(0–1) Estado e caminho.** Viva como passivo vetado. A E1 pousou com os limpos. A migração confere os dias velho, novo e dos membros datados do fato via `veto_de_competencia`, deixando o grupo inteiro fora e registrando o DIFF. Essa exclusão cumpre o aval de 08/11. [app/docs/BACKLOG.md:946] [app/docs/PROMPTS.md:1984] [app/docs/RELATO-ARQUIVO.md:47316] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:315] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:331] [nao verificado]
- **(2) Medida e sonda.** Em 08/11, **5 grupos de 5 colabs** na empresa 2, 09/2026, confirmados fora no ensaio da E1. Dias e minutos [nao medido]. Usar `classificar`, o veto por grupo e `universo_do_fato` em leitura, com dias velho/novo e membros distintos; cruzar esses dias com `DiaPago` e a apuração seca. A descoberta da classe usa o veto, e os cinco IDs servem de controle. [app/docs/BACKLOG.md:946] [app/docs/RELATO-ARQUIVO.md:47354] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:130] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:315] [app/chamados/services/fio.py:2393] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** **ESPERA !** para tratar o passivo pela REGEN-EM-EXPORTADA com DIFF. Pauta DP comporta eventual pago x devido. A data nova consome `dia_do_turno_da_batida`, portanto usa a resposta da DIA. Uma volta de levantamento sem edição. Se autorizado, o escopo a conferir é a migração, `chamados/services/fio.py` e a porta `ponto/portas/regen_exportada.py`. Teto de construção [nao verificado]. [app/docs/BACKLOG.md:946] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:161] [app/ponto/portas/regen_exportada.py:186] [app/docs/LEIS.md:161] [CLAUDE.md:193] [CLAUDE.md:273]

### 4. E1-A2-VAZIO-MEDIR

- **(0–1) Estado e caminho.** Viva após o pouso da E1. A ponte A2 vazia ainda devolve a chave. A porta já distingue `origem_inexistente` e `origem_de_outro_colaborador`, mas o fecho e o universo ainda excluem por esse caminho só a origem retratada. A exclusão das duas outras causas já foi decidida no aval de 08/11. [app/docs/BACKLOG.md:949] [app/docs/PROMPTS.md:1987] [app/chamados/services/fio.py:2113] [app/chamados/services/fio.py:2135] [app/chamados/services/fio.py:2250] [app/chamados/services/fio.py:2352] [app/chamados/services/fio.py:2424] [nao verificado]
- **(2) Medida e sonda.** [nao medido]. Instrumentar em memória `dia_do_turno_da_linha` para identificar o ramo A2 vazio, chamar `_episodio_sem_dia` para os dois motivos e comparar a participação em `fecho_do_fato` e `universo_do_fato`, inclusive na eleição da canônica. Reportar colabs, dias e minutos por competência, separando linhas sem dia comprovável. [app/chamados/services/fio.py:2090] [app/chamados/services/fio.py:2242] [app/chamados/services/fio.py:2317] [app/chamados/services/fio.py:2440] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** O contador de recusa cabe no fluxo da E1. A exclusão da canônica é na origem. Fazer uma volta de leitura. O ramo que consome o dia da batida segue como **FATIA DE DIA-DA-BATIDA-JUIZ-UNICO**, com `chamados/services/fio.py` e selos E1 como escopo proposto. **Lei falta** para mudar a resposta da A2 vazia: o código admite a chave e o aval manda medir antes. Candidatas lidas: E1-FATO, regra vigente do fecho e recusa aprovada só para as duas origens inválidas. Teto de construção [nao verificado]. [app/docs/PROMPTS.md:1977] [app/docs/PROMPTS.md:1987] [app/docs/BACKLOG.md:949] [app/chamados/services/fio.py:2220] [app/chamados/tests/test_e1_v15c.py:133] [CLAUDE.md:11] [CLAUDE.md:273]

### 5. JUIZ-DO-PAR-GRUPO-1

- **(0–1) Estado e caminho.** Viva em parte. Pouso 1 `9ed75130` em 29/10. O detector já pede o dia e os turnos ao juiz, mas chama `_match_marcos(..., derivar=False)` na ocupação. `atribuir_global` também segue como resposta separada, com leitores no propositor, flip e reorganização. O corte exige RED e DIFF por migração. [app/docs/BACKLOG.md:958] [app/docs/RELATO-ARQUIVO.md:48962] [app/docs/PROMPTS.md:1598] [app/chamados/detector_anomalias.py:137] [app/chamados/detector_anomalias.py:196] [app/ponto/propositor.py:128] [app/ponto/services/flip_auto.py:243] [app/ponto/management/commands/propor_reorganizacao.py:107]
- **(2) Medida e sonda.** Pouso 1 com DIFF zero. Em 29/10, o ensaio inicial do detector registrou **204 graves em 30 dias, 166 falsos**. É o resultado daquela tentativa. Frota atual em colabs, dias e minutos por competência [nao medido]. Comparar `detectar_batida_fora_escala`, `_match_marcos` e `atribuir_global` sobre as mesmas batidas, marcos e instante. Contar mudanças de ocupação, classe e emissão e medir as rubricas pela apuração seca. [app/docs/BACKLOG.md:958] [app/docs/RELATO-ARQUIVO.md:49122] [app/chamados/detector_anomalias.py:200] [app/escala/utils.py:617] [app/ponto/propositor.py:128] [app/ponto/services/fechamento.py:654] [nao verificado]
- **(3–5) Saída, dependência e teto.** Aviso/lista ao DP para o caso isolado, como já decidido em 23/12. **FATIA DE DIA-DA-BATIDA-JUIZ-UNICO** para a entrada que usa o juiz do turno. A PIRAMIDE recebe eventual violação de registro e a V3-BATERIA recebe o caso pela regra. Proposta de uma volta inicial para o detector e seu RED, em `chamados/detector_anomalias.py` e no selo do grupo, com `escala/utils.py` apenas se a causa estiver no juiz. O corte exclui edição do motor e exige `!` para mudança na saída dele. [app/docs/RELATO.md:1591] [app/docs/BACKLOG.md:1223] [app/docs/BACKLOG.md:2421] [app/docs/CORTES.md:970] [app/docs/PROMPTS.md:1598] [CLAUDE.md:193]

### 6. O261-COMPLEMENTO-[nome]

- **(0–1) Estado e caminho.** Absorvida como obra independente pela `O261-E-CELULA-20-UM-DONO`. A e parte de D já têm `porta_alcancavel_do_dia`, que cruza a âncora na fila com a presença no app. B ganhou guarda em `lavrar_sem_turno_aberto` e escrita por `carimbar`, com F2 no ar em 01/11. O estoque segue distinguido no vigia. Para C, a abertura de contêiner novo pede chamado vivo, mas o reúso escolhe disputa aberta sem filtrar o estado do pai. A tentativa `1ae59d8c` ficou em cópia. [app/docs/PROMPTS.md:1685] [app/docs/BACKLOG.md:1040] [app/chamados/juizes.py:1913] [app/chamados/juizes.py:1950] [app/chamados/reconciliador.py:402] [app/chamados/services/vigia_fio.py:864] [app/chamados/services/disputa_emissao.py:580] [app/chamados/services/disputa_emissao.py:622] [app/docs/RELATO-ARQUIVO.md:48960]
- **(2) Medida e sonda.** Em 29/10, dos 453 dias fio=colab, **159 tinham porta real, 290 estavam sob terminal e 4 sob vivo silenciado**. B: **2.970 perguntas em 227 colabs**. Para C, a contagem bruta de 5.740 e o recorte de 807 registrado no BACKLOG têm universos diferentes. O caso col292 preservava 254 min pagos. Em 01/11 o estoque F3 registrou 2.147 vivas com destino terminal, 719 em entregue. Minutos movidos por competência [nao medido]. Repetir com `censo_alcance`, `materializada_viva`, `chamado_que_lista`, `pergunta_viva`, `qs_na_fila` e `perguntas_do_app`; para C, separar na trilha o pai terminal no nascimento da âncora que terminou depois. [app/docs/RELATO-ARQUIVO.md:49052] [app/docs/BACKLOG.md:962] [app/docs/RELATO-ARQUIVO.md:55057] [app/chamados/services/vigia_fio.py:524] [app/chamados/services/vigia_fio.py:864] [app/chamados/services/fio.py:98] [app/chamados/juizes.py:936] [app/chamados/services/painel.py:158] [app/chamados/services/pergunta_no_app.py:46]
- **(3–5) Saída, dependência e teto.** Porta do admin quando alcançável. Para o residual, **FATIA DE O261-E-CELULA-20-UM-DONO**, com o Contrato 20 e o O-OUTBOX como autoridades. `Resolver dia` da RESOLVER-F1 é caminho manual distinto da porta que o censo mede. Uma volta de leitura na dona; a sequência histórica é F0–F5. Eventual cura passa pelo emissor, `chamados/models.py` e vigia. Para o passivo F3 cuja célula acusa e cuja âncora já terminou, **lei falta** na escolha registrada entre reabrir e deixar morrer; candidatas lidas são a lâmpada/C6, o evento O-OUTBOX e a porta alcançável. Gravado de exportada exige `!`. [app/chamados/juizes.py:1939] [app/docs/BACKLOG.md:1040] [app/docs/BACKLOG.md:2586] [app/docs/CORTES.md:629] [app/docs/CORTES.md:636] [app/docs/RELATO-ARQUIVO.md:48084] [app/docs/RELATO-ARQUIVO.md:48085] [CLAUDE.md:193]

### 7. E4-CAL-RETIDO-FOLHA-NO-LEITOR

- **(0–1) Estado e caminho.** Absorvida pela E4-CALENDARIO-L1, no ar em 03/11, `c960973b`. `_classificar` saiu. A porta da célula lavra status e rótulo; `contexto_calendario` consome `status_dos_dias_lavrados`, conforme D4 e L-111. [app/docs/BACKLOG.md:1003] [app/docs/PROMPTS.md:1690] [app/docs/RELATO-ARQUIVO.md:48021] [app/colaboradores/services/calendario.py:77] [app/colaboradores/services/calendario.py:808] [app/ponto/portas/celula.py:1676] [app/docs/ADR/0002-celula-e-o-dia.md:21] [app/docs/LEIS.md:139]
- **(2–5) Medida, saída e teto.** O pouso registrou catraca **5→3**; colabs, dias e minutos desta linha [nao medido]. Conferir por competência `contexto_calendario` contra o D4, com foco em dia sem certidão e falta, e verificar o valor na folha só nas divergências. **JA FAZ**. Zero voltas e zero arquivos para encerrar a linha. O121 trabalha o aceite e o alcance do calendário, enquanto este leitor já migrou. [app/docs/RELATO-ARQUIVO.md:48021] [app/ponto/status_dia.py:222] [app/ponto/status_dia.py:301] [app/docs/BACKLOG.md:1415] [app/docs/BACKLOG.md:1416] [CLAUDE.md:260] [nao verificado]

### 8. E4-CAL-FALLBACK-STATUS-ROTULO

- **(0–1) Estado e caminho.** Absorvida no mesmo pouso. A grade renderiza `dia.status_rotulo`, inclusive no `else` visual. O serviço recebe a frase do D4. Há um default para lavra sem frase, `ROTULO_STATUS[cel.status_dia]`, dentro do próprio D4. O segundo caminho de rótulo da grade saiu. [app/docs/BACKLOG.md:970] [app/docs/BACKLOG.md:1003] [app/docs/RELATO-ARQUIVO.md:48021] [app/colaboradores/services/calendario.py:952] [app/templates/colaboradores/partials/_calendario_grade.html:111] [app/ponto/status_dia.py:296] [app/docs/ADR/0002-celula-e-o-dia.md:8] [nao verificado]
- **(2–5) Medida, saída e teto.** Colabs, dias e minutos [nao medido]. Sonda mínima: cruzar `status_dos_dias_lavrados`, o `status_rotulo` do contexto e o `title` renderizado; contar em separado a lavra sem frase que passa pelo default do núcleo. **JA FAZ** para a linha do leitor. Zero voltas e zero arquivos. O121 e RESOLVER-F1 tratam ações do calendário, com escopo distinto desse rótulo. [app/ponto/status_dia.py:222] [app/ponto/status_dia.py:299] [app/templates/colaboradores/partials/_calendario_grade.html:119] [app/docs/BACKLOG.md:1415] [app/docs/BACKLOG.md:2586] [CLAUDE.md:14]

### 9. CORTE-B2-MEIA-RESPOSTA

- **(0–1) Estado e caminho.** Viva como saldo, com desenho original superado: QUEIMA-UTIL de 17/11 manda usar a matriz K6/L-092 e DESLIGADO-NAO-TRAVA, sem porta nova. B2a pousou em 18/11; B2b ficou aberta. A L-130 já distingue instante sem texto de resposta válida, e a validação tem recusa de competência entregue. A existência de uma decisão auditada para todo o estoque [nao verificado]. [app/docs/BACKLOG.md:844] [app/docs/BACKLOG.md:846] [app/docs/BACKLOG.md:858] [app/docs/PROMPTS.md:2457] [app/docs/LEIS.md:153] [app/chamados/juizes.py:1731] [app/chamados/services/validacao.py:440] [nao verificado]
- **(2) Medida e sonda.** 17/11 07:5x: **111 perguntas, 12 colabs e 14 chamados** na 09 entregue da empresa 2; **2 perguntas de 1 colab** na 10 aberta da empresa 3. Na cópia B2 o recorte segurava 0 chamados. Dias distintos e minutos [nao medido]. Usar `respondida_sem_texto`, `competencia_entregue` pelo dia do fato, `respostas_sem_veredito` e `retencao_da_retratacao`; medir os dias alcançados na apuração seca e manter a recontagem após decisão como medida pendente. [app/docs/RELATO-ARQUIVO.md:45325] [app/chamados/juizes.py:1731] [app/folha/export.py:670] [app/chamados/models.py:2082] [app/chamados/reconciliador.py:442] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** **LISTA AO DP** para o estoque entregue. Uma volta de leitura da matriz existente, zero arquivos. Mudança estrutural de retenção ou validação segue a B2b e seus juízes; os pontos são `chamados/models.py`, `chamados/reconciliador.py` e `chamados/services/validacao.py`, sob o corte próprio da B2b. Escrita sobre gravado entregue exige `!`. [app/docs/LEIS.md:153] [app/docs/BACKLOG.md:846] [app/docs/BACKLOG.md:847] [app/docs/RELATO-ARQUIVO.md:45324] [CLAUDE.md:193]

### 10. PAR-RELAMPAGO-RETROATIVO-27-11-A-10-12

- **(0–1) Estado e caminho.** Viva, estacionada até palavra do Ronald. O cron atual usa `--dias 2 --apply`; o comando oferece dry e usa `par_completo_da_janela`/`par_completo` e `classificar_par_novo`. A janela corrente deixa de fora o intervalo histórico. O corte 13:38 citado no BACKLOG foi substituído na cadeia de avais do cron. [app/docs/BACKLOG.md:891] [app/config/crons.py:656] [app/ponto/management/commands/detectar_par_relampago.py:214] [app/ponto/management/commands/detectar_par_relampago.py:239] [app/docs/PROMPTS.md:3835] [app/docs/PROMPTS.md:3839]
- **(2) Medida e sonda.** Em 12/12 13:46 foi registrado `exit 2` diário de 27/11 a 12/12 pelo argumento retirado. É medida de falha do cron. Colabs, dias e minutos afetados [nao medido]. Fixar o intervalo histórico e chamar `pares_relampago`, `varrer_pares_embutidos` e `classificar_par_novo(aplicar=False)` com o juiz do par. Agrupar pelo dia julgado, separar já listado, candidato e entregue, e cruzar eventual impacto com a apuração seca. [app/docs/RELATO.md:8213] [app/ponto/management/commands/detectar_par_relampago.py:18] [app/ponto/management/commands/detectar_par_relampago.py:153] [app/ponto/services/par_relampago_na_lista.py:225] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** **ESPERA !** pelo retroativo. A saída existente é lista do admin, com Pauta DP no entregue. A

[truncado em 20000 de 27961 caracteres]

## 24/12 00:47 · sessao 982f18fbef1a · ENTRADA-LOTE5-2412 · leitura · origem=Code

RESUMO: achado | proximo: ESCRITOR-UNICO-DE-CHAMADO, medir o saldo do E2 antes da volta 2 | onde: app/docs/BACKLOG.md:854

A primeira passagem é de leitura. A espera pelo pouso da A-TELA já caiu. O saldo atual do E2 ainda precisa passar pela régua de entrada. Dinheiro errado em competência já exportada nas 12 linhas [nao verificado]. A identidade Git da cópia montada [nao verificado]. `app/docs/BACKLOG.md:2157`, `app/docs/RELATO.md:16425`, `CLAUDE.md:263`, `CLAUDE.md:277`

Nas sondas abaixo, a unidade é **colab distinto, colab-dia distinto e minutos por empresa e competência**, pela janela da empresa. O filtro parte da causa julgada pela função real, é confrontado com o universo inteiro e repetido na competência anterior. Minuto lavrado serve de contexto. Delta de folha exige comparação de rubricas, e ausência de dia ou lavratura fica explícita. Os tetos propostos abaixo precisam constar do contrato antes da construção. `CLAUDE.md:263`, `CLAUDE.md:277`, `app/ponto/janelas.py:66`, `app/ponto/models.py:286`

### 1. DESLIGAR-LIQUIDA-TUDO

- **(0)–(1)** Absorvida como item (d) da O50 e depois pela **DESLIGADO-PORTA-DO-CHAMADO**. A fatia 1/2 pousou em 18/12, `b4ba47a7c`. Tela e cron chamam `executar_desligamento`, que liquida a pergunta viva ou respondida sem veredito pela via de desligamento e fecha disputa e chamado alcançados. O corte posterior levou dia, pergunta e resposta ao histórico do vínculo, com aviso ao DP. `app/docs/BACKLOG.md:748`, `app/docs/BACKLOG.md:2385`, `app/docs/PROMPTS.md:2223`, `app/docs/PROMPTS.md:3163`, `app/docs/RELATO.md:14881`, `app/colaboradores/views.py:1623`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`, `app/colaboradores/services/desligamento.py:225`, `app/templates/colaboradores/partials/painel_vinculo.html:66`
- **(2)** Em 18/12, 415 vivos de 202 desligados, incluindo 171 registros de revisão. Os 48 de 10 desligados eram o recorte da empresa 2, comp. 11. Em 20/12, 0 chamados vivos novos para desligados desde o pouso, com 409 chamados no controle. Sonda mínima pelo dry de `reparar_passivo_desligamento` e `universo_da_liquidacao`, separando revisão informativa e item sem dia forte. Cruzar os demais com a janela da empresa e `dias_que_seguram`. Dias e minutos por competência [nao medido]. `app/docs/RELATO.md:14883`, `app/docs/RELATO.md:2700`, `app/docs/RELATO.md:2708`, `app/chamados/management/commands/reparar_passivo_desligamento.py:24`, `app/colaboradores/services/desligamento.py:274`, `app/folha/fora_da_folha.py:129`
- **(3)–(5)** Histórico e aviso do DP já atendem os casos novos. Zero voltas e zero arquivos para esta entrada. O passivo fica na fatia 2/2, em dry, com aplicação bloqueada. A porta atual encerra vínculo. Qualquer ampliação que altere esse dado exige `!`. O corte da 1/2 exclui folha, exportação, motor e batida. Dependência nova das vivas listadas [nao verificado]. `app/docs/PROMPTS.md:3994`, `app/colaboradores/services/desligamento.py:233`, `app/chamados/management/commands/reparar_passivo_desligamento.py:22`, `CLAUDE.md:193`

### 2. RC1-3-FRACAO-14

- **(0)–(1)** Baixada em 12/12 às 21:32. O texto de agendamento diz que basta uma fração de 14 dias ou mais. A porta chama `AgendamentoFerias.clean`, que lê `violacoes_de_fracionamento`. Há teste do texto e da fronteira. O piso de cinco dias ficou em FRAC5. `app/docs/BACKLOG.md:778`, `app/docs/RELATO.md:9223`, `app/docs/CORTES.md:655`, `app/docs/PROMPTS.md:2290`, `app/templates/ferias/agendar.html:10`, `app/ferias/services.py:331`, `app/ferias/models.py:264`, `app/ferias/models.py:374`, `app/ferias/test_frac5_texto_agendar.py:35`
- **(2)–(5)** Exposição ao texto antigo [nao medido]. Para medir a classe, passar as frações do período aquisitivo pelo juiz e contar os casos aceitos que o texto antigo descrevia mal, como `20+10`. Distribuir os dias reais pelas competências e consultar as rubricas lavradas. Visualizações do texto antigo [nao verificado]. O aviso existente é a saída já entregue. Zero voltas, zero arquivos e nenhum toque nas zonas protegidas para a baixa textual. `app/ferias/test_frac5_texto_agendar.py:41`, `app/ferias/models.py:357`, `app/ponto/janelas.py:66`, `app/ponto/models.py:330`, `app/docs/RELATO.md:9223`

### 3. E3-RESTO-R2

- **(0)–(1)** O corte das 15:37 de 14/11 superou a suspensão das 14:5x para a pergunta de precedência. A L-129 dá o dia ao colab com pergunta devida e ação alcançável. O degrau das 16:16 determina a ordem colab, admin, sem porta. `tarefa_do_dia` aplica essa ordem e a Folha lê a tarefa única. **Já faz** para o objeto desta entrada. Baixa formal da linha do backlog [nao verificado]. `app/docs/CORTES.md:187`, `app/docs/CORTES.md:667`, `app/docs/CORTES.md:669`, `app/docs/PROMPTS.md:2292`, `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:829`, `app/chamados/services/tarefa_do_dia.py:852`, `app/folha/fora_da_folha.py:70`
- **(2)** Em 12/11 às 23:48Z, o censo registrou 120 colab-dias, seis divergências fora dos quatro estados e P14/P19 = 0 no universo medido. Em 14/11 às 21:23, a v10 registrou 682 mudanças de fio no universo de 3.307 colab-dias e 728 colabs, com TXT idêntico em 7/7 comparações. Esse total é da v10 inteira. Sonda específica do R2 pelo trecho de leitura de `diff_e3_sombra`, cruzando `porta_da_tarefa`, `dias_que_seguram` e K6. Colabs distintos do recorte, mudança em `fora_da_folha` e minutos por competência [nao medido]. `app/docs/RELATO-ARQUIVO.md:46080`, `app/docs/RELATO-ARQUIVO.md:45980`, `app/chamados/management/commands/diff_e3_sombra.py:46`, `app/folha/fora_da_folha.py:129`, `app/folha/export.py:670`
- **(3)–(5)** As saídas são a ação do app e a porta do admin já lidas pela tarefa. A oferta do Resolver é compartilhada com RESOLVER-F1. O saldo histórico pede conferência de medida, com zero voltas de construção, zero arquivos e nenhum `!` para a leitura. `app/chamados/services/tarefa_do_dia.py:805`, `app/chamados/services/tarefa_do_dia.py:871`, `app/docs/BACKLOG.md:2586`, `app/docs/CORTES.md:669`

### 4. E3-RESTO-I3a

- **(0)–(1)** Absorvida no pouso de 16/12 da parte 1 da **API-RETIDOS-ROTULO**. `furo_sem_canal.medir` usa empresas ativas, incluindo diagnóstico, e a janela de cada empresa. O comando já declara o universo, com teste de rótulo. `app/docs/BACKLOG.md:780`, `app/docs/BACKLOG.md:817`, `app/docs/RELATO.md:10312`, `app/docs/RELATO.md:10522`, `app/chamados/services/furo_sem_canal.py:44`, `app/chamados/services/furo_sem_canal.py:61`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:33`, `app/chamados/tests/test_lavrar_furo_sem_canal_rotulos.py:13`
- **(2)–(5)** Sonda `medir` em dry, discriminando diagnóstico dentro do universo atual e cruzando as células retornadas com colab, dia e minutos da ata. O registro de 27/09, 99 células de 34 colabs na 09 e 13 de 13 na aberta, mede o furo. Efeito específico do diagnóstico e minutos [nao medido]. A saída é o próprio comando. Zero voltas e arquivos. Mudar o universo pede outro corte. Dependência das vivas listadas [nao verificado]. `app/chamados/services/furo_sem_canal.py:24`, `app/chamados/services/furo_sem_canal.py:76`, `app/escala/services/leitor_celula.py:559`, `app/docs/BACKLOG.md:780`

### 5. E3-RESTO-I3b

- **(0)–(1)** Absorvida no mesmo pouso. O Vigia publica colab-dia, a Folha lista datas por colab e o furo declara células. O contador de furo parte de célula existente. A Folha também usa o motivo `sem_celula` para célula sem veredito. `app/docs/BACKLOG.md:781`, `app/docs/RELATO.md:10312`, `app/docs/RELATO.md:10434`, `app/chamados/services/vigia_fio.py:676`, `app/chamados/services/vigia_fio.py:718`, `app/folha/export.py:1474`, `app/chamados/services/furo_sem_canal.py:76`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:33`
- **(2)–(5)** Sonda cruzando `censo_alcance`, `motivos_retencao_celula(com_dias=True)` e `medir` pela mesma competência, mantendo as três unidades na saída. Juntar minutos somente onde houver lavratura. Interseção, dias e minutos por competência [nao medido]. As três saídas já existem. Zero voltas e arquivos. Unidade comum pede corte próprio. Dependência das vivas listadas [nao verificado]. `app/chamados/services/vigia_fio.py:524`, `app/folha/export.py:1352`, `app/folha/fora_da_folha.py:288`, `app/chamados/services/furo_sem_canal.py:44`, `app/docs/BACKLOG.md:781`

### 6. CAL09-FILA

- **(0)–(1)** CAL09 pousou e o saldo de serviço segue vivo. O calendário já renderiza dia com saída isolada usando `dia.batidas` e `dia.retratadas`. O serviço ainda produz `entradas` e `saidas`. A prosa sobre a véspera generaliza um caso que `_data_do_turno` condiciona ao turno e ao envelope. `app/docs/BACKLOG.md:803`, `app/docs/RELATO-ARQUIVO.md:46101`, `app/colaboradores/services/calendario.py:966`, `app/templates/colaboradores/partials/_calendario_grade.html:131`, `app/colaboradores/tests/test_cal09_dia_so_com_saidas.py:43`, `app/ponto/turnos.py:292`, `app/ponto/turnos.py:319`
- **(2)–(5)** Sonda por `contexto_calendario` e `CargaDaJanela`, estratificando dia com só saída e sem retratada, por dia civil e dia atribuído pelo juiz. Cruzar `rubricas_do_dia` para conferir o gravado. Frota e minutos [nao medido]. A saída visual já existe. Proposta de uma volta na dona do dia, coordenada com a O121, que mexe na carga do calendário, e com RESOLVER-F1, que usa a mesma carga. Após censo de leitores, a L-111 orienta o saldo em `calendario.py`, no partial e no teste. O recorte proposto só toca serviço de tela, texto e caracterização. `app/colaboradores/services/calendario.py:365`, `app/colaboradores/services/calendario.py:425`, `app/colaboradores/services/calendario.py:432`, `app/ponto/services/dia_pago.py:994`, `app/docs/RELATO.md:6`, `app/docs/LEIS.md:139`, `CLAUDE.md:273`

### 7. FRAC5-MINIMO-5

- **(0)–(1)** Viva, guardada em `b7d6b6aed`, à espera de novo corte de pouso. O juiz atual aceita `[14, 2]`. A remarcação passa pelo escritor sem `clean`. A aprovação chama `full_clean` e já tem o caminho de aviso quando o agendamento falha. `app/docs/BACKLOG.md:806`, `app/docs/CORTES.md:663`, `app/docs/PROMPTS.md:2290`, `app/ferias/test_frac5_texto_agendar.py:49`, `app/ferias/services.py:733`, `app/ferias/services.py:746`, `app/ferias/services.py:802`
- **(2)** O corte de 14/11 registra cinco agendamentos e zero com fração abaixo de cinco. Em 13/12, FRAC5-FILA registrou 40 colabs e zero fração irregular no recorte. Sonda pelo juiz `violacoes_de_fracionamento`, incluindo o histórico, para selecionar períodos que ele aceita e que contêm fração abaixo de cinco. Cruzar os intervalos com a ausência ligada ao agendamento e `DiaPago.minutos_abonados`. Estoque histórico, dias e delta de minutos [nao medido]. `app/docs/CORTES.md:663`, `app/docs/BACKLOG.md:805`, `app/ferias/models.py:264`, `app/ferias/models.py:357`, `app/ferias/models.py:388`, `app/ponto/models.py:354`
- **(3)–(5)** Cabe aviso e lista ao DP agora. **Lei falta para o efeito operacional nas portas e a liberação do pouso.** A regra material do piso está registrada. O RELATO traz as candidatas: manter aviso e cópia guardada ou autorizar recusa ao agendar/remarcar e aviso na aprovação sem agendamento. Zero voltas autorizadas. Proposta, após medida e `!`, de até duas voltas em `ferias/models.py`, `services.py`, `situacao.py`, telas e testes. O recorte usa a porta de ausência. Mudança de gravado exportado exigiria `!` próprio. Dependência direta das vivas listadas [nao verificado]. `app/docs/LEIS.md:852`, `app/docs/RELATO.md:17456`, `app/docs/RELATO.md:17459`, `app/docs/RELATO.md:17460`, `app/docs/GRADE-MESTRA.md:1817`, `app/ferias/models.py:388`, `CLAUDE.md:193`

### 8. HJ-093

- **(0)–(1)** Absorvida pela **JUSTIFICATIVA-PAGA-O-PERIODO**, após HJ-090, que já pousou. A pergunta `#50873` viva com resposta sem veredito segue O168. Cabe recusa motivada do admin. `isento_ponto` é cadastro. Para a folha, o caminho já passa datas justificadas ao motor, que tem ramo de abono para dia sem trabalho contado. Os `0` minutos realizados da célula e a saída às 18:59, por si, deixam o valor pago [nao verificado]. `app/docs/BACKLOG.md:816`, `app/docs/BACKLOG.md:2336`, `app/docs/LEIS.md:142`, `app/docs/CORTES.md:651`, `app/chamados/services/validacao.py:1073`, `app/core/constants.py:13`, `app/ponto/services/fechamento.py:913`, `app/ponto/services/fechamento.py:977`, `app/ponto/motor_calculo_v2.py:3023`
- **(2)–(5)** Em 13/12, 24 dias de 22 colabs no recorte `out/emp2`. Entrega [nao verificado]. Delta de abono, falta e DSR [nao medido]. Sonda por `grade_da_celula`, ata e `calcular_mes` em memória, filtrando justificativa aprovada `esqueci_saida` sem saída informada. Comparar o resultado com `DiaPago` e o mensal, incluindo K6. O corte manda completar até o previsto, sem criar falta ou perda de DSR. Usar recusa/cadastro para o caso humano. Para a classe de folha, uma passagem de medida e, se confirmada, uma volta proposta na dona, em `ponto/services/dia_pago.py`, `fechamento.py` e testes, conforme a origem provada. A atribuição do dia vem da DIA. A medida precisa das fotos diária e mensal, o ponto de contato com O196. Motor e gravado exportado exigem `!` de escopo próprio. `app/docs/BACKLOG.md:816`, `app/docs/BACKLOG.md:1663`, `app/docs/BACKLOG.md:2570`, `app/docs/CORTES.md:693`, `app/escala/services/leitor_celula.py:494`, `app/ponto/motor_calculo_v2.py:2653`, `app/ponto/services/dia_pago.py:621`, `app/folha/export.py:670`, `CLAUDE.md:123`, `CLAUDE.md:193`

### 9. E4C-F1-B2b-PORTAS-HUMANAS

- **(0)–(1)** Viva como fatia da B2b, registrada em 24/11 com corte para as seis portas e ordem CLASSE-D → F8 → B2b. O K6 pelo dia do fato já existe na materialização. Recusar e conferir ainda têm caminhos que gravam sem a guarda comum. Aceitar folga barra a ausência de dia, mas pode carimbar folga preexistente antes da guarda. O app usa C6, e `resposta_tardia` já sabe encaminhar à Pauta em seu recorte atual. `app/docs/BACKLOG.md:846`, `app/docs/BACKLOG.md:847`, `app/docs/PROMPTS.md:2870`, `app/chamados/services/materializacao.py:872`, `app/chamados/services/validacao.py:1031`, `app/chamados/services/validacao.py:1151`, `app/chamados/services/acoes_disputa.py:545`, `app/chamados/services/acoes_disputa.py:557`, `app/chamados/services/pergunta_no_app.py:46`, `app/chamados/services/resposta_tardia.py:53`
- **(2)** Em 24/11, 3.056 perguntas vivas da 09 e 79 respostas pós-TXT. Colabs, dias e minutos [nao medido]. Sonda por `consulta_do_app`, `competencia_do_fato` e `competencia_entregue(registro=True)`, comparando a hora da resposta com a do TXT vigente. Contar à parte sem dia, TXT vigente, trancada, holerite publicado e guarda. Conferir minutos pelo gravado diário. `app/docs/BACKLOG.md:847`, `app/chamados/services/pergunta_no_app.py:73`, `app/chamados/services/materializacao.py:872`, `app/folha/export.py:670`, `app/ponto/services/fechamento.py:2043`, `app/ponto/models.py:286`
- **(3)–(5)** Usar porta administrativa, lista do app e Pauta DP. **O corte mais recente da O121 rege o ato novo do admin:** TXT sozinho em mês não trancado deixa de ser veto, com as guardas de tranca, holerite próprio e `GUARDA_COMPETENCIA` preservadas. Aplicar o recorte da B2b de lista/tardia no app e conferir as portas do admin com O121, especialmente o aceite de folga, e com RESOLVER-F1 no caminho compartilhado. Proposta de até duas voltas na B2b, uma de portas/tela e uma de app/Pauta, em `validacao.py`, `materializacao.py`, `acoes_disputa.py`, `pergunta_no_app.py`, `resposta_tardia.py`, partial e testes. O recorte de guarda e encaminhamento dispensa motor ou mudança de escala/vínculo. O `!` da O121 só cobre o gravado daquela pessoa no ato autorizado. `app/docs/PROMPTS.md:2870`, `app/docs/CORTES.md:996`, `app/docs/CORTES.md:1001`, `app/docs/CORTES.md:1004`, `app/docs/BACKLOG.md:1415`, `app/ponto/services/veredito_celula.py:328`, `app/chamados/services/resposta_tardia.py:62`, `CLAUDE.md:193`

### 10. ESCRITOR-UNICO-DE-CHAMADO

- **(0)–(1)** Obra existente, E2 reaberto em 24/11. A-TELA já pousou. O gerador marca `orfa_regeneracao`, e `reconciliar_grade` já retira o contexto nos ramos cabíveis e preserva fio com resposta viva. O saldo estrutural está na ligação com o lastro: `marcos_inexistentes` já é julgado, mas o fecho por marco pula casos em que `marcos_acesos` não é `True`. `app/docs/BACKLOG.md:854`, `app/docs/BACKLOG.md:2157`, `app/docs/PROMPTS.md:2886`, `app/ponto/management/commands/gerar_celulas.py:257`, `app/ponto/management/commands/reconciliar_grade.py:448`, `app/ponto/management/commands/reconciliar_grade.py:455`, `app/chamados/models.py:1381`, `app/ponto/services/lastro.py:489`
- **(2)** Em 24/11, seis chamados em cinco colabs na amostra registrada, com `marcos_inexistentes=True` e `marcos_acesos=None`. A função de oferta do Resolver devolveu um de seis. Dois casos da classe estão nas comps. 11 e 12. Dias distintos da frota, saldo atual e minutos por competência [nao medido]. Sonda de `fila_de_orfas` → juízes do lastro, C6 e `pode_executar_csf`, cruzando dia forte, K6 e `DiaPago`. Contar quem ainda tem marco extinto e classificar a causa no universo inteiro. `app/docs/RELATO.md:16430`, `app/docs/RELATO.md:16433`, `app/escala/services/regeneracao.py:158`, `app/ponto/services/lastro.py:100`, `app/ponto/services/lastro.py:180`, `app/ponto/supra_juiz.py:678`, `app/folha/export.py:670`
- **(3)–(5)** O corte já encaminha `36687` à porta do admin, `37336/35243/34070` à mesa do admin e `40589/40588` à classe de regeneração. Remedir primeiro. Se a entrada sustentar construção, retomar **uma volta, a volta 2**, em `cartorio.py`, `lastro.py`, no consumidor `chamados/reconciliador.py` se necessário e nos testes. A classe usa o dia e a célula existentes. RESOLVER-F1 e O121 entram se o saldo confirmado estiver na porta humana. O recorte do E2 dispensa juiz novo, motor, gravado exportado e edição de escala/vínculo. Se a frota confirmar menos de dez colabs sem dinheiro errado exportado, vale a saída existente da entrada. `app/docs/RELATO.md:16425`, `app/docs/RELATO.md:16429`, `app/docs/RELATO.md:16437`, `app/chamados/reconciliador.py:1802`, `app/docs/BACKLOG.md:2586`, `CLAUDE.md:263`

### 11. CHAMADO-PRESO-CLASSE-PORTAS-2611

- **(0)–(1)** Viva só como fatia do **ESCRITOR-UNICO-DE-CHAMADO**, com saldo medido, conforme a entrada de 23/12 do anexo. A cópia registra a auditoria de 26/11. Hoje `Corrigir` confere o resultado do plantio antes de anunciar sucesso. `Validar` chama a materialização e `Resolver` usa a simulação da porta do dia. A reprodução atual dos quatro sintomas da auditoria [nao verificado]. `x_1_linhas.md` (`app/docs/BACKLOG.md:855`), `app/docs/BACKLOG.md:855`, `app/docs/PROMPTS.md:3023`, `app/chamados/services/acoes_disputa.py:450`, `app/chamados/services/acoes_disputa.py:465`, `app/chamados/services/validacao.py:815`, `app/ponto/services/veredito_celula.py:388`
- **(2)–(5)** São os mesmos seis chamados, sem somar à medida do E2. Em 26/11 constavam sucesso sem alteração, duas marcações criadas, validação sem materialização e Resolver fechando sem batida. Delta atual de colabs, dias e minutos [nao medido]. Sonda pela trilha das portas, C6 e K6, comparando a previsão de `simular_trabalhou` com batidas e `DiaPago` já gravados, sem executar a porta. A mesa do admin já existe. O anexo mantém os casos fora da supervisão até a cura. Proposta de uma volta conjunta com o E2 para o saldo confirmado, nos ramos de `acoes_disputa.py`, `validacao.py` ou `veredito_celula.py` que a leitura provar. O ramo do Resolver compartilha RESOLVER-F1. Reprocessar gravado exportado ou mudar escala/vínculo exigiria `!`. `x_1_linhas.md` (`app/docs/BACKLOG.md:855`), `app/docs/RELATO.md:16430`, `app/docs/RELATO.md:16437`, `app/ponto/services/veredito_celula.py:388`, `app/docs/BACKLOG.md:2586`, `CLAUDE.md:193`

### 12. SILENCIO-VENCIDO-VOLTA

- **(0)–(1)** Viva como fatia da **QUARENTENA-DO-COLAB**. A cópia registra a interrupção e o pouso conjunto. O anexo de 23/12 manda remedir depois da K1. `qs_na_fila` já admite o vencido. `particionar_verbos` ainda o rotula `HISTORICO`, que a lista padrão oculta, 

[truncado em 20000 de 24778 caracteres]

## 24/12 00:45 · sessao 5d327d276db8 · - · - · origem=Ronald (tmux)

### HJ-093 — FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO

- **(0–1)** Absorvida em 13/12, sem obra independente. A pergunta respondida segue viva corretamente quando a decisão humana ainda falta e a resposta não concorda com o marco aceso. A recusa fundamentada já tem porta. O DP pode corrigir `isento_ponto` no cadastro. O valor efetivamente pago no caso [nao verificado]. `app/docs/BACKLOG.md:816`, `app/docs/RELATO.md:10082`, `app/chamados/juizes.py:1595`, `app/chamados/services/validacao.py:1017`, `app/colaboradores/services/colaborador.py:46`.
- **(2–3)** Em 13/12, 24 dias de 22 colabs da emp2. Na célula citada, zero realizado, três marcos dispensados e uma saída às 18:59. Minutos e estado de entrega [nao medido] [nao verificado]. A grade marca a justificativa sem mudar o tipo do dia, a ata dispensa as lâmpadas e o motor recebe `datas_justificadas` e só abona o dia sem trabalho computado. Sonda só leitura pela justificativa aprovada do tipo causal, ata e `soma_da_competencia`, comparando abono, falta e DSR com a regra do corte e separando K6 por competência. Porta do admin e cadastro resolvem os casos humanos. `app/docs/BACKLOG.md:816`, `app/escala/utils.py:1386`, `app/ponto/services/cartorio.py:860`, `app/ponto/services/fechamento.py:913`, `app/ponto/motor_calculo_v2.py:3023`, `app/ponto/services/dia_pago.py:621`, `app/folha/export.py:670`, `app/docs/CORTES.md:693`.
- **(4–5)** Consome a atribuição da jornada da DIA e as duas testemunhas, mensal e diária, cuja foto a O196 vai completar. Sugestão de uma volta de medida e uma de correção na dona, com `fechamento.py`, `dia_pago.py`, leitor da célula e, se exigido pelo DIFF, `motor_calculo_v2.py` sob `!` de escopo comprovado. O corte antigo concedeu `!` para um leitor específico. A lei posterior cobre expressamente esquecimento sem saída informada, paga até completar o previsto e exige zero faltas ou DSR perdidos a mais e exportada intacta. `app/ponto/motor_calculo_v2.py:3909`, `app/docs/BACKLOG.md:1663`, `app/docs/BACKLOG.md:2570`, `app/docs/CORTES.md:631`, `app/docs/CORTES.md:693`.

### E4C-F1-B2b-PORTAS-HUMANAS — FATIA DE E4C-F1-B2b

- **(0–1)** Viva na B2b e registrada desde 24/11. O corte já existe. `competencia_do_fato` resolve K6 no dia do fato. Recusar e conferir data ainda podem escrever pelo caminho que carece dessa guarda comum. Aceitar folga veta sem data, mas pode carimbar a folga já declarada antes do pré-cheque. O app filtra trancada via C6. A porta de resposta tardia atual encaminha texto livre de chamado encerrado à Pauta. `app/docs/BACKLOG.md:846`, `app/docs/PROMPTS.md:2870`, `app/docs/RELATO.md:10855`, `app/chamados/services/materializacao.py:872`, `app/chamados/services/validacao.py:1031`, `app/chamados/services/validacao.py:1151`, `app/chamados/services/validacao.py:545`, `app/chamados/services/validacao.py:557`, `app/chamados/services/pergunta_no_app.py:46`, `app/chamados/juizes.py:1603`, `app/chamados/services/resposta_tardia.py:31`.
- **(2–3)** Em 24/11, 3.056 perguntas vivas na comp. 09 e 79 respostas após TXT. Colabs, dias e minutos [nao medido]. Sonda compara C6 e `consulta_do_app` com `competencia_do_fato` e `competencia_entregue(registro=True)`, cruzando o carimbo da resposta e o do TXT vigente. Deduplica por colab/dia e lê `DiaPago` para o impacto. Cabe nas portas existentes, nos botões da tela e na Pauta DP. `app/docs/BACKLOG.md:847`, `app/chamados/services/pergunta_no_app.py:73`, `app/chamados/services/materializacao.py:872`, `app/folha/export.py:670`, `app/ponto/services/dia_pago.py:621`, `app/templates/chamados/partials/modal_fio.html:332`, `app/chamados/services/resposta_tardia.py:58`.
- **(4–5)** A sequência é CLASSE-D → F8 → B2b. A RESOLVER-F1 chama as portas de devolver/corrigir. O121 compartilha o aceite e o contexto de entrega, com fatia viva recortada à latência do calendário. Sugestão de duas voltas na B2b, primeiro portas e tela, depois app e resposta tardia, em `validacao.py`, `materializacao.py` pelo helper existente, `acoes_disputa.py`, `pergunta_no_app.py`, `resposta_tardia.py`, templates e testes. O `!` de 24/11 autoriza o fluxo descrito e proíbe intervenção em exportada. A proposta lê K6 e usa a porta de Pauta. `app/docs/PROMPTS.md:2870`, `app/ponto/services/veredito_celula.py:328`, `app/docs/BACKLOG.md:2586`, `app/docs/BACKLOG.md:1415`.

### ESCRITOR-UNICO-DE-CHAMADO — OBRA existente

- **(0–1)** Viva, E2 reaberto em 24/11. A-TELA consta no ar em `4bac7b0f9`, removendo o bloqueio registrado para a volta 2. A marca é escrita na regeneração e retirada pela porta nos dois ramos de relavra. A premissa já reconhece marco inexistente. O consumidor de lastro pula quando `marcos_acesos` não é `True`, inclusive marco extinto retornando `None`, e o CSF resguarda pergunta viva e a órfã da regeneração. `app/docs/BACKLOG.md:854`, `app/docs/BACKLOG.md:2157`, `app/docs/RELATO.md:16425`, `app/ponto/management/commands/gerar_celulas.py:257`, `app/ponto/management/commands/reconciliar_grade.py:448`, `app/ponto/management/commands/reconciliar_grade.py:467`, `app/chamados/models.py:1387`, `app/ponto/services/lastro.py:482`, `app/ponto/supra_juiz.py:711`.
- **(2–3)** Sombra de 24/11 10:50, seis chamados com `marcos_inexistentes=True` e `marcos_acesos=None`. Às 11:1x, a tela oferecia Resolver em 1/6. Colabs/dias por competência e minutos [nao medido]. Sonda diária pelo seletor `fila_de_orfas`, `lastro.marcos_inexistentes`, C6, `pode_executar_csf`, K6 e `classificar_export` com linhas diárias. A saída de 36687 é clique humano, 37336/35243/34070 é mesa do admin e 40589/40588 são a classe. `app/docs/RELATO.md:16429`, `app/docs/RELATO.md:16430`, `app/docs/RELATO.md:16433`, `app/escala/services/regeneracao.py:158`, `app/ponto/services/lastro.py:100`, `app/ponto/supra_juiz.py:807`, `app/folha/export.py:881`.
- **(4–5)** O núcleo usa dia do fato e lastro já existentes. A saída manual cruza a RESOLVER-F1. Retomar a volta 2 documentada, sob saldo medido, em `cartorio.py`, `lastro.py` e consumidor em `chamados/reconciliador.py` apenas se necessário. Preservar os gates de C6 e entrega, sem motor, mudança de dado de escala/vínculo ou exportada. `app/ponto/services/lastro.py:469`, `app/chamados/reconciliador.py:1802`, `app/docs/BACKLOG.md:2586`, `app/docs/RELATO.md:16423`, `app/docs/RELATO.md:16425`, `app/docs/PROMPTS.md:2877`.

### CHAMADO-PRESO-CLASSE-PORTAS-2611 — FATIA DE ESCRITOR-UNICO-DE-CHAMADO

- **(0–1)** Viva como fatia condicionada ao saldo medido no anexo de 23/12. A cópia registra a auditoria de 26/11 e os seis mesmos chamados. Hoje, Corrigir verifica o resultado da gravação antes de retornar sucesso. Validar ainda vai à materialização, e Resolver simula o trabalho e tem ramo de dia já completo sem marca nova. Reprodução atual dos quatro sintomas [nao verificado]. `x_1_linhas.md` (`app/docs/BACKLOG.md:855`), `app/docs/PROMPTS.md:3023`, `app/chamados/services/acoes_disputa.py:465`, `app/chamados/services/validacao.py:815`, `app/ponto/services/veredito_celula.py:545`.
- **(2–3)** Seis chamados registrados em 26/11, sem somar aos seis de 24/11. Colabs, dias e minutos por competência [nao medido]. Sonda a mesma classe usando C6, K6, ata, decisões, batidas materializadas e `DiaPago`, confrontando a promessa da porta com o fato persistido. Para 40588, a sonda de 28/11 individualiza regeneração que suprimiu o intervalo e deixou perguntas anteriores à troca. Destinos já cortados da mesa/classe, sem repasse à supervisão antes da cura. `app/docs/BACKLOG.md:855`, `app/docs/BACKLOG.md:2930`, `app/docs/PROMPTS.md:2881`, `app/chamados/juizes.py:1595`, `app/folha/export.py:670`, `app/ponto/services/dia_pago.py:621`.
- **(4–5)** Juntar uma volta curta de saldo à volta 2 da dona. Se o saldo de Resolver persistir, a alteração da porta é da RESOLVER-F1 por compartilhar simulação e escrita do veredito. Conferir `acoes_disputa.py`, `validacao.py`, `veredito_celula.py` e o caminho E2 já citado. O escopo proposto usa somente os leitores e as portas existentes, com a proibição do corte para exportada e juiz novo. `app/docs/BACKLOG.md:854`, `app/docs/BACKLOG.md:2586`, `app/docs/PROMPTS.md:2877`, `app/chamados/services/acoes_disputa.py:465`, `app/ponto/services/veredito_celula.py:545`.

## 24/12 00:44 · sessao 8879eed30465 · - · - · origem=Ronald (tmux)

### DESLIGAR-LIQUIDA-TUDO — viva não, JA FAZ

- **(0)** O item (d) da O50 foi absorvido por DESLIGADO-PORTA-DO-CHAMADO. A fatia 1/2 está no ar desde 18/12, em `b4ba47a7c`. O passivo ficou na fatia 2/2, só registrada. `app/docs/BACKLOG.md:748,1524,2385`, `app/docs/PROMPTS.md:2223,3163,3994`, `app/docs/RELATO.md:14881`
- **(1)** A tela e o cron chamam `executar_desligamento`. A cascata seleciona perguntas vivas e respostas sem veredito, usa `VIA_DESLIGAMENTO` e fecha disputas e chamados alcançados. O corte posterior trocou o chamado novo de revisão pelo histórico informativo. O DP recebe aviso com link para o histórico, que mostra dia, pergunta e resposta. `app/colaboradores/views.py:369,1623`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`, `app/colaboradores/services/desligamento.py:225,237,251,266,274`, `app/chamados/models.py:3744`, `app/templates/colaboradores/partials/painel_vinculo.html:66`, `app/docs/PROMPTS.md:3163`, `app/colaboradores/tests/test_desligamento_liquida_fio.py:54,280`
- **(2)** Em 18/12 11:47, o RELATO registrou 415 chamados vivos de 202 desligados, sendo 244 abertos/em análise de 63 colabs e 171 registros de revisão. Os 48 chamados de 10 colabs eram o recorte emp2, comp. 11. Em 20/12 00:22, registrou 0 nascidos vivos para desligados desde o pouso, em controle de 409 chamados. Dias e minutos por competência [nao medido]. A sonda mínima usa o dry de `reparar_passivo_desligamento` e `universo_da_liquidacao`. Cruza data do fato da pergunta/âncora com `janela_atual` da empresa, separa registro informativo e dia ausente, conta colabs e colab-dias e cruza minutos lavrados com a lista de retenção, sem executar a cascata. `app/docs/RELATO.md:14883,2700,2708`, `app/chamados/management/commands/reparar_passivo_desligamento.py:24,37,48`, `app/ponto/janelas.py:72`, `app/folha/fora_da_folha.py:129`
- **(3)–(5)** Saída já existente no histórico/aviso do DP. O passivo permanece dry, com `--apply` recusado. Zero voltas de construção para esta entrada. A porta atual toca vínculo, portanto uma expansão que mude o dado exige `!`; o aval posterior também veda tocar exportação, motor e batida. Sem dependência de um novo juiz das obras listadas para consultar o passivo. `app/colaboradores/services/desligamento.py:233,267,269,274`, `app/chamados/management/commands/reparar_passivo_desligamento.py:24`, `app/docs/PROMPTS.md:3994`, `CLAUDE.md:123,130,275`

### RC1-3-FRACAO-14 — viva não, FECHAR

- **(0)–(1)** Baixada em 12/12 às 21:32. O texto atual diz até três frações, uma com 14 dias ou mais. `AgendamentoFerias.clean` chama `violacoes_de_fracionamento`; a porta de agendar lê esse `clean` e o teste verifica texto e fronteira. O piso de cinco segue na FRAC5. `app/docs/BACKLOG.md:778`, `app/docs/RELATO.md:9223`, `app/templates/ferias/agendar.html:10`, `app/ferias/models.py:264,357`, `app/ferias/services.py:321`, `app/ferias/views.py:246,315`, `app/ferias/test_frac5_texto_agendar.py:35,41,49`, `app/docs/LEIS.md:407,415`, `app/docs/CORTES.md:655,663`, `app/docs/PROMPTS.md:2290`
- **(2)–(5)** O corte de 14/11 registra 5 agendamentos e 0 fração abaixo de cinco, outra pergunta. Exposição ao texto antigo por competência [nao medido]. Para quantificar a classe, comparar `checar_fracionamento` com o critério da frase antiga em memórias de agendamentos, tomando `20+10` como fronteira demonstrada; contar colabs e dias por competência em `janela_atual` e conferir minutos lavrados via `DiaPago` quando disponíveis. O aviso já existe na tela. Zero voltas, nenhum arquivo a tocar e nenhum juiz compartilhado exigido pela baixa textual. `app/docs/CORTES.md:663`, `app/ferias/services.py:321`, `app/ferias/test_frac5_texto_agendar.py:41`, `app/ponto/janelas.py:72`, `app/ponto/models.py:286`, `app/docs/RELATO.md:9223`

### CAL09-FILA — viva sim, FATIA DE DIA-DA-BATIDA-JUIZ-UNICO

- **(0)–(1)** CAL09 pousou. Este saldo continua para a próxima obra do serviço de calendário. As chaves ainda são produzidas em `calendario.py:966–967`; o partial hoje usa `dia.batidas`/`dia.retratadas` e o teste cobre saída isolada. O comentário ainda generaliza “cauda do turno da véspera”: `_data_do_turno` mantém a data local sem turno anterior que cruza a meia-noite, ou se a saída órfã fica fora do envelope. `app/docs/BACKLOG.md:803`, `app/docs/RELATO-ARQUIVO.md:46101`, `app/colaboradores/services/calendario.py:874,955,966`, `app/templates/colaboradores/partials/_calendario_grade.html:131,136`, `app/ponto/turnos.py:292,300,319`, `app/colaboradores/tests/test_cal09_dia_so_com_saidas.py:43`
- **(2)–(5)** [nao medido] em frota. Sonda `contexto_calendario` e sua `CargaDaJanela` em janelas da empresa, por classe só `S` e sem retratadas, separando dia civil e dia atribuído pelo juiz. Contar colabs e colab-dias por competência e confrontar o mesmo gravado via `rubricas_do_dia`, sinalizando ausência de lavratura. Saída visual já coberta. Proposta de uma volta junto da dona do juiz, coordenada com O121, que mexe no carregamento de turnos, e RESOLVER-F1, que usa a mesma carga. Censo de leitores e retirada pela L-111, com `calendario.py`, partial e teste de caracterização; sem necessidade de alterar `turnos.py`, motor, exportado, escala ou vínculo. `app/colaboradores/services/calendario.py:365,425,432,446,867`, `app/ponto/janelas.py:72`, `app/ponto/services/dia_pago.py:994`, `app/docs/RELATO.md:6`, `app/docs/LEIS.md:139`, `app/colaboradores/tests/test_calendario_caracterizacao.py:28`, `CLAUDE.md:275,278`

### FRAC5-MINIMO-5 — viva sim, ESPERA !

- **(0)–(1)** Correção guardada em `b7d6b6aed`, sem aval de pouso, confirmada na GRADE. O juiz atual aceita `[14,2]`; a remarcação passa pelo escritor sem `clean`, e aprovação chama `full_clean` com aviso se a materialização falhar. A correção humana de datas tem aviso para não congelar lançamento errado. `app/docs/BACKLOG.md:804,806`, `app/docs/GRADE-MESTRA.md:1817`, `app/docs/CORTES.md:663`, `app/ferias/models.py:264,374`, `app/ferias/test_frac5_texto_agendar.py:49`, `app/ferias/services.py:758,765,802`, `app/ferias/views.py:519`
- **(2)** O corte de 14/11 registra 5 agendamentos e 0 fração <5. FRAC5-FILA registrou 40 colabs e 0 fração irregular no recorte em 13/12 23:42. Estoque histórico, dias e minutos por competência [nao medido]. Sonda lê períodos e agendamentos agendados/em gozo/concluídos, inclui histórico e compara `violacoes_de_fracionamento` com a classe aceita hoje que tem fração abaixo de cinco. Separa erro de quantidade ou ausência de fração >=14. Intersecta dias de cada fração com janelas da empresa e cruza a ausência pela FK e os minutos abonados em `DiaPago`. Sem política nova decidida, isso mede exposição do gravado; delta da mudança [nao medido]. `app/docs/CORTES.md:663`, `app/docs/BACKLOG.md:805–806`, `app/ferias/models.py:357,388,429`, `app/ferias/situacao.py:115`, `app/ponto/janelas.py:72`, `app/ponto/models.py:354`
- **(3)–(5)** Cabe aviso e lista ao DP no fluxo existente. O mínimo está registrado na lei material; **lei falta** para decidir o novo pouso e o efeito operacional nas portas. Candidatas registradas: manter aviso e correção guardada ou autorizar recusa ao criar/remarcar e aviso de aprovação sem agendamento. Zero voltas autorizadas. Se houver corte após a medida, teto proposto de duas voltas, primeiro concentrando juiz, portas, aviso e testes em `ferias/models.py`, `services.py`, `situacao.py` e telas; segunda para histórico e DIFF. Sem dependência direta identificada das vivas citadas e sem mudança direta em motor, escala ou vínculo. A ausência materializada alimenta folha, portanto qualquer intervenção no gravado/exportado exigiria aval próprio. `app/docs/LEIS.md:852`, `app/docs/RELATO.md:17456–17462`, `app/docs/BACKLOG.md:805–806`, `app/ferias/models.py:388`, `CLAUDE.md:123,130,271,278`

## 24/12 00:44 · sessao a44693c23841 · - · - · origem=Ronald (tmux)

**E3-RESTO-R2 — JA FAZ, sem nova volta.** A baixa formal da linha `BACKLOG.md:779` está [nao verificado]. O corte das 15:37 de 14/11 responde à pergunta pela L-129 e substitui a exclusão de P13/P14/P19. O corte das 16:16 exige ação alcançável. A tarefa do dia exige uma ação `RESPONDER` disponível no app, dá precedência ao colab e publica o fio único que a Folha lê. A escada de `juizes.py` segue para os verbos residuais. A tela já oferece o caminho do colab ou do admin. RESOLVER-F1 compartilha a oferta lida pela tarefa, sem motivo demonstrado para abrir R2. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:667`, `app/docs/CORTES.md:669`, `app/docs/PROMPTS.md:2292`, `app/chamados/services/tarefa_do_dia.py:805`, `app/chamados/services/tarefa_do_dia.py:829`, `app/chamados/services/tarefa_do_dia.py:852`, `app/chamados/services/tarefa_do_dia.py:891`, `app/chamados/juizes.py:1894`, `app/folha/fora_da_folha.py:70`, `app/folha/fora_da_folha.py:322`, `app/docs/BACKLOG.md:2586`.

O censo congelado em 12/11 23:48Z registrou 120 colab-dias, seis divergências fora dos quatro estados e zero P14/P19 na frota medida. Na comparação da Folha a direção histórica dos 120 era admin→colab, enquanto a candidata de escada antiga dava colab→admin na tarefa. A remedida v10 de 14/11 às 21:23 registrou 682 mudanças de fio no universo de 3.307 colab-dias e 728 colabs e TXT idêntico em 7/7 comparações de exportadas. O mero total v10 não mede o saldo R2. Sonda SELECT de `diff_e3_sombra`, `dias_que_seguram` e `porta_da_tarefa` para comparar fio, porta e retenção por colab-dia na competência da empresa, com `competencia_entregue` e o delta entre minutos lavrados. Cruzamento nominal e minutos específicos do R2 [nao medido]. `app/docs/RELATO-ARQUIVO.md:46080`, `app/docs/RELATO-ARQUIVO.md:46067`, `app/docs/RELATO-ARQUIVO.md:45980`, `app/chamados/management/commands/diff_e3_sombra.py:30`, `app/chamados/management/commands/diff_e3_sombra.py:46`, `app/folha/fora_da_folha.py:130`, `app/ponto/services/fechamento.py:2010`, `app/folha/export.py:670`.

**E3-RESTO-I3a — JA FAZ, absorvida, zero voltas.** O universo é `Empresa.ativa=True`, incluindo diagnóstico, usando a janela de cada empresa. O DRY do comando já põe a unidade e o universo em texto, com teste. Parte 1 da API-RETIDOS-ROTULO absorveu e pôs no ar o texto do furo em 16/12. Sonda pela função `medir` sem `--apply`, separando o subconjunto diagnóstico no universo do contador e agrupando célula, colab, data e minutos da ata por competência. O efeito específico do diagnóstico [nao medido]. Os números históricos de O66 no docstring são da contagem de furo, com 99 células de 34 colabs na 09 e 13 de 13 na aberta em 27/09. A saída já é a do comando. Outra política de universo pede corte. `app/docs/BACKLOG.md:780`, `app/docs/BACKLOG.md:817`, `app/docs/RELATO.md:10312`, `app/docs/RELATO.md:10522`, `app/docs/RELATO.md:10434`, `app/chamados/services/furo_sem_canal.py:24`, `app/chamados/services/furo_sem_canal.py:44`, `app/chamados/services/furo_sem_canal.py:61`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:33`, `app/chamados/tests/test_lavrar_furo_sem_canal_rotulos.py:13`, `app/escala/services/leitor_celula.py:559`.

**E3-RESTO-I3b — JA FAZ, absorvida, zero voltas.** O Vigia declara dias e discrimina por colab-dia. A Folha leva datas por colab com motivo. O furo declara células, um colaborador num dia, sobre células existentes `furo`/`cobrado`. O rótulo do furo pousou com I3a. Sonda em `censo_alcance` para causa/detalhe `sem_celula`, em `motivos_retencao_celula(com_dias=True)` para datas desse motivo e em `medir` para PKs do furo, com contagens distintas e cruzamento por competência. A Folha também usa o motivo para célula sem veredito. Sem ata, os minutos ficam desconhecidos. Delta de população ou minutos [nao medido]. A saída já são os três leitores. Unidade comum é outro corte, conforme a própria decisão. `app/docs/BACKLOG.md:781`, `app/docs/RELATO.md:10312`, `app/docs/RELATO.md:10434`, `app/chamados/services/vigia_fio.py:524`, `app/chamados/services/vigia_fio.py:676`, `app/chamados/services/vigia_fio.py:718`, `app/folha/export.py:1352`, `app/folha/export.py:1474`, `app/folha/fora_da_folha.py:288`, `app/chamados/services/furo_sem_canal.py:76`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:33`.

**SILENCIO-VENCIDO-VOLTA — viva como FATIA DE QUARENTENA-DO-COLAB.** A entrada de 23/12 no anexo `x_1_linhas.md`, com referência `app/docs/BACKLOG.md:928`, manda remedir depois da K1. O snapshot local registra interrompida e pouso junto da Quarentena. O juiz da fila já admite o vencido, mas `particionar_verbos` dá `HISTORICO`, que a lista padrão esconde, e a lista do colab exige `silenciado_ate IS NULL`. O corte manda a volta pelo juiz na fila, na pílula e no card. A saída é a própria fila/lista, com a quarentena por período como dependência e o dia forte do chamado já servido pelo juiz de dia. Uma volta de leitura para remedir e uma volta de construção proposta na dona, se restarem afetados, em `painel.py`, `verbos.py`, `janela_colab.py` e regressão. O corte preserva espelho, Folha e TXT, e o escopo proposto é de leitores. `app/docs/LEIS.md:98`, `app/docs/LEIS.md:376`, `app/docs/CORTES.md:613`, `app/docs/CORTES.md:626`, `app/docs/PROMPTS.md:1582`, `app/docs/PROMPTS.md:2177`, `app/chamados/services/painel.py:158`, `app/chamados/services/painel.py:328`, `app/chamados/services/verbos.py:48`, `app/chamados/services/janela_colab.py:66`, `app/chamados/juizes.py:90`.

Sonda SELECT com o mesmo instante para comparar IDs do `qs_na_fila` em `COBRANCA` com `silenciado_ate` vencido contra a lista visível ao admin e ao colab, aplicando o recorte da quarentena após K1. Agrupar colabs e dias do juiz por competência e segregar dias sem data forte. Associar minutos lavrados quando houver célula, distinguindo contexto de diferença de cálculo. Em 28/10 às 07:22, 2.957 contra 2.935, sendo 12 vencidos omitidos e 34 silenciados sem verbo exibidos, com 13/34 recortes divergentes. O relato da sombra registra oito itens de isentos em seis colabs e TXT idêntico em seis recortes empresa×competência. Saldo atual, colabs/dias totais por competência e minutos [nao medido]. `app/docs/BACKLOG.md:928`, `app/docs/RELATO-ARQUIVO.md:49220`, `app/chamados/services/painel.py:189`, `app/chamados/juizes.py:90`, `app/ponto/services/fechamento.py:2010`, `app/escala/services/leitor_celula.py:559`.

## 24/12 00:42 · sessao 34634468d895 · O121 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: encerrar a cura sem pouso | onde: app/escala/alimentacao.py:90

- **Bloqueio 1 — regressão na porta do calendário.** `modo=custom` aceita `9999-12-10`. Com vínculo ativo, as duas leituras somam 30 dias ao fim e levantam `OverflowError` antes da consulta. O arredondamento anterior chegava a `9999-12-31`. `app/colaboradores/views.py:2146`, `app/colaboradores/services/calendario.py:406`, `app/colaboradores/services/calendario.py:731`, `app/ponto/turnos.py:3460`, `app/escala/alimentacao.py:90`, `app/escala/alimentacao.py:105`.
- **Bloqueio 2 — escopo literal.** `x_1` também altera dois arquivos de apoio fora da lista expressa do contrato. Ambos adaptam dublês à nova função. A linha B023 da cópia só acrescenta a supressão e sua justificativa. A exclusividade dessa última mudança contra a ref guardada está [nao verificado]. `x_4_contrato.md:8`, `x_4_contrato.md:42`, `app/escala/tests/test_dia_batida_c1.py:193`, `app/ponto/tests/test_atela_pergunta_sem_par.py:248`, `app/ponto/tests/test_resolver_f1a_grade.py:162`, `x_7_aval.txt:1`, `CLAUDE.md:31`, `CLAUDE.md:166`.

**Paridade e cache.** O bloqueio de `x_5` fecha nas duas pontas. Em 02/12, 30/11 ganha de 09/12 por 2 a 7 dias. Em 30/12, 01/01 ganha de 21/12 por 2 a 9. As duas leituras dão folga. Havendo foto no mês do dia julgado, existe uma referência a até 30 dias, inclusive na véspera que a grade avalia. Ambas as fotos cobrem essa distância e o mesmo desempate. A célula conserva precedência. `app/ponto/tests/test_resolver_f1a_grade.py:91`, `app/ponto/tests/test_resolver_f1a_grade.py:98`, `app/escala/models.py:1237`, `app/escala/models.py:1430`, `app/escala/models.py:1502`.

**Os três chamadores pedem meses físicos diferentes em casos concretos.** Na abertura de 03–20/03/2027, ativo e histórico com carga podem trazer janeiro pela véspera de 02/03. Os gêmeos avulsos começam em fevereiro. A grade com carga pode usar a foto da abertura para candidatos de meses distintos, em qualquer ordem. A grade avulsa pede de D−1 a D, com margem. Cada dia verifica seu próprio mês antes de usar a foto. `janela_folgas` aplica a margem, `folgas_do_periodo` é o único dono do arredondamento e o cache usa o mês inicial arredondado na chave. `app/colaboradores/services/calendario.py:733`, `app/colaboradores/services/calendario.py:754`, `app/escala/utils.py:1593`, `app/ponto/turnos.py:3454`, `app/escala/alimentacao.py:104`, `app/ponto/tests/test_resolver_f1a_grade.py:105`, `app/ponto/tests/test_resolver_f1a_grade.py:127`.

**Campos e custo.** O Plano e o gerador escrevem `FolgaDia.data` e o vínculo, e o reparentamento altera o vínculo preservando a data. O carregador lê esse par. A porta da célula grava `escala_geradora_id`, que a A2 lê no dia da célula. O construtor fixa `ini`, `fim` e os vínculos. `folgas_foto` preenche e lê o próprio memo por vínculo. A fase usa a data civil cadastrada, e a folga lançada segue sua leitura própria por pessoa e data. A foto faz uma consulta por lote de IDs faltantes por chave, sem consulta por dia. O selo cobre 1, 5 e 31 candidatos. Em `x_2`, o recorte de vigência invertida ainda pode consultar por envelope distinto. `app/escala/folgas.py:332`, `app/escala/folgas.py:543`, `app/escala/folgas.py:743`, `app/ponto/portas/celula.py:364`, `app/ponto/precedencia.py:238`, `app/ponto/turnos.py:3330`, `app/ponto/turnos.py:3431`, `app/ponto/turnos.py:3461`, `app/core/tests/test_selo_performance.py:548`.

**Provas e fila.** M1–M4 mordem pelo valor de trabalho/folga ou pelo previsto da A2, além das asserções de limites. O placar fornecido registra 21.580 testes verdes no hash pedido. A sonda anterior tinha célula nos 1.331 dias dos ciclos pertinentes. Efeito da nova volta na frota, Ruff e checagens de patch [nao verificado]. `x_3_placar.txt:4`, `x_3_placar.txt:10`, `x_4_medida.md:58`. [nao verificado]

- **Ponto/Folha, App, Operações e diagnóstico de Escala:** os leitores diretos sem margem mantêm o resultado preexistente. Pela porta `fatos_do_dia`, o caso de 02/12 ainda encontra só 09/12 e dá trabalho. O mesmo recorte sem margem segue no espelho, dia pago, app, painéis e comandos de censo e diff. A tela de fase já usa 31 dias. `app/ponto/precedencia.py:288`, `app/ponto/precedencia.py:397`, `app/ponto/services/espelho.py:1128`, `app/ponto/services/dia_pago.py:462`, `app/api/views.py:1539`, `app/core/views.py:397`, `app/core/services/painel_op.py:118`, `app/ponto/management/commands/censo_fase_12x36.py:176`, `app/ponto/management/commands/diff_espelho_alimentacao.py:101`, `app/escala/services/fase_na_tela.py:178`.
- **Desempenho da abertura:** custo sem candidatos e recortes de vínculos legados. `x_5_laudo_nome.md:47`, `app/ponto/turnos.py:3431`.
- **Selos da lentidão:** qualidade dos antigos M2/M10. `x_5_laudo_nome.md:47`.

## 24/12 00:40 · sessao 67e103d77d02 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

A P3 está na cópia para conferência do Code. Dos 11 pares do laudo, nove passaram ao limite ESMERIL‑V2. Os dois da abertura ficaram declarados porque a reabertura alcança a virada e os períodos da ata por outros caminhos. [Prova dos 11 pares](/tmp/tmp.xywQrRoI2g/r.md:7)

O censo passou a ver a competência na reabertura, as leituras do status pelo lote e `checar_fracionamento` como leitor de `AgendamentoFerias.clean`. A conferência estática encontrou 200 declarações, 17 pares no limite e saldo vazio no selo 1. [Pares revelados](/tmp/tmp.xywQrRoI2g/r.md:25) · [Verificações](/tmp/tmp.xywQrRoI2g/r.md:44) [nao verificado]

Os seis patches passaram em `git apply --check`. M1 redeclara um par do limite, M2 inscreve um par ausente do censo, M3 corta a ligação do auxiliar por nome único, M4 corta a ligação pelo construtor, M5 retira a chamada a `clean` e M6 perdoa uma aresta sem inscrição. [Patches e casos esperados](/tmp/tmp.xywQrRoI2g/r.md:56)

`git diff --check`, `ast.parse` e a busca por `__pycache__` passaram. O `unittest` parou no import de `django.core`, antes das asserções. RED, suíte e execução dos mutantes nas pistas [nao verificado]. [Saída local](/tmp/tmp.xywQrRoI2g/r.md:51) [nao verificado]

## 24/12 00:39 · sessao c1cb7d189311 · REV1-REVERSAO-11-12 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: pousar a fatia 2/2 | onde: bin/tests/test_reversao_o263.sh:351

1. **APPLY coberto.** O teste exige os dois `delete()` dentro de `atomic`, nenhuma inserção e nenhuma chamada de rollback. A conferência real compara as duas tabelas com a foto vazia, usando o `( [], [] )` devolvido pelo dublê. Persistência no banco [nao verificado]. `bin/tests/test_reversao_o263.sh:196–210,351–391`, `bin/restore_o263_comp10.py:122–176`.
2. **Alvo congelado.** O snapshot grava o alvo e preenche `sem_linha_hoje` com todos os seus IDs quando faltam mensais. O restore tira os IDs da foto. O teste simula o universo `[2, 3, 4]`, exige `[1, 2, 3]` nas leituras e exclusões, e falha se o restore chamar o universo. `bin/snapshot_o263_comp10.py:124–148`, `bin/restore_o263_comp10.py:60–77`, `bin/tests/test_reversao_o263.sh:351–384`.
3. **Fronteiras.** No caminho vazio, as únicas escritas do instrumento são os dois `delete()` observados pelo teste. `Colaborador` e `estado` fazem leituras com as travas indicadas no código. Efeitos indiretos dos deletes em banco [nao verificado]. `bin/restore_o263_comp10.py:73–77,146–169`, `bin/snapshot_o263_comp10.py:97–108`.
4. **`reset_mock` e regressão.** Sem argumentos, `reset_mock()` limpa o histórico e preserva retornos e efeitos configurados. Cada modo recebe sua própria sequência de leituras. Todas as asserções antigas foram preservadas, inclusive a ausência de `bulk_create`, agora exigida pela lista exata de chamadas. `x_1_delta.patch:25–35`, `bin/tests/test_reversao_o263.sh:134–154,359–391`.
5. **Proibição de uso.** É de conduta até o pouso. O código aceita as duas tabelas vazias se o alvo for válido e estiver todo em `sem_linha_hoje`. A recusa de alvo vazio e a guarda geral da competência seguem aplicáveis. `app/docs/BACKLOG.md:1780`, `bin/restore_o263_comp10.py:60–64,83–95`, `bin/snapshot_o263_comp10.py:111–121`.

**Placar.** Controle verde. RED saiu com host `5`; M1–M3 e M5, com host `1`. A pista passou nos seis casos. A causa exata de cada falha nesta rodada [nao verificado]. `x_3_placar.txt:1–6`. [nao verificado]

**Fila 1.** Registrar no BACKLOG o nome `comp10` nos instrumentos que já recebem mês e ano. O selo pedido está coberto, sem bloqueio pelo PRINCÍPIO. `app/docs/BACKLOG.md:1780`, `bin/snapshot_o263_comp10.py:157–171`, `bin/restore_o263_comp10.py:186–202`, `CLAUDE.md:166–174`.

## 24/12 00:27 · sessao 4d03116a37a8 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | escala do contrato assinado [nao verificado] | proximo: conferir e rodar a sonda | onde: app/escala/models.py:1007

```python
import sys


def sonda_lote_2():
    import json
    from collections import defaultdict
    from datetime import date, datetime, time, timedelta
    from decimal import Decimal
    from pathlib import PurePath
    from traceback import extract_tb

    from django.db import connection, transaction
    from django.db.models import Q
    from django.db.models.functions import Length
    from django.utils import timezone
    from django_tenants.utils import schema_context

    from colaboradores.models import Colaborador
    from core.models import LogAuditoria, ParametroSistema
    from core.regua_cct import REGUA_LEGAL, _aplicacao_vigente
    from escala.alimentacao import celulas_do_periodo, vinculo_do_dia
    from escala.models import EscalaColaborador, TipoEscala
    from escala.utils import minutos_previstos_do_dia
    from ponto.janelas import corte_da_empresa, janela_atual
    from ponto.juiz_batida import periodos_do_dia
    from ponto.models import Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, Justificativa
    from ponto.motor_calculo_v2 import (
        TOLERANCIA_CONFORMIDADE_DIA, TOLERANCIA_CONFORMIDADE_MIN,
        TOLERANCIA_HE_MIN_DIA, TOLERANCIA_INTRA_MIN,
    )
    from ponto.services.dia_pago import CAMPOS
    from ponto.services.he_pendente_lavrado import ler as ler_he_lavrada
    from ponto.turnos import (
        dia_das_batidas, dias_da_ausencia, dias_das_batidas_identificadas,
        marcacoes_cruas_por_dia,
    )

    casos = (
        (1023, "2026-11-06", "2026-11-06"),
        (879, "2026-10-16", "2026-10-18"),
        (211, "2026-09-03", "2026-09-04"),
        (789, "2026-10-11", "2026-10-11"),
        (428, "2026-09-25", "2026-09-25"),
        (507, "2026-10-02", "2026-10-02"),
    )
    um_dia = timedelta(days=1)
    tolerancias_cct = "tolerancia_marcacao_min tolerancia_dia_min"
    tolerancias_v2 = {
        "conformidade_por_ponta_min": TOLERANCIA_CONFORMIDADE_MIN,
        "conformidade_por_dia_min": TOLERANCIA_CONFORMIDADE_DIA,
        "he_por_dia_min": TOLERANCIA_HE_MIN_DIA,
        "intra_min": TOLERANCIA_INTRA_MIN,
    }

    def campos(obj, nomes):
        if obj is None:
            return None
        if isinstance(obj, dict):
            return {k: obj[k] for k in nomes.split() if k in obj}
        return {k: getattr(obj, k) for k in nomes.split()}

    def tamanho(valor):
        return len(valor) if isinstance(valor, str) else None

    def serializar(valor):
        if isinstance(valor, datetime):
            if timezone.is_aware(valor):
                valor = timezone.localtime(valor)
            return valor.isoformat(sep=" ", timespec="microseconds")
        if isinstance(valor, time):
            return valor.isoformat(timespec="microseconds")
        if isinstance(valor, date):
            return valor.isoformat()
        if isinstance(valor, Decimal):
            return str(valor)
        raise TypeError("Tipo nao previsto na saida da sonda")

    def erro_seguro(rotulo, exc):
        quadro = extract_tb(exc.__traceback__)[-1]
        causa = exc.__cause__
        sqlstate = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        print(
            f"ERRO {rotulo} {type(exc).__name__} "
            f"em {PurePath(quadro.filename).name}:{quadro.lineno} "
            f"sqlstate={sqlstate or '-'} mensagem_tamanho={len(str(exc))}"
        )

    def foto_auditoria(valor):
        if not isinstance(valor, dict):
            return None
        foto = campos(
            valor, "estado origem minutos revogada_em minutos_na_revogacao "
            "tipo status data data_fim hora_ini hora_fim veredito via status_dia"
        )
        foto.update({
            f"{k}_tamanho": tamanho(valor[k])
            for k in ("motivo", "revogada_motivo") if k in valor
        })
        return foto

    def trilha(modelo, ids):
        por_objeto = defaultdict(list)
        linhas = (LogAuditoria.objects.filter(modelo=modelo, objeto_id__in=ids)
                  .annotate(descricao_tamanho=Length("descricao"))
                  .order_by("criado_em", "pk")
                  .values("pk", "objeto_id", "acao", "criado_em", "descricao_tamanho",
                          "valor_antes", "valor_depois"))
        for linha in linhas:
            antes = linha.pop("valor_antes")
            depois = linha.pop("valor_depois")
            por_objeto[linha["objeto_id"]].append({
                **linha, "antes": foto_auditoria(antes), "depois": foto_auditoria(depois)
            })
        return por_objeto

    def foto_celula(celula, tipo):
        if celula is None:
            return None
        dna = celula.dna
        ata = celula.ata
        resultado = campos(
            celula, "pk trabalha origem escala_geradora_id ausencia_id julgada_em "
            "status_dia veredito veredito_via veredito_em tem_entrada tem_saida insumos_em"
        )
        resultado["veredito_admin"] = celula.veredito if celula.veredito_via == "admin" else None
        resultado["status_rotulo_tamanho"] = tamanho(celula.status_rotulo)
        resultado["dna"] = None
        if isinstance(dna, dict):
            resultado["dna"] = {
                **campos(dna, "dna_versao vinculo_id tipo_escala_id tipo_ciclo minutos_jornada intervalo_livre"),
                "marcos": campos(dna.get("marcos"), "hi hf hii hfi hii2 hfi2"),
                "extra_declarada": campos(dna.get("extra_declarada"), "antes depois"),
                "lampadas": [
                    campos(luz, "chave tipo hora instante") for luz in dna.get("lampadas") or ()
                ],
            }
        resultado["ata"] = None
        if isinstance(ata, dict):
            periodos = periodos_do_dia(celula, tipo)
            resultado["ata"] = {
                **campos(ata, "tipo_dia minutos_previstos minutos_realizados sem_ancora "
                         "n_orfas n_missing n_celulas orfas cobertura_parcial periodo_parcial ausencia_efeito"),
                "lampadas": [
                    campos(luz, "tipo hora acesa luz tipo_real isencao dispensada")
                    for luz in ata.get("lampadas") or ()
                ],
                "razoes_orfas": [
                    campos(sobra, "hora instante batida_id razao escala_nao_descreve")
                    for sobra in ata.get("razoes_orfas") or ()
                ],
                "batida_sem_par": campos(ata.get("batida_sem_par"), "marco tipo motivo"),
                "periodos": {
                    **campos(periodos, "entrada saida em_aberto desalinhado nao_sei pausas_posicionais"),
                    "intervalo": campos(periodos["intervalo"], "inicio fim pausas minutos fonte "
                                       "cadastrado_min cadastrado_fonte indenizavel"),
                    "papeis": [
                        campos(papel, "chave tipo tipo_real instante_marco instante_luz "
                               "borda_externa tipo_divergente acesa")
                        for papel in periodos["papeis"]
                    ],
                    "porque_tamanho": tamanho(periodos.get("porque")),
                    "perguntas_tamanhos": [tamanho(p) for p in periodos["perguntas"]],
                },
            }
        return resultado

    def foto_escala(colab, dia, ec, celula, celulas, vinculos):
        if ec is None:
            return None
        tipo = ec.tipo_escala
        pausas = ec.pausas_do_dia(dia, celulas=celulas)
        dna = celula.dna if celula is not None and isinstance(celula.dna, dict) else {}
        tipo_gravado = dna.get("tipo_escala_id")
        return {
            **campos(ec, "pk data_inicio data_fim ativa data_ancora_colaborador "
                     "origem_ancora trabalha_em_feriado"),
            "tipo": campos(tipo, "pk tipo_ciclo tipo_base minutos_jornada data_ancora noturno "
                           "intervalo_modo intervalo_duracao_min intervalo_indenizavel permite_hora_extra "
                           "he_extra_antes_min he_extra_depois_min"),
            "marcos_cadastro_do_dia": tipo.marcos_do_dia(dia),
            "pausas_cadastro_do_dia": tipo.pausas_do_dia(dia),
            "pausas_declaradas_do_dia": pausas,
            "pausa_fixa_candidata_a_pre_assinalacao": (
                bool(pausas) and tipo.intervalo_modo == TipoEscala.INTERVALO_FIXO
                and not tipo.intervalo_indenizavel
            ),
            "extra_declarada_antes_depois_min": ec.extra_declarada_do_dia(dia, celulas=celulas),
            "previsto_da_jornada_min": minutos_previstos_do_dia(
                colab, dia, celulas=celulas, escalas=vinculos
            ),
            "tipo_do_dna_igual_ao_do_vinculo_vigente": (
                tipo_gravado == tipo.pk if tipo_gravado is not None else None
            ),
            "escala_do_contrato_assinado": "[nao verificado]",
        }

    def foto_cct(empresa, ec, dia, regua_ativa):
        regime = (empresa.regime_trabalhista or "").strip()
        sindicato, origem = None, "piso_legal"
        if regime == "cct":
            praca = ec.posto.praca if ec is not None else None
            sindicato, origem = _aplicacao_vigente(empresa, praca, dia)
        return {
            "data_consultada": dia,
            "origem_da_selecao": origem,
            "convencao_cadastrada": campos(sindicato, "pk cct_vigencia_inicio cct_vigencia_fim"),
            "convencao_pk_com_chave_atual_no_dia": (
                sindicato.pk if regua_ativa and sindicato is not None else None
            ),
            "tolerancias_cct_ou_piso": campos(
                sindicato if sindicato is not None else REGUA_LEGAL, tolerancias_cct
            ),
        }

    def colher(cid, inicio_nominal, fim_nominal, regua_ativa):
        ini, fim = inicio_nominal - um_dia, fim_nominal + um_dia
        dias = [ini + timedelta(days=i) for i in range((fim - ini).days + 1)]
        colab = Colaborador.objects.select_related("empresa").get(pk=cid)
        empresa = colab.empresa
        celulas = celulas_do_periodo([cid], ini, fim)
        vinculos = list(EscalaColaborador.objects.filter(colaborador_id=cid)
                        .select_related("tipo_escala", "posto__praca", "posto__municipio")
                        .order_by("-ativa", "-data_inicio"))

        justificativas = defaultdict(list)
        ancoras = set()
        for j in (Justificativa.objects.filter(colaborador_id=cid, data_turno__range=(ini, fim))
                  .annotate(descricao_tamanho=Length("descricao"),
                            motivo_rejeicao_tamanho=Length("motivo_rejeicao"))
                  .order_by("data_turno", "criado_em", "pk")):
            justificativas[j.data_turno].append(campos(
                j, "pk tipo status data_turno batida_entrada_id batida_gerada_id chamado_origem_id "
                "saida_informada aprovada_em criado_em atualizado_em "
                "descricao_tamanho motivo_rejeicao_tamanho"
            ))
            ancoras.update(pk for pk in (j.batida_entrada_id, j.batida_gerada_id) if pk is not None)

        dias_juiz = dia_das_batidas(cid, ini, fim)
        dias_exibicao = {
            b.pk: dia for dia, marcas in marcacoes_cruas_por_dia(cid, ini, fim).items() for b in marcas
        }
        limite_ini = timezone.make_aware(datetime.combine(ini, time.min))
        limite_fim = timezone.make_aware(datetime.combine(fim + um_dia, time.min))
        ids_de_borda = {pk for pk, dia in dias_juiz.items() if ini <= dia <= fim}
        batidas = list(Batida.objects.filter(colaborador_id=cid).filter(
            Q(timestamp__gte=limite_ini, timestamp__lt=limite_fim)
            | Q(pk__in=ids_de_borda | dias_exibicao.keys() | ancoras)
        ).annotate(justificativa_tamanho=Length("justificativa")).order_by("timestamp", "pk"))
        extras = [b for b in batidas if b.pk not in dias_juiz and b.retratada_em is None]
        if extras:
            dias_juiz.update(dias_das_batidas_identificadas(extras))

        universo_he = DecisaoHE.objects.filter(colaborador_id=cid, data__range=(ini, fim))
        vigentes = set(DecisaoHE.objects.vigentes().filter(
            colaborador_id=cid, data__range=(ini, fim)
        ).values_list("pk", flat=True))
        logs_he = trilha("DecisaoHE", universo_he.values_list("pk", flat=True))
        decisoes = defaultdict(list)
        for h in (universo_he.annotate(motivo_tamanho=Length("motivo"),
                                        revogada_motivo_tamanho=Length("revogada_motivo"))
                  .order_by("data", "pk")):
            decisoes[h.data].append({
                **campos(h, "pk estado origem minutos_na_decisao decidida_em atualizada_em "
                         "revogada_em minutos_na_revogacao motivo_tamanho revogada_motivo_tamanho"),
                "dia_alcance": h.data, "vigente": h.pk in vigentes,
                "historico": logs_he[h.pk],
            })

        ausencias = defaultdict(list)
        linhas_aus = (Ausencia.objects.filter(colaborador_id=cid, data__lte=fim)
                      .filter(Q(data__gte=ini) | Q(data_fim__gte=ini) |
                              Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))
                      .annotate(descricao_tamanho=Length("descricao")).order_by("data", "pk"))
        logs_aus = trilha("Ausencia", linhas_aus.values_list("pk", flat=True))
        for a in linhas_aus:
            foto = {
                **campos(a, "pk tipo status data data_fim minutos dias_corridos hora_ini hora_fim "
                         "hora_extra_100 chamado_origem_id criado_em atualizado_em aprovada_em descricao_tamanho"),
                "historico": logs_aus[a.pk],
            }
            for dia in dias_da_ausencia(a.tipo, a.data, a.data_fim, ini, fim):
                ausencias[dia].append(foto)

        janelas = {dia: janela_atual(dia, empresa) for dia in dias}
        competencias = {(final.year, final.month) for _, final in janelas.values()}
        pagos = defaultdict(list)
        for p in (DiaPago.objects.filter(colaborador_id=cid, data__range=(ini, fim))
                  .annotate(evento_origem_tamanho=Length("evento_origem"))
                  .order_by("data", "ano", "mes", "versao", "pk")):
            competencias.add((p.ano, p.mes))
            pagos[p.data].append({
                **campos(p, "pk data ano mes tipo versao versao_motor versao_dna "
                         "evento_origem_tamanho furo_apurado lavrado_em"),
                "rubricas": campos(p, " ".join(CAMPOS)),
                "detalhe_numerico": campos(p.detalhe, "falta_min credito_parcial_min "
                                           "o85_dia_sem_vinculo_min folga_feriado_min folga_sem_escala_min"),
            })

        mensais = [
            {
                "ano": ano, "mes": mes,
                "linhas": list(FechamentoMensal.objects.filter(colaborador_id=cid, ano=ano, mes=mes)
                               .order_by("pk").values(
                                   "pk", "status", *CAMPOS, "horas_extras", "dias_previstos",
                                   "dias_incertos", "turnos_abertos", "inconsistencias",
                                   "semanas_dsr_ok", "semanas_dsr_perdido", "previsto_em", "derivado_em"
                               )),
            }
            for ano, mes in sorted(competencias)
        ]
        retrato_por_dia = {}
        for inicio_comp, fim_comp in sorted(set(janelas.values())):
            retrato, carimbo = ler_he_lavrada(empresa, fim_comp.month, fim_comp.year)
            registros = {
                date.fromisoformat(r["data"]): r
                for pessoa in (retrato or {}).get("colabs", [])
                if pessoa["colab"] == cid for r in pessoa["dias"]
            }
            for dia in dias:
                if inicio_comp <= dia <= fim_comp:
                    r = registros.get(dia)
                    retrato_por_dia[dia] = {
                        "calculado_em": carimbo,
                        "linha": {
                            **campos(r, "estado minutos"),
                            "pontas": [
                                campos(p, "hora marco minutos sentido") for p in r.get("pontas", [])
                            ],
                        } if r is not None else None,
                    }

        fotos_diarias = []
        for dia in dias:
            celula = celulas.get((cid, dia))
            ec = vinculo_do_dia(cid, dia, vinculos, celulas=celulas)
            tipo = ec.tipo_escala if ec is not None else None
            inicio_comp, fim_comp = janelas[dia]
            fotos_diarias.append({
                "dia": dia, "alvo": inicio_nominal <= dia <= fim_nominal,
                "competencia_atual": f"{fim_comp.year:04d}-{fim_comp.month:02d}",
                "janela_competencia": [inicio_comp, fim_comp],
                "janela_he_em_vigencia_no_dia": bool(
                    empresa.janela_he_ativa and empresa.janela_he_desde and dia >= empresa.janela_he_desde
                ),
                "celula": foto_celula(celula, tipo),
                "vinculo": foto_escala(colab, dia, ec, celula, celulas, vinculos),
                "convencao": foto_cct(empresa, ec, dia, regua_ativa),
                "he_decisoes": decisoes[dia], "he_retrato_gravado": retrato_por_dia[dia],
                "ausencias": ausencias[dia], "justificativas": justificativas[dia],
                "dias_pagos": pagos[dia],
            })

        return {
            "pessoa": f"col{cid}", "alvo": [inicio_nominal, fim_nominal], "recorte": [ini, fim],
            "empresa": {
                **campos(empresa, "dia_inicio_competencia regime_trabalhista janela_he_ativa "
                         "janela_he_desde janela_he_piso_min janela_he_teto_min janela_he_saida_ativa "
                         "janela_he_saida_teto_min limite_decisao_he_min he_pendente_trava_export"),
                "corte_efetivo": corte_da_empresa(empresa),
                "regua_cct_ativa": regua_ativa,
                "tolerancias_v2_min": tolerancias_v2,
            },
            "batidas": [{
                **campos(b, "pk timestamp tipo origem retratada_em aprovada aprovada_em is_intervalo "
                         "escala_id justificativa_tamanho"),
                "retratada": b.retratada_em is not None,
                "dia_apuracao": dias_juiz.get(b.pk),
                "dia_exibicao_no_recorte": dias_exibicao.get(b.pk),
            } for b in batidas],
            "dias": fotos_diarias, "fechamentos_mensais": mensais,
        }

    tentados = erros = 0
    try:
        if connection.vendor != "postgresql" or connection.in_atomic_block or not connection.get_autocommit():
            print("ERRO abertura requer PostgreSQL e shell fora de transacao")
            erros += 1
            return
        with schema_context("juliani"), timezone.override(timezone.get_default_timezone()):
            with transaction.atomic(durable=True):
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SELECT current_database(), current_schema()")
                    if cursor.fetchone() != ("sombra", "juliani"):
                        print("ERRO abertura requer banco sombra e schema juliani")
                        erros += 1
                        return

                chave = ParametroSistema.objects.filter(chave="regua_cct_ativa", empresa__isnull=True).first()
                regua_ativa = bool(chave and (chave.valor or "").strip() == "1")
                for cid, inicio, fim in casos:
                    tentados += 1
                    try:
                        with transaction.atomic():
                            foto = colher(cid, date.fromisoformat(inicio), date.fromisoformat(fim),

[truncado em 20000 de 24821 caracteres]

## 24/12 00:25 · sessao d13cfa03c6d4 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | proximo: registrar o Laço e o aval, conferir a base e fechar o pedido antes do construtor | onde: CLAUDE.md:219 [nao verificado]

**1. Teto e saída.** O Laço apontou “falta teto escrito para a P3”. Ronald respondeu “uma ultima volta, teto escrito de 1” e “Vermelho ou bloqueio = encerra, codigo guardado, e a P4 nao abre”. Isso cabe na regra de apetite. O rito ainda pede registrar a decisão do Laço antes de abrir construtor. A P4 segue condicionada ao pouso da P3 e à medida por camada. `anexo:x_2_laco_jp9.md:1` `anexo:x_2_laco_jp9.md:20` `anexo:x_1_aval.txt:1` `CLAUDE.md:219` `CLAUDE.md:277` `anexo:x_4_contrato.txt:11` [nao verificado]

**2. Itens (1) e (2).** O V3 diz “PROIBIDO: mudar [...] os selos da P3”. O aval posterior autoriza o ajuste estritamente necessário para cumprir as duas ordens juntas: corrigir as declarações e os dois pontos do diagrama e inscrever o ponto cego como “limite conhecido, com destino ESMERIL-V2”. O P-2 preserva a cobrança sobre os demais pares e exige que o selo acuse inscrição obsoleta ou duplicada. A frase “Par novo que essa ligacao revelar”, no P-3, fica em fila de redação: vale para os caminhos autorizados de reabertura e status. Os quatro achados do selo do corte ficam em saldo. `anexo:x_4_contrato.txt:12` `anexo:x_1_aval.txt:1` `anexo:x_3_pedido.txt:3` `anexo:x_3_pedido.txt:11` `anexo:x_3_pedido.txt:15` `app/docs/LEIS.md:62`

**3. Rito.** Continuam devidos o RED evidenciado na base, os seis mutantes executados na certificação final, o verificador Codex da volta com triagem da sessão, a suíte inteira, a bateria de host e a leitura final independente. A inteira verde precede a leitura final. O `PRONTO` de x₃ só pede `git apply --check` para os mutantes: falta explicitar o resultado de cada execução e o teste que a matou. Também faltam no pedido a etapa de pré-verificação e os recortes de código exigidos no anexo do construtor. São passos da esteira antes de declarar pronto ou pousar, conforme o caso. `CLAUDE.md:22` `anexo:x_3_pedido.txt:23` `anexo:x_3_pedido.txt:36` `app/docs/CORTES.md:812` `app/docs/CORTES.md:925` `app/docs/CORTES.md:1113` `.claude/skills/cura-e-selos/SKILL.md:38` `.claude/skills/cura-e-selos/SKILL.md:50` `.claude/skills/suite-e-pistas/SKILL.md:22`

**4. Item (5).** Sim. REGISTRO-LIMPO e o acerto do selo da PISTA-PESO cumprem o aval em pousos próprios, com inteira, bateria de host e leitura final da árvore de cada pouso, além da prova específica de cada entrega. Se o merge tocar `bin/`, vale o recibo `APROVA-DIFF` da própria obra. A certificação efetiva de ambas fica [nao verificado]. `anexo:x_1_aval.txt:1` `anexo:x_2_laco_jp9.md:18` `.claude/skills/raias-e-pouso/SKILL.md:41` `.claude/skills/codex-e-agentes/SKILL.md:28`

**5. Referências e os 11 pares.** Na cópia, `abrir` chama `_renascer_por_premissa_viva`, que passa por `_dia_em_competencia_trancada` antes de chegar a `competencia_do_chamado`. O status delega ao lote, e `checar_fracionamento` chama `AgendamentoFerias(...).clean()`. Essas referências conferem. `app/chamados/models.py:1021` `app/chamados/models.py:1111` `app/chamados/models.py:1145` `app/ponto/status_dia.py:219` `app/ferias/services.py:330`

Na cópia, `gerar_diagrama.py:914` é comentário de saída. A leitura AST está em `:555`. As coordenadas do passivo, das composições e dos selos de x₃ na base `ad0b2387…` ficam [nao verificado]. O pedido exige a tabela que tornará os 11 pares auditáveis, mas ainda remete aos grupos do Laço. Antes do despacho, a fila é conferir na base os dois símbolos, o chamador e o argumento ou ramo de cada par, corrigir P-3/P-4 para apontar aos bloqueios de x₂ e P-5 para apontar ao saldo de x₂, e alinhar o RED do status e o R-1 à checagem prevista no P-1. A contagem de 180, a prova individual das 11 remoções e o impacto em produção ficam [nao verificado]. `app/core/management/commands/gerar_diagrama.py:555` `app/core/management/commands/gerar_diagrama.py:914` `anexo:x_2_laco_jp9.md:11` `anexo:x_2_laco_jp9.md:16` `anexo:x_3_pedido.txt:4` `anexo:x_3_pedido.txt:11` `anexo:x_3_pedido.txt:19` `anexo:x_3_pedido.txt:37`

## 24/12 00:18 · sessao 4d3b850b9390 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e conferir os REDs e mutantes | onde: app/colaboradores/services/estrutura.py:182

## Diferença entregue

- A entrada **Supervisão de campo** fica entre **Passe livre** e **Auditoria do sistema**. A página usa a casca escolhida pela aplicação. O quadro mostra pílulas por posto até 12 e por praça acima disso. Os cartões mostram postos, pessoas ativas e uma barra de carga. [app/templates/core/config/hub.html:14] [app/templates/core/config/supervisao_campo.html:1] [app/core/views_supervisao_campo.py:36]
- A gaveta abre pelo componente da casa. Busca, praça e visibilidade dos postos vazios definem a lista exibida e os IDs do botão de lote. O servidor confere esses IDs com os postos travados. Os avisos da página e da gaveta oferecem **Desfazer** pelo ID do ato. [app/templates/core/config/supervisao_campo.html:89] [app/core/views_supervisao_campo.py:97] [app/templates/core/config/partials/_supervisao_campo_gaveta.html:63] [app/colaboradores/services/estrutura.py:205]
- A porta de cadastro concentra atribuição, retirada e desfazer. Trava os postos em ordem de PK, reaproveita vínculos, grava a trilha estrita na transação e recusa a reversão inteira quando um posto do ato já mudou. Página, busca, gaveta e gravação usam `gerir_usuarios`. As três rotas de escrita aceitam POST com CSRF. [app/core/portas.py:459] [app/colaboradores/services/estrutura.py:159] [app/colaboradores/services/estrutura.py:239] [app/colaboradores/services/estrutura.py:298] [app/core/views_supervisao_campo.py:36] [app/core/views_supervisao_campo.py:80] [app/core/views_supervisao_campo.py:127] [app/core/views_supervisao_campo.py:151]
- Para o caso legado de vários vínculos ativos no mesmo posto, a leitura elege o elegível de maior PK. Quando uma gravação regulariza esse posto, a trilha registra o supervisor efetivo e o vínculo anterior eleito para restauração. A ocorrência desse estado em produção está [nao verificado]. [app/colaboradores/services/estrutura.py:141] [app/colaboradores/services/estrutura.py:267]
- **Caso de origem, 23/12 às 22h51.** Os 216 postos sem vínculo vão para o quadro por praça, inclusive os 34 sem pessoas. Depois de escolher o supervisor, o lote toma os postos soltos que os filtros deixam visíveis. O teste do quadro exige 20 praças com soma de 216. [x_1_aval.txt:3] [app/core/views_supervisao_campo.py:36] [app/core/views_supervisao_campo.py:97] [app/core/tests/test_supervisao_campo.py:72] [nao verificado]

## Verificação desta volta

`py_compile` passou nos seis arquivos Python alterados ou novos, com a saída do compilador recebida em memória. `git diff --check` passou para os arquivos rastreados e foi conferido também nos cinco novos. Os nove patches abaixo passaram individualmente em `git apply --check`, sobre a cópia desta volta. [app/colaboradores/services/estrutura.py:131] [app/core/views_supervisao_campo.py:1] [app/core/portas.py:459] [app/core/urls.py:44] [app/colaboradores/tests/test_porta_posto_supervisor.py:48] [app/core/tests/test_supervisao_campo.py:30] [nao verificado]

A execução dos 25 testes, os REDs e as mortes dos mutantes, as consultas efetivas, a espera entre conexões, a compilação Django dos templates e o comportamento no navegador estão [nao verificado]. A sessão ainda precisa regenerar `MAPA.md` e `ARQUITETURA.mmd`. [app/core/tests/test_selo_diagrama_do_codigo.py:44] [nao verificado]

## RED esperado por teste [nao verificado]

Cada linha descreve a alteração que deve fazer o teste falhar. Os IDs M1–M9 remetem aos patches completos abaixo. A execução está [nao verificado]. [nao verificado]

| Caso | Alteração que deve provocar o RED |
|---|---|
| Atribuir e repetir | Retirar a saída antecipada quando o vínculo ativo já é o esperado. A repetição passa a gerar trilha. [app/colaboradores/tests/test_porta_posto_supervisor.py:52] |
| Atribuir a praça | Gerar um ID de ato por linha de auditoria. As duas linhas deixam de compartilhar o ID devolvido. [app/colaboradores/tests/test_porta_posto_supervisor.py:65] |
| Lote que perdeu a validade | Retirar a recusa do lote quando a leitura encontra dono. O ato passa a gravar apesar da seleção vencida. [app/colaboradores/tests/test_porta_posto_supervisor.py:73] |
| Posto e colaborador inativos | Retirar a validação de posto ativo ou a de recebedor ativo. A respectiva recusa deixa de ocorrer. [app/colaboradores/tests/test_porta_posto_supervisor.py:80] |
| Tirar e repetir | M3 apaga a linha que o teste exige encontrar inativa. [app/colaboradores/tests/test_porta_posto_supervisor.py:91] | [nao verificado]
| Transferir e voltar | M2 deixa o dono antigo ativo. A tentativa de criar uma nova linha na volta também viola a exigência do PK original. [app/colaboradores/tests/test_porta_posto_supervisor.py:101] |
| Desfazer atribuição | Suprimir a aplicação do estado anterior. O posto continua atribuído. [app/colaboradores/tests/test_porta_posto_supervisor.py:111] |
| Desfazer lote | Restaurar só a primeira linha do ato. Sobra um posto atribuído. [app/colaboradores/tests/test_porta_posto_supervisor.py:119] |
| Desfazer retirada | Suprimir a reativação do vínculo anterior. O teste deixa de encontrar o PK original ativo. [app/colaboradores/tests/test_porta_posto_supervisor.py:126] | [nao verificado]
| Desfazer transferência | Restaurar sempre posto solto. O supervisor anterior deixa de voltar. [app/colaboradores/tests/test_porta_posto_supervisor.py:133] |
| Desfazer após mudança, mesmo com retorno ao dono | M5 ignora o ato posterior. A reversão antiga é aceita. [app/colaboradores/tests/test_porta_posto_supervisor.py:139] |
| Falha na segunda linha de trilha | M9 deixa a gravação fora da fronteira de rollback da trilha. Os vínculos e a primeira linha permanecem após a falha. [app/colaboradores/tests/test_porta_posto_supervisor.py:149] |
| Perfis, grupos e permissões | Acoplar uma alteração de perfil, grupo ou permissão a qualquer gesto. O retrato conferido após esse gesto difere. [app/colaboradores/tests/test_porta_posto_supervisor.py:164] |
| Consultas do lote | Substituir o `bulk_create` por uma gravação por vínculo. O total de consultas fora da trilha aumenta de 1 para 60 postos. [app/colaboradores/tests/test_porta_posto_supervisor.py:195] |
| Dois toques concorrentes | M1 retira a trava do posto. O teste exige observar a segunda conexão esperando pela primeira e encontrar um único dono ao final. [app/colaboradores/tests/test_porta_posto_supervisor.py:211] | [nao verificado]
| Entrada e duas cascas | Retirar o link ou fixar `base.html` na página. Falham respectivamente a posição no hub ou o render na casca do app. [app/core/tests/test_supervisao_campo.py:63] |
| 216 em 20 praças | Agrupar as pílulas por posto acima de 12. A distribuição esperada por praça deixa de aparecer. [app/core/tests/test_supervisao_campo.py:72] |
| Limiar de 12 e quadro vazio | Agrupar já com 12 ou renderizar o quadro vazio. Falha a condição correspondente. [app/core/tests/test_supervisao_campo.py:86] |
| Desligamento, férias e afastamento | M4 conserva o desligado como dono. Tratar férias ou afastamento como desligamento também falha no respectivo subcaso. [app/core/tests/test_supervisao_campo.py:95] |
| Permissão de leitura e escrita | M6 abre a escrita. Retirar a guarda de qualquer leitura também derruba o redirecionamento esperado. [app/core/tests/test_supervisao_campo.py:112] |
| POST, CSRF e desfazer pelo ID | Suprimir a restrição de método ou a proteção CSRF efetiva, ou exigir dados além do ID para desfazer. Falha a resposta esperada do respectivo gesto. [app/core/tests/test_supervisao_campo.py:129] |
| Nomes repetidos, vazios e filtros cumulativos | Suprimir a empresa, incluir vazios por padrão ou descartar busca ou praça. As pílulas exibidas deixam de coincidir com o recorte esperado. [app/core/tests/test_supervisao_campo.py:147] |
| Lote limitado ao recorte mostrado | M7 inclui alvos fora da busca ou com posto vazio escondido. O teste confere os IDs do HTML, os vínculos gravados e a ausência do botão quando acabam os alvos. [app/core/tests/test_supervisao_campo.py:162] | [nao verificado]
| Praça inicial | Ignorar a praça recebida, a maior carga ou o desempate alfabético. Falha a seleção correspondente. [app/core/tests/test_supervisao_campo.py:182] |
| Consultas da página e gaveta | M8 faz uma consulta por posto. Contar pessoas afastadas também altera a contagem esperada no cartão. [app/core/tests/test_supervisao_campo.py:194] |

## Mutantes conferidos com `git apply --check`

Aplique cada patch independentemente a partir da raiz da cópia.

**M1 · Retira `select_for_update` dos postos.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:211].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -203,5 +203,5 @@
         if not ids:
             raise SupervisaoRecusada('Escolha pelo menos um posto.')
-        postos = dict(Posto.objects.select_for_update().filter(pk__in=ids)
+        postos = dict(Posto.objects.filter(pk__in=ids)
                       .order_by('pk').values_list('pk', 'ativo'))
         if len(postos) != len(ids) or not all(postos.values()):
```

**M2 · Preserva o dono anterior na atribuição.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:101].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -275,5 +275,5 @@
             ativo = vinculo.supervisor_id == destino
             existe = existe or ativo
-            if vinculo.ativo != ativo:
+            if vinculo.ativo != ativo and (restaurando or ativo or destino is None):
                 vinculo.ativo = ativo
                 atualizar.append(vinculo)
```

**M3 · Apaga a linha na retirada.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:91].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -232,4 +232,7 @@
         if not mudancas:
             return None
+        if acao == _TIRAR_SUPERVISAO:
+            from colaboradores.models import PostoSupervisor
+            PostoSupervisor.objects.filter(posto_id__in=destinos, supervisor_id=supervisor_id).delete()
         ato = uuid4().hex
         _trilhar_supervisao(acao, ato, ato_anterior, ator, mudancas)
```

**M4 · Mantém o desligado como dono.** Caso que deve matar o mutante [app/core/tests/test_supervisao_campo.py:95].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -149,5 +149,4 @@
 
     vinculos = (PostoSupervisor.objects.filter(posto_id__in=postos_ids, posto__ativo=True, ativo=True)
-                .exclude(esta_desligado(filtro=True, relacao='supervisor'))
                 .select_related('supervisor').order_by('posto_id', '-pk'))
     donos = {}
```

**M5 · Ignora mudança posterior ao desfazer.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:139].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -238,13 +238,4 @@
 
 def _destinos_do_desfazer(eventos, donos):
-    from django.db.models import Max
-
-    from core.models import LogAuditoria
-
-    ultimos = dict(LogAuditoria.objects.filter(modelo='PostoSupervisor', objeto_id__in=eventos).order_by()
-                   .values('objeto_id').annotate(ultimo=Max('pk')).values_list('objeto_id', 'ultimo'))
-    if any(ultimos.get(pk) != evento.pk or donos.get(pk) != evento.valor_depois['supervisor']
-           for pk, evento in eventos.items()):
-        raise SupervisaoRecusada(_CONFLITO_DESFAZER)
     return {pk: evento.valor_antes['vinculo_ativo'] for pk, evento in eventos.items()}
 
```

**M6 · Retira a permissão da gravação.** Caso que deve matar o mutante [app/core/tests/test_supervisao_campo.py:112].

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -155,7 +155,4 @@
 @never_cache
 def gravar(request, operacao):
-    if not tem_acao(request.user, 'gerir_usuarios'):
-        return HttpResponseForbidden()
-
     dados = request.POST
     try:
```

**M7 · Envia todos os postos sem supervisor da praça, ignorando busca e visibilidade dos vazios.** Caso que deve matar o mutante [app/core/tests/test_supervisao_campo.py:162].

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -119,5 +119,6 @@
                    ('Sem supervisor', 'por', grupos['soltos']),
                    ('Com outro supervisor', 'por', grupos['outros'])],
-        'alvos_lote': [linha['posto'].pk for linha in grupos['soltos']] if praca else [],
+        'alvos_lote': [linha['posto'].pk for linha in linhas
+                       if linha['praca'] == praca and linha['dono'] is None] if praca else [],
     })
 
```

**M8 · Consulta pessoas ativas posto a posto.** Caso que deve matar o mutante [app/core/tests/test_supervisao_campo.py:194].

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -21,6 +21,7 @@
 def _postos():
     postos = list(Posto.objects.filter(ativo=True).select_related('empresa', 'praca')
-                 .annotate(pessoas=Count('colaboradores', filter=Q(colaboradores__situacao='ativo')))
                  .order_by('praca__nome', 'praca_id', 'nome', 'empresa__razao_social', 'pk'))
+    for posto in postos:
+        posto.pessoas = posto.colaboradores_ativos()
     donos = estrutura.donos_dos_postos([posto.pk for posto in postos])
     nomes = Counter(posto.nome.casefold() for posto in postos)
```

**M9 · Grava a trilha depois da transação do ato.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:149].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -233,5 +233,5 @@
             return None
         ato = uuid4().hex
-        _trilhar_supervisao(acao, ato, ato_anterior, ator, mudancas)
+    _trilhar_supervisao(acao, ato, ato_anterior, ator, mudancas)
     return ato
 
```

## Quem mais lê

- O escopo de `supervisor_posto` consulta os vínculos ativos para decidir os postos visíveis. A agregação de furos por supervisor consulta os vínculos ativos para agrupar os resultados. [app/colaboradores/mixins.py:221] [app/escala/services/furos_diarios.py:139]
- A Auditoria do sistema lê os eventos gravados. O censo de portas reconhece `tem_acao` na própria view. Seu detector de trilha procura `registrar_log` no fonte da view, enquanto estes atos auditam na porta de serviço via `core.observ.evento`. [app/core/views.py:704] [app/core/portas_da_tela.py:85] [app/core/portas_da_tela.py:149] [app/colaboradores/services/estrutura.py:298]

## Textos novos da tela

- **Supervisão de campo**, **Novo supervisor**, **Escolher supervisor · {posto ou praça}**, **{N} postos sem supervisor**, **Nenhum supervisor com postos**, **{N} postos · {N} pessoas ativas** e **Carga em postos de {supervisor}**. As contagens têm singular. [app/templates/core/config/hub.html:15] [app/templates/core/config/supervisao_campo.html:9]
- **Buscar colaborador ativo**, **Digite mais letras para refinar a busca.**, **Nenhum colaborador ativo encontrado.** [app/templates/core/config/partials/_supervisao_campo_gaveta.html:15]
- **Buscar posto**, **Praça**, **Todas as praças**, **Mostrar também postos sem ninguém**, **Dele**, **Sem supervisor**, **Com outro supervisor**, **Pôr o posto de {praça}**, **Pôr os {N} de {praça}**, **Tirar de {supervisor}**, **Pôr com {supervisor}**. [app/templates/core/config/partials/_supervisao_campo_gaveta.html:48] [app/core/views_supervisao_campo.py:118]
- **Atribuindo…**, **Atribuindo postos…**, **Retirando…**, **Desfazer**, **Desfazendo…**, **Posto atribuído.**, **Postos atribuídos.**, **Posto retirado.**, **Mudança desfeita.**, **Os postos já estão atualizados.** [app/templates/core/config/partials/_supervisao_campo_gaveta.html:6] [app/templates/core/config/partials/_supervisao_campo_gaveta.html:32] [app/templates/core/config/partials/_supervisao_campo_gaveta.html:67] [app/templates/core/config/partials/_supervisao_campo_gaveta.html:82] [app/core/views_supervisao_campo.py:162]
- **Escolha pelo menos um posto.**, **Um posto não está mais ativo.**, **O colaborador precisa estar ativo para receber postos.**, **Um posto já ganhou supervisor. Confira os postos novamente.**, **Este posto mudou de supervisor. Confira os postos novamente.**, **A mudança para desfazer não foi encontrada.**, **Este posto ja mudou de novo; nada foi desfeito**. [app/colaboradores/services/estrutura.py:138] [app/colaboradores/services/estrutura.py:171] [app/colaboradores/services/estrutura.py:201]
- **Este supervisor não está disponível.**, **Este posto mudou. Confira os postos novamente.**, **Não foi possível atualizar a gaveta.**, **Não foi possível atualizar os postos.** [app/core/views_supervisao_campo.py:87] [app/core/views_supervisao_campo.py:135] [app/templates/core/config/supervisao_campo.html:145] [app/templates/core/config/supervisao_campo.html:195]

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:159, testemunha=app/colaboradores/services/estrutura.py:141 e app/colaboradores/services/desligamento.py:27, RED=app/colaboradores/tests/test_porta_posto_supervisor.py:48 e app/core/tests/test_supervisao_campo.py:30, quem-mais-le=app/colaboradores/mixins.py:221 e app/escala/services/furos_diarios.py:139, juizes novos=leitura de dono de posto ativo pedida em D-3 (app/colaboradores/services/estrutura.py:141), padrao=single source of truth

## 24/12 00:18 · sessao 24ed585516e8 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | faltam insumos para reproduzir col879 e col211 e medir os gêmeos das fixtures corrigidas | proximo: construir os casos sustentados e colher as sondas nominais | onde: app/docs/BACKLOG.md:1779

O lote 2 tem sete fichas. Os valores da regra são o gabarito. Cada vermelho conhecido entra com `@unittest.expectedFailure`, dono escrito e gêmeo verde medido **pela mesma porta e com a mesma montagem**. O gêmeo precisa provar que a execução chegou ao número. Quando a regra passar, o `unexpectedSuccess` cobra a retirada do pino. Os números dos gêmeos das montagens novas estão [nao verificado]. [LEIS.md:138](/home/ronald/codex_ws/f93cf25caef71e38da2415621b5b34903084b5bb/app/docs/LEIS.md:138), [test_o280_bateria_da_lei.py:50](/home/ronald/codex_ws/f93cf25caef71e38da2415621b5b34903084b5bb/app/ponto/tests/test_o280_bateria_da_lei.py:50)

## 1. S2 · intra normal mais intra de folga trabalhada

- **Registro.** FALTA DADO da pessoa, data, vínculo e classificação originais. Com a identificação `colNNN` e a data da ocorrência, a sonda lê `CelulaDia` com DNA e ata, `EscalaColaborador` e `Batida` no dia e nas bordas da jornada. Para o teste de composição, fixture **sintética** em 06/10/2026, com corte 21: normal E07 S14, pausa fixa 11–12 pré-assinalada, previsto de 360, e FT já classificada E15 S22 sem gozo. Variante normal com E07 S11 E11:20 S14. A identidade e a geometria de origem estão [nao verificado]. `x_4_dossie_lote1.md:42`, `app/ponto/janelas.py:22`, `app/escala/models.py:1793`, `app/ponto/models.py:12`
- **Regra.** Pausa normal integral: zero mais 60 suprimidos na FT dá **60 min**. Pausa normal de 20: dos 60 devidos sobram 40, mais os 60 da FT dá **100 min**. Vale da competência 10 pelo item 2 de `FOLGA-TRABALHADA-NAO-APAGA-RUBRICA`, com L-031 e CLT art. 71 § 4º. A tolerância posterior de dez minutos mantém ambos os números. A L-131 disciplina o lançamento por período e o teste cobra o total do dia. `app/docs/PROMPTS.md:299`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:154`
- **Queda, vizinho e porta.** A versão anterior usou 01/09 e injetou normal e FT como se o mesmo vínculo já produzisse as duas classes pelas batidas. O motor pergunta ao vínculo pelo dia da jornada. Em `test_v3_intra_dia_misto.py`, declarar a fronteira pós-classificação e chamar `insumos_do_calculador` → `rubricas_por_dia` com a partição de FT, como faz o fechamento. O vizinho `test_dia_pago_soma.py` já prova normal e FT na mesma linha e pode orientar o controle pela porta `lavrar`. `x_1_bloqueios_s2_col1023_col879.md:15`, `app/ponto/motor_calculo_v2.py:2864`, `app/ponto/services/fechamento.py:1524`, `app/ponto/tests/test_dia_pago_soma.py:271`
- **Hoje e mutante.** Vermelho conhecido no **calculador V3**, dono **ESTRUTURA · V3/O280**. A partição do dia misto agrega trabalho e HE, e a intra segue pela conta comum sem somar a parcela FT. O gêmeo antigo deu `0/0` na montagem descartada. Medir de novo. Mutantes: descartar a intra FT, ou usar só a intra FT e perder os 40 do normal. A segunda variante distingue soma de sobrescrita. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/regras.py:885`, `app/ponto/calculador/regras.py:1006`, `x_1_bloqueios_s2_col1023_col879.md:68`

## 2. col1023 · 06/11/2026 · competência 11

- **Registro.** Escala 14:40–23:00, pausa fixa pré-assinalada 18:00–19:00, previsto 440, E10:00 S18:20, sem batidas de pausa no relato. **FALTA DADO** dos segundos, da ata integral, do vínculo gerador e da configuração efetiva da janela HE. Sonda de `Batida`, `CelulaDia`, `EscalaColaborador`, `TipoEscala` e `Empresa`, col1023, 06/11, incluindo as bordas do turno. `app/docs/RELATO.md:326`, `app/docs/RELATO.md:14774`, `x_3_lei_col1023.md:75`
- **Regra.** Das 10:00 às 18:20 são 500 minutos. A entrada fica 280 minutos antes de 14:40 e a saída 280 antes de 23:00. As duas distâncias excedem 180. Pela L-084 e pelo aval nominal das 11:42, o desconto cadastral é zero, o trabalhado é **500** e o dia vai a **Cadastro x Realidade**. O aval das 16:15 mantém col1023 no contrato. Os avais gerais posteriores retomam pausa parcial e intra zero na sua classe. Revogação da exceção nominal e valores exatos de HE e intra do caso real [nao verificado]. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3990`, `app/docs/PROMPTS.md:3996`, `app/docs/CORTES.md:859`, `app/docs/PROMPTS.md:4175`, `app/docs/PROMPTS.md:4201`
- **Queda, vizinho e porta.** A versão anterior cobrou 480 pelo corte geral e usou janela HE desligada. Em `test_v3_pausa_l084.py`, usar a geometria nominal, chamar `calcular_mes` → `insumos_do_calculador` → `rubricas_por_dia`, conferir desconto, trabalhado e publicação, e cobrir janela ligada e desligada. O vizinho `test_RED_pausa_fixa_parcialmente_alcancada` fornece o controle em que as duas pontas ficam perto dos marcos e os 20 minutos saem uma vez. `x_1_bloqueios_s2_col1023_col879.md:23`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:105`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:408`, `app/ponto/services/cxr_na_lista.py:79`
- **Hoje e mutante.** Vermelho conhecido, dono **ESTRUTURA · pausa pré-assinalada/L-084**. Satisfeitas as guardas, o ramo desconta a interseção 18:00–18:20 e chega a **480**. Esse é o gêmeo da montagem histórica. A execução do ramo no dia real está [nao verificado]. Mutante: aplicar a interseção também quando as duas pontas disparam L-084. O desconto duplicado pode ser um segundo mutante, com 460 na montagem histórica. `app/ponto/motor_calculo_v2.py:2157`, `app/ponto/motor_calculo_v2.py:2200`, `app/ponto/motor_calculo_v2.py:3674`, `x_1_bloqueios_s2_col1023_col879.md:31`

## 3. col879 · 16/10/2026 · competência 10

- **Registro.** O vizinho histórico registra E16/10 19:55, E17/10 08:00 e S18/10 05:27, com 6x1 20–05 e pausa 00–01. A fixture reprovada usou 12x36, pausa 01–02, seis batidas e previsto 480. **FALTA DADO** da sequência apurável completa, DNA e atas de D e D+1, regime/CCT, janela e trilha das decisões. Sonda de `Batida` de 16 a 18/10, `CelulaDia`, vínculo e tipo de escala de 16 e 17/10, aplicação de CCT e `DecisaoHE` vigente e histórica de 16 e 17/10, col879. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `x_4_dossie_lote1.md:40`, `app/ponto/models.py:1322`, `app/escala/models.py:1793`
- **Regra.** Pelo corte nominal e L-085/L-097, a cauda pertence a **16/10**, a autorização registrada em **17/10** tem alcance naquele dia, e no dia 16 são **zero HE paga e 747 min pendentes de decisão**. A fixture antiga tinha vão de três horas entre 05:00 e 08:00, dentro das seis horas da herança, mas sua cauda de 08:00 até 05:27 do dia seguinte soma **1.287**, ou 540 a mais que os 747 do corte. A decomposição dos **747** pelas batidas reais é **FALTA DADO**. O corte de 19/12 transferiu o caso para a DIA-DA-BATIDA-JUIZ-UNICO e manteve o caso no portão. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:869`, `app/docs/CORTES.md:907`, `app/ponto/motor_calculo_v2.py:2800`, `x_1_bloqueios_s2_col1023_col879.md:33`
- **Queda, vizinhos e porta.** O teste antigo passou 747 como fotografia à porta, fabricou ata com quatro de seis batidas e fez um controle que ignorava HE paga. Em `test_v3_cauda_he_por_dia.py`, lavrar e reler a ata real, apurar a cauda pelas batidas, registrar a decisão em D+1 com `decidir_he` e ler `autoridade_do_periodo` e `he_pendente_lavrado.apurar`. Cobrar o dia em cada perna, HE paga e pendência nos dois dias, com e sem a autorização de D+1. Uma geometria **sintética** candidata é fechar o primeiro bloco às 05:00 e fazer E08:00 S20:27 em D+1: vão de 180 e cauda de 747. A montagem precisa provar que chega ao ramo. A recusa administrativa de D merece controle próprio: o retrato a lê como `nao` e a revogação automática é exclusiva do sistema. Os vizinhos cobrem o fecho do par e a cauda da véspera. `x_1_bloqueios_s2_col1023_col879.md:39`, `app/ponto/services/cartorio.py:778`, `app/ponto/portas/he.py:178`, `app/ponto/portas/he.py:520`, `app/ponto/services/he_pendente_lavrado.py:98`, `app/ponto/tests/test_h_portao_teto_do_dia.py:32`, `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:69`
- **Hoje e mutante.** Vermelho conhecido na atribuição da cauda e da pendência, dono **ESTRUTURA · DIA-DA-BATIDA-JUIZ-UNICO**. A redecisão é do **ADMIN**, com o caso na lista do DP. O aval descreve pagamento pela autorização do dia 17, enquanto a leitura registrada da main encontrou **480 trabalhados e HE zero** em 16/10, com 747 na decisão do dia 17. O gêmeo da montagem de 1.287 é de outro cenário. O retrato completo atual de D e D+1 está [nao verificado]. Mutante: buscar autorização pela data civil da entrada da cauda e transferir a HE de D+1 para D. `app/docs/CORTES.md:869`, `app/docs/CORTES.md:908`, `app/docs/RELATO.md:3966`, `app/docs/RELATO.md:3981`, `x_1_bloqueios_s2_col1023_col879.md:71`

## 4. col211 · 03/09/2026 · competência 09

- **Registro.** Há marca às 20:00:20, duas marcas de tipo oposto às 21:01:59.219 e 21:02:07.573, e marca retroativa às 22:00. O juiz do par reconhece a pausa de 21:01 a 22:00 e a marca entre as pontas. **FALTA DADO** das bordas reais, dos tipos gravados de cada marca, do DNA/vínculo e do previsto. Sonda de `Batida` apurável, `CelulaDia`, `EscalaColaborador` e `TipoEscala` para col211, de 03 a 04/09. `x_2_bloqueio_col211.md:56`, `x_4_dossie_lote1.md:46`, `app/docs/RELATO-ARQUIVO.md:47279`, `app/docs/RELATO-ARQUIVO.md:47284`
- **Regra.** **660 min realizados**, somando o trecho anterior à ida e o posterior à volta, com a pausa externa descontada uma vez. A conta nominal por segundos depende das bordas faltantes. Um exemplo **sintético**, em minutos, é E19:00, marca concorrente às 20:00, pausa julgada 21:01–22:00 com solta às 21:02, S06:59: são 121 antes da pausa mais 539 depois, total **660**. L-085 e L-087 regem dia e papel. `RESPOSTAS-1711-1950` item 1 sustenta a preferência pela marca mais próxima no casador. A `LEI-PAR-ANINHADO` responde à figura distinta de um **par interno completo**. O registro de 23/12 confirma 660 e encaminha o caso à bateria. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:121`, `app/docs/CORTES.md:737`, `app/docs/PROMPTS.md:2003`, `app/docs/BACKLOG.md:1378`
- **Queda, vizinhos e porta.** O teste anterior omitiu a marca das 20:00 e fez duas saídas tão próximas que a deduplicação removia a segunda antes do alinhamento. Em `test_v3_par_nao_adjacente.py`, chamar `turnos_do_colab` e `montar_grade_prevista_periodo` → cartório → releitura da ata. Provar que as duas pontas e a solta chegam ao alinhamento e conferir o papel de cada marca e `minutos_realizados`. Os vizinhos cobrem marca solta e duas pausas adjacentes. `x_2_bloqueio_col211.md:50`, `app/escala/utils.py:450`, `app/escala/utils.py:1470`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:127`, `app/ponto/tests/test_bateria_lavratura.py:964`
- **Hoje e mutante.** Vermelho conhecido, **599 no recálculo contra 660 pela regra e no gravado**, diferença de 61. Dono **ESTRUTURA · PAR-NAO-ADJACENTE**, no alinhador. O gêmeo nominal é 599 quando a montagem recuperar o dia. Mutante: reintroduzir `_iz == _i + 1` e perder a pausa reconhecida pela presença da solta. O MA antigo, que só trocava a deduplicação, cobre outra falha. `app/escala/utils.py:480`, `app/docs/BACKLOG.md:1378`, `x_2_bloqueio_col211.md:59`

## 5–7. Justificativas · competência 10

A porta das três fichas é `julgar_celula` → `grade_da_celula` → `recalcular_fechamento_mes` → releitura de `DiaPago` e `FechamentoMensal`, em `test_v3_justificativa_ate_previsto.py`. O teste deve produzir a ata a partir da justificativa e dos fatos. Hoje, o mapa financeiro abona `ausencia` elegível e exclui `falta` do seu universo. O motor tem um caminho distinto que abona o previsto inteiro em dia justificado sem período normal. O corte de **14/11** manda completar o previsto com todo o trabalhado do dia, com piso zero e sem converter excedente em abono. O aval posterior reafirma a fórmula. Dono dos três pinos: **ESTRUTURA · JUSTIFICATIVA-PAGA-O-PERIODO**. `app/ponto/services/cartorio.py:2423`, `app/folha/export.py:329`, `app/ponto/services/fechamento.py:1338`, `app/ponto/services/fechamento.py:1469`, `app/ponto/services/dia_pago.py:386`, `app/ponto/motor_calculo_v2.py:3034`, `app/docs/CORTES.md:693`, `app/docs/PROMPTS.md:2312`, `app/docs/BACKLOG.md:2570`

| Caso | Registro e sonda | Regra, queda, controle e mutante |
|---|---|---|
| **col789 · 11/10** | RT-04. Dia `trabalho`, previsto 440, realizado zero, três marcos dispensados, abono diário zero e desconto zero. O motor mensal da sonda registra **440**. **FALTA DADO** dos marcos, batidas, âncora, vínculo e ata integral. Sonda de `CelulaDia`, `EscalaColaborador`/`TipoEscala`, `Batida` e `Justificativa`, col789, 11/10 e bordas do turno. `x_6_medida_justificativa.txt:67`, `x_6_medida_justificativa.txt:68`, `app/docs/CORTES.md:599` | **440 menos zero = 440 min de abono.** Vermelho conhecido na lavra diária, gêmeo **zero** no `DiaPago`. A justificativa dispensa marcos, mas o dia segue `trabalho` e o mapa perde o crédito. O vizinho da COBPARC já prova o dia justificado sem furo. Cobrar o crédito diário e a mesma soma no fechamento, além de conservar o controle de furo. Mutante: tratar `trabalho` justificado como abono zero quando o realizado é zero. `app/docs/CORTES.md:693`, `app/escala/utils.py:1386`, `app/ponto/services/dia_pago.py:408`, `app/ponto/tests/test_cobparc8_leitor_transporta_justificado.py:87` |
| **col428 · 25/09** | Dia `trabalho`, previsto 660, realizado da grade **589**, motor bruto 588,0212, zero marcos dispensados, abono zero e atraso 71,93. **FALTA DADO** da geometria das batidas, dos marcos, da âncora e da ata. Sonda de `Batida`, `CelulaDia`, `EscalaColaborador`/`TipoEscala` e `Justificativa`, col428, 25/09 e bordas do turno. `x_6_medida_justificativa.txt:65`, `x_6_medida_justificativa.txt:66` | **660 menos 589 = 71 min de abono.** Vermelho conhecido, gêmeo **zero**. Com trabalho parcial, o abono binário do motor pula o dia e a grade `trabalho` também deixa o mapa sem crédito. O vizinho da O121 cobre aprovação e relavra de justificativa ancorada. Aqui a montagem precisa comprovar os 589 da grade e aprovação sem saída informada. Mutante: exigir realizado zero para pagar abono. Efeito da cura sobre os 71,93 de atraso [nao verificado]. `app/docs/CORTES.md:693`, `app/ponto/motor_calculo_v2.py:3034`, `app/ponto/services/dia_pago.py:413`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:953`, `app/folha/export.py:463` |
| **col507 · 02/10** | Dia `falta`, previsto de origem 528, realizado zero, abono zero e falta decidida 528. A lavra reporta previsto zero. **FALTA DADO** da célula e seu vínculo, das batidas, da justificativa e da cronologia da decisão de falta. Sonda de `CelulaDia`, `EscalaColaborador`/`TipoEscala`, `Batida`, `Justificativa`, `Ausencia` e `DiaPago`, col507, 02/10 e bordas do turno. `x_6_medida_justificativa.txt:69`, `x_6_medida_justificativa.txt:70` | **528 menos zero = 528 min de abono pela justificativa.** Vermelho conhecido, gêmeo **zero de abono e 528 de falta decidida**. O rótulo `falta` expulsa o dia do mapa e oculta o previsto de origem. O vizinho de fechamento já prova que a ordem das decisões de ausência importa. Cobrar o crédito contra o previsto da jornada e observar a falta decidida em asserção própria. O cancelamento da falta e o efeito na 8792 dependem da conferência da decisão pelo DP. Mutante: usar o previsto lavrado de zero como base do abono. `app/docs/CORTES.md:693`, `app/ponto/services/dia_pago.py:400`, `app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57`, `app/folha/export.py:125`, `app/folha/export.py:215` |

## Ordem, teto e cruzamentos

1. **Uma volta proposta, só de testes.** Começar por col1023, pelo S2 na fronteira pós-classificação e pelas três justificativas na mesma porta. Para col211 e col879, fechar as premissas geométricas antes de pôr o nome do caso real no teste. Uma fixture sintética pode provar o mecanismo com seus próprios números e seu próprio gêmeo. No recorte, cobrar pino, gêmeo e mutante por caso, e rodar a suíte e o selo do inventário na mesma volta. O saldo que depender de dado fica explícito ao fim da volta. `CLAUDE.md:277`, `app/docs/BACKLOG.md:1779`, `app/ponto/tests/test_o280_bateria_da_lei.py:50`, `bin/gerar_inventario.py:225`
2. **Cruzamento de escrita nos testes: zero pelo desenho proposto.** Os cinco arquivos são novos. FOLGA-TRABALHADA-RESOLVE cruza o tema de S2 pela porta humana do veredito. O121 cruza a aprovação da justificativa e a relavra, já exercitadas em `test_o121_gerar_txt_nao_fecha.py`. O196 cruza as duas tabelas que as justificativas conferem, pela função `foto` do comando. Os arquivos de teste de candidatas em voo fora da cópia estão [nao verificado]. `app/docs/BACKLOG.md:1165`, `app/docs/BACKLOG.md:1415`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:970`, `app/docs/BACKLOG.md:1663`, `app/ponto/management/commands/recalcular_fechamento.py:57`
3. **Fora do lote:** S1, S4 e sábado, já no lote 1 pelo registro fornecido, e S3, cuja pergunta sobre incluir FT no trabalhado do teto L-093 segue sem resposta. Ficam fora também a certificação do par inteiro aninhado, a conferência financeira da 8069/8792, a cura de produção e a certificação geral das quatro pontas. O gerador julga `test_inventario_*.py` pelas etiquetas, por isso os arquivos deste lote ficam fora desse padrão. `x_8_linhas_do_backlog.txt:1781`, `app/docs/PROMPTS.md:4215`, `app/docs/PROMPTS.md:2003`, `app/docs/BACKLOG.md:1779`, `app/docs/LEIS.md:138`, `bin/gerar_inventario.py:235`

**Não feito** — sondas, execução dos testes e mutantes, conferência do hash via Git e medição dos gêmeos novos [nao verificado]. [nao verificado]

## Pedido ao construtor

**ARQUIVOS:** cinco novos em `app/ponto/tests/` — `test_v3_intra_dia_misto.py`, `test_v3_pausa_l084.py`, `test_v3_cauda_he_por_dia.py`, `test_v3_par_nao_adjacente.py`, `test_v3_justificativa_ate_previsto.py`. Escopo exclusivo desses testes. `app/docs/BACKLOG.md:1779`, `bin/gerar_inventario.py:235`

**DECISÕES:** uma volta. S2 na competência 10 e pós-classificação. Col1023 com exceção L-084. Col879 com 747 derivados da geometria, decisão datada e ata produzida pela porta. Col211 com concorrente das 20:00 e par não adjacente. Justificativas calculadas pelo previsto da jornada e realizado do dia. Todo pino vem com gêmeo medido e dono. `app/docs/PROMPTS.md:299`, `app/docs/PROMPTS.md:3996`, `app/docs/CORTES.md:869`, `app/docs/BACKLOG.md:1378`, `app/docs/CORTES.md:693`, `app/ponto/tests/test_o280_bateria_da_lei.py:50`

**LEITORES:** calculador por dia, apuração da janela HE, grade e releitura da ata, fechamento e `DiaPago`. `app/ponto/calculador/alimentacao.py:436`, `app/ponto/services/he_pendente_lavrado.py:125`, `app/folha/export.py:329`, `app/ponto/services/fechamento.py:1338`

**ESCRITORES:** somente os cinco arquivos de teste. No banco isolado de teste, chamar o cartório, a porta de HE e a lavratura já existentes. Zero alterações em produção, inclusive `ponto/motor_calculo_v2.py`. `app/ponto/services/cartorio.py:2423`, `app/ponto/portas/he.py:178`, `app/ponto/services/dia_pago.py:147`, `app/docs/BACKLOG.md:1779`

**PERGUNTAS DE LEI:** **0 novas neste lote**. S3 é uma pergunta fora do lote. Para col879 e col507, a trilha das decisões é insumo da sonda. `app/docs/PROMPTS.md:4215`, `app/docs/CORTES.md:869`, `app/docs/CORTES.md:693`, `app/escala/utils.py:1335`

**CASO-DE-ORIGEM:** S2 sintético, comp. 10 → **60/100 min de intra**. col1023, 06/11, comp. 11 → **500 trabalhados, desconto cadastral zero**. col879, 16/10, comp. 10 → **HE paga zero, 747 pendentes em 16/10**. col211, 03/09, comp. 09 → **660 realizados**. col789, 11/10, col428, 25/09, e col507, 02/10, comp. 10 → **440, 71 e 528 min de abono**, respectivamente. `app/docs/PROMPTS.md:299`, `app/docs/PROMPTS.md:3996`, `app/docs/CORTES.md:869`, `app/docs/BACKLOG.md:1378`, `app/docs/CORTES.md:693`, `x_8_linhas_do_backlog.txt:1781`

_6952 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
