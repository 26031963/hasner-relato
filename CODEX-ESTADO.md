# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 00:07** · publicado em **04/12/2026 00:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 00:07 · sessao 8f932ff6e213 · RAMO2-HERANCA-VAO · construtor · origem=Code

**70 testes passaram no recorte local de `espelho_c5`**. Executei os 34 testes de ponto e os 36 da catraca sem banco, com dublês em memória para as dependências ausentes. A execução oficial com Django e banco real segue [nao verificado]. [Teste de ponto](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:37) · [Catraca](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:507) [nao verificado]

Os nove erros vinham das chamadas de teste. Os dois dublês ainda exigiam o argumento `ano`, e o helper passava `DIA_21.year` na posição de `apur_ini`. Alinhei os três pontos à assinatura real e preservei as asserções. A catraca agora registra `[1025, 1044]`, as linhas medidas na cópia. O diff ficou restrito aos dois arquivos de teste. [Dublê do corte](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:517) · [Dublê da comp. 12](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:585) · [Helper](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:690) · [Registro B1](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:324) [nao verificado]

**RED local**. As chamadas da base reproduziram os nove `TypeError`. Com as chamadas corrigidas, cada mutante abaixo rodou em memória e falhou por asserção. [Testes ajustados](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:504) [nao verificado]

| Caso | Mutante e falha observada |
|---|---|
| PDF e espelho com vínculo ativo na véspera | Buscar células só no intervalo pedido excluiu a célula da véspera. O caso de 300 minutos retornou zero. [Asserção](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:574) |
| PDF da comp. 12 | Começar a coleta ao meio-dia da véspera excluiu a batida das 11h. O PDF retornou 8 h, com 0 h na tela. [Asserção](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:626) |
| Recorte do resumo | Filtrar pelo dia civil da entrada deslocou 5 h de 20/11 para 21/11. [Asserção](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:649) |
| Espelho sem virada de vínculo | Agrupar os cards pelo dia civil moveu a entrada das 03h de 20/11 para 21/11 nas duas janelas. [Asserção](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:665) |
| Cards com a mesma entrada | Deduplicar pela entrada descartou o primeiro período. [Asserção](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:711) |
| Catraca | Restaurar `[1049, 1068]` no registro quebrou a igualdade com o censo. [Asserção](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:568) |

**Commit pendente.** A sessão tem acesso de leitura aos metadados Git da cópia [nao verificado]. Mensagem preparada: [nao verificado]

```text
RAMO2-HERANCA-VAO espelho_c5 ajusta chamadas dos REDs e registro B1

OBRA: RAMO2-HERANCA-VAO
LEI-AKITA: origem=ponto/services/espelho.py:358, testemunha=ponto/tests/test_ramo2_heranca_vao.py:504 e core/tests/test_medida_turno_do_par.py:568, RED=nove erros de assinatura na base e falha da catraca com endereços antigos, quem-mais-le=relatorios/pdf_espelho.py:238, juizes novos=0, padrao=juiz unico

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 04/12 00:04 · sessao 12d0c18568f3 · FIO-DUP-BUG31-PAI · censo · origem=Code

### 1. Onde o BUG 31 ainda responde pelo pai

`retencao_da_retratacao()` chama `irmas_respondidas_sem_consumo(ch, **corte)` para qualquer chamado, inclusive o pai de categoria `disputa_supervisao`. Se houver IDs pendentes, devolve `('irma_orfa', ids)`. Na unidade S128, isso registra `retratacao_retida_irma_orfa` e retorna `(False, 'retencao')` antes de chegar a `ch.reconciliar()`. É esse veto antecipado que resta. O materializador já usa o predicado do modelo para encaminhar o pai ao O168. `app/chamados/reconciliador.py:440–463`, `:487–491`, `:573–607` · `app/chamados/services/materializacao.py:1375–1387`

### 2. Autoridade existente

- **Quem entra no gate.** `ChamadoColaborador.tem_guarda_de_conversa_no_reconciliar()` exige `bool(self.pk)` e `self.categoria == 'disputa_supervisao'`. `reconciliar()` chama `_gate_conversa_do_pai()` pela decisão de fechamento. `app/chamados/models.py:668–689`, `:699–716`, `:726–746`
- **Quem julga.** O juiz registrado é `ponto.supra_juiz.pode_executar_csf()`. Ele autoriza se `perguntas_que_seguram_csf()` vier vazia. O gate lê essa mesma lista. O predicado registrado é `DisputaSupervisao.respostas_sem_veredito()`, com corpo em `sem_veredito_entre()`. Conta resposta com instante e texto não vazio, sem validação e sem materialização. O168 e BUG 31 passam `ignorar_tranca=True`. `app/core/juizes.py:315–316` · `app/chamados/models.py:2038–2075` · `app/chamados/juizes.py:1662–1671`, `:2241–2244` · `app/ponto/supra_juiz.py:561–589`
- **Universo.** O168 reúne as perguntas de **todas** as disputas cujo `chamado` é o pai e as que têm esse pai como `chamado_destino`. Devolve IDs únicos e ordenados. O BUG 31 inclui as que têm o chamado como destino e, pela origem, só as cujo destino está nulo ou fora de `VIVOS`. Assim, o O168 inclui também a pergunta da disputa do pai que tem outro destino vivo. `app/ponto/supra_juiz.py:552–576` · `app/chamados/models.py:4035–4041` · `app/chamados/juizes.py:2238–2244`

### 3. Censo de leitores

O grep das chamadas e dos aliases deu **4 chamadas diretas** ao BUG 31 em produção. **Uma** ainda o usa para vetar a retratação do pai. **Duas** ainda podem consultá-lo sobre o pai, contando também a reabertura HX. `app/chamados/reconciliador.py:451` · `app/chamados/services/disputa_emissao.py:2147–2159` · `app/chamados/services/materializacao.py:1378` · `app/chamados/management/commands/auditar_invariantes_chamados.py:984–1002`

| Sítio | Decisão |
|---|---|
| `app/chamados/reconciliador.py:451` | Veta a retratação sem testar se o pai pertence ao O168. |
| `app/chamados/services/materializacao.py:1378` | Já delega o pai ao O168. Consulta o BUG 31 para os demais alvos. |
| `app/chamados/services/disputa_emissao.py:2149–2159` | HX consulta o crédito do BUG 31 para decidir se tenta **reabrir** um pai fora de `VIVOS` cuja disputa segue aberta. |
| `app/chamados/management/commands/auditar_invariantes_chamados.py:984–1002` | I12r consulta o BUG 31 para classificar o piso de chamados dos módulos de turno enumerados em `:12`. I21 mede invisibilidade com ambos os credores fora de `VIVOS`, em `:1602–1612`. |

Há **4 chamadas à retenção compartilhada**, sem outro predicado local de conversa. São a S128, o fecho forçado `encerrar_com_retencao`, o vigia de premissa morta e o portão de rejeição de justificativas. O fecho forçado está expressamente fora do O168 por nome. `app/chamados/reconciliador.py:531–543`, `:586–592` · `app/chamados/management/commands/reconciliar_chamados.py:64–81` · `app/ponto/services/justificativa.py:311–317`, `:342–350` · `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:26–36`

### 4. RED pela regra

- **Cadastro.** Colaborador ativo com vínculo no dia, pai persistido e aberto com categoria e módulo `disputa_supervisao`, subcategoria `orfao_14h`, e turno encerrado. Uma disputa aponta para o pai. A pergunta tem instante e texto de resposta, sem validação nem materialização, e aponta para um destino terminal. A fixture existente tem como plantar esse destino como passivo. `app/chamados/tests/test_laco_hx_x_bug31.py:37–43`, `:45–84`, `:118–129`, `:147–148` · `app/chamados/catalogo/premissa.py:43–50` · `app/chamados/reconciliador.py:287–290`
- **Pela regra**, ao chamar `retratar_com_motivo(pai)`, o pai deve seguir até `reconciliar()`. O168 mantém o pai vivo, registra `fechamento_recusado` com motivo `conversa_exige_decisao_humana` e põe `retido_pela_conversa` no fio com o ID da pergunta. **Hoje**, o BUG 31 toma a decisão antes do gate e grava `retratacao_retida_irma_orfa`. O RED deve exigir a trilha do O168 e a ausência da trilha do BUG 31 para esse pai. Afirmar só que o pai continua vivo passaria hoje. `app/docs/RELATO.md:1` · `app/chamados/models.py:730–760` · `app/chamados/reconciliador.py:487–491`, `:586–607` · `app/chamados/tests/test_laco_hx_x_bug31.py:118–129`, `:154–167`

### 5. Mão dupla

Rodei `bin/mao_unica.py` com os **três caminhos propostos** e o resultado foi **mão dupla**: `app/chamados/reconciliador.py` para limitar a delegação ao caminho da retratação, `app/chamados/management/commands/reconciliar_chamados.py` para o vigia ler o mesmo caminho em seco e `app/chamados/tests/test_laco_hx_x_bug31.py` para o RED. Esse recorte preserva a retenção compartilhada pelos atos fora de `reconciliar()`. `bin/mao_unica.py:199–237`, `:281–285` · `app/chamados/reconciliador.py:531–543`, `:586–607` · `app/chamados/management/commands/reconciliar_chamados.py:64–81` · `app/chamados/tests/test_laco_hx_x_bug31.py:140–167`

### 6. Perguntas de lei

**Nenhuma.** O desenho escrito manda o pai ao O168 e retira do BUG 31 a decisão sobre ele nessa retratação. O corte O168-JUIZ-DO-VEREDITO e a L-130 já dão o predicado. `app/docs/RELATO.md:1` · `app/docs/BACKLOG.md:2190` · `app/docs/CORTES.md:522` · `app/docs/LEIS.md:151`

O RED foi descrito por leitura. Sua execução, a incidência atual em produção e a confirmação do hash pelo Git nesta cópia ficam **[nao verificado]**.

## 03/12 23:54 · sessao b0dc00cbd3f8 · E4C-F5-82-FALTA · construtor · origem=Code

Restaurei `.order_by('id')` em `perguntas_do_app`. A consulta volta a receber o campo obrigatório, e `chave_ordem_pergunta` continua definindo a ordem de exibição. [pergunta_no_app.py:58](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/services/pergunta_no_app.py:58) · [ordem_perguntas.py:3](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/services/ordem_perguntas.py:3)

Os 16 testes do recorte em memória passaram com o pré-carregamento isolado de `fio`. Na base e com o mutante `.order_by()` aplicado em memória, os mesmos três testes do Resolver falharam com o `TypeError` esperado. O cartão misto foi conferido por leitura, com execução [nao verificado] porque exige banco. [r.md:19](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/r.md:19) [nao verificado]

O diff, o motivo em três linhas e o censo de leitores estão em [r.md](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/r.md).

## 03/12 23:44 · sessao 6a6be0693a17 · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

A sonda agora grava `#medida` durante o próprio `load`. Ela executa o callback de restauração do scroll depois dos ouvintes do componente e coleta os três envios antes de devolver o controle ao Chromium. As asserções permanecem idênticas às da base. [Sonda](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/core/tests/test_volta_ao_contexto_chromium.py:46) · [Asserções](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/core/tests/test_volta_ao_contexto_chromium.py:77)

