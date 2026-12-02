# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 18:56** · publicado em **02/12/2026 18:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 18:56 · sessao 42528f754d38 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 1

**#2 — O executor ainda aceita morte pelo motivo errado.** O c17 marca a negativa de `_varre` dentro de `_solta` e `_parada`, exige passo nomeado e detecta o `Traceback` da leitura da mensagem na CLI instrumentada. A marca e o julgamento ficam no selo. Em produção, `julga_b3` ganhou uma linha de trilha no `except` que já existia. `bin/tests/test_b3_solta_sozinho.sh:102` `bin/tests/test_b3_solta_sozinho.sh:124` `bin/tests/test_b3_solta_sozinho.sh:1250` `bin/tests/test_b3_solta_sozinho.sh:1294` `bin/disjuntor.py:1552` `bin/disjuntor.py:3652`

- **`registros-da-foto-lida`**. Com persistência simulada em memória, o controle devolveu `4` e gravou W. O mutante devolveu `0` e também gravou W. A cópia intacta, com falha só na publicação final, devolveu o mesmo `0` e deixou W ausente. Nos dois últimos casos o selo chega ao passo `4`. Os rastros `estado nao gravado` e `B3: transicao nao gravada` ficam fora do filtro do executor. `bin/disjuntor.py:388` `bin/disjuntor.py:395` `bin/disjuntor.py:1457` `bin/disjuntor.py:1477` `bin/disjuntor.py:1943` `bin/tests/test_b3_solta_sozinho.sh:1136` `bin/tests/test_b3_solta_sozinho.sh:1140` `bin/tests/test_b3_solta_sozinho.sh:1251` `bin/tests/test_b3_solta_sozinho.sh:1483`
- **`nova-incompleta`**. A falha de `_ag a1` segue para `_solta` porque o retorno da montagem da aprovação é descartado. Simulei essa falha com o merge ainda parado. O passo `2` saiu sem marca e o executor aceitou a morte. Uma recusa antecipada `rc 4` do merge também chega ao mesmo passo sem acionar o filtro de `rc`. `bin/tests/test_b3_solta_sozinho.sh:68` `bin/tests/test_b3_solta_sozinho.sh:129` `bin/tests/test_b3_solta_sozinho.sh:1257` `bin/tests/test_b3_solta_sozinho.sh:1302` `bin/tests/test_b3_solta_sozinho.sh:1418` `bin/disjuntor.py:3649`
- **`fase3-so-com-amarra`**. `_merge_intercala` chama a porta via `python3 -`, que passa direto pelo shim Python. Depois de a ação intercalada passar, simulei `rc 0` da regressão e `rc 1` de uma queda. Ambos viraram passo `4` e foram aceitos. `_pretool_oserror` usa a mesma entrada fora da instrumentação. `bin/tests/test_b3_solta_sozinho.sh:355` `bin/tests/test_b3_solta_sozinho.sh:1016` `bin/tests/test_b3_solta_sozinho.sh:1033` `bin/tests/test_b3_solta_sozinho.sh:1042` `bin/tests/test_b3_solta_sozinho.sh:1248` `bin/tests/test_b3_solta_sozinho.sh:1464`

**#3 — Curado na rota de CLI do selo.** A produção enfileira `B3-GRAVA` junto ao acréscimo em `reprovados` e publica o recibo depois de `os.replace`, ainda sob a trava. O selo exige obra, chave e ID da chamada no recibo, além de `rc 0` e stdout vazio. Em memória, a prova deu `0` para a gravação própria e `1` para revarredura, gravação com outra identidade, coincidência em `liberado` e negativa após gravar. O recibo nasce no código da porta. Seu consumidor de prova está no selo. `bin/disjuntor.py:388` `bin/disjuntor.py:398` `bin/disjuntor.py:1370` `bin/disjuntor.py:1450` `bin/disjuntor.py:3065` `bin/tests/test_b3_solta_sozinho.sh:780` `bin/tests/test_b3_solta_sozinho.sh:785` `bin/tests/test_b3_solta_sozinho.sh:1187`

**Mão única.** `agente_nega` concentra o julgamento de admissão e carrega `fechada` do wrapper. `estados_b3` faz um `julga_b3` final e aplica `estado_b3` à mesma decisão para todas as obras. `_com_estado` publica o estado sob `flock`; `trilha` emite os recibos de produção. PreToolUse, Stop e CLI do merge passam `agora` da borda. O timestamp de emissão de `B3-GRAVA` vem do `datetime.now()` já existente em `trilha`, dentro da trava quando chamado por `_anuncia`. O delta acrescenta uma emissão ao `except` existente de `julga_b3`. `bin/disjuntor.py:209` `bin/disjuntor.py:351` `bin/disjuntor.py:1293` `bin/disjuntor.py:1450` `bin/disjuntor.py:1552` `bin/disjuntor.py:1569` `bin/disjuntor.py:2847` `bin/disjuntor.py:2906` `bin/disjuntor.py:3169` `bin/disjuntor.py:3657` `bin/hook_stop_fila1.py:1572`

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `tool_use_id`, `_CHAMADA_DA_BORDA`, `chamada` | `_pretool_sh` gera o ID da fixture. `_pretool` copia o ID do payload para a global. `decide_b3` normaliza ou gera a identidade sintética. `bin/tests/test_b3_solta_sozinho.sh:780` `bin/disjuntor.py:3065` `bin/disjuntor.py:1295` | `decide_b3` lê a global e monta o recibo. `efeito.py` lê o ID esperado e o recibo. `bin/disjuntor.py:1295` `bin/disjuntor.py:1373` `bin/tests/test_b3_solta_sozinho.sh:785` |
| `B3-GRAVA`, `FALHA`, stdout | `_anuncia` publica o recibo por `trilha`. `julga_b3` e `main_pretool` emitem os rastros de falha. `_nega` escreve o JSON. O falso do selo escreve recibo e negativa na fixture. `bin/disjuntor.py:1450` `bin/disjuntor.py:1554` `bin/disjuntor.py:3046` `bin/disjuntor.py:3199` `bin/tests/test_b3_solta_sozinho.sh:1169` | `efeito.py` casa o recibo e exige stdout vazio. O shim Python lê dois padrões de `FALHA`. O painel lê a trilha por evento e trata `FALHA relato_negacao` no seu contador. `bin/tests/test_b3_solta_sozinho.sh:785` `bin/tests/test_b3_solta_sozinho.sh:1251` `bin/disjuntor.py:3248` `bin/disjuntor.py:3267` |
| `subagent_type`, `prompt`, `PAPEL`, `model`, `ARQUIVOS`, `DESPACHO` | O payload fornece os três campos externos. O pedido carrega `PAPEL` e `ARQUIVOS`. O selo monta o payload e injeta `DESPACHO` no RELATO da fixture. Escritor externo de `DESPACHO` **[nao verificado]**. `bin/tests/test_agente_no_modelo.sh:76` `bin/tests/test_agente_no_modelo.sh:232` `bin/tests/test_agente_no_modelo.sh:243` | `_pretool` usa tipo e prompt na varredura e no censo. `agente_nega` interpreta papel e modelo, `_arquivos_do_brief` lê caminhos e `_despacho_excecao` lê o RELATO. O recado `AGENTE NEGADO` pede escrita pela sessão. A linha automática de negativa passa por `no_relato`. `bin/disjuntor.py:2873` `bin/disjuntor.py:2891` `bin/disjuntor.py:2906` `bin/disjuntor.py:3103` `bin/disjuntor.py:2794` `bin/disjuntor.py:310` |
| `b3[obra]`, `reprovados`, `liberado`, `rearmado`, `codex`, `disparado` | `decide_b3` conta, dispara e arquiva; migração e rearme arquivam e limpam listas ativas. `_com_estado` publica. `bin/disjuntor.py:879` `bin/disjuntor.py:1370` `bin/disjuntor.py:1406` `bin/disjuntor.py:1433` `bin/disjuntor.py:1675` `bin/disjuntor.py:388` | Decisão, rearme, triagem e `_candidata_solta`. `liberado` agrega chaves de reprovação, triagem Codex e aprovação consumida. A prova de autoria lê só o recibo. `bin/disjuntor.py:1222` `bin/disjuntor.py:1368` `bin/disjuntor.py:1406` `bin/disjuntor.py:1489` `bin/disjuntor.py:1673` `bin/tests/test_b3_solta_sozinho.sh:787` |
| `arvores_reprovadas`, `arvores_completas`, `arvore_solta`, `reps_solta`, `consumidas`, `foto_toda`, `registros` | `_b3_nova` inicializa a completude. `decide_b3` mantém histórico, amarra, consumo e fotos. O rearme remove amarra e alcance. `_b3set` altera a fixture. `bin/disjuntor.py:1033` `bin/disjuntor.py:1330` `bin/disjuntor.py:1365` `bin/disjuntor.py:1375` `bin/disjuntor.py:1409` `bin/disjuntor.py:1447` `bin/disjuntor.py:1477` `bin/disjuntor.py:1678` `bin/tests/test_b3_solta_sozinho.sh:863` | `_historico_b3` valida histórico e completude. `julga_b3` repassa as fotos e `estado_b3` projeta `registro` para toda obra e `arvore` para a amarrada. O merge compara registros e re-prova a amarra. `bin/disjuntor.py:1040` `bin/disjuntor.py:1429` `bin/disjuntor.py:1556` `bin/disjuntor.py:1590` `bin/disjuntor.py:1923` `bin/disjuntor.py:1943` |
| `triagem.log`, `b3_triagem_linhas`, `b3_sem_obra_obs` | `_triagem_sob_trava` apenda a volta. `_triagens` atualiza o contador. `_anota_sem_obra` acrescenta observações. O shim injeta a volta de W na fixture. `bin/disjuntor.py:1194` `bin/disjuntor.py:1243` `bin/disjuntor.py:3448` `bin/tests/test_b3_solta_sozinho.sh:1136` | `_triagens` lê trilha e contador para decisão e rearme. `_b3_sem_obra` lê as observações pelo predicado compartilhado. `bin/disjuntor.py:1213` `bin/disjuntor.py:1332` `bin/disjuntor.py:1662` `bin/disjuntor.py:3483` |
| `pre.n`, pedido JSON, `shim.n`, `shim.feito`, `shim.rc`, `preparo.falhou`, `portas.log`, `ctl_portas_*`, `falhas`, `CASOS`, passo | Os auxiliares do selo escrevem contador, pedido, marcas e retornos. O shim Python escreve `portas.log`, `_mutante` guarda o controle e `_falha` incrementa `falhas`. As declarações fornecem `CASOS` e o passo. `bin/tests/test_b3_solta_sozinho.sh:31` `bin/tests/test_b3_solta_sozinho.sh:102` `bin/tests/test_b3_solta_sozinho.sh:741` `bin/tests/test_b3_solta_sozinho.sh:778` `bin/tests/test_b3_solta_sozinho.sh:1228` `bin/tests/test_b3_solta_sozinho.sh:1258` `bin/tests/test_b3_solta_sozinho.sh:1284` | `_pretool_sh` e `_pretool_roda_sh` compartilham `pre.n`; a CLI lê o JSON. `_shim_ok` lê marca e retorno. `_mutante` lê catálogo, marca, trilhas, `rc` e passo. `_auto` lê a variação de `falhas`. `bin/tests/test_b3_solta_sozinho.sh:760` `bin/tests/test_b3_solta_sozinho.sh:797` `bin/tests/test_b3_solta_sozinho.sh:1265` `bin/tests/test_b3_solta_sozinho.sh:1285` `bin/tests/test_b3_solta_sozinho.sh:1304` `bin/tests/test_b3_solta_sozinho.sh:1499` `bin/disjuntor.py:3165` |

## FILA

- **Agent, tipo literal e papel.** `general-purpose`, campo ausente e `""` entram na guarda. Verificação, leitura, censo, sonda, espera e ausência de papel recebem o recado se chegarem a `agente_nega`. Com o modelo da sessão, cópia e caminho permitido, o construtor passa. O `verificador` literal passa com declaração reconhecida ou leitura final e `inherit`, sujeito às demais guardas. Em memória, `General-Purpose` e `" general-purpose "` com papel `verificar` passaram pelo hook, enquanto `Verificador` sem papel explícito foi recusado e, com papel explícito, passou sem varrer. A interpretação dessas grafias pelo harness **[nao verificado]**. `bin/disjuntor.py:2818` `bin/disjuntor.py:2908` `bin/disjuntor.py:2927` `bin/disjuntor.py:2952` `bin/disjuntor.py:3106` `bin/disjuntor.py:3122` `bin/tests/test_agente_no_modelo.sh:234`
- **Agent, declaração e saída antecipada.** O regex aceita Markdown e caixa mista, captura a primeira sequência de letras e aceita `construir-extra` como `construir` mesmo com `PAPEL: verificar` depois. `ARQUIVOS` mistos passam se ao menos um caminho casar, conforme a regra escrita. Censo ou B1 podem negar antes de `NEG_GERAL`. Em memória, com `agent_id`, transcript localizado e falha de leitura do estado no B1, um pedido `general-purpose` sem cópia saiu com `rc 0` e stdout vazio antes de `agente_nega`. A chave desligada também pula esse juiz. Abertura efetiva em produção **[nao verificado]**. `bin/disjuntor.py:578` `bin/disjuntor.py:600` `bin/disjuntor.py:2756` `bin/disjuntor.py:2910` `bin/disjuntor.py:2952` `bin/disjuntor.py:3085` `bin/disjuntor.py:3122` `bin/disjuntor.py:3171` `bin/disjuntor.py:3184` `CLAUDE.md:338`
- **Limites do recibo.** O casamento por `split()` rejeita uma identidade válida com espaço, como `O9 (C)`. O ID é normalizado e truncado a 80 caracteres. Em chamadas Python no mesmo processo, a global conserva o último ID após o retorno. O hook configurado roda pela CLI em processo próprio. Formato, unicidade e eventual reuso de IDs pelo harness em produção **[nao verificado]**. `bin/disjuntor.py:640` `bin/disjuntor.py:1295` `bin/disjuntor.py:3051` `bin/disjuntor.py:3065` `bin/tests/test_b3_solta_sozinho.sh:787` `.claude/settings.json:62`
- **C1 e segunda varredura.** `fase3-so-amarradas` voltou a selecionar pela `arvore`, já que toda obra recebe `registro`. `registros-da-foto-lida` troca a origem da foto e tem cenário próprio de W nascendo na fase final. Essas costuras são do selo. No rearme intercalado, a segunda varredura exige apenas `rc 0` e stdout vazio, portanto uma resposta muda ainda satisfaz essa etapa. `bin/disjuntor.py:1590` `bin/disjuntor.py:1937` `bin/tests/test_b3_solta_sozinho.sh:796` `bin/tests/test_b3_solta_sozinho.sh:922` `bin/tests/test_b3_solta_sozinho.sh:1131` `bin/tests/test_b3_solta_sozinho.sh:1462` `bin/tests/test_b3_solta_sozinho.sh:1483`

Os cinco blobs da cópia batem com os índices novos do delta. Verifiquei a sintaxe dos quatro selos em Bash e rodei as sondas citadas em memória, com I/O simulado. Hash do commit, execução integral dos selos, resultado dos demais mutantes e estado de produção **[nao verificado]**. [nao verificado]

## 02/12 18:56 · sessao 8dffb127d414 · CLAUDE-MD-ENXUTO-2 · leitura · origem=Code

| Trecho | Destino | Tokens de regra e selos | Gatilho | Prova |
|---|---|---|---|---|
| CLAUDE.md:255 | FICA | — | Todo turno | Título da conduta geral. CLAUDE.md:255–256. |
| CLAUDE.md:256–262 | FICA | SIMPLIFICA-V3-2211-1726, LEI-AKITA | Todo turno | Precedência geral, limites de atuação e classificação de risco antes de agir. A classificação detalhada vem do juiz único. app/docs/CORTES.md:630, bin/mao_unica.py:22–34. |
| CLAUDE.md:263–269 | SKILL paradas-e-avais | CUSTO-DE-COORDENACAO-F1, SIMPLIFICA-V3-2211-1726, LEI-AKITA | Dimensionar revisão, tratar Stop/B3, cota ou certificação | Ritos condicionados ao risco ou à etapa. app/docs/CORTES.md:626–630, CLAUDE.md:129. |
| CLAUDE.md:270–275 | SKILL paradas-e-avais | PAREI-DE-LEI-NAO-DEVOLVE-TURNO, PAREI-SO-LEI, AUTONOMIA-DE-CODIGO, ACELERAR-PELA-LEI, CURA-MAIS-RESTRITIVA, DINHEIRO-EM-COMPETENCIA-ABERTA, ESPERA-SEM-TURNO, PRE-APROVADOS, REPROVA-E-DESENHO, S-BATIDA, S-ESCALA, CORTES-DOS-CONTRATOS, lap-45, lap-46, lap-17, lap-16, lap-11, lap-49, `test_disjuntor.sh`, `test_hook_parei_so_lei.sh` | Consultar normas de parada, aval ou autonomia | Índice de regras usadas nesses incidentes. app/docs/LAPIDES.md:520–537, CLAUDE.md:270–275. |
| CLAUDE.md:276–277 | SKILL paradas-e-avais | — | Declarar parada ou espera | Formato de registro para uma trava nomeada ou produtor vivo. bin/hook_stop_fila1.py:896,1582. |
| CLAUDE.md:278–281 | FICA | LEI-AKITA | Todo turno | Limites gerais do aval. A trava do gravado de exportada foi restringida às competências na `GUARDA_COMPETENCIA`. CLAUDE.md:37–38,489–498, app/docs/LEIS.md:156. |
| CLAUDE.md:282–287 | SKILL paradas-e-avais | L-117, L-NNN | Encontrar lacuna de lei ou conflito de autoridades | A moratória e o registro no RELATO se aplicam quando surge essa pergunta. app/docs/LEIS.md:138. |
| CLAUDE.md:288–292 | SKILL paradas-e-avais | ERRO-BOBO | Mudar desenho ou receber reprovação final | B3 incide no merge de mão única. app/docs/CORTES.md:628–630, bin/disjuntor.py:1299–1308. |
| CLAUDE.md:293–299 | SKILL paradas-e-avais | — | Decidir implementação, declarar juiz já medido ou escolher cura | Autonomia para decisões técnicas e declaração sujeita a três medidas. CLAUDE.md:293–299, app/docs/CORTES.md:563. |
| CLAUDE.md:300–312 | SKILL paradas-e-avais | PRE-APROVADO, PRE-APROVADO-AMPLIA, L-099, ESMERIL-V2, ERRO-BOBO | Executar rotina pré-aprovada, remarcar volta ou distribuir vagas | Permissões por ação. O registro de ato já executado vai ao FABRICANTE pela regra vigente de duas filas. CLAUDE.md:300–312,525–527, app/docs/FABRICANTE.md:96–99. |
| CLAUDE.md:313–314 | SKILL fila-e-dossie | — | Avançar a fila 1 ou encontrar portão | Próxima obra depende do estado da fila e da trava. bin/hook_stop_fila1.py:291–292,337–342. |
| CLAUDE.md:315–316 | SKILL fechar-marco | — | Fechar marco | Medidas exigidas no marco. CLAUDE.md:315. |
| CLAUDE.md:317–323 | SKILL raias-e-pouso | FILA-2-EM-RAIA-PROPRIA, POUSO-EM-COMBOIO, SUITE-UMA-VEZ-POR-ARVORE, RAIA-NAO-FICA-PARADA, RAIA-VERDE-POUSA, L-105, DOCS-NO-MARCO, L-106, L-107, ESMERIL-DO-MARCO, L-108, HIGIENE-DE-CONTEXTO, JUIZ-ANTES-DO-SITIO, AGENTE-NAO-ESPERA, AGENTE-NO-MODELO-CERTO, CELULA-TURNO-FECHA, lap-52, lap-15, lap-53, `test_handoff_sessao.sh` | Operar raias ou retomar handoff | Índice e campos de retomada seguem úteis. O adiamento do contador foi superado pelo medidor já publicado. bin/raias_estado.py:4–7,117–124, bin/gerar_estado.py:213–224. |
| CLAUDE.md:324–328 | SKILL raias-e-pouso | LEI-AKITA, BOS-EM-RAIA-UM-POR-VEZ | Abrir cópia, dividir BOs ou trabalhar em UI | Limites por arquivo e por raia. CLAUDE.md:324–328, app/docs/PISTA.md:20–25. |
| CLAUDE.md:329–330 | SKILL paradas-e-avais | — | Tocar pergunta sem juiz registrado | Decide entre declarar autoridade medida e pedir corte de predicado novo. app/docs/PISTA.md:57–62. |
| CLAUDE.md:331–353 | SKILL codex-e-agentes | AGENTE-NO-MODELO-NA-FONTE, JUIZ-FECHADA, V6-LISTA-ORFAS-2611-2055, `test_agente_no_modelo.sh` | Despachar agente, esperar ou colher retorno | Papéis, modelos e espera têm guardas nessas operações. bin/disjuntor.py:2280,2373,2393. |
| CLAUDE.md:354–358 | SKILL raias-e-pouso | — | Certificar árvore ou combinar pousos | Protocolo de suite e janela de comboio. CLAUDE.md:354–358. | [nao verificado]
| CLAUDE.md:359–363 | SKILL raias-e-pouso | L-105, L-107, PRE-APROVADO | Raia pronta para pousar | Ordem de merge, deploy e pouso próprio de instrumento. app/docs/LEIS.md:131,133. |
| CLAUDE.md:364–370 | SKILL esmeril-do-marco | L-111, ESMERIL-SEMANTICA, ESMERIL-V2, ESMERIL-NO-CODEX | Revisar órfãos ou semântica durante a suite | Censo restrito ao marco e aos campos que o diff toca. app/docs/LEIS.md:137, CLAUDE.md:364–370. |
| CLAUDE.md:371–376 | SKILL fechar-marco | L-108, L-106, HANDOFF-SESSAO | Encerrar marco, fazer push ou compactar | Docs, handoff e push ligados ao marco. app/docs/LEIS.md:132,134, .claude/settings.json:14–45. |
| CLAUDE.md:377–381 | SKILL codex-e-agentes | GPT6-CODEX-SO-LEITURA, CODE-CHAMA-CODEX, CODEX-PADRAO-PRO, CODEX-PRE-VERIFICADOR, SUITE-ANTES-DO-OPUS, CODEX-TRIAGEM-INDEPENDENTE, CODEX-ESCREVE-RED, DESPACHO-POR-PAPEL, MAIS-CODEX, ACELERAR-PELA-LEI, AGENTE-NO-MODELO-CERTO | Consultar regras ou apelidos do Codex | Índice dos ritos de Codex. CLAUDE.md:377–381. | [nao verificado]
| CLAUDE.md:382–406 | SKILL codex-e-agentes | CODEX-SONDA-LEITURA, RED-CERTO, CODEX-FAZ-TUDO-2811-1735, CCM-OPCAO-A, CODEX-FAZ-TUDO-WRAPPER-2, JUIZ-FECHADA, APROVA-DIFF, FRONTEIRA-FINAL | Chamar wrapper, fazer sonda ou integrar entrega | Papéis, fronteiras de escrita e recibo valem nessa via. bin/codex_pergunta.sh:260–288, bin/disjuntor.py:1341–1352,1436–1455. |
| CLAUDE.md:407–423 | SKILL codex-e-agentes | L-126, CODEX-CONSTRUTOR-NEGOCIO, M-LEASE, WRAPPER-N-VAGAS-ENTRA-V2, N4-CONTRATO-V2, L-107, MODO-PADRAO-POS-RESET, ORDEM-VIVA-2811-1355, OPUS-VERIFICA-EM-PARALELO-2711-1223, `test_codex_n_vagas.sh` | Abrir ou acompanhar vaga construtora | Cópia, lease, portão e teto pertencem à admissão de construtores. CLAUDE.md:407–423, bin/codex_admissao.py:54–55. |
| CLAUDE.md:424–438 | SKILL codex-e-agentes | CODEX-FAZ-TUDO-2811-1735, RED-CERTO, CODEX-FAZ-TUDO-WRAPPER-2, JUIZ-FECHADA | Decompor aval, laudo ou BO e escolher executor | Rito de despacho e exceção de modelo. bin/tests/test_agente_no_modelo.sh:319–337. |
| CLAUDE.md:439–443 | SKILL fila-e-dossie | VAGA-NUNCA-OCIOSA, DOSSIE-ANTES-DO-CONSTRUTOR, DEPENDENCIA-PUXA | Liberar vaga ou encontrar obra pronta | A puxada depende de ordem, dossiê e pré-requisito. CLAUDE.md:439–443. |
| CLAUDE.md:444–446 | SKILL verificar-obra | — | Formular consulta ou revisão ao Codex | Pergunta neutra e censo por volta. CLAUDE.md:444–446. |
| CLAUDE.md:447–449 | SKILL verificar-obra | — | Usar achado do Codex ou de censo em decisão | Conferência da fonte antes de incorporar o achado. CLAUDE.md:447–449. |
| CLAUDE.md:450–460 | SKILL verificar-obra | PRE-VERIFICADOR, ESMERIL-SEMANTICA, SUITE-ANTES-DO-OPUS | Declarar obra pronta ou revisar para pouso | Sequência de triagem, suite e verificação condicionada ao risco. CLAUDE.md:450–460, app/docs/CORTES.md:629–630. |
| CLAUDE.md:461–468 | SKILL verificar-obra | MODO-COMUM | Publicar pouso ou classificar reprovação | Medidas e postmortem por obra. CLAUDE.md:461–468. | [nao verificado]
| CLAUDE.md:469 | SKILL verificar-obra | MODO-COMUM | Encontrar falha que passou por Codex e Opus | O evento abre cura estrutural com juiz, mapa e selo. app/docs/PISTA.md:138–145. |
| CLAUDE.md:470–472 | SKILL fila-e-dossie | DOSSIE-ANTES-DO-CONSTRUTOR, CENSO-ANTES-DA-VAGA, CUSTO-DE-COORDENACAO-F1, `test_censo_antes_da_vaga.sh` | Preparar abertura de construtor | O conteúdo exigido depende da classe de risco. CLAUDE.md:470–472. |
| CLAUDE.md:473 | SKILL fila-e-dossie | DEPENDENCIA-PUXA, DOSSIE-ANTES-DO-CONSTRUTOR | Encontrar pré-requisito que trava a ordem | O pré-requisito herda a posição com registro no RELATO. CLAUDE.md:473. |
| CLAUDE.md:474 | SKILL contrato-de-instrumento | CONTRATO-DE-INSTRUMENTO | Propor instrumento, hook, wrapper, cron ou regra de pista | Contrato exigido antes da proposta seguir. app/docs/PISTA.md:173–181. |
| CLAUDE.md:475–478 | SKILL dia-pago | PLACAR-DA-S3-CONTA-EXERCICIO, O-DIA-PAGO, L-095, lap-18 | Alterar leitor de dinheiro ou aferir S3 | Os dois critérios têm selo vivo. A contagem por chamada ao motor foi substituída. app/ponto/tests/test_s3_placar_exercicio.py:2–20, app/docs/BACKLOG.md:1265. |
| CLAUDE.md:479–483 | SKILL dinheiro-e-exportacao | REGEN-EM-EXPORTADA, DINHEIRO-EM-COMPETENCIA-ABERTA, AVAL-DE-CRITERIO, L-092, L-110, L-009, L-082, lap-55, lap-59, lap-08, lap-09, lap-10, lap-48, lap-12 | Avaliar ato que move dinheiro ou afeta TXT | Consolida critérios de apply, aval e reversão para esses atos. CLAUDE.md:479–483. |
| CLAUDE.md:484–488 | SKILL dinheiro-e-exportacao | PRE-APROVADO, L-110 | Aplicar dinheiro em competência não exportada | Exige reversão, hash e prova de frota. A trilha do ato executado fica no FABRICANTE. CLAUDE.md:484–488,525–527, app/docs/FABRICANTE.md:97–99. |
| CLAUDE.md:489–498 | SKILL dinheiro-e-exportacao | L-092, DINHEIRO-2-x-L113-2511, GUARDA-10-B, L-113, LEI-EXPORTADA-B-2511, REGEN-EM-EXPORTADA | Corrigir competência exportada ou guardada | A guarda decide o caminho. A 09 segue na lista e a 10 saiu. app/docs/LEIS.md:155–156, app/ponto/services/fechamento.py:37–51. |
| CLAUDE.md:499–503 | SKILL dinheiro-e-exportacao | HAIKU-EXPORT | Gerar, substituir, invalidar ou consultar TXT | Regras de versão e trilha do arquivo exportado. app/folha/models.py:75,143–163. |
| CLAUDE.md:504–505 | SKILL troca-de-motor | L-110, L-099 | Trocar motor v2 por v3 | A bateria pela regra e o DIFF de impacto têm papéis definidos na troca. CLAUDE.md:45–60. |
| CLAUDE.md:506–509 | SKILL raias-e-pouso | — | Publicar cura com suite verde | Rito de deploy, prova de casca, smoke e migrations. CLAUDE.md:506–508, bin/deploy.sh:285–335,419. |
| CLAUDE.md:510–511 | SKILL pontualidade | PONTUALIDADE-SO-CONTRA-O-DIA-DECLARADO, L-084, lap-13, lap-50, lap-51 | Julgar pontualidade ou divergência do dia declarado | Lei de domínio com texto vigente em app/docs/LEIS.md:116. |
| CLAUDE.md:512–515 | SKILL relato-e-pendentes | PROMPT-NAO-SE-REPETE, L-109, RELATO-CURTO, L-116, RELATO-CURTO-SELO, MORATORIA-DE-LEI, L-117, PENDENTE-SAI, L-118, PENDENTE-SAI-PELA-CONDICAO-ESCRITA, PORTA-EXTRA-E-CONTADOR, REGRA-DE-PRAZO, lap-14, lap-54 | Registrar trabalho, baixar pendência ou consultar prazo | Índice dos ritos e condição para reutilizar juiz de prazo. CLAUDE.md:512–515,532–535. |
| CLAUDE.md:516–518 | SKILL relato-e-pendentes | — | Receber prompt de obra ou título repetido | Registro e baixa de duplicata no recebimento. bin/tests/test_prompt_virou_item.sh:14–35. |
| CLAUDE.md:519–522 | SKILL relato-e-pendentes | LEI-AKITA, RELATO-ARQUIVO | Escrever ou arquivar RELATO | Formato do marco, preservação das entradas e prazo de arquivo. app/docs/LEIS.md:135,152. |
| CLAUDE.md:523–524 | SKILL relato-e-pendentes | — | Atualizar BACKLOG ou mover história de regra | Teto de estado e preservação por ponteiro valem nessa manutenção. CLAUDE.md:523–524, app/docs/LEIS.md:135. |
| CLAUDE.md:525–527 | SKILL relato-e-pendentes | `test_selo_pendentes_so_decisao.py` | Registrar decisão, ação executada ou pausa | Destino depende de quem deve decidir e de quem fez o ato. CLAUDE.md:525–527, app/core/tests/test_selo_pendentes_so_decisao.py:23–49. |
| CLAUDE.md:528–531 | SKILL relato-e-pendentes | L-118 | Baixar pendente de `core/juizes.py` | A baixa depende de quatro provas no mesmo ato. app/docs/LEIS.md:139. |
| CLAUDE.md:532–536 | SKILL juiz-de-prazo | RAIA-DO-CONTRATO-20 | Alterar cron de varredura que decide por prazo | Rito restrito à raia e à existência de autoridade para a pergunta. CLAUDE.md:532–535. |
| CLAUDE.md:537 | SKILL manter-claude-md | — | Alterar o CLAUDE.md | Título do rito de manutenção. CLAUDE.md:537. |
| CLAUDE.md:538–539 | SKILL manter-claude-md | — | Mudar infra, teste, juiz, zona inviolável ou cron | O critério de atualização e concisão segue vivo. O plano de um arquivo por app foi substituído pelo mandato por família. CLAUDE.md:538–539, app/docs/BACKLOG.md:1621. |
| CLAUDE.md:540 | MORTA | — | — | A cauda do plano antigo foi substituída pelo O244, que preserva a descrição dos contratos, define sete famílias e fixa o gatilho em 20/20. app/docs/BACKLOG.md:1621, app/docs/PROMPTS.md:1132. |

