# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 08:27** · publicado em **04/12/2026 08:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 08:27 · sessao bbe57f20d063 · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o contrato na inteira | onde: app/folha/tests/_inventario_c3_mutantes.py:17

Removi `AUSENCIA` dos dois imports do instrumento. O censo e os mutantes recebem a entrada de ausências por `MODULOS`. Só esse arquivo mudou, com `except` no diff = 0. [app/folha/tests/_inventario_c3_mutantes.py:14] [app/folha/tests/_inventario_c3_mutantes.py:98] [app/folha/tests/_inventario_bateria.py:7]

```diff
 if __package__:
-    from ._inventario_bateria import AUSENCIA, COMPETENCIA, ESCALA, FOLHA, MODULOS
+    from ._inventario_bateria import COMPETENCIA, ESCALA, FOLHA, MODULOS
 else:
-    from _inventario_bateria import AUSENCIA, COMPETENCIA, ESCALA, FOLHA, MODULOS
+    from _inventario_bateria import COMPETENCIA, ESCALA, FOLHA, MODULOS
```

- Na raiz da wt, `ruff check app/ --no-cache` deu **rc=0**, com descoberta de `app/ruff.toml`. Usei o Ruff 0.17.4 do cache local. A versão 0.16.4 fixada no projeto fica [nao verificado]. [app/ruff.toml:3] [app/requirements.txt:34]
- Em `app/`, `PYTHONDONTWRITEBYTECODE=1 python3 -c 'import sys; from folha.tests._inventario_c3_mutantes import main; sys.argv.append("controle"); main()'` deu **rc=0**. [app/folha/tests/_inventario_c3_mutantes.py:639]
- Em `app/`, `PYTHONDONTWRITEBYTECODE=1 python3 folha/tests/_inventario_c3_mutantes.py controle` deu **rc=0**. [app/folha/tests/_inventario_c3_mutantes.py:694]
- Em `app/`, `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero` deu **rc=1** por falta de `django.test`. A chamada direta equivalente, `ruff check . --output-format concise --no-cache`, deu **rc=0**. [app/core/tests/test_contract_esmeril.py:9] [app/core/tests/test_contract_esmeril.py:22]

**RED-CERTO.** Reintroduzi `AUSENCIA` apenas no import do ramo de execução direta, via stdin do Ruff. O mutante deu **rc=1** com `F401` na linha 17. [app/folha/tests/_inventario_c3_mutantes.py:17]

**LEI-AKITA** juizes novos=0 | padrao=n/a (instrumento) [app/folha/tests/_inventario_c3_mutantes.py:14]

## 04/12 08:27 · sessao e8a2c5f1370c · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 6 | proximo: f4o corrige os casos A e a sessão regenera os derivados C | onde: app/ponto/registro_batida.py:284

A triagem conta os dois subtestes de `RED_c13` separadamente. São **6 ocorrências A em 5 métodos** e **2 ocorrências C**. Comparei `5bf795e13` com o pai `107e2f79d`, e a base comum `2882df2e0` com o main de `07c8c1fd5` até `07d28d910`. Nenhum dos oito blocos tem cura B identificada. Nenhum sustenta classificação D. As causas exatas dos trechos truncados estão marcadas abaixo. `app/ponto/tests/test_feriado_um_juiz.py:129`, `app/ponto/registro_batida.py:238`, `app/ponto/tests/test_porta_batida.py:85`, `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/docs/RELATO.md:18391` em `07d28d910`.

| Bloco do anexo | Classe | Motivo |
|---|---|---|
| `RED_c13`, `motor` | **A** | O teste espera a exceção da lavra motor e verifica o rollback do mensal, das lavras, da batida e da trilha. A F4n passou a travar e reler em `anotar`. A fixture fornece um `atomic` em memória, mas deixa a trava real escapar. O anexo mostra `TransactionManagementError` antes da falha injetada. `app/ponto/tests/test_feriado_um_juiz.py:217`, `:228`, `:305`, `:327`, `app/ponto/registro_batida.py:284`, `app/chamados/models.py:3123`. |
| `RED_c13`, `oraculo` | **A** | O mesmo cenário deve passar pela lavra motor, propagar a falha injetada na oráculo e desfazer a revisão. A restauração passa pela mesma trava sem dublê antes de alcançar as lavras. O anexo traz o cabeçalho do segundo `ERROR`. A exceção efetiva desse subteste é [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:129`, `:217`, `:229`, `:270`, `app/ponto/registro_batida.py:284`. |
| `RED_c8` | **A** | O contrato é restaurar e auditar a batida, sem gravar mensal ou lavrar para colaborador fora do universo. A fixture simula a batida e o universo, e a releitura nova de `Batida` e a trava do colaborador ficaram sem dublês. Qual asserção falhou na inteira é [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:144`, `:156`, `:173`, `app/ponto/registro_batida.py:284`. |
| `campo_fora_da_porta_e_recusado` | **A** | O teste usa `timestamp` para esperar `ValueError`. A F4n tornou o campo anotável para que a correção de regularização externa passe pela porta. O campo escolhido pelo teste deixou de acionar o veto. A mensagem exata no anexo é [nao verificado]. `app/ponto/tests/test_porta_batida.py:85`, `app/ponto/registro_batida.py:238`, `:281`, `app/chamados/services/regularizacao_ext.py:157`. |
| `o_mmd_commitado_bate_com_o_codigo` | **C** | Espera `rc == 0`, e o anexo confirma `rc == 1` por divergência de `ARQUITETURA.mmd` e `MAPA.md`. Ambos incorporam os receivers lidos do fonte, e a F4n adicionou um `pre_save` de `Batida`. `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/core/management/commands/gerar_diagrama.py:313`, `:870`, `:921`, `app/ponto/signals.py:36`. |
| `uma_aresta_a_mais_no_mmd_derruba_o_selo` | **C** | Espera `rc == 1` com a aresta extra e `rc == 0` depois de restaurar o original. Com os derivados já divergentes, restaurar o original mantém a divergência. A asserção efetivamente atingida é [nao verificado]. `app/core/tests/test_selo_diagrama_do_codigo.py:85`, `:93`, `:98`, `app/core/management/commands/gerar_diagrama.py:921`. |
| `toda_porta_de_origem_app_passa_o_canal` | **A** | A lista de chamadas com origem `'app'` sem `canal=` deve ficar vazia. O anexo aponta a chamada do comando introduzido pela F4n. `app/api/tests/test_canal_na_batida.py:77`, `:86`, `app/ponto/management/commands/medir_p95_juiz_unico.py:91`. |
| `todo_command_tem_casa` | **A** | A diferença entre os comandos descobertos e os declarados deve ficar vazia. O anexo lista `medir_p95_juiz_unico`, que entrou na F4n como medição exclusiva de sombra e ficou sem declaração. `app/chamados/tests/test_contract_crons.py:214`, `:227`, `app/config/crons.py:769`, `app/ponto/management/commands/medir_p95_juiz_unico.py:30`. |

**Brief do construtor f4o — só A**

1. Completar os dublês de `RED_c13` e `RED_c8` na fronteira da trava e da releitura da batida. Manter `restaurar_batida` e `anotar` reais nos testes, com as asserções de propagação, rollback, trilha e ausência de lavra fora do universo. Usar os context managers já existentes, sem `try/except` novo. `app/ponto/tests/test_feriado_um_juiz.py:169`, `:217`, `:279`, `app/ponto/tests/test_juiz_unico_eventos.py:312`.
2. Trocar o campo usado no teste de veto por um campo real que continue fora da lista, como `canal`. Preservar a correção de `timestamp` pela porta. `app/ponto/tests/test_porta_batida.py:85`, `app/ponto/models.py:58`, `app/ponto/registro_batida.py:238`, `app/chamados/services/regularizacao_ext.py:157`.
3. Passar `canal=` explícito na amostra de origem `'app'`, usando `canal_da_batida(None)` para a amostra sem dispositivo. Declarar o comando em `FORA_DE_PIPELINE` como medição avulsa de sombra com rollback por amostra. `app/ponto/registro_batida.py:54`, `app/ponto/management/commands/medir_p95_juiz_unico.py:16`, `:91`, `:98`, `app/config/crons.py:769`.

**Sessão — B/C.** Integrar sobre o main disponível, sem backport específico para estes blocos. O main alterou os derivados da frente Tela em `aea235ee5`, no bloco `tela`. Na árvore integrada, regenerar `app/docs/ARQUITETURA.mmd` e `app/docs/MAPA.md`, conferir `--check` com `rc == 0`, rodar os dois selos em cópia gravável e repetir a inteira antes do Opus. O selo da aresta escreve temporariamente no `.mmd`. Esta triagem ficou em leitura estática, e o resultado da próxima execução é [nao verificado]. `app/docs/ARQUITETURA.mmd:358` e `app/docs/MAPA.md:91` no main, `app/core/management/commands/gerar_diagrama.py:921`, `app/core/tests/test_selo_diagrama_do_codigo.py:88`.

## 04/12 08:26 · sessao 5e79e4d4bbb8 · WRAPPER-N-VAGAS · leitura · origem=Code

RESUMO: achado | proximo: identificar o comando do host que varreu logs/ às 08:10:01–08:10:07 | onde: app/docs/RELATO.md:687

**O candidato mais provável é uma limpeza recursiva de `logs/` por idade, executada no host por volta de 08:10.** A leitura dos metadados encontrou **7.443 diretórios** com `mtime` concentrado em sete segundos. Entre eles, `logs/WRAPPER-N-VAGAS/verif_v1` ficou vazio e marcou **08:10:04.764**. O RELATO registra que havia artefatos nessa pasta. A varredura deixou arquivos de 26/11 pela manhã e preservou `vaga.4`, cujo `mtime` é de 26/11 às 15:27. Os quatro arquivos perdidos haviam sido provisionados juntos na noite de 25/11. Um corte por `mtime` de cerca de oito dias, compatível com `find -mtime +7`, explica a diferença. O comando, o PID e o agendamento da passada seguem [nao verificado]. [Artefatos em `verif_v1`](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/docs/RELATO.md:2501) [Provisão original](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/docs/RELATO.md:1884) [Listagem da sessão após a falha](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63650)

**A janela da meta-trava começa às 08:06:45.** A ORFAS c7 abriu a vaga 2 às 08:06:31. A SUITE c4 publicou seu próprio registro de fecho com rc 0 às 08:06:45, operação que reabre `meta.lock`. Às 08:10:47 o executor da ORFAS retornou 0, o wrapper registrou `fechou` em `vagas.log` e a reabertura da meta devolveu `ENOENT`. O registro JSON ficou sem fecho e a chamada saiu `3 FALHA_TRILHA`. Às 08:12:43 o Code reprovisionou os quatro nomes. [vagas.log:1142](/home/ronald/saas-hasner/logs/codex/vagas.log:1142) [Fecho da SUITE c4](/home/ronald/saas-hasner/logs/vagas/historico/SUITE-POR-IMPACTO_20261204_075317_2367315.json:1) [Ordem do trap](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:518) [Falha da ORFAS c7](/home/ronald/saas-hasner/logs/ORFAS-FOLHA-E-ALARME/c7/falha_trilha_0810/wrapper.out:11) [Reprovisão](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63776)

### Censo dos caminhos

| Caminho | Efeito, gatilho e compatibilidade com a janela |
|---|---|
| **`codex_pergunta.sh` e `codex_admissao.py`** | Por chamada construtora, o wrapper troca `vaga.k.json` e arquiva o JSON anterior em `historico/` via `os.replace`. A meta e as vagas provisionadas são abertas em leitura. O titular pode criar a trava legada `logs/construtor.vaga`, fora de `vagas/`. O wrapper e o titular estavam na janela, com operações distintas da remoção observada. `rc_sem_colher.py`, chamado pela sessão às 08:07, também abre a meta e consulta a lease em leitura. [Projeção](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:359) [Abertura da meta](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:587) [Aberturas do titular](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_admissao.py:71) [Leitor da sessão](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/rc_sem_colher.py:308) [Chamada das 08:07](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63617) |
| **`pausar.sh`** | No uso normal, `--soltar` troca `vagas/pausa.seq` e remove o marcador. O argumento é livre, então uma chamada manual apontada diretamente para um lock também poderia removê-lo, um nome por chamada, com registro `SOLTOU` antes do `rm`. A trilha consultada termina em 03/12. [Remoção](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/pausar.sh:49) [Última linha de `pausas.log`](/home/ronald/saas-hasner/logs/pausas.log:56) |
| **Selos que escrevem em `vagas/`** | `test_codex_n_vagas.sh` remove a pasta de vagas inteira em um caso, remove a meta em outro e troca um inode de vaga em outro. Todos apontam para `$T/vivo/logs/vagas`, com `$T` de `mktemp`. `test_codex_pergunta.sh` provisiona e limpa sua própria árvore. `test_rc_sem_colher.sh` tem **exatamente a lista antiga de quatro nomes**, mas abre esses arquivos com `w` sob outro `mktemp` e limpa o temporário na saída. Podem rodar pela régua ou manualmente, sempre com esses alvos de fixture. [Raiz do selo N vagas](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_n_vagas.sh:74) [Remoções](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_n_vagas.sh:448) [Selo do wrapper](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_pergunta.sh:18) [Fixture dos quatro nomes](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_rc_sem_colher.sh:559) [Seu `mktemp`](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_rc_sem_colher.sh:393) |
| **Régua, pre-push e volta intermediária** | A régua chama `bin/tests/test_*.sh`. Entre os selos que usam os logs vivos, `test_codex_limite` e `test_codex_sonda` removem apenas `.selo.*` criado por `mktemp`, e `test_furo_encadeado_ao_cartorio` limpa carimbos e logs nominais. O pre-push chama três selos de host explícitos e remove a árvore de `git archive` em `prepush-arvore.*`. A volta chama `test_disjuntor` e a suite na wt. O primeiro limpa o temporário e `.selo_disjuntor_xw.$$`. A suite só usa `rmdir` para montagens vazias de `app/` e recusa a raiz viva. O Git observado às 08:07 foi um commit do RELATO. Disparo desses selos na janela [nao verificado]. [Régua](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/regua.sh:138) [Selos de limite](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_limite.sh:9) [Sonda](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_sonda.sh:12) [Furo encadeado](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_furo_encadeado_ao_cartorio.sh:17) [Pre-push](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/pre-push.sh:14) [Temporário do archive](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/arvore_do_push.sh:94) [Volta](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/volta_intermediaria.sh:30) [Disjuntor](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_disjuntor.sh:37) [Suite](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/suite.sh:49) [Commit observado](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63612) |
| **Retenção, DIETA e rotação** | O timer do RELATO chama `retencao_disco.py --aplicar --carimbo`. A última passada registrada começou às **08:00:41**, com zero remoções de cópias e zero compactações de logs. A retenção percorre `logs/`, mas só retira a fonte de `.log` de suite com mais de 14 dias, após gzip verificado. Seus `rename` e `rm -rf` de cópia operam em `~/codex_ws`. A DIETA move documentação. `rotacionar_access_log` roda às **00:12** e só atua em `access-ui.log` e `access-core.log` e suas rotações datadas. A configuração legível de `logrotate` aponta para logs de sistema. `limpa_logs` ou regra adicional instalada no host [nao verificado]. [Timer](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/hasner-relato.timer:4) [Chamada](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/relato.sh:37) [Trilha da retenção](/home/ronald/saas-hasner/logs/disco/retencao.tsv:1522) [Filtro](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/retencao_disco.py:391) [Raiz das cópias](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/retencao_disco.py:535) [DIETA](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/docs/LEIS.md:135) [Horário da rotação](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/config/crons.py:359) [Alvos da rotação](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/core/management/commands/rotacionar_access_log.py:27) [logrotate](/etc/logrotate.conf:25) |
| **Crons e outros `rm` da casa** | Às **08:07** rodou `lavrar_abriu_nao_bateu.sh`, que chama o comando Django. Às **08:10** rodaram `vigia_logins` e os comandos contínuos do app. O envelope remove marcadores de `logs/crons_em_curso` e flags de `logs/crons_quebrados`. O `vigia_arvore` das **08:05** já havia terminado e sua limpeza usa cópias em `/tmp`; o `rsync` exclui `logs`. A sombra limpa `logs/sombra/cmd` e `logs/sombra/passagem`; a limpeza de resíduos da esteira atua em `.esteira`. O check das 04:05 falhou no render da sombra, portanto a tabela versionada é insuficiente para provar o crontab instalado daquele dia. O spool e o syslog do sistema ficaram sem acesso [nao verificado]. [Agenda](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/config/crons.py:290) [Execuções](/home/ronald/saas-hasner/app/logs/placar.jsonl:357052) [Envelope](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/cron_run.sh:8) [Vigia da árvore](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/vigia_arvore.sh:39) [Sombra](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/sombra.sh:476) [Passagem](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/sombra_incremental.sh:22) [Resíduo](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/esteira_classes.py:199) [Falha do check](/home/ronald/saas-hasner/logs/crons_check.log:3017) |
| **`git clean` e `git worktree remove`** | `logs/` é ignorado. `git clean` na raiz viva alcança esses arquivos com opções que incluem ignorados, como `-x` ou `-X`. Uma passada ampla atingiria também `vaga.4` e os JSONs sobreviventes. Execução seletiva na janela [nao verificado]. As duas remoções de worktree observadas tinham como alvo cópias da ORFAS, uma antes da admissão e outra às **08:13**, depois da falha e da reprovisão. O caminho das vagas deriva do `.git` comum, na raiz viva. [Regra de ignore](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/.gitignore:53) [Raiz das vagas](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:114) [Remoção anterior](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63574) [Remoção posterior](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63795) |

**RED descrito.** Em uma raiz descartável, provisionar os cinco locks. Dar aos quatro nomes perdidos uma idade acima do corte e à `vaga.4` uma idade abaixo dele. Semear também um log antigo fora de `vagas/`. Manter um construtor na vaga 2 com executor controlado, rodar **a entrada real da limpeza** com rastreio de `unlink` e `rename`, e então liberar o executor com rc 0. O RED deve mostrar o PID e o comando removendo os quatro nomes, `vaga.4` com o mesmo inode e o wrapper emitindo `3 FALHA_TRILHA` no fecho. Com `logs/vagas/` excluído da mesma limpeza, o log antigo de controle deve sair, os cinco inodes devem permanecer e o construtor deve fechar com rc 0. Esse teste prova o mecanismo. A autoria histórica exige o registro do comando do host na janela das 08:10. RED descrito, sem execução. [Fixture existente](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_n_vagas.sh:104) [Ponto da falha](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:518)

## 04/12 08:25 · sessao e232e62ecc0e · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED-CERTO e opus verificar | onde: bin/suite.sh:255

A chamada direta `--volta` usa o SHA do mapa para escolher os testes e roda os selos da candidata. Template e as demais classes do contrato exigem inteira com motivo. Python novo inclui arquivo de teste. `pre-opus` e `pouso` seguem pela rota da inteira. `bin/suite.sh:255` · `bin/suite.sh:330` · `bin/suite.sh:804` · `bin/suite_impacto.py:83`

O ESTADO publica a linha do leitor existente, que usa `logs/suites.log` e `logs/suite_impacto/janelas.tsv`. Os recibos sintéticos produziram **1,50 → 1,00 inteira por pouso**. Janela sem recibos publica `nao sei` com o motivo. `bin/gerar_estado.py:323` · `bin/suite_impacto_estado.py:14` · `bin/suite_impacto_estado.py:26` · `bin/tests/test_suite_impacto.py:444`

**Arquivos tocados** — `bin/suite.sh:255`, `bin/suite_impacto.py:83`, `bin/gerar_estado.py:323`, `bin/suite_impacto_estado.py:14` e `bin/tests/test_suite_impacto.py:183`.

### RED-CERTO

Na base `b0062d69c`, o selo completo deu **rc 1**, com 14 falhas de asserção em 36 testes. Na cura, deu **rc 0**, com 36 verdes. Os 14 mutantes abaixo deram **rc 1** por asserção. `bin/tests/test_suite_impacto.sh:4`

| Teste | RED na base | Cura | Mutante morto | [nao verificado]
|---|---|---|---|
| `bin/tests/test_suite_impacto.py:183` | Python de teste novo entrou no recorte | Pede inteira por `Python novo` | Restaurar a exceção para teste novo |
| `bin/tests/test_suite_impacto.py:333` | O argv trouxe o módulo alheio | Entra só o módulo que cobre a função | Reativar o seletor legado na porta direta |
| `bin/tests/test_suite_impacto.py:341` | Template saiu como recorte, rc 0 | Registra `template` e exige motivo, rc 2 | Retirar a classe `template`. Separadamente, deixar a inteira passar sem motivo |
| `bin/tests/test_suite_impacto.py:348` | Selo vermelho da candidata passou, rc 0 | Selo barra o recorte, rc 1 | Desligar a bateria de host no seletor |
| `bin/tests/test_suite_impacto.py:355` | Os dois motivos finais mantiveram o recorte | Ambos usam as labels da inteira | Reativar o recorte para `pre-opus` e, separadamente, para `pouso` |
| `bin/tests/test_suite_impacto.py:363` | `-k` foi aceito | Filtro recusado, rc 2 | Remover a recusa de filtros em `--volta` |
| `bin/tests/test_suite_impacto.py:371` | Pre-opus passou com selo vermelho e mapa ausente | O selo barra o pre-opus, rc 1 | Pular a bateria de host no caminho final |
| `bin/tests/test_suite_impacto.py:380` | Pouso recortado chegou à VM simulada, rc 1 | A porta de outra cópia recusa com rc 3 | Reativar o recorte para `pouso` |
| `bin/tests/test_suite_impacto.py:392` | Recibo ausente dizia `sem medida` | Publica `nao sei` e identifica o arquivo ausente | Retirar o motivo da falta do arquivo |
| `bin/tests/test_suite_impacto.py:444` | Linha do leitor ausente do ESTADO | Publica a linha uma vez e repassa a saída do leitor | Omitir a linha. Separadamente, fixar números no gerador e ignorar o leitor |
| `bin/tests/test_suite_impacto.py:454` | Motivo da janela sem recibos ausente do ESTADO | Publica `nao sei` com o motivo da janela | Retirar a guarda e publicar zero inteiras |
| `bin/tests/test_suite_impacto.py:459` | Motivo da janela sem pousos ausente do ESTADO | Publica `nao sei` com o motivo | Trocar o diagnóstico por `sem medida` |

### Comandos

- `bash bin/tests/test_suite_impacto.sh -v` inteiro, base **rc 1**, cura **rc 0**. `bash bin/tests/test_suite_impacto.sh -v Selo.test_…`, **14 × rc 1** nos mutantes. `bin/tests/test_suite_impacto.sh:4`
- `bash bin/tests/test_volta_intermediaria_rc.sh` com Git dublê, **rc 0**. `bash bin/tests/test_labels_fonte_unica.sh`, **rc 0**, com aviso de hook ausente na cópia. `bin/tests/test_volta_intermediaria_rc.sh:23` · `bin/tests/test_labels_fonte_unica.sh:98`
- `bash -n`, `python3 -B` com `compile()` em memória e `git diff --check`, **rc 0**. `grep` do diff contou **0 `except` adicionados**, **rc 1**. `bin/suite.sh:255` · `bin/gerar_estado.py:323`
- O `JUIZ-FECHADA` retornou **0 arquivos fechados no diff**, **rc 0**. O único selo tocado foi conferido com o comando abaixo, que produziu **0 linhas**, **rc 1**. `bin/codex_pergunta.sh:278` · `bin/tests/test_suite_impacto.py:333`

```sh
grep -nHF \
  -e codex_pergunta.sh -e disjuntor.py -e hook_stop_fila1.py -e deploy.sh \ [nao verificado]
  -e pista_certifica.sh -e mao_unica.py -e raspar_publico.py -e commit_msg.sh \ [nao verificado]
  -e hooks.sh -e pre-push.sh -e codex_admissao.py -e codex_vagas.conf \ [nao verificado]
  -- bin/tests/test_suite_impacto.py
```

Antes × depois real, completude da coleta de recibos, noturna na pista3, replay Django e inteira final [nao verificado]. O selo de rota inteiro [nao verificado] usa `git init`, commit e worktree reais na fixture. A certificação fica com o Code e o opus verificador. `bin/tests/test_suite_rota_pista.sh:159` · `CLAUDE.md:244`

LEI-AKITA: origem=bin/suite.sh:255 e bin/gerar_estado.py:323, testemunha=app/docs/BACKLOG.md:1179, RED=bin/tests/test_suite_impacto.py:333 e bin/tests/test_suite_impacto.py:444, quem-mais-le=bin/volta_intermediaria.sh:41 e bin/suite_impacto_estado.py:65, juizes novos=0, padrao=fitness function (app/docs/PLANO-PADROES.md:57)

## 04/12 08:16 · sessao f43e921bfdd8 · ORFAS-FOLHA-E-ALARME · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e suite, depois opus verificar | onde: app/chamados/tests/test_selo_universo_reconciliador.py:86

LEI-AKITA: origem=app/chamados/management/commands/reconciliar_chamados.py:117, testemunha=app/chamados/reconciliador.py:1679, RED=test_MORDE_carimbo_utc_do_instante_da_emissao (app/chamados/tests/test_selo_universo_reconciliador.py:86), quem-mais-le=selo Django (app/chamados/tests/test_selo_universo_reconciliador.py:70) e nenhum leitor em bin/ encontrado no censo, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)