O mutante troca `callback(performance.now())` por `window.requestAnimationFrame(callback)`. Isso adia o restauro para depois da medição. O RED esperado é a falha da asserção que exige scroll de `38` no painel. Execução do mutante [nao verificado]. [Descrição do RED](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/r.md:9)

A checagem estática retornou `0`. As execuções no Chromium, isolada e sob carga, ficam para a sessão [nao verificado]. O relato inclui a linha `LEI-AKITA` e termina com `C6D-TELA: load 0`. [r.md](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/r.md:11)

## 03/12 23:39 · sessao c4e41c506251 · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

Corrigi a inscrição do contrato em `core/respostas.py`. O selo passou com **4 testes, 0 falhas e 0 erros**. O mutante restaurou em memória a docstring da c6b, sem os quatro campos, e fez o teste falhar novamente com `['core/respostas.py'] != []`. [Contrato](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/core/respostas.py:1) · [RED e mutante](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/r.md:9)

**Chromium bloqueado.** Nas três rodadas antes e nas três depois da inscrição, a sonda parou na busca pelo executável, antes de abrir a página. A causa `a` ou `b` e o conteúdo de `<output>` no erro original ficam **[nao verificado]**. O rc final foi **1**. [Sonda](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/core/tests/test_volta_ao_contexto_chromium.py:13) · [Saída observada](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/r.md:15)

O commit ficou pendente porque os metadados Git da cópia ficam fora das raízes graváveis. A linha `LEI-AKITA` está no relato. [Entrega](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/r.md:25) [nao verificado]

## 03/12 23:36 · sessao 22a1f8b9a889 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Removi `_acao_cadastral` da assinatura de `test_MORDE_dia_de_hoje_nao_entra`. O decorador usa `patch(..., new=...)` e não injeta argumento. O diff ficou restrito a essa linha do teste. [Decorador e assinatura](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/escala/tests/test_f3_beco1_folga_na_lista.py:28) · [Alteração](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/escala/tests/test_f3_beco1_folga_na_lista.py:186) [nao verificado]

- No ensaio em memória, com insumos simulados, o teste corrigido passou (`rc 0`). O mutante removeu apenas a chamada `fim = _fim_ate_ontem(fim, hoje)` da lista do beco. Com isso, `2026-11-05` apareceu como C11 e a asserção falhou (`rc 1`, um `AssertionError`). [Corte da janela](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/escala/services/cadastro_realidade.py:634) · [Asserção](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/escala/tests/test_f3_beco1_folga_na_lista.py:189) [nao verificado]
- A suíte de folha passou com 24 testes, zero erros e zero falhas (`rc 0`). A execução do arquivo inteiro de escala parou na importação de `django.contrib` (`rc 1`). O RED e o GREEN com a fixture Django ficam **[nao verificado]**. [Suíte sem banco](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/folha/tests/test_os6_fio_unico_sem_banco.py:9) · [Importação](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/escala/tests/test_f3_beco1_folga_na_lista.py:19) [nao verificado]

A regra do construtor veda o commit e o wrapper exige que o `HEAD` permaneça na base. O rodapé registra o hash da base, o `rc` do mutante em memória e o `rc` da execução final de escala. [Regra do construtor](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/bin/codex_pergunta.sh:809) · [Inventário](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/bin/codex_pergunta.sh:1008) [nao verificado]

C16-OS6: 34bdaf5674c1d812c42e05632729db697d1f9830 1 1

## 03/12 23:35 · sessao 1316f5501e85 · TELA-VOLTA-AO-CONTEXTO · leitura · origem=Code

- **`test_selo_diagrama_do_codigo` (2 FAIL) — derivados desatualizados pelo diff da obra.** `ARQUITETURA.mmd` e `MAPA.md` ainda mostram 11 perguntas de `tela` com juiz. O registro de `destino_volta`, introduzido pela obra, eleva a contagem a 12 e acrescenta a pergunta ao MAPA. Retirar só esse registro em memória elimina o diff do MMD. `app/docs/CORTES.md:663` · `app/core/juizes.py:762` · `app/docs/ARQUITETURA.mmd:358` · `app/docs/MAPA.md:91` · `app/core/management/commands/gerar_diagrama.py:344,774,781`
- O segundo FAIL ocorre na checagem após restaurar o MMD original. O escritor dos dois arquivos é **`python3 bin/gerar_diagrama.py`**, sem `--check`. `app/core/tests/test_selo_diagrama_do_codigo.py:85-98` · `bin/gerar_diagrama.py:15` · `app/core/management/commands/gerar_diagrama.py:921-934`
- **`test_selo_mapa_contrato` (1 FAIL) — defeito da obra.** O novo registro inclui `core/respostas.py` no universo do selo. A docstring carece de `@bolha`, `@entra`, `@sai` e `@invariante`, e o módulo está fora do passivo. Reproduzi o FAIL em leitura. A correção é inscrever o contrato na docstring. `app/core/juizes.py:762` · `app/core/respostas.py:1-4` · `app/core/mapa/contrato.py:152-184` · `app/core/tests/test_selo_mapa_contrato.py:41-49`
- **`test_volta_ao_contexto_chromium` (1 ERROR) — falha na sonda, infra provável.** O Chromium saiu com código 0 e o regex encontrou `<output id="medida">`, mas `json.loads` falhou no primeiro caractere, antes das asserções de scroll e filtros. O traceback não mostra o timeout de 60 s. A sonda depende de `load` e `requestAnimationFrame`, sem confirmação de conclusão antes de ler o DOM. O motivo de faltar JSON válido e um eventual defeito no JS da obra ficam **[nao verificado]**. `app/core/tests/test_volta_ao_contexto_chromium.py:34-54,62-84`
- **Main `c8edffe49` e base `85adc01df`.** A cópia disponível não traz essas árvores. O mesmo vermelho na main e qualquer contribuição adicional da recomposição ficam **[nao verificado]**.

## 03/12 23:19 · sessao 5c2f2db12883 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A c15 ficou aplicada na cópia. A tarefa publica uma única porta do dia, sem `para_retencao`. O botão do tipo exige fio com dono em `nao_sei` e `ninguem`, tanto no retrato gravado quanto no legado. O teste do bloqueio percorre o export e a lavra com os turnos publicados pela fonte. [Cura e leitores](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/r.md:5) [nao verificado]

**20 casos RED deram `1 → 0` por caso.** A matriz final passou com 24 testes. O caso do backfill foi acrescentado depois da rodada inicial e reexecutado contra os fontes da c14. [Matriz e motivos das falhas](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/r.md:11) [nao verificado]

Os nove mutantes de código devolveram `rc=1`. Eles reabrem a exceção de `ninguem`, retiram a publicação cadastral comum, restauram as leituras locais de dono, impõem o fio agregado aos turnos ou reintroduzem o kwarg. O mutante textual da `LEI-AKITA` apontou para uma linha inexistente e foi rejeitado. [Mutantes](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/r.md:42)

A proibição de `git commit` do brief deixou a entrega em diff. O `r.md` contém o corpo proposto e fecha com o SHA-256 do diff, 20 casos e `rc=0`. Suíte de pouso, testes com banco e produção [nao verificado]. [Limites e mensagem proposta](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-225526/app/r.md:60) [nao verificado]

## 03/12 23:17 · sessao 0504998bdb48 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A c2 marca o encerramento depois de escrever o veredito e antes de fechar o Chromium, independentemente de `urlRecarga`. Saída prematura e erro de Fetch durante a medição seguem para `motivo` no JSON, inclusive quando o erro chega junto de `pronto`. [app/core/tests/smoke_feriado_chromium.js:34] [app/core/tests/smoke_feriado_chromium.js:60] [app/core/tests/smoke_feriado_chromium.js:129]

