# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 21:27** · publicado em **29/11/2026 21:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 21:27 · sessao 0981b477c930 · E4C-F8 · construtor · origem=Code

**E4C-F8 c2 aplicada na cópia.** A correção está no dublê LU3 e nos testes. As três asserções da pista foram preservadas e passaram sem banco. O diff tem dois arquivos, **0 `except` novos**, e passou em `git diff --check`. [e3_lu3_apoio.py](/home/ronald/wt-codex-e4c-f8-195512/app/chamados/tests/e3_lu3_apoio.py:28) · [test_e3_degrau_dono_e_porta.py](/home/ronald/wt-codex-e4c-f8-195512/app/chamados/tests/test_e3_degrau_dono_e_porta.py:763) [nao verificado]

### Causa dos três REDs

A c1 passou a importar `pergunta_respondida`, `projecao_temporal_da_pergunta`, `q_texto_da_resposta` e `DecisaoPergunta` para exigir C21 e C6 no mesmo `agora`. O dublê da c1 ainda expunha a interface anterior. Na reprodução local, o primeiro import falhou em `pergunta_respondida`, com zero chamadas ao C6. A captura existente marcou a oferta como desconhecida e publicou `None`. `colaboradores/services/calendario.py:498`, `:509`, `:514`, `:817` · `3f5e6bb2:app/chamados/tests/e3_lu3_apoio.py:94`

- **M8, turno fechado e aberto.** Nos dois subtestes, a tarefa recebeu `None` e publicou `('nao_sei', None, None)`. A asserção fotografa a **regra LU3**. Para o dia elegível da fixture, a oferta positiva deve chegar à tarefa como `('admin', 'porta_acao', 'resolver_dia')`, com o relógio da carga. `chamados/tests/test_e3_degrau_dono_e_porta.py:763` · `chamados/services/tarefa_do_dia.py:764`, `:786`, `:835`
- **`test_nao_perguntado_intencional_preserva_o_juiz_da_oferta`.** O mesmo import deixou a oferta em `None`. A asserção fotografa a **regra LU3**. `NAO_PERGUNTADO` dispensa a consulta à folha e publica `em_aberto_perguntado=False`. O juiz da oferta ainda deve responder `True` para esse dia. `colaboradores/services/calendario.py:180`, `:600`, `:817` · `chamados/tests/test_e3_degrau_dono_e_porta.py:809`

Completei o dublê com uma pergunta respondida, a interface de leitura composta, os corpos reais de C21 e da projeção temporal e a estampa vazia de fora de transação. A regra da F8 segue exigindo pergunta viva **com resposta até o mesmo instante** para bloquear a porta. Também acrescentei a confirmação de que o teste de falha do C6 chega ao C6. Com o dublê anterior, esse teste recebia `None` pelo erro de importação. `chamados/tests/e3_lu3_apoio.py:39`, `:97` · `chamados/tests/test_e3_degrau_dono_e_porta.py:792` · `logs/E4C-F8/brief.md:8` · `docs/LEIS.md:151`

### Quem escreve e quem lê

| Campos | Escrita e leitura |
|---|---|
| `pk`, `data_evento` | A fixture fornece ambos em memória. Na aplicação, `_nascer` insere a pergunta e `gravar_dia_do_fato` atribui o dia. `leitura` usa o `pk` e o calendário usa `data_evento` para agrupar o bloqueio. `chamados/tests/e3_lu3_apoio.py:39` · `chamados/models.py:3322`, `:4593` · `colaboradores/services/calendario.py:513` |
| `respondida_em`, `resposta_colab`, `agora` | A fixture escreve o par usando `agora + delta_resposta`. As portas de resposta escrevem a projeção, e `DecisaoPergunta.registrar` insere o ato. `composta` fornece instante vigente e texto corrente. O calendário passa `agora` a C21 e C6. `chamados/tests/e3_lu3_apoio.py:39` · `chamados/services/disputa_emissao.py:1532`, `:1762`, `:1798` · `chamados/models.py:4692`, `:4859` · `colaboradores/services/calendario.py:509` |
| `validada_em`, `materializada_em`, `via_resolucao` | O dublê fornece os valores iniciais. Na aplicação, validação e carimbo escrevem esses dados, e a projeção temporal os lê. `chamados/tests/duble_pergunta.py:35` · `chamados/services/validacao.py:171` · `chamados/models.py:3419`, `:3487` · `chamados/juizes.py:1487` |
| `resolver_dia_oferecido`, `em_aberto_perguntado`, `fio`, `rota`, `acao` | O calendário escreve os dois primeiros. A porta plural lê a oferta e a tarefa escreve a tripla. Os testes leem esses retornos em memória. `colaboradores/services/calendario.py:160`, `:766`, `:817` · `chamados/services/tarefa_do_dia.py:764`, `:859` · `chamados/tests/test_e3_degrau_dono_e_porta.py:768`, `:806`, `:814` |

### RED-CERTO e pista

- **Novo teste.** Com C6 vivo, a resposta no instante exato bloqueia a porta e a de um segundo depois mantém a oferta. O calendário anterior à F8 falhou no segundo caso. Dois mutantes em memória produziram o mesmo RED por asserção, com zero erros. Um deixa só C6 no bloqueio. O outro retira `_agora` da projeção de C21. `chamados/tests/test_e3_degrau_dono_e_porta.py:800` · `colaboradores/services/calendario.py:509`
- **Sem banco.** Passaram os 10 testes LU3 e os 20 do recorte R3/C6. O recorte ampliado executou 154 testes e teve 24 erros locais de importação, reproduzidos na c1. O executor legado derrubou 58 de 60 mutantes. Os outros dois tinham âncoras ausentes já na c1. `chamados/tests/test_e3_degrau_dono_e_porta.py:676` · `chamados/tests/test_e3_r3_c6_sem_banco.py:3` · `chamados/tests/e3_lu2_suite.py:10` · `chamados/tests/e3_degrau_mutantes.py:61`, `:86`, `:199`
- **Pista e certificação [nao verificado].** Ficam com o Code o recorte `chamados ponto colaboradores`, a matriz F8, os selos ORM de calendário e procedência e os controles FIO-DUP/C8 e SILÊNCIO. O custo SQL real, a suíte inteira e o efeito em produção seguem **[nao verificado]**. A certificação cabe ao Code e ao opus. `chamados/tests/test_e4c_f8_matriz.py:34` · `colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:21` · `ponto/tests/test_procedencia_batida.py:117` · `ponto/tests/test_fechar3_troca_escala_gate.py:360` · `chamados/tests/test_f5_v5_guarda_sob_trava.py:326` · `docs/LEIS.md:147`

## 29/11 21:26 · sessao 7d3b366839a1 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Corrigi os três testes no helper comum `_proteger_setembro`. O único arquivo alterado foi [ponto/tests/test_csf_turno_sem_marcos.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/ponto/tests/test_csf_turno_sem_marcos.py:378). O diff tem 0 `except` novos. [nao verificado]

**Causa.** A c18 passou a exigir `retratar_perguntas_absolvidas_por_celula(self.colab, hoje=timezone.localdate(self.agora), agora=self.agora)` no spy externo. `_consumir_lavra` substituía temporariamente esse spy por outro que chamava a função original. O consumidor entregava o par ao E2 e o spy externo registrava zero chamadas. A asserção agora fica no spy do próprio consumidor e exige uma única chamada com o colaborador e o par exatos. `3e3a1700:ponto/tests/test_csf_turno_sem_marcos.py:382,406,469` `chamados/reconciliador.py:1538` `ponto/tests/test_csf_turno_sem_marcos.py:462`

**Raio da guarda.** A cura 1 do laudo já está no cartório. O veto preserva os protestos e a lavra ordinária de novembro segue. As asserções continuam exigindo `julgada_em` no ato, impressão nova, retenção `espelho_cobranca_indevida`, zero carimbo durante a lavra protegida e seu consumo, e igualdade das fotos da pergunta, decisões, célula da 09, TXT e retrato. No R1/R3, o consumo separado *depois* do fecho e da segunda lavra ainda caracteriza o carimbo legado cujo veto está na fila B2b. `ponto/services/cartorio.py:1577,1588,2008` `ponto/tests/test_csf_turno_sem_marcos.py:382,402,436,446` `chamados/services/fio.py:1549`

| Campo observado | Quem escreve | Quem lê |
|---|---|---|
| `colab` | A fixture cria `self.colab`. O consumidor carrega o colaborador pelo ID do evento. `ponto/tests/test_csf_turno_sem_marcos.py:53` `chamados/reconciliador.py:1522,1529` | O E2 usa o colaborador na seleção e o spy confere o argumento. `chamados/reconciliador.py:681` `ponto/tests/test_csf_turno_sem_marcos.py:468` |
| `hoje`, `agora` | O consumidor lê o instante e deriva o dia civil. A fixture fixa o instante esperado em cada consumo. `chamados/reconciliador.py:1508` `ponto/tests/test_csf_turno_sem_marcos.py:64,424,449` | O E2 usa o par na seleção e no carimbo. A asserção confere ambos. `chamados/reconciliador.py:664,686,707` `ponto/tests/test_csf_turno_sem_marcos.py:468` |
| `EventoCelula.processado_em` | O consumidor grava `agora` após processar o lote. `chamados/reconciliador.py:1574,1582` | `eventos_pendentes` filtra pelo campo e o helper confere o instante de cada evento. `chamados/reconciliador.py:1412` `ponto/tests/test_csf_turno_sem_marcos.py:471` |

**Sem banco.** Passaram 28 testes de adesão do cartório e relógio OS6. Na extração em memória, a c18 reproduziu `Actual: not called`, a c19 passou e o consumidor da c16 falhou por omitir o par. Morreram os mutantes que retiram `hoje` e `agora`, suprimem a chamada ou a duplicam. No RED da guarda, forçar o veto a falso derrubou a asserção do contador e recolocar `continue` após o contador derrubou a asserção da lavra de novembro. `ponto/tests/test_adesao_cartorio_memoria.py:208,591,605` `chamados/tests/test_os6_relogio_memoria.py:18` `chamados/reconciliador.py:1538` `ponto/tests/test_csf_turno_sem_marcos.py:468`

**Pista 3 [nao verificado].** Módulo ORM `ponto.tests.test_csf_turno_sem_marcos`, incluindo os dois RED_4 e o R1/R3, e recorte `chamados ponto folha`. A certificação da suíte, dos motivos do RED e dos mutantes fica com o Code e o opus verificador. Gravado de produção da 09 e efeito nos seis do retrato **[nao verificado]**. `ponto/tests/test_csf_turno_sem_marcos.py:232,235,311`

## 29/11 21:23 · sessao 55aae71bd88e · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A F4g alterou um único arquivo. No bloco `if _cids` de `PerguntaDisputa.trava_na_ordem`, o Colaborador passou a usar `select_for_update(no_key=True)`. O diff contém só esse argumento, com **0 `except` novos**, conferidos por AST. [chamados/models.py:2938](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/models.py:2938) [nao verificado]

Os selos dispensaram ajuste. A catraca E1 v7 reconhece o atributo `select_for_update` por AST e usa o método real para provar que enxerga as quatro travas. As ocorrências da forma antiga nas linhas 419 e 440 são fixtures de escopo. `git diff --check` passou. [chamados/tests/test_e1_v7_catracas.py:116](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/tests/test_e1_v7_catracas.py:116) · [chamados/tests/test_e1_v7_catracas.py:392](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/tests/test_e1_v7_catracas.py:392) · [chamados/tests/test_e1_v7_catracas.py:417](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/tests/test_e1_v7_catracas.py:417) · [chamados/tests/test_e1_v7_catracas.py:438](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/tests/test_e1_v7_catracas.py:438) [nao verificado]

### Chamadores e `KEY SHARE`

O censo estático encontrou 71 chamadas diretas e 13 pelo atalho `trava_do_colaborador`. **Nenhum chamador examinado exige explicitamente barrar o `KEY SHARE` da FK.** A emissão e a regularização se serializam pela mesma porta, e a regularização relê a disputa depois da aquisição. `FOR NO KEY UPDATE` mantém a exclusão entre escritores da linha e permite `KEY SHARE`. O veredito também lê e pode gravar batidas sob a trava. A intercalação desse caminho com um `INSERT` do app está [nao verificado]. [chamados/models.py:2898](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/models.py:2898) · [chamados/services/disputa_emissao.py:539](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/services/disputa_emissao.py:539) · [chamados/services/regularizacao_ext.py:117](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/services/regularizacao_ext.py:117) · [colaboradores/services/feriado_do_posto.py:319](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/colaboradores/services/feriado_do_posto.py:319) · [ponto/services/veredito_celula.py:231](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/services/veredito_celula.py:231) · [ponto/services/veredito_celula.py:328](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/services/veredito_celula.py:328)

**Chamadas diretas**, caminhos a partir de `app/`

| Área | Arquivo e linhas |
| --- | --- |
| Modelos, reconciliador e view | `chamados/models.py:302,506,777,971,1655,2123,2139,2253,2259,2469,2898,3225` · `chamados/reconciliador.py:576,691,1267` · `chamados/views_cobrar.py:218` |
| Serviços de Chamados | `chamados/services/abertura.py:164` · `chamados/services/acoes_disputa.py:112,423` · `chamados/services/becos.py:53` · `chamados/services/declaracao_texto.py:301,303` · `chamados/services/disputa_emissao.py:539,1018,1024,1345,1500,1677,2001` · `chamados/services/fabrica_da_celula.py:365` |
| Serviços de Chamados, continuação | `chamados/services/fio.py:750,923,1044,1059,1165,1667,2446` · `chamados/services/limbo_folgas.py:275` · `chamados/services/materializacao.py:1253,2204` · `chamados/services/regularizacao_ext.py:117,122` · `chamados/services/relavra_via.py:230` · `chamados/services/validacao.py:287,368,465,552,584,1156` |
| Comandos de Chamados | `chamados/management/commands/backfill_decisoes_pergunta.py:247,261` · `chamados/management/commands/backfill_fio_morto_e4b.py:163,244,255` · `chamados/management/commands/estoque_l130_instante_sem_texto.py:78` · `chamados/management/commands/migrar_data_evento_dia_do_turno.py:389,403,488,500` · `chamados/management/commands/reatar_beco_folga_ao_limbo.py:112` · `chamados/management/commands/validar_classe_a.py:124` |
| Colaboradores, Pautas e Ponto | `colaboradores/models.py:436` · `colaboradores/services/colaborador.py:81` · `pautas/management/commands/pauta_pago_x_devido_exportada.py:193` · `ponto/registro_batida.py:329` · `ponto/services/cluster_espurio.py:279` · `ponto/services/flip_batida.py:19` · `ponto/services/justificativa.py:41,80,129` · `ponto/services/veredito_celula.py:185` |

**Pelo atalho** — `api/foto_recebida.py:73,90` · `chamados/models.py:3040,3123` · `chamados/reconciliador.py:679` · `chamados/services/disputa_emissao.py:1490,1746,1784` · `chamados/services/materializacao.py:1075` · `chamados/services/validacao.py:975` · `ponto/services/declarar_dia.py:190` · `ponto/services/veredito_celula.py:176,231`.

### Testes sem banco e RED-CERTO [nao verificado]

- **45 testes passaram sem banco.** Foram 15 de `test_e1_fila_v2_2_trava` e 30 de `test_e1_v7_catracas` e `test_selo_ordem_de_trava_disputa_colaborador`. Para os dois selos estáticos, usei `unittest.TestCase` em memória como substituto de `SimpleTestCase`, pois `django.test` estava indisponível. [chamados/tests/test_e1_fila_v2_2_trava.py:206](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/tests/test_e1_fila_v2_2_trava.py:206) · [chamados/tests/test_e1_v7_catracas.py:51](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/tests/test_e1_v7_catracas.py:51) · [chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:25](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:25) [nao verificado]
- **`colaborador-for-update`** restaura em memória o método da base F4e. Conferi que o corpo restaurado difere do candidato apenas pela remoção de `no_key=True`. O RED esperado é o teste `test_insert_app_e_correcao_da_mesma_chave` falhar em `assertNotIn('40P01', estados)`, pois o `INSERT` espera o `KEY SHARE` da FK e a correção espera a chave única ocupada pelo `INSERT`. O candidato exige `INSERT` concluído e `23505` no `UPDATE`. A execução em PostgreSQL, a morte por essa asserção com `ERROR=0` e a certificação por Code e Opus estão [nao verificado]. [ponto/tests/test_f4e_ordem_batida.py:48](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/tests/test_f4e_ordem_batida.py:48) · [ponto/tests/test_f4e_ordem_batida.py:241](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/tests/test_f4e_ordem_batida.py:241) · [ponto/tests/test_f4e_ordem_batida.py:349](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/tests/test_f4e_ordem_batida.py:349) · [ponto/models.py:106](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/models.py:106) [nao verificado]

