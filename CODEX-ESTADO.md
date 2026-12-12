# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 14:03** · publicado em **12/12/2026 14:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 12/12 13:56 · sessao 26264fd222b9 · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: alinhar recibo, guarda de escrita, despacho dos excluídos e opus final fora da pétrea | onde: .claude/skills/codex-e-agentes/SKILL.md:28

### 1. Quatro bloqueios da p3

| Bloqueio | Veredito na p4 |
|---|---|
| **1. Opus assume toda recusa na transição** | **Curado.** A recusa deixou de transferir a construção ao opus. O texto entra já, a autoria do Codex vale para a parte entregue em obra aberta depois do 0950, e DIETA-CODEX e HOOK-STOP-9G terminam no rito antigo. A guarda muda após o pouso do instrumento. `CLAUDE.md:289–297`, `x_cortes.txt:1–2` | [nao verificado]
| **2. Gatilho do recibo** | **Aberto.** A cláusula conserva corretamente o `APROVA-DIFF` para toda a pétrea. A skill estende a esse universo a cobrança automática e o formato `guardado=<sha256>`. Para um diff só de `CLAUDE.md`, a rotina indicada devolve `guardado=nenhum` e a porta segue sem cobrar. Nesta p4, o `.ref` em `bin/` aciona a cobrança antes da classificação de mão. Na prova em memória, `.claude/migrations/exemplo.py` acionou a porta e `app/docs/migrations/exemplo.py` caiu na exclusão. A skill precisa remeter a cobrança automática ao `digest_guardado` e preservar a exigência do corte também onde a porta atual não alcança. `.claude/skills/codex-e-agentes/SKILL.md:28–35`, `CLAUDE.md:293–294`, `bin/disjuntor.py:2378–2390,2460–2483,2542–2544,4813–4817`, `x_cortes.txt:1` |
| **3. Escrita depois do pouso** | **Parcial, ainda bloqueia.** A ressalva sobre configuração do Code e o parêntese sobre `CLAUDE.md` e `.claude/` corrigem o veto anterior. A mesma skill continua dizendo, sem marco de vigência, que «O VIVO» recusa a lista fechada inteira e tudo fora de `app/` e `bin/`. Essa instrução faria recusar caminhos entregues ao Codex mesmo depois do pouso. `.claude/skills/codex-e-agentes/SKILL.md:35–42`, `CLAUDE.md:289–297`, `x_cortes.txt:1–2` |
| **4. Escolha do verificador** | **Curado para a pétrea.** A skill manda chamar opus final mesmo quando o juiz retorna falso. Na chamada isolada com os quatro caminhos da p4, o juiz deu mão dupla. Para esse diff, o rito escrito exige mão única, opus final completo e recibo. `.claude/skills/cura-e-selos/SKILL.md:48–51`, `CLAUDE.md:293–294`, `bin/mao_unica.py:220–237`, `x_cortes.txt:1` |

### 2. Diferenças frente ao laço e regras vivas

- **Homologação pela evidência.** Preservar RED-CERTO, mutantes, inteira e verificador Codex em mão dupla fora da pétrea conserva a regra da base. O **terceiro bloqueio** é conservar junto a frase «opus final completo só em MÃO ÚNICA». Ela permitiria pular o opus final em concorrência, schema ou multi-tenant classificados como mão dupla, embora o PRINCÍPIO e a skill o exijam. `CLAUDE.md:290–292` (base do diff), `CLAUDE.md:158–166,298–299`, `.claude/skills/cura-e-selos/SKILL.md:44–51`
- **Pré-requisito e despacho dos excluídos.** Esperar o pouso para abrir a construção Codex nos caminhos entregues aplica a guarda vigente e `DEPENDENCIA-PUXA`. O **quarto bloqueio** é estender essa espera a toda obra nova da pétrea. Uma obra só de `bin/deploy.sh`, por exemplo, ficaria esperando uma habilitação que o corte não lhe dá e que a via opus atual não exige. A mesma passagem preserva os vetos ao Codex, mas perde a atribuição expressa da construção dos excluídos ao opus que constava na base. A data de abertura da obra do próprio instrumento é [nao verificado]. `x_cortes.txt:1–2`, `CLAUDE.md:271–273,290–291` (base do diff), `CLAUDE.md:289–297`, `.claude/skills/fila-e-dossie/SKILL.md:15–29,35`, `bin/tests/test_wrapper2_lista_fechada.sh:80–98`
- **Menores.** A skill repete os 12 nomes embora a cláusula declare fonte única. Os nomes conferem com o wrapper da cópia. O `rc 3` da cláusula descreve a recusa no inventário final; pré-check e revalidação recusam com `rc 2`. `CLAUDE.md:286–288,295–297`, `.claude/skills/codex-e-agentes/SKILL.md:25–28`, `bin/codex_pergunta.sh:293–303,736–743,1039–1046,1123–1146`

### 3. Selos

- **Regras preservadas.** O `.ref` coincide exatamente com as **853** entradas recalculadas do texto composto. O índice e os gatilhos das 16 skills passaram pelas funções do selo. Em memória, o controle dos nomes, blocos e ponteiros passou e os oito mutantes foram rejeitados. `bin/tests/claude_md_linhas.ref:853`, `bin/tests/test_claude_md_regras_preservadas.sh:54–129,141–220`
- **Agente no modelo e wrapper.** Os critérios de leitura do texto em `divergencia` e `frequencia` passaram. O bloco E do selo do wrapper passou com 12 itens e 59 selos classificados. Os demais casos do wrapper ainda cobram a guarda antiga, e o ajuste segue para o pouso do instrumento, conforme a cláusula. `bin/tests/test_agente_no_modelo.sh:330–394,397–447`, `bin/tests/test_wrapper2_lista_fechada.sh:18–44,65–98`, `CLAUDE.md:295–297`
- Execução integral dos scripts e da suíte, instalação dos hooks, emissão do recibo, pouso e efeito em produção: [nao verificado]. [nao verificado]

## 12/12 13:54 · sessao 0bd592054742 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: verde 2 | proximo: Code valida o RED e a suíte da cópia, depois segue ao opus | onde: app/core/datas_cravadas.py:39

- **Semana de referência.** Declarei `segunda` como `APOIO`, com o motivo no registro. O censo continua encontrando `07/12/2026`, agora como referência fixa de `0=Seg` a `6=Dom`. Nas chamadas da guarda, `eh_dia_trabalho` e `marcos_do_dia` usam a data apenas pelo dia da semana. `intervalo_cadastrado` com dia explícito lê a duração cadastrada ou as pausas obtidas desses marcos. As três leituras independem do ano e do mês. `app/core/datas_cravadas.py:39` · `app/escala/models.py:604` · `app/escala/models.py:830` · `app/escala/models.py:224` · `app/escala/models.py:304` · `app/ponto/juiz_batida.py:136`
- **Composição.** A execução de `censo()` mediu 55 entradas. Registrei a única inclusão, `ponto/juiz_batida.py::_intervalo_do_template`. A medida segue as chamadas do juiz, e `periodos_do_dia` usa essa função interna para obter os minutos e a fonte da leitura histórica do template. `CONTAGENS_REGISTRADAS` bateu por função e padrão, com 9 ocorrências de pareamento e 109 de derivação de dia. `app/core/medida_turno_do_par.py:380` · `app/ponto/turnos.py:1645` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:419` · `app/core/tests/test_medida_turno_do_par.py:145` · `app/core/tests/test_medida_turno_do_par.py:562`

**Testes em memória.** `test_selo_sem_data_cravada` passou **5/5** e `test_medida_turno_do_par` passou **43/43**. Usei a receita do cabeçalho para o módulo de turno. No selo de datas, apliquei a mesma troca de `SimpleTestCase` e mantive a fixture temporária em memória, com a data da sonda fixada em `12/12/2026` para reproduzir o anexo. `app/core/tests/test_medida_turno_do_par.py:43` · `app/core/tests/test_selo_sem_data_cravada.py:21` · `app/core/tests/test_selo_sem_data_cravada.py:88`

**RED e mutantes.** A c28 reproduziu as três falhas por asserção. Retirar em memória a declaração `('escala/models.py', 'segunda')` fez a data voltar a `DECIDE`, com duas falhas. Retirar em memória `_intervalo_do_template` de `COMPOSICAO_REGISTRADA` fez a catraca falhar pela entrada ausente. `app/core/tests/test_selo_sem_data_cravada.py:28` · `app/core/tests/test_selo_sem_data_cravada.py:37` · `app/core/tests/test_medida_turno_do_par.py:506`

Suíte completa, certificação do Code e opus final **[nao verificado]**. [nao verificado]

## 12/12 13:51 · sessao 334f6909f20c · PETREA-CODEX-1212-0945 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: redesenhar a clausula pelos dois cortes e alinhar as skills | onde: CLAUDE.md:285

## 1. Decisão do laço

**(c) Redesenhar a cláusula.** O gatilho está provado: os dois laudos apontam para `CLAUDE.md` e a contagem subiu de 2 para 4. O redesenho mantém a entrega literal dos dois cortes e deixa a cláusula responder por autoria, vigência e rito. A guarda e o gatilho do recibo têm suas próprias fontes. Isso aplica MENOS-E-MAIS e o escopo literal da LEI-AKITA 9. `x_verif_p2.md:1`, `x_verif_p3.md:1`, `CLAUDE.md:31–32,167–171,204–213`, `x_cortes.txt:1–2`

- **(a) Continuar remendando a p3 perde** porque corrigir o parágrafo de transição em detalhe manteria no texto uma cópia dos predicados do instrumento. A p3 já mostra o custo: acertou o caso do `.ref` e introduziu uma generalização incorreta sobre o recibo. `CLAUDE.md:296–303`, `x_verif_p3.md:3`, `bin/disjuntor.py:2460–2461,2471–2483`
- **(b) Reduzir o escopo do corte perde** porque retirar parte da autoria, do rito ou da vigência deixaria uma entrega literal sem cumprir. Cortar a prosa sobre o código faz parte do redesenho e preserva essas três obrigações. `x_cortes.txt:1–2`, `CLAUDE.md:31–32,167–171`

## 2. Os quatro bloqueios

| Bloqueio | Classificação e cura |
|---|---|
| **1. Opus assume toda recusa na transição** | **Erro contra o corte.** Retirar “e o item da petrea assim recusado o opus constroi” elimina a atribuição indevida. A recusa comprova que a via Codex está fechada. A autoria das obras novas vem do 0950. Qualquer transferência temporária ao opus exigiria corte. `CLAUDE.md:289–301`, `x_cortes.txt:1–2`, `bin/codex_pergunta.sh:1123–1146` |
| **2. Gatilho do recibo** | **Descrição do código dispensável na cláusula.** Retirar o item 3(a) e sua remissão em 302–303 resolve o erro. O `.ref` em `bin/` aciona a porta. O filtro também alcança `.claude/migrations/exemplo.py` e exclui `app/docs/` antes de procurar `migrations/`. A obrigação de `APROVA-DIFF` para toda a pétrea continua no texto por força do 0945. `CLAUDE.md:294–303`, `diff.patch:1`, `bin/commit_msg.sh:29–42`, `bin/disjuntor.py:2378–2390,2460–2483`, `x_cortes.txt:1` |
| **3. Escrita em `CLAUDE.md` e `.claude/`** | **Conflito com skill.** A cláusula entrega esses caminhos, mas a skill veta a configuração do Code e restringe a escrita a `app/` e `bin/`. Exige alinhar a skill à entrega já autorizada e descrever o limite de escrita da cópia como vigente até o pouso da mudança. `CLAUDE.md:289–290,304–306`, `.claude/skills/codex-e-agentes/SKILL.md:23–43`, `bin/codex_pergunta.sh:1068–1079`, `x_cortes.txt:1–2` |
| **4. Escolha do verificador** | **Conflito com skill.** A regra de final pelo Codex quando o juiz retorna falso precisa ceder à regra expressa da pétrea. A correção é uma remissão na skill ao opus final obrigatório do 0945. O retorno atual do juiz explica a divergência operacional. `CLAUDE.md:294–299`, `.claude/skills/cura-e-selos/SKILL.md:44–51`, `bin/mao_unica.py:199–237`, `x_cortes.txt:1` |

Há um limite concreto no bloqueio 2. Para um diff só de `CLAUDE.md`, a cópia devolve `guardado=nenhum` e a porta segue sem cobrar o recibo. A obrigação escrita do 0945 é mais ampla que a cobertura do instrumento. `bin/disjuntor.py:2460–2461,2471–2483,2542–2544,4813–4817`, `x_cortes.txt:1`

## 3. Entre o 0950 e o pouso do wrapper [nao verificado]

**Os cortes respondem quem tem a autoria.** Para os caminhos transferidos, obra aberta depois do 0950 é do Codex, com opus na conferência. DIETA-CODEX e HOOK-STOP-9G terminam no rito antigo. O 0945 adia o efeito da mudança do wrapper e do disjuntor até o pouso. A cópia comprova que a guarda antiga ainda recusa esses caminhos. `x_cortes.txt:1–2`, `bin/codex_pergunta.sh:283–303,347–357,1123–1146`

- **Codex é o titular e a construção espera a guarda.** Custo: o passo de escrita aguarda o pouso. A lei da fila já permite preparar o dossiê, puxar o pré-requisito e seguir com as obras independentes. `.claude/skills/fila-e-dossie/SKILL.md:15–29,31–35`, `CLAUDE.md:203–224`, `x_cortes.txt:1–2`
- **Opus constrói até a guarda mudar.** Essa leitura toma a guarda vigente como continuação do despacho antigo. O ganho seria adiantar os caminhos que o opus consegue assumir. O custo é estender o rito antigo a obras novas, contra o marco do 0950. A própria abertura antiga do subagente também não cobre `CLAUDE.md` isolado. `CLAUDE.md:234–241,271–276`, `app/docs/BACKLOG.md:2236`, `bin/disjuntor.py:3900,4087–4099`, `bin/tests/test_agente_no_modelo.sh:171–175`, `x_cortes.txt:2`

**O despacho é por dependência do pouso.** `LEIS.md` exige corte literal para regra nova, `CORTES.md` dá o princípio de simplificação e o `BACKLOG.md` registra o despacho anterior. Nenhum desses registros concede autoria temporária ao opus. Há lacuna de autorização se for preciso construir **antes** do pouso, inclusive se a própria obra que habilita o wrapper depender de si mesma. A data de abertura dessa obra de instrumento é [nao verificado]. Para uma obra dependente comum, a lei da fila já resolve o encaminhamento. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:628`, `app/docs/BACKLOG.md:2236`, `CLAUDE.md:185–195`, `.claude/skills/fila-e-dossie/SKILL.md:35`, `x_cortes.txt:1–2`

## 4. Texto integral proposto

A fonte única e o ponteiro histórico vêm da cláusula anterior. A entrega, a vigência e o rito vêm dos dois cortes. Selos mistos entram porque também são selos de um item entregue. `CLAUDE.md:115,285–295`, `app/docs/LAPIDES.md:922–949`, `bin/codex_pergunta.sh:283–303,347–350`, `x_cortes.txt:1–2`

```md
## CLAUSULA PETREA (PETREA-CODEX-1212-0945 e PETREA-CODEX-JA-1212-0950; LAPIDES.md#lap-78)

A PETREA tem fonte unica em `bin/codex_pergunta.sh`, no `JUIZ-FECHADA`
e nas tags `p_claudemd`, `p_claude` e `p_git` do `_INVENTARIO_PY`.

Esta reescrita entra JA, sem esperar o comboio. Em obra de petrea aberta depois
do 0950, o Codex constroi `CLAUDE.md`, `.claude/` e os itens de `FECHADA`,
exceto `bin/deploy.sh` e `bin/raspar_publico.py`. Constroi tambem os selos dos
itens entregues, inclusive os mistos. Selos exclusivos dos dois excluidos e
`.git*` ficam fora do Codex. Na parte entregue ao Codex, o opus so confere.
Obras abertas antes do aval, inclusive DIETA-CODEX e HOOK-STOP-9G, terminam
no rito antigo, com opus na construcao.

Todo diff que toca a petrea e MAO UNICA, com opus final completo e `APROVA-DIFF`
antes do merge. O Codex so altera `JUIZ-FECHADA` ou `PROIBIDOS` do
`_INVENTARIO_PY` com esse rito.

A mudanca do wrapper e do disjuntor, com o ajuste de
`bin/tests/test_wrapper2_lista_fechada.sh`, entra depois do pouso do comboio
e so vale apos o proprio pouso. [nao verificado]
```

## 5. Trechos a trocar no mesmo diff de texto

**Sim, as duas skills precisam mudar.** Elas compõem a mesma lei que o `CLAUDE.md`. A remissão da p3 cobre apenas autoria e deixa de pé as instruções sobre escrita e verificação final. `CLAUDE.md:75–78,304–314`

| Trecho | Antes | Depois |
|---|---|---|
| **`codex-e-agentes`, autoria** — `.claude/skills/codex-e-agentes/SKILL.md:21–28` | “MENOS a LISTA FECHADA, que fica SO com o opus”, seguido da lista. | “A escrita de codigo e testes e do papel construtor. `bin/` comum e migrations seguem com o Codex. Migrations seguem MAO UNICA, e o Codex nunca roda migrate nem HUP. Autoria e vigencia na petrea seguem a CLAUSULA PETREA. `app/config/crons.py` segue o CODEX item 2.” |
| **`codex-e-agentes`, recibo** — `.claude/skills/codex-e-agentes/SKILL.md:28–35` | “MERGE que toca `bin/` ou migrations so commita com `APROVA-DIFF`…” | “A porta do commit de merge cobra `APROVA-DIFF` de cada obra quando `bin/disjuntor.py::digest_guardado` identifica caminho guardado. Na petrea vale a exigencia da CLAUSULA PETREA.” O restante do parágrafo descreve formato, escritor e validação do recibo. `bin/disjuntor.py:2471–2483,2532–2558` |
| **`codex-e-agentes`, guarda e configuração** — `.claude/skills/codex-e-agentes/SKILL.md:35–40` | “O VIVO […] recusa […] CLAUDE.md, `.claude/`” e “mexer em config do Code” como veto geral. | “A guarda anterior ao pouso da mudanca do wrapper e do disjuntor recusa a petrea. A escrita na configuracao do Code segue a entrega e a vigencia da CLAUSULA PETREA.” A troca incide no alcance pétreo dessas frases. `bin/codex_pergunta.sh:283–303,355–357`, `x_cortes.txt:1–2` |
| **`codex-e-agentes`, limite de escrita** — `.claude/skills/codex-e-agentes/SKILL.md:41–43` | “escrita so em `<wt>/app` e `<wt>/bin` (`-C <wt>/app --add-dir <wt>/bin`)”. | “Escrita na copia propria, em `<wt>/app` e `<wt>/bin` nos caminhos admitidos pelo wrapper. Apos o pouso da mudanca, a escrita alcanca tambem `CLAUDE.md` e `.claude/` nos termos da CLAUSULA PETREA.” `bin/codex_pergunta.sh:1068–1079`, `x_cortes.txt:1–2` |
| **`cura-e-selos`, verificação final** — `.claude/skills/cura-e-selos/SKILL.md:48–51` | “MAO DUPLA (`bin/mao_unica.py::mao_unica` = falso) tem a verificacao FINAL pelo Codex” e “`bin/` da lista fechada e kernel do Code seguem com o opus”. | “Todo diff que toca a petrea segue a CLAUSULA PETREA para verificacao final. Mao unica, concorrencia, schema ou multi-tenant exigem opus final. Nos demais casos de mao dupla, a final e do Codex verificador (`CODEX_PAPEL=verificador`), e o Code confere o laudo e pousa.” `CLAUDE.md:163–166,294–295`, `x_cortes.txt:1` |

