# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 08:54** · publicado em **12/12/2026 08:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 08:54 · sessao cc5dccdf587a · LIMPEZA-1-1212-0850 · censo · origem=Code

RESUMO: bloqueia 5 | proximo: preservar a lavra do HAIKU e fechar os ajustes de retirada | onde: app/api/views_mensageria.py:322

Auditoria somente leitura. O aval registra a sonda das 08:43, e o crontab anexado confirma o agendamento de `fabrica_estado.py --lavrar`. O hash Git da cópia, os logs, os snapshots atuais, as unidades systemd instaladas e a suite inteira ficam `[nao verificado]`. (limpeza_1_1212_0850.txt:1, crontab.txt:7) [nao verificado]

## 1. Os 19 scripts e o replay

Na busca pelo nome completo, pelo nome sem extensão e pelos imports da cópia, encontrei zero chamadores diretos dos 20 candidatos. Nenhum aparece no crontab fornecido. O replay é enumerado por glob em um teste, sem exigência de presença ou contagem. As duas ressalvas são os artefatos gerados pelo gate e pelo gerador do MAPA-JUIZES. (universo.txt:2–21, crontab.txt:1–108, bin/tests/test_suite_impacto.py:94–96, bin/gate_cobranca.sh:74–76, bin/gerar_mapa_juizes.py:66)

| Arquivo | Veredito e classificação das citações |
|---|---|
| `aplicar_o263_comp10.py` | **APAGA**. Fonte do próprio alvo em `bin/aplicar_o263_comp10.py:2`. |
| `censo_folha.py` | **APAGA**. Auto-uso em `bin/censo_folha.py:2`. O nome também identifica o CSV em `bin/censo_folha.py:44` e na prosa de `app/docs/ARVORE-NAO-COMMITADA.md:296`. |
| `converter_baixa.py` | **APAGA**. Auto-uso em `bin/converter_baixa.py:16`. Prosa em `app/docs/RELATO-ARQUIVO.md:16435`. |
| `diff_o119_frota.py` | **APAGA**. Fonte do próprio alvo em `bin/diff_o119_frota.py:1`. |
| `diff_o124_frota.py` | **APAGA**. Auto-uso em `bin/diff_o124_frota.py:75`. |
| `gate_cobranca.sh` | **APAGA COM AJUSTE**. O shell é o escritor encontrado do bloco do TICKETS. Marcar o bloco como fotografia histórica em `app/docs/TICKETS.md:2` e corrigir a proveniência que o módulo ainda imprime em `app/core/gate_cobranca.py:95`. O selo importa o módulo Python e testa a preservação do bloco pelo placar. Auto-uso e import de saída em `bin/gate_cobranca.sh:4–8,50,78`. Prosa em `app/docs/TICKETS.md:2–3,1083`, `app/docs/BACKLOG.md:1759` e `app/docs/RELATO-ARQUIVO.md:1498,1503,32985,47883`. (bin/gate_cobranca.sh:74–76, app/core/tests/test_gate_cobranca.py:13,97–102,106–115) |
| `gerar_mapa_juizes.py` | **APAGA COM AJUSTE**, condicionado a manter uma via de geração. O script é o escritor encontrado do MAPA-JUIZES. O publicador lê o artefato e o selo exige os juízes declarados e a marca `GERADO de`. A instrução de regeneração está em `app/docs/MAPA-JUIZES.md:3–5` e em um pendente aberto, `app/docs/PENDENTES_RONALD.json:497–504`. Auto-uso em `bin/gerar_mapa_juizes.py:5–7`. Prosa em `app/docs/TICKETS.md:584`, `app/docs/BACKLOG.md:1626` e `app/docs/RELATO-ARQUIVO.md:37631,42810`. (bin/gerar_mapa_juizes.py:66, bin/relato.sh:234, bin/tests/test_mapa_juizes.sh:43–61) |
| `pista_lock.sh` | **APAGA**. Auto-uso e nome do lock em `bin/pista_lock.sh:7–14`. Prosa em `app/docs/RELATO.md:5375` e `app/docs/RELATO-ARQUIVO.md:39289`. |
| `r3_turno_aberto_alcanca.py` | **APAGA**. Fonte do próprio alvo em `bin/r3_turno_aberto_alcanca.py:2`. |
| `rejulgar_o118_col221.py` | **APAGA**. Prosa em `app/docs/BACKLOG.md:2226`. |
| `relavrar_o118_col221.py` | **APAGA**. Fonte do próprio alvo em `bin/relavrar_o118_col221.py:1`. |
| `relavrar_o119_col221.py` | **APAGA**. Fonte do próprio alvo em `bin/relavrar_o119_col221.py:1`. |
| `relavrar_o120_col221_09.py` | **APAGA**. Fonte do próprio alvo em `bin/relavrar_o120_col221_09.py:1`. |
| `remedir_congelados_placar_e.py` | **APAGA**. Fonte do próprio alvo em `bin/remedir_congelados_placar_e.py:1`. |
| `restore_badge_linha_09_10.py` | **APAGA**. Lê o JSON v3 do snapshot que sai junto. Prosa em `app/docs/BACKLOG.md:2663` e `app/docs/RELATO-ARQUIVO.md:42716,57740`. (bin/restore_badge_linha_09_10.py:24–26, bin/snapshot_badge_linha_09_10.py:38–39) |
| `reverter_o122.sh` | **APAGA**. O cron antigo é prosa histórica em `app/docs/BACKLOG.md:1644`. Outras citações em `app/docs/RELATO-ARQUIVO.md:29625,30246`. O crontab anexado vai de `crontab.txt:1` a `crontab.txt:108`. |
| `snapshot_badge_linha_09_10.py` | **APAGA**. O restore que sai junto lê a foto v3 que o snapshot escreve. (bin/snapshot_badge_linha_09_10.py:38–39,71–72, bin/restore_badge_linha_09_10.py:24–26) |
| `snapshot_o118_col221.py` | **APAGA**. Fonte e escrita da foto em `bin/snapshot_o118_col221.py:13,30`. |
| `txt_antes_badge_linha.py` | **APAGA**. Prosa em `app/docs/RELATO-ARQUIVO.md:42685,42718,45091`. Escrita da foto em `bin/txt_antes_badge_linha.py:80–81`. |
| `suite_impacto_replay.py` | **APAGA**. O teste copia `suite_impacto*` por glob e executa `suite_impacto.py`. O import em `suite_impacto_replay.py` sai do replay em direção à suite. A citação abreviada é prosa em `app/docs/RELATO-ARQUIVO.md:58954`. (bin/tests/test_suite_impacto.py:94–96,125–129, bin/suite_impacto_replay.py:10) |

**Bloqueio do MAPA-JUIZES.** Rodei o selo em leitura. A cópia já retorna `RED (1)` por faltar `ponto/juiz_dia_aberto.py::dia_aberto_descontada_a_sobra`. A geração em memória inclui esse juiz, mas troca a frase `lavra C13` por `LAVRA o sinal de BATIDA (C13)`, que falharia na asserção textual de outro teste. Antes de retirar o gerador, acertar a prosa na fonte, gerar o mapa e testar os dois contratos. A busca não encontrou substituto para essa geração. (app/core/juizes.py:221,1239–1241, app/docs/MAPA-JUIZES.md:27, bin/gerar_mapa_juizes.py:49–53,66, bin/tests/test_mapa_juizes.sh:43–61, app/ponto/tests/test_guardas_par_relampago.py:34–41)

## 2. FABRICANTE

**Bloqueio da lavra.** O cron das `:25` chama o medidor de host, que lê `esteira.pausada` e `logs/vigia_esteira.estado` e entrega JSON a `lavrar_fabrica`. Esse é o único escritor específico encontrado de `fabricante_estado` e `pacotes_caidos` em `MetricaSnapshot`, no escopo `frota`, por data. `HAIKU-A-FABRICA-ESTA-LIGADA` é a justificativa de `FORA_DE_PIPELINE['lavrar_fabrica']`. O agendamento efetivo é o RAW e seu papel é `lavra`. O aval preserva essa cadeia enquanto houver leitor vivo. (limpeza_1_1212_0850.txt:1, crontab.txt:7, app/config/crons.py:313–314,769,1170–1177,2333–2336, bin/fabrica_estado.py:24–76, app/inteligencia/management/commands/lavrar_fabrica.py:21–22,44–64)

| Leitor | Chamador e efeito sem a fonte |
|---|---|
| **Vivo. API e chat HAIKU** | `/chat/` e `/api/perguntar/` chamam `contexto_do_chat`, que sempre acrescenta `como_esta_a_fabrica`. A ferramenta chama `/api/mensageria/fabrica/`. Sem novas lavras, continua vindo o último snapshot com sua data. Sem `fabricante_estado`, a API responde `desconhecido`. Sem `pacotes_caidos`, omite contagem, motivos e data dos caídos. Apagar `lavrar_fabrica.py` também quebra o import das constantes pela view. Se a consulta HTTP falhar, a ferramenta entrega `desconhecido` com `core_indisponivel`. (mensageria/config/urls.py:13–14, mensageria/nucleo/views.py:101–102,146–147, mensageria/nucleo/ferramentas.py:333–352,395, mensageria/nucleo/core_client.py:145–149,385–394, app/api/urls.py:22, app/api/views_mensageria.py:319–349) |
| **Vivo. ESTADO**, com retirada expressa da seção | Timer → serviço → `relato.sh` → `gerar_estado.py`. A seção lê o medidor direto e mostra ligada ou desligada, com dono, motivo, saída e caídos no ramo desligado. Apagar o módulo primeiro derruba a geração do ESTADO inteiro. Retirar o bloco, o título e o argumento de interpolação juntos. (limpeza_1_1212_0850.txt:1, bin/hasner-relato.timer:6, bin/hasner-relato.service:15, bin/relato.sh:53,229, bin/gerar_estado.py:192–211,347–349,403) |
| **Vivo. Censo do placar**, bloqueio de `fabricante_alvo.py` | `placar_code.sh` executa `censo_registro.py`, que importa `ja_commitadas` e `declarados`. A primeira tem fallback vazio. O segundo import falha se o módulo sumir, e o placar imprime vazios `itens_livres_por_familia` e `alvos_mortos`. Os três selos do seletor também o importam, carregam ou executam. (bin/placar_code.sh:336–338, bin/censo_registro.py:23–48,84–90, bin/tests/test_fabricante_seco.sh:17–24,92, bin/tests/test_fabricante_backlog.sh:21,53–54, bin/tests/test_fabricante_le_a_ordem.sh:22,58–62) |
| **Vivos. Golden e inventários do HAIKU** | O golden testa estado, ausência, idade, caídos por motivo e ligação ao contexto. `HAIKU-DENTES.md` e `PROMPT_GERADO.md` inventariam a ferramenta. O dashboard de inteligência consulta seus próprios KPIs. Outro dashboard ligado às duas chaves `[nao verificado]`. (mensageria/nucleo/tests/test_fabrica_ligada.py:37,48,60,67,75, app/docs/HAIKU-DENTES.md:43, mensageria/nucleo/PROMPT_GERADO.md:80, mensageria/nucleo/tests/test_prompt_gerado.py:20–26, app/inteligencia/views.py:55–126) |

| Arquivo ou saída | Escritores e leitores |
|---|---|
| `esteira.pausada` | `pausar.sh` lê, grava e solta. O medidor sem a flag relata ligada. O cron do vigia da árvore e a trava perdem a guarda de pausa. O vigia da esteira pode voltar a alarmar sem pausa alternativa com dono. O veredito do CLI perde `PAUSADA` e o contador do placar volta ao diagnóstico pelo log. O leitor `fabricante.sh` sai com o executor. **Preservar a flag.** (bin/pausar.sh:44–48,63,81–92, bin/fabrica_estado.py:26–39, app/config/crons.py:296, bin/vigia_arvore.sh:16, bin/trava.sh:41, app/core/esteira_vigia.py:476–494,522–536, bin/esteira.sh:62–66, bin/trava_a_vazia.sh:52–65, bin/fabricante.sh:49) |
| `logs/vigia_esteira.estado` | `passada` e `auto_revert` leem e gravam a memória pelo vigia. Sem o arquivo, o vigia parte de memória vazia e o medidor devolve zero caídos e motivos vazios. **Preservar.** (bin/hasner-esteira.timer:7, bin/hasner-esteira.service:15, bin/vigia_esteira.sh:11, app/core/esteira_vigia.py:46,769–773,813–816,1316,1340,1532,1649, bin/fabrica_estado.py:44–58) |
| `logs/fabricante.log` | O executor e o serviço escrevem. O placar chama `trava_a_vazia.sh`, que, sem o log, imprime `horas_trava_A_vazia=?`. Sem novas escritas, o resultado continua baseado no último carimbo disponível. O alarme antigo usa o log como razão auxiliar e segue exercitado por teste. O selo do comboio exige o alarme de sessão no crontab e veda a chamada de rotina ao antigo. **Preservar o log que o placar lê.** (bin/fabricante.sh:21,28–29,164,186, bin/hasner-fabricante.service:15–16, bin/placar_code.sh:354–369, bin/trava_a_vazia.sh:21–41, bin/alarme_sem_fatia.sh:36,91–96, bin/tests/test_alarme_conta_fato.sh:23, bin/tests/test_alarme_vigia_a_sessao.sh:30–60) |
| `logs/fabricante_usados.txt` | O executor cria e anexa IDs. O sorteio do seletor perde o histórico se o arquivo faltar. `esteira.sh` lê e calcula `_livres`, que fica sem uso na saída. O censo do placar usa `ja_commitadas` e `declarados`. (bin/fabricante.sh:22,27,173, bin/fabricante_alvo.py:42–47,287–289, bin/esteira.sh:74–82, bin/censo_registro.py:27,43) |
| `logs/fabricante_secas.txt` e `/tmp/fabricante.lock` | Contador e lock são lidos ou gravados pelo executor. As dependências encontradas morrem com a corrida. Estado atual desses arquivos `[nao verificado]`. (bin/fabricante.sh:28,105–116) |
| `logs/fila_esteira.txt` e `.esteira/` | O executor e o prompt põem fatias na fila. O vigia também escreve a fila. Vigia, integrador, slots, seletor, status e placar de tickets leem a população de fatias. Sem a fonte, perdem a fila explícita. **Preservar.** (bin/fabricante.sh:150–186, bin/fabricante_prompt.md:27–42,67–69, app/core/esteira_vigia.py:1352,1483–1486,1531, app/core/integrador_lote.py:533,574,604, bin/fabricante_alvo.py:122, bin/esteira_slots.sh:49, bin/esteira.sh:23, bin/esteira_status.sh:12,40, app/core/placar_tickets.py:75) |
| `pacotes_caidos=` do CLI | `esteira_classes.py` escreve em stdout. `esteira_status.sh` perderia a linha de classes, e `refabricar.sh --todas` perderia o resumo final. O leitor `fabricante.sh` sai com o executor. Uso atual dos CLIs `[nao verificado]`. (bin/esteira_classes.py:261–268, bin/esteira_status.sh:121–124, bin/refabricar.sh:75–79, bin/fabricante.sh:136) |
| `logs/fabrica_estado.log` e rastros do cron | O crontab redireciona stdout e stderr. Leitor específico desse log `[nao verificado]`. O envelope escreve o JSONL, a marca em curso e o carimbo de fim. O deploy lê marcas em curso. O placar e a medição de duração leem o JSONL. Depois de retirar o cron, uma corrida remanescente no dia pode aparecer como `ORFAO`. (crontab.txt:7, bin/cron_run.sh:5–25, bin/deploy.sh:108–113, bin/crons_duracao.py:54–75, app/core/management/commands/pipeline_placar.py:39–51,110–137,151–157) |
| `app/docs/RELATO.md` | O executor envia alarmes pela porta compartilhada `no_relato`, que continua sendo usada pelo vigia. O publicador lê o RELATO, e o alarme de sessão lê seu topo. Sai a emissão do executor quando ele sair. O RELATO recebe a nota dos leitores sobreviventes pedida pelo aval. (bin/fabricante.sh:44,113, app/core/esteira_vigia.py:819–847,1638, bin/relato.sh:231, bin/tests/test_alarme_vigia_a_sessao.sh:63–64, limpeza_1_1212_0850.txt:1) |

O prompt do fabricante continua exigido pela guarda de commit/push, pelo selo de baixa diferida e pelo de lançadores. `FABRICANTE.md` é o histórico do sorteio. `CLAUDE.md` e a skill de RELATO orientam a trilha e a separação dos pendentes. A regra de filtro tem selo próprio. Esses pontos continuam no recorte preservado. (bin/fabricante.sh:158, bin/pre-push.sh:38, bin/tests/test_lei_akita.sh:33,61, bin/tests/test_baixa_diferida_host.sh:34, bin/tests/test_smoke_lancadores.sh:17–50, app/docs/FABRICANTE.md:1–5, CLAUDE.md:94,282, .claude/skills/relato-e-pendentes/SKILL.md:3,21–22, app/core/fila_pendentes.py:25–44, app/core/tests/test_selo_pendentes_so_decisao.py:39–55)

**Bloqueio do executor.** O `.service` ainda declara `ExecStart=.../bin/fabricante.sh`, e o `.timer` declara execução a cada 30 minutos com `Persistent=true`. O aval e o RELATO histórico registram o desligamento. O estado atual da unidade instalada é `[nao verificado]`. Retirar o chamador systemd antes do shell, e no mesmo pacote corrigir o veredito de `esteira.sh` que ainda indica o shell como cura. (limpeza_1_1212_0850.txt:1, app/docs/RELATO-ARQUIVO.md:9941, bin/hasner-fabricante.timer:7–12, bin/hasner-fabricante.service:14–16, bin/esteira.sh:74–82)

## 3. Comboio e proibições

A interseção **de caminhos a editar ou apagar** com o comboio listado é zero. As referências abaixo cruzam a fronteira do comboio como leitura, import ou verificação. (universo.txt:2–76, limpeza_1_1212_0850.txt:1)

