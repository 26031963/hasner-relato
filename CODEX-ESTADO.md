# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 11:22** · publicado em **19/12/2026 11:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 11:22 · sessao 49989e589e2f · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: fechar o inventario das autoprovas e comprovar a medida p9 sob carga normal | onde: bin/tests/test_b3_solta_sozinho.sh:2178

## BLOQUEIO

**1. O inventário permite omitir as autoprovas da própria cura de `_norm`.**

As seis verificações de normalização executadas na parte 0 não incrementam `_N_AUTOS`. Trocar a condição de entrada desse bloco por `if false` preservaria o inventário exigido pelo pai. Assim, a prova determinística da instabilidade que motivou a obra poderia desaparecer sem derrubar o selo. `bin/tests/test_b3_solta_sozinho.sh:2178-2194`, `:1925`, `:2678`.

O juntador também confere o total agregado. Uma unidade faltante numa parte, compensada por uma excedente noutra, satisfaz a comparação de inventário. `bin/tests/test_b3_solta_sozinho.sh:166-185`.

**2. Falta a evidência exigida pelo aval vigente para o pouso.** [nao verificado]

O dado recebido termina durante x_6. Os anexos x_7, x_8, x_9 e x_14 estão ausentes. A duração da p9 sob carga normal da fábrica, a certificação dos mutantes externos e a paridade independente com a base ficam [nao verificado]. O requisito de medição sob carga normal consta de `x_11_aval_vigente.txt:5`.

## FILA

1. **Executor pode aceitar falha auxiliar como morte.** `_compara` é chamado por substituição de comando e seu código de saída é descartado. Uma exceção do comparador sem stdout deixa `porta` vazia. Além disso, `_auto` aceita qualquer incremento unitário de `falhas`, inclusive falha de aplicação da âncora. São fraquezas preservadas pelo diff. `bin/tests/test_b3_solta_sozinho.sh:2219-2229`, `:2243-2266`, `:2507-2513`.

2. **A guarda contra SIGPIPE tem alcance incompleto.** Existem pipelines equivalentes com `cut` e `awk` intermediários, em scripts com `pipefail`, que escapam à expressão. `bin/tests/test_grep_q_sem_sigpipe.sh:16`, `bin/tests/test_codex_pergunta.sh:1708`, `bin/tests/test_codex_n_vagas.sh:1373`, `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:47`.

3. **Ambiente de recursos herdado.** `TESTE_CPUSET`, `TESTE_CONTAINERS` e `TESTE_ENVFILE` podem influenciar o julgamento de outros selos. Detalhamento em J3. `bin/recursos.sh:41`, `:82`, `:99-100`.

4. **HOME vazio**, conforme triagem de x_16. Permanece a diferença entre ambiente vazio e ausente no forno. `bin/tests/test_censo_antes_da_vaga.sh:497-500`, `:538`.

5. **Asserção `linha-abertos`**, conforme triagem de x_16. O rótulo pode ser encontrado com contagem diferente de zero. `bin/tests/test_censo_antes_da_vaga.sh:1907`.

6. **M3 pelo forno**, conforme triagem de x_16. A prova via `SO_CASOS` encerra antes de acender o forno. `bin/tests/test_censo_antes_da_vaga.sh:2214-2228`.

7. **Fixtures de falha ainda amplas.** A injeção de ENOMEM continua atingindo qualquer argv contendo Git. A retirada e restauração de permissões continuam sem conferência explícita do rc de cada `chmod`. `bin/tests/test_b3_solta_sozinho.sh:717-725`, `:956-963`.

## 1. Instabilidades e suas curas

| Instabilidade | Julgamento |
|---|---|
| Sufixo aleatório de `mkstemp` parcialmente mascarado por `0x` ou `mut_` | Cura na origem da divergência de representação. A ordem nova normaliza primeiro o sufixo inteiro. `bin/tests/test_b3_solta_sozinho.sh:2012-2017` |
| `printf \| grep -q` sob `pipefail` | Cura na origem. A here-string elimina o produtor sujeito a SIGPIPE. `bin/tests/test_achado_por.sh:38`, `:49` |
| Custo de recompilação e montagem das cópias | Redução de custo mediante cache por conteúdo, molde e publicação por rename. `bin/tests/test_b3_solta_sozinho.sh:1898-1911`, `:2199-2229` |
| Custo dos coletores auxiliares | Substituição de subprocessos por operações do Bash, preservando stderr, rc e rastro. `bin/tests/test_b3_solta_sozinho.sh:2050-2075` |
| Variáveis da volta herdadas pelos selos | Cura na fronteira de isolamento. `bin/suite_impacto_host.sh:218-220` |

A contraprova de normalização conserva a distinção entre outro arquivo e outro conjunto de escritas `#W`. A comparação de classe, mensagem e cadeia de funções permanece. `bin/tests/test_b3_solta_sozinho.sh:2092-2144`, `:2161-2191`.

A atribuição da falha original ao sufixo específico sorteado naquela rodada permanece [nao verificado].

## 2. Paridade dos casos

Conferi estaticamente **81 casos distintos, 81 controles e 101 declarações distintas de mutantes ordinários** na candidata. A relação seguinte também é a relação da base inferida pelo diff integral de x_1, que preserva as declarações de casos e mutantes. A conferência byte a byte contra x_6 integral permanece [nao verificado].

### Lista completa antes e depois, agrupada pela parte nova

**Parte 0 — 27 casos.** `bin/tests/test_b3_solta_sozinho.sh:1854-1860`.

```text
c_git_oserror_nao_perde_outra
c_merge_arvore_aprovada
c_so_o_opus_final_solta
c_merge_completa_so_no_merge
c_indice_e_a_arvore
c_meta_ilegivel_conta_contra
c_inc_inode_novo
c_reprovacao_pela_metade_legado
c_merge_x_dispara_no_git_de_z
c_chave_sem_selo_incompleta
c_arvore_inteira
c_clear_adia_como_stop
c_merge_reprova_envelhecida
c_merge_historico_ilegivel
c_escrita_falha_mantem_amarra
c_desenho_nao_solta
c_git_falha_nao_perde_outra
c_t2_le_transcript_fresco
c_merge_alcance_da_decisao
c_desenho_depois_da_resposta
c_resp_item_e_parentese
c_reprovacao_continuada
c_resp_id_colado
c_inc_append_lido
c_historico_invalido_recusa
c_pretool_sh_corrida_alheia
c_pretool_sh_liberado_coincide
```

**Parte 1 — 27 casos.** `bin/tests/test_b3_solta_sozinho.sh:1861-1867`.

```text
c_clear_sem_stop
c_achado_solta
c_independente
c_merge_multi_sem_amarra
c_reprovada_de_outro_transcript
c_reprovacao_pela_metade_nova
c_merge_multi_amarrada
c_arquivada_nao_trava
c_merge_w_rearmada_no_git_de_x
c_oid_inexistente_nao_veta
c_git_exec_levanta
c_sem_arvore_nao_incompleta
c_merge_rearme_no_meio
c_merge_disparo_no_meio
c_docs_nao_readmite
c_aval_antigo_nao_solta
c_lei_aberta_segura
c_vinculo_dono_unico
c_pergunta_dois_pontos
c_historico_ilegivel_nao_solta
c_aprova_antes_do_aval
c_topo_erro_bobo_nao_solta
c_resp_item_hora
c_inc_posicao_corrompida
c_desenho_respondida_solta
c_sem_obra_obs_forma
c_estado_ilegivel_recusa
```

**Parte 2 — 27 casos.** `bin/tests/test_b3_solta_sozinho.sh:1868-1874`.

```text
c_arvore_de_outra_obra
c_recado_desenho_e_do_ronald
c_pretool_sh_efeito_da_chamada
c_declaracao_de_duas_obras
c_rearma_parcial
c_meta_ilegivel_guarda_arvore
c_reprovacoes_acumulam
c_meta_sem_papel_conta_contra
c_rearma_responde
c_legado_vazio_rearme_sem_marca
c_inc_meta_muda
c_merge_w_nasce_no_git_de_x
c_rearme_intercalado_nao_readmite
c_merge_le_o_historico
c_inc_le_so_o_novo
c_desenho_respondida_sem_aprova
c_sem_classe_nao_solta
c_inc_handback_dividido
c_respondida_ver2_segura
c_leitor_recusa_prefixo
c_aprovador_aberto_antes
c_f40_persistido_nao_veta
c_revparse_128_nao_solta
c_reprovador_nao_opus_nao_solta
c_inc_agente_novo
c_sem_obra_ilegivel_recusa
c_sem_obra_id_vazio_recusa
```

Os quatro casos artificiais continuam reservados às autoprovas. `c_auto_ag_falha` pertence à parte 1. `c_auto_passa`, `c_auto_nove` e `c_auto_passo5` pertencem à parte 2. `bin/tests/test_b3_solta_sozinho.sh:1867`, `:1874`, `:2521-2525`, `:2592-2595`.

### Mutantes obrigatórios de x_2

| Mutante | Passo preservado | Local |
|---|---:|---|
| `arquivada-pede-gravar` | 3 | `bin/tests/test_b3_solta_sozinho.sh:2395` |
| `nova-nao-pede-gravar` | 7 | `bin/tests/test_b3_solta_sozinho.sh:2396` |
| `foto-perdida` | 3 | `bin/tests/test_b3_solta_sozinho.sh:2349` |
| `retorno-descartado` | 5 | `bin/tests/test_b3_solta_sozinho.sh:2362` |
| `rearma-sem-ok` | 3 | `bin/tests/test_b3_solta_sozinho.sh:2441-2443` |

Nenhuma remoção dessas asserções aparece no diff fornecido. O modo antigo de executar somente os casos com uma `bin/` indicada por argumento foi retirado. A entrada pública agora exige a execução completa, e `--parte` serve à divisão interna. `bin/tests/test_b3_solta_sozinho.sh:20`, `:249-253`, `:1849`, `:1926-1935`.

## 3 e 4. Reaproveitamento, isolamento e mutantes

- O cache contém código compilado por SHA-256 do texto. Cada invocação carrega código e o executa num processo próprio. O caminho do código é corrigido antes da execução. `bin/tests/test_b3_solta_sozinho.sh:1898-1921`.
- Os hardlinks ligam o molde às cópias da mesma parte. A mutação exige uma única ocorrência da âncora e publica um inode novo por `os.replace`. A falha de aplicação incrementa `falhas`. `bin/tests/test_b3_solta_sozinho.sh:2219-2229`.
- A morte ordinária exige aplicação, preparo válido, ausência de falha divergente no rastro e rc igual ao passo nomeado. Sobrevivência, passo incorreto e ausência de passo reprovam. `bin/tests/test_b3_solta_sozinho.sh:2248-2266`.
- A árvore julgada é reconstruída por `_arv`. Os arquivos de controle são preservados por caso, e `portas.log` é reiniciado antes de cada execução. `bin/tests/test_b3_solta_sozinho.sh:288-291`, `:2233-2239`.
- Os arquivos `er.$$` e `rs.$$` são exclusivos por PID vivo e truncados antes de uso. As partes possuem diretórios distintos. `bin/tests/test_b3_solta_sozinho.sh:2053-2054`, `:232-253`.

A execução efetiva de todos os mutantes na árvore da junção permanece [nao verificado]. A falha de subprocessos auxiliares indicada na FILA 1 também permanece possível.

## 5 e 11. Teto, bateria e tempos

O executor mantém 300 s por selo e 420 s para o censo. A seleção continua percorrendo `test_*.sh`. A p9 modifica somente a fronteira do ambiente e a prova correspondente. `bin/suite_impacto_host.sh:17-48`, `:218-220`, `bin/tests/test_suite_impacto_host_mundo.sh:408-426`.

| Medição fornecida | Tempo | Folga perante 300 s |
|---|---:|---:|
| B3 rodada 1 | 186 s | 114 s |
| B3 rodada 2 | 170 s | 130 s |
| P8 final | 235 s | 65 s |

Fonte das duas primeiras medições e do registro da terceira: `x_4_tempos.txt:1-5`. A evidência bruta da terceira está [nao verificado].

A primeira divisão relatada em x_10 consumiu 292 s, com apenas 8 s de margem. A medição final relatada ficou em 235 s. `b3-primeira-tempo.txt:1`, `b3-candidata-tempo.txt:1` [nao verificado].

Pelo diff fornecido, os três proibidos foram preservados nas declarações, no teto e na inclusão da bateria. O cumprimento do requisito adicional da p9 sob carga normal depende de x_14. [nao verificado].

## 6. Escritores e leitores do estado

| Arquivo ou conjunto | Escritor | Leitor |
|---|---|---|
| `disjuntor_estado.json`, `.lock` e temporário | Transação do disjuntor e adulterações deliberadas das fixtures | `_com_estado`, `ler_estado` e verificações das fixtures. `bin/disjuntor.py:365-431`, `bin/tests/test_b3_solta_sozinho.sh:978-988`, `:1663-1697` |
| `disjuntor.log` | `trilha()` e PreToolUse falsos | Asserções dos casos e coletor de rastro. `bin/disjuntor.py:220-234`, `bin/tests/test_b3_solta_sozinho.sh:1508-1511`, `:2058-2068` |
| `RELATO.md` e trava do diretório | `_topo`, fixtures e rearme real | Disjuntor e Stop. `bin/tests/test_b3_solta_sozinho.sh:292`, `:755-795`, `bin/disjuntor.py:2237-2264`, `app/core/esteira_vigia.py:850-865`, `:919-939` |
| `orcamento_estado.json`, `.lock`, `orcamento.log` | Hook de orçamento | O mesmo hook e as asserções CLEAR. `bin/hook_stop_fila1.py:1202-1243`, `:1287-1334`, `:1365`, `bin/tests/test_b3_solta_sozinho.sh:815-850` |
| `pisos.log`, `ultimo_clear.json` | `_orc0` | Orçamento de contexto. `bin/tests/test_b3_solta_sozinho.sh:804-808`, `bin/orcamento_contexto.py:57-60`, `:272` |
| JSONL e `meta.json` | `_ag`, `_pad`, `_ap` e fixtures de adulteração | Leitores do disjuntor e espia incremental. `bin/tests/test_b3_solta_sozinho.sh:313-326`, `:1575-1610`, `:1760-1835` |
| `shim.*`, `pre.n`, pedidos e `efeito.py` | Shims e construtores da fixture | Git intercalado e prova de autoria. `bin/tests/test_b3_solta_sozinho.sh:1077-1139` |
| `portas.log`, `ctl_portas_*`, `er.*`, `rs.*` | Instrumentador e `_mutante` | Comparador e autoprovas. `bin/tests/test_b3_solta_sozinho.sh:2031-2075`, `:2110-2144`, `:2233-2243` |
| `saida`, `resumo` | Cada processo de parte | Juntador do pai. `bin/tests/test_b3_solta_sozinho.sh:67-69`, `:140-185`, `:2678` |

Os caminhos de escrita examinados pertencem ao temporário da respectiva parte. A árvore real fornece código e fixtures. O Git ainda pode consultar configuração do usuário, pois HOME não é isolado pelo B3. Há também um `git init` SHA-256 sem `--template=`. `bin/tests/test_b3_solta_sozinho.sh:24-28`, `:253-283`, `:569`.

## 7. Equivalência das here-strings

Conferência das 19 substituições visíveis em x_1.

| Arquivo | Pergunta preservada |
|---|---|
| `bin/regua_tickets.sh:96` | ID literal, linha inteira |
| `bin/tests/test_achado_por.sh:38`, `:49` | Padrões do diagnóstico e termômetro |
| `bin/tests/test_cpuset_de_teste.sh:83-84` | Presença de errado e ausência de certo |
| `bin/tests/test_fabricante_le_a_ordem.sh:76-77` | Linhas exatas de espera e livre |
| `bin/tests/test_montagem_vem_do_arvore_do_push.sh:61-63` | Três predicados de montagem |
| `bin/tests/test_rm_com_guarda.sh:96` | Acusação do mutante |
| `bin/tests/test_segredo_fora_do_argv.sh:60-61` | Código acusado e comentário aceito |
| `bin/tests/test_selo_espera_processo_morde.sh:36-39` | Presença e ausência, preservando `!` |
| `bin/tests/test_vigia_arvore_delega_no_relato.sh:41-45` | Âncora, escrita e delegação |

Nos casos anteriormente alimentados por `printf '%s\n'`, os bytes de entrada são equivalentes. Nos de `printf '%s'`, a here-string acrescenta uma quebra de linha. Os padrões apresentados exigem conteúdo, inclusive quando há âncoras de linha, de modo que uma linha vazia adicional não muda essas perguntas. As expansões permanecem entre aspas e as negações conservam sua posição. Locais da tabela.

A guarda nova reconhece as cinco formas de sua fixture. Ainda escapa de pipelines com produtores intermediários, flags separadas e expansões fora do formato simples previsto pela expressão. Não encontrei ocorrência indevidamente acusada pela expressão nova na cópia lida. `bin/tests/test_grep_q_sem_sigpipe.sh:16-35`.

## 8. Divisão p8

A contagem estática dos casos e das chamadas ordinárias de `_mutante` confirma:

| Parte | Casos | Controles | Mutantes | Autoprovas contabilizadas |
|---|---:|---:|---:|---:|
| 0 | 27 | 27 | 35 | 7 |
| 1 | 27 | 27 | 30 | 11 |
| 2 | 27 | 27 | 36 | 8 |
| Total | 81 | 81 | 101 | 26 |

`bin/tests/test_b3_solta_sozinho.sh:1853-1887`, `:1926-1935`, `:2208-2278`, `:2279-2506`, `:2507-2674`.

- `_DONO` recusa atribuição duplicada e caso sem parte. O laço principal, controles, mutantes e autoprovas usam essa atribuição. `bin/tests/test_b3_solta_sozinho.sh:1876-1887`, `:1927`, `:2214`, `:2509`, `:2655`.
- O controle é exigido na mesma parte do mutante. Um controle encontrado fora da parte também reprova. `bin/tests/test_b3_solta_sozinho.sh:2215-2218`, `:2270-2277`.
- Parte morta, rc diferente de zero, resumo ausente ou ilegível e total inferior ao inventário reprovam. `bin/tests/test_b3_solta_sozinho.sh:153-190`.
- TERM e INT fazem o pai fechar a ponta de escrita do pipe. KILL também provoca EOF pelo fechamento dos descritores. Cada vigia espera EOF ou saída da parte e envia SIGKILL ao respectivo grupo. `bin/tests/test_b3_solta_sozinho.sh:48-83`, `:125-133`.
- Cada parte recebe diretório e TMPDIR próprios. `bin/tests/test_b3_solta_sozinho.sh:232-253`.

A lógica de encerramento cobre os processos pertencentes aos grupos criados. A observação de zero processos vivos após os três sinais está [nao verificado]. A insuficiência do inventário das novas autoprovas consta do BLOQUEIO 1.

## 9. Mutantes da divisão

| Mutante de x_10 | Julgamento pela leitura |
|---|---|
| A — ignorar rc | Exerce a guarda declarada. A autoprova fornece rc 2 com inventário completo e exige a mensagem específica. `bin/tests/test_b3_solta_sozinho.sh:153-154`, `:196-222` |
| B — pular `nova-incompleta` | Exerce a conferência de inventário. A declaração pertence à parte 1 e sua omissão deixa 100 mutantes ordinários. `bin/tests/test_b3_solta_sozinho.sh:2412`, `:2265`, `:184-185` |
| C — deslocar controle | Exerce a guarda de copartição. `c_achado_solta` pertence à parte 1, cujo controle faltará, enquanto a parte 2 detectará o controle indevido. `bin/tests/test_b3_solta_sozinho.sh:1861`, `:2215-2218`, `:2270-2277` |

Os três patches apresentados em x_10 atingem as guardas que nomeiam. Seus resultados integrais na junção estão [nao verificado].

## 10. Cura p9

**A cura está na origem.** A volta exporta as duas variáveis, o seletor herda esse ambiente, e a execução dos selos passa pela mesma função `isolamento`. A remoção ocorre na fronteira do bwrap. `bin/volta_intermediaria.sh:70-71`, `bin/suite.sh:260-276`, `bin/vizinhos_da_volta.py:27-31`, `bin/suite_impacto.py:303`, `bin/suite_impacto_host.sh:218-220`.

O caso `ambiente_volta` efetivamente entrega ambas as variáveis ao executor e exige sua ausência, inclusive se estivessem definidas com valor vazio. O dublê executa `unset` quando recebe a opção correspondente. Retirar qualquer uma das remoções mantém a variável presente no selo fictício, que sai com rc 1. `bin/tests/test_suite_impacto_host_mundo.sh:212`, `:355`, `:408-426`.

O RED/GREEN relatado em x_13 é coerente com esse fluxo. A execução observada real permanece [nao verificado].

## JUNÇÃO j1

### J1. Identidade e interferência

Os hashes Git, calculados em leitura dos 14 arquivos modificados, coincidem com todos os hashes de destino declarados em x_1. Destaco os quatro arquivos centrais.

| Arquivo | Hash de destino |
|---|---|
| `bin/tests/test_b3_solta_sozinho.sh:1` | `ea6ec61c1` |
| `bin/tests/test_censo_antes_da_vaga.sh:1` | `0805ce2fd` |
| `bin/suite_impacto_host.sh:1` | `9bdda9abd` |
| `bin/tests/test_suite_impacto_host_mundo.sh:1` | `35b385cdb` |

Os hunks de x_17 coincidem com a seção do censo em x_1. Os de x_12 coincidem com as duas seções da p9. A identidade com a soma integral da p9 sobre a main atual permanece [nao verificado], pois a cópia carece de metadados Git e x_7 chegou ausente.

Ambiente, HOME e TMPDIR das partes B3 e dos lotes do censo são manipulados pelos respectivos processos filhos. O executor chama os selos sequencialmente e conserva os tetos individuais. `bin/tests/test_b3_solta_sozinho.sh:232-253`, `bin/tests/test_censo_antes_da_vaga.sh:61`, `:135`, `:1900-1906`, `bin/suite_impacto_host.sh:17-48`.

Há uma interação de custo potencial. O censo copia toda a pasta `bin/`, incluindo os scripts maiores modificados pela B3. Isso pode alterar seu custo de montagem e conferência do molde. `bin/tests/test_censo_antes_da_vaga.sh:2231-2234`. O impacto temporal conjunto está [nao verificado].

### J2. Triagem de x_16

Os três itens podem permanecer em fila, conforme a triagem, pelas evidências disponíveis.

Para o item HOME vazio, encontrei somente atribuições de HOME próprio em outros selos e as três novas atribuições do censo a `$_tmp/linha_home`. `bin/tests/test_suite_motivo.sh:46`, `bin/tests/test_disjuntor.sh:55`, `bin/tests/test_codex_pergunta.sh:93`, `bin/tests/test_censo_antes_da_vaga.sh:1900-1906`.

Nenhum produtor adicional de HOME exportado vazio foi identificado na cópia pesquisada. A procedência externa desse ambiente continua [nao verificado].

### J3. Outros vazamentos de ambiente

Encontrei um contraexemplo relevante além das duas variáveis curadas.

- **`TESTE_CONTAINERS`** é exportado por `recursos.sh` e preservado pela fronteira atual. O selo `test_recursos_sourced` usa o valor herdado ao conferir a presença de `sombra_db`. Uma candidata que retire `sombra_db` do valor padrão pode permanecer verde pelo valor exportado da origem. `bin/volta_intermediaria.sh:41`, `bin/suite.sh:41`, `bin/recursos.sh:60-82`, `bin/suite_impacto_host.sh:218-220`, `bin/tests/test_recursos_sourced.sh:99`.

- **`TESTE_CPUSET`** também é exportado. O selo de cpuset compara a fotografia dos containers com o valor herdado ou com o padrão da candidata. A herança pode encobrir uma mudança do padrão julgado. `bin/recursos.sh:41`, `:82`, `bin/tests/test_cpuset_de_teste.sh:38-45`.

- **`TESTE_ENVFILE`** é exportado com caminho absoluto. O selo de segredo usa esse caminho, cu

[truncado em 20000 de 20618 caracteres]

## 19/12 11:21 · sessao 4556e294a279 · - · - · origem=Ronald (tmux)

- **F7c:** quatro colaboradores identificados, 81, 788, 936 e 369, cinco dias nas competências 10–12, destinados à lista do DP. Data de cada caso, distribuição do quinto dia, minutos individuais e entrega efetiva [nao verificado]. `app/docs/RELATO.md:1475`. Caso de bateria: 330 trabalhados contra 270 devidos, pausa 60, HE zero. `app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`. Origem atual em `app/ponto/motor_calculo_v2.py:3045,3070-3092`.
- **B3 INTERVALO:** competência 10 zero, 11 sete colaboradores e 15,3 minutos, 12 um colaborador e 0,1 minuto. Destino `INTERVALO-PRE-ASSINALADO-CONTRATO`, f15. `app/docs/RELATO.md:1418,1430,1453,1487`; `app/docs/BACKLOG.md:2922`. Datas e identidades [nao verificado].
- **B3 Comercial:** apontado pelo verificador t3; transferir como RED da DIA. `app/docs/RELATO.md:10522`; anexo x_2, item 1. Incidência nominal [nao verificado].
- **Lista DP:** 879/16-10 tem encaminhamento registrado no BACKLOG:2552, com 747 minutos a redecidir e bateria O280, `CORTES.md:795`, `BACKLOG.md:1766`. Inclusão entregue [nao verificado].
- **516/23-10 e 727/11-11:** expressamente excluídos da lista pronta da NOTURNO, cerca de quatro horas cada, destinados à MOTOR. `RELATO.md:10987`. Transferir ao portão da DIA e à lista DP até o export da 12. O 727/11-11 é distinto do 727/10-11 registrado no BACKLOG:2552.
- **200/30-10:** RED da `NOTURNO-NAO-APURADO`; cálculo duplicado, hoje zero, risco de 205 minutos em dobro na cura. `RELATO.md:10988`; `BACKLOG.md:2142`.
- **451/23-10, 302/06-12 e 992/01-12:** lista do admin pela L-099, conforme `CORTES.md:736`.
- **Sonda futura:** `recalcular_fechamento_mes` com `somente_leitura=True, calcular_devido=True` (`app/ponto/services/fechamento.py:648`), `medir` do C9 (`app/ponto/services/teto_na_lista.py:39`), `turnos_do_colab` (`app/ponto/turnos.py:1864`), `espelho_do_colab` (`app/ponto/services/espelho.py:1260`) e `periodos_do_dia` (`app/ponto/juiz_batida.py:225`).
- **Reaponte:** atualizar marcador RAIAS e linha da ORDEM-VIVA, `BACKLOG.md:9,2023`, DIA `:1928`, INTERVALO `:2922`, EC141 `:2024`, ABONO `:2325`, APP `:2707`. Competência 09 permanece guardada, competências abertas sob L-113. `CORTES.md:743`; `LEIS.md:160-161`.

Nenhuma execução do sistema ou alteração de arquivo.

## 19/12 11:21 · sessao 0e0dd9349f3f · - · - · origem=Ronald (tmux)

**Inventário e destinos encontrados na cópia**

- HJ-026: 10 pares, cinco por colaborador, mais 129 em 02/11. As datas coletivas são 25/10, 01/11, 08/11, 15/11, 22/11 e 29/11. O total de antecipação é 2.404 min, com teto de 732 min e jornadas reais de 778–782 min. Distribuição nominal completa e minutos individuais [nao verificado]. `CORTES.md:736,739`, `RELATO.md:10233`.
- O registro anterior comprova cinco domingos de 155 entre 18/10 e 15/11, com vãos de 781–783 min. A correspondência integral com a sonda posterior permanece [nao verificado]. `BACKLOG.md:757`.
- Os dois pares de 29/11 pertencem à competência 12 e são portão da DIA. Minutos e associação nominal individual [nao verificado]. `CORTES.md:751`, `RELATO.md:11140`.

**Complementos nominais a preservar**

| Colab | Dia | Comp. | Fonte e destino |
|---|---|---|---|
| 174 | 26/10 | 11 | Divergência fatia diária × cron. RED DIA. `BACKLOG.md:2552` |
| 865 | 08/11 | 11 | Mesma classe. RED DIA. `BACKLOG.md:2552` |
| 865 | 12/10 | 10 | Juiz de HE noturna, certificação junto ao DP. `BACKLOG.md:2552` |
| 174 | 14/11 | 11 | Pausa de 60 min, divergência juiz × motor. Cadastro à lista do admin e RED estrutural da DIA. `BACKLOG.md:2552` |
| 200 | 29/10 | 11 | E6 e pareador vazios × espelho positivo. RED DIA. `BACKLOG.md:2552` |
| 200 | 02/11 | 11 | Idem. `BACKLOG.md:2552` |
| 218 | 14/11 | 11 | Idem. `BACKLOG.md:2552` |
| 296 | 02/11 | 11 | Idem. `BACKLOG.md:2552` |
| 382 | 10/11 | 11 | Idem. `BACKLOG.md:2552` |
| 516 | 23/10 | 11 | Idem, aproximadamente 4 h no caso D+1 excluído da lista noturna. Portão DIA e lista DP pendente. `BACKLOG.md:2552`, `RELATO.md:10987` |
| 727 | 10/11 | 11 | E6 e pareador vazios × espelho positivo. RED DIA. `BACKLOG.md:2552` |
| 727 | 11/11 | 11 | D+1, aproximadamente 4 h, excluído da lista noturna por pertencer à MOTOR. Portão DIA e lista DP pendente. `RELATO.md:10987` |
| 110 | 12/11 | 11 | E6 e pareador vazios × espelho positivo. RED DIA. `BACKLOG.md:2552` |
| 113 | 30/10 | 11 | Idem. `BACKLOG.md:2552` |
| 113 | 01/11 | 11 | Idem. `BACKLOG.md:2552` |
| 37 | 14/11 | 11 | Idem. `BACKLOG.md:2552` |
| 841 | 16/11 | 11 | Dia julgado muda dono. RED DIA. `BACKLOG.md:2552` |
| 218 | 21/11 | 12 | E6 zero × espelho com turno da véspera. RED DIA. `x_3_relato_motor.txt:1902` |
| 218 | 30/11 | 12 | Idem. `x_3_relato_motor.txt:1902` |
| 272 | 03/12 | 12 | Idem. `x_3_relato_motor.txt:1902` |
| 601 | 22/11 | 12 | Idem. `x_3_relato_motor.txt:1902` |
| 857 | 28/11 | 12 | Idem. `x_3_relato_motor.txt:1902` |
| 334 | [nao verificado] | [nao verificado] | Estrutura, dona MOTOR transferida à DIA. `x_3_relato_motor.txt:1973` |
| 922 | [nao verificado] | [nao verificado] | Idem. `x_3_relato_motor.txt:1973` |
| 935 | [nao verificado] | [nao verificado] | Idem. `x_3_relato_motor.txt:1973` |
| 868 | 16/11 | 11 | Pausa de 56min36s sem desconto, delta +1,0781 h. DIA/INTERVALO deve reconferir dono. `x_3_relato_motor.txt:2583` |
| 788 | 30/09 | 10 | Candidato fora dos 11 de origem. `RELATO.md:11097` |
| 788 | 02/10 | 10 | Idem. `RELATO.md:11097` |