#### 1. Skills propostas

- `paradas-e-avais` — Ao decidir escopo de aval, registrar trava ou tratar lei, desenho e B3. CLAUDE.md:263–277,282–312,329–330.
- `fila-e-dossie` — Ao avançar fila, abrir vaga, preparar dossiê ou puxar pré-requisito. CLAUDE.md:313–314,439–443,470–473.
- `fechar-marco` — Ao medir, fechar, publicar ou compactar um marco. CLAUDE.md:315–316,371–376.
- `raias-e-pouso` — Ao abrir raia, certificar árvore, montar comboio ou fazer deploy. CLAUDE.md:317–328,354–363,506–509. [nao verificado]
- `codex-e-agentes` — Ao chamar Codex ou agentes, distribuir papéis, gerir capacidade ou colher resultados. CLAUDE.md:331–353,377–438.
- `esmeril-do-marco` — Ao verificar órfãos, leitores, escritores ou semântica do diff durante o marco. CLAUDE.md:364–370.
- `verificar-obra` — Ao formular revisão, conferir achado, certificar obra ou classificar falha. CLAUDE.md:444–469.
- `contrato-de-instrumento` — Ao propor instrumento, hook, wrapper, cron ou regra de pista. CLAUDE.md:474.
- `dia-pago` — Ao alterar leitor de dinheiro ou medir o placar S3. CLAUDE.md:475–478.
- `dinheiro-e-exportacao` — Ao aplicar dinheiro, corrigir competência ou operar TXT. CLAUDE.md:479–503.
- `troca-de-motor` — Ao preparar ou certificar a troca v2 → v3. CLAUDE.md:504–505.
- `pontualidade` — Ao julgar pontualidade contra o dia declarado. CLAUDE.md:510–511.
- `relato-e-pendentes` — Ao registrar prompt, atualizar RELATO/BACKLOG ou tratar pendência. CLAUDE.md:512–531.
- `juiz-de-prazo` — Ao criar ou alterar decisão por prazo na raia do contrato 20. CLAUDE.md:532–536.
- `manter-claude-md` — Ao atualizar o arquivo por mudança operacional. CLAUDE.md:537–539.

#### 2. Selos de host e leitores

- A régua chama os selos `bin/tests/test_*.sh`. O pre-push chama também o selo LEI-AKITA para o SHA do push. bin/regua.sh:134–145, bin/pre-push.sh:38.
- **Modelo de agente.** `test_agente_no_modelo.sh` delimita `3. AGENTES` → `4. SUITE UMA VEZ POR ARVORE` e `2. DESPACHO.` → `3. PERGUNTA.`, com dois espaços de recuo. Prende esses delimitadores e as cláusulas de papel, lista fechada, espera/polling, padrão Codex e exceção Sonnet. CLAUDE.md:331–354,424–444, bin/tests/test_agente_no_modelo.sh:293–337.
- **Teto de construtores.** `test_teto_construtores_fonte_unica.sh` exige a frase de `vagas_codex` entre `depois instrumento,` e `conferido ANTES de abrir;`. Entre `O wrapper guarda ate` e `. LEASE (M-LEASE)`, exige `bin/codex_admissao.py::TETO_CONSTRUTORES` e ausência de dígitos. CLAUDE.md:308,411–412, bin/tests/test_teto_construtores_fonte_unica.sh:14–18,44–48.
- **Preservação.** `test_claude_md_regras_preservadas.sh` exige os nomes congelados na união `CLAUDE.md` + `PISTA.md`. As ocorrências do recorte que sustentam essa exigência estão em CLAUDE.md:271,275,300,305,318,321,359,371–372,375,407,422,450,475,477,480,482–484,493,502,510,512–515,522,528,532. Os 17 blocos de PISTA exigem nomes nos dois arquivos, ponteiro `PISTA.md#<âncora>)` no CLAUDE e hash do bloco em PISTA. Os ponteiros desta parte estão em CLAUDE.md:320,380–381,469,474. Cada `lap-NN` citado exige o título `## LAPIDE NN `. bin/tests/test_claude_md_regras_preservadas.sh:43–77, bin/tests/claude_md_regras.ref:1–115, bin/tests/pista_blocos.ref:1–17.
- **Leitura integral e caminho.** `relato.sh` passa `CLAUDE.md:CLAUDE.md` à raspagem e inclui o caminho no add e commit. O wrapper lê o arquivo inteiro quando anexado e o disjuntor classifica o basename como anexo cheio. `raia_agente.sh` verifica a existência do caminho. Essas dependências prendem o arquivo como um todo. bin/relato.sh:142,147,156–157, bin/raspar_publico.py:23–40, bin/tests/test_relato_publica_claude_md.sh:13–21, bin/codex_pergunta.sh:795, bin/disjuntor.py:1623–1626,1753–1759, bin/raia_agente.sh:29.
- **Outras âncoras.** O selo LEI-AKITA exige a seção 0, seus 13 itens e `LEI-AKITA: origem=`. O selo da suite exige o bloco após `## 3. TESTES - COMANDO CANONICO` e uma única opção `--motivo`. As âncoras ficam fora deste recorte. O selo de segredo faz varredura negativa no arquivo inteiro. CLAUDE.md:14–77,95–112, bin/tests/test_lei_akita.sh:33,44–47, bin/tests/test_suite_sh.sh:22–53, bin/tests/test_segredo_fora_do_argv.sh:32–36.
- **Referências à 7b.** O selo de prompt lê PROMPTS/BACKLOG, o de pendentes lê JSON, e o espelho aplica a regra do placar em código. Nenhum leitor de trechos em `app/` apareceu na busca textual. bin/tests/test_prompt_virou_item.sh:14–35, app/core/tests/test_selo_pendentes_so_decisao.py:23–45, app/ponto/services/espelho.py:1214–1224.

#### 3. Bytes que FICAM

- **1.356 bytes brutos**, pela soma literal em UTF‑8 com quebras de linha. CLAUDE.md:255–262,278–281.

## 02/12 18:55 · sessao 5d43ee91bcc0 · E4C-F5-82-FALTA · verificador · origem=Code

BLOQUEIA 3

1. **Ver_c8, item 1 — a ordem de exibição foi curada no código, mas o empate da disputa própria continua aberto.** O cabeçalho elege por `-aberta_em, -pk`, enquanto a carga das perguntas próprias ainda fica com a primeira aberta por `-aberta_em` sem desempate por PK. Com duas abertas no mesmo instante, o cabeçalho pode eleger uma disputa e o corpo carregar as perguntas da outra. O selo R3 confere o seletor do cabeçalho e seu SQL. A guarda do chamado também conserva `.first()` com a ordem padrão `-aberta_em`. `app/chamados/services/fio.py:136`, `app/chamados/services/fio.py:240`, `app/chamados/services/fio.py:251`, `app/chamados/services/fio.py:325`, `app/chamados/services/fio.py:370`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:316`, `app/chamados/juizes.py:2589`, `app/chamados/models.py:1969`.

2. **Ver_c8, item 2 — falta a evidência do RED anterior à cura.** As asserções dos três casos anteriores estão no código. A API compara `disputa_id` com a aberta mais recente, a gaveta externa compara a ordem dia/PK e a própria exige `None` no fim. Os selos da c9 também comparam a ordem nos pontos de saída. O `FAIL` anterior à cura, pela asserção esperada, segue [nao verificado]. O `rec10` informado com `rc 0` e 12.410 testes é posterior à cura. `app/api/tests/test_chamados_v2_destino.py:88`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:341`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:356`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:438`, `CLAUDE.md:28`, `.claude/agents/verificador.md:10`.

3. **Mão única — a ordem de exibição passou a selecionar o lote executável do chat.** A tela tira as `refs` da fila por `respondida_em` e aplica a chave de exibição à amostra. O chat reconstrói as `refs` a partir de `itens` de `/mensageria/validar/`, agora por `data_evento`, e corta nas primeiras 200. As duas portas entregam as `refs` ao mesmo executor, que as percorre na ordem recebida. Com 201 elegíveis e as ordens invertidas, cada porta deixa de fora uma pergunta diferente. Conferi esse corte com entradas simuladas. Efeito em produção [nao verificado]. `app/chamados/juizes.py:1872`, `app/chamados/services/validacao.py:1378`, `app/chamados/views_cobrar.py:308`, `app/api/views_mensageria.py:545`, `mensageria/nucleo/core_client.py:42`, `mensageria/nucleo/ferramentas.py:53`, `mensageria/nucleo/ferramentas.py:194`, `mensageria/nucleo/ferramentas.py:218`, `app/core/views_ia.py:168`, `app/chamados/services/validacao.py:1154`.

**Leitores da ordem**

- A chave única ordena por dia crescente, `None` no fim e PK no empate. A correção está nos montadores: corpo do modal e cartão web pelo fio, gaveta pelo explicador e detalhe avulso pelo seu contexto. `app/chamados/services/ordem_perguntas.py:3`, `app/chamados/services/fio.py:367`, `app/templates/chamados/partials/modal_fio.html:159`, `app/templates/chamados/partials/modal_fio.html:478`, `app/templates/chamados/partials/_card_atendimento.html:76`, `app/chamados/services/explicador.py:169`, `app/chamados/services/acoes_chamado.py:365`, `app/templates/chamados/detalhe_local.html:284`.
- A API v2 ordena a união por cartão. `/disputa/perguntas/` e Mensagens herdam a ordem de `perguntas_do_app` pelas partições. Também leem a chave a mensageria, o canal, o dia do colaborador, a prévia e a amostra do lote. Nos leitores de exibição conferidos, a ordem vem dessa chave. Os `min(...pk)` do fio e das APIs escolhem IDs de cabeçalho ou de destino. `app/api/views.py:1037`, `app/api/views.py:1168`, `app/api/views.py:2587`, `app/api/views.py:2594`, `app/chamados/services/pergunta_no_app.py:67`, `app/chamados/services/pergunta_no_app.py:88`, `app/chamados/services/pergunta_no_app.py:125`, `app/templates/colaboradores/partials/painel_colaborador.html:195`, `app/api/views_mensageria.py:545`, `app/chamados/canal.py:73`, `app/ponto/services/dia_do_colab.py:67`, `app/chamados/views_cobrar.py:309`, `app/chamados/views_cobrar.py:384`, `app/chamados/services/fio.py:381`.

**Mutantes c10**

- **`chamados_v2_sem_C6`** mantém a mesma substituição: troca a origem julgada pelo C6 pelas perguntas brutas de disputas abertas. A fixture põe nesse universo uma pergunta de competência trancada. A mutação acrescenta a morta ao cartão e deve falhar na igualdade final dos IDs. `app/chamados/tests/e3_mutantes.py:44`, `app/api/views.py:1030`, `app/chamados/tests/test_e3_v4_orm.py:50`, `app/chamados/tests/test_e3_v4_orm.py:60`, `app/chamados/tests/test_e3_v4_orm.py:66`.
- **`chamados_v2_perde_respondida`** continua removendo o histórico apenas do laço da v2. A consulta ainda encontra a respondida viva, mas o cartão perde seu ID na mesma igualdade final. Contei um alvo por mutante em `api/views.py:1030`, compilei as duas substituições em memória e confirmei as diferenças no agrupamento isolado. O `FAIL` de cada mutante em Django segue [nao verificado]. O `rc` do executor, sozinho, também cobre falhas de execução. `app/chamados/tests/e3_mutantes.py:48`, `app/chamados/tests/e3_mutantes.py:180`, `app/chamados/tests/e3_mutantes.py:203`, `app/chamados/tests/test_e3_v4_orm.py:63`, `app/chamados/tests/test_e3_v4_orm.py:66`.

**Escrita, leitura e efeitos do delta**

| Campo | Quem escreve e quem lê |
|---|---|
| `data_evento`, `conversa` | `gravar_dia_do_fato` atribui o `DateField`. `_nascer`, `reapontar_resolvedora` e `rechavear_data_evento` chamam esse ponto. `abrir` fornece o dia do turno e `abrir_conversa` fornece o dia civil da abertura. `None` representa ausência. O instante da resposta fica em `respondida_em`. C6 distingue os dois dias por `conversa`. A chave, os rótulos, a janela do explicador e os filtros de canal e dia do colaborador leem a data bruta. `app/chamados/models.py:2726`, `app/chamados/models.py:3100`, `app/chamados/models.py:3112`, `app/chamados/models.py:3329`, `app/chamados/services/fio.py:980`, `app/chamados/services/fio.py:1086`, `app/chamados/services/fio.py:1266`, `app/chamados/juizes.py:339`, `app/chamados/services/ordem_perguntas.py:3`, `app/chamados/services/explicador.py:98`, `app/chamados/services/explicador.py:171`, `app/chamados/canal.py:74`, `app/ponto/services/dia_do_colab.py:65`. |
| IDs, dono, destino e estado | As inserções dão os PKs e fixam `disputa`, colaborador e container. O nascimento ou reuso e a costura atribuem `chamado_destino`. `_gravar_estado` atribui `status_local`. O modelo carimba `aberta_em` na criação, `fechar` grava `fechada_em` e as portas de reabertura limpam o campo. O fio, o detalhe e as APIs leem esses dados para eleger, agrupar e serializar. `app/chamados/services/disputa_emissao.py:601`, `app/chamados/models.py:3312`, `app/chamados/models.py:3332`, `app/chamados/services/fio.py:1155`, `app/chamados/models.py:240`, `app/chamados/models.py:1921`, `app/chamados/models.py:2191`, `app/chamados/models.py:2411`, `app/chamados/models.py:2435`, `app/chamados/services/fio.py:338`, `app/chamados/services/acoes_chamado.py:347`, `app/api/views.py:1031`, `app/api/views.py:2594`. |
| Texto, motivo, tipo, opções, resposta e decisões | A emissão passa texto, motivo, tipo e opções ao nascimento. As portas de resposta gravam texto e instante com `DecisaoPergunta.registrar`, e a reabertura limpa o par pela porta de lote. C6, L-130 e o histórico leem as decisões. APIs, explicador e prévia leem os campos para a apresentação. O nome exibido vem do cadastro do colaborador. `app/chamados/services/disputa_emissao.py:448`, `app/chamados/services/disputa_emissao.py:1532`, `app/chamados/services/disputa_emissao.py:1567`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/models.py:4829`, `app/chamados/models.py:4029`, `app/chamados/services/pergunta_no_app.py:90`, `app/api/views.py:1161`, `app/api/views_mensageria.py:565`, `app/chamados/services/explicador.py:99`, `app/colaboradores/views.py:1362`, `app/templates/chamados/partials/_lote_preview.html:25`. |
| Listas, classe, detalhes e `refs` | Fio, explicador, partição do app e APIs montam as listas em memória. `classe_do_lote` e `delta_da_resposta` produzem classe, hora prevista e diferença. `fila_validar_classificada` monta `por_classe`, contagens e `refs_lote`. O HTML envia as `refs` ocultas e a porta do POST as entrega ao executor. O chat tem o segundo caminho descrito no bloqueio 3. `app/chamados/services/fio.py:337`, `app/chamados/services/fio.py:365`, `app/chamados/services/explicador.py:177`, `app/chamados/services/pergunta_no_app.py:87`, `app/api/views.py:1036`, `app/api/views.py:2590`, `app/chamados/services/validacao.py:1286`, `app/chamados/juizes.py:2039`, `app/chamados/services/validacao.py:1365`, `app/templates/chamados/partials/_lote_preview.html:22`, `app/chamados/views_cobrar.py:403`. |

O delta adiciona **zero `except`, zero leitura de relógio e zero escritor persistente de produção**. A chave usa campos já carregados, C6 continua julgando vitalidade e C7 continua julgando fechamento. As gravações novas de perguntas, respostas, usuário e onboarding são das fixtures. A v2 já carimbava `lido_colaborador_em` pela porta de notas e lê esse campo no payload. `app/chamados/services/ordem_perguntas.py:3`, `app/chamados/services/pergunta_no_app.py:65`, `app/chamados/services/explicador.py:183`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:412`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:432`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:463`, `app/api/views.py:1044`, `app/api/views.py:1122`, `app/chamados/services/nota.py:126`.

**FILA**

- A fila de validação ainda lê `timezone.now()` dentro de `fila_validar_classificada` para calcular idade. A rota de mensageria também tem seu relógio de borda para `dias_esperando`. As duas leituras já existiam. `app/chamados/services/validacao.py:1364`, `app/chamados/services/validacao.py:1369`, `app/api/views_mensageria.py:544`, `app/api/views_mensageria.py:573`.
- Canal e dia do colaborador já usavam `data_evento` bruto para cruzar ou filtrar dias, incluindo conversas. Isso permite que o dia civil da conversa entre num recorte que também recebe dias de turno. Ocorrência em produção [nao verificado]. `app/chamados/canal.py:45`, `app/chamados/canal.py:67`, `app/chamados/canal.py:74`, `app/ponto/services/dia_do_colab.py:65`, `app/chamados/models.py:3112`.

## 02/12 18:55 · sessao df7994ec31e3 · - · - · origem=Ronald (tmux)

Inventário de `CLAUDE.md:377–540` enviado ao agente principal. Pelo critério estrito, nenhum bloco desse recorte exige carga em todo turno. O protocolo de recebimento de prompts é a única alternativa de classificação, com 294 B se considerado universal. `CLAUDE.md:516–518`, `app/docs/LEIS.md:68`.

- A descrição antiga da Camada 2 foi substituída pelo mandato O244, com documentação por família e gatilho 20/20. A regra de manutenção do arquivo permanece válida. `CLAUDE.md:537–540`, `app/docs/BACKLOG.md:1621`.
- O placar S3 continua vigente. O teste atual substituiu apenas o critério antigo de contar chamadas ao motor. A guarda da competência 09 segue ativa no código. `app/ponto/tests/test_s3_placar_exercicio.py:2–20`, `app/ponto/services/fechamento.py:37–51`.
- A trilha “aplicado, revise” vai a `FABRICANTE.md`, conforme a regra de duas filas e a rejeição documentada pelo selo quando o registro foi posto em `PENDENTES_RONALD.json`. `CLAUDE.md:487–488`, `CLAUDE.md:525–527`, `app/docs/FABRICANTE.md:96`.
- Os selos fixam as âncoras de CODEX 1 e 2 e os nomes e ponteiros do manifesto de regras. A publicação lê o arquivo inteiro e aceita alterações no recorte. `bin/tests/test_teto_construtores_fonte_unica.sh:44–48`, `bin/tests/test_agente_no_modelo.sh:293–337`, `bin/tests/test_claude_md_regras_preservadas.sh:43–77`, `bin/relato.sh:125–157`, `bin/raspar_publico.py:23–40`.

## 02/12 18:54 · sessao dd9ff6c2d442 · - · - · origem=Ronald (tmux)

