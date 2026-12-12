# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 14:55** · publicado em **12/12/2026 14:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 14:55 · sessao 171da2417fd1 · RETRATO-CAI-NO-LINK · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: documentar o RED da lavra, retirar o reverse redundante e cobrar o href integral da foto relida | onde: app/folha/tests/test_retrato_destinos_no_core.py:326

### 1. BLOQUEIOS do laudo da c2

| Bloqueio | Veredito na c3 |
|---|---|
| **1. RED da lavra real no core** | **Parcial.** O teste semeia a foto na mesma chave, limpa o URLconf da thread, confirma a retenção e a oferta da Central e chama o comando real. Depois cobra uma foto, avanço de `lavrado_em` e o endereço completo. O placar registra 31 testes verdes na candidata e 35 erros na base, em agregado. O traceback desse teste e a execução do RED antes da cura ficam [nao verificado]. É uma lacuna de prova do contrato, sem defeito de execução novo demonstrado. `app/folha/tests/test_retrato_destinos_no_core.py:24,56,59,75,85`, `x_brief.md:8`, `x_red_c3.txt:1–2`. |
| **2. Um único ponto de resolução** | **Aberto.** O C19 entrega o link, mas o template passa `p.href` a `next_para`, que tenta `reverse` sobre a URL pronta e captura `NoReverseMatch`. O trecho já estava na base. A origem é **FILA**, mas a exigência explícita de uma única resolução mantém o item como **BLOQUEIO de contrato**. `app/chamados/services/tarefa_do_dia.py:1154`, `app/templates/folha/_retrato_o_que_fazer.html:72`, `app/core/templatetags/nav_extras.py:91`, `x_brief.md:10`. |
| **3. Oito `href`s byte a byte** | **Parcial.** A c3 fechou a lacuna de renderizar o HTML da foto relida. A comparação ainda aceita diferenças de ordem e codificação da query e qualquer `contexto_volta` não vazio. O diff abre um caminho para bytes diferentes: a base gravava a URL pronta, enquanto a c3 aplica `urlencode` na ordem da consulta relida do `JSONField`. Se `data_fim` voltar antes de `data_ini`, por exemplo, o link muda e o teste passa. A ocorrência em produção fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1162`, `app/folha/models.py:350`, `app/folha/tests/test_retrato_destinos_no_core.py:133,285,313`, `x_brief.md:14`. |

Nos trechos fornecidos da triagem, o motivo específico dos dois encaminhamentos fica [nao verificado]. O código sustenta a origem anterior do `next_para`. O placar sustenta a falha agregada na base e a morte dos sete mutantes reportados, sem atribuir cada falha ao teste ou à causa esperada. `x_triagem.txt:77,86,99,639,640,652`, `x_delta_c2_c3.patch:1`, `x_red_c3.txt:1–8`. [nao verificado]

### 2. O que o teste novo realmente exercita [nao verificado]

Ele grava e relê o `RetratoFolha`, passa os endereços relidos por `portas_da_linha` e renderiza o template real sob `config.urls`, com o resolver real. Os dublês cobrem `tenant_ask` e a autorização dos chamados. A view de produção entra por `portas_e_dias_da_linha` com colaborador, relógio e portão da tela. Assim, o teste novo deixaria passar regressões na autorização real, na disponibilidade da ação vigente, na projeção por dia e no conteúdo do envelope de volta. Ele detecta, por exemplo, a perda de `pergunta_id=81` ou a ausência de `contexto_volta`. `app/folha/tests/test_retrato_destinos_no_core.py:130,271,279,295,305,313`, `app/colaboradores/views.py:1043`, `app/folha/retrato_folha.py:1015,1037`, `app/folha/portas_retencao.py:247`.

### 3. Foto antiga e revert

- **Foto antiga com endereço emitido pela base, contendo `href` e `rota`.** O leitor de acervo aceita o registro e o formatador reaproveita o `href`. Na gaveta da view, os botões diários seguem a ação vigente. A lavra no core monta linhas novas e sobrescreve a foto da chave. A sonda usa os verbos gravados e a ação vigente e retorna antes de montar links. Se existir um endereço com `href` sem `rota`, a deduplicação do leitor do acervo cai em `KeyError: 'rota'`. O formato `tela/id` tem reconstrução própria. O JSON efetivamente gravado em produção fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1099,1118,1154,1182`, `app/folha/portas_retencao.py:191,247,327`, `app/folha/retrato_folha.py:1037,1049`, `app/folha/management/commands/lavrar_retrato_folha.py:65,77`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`.
- **Foto nova após revert.** A base recebe `enderecos` como gravados e falha com `KeyError: 'href'` se deduplicar ou montar um desses botões diretamente. A gaveta diária pode funcionar quando reconstrói a ação vigente e não passa por um endereço agregado sem `href`. A próxima lavra revertida no core volta a tentar resolver `chamados` se houver a oferta da Central. Revert executado [nao verificado]. `app/chamados/services/tarefa_do_dia.py:908,1101`, `base:app/chamados/services/tarefa_do_dia.py:908,1157,1164`, `app/folha/retrato_folha.py:1037,1052`, `app/config/urls_core.py:4`.

### 4. Core e elos seguintes

Na lavra, o caminho `montar_linhas → fora_da_folha → publicacoes_dos_dias → destinos_das_datas → _publicar_endereco → update_or_create` ficou sem `reverse` de destino. Nos caminhos conferidos dos oito elos, não encontrei chamada ao formatador. O retido calado lê as linhas da foto, o vigia do fio consulta `dias_que_seguram` e o selo chama `medir` e `concluir`. Os `reverse` de férias e do modal da Central ficam na **FILA** da base, fora desses caminhos conferidos. A rodada dos oito elos com `exit 0` ou `2` e a cobertura transitiva de todos os ramos ficam [nao verificado]. `app/folha/retrato_folha.py:1220`, `app/folha/fora_da_folha.py:239,285`, `app/folha/portas_retencao.py:272`, `app/chamados/services/tarefa_do_dia.py:901,908,997`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/config/crons.py:1711,1718,1774,1812,1819,1825,1836,1846`, `app/folha/vigia_retido_calado.py:51,76`, `app/chamados/services/vigia_fio.py:584`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/ponto/services/ausencia.py:73`, `x_brief.md:31–32`.

### 5. Retenção, valor, TXT e competência

O diff atua depois de `classificar_export`, na publicação dos destinos da foto e na leitura dos botões. O TXT usa os itens classificados e os eventos e valores do fechamento. A montagem usa `ano/mês` na linha e a view registra a exportação com o mesmo `mes/ano`. O efeito operacional possível é a retomada do selo que alimenta a porta do TXT, sem mudança na regra de retenção, no valor, no conteúdo ou na competência exportada. Efeito em produção [nao verificado]. `app/folha/fora_da_folha.py:150,208,239`, `app/folha/export.py:819,829,836`, `app/folha/views.py:133,187,237,249,266`, `app/config/crons.py:1846`, `app/folha/porta_export.py:1291,1462`.

## 12/12 14:53 · sessao 9eb14114aad6 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei as três correções da a21, o censo e a mensagem de commit em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1). O cartório calcula a impressão antes de preservar a ata entregue, pula o supra quando a impressão nominal está em dia e omite o mapa ausente na chamada adiada. O piso de adesão segue lendo o dia devolvido pelo juiz. [cartorio.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1647) · [adesao.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/adesao.py:28) [nao verificado]

- O mutante 01 move a impressão para depois da saída por entrega. A lista vazia deve falhar no `assertEqual`. [Mutante 01](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_21/01-impressao-depois-da-entrega.patch:4) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:717) [nao verificado]
- O mutante 02 remove o pulo nominal. A chamada ao supra deve falhar no `assert_not_called`. [Mutante 02](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_21/02-sem-pulo-nominal.patch:4) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:744) [nao verificado]
- O mutante 03 volta a repassar `dias_por_pk=None`. A presença da chave deve falhar no `assertNotIn`. [Mutante 03](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_21/03-repassa-mapa-ausente.patch:4) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:763) [nao verificado]

A projeção é **Δ 0 consultas** no cenário com teto de **224**. A aplicação textual dos patches foi conferida. A execução do recorte, os REDs, a morte dos mutantes e a contagem SQL efetiva ficam **[nao verificado]**. O censo usa a entrega da a19 fornecida e as referências da cópia. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:23)

## 12/12 14:45 · sessao efafd2f5518a · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, motivo do RED e mutantes, depois opus verificar | onde: bin/tests/test_retencao_copias.sh:128

O produtor `wt` faz a prova por cópia. O comando `--publicar-plano-wt` grava até 60 itens no RELATO fonte. A CLI e o timer exigem o mesmo bloco no commit anunciado pelo `origin` e reconferem cada item sob o `flock` da cópia. A baixa grava a ref de rescaldo antes de `git worktree remove` e tenta `git branch -d` após a remoção. `bin/retencao_disco.py:766`, `bin/retencao_disco.py:782`, `bin/retencao_disco.py:803`, `bin/retencao_disco.py:851`, `bin/retencao_disco.py:880`, `bin/retencao_disco.py:1068`

O selo passou nas etapas **a, b, c e d**, com apply apenas em fixtures temporárias e pushes para origins bare locais. Na base, o RED mostrou a ausência da interface do produtor. Com os mutantes abaixo, as asserções das regras falharam. As seções F, G e R do selo vigente também passaram em execução local. Produção, ganho em disco e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_retencao_copias.sh:128`, `bin/tests/test_retencao_copias.sh:204`, `bin/tests/test_retencao_copias.sh:228`, `bin/tests/test_retencao_copias.sh:287`, `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:594`

### r.md

- `retencao_disco.py` ficou com **457 linhas adicionadas**, 107 acima do alvo. O excedente cobre o alcance das falhas de projeção, a resolução de montagens e o transporte Git com prazo. O selo ficou com **312 linhas**, 62 acima do alvo, para executar a baixa das vizinhas e testar separadamente os estados de publicação. `bin/retencao_disco.py:513`, `bin/retencao_disco.py:545`, `bin/retencao_disco.py:681`, `bin/tests/test_retencao_copias.sh:128`, `bin/tests/test_retencao_copias.sh:228`, `bin/tests/test_retencao_copias.sh:312`
- Para o opus, manter as provas de teto e trava nas seções F e G. Na seção R, acrescentar um cenário com plano publicado num origin bare, uma baixa `wt` concluída e uma falha injetada antes do próximo item. Conferir a linha `remove-item` e os registros de `df` antes e depois. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:594`, `bin/retencao_disco.py:883`, `bin/retencao_disco.py:950`

### Mutantes

**a. Vetos por cópia.** A asserção que exige `FICA` com o motivo da cópia vetada falha em cada subcaso. `bin/tests/test_retencao_copias.sh:89`, `bin/tests/test_retencao_copias.sh:128`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -842,6 +842,6 @@
             try:
                 _wt_prazo(restante)
-                if (p in (principal, raiz) or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928'
-                        or proibido(str(p)) or not WT_NOME.fullmatch(p.name) or p.resolve() != p or bloqueada
+                if (p in (principal, raiz) or branch == 'refs/heads/main' or False
+                        or not WT_NOME.fullmatch(p.name) or p.resolve() != p or bloqueada
                         or not sha or p in contem_copia):
                     raise WtConserva('guarda de caminho ou registro Git')
@@ -851,9 +851,9 @@
                 try:
                     try:
-                        fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
+                        pass
                     except BlockingIOError as e:
                         raise WtConserva('flock da copia ocupado') from e
                     ino = os.fstat(fd)
-                    for marcador in ('.recusa', 'LEASE_PERDIDA'):
+                    for marcador in ('LEASE_PERDIDA',):
                         if _wt_marcador(p, marcador):
                             raise WtConserva(f'{marcador} na copia')
@@ -864,7 +864,5 @@
                     if provas is None or aplicar:
                         provas = _wt_provas(raiz, restante)
-                    _wt_trilha(p, nasceu, provas)
                     _wt_git(p, sha, branch, git, restante, comum)
-                    _wt_uso(p, restante, fd)
                     tam = int(_wt_cmd(restante, ['du', '-sxB1', '--', str(p)]).stdout.split()[0])
                     prova = hashlib.sha256(os.fsencode(repr((str(p), sha, branch, nascimento, ino.st_dev,
```

**a. Controle da própria trava.** A asserção que exige `SAIRIA` quando o único FD da cópia é o da inspeção falha. `bin/tests/test_retencao_copias.sh:186`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -742,6 +742,4 @@
                 raise WtConserva(f'uso vivo por cwd do pid {proc.name}')
             for fd in (proc / 'fd').iterdir():
-                if proc.name == str(os.getpid()) and fd.name == str(trava_fd):
-                    continue  # o descritor é a própria trava da inspeção
                 try:
                     alvo = os.readlink(fd).removesuffix(' (deleted)')
```

**b. Limpeza, ancestralidade e idade.** A asserção `FICA` falha para a cópia suja, com ignorado real, fora da `main` ou com exatamente 72 h. `bin/tests/test_retencao_copias.sh:89`, `bin/tests/test_retencao_copias.sh:204`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -659,12 +659,8 @@
     if estado.stdout.splitlines() != [str(p), comum, sha] or ref != branch:
         raise WtConserva('registro, HEAD ou branch divergente')
-    if git('merge-base', '--is-ancestor', sha, 'refs/heads/main', aceitos=(0, 1)).returncode:
-        raise WtConserva('HEAD fora da main')
     status = cmd('status', '--porcelain', '-z', '--ignored=matching', '--untracked-files=all',
                  '--ignore-submodules=none').stdout
     for linha in filter(None, status.split('\0')):
         _wt_prazo(restante)
-        if linha[:2] not in ('!!', '??') or not _wt_residuo(p, linha[3:]):
-            raise WtConserva('copia suja (ignorado real)' if linha.startswith('!! ') else 'copia suja')
 
 
@@ -860,6 +856,4 @@
                     nascimento = _wt_cmd(restante, ['stat', '-c', '%W %w', str(p)]).stdout.strip()
                     nasceu = int(nascimento.split()[0])
-                    if nasceu <= 0 or agora - nasceu <= 3 * D:
-                        raise WtConserva('idade sem prova de criacao ha mais de 72 h')
                     if provas is None or aplicar:
                         provas = _wt_provas(raiz, restante)
```

**c. Porta de publicação.** Falham as asserções de plano ausente, sem push, divergente e de baixa exclusiva do item idêntico. `bin/tests/test_retencao_copias.sh:252`, `bin/tests/test_retencao_copias.sh:263`, `bin/tests/test_retencao_copias.sh:272`, `bin/tests/test_retencao_copias.sh:281`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -823,7 +823,4 @@
         restante = lambda: saldo_total() - 2.2
     try:
-        plano = _wt_publicado(raiz, restante) if aplicar else set()
-        if aplicar and not plano:
-            return 'wt', acao, 0, 0
 
         def git(*a, **kw):
@@ -835,9 +832,6 @@
         comum = git('rev-parse', '--path-format=absolute', '--git-common-dir').stdout.strip()
         contem_copia = {pai for p, *_ in registros for pai in p.parents}
-        nomes = {nome for nome, _, _ in plano}
         provas = None
         for p, sha, branch, bloqueada in sorted(registros):