No **CODEX item 2**, trocar a atribuição direta da pétrea ao opus por “Na petrea, a autoria segue a CLAUSULA PETREA”, preservando as atribuições de `app/config/crons.py` e de caminhos com segmento `models/`. O mesmo diff textual precisa atualizar o `.ref` do texto composto, que inclui as duas skills. O ajuste do selo do wrapper acompanha o pouso do instrumento. `CLAUDE.md:267–276`, `bin/tests/test_claude_md_regras_preservadas.sh:93–97,116–138`, `x_cortes.txt:1–2`

**Verificação desta leitura.** As 860 linhas do `.ref` da p3 conferem com o texto composto da cópia. O texto acima é proposta. Execução dos selos, recibo, instalação dos hooks e efeito em produção: [nao verificado]. `bin/tests/claude_md_linhas.ref:860`, `bin/tests/test_claude_md_regras_preservadas.sh:116–129`

## 12/12 13:47 · sessao 7e03a0a5213e · CODEX-ESTADO-VIGIA-CAI · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED-CERTO e suíte, depois opus verificar | onde: bin/r.md:5

A c4 decide a espera sob `relato.lock`, libera a trava antes de dormir e relê `ultima_execucao` a cada retomada, dentro do orçamento total de 600 s. [bin/codex_estado.sh:62](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:62)

Falha no `git add` encerra com erro. O evento confere o `HEAD` no `origin` mesmo com bruto igual, tenta enviar a pendência e só grava `ultimo_bruto` após confirmação remota. Falhas do vigia ou do carimbo aparecem no stderr e no `rc` final sem impedir a publicação. O reapontamento pendente é repetido na próxima execução. [Publicação](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:125), [Vigia](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:43), [Carimbo](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:81)

Os casos RED e os cinco mutantes estão em `bin/r.md`:

1. Lê o carimbo antes da trava e reaproveita o valor na retomada. [bin/r.md:19](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:19)
2. Descarta o erro do `git add`. [bin/r.md:44](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:44)
3. Só tenta push quando cria commit na própria execução. [bin/r.md:67](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:67) [nao verificado]
4. Descarta as falhas do vigia e do carimbo e pula a retomada com `dia.conf` igual. [bin/r.md:91](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:91)
5. Volta a ler o bruto duas vezes, duplica o sleep e a gravação do carimbo e remove a saída antecipada de `--gerar`. [bin/r.md:136](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:136)

`bash -n`, `git diff --check`, as sondas com stubs e `git apply --check` dos cinco blocos passaram. Suíte, RED-CERTO e comportamento em produção [nao verificado]. [Script](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:1), [Casos RED](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:5) [nao verificado]

## 12/12 13:45 · sessao 409be743fe50 · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: devolver o aval ao chat antes do pouso e do install | onde: app/config/crons.py:757

**Três bloqueios**

1. **O diff muda o horário de um cron que dispara recálculo de folha.** `flip_automatico --competencia --apply` passa de 07:12 para 07:49. A seção 5 descreve a correção da batida, a trilha e o push. Falta o efeito financeiro: a mudança de tipo chama `recalcular_por_evento`, que chega a `recalcular_fechamento_mes`. O aval proíbe mexer em cron de dinheiro e a LEI-AKITA 9 exige escopo literal. O efeito em valores reais fica [nao verificado]. `app/config/crons.py:757`, `app/ponto/management/commands/flip_automatico.py:64–91`, `app/ponto/services/flip_batida.py:49–54`, `app/ponto/registro_batida.py:254–262,358–373`, `app/ponto/services/fechamento.py:2188–2195`, `CLAUDE.md:31–32`.
2. **O medidor ainda aceita ensaio da sombra que terminou em `FALHOU`.** A c22 corrigiu a distinção que o c19b apontava em `crons.sh`: render falho sai com `1`, diff válido sai com `2`. Mas `sombra.sh --bloco` pode carimbar `FALHOU` e sair com `0` pelo `echo` final. Esse `0` passa no filtro da c22 e pode substituir a medida anterior. O filtro de hora também continua aceitando um disparo semanal na mesma hora de outro dia. A LEI-AKITA 6 manda curar bug provado no caminho. A ocorrência desses casos no host fica [nao verificado]. `bin/crons.sh:18–23`, `bin/sombra.sh:526–539,583`, `bin/crons_duracao.py:31–36,92–118`, `app/config/crons.py:2464–2480`, `CLAUDE.md:24–25`.
3. **O placar da c22 ainda acusa dependência quebrada com o cartório completo.** Em memória, alimentei a lógica da cópia com todas as execuções esperadas de uma segunda-feira, sem erros, e com o carimbo do fio válido. O placar emitiu 13 `DEPENDENCIA_QUEBRADA`. Por exemplo, `detectar_intervalo_ausente/-` procura `processar_cartorio/-`, embora a grade registre o cartório em `2`, `3` e `4`. As “91 entradas sem erro” do `PROXIMO` não demonstram esse contrato. A LEI-AKITA 6 também se aplica aqui. Alarmes efetivos em produção ficam [nao verificado]. `app/core/management/commands/pipeline_placar.py:40–53,112–139,160–163`, `app/config/crons.py:534,672`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:2` (anexo), `CLAUDE.md:24–25`.

**Aval, contrato e rito**

- A palavra de pouso atende ao pedido do `CRON-DECIDE` para a grade refeita. Inteira verde, integral dos três selos, Opus final e `APROVA-DIFF` cabem no rito. A remontagem exige certificação e recibo do diff da árvore que efetivamente pousar. O recorte registra a inteira em andamento e a composição sobre SELO-SO, DIETA e PETREA. Inteira verde, integral, recibo final e vez de pouso consumada ficam [nao verificado]. `app/docs/RELATO.md:103–104` (recorte vivo), `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:2`, `CLAUDE.md:285–301`, `.claude/skills/codex-e-agentes/SKILL.md:28–34`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`.
- Guardar `crontab -l` na pasta da obra, rodar `install --seco`, colher um dry do detector no RELATO e depois fazer `install` + `check` cabem no `PROXIMO`. O backup automático do `install` vai para outro caminho. Pela L-105/L-107, o instrumento tem pouso próprio e o merge e `bin/deploy.sh` são um ato só, sem intercalar a prévia ou a instalação. Pela L-126, a execução em produção é do Code. A fila segue para as demais obras. `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:11,19` (anexo), `bin/crons.sh:18–30`, `app/docs/LEIS.md:131–133,147`, `app/docs/CORTES.md:50`, `CLAUDE.md:179–190`.
- A marca CRON-15 sai com a cura, como manda a trilha A do `CRON-15-FIM-0512-1102`. A prorrogação até 14/12 às 23:59 é o ato separado do `CRON-DECIDE` enquanto a cura aguarda. Sua execução fica [nao verificado]. O retroativo de 27/11 a 10/12 está registrado para decisão futura e fica fora da execução. O registro do aval no `CORTES.md` vivo fica [nao verificado]. `app/docs/PROMPTS.md:3530–3531`, `app/docs/RELATO.md:103–104` e `app/docs/BACKLOG.md:879` (recorte vivo), `app/core/management/commands/crons.py:35–55`, `app/docs/CORTES.md:3–7`.

**O que o install muda**

- A seção 5 do c19b ainda descreve os horários e os principais efeitos da grade, com a lacuna financeira e o problema do placar acima. O render da cópia deu **107 linhas ativas**. Entram na grade `acorda_code.sh` a cada cinco minutos e `acorda.py --uma-vez` a cada minuto, com as cadências que a cópia atribui ao host e agora com o envelope que grava placar e carimbo. O diff apresentado não exclui um job nominal da grade. Como o `install` **substitui o crontab inteiro**, qualquer linha exclusiva do host que não estiver no render será removida. A lista efetiva de inclusões e remoções do host fica [nao verificado]. `app/config/crons.py:342–348,2012–2042,2092–2093`, `bin/cron_run.sh:5–25`, `bin/crons.sh:18–30`.
- Entre as mudanças de hora, a sombra vai de 04:11 para **00:13**, com dump próprio. Métricas, scores, reload, eval, pré-fechamento e health passam a **04:07, 04:09, 04:16, 05:02, 05:35 e 05:38**. O cartório passa de 06:27/06:29/06:31 para **06:27/07:10/07:22**. O placar vai de 07:40 para **08:40**, `gerar_alertas` de 08:00/18:00 para **08:47/18:47** e disputas de 08:00 para **08:50**. A grade completa está na consulta de horários. A menção a 03:30 na L-083 cede à fonte única de horários da skill de crons. `app/docs/CRONS.md:32–50,72–112,118–135`, `app/docs/LEIS.md:110`, `.claude/skills/crons-e-tabuleiro/SKILL.md:21–26`.
- `pre_fechamento --apply` grava pauta do DP. Também mudam os prazos dos elos que vigiam o TXT, gravam o Retrato Folha e carimbam a porta do export. O recálculo agendado como consequência do `flip_automatico` é o conflito concreto com a restrição de dinheiro. `app/folha/management/commands/pre_fechamento.py:7–14`, `app/docs/CRONS.md:56–66`, `app/config/orcamento_cron.py:40–50`, `app/ponto/registro_batida.py:254–262,358–373`.

**Conta da duração e dry do par relâmpago**

- **A fórmula estatística fica, o conjunto de amostras e o orçamento mudam.** Continuam p95, janela de sete dias, fator 1,5 e piso de 30 s. A c22 separa nome e empresa, filtra pela agenda instalada e pelo rc, e deriva o prazo da corrente pela grade. A separação por empresa e o prazo derivado já têm aval escrito. A sombra usar o piso das 00:13 com dump próprio também tem corte escrito. O defeito de classificação das amostras é o que sobra nessa conta. `bin/crons_duracao.py:31–36,43–74,92–101`, `app/config/orcamento_cron.py:11–50`, `app/config/crons.py:241–242,284–305,386–388`, `app/docs/PROMPTS.md:3467,3527,3560`.
- **O dry autorizado é uma leitura de negócio, com possibilidade de escrita em log.** O comando exato é `docker exec saas_core python manage.py tenant_command detectar_par_relampago --schema=juliani --dias 2`. O padrão já é dry. O comando imprime candidatos, recusas e exportadas, e termina com `DRY: N candidato(s) a sinal`. Só `--apply` chama a lavra de `MetricaSnapshot`. O caminho dry não altera batidas, chamados ou folha e não envia push. Uma recusa de guarda pode gravar em `/app/logs/ponto.log`, portanto não há garantia de zero escrita em arquivo. O aval manda levar só a contagem ao RELATO. A autorização específica cobre esse único dry, e a proibição continua valendo para `--apply` fora do cron. A contagem real fica [nao verificado]. `cron_pousa_1212_1338.txt:1`, `app/config/crons.py:17–21`, `app/ponto/management/commands/detectar_par_relampago.py:130–137,211–278`, `app/ponto/services/par_relampago_na_lista.py:219–254`, `app/config/settings/saas.py:160–181`.
- **Sim, no render da c22 fica diariamente às 06:26 com `--dias 2 --apply`.** A linha aparece como contexto inalterado no diff. A linha que está instalada no host fica [nao verificado]. `app/config/crons.py:657,2020–2029`, `app/docs/CRONS.md:50`.

## 12/12 13:43 · sessao 8219fbde6f2f · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: acertar autoria na transição, gatilho do recibo e remissões às skills | onde: CLAUDE.md:296–306

**P2 e 0950.** A p3 corrigiu os dois exemplos de autoria da p2. `crons.py` e `models/` ficam expressamente com o opus, e a frase sobre recusa agora se limita à pétrea. Corrigiu também o caso central da porta: este diff já exige `APROVA-DIFF` por causa do `.ref` em `bin/`, mesmo com o juiz retornando mão dupla. A generalização do gatilho ainda precisa de ajuste. **“Entra JA” responde ao 0950**: a reescrita entra sem esperar o comboio, a abertura da obra define a vigência, e DIETA-CODEX e HOOK-STOP-9G terminam no rito antigo. `x_verif_p2.md:5`, `x_cortes.txt:2`, `CLAUDE.md:289–303`, `bin/disjuntor.py:2378–2390,2460–2483`

### Cláusula, frase a frase

| Trecho | Comparação com os cortes |
|---|---|
| `CLAUDE.md:115,285–288` | **Acrescenta contexto.** Atualiza o índice e preserva a fonte única da definição anterior. Os 12 caminhos, o predicado dos selos e as três tags conferem. `x_cortes.txt:1–2`, `bin/codex_pergunta.sh:285–303`, `bin/disjuntor.py:3990–4004` |
| `CLAUDE.md:289–293` | **Equivale no despacho.** Entrega os dez itens, seus selos, `CLAUDE.md` e `.claude/`. Mantém fora `deploy.sh`, `raspar_publico.py`, `.git*` e os selos exclusivos dos dois scripts. A regra do selo misto explicita “os selos deles”. As duas obras anteriores e as exceções de `crons.py` e `models/` ficam expressas. `x_cortes.txt:1–2`, `CLAUDE.md:271–276`, `bin/codex_pergunta.sh:283–302` |
| `CLAUDE.md:294–295` | **Equivale à porta do 0945.** Todo diff da pétrea exige mão única, opus final completo e recibo antes do merge. Mexer na própria lista ou em `PROIBIDOS` exige o mesmo rito. `x_cortes.txt:1` |
| `CLAUDE.md:296–301` | **Equivale nos marcos e acrescenta a transição.** A reescrita entra já e o instrumento vale após seu pouso. Nomear “o pouso da mudança do wrapper e do disjuntor” no lugar de “pouso dela” é melhoria menor. Já atribuir ao opus toda recusa da pétrea na transição amplia o corte. `x_cortes.txt:1–2`, `CLAUDE.md:296–301` | [nao verificado]
| `CLAUDE.md:302–306` | **Preserva o rito externo e acrescenta remissões.** Mantém a homologação por evidência e ressalva o recibo. As remissões ao CODEX 2 e às skills só substituem frases de autoria. A formulação “opus final completo só em mão única” já existia e segue em tensão com a exigência de opus final também em concorrência, schema e multi-tenant. `diff.patch:1`, `CLAUDE.md:163–166,302–306`, `.claude/skills/cura-e-selos/SKILL.md:44–51` |

### Quatro bloqueios

1. **Autoria durante a transição.** O item 3(c) manda o opus construir qualquer item da pétrea recusado até o pouso do instrumento. Isso alcança uma obra aberta depois do 0950, que o item 1 atribui ao Codex com opus na conferência. A recusa do wrapper comprova que a via Codex ainda está fechada. O corte reserva expressamente o rito antigo às obras anteriores. `CLAUDE.md:289–301`, `x_cortes.txt:1–2`, `bin/codex_pergunta.sh:355–366,1123–1146`
2. **Gatilho do recibo.** O caso do `.ref` está correto. A dispensa para merge só de `.claude/` ou `.git*` é ampla demais: um caminho como `.claude/migrations/exemplo.py` aciona o recibo. No outro sentido, o digest exclui `app/docs/` antes de procurar `migrations/`. A regra aplicável é o gatilho no diff `HEAD → árvore do commit de merge`, depois dessa exclusão. `CLAUDE.md:297–298`, `diff.patch:1`, `bin/commit_msg.sh:29–42`, `bin/disjuntor.py:2447–2461,2471–2483,2532–2558`
3. **Escrita depois do pouso.** A cláusula entrega `CLAUDE.md` e `.claude/` ao Codex, mas a skill ainda proíbe mexer na configuração do Code e limita a escrita a `<wt>/app` e `<wt>/bin`. A remissão final deixa essas instruções de pé. O conflito alcança, por exemplo, `.claude/settings.json`, que configura o `PreToolUse`. `CLAUDE.md:289–290,304–306`, `.claude/skills/codex-e-agentes/SKILL.md:35–43`, `.claude/settings.json:62–70`
4. **Escolha do verificador durante a transição.** A skill define mão dupla pelo retorno falso de `mao_unica.py` e encaminha a final ao Codex. O item 2 exige opus final para a pétrea mesmo enquanto o juiz retorna falso. A divergência já afeta os dois caminhos deste diff, que deram mão dupla na chamada isolada ao juiz. A remissão de autoria deixa essa regra de verificação de pé. `CLAUDE.md:294–299,304–306`, `.claude/skills/cura-e-selos/SKILL.md:48–51`, `bin/mao_unica.py:199–237`, `diff.patch:1`

### O que a cópia confirma

- **`codex_pergunta.sh`** aplica o inventário no pré-check, na revalidação e no fim. O wrapper sai com `rc 2` nas duas primeiras recusas e `rc 3` na final. Para selos, lê o texto da cópia e o da base. O selo citado ainda cobra a guarda antiga. `bin/codex_pergunta.sh:189,347–357,736–743,1039–1046,1123–1146`, `bin/tests/test_wrapper2_lista_fechada.sh:65–98`
- **`disjuntor.py`** executa o `JUIZ-FECHADA` do wrapper. `RAIAS 3` e a parte instrumental do CODEX 2 descrevem a abertura atual: cópia `wt-*` e ao menos um caminho elegível em `ARQUIVOS:`. `CLAUDE.md` isolado é recusado pelo wrapper e fica fora da abertura do **subagente** opus. O relato anexado na p2 registra a sessão opus na cópia para esse caso. `CLAUDE.md:234–240,273–276`, `bin/disjuntor.py:3893–3900,3990–4013,4078–4099`, `bin/tests/test_agente_no_modelo.sh:171–175`, `x_verif_p2.md:17`
- **`mao_unica.py`** confirma o “em geral”: os dois caminhos da p3 deram mão dupla, enquanto `.claude/skills/dinheiro-e-exportacao/SKILL.md` deu mão única pelo termo `export`. Apagar caminho classificado como usado em produção também pode acionar mão única. `bin/mao_unica.py:22–30,190–237`
- **`commit_msg.sh`** delega ao disjuntor com a árvore do índice quando há `MERGE_HEAD`. O recibo é conferido por obra declarada antes da classificação de mão. `bin/commit_msg.sh:19–24,29–42`, `bin/disjuntor.py:2375–2390,2532–2558`

Além dos bloqueios acima, a comparação com a base fornecida não mostrou outra regra viva retirada sem corte. O veto absoluto à alteração da lista virou veto sem o rito, e o marco por volta de 04/12 cedeu ao marco de abertura da obra. Recalculei o `.ref` em memória: **860 entradas, correspondência exata**, com 12 retiradas e 23 acrescentadas em relação à base. O ajuste do selo do wrapper segue como entrega do 0945. O texto integral da lápide 78 fica no commit de docs informado. `diff.patch:1`, `x_cortes.txt:1–2`, `CLAUDE.md:285–306`, `bin/tests/test_claude_md_regras_preservadas.sh:116–129`, `bin/tests/claude_md_linhas.ref:860`, `app/docs/LAPIDES.md:922–950`