Minutos dos onze casos E6/espelho são conhecidos apenas como intervalo coletivo de 103–418 min. Os demais minutos sem identificação acima permanecem [nao verificado]. `BACKLOG.md:2552`.

**F7c e B3**

- F7c afeta 81, 788, 936 e 369, cinco dias nas competências 10–12 e zero em competência entregue. Datas, distribuição e minutos individuais [nao verificado]. O destino foi expressamente decidido como lista DP, fora da f15, com dona `INTERVALO-PRE-ASSINALADO-CONTRATO`. `RELATO.md:1385,1475`, `BACKLOG.md:2922`.
- A bateria prova 330 min contra 270 devidos, pausa de 60 min. `app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`.
- B3 INTERVALO é regressão da candidata, sete colaboradores e 15,3 min na 11, um e 0,1 min na 12, zero na 10. Sua cura pertence à f15 da INTERVALO. `RELATO.md:1418,1430`.
- B3 Comercial foi curado na candidata t4. Incidência real, valores e cura na main [nao verificado]. RED DIA. `x_3_relato_motor.txt:10531,10536`.

**Prova documental de lista DP**

- 879, 16/10, encaminhamento registrado em `BACKLOG.md:2552` e `CORTES.md:795`, entrega [nao verificado].
- 1010, 04–05/11, pendente nominal em `logs/COMP11-LISTA-DP/pendente_col1010_r1.md`, com HE50 2,00 h e HE100 1,91 h em disputa. `RELATO.md:12234`, `BACKLOG.md:2145`. Valores por dia e entrega [nao verificado]. É contraprova da fatia MOTOR-DIA-DO-PAR.
- 788, 30/09, aparece no aviso ao DP da PAR com 57,4 min. A medida pertence àquela regra, e a entrega ficou com Ronald. `RELATO.md:5766,5913`.
- 516, 23/10, e 727, 11/11, constam expressamente fora da lista DP da NOTURNO, por serem da MOTOR. `RELATO.md:10987`.

**Portas para completar as medidas**

`turnos_do_colab`, `app/ponto/turnos.py:1864`; `pares_separados_pelo_teto`, `app/ponto/turnos.py:190`; `espelho_do_colab`, `app/ponto/services/espelho.py:1260`; `fechamento_em_memoria`, `app/ponto/services/fechamento.py:2151`; `periodos_do_dia`, `app/ponto/juiz_batida.py:225`. Medidas efetivas na sombra [nao verificado]. Nenhuma execução de produto ou alteração de arquivo.

## 19/12 11:21 · sessao 8f9c32340afa · - · - · origem=Ronald (tmux)

Os quatro bloqueios dos verificadores devem entrar na matriz RED da DIA, com origem e resultados esperados descritos nos anexos `x_4_verif_n1y.md` (§1–2) e `x_5_verif_n1v.md` (BLOQUEIA 1–2).

| Entrada | Resultado exigido | Porta envolvida |
|---|---|---|
| E20/10 23:00, S22/10 01:00, 1.560 min | Separar. A autorização nova não alcança D+2. | Espelho e fechamento carregam até D+1 23:59:59. `app/ponto/janelas.py:12-20`; main separa em `app/ponto/turnos.py:1453-1458`. |
| Diurno 08–17, E04:00/S17:01, 781 min | Preservar presença falsa e próxima E às 20:30. | Turno vivo usa marcos sem mapa diário, diferentemente do histórico. `app/ponto/turnos.py:1958-1960,2309-2312,2538-2565`. |
| E20/10 20:00/S21/10 01:00, E21/10 08:00/S22/10 05:27 | Segundo par separado, 1.287 min contra teto 780; E2 cabe no envelope da véspera até 09:00. | Espelho recorta DNA da véspera, fechamento carrega o envelope mensal. `app/ponto/services/espelho.py:1107-1109,1191`; `app/ponto/services/fechamento.py:819-841`. Main separa pelo teto. |
| 12x36 21:30–05:42, D−1 folga, D trabalho, única E04:00 de D | Preservar gabarito do turno vivo da main, D−1, expiração D09:42, ausência às 20:30, próxima E/seq1. | `app/ponto/turnos.py:1241,1982,2258,2310,2454,2538`. |

Os quatro representam regressões das candidatas, com incidência na frota [nao verificado]. A main possui a divergência estrutural de alimentação documentada nos anexos e nas portas citadas.

Para a sombra, usar `turnos_do_colab` (`app/ponto/turnos.py:1864`), `teto_na_lista.medir` (`app/ponto/services/teto_na_lista.py:39`), `autoridade_do_periodo` (`app/ponto/services/espelho.py:1031`), `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)` (`app/ponto/services/fechamento.py:648-674`), `turno_aberto_de`, `turnos_abertos_de`, `sequencia_na_jornada` e `proximo_tipo_de` (`app/ponto/turnos.py:2327,2354,2454,2538`). As APIs reais são `api_bater_ponto` (`app/api/views.py:395`, `app/api/views_core.py:378`).

As filas residuais, controles e respectivas referências foram encaminhados ao agente principal. Nenhum arquivo foi alterado e nenhuma rotina do produto executada.

## 19/12 11:18 · sessao cc47b0baaa21 · MOTOR-VIRA-FATIA-DA-DIA-1912-1115 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o alcance dos casos, os numeros e a ordem das fatias; reconferir o aval | onde: app/docs/CORTES.md:749-751

## DIVERGÊNCIAS

**1. Os casos da competência 12 ficaram fora da enumeração do aval.** O item 1 cita os domingos das competências 10 e 11. O aval anterior inclui expressamente os dois pares de 29/11, da competência 12.

Lei e correção pelo MOTOR-1N-ALCANCE-E-DOBRA e CASO-DE-ORIGEM. Incluir as três competências no portão da DIA. (`app/docs/CORTES.md:746,749-751`)

**2. IMPACTO com perda de precisão.** A fonte registra **1.626,6 minutos trabalhados e 1.755,6 minutos noturnos**, além de 180 minutos de intrajornada. O aval truncou os dois primeiros valores. (`x_7_relato_motor.txt:43`)

**3. Construção simultânea tem condição de arquivo livre.** A autorização para construir a DIA já precisa respeitar RAIAS item 1. A espera apenas pelo pouso da INTERVALO é insuficiente para liberar a escrita nos arquivos compartilhados. (`.claude/skills/raias-e-pouso/SKILL.md:36-40`; `x_9_arquivos.txt:6-7,14`)

Correção pela lei escrita. Liberar somente fatia com dossiê completo, arquivos livres e duração compatível com a cota. (`.claude/skills/fila-e-dossie/SKILL.md:34`; `app/docs/CORTES.md:827`)

## NOTAS PARA O CONTRATO

### 1. Fato de origem

**Confirmadas as mesmas duas classes de bloqueio.**

| Classe | n1v | n1y |
|---|---|---|
| Borda da competência | Fecho autorizado ultrapassa a carga financeira | Espelho exclui o DNA da véspera |
| Turno vivo | Muda a tipagem no diurno | Muda dia, expiração e tipagem mesmo com uma única entrada |

(`x_7_relato_motor.txt:1344,1489`)

Os três sítios citados conferem, com uma particularidade. C9 utiliza diretamente o histórico, enquanto espelho e fechamento alimentam o motor.

| Porta | Montagem |
|---|---|
| Espelho | Recorta as células pela competência. `app/ponto/services/espelho.py:1107-1109,1191` |
| Fechamento | Carrega células pelo envelope mensal. `app/ponto/services/fechamento.py:819,840,987` |
| C9 | Consulta `turnos_do_colab`. `app/ponto/services/teto_na_lista.py:68` |

**Outras portas que precisam entrar no censo da entrada única:**

- Turno vivo, `_turno_aberto_puro`, monta marcos e papéis próprios antes de chamar o pareador. `app/ponto/turnos.py:2258-2312`
- Histórico e julgamento por PK, com segmentação por vínculo e carregamento de DNA. `app/ponto/turnos.py:1895-1959,3223-3225`
- Motor, com montagem de marcos, DNA e papéis, e uma segunda passagem para consultar os turnos do juiz. `app/ponto/motor_calculo_v2.py:505-554,970-985`

Há ainda chamadas diretas ou com alimentação reduzida do pareador em `app/ponto/utils_turno_orfao.py:31`, `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/lastro.py:317`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/escala/services/propositor.py:117,152`, `app/chamados/services/fila_por_causa.py:197` e `app/ponto/management/commands/reconciliar_fantasmas.py:95`.

A necessidade de migrar cada uma dessas chamadas depende da semântica de sua pergunta [nao verificado].

### 2. Destino

**A DIA é a dona adequada.** A célula turno/marcos × um juiz por pergunta permanece vermelha, com dívida de 30 sítios, sendo 14 no motor e 16 fora. (`app/core/contratos_estruturais.py:225-231`; `app/docs/BACKLOG.md:1928`)

O novo corte amplia expressamente a DIA com a fatia da entrada única. O contrato deve incorporar essa ampliação ao objetivo anterior de zerar a catraca. (`app/docs/CORTES.md:769-775`)

O encerramento da MOTOR fica coberto pela decisão expressa de encerrá-la no x_1. Devem sobreviver as obrigações materiais dos avais anteriores:

- Col879 na lista do DP, redecisão dos 747 minutos e padrão na bateria v3. (`app/docs/CORTES.md:795`)
- Alcance pela classe que cruza a meia-noite, dobra devida pelo ciclo, demais HE sem decisão proibidas de subir e DIFF das competências 10–12. (`app/docs/CORTES.md:749-751`)

**O que cai do x_2 pela substituição integral:**

- Comboio MOTOR + INTERVALO.
- Barreira geral de pousos em `ponto/` até o comboio.
- Proibição de construir a DIA antes desses dois pousos.
- Cláusula específica «Nada exportado se toca», cuja repetição deixou de existir no x_1.

As quatro invariantes, o limite dos 14 sítios, a regra de cota e os desenhos permanecem. A proteção das competências pela legislação interna e a GUARDA também seguem vigentes. (`app/docs/CORTES.md:827-831`; `app/docs/PROMPTS.md:3700`; `app/docs/LEIS.md:160-161`)

### 3. Casos e lista do DP

Datas de competência consideradas pelo corte 21, conforme `app/ponto/janelas.py:22-34`.

| Caso | Dias identificados | Comp. | Minutos comprovados | Destino DP |
|---|---|---:|---|---|
| col129 | 11/10 | 10 | Parcela dos totais conjuntos de 1.626,6 trabalhados e 1.755,6 noturnos. Individual [nao verificado] | Lista determinada pelo. `app/docs/CORTES.md:749` |
| col155 | 04 e 18/10 | 10 | Mesma medida conjunta. Individual [nao verificado] | `app/docs/CORTES.md:749` |
| col129 | 02, 08 e 15/11 | 11 | 432 min de dobra por dia | `x_7_relato_motor.txt:43,422` |
| col155 | 15/11 | 11 | 432 min de dobra | `x_7_relato_motor.txt:43,422` |
| col879 | 16/10 | 10 | 747 min a redecidir. Main com 480 trabalhados e HE zero | Lista determinada e registrada em `app/docs/BACKLOG.md:2552`; `x_7_relato_motor.txt:796,811` |
| col988 | 16/10 | 10 | 196 min residuais de HE sem decisão | `x_7_relato_motor.txt:52,10874` |
| col988 | 29/10 | 11 | 276 min residuais de HE sem decisão | `x_7_relato_motor.txt:52,10874` |

A inclusão efetiva de cada linha na lista entregue ao DP está [nao verificado]. O dado fornecido comprova encaminhamentos e medidas, mas não contém o conteúdo nominal da lista.

Outros casos que precisam de destino explícito:

- **HJ-026:** 25/10, 01/11, 08/11, 15/11, 22/11 e 29/11 aparecem no corte de origem. São dez pares, mais col129 em 02/11. A distribuição nominal completa dos dez pares e seus minutos individuais está [nao verificado]. (`app/docs/CORTES.md:736`; `x_7_relato_motor.txt:10242`)
- **Pares B:** 13 pares em oito colaboradores, incluindo nove B_vivo em cinco. O aval não os enumera como RED. Identidades, dias e minutos individuais [nao verificado]. (`x_5_verif_n1y.md`, item 3.5; `x_7_relato_motor.txt:1386`)
- **col924 e col934:** 786 min em 21/09 e 658 min em 16/10, respectivamente, zerados na t10. Com o encerramento sem pouso, precisam de destino comprovado. (`x_7_relato_motor.txt:52`) [nao verificado]
- **F7c:** caso de bateria com 330 min apurados contra 270 devidos e 60 de pausa. Sua incidência real e inclusão na lista DP [nao verificado]. (`app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`)
- **B3:** o B3 Comercial havia sido apontado pelo verificador t3. Há também B3 da INTERVALO, medido separadamente. O destino integral desses resíduos está [nao verificado]. (`x_7_relato_motor.txt:10531,1418`)

O BACKLOG da MOTOR contém outros complementos e casos de origem além dos quatro colaboradores enumerados no novo aval. O encerramento deve dar destino também a eles. (`app/docs/BACKLOG.md:2552`; `x_7_relato_motor.txt:1902,1973,2583`)

### 4. Números do impacto

| Aval | Fonte | Conferência |
|---|---|---|
| 2 colaboradores | col129 e col155 | Confere |
| 1.626 min trabalhados, comp. 10 | 1.626,6 min | Corrigir |
| 1.755 min noturnos, comp. 10 | 1.755,6 min | Corrigir |
| 1.728 min de dobra, comp. 11 | 4 × 432 min de HE100 de feriado | Confere |
| col988, 472 min | 196 + 276 min de HE sem decisão residuais na t10 | Confere com esse rótulo |

(`x_7_relato_motor.txt:43,52,2138,10874`)

Os 472 minutos são uma medida da candidata t10. O valor atualmente devido na produção está [nao verificado].

### 5. Ordem da construção

O x_9 comprova dois arquivos em comum entre MOTOR n2b e INTERVALO f16:

- `app/core/tests/test_medida_turno_do_par.py`
- `app/escala/utils.py`

(`x_9_arquivos.txt:6-7,37,40`)

Com a DIA, a INTERVALO compartilha também `motor_calculo_v2.py`, `disputa_emissao.py`, `cartorio.py` e a segunda catraca. Esta exige registrar a baixa no mesmo commit. (`x_9_arquivos.txt:4,6-7,14-15`; `app/core/tests/test_medida_turno_do_par.py:518-550`)

Os seis desenhos constituem parte do dossiê. O dossiê atualizado da entrada única, com censo das portas, contrato de entrada e matriz RED fechados, está [nao verificado].

**A entrada única pode começar fora do motor.** Existem carregadores de DNA, de células e de papéis que permitem unificar a alimentação pelas autoridades existentes. Porém, o motor possui duas montagens próprias que também precisam entrar no censo. A suficiência de uma cura inteiramente externa está [nao verificado]. (`app/escala/utils.py:85-107`; `app/ponto/turnos.py:1958-1959`; `app/ponto/motor_calculo_v2.py:505-554,970-985`)

Qualquer toque no motor além dos 14 sítios autorizados exige novo `!`. (`app/docs/CORTES.md:772,828`)

### 6. Exportação

**A entrega da lista antes do export da competência 12 é compatível com a lei.** A L-113 permite o encaminhamento da diferença ao DP, preservando a trilha e o TXT anterior quando houver. (`app/docs/LEIS.md:160-161`)

A LACO-MEDE-IMPACTO exige medida pela função real, em colaboradores e minutos por competência, antes da decisão de redução. Abaixo de dez colaboradores e sem exportada errada, cabe lista ou aviso. (`app/docs/CORTES.md:735`)

O impacto de dois colaboradores corresponde ao recorte dos domingos. Há outras medidas da MOTOR, inclusive 19 pares em seis colaboradores e uma rodada anterior com 14 colaboradores afetados. O impacto integral do encerramento para lista está [nao verificado]. (`x_7_relato_motor.txt:1533,10804`)

### 7. Ordem viva e dependências

| Obra | Espera vigente identificada | Correção de ponteiro |
|---|---|---|
| INTERVALO | Comboio com MOTOR | Passa a pousar pelo rito próprio. `app/docs/BACKLOG.md:2922` |
| DIA | Pousos de MOTOR e INTERVALO | Assume a fatia MOTOR e espera a INTERVALO para pousar. `app/docs/BACKLOG.md:1928,2023` |
| ABONO | Pouso atrás do comboio | Retirar espera pela MOTOR e conferir arquivos com a DIA. `x_7_relato_motor.txt:1471,1494` | [nao verificado]
| APP | Pouso atrás do comboio | Mesma correção de dependência. `x_7_relato_motor.txt:1471` | [nao verificado]
| COMPETENCIA-PAGA | PREVISTO/FOLHA-ONLINE | Dependência direta atual da MOTOR [nao verificado]. `app/docs/BACKLOG.md:2545`; `x_7_relato_motor.txt:10854` |
| EC141 | INTERVALO, B3 e condições próprias | Eliminar referência histórica ao comboio encerrado. `app/docs/BACKLOG.md:2023-2024` |
| VAO-DA-JORNADA | 20/20 | Reconferir o dono do sítio 2691 com a DIA. `app/docs/BACKLOG.md:2411`; `x_7_relato_motor.txt:3385` |

O item 5 deve incluir o reaponte das dependências, além da troca do marcador da ORDEM-VIVA, para evitar esperas por pouso inexistente. (`.claude/skills/fila-e-dossie/SKILL.md:35`; `app/docs/BACKLOG.md:8-9`)

**Veredito:** transferência arquitetural procedente. O vermelho decorre da enumeração incompleta dos casos, dos números truncados e da condição de construção em arquivos compartilhados.

Conferência somente por leitura, sem alterações. Identidade Git da cópia [nao verificado]. Uma janela de leitura de `app/ponto/turnos.py:3100-3235` excedeu o limite solicitado.

## 19/12 11:10 · sessao eda405528e6f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: casar previsto e trabalhado na origem e corrigir a retencao L-033 | onde: app/ponto/juiz_batida.py:298

## 1. Classificação dos 56 vermelhos

| Grupo | Causa | Classe | Testes | [nao verificado]
|---|---|---|---:|
| F1 | Motor e oráculo alimentados incompletamente | F | 8 |
| F2 | Destino da migração deixou de ser um dia sem furo | F | 26 |
| F3 | Fixture do declarado zero montada depois da asserção | F | 1 |
| G1 | Cartório agora reconhece a falta da pausa por duração | G | 9 |
| G2 | Previsto cadastral anteriormente bruto | G | 7 |
| G3 | Publicação da HE de crédito em feriado | G | 1 |
| R1 | Previsto líquido combinado com valoração financeira conservada | R | 1 |
| C1 | Composição estática do juiz | C | 1 |
| C2 | Censo da geradora captura alimentação legítima | C | 1 |
| C3 | Contrato do teto temporal | C | 1 |
| **Total** | | | **56** |

A classificação individual está ao final, com os respectivos arquivos e linhas. Além da R1, encontrei a **R2, retenção indevida pela folha**, exposta pelos testes do cartório. Os dois defeitos de produção bloqueiam o pouso pelo PRINCIPIO de `CLAUDE.md:158-168`. [nao verificado]

Os nove vermelhos da L-086 ficam fora desta contagem, conforme o recorte fornecido. A cura em curso e a execução da f14 foram informadas pelo solicitante. Sua reprodução independente permanece [nao verificado].

## 2. Atraso que some

### F1 — O caso imediato nos oito testes [nao verificado]

**A regra manda descontar a pausa por duração também do trabalhado**, quando a jornada efetiva supera quatro horas e cabe nela a pausa cadastrada. Até quatro horas, sem pausa batida, conserva-se a presença integral. A indenização da duração sem batida fica zerada no recorte contratado. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:719`, `app/docs/PROMPTS.md:2901`, `app/ponto/juiz_batida.py:310-324`.

O I26-A1 apresenta dois insumos em bases diferentes:

- O previsto é produzido líquido por `app/escala/utils.py:2490-2493`.
- O teste chama o motor sem carregar `celulas_alimentadas`. O juiz financeiro responde `CELULAS_SEM_ALIMENTACAO` e conserva a valoração histórica, cujo desconto depende de segmentos de pausa. Sem segmentos, conserva o trabalhado bruto. `app/ponto/tests/test_o280_bateria_da_lei.py:129-160`, `app/ponto/juiz_batida.py:833-849,951-960`.
- A L-093 aplica corretamente sua fórmula aos insumos recebidos. O teto torna-se `max(0,660−680)=0`. `app/docs/LEIS.md:113`, `app/ponto/motor_calculo_v2.py:1338-1363`.

As contas devidas nos casos determinados, em minutos, são:

| Caso | Cadastro e batidas | P | T líquido | Atraso | Antecipada |
|---|---|---:|---:|---:|---:|
| I26-A1 | 07–19, E07:40/S19 | 660 | 680−60=620 | 40 | 0 |
| I26-A4 | 07–19, E07/S17 | 660 | 600−60=540 | 0 | 120 |
| I26-F1 | 19–07, E19:15/S07 | 660 | 705−60=645 | 15 | 0 |
| I26-F2 | 19–07, E19/S06:30 | 660 | 690−60=630 | 0 | 30 |
| I26-F3 | 19–07, E19:12/S06:48 | 660 | 696−60=636 | 12 | 12 |
| DNA congelado | 07–19, E09/S19 | 660 | 600−60=540 | 120 | 0 |
| O73 | 16–00, E16:30/S23:55 | 420 | 445−60=385 | 30 | 0 |
| Lote | 08–17, E09/S17 | 480 | 480−60=420 | 60 | 0 |

Fontes dos casos: `app/ponto/tests/test_o280_bateria_da_lei.py:5684-5685,5720-5721,5913-5932`, `app/ponto/tests/test_motor_dna.py:41-53`, `app/ponto/tests/test_o73_volta_do_intervalo.py:67-69,104`, `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:109-120`. Régua: `app/docs/LEIS.md:82,113`.

O DNA congelado continua exigindo 120 minutos de atraso. O resultado de 60 decorre do teto aplicado ao trabalhado bruto de 600 contra previsto660. `app/ponto/tests/test_motor_dna.py:41-54`, `app/ponto/motor_calculo_v2.py:1355-1363`.

A fixture do lote fabrica `_PerFalso` com trabalhado bruto, zero intervalo descontado e nenhuma `decisao_intervalo`. Deve consumir um período efetivamente calculado ou representar a decisão determinada completa. O atraso precisa ser 1h tanto isoladamente quanto no lote. `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:35-49,109-120,149-159`.

**Cura dos testes F1:** alimentar os mapas de células e vínculos como fazem as portas de produção, mantendo a geometria e as assertivas de pontualidade. `app/ponto/services/fechamento.py:400-418,987`, `app/ponto/services/espelho.py:1191,1214-1219`.

### R1 — A incompatibilidade também existe em produção

A classificação F dos oito testes resolve sua causa imediata. Há uma regressão financeira mais abrangente. [nao verificado]

O produtor da duração descontada limita apenas intermitentes, modo do intervalo, nominal e duração. O juiz financeiro tem outras condições de conservação. `app/ponto/juiz_batida.py:298-307,947-975`.

| Caminho | Por que P e T podem ficar descasados |
|---|---|
| Plantão | Desconta no previsto, embora a família financeira fique fora do recorte. `app/ponto/juiz_batida.py:298-307,949-950`, `app/ponto/motor_calculo_v2.py:2242-2246,3961-3989` |
| Múltiplos pares fechados | O contexto informa ausência de destinatário único e o juiz conserva a valoração histórica. `app/ponto/motor_calculo_v2.py:2953-2955`, `app/ponto/juiz_batida.py:974-975` |
| Ata recusada ou evidência incompleta | A decisão financeira é conservada, enquanto a fonte do previsto pode descontar a duração. `app/ponto/juiz_batida.py:879-892,970-972,1005-1007` |
| L-084 | Conserva expressamente o resultado histórico. O novo previsto pode alterar o limite da HE. `app/docs/PROMPTS.md:3996`, `app/ponto/juiz_batida.py:972-990` |
| F7c reservada | O gozo comprovado em presença de até 360 minutos permanece sem desconto na valoração histórica do 12x36. `app/ponto/juiz_batida.py:355,833-849` |
| Perfil divergente | O juiz conserva a valoração. A incidência em produção está [nao verificado]. `app/ponto/juiz_batida.py:876-877`, `app/core/configuracao_efeito.py:57` |

Existe inclusive um leitor de produção que carrega as células e chama o motor sem alimentá-las, o esmeril do espelho. A omissão afeta seus indicadores de pontualidade e HE. `app/ponto/services/esmeril_espelho.py:122-134,193-226`.

**O contraexemplo B-I27f independe da fixture incompleta.** Plantão 07–07, E07:30/S07 do dia seguinte. O previsto passa a 1.380, o trabalhado permanece 1.410 e desaparece o atraso30. A exclusão da família financeira permanece mesmo com alimentação completa. `app/ponto/tests/test_o280_bateria_da_lei.py:1195-1197,1315`, `app/ponto/motor_calculo_v2.py:2242-2246,3961-3989`.

Pela conservação exigida no contrato para famílias fora da fatia, o controle deve manter P1440/T1410/A30. A ampliação dessa família exigiria casar também a valoração do trabalhado. `x_2_contrato.md`, §4, item 2, `app/ponto/juiz_batida.py:949-950`.

**Quem perde dinheiro:** a redução indevida de atraso ou antecipada diminui o desconto. A redução do limite de HE, combinada com trabalho bruto, também pode aumentar a HE a pagar. O efeito depende do suprimido que retorna ao limite. `app/ponto/motor_calculo_v2.py:1355-1363,2093,2160-2178,3851-3867`.

Na L-084, a ausência de cobrança de pontualidade é legítima. O risco dessa classe está na mudança do resultado financeiro conservado, especialmente a HE. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`.

**Cura na origem:** `app/ponto/juiz_batida.py:298-324,947-975` e seus consumidores `app/escala/utils.py:2393,2493`, `app/ponto/motor_calculo_v2.py:2229-2273`. A decisão única deve fornecer bases financeiras compatíveis, inclusive nas classes conservadas. O previsto cadastral continua independente das batidas, conforme L-110, `app/docs/LEIS.md:138`.

**REDs necessários:**

- I26-A1 pela porta de produção, com célula, vínculo e batidas reais, exigindo P660/T620/A40/HE0. `app/ponto/tests/test_o280_bateria_da_lei.py:5684-5685`.
- Plantão 24h, com alimentação completa, exigindo a conservação P1440/T1410/A30. `app/ponto/tests/test_o280_bateria_da_lei.py:1315`.
- B6 21–03, E21/S22/E23/S03, gozo60. A regra dá P300/T300/I0/HE0. A classe reservada pode conservar T360 e criar HE60 pela redução do previsto. Caso proposto para certificação, execução [nao verificado]. `app/ponto/juiz_batida.py:355,833-849`, `app/ponto/motor_calculo_v2.py:2163-2178`.

**Grava dinheiro errado?** Sim, o descasamento alcança rubricas graváveis de atraso, antecipada e HE no fechamento e DiaPago. Incidência efetiva e valores exportados [nao verificado]. `app/ponto/services/fechamento.py:1217-1218,1268-1269,1422-1429`, `app/ponto/services/dia_pago.py:204-209,296`.

**Já existia na f14?** O trabalhado histórico da classe F7c é herança, registrada no contrato x2. O descasamento específico causado pela redução do previsto nasce na f15, conforme o diff fornecido de `app/escala/utils.py:2493`. Comparação executável com a f14 [nao verificado].

## 3. Migração que não aplica — F2

Os 26 vermelhos compartilham a fixture `_Cenario`, diretamente ou por herança. O colaborador da pergunta materializada tem cadastro 19–07, duração padrão60, entrada plantada às 19h e saída às 07h do dia seguinte. Faltam as duas batidas da pausa. `app/chamados/tests/test_plantio_noturno_mais1.py:48-56`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:53-84`, `app/escala/models.py:107-109,928-930`.

A cadeia causal dedutível é:

1. A f15 reconhece a falta dos dois marcos da duração e lavra um furo no dia de destino. `app/ponto/services/cartorio.py:1690-1713`.
2. A migração vincula a pergunta materializada ao dia correto. `app/chamados/services/fio.py:1369-1378`.
3. A pergunta encontra um dia acusador. A concordância da resposta com a luz exige também veredito coerente. `app/chamados/juizes.py:1572,1622-1634`.
4. `_descarimbados` consulta `pergunta_viva` nos dias velho e novo. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:477-500`.
5. O comando veta a aplicação quando `desc`, `delta` ou `erros` são positivos, faz rollback e deixa de criar o JSON. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:250-283`.

O DRY é especialmente esclarecedor. Passou pelas afirmações de três candidatas e três migrações tentadas. Falhou em `descarimbaria=0`. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:136-144`.

O veto compatível com essa cadeia é `descarimbaria >= 1`. O texto integral do veto, o valor exato, o delta e eventual exceção adicional estão [nao verificado]. Os três `ValueError` do anexo acontecem posteriormente, ao tentar encontrar o JSON de reversão inexistente. `app/chamados/tests/test_e1_v15f.py:222,250,263`.

### O veto deve permanecer

O aval PERGUNTA-RESPONDIDA-E-MARCO-ACESO exige explicitamente veredito que não acusa para a morte pela resposta concordante. Há selos que cobram essa condição. `app/docs/PROMPTS.md:1442,1445`, `app/chamados/tests/test_bug117_marco_no_espelho.py:145-153`, `app/chamados/tests/test_pergunta_respondida_e_marco_aceso.py:62-63`.

**Cura F2:** montar no `c_mat` a pausa efetivamente batida, por exemplo S00:00/E01:00, além das duas pontas já existentes. Assim a fixture volta a testar uma migração para destino limpo. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:53-84`.