- `bin/tests/test_agente_no_modelo.sh:290-337` recorta `3. AGENTES` até `4. SUITE UMA VEZ POR ARVORE` e `2. DESPACHO.` até `3. PERGUNTA.`. Prende os delimitadores e as cláusulas que confere sobre papéis, lista fechada, espera, polling, construtor padrão e exceção Sonnet em `CLAUDE.md:331-354,424-444`. O hook usa constantes e lê a lista no wrapper. `bin/disjuntor.py:2121-2151`.
- `bin/tests/test_teto_construtores_fonte_unica.sh:14-18,44-48` exige `depois instrumento, teto = vagas_codex do wrapper (medido, ver CODEX item 1) conferido ANTES de abrir;` e, entre `O wrapper guarda ate` e `. LEASE (M-LEASE)`, o símbolo `bin/codex_admissao.py::TETO_CONSTRUTORES` sem número fixo. Prende `CLAUDE.md:308,411-412`.
- `bin/tests/test_claude_md_regras_preservadas.sh:43-77` exige 115 nomes na união CLAUDE + PISTA, 19 nomes em ambos, 17 ponteiros `PISTA.md#<âncora>)` no CLAUDE, hashes dos blocos de PISTA e título `## LAPIDE NN ` para cada `lap-NN` citado. Os ponteiros ocorrem em `CLAUDE.md:320,380-381,469,474` e os nomes obrigatórios nos dois arquivos em `CLAUDE.md:317-319,377-379,469,474`, com repetições em `CLAUDE.md:270,457,465`. O selo confere presença global, sem exigir posição ou texto literal no CLAUDE. `bin/tests/claude_md_regras.ref:1-115`, `bin/tests/pista_blocos.ref:1-17`.
- `bin/relato.sh:125-157` envia o documento inteiro à raspagem, ao `git add` e ao pathspec do commit. `bin/raspar_publico.py:23-40` lê tudo pelo par de origem/destino. O selo verifica essas três ocorrências no script, sem âncora nas linhas 255–540. `bin/tests/test_relato_publica_claude_md.sh:10-21`.
- `bin/tests/test_lei_akita.sh:31-47` exige `## 0. LEI-AKITA`, 13 itens até `## 1.` e `LEI-AKITA: origem=`. `bin/tests/test_suite_sh.sh:22-43,48-53` exige `## 3. TESTES - COMANDO CANONICO` e o comando com motivo único. `bin/tests/test_segredo_fora_do_argv.sh:19,32-36` varre o arquivo, com a ocorrência da flag entre crases fora deste recorte. Sem pins atuais em 255–540. `CLAUDE.md:14-78,95-112`.
- `bin/raia_agente.sh:29` e `bin/tests/test_raia_declarada_no_estado.sh:17` cobram o caminho. `bin/codex_pergunta.sh:270,795` o protege na lista de proibidos e lê o arquivo inteiro se solicitado como anexo. `bin/disjuntor.py:1623-1626,1753-1759` trata o anexo pelo basename. Sem âncora textual de 255–540. O selo de prompt lê PROMPTS e BACKLOG, e usa o CLAUDE como referência em mensagem. `bin/tests/test_prompt_virou_item.sh:14-35`. Leitor de conteúdo em `app/` [nao verificado].
- O adiamento do **contador** de raias em `CLAUDE.md:321-322` tem substituto vivo que conta e publica o atraso de seis horas. A guarda específica no pre-push [nao verificado]. `bin/raias_estado.py:4-7,39,117-124`, `bin/gerar_estado.py:211-224`.

## 02/12 18:54 · sessao 4f4a476698bc · - · - · origem=Ronald (tmux)

Inventário de `CLAUDE.md:255–376` entregue. A proposta mantém 1.598 bytes UTF‑8 nas linhas 255–262 e 276–281. As demais linhas vão para `coordenar-pouso`, `autonomia-e-paradas`, `raias-e-agentes`, `esmeril-do-marco` e `fechar-marco`. [CLAUDE.md:255–376] [nao verificado]

Duas cláusulas foram superadas dentro de linhas que também contêm regras vivas. A trava do gravado de exportada foi restringida à `GUARDA_COMPETENCIA`, e o contador de raias foi antecipado. Nenhum bloco inteiro recebeu `MORTA`. [CLAUDE.md:278–281,321–323,489–494; app/docs/LEIS.md:156; app/docs/BACKLOG.md:408–413; bin/gerar_estado.py:213–227]

A migração depende dos selos que conferem o teto na linha 308, o recorte das linhas 331–354 e os nomes e ponteiros de PISTA na íntegra do arquivo. [bin/tests/test_teto_construtores_fonte_unica.sh:14–18,44–48; bin/tests/test_agente_no_modelo.sh:293–337; bin/tests/test_claude_md_regras_preservadas.sh:43–78]

## 02/12 18:51 · sessao d06668e100ff · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

**O diff abaixo corrige os casos identificados no selo. O `BLOQUEIA 4` segue aberto:** a lista fechada autorizada alcança o selo, mas a seleção de `.rc` e a leitura de reservas ficam em `bin/rc_sem_colher.py`. A extração da prova comum também exige trocar a chamada desse juiz. `CLAUDE.md:390–394` · `bin/rc_sem_colher.py:254–280,517–524,773–793` · `bin/hook_stop_fila1.py:826–885`

### RED e mutante por bloqueio

| Bloqueio | RED e mutante |
|---|---|
| **1. Selo** | **T1** exige a trilha do caminho normal. `stop-abre-por-falha-T1` interrompe esse caminho e ainda produz `rc=0` e stdout vazio. O RED morde `ALLOW hook falhou aberto`. **R2** mantém uma parada nos dois caminhos. `parada-sem-relogio-da-volta-R2` retira o `max` e muda só o horário cobrado de OB-B, de `11:44` para `11:32`. A sonda passa a registrar exceções Python desde o início e exige classe, função e origem nos três `QUEDA`. Ainda há casos legados cujo status `1` no shell pode vir de uma falha alheia à asserção, como o pipeline de `caso_prosa`. `bin/tests/test_rc_sem_colher.sh:829–830,945–946,1136–1139,1209–1211,1551–1564,1633–1711,1852` · `bin/hook_stop_fila1.py:1832–1843` · `bin/rc_sem_colher.py:555–571` |
| **3. Papel e `.rc`** | **D10-papel**, no diff, usa `leitura` no passo `verificador`, sem `--construtor`. Remover a guarda de papel faz a gramática aceitar a chamada e o RED morde a perda do diagnóstico específico. Para `.rc`, os **REDs propostos** exigem que a foto retenha `v2/r.rc` diante de um `v2/suite.rc` mais novo e diante de `v2/r.md.rc` depois que o plano passa a apontar para `v3`. Os mutantes seriam voltar a aceitar qualquer `.rc` em `v2` e voltar a depender do plano atual, respectivamente. O `R20-fora` atual espera que o sidecar volte a concorrer. `bin/tests/test_rc_sem_colher.sh:1095–1108,1230–1244,1940` · `bin/rc_sem_colher.py:254–280,636–641` |
| **4. Reserva** | **RED proposto** para D17: ler `h1 v1`, apendar `h1 v2` e exigir que outra chave `h9` continue coberta tanto para `v1` quanto para `v2`. O mutante troca a acumulação pela atribuição `reservas[identificador] = qual_volta`. Em memória, a c12 perdeu exatamente a cobertura de `v1` para `h9`, mantendo a chave `h1` e a cobertura de `v2`. Ocorrência na trilha viva [nao verificado]. `bin/rc_sem_colher.py:773–793,818–824` · `bin/tests/test_rc_sem_colher.sh:1089–1094` |
| **6. Derivações paralelas** | **RED estrutural proposto:** as duas entradas devem chamar a mesma função definida no módulo comum. O mutante repõe a varredura no hook e redireciona uma entrada para ela, preservando o resultado comportamental. O RED morde a origem da função. Nos controles comportamentais, retirar a prova de ocupação deve fazer O1 listar OB-A, e retirar a prova de censo deve fazer `censo-vivo` perder a liberação. `bin/hook_stop_fila1.py:826–885` · `bin/rc_sem_colher.py:517–524` · `bin/tests/test_rc_sem_colher.sh:1066–1088,1923` · `bin/tests/test_hook_esperando_com_prova.sh:211–217` |

### Pergunta de desenho

Autoriza acrescentar **1 arquivo existente**, `bin/rc_sem_colher.py`, e **1 módulo comum de prova de processo** ao próximo diff? Isso permite fechar as **2 falhas de seleção de `.rc`**, a colisão de **1 chave com 2 voltas** e a extração de **1 prova usada por 2 entradas**. Para identificar uma volta histórica, vale a presença local de `lanca.sh` ou precisa de outro marcador? Essa escolha define quando só `r.rc` concorre e se os demais `.rc` ainda podem adiar a colheita pela folga de **5 s**. `bin/rc_sem_colher.py:146–148,254–296,299–310,517–524,773–793` · `bin/hook_stop_fila1.py:826–885`

O contrato vigente já dispara o juiz a cada **2 min**, lança em sessão própria sem esperar e lê `quem` do `PROXIMO.md`. O diff abaixo contém somente alterações no selo. `bin/systemd/rc-sem-colher.timer:3–7` · `bin/systemd/rc-sem-colher.service:3–9` · `bin/rc_sem_colher.py:220–237,825–828,840–860`

### Verificação e comandos

`git apply --check` aceitou o diff sobre os arquivos da cópia. A cópia não contém `.git`, então a identidade do commit pelo Git fica [nao verificado]. Validei a sintaxe do shell e dos heredocs Python alterados e sondei T1, R2 e D10-papel em memória. Selo integral [nao verificado]. `bin/tests/test_rc_sem_colher.sh:60–78,877–878,1468–1469,1650–1663`

Com o diff salvo como `cura-c12.patch`, rode em uma cópia gravável e como usuário comum. O selo cria fixtures e usa modo `000` para testar leitura recusada. Os três comandos têm **rc esperado 0**. O selo principal retorna `2` se algum caso falhar e `1` se faltar arquivo. O selo do wrapper verifica as duas recusas reais de papel e retorna `1` se falhar. `bin/tests/test_rc_sem_colher.sh:60–78,233–236,1981–1986` · `bin/tests/test_codex_pergunta.sh:14–19,182–183,1397–1398`

```bash
git apply --check cura-c12.patch && git apply cura-c12.patch
bash bin/tests/test_rc_sem_colher.sh
bash bin/tests/test_codex_pergunta.sh
```

### Diff unificado

```diff
diff --git a/bin/tests/test_rc_sem_colher.sh b/bin/tests/test_rc_sem_colher.sh
--- a/bin/tests/test_rc_sem_colher.sh
+++ b/bin/tests/test_rc_sem_colher.sh
@@ -944,3 +944,3 @@
 
-poe('OB-A/brief.md', 'cabeca recente\n', 5)
+poe('OB-A/nota.txt' if caso == 'R2' else 'OB-A/brief.md', 'cabeca recente\n', 5)
 poe('OB-C/brief.md', 'pousada\n', 5)
@@ -1207,5 +1207,9 @@
         assert rc == 0 and 'paradas=0' in o and 'OBRA PARADA ' not in o
+    elif caso == 'R2':
+        assert rc == 3 and 'paradas=1' in o
+        assert not any(f'OBRA PARADA {x} ' in o for x in ('OB-A', 'OB-C', 'PUSH')) [nao verificado]
+        assert parada(o, 'OB-B', 'v2', '11:44')
     else:
         assert rc == 3 and 'paradas=1' in o
-        assert parada(o, 'OB-B', 'v2' if caso == 'R2' else rel, '11:44')
+        assert parada(o, 'OB-B', rel, '11:44')
         assert not any(f'OBRA PARADA {x} ' in o for x in ('OB-A', 'OB-C', 'PUSH')) [nao verificado]
@@ -1233,3 +1237,5 @@
 COM_CONSTRUTOR = {'D1-opcoes', 'D10-construtor-fora', 'D10-construtor-nome', 'D10-papel-sem-construtor'}
-papel_l = 'construtor' if caso == 'D10-papel' or caso in COM_CONSTRUTOR else 'verificador'
+papel_l = 'construtor' if caso in COM_CONSTRUTOR else 'verificador'
+if caso == 'D10-papel':
+    papel_l = 'leitura'  # sem --construtor, so a regra de papel do passo pode barrar
 sha_l = {'D10-sha-curto': 'a' * 12, 'D10-sha-subst': '$(git rev-parse HEAD)'}.get(caso, SHA)
@@ -1313,2 +1319,5 @@
 
+if caso == 'D10-papel':
+    r_g = J.gramatica(script, 'OB-B', 'verificador', str(raiz), 'logs/OB-B/v2')
+    assert r_g == 'CODEX_PAPEL=leitura nao e papel do passo verificador', r_g
 if caso == 'D10-ascii':
@@ -1560,2 +1569,4 @@
     assert r.stdout == '', r.stdout          # c12: o bloqueio antecipado (rc 0 + JSON) nao passa por Stop limpo
+    assert not any(' ALLOW hook falhou aberto:' in ln for ln in linhas), linhas
+    assert any(' ALLOW AVISO fila 1 com item aberto ' in ln for ln in linhas), linhas
     assert [ln for ln in linhas if ' VIGIA ' in ln] == []
@@ -1635,7 +1646,26 @@
 #    `File "<stdin>", line N` do traceback, mapeada para a linha do heredoc do caso neste arquivo; outra assercao = FALHA;
-#  - sem caso nomeado: o juiz mutado ganha, NO NIVEL DO MODULO (vale rodado como script E importado pelo caso em
-#    processo, `_ociosa`), um excepthook que deixa $M/QUEDA para toda excecao nao-AssertionError que chega ao topo;
-#    mutante que "morre" por EXCECAO (e nao pela resposta errada) = FALHA, salvo os declarados com $6 = QUEDA
-#    (os dois controles abaixo, que provam que a marca pega nos dois caminhos, e as tres guardas de leitura cujo caso
-#    prova "nunca traceback": dois-walks-ilegivel, le-tarde-removido, abre-vencido).
+#  - sem caso nomeado: a sonda carrega no inicio do Python, inclusive nos subprocessos, antes do codigo mutado.
+#    QUEDA exige classe, origem, funcao e alvo exatos. Outra excecao nao conta como morte pela resposta.
+_SONDA_PY="$_tmp/sonda-python"
+mkdir "$_SONDA_PY" || exit 2
+cat > "$_SONDA_PY/sitecustomize.py" <<'PY_QUEDA' || exit 2
+import os
+import sys
+import traceback
+
+_original = sys.excepthook
+
+def registra(tipo, erro, tb):
+    pilha = traceback.extract_tb(tb)
+    ultimo = pilha[-1] if pilha else None
+    origem = os.path.basename(ultimo.filename) if ultimo else '-'
+    funcao = ultimo.name if ultimo else '-'
+    alvo = getattr(erro, 'filename', None)
+    detalhe = '/'.join(alvo.split('/')[-3:]) if alvo else str(erro)
+    with open(os.environ['SELO_QUEDA'], 'a', encoding='utf-8') as arq:
+        arq.write(f'{tipo.__name__}\t{origem}\t{funcao}\t{detalhe}\n')
+    _original(tipo, erro, tb)
+
+sys.excepthook = registra
+PY_QUEDA
 _HEREDOC_C7C=$(grep -n "<<'PY_C7C'\$" "${BASH_SOURCE[0]}" | cut -d: -f1)
@@ -1649,3 +1679,3 @@
 }
-_mutante() {        # $1 nome, $2 arquivo, $3 ancora, $4 troca, $5 caso que TEM de cair, $6 sub-caso (ou QUEDA), $7 assercao
+_mutante() {        # $1 nome, $2 arquivo, $3 ancora, $4 troca, $5 caso, $6 sub-caso ou QUEDA, $7 assercao ou assinatura
   rm -rf "${M:?}"; _copia_juiz "$R" "$M" && cp "$R/bin/disjuntor.py" "$M/bin/"
@@ -1684,22 +1714,16 @@
   fi
-  # sem caso nomeado: a queda por EXCECAO fica marcada em $M/QUEDA -- o gancho entra no nivel do modulo (antes do
-  # `if __name__`), entao vale no processo que roda o juiz como script e no que o importa (`_ociosa`, J.main)
-  python3 - "$M/bin/rc_sem_colher.py" <<'PY' || { _falha "mutante-$1" "a ancora da QUEDA sumiu do juiz"; return; }
-import sys
-p = sys.argv[1]; s = open(p).read(); a = "\nif __name__ == '__main__':\n"
-if s.count(a) != 1:
-    sys.exit(1)
-open(p, 'w').write(s.replace(a, "\nsys.excepthook = (lambda t, v, tb, _h=sys.excepthook, _q=os.path.join(os.path.dirname("
-                                "os.path.dirname(os.path.abspath(__file__))), 'QUEDA'): ((None if issubclass(t, "
-                                "AssertionError) else open(_q, 'w').close()), _h(t, v, tb)))\n" + a))
-PY
-  if "$5" "$M" >/dev/null 2>&1; then
+  local saida rc queda=''
+  saida=$(SELO_QUEDA="$M/QUEDA" PYTHONPATH="$_SONDA_PY${PYTHONPATH:+:$PYTHONPATH}" "$5" "$M" 2>&1); rc=$?
+  if [ -e "$M/QUEDA" ]; then
+    queda=$(cat "$M/QUEDA")
+  fi
+  [ -n "${_MUT_SONDA:-}" ] && printf '%s\t%s\n' "$1" "$([ -n "$queda" ] && echo QUEDA || echo resposta)" >> "$_MUT_SONDA"
+  if [ "$rc" = 0 ]; then
     _falha "mutante-$1" "o caso $5 passou com a costura tirada (nao morde)" [nao verificado]
-  else
-    [ -n "${_MUT_SONDA:-}" ] && printf '%s\t%s\n' "$1" "$([ -e "$M/QUEDA" ] && echo QUEDA || echo resposta)" >> "$_MUT_SONDA"
-    if [ -e "$M/QUEDA" ] && [ "${6:-}" != QUEDA ]; then
-      _falha "mutante-$1" "o caso $5 caiu por EXCECAO do juiz, nao pela resposta (QUEDA)"
-    elif [ ! -e "$M/QUEDA" ] && [ "${6:-}" = QUEDA ]; then
-      _falha "mutante-$1" "declarado QUEDA e caiu pela resposta"
+  elif [ "${6:-}" = QUEDA ]; then
+    if [ "$rc" != 1 ] || [ -z "${7:-}" ] || [ "$queda" != "$7" ]; then
+      _falha "mutante-$1" "QUEDA esperada: ${7:-}; rc=$rc; observada: $queda; saida: $saida"
     fi
+  elif [ "$rc" != 1 ] || [ -n "$queda" ]; then
+    _falha "mutante-$1" "o caso $5 caiu fora da resposta: rc=$rc; QUEDA=$queda; saida: $saida"
   fi
@@ -1709,4 +1733,4 @@
 # importado em processo (caso_ociosa, J.main); sem a marca nesses dois, um mutante que crasha passaria por morte
-_mutante controle-queda-script bin/rc_sem_colher.py $'def main(argv):\n' $'def main(argv):\n    raise RuntimeError(\'controle da QUEDA\')\n' caso_orfao QUEDA
-_mutante controle-queda-processo bin/rc_sem_colher.py $'def main(argv):\n' $'def main(argv):\n    raise RuntimeError(\'controle da QUEDA\')\n' caso_ociosa QUEDA
+_mutante controle-queda-script bin/rc_sem_colher.py $'def main(argv):\n' $'def main(argv):\n    raise RuntimeError(\'controle da QUEDA\')\n' caso_orfao QUEDA $'RuntimeError\trc_sem_colher.py\tmain\tcontrole da QUEDA'
+_mutante controle-queda-processo bin/rc_sem_colher.py $'def main(argv):\n' $'def main(argv):\n    raise RuntimeError(\'controle da QUEDA\')\n' caso_ociosa QUEDA $'RuntimeError\trc_sem_colher.py\tmain\tcontrole da QUEDA'
 _mutante espera-so-newer bin/disjuntor.py 'ESPERA_UNICA = ("M=$(mktemp); python3 bin/rc_sem_colher.py; r=$?; [ $r = 0 ] && timeout' 'ESPERA_UNICA = ("M=$(mktemp); r=0; timeout' caso_espera
@@ -1738,3 +1762,3 @@
 _mutante dois-walks bin/rc_sem_colher.py "    proxima = sem_proxima(vivas, txt, agora)" "    proxima = sem_proxima(list(_obras_vivas(raiz, agora)), txt, agora)" caso_um_estado_troca
-_mutante dois-walks-ilegivel bin/rc_sem_colher.py "    proxima = sem_proxima(vivas, txt, agora)" "    proxima = sem_proxima(list(_obras_vivas(raiz, agora)), txt, agora)" caso_um_estado_ilegivel QUEDA
+_mutante dois-walks-ilegivel bin/rc_sem_colher.py "    proxima = sem_proxima(vivas, txt, agora)" "    proxima = sem_proxima(list(_obras_vivas(raiz, agora)), txt, agora)" caso_um_estado_ilegivel QUEDA $'PermissionError\t<stdin>\twalk\tobra ilegivel na 2a passagem'
 _mutante dois-relogios bin/rc_sem_colher.py "    proxima = sem_proxima(vivas, txt, agora)" "    proxima = sem_proxima(vivas, txt, time.time())" caso_um_relogio
@@ -1747,3 +1771,3 @@
 _mutante proxima-piso-fracao bin/rc_sem_colher.py "    piso = int(rc_m) - rc_t.tm_sec" "    piso = round(rc_m) - rc_t.tm_sec" caso_proxima_fracao
-_mutante le-tarde-removido bin/rc_sem_colher.py "        res.append((rc_m, ob, rel, hm, _rc_de(rc_txt)))" "        res.append((rc_m, ob, rel, hm, _rc_de(open(rc_p, errors='replace').read(200))))" caso_leitura_removido QUEDA
+_mutante le-tarde-removido bin/rc_sem_colher.py "        res.append((rc_m, ob, rel, hm, _rc_de(rc_txt)))" "        res.append((rc_m, ob, rel, hm, _rc_de(open(rc_p, errors='replace').read(200))))" caso_leitura_removido QUEDA $'FileNotFoundError\trc_sem_colher.py\tsem_colher\tlogs/OBRA-A/r.rc'
 _mutante le-tarde-trocado bin/rc_sem_colher.py "        res.append((rc_m, ob, rel, hm, _rc_de(rc_txt)))" "        res.append((rc_m, ob, rel, hm, _rc_de(open(rc_p, errors='replace').read(200))))" caso_leitura_trocado
@@ -1837,3 +1861,3 @@
 _mutante bytecode-sai-antes bin/rc_sem_colher.py $'sys.dont_write_bytecode = True' $'sys.dont_write_bytecode = True; sys.exit(0)' caso_bytecode
-_mutante abre-vencido bin/rc_sem_colher.py "                    if m < lim:  " "                    if False:  " caso_vencido_ilegivel QUEDA
+_mutante abre-vencido bin/rc_sem_colher.py "                    if m < lim:  " "                    if False:  " caso_vencido_ilegivel QUEDA $'PermissionError\trc_sem_colher.py\t_obras_vivas\tlogs/OBRA-X/velho.rc'
 _mutante mtime-do-stat bin/rc_sem_colher.py "                        m = os.fstat(f.fileno()).st_mtime
@@ -1851,3 +1875,3 @@
 _mutante parada-cabeca-R1 bin/rc_sem_colher.py '    universo = {oid for _raia, ids in raias(backlog_txt) for oid in ids}' '    universo = {oid for _raia, oid, _cel in cabecas(backlog_txt)}' caso_c7c R1 $'assert rc == 3 and \'paradas=1\' in o'
-_mutante parada-do-rc-R2 bin/rc_sem_colher.py '            inicio = max(inicio, montada)' '            inicio = v.rc_m' caso_c7c R2 $'assert rc == 3 and \'paradas=1\' in o'
+_mutante parada-sem-relogio-da-volta-R2 bin/rc_sem_colher.py $'            inicio = max(inicio, montada)\n' '' caso_c7c R2 "assert parada(o, 'OB-B', 'v2', '11:44')"
 _mutante parada-sem-timeout-R3 bin/rc_sem_colher.py '        if v.rc_p:
@@ -1896,2 +1920,3 @@
 _COPIA_BIN=1 _mutante stop-bloqueia-T1 $H $'    if r.returncode == 0:\n        return \'\'\n    return \'relato_afirma_com_prova rc' $'    if False:\n        return \'\'\n    return \'relato_afirma_com_prova rc' caso_vigia T1 "assert r.stdout == '', r.stdout"
+_COPIA_BIN=1 _mutante stop-abre-por-falha-T1 $H '        # UMA leitura do BACKLOG por Stop' $'        raise RuntimeError(\'controle T1\')\n        # UMA leitura do BACKLOG por Stop' caso_vigia T1 "assert not any(' ALLOW hook falhou aberto:' in ln for ln in linhas)"
 for c in $CASOS_VIGIA; do rm -rf "${M:?}"; _COPIA_BIN=1 _copia_juiz "$R" "$M" && cp "$R/bin/disjuntor.py" "$M/bin/"; caso_vigia "$M" "$c" >/dev/null 2>&1 || _falha "mutante-controle-vigia-$c" "o controle $c caiu sem mutacao"; done
@@ -1939,3 +1964,3 @@
 _mutante forma-sem-sha-D10-sha-curto bin/rc_sem_colher.py $'    if not _SHA_RE.match(sha):' $'    if False:' caso_c7c D10-sha-curto $'assert rc == 3 and \'RC SEM COLHER OB-B v1/r.rc \' in o and \'despachados=0\' in o'
-_mutante forma-outro-papel-D10-papel bin/rc_sem_colher.py $'    if papel not in _PAPEIS[passo]:' $'    if False:' caso_c7c D10-papel $'assert any(\'PROXIMO\' in lin and motivo in lin for lin in o.splitlines())'
+_mutante forma-outro-papel-D10-papel bin/rc_sem_colher.py $'    if papel not in _PAPEIS[passo]:' $'    if False:' caso_c7c D10-papel "assert r_g == 'CODEX_PAPEL=leitura nao e papel do passo verificador'"
 _mutante forma-anexo-livre-D10-anexo-dotdot bin/rc_sem_colher.py $'        if not _relativo(anexo) or not anexo.startswith((\'logs/\', \'app/docs/\')):' $'        if False:' caso_c7c D10-anexo-dotdot $'assert rc == 3 and \'RC SEM COLHER OB-B v1/r.rc \' in o and \'despachados=0\' in o'
@@ -1950,3 +1975,3 @@
 _mutante parada-zero-data-R18-zero bin/rc_sem_colher.py $'            inicio, rel = (v.outro or None), \'-\'' $'            inicio, rel = v.outro, \'-\'' caso_c7c R18-zero $'assert rc == 3 and parada(o, \'OB-B\', \'-\', \'?\' if caso == \'R18-zero\' else \'11:43\')'
-_mutante parada-sem-escrita-recente bin/rc_sem_colher.py $'        if inicio is not None and agora - inicio <= PROXIMA_S:' $'        if False:' caso_ociosa
+_mutante parada-sem-escrita-recente bin/rc_sem_colher.py $'        if inicio is not None and agora - inicio <= PROXIMA_S:' $'        if (v.rc_p or v.volta) and inicio is not None and agora - inicio <= PROXIMA_S:' caso_c7c R17-fresco "assert 'OBRA PARADA OB-B ' not in o"
 _mutante parada-sem-wrapper-R19 bin/rc_sem_colher.py $'    if H._prova_censo(oid, None, raiz) == \'\':' $'    if False:' caso_c7c R19 $'assert rc == 3 and \'OBRA PARADA OB-A \' in o and \'OBRA PARADA OB-B \' not in o'
```