O comando emite, na mesma linha do total, um prefixo UTC ISO-8601 com seis casas decimais e `+00:00`. A contagem segue `perguntas_orfas_reatavies` e fica fora da soma que dispara o `rc=2`. `app/chamados/management/commands/reconciliar_chamados.py:99`, `:117`, `:122`

**RED-CERTO.** Com substitutos em memória, o teste passou com a cura. No HEAD e no mutante que remove `carimbo_utc` e seu prefixo do `stdout.write`, a asserção falhou porque a linha sem carimbo não casou com o formato. O mutante que lê o relógio no início de `handle` também falhou, pela diferença de 7,123456 segundos em relação ao instante esperado. A execução Django e a certificação ficam com o Code e o opus. `app/chamados/tests/test_selo_universo_reconciliador.py:70`, `:86` [nao verificado: suite Django]

**Censo de leitores**

- `app/` — o selo Django é o único leitor da linha encontrado na busca por `orfas reataveis`, `reconciliador.log` e `reconciliar_chamados`. A expressão antiga quebraria com o prefixo e foi atualizada. O encaminhamento para `reconciliador.log` usa redirecionamento de saída. `app/chamados/tests/test_selo_universo_reconciliador.py:70`, `app/config/crons.py:395`, `:1921`
- `bin/` — a busca não encontrou leitor da linha e não identificou quebra na cópia. O leitor do ESTADO e do RELATO consta como instrumento de pouso próprio. `app/docs/BACKLOG.md:2133`, `bin/gerar_estado.py:320`, `bin/relato.sh:46` [nao verificado: leitores fora da cópia]

O registro para o `r.md` está nesta resposta. A escrita na cópia ficou restrita aos dois arquivos autorizados. `app/chamados/management/commands/reconciliar_chamados.py:117`, `app/chamados/tests/test_selo_universo_reconciliador.py:70`

## 04/12 08:11 · sessao 6503a2062edb · [nome]-NA-IMPRESSAO · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: confirmar a baixa da simulação do item 1 | onde: app/docs/RELATO.md:500

# Dossiê — [nome]-NA-IMPRESSAO

A obra está **ABERTA**. A mãe, [nome]-NAO-DESFAZ-O-PAPEL, pousou em 18/11. O corte das 19:25 resolveu o horizonte do marcador e condicionou a construção ao fim da simulação e à vaga. O RELATO ainda lista a simulação como pendência e usa também o rótulo genérico “resposta”. A resposta de horizonte já está registrada. [app/docs/BACKLOG.md:2789] [app/docs/RELATO.md:7984] [app/docs/RELATO.md:4275] [app/docs/RELATO.md:500] [app/docs/RELATO.md:561] [nao verificado]

Leitura direta do brief da mãe em `logs/[nome]-NAO-DESFAZ-O-PAPEL/brief.md`, do aval em `logs/AVAIS-1515/resposta_cura_chega_item1_1811_1925.txt` e confirmação do hash por Git [nao verificado]. A fundamentação usa o registro da mãe, o corte D1 vigente, o pré-desenho e o registro da resposta de 19:25. [app/docs/BACKLOG.md:2757] [app/docs/CORTES.md:608] [app/docs/RELATO.md:4251] [app/docs/PROMPTS.md:2581]

## 1. Mapa curto

- **Já faz D1 no casador.** A disputa pelo marco nasce no alinhamento por papel e na programação dinâmica. Se o marco mais próximo já tem dona pelo menos tão próxima, a guarda tira a candidata do marco que lhe coube. A exceção D1 preserva essa candidata quando ela está a **até 90 min do próprio marco** e a **mais de 15 min da dona do vizinho**, medidos em segundos. A condição só tem efeito quando a guarda antiga incidiria. [app/escala/utils.py:502] [app/escala/utils.py:587] [app/escala/utils.py:654] [app/escala/regua_defesa.py:395] [app/escala/orfa_classe.py:28] [app/docs/CORTES.md:608]
- **Falta na impressão.** O cartório já monta a grade apurável e a indexa por data. No ramo normal, calcula `imp` antes de `cel.impressao == imp`. Com os insumos antigos iguais, o dia já julgado cai em `pulados` antes de lavrar a ata nova. A entrada proposta é ler o resultado D1 desse mesmo dia da grade junto a `cob_parcial` e acrescentar uma parte opcional a `impressao_insumos`, no molde de `veto`, `teto` e `fio`. O piso próprio segue `sem_adesao_no_horizonte`, hoje na linha 310. [app/ponto/services/cartorio.py:1201] [app/ponto/services/cartorio.py:1433] [app/ponto/services/cartorio.py:1444] [app/ponto/services/cartorio.py:506] [app/ponto/services/cartorio.py:544] [app/ponto/services/cartorio.py:299] [app/ponto/services/cartorio.py:310] [app/docs/RELATO.md:4251]
- **Alcance observado.** O RELATO registra 37 → 7 dias na classe histórica rajada/intervalo após a mãe. Esses números são da autópsia, e o total atual de células que ganhariam o marcador está [nao verificado]. A prova desta obra é a lista nominal dos dias que rejulgam sozinhos e o contador de divergências de veredito sem fato novo, esperado **0** após a convergência. [app/docs/RELATO.md:4233] [app/docs/BACKLOG.md:2789] [app/docs/BACKLOG.md:2790]

## 2. Censo fechado de produção na cópia

| Objeto | Escritores e leitores encontrados |
|---|---|
| Condição D1 | **Uma** definição, `_protegida_da_guarda`, e **dois** leitores diretos, `_alinhar_por_papel` e o ramo de programação dinâmica de `_match_marcos`. O efeito hoje sai como casamento preservado ou como marco vazio e órfã. O retorno do casador ainda não transporta o par preservado como insumo nomeado. [app/escala/utils.py:502] [app/escala/utils.py:587] [app/escala/utils.py:623] [app/escala/utils.py:654] [app/escala/utils.py:675] |
| Saída do casador | **Seis** chamadas diretas de `_match_marcos` em produção. Quatro em `escala/utils.py` — consulta de ocupação de marco, grade simples, ensaio de pontas do intervalo livre e casamento da grade por turno. As outras duas são o detector de anomalias e a Zona 5 do motor. A grade simples alimenta o caminho legado do dispatcher. [app/escala/utils.py:427] [app/escala/utils.py:794] [app/escala/utils.py:1029] [app/escala/utils.py:1696] [app/escala/utils.py:1748] [app/escala/utils.py:2138] [app/chamados/detector_anomalias.py:212] [app/ponto/motor_calculo_v2.py:3265] |
| Impressão calculada | **Um** produtor, `impressao_insumos`, e **dois** chamadores, `nunca_bateu` e normal. Cada ramo compara com o gravado e entrega seu resultado a `carimbar`. `processar_cartorio.py` importa a função, mas seu `handle` chama `julgar_colab`. A porta de uma célula também usa `julgar_colab`. [app/ponto/services/cartorio.py:491] [app/ponto/services/cartorio.py:1288] [app/ponto/services/cartorio.py:1348] [app/ponto/services/cartorio.py:1433] [app/ponto/services/cartorio.py:1934] [app/ponto/services/cartorio.py:2117] [app/ponto/management/commands/processar_cartorio.py:20] [app/ponto/management/commands/processar_cartorio.py:65] |
| Impressão persistida | **Uma** porta de gravação do hash, `ponto/portas/celula.py::carimbar`. A porta de desfazer julgamento futuro lê e limpa o campo pela lista `CAMPOS_DO_JULGAMENTO`. Leitores do valor gravado fora do cartório e de suas portas encontrados na cópia: snapshot O118, snapshot de `celula_veredito_velho` e foto comparativa de feriado do posto. `lavrar_status_competencia` usa indiretamente a comparação do cartório. [app/escala/models.py:1757] [app/ponto/portas/celula.py:1166] [app/ponto/portas/celula.py:1203] [app/ponto/portas/celula.py:1219] [app/ponto/portas/celula.py:1245] [bin/snapshot_o118_col221.py:18] [app/ponto/management/commands/celula_veredito_velho.py:131] [app/colaboradores/services/feriado_do_posto.py:428] [app/ponto/management/commands/lavrar_status_competencia.py:56] |

A mesma janela de 15 min aparece na classificação de sobras e no pareador de turnos. `cluster_espurio` tem outro predicado, que lê órfãs e lâmpadas da **ata lavrada**. O insumo desta obra vem dos dois pontos que aplicam D1 no casador. [app/escala/orfa_classe.py:40] [app/ponto/turnos.py:1712] [app/ponto/turnos.py:1729] [app/ponto/services/cluster_espurio.py:15] [app/escala/utils.py:590] [app/escala/utils.py:664]

## 3. Leis herdadas

- **L-124 — foto até fato novo.** O caso específico foi decidido às 19:25. O marcador alcança a competência **2026-11 em diante**, pela janela da empresa. Abaixo do piso, a impressão fica byte a byte igual e um carimbo válido sem fato novo segue **PULADO**. **Comp 10 é FOTO para esta obra**, inclusive depois da retirada da comp 10 de `GUARDA_COMPETENCIA`. Fato novo segue a lavra normal, e correção em exportada segue a porta vigente da L-113/L-092. [app/docs/LEIS.md:145] [app/docs/LEIS.md:125] [app/docs/LEIS.md:155] [app/docs/RELATO.md:4275] [app/ponto/services/fechamento.py:44]
- **O219 e `REGRA_VERSOES`.** Mantém os cinco hashes golden e a tupla `((1, '2026-09'), (2, '2026-10'), (3, '2026-10'), (4, '2026-10'))`, **sem bump**. Executei isoladamente a função atual com as cinco entradas do teste. Os cinco hashes conferiram tanto omitindo `regra` quanto com `regra=None`. Suíte Django e matriz da obra [nao verificado]. [app/ponto/tests/test_o219_versao_da_regra.py:39] [app/ponto/tests/test_o219_versao_da_regra.py:79] [app/ponto/tests/test_o219_versao_da_regra.py:98] [app/ponto/services/cartorio.py:161] [app/docs/BACKLOG.md:2789] [nao verificado]
- **L-085, L-110, L-114 e L-121.** A cauda noturna herda o dia de início. O RED prova a regra pela porta real, o DIFF mede alcance e a relavratura passa pelo escritor existente. A lista nominal no RELATO é condição de pronto desta fatia. [app/docs/LEIS.md:117] [app/docs/LEIS.md:136] [app/docs/LEIS.md:154] [app/docs/LEIS.md:142] [app/docs/BACKLOG.md:2790]

## 4. Contrato de entrada proposto

