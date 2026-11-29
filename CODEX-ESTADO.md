# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 08:20** · publicado em **29/11/2026 08:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 08:20 · sessao 809fda5029b8 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

Atualizei uma única entrada de `LINHAS_REGISTRADAS`. [core/tests/test_medida_turno_do_par.py:277](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/core/tests/test_medida_turno_do_par.py:277)

| Sítio | Linha antiga | Linha nova | Mesmo código? |
|---|---:|---:|---|
| `chamados/services/disputa_emissao.py::criar_disputa_a_partir_de_chamados_orfaos` (B1) | 1226 em `e20fc08cb` | 1230 na c11 | Sim, byte a byte. [chamados/services/disputa_emissao.py:1230](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/chamados/services/disputa_emissao.py:1230) |

A c10 acrescentou quatro linhas acima do sítio ao adaptar a trava do repasse para a reabertura administrativa. A atribuição medida e a AST da função inteira são idênticas entre as duas versões. [chamados/services/disputa_emissao.py:1011](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/chamados/services/disputa_emissao.py:1011) [chamados/services/disputa_emissao.py:1050](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/chamados/services/disputa_emissao.py:1050)

- **RED antes da edição.** A catraca falhou com `[1226]` registrado e `[1230]` medido. [core/tests/test_medida_turno_do_par.py:567](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/core/tests/test_medida_turno_do_par.py:567)
- **Após a edição.** Os 35 testes da catraca passaram pelo rito em memória, sem banco. [core/tests/test_medida_turno_do_par.py:28](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/core/tests/test_medida_turno_do_par.py:28) [nao verificado]
- **Mutante.** Restaurei apenas `[1226]` em memória. O teste existente voltou a falhar com “linhas mudaram: registrar no MESMO commit”, código de saída 1. [core/tests/test_medida_turno_do_par.py:567](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/core/tests/test_medida_turno_do_par.py:567) [nao verificado]

Suíte inteira do projeto e certificação pelo Code e pelo opus verificador [não verificado]. [nao verificado]

**Perguntas de lei — 0.** [core/tests/test_medida_turno_do_par.py:277](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/core/tests/test_medida_turno_do_par.py:277)

## 29/11 08:19 · sessao d56efbe2301c · CODEX-FAZ-TUDO-WRAPPER-2 · verificador · origem=Code

**BLOQUEIA o pouso da c5.** A volta fecha os casos de symlink já presente e o falso verde específico em que as duas chamadas da prova eram recusadas. A fronteira ainda permite que uma resposta substitua um arquivo de trava, e as novas checagens de caminho ficam separadas das aberturas. O selo da sonda ainda perde chamadas em sintaxe válida de Bash, e a prova real pode medir uma cópia diferente da que o wrapper entrega ao Codex. `bin/codex_pergunta.sh:170–188,616–624,739–777,801–805,850–868` · `bin/tests/test_codex_sonda.sh:94–162` · `bin/tests/prova_codex_pergunta_real.sh:173–199` · `bin/codex_pergunta.sh:118,669`

Conferi os quatro scripts com `bash -n` e executei em memória apenas o contador extraído do selo. Usei o diff fornecido como referência do delta. Hash e pai via Git, resultados integrais dos selos e mutantes citados no laudo, prova contra o Codex real, hooks ativos e estado da viva **[nao verificado]**. `bin/tests/test_codex_sonda.sh:101–162,178–181` · `bin/tests/test_codex_pergunta.sh:994–1016`

## 1. BLOQUEIA do ver3, caso e mutante

| Achado anterior | Estado na c5 e veredito |
|---|---|
| **A — Contador da sonda** | **Parcial — BLOQUEIA.** O trecho atual dá `1 0`. Os casos de duas chamadas na linha, executável por variável e continuação cobrem os mutantes **m1, m2 e m3** do laudo. O **m4** é coberto pela contagem em execução, que roda apenas no primeiro positivo de `sonda`. Em memória, uma substituição de comando entre aspas deu `0 0`, e um `printf` com a palavra `exec` como dado deu `1 1`. O selo de execução grava `$*`, perdendo as fronteiras do argv, e procura `--sandbox read-only` por substring. Resultados das rodadas m1–m4 do laudo **[nao verificado]**. `bin/tests/test_codex_sonda.sh:21–26,47–64,94–162` |
| **B — Fronteira dos destinos efetivos** | **Parcial — BLOQUEIA.** `w2_logs_link` mata **`logs_canonico`** pela mensagem própria, ainda que `logd` também possa barrar. `w2_logd_filho` mata **`logd_filho`** por rc, motivo e ausência de executor, com sentinela e link pendurado. `w2_logd_criado` mata **`logd_criado`** desligando também `saidas_todos` e verificando que `chamadas.log` ficou ausente. `w2_jsonl_fora` mata **`jsonl_dentro`** pela fuga de caminho. `c_logd` mata **`logd`** pelo efeito adicional de o diretório externo nascer antes da segunda recusa. A colisão com a trava e as corridas descritas abaixo seguem abertas. `bin/tests/test_codex_pergunta.sh:157–162,193–194,538–583,865–869` |
| **C — Prova real de leitura com falso verde** | **Parcial — BLOQUEIA.** O caso anterior está **curado**. `w2_prova_inconclusiva` exige rc 0 no positivo e `INCONCLUSIVO`/2 no negativo. O mutante **`#P:inconclusivo` neutralizado** volta ao falso verde. O negativo faz as duas chamadas falharem juntas e deixa a cópia do positivo disponível. Faltam negativos isolados por chamada, por cópia ausente e por resposta vazia. A prova resolve a referência com `rev-parse` simples, enquanto o wrapper exige `^{commit}`. Com tag anotada, a prova mede o caminho do objeto tag e o wrapper usa o do commit. Se a primeira cópia estiver ausente, dá inconclusivo. Se existir, a prova pode dar verde medindo a cópia errada. `bin/tests/test_codex_pergunta.sh:589–609` · `bin/tests/prova_codex_pergunta_real.sh:173–199` · `bin/codex_pergunta.sh:118,669,863–864` |
| **Item 2 da tabela — Um recibo por obra e identidade com cauda** | **Curado na c4 — SEM ACHADO.** A porta exige o digest para cada obra e usa `_obra_lida` nos dois lados. **7b** pega a perda da exigência do segundo recibo. **7d** pega perda da cauda, troca da cauda e leitura que atravessa a quebra de linha. São casos negativos do selo, sem mutante nomeado ali. Os mutantes **`v2-id-cru`** e **`v2-obra-cruza-linha`** exercitam o reconhecedor do lado do merge. `bin/disjuntor.py:1143,1308–1315,1349–1352,1408–1410,1432–1444` · `bin/tests/test_wrapper2_lista_fechada.sh:135–143,163–173` · `bin/tests/test_disjuntor.sh:1923–1924` |

## 2. Quem escreve, quem lê e onde o significado diverge

| Campo ou arquivo | Escritores, leitores e contrato |
|---|---|
| **`RL`, `R`, `LOGD`, `_f`, `TETO`** | O wrapper deriva `R` da localização do script. O chamador fornece `CODEX_LOGD` e `CODEX_TETO`, com padrões `R/logs/codex` e 6. `_raiz_logs` atribui `RL`, usado por `_saidas_sob_logs` para resposta e `LOGD` e pela conferência após o `mkdir`. `_f` é a lista local de filhos fixos, e o mesmo `TETO` delimita a procura de slots. `sonda` e `_xwprep` montam os destinos pela raiz do alvo. `limite` os monta pela raiz do selo, embora aceite um alvo em outra raiz. `LOGD` alternativo muda também o conjunto de locks e pode ficar fora da telemetria que lê o caminho padrão. `bin/codex_pergunta.sh:89–90,119–123,144,170–188,616–624,739–777` · `bin/tests/test_codex_sonda.sh:10–12,47–52` · `bin/tests/test_disjuntor.sh:1325–1336` · `bin/tests/test_codex_limite.sh:7–12,24–25` · `bin/codex_limite_estado.py:20–29,49–68` |
| **`chamadas.log`** | O wrapper escreve `ini` antes de chamar o executor e `fim` no trap, em TAB. `codex_limite_estado` lê por `(obra, hash12, pid)` e alimenta ESTADO, CODEX-ESTADO e painel/censo. `retencao_disco` tem parser próprio e casa por `(hash12, pid)`. O censo chama `ini` de **tentativa**. O contador por papel conta o mesmo evento como chamada, inclusive uma recusa tardia de JSONL. A chave e o sentido exibido diferem. Em leitura, `OBRA` só precisa estar preenchida e entra crua no TAB antes da guarda do JSONL. `bin/codex_pergunta.sh:119–123,626–636,669–674,801–805` · `bin/codex_limite_estado.py:49–96` · `bin/gerar_estado.py:275–278` · `bin/gerar_codex_estado.py:166–177` · `bin/disjuntor.py:2646–2659,2693–2704,2745–2758` · `bin/retencao_disco.py:152–181,529–538` |
| **`limite.log`, `slot.gate`, `slot.N`** | O wrapper apenda `hora TAB obra TAB mensagem` ao reconhecer limite em stderr ou evento JSONL. `codex_limite_estado.ler` consome o caminho fixo e conta a janela. O selo de limite copia o log alternativo para esse caminho antes de testar o leitor. Para gate e slots, o wrapper abre os arquivos e o kernel julga `flock` no inode. O selo de vagas também abre e prende esses inodes. `vagas.log` é outra trilha, escrita pelo ramo construtor na raiz do repositório vivo e lida por `codex_vagas_estado`. `bin/codex_pergunta.sh:542,606–611,739–777,897–910` · `bin/codex_limite_estado.py:20–46` · `bin/codex_vagas_estado.py:17–35` · `bin/tests/test_codex_limite.sh:31–50` · `bin/tests/test_codex_n_vagas.sh:715–735` |
| **`JSONL`, `.err`, `_ID`, `SID`** | O wrapper monta os nomes. Em leitura, Bash abre stdout/stderr com truncamento. No construtor, o wrapper passa os nomes ao titular, que abre em append e entrega os FDs ao executor. O wrapper lê o JSONL para `thread_id` e eventos de erro, retransmite `.err` e o remove nas saídas após execução. O basename do JSONL é o id em `.rc` do construtor. O Stop lê o caminho de `ESPERANDO` e mede avanço do mtime, sem interpretar os eventos. A mesma mensagem pode carregar um `LOGD` com espaço aceito pelo wrapper, mas o Stop exige `arquivo=` sem espaços. Para caminho relativo, o Stop usa a própria `RAIZ`. Os JSONL de sessão em `~/.codex/sessions` são a fonte separada para tokens e cota. `bin/codex_pergunta.sh:606–607,637–639,801–808,850–865,897–931` · `bin/codex_admissao.py:290–299` · `bin/hook_stop_fila1.py:693–712,730–731,863–885` · `bin/codex_limite_estado.py:99–104,185–208` |
| **`T`, `VIVO`, `HASH`, `WS`, `RC0/RC1`, snapshots** | A prova cria `T` em `R/logs/.prova.*`, escreve `p0`/`p` e passa os caminhos ao wrapper. O executor escreve a saída temporária e o wrapper promove `r0`/`r`. A prova consome os dois rc, os snapshots e `r`; o selo chama a prova e lê rc e diagnóstico. `CODEX_VIVO` e `CODEX_WS_BASE` têm os mesmos padrões, mas `HASH` diverge para tag anotada. A prova imprime `T` como evidência e sai sem removê-lo. `bin/tests/prova_codex_pergunta_real.sh:16–21,173–199` · `bin/codex_pergunta.sh:90,118,669,813–814,863–868` · `bin/tests/test_codex_pergunta.sh:589–609` |
| **`CODF`, `_PYCONTA`, `CONTA`, `ARGVLOG`** | `awk`/`grep` produzem `CODF` do wrapper alvo. `_PYCONTA` emite dois números, lidos por `_confere_conta` e pelas duas asserções de `CONTA`. O Codex falso escreve `$T/argv`, lido por `wc`/`grep`. São medidas de universos diferentes: candidatos textuais fora do bloco e invocações observadas no primeiro positivo. A régua roda `test_*.sh`. O pre-push chama selos específicos e lê `LABELS` para a suíte. A prova real pode ser chamada à mão ou pelo opt-in do selo da sonda. `bin/tests/test_codex_sonda.sh:21–26,47–64,94–162,178–181` · `bin/regua.sh:134–145` · `bin/pre-push.sh:13–19,33–38,184–199` · `bin/tests/prova_codex_pergunta_real.sh:1–4` |

## 3. Guardas, compatibilidade e corrida

- **`logs_canonico` / `logd_criado` — BLOQUEIA a garantia de fronteira.** A primeira recusa um `logs/` que seja link mesmo para dentro da raiz. A segunda acontece **depois** do `mkdir`, aceita um caminho existente sem testar `-d` e confere só a inclusão sob `RL`. `LOGD` segue como a string original, resolvida novamente em cada abertura. Há janela entre a primeira checagem e o `mkdir`, e entre a segunda e as escritas. O teste tardio comprova a ausência de `chamadas.log`, já depois da criação do diretório. O laudo informa `logs/` real na viva. Topologia de outras raízes e corrida observada **[nao verificado]**. `bin/codex_pergunta.sh:144,170–188,616–624,635–636,673–674,739` · `bin/tests/test_codex_pergunta.sh:567–574`
- **`logd_filho` — BLOQUEIA.** Recusa também symlink interno e pendurado, inclusive em slots que aquela chamada pode nunca usar. `-L` não impede troca posterior, hardlink ou arquivo especial. Há ainda uma colisão **sem troca externa**: a validação aceita como resposta um arquivo regular no próprio `LOGD`, inclusive o nome de um slot. A promoção da resposta por `mv` pode substituir o inode que ainda está sob `flock`, e a próxima chamada pode abrir e travar outro inode no mesmo nome. O mesmo conflito de nomes permite sobrescrever a trilha. O laudo informa zero symlinks imediatos em `logs/codex`. Ocorrência de colisão na viva **[nao verificado]**. `bin/codex_pergunta.sh:116–117,179–186,622–624,739–777,813–814,863–868` · `bin/tests/test_codex_pergunta.sh:551–565`
- **`jsonl_dentro` — BLOQUEIA a garantia na abertura.** Exige que o pai resolvido seja exatamente `LOGD`, logo recusa saída em subdiretório mesmo dentro de `logs/`. Rejeita links nos dois nomes no instante da checagem. Depois, Bash ou o titular reabrem os caminhos, deixando TOCTOU nos nomes e ancestrais. `w2_jsonl_fora` cobre fuga de diretório em leitura/verificador. O caso não isola links já presentes no JSONL ou `.err`, nem troca tardia. O laudo informa zero `/` no campo obra das 7.798 linhas da amostra. Uso legítimo de subdiretório ou ocorrência na viva **[nao verificado]**. `bin/codex_pergunta.sh:801–805,850–864` · `bin/codex_admissao.py:290–299` · `bin/tests/test_codex_pergunta.sh:576–583`
- **`inconclusivo` — SEM ACHADO para a recusa do caso antigo.** Dois rc 0, dois snapshots presentes e `r` não vazio são requisitos do verde. Uma alteração medida mantém rc 1. A falha de identidade de `WS` está no item C. A prova também cria `T` e `p0` antes da guarda do wrapper, de modo que um `R/logs` já apontado para fora pode receber esses arquivos antes do inconclusivo. **FILA** para essa escrita do instrumento manual. `bin/tests/prova_codex_pergunta_real.sh:173–199` · `bin/codex_pergunta.sh:172–188`

## 4. Classes que já reprovaram

- **Selo sem mordida — BLOQUEIA nas lacunas de A, B e C.** Há mordida específica nos mutantes da tabela. O teste de `logd_filho` usa um executor de sucesso, então a variante `limite.log` prova a recusa, sem exercitar o append de limite. `w2_logd_criado` desliga a primeira guarda, sem simular troca entre a checagem e a abertura. `bin/tests/test_codex_pergunta.sh:551–609,865–869` · `bin/codex_pergunta.sh:902–910`
- **Falha engolida — BLOQUEIA.** No trecho novo, `mkdir -p "$LOGD"` e a criação de `T` têm status sem tratamento imediato. A guarda tardia de `LOGD` consegue aceitar um arquivo regular existente sob `RL`, pois `realpath -e` também resolve arquivo. Na prova, os dois `git status` podem falhar com saída vazia e a igualdade ainda passar. O append silencioso de `fim` já existia e o trap conserva o rc original. **SEM ACHADO** na porta do merge: falha de leitura/compilação sobe e o hook recusa rc diferente de zero. `bin/codex_pergunta.sh:616–624,630–645` · `bin/tests/prova_codex_pergunta_real.sh:173–195` · `bin/disjuntor.py:1370–1385,2985–2996` · `bin/commit_msg.sh:39–41`
- **Relógio — SEM ACHADO novo.** O CLI do merge lê `agora` na borda e o passa ao B3. **FILA** preexistente no painel: ele entrega `agora` a `_censo_24h`, mas chama `ler_chamadas(raiz)` sem esse valor, deixando o leitor abrir sua própria janela. `bin/disjuntor.py:1326–1331,2644–2667,2994` · `bin/codex_limite_estado.py:71–79`
- **Derivação paralela — BLOQUEIA** na resolução de `HASH` da prova. **SEM ACHADO** de segundo juiz de `final/`: o leitor executa o bloco do wrapper vizinho, e **7f** morde `final → finalx` e bloco ausente. **FILA** na lista fechada: inventário e `agente_nega` executam o mesmo juiz com insumos diferentes, texto da wt/base de um lado e arquivo da raiz do outro. `bin/tests/prova_codex_pergunta_real.sh:173–176` · `bin/codex_pergunta.sh:118,153–164,228–237,282–286` · `bin/disjuntor.py:1370–1395,2313–2328` · `bin/tests/test_wrapper2_lista_fechada.sh:186–205`
- **Ordem de trava — SEM ACHADO de inversão nova.** A primeira fronteira precede a lease. No construtor, as guardas tardias rodam **depois** da admissão e da publicação de `abriu`, e antes do gate de slots. A sequência continua slot → trava da resposta → revalidação sob a meta → soltar meta → `GO`. A triagem toma trava compartilhada da resposta. O bloqueio novo aqui é a colisão de inode acima. `bin/codex_pergunta.sh:505–508,551–565,604–624,739–798,815–858` · `bin/disjuntor.py:879–899`

## 5. D, E e F — classificação do construtor

| Item | Decisão |
|---|---|
| **D — Autoria do recibo, item 1** | **Aberto — BLOQUEIA a prova de autoria pedida no ver3.** O contrato atribui a aprovação ao Opus final. O leitor autentica caminho, obra e digest; o próprio **7** fabrica um recibo com `echo` e obtém aprovação. O construtor tem razão ao chamar **assinatura** de escolha de desenho. A obrigação de autoria já está escrita, e falta um caso que distinga autores. **7e**, **7f**, `final_reservado` e `fronteira_final` provam a geometria, não a autoria. `CLAUDE.md:393–400` · `bin/codex_pergunta.sh:145–164` · `bin/disjuntor.py:1398–1412,1432–1444` · `bin/tests/test_wrapper2_lista_fechada.sh:117–128,176–205` · `bin/tests/test_codex_pergunta.sh:938–941` |
| **E — Recorte e gatilho, item 4** | **Aberto na extensão pedida — FILA.** A classificação como ampliação de lei procede pelo texto disponível: o gatilho é `bin/` ou `migrations/`, e o digest exclui `app/docs/`. **7c** prova a exclusão, os nomes em bytes e `.gitignore`/`.claude` acompanhados de `bin/x.sh`. Alteração isolada nesses guardados segue sem recibo por esse gatilho. `p_git` e `p_claude` protegem o inventário do construtor, uma porta diferente. `CLAUDE.md:389–403` · `bin/disjuntor.py:1347–1367,1425–1427` · `bin/tests/test_wrapper2_lista_fechada.sh:146–160` · `bin/codex_pergunta.sh:218–225` |
| **F — RED por efeito e deploy, item 6** | **Parcial — BLOQUEIA a prova de escrita real em `wt/bin`.** `add_dir_bin` morre no caso `positivo` por argv, `w2_bin_novo` escreve com executor falso e `w2_sem_migrate` morde o adulterado que chama Docker pelo espião. O controle positivo de `--construtor` mede apenas `wt/app`. Rodar esse roteiro depois do pouso deixaria a abertura de `wt/bin` sem a prova de efeito exigida antes dele. Provisionamento e execução real **[nao verificado]**. **FILA** para generalizar a exigência de recibo ao apply/restart: o contrato atual põe a porta no commit de merge. O aval registrado já exige Opus antes do banco para migration, e o selo de deploy mede outros portões, inclusive aceita restart com pendência só do mensageria, cujo boot aplica a migration. A exigência de aprovação existe; estender sua fiscalização ao deploy é a mudança de porta. `CLAUDE.md:23–29,393–407,447–457` · `bin/tests/test_codex_pergunta.sh:43–49,478,614–627,942` · `bin/tests/prova_codex_pergunta_real.sh:67–85,137–144` · `app/docs/PROMPTS.md:3268` · `bin/commit_msg.sh:33–41` · `bin/deploy.sh:195–203,306–317,339–343` · `bin/tests/test_deploy_portoes_antes_do_migrate.sh:136–157,219–230` · `docker-compose.mensageria.yml:20` |

## 29/11 08:15 · sessao 3a23f14c612d · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

Implementei a c11. **Se alguma porta recusar a liquidação, o desligamento inteiro é desfeito.** A divergência de instante continua bloqueando o carimbo puro. Para a disputa estrangeira, a cascata usa a mesma seleção de âncoras do gate e encerra pela via de desligamento somente as perguntas vivas ancoradas no chamado-alvo. `docs/PROMPTS.md:3163`, `docs/PROMPTS.md:3166`, `colaboradores/services/desligamento.py:154`, `colaboradores/services/desligamento.py:274`, `chamados/models.py:3678`, `chamados/models.py:3932`.