-            if aplicar and p.name not in nomes:
-                continue
             try:
                 _wt_prazo(restante)
@@ -872,6 +866,4 @@
                     item = p.name, tam, prova
                     if aplicar:
-                        if item not in plano:
-                            raise WtConserva('item divergente do plano publicado') [nao verificado]
                         st = p.stat(follow_symlinks=False)
                         if (st.st_dev, st.st_ino) != (ino.st_dev, ino.st_ino):
```

**d. Teto.** Falha a asserção `subprocesso ultrapassou o teto`. `bin/tests/test_retencao_copias.sh:304`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -513,5 +513,5 @@
 
 def _wt_cmd(restante, args, aceitos=(0,)):
-    saldo = _wt_prazo(restante)
+    saldo = 60
     try:
         # O timeout externo alcança o grupo, inclusive transportes filhos do Git.
```

## 12/12 14:45 · sessao b0f69f8041b7 · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: devolver ao chat a divergencia dos prazos e a necessidade de corrigir medidor e placar antes do pouso | onde: bin/encadeado.sh:88

## 1. Grade de dinheiro, lavra, export e retrato

A tabela compara a base do diff com a c22. Os horários são diários, salvo indicação. `—` na coluna de argumentos indica que a grade não passa argumento próprio. Os comandos Django recebem `--schema=juliani` nos dois lados. `N` indica um disparo para cada empresa, na ordem **2, 3, 4**. Nas linhas de relógio, `depende` declara a ordem para os contratos e o placar. A espera por arquivo acontece nos elos. O crontab efetivamente instalado e o impacto em valores de folha ficam [nao verificado]. `app/config/crons.py:17–38,1958–1978,2020–2040`, `app/core/management/commands/pipeline_placar.py:14,128–134`, `bin/encadeado.sh:88–107`.

| Comando | Argumentos nos dois lados | `--apply` | Dependência nos dois lados | Base → c22 e mudança além do horário |
|---|---|---|---|---|
| `gerar_celulas` | — | Não | `lavrar_foto_folgas`, declarada | **05:50 → 05:50**. Célula criada pode disparar recálculo mensal. `app/config/crons.py:467–468,1235–1244`, `app/ponto/portas/celula.py:1066`. |
| `vigia_de_hora` | `--empresa N --apply` | Sim | Nenhuma declarada | **A cada 10 min → igual**, empresas no mesmo minuto. Julga pelo cartório e emite evento de prazo. `app/config/crons.py:401–404`, `app/ponto/services/vigia_de_hora.py:103–124,181–186`. |
| `consumir_eventos_celula` | — | Não | Lê o outbox, sem espera de arquivo | **A cada minuto → igual**. O consumidor pode aplicar decisão de HE. `app/config/crons.py:429–430`, `app/chamados/reconciliador.py:1609`, `app/ponto/services/ponta_pequena.py:86–105`, `app/ponto/portas/he.py:245–250,409–411`. |
| `pre_fechamento` | `--apply` | Sim | Nenhuma | **05:25 → 05:35**. A entrada muda só de hora. O comando grava pauta do DP. `app/config/crons.py:445–448`, `app/folha/management/commands/pre_fechamento.py:7–14,55–65`. |
| `lavrar_foto_folgas` | `--apply` | Sim | Nenhuma | **05:47 → 05:47**. A foto alimenta a geração de células. `app/config/crons.py:449–468`. |
| `termometro_regua` | `--avaliar --lavrar` | Não | `gerar_celulas`, declarada | **06:00 → 06:00**. `app/config/crons.py:468–470`. |
| `reconciliar_grade` | `--empresa 2,3,4` em uma chamada | Não | `gerar_celulas` e `termometro_regua`, declaradas | **06:20 → 06:19**. Só o horário. É a dependência declarada do cartório e do detector. `app/config/crons.py:502–504,657,672`. |
| `processar_cartorio` | `--empresa N --apply` | Sim | `reconciliar_grade`, declarada. Ao terminar, chama a corrente em cada empresa | **06:27/06:29/06:31 → 06:27/07:10/07:22**. Passo de 2 min vira `(0,43,55)`, com virada de hora. A chamada `--corrente processar_cartorio` permanece, mas a espera do primeiro elo muda. A lavra pode disparar recálculo. `app/config/crons.py:29–38,672,1606–1634,2029–2040`, `app/ponto/services/cartorio.py:2183–2213`, `app/ponto/portas/celula.py:1115–1134,1374–1394`. |
| `supra_juiz` | `--empresa N --executar` | Não, escreve com `--executar` | `processar_cartorio`, declarada | **06:54/06:56/06:58 → 07:31/07:34/07:35**. Passo de 2 min vira `(0,3,4)`, alterando o espaçamento. Continua a retratar cobranças pela porta. `app/config/crons.py:29,649`, `app/ponto/management/commands/supra_juiz.py:205–219`. |
| `supra_juiz` | `--empresa N --encerrada --alarme` | Não | `apurar_furos_diarios`, declarada | **07:25/07:27/07:29 → 08:11/08:14/08:15**. Mesmo ajuste de passo. Vigia da competência anterior. `app/config/crons.py:652`, `app/docs/CRONS.md:128–132`. |
| `supra_juiz` | `--empresa N --alarme` | Não | `apurar_furos_diarios`, declarada | **07:33/07:35/07:37 → 08:20/08:23/08:24**. Mesmo ajuste de passo. Vigia da competência corrente. `app/config/crons.py:656`, `app/docs/CRONS.md:133–135`. |
| `flip_automatico` | `--competencia --apply` | Sim | `detectar_par_relampago` e `processar_cartorio`, declaradas | **07:12 → 07:49**. Só o horário da entrada. A mudança de tipo pode disparar `recalcular_por_evento` e chegar a `recalcular_fechamento_mes`. `app/config/crons.py:757`, `app/ponto/management/commands/flip_automatico.py:64–91`, `app/ponto/services/flip_batida.py:49–54`, `app/ponto/registro_batida.py:254–262,358–373`, `app/ponto/services/fechamento.py:2188–2195`. |
| `detectar_par_relampago` | `--dias 2 --apply` | Sim | `reconciliar_grade`, declarada | **06:26 → 06:26**. A linha é contexto inalterado no diff. A escrita é do sinal para revisão. `app/config/crons.py:657`, `app/ponto/management/commands/detectar_par_relampago.py:244–278`. |

Também conferi as lavras fixas que mudam de hora. Em cada linha abaixo, comando, argumentos e dependência declarada valem na base e na c22. `--lavrar` está escrito onde é a flag usada. `app/config/crons.py:529–580,647,693–699`.

| Lavra | Argumentos | `--apply` | Dependência declarada | Base → c22 |
|---|---|---|---|---|
| `lavrar_fase_conflitante`, `lavrar_vigencia_sem_trilha`, `lavrar_vigencia_impossivel` | `--apply` | Sim | `reconciliar_vinculo` | **07:14/07:16/07:17 → 07:53/07:55/08:16**. `app/config/crons.py:541–546`. |
| `lavrar_teto_do_dia` | `--apply` | Sim | `supra_juiz` | **07:42 → 08:28**. `app/config/crons.py:555–563`. |
| `lavrar_jornada_lixo` | `--apply` | Sim | Nenhuma | **07:31 → 08:29**. `app/config/crons.py:574–580`. |
| `lavrar_previsto_cego` | `--apply` | Sim | `reconciliar_vinculo` | **07:33 → 08:30**. `app/config/crons.py:548–556`. |
| `lavrar_furo_sem_canal` | `--apply` | Sim | `processar_cartorio` | **07:36 → 08:31**. `app/config/crons.py:564–572`. |
| `detectar_vinculo_divergente` | `--lavrar` | Não | `detectar_par_relampago` | Segundas **06:52 → 07:36**. `app/config/crons.py:647`. |
| `censo_fase_12x36` | `--min-plantoes 6 --lavrar` | Não | `reconciliar_vinculo` | **07:38 → 08:33**. `app/config/crons.py:686–694`. |
| `esmeril_espelho` | `--apply` | Sim | `processar_cartorio` | **08:30 → 08:52**. `app/config/crons.py:695`. |

**Corrente por arquivo.** Nenhum elo tinha ou ganha horário próprio. Os comandos, argumentos de negócio e arquivos esperados permanecem. O quarto argumento **do wrapper** muda em todos os elos, de teto contado a partir do início da espera para `prazo_epoch` absoluto. O primeiro prazo na c22 é **07:28:27** (`07:22 + 87 s + 5 min`). Cada prazo seguinte soma a duração orçada do elo anterior. O wrapper só verifica o limite enquanto falta carimbo. As horas abaixo são **limites para a espera**, não horários de disparo. `app/config/crons.py:1641–1647,1973–2001`, `app/core/management/commands/crons.py:41–48`, `app/config/orcamento_cron.py:32–50`, `app/config/crons_duracao.json:10–124`, `bin/encadeado.sh:70–99` e lado removido no `x_diff_c22a.patch`.