| Dimensão | Contrato |
|---|---|
| Fonte | Projetar os **pares marco/batida efetivamente preservados pela exceção D1** nos dois caminhos do casador. Transportar o resultado em memória até o dia da grade que o cartório já consulta. Minha proposta técnica é ordenar os pares por marco, com identidade estável e instantes absolutos, e acrescentar uma parte ao hash só quando a coleção tiver conteúdo. Zero juiz novo e zero `try/except` novo. [app/docs/RELATO.md:4251] [app/escala/utils.py:587] [app/escala/utils.py:657] [app/ponto/services/cartorio.py:1206] [app/ponto/services/cartorio.py:1433] [CLAUDE.md:11] |
| Unidade | Um par preservado no casador. Uma impressão por `CelulaDia`, chave `(colaborador, data do turno)`. O horizonte usa ano e mês do fim de `janela_atual(data, empresa)`. Com corte 21, **20/10/2026 → comp 10** e **21/10/2026 → comp 11**, borda conferida pela função real isolada. [app/docs/CORTES.md:608] [app/escala/models.py:1846] [app/docs/LEIS.md:117] [app/ponto/janelas.py:24] [app/ponto/janelas.py:60] [app/ponto/services/cartorio.py:310] |
| Universo | Células elegíveis da passada ordinária, por empresa, com `data < hoje` e competência `>= 2026-11`. A sonda de frota usa as empresas **2, 3 e 4** do cron. O cartório já julga com `batidas_apuraveis` e contexto dos dias vizinhos. Fixar base, relógio e empresa para o antes/depois. [app/config/crons.py:17] [app/config/crons.py:616] [app/ponto/management/commands/processar_cartorio.py:49] [app/ponto/services/cartorio.py:1188] [app/ponto/services/cartorio.py:1201] [app/docs/RELATO.md:4275] |
| Exclusões | Omitir o marcador abaixo do piso e quando nenhum par foi preservado, inclusive em `nunca_bateu`. Batida retratada segue fora da grade apurável. Contar apenas o casamento efetivo, sem contar o ensaio de pontas do intervalo livre. Ficam fora da intervenção a classificação dos intervalos curtos, a regeneração manual de DNA e o uso de `--forcar` para fazer o RED passar. [app/ponto/services/cartorio.py:1190] [app/ponto/services/cartorio.py:1242] [app/ponto/services/cartorio.py:1288] [app/escala/utils.py:1691] [app/docs/RELATO.md:4233] [app/docs/BACKLOG.md:2788] [app/ponto/management/commands/processar_cartorio.py:29] |

## 5. Matriz de REDs

Os casos abaixo são especificações para o construtor. O RED principal parte de um carimbo produzido pela impressão legada, com os mesmos fatos e relógio, e entra pela passada ordinária. Nos controles que já passam, o mutante indicado deve quebrar o selo. [app/docs/BACKLOG.md:2789] [app/ponto/services/cartorio.py:1444] [CLAUDE.md:22]

| RED | Transição que deve provar |
|---|---|
| **R1 — rajada, carimbo velho, dentro do piso** | Usar `11:31` preservada em `S11:00` com dona `12:23`, e o simétrico `12:29` preservado em `E13:00`. Exercitar papel e DP. Hoje, com hash legado válido, **PULADO**. Com a cura, o hash diverge, o cartório rejulga sozinho e a ata lavrada reflete o marco preservado. Na passagem seguinte, sem mudanças, **PULADO** e carimbo estável. [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:29] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:48] [app/ponto/services/cartorio.py:1444] [app/ponto/services/cartorio.py:1934] |
| **R2 — mesma proteção abaixo do piso** | Com corte 21, fixar carimbo válido de 20/10 e reproduzir D1. A impressão inteira segue byte a byte igual, o dia segue **PULADO** e ata, veredito e `julgada_em` conservam a foto. Em 21/10, com a mesma geometria, o marcador entra. Mata o mutante sem horizonte e o que usa mês civil. [app/ponto/janelas.py:24] [app/docs/RELATO.md:4275] [app/ponto/services/cartorio.py:1444] |
| **R3 — sem par protegido** | Exercitar `11:29` como controle, um dia comum sem disputa pelo marco e `nunca_bateu`. Impressão legada idêntica e carimbo válido **PULADO** nos dois ramos. Os cinco golden continuam passando. Mata o marcador vazio gravado no hash e o bump global. [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:38] [app/ponto/services/cartorio.py:1291] [app/ponto/services/cartorio.py:1444] [app/ponto/tests/test_o219_versao_da_regra.py:98] |
| **R4 — guarda incidiu, D1 recusou** | `11:31` com dona `11:32` continua órfã. Testar 90 min inclusivos e 15 min exclusivos, com um segundo de cada lado, e manter o controle da rajada de 11/07. Mata os mutantes que removem uma das duas condições ou marcam toda disputa de marco. [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:59] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:94] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:105] [app/docs/CORTES.md:608] |
| **R5 — primeiro carimbo, remoção e mudança do par** | Dentro do piso, célula sem carimbo já nasce com o marcador quando D1 preserva. Em seguida, um fato apurável muda ou elimina o par, o hash acompanha a nova coleção e a próxima passagem converge. Repetir com fato novo abaixo do piso: o insumo legado pode mover a impressão e rejulgar, e a parte Cirineu continua ausente. [app/ponto/services/cartorio.py:500] [app/ponto/services/cartorio.py:1444] [app/ponto/services/cartorio.py:1934] [app/docs/LEIS.md:145] |
| **R6 — turno cruzando meia-noite** | Um par D1 na madrugada marca a célula do dia de início do turno. A célula vizinha conserva o hash se seus próprios insumos ficaram iguais. Mata o marcador ligado à data civil da batida. [app/docs/LEIS.md:117] [app/escala/utils.py:1797] [app/ponto/services/cartorio.py:1454] |
| **R7 — contador e frota** | Comparar **veredito** que o escritor lavraria com o veredito gravado, sem fato novo, no universo elegível. Um caso de divergência intencional deve ser contado antes da cura e sair após a passada ordinária. Usar o molde de captura de `celula_veredito_velho`, com esperado **0** após convergência. A lista nominal registra também a relavratura de ata quando a palavra do veredito já coincidia. DIFF da obra movendo dia sem marcador ou abaixo do piso, com os demais insumos fixos, dá **PAROU com a tabela**. [app/ponto/management/commands/celula_veredito_velho.py:19] [app/ponto/management/commands/celula_veredito_velho.py:139] [app/docs/RELATO.md:4251] [app/docs/BACKLOG.md:2788] [app/docs/BACKLOG.md:2789] [app/docs/BACKLOG.md:2790] |

## 6. Padrão nomeado

**`padrao=projecao reconstruivel`**, termo **projeção reconstruível / CQRS**. O casador fornece a decisão já tomada. A impressão permite que a ata gravada seja reconstruída pela própria lavra quando aquele insumo diverge. [app/docs/BACKLOG.md:2789] [app/docs/GLOSSARIO.md:25] [app/docs/PLANO-PADROES.md:57] [app/docs/LEIS.md:144]

## 7. Arquivos e pousos

| Arquivo ou obra em voo | Encaixe proposto |
|---|---|
| **Perímetro da Cirineu** | `app/escala/utils.py` para expor o resultado, `app/ponto/services/cartorio.py` para ler e imprimir, e REDs em `app/ponto/tests/` com controle da fonte em `app/escala/tests/test_cirineu_nao_desfaz_o_papel.py`. Para o contador, partir de `app/ponto/management/commands/celula_veredito_velho.py`. O comando ordinário já delega ao serviço, então o desenho proposto dispensa mudar `processar_cartorio.py`. [app/escala/utils.py:587] [app/escala/utils.py:657] [app/ponto/services/cartorio.py:1433] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:28] [app/ponto/management/commands/celula_veredito_velho.py:139] [app/ponto/management/commands/processar_cartorio.py:65] |
| **RAZAO-DA-SOBRA** | Tratar `cartorio.py` como sobreposição. `processar_cartorio.py` também consta no perímetro informado no pedido, com toque no diff atual [nao verificado]. A inteira `espelho_c4e` foi relançada e o pouso da RAZAO consta como dependente da SMOKE. **Cirineu espera a liberação do trecho comum pela RAZAO**, com o RED refeito na base integrada. [app/docs/RELATO.md:1850] [app/docs/RELATO.md:18880] [app/docs/RELATO.md:673] [app/docs/RELATO.md:677] | [nao verificado]
| **DIA-DA-BATIDA-JUIZ-UNICO** | A F4n está em certificação e muda a autoridade que atribui a batida ao dia, insumo do RED noturno. Arquivos comuns no diff F4n [nao verificado]. Se o diff confirmar sobreposição em `escala/utils.py` ou `cartorio.py`, a Cirineu espera o pouso da DIA e abre sobre a base integrada. Com diffs disjuntos, a dependência é reconferir R6 na base de pouso. [app/docs/BACKLOG.md:1890] [app/docs/RELATO.md:644] [app/docs/RELATO.md:665] [app/ponto/services/cartorio.py:1454] |
| **INTERVALO** | `INTERVALO-PRE-ASSINALADO-CONTRATO` já pousou em `3d8438278`. `INTERVALO-SEM-PREVISTO` está em leitura/brief. A fatia `JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA` só vira sobreposição se a sonda apontar mudança em `escala/utils.py`. O desenho atual segue sobre o pouso do pré-assinalado e mantém o caso de intervalo curto fora do escopo D1. [app/docs/BACKLOG.md:2785] [app/docs/RELATO.md:675] [app/docs/BACKLOG.md:2787] [app/docs/RELATO.md:4233] |
| **FIO-DUP** | Era pré-requisito explícito pelo `cartorio.py`. A c14 pousou em `be537f593`, com deploy registrado e ancestralidade no HEAD conferida pela sessão. Esse bloqueio está baixado no registro. [app/docs/BACKLOG.md:1979] [app/docs/RELATO.md:775] [app/docs/RELATO.md:679] |

## 8. Perguntas de lei

**0 abertas para este escopo.** A pergunta de horizonte está respondida. A baixa da simulação é uma confirmação operacional, e a forma de transportar os pares é decisão técnica do construtor. [app/docs/RELATO.md:4275] [app/docs/RELATO.md:500] [CLAUDE.md:183]

1. **Qual piso permite relavrar dia já julgado sem fato novo?** L-124 **“nao responde porque”** dá o horizonte padrão e a regra da foto, mas não decide a exceção desta fatia. L-113 e L-092 **“nao responde porque”** tratam do fato novo e da correção do gravado/exportado, sem escolher o piso do marcador. **Respondida às 19:25: `2026-11`, abaixo byte a byte, comp 10 FOTO.** [app/docs/LEIS.md:145] [app/docs/LEIS.md:155] [app/docs/LEIS.md:125] [app/docs/RELATO.md:4252] [app/docs/RELATO.md:4275]
2. **Que condição a impressão lê?** O D1 das 18:00 **“nao responde porque”** foi substituído. L-125 **“nao responde porque”** rege o fecho do chamado de cluster pelo lastro da ata. L-032 **“nao responde porque”** rege o intervalo cadastrado, sem definir este marcador. **Respondida pelo D1 corrigido e pelo pré-desenho: transportar os pares preservados pela exceção vigente.** O caso S→E curto está registrado como pergunta separada e o RELATO diz expressamente que ele não trava o item 1. [app/docs/CORTES.md:600] [app/docs/CORTES.md:608] [app/docs/LEIS.md:146] [app/docs/LEIS.md:80] [app/docs/RELATO.md:4233] [app/docs/RELATO.md:4251]

## 9. `PROXIMO.md` proposto

- **estado** — ABERTA, dossiê de leitura entregue, marcador ausente, 0 perguntas de lei no escopo. [app/docs/BACKLOG.md:2789] [app/ponto/services/cartorio.py:1433] [app/docs/RELATO.md:4275]
- **quem** — Sessão verifica a baixa da simulação e os diffs em voo. Codex construtor assume na vaga da obra. [app/docs/RELATO.md:4250] [app/docs/RELATO.md:500] [.claude/skills/fila-e-dossie/SKILL.md:31]
- **travada por** — Baixa da simulação do item 1 a confirmar e vaga. Liberar o trecho comum com RAZAO antes de editar. Conferir o cruzamento com DIA no diff F4n. FIO-DUP já pousou. [app/docs/RELATO.md:500] [app/docs/RELATO.md:4275] [app/docs/RELATO.md:673] [app/docs/RELATO.md:665] [app/docs/RELATO.md:679] [nao verificado]
- **proximo** — Após a baixa e a liberação dos arquivos, abrir cópia do HEAD e provar R1/R2 primeiro. Implementar o marcador pela fonte, rodar golden e matriz, medir a frota pela lavra ordinária e publicar a lista nominal e o contador. [CLAUDE.md:22] [CLAUDE.md:33] [app/docs/RELATO.md:4251] [app/docs/BACKLOG.md:2789] [app/docs/BACKLOG.md:2790]
- **antes** — Antes do pouso, conferir o DIFF com os demais fatos fixos, o hash da comp 10 e a situação da competência por empresa. Se a cura mover dia sem marcador ou abaixo do piso, parar com a tabela. O item 2 destrava com o item 1 no ar, pela relavratura ordinária. [app/docs/BACKLOG.md:2788] [app/docs/RELATO.md:4275] [app/ponto/management/commands/processar_cartorio.py:49] [nao verificado]

## 04/12 08:10 · sessao ad37d257c292 · ORFAS-FOLHA-E-ALARME · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code colher o texto do dossie e rodar o selo Django | onde: app/manage.py:11

LEI-AKITA: origem=app/chamados/management/commands/reconciliar_chamados.py:117, testemunha=app/chamados/reconciliador.py:1679, RED=app/chamados/tests/test_selo_universo_reconciliador.py:83, quem-mais-le=selo Django em app/chamados/tests/test_selo_universo_reconciliador.py:69, juizes novos=0, padrao=Single Writer Principle

O produtor emite `2026-08-14T12:00:02.123456+00:00 orfas reataveis (UNIVERSO, MEDIDA -- o reatar nao tem predicado seco): 1`. O formato tem seis casas fracionárias fixas e offset UTC `+00:00`. A contagem segue `perguntas_orfas_reatavies` e fica fora da soma que dispara `rc=2`. `app/chamados/management/commands/reconciliar_chamados.py:99`, `:117`, `:121`, `app/docs/GLOSSARIO.md:12`.

**RED-CERTO.** O teste congela o relógio do comando e o avança ao escrever a linha anterior à medida. Com Django e ORM simulados, passou na cura e falhou no HEAD e no mutante que retira somente `{emitida_em} ` do `stdout.write`. Nos dois vermelhos, a linha ainda trazia o total `1`, e a asserção falhou com `linha do universo sem carimbo UTC no formato esperado`. Um segundo mutante, que lê o relógio no início do comando, falhou por emitir `12:00:00.123456` em vez de `12:00:02.123456`. `app/chamados/tests/test_selo_universo_reconciliador.py:78`, `:80`, `:83`, `app/chamados/management/commands/reconciliar_chamados.py:118`.

**Censo em `app/` e `bin/`.**

- O selo Django era o único leitor direto encontrado. O regex antigo exigia `orfas reataveis` no início da linha e quebraria com o prefixo UTC. O selo acompanha o novo formato. `app/chamados/tests/test_selo_universo_reconciliador.py:69`.
- O cron encaminha a saída inteira a `reconciliador.log` por redirecionamento, que aceita o novo prefixo. `app/config/crons.py:395`, `:1921`.
- A busca em `bin/` por `orfas reataveis`, `reconciliador.log` e `reconciliar_chamados` retornou zero ocorrências. `gerar_estado.py` e `relato.sh` constam como leitores previstos para o pouso do instrumento. Leitores externos à cópia `[nao verificado]`. `app/docs/BACKLOG.md:2133`.

O texto do `r.md` está acima. O caminho do dossiê cai na regra `logs/` do `.gitignore` e está fora dos dois arquivos autorizados. A execução Django parou no import de `django.core`. A suíte real e a certificação seguem `[nao verificado]` para Code e opus. `.gitignore:53`, `app/manage.py:11`.

## 04/12 08:06 · sessao 88a06a09a8e3 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Opus integrar a porta direta e o ESTADO | onde: bin/suite.sh:773

A volta intermediária de três argumentos usa o SHA do mapa para selecionar por cobertura, inclui testes novos ou alterados e roda os selos da candidata antes de lançar o recorte. Quando a decisão pede `INTEIRA`, a chamada sem motivo registra a razão e a porta exige `--motivo`. Com motivo final explícito, o wrapper despacha a íntegra. `bin/volta_intermediaria.sh:37` · `bin/suite_impacto.py:165` · `bin/suite_impacto.py:219` · `bin/suite.sh:302`

1. **Porta direta.** `bin/suite.sh` e `bin/regua.sh` já contêm nomes da lista fechada. O `grep` integral exigido bloqueia a integração nesses arquivos. A chamada direta `--volta` ainda segue a seleção anterior, inclusive quando combinada com motivo final. `bin/suite.sh:228` · `bin/suite.sh:773` · `bin/regua.sh:130`
2. **ESTADO.** O leitor avulso passou com recibos sintéticos de pista3, pista e VM. A publicação e a coleta central de recibos ficam pendentes. O gerador do ESTADO já contém nomes fechados. Antes × depois real, noturna na pista3, replay dos cinco FAILs em Django e inteira final [nao verificado]. `bin/suite_impacto_estado.py:24` · `bin/tests/test_suite_impacto.py:327` · `bin/gerar_estado.py:6` · `app/docs/BACKLOG.md:1179`

### RED-CERTO

O selo inteiro deu **26 falhas na base, rc 1**, e **26 verdes na cura, rc 0**. Os **29 mutantes** devolveram **rc 1 por asserção**. O caso da chamada indireta executou o código da base com `trace` e gravou o mapa pelo escritor da cura. `bin/tests/test_suite_impacto.sh:4` · `bin/tests/test_suite_impacto.py:129` · `bin/suite_impacto_mapa.py:52`

| RED na base | Cura esperada | Mutante morto | Selo |
|---|---|---|---|
| Teste indireto ausente | Teste entra pelo mapa da base | Retirar vínculo; comparar candidata consigo mesma | `bin/tests/test_suite_impacto.py:129` |
| Recorte esperado ausente | Módulo alheio fica fora | Acrescentar todos os módulos do mapa | `bin/tests/test_suite_impacto.py:176` |
| Teste tocado ausente | Teste novo e teste alterado entram | Omitir `A`; omitir `M` | `bin/tests/test_suite_impacto.py:181`, `:187` |
| Template junto de Python sem decisão de inteira | `INTEIRA` com motivo `template` | Retirar classe template | `bin/tests/test_suite_impacto.py:191` |
| Python novo, apagado ou renomeado sem motivo próprio | `INTEIRA` com o motivo de cada classe | Retirar `A`, `D` ou `R`, individualmente | `bin/tests/test_suite_impacto.py:195`, `:199`, `:203` |
| Migration, settings, fixture, conftest e `bin/` sem motivo próprio | `INTEIRA` com o motivo de cada classe | Retirar cada classe, individualmente | `bin/tests/test_suite_impacto.py:207`, `:211`, `:215`, `:219`, `:223` |
| Casos de borda sem decisão esperada | 24 h ainda seleciona; 24 h + 1 s pede inteira | Trocar `>` por `>=`; remover teto | `bin/tests/test_suite_impacto.py:227`, `:231` |
| Universo incompleto e edição fora de função sem diagnóstico | Ambos pedem `INTEIRA` | Ignorar divergência na contagem; tratar edição fora do corpo como coberta | `bin/tests/test_suite_impacto.py:235`, `:240` |
| Via final do wrapper indisponível | Pre-opus e pouso saem inteiros; filtro é recusado | Repassar `--volta` em cada final; aceitar flags de recorte | `bin/tests/test_suite_impacto.py:273`, `:280`, `:287` |
| Bateria ausente ou sem diagnóstico | Selos da candidata antecedem a execução; vermelho, pasta ausente e zero selos barram | Pular bateria no recorte ou na inteira; usar selos da porta; engolir vermelho; retirar guarda de pasta ou de zero selos | `bin/tests/test_suite_impacto.py:273`, `:293`, `:298`, `:304`, `:311` |
| Medida ausente | `sem medida` sem recibos; janelas sintéticas dão 1,50 → 1,00 inteiras por pouso | Exibir zero sem dados; contar recorte como inteira | `bin/tests/test_suite_impacto.py:324`, `:327` |