O controle complementar deve conservar o caso com duas batidas e exigir o veto, e usar quatro batidas para exigir `descarimbaria=0`, `modo=APLICADO` e arquivo de reversão. A proteção é a mesma para produção. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:263-283`.

Ocorrências reais da migração com esse veto [nao verificado].

## 4. Cartório, protestos e O222 — G1

Os nove testes utilizam um produtor real de cadastro e DNA. A escala é 5x2, 08–17, sem janela de intervalo, com nominal persistido de 60 e flag falsa. O `save` deriva o modo duração. `app/ponto/tests/test_bateria_lavratura.py:448-465`, `app/escala/models.py:107-109,928-930`, `app/ponto/management/commands/gerar_celulas.py:95-112`.

O dia de controle E08/S17 tem previsto `540−60=480`, presença factual540 e duas batidas internas faltantes. A L-031 manda perguntar pela pausa pré-assinalada e o contrato da f15 estende o caso à marca verdadeira. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:719`, `x_2_contrato.md`, §4, item 9.

Portanto, **a pergunta nova é legítima nesses dias**. O cartório injeta os dois marcos faltantes na classificação, preservando as lâmpadas externas efetivamente acesas. Surge `FURO_PARCIAL` e veredito `furo`. `app/ponto/juiz_batida.py:784-799`, `app/ponto/services/cartorio.py:1690-1713`, `app/ponto/supra_juiz.py:468-478`, `app/escala/models.py:1769-1770`.

As contas dos contadores são:

- O222, quatro releituras, sendo uma do dia 23 originalmente sem batida e três dos dias 21, 22 e 24 com pausa faltante. `app/ponto/tests/test_bateria_lavratura.py:1169-1174,1214`.
- K2, dois protestos dos dias 21 e 24. O admin do dia 22 mantém a coluna vazia. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:83-89`.
- K3, três protestos, sendo dois novos e um congelado pelo admin. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:91-95`.
- DRY K3, classificação `FURO_PARCIAL` e contador1 pela coluna vigente do admin. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:194-215`, `app/ponto/services/cartorio.py:1216-1224`.

As releituras adicionais decorrem de dias adicionais alcançados pela emissão. O contador da falta escalar tem deduplicação por dia e ato. `app/ponto/services/cartorio.py:1204-1207,2177-2179,2279-2285`.

Para conservar a finalidade original dos nove REDs, a melhor atualização da fixture é declarar janela12–13 e bater S12/E13 nos dias que devem representar jornadas completas. A conta desses dias passa a ser P=T=`240+240=480`. Os dias propositalmente incompletos continuam discriminando O222, a precedência administrativa e o contador. `app/ponto/tests/test_bateria_lavratura.py:448-465,1169-1174`, `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:69-107`, `app/ponto/portas/celula.py:1693-1703`.

### R2 — A pergunta legítima pode indevidamente segurar a folha

A L-033 determina que um dia com entrada e saída batidas, cujo único furo seja a pausa, é pagável. A pergunta ao colaborador continua aberta. `app/docs/LEIS.md:83`.

O leitor `_furo_so_da_pausa` exige pelo menos uma lâmpada posicional apagada. Na nova classe escalar, as duas lâmpadas externas estão acesas e as faltas estão em `marcos_intervalo_faltantes`. Consequentemente, `apagadas=[]` e a isenção retorna falso. `app/folha/export.py:1327-1335`, `app/ponto/services/cartorio.py:1710-1713`.

O veredito acusador segue então para a retenção por `espelho_furo`. `app/folha/export.py:1353,1424-1429,1482-1486`.

**Cura na origem:** fazer o juiz da pausa entregar, na leitura da ata lavrada, a identidade das faltas escalares. `_furo_so_da_pausa` deve consumir essa resposta, preservando as recusas de ponta externa aberta, dúvida e desalinhamento. `app/ponto/juiz_batida.py:576-582`, `app/folha/export.py:1327-1335`.

**RED:** cadastro07–16, duração60, ambas as flags, E07/S16. P480/T480/I0, duas perguntas legitimamente abertas, `FURO_PARCIAL` somente da pausa e export pagável. Controle com ponta externa faltante continua retido. `app/docs/LEIS.md:82-83`, `app/folha/tests/test_furo_so_intervalo_nao_retem.py`.

**Grava dinheiro errado?** A falha comprovada pelo caminho de código é retenção indevida de pagamento, inclusive a exclusão pelo classificador do export. Dinheiro efetivamente gravado ou exportado errado [nao verificado]. `app/folha/export.py:1096-1102,1427-1429,1482-1486`.

**Já existia na f14?** A falta escalar lavrada é criação da f15. O leitor antigo da L-033 permaneceu restrito às lâmpadas posicionais. `x_4_diff_producao.patch`, alteração de `app/ponto/services/cartorio.py:1690-1713`, `app/folha/export.py:1327-1335`. Reprodução comparativa da f14 [nao verificado].

**Punição:** há alteração de veredito, protesto, chamado, push e retenção. Plantio de batida depende de resposta e anuência. Advertência disciplinar ou falta aprovada decorrente dessas perguntas na produção [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:786-807`, `app/chamados/services/materializacao.py:1546-1557`.

## 5. Teto temporal — C3

A emissão da pausa por duração tem teto de produção.

O único chamador de produção que fornece `batidas_para_perguntas` está no cartório. Ele exige `_turno_encerrado(data)` antes de consultar o juiz. `app/ponto/services/cartorio.py:1690-1701`.

Esse predicado utiliza `dias_encerrados`, que verifica turno vivo e instante de fim previsto, inclusive na virada da meia-noite. `app/ponto/services/cartorio.py:1336-1342`, `app/ponto/turnos.py:2074-2092,2127-2140`.

Ainda exige duas pontas com testemunha unívoca, ausência de órfãs, dispensas e pendências. `app/ponto/juiz_batida.py:276-295,784-799`.

O acusador estático encontrou a consulta de `PerguntaDisputa` e os campos de marcos faltantes dentro do juiz. A consulta trata validação existente. A emissão passa pela lavra do cartório. `app/ponto/juiz_batida.py:540-548`, `app/ponto/tests/test_contract_teto_temporal.py:19-25`.

Registrar em `app/ponto/tests/test_contract_teto_temporal.py:27`, dentro de `EXEMPT`:

```python
# Consulta de validacao existente. A declaracao escalar emitivel exige
# par fechado e _turno_encerrado no cartorio (teto por instante).
"ponto/juiz_batida.py",
```

RED adicional pela porta do cartório, turno 19–07, julgamento antes e depois das 07h, com controle de turno ainda aberto. `app/ponto/services/cartorio.py:1690-1701`.

Emissão efetiva antes do encerramento [nao verificado].

## 6. Outros gabaritos financeiros

### G2 — O previsto do PDF confirma 55h

O cadastro é 07–19, 12x36, com cinco dias de trabalho e duração padrão60. O `minutos_jornada=480` é deliberadamente diferente do previsto obtido dos marcos. `app/relatorios/tests/test_pdf_previsto_pelo_juiz.py:36-58`, `app/escala/models.py:109,928-930`.

Pela L-024, L-032 e pelo corte do turno curto:

**5 × (720−60) / 60 = 55 horas.**

O PDF deve afirmar 55h, preservar o confronto com 40h provenientes do campo `minutos_jornada` e ler o saldo pela mesma fonte. `app/docs/LEIS.md:75,82`, `app/docs/CORTES.md:719`, `app/relatorios/tests/test_pdf_previsto_pelo_juiz.py:56-60`.

Os demais valores:

- B6, cadastro21–03, duração60, E21/S03. P300, T300, I0, noturno300 de relógio e 342,86 legais. F2 tem HE0. F11r em dobra tem HE100300, toda noturna. `app/ponto/tests/test_o280_bateria_da_lei.py:1182-1185,1384-1390,1757-1763`, `app/docs/LEIS.md:82,85`, `app/docs/CORTES.md:719`.
- I26, D12F e N12S passam a P660=`720−60`. COM7 conserva P525=`600−75`. `app/ponto/tests/test_o280_bateria_da_lei.py:1238-1250,5674-5676`.
- Isento, P480=`540−60`, uma batida e realizado0. Órfãs, P480 pela mesma conta cadastral, realizado1180=`22:50−03:10` sob L-084. `app/ponto/tests/test_bateria_lavratura.py:633-645,811-819`.
- B-I28, P660 e P0 na folga seguinte. E18:51/S07:04, E07:32/S07:43. A base do primeiro par, pela janela e duração, é `720−60=660`. A cauda de 11 minutos pertence à discussão explicitamente pinada da L-097, cujo devido de HE é zero. O restante do gabarito de trabalhado precisa respeitar a decisão sobre essa cauda e a pendência multipar de R1. `app/ponto/tests/test_o280_bateria_da_lei.py:5125-5147,5240-5274`, `app/docs/LEIS.md:117`.

### F3 — Declarado zero no feriado

O teste do feriado consulta o declarado antes de `_batidas` montar a célula com DNA v1 sem modo de intervalo. Até esse ponto, o cadastro07–15 possui duração padrão60, logo P420=`480−60` e declarado60. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:231-247,323-328`.

A cura que preserva a finalidade discriminante é deslocar a asserção para depois da montagem da célula histórica. Com DNA v1 sem modo, o declarado permanece zero e a valoração conserva a classe histórica. `app/ponto/juiz_batida.py:298-307,951-957`.

O teste pode então continuar cobrando a retirada dos 60 minutos de suprimido da dobra integral de 540, obtendo HE100480. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:329-333`, `app/docs/PROMPTS.md:2956`.

### G3 — HE do crédito em feriado

Cadastro07–16, intervalo60. Batidas E07/S17, E18/E18:10, com crédito fechado10 e gozo60 ent

[truncado em 20000 de 30901 caracteres]

## 19/12 11:06 · sessao fbd84fa04cbb · - · - · origem=Ronald (tmux)

**Cartório — 9 G e 1 C, com regressão adicional na retenção da folha.**

Os nove testes de cartório usam cadastro real 5x2, 08–17, sem janela declarada. O modo duração é derivado pelo `save`, com nominal persistido de 60 minutos e flag falsa. O DNA vem do produtor real. `app/ponto/tests/test_bateria_lavratura.py:448-465`, `app/escala/models.py:107-109,928`, `app/ponto/management/commands/gerar_celulas.py:95-112`.

A L-031 manda perguntar para flag falsa, e o contrato x2 item 9 estende a pergunta à marca verdadeira. Pela L-032 e pelo corte de turno curto, P = 540−60 = 480. A presença lavrada pelas duas batidas continua 540. As duas faltas escalares entram no classificador, gerando `FURO_PARCIAL` e veredito `furo`. `app/docs/LEIS.md:79-83`, `app/docs/CORTES.md:719`, `app/ponto/services/cartorio.py:1690-1712`, `app/ponto/supra_juiz.py:468-478`, `app/escala/models.py:1769-1770`.

- O222 `test_O222_o_furo_ja_sai_cobrado_na_PRIMEIRA_passada` — G, 4 releituras = dia 23 sem batida + três dias com pausa não batida. `test_bateria_lavratura.py:1214`.
- `test_MORDE_os_dias_batidos_sao_ponto_fixo_na_PRIMEIRA_passada` — G, dias 21/22/24 = (`furo`, [`FURO_PARCIAL`], 540). `test_bateria_lavratura.py:1285`.
- `test_RED1_K2_primeira_passada` — G, 2 releituras e 2 protestos dos dias 21/24, admin22 coluna vazia. `test_a_tela_v18_protestos_gravado.py:76,98`.
- `test_RED1_K2_com_releitura` — G, 2 protestos dos dias 21/24. `:87,101`.
- `test_RED1_K3_primeira_passada` — G, 2 releituras dos dias 21/24, 3 protestos = 2 novos + 1 congelado admin22. `:76,104`.
- `test_RED1_K3_com_releitura` — G, `cods[22]=[FURO_PARCIAL]`. `:93,107`.
- `test_K1_cartorio_furo_que_vira_cobrado_na_releitura_nao_conta` — G, 3 protestos dos dias 21/22/24, dia 23 cobrado sem protesto. `:119`.
- `test_P1_segundo_ato_sem_forcar_nao_conta_dia_pulado` — G, primeiro ato 3 protestos = 2 novos + 1 congelado. Segundo ato deve contar zero pelo contrato de idempotência, execução da asserção [nao verificado]. `:127-129`.
- `test_DRY_K3_le_a_coluna_vigente_e_nao_grava` — G, `cods[22]=[FURO_PARCIAL]`, contador continua 1 pela coluna congelada. `:213-215`.

Para preservar os REDs originais, declarar janela 12–13 e bater S12/E13 nos dias completos, inclusive admin22 em K3. P=T=(12−8+17−13)×60=480. K2 mantém somente E08 no dia admin, e O222 mantém dia 23 totalmente sem batida. A propriedade do contador e precedência do admin permanece testável. `app/ponto/services/cartorio.py:1204-1224`, `app/ponto/portas/celula.py:1693-1703`.

**R adicional L-033.** A pergunta da pausa pode reter indevidamente o pagamento. `folha/export.py:1327-1335` exige lâmpada de pausa apagada, embora a falta escalar seja publicada em chave separada e as duas lâmpadas externas estejam acesas. A isenção falha, conduzindo a `espelho_furo` e colaborador fora do export. `app/folha/export.py:1424-1429,1482-1486,1096-1102`. Cura na resposta de leitura do juiz da pausa e seu consumo em `_furo_so_da_pausa`. RED com cadastro 07–16, pausa duração60, duas flags, E07/S16, pergunta viva, P/T480 e folha liberada. L-033 `app/docs/LEIS.md:83`. A classe escalar de falta nasceu na f15 conforme x4; ocorrência e dinheiro efetivamente exportado [nao verificado].

As perguntas e chamados novos são legítimos nesse cadastro. A sanção disciplinar efetiva permanece [nao verificado]. Plantio exige anuência e resposta humana, `app/chamados/services/materializacao.py:1546-1557`. Há opção humana `FALTA_DIA`, que pode gerar ausência aprovada, `app/chamados/catalogo/perguntas.py:124-136`, `app/chamados/services/materializacao.py:1266`. A simples emissão não demonstra essa escolha.

**C teto temporal.** Registrar em `EXEMPT`, `app/ponto/tests/test_contract_teto_temporal.py:26`, `ponto/juiz_batida.py`, com justificativa nominal: consulta `PerguntaDisputa` em `:540-548`, não emite. A falta escalar exige duas pontas com testemunha unívoca (`:276-295,784-799`) e seu único chamador com `batidas_para_perguntas` verifica `_turno_encerrado(data)` (`app/ponto/services/cartorio.py:1336-1342,1690-1701`), que exige ausência de turno vivo e fim previsto atingido (`app/ponto/turnos.py:2074-2092,2127-2140`). RED noturno antes/depois do fim previsto. Não há prova de emissão em turno aberto no dado fornecido.

## 19/12 11:06 · sessao ba00f8540419 · - · - · origem=Ronald (tmux)

**Financeiro: 18 testes.** Classificação por causa imediata, com uma regressão de produção adicional demonstrável pela leitura. [nao verificado]

- **F — 8 testes:** I26-A1/A4/F1/F2/F3, DNA, O73, pontualidade no lote. A bateria, DNA e O73 chamam o motor sem alimentar `celulas_alimentadas`; o juiz então conserva a valoração histórica, embora o previsto já seja líquido. O lote fabrica o período bruto sem decisão de intervalo. `app/ponto/tests/test_o280_bateria_da_lei.py:129-160`, `app/ponto/tests/test_motor_dna.py:41-53`, `app/ponto/tests/test_o73_volta_do_intervalo.py:76-89`, `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:35-49,109-120`, `app/ponto/juiz_batida.py:951-960`.
- **R — 1 teste:** B-I27f plantão. O desconto do previsto alcança plantão, mas sua família financeira fica expressamente fora do recorte. Previsto 1380 contra trabalhado 1410 apaga atraso30; pela conservação exigida, P1440/T1410/A30. `app/ponto/juiz_batida.py:295-307,949-950`, `app/ponto/motor_calculo_v2.py:2242-2246,3961-3989`.
- **G — 8 testes:** previstos da bateria (2), F2/F11r (2), I26, B-I28, PDF e HE f13. [nao verificado]
- **F — 1 teste:** declarado zero no feriado. A asserção precede a construção da célula DNA v1 sem modo, a qual faria o declarado voltar a zero. Mover a asserção para depois da fixture preserva a discriminação pretendida. Antes dela, P480−60=420 e declarado60 são devidos. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:231-247,323-333`.

**Contas da pontualidade:** L-032 e intervalo de duração acima de quatro horas exigem desconto também do trabalhado. `app/docs/LEIS.md:82,113`, `app/docs/CORTES.md:719`.

| Caso | Conta devida |
|---|---|
| I26-A1 | P660, T680−60=620, A40 |
| I26-A4 | P660, T600−60=540, S120 |
| I26-F1 | P660, T705−60=645, A15 |
| I26-F2 | P660, T690−60=630, S30 |
| I26-F3 | P660, T696−60=636, A12/S12 |
| DNA | P660, T600−60=540, A120 pelo DNA congelado 07–19 |
| O73 | P420, T445−60=385, A30, saída 5 tolerada |
| Lote | P480, T480−60=420, A60=1h |

`app/ponto/tests/test_o280_bateria_da_lei.py:5684-5685,5720-5721,5913-5932`, `app/ponto/tests/test_motor_dna.py:41-53`, `app/ponto/tests/test_o73_volta_do_intervalo.py:46-49,67-69`, `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:95-96,109-120`.

**Regressão de produção no casamento P/T:** folha e espelho alimentam as células, porém esmeril carrega células e omite a alimentação ao calcular, contaminando seus indicadores A1/A6. Além disso, a conservação financeira por múltiplos pares, ata recusada, L-084, evidência interna inconclusiva e F7c independe dessa omissão. O produtor de previsto desconhece todas essas recusas. `app/ponto/services/fechamento.py:987,400-418`, `app/ponto/services/espelho.py:1191,1214-1219`, `app/ponto/services/esmeril_espelho.py:122-134,193-226`, `app/ponto/juiz_batida.py:295-307,355,970-975,879-892`.

RED integral proposto: B6, 21–03, E21/S22/E23/S03, gozo reconhecido60. O ramo reservado F7c conserva T360, I0. A f15 reduz P a300, o que permitiria HE60 indevida. Pela regra T300/I0/HE0. A diferença de HE é nova, enquanto o T bruto pertence à herança F7c. Corrigir no juiz de intervalo e no casamento da fonte prevista, respeitando o recorte de conservação. `app/ponto/juiz_batida.py:355,833-849`, `app/ponto/motor_calculo_v2.py:2163-2178`, `app/docs/LEIS.md:82`. Execução desse RED [nao verificado].

Outro RED L-084 proposto para ciclo comercial 08–17, duração60, E13/S17/E17:30/S23. Se atribuída à mesma jornada e reconhecida a pausa30, T570/I30 em ambas versões, mas HE30 vira HE60 pela troca do limite 540 por 480+30. Viola o aval de conservação da main para L-084. `app/docs/PROMPTS.md:3996`, `app/docs/LEIS.md:118`, `app/ponto/motor_calculo_v2.py:3851-3867`. Execução [nao verificado]. Perfil divergente é possível pelo juiz, mas os leitores declaram o ramo `parametros=` morto. `app/ponto/juiz_batida.py:876-877`, `app/core/configuracao_efeito.py:57`.

O erro alcança rubricas graváveis no fechamento e DiaPago. `app/ponto/services/fechamento.py:1217-1218,1268-1269,1422-1429`, `app/ponto/services/dia_pago.py:204-209,296`. Incidência e dinheiro efetivamente gravado/exportado [nao verificado].

**Gabaritos pela regra:**

- Bateria lavratura, órfãs e isento: P540−60=480. Órfãs 03:10–22:50, realizado1180 preservado pela L-084. Isento com uma E08:05, realizado0. `app/ponto/tests/test_bateria_lavratura.py:448-481,633-645,811-819`.
- F2/F11r: P360−60=300, E21/S03, T300, I0, noturno300 relógio/342,86 reduzido, abatimento pelo diurno; F2 HE0 e F11r HE100300, noturna300. Alimentar a autoridade para os valores seguintes à primeira asserção. `app/ponto/tests/test_o280_bateria_da_lei.py:1182-1185,1384-1390,1757-1763`, `app/docs/CORTES.md:719`.
- Previsto I26: COM7 600−75=525; D12F/N12S 720−60=660. `app/ponto/tests/test_o280_bateria_da_lei.py:1238-1250,5674-5676`.
- B-I28: P660, dia seguinte P0. Lei da cauda: E18:51/S07:04 e E07:32/S07:43, T(720+4−60)+11=675, I0, HE0 mediante atribuição da pausa ao primeiro turno. O teste é um gêmeo medido que afirma HE11, associado a um PINADO HE0 pela lei; conservar o mecanismo de teste e certificar separadamente a pausa, pois a composição multipar continua recusada. `app/ponto/tests/test_o280_bateria_da_lei.py:5125-5147,5240-5274`, `app/docs/LEIS.md:117`.
- PDF: cinco dias de 07–19, P=5×(720−60)/60=55 h. `app/relatorios/tests/test_pdf_previsto_pelo_juiz.py:36-58`.
- HE f13: E07/S17 + crédito18–18:10, gozo60, I0, HE100 feriado600+10=610, portador `(10,0,10,10,0,0,True)`. Dia comum conserva portador zero e HE50 paga120=600−480. `app/ponto/tests/test_intervalo_he_parcela_f13.py:108-120`, `app/docs/PROMPTS.md:2956`, `app/docs/LEIS.md:154`.

A duração60 vem do cadastro, inclusive quando omitida na construção do objeto, e `save()` deriva o modo duração na falta de janela. `app/escala/models.py:109,928-931`. A reprodução direta da f14 permanece [nao verificado], embora sua volta verde tenha sido informada e o anexo x2 registre o previsto bruto nessa versão.

## 19/12 11:05 · sessao 72042ddb0133 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, suite e mutantes | onde: app/ponto/motor_calculo_v2.py:2031

## 1. Cura construída

A publicação das sete contribuições financeiras no portador passou para `_escrever_dobra_do_dia`. A reapuração repassa os argumentos sob o juízo existente. `app/ponto/motor_calculo_v2.py:2031,2058-2066,2200-2203`.

| Decisão | Conferência por leitura |
|---|---|
| D1 | Publicação concentrada no escritor único. `motor_calculo_v2.py:2058-2065` |
| D2 | Mesmas somas, preservada a ordem relativa ao consumo do intervalo e à escrita das noturnas. `motor_calculo_v2.py:3119-3122` |
| D3 | Chamada guardada pelo juízo, total acumulado exclusivamente sobre as parcelas. `motor_calculo_v2.py:2057,2200-2202` |
| D4 | Escritas da dobra concentradas nas linhas 2054 e 2062. Os demais sítios são resets. `motor_calculo_v2.py:1683,2115,3435,3786` |

A equivalência financeira executada permanece [nao verificado].

## 2. Ordem das escritas

| Antes — base | Depois — cópia |
|---|---|
| Valorar intervalo e noturnas das parcelas, `3101-3107` | Valorar intervalo e noturnas das parcelas, `3111-3117` |
| Escrever dobra das parcelas, `2192` | Escrever dobra das parcelas, `2202` |
| Reapurar HE por par pago, `2196-2199` | Publicar créditos no portador, `2058-2065` |
| Publicar créditos no portador, `3110-3117` | Reapurar HE por par pago, `2206-2209` |
| Consumir intervalo do portador, `3118` | Consumir intervalo do portador, `3120` |
| Escrever noturnas do portador, `3120` | Escrever noturnas do portador, `3122` |

Referências da tabela em `app/ponto/motor_calculo_v2.py`.

A antecipação da publicação atravessa somente a reapuração dos pares pagos. `_pagos_dia` seleciona períodos fechados, `_creditos` contém os períodos calculados para crédito e `_portador` é um período aberto. A reapuração escreve sobre `pagos` e consulta dos créditos o déficit de intrajornada. Portanto, por leitura, as contribuições creditadas permanecem iguais nesse deslocamento. `app/ponto/motor_calculo_v2.py:3043-3044,3070-3077,2206-2209`.

## 3. Gabaritos pela regra

| Rubrica | B1 existente | Dois créditos |
|---|---:|---:|
| Trabalhado | 390 | 375 |
| Intra indenizada | 45 | 30 |
| HE100 paga | 255 | 270 |
| HE100 creditada | 90 | 75 |
| HE100 feriado do dia | **345** | **345** |
| HE100 noturna | 90 | 75 |

`app/ponto/tests/test_intervalo_regressoes_f15.py:21-61`, `app/ponto/motor_calculo_v2.py:782-819`.

O novo teste atua na fronteira financeira com parcelas já julgadas. Essa escolha decorre da guarda de composição insegura quando existe mais de um turno aberto e inexiste borda posicional. `app/ponto/juiz_batida.py:1088`, `app/ponto/turnos.py:659`.

A conta verifica separadamente os créditos de 45 e 30 minutos, os 75 publicados no portador, o total retornado pelo escritor e a soma publicada do dia de 345 minutos. `app/ponto/tests/test_intervalo_regressoes_f15.py:43-61`.

## 4. Demais selos

Pelos predicados estruturais conferidos, nenhuma segunda acusação à publicação da f15 foi identificada.

| Selo | Objeto fiscalizado |
|---|---|
| `app/ponto/tests/test_ramo2b_c2_base_da_he.py:546-641` | Escrita dos dois campos da base da HE. |
| `app/ponto/tests/test_noturno_sitio_unico.py:29-158` | Escritor dos minutos noturnos legais e de relógio. |
| `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:129-148` | Delegação do cálculo do split à função compartilhada. |
| `app/ponto/tests/test_contract_juiz_batida.py:145,282,386` | Censo das portas e impressões de minutos trabalhados. |
| `app/ponto/tests/test_s5b_porta_unica.py:147-155` | Unicidade do carimbo. |
| `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:65-85` | Chamadas ao juiz e contadores do pareamento. |
| `app/ponto/tests/test_bug100_intra_da_autoridade.py:151-174` | Ausência do juiz paralelo e do pareamento por tipo. |
| `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156-208` | Autoridade do cadastro e do piso. |
| `app/ponto/tests/test_ramo2b_c2u_escopo.py:72-79` | Hash dos corpos dos motores partidos. |
| `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:23-33` | Leituras dos campos de jornada declarados lixo. |

O L-086 identifica precisamente o `setattr` registrado no anexo x_1. A cura mantém as duas escritas não nulas dentro do escopo reconhecido por `_dentro_do_escritor`. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:213-261`.

Resultado executado dos selos [nao verificado].

## 5. Diff

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
@@ -2030,3 +2030,3 @@
-    def _escrever_dobra_do_dia(self, periodos, *, reapuracao=False):
+    def _escrever_dobra_do_dia(self, periodos, *, reapuracao=False, portador=None, creditos=()):
@@ -2037,2 +2037,4 @@
         anterior: o comercial passa o par por `calcular_periodo` e por `calcular_mes`, e nao subtrai duas vezes.
