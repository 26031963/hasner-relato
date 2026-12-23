# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 01:25** · publicado em **23/12/2026 01:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 01:25 · sessao 9a021816fc37 · - · - · origem=Ronald (tmux)

### B, C e F — comandos pesados

| Comando | Mediana x_2 (13–22/12) | Leitura e gravação | Dependência e possibilidade interna |
|---|---:|---|---|
| `lavrar_he_pendente` | 1.588 s | Lê Empresa, Colaborador, DecisaoHE e espelho. Grava MetricaSnapshot e pode revogar DecisaoHE, com recálculo da folha. `app/ponto/services/he_pendente_lavrado.py:125-257`, `app/ponto/portas/he.py:511-550` | **DEPENDE DE ORDEM** após cartório/células e apuração dos furos. `app/config/crons.py:1684-1698`. Itera empresa, competência e colaborador. A corrente precede a anterior, inclusive pelo contrato de frescor. Empresas distintas são candidatas à divisão interna, com ganho [nao verificado]. `app/ponto/management/commands/lavrar_he_pendente.py:31-38`, `app/ponto/services/he_pendente_lavrado.py:156-183`, `:268-282`, `:362-371`. |
| `lavrar_cxr_do_motor` | 896 s | Lê Empresa, Batida, Colaborador, espelho e insumos do dono; grava MetricaSnapshot. `app/ponto/services/cxr_na_lista.py:53-118`, `:142-148` | **DEPENDE DE ORDEM**, especialmente cartório e vigia do fio, que deve ler a lavra anterior. `app/config/crons.py:1916-1925`. Medição por empresa/competência/colaborador é candidata forte à divisão interna, agregando os resultados antes da única gravação. `app/ponto/services/cxr_na_lista.py:62-139`. |
| `processar_cartorio` emp2,3,4 | 759 + 152 + 30,5 s | Lê Colaborador, CelulaDia, EscalaColaborador, Batida, ausência e chamados. Grava CelulaDia, chamados, justificativas e produz perguntas por evento. `app/ponto/management/commands/processar_cartorio.py:51-71`, `app/ponto/services/cartorio.py:1028-1049`, `:1138-1189`, `:1301-1397` | **DEPENDE DE ORDEM** por tabelas comuns e cron. Os três recortes de empresa são distintos. Dentro de cada empresa há trava da Empresa antes da do colaborador, limitando ganho concorrente. `app/ponto/services/cartorio.py:1064-1102`, `app/folha/export.py:601-614`, `app/config/crons.py:671`. Teto teórico de sobrepor emp3 e emp4 à emp2 é `(152+30,5)/60 = 3,04 min`, desconsiderando contenção. Ganho real [nao verificado]. |
| `selo_leitores_no_mesmo_numero` | 624 s | Lê Colaborador, CelulaDia, DiaPago, FechamentoMensal, exportação e DecisaoHE. Grava MetricaSnapshot, tentativas e retrato HE. `app/folha/porta_export.py:385-405`, `:532-548`, `:673-712`, `:795-806`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61`, `:265-269` | **DEPENDE DE ORDEM**, por cartório, HE e corrente CXR→selo. Itera alvos, anteriores antes de correntes, com trava por schema/empresa/competência. O contador de TXT abrange toda competência, logo as fatias não são integralmente independentes. `app/config/crons.py:1933-1935`, `app/folha/porta_export.py:950-1002`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:91-95`, `:187-213`, `:298-303`. |
| `esmeril_espelho` | 500 s | Lê vínculos, células, atas, batidas, turnos, ausências, chamados e exportação. Grava MetricaSnapshot e JSON. `app/ponto/services/esmeril_espelho.py:38-78`, `:109-127`, `:143-198`, `:227-233`, `:269-301`, `:367-401` | **DEPENDE DE ORDEM** após cartório e escritores de chamados. Medição por colaborador é candidata à divisão interna, preservando ordenação dos empates do top 5 e agregação global. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:269-302`. |
| `auditar_invariantes_chamados` | 487,5 s | Lê ChamadoColaborador, PerguntaDisputa, DisputaSupervisao, DecisaoPergunta, TurnoMaterializado, CelulaDia, FolgaDia, FuroDiario, LogAuditoria e placares. Grava HTML. `app/chamados/management/commands/auditar_invariantes_chamados.py:124`, `:266`, `:560-612`, `:1234`, `:1276`, `:1337-1338`, `:1557`, `:1880-1892` | **DEPENDE DE ORDEM** das escritas anteriores de chamados, disputas, perguntas e células. Divisão possível por invariantes de leitura, com fusão determinística dos resultados, amostras e código de saída. Independência integral e ganho [nao verificado]. `app/chamados/management/commands/auditar_invariantes_chamados.py:566-575`, `:1871-1897`. |

### Excesso de trabalho

- **HE e CXR** chamam repetidamente o espelho visual, que calcula do menor entre o piso cadastral e início pedido até hoje. Os consumidores filtram posteriormente os dias da competência. O próprio código registra 89 dias para uma competência de 31 na HE e a mesma lista ampla produzida para duas competências no CXR. Há trabalho fora do recorte comprovado. Reduzir a janela exige demonstrar igualdade dos resultados e contadores, inclusive de dias fora da competência. Ganho [nao verificado]. `app/ponto/services/espelho.py:1302-1335`, `app/ponto/services/he_pendente_lavrado.py:76-87`, `app/ponto/services/cxr_na_lista.py:71-99`.
- **Selo** repete `cartao_x_txt_divergentes`, contador de toda a competência, para cada empresa. A lógica atual conserva o maior valor entre medições em instantes diferentes. Reutilizar uma medição mudaria essa testemunha. Ganho [nao verificado], requer tempos por contador e prova de equivalência temporal. `app/folha/porta_export.py:690-701`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-63`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:298-303`.
- **Cartório** percorre todo histórico das células passadas para detectar alterações de insumos, inclusive retroativas. Os três comandos têm universos distintos por empresa. A segunda leitura dentro do mesmo ato atende à ordem lavra→ata→fio→releitura quando há emissão. Cortar a janela ou retirar essa releitura muda a prova. `app/ponto/management/commands/processar_cartorio.py:3-13`, `:47-71`, `app/ponto/services/cartorio.py:1193-1228`.
- **Vigia do fio** repete `contador_fio_mudo` usado antes por `disparar_perguntas_competencia`. A identidade da função é comprovada. As duas medições ocorrem em pontos diferentes da sequência x_5, com comandos intermediários. `app/chamados/management/commands/disparar_perguntas_competencia.py:77-101`, `:192`, `app/chamados/management/commands/vigiar_fio_morto.py:191-207`, `:253-255`.
- O F1 da auditoria também mede fio mudo, mas percorre todos os chamados vivos, enquanto o mencionado contador usa intervalo de datas. F2 e o vigia de viva em disputa fechada também têm universos e consequências próprias. `app/chamados/management/commands/auditar_invariantes_chamados.py:1661-1685`, `:1799-1804`, `:1894-1897`, `app/chamados/management/commands/vigiar_fio_morto.py:195`, `:224-227`.

A otimização mais promissora para investigar é reduzir o custo de obtenção dos insumos do espelho para HE/CXR preservando todas as saídas. Os dois comandos representam `(1588+896)/60 = 41,4 min` de trabalho mediano por noite, conforme x_2. A fração recuperável é [nao verificado].

## 23/12 01:25 · sessao ec2ebbe39511 · - · - · origem=Ronald (tmux)

**A saída de origem já existe na skill raias-e-pouso.** Ela disciplina a criação de cópias e o pouso. A linha com selo exigida pelo aval completa essa conduta com a limpeza no mesmo ato. `.claude/skills/raias-e-pouso/SKILL.md:36-50`, `app/docs/BACKLOG.md:3021`, `x_3_aval.txt:1`

- **Com selo textual reduzido:** atende ao PRONTO avalizado e ao MENOS-E-MAIS. O alcance efetivo do comparador está demonstrado no anexo s6. `CLAUDE.md:179-184`, `bin/tests/test_copias_por_obra.sh:4-7,41-61` (conforme x_1).
- **Sem selo:** economiza esforço, mas descumpre entrega obrigatória. `app/docs/BACKLOG.md:3021`, `CLAUDE.md:166-171`
- **Retenção existente:** opera sobre cópias `codex_ws` de hashes sem uso há mais de 48 horas, protege worktrees registradas e seus HEADs. Seu produtor não implementa teto por obra nem limpeza integral no pouso. `bin/retencao_disco.py:6-17,193-231,529-532`. A alteração desse arquivo está expressamente vedada pelo aval. `x_3_aval.txt:1`

A máquina e a lista no RELATO atendem ao ato pontual condicionado ao `!`. A linha com selo atende à prevenção na origem. `app/docs/CORTES.md:842`, `app/docs/BACKLOG.md:3021`

## 23/12 01:25 · sessao d06ea175a0c0 · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: verde | proximo: executar a leitura das cinco perguntas pela fila vigente | onde: CLAUDE.md:208-214 [nao verificado]

## 1. Conferência contra a lei viva

**Nenhum bloqueio à leitura solicitado pelo aval.**

| Lei ou corte | Conferência | Trecho decisivo |
|---|---|---|
| ENTRADA-DE-OBRA | Verde. O aval pede medida anterior à decisão de abertura. | `CLAUDE.md:258-259` — “nenhuma obra nova abre [...] sem o Codex responder, com arquivo:linha”. | [nao verificado]
| LEI-PELO-CODEX | Verde. O aval contém expressamente `corte Ronald`. | `CLAUDE.md:214` — “valem como ordem nos seus limites”. | [nao verificado]
| CODEX item 2 | Verde. A conferência e a investigação pertencem ao escopo autorizado. | `CLAUDE.md:327-329` — “leitura de codigo [...] leitura de LOG”. | [nao verificado]
| SOMBRA-NAO-CABE-ENCURTAR-O-BLOCO | Verde. A medida deve preservar a cobertura e investigar a origem do crescimento. | `app/docs/CORTES.md:604` — “medir por comando” e “cura na origem, nao na agenda”. |
| BANCO SOMBRA | Verde. A leitura dos registros é compatível com a conduta. | `CLAUDE.md:159` — “so `bin/sombra.sh --refazer`, nunca scripts/restore_tenant.sh”. |

O item (3) pode identificar quem construiria futuramente. `bin/sombra.sh` pertence ao Codex construtor, enquanto `bin/deploy.sh` e `app/config/crons.py` pertencem ao opus. A lista vigente está em `bin/codex_pergunta.sh:338-359` e `CLAUDE.md:330-335`.

A alteração do selo v12.2 e a dispensa efetiva do leitor independente estão [nao verificado].

## 2. Registros citados

Todos os registros nomeados no aval existem na cópia.

| Registro | Linha atual na cópia | Trecho literal |
|---|---|---|
| CRON-NAO-CABE-SOMBRA-155-MIN | `app/docs/BACKLOG.md:890` | “NAO ABRE AGORA (entrada do Codex 22/12, entrada/r.md)” |
| SOMBRA-NAO-CABE-ENCURTAR-O-BLOCO | `app/docs/CORTES.md:604` | “(c) com medida antes” |
| SOMBRA-NAO-CABE-ANTES-DO-VIZINHO | `app/docs/BACKLOG.md:885` | “instrumento POUSADO 28/10” |
| CRON-NAO-CABE-SOMBRA-87-MIN | `app/docs/BACKLOG.md:886` | “NO AR SEM EFEITO 12/12 17:53” |
| SOMBRA-DA-VIRADA-0412-0610 | `app/docs/BACKLOG.md:889` | “ensaio do dia logo apos 00:00” |
| SOMBRA-PORTAO-POR-COMANDO | `app/docs/BACKLOG.md:920` | “registrada -- instrumento” |
| PAR-RELAMPAGO-RETROATIVO-27-11-A-10-12 | `app/docs/BACKLOG.md:891` | “registrada, NAO roda” |

No anexo x_2, o corte de outubro aparece na linha viva 609. Na cópia, permanece na 604, como citado pelo aval.

O instrumento de medição por comando está implementado. `bin/sombra.sh:511` grava a duração e `bin/sombra.sh:524` conserva o histórico diário em `resultado_hist`. A existência dos resultados de cada noite está [nao verificado].

## 3. Omissões — fila

| Registro omitido | Relevância para a leitura |
|---|---|
| `app/docs/BACKLOG.md:885` | A SOMBRA-NAO-CABE-ANTES-DO-VIZINHO consta expressamente como “ACONTECE -> VIVA”. Continua pertinente. |
| `app/docs/BACKLOG.md:2114` | SOMBRA-NAO-CABE-2 registra “motor NO AR [...] (~139 s/dia)” e etapas restantes da cura de outubro. |
| `app/docs/BACKLOG.md:2483` | CUSTO-DE-COORDENACAO-SOMBRA-PORTAO-X-MEDIDA registra que “refazer a sombra de medida” pode apagar o verde do portão. Importa para contar esperas de pouso. |
| `app/docs/BACKLOG.md:2892` | SOMBRA-LEITURA-V3 trata de “sondas de leitura concorrentes na sombra”, com pendências de isolamento. Importa para examinar paralelismo. |
| `app/docs/BACKLOG.md:3016` | CRON-FILA-DO-LAUDO-C26 registra “carimbo da sombra que falha ao gravar devolve 0” e “trava da sombra presa as 00:13”. |
| `app/docs/CORTES.md:1094-1096` | CODEX-SO-CONSTROI-V2 atribui a leitura comum ao opus até 26/12. A conferência de aval permanece com o Codex. A ordem específica do novo corte autoriza esta leitura pelo Codex, conforme `CLAUDE.md:214`. |

Há ainda uma divergência de data entre `app/docs/BACKLOG.md:3529`, que menciona 24/12, e a linha 890, que menciona 25/12. O código inclui o próprio dia do limite na janela de sete dias (`bin/crons_duracao.py:78-91`). Portanto, a amostra de 17/12 sai em 25/12. O resultado efetivo do check está [nao verificado].

Essas omissões complementam a investigação sem impedir sua execução.

## 4. O ensaio segura pouso e bateria de host? [nao verificado]

**Pouso — confirmado pelo código.** [nao verificado]

- `bin/deploy.sh:144-145` — `elif ! bash "$RAIZ/bin/sombra.sh" --conferir; then` seguido de `falhou "sem ensaio verde de hoje"`.
- `bin/sombra.sh:546` — recusa se faltar carimbo.
- `bin/sombra.sh:563-567` — verifica a existência do banco de ensaio pelas migrations e exige `[ "$dia" = "$HOJE" ] && [ "$st" = "OK" ]`.
- `bin/deploy.sh:230-238` — prevê as exceções `--reload-agendado` e `--sem-sombra "motivo"`.

O portão por comando previsto em outubro permanece registrado, enquanto o deploy examinado exige o carimbo geral do dia. `app/docs/BACKLOG.md:920` e `bin/deploy.sh:144`.

**Bateria de host — existe regra escrita específica.**

- `app/docs/CORTES.md:1002` — “a host_cb1c so larga perto de 02:45, depois do ensaio da sombra”.
- `app/docs/CORTES.md:1044-1046` — corte TEMPO-NAO-PARA-O-CB1-V2, vigente até o pouso do cb1: “Cada rodada so larga com a VM sem Codex, sem sombra e carga abaixo de 5”.

A espera dessa bateria tem fundamento em corte registrado. Uma guarda mecânica universal que obrigue toda bateria de host a esperar o ensaio está [nao verificado]. A função de execução dos selos, em `bin/suite_impacto_host.sh:16-55`, aplica os tetos individuais.

**Limite da evidência:** a espera específica do `pouso_dois`, as durações noturnas desde 04/12, a frequência das esperas e os respectivos minutos estão [nao verificado]. Esses números dependem dos registros de produção ausentes do anexo.

**Verde para a leitura, observada a vez da VM estabelecida em `app/docs/CORTES.md:1046-1049`.**

## 23/12 01:24 · sessao 14cd3fd21489 · - · - · origem=Ronald (tmux)

(5) Foram mensuráveis **9 pousos, 781min08s de espera acumulada, mediana de 95min21s**. Há outros dois casos com espera registrada, mas duração completa indisponível. Fontes: `app/logs/placar.jsonl` (x_1) e lançadores e provas de x_4.

| Noite | Obra | Pronto | Fim do ensaio | Espera |
|---|---|---|---|---:|
| 10 | VERMELHO-DE-BASE | 06:03:43 | 06:17:54 | 14min11s |
| 14 | ESPURIA-TELA-RETRATADA-UM-JEITO | [nao verificado] | 02:21:53 | [nao verificado] |
| 14 | O143, via fila | 01:46:15 | 02:21:53 | 35min38s |
| 17 | TESTE-RETRATADA-INTERMITENTE | 00:45:23 | 02:47:50 | 122min27s | [nao verificado]
| 17 | ORFAOS-DOS-CENSOS-DE-HOST | 00:45:23 | 02:47:50 | 122min27s |
| 18 | BO-[nome]-DESTRAVA | 00:55:10 | 02:29:12 | 94min02s |
| 19 | PREVISTO-ZERADO-SEM-GUARDA | 00:23:52 | 02:31:51 | 127min59s |
| 19 | AVISO-ABONO-EM-DIA-TRABALHADO, via fila | 00:37:21 | 02:31:51 | 114min30s |
| 19 | ORFAS-VOLTOU, via fila | 01:37:18 | 02:31:51 | 54min33s |
| 21 | P14 mi7a2c | 01:06:06 | 02:41:27 | 95min21s |
| 23 | SELOS-LENTOS-CENSO-300 | 00:40:03 | [nao verificado] | Em curso, ≥41min44s |

Subtotal até 12/12 de 14min11s. Subtotal de 13 a 22/12 de 766min57s. As recusas estão separadas conforme abaixo.

| Noite | Recusa | Hora | Re-pouso | Intervalo | [nao verificado]
|---|---|---|---|---:|
| 04 | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO c17 | 00:39:56 | 03:42:17 | 182min21s |
| 06 | RAZAO-DA-SOBRA c39, revert | 00:15:12 | [nao verificado] | [nao verificado] |
| 06 | RAZAO-DA-SOBRA c40 | 01:23:40 | [nao verificado] | [nao verificado] |
| 07 | BECO-FIO-FECHADO-CELULA-ABERTA | 00:39:33 | 05:31:14 | 291min41s |
| 10 | VERMELHO-DE-BASE c8 | 06:02:22 | 06:18:59 | 16min37s |
| 14 | ESPURIA-TELA-RETRATADA-UM-JEITO j1 | 00:06:11 | 02:23:10 | 136min59s |

São seis tentativas recusadas, quatro intervalos até re-pouso mensuráveis, totalizando 627min38s. Fontes: `logs/deploy/historico.log` e os `deploy.log`/`deploy_revert.log` de x_4.

Em dez das vinte noites não consta espera ou recusa (05, 08, 09, 11, 12, 13, 15, 16, 20 e 22/12). Ausência absoluta de espera nessas noites [nao verificado].

## 23/12 01:24 · sessao 28a5fabca4a9 · - · - · origem=Ronald (tmux)

**A e E.** Não há ganho comprovado ao paralelizar etapas inteiras. A restauração precede a captura de classificação por nome, as máscaras escrevem tabelas em comum e o selo depende da conclusão das máscaras. É possível estudar a divisão interna da máscara 2 e do selo e a sobreposição das consultas independentes da divergência. Ganhos reais [nao verificado]. `bin/sombra.sh:327-432`, `bin/sombra_mascara.py:51-98`, `bin/sombra_mascara_pessoal.py:16-65`, `bin/sombra_selo_pessoal.py:23-90`.

A mediana da máscara 2 entre 13 e 22/12 é 319 s. O tempo fora da soma dos comandos, após aquisição da trava do bloco, tem mediana de 97 s (1,62 min), incluindo reposições da lavra, inicialização e encerramento. Em 23/12 os primeiros 37 comandos somam 3640 s em 3680 s corridos, diferença de 40 s. O custo isolado de inicialização do Django [nao verificado]. Anexos x_1 e x_3, `bin/sombra.sh:504-511`.

A amostra de CPU registra aproximadamente 80–84% no processo e 16–21% no banco. O teto é de uma CPU, com compartilhamento das quatro threads de teste. Ganho decorrente de aumentar o teto [nao verificado]. Anexo x_6, `bin/sombra.sh:182-190`, `bin/recursos.sh:30-41`.

**Construtor:** Codex para `bin/sombra.sh`, máscaras, selo e recursos. Opus para `app/config/crons.py`. `bin/codex_pergunta.sh:317-359`. Concorrência exige revisão proporcional, e o teto da obra precisa estar escrito. `CLAUDE.md:176-181,255-283`.

**NAO VALE** abrir obra de paralelização estrutural pelos dados disponíveis. A economia demonstrável permanece limitada e a equivalência da execução paralela carece de prova. A cura da escala na origem corresponde ao corte registrado em `app/docs/CORTES.md:604`.

## 23/12 01:24 · sessao f41e08de15af · - · - · origem=Ronald (tmux)

Corte de outubro conferido. A medição por comando foi implantada em 28/10, as curas de escala tiveram entregas parciais e o portão por comando continua registrado sem implementação. A virada entrou em operação em 13/12, enquanto a trilha B ainda está aberta. Fontes e ressalvas encaminhadas ao agente principal.

## 23/12 01:14 · sessao d7337af139aa · TELA-DO-COLAB-NAVEGADOR-V2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, suite e M1–M7; opus verificar | onde: app/templates/chamados/meu_atendimento.html:573

## Cura entregue

- Transporte único por `fetch`, com `FormData`, CSRF e `HX-Request`, pelos dois caminhos de submissão. `app/templates/chamados/meu_atendimento.html:573,638`
- Trava compartilhada pelos formulários da mesma pergunta. `app/templates/chamados/meu_atendimento.html:575-585`
- Limite de 15 segundos, tratamento de resposta incerta, recusa, 403, sessão expirada e resposta inesperada. `app/templates/chamados/meu_atendimento.html:510-524,596-633`
- GET protegido com URL exclusiva por consulta, validação do HTML completo e atualização voluntária em caso de falha. `app/templates/chamados/meu_atendimento.html:545-570,651-665`
- Remontagem do relógio e das submissões nos cartões novos, com liberação pelo Voltar. `app/templates/chamados/meu_atendimento.html:291-333,638-687`

A identidade da pergunta já está disponível pelo destino comum dos formulários irmãos. `app/templates/chamados/partials/_card_atendimento.html:80,174`

Quando envios de perguntas diferentes se sobrepõem, a atualização do conteúdo fica disponível por toque voluntário, preservando respostas ainda em curso. `app/templates/chamados/meu_atendimento.html:622-630`

## RED-CERTO

Os testes HTTP foram escritos antes da cura. O servidor de teste distingue chegada do POST, gravação e corte da conexão TCP. `app/core/tests/test_tela_do_colab_navegador_chromium.py:107-243`

A tentativa de RED terminou em `ModuleNotFoundError: No module named 'django.http'`. A execução após a cura encontrou o mesmo impedimento. Chromium também está ausente do PATH. **RED por asserção, verde e mutantes permanecem [nao verificado].** `app/core/tests/test_tela_do_colab_navegador_chromium.py:18,35`

Falhas esperadas na BASE, sujeitas à confirmação pelo Code:

| Caso | Asserção que deve reprovar | Onde |
|---|---|---|
| `offline_antes` | Documento preservado, aviso e botão livre | `app/core/tests/test_tela_do_colab_navegador_chromium.py:411` |
| `rede_cai_durante` | Documento preservado após corte durante POST | `app/core/tests/test_tela_do_colab_navegador_chromium.py:418` |
| `commit_sem_resposta` | Tela preservada, aviso de incerteza e uma gravação | `app/core/tests/test_tela_do_colab_navegador_chromium.py:424` |
| `demora_sem_resposta` | Botão livre após o prazo | `app/core/tests/test_tela_do_colab_navegador_chromium.py:433` |
| `commit_sem_get` | Documento preservado e atualização disponível, inclusive com cache antigo e HTML incompleto | `app/core/tests/test_tela_do_colab_navegador_chromium.py:439` |
| `recusa_csrf_sessao` | Documento preservado, botão livre e aviso correspondente | `app/core/tests/test_tela_do_colab_navegador_chromium.py:457` |
| `duplo_toque_irmaos` | `travados == [True, True]` | `app/core/tests/test_tela_do_colab_navegador_chromium.py:471` |
| `dois_caminhos` | Documento original preservado após confirmação e atualização | `app/core/tests/test_tela_do_colab_navegador_chromium.py:480` |

### Asserções existentes

Todas foram preservadas. A observação dos POSTs com script passou de `formdata` à entrada de `fetch`, incluindo o valor efetivamente serializado. O cenário sem script mantém a observação nativa e ganhou a conferência HTTP. `app/core/tests/test_tela_do_colab_navegador_chromium.py:534,602-612,636-662`

## Mutantes a executar pelo Code

Todos com resultado [nao verificado].

| Mutante | Patch para apagar a regra | Teste que deve matá-lo | [nao verificado]
|---|---|---|
| M1 | Substituir o transporte por `HTMLFormElement.prototype.submit.call(f)`. | `test_offline_antes`, linha 411 |
| M2 | Consultar `navigator.onLine` e efetuar submissão nativa quando online. | `test_rede_cai_durante`, linha 418 |
| M3 | Repetir uma vez o mesmo POST após rejeição do primeiro `fetch`. | `test_commit_sem_resposta`, linha 424 |
| M4 | Usar o formulário como chave da trava e desabilitar somente seu botão. | `test_duplo_toque_irmaos`, linha 471 |
| M5 | Aceitar `r.ok` como confirmação de registro e prosseguir à atualização. | `test_recusa_csrf_sessao`, linha 457 |
| M6 | Substituir `atualizarTela` por `location.reload()`. | `test_commit_sem_get`, linha 439 |
| M7 | Remover a atribuição de `f.submit` em `montarEnvios`. | `test_dois_caminhos`, linha 480 |

Locais dos patches em `app/templates/chamados/meu_atendimento.html:545,573,609,645`. As linhas dos testes correspondem a `app/core/tests/test_tela_do_colab_navegador_chromium.py`.

## Censo dos leitores

Pela leitura, somente os dois testes Chromium existentes precisaram adaptar a observação. Os demais leitores identificados têm previsão de resultado preservado [nao verificado]. [nao verificado]

- Formulários, vitalidade, toque e estado da resposta — `app/chamados/tests/test_contract_pergunta_viva.py:171`, `test_e3_item1b.py:147`, `test_f7_validada_conservada.py:61`, `test_hx_simetria_toque.py:94`, `test_exibicao_so_viva.py:83`, `test_e3_catraca_respondedores.py:479`.
- Cartões, abas e rótulos — `app/chamados/tests/test_abas_a_tela_separa.py:39`, `test_rotulo_do_estado_um_nome.py:78`, `test_item21_a_tela_rotula_por_chamado.py:23`, `test_o318_dia_misto_projecao_por_marco.py:276`, `test_o318_card_nao_oferece_o_que_a_porta_recusa.py:259`, `test_solicitacoes_no_app.py:29`.
- Renderização e cascas — `app/chamados/tests/test_meu_atendimento_caracterizacao.py:41`, `test_reabrir_recusado_nao_mostra_o_fio.py:128`, `test_e4c_f5_82c3c_cartao_misto.py:723`, `app/core/tests/test_casca_telas_colab.py:42`, `test_gestao_campo.py:118`.
- Anexo — `app/ponto/tests/test_anexar_ui_colab.py:42`.
- Contratos gerais de templates e JavaScript — `app/chamados/tests/test_contract_js_colab_legado.py:8`, `app/core/tests/test_hx_nao_se_captura_no_load.py:67`, `test_selo_volta_ao_contexto.py:412`, `test_contract_template_bem_formado.py:162`, `test_todo_template_compila.py:44`, `test_contract_static_no_manifest.py:45`.

A análise estática confirmou a sintaxe Python e JavaScript dos trechos alterados, além das posições dos includes exigidas pelo teste O318, nas linhas 127 e 144 do template. A execução da suíte permanece [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/templates/chamados/meu_atendimento.html:573, testemunha=app/core/respostas.py:176-181, RED=app/core/tests/test_tela_do_colab_navegador_chromium.py:411-490 [nao verificado], quem-mais-le=censo acima, juizes novos=0, padrao=Timeout/Deadline Event (app/docs/GLOSSARIO.md:18).

Perguntas de lei = 0. Certificação pelo Code, verificação final pelo opus e smoke do iPhone pelo Ronald pendentes [nao verificado].

## 23/12 01:12 · sessao 049c1a2f2de6 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar RED-CERTO, mutantes e DIFF na sombra | onde: app/ponto/services/fechamento.py:327

## Entrega

Cura construída nos 11 arquivos autorizados.

**LEI-AKITA — juizes novos=0; padrao=Single Source of Truth.** Catraca medida na cópia: J=25, B1=44, 47 derivações, 95 ocorrências, zero registros novos ou obsoletos. `app/ponto/tests/test_contract_no_batida_date.py:427`, `app/core/tests/test_medida_turno_do_par.py:140`.

### U1–U5

- **U1:** a seleção da borda exige o dono do dia julgado. Consulta a célula carregada ou a vigência. `app/ponto/services/fechamento.py:218`, `:327`.
- **U2:** espelho entrega o DNA da geometria ao motor. Folha amplia em dois dias a consulta existente de células. A apresentação conserva o recorte solicitado. `app/ponto/services/espelho.py:1120`, `:1204`, `:1277`, `app/ponto/services/fechamento.py:794`.
- **U4:** retirados os dois juízos da virada e a carga adicional de suas bordas. Os pares de vínculos distintos agora chegam a chamadas diferentes do motor. A herança de seis horas continua no cálculo dentro de cada vínculo. `app/ponto/services/fechamento.py:327`, `:358`, `app/ponto/motor_calculo_v2.py:2800`. Equivalência integral em produção [nao verificado].
- **U5:** calendário entrega mapa e marcas da mesma carga, com cópias para apuração. As duas portas recusam o fornecimento isolado de um dos argumentos. `app/ponto/turnos.py:3411`, `app/colaboradores/services/calendario.py:789`, `app/ponto/services/espelho.py:393`, `:1084`.
- **O85:** as cópias são tiradas antes das fatias e recortadas para a janela órfã. A leitura principal antecede o mapa, portanto uma inserção posterior não aumenta o universo de PKs da apuração. A consulta fresca e `_novas_sem_resposta` saíram. `app/ponto/services/fechamento.py:831`, `:1002`.

## U3 — limite declarado

Sem DNA em ambos os dias da troca, o motor pode atribuir os 300 minutos ao dia anterior e descartá-los pela guarda da fatia. O trecho responsável está em `app/ponto/motor_calculo_v2.py:976`, `:2798`, `:2847`.

| Caso sem células | Vínculo anterior | Vínculo novo |
|---|---:|---:|
| Resposta antiga congelada | 540 min | 0 min |
| Resultado esperado com U1 isoladamente | 240 min | 0 min |
| L-132 | 240 min | 300 min |

O caso ganhou declaração em log, com `etapa=motor`, e teste próprio. O saldo de 300 minutos continua dependente de aval para o motor. `app/ponto/services/fechamento.py:365`, `app/ponto/tests/test_ramo2_heranca_vao.py:946`. Execução do caso final [nao verificado].

## RED-CERTO e U7

Os testes foram escritos antes da cura, com ajustes posteriores nas fixtures. Os dois primeiros REDs têm resultado da BASE fornecido em x_3. Os restantes têm falha esperada pela leitura estática. [nao verificado]

| Caso | Asserção que cobra a regra |
|---|---|
| Vizinho das 09h | Janeiro vazio no espelho. BASE publica 468 min indevidos — `app/ponto/tests/test_o85_buraco_de_vinculo.py:558` |
| Vizinho das 00h02 | Janeiro vazio no espelho. BASE publica 468 min indevidos — `app/ponto/tests/test_o85_buraco_de_vinculo.py:562` |
| Mesma competência | Controle de 468 min, verde na BASE conforme x_3 — `app/ponto/tests/test_o85_buraco_de_vinculo.py:567` |
| Corte 2 | Dezembro 468, janeiro zero — `app/ponto/tests/test_o85_buraco_de_vinculo.py:576` |
| Dois pares no mesmo dia físico | 468 e 240 min em competências distintas — `app/ponto/tests/test_o85_buraco_de_vinculo.py:582` |
| B antes, A depois | 240 + 300 = 540 min — `app/ponto/tests/test_o85_buraco_de_vinculo.py:620` |
| DNA da véspera no espelho | Par isolado de 300 min recuperado caso falte o DNA na carga — `app/ponto/tests/test_o85_buraco_de_vinculo.py:628` |
| DNA da véspera na folha | Janeiro recebe 300 min no corte 2 — `app/ponto/tests/test_o85_buraco_de_vinculo.py:635` |
| Registro intercalado no O85 | Fotografia conserva 240 min e próximo ato soma 480. Aviso indevido derruba a asserção — `app/ponto/tests/test_o85_buraco_de_vinculo.py:640` |
| Registro intercalado no calendário | Somente a PK da entrada chega à apuração. Grade e Flip conservam a marca original — `app/colaboradores/tests/test_calendario_le_dia_pago.py:329` |

Valores efetivos da BASE dos novos casos, além da PROVA_B1 fornecida, [nao verificado].

## U6 — asserções alteradas

| Caso | Antes | Depois e conta |
|---|---|---|
| Noturno/diurno, diurno/noturno, comercial e partido | 540/0 min | 240/300 min, 22–02 e 06–11. `app/ponto/tests/test_ramo2_heranca_vao.py:483`, `:502` |
| Banco comercial | 9 − 4 − 44×2/7 | 4 − 0 − 44×2/7 = −8,57 h na fatia antiga. `app/ponto/tests/test_ramo2_heranca_vao.py:588` |
| Reflexo comercial | 4 h | 0 h, pela ausência de extras nos 240 min da fatia antiga. `app/ponto/tests/test_ramo2_heranca_vao.py:593` |
| Resumo | 9/0 h, dois/zero turnos | 4/5 h, um turno por dia. `app/ponto/tests/test_ramo2_heranca_vao.py:797` |
| Feriado da virada | 540 min no dia 20 como folga trabalhada | 240 min no dia 20 e 300 min no feriado do dia 21, classificados em suas respectivas rubricas. `app/ponto/tests/test_ramo2_heranca_vao.py:888` |
| Geometria com retratada | Mesmo lote nas duas fatias | 180 e 240 min, com as PKs próprias de cada fatia. `app/ponto/tests/test_premarcacao_sem_marcos.py:412` |
| Geometria D5 | Mesmo lote nas duas fatias | Único par positivo de 300 min, pertencente ao vínculo seguinte. `app/ponto/tests/test_premarcacao_sem_marcos.py:433` |

Os dublês de troca receberam DNA da véspera e do dia seguinte. `app/ponto/tests/test_ramo2_heranca_vao.py:411`.

## Mutantes para a sessão

| Mutante | Patch a aplicar | Asserção que deve matá-lo |
|---|---|---|
| M1 | Restaurar admissão incondicional do dia julgado na borda | 240/300 nas fatias — `app/ponto/tests/test_ramo2_heranca_vao.py:483` |
| M2 | Restaurar `motor.celulas_alimentadas = _celulas` no espelho | 300 min na competência seguinte — `app/ponto/tests/test_o85_buraco_de_vinculo.py:628` |
| M3 | Restaurar `_env_ini, _env_fim` na consulta de células da folha | 300 min no corte 2 — `app/ponto/tests/test_o85_buraco_de_vinculo.py:635` |
| M4 | Restaurar consulta fresca do O85, incluindo tratamento de PK desconhecida | Ausência do aviso — `app/ponto/tests/test_o85_buraco_de_vinculo.py:666` |
| M5 | Remover `batidas_da_carga` da chamada do calendário | `apurar.assert_called_once()` — `app/colaboradores/tests/test_calendario_le_dia_pago.py:387` |
| M6 | Retirar `copy(b)` das marcas fornecidas pela carga | Preservação do tipo e dos atributos das instâncias originais — `app/colaboradores/tests/test_calendario_le_dia_pago.py:394` |

Morte dos seis mutantes [nao verificado].

## Quem mais lê

| Leitor | Efeito |
|---|---|
| Espelho | Apuração pelo dono do dia e DNA das bordas. `app/ponto/services/espelho.py:1324` |
| Porta de exportação | Comparação dos períodos apurados com DiaPago recebe a cura. `app/folha/porta_export.py:77` |
| Autorização HE | A medição anterior e posterior recebe a nova apuração. `app/ponto/services/autorizacao_he_periodo.py:96` |
| diff_calculador | Recebe a composição corrigida, inclusive no percurso que seleciona resultados do fechamento. `app/ponto/management/commands/diff_calculador.py:150` |
| diff_janela_he | Recebe as rubricas recompostas pelas fatias. `app/ponto/management/commands/diff_janela_he.py:59` |
| aplicar_09_he_intra | A função de medição recebe os mesmos resultados corrigidos. `app/ponto/management/commands/aplicar_09_he_intra.py:87` |

## Verificação e pendências

- Sintaxe dos 11 arquivos conferida.
- Cinco selos sem banco executados com sucesso, incluindo `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:55`, `:81`, `:108`, `:119` e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:785`.
- Tentativa ampliada de 109 testes interrompida por 38 erros de importação de Django. [nao verificado]
- REDs com banco, suíte inteira, teto medido de consultas e DIFF por pessoa das competências 10, 11 e 12 nas quatro empresas [nao verificado]. [nao verificado]