### Arquivos e comandos

- **Volta:** `bin/volta_intermediaria.sh:13`, `bin/vizinhos_da_volta.py:27`, `bin/suite_impacto.py:165`, `bin/suite_impacto_host.sh:5`.
- **Mapa, replay e medida:** `bin/suite_impacto_mapa.py:88`, `bin/suite_impacto_contexto.py:11`, `bin/suite_impacto_runner.py:8`, `bin/suite_impacto_replay.py:26`, `bin/suite_impacto_estado.py:24`.
- **Selo:** `bin/tests/test_suite_impacto.sh:4`, `bin/tests/test_suite_impacto.py:129`.
- `bash bin/tests/test_suite_impacto.sh` rodou inteiro sobre a base extraída por `git show`, **rc 1**, e sobre a cura, **rc 0**. O executor temporário rodou o caso de cada mutante, **29 × rc 1**. `bin/tests/test_suite_impacto.sh:4`
- `bash bin/tests/test_volta_intermediaria_rc.sh` com Git dublê, **rc 0**. `bash bin/tests/test_pista_certifica.sh` e `bash bin/tests/test_labels_fonte_unica.sh`, ambos **rc 0**. O segundo avisou que o hook instalado estava ausente. `bin/tests/test_volta_intermediaria_rc.sh:23` · `bin/tests/test_pista_certifica.sh:185` · `bin/tests/test_labels_fonte_unica.sh:98`
- `python3 -B bin/suite_impacto_replay.py --ids` e `--patch`, ambos **rc 0**. `bash -n`, compilação Python em memória e `git diff --check`, **rc 0**. `except` adicionados **0**. `bin/suite_impacto_replay.py:70` · `bin/suite_impacto.py:22` · `bin/volta_intermediaria.sh:11`
- `test_suite_rota_pista.sh`, `test_suite_motivo.sh` e `test_suite_uma_vez_por_arvore.sh` inteiros [nao verificado]. Os roteiros criam repositórios ou gravam metadados Git. `bin/tests/test_suite_rota_pista.sh:38` · `bin/tests/test_suite_motivo.sh:193` · `bin/tests/test_suite_uma_vez_por_arvore.sh:19`

Resultado do `grep -nHF` com os 12 nomes sobre os 11 arquivos listados, incluindo os novos:

```text
grep rc=1
```

**0 linhas de correspondência.** As provas desta volta são locais. A certificação fica com o Code e o opus verificador. `bin/tests/test_suite_impacto.sh:4` · `CLAUDE.md:244`

LEI-AKITA: origem=bin/suite.sh:228, testemunha=app/docs/RELATO.md:651 e app/docs/PROMPTS.md:3471, RED=bin/tests/test_suite_impacto.py:129, quem-mais-le=bin/volta_intermediaria.sh:41 e bin/gerar_estado.py:320, juizes novos=0, padrao=fitness function (app/docs/PLANO-PADROES.md:57)

## 04/12 08:05 · sessao b8d15e09263c · DISJUNTOR-B3-TARDIO · leitura · origem=Code

RESUMO: achado 1 | proximo: colher dossie e aguardar ACORDA ja_c3e e V6-FURO-OUTPUT antes do opus | onde: bin/disjuntor.py:1542

## 1. Mapa do B3

**A lacuna está na entrada da reprovação no estado.** `_reprovacoes_finais()` lê os `agent-*.jsonl` da sessão indicada, identifica os `SubagentHandback` de leitura final e devolve cada `REPROVADO` por ocorrência (`agent_id`, `agent_id#2` etc.). O selo do handback já carrega o `timestamp` do harness. `decide_b3()` relê a fonte dentro da transação e acrescenta a ocorrência a `reprovados` sem comparar com um pouso nem calcular a latência. [bin/disjuntor.py:679](/home/ronald/codex_ws/16e1491e10cf849a0e3b9b6db8fa92caabdd8e75/bin/disjuntor.py:679) · `bin/disjuntor.py:707–744,1125–1162,1491–1514,1542–1567`

| Porta | Quando roda e o que faz |
|---|---|
| **Stop** | O hook do projeto chama `_disjuntor_contido()` quando chega à coleta dos avisos da borda. `julga_b3()` recebe o transcript e o relógio da chamada. Obra parada gera `AVISO` deduplicado pela borda. `.claude/settings.json:3–12` · `bin/hook_stop_fila1.py:1610–1632,1848–1887` |
| **PreToolUse** | Varre antes do `Bash` reconhecido como `git commit` ou `git merge`, antes da abertura de `Agent` verificador final com ID e antes da chamada de `codex_pergunta` como verificador com obra. No caminho do commit, a falta de confirmação da gravação gera `B3-NAO-GRAVOU`. `.claude/settings.json:62–71` · `bin/disjuntor.py:3270–3318,3370–3387` |
| **`commit-msg`** | Com `MERGE_HEAD`, chama `--merge-obra` com a mensagem e a árvore do índice. A decisão é feita **sem transcript**, sobre o estado persistido, a triagem e as provas de liberação. A porta exige `OBRA:` e, quando aplicável, `APROVA-DIFF`. Em mão única, `PARADA` dá rc 3 e `NAO SEI` dá rc 4. Mão dupla passa com `AVISO` depois das guardas iniciais. `bin/commit_msg.sh:19–41` · `bin/disjuntor.py:2064–2109,2142–2152` |
| **Cron** | A varredura está nas portas acima. O cron documentado da ACORDA e a publicação do ESTADO são caminhos distintos. O crontab ativo ficou **[nao verificado]** por falta de permissão de leitura. `app/docs/RELATO.md:137` · `bin/acorda.py:100` · `bin/gerar_estado.py:294–300` |

**No limiar**, a primeira reprovação final ou a terceira volta Codex triada `PROCEDENTE` arma `disparado`, fotografa o topo e anuncia `DISJUNTOR … obra PARADA` após gravar o estado. O recado ainda fala em negar novas voltas, embora os ramos atuais de abertura continuem a varrer e deixem a trava do B3 para o merge. As liberações existentes e o `AVISO` de mão dupla operam por outros critérios. Nenhum desses ramos identifica coleta posterior ao pouso. `bin/disjuntor.py:145–147,1065–1095,1575–1588,1592–1648,2088–2109,3296–3318`

**Fonte proposta para o pouso:** histórico de primeiro pai da `main` viva, com identidade exata, SHA e `%ct` do pouso efetivo. Reaproveitar a regra de `POUSO` / `RE-POUSO` / revert da ACORDA quando ela pousar, com uma leitura da referência explícita da `main`. O `OBRA:` identifica a obra, mas também aparece em commits de raia. `_tree_da_obra()` usa `git log --all` para provar o vínculo árvore–obra. O RELATO corrobora o ato e o `APROVA-DIFF` autoriza o diff antes do commit. A prova de pouso vem da integração no histórico da principal. `bin/disjuntor.py:1290–1332,2082–2087,2158–2171` · `/home/ronald/wt-acorda-c3e-071346/bin/rc_sem_colher.py:310–341` · `/home/ronald/verpouso.py:22–54`

**O caso histórico exige um controle próprio.** `935c8d96` é um merge da principal com assunto legado `MOTOR-LE-O-TURNO-INSTRUMENTO pousa (…)`, sem trailer `OBRA:`. O `%cI` conferido no Git é **18:49:24** e a trilha registra o disparo às **18:49:54**. São **30 s do pouso ao disparo**. A latência da varredura começa no handback reprovado, cujo segundo exato ficou **[nao verificado]**. A regra de assunto da ACORDA não reconhece esse formato legado. `app/docs/BACKLOG.md:2446` · `app/docs/RELATO.md:6856,6861` · `logs/sessao/disjuntor.log:69–72` · `/home/ronald/wt-acorda-c3e-071346/bin/rc_sem_colher.py:155–157,310–324`

## 2. Censo de escritores e leitores

| Fonte ou estado | Escritores | Leitores do B3 e consumidores |
|---|---|---|
| **Transcripts e `*.meta.json` dos subagentes** | Harness grava papel, modelo, handback e relógio. `bin/disjuntor.py:454–458,679–688,1113–1122` | `_reprovacoes_finais()`, `_veredito_e_obra()` e `_selo_do_handback()`. Meta ilegível conta contra quando o handback final é legível. `bin/disjuntor.py:707–744,1125–1156` |
| **`logs/sessao/disjuntor_estado.json` e `.lock`** | `_com_estado()` persiste com `flock` e `os.replace`. `decide_b3()` escreve contagens, histórico, disparo, fotografia e solta. `_rearma_sob()` arquiva ocorrências e reseta a trava. A triagem atualiza `b3_triagem_linhas`. `bin/disjuntor.py:356–407,1386–1436,1509–1643,1863–1905` | Stop e PreToolUse via `julga_b3()`; merge via `estado_b3()` / `estados_b3()`; `_candidata_solta()` e merge leem o histórico de árvores. O ESTADO lê os campos separados de final sem obra. `bin/hook_stop_fila1.py:1624–1632` · `bin/disjuntor.py:1677–1722,1750–1803,2103–2152,3654–3699` |
| **`logs/codex/triagem.log`** | `--triagem` / `_triagem_sob_trava()` acrescenta sob a trava do estado, usando o `.id` que o wrapper emite para a resposta. `bin/codex_pergunta.sh:1071` · `bin/disjuntor.py:1353–1402,3844–3847` | `_triagens()` é chamada pela decisão, pelo rearme e pelo próprio escritor. O último veredito da volta manda. Trilha truncada ou ilegível dá `NAO SEI`. `bin/disjuntor.py:1405–1441,1524–1529,1866–1871` |
| **`logs/sessao/disjuntor.log`** | `trilha()` escreve `B3-GRAVA`, `DISJUNTOR`, `LIBERA`, `REARMA`, `AVISO` e `FALHA` pelos pontos de decisão. `B3-GRAVA` identifica a chamada e sai após gravação do estado. `bin/disjuntor.py:214–222,1560–1584,1645–1665,1892–1899,2094–2097` | `ler()` / `linha()`, CLI `--linha` e `gerar_estado.py` publicam os contadores. `verpouso.py` lê `DISJUNTOR B3` e `REARMA B3` para sua medida. `bin/disjuntor.py:3445–3486,3748–3766,3832–3837` · `bin/gerar_estado.py:294–300` · `/home/ronald/verpouso.py:123–145` |
| **`logs/hook_stop_borda.tsv`, `.lock` e `logs/hook_stop_fila1.log`** | `_avisos_por_borda()` coordena `_borda_grava()` e `_trilha()`. Confirma a impressão do aviso depois da linha gravada. `bin/hook_stop_fila1.py:33,139,985–993,1044–1097,1869–1886` | O Stop seguinte lê `_borda_le()` e compara tipo, obra e impressão do recado, incluindo o par `(n, nc)`. O TSV guarda a deduplicação do aviso. `bin/hook_stop_fila1.py:1030–1041,1079–1095,1624–1632` |
| **Topo do `app/docs/RELATO.md`** | A condução registra o `PAREI: !` ou a pergunta quando o caso pede. O disparo em si escreve na trilha. No rearme, `_responde_parei_b3()` usa a porta de escrita do RELATO para marcar o `PAREI` correspondente `RESPONDIDA` após gravar o estado. `app/docs/RELATO.md:798` · `bin/disjuntor.py:1575–1585,1817–1860,1888–1905` · `app/core/esteira_vigia.py:846–848,915–925` | O B3 lê `DESENHO` e `RESPONDIDA` por `_topo_consistente()`. Stop, `rc_sem_colher`, alarme de sessão ociosa e handoff leem o topo para seus próprios efeitos de espera e diagnóstico. `bin/disjuntor.py:995–1042,1590–1637,1689–1716` · `bin/hook_stop_fila1.py:1651–1665` · `bin/rc_sem_colher.py:280–288` · `bin/alarme_sessao_ociosa.py:119–149` · `bin/handoff_sessao.sh:94–132` |

## 3. Selos existentes e RED faltantes

- **`test_disjuntor.sh`** cobre uma reprovação final, limiar e migração, aviso no Stop, liberação/rearme, topo inválido ou antigo, atomicidade e ordem dos anúncios. Também cobre três voltas Codex, triagem defeituosa, final sem obra e `commit-msg` real com casos mão única e mão dupla. `bin/tests/test_disjuntor.sh:310–439,756–1187,1218–1363,1449–1588,1620–1647`
- **Selos vizinhos:** `test_b3_solta_sozinho.sh` cobre `ACHADO`, `DESENHO` respondido, amarra à árvore, concorrência, rearme/PAREI e autoria do `B3-GRAVA`. `test_hook_stop_borda.sh` cobre mudança do par `(n, nc)` e deduplicação. `test_mao_unica.sh` cobre o efeito do diff do merge, inclusive índice alternativo. `test_wrapper2_lista_fechada.sh` cobre o recibo de aprovação. `bin/tests/test_b3_solta_sozinho.sh:131–261,379–459,508–554,923–1028,1267–1348` · `bin/tests/test_hook_stop_borda.sh:228–268` · `bin/tests/test_mao_unica.sh:153–205` · `bin/tests/test_wrapper2_lista_fechada.sh:115–172`
- **RED A — alarme sem trava.** Num repo de teste, handback reprovado em `t=100`, pouso comprovado na principal em `t=160`, primeira coleta em `t=190`. Exigir um `ALARME B3` com obra, ocorrência, chamada e SHA do pouso, confirmação de gravação no PreToolUse, ausência de `obra PARADA` na trilha e nenhuma trava nova no estado ou no topo. Conferir a porta de merge **mão única**, para o bypass de mão dupla não mascarar o defeito. Controles: `OBRA:` só na raia, pouso de outra obra, revert, obra ainda aberta e uma parada independente que deve continuar valendo. Incluir a forma legada de `935c8d96`. `app/docs/BACKLOG.md:2446` · `bin/disjuntor.py:1542–1588,2064–2109` · `bin/tests/test_disjuntor.sh:1344–1363`
- **RED B — latência registrada.** Na mesma fixture, exigir `latencia_s=90`, derivada de `190 − 100`. A distância do pouso vale `30 s` e serve de controle. Revarrer a mesma ocorrência pelo outro hook e exigir uma só amostra, mantendo o instante da primeira coleta gravada. Cobrir timestamp ausente ou futuro com latência indisponível e falha de gravação sem recibo positivo. `bin/disjuntor.py:679–689,1159–1170,1479–1487,1645–1665,3284–3289`

A cobertura acima foi conferida por leitura. Os resultados de execução nesta rodada ficam **[nao verificado]**. O selo cria diretório temporário, e o caso integrado cria um repo e commits. `bin/tests/test_disjuntor.sh:237,1344–1363`

## 4. Arquivos em comum e ordem segura

**ACORDA ja_c3e → V6-FURO-OUTPUT → DISJUNTOR-B3-TARDIO.** Colher a inteira da ACORDA, recompor sobre a `main`, validar e pousar. Depois, abrir a V6 sobre o novo HEAD e pousá-la antes de abrir a cópia do B3. A ACORDA toca `bin/disjuntor.py`, `bin/rc_sem_colher.py` e `bin/acorda.py`. A V6 declara `bin/disjuntor.py` e `bin/tests/test_disjuntor.sh`, os dois arquivos mínimos propostos para este B3. A `ja_c3e` não contém `eaa6b984e` por ancestralidade, enquanto o hash do dossiê contém. Na recomposição, conferir explicitamente a solta por `DESENHO` respondido da B3-POR-EFEITO. `app/docs/RELATO.md:666–670` · `app/docs/BACKLOG.md:2346,2354` · `logs/LIMBO-0412-0058/reconcilia/r.md:16–18,31–34` · `logs/DISJUNTOR-B3-TARDIO/PROXIMO.md:4–6`

**Outra reserva já anotada:** LEIS-NA-VOLTA c3 também aponta `bin/disjuntor.py` depois da ACORDA. Conferir a reserva no despacho e serializar se a c3 já tiver assumido o arquivo. Sua posição relativa à V6 fica **[nao verificado]**. `app/docs/RELATO.md:580,609,765` · `logs/LEIS-NA-VOLTA/PROXIMO.md:1`

## 5. BRIEF para o opus construtor

- **ARQUIVOS** — `bin/disjuntor.py` e `bin/tests/test_disjuntor.sh`. Conferir na base recomposta se a prova Git de pouso pode ser compartilhada com a ACORDA. Se compartilhar exigir mudança em `bin/rc_sem_colher.py`, declarar o arquivo e rodar também seu selo. PETREA inclui o disjuntor e o selo que o nomeia. Construção e revisão final completa são do opus. `bin/codex_pergunta.sh:281–287` · `CLAUDE.md:239–246` · `/home/ronald/wt-acorda-c3e-071346/bin/rc_sem_colher.py:310–341`
- **Contrato proposto** — Na entrada de uma ocorrência inédita em `decide_b3()`, reconhecer como tardia a coleta posterior ao pouso comprovado da volta a que pertence. Para o caso motivador, usar `handback ≤ pouso < coleta`. Uma reprovação de volta nova segue o caminho ativo. Prova ausente ou inconclusiva segue a decisão atual. Gravar a ocorrência tardia e sua medida pelo escritor do estado, com sua trilha de `ALARME`. Conservar a identidade da reprovação sem adicioná-la à contagem ativa ou ao histórico que veta uma árvore. Usar o `agora` da borda e o timestamp do handback. Tratar relógio inválido como medida indisponível. `app/docs/BACKLOG.md:2446` · `bin/disjuntor.py:679–689,1231–1245,1473–1487,1542–1588,1645–1665` · `app/docs/LEIS.md:150`
- **RED e mutantes** — Fazer A e B falharem na base e passarem na cura. Mutante A devolve a ocorrência tardia ao caminho que arma `disparado`. Mutante B troca o timestamp do handback pelo `%ct` do pouso, produzindo `30` onde o selo exige `90`. O controle de revarredura deve derrubar uma duplicação ou recálculo da primeira medida. Selos vizinhos, inteira da árvore recomposta e opus final com `APROVA-DIFF` do diff de pouso. `CLAUDE.md:22–23,57–64,239–246` · `bin/disjuntor.py:1575–1588,2158–2171`
- **PROIBIDO try/except novo.** Proibido cron novo para esta cura, segundo juiz de pouso, `git log --all` como prova de integração, rearme automático de parada preexistente, backfill do estado e mudança de limiar ou de regra de liberação nesta fatia. A prova Git deve ter prazo e ficar fora da trava do estado. `logs/DISJUNTOR-B3-TARDIO/DOSSIE/q.md:15` · `app/docs/LEIS.md:59–65,137` · `bin/disjuntor.py:1181–1198,1463–1466,1592–1637,1850–1854`