+        Na composicao aberta, publica a contribuicao dos creditos no portador. O total continua sendo
+        o das parcelas valoradas, pois o portador representa os creditos na publicacao do dia.
         """
@@ -2055,2 +2057,10 @@
             total += he
+        if portador is not None:
+            portador.minutos_extra = sum(p.minutos_extra for p in creditos)
+            portador.minutos_extra_50 = sum(p.minutos_extra_50 for p in creditos)
+            portador.minutos_extra_100 = sum(p.minutos_extra_100 for p in creditos)
+            portador.minutos_extra_100_feriado = sum(p.minutos_extra_100_feriado for p in creditos)
+            portador.minutos_extra_50_noturna = sum(p.minutos_extra_50_noturna for p in creditos)
+            portador.minutos_extra_100_noturna = sum(p.minutos_extra_100_noturna for p in creditos)
+            portador.hora_extra_100 = any(p.hora_extra_100 for p in creditos)
         return total
@@ -2183,3 +2193,3 @@
-    def _reapurar_he_das_parcelas(self, pagos, creditos, dia):
+    def _reapurar_he_das_parcelas(self, pagos, creditos, dia, *, portador=None):
@@ -2191,3 +2201,3 @@
             partes = sorted(pagos + creditos, key=lambda p: p.entrada)
-            self._escrever_dobra_do_dia(partes, reapuracao=True)
+            self._escrever_dobra_do_dia(partes, reapuracao=True, portador=portador, creditos=creditos)
             dobra = True
@@ -3108,11 +3118,3 @@
                         if not _comercial:
-                            dobra_reapurada = self._reapurar_he_das_parcelas(_pagos_dia, _creditos, _d_a)
-                            if dobra_reapurada:
-                                # O escritor da dobra já valorou cada crédito, inclusive o split.
-                                # Publicar a contribuição na mesma peça que recebe o trabalhado.
-                                for campo in ('minutos_extra', 'minutos_extra_50', 'minutos_extra_100',
-                                              'minutos_extra_100_feriado', 'minutos_extra_50_noturna',
-                                              'minutos_extra_100_noturna'):
-                                    setattr(_portador, campo, sum(getattr(p, campo) for p in _creditos))
-                                _portador.hora_extra_100 = any(p.hora_extra_100 for p in _creditos)
+                            self._reapurar_he_das_parcelas(_pagos_dia, _creditos, _d_a, portador=_portador)
                         self._consumir_intervalo(_portador, None, None, None, (),
```

```diff
diff --git a/app/ponto/tests/test_intervalo_regressoes_f15.py b/app/ponto/tests/test_intervalo_regressoes_f15.py
@@ -7,2 +7,3 @@
 from escala.utils import intervalo_declarado_do_dia, minutos_previstos_do_dia
+from ponto.motor_calculo_v2 import Motor12x36, PeriodoCalculo
@@ -10,3 +11,3 @@
-from ponto.tests.test_intervalo_nucleo_f2 import DIA
+from ponto.tests.test_intervalo_nucleo_f2 import DIA, instante
@@ -41,2 +42,22 @@
+    def test_b1_dobra_de_dois_creditos_contada_uma_vez(self):
+        # Parcelas já julgadas no mesmo dia: 300 diurnos pagos + 45 e 30
+        # noturnos creditados, dois gozos de 15 e déficit 30 no último crédito.
+        # Pela regra da dobra, os 30 saem dos diurnos: 270 + 45 + 30 = 345.
+        # O portador recebe 75 de HE100, todos noturnos. No dia, 270 + 75 = 345.
+        motor = Motor12x36(feriados={DIA}, prorrogacao_noturna_pos5h=False)
+        pago = PeriodoCalculo(instante('17:00'), instante('22:00'), minutos_trabalhados=300)
+        primeiro = PeriodoCalculo(instante('22:15'), instante('23:00'), minutos_trabalhados=45)
+        segundo = PeriodoCalculo(instante('23:15'), instante('23:45'), minutos_trabalhados=30,
+                                 minutos_intrajornada_indenizada=30)
+        portador = PeriodoCalculo(instante('22:15'), None, turno_aberto=True)
+
+        total = motor._escrever_dobra_do_dia(
+            [pago, primeiro, segundo], reapuracao=True, portador=portador, creditos=[primeiro, segundo])
+
+        for p, he, noturna in ((pago, 270, 0), (primeiro, 45, 45), (segundo, 30, 30), (portador, 75, 75)):
+            f13.IntervaloHEParcelaF13Test.conferir_he(self, p, 0, he, feriado=he, not100=noturna)
+        self.assertEqual(total, 345)
+        self.assertEqual(sum(p.minutos_extra_100_feriado for p in (pago, portador)), 345)
+
```

## 6. Mutantes para o RED-CERTO

### M1 — Portador sem publicação

`app/ponto/motor_calculo_v2.py:2058-2065`.

```diff
-        if portador is not None:
-            portador.minutos_extra = sum(p.minutos_extra for p in creditos)
-            portador.minutos_extra_50 = sum(p.minutos_extra_50 for p in creditos)
-            portador.minutos_extra_100 = sum(p.minutos_extra_100 for p in creditos)
-            portador.minutos_extra_100_feriado = sum(p.minutos_extra_100_feriado for p in creditos)
-            portador.minutos_extra_50_noturna = sum(p.minutos_extra_50_noturna for p in creditos)
-            portador.minutos_extra_100_noturna = sum(p.minutos_extra_100_noturna for p in creditos)
-            portador.hora_extra_100 = any(p.hora_extra_100 for p in creditos)
         return total
```

Falhas esperadas:

- B1 existente recebe zero no portador, onde espera 90. `app/ponto/tests/test_intervalo_regressoes_f15.py:32-33`.
- B1 com dois créditos recebe zero no portador, onde espera 75. `app/ponto/tests/test_intervalo_regressoes_f15.py:58-59`.

Execução [nao verificado].

### M2 — Crédito somado duas vezes

`app/ponto/motor_calculo_v2.py:2065-2066`.

```diff
             portador.hora_extra_100 = any(p.hora_extra_100 for p in creditos)
+            total += portador.minutos_extra_100_feriado
         return total
```

O retorno passa de 345 para 420 minutos, devendo morrer na asserção do total. `app/ponto/tests/test_intervalo_regressoes_f15.py:60`.

Execução [nao verificado].

### M3 — `setattr` de volta ao laço

`app/ponto/motor_calculo_v2.py:3119`.

```diff
-                            self._reapurar_he_das_parcelas(_pagos_dia, _creditos, _d_a, portador=_portador)
+                            dobra_reapurada = self._reapurar_he_das_parcelas(
+                                _pagos_dia, _creditos, _d_a, portador=_portador)
+                            if dobra_reapurada:
+                                for campo in ('minutos_extra', 'minutos_extra_50', 'minutos_extra_100',
+                                              'minutos_extra_100_feriado', 'minutos_extra_50_noturna',
+                                              'minutos_extra_100_noturna'):
+                                    setattr(_portador, campo, sum(getattr(p, campo) for p in _creditos))
+                                _portador.hora_extra_100 = any(p.hora_extra_100 for p in _creditos)
```

O mutante restaura o segundo escritor com as mesmas somas financeiras. O selo deve acusá-lo pela resolução do nome do campo no laço literal. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:232-261,385-386`.

Execução [nao verificado].

## 7. Estado da entrega

- HEAD conferido em `69c3e239720840a069d48f029ebab346ca2b7324`.
- Sintaxe AST dos dois arquivos conferida com `PYTHONDONTWRITEBYTECODE=1`. `app/ponto/motor_calculo_v2.py:2031`, `app/ponto/tests/test_intervalo_regressoes_f15.py:43`.
- `git diff --check` passou e o diff contém exclusivamente os dois arquivos autorizados. [nao verificado]
- Os nove REDs da base são os fornecidos no anexo x_1. Sua reprodução, o verde de B1, o RED do novo contrato de argumentos, a morte dos mutantes e a suíte inteira permanecem [nao verificado]. [nao verificado]
- Certificação pendente conforme o rito em `.claude/skills/codex-e-agentes/SKILL.md:22-23`.

**LEI-AKITA** — origem `MotorBase._escrever_dobra_do_dia`, testemunha do escritor único em `app/ponto/motor_calculo_v2.py:2054-2065`. RED em `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385`. Juízes novos = 0.

## 19/12 11:05 · sessao e87072615f2a · - · - · origem=Ronald (tmux)

**Migração — 26 testes, classe F.** Todos compartilham a fixture `_Cenario`, direta ou indiretamente. Ela cadastra duração padrão de 60 minutos, mas monta somente a entrada plantada às 19h e a saída às 7h do dia seguinte, sem batidas internas. `app/chamados/tests/test_plantio_noturno_mais1.py:48-56`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:53-84`, `app/escala/models.py:107-109,928-930`.

O cartório da f15 passa a reconhecer a pausa sem batidas, lavrando furo que acusa. A pergunta antiga materializada e respondida continua viva porque `_resposta_concorda_com_a_luz` exige veredito coerente, conforme o aval de 25/10. O descarimbo continua encontrando essa pergunta após a migração, acionando o rollback global e impedindo a produção do JSON. `app/ponto/services/cartorio.py:1690-1713`, `app/chamados/juizes.py:1572,1622-1634`, `app/docs/PROMPTS.md:1445`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:241-283`.

O DRY passou pelas verificações de três candidatas e três migrações tentadas, falhando somente em `descarimbaria=0`. O veto efetivamente impresso, o contador completo e eventual exceção adicional estão [nao verificado]. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:136-144`.

**Cura da fixture:** inserir S às 00h e E à 01h na jornada noturna da materializada. Comservar o caso de duas batidas como RED do veto legítimo. A produção pode encontrar o mesmo veto quando falta a pausa. A trava deve continuar protegendo os carimbos. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:271-278`, `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:1445`.

**Regressão independente de retenção:** a folha ignora as faltas escalares, pois `_furo_so_da_pausa` reconhece apenas lâmpadas apagadas de pausa fixa. Com as duas lâmpadas externas acesas, retorna falso e impede a isenção exigida pela L-033. RED com entrada e saída acesas, faltas escalares lavradas e protesto `FURO_PARCIAL`, exigindo folha pagável. `app/folha/export.py:1328-1335,1353,1427-1429`, `app/docs/LEIS.md:83`. Valor efetivamente pago ou exportado [nao verificado].

## 19/12 11:02 · sessao c190c3c60ef8 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/ponto/services/cartorio.py:1446.

## 1. Cura entregue

| Decisão | Implementação |
|---|---|
| D1 | Conferência antecipada restrita às células com efeito inválido que passariam pelas guardas da lavra. Ambos os ramos reutilizam a decisão de pular. `app/ponto/services/cartorio.py:1446,1483,1547,1653,1716` |
| D1b | `completar_status` dispensa a conferência de efeito. `app/ponto/services/cartorio.py:1449` |
| D2 | O mesmo predicado de recusa é aplicado novamente antes dos efeitos de cada célula. `app/ponto/services/cartorio.py:1556,1844` |
| D3 | Vigia e passivo registram a recusa, incrementam `efeitos_ausencia_recusados` e prosseguem. A vigia retira a célula recusada dos fechados. `app/ponto/services/vigia_de_hora.py:187`, `app/ponto/services/furos_sem_cobranca.py:132` |
| D4 | A cobrança manual devolve `ok=False`, identifica o tipo, pede a correção do cadastro e conserva a trilha do toque. `app/chamados/services/cobrar_dia.py:39-46` |
| D5 | A prova do zero exige resposta zero do juiz para cada data sem linha. A alimentação de células, escalas e folgas é feita em lote. `app/ponto/services/dia_pago.py:447-493` |

A guarda adicional após a classificação, que compara a ponta sem par com a ata anterior, também participa da conferência. `app/ponto/services/cartorio.py:1830-1844`.

## 2. REDs escritos

Os sete testes entram pelas portas solicitadas. Os resultados abaixo descrevem a falha esperada sob cada mutante. A execução permanece [nao verificado]. [nao verificado]

| Caso | Teste e motivo esperado do RED | [nao verificado]
|---|---|
| a | `test_recorte_entregue_sem_par_invalido_conserva_ata_e_lavra_outro_dia` — a validação integral recusa o colaborador e impede a relavra válida. `app/ponto/tests/test_abono_a4_portas.py:215` |
| b | `test_completar_status_independe_de_efeito_invalido_em_outra_celula` — a exceção interrompe o preenchimento do status. `app/ponto/tests/test_abono_a4_portas.py:250` |
| c | `test_recusa_antes_de_emitir_cobranca_da_primeira_celula` — retirar a conferência antecipada permite emitir, carimbar ou chamar o push antes da recusa. Inclui controle positivo da cobrança da primeira célula. `app/ponto/tests/test_abono_a4_portas.py:275` |
| d | `test_recusa_efeito_na_vigia_preserva_o_lote_e_exclui_do_prazo` — a exceção interrompe a vigia antes do segundo colaborador e da emissão de prazo. `app/ponto/tests/test_vigia_de_hora.py:132` |
| e | `test_passivo_continua_depois_de_recusar_efeito` — a exceção impede o processamento do segundo item. `app/ponto/tests/test_abono_a4_portas.py:310` |
| f | `test_post_responde_recusa_de_efeito_e_grava_toque` — a exceção escapa pelo POST e impede a resposta de recusa. `app/chamados/tests/test_cobrar_dia.py:113` |
| g | `test_cartao_folga_suprimida_e_plantao_abonado_sem_linha_conserva_previsto` — a supressão da única linha diária apaga indevidamente as 11 horas previstas. Inclui o par com folga sem linha e resposta desconhecida do juiz. `app/relatorios/tests/test_lavratura_parcial.py:193` |

O caso a instala a fotografia histórica da ponta sem par na ata da fixture e exercita a guarda pelo comando real. A produção dessa fotografia pelas batidas permanece [nao verificado]. `app/ponto/tests/test_abono_a4_portas.py:215`.

## 3. Mutantes para certificação

Cada diff abaixo é independente e relativo à cura entregue. Os sete foram conferidos sintaticamente em memória. A morte de cada mutante pelo respectivo teste permanece [nao verificado]. [nao verificado]

### M1 — D1, volta a validar a seleção inteira

Teste que deve matar — caso a, `app/ponto/tests/test_abono_a4_portas.py:215`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1450,3 +1450,5 @@
             return []
-        return [cel for cel in cels if _erro_de_efeito(cel) is not None]
+        for cel in cels:
+            _recusar_efeito(cel)
+        return []
 
```

### M2 — D1/D2, retira a conferência anterior aos efeitos

Teste que deve matar — caso c, `app/ponto/tests/test_abono_a4_portas.py:275`. A recusa dentro do laço permanece ativa, permitindo provar a necessidade da conferência antecipada.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1450,3 +1450,3 @@
             return []
-        return [cel for cel in cels if _erro_de_efeito(cel) is not None]
+        return []
 
```

### M3 — D1b, volta a conferir efeito em `completar_status`

Teste que deve matar — caso b, `app/ponto/tests/test_abono_a4_portas.py:250`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1449,2 +1449,4 @@
         if completar_status:
+            for cel in cels:
+                _recusar_efeito(cel)
             return []
```

### M4 — D3, retira o tratamento da vigia

Teste que deve matar — caso d, `app/ponto/tests/test_vigia_de_hora.py:132`.

```diff
--- a/app/ponto/services/vigia_de_hora.py
+++ b/app/ponto/services/vigia_de_hora.py
@@ -20,3 +20,2 @@
 import datetime
-import logging
 
@@ -141,6 +140,5 @@
     from core.constants import isento_ponto
-    from ponto.services.cartorio import EfeitoAusenciaRecusado, julgar_celula, marcos_vencidos
+    from ponto.services.cartorio import julgar_celula, marcos_vencidos
 
     _w = write or (lambda _s: None)
-    registrar_recusa = write or logging.getLogger(__name__).warning
     hoje = timezone.localtime(agora).date()
@@ -184,10 +182,3 @@
                 tot['candidatas'] += 1
-                try:
-                    r = julgar_celula(c, cel.data, agora=agora, apply_=apply_, teto_de_hoje=True, write=_w) or {}
-                except EfeitoAusenciaRecusado as exc:
-                    if apply_ and not _pend:
-                        fechados.pop()
-                    tot['efeitos_ausencia_recusados'] += 1
-                    registrar_recusa(f'[EFEITO-AUSENCIA-RECUSADO] colab={c.pk} dia={cel.data}: {exc}')
-                    continue
+                r = julgar_celula(c, cel.data, agora=agora, apply_=apply_, teto_de_hoje=True, write=_w) or {}
                 for k in ('julgadas', 'pulados', 'emitidos', 'protestos', 'reconciliados'):
```

### M5 — D3, retira o tratamento do passivo

Teste que deve matar — caso e, `app/ponto/tests/test_abono_a4_portas.py:310`.

```diff
--- a/app/ponto/services/furos_sem_cobranca.py
+++ b/app/ponto/services/furos_sem_cobranca.py
@@ -33,3 +33,2 @@
 import datetime
-import logging
 
@@ -122,5 +121,4 @@
     from chamados.models import ChamadoColaborador
-    from ponto.services.cartorio import EfeitoAusenciaRecusado, julgar_celula
+    from ponto.services.cartorio import julgar_celula
     out = collections.Counter()
-    registrar_recusa = write or logging.getLogger(__name__).warning
     for _emp, cid, data, porta in itens:
@@ -129,8 +127,3 @@
         colab = Colaborador.objects.get(pk=cid)
-        try:
-            julgar_celula(colab, data, forcar=True, write=write)
-        except EfeitoAusenciaRecusado as exc:
-            out['efeitos_ausencia_recusados'] += 1
-            registrar_recusa(f'[EFEITO-AUSENCIA-RECUSADO] colab={cid} dia={data}: {exc}')
-            continue
+        julgar_celula(colab, data, forcar=True, write=write)
         viva = ChamadoColaborador.objects.filter(colaborador=colab, status_local__in=VIVOS,
```

### M6 — D4, retira a resposta da cobrança manual

Teste que deve matar — caso f, `app/chamados/tests/test_cobrar_dia.py:113`.

```diff
--- a/app/chamados/services/cobrar_dia.py
+++ b/app/chamados/services/cobrar_dia.py
@@ -40,8 +40,3 @@
                   'COBRAR-DIA manual por %s: dia=%s' % (getattr(autor, 'username', autor), data))
-    try:
-        out = cartorio.julgar_celula(colaborador, data, forcar=True, toque=True)
-    except cartorio.EfeitoAusenciaRecusado as exc:
-        return {'ok': False, 'msg': ('Cobrança do dia %s recusada (%s). '
-                                    'O cadastro do tipo de ausência precisa ser corrigido.' % (dd, exc)),
-                'chamados': [], 'perguntas': []}
+    out = cartorio.julgar_celula(colaborador, data, forcar=True, toque=True)
     if out is None:
```

### M7 — D5, retira a pergunta ao juiz dos dias sem linha

Teste que deve matar — caso g, `app/relatorios/tests/test_lavratura_parcial.py:193`.

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -454,4 +454,2 @@
     """
-    from datetime import timedelta
-
     from escala.models import CelulaDia
@@ -480,15 +478,3 @@
 
-    ini, fim = recorte
-    sem_linha = {ini + timedelta(days=i) for i in range((fim - ini).days + 1)} - datas
-    if not sem_linha:
-        return True
-    from escala.alimentacao import celulas_do_periodo, folgas_do_periodo
-    from escala.models import EscalaColaborador
-    from escala.utils import minutos_previstos_do_dia
-
-    celulas = celulas_do_periodo([colab.pk], ini, fim)
-    escalas = list(EscalaColaborador.objects.filter(colaborador=colab).select_related('tipo_escala'))
-    folgas = folgas_do_periodo([esc.pk for esc in escalas], ini, fim)
-    return all(minutos_previstos_do_dia(colab, data, celulas=celulas, folgas=folgas, escalas=escalas) == 0
-               for data in sorted(sem_linha))
+    return True
 
 
```

## 4. Integridade da entrega

Conferências estáticas realizadas na cópia:

- HEAD confirmado em `4c1fb1f269faf998cf57e08732ba06a1aae8ab67`.
- Dez arquivos alterados dentro do escopo autorizado.
- Sete testes acrescentados. A comparação da AST com a base confirmou que todos os métodos de teste preexistentes permanecem idênticos. [nao verificado]
- Análise sintática dos dez arquivos e dos sete mutantes concluída. `git diff --check` sem ocorrências.
- Nenhum arquivo novo, commit ou execução Django. Nenhum bytecode criado. [nao verificado]

**Certificação pendente** — suite, REDs executados, morte dos mutantes, rollback efetivo e comportamento em produção [nao verificado]. Ruff indisponível no ambiente. [nao verificado]

**LEI-AKITA:** origem=app/ponto/services/cartorio.py:1420 e app/ponto/services/dia_pago.py:447, testemunha=ata lavrada e minutos_previstos_do_dia, RED=sete casos acima, quem-mais-le=censo fechado, juizes novos=0, padrao=juiz unico.

**Perguntas de lei: 0.**

## 19/12 10:51 · sessao 9d9b6017d848 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e suite | onde: app/ponto/turnos.py:1233, app/ponto/services/espelho.py:1191

## Entrega

- D1 aplicado com a carga existente de `ini-1` a `fim+1`. `app/ponto/services/espelho.py:1107,1191`.
- D2 e D3 aplicados pelo argumento `marcos_do_teto_do_fecho`. O O68b conserva as pontas do candidato até o julgamento da continuidade. Essa guarda adicional é necessária para preservar V3 e V4, pois o teto ordinário de 840 minutos alcança o par de 780 minutos. `app/ponto/turnos.py:1015,1071,1233,1545,1571,2423`.
- D6 utiliza o DNA completo da geradora, incluindo a pausa de V3. `app/ponto/tests/test_teto_vira_aviso.py:725–749`.
- Base conferida em `71ee4b4ca257974e2797b0aaa52d78bc8b27c187`. O diff contém quatro arquivos, 211 inserções e 20 remoções.
- `git diff --check` e análise sintática AST concluídos com sucesso nos quatro arquivos.
- Suite Django, REDs executados, morte dos mutantes e impacto financeiro em produção **[nao verificado]**. [nao verificado]

## RED-CERTO

| RED | Asserção exigida | Mutante previsto |
|---|---|---|
| 1 | Par separado nas quatro portas | M10 — `app/ponto/tests/test_teto_vira_aviso.py:786` |
| 2 | Véspera, presença, tipo e sequência nos dois kernels, com propriedade de invariância sem candidato | M11 — `app/ponto/tests/test_teto_vira_aviso.py:836` |
| 3 | Igualdade do saldo comercial nas duas autoridades | M10 — `app/ponto/tests/test_o142_turno_invariante_na_janela.py:715` |

No RED 3, escolhi a competência 11/2026 com corte 20 e célula editada em **19/10/2026**, segunda-feira, para caber em `ini-1`.

Saldo esperado pela fórmula do motor: `8 − (44 × 4/4 + 3 × 44 + 44 × 4/5) = −203,20 h`. Com o recorte anterior, a primeira semana teria denominador 5 e o saldo esperado seria −194,40 h. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:723–769`, `app/ponto/motor_calculo_v2.py:3743–3749`. Execução **[nao verificado]**.

## Mutantes M1–M9

Correspondência estática conforme os anexos fornecidos. A morte de cada mutante nesta entrega permanece **[nao verificado]**.

| Mutante | Teste que conserva a asserção | [nao verificado]
|---|---|
| M1 | F1/F2, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:677` |
| M2 | F1/F2 e duração, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:652,677` |
| M3 | F3/F4, `app/ponto/tests/test_teto_vira_aviso.py:131` |
| M4 | F3/F4, `app/ponto/tests/test_teto_vira_aviso.py:131` |
| M5 | Fechos ordinários, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:652,783` |
| M6 | V1 nos dois kernels, `app/api/tests/test_l030_batida_pela_porta.py:69` |
| M7 | V2/V3/V4/V5, `app/ponto/tests/test_teto_vira_aviso.py:693` |
| M8 | V2/V3/V4/V5, `app/ponto/tests/test_teto_vira_aviso.py:693` |
| M9 | Dono com mapa de papéis vazio, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:426` |

### M10 — Espelho volta ao recorte

`app/ponto/services/espelho.py:1191`

```diff
-        motor.celulas_alimentadas = _celulas_da_geometria
+        motor.celulas_alimentadas = _celulas
```

Mordida prevista nos REDs 1 e 3. **[nao verificado]**.

### M11 — Turno vivo volta ao mapa geral

`app/ponto/turnos.py:2423`

```diff
-                                          marcos_intervalo=mi, marcos_borda=mb, marcos_do_teto_do_fecho=mpd),
+                                          marcos_intervalo=mi, marcos_borda=mb, marcos_por_dia=mpd),
```

Mordida prevista no RED 2 pela atribuição incorreta do dia da entrada. **[nao verificado]**.

## Diff integral