### Diff por arquivo

| Arquivo | Alteração |
|---|---|
| `colaboradores/services/desligamento.py:101`, `:154`, `:212`, `:243` | Descobre e trava os donos das disputas candidatas antes de escrever. Relê o conjunto sob C e recusa se entrar outro dono. Propaga a recusa de P, D ou Ch e desfaz as escritas do ato. |
| `chamados/models.py:389`, `:2313`, `:3932` | Compartilha a consulta de perguntas ancoradas e sem validação vigente. A porta de D aberta desfaz seu fecho quando o carimbo de uma pergunta recusa. |
| `chamados/tests/test_desligado_c10_sem_banco.py:347`, `:374`, `:391`, `:409` | Quatro REDs para divergência, recusa tardia e disputa estrangeira. |
| `chamados/tests/test_e1_fila_v2_2_trava.py:284`, `:293` | Exige `erro=ValueError` na ação admin e exercita a recusa quando outro dono entra durante a releitura do fecho. |
| `chamados/tests/desligado_porta_do_chamado_mutantes.py:33` | Reancora `pula_respondida` no ponto em que a cascata seleciona as respostas pendentes. |

### RED-CERTO

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  chamados.tests.test_desligado_c10_sem_banco \
  chamados.tests.test_e1_fila_v2_2_trava.ReaberturaAdminSemBancoTest
```

Rodei os testes da cópia com os fontes de produção do HEAD `4681fe371f178914df456982c47d6b82cf06d9b0` sobrepostos em memória. Os quatro testes novos falharam no HEAD. A cópia passou nos seis testes do comando. `chamados/tests/test_desligado_c10_sem_banco.py:347`, `chamados/tests/test_e1_fila_v2_2_trava.py:225`.

| Item | Vermelho no HEAD e mutantes executados |
|---|---|
| **1. Liquidação incompleta** | O HEAD devolveu `erro=None` nos três casos de recusa. Os testes falharam ao ignorar o `False` da pergunta residual, retirar o rollback do executor, ignorar o `False` do carimbo dentro de D aberta e ignorar o `False` do último Ch. Sem o rollback, o banco simulado conservou as escritas parciais. `chamados/tests/test_desligado_c10_sem_banco.py:364`, `:366`, `:385`, `:401`. |
| **2. D estrangeira** | No HEAD, o gate encontrou as duas perguntas e o Ch ficou `aberto` apesar de `erro=None`. Retirar o `Exists` que inclui a D estrangeira manteve o Ch aberto. Retirar da consulta comum a âncora pelo pai quando o destino é nulo fez o gate devolver `[7]` em vez de `[6, 7]`. `chamados/tests/test_desligado_c10_sem_banco.py:419`, `:423`. |
| **3. Selos** | O selo admin passou no HEAD, onde o argumento já existe. Remover `erro=ValueError` fez a asserção da chamada falhar. Restringir a comparação de instantes para ignorar só o carimbo puro fez a porta devolver `True` diante da divergência real, e o teste falhou. `chamados/services/acoes_disputa.py:273`, `chamados/tests/test_e1_fila_v2_2_trava.py:284`, `chamados/tests/test_desligado_c10_sem_banco.py:358`. |

O recorte sem banco passou em **138 testes**. A catraca O168 passou em **9 testes** com `SimpleTestCase` substituído em memória. O recorte ampliado teve erros de importação de `django.test` e `django.contrib`. `chamados/tests/test_desligado_c6_c12.py:26`, `ponto/tests/test_cadastro_futuro_c5e.py:594`, `chamados/tests/test_o168_fechadores_fora_do_gate.py:22`, `chamados/tests/test_o168_fechadores_fora_do_gate.py:169`, `chamados/tests/test_e1_volta2.py:16`.

### Escritores e leitores

| Campos | Escritores e leitores no ato |
|---|---|
| `situacao`, `data_demissao`, `motivo_desligamento`, `is_active`, `ativa`, `data_fim` | O executor efetiva o cadastro pela porta `salvar_inteiro`. `definir_acesso` grava e relê `is_active`. `fechar_vigencia` encerra a escala. O juiz `esta_desligado`, a Folha e `vinculo_do_dia` leem estado, data e vigência. `colaboradores/services/desligamento.py:29`, `:154`, `colaboradores/services/colaborador.py:152`, `core/credenciais.py:100`, `colaboradores/services/vinculo.py:580`, `folha/export.py:1189`, `escala/alimentacao.py:228`. |
| `colaborador_id`, `disputa_id`, `chamado_id`, `chamado_destino_id` | Emissão, nascimento e reapontamento escrevem as relações. `trava_na_ordem`, a seleção de candidatas e a consulta compartilhada leem os donos, o container e o destino. `chamados/services/disputa_emissao.py:603`, `chamados/models.py:3088`, `:3290`, `:3932`, `chamados/services/fio.py:964`, `colaboradores/services/desligamento.py:212`. |
| `validada_em`, `validada_por_id`, `respondida_em`, `resposta_colab`, `materializada_em`, `materializada_por_id`, `via_resolucao` | As portas de resposta e validação escrevem seus pares. O carimbo de desligamento grava instante, autor e via. A composta, o comparador de instantes, C6 e o histórico leem essas projeções. `chamados/services/validacao.py:164`, `:310`, `chamados/models.py:3592`, `:3678`, `:4848`, `chamados/juizes.py:1508`, `chamados/services/historico.py:99`. |
| `fechada_em`, `fechada_por`, `motivo_fechamento`, `resolucao`, `status_local`, `resolvido_em`, `via_encerramento`, `atualizado_em`, urgência | `DisputaSupervisao.fechar` e `_gravar_estado` persistem os fechos. A cascata, o motor, o gate e os receivers leem o estado. `chamados/models.py:247`, `:1890`, `:2340`, `chamados/catalogo/motor.py:114`, `chamados/signals.py:29`, `colaboradores/services/desligamento.py:295`. |
| `SILENCIO`, histórico, nota, auditoria e `erro` | `DecisaoPergunta.registrar`, `registrar_evento_de_vinculo`, `anexar_ocorrencia` e as portas de auditoria gravam a trilha. Leitura composta e histórico consomem os registros. A tela e o comando de agendamentos leem o `erro` devolvido pelo executor. `chamados/models.py:4736`, `:4976`, `colaboradores/services/historico_vinculo.py:20`, `chamados/services/nota.py:75`, `core/observ.py:94`, `core/auditoria.py:8`, `chamados/services/historico.py:154`, `colaboradores/views.py:1504`, `colaboradores/management/commands/efetivar_desligamentos_agendados.py:55`. |

SQL executado, rollback e concorrência em PostgreSQL, estoque em produção e certificação pelo Code e pelo Opus **[nao verificado]**.

**Perguntas de lei — 0.** `docs/PROMPTS.md:3163`, `docs/PROMPTS.md:3166`.

## 29/11 08:02 · sessao ff25dd26e90b · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

**BLOQUEIA a entrega integral.** A c10 corrige os três cenários exatos do ver1, e os três REDs falham quando se retira a respectiva cura. Ainda há um caminho reproduzido em memória em que a efetivação retorna sucesso com o chamado aberto: a validação foi desfeita e o instante do ato de resposta diverge da coluna. O reparo do passivo também continua sem caminho de aplicação ou reversão. `app/chamados/models.py:3680`, `app/chamados/tests/test_desligado_c10_sem_banco.py:138`, `app/colaboradores/services/desligamento.py:189`, `app/chamados/management/commands/reparar_passivo_desligamento.py:149`, `app/chamados/management/commands/reparar_passivo_desligamento.py:179`.

Os oito blobs da cópia conferem com os oito destinos do diff anexado. O recorte de 134 testes sem banco passou. A prova histórica dos REDs usa reversões localizadas do diff em memória. A identidade dos commits, a ancestralidade do merge, o SQL executado, a concorrência PostgreSQL e o estoque atual em produção ficam **[nao verificado]**. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:25`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:225`, `app/chamados/tests/test_desligado_c10_sem_banco.py:39`.

## 1. Escritores, leitores e significado

| Campo ou valor | Escritores, leitores e contrato |
|---|---|
| **Cadastro de C** — `pk`, `situacao`, `nome`, `data_demissao`, `motivo_desligamento` | O cadastro nasce ativo. A edição grava `nome`. Agendar grava data e motivo, efetivar grava também `desligado`, e readmitir limpa data e motivo e volta a `ativo`. O lançamento INSS e o reversor de afastamento também escrevem `situacao` pela porta de cadastro. `esta_desligado` lê o estado gravado. O vínculo consulta o juiz na proposta e sob C, a reabertura o consulta sob C, e criação, abertura, repasse, regularização, adesão, vigia e Folha também o consultam. O ramo `situacao == 'ativo'` da reabertura exige atividade, uma condição mais estreita que passar pelo veto de desligamento. `nome` e `data_demissao` só compõem a mensagem desse veto. A data é civil e pode expressar intenção agendada ou data declarada da efetivação. O cron vence em `<= hoje`, o vínculo termina na própria data e a Folha a usa como limite inclusivo. `app/colaboradores/models.py:320`, `app/colaboradores/views.py:1230`, `app/colaboradores/views.py:1362`, `app/colaboradores/services/desligamento.py:29`, `app/colaboradores/services/desligamento.py:130`, `app/colaboradores/services/desligamento.py:150`, `app/colaboradores/services/desligamento.py:295`, `app/ponto/views.py:2589`, `app/ponto/management/commands/reverter_situacao_afastado.py:73`, `app/colaboradores/services/vinculo.py:52`, `app/chamados/services/acoes_disputa.py:274`, `app/chamados/models.py:1020`, `app/chamados/models.py:1211`, `app/chamados/services/abertura.py:166`, `app/chamados/services/disputa_emissao.py:1084`, `app/chamados/services/regularizacao_ext.py:319`, `app/chamados/services/adesao.py:68`, `app/chamados/management/commands/auditar_invariantes_chamados.py:660`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:38`, `app/folha/export.py:1189`, `app/folha/export.py:1308`. |
| **Proposta e vínculo** — `template`, `tipo_escala_id`, `codigo`, `descricao`, `tipo_ciclo`, `acao/no_op`, `modo`, `existente`, `posto`, `ativa`, `data_inicio`, `data_fim`, `data_ancora_colaborador`, `hoje`, `(ok, msg)` | Cadastro de tipo fornece o template. Termômetro, esmeril e aviso legado fornecem o destino. `julgar_vinculo` produz a proposta, lida pela tela, chat, censo de fase e realocação. O executor cria ou reativa, `fechar_vigencia` fecha intervalos, e absorção, encerramento avulso, correção e restauração também escrevem a vigência. `vinculo_do_dia` prioriza a geradora da célula e cai na vigência. A tela também usa `ativa` para a escala corrente. Início e fim são dias inclusivos, troca em D fecha a anterior em D−1, e `ativa=False` com fim nulo representa falta de vigência declarada. A âncora é o primeiro dia de trabalho do ciclo. A realocação usa `hoje` civil na proposta e devolve o resultado à lista ou ao aviso. O executor ainda lê seu próprio dia para regenerar. `app/escala/services/cadastro_tipo.py:141`, `app/escala/regua_defesa.py:285`, `app/ponto/services/esmeril_espelho.py:246`, `app/escala/regua_defesa.py:307`, `app/escala/regua_defesa.py:329`, `app/colaboradores/services/vinculo.py:66`, `app/colaboradores/views.py:418`, `app/colaboradores/views.py:436`, `app/colaboradores/services/troca_pelo_chat.py:58`, `app/ponto/management/commands/censo_fase_12x36.py:426`, `app/colaboradores/services/vinculo.py:191`, `app/colaboradores/services/vinculo.py:208`, `app/colaboradores/services/vinculo.py:271`, `app/colaboradores/services/vinculo.py:284`, `app/colaboradores/services/vinculo.py:641`, `app/colaboradores/services/vinculo.py:756`, `app/colaboradores/services/vinculo.py:843`, `app/colaboradores/services/vinculo.py:988`, `app/colaboradores/services/vinculo.py:1043`, `app/escala/alimentacao.py:205`, `app/escala/alimentacao.py:228`, `app/escala/views.py:474`, `app/escala/views.py:505`, `app/chamados/views.py:476`. |
| **Fecho de travas** — PKs de C/D/Ch/P, `colaborador_id`, `disputa_id`, `chamado_id`, `chamado_destino_id`, `colaboradores_travados`, `abertas`, `erro`, `128` | Emissão grava D e seu container. Nascimento grava P e suas relações, e reapontamento atualiza o destino. Container e destino podem divergir. O fecho lê os dois donos de P, o seu destino, o container de D e os chamados de cada dono encontrado. `_trava_do_repasse` e `trava_na_ordem` produzem conjuntos de identidades em memória, ordenados por classe e PK. A ação admin e o repasse consomem o cadastro devolvido. A mesma chave do mapa é lida pelo vínculo, pelas portas de Ch, pela abertura e pela regularização. O limite de 128 é de passadas até ponto fixo. `erro` escolhe a exceção para crescimento ou falta de estabilização. O admin recebe `ValueError`, e o repasse conserva a recusa própria. `app/chamados/services/disputa_emissao.py:603`, `app/chamados/models.py:3294`, `app/chamados/services/fio.py:964`, `app/chamados/models.py:3133`, `app/chamados/models.py:3162`, `app/chamados/services/disputa_emissao.py:963`, `app/chamados/services/disputa_emissao.py:1006`, `app/chamados/services/disputa_emissao.py:1025`, `app/chamados/services/disputa_emissao.py:1084`, `app/chamados/services/acoes_disputa.py:273`, `app/colaboradores/services/vinculo.py:174`, `app/chamados/models.py:167`, `app/chamados/models.py:1020`, `app/chamados/models.py:1211`, `app/chamados/services/abertura.py:167`, `app/chamados/services/regularizacao_ext.py:319`. |
| **Estado de Ch e D** — `status_local`, `VIVOS`, `ENCERRADOS`, `fechada_em`, `aberta`, `fechada_por_id`, `motivo_fechamento`, `resolucao`, `reaberturas_admin`, `motivos` | `criar` e `_gravar_estado` escrevem o estado de Ch. Motor, gates, fecho, painel e passivo o leem. `VIVOS` inclui `registrado`. `ENCERRADOS` é `resolvido/fechado`. Em D, `fechar` grava o instante e o desfecho, `reabrir_admin` e `reabrir_sistema` os limpam, e o reparo de resolução residual também limpa o texto. Emissão e alteração de escopo escrevem `motivos`. A quota admin é contagem por D, com limite dois. R1, cartão, ação, receivers, vigia e foto leem o estado. `aberta` significa `fechada_em is None`. R1 elege o maior instante de fecho e desempata pelo maior PK, entre as D cujo container é aquele Ch. `app/chamados/catalogo/motor.py:19`, `app/chamados/models.py:247`, `app/chamados/models.py:1179`, `app/chamados/models.py:2115`, `app/chamados/models.py:2344`, `app/chamados/models.py:2541`, `app/chamados/models.py:2588`, `app/chamados/models.py:2694`, `app/chamados/services/disputa_emissao.py:550`, `app/chamados/services/disputa_emissao.py:1150`, `app/chamados/services/fio.py:160`, `app/chamados/services/fio.py:350`, `app/chamados/services/acoes_disputa.py:278`, `app/chamados/services/painel.py:65`, `app/chamados/signals.py:137`, `app/chamados/services/vigia_fio.py:743`, `app/chamados/management/commands/reparar_passivo_desligamento.py:25`. |
| **Pedido, conversa e trilha admin** — `chamado_id`, `motivo_reabertura`, `justificativa_admin`, autor, `motivo`, `pergunta`, `tipo_resposta`, `opcoes`, `conversa`, `data_evento` | Formulário fornece os valores do POST e o fio confere o Ch do cadastro. A ação lê o motivo de catálogo e exige ao menos 20 caracteres de justificativa. Na reabertura do Ch, a justificativa é o motivo textual assinado. A pergunta nasce como `escolha`, com duas opções. `gravar_dia_do_fato` atribui a data no nascimento e nas mudanças de costura. `abrir` fornece dia do turno e `abrir_conversa` fornece dia civil local da abertura. C6 discrimina por `conversa`, histórico exibe a data gravada, e o gate de Ch a usa diretamente para consultar competência. A nota e a auditoria são escritas pelas respectivas portas e lidas pelo histórico. `app/templates/chamados/partials/modal_fio.html:429`, `app/chamados/services/fio.py:697`, `app/chamados/services/fio.py:950`, `app/chamados/services/acoes_disputa.py:255`, `app/chamados/services/acoes_disputa.py:288`, `app/chamados/services/acoes_disputa.py:294`, `app/chamados/services/acoes_disputa.py:306`, `app/chamados/models.py:3252`, `app/chamados/models.py:3263`, `app/chamados/juizes.py:339`, `app/chamados/models.py:423`, `app/chamados/services/nota.py:75`, `app/chamados/services/historico.py:81`, `app/chamados/services/historico.py:102`. |
| **Validação, resposta, atos e recusa** — `validada_em`, `validada_por_id`, `respondida_em`, `resposta_colab`, `decisoes`, `ato_em`, `ato_por`, `ato_texto`, `ato_motivo`, `SILENCIO`, `resposta=None`, `par_ato_coluna` | Validação, resposta, carimbo com resposta e portas de correção ou ressurreição mantêm a projeção. `DecisaoPergunta.registrar` persiste os atos. A composta lê os instantes do ato vigente e o texto da projeção. C21 exige instante e texto após trim. C6, seleção SQL, tarefa e histórico consomem essa leitura ou sua face SQL. A comparação de presença e a de instantes são lidas por `carimbar` e materialização. Instantes são comparados diretamente. A projeção temporal inclui o ato exatamente em `agora`; atos posteriores ficam fora. `resposta=None` significa só carimbo. Na c10, a exceção de presença é específica dessa chamada com via desligamento. A recusa fica em memória. `SILENCIO` grava o instante do carimbo e só é emitido para a muda nesse ramo. `app/chamados/services/validacao.py:171`, `app/chamados/services/validacao.py:310`, `app/chamados/services/disputa_emissao.py:1551`, `app/chamados/models.py:1857`, `app/chamados/models.py:3602`, `app/chamados/models.py:3656`, `app/chamados/models.py:3680`, `app/chamados/models.py:3904`, `app/chamados/models.py:4839`, `app/chamados/models.py:4850`, `app/chamados/models.py:4861`, `app/chamados/models.py:5006`, `app/chamados/juizes.py:1483`, `app/chamados/juizes.py:1528`, `app/chamados/services/materializacao.py:1137`, `app/chamados/services/tarefa_do_dia.py:418`, `app/chamados/services/historico.py:99`, `app/colaboradores/services/desligamento.py:249`. |
| **Carimbo e via** — `materializada_em`, `materializada_por_id`, `via_resolucao`, `VIA_DESLIGAMENTO`, `FECHOU_DESLIGAMENTO` | `_escrever_carimbo` atribui os três campos. As portas de carimbo, identidade, descarimbo e lote persistem ou limpam. A via também tem escritas específicas no espelho e na relavra. Cascata e `DisputaSupervisao.fechar` chamam `fechar_por_desligamento`, que usa a porta de carimbo. O mesmo literal `desligamento` nomeia a via de P e o motivo de fecho de D em campos distintos. C6, face SQL, ressurreição, lastro, receivers, cartão, histórico, materialização e foto leem a via ou o carimbo. O carimbo é um instante, e sua presença isolada segue insuficiente para julgar vitalidade. `app/chamados/models.py:1681`, `app/chamados/models.py:2074`, `app/chamados/models.py:2318`, `app/chamados/models.py:2964`, `app/chamados/models.py:3529`, `app/chamados/models.py:3596`, `app/chamados/models.py:3700`, `app/chamados/models.py:3753`, `app/chamados/models.py:3775`, `app/chamados/models.py:3854`, `app/chamados/models.py:3863`, `app/chamados/models.py:3968`, `app/chamados/juizes.py:732`, `app/chamados/juizes.py:1521`, `app/chamados/services/relavra_via.py:118`, `app/chamados/services/acoes_chamado.py:423`, `app/chamados/services/historico.py:118`, `app/chamados/services/materializacao.py:885`, `app/chamados/signals.py:244`, `app/chamados/management/commands/reparar_passivo_desligamento.py:29`, `app/colaboradores/services/desligamento.py:247`. |

O inventário de vitalidade tem lista fechada própria no código. A exaustividade dos usos genéricos de `nome`, `situacao` e FKs em templates, migrações históricas e consumidores externos fica **[nao verificado]**. `app/chamados/tests/test_contract_leitores_vitalidade.py:362`.

## 2 e 5. Bloqueios do ver1, mordida e classes recorrentes