## 6. Perguntas de lei — 0, abre

**DECIDIDO PELA LEI da obra** — A coleta tardia da reprovação da volta pousada vira alarme, com latência registrada. A fonte Git, a unidade em segundos e os controles de fronteira são decisões técnicas propostas neste dossiê. A abertura de construção aguarda os arquivos em comum. `app/docs/BACKLOG.md:2446` · `CLAUDE.md:177–187` · `.claude/skills/paradas-e-avais/SKILL.md:35–41`

- **SIMPLIFICA-V3 / PARADA 4 e B3-POR-EFEITO** — não responde porque regulam a porta do merge e a liberação de uma obra já armada. `app/docs/CORTES.md:635–637` · `.claude/skills/paradas-e-avais/SKILL.md:20–34` · `app/docs/BACKLOG.md:2354`
- **ACORDA-SEM-LACO, item b** — não responde porque o fim da obra ali delimita alertas da ACORDA. O `PROXIMO.md` terminal faz parte desse contrato local. `logs/CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA/ja_c3d/aval_acorda_sem_laco_0412_0700.txt:1` · `/home/ronald/wt-acorda-c3e-071346/bin/rc_sem_colher.py:327–341`
- **Juiz único, escritor único, L-001/L-002/L-007/L-111** — não responde porque fixa onde decidir, escrever e ler, sem definir o evento de pouso nem os relógios da latência. **L-003/L-128** orientam a medição na fonte e o relógio injetado. `app/docs/LEIS.md:59–65,137,150` · `app/docs/GLOSSARIO.md:20`
- **Célula soberana e lâmpada 4a** — não responde porque as regras de dia, marcos e sinal de domínio não definem integração Git ou coleta de handback. **L-117** disciplina quando subir uma lei nova. O contrato de `DISJUNTOR-B3-TARDIO` já dá a decisão material. `app/docs/LEIS.md:71,138` · `app/docs/CORTES.md:423,649` · `bin/disjuntor.py:149` · `app/docs/BACKLOG.md:2446`

## 7. PROXIMO proposto

**estado** `DOSSIE entregue, construção em espera` / **quem** `sessão colhe → opus construtor` / **travada por** `pousos da ACORDA ja_c3e e da V6-FURO-OUTPUT, com conferência da reserva LEIS-NA-VOLTA c3` / **proximo** `colher dossiê e abrir cópia do HEAD resultante para RED A/B` / **antes** `LIMBO 04/12 marcou ENTRA; reconferir B3-POR-EFEITO na árvore recomposta`. `logs/DISJUNTOR-B3-TARDIO/PROXIMO.md:2–6` · `logs/LIMBO-0412-0058/reconcilia/r.md:18,31–34` · `app/docs/BACKLOG.md:2354`

## 04/12 07:59 · sessao c304fb010a1d · INTERVALO-SEM-PREVISTO · leitura · origem=Code

RESUMO: achado | proximo: abrir construtor da cura na regeneração, com 0 perguntas de lei | onde: app/docs/BACKLOG.md:2775

## 1. O que mudou desde a l1

Conferi a cópia `a432357c7f75cf080fbf32da2345240105b1e97f`. O repositório registra o pouso da E4C-F5-82-FALTA em `c28aaafc6`. A cópia veio sem metadados Git, então o “antes” abaixo vem da l1 e do histórico registrado no código. O diff exato contra o pai do merge está [nao verificado]. `app/docs/RELATO.md:638–641`

| Ponto | Antes | Agora na cópia |
|---|---|---|
| Eleição da disputa e pedido de correção | A API elegia por conta própria. O botão web olhava o cartão inteiro e o POST web podia reabrir sem a guarda da API. `app/docs/RELATO.md:62,81` | Web e API elegem pelo chamado. A D1 aplica a disponibilidade às perguntas da disputa eleita, relê sob a trava e só então chama `reabrir_para_correcao`. As duas cascas traduzem a decisão da mesma porta. `app/chamados/services/fio.py:120–181,297–348,525–530` · `app/chamados/models.py:2593–2622,2662–2705` · `app/api/views.py:1022–1027,1169,2729–2737` · `app/chamados/views.py:1332–1341` |
| Nascimento de perguntas | A l1 apontava duas chamadas no emissor e outras duas nas declarações. O repasse legado de `intervalo_ausente` usava o contexto. `l1/r.md`, seção 1 [nao verificado quanto à numeração do anexo] | As quatro chamadas continuam nos mesmos sítios. O ramo legado ainda deriva motivo e dia de `contexto_json['marcos_faltantes']`. A fábrica e o repasse de `batida_ausente` com marco nomeado continuam lendo a ata. `app/chamados/services/disputa_emissao.py:453,851,1149–1192` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/fabrica_da_celula.py:52–74` |
| Juiz de vida e retenção | A l1 citava `pergunta_viva` em `juizes.py:911`, o gate do chamado em `models.py:429–450` e a tentativa do cartório por marco extinto em `cartorio.py:1600–1617`. | O C6 continua sustentando o fio. Marco ausente devolve `None` no leitor da lâmpada, e o dia `cobrado` ainda pode manter a pergunta viva. O cartório tenta reconciliar o chamado de marcos extintos e o gate veta se sobra pergunta viva sem destino para reatar. O retentor lê o veredito lavrado. `app/chamados/juizes.py:919,987–1028,1563–1582,1624–1637` · `app/chamados/models.py:437–458` · `app/ponto/services/cartorio.py:1601–1618` · `app/folha/export.py:1366–1373` |
| Encerramento pela tela | A l1 encontrou `admin_encerra` sem botão e descreveu o fecho da disputa inteira. `app/docs/RELATO.md:17232` | A **C7** entregou a tela **Disputas**, com seleção por pergunta e motivo obrigatório. A disputa só fecha quando o restante permite. O re-pouso está registrado. Disponibilidade das duas perguntas do #40588 hoje [nao verificado]. `app/docs/RELATO.md:1066` · `app/templates/chamados/fio_colaborador.html:12` · `app/templates/chamados/disputa_admin.html:13–35` · `app/chamados/views_disputa_admin.py:38–77` · `app/chamados/models.py:2112–2118,2344–2355` |

**A correção de rumo da l1 é na regeneração.** No #40588, o registro da sonda põe a emissão das #61520/#61521 às 12:36, com 11:00/12:00 no DNA, e a regeneração às 12:42, já sem pausa. O desvio do repasse legado continua visível no código, mas o registro do caso aponta para `ORFA-DE-REGENERACAO`. O ramo exato que inseriu essas perguntas está [nao verificado]. `app/docs/RELATO.md:17244` · `app/docs/BACKLOG.md:2775` · `app/chamados/services/disputa_emissao.py:1149–1175`

Nos #41733 e #42642, as quatro emissões antecedem a regeneração. O DNA anterior mostra pausa 12:00–13:00 e o atual mostra 07:00–19:00, 720 min previstos e zero marcos faltantes. A fábrica pela ata é compatível com os horários registrados. O caminho executado está [nao verificado]. A sonda conta **66 perguntas abertas** em dias de cadastro indenizável, **26 na comp. 11**, **0 sem dia** e **27 sem escala**. O total de órfãs comprovadas dentro dessas 66 está [nao verificado]. `DADO RASPADO:3–12` · `app/docs/RELATO.md:1044` · `app/chamados/services/fabrica_da_celula.py:35–74`

## 2. Brief do construtor

**Padrão — `Single Source of Truth / Aggregate Root` e `Single Writer Principle`.** A célula soberana fornece o previsto, a ata fornece o estado dos marcos e as portas atuais registram a retratação e o fecho. `app/docs/GLOSSARIO.md:11–12` · `CLAUDE.md:124–133` · `app/docs/BACKLOG.md:836,2775`

**Arquivos propostos**

- `app/ponto/portas/celula.py` — aproveitar o `EventoCelula` existente para os dias efetivamente reescritos. Cobrir a regeneração em frota e o caso em que a impressão do cartório fica estável. O evento deve levar à leitura de uma ata coerente com o DNA atual. `app/ponto/portas/celula.py:163–168,297–327,468–480,542–554,998–1019` · `app/docs/RELATO.md:2085`
- `app/chamados/reconciliador.py` e `app/ponto/services/lastro.py` — no consumidor existente, reler sob a trava a pergunta, seu dia de turno, a âncora e a célula. Para a fatia sem pausa, aposentar apenas perguntas mudas de intervalo cujo fundamento a reescrita retirou. Usar `periodos_do_dia` para conferir DNA e ata, `marcos_inexistentes` para a cobrança nomeada e o carimbo de identidade `motivo_retratado`, com decisão de retratação por pergunta. Depois, passar pelo `reconciliar` e pela relavra do cartório. Consumir `orfa_regeneracao` por `retirar_contexto` após o tratamento, preservando a trilha. A marca de contexto ajuda quando existe. Para perguntas sem esse contexto, a prova vem da reescrita do dia e dos papéis da célula. Ata inconclusiva, âncora ambígua e resposta sem veredito ficam nas guardas existentes. `app/chamados/reconciliador.py:1525–1546,1572–1602` · `app/ponto/juiz_batida.py:153–209,230–253` · `app/ponto/services/lastro.py:98–115,364–409` · `app/chamados/models.py:437–458,2453–2469,3751–3785` · `app/chamados/services/contexto.py:108–128`
- `app/chamados/tests/test_e2_celula_regenerada_reavalia.py` e `app/escala/tests/test_cobranca_orfa_regeneracao.py` — ensaiar pela porta real e pelo consumidor existente. Esses caminhos ficam fora de `models/` e da lista fechada do wrapper. O brief usa as portas e a infraestrutura atuais, sem `try/except`, instrumento ou lei novos. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:69–72,124–150` · `app/ponto/management/commands/gerar_celulas.py:232–238` · `bin/codex_pergunta.sh:810`

**REDs propostos, com controle e mutantes**

| Caso | Cadastro, batidas e resposta esperada | Mutante que o teste mata | [nao verificado]
|---|---|---|
| **R1 — #40588** | Fixture 12×36 que perde a pausa 11:00–12:00. Batidas E07:00/S19:00. A nova célula vale **720 min previstos e 720 realizados**. As duas perguntas mudas saem com trilha, o chamado passa pelo gate e, sem outro protesto, o dia sai de `espelho_cobrado`. Rodar de novo produz a mesma situação e uma só retratação por pergunta. `app/docs/RELATO.md:17244` · `app/ponto/services/cartorio.py:1601–1618` · `app/folha/export.py:1366–1373` | Só limpar `orfa_regeneracao` ou só tentar fechar o chamado, deixando o fio vivo. `app/chamados/services/contexto.py:108–128` · `app/chamados/models.py:437–458` |
| **R2 — #41733/#42642** | Fixture 12×36 com `intervalo_indenizavel=True`, pausa anterior 12:00–13:00 e repasse legado ausente. Após regenerar sem pausa, E07:00/S19:00 dão **720 previstos e 720 realizados** de jornada. As perguntas mudas do DNA anterior saem, inclusive no caminho de frota. As rubricas seguem a apuração existente. `DADO RASPADO:3–9` · `app/ponto/portas/celula.py:452–467,531–554` · `app/docs/LEIS.md:79–81` | Exigir categoria ou marca do repasse para tratar a pergunta, usar a flag como prova de pausa ou pular o evento com `recalculo=False`. `app/chamados/services/disputa_emissao.py:1149–1168` · `app/escala/services/regeneracao.py:141–155` · `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:137–158` |
| **R3 — controle de escopo** | No mesmo fio, outro dia 07:00–19:00 conserva pausa 12:00–13:00. E07:00/S12:00/S19:00 deixam a volta sem lastro. O previsto é **660 min** e a pergunta desse dia continua com fundamento. Incluir uma resposta sem veredito no fio para provar a guarda. `app/chamados/services/declaracao_texto.py:43–58,122–144` · `app/chamados/juizes.py:1514–1548` · `app/docs/BACKLOG.md:2076` | Retirar por motivo na disputa inteira, ou encerrar a respondida junto com as mudas. `app/chamados/models.py:2453–2469` · `app/chamados/juizes.py:1536–1548` |
| **R4 — prova insuficiente e competência protegida** | Fixture 07:00–19:00, E07:00/S19:00, **720 min no cadastro**. Com ata ausente ou desalinhada, a ausência da pausa fica sem prova para o ato. Em competência trancada, o C6 tira a pergunta da fila por leitura. Nos dois braços, a pergunta conserva seu histórico e a trilha ganha zero retratações. `app/ponto/juiz_batida.py:199–209,230–240` · `app/chamados/juizes.py:1031–1042,1518–1526` | Tratar ata vazia como prova de extinção ou persistir o silêncio da tranca. `app/ponto/services/lastro.py:98–115` · `app/chamados/reconciliador.py:801–808` |

**Quem mais lê, pelas funções reais**

- `marcos_inexistentes` tem duas chamadas de produção na cópia, `_julgar_colab_corpo` no cartório e `ChamadoColaborador.premissa_regularizada` na guarda de reabertura. `retirar_contexto` já é chamado em dois pontos de `_relavrar_orfa`. O cron de `reconciliar_grade` roda sem `--apply`. `app/ponto/services/cartorio.py:1604–1606` · `app/chamados/models.py:1354–1366` · `app/ponto/management/commands/reconciliar_grade.py:449–474` · `app/config/crons.py:462`
- `periodos_do_dia` alimenta `_jornada_que_mente` no cadastro, `papel_por_minuto_da_ata` nos turnos, `_periodos_pelo_marco` no motor e `_furo_so_da_pausa` na folha. `app/escala/services/cadastro_realidade.py:300` · `app/ponto/turnos.py:1633` · `app/ponto/motor_calculo_v2.py:643` · `app/folha/export.py:1274`
- `motivos_retencao_celula` alimenta `classificar_export` via `motivos_retencao_espelho`, o Retrato via `_dias_que_retem`, a prévia via `_cobre_a_retencao` e o vigia de pausa via `censo`. A prova de ponta usa essa função real antes e depois da relavra. `app/folha/export.py:1086,1437–1443` · `app/folha/fora_da_folha.py:115–122` · `app/folha/previa.py:150–171` · `app/folha/services/vigia_pausa.py:100–125`

**Perguntas de lei**

0. **Abre.** O corte já manda a regeneração levar o lastro ao fecho da cobrança extinta, com trilha. A fatia usa a célula atual e preserva o que ainda tem fundamento. O estoque inteiro das 66 e casos com identidade ambígua ficam [nao verificado]. `app/docs/BACKLOG.md:836,2076,2775,2779` · `app/chamados/services/declaracao_texto.py:49–58`

## 3. Mão única e DINHEIRO

**MÃO ÚNICA.** O diff proposto toca `ponto/` e a lavra da célula, que alimenta a retenção da folha. O rito pede RED-CERTO com mutantes, censo, suíte verde e revisão final. `CLAUDE.md:155–164` · `bin/mao_unica.py:22–25` · `app/folha/export.py:1366–1373`