O censo encontrou um único driver `.js` com `once('exit')`. O mutante descrito em `r.md` remove o `.catch(...)` do Fetch, expondo novamente a rejeição sem tratador. As asserções dos quatro cenários foram preservadas. [app/core/tests/smoke_feriado_chromium.js:41] [app/core/tests/r.md:11] [app/core/tests/test_smoke_feriado_chromium_encerramento.py:14]

Node indisponível no ambiente. Execução da c2 e do mutante pela suíte [nao verificado]. [nao verificado]

C2-SMOKE: arquivos=2 guarda=app/core/tests/smoke_feriado_chromium.js:133 mutante=.catch(erro node=nao

## 03/12 23:15 · sessao 32f93a778a73 · ESCALA-NAO-DESCREVE · construtor · origem=Code

Implementei a c5 na cópia. O Plano de Folgas recalcula a competência entregue, publica na Pauta DP a lista por colaborador, dia e campo, com antes e depois, e preserva os registros de TXT. Na guarda, o cálculo do devido é feito em memória. `escala/folgas.py:795`

O desmentido de calendário usa `editar_dia` e fica gravado na célula, inclusive quando a foto da folga está ausente. A materialização e a divergência leem a decisão da célula. `escala/folgas.py:83`, `escala/folgas.py:399`, `escala/views_plano_folgas.py:169`

**Verificação local:** 70 testes sem banco passaram. Os quatro REDs deram `rc=1` na c4 e `rc=0` na c5. Cada mutante voltou a falhar com `rc=1`. [r.md](/home/ronald/wt-codex-escala-nao-descreve-225526/app/r.md:15) [nao verificado]

- **L1** — retirar a lista diária da Pauta ou pular o recálculo fora da guarda. `escala/folgas.py:840`, `escala/folgas.py:847`
- **L2** — repor o laço da c4 que registrava e invalidava TXT. `escala/folgas.py:795`
- **L3** — devolver as datas brutas do calendário ou retirar o encaminhamento da confirmação à edição humana. `escala/folgas.py:83`, `escala/views_plano_folgas.py:169`

`CORTES.md` ficou idêntico ao blob da base `6df340d41`. O commit ficou pendente pela proibição de `git commit` e pela restrição de escrita em `.git`. A mensagem `LEI-AKITA` está no relato. O caso 5a com ORM, a suíte Django completa e a certificação pelo Code e pelo opus seguem [nao verificado]. [r.md](/home/ronald/wt-codex-escala-nao-descreve-225526/app/r.md:24)

## 03/12 23:12 · sessao 080944dd632f · E4C-F5-82-FALTA · construtor · origem=Code

Deixei a cura no diff local, sem commit, conforme a restrição do brief. `historico` e `respondidas` agora compartilham a ordem de `chave_ordem_pergunta`, aplicada aos objetos `PerguntaDisputa`. As encerradas entram no histórico com o rótulo da RESOLVER. A âncora continua escolhida por `(chamado_destino_id is None, pk)`. `app/api/views.py:2583`, `app/api/views.py:2598`, `app/chamados/services/ordem_perguntas.py:1`

Apliquei os três hunks literais do cartão misto. A única asserção da RESOLVER com várias perguntas usa a mesma data e espera PK crescente, que já é o desempate da chave comum. Os outros casos conferem um item ou histórico vazio. As expectativas foram preservadas. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:27`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:378`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:681`, `app/ponto/tests/test_resolver_passa_na_frente.py:341`, `app/ponto/tests/test_resolver_passa_na_frente.py:360`, `app/ponto/tests/test_resolver_passa_na_frente.py:504`

**Execução**

- Em memória, passaram 17 testes, incluindo os 15 da matriz RESOLVER, o novo caso de histórico misto e a checagem estática da consulta. A matriz direta falhou na importação do fio. Na execução que passou, adaptei em memória o dublê de `order_by()` sem argumento e forneci um dublê do eleitor, que ficou sem chamadas. `app/ponto/tests/test_resolver_passa_na_frente.py:49`, `app/ponto/tests/test_resolver_passa_na_frente.py:163`, `app/api/views.py:2533`, `app/chamados/services/pergunta_no_app.py:58`, `app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:88`
- O teste misto falhou na base com `[1, 2, 3, 4]` em vez de `[4, 2, 3, 1]`. Passou com a cura e falhou com ambos os mutantes em memória. Remover a ordenação deixou a encerrada no fim. Trocar a chave por `p.pk` reproduziu a ordem da base. `app/api/views.py:2594`, `app/chamados/tests/test_ordem_historico_resolver.py:47`
- A execução Django dos dois módulos solicitados parou na importação de `django.core`, com rc 1. O cartão misto e seus mutantes ficam [nao verificado]. Na execução exploratória do módulo C7 completo, um caso adicional parou por falta de `django.db`. `app/manage.py:11`, `app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:84`, `app/chamados/services/tarefa_do_dia.py:567`

**Mutantes propostos para os testes restaurados** [nao verificado]

As linhas abaixo são de `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py`. A execução desses mutantes fica [nao verificado].

| Linha | Regra que o mutante remove |
|---|---|
| 378 | Fazer a API escolher a aberta própria depois que a disputa externa ganhou a eleição. |
| 438 | Ler ID, contador e permissão da primeira disputa vinculada ao destino. |
| 453 | Usar todas as perguntas do cartão para vetar a correção, incluindo a pendência da outra disputa. |
| 491 | Traduzir `correcao_indisponivel` como sucesso no POST Web. |
| 517, 531 | Remover a guarda de disponibilidade antes da trava e, em outro mutante, remover a releitura sob a trava. |
| 551 | Calcular a disponibilidade do botão sem delegar a `permite_correcao_no_cartao`. |
| 561 | Publicar o ID da disputa da pergunta âncora em vez da eleita pelo destino. |
| 570 | Gravar o incidente na disputa de menor PK quando a abertura empata. |
| 598, 611 | Ordenar a gaveta do explicador por PK, inclusive quando falta a data. |
| 631 | Propagar a falha da explicação externa com data legada inválida para o modal inteiro. |
| 706, 717 | Ordenar as perguntas do corpo do fio por PK, alterando o modal e o cartão Web. |
| 727 | Ordenar por PK depois de juntar pendentes e histórico em `chamados_v2`. |
| 737 | Ordenar as perguntas do detalhe avulso por PK. |
| 743 | Restaurar a ordem por PK em `historico` e `respondidas` de `disputa_perguntas`. |
| 760 | Renderizar a lista da aba Mensagens por PK. |
| 768 | Ordenar a lista da mensageria pelo instante da resposta. |

C26C-E4C: sem_commit RESOLVER(15/15_em_memoria)+historico_misto(1/1)+costura(1/1)+Django_bloqueado 1

## 03/12 23:02 · sessao 311870a052d0 · E4C-F5-82-FALTA · construtor · origem=Code

Recompus **18 dos 21 hunks** nos três arquivos autorizados da cópia `225433`, no HEAD `ee5c7b6c37ceecf53bb2ea6484b9304e09351b90`. A entrega ficou em diff local. O pedido de commit conflita com a proibição expressa de `git commit` e de alterações em `.git*`. [nao verificado]

### Hunks de `api/views.py`

| Hunk do anexo | Resultado |
|---|---|
| `-1` | Literal. Importa `re` para validar o ID do cartão. [views.py:1](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:1) |
| `-963` | Literal. Importa a carga do fio, o seletor de cartão e a regra de correção. [views.py:973](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:973) |
| `-994` | Literal. Importa a chave de ordenação no GET. [views.py:1004](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:1004) |
| `-1011` | Literal. Usa a carga em lote, agrupa as perguntas da consulta do app pelo cartão e aplica a ordem da c25. [views.py:1022](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:1022) |
| `-1110` | Literal. Obtém a disputa eleita e confere a titularidade antes de ler o contador. [views.py:1103](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:1103) |
| `-1164` | Literal. O JSON usa as perguntas agrupadas, o contador da eleita e a regra de correção do fio. [views.py:1162](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:1162) |
| `-2542` | Literal. Importa o eleitor em lote no painel de perguntas. [views.py:2533](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:2533) |
| `-2589` | Encaixado. A eleição da âncora entra depois da inclusão das decisões do Resolver e da ordenação por ID da main. A âncora usa as pendentes, como na c25. [views.py:2590](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:2590) |
| `-2695` | Literal. Valida o corpo e o `chamado_id`, chama a porta de correção e traduz sua recusa. [views.py:2709](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:2709) |

### Hunks de `test_e4c_f5_82c3c_cartao_misto.py`

| Hunk do anexo | Resultado |
|---|---|
| `-24` | Recusado. `ERROR` e `get_messages` ficariam sem uso após a recusa de `-284`. `fb670ec07:app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:27,447` |
| `-79` | Literal. A fixture aceita `categoria` com o mesmo padrão. [test_e4c_f5_82c3c_cartao_misto.py:84](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:84) |
| `-95` | Literal. A fixture aceita `dia` com o mesmo padrão. [test_e4c_f5_82c3c_cartao_misto.py:100](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:100) |
| `-114` | Literal. Adiciona o helper do POST de reabertura. [test_e4c_f5_82c3c_cartao_misto.py:119](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:119) |
| `-145` | Literal. Usa o helper com o mesmo payload e as mesmas asserções. [test_e4c_f5_82c3c_cartao_misto.py:154](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:154) |
| `-187` | Encaixado. O teste de travas entra antes do teste de recusa adiantada da main, preservado integralmente. [test_e4c_f5_82c3c_cartao_misto.py:199](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:199) | [nao verificado]
| `-284` | Recusado por inteiro. Os testes chamam `_login_colab_a8`, definido no hunk `-318`, também recusado. `fb670ec07:app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:366,656` |
| `-318` | Recusado por inteiro. O teste A8 exige que `historico` siga a data do evento. A main ordena esse campo por ID após incluir o Resolver. A reprodução em memória produziu `3, 2, 1` pela ordem A8 e `1, 2, 3` pela ordem da main. `fb670ec07:app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:699` [views.py:2593](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/api/views.py:2593) |

### Hunks de `test_medida_turno_do_par.py`

| Hunk do anexo | Resultado |
|---|---|
| `-108` | Literal. Derivações passam de 81 para 80 e B1 de 78 para 77. [test_medida_turno_do_par.py:111](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/core/tests/test_medida_turno_do_par.py:111) |
| `-181` | Literal. Retira `_explicar_validada` do registro B1. [test_medida_turno_do_par.py:183](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/core/tests/test_medida_turno_do_par.py:183) |
| `-260` | Encaixado. O acréscimo de duas linhas da c25 desloca a ocorrência de `724` para `726`. A ocorrência em `views_core.py` segue em `718`. [test_medida_turno_do_par.py:262](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/core/tests/test_medida_turno_do_par.py:262) |
| `-273` | Literal. Retira o endereço de `_explicar_validada` do registro de linhas. [test_medida_turno_do_par.py:274](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/core/tests/test_medida_turno_do_par.py:274) |

### Testes e RED [nao verificado]

- **113 casos executados, 107 passaram e 6 pararam por falta de `django.db`.** Os 35 casos da catraca passaram pelo rito em memória documentado no arquivo. Dos 78 casos de `chamados`, 72 passaram. A contagem exclui a falha de importação da suíte do cartão e as sondas em memória. [test_medida_turno_do_par.py:28](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/core/tests/test_medida_turno_do_par.py:28) [test_e4c_f6f7_c7_sem_banco.py:76](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:76) [test_reabertura_fantasma.py:53](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_reabertura_fantasma.py:53) [test_e1_v5_familia.py:94](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e1_v5_familia.py:94) [nao verificado]
- **Mutante do teste novo de travas.** Adicionei em memória uma chamada que trava os dois chamados antes da chamada que inclui a disputa fechada. Com consultas simuladas, o mutante inverteu a ordem e falhou na comparação. O código atual passou nessa sonda. O RED do POST completo com travas reais de PostgreSQL segue **[nao verificado]**. [fio.py:2546](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/services/fio.py:2546) [test_e4c_f5_82c3c_cartao_misto.py:241](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:241) [nao verificado]
- **RED da catraca.** Com a versão anterior do explicador injetada em memória, a contagem voltou a 81 e a asserção que exige 80 falhou. [explicador.py:47](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/services/explicador.py:47) [test_medida_turno_do_par.py:551](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/core/tests/test_medida_turno_do_par.py:551)
- **Pendências.** A suíte do cartão parou ao importar `django.contrib`, e os demais testes ORM ficaram sem execução. O comando do Ruff com `ruff.toml` parou com `No module named ruff`. Os três arquivos compilaram, o `git diff --check` passou e a comparação da AST preservou as asserções existentes e os blocos `try`. [test_e4c_f5_82c3c_cartao_misto.py:26](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:26) [settings_test.py:4](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/config/settings_test.py:4) [ruff.toml:4](/home/ronald/wt-codex-e4c-f5-82-falta-225433/app/ruff.toml:4) [nao verificado] [nao verificado]

C26-E4C: commit=sem_commit hunks_aplicados=18 hunks_recusados=3 testes_rodados=113 [nao verificado]

## 03/12 23:01 · sessao 45ce8680d731 · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

Reapliquei a intenção do anexo em uma única linha. O registro B1 de `regularizar_retorno` passou de `[3417]` para `[3416]`, onde está a chamada `.date()` na cópia. [Registro do teste](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/core/tests/test_medida_turno_do_par.py:346) · [Chamada medida](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/ponto/views.py:3416) [nao verificado]

- `core.tests.test_medida_turno_do_par` passou os 35 testes no modo `unittest` em memória documentado no arquivo, com rc `0`. [Modo de execução](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/core/tests/test_medida_turno_do_par.py:28) [nao verificado]
- O RED original e o mutante em memória que restaura `[3417]` falharam com rc `1` na mesma asserção. O censo mediu `[3416]` nas duas execuções. [Asserção](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/core/tests/test_medida_turno_do_par.py:568)
- A execução conjunta dos dois módulos via Django retornou rc `1` na importação de `django.core`. O resultado funcional de `core.tests.test_destino_volta` ficou [nao verificado]. [Importação no runner](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/manage.py:11)

O commit ficou pendente porque os metadados Git ficam fora das raízes graváveis. A edição ficou restrita ao teste. O rodapé solicitado para `r.md` usa o hash da base e o rc da execução conjunta. [Única linha editada](/home/ronald/wt-codex-tela-volta-ao-contexto-225745/app/core/tests/test_medida_turno_do_par.py:346) [nao verificado]

C6-TELA: 1f2d6a755325af65f882a8f2bb81fa6952df8c60 1

## 03/12 22:57 · sessao d75581ada86e · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**RED bloqueado pela falta de `node` no ambiente.** O teste parou com `FileNotFoundError` antes de iniciar o driver. A corrida no driver e seu vínculo com as quedas relatadas seguem [nao verificado]. [Teste RED](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:22) [nao verificado]

Deixei o teste e o dublê CDP na cópia. O ensaio isolado do dublê confirmou que ele mantém o Fetch pendente até `SIGTERM`, preserva `Gatilho ausente no calendário` e, no controle, sai com código `7` antes de `pronto`. O Ruff passou em todo o app com `app/ruff.toml`. Smokes com Chromium real [nao verificado]. [Dublê CDP](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/chromium_cdp_de_teste.py:42) · [Configuração Ruff](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/ruff.toml:4)

Sem a evidência exigida no passo 1, a cura ficou pendente. O mutante previsto recoloca a dependência de `urlRecarga` no tratamento da promessa Fetch e na guarda antes de `kill()`. A execução do mutante segue [nao verificado]. A escrita em `.git` é vedada nesta sessão. [Tratamento Fetch](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:58) · [Encerramento](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:131)

C1-SMOKE: commit=nao-criado hipotese=[nao verificado] red_cai_hoje=[nao verificado] mutante_morre=[nao verificado] [nao verificado]

## 03/12 22:51 · sessao a66d6ce28dc5 · SMOKE-CHROMIUM-ENCERRA-0 · censo · origem=Code

SMOKE-CHROMIUM-ENCERRA-0 — censo do construtor c1. Primeiro reproduzir a corrida no encerramento com um RED determinístico, depois corrigir a origem se o RED cair. app/docs/BACKLOG.md:842, app/docs/RELATO.md:432, app/core/tests/smoke_feriado_chromium.js:58, app/core/tests/smoke_feriado_chromium.js:128.

## CENSO

leitores:
- Feriado vira trabalho chama o driver Node sem `urlRecarga`, exige `returncode == 0` e lê o JSON para conferir `motivo`, `pronto` e as medidas. app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566, app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574, app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:579.
- Efeito da ausência é o outro chamador encontrado na busca por Chromium, CDP e `Fetch.fulfillRequest` nos testes JS e Python. Reusa o driver, passa `urlRecarga` e confere `returncode`, JSON e `motivo`. app/core/tests/test_smoke_clique_ausencia_efeito.py:18, app/core/tests/test_smoke_clique_ausencia_efeito.py:161.
- Os smokes que usam `abre()` e o smoke de formulário do feriado chamam Chromium diretamente com `--dump-dom` e extraem o veredito do DOM. app/core/tests/test_smoke_chromium.py:114, app/core/tests/test_smoke_chromium.py:123, app/core/tests/test_smoke_clique_feriado_form.py:75, app/core/tests/test_smoke_clique_feriado_form.py:82.

escritores:
- `encerrando` começa falso. `falha()` rejeita os comandos pendentes, limpa o mapa e emite `fim` com o motivo enquanto a guarda estiver aberta. As fontes incluem o evento `exit` do Chromium e o erro no pipe. app/core/tests/smoke_feriado_chromium.js:32, app/core/tests/smoke_feriado_chromium.js:34, app/core/tests/smoke_feriado_chromium.js:40.
- `urlRecarga` vem dos argumentos. O GET de documento correspondente marca `recargaSolicitada`. A sonda atualiza `ultima` e emite `fim` ao receber `pronto`, respeitando a recarga quando solicitada. app/core/tests/smoke_feriado_chromium.js:10, app/core/tests/smoke_feriado_chromium.js:54, app/core/tests/smoke_feriado_chromium.js:84.
- `Fetch.requestPaused` chama `responde()` e só instala `.catch` quando há `urlRecarga`. `Fetch.failRequest` e `Fetch.fulfillRequest` entram no mapa de comandos pendentes. app/core/tests/smoke_feriado_chromium.js:58, app/core/tests/smoke_feriado_chromium.js:70, app/core/tests/smoke_feriado_chromium.js:81, app/core/tests/smoke_feriado_chromium.js:92.
- O driver escreve o veredito JSON no `stdout`. No `finally`, define `encerrando = Boolean(urlRecarga)` e chama `navegador.kill()`. app/core/tests/smoke_feriado_chromium.js:128, app/core/tests/smoke_feriado_chromium.js:132, app/core/tests/smoke_feriado_chromium.js:133.

decisoes:
- Rodar primeiro o RED determinístico com Chromium de teste pelos pipes CDP, um `Fetch.fulfillRequest` pendente e um controle de saída prematura. Se o RED passar no código atual, registrar a hipótese refutada pelo teste e encerrar c1 sem aplicar a cura. app/docs/RELATO.md:432, app/core/tests/smoke_feriado_chromium.js:21, app/core/tests/smoke_feriado_chromium.js:41, app/core/tests/smoke_feriado_chromium.js:92.
- Se o RED cair, corrigir a origem no `.js`. Tornar a guarda de encerramento independente de `urlRecarga`, tratar cada promessa de `Fetch` desde a criação e absorver apenas a rejeição causada pelo fechamento iniciado pelo driver depois de escrever o veredito. Erro CDP durante a medição e saída prematura continuam reprovando. Sem retry, skip ou aumento de timeout. app/core/tests/smoke_feriado_chromium.js:34, app/core/tests/smoke_feriado_chromium.js:58, app/core/tests/smoke_feriado_chromium.js:128, app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574, app/docs/RELATO.md:432.
- Restringir as alterações a `app/core/tests/`. Alterar outro smoke nesta volta somente se o mesmo defeito for demonstrado nele. app/core/tests/smoke_feriado_chromium.js:58, app/core/tests/test_smoke_clique_ausencia_efeito.py:162, app/core/tests/test_smoke_chromium.py:114, app/core/tests/test_smoke_clique_feriado_form.py:75.

perguntas de lei: nenhuma

## Hipótese e RED proposto

Na ficha real, o teste fornece respostas HTMX e chama o driver sem `urlRecarga`. Se um `Fetch.fulfillRequest` ou `Fetch.failRequest` estiver pendente quando o driver matar o Chromium, o callback de `exit` rejeita a promessa sem `.catch`. O Node pode então sair com `1` mesmo depois de escrever o veredito. A ocorrência desse encadeamento no c4b é [nao verificado]. app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566, app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:730, app/core/tests/smoke_feriado_chromium.js:34, app/core/tests/smoke_feriado_chromium.js:58, app/core/tests/smoke_feriado_chromium.js:128.

**RED.** Fazer o Chromium de teste responder pelo pipe CDP, deixar um `Fetch.fulfillRequest` pendente, entregar `pronto` sem `urlRecarga` e sair ao receber o `kill` do driver. Exigir retorno `0` e exatamente um JSON igual ao veredito enviado, inclusive `Gatilho ausente no calendário` no caso mutante. app/core/tests/smoke_feriado_chromium.js:21, app/core/tests/smoke_feriado_chromium.js:54, app/core/tests/smoke_feriado_chromium.js:92, app/core/tests/smoke_feriado_chromium.js:128, app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606.

**Controle.** Com o mesmo `Fetch` pendente, fazer o filho sair após responder a `Page.navigate` e antes de entregar `pronto`. Exigir veredito de falha de infraestrutura com `Chromium encerrou (...)`. A reprodução da corrida e seu vínculo com a falha observada no c4b são [nao verificado]. app/core/tests/smoke_feriado_chromium.js:34, app/core/tests/smoke_feriado_chromium.js:113, app/core/tests/smoke_feriado_chromium.js:123.

## Conferência

As linhas foram conferidas na cópia disponível. A identidade Git do hash informado é [nao verificado].

Cinco referências de entrada divergiram ou ficaram sem conferência. `BACKLOG.md:842` [nao verificado] corresponde a `app/docs/BACKLOG.md:842`. A checagem de retorno atribuída à linha 566 está na 574. A mensagem de saída que o backlog aponta na linha 39 está na 41. Os dois trechos de `falha_c4b.txt`, iniciados em 8024 e 8033, são [nao verificado]. app/docs/BACKLOG.md:842, app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566, app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574, app/core/tests/smoke_feriado_chromium.js:39, app/core/tests/smoke_feriado_chromium.js:41.

O formato `perguntas de lei: nenhuma` passou no leitor em memória. A variante com `- nenhuma` foi recusada porque o leitor conta o item como pergunta. Para a descoberta automática de c1, `logs/SMOKE-CHROMIUM-ENCERRA-0/brief-c1.md` é um caminho aceito pelo glob. bin/disjuntor.py:2397, bin/disjuntor.py:2457, bin/disjuntor.py:2494, bin/disjuntor.py:2522.

## 03/12 22:47 · sessao 30e0133713c2 · SMOKE-CHROMIUM-ENCERRA-0 · leitura · origem=Code

### 1. De onde vem o `1`?

O `1` é o retorno do **Node**, que o Python lança na linha 566. O código ou sinal do Chromium é recebido separadamente pelo callback da linha 41. O traceback para na checagem do retorno, que anexa apenas o `stderr`, antes de o Python examinar o `stdout`. O evento exato que fez o Node sair com `1` no c4b é [nao verificado]. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566–577`, `app/core/tests/smoke_feriado_chromium.js:40–42`, `falha_c4b.txt:8024–8054`)