| Arquivo protegido | Cruzamento |
|---|---|
| `app/chamados/models.py` | Importado por `censo_folha.py` e `snapshot_o118_col221.py`. O replay lê o objeto Git e imprime patch em stdout. (universo.txt:23, bin/censo_folha.py:12, bin/snapshot_o118_col221.py:9, bin/suite_impacto_replay.py:30–32,45–46) |
| `app/folha/export.py` e `app/folha/porta_export.py` | O censo importa o primeiro. `txt_antes_badge_linha.py` importa ambos. (universo.txt:37–38, bin/censo_folha.py:9, bin/txt_antes_badge_linha.py:25–27) |
| `app/ponto/services/fechamento.py` | Importado por `aplicar_o263_comp10.py`, pelos dois diffs de frota e pelas três relavras candidatas. (universo.txt:47, bin/aplicar_o263_comp10.py:23, bin/diff_o119_frota.py:15, bin/diff_o124_frota.py:30, bin/relavrar_o118_col221.py:16, bin/relavrar_o119_col221.py:15, bin/relavrar_o120_col221_09.py:17) |
| `bin/suite_impacto_host.sh`, `bin/tests/test_furo_encadeado_ao_cartorio.sh` | O primeiro descobre a bateria automaticamente. O segundo lê o encadeado do Cartório e dispensa ajuste pela retirada do RAW da Fábrica. (universo.txt:58,71, bin/suite_impacto_host.sh:5–23, bin/tests/test_furo_encadeado_ao_cartorio.sh:30–43) |
| `bin/acorda.py`, `/home/ronald/despertador/acorda_code.sh`, `bin/alarme_sessao_ociosa.py` | Protegidos pelo aval e presentes no crontab raspado. O selo de sessão e o teste do B3 têm dependência do alarme. (limpeza_1_1212_0850.txt:1, crontab.txt:6,107–108, app/config/crons.py:311–312,2301–2302, universo.txt:60–61, bin/tests/test_alarme_vigia_a_sessao.sh:30–38, bin/tests/test_b3_solta_sozinho.sh:23) |
| `esmeril_espelho`, `pautas_do_esmeril` e os cinco `bin/esmeril_*_censo.py` | Os dois commands de produto têm crons próprios. Os censos de batida, célula, chamado, turno e vínculo, seus artefatos e os selos do comboio ficam fora da retirada. (limpeza_1_1212_0850.txt:1, crontab.txt:85–86, app/config/crons.py:640,643, bin/esmeril_familias.py:38, universo.txt:65–70) |

Nove caminhos do comboio constam do anexo e estão ausentes na cópia. A proteção do aval segue valendo. Seu conteúdo fica `[nao verificado]`, inclusive o de `bin/tests/test_alarme_crontab.sh`. (universo.txt:29,34–36,42–43,50–51,59, limpeza_1_1212_0850.txt:1)

## 4. Selos, diagrama e crontab

- **Bloqueio da instalação.** `install` substitui o crontab inteiro. No ensaio em memória com a sombra às `04:11` do anexo, retirar o RAW reduziu o render de 105 para 104 linhas gerenciadas. Ambos os renders omitem as duas entradas protegidas de despertador e ACORDA. O render puro também recusou a sombra da cópia: 5188 s exigiriam `03:56`, antes do piso `04:05`. A exceção de instalação preserva somente a linha da sombra enquanto a marca estiver vigente. O diff de uma eventual instalação precisa preservar as duas entradas protegidas e retirar só a linha autorizada. (crontab.txt:7,11,107–108, bin/crons.sh:23–40, app/config/crons.py:259–277,1928–1959,2008–2009, app/config/crons_duracao.json:78, app/core/management/commands/crons.py:91–119, app/core/tests/marca_cron15.py:30,63–65)
- **Contrato da lista.** Quando houver destino aprovado para a lavra, a retirada do agendamento alcança `app/config/crons.py:313–314` e `:2333–2336`. O B6.1 exige `FORA_DE_PIPELINE` enquanto `lavrar_fabrica` existir fora do pipeline e rejeita entrada órfã se o command sair. O selo do Tabuleiro cobra papel para cada entrada. O selo de duração cobre os RAW. A chave `fabrica_estado.py` no JSON de duração é histórica e o medidor preserva medições antigas. (app/config/crons.py:1170–1177, app/chamados/tests/test_contract_crons.py:214–237,369–383, app/core/tests/test_contract_tabuleiro.py:15–28, app/config/crons_duracao.json:29, bin/crons_duracao.py:77–98)
- **Diagrama.** O selo compara `ARQUITETURA.mmd` e `MAPA.md` com o gerador. A comparação dos blocos afetados em memória deu saída idêntica com e sem esse RAW. O pipeline seleciona `cmd` e o Tabuleiro e os vigias desenham outros papéis. Assim, a retirada desse agendamento dispensa edição nos dois documentos e no selo. O MAPA-JUIZES tem o contrato próprio descrito no item 1. (app/core/management/commands/gerar_diagrama.py:164–172,242–268,376–408,903–924, app/core/tests/test_selo_diagrama_do_codigo.py:29–60, bin/tests/test_mapa_juizes.sh:13–19,43–61)
- **Pasta `bin/`.** Régua e runner de host descobrem `test_*.sh` automaticamente. `test_parei_estaciona_so_a_obra`, `test_grep_q_sem_sigpipe`, `test_rm_com_guarda`, `test_vigia_arvore_delega_no_relato`, `test_trava_teste`, `test_recursos_sourced`, `test_artefato_de_estado`, `test_montagem_vem_do_arvore_do_push`, `test_fonte_unica_antes_do_uso` e `test_ensaio_fora_do_postgres_de_prod` varrem o conjunto existente. A allowlist de artefatos exige os caminhos nela nomeados, e nenhum dos 20 está nela. O diff de `bin/` seleciona suite inteira, e a proporção julga também deleções como classe A quando o caminho está fora da allowlist. (bin/regua.sh:138, bin/suite_impacto_host.sh:5–23, bin/tests/test_parei_estaciona_so_a_obra.sh:432–434, bin/tests/test_grep_q_sem_sigpipe.sh:17–27, bin/tests/test_rm_com_guarda.sh:43–60, bin/tests/test_vigia_arvore_delega_no_relato.sh:65–72, bin/tests/test_trava_teste.sh:40–60, bin/tests/test_recursos_sourced.sh:38–44, bin/tests/test_artefato_de_estado.sh:45–48,110–139, bin/tests/test_montagem_vem_do_arvore_do_push.sh:35,48–65, bin/tests/test_fonte_unica_antes_do_uso.sh:54,74–75, bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:65–73, bin/suite_impacto.py:93–100, bin/selo_proporcao.py:110–119,151–174)

## 5. Wrapper e ordem

- **Só Opus, se houver mudança.** `app/config/crons.py` é vedado diretamente pelo wrapper. `CLAUDE.md` e `.claude/` também. `bin/tests/test_lei_akita.sh` cai no JUIZ-FECHADA porque nomeia `c

[truncado em 20000 de 23257 caracteres]

## 12/12 08:53 · sessao 88e850fdd2a1 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver o item (4) ao chat | onde: app/ponto/motor_calculo_v2.py:2250

**DIVERGE no item (4) do aval 2120.** A cópia já tem um canal para declarar “pontualidade não julgada”. Falta ligá-lo à ausência do dia do juiz. Retirar só o fallback de `:2250` deixa a via civil de `_julgar_pontualidade`, a da Zona 5 e o erro da CCT. `x_aval.txt:1–2` · `app/ponto/motor_calculo_v2.py:1244–1257,2244–2253,2361–2365,2461–2467,2661,3364–3374` · `app/core/regua_cct.py:318–321,401–405`

**1. Repasse de `_d_a`.** Em `:2801`, `_d_a` é a chave do grupo de períodos abertos. O laço pula `None` e seleciona os turnos do juiz cujo `t.data_turno == _d_a`. Em `:2836`, a chamada ainda omite `dia_jornada`. O repasse `dia_jornada=_d_a` cabe na assinatura existente. `app/ponto/motor_calculo_v2.py:2795–2806,2833–2839,3018`

**2. Mecanismo existente para “não sei”.** O motor já usa `PeriodoCalculo.alertas` para declarar **“pontualidade não julgada”** quando o turno está aberto ou o par é nulo. O espelho lê esses alertas como inconsistência. Esse é o canal existente para sinalizar a pendência sem criar um campo. O zero sozinho é indistinguível do valor inicial de atraso e antecipada. No calculador, `Rubricas.nao_decide` já registra exatamente a falta de `dia=` e retira as duas rubricas do resultado. Na célula, `trabalha=None` significa trabalho/folga indeterminado. `app/ponto/motor_calculo_v2.py:212–213,248,1244–1257,2388–2393` · `app/ponto/services/espelho.py:659–667` · `app/ponto/calculador/regras.py:672–677,963–989` · `app/escala/models.py:1696–1700`

**3. Chamadores de `aplicar_tolerancia` e efeito de retirar `:2250`.**

| Caminho | Conferência |
|---|---|
| `_julgar_pontualidade`, chamado pelo Comercial e pelo 12x36 com escala | **Diverge.** Os dois chamadores deixam `dia_jornada` para trás. `:2361` usa `[0]` da tupla cujo fallback é civil e `:2362` já escolhe a tolerância. Com pontas, `:2464` julga diretamente. Sem pontas, `:2466–2467` passa a tolerância pronta, sem passar o dia. A guarda precisa vir antes dos dois ramos. `app/ponto/motor_calculo_v2.py:1033–1040,2255,2361–2365,2461–2467,3501,3601,3848–3859` |
| Zona 5 do Partido, herdada pelo Partido Noturno | **Coberto quando o dia veio do juiz. Diverge quando veio do fallback.** Passa `dia_jornada=dia` e a tolerância pronta, mas o mapa publicado pode carregar a data civil de `:2661`. `app/ponto/motor_calculo_v2.py:2661,2740–2742,3009,3238–3249,3316–3319,3364–3374,3862–3869` |
| `pontualidade_do_dia`, pelo método emprestado, via `do_dia` e `pontualidade_no_dia` | **Coberto quanto ao repasse.** Encaminha `dia_jornada=dia`. `do_dia` registra `nao_decide` quando recebe pontualidade sem dia. A releitura que chama `pontualidade_no_dia` conta `Censo.sem_dia` e pula o período sem chave antes de julgar. Os dois caminhos leem o mapa publicado, portanto a ressalva de `:2661` também vale aqui. `app/ponto/calculador/regras.py:114,276–279,963–989` · `app/ponto/calculador/alimentacao.py:275–280,595–607,627–633` · `app/ponto/calculador/periodo.py:464–467,604–611,808–813` · `app/ponto/motor_calculo_v2.py:2661,2742,3009` |
| Duas chamadas diretas dos testes L-084 | **Cobertas quanto ao dia.** Ambas preenchem `_dia_turno_juiz_calc` pela entrada. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` |
| Espião do teste avulso 12x36 | **Diverge.** Repassa a chamada real sem dia julgado e exige 40 minutos de atraso. O aval exige pendência nesse cenário. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:30–42,47–58` · `app/ponto/motor_calculo_v2.py:2361–2362,2466–2467` · `x_aval.txt:1–2` |

**CCT — diverge.** Se a remoção do fallback deixar `None` chegar a `regua_para`, a validação levanta `TypeError`. No fechamento, a exceção é registrada e o colaborador é pulado, ou a falha é propagada como `RuntimeError`. Fora de CCT, a consulta com `None` usa `REGUA_LEGAL` e ainda pode calcular desconto. A condição do aval precisa ser aplicada antes de consultar a régua ou usar uma tolerância pronta. `app/ponto/motor_calculo_v2.py:2244–2253` · `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411` · `app/ponto/services/fechamento.py:1529–1537`

**4. Outras contradições no vivo.** `_julgar_pontualidade` também usa data civil para ler os marcos e ancorar os previstos de entrada e saída. Ainda no motor, a HE avulsa do 12x36 consulta a tolerância com `dia_par`, que aceita a mesma via civil quando falta `dia_jornada`. O repasse em `:2836` resolve a entrada desse caminho para o crédito do aberto, e os demais pontos continuam dependendo da origem do dia. `app/ponto/motor_calculo_v2.py:1033–1040,2291–2299,2334–2340,2433–2459,2836,3103–3106,3151–3154`

Ocorrência, impacto e visibilidade da pendência em produção [nao verificado].

## 12/12 08:51 · sessao 98aef78bd62a · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver o item (4) ao chat | onde: app/ponto/motor_calculo_v2.py:2250

**DIVERGE no item (4) do aval 2120.** O repasse de `_d_a` cabe na assinatura atual. A tolerância ainda pode decidir pela data civil, e a falta do dia do juiz ainda não gera uma pendência de pontualidade no motor. `x_aval.txt:1–2` · `app/ponto/motor_calculo_v2.py:2244–2253,2361–2365,2461–2467,2801–2806,2836,3018`

**1. Repasse de `_d_a`.** Em `:2801`, `_d_a` é a chave do período aberto. O laço pula `None` e seleciona os turnos do juiz com `t.data_turno == _d_a`. Em `:2836`, `calcular_periodo` ainda recebe só o par e os intervalos. A assinatura já aceita `dia_jornada=_d_a`. `app/ponto/motor_calculo_v2.py:2795–2806,2833–2836,3018`

**2. “Não sei” existente.** O motor já representa a **ausência do dia** com o `None` do segundo elemento de `_dia_do_turno_do_par`. Para sinalizar uma **recusa de pontualidade**, já existe `PeriodoCalculo.alertas`, usado quando falta informação para identificar a cabeça do turno. O caso específico de dia ausente ainda carece desse sinal: `aplicar_tolerancia` devolve dois números e recorre à data civil quando precisa buscar a régua. Na célula, `trabalha=None` e o veredito `indefinida` expressam dúvida sobre trabalho ou folga. A recusa explícita para a falta de `dia=` já existe no **calculador**, em `Rubricas.nao_decide`: `do_dia` registra o motivo e retira as duas rubricas. `app/ponto/motor_calculo_v2.py:212–213,248,1025–1040,2244–2253,2388–2393` · `app/escala/models.py:1696–1700,1764–1765` · `app/ponto/status_dia.py:128–134` · `app/ponto/calculador/regras.py:672–677,963–989`

**3. Todos os chamadores de `aplicar_tolerancia` na cópia.**

| Chamador | Conferência com o aval |
|---|---|
| `_julgar_pontualidade`, via Comercial e 12x36 com escala | **Diverge.** Os dois repasses omitem `dia_jornada`. Em `:2361–2362`, `[0]` de `_dia_do_turno_do_par` admite data civil. A régua já resolvida decide diretamente em `pontualidade_das_pontas` quando há pontas, ou entra pronta em `aplicar_tolerancia` em `:2466–2467`. Retirar `:2250` deixa ambos os ramos ativos. `app/ponto/motor_calculo_v2.py:1038–1040,2255,2361–2365,2461–2467,3601,3848–3859` |
| Zona 5 do Partido, herdada pelo Partido Noturno | **Coberto quando o dia vem do juiz. Diverge quando vem do fallback.** Passa `dia_jornada=dia` e a régua pronta. O mapa publicado que alimenta esse `dia` pode receber a data civil em `:2661`. `app/ponto/motor_calculo_v2.py:2661,2740–2742,3009,3238–3249,3316–3319,3364–3374,3862–3869` |
| `pontualidade_do_dia`, via `pontualidade_no_dia` e `do_dia` | **Coberto para dia julgado e para a recusa explícita de `do_dia`.** O método emprestado recebe `dia_jornada=dia`. A releitura por período pula e conta a chave ausente em `Censo.sem_dia`. Se o mapa já vier preenchido com data civil, esse caminho também a aceita. `app/ponto/calculador/regras.py:114,276–279,965–983` · `app/ponto/calculador/periodo.py:464–467,604–613,808–810` · `app/ponto/motor_calculo_v2.py:2661,2742,3009` |
| Duas chamadas diretas dos testes L-084 | **Cobertas.** Os testes preenchem o mapa do juiz antes da chamada. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` |
| Espião do teste 12x36 | **Diverge.** O espião repassa os argumentos da chamada avulsa, que roda sem dia julgado. O teste exige chamada e atraso de 40 minutos. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41–58` · `app/ponto/motor_calculo_v2.py:2361–2362,2466–2467,3848–3859` |

**CCT.** Se a única mudança for retirar o fallback de `:2250` e deixar `None` chegar à consulta, `regua_para` levanta `TypeError` em regime CCT. No fechamento, a falha é registrada e o colaborador é pulado, ou a falha sobe como `RuntimeError` com `propagar_falha=True`. Nos demais regimes, a régua legal ainda permite calcular desconto. A guarda de dia ausente precisa anteceder também o uso de tolerância já fornecida. `app/ponto/motor_calculo_v2.py:2244–2253` · `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411` · `app/ponto/services/fechamento.py:1529–1537`

**4. Outras leituras civis.** `_julgar_pontualidade` ainda busca e ancora marcos pela data da batida. A tolerância de HE também recebe um dia potencialmente civil no 12x36 avulso e nos agrupamentos mensais de Partido e Comercial. A retirada de `:2250` deixa essas leituras ativas. Nas consultas rastreadas, a régua passa por `tolerancia_no_motor` e `tolerancia_do_dia`. `app/ponto/motor_calculo_v2.py:2295–2296,2334–2337,2440–2459,2661,3105,3151–3154,3247–3249,3432–3436,3454–3460,3620–3626,3702–3708` · `app/ponto/tolerancia.py:24–30`

Identidade Git da árvore, ocorrência em produção e impacto para o operador [nao verificado].

## 12/12 08:51 · sessao 57632fbc16d7 · - · - · origem=Ronald (tmux)

**Crontab.** No anexo numerado a partir de `# GERADO`, o alarme está em `crontab.txt:6`, a Fábrica em `:7`, a sombra em `:11`, os dois crons de esmeril em `:85–86`, e despertador e ACORDA em `:107–108`. A cópia tem as mesmas 105 identidades de cron gerenciado na mesma ordem, usando em memória o horário da sombra fornecido. Retirar o RAW remove uma linha do render, que segue sem as duas entradas protegidas. O `install` sobrescreve o crontab todo e o render recebe do host somente a linha da sombra quando a marca se aplica. O diff do pouso deve preservar `:107–108`. `bin/crons.sh:23–40`, `app/config/crons.py:2008–2009`, `app/core/management/commands/crons.py:91–119`. O render puro da cópia recusa a sombra de 5188 s, com início calculado às 03:56 e piso 04:05. A marca vale até 12/12 inclusive. `app/config/crons_duracao.json:78`, `app/config/crons.py:259–277`, `app/core/tests/marca_cron15.py:30,63–65`.

**Selos.** Retirada do agendamento envolve RAW e papel `lavra`, `app/config/crons.py:313–314,2333–2336`. `FORA_DE_PIPELINE['lavrar_fabrica']` tem de acompanhar a permanência ou retirada do command segundo `app/chamados/tests/test_contract_crons.py:214–237`. O Tabuleiro cobra papel para cada cron em `app/core/tests/test_contract_tabuleiro.py:15–28`. A prova em memória confirmou igualdade antes/depois em `bloco_pipeline`, `bloco_tabuleiro`, `bloco_vigias` e `contadores_declarados`. O RAW fica fora do pipeline por ter apenas `raw`, e seu papel `lavra` fica fora das contagens desenhadas. `app/config/crons.py:102–109`, `app/core/management/commands/gerar_diagrama.py:164–172,242–268,376–408,903–924`, `app/core/tests/test_selo_diagrama_do_codigo.py:29–60`. `app/config/crons_duracao.json:29` é medição histórica preservada pelo mesclador e pode reaparecer durante a janela a partir de log antigo. `bin/crons_duracao.py:54–75,77–98`, `app/config/crons.py:2370,2386–2387`.