**DINHEIRO item 1.** Para apply em competência não exportada, a redação-base pede reversão em `logs/` por colaborador, integridade da exportada provada por hash antes/depois e prova **da frota** no `RELATO` depois, no mesmo marco. O corte posterior **ESPELHO-ONLINE** retira a reversão prévia e o DIFF antecipado como portões do apply. A lista do que mudou sai no ato para a Pauta DP, sem TXT de reposição, e a volta é por `git revert`. A competência guardada segue o item 2. Para esta fatia, a prova deve mostrar quais dias e linhas saíram da retenção e quais rubricas se moveram. Resultado de frota, hashes e impacto financeiro [nao verificado]. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39` · `app/docs/CORTES.md:662`

## 04/12 07:58 · sessao 567697aee487 · ORFAS-FOLHA-E-ALARME · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: separar o produtor da VIGIA e corrigir a prova na projeção do RELATO | onde: app/docs/RELATO.md:18864

### Estado vivo no hash `a432357c7f75cf080fbf32da2345240105b1e97f`

| Item | Estado |
|---|---|
| **1 — Sonda do TXT 11** | **Concluído como leitura.** A `sonda3` terminou com `rc=0`. Mediu 1.895 perguntas, 189 colaboradores, 653 células e 12 perguntas sem FK. Das 653 células, 337 retinham o colaborador inteiro por `furo_espelho`: 286 na empresa 2, de 73 colaboradores, e 51 na empresa 3, de 15 colaboradores. Efeito direto em horas e rubricas: zero nas três empresas. O contrafactual de fechar as perguntas e a inclusão na tabela única ficam [nao verificado]. `3545ebc07` contém o registro da sonda no RELATO e é o pouso de **CODIGO-DOMINIO-VALIDO**. [sonda3.rc:1](/home/ronald/saas-hasner/logs/ORFAS-VOLTOU/retoma/sonda3.rc:1), [sonda3.out:9](/home/ronald/saas-hasner/logs/ORFAS-VOLTOU/retoma/sonda3.out:9), `app/docs/RELATO.md:16569`, `app/docs/RELATO.md:16965–16967`. |
| **2 — VIGIA no ESTADO e no RELATO** | **Parado por ordem. A c4 ficou na worktree.** Conferi a ancestralidade do hash pedido: c2 `764562ff8`, c3 `69566b384`, c4 `6fb9f0426`, c5 `4a1735738` e c6 `4a26e0917` estão fora dela. A c4 ainda aceitava `3735` antigo quando o `mtime` era renovado e divergia entre as duas páginas. A c5 carimbou o total na origem e a c6 separou a medida do aviso de disponibilidade. Restaram **dois bloqueios**: produto e instrumento no mesmo pouso, e a projeção deslocando `PROVA:` para fora da janela do verificador. `app/docs/RELATO.md:18814–18864`, [c4/ver2/r.md:9](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c4/ver2/r.md:9), [c6/ver1/r.md:8](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:8), [c6/ver1/r.md:21](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:21), [VIGIA/PROXIMO.md:1](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/PROXIMO.md:1). |
| **3 — 17 sem porta** | **Registro entregue e cura estrutural no ar.** O aval pedia pôr as 17 na RAIZ. A linha entrou em `279aac9443`. A RAIZ c9 `66008373a` pousou em `7313080f5`, ancestral do hash pedido, com deploy `rc=0`. As cinco com disputa fechada só entram na DESLIGADO quando a pergunta segura o chamado-alvo. O cruzamento nominal e a baixa das 17 em produção ficam [nao verificado]. [Aval literal:1](/home/ronald/saas-hasner/logs/AVAIS-1515/ORFAS-FOLHA-E-ALARME-2711-1200.txt:1), `app/docs/BACKLOG.md:848`, `app/docs/BACKLOG.md:2120`, `app/docs/BACKLOG.md:2290`, `app/docs/RELATO.md:18976–18977`, [i23/r.md:21](/home/ronald/saas-hasner/logs/ORFAS-VOLTOU/i23/r.md:21). |

O marcador do hash ainda lista a obra na **0950**. A **1150** herda a ordem, e a decisão das 06:30 mantém os itens nas obras donas. `ORFAS-VOLTOU` e `DIFF-TXT11-OBRAS` foram encerradas como fatias do `INVENTARIO-PELA-REGRA`. Depois do hash, `16e1491e1` registrou **o dossiê de leitura** em voo e o `PROXIMO.md` operacional passou a pedir sua colheita. `app/docs/BACKLOG.md:8–9`, `app/docs/BACKLOG.md:1963–1964`, `app/docs/RELATO.md:75–76`, `app/docs/RELATO.md:470`, `app/docs/RELATO.md:614`, `16e1491e1:app/docs/RELATO.md:677`, [ORFAS-FOLHA-E-ALARME/PROXIMO.md:2](/home/ronald/saas-hasner/logs/ORFAS-FOLHA-E-ALARME/PROXIMO.md:2).

### Mapa curto e censo do que falta

| Trecho | Escritor → leitores |
|---|---|
| **Universo e total** | `perguntas_orfas_reatavies` seleciona perguntas sem destino, sem materialização, de motivo elegível e com disputa aberta. `reconciliar_perguntas_orfas_colab` lê a seleção para tratar. `Command.handle` lê a mesma seleção, soma e escreve o total em stdout, ainda sem carimbo no hash pedido. O selo Django lê a linha emitida. O total fica fora da soma que dá `rc=2`. `app/chamados/reconciliador.py:1679–1720`, `app/chamados/management/commands/reconciliar_chamados.py:97–124`, `app/chamados/tests/test_selo_universo_reconciliador.py:65–75`. |
| **Agenda e log** | `C()` declara `*/15` e `linhas()` monta o redirecionamento para `logs/reconciliador.log`. Na c6, `_linha_log` lê o total e o carimbo da rodada, `_penultimo_disparo` lê `CRONS`, e `linha` devolve a frase ou `nao sei` com motivo. `3735` foi a leitura registrada às 11:00. Meta oficial [nao verificado]. `app/config/crons.py:395`, `app/config/crons.py:1905–1921`, [c6/diff.patch:581](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/diff.patch:581), [i23/r.md:5](/home/ronald/saas-hasner/logs/ORFAS-VOLTOU/i23/r.md:5). |
| **Projeção e publicação** | Na c6, `projetar_relato` grava o RELATO temporário e entrega a mesma frase a `gerar`, que grava o ESTADO. `relato.sh` coordena a publicação e `raspar_publico.main` escreve as páginas públicas. `afirmacoes` exige `PROVA:` nas seis linhas seguintes ao ato. Na reprodução, a origem passou com a prova na linha 8 e a projeção falhou ao deslocá-la para a 11. `bin/gerar_estado.py:178`, `bin/relato.sh:65–67`, `bin/relato.sh:125–130`, `bin/raspar_publico.py:19–40`, `bin/relato_afirma_com_prova.py:30–50`, [c6/ver1/r.md:21](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:21). |

### Arquivos da c7

- **Primeiro pouso, produtor:** `app/chamados/management/commands/reconciliar_chamados.py:115` e `app/chamados/tests/test_selo_universo_reconciliador.py:73`. Carimbo UTC na emissão e selo Django do formato. [c6/diff.patch:1](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/diff.patch:1).
- **Segundo pouso, instrumento:** `bin/gerar_estado.py:178`, `bin/relato.sh:65`, `bin/disco_estado.py:413` e os dois arquivos da cópia c6, `bin/vigia_orfas_estado.py` e `bin/tests/test_vigia_orfas_no_estado.sh`. O teste de host deve reproduzir a prova deslocada e conferir a mesma frase com janela curta ou sem cópia pública. O perímetro da c6 cabe ao Codex pela lista fechada vigente. [c6/diff.patch:37](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/diff.patch:37), [c6/ver1/r.md:7](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:7), `bin/codex_pergunta.sh:282–287`, `CLAUDE.md:239–246`.

### Perguntas de lei

**0 (abre quanto à lei).** As duas pendências da c7 têm regra escrita. `CLAUDE.md:177–187`, `app/docs/RELATO.md:18864`.

- **L-105 e L-107** determinam pousos próprios, com produto primeiro e merge e deploy no mesmo ato. `app/docs/LEIS.md:131`, `app/docs/LEIS.md:133`.
- **L-116 e PARADA 5** exigem prova ao lado do ato e deixam o encaixe a cargo do Code. A janela de seis linhas já é aplicada pelo verificador real. `app/docs/LEIS.md:152`, `.claude/skills/paradas-e-avais/SKILL.md:35–41`, `bin/relato_afirma_com_prova.py:33–50`.
- **L-060, L-061, LEI-AKITA 1/2/7/8 e L-128** sustentam fonte única, leitura do total pronto e relógio passado desde a borda. O contrato da obra resolve a falha de leitura com `nao sei`, com motivo. `app/docs/LEIS.md:94–95`, `CLAUDE.md:11–30`, `app/docs/PLANO-PADROES.md:97–103`, `app/docs/RELATO.md:18791`.
- **L-099, C6/C7 e o corte do fio** dão destino às sobras da RAIZ. Cadastro vai ao DP, vitalidade e fecho consultam os juízes existentes, e a pergunta viva de disputa fechada pode aparecer para **Validar** pelo fio. A incidência individual nas cinco ainda pede leitura. `app/docs/LEIS.md:122`, `app/core/juizes.py:298–299`, `app/docs/CORTES.md:466`, `app/docs/CORTES.md:477`, [i23/r.md:23](/home/ronald/saas-hasner/logs/ORFAS-VOLTOU/i23/r.md:23).

### `PROXIMO.md` proposto

- estado: item 1 medido, item 3 no ar em `7313080f5`, item 2 parado na c6/ver1. `app/docs/RELATO.md:16967`, `app/docs/RELATO.md:18864`, `app/docs/RELATO.md:18977`.
- quem: Codex construtor na dona `VIGIA-ORFAS-NO-ESTADO`, sessão nos pousos. `app/docs/RELATO.md:614`, `CLAUDE.md:239–246`, `.claude/skills/raias-e-pouso/SKILL.md:46–49`.
- travada por: ordem para abrir a c7. Para pousar, separar produto de instrumento e preservar a `PROVA:` na projeção. [VIGIA/PROXIMO.md:1](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/PROXIMO.md:1), [c6/ver1/r.md:1](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:1).
- proximo: na vez da dona, abrir c7 com comando e selo Django. Pousar o produtor primeiro. Depois fechar a projeção e o selo de host, em pouso próprio do instrumento. `app/docs/RELATO.md:18864`, [c6/ver1/r.md:8](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:8).
- antes: RED da prova deslocada, igualdade das duas páginas e zero `try/except` novos. Para publicar um número, colher uma rodada com carimbo elegível. Para fechar o instrumento, registrar a primeira publicação real com arquivo e hora. [DOSSIE/q.md:4](/home/ronald/saas-hasner/logs/ORFAS-FOLHA-E-ALARME/DOSSIE/q.md:4), [c6/ver1/r.md:7](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:7), [c6/ver1/r.md:21](/home/ronald/saas-hasner/logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:21), `.claude/skills/raias-e-pouso/SKILL.md:67–72`.

## 04/12 07:57 · sessao bdb1fd57edb3 · - · - · origem=Ronald (tmux)

**Item 2 é o trabalho pendente.** A c4 `6fb9f0426`, a c5 `4a1735738` e a c6 `4a26e0917` ficaram fora da ancestralidade do HEAD. A c4 tinha aprovação dos testes locais e ainda datava total legado pelo `mtime`; a c6 resolveu a perda do total em topo curto/cópia retida e deixou dois bloqueios: pouso conjunto e deslocamento da `PROVA:`. O próximo passo registrado é c7, parado por ordem; o que está em voo é o dossiê. `app/docs/RELATO.md:677,18138,18846,18852,18857,18871,18874` `logs/VIGIA-ORFAS-NO-ESTADO/PROXIMO.md:1` `logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:1`

**Censo do caminho ativo.**

- `reconciliador.perguntas_orfas_reatavies` define o universo. `reconciliar_perguntas_orfas_colab` lê o seletor para tratar; `reconciliar_chamados.Command.handle` o lê para contar e é o único escritor da linha em stdout. A linha atual está sem carimbo e o total fica fora da soma de `--alarme`. O teste Django `_orfas_do_vigia` lê o total impresso. `app/chamados/reconciliador.py:1679,1703,1715` `app/chamados/management/commands/reconciliar_chamados.py:44,97,115,118` `app/chamados/tests/test_selo_universo_reconciliador.py:65,73`
- `crons.C` declara e `crons.linhas` renderiza o redirecionamento de stdout/stderr a `reconciliador.log`, a cada 15 min. `cron_run.sh` executa e escreve retorno separado em `placar.jsonl`. `app/config/crons.py:29,395,1905,1921` `bin/cron_run.sh:11,13`
- Na c6, `_penultimo_disparo` lê `CRONS`, `_linha_log` lê total, carimbo e metadados, `linha` traduz falha em `nao sei`, `projetar_relato` lê a origem/retida, grava o RELATO temporário e devolve frase e aviso. `gerar` grava o ESTADO temporário, `relato.sh` coordena e publica e `raspar_publico.main` escreve as duas páginas. `logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/diff.patch:581,598,635,648` `logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:30-39` `bin/raspar_publico.py:19,40` `bin/relato.sh:125,147`
- O molde é `disco_estado.linha_gravada`/`no_topo_disco`; os leitores da janela privada são o Stop e o B3, e `relato_afirma_com_prova.afirmacoes` verifica `PROVA:` na janela de seis linhas. O c7 precisa provar o texto projetado que seguirá para publicação. `bin/disco_estado.py:358,413` `bin/relato_afirma_com_prova.py:33,36,47` `logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:19-21`

**Arquivos para c7.** Primeiro `app/chamados/management/commands/reconciliar_chamados.py` e `app/chamados/tests/test_selo_universo_reconciliador.py`. Depois `bin/relato.sh`, `bin/gerar_estado.py`, `bin/disco_estado.py`, `bin/vigia_orfas_estado.py` e `bin/tests/test_vigia_orfas_no_estado.sh`. O Codex pode construir esse perímetro. A cláusula pétrea vigente só exigiria Opus se o novo diff tocar um arquivo da lista ou um selo que o nomeie. `logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/diff.patch:1,24,37,106,173,256,549` `CLAUDE.md:239-246` `bin/codex_pergunta.sh:278-287`

**Itens 1 e 3.** A sonda de (1) foi concluída só em leitura, registrada no RELATO pelo commit `3545ebc07`, que também pousou a correção lateral de código Domínio. Mediu 1.895 perguntas, 189 colaboradores, 653 células e 12 sem FK; 337 células retêm 73 colaboradores na empresa 2 e 15 na empresa 3, com efeito direto zero da pergunta em rubrica. A integração na tabela única [nao verificado]; o aval não chegou à sessão e a frente depois foi absorvida pelo inventário. O aval de (3) pediu a linha na RAIZ, criada por `279aac9443`, e a obra dona pousou em `7313080f5`. A baixa efetiva dos 17 históricos [nao verificado]. `logs/AVAIS-1515/ORFAS-FOLHA-E-ALARME-2711-1200.txt:1` `logs/ORFAS-VOLTOU/retoma/sonda3.out:9-14` `app/docs/RELATO.md:78,16579,16977,17062,18986-18987` `app/docs/BACKLOG.md:848,2120`

## 04/12 07:57 · sessao 4794f2aa05c4 · LIMBO-0412-0058 · leitura · origem=Code

RESUMO: achado | proximo: registrar os dois pousos e puxar PERGUNTA-DUPLICATA-1110 na próxima vaga da ESPINHA | onde: app/docs/RELATO.md:641

**15 obras, 2 ENCERRADAS, 4 ENTRA e 9 ESPERA.** Mudaram cinco vereditos. `TELA-VOLTA-AO-CONTEXTO` e `E4C-F5-82-FALTA` encerraram, `PERGUNTA-DUPLICATA-1110` ganhou vez, e `APLICACAO-CONVENCAO-SEM-VIGENCIA` e `E4B-SCA-25-COBRANCA-INDEVIDA` passaram a esperar. `app/docs/RELATO.md:454–469`, `app/docs/RELATO.md:63`, `app/docs/RELATO.md:559`, `app/docs/RELATO.md:591`, `app/docs/RELATO.md:641`, `app/docs/RELATO.md:667`.

Usei a cópia `a432357c7f75cf080fbf32da2345240105b1e97f` indicada no pedido. A cópia veio sem `.git`. Os SHAs de pouso abaixo são os registrados no RELATO, com conferência do efeito no código quando aplicável. `git log`, ancestralidade e estado atual de produção **[nao verificado]**.

| BACKLOG:linha, anexo → cópia | OBRA | Veredito | Prova | Próximo passo |
|---|---|---|---|---|
| 1216 → 1217 | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | ESPERA | A seleção ainda calcula os dois tetos. O dossiê fechou em `rc=0` e apontou arquivos em comum com a DIA. `app/ponto/selecao_periodo.py:281–291`, `app/docs/RELATO.md:566`. | Aguardar o pouso da `DIA-DA-BATIDA-JUIZ-UNICO` e reconferir o dossiê contra o diff. O BACKLOG ainda aponta ORFAS. `app/docs/BACKLOG.md:1217`, `app/docs/RELATO.md:609`, `app/docs/RELATO.md:642–644`. |
| 1803 → 1804 | APLICACAO-CONVENCAO-SEM-VIGENCIA | **ESPERA ← ENTRA** | A aplicação tem `ativo` e a consulta recorta pela vigência do sindicato. O dossiê trouxe uma pergunta de lei. `app/core/models.py:143–163`, `app/core/regua_cct.py:253–264`, `app/docs/RELATO.md:1437`. | Aguardar a resposta sobre o recorte de uma troca no meio da competência. O BACKLOG ainda indica construção do item 1. `app/docs/BACKLOG.md:1804`, `app/docs/RELATO.md:559`. |
| 2075 → 2076 e 2779 | RAIZ-DA-DISPUTA-REAGE-A-REGEN | ESPERA | A regeneração marca cobranças de módulos de furo com marcos gravados. `3d8438278` é o pouso do contrato de intervalo. A reação por pergunta continua pendente no caminho lido. `app/ponto/portas/celula.py:320–327`, `app/ponto/management/commands/gerar_celulas.py:252–265`, `app/chamados/catalogo/furo_modulos.py:15–16`, `app/docs/RELATO.md:540`. | No 7205, aguardar `LASTRO-FAIXA-SEM-DEFAULT`, selo verde da cadeia e liberação da construção. Na linha de intervalo, ACORDA já pousou em `01987fb8b`, mas a linha segue com aval de só registro. `app/docs/BACKLOG.md:2058`, `app/docs/BACKLOG.md:2076`, `app/docs/BACKLOG.md:2779`, `app/docs/RELATO.md:865`. |
| 2128 → 2129 | TURNO-ABERTO-CLASSE-3011-1455 | ESPERA | O RED do 42148 cobre o fecho antes da baixa. O RELATO registra o apply dos cinco da comp. 10, reversão e prova de frota. `app/ponto/tests/test_os6_turno_aberto_saida.py:90–92`, `app/docs/RELATO.md:659–662`. | Colher `SO_FOTO` da comp. 11 com recibo novo. A entrada da fatia na raia PRODUTO aguarda o ponteiro. O BACKLOG ainda mostra o ensaio antigo. `app/docs/RELATO.md:1`, `app/docs/PROMPTS.md:3472`, `app/docs/BACKLOG.md:2129`. |
| 2155 → 2156 | E4C-F5-82-FALTA | **ENCERRADA ← ESPERA** | Pouso `c28aaafc6`. REST e web usam a D1, que relê a disponibilidade da eleita sob a trava. `app/docs/RELATO.md:638–641`, `app/api/views.py:2733`, `app/chamados/views.py:1336`, `app/chamados/models.py:2684–2695`. | Registrar o SHA na linha que ainda mostra `red_c25` e `ABERTA`. Liberar a próxima obra da ESPINHA. `app/docs/BACKLOG.md:2156`, `app/docs/RELATO.md:63`, `app/docs/RELATO.md:641`. |
| 2273 → 2274 | FERIADO-L097-HERANCA-D1 | ESPERA | Os dois casos seguem `expectedFailure`. O BACKLOG ainda aponta `FERIADO-L097-MOTOR`, já pousada em `b81fa076e`. `app/ponto/tests/test_feriado_um_juiz_porta.py:1250–1253`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1277–1280`, `app/docs/BACKLOG.md:2273–2274`. | Aguardar o pouso da `RAMO2-HERANCA-VAO` e reavaliar os dois casos na árvore resultante. `app/docs/RELATO.md:460`, `app/docs/RELATO.md:498`, `app/docs/RELATO.md:665`. |
| 2290 → 2291 | RAMO2-HERANCA-VAO | ENTRA | A cópia ainda atribui `_prev_dj` pelo vão. O BACKLOG mostra c4 e o RELATO já registra c8b `d117a1ea9` em worktree, com opus final em voo. `app/ponto/motor_calculo_v2.py:2600–2609`, `app/docs/BACKLOG.md:2291`, `app/docs/RELATO.md:634`, `app/docs/RELATO.md:665`. | Colher `final_c8b`, conferir DIFF 10/11/12, reversão e prova da 09 para o pouso. `app/docs/RELATO.md:6`, `app/docs/RELATO.md:665`. |
| 2343 → 2346 | V6-FURO-OUTPUT | ENTRA | O seletor ainda aceita `.rc` e `.log` e trata `ls` em `logs/`. CCM `279aac944`, F1 `824500282` e B3-POR-EFEITO `eaa6b984e` já pousaram. `bin/disjuntor.py:3192–3204`, `app/docs/BACKLOG.md:2344`, `app/docs/RELATO.md:17414`, `app/docs/RELATO.md:540`. | Na vaga de INSTRUMENTO, seguir pelo RED da terceira consulta. A linha ainda diz que espera CCM e coloca a obra antes da F1. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2346`. |
| 2431 → 2434 | COMPETENCIA-PAGA-UM-JUIZ | ESPERA | O fechamento ainda usa `GUARDA_COMPETENCIA` no caminho de escrita. K6 consulta a entrega por TXT vigente. `app/ponto/services/fechamento.py:37–46`, `app/ponto/services/fechamento.py:640`, `app/folha/export.py:661–690`. | Atualizar a dependência de E4C, já pousada. Aguardar `PERGUNTA-DUPLICATA-1110` para a migração conjunta da ESPINHA. `app/docs/BACKLOG.md:2434`, `app/docs/RELATO.md:641`, `app/docs/RELATO.md:939`. |
| 2443 → 2446 | DISJUNTOR-B3-TARDIO | ENTRA | A varredura ainda conta a reprovação e dispara `obra PARADA` no limiar, sem verificar pouso anterior nesse caminho ou medir a latência. `eaa6b984e` liberou a dependência de arquivo anotada na triagem. `bin/disjuntor.py:1542–1584`, `app/docs/RELATO.md:464`, `app/docs/RELATO.md:540`. | Depois da V6 na mesma raia, cobrir a reprovação colhida após o pouso e a medição da latência. A linha ainda remete à ordem antiga. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2446`. |
| 2490 → 2493 | E4B-SCA-25-COBRANCA-INDEVIDA | **ESPERA ← ENTRA** | A guarda ainda rejeita `cobranca_indevida`. A OS6 pousou em `a062568df`, mas `inteira_c3/r.rc` voltou `1` no smoke Chromium, fora do diff da obra. `app/chamados/reconciliador.py:1167–1171`, `app/escala/models.py:1780`, `app/docs/RELATO.md:527`, `app/docs/RELATO.md:667`. | Aguardar `SMOKE-CHROMIUM-ENCERRA-0`, repetir a inteira da C3 e seguir ao opus final. O BACKLOG ainda diz “entra com a E4b”. `app/docs/RELATO.md:631`, `app/docs/RELATO.md:667`, `app/docs/BACKLOG.md:2493`. |
| 2502 → 2505 | SAIDA-NOTURNA-NO-DIA-CERTO | ESPERA | O texto usa a data do turno e `COLISAO` ainda carimba `VIA_FATO_OCUPADO`. O dossiê fechou em `rc=0` com uma trava. `app/chamados/services/disputa_emissao.py:887–895`, `app/chamados/services/materializacao.py:1807–1819`, `app/docs/RELATO.md:534`. | Aguardar `DIA-DA-BATIDA-JUIZ-UNICO` e começar pelos RED D1–D3. O BACKLOG ainda aponta E3-LEITORES, já no ar em `90f3fa66b`. Estado atual de #51467 e #56641 **[nao verificado]**. `app/docs/BACKLOG.md:2505`, `app/docs/RELATO.md:5396`, `app/docs/RELATO.md:642`. |
| 2573 → 2576 | PERGUNTA-DUPLICATA-1110 | **ENTRA ← ESPERA** | A escolha ainda prefere resposta e depois menor PK. O plano ainda separa a linha sem episódio como intocada. Pousos de FIO-DUP `be537f593`, BUG31-PAI `212742e70` e E4C `c28aaafc6` registrados. `app/chamados/services/fio.py:1480–1491`, `app/chamados/services/fio.py:1543–1556`, `app/docs/RELATO.md:762`, `app/docs/RELATO.md:540`, `app/docs/RELATO.md:641`. | Abrir na próxima vaga da ESPINHA com os seis RED do dossiê e a decisão C6 sobre preservar o mérito. O BACKLOG ainda aponta a medição antiga. `app/docs/RELATO.md:63`, `app/docs/RELATO.md:1067`, `app/docs/BACKLOG.md:2576`. |
| 2773 → 2776 | TELA-VOLTA-AO-CONTEXTO | **ENCERRADA ← ENTRA** | Re-pouso `aea235ee5`, deploy `rc=0` e smoke de login registrados. O destino comum recompõe parâmetros, filtros e posição. O fluxo normal da edição de ausência salva no drawer e recarrega a URL corrente. O POST direto sem HX ainda usa o destino da lista. `app/docs/RELATO.md:572`, `app/docs/RELATO.md:591`, `app/core/respostas.py:76–106`, `app/templates/ponto/ausencias.html:261–272`, `app/ponto/views.py:2999–3004`. | Registrar o re-pouso na linha que ainda espera a ACORDA. Preservar o pendente de censo de portas já anotado. `app/docs/BACKLOG.md:2776`, `app/docs/RELATO.md:542`. |
| 2786 → 2789 | `[nome]-NA-IMPRESSAO` | ESPERA | `94bb5c8f4` curou o casador. A condição da guarda de rajada ainda fica fora do hash, e a igualdade da impressão pula a célula. `app/docs/RELATO.md:7978`, `app/escala/utils.py:502–508`, `app/ponto/services/cartorio.py:1433–1450`. | Aguardar a simulação do item 1 de `CURA-CHEGA-A-FROTA`. A resposta de horizonte já está registrada. RC conclusivo **[nao verificado]**. `app/docs/RELATO.md:498`, `app/docs/RELATO.md:4262`, `app/docs/BACKLOG.md:2789`. |

