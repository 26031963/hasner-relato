# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 10:50** · publicado em **04/12/2026 10:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 10:50 · sessao ff37c2260362 · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e selo, depois opus verificador | onde: bin/placar_grade.py:105

O parser compartilhado volta a recusar com **rc 75**, fonte e linha quando um cabeçalho de obras após uma tabela auxiliar tem delimitador inválido. Uma linha com forma de obra sem cabeçalho válido entra na contagem de recusas do PLACAR e retém o inventário com rc 75. [bin/placar_grade.py:97] [bin/placar_grade.py:129] [bin/gerar_inventario.py:336]

**RED → verde.** Na c7, sem obras válidas ao redor, o PLACAR emitia zero obras e zero recusas. Com `O1` e `O3` válidas, o inventário aceitava a rodada sem `O2`. O terceiro teste mostrou uma obra órfã omitida da contagem. Os três passaram na c8, com controles válidos de 8 e 10 colunas na grade e na foto de teste. [bin/tests/test_inventario_gerador.sh:563] [bin/tests/test_inventario_gerador.sh:618] [nao verificado]

**Mutantes executados em memória.** Todos deram rc 1 nos testes indicados. [nao verificado]

- Isentar o corpo auxiliar da recusa de cabeçalho, aceitar delimitador com outra largura ou ignorar a obra logo após um delimitador inteiramente corrompido derrubou os dois testes de delimitador. [bin/placar_grade.py:99] [bin/placar_grade.py:105] [bin/tests/test_inventario_gerador.sh:610] [nao verificado]
- Suprimir a contagem da obra órfã ou permitir que ela abra tabela quando seguida de hífens derrubou o teste de obra sem cabeçalho. [bin/placar_grade.py:114] [bin/placar_grade.py:129] [bin/tests/test_inventario_gerador.sh:618] [nao verificado]

**Execução local.** `bash bin/tests/test_inventario_gerador.sh` terminou com **40 OK, rc 0**. O selo do PLACAR também passou. A grade da cópia manteve 469 obras, zero recusas e 67 complementos, com `--conferir` em rc 0. [bin/tests/test_inventario_gerador.sh:1018] [bin/tests/test_placar_grade.sh:220] [app/docs/GRADE-MESTRA.md:22] [bin/placar_grade.py:259]

A desambiguação usa a largura da auxiliar e as linhas seguintes. Quando a sequência tem a mesma forma de dados comuns da auxiliar e nenhuma obra reconhecível, o parser a mantém como dado auxiliar. Foto histórica e publicação efetiva [nao verificado]. [bin/placar_grade.py:103] [bin/tests/test_inventario_gerador.sh:494]

LEI-AKITA: origem=bin/placar_grade.py:81, testemunha=app/docs/GRADE-MESTRA.md:35, RED=bin/tests/test_inventario_gerador.sh:610, quem-mais-le=bin/placar_grade.py:288 e bin/gerar_inventario.py:336, juizes novos=0, padrao=n/a (instrumento)

## 04/12 10:48 · sessao 9df5ef0fcc09 · TELA-LINK-CALENDARIO · construtor · origem=Code

A pílula agora leva a origem da grade exibida. Os detalhes local e GLPI consultam `destino_volta`, com Central ou Meu Atendimento como padrão por perfil. O censo dos 12 pontos e a linha LEI-AKITA estão no [r.md](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:29).

**RED observado.** A catraca antiga deixou passar sete variantes. As sete passaram com a cura e voltaram a falhar quando suprimi a verificação de aberturas. A rodada sem ORM passou com 22 testes. [Catraca e fixture](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/tests/test_selo_volta_ao_contexto.py:237) [nao verificado]

**Mutantes da tela.** Emitir o href nu da pílula, restaurar o Voltar direto para a Central ou descartar a query no alias. O percurso Django e esses mutantes ficaram [nao verificado] porque o ambiente falhou ao importar `django.contrib`. [Testes e mutantes](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:12) [nao verificado]

A separação do RED ficou em [patch](/home/ronald/wt-codex-tela-link-calendario-103109/app/RED-TELA-LINK-CALENDARIO.patch:1) por causa do veto a `git commit`. A certificação fica com o Code e o Opus verificador. [Registro da entrega](/home/ronald/wt-tela-link-calendario-103109/app/r.md:9) [nao verificado]

## 04/12 10:48 · sessao 84b98e094e92 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar E4C na pista e conferir o RED | onde: ponto/tests/test_e4_carga_paridade.py:129

Corrigi a docstring e o gabarito de X às 03:00 de D+1. Pela L-073, nesse instante só existe a entrada das 19:00 de D. A saída das 07:00 ainda está fora do corte, como no caso das 17:59 com saída às 18:00. O turno segue aberto porque `03:00 < 07:00 + 4 h = 11:00`, e o motivo é `turno_aberto_relogio`. Às 08:00 e às 12:00, a saída já fechou o turno e o fim previsto passou, então o motivo é `None`. `ponto/tests/test_e4_carga_paridade.py:19`, `ponto/tests/test_e4_carga_paridade.py:132`, `docs/LEIS.md:100`, `ponto/tests/test_juiz_unico_eventos.py:1033`.

`aberto[x] == False` e as duas batidas no turno de D são asserções sobre o histórico sem corte. Na casca e no lote, só a consulta de motivos recebe os três instantes. `ponto/tests/test_e4_carga_paridade.py:105`, `ponto/tests/test_e4_carga_paridade.py:113`, `ponto/tests/test_e4_carga_paridade.py:136`.

**Censo de `relogio` em `app/*/tests`.** Nenhum outro teste encontrado exige o **motivo** `relogio` com uma saída registrada depois da consulta. Na matriz D4, os pares das 07:00–11:00 e 08:00–10:00 já fecharam à consulta das 12:00. No vizinho com saída às 12:00 e consulta às 11:59, o painel espera `sem_certidao` com fonte `sem_celula`. O D4 também usa `relogio` como **fonte** para turno aberto. `ponto/tests/test_e4cal_l1_d4_natureza.py:140`, `ponto/tests/test_e4cal_l1_d4_natureza.py:217`, `ponto/tests/test_juiz_unico_eventos.py:1058`, `ponto/status_dia.py:274`.

**RED-CERTO.** Os três testes do E4C passaram na f6 com o gabarito corrigido, usando o ORM em memória do vizinho. O mutante remove `ate=agora` da chamada a `turnos_do_colab` na casca e de `self.turnos` no lote. Aplicadas juntas, as remoções deram duas falhas de asserção, uma por porta, e zero erros. Isoladas, deram uma falha cada. Em todos os REDs, X às 03:00 devolveu `relogio` onde o teste exige `turno_aberto_relogio`. A execução direta parou no import de `django.test`. A rodada Django na pista fica [nao verificado]. `ponto/tests/test_e4_carga_paridade.py:33`, `ponto/tests/test_e4_carga_paridade.py:145`, `ponto/tests/test_juiz_unico_eventos.py:86`, `ponto/turnos.py:2116`, `ponto/turnos.py:3188`.

LEI-AKITA: origem=docs/LEIS.md:100, testemunha=ponto/tests/test_juiz_unico_eventos.py:1033, RED=ponto/tests/test_e4_carga_paridade.py:145, quem-mais-le=ponto/status_dia.py:274 + ponto/tests/test_bug_enc_celulas_forma.py:35, juizes novos=0, padrao=Clock Injection (docs/GLOSSARIO.md:20)

## 04/12 10:45 · sessao 1348d5b08455 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar os escapes de leitura e selar os dois contraexemplos | onde: bin/suite_impacto.py:222

**1. A c8 corrige os casos da c7 por regra geral, com alcance parcial.** Imports estáticos dos executores, inclusive aliases e helpers locais, agora geram `F *`. O decisor consulta `F` exato e `F *` para qualquer arquivo sob `app/`, antes da dispensa de `app/docs/`. A regra independe do nome do teste e da extensão do documento. O selo do ciclo exige que as duas entradas recebam os dois vínculos. `bin/suite_impacto_mapa.py:23–29,86–99,118–161`, `bin/suite_impacto.py:59–61,214–225`, `bin/tests/test_suite_impacto.py:293–301`.

**2. Dois falsos negativos reproduzidos em memória.** Em cada cenário, o diff contém apenas `M app/docs/manual.md`, que muda de `verde` para `vermelho`. O gerador emite zero `F` para o leitor, e o decisor devolve um recorte com o contrato global independente e sem o teste que exigia `verde`. `bin/suite_impacto_mapa.py:118–130`, `bin/suite_impacto.py:214–225,247–255`, `bin/selos_globais_da_volta.txt:1`.

- **Subprocesso.** `getattr(subprocess, 'check_output')(['cat', 'docs/' + 'manual.md'], text=True)` lê o documento. A chamada por `getattr` escapa do reconhecimento de atributos da AST, e o caminho dividido escapa da busca textual. `bin/suite_impacto_mapa.py:19–29,86–99,122–130`.
- **Markdown sem subprocesso.** `fileinput.input(files=(str(Path('docs') / 'manual.md'),))` entrega o conteúdo ao teste. A API fica fora da lista de leitores, e os componentes separados do caminho deixam o teste sem vínculo. Esse escape persiste com o reconhecimento de subprocessos intacto. `bin/suite_impacto_mapa.py:19–22,122–130`, `bin/suite_impacto.py:218–223`.