- **D-Bus.** A linha 24 encaminha o `stderr` do navegador sem interpretar seu conteúdo. Para o driver, essas mensagens são saída de diagnóstico. Se o D-Bus contribuiu para a falha é [nao verificado]. (`app/core/tests/smoke_feriado_chromium.js:18–24`, `falha_c4b.txt:8033–8054`)
- **“Chromium encerrou”, timeout e gatilho.** A linha 41 cria o erro `Chromium encerrou (...)`. O caminho tratado o leva ao JSON, assim como o timeout de 30 s leva ao JSON `Chromium sem medição concluída`. O mutante remove o `summary` e devolve `Gatilho ausente no calendário` como resultado da sonda. Nenhum desses caminhos chama `exit(1)`. (`app/core/tests/smoke_feriado_chromium.js:34–42`, `:113–134`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:305–311`, `:502–506`, `:764–769`)

### 2. O que pode ser intermitente?

Há uma **corrida no fechamento do driver**. O subteste do c4b usa a ficha real, fornece respostas HTMX e ativa a interceptação `Fetch`, sem passar `urlRecarga`. Nesse modo, a promessa de `responde()` fica sem `.catch` na linha 59. Se um `Fetch.fulfillRequest` ou `Fetch.failRequest` ainda estiver pendente quando o próprio driver matar o navegador, o evento `exit` rejeita a promessa e o Node pode sair com `1`, mesmo depois de escrever a medição. Se o CDP responder antes do fechamento, essa rejeição não ocorre. Que essa corrida tenha ocorrido no c4b é [nao verificado]. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–573`, `:730–743`, `app/core/tests/smoke_feriado_chromium.js:34–65`, `:70–97`, `:108–113`, `:128–134`)