**Na pista PostgreSQL**, a partir de `app/`. [config/settings/ci.py:6](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/config/settings/ci.py:6) · [ponto/tests/test_f4e_ordem_batida.py:145](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/tests/test_f4e_ordem_batida.py:145)

```bash
export PYTHONDONTWRITEBYTECODE=1
alvo=ponto.tests.test_f4e_ordem_batida.OrdemBatidaF4e

F4E_VARIANTE= python3 manage.py test "$alvo" \
  --settings=config.settings.ci --parallel 1 --verbosity 2

F4E_VARIANTE=colaborador-for-update python3 manage.py test \
  "$alvo.test_insert_app_e_correcao_da_mesma_chave" \
  --settings=config.settings.ci --parallel 1 --verbosity 2

python3 manage.py test --settings=config.settings.ci --parallel 1
```

## 29/11 21:21 · sessao 326c14cef786 · PISTA3-NA-ESTEIRA · construtor · origem=Code

A inteira de pouso com `--dir` agora tenta a `pista3` e só retorna verde remoto depois que o certificador aprova o log e o recibo brutos do mesmo job. Queda antes do aceite, certificador rc `1` ou teste remoto comprovadamente vermelho levam à VM pela trava. A repetição ocorre uma vez, no SHA pedido, e o rc da VM decide o resultado. Uma raiz elegível suja sai com rc `3`, sem foto sintética. [bin/suite.sh:372–388,451–502,521–556,609–623,665–671] [nao verificado]

**Arquivos tocados** · [bin/suite.sh](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:547), [bin/tests/test_suite_pouso_na_pista.sh](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:168) e [bin/r.md](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/r.md:1). O `r.md` traz para o opus a fixture, o caso de inteira certificada e os mutantes exatos do selo fechado. Usei `bin/r.md` porque o caminho do dossiê indicado fica fora dos diretórios autorizados para escrita. [bin/r.md:3–51]

### RED-CERTO

Rodei o selo novo em Bash com dublês de Git, SSH e Docker. Os **9 casos passaram** e os **10 mutantes falharam pela asserção esperada**. Na base `b81fa076e21ae096b04f196469acd031fc2e5c04`, os oito casos da regra nova deram RED e o controle das rotas vizinhas passou. `test_suite_sh.sh` também passou. [bin/tests/test_suite_pouso_na_pista.sh:24–146,277–339; bin/tests/test_suite_sh.sh:139–140]

| Regra | Mutante e motivo do RED |
|---|---|
| 1. Admissão | `inteira_na_vm` desativa a admissão do pouso. Falta o `pede` na `pista3`. `inclui_recorte` admite o recorte de pouso. O recorte faz SSH indevidamente. [bin/tests/test_suite_pouso_na_pista.sh:168–180,258–274,317–318,334–335] | [nao verificado]
| 2. Certificação | `sem_juiz` força rc `0` e perde o veredito do juiz. `recibo_reconstruido` regrava o recibo a partir da variável Bash e perde bytes. A comparação com o bruto reprova. [bin/tests/test_suite_pouso_na_pista.sh:29–37,173–190,319–323] |
| 3. Pista fora | `sem_fallback` encerra a suíte antes da trava. O caso registra zero chamadas à trava. [bin/tests/test_suite_pouso_na_pista.sh:192–210,324–325] | [nao verificado]
| 4. Vermelho remoto | `sem_repeticao` devolve o rc da pista imediatamente. Falta a única repetição pela trava. `fallback_depois_da_recusa` reabre a ida à VM após um aceite seguido de recusa e troca o rc `71` por `0`. [bin/tests/test_suite_pouso_na_pista.sh:212–223,248–256,326–327,332–333] |
| 5. SHA exato | `aceita_suja` remove a guarda da raiz e produz rc `0` em vez de `3`. `sha_do_log_ignorado` remove a comparação de SHA na cópia de teste do certificador e aceita o SHA divergente. `vm_sem_sha_pedido` remove a comparação local e roda após a troca do HEAD. [bin/tests/test_suite_pouso_na_pista.sh:225–246,328–331,336–337] | [nao verificado]

### Escritores e leitores

| Linha ou valor | Quem escreve e quem lê |
|---|---|
| `ROTA PISTA:` | `_rota_pista` escreve o aceite e o fim com job, SHA e rc. O selo novo confere o aceite e os finais verde, recusado pelo certificador e vermelho. [bin/suite.sh:462,525,532; bin/tests/test_suite_pouso_na_pista.sh:173–186,216] |
| `ROTA VM:` | `_rota_vm` escreve o motivo e seta `_RP_VM`, lido pela decisão que segue para a trava. A suíte escreve o fim da VM com o job de origem, SHA e rc. O selo lê as linhas de queda e fim. [bin/suite.sh:349,528,536,556,670; bin/tests/test_suite_pouso_na_pista.sh:187,206,220] |
| `RECIBO PISTA:` | `_rota_pista` escreve a cópia exibida. A própria rota valida os dados de `espera`, e o certificador lê o arquivo bruto. O selo confere a linha exibida e compara os arquivos entregues byte a byte. [bin/suite.sh:473–494,520–524; bin/pista_certifica.sh:22–29,51–60; bin/tests/test_suite_pouso_na_pista.sh:29–37,174] |
| `rc` e diagnósticos | A rota compara o status do SSH com o rc do recibo, lê o rc do certificador e devolve o rc da rota ou da VM. O selo lê esses valores e os diagnósticos de raiz suja, SHA alterado e infra. `volta_intermediaria.sh` registra stdout e avalia o rc da sua chamada `--volta`. O disjuntor lê comandos SSH de espera e estado. [bin/suite.sh:377–380,480–496,524–556,609–613,665–671; bin/tests/test_suite_pouso_na_pista.sh:225–256; bin/volta_intermediaria.sh:32–51; bin/disjuntor.py:2152–2159,2347–2354,2373–2389] |

**[nao verificado]** · Execução real na pista3 ou na VM, recibo e tempo do próximo pouso, aplicação e execução do ajuste no selo fechado e certificação pelo Code e pelo opus. [nao verificado]

## 29/11 21:19 · sessao b7e3012ada4b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A regularização agora adquire **Colaborador → Disputa → Chamado → Pergunta** pela porta única, inclui o Chamado terminal do lote e relê a disputa antes de qualquer escrita. O flip transacional já relê a Batida inteira sob a trava do Colaborador e usa o horário relido nas guardas e na trilha. [regularizacao_ext.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/chamados/services/regularizacao_ext.py:111) · [flip_batida.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/services/flip_batida.py:17)

| Caso | Causa, ordem esperada e RED |
| --- | --- |
| Flip automático × correção | O sincronizador pausava a correção em SQL sem operação reconhecida. O flip deve adquirir Colaborador antes do `UPDATE`, e a correção deve esperar pelo Colaborador. `flip-sem-trava` remove essa primeira aquisição e deve derrubar a asserção contra `40P01`. `red.log:6` · [teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/tests/test_f4e_ordem_batida.py:253) | [nao verificado]
| Guarda após commit da disputa | A mesma pausa impedia a abertura de sinalizar `disputa_nasceu`. Após o commit, o lote deve adquirir as travas na ordem acima, reler a disputa e vetar a escrita. `guarda-antes-da-trava` adianta a leitura e deve derrubar a asserção do veto. `red.log:16` · [teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/tests/test_f4e_ordem_batida.py:391) | [nao verificado]
| INSERT do app × correção | O `FOR UPDATE` do Colaborador bloqueou o `KEY SHARE` da FK e fechou o ciclo observado no anexo. Com `FOR NO KEY UPDATE`, o INSERT deve concluir em autocommit e o UPDATE da correção deve tratar `23505`. `colaborador-for-update` restaura o modo anterior e deve derrubar a asserção contra `40P01`. O caso segue pendente da troca reservada ao Opus. `red.log:25` · [teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/ponto/tests/test_f4e_ordem_batida.py:349) · [mudança exata](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/r.md:27) | [nao verificado]

**Arquivos tocados** · `regularizacao_ext.py`, `test_f4e_ordem_batida.py`, `test_juiz_unico_eventos.py`, `test_bug_par_projetado.py`, `test_e1_volta2.py` e `r.md`. [Lista com referências](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/r.md:5)

**Checagem local** · 25 testes de memória passaram. Retirar a aquisição antecipada de Pergunta derrubou o selo de ordem por asserção nos dois subcasos. O teste de memória do B2 encontrou `django.db` indisponível nesta cópia. A contagem AST deu **0 `except` novos e 0 `with suppress` novos**. [Checagens](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/r.md:31) [nao verificado]

**[nao verificado]** · PostgreSQL nesta volta, morte dos mutantes de banco, ordem por PID, `23505` e zero `40P01` após a troca do Opus, L-030, teto de consultas e suíte completa. [Comandos para a pista](/home/ronald/wt-codex-dia-da-batida-juiz-unico-103044/app/r.md:38) [nao verificado]

## 29/11 21:17 · sessao 4b04998f62e5 · RAMO2-HERANCA-VAO · verificador · origem=Code

**BLOQUEIA o pouso da c7m.** As mudanças do motor estão no bloco de herança, mas o delta da c7 excede o `!` literal. Há também um erro reproduzido em memória: na troca de vínculo, os dois juízos atribuem um par ao dia 20 e outro ao dia 21, mas a apuração lança os **480 min no dia 20 e zero no dia 21** quando as quatro batidas ocorrem no dia civil 21. O DIFF de frota em pista e sombra, a lista das viradas por colaborador e o efeito sobre exportadas estão **[nao verificado]**. [RELATO.md:1](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/docs/RELATO.md:1) · [fechamento.py:296](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/services/fechamento.py:296) · [motor_calculo_v2.py:2615](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2615)

### (a) BLOQUEIA pelo aval literal. SEM ACHADO no perímetro físico

O delta **main anexo → c7m** tem **30+/13− no motor, zero linhas fora do bloco**. Reconstruí o blob anterior em memória a partir do patch e conferi os IDs `c61ecb556` e `6870d2f4d`. O `!` libera o patch específico de **23+/8−**. O diário registra **28+/11− contra a c5**, no mesmo bloco, e deixa o delta da c7 aguardando aval. São comparações com bases distintas. [motor_calculo_v2.py:2576](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2576) · [motor_calculo_v2.py:2606](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2606) · [RELATO.md:1](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/docs/RELATO.md:1) · [RELATO.md:9](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/docs/RELATO.md:9)

Cada número abaixo é uma linha de `app/ponto/motor_calculo_v2.py`. `−` usa a numeração do main anexo e `+` a da cópia. A linha vazia adicionada está incluída.

```text
−2576 dentro | # classificar cada periodo pelo dia da JORNADA (cabeca do turno):
−2577 dentro | # periodo que comeca <=6h apos a saida do anterior herda o dia dele —
−2578 dentro | # cauda pos-intervalo de turno noturno NAO e novo turno (fix 29/07:
−2579 dentro | # cauda de sabado em dom era marcada FOLGA TRABALHADA e desviada de
−2580 dentro | # resultado.periodos, sumindo das trabalhadas e da soma semanal).
−2581 dentro | _prev_fim = None
+2576 dentro | # Duas pontas coincidentes identificam o par fechado do juiz. Sem esse dado, vale a heranca legada.
+2577 dentro | def dias_dos_pares(turnos):
+2578 dentro |     return {
+2579 dentro |         (localizar(t.entrada.timestamp), localizar(t.saida.timestamp)): t.data_turno
+2580 dentro |         for t in turnos or () if t.entrada is not None and t.saida is not None
+2581 dentro |     }
+2582 dentro | [linha vazia]
+2583 dentro | _turnos_na_virada = getattr(self, '_turnos_na_virada', {})
+2584 dentro | _dias_do_corte = getattr(self, '_dias_do_corte_da_virada', None)
+2585 dentro | _prev_fim = _prev_par = None
+2587 dentro | _prev_na_virada = False

−2601 dentro | # chave ausente = o juiz nao falou desta batida (a ata pode ter relabelado o papel): vale a
−2602 dentro | # data civil, como antes. Degradacao NOMEADA, nao silenciosa.
−2603 dentro | data_entrada = _dia_turno_juiz.get(localizar(entrada), localizar(entrada).date())
−2604 dentro | data_jornada = data_entrada
+2606 dentro | entrada_local = localizar(entrada)
+2607 dentro | _par = (entrada_local, localizar(saida))
+2608 dentro | data_jornada = _dia_turno_juiz.get(entrada_local, entrada_local.date())
+2609 dentro | _na_virada = False
−2606 dentro | _gap_h = (localizar(entrada) - _prev_fim).total_seconds() / 3600
+2611 dentro | _gap_h = (entrada_local - _prev_fim).total_seconds() / 3600
−2608 dentro | data_jornada = _prev_dj
+2613 dentro | _dia = entrada_local.date()
+2614 dentro | _vespera = _dia - datetime.timedelta(days=1)
+2615 dentro | _juizos = _turnos_na_virada.get(_dia)
+2616 dentro | _troca = bool(_juizos) and _prev_par[0].date() == _vespera
+2617 dentro | _novo_turno = _troca and all(
+2618 dentro |     pares.get(_prev_par) == _vespera and pares.get(_par) == _dia
+2619 dentro |     for pares in map(dias_dos_pares, _juizos)
+2620 dentro | )
+2621 dentro | data_jornada = _dia if _novo_turno else _prev_dj
+2622 dentro | _na_virada = _troca or _prev_na_virada
+2623 dentro | if _na_virada and _dias_do_corte is not None:
+2624 dentro |     _dias_do_corte[entrada_local] = data_jornada
+2626 dentro | _prev_na_virada = _na_virada
+2627 dentro | _prev_par = _par
−2613 dentro | # Sem periodo anterior terminando no intervalo, o dia e o do INICIO (L-085).
```

### (b) FILA — vínculo único preservado, efeito da virada alcança dia sem chave

- **Vínculo único e dia sem chave, sem herança vinda de uma virada.** O motor mantém o dia do juízo local, com a data civil quando falta resposta. Com período anterior fechado e vão de 0 a 6 h, herda `_prev_dj`. Rodei o caso A com o motor do main reconstruído e com a c7: em ambos, os 480 min da cauda ficam no dia 20 e a competência 12 fica vazia. [motor_calculo_v2.py:2608](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2608) · [motor_calculo_v2.py:2640](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2640) · [test_ramo2_heranca_vao.py:53](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:53)
- **Fatia única e janela de um dia.** A borda consulta o vínculo vizinho. Executei D com vão de 6 h, recortado só no dia 21. Com a mesma alimentação, o motor do main devolveu **0 min** e o da c7 **240 min** no dia 21. Estendendo a sequência com pares `21 15:00–22:00` e `22 03:00–07:00`, o mapa de entrada tinha só a chave **21**. A c7 publicou o par civil do dia 22 com **240 min no dia 21**. Com o motor do main, esse par ficou fora das duas fatias. `_prev_dj` e `_prev_na_virada` carregam a decisão pela sequência de vãos. [fechamento.py:305](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/services/fechamento.py:305) · [motor_calculo_v2.py:2610](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2610) · [test_ramo2_heranca_vao.py:109](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:109)
- **Recálculo por evento e GET.** O evento de um dia recalcula a competência inteira do fato, para um colaborador, pela apuração fatiada. O GET chama `espelho_do_colab`, que apura de `vis_ini` até `hoje` e recorta o resumo na competência pedida. A passagem pelo GET completo com ORM real está **[nao verificado]**. [fechamento.py:2054](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/services/fechamento.py:2054) · [fechamento.py:960](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/services/fechamento.py:960) · [views.py:158](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/views.py:158) · [espelho.py:1278](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/services/espelho.py:1278)

### (c) BLOQUEIA — caminhos e leitores da virada