| Comando do elo | Argumentos em ambos | `--apply` | Carimbo esperado em ambos | Base, espera relativa → c22, prazo |
|---|---|---|---|---|
| `apurar_furos_diarios` | — | Não | `processar_cartorio`, empresas 2/3/4 | **900 s → 07:28:27**. `app/config/crons.py:1641–1647`. |
| `disparar_perguntas_competencia` | `--comp-corrente --alarme` | Não | `apurar_furos_diarios` | **900 s → 07:29:48**. `app/config/crons.py:1658–1660`. |
| `reconciliar_perguntas_orfas` | `--alarme` | Não | `disparar_perguntas_competencia` | **900 s → 07:31:36**. `app/config/crons.py:1663–1664`. |
| `lavrar_deslogados` | `--apply` | Sim | `reconciliar_perguntas_orfas` | **900 s → 07:32:06**. `app/config/crons.py:1676–1678`. |
| `lavrar_he_pendente` | `--apply` | Sim | `lavrar_deslogados` | **1.800 s → 07:32:36**. `app/config/crons.py:1692–1694`. |
| `recusar_ponta_pequena` | `--alarme` | Não | `lavrar_he_pendente` | **900 s → 08:27:20**. `app/config/crons.py:1696–1707`. |
| `vigiar_txt_dominio` | `--alarme` | Não | `recusar_ponta_pequena` | **900 s → 08:29:04**. Compara o TXT vigente. `app/config/crons.py:1730–1732`, `app/folha/management/commands/vigiar_txt_dominio.py:8–10`. |
| `lavrar_retrato_folha` | `--apply` | Sim | `vigiar_txt_dominio` | **900 s → 08:30:00**. Grava o retrato da folha. `app/config/crons.py:1770–1772`, `app/folha/management/commands/lavrar_retrato_folha.py:65–81`. |
| `vigiar_pausa_export` | `--alarme` | Não | `lavrar_retrato_folha` | **900 s → 08:31:18**. `app/config/crons.py:1794–1796`. |
| `vigiar_retido_calado` | `--alarme` | Não | `vigiar_pausa_export` | **900 s → 08:31:48**. `app/config/crons.py:1801–1803`. |
| `vigiar_fio_morto` | `--alarme --alarme-passivo` | Não | `vigiar_pausa_export` | **900 s → 08:32:18**. `app/config/crons.py:1857–1859`. |
| `vigiar_carimbo_sem_registro` | `--alarme` | Não | `vigiar_fio_morto` | **900 s → 08:38:33**. `app/config/crons.py:1895–1897`. |
| `vigiar_ausencia_x_veredito` | `--alarme` | Não | `vigiar_carimbo_sem_registro` | **900 s → 08:39:45**. `app/config/crons.py:1902–1904`. |
| `vigia_pareador_celula` | `--alarme` | Não | `vigiar_ausencia_x_veredito` | **900 s → 08:40:15**. `app/config/crons.py:1908–1910`. |
| `lavrar_cxr_do_motor` | `--apply` | Sim | `vigia_pareador_celula` | **900 s → 08:40:45**. `app/config/crons.py:1919–1921`. |
| `selo_leitores_no_mesmo_numero` | `--rollout --origem cron` | Não, carimba sem a flag | `lavrar_cxr_do_motor` | **900 s → 08:58:18**. Carimba a porta do export. `app/config/crons.py:1922–1931`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:83–86,343–351`. |

O recálculo avulso de competência e a emissão de novo TXT ficam por ato. Na grade, o recálculo pode nascer dos eventos acima. Os elos do export conferem o TXT, vigiam a porta e lavram a medição que a porta lê. `app/config/crons.py:1106–1110,1235–1244,1730–1732,1794–1796,1922–1931`.

## 2. Detector e conta da duração

- **Detector.** A chamada de negócio exata é `docker exec saas_core python manage.py tenant_command detectar_par_relampago --schema=juliani --dias 2 --apply`. Confere com o resultado pedido no aval. A remoção do `--retratar` já está na base exibida pelo diff, e o parser da c22 registra a retirada das opções do auto-retratador. O único dry do aval usa a mesma chamada sem `--apply`, e a contagem sai em `DRY: N candidato(s) a sinal`. Contagem real [nao verificado]. `cron_pousa_1212_1440.txt:1`, `app/config/crons.py:17–21,657,2020–2029`, `app/ponto/management/commands/detectar_par_relampago.py:214–228,274–278`.
- **Duração.** A fórmula continua **p95 da janela de sete dias × 1,5, arredondado e com piso de 30 s**. Mudam as amostras e o uso da medida: a grade instalada passa a filtrar a hora, a chave ganha empresa, o filtro aceita `exit 0/2`, o orçamento passa a usar cada disparo e a espera da corrente passa a usar prazo absoluto. A sombra passa a começar no piso **00:13**, com `--dump-agora`, e a medida verifica se cabe antes de **04:00**. `bin/crons_duracao.py:31–74,77–118`, `app/config/orcamento_cron.py:11–50,67–112`, `app/config/crons.py:224–242,284–305,384–388`.
- **Palavra anterior.** O orçamento por **nome + empresa** está no `POUSA-E-RESPONDE-0512-1045`. O `CRON-TETO-DA-GRADE-0612-0020` autorizou expressamente substituir os 900 s do primeiro elo por **disparo + maior passo + duração da última empresa + folga**. A virada da sombra está no `SOMBRA-DA-VIRADA-0412-0610`, e o dump próprio está na decisão registrada no RELATO. O uso do crontab instalado também aparece na entrega registrada. Um corte literal do Ronald aprovando a classificação específica por `exit 0/2` ou a fórmula de acumulação para cada elo posterior fica [nao verificado]. `app/docs/PROMPTS.md:3467,3527,3530–3531,3560`, `app/docs/RELATO.md:3221,8066`, `bin/crons_duracao.py:35–36`, `app/config/orcamento_cron.py:40–50`.

## 3. Bloqueios e resposta à conferência anterior

1. **O aval resolveu o horário do flip. Ainda há divergência de escopo na espera da corrente.** Os horários novos, inclusive o `07:12 → 07:49`, estão expressamente aceitos. Para os elos de folha e export, porém, a c22 muda quando a falta do mesmo arquivo impede a execução. Isso é uma mudança operacional da dependência, além da mudança de horário. O teto derivado já tinha aval anterior, mas o texto de 14:40 proíbe mudar a dependência de cron de dinheiro e não nomeia essa exceção. Pela L-004, a conferência volta ao chat para fechar esse ponto. `cron_pousa_1212_1440.txt:1`, `app/config/crons.py:757,1770–1772,1929–1931`, `bin/encadeado.sh:70–99`, `app/docs/PROMPTS.md:3560`, `app/docs/LEIS.md:62`, `CLAUDE.md:31–32`.
2. **O medidor ainda admite ensaio `FALHOU`.** A distinção do `check` foi corrigida para render falho `1` e diff encontrado `2`. A sombra, porém, pode gravar `FALHOU` e sair pelo `echo` final com `0`, que o medidor aceita. O filtro semanal também compara hora e minuto sem conferir o dia da semana. O aval novo não responde a esse ponto. É bug no caminho que esta obra muda, e a LEI-AKITA 6 manda curá-lo antes de fechar a fatia. Ocorrência no host [nao verificado]. `bin/crons.sh:18–23`, `bin/sombra.sh:526–539,583`, `bin/crons_duracao.py:35–36,92–101`, `app/config/crons.py:2464–2480`, `CLAUDE.md:9,24–25`.
3. **O falso alarme do placar continua e já existe na base.** O diff muda `esperados()` para usar o deslocamento por empresa. O lookup de dependência permanece: `detectar_intervalo_ausente/-` procura `processar_cartorio/-`, enquanto o calendário do cartório cria chaves `2`, `3` e `4`. A base já expandia as empresas e já tinha a mesma aresta e o mesmo lookup. As “91 entradas sem erro” registradas no `PROXIMO` não demonstram essa consulta, e a entrada das 14:02 manda a cura para a próxima árvore. O aval novo não resolve o achado. A LEI-AKITA 6 também se aplica aqui. Alarmes reais [nao verificado]. `app/core/management/commands/pipeline_placar.py:40–53,128–134`, `app/config/crons.py:534,672`, `x_diff_c22a.patch` (hunks de `esperados` e dessas duas entradas), `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:2,30` (anexo), `CLAUDE.md:9,24–25`.

## 4. Rito e demais divergências

- **Inteira, integral, recibo e vez.** As condições do aval cabem no `PROXIMO`. O anexo registra a inteira c22 verde às 13:50. Integral dos três selos, laudo final com **EFEITO**, recibo `APROVA-DIFF` do diff que pousa e chegada da vez ficam [nao verificado]. Se a cura exigir remontagem, a certificação e o recibo precisam corresponder à nova árvore. A L-105 pede pouso próprio para instrumento, separado de produto. A L-126 atribui a execução em produção ao Code. `cron_pousa_1212_1440.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:2,19,27,29–30` (anexo), `app/docs/LEIS.md:131,133,147`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`, `.claude/skills/codex-e-agentes/SKILL.md:28–34`.
- **Ordem compatível com o ato único.** Guardar `crontab -l` na pasta da obra antes da troca. Fazer **merge → commit → `bin/deploy.sh`** sem intercalar outra etapa. Com a árvore nova disponível ao render, fazer `install --seco`, o dry único com contagem no RELATO, `install` e `check`. O backup automático do `install` usa outro caminho. O `install` substitui o crontab inteiro e pode sair `0` mesmo se `crontab -` falhar, por isso o `check` verde é a confirmação prevista no rito. Prévia, backup, dry, instalação e check no host [nao verificado]. `cron_pousa_1212_1440.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:11,19,27` (anexo), `app/docs/LEIS.md:131,133`, `bin/crons.sh:18–30`.
- **CRON-15 e retroativo.** Retirar a marca com a cura é o que manda a trilha A. O `pre_fechamento` da c22 continua no relógio, portanto a árvore não entrega o disparo por carimbo da sombra descrito na trilha B. O `PROXIMO` registra **12/12 às 23:59** como prazo e põe **14/12 às 23:59** como pergunta separada. Prorrogação efetiva [nao verificado]. O retroativo de **27/11 a 10/12** fica fora da execução pelo novo aval. Registro atualizado no BACKLOG vivo e do aval no CORTES vivo [nao verificado]. `app/docs/PROMPTS.md:3530–3531,3560`, `app/config/crons.py:448`, `app/core/management/commands/crons.py:35–55`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:8,19` (anexo), `cron_pousa_1212_1440.txt:1`.
- **Dois descompassos de documentação.** A L-083 ainda menciona **03:30** para o reload de segurança. A consulta de horários e a grade trazem **04:16**, e o ramo de reload agendado mantém a isenção do carimbo. A consulta também descreve `vigiar_retido_calado` como paralelo, enquanto o wrapper percorre os elos em série. Isso explica por que seus 30 s entram no orçamento antes de `vigiar_fio_morto`. `app/docs/LEIS.md:110` (cópia), `x_vivo.md`, trecho `LEIS.md:112`, `.claude/skills/crons-e-tabuleiro/SKILL.md:21–26`, `app/docs/CRONS.md:38,61–62`, `app/config/crons.py:360,1801–1803,1857–1859`, `bin/deploy.sh:132–145,231–235`, `bin/encadeado.sh:54–68`, `app/config/orcamento_cron.py:47–50`.

## 12/12 14:44 · sessao 9adbf127c463 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: devolver o aval ao Ronald para acertar a lei citada, o alcance por competência e o adendo à matriz da PAR | onde: app/docs/PROMPTS.md:2852

### 1. O previsto se desconta uma vez por jornada

O corte **V3-HE-ANCORA de 31/10** dá a regra da conta: “HE = tempo trabalhado depois de cumprida a jornada do dia”. A **L-085** dá o dia que fornece o previsto: “A JORNADA PERTENCE AO DIA DE INICIO”, inclusive para DSR. Em dois pares que o juiz reconhece como uma jornada, a base elegível dos pares consome o mesmo previsto em ordem cronológica, uma vez. A L-024 dá a fonte do previsto e a L-097 governa quais minutos entram na base da HE. [app/docs/RELATO-ARQUIVO.md:48142] [app/docs/LEIS.md:75,115,117]

**Bloqueio 1 — a premissa do aval confere só como histórico do pareamento.** O V3 de 23/11 dizia “nenhum corte por duracao, so vao >= 11 h” e mantinha a apuração da HE. O V4 o substituiu inteiro, e o **V6 vigente** preserva o separador por classe e a pausa da ata. Portanto, vão menor que 11 h, sozinho, é insuficiente para provar jornada única. O desconto único vem do V3-HE-ANCORA aplicado à jornada julgada pela regra vigente. [he_12x36_1212_1440.txt:1] [app/docs/PROMPTS.md:2829,2839,2852] [app/docs/RELATO-ARQUIVO.md:48142] [nao verificado]

### 2. Onde a p37 recalcula 08, 09 e 10

| Caminho | O que o segura na p37 |
|---|---|
| **Botão, comando com `--apply` e recálculo por evento** de batida, célula, HE, folga aceita ou disputa | Chegam a `recalcular_fechamento_mes`. O veto exige **linha na `GUARDA_COMPETENCIA` e TXT vigente para a empresa**. Só há linha para **09/2026**. A **08 entregue** pode recalcular e gravar, com Pauta DP se os campos mudarem. A **10** saiu da guarda pela GUARDA-10-B. O corte registrou pagamento manual sem TXT à época. TXT vigente da 10 na data do aval [nao verificado]. [app/ponto/views.py:1276] [app/ponto/management/commands/recalcular_fechamento.py:121–132] [app/ponto/services/fechamento.py:39–52,624–635,839–844,1877–1889,1979–1985,2188–2206] [app/docs/BACKLOG.md:2135,2144] |
| **Portas de ato com veto próprio** | A revisão de batida pula competência exportada. A lavra mensal no ato E4B verifica a competência-alvo e barra a entregue ou trancada. O Plano de Folgas deriva o devido da guardada em memória e usa o escritor nas demais. Esses vetos pertencem a cada porta. [app/ponto/services/fechamento.py:2232–2249,2276–2299] [app/escala/folgas.py:834–849] |
| **REGEN e lavra diária** | `regenerar_em_exportada` passa o motivo à porta de célula, chama o mesmo escritor mensal e pede o retrato do `DiaPago`. O motivo abre a guarda própria da célula, mas o mensal e o retrato continuam sujeitos à guarda da 09. O comando `lavrar_dias_pagos` roda o motor quando a empresa está sem entrega e encaminha a entregue ao retrato do gravado. [app/ponto/portas/regen_exportada.py:264–283] [app/ponto/portas/celula.py:239–247] [app/ponto/services/fechamento.py:839–844] [app/ponto/services/dia_pago.py:488–500] [app/ponto/management/commands/lavrar_dias_pagos.py:106–132] |
| **Leituras online, espelho e TXT** | `fechamento_lido` e a geração de TXT pela tela chamam o mensal em memória. A leitura comum da 09 guardada devolve o gravado. O espelho também tem apuração direta por fatia, e `calcular_devido=True` permite medir a 09 em memória. O comando separado de regerar TXT parte do mensal gravado e só substitui o arquivo mediante ato. [app/ponto/services/fechamento.py:658–662,777–790,2114–2122] [app/ponto/services/espelho.py:1204–1224] [app/folha/views.py:181–188,264–269] [app/folha/management/commands/regerar_txt_dominio.py:90,118–129] [app/folha/export.py:823–828] |

**Bloqueio 2 — uma troca irrestrita no motor pode alcançar 08 e 10.** Numa jornada elegível, o novo valor pode aparecer na leitura online e chegar ao mensal e ao `DiaPago` quando um caminho de escrita recalcular. A guarda preserva a escrita mensal da 09 entregue. A redação “ABERTA (11 em diante)” mistura o estado de entrega por empresa com um horizonte de competência. “11+” por si só também alcançaria uma competência posteriormente entregue. Valor, rubricas e quantidade de linhas que mudariam [nao verificado]. [he_12x36_1212_1440.txt:1] [app/folha/export.py:661–679] [app/ponto/services/fechamento.py:976,1199–1204,1359,1380,1442] [app/docs/LEIS.md:156]

A **L-124** permite horizonte declarado no mecanismo existente, `cartorio.versao_para`, que consulta a competência pelo calendário da empresa. Ela preserva o rejulgamento de fato novo em qualquer competência. Um `if` por mês civil ou um veto geral a recalcular competência antiga dentro do motor contraria esse contrato. A p37 ainda precisa de um desenho de alcance para distinguir a aplicação da cura, o rejulgamento por fato novo e a medição do devido da 09. [app/docs/LEIS.md:145,155–156] [app/ponto/services/cartorio.py:162–166,284–303] [app/ponto/services/fechamento.py:658–662]

### 3. Encaixe na PAR

**Bloqueio 3 — o `!` cobre o motor, mas a fatia amplia a matriz vigente.** O contrato de 11/12 limita a PAR aos casos **7, 10 e 14** e protege os nove casos que já batiam. O PROXIMO separou o achado de HE/DSR, e o BACKLOG vivo exigiu `!` próprio para `ponto/motor_calculo_v2.py`. O aval nomeia esse `!` e pode registrar a PAR como dona por adendo explícito à matriz. A prova de impacto na 11, por colaborador e rubrica pela função real e publicada no RELATO, cabe nesse adendo. A certificação segue pela bateria da regra. [app/docs/PROMPTS.md:3755 no vivo anexado] [logs/PAR-PELO-TURNO/PROXIMO.md:28–31] [app/docs/BACKLOG.md:2424 no vivo anexado] [he_12x36_1212_1440.txt:1] [CLAUDE.md:119] [app/docs/LEIS.md:136,154]

O V6 preserva o separador, as batidas e as portas, e proíbe duplicar a noite ou tocar a exportada. O sítio do desconto por par está em `Motor12x36.calcular_periodo`, compartilhado também com Plantão e Intermitente. Uma edição geral nesse corpo precisa demonstrar que o efeito fica restrito ao ciclo 12×36 autorizado. Arquivos que um patch futuro efetivamente tocaria [nao verificado]. [app/docs/PROMPTS.md:2852] [app/ponto/motor_calculo_v2.py:3274–3293,3977–3980,3985–3995,4007–4016]

### 4. Pauta DP da 09

**Há rito escrito.** A L-092, no alcance preservado pela regra da guardada, manda levar os dois números ao DP. O comando `pauta_pago_x_devido_exportada` recebe lista fechada, mede em `dry` por padrão, exige reversão para escrever e confere o hash do gravado. Há precedente nominal para a 09. A Pauta DP com o gravado intacto é compatível com a lei. A contradição é usar “11 em diante” como veto geral ao rejulgamento de fatos antigos. [app/docs/LEIS.md:125,145,155–156] [app/docs/PROMPTS.md:2963] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:65–94,151–157,183–203,218–224]

**Na p37, o comando manual precisa de atenção antes de servir à 09.** Ele chama `somente_leitura=True` sem `calcular_devido=True`. Na guardada, em estado estável, isso compara o gravado com o próprio gravado. A leitura real do devido em memória já existe e é usada pelo Plano de Folgas. O anexo traz exposição de **11 colaboradores e 25 dias na 09** e **9 colaboradores e 12 dias na 11**. Lista nominal, diferença por rubrica e pagamento efetivo [nao verificado]. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–132] [app/ponto/services/fechamento.py:777–790] [app/escala/folgas.py:839–849] [logs/PAR-PELO-TURNO/PROXIMO.md:30–31] [he_12x36_1212_1440.txt:1]

### 5. Entrega ao construtor

O item 5 é condicionado à ausência de divergência. A conferência fica no aval e nas portas acima, antes do despacho de construção. A identificação da árvore como p37 vem do PROXIMO. Confirmação independente do hash via Git [nao verificado]. [he_12x36_1212_1440.txt:1] [logs/PAR-PELO-TURNO/PROXIMO.md:29]

## 12/12 14:40 · sessao da48bbc5b8d4 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: CONTINUAR com a correção da fixture | onde: app/escala/tests/test_horarios_por_dia.py:68

**DECIDIDO PELA LEI L-110: CONTINUAR | contestável.** Os mesmos dois testes acionaram o LACO-SUITE em c28 e c29. Na c29, ambos chegaram à guarda do piso com 0 min no turno padrão de 9 h. O corte das 16:15 manda recusar esse cadastro sem indenização ou SDF. O aval das 12:25 manda a guarda consultar `intervalo_cadastrado`, como faz a cópia. A L-110 dá precedência à regra do cadastro sobre o comportamento anterior. (`x_falhas.txt:5`, `x_falhas.txt:13`, `CLAUDE.md:193`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:136`, `app/docs/CORTES.md:52`, `x_aval_1615.txt:1`, `x_aval_desenho_1225.txt:1`, `app/escala/models.py:633`)

### 1. O que deve salvar