| Veredito | Evidência |
|---|---|
| **SEM ACHADO — vínculo do ver1 curado** | O executor adquire C e veta com o cadastro retornado antes de entrar no fechamento ou criação da escala. Reconstituir o trecho anterior ou trocar o argumento pelo cadastro velho produz `ValueError not raised`. O teste anterior continua exigindo C antes do primeiro `UPDATE`. `app/colaboradores/services/vinculo.py:174`, `app/colaboradores/services/vinculo.py:211`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:466`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:491`. |
| **SEM ACHADO — inversão da reabertura do ver1 curada no cenário conhecido** | O conjunto inclui o irmão vivo e os dois donos legados de P. A trava pega C por PK, recalcula, pega D/Ch/P por PK e recusa crescimento. A ação relê Ch e D antes de R1. Em memória, o trecho anterior adquiriu `C20, D201, Ch101, Ch102, C10, D202, P302`. O RED falha no primeiro par de aquisições e exige que a recusa desfaça a migração sem reabrir D, criar conversa ou anexar nota. `app/chamados/services/disputa_emissao.py:977`, `app/chamados/services/disputa_emissao.py:1025`, `app/chamados/services/acoes_disputa.py:273`, `app/chamados/services/acoes_disputa.py:287`, `app/chamados/services/fio.py:2449`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:273`. |
| **SEM ACHADO — classe exata do fecho do ver1 curada** | Com validação desfeita, coluna preenchida e sem divergência entre instantes vigentes, a c10 encerra a muda e a respondida. Restaurar a guarda de presença mata os dois subcasos com `par_ato_coluna` e Ch aberto. O teste confere via, instante, autor, resposta e projeção preservadas, morte pelo C6 e `SILENCIO` só na muda. `app/chamados/models.py:3680`, `app/chamados/tests/test_desligado_c10_sem_banco.py:128`, `app/chamados/tests/test_desligado_c10_sem_banco.py:138`. |
| **BLOQUEIA — liquidação ainda incompleta com divergência real de instante** | Alterei somente o instante do ato real de resposta na fixture, em memória, em um minuto. A pergunta continuou viva e entrou na lista residual, o comparador recusou, e o teste reproduziu Ch aberto. A cascata segue após `False` e a efetivação devolve o veredito. A guarda de instante já existia e continua aplicável. O achado é que o ato pode concluir com o alvo vivo, cuja liquidação é exigida pelo corte. Estoque dessa classe **[nao verificado]**. `app/chamados/tests/test_desligado_c10_sem_banco.py:106`, `app/chamados/tests/test_desligado_c10_sem_banco.py:130`, `app/chamados/tests/test_desligado_c10_sem_banco.py:138`, `app/chamados/models.py:3682`, `app/chamados/models.py:4871`, `app/colaboradores/services/desligamento.py:247`, `app/colaboradores/services/desligamento.py:261`, `app/colaboradores/services/desligamento.py:189`, `app/docs/PROMPTS.md:3166`. |
| **BLOQUEIA — outro caminho herdado de liquidação incompleta** | A cascata seleciona D pelo dono desligado. O gate do Ch também vê P estrangeira pelo destino. Se a P estiver viva em competência aberta e a D estrangeira ficar fora da seleção, o gate pode recusar. A alternativa é buscada no dono de Ch e a costura exige igualdade de dono. O teste de trava tem a relação estrangeira como fixture, e este desfecho decorre do fonte. Execução ORM e ocorrência em produção **[nao verificado]**. `app/colaboradores/services/desligamento.py:212`, `app/colaboradores/services/desligamento.py:261`, `app/chamados/models.py:401`, `app/chamados/models.py:423`, `app/chamados/models.py:449`, `app/chamados/models.py:490`, `app/chamados/juizes.py:2452`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:180`. |
| **SEM ACHADO de juiz ou escritor novo. FILA de duplicações herdadas** | Veto do vínculo delega a `esta_desligado`, R1 é compartilhado com o cartão e o fecho usa a mesma autoridade de trava. Os dois caminhos de `SILENCIO` montam sua própria lista e payload, mas persistem pelo mesmo `registrar`. Há leitores antigos de `situacao` crua e duas portas de encerramento de vigência com a mesma guarda. Na reabertura terminal, a ressurreição pode limpar os campos de D via sistema e a ação admin limpá-los de novo sobre a instância anterior, com uma só quota. `app/core/juizes.py:283`, `app/core/juizes.py:298`, `app/chamados/services/fio.py:160`, `app/chamados/models.py:2323`, `app/colaboradores/services/desligamento.py:249`, `app/chamados/models.py:5006`, `app/colaboradores/views.py:1477`, `app/colaboradores/services/vinculo.py:641`, `app/colaboradores/services/vinculo.py:826`, `app/chamados/models.py:1865`, `app/chamados/services/acoes_disputa.py:294`. |
| **FILA — relógio, campo com dois usos e captura de exceção** | A efetivação captura um instante para a trilha, enquanto o residual pode ler o dia dentro do C6 e cada carimbo lê `now()`. A conversa admin lê `localdate()` no nascimento. O gate de Ch ainda passa `data_evento` cru à competência, inclusive quando o campo é dia civil de conversa. Os fallbacks do C6 registram e seguem, e os pushes admin são best-effort. O delta amplia o alcance do `except` de realocação para `ValueError` e `TipoEscala.DoesNotExist` de todo o executor. Esse caminho devolve falha à UI e o `atomic` do executor já recebeu a exceção. Incidente concreto na virada ou erro interno mascarado em execução **[nao verificado]**. `app/colaboradores/services/desligamento.py:171`, `app/colaboradores/services/desligamento.py:280`, `app/chamados/juizes.py:642`, `app/chamados/juizes.py:1575`, `app/chamados/juizes.py:1597`, `app/chamados/models.py:3638`, `app/chamados/models.py:3270`, `app/chamados/models.py:423`, `app/chamados/services/acoes_disputa.py:318`, `app/escala/regua_defesa.py:317`, `app/colaboradores/services/vinculo.py:162`, `app/escala/views.py:510`. |
| **FILA — limites dos selos** | Passaram em memória os mutantes que deixam de passar `erro=ValueError` na ação admin e que ignoram a divergência de instante apenas no carimbo puro. Os respectivos REDs cobrem a ordem e a presença, e deixam passar essas duas mudanças. B5 também aceita forçar o `em_disputa` do JSON a `False` com a variável local intacta, embora morda a lista vazia ou invertida. C12 morde deduplicar duas ocorrências na mesma linha e omitir o diagnóstico de escritor ausente. `app/chamados/tests/test_e1_fila_v2_2_trava.py:225`, `app/chamados/tests/test_desligado_c10_sem_banco.py:102`, `app/chamados/models.py:3682`, `app/chamados/tests/test_desligado_c6_portas.py:218`, `app/api/views.py:820`, `app/api/views_core.py:814`, `app/chamados/tests/test_desligado_c6_c12.py:55`, `app/chamados/tests/test_desligado_c6_c12.py:60`. |
| **SEM ACHADO — teto do relógio** | O censo atual deu **41**, exatamente o teto. Repor a segunda leitura em `julgar_desligamento` deu **42** e **2 > 1** no sítio. A medição histórica oficial da base fica **[nao verificado]**. `app/colaboradores/services/desligamento.py:47`, `app/ponto/tests/test_cadastro_futuro_c5e.py:346`, `app/ponto/tests/test_cadastro_futuro_c5e.py:599`. |
| **BLOQUEIA — pré-requisito do passivo e certificação da obra inteira** | O corte exige reparo pela porta com reversão. O comando ainda recusa os dois atos. A declaração em `config/crons.py` dá a casa exigida pelo selo, e a regra do construtor protege esse arqu

[truncado em 20000 de 26199 caracteres]

## 29/11 08:00 · sessao 8d4f21594fef · - · - · origem=Ronald (tmux)

**SEM ACHADO — bloqueio de ordem da reabertura administrativa curado.** O fecho transitivo inclui o irmão vivo, seu fio e os dois donos legados de cada pergunta. A chamada adquire C em ordem de PK, recalcula o universo, trava D/Ch/P e recusa crescimento. Passei os 16 testes em memória. A função pré-c10 reconstituída pelo diff derrubou o RED em `:274`, com C10 depois de D201/Ch101/Ch102. A execução PostgreSQL fica [nao verificado]. `app/chamados/services/disputa_emissao.py:963,977,1025,1042`, `app/chamados/models.py:3133,3143,3156,3160`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:225,274`.

**FILA — o RED da reabertura cobre ordem, não o contrato da recusa por mudança do universo.** Retirei `erro=ValueError` em memória e o RED continuou verde. Os testes de crescimento do helper consultam o tipo padrão e o RED da ação não injeta crescimento. `app/chamados/services/acoes_disputa.py:273,301`, `app/chamados/services/disputa_emissao.py:1023`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:225,308,324`.

**FILA — escopo ampliado do tratamento de exceção na realocação.** O `except` existente agora traduz `ValueError`/`TipoEscala.DoesNotExist` de todo `executar_vinculo` em recusa e mensagem, inclusive se a exceção vier de defeito interno. O `atomic` do executor já desenrola antes de a casca tratar a exceção. Defeito concreto disparando a captura [nao verificado]. `app/escala/regua_defesa.py:317`, `app/colaboradores/services/vinculo.py:162`, `app/escala/views.py:453,505`.

**BLOQUEIA — fechamento geral ainda permite devolver desligamento com chamado vivo quando diverge o instante da resposta.** Rodei o corpo c10 do RED com a coluna `respondida_em` um minuto anterior ao ato real. O C6 continuou dando a pergunta por viva, mas `carimbar` devolveu `par_ato_coluna`; o chamado continuou `aberto`. Repeti removendo a projeção da validação, com par de presença `(False, False)`, e reproduzi a falha. O c10 cura o caso preciso de presença da validação desfeita; a guarda independente da resposta mantém outro caminho para o mesmo resultado vedado pelo corte. Estoque e ocorrência ORM [nao verificado]. `app/chamados/tests/test_desligado_c10_sem_banco.py:103,128,138`, `app/chamados/models.py:3680,4861`, `app/colaboradores/services/desligamento.py:171,189,247,261`, `app/docs/PROMPTS.md:3166`.

A entrada real da reabertura passa por permissões e consultas simples. O modal carimba leitura prévia apenas em `FollowupChamado`. A pergunta nova nasce sob C já travado da disputa e a rotina agendada para becos é `on_commit`. Um cadastro ausente faria o helper devolver `None`, mas a entrada exige chamado com FK protegida de colaborador, e `refresh_from_db()` precede a escrita. Desaparecimento no intervalo, volume do fecho e latência em produção [nao verificado]. `app/chamados/views.py:690,900,912,983`, `app/chamados/services/fio.py:697,720`, `app/chamados/services/nota.py:126`, `app/config/settings/saas.py:83`, `app/config/settings/prod.py:9`, `app/chamados/models.py:50,3315,3483`, `app/chamados/signals.py:239,267`, `app/chamados/services/disputa_emissao.py:1042`, `app/chamados/services/acoes_disputa.py:277`.

## 29/11 08:00 · sessao 362c6c49c7e7 · - · - · origem=Ronald (tmux)

**SEM ACHADO nos três REDs c10 para os casos do ver1.** Rodei 134 testes sem banco, incluindo os três REDs. Em memória, os três mutantes falharam pelo oráculo esperado: [nao verificado]

- Usar o cadastro antigo no veto permite a execução e falha por ausência do `ValueError`. `app/colaboradores/services/vinculo.py:174`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:491`.
- Voltar à trava limitada coloca C20, D201 e Ch101/102 antes de C10, e o teste acusa a ordem. `app/chamados/services/acoes_disputa.py:273`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:274`.
- Restaurar a guarda de presença ato/coluna para carimbo puro deixa o chamado aberto com `par_ato_coluna`, com pergunta muda e respondida. Remover só a comparação de instantes sobrevive a esse RED, que exercita `(False, True)`. Os REDs gerais do carimbo exigem a comparação. `app/chamados/models.py:3680`, `app/chamados/tests/test_desligado_c10_sem_banco.py:130`, `app/chamados/tests/test_desligado_c10_sem_banco.py:138`, `app/chamados/tests/test_e4c_f5_c4_red.py:90`, `app/chamados/tests/test_e4c_f5_c4_red.py:123`.

| Ajuste c9 | Veredito |
|---|---|
| `test_e1_fila_v2_2_trava` | **SEM ACHADO.** O dublê continua registrando a ordem quando a consulta é avaliada. Cobertura de dono estrangeiro, fecho relacional, crescimento e conferência final continua ativa. `app/chamados/tests/test_e1_fila_v2_2_trava.py:89`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:304`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:351`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:437`. |
| `test_e1_volta2` | **SEM ACHADO.** Aceitar a atribuição do cadastro preserva o requisito de primeira instrução no `atomic` e de primeira aquisição só C. Mutantes de gravação prévia e D na primeira aquisição falharam. `app/chamados/tests/test_e1_volta2.py:177`, `app/chamados/tests/test_e1_volta2.py:188`, `app/chamados/tests/test_e1_volta2.py:197`. |
| `test_e4b_c4_orm` | **SEM ACHADO na leitura.** O veredito da fixture aciona o receiver que agenda a retomada. O oráculo exige o callback identificado, a fila restaurada e a foto inicial. Execução ORM **[nao verificado]**. `app/chamados/tests/test_e4b_c4_orm.py:215`, `app/chamados/tests/test_e4b_c4_orm.py:231`, `app/chamados/signals.py:137`. |
| `test_e4b_c4v7_memoria` | **SEM ACHADO.** Os casos ordinários continuam exigindo rollback sem retomada, dois DML sob captura no caso aceito e remoção da sentinela de C na recusa do lote. `app/chamados/tests/test_e4b_c4v7_memoria.py:158`, `app/chamados/tests/test_e4b_c4v7_memoria.py:201`, `app/chamados/tests/test_e4b_c4v7_memoria.py:273`. |
| `test_o168_fechadores_fora_do_gate` | **SEM ACHADO no selo nominal.** Nove testes passaram com a classe-base trocada em memória. Sítio novo e chamada a mais continuam acusados. A sequência P/D antes de Ch é propriedade do executor. `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:26`, `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171`, `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:221`, `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:274`, `app/colaboradores/services/desligamento.py:238`. |
| `test_reconciliar_pergunta_a_premissa` | **SEM ACHADO na leitura.** `colaborador_id` abastece a guarda de cascata e a dupla de oráculos continua exigindo recusa com trilha e sem nota no furo e fecho com nota no marco aceso. Execução ORM **[nao verificado]**. `app/chamados/signals.py:29`, `app/chamados/tests/test_reconciliar_pergunta_a_premissa.py:268`, `app/chamados/tests/test_reconciliar_pergunta_a_premissa.py:278`, `app/chamados/tests/test_reconciliar_pergunta_a_premissa.py:293`. |
| `test_cadastro_futuro_*` | **SEM ACHADO nos ajustes verificados.** C3 mantém propagação e rollback, C5e mede o mesmo dia e uma leitura com regeneração, e `sem_banco` mantém C antes de UPDATE. Dos 66 testes complementares, 64 passaram e dois falharam no dublê por falta de `django.db.models.Q`. Os dois erros se repetiram com o `setUp` pré-c10 reconstruído pelo diff. `app/ponto/tests/test_cadastro_futuro_c3.py:118`, `app/ponto/tests/test_cadastro_futuro_c5e.py:82`, `app/ponto/tests/test_cadastro_futuro_c5e.py:97`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:456`, `app/ponto/tests/test_cadastro_futuro_c5.py:224`, `app/ponto/tests/test_cadastro_futuro_c5.py:245`, `app/ponto/portas/celula.py:862`. |

- **SEM ACHADO no teto.** O censo atual iguala a tabela de 41 leituras. Reintroduzir `timezone.localdate()` no default da demissão produz 42, com `julgar_desligamento: 2 > teto 1`. A reprodução histórica independente por hash está **[nao verificado]**. `app/ponto/tests/test_cadastro_futuro_c5e.py:335`, `app/ponto/tests/test_cadastro_futuro_c5e.py:346`, `app/ponto/tests/test_cadastro_futuro_c5e.py:382`, `app/ponto/tests/test_cadastro_futuro_c5e.py:599`, `app/colaboradores/services/desligamento.py:47`.
- **FILA no B5.** Confirmei que publicar `em_disputa: False` nos dois JSONs passa o selo. Lista sempre vazia e lista invertida o fazem falhar. Os dois kernels da cópia publicam o resultado correto. `app/chamados/tests/test_desligado_c6_portas.py:218`, `app/api/views.py:820`, `app/api/views_core.py:814`.
- **SEM ACHADO no C12.** Os casos de duas chamadas na mesma linha e escritor nominal ausente passaram. Deduplicar por linha e omitir a verificação de ausência eliminam os diagnósticos esperados. `app/chamados/tests/test_desligado_c6_c12.py:42`, `app/chamados/tests/test_desligado_c6_c12.py:55`, `app/chamados/tests/test_desligado_c6_c12.py:60`, `app/chamados/tests/e4b_c12_ast.py:104`, `app/chamados/tests/e4b_c12_ast.py:239`.
- **FILA na recusa do repasse.** Os oito casos vizinhos dão 13 erros de importação crus. Passam todos com o módulo isolado em memória e o corpo real de `esta_desligado`. A carga que causa o erro está fora do delta c10. `app/chamados/tests/test_e1_fila_v2_2_recusa.py:96`, `app/chamados/tests/test_e1_fila_v2_2_recusa.py:116`, `app/chamados/services/disputa_emissao.py:1067`, `app/colaboradores/services/desligamento.py:17`.
- **FILA no relógio e no `except` da realocação.** O POST sintetizado usa dia civil local da borda, o juiz lê `date.today()` para o piso e o executor lê o dia local novamente. A nota do aviso antigo faz outra leitura. O delta amplia o bloco protegido para capturar `ValueError` e `TipoEscala.DoesNotExist` do executor, incluindo falhas dessa classe além do veto. A operação volta com erro e o executor tem `atomic` externo. `app/escala/regua_defesa.py:315`, `app/escala/regua_defesa.py:322`, `app/escala/regua_defesa.py:338`, `app/colaboradores/services/vinculo.py:85`, `app/colaboradores/services/vinculo.py:162`, `app/colaboradores/services/vinculo.py:191`.

## 29/11 07:58 · sessao a7e7e0e01d0f · - · - · origem=Ronald (tmux)

- **SEM ACHADO no caso exato do ver1.** A c10 fecha as duas variantes de pergunta com validação desfeita e coluna preservada. Rodei o RED sem banco e ele passou. Restaurar a guarda antiga em memória deixou o chamado aberto nos dois subcasos, com `par_ato_coluna`. O RED confere via, instante e autor, preservação da resposta e da validação projetada, morte pelo C6 e `SILENCIO` só para a muda. `app/chamados/models.py:3680`, `app/chamados/tests/test_desligado_c10_sem_banco.py:130`, `app/chamados/tests/test_desligado_c10_sem_banco.py:138`.
- **BLOQUEIA a liquidação integral no caso de instantes divergentes.** Alterei em memória só o instante do ato real de resposta para um minuto antes da coluna. A pergunta continua viva e selecionada, mas a guarda antiga de divergência ainda recusa o carimbo. A cascata segue, o chamado fica aberto e o desligamento retorna o veredito. A divergência já era recusada na c9, pela linha de contexto do diff. Estoque e execução ORM [nao verificado]. `app/chamados/tests/test_desligado_c10_sem_banco.py:106`, `app/chamados/tests/test_desligado_c10_sem_banco.py:138`, `app/chamados/models.py:3682`, `app/chamados/models.py:4871`, `app/colaboradores/services/desligamento.py:247`, `app/colaboradores/services/desligamento.py:261`, `app/colaboradores/services/desligamento.py:189`, `app/docs/PROMPTS.md:3166`.
- **BLOQUEIA a liquidação integral com fio estrangeiro legado.** A cascata busca D do colaborador desligado. O gate do chamado também vê P estrangeira pelo destino. Se a P for viva e a competência aberta, o gate só procura alternativa do dono do chamado, e a costura recusa a diferença de dono. O caminho é herdado e a fixture confirma que o código modela esse legado. Estoque e execução ORM [nao verificado]. `app/colaboradores/services/desligamento.py:212`, `app/chamados/models.py:401`, `app/chamados/models.py:423`, `app/chamados/models.py:449`, `app/chamados/models.py:490`, `app/chamados/juizes.py:2455`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:180`.
- **FILA no limite da mordida.** O novo RED passou com mutante em memória que apaga o comparador de instantes somente para o desligamento puro. A fixture usa instantes iguais ou ausentes, e `DecisaoPergunta.registrar`, SQL e transação são dublados. `app/chamados/tests/test_desligado_c10_sem_banco.py:43`, `app/chamados/tests/test_desligado_c10_sem_banco.py:66`, `app/chamados/tests/test_desligado_c10_sem_banco.py:102`, `app/chamados/tests/test_desligado_c10_sem_banco.py:110`.
- **FILA de relógio e composição herdados.** C6 residual pode ler dia e instante da casa, e cada carimbo lê `now()` na porta. O instante da efetivação já capturado serve à trilha. A composição de `SILENCIO` existe nos dois chamadores e ambos persistem pelo mesmo `registrar`. `app/chamados/juizes.py:642`, `app/chamados/juizes.py:1575`, `app/chamados/models.py:3538`, `app/chamados/models.py:3638`, `app/colaboradores/services/desligamento.py:171`, `app/colaboradores/services/desligamento.py:186`, `app/chamados/models.py:2323`, `app/colaboradores/services/desligamento.py:249`, `app/chamados/models.py:5006`.

## 29/11 07:54 · sessao 9bfbd8237c4e · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

Implementei as três correções sobre a base `eb686faba845575bd2ee55cceb758ed8654cdc10`. Os três REDs falharam no HEAD e com os mutantes em memória. Na cópia corrigida, passaram no recorte de **151 testes sem banco**. [RED do vínculo](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/ponto/tests/test_cadastro_futuro_sem_banco.py:480), [RED da reabertura](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/chamados/tests/test_e1_fila_v2_2_trava.py:225), [RED do fecho](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/chamados/tests/test_desligado_c10_sem_banco.py:39).

### Diff por arquivo

| Arquivo | Alteração |
|---|---|
| `colaboradores/services/vinculo.py:52,174` | `julgar_vinculo` e `executar_vinculo` compartilham o veto que consulta `esta_desligado`. O executor entrega ao veto o cadastro devolvido por C antes da primeira escrita. |
| `escala/regua_defesa.py:317` | A realocação devolve a recusa do executor pelo contrato existente `(ok, mensagem)`. |
| `chamados/services/acoes_disputa.py:267` | A ação trava o fio antes de eleger a disputa por R1. O cadastro sob C decide LU-12. Com pai ativo e vivo, a ação reabre a disputa eleita. A recusa pelo irmão vivo continua desfazendo a migração e a nota pelo savepoint. |
| `chamados/services/disputa_emissao.py:963,1011` | A reabertura reutiliza o fecho relacional do repasse, que inclui o fio do irmão e seus donos legados. O fecho trava um superconjunto do que uma reabertura individual pode escrever. A ação usa sua recusa de negócio existente se o conjunto crescer. |
| `chamados/models.py:3529,3680` | O carimbo puro de desligamento segue o C6 quando `validada_em` ainda aponta para um ato desfeito. Preserva a resposta e a projeção de validação. A guarda de divergência entre instantes continua aplicada. |
| `ponto/tests/test_cadastro_futuro_sem_banco.py:480` | RED do vínculo com cadastro anterior ativo e cadastro travado desligado. |
| `chamados/tests/test_e1_fila_v2_2_trava.py:225` | RED da ordem de aquisição com pergunta estrangeira ligada só ao irmão vivo. |
| `chamados/tests/test_desligado_c10_sem_banco.py:39` | RED da cascata com disputa já fechada, nos casos de pergunta muda e respondida. |

### RED-CERTO

Cada alvo abaixo pode ser executado individualmente com o mesmo prefixo.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_cadastro_futuro_sem_banco.EventosFuturosTest.test_executar_vinculo_recusa_cadastro_desligado_lido_sob_c \
  chamados.tests.test_e1_fila_v2_2_trava.ReaberturaAdminSemBancoTest.test_reabertura_trava_dono_do_fio_do_irmao_antes_de_d_ch_p \
  chamados.tests.test_desligado_c10_sem_banco.FechoDesligamentoSemBancoTest.test_ato_desfeito_nao_deixa_alvo_vivo_no_desligamento
```