```diff
diff --git a/app/ponto/services/espelho.py b/app/ponto/services/espelho.py
index a1ed55222..5aa64c3b5 100644
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1190,3 +1190,3 @@
         _exige_memos(motor)
-        motor.celulas_alimentadas = _celulas
+        motor.celulas_alimentadas = _celulas_da_geometria
         motor.folgas_alimentadas = _folgas
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
index 94d492fa4..cf8aeae39 100644
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1014,3 +1014,4 @@
 
-def _fechar_aberto_com_saida_seguinte(turnos, marcos_por_dia=None, cont_max_s=14 * 3600):
+def _fechar_aberto_com_saida_seguinte(turnos, marcos_por_dia=None, cont_max_s=14 * 3600, *,
+                                      pares_com_aviso=()):
     """O68b (regra Ronald 27/09 11:0x): turno que ficou ABERTO fecha com a proxima SAIDA real do colab,
@@ -1069,2 +1070,5 @@
         j, o, _sai = alvo
+        if pares_com_aviso and (_identidade_batida(t.entrada), _identidade_batida(_sai)) in pares_com_aviso:
+            i += 1
+            continue
         dur_s = (_sai.timestamp - t.entrada.timestamp).total_seconds()
@@ -1186,3 +1190,3 @@
                   intra_max_s=TETO_PAUSA_SEGUNDOS, cont_max_s=14 * 3600, papel_por_minuto=None,
-                  ultima_batida=None, segmento=None):
+                  ultima_batida=None, segmento=None, *, marcos_do_teto_do_fecho=None):
     """Pareia batidas cruas (objs com .timestamp aware e .tipo E/S) em turnos.
@@ -1209,2 +1213,5 @@
 
+    `marcos_do_teto_do_fecho` alimenta exclusivamente o julgamento do teto do fecho com aviso.
+    Quando ausente, esse julgamento usa `marcos_por_dia`, como no histórico e no motor.
+
     O fecho com aviso exige continuidade do dono de vínculo em todos os dias das peças,
@@ -1225,2 +1232,3 @@
     pendentes = []
+    marcos_teto = marcos_por_dia if marcos_do_teto_do_fecho is None else marcos_do_teto_do_fecho
     cur = None
@@ -1452,3 +1460,3 @@
                 _dia_civil_fecho = timezone.localdate(cur["entrada"].timestamp)
-                _m_fecho = (marcos_por_dia or {}).get(_dia_civil_fecho)
+                _m_fecho = (marcos_teto or {}).get(_dia_civil_fecho)
                 _teto_fecho, _do_dia_fecho = _teto_do_fecho(_m_fecho, cur["entrada"], b)
@@ -1464,6 +1472,6 @@
                         _dia_fecho = _data_do_turno(cur["entrada"], _vespera_fecho, b, cont_max_s)
-                        _m_jornada = (marcos_por_dia or {}).get(_dia_fecho)
+                        _m_jornada = (marcos_teto or {}).get(_dia_fecho)
                         _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
                         _ontem_fecho = _dia_civil_fecho - datetime.timedelta(days=1)
-                        _m_vespera = (marcos_por_dia or {}).get(_ontem_fecho)
+                        _m_vespera = (marcos_teto or {}).get(_ontem_fecho)
                         _cauda = (_m_vespera and turno_cruza_meia_noite(*_m_vespera[:2])
@@ -1534,3 +1542,9 @@
     # Em seguida, os fechos com aviso decididos no laco sao efetivados se as pontas sobreviveram.
-    turnos = _fechar_aberto_com_saida_seguinte(turnos, marcos_por_dia, cont_max_s)
+    # No turno vivo, o teto ordinário do O68b pode alcançar um par que o teto
+    # do aviso separou. As mesmas pontas aguardam a certificação de continuidade.
+    pares_com_aviso = ()
+    if marcos_do_teto_do_fecho is not None:
+        pares_com_aviso = {(_identidade_batida(e), _identidade_batida(s)) for e, s, *_ in pendentes}
+    turnos = _fechar_aberto_com_saida_seguinte(turnos, marcos_por_dia, cont_max_s,
+                                               pares_com_aviso=pares_com_aviso)
     turnos = _fechar_aberto_na_pausa_sem_volta(turnos, bs, marcos_por_dia, cont_max_s, ultima_batida)
@@ -1557,3 +1571,4 @@
                 carregar_donos = (getattr(papel_por_minuto, 'donos_da_janela', None)
-                                  or getattr(marcos_por_dia, 'donos_da_janela', None))
+                                  or getattr(marcos_por_dia, 'donos_da_janela', None)
+                                  or getattr(marcos_do_teto_do_fecho, 'donos_da_janela', None))
                 if carregar_donos is None:
@@ -2407,3 +2422,3 @@
     turno = turno_aberto_vivo(parear_turnos(bs, papel_por_minuto=_papel_vivo,
-                                          marcos_intervalo=mi, marcos_borda=mb, marcos_por_dia=mpd),
+                                          marcos_intervalo=mi, marcos_borda=mb, marcos_do_teto_do_fecho=mpd),
                              agora, tipo_escala=te)
diff --git a/app/ponto/tests/test_o142_turno_invariante_na_janela.py b/app/ponto/tests/test_o142_turno_invariante_na_janela.py
index 33a6ea274..442914f50 100644
--- a/app/ponto/tests/test_o142_turno_invariante_na_janela.py
+++ b/app/ponto/tests/test_o142_turno_invariante_na_janela.py
@@ -713,2 +713,60 @@
 
+    @freeze_time('2026-11-25 12:00:00-03:00')
+    def test_RED_banco_comercial_le_folga_editada_na_semana_da_borda(self):
+        from ponto.janelas import periodo_apuracao
+        from ponto.management.commands.gerar_celulas import montar_dna
+        from ponto.portas.celula import editar_dia
+        from ponto.services.espelho import autoridade_do_periodo
+        from ponto.services.fechamento import recalcular_fechamento_mes
+
+        # Corte 20: a segunda-feira 19/10 cabe inteira em ini-1 na competência 11.
+        self.emp.dia_inicio_competencia = 20
+        self.emp.save(update_fields=['dia_inicio_competencia'])
+        ini, fim = periodo_apuracao(11, 2026, self.emp.dia_inicio_competencia)
+        um = datetime.timedelta(days=1)
+        vespera = ini - um
+        self.assertEqual(vespera, datetime.date(2026, 10, 19))
+        tipo = TipoEscala.objects.create(
+            codigo='O142I-BANCO-BORDA', descricao='Comercial 5x2', tipo_ciclo='5x2',
+            tipo_base=TipoEscala.TIPO_BASE_COMERCIAL, hora_inicio=datetime.time(8), hora_fim=datetime.time(17),
+            hora_inicio_intervalo=datetime.time(12), hora_fim_intervalo=datetime.time(13),
+            minutos_jornada=480, folga_dia_semana='5,6')
+        colab = Colaborador.objects.create(nome='O142I banco borda', cpf='[cpf]', empresa=self.emp,
+                                           posto=self.posto, situacao='ativo')
+        ec = EscalaColaborador.objects.create(colaborador=colab, posto=self.posto, tipo_escala=tipo,
+                                             ativa=True, data_inicio=vespera, trabalha_em_feriado=True)
+        dia = vespera
+        while dia <= fim + um:
+            trabalha = dia.weekday() < 5
+            CelulaDia.objects.update_or_create(
+                colaborador=colab, data=dia,
+                defaults={'trabalha': trabalha, 'origem': 'gerada', 'ata': None,
+                          'escala_geradora': ec, 'dna': montar_dna(ec, dia, trabalha)})
+            dia += um
+        agora = timezone.now()
+        autor = User.objects.create_user(username='o142i-banco-borda')
+        self.assertEqual(editar_dia(colab, vespera, False, autor=autor, motivo='Folga na borda',
+                                    agora=agora, rabo_adiado=[]), 'editada')
+        editada = CelulaDia.objects.get(colaborador=colab, data=vespera)
+        self.assertEqual((editada.trabalha, editada.origem), (False, 'editada'))
+        self.assertIs(ec.eh_dia_trabalho_calculado(vespera), True)
+        Batida.objects.bulk_create([
+            Batida(colaborador=colab, tipo=papel, timestamp=timezone.make_aware(datetime.datetime.combine(
+                ini, datetime.time(hora))), origem='app', aprovada=True)
+            for papel, hora in (('E', 8), ('S', 12), ('E', 13), ('S', 17))
+        ])
+        autoridade = autoridade_do_periodo(colab, ini, fim)
+        mensal = recalcular_fechamento_mes(
+            11, 2026, colaborador_ids=[colab.pk], somente_leitura=True, retornar_objeto=True,
+            propagar_falha=True, agora=agora)[colab.pk]
+        # 8 h trabalhadas, sem HE. Primeira semana: ter–sex são os 4 previstos
+        # dentro do período e na semana inteira. Três semanas cheias e a última
+        # com seg–qui dentro do período e 5 previstos na semana inteira.
+        jornada_proporcional = 44 * 4 / 4 + 3 * 44 + 44 * 4 / 5
+        esperado = round(8 - jornada_proporcional, 2)
+        self.assertEqual(autoridade.resultado.horas_trabalhadas, 8)
+        self.assertEqual(mensal.horas_trabalhadas, 8)
+        self.assertEqual(autoridade.resultado.saldo_banco_horas, mensal.saldo_banco_horas)
+        self.assertEqual(autoridade.resultado.saldo_banco_horas, esperado)
+
     def test_controle_fecho_anterior_preservado_na_virada(self):
diff --git a/app/ponto/tests/test_teto_vira_aviso.py b/app/ponto/tests/test_teto_vira_aviso.py
index 5334e1c0e..cbc0eb457 100644
--- a/app/ponto/tests/test_teto_vira_aviso.py
+++ b/app/ponto/tests/test_teto_vira_aviso.py
@@ -601,5 +601,6 @@
 
-    def _colab_sem_ata(self, tipo, nome, cpf, marcos_por_dia, marcas, troca=None):
+    def _colab_sem_ata(self, tipo, nome, cpf, marcos_por_dia, marcas, troca=None, *, dna_da_geradora=False):
         from colaboradores.models import Colaborador
         from escala.models import CelulaDia, EscalaColaborador
+        from ponto.management.commands.gerar_celulas import montar_dna
         from ponto.models import Batida
@@ -618,2 +619,4 @@
             dono = ec_b if troca and dia >= troca[0] else ec
+            dna = (montar_dna(dono, dia, bool(marcos)) if dna_da_geradora
+                   else {'dna_versao': 1, 'marcos': marcos})
             CelulaDia.objects.update_or_create(
@@ -621,3 +624,3 @@
                 defaults={'trabalha': bool(marcos), 'origem': 'gerada', 'ata': None,
-                          'escala_geradora': dono, 'dna': {'dna_versao': 1, 'marcos': marcos}})
+                          'escala_geradora': dono, 'dna': dna})
         batidas = Batida.objects.bulk_create([
@@ -691,2 +694,3 @@
         from escala.models import CelulaDia, EscalaColaborador, TipoEscala
+        from ponto.management.commands.gerar_celulas import montar_dna
         from ponto.turnos import proximo_tipo_de
@@ -713,3 +717,3 @@
             self.assertEqual(pares_separados_pelo_teto(turnos), [])
-            self.assertEqual(alimentacao['marcos_por_dia'], {ontem: (NOITE[0], datetime.time(3), None, None)})
+            self.assertEqual(alimentacao['marcos_do_teto_do_fecho'], {ontem: (NOITE[0], datetime.time(3), None, None)})
 
@@ -720,3 +724,3 @@
                     ((D, '17:30', 'E'), (amanha, '06:30', 'S')),
-                    troca=(amanha, tipo_dia) if troca else None)
+                    troca=(amanha, tipo_dia) if troca else None, dna_da_geradora=troca)
                 if troca:
@@ -728,6 +732,8 @@
                     celula_dia = CelulaDia.objects.get(colaborador=colab, data=amanha)
-                    self.assertEqual((celula_noite.trabalha, celula_noite.dna['marcos'], celula_noite.escala_geradora_id),
-                                     (True, noite, a.pk))
-                    self.assertEqual((celula_dia.trabalha, celula_dia.dna['marcos'], celula_dia.escala_geradora_id),
-                                     (True, dia, b.pk))
+                    self.assertEqual((celula_noite.trabalha, celula_noite.dna, celula_noite.escala_geradora_id),
+                                     (True, montar_dna(a, D, True), a.pk))
+                    self.assertEqual(celula_noite.dna['marcos'], {**noite, 'hii': '01:00', 'hfi': '02:00'})
+                    self.assertEqual((celula_dia.trabalha, celula_dia.dna, celula_dia.escala_geradora_id),
+                                     (True, montar_dna(b, amanha, True), b.pk))
+                    self.assertEqual(celula_dia.dna['marcos'], {**dia, 'hii': None, 'hfi': None})
                 vivo, turnos, alimentacao = self._vivo_com_julgamento(colab, _instante(amanha, '06:31'))
@@ -740,3 +746,5 @@
                 self.assertIsNone(vivo)  # V3 expira pelo diurno atual; V4 já fechou.
-                self.assertEqual(alimentacao['marcos_por_dia'], {D: NOITE} if troca else {D: NOITE, amanha: NOITE})
+                noite_com_pausa = (*NOITE[:2], datetime.time(1), datetime.time(2))
+                self.assertEqual(alimentacao['marcos_do_teto_do_fecho'],
+                                 {D: noite_com_pausa} if troca else {D: NOITE, amanha: NOITE})
 
@@ -754,3 +762,3 @@
             self.assertEqual(pares_separados_pelo_teto(turnos), [])
-            self.assertEqual(alimentacao['marcos_por_dia'], {D: (DIA[0], DIA[0], None, None)})
+            self.assertEqual(alimentacao['marcos_do_teto_do_fecho'], {D: (DIA[0], DIA[0], None, None)})
 
@@ -772,3 +780,3 @@
             self.assertEqual(pares_separados_pelo_teto(turnos), [])
-            self.assertIsNone(alimentacao['marcos_por_dia'])
+            self.assertIsNone(alimentacao['marcos_do_teto_do_fecho'])
             self.assertEqual(alimentacao['marcos_intervalo'],
@@ -776,2 +784,112 @@
 
+    @freeze_time('2026-11-25 12:00:00-03:00')
+    def test_RED_cauda_da_vespera_na_borda_inicial_da_competencia(self):
+        from escala.models import TipoEscala
+        from ponto.janelas import periodo_apuracao
+        from ponto.services.espelho import autoridade_do_periodo, espelho_do_colab
+        from ponto.services.fechamento import apurar_por_fatia, recalcular_fechamento_mes
+        from ponto.turnos import turnos_do_colab
+
+        ini, fim = periodo_apuracao(11, 2026, self.empresa.dia_inicio_competencia)
+        ontem, amanha = ini - UM_DIA, ini + UM_DIA
+        tipo = TipoEscala.objects.create(
+            codigo='C9-CAUDA-COMP', descricao='20h–05h contínuo', tipo_ciclo='6x1', tipo_base='12x36',
+            hora_inicio=datetime.time(20), hora_fim=datetime.time(5), minutos_jornada=540,
+            noturno=True, folga_dia_semana='6')
+        noite = {'hi': '20:00', 'hf': '05:00'}
+        colab, (e1, s1, e2, s2) = self._colab_sem_ata(
+            tipo, 'Cauda na competência', '[cpf]', {ontem: noite, ini: noite, amanha: noite},
+            ((ontem, '20:00', 'E'), (ini, '01:00', 'S'), (ini, '08:00', 'E'), (amanha, '05:27', 'S')),
+            dna_da_geradora=True)
+        historico = turnos_do_colab(colab, ontem, fim)
+        self.assertEqual(_forma(historico), [(ontem, e1, s1, False), (ini, e2, None, True),
+                                             (amanha, None, s2, False)])
+        recorte = turnos_do_colab(colab, ini, fim)
+        self.assertEqual(_forma(recorte), _forma(historico[1:]))
+        aviso, = pares_separados_pelo_teto(recorte)
+        self.assertEqual((aviso['situacao'], aviso['entrada'].pk, aviso['saida'].pk,
+                          aviso['vao_min'], aviso['teto_min']), (SEPARADO, e2.pk, s2.pk, 1287, 780))
+
+        agora = timezone.now()
+        autoridade = autoridade_do_periodo(colab, ini, fim)
+        espelho = espelho_do_colab(colab, timezone.localdate(agora), ini, fim,
+                                  agora=agora, periodo_exato=True)
+        apuracoes = []
+
+        def apurar_e_registrar(*args, **kwargs):
+            apuracao = apurar_por_fatia(*args, **kwargs)
+            apuracoes.append(apuracao.resultado)
+            return apuracao
+
+        with mock.patch('ponto.services.fechamento.apurar_por_fatia', side_effect=apurar_e_registrar):
+            mensal = recalcular_fechamento_mes(
+                11, 2026, colaborador_ids=[colab.pk], somente_leitura=True, retornar_objeto=True,
+                propagar_falha=True, agora=agora)[colab.pk]
+        resultado_fechamento, = apuracoes
+        for resultado in (autoridade.resultado, espelho['resultado'], resultado_fechamento):
+            self.assertEqual([(p.entrada, p.saida) for p in (*resultado.periodos, *resultado.periodos_ft)],
+                             [(e2.timestamp, None)])
+            self.assertEqual(resultado.horas_trabalhadas, 0)
+        self.assertEqual(mensal.horas_trabalhadas, 0)
+
+    @freeze_time('2026-10-25 20:30:00-03:00')
+    def test_RED_vivo_sem_candidato_preserva_vespera_e_tipagem_nos_dois_kernels(self):
+        from types import ModuleType
+
+        from django.contrib.auth import get_user_model
+        from django.test import override_settings
+        from django.urls import include, path
+        from rest_framework.test import APIClient
+
+        from escala.models import EscalaColaborador, TipoEscala
+        from ponto.models impo

[truncado em 20000 de 23334 caracteres]

## 19/12 10:45 · sessao db67b0a81f48 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: resolver a garantia transacional de D2 | onde: app/ponto/management/commands/lavrar_status_competencia.py:56

**Parei antes de editar, conforme a decisão D2.** Encontrei um caminho com `apply_=True` sem transação abrangendo a seleção inteira.

## Conferência de D2

| Chamador | Resultado |
|---|---|
| `processar_cartorio` | Transação pela opção `reler_lote=True`. `app/ponto/management/commands/processar_cartorio.py:70-73` |
| `julgar_celula` | Transação abrange julgamento e precedência. `app/ponto/services/cartorio.py:2526-2551` |
| `rejulgar_furos_do_vinculo` | Transação pela opção `reler_lote=True`. `app/escala/regua_defesa.py:690-692` |
| `celula_veredito_velho` | Transação externa abrange a seleção. `app/ponto/management/commands/celula_veredito_velho.py:158-174` |
| `lavrar_status_competencia` | **Sem transação abrangente.** Usa `completar_status=True`, com `reler_lote=False` por padrão. `app/ponto/management/commands/lavrar_status_competencia.py:52-57`, `app/ponto/services/cartorio.py:1015-1016,1084-1100` |

O último caminho grava o status individualmente pela porta em `app/ponto/services/cartorio.py:1009-1012`. A entrada transacional de `reler_lote` fica desativada.

Os chamadores unitários enumerados em x_1 passam pela transação interna de `julgar_celula`. A conferência individual desses chamadores nesta volta permanece [nao verificado].

## Efeitos externos

Encontrei também dois impedimentos à garantia solicitada.

- **Push:** a emissão chama `push_supervisao` diretamente, que chega ao envio por `webpush` sem aguardar o commit. `app/ponto/services/cartorio.py:2155,2199,2263`, `app/ponto/management/commands/detectar_ausencias.py:789-799`, `app/chamados/push_utils.py:89-110,33-45`.
- **Saída:** `julgar_colab` chama diretamente o escritor recebido, inclusive antes do encerramento da transação. A porta unitária entrega suas linhas pelo `finally`, inclusive após rollback. `app/ponto/services/cartorio.py:1050,2137,1277,2557-2559`.

## Entrega

A1–A3 continuam pendentes. Interrompi a construção pela condição expressa de parada em D2.

- Alterações realizadas nesta volta: nenhuma.
- REDs e diffs dos mutantes: não produzidos.
- Suite, rollback efetivo e mortes dos mutantes: [nao verificado]. [nao verificado]
- Django não foi executado.

## 19/12 10:43 · sessao eee8960c2c18 · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: curar os tres achados e certificar novamente | onde: app/ponto/services/cartorio.py:1420

**ABONO-LE-O-CATALOGO — verificação da a6**

Dos sete bloqueios anteriores, seis têm cura ou prova correspondente. B5 permanece parcialmente aberto. Há dois problemas adicionais no alcance e na propagação da recusa. `app/ponto/services/dia_pago.py:447-468`, `app/ponto/services/cartorio.py:1420-1434`, `app/ponto/services/vigia_de_hora.py:183`.

A conferência foi estática, exclusivamente em leitura. Identidade Git do hash, execução da inteira na a6 e resultados posteriores à sonda fornecida [nao verificado].

## 1. Os sete bloqueios da a3

| Bloqueio | Veredito | Teste que morde | [nao verificado]
|---|---|---|
| B1 — SUPRIME parcial | **Curado.** A lavra recusa a combinação antes de gravar. `app/ponto/services/cartorio.py:1433-1434` | `test_desconta_600_e_suprime_parcial_recusada`, `app/ponto/tests/test_abono_le_catalogo.py:199`. M3 morto no placar. |
| B2 — Efeito desconhecido | **Curado na lavra.** A exceção conserva a ata anterior nos dois ramos. `app/ponto/services/cartorio.py:1420-1434,1464,1589` | `test_inativacao_recusa_sem_batida` e `test_inativacao_recusa_com_adesao`, `app/ponto/tests/test_abono_le_catalogo.py:193-197`. M1 e M2 mortos. |
| B3 — Horizonte e entrega | **Prova entregue.** Versão determinada pela competência e preservação do mensal e DiaPago da 09 guardada. `app/ponto/services/cartorio.py:288-307` | `test_entrega_nao_muda_versao_da_competencia`, `test_09_guardada_conserva_mensal_e_diapago`, `app/ponto/tests/test_abono_a4_portas.py:97-129`. |
| B4 — Mensal misto | **Prova entregue.** A transição 1320/1320 → 660/660 → 0/0 termina com segunda passada idêntica. | `app/ponto/tests/test_abono_a4_portas.py:52-96`. |
| B5 — Zero conhecido no cartão | **Parcialmente curado.** O caso integralmente testemunhado funciona. Falta tratar a ausência de linha dentro do recorte, conforme achado A3 abaixo. `app/ponto/services/dia_pago.py:457-468` | `app/relatorios/tests/test_lavratura_parcial.py:140-190`. M6 e M7 mortos. |
| B6 — Faixa artificial | **Curado.** Cadastro, edição e aprovação passam pelas portas da tela com tipo de faixa existente. `app/ponto/precedencia.py:64` | `app/ponto/tests/test_abono_le_catalogo.py:58-83,102-169`. |
| B7 — Folga vira afastamento | **Curado.** Exige jornada originalmente positiva. `app/folha/causas.py:28-38` | `test_folga_coberta_por_suprime_sem_jornada_e_sem_escala`, `app/ponto/tests/test_abono_a4_portas.py:131`. M8 morto. |

O placar fornecido registra controle de 96 testes OK, falhas no RED e nos mutantes M1–M11. Sua vinculação exata à árvore a6 e os motivos individuais de todos os erros do RED [nao verificado]. `x_7_placares.txt:1-13`. [nao verificado]

## 2. Achados bloqueantes

### A1 — BLOQUEIA | Validação alcança dias que seriam pulados

Nos dois ramos, `_validar_efeitos_da_lavra` percorre todos os `cels` antes de determinar quais efetivamente receberão lavra. `app/ponto/services/cartorio.py:1420-1434,1464,1589`.

| Situação | Resultado |
|---|---|
| Impressão em dia | A validação precede o pulo. Uma ausência anteriormente válida cuja definição se tornou inválida normalmente também terá seus insumos alterados. Caso de impressão rigorosamente igual com efeito inválido [nao verificado]. `app/ponto/services/cartorio.py:1514-1529,1687-1706` |
| Entregue com batida sem par | Pode recusar antes da guarda que conservaria a ata. `app/ponto/services/cartorio.py:1524-1526,1693-1702` |
| Fora do vínculo em competência fechada | Pode recusar antes da guarda de vínculo. A competência fechada também pode decorrer de holerite publicado. `app/ponto/services/cartorio.py:1305-1324,1508,1656`, `app/folha/export.py:709-740` |
| Adiado | A unidade pode retornar antecipadamente antes do corpo. Já o pulo por teto `cedo` acontece depois da validação. `app/ponto/services/cartorio.py:2473-2502,1640-1660` |
| 09 guardada | A versão inferior a 6 exclui seus próprios dias da validação de efeito. Outra data v6 inválida pode recusar a seleção do colaborador. `app/ponto/services/cartorio.py:1425-1426,288-307` |

**Contraexemplo pela porta existente:** um colaborador possui uma célula v6 com batida sem par cuja ata deve ser conservada pela entrega, e outro dia com relavra legítima. A inativação do tipo da ausência do primeiro dia faz a validação abortar ambos antes de consultar a guarda. Na MAIN, essa recusa de efeito inexistia. `app/ponto/views_tipos_ausencia.py:72-86`, `app/ponto/catalogo/ausencias.py:240-250,293-296`, `app/ponto/services/cartorio.py:1420-1434,1693-1702`.

Outro caminho inequívoco é `completar_status`. O comando pretende preencher somente status, mas uma ausência inválida, inclusive numa célula com status já preenchido, pode abortar a seleção antes de `_completar_status`. `app/ponto/services/cartorio.py:995-1012,1521-1523,1689-1692`, `app/ponto/management/commands/lavrar_status_competencia.py:56-57`.

**Produtor:** a tela permite inativação e combinação SUPRIME/parcial. A sonda demonstra ausências aprovadas de tipos editáveis, inclusive `atestado` e `saida_antecipada`. Ocorrência atual de efeito inválido em dia protegido ou adiado [nao verificado]. `app/ponto/views_tipos_ausencia.py:64-86`, `x_8_medida_prod.txt:58-98`.

O teste do lote atual prova recusa de uma célula candidata à relavra. Falta o caso negativo em que a célula inválida seria pulada e as demais poderiam concluir. `app/ponto/tests/test_abono_a4_portas.py:149-183`.

### A2 — BLOQUEIA | A recusa pode derrubar outros lotes de produção

`processar_cartorio` trata corretamente a exceção por colaborador. O vigia de hora, também produtor de julgamento em produção, deixa-a escapar do laço da empresa. `app/ponto/management/commands/processar_cartorio.py:77-82`, `app/ponto/services/vigia_de_hora.py:159-190`.

**Contraexemplo:** durante um plantão, um tipo de ausência aprovada é inativado. Um colaborador com adesão anterior, célula de trabalho e marco vencido entra no vigia. O cartório recusa o efeito. A exceção interrompe a varredura antes dos próximos colaboradores e antes de `_emitir_no_prazo`. Na MAIN, a inativação do efeito não produzia essa exceção. `app/ponto/services/vigia_de_hora.py:23-32,164-190`, `app/ponto/services/cartorio.py:1589`, `app/ponto/catalogo/ausencias.py:293-296`.

O produtor está registrado a cada dez minutos com `--apply`. A ocorrência efetiva da interrupção em produção [nao verificado]. `app/config/crons.py:402`.

A proteção M10 cobre o comando principal. Falta prova equivalente pelo vigia e tratamento da recusa nas portas que precisam devolver uma resposta à tela. `app/ponto/tests/test_abono_a4_portas.py:149-183`, `app/chamados/views_cobrar.py:347-348`.

### A3 — BLOQUEIA | Zero testemunhado por uma data pode ocultar previsto de outra data sem linha

`previsto_zero_lavrado` verifica somente as datas presentes em `DiaPago`. `soma_do_periodo` considera a cobertura satisfeita quando existe linha na competência tocada. Assim, uma data ausente dentro da mesma competência fica fora de ambas as verificações. `app/ponto/services/dia_pago.py:457-468,862-906`.

**Contraexemplo concreto pelo caminho do cartão parcial:**

- Dia A, folga coberta por SUPRIME, previsto original zero e linha diária zerada. Esse produtor é demonstrado pelo teste de folga. `app/ponto/tests/test_abono_a4_portas.py:131-147`.
- Dia B, plantão de 660 minutos com ABONA integral aprovado, sem batidas e sem célula. A grade responde `sem_celula`. O motor considera o dia justificado, portanto o dia pode ficar sem linha diária. `app/escala/services/leitor_celula.py:519-523`, `app/ponto/services/fechamento.py:929-938`, `app/ponto/motor_calculo_v2.py:2893-2915`, `app/ponto/services/dia_pago.py:310-323`.
- O espelho consegue obter as 11 horas previstas de B pelo vínculo. A soma diária do recorte contém exclusivamente A, e a nova prova autoriza sobrescrever as 11 horas com zero. A MAIN conservava o previsto do espelho diante da soma zero. `app/ponto/services/espelho.py:1128-1130,1337-1345`, `app/relatorios/cartao_pela_celula.py:161-166,193-203,379-397`.

A sonda demonstra o produtor de linhas ausentes. Em dezembro, `atestado` integral tem 229 dias e somente 227 com DiaPago. O cruzamento desses dias com SUPRIME do mesmo colaborador e recorte [nao verificado]. `x_8_medida_prod.txt:80`.

O teste denominado `recorte_misto` instala deliberadamente **uma linha para o segundo dia**. Nessa geometria o predicado recusa corretamente o zero. O teste deixa escapar o contraexemplo acima. `app/relatorios/tests/test_lavratura_parcial.py:177-190`.

## 3. Censo dos chamadores da recusa

### `julgar_colab`

| Chamador | Consequência |
|---|---|
| `processar_cartorio` | Registra recusa e continua com o próximo colaborador. `app/ponto/management/commands/processar_cartorio.py:70-82` |
| `julgar_celula` | Propaga a exceção e desfaz a transação unitária. `app/ponto/services/cartorio.py:2526-2551` |
| `rejulgar_furos_do_vinculo` | Propaga. O comando que desfaz a corroboração captura somente `UniversoMudouSobATrava`. Pode interromper o lote depois de gravar a régua. `app/escala/regua_defesa.py:690-692,715-725`, `app/escala/management/commands/desfazer_corroboracao_regua.py:48-55` |
| `celula_veredito_velho` | Interrompe o ensaio, com rollback do atomic abrangente. `app/ponto/management/commands/celula_veredito_velho.py:158-198` |
| `lavrar_status_competencia` | Interrompe o comando. `app/ponto/management/commands/lavrar_status_competencia.py:52-57` |

### `julgar_celula`

| Chamador | Consequência |
|---|---|
| Signals de batida e ausência | Engolem com registro de erro. Interrompem o restante dos dias daquela chamada. `app/ponto/signals.py:97-114,165-186` |
| Signal de chamado | Engole com registro. `app/chamados/signals.py:233-241` |
| Alteração/regeneração da célula | Engole na modalidade ordinária. Propaga com `so_julgar` ou `apos_julgar`, podendo alcançar o plano de folgas e seu lote. `app/ponto/portas/celula.py:535-563`, `app/escala/folgas.py:387-415,444-477`, `app/escala/views_plano_folgas.py:245-252` |
| Pós-vínculo | Registra e continua o próximo dia. `app/colaboradores/services/pos_vinculo.py:69-85` |
| Reconciliador C2 | Engole e devolve contexto sem marco. `app/chamados/reconciliador.py:880-903` |
| Cobrança manual | Propaga através de `cobrar_dia` até a view, sem resposta de recusa tratada. `app/chamados/services/cobrar_dia.py:41`, `app/chamados/views_cobrar.py:347-348` |
| Vigia de hora | Interrompe a varredura da empresa. Achado A2. `app/ponto/services/vigia_de_hora.py:183-190` |
| `furos_sem_cobranca.cobrar` | Interrompe o lote. `app/ponto/services/furos_sem_cobranca.py:117-132` |
| `rejulgar_ausencia_em_folga` | Interrompe o comando. `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:76-80` |
| `curar_residuo_bug115` | Interrompe o comando. `app/ponto/management/commands/curar_residuo_bug115.py:98-105,146` |
| Rejulgamento adiado pelo próprio cartório | Callback registrado com `robust=True`. `app/ponto/services/cartorio.py:2473-2483` |

**Batida de chão preservada.** A criação continua passando pelo chokepoint de batida. O signal captura a exceção do julgamento e a porta mensal possui proteção própria. O erro de efeito pode deixar o julgamento atrasado, enquanto a batida permanece registrada. `app/ponto/registro_batida.py:221-230,244-252`, `app/ponto/signals.py:97-114`, `app/core/observ.py:86-92`.

## 4. Abono zero explícito e DiaPago

| Consumidor | Conferência |
|---|---|
| Mensal | Soma valores de abono e conta chaves exclusivamente do mapa de previsto. SUPRIME fica fora dessa contagem. `app/ponto/services/fechamento.py:1323-1326,1345-1348` |
| Conferência da folha | Soma valores. `app/folha/porta_export.py:145-150` |
| Prontidão | Soma os três mapas. `app/folha/export.py:1272-1283` |
| Contagem de dias abonados | Exige `minutos_abonados__gt=0`. A chave zero fica fora. `app/ponto/services/dia_pago.py:769-777` |
| Escritor diário | Usa cada chave para criar a linha, inclusive valor zero. Comportamento pretendido em D2. `app/ponto/services/dia_pago.py:318-323,365-390` |
| Calendário | A existência da linha determina `lavrada=True`, legitimamente para dia respondido. `app/ponto/services/dia_pago.py:987-1005` |

A prova M4 elimina a evidência diária e a M5 transforma zero em dia abonado. Ambas falham no placar fornecido. `x_7_placares.txt:7-8`.

**Retrato de exportada:** pode criar linha nova. A união das chaves determina os dias e `linha is None` conduz à criação, com as rubricas restantes zeradas. A MAIN já criava essas linhas quando uma ausência integrava os mapas legados. A 09 guardada retorna antes desse trecho. `app/ponto/services/dia_pago.py:518-542`.

## 5. `previsto_zero_lavrado`

| Caso | Resultado |
|---|---|
| Somente SUPRIME com linha | Zero comprovado para as datas presentes. |
| Recorte | Aplica `data__range`. |
| Competência | Aplica simultaneamente mês e ano. |
| Colaborador sem linha diária | Retorna `False`. |
| Somente ajuste mensal | Retorna `False`, pois exige `TIPO_DIA`. |
| Ata legada ou vazia | A data fica fora da diferença de conjuntos usada como prova. |
| SUPRIME com previsto original zero | Aceita zero. Aqui a decisão é sobre minutos exigíveis, independentemente da causa de afastamento. |
| Dia com previsto real e sem linha | Pode esconder previsto no cartão, conforme A3. |

`app/ponto/services/dia_pago.py:425-468`, `app/relatorios/cartao_pela_celula.py:135-166,337-342`.

A prova preserva a edição posterior do cadastro sem relavra. `app/relatorios/tests/test_lavratura_parcial.py:152-163`.

O helper acrescenta uma consulta de datas por colaborador e outra de atas quando a primeira encontra linhas. O agrupamento de `soma_do_periodo` para vários colaboradores permanece intacto. Os novos acessos estão no caminho individual do cartão, inclusive quando a projeção parcial acaba descartada em favor do mensal. `app/ponto/services/dia_pago.py:457-468,862-866`, `app/relatorios/cartao_pela_celula.py:337-379`, `app/relatorios/views.py:557-558`.

## 6. `_afastado` e igualdade entre foto e vivo

| Janela | Resultado pela regra atual |
|---|---|
| Folga coberta SUPRIME, original zero | `sem_escala` |
| SUPRIME sobre 660, resto sem previsto exigível | `afastado` |
| SUPRIME mais trabalho com previsto positivo | Prontidão numérica, sem motivo `afastado` |
| SUPRIME mais ABONA ou DESCONTA com previsto positivo | Não satisfaz `_afastado` |
| Ata legada | Conserva regra histórica de abono |
| SUPRIME com órfã na janela de previsto zero | Causa `sem_previsao_escala`, motivo de prontidão `sem_escala` |

`app/folha/causas.py:28-38,65-90,163-165`, `app/ponto/services/dia_pago.py:431-443`, `app/folha/export.py:1243-1256,1272-1283`.

A matriz passa por ambos os ramos do classificador. A prova de folga também passa pelo cartório e pelo escritor mensal reais. `app/folha/tests/test_abono_le_catalogo.py:56-89,115-137`, `app/ponto/tests/test_abono_a4_portas.py:131-147`.

A órfã do próprio dia integralmente coberto é uma construção sintética nesses testes. O produtor normal limpa as órfãs da cobertura integral. Uma órfã em outra data da janela continua sendo um caso pertinente. `app/escala/utils.py:1381-1383`, `app/folha/tests/test_abono_le_catalogo.py:117-129`.

## 7. Dinheiro e exportação

Nenhuma rubrica direta do TXT encontrada usa os três mapas modificados. HE, adicional noturno, intrajornada e atraso/saída antecipada usam seus próprios campos de horas. O bloco de falta segue o catálogo vigente. `app/folha/export.py:437-474,843-857,169-185`.

- **09 exportada e guardada:** mensal e DiaPago permanecem protegidos pela guarda existente. O teste comprova igualdade desses registros. `app/ponto/services/fechamento.py:39-55,773-792`, `app/ponto/services/dia_pago.py:518-524`, `app/ponto/tests/test_abono_a4_portas.py:110-129`.
- **Exportada fora da guarda:** o mensal e o retrato podem ser alterados pelos caminhos autorizados anteriormente. A v6 acrescenta um gatilho de relavra. O teste de horizonte comprova que a entrega não muda a versão. `app/ponto/services/cartorio.py:288-307,535-536`, `app/ponto/services/dia_pago.py:528-555`, `app/docs/LEIS.md:161`.
- **Produção fornecida:** zero empresas entregues de 10/2026 a 01/2027. O estado da entrega posterior à sonda [nao verificado]. `x_8_medida_prod.txt:33-36`.

Universo potencial diretamente observado nos campos da lavratura:

| Competência | INSS com previsto positivo | Minutos previstos | Minutos abonados |
|---|---:|---:|---:|
| 11/2026 | 253 dias | 182.988 | 182.988 |
| 12/2026 | 257 dias | 180.060 | 173.701 |

`x_8_medida_prod.txt:60,63,79,82`.

Alteração efetiva do TXT, elegibilidade, retenções e rubricas por colaborador [nao verificado]. Conforme o escopo solicitado, o impacto de folha na sombra permanece fora da contagem de bloqueios deste laudo.

## 8. Integridade das provas e asserções antigas

| Alteração | Julgamento |
|---|---|
| O219 | Acrescentar v6 à declaração esperada corresponde ao horizonte novo. `app/ponto/tests/test_o219_versao_da_regra.py:79-82` |
| C7 | Trocar 5 por 6 preserva relavra, razão da sobra e escrita única. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167` |
| B5u | Retirar o efeito do mutante preserva a reprodução da cegueira histórica à cobertura. A asserção de ausência não lavrada permanece. `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:169-189` |
| OS6 | Alimenta a variável adicional da fatia testada. `app/ponto/tests/test_os6_lastro_sem_banco.py:48` |
| C2b | Acrescenta efeito à impressão esperada e mantém a comparação do marcador de adesão. `app/ponto/tests/test_x1_folga_sem_adesao.py:132-166` |
| a5 | O par de quatro horas isola SUPRIME do defeito conhecido da pausa de turno curto. Previsto 660, realizado factual 240, exigível zero e quatro horas trabalhadas continuam sendo cobrados. `app/ponto/tests/test_abono_le_catalogo.py:217-235`, `app/relatorios/tests/test_lavratura_parcial.py:140-163` |
| a6 | A classe foi adicionada ao dublê existente, sem alteração de asserção. `app/ponto/tests/test_e4b_c5_sem_banco.py:1262-1266` |

