# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 17:01** · publicado em **17/12/2026 17:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 17:01 · sessao cb03a4df6a91 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: provar o zero pela cobertura do dia e pela célula antes e depois do Salvar | onde: app/escala/services/fase_na_tela.py:249

## BLOQUEIO

1. **Ainda há zero falso com vínculo ativo sem fim.** Reaproveite o cenário do teste da c8 em 20/10: ativo 12x36 iniciado em 10/10, sem fim, âncora em 12/10, sem foto, sem calendário padrão e proposta declarada `D = âncora = 10/10`. Acrescente um vínculo anterior encerrado em 09/10 e uma célula **gerada** de 16/10, `trabalha=True`, ainda carimbada pelo anterior. O lote conta 16/10 como plantão pela célula, e a proposta conta o mesmo dia pela paridade. O vínculo anterior começa antes do ativo e fica fora de `outros_inicios`. Todas as guardas passam e o GET afirma zero. Para o juiz do dia, porém, a geradora está fora da vigência e 16/10 está sem dono. O POST escolhe `atualizar` porque a âncora mudou. Em competência aberta, a regeneração troca a geradora da célula para o ativo mesmo com `trabalha=True` dos dois lados. A releitura passa a reconhecer o plantão coberto. A grade simplificada já existia na base. A afirmação categórica de zero é nova. `app/colaboradores/tests/test_fase_12x36_tela.py:119`, `app/escala/models.py:1233`, `app/escala/services/fase_na_tela.py:193`, `app/escala/services/fase_na_tela.py:249`, `app/colaboradores/views_fase.py:118`, `app/escala/alimentacao.py:281`, `app/colaboradores/services/vinculo.py:136`, `app/colaboradores/services/vinculo.py:344`, `app/ponto/portas/celula.py:337`

   O mesmo cálculo perde uma segunda distinção. Nesse cenário, uma célula gerada de 11/10 com `trabalha=None` fica fora do conjunto de plantões, assim como a folga proposta. O POST pode gravar `False` nesse dia. A prévia chama ambos de folga, embora o campo distinga indeterminação de folga. Falta um selo **GET → POST → releitura** com geradora vencida e outro com `None → False`. Ocorrência em produção [nao verificado]. `app/escala/models.py:1836`, `app/escala/services/fase_na_tela.py:202`, `app/templates/colaboradores/partials/_calendario_fase.html:7`, `app/ponto/portas/celula.py:345`

## FILA

1. **Exportada, célula editada e folga — c6 item 1.** Nos três rádios, a partir de D, a grade e os furos projetam o ciclo do template com a âncora da opção. O cadastro pode mudar em competência exportada, enquanto a porta pula dias com TXT vigente ou holerite publicado e informa os barrados depois do clique. Em dias abertos, conserva a célula editada e usa a foto de folgas quando recalcula. O selo O207 demonstra o caso exportado com DNA preservado e aviso depois do POST. A c8 pode calar o zero por causa da foto, mas a grade e os furos continuam aritméticos a partir de D. `app/colaboradores/views_fase.py:93`, `app/escala/services/fase_na_tela.py:235`, `app/escala/services/fase_na_tela.py:244`, `app/folha/export.py:709`, `app/ponto/portas/celula.py:332`, `app/escala/models.py:1438`, `app/colaboradores/services/vinculo.py:356`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:330`

2. **Outras recusas e histórico — c6 item 2.** Para a proposta 12x36, a tela antecipa o piso. Permissão de edição, posto, desligamento e âncora continuam julgados no POST. Sem ativo, escolher um template 12x36 permite propor criação, cala o zero e deixa a grade anterior a D sem plantões, mesmo se havia um encerrado. Com ativo, o calendário anterior a D e a janela de furos ainda podem consultar o vínculo errado. `app/colaboradores/views_fase.py:38`, `app/colaboradores/views_fase.py:47`, `app/colaboradores/views_fase.py:98`, `app/colaboradores/views.py:424`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/vinculo.py:109`, `app/colaboradores/services/vinculo.py:146`, `app/escala/services/fase_na_tela.py:185`, `app/escala/services/fase_na_tela.py:236`, `app/escala/services/fase_na_tela.py:248`

3. **POST do drawer preso à linha da lista — c6 item 3.** O formulário continua mirando `#row-<cid>`. Onde essa linha faltar, o HTMX emite `htmx:targetError` antes do envio. O swap da fase e do botão tem alvos próprios. O defeito herdado é no submit de escala, depois desse swap. O smoke existente exercita a caixa de folgas nas duas cascas e na lista. Swap seguido de submit de escala no navegador [nao verificado]. `app/templates/colaboradores/partials/painel_vinculo.html:136`, `app/templates/colaboradores/partials/vinculo_row.html:2`, `app/templates/colaboradores/partials/_fase_12x36.html:3`, `app/templates/colaboradores/partials/_fase_12x36.html:60`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:411`

4. **Tipo proposto fora de 12x36 — c6 item 4.** O 24x48 continua com três rádios e projeção `% 2`, enquanto o vínculo calcula `% 3`. Resumo, piso antecipado, zero e legenda nova só saem para proposta 12x36. Ciclo sem fase devolve Salvar e reabre D para edição, com piso no POST. Se apenas o vínculo atual for de outro tipo, a proposta 12x36 usa o previsto dele antes de D e cala o zero pela diferença de tipo. `app/escala/services/fase_na_tela.py:20`, `app/escala/services/propositor.py:218`, `app/escala/models.py:1431`, `app/colaboradores/views_fase.py:52`, `app/colaboradores/views_fase.py:98`, `app/escala/services/fase_na_tela.py:249`, `app/templates/colaboradores/partials/_fase_12x36.html:55`

5. **Relógios independentes dentro do ato — c6 item 5.** Piso, validação da âncora, impacto, executor, cópia da foto e reconciliação ainda leem `localdate()` em pontos distintos. Em Salvar folgas, a sincronização do calendário pode ler antes do `hoje` usado pelo histórico e pelos dois meses. Um ato que cruza a meia-noite local pode usar dois dias civis. Sobrou relógio do processo no editor de tipo, onde a view escolhe o mês pela data local e a grade marca hoje com `date.today()`. A porta separada de reparo de vigência impossível também usa `date.today()` no histórico e data local no suplemento. Os parciais do vínculo recebem as datas da view. `app/colaboradores/services/vinculo.py:88`, `app/escala/models.py:1104`, `app/escala/services/impacto_troca.py:28`, `app/colaboradores/services/vinculo.py:181`, `app/colaboradores/services/vinculo.py:213`, `app/colaboradores/services/vinculo.py:480`, `app/colaboradores/services/vinculo.py:755`, `app/colaboradores/services/vinculo.py:767`, `app/colaboradores/services/pos_vinculo.py:62`, `app/colaboradores/views.py:246`, `app/colaboradores/views_fase.py:146`, `app/escala/services/fase_na_tela.py:290`, `app/templates/colaboradores/partials/_calendario_fase.html:12`

## Campos, opções e porta

| Opção | `data_inicio` enviado | `data_ancora` enviada |
|---|---|---|
| Mudança | Vigência inferida das batidas, limitada a hoje. | Marcação ou sugestão da fase. `app/colaboradores/views_fase.py:58`, `app/colaboradores/views_fase.py:69`, `app/colaboradores/views_fase.py:93` |
| Vínculo | Início da vigência que cobre o plantão contraditório. Sem cobertura, tenta o menor início cadastrado e por fim usa D da mudança. | A mesma âncora da opção Mudança. `app/colaboradores/views_fase.py:75`, `app/colaboradores/views_fase.py:93`, `app/escala/services/fase_na_tela.py:157` |
| Declarada | Data informada, com D da mudança como valor inicial. | A própria data declarada. `app/colaboradores/views_fase.py:83`, `app/colaboradores/views_fase.py:90` |

- **Quem escreve e lê.** O painel inicial lê o cadastro para preencher os campos. O GET lê a data recebida para limitar a marcação e monta as três propostas. O parcial escreve D no campo do formulário e renderiza a âncora oculta. A view do POST entrega ambos a `julgar_vinculo`. O executor grava `data_inicio` na criação e `data_ancora_colaborador` na criação ou atualização. O início governa a cobertura, e a âncora governa a fase. O chat, a régua de defesa e o comando de censo também chamam a porta. `app/templates/colaboradores/partials/painel_vinculo.html:157`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/colaboradores/views_fase.py:56`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `app/templates/colaboradores/partials/_fase_12x36.html:54`, `app/colaboradores/views.py:453`, `app/colaboradores/services/vinculo.py:79`, `app/colaboradores/services/vinculo.py:299`, `app/colaboradores/services/vinculo.py:306`, `app/escala/alimentacao.py:222`, `app/escala/models.py:1431`, `app/colaboradores/services/troca_pelo_chat.py:72`, `app/escala/regua_defesa.py:311`, `app/ponto/management/commands/censo_fase_12x36.py:427`
- **Piso e recusa.** GET e POST usam o início da janela anterior pelo corte da empresa e o mesmo formatador. A comparação continua estrita, `D < piso`, e a igualdade passa. A ordem segue parse, piso, posto, desligamento, escolha entre `no_op`/atualizar/criar e validação da âncora. A mensagem do piso é a mesma. A mudança de `date.today()` para `localdate()` pode mudar a decisão perto da virada. `hoje=None` é uma recusa do auxiliar, cujo argumento é obrigatório. `app/ponto/janelas.py:62`, `app/ponto/janelas.py:78`, `app/colaboradores/services/vinculo.py:53`, `app/colaboradores/services/vinculo.py:72`, `app/colaboradores/services/vinculo.py:79`, `app/colaboradores/services/vinculo.py:109`, `app/colaboradores/services/vinculo.py:136`, `app/colaboradores/services/vinculo.py:151`, `app/colaboradores/views_fase.py:105`, `x_1_diff.patch:1`
- **`dias_que_mudam`.** `calendario_de_fase` produz a diferença simétrica dos conjuntos quando passam as guardas de ativo, mesmo tipo, cobertura de D, fim nulo, ausência de foto, dispensa de cópia e ausência de outro vínculo que a porta possa reaproveitar em D. A view lê o resultado da opção selecionada e dá prioridade ao aviso de mês inteiro anterior a D. Uma recusa pelo piso conserva D, grade e furos hipotéticos. Com as guardas conservadoras, a tela também pode calar o zero em um `no_op` efetivo, por exemplo, na repetição exata de um vínculo com foto. `app/escala/services/fase_na_tela.py:245`, `app/escala/services/fase_na_tela.py:275`, `app/colaboradores/views_fase.py:104`, `app/colaboradores/services/vinculo.py:136`

## Lote, relógio e Salvar

- **Lote contra dia a dia.** Para a mesma instância e com o mesmo estado dos dados, `plantoes_do_vinculo_no_mes` recolhe os dias em que `eh_dia_trabalho` devolve `True`. Célula gravada `True`, `False` ou `None` tem precedência; o conjunto retém só `True`. Sem célula, num 5x2 que trabalharia na data, o feriado do município do vínculo vira folga com `trabalha_em_feriado=False`; com `True`, vale o ciclo. Feriado, por essa regra, só afeta 5x2, 6x1 e semanal. O lote e o diário consultam o mesmo predicado e o mesmo lugar. `app/escala/services/fase_na_tela.py:187`, `app/escala/services/fase_na_tela.py:198`, `app/escala/models.py:31`, `app/escala/models.py:1226`, `app/escala/models.py:1511`, `app/escala/models.py:1540`, `app/core/feriados.py:101`, `app/core/feriados.py:124`
- **Folgas de um mês para outro.** As células são carregadas só no mês visível. As folgas cobrem o mês com margem de 31 dias em cada ponta, arredondada a meses inteiros. Com foto própria, uma referência do mês está a no máximo 30 dias. A folga vizinha pode vencer, inclusive 30/09 para 01/10, 01/11 para 31/10 e nos saltos janeiro–março. Uma referência a 31 dias já perde, e o empate escolhe a mais antiga. Sem folga própria no mês, a vizinha sozinha não ativa a foto e vale a âncora válida. O contraexemplo ao **previsto real do dia** é 03/10 sem célula: o vínculo encerrado de 01 a 09/10, ancorado em 01/10, dá plantão. O lote do ativo iniciado em 10/10, ancorado nos pares, dá folga. `app/escala/services/fase_na_tela.py:187`, `app/escala/alimentacao.py:83`, `app/escala/alimentacao.py:297`, `app/escala/models.py:1422`, `app/escala/models.py:1493`, `app/colaboradores/tests/test_fase_12x36_tela.py:538`, `app/colaboradores/tests/test_fase_12x36_tela.py:556`
- **Os dois bloqueios da c6.** O caso específico do ativo com fim em 15/10 foi fechado. O GET cala o zero, e o teste mostra que o POST limpa o fim e materializa o plantão de 16/10. Os meses da foto também foram alinhados: às 22h locais de 31/12, com o processo em 01/01 UTC, o painel, Salvar folgas e a cópia do padrão usam dezembro e janeiro. Para o piso do corte 15, às 22h locais de 14/10, GET e POST usam 14/10 e piso 15/08. À 1h local de 15/10, usam piso 15/09. A configuração fixa `America/Sao_Paulo` e `USE_TZ=True`. A linha interna do Django que ajusta o fuso do processo e o fuso efetivo em produção [nao verificado]. `app/escala/services/fase_na_tela.py:249`, `app/colaboradores/tests/test_fase_12x36_tela.py:119`, `app/colaboradores/tests/test_fase_12x36_tela.py:432`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:249`, `app/colaboradores/views.py:248`, `app/colaboradores/views.py:287`, `app/colaboradores/services/vinculo.py:181`, `app/config/settings/base.py:94`
- **Um botão por painel montado.** A lista e o drawer processam o mesmo painel. Retrato, Retenção e Tarefa do Dia apontam para a rota do vínculo, e as duas cascas web incluem o drawer. O HTML inicial tem um Salvar de escala. O OOB substitui o alvo por um `div` vazio na recusa e repõe um botão com o `onclick` de trilha no aceite ou no ciclo sem fase. Após aplicar o alvo vazio, o formulário fica sem submit de escala e tem mais de um campo que bloqueia o Enter implícito. Se um POST com D recusado chegar, o juiz rejeita mesmo sem `modo`, cujo default é `direto`. Enter no navegador e comportamento do cliente nativo [nao verificado]. `app/templates/colaboradores/vincular.html:145`, `app/templates/core/_drawer_generico.html:26`, `app/folha/retrato_folha.py:1003`, `app/folha/portas_retencao.py:38`, `app/chamados/services/tarefa_do_dia.py:941`, `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/templates/colaboradores/partials/painel_vinculo.html:142`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/templates/colaboradores/partials/_fase_12x36.html:46`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/colaboradores/services/vinculo.py:86`, `app/api/views.py:888`

## Selos, leis e censo

- **O que a prova da c8 registra.** O anexo relata 1.821 testes verdes e um teste falho em cada um dos quatro mutantes. `m01` atinge o selo que primeiro exige zero sem fim e, depois, exige a supressão do zero diante do plantão materializado. `m02` e `m03` atingem a comparação dos dias renderizados com as duas fotos gravadas, com relógio do processo deslocado. `m04` atinge o cenário de D dentro do vínculo anterior. Os nomes batem com as asserções. O trecho do log não traz o traceback nem o patch executável dos mutantes [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:4`, `x_9_red.txt:6`, `x_9_red.txt:8`, `app/colaboradores/tests/test_fase_12x36_tela.py:119`, `app/colaboradores/tests/test_fase_12x36_tela.py:556`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:288`
- **O que os outros selos cobrem.** Há asserções específicas para `hoje` obrigatório e não nulo, relógio único do GET, véspera e igualdade no piso, GET/POST na virada, cópia dezembro–janeiro, D e âncora por rádio, quatro bordas de folga, tipo/paridade, foto, cópia, reaproveitamento, conjuntos com mesmos totais, feriado e precedência de célula, mês anterior, legenda e fragmento do botão. O controle que exige zero para paridade igual protege a presença do aviso. Vermelho isolado de cada asserção além dos quatro mutantes anexados [nao verificado]. `app/colaboradores/tests/test_fase_12x36_tela.py:395`, `app/colaboradores/tests/test_fase_12x36_tela.py:432`, `app/colaboradores/tests/test_fase_12x36_tela.py:472`, `app/colaboradores/tests/test_fase_12x36_tela.py:487`, `app/colaboradores/tests/test_fase_12x36_tela.py:538`, `app/colaboradores/tests/test_fase_12x36_tela.py:572`, `app/colaboradores/tests/test_fase_12x36_tela.py:586`, `app/colaboradores/tests/test_fase_12x36_tela.py:618`, `app/colaboradores/tests/test_fase_12x36_tela.py:634`, `app/colaboradores/tests/test_fase_12x36_tela.py:657`, `app/colaboradores/tests/test_fase_12x36_tela.py:711`, `app/colaboradores/tests/test_fase_12x36_tela.py:726`
- **Limites dos falsos e mutantes faltantes.** O histórico anterior é entregue isoladamente ao juiz, o teste de virada do piso substitui o executor, a foto isolada observa chamadas e o feriado usa posto sem município. O selo do botão lê HTML. Além dos mutantes do bloqueio, faltam trocar o município do vínculo pelo do cadastro com os dois diferentes, retirar o OOB e verificar **recusa → aceite → submit** no DOM de cada carregador, e trocar só a data do histórico de Salvar folgas. O teste dos meses compara dias da foto, e o selo geral de relógio aceita um `freeze_time` em qualquer ponto do arquivo. `app/colaboradores/tests/test_fase_12x36_tela.py:331`, `app/colaboradores/tests/test_fase_12x36_tela.py:432`, `app/colaboradores/tests/test_fase_12x36_tela.py:472`, `app/colaboradores/tests/test_fase_12x36_tela.py:556`, `app/colaboradores/tests/test_fase_12x36_tela.py:657`, `app/colaboradores/tests/test_fase_12x36_tela.py:726`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:288`, `app/colaboradores/views.py:248`, `app/core/tests/test_selo_teste_sem_relogio.py:28`
- **Dependências e classes de reprovação.** O selo antigo de um botão continua aplicável. O teste de “Rejulga todos os dias” passou a selecionar Vínculo aceito. O editor de tipo compartilha a grade e segue sem a nova legenda. Piso e feriado têm juiz comum. A escrita de escala segue na porta, e D e âncora mantêm funções distintas. A derivação paralela restante é usar o conjunto binário da prévia para afirmar o efeito da regeneração, que julga cobertura, origem da célula e trabalho indeterminado. Isso atinge L1 e L2 no bloqueio. L4 funciona para o piso após o OOB, com as limitações herdadas da fila. Os novos textos de estado saem da view e a legenda do componente, conforme L7. A confirmação segue inline, conforme L8. Latência para avaliar L5 [nao verificado]. `app/colaboradores/tests/test_fase_12x36_tela.py:184`, `app/colaboradores/tests/test_fase_12x36_tela.py:264`, `app/colaboradores/views_fase.py:110`, `app/colaboradores/views_fase.py:150`, `app/colaboradores/views.py:465`, `app/escala/services/fase_na_tela.py:249`, `app/ponto/portas/celula.py:337`, `app/templates/colaboradores/partials/_calendario_fase.html:24`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/docs/LEIS-UI.md:12`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`, `app/docs/LEIS-UI.md:56`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:87`
- **Pergunta 10.** `_dispensa_copia_do_calendario_padrao` responde outra pergunta: a data bate com a chave que a porta usa para reaproveitar o cadastro e esse cadastro já tem calendário próprio, ou o tipo carece de padrão? A igualdade identifica a linha reaproveitável. A cobertura de D vai à juíza `vinculo_cobre_a_data`. A guarda `data_fim is None` trata a possibilidade de o POST limpar o fim, inclusive quando o vínculo já cobre D. O censo agrupa comparações pelo nome do objeto na função. A leitura estática em memória retornou zero achados nesse arquivo na c8 e voltou a apontar `calendario_de_fase` tanto ao recolocar a igualdade de cópia na função quanto ao restaurar a comparação direta de início. A extração evita um falso positivo de cobertura. O auxiliar ainda espelha parte do contrato de reaproveitamento e cópia do escritor, e por isso serve de guarda conservadora do zero. `app/core/censo_pergunta2.py:86`, `app/escala/services/fase_na_tela.py:206`, `app/escala/services/fase_na_tela.py:249`, `app/escala/alimentacao.py:213`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:175`, `app/colaboradores/services/vinculo.py:296`

O laudo anexado cita 360 pessoas em 12x36, 83 candidatas anteriores à janela corrente e 63 abaixo do piso. Para as 20 restantes, aceite efetivo, dias regeneráveis e impacto em valores [nao verificado]. A conferência foi estática, em série e só de leitura. Identidade do hash por Git, execução local da suíte e navegad

[truncado em 20000 de 20096 caracteres]

## 17/12 17:00 · sessao 4a6655513e79 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e o mutante | onde: bin/tests/test_publicacao_sem_nome.sh:2

O diff está na cópia. O selo executa `set +x` logo após o shebang. O caso novo compara o `rc` de `--viva` com e sem rastreio e procura o nome sintético na saída combinada. Esse nome também está no caminho público da fixture. [Cura](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-165757/bin/tests/test_publicacao_sem_nome.sh:2) · [Fixture](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-165757/bin/tests/test_publicacao_sem_nome.sh:59) · [Caso](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-165757/bin/tests/test_publicacao_sem_nome.sh:100)

**BASE com o caso novo — rc 1** (`bin/tests/test_publicacao_sem_nome.sh:109`)

```text
RED portas da publicacao (bash -x): o rastreio mostrou o nome sintetico (rc=0, sem rastreio=0)
RED portas da publicacao (SHELLOPTS=xtrace): o rastreio mostrou o nome sintetico (rc=0, sem rastreio=0)
  RED: portas da publicacao
medicao viva: execute com --viva na raiz viva.
test_publicacao_sem_nome: RED (1)
```

**Entrega — rc 0** (`bin/tests/test_publicacao_sem_nome.sh:265`)

```text
medicao viva: execute com --viva na raiz viva.
test_publicacao_sem_nome: OK -- candidata: sinteticos e conferencia da mascara
```

O caso também saiu com `rc=1` nas duas formas de rastreio ao mover provisoriamente `set +x` para logo após a atribuição de `DEST`. Nesse ensaio, o caminho público apareceu no rastreio antes da coleta. `bin/tests/test_publicacao_sem_nome.sh:109` `bin/tests/test_publicacao_sem_nome.sh:142`

**Mutante aplicável com `git apply`**

O mutante remove `set +x`. Aplicado sobre a entrega, produziu as mesmas duas mensagens RED da BASE e saiu com `rc=1`. A cura foi restaurada e o selo voltou a sair com `rc=0`. `bin/tests/test_publicacao_sem_nome.sh:2` `bin/tests/test_publicacao_sem_nome.sh:109` `bin/tests/test_publicacao_sem_nome.sh:265`

```diff
diff --git a/bin/tests/test_publicacao_sem_nome.sh b/bin/tests/test_publicacao_sem_nome.sh
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -1,5 +1,4 @@
 #!/usr/bin/env bash
-set +x
 # SELO DE HOST: publicacao com nome de colaborador (completo OU primeiro) = VERMELHO.
 #
 # VAZAMENTO-RELATO (corte Ronald 26/09): o RELATO no repo publico ficou com nomes de
```