| Dado ou leitor | Escrita e leitura |
|---|---|
| `_turnos_na_virada` | `apurar_por_fatia` chama o mesmo `_turnos_do_juiz` para as duas geometrias e guarda as respostas por dia. `_leitura_do_corte_da_virada` instala o atributo e restaura a instância no `finally`. `MotorBase.calcular_mes` lê `.get(_dia)`. `app/ponto/services/fechamento.py:192`, `:392`, `:410`, `:437` · `app/ponto/motor_calculo_v2.py:2615` |
| `_dias_do_corte_da_virada` | O mesmo contexto instala o dict vazio. O motor escreve **instante local da entrada → dia da jornada**. O `ChainMap` entrega o corte a Comercial e Turno Partido. O compositor publica **`id(periodo)` → dia** em `resultado.dia_do_corte_da_virada`. `app/ponto/services/fechamento.py:186`, `:193`, `:445`, `:479` · `app/ponto/motor_calculo_v2.py:2624`, `:3142`, `:3538` |
| Espelho e PDF | O Espelho usa o mapa publicado no resumo, na contagem e nos cartões. O PDF tem uma chamada própria à mesma apuração para os totais do período livre, com envelope de apresentação e carga de geometria separados. As linhas vêm do Espelho. No PDF de competência, `folha_manda` pode tomar os totais do fechamento lido. `app/ponto/services/espelho.py:436`, `:448`, `:461`, `:480`, `:1210` · `app/relatorios/pdf_espelho.py:422`, `:507`, `:603`, `:633` · `app/relatorios/cartao_pela_celula.py:69`, `:325` |
| Folha e TXT | O fechamento passa pela mesma apuração. `particionar_ft` lê o corte publicado, quando presente, e `DiaPago` agrupa por `dia_da_jornada`. O TXT novo aciona o fechamento em leitura e monta as linhas com os mesmos objetos. O download do TXT e seu PDF leem o registro gravado. O ramo de dias órfãos da folha chama o motor diretamente. `app/ponto/services/fechamento.py:960`, `:1034`, `:1419` · `app/ponto/calculador/regras.py:428` · `app/ponto/services/dia_pago.py:197` · `app/folha/views.py:215`, `:276`, `:575`, `:845` |
| Cartório e `supra_juiz` | O Cartório recompõe o **realizado** pela grade, com `turnos_do_colab` e `realizado_do_dia`, e carimba `minutos_realizados` na ata. O Espelho também calcula esse realizado. O comando `supra_juiz` lê a grade lavrada, e a classificação consome o campo da ata. Esse caminho responde pelo fato por `data_turno`. Efeito em atas ou vereditos da frota **[nao verificado]**. `app/ponto/services/cartorio.py:759`, `:1205` · `app/escala/utils.py:1952`, `:2099` · `app/ponto/turnos.py:719` · `app/ponto/services/espelho.py:697` · `app/ponto/management/commands/supra_juiz.py:129`, `:223` · `app/escala/services/leitor_celula.py:423` · `app/ponto/supra_juiz.py:237` |

**Contraexemplo reproduzido com o pareador e os motores da cópia.** Dois vínculos consecutivos, ambos com marcos `23:50–04:00`. No dia civil 21, as batidas formam `00:00–04:00` e `09:00–13:00`, com vão de 5 h. Cada juízo devolve as duas pontas exatas e os dias **20** e **21**, respectivamente. A carga da borda exige marcação nos dois dias civis e omite a chave 21. Injetei em memória as duas respostas para isolar a segunda guarda. O laço continuou lançando os dois pares no dia 20, pois exige que a entrada civil do par anterior caia na véspera. Obtive **480/0 min** nas janelas separadas e os dois pares no dia 20 na janela conjunta. A regra de concordância daria **240/240 min**. [turnos.py:285](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/turnos.py:285) · [fechamento.py:296](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/services/fechamento.py:296) · [motor_calculo_v2.py:2616](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2616)

### (d) BLOQUEIA — cura parcial dos três achados da c6

- **c6(b), curado pela causa no vínculo único.** O veto pelo juízo local saiu. A divergência local entre os pares deixa de quebrar a herança sem troca de vínculo, como comprova o caso A. [motor_calculo_v2.py:2615](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2615) · [test_ramo2_heranca_vao.py:53](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:53)
- **c6(c), curado nos casos reproduzidos da c6.** O PDF carrega a célula e os candidatos da borda antes de julgar o vínculo e entrega ao motor as batidas completas dos dias identificados como virada. Passaram os três controles PDF/Espelho de **0 h, 0 h e 5 h** e o selo do mapa diário de Comercial e Turno Partido. A carga ainda perde a virada do contraexemplo acima. [fechamento.py:305](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/services/fechamento.py:305) · [fechamento.py:419](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/services/fechamento.py:419) · [test_ramo2_heranca_vao.py:172](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:172) · [test_ramo2_heranca_vao.py:237](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:237)
- **c6(e), curado para os períodos com corte publicado nos leitores cobertos.** O mesmo dia chega ao agrupamento diário, ao resumo, aos cartões e à partição de folga trabalhada. Passaram as asserções de **9 h / 0 h**, **dois cartões / zero** e da cauda de **300 min** no dia 20. No Comercial, o banco semanal ainda soma trabalho pelo mapa e desconta extras pela data civil. O DSR também refaz presença e extras pela data civil. A divergência de critério permanece no código. Seu efeito na frota está **[nao verificado]**. [test_ramo2_heranca_vao.py:332](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:332) · [test_ramo2_heranca_vao.py:361](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:361) · [motor_calculo_v2.py:3652](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:3652) · [motor_calculo_v2.py:3677](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:3677)

### (e) FILA — o mutante exigido morre, a exigência das duas pontas tem lacuna

- **Casos 1–3, Espelho e D.** Os casos 1–2 fixam pontas, dia e **540/0/540 min** nas duas competências e na janela conjunta. O caso 3 fixa **660/0/660 min** para o plantão com pausa. Espelho exige resultado vazio no dia 21. D mede **0 h, 6 h e 6 h + 1 s** com e sem troca. [test_ramo2_heranca_vao.py:109](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:109) · [test_ramo2_heranca_vao.py:156](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:156) · [test_ramo2_heranca_vao.py:185](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:185) · [test_ramo2_heranca_vao.py:195](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:195)
- **Mutantes em memória.** Os **16 testes** passaram com dublês de Django e ORM. `_juizos=None` deu **8 falhas de asserção e zero erros**. D falhou com troca nos vãos de 0 h e 6 h, e o controle de 6 h + 1 s passou. Os casos 1–3 e Espelho passaram nesse mutante. Trocar `all` por `any` derrubou os três casos. Já o mutante que confere só as entradas e ignora as saídas passou nos **16**. O teste que retira a saída chama o motor sem mapa de virada, deixando a comparação das pontas fora do caminho exercitado. [motor_calculo_v2.py:2577](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2577) · [motor_calculo_v2.py:2615](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/motor_calculo_v2.py:2615) · [test_ramo2_heranca_vao.py:378](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_ramo2_heranca_vao.py:378)
- **o280 e teste alterado.** F10i cobra **2 pares, 390 min trabalhados, 90 min noturnos de relógio e 102,86 legais**. O gêmeo medido de B-I28 cobra **2 períodos de trabalho, zero de folga trabalhada, 731 min e 11 min de HE50**. São regressões do vínculo único, com asserções intactas no delta. O C7 do feriado perdeu `expectedFailure`, conservou a expectativa e ganhou `previsto_min=0` e um dublê da consulta ao colaborador. Repeti o C7 em memória com e sem o previsto explícito e ambos passaram. O recorte de **7.221 testes** foi informado no enunciado. O recibo da execução está **[nao verificado]**. [test_o280_bateria_da_lei.py:1696](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_o280_bateria_da_lei.py:1696) · [test_o280_bateria_da_lei.py:5179](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_o280_bateria_da_lei.py:5179) · [test_o280_bateria_da_lei.py:5225](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_o280_bateria_da_lei.py:5225) · [test_feriado_um_juiz.py:1064](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_feriado_um_juiz.py:1064) · [test_feriado_um_juiz.py:1092](/home/ronald/codex_ws/2055d8760e1e22591e7b1c859e87d650c7275f2e/app/ponto/tests/test_feriado_um_juiz.py:1092)

### (f) BLOQUEIA pelo uso da data civil na decisão da virada

- **SEM ACHADO em `except`, relógio e juiz de geometria.** **0 `except` novos**, **37 → 37** nos arquivos tocados, **18 → 18** no motor e **0 em `bin/`**, que tem zero arquivos no patch anexo. Os **2 `finally` novos** restauram atributos e alimentação. A janela nova deriva instantes de `ini` e `fim`, com **0 leituras novas do relógio corrente**. Há **0 novos juízes de pareamento ou de vínculo**. A condição nova decide a herança no motor a partir dos juízos existentes. `diff.patch`, cabeçalhos do anexo · `app/ponto/services/fechamento.py:196`, `:415` · `app/ponto/janelas.py:10` · `app/ponto/motor_calculo_v2.py:944`, `:2617` · `app/escala/alimentacao.py:228` · `app/core/juizes.py:215`
- **BLOQUEIA na semântica do dia.** As chaves do corte são instantes de entrada e, na composição, identidades dos períodos. O valor é o dia atribuído pela apuração. O erro aparece quando a seleção da borda e a guarda do motor usam **dia civil da batida** para exigir a **véspera do turno**. O exemplo `00:00–04:00` prova que esses dias podem divergir mesmo com dois juízos concordantes. A escrita em competência exportada também segue sem prova de inocuidade. A guarda explícita da cópia cobre 09/2026 quando entregue, e outras exportadas podem passar pelo recálculo com aviso. O impacto efetivo está **[nao verificado]**. `app/ponto/services/fechamento.py:38`, `:296`, `:445`, `:723`, `:742` · `app/ponto/motor_calculo_v2.py:2616`, `:2624`

## 29/11 21:16 · sessao 2c879e0c8261 · SO-A-LISTA-FECHADA-NO-OPUS · censo · origem=Code

## E4C-F5-INSTANTE

- `app/chamados/models.py` | Caminho citado no anexo 2911-2115, com projeção e `update_fields` na fila do laudo. `app/docs/RELATO.md:15701` · `app/chamados/models.py:4790`
- `app/chamados/services/tarefa_do_dia.py` | A fila do laudo cita `chamados_do_colab` fora do sítio de verbos. A publicação da chave está nesse arquivo. `app/docs/RELATO.md:15701` · `app/chamados/services/tarefa_do_dia.py:745`

**BACKLOG** — Linha 2272, “construtor vaga de Code no ato do pouso da PORTA-CONFERE-TRAVA”. A ordem anterior cita `E4C-NA-VAGA-OPUS`. `app/docs/BACKLOG.md:2272` · `app/docs/BACKLOG.md:1930`

**Volta** — A última registrada pousou em `wt-e4c-pouso2`, merge `eb3611186`, com `g.rc` e `cert.rc` às 17:53 e `deploy.rc` às 17:55, todos `rc 0` em 28/11. Nova volta em voo [nao verificado]. `app/docs/RELATO.md:15708` · `app/docs/RELATO.md:15720` · `app/docs/RELATO.md:15724`

## VIGIA-DISCO (v3c)

- `bin/tests/test_disco_estado.sh` | Selo que motivou a v3c. `app/docs/RELATO.md:173`
- `bin/retencao_disco.py` | Alvo do mutante `gz_nlink` citado para a v3c. Edição do alvo na volta [nao verificado]. `app/docs/RELATO.md:173` · `bin/tests/test_disco_estado.sh:690`
- `bin/tests/test_hook_esperando_com_prova.sh` | Pendência seguinte do pouso v3, registrada como “LISTA +1”. `app/docs/BACKLOG.md:2204` · `app/docs/RELATO.md:14127`

**BACKLOG** — Linha 2204, “construindo na copia wt-vigia-disco”. A indicação de Opus para a v3c aparece no RELATO, “Precisa v3c (bin/ = opus)”. Marcação de Opus na célula do BACKLOG [nao verificado]. `app/docs/BACKLOG.md:2204` · `app/docs/RELATO.md:173`

**Volta** — A `wt-vigia-disco-131538` é da v3. O `v3b/verif/r.rc` das 18:27 foi marcado como superado pelo pouso da v3. Voo, wt e `r.rc` da v3c [nao verificado]. `app/docs/RELATO.md:195` · `app/docs/RELATO.md:14165`

## CLAUDE-MD-ENXUTO-2

- `CLAUDE.md` | Arquivo do rascunho aprovado `c8807a4598c8`. `app/docs/BACKLOG.md:3086` · `app/docs/RELATO.md:1056`
- `app/docs/LAPIDES.md` | Destino indicado pelo item “NOTURNO vira lapide com ponteiro”, seguindo o endereço das lápides da ENXUTO. `app/docs/BACKLOG.md:3086` · `app/docs/BACKLOG.md:1098`

**BACKLOG** — Linha 1940, bloco “(B) OPUS”, trecho “AGORA CLAUDE-MD-ENXUTO-2”. O RELATO registra “Codex re-confere, opus aplica”. `app/docs/BACKLOG.md:1940` · `app/docs/RELATO.md:16481`

**Volta** — Às 17:54 de 29/11, “ENXUTO-2 = N4 (opus)”. O último rc citado é `0` às 14:46:13 de 21/11, do rascunho em `logs/FICHAS-2111-1440/f2/`. Wt e `r.rc` de construção em voo [nao verificado]. `app/docs/RELATO.md:16511` · `app/docs/RELATO.md:1056`

## CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA (c5)

- `bin/rc_sem_colher.py` | Leitor indicado para a obra. `app/docs/BACKLOG.md:2287` · `app/docs/RELATO.md:15675`
- `bin/tests/test_rc_sem_colher.sh` | Selo indicado no dossiê, conforme o RELATO. `app/docs/RELATO.md:15675`
- `bin/hook_stop_fila1.py` | Toque registrado na c3. A prova do produtor reaparece nos bloqueios da c5. Delta exato da c5 neste arquivo [nao verificado]. `app/docs/RELATO.md:15824` · `app/docs/RELATO.md:15886`
- `app/docs/BACKLOG.md` | Recarimbo de `RAIAS` previsto no pouso, com bloqueio registrado na verificação da c5. `app/docs/RELATO.md:15824` · `app/docs/RELATO.md:15886`

**BACKLOG** — Linha 2287, “vez: vaga opus construtor depois da FUJ e da L097”. A linha 1940 põe “CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA c5” no bloco OPUS de 02/12. `app/docs/BACKLOG.md:2287` · `app/docs/BACKLOG.md:1940`

**Volta** — A c5 encerrou na `wt-acorda-sobre-rc-165542`, com selo `4db363448`. O `c5/ver1/r.rc` de 28/11 às 20:58 deu `rc 0` com veredito `BLOQUEIA 3`. O RELATO registra c6 à espera de vaga. `app/docs/RELATO.md:15879` · `app/docs/RELATO.md:15886`

## CUSTO-DE-COORDENACAO F2 v2

- `CLAUDE.md` | Previsto junto da F2. `app/docs/BACKLOG.md:2285` · `app/docs/RELATO.md:14203`
- `bin/canario.py` | Adição do brief F2 v2. `app/docs/RELATO.md:14209`
- `bin/canario.conf` | Configuração citada no par `bin/canario.py/canario.conf`, com `bin/` entendido como diretório comum. `app/docs/RELATO.md:14209`
- `bin/suite.sh` | Ponto que o dossiê identifica para a regra da inteira pré-Opus, que a F2 troca por recorte no canário. `app/docs/RELATO.md:14197` · `app/docs/BACKLOG.md:2285`

**BACKLOG** — Linha 1940, bloco “(B) OPUS”, trecho “EM 02/12: … > CUSTO F2 v2”. `app/docs/BACKLOG.md:1940`

**Volta** — Há `DOSSIE-F2/r.rc` de leitura, `rc 0` às 21:33 de 26/11. O despacho previa aproveitar a cópia da F1. Wt e `r.rc` de construção da F2 v2 em voo [nao verificado]. `app/docs/RELATO.md:14197` · `app/docs/RELATO.md:14203` · `app/docs/RELATO.md:14209`

## CUSTO-DE-COORDENACAO F3

- `CLAUDE.md` | A F3 transforma a seção 7b em índice. `app/docs/BACKLOG.md:2285` · `CLAUDE.md:255`

**BACKLOG** — Linha 1940, bloco “(B) OPUS”, trecho “CUSTO F2 v2 > F3”. `app/docs/BACKLOG.md:1940`

**Volta** — Registrada depois da F2 v2. Voo, wt e `r.rc` [nao verificado]. `app/docs/BACKLOG.md:2285` · `app/docs/BACKLOG.md:1940`

## CUSTO-DE-COORDENACAO F5

- **Caminho repo-relativo da próxima intervenção** | [nao verificado]. A linha da F5 descreve as medidas de (a) a (e) e cita `bin/` para deploy de instrumento. O RELATO registra o CLEAR automático do item (d). `app/docs/BACKLOG.md:2286` · `app/docs/RELATO.md:47`

**BACKLOG** — Linha 1940, bloco “(B) OPUS”, trecho “F3 > CUSTO-DE-COORDENACAO-F5”. `app/docs/BACKLOG.md:1940`

**Volta** — A linha própria diz “SO REGISTRADA … vez depois da F3”. Voo, wt e `r.rc` da F5 [nao verificado]. `app/docs/BACKLOG.md:2286`

## ESPERA-NEGA

- `bin/disjuntor.py` | Alvo explícito `espera_nega`. `app/docs/BACKLOG.md:1952`

**BACKLOG** — Linha 1952, “opus em 02/12 (bin/)”. `app/docs/BACKLOG.md:1952`

**Volta** — Registrada como `ABERTA` na fila de 02/12. Voo, wt e `r.rc` [nao verificado]. `app/docs/BACKLOG.md:1952` · `app/docs/BACKLOG.md:1940`

## TELA-DIZ-O-QUE-O-SERVIDOR-DISSE