A espera pelo `htmx:afterSettle` na ficha tem o teto de 30 s do driver. Esse teto começa após os comandos iniciais de CDP e não limita o `await Page.navigate` em si. O subprocesso tem um teto externo de 120 s. O CDP usa pipes e o perfil fica em diretório temporário por chamada, sem porta de depuração compartilhada. `--headless=new`, `--no-sandbox`, `--disable-gpu` e `--disable-dev-shm-usage` já estão presentes. Pressão de CPU, memória ou outros recursos, e a contribuição das flags para as quedas, são [nao verificado]. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:136–139`, `:281–285`, `:561–573`, `app/core/tests/smoke_feriado_chromium.js:18–23`, `:100–125`, `falha_c4b.txt:8033–8054`)

### 3. Os outros smokes têm a guarda?

A busca na cópia encontrou um `smoke_*chromium*.js`, com dois lançadores. O **feriado** chama o driver sem `urlRecarga`. O smoke de **efeito da ausência** passa essa URL e já ativa tanto o `.catch` do `Fetch` quanto `encerrando` antes do `kill`. Os smokes que usam `abre()` e o de formulário do feriado chamam Chromium diretamente com `--dump-dom` e leem o veredito do DOM. Eles não passam pelo fechamento dos pipes CDP do Node. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:34`, `:566–573`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:18`, `:161–168`, `app/core/tests/smoke_feriado_chromium.js:58–65`, `:128–134`, `app/core/tests/test_smoke_chromium.py:114–125`, `app/core/tests/test_smoke_clique_feriado_form.py:69–83`)

### 4. Cura candidata e RED

**Cura:** tornar a guarda de encerramento independente de `urlRecarga`. Tratar a promessa de cada resposta `Fetch` desde sua criação e absorver somente a rejeição causada pelo fechamento que o próprio driver iniciou após o veredito. Erro CDP durante a medição e saída prematura continuam reprovando. Sem retry e sem skip. (`app/core/tests/smoke_feriado_chromium.js:34–42`, `:58–65`, `:128–134`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574–586`)