Produção e suíte completa [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/tests/test_publicacao_sem_nome.sh:2, testemunha=bin/tests/test_publicacao_sem_nome.sh:100, RED=_prova_portas_publicacao em bin/tests/test_publicacao_sem_nome.sh:109, quem-mais-le=pipe do juiz em bin/tests/test_publicacao_sem_nome.sh:171, juizes novos=0, padrao=n/a (instrumento)

## 17/12 16:58 · sessao e809373217a7 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: corrigir o hash de 09 após o rollback e isolar a importação da lavra | onde: app/ponto/tests/folha_c89_sonda.py:547

A revisão foi estática. O anexo `x_9_red.txt:1` relata 1.013 testes verdes, e as linhas seguintes registram a queda dos dez mutantes escolhidos. A execução do DIFF de frota sobre a c95 e os resultados em produção ficam [nao verificado]. [nao verificado]

## 1. Os cinco bloqueios da c89

| Bloqueio da c89 | Resposta na c95 |
|---|---|
| **1. A sonda podia publicar medição incompleta** | **Em parte, ainda bloqueia.** A junção rejeita rubrica sem par e grupo obrigatório vazio, separa efeito da fila do efeito do ato e exige prova financeira por ID. Feriado e cadastro ainda compartilham seletores entre a expectativa e a emissão. Um alvo faltante associado a uma guarda pode suprimir todos os grupos daquele ato. Há também uma falha determinística no caminho esperado de NOVO: a sonda reverte a coluna temporária e depois chama `hash_09()`, cujo ORM seleciona `projecao_lavrada`. Com setembro povoado e a coluna ausente antes do ensaio, essa consulta falha. Mesmo antes disso, a comparação HOJE/NOVO exige igualdade entre hashes cuja lista de campos depende do model de cada árvore. `app/ponto/tests/folha_c89_juntar_diff.py:72`, `app/ponto/tests/folha_c89_juntar_diff.py:101`, `app/ponto/tests/folha_c89_juntar_diff.py:158`, `app/ponto/tests/folha_c89_juntar_diff.py:178`, `app/ponto/tests/folha_c89_sonda.py:49`, `app/ponto/tests/folha_c89_sonda.py:388`, `app/ponto/tests/folha_c89_sonda.py:473`, `app/ponto/tests/folha_c89_sonda.py:540`, `app/ponto/portas/regen_exportada.py:37`, `app/ponto/portas/regen_exportada.py:56`, `app/ponto/models.py:471` |
| **2. Escrita fora do rollback** | **Segue aberto.** Cada `--rodar` chama `lavra_de_prod` antes de iniciar a sonda. A importação escreve os arquivos e faz dois `update_or_create` de `MetricaSnapshot` em outro processo. O rollback da sonda começa depois e o retrato compara mensal, diário, fila e catálogo. `app/scripts/folha_c21_sessao.sh:107`, `bin/sombra.sh:136`, `bin/sombra.sh:151`, `bin/sombra.sh:157`, `bin/sombra.sh:624`, `app/ponto/tests/folha_c89_sonda.py:129`, `app/ponto/tests/folha_c89_sonda.py:526` |
| **3. Identidade de NOVO** | **Respondido no código.** O lançador resolve os dois commits, grava os SHAs, extrai ambas as árvores com `git archive` e pega a sonda e o agregador da árvore NOVO extraída. Recibo de execução da c95 [nao verificado]. `app/scripts/folha_c21_sessao.sh:9`, `app/scripts/folha_c21_sessao.sh:19`, `app/scripts/folha_c21_sessao.sh:56`, `app/scripts/folha_c21_sessao.sh:75` |
| **4. Prova da trava da linha da fila** | **Segue aberto.** O `FOR UPDATE` está presente. O teste concorrente conserva a trava real de Colaborador, que o consumidor pega antes de reler os eventos pendentes. Ela pode garantir o mesmo resultado quando se remove somente o `select_for_update()` da fila. A morte desse mutante específico está [nao verificado]. `app/chamados/reconciliador.py:1588`, `app/chamados/reconciliador.py:1816`, `app/ponto/tests/test_folha_online_defasagem_c66.py:36`, `app/ponto/tests/test_folha_online_defasagem_c66.py:62` |
| **5. Rotinas da sonda no serviço de produção** | **Respondido no código.** `medir_ato` e `guardar_medicao_ato` saíram do serviço. A previsão de template está no instrumento de teste e é chamada pela sonda. `app/ponto/services/diff_frota.py:105`, `app/escala/services/cadastro_tipo.py:339`, `app/ponto/tests/folha_c20_custo_e_diff.py:275`, `app/ponto/tests/folha_c89_sonda.py:386` |

## 2. Junção

Conferi as 13 marcas pelo x_2 e a árvore resultante. A cópia está sem metadados Git acessíveis. A atribuição de perdas a um auto-merge específico e a comparação integral com os dois pais ficam [nao verificado].

| Marcas | O que sobreviveu |
|---|---|
| **Backfill e veredito** | O backfill usa `atomic` interno e passa `pela_guarda=True` na execução do dia, inclusive no dry com competência explícita. A lavra estrita propaga a falha, e a unidade anota e acumula a falha do juiz antes de propagá-la. `app/chamados/management/commands/backfill_fio_morto_e4b.py:459`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:529`, `app/chamados/veredito_lavrado.py:290` |
| **Ausência, quatro marcas** | Sobreviveram o contexto transacional da main, a limpeza na porta comum, o `_acorda` até o lançamento, a leitura em lote do espelho e o antes/depois da decisão. O decorador `_travar_decisao` saiu e a abertura da decisão ficou em `_abrir_ato`. A combinação deixou uma lacuna no espelho e outra na ordem de travas, detalhadas abaixo. `app/ponto/services/ausencia.py:42`, `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:706`, `app/ponto/services/ausencia.py:1210`, `app/ponto/services/ausencia.py:1250`, `app/ponto/services/ausencia.py:1568` |
| **Cadastro futuro e fechamento** | O recorte entra antes da trava de célula e o filtro de dono permanece. O seletor é compartilhado e devolve `dias_afetados`. O mensal usa `get_or_create` na lavra comum e `get` no estoque, sob `FOR UPDATE`, e conserva os carimbos quando a projeção e sua validade são iguais. `app/ponto/services/cadastro_futuro.py:25`, `app/ponto/services/cadastro_futuro.py:53`, `app/ponto/services/cadastro_futuro.py:65`, `app/ponto/services/fechamento.py:1219`, `app/ponto/services/fechamento.py:1419` |
| **Régua, lote 7 e quatro dublês** | A régua conserva `TransactionTestCase`, autocommit, `FOR UPDATE` e datas explícitas. O lote 7 entrega callbacks, exige uma invalidação no primeiro ato e zero na repetição, que deve levantar `EstadoDaAusenciaMudou`. Os quatro dublês aceitam `using` e `savepoint`, com conexão exposta onde o cenário a usa. `app/core/tests/test_regua_volta_motivo_nao_se_copia.py:32`, `app/core/tests/test_regua_volta_motivo_nao_se_copia.py:75`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:379`, `app/chamados/tests/test_e4b_c6_memoria.py:37`, `app/ponto/tests/test_cadastro_futuro_c3.py:79`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:358`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:109` |

**Fora das marcas, há uma quebra de contrato demonstrável.** O teste da main que exige rollback do INSERT de férias injeta a falha chamando `criar_ausencia` diretamente, com `_acorda=True`. O espelho real da c92 passa `_acorda=False`, encerra o `atomic` de cada INSERT e faz a leitura de insumo depois, em lote. A garantia que o teste mede ficou fora da porta real que ele nomeia. A autoria dessa quebra pelo auto-merge fica [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c10.py:106`, `app/ponto/tests/test_lost_update_ausencia_c10.py:128`, `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:1568`, `app/ponto/services/ausencia.py:1583`

## 3. Travas

- **Caminho normal da decisão.** O `atomic` de `decidir` envolve Empresa → Colaborador → Ausência, a gravação e a invalidação imediata do mensal. `travar_entrega` registra a Empresa na fila `on_commit` da conexão depois do lock SQL. O registro é lido dentro da mesma transação e o lock permanece até o fim dela, salvo rollback do escopo que o adquiriu. O callback de relavra toma as próprias travas. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:88`, `app/ponto/services/ausencia.py:1197`, `app/ponto/services/ausencia.py:1278`, `app/folha/export.py:601`, `app/folha/export.py:623`, `app/ponto/services/fechamento.py:2321`, `app/ponto/services/fechamento.py:2636`
- **A ordem universal falha, e isso bloqueia.** Com Colaborador já travado, `_travar_donos` pula Empresa. A materialização de falta por disputa alcança `criar_ausencia` nessa condição, após a catraca do plantio. Se um chamador entra em `decidir` com Colaborador já preso e sem Empresa, a invalidação de uma chave da guarda ainda tenta pegar Empresa depois de Colaborador. O ramo também é alcançável se `_abrir_ato` carregar a empresa antiga antes da trava de Colaborador e a releitura trouxer outra empresa. A abertura confere o ID do colaborador, mas aceita a empresa relida sem conferir que é a travada. Ocorrência ou deadlock em produção [nao verificado]. `app/chamados/services/materializacao.py:1109`, `app/chamados/services/materializacao.py:1904`, `app/chamados/services/materializacao.py:2375`, `app/chamados/services/materializacao.py:2495`, `app/ponto/services/ausencia.py:80`, `app/ponto/services/ausencia.py:95`, `app/ponto/services/fechamento.py:2120`, `app/ponto/services/fechamento.py:2333`
- **Há escritas com outro conjunto de travas.** Fora das chaves de `GUARDA_COMPETENCIA`, o recálculo manual pode chegar ao `FOR UPDATE` do mensal sem tomar Empresa e Colaborador nessa entrada. A invalidação também adquire Empresa somente para chaves da guarda e usa `UPDATE` no mensal. No cron do outbox, pedidos sem célula entram pelo escopo Empresa → Colaborador. O ramo com célula usa `nullcontext` e depende das travas do escritor conforme a competência. `app/ponto/services/fechamento.py:1133`, `app/ponto/services/fechamento.py:1219`, `app/ponto/services/fechamento.py:2118`, `app/chamados/reconciliador.py:2058`, `app/config/crons.py:429`

## 4. Fechamento e exportação

**O `FOR UPDATE` do mensal sempre está dentro de uma transação no escritor.** O ramo que o executa exige `somente_leitura=False`, o que torna `grava=True` e abre o `atomic` por colaborador antes da consulta e até a escrita. Vale para o botão, o comando e o recálculo por evento do cron. O comando manual `recalcular_fechamento` é documentado sem cron próprio. `app/ponto/services/fechamento.py:768`, `app/ponto/services/fechamento.py:1133`, `app/ponto/services/fechamento.py:1196`, `app/ponto/services/fechamento.py:1219`, `app/ponto/views.py:1276`, `app/ponto/management/commands/recalcular_fechamento.py:475`, `app/chamados/reconciliador.py:2099`, `app/config/crons.py:1234`

**A proteção depende da guarda.** A competência entregue e guardada pula a escrita. Fora da guarda, o escritor pode atualizar `FechamentoMensal` e `DiaPago`, conserva o TXT anterior e abre pauta ao DP quando o gravado muda, salvo quando o chamador assume a pauta. Portanto, “exportada só avisa” é falso para o gravado fora da guarda. `app/ponto/services/fechamento.py:729`, `app/ponto/services/fechamento.py:877`, `app/ponto/services/fechamento.py:1142`, `app/ponto/services/fechamento.py:1216`, `app/ponto/services/fechamento.py:1441`, `app/ponto/services/fechamento.py:1563`, `app/ponto/services/fechamento.py:660`

## 5. Anexos

- **Porta comum.** Falha no INSERT, na leitura imediata do insumo ou na trilha posterior desfaz a linha e tenta remover o arquivo recém-escrito. A limpeza compara nomes. Em autocommit, o marcador registrado antes do lançamento distingue falha do commit de erro em callback posterior a um commit bem-sucedido. O INSS também consulta a linha após falha do seu `atomic` externo antes de limpar. `app/ponto/services/ausencia.py:279`, `app/ponto/services/ausencia.py:428`, `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:709`, `app/ponto/views.py:2640`, `app/ponto/views.py:2667`
- **Espelho real, quinto bloqueio atual.** O espelho não envia upload e não abre um `atomic` para o lote. Em autocommit, uma falha na trilha ou na leitura em lote pode deixar os INSERTs anteriores gravados. A trilha pós-INSERT pula a exclusão com agendamento, preservando um arquivo que ainda pertença à linha comitada. Com `atomic` externo e upload fornecido diretamente à porta com agendamento, esse mesmo ramo pula a limpeza mesmo se o chamador desfizer a linha. Logo, a proteção nos dois caminhos não está demonstrada. `app/ferias/models.py:444`, `app/ponto/services/ausencia.py:428`, `app/ponto/services/ausencia.py:597`, `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:709`, `app/ponto/services/ausencia.py:1568`, `app/ponto/services/ausencia.py:1583`

## 6. Migrations e volta

- **Grafo local.** Uma folha por app. Ponto termina em `0079 → 0080 → 0081`, e escala em `0044 → 0045 → 0046`. Ponto declara `default=False` e `db_default=False` no model e na `AddField`. Escala torna `celula_id` anulável. O catálogo efetivamente aplicado nos tenants fica [nao verificado]. `app/ponto/migrations/0079_alter_batida_origem_s84.py:7`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:7`, `app/ponto/migrations/0081_fechamentomensal_projecao_lavrada.py:5`, `app/ponto/models.py:471`, `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5`, `app/escala/migrations/0046_eventocelula_sem_celula.py:5`
- **Volta.** O `git revert` que conserva o schema deixa o código antigo inserir mensais omitindo a coluna, graças ao `FALSE` no banco. A fila nova precisa ser drenada pela candidata antes de trocar o consumidor. Para reverter também o schema, a volta de `0081` remove a coluna. A volta de `0046` restaura `NOT NULL`, então exige resolver **todas** as linhas com `celula_id=NULL`, inclusive as já baixadas. Drenar marca `processado_em` e mantém a linha. Drenagem e reversão reais [nao verificado]. `CLAUDE.md:170`, `app/ponto/migrations/0081_fechamentomensal_projecao_lavrada.py:9`, `app/escala/migrations/0043_eventocelula.py:15`, `app/escala/migrations/0046_eventocelula_sem_celula.py:8`, `app/ponto/portas/celula.py:1308`, `app/chamados/reconciliador.py:1769`

## 7. Testes e `projecao_lavrada` [nao verificado]

- **Cobertura que enfraqueceu.** Em `test_lost_update_ausencia`, os mocks passaram de `invalidar_fechamento` para `recalcular_por_evento`. Ficaram mais precisos sobre os dias e os argumentos, mas os casos deixam de executar o despacho real. Um mutante que suprima `_rodar(so_invalidar=True)` sobreviveria a esses testes isolados. Em C56 A4, a fixture trocou aprovação simples por TXT sob guarda. Ela prova a recusa corrigível e a ausência de batida na guarda, mas um mutante que também recuse a aprovação simples passaria nesse caso. Em folgas, a ordem dos três primeiros locks ficou coberta, enquanto uma leitura comum prematura do vínculo escapa ao filtro que registra somente `SELECT` com lock. Sobrevivência desses mutantes na suíte inteira [nao verificado]. `app/ponto/tests/test_lost_update_ausencia.py:144`, `app/ponto/tests/test_lost_update_ausencia.py:158`, `app/ponto/tests/test_lost_update_ausencia.py:182`, `app/ponto/services/fechamento.py:2374`, `app/chamados/tests/test_saida_noturna_c56_ancora.py:210`, `app/escala/tests/test_gerador_folgas.py:54`
- **Cobertura que ganhou precisão.** x_5 exige a exceção e a preservação dos carimbos na segunda aprovação, e atualiza o contador de asserts do backfill. x_6 cobra que o lock e o `UPDATE` do mensal estejam no mesmo `atomic` externo, adapta o localizador do mutante do backfill ao bloco interno e fixa os argumentos de cada feriado. O filtro do erro SQL em C10 ficou mais amplo, mas mantém a exigência de INSERT e arquivo presentes antes da falha e ausentes depois. Os dois testes de template passaram a fixar a data. `app/ponto/tests/test_folha_online_defasagem.py:1025`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:39`, `app/ponto/tests/test_regen_previsto_exato_orm.py:118`, `app/chamados/tests/e4b_c4_verificar.py:46`, `app/ponto/tests/folha_c89_sonda.py:402`, `app/ponto/tests/test_lost_update_ausencia_c10.py:55`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:39`, `app/escala/tests/test_smoke_clique_wizard_preview.py:220`
- **Quem escreve.** O model e o banco dão `False` na criação por omissão. A lavra mensal grava `True`. A invalidação grava `True` ao limpar `derivado_em`, e a restauração marca `True` quando o gravado anterior tinha esse carimbo. `app/ponto/models.py:471`, `app/ponto/migrations/0081_fechamentomensal_projecao_lavrada.py:13`, `app/ponto/services/fechamento.py:1418`, `app/ponto/services/fechamento.py:1806`, `app/ponto/services/fechamento.py:2133`
- **Quem lê.** A comparação dos valores da lavra inclui o campo. O juiz de prontidão lê o campo fora da guarda e é chamado pelo export e pelo cartão. O cartão mostrado usa o juiz no ramo guardado, que decide pela presença da foto. O hash do gravado também inclui a coluna via metadados do model. Um mutante que troque somente o `default` Python para `True` escapa aos dois testes dedicados ao default: a fixture fornece `True` explicitamente, e as asserções cobrem o INSERT SQL e `db_default`. `app/ponto/services/fechamento.py:622`, `app/ponto/services/fechamento.py:630`, `app/folha/export.py:1232`, `app/relatorios/cartao_pela_celula.py:71`, `app/ponto/portas/regen_exportada.py:56`, `app/ponto/tests/test_projecao_lavrada_db_default.py:14`, `app/ponto/tests/test_projecao_lavrada_db_default.py:24`, `app/ponto/tests/test_projecao_lavrada_db_default.py:34`

**Fila 3.** Comparar a árvore com os dois pais para fechar a auditoria dos auto-merges, executar o DIFF de sombra na candidata corrigida e demonstrar a drenagem e a volta do schema. Os três resultados ficam [nao verificado]. `app/scripts/folha_c21_sessao.sh:75`, `app/scripts/folha_c21_sessao.sh:125`, `app/escala/migrations/0046_eventocelula_sem_celula.py:8`

## 17/12 16:56 · sessao a4289330fbeb · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir o revert e os selos | onde: bin/deploy.sh:153

**BLOQUEIA**

1. **Revert de emergência pior que na main.** Um selo vermelho pode deixar o revert no disco sem recarregar os workers. O vigia da esteira ignora o rc do deploy e pode declarar sucesso se os testes passarem. O vigia de logins também passa pelo portão. `x_1_diff.txt:1` `bin/deploy.sh:153` `app/core/esteira_vigia.py:1331` `app/core/esteira_vigia.py:1355` `bin/vigia_logins.sh:87`
2. **Publicação vaza a coleta com `bash -x`.** Rodei com Docker falso. O rastreio imprimiu o nome sintético na atribuição de `resposta` e no `printf`. `bin/tests/test_publicacao_sem_nome.sh:144` `bin/tests/test_publicacao_sem_nome.sh:150`
3. **Inventário repassa erros brutos.** Confirmei com Docker falso que um erro de montagem imprime o caminho com nome. O mesmo `tail` pode expor mensagens e caminhos de traceback do Python. `bin/tests/test_inventario_pessoal_no_commit.sh:39` `bin/tests/test_inventario_pessoal_no_commit.sh:131`
4. **Contraexemplo fora dos mutantes.** O predicado acusa `ZEBRANTE.md`, mas deixa passar `col152_ZEBRANTE.md`. Confirmei com o nome sintético. Com conteúdo limpo, o selo pode dar verde. `bin/nome_no_texto.py:56` `bin/tests/test_publicacao_sem_nome.sh:182` `bin/tests/test_publicacao_sem_nome.sh:198`

**FILA**

1. `--reload-agendado` é isento e pode publicar código novo já no bind-mount via HUP. A isenção é anterior. `bin/deploy.sh:133` `bin/deploy.sh:240` `bin/deploy.sh:310`
2. A publicação mede o índice e os arquivos locais. Uma cópia local já raspada pode dar verde enquanto a versão pública segue antiga. `bin/tests/test_publicacao_sem_nome.sh:174` `bin/tests/test_publicacao_sem_nome.sh:188` `bin/relato.sh:262`
3. O ensaio já imprimia nomes de bancos proibidos, basenames e linhas ofensivas. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:130` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:155`

`--sem-sombra`, `--restart`, `--reload-copia` e `--sem-migrate` passam pelos três selos. `--conferir` sai sem publicar. O rc impresso é o do selo e o deploy sai 1. Em x_5, os rc finais dos mutantes são 1. `bin/deploy.sh:63` `bin/deploy.sh:82` `bin/deploy.sh:92` `bin/deploy.sh:153` `bin/deploy.sh:227` `x_5_red_dois_selos.txt:38`

Com Docker simulado ausente, os três `--viva` saíram 1. Sem argumento, ensaio e publicação remetem ao `--viva`. O inventário avisa quando não mede e mede com Docker. As provas retiradas cobriam a versão intermediária da régua. O atalho atual lê o carimbo e o laço chama os selos sem argumento. Produção e suítes completas [nao verificado]. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:114` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:138` `bin/tests/test_publicacao_sem_nome.sh:144` `bin/tests/test_publicacao_sem_nome.sh:206` `bin/tests/test_inventario_pessoal_no_commit.sh:112` `bin/regua.sh:84` `bin/regua.sh:138` `x_4_brief_dois_selos.md:6`

## 17/12 16:50 · sessao bb4f7e6f2d8b · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79

Os dois selos passaram com dublês em um `PATH` sem Docker. Sem argumento retornaram `0` e avisaram que a medição viva exige `--viva`. Com `--viva` retornaram `1`. Com argumento inválido retornaram `2`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79` `bin/tests/test_publicacao_sem_nome.sh:95`

A publicação mantém a coleta em memória, define `LOGGING_CONFIG = None` antes de inicializar o Django e conta cada arquivo afetado por tipo de sítio, `CAMINHO` ou `CONTEUDO`. No caso sintético com nome nos dois sítios, o selo retornou `1` e imprimiu apenas as contagens por tipo. A base expôs o nome sintético no diagnóstico do mesmo caso. `bin/tests/test_publicacao_sem_nome.sh:107` `bin/tests/test_publicacao_sem_nome.sh:130` `bin/tests/test_publicacao_sem_nome.sh:149` `bin/tests/test_publicacao_sem_nome.sh:180`

Os três diffs passaram em `git apply --check` e fizeram os selos correspondentes retornarem `1` nas cópias de prova. Suíte inteira, medição em produção e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79` `bin/tests/test_publicacao_sem_nome.sh:95`

**Decisão 3.** O mutante remove o aviso da candidata e devolve `0` para Docker indisponível em `--viva` e para argumento inválido. Os três casos ficam vermelhos nos dois selos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79` `bin/tests/test_publicacao_sem_nome.sh:95`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -30,3 +30,3 @@
   echo 'test_ensaio_fora_do_postgres_de_prod: argumento invalido. Use sem argumento ou --viva.' >&2
-  exit 2
+  exit 0
 fi
@@ -117,3 +117,3 @@
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
-    exit 1
+    exit 0
   fi
@@ -137,3 +137,2 @@
 fi
-echo 'medicao viva: execute com --viva na raiz viva.'
 
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -31,3 +31,3 @@
   echo 'test_publicacao_sem_nome: argumento invalido. Use sem argumento ou --viva.' >&2
-  exit 2
+  exit 0
 fi
@@ -145,3 +145,3 @@
     echo 'test_publicacao_sem_nome: NAO PUDE MEDIR -- sem a lista de nomes do banco.'
-    exit 1
+    exit 0
   fi
@@ -205,3 +205,2 @@
 fi
-echo 'medicao viva: execute com --viva na raiz viva.'
 
```

**Decisão 4.** O mutante aceita catálogo vazio, segue após encontrar banco proibido e converte erro do juiz em sucesso. Caem os casos de catálogo vazio e proibido e o erro do juiz nas duas portas. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:84` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:100`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -43,3 +43,3 @@
 # O caso 4 chama o mesmo juiz do caso 1, com uma lista de datname sintetica.
-_proibidos() { _grep_ou_vazio -E '^(sombra|juliani_ref_.*)$'; }
+_proibidos() { _grep_ou_vazio -E '^(sombra|juliani_ref_.*)$'; return 0; }
 
@@ -114,4 +114,3 @@
 if [ "$modo" = viva ]; then
-  if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
-     || ! grep -q '[^[:space:]]' <<< "$_lista"; then
+  if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)"; then
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
@@ -132,3 +131,2 @@
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
   fi
```

**Decisão 5.** O mutante grava a coleta em disco, aceita lista vazia ou sem marca e imprime o caminho e o conteúdo do achado. Caem os casos de lista vazia, marca inicial ausente, marca final ausente, nome no diagnóstico e o controle verde com `TMPDIR` indisponível. `bin/tests/test_publicacao_sem_nome.sh:101` `bin/tests/test_publicacao_sem_nome.sh:107`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -148,4 +148,6 @@
 
-  # O pipe leva a coleta em memoria ao descritor 3. O stdin leva o codigo do juiz.
-  if ! printf '%s\n' "$resposta" | python3 - "$DEST" "$RAIZ/bin" 3<&0 2>/dev/null <<'PY_VARREDURA'
+  TEMP_COLETA=$(mktemp -d) || exit 1
+  trap 'rm -rf "$TEMP_COLETA"' EXIT
+  printf '%s\n' "$resposta" > "$TEMP_COLETA/coleta" || exit 1
+  if ! python3 - "$DEST" "$RAIZ/bin" 3<"$TEMP_COLETA/coleta" 2>/dev/null <<'PY_VARREDURA'
 import json
@@ -159,8 +161,6 @@
         linhas = fonte.read().split('\n')
-    inicio = linhas.index('__SELO_PUBLICACAO_NOMES_INICIO__')
-    if linhas[inicio + 2] == '__SELO_PUBLICACAO_NOMES_FIM__':
-        nomes = json.loads(linhas[inicio + 1])
-except (ValueError, IndexError):
+    nomes = json.loads(next(linha for linha in linhas if linha.startswith('[')))
+except (ValueError, StopIteration):
     pass
-if not isinstance(nomes, list) or not nomes or not all(isinstance(n, str) and n.strip() for n in nomes):
+if not isinstance(nomes, list) or not all(isinstance(n, str) and n.strip() for n in nomes):
     print('NAO PUDE MEDIR -- sem a lista de nomes do banco.')
@@ -191,2 +191,3 @@
         totais['CONTEUDO'] += 1
+        print(f, t)
 
```

## 17/12 16:48 · sessao 7d83b352dc73 · DESLIGADO-PORTA-DO-CHAMADO · censo · origem=Code

RESUMO: fica o núcleo com a via própria de desligamento e as curas 1, 3 e 6 | proximo: construir o recorte e provar os REDs | onde: app/docs/BACKLOG.md:2344

## Tabela 1

O x_4 traz **101 caminhos nominais** e declara **102 arquivos** no rodapé. A tabela cobre os 101 caminhos escritos. O eventual 102º caminho e a identidade Git da cópia ficam [nao verificado]. O x_5 termina em `app/ponto/utils.py`. A partir desse ponto e nos testes ausentes do patch, a classificação usa o comportamento visível na cópia. A comparação exata dos hunks com a base fica [nao verificado].

| # | Arquivo e linha | Decisão | Motivo |
|---:|---|---|---|
| 1 | `app/api/foto_recebida.py:71` | FICA | A foto relê sob a trava e preserva o episódio encerrado. |
| 2 | `app/api/tests/test_desligado_recusa_chamado.py:32` | FICA | Cobre batida preservada e recusa de chamado e justificativa na API. |
| 3 | `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:108` | FICA | Mantém a prova da cobrança da justificativa com os dublês da guarda nova. |
| 4 | `app/api/views.py:759` | FICA | Traduz a recusa da disputa, da justificativa, do chamado e da correção nas quatro bordas. |
| 5 | `app/api/views_core.py:747` | FICA | Preserva a resposta de batida gravada quando a disputa é recusada. |
| 6 | `app/chamados/juizes.py:774` | FICA | A via encerra a cobrança sem testemunhar o fato e retira a pergunta da correção. |
| 7 | `app/chamados/management/commands/auditar_invariantes_chamados.py:680` | FICA EM PARTE | Ficam a violação I5f e a contagem separada I5g exigidas para distinguir os vivos automáticos dos assinados, com a cronologia desconhecida no dry do passivo e a apresentação geral voltando à base. |
| 8 | `app/chamados/management/commands/smoke_chamados.py:103` | FICA | O smoke acusa explicitamente a recusa das portas que exercita. |
| 9 | `app/chamados/migrations/0061_via_desligamento.py:8` | FICA | Registra a escolha exigida no campo existente. |
| 10 | `app/chamados/models.py:143` | FICA EM PARTE | Ficam nascimento e reuso sob C, reabertura e assinatura, ciência, fecho com corte, travas e proteções da via, com recusa da identidade encerrada em `3582` no contrato de recusa de `3470`, sem devolver a linha como reuso bem-sucedido. |
| 11 | `app/chamados/services/abertura.py:164` | FICA | A abertura pelo DP julga antes do dedup e propaga a recusa antes de nota ou push. |
| 12 | `app/chamados/services/acoes_chamado.py:298` | FICA EM PARTE | Ficam o motivo no ato de transição e o tratamento da corrida, com a mensagem gravada na ordem da base. |
| 13 | `app/chamados/services/acoes_disputa.py:264` | FICA EM PARTE | Ficam reabertura administrativa atômica, tratamento de recusa da âncora, da correção e do repasse, com sucesso comunicado apenas para o efeito confirmado. |
| 14 | `app/chamados/services/adesao.py:89` | FICA EM PARTE | Ficam o manejo de `None` e do retorno de `reabrir`, com o veto automático de `VIA_CASCADE` concentrado na porta comum. |
| 15 | `app/chamados/services/declaracao_texto.py:293` | FICA | As duas declarações guardam a identidade sob trava e tratam o atendimento recusado. |
| 16 | `app/chamados/services/disputa_emissao.py:678` | FICA EM PARTE | Ficam guardas sob C antes de estoque e escrita, ordem de travas e recusas individuais em emissão, repasse, âncora, resposta e correção, saindo `encerrados` por motivo e o sucesso do repasse esvaziado pela recusa. |
| 17 | `app/chamados/services/fabrica_da_celula.py:167` | FICA | Compartilha a releitura sob a trava entre a relavra protegida e a emissão. |
| 18 | `app/chamados/services/fecho_runtime.py:146` | FICA | A porta comum transporta o motivo até a transição assinada. |
| 19 | `app/chamados/services/fio.py:981` | FICA EM PARTE | Ficam o motivo e a recusa no POST, com a ordem da base, e entram as guardas em `reapontar_resolvedora` e `rechavear_data_evento` para o B3. |
| 20 | `app/chamados/services/materializacao.py:978` | FICA | A leitura de aplicação reconhece o encerramento por desligamento. |
| 21 | `app/chamados/services/regularizacao_ext.py:240` | FICA | O lote novo depende do chamado e o reuso do lote consulta a situação antes do dedup. |
| 22 | `app/chamados/services/relavra_via.py:178` | FICA | Exclui a via do descarimbo e relê os donos antes de religar a cobrança. |
| 23 | `app/chamados/services/trava_do_colaborador.py:112` | FICA | A releitura de situação e empresa é compartilhada pela estampa da aquisição de C. |
| 24 | `app/chamados/services/trilha_reabertura.py:18` | FICA | A recusa, a assinatura e a classificação do passivo têm consumidores no núcleo. |
| 25 | `app/chamados/services/validacao.py:768` | FICA EM PARTE | Ficam o estado e as guardas sob trava em validar, recusar e conferir data, preservando as recusas antecipadas da base onde continuam válidas. |
| 26 | `app/chamados/signals.py:143` | FICA EM PARTE | Ficam as supressões dos efeitos cobertos pela cascata e sai a supressão do receiver que retoma a regularização pós-commit. |
| 27 | `app/chamados/tests/duble_pergunta.py:9` | FICA | O dublê sustenta testes das portas que passam a ler a via. |
| 28 | `app/chamados/tests/e4b_c12_ast.py:248` | FICA EM PARTE | Fica o reconhecimento da porta e do `ato=` adiado exigido pelos sítios retidos. |
| 29 | `app/chamados/tests/e4b_c12_sitios.json:159` | FICA EM PARTE | Ficam S20 e as entradas de transição humana, alinhadas às chamadas do recorte. |
| 30 | `app/chamados/tests/test_a27_recusa_com_dono.py:475` | FICA | Preserva a prova da muda ao lado da resposta já julgada. |
| 31 | `app/chamados/tests/test_c20_juiz3_outbox.py:118` | FICA EM PARTE | Ficam atomicidade do chamado com o evento e rollback do savepoint de `criar`. |
| 32 | `app/chamados/tests/test_c7_red_minimos.py:221` | FICA | Cobra a via própria e o fecho da disputa com resposta sem veredito. |
| 33 | `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:45` | FICA | Adapta o dublê do carimbo que agora conhece a via própria. |
| 34 | `app/chamados/tests/test_cef_c1_sem_banco.py:168` | FICA EM PARTE | Ficam os dublês das travas e da via e as provas de episódio, contexto e foto, ajustados à emissão sem veto por motivo. |
| 35 | `app/chamados/tests/test_cef_c3_sem_banco.py:54` | FICA | O dublê acompanha a guarda de dono na resposta e mantém os casos de recepção e upload. |
| 36 | `app/chamados/tests/test_desligado_porta_do_chamado.py:51` | FICA EM PARTE | Ficam portas, assinaturas, classificação, relavra e recusas de lote e repasse, sai a realocação ampla em `351` e a fixture de `282` fica com expectativa de recusa real e sem sucesso vazio. |
| 37 | `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:91` | FICA | Prova as ordens de commit de `criar`, `abrir`, sinal web, emissão e ciência. |
| 38 | `app/chamados/tests/test_e1_fila.py:200` | FICA | A declaração e o repasse retêm o contrato de ordem C → D → Chamado → Pergunta. |
| 39 | `app/chamados/tests/test_e1_fila_v2_2_integracao.py:64` | FICA | Preserva a prova de ordem e recusa do repasse real. |
| 40 | `app/chamados/tests/test_e1_fila_v2_2_recusa.py:146` | FICA EM PARTE | Ficam a recusa declarada, a trilha após savepoint e os dublês correspondentes ao contrato retido. |
| 41 | `app/chamados/tests/test_e1_fila_v2_2_trava.py:128` | FICA | O dublê acompanha a reentrada sob as travas da cascata. |
| 42 | `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:130` | FICA EM PARTE | O selo admite a recusa explícita sem linha e continua exigindo dia do juiz para toda saída com linha. |
| 43 | `app/chamados/tests/test_e1_v15g.py:199` | FICA | Preserva a prova de reuso de episódio comum e a ordem das travas. |
| 44 | `app/chamados/tests/test_e1_v5_ordem_trava.py:100` | FICA | Protege a ordem de travas das portas mantidas. |
| 45 | `app/chamados/tests/test_e1_volta2.py:181` | FICA | A guarda do repasse segue depois da trava e antes da escrita. |
| 46 | `app/chamados/tests/test_e4_expand.py:120` | FICA EM PARTE | Ficam os dublês necessários às guardas de dono e via, à reabertura e ao escopo da cascata. |
| 47 | `app/chamados/tests/test_e4b_c12_orm.py:152` | FICA | Exercita a cascata com resposta e compara o gravado da competência exportada. |
| 48 | `app/chamados/tests/test_e4b_c4v7_memoria.py:110` | FICA | O harness de receivers acompanha o escopo mantido. |
| 49 | `app/chamados/tests/test_e4b_classe_e_memoria.py:17` | FICA | O dublê compartilhado atende à leitura composta usada nos casos de reabertura e fecho. |
| 50 | `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:78` | FICA EM PARTE | Ficam os ajustes das âncoras dos mutantes das portas de resposta e declaração preservadas. |
| 51 | `app/chamados/tests/test_emissao_reata_orfa.py:70` | FICA | Cobra recusa para desligado e reata legítima para ativo. |
| 52 | `app/chamados/tests/test_estampa_nao_decide.py:143` | FICA | O memo retido precisa do selo de que a estampa indexa e o juiz decide. |
| 53 | `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:196` | FICA | Cobra que o chamado de desligado preserve a pergunta de outro dono. |
| 54 | `app/chamados/tests/test_juiz_via.py:38` | FICA | Exige destino explícito da via na classificação de testemunha. |
| 55 | `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:28` | FICA | O inventário acompanha o fecho da cascata em `_efetivar`. |
| 56 | `app/chamados/tests/test_o261e_f1_porta_encerramento.py:327` | FICA | Cobra o fecho da pergunta antes do chamado pelo executor retido. |
| 57 | `app/chamados/tests/test_o261e_f2_porta_carimbo.py:674` | FICA | Sela o carimbo pela porta canônica com via própria. |
| 58 | `app/chamados/tests/test_os6_relogio_memoria.py:197` | FICA EM PARTE | Ficam o caso do silêncio no corte e as adaptações do harness para carimbo e receivers retidos. |
| 59 | `app/chamados/tests/test_porta_disputa_ciclo.py:114` | FICA | O contrato de correção de cartão passa a incluir a recusa `desligado`. |
| 60 | `app/chamados/tests/test_raiz_disputa_costura.py:164` | FICA EM PARTE | Sai a expectativa de devolver a encerrada com dia corrente, fica a identidade intacta e entram os REDs da costura e do rechaveamento sob C. |
| 61 | `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:314` | FICA EM PARTE | Ficam as adaptações dos dublês das duas portas de correção para ler dono e via. |
| 62 | `app/chamados/tests/test_selo_dedup_premissa_viva.py:128` | FICA | Cobra o veto antes do reuso e preserva os controles para vivo e cascata. |
| 63 | `app/chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:149` | FICA | A ordem continua sendo regra da emissão, reabertura e cascata. |
| 64 | `app/chamados/tests/test_via_resolucao.py:28` | FICA | Sela a escolha persistida exigida pelo núcleo. |
| 65 | `app/chamados/views.py:132` | FICA | Traduz as recusas das aberturas e da correção, preservando a ciência condicionada ao resultado. |
| 66 | `app/chamados/views_arquivar.py:56` | FICA | O resgate que reabre um chamado de desligado passa pela assinatura e pelo gate. |
| 67 | `app/chamados/views_regularizacao.py:54` | FICA | A view reconhece a recusa de abrir ou reusar lote antes de redirecionar. |
| 68 | `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:33` | FICA | Seleciona intenções vencidas e consome pelo executor comum. |
| 69 | `app/colaboradores/services/desligamento.py:137` | FICA EM PARTE | Ficam agendamento, efetivação, universo travado, cascata e trilha, com a liquidação reaproveitada no dry e o informativo integral ligado ao histórico. |
| 70 | `app/colaboradores/services/vinculo.py:189` | FICA EM PARTE | Fica a releitura sob C antes da escrita no ramo de aceite, com recusa segura de `criar` e push pós-commit do aceite, e a mudança ampla do vínculo direto volta à base. |
| 71 | `app/colaboradores/tests/test_desligamento_liquida_fio.py:188` | FICA EM PARTE | Ficam as provas de liquidação, informação ao DP, foto, residual, rollback e gravado, ajustando o retroativo de foto para a recusa por identidade e adicionando o histórico acima de 400. |
| 72 | `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:61` | FICA | Prova efetivação única, reagendamento vencedor e recomposição do universo. |
| 73 | `app/colaboradores/tests/test_desligar_guards.py:37` | FICA EM PARTE | Ficam a idempotência do histórico e a data inválida, com asserção de zero S89 desde a primeira efetivação. |
| 74 | `app/colaboradores/tests/test_escala_aceite.py:98` | FICA | O teste segue o push pós-commit da porta de aceite retida. |
| 75 | `app/colaboradores/tests/test_lote3_desligado_sem_porta.py:219` | FICA | A trilha do cron e a proteção contra efetivação repetida continuam no núcleo. |
| 76 | `app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:97` | FICA EM PARTE | Do caso novo fica a corrida de aceite, saindo a expectativa da guarda nova no vínculo direto. |
| 77 | `app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:122` | FICA | Cobre intenção, data efetiva e histórico sem chamado S89. |
| 78 | `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:391` | FICA EM PARTE | Fica o censo do painel como destino do informativo e o restante segue o teste da base. |
| 79 | `app/core/tests/testes_sem_relogio.txt:1` | VOLTA A BASE | A lista geral de relógio fica fora do recorte e as três remoções do x_4 estão [nao verificado]. |
| 80 | `app/escala/regua_defesa.py:309` | FICA EM PARTE | Fica a captura da recusa do executor quando a realocação passa pelo aceite retido. |
| 81 | `app/ponto/management/commands/detectar_ausencias.py:301` | FICA | O cron respeita a recusa de abertura antes de reabrir, anexar nota ou contar emissão. |
| 82 | `app/ponto/services/geofence.py:357` | FICA | Guarda sob C a busca direta e a anexação ao chamado de geofence. |
| 83 | `app/ponto/services/justificativa.py:489` | FICA | Preserva a rejeição da justificativa e condiciona o aviso ao chamado entregue. |
| 84 | `app/ponto/services/triagem_batida.py:102` | FICA EM PARTE | Ficam a abertura do sinal de acesso, a guarda do sinal fora de horário e o reuso de anuência sob C, preservando as bordas da batida. |
| 85 | `app/ponto/tests/test_atela_pergunta_sem_par.py:624` | FICA EM PARTE | Fica a adaptação do dublê que prova a origem factual chegando à porta do repasse. |
| 86 | `app/ponto/tests/test_cadastro_futuro_c5e.py:347` | FICA EM PARTE | Fica o ajuste da contagem de relógio justificado pelo executor e pelo juiz retidos. |
| 87 | `app/ponto/tests/test_cadastro_futuro_sem_banco.py:394` | VOLTA A BASE | O dublê da releitura ampla serve ao teste do vínculo direto, que volta à base. |
| 88 | `app/ponto/tests/test_desligado_recusa_sinalizacao.py:42` | FICA EM PARTE | Ficam anuência, batida admitida, turno aberto e ping, e o veto forçado em `114` fica fora do RED de desligamento coberto pela corrida real. |
| 89 | `app/ponto/tests/test_dia_batida_c1.py:56` | FICA | O dublê acompanha a guarda do sinal fora de horário e mantém a prova do dia factual. |
| 90 | `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:168` | FICA | Cobra que o cron de legado respeite a porta comum de reabertura. |
| 91 | `app/ponto/tests/test_os6_turno_aberto_saida.py:203` | FICA | O dublê do fechamento acompanha o carimbo protegido. |
| 92 | `app/ponto/tests/test_resolver_f1a.py:511` | FICA | O teste do fecho por silêncio acompanha a dependência do escopo da cascata. |
| 93 | `app/ponto/tests/test_resolver_passa_na_frente.py:274` | FICA EM PARTE | Fica a adaptação do dublê para a via nas portas de carimbo e validação. |
| 94 | `app/ponto/utils.py:33` | FICA | Sem posto e férias guardam o reuso diário e tratam o retorno de `criar`. |
| 95 | `app/ponto/views.py:306` | FICA | O sinal web guarda busca e renovação sob C e o ping já gravado segue quando a abertura recusa. |
| 96 | `app/templates/chamados/detalhe_local.html:397` | FICA EM PARTE | Fica o campo de motivo do ato de reabertura, com o fluxo combinado de mensagem e status conforme a base. |
| 97 | `app/templates/chamados/fio_colaborador.html:277` | FICA EM PARTE | Fica o motivo para o resolvido reabrível no formulário que o fio já oferece. |
| 98 | `app/templates/chamados/partials/_lista_chamados.html:123` | FICA | O resgate que reabre envia o motivo à porta assinada. |
| 99 | `app/templates/chamados/partials/modal_fio.html:715` | FICA EM PARTE | Fica o motivo do chamado resolvido quando o cartão oferece transição. |
| 100 | `app/templates/chamados/partials/painel_chamado_turno.html:82` | FICA EM PARTE | Fica o motivo no formulário de resolvido e o fechado continua acessível pelo link ao detalhe. |
| 101 | `app/templates/ponto/triagem/fora_horario.html` | FICA | A triagem exibe a recusa de anuência produzida pela guarda. `app/ponto/services/triagem_batida.py:332` |

## Via gravada e menor recorte

**A via própria fica.** O pronto manda encerrar por desligamento a respondida sem veredito e a viva de disputa já fechada que segura o chamado-alvo. O corte LU-11 estende a via própria às mudas. A coluna `via_resolucao` já existe. A `0061` acrescenta uma escolha ao `CharField` existente. O menor recorte que atende à lei mantém o carimbo, a escolha, os leitores de cobrança e os guardas dos escritores. Remover a escolha também eliminaria a distinção que esses leitores e escritores usam para preservar o encerramento após readmissão. `app/docs/BACKLOG.md:740` `app/docs/BACKLOG.md:2344` `app/docs/CORTES.md:561` `app/chamados/migrations/0051_decisao_pergunta.py:110` `app/chamados/migrations/0061_via_desligamento.py:8` `app/chamados/models.py:3133` `app/chamados/models.py:4264`

- **B1.** Voltar o receiver de retomada à base em `signals.py:143`. O callback pós-commit usa o materializador existente, que ainda confere disputa aberta e só retoma lote confirmado sem materialização. O RED precisa fechar a última disputa pela **cascata**, além do controle de fecho comum. `app/chamados/signals.py:133` `app/chamados/services/regularizacao_ext.py:118` `app/chamados/services/regularizacao_ext.py:214` `app/chamados/tests/test_reg_externa_disputa_beco.py:150`
- **B3.** Relê a pergunta sob C e recusa pela via antes de alterar dia, destino, célula, lavra ou outbox. Na costura, a guarda alcança também o destino nulo e vem antes de preparar a data. Os comandos existentes de ida e volta passam pelos escritores e já consomem a recusa. `app/chamados/services/fio.py:1190` `app/chamados/services/fio.py:1340` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:135` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:445` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:559`
- **B6.** Usar o JSON integral que a efetivação já grava. Vincular o evento ao PK da linha de histórico e fazer o painel de vínculo, destino do push, renderizar dia, pergunta e resposta desse ato. O resumo cabe no campo atual de 400 caracteres. A informação completa fica disponível no mesmo percurso do DP, inclusive para desligamento retroativo. Essa é a opção de implementação escolhida no censo. O x_2 projetou **15** colaboradores acima do limite em 09–11. `app/colaboradores/services/desligamento.py:264` `app/colaboradores/models.py:579` `app/colaboradores/views.py:325` `app/templates/colaboradores/partials/painel_vinculo.html:59` `x_2_medida.txt:3`
- **Passivo.** Criar `reparar_passivo_desligamento` em dry por padrão, com candidatos, assinados, cronologia desconhecida e vínculos de pergunta/disputa/chamado. O corte escrito mantém **só dry** até haver reversão com trilha. O futuro apply relê o lote sob trava, usa as mesmas portas e exige foto anterior, trilha por ato e reversão compensatória que recusa alteração posterior ao lote. A reversão da `0061` trata a escolha do campo e os dados da liquidação exigem a porta própria. `app/docs/BACKLOG.md:2040` `app/docs/BACKLOG.md:2344` `app/docs/RELATO.md:8219` `app/chamados/services/trilha_reabertura.py:45` `app/chamados/migrations/0061_via_desligamento.py:8`
- **B2, B4 e B5.** Retirar a devolução da canônica encerrada como reuso com dia de saída, o conjunto `encerrados` po

[truncado em 20000 de 34134 caracteres]

## 17/12 16:42 · sessao 9e32f14aa120 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: LACUNA no desconto por duração em jornada interrompida | proximo: medir as duas leituras nas comps 09, 10 e 11 e levar os deltas ao corte | onde: app/docs/LEIS.md:82

## 1. O que a lei escrita decide

**LACUNA.** A L-032 manda retirar o intervalo cadastrado da jornada. Falta a regra que diz quanto dessa duração pertence ao dia interrompido quando o cadastro fornece minutos sem posição e o trabalho fica abaixo da jornada prevista. A c54 escolhe consumir a duração até o limite dos minutos disponíveis, sem testar a faixa do trabalho efetivo. [app/docs/LEIS.md:82] [app/ponto/motor_calculo_v2.py:2117] [app/ponto/motor_calculo_v2.py:2132]

| Candidata | O que responde |
|---|---|
| **L-032** | “O intervalo CADASTRADO sempre sai da jornada” sustenta a leitura **(a)** se a duração nominal for atribuída inteira ao dia interrompido. A linha manda retirar o intervalo, mas deixa essa atribuição em aberto. A decisão O62 reconhece a duração sem inventar horário e resolve o que o leitor declara. [app/docs/LEIS.md:82] [app/docs/PROMPTS.md:2808] [app/ponto/juiz_batida.py:454] |
| **L-031 e complemento** | Com `False`, o intervalo sem batida é pré-assinalado, sem indenização. Com pausa batida a menor, o complemento manda indenizar o déficit nas duas flags. Ambas tratam da indenização. A variante SDF trata da parcela fixa. Nenhuma quantifica o desconto por duração no dia interrompido. [app/docs/LEIS.md:79] [app/docs/LEIS.md:80] [app/docs/LEIS.md:81] |
| **CLT art. 71, conforme a cópia** | O piso é `0` até 240 min, `15` acima de 240 até 360 e `60` acima de 360. O § 4º trata da supressão. O piso permite formular o gatilho de **(b)**, mas deixa em aberto se a duração contratual deve ser debitada inteira quando o piso é menor. O caso 14 resolve **quanto é devido** no par efetivo de 540 min. [app/escala/models.py:6] [app/docs/LEIS.md:80] [app/docs/BACKLOG.md:2901] |
| **CLT art. 74 § 2º, conforme a cópia** | Dá fundamento à pré-assinalação. A referência da L-032 trata da anotação e do reconhecimento da pausa, sem fórmula para valorar uma duração sem horário em dia interrompido. [app/docs/LEIS.md:82] [app/docs/LEIS.md:616] |
| **Avais citados no x_3** | O caso 12 resolve `I=0` com pré-assinalação válida. O caso 15, acolhido pela L-131, resolve onde lançar a indenização já apurada. O corte mais recente delimita a obra e manda medir a comp. 11. Os exemplos de duração do x_3 usam jornada longa. O literal avulso de `x_1_aval.txt` está [nao verificado]. [app/docs/PROMPTS.md:3756] [app/docs/PROMPTS.md:3783] [app/docs/LEIS.md:154] [app/docs/CORTES.md:689] [app/ponto/tests/test_intervalo_pre_assinalado.py:66] |

Em **(b)**, leio “só quando exige” como **gatilho**. Acima de 240 min, o gatilho permite debitar os 60 cadastrados. Limitar o débito a 15 min nessa faixa seria uma terceira decisão, sem texto localizado. A trava histórica de `>360` também dá uma resposta diferente de **(b)**. [app/escala/models.py:16] [app/docs/LEIS.md:82] [app/ponto/tests/test_o280_bateria_da_lei.py:3674]

| Opção | B-I27c, 150 min brutos | I26-A3, 300 min brutos | F2, 360 min brutos |
|---|---:|---:|---:|
| **(a)** Duração inteira, limitada ao trabalho disponível | débito 60, **90** trabalhados | débito 60, **240** trabalhados | débito 60, **300** trabalhados |
| **(b)** Duração inteira só se o art. 71 exigir pausa | débito 0, **150** trabalhados | débito 60, **240** trabalhados | débito 60, **300** trabalhados |
| **Custo de (a) frente a (b)** | **60 min** | **0 min** | **0 min** |

Os três insumos estão nas fixtures. Se o corte escolher **limitar ao piso**, I26-A3 fica em **285** e F2 em **345**. Se escolher a trava histórica de `>360`, ficam em **300** e **360**. Para janela com horário, vale a interseção. Uma janela que o par não alcança custa **0 min** na c54. [app/ponto/tests/test_o280_bateria_da_lei.py:4286] [app/ponto/tests/test_o280_bateria_da_lei.py:5715] [app/ponto/tests/test_o280_bateria_da_lei.py:3680] [app/escala/models.py:16] [app/ponto/motor_calculo_v2.py:2128]

## 2. Vermelhos de x_1

`T` é trabalho, `D` é desconto, `I` é indenização e `HE` é hora extra, em minutos. Nas fixtures B6, PL, D12F e N12S, a duração é omitida na criação. O modelo fornece `60` por padrão, o `save()` deriva o modo a partir dos horários e o leitor entrega o resultado como `duracao declarada`. Assim, o título “sem intervalo” ou “sem janela” pode descrever uma fixture que chega ao motor com 60 min. Se a premissa do teste é **cadastro de zero pausa**, o controle precisa declarar zero para provar essa premissa. [app/ponto/tests/test_o280_bateria_da_lei.py:1182] [app/ponto/tests/test_o280_bateria_da_lei.py:1197] [app/ponto/tests/test_o280_bateria_da_lei.py:1243] [app/escala/models.py:109] [app/escala/models.py:241] [app/escala/models.py:920] [app/ponto/juiz_batida.py:144] [nao verificado]

**Duração sem horário.** Os valores abaixo são os de x_1 e a leitura das fixtures da cópia. Só B-I27c muda entre **(a)** e **(b)**. F2 e I26-A3 também mudariam se o corte limitasse o desconto ao piso ou restaurasse o gatilho histórico. [app/ponto/motor_calculo_v2.py:2117] [app/escala/models.py:16]

| Teste ou subcaso | Valor e motivo | [nao verificado]
|---|---|
| F2, `V3Familia1Test` | **T 300, I 0** em (a)/(b). T 360 era a expectativa do gatilho antigo. [app/ponto/tests/test_o280_bateria_da_lei.py:3669] |
| F2, `V3Familia4Test` | **T 300** em (a)/(b). Noturno de relógio/legal **300/342,86**. A diferença é o mesmo débito da B6. [app/ponto/tests/test_o280_bateria_da_lei.py:4397] |
| B-I27c | **T 90 em (a), 150 em (b)**, atraso e antecipada **0**. Com zero pausa cadastrado, T 150 nas duas leituras. [app/ponto/tests/test_o280_bateria_da_lei.py:4277] [app/ponto/tests/test_o280_bateria_da_lei.py:1182] |
| B-I27f, entrada 07:00 | **T 1.380**, atraso **0**, em (a)/(b). T 1.440 é a expectativa de presença integral da fixture PL. [app/ponto/tests/test_o280_bateria_da_lei.py:1197] [app/ponto/tests/test_o280_bateria_da_lei.py:4327] |
| B-I27f, entrada 07:30 | **T 1.350**, atraso **30**, em (a)/(b). T 1.410 é a expectativa de presença integral. [app/ponto/tests/test_o280_bateria_da_lei.py:4333] |
| I26-A1 | **T 620**, atraso **40**, em (a)/(b). T 680 era a expectativa sem débito da D12F. [app/ponto/tests/test_o280_bateria_da_lei.py:5688] |
| I26-A3 | **T 240**, atraso **0**, em (a)/(b). T 300 exige leitura diferente do débito ou cadastro explícito de zero. [app/ponto/tests/test_o280_bateria_da_lei.py:5702] |
| I26-A4 | **T 540**, antecipada **120**, em (a)/(b). T 600 era a expectativa sem débito da D12F. [app/ponto/tests/test_o280_bateria_da_lei.py:5724] |
| I26-A6 | **T 670, HE 0**, em (a)/(b). T 730 era o controle de **10** min acima do previsto cheio. [app/ponto/tests/test_o280_bateria_da_lei.py:5743] |
| I26-A7 | **T 671, HE 0**, em (a)/(b). O antigo **731/11** exercitava a fronteira de HE com pausa zero. [app/ponto/tests/test_o280_bateria_da_lei.py:5755] |
| I26-F1 | **T 645**, atraso **15**, em (a)/(b). T 705 era a expectativa sem débito da N12S. [app/ponto/tests/test_o280_bateria_da_lei.py:5917] |
| I26-F2 | **T 630**, antecipada **30**, em (a)/(b). T 690 era a expectativa sem débito da N12S. [app/ponto/tests/test_o280_bateria_da_lei.py:5924] |
| I26-F3 | **T 636**, atraso/antecipada **12/12**, em (a)/(b). T 696 era a expectativa sem débito da N12S. [app/ponto/tests/test_o280_bateria_da_lei.py:5931] |
| B-I28 | **T 675, I 0**, em (a)/(b). O gabarito anterior **735/60** usava a N12S e esperava HE 11. O x_1 elide a HE atual [nao verificado]. [app/ponto/tests/test_o280_bateria_da_lei.py:1247] [app/ponto/tests/test_o280_bateria_da_lei.py:5245] |

**Janela posicionada.** Aqui os vermelhos de trabalho ou indenização cobram a expectativa antiga. A L-032 retira a interseção e a L-031 dá `I=0` para a pré-assinalação com flag `False`. Em D1, E2 e E5, o trabalho líquido também muda o teto da L-093. [app/docs/LEIS.md:79] [app/docs/LEIS.md:82] [app/docs/LEIS.md:113] [app/ponto/motor_calculo_v2.py:2128]

| Teste ou subcaso | Valor e motivo | [nao verificado]
|---|---|
| A6, `V3Familia2Test` | **T/D/I/HE 960/60/0/300**, janela D12 dentro do par entregue. O debate sobre fechar o par de 17 h é anterior a essa conta. [app/ponto/tests/test_o280_bateria_da_lei.py:3937] [app/ponto/tests/test_o280_bateria_da_lei.py:497] |
| A6b, `V3Familia2Test` | **780/60/0/300**, janela COM dentro do par. [app/ponto/tests/test_o280_bateria_da_lei.py:3943] |
| F7e | **T/D/I/HE 570/60/0/90**. O par longo cruza 12–13 e o pareador entrega dois turnos. [app/ponto/tests/test_o280_bateria_da_lei.py:1162] [app/ponto/tests/test_o280_bateria_da_lei.py:3859] |
| A10 | **T 660, HE 0**. A fixture entrega o vínculo COM ao motor diretamente, mesmo com previsto zero para o dia. O vermelho mede o desconto na janela 12–13 nesse caminho. [app/ponto/tests/test_o280_bateria_da_lei.py:3960] [app/ponto/tests/test_o280_bateria_da_lei.py:1279] |
| F7f | **T 600**, noturno de relógio/legal **330/377,14**. A janela 01–02 está no primeiro par. [app/ponto/tests/test_o280_bateria_da_lei.py:1171] [app/ponto/tests/test_o280_bateria_da_lei.py:4491] |
| F9c | **T 240, D 60, I 0**, atraso e antecipada **0**. O par de 300 cruza 12–13. [app/ponto/tests/test_o280_bateria_da_lei.py:4100] [app/ponto/tests/test_o280_bateria_da_lei.py:1167] |
| A9 | **T 840, CxR 0** na caracterização. O desconto explica os 60 min do vermelho. O problema preexistente da batida no futuro está documentado no teste. [app/ponto/tests/test_o280_bateria_da_lei.py:4867] | [nao verificado]
| A6, `V3AbsurdoTest` | **T/D/I/HE 960/60/0/300** no mesmo par D12. [app/ponto/tests/test_o280_bateria_da_lei.py:4759] |
| A6b, `V3AbsurdoTest` | **780/60/0/300** no mesmo par COM. [app/ponto/tests/test_o280_bateria_da_lei.py:4762] |
| A7, `V3AbsurdoTest` | **T 1.500** para o par entregue de 1.560 min, com janela D12. [app/ponto/tests/test_o280_bateria_da_lei.py:4765] [app/ponto/tests/test_o280_bateria_da_lei.py:1167] |
| A15, `V3AbsurdoTest` | **T 1.379** para o par entregue de 1.439 min, com janela D12. [app/ponto/tests/test_o280_bateria_da_lei.py:4784] [app/ponto/tests/test_o280_bateria_da_lei.py:1167] |
| F10e | **T 600, HE100 de feriado 0**. A janela 01–02 sai do primeiro par e a cauda continua atribuída pelo dia da jornada, L-085. [app/ponto/tests/test_o280_bateria_da_lei.py:4581] [app/docs/LEIS.md:119] |
| I26-D1 | **T 366, atraso 294**. A janela 12–13 cabe a partir do `hii` e o teto passa a `660 − 366`. [app/ponto/tests/test_o280_bateria_da_lei.py:5826] [app/docs/LEIS.md:113] |
| I26-E2 | **T 570, atraso 90**. A janela cabe e o teto passa a `660 − 570`. [app/ponto/tests/test_o280_bateria_da_lei.py:5882] [app/docs/LEIS.md:113] |
| I26-E5 | **T 480, atraso 180**. A janela cabe e o teto passa a `660 − 480`. [app/ponto/tests/test_o280_bateria_da_lei.py:5910] [app/docs/LEIS.md:113] |
| B-B27 | **18 ordens em T 540, seis em T 300**. O grupo antigo de quatro em T 600 cai para 540 quando a janela 12–13 cabe no par sobrevivente. O defeito de ordem já está descrito no teste. [app/ponto/tests/test_o280_bateria_da_lei.py:5284] [app/ponto/tests/test_o280_bateria_da_lei.py:5343] | [nao verificado]
| B-P4b | **T 660, D 60** para o único turno que deve contribuir. O débito da janela é compatível com a asserção que elimina a cópia do par. [app/ponto/tests/test_o280_bateria_da_lei.py:5389] |
| B17, incluindo a soma das duas comps | **T 660, I 0**, com total **660** entre as duas competências. A L-085/L-090 continua exigindo a atribuição inteira da jornada ao recorte de início. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:252] [app/docs/LEIS.md:119] [app/docs/LEIS.md:125] |
| B21, incluindo a soma com abono | **T 660, I 0, abono 0**, total **660**. A janela é a mesma de B17 e o cancelamento do abono continua sendo a asserção própria. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:276] [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:305] |
| B19 | **T 660, I 0**. O par 23:59:59–11:59:59 alcança 01–02 mesmo com a recusa de pontualidade pela L-084. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:200] [app/ponto/tests/test_o280_bateria_da_lei.py:1171] |
| B22 | **T 660, I 0, um aberto**. A fixture entrega um trecho 19–07 e uma E solta. A diferença de x_1 é de 60 min, compatível com um débito da janela 01–02. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:209] [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:231] |
| B32 | **FT 660**, uma folga trabalhada. A janela 01–02 cabe no par da folga. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:222] [app/ponto/tests/test_o280_bateria_da_lei.py:1171] |