- `app/templates/ponto/bater_ponto_v2.html` | Alvo do seguimento `TELA-DIZ-TIPO-DO-TOQUE`, para mostrar tipo, horário e motivo devolvidos. `app/docs/BACKLOG.md:2448`
- `app/static/pwa.js` | Alvo do seguimento `PWA-SYNC-NAO-DIZ-STATUS`, registrado fora do aval C original. `app/docs/BACKLOG.md:2447`

**BACKLOG** — Linha 2446, “CONSTRUTOR opus em raia de tela”. `app/docs/BACKLOG.md:2446`

**Volta** — A construção registrada usou `wt-ui-tela-servidor-153803`. O RELATO registra `NO AR` em `fac43f42a`, com deploy `rc 0` às 19:36:53 de 15/11. Voo e `r.rc` dos seguimentos [nao verificado]. `app/docs/RELATO.md:3699` · `app/docs/RELATO.md:3688`

## RAMO2-HERANCA-VAO

- `app/ponto/motor_calculo_v2.py` | Arquivo do delta c6 → c7 e do `!` de pouso pendente. `app/docs/RELATO.md:1`
- `app/ponto/services/fechamento.py` | Entrega da geometria ao juiz em `apurar_por_fatia`, autorizada na volta anterior. Novo toque após c7 [nao verificado]. `app/docs/RELATO.md:12`
- `app/ponto/services/espelho.py` | Segundo ponto de entrega da geometria autorizado na volta anterior. Novo toque após c7 [nao verificado]. `app/docs/RELATO.md:12` · `app/ponto/services/espelho.py:1087`

**BACKLOG** — Linha 2230, “construtor opus depois do CCM”. Nesta cópia, a linha 2235 é `FDS-C7-AUS03-ATESTADO-EM-FOLGA` e a 2451 é `R3-DIFF-SOMBRA-SEM-ACAO`. `app/docs/BACKLOG.md:2230` · `app/docs/BACKLOG.md:2235` · `app/docs/BACKLOG.md:2451`

**Volta** — O RELATO registra c7 em `wt-codex-ramo2-heranca-vao-150705`, commit `f8a0e4c18`. `c7/r.rc` de 29/11 às 18:48 deu `rc 0`. O recorte foi lançado e o pouso ficou à espera do `!` do delta. Estado ao vivo [nao verificado]. `app/docs/RELATO.md:1` · `app/docs/RELATO.md:16574`

## [nao verificado]

- Conteúdo dos briefs, dossiês e laudos sob `logs/`, verificação direta das `wt` e leitura dos `r.rc` originais. Os estados acima são os registrados no BACKLOG e no RELATO. [nao verificado]
- Arquivos adicionais da fila pós-pouso da E4C e da v3c do VIGIA, delta completo da ACORDA c5 e arquivos da c6, demais alterações de implementação da F2 v2, caminho do selo da F3, caminhos da F5, selo da ESPERA-NEGA e arquivos de teste das próximas voltas de TELA-DIZ e RAMO2. [nao verificado] [nao verificado]

## 29/11 20:34 · sessao ad2a688dba20 · SUITE-POR-IMPACTO · construtor · origem=Code

A c2 está na cópia. A volta pede `INTEIRA` ou recusa quando o impacto fica indeterminado. Adotei a regra conservadora de pedir a inteira para todo diff não vazio, inclusive Python com ligações no mapa, porque uma ligação observada pode deixar outro leitor de fora. Com diff vazio e mapa validado, a volta pode selecionar os contratos AST. [bin/suite_impacto.py:257](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto.py:257) [nao verificado]

O leitor confere o SHA do commit, o hash de `app/` no disco e a igualdade dos IDs com a descoberta efetiva do Django. A bateria usa os selos da candidata e recusa pasta ausente ou zero selos. Nos dublês, o recorte e a inteira `pre-opus` chegaram à pista3, e a inteira `pouso` chegou à trava da VM com as `LABELS` canônicas e propagou `75`. [bin/suite_impacto.py:151](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto.py:151) · [bin/suite_impacto.py:243](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto.py:243) · [bin/regua.sh:23](/home/ronald/wt-codex-suite-por-impacto-175529/bin/regua.sh:23) · [bin/tests/test_suite_impacto.py:259](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:259) · [bin/tests/test_suite_impacto.py:299](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:299) [nao verificado]

### RED → mutante

Foram 18 testes locais verdes e 14 falhas por asserção nos mutantes. Na c1, também reproduzi a omissão do leitor indireto, a aceitação do universo incompleto e o verde com zero selos. [bin/tests/test_suite_impacto.py:77](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:77) · [bin/tests/test_suite_impacto.py:278](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:278) [nao verificado]

| RED | Mutante |
|---|---|
| Import indireto e import dinâmico devolvem recorte | Retirar a promoção por impacto transitivo. [Teste:83](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:83) · [Teste:100](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:100) | [nao verificado]
| Python sem ligação e JS fora de `static` devolvem recorte | Permitir seguir sem ligação e deixar o JS escapar da classe de arquivo não Python. [Teste:106](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:106) | [nao verificado]
| Mapa incompleto ou com ID trocado é aceito | Remover a comparação com a descoberta ou comparar só a contagem. [Teste:118](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:118) | [nao verificado]
| SHA alheio ou bytes alheios com o mesmo SHA são aceitos | Retirar, separadamente, a igualdade com o HEAD e a igualdade com o hash do `app/` no disco. [Teste:128](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:128) | [nao verificado]
| O diff perde o arquivo tocado ou o recorte sem diff perde o contrato AST | Comparar a candidata consigo mesma ou retirar a inclusão dos contratos estruturais. [Teste:164](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:164) · [Teste:77](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:77) | [nao verificado]
| Selo roda com o diretório da porta, pasta ausente aprova, zero selos aprova ou cópia alterada chega a consultar a pista | Retirar o `cd` da candidata, restaurar o fallback para a porta, aceitar contador zero ou retirar a conferência após os selos. [Teste:259](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:259) · [Teste:278](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:278) · [Teste:299](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:299) | [nao verificado]

### Arquivos tocados e fluxo

| Artefato ou variável | Escritor → leitor |
|---|---|
| `HASNER_SHA`, `mapa.tsv`, `SUITE_IMPACTO_MAPA` | O lançador informa `HASNER_SHA`. O produtor publica o TSV por `os.replace`. A porta resolve o caminho, `vizinhos_da_volta.py` encaminha e o seletor lê. [suite_impacto_mapa.py:95](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto_mapa.py:95) · [suite.sh:217](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite.sh:217) · [vizinhos_da_volta.py:103](/home/ronald/wt-codex-suite-por-impacto-175529/bin/vizinhos_da_volta.py:103) · [suite_impacto.py:228](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto.py:228) | [nao verificado]
| Descoberta, `LABELS` e selos | O runner grava os IDs para o produtor. Na leitura, outra descoberta devolve os IDs ao seletor. A régua declara `LABELS` e executa os selos da candidata. O produtor e a porta leem as labels. [suite_impacto_runner.py:20](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto_runner.py:20) · [suite_impacto_mapa.py:25](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto_mapa.py:25) · [regua.sh:29](/home/ronald/wt-codex-suite-por-impacto-175529/bin/regua.sh:29) · [regua.sh:73](/home/ronald/wt-codex-suite-por-impacto-175529/bin/regua.sh:73) · [suite.sh:205](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite.sh:205) | [nao verificado]
| `.porque`, `ONLY`, `SHA_VOLTA`, `SUITE_IMPACTO_SHA` | A volta inicializa `.porque` e lê o total de labels. O seletor escreve labels no stdout e motivos e SHA no stderr. A porta lê os dois fluxos, encaminha as labels e repassa o SHA à conferência sob a trava. [volta_intermediaria.sh:35](/home/ronald/wt-codex-suite-por-impacto-175529/bin/volta_intermediaria.sh:35) · [suite_impacto.py:283](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto.py:283) · [suite.sh:218](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite.sh:218) · [suite.sh:149](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite.sh:149) | [nao verificado]
| Selos tocados | `test_suite_impacto.py` cobre seleção, recusas e rotas. `test_suite_motivo.sh` passou a fornecer o SHA no dublê e conferir a decisão filtrada. [test_suite_impacto.py:196](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:196) · [test_suite_motivo.sh:45](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_motivo.sh:45) | [nao verificado]

**Tempo de host medido.** Cinco baterias com os mesmos três selos sintéticos somaram **0,166 s antes** e **0,167 s depois**. O selo de impacto passou de **0,356 s** na c1 para **1,747 s** na c2, com 7 e 18 casos, respectivamente. O teto por selo segue em 300 s. [bin/regua.sh:15](/home/ronald/wt-codex-suite-por-impacto-175529/bin/regua.sh:15) · [bin/tests/test_suite_impacto.py:32](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_impacto.py:32) [nao verificado]

**Pendência fechada.** O dublê do selo de rota devolve uma label sem `ARVORE_VOLTA`. Reproduzi a recusa `rc 1` com esse contrato. O selo fechado ainda precisa acompanhar a porta. [bin/tests/test_suite_rota_pista.sh:32](/home/ronald/wt-codex-suite-por-impacto-175529/bin/tests/test_suite_rota_pista.sh:32) · [bin/suite.sh:231](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite.sh:231) [nao verificado]

**[nao verificado]** Bateria completa de host, descoberta Django real, publicação noturna, pista3 e VM reais e os cinco REDs de negócio. O ambiente local recusou o namespace usado para isolar os selos que têm caminhos absolutos. [bin/regua.sh:39](/home/ronald/wt-codex-suite-por-impacto-175529/bin/regua.sh:39) · [bin/suite_impacto_runner.py:29](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto_runner.py:29) · [bin/suite_impacto_replay.py:12](/home/ronald/wt-codex-suite-por-impacto-175529/bin/suite_impacto_replay.py:12) [nao verificado]

## 29/11 20:33 · sessao 69421434734c · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei a c18 sobre `850aa6b1aa32dfe02f494623fa462eda6eede87d`. Os 19 vermelhos se distribuem em **3 ocorrências de um defeito do C7**, **3 registros deslocados** e **13 testes com entradas, dublês ou expectativas anteriores ao contrato do relógio**. A mudança de produção está em `DisputaSupervisao.sem_veredito_entre`: o C7 aplica o teto do ato e entrega ao C21 a leitura composta com o par de resposta projetado. O diff tem **0 `except` novos**, por contagem AST antes e depois. `chamados/models.py:2035` `chamados/tests/test_os6_relogio_memoria.py:77` `chamados/tests/test_contract_leitores_vitalidade.py:300` `ponto/services/cartorio.py:1032`

### Os 19 vermelhos

Nos casos **(iii)**, a regra é **L-128**. A borda fornece o instante do ato e o julgamento recebe o dia civil correspondente. Nos três CSF, o consumidor deriva o dia do próprio instante e entrega o par ao E2. A proteção K6 pela data da célula está no cartório, conforme o aval 1630, item 5. `docs/LEIS.md:150` `docs/PLANO-PADROES.md:97` `ponto/services/cartorio.py:1032` `chamados/reconciliador.py:1508` `ponto/services/cartorio.py:1577`

| # | Teste | Classe | Cura | Arquivo:linha | [nao verificado]
|---:|---|:---:|---|---|
| 1 | `test_cluster_espurio_so_conta_o_que_fechou` | iii | A fixture usa o instante congelado e seu dia civil. Continua cobrando 0 para recusa e 1 para fecho. | `chamados/tests/test_fechar3_retorno_do_gate.py:206` `ponto/services/cluster_espurio.py:191` |
| 2 | `test_he_nao_tapa_furo` | iii | A fixture compartilhada usa meio-dia local da data de julgamento. O teto por dia continua sendo cobrado. | `folha/tests/_celulas.py:24` `folha/tests/test_prontidao_cap_dia.py:49` |
| 3 | `test_MORDE_o_cartorio_pergunta_no_julgamento` | iii | Entrega `AGORA` nas duas chamadas. Cobra fábrica no ato de escrita e ausência de emissão em leitura. | `chamados/tests/test_fabrica_por_evento.py:60` |
| 4 | `test_previsto_vem_da_escala_nao_do_fechamento` | iii | Corrige o par na fixture comum. Cobra previsto positivo e realização zero. | `folha/tests/_celulas.py:24` `folha/tests/test_prontidao.py:93` |
| 5 | `test_quase_completo_e_vazio_nao_empatam` | iii | Corrige o par na fixture comum. Mantém a diferença exigida entre os percentuais. | `folha/tests/_celulas.py:24` `folha/tests/test_prontidao.py:70` |
| 6 | `test_RED_completar_status_nao_vaza_fila` | iii | Passa um instante civil coerente. Cobra dreno, contagem e fila vazia para o próximo colaborador. | `ponto/tests/test_out_do_lote.py:290` `ponto/tests/test_out_do_lote.py:306` |
| 7 | `test_RED_excecao_nao_vaza_fila` | iii | Usa o mesmo par fixo. A exceção do corpo continua obrigatória e o teste cobra o dreno após ela. | `ponto/tests/test_out_do_lote.py:293` `ponto/tests/test_out_do_lote.py:309` |
| 8 | `test_RED_fabrica_perguntar_nao_desfaz_carimbo_da_conversa` | iii | O dublê recebe `hoje` e `agora`. A lista exata continua contendo só a pergunta de fato. | `chamados/tests/test_e1_v9.py:392` `chamados/services/fabrica_da_celula.py:169` |
| 9 | `test_RED_julgamento_publica_e_restaura_colaborador_tambem_no_erro` | iii | A extração por AST recebe `_tz.localdate` e o dia de `T.AGORA`. A exceção deliberada ainda exercita publicação e restauração. | `chamados/tests/test_e4b_c4_tranca_memoria.py:124` `chamados/tests/test_e4b_c4_tranca_memoria.py:143` |
| 10 | `test_RED_segunda_passada_recebe_celulas_em_ordem_de_data` | iii | Passa o par ao julgamento e ao dublê do gate. Cobra duas passadas e ordenação da segunda. | `chamados/tests/test_o261e_f1_codex_v5.py:165` `ponto/services/cartorio.py:1096` |
| 11 | `test_MORDE_abrir` | ii | Atualiza a âncora do mutante da conversa para `data_evento=hoje`. O mutante ainda desvia `_sob_contrato` para `_nascer`. | `chamados/tests/test_e1_v15e_contrato_de_saida.py:202` `chamados/models.py:3143` |
| 12 | `test_MORDE_desfazer_repassa_o_hoje_ao_juiz` | ii | Troca a inspeção de keyword literal pela chamada real da porta com infraestrutura dublada. Cobra os dois valores exatos recebidos pelo C6. | `chamados/tests/test_e4a_relogio_injetado.py:51` `chamados/services/relavra_via.py:246` |
| 13 | `test_MORDE_get_do_app_com_pergunta_crua` | i | Restaura a proveniência da leitura composta no C7. O mutante B volta a acusar só o leitor do app. | `chamados/models.py:2060` `chamados/tests/test_e4c_f5_voltaB_sitios.py:29` |
| 14 | `test_MORDE_par_do_intervalo_com_pergunta_crua` | i | A mesma cura faz o mutante C voltar a acusar só o leitor do par de intervalo. | `chamados/models.py:2060` `chamados/tests/test_e4c_f5_voltaC_sitios.py:25` |
| 15 | `test_ninguem_julga_vitalidade_por_carimbo_cru` | ii | Registra uma ocorrência da guarda de escrita do E2. Ela preserva carimbo já gravado depois da consulta ao C6. Uma segunda comparação continua acusada. | `chamados/reconciliador.py:700` `chamados/tests/test_contract_leitores_vitalidade.py:300` `chamados/tests/test_contract_leitores_vitalidade.py:367` |
| 16 | `test_producao_respeita_catraca` | i | O C21 recebe a `LeituraComposta` com os valores temporais, como no C6. A catraca F5 passa com o registro existente. | `chamados/models.py:2060` `chamados/juizes.py:1531` `chamados/tests/test_e4c_f5_selo_chamada.py:189` |
| 17 | `test_R1_R3_rejulgar_apos_fechar_o_chamado_perde_o_csf_e_preserva_a_pergunta` | iii | A expectativa do E2 exige o par do consumidor. O caso conserva as asserções da segunda lavra e das fotos de setembro. | `ponto/tests/test_csf_turno_sem_marcos.py:311` `ponto/tests/test_csf_turno_sem_marcos.py:406` `ponto/tests/test_csf_turno_sem_marcos.py:451` |
| 18 | `test_RED_4_concorde_provisorio_tambem_protege_a_pergunta_de_setembro` | iii | Atualiza a mesma expectativa do E2. Mantém zero carimbo e igualdade das fotos protegidas. | `ponto/tests/test_csf_turno_sem_marcos.py:235` `ponto/tests/test_csf_turno_sem_marcos.py:406` `ponto/tests/test_csf_turno_sem_marcos.py:441` |
| 19 | `test_RED_4_pergunta_protegida_fica_guardada_com_a_competencia_09` | iii | Atualiza a mesma expectativa do E2. Mantém as comparações da pergunta, das decisões, do TXT e do retrato. | `ponto/tests/test_csf_turno_sem_marcos.py:232` `ponto/tests/test_csf_turno_sem_marcos.py:406` `ponto/tests/test_csf_turno_sem_marcos.py:443` |