### ENTRA em ordem de raia

A lista segue a ordem registrada dentro de cada raia, apresentada em PRODUTO, ESPINHA e INSTRUMENTO. Os caminhos são os pontos de conflito identificáveis na cópia e no RELATO. Listas completas das worktrees **[nao verificado]**. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2314`.

1. **PRODUTO — RAMO2-HERANCA-VAO.** Já em verificação. Para checar conflito, olhar `app/ponto/motor_calculo_v2.py`, `app/ponto/services/fechamento.py`, `app/ponto/services/espelho.py`, `app/relatorios/pdf_espelho.py`, `app/ponto/tests/test_ramo2_heranca_vao.py` citado na worktree, `app/ponto/tests/test_feriado_um_juiz_porta.py` e `app/core/tests/test_medida_turno_do_par.py`. `app/docs/RELATO.md:401`, `app/docs/RELATO.md:588–589`, `app/docs/RELATO.md:620`, `app/docs/RELATO.md:665`, `app/docs/RELATO.md:1401`.
2. **ESPINHA — PERGUNTA-DUPLICATA-1110.** Conferir `app/chamados/services/fio.py` e `app/chamados/models.py`. O caso existente em `app/chamados/tests/test_e1_v15c.py` fixa o tratamento da linha sem episódio e é um ponto de teste a conferir. `app/docs/RELATO.md:63`, `app/docs/RELATO.md:1067`, `app/chamados/services/fio.py:1518–1556`, `app/chamados/tests/test_e1_v15c.py:84–88`.
3. **INSTRUMENTO — V6-FURO-OUTPUT.** `bin/disjuntor.py` e `bin/tests/test_disjuntor.sh`, os dois arquivos do escopo registrado. `app/docs/BACKLOG.md:2346`.
4. **INSTRUMENTO — DISJUNTOR-B3-TARDIO.** `bin/disjuntor.py` e, para o RED, `bin/tests/test_disjuntor.sh`, que já cobre disparos do B3. Serializar as duas obras de instrumento entre si e conferir o arquivo comum com a ACORDA `ja_c3e`, cuja inteira está em voo. `bin/disjuntor.py:1575–1584`, `bin/tests/test_disjuntor.sh:310–362`, `app/docs/RELATO.md:585`, `app/docs/RELATO.md:643`, `app/docs/RELATO.md:668`.

**Ponteiro ainda velho.** `BACKLOG:8–9` aponta para `0303-0950`, enquanto a ordem sucessora está em `BACKLOG:1963` e a atualização tem dona em `BACKLOG:2777`. O RELATO das 05:10 ainda menciona moratória de instrumento. O aval vincula o fim ao re-pouso da C7, registrado em `57796e460`. Mantive V6 e B3 tardio como **ENTRA** na fila. Vaga efetiva **[nao verificado]**. `app/docs/BACKLOG.md:8–9`, `app/docs/BACKLOG.md:1963`, `app/docs/BACKLOG.md:2777`, `app/docs/PROMPTS.md:3402`, `app/docs/RELATO.md:559`, `app/docs/RELATO.md:1066`.

## 04/12 07:57 · sessao 500e2354221a · - · - · origem=Ronald (tmux)

0 — abre quanto à lei. A VIGIA espera ordem, com dois bloqueios técnicos na c6. A L-105 exige produto primeiro e instrumento em pouso próprio. A PARADA 5 cobre o encaixe da projeção, e `afirmacoes()` exige `PROVA:` até seis linhas após a afirmação. A LEI-AKITA 1/2/7/8 e as L-060/L-061 sustentam carimbo na origem, contador lido da fonte única e ausência de novo juiz. `logs/VIGIA-ORFAS-NO-ESTADO/PROXIMO.md:1-3`, `logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:8,21`, `app/docs/LEIS.md:94-95,131`, `CLAUDE.md:11-16,26-30,177-187`, `.claude/skills/paradas-e-avais/SKILL.md:35-41`, `bin/relato_afirma_com_prova.py:33-48`.

A consulta sobre linha própria foi decidida pela PARADA 5. O item 3 pedia registrar as 17 na RAIZ, o que foi feito. A cura estrutural da RAIZ pousou em `7313080f5`. A incidência nominal das cinco históricas pelas portas permanece [nao verificado]. As candidatas lidas para a RAIZ foram L-007, L-020, L-061, L-099 e C6/C7. O FIO-LE-O-JUIZ e FIO-EXPORTADA-X-O44 dão ao admin a validação de viva em disputa fechada sem reabertura ou push. `app/docs/RELATO.md:616,18987`, `logs/AVAIS-1515/ORFAS-FOLHA-E-ALARME-2711-1200.txt:1`, `app/docs/BACKLOG.md:2120`, `logs/ORFAS-VOLTOU/i23/r.md:23-27`, `app/docs/LEIS.md:65,71,95,122`, `app/core/juizes.py:298-299`, `app/docs/CORTES.md:466,477`.

A decisão histórica da porta individual do col476 com K9 foi respondida. O corte posterior FOLGA-ALCANCA-O-DIA supera “lavrada intocada”, mantém o escritor de folga existente e atribui a consequência por competência a K6. A pergunta sobre o balde do Retrato está registrada na OS6. L-099 resolve o dono CADASTRO e o ato do DP, enquanto a classificação de apresentação tem a questão já registrada no RELATO. `app/docs/RELATO.md:1435,1524,18635-18636`, `app/docs/CORTES.md:660`, `app/docs/LEIS.md:122`, `logs/RAIZ-DA-DISPUTA-17-SEM-PORTA/PROXIMO.md:8-11`.

## 04/12 07:57 · sessao c61b8d9dd9db · - · - · origem=Ronald (tmux)

- **Item 1 concluído por sonda de leitura.** A montagem do TXT da competência 11 mediu 1.895 perguntas, 189 colaboradores, 653 células e 12 perguntas sem FK. As células retiveram 337 dias, de 73 colaboradores na empresa 2 e 15 na 3. Efeito direto da pergunta em rubricas e horas foi zero. O contrafactual de fechá-la continua [nao verificado]. O Git atribui o registro no RELATO a `3545ebc07`, pouso da obra separada CODIGO-DOMINIO-VALIDO. A sonda teve `rc=0`. `logs/ORFAS-VOLTOU/retoma/sonda3.out:9-17`, `logs/ORFAS-VOLTOU/retoma/sonda3.rc:1`, `app/docs/RELATO.md:16965-16967`.
- **Item 2 parado pela ordem.** c2 `764562ff8`, c3 `69566b384`, c4 `6fb9f0426`, c5 `4a1735738` e c6 `4a26e0917` existem, mas `merge-base --is-ancestor` retornou 1 para cada um no HEAD pedido. A c4 ainda aceitava 3735 antigo se o `mtime` fosse renovado e divergia entre ESTADO e RELATO em topo curto ou sem cópia. A c6 corrigiu a perda da medida e deixou dois bloqueios. A L-105 exige produtor com selo Django em pouso anterior ao instrumento. A projeção do RELATO desloca a `PROVA:` e reprova no próprio verificador. c7 está prescrita, e o PROXIMO da obra dona registra espera. `app/docs/RELATO.md:18814`, `app/docs/RELATO.md:18821`, `app/docs/RELATO.md:18836`, `app/docs/RELATO.md:18847`, `app/docs/RELATO.md:18861`, `app/docs/RELATO.md:18864`, `logs/VIGIA-ORFAS-NO-ESTADO/c4/ver2/r.md:9-20`, `logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:1-10,21`, `logs/VIGIA-ORFAS-NO-ESTADO/PROXIMO.md:1-3`, `app/docs/LEIS.md:131`.
- **Item 3 pousou pela RAIZ em `7313080f5`**, com c9 `66008373a` também ancestral do HEAD, suíte inteira, laudo e deploy `rc=0`. Isso comprova a porta de costura e a cura de classe entregue, e o estado atual dos 17 casos em produção está [nao verificado]. O recorte dos cinco com disputa fechada só cabe à DESLIGADO quando a pergunta segura o chamado-alvo. A fila residual DA RAIZ segue registrada. `app/docs/RELATO.md:18954`, `app/docs/RELATO.md:18976-18977`, `app/docs/BACKLOG.md:848`, `app/docs/BACKLOG.md:2120`, `app/docs/BACKLOG.md:2290`, `logs/ORFAS-VOLTOU/i23/r.md:21-25`.
- **Ordem.** O marcador do HEAD ainda mostra a 0950, a 1150 por aval mais recente a incorpora integralmente, e o acerto do ponteiro está pendente. A decisão mais recente mantém cada item na obra dona, sem linha própria para ORFAS-FOLHA-E-ALARME. ORFAS-VOLTOU foi declarada encerrada como fatia de INVENTARIO-PELA-REGRA, apesar da linha antiga aberta. `app/docs/BACKLOG.md:8-9`, `app/docs/BACKLOG.md:1963-1964`, `app/docs/BACKLOG.md:2188`, `app/docs/BACKLOG.md:2777`, `app/docs/RELATO.md:75`, `app/docs/RELATO.md:470`, `app/docs/RELATO.md:614`.
- **Perímetro confirmado da c7.** Produtor em `app/chamados/management/commands/reconciliar_chamados.py:115` e selo em `app/chamados/tests/test_selo_universo_reconciliador.py:65-75`. Instrumento em `bin/vigia_orfas_estado.py`, `bin/gerar_estado.py`, `bin/relato.sh`, `bin/disco_estado.py` e `bin/tests/test_vigia_orfas_no_estado.sh`. Rodei o `fechada()` real do HEAD sobre os cinco caminhos, com o conteúdo do selo c6. Todos deram falso. O Codex pode construir esse perímetro e a cláusula pétrea passa a alcançar o selo caso ele nomeie um caminho da lista. `logs/VIGIA-ORFAS-NO-ESTADO/c6/ver1/r.md:8,21,34-39`, `bin/codex_pergunta.sh:278-287`, `CLAUDE.md:239-246`.

## 04/12 07:49 · sessao 30c3421a20a2 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: vermelho | proximo: descartar a c3 (rc 3) e reabrir em cópia limpa | onde: .gitignore:10

**A volta é descartada pelo rito.** Ao rodar o selo da volta com Git dublado e a sonda do ESTADO, gerei arquivos temporários `.log` abrangidos pela regra de ignorados. Os temporários foram removidos. O diff ficou na cópia para inspeção. `.gitignore:10` · `bin/volta_intermediaria.sh:31` · `bin/suite_impacto_estado.py:54`

### RED-CERTO local

O selo aberto inteiro deu **rc 1 na base**, com 8 casos e 24 falhas de asserção, e **rc 0 na cura**, com 8 casos verdes. Os 24 mutantes deram **rc 1 por asserção**. A matriz deu rc 0. Esses são resultados locais para conferência pelo Code e pelo opus. `bin/tests/test_suite_impacto.sh:4` · `bin/tests/test_suite_impacto.py:193`

| Caso | Base / cura / mutantes | Motivo do RED e regras apagadas pelos mutantes |
|---|---|---|
| Chamada indireta e testes tocados | 1 / 0 / 1 | A base omite o teste indireto. Mutantes retiram a cobertura, comparam a candidata consigo mesma, validam o mapa contra a candidata ou omitem testes novos e alterados. `bin/tests/test_suite_impacto.py:193` |
| Função alheia no mesmo arquivo | 1 / 0 / 1 | A base omite o teste da função alterada. O mutante inclui os testes do arquivo inteiro e traz o teste alheio. `bin/tests/test_suite_impacto.py:202` |
| Template | 1 / 0 / 1 | A base lança recorte. O mutante elimina a classe `template` do diagnóstico de inteira. `bin/tests/test_suite_impacto.py:209` |
| Python de produção criado, apagado ou renomeado | 1 / 0 / 1 | A base lança recorte. Os mutantes dispensam criação, deleção ou descartam o rename do diff. `bin/tests/test_suite_impacto.py:213` |
| Migration, settings, fixture, conftest e `bin/` | 1 / 0 / 1 | A base recorta ou atribui outro motivo. Os mutantes retiram cada classe ou limitam o diff a `app/`. `bin/tests/test_suite_impacto.py:223` |
| Limite de 24 h | 1 / 0 / 1 | A base ignora a idade. Os mutantes removem o limite ou recusam já em `>= 24 h`. `bin/tests/test_suite_impacto.py:235` |
| Pouso e pre-opus com `--volta` | 1 / 0 / 1 | A base usa o recorte. Os mutantes deixam o seletor atuar ou deixam passar filtros Django. `bin/tests/test_suite_impacto.py:252` |
| Selos da candidata | 1 / 0 / 1 | A base lança antes dos selos. Os mutantes pulam a bateria, usam a porta, ignoram o rc, aceitam zero ou ausência, ou retiram a conferência após os selos. `bin/tests/test_suite_impacto.py:263` |

### Arquivos e provas

- **Porta e execução** — `bin/suite.sh:235`, `bin/regua.sh:29`, `bin/vizinhos_da_volta.py:25`, `bin/volta_intermediaria.sh:34` e `bin/trava_teste.sh:42`. O recorte exige candidata Git limpa. A guarda dos motivos finais atua nas chamadas com `--volta`. `bin/suite_impacto.py:257` · `bin/suite.sh:235`
- **Mapa, replay e ESTADO** — `bin/suite_impacto.py:243`, `bin/suite_impacto_contexto.py:61`, `bin/suite_impacto_runner.py:12`, `bin/suite_impacto_mapa.py:63`, `bin/suite_impacto_replay.py:26`, `bin/suite_impacto_estado.py:44`, `bin/gerar_estado.py:323` e `app/docs/RELATO.md:19200`. O selo novo está em `bin/tests/test_suite_impacto.sh:4` e `bin/tests/test_suite_impacto.py:193`.
- **Comandos** — `bash bin/tests/test_suite_impacto.sh` na base e na cura, rc **1/0**. `bash bin/tests/test_pista_certifica.sh`, `bash bin/tests/test_labels_fonte_unica.sh` e `bash bin/tests/test_volta_intermediaria_rc.sh` com Git dublado neste último, rc **0**. `suite_impacto_replay.py --patch` e `--ids`, rc **0**. `bash -n`, compilação Python em memória e `git diff --check`, rc **0**. `except` adicionados **0**. `bin/tests/test_suite_impacto.sh:4` · `bin/tests/test_pista_certifica.sh:10` · `bin/tests/test_labels_fonte_unica.sh:14` · `bin/tests/test_volta_intermediaria_rc.sh:54` · `bin/suite_impacto_replay.py:72`

**Pendências.** A noturna na pista3, os cinco FAILs reais da O261(C), o antes × depois real no ESTADO e a execução paralela com o opus seguem [nao verificado]. O `bwrap` recusou a criação do namespace, rc 1. A integração do carimbo para `JÁ VERDE` segue aberta. O certificador emite `CERTIFICA` e o pre-push consulta o carimbo da régua. `app/docs/RELATO.md:19207` · `app/docs/RELATO.md:19208` · `bin/regua.sh:39` · `bin/pista_certifica.sh:114` · `bin/pre-push.sh:65`

LEI-AKITA: origem=bin/suite.sh:235, testemunha=app/docs/PROMPTS.md:1682, RED=bin/tests/test_suite_impacto.py:193, quem-mais-le=bin/volta_intermediaria.sh:34 e bin/pista_certifica.sh:114, juizes novos=0, padrao=fitness function (app/docs/PLANO-PADROES.md:57).

## 04/12 07:41 · sessao f4e93d0a5a38 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A espera sem prazo estava no Node, depois de publicar `fim`. Nesse ponto, o driver cancela o relógio de medição. `MUT_SEM_KILL` troca `eventos.once('fim', () => navegador.kill());` por `eventos.once('fim', () => {});`, deixando o Node à espera do filho e dos pipes CDP. O Python já tinha timeout de 60 s no recorte e de 120 s nas chamadas com Chromium real. A chamada ativa durante a espera de 1h24 na pista3 segue [nao verificado]. [Driver](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:37) · [Diagnóstico](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:5)

O harness agora dá **1 s após `fim`** para o dublê sair. Se ele continuar vivo, a sonda registra o PID, envia `SIGKILL` e recolhe o filho antes de o Python falhar com a mensagem `Chromium filho vivo`. No GREEN, o teste continua exigindo a saída por `SIGTERM`. [Vigia e teardown](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:95) · [Asserções](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:140) [nao verificado]

O `r.md` contém o comando exato do RED-CERTO e a previsão de cerca de 13 s de vigias somadas sob o mutante, além da inicialização. Validei os ramos com simulações locais. GREEN e RED na pista seguem [nao verificado], para certificação pelo Code e pelo opus. [RED-CERTO](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:11)

## 04/12 07:37 · sessao 726619b2331a · INVENTARIO-GERADOR · construtor · origem=Code

Corrigi os dois bloqueios da c6 na cópia. O [r.md](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:1) contém o censo das leituras, os resultados do RED-CERTO e a linha `LEI-AKITA`.

- **Acervo.** As reaberturas de `lista.md` e `nascentes.md` passam por `ler_local`. Na base, o EIO escapava com traceback nas quatro combinações de arquivo e modo. Com a cura, todas retornam 75 e preservam bytes e mtimes. O mutante que reabre `lista.md` diretamente em `--check` voltou a falhar pelo traceback. [Teste de reabertura](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:455) [nao verificado]
- **PLACAR.** O cabeçalho exige uma linha delimitadora. A linha `| id | balde |` da tabela auxiliar passou na grade e na foto, com e sem linha em branco. O mutante que dispensa o delimitador restaurou os quatro rejeitos da base. As interrupções reais continuaram retornando 75. [Testes de tabela](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:471) [nao verificado]

Os dois selos passaram. `--placar`, `--cabecalho`, `--conferir` e a chamada de `relato.sh:112` produziram os mesmos bytes da c5. O Ruff passou nos módulos alterados. A execução ampla encontrou 22 ocorrências em 15 arquivos idênticos à base. [Conferências da cópia](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:31) [nao verificado]

O commit ficou pendente pela proibição expressa de `git commit` na abertura. Certificação pelo Code, verificação pelo opus e produção [nao verificado]. [Regra da cópia](/home/ronald/wt-codex-inventario-gerador-005059/bin/codex_pergunta.sh:809) [nao verificado]

## 04/12 07:36 · sessao d1ccf3049262 · TURNO-ABERTO-CLASSE · sonda · origem=Code

RESUMO: achado | diff: 23 campos em 5/5 | proximo: reversao+SO_FOTO+apply 5 | onde: app/ponto/services/fechamento.py:1237

**`TOTAL_DIFF 23`** na saída raspada fornecida. Dos 23 rótulos `DIFF`, 14 mostram mudança de valor em 4/5 colaboradores e 9 mostram o mesmo número na precisão exibida. A saída traz `leitura=sim` para os cinco e termina em `TOTAL_DIFF 23`, sem erro exibido. Usei essa saída para o laudo. Nova execução em PROD e motivo exato dos 9 rótulos com número igual [nao verificado]. [bin/codex_pergunta.sh:21](/home/ronald/codex_ws/72a9da33bf0c596d4ee80d6b8064f538eff18ebc/bin/codex_pergunta.sh:21)

### Gravado × leitura · 10/2026

Os valores vêm do bloco `DADO RASPADO`. O delta é leitura menos gravado. Para `minutos_abonados`, os valores de origem estão em minutos e o delta também está convertido em horas. Para DSR, a unidade é semana. [app/ponto/models.py:443](/home/ronald/codex_ws/72a9da33bf0c596d4ee80d6b8064f538eff18ebc/app/ponto/models.py:443) · [app/ponto/models.py:468](/home/ronald/codex_ws/72a9da33bf0c596d4ee80d6b8064f538eff18ebc/app/ponto/models.py:468)

| Empresa / colab | Campo | Gravado | Leitura | Delta |
|---|---|---|---|---|
| 2 / 493 | `horas_trabalhadas` | `Decimal('147.18')` | `147.18` | 0,00 h · 0h00 |
| 2 / 493 | `horas_intra_indenizada` | `Decimal('0.35')` | `0.35` | 0,00 h · 0h00 |
| 2 / 493 | `minutos_abonados` | `0` | `530.0` | +530 min · ≈ +8,8333 h · +8h50 |
| 2 / 493 | `causa_espelho` | `falta_real`, 5/21, `5 de 21 dia(s) previsto(s) sem batida` | `falta_real`, 4/20, `4 de 20 dia(s) previsto(s) sem batida` | −1 dia de furo e −1 previsto |
| 2 / 493 | `semanas_dsr_ok` | `1` | `2` | +1 semana |
| 2 / 493 | `semanas_dsr_perdido` | `4` | `3` | −1 semana |
| 2 / 259 | `horas_trabalhadas` | `Decimal('175.68')` | `175.68` | 0,00 h · 0h00 |
| 2 / 259 | `horas_extras` | `Decimal('6.95')` | `6.95` | 0,00 h · 0h00 |
| 2 / 259 | `horas_extras_100` | `Decimal('6.95')` | `6.95` | 0,00 h · 0h00 |
| 2 / 259 | `horas_extras_100_feriado` | `Decimal('6.95')` | `6.95` | 0,00 h · 0h00 |
| 2 / 259 | `horas_atraso` | `Decimal('1.75')` | `0.5` | −1,25 h · −1h15 |
| 2 / 259 | `horas_saida_antecipada` | `Decimal('0.41')` | `0.41` | 0,00 h · 0h00 |
| 2 / 259 | `minutos_abonados` | `184` | `293.0` | +109 min · ≈ +1,8167 h · +1h49 |
| 2 / 259 | `causa_espelho` | `falta_real`, 1/24, `1 de 24 dia(s) previsto(s) sem batida` | `falta_real`, 1/23, `1 de 23 dia(s) previsto(s) sem batida` | −1 dia previsto |
| 2 / 298 | `minutos_abonados` | `11040` | `11520.0` | +480 min · +8,00 h · +8h00 |
| 2 / 298 | `causa_espelho` | `escala_sem_folga_definida`, 7/7, `LIMBO` | `escala_sem_folga_definida`, 6/6, `LIMBO` | −1 dia de furo e −1 previsto |
| 2 / 843 | `horas_trabalhadas` | `Decimal('153.99')` | `153.99` | 0,00 h · 0h00 |
| 2 / 843 | `minutos_abonados` | `0` | `660.0` | +660 min · +11,00 h · +11h00 |
| 2 / 843 | `motivos_espelho` | `['espelho_cobrado']` | `[]` | Remove `espelho_cobrado` |
| 2 / 843 | `causa_espelho` | `falta_real`, 1/15, `1 de 15 dia(s) previsto(s) sem batida` | `sem_furo`, 0/14, `nenhuma celula missing` | Causa passa a `sem_furo`, −1 dia de furo e −1 previsto |
| 2 / 843 | `semanas_dsr_ok` | `4` | `5` | +1 semana |
| 2 / 843 | `semanas_dsr_perdido` | `1` | `0` | −1 semana |
| 3 / 137 | `horas_trabalhadas` | `Decimal('166.15')` | `166.15` | 0,00 h · 0h00 |

**Colab 137, emp. 3**, sem mudança de valor no comparativo exibido: “gravado já é o que o canônico escreveria”, na precisão da saída. O único `DIFF` desse colab mostra `166.15` dos dois lados. O ramo de leitura devolve o objeto que o ramo de escrita persistiria. [app/ponto/services/fechamento.py:1231](/home/ronald/codex_ws/72a9da33bf0c596d4ee80d6b8064f538eff18ebc/app/ponto/services/fechamento.py:1231)

### Pauta DP · gravado → leitura

- **Colab 493 · emp. 2** — `semanas_dsr_ok` 1 → 2 e `semanas_dsr_perdido` 4 → 3. [app/ponto/services/fechamento.py:1222](/home/ronald/codex_ws/72a9da33bf0c596d4ee80d6b8064f538eff18ebc/app/ponto/services/fechamento.py:1222)
- **Colab 259 · emp. 2** — `horas_atraso` 1,75 → 0,50 h. `horas_extras`, `horas_extras_100` e `horas_extras_100_feriado` mostram, cada um, 6,95 → 6,95 h. [app/ponto/services/fechamento.py:1122](/home/ronald/codex_ws/72a9da33bf0c596d4ee80d6b8064f538eff18ebc/app/ponto/services/fechamento.py:1122) · [app/ponto/services/fechamento.py:1070](/home/ronald/codex_ws/72a9da33bf0c596d4ee80d6b8064f538eff18ebc/app/ponto/services/fechamento.py:1070)
- **Colab 843 · emp. 2** — `semanas_dsr_ok` 4 → 5 e `semanas_dsr_perdido` 1 → 0. [app/ponto/services/fechamento.py:1222](/home/ronald/codex_ws/72a9da33bf0c596d4ee80d6b8064f538eff18ebc/app/ponto/services/fechamento.py:1222)
- **Colab 298 · emp. 2 e colab 137 · emp. 3** — valores das rubricas solicitadas [nao verificado]. A saída fornecida não imprime pares para essas rubricas nesses dois colabs.
- **`horas_falta`, `horas_noturnas`, `horas_reflexo_dsr` e demais `horas_extras*`** — valores [nao verificado]. A saída fornecida não imprime esses pares para nenhum dos cinco.

## 04/12 07:32 · sessao 02dce3a5ccb7 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code repetir as duas suítes com Django e Opus verificar a cura | onde: app/ponto/tests/test_juiz_unico_eventos.py:397

- **3 — `anotar`** relê a batida gravada sob a trava. A retratação do caso obsoleto agenda 10/2026 e 11/2026. O `save` seguinte captura seu próprio estado anterior. `app/ponto/registro_batida.py:284` · `app/ponto/signals.py:36` · `app/ponto/turnos.py:3097`
- **4 — Regularização externa** corrige por `anotar` e remove por `apagar`. Mover a saída de 25/10 para 24/11 agenda as duas competências da fixture. O censo estático encontrou zero `save`, `delete` ou `update` de `Batida` em produção fora da porta. [Censo de escritas e leitores](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/censo_escritas_batida_f4n.txt:9) · `app/chamados/services/regularizacao_ext.py:139` · `app/chamados/services/regularizacao_ext.py:157`
- **5–6 — Corte temporal** C6 avulso e em lote aplicam `timestamp <= agora` no mesmo carregador. `par_completo` consulta o dia do turno e usa a geometria disponível no instante da consulta, inclusive na prévia de feriado. `app/chamados/juizes.py:451` · `app/ponto/turnos.py:2148` · `app/ponto/turnos.py:2187` · `app/ponto/turnos.py:3003` · `app/colaboradores/services/feriado_do_posto.py:473`

**Impacto2. Sim.** A retratação e a correção mudam quais dias e competências chegam à relavra. C6 e C13 também passam a decidir com as marcas disponíveis no instante consultado. O delta financeiro está [nao verificado]. `app/ponto/turnos.py:3097` · `app/ponto/services/fechamento.py:1966` · `app/chamados/juizes.py:873` · `app/ponto/services/par_relampago_na_lista.py:328`

**Comando de p95**, para executar em `app/`. Mede `post_save` na criação e na anotação, registro, painel e fechamento da frota. Cada amostra sofre rollback e o fechamento é cronometrado separadamente do callback do registro. A execução com dados da sombra está [nao verificado]. [Comando de medição](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/management/commands/medir_p95_juiz_unico.py:23)

```bash
PYTHONDONTWRITEBYTECODE=1 DJANGO_SETTINGS_MODULE=config.settings.sombra \
  python3 manage.py tenant_command medir_p95_juiz_unico \
  --schema=juliani --mes 11 --ano 2026 --amostras 20