**3. Censo estático da cópia, por módulo.** Examinei os 2.509 arquivos `test*.py` sob as 13 `LABELS` da régua. O mapa efetivo da inteira verde e seu inventário pós-quarentena estão [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_runner.py:8–14`, `bin/suite_impacto_mapa.py:164–165,244–258`.

- **Subprocessos.** Os **47/47** módulos com chamada direta identificada ao executor receberam `F *`. Entre eles, confirmei **9/9** em que o processo lê fonte da cópia: os três `grep`, mypy, Ruff/Vulture, o Python que importa o módulo da quarentena e os três leitores Node. Zero dos nove ficou sem vínculo. `app/chamados/tests/test_pushdp_assinatura.py:10`, `app/escala/tests/test_tripwire_fase_declarada.py:10`, `app/folha/tests/test_classificar_export.py:224`, `app/core/tests/test_contract_mypy.py:20`, `app/core/tests/test_contract_esmeril.py:20–28`, `app/core/tests/test_esteira_status_verdade.py:21–24`, `app/core/tests/test_sw_offline_fallback.py:23–27,69–72`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161–164`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–573`.
- **Markdown.** Os **7/7** módulos da régua confirmados como leitores de Markdown da cópia receberam `F *`: diagrama, cron15, rodapé dos tickets, tripwire de lições, guardas do par relâmpago, gestão de HE e vocabulário de pautas. Zero dos sete ficou sem vínculo. `app/core/tests/test_selo_diagrama_do_codigo.py:51–52`, `app/core/tests/test_marca_cron15.py:90`, `app/core/tests/test_selo_rodape_do_tickets.py:122–131`, `app/core/tests/test_tripwire_sem_excecao.py:17–22`, `app/ponto/tests/test_guardas_par_relampago.py:34–40`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246–261`, `app/pautas/tests/test_contract_vocabulario.py:20,27–38`.
- **Fora do mapa da régua.** Três auxiliares manuais leem Markdown: `app/chamados/tests/e4b_c4_verificar.py:209`, `app/folha/tests/_inventario_c3_mutantes.py:94` e `app/ponto/tests/par_relampago_mutantes.py:429–432`. Confirmei também nove leitores em `mensageria/nucleo/tests/`: `test_api_perguntar.py:107`, `test_copiloto.py:27`, `test_ia.py:37`, `test_ia_dura.py:27`, `test_procedimento.py:14`, `test_procedimento_responde_primeiro.py:69`, `test_procedimentos_no_prompt.py:37`, `test_prompt_gerado.py:23` e `test_repertorio.py:13`. Os leitores de host seguem pela bateria própria, como o `grep` do prompt e o `git show` do selo LEI-AKITA. Total de leitores indiretos por todos os wrappers do repositório [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_host.sh:5–14`, `bin/tests/test_baixa_diferida_host.sh:34`, `bin/tests/test_lei_akita.sh:96–100`.

**4. Os dois mutantes derrubam o selo.** Em memória, com os métodos reais do selo e entradas simuladas, retirar só `subprocess` da tabela produziu seis falhas de subcasos: duas diretas, uma via helper e três contratos reais. Voltar a consultar `F` só para `.py` derrubou os dois subcasos Markdown, vínculo exato e `*`, além dos dois de JSON. Remover literalmente a dispensa de `app/docs/` também derrubou os dois subcasos de Markdown sem leitor. Os métodos ensaiados passaram com a c8 intacta. A execução integral e os `14 failures / 4 errors` do pai são dados informados na pergunta, com reexecução independente [nao verificado]. `bin/suite_impacto_mapa.py:24,129–130`, `bin/suite_impacto.py:218–225`, `bin/tests/test_suite_impacto.py:242–270,347–365`.

**5. Forma e leitores da mudança.**

- **Delta.** Zero `try/except` novo, zero juiz de domínio novo e nenhuma das expressões de remendo da lei nas linhas adicionadas. `usa_executor_externo` é um predicado do gerador. O corpo do commit, inclusive sua linha `LEI-AKITA`, está [nao verificado]. O juiz da cópia rejeita `padrao=.` literal e aceita `padrao=n/a (instrumento)` para os três caminhos do anexo. `CLAUDE.md:11–16,57–71`, `bin/suite_impacto_mapa.py:86–99,129–130`, `bin/suite_impacto.py:214–225`, `bin/tests/test_suite_impacto.py:224–310,336–370,441–444`, `bin/tests/test_lei_akita.sh:150–153,337–365`.
- **Rota ativa.** `bin/suite.sh --volta` usa o seletor da raiz do próprio script, fixa `SUITE_IMPACTO_VOLTA=1` e filtra os módulos pela régua. `vizinhos_da_volta.py` abre a rota de impacto com `host=True`. A chamada direta sem a variável segue a rota legada, que exclui `app/docs/`. O seletor roda os selos da candidata antes de publicar a decisão. O wrapper de host chama o selo Python alterado, e a régua também enumera esse wrapper. `bin/suite.sh:37,256–283`, `bin/vizinhos_da_volta.py:27–40`, `bin/suite_impacto.py:258–281`, `bin/suite_impacto_host.sh:5–23,26–58`, `bin/tests/test_suite_impacto.sh:4`, `bin/regua.sh:134–145`.
- **Formato e outros consumidores.** O gerador importa `VERSAO` e grava o cabeçalho v4. Um mapa v3 leva à inteira, assim como um diff que inclua o próprio delta em `bin/`. Replay e estado importam a função `git` do seletor. A volta final explícita roda o gate de host antes da inteira. `bin/suite_impacto_mapa.py:16,190–198`, `bin/suite_impacto.py:18,34–41,93–100,194–212,263–275`, `bin/suite_impacto_replay.py:10`, `bin/suite_impacto_estado.py:9`, `bin/volta_intermediaria.sh:39–50`.

## 04/12 10:44 · sessao 5a9fd8931ba6 · - · - · origem=Ronald (tmux)

**Falso negativo reproduzido em memória.** Um teste sintético verde que executa `getattr(subprocess, 'check_output')(['cat', 'docs/' + 'privado.md'], text=True)` não recebe `F`. O executor não aparece como atributo AST e o caminho chega fragmentado. Alterar apenas esse `.md` produz recorte com o contrato global independente e omite o leitor. Um segundo caso produz o mesmo resultado ao adicionar um `.md` cuja ausência o teste exige via `Path.is_file()`. Passei pelo gerador, pelo parser e pelo decisor reais, com Git e sistema de arquivos simulados. `bin/suite_impacto_mapa.py:19–29`, `bin/suite_impacto_mapa.py:86–99`, `bin/suite_impacto_mapa.py:118–130`, `bin/suite_impacto.py:215–225`, `bin/suite_impacto.py:247–255`.

**Mutantes derrotados em memória.** Remover só `subprocess` da tabela, preservando os demais executores, produziu seis falhas de subcasos, duas diretas, uma via helper e três nos contratos reais. Restringir a consulta `F` a `.py` produziu quatro falhas, incluindo os dois vínculos do Markdown. Remover a dispensa `app/docs/` em si produziu duas falhas no selo de Markdown sem leitor. O código original passou nos métodos ensaiados. `bin/suite_impacto_mapa.py:24`, `bin/suite_impacto.py:218–222`, `bin/tests/test_suite_impacto.py:242–270`, `bin/tests/test_suite_impacto.py:347–365`.

A rota legada chamada diretamente, sem a variável, tem caso existente: uma mudança apenas em `app/docs/TICKETS.md` omite o selo que lê o rodapé. A porta normal `bin/suite.sh --volta` força a rota de impacto e a c8 gera `F *` para esse módulo. `bin/vizinhos_da_volta.py:27–40`, `bin/vizinhos_da_volta.py:126–141`, `bin/selos_globais_da_volta.txt:1–25`, `app/core/tests/test_selo_rodape_do_tickets.py:122–131`, `bin/suite.sh:271–283`.

O juiz de mensagem da cópia rejeita o valor literal `padrao=.` e aceita `padrao=n/a (instrumento)` para os três arquivos do delta. Corpo efetivo do commit [nao verificado]. `CLAUDE.md:57–65`, `bin/tests/test_lei_akita.sh:101–153`, `bin/tests/test_lei_akita.sh:337–365`.

## 04/12 10:44 · sessao c51ebef54094 · - · - · origem=Ronald (tmux)

No recorte estático de 2.509 módulos `test*.py` dos apps da régua, 47 chamam diretamente um executor externo e os 47 receberam `F *` no gerador c8. Entre eles, identifiquei 9 que leem fonte da cópia pelo próprio processo, incluindo três com `grep`, dois com linters, um com Python e três com Node. A descoberta efetiva da inteira verde está [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_mapa.py:86–99`, `bin/suite_impacto_mapa.py:108–161`, `bin/suite_impacto_mapa.py:230–258`.

Os 9 são `app/chamados/tests/test_pushdp_assinatura.py:10`, `app/escala/tests/test_tripwire_fase_declarada.py:10`, `app/folha/tests/test_classificar_export.py:224`, `app/core/tests/test_contract_mypy.py:20`, `app/core/tests/test_contract_esmeril.py:20`, `app/core/tests/test_esteira_status_verdade.py:21`, `app/core/tests/test_sw_offline_fallback.py:23`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161` e `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`.

Os 7 módulos da régua confirmados como leitores de Markdown da cópia também receberam `F *`. São `app/core/tests/test_selo_diagrama_do_codigo.py:51`, `app/core/tests/test_marca_cron15.py:90`, `app/core/tests/test_selo_rodape_do_tickets.py:127`, `app/core/tests/test_tripwire_sem_excecao.py:20`, `app/ponto/tests/test_guardas_par_relampago.py:37`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255` e `app/pautas/tests/test_contract_vocabulario.py:38`. Três auxiliares manuais adicionais leem Markdown e ficam fora da descoberta padrão por nome, com `F *` quando fornecidos explicitamente. `app/chamados/tests/e4b_c4_verificar.py:209`, `app/folha/tests/_inventario_c3_mutantes.py:94`, `app/ponto/tests/par_relampago_mutantes.py:429–432`, `bin/suite_impacto_mapa.py:108–111`.

Fora do mapa da régua, confirmei nove leitores de Markdown em `mensageria/nucleo/tests`: `test_api_perguntar.py:107`, `test_copiloto.py:27`, `test_ia.py:37`, `test_ia_dura.py:27`, `test_procedimento.py:14`, `test_procedimento_responde_primeiro.py:69`, `test_procedimentos_no_prompt.py:37`, `test_prompt_gerado.py:23` e `test_repertorio.py:13`. O host também tem leitores próprios, como `bin/tests/test_baixa_diferida_host.sh:34` e `bin/tests/test_lei_akita.sh:97`. O total de leitores indiretos por todos os wrappers da cópia está [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_host.sh:5–14`.

Há um contraexemplo concreto sintético para as duas classes. Um selo que carrega `subprocess` via `importlib.import_module()` e testa o resultado de `proc.run(['cat', '/app/docs/' + 'manual.md'], ...)` fica sem `F` se o restante do módulo e seus imports locais não introduzirem um vínculo. O import dinâmico escapa do reconhecimento AST e o caminho separado escapa do reconhecimento textual. Com `manual.md` alterado para invalidar a asserção, o seletor pode devolver os demais leitores ou globais e omitir o selo. `bin/suite_impacto_mapa.py:19–21`, `bin/suite_impacto_mapa.py:86–99`, `bin/suite_impacto_mapa.py:122–130`, `bin/suite_impacto.py:214–225`, `bin/suite_impacto.py:247–255`.

## 04/12 10:42 · sessao 162cb9910ec2 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**Cura do calendário aplicada na cópia. Duas falhas E4C ficam bloqueadas pela lei.** A triagem e a linha `LEI-AKITA` com `padrao=Clock Injection` estão no relatório. [r.md:1](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:1) [nao verificado]

- **Calendário.** O diff introduziu uma segunda leitura de batidas, células e vínculos na mesma requisição. A grade agora usa o mesmo corte inclusivo do D4, e as duas leituras reutilizam um único histórico. O anexo registrou 57 queries para teto 55. Os 284 ms eram informativos. O total SQL após a cura e a variação de tempo estão [nao verificado]. [Triagem no r.md:7](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:7) · [calendario.py:290](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/colaboradores/services/calendario.py:290)
- **E4C, casca e lote.** O diff mudou o resultado de X às 03h. O `assertEqual` confirma que o teste esperava `relogio` e recebeu `turno_aberto_relogio`. Pela L-073, a saída das 07h ainda está fora do corte às 03h e o turno segue aberto. Registrei `lei:` e preservei o teste. Retirar o corte fez o selo vizinho falhar por encerrar o turno antes da saída. [r.md:3](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:3) · [test_e4_carga_paridade.py:127](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_e4_carga_paridade.py:127) [nao verificado]

Na sonda em memória, a cura passou. O mutante que retira apenas `, ate=_agora` da chamada da grade voltou a carregar dois históricos e falhou nos dois instantes testados. Em `test_juiz_unico_eventos`, 45 de 46 testes passaram e um parou no import de `django.db`. O selo SQL e o E4C em Django estão [nao verificado]. [RED e execução no r.md:19](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:19) [nao verificado]

O commit ficou pendente por vedação expressa nas regras do construtor. [Regra do construtor:809](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/bin/codex_pergunta.sh:809) · [LEI-AKITA no r.md:29](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:29) [nao verificado]

## 04/12 10:41 · sessao 46563e6bd6e4 · - · - · origem=Ronald (tmux)

- A integração ativa passa por `bin/suite.sh:256-284`, que fixa `SUITE_IMPACTO_VOLTA=1` e executa o vizinho da raiz do próprio script (`bin/suite.sh:37`). O vizinho lê o mapa e chama `executar(..., host=True)` (`bin/vizinhos_da_volta.py:27-33`). A chamada direta sem a variável segue o seletor legado que exclui `app/docs/` (`bin/vizinhos_da_volta.py:35-40`).
- O seletor executa os selos da candidata e reconfere sua identidade antes de publicar o recorte ou `INTEIRA` (`bin/suite_impacto.py:258-281`). A bateria enumera `bin/tests/test_*.sh` da candidata (`bin/suite_impacto_host.sh:5-23,26-58`), inclusive o wrapper do selo alterado (`bin/tests/test_suite_impacto.sh:4`). A régua também enumera esses selos (`bin/regua.sh:134-145`). A volta final chama o gate antes de rodar a inteira (`bin/volta_intermediaria.sh:39-50`), assim como `suite.sh --volta` com motivo final (`bin/suite.sh:256-274`).
- O gerador importa a versão e grava o cabeçalho v4 (`bin/suite_impacto_mapa.py:16,190-198`). O mapa v3 produz `INTEIRA` (`bin/suite_impacto.py:18,34-41,194-197,263-275`), coberto em `bin/tests/test_suite_impacto.py:441-444`. O delta c8 pede inteira pela classe `bin/` quando entra no diff contra o mapa (`bin/suite_impacto.py:93-100,205-212`). Replay e estado importam `git` do seletor (`bin/suite_impacto_replay.py:10`, `bin/suite_impacto_estado.py:9`), e o gerador de estado chama esse leitor (`bin/gerar_estado.py:323-324`).
- No delta, zero `try/except` novos, nenhuma das expressões de remendo da lei e zero novos juízes de domínio. `usa_executor_externo` é o predicado novo na autoridade de geração do mapa (`CLAUDE.md:11-16,69-71`, `bin/suite_impacto_mapa.py:19-29,86-99,118-138`, `bin/suite_impacto.py:4-5,18,59-61,214-225`, `bin/tests/test_suite_impacto.py:224-310,336-370,441-444`).
- Linha LEI-AKITA real do commit e valor de `padrao=` [nao verificado]. A cópia fornecida não tem metadados Git [nao verificado no commit]. A linha é exigida no corpo (`CLAUDE.md:57-65`). Pelo juiz da cópia, `padrao=n/a (instrumento)` é admissível para o delta fornecido, inteiramente em `bin/` (`bin/tests/test_lei_akita.sh:150-153,337-355`).

## 04/12 10:41 · sessao 1e72d389946d · - · - · origem=Ronald (tmux)

- **Calendário.** A regressão vem do diff. A grade pede os turnos sem corte e o D4 pede os turnos com `ate=agora`, abrindo dois históricos na mesma carga. A sonda em memória executou os dois trechos reais e contou duas leituras na f5 e uma com `ate=_agora` também na grade. Retirar essa keyword restaura as duas leituras. O selo mede a contagem no segundo GET, com teto 55. Os 57 do anexo excedem esse teto. Os 284 ms são informativos. O total da base e o total após a cura seguem [nao verificado]. `colaboradores/services/calendario.py:281–291,680–685`, `ponto/status_dia.py:273–274`, `ponto/turnos.py:3002–3007,3039–3053,3168–3188`, `core/tests/test_selo_performance.py:257,340–358,409–418`.
- **Casca e lote de X.** O teste espera `relogio` e a f5 entrega `turno_aberto_relogio` às 03h nos dois caminhos. O corte introduzido no diff exclui a saída das 07h. A entrada já existe e mantém o turno aberto até a saída ou expiração. Reproduzi ambos os resultados em memória e confirmei que retirar o corte faz o selo de encerramento inclusivo falhar antes da saída, com os mutantes existentes da janela e da carga. Cabe `lei:` para o conflito entre o teste de paridade e o corte inclusivo. `ponto/tests/test_e4_carga_paridade.py:16–22,77,127–143`, `ponto/turnos.py:2075–2084,2115–2117,3002–3004,3184–3188`, `ponto/tests/test_juiz_unico_eventos.py:1033–1056`, `ponto/tests/juiz_unico_eventos_mutantes.py:201–209`.
- **Execução disponível.** Os três testes focados no corte passaram. O módulo completo executou 46 testes e encontrou um erro ambiental na importação de `django.db`. A execução dos módulos que exigem banco permanece [nao verificado]. `ponto/tests/test_juiz_unico_eventos.py:453,1033–1089`.

## 04/12 10:40 · sessao f129f63b952d · - · - · origem=Ronald (tmux)

As duas falhas E4C foram introduzidas no f4p2. A base julgava casca e lote com todos os turnos disponíveis, inclusive a saída das 07h. A f5 passa `ate=agora` e exclui essa saída da consulta às 03h. O teste compara `relogio` esperado com `turno_aberto_relogio` recebido. `cef444531:app/ponto/turnos.py:2169`, `cef444531:app/ponto/turnos.py:3131`, `ponto/turnos.py:2116`, `ponto/turnos.py:3002`, `ponto/turnos.py:3188`, `ponto/tests/test_e4_carga_paridade.py:127`.

`lei:` Às 03h, a saída das 07h ainda não integra o fato encerrado. A entrada das 19h mantém o turno vivo e a margem de quatro horas dá o motivo `turno_aberto_relogio`. A expectativa de X às 03h conflita com a lei e deve ficar intacta nesta volta. `docs/LEIS.md:100`, `ponto/turnos.py:1959`, `ponto/turnos.py:1992`, `ponto/turnos.py:2067`, `ponto/tests/test_juiz_unico_eventos.py:1033`.

A sonda em memória reproduziu o motivo às 03h nas duas portas. Retirar `ate=agora` de ambas restaurou `relogio`, mas os mutantes existentes produziram uma falha na janela e duas na carga/D4 por encerramento antecipado. O módulo vizinho rodou 46 testes, com 45 sucessos e um erro de importação de `django.db`. E4C com Django [nao verificado]. `ponto/tests/test_juiz_unico_eventos.py:81`, `ponto/tests/test_juiz_unico_eventos.py:453`, `ponto/tests/test_juiz_unico_eventos.py:1050`, `ponto/tests/test_juiz_unico_eventos.py:1056`.

## 04/12 10:32 · sessao 1298a3a5e570 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: aplicar o prazo aos lançamentos restantes e provar os REDs por regra | onde: app/core/tests/test_smoke_retratar_1366.py:97

Os sete arquivos da cópia batem com os blobs do delta fornecido, e `bin/mao_unica.py` classifica os sete caminhos como **mão dupla**. A identidade do HEAD e da branch é [nao verificado]. O anexo registra GREEN `rc=0` e inteira `OK` com 18.813 testes, 95 skips e 46 falhas esperadas. `delta.diff:1`, `bin/mao_unica.py:220`, `red_placar.txt:1`, `inteira.txt:1`, `inteira.txt:2`.

### 1. Prazo por grupo e censo em `app/`

**Bloqueio 1.** Os quatro lançamentos do delta usam prazo por grupo. São três de 120 s, `abre()`, clique de feriado e clique de ausência, e um de 60 s, o selo Node com dublê CDP. Os caminhos Node passam pelo `spawn` do mesmo driver. O censo por chamadas de processo, executáveis e flags encontrou **28 outros lançamentos diretos de Chromium** com `subprocess.run(timeout=120)` e sem morte por grupo. `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:154`, `app/core/tests/smoke_feriado_chromium.js:18`, `app/core/tests/test_smoke_retratar_1366.py:97`.

Os 28 pontos sem prazo por grupo, com os arquivos relativos à pasta indicada:

- `app/core/tests/` — `test_smoke_retratar_1366.py:97`, `test_selo_popover_acao.py:160`, `test_smoke_clique_console_sininho.py:75`, `test_smoke_clique_comunicado_criar.py:71`, `test_smoke_clique_comunicado_encerrar.py:72`, `test_smoke_clique_comunicado_confirmar.py:72`, `test_smoke_clique_quadro_setores_api.py:79`, `test_smoke_clique_ficha_usuario_acao.py:91`, `test_smoke_clique_ficha_setor_acao.py:91`, `test_smoke_clique_feriado_form.py:75`, `test_smoke_clique_excluir_feriado.py:77`, `test_smoke_clique_grupo_criar.py:78`, `test_smoke_clique_grupo_salvar.py:85`, `test_smoke_clique_ia_perguntar.py:89`, `test_smoke_clique_criar_usuario_ad.py:77`, `test_smoke_clique_criar_setor_ad.py:76`, `test_smoke_clique_sindicato_p5h.py:86`, `test_smoke_clique_vincular_setor_usuario.py:71`.
- `app/pautas/tests/` — `test_smoke_clique_pauta_lida.py:112`, `test_smoke_clique_pauta_feita.py:95`, `test_smoke_clique_pauta_cancelar.py:91`, `test_smoke_clique_pauta_escrever.py:110`.
- `app/escala/tests/` — `test_smoke_clique_wizard_preview.py:98`, `test_smoke_clique_folga_calendario.py:197`.
- `app/chamados/tests/` — `test_smoke_clique_regularizacao_criar.py:71`, `test_smoke_clique_regularizacao_add_item.py:78`, `test_smoke_clique_regularizacao_del_item.py:68`.
- `app/ponto/tests/` — `test_smoke_clique_tipo_ausencia.py:97`.

Há também dois lançamentos de Node para avaliar JS sem navegador, ambos com `subprocess.run(timeout=60)`. O `spawn` instrumentado do selo delega a chamada do driver ao dublê. `app/core/tests/test_ia_perguntar_rbac.py:210`, `app/core/tests/test_sw_offline_fallback.py:72`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:138`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:156`.

### 2. Morte do grupo e diagnóstico

- O helper cria sessão própria e, no prazo, envia `SIGKILL` ao grupo. O selo do neto exige o `AssertionError` com o cenário `neto com pipe`, a mensagem que o neto deixou no stdout e retorno em menos de 4 s. O neto tem um alarme próprio de 6 s, então apelar para esse alarme derruba o teste. O diagnóstico do neto usa o nome do cenário. O do filho CDP inclui PID e cenário se ele continuar vivo 1 s após `fim`. Descendentes que saiam do grupo no Chromium real são [nao verificado]. `app/core/tests/smoke_processo.py:12`, `app/core/tests/smoke_processo.py:20`, `app/core/tests/smoke_processo.py:30`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:25`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:33`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:123`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:162`.
- O driver publica uma vez, envia `SIGTERM` ao filho e ignora novos dados CDP após o veredito. Antes de `fim`, o erro CDP vira `motivo`, que os leitores de feriado e ausência verificam. O `abre()` direto lê DOM e erros de console e descarta o código de saída. `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/smoke_feriado_chromium.js:47`, `app/core/tests/smoke_feriado_chromium.js:56`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:577`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`, `app/core/tests/test_smoke_chromium.py:123`.
- **Zero `try/except` novos.** Há um `try/finally` para cancelar e juntar o timer e um `suppress(ProcessLookupError)` para a corrida em que o grupo já acabou. O helper marca a expiração antes do sinal e ainda acusa o prazo nesse caso. As duas chamadas `.catch(...)` acrescentadas no JS encaminham erros a `falha`. `app/core/tests/smoke_processo.py:16`, `app/core/tests/smoke_processo.py:24`, `app/core/tests/smoke_processo.py:30`, `app/core/tests/smoke_feriado_chromium.js:80`, `app/core/tests/smoke_feriado_chromium.js:141`.

### 3. RED e mutantes

**Bloqueio 2.** O placar mostra 13 falhas em `MUT_SEM_KILL` e uma em `MUT_KILL_SO_FILHO`, a do neto com stdout aberto. Entre os 16 casos do selo, os dois `saida-prematura` ficam fora das falhas listadas de `MUT_SEM_KILL`, assim como o caso do neto. Nos dois primeiros, o dublê já saiu com código 7 antes de `fim`, então retirar o sinal do driver não afeta o contrato exercitado. O código exato dos mutantes e as asserções que produziram as 13 falhas são [nao verificado]. `red_placar.txt:2`, `red_placar.txt:16`, `red_placar.txt:17`, `app/core/tests/chromium_cdp_de_teste.py:57`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:39`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:182`.

Há uma lacuna demonstrável por leitura. Se retirar só o tratamento de `Page.navigate.result.errorText`, os casos do selo continuam com as mesmas entradas, pois o dublê só devolve `result: {}` para navegação ou retém essa resposta. Também falta entregar um erro Fetch depois de um **`fim` de sucesso**. O caso `erro-cdp-leitura-posterior` entrega o erro depois de `pronto`, mas antes da confirmação de navegação e, portanto, antes de `fim`. A execução desses mutantes específicos é [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:64`, `app/core/tests/smoke_feriado_chromium.js:82`, `app/core/tests/chromium_cdp_de_teste.py:47`, `app/core/tests/chromium_cdp_de_teste.py:62`, `app/core/tests/chromium_cdp_de_teste.py:90`.

### 4. Relógio e imports

Apliquei o detector do selo aos seis Python do delta e obtive zero ocorrências. O teste novo mede duração com `monotonic()` e usa `sleep` e alarmes para controlar o dublê. A leitura estática encontrou zero imports sem referência nos seis Python. A execução direta do Ruff é [nao verificado]. `app/core/tests/test_selo_teste_sem_relogio.py:24`, `app/core/tests/test_selo_teste_sem_relogio.py:32`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:19`, `app/ruff.toml:5`, `app/core/tests/test_contract_esmeril.py:22`.

### 5. Leitores

- `chromium_cdp_de_teste.py` é executado pelo selo de encerramento e também entra como texto no censo de portas pelo glob `*chromium*.py`. O selo passa o cenário no ambiente e o dublê usa os descritores 3 e 4 do driver. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:154`, `app/core/tests/chromium_cdp_de_teste.py:97`, `app/core/portas_da_tela.py:74`.
- `smoke_processo.py` tem quatro importadores funcionais, `test_smoke_chromium.py`, clique de ausência, clique de feriado e o selo de encerramento. O retorno preserva `returncode`, `stdout` e `stderr` para esses leitores. `app/core/tests/test_smoke_chromium.py:49`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:16`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:20`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:10`, `app/core/tests/smoke_processo.py:35`.
- `smoke_feriado_chromium.js` é executado pelos dois smokes de clique via `CHROMIUM_JS` e lido e compilado pelo selo. A leitura encontrou argumentos e formato do veredito compatíveis nesses chamadores. O único chamador encontrado de `_mede` do feriado já passa `cenario=`. O anexo da inteira dá o resultado agregado, e a execução individual de cada leitor é [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:34`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:763`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:149`, `app/core/tests/smoke_feriado_chromium.js:10`, `app/core/tests/smoke_feriado_chromium.js:39`, `inteira.txt:2`.

## 04/12 10:32 · sessao f39fa462183a · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suíte e o RED-CERTO, opus verificar a c8 | onde: bin/suite_impacto_mapa.py:86, bin/suite_impacto.py:218, bin/tests/test_suite_impacto.py:242

- O gerador atribui `F *` a módulos que usam executores externos diretamente ou pelo fecho de imports locais. Os três contratos citados no anexo ganharam `F *` na sonda da cópia. `bin/suite_impacto_mapa.py:86` `bin/suite_impacto_mapa.py:129` `bin/tests/test_suite_impacto.py:264`
- O seletor consulta `F` exato e `F *` para arquivos do `app/`, inclusive Markdown. Na sonda com diff simulado e vínculos gerados da cópia, `app/docs/MAPA-JUIZES.md` selecionou `ponto.tests.test_guardas_par_relampago`. O mapa passou a `impacto-v4` para que mapas sem esses vínculos peçam `INTEIRA`. `bin/suite_impacto.py:18` `bin/suite_impacto.py:39` `bin/suite_impacto.py:218` `app/ponto/tests/test_guardas_par_relampago.py:37`

**RED local.** Os nove métodos dirigidos deram **15 falhas de asserção e zero erros** na base. Com a cura, passaram os **33 métodos** exercitados do mapa e do seletor. A fixture de ciclo e os controles da dispensa já existente passaram na base e falharam com seus mutantes. `bin/tests/test_suite_impacto.py:242` `bin/tests/test_suite_impacto.py:293` `bin/tests/test_suite_impacto.py:347` `bin/tests/test_suite_impacto.py:441`

| Mutação em memória | Falhas |
|---|---:|
| Retirar a detecção de executores externos. `bin/tests/test_suite_impacto.py:242` `bin/tests/test_suite_impacto.py:264` | 7 |
| Detectar executores só nos módulos de entrada, ignorando helpers. `bin/tests/test_suite_impacto.py:255` | 1 |
| Restringir a geração de `F` exato a `.py`. `bin/tests/test_suite_impacto.py:303` | 1 |
| Restringir a leitura de `F` exato a `.py`. `bin/tests/test_suite_impacto.py:347` | 2 |
| Restringir a seleção por `F` exato a Python. `bin/tests/test_suite_impacto.py:347` | 2 |
| Restringir a seleção por `F *` a Python. `bin/tests/test_suite_impacto.py:347` | 2 |
| Retirar a dispensa de `app/docs/` sem leitor. `bin/tests/test_suite_impacto.py:357` | 2 |
| Dispensar todo arquivo não Python, inclusive fora de `app/docs/` e sem leitor. `bin/tests/test_suite_impacto.py:367` | 1 |
| Descartar arestas para módulos já visitados. A fixture usa duas entradas e uma fonte distinta em cada lado do ciclo. `bin/tests/test_suite_impacto.py:293` | 1 |
| Voltar a aceitar `impacto-v3`. `bin/tests/test_suite_impacto.py:441` | 1 |

O commit ficou pendente pela proibição expressa no brief. Certificação integral e publicação do mapa na pista [nao verificado]. [nao verificado]

`LEI-AKITA: origem=bin/suite_impacto_mapa.py:86 e bin/suite_impacto.py:218, testemunha=app/escala/tests/test_tripwire_fase_declarada.py:10 e app/ponto/tests/test_guardas_par_relampago.py:37, RED=bin/tests/test_suite_impacto.py:242, :255, :293, :347, :357, quem-mais-le=bin/vizinhos_da_volta.py:33 e bin/volta_intermediaria.sh:41, juizes novos=0, padrao=n/a (instrumento)`

## 04/12 10:30 · sessao 0f62fda65839 · RAMO2-HERANCA-VAO · construtor · origem=Code

Resolvi os dois conflitos da c22. O fechamento aceita `calcular_devido`, `_empresas_do_lote` e `agora`. A catraca mediu **9 pareadores, 75 derivações de dia, A1=6 e B1=72**. Os 36 testes da catraca passaram em memória, e a busca por marcadores de conflito retornou zero ocorrências. [r.md:5](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/r.md:5) · [r.md:9](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/r.md:9) [nao verificado]

**RED-CERTO.** Com dublês de ORM, o cenário do Ramo 2 passou na árvore recomposta e falhou com a guarda de `d117a1ea9`, que deixou pendentes os 300 minutos do par das 03h. O mutante apaga em memória a guarda de feriado e seu `return`. Com ele, o par das 14h também ficou pendente por 480 minutos. Na Porta, o resultado esperado na base é 4 h de HE100-feriado em vez de 8 h. O controle, o RED e o mutante no banco de teste ficam para o Code **[não verificado]**. [r.md:33](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/r.md:33)

**Arquivos tocados**

- [app/ponto/services/fechamento.py:573](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/ponto/services/fechamento.py:573)
- [app/core/tests/test_medida_turno_do_par.py:111](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/core/tests/test_medida_turno_do_par.py:111)
- [app/ponto/tests/test_feriado_um_juiz_porta.py:1240](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/ponto/tests/test_feriado_um_juiz_porta.py:1240)
- [app/ponto/tests/test_ramo2_heranca_vao.py:101](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/ponto/tests/test_ramo2_heranca_vao.py:101)
- [app/ponto/tests/feriado_um_juiz_mutantes.py:463](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/ponto/tests/feriado_um_juiz_mutantes.py:463)
- [app/r.md:1](/home/ronald/wt-codex-ramo2-heranca-vao-101859/app/r.md:1)

`LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2668 e app/ponto/motor_calculo_v2.py:1621, testemunha=dia_da_jornada publicado em app/ponto/motor_calculo_v2.py:2667, RED=app/ponto/tests/test_feriado_um_juiz_porta.py:1240 e app/ponto/tests/test_ramo2_heranca_vao.py:101 com mutante em app/ponto/tests/feriado_um_juiz_mutantes.py:463, quem-mais-le=app/ponto/services/espelho.py:418 e app/ponto/services/dia_pago.py:132, juizes novos=0, padrao=Single Source of Truth`

## 04/12 10:30 · sessao b9bb38e50064 · RAZAO-DA-SOBRA · construtor · origem=Code

A c8 está na cópia. O [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:1) contém a triagem das 24 linhas, os arquivos tocados e as provas locais.

- O GET de justificativas lê os abertos publicados pelo espelho mensal, inclusive FT. O mutante que repõe `len(E) > len(S)` voltou a oferecer um dia fechado e a omitir a FT aberta. [API](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:2018) · [RED](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:68) [nao verificado]
- O PDF recorta as datas às linhas impressas. O mutante que copia a lista inteira do espelho voltou a incluir hoje. [PDF](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/pdf_espelho.py:521) · [RED](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:265)
- Dos 24 registros, 11 são de `test_feriado_um_juiz`. A sonda isolou a consulta introduzida pela c3 que escapava do dublê. A fixture passou a alimentar essa fronteira com as asserções originais. [Ferido e prova](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:33) · [Fixture](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_feriado_um_juiz.py:388) [nao verificado]

Passaram **52 testes em memória e 43 selos com a base de asserções do `unittest`**. A sonda do calendário confirmou a retirada da montagem completa do espelho. O delta SQL, os três tetos, a suíte Django e a certificação por Code e opus ficam [nao verificado]. [Medição e verificação](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:50) [nao verificado]

## 04/12 10:23 · sessao 266f4a24f60e · TELA-LINK-CALENDARIO · leitura · origem=Code

RESUMO: achado | proximo: reproduzir o RED da ida e do Voltar | onde: app/templates/colaboradores/partials/_calendario_grade.html:115

## 1. Onde a origem se perde

**A ida e a volta falham em pontos independentes.** A ficha carrega o calendário por HTMX, e o parcial inclui `_calendario_grade.html`. A pílula do dia é um `<a>` renderizado pelo Django com `{% url 'chamados:detalhe_local' dia.ticket_falta.pk %}`. Ela emite `/chamados/local/<pk>/` sem query. A rota curta `/chamados/<id>/` é outra entrada. [app/templates/colaboradores/detalhe.html:213](/home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/templates/colaboradores/detalhe.html:213) · [app/templates/colaboradores/calendario_partial.html:68](/home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/templates/colaboradores/calendario_partial.html:68) · [app/templates/colaboradores/partials/_calendario_grade.html:115](/home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/templates/colaboradores/partials/_calendario_grade.html:115) · `app/chamados/urls.py:12,15`.

**O juiz lê `contexto_volta`.** É um envelope com `destino` e, quando presentes, filtros, colaborador, mês, ano, competência, posição e âncora. A leitura vem de `POST` numa requisição POST e de `GET` nas demais. Sem envelope, a precedência legada é `next_url`, `next`, `volta`, `voltar`. A tag `{% voltar %}` chama `destino_volta`. As tags `envelope_volta` e `next_para` empacotam a origem, e `next_para` hoje a deriva de `request.get_full_path()`. `app/core/respostas.py:32–44,76–106` · `app/core/templatetags/nav_extras.py:38–70` · `app/docs/CORTES.md:663`.

**A Central é escolhida antes de qualquer consulta ao juiz.** O detalhe local chama `url_chamados request.user` e entrega o resultado direto ao `href` do parcial `_voltar.html`. A tag escolhe `/chamados/painel/` para `is_staff` e `/chamados/meu-atendimento/` para os demais. Por isso, mesmo com um `contexto_volta` válido na ida, o botão atual continuaria apontando para a Central no caso staff. O detalhe GLPI repete o desenho. [app/templates/chamados/detalhe_local.html:12](/home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/templates/chamados/detalhe_local.html:12) · `app/core/templatetags/url_perfil.py:13–17` · `app/templates/core/_voltar.html:6` · `app/templates/chamados/detalhe.html:9`.

O relato registra o chamado 36424 em 01/11 para `col246` e o repouso `aea235ee5`. A matrícula é um campo distinto do PK que a rota recebe. A associação da matrícula 1219 com esse registro, o clique de 04/12 e o hash efetivo da cópia ficaram [nao verificado]. `app/docs/RELATO.md:597,17000` · `app/colaboradores/models.py:302` · `app/colaboradores/views.py:2013–2014`.

## 2. RED proposto

**Arquivo sugerido** `app/colaboradores/tests/test_volta_calendario_chamado.py`, classe `VoltaCalendarioChamadoTest(TestCase)`. A fixture usa um usuário staff/superuser autenticado, uma colaboradora com empresa, praça e posto e um único chamado local vivo, com `ticket_id_glpi` nulo e `contexto_json.data_turno = '2026-11-01'`. O teste existente de ticket fornece o modelo da fixture. A projeção do calendário encontra o chamado pelo dia e pelo estado vivo, independentemente de batidas ou disputa. `app/colaboradores/tests/test_calendario_ticket_falta.py:11–42` · `app/colaboradores/tests/test_calendario_sete_colunas.py:110–122,134–145` · `app/colaboradores/services/calendario.py:497–511,817` · `app/chamados/views.py:353–366`.

1. **`test_pilula_carrega_a_origem_da_competencia`**. Fazer GET real de `colaboradores:calendario_ponto` com `mes=11&ano=2026&modo=competencia`. Extrair o `href` da pílula de 01/11 e separar caminho e query. O caminho deve resolver para `chamados:detalhe_local` da fixture. A query deve conter `contexto_volta`, cujo destino efetivo deve ser a ficha da mesma colaboradora com `mes=11`, `ano=2026` e `modo=competencia`. O perfil lê esses filtros ao carregar o calendário. Falha prevista hoje na presença do envelope. `app/colaboradores/views.py:2005–2019,2039` · `app/templates/colaboradores/partials/_calendario_grade.html:115` · `app/templates/colaboradores/detalhe.html:215` · `app/templates/core/_drawer_generico.html:144–150`.
2. **`test_detalhe_honra_a_origem_da_competencia`**. Abrir o detalhe com origem conhecida, usando o empacotador existente para preparar a entrada do teste. Extrair o `href` do botão do cabeçalho e comparar rota, PK e filtros com a ficha esperada. O teste independente expõe a falha do botão mesmo quando o teste da ida para no primeiro assert. No percurso integrado, seguir o `href` real da pílula e depois o `href` do “Voltar”. Falha prevista hoje no caminho de retorno, que é a Central para o usuário da fixture. `app/core/templatetags/nav_extras.py:51–56` · `app/chamados/views.py:547–549` · `app/templates/chamados/detalhe_local.html:12` · `app/templates/core/_voltar.html:6`.

RED descrito por leitura, com execução do percurso Django/Chromium [nao verificado].

## 3. Censo dos links e aberturas

Unidade de contagem é o **ponto que emite a URL ou dispara a abertura** nos templates de produção e no JS. Uma linha repetida em cards, um parcial reutilizado e vários botões que chamam o mesmo emissor contam uma vez cada. A coluna “Juiz” indica se `destino_volta` participa do caminho indicado. Parâmetros de seleção como `foco`, `colab_id` e `modo` são mostrados como seleção do destino. `app/templates/chamados/painel_gestao.html:493–498,531–537` · `app/templates/folha/_retrato_o_que_fazer.html:70–79` · `app/core/respostas.py:76–106`.

| Grupo | Pontos | Evidência |
|---|---:|---|
| Detalhe, foco num chamado e painel de chamado individual | 12 | `app/templates/colaboradores/partials/_calendario_grade.html:115` · `app/templates/ponto/espelho.html:236` · `app/templates/ponto/turnos_abertos.html:135` · quadro abaixo |
| Âncoras para seções ou ações GET de `/chamados/` | 35 | `app/templates/base.html:173` · `app/templates/chamados/detalhe_local.html:209` · quadro abaixo |
| Fio, gavetas e navegação interna via JS ou HTMX | 21 | `app/templates/chamados/painel_gestao.html:416,496,531` · quadro abaixo |
| Montagem em JS estático | 0 na leitura | `app/static/sw.js:88–108` · `app/static/js/geo-colab-map.js:48` |
| **Universo de links e aberturas** | **68** | Soma dos três quadros |
| GET auxiliares de dados | 3 | `app/templates/chamados/painel_gestao.html:14,302` · `app/templates/core/_copiloto.html:16,228` |
| **Universo ampliado com GET auxiliares** | **71** | **68 + 3** |

### Detalhe, foco e painel individual — 12 pontos

| Ponto | Página que provoca a abertura e destino | Origem transportada / juiz |
|---|---|---|
| `app/templates/colaboradores/partials/_calendario_grade.html:115` | Ficha/aba Espelho, diagnóstico e relatório de Furos → detalhe local. Includes em `app/templates/colaboradores/calendario_partial.html:68`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:35`, `app/templates/relatorios/furos.html:42`. | Sem origem. Não. |
| `app/templates/colaboradores/partials/_drawer_diagnostico.html:8` | Diagnóstico → detalhe local de `falha_url`, produzido em `app/colaboradores/services/drawer.py:125–130`. | Sem origem. Não. |
| `app/templates/chamados/partials/_busca_arquivados.html:41` | Arquivo da Central → detalhe local. Abertura em `app/templates/chamados/painel_gestao.html:416`. | Sem origem. Não. |
| `app/templates/chamados/partials/_meus_arquivados.html:27` | Meu Atendimento → Meu Arquivo → detalhe local. Abertura em `app/templates/chamados/meu_atendimento.html:45`. | Sem origem. Não. |
| `app/templates/chamados/partials/tabela_chamados.html:43` | Lista parcial GLPI → detalhe GLPI. A rota está registrada em `app/chamados/urls.py:14` e renderiza em `app/chamados/views.py:309–337`. O relato registra a ausência de chamador em template/JS. `app/docs/RELATO.md:10620`. | Sem origem. Não. |
| `app/templates/chamados/fio_colaborador.html:287` | Fio completo → detalhe GLPI. | Sem origem. Não nesse link. |
| `app/templates/chamados/partials/modal_fio.html:723` | Modal do fio → detalhe GLPI em nova aba. | Sem origem. Não. |
| `app/templates/chamados/partials/painel_chamado_turno.html:87` | Painel lateral aberto por Turnos Abertos ou pelo Retrato → “Abrir página completa”, detalhe local. `app/templates/ponto/turnos_abertos.html:135` · `app/folha/portas_retencao.py:54–55`. | Sem origem. Não. |
| `app/templates/ponto/espelho.html:236` | Espelho → Central com colaborador, chamado em foco e âncora. | Só seleção do destino. Não. |
| `app/templates/core/_copiloto.html:403,565,573` | Pauta ancorada em chamado → Central com `foco` e `pauta`. | Só seleção do destino. Não. |
| `app/templates/ponto/turnos_abertos.html:78,135–137` | Clicar no turno → GET e injeção do painel lateral do chamado. Render em `app/chamados/views.py:341–350`. | Sem origem. Não. |
| `app/templates/folha/_retrato_o_que_fazer.html:71–79` | “O que fazer” na gaveta do Retrato → painel do chamado causal ou modal do fio, pelo mesmo handler com `p.href`. Fontes em `app/folha/portas_retencao.py:55,175–181` e `app/folha/retrato_folha.py:999–1002,1021–1050`. | Sem origem. Não. |

### Âncoras para outras rotas do namespace — 35 pontos

As linhas agrupam emissores com o mesmo comportamento. Cada número de linha é um ponto, salvo indicação de ramo na mesma âncora.

| Pontos | Origem da navegação e destino | Juiz |
|---|---|---|
| `app/templates/base.html:173` | Menu da casca de gestão → Central. | Não. |
| `app/templates/chamados/form_abertura.html:7` · `app/templates/chamados/detalhe.html:9` · `app/templates/chamados/detalhe_local.html:12` | Abertura e detalhes → Central ou Meu Atendimento pelo perfil. | Não. |
| `app/templates/chamados/detalhe_local.html:209` | Detalhe local → `ir_para_ausencia`. O GET registra ciência e encaminha para Ausências, ou volta ao detalhe na recusa de acesso. `app/chamados/views.py:1512–1537`. | Não. |
| `app/templates/chamados/disputa_admin.html:6` · `app/templates/chamados/fio_colaborador.html:12,18` | Disputas → fio. Fio → Disputas ou Regularização. | Não nessas idas. |
| `app/templates/chamados/regularizacao_editar.html:74` · `app/templates/chamados/regularizacao_painel.html:38,45` | Lote → painel de regularização. Painel → lote ou fio. | Não. |
| `app/templates/chamados/meu_atendimento.html:48,122,139` · `app/templates/chamados/painel_gestao.html:14` · `app/templates/chamados/partials/tabela_chamados.html:61` | Meu Atendimento, Central e tabela GLPI vazia → abertura. | Não. |
| `app/templates/core/_d2_alertas.html:13` · `app/templates/core/_painel_card.html:45,70` | Alerta de emergência e badges de posto/colaborador → Central, com busca nos badges. | Não. |
| `app/templates/core/dashboard2.html:130,137` · `app/templates/core/dashboard_colaborador.html:81,97,121` · `app/templates/core/dashboard_colaborador_v2.html:66,78,82` | Dashboards → Meu Atendimento, abertura ou regularização. | Não. |
| `app/templates/ponto/bater_ponto.html:167,197` · `app/templates/ponto/partials/painel_justificativa.html:80,102` | Bater ponto → abertura. Painel da justificativa → Central filtrada ou abertura. | Não. |
| `app/templates/escala/cadastro_x_realidade.html:31` | Cadastro × Realidade → Central do colaborador nas assinaturas C10/A10. `app/escala/services/cadastro_realidade.py:15,782–784,808–809`. | Não. |
| `app/templates/chamados/fio_colaborador.html:10` | “Voltar” do fio → origem recebida ou Central. | Sim, na view. `app/chamados/views.py:686–704`. |
| `app/templates/comunicados/console.html:5` | “Voltar” do console → Central quando veio de Chamados. | Sim, na view, inclusive no apelido `chamados`. `app/comunicados/views.py:94–101,123–128`. |
| `app/templates/colaboradores/detalhe.html:9` | “Voltar” da ficha → fio quando entrou pelo histórico de espelhos do fio. O histórico põe `next` à mão na ida. `app/templates/chamados/fio_colaborador.html:42–43`. | Sim, via `{% voltar %}` na ficha. `app/core/templatetags/nav_extras.py:38–42`. |

### Fio, gavetas e navegação interna — 21 pontos

| Pontos | Origem da navegação e destino | Origem transportada / juiz |
|---|---|---|
| `app/templates/chamados/painel_gestao.html:531` | Central → modal do fio. A lista, o resumo e o Raio-X passam o colaborador e, quando disponível, o chamado em foco. `app/templates/chamados/partials/_lista_chamados.html:42` · `app/templates/chamados/partials/_lista_resumo.html:53,60` · `app/templates/chamados/painel_gestao.html:537,625`. | Sem origem no GET. Não. |
| `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119,122` | Fila VA/VT → modal do fio em `modo=beneficio`. | Sem origem no GET. Não. |
| `app/templates/chamados/painel_gestao.html:493–496` | Central → ficha completa do fio. | `next` manual com `pathname+search`. Juiz no destino, em `app/chamados/views.py:689`. |
| `app/templates/chamados/painel_gestao.html:408` | Central → mesma página, trocando lista/resumo. | Query da tela. Não. |
| `app/templates/chamados/painel_gestao.html:14,416,633` · `app/templates/chamados/meu_atendimento.html:45` | Central → prévia em lote, arquivo ou Raio-X. Meu Atendimento → Meu Arquivo. | Sem origem. Não. |
| `app/templates/chamados/partials/_raiox_lente.html:5` · `app/templates/chamados/partials/_busca_arquivados.html:64` · `app/templates/chamados/partials/_meus_arquivados.html:45` | Recarga do Raio-X ou da busca dentro da gaveta. | Filtros da consulta. Não. |
| `app/templates/chamados/painel_gestao.html:128,157,170,180,448,674` | Central → recarga HTMX da lista por busca, urgência, empresa, praça, verbo ou limpeza do colaborador. | Filtros da consulta. Não. |
| `app/templates/chamados/partials/_lista_resumo.html:12,17` · `app/templates/chamados/partials/_paginacao_chamados.html:6,11` | Central → anterior/próxima no resumo e na lista. | Filtros e página. Não. |

Os três GET auxiliares são contagem do lote, placar e proposta do Copiloto, todos sem origem de volta. No modal, os `action` de detalhe local são POST. Quatro deles carregam o campo `contexto_volta` para a captura do formulário. Já a resposta rápida do painel de Turnos faz POST sem esse campo. Esses caminhos de ação explicam ocorrências adicionais na busca textual. `app/templates/chamados/painel_gestao.html:14,302` · `app/templates/core/_copiloto.html:16,208,228` · `app/templates/chamados/partials/modal_fio.html:588–589,604–605,613–614,636–637` · `app/templates/chamados/partials/painel_chamado_turno.html:68–82` · `app/templates/core/_posicao_volta.html:54–56,94–107`.

## 4. A catraca da TELA

- **Templates.** `test_templates_leem_a_volta_pela_tag` percorre `app/templates/**/*.html`, extrai expressões Django e acusa leituras cruas de `request.GET` ou `request.POST` para os cinco nomes de volta. Um `{% url %}` sem envelope, um `_voltar.html` alimentado direto pelo padrão e um `fetch` com URL literal passam por essa verificação. JavaScript dentro de `<script>` só entra no teste se tiver uma expressão Django que case com o padrão. `app/core/tests/test_selo_volta_ao_contexto.py:11–14,172–185`.
- **Portas Python.** `test_catraca_por_identidade_e_ramo` segue por AST os retornos e delegações das 75 identidades cadastradas. Verifica saídas HTTP e a passagem por `resposta_acao` com `volta_padrao` nos ramos migrados. Outro método coteja as 75 identidades com 76 entradas do URLconf de CI. Os dois métodos de leitura estática rodaram e passaram. `app/core/tests/test_selo_volta_ao_contexto.py:86–168,172–212`.
- **Como fazer morder.** Reaproveitar a extração de `.js`, `<script>` e handlers inline de `core/selo_js.py`, preservando os offsets de origem. Ligar cada abertura que exige retorno ao ponto de navegação ou de carregamento do fragmento. Seguir URLs dadas por variável, `dataset` ou HTML, como `p.href` do Retrato. Para a pílula, para `location` e para um painel injetado, o selo deve rejeitar a variante que perde o envelope ou o monta manualmente. O teste de clique deve seguir a URL efetiva e conferir o `href` do “Voltar”, cobrindo tanto a emissão quanto o consumo. Usar o transporte de contexto existente com `destino_volta` como autoridade. `app/core/selo_js.py:26–29,42–46,59–71` · `app/templates/folha/_retrato_o_que_fazer.html:71–79` · `app/core/tests/test_volta_ao_contexto_chromium.py:11` · `app/docs/CORTES.md:663`.

## 5. Contraexemplos e leitores afetados

| Contraexemplo | O que a correção precisa provar e quem lê |
|---|---|
| **A ficha abriu em dezembro e a seta HTMX levou a novembro.** | O retorno usa os filtros da grade efetivamente exibida. As setas trocam o fragmento sem atualizar a URL da janela. O produtor já publica `mes`, `ano`, `modo`, intervalo e `dia`. Exercitar também `competencia`, segunda quinzena, semana e intervalo customizado. `app/templates/colaboradores/calendario_partial.html:42–68` · `app/colaboradores/services/calendario.py:232–279,906–919`. |
| **Mesma pílula na aba Espelho, no diagnóstico ou em Furos.** | A ficha é uma página e `calendario_ponto` é um parcial. A aba Espelho reabre com `_abrir_volta=calendario-<pk>` no hospedeiro, que reaplica a query. O diagnóstico inclui a grade em fita e tem o link independente `falha_url`. Furos usa `include … only`, que hoje entrega só `dias` e `resumo`. Usar `next_para` sozinho nesses três includes pode apontar para o endpoint do fragmento ou emitir a URL sem origem quando o `request` não chega. `app/colaboradores/views.py:2005–2006,2039` · `app/templates/core/_drawer_generico.html:93–115,144–166` · `app/templates/colaboradores/partials/painel_colaborador.html:182` · `app/templates/colaboradores/partials/_drawer_diagnostico.html:8,35` · `app/templates/relatorios/furos.html:42` · `app/core/templatetags/nav_extras.py:51–70`. |
| **Acesso direto, `app=1`, GLPI e alias curto de um chamado local.** | Cobrir o padrão por perfil no acesso direto e a condição que esconde o botão com `app=1`. Mesmo com origem na query, o detalhe GLPI hoje ignora a entrada. O alias curto de um chamado local redireciona por PK e perde a query antes do detalhe. A validação de destino já tem prova para entrada externa e URL do próprio host. `app/core/templatetags/url_perfil.py:13–17` · `app/templates/core/_voltar.html:6` · `app/templates/chamados/detalhe.html:9` · `app/chamados/views.py:213–216` · `app/core/tests/test_destino_volta.py:16–71`. |
| **A pílula passa a ter query e o selo antigo deixa de reconhecê-la.** | O teste atual exige o `href` nu na regex e numa asserção literal. Seu contrato sobre a presença da pílula pode comparar o `path`. O RED novo deve conferir o envelope e o retorno efetivo. `app/colaboradores/tests/test_calendario_mostra_o_carro.py:68–85,186–191`. |
| **Reuso de `volta_url`, do empacotador ou do juiz.** | `volta_url` da view do calendário e do diagnóstico abastece formulários de feriado, inversão/retrato e Resolver dia. O capturador compartilhado atua em formulários e HTMX nas duas cascas. `next_para` já serve Ranking de Furos. O juiz também atende o POST do detalhe, fio, comunicados, ausências e WebView. A mudança proposta liga o `href` da pílula e o botão do detalhe ao contrato existente. `app/colaboradores/views.py:2029–2038` · `app/colaboradores/services/drawer.py:162` · `app/templates/colaboradores/partials/_calendario_grade.html:98,135,140` · `app/templates/base.html:400` · `app/templates/base_app.html:155` · `app/templates/relatorios/ranking_furos.html:69` · `app/chamados/views.py:413–415,689` · `app/comunicados/views.py:98` · `app/ponto/views.py:728` · `app/core/views.py:1273` · `app/api/views.py:3068`. |

`LEI-AKITA: origem=app/templates/colaboradores/partials/_calendario_grade.html:115, testemunha=app/core/respostas.py:76, RED=VoltaCalendarioChamadoTest proposto [nao verificado], quem-mais-le=ficha/aba Espelho, diagnóstico, Furos e leitores da tabela acima, juizes novos=0, padrao=single source of truth` · `CLAUDE.md:57–64` · `app/docs/PLANO-PADROES.md:53–59`.

## 04/12 10:23 · sessao 7b50de3412e7 · E4C-F8-FILA-POS-POUSO · sonda · origem=Code

RESUMO: vermelho | proximo: apurar as divergências de marco e repetir a sonda em leitura | onde: app/chamados/services/materializacao.py:595

A sonda fica **inconclusiva** pela regra do pedido. O recorte contém 17 registros `ERROR`, todos da operação `tipo_marco_divergente`, e imprime os três `TOTAL`. Nesse ramo, o código cria a `Exception` para registrar a divergência e segue até o `return`. O logger usa `exc_info=True`, o que explica `NoneType: None` nessas linhas. O código de saída, o isolamento `REPEATABLE READ` e a confirmação independente em produção ficam [nao verificado]. [materializacao.py:595](app/chamados/services/materializacao.py#L595) · [observ.py:79](app/core/observ.py#L79) · [sonda_leitura.sh:249](bin/sonda_leitura.sh#L249)

## 1. Saída crua por empresa

Transcrição literal das linhas de dados e dos totais do recorte fornecido. O código da `sonda.py` identificada pelo envelope fica [nao verificado]. [sonda_leitura.sh:219](bin/sonda_leitura.sh#L219)

**Empresa 2**

```text
empresa=2 colab=265 dia=2026-10-31 pergunta=52184 tipo_resposta=escolha motivo=batida_fora_escala_grave segura_folha=sim
empresa=2 colab=277 dia=2026-10-28 pergunta=51243 tipo_resposta=hora motivo=intervalo_saida segura_folha=nao
empresa=2 colab=288 dia=2026-10-22 pergunta=48871 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=288 dia=2026-10-30 pergunta=51876 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=300 dia=2026-10-22 pergunta=48877 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=nao
empresa=2 colab=363 dia=2026-10-22 pergunta=48891 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=407 dia=2026-10-21 pergunta=47199 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=407 dia=2026-10-29 pergunta=51727 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=407 dia=2026-11-02 pergunta=53458 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=446 dia=2026-10-24 pergunta=49867 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=451 dia=2026-10-21 pergunta=46703 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=451 dia=2026-10-23 pergunta=49422 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=451 dia=2026-10-25 pergunta=50179 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=451 dia=2026-10-27 pergunta=50883 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=516 dia=2026-10-22 pergunta=49125 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=552 dia=2026-11-14 pergunta=58093 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=583 dia=2026-10-25 pergunta=50223 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=583 dia=2026-10-25 pergunta=50224 tipo_resposta=hora motivo=intervalo_saida segura_folha=sim
empresa=2 colab=583 dia=2026-10-25 pergunta=50225 tipo_resposta=hora motivo=intervalo_volta segura_folha=sim
empresa=2 colab=612 dia=2026-10-28 pergunta=51200 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=622 dia=2026-10-24 pergunta=49931 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=723 dia=2026-10-22 pergunta=49020 tipo_resposta=hora motivo=intervalo_volta segura_folha=nao
empresa=2 colab=723 dia=2026-10-26 pergunta=50389 tipo_resposta=hora motivo=intervalo_volta segura_folha=nao
empresa=2 colab=787 dia=2026-10-23 pergunta=49527 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=789 dia=2026-10-25 pergunta=50273 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=821 dia=2026-10-24 pergunta=49637 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=924 dia=2026-10-22 pergunta=49060 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=961 dia=2026-10-24 pergunta=49628 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=964 dia=2026-10-23 pergunta=49567 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=967 dia=2026-10-21 pergunta=47154 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=967 dia=2026-10-22 pergunta=49092 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=981 dia=2026-10-23 pergunta=49149 tipo_resposta=escolha motivo=batida_fora_escala_grave segura_folha=nao
empresa=2 colab=1014 dia=2026-11-01 pergunta=53012 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=1014 dia=2026-11-03 pergunta=53365 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
TOTAL empresa=2 passivo_sem_linha=34
```

**Empresa 3**

```text
empresa=3 colab=129 dia=2026-10-25 pergunta=50169 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=3 colab=152 dia=2026-10-25 pergunta=50171 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=nao
empresa=3 colab=152 dia=2026-10-25 pergunta=50172 tipo_resposta=hora motivo=intervalo_saida segura_folha=nao
empresa=3 colab=152 dia=2026-10-25 pergunta=50173 tipo_resposta=hora motivo=intervalo_volta segura_folha=nao
empresa=3 colab=152 dia=2026-10-25 pergunta=50174 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=3 colab=502 dia=2026-10-28 pergunta=51185 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=3 colab=752 dia=2026-10-21 pergunta=46724 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=nao
empresa=3 colab=996 dia=2026-10-21 pergunta=46755 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
TOTAL empresa=3 passivo_sem_linha=8
```

**Empresa 4**

```text
TOTAL empresa=4 passivo_sem_linha=0
```

## 2. Contagem por empresa e `segura_folha`

Contagem por linha do recorte transcrito. O universo impresso é **42**, pela soma `34 + 8 + 0`. A completude desse universo em produção fica [nao verificado].

| Empresa | `sim` | `nao` | `TOTAL` |
|---|---:|---:|---:|
| 2 | 23 | 11 | 34 |
| 3 | 3 | 5 | 8 |
| 4 | 0 | 0 | 0 |
| **Universo** | **26** | **16** | **42** |

## 3. col407 em 29/10

**Aparece com `segura_folha=sim`** no recorte da empresa 2, em `2026-10-29`, pergunta `51727`, `tipo_resposta=hora` e `motivo=saida_sem_entrada`. O aval também registra essa pergunta como bloqueio da competência 11. [PROMPTS.md:3483](app/docs/PROMPTS.md#L3483)

## 4. Erros literais

O recorte traz 17 pares `ERROR` / `NoneType: None`, transcritos abaixo. Traceback adicional e erro terminal da sonda ficam [nao verificado]. [materializacao.py:598](app/chamados/services/materializacao.py#L598) · [observ.py:79](app/core/observ.py#L79)

```text
2026-12-04 10:18:24,304 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=59773 resposta=21:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,305 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=59775 resposta=21:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,306 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=orfao_14h pergunta_id=58591 resposta=18:28 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,310 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=60580 resposta=02:38 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,327 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=57984 resposta=15:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,338 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=50176 resposta=17:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,339 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=55541 resposta=17:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,339 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=orfao_14h pergunta_id=55584 resposta=01:01 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,349 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=58762 resposta=06:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,357 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_volta pergunta_id=58519 resposta=21:00 tipo_pelo_motivo=E causa=Exception('marcos_faltantes=E x ata=S')
NoneType: None
2026-12-04 10:18:24,371 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_volta pergunta_id=60538 resposta=18:00 tipo_pelo_motivo=E causa=Exception('marcos_faltantes=E x ata=S')
NoneType: None
2026-12-04 10:18:24,411 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=56712 resposta=14:03 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,412 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_volta pergunta_id=60031 resposta=13:02 tipo_pelo_motivo=E causa=Exception('marcos_faltantes=E x ata=S')
NoneType: None
2026-12-04 10:20:57,107 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=orfao_14h pergunta_id=56940 resposta=13:03 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:20:57,115 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_volta pergunta_id=59341 resposta=05:07 tipo_pelo_motivo=E causa=Exception('marcos_faltantes=E x ata=S')
NoneType: None
2026-12-04 10:20:57,117 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=54251 resposta=15:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:20:57,123 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=58307 resposta=14:30 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
```

## 04/12 10:22 · sessao c86965c13459 · - · - · origem=Ronald (tmux)

- A pílula do calendário usa `{% url 'chamados:detalhe_local' dia.ticket_falta.pk %}` e abre `/chamados/local/<pk>/` sem origem. O próprio “Voltar” de `detalhe_local.html` recebe a rota fixa da tag `url_chamados`, que retorna Central para staff e Meu Atendimento para os demais. O detalhe GLPI usa a mesma tag. O alias `/chamados/<id>/` ainda redireciona chamados locais sem repassar a query. `app/templates/colaboradores/partials/_calendario_grade.html:115`, `app/chamados/urls.py:12`, `app/chamados/urls.py:15`, `app/templates/chamados/detalhe_local.html:12`, `app/templates/chamados/detalhe.html:9`, `app/core/templatetags/url_perfil.py:13`, `app/chamados/views.py:214`.
- O juiz lê primeiro `contexto_volta`, com `destino` no envelope, e aceita como legado `next_url`, `next`, `volta`, `voltar`. A tag `voltar` consulta o juiz. A tag `next_para` serializa a origem de `request.get_full_path()`, que no calendário HTMX é a rota do fragmento. `app/core/respostas.py:32`, `app/core/respostas.py:37`, `app/core/respostas.py:76`, `app/core/templatetags/nav_extras.py:38`, `app/core/templatetags/nav_extras.py:52`, `app/core/templatetags/nav_extras.py:60`, `app/colaboradores/views.py:2039`.
- RED sugerido em `app/colaboradores/tests/test_volta_chamado_calendario.py`, classe `VoltaChamadoCalendarioTest` [nao verificado]. Fixture com gestor autenticado, empresa/posto/colaborador e um chamado sem GLPI, vivo, associado a `data_turno=2026-11-01`. GET no calendário da pessoa em `mes=11&ano=2026&modo=mes`, extrair o href real do chamado e conferir o envelope, abrir exatamente esse href e conferir o destino do “Voltar”. A ficha completa, com a mesma competência na query, carrega o calendário no lugar habitual. A segunda asserção também pode ser exercitada diretamente com um envelope válido para isolar a falha do detalhe. `app/colaboradores/tests/test_calendario_sete_colunas.py:112`, `app/colaboradores/tests/test_calendario_sete_colunas.py:138`, `app/colaboradores/services/calendario.py:497`, `app/chamados/views.py:357`, `app/templates/colaboradores/detalhe.html:215`, `app/templates/core/_drawer_generico.html:144`. O selo da pílula existente fixa o href puro e deve comparar o path sem apagar a prova nova da query. `app/colaboradores/tests/test_calendario_mostra_o_carro.py:68`, `app/colaboradores/tests/test_calendario_mostra_o_carro.py:186`.

| Universo principal | Pontos | Origem e juiz |
|---|---:|---|
| Detalhe local | 5 | Calendário `app/templates/colaboradores/partials/_calendario_grade.html:115`, diagnóstico `app/templates/colaboradores/partials/_drawer_diagnostico.html:8` com reverse em `app/colaboradores/services/drawer.py:128`, arquivo da Central `app/templates/chamados/partials/_busca_arquivados.html:41`, arquivos pessoais `app/templates/chamados/partials/_meus_arquivados.html:27`, painel de turno `app/templates/chamados/partials/painel_chamado_turno.html:87`. Todos sem origem e sem passagem pelo juiz. |
| Detalhe GLPI | 3 | Fio completo `app/templates/chamados/fio_colaborador.html:287`, modal do fio `app/templates/chamados/partials/modal_fio.html:723`, tabela legada `app/templates/chamados/partials/tabela_chamados.html:43`. Todos sem origem e sem passagem pelo juiz. A tabela é renderizada em `app/chamados/views.py:309` e `app/chamados/views.py:334`, via rota direta `app/chamados/urls.py:14`, registrada como sem chamador template/JS em `app/docs/RELATO.md:10620`. |
| Central com chamado em foco | 2 | Espelho `app/templates/ponto/espelho.html:236`; Pauta no copiloto `app/templates/core/_copiloto.html:565` com navegação `app/templates/core/_copiloto.html:573`. Levam ID/foco, sem origem e sem juiz. |
| Painel de chamado individual | 2 | Turnos Abertos `app/templates/ponto/turnos_abertos.html:135`; Retrato da Folha `app/templates/folha/_retrato_o_que_fazer.html:72`, com URL do painel em `app/folha/portas_retencao.py:55` e `app/folha/portas_retencao.py:175`. O mesmo ponto do Retrato pode abrir modal de fio `app/folha/retrato_folha.py:1000`, `app/folha/retrato_folha.py:1022`. Sem origem e sem juiz. |
| **Subtotal principal** | **12** | Pontos construtores, por evidências das linhas acima. |

| Demais entradas GET de Chamados | Pontos | Referências |
|---|---:|---|
| Âncoras explícitas | 28 | Menu/Central `app/templates/base.html:173`, `app/templates/core/_d2_alertas.html:13`, `app/templates/core/_painel_card.html:45`, `app/templates/core/_painel_card.html:70`; disputa, fio e regularização `app/templates/chamados/disputa_admin.html:6`, `app/templates/chamados/fio_colaborador.html:12`, `app/templates/chamados/fio_colaborador.html:18`, `app/templates/chamados/regularizacao_editar.html:74`, `app/templates/chamados/regularizacao_painel.html:38`, `app/templates/chamados/regularizacao_painel.html:45`; abertura `app/templates/chamados/meu_atendimento.html:48`, `app/templates/chamados/meu_atendimento.html:122`, `app/templates/chamados/meu_atendimento.html:139`, `app/templates/chamados/painel_gestao.html:14`, `app/templates/chamados/partials/tabela_chamados.html:61`; dashboards `app/templates/core/dashboard2.html:130`, `app/templates/core/dashboard2.html:137`, `app/templates/core/dashboard_colaborador.html:81`, `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador.html:121`, `app/templates/core/dashboard_colaborador_v2.html:66`, `app/templates/core/dashboard_colaborador_v2.html:78`, `app/templates/core/dashboard_colaborador_v2.html:82`; ponto/justificativa `app/templates/ponto/bater_ponto.html:167`, `app/templates/ponto/bater_ponto.html:197`, `app/templates/ponto/partials/painel_justificativa.html:80`, `app/templates/ponto/partials/painel_justificativa.html:102`; ação GET que termina em Ausências `app/templates/chamados/detalhe_local.html:209`, `app/chamados/views.py:1512`. Sem origem e sem juiz. |
| Âncoras indiretas | 7 | Sem juiz na abertura `app/templates/chamados/form_abertura.html:7`, detalhes `app/templates/chamados/detalhe_local.html:12`, `app/templates/chamados/detalhe.html:9` e Cadastro x Realidade `app/templates/escala/cadastro_x_realidade.html:31` com `app/escala/services/cadastro_realidade.py:15`, `app/escala/services/cadastro_realidade.py:784`, `app/escala/services/cadastro_realidade.py:809`. Com juiz nos retornos do fio `app/templates/chamados/fio_colaborador.html:10`, `app/chamados/views.py:689`; Comunicados `app/templates/comunicados/console.html:5`, `app/comunicados/views.py:94`; ficha do colab quando iniciada no fio `app/templates/colaboradores/detalhe.html:9`, `app/templates/chamados/fio_colaborador.html:43`. |
| Navegações JS de página | 2 | Modo da própria Central `app/templates/chamados/painel_gestao.html:408`, sem juiz; Central → fio completo `app/templates/chamados/painel_gestao.html:496`, `next` feito no JS e juiz só na chegada `app/chamados/views.py:689`. |
| Gavetas do fio | 2 | Central `app/templates/chamados/painel_gestao.html:531`, fila de benefícios `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119`. Sem origem e sem juiz. |
| Seções da Central e Meu Atendimento | 7 | Prévia de lote, busca de arquivo e Raio-X `app/templates/chamados/painel_gestao.html:14`, `app/templates/chamados/painel_gestao.html:416`, `app/templates/chamados/painel_gestao.html:633`; arquivos próprios `app/templates/chamados/meu_atendimento.html:45`; filtros dessas seções `app/templates/chamados/partials/_raiox_lente.html:5`, `app/templates/chamados/partials/_busca_arquivados.html:64`, `app/templates/chamados/partials/_meus_arquivados.html:45`. Sem origem e sem juiz. |
| Navegação de lista da Central por GET parcial | 10 | Barra de filtros, pilha de verbos e desfazer filtro `app/templates/chamados/painel_gestao.html:128`, `app/templates/chamados/painel_gestao.html:157`, `app/templates/chamados/painel_gestao.html:170`, `app/templates/chamados/painel_gestao.html:180`, `app/templates/chamados/painel_gestao.html:448`, `app/templates/chamados/painel_gestao.html:674`; paginação relativa `app/templates/chamados/partials/_paginacao_chamados.html:6`, `app/templates/chamados/partials/_paginacao_chamados.html:11`, `app/templates/chamados/partials/_lista_resumo.html:12`, `app/templates/chamados/partials/_lista_resumo.html:17`. Sem origem e sem juiz. |
| **Subtotal complementar** | **56** | Pontos construtores, por evidências das linhas acima. |
| **Total** | **68** | 12 principais e 56 complementares, por evidências das linhas acima. |

O placar JSON e a contagem de lote são consultas de dados. Os POST de `modal_fio` e `painel_chamado_turno` usam rota do detalhe, mas são ações. O Raio-X da exportação tem link gerado em Python direto no `HttpResponse`, fora do universo de construção em `.html` e JS. `app/templates/chamados/painel_gestao.html:14`, `app/templates/chamados/painel_gestao.html:302`, `app/templates/chamados/partials/modal_fio.html:588`, `app/templates/chamados/partials/modal_fio.html:604`, `app/templates/chamados/partials/modal_fio.html:613`, `app/templates/chamados/partials/modal_fio.html:636`, `app/templates/chamados/partials/painel_chamado_turno.html:68`, `app/folha/views.py:694`.

A catraca procura leitura crua de volta dentro de expressões Django e inspeciona saídas HTTP das 75 identidades Python por AST. A captura de contexto em JS atua sobre formulário via FormData/HTMX e os attrs `data-volta-*`, de modo que um href de navegação continua intacto. Para morder, estender o inventário às construções e aos destinos de navegação em scripts, atributos inline e JS estático, seguindo URLs resolvidas de dados. Exercitar no navegador o clique JS e comparar a origem no pedido e o “Voltar” recebido. Usar a remoção do envelope em uma URL da fixture como controle vermelho. `app/core/tests/test_selo_volta_ao_contexto.py:10`, `app/core/tests/test_selo_volta_ao_contexto.py:171`, `app/core/tests/test_selo_volta_ao_contexto.py:187`, `app/templates/core/_posicao_volta.html:54`, `app/templates/core/_posicao_volta.html:94`.

A grade atende ainda diagnóstico em formato fita e relatório de furos, que inclui com `only`. Os leitores de filtros e reabertura da casca estão no drawer genérico e ficha. Os detalhes GLPI e local compartilham a tag de perfil, e o detalhe local usa o juiz pelo caminho POST. `app/templates/colaboradores/partials/_drawer_diagnostico.html:35`, `app/templates/relatorios/furos.html:42`, `app/relatorios/furos.py:166`, `app/templates/core/_drawer_generico.html:94`, `app/templates/core/_drawer_generico.html:144`, `app/templates/colaboradores/detalhe.html:215`, `app/templates/chamados/detalhe.html:9`, `app/templates/chamados/detalhe_local.html:12`, `app/chamados/views.py:413`, `app/core/respostas.py:159`.

## 04/12 10:21 · sessao a0a37e1dc06b · - · - · origem=Ronald (tmux)

**Censo do JavaScript de abertura de chamados**

| Construção | Origem e destino | `destino_volta` |
|---|---|---|
| `app/templates/ponto/turnos_abertos.html:135` | Linha de Turnos Abertos (`:78`) carrega o painel lateral do chamado. O HTML injetado oferece uma segunda navegação em `app/templates/chamados/partials/painel_chamado_turno.html:87`. | Sem origem em ambos. O GET do painel apenas renderiza o fragmento, em `app/chamados/views.py:341–350`. |
| `app/templates/chamados/painel_gestao.html:531` | Central → modal do fio, com foco opcional no chamado (`:537`). Os cliques chegam de `app/templates/chamados/partials/_lista_chamados.html:42`, `app/templates/chamados/partials/_lista_resumo.html:53,60` e do Raio-X, em `painel_gestao.html:623–625`. | Sem origem no GET. Renderização do modal em `app/chamados/views.py:926–936`. |
| `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119` | Fila VA/VT → modal do fio em `modo=beneficio`, via linha `:52` e `fetch`/injeção em `:122–125`. | Sem origem no GET. `app/chamados/views.py:926–936`. |
| `app/templates/folha/_retrato_o_que_fazer.html:72` | Retrato → drawer do colaborador → painel do chamado causal ou modal do fio. O mesmo handler usa `p.href`, e o `href` do elemento fica em `#` nesses casos. | Sem origem. Fontes em `app/folha/portas_retencao.py:5–11,54–55,175–181` e `app/folha/retrato_folha.py:999–1002,1022–1023,1046–1050`. |
| `app/templates/chamados/painel_gestao.html:496` | Central → Ficha completa do fio (`:257`), com `next` composto na mão a partir de pathname e query (`:495`). | Juiz só na chegada. `app/chamados/views.py:686–704`. |
| `app/templates/core/_copiloto.html:565` | Pauta ancorada em chamado → Central com `foco` e `pauta`; clique `:403`, navegação `:573`. | Sem origem. Os parâmetros identificam o objeto e a pauta. |

São seis construções inline acima, incluindo o handler genérico do Retrato uma vez. Nenhuma construção de link para chamado foi localizada em JS estático [nao verificado por execução]. O service worker copia o payload do push em `app/static/sw.js:88–99`, mas o clique foca uma janela ou abre `/` em `:102–108`.

**Outras requisições GET de seção, serviço ou troca de conteúdo**

- Central, 12 pontos sem origem/juiz nessa chamada. `app/templates/chamados/painel_gestao.html:14` contém duas construções, prévia e contagem do lote. `:128,157,170,180` atualizam busca, urgência, empresa e praça. `:302` consulta o placar. `:408` recarrega a mesma rota no modo lista/resumo. `:416` abre a busca de arquivados. `:448` atualiza o filtro por verbo. `:633` abre o Raio-X. `:674` limpa o filtro de colaborador.
- Outros cinco pontos sem origem/juiz nessa chamada. `app/templates/chamados/partials/_raiox_lente.html:5` troca a empresa do Raio-X. `app/templates/chamados/partials/_busca_arquivados.html:64` refaz a busca. `app/templates/chamados/meu_atendimento.html:45` abre Meu Arquivo e `app/templates/chamados/partials/_meus_arquivados.html:45` atualiza o resultado. `app/templates/core/_copiloto.html:16,208,228` busca proposta de validação em lote como JSON.
- POST via JavaScript. Cobrança em massa em `app/templates/chamados/painel_gestao.html:59,65`; desarquivamento e validação em `app/templates/chamados/partials/_lista_chamados.html:85,120,82,145`; cobrança individual por handler compartilhado em `app/templates/chamados/partials/_js_cobranca.html:51`, alimentado por `_lista_chamados.html:84` e `modal_fio.html:387`; marcar lidos e enviar formulários em `app/templates/chamados/meu_atendimento.html:165,217,404,432`; validar lote em `app/templates/core/_copiloto.html:16,208,248`.

**Achados que fecham o diagnóstico**

- O badge do calendário é HTML de `app/templates/colaboradores/partials/_calendario_grade.html:115`. As três cascas incluem esse mesmo sítio em `app/templates/colaboradores/calendario_partial.html:68`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:35` e `app/templates/relatorios/furos.html:42`. A última passa só `dias` e `resumo` com `only`. A tag `next_para` atual usa `request.get_full_path()` e, sem `request`, fica com o `reverse` simples. Em HTMX, o path da requisição é o do fragmento. `app/core/templatetags/nav_extras.py:52–70`, `app/templates/colaboradores/detalhe.html:213–216`.
- Também falta consumo na chegada. Os detalhes local e GLPI passam o fallback do perfil direto ao HTML do botão, em `app/templates/chamados/detalhe_local.html:12`, `app/templates/chamados/detalhe.html:9`, `app/core/templatetags/url_perfil.py:13–17` e `app/templates/core/_voltar.html:6`. O GET `/chamados/<id>/` também pode redirecionar um PK local à rota `/chamados/local/<id>/` sem carregar a query. `app/chamados/views.py:213–216`.
- O diagnóstico tem ainda o href próprio `app/templates/colaboradores/partials/_drawer_diagnostico.html:8`, abastecido pelo `reverse` cru em `app/colaboradores/services/drawer.py:125–130`. O mesmo chamado 36424 também aparece como destino causal do Retrato em `app/docs/RELATO.md:18752`. A matrícula e o clique de 04/12 permanecem [nao verificado].
- O selo hoje verifica leituras Django cruas e a AST de 75 funções Python. Para cobrir JS, uma extensão pode inventariar atributos/eventos que navegam ou carregam fragmentos, incluindo URLs indiretas, e executar o clique em navegador, seguir a URL efetiva e verificar o “Voltar”. O mutante remove a origem da URL entregue ao handler e precisa falhar. `app/core/tests/test_selo_volta_ao_contexto.py:11–14,171–212`, `app/core/tests/test_volta_ao_contexto_chromium.py:11–12`, `app/chamados/tests/test_bo_rotulo_encerrado.py:454`.

## 04/12 10:20 · sessao 8d8e7bc89e0a · - · - · origem=Ronald (tmux)

A catraca tem duas partes. `test_templates_leem_a_volta_pela_tag` lê `app/templates/**/*.html`, extrai expressões Django e acusa somente `request.GET` ou `request.POST` seguido por `contexto_volta`, `next_url`, `next`, `volta` ou `voltar`. `test_catraca_por_identidade_e_ramo` segue por AST os retornos Python de 75 portas cadastradas e verifica os ramos marcados como migrados. Um terceiro método coteja essas identidades com 76 entradas do URLconf. Os dois primeiros métodos rodaram em modo somente leitura e passaram. [app/core/tests/test_selo_volta_ao_contexto.py:11](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:11>) [app/core/tests/test_selo_volta_ao_contexto.py:172](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:172>) [app/core/tests/test_selo_volta_ao_contexto.py:187](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:187>) [app/core/tests/test_selo_volta_ao_contexto.py:205](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:205>)

Para ampliar o selo, reaproveitar a extração de `.js`, scripts e handlers inline de `app/core/selo_js.py:26,42,59`, preservando offsets. Detectar atribuições a `href` e `location`, `window.open` e carregadores de fragmentos quando estes encaminham ao chamado, rastreando a URL mesmo via variável ou `dataset`. Exigir transporte canônico da origem até o juiz na chegada. Testar um URL nu em cada forma de navegação, concatenação manual de `next` e um controle positivo com origem validada. Medir o clique e o retorno no DOM por separado. A concatenação já existe na Central em `app/templates/chamados/painel_gestao.html:493-496`, e a busca sem origem existe em `app/templates/ponto/turnos_abertos.html:135-137`, com a âncora final em `app/templates/chamados/partials/painel_chamado_turno.html:87`. A proposta é de leitura. [nao verificado]

O calendário gera o `href` nu no próprio markup, `app/templates/colaboradores/partials/_calendario_grade.html:115`. O outro defeito é o “Voltar” de `app/templates/chamados/detalhe_local.html:12`, que usa `url_chamados` e inclui o parcial diretamente. `url_chamados` decide só por `is_staff`, devolvendo `/chamados/painel/` ou `/chamados/meu-atendimento/`. Mesmo com envelope na ida, esse botão ignora a requisição. O detalhe GLPI repete o padrão em `app/templates/chamados/detalhe.html:9`, e a rota curta legada descarta query ao redirecionar para o detalhe local em `app/chamados/views.py:213-216`. A tag de botão que consulta o juiz está em `app/core/templatetags/nav_extras.py:38-42`, e a tag de ida apenas empacota o caminho do request em `:51-70`. `app/core/respostas.py:32-44,76-106` define a precedência e resolve o retorno.

Contraexemplos e leitores:

- Mês trocado por HTMX, competência, quinzena, semana e intervalo customizado. A grade conhece o recorte do fragmento enquanto a janela do navegador pode conter outros filtros. `app/templates/colaboradores/calendario_partial.html:42-68`, `app/colaboradores/services/calendario.py:235-279,906-919`.
- Ficha inteira versus gaveta. A URL de origem do fragmento é endpoint parcial. A ficha reidrata o período a partir da query e a lista reabre a aba via `_abrir_volta=calendario-<pk>`. `app/colaboradores/views.py:2004-2006,2039`, `app/templates/colaboradores/detalhe.html:213-216`, `app/templates/colaboradores/partials/_lista_tabela.html:16`, `app/templates/core/_drawer_generico.html:93-115,144-166`, `app/templates/core/_posicao_volta.html:140-160`.
- A grade também aparece no diagnóstico e em Furos, cujo `{% include ... only %}` perde o `request` do chamador. O diagnóstico também tem ligação independente a `falha_url`, sem origem. `app/templates/colaboradores/partials/_drawer_diagnostico.html:8,35`, `app/colaboradores/services/drawer.py:125-130,154`, `app/templates/relatorios/furos.html:42`.
- O selo existente da pílula fixa a URL sem query em regex e asserção literal. Passaria a verificar o `path` preservando o contrato dos três layouts. `app/colaboradores/tests/test_calendario_mostra_o_carro.py:53,68-85,186-191`.
- Acesso direto sem origem deve exercitar o fallback atual por perfil. O modo `app` esconde o botão. A validação de destinos já está coberta, incluindo a tag. `app/core/templatetags/url_perfil.py:13-17`, `app/templates/core/_voltar.html:6`, `app/core/tests/test_destino_volta.py:16-71`.
- Ao mudar a tag compartilhada, considerar que `next_para` já é usado em `app/templates/relatorios/ranking_furos.html:69` e o capturador de contexto é carregado nas duas cascas, com captura de formulário e HTMX. `app/templates/base.html:400`, `app/templates/base_app.html:155`, `app/templates/core/_posicao_volta.html:54-56,94-107`.

## 04/12 10:16 · sessao 9aa1f15d75b1 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir leitores por subprocesso e docs lidos pela suite | onde: bin/suite_impacto_mapa.py:20, bin/suite_impacto.py:221

### 1. Bloqueios da c6 e censo

- **Mapa v2, curado pela classe.** O produtor escreve a versão compartilhada e o leitor exige igualdade com `impacto-v3`. Um v2 íntegro é recusado pelo cabeçalho e o seletor pede `INTEIRA`. `bin/suite_impacto_mapa.py:16` `bin/suite_impacto_mapa.py:167` `bin/suite_impacto.py:18` `bin/suite_impacto.py:34` `bin/suite_impacto.py:262`
- **Leitura indireta, curada para imports locais estáticos e operações reconhecidas.** O gerador segue imports absolutos e relativos, inclusive dentro de funções, inclui os `__init__.py` e propaga `F` até estabilizar em ciclos. O contrato da c6 ganha `F *` pelo `codigo_de`, que abre a fonte no helper importado. Imports montados em execução e leitores externos ao vocabulário do gerador ainda podem escapar. `bin/suite_impacto_mapa.py:19` `bin/suite_impacto_mapa.py:58` `bin/suite_impacto_mapa.py:105` `bin/suite_impacto_mapa.py:117` `app/chamados/tests/test_contract_texto_com_carimbo.py:35` `app/chamados/tests/test_contract_texto_com_carimbo.py:161` `app/core/censo_fonte.py:110`
- **Censo estático da cópia.** Entre **2.509** módulos `test*.py` dos apps da régua, encontrei **102 candidatos** com chamada resolvível a helper importado de leitura de fonte. O gerador deu `F *` a **102/102**, dos quais **17** não tinham sinal direto no próprio módulo. O censo inclui chamadas condicionais, como helpers que só leem fonte ao ativar um mutante. Na varredura ampla, **2.470/2.509** receberam algum `F`, **2.442** receberam `F *` e **39** ficaram sem `F`. Esses totais contam módulos candidatos na árvore. Inventário executado e proporção real de casos selecionados [nao verificado]. `bin/regua.sh:23` `bin/suite_impacto_mapa.py:79` `bin/suite_impacto_mapa.py:131` `bin/suite_impacto_mapa.py:137` `app/chamados/tests/e4c_f5_voltaB_mutantes.py:65`
- **Fora do alcance necessário.** `escala.tests.test_tripwire_fase_declarada` varre Python com `grep`, mas recebe `F` só para `escala/utils.py` e `ponto/management/commands/calibrar_ancoras.py`. `core.tests.test_contract_mypy` e `core.tests.test_contract_esmeril` chamam ferramentas que leem a árvore e ficaram sem `F`. A lista exaustiva de dependências resolvidas em execução [nao verificado]. `app/escala/tests/test_tripwire_fase_declarada.py:9` `app/core/tests/test_contract_mypy.py:19` `app/core/tests/test_contract_esmeril.py:18` `bin/suite_impacto_mapa.py:19`

### 2. REDs e mutantes

Executei em memória os cinco métodos Python novos com os mesmos corpos de teste e entradas simuladas. A c7 passou. Nas regras anteriores reconstruídas do delta, houve **12 falhas por asserção e zero erros**. Na sonda Bash da guarda e do despacho, a regra anterior deu a **13ª falha**, pelo `rc 2` onde o teste exige `0`. `bin/tests/test_suite_impacto.py:237` `bin/tests/test_suite_impacto.py:274` `bin/tests/test_suite_impacto.py:287` `bin/tests/test_suite_impacto.py:363` `bin/tests/test_suite_impacto.py:467`

| Regra retirada na sonda | Asserção que falhou |
|---|---|
| `F` indireto | Faltou `F *` no contrato real e nos quatro subcasos de import. Faltou o caminho exato no subcaso de citação. Um salto só falhou nos casos transitivo e de inicializador. Retirar inicializador, relativo, import local ou citação derrubou o subcaso correspondente. `bin/tests/test_suite_impacto.py:240` `bin/tests/test_suite_impacto.py:261` |
| Memoização por atribuição | Os três subcasos devolveram recorte em vez de `INTEIRA`. `bin/tests/test_suite_impacto.py:133` `bin/tests/test_suite_impacto.py:274` |
| Consulta a `F` depois de dispensar docs | O leitor sumiu tanto com vínculo exato quanto com `*`. `bin/tests/test_suite_impacto.py:287` |
| Aceitação de v2 | A decisão devolveu recorte em vez de `INTEIRA`. `bin/tests/test_suite_impacto.py:133` `bin/tests/test_suite_impacto.py:363` |
| Motivo interno ou entrada na rota da pista | Sem o motivo, o Bash deu `rc 2`. Sem a entrada na pista, deu `rc 0` sem `ROTA VM`, que o selo exige. `bin/suite.sh:284` `bin/suite.sh:818` `bin/tests/test_suite_impacto.py:480` |

**O RED de ciclo tem uma lacuna.** O mutante que descarta arestas para módulos já visitados passou os cinco subcasos do selo. A aresta de retorno é dispensável na fixture atual. Com duas entradas no ciclo e uma fonte distinta em cada lado, a c7 vinculou ambas às duas entradas e o mutante perdeu um vínculo. `bin/tests/test_suite_impacto.py:242` `bin/suite_impacto_mapa.py:112`

A cópia não trouxe `.git` nem os dois `r.md`. A lista nominal de mutantes da c7, o HEAD e o pai pelo Git, e a execução integral de `43 OK` e `failures=13` ficam [nao verificado]. As sondas acima rodaram sem criar arquivos. O selo integral usa diretório temporário. `bin/tests/test_suite_impacto.py:60`

### 3. Consumidores

A leitura dos consumidores da cópia indica compatibilidade com v3. `vizinhos_da_volta.py` delega o mapa ao seletor. `suite.sh` consome labels ou `INTEIRA`. `volta_intermediaria.sh` usa o retorno e o `.porque`. O selo Python usa a versão do seletor na fixture e injeta v2 no RED. `estado` lê recibos e janelas, e `replay` importa só o helper de Git. Selos completos e publicação do mapa na pista [nao verificado]. `bin/vizinhos_da_volta.py:27` `bin/suite.sh:272` `bin/volta_intermediaria.sh:39` `bin/volta_intermediaria.sh:55` `bin/tests/test_suite_impacto.py:14` `bin/tests/test_suite_impacto.py:363` `bin/suite_impacto_estado.py:26` `bin/suite_impacto_replay.py:10`

### 4. Dois falsos verdes de seleção

1. **Fonte Python lida por subprocesso.** Acrescentei em memória, ao `return` de `normalizar_e164`, um comentário com o padrão que o tripwire procura. A asserção real do tripwire falhou. Com os `F` da árvore e cobertura de base simulada para `normalizar_e164`, o seletor escolheu o teste de telefone e os selos globais e omitiu o tripwire. `app/colaboradores/telefone.py:38` `app/colaboradores/tests/test_telefone_e164.py:15` `app/escala/tests/test_tripwire_fase_declarada.py:31` `bin/suite_impacto.py:238`
2. **Markdown lido por teste.** Troquei em memória `lavra C13` por `registra C13` na linha de `MAPA-JUIZES.md`. A asserção real do teste falhou. O seletor dispensa o `.md` mesmo com `F *` para o leitor. O selo de host desse documento cobra referências de juízes e a marca de geração. A asserção sobre `lavra C13` está no teste Django. `app/docs/MAPA-JUIZES.md:27` `app/ponto/tests/test_guardas_par_relampago.py:34` `bin/suite_impacto.py:214` `bin/tests/test_mapa_juizes.sh:42`

### 5. Delta

**Zero `try/except` novos** e zero ocorrências adicionadas de `fallback` ou `por enquanto` nos quatro arquivos do delta. `bin/suite.sh:284` `bin/suite.sh:819` `bin/suite_impacto.py:122` `bin/suite_impacto.py:214` `bin/suite_impacto_mapa.py:58` `bin/tests/test_suite_impacto.py:224`

_10219 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