### Quem escreve e quem lê

A alteração de produção escreve apenas variáveis locais do C7. Os escritores persistentes abaixo são os que fornecem os insumos lidos pelo C7 e pelos caminhos exercitados no recorte. `chamados/models.py:2057`

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `hoje`, `agora` | A borda avulsa do cartório e a do consumidor derivam o dia do instante. `entrar_no_ato` publica o par no contexto síncrono. `ponto/services/cartorio.py:2163` `chamados/reconciliador.py:1508` `core/relogio_ato.py:21` | Cartório, cluster, fábrica, descarimbo e C7. `ponto/services/cartorio.py:1032` `ponto/services/cluster_espurio.py:188` `chamados/services/fabrica_da_celula.py:167` `chamados/services/relavra_via.py:244` `chamados/models.py:2043` |
| `respondida_em`, `resposta_colab` | As portas de resposta gravam a projeção. `carimbar` também pode preencher o instante se houver texto. `chamados/services/disputa_emissao.py:1539` `chamados/services/disputa_emissao.py:1769` `chamados/models.py:3521` | `composta` lê o instante do ato e o texto da projeção. A projeção temporal corta o par futuro e o C21 lê o par resultante. `chamados/models.py:4712` `chamados/juizes.py:1494` `chamados/juizes.py:1656` |
| `validada_em` | A porta de validação e, quando solicitado, `PerguntaDisputa.carimbar` registram a validação. `chamados/services/validacao.py:164` `chamados/models.py:3529` | `DecisaoPergunta.leitura` reduz os atos. O C7 lê a validação projetada no horizonte. `chamados/models.py:4596` `chamados/models.py:2061` |
| `materializada_em`, `via_resolucao`, `materializada_por_id` | `_escrever_carimbo` atribui o trio e `descarimbar` o limpa. `chamados/models.py:3458` `chamados/models.py:3630` | `composta` e a projeção temporal leem instante e via. E2 e descarimbo leem o instante como guarda de escrita. `chamados/models.py:4712` `chamados/juizes.py:1496` `chamados/reconciliador.py:702` `chamados/services/relavra_via.py:244` |
| `decisoes`, `ato`, `ato_em`, `ato_texto`, `resposta_mantem_validacao` | As portas do ato montam as linhas e `DecisaoPergunta.registrar` as insere. `chamados/services/validacao.py:176` `chamados/models.py:3526` `chamados/models.py:4879` | O C7 carrega `decisoes` em lote. `DecisaoPergunta.leitura` lê as linhas e reduz a sequência. `chamados/models.py:2055` `chamados/models.py:4596` |
| `data_evento`, `conversa` | `_nascer` grava `conversa` e delega a atribuição de `data_evento` a `fio.gravar_dia_do_fato`. `chamados/models.py:3361` `chamados/services/fio.py:952` | O contrato de saída confere o dia gravado. A fábrica seleciona por dia e `conversa=False` antes de pedir descarimbo. `chamados/services/fio.py:1304` `chamados/services/fabrica_da_celula.py:169` |
| `cods`, `rejulgar`, `_adiados_pela_lampada` e contadores de descarte | O cartório publica os códigos, enfileira células e contabiliza o descarte. `ponto/services/cartorio.py:1590` `ponto/services/cartorio.py:1651` `ponto/services/cartorio.py:1185` | O ato lê as filas para a segunda passada. Os REDs conferem ordenação e isolamento entre colaboradores. `ponto/services/cartorio.py:1065` `ponto/services/cartorio.py:1096` `ponto/tests/test_out_do_lote.py:298` |
| `EventoCelula.celula_id`, `colaborador_id`, `data`, `processado_em` | A porta da célula insere o evento. O consumidor marca `processado_em` com o instante do ato. `ponto/portas/celula.py:981` `chamados/reconciliador.py:1582` | O consumidor agrupa os eventos pendentes por colaborador e entrega o lote à fábrica. O teste CSF lê `processado_em` para conferir o mesmo instante. `chamados/reconciliador.py:1515` `chamados/reconciliador.py:1560` `ponto/tests/test_csf_turno_sem_marcos.py:477` |

### Testes sem banco e RED → mutante [nao verificado]

- **43 testes passaram por `unittest`** nos módulos de relógio OS6, Trança, F5 e adesão do cartório. Em extrações AST, passaram os **4** de regressão do C7, **6** das catracas de saída e vitalidade, **2** dos selos B/C e **17** do `out` do lote. Os ensaios de fábrica, segunda passada, cluster, conversa, prontidão e entrega do relógio ao E2 usaram fronteiras dubladas. `chamados/tests/test_os6_relogio_memoria.py:17` `chamados/tests/test_e4b_c4_tranca_memoria.py:25` `chamados/tests/test_e4c_f5_selo_chamada.py:188` `ponto/tests/test_adesao_cartorio_memoria.py:208` `chamados/tests/test_e4b_c4v14_memoria.py:27` `chamados/tests/test_e1_v15e_contrato_de_saida.py:178` `chamados/tests/test_contract_leitores_vitalidade.py:377` `ponto/tests/test_out_do_lote.py:266`
- **C7, RED acrescido ao caso temporal.** A fonte c17 e o mutante que troca `lido._replace(...)` por `SimpleNamespace(respondida_em=..., resposta_colab=...)` falharam na asserção de `LeituraComposta`. O mutante que projeta com `agora=None` devolveu `[1]` no lugar de `[2, 3]`. A c18 passou nas duas asserções. `chamados/tests/test_os6_relogio_memoria.py:77` `chamados/tests/test_os6_relogio_memoria.py:105` `chamados/models.py:2061`
- **Descarimbo, asserção de comportamento.** O mutante que troca `pergunta_viva(p, **relogio)` por `pergunta_viva(p)` falhou pelos dois argumentos ausentes. Na catraca de vitalidade, duplicar a guarda registrada fez aparecer a segunda comparação no mesmo escopo. `chamados/services/relavra_via.py:246` `chamados/tests/test_e4a_relogio_injetado.py:63` `chamados/tests/test_contract_leitores_vitalidade.py:367`
- **Mordidas preservadas.** Os mutantes de Trança falharam ao suprimir a publicação ou a restauração do colaborador. Nos ensaios isolados, retirar o dreno vazou a fila, retirar a ordenação inverteu a segunda passada, contar o fecho incondicionalmente somou uma recusa e retirar `conversa=False` incluiu a conversa. O consumidor simulado sem o par produziu a chamada rejeitada pela expectativa CSF. `chamados/tests/test_e4b_c4_tranca_memoria.py:149` `ponto/tests/test_out_do_lote.py:298` `chamados/tests/test_o261e_f1_codex_v5.py:185` `chamados/tests/test_fechar3_retorno_do_gate.py:219` `chamados/tests/test_e1_v9.py:405` `ponto/tests/test_csf_turno_sem_marcos.py:406`

**[nao verificado]** Suite ORM da pista 3, SQL e custo reais, as três provas CSF completas com persistência, o gravado de setembro e o efeito sobre os seis do retrato. A certificação da suite, dos motivos do RED e dos mutantes fica com o Code e o opus verificador. [nao verificado]

## 29/11 20:29 · sessao a86ebda83677 · E4C-F8 · construtor · origem=Code

**E4C-F8 c1 construída na cópia sobre `7313080f53cf33da22369012f7b03e917d18c0f5`.** O diff tem sete arquivos e **zero `except`**. A execução com PostgreSQL e a certificação ficam com a pista, o Code e o opus. `docs/LEIS.md:147`

### Cura e arquivos tocados

- **U1 — Procedência.** A validação vigente fornece instante e autor da mesma fonte. A devolução faz a procedência recorrer ao carimbo de materialização. A carga de cinco batidas segue em uma consulta no teste. `chamados/models.py:3744`, `ponto/services/procedencia_batida.py:69`, `chamados/tests/test_e4c_f8_matriz.py:39`
- **U2 — Fila de flip.** A janela usa a validação vigente e inclui o instante exato do corte. O motivo técnico continua vindo de `recusa_motivo` e identifica a batida vizinha. `chamados/models.py:3727`, `ponto/services/flip_auto.py:116`
- **U6 — Resolver dia.** O calendário seleciona pelo texto corrente, carrega as decisões em lote e exige C21 e C6 no mesmo `agora`. Uma resposta futura, compensada ou só de brancos deixa a porta disponível quando o dia pede decisão. `chamados/juizes.py:1687`, `colaboradores/services/calendario.py:495`, `chamados/tests/test_e4c_f8_matriz.py:108`
- **Selos.** A matriz está em `chamados/tests/test_e4c_f8_matriz.py:39`. A cobertura de RECUSA, REABERTURA e nova resposta no FIO-DUP-C8 está em `ponto/tests/test_fechar3_troca_escala_gate.py:360`.

O padrão é **Parallel Change / Expand-Contract** na migração dos leitores, com **Single Writer Principle** na sequência e **Clock Injection** no calendário. `docs/GLOSSARIO.md:12`, `docs/GLOSSARIO.md:19`, `docs/GLOSSARIO.md:20`, `docs/PLANO-PADROES.md:88`

### RED → mutante

| Caso | Mutante que a asserção deve derrubar |
|---|---|
| **U1** | Voltar à coluna, pegar o autor legado quando vence a linha real, ignorar a devolução, fazer a resposta sintética limpar V ou consultar por batida. `chamados/tests/test_e4c_f8_matriz.py:39` |
| **U2** | Voltar ao carimbo da coluna, aceitar mera presença de V, trocar `>=` por `>` ou exigir que o motivo venha de um ato RECUSA. `chamados/tests/test_e4c_f8_matriz.py:66` |
| **U6** | Restaurar o pré-filtro pelo carimbo, usar apenas C6, usar o relógio corrente no lugar de `agora` ou tirar o `prefetch_related('decisoes')`. O selo compara a mesma janela com uma e cinco perguntas carimbadas. `chamados/tests/test_e4c_f8_matriz.py:108`, `chamados/tests/test_e4c_f8_matriz.py:120` |
| **U3/U7/U8** | Ignorar o passivo, tomar texto isolado como resposta ou usar o instante residual da coluna depois da compensação. A resposta posterior volta a contar. `ponto/tests/test_fechar3_troca_escala_gate.py:342`, `ponto/tests/test_fechar3_troca_escala_gate.py:360`, `chamados/tests/test_e4c_f8_matriz.py:143` |
| **U4** | Pular o ramo da via duplicata ou eleger o sobrevivente pela ordem do laço. `ponto/tests/test_fechar3_troca_escala_gate.py:303`, `ponto/tests/test_fechar3_troca_escala_gate.py:325` |
| **U5/U9** | Usar texto histórico, obter outro instante para o SILÊNCIO, incluir conversa ou retirar a confirmação de C6 sob trava. `chamados/tests/test_e4c_f8_matriz.py:162`, `chamados/tests/test_e1_v10.py:220`, `chamados/tests/test_f5_v5_guarda_sob_trava.py:326` |

U3/U4/U5/U7/U8/U9 são provas de conservação das regras já presentes no SHA. Os REDs da base reproduzidos em memória são U1, U2 e U6. `ponto/services/cartorio.py:1690`, `ponto/services/veredito_celula.py:189`, `colaboradores/services/ficha.py:166`, `folha/previa.py:139`, `ponto/services/dia_do_colab.py:64`

### Escritores e leitores dos campos

| Campos | Quem escreve e quem lê |
|---|---|
| `DecisaoPergunta.pergunta_id`, `pk`, `ato`, `ato_em`, `ato_por`, `ato_texto`, `resposta_mantem_validacao` | `registrar` insere. A face SQL lê vínculo, ordem, autoria e compensações para U1/U2. `leitura` e `composta` alimentam U6. `chamados/models.py:4859`, `chamados/models.py:3744`, `chamados/models.py:4580`, `chamados/models.py:4692` |
| `validada_em`, `validada_por` | Validação e `carimbar` escrevem. Resposta humana e devoluções limpam. A face SQL usa o par legado quando vigente. `chamados/services/validacao.py:164`, `chamados/models.py:3487`, `chamados/services/disputa_emissao.py:1544`, `chamados/services/validacao.py:310`, `chamados/services/validacao.py:388`, `chamados/models.py:3762` |
| `respondida_em`, `resposta_colab` | Resposta humana, automática e pela trilha escrevem. A síntese usa o instante legado quando falta linha. U6 usa o instante composto e o texto corrente. `chamados/services/disputa_emissao.py:1532`, `chamados/services/disputa_emissao.py:1762`, `chamados/services/disputa_emissao.py:1798`, `chamados/models.py:4545`, `colaboradores/services/calendario.py:509` |
| `materializada_em`, `materializada_por`, `via_resolucao`, `recusa_motivo` | Carimbo e descarimbo escrevem o trio. As portas de resposta, materialização, duplicata e recusa escrevem o motivo. U1 lê o par de materialização, U2 lê via e motivo, e C6 lê instante e via. `chamados/models.py:3419`, `chamados/models.py:3570`, `chamados/models.py:3673`, `chamados/services/disputa_emissao.py:1561`, `chamados/services/materializacao.py:1482`, `chamados/services/materializacao.py:1800`, `chamados/services/fio.py:1755`, `chamados/services/validacao.py:1016`, `ponto/services/procedencia_batida.py:73`, `ponto/services/flip_auto.py:129`, `chamados/juizes.py:1489` |
| Identidades e dados de exibição | `_nascer` grava disputa, dia e vínculos da pergunta que o calendário carrega. O registro de batida escreve origem, colaborador, instante e tipo. A materialização vincula `pergunta_origem`, e o flip grava alterações de tipo. A administração grava `username`, `first_name` e `last_name`, que U1 usa para exibir o autor. `chamados/models.py:3129`, `colaboradores/services/calendario.py:505`, `ponto/registro_batida.py:170`, `chamados/services/materializacao.py:1659`, `ponto/services/flip_batida.py:46`, `ponto/services/procedencia_batida.py:63`, `ponto/services/flip_auto.py:135`, `core/views_usuarios.py:291`, `core/views_usuarios.py:335` |

**Rodado sem banco.** Passaram 35 testes da catraca do turno e 20 do recorte C6. Os ensaios em memória reproduziram as falhas de U1/U2/U6 na base, passaram com a cura e derrubaram os mutantes de autoria, compensação, corte, motivo, relógio, C21 e carga por pergunta. Os sete arquivos compilaram em memória e `git diff --check` passou. `core/tests/test_medida_turno_do_par.py:30`, `chamados/tests/test_e3_r3_c6_sem_banco.py:3`, `chamados/tests/test_e4c_f8_matriz.py:39`

**Pista [nao verificado].** Ficam a matriz Django, os selos da procedência e do calendário, os casos FIO-DUP/C8 e os controles de SILÊNCIO sob trava. O Python local parou na importação de `django.contrib` para a matriz. O recorte auxiliar também teve dois erros de importação, em `django.urls` e `django.db`. Custo SQL real, suíte inteira, dados de produção e impacto por competência **[nao verificado]**. `chamados/tests/test_e4c_f8_matriz.py:5`, `ponto/tests/test_procedencia_batida.py:117`, `colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:51`, `ponto/tests/test_fechar3_troca_escala_gate.py:303`, `chamados/tests/test_f5_v5_guarda_sob_trava.py:326`, `chamados/tests/test_e3_r3_c11_sem_banco.py:230`, `chamados/tests/test_e4c_f6f7_c7_sem_banco.py:76`

## 29/11 20:29 · sessao 234197b6829a · - · - · origem=Ronald (tmux)

Os sete `ValueError` vêm de fixtures antigas diante do relógio da L-128. O cartório exige que `hoje` seja o dia civil de `agora`. A fixture compartilhada corrige os três casos de prontidão. Os demais passam a fornecer o instante correspondente ao dia já declarado. `docs/PLANO-PADROES.md:97` `ponto/services/cartorio.py:1032` `folha/tests/_celulas.py:18` `chamados/tests/test_fabrica_por_evento.py:67` `ponto/tests/test_out_do_lote.py:290` `chamados/tests/test_o261e_f1_codex_v5.py:179`

Sem banco, passaram os 17 casos de `out` do lote, os cinco de tranca e os ensaios de fábrica, segunda passada, cluster, conversa e descarimbo. Os mutantes correspondentes falharam pelas asserções de comportamento. `ponto/tests/test_out_do_lote.py:298` `chamados/tests/test_e4b_c4_tranca_memoria.py:148` `chamados/tests/test_fabrica_por_evento.py:69` `chamados/tests/test_o261e_f1_codex_v5.py:185` `chamados/tests/test_fechar3_retorno_do_gate.py:219` `chamados/tests/test_e1_v9.py:405` `chamados/tests/test_e4a_relogio_injetado.py:63`