Construção entregue para certificação pelo Code e pelo opus verificador. O limite U3 de 300 minutos permanece declarado. Nenhuma operação sobre competência entregue foi executada.

## 23/12 01:01 · sessao 85dd9a5d96a3 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval com vigencia apos o pouso_dois | onde: x_1_aval.txt:3 [nao verificado]

As referências aos anexos usam a numeração das linhas dos textos transcritos, excluídos os cabeçalhos. Os arquivos originais em `logs/` estão [nao verificado].

## 1. Vermelhos da conferência anterior

Os quatro pontos foram respondidos.

| Ponto | Trecho literal decisivo | Resultado |
|---|---|---|
| PARALELO, item (3) | “o passo de Codex do PRODUTO larga quando estiver pronto” (`x_1_aval.txt:3`) | Resolvido |
| FATIA-B, item (1) e Proibido | “com bateria de host rodando ou na fila, nao larga” e “abrir Codex na VM com bateria de host rodando ou na fila”, ambas expressamente emendadas (`x_1_aval.txt:3`, `app/docs/CORTES.md:1329,1334`) | Resolvido |
| Volta do meio | “a segunda rodada repete a volta inteira, nao so a bateria” (`x_1_aval.txt:4`) | Resolvido |
| APROVA-DIFF por obra | “um recibo APROVA-DIFF por obra, do diff que entra no ar” (`x_1_aval.txt:5`, `bin/disjuntor.py:2655–2656`) | Resolvido |