1. **Vínculo.** No HEAD, o teste falhou com `ValueError not raised`. O mutante passa o cadastro antigo do chamador ao veto, embora C devolva o cadastro desligado. Reproduziu a mesma falha. `colaboradores/services/vinculo.py:174`, `ponto/tests/test_cadastro_futuro_sem_banco.py:491`.
2. **Reabertura.** No HEAD, a sequência observada começou em C20, D201, Ch101, Ch102 e só então C10. O mutante substitui o fecho compartilhado pela trava do dono do cartão, das disputas próprias e dos chamados do seu universo, deixando C10 para a migração. Reproduziu a mesma inversão. `chamados/services/acoes_disputa.py:273`, `chamados/services/fio.py:2449`, `chamados/tests/test_e1_fila_v2_2_trava.py:274`.
3. **Fecho.** No HEAD, C6 deu a pergunta por viva, mas `carimbar` devolveu `par_ato_coluna` e o chamado ficou `aberto` nos dois subcasos. O mutante restaura a guarda de presença ato/coluna para o carimbo puro de desligamento. Reproduziu as duas falhas. A cura fecha o chamado e registra `SILENCIO` somente para a pergunta muda. `chamados/models.py:3680`, `chamados/tests/test_desligado_c10_sem_banco.py:128`, `chamados/tests/test_desligado_c10_sem_banco.py:138`.

### Escritores e leitores

| Campos | Escrita e leitura |
|---|---|
| `situacao`, `data_demissao`, `nome` | A efetivação e a reativação gravam situação e demissão. C devolve a situação e `esta_desligado` a julga. O veto usa nome e data na mensagem. `colaboradores/services/desligamento.py:29,150,295`, `chamados/models.py:3133`, `colaboradores/services/vinculo.py:52`. |
| `ativa`, `data_inicio`, `data_fim`, `tipo_escala`, `posto`, `data_ancora_colaborador` | `executar_vinculo` cria ou atualiza a escala e `fechar_vigencia` encerra a anterior. `julgar_vinculo` lê a proposta vigente e `vinculo_do_dia` lê a vigência. `colaboradores/services/vinculo.py:94,265,284,580`, `escala/alimentacao.py:228`. |
| `colaborador_id`, `disputa_id`, `chamado_id`, `chamado_destino_id` | Emissão, nascimento e reapontamento escrevem as relações. O fecho compartilhado lê os donos, o container e o destino. `chamados/services/disputa_emissao.py:603,963`, `chamados/models.py:3263`, `chamados/services/fio.py:964`. |
| `fechada_em`, `fechada_por_id`, `motivo_fechamento`, `resolucao`, `reaberturas_admin`, `motivos` | `fechar` grava o fecho. `reabrir_admin` limpa o fecho e escreve quota e motivos. R1 lê `fechada_em` e PK. A ação lê o estado aberto das disputas cujo container é o pai. `chamados/models.py:2344,2541`, `chamados/services/fio.py:160`, `chamados/services/acoes_disputa.py:278`. |
| `validada_em`, `validada_por_id`, `respondida_em`, `resposta_colab`, decisões e `SILENCIO` | Validação e resposta escrevem suas projeções pelas portas existentes. `DecisaoPergunta.registrar` grava os atos e o `SILENCIO` da cascata. A seleção lê a face SQL da validação pelo ato. A leitura residual usa a composta, C6 e C21. `chamados/services/validacao.py:164,310`, `chamados/services/disputa_emissao.py:1551`, `chamados/models.py:4839,4967`, `colaboradores/services/desligamento.py:196,249,268`. |
| `materializada_em`, `materializada_por_id`, `via_resolucao`, estado do chamado e notas | `carimbar` grava instante, autor e via. C6, receivers e histórico leem o carimbo. `encerrar` passa pelo gate do fio antes de `_gravar_estado`. A porta de notas grava o registro lido pelo histórico. `chamados/models.py:469,1897,3596`, `chamados/juizes.py:1521`, `chamados/signals.py:244`, `chamados/services/nota.py:75`, `chamados/services/historico.py:81,118`. |

Oito arquivos compilam em memória. O diff tem zero linhas `except` acrescentadas e zero caminhos protegidos. O recorte adicional de recusa do repasse apresentou os mesmos 13 erros de importação de `django.db` no HEAD e na cópia. Seus oito testes passaram isolando a importação em memória com o corpo real de `esta_desligado`. [Recorte de recusa](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/chamados/tests/test_e1_fila_v2_2_recusa.py:116), [juiz](/home/ronald/wt-codex-desligado-porta-do-chamado-170518/app/colaboradores/services/desligamento.py:29). [nao verificado]

ORM, SQL executado, concorrência PostgreSQL, produção e certificação pelo Code e pelo Opus **[nao verificado]**.

**Perguntas de lei — 0.**

## 29/11 07:48 · sessao 1d2a33329b3f · - · - · origem=Ronald (tmux)

Enviei o reprodutor em memória ao agente principal. Ele executa os corpos de produção do HEAD e da cópia sem usar banco. `chamados/models.py:3529`, `chamados/models.py:3602`, `chamados/juizes.py:1506`.

## 29/11 07:47 · sessao 1d2a33329b3f · - · - · origem=Ronald (tmux)

A seleção já consulta a validação pelo ato e o C6 lê a mesma sequência. No HEAD, a porta de carimbo recusava a pergunta viva porque `validada_em` ainda tinha o instante do ato devolvido. Reproduzi a recusa em memória para perguntas mudas e respondidas. `colaboradores/services/desligamento.py:196`, `chamados/models.py:3679`, `chamados/models.py:3929`, `chamados/juizes.py:1506`.

A cura que testei em memória restringe essa recusa ao carimbo que avalia o fato. A via de desligamento sem `resposta=` continua passando pelo C6, encerra nos dois casos e preserva os campos de resposta e validação e a sequência. A guarda por divergência de instantes permanece. Mutante proposto: restaurar a guarda de presença para todas as vias. ORM, fecho do alvo e produção [nao verificado]. `chamados/models.py:2959`, `chamados/models.py:3529`, `chamados/models.py:3673`, `chamados/juizes.py:1521`, `docs/PROMPTS.md:3166`.

## 29/11 07:45 · sessao 107aaec0667b · - · - · origem=Ronald (tmux)

O item 2 pode reaproveitar o fecho do repasse. Ele inclui os dois donos de cada pergunta legada, pais, destinos e chamados vivos ou encerrados. A aquisição ocorre por C em ordem de PK, seguida de D/Ch/P, com releitura e recusa se o conjunto crescer. `chamados/services/disputa_emissao.py:963`, `chamados/services/disputa_emissao.py:1011`.

O RED em memória pode usar uma pergunta de C10 ligada apenas ao irmão vivo do chamado de C20. A c9 pede C20, D e Ch antes de alcançar C10 pela migração. O oráculo exige C10 e C20 antes de D/Ch, recusa do chamado e reversão dos efeitos. O mutante restaura a aquisição inicial isolada de C20. `chamados/services/acoes_disputa.py:270`, `chamados/services/acoes_disputa.py:290`, `chamados/services/fio.py:2449`, `chamados/tests/test_e1_fila_v2_2_trava.py:110`.

O teto cobre as perguntas adicionais da migração porque o fecho de cada fato exige a mesma chave-base, que inclui `PerguntaDisputa.colaborador_id`. R1 continua elegendo a fechada e o veto de disputa própria aberta usa o chamado-container. `chamados/services/fio.py:160`, `chamados/services/fio.py:373`, `chamados/services/fio.py:1793`, `chamados/services/fio.py:2120`.

Execução dos REDs e concorrência PostgreSQL [nao verificado].

## 29/11 07:42 · sessao 602e58f01e45 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

**Veredito da cópia: BLOQUEIA.** A trava nova do vínculo vem antes do primeiro `UPDATE`, mas o executor descarta o cadastro lido sob C. Reproduzi em memória a criação de uma escala ativa quando C devolve `desligado`. A reabertura administrativa ainda tem um caminho que pede o C de outro colaborador depois de D/Ch. O reparo do passivo continua sem a porta de reversão exigida para aplicar. `app/colaboradores/services/vinculo.py:91`, `app/colaboradores/services/vinculo.py:181`, `app/colaboradores/services/vinculo.py:290`, `app/chamados/services/acoes_disputa.py:279`, `app/chamados/services/fio.py:2449`, `app/docs/PROMPTS.md:3163`, `app/chamados/management/commands/reparar_passivo_desligamento.py:149`.

Conferi a árvore fornecida contra o diff anexado e rodei **143 testes sem banco**, com mutações adicionais em memória. A cópia veio sem metadados Git, portanto a identidade do hash e a reconstrução independente da base são **[nao verificado]**. Execução ORM/PostgreSQL, estoque atual, arquivos de reversão existentes e efeitos em produção são **[nao verificado]**. `app/chamados/tests/test_desligado_c6_c12.py:42`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:393`, `app/chamados/tests/test_e4b_c4v7_memoria.py:158`, `app/ponto/tests/test_cadastro_futuro_c5e.py:599`, `app/config/settings/ci.py:6`.

## 1. Escritores, leitores e significado

O mapa abaixo cobre os campos de negócio, de auditoria e de controle alcançados pelo diff, inclusive pelas portas chamadas. A exaustividade de todos os consumidores indiretos da árvore, migrações históricas e clientes externos é **[nao verificado]**.

| Campo ou valor | Quem escreve, quem lê e qual é o contrato |
|---|---|
| `Colaborador.situacao`, `data_demissao`, `motivo_desligamento` | O cadastro nasce `ativo`. O desligamento agendado grava data e motivo, a efetivação grava também `desligado`, e a reativação volta a `ativo` e limpa a demissão. O lançamento INSS tem a escrita de `afastado` pela porta de cadastro. `esta_desligado` lê o estado gravado. A ação administrativa e o passivo perguntam a ele. O vínculo ainda lê `situacao` cru. A data é civil e o cron vence em `data_demissao <= hoje`; a Folha também usa o dia como limite de apuração. A mesma data pode ser intenção agendada ou data efetiva declarada, conforme o estado e o ato. `app/colaboradores/models.py:323`, `app/colaboradores/services/desligamento.py:29`, `app/colaboradores/services/desligamento.py:130`, `app/colaboradores/services/desligamento.py:150`, `app/colaboradores/services/desligamento.py:295`, `app/ponto/views.py:2589`, `app/colaboradores/services/vinculo.py:91`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:37`, `app/folha/export.py:1189`. |
| `LogAuditoria.acao`, `modelo`, `objeto_id`, `valor_antes`, `valor_depois`, `usuario_id`, `criado_em`, `executado_em`, `motivo_reabertura`, `autor_reabertura_id` | `_gravar_estado` fornece a transição e o motivo. `evento` junta a assinatura e persiste a linha, com `criado_em` automático. O executor fornece `executado_em` como instante ISO com offset, capturado sob C antes da cascata. `ultimas_reaberturas` escolhe a última entrada de encerrado em vivo por maior PK. O passivo escolhe por maior PK a auditoria de efetivação e compara **instantes** com `<`; igualdade protege, assim como instante indisponível. O vigia e o histórico leem a assinatura para identificação e contagem. O vigia conta o ciclo humano assinado sem comparar com a efetivação, portanto sua classe I5f e a lista de proteção do passivo têm escopos diferentes. `app/chamados/models.py:340`, `app/core/observ.py:110`, `app/core/observ.py:145`, `app/core/models.py:333`, `app/colaboradores/services/desligamento.py:171`, `app/colaboradores/services/desligamento.py:186`, `app/chamados/services/trilha_reabertura.py:5`, `app/chamados/management/commands/reparar_passivo_desligamento.py:61`, `app/chamados/management/commands/auditar_invariantes_chamados.py:673`, `app/chamados/services/historico.py:87`. |
| `ChamadoColaborador.status_local`, `via_encerramento`, `resolvido_em`, `atualizado_em`, `urgencia`, `urgencia_original` | `criar` escreve o estado inicial e `_gravar_estado` escreve transições, via e carimbos. O rebaixamento mantém a urgência original, a reabertura a restaura, e as portas de urgência e de outros campos também atualizam `atualizado_em`, que é `auto_now`. `resolvido_em` é o instante da saída de vivo, preservado de `resolvido` para `fechado`, e limpo ao voltar a vivo. Leem motor, gates, trava, painel, histórico, vigia, cascata e foto. `VIVOS` inclui `registrado`; `NAO_FECHADOS` acrescenta `resolvido`; a cascata ainda exclui `via_encerramento='competencia_trancada'`. `app/chamados/models.py:80`, `app/chamados/models.py:274`, `app/chamados/models.py:288`, `app/chamados/models.py:520`, `app/chamados/models.py:574`, `app/chamados/models.py:1179`, `app/chamados/catalogo/motor.py:24`, `app/chamados/services/painel.py:65`, `app/chamados/services/painel.py:155`, `app/chamados/services/historico.py:87`, `app/colaboradores/services/desligamento.py:208`, `app/chamados/management/commands/reparar_passivo_desligamento.py:25`. |
| `DisputaSupervisao.fechada_em`, `fechada_por_id`, `motivo_fechamento`, `resolucao`, `reaberturas_admin`, `motivos` | `fechar` escreve fecho, autor, código e texto. `reabrir_admin` e `reabrir_sistema` limpam esses quatro campos. O reparo de resolução residual também limpa `resolucao`. A quota é por disputa, começa em zero, só o ramo admin soma e o limite é dois. Emissão, repasse e remoção de motivo também escrevem `motivos`. A propriedade `aberta`, o seletor R1, o cartão, os receivers, o vigia e a foto leem esses valores. R1 ordena pelo instante de fecho e desempata pelo maior PK. Código de fecho vazio também ocorre em legado; o estado aberto é identificado por `fechada_em IS NULL`. `app/chamados/models.py:2048`, `app/chamados/models.py:2085`, `app/chamados/models.py:2114`, `app/chamados/models.py:2344`, `app/chamados/models.py:2378`, `app/chamados/models.py:2478`, `app/chamados/models.py:2553`, `app/chamados/models.py:2588`, `app/chamados/models.py:2694`, `app/chamados/services/disputa_emissao.py:550`, `app/chamados/services/disputa_emissao.py:603`, `app/chamados/services/disputa_emissao.py:1150`, `app/chamados/services/disputa_emissao.py:1387`, `app/chamados/services/fio.py:160`, `app/chamados/services/fio.py:373`, `app/chamados/signals.py:137`, `app/chamados/services/vigia_fio.py:743`, `app/chamados/management/commands/reparar_passivo_desligamento.py:28`. |
| `pk`, `colaborador_id`, `disputa_id`, `Disputa.chamado_id`, `Pergunta.chamado_destino_id`, `celula_id`, `colaboradores_travados`, `abertas` | São identidades e relações. Emissão cria D com seu colaborador e chamado-container. O nascimento de P grava D e copia o colaborador; `_nascer` e `reapontar_resolvedora` escrevem o destino, e o FK pode zerá-lo na exclusão. Nascimento e rechaveamento escrevem célula. `trava_na_ordem` produz o mapa de cadastros e a lista de pares `(D, pai)`. A ação lê essa lista para detectar uma aberta própria. O passivo percorre pai **e** destino para proteger o componente do fio. C6, fio e histórico também leem as relações. Container e destino podem ser distintos. `app/chamados/services/disputa_emissao.py:603`, `app/chamados/models.py:2028`, `app/chamados/models.py:2870`, `app/chamados/models.py:2883`, `app/chamados/models.py:3131`, `app/chamados/models.py:3162`, `app/chamados/services/fio.py:964`, `app/chamados/services/fio.py:1198`, `app/chamados/services/acoes_disputa.py:287`, `app/chamados/management/commands/reparar_passivo_desligamento.py:79`, `app/chamados/juizes.py:1523`, `app/chamados/services/historico.py:99`. |
| `data_evento`, `conversa`, `motivo`, `pergunta`, `tipo_resposta`, `opcoes`, `contexto_json.data_turno`, `entrada_timestamp` | `gravar_dia_do_fato` é o ponto de atribuição de P, chamado no nascimento, reapontamento e rechaveamento. `abrir` recebe o **dia do turno**; `abrir_conversa` grava o **dia civil local da abertura**, com `conversa=True`. A ação usa `escolha`, duas opções e o motivo validado do POST. `_dia_de_turno_da_pergunta` discrimina antes do julgamento C6 e da tranca. O histórico exibe a data gravada e a lavra a lê diretamente. Para Ch, `data_do_chamado` lê o dia pelo catálogo; o juiz de irmão vivo lê a identidade normalizada de `entrada_timestamp`. O `data_turno` e a entrada da fixture B1 reproduzem esses dois insumos. `app/chamados/services/fio.py:950`, `app/chamados/models.py:3252`, `app/chamados/models.py:3263`, `app/chamados/services/acoes_disputa.py:259`, `app/chamados/services/acoes_disputa.py:298`, `app/chamados/juizes.py:339`, `app/chamados/juizes.py:2353`, `app/chamados/catalogo/modulos.py:219`, `app/chamados/services/historico.py:102`, `app/chamados/veredito_lavrado.py:278`, `app/chamados/tests/test_desligado_c6_portas.py:65`. |
| `respondida_em`, `resposta_colab`, `validada_em`, `validada_por_id`, `decisoes`, `ato`, `ato_em`, `ato_por`, `ato_texto`, `ato_motivo`, `resposta_mantem_validacao`, `ultima_decisao_id` | Nascimento legado, porta de resposta, validação, carimbo com resposta/validação e portas de correção/ressurreição mantêm a projeção. `DecisaoPergunta.registrar` persiste a sequência. A composta lê instantes do ato e texto da projeção; C21 exige instante e texto após trim. O SQL de candidata lê a ausência de validação pelo ato, com fallback legado; a sequência ordena por `(ato_em, pk)`, enquanto a foto lê `Max(pk)` como sentinela de alteração. O `SILENCIO` usa o instante do carimbo, autor e texto da leitura do ato, e não limpa resposta ou validação. Leem C6, C7/O168, fila, tarefa, histórico, materialização e passivo. `app/chamados/models.py:3490`, `app/chamados/models.py:3654`, `app/chamados/models.py:1855`, `app/chamados/services/disputa_emissao.py:1547`, `app/chamados/services/validacao.py:171`, `app/chamados/services/validacao.py:310`, `app/chamados/models.py:3904`, `app/chamados/models.py:4706`, `app/chamados/models.py:4753`, `app/chamados/models.py:4837`, `app/chamados/models.py:4965`, `app/chamados/juizes.py:1651`, `app/chamados/models.py:2138`, `app/chamados/services/historico.py:99`, `app/colaboradores/services/desligamento.py:249`, `app/chamados/management/commands/reparar_passivo_desligamento.py:47`. |
| `materializada_em`, `materializada_por_id`, `via_resolucao`, `veredito_lavrado`, `julgado_em`, `janela_expira_em` | Carimbar e descarimbar gravam ou limpam instante, autor e via. `relavrar` também reclassifica a via derivada. `lavrar` e a porta de lote persistem o cache, alimentado também pelo backfill. C6, C7, receivers, histórico, fila e foto leem os carimbos; `esta_stale` lê o cache. `via_resolucao='desligamento'` encerra a pergunta sem testemunha de fato. `julgado_em` é instante; `janela_expira_em` é o primeiro **dia local** em que o ramo expirado vale (`<= hoje`). `app/chamados/models.py:3529`, `app/chamados/models.py:3596`, `app/chamados/models.py:3718`, `app/chamados/models.py:3813`, `app/chamados/services/relavra_via.py:118`, `app/chamados/veredito_lavrado.py:107`, `app/chamados/veredito_lavrado.py:213`, `app/chamados/veredito_lavrado.py:240`, `app/chamados/veredito_lavrado.py:254`, `app/chamados/management/commands/backfill_veredito_lavrado.py:138`, `app/chamados/juizes.py:732`, `app/chamados/juizes.py:1521`, `app/chamados/signals.py:244`, `app/chamados/services/historico.py:115`. |
| Escala `ativa`, `data_inicio`, `data_fim`, `tipo_escala`, `data_ancora_colaborador` e `hoje` | O juiz de vínculo lê e produz a proposta do formulário/chat. O executor cria ou reativa e `fechar_vigencia` grava `ativa=False` e fim. Absorção, reparo de vigência e restauração de snapshot também escrevem esses campos. Início e fim são datas inclusivas; troca em D fecha a anterior em D−1; desligamento fecha na data declarada. `ativa=False, data_fim=None` representa ausência de vigência declarada. O seletor do dia prioriza a geradora da célula e usa a vigência no fallback; UI/aceite também leem `ativa` para a escala corrente. `data_ancora_colaborador` é a fase declarada do ciclo. `hoje` é dia civil local e, neste executor, chega aos fechamentos e à regeneração. `app/colaboradores/services/vinculo.py:52`, `app/colaboradores/services/vinculo.py:144`, `app/colaboradores/services/vinculo.py:197`, `app/colaboradores/services/vinculo.py:214`, `app/colaboradores/services/vinculo.py:277`, `app/colaboradores/services/vinculo.py:647`, `app/colaboradores/services/vinculo.py:736`, `app/colaboradores/services/vinculo.py:805`, `app/colaboradores/services/vinculo.py:861`, `app/colaboradores/services/vinculo.py:1048`, `app/colaboradores/services/troca_pelo_chat.py:64`, `app/colaboradores/views.py:418`, `app/escala/alimentacao.py:205`, `app/escala/alimentacao.py:228`, `app/config/settings/base.py:94`. |
| POST, notas e JSON de batida | O formulário envia `chamado_id`, `motivo_reabertura` e `justificativa_admin`; o fio confere o chamado no cadastro e a ação exige motivo de catálogo e justificativa de pelo menos 20 caracteres. Para a assinatura do **chamado**, a ação passa a justificativa como motivo textual. A porta de notas escreve `chamado_id`, conteúdo e autoria; fio e histórico leem. Nos kernels, `em_disputa` significa retorno não nulo da porta **neste toque**; `motivos_disputa` é a lista de anomalias quando aceita e `[]` nos demais retornos, inclusive reuso. Consumidores externos **[nao verificado]**. `app/templates/chamados/partials/modal_fio.html:429`, `app/chamados/services/fio.py:697`, `app/chamados/services/acoes_disputa.py:255`, `app/chamados/services/acoes_disputa.py:291`, `app/chamados/services/nota.py:75`, `app/chamados/services/historico.py:81`, `app/api/views.py:758`, `app/api/views.py:820`, `app/api/views_core.py:752`, `app/api/views_core.py:814`, `app/ponto/services/resposta_batida.py:21`. |
| Foto v1, opções e cadastro do comando | `--dry`, `--apply` e `--reverter` são mutuamente exclusivos. A foto usa `versao=1`, `banco`, `schema`, `colaboradores`, `antes`, `depois`, nomes de modelo e PKs em texto; datas e instantes são serializados por `isoformat()`. O escritor antigo consta no diff anexado e o RED produz a mesma forma em memória. O leitor atual compara valores literais, relê os PKs alterados sob trava e ignora `elegiveis` do formato antigo. `FORA_DE_PIPELINE` fornece a declaração lida pelo B6.1/B6.2. `app/chamados/management/commands/reparar_passivo_desligamento.py:39`, `app/chamados/management/commands/reparar_passivo_desligamento.py:120`, `app/chamados/management/commands/reparar_passivo_desligamento.py:152`, `app/chamados/tests/test_desligado_porta_do_chamado.py:710`, `app/config/crons.py:769`, `app/chamados/tests/test_contract_crons.py:220`. |