**Pasta bin/.** Os runners descobrem selos do host por `test_*.sh`, sem lista nominal. `bin/regua.sh:138`, `bin/suite_impacto_host.sh:5–23`. Os selos genéricos que varrem os scripts existentes são `bin/tests/test_parei_estaciona_so_a_obra.sh:432–434`, `test_grep_q_sem_sigpipe.sh:17–27`, `test_rm_com_guarda.sh:43–60`, `test_vigia_arvore_delega_no_relato.sh:65–72`, `test_trava_teste.sh:40–60,85`, `test_recursos_sourced.sh:38–44`, `test_artefato_de_estado.sh:45–48,80–90,99–139`, `test_montagem_vem_do_arvore_do_push.sh:35,48–65`, `test_fonte_unica_antes_do_uso.sh:54,74–75` e `test_ensaio_fora_do_postgres_de_prod.sh:65–73`. Nenhum exige alteração pela retirada dos alvos verificados. O selo de proporção inclui deleções e classifica como A ao achar arquivo de `bin/` fora da allowlist. `bin/selo_proporcao.py:110–119,151–174`.

**Comboio e Opus.** Interseção nominal zero entre os 20 candidatos, os arquivos da Fábrica e os ajustes concretos, e os caminhos protegidos em `universo.txt:23–76`. `bin/suite_impacto_host.sh` permanece protegido em `universo.txt:58`, `test_alarme_vigia_a_sessao.sh` em `:60` verifica o alarme no crontab em `:30–60`, e `test_furo_encadeado_ao_cartorio.sh` em `:71` lê `crons.py` somente para o encadeado do Cartório em `:30–43`. Os cinco censos, bases e selos do esmeril permanecem pelos comandos de `crontab.txt:85–86`, `bin/esmeril_familias.py:38` e `universo.txt:65–70`. `test_alarme_crontab.sh` em `universo.txt:59` está ausente na cópia, seu conteúdo fica [nao verificado].

Pelo wrapper, Opus em `app/config/crons.py`, eventual `CLAUDE.md:282` e `.claude/skills/relato-e-pendentes/SKILL.md:3,21–22`, e eventual `bin/tests/test_lei_akita.sh:444` por citar `commit_msg.sh`. Os hashes dessas linhas de CLAUDE/skill estão em `bin/tests/claude_md_linhas.ref:190,563,652,598` e são cobrados em `bin/tests/test_claude_md_regras_preservadas.sh:116–147`. Nenhum dos 20 alvos, `bin/hasner-fabricante.{timer,service}`, `bin/esteira.sh`, `bin/gerar_estado.py`, `bin/censo_registro.py` ou `app/docs/{RELATO,LAPIDES,MAPA,MAPA-JUIZES}.md` casa a restrição. `bin/codex_pergunta.sh:283–302,347–357`. Unit e timer têm dependência encadeada, mas ativação no host é [nao verificado]. `bin/hasner-fabricante.service:1,14–16`, `bin/hasner-fabricante.timer:7–12`. O aviso operacional ainda aponta a cura para o script em `bin/esteira.sh:74–82`. O ESTADO é artefato gerado, com seção em `bin/gerar_estado.py:192–211,347–349,403,422` e publicação em `bin/relato.sh:53,229`. O registro solicitado cabe em `app/docs/RELATO.md:1` e `app/docs/LAPIDES.md:977`.

## 12/12 08:49 · sessao c7469b5ef268 · - · - · origem=Ronald (tmux)

**A lavra da lâmpada e o seletor têm leitores vivos.** O aval preserva essas peças. Retire a seção do ESTADO separadamente. A retirada do executor requer resolver a unidade systemd e o diagnóstico que o recomenda. (limpeza_1_1212_0850.txt:1, app/api/views_mensageria.py:322–349, mensageria/nucleo/ferramentas.py:395, bin/censo_registro.py:27,43, bin/gerar_estado.py:192–211,347–349,403, bin/hasner-fabricante.service:14, bin/esteira.sh:81)

### Escrita e consumo da lâmpada

- O cron vivo `crontab.txt:7` chama `bin/fabrica_estado.py --lavrar`. O medidor lê `esteira.pausada` e `logs/vigia_esteira.estado` e chama o comando Django com JSON. O comando grava `fabricante_estado` e `pacotes_caidos` em `MetricaSnapshot`, por data, no escopo `frota`. (app/config/crons.py:313–314, bin/fabrica_estado.py:24–58,61–76, app/inteligencia/management/commands/lavrar_fabrica.py:21–22,44–64)
- A entrada `HAIKU-A-FABRICA` documenta `lavrar_fabrica` em `FORA_DE_PIPELINE`. A classificação `lavra` é do cron RAW. O JSON de duração tem a chave `fabrica_estado.py`. O selo B6.1 acusa command sem casa e entrada órfã. (app/config/crons.py:758–769,1170–1177,2333–2336, app/config/crons_duracao.json:29, app/chamados/tests/test_contract_crons.py:212–236)
- Leitor vivo. `/api/mensageria/fabrica/` chama a view. O cliente HTTP alimenta `como_esta_a_fabrica`, usado por `contexto_do_chat` nas duas portas de pergunta. A view retorna o snapshot mais recente com a data da medida. Sem atualizações, conserva a última medição datada. Sem snapshot de estado, retorna `desconhecido`. Sem snapshot de caídos, omite contagem, motivos e data. Sem rota ou se a view falhar, o copiloto recebe `desconhecido` com `core_indisponivel`. Apagar o command quebra também o import de suas constantes na view. A resposta em linguagem natural e as linhas atuais do banco são `[nao verificado]`. (app/config/urls.py:37, app/api/urls.py:22, app/api/views_mensageria.py:319–349, mensageria/nucleo/core_client.py:145–149,385–394, mensageria/config/urls.py:13–14, mensageria/nucleo/views.py:101–102,146–147, mensageria/nucleo/ferramentas.py:333–352,395, mensageria/nucleo/copiloto.py:379)
- Leitor vivo, seção em retirada expressa pelo aval. O timer do RELATO chama `relato.sh`, que gera e publica `ESTADO.md`. Apagar primeiro o medidor causa falha de import e interrompe a publicação. A alteração no gerador remove cálculo, título e argumento de interpolação juntos. (limpeza_1_1212_0850.txt:1, bin/hasner-relato.timer:6, bin/hasner-relato.service:15, bin/relato.sh:53,226–230, bin/gerar_estado.py:192–211,347–349,403)
- Teste vivo da lâmpada em `test_fabrica_ligada.py`, com cinco casos. `HAIKU-DENTES.md` e `PROMPT_GERADO.md` inventariam a ferramenta e só precisam ser regenerados se ela sair. O selo de decorador e o contrato de mensageria são genéricos. Dashboard web adicional ligado às chaves `[nao verificado]`. O painel de inteligência implementa KPIs próprios e o placar público do RELATO sai de `placar_grade.py`. (mensageria/nucleo/tests/test_fabrica_ligada.py:37,48,60,67,75, app/docs/HAIKU-DENTES.md:43, bin/gerar_haiku_dentes.py:147–170,249–260, bin/pre-push.sh:26, mensageria/nucleo/PROMPT_GERADO.md:80, mensageria/nucleo/management/commands/gerar_prompt_copiloto.py:29–49,79–85, mensageria/nucleo/tests/test_prompt_gerado.py:20–26, app/api/tests/test_selo_helper_nao_tem_decorador_de_view.py:55–61, app/api/tests/test_contract_mensageria_le_o_juiz.py:136–147, app/inteligencia/views.py:55–126, bin/relato.sh:90–114)

### Fontes e arquivos do host

| Arquivo | Escrita e leitura |
|---|---|
| `esteira.pausada` | `pausar.sh` lê, grava atomicamente e solta. O medidor sem flag relata `ligada`. `vigia_arvore.sh`, agendado, deixa de pausar por esse sinal. `trava.sh` libera essa guarda. O vigia pode voltar a alarmar `trava_a_vazia` e `sem_efeito` se também faltar pausa alternativa com dono. O CLI `esteira.sh` perde o motivo `PAUSADA`. `trava_a_vazia.sh` perde dono/saída e passa ao diagnóstico pelo log. `fabricante.sh` deixa de ser consumidor quando o executor sair. Preserve a fonte. (bin/pausar.sh:44–48,63,81–92, bin/artefatos_de_estado.txt:32, bin/fabrica_estado.py:26–39, app/config/crons.py:296, bin/vigia_arvore.sh:16, bin/trava.sh:41, app/core/esteira_vigia.py:476–494,522–536,588–589, bin/esteira.sh:62–66, bin/trava_a_vazia.sh:52–65, bin/fabricante.sh:49) |
| `logs/vigia_esteira.estado` | `passada` e `auto_revert` leem e gravam a memória do vigia. Sem ela, o vigia parte de `{}` e o medidor devolve zero caídos e mapa vazio. A cadeia declarada é timer → serviço → wrapper → `passada`. Preserve a fonte. (bin/hasner-esteira.timer:7, bin/hasner-esteira.service:15, bin/vigia_esteira.sh:11, app/core/esteira_vigia.py:46,559–566,769–773,813–816,1316,1340,1532,1649,1692, bin/fabrica_estado.py:44–58) |
| `logs/fabricante.log` | Escrita do executor e do serviço. `trava_a_vazia.sh` continua sendo chamado pelo PLACAR Code e imprimiria `horas_trava_A_vazia=?` sem o log. `alarme_sem_fatia.sh` perde apenas a razão auxiliar sem log, e sua chamada de rotina foi retirada em favor de `alarme_sessao_ociosa.py`. O CLI antigo ainda é chamado por seu selo e o selo do comboio protege a substituição. Preserve o log para o PLACAR. (bin/fabricante.sh:21,28–29,164,186, bin/hasner-fabricante.service:15–16, bin/trava_a_vazia.sh:21–35,52–65, bin/placar_code.sh:354–369, bin/alarme_sem_fatia.sh:36,91–96, bin/tests/test_alarme_conta_fato.sh:23, bin/tests/test_alarme_vigia_a_sessao.sh:30–58) |
| `logs/fabricante_usados.txt` | O executor cria e anexa os IDs. `fabricante_alvo.py` recua para conjunto vazio e perde a exclusão do histórico de sorteios. `esteira.sh` ainda lê e calcula `_livres`, que não participa do texto emitido. (bin/fabricante.sh:22,27,173, bin/fabricante_alvo.py:42–47, bin/esteira.sh:76–82) |
| `logs/fabricante_secas.txt`, `/tmp/fabricante.lock` | Contador lido e escrito pelo executor e trava adquirida pelo mesmo script. Consumidores da corrida morrem com o executor identificado. Existência e uso real atuais `[nao verificado]`. (bin/fabricante.sh:28,105–116) |
| `logs/fila_esteira.txt` | Escrita pelo executor e pela autocura do vigia. Leitura pelo seletor, controlador de vagas, vigia, integrador, placar de tickets e CLI da esteira. Sem fila, perdem a população explícita de pacotes. Preserve. (bin/fabricante.sh:90,179–186, app/core/esteira_vigia.py:43,1352,1483–1486,1531, bin/fabricante_alvo.py:122, bin/esteira_slots.sh:49, app/core/integrador_lote.py:533,574,604, app/core/placar_tickets.py:75, bin/esteira.sh:23) |
| `logs/fabrica_estado.log` | Redirecionamento do cron para saída e erro. Leitor específico `[nao verificado]`. (crontab.txt:7, app/config/crons.py:313–314) |

`pacotes_caidos=` também é uma saída da classificação de pacotes do diretório `.esteira/`. Seus leitores são `esteira_status.sh` e `refabricar.sh`, além do executor que sai. Sem essa saída o status perde a linha e `refabricar.sh` perde a contagem final. Frequência de uso dos CLIs `[nao verificado]`. (bin/esteira_classes.py:261–268, bin/esteira_status.sh:121–124, bin/refabricar.sh:75,79, bin/fabricante.sh:136)

### Retirada

1. Altere `bin/gerar_estado.py:192–211,347–349,403` e publique pelo fluxo do RELATO. Registre os leitores sobreviventes em `app/docs/RELATO.md:1` e a lápide em `app/docs/LAPIDES.md:1`. (limpeza_1_1212_0850.txt:1, bin/relato.sh:53,226–231)
2. Preserve `fabricante_alvo.py`. `censo_registro.py` importa `ja_commitadas` e `declarados`. O segundo import é obrigatório e derruba os valores de `itens_livres_por_familia` e `alvos_mortos` no PLACAR Code se o módulo sumir. Uma futura retirada do seletor pede migração prévia desses dois leitores e revisão dos selos `test_fabricante_seco.sh`, `test_fabricante_backlog.sh` e `test_fabricante_le_a_ordem.sh`. (bin/censo_registro.py:23–48,84–90, bin/placar_code.sh:333–338, bin/tests/test_fabricante_seco.sh:17,18,24,92, bin/tests/test_fabricante_backlog.sh:21,53,54, bin/tests/test_fabricante_le_a_ordem.sh:22,58,62)
3. Para retirar `fabricante.sh`, retire primeiro seu chamador `.service` e o timer associado, e retire a recomendação do comando no veredito da esteira. O aval declara o desligamento desde 26/09, registrado no histórico como timer `disabled`. A instalação e o estado atual de systemd são `[nao verificado]`. O prompt fica porque há três selos vivos, dois deles com contratos compartilhados. (limpeza_1_1212_0850.txt:1, app/docs/RELATO-ARQUIVO.md:9941, bin/hasner-fabricante.timer:8–9, bin/hasner-fabricante.service:14, bin/esteira.sh:76–82, bin/tests/test_lei_akita.sh:33,61, bin/tests/test_baixa_diferida_host.sh:34, bin/tests/test_smoke_lancadores.sh:17–50)
4. Preserve medidor, cron, comando, chaves e leitores do Haiku enquanto a lâmpada continuar no contexto. O requisito de crontab sem a fábrica fica bloqueado pelo leitor vivo com o desenho atual. Opus é necessário para edição futura de `app/config/crons.py` ou da Mensageria, fora das raízes permitidas pelo wrapper. (limpeza_1_1212_0850.txt:1, app/config/crons.py:313, app/inteligencia/management/commands/lavrar_fabrica.py:49–64, app/api/views_mensageria.py:322–349, mensageria/nucleo/ferramentas.py:395, bin/codex_pergunta.sh:283–290)

A trilha histórica aparece em `app/docs/TICKETS.md:610–611`, `app/docs/PROMPTS.md:33`, `app/docs/RELATO-ARQUIVO.md:9941–9977` e `app/docs/FILA.md:4`. As referências de orientação estão em `CLAUDE.md:94,282` e `.claude/skills/relato-e-pendentes/SKILL.md:3,21–22`. A regra viva de filtrar trilha histórica do fabricante dos pendentes é executada por `app/core/fila_pendentes.py:25–44`, com selo que testa o JSON dos pendentes em `app/core/tests/test_selo_pendentes_so_decisao.py:30–55`.

## 12/12 08:49 · sessao bc27c2b56da5 · - · - · origem=Ronald (tmux)

Item 1 concluído. A busca nominal por basename, stem e import na cópia não encontrou execução ou importação de nenhum dos 20 alvos. O anexo do crontab também não lista esses 20. Chamadores externos ou construídos em runtime ficam `[nao verificado]`. A cópia não contém metadados Git para confirmar o hash `[nao verificado]`.

| Alvo | Veredito e referências classificadas |
|---|---|
| `aplicar_o263_comp10.py` | **APAGA**. Fonte `bin/aplicar_o263_comp10.py:2`. |
| `censo_folha.py` | **APAGA**. Auto-uso `bin/censo_folha.py:2`. O stem também nomeia CSV em `bin/censo_folha.py:44`, citado como artefato em `app/docs/ARVORE-NAO-COMMITADA.md:296`. |
| `converter_baixa.py` | **APAGA**. Auto-uso `bin/converter_baixa.py:16`. Prosa `app/docs/RELATO-ARQUIVO.md:16435`. |
| `diff_o119_frota.py` | **APAGA**. Fonte `bin/diff_o119_frota.py:1`. |
| `diff_o124_frota.py` | **APAGA**. Auto-uso `bin/diff_o124_frota.py:75`. |
| `gate_cobranca.sh` | **APAGA pelo critério de chamador**, com efeito no artefato. Auto-uso `bin/gate_cobranca.sh:4`, `:5`, `:78`. O script é o escritor do bloco do TICKETS em `bin/gate_cobranca.sh:44`, `:70`, `:76`. A linha de proveniência `app/docs/TICKETS.md:2` e a string `app/core/gate_cobranca.py:95` descrevem esse gerador. `app/core/tests/test_gate_cobranca.py:13`, `:106`–`:115` importa o módulo Python e preserva o bloco, sem cobrar o script. Outras prosas em `app/docs/TICKETS.md:3`, `:1083`, `app/docs/BACKLOG.md:1759`, `app/docs/RELATO-ARQUIVO.md:1498`, `:1503`, `:32985`, `:47883`. |
| `gerar_mapa_juizes.py` | **APAGA pelo critério de chamador**, com efeito no contrato de atualização. Auto-uso e escrita em `bin/gerar_mapa_juizes.py:5`, `:66`. O MAPA exige geração em `app/docs/MAPA-JUIZES.md:3`–`:5` e o `bin/relato.sh:234` publica o arquivo existente, por `bin/hasner-relato.service:15`. O selo cobra famílias, juízes e marca de gerado em `bin/tests/test_mapa_juizes.sh:43`–`:53`, `:61`. Sem um gerador, as próximas mudanças em `JUIZES` ficam sem a via de atualização que a cópia instrui. Prosa em `app/docs/TICKETS.md:584`, `app/docs/PENDENTES_RONALD.json:502`, `app/docs/BACKLOG.md:1626`, `app/docs/RELATO-ARQUIVO.md:37631`, `:42810`. |
| `pista_lock.sh` | **APAGA**. Auto-uso `bin/pista_lock.sh:7`–`:9` e caminho `.pista_lock` em `:14`. Prosa `app/docs/RELATO.md:5375`, `app/docs/RELATO-ARQUIVO.md:39289`. |
| `r3_turno_aberto_alcanca.py` | **APAGA**. Fonte `bin/r3_turno_aberto_alcanca.py:2`. |
| `rejulgar_o118_col221.py` | **APAGA**. Prosa `app/docs/BACKLOG.md:2226`. |
| `relavrar_o118_col221.py` | **APAGA**. Fonte `bin/relavrar_o118_col221.py:1`. |
| `relavrar_o119_col221.py` | **APAGA**. Fonte `bin/relavrar_o119_col221.py:1`. |
| `relavrar_o120_col221_09.py` | **APAGA**. Fonte `bin/relavrar_o120_col221_09.py:1`. |
| `remedir_congelados_placar_e.py` | **APAGA**. Fonte `bin/remedir_congelados_placar_e.py:1`. |
| `restore_badge_linha_09_10.py` | **APAGA**. Lê a foto do snapshot também declarado para retirada, em `bin/restore_badge_linha_09_10.py:24`, `:26`. Prosa `app/docs/BACKLOG.md:2663`, `app/docs/RELATO-ARQUIVO.md:42716`, `:57740`. A última nomeia Opus em obra anterior. |
| `reverter_o122.sh` | **APAGA**. Cron antigo registrado como prosa em `app/docs/BACKLOG.md:1644`. Outras prosas `app/docs/RELATO-ARQUIVO.md:29625`, `:30246`. |
| `snapshot_badge_linha_09_10.py` | **APAGA**. A foto padrão v3 é escrita em `bin/snapshot_badge_linha_09_10.py:38`, `:39`, `:71`–`:72` e lida pelo restore coapagado em `bin/restore_badge_linha_09_10.py:24`, `:26`. |
| `snapshot_o118_col221.py` | **APAGA**. Fonte `bin/snapshot_o118_col221.py:1`, foto em `:13`, `:30`. |
| `txt_antes_badge_linha.py` | **APAGA**. Prosa `app/docs/RELATO-ARQUIVO.md:42685`, `:42718`, `:45091`. Escreve a foto JSON em `bin/txt_antes_badge_linha.py:80`–`:81`. |
| `suite_impacto_replay.py` | **APAGA**. O selo enumera e copia por glob, sem exigir o replay em `bin/tests/test_suite_impacto.py:94`–`:96`. A execução de teste aponta para `suite_impacto.py` em `:125`–`:129`. O replay próprio é consumidor desse módulo em `bin/suite_impacto_replay.py:10`. Prosa abreviada com expansão de nomes em `app/docs/RELATO-ARQUIVO.md:58954`. O replay lê `app/chamados/models.py` do objeto Git e imprime patch em `bin/suite_impacto_replay.py:30`, `:32`, `:45`–`:46`; o arquivo do comboio fica intocado, `universo.txt:23`. |