**Fila de citação.** A frase “na bateria de host nada larga na VM” coincide com o resumo de `app/docs/PROMPTS.md:4199`. O literal do PARALELO é “DURANTE UMA BATERIA DE HOST vale a REGRA DO TETO inteira: nada novo larga na VM, nem Codex”. A segunda determinação está corretamente identificada pelo V2: “O passo de Codex do PRODUTO fica escrito e pronto durante a bateria e larga no mesmo turno em que ela gravar o rc” (`x_2`, PARALELO, linha 4). A diferença de redação permite identificar inequivocamente a emenda (`x_1_aval.txt:3`).

## 2. Filas do item (6)

As três ambiguidades apontadas anteriormente foram resolvidas (`x_1_aval.txt:8`).

- **Três primeiras baterias:** “as 3 primeiras baterias que TERMINAREM sob esta regra, pela hora do fim”.
- **Três quedas recuperadas:** “Se 2 ou 3 delas cairam”. A definição de queda exige reprovação na primeira rodada e aprovação na segunda.
- **Bateria já iniciada:** “a que ja estiver rodando termina pela regra com que largou”.

As baterias que largarem depois do disparo voltam à REGRA DO TETO DE HOST desde a primeira rodada (`x_1_aval.txt:8`).

## 3. Restrições remanescentes

Na leitura da lei viva, não encontrei outra vedação geral à coexistência de Codex e bateria na primeira rodada, além das expressamente emendadas. Os seguintes cortes merecem distinção pelo alcance literal.

- **ESMERIL-VOLTA-SOZINHA-V2:** “A VM fica so da ESMERIL enquanto a bateria de selos de host dela roda”. O registro específico está marcado “cumprido 18:09: bateria de host da a11 verde (143 selos), trava solta” (`app/docs/CORTES.md:909`).
- **REGRA-DO-TETO-CB1B:** “Ate a bateria terminar: nao abrir nada novo na VM”. A restrição pertence à host_cb1b (`app/docs/CORTES.md:998`).
- **TEMPO-NAO-PARA-O-CB1-V2:** “vale ate o pouso do cb1”. A cópia registra “cb1 no ar 03:26, condicao cumprida” (`app/docs/CORTES.md:1044`, `app/docs/RELATO.md:136`).
- **FATIA-B:** permanece a condição específica “Larga so depois que as duas baterias de host de hoje (skill e ESMERIL p4) e os pousos encadeados delas terminarem”. A cópia registra p4 no ar às 22:55 e o contrato da fatia b já escrito. Essa condição particular está satisfeita no registro (`app/docs/CORTES.md:1329`, `app/docs/BACKLOG.md:3017`).
- **QUEIMA-OPUS:** “ate 5 de uma vez, carga acima de 8 cai para 3”. Continua sendo limite aplicável ao despacho Opus (`app/docs/CORTES.md:1098`).

**Fila de precisão.** O OMITI do V2 atribui ao REGRA-DO-TETO-CB1B vigência até o pouso do cb1. O seu prazo literal é o término da bateria (`x_1_aval.txt:14`, `app/docs/CORTES.md:998`).

## 4. Compatibilidade das mudanças com a lei viva

- **VOLTA DO MEIO.** O CLAUDE.md exige “vermelho volta ao construtor sem gastar verificador”. O V2 declara expressamente que “a primeira rodada que caiu dividindo a VM nao conta como volta da obra, mesmo quando o vermelho e comum” e exige repetir a volta inteira. O resultado definitivo continua sujeito ao rito da volta. A exceção é determinada por corte Ronald (`CLAUDE.md:150–155,213–215`, `x_1_aval.txt:4`).

- **LACO-SUITE-1112-0820.** O gatilho exige “os mesmos testes falharem na suite inteira em duas voltas seguidas da mesma obra”. A reprovação da bateria encerra a volta antes do teste de impacto. A repetição autorizada preserva o gatilho para duas reprovações efetivas da suite inteira (`CLAUDE.md:217–221`, `bin/suite_impacto.py:302–306`, `bin/suite.sh:277`, `x_1_aval.txt:4`).

- **UM RUN POR BANCO.** “UM run por vez no juliani_db_test - push conta como run”. O item (4) condiciona duas baterias simultâneas à demonstração de ausência de disputa por esse banco (`CLAUDE.md:146–149`, `app/docs/LEIS.md:103`, `x_1_aval.txt:6`).

- **RAIAS E POUSO, item 4.** “UMA copia main + as duas, UMA suite, pousos em sequencia com o hash certificado”. A preferência do V2 cabe nesse rito. Permanecem o limite de 30 minutos, a separação por vermelho ou conflito e o pouso próprio de instrumento. A ordem específica a16c, fatia b, orquestrador está preservada expressamente (`.claude/skills/raias-e-pouso/SKILL.md:41–49`, `app/docs/LEIS.md:133`, `app/docs/CORTES.md:1331–1333`, `x_1_aval.txt:5`).

- **CANARIO, item (1).** “LEITURA primeiro, no Codex” dos selos que usam banco, container, porta ou estado vivo da máquina. O V2 preserva expressamente essa leitura e elimina as três rodadas experimentais e sua tabela. A demonstração necessária para liberar duas baterias está [nao verificado] (`x_2`, CANARIO, linhas 2–4, `x_1_aval.txt:6–7`).

- **Fecho da SELOS-LENTOS.** “todo selo de host em ate 200 s na VM vazia” continua sendo a meta de fechamento, com medição própria pela regra do teto (`x_1_aval.txt:9`, `x_2`, TXT, linha 9).

Não identifiquei choque novo que impeça executar os itens (1), (2), (3) e (6). O texto integral do 0040 está [nao verificado]. A comparação anterior foi feita pelos achados de x_3.

## LANCADOR

**Executa parcialmente os itens (1), (2) e (6).**

### Item (1)

- **Confere o caminho principal.** `na_vez_dividida` retira a espera por carga e por sombra, preserva a trava e consulta `vigente` novamente antes da execução. `codex_pode` permite Codex durante a vigência, respeitando a reserva exclusiva (`x_4`, `bateria.sh:7–9,23,29–31,39`, `vm_so_minha.sh:10–11`).

- **Defeito na espera pela regra antiga.** O retorno final de `codex_pode` verifica `pgrep` dos processos de bateria. Uma bateria apenas enfileirada pode passar despercebida, contrariando a vedação de fila onde ela ainda se aplica (`x_4`, `bateria.sh:39`, `app/docs/CORTES.md:1334`).

### Item (2)

- **Confere a repetição integral.** `rodada_exclusiva $V $W "$@"` recebe o mesmo comando de volta. O exemplo passa `bin/volta_intermediaria.sh` completo e só abre o verificador depois do resultado definitivo verde (`x_4`, `bateria.sh:34–37`, `volta_a16d/lanca.sh:22,28–31`).

- **Defeito na identificação de compartilhamento.** `dividiu` aceita carga inicial igual ou superior a 5 mesmo quando a amostra informa ausência de compartilhamento. Pode classificar vermelho comum como queda compartilhada apenas pela carga (`x_4`, `bateria.sh:19,33`).

- **Defeito na cobertura de vermelhos.** `vermelha` reconhece somente `SELOS HOST: test_...sh vermelho`. Existe, por exemplo, o retorno 1 com “SELOS HOST: zero selos executados”. Esse vermelho fica fora da repetição, mesmo havendo compartilhamento (`x_4`, `bateria.sh:18,32`, `bin/suite_impacto_host.sh:78–79`).

- **Exclusividade incompleta.** `vazia` verifica Codex, sombra, sonda e deploy, além da carga. A reserva depende de os despachos consultarem `codex_pode`. A garantia de exclusividade contra todos os demais lançadores da VM está [nao verificado] (`x_4`, `bateria.sh:10,12,22,36,39`). [nao verificado]

- **Segundo vermelho.** O lançador devolve o rc e o exemplo encerra a volta sem abrir verificador. O registro de `PAREI !` com os números exigidos pelo item (2) está [nao verificado] (`x_4`, `bateria.sh:37`, `volta_a16d/lanca.sh:10,28`).

### Item (6)

- **Confere o limiar.** `linhas.sort(key=lambda x: x[0]); tres = linhas[:3]` e `sum(x[2] == 'caiu' for x in tres) >= 2` implementam a seleção de três registros e o limiar de duas ou três quedas recuperadas (`x_4`, `conta.py:17–21`).

- **Defeito na ordenação pelo fim real da bateria.** A amostra é fechada depois do retorno do comando completo da volta. Uma bateria já terminada pode ficar fora da contagem enquanto o restante da volta corre. Além disso, `fim` pode usar o mtime de `r.rc` ou de `medida_1.txt`. A seleção das três primeiras pela hora efetiva de término da bateria fica comprometida (`x_4`, `bateria.sh:30`, `conta.py:9–16`).

- **Defeito na preservação das baterias em curso.** A repetição de uma bateria já iniciada segue o caminho autorizado. Entretanto, `codex_pode` consulta a vigência global a cada despacho. Após o disparo do item (6), pode impedir novas chamadas Codex durante a primeira rodada compartilhada de uma bateria que já havia largado pelo V2 (`x_4`, `bateria.sh:30–37,39`, `x_1_aval.txt:8`).