## 02/12 18:20 · sessao 9f5d67f91ba3 · RITO-DOIS-NIVEIS · leitura · origem=Code

**7 dos 30 hashes têm pelo menos um bloqueio técnico ou uma volta obrigatória de teste que o Opus final identificou e que as provas anteriores registradas não pegaram.** São **6 obras**, porque `03e430f59` e `24851c4f9` compartilham a mesma leitura e a mesma árvore certificada. É um mínimo observado. A contagem inclui a guarda de setembro no TXT, o escopo e a duração da trava no motor L-097, lacunas de teste da rota Reabrir e do Código Domínio, e lacunas de escopo ou de prova em dois instrumentos de `bin/`. `app/docs/RELATO.md:74,15389–15395,15972–15975,16123,16409,16898,17108,17141–17152`; `logs/CODEX-CONSTROI-MOTOR/opa/opus/opus.md`

Apliquei `mao_unica` aos caminhos visíveis de cada entrada do bundle, usando o registro de juízes da cópia. A família principal é o primeiro motivo retornado na ordem do anexo. Acrescentei a área funcional quando ela ajuda a ler o resultado. O classificador considera também caminhos de teste e de template e, com os dados Git disponíveis, considera exclusões e o registro da árvore candidata. A classificação integral dos diffs truncados ou sem `name-status` está [nao verificado]. `bin/mao_unica.py:22–28,165–187,190–237,240–278`

**Leitura da tabela.** `Não †` entra na contagem quando há evidência de pelo menos um bloqueio técnico ou de teste que passou pelas provas anteriores registradas. `Sim` indica que uma prova ou um verificador anterior já apontava o mesmo problema. `Parcial` indica que a classe ou um dos caminhos já aparecia, mas a cobertura ou o achado específico diferia. Condições de certificação, reversão, deploy ou apply aparecem na tabela e ficam fora do numerador técnico. Os números de leituras são os identificáveis no material. `app/docs/RELATO.md:107,295,15395,15975,16469,17147–17159`

| Hash | Obra | Família e mão | Opus final | Classe dos achados | Cobertura anterior registrada | Evidência |
|---|---|---|---|---|---|---|
| `6d43fe48f` | E4C-F8 | Única · ponto | **Aprovou**, 1 leitura em 2 cópias idênticas | Condição de rótulo LEI-AKITA, `Clock Injection`. Fila de dois horizontes do C6, predicados de horizonte duplicados, paridade do flip por PK, relógio e data fora da borda em caminhos herdados, e falta do log do RED no pai. | **Sim** para o relógio próprio no `--apply` e na relavra, já apontado pelo Codex. Demais itens e rótulo [nao verificado]. | `logs/E4C-F8/pouso/final/laudo.md`; `logs/E4C-F8/pouso/flip_seco/laudo_opus.md`; `app/docs/RELATO.md:16381,16427,16618,16629–16630` |
| `fd34afb9d` | CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | Dupla · instrumento `bin/` | **Aprovou** c6 com condição. c1 teve reprovação escalonada. c9/c10 são posteriores ao hash. | c1: silêncio da obra ociosa, RAIAS derrubando listas, selo da RAIAS viva ausente. c6: carimbo conjunto de RAIAS e ORDEM VIVA. Fila de espera em giro, prova de PID/cwd e propagação de rc. | **Sim** para a condição c6, B4 do Codex e selo vermelho sem carimbo. **Parcial** para c1: os vizinhos passaram no delta, cuja revisão Codex anterior não ocorreu. Cobertura individual dos três itens na versão anterior [nao verificado]. | `app/docs/RELATO.md:15920–15926,16032–16039,16458,16496`; `logs/CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA/final/laudo_c6.md` |
| `4c9321cdc` | N-PELA-MEDIDA | Dupla · instrumento `bin/` | **Reprovou → reprovou → aprovou**, 3 leituras v5–v7 | v5: escopo do aval, sem `taskset`, portão com métrica antiga e casos do Pronto ausentes. v6: dependência `recursos.sh` ausente nas cópias do selo. Fila de amostragem p95, checagem de rc, faixa do teto, rótulos e rajada pendente. | **Não †** para a omissão de escopo e de casos na v5. O selo da v5 estava verde e o pós-morte registra escopo não perguntado. **Sim** para a v6: o selo ficou vermelho e o construtor já havia registrado a causa. | `logs/N-PELA-MEDIDA/final/laudo_n4v5.md`; `logs/N-PELA-MEDIDA/opus_final_v6.md`; `logs/N-PELA-MEDIDA/final/laudo_n4v7.md`; `app/docs/RELATO.md:16357,16409,16459–16474` |
| `b81fa076e` | FERIADO-L097-MOTOR | Única · ponto, com motor | **Reprovou → aprovou o diff com 3 condições**, 2 leituras | Bloqueios de escopo do `!` do motor e transação por empresa retendo travas durante o lote. Condições de reversão, devido × pago/hash e L-097/LEI-AKITA. Fila de abortar lote por erro, recusa do sistema, predicado paralelo, selo de trava fraco, docs e caso D+1. | **Não †** para o trecho fora do aval e a duração da transação. Codex c9 registrou zero bloqueios, com fila sobre ordem de trava, e a inteira da c10 passou. Os REDs da transação vieram na c11. **Sim** para o rito da competência 10, já apontado pelo Codex. | `logs/FERIADO-L097-MOTOR/c10/opus/laudo.md`; `logs/FERIADO-L097-MOTOR/final/laudo.md`; `app/docs/RELATO.md:15290,16315–16320,17108,17141–17152` |
| `7313080f5` | RAIZ-DA-DISPUTA-17-SEM-PORTA | Dupla nos 20 caminhos visíveis. Histórico registra mão única por `NAO SEI`. Área de célula/FK, gatilho integral [nao verificado] | **Aprovou** c9, após escalada c5 **reprovada** | c5: guarda da ida bloqueando reversão, ordem do rechaveamento perdendo trilha, selo C20 sem mordida, fixture de sessão falhando pelo motivo errado. Fila final de reversão antiga, predicados paralelos, contador, validar × estado e FK nula até a rejunção. | **Parcial** para reversão e fixture: Codex já apontava a classe do rechaveamento e citava a fixture, enquanto o laudo explicita a falha da volta e o motivo do `302`. **Sim** para C20 e para a regressão do reúso, visível no recorte c5. | `logs/RAIZ-DA-DISPUTA-17-SEM-PORTA/c5/opus5d/laudo.md`; `logs/RAIZ-DA-DISPUTA-17-SEM-PORTA/final/laudo.md`; `app/docs/RELATO.md:17147–17159,17252,17340` |
| `c8fe9d364` | CODEX-FAZ-TUDO-WRAPPER-2 | Dupla · instrumento `bin/` | **Aprovou com fila** c8, após escalada c7c também aprovada. c9 é posterior. | Fila c7c de objetos não regulares, colisão de caminho, fecho diagnóstico divergente, esperas, selo opt-in sem mordida, relógio de parede e isolamento. c8 acrescenta escopo do recibo, dependências transitivas, sandbox e execução no host. Condições de emenda L-126 e recibo. | **Sim** para os oito itens vindos do ver6, reclassificados em fila pelo Opus. Dependências transitivas e escopo da lista fechada já constavam no registro da c2. Demais itens [nao verificado]. | `logs/CODEX-FAZ-TUDO-WRAPPER-2/c7c/opus5d/laudo.md`; `logs/CODEX-FAZ-TUDO-WRAPPER-2/final/laudo.md`; `app/docs/RELATO.md:136,17144,17168,17239` |
| `e62b7091c` | AUSENCIA-EFEITO-PELO-ESTADO | Única · ponto, por `app/ponto/tests/`, obra de tela | **Aprovou**, 1 leitura | Fila: mutante de tratamento de erro sobrevivente e smoke de navegador restrito ao sucesso `204`. Zero bloqueio. | **Não** para a mordida específica e para a recusa no navegador. O laudo documenta as duas lacunas. Cobertura Codex desse recorte [nao verificado]. | `logs/AUSENCIA-EFEITO-PELO-ESTADO/c3-1105/opus/opus.md`; `app/docs/RELATO.md:16979,17012` |
| `03e430f59` | FERIADO-SEM-LIMITE-DO-SUPRIMIDO | Única · folha, com export, fechamento, célula e motor no recorte | **Aprovou** c11p. Pelo menos 6 finais identificadas, c3/c6/c7/c8/c11o reprovadas e c11p aprovada. Há também escaladas c11c/c11h. | c3: noturna por par × dia, triagem omitida, cartão × TXT e prova de frota. c6: prova/reversão, campo com dois significados, escopo do motor, segundo predicado e xfail sem fila. c7: noturna com dois significados e selo L-086 sem mordida. c8: predicado paralelo morto. c11c/h: ordem de trava e veto silencioso. c11o: TXT da 09 guardada migra de ramo e muda rubrica. Fila c11o/p: retorno silencioso, guardas duplicadas, lacunas de mutante/RED, trilha engolida, comparação incompleta e risco latente na guarda ≥11. | **Não †** para mudar o TXT da 09: inteira verde, 3/3 mutantes mortos, teste anterior fixava o valor novo e o ver1 c11o não apontou esse achado. **Sim** para a noturna c3 já apontada pelo Codex e para parte dos vetos/travas c11h. **Parcial** para c7/c8: falta de mordida documentada, cobertura Codex específica [nao verificado]. | `logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/laudo.md`; `logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11p/opus/opus.md`; `app/docs/RELATO.md:74,91,97,140,14271,16035,16083–16086,16123,16160,16898` |
| `24851c4f9` | FERIADO-SEM-LIMITE-DO-SUPRIMIDO | Única · folha, com export, fechamento, célula e motor no recorte | **Aprovou** c11p, mesma sequência de leituras da linha anterior | Mesmos achados de noturna, predicado paralelo, travas, selos e TXT da 09. Este é o candidato cuja árvore foi certificada e reutilizada em `03e430f59`. | **Não †** para o TXT da 09, mesma evidência e mesmo achado. Cobertura dos demais itens conforme `03e430f59`. | `logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/laudo.md`; `logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11p/opus/opus.md`; `app/docs/RELATO.md:74,16123,16268,16898` |
| `a6b4feb71` | E4D-CONTRATO-ROTA-B | Dupla · tela | **Reprovou → reprovou → aprovou**, 3 leituras | c4: RED ausente, LEI-AKITA com referência falsa/ausente, mutante só de texto. c9c: POST nativo entrega fragmento, RED observa cabeçalho ignorado pelo navegador, frases de confirmação opostas. Fila de dois significados, compatibilidade de deploy, proxy ORM, segunda porta, guardas duplicadas, trava longa e universos distintos na recobrança. | **Não †** para a falta de RED/mutante da leitura composta e a linhagem LEI-AKITA. O pós-morte identifica dois achados fora do escopo do verificador e um não perguntado. **Parcial** para POST nativo: Codex já flagrou a recusa no fragmento. Cobertura anterior da contradição entre frases [nao verificado]. | `logs/E4D-CONTRATO-ROTA-B/c4/opus/laudo.md`; `logs/E4D-CONTRATO-ROTA-B/c9c/opus/opus.md`; `logs/E4D-CONTRATO-ROTA-B/c11/opus/opus.md`; `app/docs/RELATO.md:15972–15975,16172,16191,16202,16211` |
| `2ec3775a5` | FDS-FERIAS-COM-BATIDA-PORTA | Única · folha, com export e tela | **Reprovou → aprovou**, 2 leituras. A aprovação c11 consta no RELATO. | Reprova: data civil × dia do turno noturno, duas respostas para “o que destrava”, regra de tipo duplicada, rótulo/LEI-AKITA. Fila inicial de permissão, literal de fallback e escolha do primeiro dia. Fila final de leitura duplicada do protesto, ID com dois significados e permissão montada sem a ausência. | **Não** para a cobertura de turno cruzando meia-noite pelos REDs iniciais. Antecedente do verificador Codex para os quatro itens dessa primeira leitura [nao verificado]. **Parcial** na c11: o Codex verificou porta, filtro e permissão, e apontou fixture desatualizada. | `logs/FDS-FERIAS-COM-BATIDA-PORTA/final/opus.md`; `app/docs/RELATO.md:79,15565–15568,16084–16099`; `app/docs/BACKLOG.md:2530` |
| `c833c0c83` | CODEX-FAZ-TUDO-WRAPPER | Dupla · instrumento `bin/` | **Aprovou**, 1 leitura registrada. **sem laudo achado** | Fila registrada de hook legado, grafias/caminhos de `models`, rótulos e prosa da regra de agente misto. | **Parcial**: o BACKLOG atribui a fila conjuntamente ao Opus e ao c7/ver1. A prosa do agente misto já estava no relato do Codex. Atribuição item a item [nao verificado]. | `app/docs/RELATO.md:16111–16112`; `app/docs/BACKLOG.md:2532` |
| `eb3611186` | E4C-F5-INSTANTE | Única · migration `0057/0058` | **Aprovou** a6 com condição. Há reprovações anteriores no canário e nas escaladas. | Escaladas: rollback de fixture, mensagem ambígua, campos e travas sem prova, caminho B ausente, mutantes do próprio teste e veredito textual. Canário: selo de escrita sem mordida, variantes de atribuição, dispensa por escopo e mutantes que não se aplicam ao hash. a6: certificação da árvore mesclada. Fila de projeção envelhecível, estoque sem chamador, janela de migration e campos de projeção sem conferência integral. | **Sim** para boa parte da escalada c4red4, já descrita pelo Codex. **Parcial** no canário: Codex já identificara a classe do censo cego e o Opus trouxe variantes que escapavam. a6 pede prova do merge. A identificação do recorte rotulado `a2` no anexo diverge da cronologia do RELATO. | `logs/E4C-F5-INSTANTE/c4red4/opus_triagem/opus.md`; `logs/E4C-F5-INSTANTE/canario/a2/laudo_opus.md`; `logs/E4C-F5-INSTANTE/canario/a6/opus/verificador.md`; `app/docs/RELATO.md:98,14512–14515,15017–15027,15605,15639–15640,15873` |
| `824500282` | CUSTO-DE-COORDENACAO | Dupla · instrumento `bin/` | **Reprovou → aprovou**, 2 leituras F1 v7/v8. O laudo B3-SOLTA é de outra fatia. | v7: escopo do aval, wrapper tocado. v8: segunda gramática sem paridade, docs/escopo do dinheiro, arquivos fora do brief, selos vermelhos na base, texto morto, except herdado, rótulos e artefato não medido. | Selos e inteira da v7 verdes quanto ao ponto que reprovou. Codex anterior registrou outras falhas de gramática, concorrência e selo. Detecção anterior da edição proibida do wrapper [nao verificado]. | `app/docs/RELATO.md:129,141,15466,15666,15681–15685`; `logs/CUSTO-DE-COORDENACAO/f1v2/v8/opus/verificador.md` |
| `a497c0cce` | FERIADO-UM-JUIZ | Única · folha, com ponto/export/fechamento | **Aprovou condicionalmente → reprovou o pouso imediato**, 2 finais c14. Há registro posterior do cumprimento das condições. | Vigência alcança a comp. 12, reversão 11/12, certificação pós-merge, DIFF do TXT por rubrica, hashes/aviso e retenção de cadastro zero. Fila de aritmética paralela, juiz histórico, campo com dois significados, telemetria e rótulo. | **Sim** para mordida da telemetria principal, apontada pelo Codex ver9 e provada no ver10. **Parcial** para a prova do pouso: inteira anterior em outro SHA e DIFF anterior só de status. A reprova pós-merge exigia certificação e reversão. | `logs/FERIADO-UM-JUIZ/c14/opus/ver10_r.md`; `logs/FERIADO-UM-JUIZ/c14/opus/opus.md`; `logs/FERIADO-UM-JUIZ/c14/opus2/opus.md`; `app/docs/RELATO.md:107,15303,15312,15476,15649` |
| `b82a5ef08` | RETRATO-PDF-CORTA-POR-QUE | Única · folha | **Aprovou** item 2, após escalada **reprovada** | Selo sem mordida contra rederivar o motivo pelo veredito. Fila de escritor indireto, seção do drawer, segunda lista de chaves e nome de teste. | **Parcial**: ver4 já flagrou lacuna de segundo escritor. O Opus demonstrou a mutação de rederivação que sobrevivia às fixtures. O t7 matou as duas variantes. | `logs/RETRATO-PDF-CORTA-POR-QUE/item2/esc/opus.md`; `logs/RETRATO-PDF-CORTA-POR-QUE/item2/final/opus.md`; `app/docs/RELATO.md:15494–15496,15515,15556` |
| `3545ebc07` | CODIGO-DOMINIO-VALIDO | Única · folha, com export/fechamento | **Aprovou com volta obrigatória de teste**, 1 leitura localizada | Pré-requisito de sonda na árvore curada, três lacunas de mordida e nova inteira. Fila de citação O256, limite de dígitos, docstring, leitores omitidos na LEI-AKITA e extensão da prévia. | **Sim** para P1/P2, já no ver1. **Não †** para a guarda rescisão+VIGIA, discriminante novo que o laudo registra como verde falso. Mutantes desse ramo vieram na c3. | `logs/CODIGO-DOMINIO-VALIDO/c1/opus/opus.md`; `app/docs/RELATO.md:15389–15403` |
| `627303c71` | FERIADO-BOTAO-CORTADO | Única · ponto pelo template. Área de tela. Assunto do bundle diz dupla. | **Aprovou o diff**, 1 leitura registrada. **sem laudo achado** | Condição de ordem do smoke. Fila: Tab, aviso do popover só no drawer geral, mutantes opt-in, oscilação do Chromium e rótulo. | **Parcial**: ver4 já apontava lacunas de Tab e do percurso integrado. Cobertura anterior dos demais itens e da condição de ordem [nao verificado]. | `bundle.md`, entrada `627303c71`; `bin/mao_unica.py:199–207`; `app/docs/RELATO.md:109,15321,15352,15370` |
| `93e305860` | CRON-15-PRAZO-0412 | Dupla · instrumento de teste, sem `bin/` | **sem laudo achado** [nao verificado] | Achado do Opus [nao verificado]. O RELATO registra o prazo vencido e os 15 selos que passaram a erro. | Cobertura do achado do Opus [nao verificado]. | `app/docs/RELATO.md:114,15324`; `app/core/tests/marca_cron15.py:27` |
| `279aac944` | CODEX-CONSTROI-MOTOR | Dupla · instrumento `bin/` | **Aprovou** c2 no RELATO. Pelo menos 5 finais no histórico, com reprovações. `opa/opus` e `verif14/opus_c1` repetem o mesmo texto. | Escopo de schema e dos caminhos de teste, certificação VM/pista, GREEN sem rc, RED ausente, teste do Codex executado na VM, autocura, juízes divergentes, vínculo do recibo, reversão, leitores e hunk de outro aval. c2 aprovou com resíduos de quarentena, `ARQUIVOS:`, catálogo e teste ausente. | **Parcial**: verif13 já apontava executor sem juiz, gramática estreita e vínculo da aprovação. A exigência VM/pista foi superada por aval. **Não †** para falso GREEN do selo na opção A, com rc divergente e sem recibo novo. O rc verde foi gravado na c2. | `logs/CODEX-CONSTROI-MOTOR/opus2/opus.md`; `logs/CODEX-CONSTROI-MOTOR/opa/opus/opus.md`; `app/docs/RELATO.md:184,14489,14635,15230–15238,15311`; `app/docs/BACKLOG.md:1145` |
| `59600163c` | O30-LOTE-MINIMA | Dupla · tela | **sem laudo achado** [nao verificado] | Achados [nao verificado]. O Opus que aparece no RELATO é da F3, obra distinta. | [nao verificado] | `app/docs/RELATO.md:190–191,14368` |
| `123713978` | V6-LISTA-ORFAS | Dupla · instrumento `bin/` | **sem laudo achado** [nao verificado] | [nao verificado] | [nao verificado] | `app/docs/RELATO.md:14358`; `app/docs/BACKLOG.md:2288` |
| `a6e4ed534` | SUITE-ROTEIA-F2 | Dupla · instrumento `bin/` | **sem laudo achado** [nao verificado] | Achado do Opus [nao verificado]. | O registro traz RED, GREEN, 41 mutantes e uma volta Codex com zero procedente. Cobertura de achado do Opus [nao verificado]. | `app/docs/RELATO.md:14292,14298,14321`; `app/docs/BACKLOG.md:2287` |
| `78cb8aee4` | AGENTE-NO-MODELO-NA-FONTE | Dupla · instrumento `bin/` | **sem laudo achado** [nao verificado] | Achados do Opus [nao verificado]. Há lista de pouso no BACKLOG. | [nao verificado] | `app/docs/RELATO.md:14295,14300`; `app/docs/BACKLOG.md:2219` |
| `b0cf0c2cd` | SUITE-ROTEIA-PARA-PISTA | Dupla · instrumento `bin/` | **Reprovou → aprovou**, 2 leituras registradas. **sem laudo achado** | c1e: selo sem caso/mutante nos guardas de log e recibo, falso vermelho SIGPIPE. Fila de `oom=` em duas leituras, `ssh` sem `-n`, ausência de checagem do SHA e rc com dois sentidos. | **Sim** para SIGPIPE, já repassado ao Opus. **Não** para caso/mutante dos dois guardas na c1e. Cobertura deles nas três voltas Codex anteriores [nao verificado]. | `app/docs/RELATO.md:280,318,348,355,14290`; `app/docs/BACKLOG.md:2286` |
| `c335fc504` | VIGIA-DISCO | Dupla · instrumento `bin/` | **sem laudo achado** [nao verificado] | Achados do Opus [nao verificado]. Há achados do pre-verificador Codex na v3 e lista de pouso. | [nao verificado] para Opus final. | `app/docs/RELATO.md:210,226,14280,14318` |
| `b4798cbf4` | CLEAR-NAO-PARA-A-NOITE | Dupla · instrumento `bin/` | Escalada Opus v4 sobre a **cópia v3**. Final da v4b **sem laudo achado** [nao verificado]. | Na v3: parada noturna sem disparo ativo sem caso no selo, recado recria a palavra que para o keepalive, mecanismos fora do aval e blocos de handoff/trava. A v4b pousou com lista do pre-verificador. | **Não** para caso noturno no selo da v3. **Parcial** para a escalada, que revisita achados do v3.r. Cobertura Codex de cada um dos dois casos de parada [nao verificado]. | `logs/CLEAR-NAO-PARA-A-NOITE/opus_v4.md`; `app/docs/RELATO.md:225,394,14279,14319` |
| `eb76e7be7` | PORTA-CONFERE-TRAVA | Dupla nos 20 caminhos visíveis. Área de trava/célula, família integral [nao verificado] | c2d **reprovou só o pouso**. Candidato 3 certificado e pousado. Nova leitura Opus [nao verificado]. | Pré-requisito de árvore certificada e censo de trava do PAR. Fila de identidade/empresa, validação de entrada, reabertura, estampa, FK em cache e precedência. | **Parcial**: mutantes e RED cobriam parte da porta, com 4 FAIL úteis e 4 ERROR de API. A prova da árvore e o censo dos três sítios foram feitos depois da reprova. | `logs/PORTA-CONFERE-TRAVA/c2d/opus_final.md`; `app/docs/RELATO.md:222,236,273,281,295,319` |
| `c982a99f7` | PORTA-CONFERE-TRAVA | Dupla nos 20 caminhos visíveis. Área de trava/célula, família integral [nao verificado] | Mesma **reprova de pouso** c2d. O candidato 2 falhou na pista e foi substituído pelo candidato 3. | Certificação e censo como na linha anterior. A falh

[truncado em 20000 de 25367 caracteres]

## 02/12 18:20 · sessao 253b993569e0 · PISTA3-NA-ESTEIRA · construtor · origem=Code

Corrigi os dois bloqueios da ver12 em `bin/suite.sh` e acrescentei os REDs em `bin/tests/test_suite_pouso_na_pista.sh`. [bin/suite.sh:381](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:381) · [bin/tests/test_suite_pouso_na_pista.sh:857](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:857)

1. **`imagem=` com TAB.** Pouso e legado reconhecem o marcador após a mesma normalização de brancos. No caso literal da ver12, a primeira espera encerra a coleta e o juiz recebe os bytes originais do bloco. [bin/suite.sh:385](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:385) · [bin/suite.sh:587](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:587) · [bin/suite.sh:647](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:647) · [bin/tests/test_suite_pouso_na_pista.sh:376](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:376) [nao verificado]
2. **Leitura por faixa.** Pouso, legado e estimativa usam o mesmo recorte. O caso literal de `rc=0 rc=1` com imagem e OOM apenas em outro job agora retorna 71 por recibo incompleto. Um bloco completo com `rc` contraditório retorna 71 antes do log. A estimativa retorna 71 se `inicio=` ou `fim=` se repetir no cabeçalho. [bin/suite.sh:488](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:488) · [bin/suite.sh:557](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:557) · [bin/suite.sh:584](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:584) · [bin/suite.sh:622](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:622) [nao verificado]

### REDs e mutantes

| Caso | Mutação e motivo da falha |
|---|---|
| TAB no pouso e no legado | Voltar a retirar o branco inicial só de `id=`. O pouso repete a espera, recebe o mesmo stdout com SSH 255 e cai em rc 71. O legado também cai em rc 71, no lugar do rc 7 da VM. [Selo:1010](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:1010) | [nao verificado]
| Imagem e OOM de outro job | Trocar o recorte pelo stdout inteiro. O rc continua 71, mas o diagnóstico muda de `recibo incompleto` para `recibo contraditorio (rc)`, pois o mutante encontrou a imagem do outro job. Na c14, o mesmo caso saía com rc 0. [Selo:567](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:567) · [Selo:1053](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:1053) |
| `rc` contraditório com imagem no próprio bloco | Substituir a validação dos campos por `true`. O legado aceita o primeiro `rc=0` e sai com rc 0. [Selo:1055](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:1055) |
| `inicio=` e `fim=` repetidos, em casos separados | Desativar a guarda de repetição. Cada caso toma a última data, calcula `D=1200s` e sai com rc 0. [Selo:600](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:600) · [Selo:1070](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:1070) |