Instalação dos hooks, execução dos selos e da suíte, recibo emitido, pouso da lápide e efeito em produção: [nao verificado]. [nao verificado]

## 12/12 13:40 · sessao 4b52f17194b1 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: verde | proximo: construir o censo e o seco por item na vez da ORDEM VIVA | onde: aval_corrigido.md:13 [nao verificado]

**1. Os dois bloqueios de redação estão resolvidos.** Volumes Docker ficam só em inventário, conforme o veto vigente. As recusas ficam fora do rescaldo e da remoção desta fatia. Recusa por inventário segue o comando da própria `.recusa` sob `flock`. Em `LEASE_PERDIDA`, a worktree é preservada e seu conteúdo fica fora de uso. A prova por candidata será produzida pelo instrumento no seco e reconferida antes do `apply`. A sonda traz totais e a prova por candidata está `[nao verificado]`. (`r.md:1,3,7`, `aval_corrigido.md:5,11,13`, `bin/retencao_disco.py:32–37`, `bin/codex_pergunta.sh:1127–1138`)

**2. O corrigido preserva o escopo autorizado.** Mantém a remoção de cópias e branches vinculadas com rescaldo, a regra vigente de 48 h para os archives de `codex_ws` liberados pela remoção da worktree, e a ação sobre sessões e temporários com mais de sete dias após conferir os leitores. Os volumes ficam por vedação escrita. Os `.jsonl` ficam porque leitores comprovados dependem desse formato. A implementação de `vercota` e `veraval` está `[nao verificado]`. (`limpeza_3_disco_1212_1318.txt:1`, `aval_corrigido.md:5–11`, `bin/retencao_disco.py:19–37,207–237`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_limite_estado.py:99–106,140–148,198–204`)

**3. Nenhuma contradição nova com a lei viva foi encontrada.** O texto respeita a guarda nominal de `wt-vigia-tmux-132928`, o `PROIBIDO` global, a prioridade da ORDEM VIVA e o pouso separado do instrumento. Conserva os 168 h do build cache. A sonda informa 74% às 13:15. A passagem acima de 74% está `[nao verificado]`. Os limiares do vigia seguem em 75% para aviso e 85% para parada. (`aval_corrigido.md:3,5,11,13`, `app/docs/CORTES.md:389,648`, `app/docs/LEIS.md:131`, `app/docs/BACKLOG.md:8–9`, `bin/retencao_disco.py:32–42,71`, `limpeza_3_disco_1212_1318.txt:1`, `bin/disco_estado.py:44–45`)

**4. Dá para construir com o corrigido e a lei escrita.** (`aval_corrigido.md:3–13`, `CLAUDE.md:184–194`)

- **Decisão técnica do Code.** Vincular cópia, branch e sessão à obra, usar os juízes de fechamento, pouso e ORDEM VIVA e provar a janela inteira na via das 72 h. O rescaldo precisa cobrir a ponta da branch e todo o material local, inclusive arquivos novos e ignorados. O Code também confere os leitores, prova fim de uso e escolhe compressão ou remoção onde a prova permitir. Candidata inconclusiva fica. (`aval_corrigido.md:5–9`, `bin/hook_stop_fila1.py:157–176,242–285`, `bin/rc_sem_colher.py:431–477`, `bin/codex_pergunta.sh:314–329`, `bin/selo_espera_por_processo.sh:50–65`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`)
- **Decisão técnica do Code.** Publicar o plano seco por item, com tamanho e prova, e fazer a CLI e o chamador automático conferirem esse plano sob as travas. Hoje o seco do cache retorna zero itens e bytes, os volumes entram só em contagem e o `prune` seleciona por idade. A poda só pode seguir se o instrumento comprovar que todos os itens atingidos constam no plano reconferido. O primeiro efeito real exige hora e `df` antes/depois no RELATO. (`aval_corrigido.md:11–13`, `bin/retencao_disco.py:494–503,569–587,613–642`, `bin/relato.sh:41–50`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)
- **Lei escrita e Ronald.** A lei já decide os vetos e o rito das recusas. Ronald decide mudança de lei ou ato que exija `!`. O dossiê de entrada segue o rito da fila. Se o AVAL-CONFERIDO incidir, a abertura do construtor exige reconferência verde com recibo do wrapper ou dispensa literal. Incidência e recibo desta obra, identidade Git da cópia e efeito real em disco estão `[nao verificado]`. (`CLAUDE.md:180–217`, `app/docs/LEIS.md:138`, `.claude/skills/fila-e-dossie/SKILL.md:15–34`, `bin/disjuntor.py:3273–3292`, `bin/codex_pergunta.sh:1127–1138`)

## 12/12 13:38 · sessao c822cffff601 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | proximo: Code conferir a suíte e os REDs, depois opus verificar | onde: app/ponto/tests/test_ramo2_heranca_vao.py:515

A cura da p37 está gravada na cópia. Passaram 61 testes em memória no recorte P1, P14, P17, P18, P30, P36 e escopo da cauda. Na bateria de eventos, passaram 46 de 47. O caso restante exige `django.db.transaction`, indisponível nesta cópia. A suíte de 910 testes, a lavra com banco e o DIFF em sombra estão [nao verificado]. `app/ponto/tests/test_par_pelo_turno_p36.py:12` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:32` · `app/ponto/tests/test_juiz_unico_eventos.py:465`

### 1. `FolgaDia` na bateria de eventos

**Regra.** A L-085 atribui a madrugada à jornada de início. Sem célula, o vínculo do dia consulta a previsão com as folgas carregadas. A carga cobre o mês inteiro para preservar a informação de que existe foto de folgas naquele mês. `app/docs/LEIS.md:117` · `app/escala/models.py:1080` · `app/escala/alimentacao.py:83`

**Causa de teste.** O `setUp` instala em `sys.modules` um `escala.models` sem `FolgaDia`. O import tardio encontra esse módulo quando o histórico tem vínculo e precisa carregar folgas. Reproduzi o erro com a bateria isolada. A porta real importa a classe publicada pelo modelo. `app/ponto/tests/test_juiz_unico_eventos.py:145` · `app/ponto/tests/test_juiz_unico_eventos.py:154` · `app/ponto/turnos.py:3343` · `app/escala/alimentacao.py:93` · `app/escala/models.py:1593`

**Cura e leitores.** Completei o dublê de ORM com `FolgaDia`. O juiz continua usando a carga real de folgas sobre esse dublê. A mesma carga histórica atende a consulta singular, a carga em lote e o painel. `app/ponto/tests/test_juiz_unico_eventos.py:145` · `app/ponto/turnos.py:1959` · `app/ponto/turnos.py:3473` · `app/core/services/painel_op.py:285`

### 2. Vigência nos dublês de P1 e P14

**Regra.** Para declarar a previsão da véspera, o vínculo precisa cobrir o dia e responder que há trabalho. A L-085 atribui o par à jornada assim declarada. `app/docs/LEIS.md:117` · `app/escala/alimentacao.py:213` · `app/ponto/motor_calculo_v2.py:1003`

**Causa de teste e cura.** `vinculo_janela` fornecia o predicado de trabalho sem os campos de vigência exigidos pela porta. O dublê agora declara `data_inicio`, `data_fim` e `ativa`, com início configurável para os casos de borda. A fixture é lida pelo C9 de P1, pelo feriado e pela extra declarada de P14 e pelas três portas de P17. `app/ponto/tests/test_par_pelo_turno_p1.py:42` · `app/ponto/tests/test_par_pelo_turno_p1.py:312` · `app/ponto/tests/test_par_pelo_turno_p14.py:164` · `app/ponto/tests/test_par_pelo_turno_p14.py:201` · `app/ponto/tests/test_par_pelo_turno_p17.py:42`

### 3. Pausa de 60 minutos

**Regra.** L-031, L-032 e art. 71, com o aval do comboio, dão ao cadastro a pré-assinalação e reservam à flag a indenização do suprimido. A tabela usa um par de **720 min brutos**, intervalo devido de **60 min**, janela inteira dentro do par quando declarada e pausa batida de **45 min** quando presente. `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `x_comboio.txt:1` · `app/ponto/juiz_batida.py:152` · `app/ponto/motor_calculo_v2.py:2128`

| Cadastro | Pausa batida | Flag | Trabalhado | Desconto | Indenização | Janela publicada | [nao verificado]
|---|---|---|---:|---:|---:|---|
| Janela ou só duração | 45 min | Desligada | 675 | 45 | 0 | Pausa batida |
| Janela ou só duração | 45 min | Ligada | 675 | 45 | 15 | Pausa batida |
| Janela | Ausente | Desligada | 660 | 60 | 0 | Janela cadastrada, recortada ao par |
| Só duração | Ausente | Desligada | 660 | 60 | 0 | Vazia |
| Janela ou só duração | Ausente | Ligada | 720 | 0 | 60 | Vazia |

No Partido em dois blocos, os 45 min já estão entre os períodos. A soma trabalhada é 675, com zero de desconto adicional nos períodos. `app/ponto/motor_calculo_v2.py:3419` · `app/ponto/tests/test_par_pelo_turno_p36.py:93`

**Causa e cura.** A produção da p36 tratava a própria batida como permissão para indenizar. `_publicar_intervalo` agora lê a flag uma vez para decidir a indenização. P18 preserva os 30 min batidos e exige indenização de 0 ou 30 pela flag. P30 agora exige **660 trabalhados, 60 descontados, janela vazia e zero indenizado** no cadastro só por duração. A releitura, o oráculo e a lavra leem os valores publicados. `app/ponto/motor_calculo_v2.py:2135` · `app/ponto/tests/test_par_pelo_turno_p18.py:15` · `app/ponto/tests/test_par_pelo_turno_p30.py:37` · `app/ponto/calculador/periodo.py:746` · `app/ponto/calculador/alimentacao.py:631` · `app/ponto/services/dia_pago.py:217`

**O280.** Em D12F, declarei 60 min e liguei a flag para preservar a prova do art. 58 §1 e da L-093 com presença integral. A1 dá **680/40** de trabalhado/atraso. A4 dá **600/120** de trabalhado/antecipada. A6 e A7 dão **730/0** e **731/11** de trabalhado/HE, com 60 min na intra. No B-I27f, a flag desligada dá **1.440 − 60 = 1.380** e **1.440 − 30 − 60 = 1.350** trabalhados. A saída permanece ancorada no dia seguinte, com antecipada zero. Reproduzi essas contas em memória pelo motor e pela releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:1199` · `app/ponto/tests/test_o280_bateria_da_lei.py:4110` · `app/ponto/tests/test_o280_bateria_da_lei.py:5392` · `app/ponto/tests/test_o280_bateria_da_lei.py:5430` · `app/ponto/tests/test_o280_bateria_da_lei.py:5450`

### 4. P17 e C9 nas três portas

**Regra.** A L-020 preserva a célula sem bordas. O C9 confronta o vão com o teto do dia julgado. `None` na porta direta consulta o template. `{}` e mapa que só declara o dia seguinte deixam o dia julgado sem bordas. Com vínculo e dia previsto sem célula, as três portas recebem os marcos desse dia. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:116` · `app/ponto/turnos.py:1220` · `app/ponto/turnos.py:1580`

**Causa de teste e cura.** Atualizei os gabaritos de P17. O par mantém **540 min**. O C9 de **540 contra 480** aparece quando há bordas do próprio dia. Conferi mensal, motor e lista, incluindo o mapa das PKs. A lista de teto lê o carimbo do turno. `app/ponto/tests/test_par_pelo_turno_p17.py:26` · `app/ponto/tests/test_par_pelo_turno_p17.py:42` · `app/ponto/tests/test_par_pelo_turno_p17.py:79` · `app/ponto/services/teto_na_lista.py:53`

### 5. Retratação, mudança de dono, feriado e selo do Partido

- **Retratação e mudança de dono.** A leitura do evento usa os dias julgados e agenda a união das competências. Em `f4p_retratar_duas_copias`, o `ImportError` era absorvido antes do `on_commit`. Completar `FolgaDia` restaurou a prova de um agendamento e do primeiro carimbo. Em `r5b_mudanca_do_dono`, os marcos e a previsão ausentes do dublê também impediam julgar a véspera. O dublê completo fez voltar a prova das duas competências. `app/docs/LEIS.md:117` · `app/ponto/registro_batida.py:244` · `app/ponto/registro_batida.py:254` · `app/ponto/tests/test_juiz_unico_eventos.py:279` · `app/ponto/tests/test_juiz_unico_eventos.py:803` · `app/ponto/tests/test_juiz_unico_eventos.py:874`
- **Virada de vínculo.** Com dublês fiéis, apareceu a causa de produção. O mapa compartilhado fazia o pareamento de um vínculo usar a previsão gerada pelo vizinho. A cura entrega os marcos previstos sem célula somente ao segmento que os declarou. O DNA histórico segue compartilhado. O histórico singular, o lote e o julgamento anterior/posterior do evento leem esse pareamento. `app/ponto/turnos.py:2028` · `app/ponto/turnos.py:2070` · `app/ponto/turnos.py:3353` · `app/ponto/turnos.py:3378`
- **Feriado 6x1.** Pela L-032 e L-097, **600 − 60 = 540 min**, ou **9 h de HE100 de feriado**. A duração sem horário deixa a faixa noturna de **22:00–07:00** com **9 h de HE100 noturna** e **540 ÷ 52,5 = 10,29 h noturnas legais** pela L-035. A divergência era do gabarito de 10 h. Reproduzi os números pela partição e pela dobra em memória. O teste cobra o mensal e as duas lavras. `app/docs/LEIS.md:80` · `app/docs/LEIS.md:83` · `app/docs/LEIS.md:115` · `app/ponto/calculador/regras.py:410` · `app/ponto/services/fechamento.py:1214` · `app/ponto/tests/test_feriado_um_juiz_porta.py:363`
- **Selo do Partido.** Pela L-032 e L-085, a p36 levou ao publicador o par de pausa reconhecido pelo juiz, o vão sem gozo e o dia julgado, inclusive após a meia-noite. No C9, passou a aplicar o desconto devolvido pelo publicador. Revisei esse delta antes de regravar o hash de `MotorTurnoPartido` de `b13937c0…` para `d4fa6907…`. O hash de `MotorTurnoPartidoNoturno` conferiu com o anterior. Os consumidores são a releitura e a lavra do período publicado. `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3419` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:73` · `app/ponto/calculador/periodo.py:746` · `app/ponto/services/dia_pago.py:217`

### Mutantes aplicáveis na raiz da cópia

Os dois patches passaram em `git apply --check`. O primeiro reproduziu cinco falhas de asserção de eventos, incluindo perda da dupla reivindicação e de uma competência na exclusão. O segundo fez os quatro subcasos com flag desligada receberem **15** em vez de **0**. O corpo da p36 também reproduziu os quatro REDs de P18, com **30** em vez de **0**. `app/ponto/tests/test_juiz_unico_eventos.py:296` · `app/ponto/tests/test_juiz_unico_eventos.py:439` · `app/ponto/tests/test_par_pelo_turno_p36.py:93` · `app/ponto/tests/test_par_pelo_turno_p18.py:15`

**Previsão atravessa a vigência vizinha.** `app/ponto/turnos.py:2070`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2069,3 +2069,4 @@
             # O DNA histórico é compartilhado. A previsão sem célula pertence a este segmento.
-            _mpd_seg = marcos | previstos
+            _mpd_seg = marcos | {dia: bordas for *_, previsao in segmentos
+                                 for dia, bordas in previsao.items()}
         # o segmento recebe a mesma alimentacao do caminho de antes: papel meio-alimentado seria
```

**Batida passa a autorizar indenização.** `app/ponto/motor_calculo_v2.py:2157`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2155,5 +2155,5 @@
             if suprimido > TOLERANCIA_INTRA_MIN:
                 periodo.intra_suprimida = suprimido