- **Relato e aviso.** `conta.py` imprime a tabela no stdout e `vigente` descarta essa saída. A publicação da tabela no chat, a linha por bateria no RELATO e o aviso da reversão estão [nao verificado] (`x_4`, `conta.py:19–21`, `bateria.sh:9`). O conteúdo de `amostra.py`, inclusive a correção da medida do selo mais lento contra o teto, também está [nao verificado].

## Veredito

**VERDE para o aval CODEX-COM-BATERIA-V2-2312-0100.** Os quatro vermelhos anteriores e as três ambiguidades do item (6) foram respondidos. Os defeitos encontrados no lançador ficam na seção própria (`x_1_aval.txt:3–8`). [nao verificado]

A efetiva entrada no ar do pouso_dois está [nao verificado]. O registro disponível informa sua montagem condicionada à aprovação do laudo, à bateria verde e à autorização da sessão (`app/docs/RELATO.md:1174`).

## 23/12 00:59 · sessao 9289fa32fd42 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 23/12 00:56 · sessao fb5de74ec234 · - · - · origem=Ronald (tmux)

B — 30 selos identificados incluindo leituras do próprio processo, PID, descritor e namespace, com a lista e as respectivas referências já encaminhadas.

Principais interferências comprovadas:

- `test_disjuntor.sh:405-415,2096-2104` — processos opacos de outra rodada podem alterar seu resultado. A jaula existente separa os PIDs (`bin/suite_impacto_host.sh:235`).
- `test_cpuset_de_teste.sh:50-75` — desaparecimento de contêiner entre `docker ps` e `docker inspect` pode causar vermelho (`bin/suite_impacto_host.sh:108-120,125,293`).
- `test_codex_estado_evento.sh:99-109` — consulta systemd e cria unidade transitória com sufixo PID. Disponibilidade do socket real dentro da jaula [nao verificado].
- `test_fabricante_seco.sh:237-263,350` — lê crontab real. Alteração da agenda pela outra bateria [nao verificado].
- `test_recusa_estado.sh:230-236` — consulta tmux indiretamente, sem conferir o conteúdo do painel (`bin/gerar_estado.py:185-194`).

A exaustão das chamadas indiretas restantes e o comportamento observado sob concorrência permanecem [nao verificado].

## 23/12 00:55 · sessao 78de0f0fa997 · - · - · origem=Ronald (tmux)

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 23/12 00:55 · sessao f82bc73a9a0a · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval conferido | onde: app/docs/CORTES.md:1201

### 1. Teto de uma volta

**Confere.** O precedente existe e concede exceção expressa da mesma natureza.

- `app/docs/PROMPTS.md:4178` — “excecao ao teto do DIA-POR-CLASSE so para os dois”.
- `app/docs/CORTES.md:1223` — “excecao ao teto de 2 voltas de verificador so para esta volta, na forma do DIA-GA-GB-ULTIMA-VOLTA-2112-1135”.

O teto anterior está em `app/docs/CORTES.md:1201`. O x_1, por corte literal do Ronald, concede precisamente mais uma volta.

A ENTRADA-DE-OBRA e o LACO julgam pelo teto escrito. A exceção altera esse teto para a causa D.

- `CLAUDE.md:277-281` — “toda obra nasce com o teto escrito no contrato”.
- `CLAUDE.md:231-233` — “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar”.

O B3 também não impede a volta. `.claude/skills/paradas-e-avais/SKILL.md:21-23` determina que “o B3 segura so o MERGE da obra”. Sua eventual liberação continua sujeita ao rito das linhas 24-34. Estado atual do B3 [nao verificado].

### 2. Bloqueio 3 e a VAO

**Confere no recorte autorizado.**

O corte anterior estabelece em `app/docs/CORTES.md:1214` que “a heranca de calcular_mes, o agrupador do oraculo e a completude do propositor nao ganham construtor na DIA”.

A lei específica estabelece em `app/docs/LEIS.md:155` que “jornada nao atravessa troca de vinculo”.

A contradição do teste também está presente na cópia. `app/ponto/tests/test_ramo2_heranca_vao.py:441-443` exige os 240 e os 300 minutos no vínculo anterior.

O x_1, itens (1) e Proibido, autoriza a cura dos três bloqueios por fora do motor. Isso abrange a fronteira entre vínculos pela L-132. A herança interna de `calcular_mes` permanece atribuída à VAO, conforme `app/docs/CORTES.md:1214`. Eventual necessidade de alterar o motor exige o `!` previsto em `CLAUDE.md:123,194-196`.

Viabilidade concreta da cura integral por fora do motor [nao verificado].

### 3. Motor

**As duas referências conferem exatamente.**

- `app/docs/CORTES.md:1206` — “os 3 lugares de _periodos_pelo_marco e o do fallback de calcular_mes caem no dia civil”.
- `app/docs/CORTES.md:1213` — “A e B esperam o item (1): este texto nao da ! novo no motor”.

O fallback permanece em `app/ponto/motor_calculo_v2.py:2798`:

```python
data_jornada = _dia_turno_juiz.get(entrada_local, entrada_local.date())
```

A zona inviolável está em `CLAUDE.md:123` — “ponto/motor_calculo_v2.py: so com aval explicito do Ronald”.

### 4. DIFF e competências

**Cabe na lei viva.** A medida na sombra pode abranger as três competências nas quatro empresas.

- `app/docs/LEIS.md:160`, L-113 — “DIFF de impacto publicado ANTES de ato de frota”.
- `app/docs/LEIS.md:127`, L-092 — “depois do export, diferenca nao se aplica”.
- `app/docs/CORTES.md:799`, COMP11-SEM-TRAVA — “a 10 e a 11 recalculam pela L-113 quando qualquer evento mexer”.
- `app/docs/CORTES.md:1280` emenda expressamente a restrição anterior do TETO-PAUSA, item (6) — “a comp 11 se regrava”.

**Situação documentada na cópia**

| Competência | Último estado documentado |
|---|---|
| 10/2026 | Paga à mão, sem TXT, com holerite publicado. `app/docs/CORTES.md:1251,1281`. |
| 11/2026 | Sem TXT vigente nas quatro empresas na conferência de 22/12. `app/docs/RELATO.md:1222,1267`. |
| 12/2026 | Sem TXT vigente na conferência anterior à regravação de 22/12. `app/docs/RELATO.md:1222`. |

Vigência efetiva dos TXT hoje [nao verificado]. O juiz que responde essa pergunta é `app/folha/export.py:670-685`.