### Selos executados a partir de `app/`

- `PYTHONDONTWRITEBYTECODE=1 bash ../bin/tests/test_suite_pouso_na_pista.sh` → **rc 0**, com os casos da cópia e os mutantes. [Selo:981](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:981)
- `PYTHONDONTWRITEBYTECODE=1 bash ../bin/tests/test_suite_pouso_na_pista.sh --red-base --c14` → **rc 0**, com os seis REDs pelos motivos esperados. [Selo:878](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:878)
- `PYTHONDONTWRITEBYTECODE=1 bash ../bin/tests/test_suite_pouso_na_pista.sh --red-base --c13` → **rc 0**. [Selo:889](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:889)

Ocorrência desses formatos no lançador real [nao verificado].

### PATCH LISTA FECHADA

O diff realinha os mutantes do selo de rota ao seletor de ID, à validação de SHA e à guarda de nova tentativa. `git apply --check` e `bash -n` retornaram **rc 0**. Exercitei os três mutantes com dublês. A execução integral do selo cria commits de fixture e fica [nao verificado]. [bin/tests/test_suite_rota_pista.sh:142](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:142) · [bin/tests/test_suite_rota_pista.sh:442](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:442) [nao verificado]

```diff
--- a/bin/tests/test_suite_rota_pista.sh
+++ b/bin/tests/test_suite_rota_pista.sh
@@ -369,3 +369,2 @@
 _caso_infra_parcial() { local ok=0; _caso_infra "$1" parcial 'recibo incompleto' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
-_caso_infra_outro() { _caso_infra "$1" outro; }
 _caso_infra_oom1() { _caso_infra "$1" oom1; }
@@ -384,3 +383,3 @@
 _caso_infra_outro_id() { local ok=0; _caso_infra "$1" outro_id 'espera sem o recibo' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
-_caso_infra_outro_sha() { _caso_infra "$1" outro_sha 'espera sem o recibo'; }
+_caso_infra_outro_sha() { local ok=0; _caso_infra "$1" outro_sha 'espera sem o recibo' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
 # 71 que chegou ao ambiente (imagem=) ou a teste (Ran/veredito) nao e recusa: sem cabecalho ou com ele, e ERRO-INFRA [nao verificado]
@@ -426,3 +425,2 @@
 # (o recibo parcial sem imagem= cai em DUAS guardas, completo e oom=0: o mutante oom_ignorado prova a segunda)
-_mutante veredito_de_outro_job '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro 'rc 0 (esperado 71)'
 _mutante oom_ignorado "-oE 'oom=[^ ]*')\" = oom=0 ]" "-oE 'oom=[^ ]*')\" != oom=X ]" _caso_infra_oom1 'rc 0 (esperado 71)'
@@ -441,4 +439,4 @@
 _mutante recusa_nua_de_outro_id " && ! /bin/grep -q '^id=' <<< \"\$esp\"" '' _caso_infra_recusa_outro_id 'caiu na VM depois do aceite'
-_mutante id_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' _caso_infra_outro_id 'rc 0 (esperado 71)'
-_mutante sha_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=$id sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro_sha 'rc 0 (esperado 71)'
+_mutante id_do_recibo_frouxo 'if (cabecalho == pedido)' 'if (1)' _caso_infra_outro_id 'rc 0 (esperado 71)'
+_mutante sha_do_recibo_frouxo '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro_sha 'rc 0 (esperado 71)'
 _mutante recusa_nua_com_imagem '[ -z "$ran_r$ver_r" ] && [ -z "$completo" ] && ' '[ -z "$ran_r$ver_r" ] && ' _caso_infra_recusa_nua_img 'caiu na VM depois do aceite'
@@ -453,3 +451,3 @@
 _mutante espera_sai_sem_cabecalho '{ [ -n "$cab" ] && [ -n "$completo" ]; } && break' '{ [ -n "$completo" ]; } && break' \
-  _caso_infra_outro_id 'espera chamado 1 vez(es) (esperado 3)'
+  _caso_infra_outro_sha 'espera chamado 1 vez(es) (esperado 3)'
 _mutante espera_71_sem_break '[ "$erc" = 71 ] && break' ':' _caso_infra_recusa_cab_ran 'espera chamado 3 vez(es) (esperado 1)'
```

## 02/12 18:16 · sessao 89c39aef3357 · RAMO2-HERANCA-VAO · leitura · origem=Code

### 1. Script

```python
import json
import sys
from contextlib import ExitStack
from datetime import timedelta
from itertools import groupby
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento
from ponto.motor_calculo_v2 import MotorBase, MotorComercial, ResultadoMes, localizar
from ponto.services import fechamento


NV = "[nao verificado]"
ANO = 2026
SEIS_DIAS = timedelta(days=6)
SETE_DIAS = timedelta(days=7)
CAMPOS_DSR = ("semanas_dsr_ok", "semanas_dsr_perdido", "horas_reflexo_dsr")


def estado_dsr(resultado):
    return tuple(getattr(resultado, campo) for campo in CAMPOS_DSR)


def totais_dsr(resultado):
    return dict(zip(CAMPOS_DSR, estado_dsr(resultado))) if resultado is not None else None


def segunda(dia):
    return dia - timedelta(days=dia.weekday())


def segundas(ini, fim):
    dia = segunda(ini)
    while dia <= fim:
        yield dia
        dia += SETE_DIAS


def extras(periodo):
    return {
        "minutos_extra": periodo.minutos_extra,
        "minutos_extra_50": periodo.minutos_extra_50,
        "minutos_extra_100": periodo.minutos_extra_100,
        "minutos_extra_100_feriado": periodo.minutos_extra_100_feriado,
    }


def observar_calculo(calcular, fase, args, kwargs):
    codigo = fase.calcular_mes.__code__
    serie = []
    extras_da_fase = {}

    def amostrar(frame, evento, valor):
        r = valor if evento == "return" else frame.f_locals.get("resultado")
        if isinstance(r, ResultadoMes):
            estado = estado_dsr(r)
            if not serie or serie[-1] != estado:
                serie.append(estado)
            if evento == "return":
                for p in r.periodos + r.periodos_ft:
                    extras_da_fase[id(p)] = extras(p)
        return amostrar

    def selecionar(frame, evento, valor):
        return amostrar if evento == "call" and frame.f_code is codigo else None

    trace_anterior = sys.gettrace()
    sys.settrace(selecionar)
    try:
        resultado = calcular(*args, **kwargs)
    finally:
        sys.settrace(trace_anterior)
    return resultado, serie, extras_da_fase


def ler_semanas(serie, semanas, resultado):
    zeros = [i for i, estado in enumerate(serie) if estado == (0, 0, 0.0)]
    if not zeros:
        return {}

    # No Comercial, o último zero inicia a passagem que vale para o fechamento.
    finais = [
        list(grupo)[-1]
        for _, grupo in groupby(serie[zeros[-1] + 1:], key=lambda estado: estado[:2])
    ]
    if not finais or len(finais) != len(semanas) or finais[-1] != estado_dsr(resultado):
        return {}

    lidas = {}
    anterior = (0, 0, 0.0)
    for dia, atual in zip(semanas, finais):
        delta = (atual[0] - anterior[0], atual[1] - anterior[1])
        if delta not in ((1, 0), (0, 1)):
            return {}
        lidas[dia] = (delta == (1, 0), atual[2] - anterior[2])
        anterior = atual
    return lidas


def sondar(colab, mes):
    apurar_real = fechamento.apurar_por_fatia
    fatias = []
    apuracoes = []

    def apurar_observado(c, ini, fim, batidas, escalas, celulas, montar, *args, **kwargs):
        with ExitStack() as patches:
            def montar_observado(*m_args, **m_kwargs):
                motor = montar(*m_args, **m_kwargs)
                calcular = motor.calcular_mes
                fase = MotorComercial if isinstance(motor, MotorComercial) else MotorBase

                def calcular_observado(batidas, data_ini, data_fim, *c_args, **c_kwargs):
                    resultado, serie, extras_fase = observar_calculo(
                        calcular, fase, (batidas, data_ini, data_fim, *c_args), c_kwargs
                    )
                    fatias.append((
                        data_ini, data_fim, type(motor).__name__, fase.__name__,
                        resultado, serie, extras_fase,
                    ))
                    return resultado

                patches.enter_context(patch.object(motor, "calcular_mes", calcular_observado))
                return motor

            ap = apurar_real(
                c, ini, fim, batidas, escalas, celulas, montar_observado, *args, **kwargs
            )
        apuracoes.append(ap.resultado)
        return ap

    with patch.object(fechamento, "apurar_por_fatia", apurar_observado):
        mensal = fechamento.recalcular_fechamento_mes(
            mes, ANO, colaborador_ids=[colab.pk], somente_leitura=True,
            lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True,
        ).get(colab.pk)

    ini, fim = janela_fechamento(mes, ANO, colab.empresa)
    caso = {"colaborador_id": colab.pk, "competencia": f"{ANO}-{mes:02d}"}
    linhas = {
        seg: dict(caso, tipo="semana_dsr", inicio=seg, fim=seg + SEIS_DIAS,
                  fatias=[], periodos=[])
        for seg in segundas(ini, fim)
    }
    periodos_sem_semana = []

    for numero, (a, b, motor, fase, r, serie, extras_fase) in enumerate(fatias, 1):
        semanas = list(segundas(a, b))
        lidas = ler_semanas(serie, semanas, r)
        for seg in semanas:
            dom = seg + SEIS_DIAS
            elegibilidade = motivo = reflexo = NV
            if seg in lidas:
                ok, reflexo = lidas[seg]
                elegibilidade = "ok" if ok else "perdido"
                motivo = ("sem_falta_injustificada_em_dia_obrigatorio" if ok
                          else "falta_injustificada_em_dia_obrigatorio")
            linhas[seg]["fatias"].append({
                "fatia": numero, "motor": motor, "fase_dsr": fase,
                "inicio_na_fatia": max(seg, a), "fim_na_fatia": min(dom, b),
                "elegibilidade": elegibilidade, "motivo": motivo,
                "datas_falta_motor_base": sorted(d for d in r.datas_falta if seg <= d <= dom),
                "horas_he_dsr_sem_dobra_feriado": NV,
                "dias_distintos_trabalhados_divisor": NV,
                "dias_restantes": NV,
                "horas_reflexo_dsr": reflexo,
            })

        mapa = getattr(r, "dia_da_jornada", None) or {}
        for categoria, periodos in (("normal", r.periodos), ("folga_trabalhada", r.periodos_ft)):
            for p in periodos:
                entrada = timezone.localtime(localizar(p.entrada))
                saida = timezone.localtime(localizar(p.saida)) if p.saida is not None else None
                dia = mapa.get(id(p))
                seg = segunda(dia if dia is not None else entrada.date())
                item = {
                    "fatia": numero, "categoria": categoria,
                    "data_civil_entrada": entrada.date(),
                    "dia_da_jornada": dia if dia is not None else NV,
                    "entrada": entrada, "saida": saida,
                    "extras_finais": extras(p),
                    "extras_no_retorno_da_fase_dsr": extras_fase.get(id(p), NV),
                }
                destino = linhas[seg]["periodos"] if seg in linhas else periodos_sem_semana
                destino.append(item)

    resumo = dict(
        caso, tipo="fechamento", inicio=ini, fim=fim, fatias_observadas=len(fatias),
        dsr_apuracao=[totais_dsr(r) for r in apuracoes],
        dsr_fechamento=totais_dsr(mensal),
        periodos_sem_semana=periodos_sem_semana,
    )
    return [resumo, *linhas.values()]


def rodar():
    if connection.settings_dict["NAME"] != "sombra" or connection.schema_name != "juliani":
        raise RuntimeError("A sonda exige banco sombra e schema juliani.")
    if connection.in_atomic_block or not connection.get_autocommit():
        raise RuntimeError("A sonda precisa iniciar a própria transação.")

    db = connection.connection
    read_only_anterior = db.read_only
    db.read_only = True
    try:
        with transaction.atomic():
            col922 = Colaborador.objects.select_related("empresa").get(pk=922)
            col297 = Colaborador.objects.select_related("empresa").get(pk=297)
            exportacao = competencia_entregue(col922.empresa_id, 11, ANO, registro=True)
            linhas = [{
                "tipo": "exportacao_dominio", "competencia": "2026-11",
                "colaborador_id": col922.pk, "empresa_id": col922.empresa_id,
                "vigente": exportacao is not None,
                "gerado_em": timezone.localtime(exportacao.gerado_em) if exportacao else None,
                "gerado_por_id": exportacao.gerado_por_id if exportacao else None,
            }]
            linhas.extend(sondar(col922, 11))
            linhas.extend(sondar(col297, 10))
            transaction.set_rollback(True)
    finally:
        db.read_only = read_only_anterior

    for linha in linhas:
        print("JSONDUMP " + json.dumps(linha, default=lambda valor: valor.isoformat(),
                                       ensure_ascii=False, sort_keys=True, allow_nan=False))


rodar()
```

### 2. Funções e atributos usados

- **Entrada e transação.** `--rodar` monta a árvore indicada por `SOMBRA_ARVORE` e executa o arquivo em `tenant_command shell --schema=juliani`. O Python configura `read_only` na conexão psycopg antes de abrir o `atomic`, usa o ORM e encerra com rollback. A cópia declara Django, django-tenants e psycopg 3. A execução integrada na sombra está [nao verificado]. `bin/sombra.sh:182–191,483–493` · `app/config/settings/saas.py:83–95` · `app/config/settings/sombra.py:29,47–51` · `app/requirements.txt:13–21`
- **Fechamento e fatias.** `recalcular_fechamento_mes` restringe o universo por `colaborador_ids`. `somente_leitura=True` com `lavrar_dias_pagos=False` desativa a gravação. `retornar_objeto=True` devolve o `FechamentoMensal` destacado, com `semanas_dsr_ok`, `semanas_dsr_perdido` e `horas_reflexo_dsr`. A sonda chama o `apurar_por_fatia` real e observa seu `resultado` e o `calcular_mes` de cada motor que a fábrica original entrega. `app/ponto/services/fechamento.py:637–648,722–733,937–970,1330–1346,1510–1517,1539–1542,1998–2002` · `app/ponto/services/fechamento.py:381–386,443–492` · `app/ponto/models.py:468–470`
- **Janela e períodos.** `janela_fechamento` usa o corte da empresa. `ResultadoMes` fornece `periodos`, `periodos_ft` e `datas_falta`. O mapa `dia_da_jornada` é publicado por `id(periodo)` e mesclado pelo fechamento. `PeriodoCalculo` fornece `entrada`, `saida` e os quatro campos de extra impressos. `localizar` normaliza as pontas antes de `timezone.localtime`. `app/ponto/janelas.py:21–32,47–68` · `app/ponto/services/fechamento.py:120–132,473–483,834–837,1052–1054` · `app/ponto/motor_calculo_v2.py:73–79,208–219,269–283,1162–1169,2721–2723` · `app/config/settings/base.py:93–96`
- **Leitura semanal.** O trace usa o frame para localizar `resultado` e lê seus atributos. Cada semana incrementa um dos dois contadores, seguido do eventual acréscimo no acumulador de reflexo. O Comercial zera os três campos e faz a passagem final. O Partido conserva o DSR do `super()` e pode alterar as extras depois. O fechamento injeta os dias previstos e as justificativas que dão sentido ao motivo impresso. `app/ponto/motor_calculo_v2.py:873–877,2805–2884,3130–3139,3160–3168,3398–3417,3528–3556,3674–3726` · `app/ponto/services/fechamento.py:937–954` · `app/core/regua_cct.py:428–434,449–457,477–479` · `app/ponto/motor_calculo_v2.py:3912–3922`
- **Exportação.** `Colaborador.empresa_id` vem da FK `empresa`. `competencia_entregue(..., registro=True)` devolve a exportação mais recente pelo par `(gerado_em, pk)` se ela continua válida, ou `None`. `gerado_por_id` é o ID da FK `gerado_por`. `app/colaboradores/models.py:283,321` · `app/folha/models.py:75–81,96–97,120–137,192–226` · `app/folha/export.py:661–699`

### 3. O que cada linha prova

- **`exportacao_dominio`** mostra a empresa cadastrada para o 922 na sombra e a resposta do juiz de vigência para 11/2026. Se `vigente` for `true`, traz o instante de geração e o ID de quem gerou. Os valores efetivos estão [nao verificado]. `app/colaboradores/models.py:321` · `app/folha/export.py:685–699` · `app/folha/models.py:75–81`
- **`fechamento`** mostra o total bruto composto e o total devolvido pelo fechamento, que arredonda o reflexo a quatro casas quando calcula. `fatias_observadas` informa quantas chamadas do motor a sonda capturou. A guarda pode devolver o mensal gravado sem chamar o motor. Na cópia, a tabela de guarda contém 09/2026. `app/ponto/services/fechamento.py:38–52,768–785,443–492,1330–1346`
- **`semana_dsr`** mostra uma semana de segunda a domingo. Cada item em `fatias` traz o intervalo que entrou naquela chamada, o contador que avançou e o incremento do reflexo observado. Uma troca de vínculo pode produzir duas apurações para a mesma semana civil. `datas_falta_motor_base` são as datas que o Base registrou. Os períodos são exibidos pelo dia publicado da jornada, com a data civil como chave de exibição quando falta o mapa. O anexo registra que, na `main`, o Base usava a data civil para encaixar as extras na semana e contar o divisor. `app/ponto/services/fechamento.py:318–356,443–467` · `app/ponto/motor_calculo_v2.py:2805–2884,3681–3721` · `r.md:9`
- **HE semanal sem dobra, divisor e dias restantes** ficam em variáveis locais do motor. Os três campos saem como `[nao verificado]` com a leitura restrita aos atributos de `ResultadoMes`. Para expô-los dessa forma, o motor teria de publicá-los por semana. Os minutos de cada período são leituras diretas, inclusive no retorno da fase que apurou o DSR. A causa individual dos deltas continua [nao verificado]. `app/ponto/motor_calculo_v2.py:269–283,2864–2883,3704–3720` · `comparacao.txt:1–10`

**Alcance de `READ ONLY`.** O `--rodar` desta cópia chama `lavra_de_prod` antes de entrar no shell. Essa etapa consulta produção, grava arquivos e faz `update_or_create` na sombra. O lançador também grava a saída com `tee`. Se a exigência de só leitura vale para a invocação inteira, ela é incompatível com esse `--rodar`. A transação do script cobre a sonda dentro do shell. `bin/sombra.sh:136–167,483–493`

## 02/12 18:12 · sessao c0833d7aee26 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

BLOQUEIA 4

1. **O E2 pode dar baixa na segunda tentativa com a disputa ainda aberta.** Os dois `except` já existiam. O r2 passou a anexar suas exceções à lista `falhas`. O consumidor lê essa lista, incrementa `EventoCelula.tentativas`, grava `erro`, mantém o evento pendente e incrementa o contador que o command imprime. Reproduzi em memória a falha transitória de C7 após o carimbo da única pergunta: a primeira passada confirmou o carimbo e deixou o evento pendente. A segunda excluiu a pergunta já materializada, deixou de chamar C7 e deu baixa. Há outra lacuna na mesma etapa: o iterador do E2 só registra em log uma exceção Python de C6 ou da tranca. O `SELECT 1` detecta transação SQL abortada, e essa exceção Python ainda pode terminar em baixa. `app/chamados/reconciliador.py:679–744,754–756,790–808,1518–1546,1562–1563`, `app/chamados/management/commands/consumir_eventos_celula.py:31–37`, `app/ponto/tests/test_os6_turno_aberto_saida.py:97,406–413`

2. **A escrita síncrona mistura a resposta no corte com a resposta corrente.** No S143 às 11h, uma resposta automática das 12h fica fora da composta histórica. Se o C6 já dá a pergunta por morta pela célula, o S143 ainda pede `resposta='validar'`. A porta pode então gravar a validação às 11h com `ato_texto` das 12h. A resposta automática preserva validação, portanto o par corrente pode passar. No S2, confirmei em memória que a composta histórica devolve a resposta anterior e, para o mesmo corte, `_slot_esperado` devolve `VETO_TEMPORAL` ao ler a resposta corrente posterior. O fecho também perde o corte no gate O168 do pai e no receiver síncrono S144. Em C7, o recorte de `materializada_em` ficou duplicado em relação à projeção do C6. `app/chamados/services/disputa_emissao.py:1724–1767,2104–2125`, `app/chamados/models.py:713–746,2040–2054,3502–3529,4595–4606,4647–4656`, `app/chamados/juizes.py:360–382,805–807,1487–1507,1554–1570`, `app/chamados/veredito_lavrado.py:254–276`, `app/chamados/signals.py:153–171`, `app/chamados/services/materializacao.py:2360–2376`

3. **O RED verde de 42148 deixa a cura do consumidor desligada.** Os três testes de `turno_aberto` passaram em memória. O caso com FK e marco nomeado também passou ao desligar, um por vez, a religação, o E2 do outbox e a retratação por premissa. O cartório ordinário já pode fazer lavra → E2 → fecho antes da drenagem. O caso sem FK morde esses três desligamentos e prova religação, carimbo pelo fato e fechamento, mesmo com outra entrada aberta. Ainda assim, retirar `agora=agora` da religação passa nos três casos, pois o relógio da fixture fica congelado no instante da sincronização. O selo da fábrica morde `if False` pela ausência do efeito antes da baixa. O controle do furo retido existe no C20 ORM, execução [nao verificado]. `app/ponto/tests/test_os6_turno_aberto_saida.py:53–71,258–264,300–315,378–434`, `app/chamados/reconciliador.py:1560–1583`, `app/chamados/rejuncao.py:138–152`, `app/ponto/services/cartorio.py:1019–1049`, `app/chamados/tests/test_c20_juiz3_outbox.py:270–311`

4. **MÃO ÚNICA. O E2 ainda pode escrever em competência entregue fora da cerca.** Considere um evento de novembro e, para o mesmo colaborador, uma pergunta de setembro em outra célula, absolvida, sem carimbo e com C20 liberado por toque administrativo. O lote chama o E2 para o colaborador inteiro. O seletor e o laço chegam à porta sem testar K6. O carimbo usa a porta existente, mas a retenção depende de coletor ou cerca ativos. O `save` também consulta K6 apenas dentro da cerca. A chamada ordinária do cartório continua com o mesmo alcance. O caminho de escrita está demonstrado pelo código. Ocorrência em produção [nao verificado]. `app/chamados/reconciliador.py:676–705,747–808,1559–1564`, `app/chamados/juizes.py:1127–1144`, `app/chamados/models.py:3531–3547,3916–3932`, `app/chamados/services/fio.py:1532–1542,1603–1623,1697–1712`, `app/ponto/services/cartorio.py:1019–1027`

### Trava, face SQL e recorte

- **HE passa por inspeção.** A ordem é `Colaborador → DecisaoHE` na decisão humana, na ponta pequena, na revogação e na autorização em lote. O lote de recusa delega à porta humana. O consumidor chama `trava_na_ordem` antes das etapas e chega à ponta com o dono travado. Os `INSERT` e `UPDATE` de produção localizados ficam em `_gravar` e `_marcar_revogada`, sob esses chamadores. A troca para `trava_na_ordem` direta preserva o comportamento do wrapper anterior. O selo de memória passou e mordeu a retirada da trava. O teste com duas transações, chave inicialmente ausente e uma linha vigente existe. Execução em PostgreSQL [nao verificado]. `app/chamados/models.py:2939–2945,2986–2994`, `app/chamados/reconciliador.py:1522–1526,1584–1588`, `app/ponto/portas/he.py:65–86,151–156,203–217,269–276,360–362,398–400,430–442,500–539,608–631`, `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:15–29,88–96`, `app/ponto/tests/test_atomicidade_porta_he.py:97–150`
- **A face SQL e o degrau de validação do C6 coincidem por inspeção para perguntas persistidas.** Validação às 10h e devolução às 12h dão validação vigente no corte às 11h. O corte precede a redução, `desde` é inclusivo, as linhas reais empatadas usam PK e o passivo vem depois no mesmo instante. O E2 tem universo menor: validação às 10h, devolução às 11h, coluna residual às 10h, corte às 12h, célula `concorde` e sem carimbo. A composta dá validação nula, ancoradas inclui a pergunta e C6 pode encerrá-la pela célula. O E2 a exclui pela coluna crua. O teste afirma essa diferença de seleção e o laço ainda entrega a decisão final ao C6. A `q_vivas` geral tem contrato de continência. Execução ORM [nao verificado]. `app/chamados/models.py:3751–3788,3818–3865,4609–4656,4723–4732`, `app/chamados/juizes.py:1502–1507,1554–1570`, `app/chamados/reconciliador.py:747–808`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:179–227`
- **O recorte removeu a composição nova do CSF e o contexto global da OS6.** A passada ordinária do cartório, o gate O168, o signal de rejulgamento e o relógio local de COBPARC continuam presentes, com selos próprios. No consumidor, a sequência é religar chamados, religar perguntas, executar E2, retratar chamados e reavaliar premissa. Os dois testes focados em texto histórico e reaponte passaram em memória. No selo C20 avulso, cinco casos passaram e um parou no import de `django.utils`. `app/ponto/services/cartorio.py:88–106,1012–1049`, `app/chamados/models.py:724–747`, `app/chamados/signals.py:193–222`, `app/chamados/reconciliador.py:1501–1526,1553–1588`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:248–257`, `app/ponto/tests/test_cobparc7_instante_do_ato.py:46–62`, `app/chamados/tests/test_os6_relogio_memoria.py:46–110`, `app/chamados/tests/test_e4_c20.py:93`, `app/chamados/services/fabrica_da_celula.py:326`
- **42148 é verde na fixture com lastro injetado.** Ela termina com `celula_absolveu`, chamado encerrado e célula rejulgada `concorde`, com a luz da saída. Os três testes da classe pedem marco nomeado. Na busca literal da cópia, não encontrei `36403`. Equivalência com outra fixture, estado gravado de 42148 e 36403 e efeitos nos seis casos de produção [nao verificado]. `app/ponto/tests/test_os6_turno_aberto_saida.py:53–63,378–389,419–434`

