# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 08:03** · publicado em **12/12/2026 08:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 08:03 · sessao 430f0c666b8d · CODEX-UPDATE-1212-0750 · leitura · origem=Code

RESUMO: bloqueia 13 | proximo: isolar as escritas nos próprios selos, com Opus nos dois da lista fechada | onde: bin/tests/test_codex_limite.sh:9

## 1. Escritas na raiz da cópia

A lista tem **13 selos com escrita necessária ao preparo ou a um caso de teste**, mais **dois com escrita condicional de linha de base**. O runner executa os selos sem argumentos, sob `timeout --foreground -k 5 300`, e para no primeiro retorno diferente de zero. A cópia está somente leitura tanto pelo caminho original quanto pelo alias `/home/ronald/saas-hasner`. `/tmp` recebe o tmpfs e `TMPDIR=/tmp`. O total descreve os selos examinados individualmente, pois uma rodada do runner pode parar antes de chegar aos demais. `bin/suite_impacto_host.sh:7–16,26–54`

Usei esta varredura nos 136 `test_*.sh`, seguida da leitura das atribuições, do diretório corrente, das funções e dos auxiliares chamados para resolver os destinos. A busca textual captura também comentários e comandos usados como dados. Expansões, caminhos relativos, código em heredoc e escritas feitas por Python, Git ou scripts chamados exigem rastreamento adicional. O plantio via variável e `cd` do selo de arquivo vazio é um exemplo. `bin/suite_impacto_host.sh:7,13,48`; `bin/tests/test_selo_nao_nasce_vazio.sh:20–21,48–61`; `bin/tests/test_furo_encadeado_ao_cartorio.sh:55,68`

```sh
rg -n --no-heading \
  -e '\b(mkdir|mktemp|cp|rm|touch|ln)\b' \
  -e '\bsed\b.*[[:space:]]-[[:alnum:]]*i\b' \
  -e '\bgit\b.*\bworktree\b' \
  -e '(^|[^<])>>?' bin/tests/test_*.sh
```

| Selo e destino | A falha da escrita é fatal? |
|---|---|
| `bin/tests/test_codex_limite.sh:9,11–15,41–42` — cria `logs/.selo.*` e grava dentro dele. | **Sim, pelas asserções.** O `mktemp` falha sem abortar o shell e deixa `T` vazio. A contagem de sete corresponde às asserções de rc, log e ESTADO quando `HEAD` e a constante `LIMITE` passam pelas verificações iniciais. A execução que produziu sete falhas fica `[nao verificado]`. `bin/tests/test_codex_limite.sh:6–12,28–52` |
| `bin/tests/test_codex_sonda.sh:12,18–46,56–59` — cria `logs/.selo.*`, repo, dublês e artefatos dentro dele. | **Sim, pelas asserções.** A alocação falha e o shell continua com `T` vazio. O cenário perde o repo, a captura e o registro de chamadas. `bin/tests/test_codex_sonda.sh:9–19,47,71–94,276–297` |
| `bin/tests/test_esmeril_batida_censo.sh:17,63–65,80,89–93` — planta e remove dois módulos em `app/ponto/services/`. | **Sim.** Sem os plantios, os contadores de escritor por construtor e de órfão deixam de subir. `bin/tests/test_esmeril_batida_censo.sh:78–100` |
| `bin/tests/test_esmeril_celula_censo.sh:23,48,58` — planta e remove um módulo em `app/ponto/`. | **Sim.** Exige pelo menos um sítio novo sem chamador. `bin/tests/test_esmeril_celula_censo.sh:56–66` |
| `bin/tests/test_esmeril_chamado_censo.sh:22,59–60,74` — planta e remove um módulo em `app/chamados/`. | **Sim.** Exige um sítio sem chamador e dois escritores novos, por atributo e por ORM. `bin/tests/test_esmeril_chamado_censo.sh:66–90` |
| `bin/tests/test_esmeril_familias.sh:13–14,22,31,39` — planta, reescreve e remove `bin/esmeril_zz_selo_tmp_censo.py`. | **Sim.** Sem o plantio, o censo intacto aceita a primeira rodada e o selo acusa que a família inválida passou. A segunda rodada exige subida do numerador quando há família faltante. `bin/tests/test_esmeril_familias.sh:21–41` |
| `bin/tests/test_esmeril_turno_censo.sh:30–31,83,91,95` — cria, acrescenta e remove um módulo em `app/ponto/`. | **Sim.** Exige aumento nos contadores de sítio sem chamador e literal de teto. `bin/tests/test_esmeril_turno_censo.sh:92–109` |
| `bin/tests/test_esmeril_vinculo_censo.sh:38–47` — planta e remove um leitor em `app/core/`. | **Sim.** Na fase de plantio, o contador precisa superar a base. `bin/tests/test_esmeril_vinculo_censo.sh:44–51`; `bin/esmeril_vinculo_censo_de_hoje.txt:2` |
| `bin/tests/test_furo_encadeado_ao_cartorio.sh:17–22,48–56,64–76` — cria e limpa carimbos em `logs/fim/` e usa `logs/encadeado/` para ordem e alarme. O auxiliar também escreve ali pelo caminho absoluto montado. | **Sim em cópia limpa, pelas asserções de ordem e alarme.** O `mkdir` sozinho não aborta e o `wait` descarta os retornos dos filhos. Um log preexistente pode contaminar o veredito se a limpeza falhar. `bin/tests/test_furo_encadeado_ao_cartorio.sh:48–83`; `bin/encadeado.sh:37,74–99`; `.gitignore:53` |
| `bin/tests/test_rc_sem_colher_trava_vencida.sh:3–9` — cria `bin/tv1b-fixture.*` e grava árvores e mutantes lá. | **Sim, imediato**, por `set -e` no `mktemp`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:3–7,141–168` |
| `bin/tests/test_selo_nao_nasce_vazio.sh:20–21,50–58` — cria e remove `app/core/tests/test_zz_morde_vazio_tmp.py` e tenta alterar o índice com `git add -N` e `git rm --cached`. | **Sim, pela asserção.** Sem um arquivo vazio presente e reconhecido pelo índice, `achou` não chega a `1`. `bin/tests/test_selo_nao_nasce_vazio.sh:50–66` |
| `bin/tests/test_suite_pista_c16.sh:3–12` — cria `bin/selo-c16.*` e monta a fixture ali. | **Sim, imediato**, por `set -e` no `mktemp`. `bin/tests/test_suite_pista_c16.sh:3–7` |
| `bin/tests/test_suite_pouso_na_pista.sh:4–12` — cria `bin/selo-pouso.*` e monta a fixture ali. | **Sim, imediato**, pelo `exit 1` do `mktemp`. `bin/tests/test_suite_pouso_na_pista.sh:4–6` |

**Escritas condicionais, sem falha fatal própria.** `test_dinheiro_nao_le_jornada_lixo.sh` tenta criar `bin/tests/dinheiro_le_jornada_lixo.txt` se faltar e sai `0` mesmo se o redirecionamento falhar. `test_juiz_novo_tem_corte.sh` faz o mesmo se faltar `bin/tests/juizes_antes_da_trava.txt`, e tenta reescrevê-lo quando autoridades saem do registro. A falha da reescrita também não entra no veredito. No material lido, as duas bases existem e a comparação de `SUMIRAM` ficou vazia. `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:21,37–42`; `bin/tests/dinheiro_le_jornada_lixo.txt:1`; `bin/tests/test_juiz_novo_tem_corte.sh:20,28–34,47–65`; `bin/tests/juizes_antes_da_trava.txt:1`

**Dois limites do recorte.** A escrita de `test_claude_md_regras_preservadas.sh` requer `--escrever-linhas`, argumento que o runner não passa. Já `test_suite_uma_vez_por_arvore.sh` chama `arvore_hash.sh` na própria candidata. O índice temporário fica em `/tmp`, mas `git add` e `git write-tree` ainda podem precisar escrever objetos. Na worktree ligada, o runner redireciona o Git comum a `/tmp/selos-git`, também somente leitura. Se a candidata tiver `.git` como diretório, a tentativa pode cair em `.git/objects` na própria raiz e é fatal se o hash deixar de sair. `bin/tests/test_claude_md_regras_preservadas.sh:131–139`; `bin/suite_impacto_host.sh:13,38–48`; `bin/tests/test_suite_uma_vez_por_arvore.sh:57–75`; `bin/arvore_hash.sh:20–28`

## 2. Por que os dois selos do Codex usam `$R/logs`

O wrapper calcula `R` a partir de `BASH_SOURCE[0]`, um nível acima de `bin/`. `_raiz_logs` exige que `<realpath de R>/logs` seja um diretório real, canônico e sem symlink. `_saidas_sob_logs` confere o `LOGD` resolvido e o diretório real, já existente, da resposta. Os sidecars usam o mesmo diretório preso da resposta, com os nomes e symlinks conferidos ali. `CODEX_LOGD` escolhe um caminho sujeito à guarda. `CODEX_VIVO` escolhe o repo do commit, e `CODEX_WS_BASE` escolhe onde materializar esse commit. A guarda de saída vale para todos os papéis e o `LOGD` é conferido novamente na criação. `bin/codex_pergunta.sh:109–110,130–139,167,223–253,568–569,759–794,853–869`

- **Limite** executa o wrapper da árvore por padrão e entrega resposta e `LOGD` dentro de `T`. **Sonda** executa o wrapper da árvore com um repo Git falso em `$T/vivo`, mas resposta e `LOGD` também ficam dentro de `T`. Por isso os dois põem `T` em `$R/logs`. O repo falso da sonda resolve o commit sem mudar a raiz de saída. `bin/tests/test_codex_limite.sh:7–9,24–25`; `bin/tests/test_codex_sonda.sh:10–12,17–19,57–59`
- **`test_codex_pergunta.sh`** cria `T` com `mktemp -d`, copia o wrapper para `$T/root/bin/`, cria `$T/root/logs/r`, prepara o repo `$T/vivo` e executa o wrapper copiado com resposta em `$T/root/logs/r/resp`. **`test_wrapper2_lista_fechada.sh`** delega os casos executáveis do wrapper ao primeiro selo via `SO_CASOS`. Seus outros casos criam raízes e repo próprios sob `$_tmp`, inclusive a cópia de `bin/` que recebe o mutante. `bin/tests/test_codex_pergunta.sh:15–19,78–86,100–110,149–160`; `bin/tests/test_wrapper2_lista_fechada.sh:14,65–83,101–117,186–206`

## 3. Cura na origem

O mesmo preparo deve rodar nos dois ambientes, com uma pasta privada sob `/tmp` e falha explícita se ela não nascer. As mudanças abaixo são nos selos. O ponto de referência para a montagem e o teto continua sendo `bin/suite_impacto_host.sh:13,38–48`.

| Selo | Mudança mínima que preserva a prova |
|---|---|
| `test_codex_limite.sh` | Copiar para a raiz temporária o **wrapper selecionado por `CODEX_PERGUNTA_ALVO`**, `recursos.sh`, `raspar_publico.py` e `nome_no_texto.py`. Criar resposta e `LOGD` em subpastas distintas de `logs/` dessa raiz. Manter o `HEAD` do repo candidato, o dublê, os três retornos e a prova do ESTADO. `bin/tests/test_codex_limite.sh:7–25,28–50`; `bin/codex_pergunta.sh:791–794,837–849,1021`; `bin/raspar_publico.py:15–16` |
| `test_codex_sonda.sh` | Usar a mesma disposição temporária para o wrapper e auxiliares, com o repo falso que o selo já cria. Preservar a inspeção do wrapper original e todos os casos de raspagem, recusa, argv e `chamadas.log`. Para o opt-in real, copiar também a prova sob `bin/tests/` da raiz temporária e apontar a cópia do commit para `/tmp`. A prova real exige duas chamadas que terminem com rc `0`. Se elas dependem de rede externa, `--unshare-net` impede tratá-las como caso equivalente dentro do runner. Execução desse opt-in sob a montagem `[nao verificado]`. `bin/tests/test_codex_sonda.sh:17–19,49–115,276–295`; `bin/tests/prova_codex_pergunta_real.sh:16–17,177–198`; `bin/suite_impacto_host.sh:47` |
| `test_esmeril_batida_censo.sh`, `test_esmeril_chamado_censo.sh`, `test_esmeril_vinculo_censo.sh` | Copiar o `app/` corrente, o censo correspondente e `esmeril_comum.py` para uma raiz temporária. Fazer a leitura limpa e as leituras com plantio na mesma cópia, com os mesmos nomes relativos e as mesmas asserções. Preservar, respectivamente, os dois plantios de batida, o plantio de atributo mais ORM e órfão, e o leitor por ordem de vínculo. `bin/tests/test_esmeril_batida_censo.sh:61–100`; `bin/tests/test_esmeril_chamado_censo.sh:58–90`; `bin/tests/test_esmeril_vinculo_censo.sh:36–51`; `bin/esmeril_comum.py:25–39` |
| `test_esmeril_celula_censo.sh`, `test_esmeril_turno_censo.sh` | Fazer o mesmo, preservando também o conteúdo de `bin/` e `scripts/` que os censos examinam para contar chamadores. Manter a porta de módulo extra, o órfão nos dois e o literal de teto no turno. `bin/tests/test_esmeril_celula_censo.sh:45–66`; `bin/tests/test_esmeril_turno_censo.sh:78–109`; `bin/esmeril_celula_censo.py:176–192`; `bin/esmeril_turno_censo.py:160–170,284–300` |
| `test_esmeril_familias.sh` | Copiar o contador, o conjunto `bin/esmeril_*_censo.py` e `app/core/contratos_estruturais.py` na mesma topologia temporária. Plantar ali a família inválida e a primeira válida faltante. Manter a checagem do consumidor no `placar_code.sh` original. `bin/tests/test_esmeril_familias.sh:16–39`; `bin/esmeril_familias.py:19,30–40` |
| `test_furo_encadeado_ao_cartorio.sh` | Executar uma cópia do `encadeado.sh` com a atribuição literal de raiz e o caminho do lock reapontados e conferidos no preparo. Dar à fixture um dublê de `cron_run.sh` que registre a invocação efetiva. A prova de ordem deve ler esse registro. Hoje a marca `furo-rodou` vem depois de qualquer retorno, e o comando de produção continua no auxiliar chamado pelo encadeado. Preservar os três carimbos, a chegada tardia, a declaração em `crons.py` e o par rc `2` mais `ALARME`. `bin/tests/test_furo_encadeado_ao_cartorio.sh:24–76`; `bin/encadeado.sh:37,74–104`; `bin/cron_run.sh:5–13,22–35` |
| `test_rc_sem_colher_trava_vencida.sh` | Mudar só a pasta da fixture para `/tmp`. A fonte e o caminho dos imports já vêm do `bin` original, e cada medição já passa `--raiz` explicitamente. Preservar o carregamento do original, `--sem-mutantes` e os três mutantes. `bin/tests/test_rc_sem_colher_trava_vencida.sh:5–9,24–28,107–109,141–176` |
| `test_selo_nao_nasce_vazio.sh` | Manter as duas leituras de arquivos rastreados na candidata. Executar o caso que morde num repo descartável em `/tmp`, com o mesmo caminho relativo, `git add -N` e o mesmo filtro de `git ls-files`. Conferir o preparo antes de julgar o resultado. `bin/tests/test_selo_nao_nasce_vazio.sh:20–45,48–66` |
| `test_suite_pista_c16.sh`, `test_suite_pouso_na_pista.sh` | Mudar só a alocação de `T` para `/tmp`. A árvore exercitada, os dublês e as mutações já derivam de `T`, enquanto `R` fornece a fonte e, nos modos históricos, os blobs do Git. `bin/tests/test_suite_pista_c16.sh:4–12,158–168,262–311`; `bin/tests/test_suite_pouso_na_pista.sh:4–12,344–360,898–906,1006–1028` |

Para os **dois selos de linha de base**, emitir a base candidata em `/tmp` e sinalizar a ausência ou a necessidade de atualização da referência versionada. Manter a comparação de leitores e, no selo de juiz, o caso do juiz sem corte. O efeito de atualizar a referência versionada exige uma operação explícita fora da bateria. Para o **caso Git** de `test_suite_uma_vez_por_arvore.sh`, a mudança local é dar às chamadas reais um diretório de objetos gravável em `/tmp`, com os objetos originais como fonte de leitura, e manter as duas observações do índice real sem atualização opcional. `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:37–64`; `bin/tests/test_juiz_novo_tem_corte.sh:31–65`; `bin/tests/test_suite_uma_vez_por_arvore.sh:57–75`; `bin/arvore_hash.sh:20–28`

**JUIZ-FECHADA.** Executei o predicado do próprio wrapper em memória sobre o texto dos selos. Entre os 13, fecham **`test_codex_limite.sh`** e **`test_codex_sonda.sh`**. No caso Git adicional, fecha também **`test_suite_uma_vez_por_arvore.sh`**, por nomear `pre-push.sh`. A regra lê o texto da candidata e o da base em uso pelo inventário. A atribuição de construção ao Opus está na cláusula pétrea. `bin/tests/test_codex_limite.sh:5,8`; `bin/tests/test_codex_sonda.sh:2,11,108`; `bin/tests/test_suite_uma_vez_por_arvore.sh:77–79`; `bin/codex_pergunta.sh:293–302,347–357`; `CLAUDE.md:284–293`

## 4. Contraexemplos

- **`$R/logs` pode passar e `/tmp` pode falhar.** Mover apenas `T` para `/tmp`, com o wrapper ainda em `$R/bin`, dá rc `2` pela guarda de `LOGD` ou de resposta. O selo do wrapper exercita as duas recusas com a pasta existente e fora da raiz permitida. `bin/codex_pergunta.sh:228–237`; `bin/tests/test_codex_pergunta.sh:525–537`
- **`/tmp` pode passar e `$R/logs` pode falhar.** Uma raiz de fixture em `/tmp` com `logs/` real satisfaz a guarda e permite a escrita sob a montagem. O mesmo preparo sob a candidata somente leitura falha ao criar a pasta. Mesmo em árvore gravável, `logs/` como symlink dá rc `2`, condição que o selo do wrapper exercita. O verde de ponta a ponta dos selos após a mudança fica `[nao verificado]`. `bin/suite_impacto_host.sh:38–48`; `bin/tests/test_codex_limite.sh:9`; `bin/tests/test_codex_pergunta.sh:78–83,544–555`; `bin/codex_pergunta.sh:228–237`

A auditoria foi só de leitura. Rodei apenas os censos de leitura, sem plantar arquivos. Eles já mostram divergências independentes da montagem no material entregue: célula **7 contra 6**, chamado **2 escritores contra 0** e turno **5 sítios sem chamador contra 3**. A execução da bateria sob `bwrap` e a correspondência do material com o hash informado ficam `[nao verificado]`. `bin/tests/test_esmeril_celula_censo.sh:24–37`; `bin/esmeril_celula_censo_de_hoje.txt:5`; `bin/tests/test_esmeril_chamado_censo.sh:23–31,44–50`; `bin/esmeril_chamado_censo_de_hoje.txt:2`; `bin/tests/test_esmeril_turno_censo.sh:32–51`; `bin/esmeril_turno_censo_de_hoje.txt:5`

## 12/12 08:03 · sessao cfbc6410e124 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver o aval ao chat e segurar esta obra antes da próxima volta | onde: x_avais.txt:3

## Divergências do aval

1. **Intervalo (a), fonte do devido por pausa — nº 14 segue aberto.** “Mesma lista que `intervalo_cadastrado` já lê” esclarece que o julgamento usa as janelas individuais. Essa lista vem de `TipoEscala.pausas_do_dia`, que lê o cadastro do tipo. Para um dia com célula, `EscalaColaborador.pausas_do_dia` lê os marcos do DNA congelado. Quando as duas listas divergem, a instrução literal aponta para o cadastro do tipo e a L-020 dá autoridade aos marcos congelados. `x_avais.txt:3` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/ponto/juiz_batida.py:153` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:1184` · `app/escala/models.py:1200`
2. **Regra (d), endereço da montagem do TXT.** `classificar_export` é o classificador chamado pela porta. O outro nome citado, `montar_linhas`, existe no retrato da folha. A porta do TXT chama `montar_linhas_export`. A referência do aval deixa impreciso qual função está protegida pela ordem de preservar a porta. `x_avais.txt:3` · `app/folha/views.py:187` · `app/folha/views.py:237` · `app/folha/export.py:795` · `app/folha/export.py:869` · `app/folha/retrato_folha.py:1175`
3. **FOLHA, TXT fora da guarda.** O aval manda seguir ESPELHO-ONLINE “sem TXT de reposição”. O corte traz essa frase, mas a linha 158 do LEIS.md vivo diz expressamente “o TXT novo substitui e o anterior fica guardado”. A hierarquia declarada no próprio 0115 põe essa linha acima do corte. A guarda exclusiva de 09/2026, o caminho genérico fora dela e o aviso ao DP conferem. `x_avais.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:613`
4. **“Pronto em cada uma”, momento do DIFF.** O item 07 reafirma o corte 529 literal, que põe o DIFF sombra da competência 11 “antes de curar”. O rito de pronto põe o DIFF da mesma competência depois da bateria verde e do verificador. O texto deixa em aberto se há uma medição anterior à cura e outra posterior à verificação, embora a L-114 mande rodar o DIFF de impacto uma vez antes do apply. O gatilho `diferença > 0 = PAREI com número` está explícito. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` · `x_leis_vivo.md:156` [nao verificado]