A troca da geometria de cinco para quatro horas é justificada pelo ramo que desconta a pausa somente quando `_liq > 360`, defeito já representado por F7c como `expectedFailure`. `app/ponto/motor_calculo_v2.py:3068-3093`, `app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`.

As provas de cadastro, lote, persistência diária e guarda entram pelas portas reais. Há provas complementares de projeção com grade simulada. `app/ponto/tests/test_abono_le_catalogo.py:58-83,270-311`, `app/ponto/tests/test_abono_a4_portas.py:29-92,110-129`.

A execução independente dos 66 testes anunciados em x_10, a morte do mutante da classe ausente e a inteira da a6 [nao verificado]. [nao verificado]

## 9. Classes estruturais e filas

O efeito nasce no catálogo, passa pela grade e pela ata, e os três mapas convergem em `por_dia_da_grade`. Não identifiquei novo escritor de mensal ou DiaPago nos caminhos alterados. `app/escala/utils.py:1312-1335`, `app/ponto/services/cartorio.py:814-815`, `app/escala/services/leitor_celula.py:566-567`, `app/ponto/services/fechamento.py:1323-1348`.

**Filas contabilizadas**

1. **FILA — Catálogo congelado e fallback.** Suspensão, atraso e saída antecipada continuam SUPRIME no congelado, enquanto produção responde DESCONTA. Se a leitura viva falhar, o fallback pode fornecer o efeito antigo. Herdado, com ampliação das consequências pela nova projeção. `app/ponto/catalogo/ausencias.py:89-91,240-281`, `x_8_medida_prod.txt:9,26-27`, `app/docs/BACKLOG.md:2831`.

2. **FILA — Inconsistências de cadastro e acervo.** Criar código arbitrário pela tela continua possível, seguido de recusa de faixa no lançamento. Os seis registros históricos sem efeito vigente também permanecem como questão de acervo. Herdado. `app/ponto/views_tipos_ausencia.py:87-94`, `app/ponto/services/ausencia.py:75-82,418`, `x_8_medida_prod.txt:31`.

3. **FILA — Parcial ABONA e falta literal.** Jornada de 660, realizado 300 e parcial

[truncado em 20000 de 22545 caracteres]

## 19/12 10:39 · sessao bddbec0ac92a · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o alcance financeiro da alimentacao em D1 | onde: app/ponto/motor_calculo_v2.py:3743

## Bloqueio encontrado em D1

A ampliação de `celulas_alimentadas` altera também o **saldo do banco de horas comercial**, independentemente da guarda `_cauda`. A jornada proporcional utiliza os dias previstos da semana inteira, inclusive os exteriores à competência. (`app/ponto/motor_calculo_v2.py:3727–3749`)

Contraexemplo estático, com competência 11/2026, vínculo contínuo comercial 5x2 e célula de 20/10 editada para folga. A porta existente permite essa edição. (`app/ponto/portas/celula.py:737–758`)

Considerando os demais dias conforme o ciclo semanal, sem feriados intervenientes:

| Primeira semana da competência | Recorte atual | Envelope D1 |
|---|---:|---:|
| Dias previstos na semana | 5 | 4 |
| Dias previstos dentro da competência | 3 | 3 |
| Jornada proporcional | 26,4 h | 33 h |

**Diferença de 6,6 horas no saldo**, deduzida da fórmula em `app/ponto/motor_calculo_v2.py:3743–3749`. A célula ausente provoca o cálculo aritmético, enquanto a célula presente responde pela folga editada. (`app/escala/models.py:1234–1243,1516–1521`)

O saldo integra a composição financeira do fechamento e sua persistência. (`app/ponto/services/fechamento.py:122,431,1377`)

Incidência na frota, execução integrada e valor em reais [nao verificado].

## Censo D1

| Leitor em `app/ponto/motor_calculo_v2.py` | Efeito de célula exterior |
|---|---|
| 522 | Pode alterar a geometria pela véspera e pelos marcos do pareador. `app/ponto/turnos.py:1231–1247,1305–1307,1453–1478` |
| 543 | Pode alterar papéis de batidas internas pela reivindicação da ata vizinha. `app/ponto/turnos.py:1719–1744,1832–1838` |
| 619 | Pode substituir períodos da borda antes da atribuição financeira e da herança de jornada. `app/ponto/motor_calculo_v2.py:661–745,2665–2716` |
| 984 | Pode alterar a atribuição do dia pelo juiz, utilizada no cálculo financeiro. `app/ponto/motor_calculo_v2.py:984–998,2599–2606` |
| 1423 | Para uma data interna fixa, o previsto consulta as células da própria data. `app/escala/utils.py:2491–2506` |
| 1497 | Para uma data interna fixa, consulta o intervalo da própria data. `app/escala/utils.py:2444–2452` |
| 1531 | Para uma data interna fixa, consulta a extra declarada pela chave da própria data. `app/escala/models.py:1374–1385` |
| 2621 | Para uma jornada interna fixa, consulta a folga dessa jornada após o filtro da competência. `app/ponto/motor_calculo_v2.py:2713–2732` |
| 3727 | **Altera diretamente o saldo financeiro**, porque o denominador semanal inclui datas exteriores. `app/ponto/motor_calculo_v2.py:3743–3749` |

Há ainda o leitor da ata do ato em `app/ponto/services/fechamento.py:399–406`, que receberia as células exteriores pelo mesmo atributo. O impacto integrado dos caminhos de ata e herança está [nao verificado].

## Diff da entrega

Vazio. Parei na condição expressa de D1, antes das edições de D2–D8.

HEAD conferido em `71ee4b4ca257974e2797b0aaa52d78bc8b27c187`. `git diff --stat` e `git status --short` retornaram vazios.

## Mutantes M1–M9

Correspondência estática com os testes existentes e o laudo x_1 fornecido. [nao verificado]

| Mutante | Teste correspondente | Onde | [nao verificado]
|---|---|---|
| M1 | F1/F2, limite da carga financeira | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:677` |
| M2 | F1/F2 e controle de duração | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:652,677` |
| M3 | F3/F4, limite por instante | `app/ponto/tests/test_teto_vira_aviso.py:131` |
| M4 | F3/F4, fecho legítimo de 26 h | `app/ponto/tests/test_teto_vira_aviso.py:131` |
| M5 | Preservação dos fechos ordinários | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:669,725` |
| M6 | V1, gravação nos dois kernels | `app/api/tests/test_l030_batida_pela_porta.py:69` |
| M7 | V2/V3/V4/V5, DNA por dia | `app/ponto/tests/test_teto_vira_aviso.py:690` |
| M8 | V2/V3/V4/V5, DNA por dia | `app/ponto/tests/test_teto_vira_aviso.py:690` |
| M9 | Continuidade do dono com mapa vazio | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:426` |

Morte dos mutantes nesta base [nao verificado].

## Dois novos mutantes previstos

Diffs hipotéticos, condicionados à construção da cura.

**M10**, restaura o recorte do espelho em `app/ponto/services/espelho.py:1191`.

```diff
- motor.celulas_alimentadas = _celulas_da_geometria
+ motor.celulas_alimentadas = _celulas
```

**M11**, devolve o mapa do teto ao argumento geral em `app/ponto/turnos.py:2408`.

```diff
- marcos_borda=mb, marcos_do_teto_do_fecho=mpd
+ marcos_borda=mb, marcos_por_dia=mpd
```

REDs D4/D5, correção do DNA de V3 e execução dos mutantes [nao verificado]. Permanecem pendentes pela parada obrigatória de D1.

## 19/12 10:34 · sessao 4cef1641fcb4 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a alimentação da véspera e selar a tipagem sem candidato a fecho | onde: app/ponto/turnos.py:1468,1305

## 1. BLOQUEIA — Divergência financeira na borda inicial da competência

A guarda nova resolve o contraexemplo de D+2, mas a autorização do aviso ainda depende da disponibilidade do DNA da véspera. Histórico, espelho e fechamento recebem alimentações diferentes. `app/ponto/turnos.py:1468-1478`, `app/ponto/services/espelho.py:1107-1109`, `app/ponto/services/fechamento.py:819-841`.

**Contraexemplo:** reproduzir a geometria do teste de cauda de sete horas, deslocando-a para a abertura da competência 11. Vínculo contínuo, cadastro 20:00–05:00, células de trabalho e nenhuma ata interveniente. `app/ponto/tests/test_teto_vira_aviso.py:182-195`.

| Batida | Instante |
|---|---|
| E1 | 20/10 20:00 |
| S1 | 21/10 01:00 |
| E2 | 21/10 08:00 |
| S2 | 22/10 05:27 |

O segundo par tem 1.287 minutos, contra teto de 780. A entrada E2 ainda cabe no envelope da véspera, que termina às 09:00. `app/ponto/turnos.py:74-89,225-243`.

| Porta | Resultado deduzido |
|---|---|
| Histórico | Segundo par separado pela guarda `_cauda`. `app/ponto/turnos.py:1468-1478` |
| Espelho da competência 11 | Segundo par fechado com aviso. O DNA de 20/10 é excluído de `_celulas`, tornando `_cauda` falsa. `app/ponto/services/espelho.py:1107-1109,1191` |
| Fechamento da competência 11 | Segundo par separado. O envelope mensal de células inclui 20/10. `app/ponto/services/fechamento.py:819,840,987` |

Com vínculo contínuo, a carga especial da virada de vínculo também não restitui esses marcos ao espelho. `app/ponto/services/fechamento.py:357-381`.

A diferença alcança os períodos financeiros. O intervalo de sete horas entre S1 e E2 supera a guarda de herança de seis horas do motor. `app/ponto/motor_calculo_v2.py:557-580,2665-2691`.

Na main, o teto civil separava o segundo par nas três portas, conforme lado removido de x_2. Incidência real e valor das rubricas **[nao verificado]**.

## 2. BLOQUEIA — Turno vivo muda a tipagem mesmo sem candidato a fecho

O filtro de DNA resolveu o diurno de V1. Entretanto, um mapa noturno não vazio muda também a atribuição do dia pela `_vespera`. `app/ponto/turnos.py:1305-1307,2403-2409`.

**Contraexemplo:** escala contínua 12x36, 21:30–05:42, D−1 de folga, D de trabalho, somente E às 04:00 de D. Consulta às 20:30 de D, sem ata interveniente. Esse desenho de células pode ser produzido pelo gerador regular. `app/ponto/portas/celula.py:341-346`, `app/ponto/management/commands/gerar_celulas.py:73-112`.

| Resposta | Main | n1y |
|---|---|---|
| Dia atribuído à entrada | D−1 | D |
| Expiração | D 09:42 | D+1 09:42 |
| Presença às 20:30 | Falsa | Verdadeira |
| Próximo tipo | E | S |
| Próxima sequência | 1 | 2 |

Na main, `_vespera` recebia os marcos fixos do dia corrente. Na n1y, D−1 está ausente do mapa filtrado e `_vespera` devolve `None`. A diferença de dia altera diretamente a expiração. `app/ponto/turnos.py:297-331,1305-1307,2052-2085,2403-2409,2549-2558,2651-2656`.

As duas APIs consomem essa sugestão para gravar o tipo. A triagem e o painel também consomem a presença alterada. `app/api/views.py:560-584,660-665`, `app/api/views_core.py:543-567,648-653`, `app/ponto/services/triagem_batida.py:197-202`, `app/core/services/painel_op.py:80-83`.

O caso possui uma única entrada, portanto está fora da autorização de fecho com aviso. O teste V5 de folga cobre um par completo e deixa essa regressão escapar. `app/ponto/tests/test_teto_vira_aviso.py:743-755`.

Execução integrada e incidência na frota **[nao verificado]**.

## 3. Respostas aos seis quesitos

### 3.1. Fecho financeiro

A cura de D+2 está correta para a **autorização nova**. O limite é D+1 às 23:59:59, inclusive. A saída um microssegundo posterior recusa a materialização. `app/ponto/janelas.py:12-20`, `app/ponto/turnos.py:1568-1577`.

F1/F2 exigem separação tanto dentro da competência quanto na borda, incluindo ausência de horas trabalhadas nos fechamentos consultados. F3/F4 preservam o fecho legítimo de 26 horas terminado em D+1. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:677-712`, `app/ponto/tests/test_teto_vira_aviso.py:131-146`.

A igualdade geral entre as portas permanece reprovada pelo bloqueio 1. Duplicação financeira na frota **[nao verificado]**.

### 3.2. Turno vivo

- V1 diurno recupera o envelope utilizado pela main e cobra tipo e sequência efetivamente gravados nos dois kernels. `app/api/tests/test_l030_batida_pela_porta.py:69-97`.
- V2/V3/V4 exercitam janela mista, troca e continuidade. `app/ponto/tests/test_teto_vira_aviso.py:690-741`.
- V5 mantém marcos iguais na classe cruzada e conserva as duas pausas quando `_tem_i2` está ativo. `app/ponto/turnos.py:2376-2388,2403-2406`, `app/ponto/tests/test_teto_vira_aviso.py:743-775`.

A invariância com a main falha no bloqueio 2. O comportamento com todas as variantes de ata acesa está **[nao verificado]**.

### 3.3. Importação

Nenhum ciclo novo identificado por leitura estática. `ponto.janelas` importa somente `datetime` no topo. As dependências de Django e dos demais apps estão dentro das funções. `app/ponto/janelas.py:1-20,48-64,87-104`, `app/ponto/turnos.py:42`.

Inicialização efetiva do app, cron e migrations **[nao verificado]**.

### 3.4. Asserções e mutantes

Na comparação da volta com n1w, a única alteração de resultado exigido anteriormente é o caso de 1.560 minutos terminado em D+2. Na n1y, os dois cenários corrigidos conservam as asserções anteriores e V3 acrescenta duas verificações de persistência. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:652-674`, `app/ponto/tests/test_teto_vira_aviso.py:717-741`, anexos x_1 e x_8.

Contra a main, existem também as mudanças de gabarito previstas pela obra em COL129, na lista C9 e no teste puro de col879. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:55-69,104-114`, `app/ponto/tests/test_col129_teto_vira_lista.py:74-108`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.

O placar fornecido registra 82 testes verdes no controle, nove falhas no RED e nove mutantes mortos. `x_7_placar.txt:1-11`. [nao verificado]

| Mutante | Mordida compatível com a regra |
|---|---|
| M1/M2 | F1/F2 e duração em D+2. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:652-712` |
| M3/M4 | Limite por instante e fecho legítimo de 26 h. `app/ponto/tests/test_teto_vira_aviso.py:131-146` |
| M5 | Preservação dos fechos ordinários. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:669-674,725-745` |
| M6 | Presença, sugestão e gravação diurna. `app/api/tests/test_l030_batida_pela_porta.py:69-97` |
| M7/M8 | Seleção do DNA por dia. `app/ponto/tests/test_teto_vira_aviso.py:690-741` |
| M9 | Continuidade do dono, inclusive no mapa vazio. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:426-455` |

Os nomes das falhas são coerentes com os mutantes. M7 também apresenta um erro, cuja causa exata, assim como o traceback dos demais e o hash da execução, está **[nao verificado]**.

### 3.5. Consultas e exportadas

O lote de presença fornece os vínculos e células previamente carregados. O teste compara o custo de uma entrada aberta, um candidato ao fecho e dois candidatos em lote. `app/ponto/turnos.py:2519-2546`, `app/ponto/tests/test_colabs_em_turno_stored.py:63-97`.

Existe custo adicional condicionado à carga dos donos nas bordas financeiras, conforme fila 3.

A sonda de 625 colaboradores declara zero exposição TXT e zero casos A de borda nas competências 10–12. Ela identifica 13 pares B em oito colaboradores, dos quais nove pares B_vivo em cinco colaboradores. `x_6_alcance.txt:4,19-50`.

A sonda identifica a árvore n1v. O impacto integral da n1y contra a main, minuto por minuto e rubrica por rubrica nas exportadas, permanece **[nao verificado]**. O corte autoriza o recálculo específico da competência 10 com publicação da diferença ao DP. `app/docs/CORTES.md:730-733`.

### 3.6. Cenários corrigidos na n1y

**Relógio do espelho — aprovado por leitura.** A data civil agora deriva do mesmo `agora` congelado. As competências terminadas em 20/10 e 20/11 cabem no limite de 24/11. As exigências sobre os períodos e fechamento permanecem. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:383-387,676-712`, `app/relatorios/cartao_pela_celula.py:37-39`.

**Vínculos antes das células — aprovado quanto à vigência e à propriedade.** A e B nascem antes das respectivas células. V3 verifica os donos persistidos, e continua exigindo separação, aviso e conservação das duas PKs. `app/ponto/tests/test_teto_vira_aviso.py:602-625,717-741`.

A fidelidade integral do DNA ao produtor ainda apresenta a ressalva da fila 4.

## 4. FILA

| # | Contraexemplo |
|---|---|
| 1 | O fecho ordinário de 1.620 minutos terminado em D+2 continua podendo ultrapassar a carga financeira quando colocado no último dia da competência. Saldo herdado expressamente preservado por x_4. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:669-674`, `app/ponto/janelas.py:12-20`. |
| 2 | E14:00/S04:30 seguida de E05:00/S08:00. O histórico conserva o segundo par em D+1, enquanto a herança financeira de seis horas pode atribuí-lo a D após a nova autorização do primeiro fecho. Resíduo já identificado em x_5. Impacto em rubricas **[nao verificado]**. `app/ponto/tests/test_teto_vira_aviso.py:777-822`, `app/ponto/motor_calculo_v2.py:2665-2707`. |
| 3 | E17:30 no último dia da competência, S06:30 no seguinte. O candidato pode disparar `vinculos_dos_dias` adicional por colaborador/fatia. A carga é memorizada por janela. `app/escala/utils.py:111-141`, `app/escala/alimentacao.py:346-371`. |
| 4 | V3 utiliza um template noturno com pausa fixa 01:00–02:00, mas grava DNA sem essa pausa e exige igualdade com o dicionário reduzido. A geradora de produção publicaria os marcos de pausa e o DNA completo. O cenário conserva a regra de continuidade, porém reproduz apenas parcialmente o insumo do produtor. `app/ponto/tests/test_teto_vira_aviso.py:500-505,695-700,729-741`, `app/escala/models.py:243-259,335-353,928-930`, `app/ponto/management/commands/gerar_celulas.py:73-112`. |

**Veredito:** os dois contraexemplos originais de x_5 foram tratados. A volta continua bloqueada pelos dois caminhos demonstrados acima, ambos alcançáveis por produtores do sistema. `app/ponto/turnos.py:1305-1307,1468-1478,1568-1577`.

Verificação exclusivamente estática. Execução Django, identidade Git da cópia e incidência dos novos contraexemplos em produção **[nao verificado]**.

## 19/12 10:33 · sessao 4d1a52c42c82 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code certificar RED-CERTO, mutantes, inteira e DIFF sombra | onde: app/ponto/tests/test_intervalo_regressoes_f15.py:20

A construção está entregue. A pendência é a certificação da execução. Os 11 arquivos alterados passaram pela análise sintática AST. RED, mutantes, suíte Django e DIFF sombra permanecem [nao verificado]. [nao verificado]

## 1. Diff por decisão

| Decisão | Alteração |
|---|---|
| D1 — B1 | Publicação integral da HE e dos splits das parcelas creditadas valoradas pela dobra, no portador. `app/ponto/motor_calculo_v2.py:2184`, `:3110` |
| D2 — B2 | Desconto da duração no previsto, no declarado e na grade, pela mesma resposta do juiz. `app/ponto/juiz_batida.py:298`, `app/escala/utils.py:1789`, `:2393`, `:2493` |
| D2 — Comercial | Limite diário consome o intervalo descontado pela autoridade do previsto. `app/ponto/motor_calculo_v2.py:3855` |
| D3 — B3 | O oráculo recebe o split final publicado pela dobra determinada. `app/ponto/calculador/alimentacao.py:742` |
| D4 — MARCA | Juiz declara as duas faltas sem hora nominal, mediante testemunha das batidas apuráveis. Cartório lavra e emite pela fábrica existente. `app/ponto/juiz_batida.py:267`, `:276`, `:798`, `app/ponto/services/cartorio.py:1710`, `app/chamados/services/disputa_emissao.py:980` |
| D5 — F7c | Conservada a classe `EFEITO_RESERVADO_FATIA_1`. `app/ponto/juiz_batida.py:355` |
| D6 | Mantida a autoridade de `periodos_do_dia`, com indenização zero na duração sem batida. `app/ponto/juiz_batida.py:255`, `:310`, `:1175` |

Na reapuração da dobra, incluí também a base creditada que ficou vazia, para que a publicação receba seu valor final zerado. `app/ponto/motor_calculo_v2.py:2043`.

**Achado adicional no censo da MARCA.** Migrei dois arquivos de produção além dos enumerados no brief, ambos dentro de `app/`:

- `app/chamados/juizes.py:570`, `:1027`, `:2093`. A premissa, a luz da pergunta e a validação passam a reconhecer a falta escalar lavrada.
- `app/ponto/services/lastro.py:202`. A cobrança recebe o lastro da pausa sem hora nominal.

Essas alterações atendem à reemissão e evitam que a validação atribua à pausa o horário da ponta externa do turno.

## 2. REDs escritos primeiro

Gabaritos inscritos nos testes, com execução [nao verificado]. [nao verificado]

| Caso | P | T | I | HE50 | HE100 feriado | HE100 noturna |
|---|---:|---:|---:|---:|---:|---:|
| B1 | — | 390 | 45 | 0 | 345 | 90 |
| B2 — E07/S17 | 480 | 540 | 0 | 60 | 0 | 0 |
| B2 — E07/S16 | 480 | 480 | 0 | 0 | 0 | 0 |
| B2 — E07/S11 | 480 | 240 | 0 | 0 | 0 | 0 |
| Cadastro de quatro horas | 240 | 240 | 0 | 0 | 0 | 0 |
| B3 | 480 | 482 | 2 | 0 | 480 | 362 |

- B1, incluindo publicação na lavra e no oráculo. `app/ponto/tests/test_intervalo_regressoes_f15.py:20`.
- B2, nas duas famílias e nas duas flags, com consulta real ao produtor do previsto. `app/ponto/tests/test_intervalo_regressoes_f15.py:57`.
- B3, motor e oráculo, nas duas flags. `app/ponto/tests/test_intervalo_regressoes_f15.py:85`.
- MARCA, duas rodadas de emissão, repasse repetido, identidade das perguntas, contadores, lastro, ausência de hora nominal e controles de uma ponta, quatro horas e pausa batida. `app/ponto/tests/test_intervalo_pergunta_duracao_f15.py:60`.

Apliquei a declaração de falta escalar às duas flags, conforme a formulação de D4. `app/ponto/juiz_batida.py:310`, `:409`.

## 3. Testes existentes com valores a rever [nao verificado]

Todos os testes abaixo estão fora da lista ARQUIVOS e foram somente examinados. [nao verificado]

| Arquivo e linha | Valor anterior → devido pela fonte corrigida |
|---|---|
| `app/ponto/tests/test_o280_bateria_da_lei.py:1384`, `:1757` | B6, previsto 360 → 300 = 360 − 60 |
| `app/ponto/tests/test_o280_bateria_da_lei.py:5125` | N12S, previsto 720 → 660 = 720 − 60 |
| `app/ponto/tests/test_o280_bateria_da_lei.py:5674` | D12F e N12S, 720 → 660. COM7 conserva 525 = 600 − 75 |
| `app/ponto/tests/test_o280_bateria_da_lei.py:6087` | G5 injeta previsto bruto 720. Com previsto 660 e T240, teto da pontualidade = 420 |
| `app/ponto/tests/test_bateria_lavratura.py:641`, `:818` | Previsto 540 → 480 = 540 − 60 |
| `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` | Declarado 0 → 60, quando a duração do cadastro responde pelo dia. Cadastro 07–15, previsto 480 − 60 = 420 |
| `app/ponto/tests/test_intervalo_he_parcela_f13.py:108` | Controle feriado com gozo integral. HE100 pago 600 + crédito 10 = 610; portador recebe HE100 de 10 |

O I26-A6/A7 também fixa a premissa de previsto bruto720. Quando o juiz desconta a duração, as contas passam a T670/T671 contra P660, preservando as fronteiras HE0/HE11. `app/ponto/tests/test_o280_bateria_da_lei.py:5737`.

Os casos de `app/ponto/tests/test_ramo2b_c2_base_da_he.py:255`, `:270` merecem conferência na inteira. A fixture congela DNA v1 sem modo de intervalo em `:151`, situação em que a resposta escalar permanece indeterminada. Resultados da inteira [nao verificado].

## 4. Quem mais lê o previsto da duração

Para um cadastro de 540 minutos com duração60, o previsto passa a 480 e o declarado a 60, pela fonte única. `app/escala/utils.py:2361`, `:2400`.

| Leitor do censo | Efeito pela leitura do código |
|---|---|
| `_previsto_do_dia` | P540 → P480 no insumo do motor. `app/ponto/motor_calculo_v2.py:1395` |
| `_intervalo_descontado_no_dia` | Declarado 0 → 60. O limite devolve até esse desconto quando há déficit. `app/ponto/motor_calculo_v2.py:1499`, `:2058` |
| `_reapurar_he_das_parcelas` | Continua lendo o previsto da primeira valoração e publica a dobra creditada. `app/ponto/motor_calculo_v2.py:2184`, `:3110` |
| `rubricas_por_dia` | Previsto e declarado corrigem o limite; split final da dobra acompanha o motor. `app/ponto/calculador/alimentacao.py:689`, `:742` |
| `Regua` | Recebe o novo par previsto/declarado para HE e pontualidade. `app/ponto/calculador/periodo.py:522` |
| Espelho | Alimenta os dois memos do motor com os valores corrigidos. `app/ponto/services/espelho.py:1214`, `:1217` |
| Ausência | Falta aprovada sem minutos informados deriva menos 60 por dia alcançado. `app/ponto/models.py:896` |
| Porta do export | A aferição do limite da HE recebe P e declarado casados. `app/folha/porta_export.py:589` |
| Export | A existência de previsto continua consultada por dia. P540 e P480 satisfazem igualmente esse predicado. `app/folha/export.py:1065` |
| Folgas | A projeção da edição passa a calcular a jornada líquida da célula candidata. `app/escala/folgas.py:744` |
| Régua de defesa | O limiar de realizado longo recebe previsto menor em 60 minutos. `app/escala/regua_defesa.py:357` |
| Leitor da célula | Sem previsto lavrado na ata, consulta o valor líquido corrigido. `app/escala/services/leitor_celula.py:533` |
| Previsto cego | Continua testando previsto positivo. P540 e P480 produzem a mesma resposta. `app/escala/services/previsto_cego.py:111` |
| Cartório | Consome a grade líquida e os marcos escalares faltantes declarados pelo juiz. `app/escala/utils.py:1789`, `app/ponto/services/cartorio.py:2347` |

O alcance financeiro e operacional das mudanças nesses leitores está [nao verificado].

## 5. Mutantes

Todos os mutantes abaixo estão descritos para o Code. Execução [nao verificado].

**M1 — Perda da HE creditada.** B1 deve perder os 90 minutos creditados. `app/ponto/motor_calculo_v2.py:3110`.

```diff
-                            if dobra_reapurada:
+                            if False:
```

**M2 — Previsto bruto.** B2 deve receber P540 em vez de P480. `app/escala/utils.py:2493`.

```diff
-        span -= duracao_descontada_do_dia(esc.tipo_escala, data, span, celula=celulas.get((colab.pk, data)))
+        span -= 0
```

**M3 — Declarado descasado do previsto.** B2 deve receber P480/declarado0. `app/escala/utils.py:2393`.

```diff
-        return duracao_descontada_do_dia(esc.tipo_escala, data, span, celula=celulas.get((colab.pk, data)))
+        return 0
```

**M4 — Split reconstruído pelo oráculo.** B3 deve voltar à reconstrução da f14. `app/ponto/calculador/alimentacao.py:742`.

```diff
-        elif decisao is not None and _dobra_normal.get(k, 0) > 0 and k not in _rubricas_ft:
+        elif False:
```

**M5 — Pergunta omitida.** A duração descontável perde seus marcos faltantes. `app/ponto/juiz_batida.py:268`.

```diff
-    if not desconto:
+    if True:
```

**M6 — Pergunta duplicada.** A fábrica volta a solicitar o mesmo nascimento à porta. O RED verifica também o número de chamadas à porta, cuja identidade permanece protegida por `PerguntaDisputa.abrir`. `app/chamados/services/disputa_emissao.py:934`, `app/ponto/tests/test_intervalo_pergunta_duracao_f15.py:60`.

```diff
-    if _ja_perguntou(disputa, motivo, data_evento):
+    if False:
```

**M7 — Horário inventado.** O RED deve acusar hora nominal no marco escalar. `app/ponto/juiz_batida.py:271`.

```diff
-        dict(marco='intervalo_duracao', tipo='S', motivo='intervalo_saida', hora=None),
+        dict(marco='intervalo_duracao', tipo='S', motivo='intervalo_saida', hora='12:00'),
```

**Mutantes complementares da seção 4 do contrato**

Tolerância indevida na intra. B3 deve perder seu déficit exato de dois minutos. `app/ponto/juiz_batida.py:359`.

```diff
-        deficit = max(0.0, pausa['devido'] - desconto_base)
+        deficit = max(0.0, pausa['devido'] - desconto_base) if pausa['devido'] - desconto_base > 10 else 0.0
```

Flag sem trilha impede indevidamente o desconto. `app/ponto/juiz_batida.py:312`.

```diff
-    if bruto <= 240:
+    if bruto <= 240 or pausa['flag_indenizavel']:
```

Contador duplicado. `app/ponto/services/cartorio.py:2179`.

```diff
-                    out['emitiria_furo_parcial'] = out.get('emitiria_furo_parcial', 0) + 1
+                    out['emitiria_furo_parcial'] = out.get('emitiria_furo_parcial', 0) + 2
```

## 6. Medida e pendências

| Competência | Exposição B2 ao previsto bruto | B3 medido |
|---|---:|---:|
| 10 | 141 colabs, 1.670 dias, 100.200 min | 0 |
| 11 | 149 colabs, 1.751 dias, 105.060 min | 7 colabs, 9 dias, 15,282 min |
| 12 | 144 colabs, 1.516 dias, 90.960 min | 1 colab, 1 dia, 0,135 min |