### Quem escreve e quem lê

| Campos | Escrita e leitura |
|---|---|
| `EventoCelula.colaborador_id`, `celula_id`, `data`, `criado_em`, `processado_em`, `tentativas`, `erro` | `emitir_evento_celula` insere a identidade e o modelo carimba criação e defaults. O consumidor escreve baixa, tentativas e erro. Seleção, vigia, religação e fábrica leem identidade, criação e estado da fila. Leitor de `erro` persistido em produção [nao verificado]. `app/ponto/portas/celula.py:981–991`, `app/escala/models.py:1858–1877`, `app/chamados/reconciliador.py:1404–1426,1501–1508,1533–1549`, `app/chamados/rejuncao.py:130–148`, `app/chamados/services/fabrica_da_celula.py:288–302`, `app/ponto/services/vigia_de_hora.py:100–109` |
| Chamado `status_local`, `resolvido_em`, `via_encerramento`, `atualizado_em`, `respondido_por`, `urgencia`, `urgencia_original`, `celula_id` | `_gravar_estado` e o ritual de urgência persistem a transição. `vinculos.apontar_celula` grava a FK. Portões, painel, signals e vigia de justificativa leem o estado, vínculo e carimbos. O próprio núcleo lê `urgencia_original` na reabertura. Leitor específico de `respondido_por` nesta passagem [nao verificado]. `app/chamados/models.py:241–266,309–314,486–500,1414–1423`, `app/chamados/services/vinculos.py:93–102`, `app/chamados/services/painel.py:96–118,158–190`, `app/chamados/signals.py:94–121,184–222`, `app/ponto/services/justificativa.py:359–374` |
| Pergunta `celula_id`, `data_evento`, `chamado_destino_id`, `conversa`, `materializada_em`, `materializada_por`, `via_resolucao` | Costura, nascimento e portas de carimbo/descarimbo escrevem. C5, C6, C7, E2, S143 e fio leem. E2 e S144 chamam o mesmo carimbo. `app/chamados/services/fio.py:962–995,1141–1150`, `app/chamados/models.py:3126–3131,3409–3420,3442–3446,3531–3547,3589–3598`, `app/chamados/juizes.py:1502–1578`, `app/chamados/reconciliador.py:747–808`, `app/chamados/services/disputa_emissao.py:2043–2053`, `app/templates/chamados/partials/_card_atendimento.html:191–195` |
| Pergunta `respondida_em`, `resposta_colab`, `validada_em`, `validada_por` e sequência `ato`, `ato_em`, `ato_por`, `ato_texto`, `ato_motivo`, `resposta_mantem_validacao` | Resposta humana/automática, validação/devolução e carimbo escrevem pela porta de projeção e sequência. `leitura`/`composta`, as faces SQL, C6/C21 e C7 leem. `ato_motivo` continua sendo trilha. Quem controla se uma resposta limpa validação é `resposta_mantem_validacao`. O defeito do item 2 usa o texto corrente como foto de um ato anterior. `app/docs/JUIZES.md:38–39,102–109`, `app/chamados/services/disputa_emissao.py:1532–1555,1750–1767`, `app/chamados/services/validacao.py:171–178,310–318`, `app/chamados/models.py:3502–3546,3751–3788,4594–4656,4723–4732,4882–4906` |
| S2 `veredito_lavrado`, `julgado_em`, `janela_expira_em`; disputa `fechada_em`, `fechada_por`, `resolucao`, `motivo_fechamento`; `_agora_do_fecho` | `lavrar` calcula os três campos de S2. Costura e carimbo persistem a lavra. Tarefa, raio-X e `esta_stale` leem. `DisputaSupervisao.fechar` grava o fecho e a reabertura limpa seus campos. Porta, trilha e receivers leem. `_agora_do_fecho` é transitório, escrito e restaurado nos dois modelos, com o mesmo significado para os receivers pai e S143. `app/chamados/veredito_lavrado.py:215–236,254–276`, `app/chamados/services/fio.py:983–995`, `app/chamados/models.py:309–314,3538–3546,2096–2099,2202–2215,2428–2432`, `app/chamados/services/tarefa_do_dia.py:485–489`, `app/chamados/services/raiox.py:31–48`, `app/chamados/signals.py:29–48,119–121,138–169` |
| `DecisaoHE` por `(colaborador, data)`, estado, origem, autor, motivo, minutos, datas e revogação | `_gravar` cria, atualiza e limpa a revogação. `_marcar_revogada` grava `revogada_em`, `revogada_motivo` e `minutos_na_revogacao`. Modelo carimba criação e atualização. Porta, trilha, gestão, ponta e motor leem. `app/ponto/portas/he.py:61–99,144–148,427–442`, `app/ponto/models.py:1319–1376`, `app/ponto/services/gestao_he.py:93,123`, `app/ponto/services/ponta_pequena.py:39–61`, `app/ponto/motor_calculo_v2.py:1573–1581,1913` |

### FILA

- **E4C.** Relógio geral, testemunhas, cron e avulso. Restam o relógio local do cartório e seus leitores em C2, lista do admin e cluster. `julgar_celula` ainda pode derivar `hoje` da hora corrente, checar o fim com outra leitura e gravar com `agora` recebido. A lavra da célula segue pela porta de veredito/status e pela porta de impressão e insumos. C6, o leitor de `status_dia` e o outbox consomem esses campos. `app/ponto/services/cartorio.py:88–106,373–447,939–956,2078–2115`, `app/chamados/reconciliador.py:1012–1019`, `app/chamados/services/disputa_emissao.py:939–956`, `app/ponto/services/cluster_espurio.py:153–171`, `app/ponto/portas/celula.py:1114–1138,1225–1238`, `app/chamados/juizes.py:1554–1570`, `app/ponto/status_dia.py:201`
- **E4C-F1-B2b.** A composição retirada e sua prova intercelular ficam neste destino. A prova em banco precisa cobrir lote e avulso, com pergunta de setembro selecionável pelo E2 e toque administrativo no C20. O desvio da porta no próprio consumidor está no bloqueio 4. `app/ponto/services/cartorio.py:1019–1049`, `app/chamados/reconciliador.py:747–808`, `app/chamados/services/fio.py:1603–1623,1697–1712`
- **Emissão e adesão.** `pos_20` voltou a escrever `contexto_json` com dia, entrada e posto, sem nomear o marco. A premissa lê a entrada e o lastro lê `marcos_faltantes`. O agregador grava `DisputaSupervisao.contexto`, `qtd`, `ultima_em` e, no nascimento do chamado, `prazo_sla`. O agregador relê `qtd`, a fábrica lê o contexto e o motor lê o prazo. Leitor específico de `ultima_em` [nao verificado]. A consulta de primeira batida voltou a ficar em linha no cartório e também existe em `adesao.primeira_batida`, com o mesmo filtro de apuração. `app/ponto/management/commands/processar_alertas_turno.py:314–352`, `app/chamados/reconciliador.py:140–159`, `app/ponto/services/lastro.py:62–79`, `app/chamados/services/disputa_emissao.py:354–381,552–606`, `app/chamados/catalogo/motor.py:49–69`, `app/ponto/services/cartorio.py:1231–1236`, `app/ponto/services/adesao.py:31–45`, `app/ponto/turnos.py:2941–2968`
- **Progresso e estoque do outbox.** O prazo é checado depois de todos os grupos da fatia, e a trava do dono pode esperar antes da checagem. A nova definição de morto exclui evento já baixado, inclusive no leitor do vigia de hora. Efeito sobre duração e estoque de produção [nao verificado]. `app/chamados/models.py:2986–2994`, `app/chamados/reconciliador.py:1404–1419,1506–1549`, `app/ponto/services/vigia_de_hora.py:100–109`

## 02/12 18:12 · sessao f6ed0d3e63d7 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

BLOQUEIA 4

### Os oito achados do ver_c11

1. **Selo — parcial.** Os casos nomeados agora exigem controle verde e conferem a linha da falha. O T1 passou a exigir stdout vazio, o que pega o bloqueio antecipado com JSON. Ainda aceita o caminho de falha aberta, que também sai com `rc=0` e stdout vazio e deixa o motivo na trilha. Nos casos sem nome, `QUEDA` funciona para exceção não tratada depois da instalação do gancho, tanto por script quanto por import. Uma falha antes de instalar o gancho, um `AssertionError` ou uma falha fora do processo instrumentado ainda pode contar como morte pela resposta. Há também uma morte por efeito alheio confirmada em R2. `bin/tests/test_rc_sem_colher.sh:1551–1564,1641–1711,1852` · `bin/hook_stop_fila1.py:144–154,1728–1733,1842–1843`
2. **Executor — curado no código.** O juiz reconfere os bytes sob a trava e usa `/bin/sh -c` com script fixo e argumentos posicionais. O processo sai em sessão própria, com descritores desligados e sem espera. D16 cobre a chamada de `Popen`. O selo só verifica que `fechado` não vazou no stdout do juiz. Como o `Popen` também usa `DEVNULL`, isso passaria mesmo se a saída deixasse de chegar a `wrapper.out`. `bin/rc_sem_colher.py:173–177,807–830` · `bin/tests/test_rc_sem_colher.sh:1221–1227,1370–1374,1418–1427`
3. **Papel e `.rc` — parcial.** A equivalência entre `construtor` e `--construtor` está na gramática e coincide com as duas recusas do wrapper real. O teste integrado usa um substituto. Na foto, o filtro exclui apenas `r.md.rc` da pasta indicada pelo `PROXIMO.md` atual. Reproduzi em memória que um `suite.rc` mais novo na mesma pasta vence `r.rc`, e que `r.md.rc` volta a concorrer quando o plano aponta para outra pasta. R20 cobre apenas o nome excluído e R20-fora sela a dependência da declaração atual. `bin/rc_sem_colher.py:254–280,619–641` · `bin/codex_pergunta.sh:534–535,723–735` · `bin/tests/test_rc_sem_colher.sh:1095–1107,1220–1244`
4. **Reserva — parcial.** `-<hash>` perdeu o efeito de baixa, e o executor só apenda sob trava, após conferir a cobertura. A leitura ainda substitui a volta anterior quando a mesma chave reaparece. Em memória, acrescentar `h1 v2` depois de `h1 v1` retirou a cobertura de `v1` para outra chave. O escritor atual recusa repetir a chave, e a presença dessa sequência na trilha viva é [nao verificado]. D17 cobre `-<hash>` e deixa a colisão de registros fora do caso. `bin/rc_sem_colher.py:773–793,807–824` · `bin/tests/test_rc_sem_colher.sh:1089–1094`
5. **Relógio do item 6 — curado no código.** Sem `.rc` nem volta, `v.outro` dá o início, zero dá `desde=?`, e o corte comum lista depois de 900 s. A foto exclui o `PROXIMO.md` do cálculo de `outro`. R17/R18 cobrem plano recente, escrita recente, escrita velha sem plano e zero. `bin/rc_sem_colher.py:153,267–296,555–579` · `bin/tests/test_rc_sem_colher.sh:1109–1123`
6. **Derivações paralelas — parcial.** O escritor de `OBRA PARADA` chama `H._abaixo_da_janela`, que usa `_topo`. OCIOSA, PARADA e relance usam `_ocupada`; o ramo de censo saiu de `_parei_nomeia`. A extração para módulo comum pedida no ver_c11 segue pendente: a prova generalizada ainda mora em `_prova_censo`, dentro do hook. O laço do disco fica na fila desta volta: já existia, escreve outro tipo de linha e o P9 cobre a convivência dos dois escritores. `bin/hook_stop_fila1.py:517–566,826–870` · `bin/rc_sem_colher.py:419–426,494–524,572–577,756–767,872–873` · `bin/disco_estado.py:413–453` · `bin/tests/test_rc_sem_colher.sh:987–1015`
7. **`passo` — curado no código.** A ação declarada sai como `proximo=` no RELATO. A coluna do BACKLOG sai como `estado=` no stdout. O caminho posicional de `OBRA PARADA` ainda pode indicar um `.rc`, uma pasta de volta ou `-`, conforme a origem de `desde`. `bin/rc_sem_colher.py:555–579,720–729,1001–1004`
8. **Decode — curado no código.** A chamada real do checador usa `errors='replace'`. H1 exige `rc=1` com o diagnóstico preservado. O `except Exception` desse trecho já existia, e os caminhos novos do juiz fecham as travas com `finally`. `bin/hook_stop_fila1.py:1693–1706` · `bin/rc_sem_colher.py:699–713,807–830` · `bin/tests/test_rc_sem_colher.sh:1052–1065,1926`

### Mutantes

- **Morte pelo motivo errado confirmada.** `parada-do-rc-R2` troca o horário de OB-B de `11:44` para `11:30`. A troca também usa `rc_m=0` na volta recente de OB-A, que passa a listar. Reproduzi as duas linhas em memória. O selo aceita a morte na asserção de contagem, antes da asserção que confere o horário de OB-B. `bin/rc_sem_colher.py:555–579` · `bin/tests/test_rc_sem_colher.sh:945–946,1136–1139,1209–1211,1852`
- **Mutantes reescritos.** `forma-outro-papel-D10-papel` passou a morder a mensagem específica. Retirada a guarda de papel do passo, a nova guarda de `--construtor` ainda recusa a mesma fixture. `parada-sem-escrita-recente` ficou mais amplo e remove o prazo comum de todos os ramos. Já `proxima-piso-fracao` trocou o `float` por arredondamento inteiro e passou a testar a resposta; `raias-ponteiro-so-head` agora neutraliza só o veredito da árvore. `bin/rc_sem_colher.py:636–641` · `bin/tests/test_rc_sem_colher.sh:159–163,478,641–645,1233–1244,1435–1441,1745–1747,1826,1940,1951`
- **Os três `QUEDA` têm causa legítima.** `dois-walks-ilegivel` provoca `PermissionError` na segunda passagem. `le-tarde-removido` tenta reabrir o `.rc` que a fixture já removeu. `abre-vencido` tenta abrir o arquivo vencido com modo `000`, desde que o executor esteja sujeito a essas permissões. O selo confere a presença da marca, sem exigir classe ou origem da exceção. `bin/tests/test_rc_sem_colher.sh:233–236,263–276,293–295,312–314,343–345,1685–1704,1739,1748,1838`

### Obra inteira

- **Juiz e relógio.** Timer e `ESPERA_UNICA` chamam o mesmo juiz em modo despacho. A espera também tem um detector bruto de eventos por `*.rc` e ctime, que pode acordar pelo sidecar filtrado pelo juiz. As listas usam um `agora` e uma varredura de `logs/`, antes dos lançamentos. A marca usa a hora logo após `Popen`, antes da trava do RELATO. As sondagens de processo e lease são refeitas entre relance, OCIOSA e PARADA e podem observar ocupações diferentes na mesma chamada. `bin/systemd/rc-sem-colher.timer:3–7` · `bin/systemd/rc-sem-colher.service:4–9` · `bin/disjuntor.py:2145–2151` · `bin/rc_sem_colher.py:517–524,872–873,951–980`
- **Escritores do RELATO.** O juiz é o escritor das linhas `OBRA PARADA`; disco e censo escrevem suas próprias linhas pelo mesmo gravador. A marca `colhido` tem outro caminho físico de escrita: o juiz relê a chave e apenda diretamente sob flock do mesmo diretório. A sessão também pode marcar, conforme o aviso do juiz; o ponto de escrita da sessão é [nao verificado]. `bin/rc_sem_colher.py:680–713,720–767,983–989` · `bin/disco_estado.py:413–453` · `bin/disjuntor.py:322–338` · `app/core/esteira_vigia.py:846–862,915–927`

### Quem escreve e quem lê

| Campo ou artefato | Escritor | Leitor |
|---|---|---|
| `PROXIMO.md` e `lanca.sh` | A sessão publica o plano após preparar o lançador, pelo contrato do módulo. Publicador automatizado [nao verificado]. `bin/rc_sem_colher.py:75–100` | `_le_proximo` lê `quem`, `passo`, `lanca`, `rc`, e deriva hash e mtime. `quem` e `passo` alimentam planejamento e topo. `lanca` define a pasta e o arquivo a validar. `rc` é o caminho declarado do retorno anterior. `executa` reconfere a foto e os bytes. `bin/rc_sem_colher.py:220–237,254–259,293–296,654–677,723–729,807–817,840–871` |
| `CODEX_OBRA`, `CODEX_PAPEL`, `--construtor`, `--anexo`, SHA, `q.md`, `r.md` | A sessão declara a chamada. O executor escreve o ambiente e passa os argumentos ao wrapper. O wrapper publica `r.md` e `r.md.id`. `bin/rc_sem_colher.py:75–90,619–651,825–827` · `bin/codex_pergunta.sh:997–1001,1075–1081` | O wrapper lê ambiente e argumentos. O hook lê obra e papel do processo para provar ocupação. O juiz usa o nome de `r.md.id` como marcador; a triagem lê seus campos. `bin/codex_pergunta.sh:99–113,127–131` · `bin/hook_stop_fila1.py:839–867` · `bin/rc_sem_colher.py:240–241,282–292` · `bin/disjuntor.py:861–868,879–889` |
| `wrapper.out`, `r.rc`, `r.md.rc`, demais `.rc` e mtimes | O script fixo grava `wrapper.out` e `r.rc`. O wrapper publica `r.md.rc` com `chamada`, `rc` e `fim`. Autoria dos demais `.rc` e marcadores concretos [nao verificado]. `bin/rc_sem_colher.py:173–177` · `bin/codex_pergunta.sh:723–735` | `_obras_vivas` deriva `rc_p`, `rc_m`, `rc_txt`, `outro`, `outro_colher` e `volta`. O juiz usa esses valores nas listas e no plano. A espera lê nome e ctime; leitor operacional de `wrapper.out` [nao verificado]. `bin/rc_sem_colher.py:205–208,240–312,331–346,494–509,555–579,843–871` · `bin/disjuntor.py:2149–2151` |
| `.despacho`, pausa e lease | `executa` apenda hash e volta. `pausar.sh` publica e retira o marcador. O wrapper publica `obra` no JSON da vaga. `bin/rc_sem_colher.py:818–824` · `bin/pausar.sh:39–52,55–72` · `bin/codex_pergunta.sh:408–412,659–662` | Planejador e executor leem a reserva e a presença da pausa. `_lease_viva` lê `obra` e sonda o flock da vaga sob `meta.lock`. `bin/rc_sem_colher.py:429–458,773–820,872–877` |
| BACKLOG, RAIAS e estado | `OBRAS` e `ORDEM-VIVA-TOPO` são mantidos à mão, e o contrato manda recarimbar RAIAS no commit que move o ponteiro. `bin/gerar_backlog.py:101–127` · `bin/rc_sem_colher.py:36–39,885–889` | O juiz lê nomes, IDs, carimbo, ponteiro e `cel[3]`, consultando o hook para ponteiro válido e item fechado. `bin/rc_sem_colher.py:361–408,494–509,532–579,890–915` · `bin/hook_stop_fila1.py:157–165,247–270` |
| Marcas e painel do RELATO | O juiz apenda `colhido` e publica `OBRA PARADA` com obra, caminho, `desde`, `proximo` e `quem`. O disjuntor publica o censo; o wrapper emite `ESPERANDO` no stderr. Quem publica `ESPERANDO` no RELATO e quem grava `superado` [nao verificado]. `bin/rc_sem_colher.py:680–696,720–767` · `bin/disjuntor.py:322–338` · `bin/codex_pergunta.sh:920–923` | O juiz lê marcas e suas próprias linhas. Stop e B3 leem a janela. A prova de espera lê produtor, PID e arquivo; o Stop grava a memória de mtime, e o juiz a consulta sem gravar. `bin/rc_sem_colher.py:189–202,411–426,461–475,747–767` · `bin/hook_stop_fila1.py:517–539,773–818,889–953` · `bin/disjuntor.py:770–798` |
| Stdout, resumo e código de saída | `main` publica as listas, avisos, `idade`, `estado`, `desde`, `colhido` e as contagens. `bin/rc_sem_colher.py:993–1012` | A espera e a unit consomem o código de saída; os selos leem stdout. O consumo pelo `vercodex` vivo é [nao verificado]. `bin/disjuntor.py:2149–2151` · `bin/systemd/rc-sem-colher.service:5–9` · `bin/tests/test_rc_sem_colher.sh:636–645,1199–1211` |

### FILA

- Fazer o disco usar o mesmo cálculo de posição. O hook atual remonta prefixos sucessivos, com custo quadrático no pior caso; o disco percorre as linhas uma vez. O P9 cobre o ponto fixo com uma janela de fixture. `bin/hook_stop_fila1.py:557–566` · `bin/disco_estado.py:428–453` · `bin/tests/test_rc_sem_colher.sh:987–1015`
- Atualizar a mensagem final do selo, que ainda diz que censo na segunda linha ou crase com espaço lista mesmo com wrapper vivo. Hoje as duas fixtures esperam silêncio. `bin/tests/test_rc_sem_colher.sh:649–657,1981–1986`
- Caracterizar a falha de leitura de `PROXIMO.md`: `open` pode propagar erro e interromper a foto antes das listas. `bin/rc_sem_colher.py:220–237,249–256,951–960`
- Selo integral, mortes efetivas de toda a frota, ativação do timer, execução do wrapper e do `vercodex` vivos e conteúdo das trilhas de produção [nao verificado]. A revisão foi por leitura, com validação de sintaxe e sondas em memória. O selo integral cria e remove fixtures, por isso sua execução ficou fora desta volta. `bin/tests/test_rc_sem_colher.sh:60–78,1650–1663`

## 02/12 18:11 · sessao 5c24e6f7263e · - · - · origem=Ronald (tmux)

A ordem de HE está consistente nos caminhos examinados. A decisão humana, a ponta pequena, a revogação e a autorização em lote travam o colaborador antes da consulta travante de `DecisaoHE`. O lote de recusa delega à porta humana. O consumidor toma a mesma trava antes das etapas e chega à ponta por essa porta. O `INSERT` e o `UPDATE` estão em `_gravar`, e a revogação está em `_marcar_revogada`. Outra escrita direta [nao verificado]. `app/chamados/models.py:2939–2945,2986–2994`, `app/ponto/portas/he.py:65–86,151–156,203–217,269–276,360–362,398–400,430–442,500–504,529–539,608–631`, `app/chamados/reconciliador.py:1522–1526,1584–1588`, `app/ponto/services/ponta_pequena.py:94–106`

O selo de ordem passou em memória. Retirar a trava quebrou as quatro portas do selo, e inverter a ordem quebrou a porta humana. O teste concorrente exige PostgreSQL, parte de chave ausente, observa a primeira consulta travante, confirma a gravação da ponta, aguarda o humano e verifica a única linha vigente. Execução PostgreSQL [nao verificado]. `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:15–29,88–96`, `app/ponto/tests/test_atomicidade_porta_he.py:97–150`

Os três testes de turno passaram em memória. Retirar religação ou E2 do outbox quebra o caso sem FK. Retirar E2 do outbox deixa verde a fixture 42148 com FK, pois o E2 síncrono do cartório já carimba. A fábrica inalcançável cai pelo efeito observado, e retirar o corte da fila consome o evento futuro. Retirar o repasse de `agora` na religação direta deixa esse teste verde porque o relógio fica congelado. O selo independente de reaponte usa relógio corrente diferente e também passou. `app/ponto/tests/test_os6_turno_aberto_saida.py:68–71,261–263,381–431`, `app/chamados/reconciliador.py:1507,1561–1563,1582–1583`, `app/ponto/services/cartorio.py:1019–1034`, `app/chamados/rejuncao.py:152`, `app/chamados/veredito_lavrado.py:272–274`, `app/chamados/tests/test_os6_relogio_memoria.py:47–110`

O retry do E2 pode perder um fecho que falhou. Quando o carimbo da única pergunta grava e C7 levanta uma exceção que deixa a transação utilizável, o carimbo confirma e o evento fica pendente. Na volta, a pergunta já carimbada sai do seletor, a disputa deixa de ser candidata ao fecho e o evento pode receber baixa. `app/chamados/reconciliador.py:679–680,699–744,754–756,1522–1542`

S143 também pode escrever uma validação retroativa com texto posterior. A leitura de resposta usa o corte e a escrita solicita `'validar'` incondicionalmente. O carimbo usa a coluna atual para montar `ato_texto`. Uma resposta futura que preserva a validação, como a resposta passiva ou automática, deixa essa validação sobreviver à redução do par atual. `app/chamados/services/disputa_emissao.py:2104–2125`, `app/chamados/models.py:3502–3529,4595–4606,4647–4656`

## 02/12 18:11 · sessao 99b64faab31c · - · - · origem=Ronald (tmux)