-                if indenizavel is True:
+                if indenizavel is True or pausa_batida:
                     periodo.minutos_intrajornada_indenizada = suprimido
                     periodo.alertas.append(
```

O vermelho reservado é o do DSR. Pelo anexo p36, o teste cobra **2 h**, a implementação entrega **4 h**, e o previsto consumido uma vez por jornada daria **6 h**. Conferi que a asserção e o corpo de `Motor12x36.calcular_periodo` são idênticos aos da base. `app/ponto/tests/test_ramo2_heranca_vao.py:515` · `app/ponto/motor_calculo_v2.py:3274` · `app/docs/LEIS.md:117`

## 12/12 13:33 · sessao ab257555c985 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: medir o impacto na sombra e pedir ! próprio para a cura | onde: app/ponto/motor_calculo_v2.py:3275

### 1. O que muda com o cadastro real

Seja `D` o dia julgado da jornada, e `P(d)` o previsto líquido devolvido pelo cadastro para a data `d`. Se a entrada efetiva do primeiro par cai em `D` e a da cauda cai em `D+1`, a **main** consulta `P(D)` e `P(D+1)`. A **368259ae1** consulta `P(D)` nos dois pares. A mudança está na **linha 3275**, de `_jornada_do_dia(e)` para `_jornada_do_dia(dia_par)`. A linha 3279 também passa o dia julgado ao ajuste da pausa suprimida, mas ainda recebe `[periodo]` e desconta o limite em cada par. O cache evita consultar o cadastro duas vezes, mas devolve o previsto inteiro a cada chamada. [main motor_calculo_v2.py:1399](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:1399) · [main motor_calculo_v2.py:3146](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3146) · [app/ponto/motor_calculo_v2.py:1449](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:1449) · [app/ponto/motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275) · [app/escala/utils.py:2418](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/escala/utils.py:2418)

Para **dois pares de 240 min na base da HE**, sem ajuste de pausa, com `P(D)=120` e `P(D+1)=0` porque o cadastro declara folga, a conta é esta. O reflexo usa o recorte do anexo, com um dia trabalhado, um repouso e direito ao DSR. Os valores reais de `P`, a base após a janela e o pagamento em produção estão **[nao verificado]**. [app/escala/utils.py:2427](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/escala/utils.py:2427) · [main motor_calculo_v2.py:2929](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:2929) · [app/ponto/motor_calculo_v2.py:3058](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3058) · [app/docs/LEIS.md:115](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:115)

| Apuração | Previsto lido, 1º e 2º par | HE por par e total | Reflexo |
|---|---:|---:|---:|
| Main `6d4b3f393` | 120, 0 min | 120 + 0 = **120 min** | **2 h** |
| Árvore `368259ae1` | 120, 120 min | 120 + 120 = **240 min** | **4 h** |
| Lei viva, com a base integral do recorte | 120 min consumidos na jornada | 120 + 240 = **360 min** | **6 h** |

Na main, `P(D+1)=0` faz o ramo usar a própria duração como limite e gerar zero HE na cauda. Se a entrada efetiva da cauda já caía em `D` na main, ela já lia `P(D)`. Nas duas árvores, o DSR soma a HE já apurada e conta **um** dia trabalhado para os dois pares. Pela L-085 e pelo corte `V3-HE-ANCORA`, o previsto se cumpre nos primeiros 120 min trabalhados e o excesso segue a ordem cronológica. A L-097 decide quais minutos entram na base da HE. [main motor_calculo_v2.py:3146](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3146) · [app/ponto/motor_calculo_v2.py:3064](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3064) · [app/docs/LEIS.md:117](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:117) · [app/ponto/calculador/periodo.py:126](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/periodo.py:126) · [app/docs/RELATO-ARQUIVO.md:48142](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:48142)

As **2 h do teste da main** vinham de outro cenário, com o mock devolvendo `240/120`. O teste da cópia passou a exigir duas consultas a `D`, ambas com `120`, e ainda contém a asserção de `2 h`. A execução do teste está **[nao verificado]**. [main test_ramo2_heranca_vao.py:490](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/tests/test_ramo2_heranca_vao.py:490) · [app/ponto/tests/test_ramo2_heranca_vao.py:501](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/tests/test_ramo2_heranca_vao.py:501)

### 2. Já faz depois?

**No caminho que alimenta o mensal e a lavra `motor`, não.** O fechamento soma HE50 e HE100 dos períodos e copia o reflexo do motor. A autorização grava a decisão da janela e dispara o recálculo pelo mesmo caminho. A lavra agrupa as HE prontas por dia da jornada e grava o previsto da grade em campo próprio. Esse previsto diário gravado não volta para a conta da HE. [app/ponto/services/fechamento.py:1199](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:1199) · [app/ponto/services/fechamento.py:1359](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:1359) · [app/ponto/portas/he.py:249](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/portas/he.py:249) · [app/ponto/services/dia_pago.py:204](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/dia_pago.py:204) · [app/ponto/services/dia_pago.py:323](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/dia_pago.py:323)

**A lavra `oraculo` já calcula HE comum por dia.** Ela fornece uma base diária e um previsto a `regras.do_dia`, que subtrai esse limite uma vez. Grava na versão `oraculo` e recebe o reflexo do DSR que veio do mensal. [app/ponto/calculador/alimentacao.py:634](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/alimentacao.py:634) · [app/ponto/calculador/regras.py:877](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/regras.py:877) · [app/ponto/services/fechamento.py:1499](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:1499)

### 3. Predicado e sonda de leitura

Conte chaves distintas **`(colaborador_id, dia_da_jornada)`** com **exatamente dois pares fechados distintos por `(entrada, saída)`**, apurados pelo `Motor12x36` ou `Motor12x36ComEscala` em fatia de ciclo cadastrado `12x36`, e com **`_previsto_do_dia(dia_da_jornada) > 0`**. Conte os colaboradores distintos dessas chaves. A sonda também devolve `>= 2` e o subconjunto de exatamente dois pares comuns, sem C9, folga trabalhada ou dobra. São contagens de exposição. Um dia só tem diferença de HE se a conta por par e a conta diária divergirem depois da janela, da pausa e da tolerância. Total em produção **[nao verificado]**. [app/ponto/services/fechamento.py:414](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:414) · [app/ponto/motor_calculo_v2.py:2876](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:2876) · [app/ponto/motor_calculo_v2.py:3140](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3140) · [app/ponto/motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275)

Cole no shell Django da sombra da `368259ae1`, fora de uma transação aberta. A chamada usa o fechamento real em memória e observa o retorno das suas fatias. `_previsto_do_dia` usa o mesmo cache e o mesmo `minutos_previstos_do_dia` do motor. Usei 11/2026 como recorte inicial por ser a competência do ensaio do comboio. A sintaxe foi conferida. A execução contra o banco está **[nao verificado]**. [app/ponto/services/fechamento.py:638](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:638) · [app/ponto/services/fechamento.py:731](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:731) · [app/ponto/motor_calculo_v2.py:1454](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:1454) · [app/docs/PROMPTS.md:3638](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3638)

```python
import sys
from collections import defaultdict

from django.db import connection, transaction
from ponto.motor_calculo_v2 import Motor12x36, Motor12x36ComEscala, MotorBase
from ponto.services.fechamento import apurar_por_fatia, recalcular_fechamento_mes


def sondar(mes, ano, empresa_id=None):
    pares_por_dia = defaultdict(dict)
    codigo_mes = MotorBase.calcular_mes.__code__
    codigo_fatia = apurar_por_fatia.__code__

    def observar(frame, evento, resultado):
        if evento != "return" or frame.f_code is not codigo_mes or resultado is None:
            return
        if frame.f_back.f_code is not codigo_fatia:
            return
        motor = frame.f_locals["self"]
        escala = frame.f_locals["escala"]
        if type(motor) not in (Motor12x36, Motor12x36ComEscala):
            return
        if getattr(escala, "tipo_ciclo", None) != "12x36":
            return
        for p in resultado.periodos + resultado.periodos_ft:
            dia = resultado.dia_da_jornada.get(id(p))
            if dia is not None and p.saida is not None and not p.turno_aberto:
                pares_por_dia[resultado.colaborador_id, dia][p.entrada, p.saida] = (motor, p)

    pelo_menos_dois, exatamente_dois, dois_comuns = set(), set(), set()
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION READ ONLY")
        anterior = sys.getprofile()
        try:
            sys.setprofile(observar)
            recalcular_fechamento_mes(
                mes, ano, empresa_id=empresa_id, somente_leitura=True,
                lavrar_dias_pagos=False, calcular_devido=True, propagar_falha=True,
            )
        finally:
            sys.setprofile(anterior)
        for chave, pares in pares_por_dia.items():
            if len(pares) < 2:
                continue
            dia = chave[1]
            motores = {motor for motor, _ in pares.values()}
            previstos = {motor._previsto_do_dia(dia) for motor in motores}
            if any(p is None or p <= 0 for p in previstos):
                continue
            pelo_menos_dois.add(chave)
            if len(pares) == 2:
                exatamente_dois.add(chave)
                if all(not p.folga_trabalhada and p.c9 is None and
                       not m._feriado_dobra_no_dia(dia) for m, p in pares.values()):
                    dois_comuns.add(chave)
    return {
        nome: {"colabs": len({cid for cid, _ in dias}), "dias_colab": len(dias)}
        for nome, dias in [
            ("exatamente_2", exatamente_dois), ("pelo_menos_2", pelo_menos_dois),
            ("exatamente_2_comuns", dois_comuns),
        ]
    }


print(sondar(11, 2026))
```

### 4. Cabe na origem?

**Sim, na apuração de HE do motor.** Validação de cadastro corrige vínculo, dia de trabalho, marcos ou pausa quando esses dados estão errados. Com cadastro válido, o defeito é descontar o mesmo limite em dois pares fechados da mesma jornada. Um aviso expõe o caso. A cura usa o dia que o juiz já publicou, aplica o limite e a tolerância uma vez e atribui o excesso aos trechos em ordem cronológica. [app/escala/utils.py:2418](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/escala/utils.py:2418) · [app/ponto/motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275) · [app/docs/LEIS.md:59](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:59) · [app/docs/RELATO-ARQUIVO.md:48142](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:48142)

### 5. O aval cobre?

**A cura exige `!` próprio.** O `COMBOIO-PELA-REGRA-1012-2130` diz “`motor_calculo_v2.py` LIVRE dentro do escopo de cada obra, sem lista de linhas”. A PAR cobre pareamento, C9 e o tratamento da cauda na janela. Consumir o previsto uma vez muda a apuração da HE comum do 12x36. A liberação por escopo preserva a exigência de aval explícito para essa mudança no motor. [anexo fornecido `x_comboio.txt:1`] · [app/docs/PROMPTS.md:2852](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:2852) · [app/docs/PROMPTS.md:3667](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3667) · [CLAUDE.md:119](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/CLAUDE.md:119) · [CLAUDE.md:170](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/CLAUDE.md:170)

Se a PAR pousar sem a cura, **fica impedido dar por corrigida a HE e o reflexo no DSR dessa classe**. Se o DIFF da sombra mostrar movimento fora do escopo, o aval manda devolver a divergência ao chat antes do pouso. Se a divergência atingir a competência 11, fica pendente homologar os valores afetados do TXT. A trava automática por HE pendente tem predicado próprio, e seu disparo neste caso está **[nao verificado]**. [anexo fornecido `x_comboio.txt:1`] · [app/docs/PROMPTS.md:3102](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3102) · [app/docs/PROMPTS.md:3638](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3638) · [app/folha/porta_export.py:896](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/folha/porta_export.py:896)

## 12/12 13:32 · sessao 28667bf0ead0 · CODEX-ESTADO-VIGIA-CAI · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir a ordem da trava, os falsos sucessos e o selo antes do pouso | onde: bin/codex_estado.sh:62

### 1. Causa da queda e sequências que ainda falham

O diff corrige o mecanismo descrito no brief para chamadas seriais normais. Antes, uma escrita sem resposta final nova saía sem atualizar `ultimo_push`. A próxima chamada podia sair imediatamente de novo. Agora a saída sob a trava atualiza `ultima_execucao`, inclusive com hash igual. Isso reduz a frequência das partidas seguintes quando o carimbo é gravado e a espera funciona. A sequência de cinco execuções em seis segundos e a queda desde 29/10 são relatos do brief. A confirmação independente na VM e os limites efetivos ficam [nao verificado]. `x_brief.md:3`, `bin/codex_estado.sh:62–75`, `bin/hasner-codex-estado.path:9–11`, `bin/hasner-codex-estado.service:6–9`

- **Rajada e limite de partidas.** O systemd já iniciou o `oneshot` quando o script chega ao `sleep`. Uma partida logo após a anterior ainda é possível. O ganho vem de manter essa segunda chamada ocupada antes que outra partida seja necessária. Com carimbo ausente, ilegível ou perdido, relógio adiantado ou `sleep` interrompido, a proteção pode falhar. Se as tentativas consumirem a cota efetiva, a próxima ativação pode ser recusada e o vigia pode cair como no relato. A contagem e o `Result` de cada unit na VM ficam [nao verificado]. `bin/codex_estado.sh:12`, `bin/codex_estado.sh:59–69`, `bin/hasner-codex-estado.service:6–9`, `x_brief.md:3`
- **Trava ocupada.** Se o `relato.sh` mantiver o mesmo lock por mais de 600 s depois que o evento pedir a trava, o evento sai `1` antes de instalar o `EXIT`. A `.service` pode falhar e o carimbo fica antigo. Se a `.path` pedir outra ativação, aplica-se o limite efetivo. `bin/relato.sh:31`, `bin/codex_estado.sh:62–69`, `bin/hasner-codex-estado.path:9–11`
- **Gerador falha.** Erro de leitura ou linha não JSON completa faz o gerador retornar `3`. O evento converte a falha em `1`, conserva o remoto se falhar nessa etapa e grava `ultima_execucao` pelo `EXIT`. Uma entrada ruim persistente pode tornar a `.service` a falhar mesmo com o espaçamento funcionando. O erro, por si, é uma falha do serviço. A queda da `.path` por cota depende das próximas ativações. `bin/gerar_codex_estado.py:77–95`, `bin/gerar_codex_estado.py:169–177`, `bin/codex_estado.sh:67–79`

### 2. Quem lê, quem escreve e o que fica publicado [nao verificado]

| Arquivo, trava ou carimbo | Leitor e escritor na cópia |
|---|---|
| `ultima_execucao`, `ultimo_push` | Só o caminho de evento lê `ultima_execucao` e só o `EXIT` sob a trava o escreve. `ultimo_push` perdeu a leitura e a escrita do diff. Um arquivo antigo pode continuar no disco. `--gerar` sai antes dos dois. `bin/codex_estado.sh:54–69`, `bin/codex_estado.sh:86–89`, `x_diff.patch:18–22`, `x_diff.patch:37–42` |
| `relato.lock` | Evento e `relato.sh` abrem o arquivo no FD 9, e `flock` arbitra a posse. Compartilham o caminho padrão. O evento permite `CODEX_ESTADO_DIR` e o relato usa o caminho fixo sob `RAIZ`. `--gerar` chamado diretamente depende da trava do chamador. Caminhos efetivos na VM [nao verificado]. `bin/codex_estado.sh:13–19`, `bin/codex_estado.sh:54–67`, `bin/relato.sh:31`, `bin/relato.sh:167` |
| `dia.conf` e diretórios do dia | `apontar` cria os diretórios, lê e pode sobrescrever o drop-in antes da trava. O systemd consome os `PathModified` ao carregar a configuração. O selo lê o drop-in sintético. `bin/codex_estado.sh:41–51`, `bin/hasner-codex-estado.path:2–11`, `bin/tests/test_codex_estado_evento.sh:102–106` |
| `bruto.md`, `nomes.json`, `ultimo_bruto` | O gerador escreve o bruto e o evento lê seu hash. `relato_nomes.sh` fornece a lista, ou o evento usa `CODEX_NOMES`. O raspador lê a lista. O evento lê `ultimo_bruto` e o atualiza em dois ramos, índice sem mudança ou push bem-sucedido. A rede usa sua própria lista e sai antes desse estado. `bin/codex_estado.sh:24–38`, `bin/codex_estado.sh:72–88`, `bin/relato_nomes.sh:16–25`, `bin/raspar_publico.py:19–21`, `bin/relato.sh:34–36`, `bin/relato.sh:167` |
| `CODEX-ESTADO.md`, Git e `publicado em` | O gerador escreve a hora de renderização. O raspador escreve a versão temporária. A função comum lê o destino para comparar hashes, exclui esse carimbo e copia o resultado. O evento e o relato podem fazer commit e push para `origin`. `bin/gerar_codex_estado.py:138–140`, `bin/gerar_codex_estado.py:169–177`, `bin/raspar_publico.py:28–40`, `bin/codex_estado.sh:21–38`, `bin/codex_estado.sh:81–89`, `bin/relato.sh:247–262` |

- **Duas chamadas simultâneas.** Com a mesma trava, ambas podem ler o mesmo carimbo antigo e decidir a mesma espera **antes** de se serializarem. A segunda entra sem recalcular. Se a primeira publicou e o bruto continua igual, a segunda sai sem novo push. Se o bruto mudou de novo, pode haver outro push logo em seguida. As duas também podem tentar atualizar `dia.conf` fora da trava. `bin/codex_estado.sh:41–51`, `bin/codex_estado.sh:59–89`
- **Processo morto no meio.** Com `SIGKILL`, o `EXIT` fica por executar. Podem sobrar temporários e carimbo antigo. Se a morte ocorre durante `cp`, a cópia local pode ficar parcial. Entre commit e push, o commit pode ficar só local. Durante o push, o resultado remoto depende de até onde ele chegou. Depois de o remoto aceitar o push, a versão pode estar publicada com os carimbos ainda antigos. `bin/codex_estado.sh:24–38`, `bin/codex_estado.sh:66–89`
- **Evento durante a espera.** Se a resposta final completa estiver legível na primeira varredura, ela entra na rodada. Se chegar entre as duas varreduras, a segunda pode incluí-la no arquivo enquanto `ultimo_bruto` recebe o hash da primeira. Se o primeiro hash já bateu e o script saiu, ou se a resposta chegou depois da segunda leitura, ela fica para uma nova ativação ou para a rede do relato. O redisparo efetivo da `.path` nesse caso fica [nao verificado]. `bin/codex_estado.sh:24–26`, `bin/codex_estado.sh:62–88`, `bin/gerar_codex_estado.py:77–95`, `bin/relato.sh:159–167`, `bin/hasner-relato.timer:4–7`

### 3. O que o selo prova

O RED anexado registra `cura=0 base=1 mutante=1 vizinho=0`. A nova asserção mede pelo relógio da máquina o tempo total da segunda invocação, com limiar de 2.000 ms para `MIN_S=3`. Com a cura desfeita, CPU, I/O ou atraso de escalonamento podem gastar esses 2 s e dar verde. Sob carga, a cura também pode dar vermelho: se a segunda chamada só ler o relógio depois de expirar a espera e terminar antes dos 2.000 ms medidos, por exemplo após um salto do relógio, ou se a medição externa recuar. Os retornos das chamadas desse bloco são descartados, então duas falhas sem commit também podem satisfazer o teste quando a segunda demora. O bloco opcional de systemd dispara um `echo` numa unit transitória. A taxa de partidas das units desta obra fica [nao verificado]. `x_red.txt:1`, `bin/tests/test_codex_estado_evento.sh:54–57`, `bin/tests/test_codex_estado_evento.sh:93–118`, `bin/codex_estado.sh:62–69`

A prova que falta é controlar `date` e observar o argumento de `sleep`, cobrando também `rc=0` nas duas chamadas e zero commits novos. Rodei `bash -n` no script e nos dois selos e conferi a aritmética da espera em memória. A reexecução dos selos completos, a causa exata dos dois REDs e a comparação independente com `main` ficam [nao verificado]. `bin/codex_estado.sh:62–64`, `bin/tests/test_codex_estado_evento.sh:12`, `bin/tests/test_codex_estado_evento.sh:93–100`, `bin/tests/test_codex_estado.sh:90–96`, `x_red.txt:1`

### 4. `rc 0` sem publicar

- **`git add` falha com índice limpo.** O script segue, o `diff --cached` vê o índice sem mudança, o ramo grava `ultimo_bruto` e sai `0`. O remoto continua antigo e as próximas chamadas com o mesmo hash podem pular a publicação. `bin/codex_estado.sh:12`, `bin/codex_estado.sh:74–89`
- **Push falha e a próxima chamada mascara a pendência.** A primeira sai `1`, mas deixa o commit local. Com o mesmo conteúdo na próxima chamada, a função pode pular a cópia e o índice já coincide com o `HEAD` local. O evento grava `ultimo_bruto` e sai `0` sem repetir o push. `bin/codex_estado.sh:33–38`, `bin/codex_estado.sh:74–89`
- **Vigia e carimbo falham sem mudar o sucesso.** `apontar` descarta os erros de `daemon-reload` e `restart`. Se gravou `dia.conf`, a próxima chamada com o mesmo conteúdo pula ambos. A falha de escrita no `EXIT` preserva um `exit 0` já escolhido. E o status do `sleep` ou do cálculo de `H` fica sem tratamento. `bin/codex_estado.sh:12`, `bin/codex_estado.sh:21–22`, `bin/codex_estado.sh:45–51`, `bin/codex_estado.sh:62–75`, `bin/codex_estado.sh:82–89`

### 5. Classes de reprovação

- **Segundo juiz e segundo escritor.** Há uma fórmula de espera e um ponto de escrita de `ultima_execucao`. A decisão de que algo «publicado já era igual» consulta só o índice local. Evento e rede escrevem no destino pela mesma função, com exclusão mútua quando usam o mesmo lock. `dia.conf` fica fora dessa proteção. `bin/codex_estado.sh:33–51`, `bin/codex_estado.sh:62–88`, `bin/relato.sh:31`, `bin/relato.sh:167`
- **Relógio fora da borda e derivação paralela.** A decisão lê o relógio antes da trava e grava na saída. `apontar` calcula hoje e amanhã em duas leituras, que podem cair de lados diferentes da meia-noite. O hash bruto e o documento raspado vêm de duas execuções do gerador, com novas leituras das sessões e do relógio em cada uma. `bin/codex_estado.sh:24–26`, `bin/codex_estado.sh:41–49`, `bin/codex_estado.sh:62–79`, `bin/gerar_codex_estado.py:162–177`
- **Selo sem mordida e ordem de trava.** A prova anexada tem um RED observado, mas a asserção aceita atraso alheio à regra. A ordem atual serializa a publicação depois de decidir a espera com um carimbo potencialmente obsoleto. `x_red.txt:1`, `bin/tests/test_codex_estado_evento.sh:93–100`, `bin/codex_estado.sh:62–79`
- **Pouso antes do pré-requisito e campo com dois significados.** A pista pede tratar achados procedentes antes do opus final. A autoria do selo, a aprovação final e o pouso ficam [nao verificado]. `ultima_execucao` significa saída do evento depois de adquirir a trava, inclusive com erro. `ultimo_bruto` pode significar tanto «push confirmado» quanto «índice local limpo». `app/docs/PISTA.md:106–116`, `x_brief.md:8`, `bin/codex_estado.sh:62–75`, `bin/codex_estado.sh:82–89`

### 6. Primeiro efeito real depois do pouso [nao verificado]

1. **Conferir a versão viva antes de rearmar.** Na VM, usar `git -C /home/ronald/saas-hasner rev-parse HEAD` e `systemctl --user cat hasner-codex-estado.path hasner-codex-estado.service`. Conferir os bytes de `bin/codex_estado.sh` contra o commit aprovado, o `ExecStart` e o `dia.conf` efetivo para hoje e amanhã. O pouso do instrumento tem rito próprio. A revisão viva e os drop-ins efetivos ficam [nao verificado]. `app/docs/LEIS.md:131`, `bin/hasner-codex-estado.service:6–11`, `bin/hasner-codex-estado.path:2–11`, `bin/codex_estado.sh:41–51`
2. **Rearmar na sessão de usuário.** Em ordem, `systemctl --user daemon-reload`, `systemctl --user reset-failed hasner-codex-estado.service hasner-codex-estado.path` e `systemctl --user start hasner-codex-estado.path`. Se o drop-in precisar ser preparado, rodar `systemctl --user start hasner-codex-estado.service` uma vez e registrar esse disparo manual separadamente. Usar `systemctl --user show` para conferir `ActiveState`, `SubState`, `Result`, `ExecMainStatus` e os limites efetivos. O alvo para o vigia é `active (waiting)`, com o `oneshot` concluindo com sucesso. `bin/codex_estado.sh:41–51`, `bin/hasner-codex-estado.path:9–14`, `bin/hasner-codex-estado.service:6–11`, `bin/recursos.sh:198–212`
3. **Medir pelo evento e pelo remoto.** Depois do rearme, registrar as partidas durante uma rajada sem resposta final e verificar vigia ativo e zero novos commits do documento. Em seguida, registrar a hora de uma resposta final nova e a primeira confirmação no `origin`. Usar `git -C /home/ronald/hasner-relato log -1 --format='%H %cI %s' -- CODEX-ESTADO.md` para identificar o commit de evento e `git -C /home/ronald/hasner-relato ls-remote origin <ref-publicada>` para confirmar que chegou ao remoto. Registrar intervalo entre partidas, latência da resposta até a confirmação remota, SHA e presença da resposta raspada. O commit da rodada de cinco minutos tem outra origem. Todas as medidas reais ficam [nao verificado]. `bin/codex_estado.sh:62–89`, `bin/relato.sh:247–262`, `bin/hasner-relato.timer:4–7`

## 12/12 13:31 · sessao 3ab27b515aa0 · LIMPEZA-3-DISCO-1212-1318 · censo · origem=Code

RESUMO: bloqueia 4 | proximo: fechar o plano seco com prova de uso, de restauração, de leitores e de publicação no RELATO | onde: bin/retencao_disco.py:520

O aval das 13:18 substitui o das 09:35. A ordem agora é **já**, com lista e tamanho por item no RELATO antes do apply e `df` antes e depois. Os quatro bloqueios são a prova por cópia, a cobertura dos leitores de sessões, a identidade dos volumes Docker e a falta de uma trava que exija o seco publicado. Usei o censo anterior para o inventário de cópias, escritores e corridas. Esta leitura ficou restrita à cópia do código e aos anexos. `limpeza_3_disco_1212_1318.txt:1`, `censo_0935.md:1`, `bin/retencao_disco.py:535`, `bin/relato.sh:48`.

## 1. Contrato de elegibilidade de `wt-*`

A porta combina **pousada OU fechada OU (sem agente E sem job E último commit há mais de 72 h)** com os vetos e a guarda. Processo vivo, Codex vivo, job ativo ou vínculo com componente da ORDEM VIVA conservam a cópia. Se um ramo de elegibilidade se prova, ele basta para essa parte da decisão. Qualquer veto ou guarda indispensável que fique desconhecido conserva a cópia. `limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:4`.

| Condição | Função existente e resposta na falta de prova |
|---|---|
| **Pousada** | `rc_sem_colher.pousos(raiz_viva)` lê o último evento de pouso, repouso ou revert por obra no histórico do `HEAD` da viva. Falha Git levanta. ID ausente fica fora do mapa e o juiz só reconhece o primeiro ID do assunto. Sem prova atribuível àquela obra, esse ramo fica desconhecido. `rc_sem_colher.encerradas()` agrega o estado de `PROXIMO.md` ao pouso para o universo que recebe. `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:431`, `bin/rc_sem_colher.py:448`. |
| **Fechada** | `hook_stop_fila1._item_fechado(celulas)`, com a linha identificada por `rc_sem_colher._linhas_obras()`. Linha curta dá `False`. ID ausente, linha ambígua ou fonte ilegível deixam o ramo desconhecido. `_fim_no_proximo()` devolve `None` sem declaração reconhecida. `bin/hook_stop_fila1.py:157`, `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:701`. |
| **Sem agente** | `raias_estado._declaradas()` e `ler()` dão o vínculo declarado por basename. Pasta ausente vira mapa vazio e `.agente` ilegível é pulado. `disjuntor.agentes_sem_entrega()` dá IDs pendentes ou `None` para **um** transcript. `medir_b1()` vê cópias citadas e pode devolver `disparo=False` por falta de leitura. Silêncio ou cobertura incompleta deixam a condição desconhecida. `bin/raias_estado.py:51`, `bin/raias_estado.py:93`, `bin/raias_estado.py:125`, `bin/disjuntor.py:494`, `bin/disjuntor.py:541`. |
| **Sem job** | `rc_sem_colher.jobs_vivos()` cobre o `argv` local que cita `logs/<OBRA>`. `ps` com erro levanta, e `pwdx` pode perder o processo. `suite.sh::_rp_estima` consulta `estado` de pista e pista3, falha em host ou resposta ilegível e agrega fila e execução. `_rp_executa` registra host, ID e SHA da foto. É preciso cruzar local e remoto pelo pedido e pela cópia, incluindo foto suja com SHA diferente do HEAD. Fonte ou correlação faltando conserva. `bin/rc_sem_colher.py:465`, `bin/suite.sh:496`, `bin/suite.sh:631`, `bin/suite.sh:665`. |
| **Último commit há mais de 72 h** | `raias_estado.ler()` usa a consulta Git `_git()` e `%ct`, mas só calcula idade arredondada para `main..HEAD` quando há commit à frente. `idade_h=None`, erro ou saída vazia ficam desconhecidos. Reusar a consulta Git sobre o HEAD da própria cópia e comparar o timestamp em segundos com `72 × 3600`. Juiz existente que já responda a esse corte para toda cópia: [nao verificado]. `bin/raias_estado.py:42`, `bin/raias_estado.py:97`, `bin/raias_estado.py:117`, `limpeza_3_disco_1212_1318.txt:1`. |
| **Processo vivo** | `retencao_disco.argv_e_cwd_vivos()`, `alguem_dentro()` e `inodes_abertos()` cobrem argv, cwd e FDs visíveis. `_saida_tolerante()` descarta erro e pode devolver vazio ou saída parcial. `_prova_pid()` distingue PID ilegível, reciclado e morto para uma identidade conhecida. Ocorrência positiva veta. Varredura incompleta ou identidade inconclusiva conserva. `bin/retencao_disco.py:103`, `bin/retencao_disco.py:111`, `bin/retencao_disco.py:126`, `bin/retencao_disco.py:293`, `bin/hook_stop_fila1.py:715`. |
| **Codex vivo** | `retencao_disco.ler_chamadas()` dá `None` sem cobertura ou `abertos` por hash12 e PID. `rc_sem_colher._lease_viva()` sonda vaga por obra, mas dá `False` também com a meta-trava ocupada. Para a worktree, usar a lease do inode que `codex_admissao` realmente segura. Trilha desconhecida, meta ocupada, vínculo ambíguo ou lease inacessível conservam. `bin/retencao_disco.py:152`, `bin/rc_sem_colher.py:747`, `bin/codex_admissao.py:179`, `bin/codex_admissao.py:219`, `bin/codex_admissao.py:265`. |
| **ORDEM VIVA** | `hook_stop_fila1._linha_da_ordem_viva()` dá `ok`, `parado`, `ausente` ou `sem-marcador`. Reusar `rc_sem_colher.defeito_raias()`/`frescor_raias()` e `raias()` sobre o BACKLOG da viva. O veto inclui o ID da ordem e suas obras integrantes, mesmo fora da cabeça da raia. Na cópia, `ORDEM-VIVA-1012-1105` inclui PAR, INTERVALO e FOLHA. **Achado:** `raias()` corta por vírgula inclusive dentro das notas de INSTRUMENTO. Entrada ambígua, carimbo não conferido ou ponteiro sem `ok` conservam. Leitor canônico que já devolva todos os integrantes normalizados: [nao verificado]. `bin/hook_stop_fila1.py:247`, `bin/rc_sem_colher.py:679`, `bin/rc_sem_colher.py:828`, `bin/rc_sem_colher.py:862`, `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:1996`. |

**Reuso.** Importar os módulos irmãos pelo `bin/`, como já fazem `rc_sem_colher.py` e `disco_estado.py`, e passar a raiz viva explicitamente. Usar `disjuntor._obra_do_caminho()` no universo que ele cobre, com os vínculos explícitos de `.agente`, JSON de vaga e registros do censo anterior para os demais casos. `None` desse reconhecedor significa vínculo sem prova. Para pista, reaproveitar a consulta existente por uma entrada de leitura, sem carregar `suite.sh` como biblioteca com execução de topo. A retenção compõe os resultados e conserva o desconhecido. Onde a autoridade hoje mistura “livre” e “não consegui ler”, a resposta precisa vir da autoridade, sem duplicar o juiz. `bin/rc_sem_colher.py:149`, `bin/disco_estado.py:268`, `bin/disjuntor.py:3158`, `bin/disjuntor.py:3203`, `bin/raias_estado.py:125`, `bin/codex_pergunta.sh:1087`, `bin/suite.sh:161`, `bin/suite.sh:496`.

## 2. Contagem das cópias

| Resultado | Linhas e tamanho |
|---|---|
| **Elegíveis confirmadas** | **Pousada 0 / 0 GB. Fechada 0 / 0 GB. Sem agente, sem job e commit >72 h 0 / 0 GB.** A prova de ausência de uso falta para os três ramos. Exemplo com fecho e vínculo documentados na cópia: `wt-codex-expiracao-da-aberta-copia-antiga-214840`, que ainda fica pela guarda de uso. `copias.tsv:1`, `app/docs/RELATO.md:161`, `app/docs/BACKLOG.md:1226`, `limpeza_3_disco_1212_1318.txt:1`. |
| **Veto de caminho** | **15 / 1,237 GB** pela expressão global vigente: 10 `cron-nao-cabe-sombra`, 4 `intervalo-diff` e 1 `sombra-virada`. `copias.tsv:1`, `bin/retencao_disco.py:35`, `bin/retencao_disco.py:79`, `bin/retencao_disco.py:87`. |
| **Veto pela ORDEM VIVA na cópia do código** | **Pelo menos 49 / 4,130 GB** com nome no formato do wrapper e vínculo reconhecível no BACKLOG da cópia. PAR 20, INTERVALO 5, FOLHA 8, ATELA 8, CUSTO-TURNOS 2, SAÍDA-NOTURNA 2 e uma de cada em ACORDA, CADEIA, COMPETÊNCIA e CURA-DE-FASE. São **pelo menos 64 / 5,367 GB** com os vetos de caminho acima, sem sobreposição entre esses dois grupos. Outros nomes, vínculos explícitos e o ponteiro efetivo em prod às 13:15: [nao verificado]. `copias.tsv:1`, `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:1996`, `bin/disjuntor.py:3203`, `bin/codex_pergunta.sh:643`. |
| **Retidas por falta de prova** | **Todo o universo medido de 737 `wt-*` fica nesta rodada de evidência**, incluindo os vetos acima. A transcrição que consegui somar cobre 736 linhas. Nela, 565 têm idade informada `>72 h` e somam 45,077 GB, 145 têm `≤72 h` e somam 18,898 GB, e 26 trazem `-` e somam 1,589 GB. São subtotais conferidos, com `KB` interpretado como KiB. O fechamento exato da diferença de uma linha por faixa e tamanho fica [nao verificado]. `limpeza_3_disco_1212_1318.txt:1`, `copias.tsv:1`, `bin/retencao_disco.py:97`. |
| **Sem vínculo com obra** | Total real [nao verificado]. As **26 linhas sem registro Git** têm HEAD e idade de commit ausentes. Esse campo mede registro e o vínculo pode estar no nome, no `.agente`, na vaga ou em documentação. `copias.tsv:1`, `bin/disjuntor.py:3203`, `bin/raias_estado.py:125`, `bin/codex_pergunta.sh:1087`. |

A sonda permite aplicar o corte à **coluna** de idade e testar a expressão de caminho. Ela deixa sem prova, por linha, pouso ou fecho, agente, job local/remoto, processo, Codex, vínculo completo com a ordem e guardas de remoção. `no_main`, idade da pasta e contagens de modificados/novos servem à triagem e ao rescaldo. `copias.tsv:1`, `bin/rc_sem_colher.py:431`, `bin/retencao_disco.py:126`, `bin/codex_pergunta.sh:314`.

## 3. Guarda antes de remover

1. **Travar e identificar.** Abrir o diretório canônico, tomar `flock` exclusivo não bloqueante **no mesmo inode** da lease da worktree e manter o descritor até conferir o resultado final. Confirmar inode, Git comum, registro, HEAD, branch e vetos dentro da guarda. Conferir montagens e binds pelo host, namespaces relevantes e montagens declaradas em containers. `--one-file-system` sozinho deixa passar bind no mesmo dispositivo. A trava da worktree cobre o wrapper. Exclusão equivalente para pouso, suíte, pista e outros usuários do caminho: [nao verificado]. Falta de cobertura conserva. `bin/codex_admissao.py:93`, `bin/codex_admissao.py:179`, `bin/codex_admissao.py:219`, `bin/codex_pergunta.sh:654`, `bin/codex_pergunta.sh:1134`, `bin/suite.sh:887`, `bin/retencao_disco.py:319`, `censo_0935.md:1`.
2. **Guardar a foto inteira.** Criar `refs/rescaldo/<data>/<wt>` com criação exclusiva e verificar que resolve ao HEAD medido. Em `logs/rescaldo/`, guardar patch binário em duas camadas, **HEAD → índice** e **índice → disco**. Guardar o índice e suas dependências quando o patch não expressar estágios, flags ou estado especial. Inventariar e arquivar novos e ignorados relevantes com conteúdo, pathname, tipo, modo, symlinks e diretórios vazios pertinentes, sem seguir links ou mounts. Ignorado de valor desconhecido entra na guarda ou a cópia fica. Registrar branch, ponta, identidade da origem e checksums. Tratar material de operação Git em curso e pontas exclusivas fora do HEAD como guarda adicional ou veto. Manter o material bruto privado. `limpeza_3_disco_1212_1318.txt:1`, `bin/codex_pergunta.sh:306`, `bin/codex_pergunta.sh:314`, `bin/suite.sh:607`, `app/docs/RELATO-ARQUIVO.md:48582`, `bin/relato.sh:226`.
3. **Provar a volta e lidar com colisão.** Recriar em destino isolado a partir da ref, restaurar o índice e o disco, repor os extras e comparar HEAD, índice, estados Git, tipos, modos e hashes com o manifesto. Colisão de ref ou de arquivo só permite retomar se a identidade e a guarda anterior conferirem integralmente. Divergência, guarda parcial ou restauração falha conservam a cópia e os artefatos existentes. O precedente verificou ref e tar e registrou o caminho de volta. Prova desta obra: [nao verificado]. `app/docs/RELATO-ARQUIVO.md:48582`, `app/docs/RELATO-ARQUIVO.md:48584`, `bin/retencao_disco.py:312`, `bin/retencao_disco.py:459`.
4. **Respeitar `.recusa`.** Inventário recusado tem ordem própria de descarte sob lease livre e veta copiar ou commitar o conteúdo. A retenção fica fora desse descarte e conserva a cópia. `LEASE_PERDIDA` veda copiar, commitar **e remover**, mesmo se outra sondagem posterior parecer livre. Estado de recusa que não se consegue apurar conserva. `bin/codex_pergunta.sh:1127`, `bin/codex_pergunta.sh:1138`, `limpeza_3_disco_1212_1318.txt:1`.
5. **Baixar worktree, depois branch.** Após a guarda conferida e a releitura dos vetos, usar a baixa Git para registrada e conferir que sumiram o diretório e o registro. Para branch, guardar e verificar também a ponta que será apagada. Só apagar após a baixa completa, com a ponta ainda igual à guardada e a lista atual de **todas** as worktrees confirmando nenhum outro checkout. `main` fica sempre. Arquivo de root que impeça completar, permissão desconhecida ou mount conservam o alvo sem escalada automática. Se já houve baixa Git com resto em disco, registrar **parcial**, preservar a guarda e manter a branch. Há precedente desse resto em `.ruff_cache`. `limpeza_3_disco_1212_1318.txt:1`, `bin/codex_pergunta.sh:654`, `bin/codex_pergunta.sh:1138`, `bin/arvore_do_push.sh:69`, `app/docs/RELATO-ARQUIVO.md:48584`.

## 4. `codex_ws`

**Quantas liberam após a baixa: [nao verificado].** Os 32 G são ocupação agregada. A sonda não traz inventário `codex_ws/<sha>`, trilha `chamadas.log`, mtime, processos nem igualdade blob a blob. Um SHA que fique como HEAD de qualquer outra worktree continua preso. A regra atual também conserva diretório que contém worktree registrada, hash jamais visto ou usado há até 48 h, uso recente de **qualquer** obra ligada ao hash12, `ini` aberto com PID vivo, trilha sem cobertura, mtime recente, uso em argv/cwd/FD e divergência da árvore Git. Na ação ainda há a guarda de `.rm.<sha>`, releitura da trilha e conferência do conteúdo. O produtor relê a lista Git pós-baixa e aplica o mesmo critério vigente. `limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:152`, `bin/retencao_disco.py:196`, `bin/retencao_disco.py:207`, `bin/retencao_disco.py:240`, `bin/retencao_disco.py:263`, `bin/retencao_disco.py:301`.

## 5. Leitores de sessões

| Leitor | Janela, leitura de `.jsonl` com mais de 7 dias e efeito de `.gz` ou saída |
|---|---|
| `gerar_codex_estado.respostas()` e publicação por `codex_estado.sh`, inclusive via RELATO | Varre e abre todo `*.jsonl` recursivo. **Sim.** As 24 h só rotulam histórico e o corte de 20 respostas é posterior à leitura. As duas ações somem com finais, contagem de omitidas e, se faltarem recentes, a última resposta. Também retiram da leitura a validação JSON daquele arquivo. `bin/gerar_codex_estado.py:77`, `bin/gerar_codex_estado.py:132`, `bin/codex_estado.sh:24`, `bin/codex_estado.sh:70`, `bin/relato.sh:159`. |
| `codex_limite_estado.ler_semanal()` via ESTADO | Até os 40 `*.jsonl` mais recentes por mtime, sem corte temporal. **Pode.** As duas ações podem trocar ou apagar a última foto de `rate_limits`, `plan_type` e os limites exibidos. `bin/codex_limite_estado.py:99`, `bin/codex_limite_estado.py:222`, `bin/gerar_estado.py:277`. |
| `codex_limite_estado.leituras_semanais()` e `orcamento_do_dia()` via disjuntor | A primeira usa mtime e timestamp desde o corte dado. **Pode** se o corte for antigo. O chamador do orçamento usa a meia-noite local do dia, portanto **não** abre arquivo com mtime de mais de 7 dias nessa via. As duas ações retiram leituras do arquivo em janelas que o incluam. Sem leitura ou reset válido, o orçamento devolve `None`. `bin/codex_limite_estado.py:131`, `bin/codex_limite_estado.py:165`, `bin/disjuntor.py:4466`. |
| `codex_limite_estado.tokens_por_papel()` via disjuntor | Dia solicitado, corrente no disjuntor, pelo `thread_id` da chamada. **Pode**, pois seleciona nome e ID sem filtrar mtime. As duas ações retiram o total de tokens da sessão do papel correspondente. `bin/codex_limite_estado.py:185`, `bin/disjuntor.py:4458`. |
| `hasner-codex-estado.path` e `codex_estado.sh::apontar()` | Observam metadados da raiz e dos diretórios de hoje e amanhã. **Não abrem JSONL.** A mudança de arquivo em data antiga não é um gatilho recursivo garantido. A releitura seguinte do gerador segue a regra acima. `bin/hasner-codex-estado.path:2`, `bin/hasner-codex-estado.path:10`, `bin/codex_estado.sh:41`. |
| `vercota` | No gráfico, o Codex abre arquivos da janela de 12 h por padrão mais 4 h e o arredondamento para a meia hora. `H` é configurável. Sem pontos, vasculha os 8 mais recentes sem corte de idade. **Pode**, por solicitação longa ou pelo fallback. `.gz` ou saída pode retirar pontos, última foto e previsão de reset. `--tabela` termina antes do ramo Codex. O ramo Claude lê `~/.claude/projects` por janela e calibração, sem usar `/tmp/claude-1001`. `vercota.txt:9`, `vercota.txt:36`, `vercota.txt:42`, `vercota.txt:108`, `vercota.txt:130`, `vercota.txt:148`, `vercota.txt:344`. |
| `veraval` | Usa `~/.claude/projects/**/*.jsonl`, janela padrão 6 h configurável, mtime e timestamp. **Pode** abrir transcript dessa outra raiz com mais de 7 dias se `H` for ampliado. O teto de 60 min é por aval, após a leitura. Comprimir ou tirar um transcript daquela raiz perde avais e turnos. Os dois alvos desta obra ficam fora de seu glob. `veraval.txt:6`, `veraval.txt:18`, `veraval.txt:27`, `veraval.txt:43`. |
| `retencao_disco` e `disco_estado` | `medir_codex_sessions()` conta `.jsonl` com mtime >7 dias. `medir_tmp_code()` conta `*/*/tasks/*.output` >24 h. **Não abrem conteúdo JSONL.** `.gz` ou saída reduz as respectivas contagens. O `du` de `disco_estado` mede as árvores sem corte de idade e reflete o espaço restante. `bin/retencao_disco.py:330`, `bin/retencao_disco.py:343`, `bin/disco_estado.py:160`. |
| `selo_espera_por_processo.sh` | Lê scripts `*.sh` no scratchpad selecionado por `ESTEIRA_SCRATCH` ou pelo glob de sessões, **sem janela** e sem abrir `.jsonl`. Comprimir scripts ou retirar a pasta enfraquece o selo. Sem pasta ele ainda conta `bin/` e informa `scratch=nao_achado`. `bin/selo_espera_por_processo.sh:50`, `bin/selo_espera_por_processo.sh:58`, `bin/selo_espera_por_processo.sh:67`. |

**Decisão por classe.** Manter os `.jsonl` do Codex nesta versão. Os **10.125 arquivos e 9.393.526.300 bytes** antigos são universo medido, não economia autorizada. Compressão passa a ser opção quando descoberta e leitura de `.gz` preservarem as janelas, ordenação e saídas de todos os consumidores, inclusive `vercota`. Retomada de sessão pelo cliente externo: [nao verificado]. No tmp, manter scripts cobertos pelo selo e material citado ou único. `.output`, cache e temporário comprovadamente descartáveis podem sair após prova da sessão e do arquivo. Material antigo cuja leitura e restauração forem comprovadas pode ser comprimido com conferência de integridade. Para os itens concretos da sonda, essa classificação e a cobertura de consumidores fora da cópia são [nao verificado]. `tmp_sessoes.txt:1`, `bin/gerar_codex_estado.py:80`, `bin/codex_limite_estado.py:104`, `vercota.txt:132`, `bin/selo_espera_por_processo.sh:50`, `bin/retencao_disco.py:435`.

## 6. `/tmp/claude-1001`

A prova proposta exige uma sessão individual identificada sob a raiz canônica e uma varredura completa que encontre o **arquivo mais novo** com mtime estritamente superior a 168 h de idade. Conferir cada processo relevante por `cwd`, FD por caminho e inode, e argv resolvido no contexto do processo. Conferir aliases, montagens e identidade do PID. Repetir imediatamente antes da ação, com exclusão ou outra garantia contra novo uso durante a remoção. Erro de leitura, montagem, mtime futuro, arquivo novo, candidato vazio sem idade demonstrável ou processo encontrado conservam. Os helpers atuais dão sinais positivos, mas o modo tolerante perde erros. A exclusão comum com o produtor da sessão é [nao verificado]. `limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:103`, `bin/retencao_disco.py:111`, `bin/retencao_disco.py:126`, `bin/retencao_disco.py:293`, `bin/hook_stop_fila1.py:727`.

**Nunca sai pela regra de sessão:** raiz `/tmp/claude-1001`, agrupadores compartilhados como `s/` e `-home-ronald-saas-hasner/`, alvo vivo ou desconhecido, symlink, mount e caminho protegido ou fora da raiz. Scripts que o selo lê e material referenciado ficam enquanto o leitor depender do caminho. O anexo tem um agrupador e uma entrada com `-56363 h`, e entradas grandes com 0–27 h. As quatro entradas antigas no formato UUID sob o projeto somam 95.328 KiB e ainda precisam da prova de uso e conteúdo. Saí

[truncado em 20000 de 30563 caracteres]

## 12/12 13:30 · sessao 2cf4dc1d7bf7 · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: delimitar quem constrói e explicitar onde o APROVA-DIFF já é exigido | onde: CLAUDE.md:296-303

## 1. Cláusula contra os dois cortes

A p2 cura a entrega indevida dos selos exclusivos apontada na p1. Restam dois bloqueios de redação. **Autoria:** a frase “fora da petrea […] o Codex constroi” abrange `crons.py` e `models/`, que a própria cláusula mantém com o opus. A frase “o que ele recusa o opus constroi” também abrange recusas do inventário que o disjuntor não atribui ao opus. **Porta:** “a PORTA do item 2 e conduta” generaliza a transição. O recibo já é exigido para merges que tocam `bin/`, inclusive para este diff por causa do `.ref`. (`CLAUDE.md:293-303`, `CLAUDE.md:271-276`, `bin/codex_pergunta.sh:283-291`, `bin/disjuntor.py:3893-3900`, `bin/disjuntor.py:2447-2460`)

| Trecho | Comparação com os cortes |
|---|---|
| `CLAUDE.md:115,285-288` | Acrescenta contexto editorial e mantém a definição de 0045: JUIZ-FECHADA mais três tags. Os cortes mudam autoria e vigência. O juiz e as tags citados conferem. (`x_cortes.txt:1-2`, `bin/codex_pergunta.sh:285-303`) |
| `CLAUDE.md:289-293` | Equivale aos cortes quanto à autoria: dez itens e seus selos, `CLAUDE.md` e `.claude/` passam ao Codex para obras abertas depois de 0950. As exclusões ficam no rito antigo. O tratamento dos selos mistos explicita “os selos deles”. DIETA-CODEX e HOOK-STOP-9G ficam no rito antigo. `crons.py` e `models/` são uma explicitação do CODEX 2. (`x_cortes.txt:1-2`, `CLAUDE.md:271-276`) |
| `CLAUDE.md:294-295` | Equivale a 0945: todo diff que toca a pétrea exige mão única, opus final completo e `APROVA-DIFF` antes do merge. Alterar JUIZ-FECHADA ou PROIBIDOS exige esse rito. (`x_cortes.txt:1`) |
| `CLAUDE.md:296-299` | Mantém a vigência do instrumento após o pouso e acrescenta uma descrição da guarda atual. Falta enunciar o outro marco literalmente: a **reescrita do CLAUDE.md entra já**, sem esperar o comboio. O ajuste do selo segue como entrega de 0945, fora deste diff textual. (`x_cortes.txt:1-2`, `diff.patch:1`, `bin/tests/test_wrapper2_lista_fechada.sh:65-98`) |
| `CLAUDE.md:300-303` | Preserva a homologação por evidência em mão dupla e estende às duas skills a remissão de autoria. A generalização “o Codex constroi” conflita com as exceções do CODEX 2. “Opus final completo so em MAO UNICA” já vinha do texto anterior, mas continua em tensão com o recibo de `bin/` comum e com as exigências expressas para concorrência, schema e multi-tenant. (`diff.patch:1`, `CLAUDE.md:163-166,271-276`, `bin/disjuntor.py:2447-2459`) |

**Autoria para obras abertas depois de 0950, com a guarda nova em vigor.** Até o pouso da mudança, a cópia ainda recusa ao Codex a pétrea inteira. Obras abertas antes seguem o rito antigo. “Opus” na tabela indica a responsabilidade do rito. Para `CLAUDE.md` isolado, a guarda atual admite a atuação da sessão, enquanto o subagente construtor não abre por esse caminho. (`x_cortes.txt:1-2`, `CLAUDE.md:289-299`, `bin/disjuntor.py:3893-3900`, `bin/tests/test_agente_no_modelo.sh:171-175`, `app/docs/RELATO.md:7866`)

| Caminho ou grupo | Pela cláusula | Pelos cortes | Fonte |
|---|---|---|---|
| `bin/codex_pergunta.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/disjuntor.py` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/hook_stop_fila1.py` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/deploy.sh` | Opus | Opus, pela exclusão e pelo rito anterior | `CLAUDE.md:291`, `x_cortes.txt:1` |
| `bin/pista_certifica.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/mao_unica.py` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/raspar_publico.py` | Opus | Opus, pela exclusão e pelo rito anterior | `CLAUDE.md:291`, `x_cortes.txt:1` |
| `bin/commit_msg.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/hooks.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/pre-push.sh` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/codex_admissao.py` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `bin/codex_vagas.conf` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| Selos que nomeiam exclusivamente um ou ambos os excluídos | Opus | Opus, pois ficaram fora da entrega | `CLAUDE.md:291`, `x_cortes.txt:1` |
| Selos que nomeiam só itens entregues | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| Selos mistos | Codex | Codex, pela leitura de “os selos deles” | `CLAUDE.md:291-292`, `x_cortes.txt:1` |
| `CLAUDE.md` e `.claude/` | Codex | Codex | `CLAUDE.md:289-290`, `x_cortes.txt:1` |
| `.git*` | Opus | Opus, pela exclusão e pelo rito anterior | `CLAUDE.md:291`, `x_cortes.txt:1` |
| `app/config/crons.py` e pacote `models/` | Opus pela regra específica. A frase geral diz Codex. | Opus pelo CODEX 2, sem transferência nos cortes | `CLAUDE.md:271-276,293,300`, `x_cortes.txt:1-2` |

Executei `fechada()` sobre o texto dos selos da cópia, em memória. São **10 exclusivos dos excluídos, 45 exclusivos dos entregues e 4 mistos**. Os 10 coincidem com o laudo. Os mistos são `test_codex_pergunta.sh`, `test_codex_sonda.sh`, `test_orcamento_contexto.sh` e `test_wrapper2_lista_fechada.sh`. No wrapper de construção, a classificação considera também o texto da base. (`bin/codex_pergunta.sh:297-302,347-350`, `x_laudo_p1.md:5`, `bin/tests/test_codex_pergunta.sh:16`, `bin/tests/test_codex_sonda.sh:2`, `bin/tests/test_orcamento_contexto.sh:20`, `bin/tests/test_wrapper2_lista_fechada.sh:3-4`)

## 2. Pontos do laudo da p1

| Ponto | Estado na p2 |
|---|---|
| **1. Selos exclusivos** | **Curado.** A exclusão está expressa. Recalculei em memória o multiconjunto do selo e obtive correspondência exata com as **857** entradas do `.ref`. O diff fornecido troca 12 linhas de lei por 20 na p2. (`x_laudo_p1.md:5`, `CLAUDE.md:289-292`, `bin/tests/test_claude_md_regras_preservadas.sh:116-129`, `bin/tests/claude_md_linhas.ref:857`) |
| **2. Lápide 78** | **Fora deste diff; pendência confirmada.** A lápide guarda recortes da edição anterior. Faltam o texto integral substituído e a formulação de vigência por volta que o laudo pede. (`x_laudo_p1.md:8`, `app/docs/LAPIDES.md:922-950`, `CLAUDE.md:285,308-311`) |
| **3. Porta de merge** | **Aberto em parte.** A p2 passou a declarar a diferença entre conduta e instrumento. Falta dizer que `APROVA-DIFF` já é exigido por `bin/` e `migrations/`, mesmo quando o juiz dá mão dupla. (`x_laudo_p1.md:9`, `CLAUDE.md:296-299`, `bin/disjuntor.py:2378-2390,2460`) |
| **4. Mensagem de pouso** | **Fora deste diff.** O laudo relata integral sem `r.rc`, vizinhos com `rc 1` e autoria imprecisa. Mensagem e resultados da p2: [nao verificado]. (`x_laudo_p1.md:10`) | [nao verificado]
| **5. Lançador** | **Fora deste diff.** O laudo relata que o lançador aceitava `rc` com `so_base.txt` não vazio sem comparar os nomes. Correção do lançador: [nao verificado]. (`x_laudo_p1.md:11`) |
| **6. Digest** | **Fora deste diff.** O código confirma `HEAD` como padrão e aceita base explícita. `c060081f4` é a base indicada no laudo para isolar a p1. O digest real e o efeito de SELO-SO e DIETA: [nao verificado]. (`x_laudo_p1.md:2,12`, `bin/disjuntor.py:2471-2483,4813-4817`) |

Integral, suíte, selos executados e log do RED da p2: [nao verificado]. O recálculo do `.ref` e as chamadas isoladas aos juízes foram em memória. (`x_laudo_p1.md:14`, `bin/tests/test_claude_md_regras_preservadas.sh:122-138`)

## 3. O que a cópia confirma sobre a guarda

- **`codex_pergunta.sh`:** o mesmo inventário roda no pré-check, na revalidação e no fim da volta. Recusa no pré-check ou na revalidação sai com **rc 2**. Recusa pelo inventário final sai com **rc 3**. A referência a `#G:py_iso_fim, rc 3` confere para o fim. (`bin/codex_pergunta.sh:189,736-743,1039-1046,1123-1146`)
- **`disjuntor.py`:** executa o bloco JUIZ-FECHADA do wrapper. `agente_nega` ainda abre pela lista antiga e pelas tags de `models/`, `crons.py`, `.claude/` e `.git*`, com um caminho elegível no `ARQUIVOS:`. `p_claudemd` fica fora dessa abertura. Para selos, o hook lê o arquivo existente na raiz que consulta. O wrapper lê a cópia de trabalho e a base. (`bin/disjuntor.py:3893-3900,3990-4013,4078-4099`, `bin/codex_pergunta.sh:347-357`)
- **`mao_unica.py`:** executei o juiz sobre os dois caminhos da p2 e ele retornou **mão dupla**. A frase sobre “a petrea isolada” é ampla: o juiz ainda pode dar mão única por um termo no caminho, como `export` em `.claude/skills/dinheiro-e-exportacao/SKILL.md`, ou por exclusão de arquivo que ele classifica como usado em produção. (`bin/mao_unica.py:22-30,190-237`)
- **`commit_msg.sh`:** no commit de merge, chama a aprovação do diff guardado **antes** da classificação de mão. Um merge só de `CLAUDE.md`, `.claude/` ou `.git*` dispensa recibo quando nenhum caminho aciona `GUARDADO_RE`. O diff fornecido contém `bin/tests/claude_md_linhas.ref`, então já exige recibo para a árvore que for ao merge. Instalação dos hooks, pouso e comportamento em produção: [nao verificado]. (`bin/commit_msg.sh:29-42`, `bin/disjuntor.py:2375-2390,2460-2483,2532-2558`, `diff.patch:1`)

## 4. Leitores e dependências

- **Texto de trabalho.** `RAIAS 3` ainda descreve a abertura antiga. O CODEX 2 e as duas skills recebem uma substituição expressa **de autoria**. Permanecem a descrição da guarda atual e a instrução da skill que limita a escrita a `app/` e `bin/`. A futura escrita em `CLAUDE.md` e `.claude/` depende também dessa fronteira de execução. (`CLAUDE.md:234-241,271-276,301-303`, `.claude/skills/codex-e-agentes/SKILL.md:23-43`, `.claude/skills/cura-e-selos/SKILL.md:49-51`, `bin/codex_pergunta.sh:1068-1079`)
- **Selos.** `test_agente_no_modelo.sh` extrai RAIAS 3 e CODEX 2 e cobra a forma antiga. `test_wrapper2_lista_fechada.sh` ainda cobra a recusa dos itens que serão entregues e a abertura do opus. Ambos continuam alinhados à guarda desta cópia. O selo de preservação cobra nomes, existência da lápide e hashes de linhas. A correspondência do `.ref` comprova o texto, enquanto a fidelidade ao corte depende da comparação literal. (`bin/tests/test_agente_no_modelo.sh:330-349,366-381`, `bin/tests/test_wrapper2_lista_fechada.sh:65-98`, `bin/tests/test_claude_md_regras_preservadas.sh:66-76,116-129`)
- **Hooks e publicação.** `PreToolUse` chama o disjuntor, que consulta o wrapper. O hook de mensagem delega ao disjuntor no merge e ao selo da LEI-AKITA, que lê `CLAUDE.md`. O agente final escreve o recibo, e o `relato.sh` leva o `CLAUDE.md` para publicação pela raspagem. A redação nova já pode chegar a leitores do documento enquanto a guarda da cópia ainda aplica a distribuição antiga. (`.claude/settings.json:62-70`, `bin/disjuntor.py:3990-4013,4273-4275`, `bin/commit_msg.sh:33-44`, `bin/tests/test_lei_akita.sh:30-47`, `.claude/agents/verificador.md:7-12`, `bin/relato.sh:213-215,241-246`)

## 5. Regra viva retirada

O diff fornecido não demonstra supressão de outra regra viva sem corte. O veto absoluto à mudança da lista vira veto **sem o rito**, por 0945. A vigência por volta desde 04/12 cede, para a transferência de autoria, ao critério de **obra aberta depois** de 0950, com rito antigo para as anteriores. A omissão concreta é de **registro histórico na lápide**. O problema vivo é a contradição de autoria remanescente em `CLAUDE.md:299-300`. (`diff.patch:1`, `x_cortes.txt:1-2`, `CLAUDE.md:289-303,308-311`, `app/docs/LAPIDES.md:922-950`)

## 6. Classe CODEX item 6 da rejeição da p1

**[nao verificado] para o bloqueio 1.** A p1 registra `CLASSE-REPROVACAO: ACHADO` e cita “Selos exclusivos dos dois excluidos seguem fechados”. O trecho mostra que a ressalva aparece numa conferência citada pelo opus. Para atribuir **(b)**, faltam a resposta Codex e o descarte da triagem. Para **(a)** ou **(e)**, falta a pergunta. O opus viu o problema na p1, portanto o laudo também não sustenta **(d)**. **(c)** cabe à verificação da execução de RED e suíte, não ao erro de escopo textual que reprovou a p1. (`x_laudo_p1.md:1-5,14`, `.claude/skills/cura-e-selos/SKILL.md:52-60`, `.claude/agents/verificador.md:19-22`)

## 12/12 13:30 · sessao 749ce00d08e0 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: excluir recusas do rescaldo da fatia e preparar o dry-run por item | onde: bin/codex_pergunta.sh:1138

**1. Dos dois bloqueios anteriores, um foi resolvido no texto.** O item 4 limita os volumes Docker a inventário. A poda fica restrita ao build cache no recorte vigente de 168 h. O outro bloqueio continua no `apply`: o corrigido exige prova de elegibilidade, ausência de uso e rescaldo recuperável por candidata, além do dry-run no RELATO. O anexo traz totais, e a prova por candidata fica `[nao verificado]`. O censo e o seco podem seguir. (x_conferencia_v1.md:3, aval_corrigido.md:3,5,11,13, limpeza_3_disco_1212_1318.txt:1, bin/retencao_disco.py:32–37,67–71)

**2. Escopo do original.** A leitura conforme à lei mantém os recortes de 72 h e sete dias, as guardas de atividade e ORDEM VIVA e a regra existente de `codex_ws`. A retirada da remoção de volumes tem fundamento escrito. Nos itens 2 e 3, vale explicitar o resultado devido quando a prova fecha: remover o archive elegível pela regra vigente e comprimir ou remover o item de sessão ou temporário depois da conferência dos leitores. “Reavaliar” e “considerar”, isoladamente, deixam essas ações implícitas. A sonda informa 74% às 13:15. A passagem acima de 74% segue `[nao verificado]`. (limpeza_3_disco_1212_1318.txt:1, aval_corrigido.md:3,5,7,9,11, bin/retencao_disco.py:35–37,207–237,302–325)

**3. Há um bloqueio de redação no item 1.** A ordem geral de copiar para `/tmp` e resguardar todo o material conflita com o rito da `.recusa` por inventário, que proíbe copiar ou commitar material da worktree e reserva o descarte ao comando da própria `.recusa` sob `flock`. `LEASE_PERDIDA` manda preservar a worktree e veda copiar ou usar o conteúdo. A lei escrita resolve: excluir esses casos do rescaldo automático da fatia e deixar a recusa de inventário no rito próprio. A guarda nominal de `wt-vigia-tmux-132928`, o pouso separado e a retomada das interrompidas seguem pelos cortes vigentes. O `PROIBIDO` vale para todos os produtores. (aval_corrigido.md:5,11, .claude/skills/paradas-e-avais/SKILL.md:47–51, .claude/skills/codex-e-agentes/SKILL.md:41–55, bin/codex_pergunta.sh:1127–1138, app/docs/CORTES.md:389,648, app/docs/LEIS.md:131,140,147, bin/retencao_disco.py:35–42)

**4. Dá para construir o censo e o seco com o aval e a lei escrita. Para liberar o `apply`, falta fechar o seguinte.** (aval_corrigido.md:3,5–13, CLAUDE.md:184–217)

- **Decisão técnica, Code.** Vincular cada cópia, branch e sessão à obra quando houver prova. Usar os juízes existentes para fechamento, pouso e ORDEM VIVA. Para a via das 72 h, provar a janela inteira sem agente, job local ou de pista e commit. A idade de `main..HEAD` e a falta de declaração da raia cobrem só parte disso. Conferir sob as travas cabíveis se a ponta da branch e o material local, inclusive novos e ignorados, são recuperáveis. Candidata inconclusiva fica. (aval_corrigido.md:5, bin/hook_stop_fila1.py:157–176,242–285, bin/rc_sem_colher.py:431–484,679–688, bin/raias_estado.py:89–135, bin/suite.sh:496–513,659–679, bin/codex_pergunta.sh:314–329)
- **Decisão técnica, Code.** Conferir leitores e provar fim de uso antes de agir sobre sessões e temporários. Renomear `.jsonl` para `.gz` já tira o arquivo de dois leitores conhecidos, e há um selo que lê scripts de scratchpad. A implementação de `vercota` e `veraval` fica `[nao verificado]`. Fechar também o inventário Docker por item e fazer o `apply`, inclusive o automático, exigir a prova registrada no RELATO. Hoje o seco do cache devolve zero itens e bytes, os volumes entram só em contagem e `relato.sh` já chama `--aplicar --carimbo --quieto`. (aval_corrigido.md:9–13, bin/gerar_codex_estado.py:77–104, bin/codex_limite_estado.py:99–104,131–144,185–203, bin/selo_espera_por_processo.sh:50–65, bin/retencao_disco.py:494–503,569–587, bin/relato.sh:41–50)
- **Lei escrita e Ronald.** A lei já decide os vetos e o rito de recusa. Cabe ao Code decidir o encaixe técnico, respeitando a fila e as dependências. Ronald só precisa decidir se houver mudança de lei, como abrir exceção para volumes soltos, ou ato que exija `!`. Se incidir o AVAL-CONFERIDO, a abertura do construtor exige reconferência verde com recibo do wrapper ou dispensa literal. A incidência e o recibo desta obra ficam `[nao verificado]`. (CLAUDE.md:180–217, app/docs/LEIS.md:138, .claude/skills/paradas-e-avais/SKILL.md:40–46, bin/retencao_disco.py:35–37, bin/disjuntor.py:3273–3287)

As referências aos anexos usam a numeração do texto colado. A identidade Git da cópia com o hash informado e o efeito real em disco ficam `[nao verificado]`.

## 12/12 13:22 · sessao 4634f6e22fd8 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: registrar dry-run por item e preservar volumes Docker | onde: bin/retencao_disco.py:35

O item 1 das 13:18 resolve a autorização de descarte permanente de `wt-*` que faltava às 09:35. Restam dois bloqueios para o `apply` do texto integral: a lei vigente veda apagar volumes Docker, e o anexo não demonstra elegibilidade, ausência de uso e rescaldo recuperável por candidata. O censo pode seguir. (`limpeza_3_disco_1212_1318.txt:1`, `r.md:1`, `CLAUDE.md:184–202`, `bin/retencao_disco.py:32–42,207–237,554–587`)

## 1. O que já roda e o que o ESTADO conta

- **A retenção** remove archives elegíveis de `codex_ws`, comprime logs de suíte elegíveis com mais de 14 dias e, se houver tempo na passada, poda build cache Docker com `until=168h`. A lista de worktrees registradas protege archives. `wt-*`, worktrees e branches estão fora das ações de remoção atuais. O `relato.sh` já chama a retenção com `--aplicar --carimbo --quieto`. (`bin/retencao_disco.py:67–71,196–237,391–413,535–547,569–587,628–642`, `bin/relato.sh:41–50`)
- **Só medidos:** saídas `tasks/*.output` do Code com mais de 24 h, sessões Codex `.jsonl` com mais de sete dias, bytes de `.esteira` e quantidade de volumes `dangling`. O modo seco do cache Docker registra `seco-prune` com zero itens e zero bytes. A lista com tamanho por item pedida no aval ainda falta para Docker. (`bin/retencao_disco.py:330–355,494–503,539–541,569–587`)
- **O ESTADO de disco** lê a fotografia gravada pelo RELATO. Ela agrupa ocupação de diretórios pelo prefixo `wt-`, compara os dispositivos de `/` e do Postgres e publica os totais da última passada, sem caminhos. O Docker entra com tamanho agregado por categoria. Os órfãos entram só em quantidade. **O ESTADO de raias** conta `SEM AGENTE` quando há commit à frente de `main` e falta declaração. Sujas com zero commits à frente e sem declaração aparecem à parte. A idade publicada é `>6 h` desde o último commit em `main..HEAD`. Esses leitores não produzem o censo de 737 pastas, 722 worktrees, 552 branches ou o recorte de 72 h. (`bin/disco_estado.py:107–144,236–264,284–335`, `bin/gerar_estado.py:216–230,321–322`, `bin/raias_estado.py:39,73–135,157–160`)
- **A sonda das 13:15 declara** 737 `wt-*`, 722 worktrees, 552 branches, `codex_ws` 32 G, `~/.codex` 20 G, `/tmp/claude-1001` 16 G, logs 8,6 G, 44 volumes soltos com 2,3 G, 3,1 G de cache recuperável e disco a 74% no mesmo dispositivo do Postgres. São valores do anexo. O total elegível, o ganho líquido, a confirmação do dispositivo e uma leitura estritamente acima de 74% ficam `[nao verificado]`. O vigia arredonda o `df` para cima e usa 75% para AVISO e 85% para `PAREI: ! DISCO`. (`limpeza_3_disco_1212_1318.txt:1`, `bin/disco_estado.py:44–45,63–68,82–102,258–264`)

## 2. Lei vigente e efeito do aval

| Ponto | O que vale |
|---|---|
| **Worktree comum e branch** | O item 1 dá o corte para as candidatas que ele descreve. Os rescaldos anteriores registram censos e um lote de 64 descartes com refs e tars. A rotina manda copiar para `/tmp` antes de remover, e o corte nominal mantém `wt-vigia-tmux-132928` intocada. O novo aval convive com essas guardas. Ref de `HEAD` e patch precisam ser conferidos contra a ponta da branch e todo o material local, incluindo arquivos novos ou ignorados que o patch não represente. (`limpeza_3_disco_1212_1318.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:47–51`, `app/docs/BACKLOG.md:3317–3319`, `app/docs/CORTES.md:648`, `bin/codex_pergunta.sh:314–329`, `bin/suite.sh:607–633`) |
| **Recusa e lease** | Na recusa de inventário, o Code segue a `.recusa`: `flock -n <wt> git -C <vivo> worktree remove --force <wt>`, sem copiar nem commitar material da worktree. É a trava do diretório que o titular passa ao executor. Em `rc 3 LEASE_PERDIDA`, preserva a worktree e deixa o conteúdo sem uso. O corte do item 1 não substitui nenhum desses ritos. (`.claude/skills/codex-e-agentes/SKILL.md:41–55`, `bin/codex_admissao.py:265–268,289–296`, `bin/codex_pergunta.sh:1122–1138`) |
| **`codex_ws`** | O item 2 confirma a regra existente. Cair uma worktree retira um veto, se já não houver outra com o mesmo `HEAD` ou dentro do archive. Ainda valem as 48 h de uso do hash, das obras associadas e do `mtime`, a cobertura da trilha, o hash conhecido e as guardas de PID e processo. Para o archive normal, o `apply` confere os blobs, renomeia para `.rm.<sha>`, relê a trilha e checa `/proc`. O resto `.rm.<sha>` tem ramo próprio e exige que o conteúdo restante pertença ao mesmo commit. O seco atual só lista candidatos. Para as cópias atingidas por este aval, o veto de ORDEM VIVA precisa ser conferido à parte da janela de uso. (`bin/retencao_disco.py:140–237,240–325,554–563`) |
| **Guarda global e Docker** | O `PROIBIDO` protege reversão, DIFF, HOMOLOGA, prova, dump, sombra, media, symlinks, caminhos fora da raiz do produtor, banco e `app/media`. A exceção do archive se limita ao material reproduzível pelo Git. A regra diz **“Volume docker nunca”**. O item 4 pede uma exceção, mas o texto substitui o aval das 09:35 e identifica como corte o descarte do item 1. Pela lei de escopo, volumes ficam em inventário. O build cache já tem ação própria. O `apply` compartilha `logs/disco/disco.lock` com a gravação da fotografia, sob `flock -n -E 75`. (`CLAUDE.md:31,195–217`, `bin/retencao_disco.py:6–42,569–587,613–642`, `bin/disco_estado.py:461–474`) |
| **Sessões e temporários** | O item 3 pede ação condicionada à conferência dos leitores. `gerar_codex_estado.respostas()` e `codex_limite_estado.ler_semanal()`, `leituras_semanais()` e `tokens_por_papel()` selecionam `.jsonl`. Gzip simples e remoção tiram o arquivo desses leitores. Há também um selo que lê scripts dos scratchpads. O produtor atual declara faltar prova de fim de sessão ou agente do Code. `vercota` é citado no BACKLOG. A implementação de `vercota` e `veraval` fica `[nao verificado]`. O registro anterior `VIGIA-LISTA-ESPACO` usa outro recorte, `>24 h` sem dono vivo, e menciona hardlinks. Nesta fatia valem `/tmp/claude-1001`, `>7 dias` e a regra de archive do item 2. (`bin/retencao_disco.py:19–23,330–355`, `bin/gerar_codex_estado.py:77–104,132–159`, `bin/codex_limite_estado.py:99–124,131–213`, `bin/selo_espera_por_processo.sh:50–65`, `app/docs/BACKLOG.md:2428,2517`) |

## 3. Juízes e lacunas

| Condição | Juiz disponível e limite |
|---|---|
| **Obra pousada ou fechada** | `hook_stop_fila1._item_fechado()` julga a linha de OBRAS. `rc_sem_colher.pousos()` lê `POUSO`/`RE-POUSO` e reversões no Git. `encerradas()` combina esse fato com `_fim_no_proximo()` e considera trabalho posterior. Todos precisam de vínculo com a obra. A declaração da raia, `_obra_do_caminho()` e `_tree_da_obra()` dão vínculos parciais. Falta atribuição confiável para toda cópia. (`bin/hook_stop_fila1.py:60–67,157–176`, `bin/rc_sem_colher.py:413–457`, `bin/raias_estado.py:89–130`, `bin/disjuntor.py:1500–1542,3203–3226`) |
| **Agente e 72 h** | `raias_estado._declaradas()` e `ler()` respondem pela declaração. `disjuntor.agentes_sem_entrega()` reconhece agentes de fundo sem notificação de fim no transcript de uma sessão. Falta um veredito por cópia sobre agente real e ausência contínua de agente, job e commit por mais de 72 h. A idade de `main..HEAD` cobre só o recorte do ESTADO. (`bin/raia_agente.sh:2–15,40–59,70–77`, `bin/raias_estado.py:89–135`, `bin/disjuntor.py:494–510`) |
| **Job de pista** | `rc_sem_colher.jobs_vivos()` identifica processo local ligado a `logs/<OBRA>`. `suite.sh::_rp_estima` lê fila e execução no host, e `_rp_executa` publica host, job e SHA. O SHA pode ser a foto da cópia suja ou um `HEAD` compartilhado. Falta prova de ausência de job nas pistas por cópia. (`bin/rc_sem_colher.py:109–114,465–484`, `bin/suite.sh:496–513,607–637,659–679`) |
| **Codex vivo** | Para construtor, vale o `flock` do kernel no diretório. `_lease_viva()` consulta a vaga por obra, mas também devolve `False` quando a meta-trava está ocupada. Para archive, `ler_chamadas()`, `pid_vivo()`, `argv_e_cwd_vivos()` e `alguem_dentro()` cobrem a trilha e os processos locais legíveis. Falta prova equivalente para toda sessão antiga. (`bin/codex_admissao.py:265–268,289–296`, `bin/rc_sem_colher.py:735–763`, `bin/retencao_disco.py:103–135,152–181,293–318`, `bin/codex_limite_estado.py:92–96`) |
| **ORDEM VIVA** | `_linha_da_ordem_viva()` e `_item_da_ordem_viva()` julgam o topo pelo marcador. `rc_sem_colher.raias()` lê os IDs das raias e `defeito_raias()` confere o bloco. Aplicar o veto a uma cópia ou sessão ainda exige provar o vínculo com o ID. (`.claude/skills/fila-e-dossie/SKILL.md:25–29`, `app/docs/BACKLOG.md:8–9`, `bin/hook_stop_fila1.py:242–285`, `bin/rc_sem_colher.py:679–688,828–872`) |

## 4. Perguntas que só Ronald pode responder

**Zero perguntas em aberto pelo critério pedido.** O corte do item 1 responde pelo descarte permanente das candidatas. Para volumes, a regra escrita já dá a resposta aplicável: preservar. Só haveria decisão exclusiva do Ronald para **mudar** essa regra e autorizar a subclasse de volumes soltos. Falta de prova por item vai para o censo. (`limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:32–37`, `CLAUDE.md:184–217`)

A L-117 rege o corte literal. L-105/L-107 e `RAIA-VERDE-POUSA` regem o pouso. L-119 protege a retomada das interrompidas. L-126 e a skill do Codex regem a construção em cópia e a lease. A rotina pré-aprovada rege a cópia antes da remoção. `VIGIA-CONGELA` protege uma worktree nominal, e o BACKLOG registra a retenção e os lotes de rescaldo. Nenhuma dessas regras abre exceção de volume. A prioridade é respondida pelo topo do BACKLOG, e o encaixe por dependência é decisão técnica. (`app/docs/LEIS.md:131,133,138,140,147`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `.claude/skills/paradas-e-avais/SKILL.md:40–51`, `app/docs/CORTES.md:389,648`, `app/docs/BACKLOG.md:8–9,1996,2300,3317–3319`)

## 5. ENTRADA-DE-OBRA

- **Já faz?** Em parte. A origem já mede disco, remove archives elegíveis e poda cache de build. O delta é julgar e resguardar worktrees e branches, conferir leitores para a ação sobre sessões e temporários e registrar a prova por item antes do primeiro `apply` da fatia. (`bin/retencao_disco.py:520–587`, `bin/relato.sh:41–50`)
- **Quanto afeta?** A unidade desta fatia de infraestrutura é itens elegíveis, bytes líquidos recuperados e `df` antes/depois. Os totais da sonda são ocupação declarada. Elegibilidade e efeito líquido ficam `[nao verificado]`. (`CLAUDE.md:224–229`, `bin/retencao_disco.py:506–517,554–587`)
- **Cabe na origem?** Sim, como complemento do VIGIA-DISCO em `bin/retencao_disco.py`, com o ESTADO lendo a fotografia e o RELATO publicando o primeiro efeito real. A fila escrita prioriza PAR+INTERVALO e FOLHA-ONLINE até o pouso e destina a primeira vaga liberada à CADEIA-DO-CONTRATO-20. O censo pode começar já. O pouso do instrumento é próprio. (`CLAUDE.md:11–15`, `app/docs/BACKLOG.md:1996,2300`, `app/docs/LEIS.md:131`, `bin/gerar_estado.py:321–322`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)

## Aval corrigido

> **LIMPEZA-3-DISCO-1212-1318.** Substitui integralmente o aval das 09:35. Complemento do VIGIA-DISCO em `bin/retencao_disco.py`, por produtor. A sonda das 13:15 informa 74%. A passagem acima de 74% fica `[nao verificado]`. Começar o censo e o seco já, respeitar a prioridade da ORDEM VIVA e pousar o instrumento em separado. (`limpeza_3_disco_1212_1318.txt:1`, `app/docs/BACKLOG.md:8–9,1996,2300`, `app/docs/LEIS.md:131`, `bin/disco_estado.py:44–45,63–68`)
>
> **1.** Corte para retirar `wt-*`, worktrees e suas branches vinculadas quando a obra estiver comprovadamente pousada ou fechada, ou quando estiverem comprovadas mais de 72 h sem agente, job e commit. Antes da remoção, copiar para `/tmp`, guardar o `HEAD` em `refs/rescaldo/<data>/<wt>` e o patch em `logs/rescaldo/`, e provar que a ponta da branch e todo o material local são recuperáveis. Respeitar o `flock` da worktree, a `.recusa`, `LEASE_PERDIDA` e a guarda nominal de `wt-vigia-tmux-132928`. Preservar cópia com uso vivo, vínculo com ORDEM VIVA ou prova inconclusiva. (`limpeza_3_disco_1212_1318.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:47–51`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `app/docs/CORTES.md:648`, `bin/codex_pergunta.sh:314–329,1122–1138`)
>
> **2.** Reavaliar pela regra de 48 h os archives de `codex_ws` que perderem a proteção de uma worktree removida. Aplicar todas as guardas do produtor e conferir o veto de ORDEM VIVA. (`bin/retencao_disco.py:152–237,263–325`, `bin/hook_stop_fila1.py:242–285`)
>
> **3.** Em `~/.codex/sessions` e `/tmp/claude-1001`, considerar compressão ou remoção só acima de sete dias, depois de conferir `gerar_codex_estado`, `codex_limite_estado`, `vercota`, `veraval` e os leitores do item. Preservar o que estiver em uso, protegido, vinculado à ORDEM VIVA ou sem prova suficiente de que a ação preserva as leituras. (`limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:19–37,330–355`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_limite_estado.py:99–124,131–213`, `bin/selo_espera_por_processo.sh:50–65`)
>
> **4.** Listar build cache e volumes soltos com tamanho por item. Aplicar a poda do build cache no recorte vigente de 168 h. Volumes ficam só em inventário, inclusive os de produção, `sombra_db` e `juliani_db_test`. Respeitar o `PROIBIDO` da retenção. (`bin/retencao_disco.py:32–42,67–71,494–503,569–587`, `bin/sombra_db.sh:45–46`, `bin/db_teste.sh:21–24`)
>
> **Pronto.** Registrar a lista e o tamanho por item do dry-run no RELATO antes do primeiro `apply` da fatia, inclusive pelo chamador automático. Aplicar sob as travas cabíveis e publicar o primeiro efeito real com hora e `df` antes/depois. A fila segue. PAREI só em lei ou `!`. (`bin/relato.sh:41–50`, `bin/retencao_disco.py:520–587,613–642`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `CLAUDE.md:184–194,222–223`)

## 12/12 13:21 · sessao e2ca375202f4 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda RED-CERTO no ORM e a suíte, depois opus verifica | onde: app/ponto/tests/test_folha_online_defasagem.py:191

A c86 restaura `publicacao=frota is not None or em_unidade`. A lavra comum grava `False` e continua emitindo o evento no mesmo `atomic` da célula. A consulta de publicações da mesma foto exige `True`. Uma lavra comum esgotada continua no filtro de mortos pelo estado da baixa e pelo teto de tentativas. Registros já gravados com `True` continuam sendo lidos como publicações. A presença desses registros em produção é **[nao verificado]**. [app/ponto/portas/celula.py:1321](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/portas/celula.py:1321) · [app/chamados/reconciliador.py:88](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:88) · [app/chamados/reconciliador.py:1596](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1596)

### Testes do item 1 [nao verificado]

| Teste | O que afirmava na c84 | O que afirma na c86 | [nao verificado]
|---|---|---|
| `test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo` | O evento da lavra após o recompute trazia `True`. | Traz `False`, identifica a foto gravada e a passagem do consumidor fecha o chamado. [app/chamados/tests/test_c20_juiz3_outbox.py:286](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_c20_juiz3_outbox.py:286) |
| `test_d1_regenerar_futura_apaga_ata_e_carimbo_com_trilha` | O evento da limpeza do julgamento futuro trazia `True`. | Traz `False`, com a mesma verificação da limpeza, da trilha e da identidade da foto. [app/ponto/tests/test_cadastro_futuro_c5.py:150](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_cadastro_futuro_c5.py:150) |
| `test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre` | As duas emissões sobre células relidas pediam `True`. | Ambas pedem `False`. O mensal continua sendo escrito para as duas competências. [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:277](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:277) |
| `test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk` | A emissão isolada pedia `True`. | Pede `False` sobre a célula relida e agenda o mensal pelo ID, sem ler a FK. [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:298](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:298) |
| `test_RED_publicacao_esgotada_mantem_a_mesma_foto_pendente_com_diagnostico` | A origem comum esgotada mantinha o chamado aberto e debitava o próximo evento com `origem=<pk> esgotada`. | Migrou para `test_RED_lavra_comum_esgotada_aparece_no_alarme_sem_reter_a_mesma_foto`. O novo evento da mesma foto baixa sem débito, o chamado resolve, o erro original permanece, `filtro_evento_morto()` encontra a origem e `reconciliar_chamados --alarme` sai com código 2. [app/ponto/tests/test_folha_online_defasagem.py:191](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:191) |

A retenção de frota segue coberta pelo caso em que A fica pendente com diagnóstico causal enquanto B entrega sem débito. O caso em memória de publicação esgotada também passou. [app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571) · [app/ponto/tests/test_folha_online_defasagem_c27_fila.py:199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:199) [nao verificado]

### Caminhos dos casos do anexo

O `x_falhas_c84.txt` lista **16 métodos distintos além da catraca**, com duas ordens no mesmo teste de folga. A correspondência exata com o recorte de 14 é **[nao verificado]**, então o mapa cobre os 16. O caminho comum é `_publicacoes_da_foto` excluir a lavra comum com `False`. Fora da unidade, `_origens_admitidas` aceita o conjunto vazio. Os resultados no ORM e as asserções exatas que falharam em F1/F2 são **[nao verificado]**. [app/chamados/reconciliador.py:72](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:72) [nao verificado]

| Caso do anexo | Caminho esperado |
|---|---|
| C6 da folga sem adesão | O julgamento mantém o estoque. A chamada explícita de `reconciliar_chamados_colab` passa pelo E2, que carimba a pergunta `celula_absolveu` e preserva o chamado-pai do caso. [app/ponto/tests/test_x1_folga_sem_adesao.py:378](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_x1_folga_sem_adesao.py:378) |
| F1 em `CoreJanelaDesligadaTest`, `CoreJanelaLigadaTest`, `UiJanelaDesligadaTest` e `UiJanelaLigadaTest` | Os quatro POSTs no dia de trabalho chegam à porta da batida. O `post_save` já lê o julgamento fresco no reconciliador e a publicação comum deixa de barrar E2 e o fecho por CSF quando esses ramos são alcançados. A bateria confere as respostas, o admin e a apuração com a janela de cada classe. [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:715](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:715) · [app/ponto/signals.py:233](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/signals.py:233) · [app/chamados/reconciliador.py:2243](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2243) |
| F2 nas mesmas quatro classes | O mesmo fluxo síncrono recebe a foto do dia de folga. A admissão deixa E2 e CSF aplicarem suas guardas; a bateria compara as saídas de folga com a janela de cada classe. [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:725](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:725) · [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:782](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:782) · [app/chamados/reconciliador.py:2199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2199) |
| `a_celula_que_ABSOLVE_assina_com_o_PROPRIO_nome` | O orquestrador chama E2 antes da via de órfãs. E2 materializa a pergunta com assinatura `celula_absolveu`. [app/chamados/tests/test_o261_lavra_le_a_lampada.py:172](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_lavra_le_a_lampada.py:172) · [app/chamados/reconciliador.py:2199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2199) |
| `a_IRMA_com_o_turno_VENCIDO_retrata_como_sempre` | O retratador de chamados lê o turno vencido, admite a foto comum e conta uma retratação. [app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:87](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:87) · [app/chamados/reconciliador.py:1292](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1292) |
| `celula_TRABALHOU_do_admin_retrata_o_chamado` | O retratador admite a lavra administrativa `trabalhou` e resolve o chamado com base na célula, com a premissa do núcleo ainda viva na fixture. [app/chamados/tests/test_selo_celula_absolve_o_chamado.py:72](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_selo_celula_absolve_o_chamado.py:72) |
| `com_o_turno_VENCIDO_o_carimbo_segue_como_sempre` | A chamada direta do E2 aceita a foto do fato encerrado e grava um `celula_absolveu`. [app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:70](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:70) · [app/chamados/reconciliador.py:845](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:845) |
| Folga com pergunta do novo, nas ordens `(1, 2)` e `(2, 1)` | Cartório grava e chama E2 antes dos fechos adiados. O carimbo e o fechamento da disputa habilitam o gate do C8. O novo sobrevive e o dedup fecha o velho nas duas ordens. [app/ponto/tests/test_fechar3_troca_escala_gate.py:233](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_fechar3_troca_escala_gate.py:233) · [app/ponto/services/cartorio.py:1054](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/services/cartorio.py:1054) · [app/ponto/services/cartorio.py:2068](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/services/cartorio.py:2068) |
| `o_chamado_diz_por_que_caiu` | A retratação admitida grava a nota `CELULA SOBERANA` com `trabalhou` e a data. [app/chamados/tests/test_selo_celula_absolve_o_chamado.py:83](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_selo_celula_absolve_o_chamado.py:83) · [app/chamados/reconciliador.py:1301](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1301) |
| Resposta T2 já validada | A batida aprovada em T3 dá passagem ao E2 síncrono, que carimba antes da validação. A passagem da ausência conserva a resposta, a via e o autor. [app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:272](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:272) |

A catraca é da c85. Conferida em memória, acusa `?eventos_pendentes` na c84 e retorna zero na c86, onde `eventos_pendentes(travar=True)` ancora a trava em `EventoCelula`. [app/chamados/tests/test_e1_v7_catracas.py:387](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_e1_v7_catracas.py:387) · [app/chamados/reconciliador.py:1586](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1586)

### RED e mutantes

**72 testes passaram sem banco.** Três asserções restauradas falharam na base e com M1 porque receberam `True` em vez de `False`. Em memória, M1 também reteve o novo evento, M2 retirou a origem do contador e M3 manteve a contagem impressa com saída 0. Os três blocos passaram em `git apply --check` na raiz. A execução Django/ORM dos REDs e da suíte é **[nao verificado]**. [app/ponto/tests/test_cadastro_futuro_c5.py:162](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_cadastro_futuro_c5.py:162) · [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:295](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:295) · [app/ponto/tests/test_folha_online_defasagem.py:209](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:209) [nao verificado]

**M1** restaura o veto da lavra comum. O RED deve falhar na baixa do novo evento, com `origem=<pk> esgotada`. [app/ponto/tests/test_folha_online_defasagem.py:210](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:210)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1338,7 +1338,7 @@
             em_unidade = frota is None and unidade_da_lavra(cel.colaborador_id, using) is not None
             # Um save parcial pode deixar na instância campos de uma foto anterior.
             gravada = type(cel).objects.using(using).get(pk=cel.pk)
-            origem = emitir_evento_celula(gravada, publicacao=frota is not None or em_unidade)
+            origem = emitir_evento_celula(gravada, publicacao=True)
         if entrega_mensal:
             if frota is not None:
                 frota.dias.add(cel.data)
```

**M2** restringe os mortos a publicações `True`. O RED deve encontrar `[]` quando espera o PK da origem comum. [app/ponto/tests/test_folha_online_defasagem.py:218](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:218)

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1596,7 +1596,8 @@
 def filtro_evento_morto():
     """Evento sem baixa que esgotou as tentativas do outbox."""
     from django.db.models import Q
-    return Q(processado_em__isnull=True, tentativas__gte=MAX_TENTATIVAS_EVENTO)
+    return Q(processado_em__isnull=True, tentativas__gte=MAX_TENTATIVAS_EVENTO,
+             pedido_recalculo__politica_lavra__publicacao=True)
 
 
 def eventos_mortos():
```

**M3** retira os mortos da soma do alarme. O RED deve falhar porque o comando deixa de lançar `SystemExit(2)` quando a origem esgotada é o único resíduo. [app/ponto/tests/test_folha_online_defasagem.py:222](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:222)

```diff
--- a/app/chamados/management/commands/reconciliar_chamados.py
+++ b/app/chamados/management/commands/reconciliar_chamados.py
@@ -139,7 +139,7 @@
                           f'{orfas}')
         self.stdout.write(f'juiz da premissa falhou: {erros} chamado(s) (esperado 0)')
 
-        soma = len(mortos) + perg + rej + abs_sem_ev + ev_mortos + erros + len(provas_pendentes)
+        soma = len(mortos) + perg + rej + abs_sem_ev + erros + len(provas_pendentes)
         if soma and opts['alarme']:
             self.stderr.write(
                 f'ALARME reconciliar_chamados: {soma} residuo(s) que nenhum evento alcancou (premissa morta '
```

Labels para o Code, a partir de `app/`. O primeiro é o RED dos três mutantes; os demais cobrem as expectativas da lavra comum e a retenção da frota.

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_folha_online_defasagem.FolhaOnlineDefasagemTest.test_RED_lavra_comum_esgotada_aparece_no_alarme_sem_reter_a_mesma_foto \
  chamados.tests.test_c20_juiz3_outbox.ConsumidorJulgaAPremissa.test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo \
  ponto.tests.test_cadastro_futuro_c5.C5Test.test_d1_regenerar_futura_apaga_ata_e_carimbo_com_trilha \
  ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre \
  ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk \
  ponto.tests.test_folha_online_defasagem_c27_fila.TestConsumidorC27.test_RED_origem_esgotada_da_mesma_foto_impede_baixa_sem_efeito \
  ponto.tests.test_folha_online_defasagem_c27_fila.RetryPorLavraORMTest.test_RED_origem_esgotada_de_a_deixa_b_entregar_sem_debito
```

## 12/12 13:21 · sessao 958de0be0ae8 · - · - · origem=Ronald (tmux)

- A retenção remove archives elegíveis de `codex_ws`, comprime logs de suíte elegíveis e poda build cache acima de sete dias no `apply`, se houver tempo. Worktrees, branches e volumes ficam fora dos produtores de remoção. O `dry-run` atual lista candidatos de arquivo com bytes ocupados, mas só registra `seco-prune` para Docker. A contagem de volumes usa `dangling=true` e registra zero no campo de bytes. (`bin/retencao_disco.py:494–503`, `bin/retencao_disco.py:535–587`)
- O ESTADO lê a fotografia do disco. Ela agrupa `wt-*` pelo nome da pasta e agrega os tamanhos por categoria. O censo de raias calcula `SEM AGENTE` pela ausência de declaração entre raias com commits à frente de `main` e conta separadamente idade superior a 6 h do commit mais recente desse intervalo. Os totais de 737 cópias, 722 worktrees e 552 branches são dados declarados no anexo, com confirmação independente `[nao verificado]`. A leitura declarada é 74%, enquanto a justificativa diz que passou de 74%. O arredondamento é para cima e o vigia mantém 75% para AVISO e 85% para `PAREI`. (`bin/disco_estado.py:44–45`, `bin/disco_estado.py:63–68`, `bin/disco_estado.py:92–124`, `bin/disco_estado.py:160–187`, `bin/raias_estado.py:39`, `bin/raias_estado.py:73–135`, `bin/gerar_estado.py:216–230`, `bin/gerar_estado.py:321–322`)
- Em `~/.codex/sessions`, `gerar_codex_estado.respostas()` lê somente `.jsonl`. `montar()` conserva histórico entre as 20 respostas exibidas e rotula as de mais de 24 h. `codex_limite_estado.ler_semanal()` lê os 40 JSONL mais recentes sem piso de idade e os leitores de orçamento e tokens também filtram `.jsonl`. Comprimir ou apagar a fonte pode sumir com dados desses leitores. O vínculo de sessão Codex com obra só existe para chamadas do wrapper com `fim` e `thread_id`. `vercota` aparece em `app/docs/BACKLOG.md:2517`. Implementação e dependências de `vercota` e `veraval` `[nao verificado]`. (`bin/gerar_codex_estado.py:43–45`, `bin/gerar_codex_estado.py:77–104`, `bin/gerar_codex_estado.py:132–159`, `bin/codex_limite_estado.py:92–124`, `bin/codex_limite_estado.py:131–213`)
- Em `/tmp/claude-<uid>`, a retenção mede apenas saídas de tarefa com `mtime` superior a 24 h. O código registra que falta evento de término da sessão ou agente, e o selo de espera também lê arquivos `.sh` dos scratchpads. O BACKLOG tem autorização anterior para >24 h sem dono vivo, mas o recorte desta obra é >7 dias e depende de prova de encerramento e dos leitores. (`bin/retencao_disco.py:19–23`, `bin/retencao_disco.py:330–355`, `bin/retencao_disco.py:539–541`, `bin/selo_espera_por_processo.sh:50–65`, `.claude/settings.json:2–73`, `app/docs/BACKLOG.md:2428`)
- A regra anterior prescreve literalmente `Volume docker nunca`. O rito trata aval de chat sobre escopo como hipótese, salvo `corte Ronald` ou `!`. A indicação de corte no pedido cobre o item 1, e a substituição nominal cobre 09:35. Portanto volumes seguem só medidos. Uma pergunta de lei não cabe aqui porque o escrito já responde. Sombra e teste ainda têm volumes persistentes identificados no código, inclusive se os containers estiverem ausentes. (`CLAUDE.md:184–202`, `bin/retencao_disco.py:32–37`, `bin/retencao_disco.py:494–503`, `app/docs/PROMPTS.md:3051`, `bin/sombra_db.sh:40–46`, `bin/sombra_db.sh:86–94`, `bin/db_teste.sh:21–24`)
- A saída da worktree só permite recandidatar o archive. O plano avalia os sinais da trilha de 48 h, e a igualdade ao Git se prova na ação. A atividade de obra calculada pela trilha e o veto de ORDEM VIVA do novo aval são verificações distintas. O `apply` automático usa `--quieto`, descarta a saída e já guarda `df` antes/depois para `/` na trilha. A lista detalhada e a publicação do primeiro efeito desta alteração ainda exigem o rito pedido. (`bin/retencao_disco.py:152–237`, `bin/retencao_disco.py:301–325`, `bin/retencao_disco.py:506–527`, `bin/retencao_disco.py:584–587`, `bin/relato.sh:41–50`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)

_12748 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