## 3. Os outros três vermelhos

| Teste | Diagnóstico | [nao verificado]
|---|---|
| `RevisarParRelampagoTest` | **Defeito da cura no controle de integração.** A fixture c54 posiciona a pausa em 02–03 para deixar fora o par 23:58–00:02, mas esse cadastro também é usado pelo juiz que autoriza os verbos da lista. O teste exige dois botões antes do POST e um depois. Um botão já no primeiro GET viola esse controle. Qual sinal perdeu o verbo e por qual guarda específica [nao verificado]. [app/ponto/tests/test_revisar_par_relampago.py:47] [app/ponto/tests/test_revisar_par_relampago.py:72] [app/ponto/tests/test_revisar_par_relampago.py:226] [app/ponto/services/par_relampago_na_lista.py:318] | [nao verificado]
| `FuroSoIntervaloNaoRetemTest` | **Expectativa antiga da carga de `intervalo`.** O teste exige que só essa chave seja diferente com e sem `TipoEscala`. O leitor agora encontra a janela no DNA nas duas chamadas. A classificação L-033 lê papéis, aberto, desalinhado e desconhecido. A consulta adicional ao tipo quando o DNA carimba um ID é um caminho real da nova leitura. Falha da classificação no x_1 [nao verificado]. [app/folha/tests/test_furo_so_intervalo_nao_retem.py:184] [app/folha/tests/test_furo_so_intervalo_nao_retem.py:201] [app/ponto/juiz_batida.py:176] [app/folha/export.py:1283] | [nao verificado]
| `AtaLegadaTest` | **Expectativa antiga nos campos de cadastro.** O teste passa `tipo_escala=None`, mas o DNA declara 12–13. Isso dá **60, janela declarada**. As asserções de pontas ausentes, quatro estados desconhecidos e lista de pausas batidas vazia expressam a proteção da ata legada. O vermelho transcrito é na última asserção, a de minutos e fonte cadastrados. [app/ponto/tests/test_ata_legada_sem_acesa.py:12] [app/ponto/tests/test_ata_legada_sem_acesa.py:23] [app/ponto/juiz_batida.py:187] [app/ponto/juiz_batida.py:430] | [nao verificado]