O pouso tem ainda a regra posterior, POUSO-REGRAVA, incorporada ao DINHEIRO item 1. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-35` exige regravação de “toda competencia sem TXT vigente, sem tranca, fora da `GUARDA_COMPETENCIA` e sem holerite publicado em que a conta mudou”.

Consequências:

- Comp 10 entra no DIFF de leitura, ficando fora da regravação pelo holerite publicado. `app/docs/CORTES.md:1281-1282`.
- Comps 11 e 12 seguem a regra de regravação e medida da porta, conforme a situação no ato do pouso. `app/docs/CORTES.md:1277`.
- Competência com TXT vigente pode ter seu impacto medido em leitura, preservando o gravado pelo limite literal do x_1. A distinção é material porque o caminho genérico de recálculo tem a guarda restrita à comp 09. `app/ponto/services/fechamento.py:39-53,752,779`.

### 5. Catraca

**A conta fecha.**

| Estado | Sítios J |
|---|---:|
| Registro da cópia examinada | 28 |
| Retiradas da causa D | 3 |
| Saldo esperado | 25 |

Contei os ordinais do registro, conforme o próprio desdobramento de `app/ponto/tests/test_contract_no_batida_date.py:390-409`. São 24 linhas J, com quatro ocorrências adicionais na linha 304.

Os três lugares D estão nas linhas 337, 341 e 342 desse arquivo.

A catraca mora em `app/ponto/tests/test_contract_no_batida_date.py:409`:

```python
DIVIDA_DIA_DA_BATIDA = {chave: dados for chave, dados in ALLOWLIST.items() if dados[0] == 'J'}
```

O anexo x_2 informa 25 na D3c, compatível com a queda registrada em `app/docs/RELATO.md:1088`. O número efetivamente no ar permanece [nao verificado].

### 6. Demais leis e cortes

Nenhuma divergência impeditiva identificada no texto.

| Regra | Trecho decisivo e conferência |
|---|---|
| PRINCIPIO | “Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia”. O x_1 exige a cura antes do pouso. `CLAUDE.md:166-178`. | [nao verificado]
| L-111 | “Ela se APAGA no ato”. Eventuais órfãos da cura seguem sujeitos à retirada no mesmo commit. `app/docs/LEIS.md:139`. |
| L-114 | “O DIFF de frota roda uma vez [...] so para dizer quem muda e quanto”. Os REDs pela regra certificam, e o DIFF mede impacto. `app/docs/LEIS.md:159`. |
| L-117 | “Lei nova so nasce de corte LITERAL do Ronald”. A L-132 já responde o caso. `app/docs/LEIS.md:140,155`. |
| CODEX-SO-CONSTROI-V2 | “construir; conferir aval; o verificador de volta”. A leitura final independente continua obrigatória. `app/docs/CORTES.md:1095-1097`. |
| ORDEM-VIVA | “a DIA-DA-BATIDA-JUIZ-UNICO entra no PRODUTO”. A ordem específica posterior estabelece D, E, G, F, H, C. `app/docs/CORTES.md:879,1213`. |
| TXT-ECONOMIA-PRODUTO-V2 | A abertura do tempo 3 foi emendada para o pouso do cb1. O cumprimento consta no registro. `app/docs/PROMPTS.md:4193,4199`, `app/docs/RELATO.md:136-138`. |

O Pronto do x_1 continua sujeito à suite inteira verde e ao opus final por ser mão única. `CLAUDE.md:163-178`, `.claude/skills/cura-e-selos/SKILL.md:50-54`.

### 7. Fila e consistência interna

- **Pousar o limpo.** O item (3) do x_1 permite pouso de recorte efetivamente livre de bloqueios, sujeito aos portões vigentes. A alternativa de encerrar com dívida registrada cobre a impossibilidade desse recorte. `CLAUDE.md:166-178`. [nao verificado]
- **Commit 7fd0d3f86.** Confere com o registro da construção e da abertura do verificador em `app/docs/RELATO.md:1187,1192`. Identidade dos bytes do commit [nao verificado].
- **Contraprova.** O x_2 declara dedução estática pela porta de produção. Duplicação efetivamente executada e seu impacto monetário [nao verificado]. A dúvida sustenta o bloqueio conforme `CLAUDE.md:169-171`.
- **Selo v12.2.** A mudança às 19:51 está documentada em `app/docs/CORTES.md:1312,1339`. A execução do leitor e o resultado alegado para este aval [nao verificado].
- **PROXIMO de 23/12 00:01.** Texto integral [nao verificado].

**Veredito verde para o aval.** O texto autoriza a última volta dentro dos limites vigentes. A aprovação da cura e do pouso depende dos resultados dessa volta. `app/docs/CORTES.md:1201,1213-1217`, `CLAUDE.md:166-178`.

## 23/12 00:55 · sessao 9f06a159a6f0 · TELA-DO-COLAB-NAVEGADOR-V2 · verificador · origem=Code

RESUMO: verde | proximo: cumprir o aval TRES-RESPOSTAS-2312-0025 | onde: app/docs/CORTES.md:1222

### 1. Última volta da TELA-DO-COLAB — VERDE [nao verificado]

- **O molde existe.** O corte anterior diz literalmente “excecao ao teto de 2 voltas de verificador so para esta volta” e determina encerramento pela opção (b) se houver bloqueio confirmado ou reprovação final. O próprio molde foi executado dessa maneira. `app/docs/CORTES.md:1222-1225`.
- A exceção expressa de Ronald é admitida pela lei viva, que reconhece decisões identificadas como “`corte Ronald` (decisao do proprio Ronald) ou `!` dele, que valem como ordem nos seus limites”. `CLAUDE.md:213-217`.
- O aval original determina “PROIBIDO camera/selfie/GPS/SW/envio da batida, escritor da resposta, permissao da supervisao”. O transporte por `fetch` cabe nesse limite, pois o formulário já chama `responder_pergunta_disputa`, cujo escritor permanece `responder_pergunta_disputa_core`. O servidor já oferece o retorno HTTP 204 com `HX-Trigger`. `app/docs/PROMPTS.md:4185`, `app/templates/chamados/partials/_card_atendimento.html:80,174`, `app/chamados/views.py:1316-1324`, `app/core/respostas.py:176-181`.
- Os cortes de ordem permitem a volta. O FOCO terminava no PODE-EMITIR da 11. O tempo 3 foi liberado pelo pouso do cb1, registrado às 03:26. A TELA consta expressamente nesse tempo e sua antecedente O199 está encerrada. `app/docs/PROMPTS.md:4180,4193,4199`, `app/docs/BACKLOG.md:9-11`, `app/docs/RELATO.md:143,1605`, `app/docs/CORTES.md:1222`.

### 2. Smoke e duas cascas — VERDE [nao verificado]

O smoke de Ronald vem **depois da entrada no ar**, para o recorte restrito aos templates de Chamados.

- “.html muda NA HORA (sem cached.Loader)”. `.claude/skills/raias-e-pouso/SKILL.md:18`.
- “template na arvore principal JA ESTA NO AR [...] e tira-lo e `!`”. `.claude/skills/raias-e-pouso/SKILL.md:39-40`.
- O FRONT SEM SMOKE NAO SOBE abrange “`static/js/`, service worker ou template base”. O selo automatizado de front continua obrigado a renderizar as duas cascas ou provar o grafo de includes. `.claude/skills/front-ui/SKILL.md:15-17`.

Safari e ícone satisfazem as modalidades pedidas por Ronald. A segunda casca depende de `modo_app`, cuja definição distingue WebView de PWA/browser. O ícone sozinho não comprova a cobertura das duas cascas. `app/core/utils.py:67-75`, `app/core/context_processors.py:195-210`.

### 3. PREVIEW-REOFERECE-RECUSADA — VERDE [nao verificado]

- O primeiro corte determina “sem construtor: eu decido de manha”. O segundo exige as duas medidas antes da decisão. `app/docs/CORTES.md:999,1303-1308`.
- O resultado registrado confirma 600 oferecidas, 549 gravadas, 51 recusadas e alcance da cura de **12 respostas de 4 pessoas** nas três competências solicitadas. `app/docs/RELATO.md:4`.
- A ENTRADA-DE-OBRA determina “Abaixo de 10 colabs e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra”. `CLAUDE.md:263-270`.

As 28 respostas da competência 09 entregue têm destino legítimo na lista do DP, conforme a própria medida. A L-099 determina que “CADASTRO e BATIDA sao lista de admin, nao codigo”. O dono individual das 28 permanece [nao verificado]. `app/docs/RELATO.md:4`, `app/docs/LEIS.md:124`.

### 4. O50-CELULA-APOS-DESLIGAMENTO — VERDE [nao verificado]

O encerramento está sustentado pelo estado das quatro fatias.

| Fatia | Destino registrado |
|---|---|
| 1/4 e 2/4 | Pousadas. `app/docs/BACKLOG.md:1525` |
| 3/4 | Fechada sem construtor, lista ao DP de 5 colaboradores. `app/docs/RELATO.md:2102` |
| 4/4 | “214 celulas de 4 colabs [...] = lista ao DP (L-099), sem construtor”. `app/docs/RELATO.md:2137` |

A ENTRADA-DE-OBRA sustenta expressamente a saída por lista ao DP. O corte anterior preserva a proibição de tocar competências exportadas. `CLAUDE.md:269-272`, `app/docs/CORTES.md:927`.

Nenhuma das quatro fatias fica sem destino registrado. A O155 continua identificada como dependência, com tratamento do passivo sujeito a `!` próprio. Seu destravamento efetivo permanece [nao verificado]. `app/docs/BACKLOG.md:1620`, `app/docs/PROMPTS.md:3959`.

### 5. Dado pessoal — VERDE [nao verificado]

O formato por identificador interno encontra precedente literal em “lista nominal por pk ao DP”, com registro de entrega sem nome ou CPF. `app/docs/RELATO.md:2102,2106`.

A regra de publicação determina “SEM NOME e SEM CPF”, e o CLAUDE determina “Dado pessoal: nao exportar”. O formato solicitado cabe no padrão documentado da casa. O conteúdo efetivo das listas e eventual identificação indireta pelas datas permanecem [nao verificado]. `bin/relato.sh:2`, `CLAUDE.md:159`.

### 6. Divergências de citação — FILA

- As referências do x_2 a `RELATO.md:1207-1209,1221` estão deslocadas nesta cópia. As linhas pertinentes ao teto, à F1 e à reprovação são `app/docs/RELATO.md:3,1181,1230,1244`.
- O x_2 contém uma fatia visual condicional. O aval expressamente deixa esse saldo fora da última volta, em concordância com o registro separado da TELA-DO-COLAB-VISUAL. `app/docs/BACKLOG.md:2731`.
- O commit registrado do pouso da TELA é `26897db57`. Os números e horários das duas paradas conferem documentalmente. `app/docs/RELATO.md:3-4,1067`.
- O literal do PROXIMO da O50 às 09:54, o histórico Git e a alteração do script v12.2 permanecem [nao verificado]. O fechamento da fatia 4 consta no RELATO. `app/docs/RELATO.md:2137`.

**Conclusão:** nenhum bloqueio à execução do aval foi demonstrado pela lei viva consultada. `CLAUDE.md:213-217,269-282`, `app/docs/CORTES.md:1222-1225`.



## 23/12 00:55 · sessao 89b97f41f02a · - · - · origem=Ronald (tmux)

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 23/12 00:43 · sessao 48fb16290e11 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver as divergencias ao chat | onde: app/docs/CORTES.md:1329

As referências aos anexos usam a numeração das linhas dentro de cada texto transcrito. A autenticidade dos arquivos originais em `logs/` está [nao verificado].

## 1. Conferência do texto emendado

- **TXT-ECONOMIA-PRODUTO-V2**, itens (i) a (iv). Conferem os quatro trechos literais: “largar so com carga de 1 min < 5”, “durante a bateria a sessao nao lanca nada na VM, nem Codex”, “repetir UMA vez com a VM vazia” e “caiu de novo com a VM vazia [...] PAREI !”. O registro corresponde ao anexo (`app/docs/PROMPTS.md:4193`, x_2, TXT, linhas 11–14).
- **UMA-BATERIA**, itens (5) e (6). Conferem “Bateria larga com carga de 1 min abaixo de 8” e a proibição de o construtor Codex rodar os quatro selos lentos ou a bateria (`app/docs/PROMPTS.md:4163`, x_2, UMA-BATERIA, linhas 6–7).
- **PARALELO-ABRE-NO-COMBOIO**, item (3). **Fila de redação.** “na bateria de host nada larga na VM” é literal no resumo do PROMPTS. O aval transcrito diz “DURANTE UMA BATERIA DE HOST vale a REGRA DO TETO inteira: nada novo larga na VM, nem Codex” (`app/docs/PROMPTS.md:4199`, x_2, PARALELO, linha 4).
- **FATIA-B-CONSTROI-JA**. O Proibido confere literalmente. O item (1) também contém “com bateria de host rodando ou na fila, nao larga” (`app/docs/CORTES.md:1329,1334`).
- **CANARIO**, itens (1), (2) e (3). Conferem no anexo: “LEITURA primeiro, no Codex”, “duas baterias de host ao mesmo tempo [...] 3 rodadas” e “RESULTADO no RELATO, em tabela”. A supressão de (2) e (3) deixa a leitura de (1) exigível. Registro independente do CANARIO na cópia [nao verificado].

## 2. Restrições que sobram

**Vermelho.** O próprio item (3) do PARALELO contém outra determinação: “O passo de Codex do PRODUTO fica escrito e pronto durante a bateria e larga no mesmo turno em que ela gravar o rc”. O x_1 emenda a frase geral, mas preserva essa determinação expressa sobre a largada do PRODUTO (x_2, PARALELO, linha 4, `app/docs/PROMPTS.md:4199`, x_1, linha 3).

**Vermelho.** O FATIA-B mantém no item (1) a vedação “com bateria de host rodando ou na fila, nao larga”. O x_1 nomeia expressamente o Proibido. O BACKLOG registra que o contrato da fatia b já foi escrito, o que limita o efeito imediato desse conflito (`app/docs/CORTES.md:1329,1334`, `app/docs/BACKLOG.md:3017`, x_1, linha 3).

Quanto aos três cortes omitidos:

- ESMERIL-VOLTA-SOZINHA-V2: “cumprido 18:09: bateria de host da a11 verde (143 selos), trava solta”. A redação do item (1) é mais ampla, “A VM fica so da ESMERIL enquanto a bateria de selos de host dela roda”. O registro dá o corte como cumprido (`app/docs/CORTES.md:909`).
- TEMPO-NAO-PARA-O-CB1-V2: “vale ate o pouso do cb1”. O pouso consta registrado às 03:26 (`app/docs/CORTES.md:1044`, `app/docs/RELATO.md:1605`).
- REGRA-DO-TETO-CB1B: “Ate a bateria terminar: nao abrir nada novo na VM”. Seu alcance é a host_cb1b (`app/docs/CORTES.md:998`).

Nas três skills solicitadas, a restrição permanente relevante é a preservação do rito e dos portões. Não encontrei outra vedação geral à coexistência de Codex e bateria (`.claude/skills/codex-e-agentes/SKILL.md:47`, `.claude/skills/suite-e-pistas/SKILL.md:20–24`, `.claude/skills/raias-e-pouso/SKILL.md:42–49`).

## 3. Pouso do PRODUTO [nao verificado]

**Continua valendo.** “Pouso: um por vez; o do PRODUTO nao larga com bateria no ar”. O x_1 limita a emenda à concorrência da primeira rodada da bateria (x_2, PARALELO, linha 4, x_1, linhas 1 e 3). [nao verificado]

## 4. Repetição da bateria vermelha

- **VOLTA DO MEIO — vermelho para o caso integrado.** O CLAUDE.md determina “vermelho volta ao construtor sem gastar verificador”. O código encerra a volta com `VOLTA_VERMELHA` e rc 1 quando o selo reprova. A segunda bateria verde, isoladamente, não completa o recorte que deixou de rodar (`CLAUDE.md:150–154`, `bin/suite_impacto.py:302–306`, `bin/suite.sh:277`, `bin/volta_intermediaria.sh:88–91`).
- **CINCO, item 5 — compatível.** A vedação incide sobre repetição de teste vermelho na pista do aceite: “vermelho de teste real sai rc 1, sem repetir”. O item (2) do x_1 trata da bateria de host (`.claude/skills/suite-e-pistas/SKILL.md:18,46`).
- **LACO-SUITE — compatível para bateria avulsa.** O gatilho exige “os mesmos testes falharem na suite inteira em duas voltas seguidas da mesma obra” (`CLAUDE.md:217–221`). [nao verificado]
- **Teto (iii) e (iv) — emenda expressa.** A regra anterior repetia por teto. O x_1 amplia deliberadamente a repetição ao vermelho comum compartilhado. O segundo resultado vermelho continua impedindo o pouso (x_2, TXT, linhas 13–14, x_1, linhas 4 e 10). [nao verificado]
- **B3 — compatível.** “A VOLTA e a chamada (obra+hash+pid+fim)”. A contagem utiliza verificadores Codex triados como procedentes e reprovações finais. As duas tentativas da bateria não incrementam mecanicamente esse contador (`bin/disjuntor.py:1679–1681,1701–1708,1809–1820`).

## 5. Comboio e APROVA-DIFF

A montagem antes da suite inteira cabe no rito: “UMA copia main + as duas, UMA suite”. Continuam aplicáveis o limite de 30 minutos, a separação por vermelho ou conflito e o pouso próprio de instrumento (`.claude/skills/raias-e-pouso/SKILL.md:42–49`, `app/docs/LEIS.md:133`).

O “um pouso” do UMA-BATERIA pertence ao comboio especificado naquele aval (x_2, UMA-BATERIA, linha 4). [nao verificado]

**Vermelho se “uma leitura final” significar um único verificador para todas as obras.** O código exige “CADA obra declarada precisa do proprio recibo do digest que pousa”. Uma etapa final conjunta pode conter os recibos de cada obra, todos relativos ao diff efetivamente pousado (`bin/disjuntor.py:2587–2592,2654–2681`, `.claude/skills/codex-e-agentes/SKILL.md:29–33`).

A exceção a16c antes da fatia b confere com a ordem expressa (`app/docs/CORTES.md:1331,1333`).

## 6. UM RUN POR BANCO

A lei diz “UM run por vez no juliani_db_test - push conta como run” (`CLAUDE.md:146–149`). [nao verificado]

Compartilhar CPU da VM com Codex, sombra ou sonda é compatível com essa lei enquanto não houver dois runs disputando esse banco. A sombra usa `sombra_db` e a sonda seleciona `saas_db` ou `sombra_db` (`bin/sombra.sh:60,73`, `bin/sonda_leitura.sh:34–39`). A suite da VM passa pela trava (`bin/suite.sh:887–895`).

A ausência de disputa de banco, container ou porta entre todos os selos está [nao verificado]. O item (1) do CANARIO continua sendo a condição para autorizar duas baterias simultâneas (x_1, linha 6).

## 7. Retorno automático da regra antiga

**Fila de precisão com efeito operacional.** A expressão “2 das 3 primeiras cairem dividindo a VM e passarem na segunda rodada” permite entender três baterias distintas, cada qual com até duas rodadas. O texto deixa indeterminados o tratamento de três quedas recuperadas em três baterias e a seleção das três primeiras caso haja largadas simultâneas. Também não explicita o tratamento de uma quarta bateria já iniciada quando a condição for conhecida (x_1, linha 8).

## 8. Lançador em `logs/`

**Compatível dentro do escopo declarado.** A sessão já utiliza “setsid + lanca.sh + rc em arquivo logs/<OBRA>/<etapa>/*.rc” (`.claude/skills/raias-e-pouso/SKILL.md:58–64`).

O CONTRATO-DE-INSTRUMENTO exige contrato para “instrumento, hook, wrapper, cron ou regra de pista novos”. A moratória veda obra nova que toque `bin/`, `.claude/` ou `CLAUDE.md`. A L-117 diz que lei nova “so nasce de corte LITERAL do Ronald” (`.claude/skills/fila-e-dossie/SKILL.md:36`, `app/docs/BACKLOG.md:3382`, `app/docs/LEIS.md:140`).

O ajuste declarado de lançador existente cabe nesses limites. Seu conteúdo efetivo está [nao verificado].

## 9. Demais divergências e referências

- **Fila.** O OMITI atribui ao REGRA-DO-TETO-CB1B vigência até o pouso do cb1. O prazo literal é até a bateria terminar (`app/docs/CORTES.md:998`).
- **Fila.** A remissão ao CODEX-SO-CONSTROI-V2 confere, inclusive a validade até 26/12 às 18:58 (`app/docs/CORTES.md:1094–1100`).
- A meta de todos os selos em até 200 s com a VM vazia confere (`app/docs/PROMPTS.md:4193`).
- O pouso_dois consta montado e condicionado a bateria verde e laudo aprovado (`app/docs/RELATO.md:1174`). Sua conclusão efetiva em produção está [nao verificado].
- O intervalo de ociosidade de 21:20 a 22:55 e os cinco bloqueios curados pelo leitor independente estão [nao verificado].

**Conclusão — vermelho.** Permanecem a restrição expressa de largada do Codex do PRODUTO, a vedação específica do dossiê da fatia b e a incompatibilidade do descarte de vermelho com a volta do meio integrada. O comboio também precisa satisfazer a exigência vigente de certificação por obra (x_2, PARALELO, linha 4, `app/docs/CORTES.md:1329`, `CLAUDE.md:154`, `bin/disjuntor.py:2655–2656`).

## 22/12 23:54 · sessao b8c1b5105cb6 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: devolver os achados ao chat pelo teto de uma volta | onde: app/ponto/services/fechamento.py:401

# Laudo — causa D e fecho D3

## 1. Gabarito pela regra

Gabarito estabelecido a partir dos cadastros e das marcações do dossiê, antes da conferência das asserções.

| Caso | Resposta pela regra |
|---|---|
| D2 | A recebe 468 minutos em D. B recebe zero. Um único par. L-020 e L-085. |
| D7 | 468 minutos em D. Nenhum dia órfão decorrente da saída física em D+1. L-085. |
| D10 | 948 minutos. 468 da fatia e 240 de cada órfão verdadeiro. O plantão coberto fica fora da apropriação O85. L-085 e L-110. |
| D14 | PK desconhecida fica fora da apropriação, com ausência de resposta declarada, conforme D5 do brief. L-002 e L-103. |
| D15 | Os 240 minutos do FT com dia publicado entram como trabalhados crus no O85. Os 90 minutos sem dia exigem declaração da ausência de resposta. L-085 e L-095. | [nao verificado]

Fontes da regra: `app/docs/LEIS.md:60,71,115,119,131,138,155`. A condição específica de exclusão de PK desconhecida consta do brief x_4.

### Conferência contra código e testes [nao verificado]

| Caso | Código e asserção | Julgamento |
|---|---|---|
| D2 | `app/ponto/services/fechamento.py:403-407` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:282-321` | Concordam. O teste cobra também 468/0 por fatia. |
| D7 | `app/ponto/services/fechamento.py:1060-1064` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:361-367` | Concordam. |
| D10 | `app/ponto/services/fechamento.py:1113-1125` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:409-428` | Concordam quanto à apropriação. A publicação do motor órfão é injetada pelo teste. |
| D14 | `app/ponto/services/fechamento.py:263-266,405,1061-1063` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:455-482` | Concordam com D5 do brief. |
| D15 | `app/ponto/services/fechamento.py:1113-1124` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:484-507` | Concordam. O período sem publicação é produzido artificialmente pelo teste. |

## 2. Achados que bloqueiam

### BLOQUEIA 1 — A borda admite a mesma jornada em dois vínculos

A seleção admite uma PK cujo dia julgado pertence à fatia vizinha. O motor recebe essa marca como contexto e volta a determinar o dia do período. Sua guarda final verifica o intervalo da fatia pelo dia que ele próprio calculou. `app/ponto/services/fechamento.py:403-407,437-442` e `app/ponto/motor_calculo_v2.py:2798,2847-2850`.

**Contraprova pela porta de produção:**

- Empresa com corte 2, admitido por `app/ponto/janelas.py:23-31`.
- A termina em 01/12, com plantão 23:50–07:50. B começa em 02/12, com jornada diurna 00:02–07:50.
- E02/12 00:02 e S02/12 07:50. Pela L-085, os 468 minutos pertencem ao plantão de A.
- O juiz histórico dispõe da célula da véspera. Pode atribuir as duas PKs a 01/12. A fatia de B, entretanto, também admite ambas, pois 01/12 é sua borda julgada. `app/ponto/turnos.py:255-317,3209-3245` e `app/ponto/services/fechamento.py:403-407`.
- Na competência de B, a carga mensal de células começa em 02/12. O motor de B fica sem o DNA de 01/12. O espelho também entrega ao motor células restritas ao período pedido. `app/ponto/services/fechamento.py:840-862,1016` e `app/ponto/services/espelho.py:1108-1110,1192`.
- Com essa carga, o julgamento interno pode publicar 02/12 e admitir novamente o mesmo par. Os dois juízos da virada sequer são acionados com apenas duas marcas. `app/ponto/motor_calculo_v2.py:976-1006,2798,2847-2850` e `app/ponto/services/fechamento.py:359-366`.

Produtores reais: cadastro de vínculo por `app/colaboradores/services/vinculo.py:317`, registro da marca por `app/ponto/registro_batida.py:223` e apuração pelas duas portas.

A contraprova é deduzida estaticamente. Execução e quantidade de minutos efetivamente duplicados [nao verificado].

O controle D6 conserva um vínculo através do corte. Portanto, ele não certifica a combinação corte de competência, troca de vínculo e perda do DNA da véspera. `app/ponto/tests/test_o85_buraco_de_vinculo.py:336-342`.