**RED determinístico, proposto:** um Chromium de teste fala CDP pelos pipes, deixa um `Fetch.fulfillRequest` pendente, entrega `pronto` sem `urlRecarga` e sai ao receber o `kill` do driver. Exigir retorno `0` e exatamente o JSON do veredito, inclusive o motivo esperado no mutante de gatilho ausente. O controle encerra o filho antes de `pronto`, com o mesmo `Fetch` pendente, e exige falha de infraestrutura identificada como `Chromium encerrou (...)`. Esse RED provaria a correção da corrida do driver. O vínculo com as quedas reais permanece [nao verificado]. (`app/core/tests/smoke_feriado_chromium.js:34–65`, `:92–97`, `:128–134`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606–607`, `:764–769`)

LEITURA-SMOKE: causa=O Node saiu com 1 e o evento que provocou a saída é [nao verificado] cura=app/core/tests/smoke_feriado_chromium.js:58

## 03/12 22:32 · sessao cc6230423be5 · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

O juiz voltou a aceitar URLs HTTP ou HTTPS do host da requisição e exige HTTPS em requisições seguras. As recusas da c5 continuam no mesmo predicado, usado tanto para o candidato quanto para o padrão. [app/core/respostas.py:39] [app/core/respostas.py:68]

Acrescentei três testes e movi `HTTP://testserver/rota/` da lista de recusas para o teste de aceitação. As asserções existentes foram preservadas. [app/core/tests/test_destino_volta.py:16] [app/core/tests/test_destino_volta.py:47] [nao verificado]

Na execução isolada com dublês, o teste de aceitação falhou contra a base c5 e os cinco testes diretos passaram com a cura. Fixar `require_https=False` derrubou o teste de HTTP em requisição segura. Trocar `{request.get_host()}` pelo host extraído do candidato deixou `https://externo.invalid/x` passar e derrubou o teste da variante maiúscula. [app/core/respostas.py:55] [app/core/tests/test_destino_volta.py:47] [nao verificado]

Ruff 0.17.4 passou com o `ruff.toml` da raiz. Os três módulos Django solicitados pararam na importação de `django.core`. O `0/2` conta os casos antigos verificados pela suíte. [app/ruff.toml:3] [app/manage.py:11] [app/core/tests/test_volta_ao_contexto.py:52] [app/core/tests/test_volta_comunicados.py:19] [nao verificado]

O commit ficou pendente pela restrição de escrita em `.git`. [nao verificado] [nao verificado]

```text
OBRA: TELA-VOLTA-AO-CONTEXTO

Restaura a volta para URLs absolutas do próprio host.

LEI-AKITA (origem=app/core/respostas.py::_destino_permitido, juizes novos=0, padrao=juiz unico)
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

C5B-TELA: commit=nao-criado antigos_verdes=0/2 red_novos=3 mutante_morre=sim [nao verificado]

## 03/12 22:17 · sessao 49a6893b3eb1 · FIO-DUP · construtor · origem=Code

Entreguei a c13 no [r.md](/home/ronald/wt-codex-fio-dup-143112/app/r.md:1), com os arquivos tocados, os cinco renomes e a mensagem de commit com a linha LEI-AKITA conferida. [nao verificado]

Escolhi a **opção (a)**. O contador, o cartório e o manifesto dos sítios voltaram byte a byte a `c4b20682b`. O caso do contador já passava na base, conforme o laudo c12. [Decisão e arquivos](/home/ronald/wt-codex-fio-dup-143112/app/r.md:5)

Na checagem em memória, trocar a atribuição de `pend` por `pend = irmas_respondidas_sem_consumo(alvo)` reproduziu a falha da base: o materializador registrou `destino_retido_irma_orfa` no pai. Trocar por `pend = []` suprimiu a retenção da irmã pendente no destino comum. [RED e mutantes](/home/ronald/wt-codex-fio-dup-143112/app/r.md:22)

Os 16 testes E4B sem banco passaram. Suíte Django e certificação da volta [nao verificado]. A documentação fora do escopo ainda descreve o filtro retirado. [Testes](/home/ronald/wt-codex-fio-dup-143112/app/r.md:27) · [JUIZES.md](/home/ronald/wt-codex-fio-dup-143112/app/docs/JUIZES.md:113) [nao verificado]

## 03/12 22:09 · sessao b8a93293aac1 · PISTA2-JA-0312-2205 · censo · origem=Code

**03/12/2026 (UTC−3) · N [nao verificado].** O `RELATO` menciona **5 rodadas com `ROTA VM`**. Em todas as cinco, a disponibilidade da pista 2 no minuto da decisão ficou **não sei**. O **total diário de linhas `ROTA VM`** também ficou [nao verificado]. [app/docs/RELATO.md:507](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:507) · [app/docs/RELATO.md:143](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:143) · [app/docs/RELATO.md:163](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:163) · [app/docs/RELATO.md:354](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:354)

| Hora do `ROTA VM` | Obra / etapa | Motivo registrado no `RELATO` | Pista 2 livre naquele minuto? |
|---|---|---|---|
| [nao verificado]. `r.rc` da etapa às 13:41. | `INTERVALO-PRE-ASSINALADO-CONTRATO/red_c1/r.rc` · `MUT_SEM_DUAS_BATIDAS` | `pista fora + trava cheia 3600 s` | **Não sei** [nao verificado]. O registro informa o `rc=75` da tentativa e a espera pela trava. [app/docs/RELATO.md:507](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:507) |
| [nao verificado]. Lançamento anotado às 16:46. | `E4C-F5-82-FALTA/inteira22` | [nao verificado]. A anotação diz `ROTA VM` sem o motivo. | **Não sei** [nao verificado]. O pedido direto à pista 2 tem ID das 16:49:00. [app/docs/RELATO.md:143](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:143) · [app/docs/RELATO.md:145](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:145) |
| [nao verificado]. `r.rc` às 17:14. | `RESOLVER-PASSA-NA-FRENTE/inteira_c8/r.rc` | `fila da pista 5160 s` | **Não sei** [nao verificado]. Às 16:51, a rodada já estava na VM e a pista 2 tinha as duas vagas cheias. [app/docs/RELATO.md:145](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:145) · [app/docs/RELATO.md:163](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:163) |
| [nao verificado]. Lançamento anotado às 20:44. | `TELA-VOLTA-AO-CONTEXTO/red_c4/r.rc` | `fila da pista 1843 s > 1800 s` | **Não sei** [nao verificado]. A estimativa da rota na cópia consulta `pista3 estado`. [app/docs/RELATO.md:354](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:354) · [app/docs/RELATO.md:393](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:393) · [bin/suite.sh:484](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/bin/suite.sh:484) |
| [nao verificado]. Lançamento anotado às 20:44. | `TELA-VOLTA-AO-CONTEXTO/inteira_c4/r.rc` | `fila da pista 1843 s > 1800 s` | **Não sei** [nao verificado]. A colheita das 21:22 confirma a mesma rodada na VM. [app/docs/RELATO.md:354](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:354) · [app/docs/RELATO.md:392](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:392) · [bin/suite.sh:484](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/bin/suite.sh:484) |

**Lacunas da contagem**

- A busca local ficou sem `logs/`, `*.pede`, `*.espera` e histórico de `estado` de `bin/pista3/pista`. O `.gitignore` lista `logs/`, e o certificador descreve `inicio=` e `fim=` no recibo de `espera`. Os horários de emissão, os motivos literais do stdout e as janelas completas de ocupação ficaram [nao verificado]. [.gitignore:53](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/.gitignore:53) · [bin/pista_certifica.sh:15](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/bin/pista_certifica.sh:15)
- O `RELATO` registra **0/2** na pista 2 na anotação das **15:02** e **2/2** na anotação das **16:51**, após os pedidos `1203164900_8d0a5ede` e `1203164900_c22c45b2`. A coincidência desses estados com algum minuto de emissão da tabela ficou [nao verificado]. [app/docs/RELATO.md:437](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:437) · [app/docs/RELATO.md:145](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:145)
- Há outras menções a rodadas na VM ou na fila da trava, como `INSTRUMENTO-SO-COM-EFEITO/inteira_pouso2`, `ROTA-PISTA-PRIMEIRO/inteira_pouso_c8` e `ESCALA-NAO-DESCREVE/red_c4`. A emissão de `ROTA VM` para essas rodadas ficou [nao verificado]. [app/docs/RELATO.md:145](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:145) · [app/docs/RELATO.md:377](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:377) · [app/docs/RELATO.md:408](/home/ronald/codex_ws/b4379057e2075efe56046308eaa9b396adfef38a/app/docs/RELATO.md:408)

## 03/12 22:07 · sessao 77bafdd5b329 · ORDEM-PONTEIRO-0312-2200 · censo · origem=Code

# r.md · ORDEM-PONTEIRO-0312-2200

Conteúdo entregue abaixo, em respeito à regra de somente leitura.

## 1. Censo de leitores

Para `superado`, considerei a mesma forma de retorno do juiz, com o ID apontado ainda em `alvo`. O juiz atual devolve `sem-marcador`, `ausente`, `parado` ou `ok`. `bin/hook_stop_fila1.py:246`, `bin/hook_stop_fila1.py:265`, `bin/hook_stop_fila1.py:281`

| Sítio | Vereditos atuais | Se vier `superado` |
|---|---|---|
| `bin/hook_stop_fila1.py:243` — `_item_da_ordem_viva` | Repassa os três primeiros campos para os quatro vereditos. | Repassa o novo valor. |
| `bin/hook_stop_fila1.py:328` — `_andaveis_fora_do_em_curso` | Ignora o veredito. Com `sem-marcador`, lista todos os andáveis. Com `ausente` ou `parado`, o alvo já está fora dessa lista. Com `ok`, exclui o alvo. | Exclui o alvo pelo ID. |
| `bin/hook_stop_fila1.py:339` — `_recado_parei_com_andavel` | Ignora o veredito. Formata o alvo (`None` para `sem-marcador`) e a contagem dos demais andáveis. O Stop chega aqui pelo caminho de `ok`. `bin/hook_stop_fila1.py:1828` | Se chamado diretamente, formata o alvo e a contagem. Pelo Stop, o ramo é pulado. |
| `bin/hook_stop_fila1.py:375` — `_proximo_da_fila` | Compara com `ok` e devolve `ID -- descrição`. Os outros três dão `None`. | Ramo genérico `!= 'ok'`, devolve `None`. |
| `bin/hook_stop_fila1.py:1731` — `_parei_do_em_curso` | Compara com `ok` e confere se o `PAREI` nomeia o ID inteiro. Os outros três dão `False`. | Ramo genérico `!= 'ok'`, dá `False`. |
| `bin/hook_stop_fila1.py:1839` — `main` → `_recado_do_marcador` | Com `ok`, usa o item em curso ou o recado de `PAREI`. Sem item e com fila aberta, enumera os três defeitos e gera o aviso correspondente. Com fila vazia, libera antes da consulta. `bin/hook_stop_fila1.py:346`, `bin/hook_stop_fila1.py:364`, `bin/hook_stop_fila1.py:1828`, `bin/hook_stop_fila1.py:1880` | Com fila aberta, libera com o aviso genérico `marcador … em estado nao previsto: <alvo>`. |
| `bin/hook_stop_fila1.py:1865` — `main`, borda | Usa o alvo ou `-` e a coluna de estado ou vazio. A posição do veredito fica sem leitura. `bin/hook_stop_fila1.py:1885` | Mesmo tratamento dos campos, sem comparação do veredito. |
| `bin/handoff_sessao.sh:71` — topo declarado | Compara com `ok` e publica o ID. Nos outros três, publica `nenhum -- MARCADOR <veredito> (aponta <alvo ou ->)`. `bin/handoff_sessao.sh:75` | Ramo genérico, exibe `MARCADOR superado` e o alvo. |
| `bin/interrompidas_estado.py:93` — `ler` | Usa o alvo de `ok`, `ausente` ou `parado` para reconhecer topo ou fusão. Com `sem-marcador`, essas comparações ficam sem alvo. Repassa os quatro valores em `veredito_topo`, no JSON e em `--linhas`, com saída `0`. `bin/interrompidas_estado.py:121`, `bin/interrompidas_estado.py:138`, `bin/interrompidas_estado.py:161` | Usa o alvo normalmente e publica `superado`. |
| `bin/rc_sem_colher.py:392` e `bin/rc_sem_colher.py:395` — `frescor_raias`, árvore e HEAD | Árvore sem alvo dá “não tem o marcador”. Alvos diferentes dão “difere do HEAD”. Com alvos iguais, exige `ok` dos dois lados. `ausente` e `parado` viram `RAIAS VELHAS`. Dois `ok` seguem para validar o carimbo. `bin/rc_sem_colher.py:400`, `bin/rc_sem_colher.py:420` | Ramo genérico `!= 'ok'`. Com alvos iguais, dá `RAIAS VELHAS` com `superado` e a origem. A CLI omite `OBRA OCIOSA`, imprime as outras listas e sai com `1`. `bin/rc_sem_colher.py:451`, `bin/rc_sem_colher.py:465` |

| Leituras indiretas | Efeito |
|---|---|
| `bin/handoff_sessao.sh:80`, `bin/handoff_sessao.sh:140`, `bin/handoff_sessao.sh:311`, `bin/handoff_sessao.sh:333` | Os quatro casos fora de `ok`, incluindo `superado`, entram nos caminhos de ausência de item ou de `PAREI` falso. Pode aparecer `LISTA TRAVADA` se houver travas. |
| `bin/hook_stop_fila1.py:1472`, `bin/hook_stop_fila1.py:1663` | O `siga` de CLEAR expirado usa o texto genérico `ORDEM VIVA do BACKLOG` quando falta item. A devolução via `PAREI` dá `False` quando o veredito difere de `ok`. |
| `bin/backlog_estado.py:56`, `bin/backlog_estado.py:62`, `bin/backlog_estado.py:68` | Compara o ID extraído antes e depois. Qualquer retorno fora de `ok`, incluindo `superado`, vira ID vazio nessa comparação. |
| `bin/gerar_estado.py:236`, `bin/gerar_estado.py:243` | Publica o alvo quando há interrompidas. Lê `topo` e ignora `veredito_topo`. |
| `bin/disjuntor.py:2768`, `bin/disjuntor.py:2772` | A espera usa o RC de `rc_sem_colher`. O RC `1` de `RAIAS VELHAS` termina a espera com erro. |

Os leitores de teste que comparam com `ok` ou enumeram valores estão na seção 4. `bin/tests/test_hook_nao_cobra_congelado.sh:120`, `bin/tests/test_hook_estado_e_a_coluna.sh:51`, `bin/tests/test_hook_stop_borda.sh:150`, `bin/tests/test_hook_parei_trava_o_item_em_curso.sh:41`, `bin/tests/test_hook_parei_com_andavel.sh:43`

## 2. Censo das ordens

Importei `bin/hook_stop_fila1.py` e usei `_linha_de_item_re()` e `_item_parado()` com o `split('|')` do juiz. São **31 linhas, todas `False`**. A coluna “Células” conta as células da tabela, excluindo os dois campos vazios das bordas. As citações são literais, com o ID inteiro. `app/docs/BACKLOG.md:714`, `app/docs/BACKLOG.md:2795`, `bin/hook_stop_fila1.py:178`, `bin/hook_stop_fila1.py:274`

| Fonte | ID | Parado | Células | Outros IDs e contexto |
|---|---|---|---:|---|
| `app/docs/BACKLOG.md:1946` | `ORDEM-VIVA-2811-1200` | `False` | 5 | `SUBSTITUI INTEIRO a` / `marcador movido de` `ORDEM-VIVA-1511-NOITE` · `SUBSTITUIDA INTEIRA pela` `ORDEM-VIVA-2811-1310` |
| `app/docs/BACKLOG.md:1947` | `ORDEM-VIVA-2811-1310` | `False` | 5 | `SUBSTITUI INTEIRO a` / `marcador movido de` `ORDEM-VIVA-2811-1200` · `SUBSTITUIDA INTEIRA pela` `ORDEM-VIVA-2811-1320` |
| `app/docs/BACKLOG.md:1948` | `ORDEM-VIVA-2811-1320` | `False` | 5 | `SUBSTITUI INTEIRO a` / `marcador movido de` `ORDEM-VIVA-2811-1310` · `SUBSTITUIDA por` `ORDEM-VIVA-2811-1350` |
| `app/docs/BACKLOG.md:1949` | `ORDEM-VIVA-2811-1350` | `False` | 5 | `SUBSTITUI INTEIRO a` / `marcador movido de` `ORDEM-VIVA-2811-1320` · `SUBSTITUIDA por` `ORDEM-VIVA-2811-1355` |
| `app/docs/BACKLOG.md:1950` | `ORDEM-VIVA-2811-1355` | `False` | 5 | `SUBSTITUIDA por` `ORDEM-VIVA-2811-1400` |
| `app/docs/BACKLOG.md:1951` | `ORDEM-VIVA-2811-1400` | `False` | 5 | `SUBSTITUIDA por` `ORDEM-VIVA-2811-1405` |
| `app/docs/BACKLOG.md:1952` | `ORDEM-VIVA-2811-1405` | `False` | 5 | `SUBSTITUIDA por` `ORDEM-VIVA-2811-1450` |
| `app/docs/BACKLOG.md:1953` | `ORDEM-VIVA-2811-1735` | `False` | 4 | `SUPERADA por` `ORDEM-VIVA-2811-1825` |
| `app/docs/BACKLOG.md:1954` | `ORDEM-VIVA-2811-1825` | `False` | 4 | `SUPERADA por` `ORDEM-VIVA-2811-2120` |
| `app/docs/BACKLOG.md:1955` | `ORDEM-VIVA-2811-2120` | `False` | 4 | `SUPERADA por` `ORDEM-VIVA-2911-0850` |
| `app/docs/BACKLOG.md:1956` | `ORDEM-VIVA-2911-1700` | `False` | 4 | `sobe pela META da` `ORDEM-VIVA-2811-1200` · `SUPERADA por` `ORDEM-VIVA-2911-1910` |
| `app/docs/BACKLOG.md:1957` | `ORDEM-VIVA-2911-1910` | `False` | 4 | `= a` `ORDEM-VIVA-2911-1700` `INTEIRA` · `SUPERADA por` `ORDEM-VIVA-2911-1935` |
| `app/docs/BACKLOG.md:1958` | `ORDEM-VIVA-2911-1935` | `False` | 4 | `= a` `ORDEM-VIVA-2911-1910` `INTEIRA` · `SUPERADA por` `ORDEM-VIVA-2911-1940` |
| `app/docs/BACKLOG.md:1959` | `ORDEM-VIVA-2911-1940` | `False` | 4 | `= a` `ORDEM-VIVA-2911-1910` `INTEIRA` · `SUPERADA por` `ORDEM-VIVA-2911-2112` |
| `app/docs/BACKLOG.md:1960` | `ORDEM-VIVA-2911-2112` | `False` | 4 | `= a` `ORDEM-VIVA-2911-1910` `INTEIRA` · `SUPERADA por` `ORDEM-VIVA-2911-2115` |
| `app/docs/BACKLOG.md:1961` | `ORDEM-VIVA-2911-2115` | `False` | 4 | `SUPERADA por` `ORDEM-VIVA-3011-0100` |
| `app/docs/BACKLOG.md:1962` | `ORDEM-VIVA-0303-1150` | `False` | 4 | `reescrita inteira = a` `ORDEM-VIVA-0303-0950` `INTEIRA` · `marcador movido da` `ORDEM-VIVA-0303-0950` |
| `app/docs/BACKLOG.md:1963` | `ORDEM-VIVA-0303-0950` | `False` | 4 | — |
| `app/docs/BACKLOG.md:1965` | `ORDEM-VIVA-0303-0840` | `False` | 4 | — |
| `app/docs/BACKLOG.md:1966` | `ORDEM-VIVA-0212-2340` | `False` | 4 | `substitui` `ORDEM-VIVA-3011-0125` · `SUPERADA 03/12 08:4x por` `ORDEM-VIVA-0303-0840` |
| `app/docs/BACKLOG.md:1967` | `ORDEM-VIVA-E-SO-O-TOPO-0303-0210` | `False` | 4 | `substitui antes de executar o` `ORDEM-VIVA-0303-0210` |
| `app/docs/BACKLOG.md:1978` | `ORDEM-VIVA-3011-0125` | `False` | 4 | `SUPERADA 02/12 23:36 por` `ORDEM-VIVA-0212-2340` |
| `app/docs/BACKLOG.md:1979` | `ORDEM-VIVA-3011-0100` | `False` | 4 | `meta` `ORDEM-VIVA-2811-1200` · `SUPERADA por` `ORDEM-VIVA-3011-0125` |
| `app/docs/BACKLOG.md:1980` | `ORDEM-VIVA-2911-1030` | `False` | 4 | `sobe pela META da` `ORDEM-VIVA-2811-1200` · `SUBSTITUIDA por` `ORDEM-VIVA-2911-1700` |
| `app/docs/BACKLOG.md:1981` | `ORDEM-VIVA-2911-0950` | `False` | 4 | `texto na linha` `ORDEM-VIVA-2911-0905` · `SUPERADA por` `ORDEM-VIVA-2911-1030` |
| `app/docs/BACKLOG.md:1982` | `ORDEM-VIVA-2911-0905` | `False` | 4 | `SUPERADA por` `ORDEM-VIVA-2911-0950` |
| `app/docs/BACKLOG.md:1983` | `ORDEM-VIVA-2911-0850` | `False` | 4 | `SUPERADA por` `ORDEM-VIVA-2911-0905` |
| `app/docs/BACKLOG.md:1994` | `ORDEM-VIVA-2811-1450` | `False` | 4 | `SUPERADA por` `ORDEM-VIVA-2811-1735` |
| `app/docs/BACKLOG.md:1996` | `ORDEM-VIVA-1511-NOITE` | `False` | 5 | `SUBSTITUIDA 28/11 12:0x por` `ORDEM-VIVA-2811-1200` · `ORDEM-VIVA-1511` em dois caminhos de `logs/` |
| `app/docs/BACKLOG.md:2005` | `ORDEM-VIVA-0811` | `False` | 5 | — |
| `app/docs/BACKLOG.md:2785` | `ORDEM-VIVA-1811-MANHA` | `False` | 4 | `substitui` `ORDEM-VIVA-1511-NOITE` |

## 3. Critérios

Em **(a)**, o juiz real devolveu `ok` para a 0950. Em **(b)**, recarimbei ponteiro e RAIAS em memória, acrescentei o item ao fim de `PRODUTO` para a sonda e anexei `SUPERADA por ORDEM-VIVA-0303-1150 (03/12 22:0x)` à última célula da 0950. O juiz real devolveu `ok` para a 1150. As contagens usaram `_casa_id_inteiro` para as citações. `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:1962`, `app/docs/BACKLOG.md:1963`, `bin/hook_stop_fila1.py:117`, `bin/hook_stop_fila1.py:265`

| Critério | (a) Hoje | (b) Após o ato | Evidência |
|---|---|---|---|
| **C1** · Outra ordem com `_item_parado == False` cita o ID inteiro do ponteiro. | **1**, a 1150. **0 falsos positivos**. | **1**, a 0950. **1 falso positivo**. | A anotação nova cita a 1150 e a 0950 continua `False`. `app/docs/BACKLOG.md:1962`, `app/docs/BACKLOG.md:1963`, `bin/hook_stop_fila1.py:178` |
| **C2** · Citação de sucessão na outra ordem, sem indicação de que o ponteiro foi substituído ou superado por ela na linha do próprio ponteiro. | **1**, a 1150. **0 falsos positivos**. | **0**. **0 falsos positivos**. | `reescrita inteira = a` e `marcador movido da` indicam sucessão em (a). Em (b), a 0950 só cita a 1150 como `SUPERADA por`. `app/docs/BACKLOG.md:1962`, `app/docs/BACKLOG.md:1963` |
| **C3** · Na coluna de estado de outra `ORDEM-VIVA`, procurar `marcador movido da` ou `marcador movido de`, seguido do ID inteiro do ponteiro. | **1**, a 1150. **0 falsos positivos**. | **0**. **0 falsos positivos**. | A 1150 declara a movimentação da 0950 no estado. A 0950 declara movimentação da `ORDEM-ACERTO-0303-0850`. O critério usa os IDs como texto. `app/docs/BACKLOG.md:1962`, `app/docs/BACKLOG.md:1963`, `bin/hook_stop_fila1.py:117` |

**Última célula.** Tanto `SUPERADA por` quanto `SUBSTITUIDA por` deram `False` na última célula da 0950. `SUPERADA` no início de `celulas[3]` deu `True`. `SUBSTITUIDA` deu `False` também nessa posição. O predicado lê o estado em `celulas[3]` e considera tachado na descrição ou no estado. `bin/hook_stop_fila1.py:65`, `bin/hook_stop_fila1.py:173`, `bin/hook_stop_fila1.py:185`, `app/docs/BACKLOG.md:1963`

**Sonda em memória.** Ao injetar `superado` pelo C3 e fornecer a mesma versão do BACKLOG como árvore e HEAD simulado, `defeito_raias` devolveu `RAIAS VELHAS … superado … na arvore` em (a) e vazio em (b). HEAD real, commit e produção [nao verificado]. `bin/rc_sem_colher.py:383`, `bin/rc_sem_colher.py:400`, `bin/rc_sem_colher.py:420`

## 4. Selos que fixam vereditos

| Selo | O que fixa e quando quebra |
|---|---|
| `bin/tests/test_hook_nao_cobra_congelado.sh:113`, `bin/tests/test_hook_nao_cobra_congelado.sh:120`, `bin/tests/test_hook_nao_cobra_congelado.sh:143`, `bin/tests/test_hook_nao_cobra_congelado.sh:160` | **Enumera** os três defeitos no BACKLOG da cópia e exige os **quatro valores exatos** nas fixtures. Um valor novo quebra se substituir o esperado numa fixture. Se surgir só no BACKLOG da cópia, cai até o `OK`. Confirmei esse caminho com `superado` no trecho Python do selo. |
| `bin/tests/test_hook_estado_e_a_coluna.sh:51`, `bin/tests/test_hook_estado_e_a_coluna.sh:59` | **Enumera** `ok` e `parado`; marca vermelho se um caso passar a dar `superado`. |
| `bin/tests/test_hook_stop_borda.sh:150`, `bin/tests/test_hook_stop_borda.sh:155`, `bin/tests/test_hook_stop_borda.sh:364` | **Enumera** `ok` e `parado` em 11 casos. Também compara a presença entre andáveis com o `ok` esperado. O caso do handoff só exige que o ID parado fique fora do topo publicado. |
| `bin/tests/test_hook_parei_trava_o_item_em_curso.sh:40`, `bin/tests/test_hook_parei_trava_o_item_em_curso.sh:80` · `bin/tests/test_hook_parei_com_andavel.sh:42` | **Comparam com `ok`** na guarda da fixture de O261. Qualquer outro valor faz a guarda falhar. |
| `bin/tests/test_raias_viva.sh:66`, `bin/tests/test_raias_viva.sh:72`, `bin/tests/test_raias_viva.sh:82` | Lê **indiretamente** via `defeito_raias`. Fixa `ausente` e `parado` em prefixos de mensagens e exige resultado vazio nos casos frescos. No BACKLOG da cópia, qualquer defeito retornado dá vermelho, inclusive `RAIAS VELHAS` por `superado`. |
| `bin/tests/test_rc_sem_colher.sh:689`, `bin/tests/test_rc_sem_colher.sh:708`, `bin/tests/test_rc_sem_colher.sh:983` | Lê **indiretamente** pela CLI. Fixa `ausente` e `parado` nas mensagens com RC `1`, testa árvore e HEAD e verifica que aceitar apenas `ok` faz diferença. Quebra se mudar o valor esperado nessas fixtures. |
| `bin/tests/test_hook_le_o_marcador.sh:58`, `bin/tests/test_hook_le_o_marcador.sh:66`, `bin/tests/test_hook_le_o_marcador.sh:90`, `bin/tests/_saida_do_stop.sh:9`, `bin/tests/test_interrompidas_estado.sh:44` | Exercitam leitores **sem fixar o vocabulário**. O primeiro confere mensagens e fila vazia. O segundo confere contadores e campos da lista de interrompidas. |

Os trechos Python de `test_hook_estado_e_a_coluna.sh` e `casos_superado` de `test_hook_stop_borda.sh` passaram em leitura. A execução integral dos selos [nao verificado]. `bin/tests/test_hook_estado_e_a_coluna.sh:31`, `bin/tests/test_hook_stop_borda.sh:127`

_10093 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