- **09:00–18:00 com zero de pausa efetiva deve ser recusado**, dadas as condições do corte. A fixture chama `clean()` diretamente, com o modo padrão `fixo`. Nesse modo, sem janela, o juiz devolve zero. O código antigo pulava a guarda do padrão quando faltava a janela fixa e também pulava o piso de um HPD sem par de pausa. (`app/escala/tests/test_horarios_por_dia.py:65`, `app/escala/tests/test_horarios_por_dia.py:88`, `app/escala/models.py:104`, `app/escala/models.py:582`, `app/ponto/juiz_batida.py:147`, `app/escala/models.py:593` e `app/escala/models.py:615` no lado removido de `x_diff_base_c29.patch`)
- **Os mesmos campos omitidos em `save()` podem gravar com pausa de 60 min.** O modelo deriva o modo `duracao` antes de `full_clean()` quando falta um par fixo, e o campo de duração tem default de 60. Já `intervalo_duracao_min=0` nesse caminho chega à guarda como zero. (`app/escala/models.py:110`, `app/escala/models.py:804`, `app/ponto/juiz_batida.py:147`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13`)

### 2. De quem é o vermelho

**Da fixture de validação do HPD.** O sábado 08:00–12:00 pode ficar sem pausa, e `None` é aceito como HPD vazio. Nos dois testes, a violação vem do turno padrão de 9 h usado nos demais dias. (`app/escala/tests/test_horarios_por_dia.py:88`, `app/escala/models.py:17`, `app/escala/models.py:619`, `app/escala/models.py:695`, `x_falhas.txt:17`)

| Porta | O que a cópia mostra |
|---|---|
| Admin | O objeto passa pelo `ModelForm` antes de `save_model`. O modo fixo sem janela encontra a guarda nessa validação. A escrita delega à mesma porta de cadastro. (`app/escala/admin.py:11`, `app/escala/services/cadastro_tipo.py:376`, `app/escala/models.py:347`) |
| Wizard e testes vizinhos | O wizard preserva o default ou o valor existente quando a duração vem vazia, grava `0` quando enviado e apresenta a `ValidationError`. Há testes que esperam salvar 09:00–18:00 sem **janela fixa**, com 60 min por duração. (`app/escala/services/cadastro_tipo.py:240`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/views_wizard.py:108`, `app/escala/tests/test_cadastro_tipo_service.py:47`, `app/escala/tests/test_intervalo_modo_hpd.py:53`) |
| Importação e comando | A importação AEJ da interface responde 410. A sincronização externa via banco fica [nao verificado]. O comando de reclassificação chama `save(update_fields=['tipo_base'])`, que roda a guarda inteira e pode recusar uma escala com zero efetivo mesmo quando a mudança pedida é só de classificação. (`app/ponto/views.py:58`, `app/ponto/management/commands/diff_reclassificar_partido.py:255`, `app/escala/services/cadastro_tipo.py:136`, `app/escala/models.py:812`) |
| Edição de tipo existente | A edição volta a validar a pausa. O aval cita a escala 157, e o teste do quadro simula um cadastro legado de 0 min inserido por `bulk_create`. Os campos reais da 157 e a dependência operacional de editar mantendo zero ficam [nao verificado]. (`x_aval_1615.txt:1`, `app/escala/views_wizard.py:102`, `app/escala/services/cadastro_tipo.py:309`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:129`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:141`) |

A ressalva de **SDF** merece conferência no Opus final. O aviso da tela menciona SDF, mas a guarda do piso de 60 só dispensa pelo campo `intervalo_indenizavel`. Um SDF cadastrado como semanal, com jornada acima de 6 h e pausa zero no dia trabalhável, cai na recusa pela leitura do código. A ocorrência em produção fica [nao verificado]. (`x_aval_1615.txt:1`, `x_aval_desenho_1225.txt:1`, `app/docs/BACKLOG.md:1747`, `app/templates/escala/tipos_lista.html:35`, `app/escala/models.py:582`, `app/escala/models.py:844`)

### 3. Diff mínimo

Uma linha na fixture compartilhada, com o mesmo par 13:00–14:00 usado pela classe vizinha. Permanecem as chamadas a `clean()`, o sábado de 4 h sem pausa, o caso `None` e as quatro asserções de erro de forma. (`app/escala/tests/test_horarios_por_dia.py:27`, `app/escala/tests/test_horarios_por_dia.py:65`, `app/escala/tests/test_horarios_por_dia.py:71`, `app/escala/tests/test_horarios_por_dia.py:88`)

```diff
diff --git a/app/escala/tests/test_horarios_por_dia.py b/app/escala/tests/test_horarios_por_dia.py
--- a/app/escala/tests/test_horarios_por_dia.py
+++ b/app/escala/tests/test_horarios_por_dia.py
@@ -65,7 +65,8 @@ class ValidarHorariosPorDiaTest(TestCase):
     def _te(self, hpd):
         return TipoEscala(
             descricao='6x1', tipo_ciclo=TipoEscala.CICLO_6x1,
             hora_inicio=datetime.time(9, 0), hora_fim=datetime.time(18, 0),
+            hora_inicio_intervalo=datetime.time(13, 0), hora_fim_intervalo=datetime.time(14, 0),
             horarios_por_dia=hpd, codigo='AUTO')

     def test_dia_fora_de_0_6_barra(self):
```

### 4. Outra fixture fora do caminho da guarda