A fixture de prontidão levou o par consistente ao corpo real do cartório com o dia padrão e com um dia explícito. A fonte c17 reproduziu o `ValueError`. As três invariantes de prontidão passaram com grade dublada. Suite ORM e produção da grade **[nao verificado]**. `folha/tests/_celulas.py:24` `ponto/services/cartorio.py:1032` `folha/export.py:1219`

## 29/11 20:29 · sessao d6104d2f1753 · - · - · origem=Ronald (tmux)

Confirmei as causas das seis falhas atribuídas. A âncora de nascimento e a expectativa do relógio eram registros deslocados. O C7 precisava conservar a leitura composta até o C21. A comparação de `materializada_em` protege o carimbo já gravado e foi registrada com limite de uma ocorrência. `chamados/tests/test_e1_v15e_contrato_de_saida.py:191` `chamados/tests/test_e4a_relogio_injetado.py:51` `chamados/models.py:2060` `chamados/tests/test_contract_leitores_vitalidade.py:300`

Sem banco, passaram os 17 testes F5 e relógio, os cinco da catraca de saída e os dois selos B/C extraídos por AST. Os mutantes B/C acusaram apenas os respectivos leitores. O mutante que retirou o horizonte do descarimbo falhou na expectativa da chamada ao C6. A catraca de vitalidade acusou tanto a duplicação da guarda quanto outro campo cru no mesmo escopo. `chamados/tests/test_e4c_f5_selo_chamada.py:189` `chamados/tests/test_os6_relogio_memoria.py:17` `chamados/tests/test_e1_v15e_contrato_de_saida.py:178` `chamados/tests/test_e4c_f5_voltaB_sitios.py:29` `chamados/tests/test_e4c_f5_voltaC_sitios.py:25` `chamados/tests/test_e4a_relogio_injetado.py:51` `chamados/tests/test_contract_leitores_vitalidade.py:340`

Execução ORM da pista e custo SQL **[nao verificado]**.

## 29/11 20:29 · sessao 5b4275af41db · PISTA3-CHROMIUM-SAI · verificador · origem=Code

## BLOQUEIA

- **O filho controlado já fabrica o aceite no cenário `normal`.** O teste fornece HTML vazio e exige o JSON verde. O filho monta o contexto, o `Page.frameNavigated`, o `pronto: true`, a largura `1366` e a resposta de `Page.navigate` com o mesmo loader. Em memória, o lançador da cópia aceitou esse JSON. Aceitou também quando mudei apenas a URL do `frameNavigated` para `about:blank`, mantendo o pedido de navegação para `p.html`. O leitor do evento confere sessão e frame e guarda o loader. A URL do evento fica sem leitura. [teste:19](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:19) · [filho:47](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:47) · [filho:62](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:62) · [filho:138](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:138) · [lançador:78](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:78)
- **A ordem dos eventos permite cruzar contexto e documento.** O lançador guarda `contextoPrincipal` e `loaderAtual` separadamente. Em memória, entreguei o contexto do documento concorrente, o `frameNavigated` com o loader autorizado e, em seguida, o binding do contexto concorrente. O lançador publicou `pronto: true` e largura `999`. Na recarga, também publicou `999` quando o `frameNavigated` da recarga chegou seguido pelo binding do contexto inicial, antes do novo contexto. Os REDs de segundo documento entregam frame e contexto juntos, nessa ordem, e deixam esse cruzamento passar. [lançador:80](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:80) · [lançador:88](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:88) · [lançador:110](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:110) · [filho:47](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:47) · [filho:77](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:77)
- **A recarga combina dois pedidos sem conferir se são o mesmo.** `Network.requestWillBeSent` fixa o loader do primeiro GET elegível. Uma pausa `Fetch` com conteúdo, na mesma rota e frame, arma `recargaSolicitada` antes da resposta de `Fetch.fulfillRequest`. Em memória, o evento `Network` do pedido A e a pausa `Fetch` do pedido B, com identificadores divergentes, liberaram o veredito `999` do loader A. O RED do segundo GET cobre a sobrescrita do loader. A correlação entre os dois pedidos fica sem selo. [lançador:83](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:83) · [lançador:115](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:115) · [lançador:133](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:133) · [lançador:146](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:146) · [teste:82](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:82)

### Quem escreve e quem lê