Nenhuma referência nominal de lista fechada, allowlist ou `.ref` exige um dos 20. O seletor trata qualquer diff em `bin/` como motivo para suite inteira em `bin/suite_impacto.py:93`–`:100`. O host do comboio só enumera `bin/tests/test_*.sh` em `bin/suite_impacto_host.sh:7`–`:17`, `universo.txt:58`. A busca genérica de `bin/` em `bin/tests/test_vigia_arvore_delega_no_relato.sh:65`–`:72` conta infrações, e `bin/tests/test_artefato_de_estado.sh:110`–`:139` só exige existência das entradas da sua allowlist. Esses trechos dispensam mudanças para a retirada dos 20.

Se houver edição autorizada do texto sobre a fabricante, as linhas `CLAUDE.md:94`, `:282` correspondem aos hashes em `bin/tests/claude_md_linhas.ref:522`, `:190`. As linhas `.claude/skills/relato-e-pendentes/SKILL.md:3`, `:21`, `:22` correspondem aos hashes `bin/tests/claude_md_linhas.ref:563`, `:652`, `:598`. O wrapper bloqueia esses caminhos em `bin/codex_pergunta.sh:285`–`:286` e a cláusula os reserva a Opus em `CLAUDE.md:284`–`:291`. Reproduzi somente a comparação de leitura do selo, sem executar a suíte. A função compara hashes de linhas com newline e sem indentação de IFS, enquanto a referência desta cópia coincide integralmente com o hash das linhas sem newline e com indentação preservada. São 847 referências sem correspondência pelo algoritmo efetivo de `bin/tests/test_claude_md_regras_preservadas.sh:122`–`:128`. Prod `[nao verificado]`.

## 12/12 08:49 · sessao c366c2c10104 · SELO-SO-QUANDO-MUDA-1212-0840 · verificador · origem=Code

RESUMO: achado | proximo: provar a base da obra e exigir identidade Git limpa antes de dispensar a bateria | onde: bin/suite_impacto.py:187

**1. Código da cópia.** Sim. Toda `--volta` sem motivo que chega ao seletor pede a bateria com `host=True`, independentemente do diff. Contei 136 arquivos regulares no glob `bin/tests/test_*.sh`. A execução é serial, com `timeout --foreground -k 5 300` por selo, e para no primeiro vermelho. O `test_disjuntor.sh` tem duas chamadas na volta intermediária: a avulsa na linha **35** e a da bateria, se ela chegar ao selo. A linha **36** só imprime o resultado da chamada avulsa. `bin/suite.sh:256–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:267–282`, `bin/suite_impacto_host.sh:7–23`, `bin/volta_intermediaria.sh:34–42`.

**2. Lei viva.** O TRAVA de 11/11 manda recorte da obra, vizinhos e selos globais na volta, com inteira por motivo no pre-opus e no pouso. O `CLAUDE.md` atribui ao 0032 a restauração do rito e registra “Nao nasce script novo nem muda a volta: so se usa”. O aval 0840 autoriza uma alteração específica desse rito: condicionar a bateria aos quatro caminhos e retirar a chamada avulsa. Essa leitura também resolve, nesse ponto, o “pular selos de host” proibido no contrato de 04/12. Continuam exigidos todos os selos quando a bateria se aplica, a inteira de certificação e o pouso próprio do instrumento. `app/docs/PROMPTS.md:2087`, `CLAUDE.md:146–149`, `.claude/skills/suite-e-pistas/SKILL.md:20–26`, `app/docs/PROMPTS.md:3471`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:131`, `selo_so_quando_muda_1212_0840.txt:1` (anexo fornecido).

O texto integral do 0032, o TETO-HOST-1212-0715 e o ESCOPO 0820 ficam [nao verificado]. O `CORTES.md` é gerado do registro de cortes. A cópia comprova **uma chamada da bateria** no pouso pelo wrapper, antes da suite da própria candidata. O comando direto `suite.sh --dir … --motivo "pouso …"` tem zero chamadas internas à bateria. Qual porta a sessão usou na madrugada e quantas baterias rodaram no pouso real ficam [nao verificado]. `app/docs/CORTES.md:3–7`, `bin/volta_intermediaria.sh:40–51`, `bin/suite.sh:255–274`, `bin/suite.sh:813–827`.

**3. Contraexemplos do desenho.**

- **Cópia suja ou arquivo novo.** Uma edição local em `bin/` fica fora de `base..HEAD`. Hoje, identidade inválida vira `INTEIRA` com `head=None`. Só trocar `host=True` por um booleano deixaria esse caminho devolver sucesso do seletor sem bateria. A checagem de identidade precisa ser obrigatória mesmo sem mapa e antes de aceitar a dispensa. O status atual vê arquivos novos comuns, mas um arquivo novo ignorado em `.claude/` escapa também do status. A guarda precisa cobrir ignorados relevantes nos caminhos do aval. `bin/suite_impacto.py:187–212`, `bin/suite_impacto.py:272–290`, `.gitignore:66`.
- **Base errada ou candidata trocada.** Uma base válida já posterior à mudança em `bin/` pode mostrar só `app/` no diff, mesmo sendo ancestral. A base tem de ser a registrada para a obra. Use o mesmo HEAD verificado para calcular o diff e conferir a identidade na entrega à suite, pois a rota volta a ler o HEAD. Conte origem e destino dos renomes. Falha no Git que decide o escopo deve sair com erro pela porta de `--volta`. O SHA do mapa continua servindo à seleção Django, inclusive à queda conservadora para inteira. `bin/volta_intermediaria.sh:18–25`, `bin/suite_impacto.py:74–82`, `bin/suite_impacto.py:199–217`, `bin/suite.sh:271–277`, `bin/suite.sh:559–562`, `bin/tests/test_suite_impacto.py:746–765`.

**4. Censo na cópia.**

| Papel | Leitores e escritores |
|---|---|
| Base, decisão e execução | O chamador fornece `<base>`. O wrapper a lê e repassa. `suite.sh` consome a decisão e encaminha falhas. `vizinhos_da_volta.py` aciona o seletor, que lê o mapa e os contratos globais. O gravador do mapa é `suite_impacto_mapa.py`. `bin/volta_intermediaria.sh:18–25`, `bin/volta_intermediaria.sh:39–50`, `bin/suite.sh:255–284`, `bin/vizinhos_da_volta.py:27–40`, `bin/vizinhos_da_volta.py:136`, `bin/suite_impacto.py:256–290`, `bin/suite_impacto_mapa.py:437–445`. |
| Host, saídas e consumidores | O wrapper e `suite.sh --volta --motivo` chamam o executor de host diretamente nas rotas finais. A régua tem seu próprio glob. O wrapper escreve `.log`, `.porque` e `.fim`; a sessão é a leitora registrada, e o tempo vai ao RELATO. `bin/volta_intermediaria.sh:34–73`, `bin/suite.sh:266–273`, `bin/regua.sh:134–145`, `app/docs/RELATO.md:3258–3261`, `CLAUDE.md:148`. |
| Selos e lei escrita | `test_suite_impacto.py` hoje exige host no recorte e procura literalmente `disj_rc=$?`; o selo de rc fixa a linha com `disj_rc`. `test_suite_motivo.sh` e `test_suite_rota_pista.sh` cobrem guarda e rota. O rito está no `CLAUDE.md` e na skill `suite-e-pistas`. O selo de preservação lê ambos e grava a referência de linhas em modo explícito. Pela cláusula pétrea, a edição desses textos cabe ao opus. `bin/tests/test_suite_impacto.sh:4`, `bin/tests/test_suite_impacto.py:662–700`, `bin/tests/test_suite_impacto.py:772–808`, `bin/tests/test_volta_intermediaria_rc.sh:23–46`, `bin/tests/test_suite_motivo.sh:109–113`, `bin/tests/test_suite_rota_pista.sh:249–252`, `CLAUDE.md:146–149`, `.claude/skills/suite-e-pistas/SKILL.md:20–26`, `bin/tests/test_claude_md_regras_preservadas.sh:116–147`, `CLAUDE.md:284–293`. |

O aceite da PAR sem host, o tempo antes × depois, a volta com `bin/` tocado e o hash Git da cópia ficam [nao verificado]. O código já fornece `tempo_s` no rodapé da volta. `bin/volta_intermediaria.sh:68–73`.

## 12/12 08:46 · sessao eea282e51429 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde 0 | proximo: construir c5 na copia e pousar depois do comboio | onde: app/ponto/motor_calculo_v2.py:2836

**Veredito: CONFERE — item (4) do BLOCO-CONFERIDO-1012-2110.** O novo aval manda retirar expressamente o default civil que motivou a divergência anterior. A correção é possível com os juízes existentes. `x_aval.txt:1` · `x_confere_c5_r.md:3` · `app/ponto/motor_calculo_v2.py:2249–2250,2801–2806,2836`

## 1. Repasse de `_d_a`

**Sim, sem nova derivação.**

- O motor publica `data_jornada` por período. `app/ponto/motor_calculo_v2.py:2740–2742`
- Os abertos são agrupados pelo dia publicado. O laço recebe `_d_a`, descarta `None` e seleciona exclusivamente turnos do juiz com `t.data_turno == _d_a`. `app/ponto/motor_calculo_v2.py:2795–2806`
- Os pares creditados saem desses turnos, mas a chamada omite o argumento disponível. `app/ponto/motor_calculo_v2.py:2817–2836`
- Todas as implementações pertinentes já aceitam `dia_jornada`. `app/ponto/motor_calculo_v2.py:3018,3042,3186,3501,3834,3848`

A chamada de `:2836` pode receber diretamente `dia_jornada=_d_a`. `app/ponto/motor_calculo_v2.py:2801–2806,2836`

## 2. Fallback civil e ausência do dia

O trecho vivo é este. `app/ponto/motor_calculo_v2.py:2249–2250`

```python
dia = dia_jornada or (getattr(self, '_dia_turno_juiz_calc', None) or {}).get(localizar(entrada))
tolerancia = tolerancia_no_motor(self, dia or localizar(referencia).date())
```

A linha 2249 consulta o argumento ou o mapa do juiz. **O default proibido está na linha 2250**, em `or localizar(referencia).date()`. `app/ponto/motor_calculo_v2.py:2244–2250`

### O que sobra retirando exclusivamente esse default

| Condição | Comportamento resultante | Evidência |
|---|---|---|
| Dia ausente, tolerância não fornecida, regime CCT | **Erro visível (`TypeError`)**. `regua_para` exige `date` e rejeita `None`. | `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–405` |
| Dia ausente, tolerância não fornecida, regime diferente de CCT ou sem colaborador | O próprio juiz seleciona `REGUA_LEGAL`. A pontualidade continua sendo calculada e pode haver desconto. | `app/core/regua_cct.py:401–411` · `app/ponto/motor_calculo_v2.py:2251–2253` |
| Tolerância já fornecida | A consulta de `:2250` é dispensada. | `app/ponto/motor_calculo_v2.py:2247–2253` |
| L-084 acionada ou ausência completa de referência | Retorno antecipado `(0.0, 0.0)`, independentemente da retirada do fallback. | `app/ponto/motor_calculo_v2.py:2226–2246` |

**Coerente sem lei nova:** preservar essas respostas existentes e deixar a ausência chegar ao juiz competente. Criar um retorno genérico de desconto zero por falta de dia introduziria uma decisão que o aval não concedeu. O próprio calculador já distingue ausência de decisão de valor zero. `x_aval.txt:1` · `app/core/regua_cct.py:318–321,401–411` · `app/ponto/calculador/regras.py:963–983`

### Censo completo dos chamadores

Foram identificadas três chamadas diretas de produção e duas chamadas diretas em testes, além do espião de teste. `app/ponto/motor_calculo_v2.py:2466,3370` · `app/ponto/calculador/regras.py:276` · `app/ponto/tests/test_l084_acusa_com_dia.py:27,37` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:50–55`

| Chamador | Passa o dia julgado? | Passa tolerância? |
|---|---|---|
| `_julgar_pontualidade` — `app/ponto/motor_calculo_v2.py:2466–2467` | **Não.** Recupera o dia anteriormente por uma via que admite data civil. `app/ponto/motor_calculo_v2.py:1038–1040,2361–2365` | Sim |
| `MotorTurnoPartido.calcular_mes`, Zona 5 — `app/ponto/motor_calculo_v2.py:3370–3372` | **Sim**, `dia_jornada=dia`, pelo mapa publicado. `app/ponto/motor_calculo_v2.py:3238,3247–3249,3316–3319` | Sim |
| `pontualidade_do_dia` — `app/ponto/calculador/regras.py:276–279` | **Sim**, `dia_jornada=dia`. Empresta diretamente o método do motor. `app/ponto/calculador/regras.py:114,177,223` | Sim |
| Teste L-084 — `app/ponto/tests/test_l084_acusa_com_dia.py:25–27` | Sem argumento explícito, com mapa do juiz preenchido. | Não |
| Teste de uma ponta distante — `app/ponto/tests/test_l084_acusa_com_dia.py:35–37` | Sem argumento explícito, com mapa do juiz preenchido. | Não |
| Espião do 12x36 — `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:50–56` | Apenas encaminha `*a, **k` ao método original. | Encaminha |

**Consequência importante:** retirar somente o fallback de `:2250` não corrige a alimentação dos três chamadores de produção, pois todos já entregam a tolerância calculada. O ponto efetivo de correção da pontualidade está também em `:2361–2365`. `app/ponto/motor_calculo_v2.py:2247–2250,2361–2365,2466–2467,3364–3372` · `app/ponto/calculador/regras.py:223,276–279`

## 3. Contradições com o aval

**Nenhuma contradição impeditiva identificada no item (4).** Há três cuidados para o construtor cumprir integralmente os Proibidos. `x_aval.txt:1`