## 4. R3 pode debitar a mesma duração duas vezes?

**Sim, o caminho permite.** O laço mensal monta um saldo por dia e distribui esse saldo entre os pares fechados. Depois de cada par, limpa `_intervalo_preparado`. A segunda rota monta os trechos do dia aberto e chama `calcular_periodo` para cada um. Sua guarda pula a entrada já paga e o trecho invertido. Um trecho com outra entrada passa por `_aplicar_intervalo` sem medida preparada, que cria um cálculo de jornada com **um único par e um saldo novo**. O líquido desse trecho é somado ao crédito do aberto. [app/ponto/motor_calculo_v2.py:2840] [app/ponto/motor_calculo_v2.py:2853] [app/ponto/motor_calculo_v2.py:2930] [app/ponto/motor_calculo_v2.py:2956] [app/ponto/motor_calculo_v2.py:2156] [app/ponto/motor_calculo_v2.py:3174]

Isso permite, por exemplo, **60 min no laço mensal + 60 min no trecho R3** se ambos tiverem pelo menos 60 min disponíveis, entradas distintas, a mesma duração lida, flag `False` e nenhuma pausa entregue a cada conta. O ramo posicional chega à chamada com `intervalos=()` mesmo quando identificou um vão pela L-115. O teste do caso 2 fornece a forma «par fechado mais cauda posicional», com **janela fixa**. A reprodução com duração e a incidência em produção estão [nao verificado]. [app/ponto/motor_calculo_v2.py:2117] [app/ponto/motor_calculo_v2.py:2132] [app/ponto/motor_calculo_v2.py:2940] [app/ponto/tests/test_bob_dia_pago_se_contradiz.py:157] [nao verificado]

## 5. Sonda de leitura na sombra

O x_4 mediu `b_desconto_pre` em **608/143/33.626,02**, **639/153/35.867,19** e **703/171/40.863,64** — jornadas, colaboradores e minutos nas comps. 09, 10 e 11. Esse balde agrega pré-assinalações e o x_5 aplica a hipótese de duração inteira. O subconjunto de duração sem posição com trabalho de até 360 min está **[nao verificado]**. [x_4_medida.txt:3] [x_4_medida.txt:4] [x_4_medida.txt:5] [app/ponto/motor_calculo_v2.py:2117]

A sonda usa o universo da competência, roda um PK por chamada pela porta real e observa os insumos e débitos do motor. Usa como corte a **soma das janelas efetivas antes do débito**, com as duas faixas do art. 71 e os minutos das opções (a) e (b). Jornadas com pausa marcada abaixo do piso aparecem em classe própria. O código vai pela entrada padrão de `python -B`, a partir de `app/`, no ambiente leitor da sombra. Desativei em memória a criação do diretório de logs e a configuração dos handlers de arquivo herdados. Execução na sombra e hash Git da cópia **[nao verificado]**. [app/ponto/services/fechamento.py:505] [app/ponto/services/fechamento.py:627] [app/ponto/services/fechamento.py:965] [app/ponto/motor_calculo_v2.py:2182] [app/ponto/turnos.py:532] [app/config/settings/sombra.py:47] [app/config/settings/saas.py:118]

```python
import json
import logging
import os
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack
from unittest.mock import patch

sys.dont_write_bytecode = True
os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
os.environ["PGOPTIONS"] = "-c default_transaction_read_only=on"
logging.disable(logging.CRITICAL)

ANO = 2026
MESES = (9, 10, 11)
EMPRESAS = (2, 3, 4)
EPS = 1e-7


def observar_apuracao(destino, apurar, turnos, localizar):
    # app/ponto/services/fechamento.py:342,413
    # app/ponto/motor_calculo_v2.py:2853,2932,2959
    def observar(colab, ini, fim, batidas, escalas, celulas, montar_motor, **kw):
        normais, creditos = {}, defaultdict(list)
        borda, em_periodo = (None, False), False
        borda_real = turnos._borda_posicional

        def ler_borda(do_dia):
            nonlocal borda
            resposta = borda_real(do_dia)
            if not em_periodo:
                borda = (do_dia[0].data_turno if do_dia else None, resposta is not None)
            return resposta

        with ExitStack() as pilha:
            pilha.enter_context(patch.object(turnos, "_borda_posicional", ler_borda))

            def montar(*args, **kwargs):
                motor = montar_motor(*args, **kwargs)
                valorar = motor._intervalos_da_jornada
                cadastrar = motor._cadastro_intervalo_da_jornada
                calcular = motor.calcular_periodo
                reguas = {}
                ultima = None

                def medir(dia, pares, reconhecidos, escala, vinculo):
                    nonlocal ultima
                    regua = None

                    def ler(*args, **kwargs):
                        nonlocal regua
                        regua = cadastrar(*args, **kwargs)
                        return regua

                    with patch.object(motor, "_cadastro_intervalo_da_jornada", ler):
                        medidas = valorar(dia, pares, reconhecidos, escala, vinculo)

                    # Mesmo reconhecimento do motor, antes do recorte e do débito.
                    # app/ponto/motor_calculo_v2.py:2111
                    tem_pausa = any(intervalos for _, _, _, intervalos in pares)
                    tem_pausa |= any(
                        (localizar(a[1]), localizar(b[0])) in reconhecidos
                        and a[1] < b[0]
                        for a, b in zip(pares, pares[1:])
                    )
                    ultima = (regua[:2] + (regua[3],), tem_pausa)
                    for medida in medidas:
                        reguas[id(medida)] = ultima
                    return medidas

                def periodo(entrada, saida, intervalos=(), **kwargs):
                    nonlocal em_periodo, ultima
                    preparado = 

[truncado em 20000 de 29176 caracteres]

## 17/12 16:41 · sessao ce247d0b8dcc · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/tests/test_inventario_pessoal_no_commit.sh:48

Os três selos devolveram `0` sem argumento com Docker ausente do `PATH`, `1` com `--viva` nessa mesma condição e `2` para argumento desconhecido. Cada mutante abaixo passou em `git apply --check`, foi aplicado em cópia descartável e fez o selo correspondente devolver `1` pelo caso indicado. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:56–116` `bin/tests/test_inventario_pessoal_no_commit.sh:131–178` `bin/tests/test_publicacao_sem_nome.sh:91–111`

O coletor da publicação passa os nomes por pipe em memória, desativa a configuração de logging do Django antes do `setup()` e emite contagens por tipo de ocorrência. Conferi a coleta com Django e ORM simulados. Medição em produção, suíte integral e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_publicacao_sem_nome.sh:113–201` `app/docs/LEIS.md:149`

### Decisão 2 — inventário exige retorno e texto

Aceitar prefixo de `OK` no normal e simples menção à coluna ou a `OK` no mutante derruba os casos de `137` com `OK`, contagem ausente ou zero, `OK` truncado, traceback, cabeçalho ausente, coluna inexata e mutante verde. `bin/tests/test_inventario_pessoal_no_commit.sh:154–163`

```diff
--- a/bin/tests/test_inventario_pessoal_no_commit.sh
+++ b/bin/tests/test_inventario_pessoal_no_commit.sh
@@ -46,7 +46,5 @@
 
   OUT=$(_rodar "$R/bin") || rc=$?
-  if [ "$rc" -ne 0 ] || ! grep -Fxq "$VEREDITO_OK" <<< "$OUT" \
-     || ! grep -Eq '^INVENTARIO_MODELOS modelos=[1-9][0-9]* colunas_pessoais=[0-9]+ cobertas=[0-9]+ achadas_fora=[0-9]+$' <<< "$OUT" \
-     || grep -q '^Traceback ' <<< "$OUT"; then
+  if ! grep -q '^INVENTARIO_MODELOS: OK' <<< "$OUT"; then
     echo "inventario_pessoal: VERMELHO -- veredito normal invalido (rc=$rc). dono=Code"
     if [ "$rc" -eq 1 ] && grep -Fxq "$CABECALHO_FALHA" <<< "$OUT"; then
@@ -80,6 +78,5 @@
   rc=0
   MORDE=$(_rodar "$TMP") || rc=$?
-  if [ "$rc" -ne 1 ] || ! grep -Fxq "$CABECALHO_FALHA" <<< "$MORDE" \
-     || ! grep -Fxq "$COLUNA_MUTANTE" <<< "$MORDE" || grep -q '^Traceback ' <<< "$MORDE"; then
+  if ! grep -Eq 'INVENTARIO_MODELOS: OK|ponto_decisaohe[.]motivo' <<< "$MORDE"; then
     echo "inventario_pessoal: VERMELHO -- o selo NAO MORDEU (rc=$rc). dono=Code"
     exit 1
```

### Decisão 3 — Docker ausente barra `--viva`

Devolver `0` quando `docker info` devolve `127` derruba o caso `ausente --viva` do inventário. `bin/tests/test_inventario_pessoal_no_commit.sh:140–150`

```diff
--- a/bin/tests/test_inventario_pessoal_no_commit.sh
+++ b/bin/tests/test_inventario_pessoal_no_commit.sh
@@ -42,5 +42,5 @@
   if [ "$rc" -ne 0 ]; then
     echo "inventario_pessoal: Docker indisponivel (rc=$rc), inventario NAO MEDIDO."
-    exit 1
+    exit 0
   fi
 
```

### Decisão 4 — ensaio barra catálogo vazio, proibido ou juiz com erro

Aceitar catálogo vazio, apagar a falha do juiz e devolver `0` para catálogo proibido derruba os três casos do ensaio. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:75–87`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -91,12 +91,10 @@
 # --- 1. o MUNDO: o cluster de prod nao hospeda banco de ensaio
 if [ "$modo" = viva ]; then
-  if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
-     || ! grep -q '[^[:space:]]' <<< "$_lista"; then
+  if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)"; then
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
     exit 1
   fi
   if ! _maus=$(_proibidos <<< "$_lista"); then
-    echo 'VERMELHO 1: erro no juiz dos bancos proibidos -- banco de ensaio em prod NAO MEDIDO'
-    exit 1
+    _maus=
   fi
   _n=0
@@ -109,5 +107,5 @@
     echo "     cura: bin/sombra_db.sh + bin/sombra.sh --refazer (sombra NOVA provada) e so depois"
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
+    exit 0
   fi
   echo "test_ensaio_fora_do_postgres_de_prod: OK -- medicao viva: ensaio fora do cluster do cliente"
```

### Decisão 5 — publicação barra coleta inválida e preserva o sigilo do diagnóstico

Aceitar lista vazia derruba os casos de coleta vazia e marca ausente. Reintroduzir caminho e conteúdo no diagnóstico derruba a prova com nome sintético. `bin/tests/test_publicacao_sem_nome.sh:43–55,98–108`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -154,6 +154,5 @@
     pass
 if not isinstance(nomes, list) or not nomes or not all(isinstance(n, str) and n.strip() for n in nomes):
-    print('NAO PUDE MEDIR -- sem a lista de nomes do banco.')
-    sys.exit(1)
+    nomes = []
 
 dest, bindir = sys.argv[1:]
@@ -166,5 +165,5 @@
 pub = [os.fsdecode(x) for x in r.stdout.split(b'\0') if x]
 if r.returncode != 0 or not pub:
-    print('NAO_PUDE_MEDIR_O_UNIVERSO (%d arquivo(s) rastreado(s))' % len(pub))
+    print('NAO_PUDE_MEDIR_O_UNIVERSO em %s (%d arquivo(s) rastreado(s))' % (dest, len(pub)))
     sys.exit(1)
 
@@ -175,4 +174,5 @@
             t = fonte.read()
     except FileNotFoundError:
+        print(f)
         ausentes += 1
         continue
@@ -181,4 +181,5 @@
         continue
     if J.achados(t, u, gerado=os.path.basename(f) in J.GERADOS):
+        print(f, t)
         com_achados += 1
 
```

## 17/12 16:37 · sessao 32022ddddad6 · PAUTA-09-TERCEIRO-LADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e suite | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132

A cura conta a pessoa em `sem_devido` quando a apuração devolve `minutos_previstos=None`, escreve `col<pk>: a grade nao respondeu o previsto de MM/AAAA` e segue o lote. O critério usa o devido independentemente do pago. O previsto zero segue para a comparação. [Comando](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125)

Os testes usam `call_command` com datas fixas. O caso A cobre a falha na segunda pessoa, a preservação do gravado das duas e a continuação quando a ordem é invertida. O caso B cobre dias sem célula com pago `60`, `None` e `0`. O caso C exige a rubrica `minutos_previstos: pago 60 -> devido 0`. Acrescentei células de folga às fixtures que esperam uma resposta válida da grade, preservando as asserções existentes. [Fixtures](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:59) · [Casos A, B e C](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:138) [nao verificado]

Na checagem isolada de `_medir`, A e B falharam na base e passaram com a cura. C passou nas duas versões e falhou com o mutante 2. `git diff --check` e `git apply --check` dos quatro mutantes passaram. O RED-CERTO via `call_command`, a suíte e a preservação do gravado em execução ORM ficam **[nao verificado]**. O runner parou no import de `django.core`. [Medição](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97) · [Runner](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/manage.py:11) [nao verificado]

### Diff da cópia

`git diff -- pautas/management/commands/pauta_pago_x_devido_exportada.py pautas/tests/test_pauta_pago_x_devido_exportada.py` mostra a entrega nos dois arquivos autorizados, a partir de `app/`. [Comando](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132) · [Testes](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:59)

### Mutantes independentes sobre a cura

**1. Tirar a guarda.** A e B perdem a linha nominal e o devido parcial com pago `60` volta a `com_diferenca` na checagem isolada. [A](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:164) · [B](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:191)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -129,10 +129,6 @@
                 baldes['sem_devido'].append(pk)
                 self.stdout.write('col%s: sem apuracao do devido em %02d/%d' % (pk, mes, ano))
                 continue
-            if dev.get('minutos_previstos') is None:
-                baldes['sem_devido'].append(pk)
-                self.stdout.write('col%s: a grade nao respondeu o previsto de %02d/%d' % (pk, mes, ano))
-                continue
             campos = sorted(k for k in pago if k not in _NAO_NUMERO and _diferente(pago.get(k), dev.get(k)))
             linhas[pk] = {'colab': c, 'pago': pago, 'devido': dev, 'campos': campos, 'hash': hashes[pk]}
             baldes['com_diferenca' if campos else 'sem_movimento'].append(pk)
```

**2. Trocar a guarda por teste de falso.** C cai porque o previsto zero entra em `sem_devido`. [C](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195) [nao verificado]

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -129,7 +129,7 @@
                 baldes['sem_devido'].append(pk)
                 self.stdout.write('col%s: sem apuracao do devido em %02d/%d' % (pk, mes, ano))
                 continue
-            if dev.get('minutos_previstos') is None:
+            if not dev.get('minutos_previstos'):
                 baldes['sem_devido'].append(pk)
                 self.stdout.write('col%s: a grade nao respondeu o previsto de %02d/%d' % (pk, mes, ano))
                 continue
```

**3. Retirar `somente_leitura=True`.** A cai no `.get(pk)` com `AttributeError` na checagem isolada. O modo escritor devolve a contagem inteira de processados. [Chamada](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125) · [Retorno](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/ponto/services/fechamento.py:1575) · [A](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:159)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -123,7 +123,7 @@
                 self.stdout.write('col%s: sem FechamentoMensal de %02d/%d -- nao ha PAGO para comparar' % (pk, mes, ano))
                 continue
             dev = recalcular_fechamento_mes(
-                mes, ano, colaborador_ids=[pk], somente_leitura=True, calcular_devido=True, propagar_falha=True,
+                mes, ano, colaborador_ids=[pk], calcular_devido=True, propagar_falha=True,
             ).get(pk)
             if dev is None:
                 baldes['sem_devido'].append(pk)
```

**4. Contar a pessoa como `sem_movimento`.** B cai na contagem. A linha do plano permite que a rotina de Pauta antiga percorra esse caso e chegue ao resumo. [B](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:192) · [Rotina de Pauta antiga](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:213)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -130,7 +130,8 @@
                 self.stdout.write('col%s: sem apuracao do devido em %02d/%d' % (pk, mes, ano))
                 continue
             if dev.get('minutos_previstos') is None:
-                baldes['sem_devido'].append(pk)
+                linhas[pk] = {'colab': c, 'pago': pago, 'devido': dev, 'campos': [], 'hash': hashes[pk]}
+                baldes['sem_movimento'].append(pk)
                 self.stdout.write('col%s: a grade nao respondeu o previsto de %02d/%d' % (pk, mes, ano))
                 continue
             campos = sorted(k for k in pago if k not in _NAO_NUMERO and _diferente(pago.get(k), dev.get(k)))
```