## Conferência do 0105, item por item

| Nº | Veredito no 0115 |
|---|---|
| 01 | **RESOLVIDO.** “Devido = cadastrado, suprimido = devido - batido, sem tolerância” reproduz a L-031 complemento. A fonte da lista por pausa é o achado nº 1 acima. `x_avais.txt:3` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO.** “Flag segue adiada” consta do estado da L-031. O desconto do cadastrado segue a L-032, com zero indenizado no recorte pré-assinalado do aval. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` |
| 03 | **TRABALHO DO CONSTRUTOR.** “Um alinhamento pelo juiz” confere com a autoridade única da L-002. O segundo alinhamento é desvio da implementação. `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_verif_c10_r.md:14` |
| 04 | **TRABALHO DO CONSTRUTOR.** “Sem data civil” confere com o dia de início da L-085. As conversões remanescentes são do código. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO no texto.** “‘Não sei’ só no período pendente” delimita a ausência de resposta. O zero declarado do realizado e o teto zero de pontualidade continuam nos recortes expressos da L-103 e da L-093. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` · `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16` |
| 06 | **RESOLVIDO.** “Sem campo novo, C9 do juiz” confere com o corte anterior. `PeriodoCalculo` e `MotorBase.calcular_mes` existem na cópia. `x_avais.txt:5` · `app/docs/PROMPTS.md:3667` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` |
| 07 | **RESOLVIDO quanto ao gatilho.** “Diferença > 0 no DIFF = PAREI com número” restaura o literal do corte. A ordem da medição fica no achado nº 4 acima. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` |
| 08 | **TRABALHO DO CONSTRUTOR.** “Teto de HE por pausa suprimida volta à base” atribui a alteração de intervalo à INTERVALO. O teto adicional está na c10. `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| 09 | **TRABALHO DO CONSTRUTOR quanto à omissão.** “O comboio não pode criar colab sumido por exceção ou continue” trata o resultado exigido. O endereço da montagem no novo texto é o achado nº 2 acima. `x_avais.txt:3` · `app/ponto/services/fechamento.py:1529` · `app/folha/views.py:182` · `x_verif_c10_r.md:43` |
| 10 | **RESOLVIDO.** O furo apenas de intervalo continua pagável com a pergunta aberta pela L-033. O corte do miolo sustenta indenização sem resposta ou com recusa e preserva a pausa deslizante. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/folha/export.py:1299` |
| 11 | **RESOLVIDO no texto.** “‘Não sei’ só no período pendente, o lavrado fica” preserva os 30 min decididos mesmo se a pendência estiver na mesma rubrica. A perda dos 30 min no leitor da c10 é trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO.** “L-093 vence o dossiê (4 min)” fecha o teto do desconto em `480 − 476 = 4 min` no caso misto. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:53` |
| 13 | **TRABALHO DO CONSTRUTOR.** “Referência de linha corrigida pelo construtor” atribui a correção. O BACKLOG ainda aponta para `fechar_por_admin`. A declaração dos dois campos fica em `regua_cct.py`. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` |
| 14 | **SEGUE ABERTO.** O 0115 identifica a lista individual. A precedência entre essa lista e a célula congelada segue no achado nº 1 acima. `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:1184` |

## Demais cláusulas conferidas