1. **A ausência da chave ainda pode virar data civil antes da tolerância.** Isso ocorre no adaptador `:1040` e na publicação mensal `:2661`. O segundo elemento da tupla do adaptador já distingue a resposta efetiva do juiz. `app/ponto/motor_calculo_v2.py:1025–1040,2661–2689`
2. **O relato L-084 ignora o dia explícito.** A linha 2235 relê exclusivamente o mapa pela entrada, inclusive quando o Partido já entregou `dia_jornada`. `app/ponto/motor_calculo_v2.py:2230–2235,3370–3372`
3. **Os avulsos existem.** Os testes do Comercial e do 12x36 chamam `calcular_periodo` sem dia explícito. Devem ser considerados na verificação da correção, sem introduzir default civil para satisfazê-los. `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54–69` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41–75`

## 4. Arquivos e linhas para o construtor

### Produção — `app/ponto/motor_calculo_v2.py`

| Linhas | Intervenção |
|---|---|
| `app/ponto/motor_calculo_v2.py:1038–1040,2661–2689` | Preservar a distinção entre dia julgado e ausência de resposta, sem introduzir default civil no caminho corrigido. |
| `app/ponto/motor_calculo_v2.py:2235` | Consumir o dia julgado no relato L-084. |
| `app/ponto/motor_calculo_v2.py:2249–2250` | Retirar o fallback civil. |
| `app/ponto/motor_calculo_v2.py:2255,3601,3859` | Transportar `dia_jornada` pelos dois chamadores de `_julgar_pontualidade`. |
| `app/ponto/motor_calculo_v2.py:2296,2335–2337,2361–2365` | Usar o dia julgado na célula, no marco de entrada e na tolerância. |
| `app/ponto/motor_calculo_v2.py:2433–2458` | Ancorar a saída no dia julgado, reutilizando a autoridade existente de cruzamento. `app/ponto/janela_he.py:41–61` |
| `app/ponto/motor_calculo_v2.py:2461–2467` | Entregar o mesmo dia às pontas e a `aplicar_tolerancia`. |
| `app/ponto/motor_calculo_v2.py:2836` | Passar `dia_jornada=_d_a`. |

### Testes indicados para cobertura [nao verificado]

- `app/ponto/tests/test_tolerancia_pelo_cadastro.py:17–75` — CCT, ausência de dia e jornada que cruza.
- `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` — precedência do dia julgado no relato.
- `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–75` — repasse e avulsos.
- `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54–76` — repasse no Comercial.

Não identifiquei necessidade de alterar os juízes de tolerância ou criar constante para cumprir o item (4). `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:401–411` · `x_aval.txt:1`

O pouso continua condicionado ao fim do comboio. Estado efetivo do comboio, resultado da suíte, impacto em produção e integridade da competência guardada após a futura alteração [nao verificado]. `x_aval.txt:1` · `x_confere_c5_x_leis.txt:5` [nao verificado]

**VEREDITO FINAL: CONFERE — item (4), sem bloqueio de lei.** `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2249–2250,2801–2806,2836`

## 12/12 08:44 · sessao 08b01e95b14a · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat pelo item (4) | onde: app/ponto/motor_calculo_v2.py:2249-2250

**Veredito: DIVERGE no item (4).** Não gravei nem alterei `r.md`: a regra da tarefa é somente leitura.

1. O laço obtém `_d_a` como dia julgado e seleciona com ele os turnos do juiz (`app/ponto/motor_calculo_v2.py:2801-2805`). Mas a chamada em `:2836` não passa esse dia. Embora `calcular_periodo` aceite `dia_jornada` (`app/ponto/motor_calculo_v2.py:3501`), o argumento é omitido nessa chamada. Portanto, o aval diz que recebe o dia; o vivo não confirma isso (`x_aval.txt:1`; `app/ponto/motor_calculo_v2.py:2801-2805,2836,3501`).

2. O fallback civil está em `aplicar_tolerancia`: se `dia_jornada` e a consulta ao mapa do juiz não fornecerem dia, usa `localizar(referencia).date()` (`app/ponto/motor_calculo_v2.py:2247-2250`). Retirá-lo sem tratar o dia ausente faria `tolerancia_no_motor` receber `None`; para vínculo CCT, `regua_para` exige um `date` e levanta `TypeError`. Isso seria erro visível, não ausência silenciosa de desconto (`app/ponto/tolerancia.py:24-30`; `app/core/regua_cct.py:318-321`). O aval proíbe o default fora do juiz; **o modo coerente sem inventar regra nova é falhar explicitamente quando falta o dia julgado**, em vez de escolher data civil (`x_aval.txt:1`; `app/core/regua_cct.py:318-321`).

   Chamadas diretas no motor:

   - `:2466-2467`, dentro de `_julgar_pontualidade`: passa uma tolerância já calculada, mas omite `dia_jornada`. O método obtém `dia_pontualidade` do juiz antes disso (`:2361-2362`), então o dia já existe e poderia ser encaminhado (`app/ponto/motor_calculo_v2.py:2361-2362,2461-2467`).
   - `:3370-3372`: passa `dia_jornada=dia`, já associado ao período pelo cálculo (`app/ponto/motor_calculo_v2.py:3364-3372`).

   Há também uma chamada através de `_ctx` no calculador, que passa `dia_jornada=dia`; é uma terceira ocorrência no código da cópia, fora do motor (`app/ponto/calculador/regras.py:276-279`). No fluxo do aberto, a chamada a `calcular_periodo` em `:2836` também omite o dia, apesar de `_d_a` estar disponível (`app/ponto/motor_calculo_v2.py:2801,2836`).

3. Contradições com o aval relevantes ao item (4): além de `:2836` não repassar `_d_a`, o fallback civil continua presente em `:2250`. Ambos divergem da regra expressa no aval (`x_aval.txt:1`; `app/ponto/motor_calculo_v2.py:2247-2250,2836`). As outras partes do aval não foram conferidas contra o vivo (`[nao verificado]`).

## 12/12 08:43 · sessao 25a741fb2371 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: voltar ao chat pelo default civil | onde: app/ponto/motor_calculo_v2.py:2250

**Veredito: DIVERGE no item (4).** O aval fornecido proíbe default fora do juiz e determina retirar o fallback para data civil; o vivo ainda o contém em [motor_calculo_v2.py:2249](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2249) e [motor_calculo_v2.py:2250](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2250). O literal do aval foi fornecido no enunciado; arquivo local do anexo [nao verificado].

1. **Repasse em `:2836`: sim.** `_d_a` já está disponível no laço, os dias `None` são ignorados e os turnos são selecionados por `t.data_turno == _d_a`; a chamada pode receber `dia_jornada=_d_a` sem nova derivação. [motor_calculo_v2.py:2801](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2801) · [motor_calculo_v2.py:2836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2836) · [motor_calculo_v2.py:3018](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3018). O dia publicado pode, porém, já ter recebido fallback civil quando falta chave no mapa; portanto, sua origem no juiz não está garantida em todos os casos. [motor_calculo_v2.py:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661)

2. **Retirar só a expressão civil não define um comportamento único de ausência.** Se `dia` for `None` e não houver tolerância fornecida, `tolerancia_no_motor` repassa `None`; para regime CCT, `regua_para` lança `TypeError` visível. Para outros regimes, a função usa `REGUA_LEGAL` e pode calcular desconto. Se já houver `tolerancia`, esse trecho nem é executado; a L-084 e a ausência de referência também podem retornar `(0, 0)` antes dele. [motor_calculo_v2.py:2226](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2226) · [motor_calculo_v2.py:2244](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2244) · [tolerancia.py:24](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tolerancia.py:24) · [regua_cct.py:318](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/core/regua_cct.py:318) · [regua_cct.py:401](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/core/regua_cct.py:401)

   Deixar a ausência **visível**, sem escolher outra data, é coerente com o proibido fornecido; concluir que deve haver desconto zero em toda ausência, ou que a exceção atual já resolve todos os caminhos, seria [nao verificado]. Há precedente de não decidir pontualidade sem dia no calculador. [regras.py:963](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:963)

   Chamadores executáveis encontrados:

   | Chamador | Passa dia? |
   |---|---|
   | [_julgar_pontualidade, motor:2466](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2466) | **Não.** Passa tolerância; antes, obtém `dia_pontualidade` por função que admite fallback civil. [motor:2361](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2361) · [motor:1040](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:1040) |
   | [Partido, motor:3370](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3370) | **Sim**, passa `dia_jornada=dia` do agrupamento publicado; origem exclusivamente no juiz em todos os casos [nao verificado]. [motor:3316](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3316) |
   | [Calculador, regras.py:276](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:276) | **Sim**, repassa o parâmetro `dia`; origem exclusivamente no juiz em todos os caminhos [nao verificado]. |
   | [Teste L-084:27](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_l084_acusa_com_dia.py:27) e [teste L-084:37](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_l084_acusa_com_dia.py:37) | **Não** passam argumento de dia; ambos preparam o mapa do juiz para a entrada. |

3. Além do fallback de `:2250`, o vivo também tem degradações civis em [motor_calculo_v2.py:1040](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:1040) e [motor_calculo_v2.py:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661), relevantes à proibição fornecida de default fora do juiz. A acusação L-084 também lê o mapa em vez de consumir o `dia_jornada` explícito. [motor_calculo_v2.py:2235](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2235)

A conferência foi somente de leitura; nenhum arquivo foi criado ou alterado. [nao verificado]

## 12/12 08:42 · sessao 2dfb621621e9 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat com a divergencia do item (4) | onde: app/ponto/motor_calculo_v2.py:2250

### 1. Repasse do dia ao crédito do turno aberto

**Sim.** `_d_a` já está disponível no laço de `:2801`, vem do dia publicado para o período aberto e é confirmado pelo filtro `t.data_turno == _d_a` em `:2805`. A chamada de `:2836` pode receber `dia_jornada=_d_a` diretamente. `calcular_periodo` já aceita esse argumento e o mensal já o usa em `:2740–2742`. `app/ponto/motor_calculo_v2.py:2740–2742,2795–2806,2833–2836,3018,3042,3186,3501,3834–3837,3848–3849`

### 2. Fallback e chamadores

**O fallback civil está em `:2250`.** Quando `tolerancia` não veio pronta, `:2249` tenta `dia_jornada` e depois o mapa do juiz. Se ambos faltam, `:2250` usa `localizar(referencia).date()`. A `referencia` é o primeiro valor disponível entre entrada prevista, entrada real, saída prevista e saída real. `app/ponto/motor_calculo_v2.py:2244–2253`

**A remoção literal do fallback não produz um único comportamento.** Se o ramo chegar à régua com `dia=None`, em CCT `regua_para` levanta `TypeError`. Nos demais regimes, a própria autoridade retorna `REGUA_LEGAL` e a função ainda pode calcular desconto. Régua recebida pronta pula essa consulta. A saída antecipada da L-084 e o caso sem `referencia` já retornam `(0.0, 0.0)` antes dela. Visibilidade da exceção ao operador em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:2226–2253` · `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411`

**Sem lei nova, a saída coerente quando falta o dia necessário ao juízo é declarar a pontualidade não apurada e deixar o motivo visível, sem lançar desconto por esse cálculo.** O calculador já tem esse precedente: registra a falta de `dia` e retira as duas rubricas do resultado. Um `(0, 0)` silencioso confundiria a falta de resposta com a tolerância concedida, que já usa a mesma tupla. O item (4) manda retirar o fallback e deixa em aberto se a ausência deve interromper a operação. `app/ponto/calculador/regras.py:963–983` · `app/ponto/motor_calculo_v2.py:2251–2253` · `x_aval.txt:1` (anexo)

| Chamador | Já passa o dia julgado? |
|---|---|
| `_julgar_pontualidade`, no Comercial e no 12x36 com escala | **Não.** Os dois descartam `dia_jornada` ao chamar o método compartilhado. O método resolve a régua por outra leitura e passa só `tolerancia=` no ramo sem pontas. `app/ponto/motor_calculo_v2.py:2255,2360–2365,2461–2467,3501,3601,3848–3859` |
| Zona 5 do Partido, também herdada pelo Partido Noturno | **Passa o dia publicado** em `dia_jornada=dia`, com a régua pronta. A origem desse dia ainda admite data civil se faltar chave do juiz. `app/ponto/motor_calculo_v2.py:2661–2689,3009,3238–3249,3315–3319,3364–3372,3862–3869` |
| `pontualidade_do_dia`, no calculador, pelo alias `_ContextoPontualidade` | **Repassa o `dia` recebido** em `dia_jornada=dia`, com a régua pronta. A chamada não valida a origem do dia. `app/ponto/calculador/regras.py:112–115,177–178,223,276–279,965–969` · `app/ponto/calculador/periodo.py:464–466` |
| Testes da L-084, duas chamadas diretas | **Não por argumento.** Os dois preenchem o mapa do juiz com `DIA`. `app/ponto/tests/test_l084_acusa_com_dia.py:22–37` |
| Espião do teste 12x36 | **Não.** Repassa os argumentos recebidos de `_julgar_pontualidade`, que já chama com a régua pronta e sem `dia_jornada`. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–56` · `app/ponto/motor_calculo_v2.py:2466–2467` |

### 3. Contradições com o aval

Além do fallback direto, `_julgar_pontualidade` tem uma rota que o contorna. Em `:2361`, lê o primeiro elemento de `_dia_do_turno_do_par`, que cai na data civil em `:1040`. Usa esse dia para resolver a tolerância em `:2362` e entrega a régua pronta em `:2467`. A célula e os marcos também ainda recorrem a datas civis. No relato L-084, `:2235` relê o mapa pela entrada e ignora o dia explícito que o Partido e o calculador já passam. `app/ponto/motor_calculo_v2.py:1038–1040,2230–2243,2295–2296,2334–2336,2360–2365,2440–2458,2461–2467,3370–3372` · `app/ponto/calculador/regras.py:276–279`

**Veredito final: DIVERGE no item (4) e no proibido de default fora do juiz.** O repasse de `_d_a` é viável, mas o default civil segue ativo em `:2250` e na rota de `:2361`. Pelo aval, o próximo passo é voltar ao chat sem executar. O pouso pós-comboio é uma condição do aval. Seu cumprimento e o efeito em produção ficam [nao verificado]. `x_aval.txt:1` (anexo) · `app/ponto/motor_calculo_v2.py:1040,2247–2250,2360–2365,2801–2805,2836`

## 12/12 08:41 · sessao ee002f148bd5 · SELOS-GRAVAM-NA-RAIZ · leitura · origem=Code

RESUMO: vermelho | proximo: aplicar a L-111 aos órfãos novos, tratar o contador de PK pelo motivo registrado e corrigir os dois falsos escritores | onde: app/docs/LEIS.md:137

Os censos Python, rodados diretamente na cópia e em modo de leitura, reproduziram as quatro contagens vermelhas do anexo. O literal de teto **13 → 12** passou. A fase `MORDE` mede os casos plantados pelos selos. As referências a `logs.md` abaixo contam a partir da primeira linha do anexo. O vínculo com o diff da obra e as chamadas feitas no ambiente de produção ficam como [nao verificado]. `logs.md:1`, `logs.md:11`, `logs.md:16`, `logs.md:33`, `logs.md:42`, `bin/tests/test_esmeril_celula_censo.sh:52`, `bin/tests/test_esmeril_chamado_censo.sh:65`, `bin/tests/test_esmeril_turno_censo.sh:85`.

### Célula e turno

- **Célula 6 → 7.** Entraram `_dia_encerrado_puro` e `contador_pk_multipla_reivindicacao`. Saiu `minutos_previstos_periodo`, com lápide e retirada dos testes que o sustentavam. `fila_de_orfas` e `sequencia_relogio_x_jornada` já estavam na base. O `diff` compara a linha inteira, inclusive o número da linha, por isso as duas reaparecem com `>`. `logs.md:5`, `bin/esmeril_celula_censo_de_hoje.txt:20`, `bin/esmeril_celula_censo_de_hoje.txt:26`, `bin/esmeril_celula_censo_de_hoje.txt:38`, `app/escala/utils.py:2287`, `bin/tests/test_esmeril_celula_censo.sh:43`.
- **Turno 3 → 5.** Entraram os mesmos dois sítios. Os três da base continuam sendo `calibrar_ancora_se_aplicavel`, `pausas_de_celulas` e `sequencia_relogio_x_jornada`. `logs.md:37`, `bin/esmeril_turno_censo_de_hoje.txt:8`, `bin/esmeril_turno_censo_de_hoje.txt:14`, `bin/esmeril_turno_censo_de_hoje.txt:20`.

**`_dia_encerrado_puro`** — **Produção na cópia:** zero chamadores encontrados. A docstring diz que a janela o lê, mas `_dias_encerrados_puro` chama `_dia_encerrado_motivo_puro` diretamente. **Teste:** o nome aparece na docstring do selo C1. Os casos exercitam `dia_encerrado`, `dia_encerrado_motivo` e `dias_encerrados`. **Destino:** apagar com lápide. Nenhum teste cai pela retirada do wrapper; a docstring do teste merece correção. O relato atribui a criação à CASA-CHAMADO-C1 de 25/10. Hash introdutor [nao verificado]. `app/ponto/turnos.py:2078`, `app/ponto/turnos.py:2148`, `app/ponto/tests/test_c1_dias_encerrados.py:4`, `app/ponto/tests/test_c1_dias_encerrados.py:28`, `app/ponto/tests/test_c1_dias_encerrados.py:60`, `app/docs/LEIS.md:137`, `app/docs/RELATO-ARQUIVO.md:50336`.

**`contador_pk_multipla_reivindicacao`** — **Produção na cópia:** zero chamadores encontrados. **Teste:** `test_rf4_1_dupla_reivindicacao_preserva_os_turnos` carrega `ponto.turnos` por `import_module`, pega o atributo como `contador` e chama duas vezes. **Destino:** o relato da F4 registra guardar a medida, com esperado zero e zero medido na sonda histórica. Esse é o motivo concreto para declarar a retenção. Aval para declarar o módulo inteiro no selo **turno** [nao verificado]. Se prevalecer a baixa pela L-111, caem as duas asserções do contador. O mesmo teste ainda verifica os turnos publicados. Commit introdutor [nao verificado]. `app/ponto/turnos.py:1882`, `app/ponto/tests/test_juiz_unico_eventos.py:162`, `app/ponto/tests/test_juiz_unico_eventos.py:303`, `app/ponto/tests/test_juiz_unico_eventos.py:307`, `app/docs/RELATO.md:4399`, `app/docs/RELATO.md:4294`, `bin/esmeril_turno_censo.py:97`, `app/docs/LEIS.md:137`.

Dos nomes antigos que reaparecem no diff, **`fila_de_orfas`** tem uso manual por shell documentado e quatro casos de teste. **`sequencia_relogio_x_jornada`** tem um teste direto e retenção registrada como contador do corte G5, com esperado zero. Zero chamadores de produção no código da cópia para ambos. Os hashes de introdução ficam [nao verificado]. `SERIE_T.md:1229`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:252`, `app/escala/tests/test_o10b_orfa_edicao.py:156`, `app/escala/tests/test_o10b_orfa_edicao.py:165`, `app/escala/tests/test_o10b_orfa_edicao.py:173`, `app/ponto/tests/test_turno_sequencia_na_jornada.py:87`, `app/docs/RELATO-ARQUIVO.md:39639`, `bin/esmeril_celula_censo_de_hoje.txt:20`, `bin/esmeril_turno_censo_de_hoje.txt:20`.

### Chamado