## 2. Classes que já reprovaram

| Veredito | Achado |
|---|---|
| **BLOQUEIA — trava do vínculo com decisão velha** | A UI julga antes de chamar o executor. Se o desligamento vencer C nesse intervalo, o modo `direto` ainda pode criar ou reativar a escala. Reproduzi com o corpo real em memória, cadastro do chamador `ativo` e retorno de C `desligado`: `Escala vinculada`, com escala ativa. O modo `aceite` tem a recusa posterior do nascimento do chamado e o rollback, mas o direto prescinde desse passo. O mesmo caminho contém uma cópia anterior de `esta_desligado` na comparação crua. `app/colaboradores/views.py:435`, `app/colaboradores/services/vinculo.py:91`, `app/colaboradores/services/vinculo.py:169`, `app/colaboradores/services/vinculo.py:181`, `app/colaboradores/services/vinculo.py:277`, `app/colaboradores/services/vinculo.py:390`, `app/core/juizes.py:283`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:456`. |
| **BLOQUEIA — C/D/Ch/P na reabertura com fio estrangeiro legado** | A ação trava C do cartão, depois D e Ch, incluindo Ds do reverso. No ramo terminal com irmão vivo, `reabrir` chama a migração. A migração encontra perguntas costuradas no velho ou no irmão e pede o C de todos os donos, inclusive o estrangeiro, com D/Ch já adquiridos. O savepoint desfaz os efeitos da recusa depois da chamada. A inversão já ocorreu nesse ponto. A classe de pergunta estrangeira tem fixture no E1; ocorrência em produção e deadlock observado **[nao verificado]**. `app/chamados/services/acoes_disputa.py:270`, `app/chamados/services/acoes_disputa.py:279`, `app/chamados/services/acoes_disputa.py:290`, `app/chamados/models.py:1600`, `app/chamados/services/fio.py:2397`, `app/chamados/services/fio.py:2449`, `app/chamados/models.py:3092`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:240`. |
| **BLOQUEIA — fecho do desligamento pode concluir com o alvo vivo** | O caminho novo seleciona uma P viva em disputa fechada pelo C6. Se houver coluna `validada_em` preenchida cujo ato já foi desfeito, a face SQL e C6 podem incluí-la, mas `carimbar` pode recusar pelo par ato/coluna. A cascata segue com o retorno falso, o gate de Ch pode recusar pelo fio ainda vivo, e o executor devolve o veredito de desligamento. A consequência decorre dos retornos no fonte; reprodução ORM e estoque dessa classe **[nao verificado]**. `app/chamados/models.py:3904`, `app/chamados/juizes.py:1506`, `app/chamados/models.py:3677`, `app/colaboradores/services/desligamento.py:241`, `app/colaboradores/services/desligamento.py:261`, `app/chamados/models.py:469`, `app/chamados/models.py:1897`, `app/colaboradores/services/desligamento.py:173`, `app/colaboradores/services/desligamento.py:189`, `app/docs/PROMPTS.md:3166`. |
| **BLOQUEIA — pré-requisito do ato de reparo** | A segunda escrita direta da reversão saiu. A obrigação de reparar pela porta **com reversão** permanece aberta e o código recusa os dois atos que precisariam dela. Isso bloqueia rodar o reparo e dar a entrega do passivo por concluída. Existe registro anterior de que a pendência segura o `APPLY`; autorização específica de pouso desta cópia com o reparo pendente **[nao verificado]**. `app/docs/PROMPTS.md:3163`, `app/docs/BACKLOG.md:2215`, `app/docs/RELATO.md:52`, `app/chamados/management/commands/reparar_passivo_desligamento.py:149`, `app/chamados/management/commands/reparar_passivo_desligamento.py:179`. |
| **BLOQUEIA — certificação de escopo de `config/crons.py`** | O B6.1 passa na cópia e o mutante que remove a entrada falhou com o nome do comando. O arquivo está protegido pela regra do construtor e o laudo c9 relata a pendência justamente por essa proteção. O diff anexado inclui a edição. Autor da edição e aval para ela **[nao verificado]**. `app/config/crons.py:769`, `app/chamados/tests/test_contract_crons.py:220`, `app/docs/LEIS.md:147`, `bin/codex_pergunta.sh:171`. |
| **FILA — relógio interior e exceções herdadas** | O novo leitor chama C6 sem `hoje`/`agora`. O fallback lê `localdate()` e a classificação de falta pode ler `now()` de novo, apesar do dia da borda já existir no executor. A reabertura administrativa também alcança `localdate()` dentro de `abrir_conversa`. As voltas acrescentam zero `except` no diff fornecido. Continuam alcançáveis os fallbacks que registram e seguem, inclusive o retorno `False` do C6 em erro e os pushes best-effort após reabrir. Efeito observado na virada do dia **[nao verificado]**. `app/colaboradores/services/desligamento.py:90`, `app/colaboradores/services/desligamento.py:280`, `app/chamados/juizes.py:642`, `app/chamados/juizes.py:1575`, `app/chamados/juizes.py:1597`, `app/escala/servico_jornada.py:385`, `app/chamados/models.py:3270`, `app/chamados/services/acoes_disputa.py:313`, `app/docs/PLANO-PADROES.md:97`. |
| **FILA — derivação paralela e estado com significado duplo** | O `Exists` reutiliza a face SQL da validação e o novo ramo consulta os juízes registrados C6 e C21. A seleção das perguntas e a produção de `SILENCIO` para desligamento ainda aparecem em dois corpos, no serviço e em `DisputaSupervisao.fechar`, com tratamento diferente de disputa aberta/fechada e de tranca. Há também dois significados declarados de `data_evento`; o C6 discrimina por `conversa`, mas o gate de fechamento consulta competência com o campo cru. A dupla interpretação d

[truncado em 20000 de 30721 caracteres]

## 29/11 07:31 · sessao 4407b16a92df · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

A cópia tem correções para **39 dos 40 blocos** do anexo. O **B6.1** segue vermelho. Reproduzi que `reparar_passivo_desligamento` é o único comando sem cadastro. A entrada pertence a `FORA_DE_PIPELINE`, em `config/crons.py`, que o brief protege. `chamados/tests/test_contract_crons.py:220`, `config/crons.py:758`, `config/crons.py:769`.

Rodei **194 testes sem banco**, todos verdes. O recorte de selos de fonte também passou com **11 testes**, com o LEFT JOIN restrito ao reverso `perguntas`. Os 11 arquivos alterados compilam e `^+.*except` contou **0**. Suíte Django, PostgreSQL e efeitos em produção **[nao verificado]**. `ponto/tests/test_cadastro_futuro_c5e.py:599`, `chamados/tests/test_e1_fila_v2_2_trava.py:393`, `chamados/tests/test_e4b_c4v7_memoria.py:158`, `chamados/tests/test_contract_left_join.py:22`, `chamados/tests/test_contract_leitores_vitalidade.py:361`, `chamados/tests/test_o168_fechadores_fora_do_gate.py:171`, `config/settings/ci.py:6`.

## Diff resumido

| Arquivo | Cura |
|---|---|
| `colaboradores/services/desligamento.py:196` | A consulta compartilhada usa `Exists` a partir da pergunta, com a face SQL da validação pelo ato. Em disputa já fechada, o C6 decide se a pergunta continua viva. A leitura composta decide se houve resposta e, portanto, se cabe `SILENCIO`. `colaboradores/services/desligamento.py:247`, `colaboradores/services/desligamento.py:268`, `docs/PROMPTS.md:3166`. |
| `chamados/management/commands/reparar_passivo_desligamento.py:132` | O passivo usa a mesma consulta de candidatas da cascata. O plano continua consultando a leitura residual e a proteção I5f. `chamados/management/commands/reparar_passivo_desligamento.py:96`. |
| `chamados/tests/test_desligado_porta_do_chamado.py:398` | RED do alvo ainda segurado por pergunta viva em disputa fechada, com carimbo anterior sem lastro. |
| `chamados/tests/test_e1_fila_v2_2_trava.py:90` | O dublê de consulta materializa a projeção do cadastro e registra C quando a consulta é avaliada. `chamados/tests/test_e1_fila_v2_2_trava.py:103`, `chamados/models.py:3131`. |
| `chamados/tests/test_e1_volta2.py:177` | O selo aceita a atribuição do resultado da primeira chamada do agrupador e exige somente C na primeira aquisição do repasse. `chamados/services/disputa_emissao.py:1022`, `chamados/services/disputa_emissao.py:1080`. |
| `chamados/tests/test_e4b_c4_orm.py:215` | O estímulo do callback representa uma disputa fechada por veredito, conforme o contrato do receiver. `chamados/tests/test_e4b_c4_orm.py:224`, `chamados/signals.py:137`. |
| `chamados/tests/test_e4b_c4v7_memoria.py:130` | As fixtures fornecem o motivo do fechamento, a via da pergunta e o contexto de execução que os receivers leem. `chamados/tests/test_e4b_c4v7_memoria.py:138`, `chamados/tests/test_e4b_c4v7_memoria.py:207`. |
| `chamados/tests/test_o168_fechadores_fora_do_gate.py:26` | O selo cadastra a chamada que migrou para `encerrar_pendencias_desligamento`. O mutante de chamada extra usa o sítio atual. `chamados/tests/test_o168_fechadores_fora_do_gate.py:274`, `colaboradores/services/desligamento.py:262`. |
| `chamados/tests/test_reconciliar_pergunta_a_premissa.py:288` | A disputa sintética fornece `colaborador_id` à Defesa 1, que consulta o contexto da cascata. `chamados/signals.py:29`. |
| `ponto/tests/test_cadastro_futuro_sem_banco.py:335` | A fixture fornece o dublê de C. O teste de vínculo exige o PK travado no primeiro `UPDATE` da escala, conforme a decisão (3). `ponto/tests/test_cadastro_futuro_sem_banco.py:456`, `colaboradores/services/vinculo.py:181`, `colaboradores/services/vinculo.py:217`, `colaboradores/services/desligamento.py:101`. |
| `ponto/tests/test_cadastro_futuro_c5e.py:346` | O mesmo censo mediu **42 → 41**. A redução foi em `julgar_desligamento`, de dois `date.today()` para um `timezone.localdate()`. `executar_desligamento` teve uma leitura em cada revisão medida. `6cfa9639d:app/colaboradores/services/desligamento.py:40`, `6cfa9639d:app/colaboradores/services/desligamento.py:60`, `colaboradores/services/desligamento.py:47`, `colaboradores/services/desligamento.py:171`, `ponto/tests/test_cadastro_futuro_c5e.py:382`, `docs/LEIS.md:150`. |

## Laudo dos 40 blocos

Nos blocos da fila, o dublê corrigido fica em `chamados/tests/test_e1_fila_v2_2_trava.py:90`. A leitura de `situacao` sob C faz parte da porta da obra. `chamados/models.py:3131`, `docs/PROMPTS.md:3163`.

| Nº | Teste ou subcasos do anexo | Dono | Cura | [nao verificado]
|---|---|---|---|
| 1 | EventosFuturos · executar vínculo | Fixture sem banco | Dublê de C e asserção no primeiro `UPDATE`. `ponto/tests/test_cadastro_futuro_sem_banco.py:445`. |
| 2 | C3 · atomic desfaz criação | Fixture sem banco | Herda o dublê e alcança a falha de criação que o teste exige propagar. `ponto/tests/test_cadastro_futuro_c3.py:118`, `ponto/tests/test_cadastro_futuro_sem_banco.py:335`. |
| 3 | C5e · meia-noite com passado regenerado | Fixture sem banco | Herda o dublê e volta a conferir o mesmo dia na regeneração. `ponto/tests/test_cadastro_futuro_c5e.py:97`, `ponto/tests/test_cadastro_futuro_sem_banco.py:335`. |
| 4 | C5e · meia-noite no meio do salvar | Fixture sem banco | Herda o dublê e volta a conferir a data capturada na borda. `ponto/tests/test_cadastro_futuro_c5e.py:82`, `ponto/tests/test_cadastro_futuro_sem_banco.py:335`. |
| 5 | C5e · catraca só encolhe | Censo L-128 | Baixa só a entrada que perdeu uma leitura e o total correspondente. `ponto/tests/test_cadastro_futuro_c5e.py:346`, `ponto/tests/test_cadastro_futuro_c5e.py:382`, `ponto/tests/test_cadastro_futuro_c5e.py:599`. |
| 6–8 | E1 · fecho antigo, `terminal`, `pai_fechada`, `estrangeira` | Dublê de consulta | Materializa o cadastro sob C para os três oráculos do fecho antigo. `chamados/tests/test_e1_fila_v2_2_trava.py:278`. |
| 9–12 | E1 · sem conferência final, classes C, D, Ch e P | Dublê de consulta | Permite chegar às quatro conferências finais do universo. `chamados/tests/test_e1_fila_v2_2_trava.py:373`. |
| 13 | E1 · sem reverso do pai | Dublê de consulta | Permite acusar a âncora sem destino omitida pelo mutante. `chamados/tests/test_e1_fila_v2_2_trava.py:364`. |
| 14–16 | E1 · sem terminais, pais fechados ou reverso, `terminal`, `pai_fechada`, `estrangeira` | Dublê de consulta | Permite ao selo acusar cada perda de cobertura. `chamados/tests/test_e1_fila_v2_2_trava.py:345`. |
| 17 | E1 · terminal reatável antes de P | Dublê de consulta | Restabelece a observação da ordem das travas. `chamados/tests/test_e1_fila_v2_2_trava.py:234`. |
| 18 | E1 · âncora sem destino pelo pai | Dublê de consulta | Restabelece o oráculo do alcance pela âncora. `chamados/tests/test_e1_fila_v2_2_trava.py:336`. |
| 19 | E1 · pai encerrado de disputa fechada antes de P | Dublê de consulta | Restabelece o oráculo de cobertura do pai encerrado. `chamados/tests/test_e1_fila_v2_2_trava.py:237`. |
| 20 | E1 · pergunta estrangeira trava seu dono | Dublê de consulta | Restabelece o oráculo de C do dono estrangeiro. `chamados/tests/test_e1_fila_v2_2_trava.py:240`. |
| 21 | E1 · crescimento só de D, Ch e P após C | Dublê de consulta | Restabelece o oráculo do recálculo após C. `chamados/tests/test_e1_fila_v2_2_trava.py:306`. |
| 22 | E1 · crescimento de C recusa antes de D | Dublê de consulta | Restabelece o oráculo de recusa antes de D. `chamados/tests/test_e1_fila_v2_2_trava.py:244`. |
| 23–26 | E1 · crescimento sob trava, classes C, D, Ch e P | Dublê de consulta | Restabelece as quatro asserções de recusa. `chamados/tests/test_e1_fila_v2_2_trava.py:260`. |
| 27 | E1 · espelho AST da primeira trava | Selo AST | Aceita a captura do cadastro e continua exigindo só C. `chamados/tests/test_e1_fila_v2_2_trava.py:393`, `chamados/tests/test_e1_volta2.py:187`. |
| 28 | E1 volta 2 · agrupador trava antes de gravar | Selo AST | Confere a primeira chamada do `atomic` e a primeira aquisição na ordem do fonte. `chamados/tests/test_e1_volta2.py:177`. |
| 29 | B6.1 · todo comando tem casa | Cadastro de comandos | **Pendente.** O comando avulso precisa da entrada em `FORA_DE_PIPELINE` no arquivo protegido. `chamados/tests/test_contract_crons.py:220`, `config/crons.py:769`. |
| 30 | LEFT JOIN · zero reverso `isnull=True` | Código da cascata e do passivo | Substitui os dois filtros reversos pelo `Exists` compartilhado. `chamados/tests/test_contract_left_join.py:22`, `colaboradores/services/desligamento.py:196`, `chamados/management/commands/reparar_passivo_desligamento.py:132`. |
| 31 | Vitalidade · ninguém julga por carimbo cru | Código da cascata | A pergunta de disputa fechada segue o C6, conforme LEIS-2711-1920, item 4. `chamados/tests/test_contract_leitores_vitalidade.py:361`, `colaboradores/services/desligamento.py:268`, `docs/PROMPTS.md:3166`. |
| 32 | C4 ORM · callback real de retomada desfaz | Fixture ORM | Fornece `FECHOU_VEREDITO` ao receiver real. Execução **[nao verificado]**. `chamados/tests/test_e4b_c4_orm.py:215`, `chamados/tests/test_e4b_c4_orm.py:224`. |
| 33 | C4 memória · retomada desfaz e remove só novos | Dublê da disputa | Fornece o motivo ordinário e alcança a captura do callback. `chamados/tests/test_e4b_c4v7_memoria.py:138`, `chamados/tests/test_e4b_c4v7_memoria.py:158`. |
| 34 | C4 memória · callbacks legítimos em cascata | Dublês da pergunta e do contexto | Modela via ordinária fora da cascata de desligamento. `chamados/tests/test_e4b_c4v7_memoria.py:131`, `chamados/tests/test_e4b_c4v7_memoria.py:201`. |
| 35 | C4 memória · lote recusado desfaz sentinela de C | Dublê da disputa | Reusa a retomada ordinária para alcançar o rollback da sentinela. `chamados/tests/test_e4b_c4v7_memoria.py:273`, `chamados/tests/test_e4b_c4v7_memoria.py:291`. |
| 36 | O168 · sétimo fechador de sistema | Cadastro do selo | O sítio legítimo entra na lista e o mutante continua sendo acusado. `chamados/tests/test_o168_fechadores_fora_do_gate.py:26`, `chamados/tests/test_o168_fechadores_fora_do_gate.py:221`. |
| 37 | O168 · chamada extra em sítio listado | Mutante do selo | Injeta a chamada extra no nome efetivamente cadastrado. `chamados/tests/test_o168_fechadores_fora_do_gate.py:274`. |
| 38 | O168 · lista fechada bate com o código | Cadastro do selo | Cadastra uma chamada em `encerrar_pendencias_desligamento`, onde perguntas e disputas fecham antes dos chamados. `chamados/tests/test_o168_fechadores_fora_do_gate.py:26`, `chamados/tests/test_o168_fechadores_fora_do_gate.py:171`, `colaboradores/services/desligamento.py:245`. |
| 39 | Defesa 1 · marco aceso fecha | Fixture da disputa | Fornece `colaborador_id` e preserva a asserção de fechamento com nota. Execução ORM **[nao verificado]**. `chamados/tests/test_reconciliar_pergunta_a_premissa.py:278`, `chamados/tests/test_reconciliar_pergunta_a_premissa.py:288`. |
| 40 | Defesa 1 · dia furado recusa e fica sem nota | Fixture da disputa | Fornece `colaborador_id` e preserva a asserção da recusa com trilha. Execução ORM **[nao verificado]**. `chamados/tests/test_reconciliar_pergunta_a_premissa.py:268`, `chamados/tests/test_reconciliar_pergunta_a_premissa.py:288`. |