### BLOQUEIA 2 — D3 mistura duas fotografias das marcas

No calendário com veredito, a leitura histórica é alimentada pelo lote cru obtido anteriormente. Depois, a autoridade consulta novamente as marcas para calcular. O mapa fornecido faz a autoridade dispensar sua consulta histórica. `app/colaboradores/services/calendario.py:432-446,784-789` e `app/ponto/services/espelho.py:1081-1082,1231-1236`.

Existe um caminho concreto de produção:

1. O calendário carrega uma entrada.
2. O colaborador registra a saída pela API.
3. A autoridade carrega entrada e saída.
4. O mapa antecipado contém somente a entrada.
5. A saída é excluída da fatia, com aviso em log.

Produtor da saída: `app/api/views.py:659`, por `app/ponto/registro_batida.py:223`. Consumidor do mapa incompleto: `app/ponto/services/fechamento.py:263-266,403-407`.

O mesmo problema de identidade temporal existe na consulta fresca do O85. Uma saída gravada depois do mapa, de um dia órfão já descoberto, passa a ser retirada antes do pareamento. `app/ponto/services/fechamento.py:898,1060-1091`.

O D5 do brief determina a exclusão diante de resposta ausente. O P3 do fecho D3 exige equivalência para **todas** as marcas da apuração. A composição das duas cargas não garante essa condição.

Ocorrência efetiva em produção e eventual minuto perdido no gravado [nao verificado].

### BLOQUEIA 3 — Asserções preservam resposta incompatível com L-132

O dublê declara que o segundo par, 06:00–11:00, pertence à jornada nova. A asserção exige que seus 300 minutos sejam publicados no vínculo anterior, inclusive na janela conjunta. `app/ponto/tests/test_ramo2_heranca_vao.py:451-483,544-549`.

Pela L-132, pontas 22:00–02:00 e 06:00–11:00 após a troca valem 240 minutos no vínculo anterior e 300 no seguinte. `app/docs/LEIS.md:155`.

O produtor real da divergência é a herança existente em `app/ponto/motor_calculo_v2.py:2800-2828`. A herança foi devolvida à VAO pelo aval x_2. Todavia, T3 do brief dos dublês determinava interromper a certificação ao encontrar uma asserção cujo valor contrariasse a regra.

A resposta anterior permanece congelada pelo teste. A certificação desse caso pela L-110 e pela L-132 fica reprovada. `app/docs/LEIS.md:138,155`.

---

## 3. Fatia — cobertura e exclusividade

A fatia pode receber a mesma marca que outra fatia quando seu dia julgado coincide com a borda. A composição concatena períodos das fatias sem conferir exclusividade por PK ou por período publicado. O filtro posterior por `_dias_da_fatia` aplica-se às anomalias. `app/ponto/services/fechamento.py:403-407,443-457`.

O bloqueio 1 demonstra por que a guarda temporal do motor é insuficiente como prova geral de exclusividade.

**FILA 1 — Limites físicos e cobertura herdada.**

Uma marca julgada dentro da fatia continua excluída se seu instante físico estiver além do pad. O dia pode já estar em `_dias_cobertos`, de modo que O85 não o recupera. Tampouco haverá aviso de PK desconhecida quando o mapa tiver respondido. `app/ponto/services/fechamento.py:263-266,340-342,403-407,1061-1063`.

Existe cadastro de ciclo 24x48 e o pareador admite envelope de 26 horas. Uma saída física em D+2 constitui contraprova relevante para uma fatia encerrada em D. `app/escala/models.py:27,38` e `app/ponto/turnos.py:390,1437-1465`.

Também permanece o caso de vigências sobrepostas sem célula. Na ausência de `_julgados`, cada vínculo recebe a faixa inteira. Trata-se de cobertura herdada da base apresentada em x_1. `app/ponto/services/fechamento.py:289-342`.

Ocorrência e impacto desses casos em produção [nao verificado]. O brief D2 preservava expressamente o recorte físico.

## 4. Marca sem resposta

Para um conjunto estável de marcas, a ausência de reclamante é respondida pela própria autoridade. O mapa começa com todas as PKs vivas e seus dias físicos, sobre os quais são aplicadas as reivindicações dos turnos. `app/ponto/turnos.py:3119-3128,3199,3238-3245`.

Portanto, uma marca viva sem turno reclamante e uma PK ausente do mapa representam situações distintas. `app/ponto/turnos.py:3041-3068`.

Os produtores alcançáveis de ausência efetiva são as diferenças entre consultas descritas no bloqueio 2. A restauração e a retratação também modificam o universo consultado. `app/ponto/registro_batida.py:392-424` e `app/ponto/turnos.py:3019-3028`.

O aviso possui destino configurado no log do ponto. A busca textual pelo identificador `dia_da_batida_sem_resposta` encontrou apenas seus dois emissores de produção e asserções de testes. Leitor operacional específico, lista para o DP e acompanhamento humano [nao verificado]. `app/config/settings/saas.py:160-181` e `app/ponto/services/fechamento.py:265,1089`.

O calendário já possui um contrato explícito para pergunta sem resposta, publicando desconhecimento mediante `_perguntou=False`. A exclusão de PKs não aciona esse contrato. `app/colaboradores/services/calendario.py:795-803`. A identificação de outra lei específica sobre leituras desconhecidas [nao verificado].

## 5. Janela do mapa e censo dos chamadores

A busca da apuração abrange fisicamente `[ini-1, fim+1]`. O juiz histórico apresenta PKs em `[ini-2, fim+1]`, além das PKs dos turnos do recorte. Portanto, numa fotografia estável, o mapa cobre a busca física das duas portas. `app/ponto/janelas.py:12-19` e `app/ponto/turnos.py:1848-1861,3241-3245`.

**Censo confirmado por AST e texto:**

| Chamador de produção de `apurar_por_fatia` | Entrada do mapa |
|---|---|
| `app/ponto/services/fechamento.py:1020` | `_dias_das_batidas`, carregado na janela da competência. |
| `app/ponto/services/espelho.py:1233` | Mapa recebido ou carregado para `ini, fim`. |

Nenhum dos dois omite o argumento. Ambos os caminhos de produção passam apenas uma lista de marcas, utilizando essa mesma lista para a geometria. `app/ponto/services/fechamento.py:257-262,1020-1023` e `app/ponto/services/espelho.py:1233-1236`.

As chamadas de teste que omitem o argumento caem na carga interna com `ini, fim` recebidos pela função, inclusive quando somente a geometria contém marcas. `app/ponto/services/fechamento.py:257-262`.

Esses caminhos aparecem, entre outros, em:

- `app/ponto/tests/test_composicao_de_fatias_e_total.py:89,107,130,168,200,296`
- `app/ponto/tests/test_premarcacao_sem_marcos.py:73,283,318,362,408,438`
- `app/ponto/tests/test_feriado_um_juiz.py:1259`
- `app/ponto/tests/test_feriado_um_juiz_porta.py:413,824,855,884,1009,1088,1189`
- `app/ponto/tests/test_ultimo_dia_da_competencia.py:179`

As diferenças causadas por fixtures, janelas menores ou respostas injetadas pertencem aos seus respectivos contratos de teste. Equivalência de chamadores dinâmicos [nao verificado]. [nao verificado]

## 6. O85 e a publicação do dinheiro

A descoberta lê os dias julgados, subtrai a cobertura e restringe à competência. A apropriação lê o mapa do próprio resultado órfão, incluindo FT. `_min_orfaos` sai da soma do mapa diário. `app/ponto/services/fechamento.py:1060-1064,1113-1125`.

O mesmo mapa chega ao mensal e às duas lavraturas. `app/ponto/services/fechamento.py:1289-1293,1497,1560`. O DiaPago incorpora os minutos como horas trabalhadas. `app/ponto/services/dia_pago.py:300-303`.

**FILA 2 — Certificação integral das duas lavras.**

O oráculo ainda pode substituir rubricas pela sua própria publicação. D10 fiscaliza o mapa entregue às duas chamadas de `lavrar`. A igualdade dos valores finalmente publicados pelo oráculo e pelo mensal permanece [nao verificado]. `app/ponto/services/dia_pago.py:348-361` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:424-428`.

Quanto ao período positivo sem dia, o motor registra a chave antes de acrescentar o período à lista e publica o mapa ao concluir. `app/ponto/motor_calculo_v2.py:2876-2879,2911-2913,3146`. Produtor real de período órfão positivo sem chave [nao verificado]. D15 retira deliberadamente a chave de um resultado artificial. `app/ponto/tests/test_o85_buraco_de_vinculo.py:493-497`.

A consulta fresca preserva a proteção contra reutilização de instâncias anteriormente modificadas. Sua coerência temporal com o mapa continua sujeita ao bloqueio 2. `app/ponto/services/fechamento.py:1066-1091`.

## 7. Memo dos papéis

A chave incorpora teto, identidades dos vínculos, datas e identidades das células e ordem das marcas. Os objetos das células e das marcas permanecem referenciados no valor do memo. Os vínculos permanecem na lista `escalas` durante a execução. Assim, a reutilização de `id()` por objeto destruído fica impedida nessa vida do memo. `app/ponto/services/fechamento.py:288,421-431`.

Os leitores examinados consultam os papéis e as recusas. `atas_no_ato` cria um conjunto imutável das células recusadas. `app/ponto/turnos.py:888,1585-1590` e `app/ponto/juiz_batida.py:201-208`.

Mutação posterior do mapa devolvido por consumidor de produção [nao verificado]. Não encontrei atribuição a ele na busca textual.

## 8. Custo

Uma consulta histórica fria custa estruturalmente três consultas, podendo chegar a quatro:

- Marcas históricas. `app/ponto/turnos.py:3165-3176`.
- Células históricas. `app/ponto/turnos.py:3214-3218`.
- Vínculos e eventual complemento das geradoras. `app/escala/alimentacao.py:148-162`.

No mensal, essa carga substitui a consulta que a base fazia ao montar as sobras. No percurso completo com marcas, o saldo nominal é zero consultas adicionais do juiz histórico. Percursos anteriormente encerrados antes das sobras podem pagar a carga antecipada. `app/ponto/services/fechamento.py:898,611-631,1317-1321`, comparado ao x_1.

No espelho com vínculos e marcas, a consulta nova custa três ou quatro consultas por colaborador. `app/ponto/services/espelho.py:1231-1236`.

**FILA 3 — Espelho pergunta duas vezes.**

A tela chama a autoridade em `app/ponto/services/espelho.py:1312`. Sua montagem de dias pergunta novamente pelo mapa em `app/ponto/services/espelho.py:485`. Esse é o caso expressamente deixado para relato pelo P5 do brief D3.

O teto do calendário permanece 55. `app/core/tests/test_selo_performance.py:260,439`. O resultado da rodada fornecida em x_6 é verde para esse selo. Custo total na frota [nao verificado].

## 9. Competência exportada

A guarda da competência protegida continua interceptando a escrita antes da apuração e entregando o gravado nas leituras correspondentes. `app/ponto/services/fechamento.py:813-830,877-879`.

A ressalva é que exportação e guarda têm contratos distintos na árvore. A porta de produção existente pode recalcular uma competência exportada que não esteja guardada, atualizar o mensal e lavrar DiaPago. `app/ponto/services/fechamento.py:775-795,1422-1451,1485-1497`.

Consequentemente, uma chamada autorizada dessa porta poderá persistir números decorrentes da causa D. A tela também possui percursos de cálculo vivo. `app/ponto/services/fechamento.py:2289-2297` e `app/relatorios/cartao_pela_celula.py:55-70`.

Não há escrita adicional introduzida pelo diff fornecido. Identidade dos gravados exportados e dos valores apresentados depois da cura [nao verificado]. O DIFF das competências 10, 11 e 12 continua devido.

## 10. Dublês, mutantes e contagem

Os dublês diurnos de `test_feriado_um_juiz.py:408-420` e os casos com turnos distintos de `:1081-1116` recebem mapas compatíveis com suas marcações declaradas. O teste do vínculo único ainda distingue o dia do juiz da herança publicada pelo cálculo. [nao verificado]

A exceção material é o bloqueio 3.

As mudanças de asserções apresentadas em x_1 nos testes D3b e D3c acrescentam o valor do mapa ao contrato da chamada. Exemplos em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:79,104,412` e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:792-798`.

O adaptador de mutantes preserva os argumentos aceitos pela assinatura histórica. `app/ponto/tests/feriado_um_juiz_mutantes.py:855-860`. Execução independente da bateria histórica desse arquivo [nao verificado].

### Lacunas dos treze mutantes

O conjunto fornecido em x_5 não certifica:

- Exclusividade do período quando a PK é admitida pelas duas bordas. `app/ponto/services/fechamento.py:403-407`.
- Perda do DNA da véspera numa troca simultânea de competência e vínculo. `app/ponto/services/espelho.py:1108-1110`.
- Intercalação de registro entre a carga histórica e a consulta fresca. `app/ponto/services/fechamento.py:1081-1091`.
- Igualdade do dinheiro efetivamente lavrado pelo oráculo. `app/ponto/services/dia_pago.py:348-361`.

**FILA 4 — Alerta de interjornada.** D5 cobra os períodos e quatro horas de descanso, mas não a emissão do alerta. O produtor do alerta segue registrado como obra pendente. `app/ponto/tests/test_premarcacao_sem_marcos.py:295-324` e `app/docs/BACKLOG.md:2195`.

### Catraca conferida na árvore

Executei os medidores AST existentes em memória, em modo somente leitura. [nao verificado]

| Contador | Resultado |
|---|---:|
| Sítios J | 25 |
| Sítios novos sem registro | 0 |
| Registros obsoletos | 0 |
| B1 | 44 |
| Derivações de dia | 47 |
| Ocorrências das derivações | 95 |

Os registros de ocorrências também conferem. Fontes dos medidores em `app/ponto/tests/test_contract_no_batida_date.py:387-433`, `app/core/medida_turno_do_par.py:335,447` e `app/core/tests/test_medida_turno_do_par.py:140-141,538-555`.

A queda 28→25 é compatível com as três retiradas do diff fornecido. A cópia não possui metadados Git. Conferência independente do hash e da base [nao verificado].

## 11. Fecho D3 — equivalência dos mapas

Com fatos estáveis, a janela maior contém fisicamente todas as marcas da janela menor. O juiz calcula o histórico antes de recortar a apresentação. `app/ponto/turnos.py:3199-3207,3238-3245`.

Há uma diferença de alimentação dos vínculos. `CargaDaJanela` fornece todos os vínculos daquele colaborador, enquanto a porta singular carrega os candidatos históricos e acrescenta as geradoras das células. `app/ponto/turnos.py:3333-3340,3376-3379,3228-3239`.

A autoridade de vigência resolve ambas as alimentações pela célula ou pela vigência. O cadastro possui unicidade por colaborador e data inicial. `app/escala/alimentacao.py:283-299` e `app/escala/models.py:1150-1151`. Isso sustenta a equivalência para a marca de outro vínculo do mesmo colaborador, sob a condição de fatos estáveis.

O bloqueio 2 impede estender essa prova para todas as marcas carregadas durante o ato real.

**Demais leitores:**

| Leitor | Mapa |
|---|---|
| `app/colaboradores/services/calendario.py:784` | Passa o mapa histórico. |
| `app/ponto/services/espelho.py:396` | Repassa o argumento recebido. |
| `app/ponto/services/espelho.py:1312` | Omite. |
| `app/folha/porta_export.py:77` | Omite. |
| `app/ponto/services/autorizacao_he_periodo.py:96` | Omite. |
| `app/ponto/management/commands/aplicar_09_he_intra.py:87` | Omite. |
| `app/ponto/management/commands/diff_calculador.py:150` | Omite. |
| `app/ponto/management/commands/diff_janela_he.py:59` | Omite. |

Quem omite recebe a consulta singular, conforme `app/ponto/services/espelho.py:1231-1232`.

O calendário usa o mesmo colaborador na construção da carga, na extração do mapa e na chamada da autoridade. `app/colaboradores/services/calendario.py:429,784-789`. Caminho que entrega mapa de outro colaborador [nao verificado]. O caminho que entrega `{}` enquanto surgem marcas na consulta seguinte está compreendido no bloqueio 2.

O RED novo cobre a saída existente com instante posterior a agora e cobra uma carga histórica. Ele não intercala um registro entre as duas consultas. `app/colaboradores/tests/test_calendario_le_dia_pago.py:255-326`.

## 12. Classes de reprovação

| Classe | Julgamento |
|---|---|
| Segundo juiz | Nenhum algoritmo de julgamento novo no diff. Persistem respostas divergentes entre cargas histórica e explícita. Bloqueio 1. `app/ponto/services/fechamento.py:403-432` |
| Segundo escritor | Nenhuma porta de persistência nova identificada. `app/ponto/services/fechamento.py:1422-1451,1494-1497` |
| Relógio | Corte de agora preservado na apresentação. A apuração usa histórico integral. `app/colaborado