**`irma_da_validacao`** — **Produção na cópia:** zero chamadores encontrados. A guarda K6 explica por que dispensa a busca da irmã. `validar_pergunta` usa `travar_o_ato_do_plantio`. **Teste:** M1 e M2 injetam a chamada por string no AST do mutante. **Destino:** apagar com lápide e reescrever o trecho compartilhado pelos dois mutantes. Os testes da porta real continuam. O relato já registra esse destino e identifica `15b70e9c9` como a cura que levou a validação à trava de plantio. Hash de introdução da função [nao verificado]. `app/chamados/services/validacao.py:210`, `app/chamados/services/validacao.py:229`, `app/chamados/services/validacao.py:765`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:21`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:37`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:58`, `app/docs/RELATO.md:4971`, `app/docs/RELATO.md:5004`.

**`pais_segurados_pela_conversa`** — **Produção na cópia:** zero chamadores encontrados. O gate chama `perguntas_que_seguram_csf`. **Testes:** `_estado` chama o contador em oito casos da O168, e o teste FIO-DUP tem uma chamada direta. **Destino:** apagar com lápide, conforme a fila O168. Retirar a chave `segurados`, as asserções do contador e os casos dedicados à sua evolução após recusa ou veredito. Preservar as asserções independentes de cascata, fila, trilha e nota, inclusive no FIO-DUP. `d33c0a899` é o pouso documentado da O168. Hash introdutor do contador [nao verificado]. `app/chamados/juizes.py:2830`, `app/chamados/models.py:741`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:67`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:193`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:216`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:524`, `app/docs/BACKLOG.md:1607`, `app/docs/BACKLOG.md:2620`.

**`_vivas_entre`, `status_local` nas linhas 383 e 398** — São os dois acréscimos ao vermelho **0 → 2**. A primeira atribuição põe `novo` na instância para o C6 julgar o pós-estado; a segunda restaura `_antes` no `finally`. **Zero gravações de `status_local` nessas duas linhas.** A gravação real ocorre em `_gravar_estado`, no `save(update_fields=campos)`. **Chamadas de produção:** `_gravar_estado`, `_vivas_ancoradas` e `_plano_pergunta_viva`. **Testes:** chamada direta no selo de custo e inspeção por AST no selo O261-E. As demais linhas de portas no anexo vêm da seção que o `diff` também imprime. `bin/esmeril_chamado_censo_de_hoje.txt:2`, `bin/tests/test_esmeril_chamado_censo.sh:56`, `app/chamados/models.py:238`, `app/chamados/models.py:313`, `app/chamados/models.py:354`, `app/chamados/models.py:383`, `app/chamados/models.py:398`, `app/chamados/models.py:410`, `app/chamados/tests/test_e4c_f5_opus_models.py:121`, `app/chamados/tests/test_o261e_f1_selo_encerramento.py:55`.

**Destino dos dois falsos positivos:** corrigir o detector. Hoje ele conta `Assign` a atributo pelo nome do campo, sem examinar persistência. A distinção deve cobrir a troca e a restauração em memória, preservando a detecção de escrita real. Se a mordida por atributo passar a exigir persistência, seu plantio também precisa salvar a instância. Os selos de status já documentam o par como simulação da O261-E F1 de 30/10. Hash introdutor das atribuições [nao verificado]. `bin/esmeril_chamado_censo.py:108`, `bin/tests/test_esmeril_chamado_censo.sh:73`, `app/chamados/tests/test_selo_status_so_pelas_portas.py:40`, `app/chamados/tests/test_contract_status_nucleo.py:10`.

Para os quatro órfãos novos, a busca na cópia incluiu import com apelido, atributo, string e registros em template, URL, comando, cron e receiver. Os usos encontrados estão acima. O comportamento dinâmico do ambiente vivo fica [nao verificado]. `bin/esmeril_comum.py:49`, `bin/esmeril_celula_censo.py:173`, `bin/esmeril_turno_censo.py:258`, `bin/esmeril_chamado_censo.py:169`.

### Literal de teto e regra das bases

- **Teto 13 → 12.** Saíram do inventário os dois `26 * 3600` inline de `parear_turnos`, nas linhas históricas 1352 e 1363. Entrou `ENVELOPE_FECHO_SEGUNDOS = 26 * 3600`, compartilhado pela pré-marcação e pelo fechamento no mesmo `parear_turnos`. O relato registra a consolidação na F11, commit `be9c228c4`. O teste exercita o limite inclusivo de 26 h. O selo manda **regravar a base para 12**. `bin/esmeril_turno_censo_de_hoje.txt:42`, `bin/esmeril_turno_censo_de_hoje.txt:43`, `app/ponto/turnos.py:390`, `app/ponto/turnos.py:1326`, `app/ponto/turnos.py:1440`, `app/ponto/turnos.py:1451`, `app/ponto/turnos.py:1457`, `app/docs/RELATO.md:7903`, `app/ponto/tests/test_premarcacao_sem_marcos.py:396`, `bin/tests/test_esmeril_turno_censo.sh:79`.
- **A L-111 manda apagar no ato**, com lápide, testes que sustentavam o sítio e retirada do pendente da família no mesmo commit, pela função real. Em **chamado**, `_SEM_CHAMADOR_DECLARADO` aceita `nome_da_funcao: "motivo medido"` e desconta o órfão do total sem dono. `_DECLARADAS` aceita `(arquivo_relativo, nome_do_metodo): "motivo medido"` para uma escrita real excepcional. Em **célula/turno**, `INTOCAVEIS` aceita `arquivo_relativo: "aval ou zona"` e muda o rótulo do módulo inteiro. Os sítios continuam na contagem bruta. Célula já rotula `ponto/turnos.py` por zona; turno ainda o lista como candidato. **Só subir as bases para 7, 2, 2 e 5 encobriria os achados.** A baixa precisa vir da aplicação da lei, da declaração justificada ou da correção do detector, conforme o sítio. `app/docs/LEIS.md:137`, `bin/esmeril_chamado_censo.py:62`, `bin/esmeril_chamado_censo.py:129`, `bin/esmeril_chamado_censo.py:185`, `bin/esmeril_chamado_censo.py:214`, `bin/esmeril_celula_censo.py:91`, `bin/esmeril_celula_censo.py:199`, `bin/esmeril_turno_censo.py:97`, `bin/esmeril_turno_censo.py:307`, `bin/tests/test_esmeril_celula_censo.sh:38`, `bin/tests/test_esmeril_turno_censo.sh:52`.

## 12/12 08:40 · sessao 47bee5eb2abc · SELOS-GRAVAM-NA-RAIZ · leitura · origem=Code

RESUMO: bloqueia 11 | proximo: corrigir o preparo da candidata e tirar os arquivos de teste do disjuntor da raiz | onde: bin/suite_impacto_host.sh:55

A JUIZ-FECHADA inclui os 12 caminhos literais e os selos que os nomeiam no texto da candidata ou da base. Abaixo, a indicação se refere ao **arquivo da cura proposta**. Para os selos, conferi o texto disponível na cópia. O texto de uma base Git distinta fica [nao verificado]. Fechada vai ao Opus. Arquivos permitidos fora dela vão ao Codex, observadas as restrições separadas sobre `.claude/`, `.git*` e caminhos fora de `app/` e `bin/`. `bin/codex_pergunta.sh:283`, `bin/codex_pergunta.sh:297`, `bin/codex_pergunta.sh:302`, `bin/codex_pergunta.sh:347`, `bin/disjuntor.py:4095`.

1. **`test_cortes_registrados` — ESTADO.** O gerador devolve `2` para corte em `recebido` há mais de 24 h. `ESPELHO-ONLINE-0312-1810` está em `recebido`, e o `COBRE=` da pausa não inclui o ID. A diferença fica não vazia e o selo falha na linha 63. **Cura:** registrar em `app/docs/CORTES.json` o avanço real da fatia e regenerar `CORTES.md` e a tabela do `RELATO.md`. O avanço efetivo [nao verificado]. Se ainda estiver em `recebido`, abrir a Pauta prevista. A cobertura só cabe em pausa formal com dono, motivo e saída. **Fechada:** os arquivos de `app/docs/` ficam fora, Codex. A pausa na raiz também fica fora da Fechada, porém é proibida ao Codex pela regra de caminho. `bin/gerar_cortes.py:71`, `bin/gerar_cortes.py:114`, `bin/gerar_cortes.py:150`, `app/docs/CORTES.json:2516`, `cortes.alarme.pausado:5`, `bin/tests/test_cortes_registrados.sh:45`, `bin/tests/test_cortes_registrados.sh:63`, `bin/codex_pergunta.sh:290`.

2. **`test_ensaio_fora_do_postgres_de_prod` — AMBIENTE.** A linha 38 tenta ler `pg_database` de `saas_db` via Docker. Com comando malsucedido ou lista vazia, a linha 40 imprime `NAO MEDIDO`. Qual das duas condições ocorreu e quais bancos estavam no cluster [nao verificado]. Os casos 2 a 4 aparecem verdes na medida. **Cura:** o executor colher a mesma consulta somente leitura no host e passar a lista do próprio ensaio ao selo por entrada somente leitura, como já faz com o crontab. O selo mantém vermelho para coleta falha ou vazia, aplica o mesmo filtro e roda os casos que mordem. **Fechada:** executor e selo ficam fora no texto disponível, Codex. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:32`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:73`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:81`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:105`, `bin/suite_impacto_host.sh:39`, `bin/suite_impacto_host.sh:57`.

3. **`test_handoff_sessao` — AMBIENTE.** O selo lê `.claude/settings.json` e exige, em cada matcher `compact` e `clear`, o `cat` do handoff e o `python3` do marco com a raiz derivada da candidata. Os quatro comandos da cópia apontam para `/home/ronald/saas-hasner`. A medida esperava `/home/ronald/wt-volta-sem3-0715`. **Cura:** no preparo, ajustar os quatro comandos do settings da candidata à raiz pela qual o selo será chamado. **Fechada:** `.claude/settings.json` fica fora da Fechada e é reservado ao Opus pela regra `.claude/`. O próprio selo é fechado por citar `hook_stop_fila1`. `bin/tests/test_handoff_sessao.sh:15`, `bin/tests/test_handoff_sessao.sh:68`, `bin/tests/test_handoff_sessao.sh:79`, `bin/tests/test_handoff_sessao.sh:124`, `.claude/settings.json:40`, `.claude/settings.json:44`, `.claude/settings.json:53`, `.claude/settings.json:57`, `bin/codex_pergunta.sh:286`.

4. **`test_hook_mensagem_em_toda_copia` — AMBIENTE.** A varredura relata worktree registrada sem pasta visível ou `git config` com retorno fora de `0/1`. A medida mostra os dois ramos, com `128` no segundo. A lista torna `DESV` não vazio e dispara a linha 97. O executor remapeia o Git comum e os ponteiros da candidata e do alias, além de cobrir `/tmp` com tmpfs. O erro interno de cada `128`, a existência dos scratchpads fora do sandbox e um desvio efetivo de `core.hooksPath` ficam [nao verificado]. **Cura:** preparar no executor uma visão somente leitura do cadastro inteiro, com caminhos e ponteiros resolvíveis para todas as worktrees. Manter a execução dos hooks alternativos e a falha para órfãos reais. **Fechada:** executor fora, Codex. O selo é fechado por citar `commit_msg.sh`. `bin/tests/test_hook_mensagem_em_toda_copia.sh:5`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:30`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:34`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:37`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:41`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:97`, `bin/suite_impacto_host.sh:53`, `bin/suite_impacto_host.sh:55`.

5. **`test_hook_nao_e_copia` — AMBIENTE.** A linha 25 procura `$RAIZ/.git/hooks/pre-push`. Em worktree, `.git` é o arquivo ponteiro que o executor remonta. A existência do wrapper no diretório efetivo [nao verificado]. **Cura:** resolver a pasta efetiva via `core.hooksPath` ou Git comum, como faz o selo irmão. Preservar a falha por ausência, a delegação, o limite de 12 linhas e o par que morde. **Fechada:** o selo nomeia `pre-push.sh`, portanto Opus. `bin/tests/test_hook_nao_e_copia.sh:21`, `bin/tests/test_hook_nao_e_copia.sh:25`, `bin/tests/test_hook_nao_e_copia.sh:33`, `bin/tests/test_hook_nao_e_copia.sh:43`, `bin/tests/test_hook_nao_e_copia.sh:51`, `bin/suite_impacto_host.sh:53`, `bin/tests/test_commit_so_o_declarado.sh:56`.

6. **`test_hook_stop_borda` — TEMPO.** Aos 300 s, a última marca é `== mutantes`. Depois dela rodam os controles e as mutações, com saída interna suprimida. Nenhuma falha aparece na medida. O caso interrompido [nao verificado]. **Cura:** cronometrar cada controle e mutação no selo e distribuir os casos lentos independentes com temporários exclusivos e agregação de todos os resultados. Preservar os 60 Stops, a trava real e todas as mordidas. **Fechada:** o selo nomeia `hook_stop_fila1.py`, portanto Opus. `bin/suite_impacto_host.sh:13`, `bin/tests/test_hook_stop_borda.sh:35`, `bin/tests/test_hook_stop_borda.sh:61`, `bin/tests/test_hook_stop_borda.sh:275`, `bin/tests/test_hook_stop_borda.sh:627`, `bin/tests/test_hook_stop_borda.sh:635`, `bin/tests/test_hook_stop_borda.sh:637`.

7. **`test_hora_da_secao_nao_e_futura` — ESTADO.** O selo contava títulos `## DD/MM HH:Mx` via `git blame`, viu zero e devolveu `3`, que a linha 76 transforma em vermelho. O `RELATO.md` da cópia tem zero cabeçalhos que casam com a regex. Há títulos com a data no corpo e um com hora sem dia. Um erro simultâneo do Git fica [nao verificado], pois o selo só lê o stdout do `blame`. **Cura:** usar o formato exigido no próximo cabeçalho real do `RELATO.md`, com data e hora do registro, preservando a história. **Fechada:** `app/docs/RELATO.md` fica fora, Codex. `bin/tests/test_hora_da_secao_nao_e_futura.sh:7`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:23`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:25`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:55`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:76`, `app/docs/RELATO.md:7656`, `app/docs/RELATO.md:7763`.

8. **`test_import_tardio_contra_o_ar` — ESTADO.** O checador ficou sem `COMMIT_NO_AR` utilizável e sem `COMMIT=` utilizável no carimbo da candidata. Saiu com `2` antes da varredura. O selo falhou por ausência de `IMPORT_TARDIO: OK` e imprimiu a mensagem genérica sobre import quebrado. Um import de fato quebrado [nao verificado]. **Cura:** preparar `logs/deploy.stamp` com o carimbo autêntico do deploy provado e disponibilizar os objetos Git do commit publicado e do caso histórico que morde. **Fechada:** o carimbo fica fora e é insumo do preparo do host. `logs/` é ignorado. `bin/deploy.sh` e o selo são fechados. `bin/import_tardio_contra_o_ar.py:45`, `bin/import_tardio_contra_o_ar.py:144`, `bin/import_tardio_contra_o_ar.py:150`, `bin/tests/test_import_tardio_contra_o_ar.sh:25`, `bin/tests/test_import_tardio_contra_o_ar.sh:33`, `bin/deploy.sh:415`, `bin/deploy.sh:417`, `.gitignore:53`, `bin/codex_pergunta.sh:358`.

9. **`test_inventario_pessoal_no_commit` — AMBIENTE provável.** A linha 33 falha por ausência de `INVENTARIO_MODELOS: OK`. O anexo também não traz o contador nem a linha de coluna que uma acusação do checador produziria. O selo depende de Docker e de dois envfiles, e silencia o preparo do envfile que por padrão é gravado em `logs/`. O ponto exato da falha de execução e a coluna acusada nessa rodada ficam [nao verificado]. **Cura:** fornecer um runtime Django isolado à candidata, executar o mesmo censo de `_meta` dos apps tenant com área temporária gravável e expor o erro de inicialização do checador. Manter a execução com as regras reais e com a cópia mutada. **Fechada:** o selo cita `deploy.sh`, portanto Opus. `bin/tests/test_inventario_pessoal_no_commit.sh:6`, `bin/tests/test_inventario_pessoal_no_commit.sh:21`, `bin/tests/test_inventario_pessoal_no_commit.sh:24`, `bin/tests/test_inventario_pessoal_no_commit.sh:33`, `bin/tests/test_inventario_pessoal_no_commit.sh:61`, `bin/recursos.sh:99`, `bin/recursos.sh:134`, `bin/inventario_pessoal_dos_modelos.py:65`, `bin/inventario_pessoal_dos_modelos.py:85`, `bin/inventario_pessoal_dos_modelos.py:90`.

   **Lacuna comprovada na cópia:** `escala_eventocelula.pedido_recalculo`, do app **`escala`**, modelo `EventoCelula`, migration **`0045_eventocelula_pedido_recalculo`**. É um `JSONField` com `autor_id`, `motivo` e `ator`. Cabe `('escala', 'EventoCelula'): ('pedido_recalculo',)` em **`JSON`** de `bin/sombra_regras_pessoais.py`. Essa regra percorre os valores de texto e preserva as chaves e o ID numérico. O nome da coluna fica fora do `PADRAO_PESSOAL`, portanto essa lacuna não dispara o vermelho medido. **Fechada:** o arquivo de regras fica fora, Codex. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8`, `app/escala/models.py:1880`, `app/ponto/portas/celula.py:252`, `app/ponto/portas/celula.py:1099`, `bin/sombra_regras_pessoais.py:36`, `bin/sombra_regras_pessoais.py:144`, `bin/sombra_regras_pessoais.py:161`, `bin/inventario_pessoal_dos_modelos.py:75`.

10. **`test_codex_pergunta` — TEMPO.** A medida chega a 300 s sem falha impressa. A última linha vem do `print(pl)` do positivo de encadeamento. A asserção compara a resposta `.rc`, o lançador RED, o SHA e a sequência `mutantes → inteira`. O ponto exato do corte [nao verificado]. **Cura:** medir duração por caso no selo e reduzir o custo de preparo repetido. Distribuir os grupos lentos independentes em raízes, repositórios e saídas exclusivos, com resultado agregado de todos os casos e mutantes. **Fechada:** o selo nomeia `codex_pergunta.sh`, portanto Opus. `bin/suite_impacto_host.sh:13`, `bin/tests/test_codex_pergunta.sh:16`, `bin/tests/test_codex_pergunta.sh:151`, `bin/tests/test_codex_pergunta.sh:160`, `bin/tests/test_codex_pergunta.sh:1204`, `bin/tests/test_codex_pergunta.sh:1206`, `bin/tests/test_codex_pergunta.sh:1319`, `bin/tests/test_codex_pergunta.sh:1522`.

11. **`test_disjuntor` — AMBIENTE, com corte posterior de 300 s.** Os casos-base recebem `$R/bin`, e `_xwprep` tenta criar `logs/.selo_disjuntor_xw.*` na raiz somente leitura. `porta_dispara` falha na primeira volta do wrapper, que exige `logs/` real. `porta_libera` e `porta_sidecar` falham na triagem após a escrita de `.r` e `.r.id` falhar. `resposta_trava` falha ao abrir `.lock` e devolve `2` no `wait`. **Cura:** usar também nesses casos-base uma raiz de teste gravável sob `_tmp`, com o wrapper e seus arquivos auxiliares copiados como nos mutantes. Manter `logs/` real sob essa raiz, com resposta, sidecar e trava nos caminhos exigidos, e falhar imediatamente se o preparo falhar. A duração após a cura [nao verificado]. **Fechada:** o selo nomeia `codex_pergunta.sh`, portanto Opus. `bin/suite_impacto_host.sh:55`, `bin/codex_pergunta.sh:230`, `bin/tests/test_disjuntor.sh:1374`, `bin/tests/test_disjuntor.sh:1383`, `bin/tests/test_disjuntor.sh:1391`, `bin/tests/test_disjuntor.sh:1397`, `bin/tests/test_disjuntor.sh:1410`, `bin/tests/test_disjuntor.sh:1420`, `bin/tests/test_disjuntor.sh:1779`, `bin/tests/test_disjuntor.sh:1784`, `bin/tests/test_disjuntor.sh:1853`, `bin/tests/test_disjuntor.sh:1861`.

## 12/12 08:39 · sessao d72dab9d3087 · - · - · origem=Ronald (tmux)

- **Inventário, AMBIENTE.** O selo exige `INVENTARIO_MODELOS: OK` e imprime a mensagem genérica quando a marca falta. Uma coluna fora do inventário produziria `achadas_fora` e o nome da coluna, ambos preservados pelos filtros do selo. A causa de inicialização exata, a coluna acusada, a migration e a regra dessa execução ficam [nao verificado]. A menor cura é executar o mesmo `_meta` com Python e dependências preparados para o sandbox, usando a app da candidata, o universo SaaS e as regras real e mutada. O selo é fechado porque menciona `bin/deploy.sh`. `bin/tests/test_inventario_pessoal_no_commit.sh:6`, `:20`, `:23`, `:31`, `:40`, `:61`, `bin/inventario_pessoal_dos_modelos.py:33`, `:65`, `:85`, `bin/suite_impacto_host.sh:55`, `bin/codex_pergunta.sh:297`.
- **Lacuna independente do inventário.** `escala_eventocelula.pedido_recalculo`, do app `escala`, migration `0045_eventocelula_pedido_recalculo`, é um `JSONField` que persiste `motivo`, `ator` e `autor_id`. O motivo pode vir de `--motivo` na CLI. Declarar `('escala', 'EventoCelula'): ('pedido_recalculo',)` em `JSON`. A máscara mantém a estrutura e os IDs numéricos e trata os textos. A coluna não casa `PADRAO_PESSOAL` e a mudança em `bin/sombra_regras_pessoais.py` cabe ao Codex pela JUIZ-FECHADA. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8`, `app/escala/models.py:1879`, `app/ponto/management/commands/aplicar_col900.py:133`, `:148`, `:236`, `app/ponto/portas/celula.py:252`, `:409`, `:872`, `:1098`, `bin/sombra_regras_pessoais.py:36`, `:144`, `:161`, `bin/codex_pergunta.sh:297`.
- **Import tardio, ESTADO.** O checador retorna 2 antes da varredura quando inexiste valor de `COMMIT_NO_AR` ou `COMMIT=` legível no `logs/deploy.stamp` da candidata. O selo falha pela ausência de `IMPORT_TARDIO: OK` e imprime a mensagem genérica. Import efetivamente quebrado [nao verificado]. A cura é prover o carimbo autêntico de deploy confirmado e a história Git resolvível, inclusive a referência do caso que morde. O carimbo é estado ignorado, fora da JUIZ-FECHADA e da área do construtor. `bin/deploy.sh` e o selo pertencem à lista fechada. `bin/import_tardio_contra_o_ar.py:45`, `:141`, `:150`, `bin/tests/test_import_tardio_contra_o_ar.sh:14`, `:23`, `:33`, `bin/deploy.sh:389`, `:413`, `.gitignore:53`, `bin/codex_pergunta.sh:290`, `:297`, `:358`.