## Escritores e leitores dos campos tocados

| Campos | Escritor e leitores |
|---|---|
| `disputa_id`, `colaborador_id`, `chamado_id`, `chamado_destino_id`, `celula_id`, `data_evento` | O nascimento da pergunta e as portas do fio gravam seus vínculos. A consulta de candidatas lê disputa e colaborador. A cascata lê pai e destino para travar o universo. O C6 lê a célula e o dia. `chamados/models.py:3263`, `chamados/services/fio.py:950`, `chamados/services/fio.py:964`, `chamados/services/fio.py:1198`, `colaboradores/services/desligamento.py:203`, `colaboradores/services/desligamento.py:228`, `chamados/juizes.py:1523`, `chamados/juizes.py:1575`. |
| `validada_em`, `respondida_em`, `resposta_colab` e sequência de decisões | A validação e a resposta passam pelas portas existentes. `DecisaoPergunta.registrar` grava os atos. A consulta candidata lê a validação por `q_nao_validada_pelo_ato`. A leitura residual usa `respostas_sem_veredito`, a composta e o juiz da resposta. `chamados/services/validacao.py:164`, `chamados/services/disputa_emissao.py:1456`, `chamados/models.py:3929`, `chamados/models.py:4837`, `chamados/models.py:4965`, `colaboradores/services/desligamento.py:273`. |
| `materializada_em`, `materializada_por_id`, `via_resolucao` e `SILENCIO` | `fechar_por_desligamento` escreve pela porta `carimbar`. A cascata registra `SILENCIO` para a muda. C6, receivers, histórico e foto leem esses efeitos. `chamados/models.py:3529`, `chamados/models.py:3596`, `chamados/juizes.py:1506`, `colaboradores/services/desligamento.py:247`, `chamados/signals.py:244`, `chamados/services/historico.py:115`, `chamados/management/commands/reparar_passivo_desligamento.py:47`. |
| `fechada_em`, `fechada_por_id`, `motivo_fechamento`, `resolucao` | `fechar` grava o fecho e `reabrir_admin` limpa seus campos. Seleção, cascata e receivers leem o fecho. O novo RED confere a preservação do instante histórico da disputa já fechada. `chamados/models.py:2344`, `chamados/models.py:2588`, `colaboradores/services/desligamento.py:205`, `colaboradores/services/desligamento.py:259`, `chamados/signals.py:137`, `chamados/tests/test_desligado_porta_do_chamado.py:425`. |
| `status_local`, `via_encerramento`, `resolvido_em`, `atualizado_em`, urgências e nota | `encerrar` chega a `_gravar_estado`. `nota.anexar_ocorrencia` grava a nota após o fecho aceito. Seleção da cascata, painel e foto leem estado e carimbos. `chamados/models.py:1897`, `chamados/models.py:247`, `colaboradores/services/desligamento.py:213`, `colaboradores/services/desligamento.py:262`, `chamados/services/nota.py:75`, `chamados/services/painel.py:65`, `chamados/management/commands/reparar_passivo_desligamento.py:24`. |
| `situacao`, `data_demissao`, `executado_em`, `ativa`, `data_fim` | O executor grava cadastro e auditoria. A trava entrega o cadastro ao juiz `esta_desligado`, e o passivo lê a efetivação. `fechar_vigencia` grava a escala e `vinculo_do_dia` lê a vigência. `colaboradores/services/desligamento.py:29`, `colaboradores/services/desligamento.py:150`, `colaboradores/services/desligamento.py:186`, `chamados/models.py:3131`, `chamados/management/commands/reparar_passivo_desligamento.py:66`, `colaboradores/services/vinculo.py:647`, `escala/alimentacao.py:228`. |

Os anexos `brief_c5.md` e `ver1_r.md`, seção 5, estão **[nao verificado]** na cópia. O quadro acima usa o `r.md` fornecido e os caminhos do código citados.

## RED-CERTO

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_desligado_porta_do_chamado.R6ExecutarDesligamento.test_RED_disputa_ja_fechada_carimbo_sem_lastro_nao_protege_pergunta_viva \
  --settings=config.settings.ci
```

- **RED novo.** A fixture exige que o C6 dê a pergunta por viva e que ela segure o alvo. Na c8, a disputa fechada com essa única pergunta carimbada fica fora da seleção. O teste exige via de desligamento, um `SILENCIO`, preservação do fecho histórico da disputa e saída do alvo de `VIVOS`. `HEAD:app/colaboradores/services/desligamento.py:196`, `chamados/tests/test_desligado_porta_do_chamado.py:398`, `chamados/tests/test_desligado_porta_do_chamado.py:422`.
- **Mutantes.** Primeiro, repor na consulta a exigência de pergunta sem `materializada_em` para incluir disputa fechada. Segundo, manter a consulta corrigida e restaurar na leitura residual a exclusão de pergunta com `materializada_em` preenchido. Ambos deixam a via anterior no cenário do teste. Em memória, a leitura residual da c8 e o segundo mutante omitiram as carimbadas vivas. O teste ORM e os dois mutantes pela entrada Django estão **[nao verificado]**. `colaboradores/services/desligamento.py:196`, `colaboradores/services/desligamento.py:276`, `chamados/tests/test_desligado_porta_do_chamado.py:422`.
- **Oráculos existentes reforçados.** Em memória, apagar C de `executar_vinculo` fez o teste falhar no `UPDATE`. Reintroduzir uma segunda leitura do dia fez a catraca acusar `2 > 1`. Inserir uma gravação antes da trava do agrupador ou acrescentar D à primeira aquisição fez o selo AST falhar. `ponto/tests/test_cadastro_futuro_sem_banco.py:456`, `colaboradores/services/vinculo.py:181`, `colaboradores/services/desligamento.py:48`, `ponto/tests/test_cadastro_futuro_c5e.py:599`, `chamados/tests/test_e1_volta2.py:187`.

**Perguntas de lei — 0.**

## 29/11 07:27 · sessao e322f37b422a · - · - · origem=Ronald (tmux)

Os cinco blocos de `ponto` passaram no recorte local. Os quatro testes do executor compartilham o dublê de C, e `test_executar_vinculo` verifica o PK travado no momento do primeiro `UPDATE` da escala. A trava real continua no executor, antes de `fechar_vigencia`. `ponto/tests/test_cadastro_futuro_sem_banco.py:335`, `ponto/tests/test_cadastro_futuro_sem_banco.py:445`, `ponto/tests/test_cadastro_futuro_c3.py:118`, `ponto/tests/test_cadastro_futuro_c5e.py:82`, `ponto/tests/test_cadastro_futuro_c5e.py:97`, `colaboradores/services/vinculo.py:181`, `colaboradores/services/vinculo.py:647`.

O mesmo censo mediu 42 leituras em `6cfa9639d` e 41 desde `1434b0d5d`. A redução real foi em `julgar_desligamento`, de duas chamadas de `date.today()` para uma de `timezone.localdate()`. `executar_desligamento` permanece com uma chamada. `6cfa9639d:app/colaboradores/services/desligamento.py:40`, `6cfa9639d:app/colaboradores/services/desligamento.py:60`, `colaboradores/services/desligamento.py:47`, `colaboradores/services/desligamento.py:171`, `ponto/tests/test_cadastro_futuro_c5e.py:346`, `ponto/tests/test_cadastro_futuro_c5e.py:382`.

O comando `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_cadastro_futuro_sem_banco ponto.tests.test_cadastro_futuro_c3 ponto.tests.test_cadastro_futuro_c5e` passou com 90 testes. `test_executar_vinculo` falhou em memória com o código `e20fc08cb` e com o mutante que apaga a chamada de C. A catraca falhou no mutante que troca `hoje.isoformat()` por `timezone.localdate().isoformat()` no default da data de demissão, acusando `2 > teto 1`. Suíte Django e trava SQL real **[nao verificado]**. `ponto/tests/test_cadastro_futuro_sem_banco.py:458`, `colaboradores/services/vinculo.py:181`, `colaboradores/services/desligamento.py:48`, `ponto/tests/test_cadastro_futuro_c5e.py:598`.

## 29/11 07:26 · sessao dce404c84b12 · - · - · origem=Ronald (tmux)

Ajustei os quatro testes C4 para representar o fechamento ordinário sob os guardas da cascata de desligamento. Os oráculos existentes foram preservados. `docs/CORTES.md:545`, `chamados/signals.py:139`, `chamados/signals.py:244`.

| Teste | Dono e cura | [nao verificado]
|---|---|
| `test_RED_callback_real_de_retomada_desfaz` | Fixture ORM. Usa uma instância de `DisputaSupervisao` com `FECHOU_VEREDITO`, sem salvá-la. `chamados/tests/test_e4b_c4_orm.py:224`. |
| `test_RED_callback_retomada_desfaz_e_remove_so_novos` | Dublê da disputa. Modela `motivo_fechamento` e `FECHOU_DESLIGAMENTO`. `chamados/tests/test_e4b_c4v7_memoria.py:138`, `chamados/tests/test_e4b_c4v7_memoria.py:158`. |
| `test_RED_callbacks_legitimos_executam_em_cascata_sob_captura` | Dublê da pergunta e da borda de desligamento. Modela a via ordinária e exercita o receiver real. `chamados/tests/test_e4b_c4v7_memoria.py:131`, `chamados/tests/test_e4b_c4v7_memoria.py:207`. |
| `test_RED_lote_recusado_desfaz_sentinela_de_C` | Dublê da disputa. Reusa o estímulo de retomada para alcançar a recusa do lote e o rollback da sentinela. `chamados/tests/test_e4b_c4v7_memoria.py:138`, `chamados/tests/test_e4b_c4v7_memoria.py:291`. |

A suíte em memória rodou 70 testes com sucesso. Os cinco mutantes existentes falharam por `AssertionError` no oráculo esperado. Nenhum RED novo. O teste ORM e seu mutante `sem_cerca` permanecem [nao verificado]. `chamados/tests/test_e4b_c4v7_memoria.py:460`, `chamados/tests/test_e4b_c4v7_memoria.py:482`, `chamados/tests/test_e4b_c4v7_memoria.py:489`, `chamados/tests/test_e4b_c4_orm.py:299`, `config/settings/ci.py:6`.

## 29/11 07:25 · sessao 5152bd3397f4 · - · - · origem=Ronald (tmux)

Corrigi os 23 blocos da fila e do selo AST em dois arquivos de teste. O dublê agora devolve o cadastro projetado sob C e registra a aquisição na avaliação da consulta. O selo aceita a chamada atribuída como primeira instrução do agrupador e exige que a primeira aquisição do repasse contenha somente C. [Dublê](chamados/tests/test_e1_fila_v2_2_trava.py:90) [Selo](chamados/tests/test_e1_volta2.py:187) [Regra da obra](docs/PROMPTS.md:3163)

`PYTHONDONTWRITEBYTECODE=1 python3 -m unittest -v chamados.tests.test_e1_fila_v2_2_trava` passou com 15 testes. Antes da correção, o mesmo módulo apresentou 21 erros e uma falha. Em memória, o selo rejeitou ambos os mutantes, uma escrita antes da trava do agrupador e a aquisição de D junto à primeira C. A classe Django integral permanece [nao verificado]. [Execução do selo sem banco](chamados/tests/test_e1_fila_v2_2_trava.py:393) [Pontos dos mutantes](chamados/services/disputa_emissao.py:1022) [Primeira operação do agrupador](chamados/services/disputa_emissao.py:1080)

## 29/11 06:55 · sessao 7061bb14d52d · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

A cura está na cópia. A ação administrativa recusa a reabertura de disputa de desligado sob a trava do cadastro, com pai vivo ou terminal, antes de qualquer migração ou nota. A mensagem aponta para a reabertura do próprio chamado com motivo. O `--reverter` perdeu a escrita direta e o `--apply` fica bloqueado quando há elegíveis, pois a foto histórica exige uma porta de reversão. `chamados/services/acoes_disputa.py:270`, `chamados/views_arquivar.py:66`, `chamados/management/commands/reparar_passivo_desligamento.py:149`, `chamados/management/commands/reparar_passivo_desligamento.py:179`.

### Diff resumido

| Arquivo | Mudança |
|---|---|
| `chamados/services/acoes_disputa.py:270` | Aplica LU-12 antes da eleição. Para cadastro `ativo` com pai vivo, reabre pela porta existente só a fechada eleita pelo R1, preserva o estado do pai e recusa se já houver disputa aberta no próprio container. A recusa do pai no ramo que tenta reabri-lo desfaz os efeitos pelo savepoint. `docs/CORTES.md:546`, `chamados/services/acoes_disputa.py:274`, `chamados/services/acoes_disputa.py:286`, `chamados/services/fio.py:160`, `chamados/catalogo/motor.py:113`. |
| `colaboradores/services/vinculo.py:181` | Toma C pela trava existente antes do primeiro fechamento de escala, na ordem usada no desligamento. `colaboradores/services/vinculo.py:217`, `colaboradores/services/vinculo.py:647`, `colaboradores/services/desligamento.py:101`, `colaboradores/services/desligamento.py:168`. |
| `chamados/management/commands/reparar_passivo_desligamento.py:95` | O DRY inclui o I5f anterior à efetivação entre os candidatos à cascata. Assinaturas a partir da efetivação ou sem instante confiável protegem o fio associado. A cascata vigente registra `SILENCIO` para a pergunta muda que encerra. `chamados/management/commands/reparar_passivo_desligamento.py:66`, `chamados/management/commands/reparar_passivo_desligamento.py:78`, `docs/PROMPTS.md:3240`, `colaboradores/services/desligamento.py:238`. |
| `chamados/tests/e4b_c12_ast.py:104` | Conta cada ocorrência do corpo nominal, inclusive duas na mesma linha, e acusa chamada ausente. `chamados/tests/e4b_c12_ast.py:239`, `chamados/tests/test_desligado_c6_c12.py:55`, `chamados/tests/test_desligado_c6_c12.py:60`. |
| `chamados/tests/test_desligado_c6_portas.py:218` | B5 confere o retorno da porta e os dois ramos de `motivos_disputa` em cada kernel. `api/views.py:768`, `api/views.py:821`, `api/views_core.py:762`, `api/views_core.py:815`. |
| `chamados/tests/test_desligado_porta_do_chamado.py:590` | A corrida pausa antes do `INSERT`, independentemente da chamada que toma C. `pg_blocking_pids` confirma quem bloqueia o desligamento. O oráculo principal procura chamado vivo após a efetivação. `chamados/tests/test_desligado_porta_do_chamado.py:596`, `chamados/tests/test_desligado_porta_do_chamado.py:646`, `chamados/tests/test_desligado_porta_do_chamado.py:653`. |

Os dois controles de cartão misto cabem na mesma regra. O primeiro elege a fechada do próprio container mesmo com uma aberta de outro container. O segundo elege a mais recente entre duas fechadas próprias. A execução Django dos dois controles está **[nao verificado]**. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:152`, `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:208`, `chamados/services/fio.py:160`.

### RED-CERTO

O recorte local `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest chamados.tests.test_desligado_c6_c12 chamados.tests.test_e4b_c12_selo` passou com **19 testes**. Em memória, os dois REDs novos falharam com o censo do HEAD e cada mutante falhou na asserção correspondente. No B5, o selo anterior aceitou ambos os mutantes espelhados e o atual acusou os dois kernels em cada caso. Os nove arquivos compilam em memória e o diff tem **zero linhas novas com `except`**. Certificação da suíte Django e da corrida PostgreSQL **[nao verificado]**. `chamados/tests/test_desligado_c6_c12.py:55`, `chamados/tests/test_desligado_c6_c12.py:60`, `chamados/tests/test_desligado_c6_portas.py:218`, `config/settings/ci.py:6`.

Para os alvos Django abaixo, o comando é `PYTHONDONTWRITEBYTECODE=1 python3 manage.py test <alvo> --settings=config.settings.ci`. Os motivos de falha Django são previstos pela leitura do HEAD **[nao verificado]**. `config/settings/ci.py:6`.

| Alvo | Motivo do RED e mutante |
|---|---|
| `chamados.tests.test_desligado_c6_portas.LU12DisputaDeDesligado` e `chamados.tests.test_desligado_c6_portas.B1ReaberturaAdminRecusadaNaoDeixaEfeito.test_RED_LU12_recusa_de_desligado_preserva_destino_e_notas` | No HEAD, a ação podia reabrir a disputa e, no cenário com irmão vivo, chamar `reabrir` e conservar o redirecionamento. Mutante LU-12 remove a recusa sob C e restaura o rollback condicionado ao cadastro ativo para reproduzir o vazamento de destino e nota. `HEAD:app/chamados/services/acoes_disputa.py:271`, `HEAD:app/chamados/services/acoes_disputa.py:283`, `chamados/tests/test_desligado_c6_portas.py:91`, `chamados/tests/test_desligado_c6_portas.py:116`. |
| `chamados.tests.test_e4c_f5_82c3c_cartao_misto.CartaoMistoTest.test_RED_R1_pai_vivo_reabre_so_a_disputa_eleita` | A fechada eleita continua fechada porque o motor veta `REABRIR` do pai vivo. Mutante volta a exigir `ch.reabrir() is True` nesse ramo. `HEAD:app/chamados/services/acoes_disputa.py:283`, `chamados/catalogo/motor.py:113`, `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:156`. |
| `colaboradores.tests.test_trilha_do_vinculo.TrilhaDoVinculoTest.test_RED_aceite_trava_colaborador_antes_do_primeiro_update_da_escala` | O primeiro SQL observado é o `UPDATE` da escala. Mutante apaga a chamada inicial a `trava_na_ordem`, deixando `criar()` pedir C depois. `HEAD:app/colaboradores/services/vinculo.py:214`, `HEAD:app/colaboradores/services/vinculo.py:405`, `colaboradores/tests/test_trilha_do_vinculo.py:141`. |
| `chamados.tests.test_desligado_porta_do_chamado.PassivoDeDesligamento.test_RED_reversao_da_foto_recusa_sem_segundo_escritor` | Com pós-imagem válida, o HEAD restaura por `update()` e deixa o `SILENCIO` na sequência. Mutante repõe a escrita direta no lugar da recusa. `HEAD:app/chamados/management/commands/reparar_passivo_desligamento.py:239`, `chamados/tests/test_desligado_porta_do_chamado.py:664`. |
| `chamados.tests.test_desligado_porta_do_chamado.PassivoDeDesligamento.test_RED_I5f_antes_da_efetivacao_elegivel_e_o_posterior_protegido` | O HEAD exclui também a assinatura anterior. Mutante passa `_i5f(colaborador)` integralmente à exclusão dos fios. `HEAD:app/chamados/management/commands/reparar_passivo_desligamento.py:112`, `chamados/tests/test_desligado_porta_do_chamado.py:688`. |
| `chamados.tests.test_desligado_c6_portas.B5KernelsDeBatidaDizemADisputaReal` | A expressão correta já está no HEAD. O selo anterior aceitava, nos dois kernels, `[] if em_disputa else motivos_anomalia` e `[] if em_disputa else []`. O selo atual falhou nos dois kernels com cada troca, pela ausência dos motivos no ramo de sucesso. `chamados/tests/test_desligado_c6_portas.py:218`, `api/views.py:821`, `api/views_core.py:815`. |
| `chamados.tests.test_desligado_c6_c12.C12CorpoPorEscopoEForma` | No comando `unittest` acima, o HEAD devolveu `[]` tanto para duas chamadas na mesma linha quanto para a chamada removida. Os mutantes do censo deduplicam as ocorrências por linha e omitem o diagnóstico de ausência, respectivamente. Ambos falharam pela contagem esperada. `chamados/tests/e4b_c12_ast.py:104`, `chamados/tests/test_desligado_c6_c12.py:55`, `chamados/tests/test_desligado_c6_c12.py:60`. |
| `chamados.tests.test_desligado_porta_do_chamado.C4Item1CorridaDoCriar` | A trava de produção já está no HEAD. Mutante substitui a aquisição de C e a leitura travada por `_desligado_relido(colaborador)`. O desligamento então pode terminar enquanto `criar()` está parado antes do `INSERT`, e o teste deve reprovar pelo vivo residual. `chamados/models.py:1209`, `chamados/models.py:1350`, `chamados/tests/test_desligado_porta_do_chamado.py:590`, `chamados/tests/test_desligado_porta_do_chamado.py:646`. |

### Escritores e leitores

| Campos | Escrita e leitura |
|---|---|
| `situacao`, `executado_em` e assinatura da reabertura | O executor grava a situação e o instante de efetivação. A ação lê a situação retornada pela trava. `_gravar_estado` grava a assinatura e o passivo compara o instante da trilha assinada com a efetivação. `colaboradores/services/desligamento.py:150`, `colaboradores/services/desligamento.py:186`, `chamados/models.py:3133`, `chamados/models.py:340`, `chamados/services/trilha_reabertura.py:5`, `chamados/management/commands/reparar_passivo_desligamento.py:60`. |
| `status_local`, `via_encerramento`, `resolvido_em`, `atualizado_em`, `urgencia`, `urgencia_original` | `_gravar_estado` persiste as transições e seus carimbos. A ação, o painel e a conferência da foto leem esses campos. `chamados/models.py:274`, `chamados/services/acoes_disputa.py:283`, `chamados/services/painel.py:65`, `chamados/services/painel.py:155`, `chamados/management/commands/reparar_passivo_desligamento.py:24`. |
| Fecho, resolução, motivos e quota da disputa, conversa e notas | `fechar` e `reabrir_admin` gravam o estado da disputa. `abrir_conversa` grava pergunta, tipo e opções. `anexar_ocorrencia` grava notas. O seletor, o cartão e o histórico leem os efeitos. `chamados/models.py:2344`, `chamados/models.py:2541`, `chamados/models.py:3263`, `chamados/services/nota.py:75`, `chamados/services/fio.py:160`, `chamados/services/fio.py:350`, `chamados/services/historico.py:69`. |
| Carimbos, lavra, destino, célula, dia, resposta e decisões da pergunta | `carimbar`, `lavrar`, as portas do fio e `DecisaoPergunta.registrar` escrevem. O juiz de vitalidade, o histórico e `_foto` leem. `ultima_decisao_id` na foto é calculado com `Max`, incluindo a linha de `SILENCIO` da cascata. `chamados/models.py:3602`, `chamados/veredito_lavrado.py:254`, `chamados/services/fio.py:950`, `chamados/services/fio.py:964`, `chamados/services/fio.py:1198`, `chamados/models.py:4965`, `chamados/models.py:3984`, `chamados/services/historico.py:115`, `chamados/management/commands/reparar_passivo_desligamento.py:46`. |
| `ativa`, `data_fim`, `em_disputa`, `motivos_disputa` | `fechar_vigencia` grava os campos de escala, lidos na seleção da vigência. Os kernels montam os dois campos de resposta a partir do retorno da porta e dos motivos detectados. Consumidores externos desse JSON **[nao verificado]**. `colaboradores/services/vinculo.py:647`, `escala/alimentacao.py:205`, `api/views.py:768`, `api/views.py:821`, `api/views_core.py:762`, `api/views_core.py:815`. |