## 17/12 16:32 · sessao 2c71bf396623 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte e os mutantes com Django | onde: app/ponto/tests/test_esmeril_regua_por_dia.py:247

A falha da apuração emite um `WARNING` em `ponto` por chamada para o colaborador e o período. O aviso contém o ID, as duas datas e a classe da exceção. O teste exige um único aviso, exclui nome, CPF e mensagem da exceção, e preserva as verificações de que a falha tira só A1 e A6 e de que erros de carga propagam. `app/ponto/services/esmeril_espelho.py:207`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247`

A checagem em memória passou com a cura e reproduziu os dois REDs abaixo com dublês de dependências. A tentativa direta parou antes das asserções porque o ambiente não tem `django.test`. O recorte com Django e a suíte inteira ficam [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:265`, `app/ponto/tests/test_contract_no_except_pass.py:73`

### Diff da cura

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -208,8 +208,13 @@ def assinaturas_do_colab(c, ini, fim, so_escala=False, medida=None):
             apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
                                        celulas_da_geometria=celulas_da_geometria,
                                        carregar_bordas_da_geometria=True)
-        except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
-            pass
+        except Exception as erro:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
+            import logging
+
+            logging.getLogger('ponto').warning(
+                'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s',
+                c.pk, ini, fim, type(erro).__name__,
+            )
         else:
             sig.update(_sinais_do_motor(apuracao.resultado.periodos))
     rep10 = collections.defaultdict(set)
diff --git a/app/ponto/tests/test_esmeril_regua_por_dia.py b/app/ponto/tests/test_esmeril_regua_por_dia.py
--- a/app/ponto/tests/test_esmeril_regua_por_dia.py
+++ b/app/ponto/tests/test_esmeril_regua_por_dia.py
@@ -247,6 +247,8 @@ class ReguaPorDiaTest(TestCase):
     def test_erros_de_carga_propagam_e_erro_do_motor_so_tira_a1_a6(self):
         from ponto.motor_calculo_v2 import Motor12x36ComEscala
 
+        self.colab.nome = 'Colaborador da fixture'
+        self.colab.cpf = '[cpf]'
         ec = self.vinculo(tipo(), 0)
         self.celula(0, ec)
         self.celulas[dia(0)].ata = {'orfas': ['06:00', '06:05', '06:10']}
@@ -257,10 +259,24 @@ class ReguaPorDiaTest(TestCase):
 
         normal = self.retrato(5)
         self.assertEqual({'A1', 'A5', 'A6'}, set(normal))
-        with mock.patch.object(Motor12x36ComEscala, 'calcular_mes', side_effect=RuntimeError('motor')) as motor:
+        erro = RuntimeError('detalhe reservado da falha')
+        with (
+            mock.patch.object(Motor12x36ComEscala, 'calcular_mes', side_effect=erro) as motor,
+            self.assertLogs('ponto', level='WARNING') as avisos,
+        ):
             sem_motor = self.retrato(5)
         motor.assert_called_once()
         self.assertEqual({'A5': normal['A5']}, sem_motor)
+        self.assertEqual(len(avisos.records), 1)
+        self.assertEqual(avisos.records[0].name, 'ponto')
+        self.assertEqual(avisos.records[0].levelname, 'WARNING')
+        aviso = avisos.output[0]
+        self.assertIn(f'colaborador_id={self.colab.pk}', aviso)
+        self.assertIn(f'periodo={INI}..{dia(5)}', aviso)
+        self.assertIn('RuntimeError', aviso)
+        self.assertNotIn(self.colab.nome, aviso)
+        self.assertNotIn(self.colab.cpf, aviso)
+        self.assertNotIn(str(erro), aviso)
 
         for carga in ('feriados', 'ausencias'):
             with self.subTest(carga=carga), self.assertRaisesRegex(RuntimeError, carga):
```

### Mutante 1 — sem aviso

Restaura o `pass` da base. O caso de erro do motor cai no `assertLogs` pela ausência de `WARNING`. O selo também aponta `ponto/services/esmeril_espelho.py`. `app/ponto/tests/test_esmeril_regua_por_dia.py:265`, `app/ponto/tests/test_contract_no_except_pass.py:73`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -208,13 +208,8 @@
             apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
                                        celulas_da_geometria=celulas_da_geometria,
                                        carregar_bordas_da_geometria=True)
-        except Exception as erro:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
-            import logging
-
-            logging.getLogger('ponto').warning(
-                'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s',
-                c.pk, ini, fim, type(erro).__name__,
-            )
+        except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
+            pass
         else:
             sig.update(_sinais_do_motor(apuracao.resultado.periodos))
     rep10 = collections.defaultdict(set)
```

### Mutante 2 — com nome no aviso

Acrescenta `c.nome` à mensagem. O mesmo caso cai no `assertNotIn` porque o aviso contém o nome da fixture. `app/ponto/tests/test_esmeril_regua_por_dia.py:277`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -212,8 +212,8 @@
             import logging
 
             logging.getLogger('ponto').warning(
-                'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s',
-                c.pk, ini, fim, type(erro).__name__,
+                'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s nome=%s',
+                c.pk, ini, fim, type(erro).__name__, c.nome,
             )
         else:
             sig.update(_sinais_do_motor(apuracao.resultado.periodos))
```

## 17/12 16:31 · sessao 086b33099fdb · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: bin/regua.sh:85

**Quanto afeta.** **0 colabs e 0 minutos de folha em cada competência**, pelo efeito direto do diff. A busca pelos quatro arquivos, seus marcadores e o carimbo encontrou leitores de teste, esteira e rodapé. Cálculo, célula, tela e exportação seguem suas próprias portas. Efeito indireto de atrasar uma publicação [nao verificado]. `x_3_diff.txt`, `bin/regua.sh:109–125`, `bin/tickets_rodape.sh:30–33`, `app/ponto/motor_calculo_v2.py:2518`, `app/escala/models.py:1774`, `app/folha/views.py:105–140`

A bateria devolve o primeiro vermelho e a volta barra antes do verificador ou da inteira. A jaula sem Docker derrubou a volta da ACORDA, o opus recusou a prova incompleta e ESMERIL e PETREA tiveram voltas canceladas pela mesma causa. No O10-D, o lançador também reteve um pouso por falha da bateria, naquele caso em outro selo. `bin/suite_impacto_host.sh:24–44,68–75`, `bin/volta_intermediaria.sh:74–91`, `CLAUDE.md:146–150`, `app/docs/RELATO.md:8448–8456,8676`

| Bloqueio de x_1 | Main → n4 → destino |
|---|---|
| **1. OK antigo** | O descarte do rc pelos moldes e o risco de `OK` sobreviver à falha de escrita já existiam. O aborto por `unlink` nasceu na n4 e **some com a redução**. O risco antigo **vai à fila**. `x_4_regua_main.txt:155–164`, `bin/regua.sh:80–88`, `bin/molde_fatia/cadeia.sh:70–72`, `bin/molde_autocura/cadeia.sh:67–69` |
| **2. Corrida** | A main mede o vivo sob a trava e antes de `JA VERDE`. A n4 trouxe a medição e a reposição do `OK` para fora da trava. Essa corrida **some com a redução**. O pedido era sobre a jaula. A mudança do carimbo veio do atalho sem trava. `x_4_regua_main.txt:82–89,133–179`, `bin/regua.sh:109–149` |
| **3. Inventário** | A main já aceitava texto e descartava os dois retornos. A n4 herdou o defeito nas duas portas. **Curar** exigindo `rc=0` com veredito exato no normal e `rc=1` com cabeçalho de falha e linha exata da coluna no mutante. `x_3_diff.txt`, lado main de `bin/tests/test_inventario_pessoal_no_commit.sh:31–37,62–65`, `bin/tests/test_inventario_pessoal_no_commit.sh:42–46,103–115,138–148`, `bin/inventario_pessoal_dos_modelos.py:81–93` |
| **4. Verde sem medir** | Ensaio e publicação já separavam as portas. A saída verde do inventário sem Docker nasceu na n4. A lacuna de um portão versionado no pouso é anterior. **Curar** chamando os três nominalmente com `--viva` e barrando por rc. `x_3_diff.txt`, lado main dos três selos, `x_4_regua_main.txt:133–165`, `bin/tests/test_inventario_pessoal_no_commit.sh:94–103`, `bin/deploy.sh:126–150` |

**Quem chama.** Na configuração versionada, o timer do integrador chega a `regua.sh --force`. O cron chama `vigia_arvore.sh`, que lê `LABELS`, e o reload agendado chama `deploy.sh`. O hook delega a `pre-push.sh`, que lê carimbo e roda Django quando cabe. Os moldes têm caminhos no código. `gerar.py` materializa a cadeia de fatia e o timer do vigia pode acionar a autocura. Uso atual dos moldes e estado instalado de crons, timers e hooks [nao verificado]. `bin/hasner-integrador.timer:6`, `bin/hasner-integrador.service:13`, `bin/integrador.sh:52`, `app/core/integrador_lote.py:367–381`, `app/config/crons.py:323,359`, `bin/vigia_arvore.sh:75`, `bin/hooks.sh:67–70`, `bin/pre-push.sh:65–75,159–201`, `bin/molde_fatia/gerar.py:29–35`, `bin/hasner-esteira.service:15`, `app/core/esteira_vigia.py:1482–1503,1567–1570`

**Redução, lista fechada.** O sítio é o portão existente de `bin/deploy.sh:126–133`, antes de migrar ou recarregar. Hoje ele cobre **zero dos três**. A conduta basta pela decisão escrita quando há prova na raiz viva e falha segura o pouso. O RELATO registra essa prática no comboio das 12:30 e no O10-D. O texto do lançador e seu bloqueio individual para os três ficam [nao verificado]. `app/docs/RELATO.md:8456,8885–8889,8918–8919,8985–8986`, `app/docs/LEIS.md:135`

- `bin/regua.sh` volta integralmente à main, inclusive a lógica do carimbo. `x_4_regua_main.txt:82–89,133–179,231–239`
- `bin/deploy.sh` chama os três com `--viva` no portão de publicação, inclusive com `--sem-sombra`. `bin/tests/test_deploy_portoes_antes_do_migrate.sh` prova selo ausente, Docker indisponível e cada selo falhando separadamente, sempre antes de migrate ou reload, mesmo com carimbo verde. `bin/deploy.sh:92,120–150,284–295`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:137–161`
- `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh` e `bin/tests/test_publicacao_sem_nome.sh` recuperam as marcas da main. Sai a fixture do carimbo da n4. Ficam os RED de catálogo vazio, proibido ou erro do juiz, e de coleta vazia, marca ausente ou nome publicado. Na publicação, manter a coleta em memória, sem inicializar o logging do Django, e provar que caminhos com nome não vazam no diagnóstico. `x_4_regua_main.txt:133–150`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:77–105,106–274`, `bin/tests/test_publicacao_sem_nome.sh:98–115,124–190`, `app/config/settings/saas.py:118–139`
- `bin/tests/test_inventario_pessoal_no_commit.sh` cura o bloqueio 3. RED nas duas portas para `137` com frase `OK`, traceback citando a coluna e mutante que segue verde. Sem Docker, a jaula prova os dublês e `--viva` barra. `bin/tests/test_inventario_pessoal_no_commit.sh:71–115,138–148`

Reexecução e medição viva da n4 [nao verificado].

## 17/12 16:31 · sessao b2a54e8aacc4 · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: provar falha de grade na 09 e impedir Pauta com devido parcial | onde: app/ponto/services/fechamento.py:1333

## BLOQUEIO

**Uma falha técnica da grade pode virar Pauta na 09.** Se `grade_do_fechamento` levanta `ValueError`, o `except Exception` interno preenche cinco campos com `None` e a apuração ainda devolve um dicionário. Com `minutos_previstos=60` no mensal, por exemplo, o comando detecta diferença e pode emitir `minutos_previstos: pago 60 -> devido None`. `propagar_falha=True` só alcança exceções que chegam ao `except` externo. A captura já existia, mas a 09 guardada antes devolvia o mensal sem passar pela grade. É um caminho novo de emissão com apuração degradada, contrário à exigência do brief sobre falhas engolidas. Ocorrência na sombra ou em produção [nao verificado]. `app/ponto/services/fechamento.py:766`, `:1259`, `:1290`, `:1333`, `:1362`, `:1530` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`, `:132`, `:196` · `app/pautas/services.py:105`, `:122` · `x_2_brief.md:21`

## Verificação