| Campo ou evento | Quem escreve | Quem lê |
|---|---|---|
| `loaderId` | O processo CDP fornece o valor na resposta de `Page.navigate`, em `Page.frameNavigated` e em `Network.requestWillBeSent`. No teste, o filho escreve os três. [filho:47](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:47) · [filho:55](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:55) · [filho:150](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:150) | O lançador grava `loaderAtual` e `loaderRecarga` a partir dos eventos. `leBinding` lê os dois e o loader da resposta de navegação antes de atualizar `ultima`. [lançador:80](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:80) · [lançador:110](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:110) |
| `Page.frameNavigated` | O processo CDP envia o evento pelo fd 4. Na fixture, `documento()` monta o quadro e `envia()` escreve no pipe. [filho:25](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:25) · [filho:47](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:47) | O leitor do fd 4 filtra `sessionId` e `frame.id` e copia `frame.loaderId`. [lançador:67](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:67) · [lançador:78](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:78) |
| `pronto` | A sonda do feriado escreve `false` durante a medição e `true` ao encerrá-la, inclusive por erro. A da ausência escreve `!dados.post`. O filho escreve ambos os valores nos cenários controlados. [feriado:44](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:44) · [feriado:141](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:141) · [feriado:516](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:516) · [ausência:35](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) · [filho:7](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:7) · [filho:78](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:78) | O lançador usa `=== true` para concluir e também lê o campo no timeout e no diagnóstico. Os testes Python exigem `True` e conferem o resultado separadamente. [lançador:118](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:118) · [lançador:175](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:175) · [lançador:195](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:195) · [feriado:527](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [ausência:175](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_ausencia_efeito.py:175) · [ausência:184](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_ausencia_efeito.py:184) |
| `larguraViewport` | A sonda do feriado escreve `window.innerWidth`. O filho fornece `1366` ou `999`, inclusive na medição parcial. [feriado:254](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:254) · [feriado:275](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:275) · [feriado:355](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:355) · [filho:7](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:7) · [filho:19](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:19) · [filho:78](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:78) | O lançador repassa o campo no JSON aceito. O verificador do feriado compara com a largura esperada. Os REDs do lançador comparam o JSON final e o parcial. [lançador:118](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:118) · [lançador:193](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:193) · [feriado:535](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:535) · [feriado:759](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:759) · [teste:70](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:70) · [teste:85](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:85) |

## FILA

- **Certificação da c3.** Rodei os contrafactuais em memória, com transporte simulado e sem gravar arquivos. Execução em Node nativo, ordem dos eventos no Chromium real, recorte `core`, verde na pista3 e causa da saída original **[nao verificado]**. Hash e merge-base também **[nao verificado]**, pois a cópia aberta veio sem `.git`. [entrada do teste:19](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:19) · [critério da obra:2702](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/docs/BACKLOG.md:2702)
- **Inventário do anexo.** `r.md` lista três arquivos tocados. O diff fornecido inclui um quarto, `test_smoke_clique_feriado_vira_trabalho.py`, com a mudança no verificador e seus testes. [feriado:527](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [feriado:801](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:801)

## SEM ACHADO

- **Os REDs mordem os mutantes declarados.** Confirmei em memória que retirar `.end()` deixa o filho à espera de EOF, resolver só por `id` publica `DevTools: resposta alheia`, retirar a igualdade dos loaders publica `999` tanto no final quanto no parcial, e retirar `loaderRecarga === undefined` deixa o segundo GET publicar `999`. [teste:28](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:28) · [teste:58](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:58) · [teste:67](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:67) · [teste:70](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:70) · [teste:82](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:82)
- **Segundo juiz, segundo escritor fora da porta e relógio.** `confere_medidas` substitui o método anterior e os novos testes chamam essa mesma função. A atribuição de uma medição a `ultima` passa por `leBinding`. As leituras novas de `performance.now()` calculam a idade dos comandos para o diagnóstico. O `pronto` do feriado marca término, inclusive com erro, e o Python julga o resultado pelo `motivo` e pelas medidas. [feriado:527](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [feriado:796](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:796) · [feriado:807](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:807) · [lançador:54](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:54) · [lançador:110](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:110) · [lançador:125](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:125)
- **`except` novo: zero.** O diff troca o `.catch` de `Fetch` por um `.catch` partilhado com o binding. No encerramento, a ordem escrita é armar a trava, emitir o diagnóstico, sinalizar o filho e fechar o fd 3. [lançador:98](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:98) · [lançador:202](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:202) · [feriado:801](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:801)

## 29/11 20:28 · sessao 209adf21dac4 · - · - · origem=Ronald (tmux)

## BLOQUEIA

- **O filho controlado já fabrica o aceite, sem abrir uma página.** O teste passa o executável da fixture ao lançador. A fixture escreve no fd 4 a resposta de `Page.navigate`, o `Page.frameNavigated`, o contexto principal e o `smokeRegistra` com `pronto: true` e largura `1366`. O lançador compara valores vindos desse mesmo filho e publica o JSON que o Python espera. No V8 com pipe simulado, alterei em memória apenas a URL enviada em `Page.navigate`. **Os 10 cenários conservaram as mesmas saídas.** A fixture lê o comando, mas usa sua própria URL fixa. `app/core/tests/test_smoke_feriado_chromium.py:19`, `app/core/tests/test_smoke_feriado_chromium.py:89`, `app/core/tests/smoke_feriado_chromium_controlado.js:7`, `app/core/tests/smoke_feriado_chromium_controlado.js:62`, `app/core/tests/smoke_feriado_chromium_controlado.js:126`, `app/core/tests/smoke_feriado_chromium.js:110`, `app/core/tests/smoke_feriado_chromium.js:184`.
- **A recarga cruza dois sinais sem confirmar que vêm do mesmo pedido.** O primeiro `Network.requestWillBeSent` elegível fixa `loaderRecarga`. Qualquer pausa de GET elegível na mesma rota pode ligar `recargaSolicitada`, antes da resposta ao `Fetch.fulfillRequest`. O aceite combina a flag com o loader fixado, sem cruzar os identificadores dos pedidos. O RED atual envia pedido e pausa juntos para cada GET. `app/core/tests/smoke_feriado_chromium.js:83`, `app/core/tests/smoke_feriado_chromium.js:115`, `app/core/tests/smoke_feriado_chromium.js:133`, `app/core/tests/smoke_feriado_chromium_controlado.js:89`, `app/core/tests/test_smoke_feriado_chromium.py:82`.
- **O diff anexado inclui alterações de produto presentes na cópia.** Entre elas, a foto da reversão volta a ser escrita antes da transação e das travas, e a reversão passa da releitura sob trava ao re-chaveamento sem conferir se a ida gravou a linha ou se o dia ainda é o da ida. A mudança de auditoria também duplica a derivação do IP que já existe em `core.observ`. A relação do hash com `main` está [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:234`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:368`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:500`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:522`, `app/core/auditoria.py:17`, `app/core/observ.py:35`, `CLAUDE.md:37`.
- **A certificação da c3 no ambiente real segue aberta.** Node nativo, Chromium real e recorte `core` da c3 [nao verificado]. A checagem em memória exercitou o lançador e a fixture com transporte simulado. `app/core/tests/test_smoke_feriado_chromium.py:19`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:598`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `CLAUDE.md:28`.

| Campo ou evento | Quem escreve | Quem lê |
|---|---|---|
| `loaderId` | O protocolo CDP fornece `result.loaderId` de `Page.navigate`, `frame.loaderId` do evento e `params.loaderId` do pedido. No ensaio, a fixture escreve os três. `app/core/tests/smoke_feriado_chromium_controlado.js:47`, `app/core/tests/smoke_feriado_chromium_controlado.js:55`, `app/core/tests/smoke_feriado_chromium_controlado.js:150`. | O lançador grava `loaderAtual` e `loaderRecarga`. `leBinding` captura o primeiro e o compara com a resposta de `Page.navigate` ou com o loader da recarga, antes de atualizar `ultima`. `app/core/tests/smoke_feriado_chromium.js:80`, `app/core/tests/smoke_feriado_chromium.js:114`, `app/core/tests/smoke_feriado_chromium.js:184`. |
| `Page.frameNavigated` | CDP no caminho Chromium. A fixture monta e emite `sessionId`, `frame.id`, `loaderId` e `url` no caminho controlado. `app/core/tests/smoke_feriado_chromium.js:20`, `app/core/tests/smoke_feriado_chromium_controlado.js:25`, `app/core/tests/smoke_feriado_chromium_controlado.js:47`. | O lançador filtra sessão e frame, então lê `frame.loaderId`. `frame.url` fica fora do aceite. O contexto principal vem de um evento separado e é associado pelo frame. `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:88`, `app/core/tests/smoke_feriado_chromium.js:110`. |
| `pronto` | A sonda do feriado escreve `false` durante a medição e `true` ao terminar, inclusive com falha. A sondagem antecipada de console também pode publicar `true`. A ausência escreve `!dados.post`. A fixture escreve ambos os valores. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:42`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:141`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:516`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `app/core/tests/smoke_feriado_chromium_controlado.js:7`, `app/core/tests/smoke_feriado_chromium_controlado.js:77`. | O lançador lê `pronto` para encerrar, vetar a conclusão inicial quando há recarga e gerar diagnóstico. Os verificadores Python exigem `True` e conferem motivo e medidas. `app/core/tests/smoke_feriado_chromium.js:118`, `app/core/tests/smoke_feriado_chromium.js:175`, `app/core/tests/smoke_feriado_chromium.js:195`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:182`. |
| `larguraViewport` | A sonda do feriado escreve `window.innerWidth` em três pontos. A fixture escreve `1366` e `999`. A sonda de ausência só recebe a largura de emulação pelo chamador e não publica o campo. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:254`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:275`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:355`, `app/core/tests/smoke_feriado_chromium_controlado.js:7`, `app/core/tests/smoke_feriado_chromium_controlado.js:19`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`. | O lançador repassa no JSON. O Python do feriado compara com a largura esperada. O teste do pipe compara o JSON final e a largura parcial. `app/core/tests/smoke_feriado_chromium.js:118`, `app/core/tests/smoke_feriado_chromium.js:193`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:535`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:759`, `app/core/tests/test_smoke_feriado_chromium.py:70`, `app/core/tests/test_smoke_feriado_chromium.py:85`. |

## FILA

- Identificar o evento ou valor que deixou a c2 em “carregando o documento” no Chromium real [nao verificado]. O RED parcial da c3 encerra por erro Fetch injetado. O caminho de diagnóstico de 30 s fica fora desse teste, cujo teto é 10 s. `app/core/tests/smoke_feriado_chromium_controlado.js:130`, `app/core/tests/test_smoke_feriado_chromium.py:19`, `app/core/tests/test_smoke_feriado_chromium.py:70`, `app/core/tests/smoke_feriado_chromium.js:174`.

## SEM ACHADO

- **Os REDs mordem as guardas que exercitam.** No modelo, retirar a comparação de loader publica `999` no aceite final e na medição parcial. Retirar a trava do primeiro GET permite que o segundo publique `999`. Retirar o veto ao `pronto` inicial também publica `999` na recarga. `app/core/tests/smoke_feriado_chromium.js:83`, `app/core/tests/smoke_feriado_chromium.js:116`, `app/core/tests/test_smoke_feriado_chromium.py:64`, `app/core/tests/test_smoke_feriado_chromium.py:67`, `app/core/tests/test_smoke_feriado_chromium.py:70`, `app/core/tests/test_smoke_feriado_chromium.py:79`, `app/core/tests/test_smoke_feriado_chromium.py:82`.
- No mesmo modelo, resolver resposta só por `id` publica `DevTools: resposta alheia`. Retirar o filtro de sessão dos eventos ou a igualdade de contexto publica `999`. Retirar o código de saída `1` deixa passar a saída prematura com código `0`. Retirar `.end()` deixa o filho sem EOF e sem saída após o sinal. `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:73`, `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:111`, `app/core/tests/smoke_feriado_chromium.js:202`, `app/core/tests/test_smoke_feriado_chromium.py:28`, `app/core/tests/test_smoke_feriado_chromium.py:47`.
- **No recorte do smoke**, o lançador decide quando publicar e o Python julga o resultado. `pronto` indica fim da sonda, inclusive com erro. `motivo` e as medidas determinam o aceite. A largura vem da mesma propriedade do navegador nos três pontos. `performance.now()` fica na borda do pipe e mede só a idade dos comandos pendentes. **Zero `except` novos no diff.** O `.catch` reaproveitado agora cobre também o binding e opera com ou sem recarga. `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:98`, `app/core/tests/smoke_feriado_chromium.js:125`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:254`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:275`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:355`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:516`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527`.

## 29/11 20:25 · sessao 73190b430f87 · - · - · origem=Ronald (tmux)

As cinco falhas examinadas são **(iii)**, fixtures ou expectativas anteriores ao contrato de Clock Injection, L-128. `docs/PLANO-PADROES.md:97`

- Os três casos CSF compartilham a expectativa em `ponto/tests/test_csf_turno_sem_marcos.py:406`. Atualizar a chamada esperada para exigir `self.colab`, `hoje` e `agora`. O consumidor deriva o dia de seu instante e entrega o par ao E2. As provas de zero carimbo, integridade de setembro e segunda lavra permanecem. `chamados/reconciliador.py:1508` `chamados/reconciliador.py:1538` `ponto/tests/test_csf_turno_sem_marcos.py:385` `ponto/tests/test_csf_turno_sem_marcos.py:441`
- O dublê de `desfazer_carimbo_sem_lastro` deve receber `agora`, além de `hoje`, e preservar a comparação da lista exata de perguntas de fato. A fixture já possui um par coerente. `chamados/tests/test_e1_v9.py:39` `chamados/tests/test_e1_v9.py:392` `chamados/services/fabrica_da_celula.py:169`
- Na Trança, injetar `_tz.localdate` na extração AST, usar `hoje=T.AGORA.date()` e isolar a importação da justificativa. A execução com esses ajustes aplicados somente em memória passou 5/5 sem banco. O mutante `sem_publicar_colab` falhou ao entregar `None` ao observador. O mutante `sem_restaurar_colab` falhou ao deixar o colaborador interno instalado. `chamados/tests/test_e4b_c4_tranca_memoria.py:124` `chamados/tests/test_e4b_c4_tranca_memoria.py:156` `chamados/tests/test_e4b_classe_e_memoria.py:24` `ponto/services/cartorio.py:1025`

Para o teste adicional do cluster, a borda simulada já congela 20/10 e pode fornecer o par civil em vez de usar o dia do fato, 15/10. A asserção de contagem 0/1 segue intacta. `chamados/tests/test_fechar3_retorno_do_gate.py:28` `chamados/tests/test_fechar3_retorno_do_gate.py:47` `chamados/tests/test_fechar3_retorno_do_gate.py:205` `ponto/services/cluster_espurio.py:176`

**[nao verificado]** Casos ORM e dados de produção.

## 29/11 20:23 · sessao 448824a057cc · PISTA3-CHROMIUM-SAI · construtor · origem=Code

A c3 vincula `pronto` e `larguraViewport` ao `loaderId` da navegação do smoke. O lançador compara o loader de `Page.frameNavigated` com o devolvido por `Page.navigate`. Na recarga, fixa o loader do primeiro GET de documento na rota esperada. A comparação ocorre antes de atualizar a medição parcial ou publicar o veredito. [Filtro do documento](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:78) · [Aceite da medição](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:110)

**Regressão da c2.** A c2 condicionava o aceite a um quadro `smokeDocumento` com `location.href` exato, emitido por um script de início de documento. O filho controlado fabricava esse quadro com a URL esperada. A c3 usa os eventos de navegação CDP no lugar desse quadro. O anexo registra a parada em “carregando o documento”, mas o evento ou valor exato que divergiu no Chromium real está **[nao verificado]**. [Quadro legado na fixture](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:47) · [Configuração CDP da c3](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:157)

**Timeout de 10 s.** A c1 usava `createReadStream` no fd 3 do filho e o lançador mandava `SIGTERM` com o escritor ainda aberto. Reproduzi localmente o mecanismo em `libuv`: com uma leitura pendente, o encerramento ficou bloqueado até o EOF. A c3 encerra a escrita no fd 3 após o sinal. O teste exige o EOF, um único JSON e os dois Fetch ainda pendentes no diagnóstico de saída. A reprodução no processo Node original da c1 está **[nao verificado]**. `5f1dcda21:app/core/tests/smoke_feriado_chromium_controlado.js:27` · `5f1dcda21:app/core/tests/smoke_feriado_chromium.js:152` · [Fechamento do pipe](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:202) · [Teste com teto de 10 s](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:19)

### RED → mutante

Os contrafactuais abaixo foram exercitados em V8 com transporte simulado. Os quatro testes novos e o RED de encerramento reforçado também falharam contra o lançador da c2 nesse modelo. A execução local do teste Python parou em `FileNotFoundError: node`. Node nativo, Chromium real e o recorte `core` da c3 ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [Entrada do teste](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:19) [nao verificado]

| RED | Mutante e efeito observado no modelo |
|---|---|
| [Fetch pendente no encerramento](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:28) | Remover `navegador.stdio[3].end()`. O filho recebe o sinal e fica à espera do EOF. |
| [Resposta de outra sessão](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:58) | Resolver a pendência só por `id`. A resposta alheia vence e publica `DevTools: resposta alheia`. |
| [Segundo documento publica `pronto`](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:67) | Remover a comparação dos loaders. O segundo documento publica largura `999`. |
| [Segundo documento altera a largura parcial](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:70) | Remover a mesma comparação. A medição com `pronto: false` sai com `999`, em vez de `1366`. |
| [Segundo GET na URL da recarga](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:82) | Remover `loaderRecarga === undefined`. O segundo GET troca o loader autorizado e publica `999`. |

Os mutantes dos selos existentes do lançador também falharam no modelo. Foram retirados, individualmente, o código de saída `1` antes de `pronto`, o filtro de sessão dos eventos, a igualdade do contexto, a comparação do loader e o veto ao `pronto` inicial quando há recarga. [Selos existentes](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:47) · [Selo da recarga](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:79)

### Escrita e leitura do protocolo

| Campos | Escritor → leitor |
|---|---|
| `executavel`, `caminho`, `largura`, arquivo de `respostas`, `urlRecarga` | Os chamadores Python montam o `argv` e o JSON. O lançador lê para abrir o Chromium, emular a viewport e servir as rotas locais. [Feriado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:598) · [Ausência](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:148) · [Leitura](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:10) |
| `id`, `method`, `params`, `sessionId`, `result`, `error.message` | `comando` escreve no fd 3. Chromium ou fixture devolve o quadro no fd 4. O lançador cruza `id` e `sessionId` para resolver ou rejeitar a pendência. [Envio](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:125) · [Recepção](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:67) |
| `targetId`, `frameTree.frame.id`, `frame.loaderId`, `loaderId`, `errorText`, `context.id`, `auxData`, `executionContextId`, `name`, `payload` | CDP fornece identidade, contexto e envelope do binding. O lançador registra sessão, frame, loader e contexto principal. `leBinding` filtra e lê o payload da sonda. [Configuração e navegação](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:157) · [Eventos e binding](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:78) |
| `requestId`, `request.url`, `request.method`, `type`, `resourceType`, `frameId`, `responseCode`, `responseHeaders`, `body`, `errorReason` | CDP entrega pedido e pausa. O lançador fixa o loader da recarga pelo pedido e responde à pausa com conteúdo, 404 ou bloqueio. [Pedido da recarga](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:83) · [Resposta Fetch](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:133) |
| `pronto`, `etapa`, `motivo`, `errosConsole`, `larguraViewport` e demais medidas | As sondas escrevem o JSON. O lançador mantém `ultima`, usa `pronto` e `inicio` para decidir o fim e escreve o veredito no stdout. Os testes Python conferem as medidas, incluindo o efeito, os chips e o painel na ausência. [Sonda do feriado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:139) · [Verificador do feriado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [Sonda da ausência](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) · [Leitura da ausência](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:165) | [nao verificado]
| `evento`, `etapa`, `motivo`, `codigo`, `sinal`, `pendentes[].{id,method,idadeMs}` | O lançador escreve `smoke-cdp` no stderr. O RED de encerramento lê a ordem, o motivo e os comandos pendentes. [Diagnóstico](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:49) · [Asserções](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:35) |

**Arquivos tocados:** [lançador](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:1), [filho CDP controlado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:1) e [testes Python](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:1). Contagem do diff: **0 `except` novos e 0 `catch` adicionais**. [Tratador reaproveitado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:98) [nao verificado]

## 29/11 20:17 · sessao 7cc41d0e20ac · CLASSE-D-NA-FRENTE-DA-E4D · construtor · origem=Code

A sonda de 29/11 registrou **23 dias-colaborador em `d`**, 22 da `emp2` e 1 da `emp4`, todos `sem_porta`, `oper` e `semC5`. **(i) ESTRUTURA: 0 casos demonstrados. (ii) CADASTRO/BATIDA: 11 chaves têm diagnóstico anterior de CADASTRO no `RELATO`, 10 de `col97` e 1 de `col327`.** A sonda das 20h não confirma o dono dessas 11, e a classificação dos outros 12 dias é [nao verificado]. `residual/r.md:7–8,11–39` (saída de `sonda.py` no anexo) · [RELATO.md:16225](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/docs/RELATO.md:16225)

- **O que `d` mede.** A Folha fornece os dias retidos e a tarefa publica a rota. Depois de consultar os destinos que conhece, o vigia registra `d` quando há célula, falta pergunta viva, a pessoa consta da lista e a data está ausente. `dias_na_lista` só projeta assinaturas datadas, e o ramo `d` não consulta o E6. O marcador `semC5` também não determina o dono. [vigia_fio.py:569](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/services/vigia_fio.py:569) · [vigia_fio.py:630](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/services/vigia_fio.py:630) · [vigia_fio.py:654](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/services/vigia_fio.py:654) · [cadastro_realidade.py:1249](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/escala/services/cadastro_realidade.py:1249)
- **Os 11 casos com diagnóstico anterior.** Para `col97`, o E6 classifica falta de vínculo no dia como CADASTRO e o Retrato tem destino para o painel de vínculo. Para `col327`, o corte de parcial sem período atribui o acerto ao admin e o Retrato tem destino para a lista de ausências filtrada pelo dia. Esses destinos existem no código fora da projeção que o vigia usa. Nos 23 dias da rodada, o protesto, o produtor datado, os insumos do E6 e a publicação efetiva desses destinos são [nao verificado]. [e6_oraculo.py:98](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/ponto/management/commands/e6_oraculo.py:98) · [CORTES.md:462](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/docs/CORTES.md:462) · [portas_retencao.py:33](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/folha/portas_retencao.py:33) · [portas_retencao.py:148](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/folha/portas_retencao.py:148)

**Entrega:** 0 arquivos tocados, 0 `except` novos e 0 campos lidos ou gravados por diff. A cópia está limpa no hash solicitado. Sem caso estrutural demonstrado, a L-099 não fundamenta uma cura nesta volta. **RED → mutante:** sem regra nova para apagar. O padrão observado é **lâmpada**: o cartório lavra o veredito, C5 lê `CelulaDia.veredito` e publica `data` e `dono_do_dia` por dia, e `ListaDoAdmin` lê a projeção da lista. [LEIS.md:122](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/docs/LEIS.md:122) · [GLOSSARIO.md:13](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/docs/GLOSSARIO.md:13) · [cartorio.py:1320](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/ponto/services/cartorio.py:1320) · [cadastro_realidade.py:168](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/escala/services/cadastro_realidade.py:168) · [cadastro_realidade.py:241](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/escala/services/cadastro_realidade.py:241) · [vigia_fio.py:185](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/services/vigia_fio.py:185)

**Sem banco:** passaram 19 testes existentes de C11 e da tarefa do dia e 11 verificações sintéticas em memória do censo, do E6 e dos destinos do Retrato. A classificação atual dos 23 e a certificação pelo Code e pelo Opus ficam [nao verificado]. [test_e3_r3_c5_sem_banco.py:153](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/test_e3_r3_c5_sem_banco.py:153) · [test_e3_r3_c6_sem_banco.py:278](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/test_e3_r3_c6_sem_banco.py:278) · [test_e3_portas_v6_sem_banco.py:15](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/test_e3_portas_v6_sem_banco.py:15) · [test_e3_c8b_sem_banco.py:163](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/test_e3_c8b_sem_banco.py:163) · [e4_apoio.py:8](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/e4_apoio.py:8) [nao verificado]

## 29/11 20:14 · sessao 39e3424db71b · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei a c17 na cópia de `0e23e0f5777b4ff73b5f0c9d5c13bd4ad5a350ef`. O par `hoje` e `agora` acompanha o julgamento, a fábrica, o fecho e os receivers síncronos. O E2 e o gate aplicam o horizonte desde a seleção. A compensação F5 volta a ler o relógio sob a trava. O diff tem **zero `except` novos**. A certificação fica com o Code e o opus verificador. `core/relogio_ato.py:10` `ponto/services/cartorio.py:993` `chamados/reconciliador.py:629` `chamados/models.py:354` `chamados/models.py:1743` `chamados/signals.py:114`

### Os 16 vermelhos

| # | Teste | Classificação e cura | [nao verificado]
|---|---|---|
| 1 | `test_R6_fecho_ordinario_com_destino_direto_e_relavra_s2` | **(iii)** A fixture passa pelo escritor real de Pauta e vincula o autor de sistema ao TI, como já fazia o cenário de setembro. Permanecem as asserções de fecho ordinário, segunda lavra e S2. `ponto/tests/test_csf_turno_sem_marcos.py:265` `ponto/tests/test_csf_turno_sem_marcos.py:315` `pautas/services.py:49` |
| 2 | `test_MORDE_irma_viva_sai_com_trilha` | **(i)** `fio_vivo` voltou a chamar C6 com a pergunta quando o ato entra sem par. A asserção da trilha ficou intacta. `chamados/juizes.py:1620` `chamados/tests/test_o261e_f2_fila.py:241` |
| 3 | `test_MORDE_pergunta_viva_trava` | **(i)** A consulta legada do S127 voltou a aceitar o juiz de um argumento. `chamados/juizes.py:1620` `chamados/tests/test_disputa_s127.py:52` |
| 4 | `test_MORDE_todas_resolvidas_nao_trava` | **(i)** A mesma correção deixa o S127 concluir a leitura quando todas estão resolvidas. `chamados/juizes.py:1620` `chamados/tests/test_disputa_s127.py:57` |
| 5 | `test_MORDE_uma_viva_entre_varias_ja_trava` | **(i)** A mesma correção preserva a redução `any` sobre as perguntas recebidas. `chamados/juizes.py:1620` `chamados/tests/test_disputa_s127.py:61` |
| 6 | `test_RED_C7_rele_tranca_apos_cargas` | **(i)** O C7 usa a chamada legada na ausência do par e aplica a projeção temporal quando o recebe. O dublê encaminha o horizonte e o mutante continua retirando a consulta ao C7. `chamados/models.py:2035` `chamados/models.py:2072` `chamados/tests/test_e4b_classe_e_memoria.py:324` `chamados/tests/test_e4b_c4v14_memoria.py:27` `chamados/tests/test_e4b_c4v14_memoria.py:132` |
| 7 | `test_RED_um_subTest_por_sitio` | **(ii)** Registrei as chamadas atuais de S18 e S33–S39 e as linhas internas do núcleo. IDs, originais, total de sítios e lista vazia de exceções foram preservados. `chamados/tests/e4b_c12_sitios.json:140` `chamados/tests/e4b_c12_sitios.json:262` `chamados/tests/e4b_c12_ast.py:18` `chamados/tests/test_e4b_c12_selo.py:22` |
| 8 | `test_RED_base_acusa_cada_sitio_S_pelo_id` | **(ii)** A sobreposição continua acusando cada ID pela base congelada. O registro acompanha o texto das chamadas atuais. `chamados/tests/e4b_c12_verificar.py:141` `chamados/tests/test_e4b_c12_base_sitio_mudou.py:36` |
| 9 | `test_base_nao_acusa_como_escritor_novo_o_arquivo_de_onde_um_sitio_saiu` | **(ii)** O manifesto atualizado conserva os endereços de origem usados na comparação com a base. `chamados/tests/e4b_c12_verificar.py:102` `chamados/tests/test_e4b_c12_base_sitio_mudou.py:44` |
| 10 | `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` | **(ii)** O verificador continua localizando cada chamada pela função e pelo segmento exato da árvore corrente. `chamados/tests/e4b_c12_verificar.py:84` `chamados/tests/test_e4b_c12_base_sitio_mudou.py:52` |
| 11 | `test_MORDE_pergunta_que_o_juiz_da_por_MORTA_mantem_o_carimbo` | **(i)** A fixture lavra em abril, no horizonte que já declarava, e confirma que a validação é visível nesse instante. A porta também poupa carimbo posterior ao ato. A igualdade do carimbo foi preservada. `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:69` `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:106` `chamados/services/relavra_via.py:241` |
| 12 | `test_MORDE_duas_leituras_do_relogio_na_lavra` | **(ii)** A borda S2 voltou a derivar o dia em `_hoje(_agora)`. A âncora original voltou a exercitar o mutante de uma segunda leitura do relógio. `chamados/veredito_lavrado.py:254` `chamados/tests/test_e1_fila.py:375` |
| 13 | `test_MORDE_sem_a_chamada_o_tripwire_cai` | **(ii)** A âncora agora apaga a chamada completa a `_vivas_entre`, inclusive o par. O teste continua exigindo a perda da guarda. `chamados/models.py:240` `chamados/tests/test_o261e_f1_selo_encerramento.py:64` |
| 14 | `test_humano_so_nos_atos_nomeados` | **(i)** As duas reaberturas automáticas chegam a `reabrir` sem expansão de kwargs capaz de transportar `humano`. O contexto carrega o par. A lista de atos humanos ficou igual. `chamados/models.py:1103` `chamados/services/disputa_emissao.py:1989` `chamados/tests/test_o261_veto_na_porta.py:300` |
| 15 | `test_catraca_so_encolhe` | **(ii)** O censo mediu uma leitura no avulso diante das três registradas. O teto desceu de 42 para 40. As linhas do B1 foram atualizadas e o retrato informativo B2 registra as conversões de dia. `ponto/services/cartorio.py:2156` `ponto/tests/test_cadastro_futuro_c5e.py:379` `ponto/tests/test_cadastro_futuro_c5e.py:599` `core/tests/test_medida_turno_do_par.py:326` `core/tests/test_medida_turno_do_par.py:357` |
| 16 | `test_c7_signal_confirma_recusa_apos_sucesso` | **(i)** O S143 lê o par da escrita síncrona e chega à confirmação de recusas no savepoint existente. As asserções de sucesso e rollback ficaram intactas. `chamados/models.py:312` `chamados/signals.py:114` `chamados/tests/test_e4b_c6_memoria.py:281` `chamados/tests/test_e4b_c6_memoria.py:295` |

### RED → mutante

Os sete casos abaixo passaram em memória na c17 e falharam por asserção tanto com a fonte da c16 quanto com o mutante aplicado em memória. `chamados/tests/test_os6_relogio_memoria.py:29`

| RED | Mutante que faz falhar |
|---|---|
| Fio legado e par | Voltar a enviar `hoje=None, agora=None` ao C6 no caminho legado. `chamados/tests/test_os6_relogio_memoria.py:29` |
| S2 com meio par | Ignorar a validação de presença do par e entrar pela leitura avulsa. A lavra deixa de recusar a entrada inválida. `chamados/tests/test_os6_relogio_memoria.py:46` |
| S2 com carimbo futuro | Inverter o comparador do teto. A escolha passa a aceitar um carimbo posterior ao ato. `chamados/tests/test_os6_relogio_memoria.py:65` |
| C7 com fatos de ambos os lados do teto | Saltar a projeção temporal. O juiz retém a pergunta com resposta futura e perde as duas com resposta anterior e validação ou materialização posterior. `chamados/tests/test_os6_relogio_memoria.py:76` |
| Emissão da conversa | Repor `localdate()` na porta de nascimento. A conversa recebe o dia da máquina. `chamados/tests/test_os6_relogio_memoria.py:105` |
| Reabertura após fecho de admin | Omitir `ate` em `houve_fato_novo`. Um fato posterior passa a autorizar a reabertura. `chamados/tests/test_os6_relogio_memoria.py:119` |
| S143 fora do cartório | Omitir o par do save na chamada ao resolver. O receiver deixa de transmitir o horizonte explícito. `chamados/tests/test_os6_relogio_memoria.py:136` |

Para a pista ORM, os mutantes são reutilizar o instante de entrada em `_agora_r` no F5, repor o filtro corrente em cada seletor do E2 e do gate, e omitir o par na chamada do consumidor ao E2. Os testes cobram, respectivamente, o instante sob a trava, a inclusão da pergunta com validação posterior e o mesmo par usado pelo consumidor. **[nao verificado]** `chamados/tests/test_e4c_f5_4c1_instante_unico.py:249` `ponto/tests/test_csf_turno_sem_marcos.py:295` `ponto/tests/test_csf_turno_sem_marcos.py:466`

### Quem escreve e quem lê

| Campos | Escritor → leitor |
|---|---|
| `hoje`, `agora`, `quando`, `ate` | As bordas do cartório, do vínculo, do cluster e do consumidor fornecem o instante. O contexto síncrono o entrega à fábrica e aos receivers. O E2 fornece `quando` à porta de carimbo, e a reabertura fornece `ate` ao juiz do fato novo. `ponto/services/cartorio.py:2156` `escala/regua_defesa.py:680` `ponto/management/commands/detectar_cluster_espurio.py:65` `chamados/reconciliador.py:1484` `core/relogio_ato.py:10` `chamados/models.py:1400` |
| `status_local`, `resolvido_em`, `via_encerramento`, `urgencia`, `urgencia_original`, `atualizado_em` | `_gravar_estado` e o ritual de urgência escrevem, com `auto_now` em `atualizado_em`. O gate, C6, S143 e a reabertura leem. `chamados/models.py:80` `chamados/models.py:213` `chamados/models.py:649` `chamados/models.py:1400` `chamados/signals.py:101` |
| `data_evento`, `conversa`, `motivo`, `instancia_marco`, `tipo_resposta`, `celula_id`, `chamado_destino_id`, `disputa_id` | Nascimento, reuso e costura escrevem a identidade e os vínculos. C6, o gate, E2 e F6 leem. `chamados/models.py:3138` `chamados/models.py:3171` `chamados/services/fio.py:952` `chamados/services/fio.py:966` `chamados/services/fio.py:1506` `chamados/juizes.py:1509` `chamados/reconciliador.py:748` |
| `materializada_em`, `materializada_por_id`, `via_resolucao`, `respondida_em`, `resposta_colab`, `validada_em`, `validada_por_id`, `ato`, `ato_em`, `resposta_mantem_validacao` | Carimbo, descarimbo, resposta, validação e `DecisaoPergunta.registrar` escrevem. A leitura composta, o C6, o C7/O168 e a face SQL da validação leem. `chamados/models.py:3462` `chamados/models.py:3628` `chamados/services/disputa_emissao.py:1540` `chamados/services/validacao.py:164` `chamados/models.py:3774` `chamados/models.py:4716` `chamados/models.py:4844` `chamados/models.py:2035` |
| `veredito_lavrado`, `julgado_em`, `janela_expira_em` | A S2 escreve. `esta_stale` e a tarefa do dia leem. `chamados/veredito_lavrado.py:254` `chamados/veredito_lavrado.py:213` `chamados/services/tarefa_do_dia.py:440` |
| `fechada_em`, `fechada_por`, `resolucao`, `motivo_fechamento`, `contexto`, `ultima_em`, `prazo_sla` | A porta de fecho escreve o estado lido por E2, Defesa 1 e S144. A emissão escreve o contexto e o prazo lidos pelo fio e pela régua do SLA. `chamados/models.py:2082` `chamados/signals.py:19` `chamados/signals.py:155` `chamados/services/disputa_emissao.py:486` `chamados/catalogo/motor.py:54` |
| `veredito`, `ata`, `julgada_em`, `impressao`, `regenerada_em`, `editada_em` e datas dos fatos do dia | As portas da célula escrevem lavra, carimbo, regeneração e edição. Batida, ausência e justificativa têm seus próprios escritores. E2, cartório e o juiz do fato novo leem esses dados. `ponto/portas/celula.py:306` `ponto/portas/celula.py:658` `ponto/portas/celula.py:1069` `ponto/portas/celula.py:1218` `ponto/registro_batida.py:118` `ponto/registro_batida.py:287` `ponto/services/ausencia.py:1094` `ponto/services/justificativa.py:207` `ponto/services/cartorio.py:380` `chamados/reconciliador.py:748` |
| `EventoCelula.celula_id`, `colaborador_id`, `data`, `processado_em`, `tentativas`, `erro` | A porta da célula insere o evento. O consumidor lê as pendências, entrega as datas à fábrica e grava o resultado. `ponto/portas/celula.py:981` `chamados/reconciliador.py:1484` `chamados/services/fabrica_da_celula.py:294` `chamados/reconciliador.py:1575` |

### Arquivos tocados e verificação

- **Produção, 17 arquivos.** `core/relogio_ato.py:10` `escala/regua_defesa.py:680` `chamados/juizes.py:1620` `chamados/models.py:213` `chamados/reconciliador.py:629` `chamados/signals.py:19` `chamados/veredito_lavrado.py:254` `chamados/services/disputa_emissao.py:486` `chamados/services/fabrica_da_celula.py:160` `chamados/services/fecho_runtime.py:147` `chamados/services/fio.py:901` `chamados/services/materializacao.py:2333` `chamados/services/relavra_via.py:187` `ponto/management/commands/celula_veredito_velho.py:87` `ponto/management/commands/detectar_cluster_espurio.py:65` `ponto/services/cartorio.py:993` `ponto/services/cluster_espurio.py:176` `ponto/supra_juiz.py:561`
- **Testes e registros.** `chamados/tests/e4b_c12_ast.py:18` `chamados/tests/e4b_c12_sitios.json:140` `chamados/tests/e4c_f5_volta3_mutantes.py:69` `chamados/tests/test_contract_dedup_status.py:146` `chamados/tests/test_e4b_c4v14_memoria.py:27` `chamados/tests/test_e4b_classe_e_memoria.py:72` `chamados/tests/test_e4c_f5_4c1_instante_unico.py:249` `chamados/tests/test_e4c_f5_guarda_reconciliador.py:128` `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:69` `chamados/tests/test_o261e_f1_selo_encerramento.py:64` `chamados/tests/test_os6_relogio_memoria.py:29` `core/tests/test_medida_turno_do_par.py:274` `ponto/tests/test_adesao_cartorio_memoria.py:532` `ponto/tests/test_cadastro_futuro_c5e.py:379` `ponto/tests/test_csf_turno_sem_marcos.py:265` `ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:124` `ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:61` `ponto/tests/test_o169_legado_encerrado_por_idade.py:64` `ponto/tests/test_varredura_cluster_evento.py:82`
- **Sem banco.** Passaram 126 testes da bateria de adesão, relógio, alcance e C6, os sete REDs novos em execução dedicada, 16 testes C12, 35 do censo do turno, quatro do C7, 20 do S127 e dos selos de encerramento, 66 de impressão e regressões em memória, três de relógio da S2 e os dois selos da espinha desligada. As execuções parciais usaram corpos reais extraídos por AST e dublês de infraestrutura. `ponto/tests/test_adesao_cartorio_memoria.py:273` `chamados/tests/test_os6_relogio_memoria.py:29` `chamados/tests/test_e4b_c12_selo.py:22` `core/tests/test_medida_turno_do_par.py:560` `chamados/tests/test_e4b_c4v14_memoria.py:132` `chamados/tests/test_disputa_s127.py:33` `ponto/tests/test_e3_nb_impressao_memoria.py:187` `chamados/tests/test_e1_fila.py:344` `chamados/tests/test_e4c_b2b_f0_espinha.py:620`

**[nao verificado]** Suite da pista, SQL real e custo dos seletores, mutantes ORM, os quatro casos ORM do recorte e o efeito sobre os seis do retrato. A guarda interina segue no cartório e os dois selos da B2b desligada passaram. `ponto/tests/test_csf_turno_sem_marcos.py:6` `ponto/services/cartorio.py:1579` `chamados/tests/test_e4c_b2b_f0_espinha.py:620`

## 29/11 20:00 · sessao 7c1dcfde601b · CLASSE-D-NA-FRENTE-DA-E4D · sonda · origem=Code

**29/11/2026, sonda da sombra — `alcance_d = 23` dias-colaborador.** As referências à saída de `sonda.py` contam as linhas do anexo a partir de `universo 1647 fio_morto_alcance 35`.

| Indicador | Hoje | Fonte |
|---|---:|---|
| `alcance_universo` | 1.647 | Saída de `sonda.py:1` |
| `fio_morto_alcance` | 35 | Saída de `sonda.py:1` |
| `alcance_a` | 3 | Saída de `sonda.py:2` |
| `alcance_b` | 0 | Saída de `sonda.py:2` |
| `alcance_c` | 1 | Saída de `sonda.py:2` |
| `alcance_d` | **23** | Saída de `sonda.py:2` |
| `alcance_e` | 8 | Saída de `sonda.py:2` |

### Causa d por empresa e motivo

O motivo registrado é `colab_na_lista_cxr_dia_fora`: o colaborador aparece na lista, o dia está fora dela e está sem pergunta viva. Os 23 dias aparecem no grupo `sem_porta`, com os marcadores `oper` e `semC5`. O detalhe individual vem vazio na saída. O veredito da célula, o produtor e o dono de cada dia são [nao verificado]. Saída de `sonda.py:7–8,11–39` · [vigia_fio.py:521](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/chamados/services/vigia_fio.py:521) · [vigia_fio.py:680](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/chamados/services/vigia_fio.py:680)

| Empresa | Motivo | Dias | Linhas por identificador raspado e data |
|---|---|---:|---|
| `emp2` | `colab_na_lista_cxr_dia_fora` | 22 | `col97` — 01, 03, 05, 07, 09, 11, 13, 15, 17 e 19/11. `col301` — 03 e 10/11. `col327` — 10/11. `col354` — 21/10. `col442` — 27/11. `col558` — 21/11. `col655` — 21/10. `col922` e `col933` — 24/11, um dia cada. `col994` — 22 e 28/11. `col1044` — 22/11. Saída de `sonda.py:7,14–23,26–28,30,32–39` |
| `emp4` | `colab_na_lista_cxr_dia_fora` | 1 | `col39` — 26/11. Saída de `sonda.py:8,11` |

### Comparação com 24/11

- A medida de 24/11 registrou **31** dias em `d`: 7 da `emp1` fora de operação, 2 C5 (`nunca_bateu`), 2 `fato_em_ausencia` e 20 com célula `indefinida` sem pergunta viva. Os **23** de hoje são **8 a menos**. Saída de `sonda.py:2` · [RELATO.md:699](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/docs/RELATO.md:699)
- A projeção C1 para a fotografia de 24/11 era **22**. A leitura de hoje ficou **1 acima** dessa projeção. A correspondência caso a caso entre as duas datas é [nao verificado]. `r.md:3` (anexo) · Saída de `sonda.py:2`

## 29/11 19:56 · sessao 20b7903b2b16 · - · - · origem=Ronald (tmux)

O C12 exige registrar `novo` para S18 e S33–S39 e atualizar sete linhas em `CORPO`. Com apenas o manifesto corrigido em memória, os testes de base por ID passaram e a árvore atual apontou os sete sítios internos deslocados. As identidades, a base congelada, os nove sítios e a lista vazia de exceções devem permanecer. `chamados/tests/e4b_c12_sitios.json:140`, `chamados/tests/e4b_c12_sitios.json:262`, `chamados/tests/e4b_c12_ast.py:18`, `chamados/tests/test_e4b_c12_base_sitio_mudou.py:36`

A catraca de relógio mediu 40 leituras na c16 diante do teto 42. `julgar_celula` caiu de três para uma, e `houve_fato_novo` manteve sua leitura. A catraca B1 mede as mesmas duas conversões de timestamp em outras linhas. O retrato informativo B2 ganhou quatro entradas na c16. Transmiti ao agente principal os endereços e o procedimento para recensear após as mudanças. `ponto/tests/test_cadastro_futuro_c5e.py:379`, `ponto/services/cartorio.py:396`, `ponto/services/cartorio.py:2158`, `core/tests/test_medida_turno_do_par.py:326`, `core/tests/test_medida_turno_do_par.py:574`

O selo de atos humanos acusa os dois `**relogio` em `.reabrir()` por desenho. O fecho automático precisa transmitir o relógio sem uma expansão que permita `humano`. Os testes em memória exigem preservar a chamada sem argumentos no legado. O tripwire e o mutante de segunda leitura em S2 só precisam acompanhar o texto da chamada que apagam ou substituem. `chamados/tests/test_o261_veto_na_porta.py:234`, `chamados/models.py:1090`, `chamados/services/disputa_emissao.py:1980`, `chamados/tests/test_e4b_classe_e_memoria.py:357`, `chamados/tests/test_o261e_f1_selo_encerramento.py:65`, `chamados/tests/test_e1_fila.py:375`

R6 caiu na autorização legítima da Pauta TI. A mesma classe já monta essa autorização em outro cenário. O controle O261 fabrica involuntariamente uma validação posterior ao horizonte fixo de abril. Fixar o instante da lavra da fixture antes desse horizonte permite preservar o controle do carimbo e testar o mesmo juiz no mesmo par. Execução ORM [nao verificado]. `ponto/tests/test_csf_turno_sem_marcos.py:263`, `ponto/tests/test_csf_turno_sem_marcos.py:297`, `pautas/services.py:49`, `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:36`, `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:69`

_9350 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