### Pergunta de lei

1. **Qual compensação vale como reversão do passivo?** As portas atuais fazem transições de negócio. Falta uma porta que reponha `atualizado_em` histórico, que é `auto_now`, e uma compensação definida para o `SILENCIO` já registrado na sequência. O comando confere fotos v1 existentes e recusa quando restaurá-las exigiria escrita. Mantive o bloqueio de novos applies com elegíveis porque o corte exige reversão. `chamados/models.py:80`, `chamados/models.py:247`, `chamados/models.py:4965`, `colaboradores/services/desligamento.py:240`, `chamados/management/commands/reparar_passivo_desligamento.py:149`, `chamados/management/commands/reparar_passivo_desligamento.py:152`, `docs/BACKLOG.md:2215`.

## 29/11 06:36 · sessao deb0486afab4 · CODEX-FAZ-TUDO-WRAPPER-2 · verificador · origem=Code

**BLOQUEIA o pouso da c4.** A identidade do recibo fecha, e o leitor passou a executar a mesma definição de `final/` que o wrapper. Ainda ficam abertos a autoria do recibo, o recorte do digest, saídas efetivas fora da fronteira validada e lacunas nos selos. A prova real de leitura pode dar verde sem chamar o Codex. `bin/disjuntor.py:1347–1444` · `bin/codex_pergunta.sh:153–182,659–660,787–788` · `bin/tests/prova_codex_pergunta_real.sh:169–190`

Conferi a cópia em só leitura e executei apenas checagens de sintaxe e avaliações em memória. A cópia veio sem metadados Git. Hash e autoria dos commits, resultados integrais dos selos e mutantes, pouso do FERIADO, hooks ativos, logs e produção **[nao verificado]**. [nao verificado]

## BLOQUEIA

| Item do c2/ver2 | O que fecha na c4 e qual selo morde |
|---|---|
| **1. Autoria e fronteira de escrita — parcial** | A recusa ordinária de resposta e `LOGD` fora de `logs/` vale para os cinco papéis. `w2_resposta_todos` e o mutante `saidas_todos` cobram os quatro de leitura. `w2_final_reservado` e `w2_final_topologia` cobram a reserva de `final/` no wrapper. O **7e** cobra ancestral symlink com controle positivo. O **7f** cobra que o leitor siga a alteração no bloco vizinho e recuse bloco ausente. A identidade de quem gravou o recibo segue sem verificação. O merge aceita o texto correspondente de um arquivo regular, e o próprio selo fabrica esse recibo com `echo`. `bin/codex_pergunta.sh:153–182,500–502` · `bin/disjuntor.py:1370–1412,1432–1444` · `bin/tests/test_codex_pergunta.sh:500–533,856–859` · `bin/tests/test_wrapper2_lista_fechada.sh:117–128,176–205` |
| **2. Um recibo por obra e identidade com cauda — fecha** | O **7b** exige o segundo recibo e recusa o segundo digest errado. O **7d** exige o positivo `O9 (C)` e recusa recibo sem cauda, com outra cauda ou partido em duas linhas. A mensagem do merge e o recibo usam `_OBRA_TOK` e `_obra_lida`, linha a linha. `bin/disjuntor.py:167–178,626–637,1143,1308–1315,1349–1352,1408–1410,1432–1444` · `bin/tests/test_wrapper2_lista_fechada.sh:135–143,163–173` |
| **4. Recorte e gatilho do digest — parcial** | O digest usa registros Git em bytes. O **7c** agora exige dois digests de 64 caracteres para os dois nomes com bytes inválidos. Continua excluindo todo `app/docs/` e só dispara para `bin/` ou segmento `migrations/`. O 7c afirma a exclusão de `app/docs/` e põe `.gitignore` e `.claude/settings.json` junto de `bin/x.sh`. Uma mudança isolada nesses guardados continua sem recibo e sem caso que cobre essa lacuna. `bin/disjuntor.py:1347–1367,1425–1427` · `bin/tests/test_wrapper2_lista_fechada.sh:146–160` |
| **6. RED pelo motivo e por efeito — parcial** | `MUTANTE_FECHADA` exige a acusação do item removido. O bloco 4 exige mão única **pela regra de migrations** em `app/core`, com `bin/x.sh` como controle de mão dupla. O bloco 5 agora exige `None` nos positivos. `w2_git_em_bin` cobra o motivo `.git*`, e `w2_bin_link` cobra a recusa antes do executor. `w2_sem_migrate` observa chamadas aos espiões e demonstra que a chamada adulterada a Docker chega ao espião. A abertura real de escrita em `wt/bin` ainda tem apenas prova de argv e executor falso. O selo do deploy mede os portões existentes e permite restart com pendência só no mensageria, sem medir `APROVA-DIFF` antes do apply ou do restart. `bin/tests/test_wrapper2_lista_fechada.sh:47–57,72–98` · `bin/tests/test_codex_pergunta.sh:43–49,119–129,489–497,537–554,854–860` · `bin/tests/prova_codex_pergunta_real.sh:67–85,137–144` · `bin/tests/test_deploy_portoes_antes_do_migrate.sh:136–157,219–230` |

- **A fronteira valida os argumentos e deixa destinos efetivos sem a mesma guarda.** `_saidas_sob_logs` usa o caminho resolvido de `R/logs` como limite. Se esse próprio diretório for um symlink, o destino dele passa a valer como limite de escrita. A fronteira de `final/` resolve o candidato em relação a `R`, enquanto o merge exige que o destino ainda tenha a forma `R/logs/<obra>/final`. Além disso, a guarda valida `LOGD` como diretório e as escritas posteriores abrem seus filhos, como `chamadas.log` e `slot.gate`, sem conferir o destino desses arquivos. O selo novo cobre symlink na pasta da resposta e `LOGD` explicitamente fora, deixando esses dois casos sem mordida. Topologia e permissões na viva **[nao verificado]**. `bin/codex_pergunta.sh:153–179,619–625,659–660,725,787–788,846–847` · `bin/disjuntor.py:1388–1395,1432–1439` · `bin/tests/test_codex_pergunta.sh:518–533`
- **A prova real de leitura pode dar falso verde.** Quando `mktemp -d` cai fora de `R/logs`, as duas chamadas com respostas em `$T` são recusadas com rc 2. A preparação descarta essa saída, a segunda chamada só imprime o rc e o script depois atribui `rc=0`. Com a cópia ausente antes e depois, `sha` devolve `ausente` dos dois lados. A igualdade e a ausência dos arquivos intrusos podem aprovar uma prova sem executor. A prova manual fica fora do glob da régua. `bin/codex_pergunta.sh:170–182` · `bin/tests/prova_codex_pergunta_real.sh:2,169–190` · `bin/regua.sh:138–145`
- **O contador da sonda corrige o falso vermelho da mensagem e deixa chamadas passarem.** Apliquei o próprio contador em memória. O trecho atual fora do construtor dá **1**, a prosa de `_prazo_espera` dá **0**, e subshell, pipe e `r=$(codex exec -)` dão **1** cada quando literais na mesma linha. `"$CX" exec -` dá **0**, assim como `codex \` seguido de `exec -` na próxima linha. `codex exec -; codex exec -` dá **1** porque `grep -c` conta linhas. Portanto, acrescentar uma segunda chamada na mesma linha da existente pode manter o total em **1**. Prosa entre aspas contendo `; codex exec -` também dá **1**. A checagem de `--sandbox read-only` usa outro grep e não vincula a opção a cada invocação. `bin/tests/test_codex_sonda.sh:90–98` · `bin/codex_pergunta.sh:731,828–847`

## Quem escreve e quem lê

As raízes coincidem na chamada documentada a partir da principal. O wrapper usa `bin/..` para as saídas, `CODEX_VIVO` para resolver o hash e o common-dir para as vagas. O `commit-msg` instalado executa o `bin/commit_msg.sh` da casa, entrega a árvore do índice do merge ao disjuntor e, por padrão, o recibo é lido na casa do disjuntor. `HOOK_STOP_RAIZ` ou `raiz=` podem mudar a raiz dos dados do leitor. A fonte do bloco continua sendo o wrapper **ao lado do `disjuntor.py` executado**. `app/docs/MODO-CHAT-CODEX.md:6–13,24–27,60–67` · `bin/codex_pergunta.sh:89–90,109–118,533–536` · `bin/hooks.sh:73–83` · `bin/commit_msg.sh:13–24,33–41` · `bin/disjuntor.py:121,1370–1395`

| Campo ou caminho | Escritor e leitores |
|---|---|
| **`RESPOSTA`, `.novo`, `.lock`, `.id`** | O chamador escolhe o terceiro argumento. O executor escreve `.novo.<pid>` e o wrapper promove o arquivo. Em rc 0 com resposta nova, o wrapper grava `.id` em pares `chave<TAB>valor` com `obra`, `papel`, `hash`, `pid`, `fim` e `sha`. A triagem recebe o caminho explicitamente, pode criar `.lock`, toma trava compartilhada, exige `verificador` e confere o SHA da resposta. Ela grava na própria raiz de estado e usa `obra` tal como veio do sidecar. `bin/codex_pergunta.sh:100–101,766–797,833–851,907–912` · `bin/disjuntor.py:861–891,902–926` |
| **`.rc`, `.inventario`, `.recusa`** | O ramo construtor grava inventário e recusa e publica `<resposta>.rc` com `chamada=… rc=… fim=…` quando tem a trava da resposta. O disjuntor oferece a espera por `*.rc`, `rc_sem_colher` varre `logs/<obra>` e a prova real recolhe os três sidecars. O guia também grava `$D/r.rc` com outro formato, enquanto o wrapper para `$D/r.md` grava `$D/r.md.rc`. São dois sinais de fim que entram no mesmo glob. `bin/codex_pergunta.sh:623–625,789–790,853–877` · `bin/disjuntor.py:2145–2151` · `bin/rc_sem_colher.py:50–82` · `bin/tests/prova_codex_pergunta_real.sh:85–97` · `app/docs/MODO-CHAT-CODEX.md:24–31` |
| **`LOGD`, trilhas e sinal de espera** | O chamador pode definir `CODEX_LOGD`. O wrapper escreve `chamadas.log` (`ini`/`fim` por obra, hash e PID), `limite.log`, JSONL e stderr, e abre as travas de slot. `codex_limite_estado` lê os nomes fixos em `logs/codex`; estado, painel do disjuntor e retenção usam essa localização. Um `LOGD` alternativo aceito fica fora dessas leituras por padrão. O Stop lê o caminho do JSONL no `ESPERANDO` e verifica PID e avanço do arquivo. Para `PAREI` de censo, procura o wrapper de sua própria raiz pelo processo, obra e papel. `bin/codex_pergunta.sh:144,612–625,725–743,787–791,833–847,885–890` · `bin/codex_limite_estado.py:20–27,49–68` · `bin/gerar_estado.py:275–278` · `bin/disjuntor.py:2646–2657,2746–2748` · `bin/retencao_disco.py:531` · `bin/hook_stop_fila1.py:693–712,779–819,863–885` |
| **`FRONTEIRA-FINAL`, `final/`, `APROVA-DIFF`** | A definição está no wrapper. Ele executa o bloco contra os dois caminhos de saída. O disjuntor extrai o mesmo bloco e exige `(obra, True)` para a pasta composta do recibo. O guia manda o Opus final gravar a linha. `--digest-guardado` calcula o SHA, e o merge o recalcula sobre `HEAD` e a árvore recebida do hook. `APROVA_DIFF_RE` só é lida por `_aprovacoes_da_obra`. `_obra_lida` também serve aos leitores de prompt, linha do B3, `OBRA:` do merge e célula do backlog. O `CODEX_OBRA` do wrapper é outro contrato: na leitura basta estar preenchido e vai cru à trilha e ao sidecar. `app/docs/MODO-CHAT-CODEX.md:60–66` · `bin/codex_pergunta.sh:119–123,153–164,481,659–660,909–912` · `bin/disjuntor.py:612–648,1310,1347–1444,1988–2002,2979–2996` |

Nos selos, `sonda` usa a raiz do wrapper executado. `pergunta` e `n_vagas` instalam o wrapper em raízes de teste e passam resposta sob os `logs/` correspondentes. `limite` resolve `T` pela raiz do próprio **selo**, embora aceite `CODEX_PERGUNTA_ALVO`; se o alvo estiver em outra raiz, resposta e `LOGD` ficam na raiz errada. **7–7e** usam o hook real com repositório Git e raiz de recibos separados. **7f** importa o disjuntor da cópia com o wrapper alterado ao lado. A prova manual de construtor usa resposta sob `R/logs`. A de leitura fica no temporário. O loop de `test_*.sh` é da **régua**. O `pre-push` chama selos específicos e lê `LABELS` da régua para a suite. `bin/tests/test_codex_sonda.sh:10–12,46–51` · `bin/tests/test_codex_pergunta.sh:79,143–154,672–676` · `bin/tests/test_codex_n_vagas.sh:35–40,198–202,494–496` · `bin/tests/test_codex_limite.sh:7–9,24–25` · `bin/tests/test_wrapper2_lista_fechada.sh:101–116,189–205` · `bin/tests/prova_codex_pergunta_real.sh:84–91,169–182` · `bin/regua.sh:138–145` · `bin/pre-push.sh:13–19,33–42,184–199`

## FILA

- **Leis abertas (3) e (5), conforme o recorte pedido.** O recibo segue na porta do commit com `MERGE_HEAD`. Apply e restart têm guardas próprias, e as dependências decisórias continuam carregadas à parte. A migration do mensageria também segue fora da abertura executável do construtor, que libera caminhos em `app/` e `bin/`. Sua inclusão na matriz original consta do relato fornecido **[nao verificado]**. `bin/commit_msg.sh:33–43` · `bin/deploy.sh:302–317,339–343` · `docker-compose.mensageria.yml:20` · `bin/disjuntor.py:197–200` · `bin/pre-push.sh:91–92` · `bin/codex_pergunta.sh:208–219,834–838` · `mensageria/nucleo/migrations/0001_initial.py:4–9`
- **Derivação paralela e formatos.** O inventário classifica selo pelo texto da worktree **e** da base. `agente_nega` oferece ao mesmo juiz apenas o arquivo regular da sua raiz. Um selo novo ausente ali pode ser protegido pelo inventário quando aparece na cópia e ficar sem abertura de Opus se declarado sozinho. O guia também publica `r.rc` ao lado de `r.md.rc`, com formatos distintos. O BACKLOG ainda registra o falso vermelho anterior da sonda. `bin/codex_pergunta.sh:226–231,276–286` · `bin/disjuntor.py:2313–2328` · `app/docs/MODO-CHAT-CODEX.md:24–31` · `app/docs/BACKLOG.md:2504`

## SEM ACHADO

- **`_xwprep` preserva o alvo nos controles e mutantes.** Cada um recebe `M/bin`, deriva `RD` de `M/bin/..` e executa wrapper e disjuntor por esse mesmo `B`. A árvore de estado `A` e o Git fictício `$_tmp/vivo` têm funções separadas. Há uso de `$R/bin` no passe-base deliberado. Nos controles e mutantes, `$R/bin` fornece os arquivos a copiar, e a execução do alvo usa `M/bin`. O `cx12` verifica o sidecar preso e `b3cx_resposta_trava` verifica a espera, a triagem sob trava e a resposta velha sem novo `.id`. Resultados integrais desses casos **[nao verificado]**. `bin/tests/test_disjuntor.sh:1322–1336,1362–1371,1549–1567,1617–1655,1738`
- **Segundo juiz, relógio, ordem de trava e `except`.** Uma função decide a geometria de `final/`, e um validador normaliza a identidade do recibo e do merge. O CLI lê o relógio na borda e o passa ao B3. A guarda nova antecede a vaga e a trava da resposta, e a triagem usa a mesma trava para ler o par. A leitura e compilação do bloco deixam erros subirem, e o hook recusa qualquer rc diferente de zero. A falha de append do `fim` ainda pode ficar silenciosa no wrapper, em trecho preexistente. Corridas efetivas, suite inteira verde, Opus final desta árvore e cumprimento do pré-requisito de pouso **[nao verificado]**. `bin/codex_pergunta.sh:153–182,500–502,619–631,766–795` · `bin/disjuntor.py:626–637,885–899,1326–1331,1370–1385,2985–2996` · `bin/commit_msg.sh:39–41` · `CLAUDE.md:447–457`

## 29/11 05:01 · sessao 21da500e177c · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · leitura · origem=Code

O item (A) fica demonstrado para cada empresa em que `G_IGUAL=sim` e o SHA-256 de `TG_PAI_CURA` é igual. A igualdade de `G` confere os IDs dos colaboradores, os IDs dos mensais e um SHA-256 dos demais campos gravados de cada mensal. `entra` registra o veredito da classificação. A montagem aplica `STATUS_NO_TXT`, e os registros `10` e `11` mostram o que foi emitido. Os totais contam diferenças de registros, com multiplicidade. Uma troca de valor ou data na mesma chave conta uma vez. Uma mudança só de ordem aparece no hash do bloco. `app/ponto/services/fechamento.py:659–677,1880–1886` `app/folha/export.py:539–567,780–838,857–882` `diff_txt.py:58–69`

Validei os dois scripts em memória, com dados sintéticos e as funções de layout e hash da cópia. A execução no banco sombra, a árvore pai e os resultados reais de (A) ficam [nao verificado]. `app/folha/export.py:224–307,539–567`

| Chamada ou contrato | Cura `6a5519eb` | Pai `6b0c2d19` |
|---|---|---|
| `competencia_entregue(..., registro=True)` | `app/folha/export.py:649–687`, `app/folha/models.py:192–226` | [nao verificado] |
| `Empresa.objects.get`, `universo_da_competencia`, consulta e construção do `FechamentoMensal` destacado | `app/colaboradores/models.py:40`, `app/ponto/services/fechamento.py:444–507,615–620,659–677,1880–1886`, `app/ponto/models.py:398–485` | [nao verificado] |
| `classificar_export` e `montar_linhas_export` com os mesmos objetos | `app/folha/export.py:783–838,857–882`, `app/folha/views.py:215–220,270–276` | [nao verificado] |
| `_feriado_no_mensal`, corte de vigência e detecção de `empresas_com_competencia_guardada` | `app/folha/export.py:383–397,1123–1128`, `app/ponto/services/fechamento.py:1688–1700` | [nao verificado] |
| `recalcular_fechamento_mes` para `T`, com propagação de erro | `app/ponto/services/fechamento.py:528–553,659–677,1397–1409`, `sonda_txt.py:54–71` | [nao verificado] |
| `validar_layout_dominio`, `partes_da_linha`, `conteudo_do_txt` e `hash_do_txt` | `app/folha/export.py:224–307,539–567` | [nao verificado] |
| `schema_context`, `transaction.atomic`, cursor e `freeze_time` | Envelope do anexo `sonda_txt.py:5–7,98–119` | Execução [nao verificado] |

### `sonda_txtg.py`

```python
import json
import logging
import sys
from datetime import datetime
from decimal import Decimal
from hashlib import sha256

from django.db import connection, transaction
from django_tenants.utils import schema_context
from freezegun import freeze_time

from colaboradores.models import Empresa
from folha import export
from ponto.models import FechamentoMensal
from ponto.services import fechamento

MES, ANO = 9, 2026
EMPRESAS = (2, 3, 4)
INSTANTE = "2026-11-29T12:00:00-03:00"


def out(tag, **campos):
    print("J " + json.dumps(dict(tag=tag, **campos), sort_keys=True), flush=True)


def codificar_valor(valor):
    if isinstance(valor, Decimal):
        return str(valor)
    if isinstance(valor, datetime):
        return valor.isoformat(timespec="microseconds")
    raise TypeError(f"Tipo de campo nao previsto: {type(valor).__name__}")


def ler_g(eid):
    ids = set(fechamento.universo_da_competencia(MES, ANO, empresa_id=eid)
              .order_by().values_list("pk", flat=True))
    gravados = FechamentoMensal.objects.filter(
        mes=MES, ano=ANO, colaborador_id__in=ids,
    ).select_related("colaborador")

    g, foto = [], {}
    for gravado in gravados:
        cid = gravado.colaborador_id
        if cid in foto:
            raise ValueError(f"emp={eid}: mensal duplicado para colab_id={cid}")
        valores = {
            campo.attname: getattr(gravado, campo.attname)
            for campo in gravado._meta.concrete_fields
            if not campo.primary_key and campo.name != "colaborador"
        }
        g.append(FechamentoMensal(colaborador=gravado.colaborador, **valores))
        serializado = json.dumps(valores, default=codificar_valor, sort_keys=True,
                                 separators=(",", ":"))
        codigo = (gravado.colaborador.codigo_dominio or "").strip()
        foto[cid] = dict(mensal_id=gravado.pk, status=gravado.status,
                         matricula=codigo.zfill(10) if codigo else None,
                         sha256_valores=sha256(serializado.encode("utf-8")).hexdigest())
    return g, foto