- **Hierarquia e 2130.** A precedência `LEIS.md vivo > corte > dossiê/BACKLOG/brief` resolve o nº 12. O contrato conserva os dois campos do Sindicato, 5/10 na falta de valor e tolerância “por turno” em outra fatia. O BACKLOG registra “motor livre no escopo” e quatro invariantes. O texto integral do 2130 e a correspondência literal dos quatro invariantes [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635`
- **Dia do par e publicação.** A L-085 dá a falta e o DSR ao dia de início do turno. A L-115 dá papel posicional à última batida depois da pausa fechada. A L-097 preserva o trabalhado e o noturno da cauda, mantém a HE pendente e trava o TXT com HE pendente. Resultado integrado do c36 e passagem de D+1 pelo juiz [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:117` · `x_leis_vivo.md:119` · `x_leis_vivo.md:155`
- **Intervalo, SDF e par curto.** O corte das 11:15 manda descontar a duração cadastrada, inclusive o 60 padrão e a pausa sem janela fixa. A L-020 protege o DNA congelado. O resultado integrado para DNA legado sem chave [nao verificado]. A L-031 SDF exige cadastro com leitor no motor e o aval limita o uso do nome à lista de homologação. O par de dois minutos supera os 60 s da O316 e fica abaixo do piso de 15 min de gozo. Os 60 min indenizados correspondem ao exemplo com 60 min devidos. `x_avais.txt:3` · `app/docs/PROMPTS.md:3651` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:137` · `app/ponto/turnos.py:527`
- **Flag, oráculo e pronto.** `--motivo-exportada` existe e a ajuda diz que sem a opção a exportada recusa. A execução com vazio é trabalho do construtor. A L-034 trata do regime por empresa, com o regime vazio indo ao piso legal conforme o próprio estado da lei. Os itens 3–5 do brief do ORÁCULO e o brief c27 [nao verificado]. O instrumento tem pouso próprio pela L-105. A bateria é o certificado da L-114, e o opus final é exigido pela L-126. Bateria, verificador, DIFFs das empresas 2, 3 e 4 e opus da próxima volta [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_avais.txt:8` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `x_leis_vivo.md:84` · `x_leis_vivo.md:133` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156`

## Trabalho do construtor

- **03.** Consumir o alinhamento do juiz também na volta da pausa e na seleção com dois turnos. `app/ponto/motor_calculo_v2.py:2370` · `x_verif_c10_r.md:14`
- **04.** Remover as atribuições de dia civil nas portas apontadas. `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44`
- **05.** Preservar a causa quando folga ou previsto estão sem resposta. A c10 reproduziu 20 min de HE50 sem causa e zero de HE50 sem causa nos casos respectivos. `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16`
- **08.** Retirar da TOLERÂNCIA o teto de HE acrescentado para pausa suprimida. `x_verif_c10_r.md:13`
- **09.** Corrigir o caminho que pula o colaborador e conferir a chegada da causa à porta existente. `app/ponto/services/fechamento.py:1529` · `app/folha/views.py:182` · `x_verif_c10_r.md:43`
- **11.** Preservar no leitor os 30 min de HE50 lavrados quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11`
- **13.** Atualizar a referência do BACKLOG. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/core/regua_cct.py:74`
- **INTERVALO.** A cópia ainda usa `max(cadastro, piso)` e zera supressões de até 10 min. `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084`
- **FOLHA.** O comando omite o motivo vazio ao chamar o serviço, que pode seguir com a trilha “sem motivo declarado”. A recusa exigida pelo aval ainda precisa ser aplicada. `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:733` · `app/ponto/tests/test_o80_selo_l092.py:140`

A c10 `4bd0a9327` é a revisão identificada pelo BACKLOG e pelo laudo. A identidade Git do diretório `effbd15e44a89011d33a5620407b7ad195525e00`, a integração final do comboio e o comportamento em produção [nao verificado]. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

## 12/12 07:59 · sessao fd25a93af52f · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a cura e o censo em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1). O propositor pula a carga de células e vínculos quando faltam marcas vivas para preencher os marcos. Com marcas suficientes, usa as PKs do mesmo juiz e reaproveita a leitura das batidas. [propositor.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/propositor.py:360)

A projeção é **233 → 224 consultas** com três passagens pelo veto posicional. A frequência efetiva, o teto pós-cura e a execução dos REDs ficam **[nao verificado]**. [Censo e soma esperada](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:13)

- O mutante 01 remove o retorno antecipado. O RED esperado é `assert_not_called` na leitura das células. [Mutante 01](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_19/01-julga-com-marcas-insuficientes.patch:27) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a3.py:198) [nao verificado]
- O mutante 02 restaura a leitura das batidas por PK após o julgamento. O RED esperado é `assert_called_once`, com duas leituras. [Mutante 02](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_19/02-rele-batidas-por-pk.patch:34) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a3.py:206) [nao verificado]

## 12/12 07:55 · sessao 311cfbce3f20 · CODEX-UPDATE-1212-0750 · construtor · origem=Code

RESUMO: verde | proximo: nenhum | onde: app/prova_codex_0177.txt:1

Criei [prova_codex_0177.txt](/home/ronald/wt-codex-codex-update-1212-0750-075439/app/prova_codex_0177.txt:1) e conferi as quatro linhas por comparação direta. A linha 3 registra `batidas_apuraveis` com o número 3001 (`app/ponto/turnos.py:3001`), e a linha 4 contém `FIM` (`app/prova_codex_0177.txt:4`).

## 12/12 07:55 · sessao 0eaf0ac038f3 · CODEX-UPDATE-1212-0750 · sonda · origem=Code

RESUMO: verde | proximo: encerrar a prova de leitura | onde: app/relatorios/models.py:12

Na classe `RegistroPDFAuditavel`:

- `tipo` é um `CharField` que aceita `ESPELHO_LIVRE`, cujo valor é `espelho_livre`. `app/relatorios/models.py:40`, `app/relatorios/models.py:23`, `app/relatorios/models.py:28`
- `hash_sha256` é um `CharField` de até 64 caracteres, com `null=True` e `blank=True`. `app/relatorios/models.py:32`, `app/relatorios/models.py:33`, `app/relatorios/models.py:36`, `app/relatorios/models.py:37`
- `data_inicio` é um `DateField` com `null=True` e `blank=True`. `app/relatorios/models.py:56`

A saída fornecida conta colaboradores e dias de `ESPELHO_LIVRE` sem hash. Os valores abaixo foram transcritos do pedido. A conferência em produção fica como [nao verificado].

- `10 100 3000` — competência 10/2026, com 100 colaboradores e 3000 dias. [nao verificado]
- `11 31 961` — competência 11/2026, com 31 colaboradores e 961 dias. [nao verificado]
- `10+11 131 3961 colabs_sem_empresa_atribuivel 0` — total informado para as duas competências, com 131 colaboradores, 3961 dias e 0 colaboradores sem empresa atribuível. [nao verificado]

## 12/12 07:54 · sessao 2a1f6ea1a153 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a p32 com a tabela das oito quedas, as contas pela regra e a mensagem de commit. [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:7) [nao verificado]

- **E1–E5:** os três dublês agora declaram `intervalo_indenizavel=False`, o padrão do cadastro. [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:5)
- **F1 — A:** o pareador carimba a saída posicional. O teste C6c mantém a asserção original dos 660 min e do carimbo. [turnos.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/turnos.py:1065) · [C6c](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:3163) [nao verificado]
- **F2 e F3 — B:** F2 passa a esperar 180 min no primeiro par com pausa fixa e 240 min na outra ordem. F3 passa a esperar 10 h de HE100 feriado, com 9 h de HE100 noturna e 10,29 h noturnas legais. [F2](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p1.py:376) · [F3](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_feriado_um_juiz_porta.py:363)

O mutante remove o carimbo no fecho posicional e restaura o trecho da base. O RED previsto é `assertTrue(p.saida_posicional)` no C6c. Recorte p32, execução do mutante e certificação Code/Opus [nao verificado]. [Mutante](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p32/01-saida-posicional.patch:9) · [Asserção](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:3172)

## 12/12 07:53 · sessao b758d63f7418 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Corrigi o filtro do JV3 para `celula_id=cel.pk`, o campo inteiro declarado no modelo. O filtro inválido entrou na c81, e as asserções foram preservadas. [Teste](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:168) · [Modelo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/escala/models.py:1872) [nao verificado]

Só corrigir o filtro exporia a falha da asserção final. Por leitura, a pauta de cadastro exigia uma assinatura de TI que faltava na fixture, e a recusa revertia o carimbo. Cadastrei `sistema` no setor de TI da fixture para que o teste percorra a porta real. A cura ficou restrita ao teste, sem mutante de produção. [Fixture](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:126) · [Consumidor](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/reconciliador.py:1868) [nao verificado]

O censo lista os sítios examinados e encontrou apenas esse filtro inválido. O recorte c82 e o RED por asserção ficam para execução pelo Code [nao verificado]. [Relato e mensagem de commit](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:1) [nao verificado]

## 12/12 07:49 · sessao ad6f7c9403ac · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver ao chat as 5 divergencias antes da proxima volta do construtor | onde: x_avais.txt:4

# TOLERANCIA-SEM-LEITOR — CONFERE-RESPOSTAS-1112-0105

**Cinco divergências. Dos 13 achados anteriores, nove estão resolvidos pelo aval e quatro seguem abertos.** Uma divergência adicional é de referência à L-031. `x_avais.txt:1–7` · `x_confere_noite_r.md:8–13,33–37,43–44`

A conferência distingue a decisão normativa do aval da implementação na c10. A cópia está no diretório do hash informado, sem metadados Git para certificar sua identidade. A c10 é examinada pelo laudo anexado. Identidade Git, brief integral, árvore integrada, banco, logs e produção [nao verificado]. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3,52`

## 1. Divergências

### DIVERGENCIA 01 — referência ao adiamento da flag

- **Aval:** “a leitura da flag SEGUE ADIADA ate virar cadastro com trilha (LEIS.md:195, L-031 PELA-METADE)”. `x_avais.txt:2`
- **Lei citada:** “o cadastro TipoEscala.intervalo_indenizavel decidir; False = sem indenizacao”. A linha 195 registra a dívida. `x_leis_vivo.md:195`
- **Texto que efetivamente determina o adiamento:** “leitura da flag adiada ate virar cadastro com trilha”. `x_leis_vivo.md:79`

A decisão de adiar **CONFERE** com a L-031 vigente. A referência literal `:195` não contém a determinação atribuída a ela. O comentário do motor confirma o adiamento. `app/ponto/motor_calculo_v2.py:925–930`

### DIVERGENCIA 02 — corte 529 e condição do DIFF

- **Aval:** “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. `x_avais.txt:4`
- **Corte 529:** “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. `x_cortes_obra.txt:529` · `app/docs/CORTES.md:529`
- **Sequência nova:** “verificador sem bloqueio -> DIFF sombra comp 11 por empresa (2, 3, 4) -> opus final”. `x_avais.txt:7`

O aval mais novo distingue diferenças explicadas e inexplicadas. Pela hierarquia, essa decisão posterior prevalece. Entretanto, o corte 529 citado não contém essa distinção e exige medição **antes de curar**. O aval não esclarece se essa medição anterior permanece cumulativa com o DIFF posterior ao verificador. `x_avais.txt:1,4,7` · `app/docs/BACKLOG.md:798`

O exemplo semanal do dossiê movimenta **0 → 15 min de HE50**. A cópia aplica `10 × 5 = 50` minutos de tolerância semanal nesse cenário. `x_dossie.md:9–13` · `app/ponto/motor_calculo_v2.py:3462–3472`

### DIVERGENCIA 03 — garantia do universo mensal/TXT

- **Aval:** “dia sem julgamento nunca tira o colab do mensal nem do TXT; vira ‘nao sei’ e a porta do export barra com a lista”. `x_avais.txt:2–3`
- **Código:** `propagar_falha=False` e, diante da exceção por colaborador, `continue`. `app/ponto/services/fechamento.py:627–632,1529–1537`
- **Consumidor:** a view recebe somente `.values()` do recálculo e entrega esses mesmos objetos à classificação e à montagem do TXT. `app/folha/views.py:181–188,234–237`

O laudo da c10 confirma que a porta não consome `pendencias_apuracao`. A trava existente de HE consulta outra pendência, condicionada a cadastro e limite. O aval retirou a referência antiga à linha da view, mas a garantia continua sem correspondência no caminho examinado. `x_verif_c10_r.md:42–43` · `app/folha/porta_export.py:556,717–727,781–788`

Quantidade de colaboradores efetivamente omitidos em produção [nao verificado].

### DIVERGENCIA 04 — pendência parcial na mesma rubrica

- **Aval:** “dia sem julgamento [...] vira ‘nao sei’” e “ausencia = ‘nao sei’, nunca 0”. `x_avais.txt:2,4`
- **L-095:** “todo leitor le; ninguem recalcula”. `x_leis_vivo.md:115`
- **Laudo c10:** dois períodos no mesmo dia, **30 min de HE50 decididos**, outro período pendente, **0,5 h gravada** e `extras_50=None` no leitor. `x_verif_c10_r.md:11`

O aval trata o dia sem julgamento. Não explicita o alcance do “não sei” quando parte da mesma rubrica já foi decidida. O caso documentado continua contrariando a leitura do valor lavrado pela L-095 e a autoridade única da L-002. `x_leis_vivo.md:60,115` · `app/ponto/services/dia_pago.py:947–963`

### DIVERGENCIA 05 — endereço do diagnóstico no BACKLOG vivo

- **BACKLOG:** os dois campos não chegam ao cálculo, “declarado em `chamados/services/validacao.py:610`”. `x_backlog_linha.txt:1`
- **Código na linha citada:** `perg.fechar_por_admin(autor)`. `app/chamados/services/validacao.py:610`
- **Declaração localizada:** o comentário sobre a tolerância de marcação está em `app/chamados/services/validacao.py:1240–1242`. A declaração dos **dois campos** em `SEM_EFEITO_NO_CALCULO` está em `app/core/regua_cct.py:72–76`.

O diagnóstico da falta de leitor confere. O endereço permanece incorreto e o aval novo não o aborda. `x_avais.txt:4` · `app/docs/BACKLOG.md:1834`

## 2. Conferência dos demais itens do aval

| Item | Veredito e fundamento |
|---|---|
| Hierarquia e substituições | **CONFERE.** O 0105 substitui integralmente os três avais nomeados e preserva os quatro invariantes do 2130. A leitura do escopo é literal pela L-004. O texto integral original do 2130 [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:62` |
| Invariante (a), juiz único | **CONFERE.** O comando de um alinhamento pelo turno julgado preserva a distinção entre o juiz do turno, `_match_marcos` e `MotorBase.aplicar_tolerancia`. A segunda seleção medida na c10 continua sendo defeito de implementação. `x_avais.txt:4` · `x_leis_vivo.md:60,69,97` · `app/core/juizes.py:216–225` · `app/escala/utils.py:617–626` · `x_verif_c10_r.md:14` |
| Invariante (b), dia julgado | **CONFERE.** “sem mapa = ‘nao sei’” está de acordo com a L-085. A cópia ainda usa `_ent.date()` e `entrada_local.date()` como substitutos. A lavratura também conserva uma conversão civil na falta do mapa. `x_avais.txt:4` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1052–1054,2660–2663` · `app/ponto/services/dia_pago.py:126–132` |
| Invariante (b), ausência | **CONFERE** para ausência de julgamento. Continuam expressamente distintos o previsto zero decidido da L-093, o realizado zero declarado da L-103 e a tela sem número da L-102. A cópia ainda reúne ausência de vínculo, folga e template incompleto em zero. `x_avais.txt:4` · `x_leis_vivo.md:75,113,130–131` · `app/escala/utils.py:2417–2432` · `x_verif_c10_r.md:15–17` |
| Invariante (c), flag | **CONFERE** quanto ao mérito. A L-031 complemento determina indenização da batida a menor “qualquer que seja `TipoEscala.intervalo_indenizavel`”. A leitura da flag permanece adiada. Ressalva da divergência 01. `x_avais.txt:2,4` · `x_leis_vivo.md:79–80` |
| Invariante (c), tolerância | **CONFERE.** Os dois campos existem, com valores 5/10. O contrato preserva o piso legal quando falta valor, exclui tolerância por turno e mantém separadas as tolerâncias de classe A/B e intrajornada. `app/core/models.py:59–62` · `app/core/regua_cct.py:39–46` · `app/docs/PROMPTS.md:3635` · `x_cortes_obra.txt:529` |
| Invariante (c), C9 e escritor | **CONFERE** como direção de construção. `MotorBase.calcular_mes` existe, obtém os turnos do juiz e publica o mapa da jornada. `PeriodoCalculo` não declara `c9`, coerentemente com “sem campo novo”. A implementação específica do C9 com escritor único na integração [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:65` · `app/docs/PROMPTS.md:3658,3667` · `app/ponto/motor_calculo_v2.py:208–266,2518,2599–2602,2744,3011` |
| Invariante (d), DIFF | **DIVERGENCIA 02** quanto à atribuição ao corte 529 e à sequência de medição. O DIFF como medida de impacto confere com a L-114. `x_avais.txt:4,7` · `x_leis_vivo.md:156` · `app/docs/CORTES.md:529` |
| Célula soberana | **CONFERE.** O aval não autoriza reescrever DNA nem criar marcos. Há leitor das pausas do dia pelo DNA congelado e leitor dos overrides do cadastro. `x_avais.txt:2,4` · `x_leis_vivo.md:71,121` · `app/escala/models.py:281–308,1177–1200` |
| Escritor único de intervalo | **CONFERE.** INTERVALO recebe a autoria exclusiva. O teto de HE acionado pela pausa suprimida, introduzido na TOLERANCIA c10, permanece bloqueio documentado de implementação. `x_avais.txt:2–3` · `x_leis_vivo.md:65,82` · `x_verif_c10_r.md:13,31` |
| Regra (d), furo exclusivo de intervalo | **CONFERE.** A L-033 garante dia pagável com E/S batidas e pergunta aberta sem bloqueio. A porta exige que somente a pausa esteja faltando. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1274–1281,1295–1299` |
| Pergunta do miolo | **CONFERE** quanto à manutenção da pergunta. O corte existente prevê uma pergunta pelo sinal da célula e excepciona a pausa deslizante. A política indenizatória anterior cede à decisão posterior do 0105 no não batido. `app/docs/CORTES.md:424` · `x_avais.txt:1–2` · `x_leis_vivo.md:79,82–83` |
| Piso do par curto | **CONFERE** quanto à manutenção do filtro. O piso executável é **15 min**. O par S01:00/E01:02 não alcança esse piso. Resultado integrado de 60 min [nao verificado]. `x_avais.txt:2` · `app/ponto/turnos.py:478–482,488–493,525–529` |
| GUARDA_COMPETENCIA | **CONFERE.** A linha vigente é 09/2026. A entrada de 10 foi retirada. O laudo declara a guarda e seus guardas intactos na c10. `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53,747–779` · `x_verif_c10_r.md:50` |
| DINHEIRO e ESPELHO-ONLINE | **CONFERE.** O corte de 03/12 dispensa DIFF antecipado como trava de apply, prevê lista ao DP no ato e dispensa TXT de reposição fora da guarda. `--motivo-exportada` existe e é repassado ao serviço. A guarda conserva a exceção própria. `x_avais.txt:5` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| Pronto em cada uma | **CONFERE** como sequência de conferência, preservados o certificado pela bateria, os REDs com mutantes, a suíte verde e o opus final. O contrato da obra especifica DIFF de 8069 e HE. A sequência não declara dispensa dessas condições. `x_avais.txt:7` · `x_leis_vivo.md:138,149,156` · `app/docs/PROMPTS.md:3635` · `CLAUDE.md:154–161` |
| Parada e fila | **CONFERE.** A divergência estaciona somente a obra atingida. A fila continua. `x_avais.txt:7` · `x_leis_vivo.md:140` · `CLAUDE.md:168,174–177` |

## 3. Destino dos 13 achados da conferência anterior

| Nº | Situação | Confronto |
|---|---|---|
| 01 | **RESOLVIDO** | “flag so no nao batido”. O complemento prevalece sobre a redação anterior do 2130. `x_confere_noite_r.md:8` · `x_avais.txt:4` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO** | “a leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. O campo nasce `False` e o juiz repassa o booleano. A identificação de defaults antigos deixa de ser condição desta obra. Ressalva da nova divergência de referência. `x_confere_noite_r.md:33` · `x_avais.txt:2` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` |
| 03 | **RESOLVIDO** | “um alinhamento so, pelo juiz do turno”. A duplicidade da c10 fica expressamente vedada. `x_confere_noite_r.md:9` · `x_avais.txt:4` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO** | “sem data civil (sem mapa = ‘nao sei’)”. Abrange a atribuição do dia nas consultas ainda apontadas pelo laudo. `x_confere_noite_r.md:10` · `x_avais.txt:4` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO** | “ausencia = ‘nao sei’, nunca 0”. Os casos de **20 min de HE50 sem causa** e **HE50 zero sem causa** ficam identificados como inconformidades da c10. `x_confere_noite_r.md:11` · `x_avais.txt:4` · `x_verif_c10_r.md:15–17` |
| 06 | **RESOLVIDO** | “sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes”. Sai a exigência ambígua de `PeriodoCalculo.c9`. `x_confere_noite_r.md:12` · `x_avais.txt:4` · `app/ponto/motor_calculo_v2.py:208–266,2518` |
| 07 | **SEGUE ABERTO** | O critério posterior está expresso, mas o corte citado exige parada com diferença positiva e medição anterior à cura. Divergência 02. `x_confere_noite_r.md:13` · `x_avais.txt:4,7` · `x_cortes_obra.txt:529` |
| 08 | **RESOLVIDO** | “INTERVALO (escritor unico de intervalo no comboio)”. A autoria está definida. Retirada efetiva do teto introduzido na TOLERANCIA c10 [nao verificado]. `x_confere_noite_r.md:34` · `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| 09 | **SEGUE ABERTO** | “Universo do TXT pela regra (d), sem citar linha” elimina o endereço anterior. Persiste a possibilidade de omissão pelo recálculo e falta a ligação da lista ao export. Divergência 03. `x_confere_noite_r.md:35` · `x_avais.txt:2–3` · `x_verif_c10_r.md:43` |
| 10 | **RESOLVIDO** | “dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra”. A exceção está expressa. `x_confere_noite_r.md:36` · `x_avais.txt:2` · `x_leis_vivo.md:83` |
| 11 | **SEGUE ABERTO** | O aval não individualiza a pendência parcial da mesma rubrica. Permanecem os **30 min decididos** ocultados pelo leitor da c10. Divergência 04. `x_confere_noite_r.md:37` · `x_verif_c10_r.md:11` · `x_leis_vivo.md:115` |
| 12 | **RESOLVIDO** | “LEIS.md vivo > dossie/BACKLOG”. A L-093 limita os descontos do caso misto a **480 − 476 = 4 min**. A exigência de **8 min de atraso final** do dossiê cede. A L-093 não determina, isoladamente, a HE50. `x_confere_noite_r.md:43` · `x_avais.txt:1` · `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `app/ponto/motor_calculo_v2.py:1334–1344,3477–3480` |
| 13 | **SEGUE ABERTO** | Permanece a atribuição a `validacao.py:610`, onde o código fecha uma pergunta. Divergência 05. `x_confere_noite_r.md:44` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610,1240–1242` |

## 4. Fecho

**PAREI somente nesta obra, para devolução das cinco divergências ao chat.** O último verificador anexado registra três bloqueios da c10. A aprovação da próxima volta, a suíte com ORM, a integração, o DIFF sombra da competência 11 por empresa e o opus final permanecem [nao verificado]. `x_avais.txt:7` · `x_backlog_linha.txt:1` · `x_verif_c10_r.md:1–3,52` [nao verificado]

## 12/12 07:45 · sessao 8273b6a9c2a6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 11 | proximo: devolver ao chat antes da próxima volta do construtor | onde: x_avais.txt:1

**Conferência somente leitura.** A cópia local não tem metadados Git disponíveis, então sua identidade com o hash informado fica [nao verificado]. Não criei o `r.md`, conforme a regra de não criar arquivos; abaixo está o conteúdo do relatório. Referências aos anexos fornecidos apontam para o texto raspado, não para arquivos locais.

## Aval item a item

1. **CONFERE — hierarquia.** O aval declara `LEIS.md vivo > dossie/BACKLOG` e `corte mais novo > mais velho`. Isso corresponde à hierarquia informada e é compatível com a instrução de que divergências resolvidas pela hierarquia podem conferir. `x_avais.txt:1`

2. **DIVERGENCIA — pausa batida a menor e L-031.** O aval diz “devido = o cadastrado” e, em seguida, “cura o max(cadastro, piso)”. O texto vivo fornecido para L-031 complemento define o devido pelo cadastro; o aval não explica como aplicar o máximo quando cadastro e piso diferem. A relação entre essas duas instruções fica sem resolução explícita. `x_avais.txt:1` · `x_leis_vivo.md:80`

3. **CONFERE — referência L-031 em `LEIS.md:80`.** No LEIS vivo fornecido, a linha 80 existe e contém o complemento para intervalo batido a menor. O código local disponível documenta uso de `max(cadastro, piso)` em outro ponto, mas isso não comprova que a lei tenha esse texto nem substitui a referência ao LEIS vivo fornecido. `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/motor_calculo_v2.py:2051–2056`

4. **CONFERE — não batido, L-031 e L-032.** O aval mantém a leitura da flag adiada até cadastro com trilha e atribui ao não batido o pré-assinalado da L-032. Isso corresponde ao estado descrito para L-031 e ao texto da L-032 no LEIS vivo fornecido. No código, o motor ainda declara que não lê `intervalo_indenizavel`; o juiz apenas repassa a flag. `x_avais.txt:1` · `x_leis_vivo.md:79–80` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/juiz_batida.py:425–430`

5. **DIVERGENCIA — item (c), SDF.** O aval autoriza a lista SDF da competência 11 a usar o nome da escala para a homologação, mas diz que o motor só age pelo cadastro. O L-031 (SDF) fornecido exige cadastro com nome e leitor, e não reconhecimento por nome de texto. O aval não distingue como a lista pode usar o nome sem introduzir esse critério no julgamento da homologação. `x_avais.txt:1` · `x_leis_vivo.md:81`

6. **CONFERE — item (d), furo só de intervalo.** O aval diz que, com E/S batidas e furo somente de intervalo, o dia é pagável e não barra. Isso corresponde ao texto de L-033 fornecido. O código local contém isenção de retenção para furo somente de pausa. `x_avais.txt:1` · `x_leis_vivo.md:83` · `app/folha/export.py:1274–1281` · `app/folha/export.py:1284–1299`

7. **DIVERGENCIA — invariante (d) e corte 529.** O aval manda seguir a regra (d) para o universo do TXT, mas não dá o critério numérico que encerra a diferença do DIFF. O corte 529 fornecido diz “diferença > 0 = PAREI com número”; a regra do aval “diferença explicada por lei escrita segue com a lista” não esclarece se essa condição do corte foi alterada ou como se comparam os resultados. `x_avais.txt:1` · `x_cortes_obra.txt:529`

8. **DIVERGENCIA — uma seleção pelo juiz do turno.** O aval pede “um alinhamento só, pelo juiz do turno”. O laudo anterior reporta duas seleções em Comercial e alinhamento por posição em `variacoes_do_turno`; o aval não identifica a função ou a rota que elimina esses casos. A declaração de intenção não confirma que o código atende ao critério. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:14,50`

9. **DIVERGENCIA — nenhuma data civil como fallback.** O aval proíbe fallback por data civil, mas o código local ainda usa `entrada_local.date()` ao preencher `data_jornada` quando o mapa do juiz não tem a entrada. A consulta avulsa também retorna `_ent.date()` sem mapa. `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:1052–1054` · `app/ponto/motor_calculo_v2.py:2660–2663`

10. **DIVERGENCIA — ausência vira “não sei”.** O aval determina “sem julgamento nunca tira o colab do mensal nem do TXT”. O código de exportação recebe os fechamentos devolvidos pelo recálculo e monta o TXT a partir dessa mesma lista; o laudo anterior relata que exceção pode retirar o colaborador dessa lista. Assim, o texto do aval não confere com o caminho de código descrito. `x_avais.txt:1` · `x_verif_c10_r.md:1` · `app/folha/views.py:181–188,231–237` · `app/ponto/services/fechamento.py:627–632`

11. **DIVERGENCIA — “não sei” e dinheiro já decidido.** O aval define o caso do dia sem julgamento, mas não diz como a leitura diária deve conservar a parcela decidida de outro período na mesma rubrica quando um período tem pendência. O achado anterior reporta 0,5 h gravada e leitura `extras_50=None`; esse caso não é resolvido pelo trecho do aval citado. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:1`

12. **DIVERGENCIA — escritor único `MotorBase.calcular_mes`.** O aval diz que C9 é lido do juiz do turno e nomeia `MotorBase.calcular_mes` como escritor único, mas não esclarece se C9 é um campo novo ou uma decisão existente. `PeriodoCalculo` não declara campo C9 no código local. Fica uma decisão de integração para o construtor. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `app/ponto/motor_calculo_v2.py:208–266`

13. **DIVERGENCIA — conflito entre L-093, corte 529 e caso misto.** O dossiê pede resultado final de 8 min de atraso e 4 min de HE50 no caso misto; L-093 limita a soma dos descontos a previsto menos trabalhado, e o corte 529 estabelece a regra de 5/10 por marca e por dia. O aval não decide expressamente qual resultado prevalece para esse caso. `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_avais.txt:1`

14. **DIVERGENCIA — endereço do diagnóstico no BACKLOG.** O backlog fornecido atribui a falta de leitor a `chamados/services/validacao.py:610`; o código local e o achado anterior situam ali outro comando, enquanto a referência à tolerância está em outras linhas. O aval não corrige nem resolve esse endereço. `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240–1242`

15. **CONFERE — guarda de competência e dinheiro, quanto ao texto do aval.** O aval mantém 09 sob guarda e manda usar o caminho genérico para exportada fora da guarda, com aviso ao DP. A lei fornecida distingue a guarda de competência e o tratamento fora dela. A execução real e qualquer DIFF de produção ficam [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:1541–1549`

16. **CONFERE — instrumento do oráculo fora do pacote.** O aval classifica o oráculo como instrumento, com pouso próprio após o comboio, em linha com L-105. Se a implementação ou o pouso ocorreu fica [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:149` [nao verificado]

17. **CONFERE — “Pronto em cada uma”.** A sequência declarada é verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4, e opus final. É uma ordem explícita no aval. A execução dessas etapas fica [nao verificado]. `x_avais.txt:1`

## Achados da conferência anterior

- **Achado 01 — SEGUE ABERTO.** A regra nova limita a flag ao não batido, mas não resolve a discrepância identificada entre o invariante do 2130 (“só pela flag”) e o tratamento de pausa batida a menor; há ainda a divergência entre “devido cadastrado” e “max(cadastro, piso)”. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:80`
- **Achado 02 — RESOLVIDO pelo aval.** O aval manda adiar a leitura da flag até cadastro com trilha e descarta o “True indeniza” do 0015. A existência de trilha no estoque antigo segue [nao verificado]. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:79`
- **Achado 03 — SEGUE ABERTO.** “Um alinhamento só” é a regra escrita, mas o laudo anterior registra duas seleções no Comercial e seleção por posição. O aval não demonstra a correção dessas rotas no código. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:14,50`
- **Achado 04 — SEGUE ABERTO.** O aval proíbe data civil como fallback, mas a cópia ainda usa `entrada_local.date()` e `_ent.date()` nesses caminhos. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:1052–1054` · `app/ponto/motor_calculo_v2.py:2660–2663`
- **Achado 05 — SEGUE ABERTO.** O aval exige “não sei”, porém o código local mantém inicialização em zero para a pausa e a conversão da ausência de previsto em zero reportada no laudo anterior. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:1` · `app/ponto/motor_calculo_v2.py:1479–1507`
- **Achado 06 — SEGUE ABERTO.** O aval nomeia um escritor para C9, mas não define se C9 precisa de campo; a classe local não o declara. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:208–266`
- **Achado 07 — SEGUE ABERTO.** O aval não define como conciliar a regra do DIFF com a parada numérica do corte 529. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_cortes_obra.txt:529`
- **Achado 08 — RESOLVIDO pelo aval.** O aval devolve os casos de intervalo à base e os retira dos testes desta obra. `x_confere_noite_r.md:1` · `x_avais.txt:1` [nao verificado]
- **Achado 09 — SEGUE ABERTO no código.** O aval estabelece que o TXT segue a regra (d) e que ausência não tira o colaborador. O fluxo local ainda passa ao classificador e à montagem somente os objetos devolvidos pelo recálculo; a garantia de lista de pendências não aparece nessas chamadas. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/folha/views.py:181–188,231–237`
- **Achado 10 — RESOLVIDO pelo aval.** O aval explicita que, com E/S batidas e furo somente de intervalo, o dia é pagável e não barra, como L-033. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:83`
- **Achado 11 — SEGUE ABERTO.** “Não sei” no dia não define como preservar no leitor a parcela já decidida de outro período da mesma rubrica, o conflito específico relatado no laudo. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:1`
- **Achado 12 — SEGUE ABERTO.** O aval não arbitra o resultado misto de 8 min de atraso frente ao teto da L-093 e ao corte 529. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529`
- **Achado 13 — SEGUE ABERTO.** O aval não corrige a referência incorreta de linha no BACKLOG. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_backlog_linha.txt:1`

**Resultado:** 7 achados anteriores seguem abertos (03, 04, 05, 06, 07, 09, 11, 12 e 13: são 9); há divergências no texto ou na compatibilidade com o código nos itens 2, 5 e 7–14. A quantidade indicada na primeira linha é **11 achados não resolvidos**: 9 anteriores em aberto e 2 divergências adicionais do item a item que não estavam resolvidas pelo aval. Os pontos sobre execução, dados de produção, identidade Git e integração final permanecem [nao verificado].

## 12/12 07:43 · sessao f02fae884623 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_cortes_obra.txt:529

**DIVERGENCIA 1 — momento do DIFF.** O corte 529 manda, para `aplicar_tolerancia`, “antes de curar” fazer DIFF na sombra da competência 11; o aval ordena “verificador sem bloqueio → DIFF sombra comp 11 por empresa → opus final”. Como o verificador examina a obra construída, a ordem do aval coloca esse DIFF depois da cura, enquanto o corte o coloca antes. A frase posterior sobre diferença explicada por lei resolve o critério de parada do DIFF, mas não diz que substitui a exigência anterior quanto ao momento. `x_cortes_obra.txt:529` · `x_avais.txt:8` · `x_avais.txt:11`

**DIVERGENCIA 2 — caso misto e L-093.** O dossiê exige resultado final de **8 min de atraso e 4 min de HE50** para previsto 480 e trabalhado 476; a L-093 limita atraso mais saída antecipada ao déficit, aqui **4 min**. O aval declara que o LEIS vivo prevalece sobre o dossiê, mas não trata desse caso nem retira expressamente o resultado de 8 do contrato; o corte 529 citado pelo dossiê estabelece 5/10 e não contém essa exceção à L-093. A hierarquia identifica qual texto prevalece, mas o RED conflitante continua no contrato entregue ao construtor. `x_dossie.md:30` · `x_dossie.md:37` · `x_dossie.md:53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_avais.txt:1`

**DIVERGENCIA 3 — dinheiro decidido ocultado.** O aval exige “não sei” para dia sem julgamento; a L-095 exige que todo leitor leia o dinheiro lavrado. O laudo c10 registra, no mesmo dia e rubrica, **0,5 h de HE50 gravada** e `extras_50=None` no leitor, porque a pendência de outro período ocultou a parcela decidida. O aval não esclarece esse caso nem há prova de que a c10 o tenha corrigido. `x_avais.txt:4` · `x_avais.txt:8` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11`

**DIVERGENCIA 4 — endereço do diagnóstico.** O BACKLOG atribui a declaração de falta de leitor a `chamados/services/validacao.py:610`; nessa linha da cópia há `perg.fechar_por_admin(autor)`. A declaração sobre a tolerância de marcação está em `validacao.py:1240`, e a lista dos dois campos sem efeito está em `regua_cct.py:74`. O aval não corrige o endereço. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74`

## Conferência do aval

- **CONFERE — hierarquia e escopo.** O aval declara LEIS vivo acima de dossiê/BACKLOG e corte mais novo acima de mais velho. Assim, a previsão do dossiê de zero para pausa batida a menor cede à L-031 complemento: devido cadastrado menos batido, sem tolerância, qualquer que seja a flag. A leitura direta da CCT e do brief integral está [nao verificado]. `x_avais.txt:1` · `x_avais.txt:2` · `x_leis_vivo.md:80`

- **CONFERE — flag, não batido e pergunta.** A L-031 diz que a leitura da flag foi adiada até cadastro com trilha; a L-032 manda descontar o intervalo cadastrado; a L-033 mantém pagável o dia com entrada e saída batidas e somente furo de intervalo, com a pergunta aberta. O aval reproduz essas decisões e retira o “True indeniza” do texto substituído. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83`

- **CONFERE — SDF e par curto.** A L-031 SDF exige reconhecimento por cadastro da escala, nunca pelo nome textual, e prevê zero de indenização para SDF reconhecido; o aval reserva o nome à lista de homologação. O piso do par curto consta do pareador da cópia. A lista real e o cadastro SDF de produção estão [nao verificado]. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:81` · `app/ponto/turnos.py:478` · `app/ponto/turnos.py:527`

- **CONFERE — invariantes de juiz e dia.** Um alinhamento pelo juiz do turno, ausência de fallback civil e “não sei” sem resposta são compatíveis com a autoridade única e o dia de início. A cópia ainda contém fallback civil; o laudo aponta duas seleções e defaults sem causa na c10. O aval define o resultado exigido, mas a correção na próxima árvore está [nao verificado]. O texto integral original do 2130, além dos trechos reproduzidos na conferência anterior, está [nao verificado]. `x_avais.txt:8` · `x_leis_vivo.md:60` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:14`

- **CONFERE — C9 e escritor.** O aval esclarece que não pede campo novo: C9 vem do juiz do turno e o escritor indicado é `MotorBase.calcular_mes`. A classe `PeriodoCalculo` da cópia não declara `c9`; a existência do método indicado e a direção de ler o C9 do juiz conferem. A integração e a unicidade efetiva depois da alteração estão [nao verificado]. `x_avais.txt:8` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` · `app/docs/PROMPTS.md:3667`

- **CONFERE — regra (d), como contrato.** O aval manda conservar o colaborador no mensal e no universo do TXT, apresentar “não sei” e barrar na porta com lista; excetua o furo exclusivo de intervalo, conforme L-033. Na cópia, a view usa a lista devolvida pelo recálculo, e o tratamento de exceção pode pular colaborador; o laudo também não encontrou ligação da lista nova à porta. Portanto, a regra está esclarecida, mas sua implementação e a população efetiva de produção estão [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:83` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43`

- **CONFERE — guarda e ESPELHO-ONLINE.** A cópia declara somente 09/2026 na `GUARDA_COMPETENCIA`; ESPELHO-ONLINE estende à exportada fora da guarda a lista no ato, sem DIFF antecipado como portão e sem TXT de reposição. Isso sustenta a frase do aval, inclusive diante do texto anterior de DIFF e TXT na L-113 x DINHEIRO 2. O serviço existente aceita `motivo_exportada`; uma opção literal `--motivo-exportada` existe em comando específico, mas o comando genérico pretendido pelo aval está [nao verificado]. Estado de exportação em produção está [nao verificado]. `x_avais.txt:9` · `x_leis_vivo.md:158` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:628` · `app/ponto/management/commands/aplicar_09_corte_b.py:170`

- **CONFERE — instrumento e pronto, com a ressalva da divergência 1.** A L-105 separa pouso de instrumento e produto; o aval põe ORÁCULO em pouso próprio, depois do comboio. Verificador, DIFF por empresa 2, 3 e 4 e opus são exigências expressas do aval; seus resultados estão [nao verificado]. A L-114 também exige bateria pela regra para certificar cálculo; o aval não declara sua dispensa. `x_avais.txt:10` · `x_avais.txt:11` · `x_leis_vivo.md:135` · `x_leis_vivo.md:154` [nao verificado]

- **CONFERE — célula soberana e escritor do intervalo, no texto.** O aval não autoriza reescrever DNA da célula e atribui intervalo a um escritor; isso é compatível com a L-020 e com a regra de escritor único. A c10 ainda contém alteração de teto acionada por pausa, apontada no laudo; sua retirada na integração está [nao verificado]. `x_avais.txt:2` · `x_avais.txt:6` · `x_leis_vivo.md:65` · `x_leis_vivo.md:70` · `x_verif_c10_r.md:13`

## Cada achado anterior

“Resolvido” abaixo significa **resolvido no texto do aval**, não prova de código corrigido.

| Achado | Situação |
|---|---|
| **01 — alcance da flag** | **RESOLVIDO:** “01 flag só no não batido”; complemento prevalece sobre a formulação do 2130. `x_avais.txt:8` · `x_leis_vivo.md:80` |
| **02 — flag e default antigo** | **RESOLVIDO:** leitura segue adiada até cadastro com trilha; não batido segue pré-assinalado. `x_avais.txt:3` |
| **03 — duas seleções** | **RESOLVIDO no contrato:** “um alinhamento só, pelo juiz do turno”. Correção da c10 [nao verificado]. `x_avais.txt:8` · `x_verif_c10_r.md:14` |
| **04 — data civil** | **RESOLVIDO no contrato:** “sem data civil (sem mapa = ‘não sei’)”. Correção da cópia [nao verificado]. `x_avais.txt:8` · `app/ponto/motor_calculo_v2.py:1054` |
| **05 — ausência vira zero** | **RESOLVIDO no contrato:** “ausência = ‘não sei’, nunca 0”. Os resultados da c10 continuam registrados no laudo. `x_avais.txt:8` · `x_verif_c10_r.md:15` |
| **06 — campo e escritor C9** | **RESOLVIDO:** “sem campo novo”, leitura do juiz e escritor `MotorBase.calcular_mes`. `x_avais.txt:8` |
| **07 — critério numérico do DIFF** | **RESOLVIDO quanto ao critério:** diferença explicada por lei segue com lista; diferença sem lei para. A **divergência 1** acima permanece quanto ao momento da medição. `x_avais.txt:8` · `x_cortes_obra.txt:529` |
| **08 — escritor único da pausa** | **RESOLVIDO no contrato:** o aval nomeia INTERVALO como escritor único. A alteração da c10 apontada no laudo ainda precisa ser retirada ou conferida na integração [nao verificado]. `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| **09 — mensal e TXT** | **RESOLVIDO no contrato:** ninguém sai do mensal ou TXT por dia sem julgamento; a porta barra com lista. A ligação efetiva da c10 continua sem prova. `x_avais.txt:5` · `x_verif_c10_r.md:43` |
| **10 — quais pendências barram** | **RESOLVIDO:** furo só de intervalo com entrada e saída batidas é pagável e não barra. `x_avais.txt:5` · `x_leis_vivo.md:83` |
| **11 — pendência apaga decidido** | **SEGUE ABERTO:** o aval não responde à coexistência de valor decidido e pendência na mesma rubrica; ver divergência 3. `x_avais.txt:5` · `x_verif_c10_r.md:11` |
| **12 — resultado final misto** | **SEGUE ABERTO:** o RED de 8 min continua em conflito com o teto de 4 min da L-093; ver divergência 2. `x_dossie.md:30` · `x_leis_vivo.md:113` |
| **13 — endereço no BACKLOG** | **SEGUE ABERTO:** o aval não corrige a referência incorreta; ver divergência 4. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` |

A identidade Git da cópia não pôde ser conferida: `git rev-parse HEAD` informou que o diretório não é um repositório; a correspondência dos arquivos ao hash informado fica **[nao verificado]**. Nenhum arquivo foi criado, editado ou apagado.

## 12/12 07:42 · sessao 432693d0baaa · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver os achados ao chat antes da proxima volta de TOLERANCIA | onde: x_avais.txt:7

Conferência do aval `CONFERE-RESPOSTAS-1112-0105` para **TOLERANCIA-SEM-LEITOR** e os itens comuns. Dos 13 achados anteriores, **6 foram resolvidos pelo texto e 7 seguem abertos**. A contagem inclui **3 divergências novas**. As referências `app/...` são da cópia; os resultados da c10 vêm do laudo. A identidade Git da cópia, o brief integral, a árvore integrada e o estado de produção ficam [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:3`

## Conferência do aval

| Item | Veredito |
|---|---|
| Hierarquia e quatro invariantes | **CONFERE** a hierarquia declarada e o pouso de TOLERANCIA depois de PAR+INTERVALO. Juiz único e escritor único têm lastro literal na L-002, “leem a MESMA autoridade”, e na L-007, “1 escritor canonico”. O dia julgado tem lastro na L-085, “A JORNADA PERTENCE AO DIA DE INICIO”. A exceção à flag está expressa no aval. Para ausência de julgamento e DIFF, ver 15 e 07. O literal integral do 2130 [nao verificado]. `x_avais.txt:1` · `x_avais.txt:4` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:60` · `x_leis_vivo.md:65` · `x_leis_vivo.md:119` | [nao verificado]
| INTERVALO (a), cadastro e piso | **CONFERE.** A L-031 complemento diz “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. Assim, 5 min suprimidos dão 5 min indenizados. A própria lei aponta os dois desvios da cópia, `max(cadastro, piso)` e o zero até 10 min. Para julgar cada pausa, existe a lista do dia em `EscalaColaborador.pausas_do_dia`, com precedência do DNA congelado conforme a L-020. `intervalo_cadastrado` retorna um total quando há várias pausas, portanto seu número agregado não distingue cada uma. O piso de reconhecimento do par é **15 min**, e o teste do par de 2 min registra **60 min indenizados** no caso de 60 devidos. `x_avais.txt:2` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/escala/models.py:1177` · `app/ponto/juiz_batida.py:153` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084` · `app/ponto/turnos.py:482` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:19` |
| INTERVALO (b), flag e pergunta | **CONFERE** o adiamento. A decisão literal “leitura da flag adiada ate virar cadastro com trilha” está na **L-031, linha 79** do vivo. A linha 195 é o índice da dívida. A flag `TipoEscala.intervalo_indenizavel` existe e nasce `False`; o juiz a repassa e o motor documenta o adiamento. A L-032 manda descontar o cadastrado. A L-033 mantém a pergunta aberta e o dia pagável. O conflito sobre indenização enquanto a pergunta está aberta ou recusada está no achado 14. `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` · `x_leis_vivo.md:195` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` · `app/ponto/motor_calculo_v2.py:925` |
| INTERVALO (c), SDF | **CONFERE.** A L-031 SDF diz “0 min de intrajornada indenizada” e “reconhecido por CADASTRO da escala [...] nunca por nome de texto”. O aval permite o nome na lista de homologação e exige cadastro no motor. Cadastro implantado, lista da comp. 11 e PDF da CCT [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:81` |
| Regra (d) e PAR | **CONFERE** a exceção expressa para E/S batidas com furo só de intervalo. A L-033 diz “PAGAVEL” e “sem bloquear”, e o retentor da cópia tem essa exceção. O universo mensal tem autoridade existente em `universo_da_competencia`. A preservação do universo na montagem, o dinheiro já decidido e as demais isenções estão nos achados 09, 11 e 17. A devolução das regras de pausa à INTERVALO preserva o escritor único. Os resultados citados da c36 e a reversão efetiva na PAR [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_leis_vivo.md:83` · `app/folha/export.py:1299` · `app/ponto/services/fechamento.py:505` |
| TOLERANCIA 01, 03, 04, 05, 06 e 07 | **CONFERE** a flag só para o não batido como regra com leitura adiada, um alinhamento pelo juiz do turno, a chave do dia pelo juiz e o C9 sem campo novo. `MotorBase.calcular_mes` existe. A cópia declara `PeriodoCalculo` sem `c9`; o corte já manda ler C9 do juiz do turno. O contrato de cadastro segue dois campos do Sindicato, **5/10** se faltarem valores e tolerância por turno em outra fatia. Para os zeros previstos em lei e o DIFF, ver 15 e 07. `x_avais.txt:4` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `app/docs/PROMPTS.md:3635` · `app/docs/PROMPTS.md:3658` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` |
| FOLHA e guarda | **CONFERE.** A linha 158 do vivo e a cópia registram **09/2026** na guarda. Fora dela, o corte mais novo ESPELHO-ONLINE diz “Medir impacto ANTES do pouso nao e portao” e manda lista ao DP no ato, “sem TXT de reposicao”; DINHEIRO explicita que vale também para exportada sem guarda. O comando genérico aceita `--motivo-exportada`, repassa o motivo ao serviço, e o serviço publica antes/depois na Pauta DP quando o gravado muda. A c27 e aplicação efetiva [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:1521` |
| ORACULO e “Pronto em cada uma” | **CONFERE** o pouso próprio do instrumento após o produto. A L-105 diz “produto pousa primeiro, instrumento em pouso proprio”. O aval fixa verificador → DIFF sombra comp. 11, empresas 2/3/4 → opus final, com devolução ao chat antes de executar e parada só da obra. Ver 16 sobre o requisito da bateria. `verif_c24`, DIFF e opus realizados [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_leis_vivo.md:133` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` | [nao verificado]

## Divergências e achados que seguem abertos

| Nº | Textos em conflito e efeito |
|---|---|
| **07** | **DIVERGENCIA — DIFF.** O aval diz “diferenca explicada por lei escrita segue com a lista” e atribui o critério ao corte 529. O corte manda DIFF **“antes de curar”** e **“diferenca > 0 = PAREI com numero”**. O dossiê espera **0 → 15 min HE50**. O aval muda o gatilho e põe o DIFF depois do verificador, sem dizer se ainda há a medição anterior à cura do corte citado. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` · `x_dossie.md:9` |
| **08** | **DIVERGENCIA — escritor único na c10.** O aval declara INTERVALO “escritor unico de intervalo no comboio” e manda explicitamente a **PAR** devolver seus casos à base. O laudo registra na **TOLERANCIA c10** um teto de HE acionado pela pausa suprimida, ausente da base, com **15 → 0 min HE50** no caso da pausa de 45 min. A retirada desse teto da TOLERANCIA [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| **09** | **DIVERGENCIA — universo e porta do TXT.** O aval diz “nunca tira o colab do mensal nem do TXT” e “a porta do export barra com a lista”. A view monta o TXT só com os objetos devolvidos pelo recálculo, cujo `propagar_falha=False` permite pular o colaborador em caso de exceção. O laudo da c10 também registra que a porta não consome `pendencias_apuracao`. A exceção da L-033 foi esclarecida, mas a ligação da lista bloqueante com a porta segue aberta. `x_avais.txt:2` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:630` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| **11** | **DIVERGENCIA — dinheiro decidido na mesma rubrica.** O aval manda publicar “nao sei” para o dia sem julgamento. A L-095 manda que “todo leitor le” o dinheiro lavrado. Na c10, uma pendência em outro período fez o leitor diário exibir `extras_50=None` apesar de **0,5 h de HE50 gravada**. O aval não diz como preservar esse valor quando a pendência atinge a mesma rubrica. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| **12** | **DIVERGENCIA — caso misto e L-093.** O dossiê exige **8 min de atraso e 4 min de HE50 nas rubricas finais**. A L-093 diz que atraso mais saída antecipada “nunca passam de” previsto menos trabalhado. Na fixture, **480 − 476 = 4 min**, teto que a cópia aplica. O aval declara a precedência geral do vivo, mas não reconcilia o RED que o dossiê ainda chama de decidido por C. O literal de C que mudaria a L-093 [nao verificado]. `x_avais.txt:1` · `x_avais.txt:4` · `x_dossie.md:37` · `x_dossie.md:53` · `x_leis_vivo.md:113` · `app/ponto/motor_calculo_v2.py:1334` |
| **13** | **DIVERGENCIA — endereço do diagnóstico.** O BACKLOG vivo atribui a falta de leitor a `validacao.py:610`. Ali há `perg.fechar_por_admin(autor)`. A declaração sobre a tolerância de marcação está na linha 1240, e os **dois** campos aparecem juntos em `SEM_EFEITO_NO_CALCULO`. O aval não corrige a referência. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:72` |
| **14** | **DIVERGENCIA — indenização com pergunta de intervalo.** O aval diz “nao batido = pre-assinalado [...] 0 indenizado” e manda deixar a pergunta “como esta”, citando o corte do miolo. Esse corte diz “sem resposta ou recusada, segue a politica decidida [...] indeniza”. A L-032 determina o desconto do cadastrado, e a L-033 determina pagamento do dia e pergunta aberta. Nenhuma dessas duas frases decide a indenização nesse cruzamento. `x_avais.txt:2` · `app/docs/CORTES.md:424` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` |
| **15** | **DIVERGENCIA — alcance de “ausencia = ‘nao sei’, nunca 0”.** A L-093 prescreve teto zero para previsto zero, incluindo folga e ausência de escala vigente. A L-103 prescreve **zero declarado** para o realizado sem par no juiz do fechamento, enquanto a L-102 manda exibir palavra sem número na tela para o seu caso. O aval não delimita o “nunca 0” por pergunta e consumidor. Hoje o mesmo leitor de previsto devolve zero tanto para folga quanto para vínculo ou template ausentes. `x_avais.txt:2` · `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:130` · `x_leis_vivo.md:131` · `app/escala/utils.py:2422` |
| **16** | **DIVERGENCIA — condição de pronto.** A lista “verificador sem bloqueio → DIFF sombra → opus final” não diz se “sem bloqueio” exige a **bateria de cenários pela regra em banco de teste**, que a L-114 chama de “o unico criterio de PRONTO” para cálculo. O contrato específico também pede RED com mutante. Os 46 casos exercitados da família no laudo usaram dublês nas fronteiras do Django. Bateria exigida [nao verificado]. `x_avais.txt:7` · `x_leis_vivo.md:156` · `app/docs/PROMPTS.md:3635` · `x_verif_c10_r.md:49` |
| **17** | **DIVERGENCIA — alcance do bloqueio da regra (d).** “Dia sem julgamento [...] a porta do export barra com a lista” só explicita a exceção de furo de intervalo. O corte do desligado manda o retentor devolver conjunto vazio, e a porta documenta que esses dias vão ao DP como informativo. A mesma porta preserva a isenção de Art. 62. O aval não delimita se a lista bloqueante respeita essas isenções. `x_avais.txt:2` · `app/docs/CORTES.md:525` · `app/folha/export.py:1322` · `app/folha/export.py:1332` |

## Destino dos 13 achados anteriores

| Nº | Situação |
|---|---|
| **01** | **RESOLVIDO pelo aval.** “L-031 complemento vence o ‘so pela flag’ do 2130”. A pausa batida a menor independe da flag. `x_avais.txt:4` · `x_leis_vivo.md:80` |
| **02** | **RESOLVIDO pelo aval.** “A leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. Sai a decisão baseada no booleano antigo. A indenização no corte do miolo é o achado 14. `x_avais.txt:2` · `x_leis_vivo.md:79` · `app/escala/models.py:108` |
| **03** | **RESOLVIDO pelo aval.** “Um alinhamento so, pelo juiz do turno” fecha a escolha de autoridade. O laudo ainda registra dois alinhamentos na c10. Cura posterior [nao verificado]. `x_avais.txt:4` · `x_verif_c10_r.md:14` |
| **04** | **RESOLVIDO pelo aval.** “Sem data civil (sem mapa = ‘nao sei’)” fecha a regra do fallback. Os conversores ainda existem na cópia e aparecem no laudo da c10. Cura posterior [nao verificado]. `x_avais.txt:4` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44` |
| **05** | **SEGUE ABERTO.** “Nunca 0” rejeita o default acidental, mas deixa indefinido o alcance diante dos zeros declarados das L-093 e L-103. Contado no 15. `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` |
| **06** | **RESOLVIDO pelo aval.** “Sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes”. A integração desse caminho [nao verificado]. `x_avais.txt:4` · `app/docs/PROMPTS.md:3658` · `app/ponto/motor_calculo_v2.py:2518` |
| **07** | **SEGUE ABERTO.** O critério citado e o momento da medição divergem do corte 529. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` |
| **08** | **SEGUE ABERTO.** A exclusividade está escrita. O laudo ainda registra o teto de pausa introduzido pela TOLERANCIA c10. `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| **09** | **SEGUE ABERTO.** O caminho pode perder o colaborador antes da montagem, e o laudo aponta a lista de pendências sem ligação à porta. `x_avais.txt:2` · `app/folha/views.py:182` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| **10** | **RESOLVIDO pelo aval.** “Dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra.” `x_avais.txt:2` · `x_leis_vivo.md:83` |
| **11** | **SEGUE ABERTO.** O aval não cobre os **30 min decididos** ocultados pela pendência de outro período na mesma rubrica. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| **12** | **SEGUE ABERTO.** O RED final do misto continua pedindo **8 min** onde a L-093 limita o desconto a **4 min**. `x_dossie.md:37` · `x_leis_vivo.md:113` · `x_avais.txt:4` |
| **13** | **SEGUE ABERTO.** A linha viva ainda aponta `validacao.py:610` para o diagnóstico dos dois campos. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/core/regua_cct.py:74` |

## 12/12 07:38 · sessao 68322192b66c · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver os achados ao chat antes da proxima volta de TOLERANCIA | onde: x_avais.txt:4

Conferi o aval **CONFERE-RESPOSTAS-1112-0105** por leitura dos anexos e da cópia. Dos 13 achados anteriores, 6 foram resolvidos pelo texto do aval e 7 seguem abertos. A conferência acrescenta 3 divergências. Os resultados da c10 são os do laudo anexado. A identidade Git da cópia, o brief integral e a árvore integrada ficam [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:3`

## Achados anteriores, item por item

| Nº | Veredito | Confronto |
|---|---|---|
| 01 | **CONFERE · RESOLVIDO** | O 2130 dizia “indenizacao SO pela flag”. O novo aval diz “01 flag so no nao batido” e declara que o complemento vence a frase do 2130. O complemento manda indenizar a batida a menor “qualquer que seja” a flag. `x_confere_noite_r.md:8` · `x_avais.txt:2` · `x_avais.txt:4` · `x_leis_vivo.md:80` |
| 02 | **CONFERE · RESOLVIDO quanto à regra** | O aval diz “a leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. O estado da L-031 adia a leitura até haver “cadastro com trilha”, e a L-032 manda descontar o cadastrado. A cópia confirma o `default=False`, o repasse booleano e o adiamento no motor. A remissão literal do aval fica no achado 14. `x_confere_noite_r.md:33` · `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` · `app/ponto/motor_calculo_v2.py:925` |
| 03 | **CONFERE · RESOLVIDO pelo aval** | “Um alinhamento so, pelo juiz do turno” responde à segunda seleção. A L-002 manda ler a mesma autoridade, e o registro do juiz aponta `turnos_do_colab`. O laudo ainda registra dois alinhamentos no Comercial da c10. `x_avais.txt:4` · `x_leis_vivo.md:60` · `app/core/juizes.py:216` · `x_verif_c10_r.md:14` |
| 04 | **CONFERE · RESOLVIDO pelo aval** | “Sem data civil (sem mapa = ‘nao sei’)” fecha a escolha pelo dia julgado da L-085. A cópia usa `_ent.date()` e `entrada_local.date()` quando o mapa falha. São os caminhos que o aval manda curar. `x_avais.txt:4` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44` |
| 05 | **DIVERGENCIA 05 · SEGUE ABERTO** | O aval diz “ausencia = ‘nao sei’, nunca 0”. A L-093 escreve “Previsto **0** (folga, sem escala vigente) = teto ZERO”, e a L-103 preserva o zero **declarado** do realizado no juiz do fechamento. O texto deixa ao construtor distinguir, em cada consumidor, falta de resposta, zero decidido e falta de vínculo para o teto. A cópia devolve `0` para folga, falta de escala e template incompleto, e o laudo registra **20 min de HE50 sem causa** com folga ausente. O vazio dos campos do Sindicato segue com **5/10**, conforme o contrato. `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` · `app/escala/utils.py:2391` · `x_verif_c10_r.md:15` · `app/docs/PROMPTS.md:3635` |
| 06 | **CONFERE · RESOLVIDO pelo aval** | “Sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes” responde à dúvida sobre criar `PeriodoCalculo.c9`. A classe da cópia não declara esse campo, `MotorBase.calcular_mes` existe e o corte anterior manda ler o C9 do juiz em todos os consumidores. A ligação na árvore integrada fica [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` · `app/docs/PROMPTS.md:3658` · `app/docs/PROMPTS.md:3667` |
| 07 | **DIVERGENCIA 07 · SEGUE ABERTO** | O aval diz “diferenca explicada por lei escrita segue com a lista” e atribui o critério ao corte 529. O corte escreve “antes de curar” e “diferenca > 0 = PAREI com numero”. O aval mais novo autoriza seguir com diferença explicada, mas deixa sem resposta qual comparação aciona a parada e se o DIFF posterior ao verificador cumpre também a medição anterior à cura. O dossiê espera **0 → 15 min de HE50** na semana. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` · `x_dossie.md:11` |
| 08 | **DIVERGENCIA 08 · SEGUE ABERTO** | O aval dá a INTERVALO o papel de “escritor unico de intervalo no comboio” e manda a **PAR** devolver “tudo de intervalo” à base. A devolução na **TOLERANCIA** fica sem decisão expressa. Nela, a c10 acrescentou um teto acionado pela pausa suprimida e mudou **15 → 0 min de HE50** no caso de 45 min de pausa. O contrato de TOLERANCIA escopa a mudança à régua de marcação e dia. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` · `app/docs/PROMPTS.md:3635` |
| 09 | **DIVERGENCIA 09 · SEGUE ABERTO** | “Nunca tira o colab do mensal nem do TXT” e “a porta do export barra com a lista” repetem a garantia que faltava. A view entrega à classificação e à montagem somente os objetos devolvidos pelo recálculo. A captura externa pode pular um colaborador com `propagar_falha=False`, e o laudo registra que a porta da c10 não consome `pendencias_apuracao`. O aval ainda deixa sem resposta como identificar na porta quem ficou sem objeto no recálculo. `x_avais.txt:2` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:630` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| 10 | **CONFERE · RESOLVIDO** | O aval explicita que “dia com E/S batidas e furo SO de intervalo e pagavel [...] e nao barra”. É o literal da L-033. A porta existente consulta o juiz da batida e isenta o `FURO_PARCIAL` restrito à pausa. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1274` · `app/folha/export.py:1299` |
| 11 | **DIVERGENCIA 11 · SEGUE ABERTO** | O aval manda publicar “nao sei” no dia. A L-095 manda todo leitor ler o dinheiro lavrado. Na c10, a pendência de um período fez o leitor devolver `extras_50=None` na mesma rubrica em que outro período tinha **0,5 h gravada**. O aval deixa aberta a publicação conjunta da pendência e dos **30 min decididos**. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **DIVERGENCIA 12 · SEGUE ABERTO** | O dossiê exige **8 min de atraso e 4 de HE50 nas rubricas finais**. A L-093 limita a soma dos descontos a `previsto − trabalhado`, **480 − 476 = 4 min** nessa fixture. O laudo da c10 registra atraso de **4 min** no caso misto. O corte 529 escreve **5/10** e o aval não decide o resultado final desse caso. O literal de B/C que alteraria a L-093 fica [nao verificado]. `x_dossie.md:30` · `x_dossie.md:37` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_verif_c10_r.md:38` · `app/ponto/motor_calculo_v2.py:1336` |
| 13 | **DIVERGENCIA 13 · SEGUE ABERTO** | O BACKLOG vivo remete a `chamados/services/validacao.py:610` para o diagnóstico dos campos sem leitor. Essa linha contém `perg.fechar_por_admin(autor)`. A declaração sobre marcação no lote está na linha 1240, e a dos dois campos está em `regua_cct.py:74–75`. O aval não corrige o endereço. `x_backlog_linha.txt:1` · `x_avais.txt:4` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` |

## Divergências novas

- **DIVERGENCIA 14 — endereço literal do adiamento.** O aval aponta `LEIS.md:195` para “adiada ate virar cadastro com trilha”. A linha 195 registra a dívida “o cadastro TipoEscala.intervalo_indenizavel decidir”. O literal do adiamento está na coluna ESTADO da L-031, na linha 79 do vivo. `x_avais.txt:2` · `x_leis_vivo.md:195` · `x_leis_vivo.md:79`
- **DIVERGENCIA 15 — “leitor existente”, overrides e pausa individual.** O aval pede “o cadastrado do dia pelo leitor existente (overrides inclusive)” e “cada pausa cadastrada [...] sozinha”. Na cópia, `periodos_do_dia` chama `intervalo_cadastrado(tipo_escala)` sem passar o dia. Esse leitor devolve um total quando encontra múltiplas pausas e, com uma só, segue para os campos gerais do template. Há também `EscalaColaborador.pausas_do_dia`, que entrega as pausas individuais pelo DNA congelado. O aval deixa a referência ao leitor indeterminada, com efeito sobre qual cadastro chega ao cálculo. `x_avais.txt:2` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:147` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:169` · `app/ponto/juiz_batida.py:367` · `app/escala/models.py:1177`
- **DIVERGENCIA 16 — alcance da trava da regra (d).** O aval diz que “dia sem julgamento” faz a porta barrar com a lista. O corte vigente dos desligados manda que o retentor devolva “conjunto vazio, a forma do isento”, e o código explicita que o desligado não retém em **nenhum dia da competência**. O aval ressalva o furo só de pausa e deixa indefinido o alcance da nova trava diante dessa outra isenção. `x_avais.txt:2` · `app/docs/CORTES.md:525` · `app/folha/export.py:1322` · `app/folha/export.py:1332`

## Demais itens do aval

- **CONFERE — hierarquia, juiz e escritor.** O complemento vivo da L-031 sustenta “devido = cadastro” e “suprimido = devido − batido, sem tolerancia”, inclusive **60/59 → 1 min**. A cópia confirma os dois comportamentos a curar, `max(cadastro, piso)` e o zero até 10 min. O dossiê cede à lei nesse ponto. Juiz único, célula soberana e escritor único têm lastro nas L-002, L-011, L-020 e L-007. A autorização do motor continua pelo escopo da obra, cuja ordem de pouso vem depois de PAR+INTERVALO. O literal integral do 2130 fica [nao verificado]. `x_avais.txt:1` · `x_avais.txt:2` · `x_leis_vivo.md:60` · `x_leis_vivo.md:65` · `x_leis_vivo.md:69` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084` · `x_backlog_linha.txt:1`
- **CONFERE — pergunta, SDF e par curto.** A L-033 mantém a pergunta aberta, e o corte do miolo a faz nascer da lâmpada, com exceção da pausa deslizante. A L-031 SDF exige cadastro para o motor e prevê **0 min indenizado**. A lista por nome fica como leitura de homologação no aval. Para **S01:00/E01:02**, a cópia conserva o piso de **15 min** na valoração, e o teste do caso com cadastro de 60 exige **60 min indenizados**. Lista SDF e resultado integrado [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:81` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/ponto/turnos.py:520` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:87`
- **CONFERE — mão única da PAR e universo do TXT.** O texto devolve à base os casos de intervalo da PAR e mantém dia do par, falta/DSR, pendência no partido e publicação sem veredito. A regra (d) mantém o colaborador no universo mesmo quando a emissão fica bloqueada. Os três números atribuídos à c36 e a devolução efetiva à base ficam [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:119` · `x_leis_vivo.md:122`
- **CONFERE — GUARDA_COMPETENCIA e DINHEIRO no ponto comum com FOLHA.** A linha 158 do vivo existe e limita a guarda a **09/2026**, como a cópia. O corte posterior **ESPELHO-ONLINE** manda, para exportada fora da guarda, publicar a lista ao DP no ato, sem TXT de reposição e sem DIFF prévio como porta do apply. A cópia declara `--motivo-exportada`, repassa o motivo ao recálculo e publica a diferença pela Pauta DP. A vez efetiva da c27 e o estado de exportação da competência 11 ficam [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:613` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127`
- **CONFERE — ORACULO e “Pronto em cada uma”.** A L-105 manda o produto pousar primeiro e o instrumento ter pouso próprio. A sequência verificador → DIFF sombra da 11 por empresa **2, 3 e 4** → opus é compatível com a bateria pela regra como certificado na L-114 e com o opus final da L-126. A parada por divergência fica na obra e a fila segue, conforme a L-004 e a L-117. A execução dessa sequência, a colheita de `verif_c24` e os resultados do DIFF ficam [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_leis_vivo.md:62` · `x_leis_vivo.md:133` · `x_leis_vivo.md:140` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` [nao verificado]

## 12/12 07:34 · sessao 08ea28b82a36 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: definir escritor unico de periodo.c9 e conferir base main | onde: x_leis.txt:2

## 1. `piso_sem_lastro` e `intervalo_cadastrado`

**O defeito está presente. O leitor existe, com ressalva.**

- O motor consulta diretamente `TipoEscala._meta.get_field('intervalo_duracao_min').get_default()` e exclui esse valor da duração declarada. `app/ponto/motor_calculo_v2.py:3069-3071`.
- O default é 60. O `save()` deriva automaticamente o modo duração na ausência de marcos declarados. `app/escala/models.py:110,790-794`.
- O veto pode impedir o cálculo da intrajornada suprimida quando satisfeitas as demais condições do ramo. `app/ponto/motor_calculo_v2.py:3062-3087`.

**O leitor existente** é `ponto.juiz_batida.intervalo_cadastrado(tipo_escala, dia=None)`. Devolve `(minutos, fonte)` e aceita o dia do turno. `app/ponto/juiz_batida.py:109-153,389`.

`core/juizes.py` expressamente o classifica como leitor único do cadastro, fora do registro de juízes de domínio. `app/core/juizes.py:1214-1221`.

**Ressalva de desenho:** ele responde quanto o cadastro declara, mas não distingue 60 deliberadamente informado de 60 herdado do default. Ambos podem resultar em `(60, 'duracao declarada')`. `app/ponto/juiz_batida.py:142-153`, `app/escala/models.py:110`.

Além disso, o motor atualmente consulta esse leitor sem fornecer o dia e guarda o resultado na inicialização. `app/ponto/motor_calculo_v2.py:942-943,956-958`.

**Conclusão:** existe leitor para a pergunta de cadastro prevista no aval. A distinção de intenção do preenchimento não está disponível nessa interface. `app/ponto/juiz_batida.py:109-153`, `x_aval.txt:1`.

## 2. Origem do defeito — main versus c29

| Árvore | Resultado |
|---|---|
| `dee0fb5ec` fornecida | Defeito presente. `app/ponto/motor_calculo_v2.py:3069-3071` |
| `0cf69a849` main | [nao verificado] |
| Introdução pela obra c29 | [nao verificado] |

A cópia disponibilizada não contém repositório Git acessível. As duas tentativas de `git show` retornaram `fatal: not a git repository`. Comparação histórica [nao verificado].

**Se já existe no main, o aval manda fatia separada**, sem segurar o pouso da PAR por essa classe. Se nasceu na PAR, a correção pertence à PAR. `x_leis.txt:4`, `x_aval.txt:1`. [nao verificado]

Não é possível escolher entre essas duas hipóteses com a evidência disponível. [nao verificado]

## 3. Escritores de `periodo.c9`

**DIVERGÊNCIA.** Foram encontrados dois escritores diretos no código de produção.

| Escritor | Local da escrita |
|---|---|
| `MotorBase.calcular_mes` | `app/ponto/motor_calculo_v2.py:2721-2725` |
| `publicar_c9_nos_periodos` | `app/ponto/turnos.py:250-257`, chamado em `app/ponto/services/fechamento.py:419-422` |

O segundo percorre tanto `periodos` quanto `periodos_ft`. `app/ponto/turnos.py:255-257`.

Os dois obtêm o sinal pelo índice `c9_por_par`. `app/ponto/motor_calculo_v2.py:2633-2636`, `app/ponto/turnos.py:244-256`.

A declaração do campo com `default=None` e a construção de `Turno.c9` são operações distintas da publicação do sinal em `periodo.c9`. `app/ponto/motor_calculo_v2.py:212`, `app/ponto/turnos.py:367-380`.

**Qual escritor a LEI-DO-C9-1657 nomeia? Nenhum.** A lei determina que C9 venha do juiz do turno e libera os leitores abrangidos. Não elege qual dos dois escritores deve permanecer. `x_leis.txt:2`, `app/docs/PROMPTS.md:3658`.

O aval exige escritor único remetendo a uma lei que não resolve essa escolha. `x_aval.txt:1`, `x_leis.txt:2`.

## 4. DIFF de folha na sombra

**CONFERE a existência do mecanismo.**

- `bin/sombra.sh --cobre INI FIM` verifica a cobertura do período e retorna 0 ou 1. `bin/sombra.sh:219-234,596`.
- `--cobre-competencia` determina a janela da competência e chama a mesma verificação. `bin/sombra.sh:597-607`.
- `bin/simular_folha.sh` exige cobertura antes de recalcular e gravar as fotos JSON. `bin/simular_folha.sh:67-77`.
- O modo `par` produz as fotos antes/depois e realiza a comparação. `bin/simular_folha.sh:91-101`.
- O comparador emite `DIFF_FOLHA` e retorna código 3 quando há diferença. `app/folha/management/commands/simular_folha.py:224-226,243-250`.

O laudo registra ausência de DIFF posterior a c20–c29. `x_laudo_c29.md:3`. Existência de DIFF posterior ao laudo [nao verificado].

## 5. Contradições e pendências

| Verificação | Resultado |
|---|---|
| Linhas 3062–3082 existem | CONFERE. `app/ponto/motor_calculo_v2.py:3062-3082` |
| Leitor `intervalo_cadastrado` existe | CONFERE. `app/ponto/juiz_batida.py:109-153` |
| Default fora do leitor no vivo | PRESENTE. `app/ponto/motor_calculo_v2.py:3069-3071` |
| Lei nomeia escritor único de C9 | **DIVERGE.** `x_leis.txt:2` |
| Defeito preexistente no main | [nao verificado] |
| Competência exportada tocada pelo c29 | [nao verificado]. O laudo registra ausência de conferência por hash. `x_laudo_c29.md:3` |

## Veredito final

**DIVERGE — item 3 desta conferência, correspondente ao item (1) do aval.**

A LEI-DO-C9-1657 estabelece a origem única do sinal, mas deixa indeterminado o escritor único de `periodo.c9`. Há dois escritores vivos. `x_leis.txt:2`, `app/ponto/motor_calculo_v2.py:2725`, `app/ponto/turnos.py:257`.

**Volta ao chat sem executar**, conforme `x_aval.txt:1`. Permanece pendente a comparação com o main para decidir a fatia do default de 60. [nao verificado]

## 12/12 07:32 · sessao bc48286c73b8 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho 3 | proximo: resolver a divergencia do escritor C9 | onde: app/ponto/motor_calculo_v2.py:2721-2725

1. **DIVERGE.** O piso lê o default do campo em `app/ponto/motor_calculo_v2.py:3069-3071`; não consulta `intervalo_cadastrado` nesse trecho. A função existe em `app/ponto/juiz_batida.py:109-122`, e recebe `tipo_escala` e `dia` para devolver minutos e fonte. Porém, o registro de juízes diz que ela “não responde pergunta de domínio” e não a inclui entre os juízes registrados (`app/core/juizes.py:1214-1218`). Assim, o vivo não confirma o desenho descrito no aval.

2. **[nao verificado].** Não consegui comparar `0cf69a849` com a cópia: este diretório não tem metadados Git disponíveis. O código vivo contém a leitura do default em `app/ponto/motor_calculo_v2.py:3067-3071`; se ela já existia no main, a regra citada manda tratá-la como fatia separada (`x_leis.txt`, PAR-PELA-REGRA-1012-1827). Se nasceu na obra, isso fica **[nao verificado]**.

3. **DIVERGE.** Há duas atribuições a `periodo.c9`: `calcular_mes` atribui o sinal em `app/ponto/motor_calculo_v2.py:2721-2725`; `publicar_c9_nos_periodos` também o atribui em `app/ponto/turnos.py:250-257`, chamado pelo fechamento em `app/ponto/services/fechamento.py:419-422`. A lei fornecida diz que “C9 vem do juiz do turno” e cita leitores e a guarda de publicação, mas não nomeia qual desses dois é o escritor único (`x_leis.txt`, LEI-DO-C9-NO-COMBOIO-1012-1657). Portanto, o requisito de escritor único não está demonstrado.

4. **CONFERE PARCIALMENTE.** `bin/sombra.sh` documenta `--cobre INI FIM` e informa que o DIFF de folha só roda se a sombra cobrir o período (`bin/sombra.sh:9-10`); o comando despacha para `cobre "$2" "$3"` (`bin/sombra.sh:596`). Que esse uso efetivamente “guarda DIFF de folha” antes do próximo opus final fica **[nao verificado]**: essas linhas comprovam cobertura e execução condicional, não a gravação do DIFF de uma folha.

5. **Há contradição no item 1 do aval:** o trecho vivo lê o default, contrariando “lê o juiz … nunca o default” (`app/ponto/motor_calculo_v2.py:3067-3071`). O juiz existe, mas seu próprio registro diz que não responde pergunta de domínio (`app/core/juizes.py:1214-1218`). Se o c29 tocou competência exportada, fica **[nao verificado]**: a árvore sem Git não permite comparar o diff da obra, e o laudo fornecido diz que essa competência não foi conferida por hash (`x_laudo_c29.md`, seção 8).

**Veredito: DIVERGE — itens 1 e 3.**

## 12/12 07:32 · sessao b1ca5c09db49 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: voltar ao chat para resolver as divergencias dos itens 1 e 3 | onde: app/ponto/motor_calculo_v2.py:3069

**Veredito: DIVERGE, nos itens 1 e 3.** Não executei a obra nem criei `r.md`, conforme a regra de somente leitura. [nao verificado]

1. **Piso e leitor de cadastro.** Sim: `piso_sem_lastro` lê o default do campo e considera duração declarada apenas um valor diferente de zero e desse default; o default do modelo é 60 minutos. Isso contradiz a instrução transcrita do aval de usar `intervalo_cadastrado` e não consultar o default nesse ponto. [motor_calculo_v2.py:3062](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062), [motor_calculo_v2.py:3069](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3069), [models.py:110](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/escala/models.py:110); aval: **[não verificado em arquivo físico; texto fornecido na pergunta]**.

   `intervalo_cadastrado` existe em `ponto/juiz_batida.py`: recebe a escala e opcionalmente o dia, consulta pausas e devolve minutos e fonte; uma duração de 60 é devolvida como duração declarada. Portanto, responde à leitura do intervalo cadastrado, embora seu retorno não prove, por si só, que o valor 60 foi escolhido deliberadamente em vez de recebido como default. O catálogo de `core/juizes.py` o descreve como leitor único do cadastro, não como juiz de domínio registrado. [juiz_batida.py:109](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:109), [juiz_batida.py:129](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:129), [juiz_batida.py:150](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:150), [juizes.py:1214](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/core/juizes.py:1214).

2. **Origem no main ou na obra.** **[não verificado]** A cópia acessível não tem metadados Git: `git show 0cf69a849:app/ponto/motor_calculo_v2.py` não pôde ser comparado ao código vivo. Não há base para atribuir o defeito ao main ou ao c29. Se a comparação demonstrar que já existia no main, o aval transcrito manda tratá-lo como **fatia separada**; essa condição ainda não foi demonstrada. Aval e regra: **[não verificado em arquivo físico; textos fornecidos na pergunta]**.

3. **Escritores de `periodo.c9`.** Foram encontrados dois pontos explícitos de atribuição:

   - `calcular_mes` escreve `periodo.c9` após ler o sinal do par. [motor_calculo_v2.py:2721](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2721)
   - `publicar_c9_nos_periodos` escreve o atributo nos períodos da fatia; o fechamento chama essa função após `calcular_mes`. [turnos.py:250](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:250), [fechamento.py:413](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/services/fechamento.py:413).

   Outros escritores dinâmicos: **[não verificado]**. Na transcrição fornecida, a LEI-DO-C9-1657 determina a fonte do sinal e cobre leitores e guarda de publicação, mas **não nomeia um escritor único de `periodo.c9`**. Isso diverge da premissa do aval. Lei e aval: **[não verificado em arquivo físico; textos fornecidos na pergunta]**.

4. **Sombra.** Sim, existe `bin/sombra.sh --cobre INI FIM`; ele verifica se a sombra cobre o período. O script de simulação de folha usa a verificação de cobertura da competência antes de tirar fotos e compará-las. A existência de um DIFF posterior ao c29 é **[não verificado]**. [sombra.sh:9](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/sombra.sh:9), [sombra.sh:596](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/sombra.sh:596), [simular_folha.sh:67](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:67), [simular_folha.sh:96](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:96).

5. **Outras contradições.** As referências ao bloco `piso_sem_lastro` existem e o leitor chamado `intervalo_cadastrado` existe, com a distinção de catálogo descrita no item 1. Se o c29 tocou competência exportada ou se houve alteração de arquivo em relação ao main é **[não verificado]**: não há acesso aos dados de produção nem ao histórico Git nesta cópia. [motor_calculo_v2.py:3062](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062), [juiz_batida.py:109](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:109).

## 12/12 07:31 · sessao 35227e81b1c9 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: voltar ao chat com os itens 1 e 3 antes de executar | onde: app/ponto/motor_calculo_v2.py:3069 e app/ponto/turnos.py:257

1. **DIVERGE.** O `piso_sem_lastro` lê `TipoEscala._meta.get_field('intervalo_duracao_min').get_default()` e usa o valor para excluir 60 minutos de `duracao_declarada`. O campo tem `default=60`, e o `save()` escolhe o modo `duracao` quando faltam marcos de intervalo. Assim, nesse ramo, 60 minutos cadastrados deliberadamente podem cair no veto. `app/ponto/motor_calculo_v2.py:3062–3082` · `app/escala/models.py:110` · `app/escala/models.py:790–799`

   `intervalo_cadastrado(tipo_escala, dia=None)` existe em `ponto/juiz_batida.py`. O registro em `core/juizes.py` o descreve como leitor único do cadastro. Ele devolve `(minutos, fonte)`, consulta as pausas do dia quando recebe `dia`, soma quando há mais de uma e, nos demais casos, recorre à janela geral ou à duração. Qualquer duração positiva, inclusive 60, sai como `duracao declarada`. Portanto, ele responde quanto consta no cadastro, mas sua resposta atual é insuficiente para distinguir 60 explícitos de 60 herdados do default. O motor o chama sem `dia` na inicialização e faz a distinção pelo default dentro do veto, contrariando o aval. `app/ponto/juiz_batida.py:109–153` · `app/core/juizes.py:1214–1221` · `app/ponto/motor_calculo_v2.py:942–957` · `app/ponto/motor_calculo_v2.py:3069–3071` · `x_aval.txt:1` (anexo colado)

2. **O defeito nasceu na PAR, na c25.** Conferi os dois blobs com `git show`. No main `0cf69a849`, o gatilho era `if duracao > 360`, sem `piso_sem_lastro` nem consulta ao default nesse trecho. A consulta entrou em `7f7bd7510` (c25) e está em `dee0fb5ec` (árvore c29). **A condição de fatia separada do aval não se aplica a esse defeito.** `0cf69a849:app/ponto/motor_calculo_v2.py:3068–3080` · `7f7bd7510:app/ponto/motor_calculo_v2.py:3062–3082` · `dee0fb5ec:app/ponto/motor_calculo_v2.py:3062–3082` · `x_leis.txt:4` (anexo colado)

3. **DIVERGE.** Há duas atribuições ao sinal em `periodo.c9` na cópia.

   - `MotorBase.calcular_mes` lê o índice do juiz por par, passa `c9=` a `calcular_periodo` e grava `periodo.c9` no retorno. A atribuição está em `calcular_mes`. `app/ponto/motor_calculo_v2.py:2633–2636` · `app/ponto/motor_calculo_v2.py:2721–2725`
   - `publicar_c9_nos_periodos` grava em `periodos` e `periodos_ft`. O fechamento chama o publicador em `r_fatia` após o cálculo, usando os turnos do motor. O teste também chama o mesmo publicador. `app/ponto/turnos.py:244–257` · `app/ponto/services/fechamento.py:413–422` · `app/ponto/tests/test_motor_he_c9.py:39–47`

   A LEI-DO-C9-1657 nomeia o **juiz do turno como fonte do sinal**, que o pareador grava em `Turno.c9`. O texto libera leitores do motor a consumir esse sinal e deixa sem designação o escritor único de `PeriodoCalculo.c9`. `x_leis.txt:2` (anexo colado) · `app/docs/PROMPTS.md:3658` · `app/ponto/turnos.py:367–380`

4. **CONFERE a existência da guarda de cobertura.** `bin/sombra.sh --cobre INI FIM` lê o carimbo, informa se a sombra cobre a janela e devolve o status. `bin/simular_folha.sh` usa `--cobre-competencia` para barrar a simulação sem cobertura, grava as fotos e imprime o DIFF na comparação. DIFF de folha posterior à c29 **[nao verificado]**. `bin/sombra.sh:219–233` · `bin/sombra.sh:596–607` · `bin/simular_folha.sh:67–99`

5. **As contradições do item (1) do aval são as dos itens 1 e 3 acima.** O endereço `3062–3082` confere. No item (2) do aval, fora desta liberação, `:2836` existe e é o `else` da escrita da base de HE do turno aberto. Se o c29 tocou uma competência exportada **[nao verificado]**. O laudo colado registra que a competência exportada ou guardada ficou sem conferência por hash. `app/ponto/motor_calculo_v2.py:3062–3082` · `app/ponto/motor_calculo_v2.py:2832–2837` · `x_aval.txt:1` · `x_laudo_c29.md:3` (anexos colados)

**Veredito: DIVERGE nos itens 1 e 3.** O aval manda devolver a divergência ao chat antes da execução. `x_aval.txt:1` (anexo colado)

## 12/12 07:29 · sessao c9b897a7d58b · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: voltar ao chat antes de executar | onde: app/ponto/motor_calculo_v2.py:3069, app/ponto/turnos.py:257

1. **DIVERGE — piso sem lastro.** O c29 lê `TipoEscala._meta.get_field('intervalo_duracao_min').get_default()` dentro do veto. O default é `60`. A comparação exclui também os 60 minutos cadastrados deliberadamente, permitindo que o veto pule o cálculo da supressão. `app/escala/models.py:110`, `app/ponto/motor_calculo_v2.py:3057-3087`.

   `intervalo_cadastrado(tipo_escala, dia=None)` existe em `app/ponto/juiz_batida.py:109`. O catálogo o descreve como leitor único do cadastro. Ele devolve minutos e fonte, mas devolve `(60, 'duracao declarada')` tanto para o default quanto para 60 explícitos. Também só usa o retorno de `pausas_do_dia(dia)` quando há mais de uma pausa. Portanto, a função existe, mas a resposta atual não resolve integralmente o lastro cadastral por dia. Nesse caminho, o motor a chama no init sem passar o dia. `app/core/juizes.py:1214-1218`, `app/ponto/juiz_batida.py:124-153`, `app/ponto/motor_calculo_v2.py:942-957`.

2. **O defeito aparece na obra, não na base main.** No trecho equivalente do `0cf69a849`, `duracao > 360` chama `_intra_minima` diretamente. O veto por default aparece no c29. **A regra da fatia separada não se aplica a esse defeito.** Como o `git show` falhou nas cópias sem metadados Git, comparei os arquivos das duas cópias locais identificadas pelos hashes. `0cf69a849/app/ponto/motor_calculo_v2.py:3068-3080`, `app/ponto/motor_calculo_v2.py:3062-3083`, `x_leis.txt:4`.

3. **DIVERGE — `periodo.c9`.** Há dois pontos de escrita do sinal em produção.

   - `MotorBase.calcular_mes` passa `c9=` a `calcular_periodo` e depois grava `periodo.c9 = c9`. `app/ponto/motor_calculo_v2.py:2494`, `app/ponto/motor_calculo_v2.py:2721-2725`.
   - Após o cálculo da fatia, `fechamento.py` chama `publicar_c9_nos_periodos`, que grava o campo em `periodos` e `periodos_ft`. O teste também chama esse mesmo publicador. `app/ponto/services/fechamento.py:413-422`, `app/ponto/turnos.py:250-257`, `app/ponto/tests/test_motor_he_c9.py:39-46`.

   `PeriodoCalculo.c9` tem valor inicial `None`. A LEI-DO-C9-1657 e o QUATRO item 3 nomeiam o juiz do turno como **fonte do sinal**, gravado em `Turno.c9`. Nenhum deles nomeia um escritor único de **`PeriodoCalculo.c9`**. `app/ponto/motor_calculo_v2.py:208-212`, `app/ponto/turnos.py:372-380`, `x_leis.txt:2`, `app/docs/PROMPTS.md:3658`.

4. **A sombra tem a checagem e a ferramenta de DIFF.** `bin/sombra.sh --cobre INI FIM` lê o carimbo e informa se a janela está coberta. `bin/simular_folha.sh` exige cobertura, guarda as fotos antes/depois em JSON e imprime o DIFF. O DIFF do c29 antes do próximo opus final está **[nao verificado]**. O laudo fornecido relata apenas o DIFF antigo, da cadeia c2/c3. `bin/sombra.sh:219-233`, `bin/sombra.sh:596-607`, `bin/simular_folha.sh:67-101`, `x_laudo_c29.md:3`.

5. **Demais checagens.** As linhas `3062-3082` existem. A referência `:2836`, no item (2) do aval, cai no `else` do crédito de dia aberto nesta cópia. A chamada a `calcular_periodo` está em `:2820-2821`. Quanto à competência exportada, o código barra a escrita para empresas abrangidas pela guarda. Se o c29 alterou alguma competência exportada em produção está **[nao verificado]**. O laudo informa que o gravado da exportada/guardada não foi conferido por hash. `app/ponto/motor_calculo_v2.py:3062-3082`, `app/ponto/motor_calculo_v2.py:2820-2821`, `app/ponto/motor_calculo_v2.py:2834-2837`, `app/ponto/services/fechamento.py:751-753`, `app/ponto/services/fechamento.py:832-835`, `x_laudo_c29.md:3`.

**Veredito: DIVERGE nos itens 1 e 3.** Volta ao chat antes de executar. Conferência feita em leitura, com o conteúdo do `r.md` entregue aqui. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:3069`, `app/ponto/motor_calculo_v2.py:2725`, `app/ponto/turnos.py:257`.

## 12/12 07:27 · sessao af690cb94262 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: construtor_c30 e DIFF na sombra antes do opus | onde: app/ponto/motor_calculo_v2.py:3062–3082

**CONFERE — item 1 do aval 2120, no escopo da PAR.** A decisão sobre o valor devolvido pelo leitor resolve a divergência do 2110. A política da flag de indenização continua pertencendo à obra INTERVALO. `x_aval.txt:1–2` · `app/docs/PROMPTS.md:3419,3651`

### 1. Lastro do piso — CONFERE

O motor já chama `_int_cad(tipo_escala)` na inicialização. O leitor aceita `dia` e devolve `(minutos, fonte)`. O cálculo mensal já entrega `dia_jornada` ao período. `app/ponto/motor_calculo_v2.py:942–943,2721–2725` · `app/ponto/juiz_batida.py:109–153`

A chamada para o veto deve ser:

```python
minutos_cadastro, _ = intervalo_cadastrado(self.escala, dia=dia_jornada)
```

O lastro passa a ser o valor positivo devolvido pelo leitor. Saem o `get_default()`, a comparação com o padrão e a classificação própria por modo e fonte. Permanecem as demais condições do veto e o cálculo existente do mínimo. `app/ponto/motor_calculo_v2.py:3057–3087,2094–2096` · `app/core/juizes.py:1214–1218`

**Limite existente:** com uma única pausa, o leitor retorna à janela ou duração geral da escala. O aval manda aceitar a resposta desse leitor. `app/ponto/juiz_batida.py:129–153` · `x_aval.txt:2`

### 2. RED7 — duas expectativas precisam mudar

| Teste | Atual | Pelo aval 2120 | Evidência | [nao verificado]
|---|---:|---:|---|
| RED7, duração padrão | 0 min | **60 min** | `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267–271` |
| RED7, duração cadastrada de 90 | 90 min | **90 min** | `app/ponto/tests/test_ramo2b_turno_que_cruza.py:272–275` |
| RED7, testemunha DiaPago | 0 h | **1 h** | `app/ponto/tests/test_ramo2b_turno_que_cruza.py:301–313` |

O campo tem padrão 60 e o leitor devolve essa duração. Sem pausa julgada, o suprimido corresponde ao mínimo. O `DiaPago` soma os minutos indenizados divididos por 60. `app/escala/models.py:108–110` · `app/ponto/juiz_batida.py:150–153` · `app/ponto/motor_calculo_v2.py:3082–3099` · `app/ponto/services/dia_pago.py:197–210`

**Sim, outro teste afirma o contrário:** a testemunha da linha 313 exige zero. Deve acompanhar a mudança, preservando as expectativas de trabalhado e HE. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:301–313`

### 3. Escala com intervalo indenizável — CONFERE com ressalva

O cadastro contém `intervalo_indenizavel` e `intervalo_duracao_min`. O leitor existente fornece os minutos da própria escala. `periodos_do_dia` também entrega a flag em `intervalo['indenizavel']`. `app/escala/models.py:103–110` · `app/ponto/juiz_batida.py:109–153,405–412`

O motor já consulta `periodos_do_dia` e `intervalo_cadastrado`, mas expressamente deixa de consumir a flag para decidir a indenização. Existe teste estrutural que proíbe essa leitura direta. `app/ponto/motor_calculo_v2.py:669,745–750,933–943` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

Portanto, seguir **a duração do próprio cadastro** é possível sem juiz novo. Fazer a flag decidir o pagamento é matéria da INTERVALO-PRE-ASSINALADO-CONTRATO, conforme a decisão L-031. `app/docs/LEIS.md:79–80,193–194` · `app/docs/PROMPTS.md:3419,3651`

### 4. PeriodoCalculo.c9 — CONFERE

O motor deve ficar como escritor único. Ele recebe o sinal do juiz, carimba o período e depois o encaminha para `periodos` ou `periodos_ft`. `app/ponto/motor_calculo_v2.py:2633–2636,2721–2725,2758–2760`

A segunda escrita ocorre em `publicar_c9_nos_periodos`, chamado pelo fechamento. A publicação pode consumir `ler_c9(periodo)` ou ser retirada quando redundante. O leitor e a inicialização com `None` já existem. `app/ponto/turnos.py:214–221,244–257` · `app/ponto/services/fechamento.py:419–434` · `app/ponto/motor_calculo_v2.py:212`

**Achado adicional:** o mutante `publicacao_sem_c9` depende literalmente da segunda escrita. Deve acompanhar a transferência para o escritor único, preservando a capacidade de detectar a perda do sinal. `app/ponto/tests/test_par_pelo_turno.py:823–826,875–877` · `app/ponto/tests/test_motor_he_c9.py:39–47,314–326`

### 5. DIFF na sombra — CONFERE

- `bin/sombra.sh --cobre INI FIM` verifica a cobertura pelo carimbo e retorna 0 ou 1. `bin/sombra.sh:219–233,596`
- `bin/simular_folha.sh par <rotulo> <arvore_antes> <arvore_depois>` produz duas fotos sob a mesma trava e compara. Cada foto exige cobertura da competência. `bin/simular_folha.sh:67–77,91–101`
- O laudo c29 registra somente o DIFF anterior da cadeia c2/c3. `x_x_final_laudo_c29.md:3`

Cobertura atual, DIFF da c30 e efeitos em competência exportada ou guardada: **[nao verificado]**.

### 6. Contradições e arquivos da c30

Não identifiquei impedimento ao item 1 no escopo do lastro. A distinção entre padrão e cadastrado foi expressamente superada. A leitura da flag como decisão financeira permanece separada. `x_aval.txt:2` · `app/docs/PROMPTS.md:3419,3651`

| Arquivo do construtor | Linhas e intervenção |
|---|---|
| `app/ponto/motor_calculo_v2.py` | `3057–3087` — substituir o predicado do lastro. `2633–2636,2721–2725` — preservar o escritor canônico de C9. |
| `app/ponto/turnos.py` | `250–257` — eliminar a segunda escrita, aproveitando o leitor de `214–221`. |
| `app/ponto/services/fechamento.py` | `419–422` — retirar a republicação redundante. |
| `app/ponto/tests/test_ramo2b_turno_que_cruza.py` | `267–275,301–313` — adequar as duas expectativas. |
| `app/ponto/tests/test_motor_he_c9.py` | `39–47` — verificar o resultado diretamente do motor. |
| `app/ponto/tests/test_par_pelo_turno.py` | `823–826` — redirecionar o mutante ao escritor canônico. |

Sem necessidade identificada de alterar juiz, constantes, cadastro ou GUARDA_COMPETENCIA. `x_aval.txt:2,5` · `app/core/juizes.py:1214–1218`

**Conferência exclusivamente estática.** Execução da suíte e resultado financeiro da cura: [nao verificado]. [nao verificado]

## 12/12 07:25 · sessao d9cddfef6c49 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho 1 | proximo: voltar ao chat antes de executar | onde: app/ponto/motor_calculo_v2.py:3062-3071

**DIVERGE — item 1:** o vivo não usa `intervalo_cadastrado` no piso. O motor obtém o cadastro pelo leitor na inicialização, mas a chamada ali é `intervalo_cadastrado(tipo_escala)` sem o dia; no piso, compara o valor com `get_default()` e só considera declarado o valor diferente do padrão. Portanto, não implementa a regra do aval de usar o valor devolvido pelo leitor sem distinguir default de cadastrado. `app/ponto/motor_calculo_v2.py:942-957,3062-3071` · `app/ponto/juiz_batida.py:109-122`

**Item 2:** pela regra do aval, RED7 passa a esperar o valor devolvido pelo leitor: **60 minutos** com o padrão do campo, e **90 minutos** com 90 cadastrados. O teste vivo exige **0** no primeiro caso e **90** no segundo; portanto afirma expectativa contrária para o padrão. `x_aval.txt:1` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267-275` · `app/ponto/juiz_batida.py:150-153`

**Item 3:** o cadastro existente inclui `TipoEscala.intervalo_indenizavel`; o leitor `intervalo_cadastrado` devolve o valor e a fonte do cadastro, e o juiz já consulta esse leitor. Assim, “segue o próprio cadastro” é compatível com o código sem juiz novo. `app/escala/models.py:106-110` · `app/ponto/juiz_batida.py:109-122,346-375`

**Item 4:** o vivo ainda tem dois escritores de `PeriodoCalculo.c9`: o motor carimba o período durante o cálculo, e `publicar_c9_nos_periodos` também o grava; o fechamento chama esse publicador. O código não confirma um escritor único. `app/ponto/motor_calculo_v2.py:2721-2725` · `app/ponto/turnos.py:250-257` · `app/ponto/services/fechamento.py:419-422`

**Item 5:** `bin/sombra.sh --cobre INI FIM` está disponível. A linha despacha a opção para `cobre "$2" "$3"`. `bin/sombra.sh:596`

**Item 6:** o aval diz que `PeriodoCalculo.c9` terá um escritor, mas o vivo mostra dois; isso contradiz o item 4 do aval. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2721-2725` · `app/ponto/services/fechamento.py:419-422`

Arquivos que o construtor toca: **[não verificado]**. `x_aval.txt` e os anexos fornecidos não listam esses arquivos.

## 12/12 07:24 · sessao e8c32278917b · SELOS-LENTOS · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o brief e conferir os recibos integrais dos tres selos por SHA | onde: logs/SELOS-LENTOS/brief.md:8

**1. Executor — confere.** Os três selos existem na cópia. `selos_host()` percorre `bin/tests/test_*.sh`, chama cada selo com `timeout --foreground -k 5 300 bash` e retorna `1` no primeiro não zero. São 300 s até o primeiro sinal, com mais 5 s até o sinal forçado. O executor publica o nome e a saída do selo, mas devolve `1` tanto para timeout quanto para falha real. `bin/tests/test_codex_n_vagas.sh:1`, `bin/tests/test_censo_antes_da_vaga.sh:1`, `bin/tests/test_b3_solta_sozinho.sh:1`, `bin/suite_impacto_host.sh:5–16`.

Na volta intermediária, `executar()` aborta quando a bateria de host retorna erro. Na inteira chamada por `volta_intermediaria.sh`, a suite só começa se a bateria passar. Portanto, o `!` só produz efeito por uma conferência separada que identifique o timeout e prove o resultado do restante. A execução desse restante, com os demais selos verdes, está [nao verificado]. `bin/volta_intermediaria.sh:39–51`, `bin/suite.sh:265–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:267–279`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`.

**2. Medições de 12/12 — o anexo comprova partes diferentes.**

| Selo | Evidência no anexo |
|---|---|
| `test_codex_n_vagas.sh` | Recibo com `rc=124`, `falhas=0`, às 07:19:13. Os **2401 s**, o teto dessa execução e o SHA aparecem sem recibo que os amarre à medição [nao verificado]. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1`, `app/docs/RELATO.md:17` do anexo. |
| `test_censo_antes_da_vaga.sh` | `rc=124` aos **3602 s**, teto de 3600 s, mutantes ainda rodando e zero falhas até o corte aparecem só no relato [nao verificado]. A cópia tem 168 chamadas de `_mutante` e calcula a contagem a partir do próprio arquivo. `app/docs/RELATO.md:17` e `:2494` do anexo, `bin/tests/test_censo_antes_da_vaga.sh:1980–1986`. |
| `test_b3_solta_sozinho.sh` | Recibo avulso com `rc=0`, **302 s**, às 03:58:34. O outro recibo traz apenas `rc=1` da volta às 03:51:52. O SHA `47b0257ab` e a conclusão de que a volta caiu só por esse selo e só por teto vêm do relato [nao verificado]. `logs/ATOMICIDADE-PORTA-NO-MAIN/medida_b3_solta_v5/r.rc:1`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5/r.rc:1`, `app/docs/RELATO.md:2496–2497` do anexo. |

**3. Lei — o `!` cabe no escopo literal.** A L-009 exige `!` do Ronald para o atalho, e a L-004 faz valer suas condições. O literal nomeia **só os três selos**, **só na volta intermediária e na inteira do comboio**, **só com `rc=124` e zero `FALHA` até o corte**. Exige uma prova integral separada dos três, sem teto, **uma vez no SHA de cada pouso**, e vermelho nessa prova barra o pouso. Proíbe mudar `bin/suite_impacto_host.sh`, mudar teto de outro selo e pular falha real. Expira no primeiro evento entre o pouso que deixar os três abaixo de 300 s e 72 h, com limite registrado em **15/12 às 07:15**. `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/BACKLOG.md:1519` do anexo, `CLAUDE.md:31`, `CLAUDE.md:176–197`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:67`.

O SIMPLIFICA-V3 preserva os `!` e a suite verde no pouso. A L-074 preserva o veredito pelo rc do processo, a L-105 mantém a exigência de verde, e a L-070 preserva a prova de que o caso morde. Os avais antigos de vermelho de base têm escopos próprios. O registro deste novo `!` no `CORTES.md` vivo está [nao verificado]. A regra de registro consta na cópia, e o próprio disjuntor explica por que os docs vivos e os recibos vêm no anexo. `app/docs/CORTES.md:3–7`, `app/docs/CORTES.md:638`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:101`, `app/docs/LEIS.md:131`, `app/docs/PROMPTS.md:3184`, `app/docs/PROMPTS.md:3613`, `.claude/skills/paradas-e-avais/SKILL.md:11–17`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `bin/disjuntor.py:3793–3803`.

**4. Fatia e brief — escopo conforme, duas divergências no brief.** A fatia da CUSTO-DE-COORDENACAO limita a escrita aos três selos, preserva casos, controles e mutantes e exige diff das listas, mesma falha de cada mutante, tempo e rc. Os três entram no `JUIZ-FECHADA`, o que confirma o despacho para opus. `app/docs/BACKLOG.md:1519` e `app/docs/RELATO.md:2502` do anexo, `logs/SELOS-LENTOS/brief.md:1–7`, `CLAUDE.md:280–289`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_codex_n_vagas.sh:3`, `bin/tests/test_censo_antes_da_vaga.sh:25`, `bin/tests/test_b3_solta_sozinho.sh:23`.

- **Vermelho no recorte.** O brief manda usar `SO_CASOS` enquanto a volta disputa os vCPU. `n_vagas` e `censo` têm esse modo de diagnóstico. Na cópia, `b3_solta` percorre todos os casos mesmo com `SO_CASOS` no ambiente e, na chamada normal, entra nos mutantes. O recorte curto de B3 e o `lanca.sh` citado estão [nao verificado]. `logs/SELOS-LENTOS/brief.md:8`, `bin/tests/test_codex_n_vagas.sh:1138–1144`, `bin/tests/test_censo_antes_da_vaga.sh:1624–1629`, `bin/tests/test_b3_solta_sozinho.sh:1637–1647`.
- **Vermelho na referência da régua.** `bin/regua.sh:128` comenta a guarda do hook. A chamada dos selos está em `bin/regua.sh:138–143` e usa `bash` diretamente. `logs/SELOS-LENTOS/brief.md:18`, `bin/regua.sh:128–143`.

Os três alvos de otimização têm base no código. `_roda` grava o rc em `RC`, `_prende` grava `rc_<obra>` e `_solta_todas` usa `cap_*` para disparar esperas de até 30 s por entrada. B3 recria o repositório em `_arv`. O censo roda famílias e controles em série, e `_mutante` reutiliza `$_tmp/mut.out` e o escritor sob `$_tmp/app/core`. O isolamento dos lotes e a preservação após a cura estão [nao verificado]. `bin/tests/test_codex_n_vagas.sh:233–253`, `bin/tests/test_codex_n_vagas.sh:284–288`, `bin/tests/test_b3_solta_sozinho.sh:37–62`, `bin/tests/test_censo_antes_da_vaga.sh:1630–1670`, `logs/SELOS-LENTOS/brief.md:5–7`.

**Falha real encontrada por leitura.** A cópia tem `#V:enc_limpa` no wrapper e a tabela do selo não tem esse mutante. Se a execução integral chegar à checagem de cobertura, `_falha` registra a guarda descoberta e o selo termina em `rc=1`. Zero falhas antes do timeout não resolve esse vermelho. A cura atribuída a `c39b68025`, o vínculo Git da cópia ao HEAD declarado e as provas integrais por SHA estão [nao verificado]. `bin/codex_pergunta.sh:637–638`, `bin/tests/test_codex_n_vagas.sh:1148–1240`, `bin/tests/test_codex_n_vagas.sh:1274–1276`, `app/docs/RELATO.md:2501` do anexo, `logs/SELOS-LENTOS/brief.md:2`.

**5. Alarme — registro, sem decisão de pouso.** A cópia confirma que o selo lê `crontab -l` e que o executor usa `bwrap`. A data, o diff, o estado ainda não pousado de `c22a2e0ce` e a ausência de mudança no teto desse commit estão [nao verificado]. Pela letra de **“Proibido: mudar bin/suite_impacto_host.sh”**, se o pouso incorporar a alteração descrita enquanto o aval vigorar, ele incide no veto ao arquivo. A anterioridade do commit e a preservação dos 300 s não criam exceção ao veto. `bin/tests/test_alarme_vigia_a_sessao.sh:30–38`, `bin/suite_impacto_host.sh:13`, `bin/suite_impacto_host.sh:36–55`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `CLAUDE.md:31`.

_12582 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