[truncado em 20000 de 21232 caracteres]

## 22/12 23:42 · sessao b57e2275b003 · TELA-DO-COLAB-NAVEGADOR-V2 · leitura · origem=Code

RESUMO: vermelho | perguntas de lei 0 | proximo: aval de reparo do passo 10, teto de 1 volta | onde: app/templates/chamados/meu_atendimento.html:505-542

## A. Entrada de obra

Aplicando os cinco itens de `CLAUDE.md:260-282`:

| Item do smoke | Já funciona? | Impacto comprovado | Destino |
|---|---|---|---|
| Passos 1–3 | Smoke pendente. O código contempla a retirada do ícone e a volta do primeiro acesso. | Originalmente 11 pessoas com 43 toques no ícone e 2 pessoas no primeiro acesso. Impacto atual [nao verificado]. | Completar o smoke existente. `app/core/tests/test_tela_do_colab_navegador.py:35-90` |
| Passo 4 | OK nas duas modalidades segundo x_2. O roteiro individual desse passo [nao verificado]. | Um colaborador no smoke. | Smoke existente. |
| Passo 5 | Trava implementada por formulário. | Classe original de 163 perguntas, 77 pessoas, conforme x_1. | Preservar a cura. `app/templates/chamados/meu_atendimento.html:505-538` |
| Passo 6 | Reenvio após recarga permitido. | Um colaborador no smoke. | Preservar a correção voluntária. `app/chamados/views.py:1316-1324` |
| Passo 7 | Os dois diálogos antecedem o envio. | Um colaborador no smoke. | Preservar os diálogos. `app/templates/chamados/meu_atendimento.html:477-497` |
| Passo 8 | Envio funcionando, apresentação duplicada. | Um colaborador observado. Universo [nao verificado]. | Usar o componente de aviso existente. `app/templates/chamados/meu_atendimento.html:52-56` |
| Passo 9 | Inconclusivo. Existe liberação por `pageshow`. | [nao verificado]. | Repetir com pendência preparada. `app/templates/chamados/meu_atendimento.html:539-542` |
| Passo 10 | **Reprovado.** O envio nativo permite abandonar a tela quando a rede falha. | Um colaborador, em Safari e no atalho, segundo x_2. Universo [nao verificado]. | Reparar a entrega obrigatória. `app/templates/chamados/meu_atendimento.html:530-542` |
| Rodapé | Sobrepõe conteúdo por posicionamento fixo. | Todas as páginas que usam as respectivas cascas. Número de pessoas [nao verificado]. | Correção visual sujeita à entrada. `app/templates/base.html:411-415`; `app/templates/base_app.html:146-153` |
| Número cortado | Existe uma insuficiência de espaço na navbar estreita. | Usuários da navbar correspondente. Número de pessoas [nao verificado]. | Correção responsiva. `app/static/css/hasner-ponto.css:238-256,501-505` |
| Espaço branco | O aviso é inserido antes do espaçador da navbar. | Usuários elegíveis ao convite de notificações no navegador instalado. Número [nao verificado]. | Corrigir a posição do aviso. `app/static/pwa.js:332-365` |
| Envio adicional | Existe registro de gravação de `12:00`. A origem do toque [nao verificado]. | Uma pergunta. | Esclarecimento pela trilha existente, conforme seção F. `app/chamados/views.py:1316-1324` |

### Entregas originais

- **Confirmar Batidas.** Ambos os dashboards passaram a oferecer os demais atalhos, sem o link para os lotes. A porta da supervisão continua protegida por `_gate`, devolvendo 404 quando necessário. A confirmação do colaborador permanece no Meu Atendimento. `app/templates/core/dashboard_colaborador_v2.html:54-99`; `app/templates/core/dashboard_colaborador.html:34-103`; `app/chamados/views_regularizacao.py:18-34`; `app/templates/chamados/meu_atendimento.html:6-30`.
- **Primeiro acesso.** As duas rotas de bater ponto levam ao onboarding com `next`. O onboarding valida o destino e a conclusão normal exige resposta JSON positiva. `Configurar depois` ainda confere somente o status HTTP, portanto um login que termine em HTML 200 pode ser interpretado como conclusão. `app/ponto/urls.py:11-12`; `app/ponto/views.py:263-265`; `app/core/views.py:439-465`; `app/templates/core/onboarding.html:126-129,318-338`.

**O passo 10 pertence à entrega da obra.** A F1 foi deixada expressamente para decisão pelo smoke. A reprovação impede o PRONTO, conforme o princípio que bloqueia bug comprovado no caminho e entrega obrigatória pendente. `app/docs/RELATO.md:1207`; `CLAUDE.md:168-174`.

Quanto aos demais itens da entrada:

- A cura da tela pode consumir as respostas HTTP e os avisos existentes. Cadastro ou lista ao DP não recuperam uma página perdida durante envio. `app/core/respostas.py:176-192`.
- MSG-1..4 permanece registrada, sem construção. A TRIAGEM-OFFLINE-SEM-CAMERA consta como revertida. A O199 foi encerrada sem pouso. A cura proposta dispensa modificar os respectivos juízes. `app/docs/BACKLOG.md:2727-2730,2954`.
- O teto original de duas voltas foi consumido. A volta 2 foi expressamente a última. Cabe propor um corte curto para reparar o smoke, nos termos do item 5 da entrada. `app/docs/RELATO.md:1208-1209,1221`; `CLAUDE.md:277-282`.

**Proveniência histórica.** A cópia não contém `.git`, cuja exclusão está documentada em `CLAUDE.md:350`. A origem por `git log/blame` do aviso dobrado, rodapé, corte do número e espaço branco permanece [nao verificado]. Há registros anteriores da unificação dos diálogos e da pílula do usuário em `app/docs/TICKETS.md:337,864`. Nenhum dos quatro pode ser classificado documentalmente como regressão desta obra sem o diff histórico.

## B. Caminho exato do envio

### Formulários de pergunta

Todos os formulários identificados por `data-resposta-pergunta` apontam para `chamados:responder_pergunta_disputa`. `app/templates/chamados/partials/_card_atendimento.html:80,174`; `app/chamados/urls.py:18`.

| Resposta | Caminho |
|---|---|
| Hora | Relógio da casa alimenta o input `resposta`. A guarda verifica interação. Hora implausível passa por dois diálogos antes da submissão. `app/templates/chamados/partials/_card_atendimento.html:119-145`; `app/templates/chamados/meu_atendimento.html:333-346,477-497` |
| Data e hora | Input `datetime-local`, confirmação por extenso quando aplicável e nova submissão. `app/templates/chamados/partials/_card_atendimento.html:148-154`; `app/templates/chamados/meu_atendimento.html:254-271` |
| Escolha | Radio obrigatório, submit normal. Inclui também as escolhas de posto e escala por dropdown. `app/templates/chamados/partials/_card_atendimento.html:112-117,155-167` |
| Não trabalhou | Formulários irmãos da pergunta de hora, com resposta oculta e `hxConfirmSubmit`. `app/templates/chamados/partials/_card_atendimento.html:169-179` |
| Folga e atestado | Quando oferecidos como opção da pergunta, seguem os mesmos formulários de escape acima. `app/chamados/models.py:4524-4536`; `app/templates/chamados/partials/_card_atendimento.html:174-179` |

Existem duas entradas na trava atual:

1. O evento `submit` do navegador.
2. O método `form.submit()` interceptado por formulário. Esse caminho é usado após confirmações, inclusive por `hxConfirmSubmit`, que chama diretamente `submit()`. `app/templates/chamados/meu_atendimento.html:505-538`; `app/templates/core/_dialogo.html:228-243`.

Ambos terminam em **submissão nativa**. A trava escreve `Enviando`, desabilita o botão e acompanha exceções síncronas. A falha posterior da requisição HTTP fica fora desse tratamento. A liberação restante depende de `pageshow`. `app/templates/chamados/meu_atendimento.html:519-542`.

Com rede, o servidor chama o core e devolve a resposta de ação, normalmente 302 para Meu Atendimento. `app/chamados/views.py:1320-1324`; `app/core/respostas.py:184-192`.

Sem rede, a própria navegação falha. Isso explica o mecanismo do erro observado no Safari. A aparência preta específica do atalho é comprovada somente pelo relato x_2, sua implementação no iPhone [nao verificado].

### Outros formulários da tela

| Formulário | Caminho com JavaScript ativo |
|---|---|
| Declaração de hora sem pergunta viva | `form-declara-hora`, `fetch` com `FormData`, tratamento JSON. `app/templates/chamados/partials/_card_atendimento.html:231-239`; `app/templates/chamados/meu_atendimento.html:407-434` |
| Folga/atestado pelo formulário de escape | `form-escape`, `fetch`, endpoint `responder_colaborador`. `app/templates/chamados/partials/_card_atendimento.html:410-425`; `app/templates/chamados/meu_atendimento.html:435-460` |
| Anexo | Seleção de arquivo dispara `fetch` multipart. O código testa `r.ok` e recarrega. `app/templates/chamados/partials/_card_atendimento.html:67-72` |
| Campo livre “Responder...” | `form-resposta-inline`, `fetch` com `FormData`, sem tratamento adequado de falha de rede e sem confirmar o resultado HTTP antes de atualizar a conversa. `app/templates/chamados/partials/_card_atendimento.html:432-437`; `app/templates/chamados/meu_atendimento.html:221-236` |

Os três formulários de texto/declaração/escape podem voltar à submissão nativa na ausência do JavaScript. O anexo depende do `onchange`. Os formulários de regularização, férias e pedido de correção também existem na tela e têm outras portas. `app/templates/chamados/meu_atendimento.html:18-29`; `app/templates/ferias/_meu_atendimento_ferias.html:8-15`; `app/templates/chamados/partials/_card_atendimento.html:202-206`.

### Service worker

O worker está registrado pelo código PWA carregado pelas cascas. Entretanto, ele **ignora todos os métodos diferentes de GET**, inclusive POST nativo e POST por `fetch`.

- O GET posterior ao redirect pode passar pelo worker.
- Navegação GET usa rede primeiro e tenta cache quando falha.
- Sem cópia em cache, o worker devolve `Response.error()`.

`app/static/pwa.js:11-14`; `app/static/sw.js:29-50,82-85`.

O estado efetivo do worker instalado no aparelho do teste está [nao verificado]. A cura do POST pode ser feita inteiramente na tela. [nao verificado]

## C. Menor cura para o passo 10

| Situação | Consultar `navigator.onLine` | Enviar por `fetch` protegido |
|---|---|---|
| Já sem rede | Pode impedir o envio quando detecta offline. | Falha capturada, formulário preservado. |
| Rede cai depois da consulta | A submissão nativa continua sujeita à página de erro. | Captura a falha assíncrona. |
| Servidor grava e resposta se perde | Resultado desconhecido. A navegação pode falhar. | Resultado desconhecido, com possibilidade de avisar e consultar antes de reenviar. |
| Sessão vencida | Segue redirect de autenticação. | Detecta redirect/login, inclusive HTML 200. |
| CSRF 403 | Abre resposta de erro. | Trata 403 e apresenta a indicação correspondente. |
| Recusa do servidor | Preserva o redirect normal com mensagem. | Deve preservar mensagem, tipo e retorno da recusa. |
| Anexo | Só verifica conectividade inicial. | Preserva multipart com `FormData` e verifica o resultado JSON. |
| HTMX e diálogos | Mantém comportamento atual. | Precisa entrar depois das confirmações e respeitar os contratos HTTP existentes. |
| Voltar | Continua dependente de `pageshow`. | Mantém a página em falha e restaura a trava no histórico. |
| Duplo toque | Continua sujeito à trava atual por formulário. | Pode travar todos os formulários da mesma pergunta durante a requisição. |

Fundamentos no código atual: `app/templates/chamados/meu_atendimento.html:221-236,477-542`; `app/core/views.py:1220-1230`; `app/core/respostas.py:176-192`; `app/templates/chamados/partials/_card_atendimento.html:72,80,174`.

**Recomendo a segunda opção**, aproveitando o contrato HTTP de HTMX que o servidor já oferece.

A view `responder_pergunta_disputa` usa `resposta_acao` em todos os ramos de POST autenticado. Com `HX-Request: true`, essa função devolve 204 e `HX-Trigger` contendo `showToast`, mensagem e tipo. Isso permite conhecer sucesso ou recusa antes de atualizar a tela. `app/chamados/views.py:1275-1288,1310-1324`; `app/core/respostas.py:176-181`.

A implementação proposta deve:

- Passar os dois caminhos de submissão pela mesma função de envio, depois da validação e dos diálogos.
- Preservar `FormData`, CSRF, a URL do formulário e a submissão nativa quando o script estiver indisponível.
- Reconhecer 204 com `HX-Trigger` válido, tratar login, 403, timeout e falha de transporte.
- Obter a tela atualizada por GET protegido e só substituir o documento depois de receber o HTML completo.
- Se o POST foi confirmado e apenas o GET falhou, informar que a resposta foi registrada e permitir atualizar a tela.
- Se o resultado do POST é incerto, pedir conferência da resposta antes de outro envio, sem repetir automaticamente.

A origem do feedback já existe em `app/templates/core/_dialogo.html:26-88`. Os eventos HTMX desses handlers precisam ser reproduzidos pelo consumidor do `fetch` quando aplicável.

Um `fetch` convencional que segue o 302 exige cuidado adicional: o GET final pode consumir a mensagem Django. Fazer depois `location.href = response.url` significa outro GET, sujeito à perda do aviso e a nova falha de rede. `app/core/respostas.py:184-192`; `app/templates/base.html:338`; `app/templates/chamados/meu_atendimento.html:52-56`.

### Resposta repetida é segura no servidor?

**Não há garantia de idempotência da gravação.**

- A view calcula `ja_respondida` e chama o core novamente. `app/chamados/views.py:1316-1324`.
- Enquanto a pergunta estiver viva, o core admite nova resposta, atualiza o instante e o ato, podendo desfazer validação anterior. `app/chamados/services/disputa_emissao.py:1644-1691,1700-1740`.
- A auditoria de gravação é chamada novamente. A deduplicação da nota do fio tem alcance próprio. `app/chamados/services/disputa_emissao.py:1756-1785`.
- A pergunta respondida pode continuar viva segundo o juiz existente. `app/core/juizes.py:1599-1631`.

Logo, a trava da tela reduz a repetição concorrente, mas uma nova requisição depois de resultado perdido pode produzir outra gravação.

A F3 merece correção no mesmo transporte: travar por pergunta, pois hora e Não trabalhou são formulários distintos com o mesmo destino. `app/templates/chamados/partials/_card_atendimento.html:80,174`; `app/templates/chamados/meu_atendimento.html:505-525`.

A F2 também procede estruturalmente. O campo livre possui seu próprio fluxo e exige avaliação de escopo para sua cura. `app/templates/chamados/meu_atendimento.html:221-236`.

## D. Aviso dobrado

O servidor produz uma mensagem `Resposta registrada.`. Existem duas apresentações dessa mesma mensagem:

1. A casca transforma `messages` em marcadores consumidos por `_dialogo.html`, que desenha o toast.
2. Meu Atendimento percorre novamente `messages` e desenha alertas locais.

`app/chamados/views.py:1324`; `app/core/respostas.py:184-192`; `app/templates/base.html:338`; `app/templates/base_app.html:92`; `app/templates/core/_dialogo.html:47-54`; `app/templates/chamados/meu_atendimento.html:52-56`.