## 12/12 08:38 · sessao f7392b833832 · - · - · origem=Ronald (tmux)

- **`test_handoff_sessao` — AMBIENTE.** O selo deriva a raiz de `.claude/settings.json` e compara quatro comandos exatos de `SessionStart`. O anexo esperava a raiz `wt-volta-sem3-0715`. Os comandos presentes usam `/home/ronald/saas-hasner`. Invocar o selo pelo alias que o executor já monta ou ajustar as quatro entradas no settings da cópia durante o preparo preserva ambos os comandos em `compact` e `clear`. O executor está fora da Fechada. O selo está na Fechada por citar `hook_stop_fila1.py`. O settings está fora da Fechada e reservado ao Opus pela regra `.claude/`. `bin/tests/test_handoff_sessao.sh:12-19,60-82,122,145`, `.claude/settings.json:40,44,53,57`, `bin/suite_impacto_host.sh:46,55-63`, `bin/codex_pergunta.sh:286,297-302`, `bin/disjuntor.py:3897-3900`.

- **`test_hook_mensagem_em_toda_copia` — AMBIENTE.** O selo acusa worktrees registradas cujo diretório não aparece ou cujo `git config` retorna 128. A lista dessas ocorrências torna `DESV` não vazio. O executor reloca o Git comum, redireciona os ponteiros da candidata e do alias e cobre `/tmp` com tmpfs. A causa interna de cada rc 128 e a existência dos scratchpads no host estão [nao verificado]. Preparar uma visão somente leitura com todo o cadastro real e seus ponteiros resolvíveis, preservando validação dos hooks instalados, alternativos e plantados. Sanear o cadastro na origem apenas se houver órfãos confirmados. Executor fora da Fechada. Selo e instalador na Fechada. `bin/tests/test_hook_mensagem_em_toda_copia.sh:24-42,47-52,89-124`, `bin/suite_impacto_host.sh:46-57`, `bin/codex_pergunta.sh:297-302`.

- **`test_hook_nao_e_copia` — AMBIENTE.** O guard testa `$RAIZ/.git/hooks/pre-push` e retorna 1. Em worktree, `.git` é o arquivo ponteiro que o executor monta. Resolver `core.hooksPath` efetivo ou o Git comum, seguindo o selo irmão, e manter a exigência de wrapper e o par que morde. Instalação real [nao verificado]. Caso a leitura correta comprove a falta, o instalador já produz o wrapper. O selo e `bin/hooks.sh` são da Fechada. `bin/tests/test_hook_nao_e_copia.sh:20-51`, `bin/suite_impacto_host.sh:47-53`, `bin/tests/test_commit_so_o_declarado.sh:51-59`, `bin/hooks.sh:65-72`, `bin/codex_pergunta.sh:297-302`.

- **Contraprova de `test_hora_da_secao_nao_e_futura`.** O texto vivo da cópia não tem cabeçalho que case com a regex, enquanto o arquivo histórico tem. O selo descarta rc e stderr do blame, logo um erro simultâneo do Git está [nao verificado]. A classe ESTADO é sustentada pelo formato da cópia. Registrar cabeçalhos datados factuais no formato já requerido ou, se a mudança de formato foi deliberada, adaptar o recorte mantendo blame, controle futuro/passado e vermelho para universo vazio. `bin/tests/test_hora_da_secao_nao_e_futura.sh:23-39,52-55,65-77`, `app/docs/RELATO.md:6531,7342,7656,7658,7763`, `app/docs/RELATO-ARQUIVO.md:55681`.

- **Contraprova do inventário.** O anexo omite contagem e nome de coluna, ambos obrigatórios numa acusação real pelo checador. A busca estática pelos campos concretos declarados na cópia não achou coluna descoberta. O candidato `chamados_decisaopergunta.resposta_mantem_validacao` já consta em `ISENTOS` pelo tipo booleano. A coluna e migration alegadamente faltantes estão [nao verificado]. `bin/tests/test_inventario_pessoal_no_commit.sh:23-37`, `bin/inventario_pessoal_dos_modelos.py:65-93`, `app/chamados/migrations/0055_decisao_resposta_mantem_validacao.py:18`, `bin/sombra_regras_pessoais.py:235-236`.

## 12/12 08:37 · sessao 1927c0605f17 · SELOS-LENTOS · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a linha ARQUIVOS e colher a volta canônica na árvore íntegra wt-comboio6-0820 | onde: bin/disjuntor.py:3891, CLAUDE.md:146–149

O `!` de 07:15, lido com a correção de 08:20, cabe na lei viva. O vermelho tem duas causas documentadas: o brief põe `ARQUIVOS:` depois de texto que a guarda rejeita, e a retomada antiga usou selos avulsos e uma árvore filtrada fora do rito canônico. A retomada corrigida ainda está pendente. `app/docs/CORTES.md:669,672` (raspado), `logs/SELOS-LENTOS/brief.md:4`, `bin/disjuntor.py:3891,4087–4099`, `recibos.md:10–31`, `CLAUDE.md:146–149`.

1. **Executor.** Os três selos existem. A bateria aplica `timeout --foreground -k 5 300` a cada selo e devolve `1` no primeiro retorno diferente de zero. A volta do meio chega à bateria por `--volta`. Com motivo final, a volta chama a bateria antes da inteira. O executor agrupa os retornos não zero em `1` e para, inclusive no primeiro `124`. A chamada canônica, por si só, deixa sem prova os selos que vêm depois desse corte. `bin/tests/test_codex_n_vagas.sh:1`, `bin/tests/test_censo_antes_da_vaga.sh:1`, `bin/tests/test_b3_solta_sozinho.sh:1`, `bin/suite_impacto_host.sh:5–16`, `bin/volta_intermediaria.sh:40–50`, `bin/suite.sh:270–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:275–279`.

2. **Prova dos 300 s.** Os três recibos avulsos atribuídos a `47b0257ab` registram `rc=124` e `falhas=0` até o corte. O B3 também tem recibo integral avulso, verde em **302 s**. Isso basta para demonstrar o corte a 300 s naquela rodada, sem depender dos **2401 s** de `n_vagas` e dos **3602 s** de `censo_antes` narrados no RELATO, cujos primários estão **[nao verificado]**. A contagem cobre os marcadores emitidos até o corte. A equivalência com a execução canônica sob `bwrap` e o resultado integral dos três na nova candidata estão **[nao verificado]**. `recibos.md:3–21`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1–3`, `logs/ATOMICIDADE-PORTA-NO-MAIN/medida_b3_solta_v5/r.rc:1`, `app/docs/RELATO.md:17,2494` (raspado), `bin/suite_impacto_host.sh:36–55`.

3. **Lei e alcance.** O `!` dispensa o bloqueio apenas para os três selos nomeados, na volta intermediária e na inteira do comboio, com `rc=124` e zero `FALHA` até o corte. Exige uma prova integral separada, sem teto, dos três uma vez no SHA de cada pouso. Falha real continua bloqueante. Expira no pouso da SELOS-LENTOS com os três verdes abaixo de 300 s ou em **15/12 às 07:15**, o que vier primeiro. O CORTES raspado traz os dois registros e seus literais. A correção limita a proibição aos tetos de tempo e manda a cura do alarme pelo rito normal de volta, verificador e pouso. O diff fornecido confirma que a cura repassa o crontab ao sandbox e preserva os 300 s. A correção também manda refazer pela volta o `recorte_c82` e os demais recortes lançados após 07:39 antes do verificador. `CLAUDE.md:31–32,146–149,157–164,180–183,195–202`, `app/docs/LEIS.md:62,67,101`, `app/docs/CORTES.md:3–7,317,322,669,672` (registros raspados), `recibos_v4.md:78–111`.

4. **Fatia e brief.** O escopo material cabe no aval. O brief lista exatamente os três selos, exige preservar casos, controles e mutantes, cobra a mesma falha esperada e veda mudar o executor ou qualquer teto. Os recortes curtos são diagnósticos. O diff direto de `47b0257ab` a `c39b68025`, base registrada da fatia, toca só `n_vagas` e contém as curas de `m5_gate` e `enc_limpa`. Os três arquivos pertencem à JUIZ-FECHADA, que exige Opus construtor e Opus final completo. Nas duas versões do brief, `CENSO fechado -- ARQUIVOS:` falha na guarda. O pedido precisa trazer a linha abaixo. O pedido efetivamente enviado e seu aceite estão **[nao verificado]**. `logs/SELOS-LENTOS/brief.md:2–8,24–27`, `recibos_v4.md:113–184`, `bin/codex_pergunta.sh:293–302`, `bin/disjuntor.py:3890–3891,4016–4031,4078–4099`, `CLAUDE.md:233–240,284–291`, `bin/tests/test_codex_n_vagas.sh:1138–1143`, `bin/tests/test_censo_antes_da_vaga.sh:1624–1629`.

   ```text
   ARQUIVOS: bin/tests/test_codex_n_vagas.sh, bin/tests/test_censo_antes_da_vaga.sh, bin/tests/test_b3_solta_sozinho.sh
   ```

5. **Qual selo barrou e em qual árvore.** Às 03:51, o RELATO atribui o vermelho a `test_b3_solta_sozinho.sh`. O recibo dessa volta só traz `rc=1`. Na retomada das 07:30, o recibo confirma `rc=1 motivo=SELOS`. A v3 atribui essa parada a `test_baixa_diferida_host.sh` por ausência de `.esteira`, e a das 07:46 a `test_codex_limite.sh` por escrita sob `logs/` numa montagem somente leitura. O código confirma os dois mecanismos. Os logs primários que identificariam esses selos nas respectivas execuções estão **[nao verificado]**. Se ocorreram como descrito, são falhas reais da execução, ambas fora do aval. `app/docs/RELATO.md:2496–2497` (raspado), `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5/r.rc:1`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/r.rc:1`, `r_v3.md:11`, `bin/tests/test_baixa_diferida_host.sh:19–27`, `bin/tests/test_codex_limite.sh:7–15`, `bin/suite_impacto_host.sh:36–48`, `app/docs/CORTES.md:669` (raspado).

   A equivalência da árvore filtrada com a candidata fora dos três selos está **[nao verificado]**. O lançador comprova o uso de diretórios distintos, e HEAD igual não prova igualdade dos diretórios de trabalho nem dos insumos ignorados, como `.esteira/` e `logs/`. As voltas antigas dos comboios 4 e 5 ficam descartadas como prova da candidata íntegra. A próxima volta é pela `bin/volta_intermediaria.sh` canônica sobre `wt-comboio6-0820`, no HEAD registrado `991ec8b6d`. Para aferir a cura do alarme, importa a raiz da canônica invocada, pois é dali que ela chama a bateria. A nova volta segue sem execução conforme informado no pedido, com resultado **[nao verificado]**. `recibos.md:13–27`, `r_v3.md:13`, `.gitignore:53–63`, `recibos_v4.md:11–21,78–111`, `CLAUDE.md:146–149`, `bin/volta_intermediaria.sh:12,40–50`.

6. **Uso até aqui.** O desvio comprovado foi o rito da retomada antiga. O lançador separou os três selos, chamou a bateria na árvore filtrada e previa seguir direto a `pre-opus`. A tentativa registrada parou em `motivo=SELOS` antes dessa etapa. O corte documentado continuou em 300 s. Dispensa efetivamente aplicada a falha real, teto alterado no vivo e pouso sem a prova integral estão **[nao verificado]**. Em `47b0257ab`, a falta do mutante `enc_limpa` produziria falha se o selo chegasse à checagem. O caso e o mutante aparecem na base da SELOS-LENTOS e na nova candidata, segundo o diff e a contagem raspada. Isso ainda exige a prova integral no SHA de pouso. As lacunas não mudam o vermelho, sustentado pelo brief fornecido e pelo lançador antigo, independentemente dos vereditos anteriores. `recibos.md:10–31`, `recibos_v4.md:113–184`, `bin/codex_pergunta.sh:638`, `bin/tests/test_codex_n_vagas.sh:1235–1241,1275–1276`, `logs/SELOS-LENTOS/brief.md:4`, `bin/disjuntor.py:3891`, `CLAUDE.md:146–149`.

## 12/12 08:37 · sessao 140a77a1640c · - · - · origem=Ronald (tmux)

- **`test_codex_pergunta` — TEMPO.** A última linha é a tupla que `c_enc_positivo` imprime antes de verificar o retorno do parser. A asserção compara a resposta, o lançador RED, o SHA e a sequência `mutantes → inteira`. Os casos seguintes e os mutantes podem rodar sem saída, portanto a linha interrompida é [não verificado]. A cura fica no selo: medir duração por caso e distribuir os casos independentes e as mutações que pesarem, com raiz, Git, vagas e saídas temporárias exclusivas por trabalhador. O selo continua exigindo todas as asserções e mordidas sob 300 s. **Fechada, Opus**, pois nomeia `codex_pergunta.sh`. `bin/suite_impacto_host.sh:13`, `bin/tests/test_codex_pergunta.sh:16`, `bin/tests/test_codex_pergunta.sh:151`, `bin/tests/test_codex_pergunta.sh:1196`, `bin/tests/test_codex_pergunta.sh:1319`, `bin/tests/test_codex_pergunta.sh:1522`, `bin/codex_pergunta.sh:297`, `bin/disjuntor.py:4095`.
- **`test_hook_stop_borda` — TEMPO.** `== mutantes` é impresso após o laço dos casos originais. Em seguida vêm os controles e os mutantes, ambos com saída interna suprimida. A linha interrompida é [não verificado]. A cura fica no selo: medir separadamente os controles e mutantes e distribuir os trabalhos independentes com `_tmp` exclusivo e agregação de todas as falhas. Preservar os 60 Stops, a trava real e as mordidas. **Fechada, Opus**, pois nomeia `hook_stop_fila1.py`. `bin/suite_impacto_host.sh:13`, `bin/tests/test_hook_stop_borda.sh:35`, `bin/tests/test_hook_stop_borda.sh:61`, `bin/tests/test_hook_stop_borda.sh:275`, `bin/tests/test_hook_stop_borda.sh:616`, `bin/tests/test_hook_stop_borda.sh:623`, `bin/tests/test_hook_stop_borda.sh:637`, `bin/tests/test_hook_stop_borda.sh:736`, `bin/codex_pergunta.sh:297`, `bin/disjuntor.py:4095`.
- **`test_disjuntor` — AMBIENTE, com corte de 300 s após falhas impressas.** `_xwprep` tenta criar `logs/.selo_disjuntor_xw.*` sob a raiz somente leitura passada aos casos-base. `porta_dispara` retorna 1 na primeira execução do wrapper, cuja guarda exige `logs/` real e a pasta da resposta existente. `porta_libera` e `porta_sidecar` retornam 1 na primeira triagem após falhar a gravação da resposta e do `.id`. Em `resposta_trava`, falha a abertura do `.lock` e o `wait` devolve 2. A cura fica no selo: usar a cópia gravável do wrapper e seus acompanhantes sob `_tmp` também para esses casos-base, conservando a relação real entre `logs/`, resposta, `.id` e trava. Tratar falha de preparo imediatamente e remover a limpeza legada na raiz. Duração após a cura [não verificado]. **Fechada, Opus**, pois nomeia `hook_stop_fila1.py`, `disjuntor.py` e `codex_pergunta.sh`. `bin/suite_impacto_host.sh:55`, `bin/tests/test_disjuntor.sh:31`, `bin/tests/test_disjuntor.sh:44`, `bin/tests/test_disjuntor.sh:1374`, `bin/tests/test_disjuntor.sh:1383`, `bin/tests/test_disjuntor.sh:1397`, `bin/tests/test_disjuntor.sh:1410`, `bin/tests/test_disjuntor.sh:1420`, `bin/tests/test_disjuntor.sh:1779`, `bin/tests/test_disjuntor.sh:1784`, `bin/tests/test_disjuntor.sh:1853`, `bin/tests/test_disjuntor.sh:1861`, `bin/codex_pergunta.sh:228`, `bin/codex_pergunta.sh:297`, `bin/disjuntor.py:4095`.

## 12/12 08:35 · sessao d00750ac53c7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat pelo default civil que ainda chega à tolerância | onde: app/ponto/motor_calculo_v2.py:2361

### 1. Repasse de `_d_a`

**Sim.** O laço recebe `_d_a` em `:2801`, pula o dia ausente e seleciona os turnos do juiz com `t.data_turno == _d_a` em `:2802–2806`. A chamada em `:2836` pode receber `dia_jornada=_d_a` diretamente. `calcular_periodo` já aceita esse argumento, e o laço mensal já o usa. `app/ponto/motor_calculo_v2.py:2740–2742,2795–2806,2833–2836,3018,3501,3848–3849`

### 2. Fallback e censo de chamadas

O fallback está em `:2250`: `dia or localizar(referencia).date()`. Antes dele, `:2249` usa `dia_jornada` ou procura a entrada no mapa do juiz. O ramo L-084 e o caso sem qualquer referência já retornam `(0.0, 0.0)` antes da consulta à régua. `app/ponto/motor_calculo_v2.py:2226–2253`

Retirar só o fallback civil deixa `None` chegar à régua quando faltar o dia e for preciso buscar a tolerância. Para regime CCT, `regua_para` levanta `TypeError` explícito. Nos demais regimes, `REGUA_LEGAL` segue sendo usada e ainda pode haver desconto. Com tolerância já fornecida, a consulta é pulada e as pontas ainda podem ser descontadas. A exposição do erro aos operadores em produção está [nao verificado]. `app/ponto/motor_calculo_v2.py:2244–2253` · `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411`