Fonte: `x_3_alcance.txt:4-27`, anexo fornecido. A medida após a cura permanece [nao verificado].

F7c segue reservada pelo recorte D5. `app/ponto/juiz_batida.py:355`.

**LEI-AKITA:** origem em `app/ponto/juiz_batida.py:1175` e `app/escala/utils.py:2400`. Testemunha na decisão do intervalo. RED financeiro em `app/ponto/tests/test_intervalo_regressoes_f15.py:20`. Juízes novos = 0.

**Perguntas de lei: 0.**

Certificação Code, DIFF sombra 10–12, lista DP, inteira e aprovação Opus permanecem [nao verificado]. Nenhuma execução Django, commit, deploy ou consulta à produção foi realizada. A análise dos diretórios de trabalho encontrou zero arquivos de bytecode. [nao verificado]

## 19/12 10:32 · sessao 8381cac6da48 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: certificar suite integral e medir encerramento dos envelopes | onde: app/ponto/services/justificativa.py:214

A cópia contém a guarda da c15, a correção do subteste da c18 e os testes da c19. A identidade Git da cópia e da main indicada está [nao verificado], pois o diretório não contém o repositório Git. A comparação com a main utiliza os trechos anteriores à alteração fornecidos em x_1. [nao verificado]

## 1. Matriz de comportamento

O catálogo contém sete estados. As equivalências abaixo abrangem todos eles.

| Estado da origem | Grupo |
|---|---|
| `aberto` | V |
| `em_analise` | V |
| `registrado` | V |
| `resolvido` | T |
| `fechado` | T |
| `cancelado` | T |
| `superado` | T |
| Origem nula | N |

Fonte: `app/chamados/catalogo/motor.py:19-32`.

Na matriz, cada resultado representa **main → c15**, considerando uma J pendente, entrada válida quando selecionada e ponteiro disponível.

| Origem | Cobrança do dia | App | Web por dia | Web por entrada |
|---|---|---|---|---|
| V | Mesma | Aceita → aceita | Aceita → aceita | Aceita → aceita |
| V | Outra viva | Aceita → recusa | Recusa → recusa | Aceita → recusa |
| V | Nenhuma | Envelope → envelope ou recusa¹ | Recusa → envelope ou recusa¹ | Aceita sem envelope → envelope ou recusa¹ |
| V | Várias, origem eleita pelo C8 | Recusa → aceita | Recusa² → aceita | Aceita → aceita |
| V | Várias, origem diferente da eleita | Recusa → recusa | Recusa² → recusa | Aceita → recusa |
| T | Mesma viva | Impossível | Impossível | Impossível |
| T | Outra viva | Aceita → aceita | Recusa → aceita | Aceita → aceita |
| T | Nenhuma | Envelope → envelope | Recusa → envelope | Aceita sem envelope → envelope |
| T | Várias | Recusa → eleição C8 | Recusa → eleição C8 | Aceita → eleição C8 |
| N | Mesma | Impossível | Impossível | Impossível |
| N | Outra viva | Aceita → aceita | Aceita → aceita | Aceita → aceita |
| N | Nenhuma | Envelope → envelope | Recusa → envelope | Aceita sem envelope → envelope |
| N | Várias | Recusa → eleição C8 | Recusa² → eleição C8 | Aceita → eleição C8 |

Fundamentação da main, conforme x_1: `app/ponto/services/justificativa.py:16-34`, `app/api/views.py:1947-1997`, `app/ponto/views.py:1657-1730`. Na cópia: `app/ponto/services/justificativa.py:16-44,88-183`.

¹ Uma origem viva pode ser o próprio envelope do dia. Nesse caso, o reuso passa pela guarda. Se a origem viva for diferente do envelope encontrado, a c15 recusa e desfaz o nascimento. `app/ponto/services/justificativa.py:106-141`.

² A main web por dia contava somente cobranças com célula vinculada. Com várias cobranças, mas apenas uma com célula, podia aceitar. A main web por entrada escolhia por PK crescente. A c15 delega ao C8, que ordena por nascimento decrescente e PK decrescente, exigindo dia forte. Sem eleição, recusa ambiguidade. `app/chamados/juizes.py:2467-2484`, `app/ponto/services/justificativa.py:29-41`; main conforme x_1, `app/ponto/services/justificativa.py:16-34`.

As recusas por entrada divergente, decisão concorrente e ponteiro ocupado continuam aplicáveis. Particularmente, o app da main podia devolver sucesso mesmo quando o apontamento falhava. A c15 desfaz a gravação. `app/ponto/services/justificativa.py:131-150,177-183`; main conforme x_1, `app/api/views.py:1982-1997`.

### FILA 1 — origem viva divergente

Resta um envio aceito pela main e recusado pela c15.

Contraexemplo concreto:

- O colaborador envia uma J quando ainda não existe cobrança e recebe um envelope vivo.
- Depois, o alertador do turno abre `turno_aberto`. Seu `get_or_create` encontra a J existente e conserva a origem anterior.
- No reenvio, a cobrança eleita é diferente do envelope vivo. A main app atualiza a J. A c15 exige a recusa prevista em D1.

O produtor está no caminho operacional de `processar_alertas_turno`, agendado a cada cinco minutos. `app/ponto/management/commands/processar_alertas_turno.py:304-347,392-414`, `app/config/crons.py:397`, `app/ponto/services/justificativa.py:137-141`.

A incidência desse encadeamento em produção permanece [nao verificado]. A sonda fornecida registra 274 origens vivas coincidentes e nenhuma divergente. Classifico em fila porque a recusa é expressamente contratada em D1. Falta medir envelope vivo seguido pelo nascimento de cobrança do mesmo dia. `x_5_medida_por_origem.txt:4-13`, `x_4_contrato_c15.md`, `app/ponto/services/justificativa.py:137-141`.

A antiga fila 5 de x_3, referente à **origem encerrada**, está curada. Os 192 casos motivadores deixam de sofrer aquela recusa específica, sendo 13 com outra cobrança viva e 179 sem cobrança viva. `x_5_medida_por_origem.txt:5-8`, `app/ponto/services/justificativa.py:137-141`.

## 2. Trava e atualidade da origem

**Conforme, para origem pertencente ao colaborador da J.**

- A transação adquire C, disputas abertas e chamados vivos antes da seleção da cobrança. `app/ponto/services/justificativa.py:70-88`, `app/chamados/models.py:3300-3336`.
- A pendente é relida com `select_for_update`. A existência da origem viva é consultada diretamente no banco depois dessa releitura. `app/ponto/services/justificativa.py:127-141`.
- O escritor de estado do chamado adquire a mesma trava do colaborador antes do `save`. Se outro ato encerrar a origem primeiro, o envio lê o estado encerrado. Se o envio adquirir C primeiro, o encerramento concorrente espera sua conclusão. `app/chamados/models.py:325-337`.
- A consulta acrescentada pela c15 é um `exists()`, sem aquisição de nova trava de linha. A ordem de aquisição da c14 permanece. `app/ponto/services/justificativa.py:138-139`.

A existência de origem pertencente a outro colaborador está [nao verificado]. Falta medir a identidade dos donos nos vínculos históricos. A FK admite referência a um chamado por PK. `app/ponto/models.py:178-182`.

## 3. Decisões posteriores sobre a J

| Ato | Resultado |
|---|---|
| Aprovação | O fechamento direto procura a origem histórica e retorna `False` se encerrada. `app/ponto/services/justificativa.py:203-217,393`. |
| Aprovação com saída | A batida produzida pode regularizar a premissa e acordar os fechadores existentes. `app/ponto/services/justificativa.py:365-380`. |
| Aprovação sem saída | O signal acorda o cartório. A justificativa aprovada pode dispensar os marcos. `app/ponto/signals.py:197-204`, `app/ponto/services/cartorio.py:874-886`. |
| Rejeição pelo DP | Grava a decisão e, na porta individual, cria o chamado informativo B5. `app/ponto/services/justificativa.py:492-509,610-638`. |
| Cobrança retratada pelo sistema | A rejeição alcança a J pelo ponteiro, mesmo com origem diferente e encerrada. `app/ponto/services/justificativa.py:454-468,558-573`. |
| Vencimento do SLA | O comando alerta o DP. Os estados da J são pendente, aprovada e rejeitada. `app/ponto/management/commands/alertar_justificativas_sla.py:19-39`, `app/ponto/models.py:135-139`. |

A aprovação também torna verdadeira a consulta `premissa_regularizada` da cobrança que aponta para a J. O fechamento continua sujeito aos demais gates. `app/chamados/models.py:1367-1368,810-870`.

A rejeição pelo ponteiro possui selo específico, `test_R5_ponteiro_com_origem_ALHEIA_rejeita_pelo_ponteiro`. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:157-167`.

**Contraexemplo de permanência:** uma cobrança `turno_aberto` sem célula, com turno ainda aberto, cuja J de tipo `outro` é aprovada sem saída. O fechamento direto retorna pela origem encerrada, o cartório retorna pela falta de célula e o reconciliador continua encontrando o turno aberto. `app/ponto/services/justificativa.py:214-217,327,393`, `app/ponto/services/cartorio.py:2420-2422`, `app/chamados/reconciliador.py:282-292`.

Essa limitação já alcançava a main app quando ela apontava a J de origem encerrada para outra cobrança. A frequência efetiva de permanência após aprovação está [nao verificado].

## 4. Envelope sem cobrança

A c15 abre ou recupera o envelope vivo pela chave do colaborador, módulo, categoria e dia. A aquisição de C serializa consultas e nascimentos concorrentes. `app/ponto/services/justificativa.py:106-121`, `app/chamados/models.py:996-1024`.

O R13 verifica segundo envio pela mesma porta, conservando J, envelope e origem. R3 e R6 verificam reuso entre app e web pelo escritor compartilhado. `app/ponto/tests/test_envio_justificativa_unico.py:434-474,259-268,307-316`.

### FILA 2 — encerramento do atendimento que recebe a J

Contraexemplo concreto: origem `fechado`, nenhuma cobrança viva, envio pela web com entrada. Nasce envelope ligado à J. O DP aprova a J e o fechamento direto retorna pela origem histórica encerrada. O envelope fica fora do universo automático de furos e do catálogo de premissas do reconciliador. `app/ponto/services/justificativa.py:106-121,160-180,214-217`, `app/chamados/catalogo/furo_modulos.py:15-16`, `app/chamados/catalogo/premissa.py:46-75,116-128`.

O gestor pode encerrá-lo pela mudança de estado do atendimento, após a decisão da J. `app/chamados/models.py:167-174`, `app/chamados/services/acoes_chamado.py:322-330`.

A main app já apresentava essa limitação. A main web por entrada aceitava a resposta sem criar envelope, enquanto a c15 passa a criá-lo por determinação de D2. O saldo operacional merece fila. Falta medir quantos envelopes de J decidida permanecem vivos e por quanto tempo. `x_1_c14_contra_main.patch`, `app/ponto/services/justificativa.py:106-121,214-217`.

## 5. Pendente automática e texto lido pelo DP

O produtor automático é `processar_alertas_turno`. Ele cria a J com tipo `esqueci_saida`, descrição automática, entrada e origem. `app/ponto/management/commands/processar_alertas_turno.py:392-414`.

A resposta da c15 modifica tipo, descrição, atualização e os campos de entrada e saída quando apresentados. Conserva o PK, a origem existente e os demais campos da J. `app/ponto/services/justificativa.py:151-165`.

O texto anterior da J é substituído, inclusive se o DP já o leu. O painel apresenta diretamente `j.descricao`. A main app e a main web já faziam essa substituição. `app/templates/ponto/partials/painel_justificativa.html:33-37`; main conforme x_1, `app/api/views.py:1982-1988`, `app/ponto/views.py:1699-1709`.

A conservação de uma versão histórica de cada texto lido pelo DP está [nao verificado]. A medida faltante é a trilha de alterações de descrição.

Disponibilidade efetiva da resposta pela tela:

- Web oferece entradas dentro de 48 horas e dias com cobrança viva. `app/ponto/views.py:1599-1613`.
- App GET oferece turnos abertos nos últimos 30 dias. `app/api/views.py:1946-1967`.
- Das 179 pendentes sem cobrança viva do dado fornecido, 114 estão sem turno aberto, 63 com turno aberto fora das 48 horas e duas com turno oferecido pela tela. `x_6_medida_por_turno.txt:7-9`.

A proporção efetivamente respondida pelo cliente nativo está [nao verificado].

## 6. Testes e mutantes [nao verificado]

Os testes R13 mordem a regra. São quatro estados terminais × três portas × dois cenários, totalizando 24 subtestes. A verificação exige a mesma J, texto novo, origem integralmente preservada, ponteiro da cobrança e conjunto esperado dos chamados. `app/ponto/tests/test_envio_justificativa_unico.py:369-474`.

| Mutante | Asserção atingida | Placar fornecido |
|---|---|---|
| M1 — restaurar recusa incondicional | Sucesso dos R13, linha 370 | 25 falhas |
| M2 — permitir origem viva divergente | Recusa e estado intacto no R8/E4, linhas 344-347 | 3 falhas |
| M3 — substituir origem | Conservação do PK, linha 376 | 25 falhas |
| M4 — suprimir ponteiro | Igualdade do ponteiro, linha 377 | 60 falhas, 1 erro |

Fonte das asserções: `app/ponto/tests/test_envio_justificativa_unico.py:334-384`. Placares: `x_8_placares.txt:2-5`.

O R8/E4 conserva o corpo fornecido em x_1, incluindo as três portas e a igualdade integral do estado. `app/ponto/tests/test_envio_justificativa_unico.py:334-348`.

**Asserção antiga alterada:** sim. Na c18, `origem_elegivel=False` passou de recusa para sucesso, com conservação da origem, ponteiro novo e identidade de todos os registros. É a correção expressamente autorizada em x_12 e corresponde à regra c15. `app/ponto/tests/test_justificativa_sem_pk_c15.py:94-122`.

O controle fornecido registra 39 testes verdes. O RED registra 25 falhas nos R13 e no subteste corrigido. M5–M8 também apresentam falhas nos testes pertinentes. O vínculo criptográfico desses placares com a cópia e a execução da suíte integral estão [nao verificado]. `x_8_placares.txt:1-10`. [nao verificado]

## 7. Classes

| Classe | Verificação |
|---|---|
| Segundo juiz vivo/encerrado | A guarda lê `VIVOS` do catálogo. `app/ponto/services/justificativa.py:137-139`. |
| Segundo escritor de envio | App e web delegam ao mesmo serviço. `app/api/views.py:1938`, `app/ponto/views.py:1639`. |
| Derivação paralela | Seleção usa `dia_do_fato`, eleição usa C8. `app/ponto/services/justificativa.py:16-44`. |
| Órfão | O envelope recebe ponteiro para J. Seu ciclo posterior está na fila 2. `app/ponto/services/justificativa.py:177-180`. |
| Comentário falso | O comentário novo sobre serialização corresponde à ordem dos escritores examinados, para origem do mesmo colaborador. `app/ponto/services/justificativa.py:137`, `app/chamados/models.py:325`. |
| Tetos | Os valores presentes continuam **224 e 32**. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`. |

Medição executada dos tetos [nao verificado].

Nenhuma mudança de classe das demais filas de x_3 e x_7 demonstrada [nao verificado quanto à comparação integral das árvores].

## 8. CASO-DE-ORIGEM — portão de pouso [nao verificado]

**Cumprido pela leitura da c19 e pelo controle fornecido.**

Todos os cenários abaixo usam o helper que exige uma única cobrança viva antes do envio, nenhuma J prévia, texto persistido, vínculo recíproco, cobrança viva e igualdade dos conjuntos de IDs de chamados depois do envio. `app/ponto/tests/test_envio_justificativa_unico.py:90-109,529-546`.

| Porta | Prova pelo estado gravado |
|---|---|
| App | `test_caso_de_origem_tres_portas_sem_justificativa_previa`, linha 551. |
| Web por dia | Mesmo teste, linha 551, com `dia:` produzido na linha 361. | [nao verificado]
| Web por entrada | Mesmo teste, linhas 554-566, com cobrança emitida pelo cartório. | [nao verificado]
| Ícone Justificar antigo | `test_caso_de_origem_percurso_dos_dois_icones`, linhas 571-612. |
| Ícone Justificar v2 | Mesmo teste, segundo template, linhas 571-612. | [nao verificado]

Arquivo dos testes: `app/ponto/tests/test_envio_justificativa_unico.py`.

Os dois ícones são renderizados, o endereço efetivo é seguido por GET, a opção de cobrança é extraída do formulário entregue e o POST termina na mesma conferência de banco. `app/ponto/tests/test_envio_justificativa_unico.py:568-612`.

Nenhuma das cinco portas ficou sem asserção de persistência. Os placares M4, M5, M6, M7 e M8 registram falhas nos testes novos pertinentes. `x_8_placares.txt:5-9`. [nao verificado]

Entradas fora da obra, apenas nomeadas:

- Meu Atendimento, `app/templates/chamados/meu_atendimento.html:48,122,139`.
- Abertura livre e fallback do formulário, `app/chamados/views.py:146-219`, `app/templates/ponto/justificativa_form.html:21`.
- Bater Ponto legado, `app/templates/ponto/bater_ponto.html:167,197`.
- Regularização de retorno, `app/api/urls.py:106`, `app/ponto/views.py:3329`.
- Entradas de gestão, `app/templates/chamados/painel_gestao.html:17`, `app/templates/ponto/partials/painel_justificativa.html:104`.

A equivalência da linha de base com a sonda original de 11/11 e a redução semanal após pouso permanecem [nao verificado]. Falta a mesma consulta, com os mesmos predicados e recortes temporais. [nao verificado]

**Conclusão:** nenhum bloqueio novo demonstrado no contrato da c15 ou no CASO-DE-ORIGEM da c19. As duas filas dizem respeito à divergência viva residual e ao ciclo posterior dos atendimentos ligados à J. `app/ponto/services/justificativa.py:137-141,186-218`. A certificação integral da suíte permanece [nao verificado].

## 19/12 10:27 · sessao dd710313c5ab · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | perguntas de lei: 0 | proximo: fechar brief dos sitios 7, 15 e 16 para construcao apos o comboio | onde: app/ponto/janelas.py:87-104, app/ponto/services/fechamento.py:2254-2268

## 1. Resultado do desenho

Os três sítios comportam reclassificação de **J para P**, condicionada à eliminação da possibilidade de usar a data civil como resposta substituta do dia da jornada. A conversão civil permanece necessária para perguntas específicas de guarda, revisão e normalização de datas administrativas. (`app/ponto/tests/test_contract_no_batida_date.py:258,344-345`, `app/ponto/services/fechamento.py:2355-2368`)

| Pergunta | Resposta que deve prevalecer |
|---|---|
| A qual dia pertence a batida? | T1, por `dia_do_turno_da_batida`. (`app/ponto/turnos.py:3070-3096`) |
| Posso escrever o ajuste? | F6, considerando a competência do turno e a do instante físico. (`app/ponto/janelas.py:87-104`) |
| Quais competências um evento ordinário de batida afetou? | Dias julgados pelo evento, incluindo mudanças de outros turnos. (`app/ponto/turnos.py:3246-3292`) |
| Quais competências a revisão C13 deve proteger? | União dos dias julgados e do dia físico, submetida à guarda existente. (`app/ponto/services/fechamento.py:2355-2368`) |
| Quais competências uma ausência toca? | Intervalo administrativo declarado, pela autoridade das janelas. (`app/ponto/services/dia_pago.py:748-764`) |

A marca sem reclamante pode receber o dia civil **por decisão expressa do próprio T1**. Ausência de resposta do juiz continua sendo desconhecimento. (`app/ponto/turnos.py:3027-3034,3070-3096,3105-3114`)

O desenho independe de alterações em `ResultadoMes.dia_da_jornada`, pois estas três portas trabalham com fatos de escrita ou eventos anteriores à apuração mensal. (`app/ponto/registro_batida.py:202-230,267-277`, `app/ponto/services/fechamento.py:2219-2226`)

## 2. Sítio 7 — `app/ponto/janelas.py:96`

### 2.1. Pergunta e autoridade atual

`competencia_fechada` responde se uma escrita administrativa pode ocorrer. Consulta o `FechamentoMensal` do colaborador, pelo corte da empresa, e recusa os estados aprovado e exportado. Quando recebe `data_turno`, consulta também a competência daquele dia. (`app/ponto/janelas.py:87-104`)

A parte civil é legítima porque protege a competência em que a marca existe fisicamente. A brecha está em permitir que `data_turno=None` reduza a guarda de uma batida administrativa à competência civil. (`app/ponto/janelas.py:96-99`)

F6, K4 e K6 conservam suas respectivas perguntas. O registro dos juízes já distingue a permissão de escrever um ajuste da permissão de recalcular ou exportar. (`app/core/juizes.py:76-86`, `app/chamados/services/materializacao.py:913-931`)

### 2.2. Chamadores

**Quatro chamadores produtivos diretos encontrados.**

| Chamador | O que possui |
|---|---|
| `app/ponto/registro_batida.py:208` | Colaborador, instante, tipo, dia do turno opcional. |
| `app/ponto/services/flip_batida.py:38-45` | Colaborador, PK da batida sob trava e dia respondido pelo T1. |
| `app/chamados/services/materializacao.py:925-931` | Colaborador, pergunta, instante e dia declarado da pergunta. |
| `app/escala/management/commands/lavrar_foto_folgas.py:90-98` | Colaborador e datas administrativas das pontas do mês. |

A testemunha de materialização chega ainda por `materializacao.py:1017,1041,1679`. A chamada de `:2125` usa somente a guarda de entrega. (`app/chamados/services/materializacao.py:913-931,1017,1041,1679,2125`)

**Portas administrativas que chegam ao escritor sem transportar necessariamente um dia julgado.**

| Porta | Insumos disponíveis |
|---|---|
| Aprovação de exceção | Colaborador, instante, tipo e sequência. A sequência responde outra pergunta e devolve inteiro. (`app/chamados/services/acoes_chamado.py:35-51`, `app/ponto/turnos.py:2454-2465`) |
| Primeira entrada por disputa | Pergunta, colaborador, instante declarado e âncora do plantio. (`app/chamados/services/materializacao.py:623-674,1794-1821`) |
| Aprovação de justificativa | Justificativa, `j.data_turno`, colaborador e saída informada. (`app/ponto/services/justificativa.py:206-223`) |
| Materialização posterior de saída | Os mesmos insumos e a batida de entrada vinculada. (`app/ponto/services/justificativa.py:538-554`) |
| Aprovação em lote | Justificativa, data do turno e timestamp informado. (`app/ponto/views.py:1883-1903`) |
| Veredito da célula | Colaborador, data da célula, novas marcas. Fornece `data_turno` condicionalmente. (`app/ponto/services/veredito_celula.py:480-497`) |

A materialização de resposta de hora já transporta `_dia_de_turno_da_pergunta(p)`. Esse leitor devolve o dia do turno declarado na pergunta e devolve `None` para conversa. (`app/chamados/services/materializacao.py:1683-1693`, `app/chamados/juizes.py:346-350`)

As portas de chão e as que chegam com `autoridade_humana=False` sem `fato_de_chao=False` seguem o contrato vigente de `registrar_batida`. Estão nesse caminho regularização externa, API e triagem. Alterar a política dessas portas ampliaria esta fatia. (`app/ponto/registro_batida.py:202-210`, `app/chamados/services/regularizacao_ext.py:61-72`, `app/api/views.py:660-662`, `app/api/views_core.py:648-650`, `app/ponto/services/triagem_batida.py:715-717`)

### 2.3. Desenho para o brief

Assinatura proposta de F6, com dois modos explícitos.

`competencia_fechada(colaborador, timestamp=None, *, data_turno=None, dia_administrativo=None)`

- **Marca:** instante físico e dia julgado são necessários. F6 conserva a projeção civil de `timestamp` e verifica a união das competências.
- **Fato administrativo:** recebe diretamente `dia_administrativo`.
- **Marca sem dia julgado:** impedimento explícito por ausência de resposta. Nenhuma autorização de escrita decorre do calendário.

Fundamento dos três contratos em `app/ponto/janelas.py:87-104`, `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39` e `app/escala/management/commands/lavrar_foto_folgas.py:85-98`.

**Quem fornece o dia.**

- `registrar_batida` aproveita o dia autoritativo disponível. Para ajuste que chega sem ele, consulta T1 por `tentativa=(timestamp, tipo)`, uma vez, depois do dedup e antes da F6. O T1 aceita tentativa sem PK. (`app/ponto/registro_batida.py:185-210`, `app/ponto/turnos.py:3070-3096`)
- Flip conserva o dia que já consultou sob trava. (`app/ponto/services/flip_batida.py:20-45`)
- Materialização conserva a leitura do dia da pergunta. Quando a origem é célula, existe `dia_do_turno_da_celula`. Declaração de formulário permanece âncora a validar pelo plantio. (`app/chamados/juizes.py:346-350`, `app/ponto/turnos.py:3099-3103`, `app/chamados/services/materializacao.py:623-674`)
- Folgas entregam as datas administrativas que já possuem. (`app/escala/management/commands/lavrar_foto_folgas.py:90-98`)

A testemunha e o escritor devem usar a mesma resposta para o mesmo slot. A testemunha mantém a precedência K6/F6, sem carregar novamente o histórico do turno. (`app/chamados/services/materializacao.py:913-931,1677-1693`)

**Achado adicional de encanamento.** A aprovação de exceção usa `_batida` no tratamento de conflito sem verificar previamente se a porta devolveu `None`. O brief deve incluir o tratamento da recusa antes de anotar, anexar foto ou aprovar a ocorrência. (`app/chamados/services/acoes_chamado.py:44-68`)

**L-111.** Morre `_meio_dia`, que tem como finalidade fabricar um timestamp para a consulta administrativa. Morre também o ramo da F6 que aceita uma marca sem dia julgado mediante a competência civil. A função F6 permanece viva. (`app/escala/management/commands/lavrar_foto_folgas.py:85-98`, `app/ponto/janelas.py:98`, `app/docs/LEIS.md:139`)

### 2.4. Testes existentes [nao verificado]

| Teste | Tratamento | [nao verificado]
|---|---|
| `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39` | **Preservar integralmente a guarda dupla.** |
| `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:28-70` | Manter aprovado recusa, aberto aceita, ausência de mensal aceita e chão entra. Usar julgamento da tentativa ou fornecer sentença autoritativa na fixture. |
| `app/ponto/tests/test_f4e_ordem_batida.py:241-242` | Migrar as consultas diretas sem dia para o contrato administrativo explícito. |
| `app/ponto/tests/test_dia_batida_c1.py:41-54` | Fornecer o dia à fixture de escrita. Preservar a prova de que ausência de oposta dispensa a consulta de geometria da colisão. |
| `app/ponto/tests/test_registrar_batida.py:32-78` | Preservar dedup, colisão e autoridade humana. Adaptar a entrada da guarda. |
| `app/chamados/tests/test_bug_par_projetado.py:684-727,817-822,987-998` | Adaptar as chamadas diretas e dublês de F6. Preservar igualdade entre recusa da porta e testemunha, seletividade por slot e atomicidade do par. |
| `app/chamados/tests/test_dia_batida_c1.py:407-424` | Preservar a testemunha lendo o dia forte. |
| `app/ponto/tests/test_dia_batida_leitores_c10.py:17-47` | Preservar o flip usando o julgamento real. |
| `app/ponto/tests/test_flip_auto.py:29-58` | Preservar a recusa e a trilha do flip. |
| `app/escala/tests/test_foto_folga_continua.py:199-206` | Preservar a guarda da foto administrativa. |
| `app/chamados/tests/test_bug_par_sem_banco.py:152-178` | Preservar a precedência de K6. |

### 2.5. REDs e mutantes

Casos sintéticos propostos, com corte 21 e cadastro de plantão 20/11 19h–21/11 07h. E20/11 19h e tentativa S21/11 02h. O dia do turno é 20/11 e a marca física é de 21/11. Fundamento em `app/docs/LEIS.md:119`, `app/ponto/turnos.py:3070-3096` e no caso selado em `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`.

| Situação | Resposta | Mutante |
|---|---|---|
| Novembro fechado, dezembro aberto | Recusa | Guarda somente civil |
| Novembro aberto, dezembro fechado | Recusa | Guarda somente turno |
| Ambas abertas | F6 permite | Recusar toda virada |
| T1 indisponível ou devolve `None` | Não sei, ajuste recusado | Autorizar pelo civil |
| Marca duplicada já existente | Dedup vigente, sem nova escrita | Subordinar dedup à nova guarda |
| Batida de chão | Registrar o fato | Aplicar F6 ao chão |
| Folga administrativa abrangendo o corte | Consultar as duas competências das datas declaradas | Exigir turno para fato administrativo |

Os controles de dedup, chão e guarda administrativa estão em `app/ponto/registro_batida.py:185-210`, `app/escala/management/commands/lavrar_foto_folgas.py:90-98`. Execução dos novos REDs e mutantes [nao verificado].

### 2.6. Dinheiro

Uma autorização indevida pode criar ou inverter marca, modificar períodos e provocar nova lavra mensal. Uma recusa indevida pode manter o gravado desatualizado. (`app/ponto/registro_batida.py:202-230,267-277`, `app/ponto/services/flip_batida.py:51-60`)

Na sombra, medir por colaborador e PK ou tentativa os conjuntos de competências consultadas, aceitações e recusas antes/depois, seguindo o ato até `FechamentoMensal` e `DiaPago`. O impacto real na frota está [nao verificado].

## 3. Sítio 15 — ramo aware

### 3.1. Pergunta atual

`_so_a_data` recebe um fato possivelmente representado por datetime e o normaliza para data civil localizada. O ramo aware mantém a localização do projeto. (`app/ponto/services/fechamento.py:1947-1959`)

A distinção decisiva está no uso da resposta.

- Evento ordinário de batida já entrega `dias_da_jornada`. O timestamp recebido em `quando` fica fora da seleção quando o conjunto foi fornecido, inclusive quando vazio. (`app/ponto/services/fechamento.py:2254-2265`)
- Revisão C13 acrescenta deliberadamente a data física aos dias do turno. (`app/ponto/services/fechamento.py:2355-2368`)
- Invalidação administrativa trabalha sobre a data ou intervalo do fato. (`app/ponto/services/fechamento.py:1962-1993,2070-2082`)

### 3.2. Censo direto de `_so_a_data`

Este censo também vale para o sítio 16, pois ambos os ramos pertencem à mesma função.