**Sim.** `MarcosDefLeHpdTest` monta em memória HPDs úteis de 09:00–18:00 sem pausa em modo fixo. Os testes consultam marcos e colunas, sem passar por `clean()` ou `save()`. O teste do juiz também monta deliberadamente um turno fixo de 9 h sem janela e verifica o retorno de zero, exercitando o leitor. Já `RG_DNA` grava 09:00–18:00 sem janela pelo caminho normal, com os 60 min do default. O anexo da c29 traz o total da suíte e os erros, portanto a execução individual desses vizinhos fica [nao verificado]. (`app/escala/tests/test_marcos_def_hpd.py:13`, `app/escala/tests/test_marcos_def_hpd.py:27`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:207`, `app/ponto/tests/test_rg_dna.py:11`, `app/escala/models.py:110`, `x_falhas.txt:13`)

Diff proposto em leitura estática. O próximo passo é aplicar a linha, rodar a classe e depois a suíte, e colher o Opus final novo. Resultado pós-diff e confirmação Git do hash [nao verificado]. (`CLAUDE.md:194`, `x_aval_desenho_1225.txt:1`) [nao verificado]

## 12/12 14:33 · sessao 0fd1403190e6 · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: verde | proximo: conferir a arvore integrada com a main antes do pouso | onde: app/ponto/services/fechamento.py:1953

### BLOQUEIO

- **Nenhum na c4 fornecida.** O achado da guarda fixa está fechado. O **`m4`** fixa `(9, 2026)` nos dois escritores e cai com **2 falhas**. Os dois testes novos põem outubro na guarda e exigem setembro invalidado e outubro intacto, incluindo `atualizado_em`. O anexo registra 72 testes verdes na c4 e 19.943 na volta inteira. `x_provas.txt:1` · `x_provas.txt:5` · `x_provas.txt:6` · `x_provas.txt:48` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:81` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:90`
- **Os dois escritores preservam todas as chaves da guarda.** `invalidar_previsto` exclui cada par exato `(mês, ano)` e zera `previsto_em` nas demais linhas elegíveis. `invalidar_fechamento` pula cada par guardado antes da contagem de `somente_leitura` e do update. Fora da guarda, zera `derivado_em`. Ambos avançam `atualizado_em` nas linhas que invalidam, inclusive em exportada sem chave na guarda. `app/ponto/services/fechamento.py:1953` · `app/ponto/services/fechamento.py:1997` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:68`
- **Main.** O anexo veio vazio e a cópia veio sem metadados Git. A cura se mantém se a integração preservar os dois filtros e os chamadores passarem por eles. O delta real da main, a árvore integrada e a existência de chamador novo que contorne os filtros ficam **[nao verificado]**. `app/ponto/services/fechamento.py:1957` · `app/ponto/services/fechamento.py:2000`
- **Escopo.** O diff deixa o gravado de 09/2026 fora dos dois updates, inclusive os carimbos. A mudança de produção apenas restringe as linhas elegíveis para invalidação. Nenhuma rubrica é escrita e nenhum motor é chamado pelo trecho alterado. Em produção, o estado efetivo da 09 fica **[nao verificado]**. `x_diff_base_c4.patch:1` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1956` · `app/ponto/services/fechamento.py:2000`

### FILA

- **`aprovar` já existia na base.** A aprovação individual faz `save()` inteiro, que avança `atualizado_em` via `auto_now` e inclui `previsto_em` na gravação. O caminho de aprovação usa as travas da folha, sem veto de escrita pela guarda da competência. `x_diff_base_c4.patch:1` · `app/ponto/services/fechamento.py:1601` · `app/ponto/models.py:482` · `app/ponto/views.py:1529`
- **`reabrir_periodo` já existia na base.** A reabertura atualiza `atualizado_em` e muda para `aberto` os mensais `aprovado` da empresa e competência, sem consultar a guarda. `x_diff_base_c4.patch:1` · `app/ponto/services/fechamento.py:1754` · `app/ponto/views.py:1564`
- **A REGEN nominal também já existia na base.** `_repor_previsto_da_regen` grava os dois carimbos em 09/2026, empresa 2, para os dois colaboradores do corte. O helper exige o chamador autorizado, e a porta consulta e **exige** a guarda antes da escrita. `x_diff_base_c4.patch:1` · `app/ponto/services/fechamento.py:1624` · `app/ponto/services/fechamento.py:1638` · `app/ponto/portas/regen_exportada.py:156`

### OPUS FINAL

1. Conferir o diff da árvore integrada e procurar chamadores novos que gravem por fora das duas portas. `app/ponto/services/fechamento.py:1953` · `app/ponto/services/fechamento.py:1963`
2. Na integrada, repetir o `m4` e a suíte inteira. Exigir as duas falhas com a guarda fixa e a candidata verde. `x_provas.txt:5` · `x_provas.txt:6` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:81`
3. Confirmar que o diff de pouso conserva o veto da 09 e se limita aos carimbos das linhas elegíveis fora da guarda. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1960` · `app/ponto/services/fechamento.py:2009`

## 12/12 14:27 · sessao 65942687c7c6 · RETRATO-CAI-NO-LINK · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte e os dois mutantes no PostgreSQL de teste | onde: app/folha/tests/test_retrato_destinos_no_core.py:263

O teste novo grava a foto, relê o `JSONField`, confirma um destino estruturado para cada uma das oito ações e renderiza a gaveta sob `config.urls`. Compara os caminhos byte a byte e os pares da query em qualquer ordem. Os dois links da Central exigem `contexto_volta` preenchido. Usei o leitor da foto, com dublês para `tenant-ask` e a autorização do chamado. A alteração ficou só no arquivo de teste, com as asserções anteriores preservadas. `app/folha/tests/test_retrato_destinos_no_core.py:218–326`

Verifiquei a sintaxe e, com HTML sintético, confirmei que a asserção aceita a query reordenada e falha quando falta `pergunta_id` ou `contexto_volta`. A execução da suíte e dos mutantes fica [nao verificado]. A tentativa de carregar o renderizador local parou em `ModuleNotFoundError: django.conf`. `app/folha/tests/test_retrato_destinos_no_core.py:305–326`

**Comando para o Code**, a partir de `app/`. O recorte inclui o teste de calendário por turno. `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings.ci \
  folha.tests.test_retrato_destinos_no_core \
  folha.tests.test_os6_botao_do_dia_c2 \
  folha.tests.test_retrato_portas_ferias_com_batida
```

**Mutante 1.** Descarta `args`. O RED esperado é `NoReverseMatch` ao formatar `decidir_ausencia`, cuja rota exige `aid`. `app/chamados/services/tarefa_do_dia.py:1162`, `app/ponto/urls.py:72`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -1160,5 +1160,5 @@
     from django.urls import reverse
 
-    href = reverse(destino['rota'], args=destino.get('args', ()))
+    href = reverse(destino['rota'])
     consulta = destino.get('consulta')
     return href + '?' + urlencode(consulta) if consulta else href
```

**Mutante 2.** Descarta `consulta`. O RED esperado é a divergência nos links do HTML, incluindo a perda de `pergunta_id=81` em `validar`. `app/chamados/services/tarefa_do_dia.py:1163`, `app/folha/tests/test_retrato_destinos_no_core.py:130–131,326`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -1161,5 +1161,5 @@
 
     href = reverse(destino['rota'], args=destino.get('args', ()))
-    consulta = destino.get('consulta')
+    consulta = None
     return href + '?' + urlencode(consulta) if consulta else href
 
```

## 12/12 14:25 · sessao 0f783804963a · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: ajustar o teto de linhas da c2 | onde: bin/retencao_disco.py:520

### r.md

Parei pelo limite de tamanho. A base tem 648 linhas, e avaliei as 220 como teto de linhas novas. Não encontrei um desenho que coubesse nesse teto com prova por cópia, confirmação remota e prazo efetivo nos subprocessos. A cópia ficou sem alterações. `bin/retencao_disco.py:520`, `bin/retencao_disco.py:648`.

**Ficou de fora**

- **Elegibilidade e uso vivo por cópia.** O leitor de vagas lista aberturas sem fecho das últimas 24 h. A projeção registra a worktree e o motivo, e o escritor pode gravar `.recusa` em um diretório canônico sob `logs/`. A prova ainda precisa cruzar essas fontes por cópia, conferir cwd, FD e argv sob o `flock` e tratar as montagens efetivas dos contêineres. `bin/codex_vagas_estado.py:19`, `bin/codex_vagas_estado.py:50`, `bin/codex_pergunta.sh:232`, `bin/codex_pergunta.sh:423`, `bin/codex_pergunta.sh:1115`, `bin/retencao_disco.py:126`, `bin/suite.sh:79`.
- **Plano publicado, remoção e tetos.** O escritor atômico e a trava do RELATO são reutilizáveis. Faltaram o bloco do seco explícito, a confirmação no commit anunciado pelo remoto, a reconferência sob a trava e a baixa com trilha por item. A passada atual verifica o relógio entre itens e ainda chama medições com limites próprios. `app/core/esteira_vigia.py:850`, `app/core/esteira_vigia.py:919`, `bin/relato.sh:262`, `bin/retencao_disco.py:486`, `bin/retencao_disco.py:548`, `bin/retencao_disco.py:581`.
- **Selo novo, RED e mutantes.** Não foram produzidos nem executados. O efeito da c2 sobre as 191 cópias do recorte está [nao verificado].

**Para o opus em `test_disco_estado.sh`**

Preservar F para os tetos dos produtores antigos e G para a trava compartilhada. Em R, preservar a falha intermediária do produtor antigo e acrescentar uma fixture de `wt` com plano publicado num origin bare local. Injetar a falha depois de uma baixa e exigir que o `finally` registre essa baixa com os dois `df`. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:603`, `bin/retencao_disco.py:584`.

## 12/12 14:24 · sessao 4fd6635d67ef · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar o recibo MÃO ÚNICA da c86 e passar ao opus final | onde: x_provas.txt:27

Os oito arquivos da cópia batem com os blobs de destino do patch. A associação independente da cópia ao commit `3b8d7a492a6131ce950ed005c44ceb97f6adee39` fica [nao verificado]. `x_diff_c82_c86.patch:2`

## Quatro bloqueios do laudo anterior

| Bloqueio | Veredito |
|---|---|
| **1. Lavra comum esgotada deixa de reter a mesma foto** | **Superado pela decisão c85.** A O261-E-F1 exige `lavrar → E2 → reconciliar` no julgamento da batida que acende os marcos. O O-OUTBOX exige evento no mesmo `atomic` e consumo idempotente. L-060 exige vigia e alarme, L-061 manda ler a lâmpada e L-117 disciplina lacunas. Esses textos sustentam o diagnóstico pelo estoque de mortos. O veto causal da lavra comum era a exigência adicional abandonada pela c85. O teste da c86 exige baixa do despertar, fecho do chamado e alarme com a origem esgotada. `app/docs/PROMPTS.md:1691` · `app/docs/CORTES.md:502` · `app/docs/LEIS.md:94` · `app/docs/LEIS.md:95` · `app/docs/LEIS.md:138` · `app/ponto/tests/test_folha_online_defasagem.py:191` |
| **2. Recusa de admissão gera retenção de competência** | **Curado.** O E2 pula a pergunta recusada antes do carimbo. O teste distingue setembro admitido, com retenção K6, de setembro fora da unidade, com zero retenções. Reintroduzir o ramo derrubou o caso de negócio e o censo. `app/chamados/reconciliador.py:847` · `app/ponto/tests/test_os6_turno_aberto_saida.py:701` · `x_provas.txt:18` |
| **3. Segunda definição de evento pendente** | **Curado no código.** A seleção e a releitura sob trava usam `eventos_pendentes()`. Os PKs da releitura vêm dos eventos prontos do colaborador, das células selecionadas e do corte da rodada. A regra única fica no seletor, em linha com L-002. `app/chamados/reconciliador.py:1585` · `app/chamados/reconciliador.py:1798` · `app/docs/LEIS.md:60` |
| **4. Certificação MÃO ÚNICA** | **Aberto na prova.** O anexo registra 603 testes verdes no recorte e `VOLTA_VERDE` com 20.107 testes. Faltam no material fornecido o recibo vinculado à árvore e às labels efetivas, os REDs de negócio contra c42 e do JV3 por asserção, as medidas C8 e o censo da candidata [nao verificado]. `x_provas.txt:2` · `x_provas.txt:27` · `CLAUDE.md:160` · `app/docs/CORTES.md:638` · `app/ponto/tests/test_selo_chokepoint_escrita.py:218` · `app/ponto/tests/test_selo_chokepoint_escrita.py:254` |

## Efeito do diff c82 → c86

- **Retenção e fecho.** A escrita retirada é a trilha `pergunta_retida_competencia_entregue` provocada pela recusa de admissão. O lastro agora consulta a admissão antes de ler a ata. Assim, uma ata inválida fora da unidade deixa de abortar a entrega da outra célula, que pode efetivar seu carimbo, fecho e baixa naquela rodada. As portas de carimbo e fecho, o `agora` da baixa e a expiração dos eventos já baixados seguem pelos caminhos existentes. `x_diff_c82_c86.patch:1` · `app/chamados/reconciliador.py:847` · `app/chamados/reconciliador.py:2104` · `app/ponto/services/lastro.py:433` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:540` · `app/chamados/reconciliador.py:1874` · `app/chamados/reconciliador.py:1769`
- **Gravado e exportada.** A fórmula de `publicacao` citada na entrega é da reversão da c84. Ela já vale no delta fornecido desde c82. O alcance financeiro do delta é indireto, pela entrega de uma unidade que agora consegue concluir e pelo escritor mensal existente. Uma exportada fora da guarda pode recalcular por esse caminho. Para empresa com entrega vigente na 09/2026, o escritor aplica a guarda. Variação de rubrica, gravado ou TXT em produção [nao verificado]. `x_diff_c82_c86.patch:1` · `app/ponto/portas/celula.py:1341` · `app/ponto/portas/celula.py:1245` · `app/chamados/reconciliador.py:2051` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1142`

## FILA

- **`publicacao=True` legado.** A c86 lê o booleano gravado como publicação, inclusive para uma origem comum antiga indistinguível de frota. Uma origem da foto atual, sem baixa e no teto, fica no estoque morto e pode reter o próximo despertar da mesma foto. Uma foto superada aguarda a relavra válida do lote ou prova de baixa posterior e pode então baixar sem repetir o efeito antigo. Uma publicação válida pode baixar sem pedido mensal quando o ato não tocou dias ou quando `despachar=False`. Falha na entrega exigida impede a baixa da unidade. São caminhos herdados. Existência, quantidade e destino de linhas reais [nao verificado]. `app/chamados/reconciliador.py:94` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1832` · `app/chamados/reconciliador.py:1860` · `app/chamados/reconciliador.py:1924` · `app/ponto/portas/celula.py:1215` · `app/ponto/portas/celula.py:1231` · `app/ponto/portas/celula.py:1254`

## Assertes e mutantes

- O C20 acrescenta `publicacao is False` e conserva identidade e fecho. O RED da lavra comum troca deliberadamente a expectativa de veto e diagnóstico causal por baixa sem débito, fecho, erro original intacto e alarme `2`. No OS6, a lista final ainda confere as células fabricadas com sucesso. A verificação do PK em **cada tentativa** saiu, inclusive na primeira tentativa que lança erro. `app/chamados/tests/test_c20_juiz3_outbox.py:300` · `app/ponto/tests/test_folha_online_defasagem.py:203` · `app/ponto/tests/test_os6_turno_aberto_saida.py:462` · `app/ponto/tests/test_os6_turno_aberto_saida.py:694`
- Caíram ata antes da admissão, M1–M3 e veto após a recusa. `mut_releitura_local` passou no primeiro recorte. `releitura_sob_trava_local` caiu na c86b, inclusive no teste do relógio. Esse teste substitui `eventos_pendentes` e confere a chamada com `travar=True`. A mordida contra retirar **só** o `select_for_update()` de dentro do seletor real fica [nao verificado]. `x_provas.txt:3` · `x_provas.txt:5` · `x_provas.txt:10` · `x_provas.txt:15` · `x_provas.txt:17` · `x_provas.txt:18` · `x_provas.txt:21` · `x_provas.txt:26` · `app/chamados/tests/test_os6_relogio_memoria.py:639` · `app/chamados/tests/test_os6_relogio_memoria.py:664` · `app/chamados/reconciliador.py:1591`

## Opus final antes do pouso [nao verificado]

1. Vincular inteira, labels, bateria L-114, REDs, mutantes e censo à candidata. `app/docs/CORTES.md:638` · `app/docs/LEIS.md:154`
2. Conferir C8 nos tetos 254 e 318 e a trava real na releitura, com ordem e isolamento por célula, alias e schema. `app/ponto/tests/test_selo_chokepoint_escrita.py:218` · `app/ponto/tests/test_selo_chokepoint_escrita.py:254` · `app/chamados/reconciliador.py:1791` · `app/chamados/reconciliador.py:1869`
3. Rastrear a obra inteira até o escritor mensal, incluindo recuperação de falha, pendências na reversão, hashes da 09 e Pauta DP por rubrica. Provas de produção [nao verificado]. `app/chamados/reconciliador.py:2051` · `app/ponto/services/fechamento.py:39` · `app/docs/CORTES.md:663`
4. Fechar o opus sobre a árvore candidata e conferir a suíte de pouso e o B3 no merge. `app/docs/RELATO.md:47` · `app/docs/CORTES.md:638`

## 12/12 14:22 · sessao 18b8bd61d837 · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: compartilhar o flock da copia com o lancamento comum da pista | onde: bin/suite.sh:417

## r.md

A pista pode aceitar um job entre a última consulta de `estado` e a remoção da cópia. A rota comum grava `refs/pista/<sha>` e chama `pede` sem adquirir o `flock` da cópia. A trava `lanca.lock` só cobre o ramo ACORDA. Uma nova consulta dentro de `retencao_disco.py` ainda deixa essa janela. Fechá-la exige uma mudança fora dos dois arquivos autorizados. (`bin/suite.sh:417–429`, `bin/suite.sh:505–513`, `bin/suite.sh:633–637`, `bin/suite.sh:659–669`)

A prova de recusa também tem alcance por cópia. A projeção atual registra `wt`, `git_dir` e o motivo quando o fecho conclui. A trilha `ini/fim` traz obra, hash e PID, e o escritor aceita respostas em diretórios canônicos sob `logs/`. Um fecho inconclusivo conserva as cópias compatíveis com essa chamada. A cobertura do histórico legado está [nao verificado]. (`bin/codex_pergunta.sh:232–250`, `bin/codex_pergunta.sh:408–440`, `bin/codex_pergunta.sh:517–525`, `bin/codex_pergunta.sh:796–816`)

Parei antes de alterar o produtor. Ficaram pendentes o plano seco e a porta publicada, a baixa e sua trilha, os quatro grupos de RED e os diffs dos mutantes. A recuperação efetiva dos 14,4 GiB está [nao verificado]. (`bin/retencao_disco.py:520–587`, `bin/retencao_disco.py:628–644`)

**Para o opus.** No selo vigente, manter a prova dos tetos da seção F e do `rc 75` da seção G. Na prova de falha intermediária, usar um plano confirmado no `origin` bare da fixture, provocar a falha depois da porta de publicação e exigir que o `finally` registre `df` antes e depois, além de qualquer baixa já concluída. (`bin/tests/test_disco_estado.sh:408–440`, `bin/tests/test_disco_estado.sh:443–468`, `bin/tests/test_disco_estado.sh:603–616`)

## 12/12 14:18 · sessao 89e88bb5fe0f · RETRATO-CAI-NO-LINK · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: fechar a prova do RED, remover a segunda tentativa de reverse e testar o href renderizado | onde: app/core/templatetags/nav_extras.py:94

Os sete blobs dos arquivos alterados na cópia batem com os índices do diff fornecido. A cópia está sem metadados Git, então a identidade do commit inteiro fica [nao verificado]. O placar fornecido registra 26 testes verdes na candidata, falha na base e os quatro mutantes mortos. `x_diff_c2.patch:1`, `x_red_c2.txt:1–6`. [nao verificado]

## Contrato 1 a 8

| Item | Veredito | Código e teste | [nao verificado]
|---|---|---|
| 1. RED da lavra real no core | **Parcial · BLOQUEIO 1** | O teste limpa o URLconf da thread, semeia a foto na mesma chave, confirma a retenção e o cartão com formulário antes de chamar o comando real, e cobra um único registro, avanço de `lavrado_em` e o endereço completo. A c1 relata que escreveu o teste antes da cura, mas a tentativa parou no import. O placar posterior mostra 34 erros na base, sem identificar o traceback desse teste. A falha específica no `reverse` antes da cura fica [nao verificado]. `app/folha/tests/test_retrato_destinos_no_core.py:21,54,63,72,80,82`, `x_c1_r.md:9`, `x_red_c2.txt:1–2`. |
| 2. Publicação estruturada sem `href` | **Cumprido** | `_publicar_endereco` faz `args` virar lista, converte os valores de data e remove `href`. A lavra compara o endereço gravado inteiro. O teste de classe cobra ida e volta em JSON. `app/chamados/services/tarefa_do_dia.py:908–914`, `app/folha/tests/test_retrato_destinos_no_core.py:89,144–151`. |
| 3. Um único formatador | **Parcial · BLOQUEIO 2** | O C19 devolve o `href` antigo ou resolve `rota`, `args` e `consulta`. O teste do prefixo antigo e M2 cobrem a preferência pelo gravado. Na tela da Central, o template passa o `href` pronto a `next_para`, que ainda tenta `reverse` sobre ele e captura `NoReverseMatch`. Esse trecho já existia na base e deixa a exigência de um único ponto de resolução em aberto. `app/chamados/services/tarefa_do_dia.py:1154–1172`, `app/folha/tests/test_retrato_destinos_no_core.py:164`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`, `app/core/templatetags/nav_extras.py:91–107`, `x_red_c2.txt:4`. |
| 4. Chave normalizada | **Cumprido** | A chave combina data civil, rota, args em texto e consulta em pares de texto ordenados. A exceção de férias dispensa a data civil para os dois tipos de calendário. Há teste de equivalência antigo/novo e distinção da consulta, mais o teste existente de um calendário por turno. A execução deste último fica [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1175–1182`, `app/folha/tests/test_retrato_destinos_no_core.py:203–213`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86`, `x_red_c2.txt:5`. |
| 5. Sonda no core com a projeção da gaveta | **Cumprido** | A sonda pede `somente_estados=True`. Uma chamada a `destinos_vigentes` alimenta os estados, e o retorno acontece antes dos botões. O teste confirma `com_botao` na gaveta e compara o placar da sonda no core. A sonda ainda classifica como `fora_do_leitor` as datas que a gaveta não devolveu. `app/folha/management/commands/sondar_botoes_do_retrato.py:69–77`, `app/folha/retrato_folha.py:1037–1059`, `app/folha/tests/test_retrato_destinos_no_core.py:94–119`, `x_red_c2.txt:6`. |
| 6. Três formas do acervo | **Cumprido** | Há um teste para `enderecos` com `href`, um para `destino` estruturado e um para `destinos` com `tela/id`. A terceira forma recupera a rota pela tabela do motivo. Outros formatos no banco ficam [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1099–1127`, `app/folha/tests/test_retrato_destinos_no_core.py:164,177,191`. |
| 7. Oito `href`s byte a byte na tela | **Parcial · BLOQUEIO 3** | Os oito literais passam sob `config.urls` no dicionário do botão. O teste para em `portas_e_dias_da_linha`, antes do HTML e do `contexto_volta` dos botões da Central. Também monta o registro em memória, sem formatar os endereços relidos da foto. O teste anterior foi mantido e passou a cobrar `href` na apresentação. `app/folha/tests/test_retrato_destinos_no_core.py:125–135,227–241`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`, `app/folha/tests/test_os6_botao_do_dia_c2.py:336–343`. |
| 8. Classe de destinos no core | **Cumprido** | O teste passa pelas oito ofertas de `_destino_publicado` e por todas as entradas distintas de `PORTAS_POR_MOTIVO` em `destino_antigo_da_retencao`. Cobra estrutura, JSON e ausência de `href`. Os dois produtores convergem no publicador sem resolução. `app/folha/tests/test_retrato_destinos_no_core.py:139–162`, `app/chamados/services/tarefa_do_dia.py:917–950,1067–1096`, `x_red_c2.txt:1,3`. |

## Escritores, leitores e efeito no acervo

| Campo | Quem escreve e quem lê |
|---|---|
| `rota` | O C19 nomeia a rota da Central e das demais ofertas. Para `tela/id`, o leitor a recupera em `PORTAS_POR_MOTIVO`. A publicação também copia a rota da Central para `acao.alvo`. A chave e o formatador leem a rota do endereço. `app/chamados/services/tarefa_do_dia.py:889–894,925–950,1095,1118–1125,1162,1182`, `app/folha/portas_retencao.py:43,304–306`. |
| `args` | Os produtores preenchem os argumentos e `_publicar_endereco` grava uma lista. A publicação lê o primeiro argumento para a referência `tela/id`, a autorização o usa para `chamado`, e a chave e o formatador leem a lista. `app/chamados/services/tarefa_do_dia.py:911,930–944,1071–1095,1130–1134,1162,1180`, `app/folha/portas_retencao.py:300–307`. |
| `consulta` | O C19 monta os parâmetros e o publicador converte os valores de data em texto. A disponibilidade e a autorização da Central leem a consulta. A publicação a copia para `acao.alvo`, a chave ordena seus pares e o formatador usa a ordem do dicionário para `urlencode`. `app/chamados/services/tarefa_do_dia.py:891–894,910,930–947,1039–1042,1130–1133,1163–1164,1181`, `app/folha/portas_retencao.py:302–306`. |
| `data` | O C19 grava a data civil do endereço e `publicacao_da_retencao` grava também a data do registro. O leitor usa a data do registro para reconstruir o legado. A chave e o botão leem a data do endereço, enquanto a gaveta e a sonda projetam os estados por data do acervo. `app/chamados/services/tarefa_do_dia.py:911–912,1103–1125,1167–1182`, `app/folha/portas_retencao.py:309–311`, `app/folha/retrato_folha.py:1038–1048`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69–76`. |
| `href` | O escritor da foto grava `linhas` com os endereços estruturados. O acervo antigo ainda pode trazer `href` pronto. `link_do_endereco` entrega o `href` à gaveta e aos leitores da foto, `link_da_publicacao` o entrega também a `o_que_segura`, e o template o lê. `texto_das_portas_gravadas` usa somente os rótulos. `app/folha/retrato_folha.py:1052–1066,1263`, `app/folha/management/commands/lavrar_retrato_folha.py:77–79`, `app/chamados/services/tarefa_do_dia.py:1154–1172`, `app/folha/portas_retencao.py:317–340,365–372`, `app/folha/fora_da_folha.py:315–323`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`. |

**A chave muda para o acervo antigo.** A base deduplicava por data e `href`. Agora, dois registros com a mesma rota, args e consulta, mas com prefixos de `href` diferentes, ficam com um botão: vence o primeiro registro autorizado. Um `enderecos` com `href`, mas sem `rota`, ainda passa pelo leitor e pelo formatador isolado, porém cai em `KeyError: 'rota'` ao deduplicar. O formato sem rota demonstrado no anexo é `tela/id`, que tem reconstrução. A existência de um `enderecos` com apenas `href` no banco fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:1164–1168`, `app/chamados/services/tarefa_do_dia.py:1101–1102,1118–1125,1154–1156,1175–1182`, `app/folha/portas_retencao.py:321–329`.

**Sob `config.urls`, os oito destinos vivos têm os mesmos `href`s de contexto.** A base e a candidata usam os mesmos nomes de rota, argumentos e `urlencode` para essas ofertas. O template acrescenta o contexto de volta aos links da Central. Na leitura de uma foto nova, há um caminho para bytes diferentes: se a ordem das chaves de `consulta` voltar diferente do `JSONField` em PostgreSQL, `urlencode` segue a ordem relida. Por exemplo, `data_fim` pode sair antes de `data_ini`, enquanto o `href` gravado na base fixava a ordem. O recorte não compara esse caminho, e a ocorrência no acervo fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:908–916`, `app/chamados/services/tarefa_do_dia.py:933–936,1162–1164`, `app/folha/models.py:350`, `app/config/settings/saas.py:85`, `app/folha/tests/test_retrato_destinos_no_core.py:125–135,231–241`, `app/templates/folha/_retrato_o_que_fazer.html:72–78`.

## Core, cadeia e exportação

- **Lavra no core.** O caminho conferido é `montar_linhas → fora_da_folha → publicacoes_dos_dias → destinos_das_datas → _publicar_endereco → update_or_create`. O `reverse` de destino saiu desse caminho. O `reverse` de `href_do_modal_fio` é chamado pela tag da Central. O de `ausencia.py:76` atende à origem e à recusa de alteração de férias. Nenhuma aresta para esses dois foi identificada na lavra conferida. `app/config/urls_core.py:4–7`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/retrato_folha.py:1220`, `app/folha/fora_da_folha.py:238–240,284–287`, `app/folha/portas_retencao.py:272–283`, `app/chamados/services/tarefa_do_dia.py:901–914,1005–1009`, `app/chamados/templatetags/chamados_tags.py:18–21`, `app/ponto/services/ausencia.py:73–108`.
- **Oito elos posteriores.** `vigiar_pausa_export` sucede à lavra. Dele saem `vigiar_retido_calado` e a sequência `vigiar_fio_morto → vigiar_carimbo_sem_registro → vigiar_ausencia_x_veredito → vigia_pareador_celula → lavrar_cxr_do_motor → selo_leitores_no_mesmo_numero`. O retido calado lê a foto sem montar botões, e o selo chama `medir` e `concluir`. Nos caminhos conferidos não apareceu chamada ao formatador de destino. A execução transitiva dos oito elos e a rodada nova exigida com `exit 0` ou `2` ficam [nao verificado]. `app/config/crons.py:1711,1718,1774,1812,1819,1825,1836,1846`, `app/folha/vigia_retido_calado.py:41–53`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:70–85`, `x_brief.md:31–32`.
- **Retenção, valor, TXT, export e competência exportada.** Pelo diff, a classificação já foi feita quando a publicação dos endereços começa. O TXT continua usando os itens de `classificar_export`, os valores do fechamento e a competência `ano/mês` para montar as linhas. A view serializa essas linhas e registra a exportação com o mesmo mês e ano. A competência da foto também continua vindo dos argumentos da lavra ou das janelas da empresa. Efeito medido em produção [nao verificado]. `app/folha/fora_da_folha.py:150–169,208–210,238–240`, `app/folha/export.py:817–848`, `app/folha/views.py:237,249–269`, `app/folha/management/commands/lavrar_retrato_folha.py:54–65`.

## Mutantes, FILA e reversão

- **Mutantes e isolamento.** Nenhum dos quatro aplicados sobreviveu. Por leitura, retirar o tratamento de férias da chave deve sobreviver **ao recorte de 26**: o teste que distingue duas datas civis do mesmo turno está fora dele. A execução desse mutante e o Ruff ficam [nao verificado]. Os testes novos de lavra e sonda usam o resolver real, congelam o relógio no método e limpam/restauram o URLconf da thread. O teste dos oito links dubla `tenant_ask`, a carga e a disponibilidade, mantendo o resolver real. O teste em memória migrado usa dublê de `reverse`. `x_red_c2.txt:1–6`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86–96`, `app/chamados/tests/e3_fixtures.py:13`, `app/folha/tests/test_retrato_destinos_no_core.py:21–28,62,93,223–239`, `app/folha/tests/test_os6_botao_do_dia_c2.py:109,336–343`.
- **FILA da base.** Permanecem o `reverse` de férias em `ausencia.py`, o caminho literal `/chamados/painel/` na outra view da folha e o formato do modal da Central. Na gaveta, a releitura da tarefa vigente para os dias gravados também já existia. O diff reaproveita essa projeção e retorna antes da apresentação na sonda. A captura de `NoReverseMatch` de `next_para` está no BLOQUEIO 2 porque a exclusividade é explícita no contrato. `app/ponto/services/ausencia.py:73–82`, `app/folha/views.py:590`, `app/chamados/services/tarefa_do_dia.py:901–905`, `app/folha/portas_retencao.py:247–263`, `app/folha/retrato_folha.py:1037–1050`, `app/core/templatetags/nav_extras.py:94–97`.
- **Revert após gravar uma foto nova.** A foto continua com endereços sem `href`. A base os repassa como vieram, e a leitura que alcançar um desses endereços falha com `KeyError: 'href'` na chave ou na montagem direta do botão. A gaveta diária com contexto vivo pode continuar funcionando porque reconstrói o destino vigente. A próxima lavra revertida no core volta a alcançar o `reverse` de `chamados` antes de gravar, se houver a oferta da Central. Revert executado e efeito em produção [nao verificado]. `app/chamados/services/tarefa_do_dia.py:908–914,1101–1102`, `base:app/chamados/services/tarefa_do_dia.py:913,1157,1164–1168`, `app/folha/portas_retencao.py:247–263`, `app/folha/retrato_folha.py:1037–1059`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`.

## 12/12 14:13 · sessao 75a8e2e57e96 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: achado | proximo: conferir o redesenho e despachar a c2 | onde: CLAUDE.md:207

## 1. REDESENHAR

**DECIDIDO PELA LEI MENOS-E-MAIS e ENTRADA-DE-OBRA: REDESENHAR | contestável.** O pedido cabe na retenção por produtor. A base já tem as regras de `codex_ws`, logs de suíte, trava e trilha de disco. A falha medida está no caminho novo da c1: uma leitura de `logs/` derruba a prova de 674 cópias de uma vez. A c2 deve ler as fontes de cada candidata e registrar até onde cada fonte consegue provar. O impacto medido é de **674 cópias e 57,03 GiB sob esse bloqueio**. Impacto em colabs e dias [nao verificado]. `CLAUDE.md:167–171,196–211,225–230`, `app/docs/BACKLOG.md:2300`, `bin/retencao_disco.py:520–587,613–625`, `x_causa.md:2–3`, `x_seco.txt:8–10`.

**Alvo proposto: cerca de 550 linhas adicionadas**, 350 de implementação e 200 de selo. Da c1, ficam `_registros`, `_lease`, a checagem Git de `_estado_git_wt`, o núcleo de `_rescaldo` e `_pos_baixa`, `_item` e `_bloco`, o inventário de `_cache` e `_volumes` e o comando com prazo. O rescaldo permanente guarda HEAD, patches binários do índice e do disco, novos, ignorados e estado local necessário à volta. O rastreado comprovadamente reproduzível vem do Git na restauração em `/tmp`. O custo do rescaldo entra na conta do ganho. `x_aval_corrigido.md:5,11,13`, `x_c1.patch` (`bin/retencao_disco.py:91,423,1217,1645` na c1), `CLAUDE.md:167–171`.

Saem `_autoridades` como pacote global, `_recusas` como varredura de `logs/`, o `completo` global de `_processos`/`_uso`, as releituras da frota a cada baixa, o tar permanente da árvore integral, a quarentena de `_tira_sessao` como tentativa de suprir a falta de prova e a dupla `publicar_relato`/`--confirmar-plano`. Ficam as guardas vigentes de `codex_ws` e dos logs de suíte, a guarda nominal de `wt-vigia-tmux-132928`, `main`, `PROIBIDO`, os JSONL do Codex e os volumes em inventário. `x_causa.md:2–3`, `x_c1.patch` (`bin/relato.sh:28` e `bin/retencao_disco.py:423,1344,1645` na c1), `bin/retencao_disco.py:79–89,196–237,293–325,343–355,535–546`, `app/docs/CORTES.md:648`, `x_aval_corrigido.md:9–11`.

## 2. Prova mínima por candidata

| Falha da c1 | Prova exigida na c2 |
|---|---|
| **Processo de outro UID ou de contêiner** | Sob o `flock` do inode da candidata, provar ausência de uso por caminho e identidade `dev:ino` nas visões do host e dos namespaces que podem alcançá-la, incluindo `cwd`, FDs e `argv`. Para uma visão ilegível, provar que ela não consegue alcançar a candidata ou obter leitura confiável daquela visão. A guarda precisa impedir novos acessos até a baixa. O `flock` existente prova isso para chamadores Codex que passam pela admissão. **Montagem declarada basta para vetar** quando expõe a cópia ou uma parte dela. Para liberar, é preciso cobrir as montagens efetivas, inclusive aliases e os demais meios de acesso do contêiner. A exclusão dos UIDs alheios e uma trava comum aos demais leitores estão [nao verificado]. `bin/codex_admissao.py:219–221,265–268,294–306`, `bin/retencao_disco.py:111–137,293–299`, `bin/rc_sem_colher.py:465–482`, `x_causa.md:3–15`. |
| **Pasta ilegível na busca de recusas** | Ler a `.recusa` da candidata e as fontes do escritor vinculadas a ela. Cruzar vaga atual e histórico por identidade e caminho da worktree com a trilha `ini/fim` e o sidecar quando identificado. `INVENTARIO`, `LEASE_PERDIDA` ou fecho inconclusivo no alcance da candidata conservam a cópia. O wrapper aceita resposta em qualquer diretório canônico sob `logs/`. Para excluir `logs/sombra/TURNO-ABERTO-CLASSE` da prova de uma candidata, demonstrar que nenhum escritor relevante podia ter posto ali a sua recusa. Nome e modo `0700` atuais são insuficientes para provar o histórico. Cobertura de escritores legados [nao verificado]. `bin/codex_pergunta.sh:232–250,407–440,517–544,796–822,1115–1139`, `x_causa.md:2,16–18`. |
| **Estado da pista** | Ler `estado` de `pista3` e `pista` uma vez por lote. Job em fila ou rodando com SHA8 veta a união das origens compatíveis. A cópia limpa envia o HEAD. A suja registra caminho e pai no commit da FOTO, que ainda pode identificá-la depois de seu HEAD mudar. Host indisponível ou linha ambígua conserva as candidatas que aquele estado pode atingir. Antes da baixa, reconferir com exclusão de lançamento concorrente para a candidata. O `lanca.lock` de ACORDA tem alcance restrito. Estado real dos dois hosts e cobertura dos lançamentos comuns [nao verificado]. `bin/suite.sh:417–429,505–522,551–553,607–637,665–678`. |
| **Teto para 674 cópias** | Fazer censo leve uma vez, aplicar vetos baratos primeiro e provar rescaldo em lotes com ordem estável e retomada. Registrar `adiada pelo teto` por item pendente. **120/674 = 0,178 s por cópia** no teto do produtor e **300/674 = 0,445 s** se toda a passada fosse dela, antes das outras despesas. O prazo inclui subprocessos. Reservar saldo para os demais produtores e para o `df` final. Uma candidata que não cabe cede a vez às que cabem. `bin/retencao_disco.py:73–76,548–587`, `x_seco.txt:3–4,10–12`, `x_brief.md:11`. |

**Veto local fica local.** Uma lacuna compartilhada conserva somente as candidatas que a fonte pode alcançar. Se o alcance da lacuna inclui toda a frota, o resultado seguro pode ser zero. A ORDEM VIVA vem do marcador e das raias carimbadas do BACKLOG. Para a via de **mais de 72 h**, exigir histórico coberto de agente, job e commit durante a janela. `jobs_vivos` e a declaração de raia mostram o estado atual. Um HEAD antigo, sozinho, é insuficiente. Com histórico incompleto, a candidata ainda pode entrar por pouso ou fechamento comprovado, sujeita a todos os vetos atuais. `app/docs/BACKLOG.md:8–9`, `bin/hook_stop_fila1.py:157–160,247–285`, `bin/rc_sem_colher.py:431–445,465–482,845–871`, `bin/raia_agente.sh:30–31,41–61,68–77`, `x_aval_corrigido.md:5`.

## 3. Publicação pelo caminho existente

**`relato.sh` pode ficar fora do diff.** Um comando explícito da retenção prepara o seco fora do timer, guarda o plano privado e registra no RELATO fonte um bloco com ID opaco, tamanho, decisão, motivo e prova por item. Pode usar a trava e o escritor atômico já usados pelo alarme de disco. O publicador existente confere, raspa, commita e faz push a cada cinco minutos. Como o apply automático vem antes do push, ele só pode consumir um plano publicado em ciclo anterior. A CLI pode agir após a confirmação do push. `bin/disco_estado.py:413–459`, `app/core/esteira_vigia.py:841–867,919–938`, `bin/hasner-relato.timer:5–6`, `bin/relato.sh:41–50,69–76,226–231,243–262`.

Na entrada comum, sob `disco.lock`, conferir o bloco e o digest no blob `RELATO.md` do commit anunciado pelo remoto canônico de `hasner-relato/main`. Um ref local de acompanhamento é insuficiente. Plano ausente, divergente ou com publicação inconclusiva dá zero ações e zero carimbo de execução. A porta inclui os ramos destrutivos preexistentes. O cache só pode ser podado se o alcance efetivo estiver inteiro no plano e respeitar `168h`. Publicar o primeiro efeito real com hora e `df` antes/depois pelo mesmo RELATO. `app/docs/KIT-EMERGENCIA.md:9`, `bin/retencao_disco.py:535–587,613–642`, `x_aval_corrigido.md:11,13`.

## 4. Contrato do construtor da c2

**Diff:** `bin/retencao_disco.py` e `bin/tests/test_retencao_copias.sh`. O selo novo segue a restrição da lista fechada. Em `r.md`, indicar ao opus o ajuste do selo vigente para levar um plano publicado ao teste de falha intermediária e manter a prova da trava e dos tetos. Toda falha esperada aparece com motivo e alcance. Erro inesperado sobe. Apply de teste só em fixture temporária. `CLAUDE.md:22–23,267–275`, `.claude/skills/codex-e-agentes/SKILL.md:22–28`, `bin/tests/test_disco_estado.sh:408–467,603–616`, `x_brief.md:12,19`.

| Ordem RED | Caso que precisa morder |
|---|---|
| **1. Elegibilidade e isolamento** | Duas cópias. Uma fica por recusa ilegível, processo alheio, montagem, job de pista ou falta de prazo. A vizinha com prova segue. Cobrir SHA8 ambíguo, cópia limpa na pista, início concorrente, ORDEM VIVA e o limite de 72 h com histórico incompleto. `x_brief.md:5,11`, `bin/suite.sh:607–637`. |
| **2. Rescaldo e branch** | Restaurar índice, disco, novos e ignorados em `/tmp`. Falha de volta, mudança desde o seco ou erro de gravação impede a baixa. A branch só sai depois da cópia, com a ponta guardada e ausência de outro checkout assegurada até a operação. Archive recém-desprotegido só entra no plano seguinte pela regra de 48 h. `x_aval_corrigido.md:5,7`, `x_brief.md:6–7`, `bin/retencao_disco.py:207–237`. |
| **4. Sessões** | Só sessão individual com arquivo mais novo acima de 168 h e leitores cobertos. Processo por `cwd`, FD ou `argv`, montagem, symlink, scratchpad protegido ou lacuna de prova conserva a sessão. JSONL do Codex fica. `x_brief.md:8`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_limite_estado.py:99–124`, `bin/selo_espera_por_processo.sh:50–65`. |
| **6. Porta publicada** | Origin bare de teste. Antes do push, com push falho, ref local enganoso ou bloco divergente, zero ações na CLI e na chamada automática. Após push real, só entra o item idêntico e reconferido. Cache com alcance divergente e volume ficam. Conferir trilha, `df` antes/depois e prazo com subprocesso lento. `x_brief.md:9–11`, `bin/relato.sh:48–50,254–262`, `bin/retencao_disco.py:569–587,613–642`. |

Entregar um mutante por caso como diff aplicável com `git apply`, com a asserção que falha na base e no mutante e passa na c2. `CLAUDE.md:22–23`, `x_brief.md:19`.

**Aceite no seco real:** no universo medido, `747 = 23 sem registro aplicável + 50 sob guarda nominal/de caminho + 674 a explicar`. Para essas 674, fechar a conta por ID, com um motivo de contagem por item: elegíveis + vetadas + prova insuficiente + adiadas pelo teto. Somar os bytes dos elegíveis e informar o custo do rescaldo. **57,03 GiB é o total bruto do grupo**, e o número recuperável está [nao verificado]. Se der zero, a conta precisa mostrar qual prova faltou e seu alcance. A referência medida para o cache é **25 itens, 3,06 GiB elegíveis no seco**. As **16 sessões / 13,81 GiB** com cobertura desconhecida e a **1 sessão em uso** exigem a mesma explicação por item. Os anexos medem elegibilidade, e o ganho real por apply está [nao verificado]. `x_seco.txt:1–12`, `x_causa.md:2–3`, `x_aval_corrigido.md:13`.

## 12/12 14:12 · sessao 3d6e68d8d93c · - · - · origem=Ronald (tmux)

O `flock` do inode da worktree exclui o construtor admitido pelo titular e seus descendentes enquanto a retenção mantiver a trava. Agentes de sessão têm declaração própria, cuja abertura pode ser posterior ao início do agente. A leitura existente de `/proc` cobre só processos legíveis. Para autorizar uma baixa, a c2 precisa provar ausência de uso por caminho e inode nos contextos que podem atingir a candidata, ou provar que esses contextos estão isolados dela. Também precisa impedir nova admissão entre a reconferência e a baixa. UID alheio ou erro de leitura só pode vetar o conjunto cujo acesso permaneça possível. [bin/codex_admissao.py](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/codex_admissao.py:265), [bin/raia_agente.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/raia_agente.sh:41), [bin/retencao_disco.py](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/retencao_disco.py:111)

Uma montagem efetiva que sobreponha a candidata basta para vetar. A ausência de bind declarado no daemon da c1 deixa abertos aliases de montagem, volumes com origem no host, namespaces e alcance privilegiado. O recorte real desses caminhos e dos UIDs alheios ficou [nao verificado]. O RELATO roda em unit de usuário. [bin/hasner-relato.service](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/hasner-relato.service:7)

O wrapper aceita sidecar em qualquer subdiretório canônico de `logs/`. As vagas e seu histórico trazem `wt`, `git_dir`, ID e motivo. Use essas fontes quando a cobertura histórica da candidata estiver comprovada. Uma `LEASE_PERDIDA` pode deixar a vaga aberta e intocada. Legado sem cobertura fica, sem propagar o veto a candidatas cobertas. [bin/codex_pergunta.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/codex_pergunta.sh:223), [bin/codex_pergunta.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/codex_pergunta.sh:403), [bin/codex_pergunta.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/codex_pergunta.sh:517)

A pista usa o próprio HEAD para cópia limpa e `FOTO` para alteração em `app/`. Considere todos os candidatos compatíveis quando o prefixo identificar mais de um. O envio ao executor usa SHA e seletores. Para o critério de 72 h, qualquer vínculo de job que permaneça possível conserva as candidatas alcançadas. [bin/suite.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/suite.sh:607), [bin/suite.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/suite.sh:659)

O teto de 120 s do produtor dá cerca de 0,178 s por candidata para 674 cópias. Use prova compartilhada com cobertura explícita, lote com cursor e saldo monotônico, e registre cada adiamento. A cardinalidade elegível após as novas provas ficou [nao verificado]. [bin/retencao_disco.py](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/retencao_disco.py:73)

## 12/12 14:12 · sessao 2d07ce366e4d · - · - · origem=Ronald (tmux)

O veto por recusa pode ser localizado pelo produtor. O wrapper atual só escreve `.recusa` no ramo construtor e limita a worktree a `wt-codex-<obra>-<6 dígitos>`, mas aceita a resposta em qualquer diretório canônico sob `logs/`. Cruze `vaga.*.json` e `historico/<id>.json` com os eventos `ini/fim` por identidade de chamada. Fim `INVENTARIO` ou `LEASE_PERDIDA` veta a candidata. Uma lacuna conserva o conjunto de candidatas que o escritor pode atingir. A cobertura de escritores legados, de `CODEX_LOGD` alternativo e das recusas sem fecho íntegro permanece [nao verificado]. (`bin/codex_pergunta.sh:167,232–249,407–440,517–544,644–646,796–822,1112–1147`)

Na pista, consulte os dois hosts e retenha jobs em fila e rodando. A cópia limpa pede o próprio HEAD, de modo que SHA8 ambíguo veta a união dos matches. A cópia suja pede uma foto cujo commit registra o caminho e o pai, inclusive quando o HEAD atual já mudou. Fonte fora ou ilegível conserva seu alcance possível. `espera` em job concluído fornece horários para a via de 72 h, mediante cobertura histórica. O `lanca.lock` atual é exclusivo de ACORDA e a lease da worktree cobre o construtor Codex. Nenhum dos dois prova exclusão dos demais leitores ou dos lançamentos comuns. (`bin/suite.sh:374–375,417–429,505–522,551–553,607–637,665–678`, `bin/codex_admissao.py:219–220,265–268,295`)

A via de ociosidade exige 72 h de cobertura positiva para atividade de agente, job e commit. O escritor de raia já registra abertura e fechamento no histórico. `jobs_vivos` mede o instante e o leitor das declarações mede o estado atual. Onde o histórico é insuficiente, só a via de pouso ou fechamento pode seguir, ainda sujeita aos vetos de uso corrente. (`bin/raia_agente.sh:30–31,41–61,68–77`, `bin/rc_sem_colher.py:430–442,465–482,799–825`, `bin/raias_estado.py:51–70,89–108`)

## 12/12 14:12 · sessao 4906ef188067 · - · - · origem=Ronald (tmux)

A c2 pode publicar sem mudar `bin/relato.sh`. Um comando explícito prepara o seco fora do timer e registra o bloco no RELATO fonte pela trava e pelo escritor atômico já usados para o alarme de disco. O publicador confere, raspa, commita e faz push do RELATO. O construtor fica em `bin/`, e o plano entra como dado operacional. `bin/disco_estado.py:413–459`, `app/core/esteira_vigia.py:819–867,899–938`, `bin/relato.sh:69–76,226–231,243–262`.

A porta comum de `--aplicar` valida sob `disco.lock` o plano privado e o bloco correspondente no blob que o remoto anunciou para `hasner-relato/main`. `HEAD`, arquivo de checkout e ref local de acompanhamento são insuficientes. Como o apply automático antecede o push, ele só pode usar plano publicado em ciclo anterior. O CLI pode agir após a publicação confirmada. Plano ausente, divergente ou ainda local gera zero ação e evita carimbar como executada a primeira passada. A porta inclui os ramos preexistentes de remoção, compressão e poda. `app/docs/KIT-EMERGENCIA.md:9`, `bin/hasner-relato.timer:5–6`, `bin/relato.sh:31,41–50,254–262`, `bin/retencao_disco.py:535–544,569–584,613–642`.

RED 6 com repos público e origin bare temporários. Antes do push, com push falho ou bloco divergente, zero nos dois argumentos de entrada. Após push real, só o item idêntico entra, com trilha e `df` antes/depois. Inclua alcance divergente do cache e ref local desatualizada. Para o opus, preservar o selo da trava compartilhada e dar um plano publicado válido ao teste de falha intermediária, para que ele chegue ao `finally`. `bin/tests/test_disco_estado.sh:435–467,603–616`, `bin/retencao_disco.py:569–587,613–642`.

## 12/12 14:03 · sessao ca9fd50db6c6 · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar o selo e Opus verificar a integracao | onde: bin/tests/test_retencao_copias.sh:379

Implementei o plano seco por item e a porta comum do apply. O RELATO publica o bloco raspado e, após o push, confirma que o commit de `origin` contém o bloco exato. A CLI e a chamada automática exigem essa prova e reconferem o item antes da ação. O primeiro efeito entra no RELATO seguinte com a hora e o `df` antes e depois. `bin/relato.sh:35,242` `bin/retencao_disco.py:1517,1710,1756`

- **Worktrees e archives.** A retenção verifica os vetos, toma a lease da cópia e confere a restauração do HEAD, do índice e do disco, incluindo arquivos novos e ignorados. A baixa Git precede a conferência da branch. O archive que perde seu último vínculo entra no seco seguinte pela regra de 48 h. `bin/retencao_disco.py:872,940,1016,1031,1363`
- **Sessões e Docker.** A sessão individual só entra após 168 h e com prova de ausência de uso. Os `.jsonl` ficam preservados. Os volumes entram só no inventário. Escolhi podar o cache com filtro de ID e de idade no servidor, depois de comparar o recorte atual com o plano publicado. `bin/retencao_disco.py:405,605,1249,1271,1293`
- **Verificação local.** Os quatro casos passaram em temporário. Cada mutante foi aplicado separadamente em uma cópia temporária e fez seu caso sair com `rc 1` no motivo indicado abaixo. Conclusão de baixa e restauração com Git real, integração com pista e Docker, efeito em produção e coordenação com novos checkouts entre a conferência e a baixa da branch: `[nao verificado]`. `bin/tests/test_retencao_copias.sh:49,123,210,265` `bin/retencao_disco.py:1016`

**Texto para o `r.md` do Opus**

Atualizar a seção D do selo antigo para testar sessão individual acima de 168 h, mantendo o caso de `.jsonl` preservado. Na seção F, medir os tetos nos produtores atuais e incluir subprocesso interrompido. Na seção R, montar um recibo publicado válido antes de simular uma falha durante a ação e conferir a trilha parcial com `df`. Reancorar os mutantes que ainda procuram `medir_tmp_code`, a antiga chamada de gzip e o antigo `finally`. `bin/tests/test_disco_estado.sh:389,408,594,696,724,726,731` `bin/tests/test_retencao_copias.sh:210,265`

**Mutantes RED-CERTO**

**1.** Ignora o vínculo com a ORDEM VIVA. O caso falhou porque esperava `FICA` para a obra vinculada. `bin/tests/test_retencao_copias.sh:49` `bin/retencao_disco.py:887`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -884,7 +884,7 @@
     obra = next(iter(vinculos))
     if obra in a['ambiguas']:
         raise Fica('obra com registro ambiguo')
-    if obra in a['ordem']:
+    if False and obra in a['ordem']:
         raise Fica('componente da ORDEM VIVA')
     if {nome, p, obra} & a['recusas'] or os.path.lexists(os.path.join(p, '.recusa')):
         raise Fica('recusa ou LEASE_PERDIDA')
```

**2.** Aceita a restauração divergente. O caso falhou ao deixar passar o arquivo ignorado com conteúdo diferente na volta. `bin/tests/test_retencao_copias.sh:123` `bin/retencao_disco.py:986`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -983,7 +983,7 @@
                     raise Fica('tipo no rescaldo divergiu')
             tar.extractall(volta, filter='fully_trusted')
         recuperados, _ = _manifesto(volta, wt=True, restante=restante)
-        if _recuperado(recuperados) != _recuperado(m):
+        if False and _recuperado(recuperados) != _recuperado(m):
             raise Fica('restauracao do disco divergiu')
         objetos = _git(p, 'rev-parse', '--path-format=absolute', '--git-path', 'objects').strip()
         if not _absoluto(objetos) or not os.path.isdir(objetos):
```

**4.** Ignora uso por caminho ou inode. O caso falhou porque a sessão com processo vivo passou pela guarda. `bin/tests/test_retencao_copias.sh:210` `bin/retencao_disco.py:534`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -531,7 +531,7 @@
     nomes, inodes, montagens, completo = processos
     if any(_abaixo(m, p) for m in montagens):
         raise Fica('montagem na arvore')
-    if any(_abaixo(n, p) for n in nomes) or any(tuple(i[:2]) in inodes for i in identidades):
+    if False and (any(_abaixo(n, p) for n in nomes) or any(tuple(i[:2]) in inodes for i in identidades)):
         raise Fica('processo vivo por cwd fd ou argv')
     if not completo:
         raise Fica('cobertura de processos desconhecida')
```

**6.** Aceita um bloco divergente no commit publicado. O caso falhou na confirmação do recibo. `bin/tests/test_retencao_copias.sh:265` `bin/retencao_disco.py:1718`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -1715,7 +1715,7 @@
     if _git(dest, 'rev-parse', '--verify', remoto).strip() != commit: [nao verificado]
         raise Fica('commit sem confirmacao no ref de origin') [nao verificado]
     relato = _git(dest, 'show', commit + ':RELATO.md') [nao verificado]
-    if relato.count(PLANO_INICIO) != 1 or relato.count(PLANO_FIM) != 1 or _bloco(plano) not in relato:
+    if False and (relato.count(PLANO_INICIO) != 1 or relato.count(PLANO_FIM) != 1 or _bloco(plano) not in relato):
         raise Fica('bloco do plano diverge do RELATO publicado') [nao verificado]
 
 
```

## 12/12 14:01 · sessao 415217af737a · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: corrigir a chave da dependência no placar e provar o RED antes do pouso | onde: app/core/management/commands/pipeline_placar.py:126

### 1. Já faz?

**O defeito do ponto 3 existe na cópia.** `pipeline_placar.py::placar()` procura a dependência pela empresa do cron consumidor e depois por `-`. Para `detectar_intervalo_ausente/-`, as duas buscas viram `processar_cartorio/-`. O leitor que já conhece a empresa é `pipeline_placar.py::medidos()`, que indexa o JSONL por `(nome, emp)`. `esperados()` também já produz as chaves do cartório em `2`, `3` e `4`. A cópia não contém metadados Git, então a vinculação independente à `main` desse hash fica [nao verificado]. `app/core/management/commands/pipeline_placar.py:39–51,61–81,126–130`, `app/config/crons.py:17,491,616`, `bin/cron_run.sh:5–13`.

**A saída 1 da sonda tem outra causa.** Com os 5.188 s da cópia, `esperados()` pede o horário derivado de `sombra.sh`. O cálculo exige início às 03:56, antes do piso de 04:05, e levanta `CronNaoCabe` antes de `medidos()` e antes de qualquer impressão do A5. A trilha de fazer a sombra caber trata esse bloqueio. A marca CRON-15 cobre somente o caminho de `install` com a linha do host, dentro do prazo. Para a chave do cartório, o anexo da c22 ainda reproduz o defeito. Pouso e instalação [nao verificado]. `app/config/crons_duracao.json:78`, `app/config/crons.py:182–183,219,266–277,350–352`, `app/core/management/commands/pipeline_placar.py:112,147–161`, `app/core/management/commands/crons.py:49–60,91–118`, `app/docs/PROMPTS.md:3531`, `x_confere.md` fornecido, item 3.

### 2. Quanto afeta?

- **Na sonda, 22 disparos diários de 21/11 a 12/12 saíram com 1 e `CronNaoCabe`.** Nesse caminho, ficam sem publicação em `logs/placar.log` a tabela A5, os alarmes de execução e a conferência de `fio_mudo_alvos` e `nunca_bateu_sem_adesao`. O envelope registra o rc no JSONL e pode abrir pauta de TI. Pauta efetivamente aberta, colaboradores afetados e valores [nao verificado]. `app/config/crons.py:747`, `app/core/management/commands/pipeline_placar.py:85–107,112,134–163`, `bin/cron_run.sh:11–35`.
- **O placar é auditoria operacional.** Na cópia, nenhum cron o declara como dependência ou gatilho e a busca não encontrou folha, exportação ou tela de cliente lendo o A5. A corrente do cartório já espera os carimbos das três empresas por `corrente()` e `encadeado.sh`. O Retrato Folha e o selo da porta do export são elos dessa corrente. A tela lê `RetratoFolha` e a porta do TXT lê seu próprio carimbo por empresa e competência. Frescor real desses dados no período [nao verificado]. `app/config/crons.py:747,1564–1565,1687–1689,1846–1848,1853–1864,1910–1917`, `bin/encadeado.sh:84–104`, `app/folha/views_retrato.py:194–205`, `app/folha/porta_export.py:1390–1408`.

### 3. Cabe na origem?

**Basta corrigir a consulta em `placar()`.** Reusar as chaves de `esperados()` e os registros de `medidos()`. Um consumidor global de uma dependência por empresa exige todas as chaves declaradas. Um consumidor por empresa exige sua própria chave quando a dependência é por empresa. Dependência global continua em `-`. Uma corrida ausente ou com erro quebra a dependência. `rc=2` continua contando como corrida com alarme. A mudança cabe no vigia, com a grade e os horários dos crons de dinheiro fora do patch. `app/core/management/commands/pipeline_placar.py:39–51,73–81,126–132`, `bin/cron_run.sh:19–25`.

**RED.** Com a sombra cabendo só na fixture, alimente o comando com o dia encerrado, as corridas dos elos e o carimbo válido do fio. Exija `detectar_intervalo_ausente/- = OK` e saída 0 com as três empresas. Retire a empresa 4 ou dê `rc=1` a ela e exija `DEPENDENCIA_QUEBRADA` no consumidor global e em `reavaliar_ausencias_feriado/4`, com `/2` e `/3` em `OK`. Com `rc=2` na empresa 4, a dependência deve passar. Executei essa prova em memória, com a base do Django dublada. No caso completo, a cópia deu **7 falsos alarmes e saída 2**. A troca local em memória deu **zero e saída 0**. Os **13** do anexo também se reproduziram ao alimentar só os crons do relógio, deixando de fora as corridas dos elos. `app/config/crons.py:491,608,616,1853–1864`, `app/core/management/commands/pipeline_placar.py:73–81,110–163`, `app/chamados/tests/test_contract_crons.py:397–416`.

## 12/12 13:59 · sessao a671d00a319e · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: limitar a dispensa ao pouso da mudança do wrapper e do disjuntor | onde: CLAUDE.md:291 [nao verificado]

### 1. Os quatro bloqueios da p4

1. **Gatilho do recibo — curado.** A cobrança automática segue `digest_guardado`. Um diff só de `CLAUDE.md` dá `guardado=nenhum` e ainda exige `APROVA-DIFF` por conduta antes do merge. No diff da p5, o `.ref` em `bin/` aciona a cobrança. `.claude/skills/codex-e-agentes/SKILL.md:28–32`, `CLAUDE.md:293–294`, `bin/disjuntor.py:2460–2483,2542–2544,4813–4817`
2. **Escrita depois do pouso — curado.** A descrição da guarda antiga agora tem prazo. Depois do pouso da mudança, a autorização segue os caminhos e a vigência da cláusula. A reescrita vale já, e DIETA-CODEX e HOOK-STOP-9G terminam no rito antigo. `.claude/skills/codex-e-agentes/SKILL.md:24–25,36–44`, `CLAUDE.md:289–297`, `x_cortes.txt:1–2`
3. **Opus final fora da pétrea — curado.** Mão única, concorrência, schema ou multi-tenant exigem opus final. A homologação por evidência fica para os demais casos de mão dupla. Todo diff da pétrea continua com opus final completo, inclusive quando o juiz retorna falso. `CLAUDE.md:158–166,293–299`, `.claude/skills/cura-e-selos/SKILL.md:44–51`
4. **Despacho dos excluídos — curado quanto à autoria e à dependência do wrapper.** O opus volta a ter atribuição expressa sobre os dois excluídos, os selos que só os nomeiam e `.git*`. A espera pelo instrumento ficou restrita à parte entregue ao Codex. A redação da dispensa introduz o bloqueio abaixo. `CLAUDE.md:289–297`, `x_cortes.txt:1–2`

### 2. Contradição nova

**Um bloqueio.** “Sem esperar pouso nenhum” permite ler que uma obra dos excluídos pode prosseguir mesmo com um pré-requisito próprio pendente. `DEPENDENCIA-PUXA` vale para toda obra do BACKLOG. Limitar a frase a “sem esperar o pouso da mudança do wrapper e do disjuntor” resolve a contradição. `CLAUDE.md:291,295–297`, `.claude/skills/fila-e-dossie/SKILL.md:25–35`, `x_cortes.txt:1–2`

### 3. Regras vivas

**Nenhuma outra perda identificada no diff contra a base.** O despacho foi transferido para a cláusula e os ritos de verificação seguem no PRINCÍPIO e na skill. As 855 entradas do `.ref` coincidem com o texto composto da cópia. A repetição dos 12 nomes e o detalhe dos códigos de retorno ficam como menores. `CLAUDE.md:271–276,285–299`, `.claude/skills/cura-e-selos/SKILL.md:44–51`, `bin/tests/test_claude_md_regras_preservadas.sh:93–98,116–129`, `bin/tests/claude_md_linhas.ref:855`, `.claude/skills/codex-e-agentes/SKILL.md:25–28,36–44`, `bin/codex_pergunta.sh:293–303,736–743,1039–1046,1123–1146`

Emissão do recibo, pouso e efeito em produção: [nao verificado]. [nao verificado]

## 12/12 13:59 · sessao e274f21e7e15 · CODEX-ESTADO-VIGIA-CAI · verificador · origem=Code

RESUMO: verde | bloqueia 0 | proximo: conferir o construtor no host e dar baixa sem pouso | onde: x_vivo.md:59 [nao verificado]

**1. Fatos do aval.** Às 13:56, a `.path` estava `inactive/dead` e `disabled`. A `.service` estava `inactive/dead` e `static`. A autoria do desligamento consta no aval. A sonda confirma o estado das units. `x_vivo.md:3–13` · `codex_estado_aposenta_1212_1355.txt:1`

O passo 2e chama `codex_estado.sh --gerar`, que gera, raspa e só copia se o conteúdo mudou. Esse ramo sai antes do código do evento. O próprio `relato.sh` inclui o arquivo no commit e faz o push. O timer do relato está configurado para **5 minutos**, com `AccuracySec=30s`. Os seis commits do relato listados para o arquivo tiveram intervalos de **5min54s a 8min04s**. O estado vivo do timer e o atraso entre uma resposta final e sua publicação estão [nao verificado]. `bin/relato.sh:163–167,247–262` · `bin/codex_estado.sh:21–38,54–60` · `bin/hasner-relato.timer:4–8` · `bin/hasner-relato.service:12–15` · `x_vivo.md:52–58`

Na cópia, a dependência operacional encontrada é a conferência de host em `recursos.sh`, que cobra a `.path` ativa. O selo de privacidade lê os arquivos do repositório público, qualquer que seja o caminho que os publicou. Outros consumidores no host estão [nao verificado]. `bin/recursos.sh:201–213` · `bin/tests/test_publicacao_sem_nome.sh:58–73` · `x_vivo.md:14–15`

**2. Leis, PROXIMO e c4.** O PROXIMO de 13:41 previa pouso e rearme. O de 13:50 ainda previa `volta_c4`, `verif_c4` e remonte. O aval posterior cancela esses passos. A L-105 exige pouso de raia com suíte verde, condição que os anexos não comprovam para a c4. A L-126 rege a certificação da cura que segue para pouso. L-062 e L-079 tratam de silêncio e pausa, e aqui o publicador periódico continua previsto. A L-106 limita o registro no BACKLOG, portanto a baixa fica sem commit avulso de documentação. `x_vivo.md:70–73` · `codex_estado_aposenta_1212_1355.txt:1` · `x_leis.md:98,108,133–134,149` [nao verificado]

O defeito de limite de partidas motivou a obra no BACKLOG. A espera que, na cópia, ainda conta de `ultimo_push` fica toda no ramo do evento. A rede retorna antes dela. Há um risco compartilhado visível: a cópia final usa `cp` direto no destino, então uma falha durante a cópia pode deixar o arquivo **local** parcial. Ocorrência em produção e conteúdo exato da c4 estão [nao verificado]. `app/docs/BACKLOG.md:2425` (vivo, reproduzido em `x_vivo.md:73`) · `bin/codex_estado.sh:24–38,54–66,83–85`

**3. Selos e rearme.** Pela leitura, desligar as units por si só não torna vermelho o `test_codex_estado_evento.sh` nem o `test_codex_estado.sh`. O primeiro confere arquivos e listas, usa `CODEX_SYSTEMCTL=true` na simulação e, quando disponível, cria uma unit transitória própria no bloco 7. O segundo testa geração, raspagem e isolamento do passo 2e. Já **`bin/recursos.sh --conferir` retorna 1** com a `.path` inativa nas listas padrão. Para a `.service`, ele cobra `CPUAffinity`. Resultado de execução dos selos [nao verificado]. `bin/tests/test_codex_estado_evento.sh:17–36,46–55,99–113` · `bin/tests/test_codex_estado.sh:90–119` · `bin/recursos.sh:42–43,201–213,229–232`

A rotina capaz de reativar a `.path` é `apontar()`, quando o ramo de evento roda e o `dia.conf` mudou. Ela chama `daemon-reload` e `restart`. O timer do relato chama `--gerar` e sai antes disso. Nenhum outro rearme foi identificado na cópia. Chamadores externos estão [nao verificado]. `bin/codex_estado.sh:41–60` · `bin/relato.sh:167` · `bin/hasner-codex-estado.path:9–11` · `bin/hasner-codex-estado.service:6–9`

**4. Execução pela sessão.**

1. Conferir no host se ainda há construtor **desta obra**. O bloco de processos veio vazio e não fornece PID. Se o wrapper estiver vivo, enviar `TERM` ao PID confirmado e aguardar o fecho do executor e dos filhos. Se já saiu, seguir para a baixa. Cancelar a sequência de `volta_c4`, `verif_c4`, remonte e pouso. `x_vivo.md:59–62,70–71` · `bin/codex_pergunta.sh:490–507,544–548` · `bin/codex_admissao.py:139–163` · `codex_estado_aposenta_1212_1355.txt:1`
2. Em `logs/CODEX-ESTADO-VIGIA-CAI/PROXIMO.md`, substituir o plano ativo por **`- estado: ENCERRADA (aposentada)`**. Esse estado fecha a obra para o coletor de RC e impede que a ACORDA leia dali um plano armado. `codex_estado_aposenta_1212_1355.txt:1` · `bin/rc_sem_colher.py:413–428` · `bin/acorda.py:44–67`
3. No `app/docs/BACKLOG.md:2425` vivo, atualizar a célula **ESTADO** da obra. Texto proposto: **FECHADA SEM POUSO** (aposentada) pelo aval CODEX-ESTADO-APOSENTA-1212-1355. c4 `5c002d27a` preservada na wt. O leitor da fila reconhece `FECHADA` no começo da célula. Registrar no RELATO uma linha com o motivo do não pouso e seguir a fila. `x_vivo.md:72–73` · `bin/hook_stop_fila1.py:60–67,174–176` · `x_leis.md:133,137` · `codex_estado_aposenta_1212_1355.txt:1`

**A wt `wt-codex-codex-estado-vigia-cai-133814` fica como está**, em `5c002d27a`, detached. Ficam proibidos relançar a obra, religar as units, pousar a c4 e mexer em `bin/recursos.sh`, `bin/codex_estado.sh` ou nos selos. A faxina e seu commit são do Ronald depois do comboio. Esta conferência foi somente leitura. `x_vivo.md:60–62` · `codex_estado_aposenta_1212_1355.txt:1`

_12764 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