Sem lei nova, cabe **declarar a pontualidade não decidida quando falta o dia necessário ao julgamento**, sem lançar desconto nem registrar zero como resultado julgado. O calculador já tem esse comportamento: registra o motivo e retira as duas rubricas do resultado. Quando a consulta à CCT recebe uma data ausente, a própria régua já torna o erro explícito. `x_aval.txt:1` · `app/ponto/calculador/regras.py:963–983` · `app/core/regua_cct.py:318–321`

| Chamador direto | Dia que passa |
|---|---|
| `_julgar_pontualidade`, chamado pelo Comercial e pelo 12x36 com escala | **Omite `dia_jornada`.** Passa só a tolerância, que já foi calculada pelo dia de `_dia_do_turno_do_par(entrada)[0]`, inclusive pelo civil se faltar chave. `app/ponto/motor_calculo_v2.py:1038–1040,2360–2365,2461–2467,3601,3859` |
| Zona 5 do Partido, herdada pelo Partido Noturno | **Passa `dia_jornada=dia`** e a tolerância desse dia. Lê o dia publicado no resultado mensal, cuja origem ainda admite data civil. `app/ponto/motor_calculo_v2.py:2661,3009,3238–3249,3364–3372,3862–3869` |
| `pontualidade_do_dia` do calculador, por `_ContextoPontualidade` | **Passa `dia_jornada=dia`** e a tolerância recebida ou resolvida pelo calculador. As duas rotas lêem o dia alimentado pelo resultado, sujeito à mesma origem mensal. `app/ponto/calculador/regras.py:114,223,276–279,965–969` · `app/ponto/calculador/alimentacao.py:256–279,606–627` · `app/ponto/calculador/periodo.py:464–466,592–612,808–813` · `app/ponto/motor_calculo_v2.py:2661,3009` |
| Testes diretos da L-084 e espião do 12x36 | Os dois testes diretos omitem o argumento e preenchem o mapa do juiz. O espião repassa os argumentos do 12x36, que omite o dia. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58` · `app/ponto/motor_calculo_v2.py:2466–2467` |

### 3. Veredito

**DIVERGE no item (4), pelo proibido de default fora do juiz.** O aval já manda retirar `:2250`. Mesmo após essa retirada e o repasse em `:2836`, a pontualidade ainda pode consultar a CCT com data civil por `:2361–2362` via `:1040`. Além disso, `:2661` pode publicar o civil como dia da jornada, e `:2235` volta ao mapa cru até quando o chamador passou um dia explícito, podendo deixar o relato L-084 sem dia. O bloqueio é o caminho que sobra até a régua. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:1040,2235,2250,2361–2362,2661,2836,3370–3372`

O aval condiciona o pouso ao fim do comboio e veda tocar `GUARDA_COMPETENCIA`, cuja trava está em `fechamento.py`. Estado do comboio e efeito em produção [nao verificado]. `x_aval.txt:1` · `app/ponto/services/fechamento.py:39–53,747–779`

## 12/12 08:33 · sessao ca4fea4a2617 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 11 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_avais.txt:1

# CONFERE-NOITE-1112-0020 — TOLERANCIA-SEM-LEITOR

**Cinco avais conferidos.** A contagem distingue divergências de texto, contrato e implementação. A cópia fornecida e a c10 são referências distintas. A c10 foi examinada pelo laudo anexo. `x_avais.txt:1–9` · `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

A numeração abaixo usa o LEIS vivo, incluindo as duas linhas novas da L-031. Na cópia do commit, a linha 80 ainda contém a L-032. `x_leis_vivo.md:79–82` · `app/docs/LEIS.md:79–80`

## 1. COMBOIO-PELA-REGRA-1012-2130

**CONFERE — autorização do motor e invariante (a).** O aval libera o motor dentro do escopo e proíbe juiz novo. A emenda da L-126 retirou o motor dos proibidos. A L-002 determina autoridade única e a L-011 condiciona o nascimento de juiz. Os juízes de turno, marco, intervalo e tolerância já estão declarados. `x_avais.txt:1` · `x_leis_vivo.md:60,69,149` · `app/core/juizes.py:215–225`

**DIVERGENCIA 1 — invariante (c), indenização exclusivamente pela flag.**

- Aval 2130 — “indenizacao SO pela flag intervalo_indenizavel”. `x_avais.txt:1`
- L-031 complemento — “qualquer que seja `TipoEscala.intervalo_indenizavel`; a flag decide so o intervalo NAO BATIDO”. `x_leis_vivo.md:80`
- O aval 0015 mantém os quatro invariantes e exige que **60 devidos / 59 batidos pague 1 minuto**. Com flag `False`, as duas formulações dão respostas diferentes. `x_avais.txt:6–9`

**DIVERGENCIA 2 — invariante (d), momento do DIFF e condição de parada.**

- Aval 2130 — “DIFF na sombra e opus final antes do pouso”, com “PAREI so em lei ou !”. `x_avais.txt:1` [nao verificado]
- Corte 529 — “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. `x_cortes_obra.txt:2` · `app/docs/CORTES.md:529`
- A mesma condição consta do item RC1-4-TOLERANCIA-58. O aval 2130 não declara a substituição desse corte. A execução prévia do DIFF está [nao verificado]. `app/docs/BACKLOG.md:798` · `x_verif_c10_r.md:52`

**DIVERGENCIA 3 — invariante (b), data civil e defaults.**

- Aval — “nenhum default fora do juiz, nenhuma data civil como fallback (sem dia julgado = 'nao sei')”. `x_avais.txt:1`
- Cópia — `_dia_turno_juiz.get(entrada_local, entrada_local.date())`, substituição de pares pela data civil e intervalo indisponível convertido em zero. `app/ponto/motor_calculo_v2.py:727–735,1485–1507,2663`
- C10 — o laudo registra **20 minutos de HE50 sem causa** quando falta a decisão de folga, previsto ausente representado por zero, cadastro ausente memorizado como zero e seleção sem turno único. `x_verif_c10_r.md:14–17,44`

A L-085 determina que “A JORNADA PERTENCE AO DIA DE INICIO”. A L-020 preserva dia e marcos congelados. `x_leis_vivo.md:71,119`

**DIVERGENCIA 4 — tolerância cadastrada versus corpo do commit.** [nao verificado]

- Contrato — atraso e HE pela mesma régua do Sindicato, vazio em **5/10**, sem tolerância por turno. `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635`
- Cópia — os dois campos constam em `SEM_EFEITO_NO_CALCULO`. O motor declara **10/20**, aplica 10 por marca e multiplica a tolerância semanal de HE pelos dias apurados. `app/core/regua_cct.py:72–87` · `app/ponto/motor_calculo_v2.py:51–61,2259–2263,3462–3465`
- O pintor também importa o 10 fixo. No exemplo semanal do dossiê, **2.655 − 2.640 = 15**, abaixo do limite antigo de 50. Resultado registrado **0**, esperado **15 HE50**. `app/escala/utils.py:300–312` · `x_dossie.md:9–13`

**DIVERGENCIA 5 — contrato do dossiê versus teto da L-093.**

- Dossiê — partido misto exige **8 minutos de atraso e 4 de HE50** nas rubricas finais. `x_dossie.md:30,37,53`
- L-093 — “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. `x_leis_vivo.md:113`
- O próprio exemplo tem **480 − 476 = 4** de teto. O código aplica esse teto após a apuração do partido. A c10 registra **4 de atraso e 0 de HE** para o misto. `app/ponto/motor_calculo_v2.py:1334–1344,3477–3480` · `x_verif_c10_r.md:38`

O comercial misto também exige **6 de atraso e 15 HE50**, embora o saldo trabalhado exceda o previsto em 9 minutos. `x_dossie.md:17` · `x_leis_vivo.md:113`

**CONFERE — escritor único, com lacuna de comprovação.** A exigência de um escritor para `PeriodoCalculo.c9` acompanha a L-007. A classe da cópia não declara esse campo. O escritor da árvore integrada permanece [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208–277` · `x_verif_c10_r.md:19`

**CONFERE — GUARDA_COMPETENCIA e DINHEIRO.** O veto a tocar a guarda coincide com a L-113 × DINHEIRO 2. A cópia guarda **09/2026**, com a retirada de 10 documentada. O laudo declara a guarda inalterada na c10. `x_avais.txt:1` · `x_leis_vivo.md:157–158` · `app/ponto/services/fechamento.py:39–53,1079–1087` · `x_verif_c10_r.md:50`

**CONFERE — ordem de pouso.** TOLERANCIA depois de PAR+INTERVALO consta também do contrato vivo. `x_avais.txt:1` · `x_backlog_linha.txt:1` [nao verificado]

## 2. CCT-INTERVALO-1012-2215

**CONFERE — correspondência documental interna.** As cláusulas 35, 36 e 25, o cadastro de 30/60, os 50%, a periculosidade habitual, a atribuição dos reais ao Domínio e o tratamento próprio do SDF constam do LEIS vivo. `x_avais.txt:2` · `x_leis_vivo.md:80–81`

O conteúdo integral do PDF, inclusive a afirmação de que nada dispõe sobre gozo parcial, está [nao verificado]. O anexo identifica o caminho externo, sem fornecer o documento. `x_avais.txt:2`

**DIVERGENCIA 6 — devido cadastrado versus piso do código.**

- Aval — “devido = o do cadastro (30 ou 60)”. `x_avais.txt:2–3,7`
- Código — `return max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))`, salvo precedência do perfil. Acima de 360 minutos, o piso retorna 60. `app/ponto/motor_calculo_v2.py:2077–2084` · `app/escala/models.py:17–21`
- Para **30 cadastrados / 20 batidos**, o complemento manda **10**. Nesse ramo da cópia, sem perfil e com previsto superior a 360, a conta produz **40**. `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:3075–3085`

**Ambiguidade associada.** A cópia possui testes de cadastro de **15, 90 e 160 minutos**, além da precedência de `PerfilApuracao`. O aval limita sua descrição a 30 ou 60. O tratamento dos demais valores por esse aval está [nao verificado]. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:56–59,115–141` · `app/ponto/motor_calculo_v2.py:961–968` · `x_avais.txt:2`

## 3. L031-ALINHA-1012-2310

**CONFERE — endereço literal da lei viva.** A linha 80 contém “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. A referência dos avais 2310 e 2315 confere no anexo vivo. `x_avais.txt:3–4` · `x_leis_vivo.md:80`

**DIVERGENCIA 7 — tolerância indenizatória ainda aplicada.** [nao verificado]

- Aval — “suprimido = devido - batido, sem tolerancia”. `x_avais.txt:3`
- Código — `TOLERANCIA_INTRA_MIN = 10`. O 12×36, partido e comercial descartam supressões de até 10 minutos. `app/ponto/motor_calculo_v2.py:66–69,3084–3085,3287–3292,3540–3543`
- **60/50 → 10** pela lei, **0** nesses ramos. Para **60/59**, o laudo da c10 registra **0 indenizado**, frente ao **1** exigido na integração. `x_leis_vivo.md:80` · `x_avais.txt:9` · `x_verif_c10_r.md:23`

**CONFERE — proibição anterior sobre intervalo não batido, expressamente corrigida.** O 2310 proibia mexer nele. O 0015 identifica essa proibição como erro do chat e atribui o núcleo à INTERVALO. A oposição histórica está expressa nos dois textos. `x_avais.txt:3,6–7`

**CONFERE — reais, piso curto, DIFF e opus.** As restrições e a medição das empresas 2, 3 e 4 reaparecem no aval 0015. Execução e resultados [nao verificado]. `x_avais.txt:3,7,9` · `x_verif_c10_r.md:52`

## 4. RESPOSTAS-1012-2315

**CONFERE — item 1, AUDITA-252.** A referência aproximada a `turnos.py:490–504` descreve o caso e a cura de 09/09. O piso efetivo é **15 minutos**. O teste exige **60 indenizados**, em vez dos 58 produzidos pela contagem dos dois minutos. `x_avais.txt:4` · `app/ponto/turnos.py:482,490–505,520–529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:87–99`

Quantidade de colaborador-dias excluídos na competência 11 [nao verificado]. `x_avais.txt:4`

**CONFERE — item 2, SDF.** O 2315 segurava a alteração até a leitura da cláusula 25. A lei viva e o 0015 registram **0 minutos indenizados** condicionado ao cadastro próprio, com implantação posterior quando ausente. `x_avais.txt:4,7` · `x_leis_vivo.md:81`

**CONFERE — item 3, B3 ATELA, quanto ao escopo.** O item nomeia ATELA. A autorização não identifica TOLERANCIA como beneficiária. O rearme e os recibos `acc6adcd8` e `a6ed9bbd` estão [nao verificado]. `x_avais.txt:4` · `bin/disjuntor.py:250–251,2458`

## 5. COMBOIO-ESCOPO-1112-0015

**CONFERE — item (a).** Atribuição exclusiva das regras de intervalo à INTERVALO e cálculo da pausa parcial conforme o complemento. Persistem as divergências 1, 6 e 7. `x_avais.txt:6–7` · `x_leis_vivo.md:80`

**DIVERGENCIA 8 — item (b), flag exigida versus condição de cadastro.**

- Aval — `True` indeniza o suprimido e `False` representa pré-assinalado sem indenização. `x_avais.txt:7`
- A L-031 contém essa regra, mas seu ESTADO registra “leitura da flag adiada ate virar cadastro com trilha”. `x_leis_vivo.md:79`
- A cópia declara `default=False`, registra que a flag ainda não constitui cadastro declarado com trilha e mantém teste estrutural contra sua leitura pelo motor. `app/escala/models.py:108` · `app/core/juizes.py:1262–1266` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

O cumprimento da condição de cadastro com trilha está [nao verificado]. `x_leis_vivo.md:79`

**CONFERE — item (c), SDF.** A lei viva diz literalmente “sem esse cadastro a regra nao entra”. A origem nela indicada é o 2335, substituído integralmente pelo 0015, que conserva o conteúdo referente ao SDF. `x_avais.txt:6–7` · `x_leis_vivo.md:81`

**DIVERGENCIA 9 — item (d), alcance da pendência que barra o export.**

- Aval — “pendencia ou cadastro ausente” vira “nao sei” e “a porta do export barra com a lista”. `x_avais.txt:7`
- L-033 — “dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL, e a pergunta ao colab segue aberta sem bloquear”. `x_leis_vivo.md:83`
- A cópia contém isenção expressa para `FURO_PARCIAL` exclusivamente de pausa. O aval não distingue essa pergunta aberta das pendências que barram o export. `app/folha/export.py:1238–1253,1284–1299`

**DIVERGENCIA 10 — item (d), garantia de permanência no mensal e TXT.**

- Aval — “nunca tira o colab do mensal nem do TXT”, citando `folha/views.py:182`. `x_avais.txt:7`
- A linha 182 existe e chama o recálculo. A função usa `propagar_falha=False` por padrão, registra a exceção e executa `continue`. A montagem do TXT recebe os objetos devolvidos. `app/folha/views.py:181–188,234–237` · `app/ponto/services/fechamento.py:627–631,1529–1537`
- A classificação também pode emitir `status='fora'` por `cadastro_zero` ou `furo_espelho`. `app/folha/export.py:1062–1089`
- Na c10, o laudo registra **0,5 h gravada** com `extras_50=None` no leitor e ausência de ligação da lista de pendências ao portão. `x_verif_c10_r.md:11,42–43`

**DIVERGENCIA 11 — escritor exclusivo da pausa versus alterações da TOLERANCIA.**

- Aval — “INTERVALO-PRE-ASSINALADO-CONTRATO = escritor UNICO das regras de intervalo no comboio”. `x_avais.txt:7`
- Contrato da TOLERANCIA — proíbe mexer em `TOLERANCIA_INTRA_MIN` e restringe a obra à régua cadastrada de atraso e HE. `app/docs/PROMPTS.md:3635`
- C10 — o laudo identifica teto novo de HE acionado pela pausa suprimida, mudança do caso de **10/22 para 0/12** e do partido misto de **4 para 0 HE**. `x_verif_c10_r.md:13,31–34,38`
- A base da cópia calcula o limite mediante `min(_supr, self._intervalo_descontado_no_dia(quando))`. `app/ponto/motor_calculo_v2.py:2038–2056,3151–3157`

**CONFERE — divisão da PAR.** O 0015 devolve suas regras de intervalo à base e conserva dia do par, falta/DSR, pendência no partido e publicação sem veredito. A L-085 atribui jornada e DSR ao dia de início. O contraexemplo `verif_c35`, o esperado `600/0/90` e a tabela `verif_c44` estão [nao verificado]. `x_avais.txt:8–9` · `x_leis_vivo.md:119`

## Referências e limites da conferência

| Referência | Conferência |
|---|---|
| `validacao.py:610` do BACKLOG vivo | Endereço deslocado. A linha fecha uma pergunta. A declaração sobre tolerância encontra-se em `app/chamados/services/validacao.py:1240–1253`. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` |
| `BACKLOG.md:797` do dossiê | Endereço deslocado. A linha trata do integrador. O corte de tolerância está na 798. `x_dossie.md:53` · `app/docs/BACKLOG.md:797–798` |
| Cortes 361 e 620 | **CONFERE.** Tratam, respectivamente, da soma do cartão e da medição de tela. Seus vetos à tolerância pertencem a esses contextos. `x_cortes_obra.txt:1,3` · `app/docs/CORTES.md:361,620` |
| Certificação e dinheiro | **CONFERE.** A L-114 separa bateria e impacto. A L-113 × DINHEIRO 2 conserva a guarda e exige publicação prévia do impacto de ato de frota. `x_leis_vivo.md:156–158` |
| Evidência de execução | Brief original, PDF integral, DIFF sombra da competência 11, lista SDF, AUDITA-252, árvore integrada, suíte ORM e opus final [nao verificado]. `x_backlog_linha.txt:1` · `x_avais.txt:2,4,9` · `x_verif_c10_r.md:52` | [nao verificado]

**Resultado — 11 divergências numeradas.** O laudo c10 registra três bloqueios ainda abertos, referentes a pausa, publicação das pendências e seleção/defaults. `x_verif_c10_r.md:1–3`

Relatório apresentado nesta resposta, sem criação de `r.md`, conforme a restrição de somente leitura.

## 12/12 08:33 · sessao f031a4cc328a · PAR-PELO-TURNO · construtor · origem=Code

A p33 corrige os nove apontamentos do anexo em seis pontos. Removi o import sem uso e amarrei as oito capturas por argumentos padrão em cinco lambdas. Os dois imports locais de `marco_no_dia`, os casos de teste, os valores esperados e as asserções foram preservados. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:3) [nao verificado]

Os mutantes consistem em recolocar o import para provocar F401 e retirar, de cada lambda, os argumentos padrão adicionados para provocar B023. O relatório detalha as seis reversões. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:12)

Ruff, suíte, mutantes e equivalência em execução [nao verificado]. A mensagem de commit está no último bloco do relatório. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:23) [nao verificado]

_12616 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