| Chamador | Insumos e pergunta |
|---|---|
| `app/ponto/services/fechamento.py:1984-1985` | Colaborador, início e fim do fato. Quais competências o intervalo toca? |
| `app/ponto/services/fechamento.py:2260` | Colaborador ou PK, dias julgados ou data do outro fato. Qual competência recalcular? |
| `app/ponto/services/fechamento.py:2364` | Colaborador, instante físico, dias julgados e empresas da revisão. Quais competências distintas relavrar? |
| `app/ponto/registro_batida.py:48` | Colaborador/ID, instante e dia da célula. Qual a distância física para coalescer os efeitos? |
| `app/ponto/services/par_relampago_na_lista.py:106` | Colaborador, batida e dia julgado. Os vínculos dos dois dias concordam? |
| `app/ponto/services/par_relampago_na_lista.py:337` | Batida, colaborador, dia julgado e julgamento do evento. Qual a janela física protegida da recomposição? |
| `app/ponto/services/par_relampago_na_lista.py:505` | Batida, empresa do fato, dia do turno e dias afetados. Quais competências entram na reabertura? |

São oito chamadas estáticas, contando separadamente os dois endpoints do intervalo. Chamadas dinâmicas [nao verificado].

### 3.3. Chamadores das portas de competência

| Família | Chamador e fato que possui |
|---|---|
| Salvamento de batida | `app/ponto/registro_batida.py:267-277` — PK, colaborador, dias do salvamento, dias lavrados e eventual dia declarado. |
| Anotação/retratação | `app/ponto/registro_batida.py:387-402` — batida e julgamento do salvamento. |
| Exclusão | `app/ponto/registro_batida.py:435-447` — PK e união de dias julgados antes/depois da exclusão. |
| Restauração C13 | `app/ponto/registro_batida.py:404-420` — batida, colaborador, empresas e dias do fato/salvamento. |
| Ausência | `app/ponto/services/ausencia.py:226-242` — colaborador e intervalos administrativos. |
| Justificativa | `app/ponto/services/justificativa.py:242,573`, `app/ponto/views.py:1883` — colaborador e `j.data_turno`. |
| HE | `app/ponto/portas/he.py:161,250,549` — colaborador e data da decisão. |
| Célula | `app/ponto/portas/celula.py:129-132,1406-1411,1532,1577` — colaborador/PK e datas das células. |
| Folga | `app/escala/folgas.py:745,831`, `app/chamados/services/validacao.py:636` — colaborador e data declarada. |
| Validação de pergunta | `app/chamados/services/validacao.py:820` — colaborador e `perg.data_evento`. |
| Reconciliação | `app/chamados/reconciliador.py:1650` — colaborador e `evento.data`. |
| Lavra de efeito mensal | `app/chamados/services/foto_e4b.py:78`, `app/ponto/services/fechamento.py:2302-2309` — efeito com colaborador e dia. |

Consumidores de comando/script que chegam pela mesma porta:

- `app/chamados/management/commands/backfill_decisoes_pergunta.py:80,150`
- `app/chamados/management/commands/medir_passivo_slot_celula.py:154`
- `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:342`
- `app/ponto/management/commands/marcar_abandono_provisorio.py:98`
- `app/ponto/management/commands/aplicar_col900.py:63`
- `app/scripts/medir_custo_frota_razao.py:46`

Todos esses últimos trabalham com datas declaradas ou já selecionadas nos respectivos fatos. Os dois chamadores produtivos encontrados que transportam diretamente timestamps de batida para `recalcular_por_evento` já transportam o conjunto dos dias julgados. (`app/ponto/registro_batida.py:276,446`)

### 3.4. Desenho para o brief

Assinaturas propostas.

| Porta | Contrato |
|---|---|
| `_data_civil(quando: date \| datetime) -> date` | Nome explícito para a normalização de `_so_a_data`, preservando os ramos civis. |
| `competencias_do_fato(colaborador, de: date, ate: date \| None = None)` | Receber datas do fato e delegar o percurso de janelas existente. |
| `competencia_do_fato(colaborador, dia: date)` | Fato individual com data explícita. |
| `invalidar_fechamento(colaborador, dia: date, *, motivo, ate=None, ...)` | Datas administrativas ou julgadas anteriormente. |
| `recalcular_por_evento(colaborador, dia_do_fato=None, *, dias_da_jornada=None, ...)` | Entrada administrativa por data ou evento de batida por conjunto de dias julgados. |
| `recalcular_na_revisao(colaborador, dia_civil: date, *, empresas_da_revisao, dias_do_fato)` | Dia físico e dias julgados transportados separadamente. |

Base dessas assinaturas em `app/ponto/services/fechamento.py:1947-1993,2034-2082,2219-2299,2346-2368`.

Decisões:

1. `registro_batida` passa o conjunto que já recebeu do juiz do evento. O leitor mensal usa aquele conjunto. Se vazio, nenhuma lavra é inventada. (`app/ponto/registro_batida.py:267-277,435-447`)
2. A exclusão continua conservando os dias julgados antes do delete, inclusive quando o julgamento posterior falha. (`app/ponto/tests/test_juiz_unico_eventos.py:429-452`)
3. C13 conserva o dia físico, o dia julgado e os demais dias afetados. A revisão sem resposta sobre o turno segue a recusa existente. (`app/ponto/services/par_relampago_na_lista.py:324-342`)
4. Fatos administrativos conservam ordenação dos endpoints, intervalos inclusivos e corte da empresa. (`app/ponto/services/fechamento.py:1984-1989`, `app/ponto/services/dia_pago.py:748-764`)
5. A normalização civil permanece pura e disponível para coalescência, vínculo e guardas da revisão. (`app/ponto/registro_batida.py:48`, `app/ponto/services/par_relampago_na_lista.py:106,337,505`)

**L-111.** Na assinatura escolhida, apagar o nome `_so_a_data` depois da migração, com lápide e atualização dos dublês. Morre a entrada genérica que aceita timestamp como candidato a dia da jornada na porta mensal. Também perde finalidade o `dia_do_evento` que alterna dia do turno e timestamp antes de entregar os dias julgados. (`app/ponto/services/fechamento.py:1947-1959,2254-2265`, `app/ponto/registro_batida.py:219-230`, `app/docs/LEIS.md:139`)

### 3.5. REDs e mutantes específicos do aware

| Cadastro e batidas/fato | Resposta | Mutante |
|---|---|---|
| Corte 21, turno 20/07 19h–21/07 07h, E19h/S02h. Evento julgado somente em 20/07 | Recalcular julho | Acrescentar agosto pela saída civil |
| Mesmo turno, revisão, ambas livres | Recalcular julho e agosto | Retirar qualquer uma das competências |
| Mesmo turno, prova unitária da porta de revisão, julho entregue | Recalcular somente agosto | Recalcular entregue |
| Mesmo turno, restauração C13 com agosto entregue | Impedir restauração pela guarda da janela física | Proteger exclusivamente o turno |
| Instante UTC 21/07 02h, localizado em 20/07 23h | Competência civil julho | `.date()` diretamente no UTC |
| Evento sem dias julgados | Nenhuma competência inventada | `dias_da_jornada or (quando,)` |

Gabaritos derivados de `app/ponto/services/fechamento.py:1957-1959,2254-2265,2355-2368`, `app/ponto/tests/test_revisar_par_relampago.py:177-195,820-829` e `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:137-184`. Execução [nao verificado].

### 3.6. Dinheiro

A escolha errada pode deixar uma competência aberta com mensal velho, provocar relavra de outra competência ou invalidar o carimbo de uma projeção que não foi afetada. A revisão possui recálculo dentro do atomic e a invalidação altera o carimbo, com guarda própria. (`app/ponto/services/fechamento.py:2070-2082,2346-2368`)

O valor afetado precisa ser medido no escritor real por competência e colaborador. Impacto de produção [nao verificado].

## 4. Sítio 16 — ramo naive

### 4.1. Pergunta, autoridade e chamadores

O ramo naive devolve a data escrita no próprio valor, pois o datetime não carrega fuso. Ele integra a mesma normalização civil e os mesmos oito sítios de chamada do item 3.2. (`app/ponto/services/fechamento.py:1947-1959`)

Existe prova de que algumas portas administrativas recebem datas declaradas, inclusive justificativas, ausências e células. Ocorrência produtiva de timestamp naive de batida chegando a `_so_a_data` [nao verificado]. (`app/ponto/services/justificativa.py:242,573`, `app/ponto/services/ausencia.py:226-242`, `app/ponto/portas/celula.py:129-132`)

### 4.2. Desenho

Conservar o ramo naive na assinatura civil explícita `_data_civil`. Um datetime naive pode ser interpretado como representação de um fato civil declarado nessa entrada. O contrato de eventos de batida recebe dias julgados e exige datas, as

[truncado em 20000 de 33279 caracteres]

## 19/12 10:25 · sessao e1994adde775 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | perguntas de lei: 0 | proximo: curar 5 e 11 depois do comboio e baixar 6 na APOSENTA-ORACULO | onde: app/ponto/management/commands/e6_oraculo.py:152-154

## 1. Decisão dos três sítios

| Sítio | Veredito | Destino |
|---|---|---|
| 5 — `app/ponto/calculador/nucleo.py:141` | Cura | Continua somando segmentos cujo dia foi julgado. Perde a compatibilidade com pares sem dia. |
| 6 — `app/ponto/calculador/nucleo.py:241` | Retirada | Morre com o pareamento por sequência do E6, após a migração dos leitores sobreviventes. |
| 11 — `app/ponto/services/dia_pago.py:132` | Cura | Continua lendo o mapa do resultado. A ausência de dia impede a lavratura incompleta e fica declarada nas testemunhas. |

Os três sítios estão classificados como J pela catraca. Todos atribuem dias a elementos da jornada. (`app/ponto/tests/test_contract_no_batida_date.py:249-255,326-327`)

**Achado que condiciona a ordem:** retirar apenas o comando `e6_oraculo` deixa vivo o sítio 6. O carregador `InsumosDoDono` chama o oráculo para alimentar decisões que continuam utilizadas pelas listas de Cadastro × Realidade, teto e fase. (`app/ponto/management/commands/e6_oraculo.py:128-154,182-195`, `app/escala/services/cadastro_realidade.py:240,592,1338`, `app/ponto/services/teto_na_lista.py:72`)

---

## 2. Sítio 5 — dia do segmento recebido pelo calculador

### 2.1. Pergunta e autoridade

A pergunta é a qual jornada pertencem os minutos trabalhados, a pausa, o envelope e a condição de aberto do segmento recebido. A terceira posição do par responde quando fornecida. Com dois elementos ou com o terceiro igual a `None`, `_e.date()` assume o julgamento. (`app/ponto/calculador/nucleo.py:119-159`)

A autoridade existente é `ResultadoMes.dia_da_jornada[id(periodo)]`, publicada pelo motor. A alimentação já transporta essa resposta até os segmentos. (`app/ponto/motor_calculo_v2.py:313,3011`, `app/ponto/calculador/alimentacao.py:87-102,145-175`)

### 2.2. Chamadores

| Chamador direto | Informação em mãos |
|---|---|
| `rubricas_por_dia`, soma integral | Colaborador, resultado, mapa por identidade e segmentos já carimbados. (`app/ponto/calculador/alimentacao.py:87-102,145-168,518`) |
| `rubricas_por_dia`, base da HE | Os mesmos dados, com segmentos recortados pela saída da base da HE. (`app/ponto/calculador/alimentacao.py:169-175,522-524`) |
| `diff_calculador.Command.handle`, ramo `--pares-da-autoridade` | Colaborador, resultado, mapa, batidas com PK e segmentos provenientes da alimentação. (`app/ponto/management/commands/diff_calculador.py:216-299,321-351,448`) |
| `periodo_do_dia` | Dia recebido, entrada, saída, intervalos e régua. Seu chamador `reler` dispõe do mapa do resultado. (`app/ponto/calculador/periodo.py:334-356,596-615,755-763`) |

O fechamento alimenta a lavratura paralela de DiaPago, versão `oraculo`, por `rubricas_por_dia`. Essa escrita fica em savepoint próprio. (`app/ponto/services/fechamento.py:1505-1558`)

O censo textual de `reler` encontrou chamadas de teste. Sua sobrevivência como parte do sucessor declarado precisa ser conferida antes da baixa L-111. Chamadores dinâmicos [nao verificado]. (`app/ponto/calculador/periodo.py:537,755,762`, `app/ponto/tests/test_o280_bateria_da_lei.py:3744-3780`)

### 2.3. Desenho

**Contrato final da função sobrevivente:** `minutos_do_oraculo(*, pares) → Veredito | None`. Cada par contém entrada, saída e dia julgado, admitindo a quarta posição que identifica a pausa de borda. Enquanto a APOSENTA estiver pendente, o ramo legado conserva sua entrada atual e o ramo de pares já exige o dia. (`app/ponto/calculador/nucleo.py:42,110-159`, `app/docs/PROMPTS.md:3766`)

- O chamador passa o dia publicado pelo motor. O núcleo permanece puro e faz a aritmética dos segmentos. (`app/ponto/calculador/alimentacao.py:87-102,145-175`)
- Par sem dia produz ausência de resposta para o cálculo que depender dele. Lista efetivamente vazia continua representando ausência conhecida de segmentos. (`app/docs/PROMPTS.md:3700`, `app/ponto/calculador/alimentacao.py:92-96,109-114`)
- A alimentação já conta `sem_dia_da_jornada`, porém descarta o período. O desenho exige que esse contador impeça tratar as rubricas restantes como uma apuração completa da competência. A sombra deve declarar a recusa pela porta existente. (`app/ponto/calculador/alimentacao.py:92-96,518-545`, `app/ponto/services/fechamento.py:1545-1558`)
- Se `periodo_do_dia` sobreviver, a ausência do dia deve ser tratada antes dos acessos com default zero aos mapas de minutos. (`app/ponto/calculador/periodo.py:347-356`)

**Cuidado no DIFF:** hoje o mapa de identidades é reindexado pelo instante da entrada. Isso permite colisão entre períodos distintos. A leitura primária deve conservar `id(p)`. A recuperação diagnóstica existente por PK e concordância das marcas pode transportar uma resposta efetivamente dada por `dia_das_batidas`, mantendo a declaração de erro do mapa do motor. (`app/ponto/management/commands/diff_calculador.py:216-250,263-299`, `app/ponto/turnos.py:3043-3054`)

**L-111:** morrem `_e.date()` e o contrato de pares de dois elementos. A aritmética permanece enquanto os leitores do calculador sobrevivente a utilizarem. (`app/ponto/calculador/nucleo.py:134-159`, `app/docs/LEIS.md:139`)

### 2.4. Testes que exigem ou sustentam o contrato atual [nao verificado]

| Teste | Decisão | [nao verificado]
|---|---|
| `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-170` | Preservar 667 minutos trabalhados e 60 de pausa no dia 22/09. |
| Mesmo arquivo, `:172-185` | Inverter a exigência de divisão pela data civil. Exigir desconhecimento quando faltar o dia. |
| Mesmo arquivo, `:187-192` | Inverter a exigência de aceitar pares de dois elementos. |
| Mesmo arquivo, `:195-202` | Preservar a condição de aberto atribuída à jornada anterior. |
| `app/ponto/tests/test_calculador_regras.py:157-189` | Fornecer dia explícito aos pares fechado e aberto. Preservar a aritmética. Retirar a comparação com o ramo por sequência na APOSENTA. |
| `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:157-170` | Preservar ordenação, 540 minutos trabalhados, 60 de pausa e 600 de envelope. |
| `app/ponto/tests/test_s5b_porta_unica.py:108-135` | Adaptar o selo à assinatura estrita, conservando a proibição de pareamento próprio. |
| `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-166` | Preservar a origem do dia, a recuperação pelo juiz e a declaração de ausência. |
| `app/ponto/tests/test_ramo2b_c2t_escopo.py:40,75`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:53`, `app/ponto/tests/test_ramo2b_c2h_saida.py:275-284`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:498-516` | Preservar os contratos de segmentos, pausa de borda e base da HE recebidos do comboio. |

### 2.5. REDs pela regra

| Cadastro e batidas | Resposta esperada | Mutante |
|---|---|---|
| Jornada noturna D 18:53–D+1 07:00, pausa 01:00–02:00. E18:53, S01:00, E02:00, S07:00. | D recebe 667 minutos trabalhados e 60 de pausa. | Usar o dia civil de cada segmento, produzindo 367 e 300 em dias diferentes. |
| Cadastro D 23:50–D+1 07:50. E00:02/S07:50 em D+1. | D recebe 468 minutos. | Usar a data civil da entrada mesmo quando o juiz entregou D. |
| Mesmo plantão, período sem mapa e sem recuperação de identidade pelo juiz. | Dia desconhecido, apuração incompleta declarada. | Chave civil, chave `"None"`, descarte silencioso ou zero afirmado. |
| Pausa de borda reconhecida, transportada pela quarta posição do segmento. | Pausa e envelope recebem seus minutos conforme a resposta do motor. | Perder a quarta posição e somar a pausa como trabalho. |

Fundamentos dos casos em `app/docs/LEIS.md:79-82,119`, `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-202`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-166`, `app/ponto/calculador/nucleo.py:141-159`, `app/ponto/tests/test_ramo2b_c2h_saida.py:275-284`. Execução dos REDs e mutantes [nao verificado].

### 2.6. Dinheiro e sombra

A atribuição civil pode deslocar trabalho para folga, perder a pausa entre segmentos e mudar a base diária de HE e demais rubricas. Há relatos históricos no próprio código de −952,38 h de trabalhadas por omissão do dia e de +1.035,67 h de folga trabalhada no padrão 12x36. A ocorrência atual desses números [nao verificado]. (`app/ponto/calculador/nucleo.py:78-82,123-132`)

Medir na sombra, por competência, colaborador, dia e rubrica:

- Pares sem dia, minutos sem atribuição e competências incompletas.
- Rubricas da apuração integral e da base da HE.
- Comparação com mapa completo antes/depois e identificação das divergências produzidas por falta de cobertura.

Os instrumentos existentes já contam períodos e minutos sem dia e discriminam parcelas cegas na comparação com o gravado. (`app/ponto/management/commands/diff_calculador.py:265-299,553-578,614-633`)

### 2.7. Arquivos e conflito

Arquivos previstos:

- `app/ponto/calculador/nucleo.py:110-159`
- `app/ponto/calculador/alimentacao.py:87-175,518-545`
- `app/ponto/management/commands/diff_calculador.py:216-299,321-351,448`
- `app/ponto/services/fechamento.py:1509-1558`
- `app/ponto/calculador/periodo.py:334-356`, condicionado à sobrevivência da releitura.
- Testes enumerados e as duas catracas. [nao verificado]

MOTOR-LE-O-TURNO fornece o dia publicado, e INTERVALO-PRE-ASSINALADO-CONTRATO altera a geometria de pausa que os segmentos transportam. A construção deve partir da árvore posterior ao comboio e conferir ambos os contratos. (`app/docs/BACKLOG.md:2552,2922`, `app/docs/CORTES.md:827-831`)

---

## 3. Sítio 6 — dia do agrupamento por sequência

### 3.1. Pergunta e autoridade

O ramo reconstrói grupos por gaps de 8/14 horas, teto de 14 horas e, quando fornecido, envelope. Depois escolhe o dia de cada grupo pela primeira marca civil. Também pareia por posição par/ímpar. (`app/ponto/calculador/nucleo.py:163-258`)

A pergunta em `:241` é de jornada. O resultado alimenta minutos, horas, envelope e paridade daquele dia. A classificação J é correta. (`app/ponto/calculador/nucleo.py:241-258`, `app/ponto/tests/test_contract_no_batida_date.py:255`)

A entrada desse ramo contém timestamps. A identidade das batidas foi descartada antes da chamada ao núcleo. O juiz disponível responde por PK, colaborador e histórico apurável. (`app/ponto/management/commands/e6_oraculo.py:149-154`, `app/ponto/turnos.py:3027-3061`)

### 3.2. Chamadores e leitores sobreviventes

Há dois chamadores diretos do ramo por sequência encontrados.

| Chamador | Informação em mãos |
|---|---|
| `InsumosDoDono.__init__` | Colaborador, intervalo, histórico de batidas consultado e eventualmente espelho. A consulta conserva somente timestamps na chamada ao núcleo. (`app/ponto/management/commands/e6_oraculo.py:128-154`) |
| `diff_calculador.Command.handle`, caminho sem `--pares-da-autoridade` | Colaborador, resultado, batidas identificadas e mapa disponíveis. Escolhe `_pares=None`. (`app/ponto/management/commands/diff_calculador.py:216-250,321-361,448`) |

O primeiro continua sendo usado pelos seguintes leitores:

| Leitor | Insumos disponíveis |
|---|---|
| Comando `e6_oraculo` | Colaborador e espelho da própria medição. (`app/ponto/management/commands/e6_oraculo.py:327-330`) |
| Cadastro × Realidade, três construções | Colaborador, competência, cadastro carregado e, conforme o ramo, CXR lavrada. (`app/escala/services/cadastro_realidade.py:240,592,1338`) |
| Teto na lista | Colaborador e competência. (`app/ponto/services/teto_na_lista.py:67-83`) |
| CXR na lista | Colaborador e espelho já apurado. (`app/ponto/services/cxr_na_lista.py:99-102`) |
| Censo de fase | Colaborador por PK e dias de fase já julgados. (`app/ponto/management/commands/censo_fase_12x36.py:281-300`) |
| Férias com batida | Colaborador, competência e CXR lavrada, com `sem_motor=True`. (`app/ferias/management/commands/listar_ferias_com_batida.py:53`) |
| Pautas discordantes | Colaborador, intervalo e horas fornecidas pelo carregador. (`app/ponto/management/commands/pautas_discordantes.py:70-102`) |

Há ainda leitores diretos do juiz de propriedade da divergência, independente da reconstrução do E6, em `app/escala/services/previsto_cego.py:155` e `app/folha/portas_retencao.py:378`. Seu contrato pertence à L-099. (`app/docs/LEIS.md:124`)

### 3.3. Desenho e ordem da retirada

**O sítio 6 morre com a APOSENTA-ORACULO.** O aval retira o E6 completo como critério e autoriza sua liquidação em pouso próprio, com conferência de todos os leitores. (`app/docs/PROMPTS.md:3766`)

A ordem executável é:

1. Pousar MOTOR-LE-O-TURNO e INTERVALO-PRE-ASSINALADO-CONTRATO em comboio. (`app/docs/CORTES.md:827-831`)
2. Cumprir a espera adicional da TOLERANCIA-SEM-LEITOR, expressamente registrada para a retirada do E6. A PAR encerrou sem pouso. (`app/docs/BACKLOG.md:2924`)
3. Migrar `InsumosDoDono` para conservar as PKs das batidas apuráveis e carregar em lote o mapa do juiz. Aproveitar os turnos do mesmo carregamento quando necessários. (`app/ponto/turnos.py:3027-3061,3295-3383`)
4. Alimentar `dono_da_divergencia` com as marcas do dia julgado, preservando seus critérios de precedência. Preservar os caminhos que leem CXR lavrada sem chamar o motor por request. (`app/ponto/management/commands/e6_oraculo.py:98-110,138-195`)
5. Tornar obrigatório no DIFF o caminho dos segmentos da autoridade, retirando a escolha por sequência. (`app/ponto/management/commands/diff_calculador.py:321-361,448`)
6. Apagar o ramo legado de `minutos_do_oraculo`, seus testes exclusivos e registros nas catracas, no mesmo pouso da retirada. (`app/ponto/calculador/nucleo.py:161-258`, `app/docs/LEIS.md:139`, `app/docs/PROMPTS.md:3766`)

Se a TOLERANCIA ainda estiver pendente após o comboio, os sítios 5 e 11 podem avançar. O sítio 6 continua registrado como dívida até sua retirada efetiva. (`app/docs/CORTES.md:771-774,830`, `app/docs/BACKLOG.md:2924`)

**Contrato sobrevivente:** manter a soma dos pares julgados descrita no sítio 5. Morrerão a entrada `ts` pelo caminho de sequência, `envelopes` como instrumento desse caminho e os componentes de `Veredito` que perderem seus leitores produtivos. Os leitores encontrados da soma usam minutos, pausas e envelope. (`app/ponto/calculador/nucleo.py:28-42`, `app/ponto/calculador/periodo.py:350-353`, `app/ponto/calculador/alimentacao.py:601-603`)

Sem dia atribuído pelo juiz, o carregador declara falta de cobertura. A lista vazia de marcas tem significado próprio para `dono_da_divergencia`, portanto empregá-la para uma cobertura desconhecida poderia fabricar o dono ESTRUTURA. (`app/ponto/management/commands/e6_oraculo.py:72-75,98-110`)

### 3.4. Testes antigos [nao verificado]

| Teste | Decisão na APOSENTA | [nao verificado]
|---|---|
| `app/ponto/tests/test_e6_oraculo_julga_impar.py:44-107` | Retirar os testes exclusivos da sequência. Transportar os casos decididos para a bateria do motor real. |
| `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:72-109,148,178` | Retirar os controles exclusivos dos cortes e da sequência. Preservar a aritmética dos pares julgados em `:157-170`. |
| `app/ponto/tests/test_e6_oraculo_le_a_retratacao.py:34-46` | Retirar a testemunha E6 e preservar a exclusão de retratadas pelo juiz existente. |
| `app/ponto/tests/test_calculador_regras.py:261-305` | Retirar os casos exclusivos do envelope e pareamento próprios. Conservar casos de cálculo com insumos julgados. |
| `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:90-115` | Retirar o comparador E6 sem leitor. Preservar seus testes da L-099 em `:126-177`. |
| `app/ponto/tests/test_e6_nao_lavrado_nao_e_zero.py:35-65` | Retirar junto da função exclusiva do comando. Conservar o contrato de ausência versus zero nos leitores vivos. |
| `app/ponto/tests/test_chamador_do_calculador_aplica_a_janela.py:169-175` | Inverter a aceitação de chamada sem pares da autoridade. |
| `app/ponto/tests/test_instrumentos_dia_do_turno.py:87-100,114-183` | Adaptar o DIFF para conferir os valores e o dia mesmo quando a divergência desaparecer. |
| `app/ponto/tests/test_o320_pauta_dos_discordantes.py:191-198,255-282`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:239-320,411-431`, `app/ponto/tests/test_col129_teto_vira_lista.py:98-117`, `app/ponto/tests/test_dono_le_a_tela.py:26-59` | Preservar as decisões dos leitores sobreviventes, economia de chamadas e leitura da lavra. |

Os casos do E6 só migram como gabarito quando decididos pela regra, conforme o aval da retirada. (`app/docs/PROMPTS.md:3766`)

### 3.5. REDs pela regra

| Cadastro e batidas | Resposta esperada | Mutante |
|---|---|---|
| Dois plantões cadastrados 23:50–07:50. E/S em D+1 00:02–07:50 e D+2 00:10–07:50. | D = 468 min, D+1 = 460 min, D+2 = 0 min trabalhados. | Chavear pela primeira marca civil de cada grupo. |
| Plantão cadastrado até 21:00, marcas 12:38, 17:00 e 21:00, juiz entrega o par 12:38–21:00. | 502 minutos do par julgado. | Reintroduzir pareamento por sequência e afirmar 262 minutos. |
| Plantão que cruza meia-noite, marca retratada e PK sem resposta. | Devem permanecer distintas a marca excluída, a marca atribuída e a ausência de julgamento. | Usar timestamp como identidade, incluir retratada ou inventar dia. |
| Jornada com paridade conhecida e cadastro que descreve o dia, acompanhada de outro recorte sem cobertura. | A decisão conhecida segue pela L-099. O recorte que depende das marcas desconhecidas fica sem resposta. | Usar lista vazia para classificar automaticamente como ESTRUTURA. |

Fundamentos em `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-166`, `app/ponto/calculador/nucleo.py:64-76`, `app/docs/LEIS.md:76,119,124`, `app/ponto/management/commands/e6_oraculo.py:61-110`. Execução [nao verificado].

### 3.6. Dinheiro e sombra

O ramo de sequência alimenta diretamente diagnóstico e classificação. O efeito indireto alcança as listas de correção cadastral, teto, fase e pautas do DP. (`app/ponto/management/commands/e6_oraculo.py:150-154,182-195`, `app/ponto/services/cxr_na_lista.py:99-102,142`, `app/ponto/services/teto_na_lista.py:72-83`, `app/ponto/management/commands/pautas_discordantes.py:113-134`)

A medida de impacto deve mostrar, nas competências 10, 11 e 12:

- Valores por dia-colaborador e rubrica pelo caminho da autoridade.
- Períodos e minutos sem atribuição.
- Mudanças de dono da divergência e de composição das listas, com falta de cobertura discriminada.
- Comparação dos valores do escritor real antes/depois da retirada.

O DIFF existente dispõe dos contadores de cobertura e rubricas por dia. A certificação passa pela bateria da regra após a retirada do E6. (`app/ponto/management/commands/diff_calculador.py:263-299,563-633`, `app/docs/PROMPTS.md:3766`)

### 3.7. Arquivos e conflito

O recorte de código da retirada envolve:

- `app/ponto/calculador/nucleo.py:161-258`
- `app/ponto/management/commands/diff_calculador.py:321-361,448`
- `app/ponto/management/commands/e6_oraculo.py:53-195,327-403`
- Os chamadores sobreviventes enumerados em 3.2, para migração ou preservação do contrato.
- Registros do E6 em `app/config/crons.py:1143-1163`, `app/core/placar_estrutural.py:121-136`, `app/core/espelho_verdade.py:181-191`, sujeitos ao censo integral da APOSENTA.
- Testes enumerados e ambas as catracas. [nao verificado]

A obrigação de conferir os leitores externos ao recorte está expressa no aval da APOSENTA. A extensão completa dessa retirada, incluindo consumidores externos do CSV, permanece [nao verificado]. (`app/docs/PROMPTS.md:3766`, `app/ponto/management/commands/e6_oraculo.py:447-450`)

---

## 4. Sítio 11 — dia do período recebido pela lavratura

### 4.1. Pergunta e autoridade

`_dia_de` responde a qual dia a lavratura deve apropriar o período. O mapa por identidade fornece a resposta. Na sua ausência, a função deriva uma nova chave pela entrada civil. (`app/ponto/services/dia_pago.py:109-132`)

**Achado:** a justificativa histórica menciona `retratar_exportada`. A implementação atual dessa porta lê grade, linhas já lavradas e ajustes gravados. Ela dispensa `_dia_de`. (`app/ponto/services/dia_pago.py:123-125,440-464,49

[truncado em 20000 de 35315 caracteres]

_4964 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