- A face SQL da **validação vigente** coincide por inspeção com o degrau 0 do C6 em perguntas persistidas. Ambas cortam antes de reduzir, preservam `desde`, desempate por PK e a prioridade do passivo no empate. Validação às 10h e devolução às 12h é válida no corte das 11h. `app/chamados/models.py:3751–3788,4573–4583,4622–4656,4723–4732`, `app/chamados/juizes.py:1502–1507`.
- O universo E2 é menor. `validada_em=10h` residual, validação às 10h, devolução às 11h, corte às 12h, célula `concorde` sem pendência e materialização nula. A sequência dá não validada, ancoradas retém a pergunta e o C6 pode encerrá-la pela célula. O E2 exclui pela coluna crua. O teste afirma deliberadamente essa diferença, e o escritor consulta C6 depois da seleção. A `q_vivas` geral também tem contrato de continência, com SQL mais largo. `app/chamados/reconciliador.py:747–808`, `app/chamados/models.py:3818–3865`, `app/chamados/juizes.py:1554–1570`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:179–227`.
- O histórico chega à comparação com a luz, mas `_slot_esperado` ainda usa a composta corrente. Sonda em memória com resposta anterior `19:00` e posterior `20:00` produziu `19:00` na composta histórica e `VETO_TEMPORAL` no slot para o mesmo corte. Esse veto também afeta a checagem de lastro do S128 e a lavra síncrona de S2. `app/chamados/juizes.py:360–382,805–807,1502–1536`, `app/chamados/services/disputa_emissao.py:2117–2125`, `app/chamados/veredito_lavrado.py:254–274`. Efeito ponta a ponta em banco [nao verificado].
- O retry de E2 pode perder o fechamento. Após carimbo bem-sucedido e exceção recuperável no C7, a disputa está apenas em `_disputas` e o atomic confirma o carimbo, deixando o evento pendente. Na próxima passada, a única pergunta já materializada fica fora do seletor, dispensando o C7. Uma exceção Python do juiz no próprio iterador é apenas logada e permite baixa. `app/chamados/reconciliador.py:679–688,699–744,754–756,797–808,1522–1546`.
- O corte chega ao C6 e ao resolver explícito. O gate da conversa do pai e a retenção de irmãs leem o mesmo predicado corrente sem receber o corte. C7 refaz inline o filtro de `materializada_em` da projeção temporal. `app/chamados/models.py:712–747,2040–2046`, `app/ponto/supra_juiz.py:561–577`, `app/chamados/juizes.py:1487–1499,2189–2228`, `app/chamados/services/disputa_emissao.py:2139–2149`.
- Os dois testes em memória de luz/par histórico e reaponte passaram com `python3 -B -m unittest chamados.tests.test_os6_relogio_memoria -v`. Testes ORM/PostgreSQL [nao verificado]. `app/chamados/tests/test_os6_relogio_memoria.py:46–110`.

## 02/12 18:10 · sessao 6ef34665f8c7 · E4C-F5-82-FALTA · construtor · origem=Code

Reancorei os dois mutantes em `chamados/tests/e3_mutantes.py`, o único arquivo alterado. Na c9, o `sorted(..., key=lambda p: p.pk)` saiu do cabeçalho do laço e a ordenação passou a ocorrer depois do agrupamento por chamado. A entrada do laço continua vindo da consulta julgada pelo C6. [e3_mutantes.py:44](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/e3_mutantes.py:44) · [views.py:1030](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/views.py:1030) · [views.py:1041](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/views.py:1041) · [pergunta_no_app.py:66](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/pergunta_no_app.py:66)

A nova âncora de ambos tem **1 ocorrência** e é `for p in consulta['pendentes'] + consulta['historico']:`. [views.py:1030](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/views.py:1030) · [test_e3_mutantes_alvo.py:21](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_mutantes_alvo.py:21)

- `chamados_v2_sem_C6` substitui o cabeçalho inteiro pelo laço que lê diretamente as perguntas das disputas abertas do colaborador, retirando a seleção do C6 da entrada do cartão. [e3_mutantes.py:44](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/e3_mutantes.py:44)
- `chamados_v2_perde_respondida` retira `+ consulta['historico']`, deixando `for p in consulta['pendentes']:` e omitindo a respondida viva. [e3_mutantes.py:48](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/e3_mutantes.py:48) · [test_e3_v4_orm.py:63](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_v4_orm.py:63)

O selo sem banco reproduziu os dois alvos com contagem zero antes da alteração. Depois, os 12 testes do módulo passaram. Ambos os registros conservam o seletor V4. Em memória, com dados sintéticos, a asserção de IDs do P2 passou com o laço da c9 e falhou com cada mutante pelo motivo esperado: entrou a pergunta morta sem C6 e sumiu a respondida sem o histórico. Execução ORM do P2 e recorte completo da suite [nao verificado]. [test_e3_volta7_sem_banco.py:96](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_volta7_sem_banco.py:96) · [e3_mutantes.py:44](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/e3_mutantes.py:44) · [test_e3_v4_orm.py:66](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_v4_orm.py:66) [nao verificado]

## 30/11 15:37 -- HISTORICO (mais de 24 h) · sessao 99a55fa07714 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Apliquei o corte da OS6 reduzida na cópia. **42148 ficou verde em memória com o cartório de `6d43fe48f`.** O consumidor religou a pergunta sem FK, executou a fábrica antes da baixa e não repetiu o efeito na segunda passada. As provas de concorrência em PostgreSQL e de paridade ORM estão na árvore. A execução delas fica **[nao verificado]** porque o brief veda acesso a banco. `ponto/tests/test_os6_turno_aberto_saida.py:54` `ponto/tests/test_os6_turno_aberto_saida.py:57` `ponto/tests/test_atomicidade_porta_he.py:97` `chamados/tests/test_e4c_f2_leitura_do_ato.py:179`

### Ficou

| Bloco | Arquivos e comportamento |
|---|---|
| A · Consumidor e religação | `chamados/reconciliador.py:1479` seleciona os eventos da rodada, trava o colaborador pela ordem comum e dá baixa depois das etapas. `chamados/rejuncao.py:119` liga a pergunta à célula do fato. |
| B · Costura e fecho | `chamados/services/fio.py:983` grava FK, lavra S2 e trilha pela mesma porta. O corte segue explicitamente pelos portões, pelo fecho e pelo S143 síncrono. `chamados/models.py:355` `chamados/models.py:668` `chamados/services/fecho_runtime.py:146` `chamados/signals.py:118` `chamados/services/disputa_emissao.py:1992` `chamados/veredito_lavrado.py:254` `ponto/services/lastro.py:364` |
| C · HE | `ponto/portas/he.py:151` usa `trava_na_ordem` antes da primeira consulta travante a `DecisaoHE` nas portas humana, ponta, revogação com escrita e autorização em lote. O consumidor toma a mesma trava antes das etapas. `ponto/portas/he.py:203` `ponto/portas/he.py:360` `ponto/portas/he.py:502` `ponto/portas/he.py:618` `chamados/reconciliador.py:1523` |
| D · C6 e SQL | No corte, C6 usa instante e texto da mesma leitura histórica, inclusive na comparação com a luz. A face SQL recorta os atos antes de aplicar as compensações, preservando `desde` e a ordem por instante e PK. E2 conserva também seu filtro pela coluna crua. `chamados/juizes.py:1431` `chamados/models.py:3751` `chamados/models.py:3768` `chamados/models.py:4723` `chamados/reconciliador.py:747` |

### Teste × mutante [nao verificado]

Os mutantes executados foram aplicados em memória. Cada retirada abaixo marcou **FAIL por asserção**, com zero erros de execução. Os três casos de banco têm o mutante descrito e execução **[nao verificado]**. [nao verificado]

| Teste | Mutante e resultado | [nao verificado]
|---|---|
| `test_os6_turno_aberto_saida.py::test_RED_depois_da_c20_saida_supera_o_turno_com_marco_nomeado` | Trocar a chamada a `p.carimbar` por `_gravou = False`. Falhou pela ausência de `celula_absolveu`. `ponto/tests/test_os6_turno_aberto_saida.py:54` `chamados/reconciliador.py:702` |
| `test_os6_turno_aberto_saida.py::test_RED_outbox_religa_a_pergunta_e_executa_a_fabrica_antes_da_baixa` | Suprimir a religação bloqueou o fecho. Suprimir a fábrica deixou vazia a lista de execuções. Trancar o dono em um `atomic` e executar as etapas em outro falhou pela identidade da transação. `ponto/tests/test_os6_turno_aberto_saida.py:57` `chamados/reconciliador.py:1523` `chamados/reconciliador.py:1553` |
| `test_os6_turno_aberto_saida.py::test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | Remover `criado_em__lte=agora`. A rodada contou dois eventos onde deveria contar um. `ponto/tests/test_os6_turno_aberto_saida.py:60` `chamados/reconciliador.py:1505` |
| `test_os6_ordem_trava_he_memoria.py::test_portas_de_escrita_travam_colaborador_antes_de_consultar_decisao` | Substituir a chamada a `trava_na_ordem` no helper por `pass`. Os quatro subcasos falharam pela ordem da primeira consulta. `ponto/tests/test_os6_ordem_trava_he_memoria.py:16` `ponto/portas/he.py:151` |
| `test_atomicidade_porta_he.py::test_RED_primeira_decisao_humana_concorre_com_ponta_pequena` | Retirar a trava da porta humana antes de seu `SELECT FOR UPDATE`. A asserção exige que o primeiro `FOR UPDATE` humano seja no colaborador, com a ponta segurando o dono. O teste exige o término das duas transações e uma só linha vigente. **[nao verificado]** `ponto/tests/test_atomicidade_porta_he.py:97` |
| `test_os6_relogio_memoria.py::test_RED_c6_compara_a_luz_com_o_texto_do_mesmo_ato` | Relê `p.resposta_colab` na composta ou, em mutante separado, na comparação com a luz. O primeiro trocou `19:00` por `20:00` no par histórico. O segundo manteve viva a pergunta que a luz já respondia. `chamados/tests/test_os6_relogio_memoria.py:47` `chamados/models.py:4723` `chamados/juizes.py:1536` |
| `test_os6_relogio_memoria.py::test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte` | Retirar `**corte` da chamada a `_colisao_ao_datar`. A validação posterior fez a porta recusar o reaponte. `chamados/tests/test_os6_relogio_memoria.py:69` `chamados/services/fio.py:1004` |
| `test_e4c_f2_leitura_do_ato.py::test_RED_face_sql_recorta_antes_de_reduzir_e_preserva_desde_e_empate` | Usar a sequência inteira nas subconsultas históricas. A devolução posterior passa a apagar a validação que o teste espera no corte. O teste também compara passivo, empate, `desde` e complemento PK a PK. **[nao verificado]** `chamados/tests/test_e4c_f2_leitura_do_ato.py:179` `chamados/models.py:3768` |
| `test_e4c_f2_leitura_do_ato.py::test_RED_e2_e_ancoradas_selecionam_a_validacao_no_corte` | Retirar o corte da face usada pelos seletores ou retirar só o filtro de coluna crua do E2. Os conjuntos esperados distinguem validação posterior, devolução posterior e projeção residual. **[nao verificado]** `chamados/tests/test_e4c_f2_leitura_do_ato.py:211` `chamados/reconciliador.py:747` `chamados/models.py:355` |

**Recorte executado.** Com `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest`, passaram **23 testes** no recorte de turno, HE em memória, C6, costura, calendário e fábrica. Passaram **71 testes** no recorte de escritor único, fecho e S143 em memória. O teste de turno usa dublês de ORM e do seletor E2. Os controles ORM de furo e a suíte completa ficam **[nao verificado]**. Uma tentativa mais ampla encontrou dependências locais ausentes em `django.utils` e `freezegun`. `ponto/tests/test_os6_turno_aberto_saida.py:204` `chamados/tests/test_raiz_disputa_costura.py:48` `chamados/tests/test_e3_degrau_dono_e_porta.py:809` `chamados/tests/test_e4b_c12_selo.py:21` `chamados/tests/test_e4b_c12_memoria.py:32` `chamados/tests/test_e4b_classe_e_memoria.py:215` `chamados/tests/test_c20_juiz3_outbox.py:270` `chamados/tests/test_e4_c20.py:52` `chamados/tests/test_e4c_f5_4c1_instante_unico.py:25`

### Saiu

Os arquivos abaixo saíram integralmente do delta contra `6d43fe48f`. Os números apontam para os hunks na cópia recebida, `3439a3266`. Nos arquivos mistos do delta final, ficaram os testes e os selos ligados ao consumidor e ao fecho. Os casos gerais de relógio de `test_os6_relogio_memoria.py` deram lugar às duas provas de D. `chamados/tests/test_os6_relogio_memoria.py:47` `chamados/tests/test_os6_relogio_memoria.py:69`

```text
app/chamados/management/commands
  consumir_eventos_celula.py:35
app/chamados/services
  fabrica_da_celula.py:160  materializacao.py:2333  relavra_via.py:187
app/chamados/tests
  test_contract_leitores_vitalidade.py:14  test_e1_fila.py:558
  test_e1_v15e_contrato_de_saida.py:202  test_e1_v15g_portas.py:198  test_e1_v9.py:396
  test_e3_pos_suite_sem_banco.py:141  test_e4a_relogio_injetado.py:8
  test_e4b_c4_tranca_memoria.py:133  test_e4b_c4v11_memoria.py:56
  test_e4b_c4v14_memoria.py:27  test_e4b_c6_orm.py:309
  test_e4c_b2b_f0_espinha.py:6  test_e4c_f5_4c1_instante_unico.py:129
  test_fabrica_por_evento.py:67  test_fechar3_retorno_do_gate.py:21
  test_jv3_reconciliar_vira_vigia.py:152  test_o261_julgamento_desfaz_carimbo.py:69
  test_o261e_f1_codex_v5.py:170  test_o261e_f1_porta_encerramento.py:309
  test_o261e_f2_fila.py:216  test_orfas_pelo_evento.py:370
  test_os6_consumidor_horizonte_memoria.py:1
app/core
  relogio_ato.py:1  tests/test_medida_turno_do_par.py:274
app/docs
  TICKETS.md:357
app/escala
  regua_defesa.py:688  tests/test_cobertura_parcial_periodo.py:225
  tests/test_d3_guarda_da_linha_celula.py:161
app/folha/tests
  _celulas.py:24
app/ponto/management/commands
  celula_veredito_velho.py:86  detectar_cluster_espurio.py:70
  processar_alertas_turno.py:316  processar_cartorio.py:37
app/ponto/services
  adesao.py:24  cartorio.py:131  cluster_espurio.py:153
app/ponto
  supra_juiz.py:561
app/ponto/tests
  test_adesao_cartorio_memoria.py:1  test_cadastro_futuro_c5e.py:379
  test_cobparc7_cluster_le_a_lista.py:17  test_cobparc7_instante_do_ato.py:64
  test_csf_turno_sem_marcos.py:1  test_dst_l2_jz1_c3_lote_portao.py:174
  test_e3_nb_impressao_memoria.py:11  test_justificativa_encerra_origem.py:243
  test_lastro_rele_o_chamado.py:53  test_o169_cluster_encerrado_sem_lastro.py:124
  test_o169_cluster_nao_fecha_por_idade.py:59  test_o169_legado_encerrado_por_idade.py:63
  test_out_do_lote.py:290  test_saida_pendente_marco_previsto.py:1
  test_varredura_cluster_evento.py:82
app/relatorios/tests
  test_ranking_furos_view.py:22
```

**36403, texto literal retirado.** `3439a3266:app/ponto/tests/test_os6_turno_aberto_saida.py:35`

```python
    def test_RED_antes_da_c20_saida_supera_o_turno_sem_marco_nomeado(self):
        self._conferir(dt.date(2026, 11, 3), marco_no_contexto=False)
```

### FILA

- **TURNO-ABERTO-CLASSE** recebe o 36403 com o cartório. A execução dessa fatia fica **[nao verificado]**. `3439a3266:app/ponto/tests/test_os6_turno_aberto_saida.py:35`
- **E4C, modelo F8** recebe relógio geral, foto e recaptura, testemunhas de lavra e efeitos pós-commit. `3439a3266:app/core/relogio_ato.py:10` `3439a3266:app/chamados/reconciliador.py:1493`
- **E4C-F1-B2b** recebe a guarda intercelular do CSF e o RED m2b #4. Registro nesse destino **[nao verificado]**. `3439a3266:app/ponto/services/cartorio.py:1562` `3439a3266:app/ponto/tests/test_csf_turno_sem_marcos.py:232`

### `git diff --stat 6d43fe48f`

```text
 app/chamados/juizes.py                             |  10 +-
 app/chamados/models.py                             | 123 +++---
 app/chamados/reconciliador.py                      | 167 ++++----
 app/chamados/rejuncao.py                           |   2 +-
 app/chamados/services/disputa_emissao.py           |  46 +--
 app/chamados/services/fecho_runtime.py             |   5 +-
 app/chamados/services/fio.py                       |  25 +-
 app/chamados/signals.py                            |   8 +-
 app/chamados/tests/e4b_c12_ast.py                  |  16 +-
 app/chamados/tests/e4b_c12_sitios.json             |   6 +-
 app/chamados/tests/e4c_f5_volta3_mutantes.py       |   4 +-
 app/chamados/tests/e4c_f5_voltaD_mutantes.py       |   2 +-
 app/chamados/tests/test_contract_dedup_status.py   |   2 +-
 app/chamados/tests/test_e3_degrau_dono_e_porta.py  |   6 +-
 app/chamados/tests/test_e4_c20.py                  |  12 -
 app/chamados/tests/test_e4b_classe_e_memoria.py    |  14 +-
 app/chamados/tests/test_e4c_f2_leitura_do_ato.py   |  50 +++
 .../tests/test_e4c_f5_guarda_reconciliador.py      |   4 +-
 .../tests/test_o261e_f1_selo_encerramento.py       |   2 +-
 app/chamados/tests/test_os6_relogio_memoria.py     | 110 ++++++
 app/chamados/veredito_lavrado.py                   |   7 +-
 app/ponto/portas/he.py                             |  12 +
 app/ponto/services/lastro.py                       |   7 +-
 app/ponto/tests/test_atomicidade_porta_he.py       |  55 +++
 app/ponto/tests/test_o_outbox_celula.py            |  19 -
 app/ponto/tests/test_os6_ordem_trava_he_memoria.py |  96 +++++
 app/ponto/tests/test_os6_turno_aberto_saida.py     | 434 +++++++++++++++++++++
 27 files changed, 1015 insertions(+), 229 deletions(-)
```

## 30/11 15:23 -- HISTORICO (mais de 24 h) · sessao 40a564376e11 · PISTA3-NA-ESTEIRA · verificador · origem=Code

**BLOQUEIA 2 — PISTA3-NA-ESTEIRA, c14**

1. **O marcador `imagem=` ainda diverge da gramática do recibo e pode levar um pouso certificável a rc 71.** No pouso verde, `^imagem=` é aplicado ao bloco bruto. No caminho legado, a normalização troca o branco inicial por um espaço e só o remove antes de `id=`. Assim, `TAB imagem=` também fica invisível ali. Reproduzi com um stdout contendo uma linha vazia antes do cabeçalho único, `rc=0` e uma linha `imagem=` indentada com TAB, com `oom=0` separado por espaço. A primeira leitura, com SSH 0, publica o bloco, mas o marcador força nova tentativa. A segunda traz **o mesmo stdout**, com SSH 255. O `cmp` compara o stdout integral com o bloco já recortado, acusa a linha vazia anterior ao bloco e retorna 71 antes do juiz. O bloco passou pelas verificações de recibo do certificador. Ocorrência desse formato no lançador real [nao verificado]. `bin/suite.sh:381–383, 544–562, 575–588` · `bin/pista_certifica.sh:59–72`

2. **Fora do pouso, o leitor calcula a faixa e continua lendo a resposta inteira.** Com `id=J sha=S rc=0 rc=1` no bloco pedido e `imagem=... oom=0` só no bloco de outro job, a faixa de `J` contém apenas seu cabeçalho. Mesmo assim, com SSH 0 e log verde, o legado toma o primeiro `rc=0`, empresta a imagem e o OOM do outro bloco e pode devolver 0. O selo `imagem_de_outro` exercita o pouso vermelho, que já lê o bloco isolado. Na estimativa também há contradição sem 71: dois `inicio=` ou `fim=` no mesmo cabeçalho são resolvidos pela última ocorrência que casar com a expressão. `bin/suite.sh:479–487, 543–552, 569–582, 601–607, 637–660` · `bin/tests/test_suite_pouso_na_pista.sh:239–241, 675–682`

**Cabeçalhos e leitores.** O defeito específico da ver11 fecha: confirmei `d` para um segundo cabeçalho do mesmo ID seguido de CR, VT ou FF, enquanto o mutante `$1` conta só o primeiro. Um cabeçalho único gera faixa, e `d` exige duas linhas do ID pedido na mesma resposta. A estimativa usa esse seletor e normaliza só o cabeçalho para ler as datas. O coletor de `sha/rc/oom` usa a mesma expressão Bash `[[:space:]]` do juiz. O juiz conta `id/sha/rc/oom` no bloco inteiro, mas exige espaços literais nas provas de presença. Um `id=` no meio do corpo ou dois `oom=0` iguais passam pela coleta sem 71 e chegam ao juiz, que pode devolver 1 e encaminhar à VM. `bin/suite.sh:363–413, 478–487, 546–573, 625–630` · `bin/pista_certifica.sh:51–72`

**Quem escreve e quem lê `espera.job`.** O contrato atribui o stdout de `espera` ao lançador remoto. O arquivo e a linha desse escritor em produção estão [nao verificado]. Na cópia, `suite.sh` grava o stdout em `espera`, recorta com `sed -n` para `espera.leitura` e publica por `mv`. Leem `espera.job` o `cmp` da guarda de transporte, o teste `-s`, a leitura em `esp` e o certificador. O juiz recebe **os bytes do bloco publicado ou preservado**, pelo próprio arquivo, e faz sua cópia com `cat`. No selo, o SSH dublê escreve com `tee` e o juiz dublê compara os bytes antes de chamar o juiz real. `bin/suite.sh:337–339, 544–568, 620–625` · `bin/pista_certifica.sh:9–16, 22–30` · `bin/tests/test_suite_pouso_na_pista.sh:45–61, 207–225`

**Classes reprovadas e limite.** A decisão do verde continua no certificador. `recibo_rc` registra o status SSH que publicou os bytes e `recibo_efetivo` governa o reaproveitamento. A VM segue pelo rc 1 do juiz ou pelo vermelho remoto comprovado. Na estimativa, falha do seletor pula a amostra e ausência de medida leva à VM. O delta anexo toca `suite.sh` e seu selo, e as correções dos dois achados cabem na coleta, com a interface atual do certificador da lista fechada. `bin/suite.sh:419–422, 479–489, 554–566, 625–630, 647–655` · `bin/pista_certifica.sh:13–17` · `CLAUDE.md:389–392`

**RED.** Pelo fluxo dos casos, cada mutante novo tem uma asserção que distingue o desvio: CR/VT/FF e duplicado legado deixam sair 0, OOM contraditório leva à VM com 7, aceitar bytes novos com SSH 255 deixa certificar com 0, tirar a normalização do legado dá 71 nos dois casos e os mutantes da estimativa dão 7 e 0, respectivamente. `parcial_255` é controle verde contra c13 e RED contra o mutante do `cmp`. Execução integral dos selos e comparação Git entre os hashes [nao verificado]. `bin/tests/test_suite_pouso_na_pista.sh:492–547, 805–827, 967–986`

## 30/11 15:20 -- HISTORICO (mais de 24 h) · sessao 4fd176be9611 · RAZAO-DA-SOBRA · censo · origem=Code

## 1–2. Censo da c14 e resultado nos dois cenários

| Cenário | Dado do laudo |
|---|---|
| **#1 — PK 31 corrigido** | A ata conserva a sobra às `21:15`. A grade viva encaixa o mesmo PK como saída às `21:16`. A razão lavrada e o resultado da apuração de abertos nesse cenário ficam [nao verificado]. `app/ponto/services/espelho.py:609`, `app/ponto/services/espelho.py:725`, `app/ponto/services/espelho.py:729` |
| **#2 — entrada aberta vinculada** | `D` é o dia do único período aberto do ensaio, cuja entrada é o PK 31 vinculado à sobra da ata. Antes de `folha_manda`, o espelho entrega `1` e `[D]`, e o PDF entrega `0` e `[]`. Sem furo adicional, saída órfã, decisão ou turno em curso, as listas finais são `[D]` e `[]`. O valor de eventual fechamento fica [nao verificado]. `app/ponto/services/espelho.py:445`, `app/ponto/services/espelho.py:496`, `app/relatorios/pdf_espelho.py:552`, `app/ponto/services/dia_decidido.py:354` |

### Espelho, cartão e leitores diretos