```

**RED-CERTO.** Cópia `rc=0`, `Ran 7 tests` / `OK`. Base F4m `rc=1`, `FAILED (failures=7)` / `FAIL=7 ERROR=0`. Cada um dos nove mutantes isolados saiu `rc=1`, `FAILED (failures=1)` / `FAIL=1 ERROR=0`. [Executor e mutantes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/juiz_unico_eventos_mutantes.py:61)

| Regra retirada pelo mutante | Motivo do RED |
|---|---|
| Usar a versão gravada ou incluir o dia da marca retratada | Com o objeto obsoleto sobra só novembro. Sem o dia da marca sobra só outubro. `app/ponto/tests/test_juiz_unico_eventos.py:759` |
| Capturar o estado anterior no `save` seguinte | 25/10 some dos dias afetados. `app/ponto/tests/test_juiz_unico_eventos.py:769` |
| Passar a correção ou a remoção pela porta | O `save` direto e o `delete` direto deixam zero callbacks de fechamento. `app/ponto/tests/test_juiz_unico_eventos.py:792` · `app/ponto/tests/test_juiz_unico_eventos.py:805` |
| Aplicar `ate` ao lote C6 | A saída futura fecha o turno um segundo antes. `app/ponto/tests/test_juiz_unico_eventos.py:815` |
| Consultar o dia do turno no par singular | A janela civil devolve `None` para o par de 23/10. `app/ponto/tests/test_juiz_unico_eventos.py:831` |
| Aplicar `agora` na janela preparada ou na consulta singular | Cada retirada aceita às 17h59 a saída das 18h. `app/ponto/tests/test_juiz_unico_eventos.py:841` |

**Validação local.** Ruff dos Python tocados `rc=0`, `All checks passed!`. `test_juiz_unico_eventos` `rc=1`, `Ran 38 tests` / `FAILED (errors=1)` por falta de `django.db`. `test_e5_evento_mantem_o_gravado` `rc=1`, `FAILED (errors=1)` na importação de `django.test`. `app/ruff.toml:3` · `app/ponto/tests/test_juiz_unico_eventos.py:397` · `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:35`

As asserções existentes agora exigem a releitura sob trava, a ordem das travas até a escrita e as duas competências da retratação. Os registros estruturais acompanham a troca do recorte civil de `par_completo` pelo dia civil da anotação no julgamento do evento. As duas baterias estruturais passaram em memória, com 10 e 35 testes. `app/ponto/tests/test_juiz_unico_eventos.py:312` · `app/ponto/tests/test_juiz_unico_eventos.py:473` · `app/ponto/tests/test_juiz_unico_eventos.py:727` · `app/ponto/tests/test_contract_no_batida_date.py:468` · `app/core/tests/test_medida_turno_do_par.py:345`

LEI-AKITA: origem=app/ponto/registro_batida.py:284 e app/ponto/turnos.py:3003, testemunha=app/ponto/turnos.py:2175 e app/ponto/turnos.py:3082, RED=app/ponto/tests/juiz_unico_eventos_mutantes.py:61, quem-mais-le=app/ponto/tests/censo_escritas_batida_f4n.txt:92, juizes novos=0, padrao=juiz unico

_10170 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