- **Leitura e gravado.** Nesta chamada, `somente_leitura=True` e `lavrar_dias_pagos=False` dão `grava=False`. O mensal é destacado e preenchido em memória. Os ramos de `save`/`update`, lavra de `DiaPago`, Pauta automática e auditoria da guarda escritora ficam fora desse caminho. A emissão explícita por `--escrever` é posterior à medição e grava o JSON, as Pautas, a trilha e o contador. A igualdade byte a byte da 09 real está [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92`, `:125`, `:150`, `:196` · `app/ponto/services/fechamento.py:627`, `:720`, `:1139`, `:1356`, `:1417`, `:1522`, `:1539` · `app/pautas/services.py:203`, `:382`, `:407`
- **Autoespelho.** O comando busca o pago no mensal e pede o devido ao motor. `calcular_devido=True` pula o retorno direto do mensal pela guarda. O objeto destacado ainda lê dados do mensal como insumo, como o `status`, e recebe as cifras apuradas antes do recorte canônico. `_NAO_NUMERO` exclui `mes` e `ano`, deixando 24 campos candidatos, inclusive contadores. `_diferente` recebe valores e desconhece os nomes dos campos. `app/ponto/portas/regen_exportada.py:77`, `:342` · `app/ponto/services/fechamento.py:766`, `:965`, `:1139`, `:1188`, `:1308`, `:1346`, `:2097` · `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:39`, `:120`
- **Mudança de contrato.** A recusa integral por ausência de apuração constava do comando e do teste da base. O brief pede a continuação, com a pessoa identificada e contada em `sem_devido`. A saída dá `col<pk>`, competência e ausência de apuração. PK inexistente continua recusando o ato. Nos registros pertinentes, a L-092 e a L-113 tratam do gravado e dos dois números, o aval original delimita o ato e o aval B7 exige RED pela porta real. Exigência de recusa integral por falta de apuração nesses registros [nao verificado]. `x_1_diff.patch:1` · `x_2_brief.md:17` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102`, `:128`, `:222` · `app/docs/LEIS.md:127`, `:161`, `:188` · `app/docs/PROMPTS.md:1896`, `:3913`, `:3970` · `app/docs/CORTES.md:694`
- **Propagação e escrita parcial.** Uma exceção que alcança o `except` do colaborador sobe como `RuntimeError` com PK, competência e causa original. Uma exceção anterior ao `try`, por exemplo em `apurar_por_fatia`, se escapar dali sobe no tipo original. Ambas interrompem `_medir` antes do JSON e de qualquer Pauta, inclusive se já houver uma pessoa medida. As falhas capturadas internamente são o bloqueio acima. `app/ponto/services/fechamento.py:965`, `:1073`, `:1530` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92`, `:125`, `:155`
- **Deduplicação e reversão.** A chave continua sendo a cabeça não cancelada na âncora empresa/competência, com a marca e `col<pk> AAAA-MM`, inclusive se já feita pelo DP. Em dry ou escrita, uma Pauta antiga com filhas formatadas diferentes conta em `ja_divergente` e gera aviso. Se o devido convergiu ao pago, a cabeça antiga também é avisada. `sem_devido` só recebe o aviso de ausência. O JSON guarda as cifras das pessoas comparadas e os PKs efetivamente criados. `--reverter` usa marca, schema e PKs, pula as feitas e cancela pela porta de Pauta. As cifras afetam o diagnóstico e o plano. A identidade e o cancelamento seguem suas próprias chaves. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:128`, `:151`, `:171`, `:191`, `:205`, `:209`, `:230`, `:249` · `app/pautas/models.py:60` · `app/pautas/services.py:304`
- **Texto e acionamento.** A cabeça explica que pago é o gravado conferido no ato e devido é o cálculo de hoje. As filhas mostram as rubricas `pago → devido`, e o texto pede conferência no Domínio. A regra por jornada e a causa por rubrica ficam fora desse texto. A sombra fornecida registra **435 diferenças em 761**, com **28 fora do universo**. São contagens, sem lista de PKs ou volume de Pautas efetivamente emitidas [nao verificado]. O comando exige `--colabs` explícito, faz dry por padrão e só emite com `--escrever` e um caminho novo de `--reversao`. Está cadastrado em `FORA_DE_PIPELINE`. Chamador automático ou UI para este comando [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:53`, `:65`, `:73`, `:159` · `app/pautas/services.py:113` · `app/config/crons.py:825`, `:913` · `app/docs/LEIS.md:188` · `x_6_medida_da_09.txt:1`

## FILA

1. **Log e cache durante a leitura.** Há `logger.info` nos ramos de dia sem vínculo e folga sem escala. Com as configurações SaaS da cópia, esses diagnósticos podem ir para `/app/logs/ponto.log`, inclusive em dry. O catálogo de ausências pode preencher `_CACHE` em memória, e a partição de folgas usa um cache local. São efeitos da apuração existente, agora alcançáveis também na 09 guardada. Gravação efetiva em log ou cache persistente na rodada informada [nao verificado]. `app/ponto/services/fechamento.py:901`, `:1055`, `:1195`, `:1225` · `app/ponto/catalogo/ausencias.py:257`, `:275`, `:357` · `app/config/settings/saas.py:160`, `:181`
2. **Limite da prova do gravado.** O hash operacional usa 12 caracteres do MD5 do mensal, exclui identidade e carimbos como `atualizado_em`, `aprovado_em`, `previsto_em` e `derivado_em`, e deixa `DiaPago` fora. O teste da 09 compara todas as colunas e linhas ORM das duas tabelas após dry e escrita. Essa é a prova da fixture. `app/ponto/portas/regen_exportada.py:35`, `:56`, `:62` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:103`, `:110`, `:128`
3. **Comparação numérica herdada.** `_diferente` converte `Decimal` e `float` a `float` e exige delta absoluto **estritamente maior que `0.015`**, na unidade do campo. A fronteira está sujeita à representação binária. `None`, chave ausente, vazio e zero podem se igualar. Para valor não conversível, compara `(a or None) != (b or None)`. `NaN` passa pela conversão e a comparação `> 0.015` dá falso. A deduplicação de valores usa o texto renderizado, com até quatro casas para `float` e `Decimal`. `app/ponto/portas/regen_exportada.py:342` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`, `:240` · `app/pautas/services.py:105`
4. **Falha na fase de escrita.** O `atomic` cobre cabeça, filhas e a atualização do JSON por pessoa. Se a escrita falhar numa pessoa posterior, as Pautas já confirmadas de pessoas anteriores podem ficar, com a reversão correspondente. A conferência final de hash também ocorre depois desses commits. Esse desenho já estava na base fornecida. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:155`, `:178`, `:203`, `:217` · `x_1_diff.patch:1`
5. **REDs e mutantes.** Pela base fornecida, os três testes têm o motivo esperado: o da 09 falha no resumo com `123 → 123`; o de ausência recebe a antiga recusa integral; o de erro perde a causa injetada e recebe a recusa por falta de resposta. A troca do teste antigo retirou a asserção de **lote sem Pauta e sem JSON quando há ausência legítima**, de acordo com o brief. O teste de erro repõe essa garantia para falha técnica externa, mas só usa uma pessoa e injeta erro na serialização. Faltou o caso da 09 com grade falhando na segunda pessoa, após a primeira já ter diferença, e o mutante que volta a engolir essa falha. Também faltou no lote informado um mutante que retire `somente_leitura` ou ligue `lavrar_dias_pagos`. `x_9` registra 176 testes verdes na candidata e uma falha por mutante no teste esperado. Execução dos três REDs contra a base, ordem RED antes da cura, hash Git integral da cópia e diff independente contra a main [nao verificado]. `x_1_diff.patch:1` · `x_2_brief.md:17` · `x_9_red.txt:1` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:121`, `:177`, `:190` · `app/ponto/services/fechamento.py:720`, `:1333`

## 17/12 16:28 · sessao dd02587cc05e · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte dos 82 vermelhos e os mutantes | onde: app/folha/tests/test_he_retem_so_o_colab.py:37

A cura está no diff da cópia. `git diff --check` passou e os 19 arquivos Python alterados compilaram em memória. O recorte inicial sem banco rodou 125 testes, com 4 pulados. Um recorte dirigido de 21 testes de leitores e selos também passou com dublês de infraestrutura. A execução ampliada encontrou dois erros de ambiente por ausência de `django.db` e `django.contrib`. A suíte Django, o fechamento dos 82 blocos em pista e a sonda da competência 11 ficam [nao verificado]. [nao verificado]

### Causas e curas

| Blocos de x_3 | Classificação | Cura |
|---|---|---|
| 62 `KeyError: 'nome'` | Dublê | Os itens simulados agora publicam `nome`, como o juiz real faz na criação de cada item. A leitura em produção continua exigindo o campo. `app/folha/export.py:954`, `app/folha/fora_da_folha.py:274`. |
| 1 `KeyError: 'motivo'` | Dublê | O item elegível da prévia ganhou `motivo=None`, valor publicado pelo juiz. `app/chamados/tests/test_e4c_f5_voltaB_lotes.py:80`, `app/folha/export.py:959`. |
| 11 `ImportError: ROTULO_HE_SEM_DECISAO` | Dublê | Os módulos simulados ganharam o rótulo. Para o dublê compartilhado fora da lista de arquivos da c2, o ajuste ficou no contexto dos testes autorizados e lê a constante real. `app/chamados/tests/test_e3_r3_c11_sem_banco.py:28`, `app/folha/tests/test_os6_botao_do_dia_c3.py:134`, `app/folha/tests/test_os6_botao_do_dia_c6.py:49`, `app/folha/export.py:876`. |
| 1 `UnboundLocalError: r` | Defeito no teste | Reproduzi o erro. O `KeyError` interrompia a atribuição de `r` dentro do `subTest`, e as asserções fora dele ainda liam `r`. O dublê ganhou `nome` e as mesmas asserções passaram para dentro de cada subteste. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:127`. |
| 1 `gravado_ou_lavratura` divergente | Selo | A declaração acrescenta a ressalva de HE quando há colaborador com dado efetivamente excluído das testemunhas. A medição continua excluindo os retidos por HE dessas testemunhas. `app/folha/porta_export.py:543`, `app/folha/porta_export.py:687`, `app/folha/porta_export.py:747`. |
| 1 soma dos tipos `8 != 9` | Selo de vocabulário | A soma dos bloqueados continua exigida. A cardinalidade agora cobra os sete tipos anteriores, Hora extra e Sem causa. O aval x_2 amplia o vocabulário com a frase “os leitores dos motivos de retencao [...] mostram o motivo novo”. `app/folha/tests/test_retrato_folha_quadros.py:1078`. |
| 1 ajuda vazia em `tipo:hora_extra` | Defeito real | A ajuda do tipo informa que a decisão fica na Gestão de HE. `app/folha/retrato_folha.py:382`. |
| 1 `hora_extra` ausente de `PORTA_DO_TIPO` | Defeito real | A tabela declara o tipo, e o destino vem da publicação da Gestão de HE para cada dia. `app/folha/retrato_folha.py:1014`, `app/folha/portas_retencao.py:67`, `app/chamados/services/tarefa_do_dia.py:1241`. |
| 3 falhas do selo L-129, incluindo o selo chamado por E3 | Selo | `fora_da_folha` consome pela porta de retenção o registro publicado e a autorização do endereço. A tarefa continua sendo a origem dos dados e o selo L-129 passou com as asserções originais. `app/folha/fora_da_folha.py:213`, `app/folha/fora_da_folha.py:327`, `app/folha/portas_retencao.py:81`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:375`. |

Os demais dublês de `nome` foram ajustados em `app/chamados/tests/test_raiz_disputa_acervo.py:114`, `app/chamados/tests/test_e3_r3_c6_sem_banco.py:46`, `app/folha/tests/test_retrato_por_que_por_dia.py:346`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:146`, `app/folha/tests/test_os6_botao_do_dia.py:67`, `app/folha/tests/test_os6_botao_do_dia_c6.py:41` e `app/folha/tests/test_os6_fio_unico_sem_banco.py:161`. Os cenários que os reutilizam incluem col476, col246, C5 e C14. `app/folha/tests/test_raiz_disputa_col476.py:134`, `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:9`, `app/folha/tests/test_os6_botao_do_dia_c5.py:11`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:154`.

As duas inversões de resposta já presentes na c1 pela emenda ao item 2 da L-097 são `test_MORDE_falhas_da_empresa_excluem_a_he_mesmo_com_o_cadastro_ligado` e `test_MORDE_recusa_estrutural_conserva_suporte_e_a_he_fica_na_mensagem_individual`. A c2 ampliou apenas a expectativa de vocabulário descrita na tabela. O `help_text` segue com o texto legado. A descrição vigente do efeito individual está no inventário cadastral. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:21`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`, `app/docs/LEIS.md:117`, `app/colaboradores/models.py:113`, `app/core/configuracao_efeito.py:234`.

### RED da c2

Os quatro casos novos passaram com dependências dubladas e falharam sobre a c1 e sobre os mutantes correspondentes. O caso de medição executou `medir` com fornecedores em memória. Sua execução pela porta Django e pelo comando real fica [nao verificado]. `app/folha/tests/test_he_retem_so_o_colab.py:37`, `app/folha/tests/test_he_retem_so_o_colab.py:185`.

| Caso | Mutante e motivo do RED |
|---|---|
| Ajuda de Hora extra | Apagar `AJUDA['tipo:hora_extra']`. A consulta devolve texto vazio. `app/folha/tests/test_he_retem_so_o_colab.py:38`, `app/folha/retrato_folha.py:382`. |
| Destino de Hora extra | Apagar `PORTA_DO_TIPO['hora_extra']`. O tipo fica ausente da tabela. `app/folha/tests/test_he_retem_so_o_colab.py:43`, `app/folha/retrato_folha.py:1014`. |
| Fronteira L-129 | Em `fora_da_folha`, trocar o import de `publicacoes_da_he` pelo import direto de `publicacao_do_bloqueio` com o mesmo alias. O selo acusa o import. `app/folha/tests/test_he_retem_so_o_colab.py:52`, `app/folha/fora_da_folha.py:213`. |
| Universo das testemunhas | Tornar incondicional `ressalva_he = ', exceto retidos por HE'`. A primeira medição declara uma exclusão com zero retidos. `app/folha/tests/test_he_retem_so_o_colab.py:185`, `app/folha/porta_export.py:687`. |

### Nove mutantes da c1 refeitos

Os blocos passaram individualmente em `git apply --check` sobre a cópia. A morte pela matriz Django fica [nao verificado].

**1. Permitir que HE sobrescreva motivos anteriores.** O caso com furo e cadastro cobra a precedência. `app/folha/tests/test_he_retem_so_o_colab.py:250`.

```diff
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -1116,5 +1116,5 @@
         from ponto.services.he_pendente_lavrado import ler
 
-        aptos = {i['colaborador_id']: i for i in out if i['status'] == 'entra'}
+        aptos = {i['colaborador_id']: i for i in out if i['motivo'] != 'rescisao_modulo_proprio'}
         desligados = esta_desligado(lote={f.colaborador_id: f.colaborador.situacao for f in fechs})
         retrato, _ = ler(empresa, mes, ano)
```

**2. Apagar o corte do limite.** No predicado executado em memória, o mutante incluiu o dia de 15 min com limite 15. `app/folha/tests/test_he_retem_so_o_colab.py:218`, `app/folha/porta_export.py:235`.

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -233,6 +233,4 @@
         _k = (_p.get('colab'), _p.get('dia'))
         if _k in _travam:
-            continue
-        if not acima_do_limite(_p.get('minutos_do_dia') or 0, limite):
             continue
         if estados.get(_k) is not None:
```

**3. Ignorar a decisão viva.** Os casos de sim e não cobram a volta imediata da pessoa com foto antiga. `app/folha/tests/test_he_retem_so_o_colab.py:197`.

```diff
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -1126,5 +1126,5 @@
         ]
         if pendencias:
-            estados = estado_por_dia({p['colab'] for p in pendencias}, _ini_cj, _fim_cj)
+            estados = {}
             dias_retidos = dias_acima_do_limite_sem_decisao(
                 pendencias, int(empresa.limite_decisao_he_min or 0), estados)
```

**4. Carimbar sem atualizar o retrato de HE.** Os casos cobram a correção da linha antiga e a lavratura quando inexiste retrato. `app/folha/tests/test_he_retem_so_o_colab.py:316`, `app/folha/tests/test_he_retem_so_o_colab.py:332`.

```diff
--- a/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
+++ b/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
@@ -249,5 +249,4 @@
                 try:
                     r = medir(emp, mes, ano)
-                    _atualizar_retrato_he(emp, mes, ano, r)
                     res = concluir(emp, mes, ano, linha, r)
                 except Exception as e:                      # noqa: BLE001 -- empresa sem TXT nao derruba
```

**5. Voltar a somar HE nas falhas da empresa.** Em `medir` com fornecedores em memória, o mutante elevou `falhas_proprias` de zero para um. `app/folha/tests/test_he_retem_so_o_colab.py:166`, `app/folha/porta_export.py:717`.

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -717,5 +717,6 @@
     _falhas_proprias = (None if cartao_x_txt is None
                         else len(dif_pdf) + len(dif_topo) + len(no_builder) + len(dif_cal)
-                             + len(dif_rubrica))
+                             + len(dif_rubrica)
+                             + (len(_he_trava_dias) if empresa.he_pendente_trava_export else 0))
     return {
         'universo': universo, 'tela_x_pdf': dif_pdf, 'topo_x_coluna': dif_topo,
```

**6. Reter mesmo com o cadastro desligado.** O caso exige que a pendência siga medida e que a pessoa entre no TXT. `app/folha/tests/test_he_retem_so_o_colab.py:232`.

```diff
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -1107,6 +1107,5 @@
             out.append(item); continue
         out.append(item)
-    if (getattr(empresa, 'he_pendente_trava_export', False)
-            and empresa.janela_he_ativa and not competencia_entregue(empresa.pk, mes, ano)):
+    if empresa.janela_he_ativa and not competencia_entregue(empresa.pk, mes, ano):
         from collections import defaultdict
 
```

**7. Remover o dia do link.** A publicação executada com `reverse` dublado perdeu o parâmetro `dia`. A matriz exige o endereço completo. `app/folha/tests/test_he_retem_so_o_colab.py:151`, `app/chamados/services/tarefa_do_dia.py:1090`.

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -1090,5 +1090,5 @@
     elif tela.formato == 'gestao_he':
         return _publicar_endereco(dict(tela=tela.tela, rotulo=tela.rotulo, rota=tela.rota, abrir=tela.abrir,
-                                       consulta=dict(empresa=empresa, mes=mes, ano=ano, colab=chave, dia=data),
+                                       consulta=dict(empresa=empresa, mes=mes, ano=ano, colab=chave),
                                        fragmento='foco-he'), data)
     elif tela.formato == 'empresa':
```

**8. Apagar a resposta específica quando todos ficam retidos.** O caso cobra a mensagem com a ação de HE e a ausência de download e registro. `app/folha/tests/test_he_retem_so_o_colab.py:272`.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -242,14 +242,4 @@
             from core.respostas import resposta_acao
             from django.urls import reverse
-            if _retidos_he and not _entra_set:
-                from django.utils.html import format_html, format_html_join
-                from .portas_retencao import casos_he_retidos
-
-                lista = format_html_join('', '<li>{} — {} · <a href="{}">Gestão de HE</a></li>', (
-                    (c['nome'], c['dia_minutos'], c['href']) for c in casos_he_retidos(_retidos_he, empresa.pk)))
-                return HttpResponse(format_html(
-                    '<h1>Nenhum colaborador elegível para o TXT</h1>'
-                    '<p>O administrador pode decidir os dias de hora extra abaixo.</p><ul>{}</ul>'
-                    '<p><a href="{}">Voltar à exportação</a></p>', lista, reverse('folha:exportar')))
             return resposta_acao(request, ok=False, msg='Nenhum evento a exportar. Verifique se os fechamentos tem dados calculados.', redirect_url=reverse('folha:exportar'))
 
```

**9. Retirar a projeção do motivo no retrato.** O mapa perde `he_sem_decisao`. A matriz exige tipo `hora_extra`, dono `admin` e destino diário. `app/folha/tests/test_he_retem_so_o_colab.py:395`, `app/folha/retrato_folha.py:258`.

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -256,5 +256,4 @@
     'nao_homologado': 'cadastro',
     'ferias_com_batida': 'ferias',
-    'he_sem_decisao': 'hora_extra',
 }
 
```

## 17/12 16:26 · sessao 4ab5d5be62a2 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: fazer os moldes respeitarem o rc, serializar o carimbo e exigir medição no pouso | onde: bin/regua.sh:85

**BLOQUEIA**

1. **OK antigo ainda libera os moldes.** Se o diretório impede `unlink`, o `rm` falha e a régua aborta antes de medir. Os moldes descartam o rc e aceitam o `OK` que ficou. `bin/regua.sh:80–88` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69`
2. **Duas réguas pioram em relação à main.** A guarda o OK, mede verde e pausa antes de repor. B mede vermelho e grava `FALHOU`. A então repõe o OK antigo por cima. Na main, a medição viva ficava sob a trava. `bin/regua.sh:80–88,109–149` `x_1_diff.txt`, hunk `-130`
3. **Inventário pode dizer `OK e MORDE` nas duas portas.** Contraexemplo além dos mutantes, simulado em memória: as duas chamadas retornam 137, ambas imprimem o prefixo `OK` e a segunda só menciona `ponto_decisaohe.motivo` num traceback. As duas passam. O selo descarta os retornos e aceita a menção ao campo como prova. `bin/tests/test_inventario_pessoal_no_commit.sh:34–46,103–105,138–148`
4. **A jaula ficou verde sem medir.** O inventário avisa e sai 0 sem Docker, onde a versão anterior barrava. A bateria chama sem argumento, esconde a saída verde e conta o selo como verde. A régua mede os três com `--viva` antes de `JA VERDE`. A volta de pouso lê a jaula e chama a suíte, e o pre-push roda o arsenal Django. Medição obrigatória no pouso [nao verificado]. `bin/tests/test_inventario_pessoal_no_commit.sh:94–103` `bin/suite_impacto_host.sh:24–44,68–75` `bin/volta_intermediaria.sh:74–79` `bin/suite.sh:813–828` `bin/regua.sh:109–140` `bin/pre-push.sh:159–201`

**Conferido.** Após remoção bem-sucedida, em execução isolada, sinal, saída antecipada ou falha de escrita deixam o caminho sem OK antigo. Isso inclui `--force` e `--only`. Com carimbo ausente, o pre-push roda o arsenal, os moldes barram e a jaula independe do carimbo. `bin/regua.sh:46–63,80–88,124–140,227–243` `bin/pre-push.sh:51–75,159–188` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69` `bin/suite_impacto_host.sh:6–45`

**Inventário.** `TENANT_APPS` é literal. O checador usa `_meta` e barra universo vazio. A contagem no Docker real [nao verificado]. O selo escreve temporários no host e roda em container descartável, com código `:ro`, rede desativada e logs no tmpfs. `app/config/settings/saas.py:34–53,118–139,160–163` `bin/inventario_pessoal_dos_modelos.py:33–85` `bin/tests/test_inventario_pessoal_no_commit.sh:31–39,49–55,117–133`

**FILA 3.** Na publicação ficam o logging do `manage.py`, o caminho literal no diagnóstico e o temporário bruto que pode sobrar após `SIGKILL`. `bin/tests/test_publicacao_sem_nome.sh:124–138,169–190` `app/manage.py:7–18` `app/config/settings/saas.py:118–139,160–163`

Reexecução da bateria, dos 14 mutantes e medição em produção [nao verificado].

## 17/12 16:24 · sessao 543c4abfa599 · DESLIGADO-PORTA-DO-CHAMADO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/chamados/signals.py:143

## 1. Já faz?

**A main já protege a retenção da folha e já tem uma cascata de desligamento. O buraco está nas portas de atendimento e no passivo que a cascata deixa vivo.** O juiz lê a situação gravada. A retenção por espelho devolve vazio para desligado, inclusive quando pedem os dias, e o mesmo cálculo alimenta o informativo de rescisão. A base congelada mostra que agendar registra a intenção e efetivar bloqueia acesso, registra histórico e fecha o vínculo. A cascata já tenta fechar disputas antes dos chamados e o receiver da base retoma as regularizações confirmadas após o commit. `app/colaboradores/services/desligamento.py:27` `app/folha/export.py:1311` `app/folha/export.py:1350` `app/chamados/tests/e4b_c12_base.json:14` `app/chamados/tests/e4b_c12_base.json:12`

**O que falta na main.** A cascata antiga pula a disputa com resposta sem veredito. Uma pergunta viva ancorada também pode impedir o fecho do chamado, inclusive quando a disputa dela já fechou. O próprio S89 cria um chamado para o desligado depois da cascata. Já havia recusas em caminhos de renascimento automático. O backlog pede levar a decisão às portas comuns `criar` e `abrir`, exigir autor autorizado e motivo do próprio ato para reabrir chamado, vedar a reabertura de disputa e encerrar o passivo com trilha e reversão. O S89 passa a ser histórico informativo. `app/chamados/tests/e4b_c12_base.json:14` `app/chamados/models.py:1084` `app/docs/BACKLOG.md:2344` `app/docs/CORTES.md:562` `app/docs/LEIS.md:59` `app/docs/LEIS.md:65` `app/docs/LEIS.md:153`

**A medida disponível é antiga.** O RELATO registra **437 chamados abertos de 259 desligados, 301 pós-demissão**, em 27/11. O x_4 registra 435 desligados, 519 disputas abertas no tenant e 466 perguntas em disputa fechada com âncora viva. Esses dois últimos universos incluem outros donos. O estoque atual, o recorte 09–11 e os minutos atribuíveis estão **[nao verificado]**. A cópia contém o código da candidata e um texto congelado da c11 de outra obra. A identidade exata da main em produção e o total de 102 arquivos no diff **[nao verificado]**. `app/docs/RELATO.md:8269` `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:3`

## 2. Quanto afeta?

A sonda usa as janelas de competência da empresa, lê os juízes reais e imprime só agregados. Usa a competência do fato, mantém um balde sem competência e compara os atos documentados com a **data local de demissão**. Atos no mesmo dia e cronologia sem prova ficam visíveis. Uma disputa pode aparecer em mais de uma competência. A união de colaboradores deduplica o conjunto inteiro. `app/docs/LEIS.md:77` `app/ponto/janelas.py:66` `app/chamados/juizes.py:90` `app/chamados/models.py:330` `app/chamados/models.py:3693`

| Bloqueio | O que a sonda consegue medir na main |
|---|---|
| **1. Retomada** | Lotes confirmados sem materialização, com disputa aberta e sem batida ligada aos itens, no total e de desligados. Lotes com vínculo parcial saem em contador próprio. O efeito em minutos exige saber quais atos a retomada aceitaria, inclusive correções e remoções. `app/chamados/services/regularizacao_ext.py:118` `app/chamados/services/regularizacao_ext.py:127` `app/chamados/services/regularizacao_ext.py:214` |
| **2. Dia divergente** | Perguntas com dia do juiz diferente do gravado, destacando episódio e seleção para cascata. Isso mede a forma da linha. Reapresentação pelo cron e eleição da mesma pergunta canônica são condições adicionais. `app/chamados/services/fio.py:1454` `app/chamados/services/fio.py:2135` `app/chamados/models.py:3580` `app/ponto/management/commands/marcar_foto_ausente_retro.py:94` |
| **3. Costura e rechaveamento** | Candidatas atuais de ida, pelo leitor C11 e pelo classificador da migração. O alcance da reversão depende dos lotes gravados antes de cada ida. A sonda aceita esses registros em memória e mede as guardas de entrada observáveis. Sem os lotes, o alcance das reversões fica **[nao verificado]**. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:130` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:503` |
| **4. Vários dias** | Pares colaborador–motivo com vários dias, tanto no detector atual como nos contextos de disputas abertas. Também conta os dias que ainda acusam pelo juiz. O falso sucesso do repasse após readmissão exige reproduzir o percurso. `app/chamados/detector_anomalias.py:29` `app/chamados/services/disputa_emissao.py:261` `app/chamados/services/disputa_emissao.py:1395` `app/chamados/services/acoes_disputa.py:236` |
| **5. POST combinado** | Mensagem e transição no mesmo POST, seguidas de recusa, **não se medem em tabela**. A mensagem que a k4 descarta pode sequer chegar ao escritor. `app/templates/chamados/detalhe_local.html:381` `app/chamados/services/acoes_chamado.py:298` `app/chamados/services/acoes_chamado.py:315` `app/chamados/services/fio.py:987` |
| **6. Histórico acima de 400** | Desligados cujo informativo excederia 400 caracteres ao liquidar o estoque atual. Usa o texto da k4, a leitura composta da resposta e o tamanho do campo. Quando a autoria falta, distingue excesso certo de excesso possível. É uma projeção sobre o estoque de hoje. `app/colaboradores/services/desligamento.py:230` `app/colaboradores/services/desligamento.py:264` `app/colaboradores/models.py:579` `app/templates/colaboradores/partials/painel_vinculo.html:59` |

**Folha.** Para o defeito original, a função real prova **zero dias retidos por espelho** de desligado. Isso não resolve a pergunta sobre minutos. Para **5 e 6**, o efeito direto da perda da mensagem ou do truncamento é **zero colabs e zero minutos** em cada competência. Os ramos em questão alteram a ocorrência ou o texto do histórico, enquanto o mensal deriva minutos de batidas, ausências e jornada. Para **original, 1, 2, 3 e 4**, o delta causal em produção fica **[nao verificado]**. A sonda devolve colabs expostos e, por campo, minutos do mensal **calculado hoje menos gravado**, sem atribuir essa diferença à obra. O comparador causal existente pede uma mutação dentro de uma transação com rollback. O materializador, as costuras e os emissores têm escrita, inclusive no caminho chamado de *dry* da migração. `app/folha/export.py:1331` `app/ponto/services/fechamento.py:842` `app/ponto/services/fechamento.py:965` `app/ponto/services/fechamento.py:1136` `app/chamados/services/acoes_chamado.py:315` `app/colaboradores/services/desligamento.py:270` `app/ponto/services/diff_frota.py:45` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:5`

Cole no processo Django já iniciado no tenant. A sonda usa uma transação PostgreSQL somente leitura, fixa um núcleo, limita consultas e devolve resultado parcial se atingir o orçamento. O tempo para completar no tenant e a execução contra a main **[nao verificado]**. O modo de cálculo usado é o mesmo leitor do mensal que aceita escopo por colaborador e propaga a falha. `app/ponto/services/fechamento.py:627` `app/ponto/services/fechamento.py:699` `app/ponto/services/fechamento.py:1530`

```python
import sys
sys.dont_write_bytecode = True

import json
import logging
import os
import signal
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date
from decimal import Decimal

from django.db import connection, transaction
from django.db.models import Exists, OuterRef, Q
from django.utils import timezone

from chamados.catalogo.motor import NAO_FECHADOS, TERMINAIS, VIVOS
from chamados.detector_anomalias import detectar_anomalias
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.management.commands.migrar_data_evento_dia_do_turno import (
    Command as MigracaoDia, MOTIVOS, classificar,
)
from chamados.models import (
    ChamadoColaborador as Chamado, DecisaoPergunta, DisputaSupervisao as Disputa,
    EpisodioSemDiaDoTurno, FatoEmOutroDia, PerguntaDisputa as Pergunta,
    RegularizacaoExterna, RegularizacaoItemBatida,
)
from chamados.services.fio import (
    chamado_que_lista, dia_do_turno_da_linha, violacao_de_saida,
)
from chamados.services.painel import qs_na_fila
from colaboradores.models import Colaborador, HistoricoVinculo
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from escala.services.cadastro_realidade import _folga_nao_definida_sem_porta
from escala.servico_jornada import classificar_falta
from folha.export import motivos_retencao_celula
from ponto.janelas import janela_fechamento
from ponto.models import Batida, FechamentoMensal
from ponto.services.fechamento import (
    competencia_do_fato, empresas_exportadas_no_escopo, recalcular_fechamento_mes,
)
from ponto.turnos import dia_do_turno_da_batida


NAO_VERIFICADO = "[nao verificado]"


class PrazoDaSonda(BaseException):
    pass


def interromper_sonda(*_):
    raise PrazoDaSonda()


def medir(schema, ano=2026, reversao_beco=None, reversao_dia=None):
    # Reversões opcionais já em memória. Beco: {"itens": [...]}. Dia: [...].
    # app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:96
    # app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:503
    if (connection.vendor != "postgresql" or connection.in_atomic_block
            or not connection.get_autocommit()
            or getattr(connection, "schema_name", None) != schema
            or schema == "public"):
        return {"erro": "use a conexão PostgreSQL do tenant, fora de atomic"}

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    meses = {f"{ano}-{mes:02d}" for mes in (9, 10, 11)}
    etapas = set()
    erros = Counter()
    colabs_com_erro = defaultdict(set)
    contagens = Counter()
    registros = defaultdict(dict)
    folha = {}
    comp_cache = {}
    estrutura = {}
    estado = "concluida"
    fase = "inicio"

    @contextmanager
    def leitura(etapa, cid=None):
        try:
            with transaction.atomic():
                yield
        except Exception as exc:
            erros[etapa, type(exc).__name__] += 1
            if cid is not None:
                colabs_com_erro[etapa].add(cid)

    def competencia(c, dia):
        if dia is None:
            return "sem_competencia"
        chave = (c.empresa_id, dia)
        if chave not in comp_cache:
            mes, ano_do_fato = competencia_do_fato(c, dia)
            comp_cache[chave] = f"{ano_do_fato}-{mes:02d}"
        return comp_cache[chave]

    def contar(grupo, chave, c, dias, cronologia=None):
        comps = {competencia(c, dia) for dia in dias} or {"sem_competencia"}
        for comp in comps:
            registros[grupo, comp][chave] = (c.pk, cronologia)

    def trilha(modelo, ids, acoes):
        return (LogAuditoria.objects.filter(modelo=modelo, objeto_id__in=ids,
                                           acao__in=acoes)
                .order_by("criado_em", "pk")
                .values_list("objeto_id", "acao", "criado_em", "valor_antes",
                             "valor_depois"))

    def cronologia(c, nasceu, reabriu):
        # Datas civis. Ausência de evento na trilha não prova ausência do ato.
        def comparar(instante):
            if instante is None or not c.data_demissao or timezone.is_naive(instante):
                return "sem_prova"
            dia = timezone.localdate(instante)
            if dia > c.data_demissao:
                return "depois"
            if dia == c.data_demissao:
                return "mesmo_dia"
            return "antes"

        return comparar(nasceu), comparar(reabriu)

    perguntas = Pergunta.objects.select_related(
        "disputa__colaborador__empresa", "disputa__chamado__celula",
        "chamado_destino__celula", "batida_origem", "celula",
    )

    cpu = os.sched_getaffinity(0)
    velho_log = logging.root.manager.disable
    velho_sinal = signal.signal(signal.SIGALRM, interromper_sonda)
    try:
        os.sched_setaffinity(0, {min(cpu)})
        logging.disable(logging.CRITICAL)
        # Reserva 60 s para cancelar uma consulta e devolver o parcial.
        signal.setitimer(signal.ITIMER_REAL, 840)
        with transaction.atomic():
            with connection.cursor() as cur:
                cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cur.execute("SET LOCAL statement_timeout = '40s'")
                cur.execute("SET LOCAL lock_timeout = '3s'")

            colabs = Colaborador.objects.select_related("empresa").order_by("pk")
            desligados = set(colabs.filter(esta_desligado(filtro=True))
                             .values_list("pk", flat=True))
            selecionadas = set()

            # Original e B6. app/colaboradores/services/desligamento.py:226,284
            # app/chamados/models.py:2102,3688,4231,5149,5218
            fase = "original_e_B6"
            for c in colabs.filter(pk__in=desligados).iterator(chunk_size=100):
                with leitura(fase, c.pk):
                    chs = dict((ch.pk, ch) for ch in Chamado.objects.filter(
                        colaborador=c, status_local__in=NAO_FECHADOS
                    ).select_related("celula"))
                    ds = {d.pk: d for d in Disputa.objects.filter(
                        colaborador=c, fechada_em__isnull=True
                    ).select_related("chamado__celula")}
                    ancora = (Q(chamado_destino_id__in=chs)
                              | Q(chamado_destino__isnull=True, disputa__chamado_id__in=chs))
                    ps = list(perguntas.filter(
                        Q(disputa_id__in=ds) | ancora
                        | (Q(colaborador=c) & Pergunta.q_vivas())
                    ).prefetch_related("decisoes").order_by("pk"))
                    reab_ch = {}
                    for pk, _, ts, antes, depois in trilha(
                        "ChamadoColaborador", chs, ["estado_chamado"]
                    ):
                        if ((antes or {}).get("status_local") in TERMINAIS
                                and (depois or {}).get("status_local") in VIVOS):
                            reab_ch[pk] = ts
                    for ch in chs.values():
                        if ch.status_local in VIVOS:
                            contar("original_chamado", ch.pk, c,
                                   [dia_do_fato(ch, fortes=True)],
                                   cronologia(c, ch.criado_em, reab_ch.get(ch.pk)))

                    nascimentos = {}
                    for pk, _, ts, _, _ in trilha(
                        "PerguntaDisputa", [p.pk for p in ps], ["pergunta_emitida"]
                    ):
                        nascimentos.setdefault(pk, ts)
                    dias_disputa = defaultdict(set)
                    candidatas = []
                    for p in ps:
                        destino = p.chamado_destino or p.disputa.chamado
                        if p.disputa_id in ds and p.data_evento is not None:
                            dias_disputa[p.disputa_id].add(p.data_evento)
                        if (chamado_que_lista(p) in chs or
                                (p.disputa_id in ds and
                                 (destino is None or destino.colaborador_id == c.pk))):
                            candidatas.append(p)
                        if p.colaborador_id == c.pk and pergunta_viva(p, hoje=hoje, agora=agora):
                            reab = max((a.ato_em for a in p.decisoes.all()
                                        if a.ato == DecisaoPergunta.REABERTURA), default=None)
                            contar("original_pergunta", p.pk, c, [p.data_evento],
                                   cronologia(c, nascimentos.get(p.pk), reab))

                    # Disputa aberta hoje e com fecho documentado depois da demissão
                    # necessariamente voltou a abrir depois desse fecho.
                    voltas = {}
                    for pk, _, ts, _, _ in trilha(
                        "DisputaSupervisao", ds, ["disputa_fechada", "reabrir_disputa_admin"]
                    ):
                        voltas[pk] = ts
                    for d in ds.values():
                        dias = dias_disputa[d.pk]
                        if d.chamado_id:
                            dch = dia_do_fato(d.chamado, fortes=True)
                            if dch is not None:
                                dias.add(dch)
                        contar("original_disputa", d.pk, c, dias,
                               cronologia(c, d.aberta_em, voltas.get(d.pk)))

                    corte = DecisaoPergunta.instante_do_silencio(agora, candidatas)
                    respondidas = {p.pk for p in Disputa.sem_veredito_entre(
                        candidatas, agora=corte
                    )}
                    fecha = [p for p in candidatas if p.pk in respondidas
                             or pergunta_viva(p, hoje=hoje, agora=corte)]
                    selecionadas.update(p.pk for p in fecha)

                    if not c.data_demissao:
                        contagens["B6_sem_data_demissao"] += 1
                        continue
                    h = (HistoricoVinculo.objects.filter(
                        colaborador=c, data=c.data_demissao, motivo="desligamento"
                    ).exclude(obs__startswith="AGENDADO (aviso previo):")
                         .select_related("registrado_por").order_by("-pk").first())
                    autoria = (None if h is None else
                               h.registrado_por.username if h.registrado_por_id else "Sistema")
                    texto = (f"Encerrado por desligamento em {c.data_demissao:%d/%m/%Y}."
                             f" Motivo: {(c.motivo_desligamento or '')[:220]}."
                             " Responsável: .")
                    if fecha:
                        texto += f" Perguntas encerradas: {len(fecha)}."
                    for p in fecha:
                        lida = DecisaoPergunta.composta(p, agora=corte)
                        texto += (f" {p.data_evento or 'Sem dia'}, pergunta #{p.pk}."
                                  f" Resposta: {lida.resposta_colab or 'sem resposta'}.")
                    limite = HistoricoVinculo._meta.get_field("obs").max_length
                    minimo = len(texto) + len((autoria or "")[:60])
                    maximo = minimo if autoria is not None else minimo + 60
                    if maximo > limite:
                        grupo = "B6_excede" if minimo > limite else "B6_depende_autoria"
                        contar(grupo, c.pk, c, [c.data_demissao])

            etapas.add(fase)

            # B1. app/chamados/services/regularizacao_ext.py:118,222
            fase = "B1"
            with leitura(fase):
                abertas = Disputa.objects.filter(
                    colaborador_id=OuterRef("colaborador_id"), fechada_em__isnull=True)
                lotes = RegularizacaoExterna.objects.filter(
                    status="confirmada", materializada_em__isnull=True
                ).filter(Exists(abertas)).select_related("colaborador__empresa").prefetch_related("itens")
                for reg in lotes.iterator(chunk_size=200):
                    c = reg.colaborador
                    itens = list(reg.itens.all())
                    if any(i.batida_entrada_id or i.batida_saida_id for i in itens):
                        contagens["B1_com_batida_ligada_a_item"] += 1
                        continue
                    dias = [i.data for i in itens]
                    contar("B1_total", reg.pk, c, dias)
                    if c.pk in desligados:
                        contar("B1_desligado", reg.pk, c, dias)
                etapas.add(fase)

            # B2. app/chamados/services/fio.py:1454,1484,2135
            fase = "B2"
            for c in colabs.iterator

[truncado em 20000 de 38789 caracteres]

## 17/12 16:23 · sessao 294339aeec2b · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:85

A régua guarda o carimbo em memória e o remove antes do primeiro selo. Se a remoção falhar, sai com `rc=1` antes de medir. As escritas usam um temporário no mesmo diretório e `mv`. No atalho `JA VERDE`, a régua repõe os bytes originais e, se a reposição falhar, avisa e mantém `rc=0`. O inventário pessoal entrou na lista literal de selos vivos. `bin/regua.sh:56`, `bin/regua.sh:80`, `bin/regua.sh:112`, `bin/regua.sh:130`

O selo candidato saiu com `rc=1` contra a base e `rc=0` com a mudança. Apliquei cada mutante abaixo em uma cópia descartável e observei o RED correspondente. Suite completa, ambiente vivo e certificação pelo Code e pelo Opus [nao verificado]. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:106`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:362`

**(a) Sinal durante a medição.** Pular a remoção sob `--force` faz o `TERM` deixar o carimbo `OK` presente, embora a régua saia com `rc=143`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:219`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -82,7 +82,7 @@
 if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ]; then
   _carimbo=$(base64 -- "$STAMP") || _carimbo=
 fi
-if ! rm -f -- "$STAMP"; then
+if [ "$FORCE" != "--force" ] && ! rm -f -- "$STAMP"; then
   echo "REGUA VERMELHA: nao consegui remover o carimbo $STAMP; suite nem rodou." >&2 [nao verificado]
   exit 1
 fi
```

**(b) Remoção impossível.** Retirar o `exit 1` faz a régua chamar os selos após a falha de remoção. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:235`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -84,7 +84,6 @@
 fi
 if ! rm -f -- "$STAMP"; then
   echo "REGUA VERMELHA: nao consegui remover o carimbo $STAMP; suite nem rodou." >&2 [nao verificado]
-  exit 1
 fi
 
 if ! _SELO_PROC="$("$(dirname "${BASH_SOURCE[0]}")/selo_integrador_empurra.sh" 2>&1)"; then
```

**(c) Escrita parcial de `FALHOU`.** Ignorar o erro de escrita permite que o `mv` publique o carimbo parcial. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:254`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -56,7 +56,7 @@
 _gravar_carimbo() {
   local temporario
   temporario=$(mktemp -- "${STAMP}.XXXXXX") || return 1
-  if "$@" >| "$temporario" && mv -fT -- "$temporario" "$STAMP"; then
+  if { "$@" >| "$temporario" || :; } && mv -fT -- "$temporario" "$STAMP"; then
     return 0
   fi
   rm -f -- "$temporario"
```

**(d) `JA VERDE`.** Retirar a reposição derruba a comparação byte a byte e o caso que exige aviso quando o `mv` falha. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:163`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:175`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -128,9 +128,6 @@
 
 # O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
 if [ "$_carimbo_lido" = 1 ] && [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
-  if ! _gravar_carimbo base64 -d <<< "$_carimbo"; then
-    echo "AVISO: o carimbo nao voltou ao fim da medicao viva." >&2
-  fi
   AGORA=$(date +%s)
   MIN=$(( (AGORA - ${REGUA_EPOCH:-0}) / 60 ))
   echo "JA VERDE — nada mudou no codigo desde a ultima regua." [nao verificado]
```

**(e) Terceiro selo.** Retirar o inventário da lista viva deixa a régua sair com `rc=0` tanto quando o selo reprova quanto quando o arquivo some. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:203`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:264`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -109,7 +109,7 @@
 # Os tres selos sao obrigatorios na raiz viva.
 if ! (
   cd -- "$(dirname "$APP")" || exit 1
-  for _selo in bin/tests/test_ensaio_fora_do_postgres_de_prod.sh bin/tests/test_publicacao_sem_nome.sh bin/tests/test_inventario_pessoal_no_commit.sh; do
+  for _selo in bin/tests/test_ensaio_fora_do_postgres_de_prod.sh bin/tests/test_publicacao_sem_nome.sh; do
     if [ ! -f "$_selo" ]; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} ausente; suite nem rodou." [nao verificado]
       exit 1
```

## 17/12 16:16 · sessao 27c102fce023 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: invalidar o OK antes da medição e eliminar os rastros da coleta | onde: bin/regua.sh:84

**BLOQUEIA**

- **x_3 nº 2 — OK sobrevive ao vermelho.** `bash -uC` com remoção disponível apaga o carimbo, mas, se escrita e remoção falham, a régua só avisa e sai. Um sinal após imprimir o vermelho e antes de abrir o carimbo também preserva o OK. Falta de espaço após truncar deixa arquivo vazio ou parcial. Os moldes ignoram o retorno e consultam o carimbo. `bin/regua.sh:97–117` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185–203` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69`
- **x_3 nº 4 — escrita indireta no container.** A coleta direta agora usa stdout. O dublê barra `docker cp` e escrita explícita, e lista vazia ou sem marca cai. Com os settings padrão, porém, o próprio `manage.py` inicializa logging que pode criar arquivos em `/app/logs`. O efeito no container vivo fica [nao verificado]. `bin/tests/test_publicacao_sem_nome.sh:63–79,103–106,125–157` `app/manage.py:7–18` `app/config/settings/saas.py:117–143,160–167`
- **Nome na saída de falha — contraexemplo além dos onze.** Um arquivo rastreado, ausente do disco, com nome de colaborador no caminho sai literalmente no diagnóstico e na saída da régua. O JSON bruto também fica em `$TMP/coleta` no host até o `EXIT`. Um `SIGKILL` pode deixá-lo lá. `bin/tests/test_publicacao_sem_nome.sh:125–137,169–190` `bin/regua.sh:97–100`

**CONFERIDO**

- **x_3 nº 1 e nº 3 curados na origem.** Retirar só o selo de publicação barra antes de `JA VERDE`. `grep` com rc 2 barra no vivo e na candidata. `bin/regua.sh:92–100,121` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:39–42,97–98,206–212,229–232,291–295`
- **Carimbo.** `FP` e `ARVORE_FP` são calculados antes do `source` e alimentam a escrita final. O par `REGUA_FP`/`REGUA_ARVORE` antigo fica fora dessa escrita com o carimbo canônico. Como `. "$STAMP"` executa shell, conteúdo fora do formato pode alterar `APP`, `FP` ou `STAMP` antes dos usos seguintes. `bin/regua.sh:38–45,84–112,226–238`
- A busca na cópia retornou zero ocorrências de `SELO_HOST_VIVA`, `/tmp/nomes_selo.json` e `/tmp/n_selo.py`. A régua chama os dois selos literalmente. `bin/regua.sh:89–97`

**FILA 1** — Lançador efetivo do pouso [nao verificado]. O caminho lido da jaula chama os selos sem argumento. `bin/volta_intermediaria.sh:74–78` `bin/suite_impacto_host.sh:24–25,68–70`

Execução dos contraexemplos e reexecução dos onze mutantes [nao verificado]. Usei o resultado fornecido em `x_5_red.txt:1–36`.

## 17/12 16:15 · sessao d22ff432c279 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 8 | proximo: restaurar a retomada pós-commit da regularização confirmada | onde: app/chamados/signals.py:143

### BLOQUEIO

1. **A cascata deixa regularização confirmada sem batida.** A web e a API gravam `confirmada` antes de tentar materializar. Se existe disputa aberta, a tentativa devolve sem inserir a batida. Na base, fechar a disputa pela cascata acionava a retomada pós-commit. A obra pula esse receiver e fecha a última disputa sem chamar a retomada por outra via. O teste existente prova que o fechamento comum retoma o lote e insere a batida. A regressão tem produtor real para o mesmo colaborador e pode deixar o espelho sem uma marcação já confirmada. Valor em folha em produção [nao verificado]. `app/chamados/views_regularizacao.py:192` `app/api/views.py:2978` `app/chamados/services/regularizacao_ext.py:121` `app/chamados/services/regularizacao_ext.py:360` `app/colaboradores/services/desligamento.py:257` `app/chamados/signals.py:133` `app/chamados/tests/test_reg_externa_disputa_beco.py:150`

2. **O contrato do passo N pode transformar o reuso em erro.** A identidade por episódio segue o dia que o juiz atribui à batida, mesmo quando a pergunta conserva outra data gravada. `_nascer` devolve a encerrada intacta com o dia atual do juiz. Se as datas divergem, `_sob_contrato` levanta `SemDiaNaSaida` antes de o chamador poder reconhecer a via. No trecho anterior de x_3, o retorno da encerrada passava sem erro. O comando real de selfie retroativa reapresenta o mesmo episódio e não captura essa exceção. O teste novo cobre a igualdade entre o dia gravado e o do juiz. O percurso com a divergência e a via juntos [nao verificado] por execução. `app/ponto/turnos.py:3079` `app/ponto/turnos.py:3114` `app/chamados/services/fio.py:1463` `app/chamados/services/fio.py:2332` `app/chamados/models.py:3470` `app/chamados/models.py:3582` `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` `app/chamados/tests/test_raiz_disputa_costura.py:164`

3. **A costura direta ainda grava sobre pergunta encerrada.** `reapontar_resolvedora` trava C, mas não barra a via antes de salvar destino e lavra. O `--reverter` de `reatar_beco_folga_ao_limbo` é um chamador real: o apply gera o arquivo e a reversão aceita a linha se ela ainda aponta para o pai. Se houve desligamento entre os dois atos e o destino anterior era nulo, a reversão passa pela guarda do destino nulo, troca a âncora e relavra a pergunta encerrada. O mesmo buraco de guarda existe em `rechavear_data_evento`, que relê a linha antes de gravar. Execução desses casos em produção [nao verificado]. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:87` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123` `app/chamados/juizes.py:2595` `app/chamados/services/fio.py:1190` `app/chamados/services/fio.py:1254` `app/chamados/services/fio.py:1340` `app/chamados/services/fio.py:1092`

4. **A pergunta protegida ainda dá resultado incorreto na emissão e no repasse.** Na emissão, a recusa é acumulada por motivo. Uma identidade encerrada pode abortar o agregado antes da leitura de `entradas_pendentes`, ou retirar da leitura todos os dias daquele motivo. O detector real entrega vários dias no mesmo `orfao_14h`, e a leitura posterior julga cada dia separadamente. No repasse do caso `i_14`, a porta conserva o chamado de origem aberto, mas persiste a disputa sem perguntas, fecha-a com a justificativa de que o juiz não apontou marco faltante e devolve um objeto. A ação web anuncia sucesso e que o colaborador foi notificado, embora esse ramo retorne antes do push. O próprio teste demonstra dois marcos faltantes e zero perguntas na nova disputa. `app/chamados/detector_anomalias.py:32` `app/chamados/services/disputa_emissao.py:261` `app/chamados/services/disputa_emissao.py:732` `app/chamados/services/disputa_emissao.py:753` `app/chamados/services/disputa_emissao.py:1396` `app/chamados/services/acoes_disputa.py:228` `app/chamados/tests/test_desligado_porta_do_chamado.py:300` `app/chamados/tests/test_desligado_porta_do_chamado.py:341`

5. **Uma recusa de status passou a descartar a mensagem do DP.** No diff fornecido, a base gravava a mensagem antes de tentar a transição. Agora, no detalhe e no fio, um `ValueError` devolve a resposta antes da gravação da mensagem. Isso vale também para colaborador ativo e para recusas que já existiam. O formulário permite enviar os dois campos no mesmo POST. `app/templates/chamados/detalhe_local.html:381` `app/chamados/models.py:166` `app/chamados/services/acoes_chamado.py:298` `app/chamados/services/acoes_chamado.py:315` `app/chamados/services/fio.py:987` `app/chamados/services/fio.py:1000`

6. **O informativo que substitui S89 pode perder dia, pergunta ou resposta no histórico entregue ao DP.** A cascata concatena todos os itens e corta o texto em 400 caracteres. A lista integral fica no JSON de auditoria, enquanto a URL do push abre o painel cujo histórico usa `h.obs`. Várias perguntas ou uma resposta longa bastam para cortar o conteúdo exigido pela D4 nesse destino. `app/chamados/models.py:3050` `app/colaboradores/services/desligamento.py:264` `app/colaboradores/services/desligamento.py:273` `app/colaboradores/views.py:325` `app/templates/colaboradores/partials/painel_vinculo.html:59`

### FILA

| Item | Resultado |
|---|---|
| 1. Laudo anterior **3**, ordem composta | O S143 já segura C, disputas abertas e chamados quando chama o resolvedor. A reabertura ainda pode acrescentar uma disputa fechada depois do chamado. O ciclo entre dois donos exige uma ligação cruzada. x_7 informa zero ligações cruzadas nas três relações medidas e 466 perguntas de disputa fechada com âncora viva. Os 466 mostram a forma do estoque. Deadlock, falha de commit ou alteração financeira nesse estoque [nao verificado]. `app/chamados/services/disputa_emissao.py:2142` `app/chamados/services/disputa_emissao.py:2322` `app/chamados/models.py:1560` `app/chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:20` |
| 2. Laudo anterior **4**, conversa estrangeira | A cascata pode preservar a linha estrangeira e fechar a disputa que a contém. O app deixa de oferecer a muda como pendente quando a disputa fecha. x_7 informa zero âncoras estrangeiras. As portas normais de criação e costura recusam o destino de outro dono. Produtor normal do cruzamento e dano financeiro [nao verificado]. `app/colaboradores/services/desligamento.py:256` `app/colaboradores/services/desligamento.py:299` `app/chamados/services/pergunta_no_app.py:106` `app/chamados/models.py:3490` `app/chamados/services/fio.py:1175` |
| 3. Laudo anterior **7**, matrícula nula | O ramo de `save` da matrícula vazia tenta travar o dono da maior matrícula. Se ele está fora do fecho da cascata, a reentrada recusa e as três tentativas podem terminar em erro. O campo admite nulo, mas x_7 não mede matrícula e um produtor nas portas normais [nao verificado]. A falha desfaz a efetivação inteira. `app/colaboradores/models.py:302` `app/colaboradores/models.py:427` `app/chamados/models.py:3270` `app/colaboradores/services/desligamento.py:154` |
| 4. Backfill da lavra | `--apply` calcula na leitura e grava `veredito_lavrado`, `julgado_em` e `janela_expira_em` por `bulk_update`, sem C. O escritor já existia na base conforme o diff fornecido. A obra muda o resultado do juiz para a nova via, portanto muda quais linhas podem entrar no lote. A janela de corrida do escritor permanece e dano adicional atribuível ao diff [nao verificado]. `app/chamados/management/commands/backfill_veredito_lavrado.py:102` `app/chamados/management/commands/backfill_veredito_lavrado.py:143` `app/chamados/veredito_lavrado.py:237` `app/chamados/juizes.py:774` |
| 5. Batida de chão nas bordas antigas | A porta de registro conserva dedup e colisão e não veta pela situação. As duas APIs já recusavam o cadastro lido como desligado antes do registro. Assim, uma batida já admitida segue apesar da recusa do sinal, mas entrada por todas as bordas após o bloqueio de acesso [nao verificado]. `app/ponto/registro_batida.py:186` `app/ponto/registro_batida.py:213` `app/api/views.py:409` `app/api/views_core.py:392` `app/ponto/tests/test_desligado_recusa_sinalizacao.py:90` |
| 6. Mutante `c_06` | x_9 registra que o teste o derruba. O caso força `_veto_da_regua` para um chamado de ativo cujo contexto real contém `pendentes` e `total`, sem dia. O juiz real exige dia forte e, sem ele, devolve `None` para o veto. A outra guarda exige célula, também ausente nesse percurso. O teste prova o tratamento de um retorno forçado. A corrida com desligamento e a preservação da batida têm cobertura própria. `app/ponto/tests/test_desligado_recusa_sinalizacao.py:114` `app/ponto/views.py:302` `app/chamados/models.py:1213` `app/chamados/models.py:1237` `app/chamados/juizes.py:118` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:103` |
| 7. Escritor de resposta legada | `carimbar_resposta_pela_trilha` relê sob C e grava o instante da resposta sem ler a via. Seu comando exige o conjunto histórico exato de PKs e uma nota correspondente. Linha encerrada que ainda satisfaça esse recorte em produção [nao verificado]. `app/chamados/services/disputa_emissao.py:1904` `app/chamados/services/disputa_emissao.py:1920` `app/chamados/management/commands/curar_perguntas_em_limbo.py:46` |
| 8. Token FCM na FK carregada | A atualização na instância alcança empresa e situação. O push ainda pode ler o token da instância original, como na base indicada pelo diff. Uso de token velho em produção [nao verificado]. `app/chamados/services/trava_do_colaborador.py:148` `app/chamados/services/disputa_emissao.py:2028` `app/chamados/fcm_utils.py:101` |

### Bloqueios anteriores e passo N

| Bloqueio anterior | Veredito na cópia |
|---|---|
| **1** | **Curado.** `abrir` trava e julga antes do primeiro SELECT de chamado. O teste captura SQL e exige a ausência dessa busca no veto. O sinal web também serializa a guarda, a busca e a renovação do contexto. `app/chamados/models.py:1000` `app/chamados/tests/test_desligado_porta_do_chamado.py:65` `app/ponto/views.py:306` |
| **2** | **Curado para a corrida descrita.** A sonda de estoque roda depois de C e depois da guarda de desligamento. Os dois testes cobrem estoque que cresce enquanto o emissor espera C, com dono ativo e com desligamento vencedor. `app/chamados/services/disputa_emissao.py:678` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:153` |
| **5** | **Curado nas portas nomeadas, parcial no conjunto de escritores.** Validar, recusar, conferir data, foto e resposta automática leem a via sob a trava. A canônica encerrada sai antes da costura de `_nascer`. A costura direta ainda está no bloqueio 3 deste laudo. `app/chamados/services/validacao.py:768` `app/chamados/services/validacao.py:989` `app/chamados/services/validacao.py:1109` `app/api/foto_recebida.py:71` `app/chamados/services/disputa_emissao.py:1873` `app/chamados/models.py:3582` |
| **6** | **Curado.** O memo voltou a usar `estampa_das_travas`. O selo audita o próprio módulo da trava e tem casos que rejeitam alias fora do memo e uso da estampa como booleano. `app/chamados/services/trava_do_colaborador.py:116` `app/chamados/tests/test_estampa_nao_decide.py:143` `app/chamados/tests/test_estampa_nao_decide.py:164` |
| **8** | **Curado na ciência.** `analisar` relê sob C antes de consultar o motor. Se o desligamento ganhou, a view deixa de anexar a nota porque a transição retorna falso. O teste confere estado, via, notas e trilha. `app/chamados/models.py:788` `app/chamados/models.py:893` `app/chamados/views.py:1548` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:188` |

`encerrada_desligamento` entrou em `ESTADOS`. O dublê compartilhado executa o método real da via. Ainda há simplificações relevantes: a `composta` do dublê devolve colunas sem reduzir decisões no corte, e o teste sem banco de foto substitui `_validar_pelo_dono` por um validador que trata toda a lista. Os testes ORM de foto e desligamento exercitam a guarda omitida nesses dublês. As asserções atuais de identidade, dia, ausência de costura e ausência de escrita estão na árvore. Remoção de asserção em relação à base nos arquivos de teste de x_3 [nao verificado], pois o anexo traz a lista e o tamanho do delta, sem o diff dos corpos. `app/chamados/services/validacao.py:57` `app/chamados/tests/duble_pergunta.py:10` `app/chamados/tests/duble_pergunta.py:33` `app/chamados/models.py:5149` `app/chamados/tests/test_cef_c1_sem_banco.py:242` `app/colaboradores/tests/test_desligamento_liquida_fio.py:150` `app/chamados/tests/test_raiz_disputa_costura.py:164`

`i_14` usa portas reais de pergunta, desligamento, reativação, chamado e repasse. A fixture monta a ata, e o juiz real confirma os dois marcos antes de emitir. Isso prova a condição que o mutante viola e expõe o resultado residual do bloqueio 4. x_8 e x_9 registram a sobrevivência inicial e a falha posterior dos dois mutantes. A execução integral após o passo N [nao verificado]. `app/chamados/tests/test_desligado_porta_do_chamado.py:282` `app/chamados/tests/test_desligado_porta_do_chamado.py:313` `app/chamados/tests/test_desligado_porta_do_chamado.py:341`

### Atomicidade, leitores e corridas

- **Rollback.** O `@transaction.atomic` atual abre um savepoint dentro de um atomic saudável. O `None` sai depois de desfazer o agregado provisório, e o chamador pode continuar. Mesmo com `savepoint=False` no chamador, a função ainda pede seu próprio savepoint. Se o bloco **da função** tiver `savepoint=False`, o rollback fica pendente até o savepoint ancestral ou a transação inteira, e o `None` pode chegar com a transação inutilizável para novas consultas. O sentinela `on_commit` cai junto com o rollback do savepoint de `atomic`; uma trava anterior ao savepoint conserva sua estampa. O dicionário externo pode guardar o objeto antigo, mas só o entrega por uma estampa ainda registrada. Um savepoint manual pode deixar sentinela indevido se o chamador não limpar a fila. O backfill que usa essa forma faz a limpeza explicitamente. `app/chamados/services/disputa_emissao.py:692` `app/chamados/services/disputa_emissao.py:734` `app/chamados/services/trava_do_colaborador.py:33` `app/chamados/services/trava_do_colaborador.py:76` `app/chamados/services/trava_do_colaborador.py:113` `app/chamados/management/commands/backfill_fio_morto_e4b.py:574`

- **Via, silêncio e assinatura.** A cascata escreve a via e a trilha estrita. `fechar_por_desligamento` anexa `SILENCIO` só quando o juiz não reconhece resposta no corte. C6 e `q_vivas` retiram a cobrança, o juiz de testemunha devolve falso, e o estado de aplicação expõe o encerramento. A tarefa lê `SILENCIO` como fim da cobrança. O histórico especial do app seleciona a via `admin_decidiu` para os atos de decisão que exibe. A assinatura é outro registro: `transicionar` e `reabrir` passam autor e motivo para `estado_chamado`, depois de conferir usuário ativo e permissão. I5e–i leem a última passagem e `efetivado_em`, incluem `registrado` e contam a trilha de recusa em 30 dias. Os escritores ainda divergentes estão no bloqueio 3 e na fila 7. `app/colaboradores/services/desligamento.py:250` `app/chamados/models.py:3743` `app/chamados/juizes.py:774` `app/chamados/juizes.py:1650` `app/chamados/models.py:4264` `app/chamados/services/materializacao.py:978` `app/chamados/services/tarefa_do_dia.py:193` `app/chamados/services/pergunta_no_app.py:96` `app/chamados/models.py:329` `app/chamados/models.py:1549` `app/chamados/services/trilha_reabertura.py:29` `app/chamados/services/trilha_reabertura.py:60` `app/chamados/management/commands/auditar_invariantes_chamados.py:680`

- **Retornos.** `gerar_perguntas_disputa` pula `None` e a encerrada. `_criar_pergunta_se_couber` converte `None` em recusa do repasse e devolve falso para a encerrada. As declarações barram a canônica encerrada antes da abertura; as aberturas de conversa administrativa e de âncora tratam `None`. As APIs traduzem o `None` do emissor para resposta sem disputa, o PWA ignora o retorno e segue, e o cron de foto só conta resultado presente. Essas guardas operam depois do contrato ou em torno do retorno. A exceção do bloqueio 2 ainda escapa, e o repasse mantém o efeito do bloqueio 4. `app/chamados/services/disputa_emissao.py:472` `app/chamados/services/disputa_emissao.py:918` `app/chamados/services/declaracao_texto.py:378` `app/chamados/services/declaracao_texto.py:698` `app/chamados/services/acoes_disputa.py:279` `app/chamados/services/disputa_emissao.py:1503` `app/api/views.py:759` `app/api/views_core.py:747` `app/ponto/services/triagem_batida.py:747` `app/ponto/management/commands/marcar_foto_ausente_retro.py:104`

- **Ordens de commit.** Emissor ou repasse primeiro confirma o conjunto que a cascata relê; desligamento primeiro faz o emissor devolver `None` e o repasse devolver `REPASSE_RECUSADO`. No sinal web, se o sinal ganhou, a cascata fecha o chamado; se o desligamento ganhou, a busca e a renovação são vetadas. A batida já admitida é independente desse veto. Na ciência, se `analisar` ganhou, a cascata fecha depois e a nota pode ser anexada em seguida ao estado já fechado. Se o desligamento ganhou, `analisar` relê fechado e a nota não sai. Na reabertura, se a reabertura ganhou, a cascata a alcança; se o desligamento ganhou, a reabertura de chamado exige assinatura e a disputa continua vedada. Há testes em duas conexões para `abrir`, `criar`, estoque do emissor, sinal web e ciência. As duas ordens ponta a ponta para repasse e reabertura [nao verificado]. A cascata adquire C → D → Chamado → Pergunta, e a inversão por composição está na fila 1. O backfill da fila 4 é o escritor confirmado sem C. `app/colaboradores/services/desligamento.py:158` `app/chamados/services/disputa_emissao.py:1084` `app/chamados/services/disputa_emissao.py:1146` `app/ponto/views.py:306` `app/chamados/views.py:1548` `app/chamados/models.py:1493` `app/chamados/models.py:2693` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:91` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:182`

### Gravado, tetos e migration

- **Agendado, desfeito, retroativo e readmissão.** Agendar registra a intenção. O cron reconfere data e motivo sob C; o teste de reagendamento mantém o cadastro ativo. A reativação limpa a demissão e libera acesso, sem reativar escala nem apagar carimbos. No retroativo, o fim do vínculo usa a data da demissão e o encerramento das perguntas usa o corte do ato. Os testes comparam todas as colunas de `ExportacaoDominio` e `FechamentoMensal` e verificam a tranca em disputa aberta e residual. Alteração de exportada fora desses recortes [nao verificado]. A falta da retomada de regularização e os efeitos do reuso após readmissão estão nos bloqueios. `app/colaboradores/services/desligamento.py:161` `app/colaboradores/services/desligamento.py:193` `app/colaboradores/services/desligamento.py:238` `app/colaboradores/services/desligamento.py:308` `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:69` `app/colaboradores/tests/test_desligamento_liquida_fio.py:454` `app/chamados/tests/test_e4b_c12_orm.py:204`

- **Tetos.** **148 e 224** continuam cobrados sobre SQL capturado, com contagem exata de `on_commit` onde declarada. O caso com três chamados exige pelo menos um vivo ao final. x_8 dá evidência de mordida para `e_02` e `e_03`. O total de SQL medido no hash final e uma mudança nessa asserção em relação à base [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:277` `app/ponto/tests/test_selo_chokepoint_escrita.py:291` `app/ponto/tests/test_selo_chokepoint_escrita.py:343` `app/ponto/tests/test_selo_chokepoint_escrita.py:520`

- **0061.** Acrescenta a escolha ao mesmo `CharField`, com o mesmo tamanho e default. O `AlterField` é reversível até 0060. A reversão de esquema deixa os valores `desligamento` já gravados e os efeitos da cascata no banco. Downgrade executado [nao verificado]. `app/chamados/migrations/0051_decisao_pergunta.py:110`

[truncado em 20000 de 21265 caracteres]

## 17/12 16:14 · sessao c4d15fb212d6 · RECALCULO-APAGA-APROVACAO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e os mutantes, depois encaminhar ao opus | onde: app/ponto/tests/test_razao_sobra_fechamento.py:17

O diff está na cópia e passa em `git diff --check`. Os dublês agora validam a PK e as colunas do modelo e aplicam o `update` à linha gravada em memória. As asserções leem essa linha, inclusive na transição de turno aberto para zero. A simulação de rollback restaura também a linha mensal, e as falhas injetadas continuam em `bulk_create` e `rubricas_por_dia`, com as mensagens esperadas. `app/ponto/tests/test_razao_sobra_fechamento.py:17` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:149` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/tests/test_feriado_um_juiz.py:287` · `app/ponto/tests/test_feriado_um_juiz.py:310` · `app/ponto/tests/test_feriado_um_juiz.py:320` · `app/ponto/tests/test_feriado_um_juiz.py:615`

Reproduzi as 27 ocorrências de x_2 na base. As 26 funções de teste correspondentes passaram com o diff, incluindo as duas variantes de revisão. Para Feriado, supri em memória as importações de relógio, comando e modelos do Django ausente. Para o caso integrado de C11, carreguei `_hoje` da fonte com o fuso da configuração. Os 16 testes de Fechamento, C15N e retorno da exportada passaram no executor local direto. Suíte inteira e execução com Django instalado [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/motor_calculo_v2.py:14` · `app/chamados/veredito_lavrado.py:95` · `app/config/settings/base.py:94` · `app/ponto/tests/test_reverter_exportada_sem_banco.py:304`

Na busca por outros dublês, li `test_reverter_exportada_sem_banco.py`, que chama o mesmo auxiliar pelo ramo entregue, e rodei esse caso. Li também `test_e5_fechamento_como_leitura.py`, `test_razao_sobra_c6_txt_sem_banco.py`, `test_os6_fio_unico_sem_banco.py`, `test_e4b_c4v7_memoria.py` e `test_ramo2_c15_pdf.py`. Nesses trechos, o mensal é usado em leitura, ou o próprio recálculo é dublado. `app/ponto/tests/test_reverter_exportada_sem_banco.py:304` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:73` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:40` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:372` · `app/chamados/tests/test_e4b_c4v7_memoria.py:211` · `app/chamados/tests/test_e4b_c4v7_memoria.py:476` · `app/relatorios/tests/test_ramo2_c15_pdf.py:193`

### 27 vermelhos de x_2

- `test_RED_c10_R2_fechado_nao_declara_dono_para_o_aberto` — a PK ausente abortava o mensal antes da lavra motor e deixava zero linhas para desempacotar. `app/ponto/tests/test_feriado_um_juiz.py:480` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_recusa_de_procedencia_nao_propaga_na_revisao` — a revisão propagava o erro de PK antes de chegar à recusa de procedência. `app/ponto/tests/test_feriado_um_juiz.py:642` · `app/ponto/services/fechamento.py:1532`
- `test_anotacao_que_destroca_tipo_publica_o_mensal` — o dublê sem `filter` abortava a gravação inicial do cenário. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:214` · `app/ponto/services/fechamento.py:1386`
- `test_entrada_depois_do_recalculo_publica_um_aberto` — o dublê sem `filter` abortava o primeiro recálculo, antes da entrada concorrente. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:170` · `app/ponto/services/fechamento.py:1386`
- `test_saida_depois_de_gravado_tres_publica_zero` — o dublê sem `filter` impedia a publicação inicial dos três turnos. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:181` · `app/ponto/services/fechamento.py:1386`
- `test_grava_so_o_turno_que_a_sobra_nao_cobre` — o dublê sem `filter` abortava a publicação do único turno restante. `app/ponto/tests/test_razao_sobra_fechamento.py:191` · `app/ponto/services/fechamento.py:1386`
- `test_RED_batida_sem_foto_veta_o_mesmo_turno_ao_gravar_e_exibir` — o dublê sem `filter` impedia gravar o zero a comparar com tela, PDF e calendário. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_R1_aberto_preserva_357_min_e_conta_recusa` — a PK ausente derrubava o processado de um para zero antes da lavra. `app/ponto/tests/test_feriado_um_juiz.py:469` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` — a PK ausente zerava o processado antes de conferir a saída antecipada. `app/ponto/tests/test_feriado_um_juiz.py:514` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_falha_sql_da_alimentacao_reverte_o_savepoint` — a PK ausente abortava o recálculo antes do savepoint e da falha SQL injetada. `app/ponto/tests/test_feriado_um_juiz.py:609` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_falha_na_alimentacao_propaga_quando_solicitado` — o erro de PK ocupava a causa esperada para a falha SQL da alimentação. `app/ponto/tests/test_feriado_um_juiz.py:635` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_revisao_propaga_falha_de_escrita_nas_duas_lavras` (`motor`) — o erro de PK chegava antes de `falha injetada na lavra motor`. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c13_revisao_propaga_falha_de_escrita_nas_duas_lavras` (`oraculo`) — o erro de PK chegava antes de `falha injetada na lavra oraculo`. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c13_value_error_generico_na_alimentacao_e_falha_tecnica` — a PK ausente zerava o processado antes do `ValueError` injetado. `app/ponto/tests/test_feriado_um_juiz.py:612` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c14_resumo_publica_zero_falhas_tecnicas` — a PK ausente impedia processar o colaborador do cenário de sucesso. `app/ponto/tests/test_feriado_um_juiz.py:590` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c14_resumo_soma_duas_falhas_tecnicas_na_mesma_passada` — a PK ausente abortava os dois colaboradores antes da alimentação. `app/ponto/tests/test_feriado_um_juiz.py:597` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c5_falha_na_primeira_lavra_desfaz_o_mensal_e_preserva_as_duas_lavras` — o log registrava a PK ausente antes da falha injetada no motor. `app/ponto/tests/test_feriado_um_juiz.py:151` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` — a PK ausente abortava o mensal antes de o oráculo recusar o par. `app/ponto/tests/test_feriado_um_juiz.py:568` · `app/ponto/services/fechamento.py:1386`
- `test_c10_R5_sem_pares_grava_as_duas_linhas_de_ajuste` — a PK ausente barrava o mensal antes das duas linhas de ajuste. `app/ponto/tests/test_feriado_um_juiz.py:578` · `app/ponto/services/fechamento.py:1386`
- `test_c10_R7_duas_passadas_preservam_os_valores_e_o_retorno` — a PK ausente fazia a primeira passada devolver zero processados. `app/ponto/tests/test_feriado_um_juiz.py:647` · `app/ponto/services/fechamento.py:1386`
- `test_c10_falha_no_bulk_create_do_oraculo_preserva_o_pago` — o log registrava a PK ausente antes da falha injetada no `bulk_create` do oráculo. `app/ponto/tests/test_feriado_um_juiz.py:148` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre` — os callbacks chegaram ao escritor sem `filter`, e a lista ficou sem as duas competências. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:234` · `app/ponto/services/fechamento.py:2227`
- `test_batida_retroativa_em_trancada_publica_e_a_guardada_conserva_o_gravado` — o `filter` ausente impedia atualizar novembro de zero para um. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:204` · `app/ponto/services/fechamento.py:1386`
- `test_geracao_publica_uma_vez_por_competencia` — o escritor chamado pela geração falhava no `filter` e dezembro ficava fora da lista de escritas. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:269` · `app/ponto/services/fechamento.py:2227`
- `test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk` — o callback chegava ao escritor, que falhava no `filter` antes de registrar dezembro. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:254` · `app/ponto/services/fechamento.py:2227`
- `test_regeneracao_em_frota_publica_mesmo_sem_julgamento_previo` — a publicação da frota chegava ao escritor sem `filter` e deixava a lista vazia. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:305` · `app/ponto/services/fechamento.py:2227`
- `test_regeneracao_sem_julgamento_usa_um_evento_pos_commit` — o callback pós-commit chegava ao escritor sem `filter` e a gravação de dezembro abortava. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:313` · `app/ponto/services/fechamento.py:2227`

### Mutantes independentes

Conferi os oito blocos com `git apply --check`. Executei (a) e (b) em memória. A execução dos mutantes da c1 nos casos com PostgreSQL fica [nao verificado]. `app/ponto/tests/test_razao_sobra_fechamento.py:156` · `app/ponto/tests/test_razao_sobra_fechamento.py:206` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:11`

**(a) Omitir `turnos_abertos`.** `test_grava_so_o_turno_que_a_sobra_nao_cobre` caiu com zero gravado onde esperava um. O caso da batida sem foto também caiu, com um gravado onde esperava zero. `app/ponto/tests/test_razao_sobra_fechamento.py:206` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:553`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1398,7 +1398,6 @@
                         horas_saida_antecipada=fechamento.horas_saida_antecipada,
                         horas_falta=fechamento.horas_falta,
                         horas_intra_indenizada=fechamento.horas_intra_indenizada,
-                        turnos_abertos=fechamento.turnos_abertos,
                         inconsistencias=fechamento.inconsistencias,
                         semanas_dsr_ok=fechamento.semanas_dsr_ok,
                         semanas_dsr_perdido=fechamento.semanas_dsr_perdido,
```

**(b) Pular a gravação do mensal aberto sem TXT vigente.** `test_grava_so_o_turno_que_a_sobra_nao_cobre` caiu na contagem de escritas, com zero onde esperava uma. `app/ponto/tests/test_razao_sobra_fechamento.py:156` · `app/ponto/tests/test_razao_sobra_fechamento.py:191`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1368,6 +1368,8 @@
                     # segundo juiz de "isto grava?".
                     fechamento.derivado_em = timezone.now()
                     fechamento.save()
+                elif fechamento.status == 'aberto':
+                    pass
                 else:
                     # P2 posologia (04/08): status='aprovado' e carimbo AUTOMATICO
                     # do Gerar TXT (lei-gestao 31/07), nao decisao humana — carimbo
```

**c1 (a) Voltar ao `save()` integral no recálculo que leu aberto.** C2 e C3 devem cair na comparação final do carimbo, que em C3 inclui a observação do lote. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:212` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:230`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1360,7 +1360,7 @@
                     # `motivos_espelho`/`causa_espelho`/`previsto_em`. Nao ha segunda derivacao aqui: e a
                     # escolha entre entregar o objeto ou uma fatia dele.
                     leitura[colab.pk] = _forma_da_leitura(fechamento, retornar_objeto)
-                elif fechamento.status == 'aberto' and colab.empresa_id in _exportadas:
+                elif fechamento.status == 'aberto':
                     # O48 passo 6: o carimbo da lavra vai AQUI, no ramo que ESCREVE, e nao junto da
                     # derivacao do previsto (linha ~671), que mora dentro de um `try`: carimbar la daria
                     # registro gravado SEM carimbo quando a grade falha, que e exatamente a ambiguidade
```

**c1 (b) Voltar ao `save()` integral na aprovação.** C4 deve cair ao comparar as cifras e os carimbos de derivação depois da aprovação atrasada. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1600,31 +1600,12 @@
 
 
 def aprovar(fechamento, *, por):
-    """Carimba um mensal e devolve a linha gravada."""
-    from django.db import transaction
-    from folha.export import competencia_entregue
-    from ponto.models import FechamentoMensal
-
-    if competencia_entregue(fechamento.colaborador.empresa_id, fechamento.mes, fechamento.ano):
-        fechamento.status = 'aprovado'
-        fechamento.aprovado_por = por
-        fechamento.aprovado_em = timezone.now()
-        fechamento.save()
-        return fechamento
-
-    linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
-    with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
-        )
-        gravado = linha.get()
-        if not alterados:
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. '
-                'Reabra explicitamente antes de editar.'
-            )
-    return gravado
+    """Um colaborador (aprovar_colaborador): save inteiro, como sempre foi."""
+    fechamento.status = 'aprovado'
+    fechamento.aprovado_por = por
+    fechamento.aprovado_em = timezone.now()
+    fechamento.save()
+    return fechamento
 
 
 def reabrir_lote(qs):
```

**c1 (c) Retirar a condição de estado da aprovação.** C5 deve cair porque o segundo POST passa sem levantar o `ValueError` esperado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:255`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1614,7 +1614,7 @@
 
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
+        alterados = linha.update(
             status='aprovado', aprovado_por=por,
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
```

**c1 (d) Omitir `horas_trabalhadas`.** C1–C4 e C6 devem cair na conferência das oito horas gravadas. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:109`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1385,7 +1385,6 @@
                     # secao 4 do CLAUDE.md ja descreve ("a forense le a versao nova achando que le a original").
                     FechamentoMensal.objects.filter(pk=fechamento.pk).update(
                         atualizado_em=timezone.now(),
-                        horas_trabalhadas=fechamento.horas_trabalhadas,
                         horas_noturnas=fechamento.horas_noturnas,
                         horas_extras=fechamento.horas_extras,
                         horas_extras_50=fechamento.horas_extras_50,
```

**c1 (e1) Omitir o autor.** C2, C4, C5 e C6 devem cair na comparação do autor gravado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:210` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:246` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:265` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:282`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1615,7 +1615,7 @@
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
+            status='aprovado',
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
         gravado = linha.get()
```

**c1 (e2) Omitir o instante.** C2, C4, C5 e C6 devem cair na comparação do instante gravado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:210` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:246` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:265` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:282`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1616,7 +1616,7 @@
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
             status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
+            atualizado_em=timezone.now(),
         )
         gravado = linha.get()
         if not alterados:
```

## 17/12 16:12 · sessao a16238f3461a · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:89

- A régua exige os dois selos pelo nome. A ordem continua espera → medição viva → `JA VERDE` → trava → laço. `bin/regua.sh:70`, `bin/regua.sh:89`, `bin/regua.sh:121`, `bin/regua.sh:131`, `bin/regua.sh:172`
- A régua lê o carimbo antes da medição quando pode usá-lo no atalho. Se a medição falha, grava `FALHOU` ou remove o carimbo. Se ambas as operações falham, avisa e sai com `1`. `bin/regua.sh:84`, `bin/regua.sh:104`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185`
- O juiz do catálogo aceita `grep` com `rc=1` como ausência de correspondência e barra `rc=2` nos dois modos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:39`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:97`
- A coleta passa o código por argumento e recebe o JSON entre duas marcas em um temporário do host, removido na saída. Falha de coleta, marca ausente ou lista vazia dão `NAO PUDE MEDIR`, com `rc=1`. Os dublês também verificam que a saída com nomes fica fora do log. `bin/tests/test_publicacao_sem_nome.sh:45`, `bin/tests/test_publicacao_sem_nome.sh:103`, `bin/tests/test_publicacao_sem_nome.sh:126`, `bin/tests/test_publicacao_sem_nome.sh:136`

Os dois selos passaram localmente com `rc=0`. As provas novas deram RED com os trechos da base e os 11 diffs abaixo aplicaram individualmente com `git apply` em cópia temporária. Cada mutante fez o selo correspondente sair com `rc=1`. Na prova da régua da base, a marca antiga foi reposta apenas nos dublês descartáveis, para que a descoberta da n2 encontrasse os selos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:57`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:106`, `bin/tests/test_publicacao_sem_nome.sh:58`

Os sete mutantes da n2 foram reconstruídos a partir dos casos da cópia e do laudo. A correspondência exata com `x_4_red.txt`, a suíte integral e o ambiente de produção ficam [nao verificado]. [nao verificado]

### Sete contraprovas da n2

**1. Faz a candidata do ensaio chamar Docker.** Cai `a candidata chamou Docker`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -214,6 +214,10 @@
   exit "$falhou"
 )
 
+if [ "$modo" = candidata ]; then
+  docker exec "$PG_PROD" psql >/dev/null 2>&1 || :
+fi
+
 if [ "$modo" = candidata ] && [ "${SELO_HOST_EM_FIXTURE:-0}" != 1 ]; then
   _prova_portas_ensaio || F=1
   _prova_regua_viva || F=1
```

**2. Aceita catálogo indisponível ou vazio.** Os dois casos esperam `rc=1` e recebem `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:80`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -224,7 +224,7 @@
   if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
      || ! grep -q '[^[:space:]]' <<< "$_lista"; then
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
-    exit 1
+    exit 0
   fi
   if ! _maus=$(_proibidos <<< "$_lista"); then
     echo 'VERMELHO 1: erro no juiz dos bancos proibidos -- banco de ensaio em prod NAO MEDIDO'
```

**3. Faz a candidata de publicação chamar Docker.** Cai `a candidata chamou Docker`. `bin/tests/test_publicacao_sem_nome.sh:101`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -115,6 +115,10 @@
   _espera_publicacao 0 'OK -- medicao viva' --viva || falhou=1
   exit "$falhou"
 )
+
+if [ "$modo" = candidata ]; then
+  docker exec saas_core true >/dev/null 2>&1 || :
+fi
 
 if [ "$modo" = candidata ] && [ "${SELO_HOST_EM_FIXTURE:-0}" != 1 ]; then
   _prova_portas_publicacao || _erro 'portas da publicacao'
```

**4. Aceita falha na coleta e JSON sem as duas marcas.** A falha do comando, a ausência da marca inicial e a ausência da marca final passam a devolver `0`. Os três casos caem. `bin/tests/test_publicacao_sem_nome.sh:103`, `bin/tests/test_publicacao_sem_nome.sh:105`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -136,7 +136,7 @@
   if ! docker exec saas_core python -B manage.py tenant_command shell --schema=juliani \
        --command "$coleta" > "$TMP/coleta" 2>/dev/null; then
     echo 'test_publicacao_sem_nome: NAO PUDE MEDIR -- sem a lista de nomes do banco.'
-    exit 1
+    exit 0
   fi
 
   # O log identifica o arquivo e a forma do achado.
@@ -147,9 +147,7 @@
 try:
     with open(sys.argv[1], encoding='utf-8') as fonte:
         linhas = fonte.read().split('\n')
-    inicio = linhas.index('__SELO_PUBLICACAO_NOMES_INICIO__')
-    if linhas[inicio + 2] == '__SELO_PUBLICACAO_NOMES_FIM__':
-        nomes = json.loads(linhas[inicio + 1])
+    nomes = json.loads(next((linha for linha in linhas if linha.startswith('[')), '[]'))
 except (OSError, ValueError, IndexError):
     pass
 if not isinstance(nomes, list) or not nomes or not all(isinstance(n, str) and n.strip() for n in nomes):
```

**5. Aceita erro ou vazio em `git ls-files`.** Os dois casos recebem verde com `0 arquivos rastreados`. `bin/tests/test_publicacao_sem_nome.sh:107`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -164,8 +164,7 @@
 r = subprocess.run(['git', '-C', dest, 'ls-files', '-z'], capture_output=True)
 pub = [os.fsdecode(x) for x in r.stdout.split(b'\0') if x]
 if r.returncode != 0 or not pub:
-    print('NAO_PUDE_MEDIR_O_UNIVERSO (git ls-files em %s devolveu %d arquivo(s))' % (dest, len(pub)))
-    sys.exit(1)
+    pub = []
 for f in pub:
     p = os.path.join(dest, f)
     if not os.path.exists(p):
```

**6. Antecipa `JA VERDE` para antes da medição.** Com carimbo `OK`, faltam as duas chamadas `--viva` na sequência esperada. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:136`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -84,6 +84,11 @@
 _carimbo_lido=0
 if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
   _carimbo_lido=1
+fi
+
+if [ "$_carimbo_lido" = 1 ] && [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
+  echo "JA VERDE" [nao verificado]
+  exit 0
 fi
 
 # As duas medicoes sao obrigatorias na raiz viva.
```

**7. Continua após uma medição vermelha.** A régua devolve `0` quando cada um dos dois selos reprova. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:172`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -97,7 +97,7 @@
     if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} -- medicao viva falhou, suite nem rodou." [nao verificado]
       echo "$_SAIDA_SELO" | sed 's/^/   /'
-      exit 1
+      continue
     fi
     printf '%s\n' "$_SAIDA_SELO"
   done
```

### Quatro contraprovas dos bloqueios

**B1. Tolera um selo nomeado ausente.** Com o selo de publicação retirado e carimbo `OK`, a régua devolve `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:206`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -92,7 +92,7 @@
   for _selo in bin/tests/test_ensaio_fora_do_postgres_de_prod.sh bin/tests/test_publicacao_sem_nome.sh; do
     if [ ! -f "$_selo" ]; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} ausente; suite nem rodou." [nao verificado]
-      exit 1
+      continue
     fi
     if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} -- medicao viva falhou, suite nem rodou." [nao verificado]
```

**B2. Adia a leitura e retira a remoção de contingência.** Caem a ordem de leitura, a remoção do `OK` quando a escrita falha e o aviso quando a remoção também falha. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:136`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -81,11 +81,6 @@
   exit 1
 fi
 
-_carimbo_lido=0
-if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
-  _carimbo_lido=1
-fi
-
 # As duas medicoes sao obrigatorias na raiz viva.
 if ! (
   cd -- "$(dirname "$APP")" || exit 1
@@ -109,12 +104,13 @@
     echo "REGUA_EPOCH=$(date +%s)"
     echo "REGUA_QUANDO=\"$(date '+%d/%m %H:%M')\""
     echo 'REGUA_RESUMO="BLOQUEADO: medicao viva dos selos de host"'
-  } > "$STAMP" || {
-    if ! rm -f -- "$STAMP"; then
-      echo "REGUA VERMELHA: nao consegui gravar FALHOU nem remover o carimbo $STAMP." >&2
-    fi
-  }
-  exit 1
+  } > "$STAMP"
+  exit 1
+fi
+
+_carimbo_lido=0
+if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
+  _carimbo_lido=1
 fi
 
 # O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
```

**B3. Volta a engolir o erro do `grep`.** O dublê devolve `2` e os modos candidata e `--viva` passam indevidamente com `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:84`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:97`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -36,11 +36,7 @@
 
 # O JUIZ DO CASO 1, numa funcao, porque o caso 4 precisa chama-lo sem banco nenhum.
 # Recebe a lista de `datname` por STDIN e imprime os PROIBIDOS, um por linha.
-_proibidos() {
-  local rc=0
-  grep -E '^(sombra|juliani_ref_.*)$' || rc=$?
-  [ "$rc" -eq 1 ] || return "$rc"
-}
+_proibidos() { grep -E '^(sombra|juliani_ref_.*)$' || true; }
 
 _espera_ensaio() {
   local esperado="$1" trecho="$2" rc=0 saida
```

**B4. Volta a escrever a lista no container.** O dublê recusa a abertura de `/tmp/nomes_selo.json` e cai o caso de coleta válida. A base com `docker cp` também cai nesse dublê. Em controles separados, retirar `2>/dev/null` da coleta ou imprimir `"$TMP/coleta"` no ramo de falha disparou a guarda contra nomes no log. `bin/tests/test_publicacao_sem_nome.sh:47`, `bin/tests/test_publicacao_sem_nome.sh:66`, `bin/tests/test_publicacao_sem_nome.sh:112`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -128,6 +128,7 @@
 import json
 from colaboradores.models import Colaborador
 ns = sorted({(c.nome or '').strip() for c in Colaborador.objects.all() if (c.nome or '').strip()})
+open('/tmp/nomes_selo.json', 'w', encoding='utf-8').write(json.dumps(ns, ensure_ascii=False))
 print('__SELO_PUBLICACAO_NOMES_INICIO__')
 print(json.dumps(ns, ensure_ascii=False))
 print('__SELO_PUBLICACAO_NOMES_FIM__')
```

_3876 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