def conferir_ramo_historico(eid):
    seletor = getattr(export, "_feriado_no_mensal", None)
    if seletor is not None:
        novo_ramo = seletor(MES, ANO, eid)
    else:
        corte = getattr(export, "_FERIADO_CLASSIFICADO_NO_MENSAL", None)
        novo_ramo = corte is not None and (ANO, MES) >= corte
    if novo_ramo:
        raise ValueError(f"TG emp={eid}: competencia fora do ramo historico")


def emitir_txt(tag, eid, linhas, entra_ids):
    erros = export.validar_layout_dominio(linhas)
    if erros:
        raise ValueError(f"{tag} emp={eid}: layout invalido ({len(erros)}): {erros[0]}")

    conteudo = export.conteudo_do_txt(linhas)
    out(tag + "_HASH", emp=eid, estado="ok", sha256=export.hash_do_txt(conteudo),
        n_linhas=len(linhas), ids_entra=sorted(entra_ids))
    dono = None
    for pos, linha in enumerate(linhas, 1):
        parte = export.partes_da_linha(linha)
        if parte is None:
            raise ValueError(f"{tag} emp={eid} linha={pos}: registro desconhecido")
        if parte["reg"] == "10":
            dono = dict(matricula=parte["matricula"], rubrica=parte["rubrica"])
            out(tag, emp=eid, reg="10", linha=linha, valor=parte["valor"], **dono)
        elif parte["reg"] == "11" and dono is not None and dono["rubrica"] == "8792":
            out(tag, emp=eid, reg="11", linha=linha, data=parte["data"], **dono)
        else:
            raise ValueError(f"{tag} emp={eid} linha={pos}: registro sem dono ou invalido")


def montar(empresa, mensais):
    itens = export.classificar_export(empresa, MES, ANO, fechamentos=mensais)
    linhas, entra_ids = export.montar_linhas_export(
        empresa, MES, ANO, itens=itens, fechamentos=mensais,
    )
    return itens, linhas, entra_ids


def medir_empresa(eid, tem_guarda):
    vigente = export.competencia_entregue(eid, MES, ANO, registro=True)
    if vigente is None:
        out("empresa", emp=eid, vigente_id=None, n_g=0)
        return

    empresa = Empresa.objects.get(pk=eid)
    conferir_ramo_historico(eid)
    g, foto = ler_g(eid)
    itens, linhas, entra_ids = montar(empresa, g)
    ids_classificados = {item["colaborador_id"] for item in itens}
    if len(ids_classificados) != len(itens) or ids_classificados != foto.keys():
        raise ValueError(f"TG emp={eid}: classificacao nao cobre G uma vez por colab")

    out("empresa", emp=eid, vigente_id=vigente.pk, n_g=len(g))
    for cid, valores in sorted(foto.items()):
        out("G", emp=eid, colab_id=cid, entra=cid in entra_ids, **valores)
    emitir_txt("TG", eid, linhas, entra_ids)

    if tem_guarda:
        mensais = list(fechamento.recalcular_fechamento_mes(
            MES, ANO, empresa_id=eid, somente_leitura=True, retornar_objeto=True,
            propagar_falha=True,
        ).values())
        _, linhas_t, entra_t = montar(empresa, mensais)
        emitir_txt("T", eid, linhas_t, entra_t)


def main():
    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute(
                "SELECT current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cursor.fetchone() != ("sombra", "juliani", "on"):
                raise RuntimeError("A sonda exige banco sombra, schema juliani e READ ONLY")

        nivel = logging.root.manager.disable
        logging.disable(sys.maxsize)
        try:
            with freeze_time(INSTANTE):
                tem_guarda = callable(getattr(fechamento, "empresas_com_competencia_guardada", None))
                out("rodada", mes=MES, ano=ANO, instante=INSTANTE, guarda=tem_guarda)
                for eid in EMPRESAS:
                    medir_empresa(eid, tem_guarda)
        finally:
            logging.disable(nivel)
    out("fim")


main()
```

### `diff_txtg.py`

```python
import json
import sys
from collections import Counter, defaultdict
from hashlib import sha256
from itertools import zip_longest

EMPRESAS = (2, 3, 4)
RODADA = (9, 2026, "2026-11-29T12:00:00-03:00")
TAGS_HASH = {"TG_HASH": "TG", "T_HASH": "T"}
REGISTROS = ("10", "11")
NAO_VERIFICADO = "[nao verificado]"


def guardar_unico(destino, chave, d, caminho):
    if chave in destino:
        raise ValueError(f"{caminho}: registro duplicado tag={d['tag']} chave={chave}")
    destino[chave] = d


def ler(caminho):
    rodada, fim = None, False
    empresas, hashes = {}, {}
    g, linhas = defaultdict(dict), defaultdict(list)
    with open(caminho, encoding="utf-8") as arquivo:
        for linha in arquivo:
            if not linha.startswith("J "):
                continue
            d = json.loads(linha[2:])
            tag = d["tag"]
            if fim:
                raise ValueError(f"{caminho}: registro apos fim")
            if tag == "fim":
                fim = True
                continue
            if tag == "rodada":
                if rodada is not None:
                    raise ValueError(f"{caminho}: rodada duplicada")
                rodada = (d["mes"], d["ano"], d["instante"], d["guarda"])
                continue

            emp = d["emp"]
            if emp not in EMPRESAS:
                raise ValueError(f"{caminho}: empresa fora do escopo {emp}")
            if tag == "empresa":
                guardar_unico(empresas, emp, d, caminho)
            elif tag == "G":
                guardar_unico(g[emp], d["colab_id"], d, caminho)
            elif tag in TAGS_HASH:
                guardar_unico(hashes, (TAGS_HASH[tag], emp), d, caminho)
            elif tag in ("TG", "T") and d["reg"] in REGISTROS:
                linhas[tag, emp].append(d)
            else:
                raise ValueError(f"{caminho}: registro invalido tag={tag} emp={emp}")

    if (not fim or rodada is None or rodada[:3] != RODADA
            or type(rodada[3]) is not bool or set(empresas) != set(EMPRESAS)):
        raise ValueError(f"{caminho}: rodada incompleta ou fora do escopo")

    vigentes = {emp for emp, meta in empresas.items() if meta["vigente_id"] is not None}
    blocos = ("TG", "T") if rodada[3] else ("TG",)
    esperados = {(tag, emp) for emp in vigentes for tag in blocos}
    if set(hashes) != esperados or set(linhas) - esperados or set(g) - vigentes:
        raise ValueError(f"{caminho}: blocos incompletos ou fora do escopo")

    for emp, meta in empresas.items():
        if meta["n_g"] != len(g[emp]):
            raise ValueError(f"{caminho}: n_g inconsistente emp={emp}")
    for (tag, emp), meta in hashes.items():
        registros = linhas[tag, emp]
        # Reconstrói os mesmos bytes a partir dos registros J, na ordem de emissão.
        conteudo = "".join(d["linha"] + "\r\n" for d in registros)
        if (meta["estado"] != "ok" or meta["n_linhas"] != len(registros)
                or meta["sha256"] != sha256(conteudo.encode("utf-8")).hexdigest()):
            raise ValueError(f"{caminho}: hash ou contagem invalida bloco={tag} emp={emp}")
        ids_entra = meta["ids_entra"]
        if len(ids_entra) != len(set(ids_entra)):
            raise ValueError(f"{caminho}: ids_entra duplicados bloco={tag} emp={emp}")
        if tag == "TG" and set(ids_entra) != {cid for cid, d in g[emp].items() if d["entra"]}:
            raise ValueError(f"{caminho}: ids_entra de TG nao conferem com G emp={emp}")
    return empresas, g, hashes, linhas


def sim_nao(igual):
    return "sim" if igual else "nao"


def comparar_g(emp, pai, cura):
    ids_pai = {cid: d["mensal_id"] for cid, d in pai.items()}
    ids_cura = {cid: d["mensal_id"] for cid, d in cura.items()}
    valores_pai = {cid: d["sha256_valores"] for cid, d in pai.items()}
    valores_cura = {cid: d["sha256_valores"] for cid, d in cura.items()}
    ids_iguais = ids_pai == ids_cura
    valores_iguais = valores_pai == valores_cura
    print(f"emp={emp} G_IGUAL={sim_nao(ids_iguais and valores_iguais)} "
          f"G_IDS_IGUAIS={sim_nao(ids_iguais)} G_VALORES_IGUAIS={sim_nao(valores_iguais)} "
          f"n_g_pai={len(pai)} n_g_cura={len(cura)}")


def agrupar(registros):
    grupos = defaultdict(Counter)
    for d in registros:
        chave = (d["matricula"], d["rubrica"], d["reg"])
        grupos[chave][d["linha"]] += 1
    return grupos


def comparar_txt(rotulo, emp, hash_a, linhas_a, hash_b, linhas_b):
    a, b = hash_a["sha256"], hash_b["sha256"]
    print(f"emp={emp} {rotulo} HASH_IGUAL={sim_nao(a == b)} antes={a} depois={b}")
    entra_a, entra_b = set(hash_a["ids_entra"]), set(hash_b["ids_entra"])
    print(f"emp={emp} {rotulo} ENTRA", json.dumps({
        "so_antes": sorted(entra_a - entra_b), "so_depois": sorted(entra_b - entra_a),
    }))
    grupos_a, grupos_b = agrupar(linhas_a), agrupar(linhas_b)
    contagem = Counter()
    for chave in sorted(grupos_a.keys() | grupos_b.keys()):
        matricula, rubrica, reg = chave
        antes = grupos_a.get(chave, Counter())
        depois = grupos_b.get(chave, Counter())
        removidas = sorted((antes - depois).elements())
        adicionadas = sorted((depois - antes).elements())
        for velha, nova in zip_longest(removidas, adicionadas):
            print(rotulo, f"REG{reg}", json.dumps([emp, matricula, rubrica, velha, nova]))
            contagem[reg] += 1
    print(f"emp={emp} {rotulo} DIFF_10={contagem['10']} DIFF_11={contagem['11']}")
    return sum(contagem.values())


def main(pai_out="txtg_pai.out", cura_out="txtg_cura.out"):
    ep, gp, hp, lp = ler(pai_out)
    ec, gc, hc, lc = ler(cura_out)
    diff_tg = diff_t = comparaveis_tg = comparaveis_t = 0
    for emp in EMPRESAS:
        tg, t = ("TG", emp), ("T", emp)
        if tg in hp and tg in hc:
            comparar_g(emp, gp[emp], gc[emp])
            diff_tg += comparar_txt("TG_PAI_CURA", emp, hp[tg], lp[tg], hc[tg], lc[tg])
            comparaveis_tg += 1
        else:
            print(f"emp={emp} G_IGUAL={NAO_VERIFICADO} TG_HASH_IGUAL={NAO_VERIFICADO} "
                  f"vigente_pai={ep[emp]['vigente_id']} vigente_cura={ec[emp]['vigente_id']}")

        if t in hc:
            diff_t += comparar_txt("TCURA_TGCURA", emp, hc[t], lc[t], hc[tg], lc[tg])
            comparaveis_t += 1

    n = len(EMPRESAS)
    print(f"EMPRESAS_COMPARAVEIS_TG_PAI_CURA={comparaveis_tg}/{n}")
    print(f"EMPRESAS_COMPARAVEIS_TCURA_TGCURA={comparaveis_t}/{n}")
    print(f"DIFF_TG_PAI_CURA={diff_tg}")
    print(f"DIFF_TCURA_TGCURA={diff_t}")


if __name__ == "__main__":
    main(*sys.argv[1:])
```

## 29/11 04:54 · sessao 6c1c842ba762 · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · leitura · origem=Code

**O `T0` da cura usa um recorte diferente do da guarda.** A sonda chama `montar_linhas_export` sem injetar mensais. Na cópia, a classificação consulta todos os mensais gravados da empresa e da competência, e o montador consulta essa mesma base com o filtro `STATUS_NO_TXT`. A guarda parte dos IDs de `universo_da_competencia` das empresas com vigente e busca os mensais gravados desses IDs. A igualdade efetiva entre os conjuntos da rodada está [nao verificado]. No pai, a sonda faz a mesma chamada sem injeção. O recorte que o exportador do pai efetivamente consultou está [nao verificado]. `sonda_txt.py:54–71` `app/folha/export.py:780,807–816,877–882` `app/ponto/services/fechamento.py:615–620,659–677,1662–1668,1688–1700`

**Para (A) medir a mesma fonte guardada**, fixe por empresa com vigente o conjunto de mensais gravados de 09/2026 cujos `colaborador_id` pertencem ao universo da guarda. Aplique esse mesmo conjunto, com os mesmos valores gravados, aos dois lados **antes** da classificação e da montagem pelo ramo histórico. Preserve todos os status na entrada da classificação e deixe `STATUS_NO_TXT` para o montador. O filtro é pelo ID do colaborador no mensal gravado. Uma interseção dos IDs que já entraram descartaria justamente as entradas e saídas que (A) precisa detectar. `app/ponto/services/fechamento.py:490–507,615–620,659–677` `app/folha/export.py:807–838,868–882,1123–1128`

A saída existente permite comparar os `10`, os `11` e os SHA-256 dos blocos inteiros. Em `T`, os IDs que entram vêm de `H` com `status="entra"`. Em `T0`, há só `n_entra`. Em `V`, há as matrículas com registro quando o conteúdo é legível. Faltam a correspondência ID–matrícula e o conteúdo bruto para aplicar o recorte e calcular seu SHA-256 a partir desses `.out`. O aval de (A) sobre a fonte guardada e os totais da rodada ficam [nao verificado]. `sonda_txt.py:34–50,62–95` `app/folha/export.py:224–255,539–567,807–838`

O comparador usa o `V` da cura como referência comum de (C) e mostra a igualdade dos hashes de `V` entre as duas saídas. Cada total final soma as diferenças de registros `10` e `11` nas empresas comparáveis. Uma troca de valor ou data conta uma vez, como no comparador original. `diff_txt.py:58–69,85–104` `sonda_txt.py:73–87`

```python
# diff_txt0.py
import json
import sys
from collections import Counter, defaultdict
from itertools import zip_longest

EMPRESAS = (2, 3, 4)
BLOCOS = ("T", "T0", "V")
TAGS_HASH = {tag + "_HASH": tag for tag in BLOCOS}
CAMPO_POR_REG = {"10": "valor", "11": "data"}
NAO_VERIFICADO = "[nao verificado]"


def ler(caminho):
    universo, n_entra, hashes = {}, {}, {}
    linhas = defaultdict(lambda: defaultdict(Counter))
    ids_entram_t = defaultdict(set)
    rodada = None
    fim = False
    with open(caminho, encoding="utf-8") as arquivo:
        for linha in arquivo:
            if not linha.startswith("J "):
                continue
            d = json.loads(linha[2:])
            tag = d["tag"]
            if fim:
                raise ValueError(f"{caminho}: registro apos fim")
            if tag == "fim":
                fim = True
            elif tag == "rodada":
                if rodada is not None:
                    raise ValueError(f"{caminho}: rodada duplicada")
                rodada = (d["mes"], d["ano"], d["instante"])
            elif tag == "universo":
                emp = d["emp"]
                ids = frozenset(d["ids"])
                if len(ids) != d["n"] or emp in universo:
                    raise ValueError(f"{caminho}: universo invalido na emp={emp}")
                universo[emp] = ids
                n_entra["T", emp] = d["n_entra"]
            elif tag == "universo0":
                chave = ("T0", d["emp"])
                if chave in n_entra:
                    raise ValueError(f"{caminho}: universo0 duplicado {chave}")
                n_entra[chave] = d["n_entra"]
            elif tag in TAGS_HASH:
                chave = (TAGS_HASH[tag], d["emp"])
                if chave in hashes:
                    raise ValueError(f"{caminho}: hash duplicado {chave}")
                hashes[chave] = d
            elif tag in BLOCOS:
                reg = d["reg"]
                chave = (d["matricula"], d["rubrica"], reg)
                linhas[tag, d["emp"]][chave][d[CAMPO_POR_REG[reg]]] += 1
            elif tag == "H" and d["tipo"] == "classificacao" and d["status"] == "entra":
                ids = ids_entram_t[d["emp"]]
                if d["colab"] in ids:
                    raise ValueError(f"{caminho}: ID entra duplicado na emp={d['emp']}")
                ids.add(d["colab"])

    esperadas = {(tag, emp) for tag in BLOCOS for emp in EMPRESAS}
    esperadas_n_entra = {(tag, emp) for tag in ("T", "T0") for emp in EMPRESAS}
    if (not fim or rodada is None or rodada[:2] != (9, 2026)
            or set(universo) != set(EMPRESAS) or set(hashes) != esperadas
            or set(n_entra) != esperadas_n_entra or set(linhas) - esperadas
            or set(ids_entram_t) - set(EMPRESAS)):
        raise ValueError(f"{caminho}: saida incompleta ou fora do escopo")

    for chave, meta in hashes.items():
        tag, emp = chave
        registros = linhas[chave]
        n = sum(sum(c.values()) for c in registros.values())
        if n != meta["n_linhas"]:
            raise ValueError(f"{caminho}: contagem de registros inconsistente {chave}")
        if meta["estado"] == "ok":
            if not meta["sha256"]:
                raise ValueError(f"{caminho}: SHA-256 ausente {chave}")
        elif tag != "V" or n or meta["sha256"] is not None:
            raise ValueError(f"{caminho}: bloco em estado invalido {chave}")
        if tag == "T" and len(ids_entram_t[emp]) != n_entra[chave]:
            raise ValueError(f"{caminho}: contagem de IDs entra inconsistente {chave}")
        meta["registros"] = registros
        meta["n_entra"] = n_entra.get(chave, NAO_VERIFICADO)
        meta["ids_entram"] = sorted(ids_entram_t[emp]) if tag == "T" else NAO_VERIFICADO
    return rodada, universo, hashes


def sim_nao(igual):
    return "sim" if igual else "nao"


def imprimir_diff(rotulo, emp, antes, depois):
    contagem = Counter()
    for chave in sorted(antes.keys() | depois.keys()):
        matricula, rubrica, reg = chave
        a = antes.get(chave, Counter())
        b = depois.get(chave, Counter())
        for velho, novo in zip_longest(sorted((a - b).elements()),
                                       sorted((b - a).elements())):
            tipo = "LINHA" if reg == "10" else "DATA"
            print(rotulo, tipo, json.dumps([emp, matricula, rubrica, velho, novo]))
            contagem[reg] += 1
    return contagem


def imprimir_hash(rotulo, emp, antes, depois):
    comparavel = antes["estado"] == depois["estado"] == "ok"
    a, b = antes["sha256"], depois["sha256"]
    igual = sim_nao(a == b) if comparavel else "incomparavel"
    print(f"emp={emp} {rotulo} HASH_IGUAL={igual} sha256_antes={a} sha256_depois={b} "
          f"estado_antes={antes['estado']} estado_depois={depois['estado']}")
    return comparavel


def comparar(rotulo, emp, antes, depois):
    print(f"emp={emp} {rotulo} ENTRA", json.dumps({
        lado: {"n_entra": bloco["n_entra"], "ids": bloco["ids_entram"]}
        for lado, bloco in (("antes", antes), ("depois", depois))
    }))
    if not imprimir_hash(rotulo, emp, antes, depois):
        print(f"emp={emp} {rotulo} REGISTROS=incomparavel")
        return None

    a, b = antes["registros"], depois["registros"]
    ma = {mat for mat, _, reg in a if reg == "10"}
    mb = {mat for mat, _, reg in b if reg == "10"}
    print(f"emp={emp} {rotulo} MATRICULAS_COM_REG10", json.dumps({
        "n_antes": len(ma), "n_depois": len(mb),
        "so_antes": sorted(ma - mb), "so_depois": sorted(mb - ma),
    }))
    contagem = imprimir_diff(rotulo, emp, a, b)
    print(f"emp={emp} {rotulo} DIFF_10={contagem['10']} DIFF_11={contagem['11']}")
    return contagem


def main(pai_out="txt_pai.out", cura_out="txt_cura.out"):
    rp, up, pai = ler(pai_out)
    rc, uc, cura = ler(cura_out)
    if rp != rc:
        raise ValueError("Competencia ou instante diferente entre pai e cura")

    totais = defaultdict(Counter)
    comparaveis = Counter()
    rotulos = ("T0_PAI_CURA", "TCURA_T0CURA", "T0PAI_V", "T0CURA_V")
    for emp in EMPRESAS:
        print(f"emp={emp} UNIVERSO_IGUAL={sim_nao(up[emp] == uc[emp])} "
              f"n_pai={len(up[emp])} n_cura={len(uc[emp])}")
        t0_pai, t0_cura = pai["T0", emp], cura["T0", emp]
        v = cura["V", emp]
        imprimir_hash("V_PAI_CURA", emp, pai["V", emp], v)
        pares = ((t0_pai, t0_cura), (cura["T", emp], t0_cura), (t0_pai, v), (t0_cura, v))
        for rotulo, (antes, depois) in zip(rotulos, pares):
            contagem = comparar(rotulo, emp, antes, depois)
            if contagem is not None:
                totais[rotulo].update(contagem)
                comparaveis[rotulo] += 1

    for rotulo in rotulos:
        total = totais[rotulo]
        print(f"{rotulo} DIFF_10={total['10']} DIFF_11={total['11']} "
              f"EMPRESAS_COMPARAVEIS={comparaveis[rotulo]}/{len(EMPRESAS)}")
    print(f"DIFF_T0_PAI_CURA={sum(totais['T0_PAI_CURA'].values())}")
    print(f"DIFF_TCURA_T0CURA={sum(totais['TCURA_T0CURA'].values())}")
    print(f"DIFF_T0CURA_V={sum(totais['T0CURA_V'].values())}")


if __name__ == "__main__":
    main(*sys.argv[1:])
```

_9096 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