| Leitor | Fonte e filtro próprio | #1 — PK 31 corrigido | #2 — entrada aberta vinculada |
|---|---|---|---|
| **Espelho HTML — calendário e lista**, servidos pela mesma view | `montar_dias` entrega `realizado_grade`, `batidas` e `orfas_grade`. As sobras vêm de `sobras_da_ata` ou, sem foto, de `sobras_sem_ata` sobre a grade viva. `sobras_por_batida` marca o PK em `b.orfa`. Os dois desenhos pulam `b.orfa` só no ramo sem `realizado_grade` e imprimem todas as sobras. A lista também imprime o rótulo da razão. `app/ponto/views.py:162`, `app/ponto/views.py:211`, `app/ponto/services/espelho.py:729`, `app/ponto/services/espelho.py:799`, `app/ponto/services/espelho.py:893`, `app/templates/ponto/espelho.html:155`, `app/templates/ponto/espelho.html:246`, `app/templates/ponto/espelho.html:264` | Os dois mostram a saída regular `21:16` e `• 21:15`. No calendário, o tipo da regular aparece pela classe visual. Na lista, pela seta de saída. `app/templates/ponto/espelho.html:156`, `app/templates/ponto/espelho.html:160`, `app/templates/ponto/espelho.html:252`, `app/templates/ponto/espelho.html:265` | Os dois mostram a sobra à hora da ata. O ramo sem grade omite a batida regular vinculada. O conteúdo de `realizado_grade` nesse cenário fica [nao verificado]. `app/templates/ponto/espelho.html:153`, `app/templates/ponto/espelho.html:255`, `app/templates/ponto/espelho.html:264` |
| **Espelho HTML — total de abertos e sinais da linha** | `montar_dias` conta `p.turno_aberto` em `periodos + periodos_ft` pela data civil da entrada. Publica `datas_turno_aberto` pelo dia atribuído a essa entrada. Ambos usam os períodos brutos. O topo lê `resumo_mes.turnos_abertos` depois de `folha_manda`. Na linha, o selo `EM ABERTO` lê `realizado_aberto`, vindo da geometria de `realizado_do_dia`. O chip `Aberto` testa `t.par.turno_aberto`, embora `dia.turnos` contenha `PeriodoCalculo`, cujo campo é `turno_aberto`. A cor do calendário lê o status D4. `app/ponto/services/espelho.py:445`, `app/ponto/services/espelho.py:475`, `app/ponto/services/espelho.py:496`, `app/ponto/services/espelho.py:812`, `app/ponto/services/espelho.py:843`, `app/ponto/services/espelho.py:1361`, `app/ponto/motor_calculo_v2.py:208`, `app/ponto/motor_calculo_v2.py:237`, `app/templates/ponto/espelho.html:90`, `app/templates/ponto/espelho.html:152`, `app/templates/ponto/espelho.html:200`, `app/templates/ponto/espelho.html:208` | Contador, selo e cor [nao verificado]. O encaixe no marco só determina a marcação desenhada. `app/ponto/services/espelho.py:725`, `app/templates/ponto/espelho.html:155` | Topo `1 turno(s) em aberto` se o total bruto for conservado. `datas_em_aberto=[D]`, que alimenta a palavra no dict. O selo visível depende de `realizado_aberto`, e o período aberto por si só não aciona o teste `t.par.turno_aberto`. `app/relatorios/cartao_pela_celula.py:352`, `app/ponto/services/espelho.py:1368`, `app/templates/ponto/espelho.html:90`, `app/templates/ponto/espelho.html:200`, `app/templates/ponto/espelho.html:208` |
| **Cartão/PDF — marcações, legenda e cabeçalho** | O coletor recorta os `dias` do espelho. Em **Marcações**, `_build_story` exclui todo `b.orfa` das regulares, desenha `sobras_da_linha` com hora e razão e distingue sobra sem batida correspondente. A legenda depende da presença de `b.orfa`. O cabeçalho exclui anomalias pelo **PK vinculado** e imprime até três das restantes. Vale para mensal, avulso, informacional e lote que usa esses geradores. `app/relatorios/pdf_espelho.py:533`, `app/relatorios/pdf_espelho.py:591`, `app/ponto/services/espelho.py:267`, `app/relatorios/pdf_espelho.py:676`, `app/relatorios/pdf_espelho.py:835`, `app/relatorios/pdf_espelho.py:973`, `app/relatorios/pdf_espelho.py:1004`, `app/relatorios/pdf_espelho.py:1056`, `app/relatorios/services.py:237`, `app/relatorios/services.py:250` | `*21:15` com o rótulo lavrado, sem `21:16` regular para o PK 31. Um aviso desse PK, se existir, fica fora do cabeçalho. `app/relatorios/pdf_espelho.py:835`, `app/relatorios/pdf_espelho.py:842`, `app/ponto/services/espelho.py:269` | `*` à hora da ata com o rótulo, sem a entrada regular do PK 31. O aviso `Entrada sem saída`, quando emitido pelo adaptador para esse PK, fica fora do cabeçalho. `app/relatorios/pdf_espelho.py:835`, `app/relatorios/pdf_espelho.py:842`, `app/ponto/adaptador_motor.py:51`, `app/ponto/services/espelho.py:269` |
| **Cartão/PDF — abertos no coletor, selo do topo e observações** | `_abertos` vem de `p.turno_aberto` em `periodos + periodos_ft`. O coletor subtrai os **timestamps atuais** das batidas vinculadas em `sobras_da_linha`, conta a lista restante, entrega o set `entradas_turno_aberto` e publica as datas dos cards com entrada restante. O topo conta `dias_em_aberto` depois de `folha_manda`. Na linha, `palavra_dia` vem dessa lista final. `_observacoes_dos_turnos` também pula períodos com entrada marcada `b.orfa`, inclusive seus alertas. `app/relatorios/pdf_espelho.py:492`, `app/relatorios/pdf_espelho.py:552`, `app/relatorios/pdf_espelho.py:570`, `app/relatorios/pdf_espelho.py:592`, `app/relatorios/pdf_espelho.py:625`, `app/relatorios/pdf_espelho.py:675`, `app/relatorios/pdf_espelho.py:750`, `app/relatorios/pdf_espelho.py:885`, `app/relatorios/pdf_espelho.py:922` | O veto é sobre a **entrada** do período. O vínculo de uma saída como sobra, por si só, não exclui um período cuja entrada seja outra. Total e observações resultantes [nao verificado]. `app/relatorios/pdf_espelho.py:555`, `app/relatorios/pdf_espelho.py:627` | `0` antes da folha, `entradas_turno_aberto=set()`, `datas_turno_aberto=[]`, `datas_em_aberto=[]`, `dias_em_aberto=0`. Sem selo «Em aberto (a decidir)» e sem a observação `turno aberto` desse período. A possível troca do escalar mensal não recoloca a entrada nem a data. `app/relatorios/pdf_espelho.py:552`, `app/relatorios/pdf_espelho.py:625`, `app/relatorios/pdf_espelho.py:750`, `app/relatorios/cartao_pela_celula.py:352`, `app/relatorios/cartao_pela_celula.py:425` |
| **API `/espelho/v2/` e ficha da mensageria** | A API repassa o escalar mensal e `palavra_dia` do espelho, mas calcula o booleano diário por `any(t.aberto)` de `turnos_do_colab`. Serializa batidas por PK e dia, sem campo de sobra. A ficha repassa o escalar do mesmo serviço. O espelho v1 responde `410`. `app/api/views.py:829`, `app/api/views.py:1361`, `app/api/views.py:1433`, `app/api/views.py:1467`, `app/api/views.py:1512`, `app/api/views.py:1547`, `app/api/views.py:1561`, `app/api/views.py:1665`, `app/colaboradores/services/ficha.py:201`, `app/api/views_mensageria.py:1136` | Na janela da API, PK 31 sai como `S`, `21:16`, sem `• 21:15` no payload. Total [nao verificado]. `app/api/views.py:1459`, `app/api/views.py:1467` | Resumo `1` se conservar o total bruto. Para `D`, a API repassa a palavra composta a partir de `[D]`, sujeita às precedências do dia, e serializa a entrada sem rótulo de sobra. O booleano depende do turno da geometria, que o laudo não reproduz nesse leitor [nao verificado]. `app/ponto/services/espelho.py:1368`, `app/ponto/services/dia_decidido.py:405`, `app/api/views.py:1467`, `app/api/views.py:1512`, `app/api/views.py:1547` |
| **Calendário do colaborador, drawer e relatório de furos** | `contexto_calendario` lê `grade_da_celula` e cruza `set(dia.orfas)` por **dia/mês e `HH:MM` atual** com as batidas apuráveis que vieram dos turnos. O partial marca `b.orfa`. Para a palavra, usa datas fornecidas ou monta `datas_turno_aberto` por `t.aberto`, sem subtrair sobras, e chama `folha_manda`. O contador visual `resumo.abertos` conta status D4 `aberto`. O relatório de furos HTML reutiliza o partial com a consulta de `datas_em_aberto` desligada. Seu PDF usa o mapa de status. `app/colaboradores/views.py:2018`, `app/colaboradores/services/drawer.py:123`, `app/colaboradores/services/calendario.py:361`, `app/colaboradores/services/calendario.py:409`, `app/colaboradores/services/calendario.py:595`, `app/colaboradores/services/calendario.py:655`, `app/colaboradores/services/calendario.py:831`, `app/templates/colaboradores/partials/_calendario_grade.html:68`, `app/templates/colaboradores/partials/_calendario_grade.html:134`, `app/templates/colaboradores/partials/_calendario_grade.html:188`, `app/relatorios/furos.py:164`, `app/templates/relatorios/furos.html:42`, `app/relatorios/views.py:1616` | A sobra `21:15` da ata não etiqueta a batida `21:16` por esse cruzamento. Se o PK vier na linha, aparece à hora atual. O partial não imprime uma ocorrência independente à hora lavrada. `app/colaboradores/services/calendario.py:643`, `app/colaboradores/services/calendario.py:655`, `app/templates/colaboradores/partials/_calendario_grade.html:134` | O ícone depende da igualdade de minuto e a lista derivada depende de `t.aberto`. O vínculo por PK do laudo não resolve esses dois testes. Contador D4 e render efetivo [nao verificado]. `app/colaboradores/services/calendario.py:607`, `app/colaboradores/services/calendario.py:655`, `app/colaboradores/services/calendario.py:748`, `app/colaboradores/services/calendario.py:831` |

### Folha, TXT, crons e comandos que leem os mesmos fatos

| Leitor | Fonte e filtro próprio | #1 — PK 31 corrigido | #2 — entrada aberta vinculada |
|---|---|---|---|
| **TXT Domínio, prévia e retenção da folha** | `classificar_export` lê `fech.turnos_abertos > 0` para a trava **de aprovação**. A retenção do TXT passa por `motivos_retencao_celula`, que lê veredito e protestos da célula, com as guardas de vínculo, isenção, desligamento, protesto e pausa. Os registros do TXT são rubricas. `app/folha/export.py:795`, `app/folha/export.py:941`, `app/folha/export.py:1086`, `app/folha/export.py:1329`, `app/folha/export.py:1400`, `app/folha/export.py:1438`, `app/folha/views.py:220`, `app/folha/views.py:289`, `app/folha/views.py:357` | O TXT não imprime `•` ou a hora da sobra. Efeito na retenção, aprovação ou rubricas [nao verificado]. `app/folha/export.py:34`, `app/folha/export.py:941`, `app/folha/export.py:1438` | O `0` do coletor PDF não entra na retenção. Trava de aprovação e posição no TXT [nao verificado]. `app/folha/export.py:941`, `app/folha/export.py:1086`, `app/folha/export.py:1438` |
| **Causa do fechamento e retrato da folha** | `classificar_causa` recebe `grade_do_fechamento → grade_da_celula → sobras_da_ata`. Conta **dias** com `orfas`, com recorte de isento, tipos de dia e ramos de causa. O fechamento monta `causa_espelho`, a lista mostra a evidência e o retrato lê a causa gravada. `app/folha/export.py:329`, `app/escala/services/leitor_celula.py:483`, `app/folha/causas.py:35`, `app/folha/causas.py:43`, `app/folha/causas.py:76`, `app/folha/causas.py:100`, `app/ponto/services/fechamento.py:1201`, `app/ponto/services/fechamento_lista.py:126`, `app/templates/ponto/_fech_linha.html:31`, `app/folha/retrato_folha.py:1186` | A sobra lavrada mantém `D` elegível a `com_orfa`. Causa final [nao verificado]. `app/folha/causas.py:39` | O mesmo teste de presença vale para a sobra vinculada. Causa final [nao verificado]. `app/folha/causas.py:43` |
| **Porta do TXT, `selo_leitores_no_mesmo_numero` e `cartao_x_txt_divergentes`** | No universo `classificar_export(status='entra')`, a porta compara o **escalar** `turnos_abertos` do espelho e do PDF e soma `dias_em_aberto` do PDF. O selo publica os agregados. `cartao_x_txt_divergentes` também publica o total de dias e de colaboradores afetados pela lista do PDF. `app/folha/porta_export.py:476`, `app/folha/porta_export.py:503`, `app/folha/porta_export.py:636`, `app/folha/porta_export.py:816`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:108`, `app/config/crons.py:1823`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:63`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:76` | A duplicação das marcações não é comparada por esses campos. Resultado agregado [nao verificado]. `app/folha/porta_export.py:504` | Se incluído no universo, soma `0` dias pelo PDF. A divergência escalar só aparece se os valores finais diferirem após `folha_manda`. `app/folha/porta_export.py:504`, `app/folha/porta_export.py:636`, `app/relatorios/cartao_pela_celula.py:352` |
| **`diff_pdf_x_espelho` e `pdf_x_espelho_divergentes`** | O primeiro compara tamanhos das listas e escalares dos resumos. O segundo compara linhas com `realizado_aberto` ou `turno_aberto` nos `turnos` brutos, inclusive do lado PDF. `app/relatorios/management/commands/diff_pdf_x_espelho.py:36`, `app/relatorios/management/commands/diff_pdf_x_espelho.py:93`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:82`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:100` | Resultados [nao verificado]. | O primeiro acusa `0 x 1` nas duas listas, se medir a mesma janela. O segundo ainda vê o período bruto nos dois lados. O veto do desenho PDF não retira o período de `dia.turnos`. `app/relatorios/management/commands/diff_pdf_x_espelho.py:95`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:82`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:100`, `app/relatorios/pdf_espelho.py:539`, `app/relatorios/pdf_espelho.py:625` |
| **Pauta do DP `pauta_dia_em_aberto`** | `passivo_da_competencia` lê a lista final do cartão mensal, só para quem entra no TXT, pula lista vazia e agrega por pessoa e classe. `app/ponto/services/dias_em_aberto.py:104`, `app/ponto/services/dias_em_aberto.py:112`, `app/ponto/services/dias_em_aberto.py:128`, `app/pautas/management/commands/pauta_dia_em_aberto.py:98` | [nao verificado] | `D` não contribui ao passivo. No ensaio isolado, a lista vazia não gera linha para a pessoa. `app/ponto/services/dias_em_aberto.py:112` |
| **`apurar_furos_diarios` e Pendências de Espelho** | O cron conta `len(dia.orfas)` de `grade_da_celula` para trabalho ou parcial cobrável, com marcos devidos, até ontem. `ranking_colabs` soma o materializado. Pendências imprime a natureza e a descrição para `classe='apurado'` com furo ou `orf>0`, com filtros de empresa, posto ou praça. `app/escala/services/furos_diarios.py:22`, `app/escala/services/furos_diarios.py:25`, `app/escala/services/furos_diarios.py:41`, `app/escala/services/furos_diarios.py:184`, `app/config/crons.py:1541`, `app/relatorios/views_pend.py:25`, `app/relatorios/pendencias.py:135`, `app/templates/relatorios/pendencias_espelho.html:47` | Contribui `1` se passar o recorte do cron e a ata for a lida. Publicação no agregado [nao verificado]. `app/escala/services/furos_diarios.py:49`, `app/escala/services/furos_diarios.py:54` | Mesma contribuição condicional. A lista de abertos do PDF não participa desse contador. `app/escala/services/furos_diarios.py:22`, `app/escala/services/furos_diarios.py:43` |
| **`esmeril_espelho` e Cadastro × Realidade, HTML/PDF** | O Esmeril soma `len(ata.orfas)` na janela e mede A5 por recorrência em faixas de 30 min. Cadastro × Realidade lê a carga lavrada e imprime por pessoa e no agregado. `app/ponto/services/esmeril_espelho.py:130`, `app/ponto/services/esmeril_espelho.py:148`, `app/ponto/services/esmeril_espelho.py:236`, `app/ponto/management/commands/esmeril_espelho.py:16`, `app/config/crons.py:640`, `app/escala/services/cadastro_realidade.py:1063`, `app/templates/escala/cadastro_x_realidade.html:17`, `app/escala/services/cadastro_realidade.py:1322` | A ata contribui `1` à carga se estiver na janela medida. A5 e carga exibida [nao verificado]. `app/ponto/services/esmeril_espelho.py:130`, `app/ponto/services/esmeril_espelho.py:148` | Mesma contribuição condicional. A classe de turno no PDF não entra na carga. `app/ponto/services/esmeril_espelho.py:130` |
| **`supra_juiz`** | `classificar_dia` conta `dia.orfas` e imprime horas e, havendo foto de razões, rótulos via `sobras_da_ata`. O ramo exige dia de trabalho, previsto e realizado zero, sujeito às guardas anteriores. Se a chave `orfas` faltar, há fallback por batidas versus células casadas. O command lê `grade_da_celula` e agrega por código. `app/ponto/supra_juiz.py:527`, `app/ponto/supra_juiz.py:538`, `app/ponto/supra_juiz.py:545`, `app/ponto/management/commands/supra_juiz.py:129`, `app/ponto/management/commands/supra_juiz.py:223`, `app/config/crons.py:599` | Se o ramo emitir, a ocorrência é `21:15`, da ata. Emissão [nao verificado]. `app/ponto/supra_juiz.py:528`, `app/ponto/supra_juiz.py:538` | Se o ramo emitir, usa a hora e razão lavradas. Emissão [nao verificado]. `app/ponto/supra_juiz.py:528`, `app/ponto/supra_juiz.py:538` |
| **`detectar_cluster_espurio`, `tripwire_celulas`, `vigia_pareador_celula`, `detectar_par_relampago`** | Cluster lista horas da ata só com ≥2 em rajada de até 15 min e lâmpada apagada, em dia cobrável. Tripwire cruza sobra por hora com ponta apagada e confirma por instante. Vigia conta células com `n_orfas` e horas, e cruza bordas de **pares fechados** por minuto. Par-relâmpago conta `orfas` no vetor da grade **viva de um dia**, antes e depois de excluir o par candidato. `app/ponto/services/cluster_espurio.py:25`, `app/ponto/management/commands/detectar_cluster_espurio.py:86`, `app/ponto/management/commands/tripwire_celulas.py:264`, `app/ponto/management/commands/tripwire_celulas.py:285`, `app/ponto/management/commands/tripwire_celulas.py:394`, `app/ponto/services/vigia_pareador_celula.py:74`, `app/ponto/services/vigia_pareador_celula.py:97`, `app/ponto/services/vigia_pareador_celula.py:109`, `app/ponto/management/commands/vigia_pareador_celula.py:56`, `app/ponto/management/commands/detectar_par_relampago.py:82`, `app/ponto/management/commands/detectar_par_relampago.py:145` | Uma sobra isolada não basta para cluster. O PK corrigido não confirma por si a hora `21:15` no tripwire nem no cruzamento de bordas do vigia. Na grade viva descrita no laudo, o PK casa e não contribui como sobra. Resultado dos comandos [nao verificado]. `app/ponto/services/cluster_espurio.py:33`, `app/ponto/management/commands/tripwire_celulas.py:195`, `app/ponto/services/vigia_pareador_celula.py:109`, `app/ponto/management/commands/detectar_par_relampago.py:89` | Uma sobra isolada não basta para cluster. O período aberto do ensaio não fornece um par fechado ao vigia. Resultado dos demais cruzamentos [nao verificado]. `app/ponto/services/cluster_espurio.py:33`, `app/ponto/services/vigia_pareador_celula.py:97` |

### Outros leitores de turno aberto

| Leitor | Fonte e filtro próprio | #1 — PK 31 corrigido | #2 — entrada aberta vinculada |
|---|---|---|---|
| **Tela Turnos Abertos, formulário web e GET de justificativas da API** | A tela toma o último `t.aberto` com entrada por ativo, até 26 h, e conta por gravidade. O formulário web lista os abertos de `turnos_do_colab` até 48 h. A API de justificativas tem regra própria, `len(E) > len(S)`, em 30 dias de batidas apuráveis datadas por `dia_das_batidas`. Nenhum desses filtros consulta a sobra lavrada. `app/ponto/views.py:388`, `app/ponto/views.py:396`, `app/ponto/views.py:428`, `app/templates/ponto/turnos_abertos.html:39`, `app/ponto/views.py:1609`, `app/templates/ponto/justificativa_form.html:29`, `app/api/views.py:2025`, `app/api/views.py:2042`, `app/api/view

[truncado em 20000 de 31153 caracteres]

## 30/11 15:19 -- HISTORICO (mais de 24 h) · sessao 94f6a14607f4 · PISTA3-NA-ESTEIRA · construtor · origem=Code

A c14 usa `[[:space:]]` nos leitores do recibo. Cabeçalho repetido do mesmo job, com valores iguais ou contraditórios, encerra com `ERRO-INFRA PISTA` e rc 71 antes do log, do certificador ou da VM. O certificador recebe os bytes brutos do bloco selecionado. [Gramática](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:363) · [Pouso](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:546) · [Legado](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:571) · [Estimativa](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:479) · [Entrega ao juiz](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:625) [nao verificado]

| Leitor | Antes na c13 | Depois na c14 |
|---|---|---|
| Estimativa de `inicio=` e `fim=` | `bin/suite.sh:451–453` | [Seleção e normalização](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:479) |
| Isolamento do bloco do job | `bin/suite.sh:515–526` | [Contagem de cabeçalhos](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:363) · [Isolamento](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:546) |
| Coletor de `sha=`, `rc=` e `oom=` | `bin/suite.sh:363–385` | [Tokens e contradições](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:385) |
| Marcador `imagem=`, cabeçalho e rc no legado, inclusive no pouso com espera não zero | `bin/suite.sh:550–554`, `:570`, `:574` | [Marcador e cabeçalho](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:575) · [Recusa e rc](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:597) |
| `oom=` no legado | `bin/suite.sh:579` | [Leitura do token inteiro](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:606) |

Dos dois caminhos da ver11, **cabeçalho com rc 0 seguido de recibo completo com SSH 255** já tinha o comportamento certo. A segunda leitura trouxe bytes novos e a guarda de transporte devolveu 71. **`oom=1 oom=0` aparecendo pela primeira vez na segunda leitura** era um defeito. O coletor agora devolve 71 ao encontrar os valores conflitantes no próprio bloco. [Guarda de transporte](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:554) · [Guarda de OOM](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:398) [nao verificado]

### RED-CERTO

O executor de RED na base `2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6` saiu com rc 0 ao confirmar as falhas esperadas. A tabela mostra o rc de `suite.sh` em cada variante. [RED da base](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:815)

| Caso | Base | Cura | Mutante | Regra removida pelo mutante |
|---|---:|---:|---:|---|
| Cabeçalho contraditório com CR, VT ou FF, cada um em seu caso | 0 | 71 | 0 | Restaura `if ($1 == pedido)` no `awk`. [Mutante](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:970) |
| Cabeçalho duplicado no legado | 0 | 71 | 0 | Retira a guarda de duplicatas. [Mutante](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:973) |
| `oom=1 oom=0` na segunda leitura | 7 | 71 | 7 | Desliga a rejeição de valores conflitantes no bloco. [Mutante](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:975) |
| Recibo completo novo com SSH 255 | 71 | 71 | 0 | Troca a comparação dos bytes por `true`. [Mutante](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:977) |
| Brancos no cabeçalho e no OOM do legado, em casos separados | 71 | 7 | 71 | Pula a normalização do legado. [Mutantes](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:980) |
| Brancos nas datas da estimativa | 7 | 0 | 7 | Pula a normalização das datas. [Mutante](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:983) |
| Cabeçalho duplicado na estimativa | 0 | 71 | 0 | Restaura `$1` no `awk`. [Mutante](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:985) |

### Selos executados

- `test_suite_pouso_na_pista.sh` — **rc 0**, execução completa. A fixture de imagem de outro job usa SHA e rc iguais para que o mutante exercite o isolamento da imagem. [Fixture](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:240) · [Selo](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:1090)
- `test_pista_certifica.sh` — **rc 0**. [Selo](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_pista_certifica.sh:163)
- `test_suite_rota_pista.sh` — **rc 0 com fixture adaptada em memória**. Usei diretório bare temporário, `git commit-tree` e `raiz.txt` para executar as asserções. O rc com a fixture original fica [nao verificado]. [Montagem original](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:142) · [Arquivo da fixture original](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:255) [nao verificado]

**SHA-256 do diff** `7360a393b3ab6f5a0025d384bb2ed8ca8310eab74f049ac4f2b80c33d6e21e44`  
[bin/suite.sh](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:363) · [bin/tests/test_suite_pouso_na_pista.sh](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:815) [nao verificado]

## 30/11 15:17 -- HISTORICO (mais de 24 h) · sessao d178e49dd5fc · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

**PAREI no 36403.** Com o cartório de `6d43fe48f` em memória, o turno fechou, o núcleo emitiu o evento e a saída das 19:00 acendeu na ata. A premissa do chamado caiu e o portão da folha liberou. O portão que segurou o chamado foi `_gate_pergunta_viva`, com a recusa `pergunta_viva_na_competencia_aberta`. `ponto/nucleo.py:86` `chamados/models.py:720` `chamados/models.py:727` `chamados/models.py:452`

Sem marco nomeado, `marcos_acesos` retorna `None`. O cartório da base mantém o chamado entre os protestos e lavra `COBRANCA_SEM_FURO`, que vira `cobranca_indevida`. Esse veredito exclui a pergunta do seletor do E2 e mantém a pergunta viva no C6. O fechamento recusa porque não há outra cobrança apta a receber a pergunta. `ponto/services/lastro.py:170` `6d43fe48f:app/ponto/services/cartorio.py:1498` `ponto/supra_juiz.py:480` `escala/models.py:1624` `chamados/reconciliador.py:769` `chamados/juizes.py:1564` `chamados/models.py:423`

| Caso e teste | Composição ausente | Mutante | [nao verificado]
|---|---|---|
| 36403 · `test_os6_turno_aberto_saida.py::test_RED_antes_da_c20_saida_supera_o_turno_sem_marco_nomeado` | **FAIL.** Houve uma lavra, o chamado ficou `aberto` e faltou o carimbo `celula_absolveu`. `ponto/tests/test_os6_turno_aberto_saida.py:35` `ponto/tests/test_os6_turno_aberto_saida.py:312` | Trocar a chamada a `p.carimbar` por `_gravou = False`. Execução [nao verificado]. `chamados/reconciliador.py:707` |
| 42148 · `test_os6_turno_aberto_saida.py::test_RED_depois_da_c20_saida_supera_o_turno_com_marco_nomeado` | **PASS.** Com `S 19:00` já gravado no contexto da fixture, houve carimbo, fechamento e segunda lavra `concorde`. O emissor usado no ensaio veio da base. `ponto/tests/test_os6_turno_aberto_saida.py:38` `ponto/tests/test_os6_turno_aberto_saida.py:293` `ponto/tests/test_os6_turno_aberto_saida.py:315` | Mesmo mutante. Execução [nao verificado]. `chamados/reconciliador.py:707` |

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest ponto.tests.test_os6_turno_aberto_saida -v
```

Na cópia recebida, o comando deu **rc 0, 2 passaram**. O ensaio dos mesmos casos com cartório e emissor da base, carregados em memória, deu **rc 1, 1 falha, 1 passou, 0 erros**. O ensaio chama `_processar_eventos_do_colaborador` diretamente e usa um dublê do seletor E2. A baixa pelo consumidor completo, o PostgreSQL e a produção ficam [nao verificado]. `ponto/tests/test_os6_turno_aberto_saida.py:183` `ponto/tests/test_os6_turno_aberto_saida.py:304` `chamados/tests/e4_catracas.py:8`

**Arquivos e A–D.** Nenhum arquivo alterado ou retirado. A e B ficaram no diagnóstico acima. C, ordem de HE, e D, paridade C6/SQL, ficaram [nao verificado] nesta volta. `ponto/portas/he.py:151` `chamados/models.py:3789`

**FILA.** Relógio, foto e recaptura seguem para E4C no modelo F8. A guarda intercelular do CSF e o RED m2b #4 seguem para E4C-F1-B2b. Registro nesses destinos [nao verificado]. `core/relogio_ato.py:10` `chamados/reconciliador.py:1502` `ponto/services/cartorio.py:1577` `chamados/reconciliador.py:757`

_9588 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