Outras telas acessíveis ao colaborador apresentam a mesma duplicação estrutural:

| Tela | Segunda apresentação |
|---|---|
| Abrir chamado | `app/templates/chamados/form_abertura.html:12-15` |
| Detalhe do chamado | `app/templates/chamados/detalhe.html:14-18` |
| Detalhe local | `app/templates/chamados/detalhe_local.html:16-20` |
| Justificar | `app/templates/ponto/justificativa_form.html:13-15` |
| Submeter ausência | `app/templates/ponto/submeter_ausencia.html:12-14` |
| Regularizar retorno | `app/templates/ponto/regularizar_retorno.html:12-14` |
| Solicitar benefício | `app/templates/colaboradores/solicitar_beneficio.html:11-13` |
| Trocar senha | `app/templates/core/trocar_senha.html:32-33` |

A duplicação efetivamente observada em produção nessas outras telas está [nao verificado].

**Origem única a manter:** a apresentação central das cascas com `_dialogo.html`. Convém garantir que sua mensagem continue legível se o JavaScript falhar, pois atualmente os marcadores são ocultos. `app/templates/base.html:338`; `app/templates/base_app.html:92`; `app/templates/core/_dialogo.html:47-54`.

## E. Visual

| Defeito | Causa | Menor cura |
|---|---|---|
| Rodapé por cima dos botões | `position:fixed`, `bottom:4px`, `right:8px`, sem reserva correspondente de espaço no conteúdo. `app/templates/base.html:411-415`; `app/templates/base_app.html:146-153`; `app/static/css/hasner-ponto.css:275-285` | Colocar o rodapé no fluxo normal após o conteúdo, preservando os links. |
| Número cortado no topo | A marca e o lado direito da navbar resistem ao encolhimento. A regra mobile não acomoda adequadamente a largura da pílula. `app/static/css/hasner-ponto.css:70-86,238-256,501-505` | Liberar espaço da marca em tela estreita e assegurar largura suficiente para o número e as ações da pílula. |
| Branco abaixo do aviso | `pwa.js` insere o convite no começo do `body`, antes da navbar fixa e de seu espaçador. A casca `base_app` também possui espaçador apesar de não desenhar essa navbar. `app/static/pwa.js:352-365`; `app/templates/base.html:113-120,335`; `app/templates/base_app.html:83-95` | Inserir o aviso depois do espaçador da navbar real. Renderizar espaçador somente onde exista barra correspondente. |

O número da navbar é `user.username`, normalmente criado com o CPF sem formatação. Há também a matrícula na faixa azul do dashboard, sujeita a ellipsis. Sem imagem do smoke, qual dos dois números Ronald viu cortado está [nao verificado]. `app/templates/base.html:320`; `app/colaboradores/views.py:1333-1344`; `app/templates/core/dashboard_colaborador_v2.html:16`.

Rodapé e navbar são compartilhados por diversas telas, inclusive Espelho, Escala, Holerites e Meu Atendimento. O convite depende da condição de instalação e das permissões verificadas em `app/static/pwa.js:332-343`. A contagem de pessoas atingidas permanece [nao verificado].

**Distinção importante das cascas:** Safari e atalho PWA podem usar ambos `base.html`. A seleção de `base_app.html` decorre do modo app/WebView ou parâmetro correspondente. O smoke no ícone, por si só, não comprova a segunda casca. `app/core/utils.py:67-75`; `app/core/context_processors.py:195-210`.

## F. O envio de 23:09:49

O x_3 permite estabelecer:

| Horário | Evidência |
|---|---|
| 23:04:43 | GET no endereço de resposta, 302, seguido de GET Meu Atendimento. |
| 23:05:36 | Mesmo comportamento. |
| 23:09:49 | POST, 302, auditoria de `12:00` e GET Meu Atendimento no segundo seguinte. |
| 23:13:46 | POST, 302, sem linha correspondente de auditoria fornecida. |

Os dois GETs caem no retorno antecipado da view. Nenhuma resposta é lida ou gravada por esse ramo. `app/chamados/views.py:1273-1274`.

O POST das 23:09:49 comprova chegada ao servidor e gravação auditada. O campo `resposta_tocou` é apenas um valor submetido, preenchido pelo JavaScript durante a interação. Não distingue toque novo de uma eventual repetição do corpo da requisição. `app/templates/chamados/meu_atendimento.html:340-346`; `app/chamados/views.py:1310-1320`.

**Foi toque do testador ou reenvio do navegador? [nao verificado].** O IP variável e o GET posterior não resolvem essa distinção.

### POST das 23:13:46

O código permite vários retornos 302:

- Usuário sem vínculo.
- Pergunta inexistente para o colaborador ou disputa fora da condição admitida.
- Ausência de interação exigida para relógio.
- Recusa pelo core.
- Sucesso com falha no registro da auditoria.

`app/chamados/views.py:1275-1288,1310-1324`; `app/chamados/services/disputa_emissao.py:1644-1691,1756-1764`; `app/core/auditoria.py:17-27`.

**O ramo efetivo está [nao verificado].** A ausência de auditoria fornecida sequer prova, isoladamente, que houve recusa. Seriam necessários o corpo submetido, a mensagem devolvida ou outra evidência correspondente.

## G. Contrato proposto para o construtor

1. Fatia 1/2 — concluir o passo 10 da obra original. `CLAUDE.md:168-174`.
2. Arquivos: `chamados/meu_atendimento.html:505-542`, `chamados/partials/_card_atendimento.html:80-179` sob `app/templates/`, e teste Chromium existente.
3. Transporte único por pergunta, `fetch`, `FormData`, CSRF, confirmações preservadas e resultado HTTP explícito. `app/core/respostas.py:176-181`.
4. Atualização protegida da tela após resposta válida, com aviso único e possibilidade de nova correção.
5. RED `offline_antes`: página HTTP aberta, rede cortada, confirmar envio; hoje perde a tela, depois mantém valores, aviso, botão livre e zero POST. Mata submit nativo.
6. RED `rede_cai_durante`: iniciar online e cortar durante POST; hoje navegação falha, depois tela preservada. Mata solução exclusiva por `onLine`.
7. RED 

[truncado em 20000 de 22802 caracteres]

## 22/12 23:41 · sessao 6f81c38561f2 · - · - · origem=Ronald (tmux)

**Passo 10 vermelho.** As perguntas vivas enviam por navegação POST nativa e a trava só trata erro síncrono de JavaScript ou `pageshow`. A queda de rede provoca falha de navegação fora desse tratamento. Tanto o Safari como o ícone registram o service worker, que ignora POST. `app/templates/chamados/meu_atendimento.html:505-542`, `app/static/pwa.js:11-14`, `app/static/sw.js:29-50`.

### B. Caminhos

- Hora, data/hora, escolha e dropdown de posto/escala usam o mesmo formulário `data-resposta-pergunta` com CSRF e action `responder_pergunta_disputa`. Hora oculta montada pelo relógio de 24h passa diretamente pela guarda de confirmação por extenso, enquanto input visível pede confirmação. Hora implausível pede dois diálogos. Os callbacks usam `requestSubmit()` ou `submit()`. `app/templates/chamados/partials/_card_atendimento.html:80-168`, `app/templates/chamados/meu_atendimento.html:254-271`, `:291-329`, `:477-497`.
- Cada botão de “Não trabalhou” constitui outro formulário para a mesma action, com resposta oculta. `hxConfirmSubmit` cancela o submit inicial e chama diretamente `f.submit()` após confirmação. A trava atual envolve esse método. Folga, atestado e falta pertencem à lista de opções de hora. `app/templates/chamados/partials/_card_atendimento.html:169-179`, `app/templates/core/_dialogo.html:228-243`, `app/templates/chamados/meu_atendimento.html:527-538`, `app/chamados/models.py:4524-4536`.
- Declaração de hora sem pergunta viva e dropdown de motivos, incluindo folga e atestado, usam `responder_colaborador` via `fetch` com FormData, JSON, desabilitação de botão e tratamento de erro. `app/templates/chamados/partials/_card_atendimento.html:231-239`, `:384-425`, `app/templates/chamados/meu_atendimento.html:407-460`, `app/chamados/services/declaracao_texto.py:169-187`, `app/chamados/views.py:1102-1142`.
- Anexo usa `onchange` com `fetch` multipart e CSRF, reabilita em falha e recarrega em `r.ok`. Deve validar resposta JSON, pois depende de confirmação do servidor. `app/templates/chamados/partials/_card_atendimento.html:67-72`, `app/api/views.py:3031-3069`, `:3074-3111`.
- “Responder...” usa `fetch` POST com FormData, mas não trava, não trata rejeição de rede e interpreta toda resolução da promessa como sucesso, inclusive HTTP 403. `app/templates/chamados/partials/_card_atendimento.html:432-439`, `app/templates/chamados/meu_atendimento.html:221-236`, `app/chamados/views.py:1143-1166`.
- POST nativo ou fetch não sofre interceptação do service worker. GET posterior a redirect ou recarga está sujeito às regras de rede/cache do SW, que retorna `Response.error()` sem cópia. `app/static/sw.js:29-50`, `:82-85`.

### C. Cura

O teste antecipado por `navigator.onLine` ajuda somente quando a indisponibilidade é detectada antes do envio. Não trata perda durante POST ou resposta posterior, nem impede que o navegador abandone a tela após a perda. O comportamento preciso do Safari em cada corte é [nao verificado]. [nao verificado]

Recomendo fetch nos dois pontos terminais do envio, com trava por ação/pergunta e preservação dos diálogos. A porta existente já aceita `HX-Request: true`, devolvendo **204 + HX-Trigger com mensagem e tipo** tanto no sucesso quanto na recusa, sem flash/redirect. Todos os ramos POST autenticados de `responder_pergunta_disputa` usam esse envelope. Há precedente de leitura por fetch. `app/core/respostas.py:160-192`, `app/chamados/views.py:1275-1288`, `:1310-1324`, `app/templates/ponto/ausencias.html:267-278`.

Exigir status, envelope e resposta coerentes. Em sucesso ou recusa confirmados, mostrar a mensagem e obter a atualização da tela por GET protegido, usando apenas HTML recebido integralmente. Se GET falhar após sucesso confirmado, conservar a tela com indicação para atualizar, vedando reenvio automático. Uma resposta POST perdida deixa resultado ambíguo. Recomenda-se conferir a resposta armazenada antes de oferecer nova tentativa. `app/core/respostas.py:176-192`, `app/chamados/services/disputa_emissao.py:1700-1764`.

A alternativa clássica de fetch seguindo 302 também pode funcionar, consumindo e renderizando o HTML já recebido. Executar `location.href` depois perde o flash do primeiro GET e reabre a possibilidade de erro de rede. Há precedente de substituição de documento por HTML recebido. `app/core/respostas.py:183-192`, `app/templates/base.html:338`, `app/templates/base_app.html:92`, `app/templates/core/_dialogo.html:47-54`, `app/templates/ponto/bater_ponto.html:538-539`.

Sessão vencida pode redirecionar para login HTML 200, exigindo verificação de destino e envelope. CSRF 403 pode ser JSON mediante header AJAX ou HTML. FormData preserva campos e token. `app/config/settings/base.py:59`, `:107`, `:139`, `app/core/views.py:42-48`, `:76`, `:1220-1230`. Fetch manual precisa chamar explicitamente o feedback que o HTMX normalmente desenha, pois os ouvintes são eventos HTMX. `app/templates/core/_dialogo.html:61-88`.

Manter `pageshow` e limpeza das duas flags dos diálogos, limitar trava ao envio efetivo, liberar em cancelamento/falha confirmada, manter entrada nativa se a instalação do transporte falhar. O fallback integral sem JS para hora atualmente leva hidden `resposta_tocou` vazio à recusa do servidor. `app/templates/chamados/meu_atendimento.html:519-542`, `app/templates/chamados/partials/_card_atendimento.html:85`, `:140-142`, `app/chamados/views.py:1310-1315`. O teste sem JS atual cobre escolha. `app/core/tests/test_tela_do_colab_navegador_chromium.py:208-243`.

**Repetição após gravação não é idempotente.** A pergunta respondida pode continuar viva. A view calcula `ja_respondida`, mas não rejeita valores repetidos. O core relê sob trava e, autorizada a resposta, grava novo instante e ato, potencialmente desfaz validação, registra auditoria e aciona os efeitos do escape. A fusão de nota idêntica não elimina nova resposta. `app/chamados/juizes.py:1599-1631`, `app/chamados/views.py:1316-1324`, `app/chamados/services/disputa_emissao.py:1654-1691`, `:1700-1788`, `app/chamados/services/nota.py:95-109`.

### F. Linha do tempo

O dado x_3 registra POST 302 às 23:09:49, auditoria de `12:00` e GET do atendimento às 23:09:50. Isso demonstra resposta gravada, sem identificar se a origem foi toque humano ou reenvio. O campo `resposta_tocou` é transmitido pelo formulário e pode integrar o mesmo corpo reenviado. `app/chamados/views.py:1301-1324`, `app/templates/chamados/meu_atendimento.html:340-346`.

Os GET às 23:04:43 e 23:05:36 apenas redirecionam para atendimento antes de escritas. `app/chamados/views.py:1273-1274`. A origem desses GETs é [nao verificado].

O POST de 23:13:46 sem auditoria não identifica ramo recusante. Pode corresponder a pergunta indisponível, ausência de interação, valor inválido, vínculo encerrado, absorção ou mudança de vitalidade. O log também pode falhar depois da gravação. `app/chamados/views.py:1275-1288`, `:1310-1323`, `app/chamados/services/disputa_emissao.py:1644-1649`, `:1662-1691`, `:1756-1764`, `app/core/auditoria.py:17-27`. A causa individual é [nao verificado].

### Testemunha para contrato

O Chromium atual executa navegador real, porém mede `formdata` com destino `about:blank` em iframe e evento sintético de histórico. Não mede HTTP realmente cortado nem queda após commit. `app/core/tests/test_tela_do_colab_navegador_chromium.py:22-37`, `:121-135`, `:159-165`. Acrescentar servidor HTTP local e corte efetivo após carregar a tela, corte após aceitar o POST, confirmação com `submit()` e `requestSubmit()`, irmãos concorrentes, recusa, login, CSRF, preservação dos dados e correção posterior. [nao verificado] quanto ao resultado futuro.

## 22/12 23:40 · sessao 397da5f98395 · - · - · origem=Ronald (tmux)

D. A duplicidade corresponde a uma mensagem do servidor (`app/chamados/views.py:1324`, `app/core/respostas.py:184-192`) que as cascas encaminham ao toast global e Meu Atendimento também imprime como alerta (`app/templates/base.html:338`, `app/templates/base_app.html:92`, `app/templates/core/_dialogo.html:47-54`, `app/templates/chamados/meu_atendimento.html:52-56`). Manter o componente único da casa, preservando uma apresentação alternativa quando o JavaScript falha.

E. Os três defeitos têm causas distintas.

- Rodapé fixo sobre o conteúdo em ambas as cascas. Colocá-lo no fluxo normal após o conteúdo (`app/templates/base.html:411-415`, `app/templates/base_app.html:146-153`).
- Número da navbar vem de `user.username`, cadastrado normalmente como CPF (`app/templates/base.html:320`, `app/colaboradores/views.py:1333-1344`). Marca e lado direito da navbar não encolhem, e a regra responsiva não acomoda a largura necessária (`app/static/css/hasner-ponto.css:70-86,238-256,501-505`).
- Convite de notificações inserido antes da navbar e seu espaçador (`app/static/pwa.js:352-360`, `app/templates/base.html:335`). Inserir depois do espaçador. A casca sem navbar também contém um espaçador desnecessário (`app/templates/base_app.html:89`).

A origem temporal exata dessas linhas permanece [nao verificado]. O Git não existe nesta cópia, conforme a exclusão documentada em `CLAUDE.md:350`. Há registros anteriores da unificação do diálogo e da pílula do usuário em `app/docs/TICKETS.md:337,864`.

Duas janelas de leitura ultrapassaram 120 linhas sem justificativa prévia. Nenhum arquivo foi criado, editado ou apagado.

_6592 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
