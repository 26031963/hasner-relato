# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 08:58** · publicado em **27/12/2026 08:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 08:58 · sessao a4deb30bfc8b · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 1 | commit b6cb061ea9cf3b9e42076d526674704383e72bed | proximo: segunda volta de correcao e RED | onde: app/templates/folha/gestao.html:56

## BLOQUEIOS

**B2 — Curado apenas nos exemplos. Ainda há divergência dos filtros e perda da busca.**

- Escolher início em 20/09 e fim em 10/09, mantendo o segundo campo focado. O servidor inverte as datas, mas o ouvinte preserva o valor do campo focado. A tela mostra 10/09–10/09, enquanto lista, barra e endereço usam 10/09–20/09. app/core/filtro.py:96; app/templates/folha/gestao.html:56–70.
- Buscar PESSOA → rede cai → formulário volta ao estado anterior → colar PESSOA novamente. O HTMX conserva o último valor enviado e pode suprimir o novo pedido pelo `changed`. app/templates/folha/gestao.html:75; app/templates/core/_filtro_campos.html:108; app/core/tests/vendor/htmx-1.9.10.min.js:1.
- RED: ampliar R16 com datas invertidas mantendo foco e repetição da mesma busca após falha. Cobrar campos, endereço, lista, barra e novo pedido. app/folha/tests/test_smoke_gestao_folha.py:729.

**B4 — Soma curada na classe, mas permanece divergência com o Fechamento.**

- Abrir `?f=bloqueado,entram`. Folha mostra Falta resolver 10, motivos somam 10, Fechamento mostra Bloqueados 13. A lista direta contém 13 pessoas. A própria prova estabelece essa diferença. app/folha/retrato_folha.py:954,1094; app/folha/views_gestao.py:67–83; app/folha/tests/test_gestao_folha.py:540–554.
- D4 preserva os números antigos, mas o Pronto do aval exige igualdade entre telas. Conciliar os dois requisitos para seleção múltipla. app/docs/CORTES.md:2212.
- RED: no R6, comparar os três números entre telas também nas combinações múltiplas. app/folha/tests/test_gestao_folha.py:540.

**B6 — Voltar/avançar ainda permite endereço e tela divergentes.**

- Empresa A → empresa B por HTMX → derrubar rede → voltar. O endereço muda para A, mas a restauração fora do cache falha e conserva o documento de B. A recuperação nova cobre pedidos da lista, não pedidos do histórico. app/templates/folha/gestao.html:7,39–55,72–78; app/core/tests/vendor/htmx-1.9.10.min.js:1.
- Duas restaurações consecutivas também podem chegar invertidas: a implementação do histórico não verifica qual venceu antes de instalar o documento. app/core/tests/vendor/htmx-1.9.10.min.js:1; app/templates/folha/gestao.html:30–32.
- RED: ampliar R15 com rede caída durante voltar e dois pedidos de histórico entregues em ordem inversa. Cobrar recorte completo e entrada correta do histórico. app/folha/tests/test_smoke_gestao_folha.py:529–535.

**B7 — Erro intermediário da apuração pode gerar TXT incompleto. Defeito herdado da porta mensal.**

- Carimbo verde, duas pessoas elegíveis com eventos. Uma lança exceção durante a apuração individual. O motor registra o erro e continua, omitindo essa pessoa da leitura. A porta classifica e monta somente os objetos devolvidos, podendo aprovar os restantes e registrar um TXT válido, porém incompleto. app/ponto/services/fechamento.py:657,1395,1586–1595,1631; app/folha/views.py:257–261,299–359; app/folha/export.py:832–854,930.
- RED: provocar exceção individual antes de publicar sua leitura, mantendo outra pessoa com eventos. Exigir ausência de exportação e de novas aprovações nas duas origens. app/folha/tests/test_gestao_txt.py:333,413.

## FILA

**F1 — FOLHA-GESTAO:** permanece a divergência entre empresa oculta aceita pela URL ou preferência e seletor de empresas visíveis. O atalho TXT respeita a visibilidade. app/folha/views_retrato.py:161–173; app/colaboradores/queries.py:78; app/folha/views_gestao.py:133.

## RESPOSTAS

**1. Bloqueios anteriores**
- B1: curado na classe. Guarda única por documento e trava no formulário. app/templates/folha/gestao.html:37–38,85–91.
- B2: curado nos exemplos, permanece aberto pelos percursos acima.
- B3: curado na classe dos quatro pedidos da lista, que compartilham alvo e tratamento do redirecionamento. app/templates/folha/gestao.html:42–49; app/templates/folha/_gestao_lista.html:16,29,58.
- B4: igualdade da soma curada na classe, com ressalva de igualdade entre telas descrita acima. app/folha/retrato_folha.py:1094–1096.
- B5: curado na classe das recusas por HE, ausência de eventos e layout. Aprovação acontece depois delas. app/folha/views.py:303–341.

**2. Aprovação e TXT.** Comparando x_3 com o código, classificação, crivo de aprovação e montagem são os mesmos. Os objetos de apuração chegam à montagem antes da aprovação nas duas versões. A ordem nova preserva os bytes por construção. app/folha/views.py:257–302,327–341; app/folha/export.py:804–854.
- Recusas normais anteriores à aprovação deixam mensais e exportações intactos. Carimbo ausente pode registrar pedido de medição e trilha do job, comportamento anterior. app/folha/views.py:215–229,303–326; app/folha/porta_export.py:1469–1474,1511.
- Exceção propagada durante aprovação ou registro desfaz a transação. Falha engolida pela auditoria pode deixar arquivo e aprovação sem a respectiva trilha. app/folha/views.py:166,235,333–359; app/core/auditoria.py:17–25; app/core/observ.py:104–154.
- Reenvio aceito gera histórico próprio, conforme regra anterior. Para Exportar, a mudança material é deixar de aprovar nas recusas tardias. app/folha/models.py:204–218; app/folha/views.py:303–381.

**3. Tela.** Empresa, praça, posto e escala recebem opções atualizadas. Motivo, pessoa e página usam endereço canônico. Na troca normal, barra e atalho acompanham a resposta. Permanecem B2 e B6. app/folha/views_gestao.py:61–119,162–186; app/templates/folha/_gestao_parcial.html:1–8.
- Durante a digitação, os 300 ms de espera mantêm o recorte anterior visível. A preservação do campo tem os defeitos de B2. app/templates/core/_filtro_campos.html:105–109; app/templates/folha/gestao.html:56–75.

**4. Ouvintes.** Os novos ouvintes são delimitados pelos alvos da Folha, pelo endereço ou pela origem do formulário. Nenhuma interferência direta nas outras gavetas identificada. A guarda impede duplicação após restauração. app/templates/folha/gestao.html:37–85; app/templates/folha/_gestao_historico.html:5; app/templates/folha/_rescisao_drawer.html:5.

**5. Números.** Com seleção simples, os leitores compartilham universo, período e recorte. Com seleção múltipla, a divergência de B4 permanece; os outros baldes ativos continuam contando a união. app/folha/views_retrato.py:222–239; app/folha/retrato_folha.py:751–778,954,1094.

**6. Testes.** R8 cobra ouvinte único, POST único e registro único. R16 cobra a corrida específica e as recusas; R17 cobra navegação inteira ao login. R6/R7 comparam mensais e auditoria após recusas. D6 cobra novo GET da volta. app/folha/tests/test_smoke_gestao_folha.py:1090,1297–1308,729,808; app/folha/tests/test_gestao_txt.py:442–467,498–513.
- Podem escapar a retirada da guarda contra resposta atrasada, pois o transporte descarta respostas canceladas, e a retirada do tratamento de login durante restauração do histórico. app/folha/tests/test_smoke_gestao_folha.py:169,780,808–846; app/templates/folha/gestao.html:45,51–55.

**7. Proibido.** Pelo diff fornecido, motor, ponto, menu e templates antigos ficam fora. A porta compartilhada muda a ordem da aprovação, autorizada por D5. Não identifiquei segundo juiz. app/folha/views.py:299–341; app/folha/views_gestao.py:143–181; app/folha/retrato_folha.py:1094.
- RELATO registra a contagem de uso e suas limitações, além do contrato B submetido ao Ronald. Fontes primárias [nao verificado]. app/docs/RELATO.md:117,23963,23967.

**8. Regressões.** A sincronização nova introduz os problemas de datas e repetição da busca de B2. B6 e B7 permanecem no caminho da obra. app/templates/folha/gestao.html:56–78; app/folha/views.py:257–302.

## NÃO VERIFICADO

Execução dos REDs e mutantes desta volta, suíte do comboio, navegador real, desempenho comparativo, bytes efetivos nas duas origens, números e impacto em produção, fontes primárias dos registros e confirmação independente do hash [nao verificado]. [nao verificado]

## 27/12 08:58 · sessao e28be2b6d74a · SMOKE-NAVEGADOR-NAO-FECHA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | commit 10ad165acee9cc8033b21ea0903975cb26310e76 | proximo: corrigir os bloqueios e certificar os novos REDs | onde: app/core/tests/smoke_feriado_chromium.js:75

## Bloqueios

### B2 — Selo corrigido para os exemplos, ainda aberto para a classe

O selo passou a reconhecer o helper, seus apelidos, comandos em variável e lançamentos sem `--dump-dom`. Os respectivos mutantes caíram. `app/core/tests/test_selo_smoke_processo.py:2558–2577`; `x_7_provas.txt:14–16`.

Ainda escapam construções equivalentes:

- `executa_com_prazo([shutil.which('chromium'), '--dump-dom'], ...)`.
- `executa_com_prazo([chromium()] + argumentos, ...)`.
- `executa_com_prazo(['node', 'outro_driver.js', chromium()], ...)`, mesmo que o outro driver abra Chromium diretamente.

O ճանաչcimento do executável contempla somente lista ou tupla, constante textual e chamada resolvida ao helper `chromium`. `app/core/tests/test_selo_smoke_processo.py:472–492,1358–1367`.

Há também possibilidade de falso positivo para um executável de teste cujo nome seja literalmente `chromium`, porque a classificação olha o nome do arquivo. Acusação indevida concreta na cópia [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:485–488`.

**Bloqueia:** ainda se consegue reintroduzir a porta antiga usando construções ordinárias de Python.

**Menor correção:** reaproveitar o resolvedor de comandos do selo e acrescentar REDs para essas formas, preservando as contraprovas dos drivers legítimos.

### B3 — A leitura final ainda pode perder o documento ou seu sinal

O caso de documento novo com nó pendente foi corrigido. Os dois novos casos exigem `FINAL`. `app/core/tests/test_smoke_veredito_encerra.py:230–241`.

Restam quatro caminhos:

1. **Documento carregando sem nó:** depois de um `OK`, a página navega. A leitura encontra o novo documento antes de o nó existir. `pendente` vale falso porque depende de `!!no`. Publica `None` imediatamente. `app/core/tests/smoke_feriado_chromium.js:75–88,327–332`.
2. **Desaparecimento definitivo do nó:** a primeira leitura encontra o nó pendente e consome `ultima.pronto`. A página depois remove o nó. O observador nunca sinaliza ausência. A porta espera até o prazo externo, embora a navegação sem nó seja um resultado legítimo. `app/core/tests/smoke_feriado_chromium.js:77–86,337–342`; `app/core/tests/test_smoke_veredito_encerra.py:223–228`.
3. **Documento trocado durante a leitura:** o resultado de `Runtime.evaluate` não é validado contra o documento ou contexto corrente antes da publicação. Uma mudança de documento entre a avaliação e o consumo da resposta pode entregar o resultado anterior. `app/core/tests/smoke_feriado_chromium.js:79–88,175–185,216–228`.
4. **Perda do binding principal:** se `executionContextCreated` chegar antes da identificação do frame principal, o contexto não será registrado e o binding válido será descartado. A ocorrência dessa ordem no Chromium real permanece [nao verificado]. O dublê sempre entrega `frameNavigated` primeiro. `app/core/tests/smoke_feriado_chromium.js:216–238`; `app/core/tests/test_smoke_veredito_encerra.py:63–73`.

O R11 também pode passar sem o filtro, pois o documento principal já publicou `OK` antes da chamada indevida do iframe e a leitura final consulta o documento principal. `app/core/tests/test_smoke_veredito_encerra.py:89–115,243–250`. Queda desse mutante [nao verificado].

**Regressão adicional desta volta:** depois de uma leitura pendente, `observou` reduz a próxima observação a zero. O documento novo concluído perde sua janela de observação. `app/core/tests/smoke_feriado_chromium.js:77–86,129–133`.

**Bloqueia:** conclusão prematura, perda do sinal e possibilidade de devolução do documento errado.

**Menor correção:** controlar a identidade do documento e do contexto, concluir ausência somente após o carregamento e assegurar a observação do documento que efetivamente concluiu.

### B4 — Pedido necessário continua podendo ficar verde [nao verificado]

O motivo apresentado para mandar B4 à fila explica sua anterioridade à volta, mas sua existência anterior à obra permanece [nao verificado].

A garantia contratual continua incompleta:

- No modo DOM, `Network.enable` depende de `urlRecarga`, que a porta comum envia vazio. Uma página que publica e deixa um pedido necessário pendente pode concluir normalmente. `app/core/tests/smoke_feriado_chromium.js:129–133,309–315`; `app/core/tests/test_smoke_chromium.py:174–183`.
- O R7 retém a resposta CDP de `Page.navigate`. `app/core/tests/test_smoke_veredito_encerra.py:137–140,219–221`.
- Um erro HTTP na busca de pauta vira lista vazia, que o teste negativo aceita. `app/templates/core/_copiloto.html:513–525`; `app/pautas/tests/test_smoke_clique_pauta_escrever.py:87–108,185–189`.
- A falha da carga de pautas pode satisfazer a ausência do botão Cancelar. `app/templates/core/_copiloto.html:360–364`; `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77–86,160–165`.
- A resposta artificial de `/hora/` continua independente do método HTTP. `app/core/tests/test_smoke_chromium.py:111–125`.

**Bloqueia:** promessa expressa de x_1, seção CONTINUA VERMELHO. Ser preexistente não comprova o cumprimento dessa promessa.

**Menor correção:** identificar pedidos necessários e cobrar sua conclusão, com RED de fetch pendente e de resposta HTTP malsucedida acompanhada de veredito positivo.

### B5 — A observação foi recuperada parcialmente

O envio tardio de 100 ms após Cancelar e a atualização da lista de pautas ganharam provas específicas. Os mutantes correspondentes caíram. `app/core/tests/test_smoke_clique_excluir_feriado.py:90–95`; `app/pautas/tests/test_smoke_clique_pauta_lida.py:145–175`; `x_7_provas.txt:7–9`.

Entretanto, 500 ms ainda permitem escapar a envios que o orçamento anterior de 4 s poderia capturar. O novo teste da folga exige expressamente que o envio de 1.500 ms fique fora do resultado. `app/escala/tests/test_smoke_clique_folga_calendario.py:408–421`. A execução desse contraexemplo em outras telas permanece [nao verificado].

#### Censo dos cinco sítios que conservaram observação zero

| Arquivo e linha | O que a leitura confirma |
|---|---|
| `app/core/tests/test_smoke_clique_comunicado_confirmar.py:71,133–147` | Cobra o POST correto e a ciência somente do primeiro aviso, mediante reenvio do POST capturado. Um segundo POST tardio diferente pode escapar. |
| `app/core/tests/test_smoke_clique_grupo_salvar.py:47–65,84,137–148` | POST positivo. Cobra membros enviados e preservados. |
| `app/core/tests/test_smoke_clique_sindicato_p5h.py:57–73,86,151–163` | POST positivo, checkbox preservado e trilha sem alteração. |
| `app/core/tests/test_selo_popover_acao.py:145–163,176–192` | Medição geométrica após `toggle`. |
| `app/core/tests/test_smoke_retratar_1366.py:55–85,100,166–181` | Geometria, ações, limites e scroll. |

#### Censo dos 23 sítios que passaram a usar 500 ms

**Escritores que continuam atualizando o próprio veredito ao capturar envio:**

| Arquivo e linha | Escrita / observação |
|---|---|
| `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:50,83` | Submit |
| `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:51,76` | Submit |
| `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:52,73` | Submit |
| `app/core/tests/test_smoke_clique_comunicado_criar.py:46,70` | Submit |
| `app/core/tests/test_smoke_clique_comunicado_encerrar.py:46,71` | Submit |
| `app/core/tests/test_smoke_clique_console_sininho.py:47,74` | Submit |
| `app/core/tests/test_smoke_clique_criar_setor_ad.py:48,75` | Fetch |
| `app/core/tests/test_smoke_clique_criar_usuario_ad.py:48,76` | Fetch |
| `app/core/tests/test_smoke_clique_excluir_feriado.py:49,82` | Submit |
| `app/core/tests/test_smoke_clique_feriado_form.py:49,74` | Submit |
| `app/core/tests/test_smoke_clique_ficha_setor_acao.py:61,96` | Fetch |
| `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:59,96` | Fetch |
| `app/core/tests/test_smoke_clique_grupo_criar.py:49,77` | Submit |
| `app/core/tests/test_smoke_clique_quadro_setores_api.py:56,88` | Fetch |
| `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:49,70` | Fetch |
| `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:52,105` | Fetch |

Esses escritores permitem detectar o envio capturado dentro da observação. A cobertura permanece limitada aos eventos e rotas interceptados nas linhas indicadas.

**Os sete escritores que receberam republicação:**

- Cancelar, Feita e Escrever republicam a lista de envios. Lida republica a lista junto ao rótulo. `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:51,72`; `app/pautas/tests/test_smoke_clique_pauta_feita.py:52,74`; `app/pautas/tests/test_smoke_clique_pauta_escrever.py:54,76`; `app/pautas/tests/test_smoke_clique_pauta_lida.py:60,108`.
- IA republica envios, mas conserva fotografias anteriores de `bolhas`, `durante` e `depois`. `app/core/tests/test_smoke_clique_ia_perguntar.py:63,95–100,131–144`.
- Tela do colaborador republica cargas do formulário e pedidos de onboarding. Alguns estados de interface continuam fotografados. `app/core/tests/test_tela_do_colab_navegador_chromium.py:132–135,173–183,238,293,353`.
- Volta ao contexto republica no evento `formdata`. `app/core/tests/test_volta_ao_contexto_chromium.py:54–66`.

#### Os 500 ms cobrem o maior atraso?

A afirmação de 250 ms como maior atraso está incorreta para o conjunto das telas.

- Busca de pauta tem 250 ms. `app/templates/core/_copiloto.html:530`.
- Filtro universal tem 300 ms. `app/templates/core/_filtro_campos.html:109`.
- Wizard tem debounce de 350 ms e preview inicial agendado após 200 + 350 = 550 ms. A sonda aguarda um preview explicitamente, portanto a soma não derruba por si só esse teste. `app/templates/escala/wizard_tipo_escala.html:471–487`; `app/escala/tests/test_smoke_clique_wizard_preview.py:64–71`.
- Os 1.500 ms de onboarding agendam navegação, com temporizador substituído pela sonda. `app/templates/core/onboarding.html:332`; `app/core/tests/test_tela_do_colab_navegador_chromium.py:362–387`.

Que 500 ms constituam um limite seguro para todos os envios relevantes [nao verificado].

**Bloqueia:** permanece demonstrável a redução da capacidade de observar ações indevidas, especialmente nos testes de escala abaixo. [nao verificado]

**Menor correção:** preservar a janela onde a asserção precisa detectar ausência ou último envio e plantar mutantes atrasados além de 500 ms.

### B7 — Identidade dos erros continua parcial

O agrupamento agora exige todos os trechos no mesmo erro. O mutante que aceita um único trecho caiu. `app/core/tests/test_smoke_chromium.py:187–196,211–214`; `x_7_provas.txt:12`.

Ainda escapam:

- Supervisores e Gaveta continuam declarando mensagens sem endereço ou localização exata. `app/core/tests/test_smoke_supervisao_campo.py:481–483,541`.
- Na perda da resposta da troca, somente o terceiro erro recebeu a rota. Os eventos HTMX anteriores continuam aceitando ocorrências de outra origem. `app/core/tests/test_smoke_resolver_portas.py:1215–1218`.
- Até o terceiro erro aceita a rota por substring. Uma rota errada que contenha a esperada satisfaz a comparação. `app/core/tests/test_smoke_chromium.py:194–196`.

**Bloqueia:** permanece a substituição do erro esperado por outro erro que contenha os mesmos trechos.

**Menor correção:** conferir origem, mensagem e localização individualmente, vinculando os três erros da troca ao pedido esperado.

## Pontos fechados e conferência da escala

### B1 — As três portas foram migradas

A migração está fechada para as três portas identificadas. O122, Folga e Wizard usam a porta comum. `app/escala/tests/test_o122_etapa2_clique.py:185–188`; `app/escala/tests/test_smoke_clique_folga_calendario.py:203–215`; `app/escala/tests/test_smoke_clique_wizard_preview.py:131–132`.

A fiscalização da classe de lançamentos ainda tem a brecha B2.

**Asserções dos três testes de escala, comparadas ao diff fornecido:** [nao verificado]

| Teste | Resultado | [nao verificado]
|---|---|
| O122 | Conserva as seis comparações de grupos, pessoas, recarga, pedidos e ausência de painel. A lista de pedidos do cenário `antes-do-settle` continua fotografada, e a observação zero deixa de capturar pedido inesperado posterior ao registro. `app/escala/tests/test_o122_etapa2_clique.py:57–65,106,128,187,194–228`. |
| Folga | Conserva POST, primeiro modal, segundo modal, grades visíveis, repetição, cancelamento, validação, persistência e modo semana/dia. Nos positivos com observação zero, o último POST pode ser lido antes de outro envio tardio. Nos negativos, a janela foi reduzida. `app/escala/tests/test_smoke_clique_folga_calendario.py:62–97,215–219,270–302,314–406,423–441`. |
| Wizard | Conserva rota, cabeçalho HTMX, folga de quarta, ausência de folga, apelido, banco e horários/pausa. A expressão `posts[-1]` passa a selecionar o primeiro preview que encerra a sonda, podendo perder um preview posterior. Isso afrouxa todas as comparações dependentes desse último POST. `app/escala/tests/test_smoke_clique_wizard_preview.py:61–71,132,179–183,192–239`. |

Nenhuma remoção textual de asserção de negócio foi identificada no x_4 desses três arquivos. As perdas são temporais, enquadradas em B5.

### B8 — Resposta retida encobrindo falha do navegador

**Fechado para a classe da inversão identificada.** `resultado.result()` agora precede a asserção sobre respostas retidas. `app/core/tests/navegador_com_portas.py:177–179`.

O teste específico ganhou prova e o mutante caiu. `app/core/tests/test_smoke_resolver_portas.py:94–99`; `x_7_provas.txt:13`.

## Conferência do encerramento e regressões

- **Espera indefinida:** a espera por sinal ou resposta CDP continua limitada externamente. O driver DOM isolado não possui relógio próprio de término. `app/core/tests/smoke_feriado_chromium.js:349–355`; `app/core/tests/smoke_processo.py:54–77`.
- **Publicação dupla:** a guarda `encerrando` é colocada antes da publicação e da rejeição dos comandos pendentes. `app/core/tests/smoke_feriado_chromium.js:55–69`. Não identifiquei caminho de dupla publicação no driver.
- **Documento errado e sinal perdido:** permanecem os caminhos de B3.
- **Processo prematuramente encerrado ou saída inválida:** continuam derrubando a porta. `app/core/tests/smoke_feriado_chromium.js:166–169`; `app/core/tests/test_smoke_chromium.py:178–183`.
- **Resultado de execução anterior:** perfil temporário, lançamento e stdout continuam próprios por chamada. `app/core/tests/test_smoke_chromium.py:169–177`.
- **Regressão desta volta:** perda da janela depois da primeira leitura pendente e dependência nova da ordem dos eventos de contexto principal, conforme B3.

## Fila

### B6 — Desenho intermediário da lista

O motivo é verdadeiro quanto ao desenho atual. `desenhar` limpa e constrói a lista sincronamente dentro da mesma chamada, após a resposta. `app/templates/core/_copiloto.html:361–364,478–495`.

Cancelar e Feita ainda encerram o observador na primeira mutação. A vulnerabilidade concreta atual é a mensagem de falha aceita por Cancelar, já abrangida por B4. `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77–86`; `app/pautas/tests/test_smoke_clique_pauta_feita.py:79–90`.

**Destino:** teste de conclusão da carga e identidade da pauta. Regressão adicional demonstrada [nao verificado]. [nao verificado]

### B8 — Lançamento tardio

É verdadeiro que o helper pode devolver o prazo com a construção ainda bloqueada. A thread daemon permanece responsável pelo lançamento e recolhimento eventual. `app/core/tests/smoke_processo.py:23–34,130–148`; `app/core/tests/test_smoke_feriado_chromium_encerramento.py:25–54`.

O perfil temporário pode ser removido antes de o construtor terminar. `app/core/tests/test_smoke_chromium.py:169–177`. Processo sobrevivente, perfil efetivamente recriado ou regressão frente à árvore anterior à obra [nao verificado].

**Destino:** dono do helper de processos. Vincular a duração do perfil ao lançamento tardio e provar o recolhimento.

### F1 — Prazos curtos

Continuam as esperas internas de confirmação, tipo de ausência e Supervisores. `app/core/tests/test_smoke_clique_excluir_feriado.py:61–68`; `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:63–65`; `app/core/tests/test_smoke_supervisao_campo.py:46–52`.

**Destino:** construtores respectivos.

### F2 — JavaScript fora do selo

Permanece explicitamente fora do censo, que seleciona arquivos Python. `app/core/tests/test_selo_smoke_processo.py:1–2,1472–1482`.

**Destino:** ampliar o selo para JavaScript.

### F3 — Troca de plantão

Ainda falta a prova de respostas invertidas e acessibilidade registrada na primeira leitura. `app/ponto/tests/test_o10d_troca_no_navegador.py:121–137`; `app/ponto/views_troca_de_plantao.py:98–100`.

**Destino:** bateria da troca.

### F4 — Comentários antigos

Persistem referências ao orçamento virtual. `app/core/tests/test_hx_nao_se_captura_no_load.py:126`; `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:353`.

**Destino:** manutenção dos testes. [nao verificado]

### F5 — Limite da certificação e declarações de x_3

O x_3 excede o que o código confirma nos seguintes pontos:

- D-1, maior atraso de 250 ms, conforme B5.
- D-4, condição compartilhada de conclusão, devido à ausência de nó durante carregamento, conforme B3.
- D-6, identidade dos erros, conforme B7.
- E-4, observação reservada aos cenários de ausência de envio, devido ao Wizard e à seleção temporal do último POST, conforme B5.
- E-5, resolução de comandos e apelidos, restrita às formas enumeradas em B2.

O dado fornecido registra cinco grupos de testes verdes e 14 execuções de mutantes com quedas. `x_7_provas.txt:2–20`. A suíte inteira está expressamente reservada ao comboio. `x_7_provas.txt:21–22`. [nao verificado]

**Destino:** Code, após o conserto. Os riscos para a suíte são perda de binding, expiração após documento pendente e leituras antecipadas descritas em B3 e B5. Resultado integral, medida_pista, ganho líquido, identidade Git da cópia e execução dos novos contraexemplos [nao verificado]. [nao verificado]

## 27/12 08:58 · sessao a0c4593b2563 · PAINEL-APROVA-COM-CONFIRMACAO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/ponto/views.py:2805

### Decisões

- **D-1.** Painel e Resolver enviam o motivo exibido. A porta exige igualdade com o motivo relido sob trava. `app/templates/ponto/partials/painel_ausencia.html:327`, `app/chamados/services/resolver_caso.py:187`, `app/ponto/views.py:2804-2807`.
- **D-2.** `motivo_aprovacao_intervalo` reúne os motivos distintos da raiz e das filhas abertas com documento próprio. Preserva a confirmação individual quando o POST aponta diretamente para uma filha sem documento. `app/ponto/services/ausencia.py:964-968`.
- **D-3.** A trilha registra o motivo efetivamente confirmado. O campo `descricao` é `TextField`, comportando o texto integral. `app/ponto/views.py:2829-2832`, `app/core/models.py:299`.
- **D-4.** O painel consulta o motivo somente quando existe possibilidade de aprovação e permissão de decisão. `app/ponto/views.py:2100`.
- **D-5.** O formulário exige que a raiz também esteja aguardando decisão. `app/templates/ponto/partials/painel_ausencia.html:320-322`.

### RED previsto na BASE

| Caso | Asserção que deve cair |
|---|---|
| Painel, motivo trocado | Recusa com motivo atual. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:114` |
| Resolver, motivo trocado | Retorno `('erro', motivo)`. `app/chamados/tests/test_resolver_decide.py:817` |
| Confirmação dos dois motivos | Campo igual ao motivo exibido. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:81` |
| Filha com documento próprio | Recusa com os motivos do intervalo. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:131` |
| Filha com documento próprio na Resolver | Aviso igual ao motivo da filha. `app/chamados/tests/test_resolver_decide.py:827` |
| Documento chega antes do clique | Ausência de trilha de confirmação. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:119` |
| Confirmação legada `1` | Recusa no segundo subcaso. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:129-131` |
| Leitor sem decisão | `gate.assert_not_called()`. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:150` |
| Raiz sem possibilidade de aprovação | Ausência do formulário. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:148` |

### Defeitos a plantar

Cada mutação abaixo é independente.

| Defeito e local | Trecho atual | Substituir por | Asserção que deve derrubar |
|---|---|---|---|
| M1 — Aceitar motivo diferente. `app/ponto/views.py:2805` | `request.POST.get('confirmar_desconto') == motivo` | `bool(request.POST.get('confirmar_desconto'))` | Painel:114,131 e Resolver:817 |
| M2 — Campo legado no painel. `app/templates/ponto/partials/painel_ausencia.html:327` | `value="{{ aviso_aprovacao }}"` | `value="1"` | Painel:80 |
| M3 — Campo legado na Resolver. `app/chamados/services/resolver_caso.py:187` | `{'confirmar_desconto': msg}` | `{'confirmar_desconto': '1'}` | Resolver:796 |
| M4 — Ignorar filhas com documento. `app/ponto/services/ausencia.py:967` | `linhas.extend(raiz.dias_relacionados.filter(status__in=ABERTAS, documento__isnull=False).exclude(documento='').order_by('pk'))` | `linhas.extend([])` | Painel:131 e Resolver:827 |
| M5 — Considerar somente o primeiro motivo. `app/ponto/services/ausencia.py:968` | `return ' '.join(dict.fromkeys(msg for _, msg in map(gate_aprovacao_ausencia, linhas) if msg))` | `return next((msg for _, msg in map(gate_aprovacao_ausencia, linhas) if msg), '')` | Painel:131 |
| M6 — Trilha falsa. `app/ponto/views.py:2832` | `f'Confirmado pelo DP: {motivo}'` | `'Aprovada como %s APESAR do anexo (confirmado pelo DP)' % a.tipo` | Painel:85 |
| M7 — Trilha quando a aprovação se tornou direta. `app/ponto/views.py:2829` | `if confirmado:` | `if request.POST.get('confirmar_desconto'):` | Painel:119 |
| M8 — Consulta incondicional. `app/ponto/views.py:2100` | `motivo_aprovacao_intervalo(raiz) if a.pode_aprovar and raiz.pode_aprovar and pode_decidir_ausencias(request.user) else ''` | `motivo_aprovacao_intervalo(raiz)` | Painel:150 |
| M9 — Botão somente pelo estado da filha. `app/templates/ponto/partials/painel_ausencia.html:322` | `{% if a.pode_aprovar and raiz.pode_aprovar %}` | `{% if a.pode_aprovar %}` | Painel:148 |

Referências da última coluna:

- **Painel** — `app/ponto/tests/test_painel_aprova_com_confirmacao.py`.
- **Resolver** — `app/chamados/tests/test_resolver_decide.py`.

### Conferência

- Os testes existentes passaram a enviar o motivo da porta. No C13, o alvo recebeu documento próprio para exercitar uma confirmação real, mantendo as verificações de estado, push, FCM e auditoria. `app/ponto/tests/test_lost_update_ausencia_c13.py:44-83`, `app/ponto/tests/test_lost_update_ausencia_c15.py:36,101`, `app/ponto/tests/test_lost_update_ausencia_c16.py:76`, `app/core/tests/test_painel_campo.py:352`.
- A aprovação em lote conserva a chamada sem confirmação. `app/ponto/views.py:2390-2391`.

**Diff medido**

| Grupo | Adições | Remoções | Total | Teto |
|---|---:|---:|---:|---:|
| Produção | 20 | 15 | 35 | 35 |
| Testes | 119 | 11 | 130 | 130 | [nao verificado]
| Total | 139 | 26 | 165 | 165 |

`git diff --check` e análise AST dos nove arquivos Python concluídos. HEAD permanece na BASE `b359bf3d0916ec4f68d46ba99cccf978e8795110`.

**[nao verificado]** RED executado na BASE, execução dos mutantes, suíte, comportamento em produção e contagem SQL. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/ponto/services/ausencia.py:964, testemunha=gate_aprovacao_ausencia, RED=app/ponto/tests/test_painel_aprova_com_confirmacao.py:96 e app/chamados/tests/test_resolver_decide.py:806, quem-mais-le=painel/Resolver/porta individual, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:57 · sessao 13f01899a7af · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 8afd8c763f1b8c265ec69b42cdf86f8d715abfd9 | proximo: devolver ao Ronald, teto de voltas atingido | onde: app/templates/colaboradores/partials/_gaveta_posto_script.html:146

## BLOQUEIOS

**B5 — O Histórico ainda pode atravessar uma gravação. Mesma classe de B4.**

- Abra um posto pela Gestão de campo, troque seu supervisor e retenha o POST antes do commit. Feche a gaveta, abra o Histórico e deixe o POST concluir. O Histórico permanece com a contagem de atividades anterior à gravação. [nao verificado]
- A gravação da gaveta trava somente seu botão. Ao terminar, dispara `postos:mudaram`, que substitui exclusivamente a unidade da página. `app/templates/colaboradores/partials/_gaveta_posto_script.html:146-167,215-265`, `app/templates/core/partials/_supervisores_script.html:495-501`.
- A atividade gravada pertence ao Histórico. `app/core/atos_de_gestao.py:365,621-633`.
- RED: ampliar `test_historico_espera_a_gravacao_e_a_releitura_mesmo_quando_falha` para exigir o mesmo comportamento durante uma gravação originada na gaveta. `app/core/tests/test_smoke_supervisao_campo.py:792`.

**B6 — A busca pendente da gaveta pode executar sobre o Histórico.**

- Abra um posto, entre em Adicionar, digite na busca, feche a gaveta e abra Histórico antes dos 250 ms. O temporizador sobrevive e `buscar()` tenta executar `querySelector` sobre uma raiz nula.
- O fechamento não cancela o temporizador. A abertura do Histórico substitui imediatamente o corpo da gaveta. `app/templates/colaboradores/partials/_gaveta_posto_script.html:70-74,262-265,291-295`, `app/templates/core/_drawer_generico.html:23-24`.
- RED: ampliar `test_a_pressa_nao_troca_a_lista_nem_a_gaveta_e_grava_uma_vez` com essa sequência, exigindo zero erros no console. `app/core/tests/test_smoke_gaveta_do_posto.py:276`.

## FILA

- **F2 residual — Cadastro de usuários/RBAC.** O perfil legado `dp_rh` pode descrever uma conta staff sem permissões efetivas. `app/colaboradores/mixins.py:169-172,315-325`.

## RESPOSTAS

**1.** B3 está curado na classe dos controladores da unidade. B4 está curado para gravações iniciadas pelos quadros, mas permanece em B5. O botão antigo pode ainda sobreviver no corpo da gaveta recolhida, conforme a questão 4. `app/templates/core/painel_campo.html:15-29`, `app/templates/core/partials/_supervisores_script.html:161-220`, `app/templates/core/_drawer_generico.html:88-93`.

**2.** Fora da unidade ficam título, Voltar, aviso, Desfazer, controladores e abertura inicial do Histórico. Os primeiros dependem do endereço; aviso e Desfazer acompanham o resultado da gravação; a abertura inicial executa uma vez. O conteúdo efetivo da gaveta, incluindo título, lista, detalhe, filtros e PDF, pode envelhecer em B5. `app/templates/core/painel_campo.html:7-29`, `app/templates/core/partials/_supervisores_script.html:140-148,190-195`, `app/templates/core/partials/_painel_campo_dia.html:2-12`.
- Casca web: navegação, badges de chamados e pautas, IA, conta, rodapé, diálogos e mensagens. Casca app: mensagens, rodapé, diálogos e gaveta. Os badges e menus podem envelhecer por alterações externas; efeito específico das gravações de campo sobre eles [nao verificado]. `app/templates/base.html:113-332,338-418`, `app/templates/base_app.html:89-155`.

**3.** Escolha válida, lado, praça, Com gente, marcações válidas, destino, praças abertas, buscas, criação e quatro rolagens internas são restaurados. Foco e seleção de texto também, quando o controle continua disponível. `app/templates/core/partials/_supervisores_script.html:223-309`.
- Perdem-se a troca de conta ainda sem confirmação, a criação cuja conta deixou de estar livre e a escolha cujo supervisor desapareceu. Essas perdas já ocorriam na substituição regional anterior. A busca pendente é reiniciada. O arrasto mantém referências aos nós antigos, sem restauração explícita; comportamento do gesto real [nao verificado]. `app/templates/core/partials/_supervisores_script.html:234-266,441-492`, `app/core/tests/test_smoke_supervisao_campo.py:1020-1027`, anexo x_5.

**4.** A unidade tem `display:contents`, recebe `inert` e contém barra e quadros. O teste cobra ancestral inerte e impedimento de clique por `elementFromPoint` nas duas cascas. Teclado real e leitor de tela [nao verificado]. `app/templates/core/partials/_supervisores_quadros.html:7`, `app/core/tests/test_smoke_supervisao_campo.py:792-881`.
- Aviso permanece acessível e Desfazer reaparece quando há ato. A gaveta recolhida conserva seus controles no DOM, apenas deslocados por `transform`. Sua indisponibilidade pelo teclado durante a gravação [nao verificado]. `app/templates/core/partials/_supervisores_script.html:140-148,163-195`, `app/templates/core/_drawer_generico.html:88-93`.

**5.** O `finally` libera a unidade após sucesso, recusa, sessão expirada, erro HTTP, prazo vencido e resposta sem unidade. Leituras sobrepostas compartilham a promessa resolvida ou recusada pela última resposta. Cada pedido tem prazo de 60 segundos. Não identifiquei caminho permanente de bloqueio nessas condições. `app/templates/core/partials/_supervisores_script.html:150-220`.

**6.** O script carregado sem permissão registra funções e ouvintes, sem consultar dados na inicialização. A porta da gaveta continua exigindo `ver_postos` e `ver_cadastro`. A outra inclusão é o cadastro de Postos, cujo ramo de atualização por células permanece. `app/templates/colaboradores/partials/_gaveta_posto_script.html:6-37,240-303`, `app/colaboradores/views.py:707-713`, `app/templates/colaboradores/postos.html:61`. Console inicial real [nao verificado].

**7.** Clique, mudança, digitação, teclado e arrasto dos quadros são delegados à unidade. Desfazer tem ouvinte próprio; `postos:mudaram` permanece no documento. Gaveta e Histórico conservam seus próprios controladores. Nenhum leitor externo removido foi encontrado. `app/templates/core/partials/_supervisores_script.html:359-519`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:262-303`, `app/templates/core/partials/_painel_campo_historico.html:2-14`.

**8.** `data-regiao` saiu; `data-molde-postos` alimenta repartição e Exclusão; `data-lista` identifica rolagens e busca de pessoas; `data-barra-campo` identifica o foco; `data-postos` identifica as duas listas; `data-total-postos` governa a disponibilidade do destino. Todos os leitores encontrados acompanharam. `app/templates/core/partials/_supervisores_script.html:22,65,117,125,230-283,327,347,366,445-460`.
- Os leitores de teste acompanham os novos marcadores. Busca e contadores de Postos usam atributos do molde; exportação do Histórico usa sua própria leitura. `app/core/tests/test_smoke_supervisao_campo.py:63-67,667,901,1090-1099`, `app/core/tests/test_painel_campo_postos.py:154-169`, `app/core/views_painel_campo.py:167`.

**9.** As conclusões do laudo anterior sobre perfil e permissão permanecem. A elegibilidade continua derivada de `contas_de_gestao`, a autorização de `tem_acao` e o perfil apresentado da leitura compartilhada de competências. `app/colaboradores/services/estrutura.py:328-367`, `app/colaboradores/mixins.py:110-172,315-325`, `app/core/views_supervisao_campo.py:52-65`.

**10.** `data-conta` ainda tem dois usos: PK da conta na linha do supervisor e marcador do texto da conta no detalhe do Histórico. Os leitores estão restritos aos respectivos componentes. `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_painel_campo_dia.html:11`, `app/core/tests/test_smoke_painel_campo.py:94-97`.
- Os demais escritores são os templates de quadros, linha e molde; o navegador escreve seleção, filtros, marcações, destino e identificador do ato. Seus leitores compartilham os respectivos significados. `app/templates/core/partials/_supervisores_quadros.html:21-86`, `app/templates/core/partials/_supervisores_script.html:29-148,223-309,340-460`.

**11.** Os testes de substituição, foco, rolagem positiva, destino e colisão de atributos fazem afirmações concretas. Faltam os adversariais B5/B6. O comparador de HTML exclui toda a casca, a gaveta, o aviso e a abertura inicial do Histórico, pois acessa somente `main` e usa `aba=supervisores`. `app/core/tests/test_smoke_supervisao_campo.py:927-1099`, `app/core/tests/test_painel_campo_postos.py:23-63,199-225`.
- **x_11:** afrouxou a medição direta do endereço antigo do Histórico, passando de geometria para presença da classe. A regra de produção permanece, com a mesma classe, template e CSS. O caso inteiro mede ausência de rolagem horizontal com Histórico aberto nas duas larguras e cascas. `app/core/tests/test_largura_cheia_campo_resolver.py:45-81`, `app/templates/core/painel_campo.html:6`, `app/static/css/hasner-ponto.css:292-293`, `app/core/tests/test_smoke_supervisao_campo.py:758-790`.

**12.** Sim. A trava permanece até o encerramento da transação externa. Os três chamadores estão protegidos por `atomic`: `_executar_supervisao`, `desligar_conta` e `_excluir` pela porta `gravar`. Uma falha SQL propaga e provoca rollback; a recusa de negócio conserva a resposta 409. O teste novo exige expressamente a duração da trava e `savepoint=False`. `app/colaboradores/services/estrutura.py:192,219,369-388,437-450`, `app/core/views_supervisao_campo.py:235,257-261`, `app/colaboradores/tests/test_ligacao_conta.py:248-271`.

**13.** B5, **sim**. B1 dizia que “a releitura conserva o seletor antigo”; B4, que o supervisor “permanece ausente do Histórico aberto”. B5 reproduz a mesma fronteira incompleta por outra porta de gravação. `x_3b_decisao_do_laco.md:5-6`, `x_3_o_laudo_anterior.md:9`, `app/templates/core/partials/_supervisores_script.html:495-501`.
- B6, **não**. B3 registrava um botão novo sem controlador. B6 é um temporizador associado a conteúdo já substituído. `x_3_o_laudo_anterior.md:5`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:70-74,291-295`.

## NAO VERIFICADO

- Identidade Git e comparação independente da junção com `33c626ad4`: a cópia não contém `.git`. Os anexos x_7, x_8 e x_9 também não chegaram completos. Na árvore disponível, conferi a classe de largura inteira e as declarações específicas dos erros esperados. `app/templates/core/painel_campo.html:6`, `app/core/tests/test_smoke_supervisao_campo.py:1195-1199,1245,1309`.
- Reprodução executada dos REDs, certificação dos mutantes, tempos comparativos, contas livres por perfil em produção e suíte do comboio [nao verificado]. Esta leitura foi exclusivamente estática. [nao verificado]

## 27/12 08:53 · sessao 52ad49efc777 · CENTRAL-DE-ACAO-LISTA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit 19dc1f54fd29dcf5de833f40b9f2a1fba9f0d6cf | proximo: corrigir recortes cruzados de HE e devolver ao verificador | onde: app/chamados/services/lista_resolver_lavrada.py:246

## BLOQUEIO

**B1 — A cura cobre chamados, mas não a HE que muda de chave.**

- Publicar a lista integral com HE pendente na empresa A. Transferir a pessoa para B e relavrar os retratos das duas empresas, mantendo a HE pendente em B. A apuração seleciona colaboradores pela empresa atual. `app/colaboradores/views.py:1614-1653`, `app/ponto/management/commands/lavrar_he_pendente.py:21-38`, `app/ponto/services/he_pendente_lavrado.py:155-182`.
- Executar `reconstruir_lista_resolver --empresa A --apply`. A chave antiga sai e a nova não entra, deixando a pessoa sem aquele caso na projeção. `app/chamados/services/lista_resolver_lavrada.py:114-117,236-257`.
- Na ordem inversa, refazendo primeiro B, entra a chave nova e permanece a antiga, embora esta já tenha desaparecido da fonte viva. O controle integral permanece completo. `app/chamados/services/lista_resolver_lavrada.py:185-207,236-257`.
- O mesmo mecanismo vale para mudança de competência. Mudança de dia dentro da mesma competência é atendida pela substituição. `app/chamados/services/lista_resolver_lavrada.py:114-117,175-191`.
- **RED necessário:** publicar HE em A, transferir pela porta real, relavrar os retratos e refazer cada lado isoladamente. Exigir a conservação da pendência viva, retirada da chave obsoleta e preservação de duas chaves quando ambas continuam legitimamente vivas. Ampliar `app/chamados/tests/test_reconstruir_lista_resolver.py:314-383`.
- Bloqueia pela classe de perda ou duplicação de caso durante reconstrução parcial. `CLAUDE.md:166-170`. Reprodução deduzida do código, execução [nao verificado].

## FILA

1. **F2 — Comparação assimétrica.** Um chamado que entra no recorte aparece como faltante, embora já esteja gravado fora dele. Sua linha anterior só é incorporada depois da comparação, omitindo as divergências dos campos atualizados. `app/chamados/services/lista_resolver_lavrada.py:249-257`.
2. **F2 — Selo estrutural.** A matriz ainda aponta para a classe antiga de idempotência. As novas provas aparecem na nota, enquanto o selo automático verifica a existência do caminho declarado. `app/core/contratos_estruturais.py:505-509`, `app/core/tests/test_selo_contratos_estruturais.py:119-136`.
3. **F3 — Trava de sessão.** Tratar falha de aquisição/liberação e conexão reaproveitada antes do consumidor contínuo. O retorno do desbloqueio permanece ignorado. `app/chamados/services/lista_resolver_lavrada.py:28-38`.
4. **F4 — Chave visual da HE.** A fotografia e a gaveta ainda agrupam pela chave que contém somente o dia. `app/chamados/services/resolver.py:80-82`, `app/chamados/views_resolver.py:280-286,321-322`.

## CONFERÊNCIA

- **Chamados:** B1 anterior curado para empresa, competência e suas combinações. A PK estável permite atualizar inclusive quem saiu do recorte. Pessoa/chamado resolve alcances atuais e testemunhados pela projeção anterior. `app/chamados/services/lista_resolver_lavrada.py:41-70,236-257`.
- **Simulação:** permanece padrão, com transação `REPEATABLE READ, READ ONLY`. Chamado que sai do recorte passa a ser contado pelas divergências dos campos. `app/chamados/management/commands/reconstruir_lista_resolver.py:15-25`, `app/chamados/services/lista_resolver_lavrada.py:230-250`.
- **F3 e F4:** podem esperar suas respectivas fatias. O defeito de chave visual não interfere na identidade persistida. O comando manual usa processo dedicado e trava anterior à fotografia. `app/chamados/services/lista_resolver_lavrada.py:28-38,114-117,212-234`.
- **Banco:** os perfis SaaS, produção e desenvolvimento não configuram conexão persistente nem pool transacional. SaaS recebe host e porta pelo ambiente. Existência de pool externo em produção [nao verificado]. `app/config/settings/saas.py:83-93`, `app/config/settings/prod.py:9-17`, `app/config/settings/dev.py:7-15`.
- **Migration:** exclusivamente aditiva, dois modelos, referências escalares, restrições e índices próprios. `app/chamados/migrations/0063_lista_resolver.py:5-195`.
- **Escritor único:** publicação, exclusão e controle concentrados na porta, declarada para ambas as entidades. `app/chamados/services/lista_resolver_lavrada.py:175-207`, `app/core/portas.py:249-250`.
- **Esquema:** tabelas tenant, chave da trava derivada de `current_schema()` e controle único por tabela. Eventual colisão do hash causa ocupação indevida, sem misturar linhas. `app/config/settings/saas.py:34-51`, `app/chamados/services/lista_resolver_lavrada.py:20-38`, `app/chamados/migrations/0063_lista_resolver.py:83`.
- **Sigilo:** referências de resposta, ausência e pergunta; frases estruturadas; assunto e horário livre permanecem na origem. Isenções declaradas na sombra. `app/chamados/services/resolver_caso.py:130-180`, `bin/sombra_regras_pessoais.py:168-186`.
- **Tela:** conserva fonte viva, filtros, contadores, apresentação e enriquecimento da página. Nenhuma mudança de texto ou número identificada pela leitura. `app/chamados/services/resolver.py:120-168,199-229`, `app/chamados/views_resolver.py:251-286`.
- **Testes:** os novos REDs cobrem a saída do chamado por empresa e competência, retirada do morto e valores cadastrais independentes. A F2 anterior está coberta. `app/chamados/tests/test_reconstruir_lista_resolver.py:333-383`, `app/chamados/tests/test_lista_resolver_lavrada.py:92-103`.
- **Regra que pode desaparecer sem teste cair:** buscar a linha anterior do chamado que entra no recorte, evitando tentativa de inserção com chave existente. Falta o teste no sentido inverso da transferência. `app/chamados/services/lista_resolver_lavrada.py:253-256`, `app/chamados/tests/test_reconstruir_lista_resolver.py:314-383`.
- **Proibido:** nenhuma violação identificada no diff fornecido quanto a motor, folha, permissões, Central, miolo da gaveta, produtores de aviso ou agendamento. `app/docs/CORTES.md:2476-2489,2504-2507`, `app/config/crons.py:843-848`.

**[nao verificado]:** HEAD por metadados Git, execução dos REDs, 41 defeitos plantados, suíte do comboio, DDL aplicada, reversão, desempenho e igualdade em sombra ou produção. Leitura final do pouso ainda pendente. [nao verificado]

## 27/12 08:53 · sessao 28cd7627d6d3 · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: devolver ao construtor para volta 2 | onde: app/templates/core/_copiloto.html:157-162

## 1. As três curas da triagem

| Decisão | Veredito | O que sobra |
|---|---|---|
| C-7 | Curada na porta da mensageria | A marca vencida impede o repasse do histórico, mas permite processar a pergunta. `app/core/views_ia.py:931-949` |
| C-8 | Parcial | A invalidação depende do armazenamento e cobre somente respostas de `enviar()`. `app/templates/core/_copiloto.html:157-162,209-210,249-280` |
| C-9 | Parcial | A tela de entrada limpa as duas chaves quando seu script executa e o armazenamento está acessível. Existem transições de conta por outras portas. `app/templates/login.html:152`, `app/core/views.py:1241-1276` |

### B1 — A aba antiga ainda pode expor texto de outra conta

A autoridade observada por `conferir()` é o valor atualmente guardado no navegador. Uma alteração da sessão autenticada que preserve esse valor deixa as bolhas antigas visíveis. Também deixa passar o histórico antigo no POST até o core, embora C-7 impeça seu encaminhamento à mensageria. `app/templates/core/_copiloto.html:157-162,174-199`, `app/core/views_ia.py:936`

Existe entrada autenticada sem passagem pelo `login.html`, através da ponte WebView. Seu destino pode usar `base_app.html`, que fica fora da inclusão do copiloto. `app/core/views.py:1241-1276`, `app/comunicados/views.py:40-54`, `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-40`

**Bloqueia por exposição residual e C-5 incompleto.** Reprodução dessa sequência no navegador de produção [nao verificado].

### B2 — Respostas pendentes do botão de validação escapam de C-8

`propor()` pode receber uma resposta depois de `conferir()` apagar o painel. Ela desenha novamente nomes de colaboradores, respostas, horários previstos e o botão de validação. A conclusão de `executarLote()` também desenha sem verificar a geração. `app/templates/core/_copiloto.html:249-280`

Esses dados têm produtor real na porta de proposta de lote. `app/chamados/views_cobrar.py:305-336`

**Bloqueia por exposição residual de texto e ação de outra sessão.** A porta de execução conserva seu RBAC. `app/chamados/views_cobrar.py:279-293`

### B3 — A própria invalidação pode destruir uma conversa válida

Uma tela de entrada produzida enquanto o navegador estava desautenticado pode executar seu script depois de outra aba estabelecer uma sessão e iniciar uma conversa. A limpeza é incondicional. O evento resultante apaga também as bolhas, o rascunho e invalida a resposta em andamento da sessão vigente. `app/core/views.py:49-79`, `app/templates/login.html:152`, `app/templates/core/_copiloto.html:157-162,209-210`

A perda do DOM e da resposta pendente é consequência da volta atual. **Bloqueia por regressão.** Reprodução com respostas HTTP deliberadamente fora de ordem [nao verificado].

## 2. A porta

A marca válida é o HMAC-SHA256 truncado a 32 caracteres hexadecimais, derivado da chave da sessão, do identificador do usuário e das permissões ordenadas. Superusuário usa `['*']`. `app/core/ia_acoes.py:72-78`

Considerando usuário autorizado, pergunta não vazia e chegada ao ramo da mensageria:

| Marca recebida | Histórico encaminhado | HTTP esperado |
|---|---|---|
| Igual à atual | Histórico saneado | 200 |
| Ausente | `[]` | 200 |
| Vazia | `[]` | 200 |
| De outra conta ou autorização anterior | `[]` | 200 |
| Com caractere não ASCII | `[]` | 200 esperado |
| Repetida no POST | Depende do último valor, segundo a semântica de `QueryDict.get()` | 200 esperado |
| Sessão sem chave | `[]`, inclusive se a marca recebida for vazia | 200 |

Fundamento da comparação e retorno em `app/core/views_ia.py:931-949`. Os casos Unicode e repetição dependem do comportamento da biblioteca Django, cuja implementação não está disponível na cópia [nao verificado]. Devem ser provados com POST real contendo Unicode e campos repetidos nas duas ordens.

Sem permissão para IA, a resposta é 403. Pergunta vazia recebe 400. A marca também não condiciona os caminhos de confirmação de proposta e intake anteriores à chamada da mensageria. `app/core/views_ia.py:882-930`

## 3. A aba antiga e a ordem dos eventos

| Ordem | Resultado pela leitura |
|---|---|
| A pergunta → B abre página administrativa → armazenamento muda → resposta de A chega | A resposta é descartada por `conferir()`. |
| A pergunta → resposta chega → B abre página | A resposta pode aparecer até a invalidação do armazenamento. |
| A pergunta → conta muda por porta que não limpa armazenamento → resposta chega | A resposta continua aparecendo na aba antiga. |
| A pergunta → logout → tela de entrada executa → resposta chega | Limpa a aba antiga e descarta a resposta. |
| A pergunta → logout sem execução da tela de entrada → resposta chega | A invalidação pelo armazenamento pode não ocorrer. |

Essas ordens decorrem de `app/templates/core/_copiloto.html:157-162,190-211`, `app/core/views.py:82-87`, `app/templates/login.html:152`.

Há outro detalhe. Após a invalidação, `marcaVista` assume a marca encontrada, mesmo quando é diferente da marca fixa do HTML antigo. A aba continua utilizável. O teste exige expressamente que ela desenhe uma nova pergunta e resposta depois da troca. `app/templates/core/_copiloto.html:156-160,190-211`, `app/core/tests/test_copiloto_conversa_por_sessao.py:99-118`

A navegação pelo botão Voltar tem duas proteções existentes:

- O middleware de produção impede cache HTTP do HTML. `app/core/middleware.py:202-213`, `app/config/settings/saas.py:72`
- O PWA pede recarga ao restaurar documento do BFCache. `app/static/pwa.js:430-431`

O copiloto não limpa diretamente o DOM no `pageshow`. A possibilidade de o documento restaurado aparecer antes da recarga e a ordem de entrega dos eventos precisam de prova em navegador real [nao verificado]. `app/templates/core/_copiloto.html:157-162`

## 4. Tela de entrada sem saída voluntária

A tela pode aparecer por:

- Expiração da sessão de 18 horas. `app/config/settings/saas.py:108`
- Segundo login do mesmo staff, que invalida sessões anteriores. `app/core/signals.py:46-53`, `app/core/views.py:29-42`
- Invalidação de sessão após alteração de senha. `app/core/credenciais.py:207-215`
- Tentativa de autenticação malsucedida. `app/core/views.py:75-79`

Abrir `/login/` com sessão autenticada normalmente redireciona ao dashboard. `app/core/views.py:49-50`

Quando a tela efetivamente executa, perdem-se o histórico persistido, o estado aberto do painel e, nas abas que observarem a remoção, as bolhas, o rascunho e respostas pendentes. `app/templates/login.html:152`, `app/templates/core/_copiloto.html:157-162,209-210`

## 5. Duas abas da mesma conta

Em condições normais, mesma sessão e mesmas permissões produzem a mesma marca. Uma gravação comum de uma aba não invalida a outra. `app/core/ia_acoes.py:74-78`, `app/templates/core/_copiloto.html:157-167`

Há três ressalvas:

- A recuperação do armazenamento pode mudar `marcaVista` de `undefined` ou `null` para a própria marca da página. Isso pode apagar uma conversa e descartar uma resposta da mesma sessão. Integra B3. `app/templates/core/_copiloto.html:139-159,209`
- Encerrar pelo ícone grava uma lista vazia com a mesma marca. Outra aba mantém seu DOM e pode guardar posteriormente uma resposta que estava pendente. `app/templates/core/_copiloto.html:157-173,209,219-223`
- Leitura, acréscimo e gravação são operações separadas. Escritas concorrentes podem sobrescrever mensagens. A reprodução entre processos reais do navegador [nao verificado]. `app/templates/core/_copiloto.html:163-167`

## 6. Navegador que bloqueia o armazenamento

A conversa visível continua funcionando. A pergunta e a marca do HTML vão no POST, acompanhadas de `historico: []` quando a leitura está bloqueada. `app/templates/core/_copiloto.html:139-147,178-210`

As respostas continuam sendo desenhadas porque `conferir()` ignora o resultado `undefined` da leitura. Essa escolha preserva o funcionamento local, mas também impede detectar uma troca de conta pelo armazenamento bloqueado. `app/templates/core/_copiloto.html:146,158-159,209-210`

O teste confirma apenas a exibição da pergunta e da resposta nesse cenário. Não confere os campos postados nem a recuperação posterior do armazenamento. `app/core/tests/test_copiloto_conversa_por_sessao.py:117-118`

## 7. Censo da árvore

| Elemento | Escritores e leitores |
|---|---|
| Marca | Origem em `app/core/ia_acoes.py:72-78`. Leitura pelo contexto em `app/core/context_processors_ia.py:33` e pela porta em `app/core/views_ia.py:931-936`. |
| Marca no navegador | Recebida no HTML, comparada na leitura, persistida no objeto e enviada no POST. `app/templates/core/_copiloto.html:138-149,195` |
| `hxIaFio` | `gravar()`, inicialização, `guardar()`, `limpar()`, `ler()`, `conferir()`, `restaurar()` e `enviar()`. `app/templates/core/_copiloto.html:138-199` |
| `hxIaAberto` | Inicialização, encerramento, abertura, restauração e X. `app/templates/core/_copiloto.html:150-152,170-171,213-229` |
| Remoção das duas chaves | `app/templates/login.html:152` |
| Plantio e leitura nos testes | `app/core/tests/test_copiloto_conversa_por_sessao.py:37-42,90-118,145-162` |

A busca na árvore inteira não encontrou outro consumidor nominal dessas chaves.

O formato é compartilhado, mas o significado diverge. No servidor, a marca representa a sessão e autorização vigentes. Na aba, `marcaVista` representa a última marca observada no armazenamento, independentemente da validade do documento. Essa diferença funda B1. `app/core/ia_acoes.py:72-78`, `app/templates/core/_copiloto.html:138,156-162`

## 8. Consultas ao banco

Nenhuma consulta tambahanal foi identificada pela leitura.

- Usuário comum autorizado já passa por `get_all_permissions()` antes da derivação. `app/colaboradores/mixins.py:322-332`, `app/core/context_processors_ia.py:32-33`
- Superusuário dispensa a lista de permissões. `app/core/ia_acoes.py:77`
- Anônimo, inativo e usuário sem permissão dispensam a derivação no contexto. `app/colaboradores/mixins.py:327-328`, `app/core/context_processors_ia.py:32-33`

O teste compara consultas de três tipos de conta no context processor. A medição individual em todas as páginas e na rota POST permanece [nao verificado]. `app/core/tests/test_copiloto_conversa_por_sessao.py:170-182`

## 9. Provas de x_7

Os sete mutantes têm asserções capazes de detectar especificamente o defeito anunciado.

| Mutante | O que a asserção detecta |
|---|---|
| V1 | Histórico de marca incompatível chega ao serviço. `app/core/tests/test_copiloto_conversa_por_sessao.py:136-141` |
| V2 | Marca vazia aceita quando a derivação devolve vazio. `app/core/tests/test_copiloto_conversa_por_sessao.py:142-143` |
| V3 | Campo `marca` ausente no envio. `app/core/tests/test_copiloto_conversa_por_sessao.py:100-101` |
| V4 | DOM e rascunho sobrevivem ao evento de armazenamento. `app/core/tests/test_copiloto_conversa_por_sessao.py:111-116` |
| V5 | Resposta atrasada reaparece após invalidação. `app/core/tests/test_copiloto_conversa_por_sessao.py:102,112-113` |
| V6 | Chaves sobrevivem à execução da tela de entrada. `app/core/tests/test_copiloto_conversa_por_sessao.py:153-154` |
| V7 | Uma chave alheia também é apagada. `app/core/tests/test_copiloto_conversa_por_sessao.py:152-154` |

O anexo x_7 registra os sete mutantes derrotados e 297 testes dos dois recortes aprovados. Os patches efetivamente plantados e a asserção exata de cada falha [nao verificado]. `x_7_provas.txt:1-10` [nao verificado]

**Lacunas que importam nesta volta:**

- Troca de conta sem execução da tela de entrada ou de outra página com copiloto.
- Respostas pendentes de `propor()` e `executarLote()`.
- Tela de entrada atrasada.
- BFCache, Voltar e eventos de armazenamento fora de ordem.
- Marca Unicode, repetida e ausência real de chave da sessão.
- Duas abas simultâneas da mesma sessão e recuperação do armazenamento.

O simulador usa eventos disparados manualmente e `fetch` que sempre responde com sucesso. `app/core/tests/test_copiloto_conversa_por_sessao.py:17-42,109-118,142-155`

**Suite inteira:** permanece pendente. Os testes vizinhos de saneamento chamam `_fio_do_pedido()` diretamente. O smoke Chromium existente verifica pergunta, resposta e preservação do próximo rascunho durante espera, sem provocar troca de sessão. `app/core/tests/test_ia_painel.py:92-115`, `app/core/tests/test_smoke_clique_ia_perguntar.py:192-240`

A leitura sugere que os cenários de regressão em B2 e B3 precisam de RED específico. Falha determinada da suite inteira [nao verificado]. [nao verificado]

## 10. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

**Continua bloqueada.**

O caminho normal de restauração entre páginas de contas diferentes e o encaminhamento à mensageria com marca anterior foram fechados. `app/templates/core/_copiloto.html:139-152,174-176`, `app/core/views_ia.py:931-936`

Ainda é possível conservar no DOM antigo os fatos administrativos da conversa sem que o armazenamento observe a mudança de conta. É precisamente o caminho que permitiria visualizar número, período e situação da ausência. `app/templates/core/_copiloto.html:157-162,178-188`, `app/docs/BACKLOG.md:833`

A sonda informa 21 entre 2.481 pares compartilhados e um entre quatro pares usuários do copiloto. Trocas reais no mesmo navegador e exposições consumadas [nao verificado]. `x_5_medida.txt:1-6`

## 11. Mão dupla de x_3

- **C-7:** a derivação única está confirmada. `app/core/ia_acoes.py:72-78`
- **C-8:** a alegação de invalidação das respostas pendentes excede o código entregue. `app/templates/core/_copiloto.html:209-210,249-280`
- **C-9:** a limpeza exclusiva das duas chaves está confirmada no script da tela de entrada. A cobertura de todas as transições de sessão permanece incompleta. `app/templates/login.html:152`, `app/core/views.py:1241-1276`
- **C-10:** o reaproveitamento das permissões está sustentado pelo código e tem teste específico. `app/colaboradores/mixins.py:322-332`, `app/core/tests/test_copiloto_conversa_por_sessao.py:170-182`

Não encontrei segundo juiz de RBAC ou de ausência. O juiz de permissão continua sendo `tem_acao()`. Há duas avaliações de validade com informações distintas, a do armazenamento e a do servidor. `app/core/ia_acoes.py:66-78`, `app/templates/core/_copiloto.html:157-162`, `app/core/views_ia.py:936`

O recuo está explícito nos testes. A aba invalidada pode continuar perguntando e desenhando respostas. A porta descarta seletivamente o histórico. `app/core/tests/test_copiloto_conversa_por_sessao.py:105-106,114,132-140`

O arquivo novo de testes tem 182 linhas, acima do teto original de 130. O teto revisto e a autorização literal da ampliação para seis arquivos [nao verificado]. `app/core/tests/test_copiloto_conversa_por_sessao.py:182`, `x_1_contrato.md:4-5`

## Fila — 4 itens

| Item | Destino |
|---|---|
| F1 — Comunicação da perda de continuidade, incluindo armazenamento indisponível | Manual do copiloto. `app/templates/core/_copiloto.html:139-152` |
| F2 — Autorização de leitura por ferramenta | IA-DOMINIO-POR-FERRAMENTA. `app/docs/BACKLOG.md:832` |
| F3 — Inicialização de documento antigo sobrescreve armazenamento corrente | Manter o encaminhamento da triagem para concorrência de páginas. `app/templates/core/_copiloto.html:149-152` |
| F4 — Encerramento e escritas concorrentes entre abas da mesma marca | Continuidade do copiloto entre abas. `app/templates/core/_copiloto.html:163-173,209` |

A cópia fornecida não contém metadados Git acessíveis. Identidade independente com o hash, comparação Git contra a base e contagem efetiva do diff [nao verificado].

**LEI-AKITA:** origem=app/core/ia_acoes.py:72, testemunha=app/core/views_ia.py:936, RED faltante=app/templates/core/_copiloto.html:157-162,249-280, juizes novos identificados=0, padrao=Single Source of Truth.

## 27/12 08:50 · sessao 105b42fa8b32 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO na BASE, mutantes, volta e opus | onde: app/templates/folha/gestao.html:37

Construção entregue. Certificação por execução [nao verificado].

- **D-1:** ouvinte único por documento e trava por formulário. R8 cobra um POST, uma exportação e um arquivo. `app/templates/folha/gestao.html:37`
- **D-2:** empresa, filtros e lista sincronizados, com restauração após falha. `app/templates/folha/_gestao_parcial.html:3`
- **D-3:** sessão expirada encaminha o documento inteiro ao login. `app/templates/folha/gestao.html:42`
- **D-4:** Falta resolver conta exclusivamente o balde bloqueado. R6 preserva a cobrança dos números do Fechamento. `app/folha/retrato_folha.py:1094`
- **D-5:** aprovação e auditoria após montagem e validação do TXT. `app/folha/views.py:333`
- **D-6:** retirada de `avulso=1` do smoke e cobrança do GET da volta. `app/folha/tests/test_smoke_gestao_folha.py:1299`

### Mutantes

| Decisão | Defeito a plantar |
|---|---|
| D-1 | Apagar a guarda `window.gestaoFolhaInstalada`. |
| D-2 | Apagar os dois OOB e o `gestao-form.reset()`. |
| D-3 | Apagar o ramo que encaminha o XHR redirecionado ao login. |
| D-4 | Apagar a correção de `folha[0]['numero']`. |
| D-5 | Recolocar o bloco `_n_auto` imediatamente antes de `_entra_set`. |
| D-6 | Apagar o ramo `if (volta)` que executa `location.assign(volta)`. |

Os trechos literais, as asserções RED esperadas e as referências estão no [r.md](/tmp/tmp.Z2hvOZjTTt/r.md).

**Diff:** produção 90 linhas (70+/20−), testes 197 linhas (188+/9−). Ambos dentro do teto. `git diff --check` e análise sintática dos Python passaram. [nao verificado]

Suíte, RED executado, mutantes, navegador, sintaxe JS e igualdade efetiva dos arquivos TXT [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/folha/gestao.html:37, testemunha=app/folha/retrato_folha.py:751, app/folha/export.py:804, RED=app/folha/tests/test_smoke_gestao_folha.py:729, quem-mais-le=app/folha/views_retrato.py:347, app/folha/views.py:165, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:49 · sessao 9023ce1b9770 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | commit 7985fa9135e0d923f8f61d29b0b2ae9f649fcedc | proximo: volta 2 com REDs | onde: app/templates/chamados/partials/_js_resolver.html:193

## BLOQUEIOS

**B3 — Histórico ainda perde entradas quando Voltar falha.**  
Instalar A, B e C. Iniciar outra busca, voltar para B e novamente para A. Fazer falhar a última busca. O `catch` sobrescreve A com C. B permanece, mas A desaparece do histórico. Repetir pelo aviso também pode eliminar as entradas seguintes, pois usa `pushState`. `app/templates/chamados/partials/_js_resolver.html:178,193,225,728`

RED: ampliar `test_voltar_duas_vezes_aposenta_buscas_e_preserva_as_entradas` para falhar o último GET após duas aposentadorias e percorrer novamente A, B e C. O teste atual aceita expressamente a substituição de B por C. `app/core/tests/test_smoke_resolver_espera.py:117,158`

**B4 — A resposta apresentada pode pertencer a um instante diferente do restante da lista.**  
Abrir a Resolver com resposta válida. Depois da partição por lado, outro administrador recusa essa resposta. O SQL exclui a pergunta antes da leitura histórica. Se outra pergunta do mesmo chamado receber resposta nesse intervalo, ela também será descartada pelo corte temporal. A linha pode mostrar traço e espera desde a abertura apesar de existir resposta tanto no início quanto no fim da consulta. `app/chamados/views_resolver.py:244,250,268`; `app/chamados/services/resolver.py:183,217`; `app/chamados/services/disputa_emissao.py:1636,1834,1888`

RED: interromper o GET depois da partição, efetuar a recusa e a nova resposta pelas portas reais, depois conferir conjuntamente lado, resposta e espera. O teste atual cobre a situação temporal inversa. `app/chamados/tests/test_resolver_lista_autoridades.py:39`

**B6 — Decisão concluída durante navegação que falha deixa a gaveta parada no caso decidido.**  
Abrir Ana, com seu único GPS, tendo Bia como próxima pessoa. Aceitar, iniciar Voltar durante o POST, receber a confirmação e a releitura da gaveta antes do GET da lista. A releitura remove Ana e tenta abrir Bia. `abrirPessoa` recusa enquanto `navegando`. Se o GET falhar, permanece a gaveta antiga de Ana, com os botões desabilitados. `app/templates/chamados/partials/_js_resolver.html:186,283,319,406,462,534,544`

RED: ampliar `test_post_retido_navegacao_espera_e_releitura_antiga_nao_sinaliza` com essa ordem de respostas, cobrando a continuação pela próxima pessoa e o resultado do ato. `app/core/tests/test_smoke_resolver_lista.py:283`

**B7 — O filtro novo divulga cadastro fora do universo visível.**  
Uma conta de supervisão restrita pode receber `ver_saude_sistema` pelo quadro de permissões. Com essa conta, abrir a Resolver informando a PK de um posto de outra empresa, mesmo sem qualquer chamado. O seletor revela seu nome. A base restringia as opções aos postos dos casos disponíveis. `app/core/views_quadro.py:13,43`; `app/core/views_usuarios.py:191,295`; `app/colaboradores/mixins.py:200,322`; `app/chamados/services/resolver.py:104,130`; `app/templates/chamados/resolver.html:48`

RED: ampliar `test_2_5_posto_e_praca_existentes_sem_caso` com supervisão restrita, exigindo ausência do posto alheio e permanência do posto autorizado que perdeu seu último caso. `app/chamados/tests/test_resolver_lista.py:165`

## FILA

Destino dos seis saldos: **CENTRAL-DE-ACAO-LISTA-DEPOIS**, conforme encaminhamento informado. Registro efetivo na árvore [nao verificado].

- F1. Complemento da espera: ao paginar pela gaveta aberta, o símbolo fica atrás dela. A gaveta de 1260 px cobre o centro calculado nas duas larguras previstas. Corrigir no complemento, cujo corte permite o pouso separado. `app/templates/chamados/partials/_js_resolver.html:24,283,335`; `app/templates/core/_drawer_generico.html:4,21`
- F2. Recarregar um recorte de período automático já publicado esconde o aviso de casos antigos: a origem automática existe no histórico, mas a inicialização do documento não a recupera. `app/chamados/views_resolver.py:76`; `app/templates/chamados/partials/_js_resolver.html:176,225`
- F3. Tamanho do marcador com PKs grandes e dispersas permanece sem prova. `app/chamados/views_resolver.py:90`; `app/chamados/tests/test_resolver_lista.py:429`
- F5. Custo crescente por competências e perguntas legadas sem data. `app/chamados/juizes.py:2717,2865`
- F6. C14 coletivo pode devolver dia e fonte diferentes dentro da mesma competência. O consumidor atual utiliza mês e ano. `app/chamados/juizes.py:2742`; `app/chamados/services/resolver.py:222`
- F7. Recuperar as verificações dos números efetivamente desenhados e de todos os campos enviados nos smokes reescritos. `app/core/tests/test_smoke_resolver.py:28,91`; `app/core/tests/test_smoke_resolver_portas.py:39,204`

## RESPOSTAS

**1. Quatro consertos anteriores**

- B1 curado. O import passou para dentro da função, conforme A16. `app/chamados/services/resolver.py:278`; `app/core/tests/test_contract_direcao_a16.py:70,112`
- B2 curado para filtro explícito. Os campos retornam ao recorte exibido e o link conserva pedido e escolha do período. `app/templates/chamados/partials/_js_resolver.html:187,728`
- B3 parcialmente curado. Página, pílula, filtro e Limpar compartilham a aposentadoria por geração. Avançar durante Voltar também segue esse caminho. A falha vigente ainda destrói a entrada. `app/templates/chamados/partials/_js_resolver.html:118,225,728`
- B5 curado no mapa compartilhado entre obtenção do dia e enriquecimento da gaveta. `app/chamados/views_resolver.py:316,320`; `app/chamados/tests/test_resolver_lista_autoridades.py:134`
- Sessão expirada passa pelo tratamento de redirecionamento. Recarregar durante uma busca explícita recupera o endereço publicado; durante Voltar, recupera o endereço de destino. A perda da origem automática permanece em F2. `app/templates/chamados/partials/_js_resolver.html:141,177,193`

**2. Regressões**

A trava, a aposentadoria de respostas, a espera pelos POSTs e a preservação do aviso durante releitura automática estão presentes. O encontro de gravação, releitura e navegação que falha produz B6. `app/templates/chamados/partials/_js_resolver.html:40,125,139,165,544`

O formulário conserva seus elementos e a edição durante atualização automática. Foco efetivo no navegador [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:73`

**3. B4 deve bloquear.** A ausência de gravação indevida não elimina a mistura silenciosa dos instantes. A sequência descrita demonstra inclusive uma regressão da leitura corrente anterior, pois a nova resposta também pode ser descartada pelo corte. Aplica-se o PRINCÍPIO. `CLAUDE.md:166`; `app/chamados/services/resolver.py:183`

**4. Espera visível.** Atraso de 300 ms, esmaecimento, movimento reduzido e desligamento pela geração vigente estão implementados. Ressalva visual em F1. `app/templates/chamados/resolver.html:9,14,19`; `app/templates/chamados/partials/_js_resolver.html:197`

Os dois textos foram implementados. Aceitar continua encerrando o chamado; Recusar continua identificando e retratando a batida pela porta existente. `app/chamados/services/resolver.py:278`; `app/chamados/services/resolver_caso.py:173`; `app/chamados/services/acoes_chamado.py:221,294,301`; `app/templates/chamados/partials/_resolver_pessoa.html:116`

**5. Testes de x_6.** O smoke principal ganhou portas reais, mas perdeu a comparação integral dos parâmetros enviados. Os contadores passaram a ser conferidos predominantemente pelo atributo numérico, com verificações visíveis específicas para HE. Os testes de largura e de cabeçalho acrescentam medidas efetivas. `app/core/tests/test_smoke_resolver.py:28,91`; `app/core/tests/test_smoke_resolver_lista.py:94,372,377`; `app/core/tests/test_smoke_painel_campo.py:44`

**6. Escritores e leitores**

- `data-url-atual`, `data-url-inicio`, `data-lado`: view e template escrevem; coordenador, atualização e paginação leem. `app/chamados/views_resolver.py:279`; `app/templates/chamados/resolver.html:24`; `app/templates/chamados/partials/_js_resolver.html:141,167,352`
- Histórico `periodoAbertura`: instalação escreve; `popstate` lê. Significado compatível, com os defeitos B3 e F2. `app/templates/chamados/partials/_js_resolver.html:176,193,225`
- `data-trava-lista`, `aria-busy`, `inert`: coordenador escreve e libera; CSS e controles consomem. `app/templates/chamados/partials/_js_resolver.html:40`; `app/templates/chamados/resolver.html:16`
- `data-erro-lista` e `data-manter-periodo`: template cria, falha preenche, clique repete e releitura automática conserva. `app/templates/chamados/resolver.html:63`; `app/templates/chamados/partials/_js_resolver.html:165,188,728`
- `dias_batidas`: GET cria; juiz alimenta por colaborador e PK apurável; dia do fato e presença de batida leem o mesmo significado. `app/chamados/views_resolver.py:250,316`; `app/chamados/juizes.py:179,211`; `app/chamados/services/resolver_caso.py:360`
- `data-primeiro-*`, `data-contados`, `data-numero` e `data-numero-texto`: templates publicam; atualização incremental lê e atualiza. `app/templates/chamados/partials/_resolver_pessoa.html:4`; `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:367,414`

**7. Corte, item a item**

(1) Largura e tabela: feito no código. `app/templates/core/painel_campo.html:6`; `app/templates/chamados/resolver.html:24,70`
(2) Colunas e autoridades: em parte, pelo B4. Enriquecimento após paginação. `app/chamados/views_resolver.py:257,268`; `app/chamados/services/resolver.py:208`
(3) Período, ver todos, Limpar, contagens: em parte, por B3 e F2. `app/chamados/views_resolver.py:65,216,276`; `app/templates/chamados/resolver.html:65`
(4) Posto preservado, HE não medida e data completa: em parte, pelo B7. `app/chamados/services/resolver.py:104`; `app/chamados/views_resolver.py:139`; `app/templates/chamados/partials/_js_resolver.html:208`
(5) Desenho: implementado. `app/templates/chamados/resolver.html:70`
(6) Contrato de velocidade: entrega registrada, conteúdo integral e prova final [nao verificado]. `app/docs/RELATO.md:24460,24462`
(7) Rito: em curso, resultados [nao verificado].

**8. Permissões.** A gaveta por PK e a leitura de casos sem limitação por `get_colaboradores_visiveis` já existiam na base, conforme x_5. A obra acrescentou a divulgação de postos e praças sem casos, B7. `app/chamados/views_resolver.py:310`; `app/chamados/services/painel.py:96`; `app/chamados/services/resolver.py:104`

## NAO VERIFICADO

Suite inteira, 100 defeitos plantados, REDs adicionais, geometria executada, foco, anúncio por leitor de tela, distribuição real das permissões, desempenho final e igualdade dos dados de produção. Esta leitura foi exclusivamente estática. Nenhum arquivo foi alterado. [nao verificado]

## 27/12 08:48 · sessao 5cac9a05e9e8 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | fila 6 | commit 7985fa9135e0d923f8f61d29b0b2ae9f649fcedc | proximo: volta 2, corrigir bloqueios e provar os REDs | onde: app/templates/chamados/partials/_js_resolver.html:193

## BLOQUEIOS

**B1 — O B3 anterior continua aberto na classe das falhas de navegação.**
- Percurso: instalar A, B e C; iniciar uma pílula; voltar para B; voltar para A; deixar falhar o último GET. O `replaceState` sobrescreve A com C. Perde-se uma entrada do histórico. `app/templates/chamados/partials/_js_resolver.html:179,193,226`
- O teste novo chega a exigir que B seja sobrescrito por C quando Voltar falha. Depois verifica C novamente e salta duas posições, deixando de conferir a entrada perdida. `app/core/tests/test_smoke_resolver_espera.py:156`
- RED necessário: estender `test_voltar_duas_vezes_aposenta_buscas_e_preserva_as_entradas` para falhar a última busca e exigir que A, B e C continuem recuperáveis, individualmente, inclusive após repetir o pedido. `app/core/tests/test_smoke_resolver_espera.py:117`

**B2 — O B4 anterior deve bloquear pelo princípio do 7b.**
- Abrir Resolver com uma Batida respondida; depois da partição dos lados, outra aba recusa a resposta. A partição conserva Resolver, mas a consulta posterior já exclui a resposta apagada. A pessoa aparece no lado errado, com resposta ausente e espera calculada desde outra referência. `app/chamados/services/verbos.py:30,44`; `app/chamados/services/resolver.py:183,217`
- A porta real de recusa produz exatamente essa alteração. `app/chamados/services/fio.py:1042`; `app/chamados/services/validacao.py:1087`; `app/chamados/services/disputa_emissao.py:1834,1871`
- O resultado mistura dois instantes em silêncio. Corrigir na abertura seguinte não elimina o dano da lista atual. `CLAUDE.md:166`
- RED necessário: intercalar a recusa pela porta real entre a partição e `com_resposta`, exigindo coerência entre lado, resposta e espera. O teste existente cobre a direção temporal inversa. `app/chamados/tests/test_resolver_lista.py:224`

**B3 — O F4 anterior contém uma exposição nova de cadastro.**
- Uma conta de supervisão restrita à empresa A pode receber `ver_saude_sistema` pelo quadro de permissões e conservar seu perfil restrito. `app/core/views_quadro.py:14,43`; `app/colaboradores/mixins.py:213,251`
- Com essa conta, abrir Resolver com `?posto=PK` de um posto da empresa B sem casos. A consulta por PK incorpora seu nome ao seletor. O mesmo ocorre com praça. `app/chamados/services/resolver.py:104,130`; `app/templates/chamados/resolver.html:44,48`
- RED necessário: GET autenticado como supervisão de A, exigindo ausência dos nomes de posto e praça exclusivos de B, inclusive quando informados diretamente na URL. O teste atual usa objetos acessíveis ao administrador. `app/chamados/tests/test_resolver_lista.py:165`

## FILA

Destino dos seis itens abaixo: CENTRAL-DE-ACAO-LISTA-DEPOIS.

- F1 — Releitura automática e Atualizar a lista usam aviso textual sem símbolo central. Anunciação efetiva pelo leitor de tela [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:132,726`
- F2 — Após navegar por uma pílula no período automático, F5 esconde o aviso de casos antigos. A origem automática reside no histórico JavaScript. Limpar recupera o aviso. `app/chamados/views_resolver.py:76,274`; `app/templates/chamados/partials/_js_resolver.html:176`; `app/templates/chamados/resolver.html:65`
- F3 — Tamanho do marco para PKs altas e dispersas continua sem prova. `app/chamados/views_resolver.py:90`; `app/chamados/tests/test_resolver_lista.py:429`
- F4 — Cargas por competência e perguntas legadas sem dia podem aumentar o custo. Volume real [nao verificado]. `app/chamados/juizes.py:2721,2865`
- F5 — C14 otimizado pode devolver dia e fonte diferentes do singular quando a competência permanece igual. A coluna utiliza mês e ano. `app/chamados/juizes.py:2763,2789`; `app/chamados/services/resolver.py:222`
- F6 — Repor a cobrança do número efetivamente desenhado nas pílulas, além do atributo numérico. `app/core/tests/test_smoke_resolver.py:91,135,221`

## RESPOSTAS 1 A 8

**1. Quatro consertos anteriores.**
- B1 anterior curado. Import local satisfaz a regra A16. `app/chamados/services/resolver.py:278`; `app/core/tests/test_contract_direcao_a16.py:112`
- B2 anterior curado para navegação explícita. O erro restaura os campos e conserva destino e origem do período para repetição. `app/templates/chamados/partials/_js_resolver.html:187,728`
- B3 anterior curado para respostas aposentadas, inclusive Avançar durante Voltar, enquanto a última busca tem sucesso. Falha vigente continua destrutiva, conforme B1 deste laudo. `app/templates/chamados/partials/_js_resolver.html:122,143,193,196`
- B5 anterior curado na classe. A gaveta compartilha o mapa por pedido entre obtenção do dia e enriquecimento. `app/chamados/views_resolver.py:316,320`; `app/chamados/tests/test_resolver_lista_autoridades.py:134`
- Página, pílula, filtro e Limpar passam pelo mesmo coordenador. POST pendente antecede o GET vigente. A gaveta fecha após instalação e permanece após erro. `app/templates/chamados/partials/_js_resolver.html:140,173,208,721`
- Recarregar durante GET explícito solicita o endereço publicado; durante Voltar solicita o destino já escolhido. A perda da origem automática permanece em F2. `app/templates/chamados/partials/_js_resolver.html:177,226`; `app/chamados/views_resolver.py:65`

**2. Regressões.** Travas, aposentadoria das respostas, aviso de desatualização e releitura automática conservados pelo código. O erro explícito sobrevive à releitura automática. `app/templates/chamados/partials/_js_resolver.html:40,98,165,196,544`. Foco efetivo no navegador [nao verificado].

**3. B4 anterior.** Bloqueio mantido, pela mistura temporal demonstrada em B2. `CLAUDE.md:166`

**4. Espera visível.** Atraso de 300 ms, esmaecimento, movimento reduzido e desligamento pelo `finally` estão implementados nas trocas explícitas. `app/templates/chamados/resolver.html:9`; `app/templates/chamados/partials/_js_resolver.html:196`. Aceitar encerra o chamado; Recusar retrata a batida indicada e encerra. O rótulo usa as PKs distintas do mesmo chamado. As gravações foram preservadas no diff fornecido. `app/chamados/services/acoes_chamado.py:221,294,301`; `app/chamados/services/resolver_caso.py:173`

**5. Testes.** O teste do histórico aceita a perda descrita em B1. O smoke antigo passou de texto visível para `dataset.numero`, enfraquecendo essa cobrança. Os novos testes de largura, colunas, autoridades e custo possuem verificações concretas. `app/core/tests/test_smoke_resolver_espera.py:160`; `app/core/tests/test_smoke_resolver.py:91`; `app/core/tests/test_smoke_resolver_lista.py:67,320`; `app/chamados/tests/test_resolver_lista_autoridades.py:738`

**6. Escritores e leitores.**
- `data-erro-lista`, `data-navegar-lista`, `data-manter-periodo` — template e `catch` escrevem; coordenador de clique lê. Mesmo significado. `app/templates/chamados/resolver.html:63`; `app/templates/chamados/partials/_js_resolver.html:188,721`
- `data-url-atual`, `data-url-inicio`, `data-lado`, `data-periodo-abertura` — view/template e instalação escrevem; busca, histórico e fim da página leem. A origem automática se perde no F5. `app/chamados/views_resolver.py:274,292`; `app/templates/chamados/partials/_js_resolver.html:164,168,353`
- `history.state.periodoAbertura`, `enderecoPublicado` — instalação e falha escrevem; `popstate` e recuperação leem. A falha confunde entrada selecionada com fotografia publicada. `app/templates/chamados/partials/_js_resolver.html:176,193,226`
- `data-espera`, `data-trava-lista`, `aria-busy`, `inert` — coordenador escreve; CSS e liberação consomem. `app/templates/chamados/partials/_js_resolver.html:40`; `app/templates/chamados/resolver.html:9`
- `geracaoBusca`, `clicadoNavegacao`, `revisao`, `liberarBusca` — coordenador e conclusão dos atos escrevem; instalação e aposentadoria leem. `app/templates/chamados/partials/_js_resolver.html:122,140,544`
- `dias_batidas` — GET instancia; juiz alimenta `{colaborador: {batida: dia}}`; Dia e presença apurável consomem o mesmo mapa. `app/chamados/views_resolver.py:250,316`; `app/chamados/juizes.py:179,210`; `app/chamados/services/resolver_caso.py:360`

**7. Corte, item a item.**
- (1) Feito no código. Largura plena, caixa limitada e cabeçalho fixo. `app/templates/core/painel_campo.html:6`; `app/templates/chamados/resolver.html:24,70`
- (2) Em parte. Colunas, apresentador comum, supervisor, HE e aparelho implementados; coerência temporal pendente em B2. `app/templates/chamados/resolver.html:75`; `app/chamados/services/resolver_caso.py:152,386`; `app/chamados/services/resolver.py:208`
- (3) Em parte. Período, ver todos, Limpar e recorte da gaveta implementados; histórico e origem do período têm B1 e F2. `app/chamados/views_resolver.py:65,274,313`
- (4) Em parte. Posto sem caso, HE não medida e validade da data implementados; falta respeitar escopo do cadastro em B3. `app/chamados/services/resolver.py:104`; `app/chamados/views_resolver.py:137,207`; `app/templates/chamados/partials/_js_resolver.html:209`
- (5) Feito no código. Componentes e estilos da casa. `app/templates/chamados/resolver.html:5,31`
- (6) Em parte verificado. Medição e entrega do contrato registradas; conteúdo integral e desempenho com 5.000 pessoas/46.000 casos [nao verificado]. `app/docs/RELATO.md:24460,24462`
- (7) Em parte. REDs presentes; resultados da bateria, suite e medidas finais [nao verificado]. `app/core/tests/test_smoke_resolver_espera.py:117`; `app/chamados/tests/test_resolver_lista_autoridades.py:134`

**8. Permissões.** A lista geral e a gaveta por PK já ignoravam o recorte de conta antes desta obra, conforme x_5. A ampliação para nomes de locais sem caso é nova e constitui B3. `app/chamados/services/resolver.py:41`; `app/chamados/services/painel.py:106`; `app/chamados/views_resolver.py:310`. Existência dessas contas em produção [nao verificado].

## NÃO VERIFICADO

Execução dos 100 defeitos plantados, suite do comboio, comportamento real do navegador, foco, desempenho final, paridade em produção e conteúdo integral do contrato de velocidade [nao verificado]. Esta leitura permaneceu restrita ao material fornecido e à cópia, sem executar testes ou gravar arquivos. [nao verificado]

## 27/12 08:47 · sessao 6788811accd3 · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite | onde: app/chamados/services/lista_resolver_lavrada.py:240

- **D-1.** O recorte inclui as identidades anteriormente gravadas que continuam vivas. `lista_resolver_lavrada.py:240-248`.
- **D-2.** Preservado o tratamento dos chamados que entram no recorte. `lista_resolver_lavrada.py:252-257`.
- **D-3.** Três testes escritos, cobrindo transferência, mudança de competência e retirada seletiva. `test_reconstruir_lista_resolver.py:333-383`. [nao verificado]
- **D-4.** Chamado e HE conferidos contra valores explícitos do cadastro e do fato. `test_lista_resolver_lavrada.py:92-103`.

### RED-CERTO — defeitos a plantar

| Local | Antes | Depois | Asserção que deve falhar |
|---|---|---|---|
| `lista_resolver_lavrada.py:247` | `or chave_caso(linha) in chaves_existentes])` | `or False])` | Empresa, `test_reconstruir_lista_resolver.py:347`. BASE acusa excedente em vez dos campos modificados. |
| Mesmo mutante | Mesmo trecho | Mesmo trecho | Competência, linha 365. BASE acusa excedente em vez da mudança de dia e competência. |
| Mesmo mutante | Mesmo trecho | Mesmo trecho | Caso morto, linha 380. BASE acusa dois excedentes, quando somente um morreu. |
| `lista_resolver_lavrada.py:191` | `CasoResolverLavrado.objects.filter(pk__in=retirar).delete()` | `pass` | Caso morto, linha 381. |
| `lista_resolver_lavrada.py:94` | `posto_id=caso['posto'].pk if caso['posto'] else None,` | `posto_id=None,` | D-4, `test_lista_resolver_lavrada.py:100`. |
| `lista_resolver_lavrada.py:95` | `praca_id=caso['praca'].pk if caso['praca'] else None,` | `praca_id=None,` | D-4, `test_lista_resolver_lavrada.py:100`. |

O terceiro RED distingue o caso morto daquele que mudou de recorte, pois a BASE já retirava o morto isoladamente. `test_reconstruir_lista_resolver.py:373-383`.

### Diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `lista_resolver_lavrada.py` | 4 | 1 |
| `test_reconstruir_lista_resolver.py` | 54 | 0 |
| `test_lista_resolver_lavrada.py` | 13 | 0 |
| **Total** | **71** | **1** |

Sintaxe AST conferida e `git diff --check` limpo.

REDs executados, mutantes, suíte e comportamento em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=lista_resolver_lavrada.py:236-248, testemunha=chave_caso:114-117, RED=test_reconstruir_lista_resolver.py:333-383, quem-mais-le=_comparar:128 e _persistir:185, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:46 · sessao 4a0c649e0628 · PAINEL-APROVA-COM-CONFIRMACAO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | commit b359bf3d0916ec4f68d46ba99cccf978e8795110 | proximo: corrigir a validade da confirmacao na porta | onde: app/ponto/views.py:2793

## Bloqueios

### B1. Confirmação de um motivo autoriza outro motivo

**Caminho real pelo painel:**

1. O DP abre um atestado sem documento e recebe o aviso de aprovação sem lastro.
2. Em outra aba, anexa um documento e troca o tipo para falta.
3. Volta à primeira aba e clica em **Aprovar assim mesmo**.
4. A falta com documento é aprovada sem que esse DP tenha confirmado o desconto.

Prova: o formulário envia apenas `confirmar_desconto=1`. O escritor converte esse valor em booleano e a porta aceita o mesmo booleano para ambos os motivos. `app/templates/ponto/partials/painel_ausencia.html:325-339`; `app/ponto/views.py:2793,2806-2809`; `app/ponto/services/ausencia.py:943-961`.

A alteração intermediária é permitida pelas portas existentes. Com documento, o estado continua aguardando decisão. `app/ponto/views.py:2157-2179,3017-3027`; `app/ponto/services/ausencia.py:840-872,1109-1127`.

A releitura sob trava protege contra decisões concorrentes, mas não vincula a confirmação ao que o humano viu. `app/ponto/services/ausencia.py:128-142,1148-1152,1269-1289`.

**Bloqueia** porque uma confirmação de abono sem lastro pode acabar autorizando desconto com comprovante.

**Menor correção:** vincular a confirmação ao motivo e aos dados apresentados, conferindo-os novamente sob a trava existente. Exige ajustar a restrição de x_1 que proíbe alterar o escritor.

### B2. Filha com documento pode ser aprovada sem confirmação

Caminho reproduzível pela lógica existente:

- Raiz e filha do tipo falta, aguardando decisão, inicialmente sem documento.
- Anexar comprovante somente à filha pelo painel.
- Reabrir o painel e clicar em **Aprovar**.

O formulário de anexo grava em `a.pk`, enquanto o painel consulta e aprova pela raiz. `app/templates/ponto/partials/painel_ausencia.html:90-94,323`; `app/ponto/views.py:2092-2093,2164-2176`.

A raiz sem documento passa diretamente. Na propagação, cada irmã recebe `confirmado=True` independentemente da confirmação humana. `app/ponto/services/ausencia.py:926-961`; `app/ponto/views.py:2823-2826`.

Nesse caminho, a filha com comprovante pode descontar sem confirmação e sem a trilha específica de confirmação. `app/ponto/views.py:2831-2834`; `app/folha/export.py:138-143`.

O desvio já existia na BASE segundo o diff fornecido. A incidência em produção é [nao verificado], pois x_5 mede raízes.

**Outras divergências do intervalo:**

- Documento somente na raiz: a aprovação conjunta está expressamente protegida pelo teste `app/ponto/tests/test_lost_update_ausencia.py:402-418`.
- Documento somente na filha: o aviso e a prévia consultam a raiz. `app/ponto/views.py:2092-2093`; `app/templates/ponto/partials/painel_ausencia.html:71-101`.
- O painel usa o estado da filha para oferecer aprovação da raiz. Pode oferecer um botão que a porta recusará quando os estados divergirem. A Resolver já verifica ambos. `app/templates/ponto/partials/painel_ausencia.html:320-345`; `app/ponto/services/ausencia.py:1274-1289`; `app/chamados/services/resolver_caso.py:150-175`.

**Bloqueia** pela aprovação sem a confirmação exigida para o documento próprio da filha.

**Menor correção:** preservar o compartilhamento legítimo do documento da raiz e verificar divergências individuais de documento, tipo e estado antes da aprovação conjunta, usando a mesma porta.

### B3. A trilha registra um anexo inexistente

Toda aprovação com `confirmar_desconto=1` grava:

`Aprovada como atestado APESAR do anexo (confirmado pelo DP)`

Isso também acontece no caso de atestado sem documento. `app/ponto/views.py:2831-2834`.

O teste novo exige precisamente essa descrição incorreta para ambos os motivos. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:80-81`.

Se o documento chegar depois da abertura do painel e tornar a aprovação direta, o campo antigo também provocará esse registro de confirmação. `app/ponto/services/ausencia.py:943-961`; `app/ponto/views.py:2831-2834`.

**Bloqueia** porque o caso de origem de x_1 promete aprovação com trilha, e a trilha declara um fato falso.

**Menor correção:** registrar o motivo efetivamente confirmado na decisão, distinguindo desconto com anexo de aprovação sem lastro.

## Fila

### F1. Corrigir inexiste nesta tela

A frase menciona Corrigir. O painel oferece Editar, Salvar alterações, Anexar/Substituir e Rejeitar. Em `somente_decisao=1`, a edição desaparece. `app/ponto/services/ausencia.py:947-948`; `app/templates/ponto/partials/painel_ausencia.html:90-94,145-176,348-352`; `app/ponto/views.py:2108`.

P-4 prevê expressamente essa divergência.

**Destino:** próxima revisão da orientação da porta, conforme x_1: P-4.

### F2. Consultas desnecessárias na abertura

A consulta à porta ocorre para todos que podem visualizar, inclusive leitores sem permissão de decisão e ausências já decididas. `app/ponto/views.py:2088-2108`.

Estimativa por leitura do código, com catálogo em cache:

| Caso | Consultas adicionais |
|---|---:|
| Anexo com tipo que desconta | 0 |
| Raiz nos demais casos | 1 |
| Filha nos demais casos | 2 |

O gate busca `registrado_por` e sua relação reversa `colaborador`. Na raiz, a consulta ao autor já era necessária para a guia Auditoria. Na filha, o autor consultado pela porta pertence à outra instância. `app/ponto/services/ausencia.py:946-958`; `app/colaboradores/models.py:351`; `app/templates/ponto/partials/painel_ausencia.html:271`.

O catálogo já é consumido pela montagem anterior do painel. `app/ponto/catalogo/ausencias.py:269-286,318-320`; `app/ponto/views.py:2104-2106`.

Contagem SQL executada [nao verificado].

**Destino:** desempenho do painel. Consultar a porta somente quando houver ação de decidir disponível.

### F3. Lote recusa corretamente, mas pode comunicar sucesso

O lote continua enviando apenas IDs e consultando a porta com `confirmado=False`. P-5 atendida. `app/templates/ponto/ausencias.html:329-338`; `app/ponto/views.py:2388-2400`.

A resposta pode trazer `ok=True` mesmo com bloqueios e atribui todos eles a anexo com tipo que desconta, inclusive os casos sem documento. `app/ponto/views.py:2413-2423`.

**Destino:** apresentação do resultado do lote.

## Demais verificações

**1. Formulário e concorrência.** Em um painel atualizado, o campo aparece somente quando a porta retorna recusa. Uma aprovação direta antiga que passe a exigir confirmação será recusada. Uma raiz já decidida também será recusada. O defeito está no reaproveitamento da confirmação positiva, descrito em B1. `app/templates/ponto/partials/painel_ausencia.html:325-339`; `app/ponto/views.py:2792-2809`; `app/ponto/services/ausencia.py:1148-1152`.

**2. Outros consumidores.**

- Lista e calendário conduzem ao painel alterado. `app/templates/ponto/ausencias.html:145-149,218-248`; `app/templates/colaboradores/partials/_calendario_grade.html:110`.
- Ficha apresenta o resumo das ausências. O fio do chamado encaminha ao registro. `app/templates/colaboradores/detalhe.html:63-81`; `app/templates/chamados/detalhe_local.html:201-220`.
- Resolver continua usando a mesma porta, enviando a confirmação em formulário próprio por `FormData`. Também compartilha o risco de B1. `app/chamados/services/resolver_caso.py:177-187`; `app/templates/chamados/partials/_js_resolver.html:306-311`.
- API do aplicativo cria ausências e recebe documentos pela porta existente. `app/api/views.py:1810-1817,3043-3067,3090-3096`. Código do aplicativo externo [nao verificado].

**3. Transporte e leitores do texto.** O drawer recebe HTML por `fetch`, insere por `innerHTML` e processa HTMX. A aprovação permanece um formulário POST nativo. O manipulador global de `formdata` trata apenas o contexto de retorno. `app/templates/core/_drawer_generico.html:25-45`; `app/templates/ponto/partials/painel_ausencia.html:323-341`; `app/templates/core/_posicao_volta.html:98-105`.

Os leitores examinados são compatíveis com a mudança:

- Teste do drawer procura a palavra `Aprovar` por presença. `app/ponto/tests/test_drawer_ausencia_no_molde.py:225-227`.
- Teste de permissão procura formulários pela URL. `app/folha/tests/test_os6_botao_do_dia_c6.py:354-365`.
- Teste de navegador da Resolver seleciona pela ação do formulário. `app/core/tests/test_smoke_resolver_portas.py:326-348`.
- Teste de navegador da ficha exercita a edição. `app/core/tests/test_smoke_clique_ausencia_efeito.py:154-176`.

Quebra por seletor de texto fora dos leitores examinados [nao verificado].

**4. Permissão.** Quem somente visualiza não recebe o formulário nem o novo motivo. Quem não pode visualizar recebe 404 antes da consulta à ausência. O POST exige edição. P-2 atendida nesse aspecto. `app/ponto/views.py:2075-2089,2107-2108,2789-2790`; `app/templates/ponto/partials/painel_ausencia.html:320-328`.

**5. Período parcial.** Os campos de confirmação e horários coexistem no mesmo formulário. A porta valida o par de horas, aceita período noturno e desfaz a operação inteira quando uma irmã é recusada. `app/templates/ponto/partials/painel_ausencia.html:325-336`; `app/ponto/views.py:2805,2815-2826`; `app/ponto/services/ausencia.py:1241-1256`; `app/escala/tests/test_cobertura_parcial_periodo.py:367-374`. A divergência entre os horários apresentados pela filha e a raiz permanece relacionada a B2.

**6. Dinheiro.** A confirmação não muda diretamente tipo, minutos ou período. A aprovação utiliza o escritor existente. O desconto segue o catálogo vigente, o abono segue os tipos abonados e a exportação recorta as ausências aprovadas na competência. `app/ponto/services/ausencia.py:1309-1351`; `app/folha/export.py:87-92,138-143,193-206`. O risco financeiro concreto está em B1 e B2. Valores efetivamente exportados [nao verificado].

## Testes e conferência de x_3 [nao verificado]

O teste novo contempla os cinco cenários estáticos de x_1. Extrai os campos do formulário renderizado e faz o POST pela URL esperada. Apenas os dois cenários de confirmação são efetivamente enviados. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:41-81`.

| Defeito plantado | Asserção que deve derrubá-lo |
|---|---|
| M1 — sem campo | Status aprovado, linha 76 |
| M2 — campo sempre | Ausência do campo, linha 67 |
| M3 — consulta à filha | Aprovação da raiz, linha 76 |
| M4 — botão antigo | Rótulo, linha 79 |
| M5 — sem motivo | Texto antes do botão, linha 78 |
| M6 — porta já confirmada | Status aprovado, linha 76 |

Referência das asserções: `app/ponto/tests/test_painel_aprova_com_confirmacao.py:64-81`. x_7:2-10 informa os resultados compatíveis com essa leitura, mas as asserções que efetivamente falharam em cada execução são [nao verificado].

O teste não cobre troca de motivo entre GET e POST, anexo próprio da filha, estados divergentes ou confirmação com período parcial. Também consagra a trilha falsa de B3. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:41-81`.

A consulta reutiliza o juiz existente. Não identifiquei segunda regra de confirmação introduzida pela obra. `app/ponto/views.py:2093`; `app/ponto/services/ausencia.py:943-961`; `app/templates/ponto/partials/painel_ausencia.html:325-339`.

O diff fornecido é compatível com as 90 linhas declaradas em x_3. Comparação independente dos commits [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

## Produção e suíte [nao verificado]

O dado fornecido aponta 84 raízes aguardando decisão que seriam beneficiadas pela obra, outras oito aguardando documento e nenhuma confirmação registrada no painel. `x_5_medida.txt:3-17`.

A suíte inteira permanece [nao verificado]. A leitura dos testes sugere que os mutantes existentes podem passar pela verificação sem detectar os três bloqueios acima. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:41-81`.

Nenhuma suíte foi executada nesta verificação. [nao verificado]

## 27/12 08:40 · sessao 4f336a188ba1 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suite | onde: app/templates/chamados/partials/_js_resolver.html:121

### Decisões

- **D-1:** import de `_tem_hora` adiado para `relogio`. `app/chamados/services/resolver.py:280`
- **D-2:** Voltar e Avançar aposentam a busca pendente pela geração existente e liberam seu indicador. `app/templates/chamados/partials/_js_resolver.html:121`
- **D-3:** falha pelo histórico restaura a entrada atual, incluindo o estado do período automático. `app/templates/chamados/partials/_js_resolver.html:193`
- **D-4:** controle **Tentar de novo** repete o pedido que falhou, preservando o tratamento do período. `app/templates/chamados/partials/_js_resolver.html:189`
- **D-5:** gaveta compartilha `dias_batidas` entre `da_pessoa` e o enriquecimento. `app/chamados/views_resolver.py:316`
- **D-6:** três novos testes e o selo A16 existente cobrem as decisões. `app/core/tests/test_smoke_resolver_espera.py:117`, `app/core/tests/test_smoke_resolver_lista.py:229`, `app/chamados/tests/test_resolver_lista_autoridades.py:134`, `app/core/tests/test_contract_direcao_a16.py:112`

### Defeitos a plantar

| Decisão e sítio | Trecho atual | Mutante | RED esperado [nao verificado] |
|---|---|---|---|
| D-1 — `resolver.py:280` | `from ponto.propositor import _tem_hora` dentro de `relogio` | Mover o mesmo import para o topo do módulo. | `assertEqual(fora, {})` do A16, `test_contract_direcao_a16.py:116`. |
| D-2 — `_js_resolver.html:225` | Listener chama `atualizarListaCompleta` diretamente. | Inserir antes da chamada `if (navegando) { history.replaceState(null, '', enderecoPublicado); return; }` | Prazo de `retida` ao primeiro Voltar, `test_smoke_resolver_espera.py:137`. |
| D-3 — `_js_resolver.html:193` | `history.replaceState({periodoAbertura: Boolean(tela.querySelector('[data-periodo-abertura]:not([hidden])'))}, '', enderecoPublicado);` | `history.replaceState(null, '', enderecoPublicado);` | Falha restaura a entrada atual e seu período automático, `test_smoke_resolver_espera.py:160`. |
| D-4 — `_js_resolver.html:190` | `tentar.href = destino;` | `tentar.href = tela.dataset.urlAtual;` | Pedido perdido disponível, `test_smoke_resolver_lista.py:261`. |
| D-4, período — `_js_resolver.html:191` | `tentar.dataset.manterPeriodo = String(manterPeriodo);` | `tentar.dataset.manterPeriodo = 'true';` | Repetição preserva a escolha explícita do período, `test_smoke_resolver_lista.py:279`. |
| D-5 — `resolver.py:235` | `dias = _com_dia(casos, dias_batidas=dias_batidas)` | `dias = _com_dia(casos)` | `ler.assert_called_once()`, `test_resolver_lista_autoridades.py:145`. |
| D-6, resposta aposentada — `_js_resolver.html:123` | `const vigente = () => geracao === geracaoBusca;` | `const vigente = () => true;` | Erro antigo não libera a busca nova, `test_smoke_resolver_espera.py:144`. |

### Contagem e conferência

- Produção: **23 inserções, 16 exclusões, 39 linhas de diff**.
- Testes: **120 inserções, zero exclusões**. [nao verificado]
- Sete arquivos autorizados alterados, HEAD na base informada. `git diff --numstat` e `git rev-parse HEAD`.
- Sintaxe Python conferida por AST. `git diff --check` sem apontamentos.
- Execução dos smokes, REDs, mutantes, sintaxe JavaScript e suite [nao verificado]. Certificação pendente pelo Code e pelo opus. [nao verificado]

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver.html:121 e app/chamados/views_resolver.py:316, testemunha=app/chamados/services/resolver_caso.py:360, RED=app/core/tests/test_smoke_resolver_espera.py:117 e app/core/tests/test_smoke_resolver_lista.py:229 e app/chamados/tests/test_resolver_lista_autoridades.py:134, quem-mais-le=app/chamados/services/resolver.py:228 e app/chamados/views_resolver.py:269, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:39 · sessao 5a47f46f199c · CENTRAL-DE-ACAO-LISTA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit 94996072c5442109abed0775fb27638a172fdc62 | proximo: corrigir recorte parcial e devolver ao verificador | onde: app/chamados/services/lista_resolver_lavrada.py:236

## BLOQUEIOS

**B1 — Reconstrução parcial apaga chamado que continua vivo em outra empresa.**

- Reproduzir: publicar um Pedido da empresa A com `reconstruir_lista_resolver --apply`. Transferir o colaborador para um posto da empresa B pela porta real de transferência. Executar `reconstruir_lista_resolver --empresa A --apply`. `app/colaboradores/views.py:1614-1653`, `app/chamados/services/resolver.py:56-61`.
- A linha anteriormente gravada entra entre os existentes de A. A fonte viva encontra o chamado em B, mas o filtro o descarta. A persistência apaga sua linha, embora o chamado continue acionável. O controle integral permanece completo. `app/chamados/services/lista_resolver_lavrada.py:236-255,185-206`.
- Bloqueia por perda silenciosa de caso e descumprimento da substituição parcial. `CLAUDE.md:166-170`.
- RED necessário: ampliar `test_recortes_preservam_outros_casos_e_controle` com transferência entre empresas, exigindo a conservação do chamado vivo. O teste atual trabalha com empresas e competências estáveis. `app/chamados/tests/test_reconstruir_lista_resolver.py:312-329`.

## FILA

- **F2 — Cobertura da igualdade.** Retirar a gravação de posto e praça pode deixar o comparador verde, pois ambas as leituras passam pela mesma conversão e os campos aceitam nulos. `app/chamados/services/lista_resolver_lavrada.py:94-95,155-159`, `app/chamados/models.py:5632-5633`.
- **F3 — Trava de sessão.** Conferir conexão reaproveitada, falha durante aquisição/liberação e eventual pool transacional. O retorno do desbloqueio é ignorado. `app/chamados/services/lista_resolver_lavrada.py:28-38`.
- **F4 — Identidade na interface.** A chave persistida distingue os recortes de HE, mas a fotografia da tela e a gaveta ainda usam somente a data da HE. `app/chamados/services/resolver.py:80-82`, `app/chamados/views_resolver.py:280-286,321-322`.

## RESPOSTAS

**1. Pedido.** B1, itens 1–10 e 12–14, implementados em código. Item 11 implementado parcialmente quanto à substituição por alcance. `app/chamados/models.py:5625-5815`, `app/chamados/services/resolver.py:122-168,199-229`, `app/chamados/services/resolver_caso.py:152-180,428-447`, `app/chamados/services/lista_resolver_lavrada.py:28-110`.

B2, itens 1–8 e 10, implementados em código. Item 9 parcial pelo B1 acima. Os produtores, retenção, relógio e leitura da tabela ficaram para F3/F4. `app/chamados/services/lista_resolver_lavrada.py:128-260`, `app/chamados/models.py:5695-5701`, `app/config/crons.py:843-848`.

**2. Tela de hoje.** Mesma partição, universo, filtros cadastrais antes do dia, filtro temporal antes de K10. Os pagos conservam identidade internamente e continuam reduzidos ao mesmo contador na tela. HE continua acrescentada depois dos chamados. `app/chamados/services/resolver.py:42-82,122-168`.

Ordenação, agrupamento, pílulas e paginação conservam as operações anteriores. Resposta e frase ganham referências internas, preservando os textos e as consultas existentes. Não há enriquecimento antecipado de toda a lista na GET. `app/chamados/services/resolver.py:171-229`, `app/chamados/services/resolver_caso.py:152-180`, `app/chamados/views_resolver.py:251-270`.

Gaveta continua pela leitura individual. Central e PDF não aparecem entre os leitores alterados pelo diff fornecido. Igualdade efetivamente renderizada [nao verificado]. `app/chamados/services/resolver.py:251-274`, `app/chamados/views_resolver.py:317-349`.

**3. Escritor único.** A porta `lavrar_lista_resolver` concentra inserção, atualização, retirada e controle. O comando a chama diretamente. As duas entidades estão cadastradas na família e na porta, com campos ativos e dormentes no selo de estado. `app/chamados/services/lista_resolver_lavrada.py:175-209`, `app/chamados/management/commands/reconstruir_lista_resolver.py:25`, `app/core/portas.py:73,249-250`, `app/core/tests/test_contract_escritores_estado.py:15-35`.

**4. Fotografia.** Trava antes da transação, `REPEATABLE READ`, invalidação do cache na entrada e saída, comparação e publicação no mesmo atomic. Ato confirmado após a fotografia espera reconstrução seguinte. F3 deverá garantir esse frescor. `app/chamados/services/lista_resolver_lavrada.py:226-260`.

Rollback e liberação por `finally` estão implementados. Queda do processo libera a sessão PostgreSQL quando ela termina. Pool transacional ou troca de conexão pode invalidar a garantia da trava de sessão. Configuração efetiva [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:28-38`, `app/config/settings/saas.py:83-93`.

**5. Identidade.** Chamado conserva PK mesmo mudando empresa ou competência. HE distingue empresa, ano, mês, pessoa e dia. Dois retratos da mesma pessoa e dia em empresas distintas produzem chaves distintas. `app/chamados/services/lista_resolver_lavrada.py:114-117`, `app/chamados/models.py:5656-5659`.

Uma HE reapurada em outro recorte pode mudar de chave. Colisão da chave completa nos dados reais [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:287-311`, `app/chamados/services/resolver.py:64-82`.

**6. Igualdade dos campos.** Pessoa, empresa, posto, praça, chamado e abertura vêm da montagem viva. Verbo vem da partição, lado da conversão existente, motivo do catálogo, dia do fato do juiz e dia apresentado da regra do Pedido. `app/chamados/services/resolver.py:42-92,128-152`, `app/chamados/services/lista_resolver_lavrada.py:91-110`.

Competência vem de C14 ou do recorte HE, folha paga de K10, minutos do retrato, resposta da composta com desempate por PK, pergunta exibida e frase do enriquecedor. Versão e carimbo são próprios da projeção. `app/chamados/juizes.py:2771-2830`, `app/chamados/services/resolver.py:199-229`, `app/chamados/services/resolver_caso.py:428-447`.

Todas as colunas visuais possuem fonte identificada para F4. Supervisor, nomes, espera, resposta livre e Chegou e viu exigem leitura complementar. A medição HE sem casos também exige sua autoridade independente. `app/chamados/services/resolver.py:231-249`, `app/chamados/services/pergunta_no_aparelho.py:59-78`, `app/chamados/views_resolver.py:140-171`.

**7. Sigilo.** Assunto, ausência e horário livre de exceção ficam por referência. Frases gravadas vêm de minutos, marcos, hora e distância. JSON retorna contagens, campos divergentes e identificadores numéricos do recorte. Ambas as tabelas estão inventariadas na sombra. `app/chamados/services/resolver_caso.py:152-180`, `app/chamados/services/lista_resolver_lavrada.py:88-111,128-173`, `app/chamados/management/commands/reconstruir_lista_resolver.py:23-31`, `bin/sombra_regras_pessoais.py:168-186`. Logs de exceções reais [nao verificado].

**8. Comando.** Simulação padrão em `READ ONLY`, sem escrita da projeção ou controle. Recorte empresarial tem o bloqueio B1. Outra publicação concorrente recebe `OCUPADO`. O comando manual ainda pode coincidir com pouso ou ensaio, pois o tratamento desses sinais pertence à F3. `app/chamados/services/lista_resolver_lavrada.py:226-255`, `app/chamados/management/commands/reconstruir_lista_resolver.py:15-27`, `app/docs/CORTES.md:2505`.

**9. Migration.** Dois `CreateModel`, sem FK física para fontes. Campos, restrições e índices correspondem aos modelos pelo diff apresentado. Reversão descarta as duas projeções reconstruíveis. Travas reais da DDL e ensaio de reversão [nao verificado]. `app/chamados/migrations/0063_lista_resolver.py:4-195`, `app/chamados/models.py:5625-5815`.

**10. Custo.** Com 5.000 pessoas com casos, são 100 lotes de enriquecimento. Montagem, existentes, mapas de julgamentos e linhas novas continuam integralmente em memória. A comparação de 46 mil chaves coincidentes envolve aproximadamente 1,06 milhão de comparações de campos. Todas as linhas persistentes recebem atualização, inclusive iguais. `app/chamados/services/lista_resolver_lavrada.py:74-85,121-159,175-191,239-245`.

A transação longa conserva a fotografia MVCC e segura as travas das escritas até o commit. Tempo, memória, WAL e espera efetiva [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:230-260`.

**11. Multiempresa e esquema.** Trava usa `current_schema()`, tabelas pertencem às aplicações tenant e controle tem UUID reservado único na tabela de cada esquema. A HE inclui a empresa do retrato, independentemente da empresa cadastral atual. Execução em todos os schemas [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:20-38`, `app/config/settings/saas.py:34-51,83-93`, `app/chamados/services/resolver.py:77-82`.

**12. Juízes.** Nenhum juiz novo identificado. A versão inicial declara universo, verbo, dia, C14, K10, resposta, apresentação e HE. Sua atualização diante de alteração futura dessas autoridades depende de disciplina de versão. `app/chamados/services/lista_resolver_lavrada.py:1-24`, `app/docs/PLANO-PADROES.md:28-34`.

**13. Testes.** Há provas escritas de simulação, comparação anterior ao conserto, duplicidade, concorrência, queda, cache e idempotência. Falta a mudança de empresa/competência durante reconstrução parcial. O selo de idempotência da matriz ainda aponta à classe antiga, embora a nova esteja citada na nota. `app/chamados/tests/test_reconstruir_lista_resolver.py:82-329`, `app/core/contratos_estruturais.py:501-509`.

Nenhum teste anterior foi removido no diff fornecido. Resultados dos 37 mutantes e da suíte [nao verificado]. [nao verificado]

**14. Proibido.** O bloqueio identificado está na projeção; nenhuma alteração nas fontes, motor, permissões, Central, folha ou agendamento aparece no diff fornecido. A declaração manual em `crons.py` está conforme a atribuição à sessão. `app/config/crons.py:843-848`, `app/docs/CORTES.md:2476-2489,2504-2507`.

## NÃO VERIFICADO

HEAD por metadados Git, dados reais, igualdade em produção e sombra, desempenho, execução dos selos, REDs, mutantes, suíte, pool PostgreSQL e migration aplicada. [nao verificado] [nao verificado]

## 27/12 08:34 · sessao 12fd296beda0 · RETRATO-PDF-CORTA-POR-QUE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | commit 798e60b3ce62ee7c3850d83e0c2080ee05031536 | proximo: corrigir a bancada dos dois donos e concluir as provas | onde: app/relatorios/tests/test_pdf_quebra_linha.py:210

## BLOQUEIOS

**B1 — A prova obrigatória dos dois donos usa uma publicação incompatível com o leitor real.** A bancada grava `dono='nao_sei'`, sem `fio`, e espera 19 dias atribuídos a esse dono. O mapa de donos não contém essa chave. `app/relatorios/tests/test_pdf_quebra_linha.py:210-216` · `app/folha/retrato_folha.py:225-240,620-646`

- Reprodução pela porta `folha:retrato_pdf`, com `origem=gestao` e o retrato preparado pelo teste. O leitor reconhece apenas o segundo dono, impedindo a composição esperada. `app/folha/views_retrato.py:473-483`
- Corrigir a bancada conforme a publicação real, que grava `fio` e `dono` separadamente. O teste que cobra essa composição é `test_RED_retrato_motivos_donos_e_paginacao`. Bloqueia pela prova obrigatória incompleta, conforme `CLAUDE.md:166-170`. Resultado da execução [nao verificado]. `app/folha/portas_retencao.py:388-405` · `app/relatorios/tests/test_pdf_quebra_linha.py:198-228`

## FILA

Dona das sete pendências de apresentação censadas: RETRATO-PDF-CORTA-POR-QUE, conforme `x_1_aval.txt:9`.

- F1. Inteligência — tabela de KPIs excede a largura útil. `app/inteligencia/views.py:553,598`
- F2. Histórico — cortes de assunto, descrição e mensagem, com escape pendente no corpo. `app/relatorios/pdf_chamados.py:129-157`
- F3. Escape de títulos e recortes externos às tabelas. `app/folha/views_retrato.py:462-466` · `app/inteligencia/views.py:587` · `app/relatorios/services.py:331` · `app/ponto/views.py:838-854`
- F4. Espelho — dimensões, escape da identificação e motivo truncado. `app/relatorios/pdf_espelho.py:405,427,681,715`
- F5. PDF do TXT — descrições sem quebra. `app/folha/pdf_export.py:246,266`
- F6. Retidos — detalhe truncado. `app/folha/retidos_pdf.py:92-115`
- F7. Demais tabelas do censo, incluindo colaboradores, gerador comum, propostas, validação, cadastro × realidade e furos. `app/relatorios/views.py:1440-1474` · `app/core/relatorio_pdf.py:86` · `x_2_censo.md:1` (inventário fornecido).

## 1. O PEDIDO

- **Retrato — feito no produto, prova parcial.** Colaborador, Posto, Escala e Por quê quebráveis. Depende de continua `str` colorida e ganha largura. `app/folha/views_retrato.py:459-501`
- **Férias e HE — feito no código.** Cortes retirados, posto integral, cores de férias preservadas, HE com largura fixa, aviso quebrável e TOTAL em negrito. `app/relatorios/services.py:337-374` · `app/ponto/views.py:856-879`
- **Inteligência e Histórico — feito no código.** Três listas da Inteligência quebráveis e duas tabelas superiores do Histórico convertidas, com posto pelo nome. `app/inteligencia/views.py:565-582,619-637` · `app/relatorios/pdf_chamados.py:65-109`

## 2. A CONTA DAS LARGURAS

A4 paisagem: 281 mm entre margens, aproximadamente 276,77 mm após o recuo de 6 pt por lado adotado pelo selo; A4 retrato: 180 e 175,77 mm. Defaults efetivos da biblioteca [nao verificado]. `app/relatorios/pdf_base.py:168-170,195-197` · `app/inteligencia/views.py:551-554` · `app/relatorios/tests/test_pdf_quebra_linha.py:122-139`

| Tabela | Antes → depois (mm) | Resultado nominal |
|---|---:|---|
| Retrato | 264 → 43+68+48+38+60+19 = 276 | Cabe; deslocamento central de 6 mm à esquerda. `app/folha/views_retrato.py:494-495` |
| Férias | 180 → 85+75+40+22+15+26 = 263 | Cabe; deslocamento central de 41,5 mm à esquerda. `app/relatorios/services.py:363` |
| HE | Automática → 65+29+46+12+22+20+32+25+25 = 276 | Cabe; posição anterior dependia do conteúdo. `app/ponto/views.py:871-872` |
| Inteligência, três listas | 175 → 175 cada | Cabe. `app/inteligencia/views.py:619-637` |
| Histórico, duas tabelas | 165 → 165 cada | Cabe. `app/relatorios/pdf_chamados.py:78,101` |

Os deslocamentos pressupõem alinhamento central padrão, cuja configuração efetiva está [nao verificado]. CPF normalizado de 11 dígitos, datas, períodos e contadores usuais têm espaço nominal. Máximos reais dos números e largura efetiva dos rótulos [nao verificado]. `app/core/identifiers.py:24-43` · `app/relatorios/services.py:356-359` · `app/ponto/views.py:863-872` · `app/relatorios/tests/test_pdf_quebra_linha.py:230-238`

## 3. O QUE MUDOU NO TEXTO

Pelo diff fornecido, fórmulas, ordem, filtros, títulos, corpos e cores permanecem. A retirada da empresa do posto foi expressamente autorizada em férias e histórico. Férias já não tinha linha TOTAL. `x_1_aval.txt:7-9` · `app/relatorios/services.py:337-375` · `app/relatorios/pdf_chamados.py:65-73` · `app/ponto/views.py:868-879`

A conta fornecida confirma invasão anterior em 1 nome/56 postos do Retrato, 235 nomes/216 postos de férias, 1 nome/51 postos na largura proposta da HE e 3 postos do Histórico. Inteligência: zero nos cadastros medidos. `x_3_conta_em_producao.txt:3-21`

## 4. ESCAPE

Nas células convertidas, escape único de `&`, `<` e `>`; motivos segmentados recebem `<br/>` depois do escape. A marcação intencional externa continua no Paragraph original. Permanecem interpolações cruas fora das células, conforme F2/F3. `app/relatorios/pdf_base.py:47-59` · `app/folha/views_retrato.py:462-487`

## 5. EXTREMOS E VAZIOS

As oito tabelas da fatia usam `splitInRow=1`. O helper transforma `None` em vazio, números em texto e lista vazia em Paragraph vazio. A divisão real de linha maior que página permanece [nao verificado]. `app/relatorios/pdf_base.py:47-59` · `app/relatorios/tests/test_pdf_quebra_linha.py:217-228`

Retrato conserva ausência de cadastro, dias vazios e mensagem de recorte vazio; motivos diários vazios caem no motivo agregado. Férias conserva `-` e mensagem sem períodos; HE conserva travessão, TOTAL e aviso sem lavratura; Inteligência conserva mensagens sem listas; Histórico conserva `n/d` e filtro `(nenhum)`. `app/folha/views_retrato.py:474-493` · `app/relatorios/services.py:354-364` · `app/ponto/views.py:835-872` · `app/inteligencia/views.py:619-640` · `app/relatorios/pdf_chamados.py:65-101`

## 6. REGISTRO AUDITÁVEL

Retrato, férias, HE e Histórico continuam com duas montagens e uma emissão persistida por geração bem-sucedida. O SHA-256 continua sendo o da primeira passagem; seu valor pode mudar com o desenho. Rodapé e argumentos de total preservados. Inteligência continua com uma montagem e sem emissão. `app/relatorios/pdf_base.py:107-118,164-203` · `app/inteligencia/views.py:645-650`

As montagens recriam os flowables. Nenhum escritor novo nelas foi identificado. A preferência de empresa do Retrato continua sendo gravada pela porta, antes da montagem. `app/folha/views_retrato.py:160-166,459-512`

## 7. TEMPO E MEMÓRIA

Para 560 linhas, nas duas passagens, Retrato cria 4.490 Paragraphs/clones; HE, 3.380; férias, supondo 560 períodos, 2.252 mais 1.120 estilos de linha. Inteligência limita-se a 79; Histórico depende dos filtros. `app/folha/views_retrato.py:469-487` · `app/ponto/views.py:856-868` · `app/relatorios/services.py:338-355` · `app/inteligencia/views.py:539-547,578-582` · `app/relatorios/pdf_chamados.py:77-101`

Os cinco são síncronos nas respectivas portas HTTP. Gunicorn declara timeout de 30 s com `gthread`, o que não estabelece por si só um prazo individual da requisição. Tempo, pico de RAM e configuração efetiva em produção [nao verificado]. `app/gunicorn.conf.py:18-22` · `app/gunicorn.core.conf.py:2-6`

## 8. QUEM MAIS LÊ

Espelho continua consumidor do pipeline auditável; conferência pública pesquisa hash completo ou prefixo; Histórico mantém hash no arquivo e header. Builder e Quem cobrar reutilizam o helper; CSV conserva a montagem própria. `app/relatorios/pdf_espelho.py:819-841` · `app/chamados/views.py:1290-1327` · `app/relatorios/views.py:1017-1020,1536-1558,1746`

Os testes obrigatórios já normalizam `Paragraph` e `str`; Depende de permanece compatível. Outros consumidores externos [nao verificado]. `app/folha/tests/test_retrato_pdf_pacote.py:175-181` · `app/folha/tests/test_retrato_por_que_por_dia.py:288-294` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:467`

## 9. IMPORTS

Nenhum ciclo identificado na cadeia direta. Os imports antecipam ReportLab, configuração de fuso e `core.esteira_vigia`; o modelo de auditoria permanece importado dentro do escritor. Custo de subida [nao verificado]. `app/relatorios/pdf_base.py:22-44,107-118` · `app/relatorios/utils_audit.py:2-8` · `app/core/esteira_vigia.py:27-36`

## 10. TESTES [nao verificado]

Os sete selos cobram origem e vazio; motivos, donos e paginação; largura dos rótulos; férias e cores; HE e TOTAL; três listas da Inteligência; identificação e filtros do Histórico. `app/relatorios/tests/test_pdf_quebra_linha.py:186-333`

O instrumento confere células lógicas, glifos por MCID, dimensões, fontes em casos selecionados, emissões e hash canônico. Pode escapar alteração de rodapé, título, cor do cabeçalho da Inteligência e perda de espaços no desenho. A linha gigante só é exercitada no Retrato. `app/relatorios/tests/test_pdf_quebra_linha.py:98-177,217-228,292-305`

Os dois testes antigos mantêm comparações de nomes, universo, contagem e recorte; substituem a leitura direta pela normalização da célula. `app/folha/tests/test_retrato_pdf.py:382-402` · `app/folha/tests/test_gestao_folha.py:735-745`

## 11. PROIBIDO

Pelos diffs fornecidos, nenhuma alteração proibida de negócio, TXT, espelho, holerite, migration, tamanho de letra ou posição das colunas. A reutilização no relatório de colaboradores estava autorizada. `x_5_diff_sem_testes.patch:1` · `x_6_diff_dos_testes.patch:1` · `x_4b_contrato_da_construcao.md:12`

## 12. OUTRA TABELA

O Resumo Executivo da Inteligência soma 6×35 = 210 mm, excedendo em 34,23 mm a largura útil estimada do quadro. Está expressamente destinado ao BACKLOG pelo aval. `app/inteligencia/views.py:598` · `x_1_aval.txt:9`

## NAO VERIFICADO

- REDs, mutantes, suíte, medidas reais de renderização e integridade durante paginação. [nao verificado]
- Maior posto real do cadastro: o teste usa `W` repetido 47 vezes. Competência e imagem mascarada do caso de origem continuam pendentes. `app/relatorios/tests/test_pdf_quebra_linha.py:36`
- Reabertura do BACKLOG, PROXIMO e censo no RELATO ainda devidos no marco; a cópia apresenta a obra fechada. `app/docs/BACKLOG.md:2213`
- Identidade independente do commit e completude do diff, pois a cópia não contém metadados Git. [nao verificado] [nao verificado]

## 27/12 08:30 · sessao 67b9749a25b1 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | proximo: conferir B2 da F2 e abrir os blocos da F3 | onde: app/chamados/services/lista_resolver_lavrada.py:134

# CENTRAL-DE-ACAO-LISTA-F3

A construção tem quatro blocos. A publicação deve reunir os avisos antes de montar a lista, pois o escritor individual da F2 ainda consulta o universo global de chamados e HE. Publicar separadamente para cada aviso repetiria essa leitura. `app/chamados/services/lista_resolver_lavrada.py:69-76`, `app/chamados/services/resolver.py:121-131`.

Há três achados que precisam entrar nos pedidos.

1. O modelo de aviso já possui referências de posto e praça, mas suas restrições ainda não admitem esses escopos. `app/chamados/models.py:5747-5756,5788-5794`.
2. A fotografia E4B precisa reconhecer as novas escritas de avisos e conferir seu alcance. Hoje ela possui uma relação fechada de tabelas fotografadas. `app/chamados/services/foto_e4b.py:18-29,281-320`.
3. A comparação horária precisa receber um sinal do host. A montagem documentada expõe `/app` ao contêiner, enquanto as travas de ensaio e pouso residem fora dessa montagem. `app/docs/INFRA.md:34-48`, `bin/sombra_trava.sh:16`, `bin/trava.sh:64`.

O B2 da F2 é considerado pelo contrato fornecido em x_6. Seu código efetivo, seus testes e seu resultado de comparação estão [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI abertas: 0.**

---

# PARTE A — CENSO

## A1. Matriz dos 41 atos

Convenções da matriz:

- **T** — transação existente na porta.
- **M** — precisa do menor trecho atômico que reúna a escrita original e o aviso.
- **Herdado** — o ato atravessa uma porta já coberta por outro número.
- As letras e números identificam decisões propostas de construção. Sua execução está [nao verificado].

O produtor será uma função única no módulo que já detém as duas tabelas. As portas abaixo entregam identidade, ato e alcance. A função grava o aviso. `app/core/portas.py:249-250`, `app/chamados/services/lista_resolver_lavrada.py:126-154`.

### Chamado, batida, célula e pergunta

| Nº | Porta e quantidade | Mudança na lista e alcance | Transação e entrada do aviso |
|---|---|---|---|
| 1 | Registrar batida. Uma porta. `app/ponto/registro_batida.py:171-241` | Furo, turno, vida da pergunta, frase e HE da pessoa, inclusive véspera. | Herdado pelos atos 4 e 5. Aproveitar o julgamento existente. A porta da batida recebe zero escrita nova. `app/ponto/signals.py:97-139,168-176`, `app/docs/CORTES.md:2481` |
| 2 | Anotar, retratar, restaurar e apagar. Várias entradas. `app/ponto/registro_batida.py:337-457` | Frase GPS, fato, dia, verbo, presença e HE. Pessoa e dias relacionados. | T. Avisar na alteração efetiva de anotação e retratação e no delete, cobrindo os efeitos que dispensam mudança de veredito da célula. Restaurar já passa pela anotação. `app/ponto/registro_batida.py:354-397,419-457` |
| 3 | Regenerar, editar, trocar e permutar célula. Várias entradas. `app/ponto/portas/celula.py:144,693,866,1262,1407,1486,1524` | Previsto, dia, frase, vida, verbo e HE. Uma ou duas pessoas, todos os dias tocados. | T. Aviso agregado por pessoa no trecho que grava os insumos. Usar as células efetivamente tocadas. `app/ponto/portas/celula.py:367-405,758-831,1376-1398,1459-1476` |
| 4 | Julgar, salvar, emitir evento e carimbar célula. Várias entradas. `app/ponto/portas/celula.py:1638,1726,1780,1869,1981,2040,2100` | Existência, verbo, frase, dia e competência dos chamados e HE. Pessoa e dia. | T/M conforme a escrita. Aproveitar `emitir_evento_celula` e `salvar_e_emitir`. Cobrir também geração e alteração de insumos em lote quando mudarem autoridade da lista. `app/ponto/portas/celula.py:1691-1719,1723-1804,2040-2098` |
| 5 | Abrir chamado. Duas entradas. `app/chamados/models.py:929,1157` | Caso entra com motivo, dia, lado e referências. Pessoa e chamados vinculados. | T. Reaproveitar o `post_save` existente no nascimento, com cobertura de todo chamado relevante, inclusive GPS e dia sem célula. `app/chamados/models.py:998,1069-1080,1156-1201`, `app/chamados/signals.py:203-204` |
| 6 | Transicionar, fechar, cancelar e reabrir. Várias entradas para escrita do estado. `app/chamados/models.py:143,505,866,1468,1830,1848` | Caso entra, sai ou troca verbo/lado. Pode liberar créditos de outro chamado. | T. Avisar após a escrita efetiva em `_gravar_estado`, incluindo reaberturas. `app/chamados/models.py:233,315-350,531-540` |
| 7 | Arquivar e resgatar. Duas portas. `app/chamados/services/arquivo.py:141,177` | Caso sai ou retorna à lista. Pessoa. | M. Reunir gravação do estado e aviso nas duas portas. `app/chamados/services/arquivo.py:141-213` |
| 8 | Contexto, texto e vínculo de chamado. Várias portas. `app/chamados/services/contexto.py:62-164`, `app/chamados/services/texto.py:21-37`, `app/chamados/services/vinculos.py:81-103` | Dia, motivo, frase estruturada, âncora e créditos. Pai, destino antigo e destino novo. | T. Avisar pelas escritas efetivas, levando também as identidades anteriores. Texto residual cuja referência permanece igual é lido na origem. `app/chamados/services/resolver_caso.py:151-180` |
| 9 | Fechar, remover motivo ou reabrir disputa. Várias portas. `app/chamados/models.py:2156,2449,2637,2680,2738` | Caso troca verbo ou sai; referências podem mudar. Pessoa e chamados da disputa. | T. Avisar no salvamento efetivo da disputa, reaproveitando seus sinais. `app/chamados/models.py:2317,2524,2695,2795-2822`, `app/chamados/signals.py:20-21,132-160` |
| 10 | Abrir pergunta ou conversa. Várias entradas que convergem no nascimento. `app/chamados/models.py:3431-3504,3692`, `app/chamados/services/disputa_emissao.py:310,526,720` | Crédito, vida, verbo e pergunta exibida. Pessoa, pai e destino. | T. Avisar após o `force_insert` da pergunta. Cobrir conversa e ausência de célula. `app/chamados/models.py:3692` |
| 11 | Responder e corrigir resposta. Várias entradas. `app/chamados/services/disputa_emissao.py:1636,1801,1896,1944,1987` | Resposta vencedora, instante, verbo, frase e ordem. Pessoa, pai e destino. | T. Ponto comum em `DecisaoPergunta.registrar`, inclusive seu `bulk_create`. `app/chamados/models.py:5303-5364` |
| 12 | Validar, recusar e conferir data. Várias entradas. `app/chamados/services/validacao.py:708,985,1125`, `app/chamados/models.py:3731,3751,3809,3957,4003,4074` | Verbo, vida, dia do fato, competência, referência e instante. Pessoa e destinos. | T. Aproveitar `registrar` e cobrir as escritas adicionais de estado e descarimbo, inclusive lote. `app/chamados/models.py:3934,3957,5303-5364` |
| 13 | Reapontar, rechavear e retratar duplicata. Várias portas. `app/chamados/services/fio.py:1226,1268,1467,1982,2008,2736` | Dia, crédito, verbo, resposta e competência de mais de um chamado. | T. Em `salvar_costura` e nas escritas complementares, entregar dono e destino anteriores e atuais. `app/chamados/services/fio.py:1246-1265,1331,1493,1999-2030` |
| 14 | Relavrar vida da pergunta. Porta individual, lote e vias de relavra. `app/chamados/veredito_lavrado.py:240-289`, `app/chamados/services/relavra_via.py:106,142,188` | Crédito e verbo mudam quando o veredito mudou. Pessoa, pai e destino. | T/M. Avisar quando muda o resultado do juiz; renovar somente o carimbo dispensa aviso. Cobrir `bulk_update`. `app/chamados/services/raiox.py:125-151` |
| 15 | Detectar ausência e alerta de turno/GPS. Várias entradas. `app/ponto/management/commands/detectar_ausencias.py:505,576,705,845-890`, `app/ponto/management/commands/processar_alertas_turno.py:324-354`, `app/ponto/services/geofence.py:344-397` | Entrada, saída, motivo ou frase. Pessoa e dia. | Herdado pelos atos 5, 6 e 8. Os comandos continuam usando as mesmas portas de chamado, inclusive na atualização de ocorrência GPS existente. |

**Limite do ato 4:** a gravação exclusiva de `FuroDiario` está em `app/ponto/portas/celula.py:2100-2128`. Leitor transitivo desse modelo que altere o conteúdo da projeção [nao verificado]. O RED precisa distinguir alteração efetiva de insumo da simples manutenção dessa contagem.

### HE, ausência, cadastro, escala e folha

| Nº | Porta e quantidade | Mudança na lista e alcance | Transação e entrada do aviso |
|---|---|---|---|
| 16 | Decidir HE individualmente, autorizar ou recusar em lote. Uma escrita comum. `app/ponto/portas/he.py:178,254,554` | HE sem decisão sai. Pessoa, dia e recorte. | T. Após `_gravar`, que reúne as decisões. `app/ponto/portas/he.py:44-89,228,622-630` |
| 17 | Recusar ponta pequena e revogar recusa. Duas escritas comuns. `app/ponto/portas/he.py:317,461` | HE sai ou volta a ficar acionável, conforme minutos e decisão vigente. | T. `_gravar` e `_marcar_revogada` após alteração efetiva. `app/ponto/portas/he.py:409-443,540` |
| 18 | Lavrar ou relavrar retrato HE. Duas modalidades. `app/ponto/services/he_pendente_lavrado.py:238,287` | HE entra, sai ou muda minutos. Empresa/competência ou pessoa. | T. Ponto comum em `lavrar`, recebendo o alcance parcial quando chamado por `relavrar_colaborador`. `app/ponto/services/he_pendente_lavrado.py:224-258,286-310` |
| 19 | Criar, editar, decidir, documentar e reverter ausência. Várias portas. `app/ponto/services/ausencia.py:388,793,1156,1214,1260,1519,1590,1711,1732` | Vida da pergunta, frase, dias, competência e HE. Pessoa, inclusive trecho anterior da ausência editada. | T. Reaproveitar sinal síncrono de save/delete antes do trabalho pós-commit. `app/ponto/signals.py:292-324` |
| 20 | Abrir e fechar chamado de ausência. Três entradas. `app/ponto/services/ausencia.py:964-1065` | Caso entra, troca estado ou sai. Pessoa. | Herdado pelos atos 5 e 6. |
| 21 | Criar, alterar, encerrar e reabrir vínculo. Várias escritas. `app/colaboradores/services/vinculo.py:199,478,671,765,917,946,960,1065,1075,1096,1203,1220` | Dia, vida, frase, competência e HE. Pessoa e vigências anteriores e posteriores. | T/M. Avisar no DML canônico. `post_save` sozinho perde `update` e escritas em lote. `app/colaboradores/services/vinculo.py:313-317,489-518,1065-1130,1203-1245` |
| 22 | Alterar folga, template ou agenda. Várias portas. `app/escala/folgas.py:491,601,623,799`, `app/escala/services/cadastro_tipo.py:143,376`, `app/escala/services/agenda.py:11-43` | Folga e template alteram premissas de dia, verbo, frase e HE. Pessoa ou vínculos do tipo. Efeito independente da edição de agenda [nao verificado]. | T/M. Aviso no ajuste real de folga/template; agenda usa pessoa/dia se demonstrada alteração independente. Efeitos já gravados por célula ou chamado herdam os respectivos avisos. |
| 23 | Alterar cadastro, posto ou empresa de colaborador. Várias portas. `app/colaboradores/services/colaborador.py:126-208` | Empresa, posto, praça e premissas da pessoa. Transferência alcança recortes antigos e novos. | T/M. Avisar após DML que altere campo relevante, inclusive `atualizar_em_lote`. `app/colaboradores/views.py:1584-1640` |
| 24 | Alterar posto ou praça. Várias portas. `app/colaboradores/services/estrutura.py:33-109` | Praça, posto ou premissa territorial. Pessoas atualmente vinculadas e pessoas com fotografia antiga nesse local. | T/M. Aviso de posto/praça quando muda relação ou premissa material. Criação vazia e mera renomeação dispensam aviso. `app/chamados/services/lista_resolver_lavrada.py:79-102` |
| 25 | Alterar feriado do posto. Duas entradas. `app/colaboradores/services/feriado_do_posto.py:298,377` | Vida, verbo, dia e possíveis retiradas por mudança de premissa. Posto e data. | T por segmento. Avisar no segmento que grava a marca. Chamados e vínculos dos segmentos posteriores têm seus próprios avisos. `app/colaboradores/services/feriado_do_posto.py:325-375`, `app/colaboradores/services/estrutura.py:92-97` |
| 27 | Desligar ou reativar. Várias entradas. `app/colaboradores/services/desligamento.py:137,208,315` | Casos encerrados saem, vínculos e situação mudam. Pessoa e relacionados. | T. Aviso na gravação da situação, com cobertura dos demais efeitos pelas portas de chamado, pergunta e vínculo. `app/colaboradores/services/desligamento.py:137-267,315-350` |
| 28 | Trancar ou reabrir competência. Duas portas. `app/ponto/services/fechamento.py:1784,1816` | C6, verbo e competência podem mudar mesmo sem nova escrita da pergunta. Empresa/competência. | M. Avisar na gravação da tranca ou reabertura. Preservar os demais limites transacionais. `app/chamados/services/competencia_trancada.py:119-152,188-228` |
| 30 | Registrar, inativar ou regerar TXT. Duas escritas comuns. `app/folha/models.py:173-219` | Folha entregue muda pelo K10; janela de HE muda pelo K6. Empresa/competência. | M, inclusive nos chamadores já atômicos. Aviso após cada registro/inativação real. `app/folha/management/commands/regerar_txt_dominio.py:65,123-127`, `app/ponto/services/gestao_he.py:459-493` |
| 31 | Marcar ou desfazer folha paga externamente. Duas portas. `app/folha/services/competencia_paga.py:94,117` | `folha_paga` muda conservando a identidade do chamado. Empresa/competência. | T. Avisar após o DML, sob a trava existente de entrega. `app/folha/services/competencia_paga.py:93-138` |

**Cuidado no ato 27:** a mudança de situação do colaborador não autoriza inventar um filtro novo da HE. A apuração do retrato procura ativos, mas a leitura de uma fotografia já existente usa seus IDs e a decisão vigente. `app/ponto/services/he_pendente_lavrado.py:156`, `app/ponto/services/gestao_he.py:258-286,428-435`.

### Ampliação do censo, atos 32–41

| Nº | Porta e quantidade | Mudança na lista e alcance | Transação e entrada do aviso |
|---|---|---|---|
| 35 | Alterar empresa. Serviço, tela e admin. `app/colaboradores/services/estrutura.py:15-30`, `app/colaboradores/views.py:597-635`, `app/colaboradores/admin.py:7-19` | Limite HE, competência e universo de empresas visíveis. Empresa e antigos recortes que saem. | M. Serviço comum e encaminhamento da gravação do admin à mesma autoridade. `app/chamados/services/resolver.py:63-81`, `app/chamados/juizes.py:2691-2699`, `app/colaboradores/queries.py:78-87` |
| 36 | Corroborar, desfazer e atualizar régua. Uma autoridade de escrita. `app/escala/regua_defesa.py:645-764`, `app/colaboradores/services/vinculo.py:1149-1182` | Pode mudar a emissão e a transição de chamado. Desfazer corroboração rejulga furos do vínculo. | T na escrita da régua. Avisos dos atos 4, 5, 6 e 10 cobrem efeitos derivados. Alteração direta de linha da Resolver pelo carimbo isolado [nao verificado]. |
| 37 | Alterar catálogo de ausência. Uma porta. `app/ponto/services/ausencia.py:2027-2054` | Cobertura da ausência, vida da pergunta e frase. Pessoas com aquele tipo de ausência, inclusive dias anteriores. | T. Aviso pelo ID do tipo quando muda propriedade relevante. `app/ponto/turnos.py:2616-2628`, `app/escala/servico_jornada.py:315-353` |
| 38 | Registrar chegada de pergunta. Uma porta. `app/chamados/services/pergunta_no_aparelho.py:28,40-56` | Coluna Chegou e viu muda para a pergunta referenciada. | T. Leitura da origem pela referência persistida. Dispensa novo aviso. `app/chamados/services/lista_resolver_lavrada.py:94-99`, `app/chamados/services/pergunta_no_aparelho.py:59-87` |
| 39 | Registrar exibição da pergunta. Mesma família. `app/chamados/services/pergunta_no_aparelho.py:34,40-56` | Mesma coluna, novo instante de visualização. | T. Mesma decisão do ato 38. |
| 40 | Criar, editar, importar e excluir feriado geral. Várias entradas. `app/core/views_config.py:41,83,127,144,156,185` | Premissas de dia, vida, verbo e HE. Pessoas alcançadas nas datas antigas e novas. | T/M. Reaproveitar `pre_save`, `post_save` e `post_delete`, garantindo transação na porta real. `app/core/signals.py:15-43` |
| 41 | Relógio. Mais de uma autoridade temporal. `app/chamados/veredito_lavrado.py:107-148`, `app/escala/servico_jornada.py:385-389`, `app/ponto/services/he_pendente_lavrado.py:330-346` | Vida, verbo, dia e entrada/saída de HE. Pessoas e recortes temporalmente atingidos. | Passo do consumidor, com relógio recebido e horizonte persistido. Detalhamento em A3. |

### Atos retirados da matriz de avisos

| Nº | Escrita, transação e prova da exclusão |
|---|---|
| 26 — Supervisor | `PostoSupervisor` é escrito em lote por `app/colaboradores/services/estrutura.py:250-290`. O supervisor é resolvido na leitura e não ocupa campo na fotografia. `app/chamados/services/resolver.py:230-237`, `app/chamados/services/lista_resolver_lavrada.py:79-102`. |
| 29 — Aprovação mensal | As portas de aprovação e reabertura alteram `FechamentoMensal`. K10 consulta TXT e pagamento externo; a janela HE usa K6 e retrato. `app/ponto/services/fechamento.py:1646-1700`, `app/folha/services/competencia_paga.py:30-65`, `app/ponto/services/gestao_he.py:459-493`. |
| 32 — Nota pura | `nota.py` grava `FollowupChamado`, com ponto de retorno próprio. A última resposta da lista vem de pergunta e decisão composta. A fusão eventual de contexto pela nota pertence ao ato 8. `app/chamados/services/nota.py:75-123`, `app/chamados/services/resolver.py:193-227`. |
| 33 — Recusa de proposta | Registra `DecisaoProposta`; sua leitura determina oferta de atos da gaveta. Aplicar proposta de escala atravessa a porta do vínculo. `app/escala/services/propositor.py:693-741`, `app/chamados/services/resolver_caso.py:278-294`. |
| 34 — Alerta GPS obsoleto | O comando grava `obsoleto_em`. A frase da lista vem da batida e do contexto do chamado; o alerta é lido no espelho da gaveta. `app/ponto/management/commands/reconciliar_alertas_geofence.py:33-52`, `app/chamados/services/resolver.py:311-337`, `app/chamados/services/resolver_caso.py:130-133,172-177`. |

Os atos 26, 29, 32, 33 e 34 recebem provas de exclusão. Os atos 38 e 39 permanecem no contrato de frescor da coluna e serão provados pela leitura da origem. `app/chamados/services/lista_resolver_lavrada.py:79-102`, `app/templates/chamados/resolver.html:73`.

---

## A2. Alcances que atravessam a pessoa ou o dia

| Fato | Como encontrar os atingidos |
|---|---|
| Chamado destino e pai | Capturar destino anterior e novo no ato de costura. Percorrer as relações por PK de chamado, disputa e pergunta, seguindo `_alcances`. `app/chamados/services/fio.py:1246-1265`, `app/chamados/services/lista_resolver_lavrada.py:38-66`. |
| Mudança de dia | Publicar a pessoa inteira. C14 considera perguntas de outros dias e a partição usa créditos. Recortar apenas pelo dia do aviso pode perder o caso vizinho. `app/chamados/juizes.py:2742-2830`, `app/chamados/services/raiox.py:65-82`. |
| Transferência da pessoa | Reunir a identidade atual e anterior, inclusive linhas já lavradas sob empresa ou posto anterior. `app/chamados/services/lista_resolver_lavrada.py:38-66,111-123`. |
| Posto e praça | União das pessoas atualmente ligadas ao local com as pessoas das linhas antigas do local. Usar os índices `resolver_posto_dia` e `resolver_praca_dia`. `app/chamados/models.py:5689-5690`, `app/colaboradores/models.py:322`. |
| Feriado | Capturar as datas anteriores e novas. Selecionar candidatos pelos dias das células e perguntas, pelos vínculos vigentes e pelos casos anteriormente lavrados. Para território, perguntar ao juiz do vínculo do dia, inclusive quando o posto atual é outro. `app/escala/models.py:1996-1998`, `app/core/feriados.py:57-67,124-167`. |
| Competência trancada/reaberta | Selecionar pessoas da tripla, casos anteriores e perguntas da janela daquela empresa. Incluir as âncoras sem dia próprio e destinos associados. `app/chamados/services/competencia_trancada.py:97-152,264-293`, `app/chamados/juizes.py:2793-2830`. |
| Folha entregue e HE | Usar a tripla da entrega, as identidades lavradas anteriormente e os recortes que entram ou saem pela autoridade HE. `app/folha/export.py:670-706`, `app/ponto/services/gestao_he.py:459-493`. |
| Régua | Conhece-se o vínculo e sua pessoa. Os efeitos sobre chamados e perguntas vêm de seu rejulgamento. `app/escala/regua_defesa.py:675-724`, `app/chamados/models.py:1353-1402`. |
| Template | Selecionar vínculos do tipo, inclusive os atingidos pela propagação do cadastro. `app/escala/services/cadastro_tipo.py:334-386`. |
| Catálogo de ausência | Usar a identidade do tipo para selecionar

[truncado em 20000 de 90691 caracteres]

## 27/12 08:28 · sessao e0f780c81815 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | commit 4dae2ffd8ed0b8e9f5b74894b94730e1e0bcca8a | proximo: volta 1, corrigir bloqueios, REDs, bateria de selos e suite inteira antes do pouso | onde: app/templates/chamados/partials/_js_resolver.html:184

## 0. Espera visível

O símbolo começa invisível, aparece após 300 ms e acompanha a parte visível da tabela durante a rolagem. Há tratamento para preferência por movimento reduzido. `app/templates/chamados/resolver.html:9`; `app/templates/chamados/partials/_js_resolver.html:23`

A resposta com erro HTTP, redirecionamento de sessão expirada ou erro de transporte passa pela liberação no `finally`. A geração da busca impede que uma resposta automática antiga instale sua fotografia depois da navegação explícita. `app/templates/chamados/partials/_js_resolver.html:121`; `app/templates/chamados/partials/_js_resolver.html:140`; `app/templates/chamados/partials/_js_resolver.html:188`

Existem testes específicos de demora, resposta rápida, rolagem, erros e navegação pelo histórico. Sua execução permanece [nao verificado]. `app/core/tests/test_smoke_resolver_espera.py:63`; `app/core/tests/test_smoke_resolver_espera.py:84`; `app/core/tests/test_smoke_resolver_espera.py:101`; `app/core/tests/test_smoke_resolver_espera.py:117`

**Bloqueio B1 — regressão do contrato A16.** A alteração do relógio da gaveta introduz `from ponto.propositor import _tem_hora` no topo de `resolver.py`. A porta de produção da Resolver importa esse serviço. O selo A16 possui lista de exceções vazia e rejeita precisamente esse import. A incompatibilidade é demonstrável pela leitura do selo. Seu resultado na suite permanece [nao verificado]. `app/chamados/services/resolver.py:25`; `app/chamados/views_resolver.py:23`; `app/chamados/urls.py:31`; `app/core/tests/test_contract_direcao_a16.py:70`; `app/core/tests/test_contract_direcao_a16.py:112`

**Fila F1 — espera e corte das 07:15.** O texto possui `role="status"` e o símbolo `aria-hidden`. O status está dentro do elemento marcado `aria-busy`. A efetiva anunciação durante a espera precisa ser comprovada. A busca automática usa o aviso de atualização, sem acionar o símbolo central. O literal do x_8, inclusive seu Proibido, não consta do material recebido [nao verificado]. `app/templates/chamados/resolver.html:55`; `app/templates/chamados/partials/_js_resolver.html:39`; `app/templates/chamados/partials/_js_resolver.html:124`

## 1. Quem escreve e quem lê

### Dados da linha e autoridades

| Dado | Escritor ou origem | Leitores |
|---|---|---|
| Colaborador, posto, praça e empresa | `_caso`, cadastro relacionado. `app/chamados/services/resolver.py:48` | Recorte, seletores, tabela e gaveta. `app/chamados/services/resolver.py:93`; `app/templates/chamados/resolver.html:83` |
| Supervisor | Vínculos gravados por `_executar_supervisao`. `app/colaboradores/services/estrutura.py:259` | `donos_dos_postos`, Gestão de campo e apresentação da Resolver. `app/colaboradores/services/estrutura.py:146`; `app/core/views_supervisao_campo.py:29`; `app/chamados/services/resolver.py:209` |
| Motivo e lado | Catálogo e partição por verbo. `app/chamados/services/resolver.py:30`; `app/chamados/services/resolver.py:42` | Filtro, agrupamento, pílulas, gaveta e fotografia. `app/chamados/services/resolver.py:100`; `app/chamados/views_resolver.py:216` |
| Dia do fato | Célula, contexto, batida, disputa e contexto fraco, nessa precedência. `app/chamados/juizes.py:92` | `_com_dia`, C14, exclusão de folha paga, ordenação e gaveta. `app/chamados/services/resolver.py:83`; `app/chamados/juizes.py:2675`; `app/chamados/views_resolver.py:333` |
| Frase | `frase_do_caso`. `app/chamados/services/resolver_caso.py:151` | Gaveta de chamado e HE, enriquecedor da lista. `app/chamados/services/resolver_caso.py:329`; `app/chamados/services/resolver_he.py:70`; `app/chamados/services/resolver_caso.py:427` |
| Resposta e instante | `responder_pergunta_disputa_core`, `carimbar`, `DecisaoPergunta.registrar` e reabertura. `app/chamados/services/disputa_emissao.py:1636`; `app/chamados/models.py:3809`; `app/chamados/services/disputa_emissao.py:1871` | Leitura composta, `com_resposta`, `RespostaParaTela` e idade da espera. `app/chamados/models.py:5157`; `app/chamados/services/resolver.py:178`; `app/chamados/services/apresentacao_resposta.py:18`; `app/chamados/services/resolver.py:217` |
| Folha | C14 pelo fato mais recente e janela da empresa. HE pelo recorte lavrado. `app/chamados/juizes.py:2685`; `app/chamados/services/resolver.py:78` | Exclusão de pagos e coluna Folha. `app/chamados/juizes.py:2793`; `app/chamados/services/resolver.py:222` |
| Chegou e viu | `_gravar_a_primeira_vez`. `app/chamados/services/pergunta_no_aparelho.py:40` | `anotar_para_o_admin`, detalhe, fio, retorno de ação e lista. `app/chamados/services/pergunta_no_aparelho.py:59`; `app/chamados/views.py:429`; `app/chamados/services/fio.py:713`; `app/chamados/services/acoes_chamado.py:422`; `app/chamados/services/resolver_caso.py:431` |
| Outros casos | Agrupamento por pessoa e quadro. `app/chamados/services/resolver.py:159` | Tabela, total da gaveta e releitura. `app/templates/chamados/resolver.html:94`; `app/chamados/views_resolver.py:365`; `app/templates/chamados/partials/_js_resolver.html:417` |

Os registros de aparelho chegam pelas portas da API, do aplicativo, dos avisos e da exibição de perguntas. `app/api/views.py:385`; `app/api/views.py:2544`; `app/api/views_core.py:369`; `app/core/views.py:276`; `app/chamados/views.py:660`

### Novas funções e parâmetros

| Função | Chamadores de produção conferidos |
|---|---|
| `carregar_dias_das_batidas` | `dias_do_fato`, `_dias_com_batida`. `app/chamados/juizes.py:211`; `app/chamados/services/resolver_caso.py:363` |
| `perguntas_dos_chamados` | Gaveta singular, C14 coletivo e enriquecedor. `app/chamados/services/resolver_caso.py:53`; `app/chamados/juizes.py:2777`; `app/chamados/services/resolver_caso.py:397` |
| `perguntas_vivas_em_lote` | C14, seleção da frase e seleção das perguntas mais recentes. `app/chamados/juizes.py:2778`; `app/chamados/juizes.py:2860`; `app/chamados/services/resolver_caso.py:374` |
| `ausencias_dos_chamados`, `perguntas_da_competencia_da_pagina` | Enriquecedor e C14 coletivo. `app/chamados/services/resolver_caso.py:400`; `app/chamados/juizes.py:2779` |
| `somente_vida` | Leitura mensal do C6. O caminho normal de `carga_da_tarefa` continua construindo a carga completa. `app/chamados/juizes.py:2874`; `app/chamados/services/tarefa_do_dia.py:1284` |
| `ja_vivas` | Enriquecedor da lista. Os demais leitores continuam consultando a vitalidade. `app/chamados/services/resolver_caso.py:431`; `app/chamados/services/pergunta_no_aparelho.py:69` |

### Endereço, assinatura e navegador

| Valor | Escritor | Leitor |
|---|---|---|
| `de_data`, `ate_data`, `empresa`, `praca`, `posto`, `q`, `lado`, `motivo`, `ver_todos` | `_leitura_get`, `_leitura`, `_busca`, formulário | Fila, gaveta, pílulas, paginação. `app/chamados/views_resolver.py:54`; `app/chamados/views_resolver.py:65`; `app/chamados/views_resolver.py:118`; `app/templates/chamados/resolver.html:31` |
| `depois` | `_marco` | `_vistas`, Anterior e Próxima. `app/chamados/views_resolver.py:86`; `app/chamados/views_resolver.py:96`; `app/chamados/views_resolver.py:255` |
| `contados`, `diferenca` | `_contados`, `_diferenca` | Abertura e atualização incremental da linha e das pílulas. `app/chamados/views_resolver.py:124`; `app/chamados/views_resolver.py:128`; `app/templates/chamados/partials/_js_resolver.html:360`; `app/templates/chamados/partials/_js_resolver.html:437` |
| `data-primeiro-*` | Parcial da gaveta | `atualizarLista`, incluindo nome, URL, posto, praça, supervisor, motivo, frase, resposta, espera, folha, aparelho, dia e abertura. `app/templates/chamados/partials/_resolver_pessoa.html:7`; `app/templates/chamados/partials/_js_resolver.html:408` |
| `data-url-atual`, `data-url-inicio`, `data-lado` | View e template da lista | Coordenador de buscas, atualização manual, fim de página e navegação. `app/templates/chamados/resolver.html:24`; `app/templates/chamados/partials/_js_resolver.html:103`; `app/templates/chamados/partials/_js_resolver.html:140`; `app/templates/chamados/partials/_js_resolver.html:164`; `app/templates/chamados/partials/_js_resolver.html:346` |
| `data-numero`, `data-numero-texto` | Barra de gestão | Deltas numéricos e texto de indisponibilidade. `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:368`; `app/templates/chamados/partials/_js_resolver.html:389` |
| `data-trava-lista`, `aria-busy`, `inert`, `data-simbolo-espera` | Coordenador | Liberação dos controles e CSS da espera. `app/templates/chamados/partials/_js_resolver.html:39`; `app/templates/chamados/resolver.html:9` |

As datas do filtro têm limites inclusivos. O Pedido usa a abertura civil na lista, mas conserva o dia original do fato para C14. A idade usa a diferença entre datas locais, e os minutos da HE vêm do retrato do recorte. `app/core/filtro.py:193`; `app/chamados/services/resolver.py:83`; `app/chamados/services/resolver.py:217`; `app/chamados/services/resolver.py:73`

A exaustividade do censo contra a base Git e contra x_7 permanece [nao verificado]. A cópia disponível não possui metadados Git acessíveis.

## 2. Quem lê o texto da linha

A busca continua incidindo sobre nome e CPF, pela representação dos casos. As pílulas contam casos e motivos, independentemente da frase apresentada. `app/core/filtro.py:200`; `app/chamados/services/resolver.py:168`; `app/chamados/views_resolver.py:224`

Os leitores de texto encontrados são os moldes, o atualizador da linha e os testes de navegador. A indicação `(parcial)` possui valor numérico separado em `data-numero`. O delta conserva o sufixo ao atualizar o número. `app/templates/chamados/resolver.html:84`; `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:389`; `app/core/tests/test_smoke_resolver_portas.py:39`

Exportação ou script externo que consuma literalmente os novos textos permanece [nao verificado].

## 3. Uma regra só

A frase possui apresentador comum. A presença de batida consulta o universo apurável pelo dia do turno; a gaveta exibe também as retratadas, mas verifica a presença de alguma marca não retratada. `app/chamados/services/resolver_caso.py:151`; `app/chamados/services/resolver_caso.py:328`; `app/chamados/services/resolver_caso.py:360`; `app/ponto/turnos.py:3131`

O supervisor usa a autoridade da Gestão de campo, que exclui desligados e resolve vínculos ativos duplicados. `app/colaboradores/services/estrutura.py:146`; `app/core/views_supervisao_campo.py:29`

A HE pertence à competência do recorte que a produziu. Quando a gaveta encontra o dia no calendário, utiliza seus minutos; quando não encontra, conserva os do caso. `app/chamados/services/resolver.py:78`; `app/chamados/services/resolver_he.py:67`

**Fila F6 — extensão do resultado C14.** `perguntas_da_competencia_da_pagina` dispensa julgar uma pergunta posterior que permaneça na mesma competência. Isso preserva o mês/ano mostrado, mas pode produzir um objeto `CompetenciaDoChamado` com dia e fonte diferentes dos retornados pelo singular. O leitor atual da coluna consome somente mês e ano. Não encontrei nessa apresentação consumo dos outros dois campos. `app/chamados/juizes.py:2763`; `app/chamados/juizes.py:2789`; `app/chamados/services/resolver.py:222`

Os testes incluem pergunta morta, pergunta legada sem dia, turno noturno, retratada, batida posterior ao corte, GPS com referência alheia e autoridades da competência. `app/chamados/tests/test_resolver_lista_autoridades.py:99`; `app/chamados/tests/test_resolver_lista_autoridades.py:428`; `app/chamados/tests/test_resolver_lista_autoridades.py:469`; `app/chamados/tests/test_resolver_lista_autoridades.py:542`; `app/chamados/tests/test_resolver_lista_autoridades.py:645`; `app/chamados/tests/test_resolver_lista_autoridades.py:661`

Há ainda a divergência temporal B4, detalhada no item 15.

## 4. Período de abertura

| Entrada | Comportamento pela leitura |
|---|---|
| Sem data | Menor início da janela anterior entre empresas visíveis. |
| Só Até | Conserva o limite final isolado. |
| Só De | Conserva o limite inicial escolhido. |
| Data inválida | Descartada antes da aplicação do período. |
| Período invertido | Normalizado pelo filtro comum. |
| `dia` legado na lista | Torna-se De e Até quando não há outro limite válido. |
| `dia` da gaveta | Escolhe o painel interno. |
| `ver_todos=1` | Desliga o período automático quando não há datas válidas. |
| Limpar | Conserva o lado e volta ao período inicial. |

Autoridades desses caminhos. `app/chamados/views_resolver.py:46`; `app/chamados/views_resolver.py:65`; `app/core/filtro.py:98`; `app/chamados/views_resolver.py:291`; `app/chamados/views_resolver.py:332`

O POST de HE utiliza `_leitura`, sem chamar `_leitura_get`. O período automático, portanto, não é introduzido pelo POST. `app/chamados/views_resolver.py:429`; `app/chamados/views_resolver.py:445`

**Fila F2 — origem do período e endereços antigos.** Depois de navegar por uma pílula, a URL contém a data inicial efetiva, mas a origem automática dessa data reside no estado do navegador. Ao recarregar o documento, o servidor considera a data explícita e esconde a frase com o link de ver todos. A origem automática não é transportada pela URL. `app/chamados/views_resolver.py:76`; `app/chamados/views_resolver.py:274`; `app/templates/chamados/resolver.html:65`; `app/templates/chamados/partials/_js_resolver.html:173`

As entradas externas efetivas da Central, sino, espelho e aplicativo que possam trazer links antigos específicos para essas portas permanecem [nao verificado].

## 5. Números

Na leitura inicial, a fila recorta a pessoa, depois o dia, exclui as folhas pagas e agrega a HE. Os agrupamentos por pessoa, os motivos e as pílulas recebem esse universo. Algebricamente, a soma de `1 + outros` por todas as pessoas corresponde ao número de casos do quadro escolhido. `app/chamados/services/resolver.py:135`; `app/chamados/services/resolver.py:159`; `app/chamados/views_resolver.py:216`

O caso sem dia fica fora quando existe limite temporal. O aviso do período inicial indica a possibilidade de ver todos. A Central recebe o clique de Folha já entregue e sua diferença de universo está explicada na dica correspondente. `app/core/filtro.py:193`; `app/templates/chamados/resolver.html:65`; `app/chamados/views_resolver.py:36`

A igualdade com a Central está cobrada em ver todos, com expectativas adicionais para o período de abertura. `app/chamados/tests/test_resolver.py:168`

A comparação efetiva das contagens de produção e a igualdade após todas as decisões concorrentes permanecem [nao verificado].

## 6. Navegação sem recarregar

O coordenador protege a instalação pela geração da busca, revisão dos atos e fotografia. A navegação explícita aguarda os POSTs pendentes, fecha a gaveta após sucesso e bloqueia a instalação de releituras do recorte anterior. `app/templates/chamados/partials/_js_resolver.html:121`; `app/templates/chamados/partials/_js_resolver.html:137`; `app/templates/chamados/partials/_js_resolver.html:158`; `app/templates/chamados/partials/_js_resolver.html:169`; `app/templates/chamados/partials/_js_resolver.html:445`

**Bloqueio B2 — perda do filtro digitado em caso de erro.**

Caminho de produção:

1. Digitar um nome no campo de busca.
2. O evento `change` inicia a navegação.
3. A rede falha ou a sessão expira.
4. O `catch` executa `form.reset()` e apaga o valor digitado.

O teste existente exige expressamente esse apagamento para a busca que falhou. A mensagem diz para tentar novamente, mas o texto precisa ser redigitado. Contraria o critério desta verificação de preservar o que a pessoa digitou. `app/templates/chamados/resolver.html:50`; `app/templates/chamados/partials/_js_resolver.html:199`; `app/templates/chamados/partials/_js_resolver.html:184`; `app/core/tests/test_smoke_resolver_lista.py:213`

**Bloqueio B3 — Voltar novamente durante uma busca destrói uma entrada do histórico.**

Caminho de produção pela lista:

1. Navegar por três recortes A, B e C.
2. Voltar de C para B e manter o GET em curso.
3. Voltar novamente para A antes da resposta.
4. O ramo `if (navegando)` executa `history.replaceState` com o endereço anteriormente publicado de C, sobrescrevendo A. [nao verificado]
5. A primeira busca termina e grava B na posição atual do histórico.

O recorte A é perdido. Não há fila para a última intenção de navegação do navegador. `app/templates/chamados/partials/_js_resolver.html:174`; `app/templates/chamados/partials/_js_resolver.html:216`

Os testes de Voltar e Avançar aguardam cada navegação terminar. A corrida acima não está coberta por esses percursos. `app/core/tests/test_smoke_resolver_lista.py:137`; `app/core/tests/test_smoke_resolver_espera.py:133`

Os listeners principais são delegados ao documento e a instalação substitui os filhos da lista. A acumulação efetiva de listeners do HTMX após muitas trocas permanece [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:92`; `app/templates/chamados/partials/_js_resolver.html:178`; `app/templates/chamados/partials/_js_resolver.html:207`

## 7. Marco da página

A codificação e a decodificação empregam a mesma posição de byte e bit para cada PK. A assinatura inclui a busca efetiva e utiliza salt novo, portanto o marco adulterado, de outra busca ou do formato anterior volta à primeira página. `app/chamados/views_resolver.py:83`; `app/chamados/views_resolver.py:86`; `app/chamados/views_resolver.py:96`

A próxima página exclui os vistos, e o Anterior retira os últimos vistos sobreviventes na ordenação corrente. Uma pessoa inédita entra mesmo quando ganha um caso mais antigo. `app/chamados/views_resolver.py:255`; `app/chamados/views_resolver.py:264`

**Fila F3 — PK acima da faixa medida.** O mapa aloca `max(vistas) // 8 + 1` bytes antes da compressão. O teste usa 5.000 chaves até 10.000. Não estabelece o tamanho do endereço com chaves maiores e dispersas. A distribuição real das chaves [nao verificado]. `app/chamados/views_resolver.py:90`; `app/chamados/tests/test_resolver_lista.py:429`

## 8. Custo

Os dados das novas colunas chegam após a paginação de 50 pessoas. Supervisor, perguntas, decisões, ausências, GPS e registros do aparelho têm cargas coletivas. `app/chamados/views_resolver.py:257`; `app/chamados/views_resolver.py:268`; `app/chamados/services/resolver.py:211`; `app/chamados/services/resolver_caso.py:397`; `app/chamados/services/pergunta_no_aparelho.py:73`

Há testes de igualdade de consultas para 1 e 50 pessoas, página de 51 pessoas, motivos misturados, Cobrar e múltiplos meses. A HE conserva sua consulta por pessoa anterior. `app/chamados/tests/test_resolver_lista.py:345`; `app/chamados/tests/test_resolver_lista.py:378`; `app/chamados/tests/test_resolver_lista_autoridades.py:724`; `app/chamados/tests/test_resolver_lista_autoridades.py:771`; `app/chamados/tests/test_resolver.py:615`

**Fila F5 — crescimento por competências e perguntas legadas.** A quantidade de cargas cresce quando novos meses efetivamente precisam ser julgados. A tranca também consulta por empresa e competência. Perguntas sem dia seguem pelo juiz singular. A porta atual de nascimento exige dia, portanto a existência de uma massa legada capaz de produzir custo por pessoa permanece [nao verificado]. `app/chamados/juizes.py:2721`; `app/chamados/juizes.py:2727`; `app/chamados/juizes.py:1222`; `app/chamados/juizes.py:2865`; `app/chamados/models.py:3443`

O reaproveitamento incompleto da leitura de dias na própria gaveta constitui B5, no item 13.

## 9. Permissão

Lista, gaveta e ambos os POSTs exigem gestor e `ver_saude_sistema`. Os atos seguem pelas portas existentes de chamado e HE, incluindo a recusa por área. `app/chamados/views_resolver.py:40`; `app/chamados/views_resolver.py:310`; `app/chamados/views_resolver.py:397`; `app/chamados/views_resolver.py:431`; `app/chamados/serv

[truncado em 20000 de 31808 caracteres]

## 27/12 08:26 · sessao b182700ef9a1 · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | commit 9b2e653eec7bd5e0204abfa5dbba78fa11c4bbd6 | proximo: primeira volta de correcao e RED dos bloqueios | onde: app/templates/folha/gestao.html:43

## BLOQUEIOS

**B1 — Um clique pode enviar dois POSTs de geração após voltar pelo navegador.**
- Reprodução: abrir motivo, voltar pelo navegador, abrir Gerar TXT e enviar uma vez. A restauração HTMX executa novamente os scripts do documento. Cada execução registra outro listener em `document`, com seu próprio `enviando`. Ambos podem enviar o formulário. app/templates/folha/gestao.html:7,42,43,57; app/core/tests/vendor/htmx-1.9.10.min.js:1.
- Cada POST aceito pode registrar uma exportação própria. A trava serializa os pedidos, permitindo reexportação. app/folha/export.py:601; app/folha/models.py:204.
- RED: acrescentar voltar/avançar antes do envio no smoke e exigir exatamente um POST e um registro de exportação. O teste atual verifica os percursos separadamente. app/folha/tests/test_smoke_gestao_folha.py:530,975,1155.

**B2 — Empresa ou filtro exibido pode divergir da lista e do atalho TXT.**
- Reprodução: escolher empresa B e, antes da resposta, abrir um motivo ainda desenhado para A. O pedido do motivo cancela o anterior, leva o endereço de A e atualiza lista e barra. O seletor continua em B. Uma resposta 500 ao primeiro pedido também deixa seletor e lista divergentes. app/templates/folha/gestao.html:7,11,14; app/templates/folha/_gestao_lista.html:16; app/templates/folha/_gestao_parcial.html:1.
- Mesmo após troca bem-sucedida, as opções de praça, posto e escala permanecem as do documento anterior. app/folha/views_retrato.py:258; app/templates/core/_filtro_campos.html:76; app/templates/folha/_gestao_parcial.html:1.
- RED: cruzar troca de empresa com abertura de motivo e simular 500. Conferir empresa selecionada, URL, pessoas, contadores, opções dos filtros e empresa do formulário TXT. app/folha/tests/test_smoke_gestao_folha.py:478,536.

**B3 — Sessão expirada pode colocar a página de login dentro da lista.**
- Reprodução: manter Folha aberta, expirar sessão e abrir motivo ou pessoa. `login_required` redireciona para login, que responde HTML 200. O HTMX recebe esse documento como conteúdo da lista. A barra anterior permanece. app/folha/views_gestao.py:190,197; app/config/settings/base.py:107; app/core/views.py:45; app/templates/folha/_gestao_lista.html:16,29.
- RED: desautenticar entre a abertura do documento e o clique, exigir recuperação explícita da sessão. O R9 atual verifica somente o 302 da porta. app/folha/tests/test_gestao_folha.py:628.

**B4 — A soma dos motivos diverge de Falta resolver com seleção múltipla de baldes.**
- Reprodução: abrir `?f=bloqueado,entram`, sem motivo, responsável ou dias. Na fixture de 14 pessoas, Falta resolver passa a contar 13, enquanto os motivos somam 10. A combinação é aceita pela porta e a pílula ativa conta a união dos baldes. app/folha/retrato_folha.py:716,751,954,956,1087; app/folha/tests/test_gestao_folha.py:135.
- RED: estender R6 com essa combinação e exigir a igualdade determinada pelo aval. Hoje ele exercita a combinação Entram/Rescisão. app/folha/tests/test_gestao_folha.py:520,539.

**B5 — Recusa de geração pode aprovar fechamento sem produzir arquivo. Defeito herdado da porta mensal.**
- Reprodução: carimbo verde, colaborador elegível sem turno aberto e integração Domínio com código `ABC`. A porta aprova primeiro, monta o arquivo e recusa pelo layout inválido. O retorno normal confirma a transação. app/folha/export.py:23,266; app/folha/views.py:289,312,333; app/ponto/services/fechamento.py:1646.
- A mesma sequência existe nas duas origens, conforme x_5. Contraria a aprovação pelo ato de gerar e alcança diretamente o caminho desta obra. app/docs/CORTES.md:2212; CLAUDE.md:165.
- RED: no caso `layout` do R6, exigir ausência de novas aprovações e da respectiva auditoria. Hoje a asserção verifica ausência de `ExportacaoDominio`. app/folha/tests/test_gestao_txt.py:413,458.

## FILA

**F1 — FOLHA-GESTAO:** harmonizar o seletor e a leitura de empresa oculta. A leitura aceita ID de empresa inativa ou de diagnóstico, inclusive pela preferência persistida. O atalho TXT aplica a lista de empresas visíveis. A divergência também existe no Fechamento anterior. app/folha/views_retrato.py:161,169; app/colaboradores/queries.py:78; app/folha/views_gestao.py:133.

## RESPOSTAS

**1. Pedido**
- Feitos: níveis motivo/pessoa/dias, abertura automática por motivo ou busca, Entram/Rescisão diretos, paginação de 50, Escala e detalhe individual. app/folha/views_gestao.py:32,43,61,83; app/templates/folha/_gestao_lista.html:14,25,41,58.
- Feitos: Raio-X integral, legenda, Dias com seleção ativa, quatro horas gravadas, vocabulário do PDF por origem e quebra dos Atalhos. app/folha/views_gestao.py:97,173; app/folha/retrato_folha.py:1101; app/folha/views_retrato.py:438; app/templates/core/_barra_gestao.html:63.
- Em parte: gaveta TXT e igualdade dos motivos, pelos B1–B5. Recalcular/Reavaliar continuam na antiga. Contagem de uso e contrato B [nao verificado]. app/folha/views.py:402,553; app/docs/CORTES.md:2212.

**2. Números.** Retrato gravado → cadastro → filtro universal → período → `recortar`. Cabeçalho copia a pílula do motivo; Falta resolver, Entram e Rescisão usam `_pilula` e os mesmos baldes do Fechamento. Empresa e filtro delimitam o universo, paginação vem depois. A partição dos tipos é exaustiva. Ressalva B4. app/folha/views_retrato.py:132,201,234,239,347; app/folha/retrato_folha.py:954,1036,1087; app/folha/views_gestao.py:72,83.

**3. TXT.** Comparação com x_5: entrada ganhou origem, guardas e volta; depois seguem trava da empresa → carimbo → integração → mensal existente → apuração somente leitura → classificação → aprovação → montagem → validação → conteúdo → auditoria → registro. Mesmos blocos financeiros e mesmos `atomic`. app/folha/views.py:165,215,235,257,289,312,333,354.
- Origem antiga conserva formulário, recusas, arquivo e cookies. Nova origem acrescenta feedback e retorno à Folha. Exceção propagada implica rollback; recusa normal tem o defeito B5. Reenvio aceito cria novo registro histórico. app/folha/views.py:327,358,375,409,532; app/folha/models.py:204.
- Falha de transporte após confirmação do servidor pode deixar arquivo registrado sem download. A nova interface habilita nova tentativa. app/templates/folha/gestao.html:57,87.

**4. Volta.** Envelope de GET/POST aceito somente para o caminho canônico da Folha, sem esquema ou host externo. Campos permitidos são enumerados; empresa/mês/ano válidos do POST prevalecem. A tela aplica sua guarda novamente. O `formdata` da casa recaptura o endereço no envio, sujeito à divergência B2. app/folha/views.py:135,155; app/core/respostas.py:51,80; app/templates/core/_posicao_volta.html:58,99.

**5. Permissão.** Folha, motivos, pessoa e horas exigem `ver_folha` + `ver_saude_sistema`; nome clicável exige `ver_cadastro`. Pessoa fora da página/recorte recebe 404. Nova prévia e geração acrescentam `editar_folha` e empresa visível. app/folha/views_gestao.py:26,92,104,133,171; app/folha/views.py:126,192,413.
- Antigas: Fechamento/PDF/Raio-X/prévia/polling exigem `ver_folha`; página Exportar e POST exigem `editar_folha`. `empresas_visiveis()` é global, não uma ACL por conta. Restrição individual por empresa [nao verificado]. app/folha/views_retrato.py:302,402,548; app/ponto/views.py:998; app/folha/views.py:118,172,389,403; app/colaboradores/queries.py:78.

**6. Conta ao abrir.** Tela, motivo e pessoa leem retrato, cadastro e frescor, sem chamar motor ou classificador de exportação. Na pessoa aberta, consulta mensal por ID/mês/ano. Ausência mostra quatro traços; zero mostra zero; gravado antigo é exibido com a política de aviso do retrato; exportada lê o mensal existente. app/folha/views_gestao.py:97,143; app/folha/views_retrato.py:201,222; app/templates/folha/_gestao_lista.html:44; app/folha/retrato_folha.py:1618.

**7. Troca de pedaços.** Dois pedidos HTMX de motivo usam `replace`; histórico restaura documento inteiro e recarga usa URL canônica. Drawer descarta respostas de aberturas aposentadas. Permanecem B1–B3. app/templates/folha/gestao.html:7,35; app/folha/views_gestao.py:158,179; app/templates/core/_drawer_generico.html:13,48.

**8. Leitores.** Busca lê nome/CPF do cadastro; números, PDF e exportação leem autoridades server-side. Seletores de pessoa/motivo/dias, sete colunas e navegação foram acompanhados pelos testes R1, R4, R15 e R8 TXT. Scripts do Resolver usam raiz própria. app/core/filtro.py:159,200; app/folha/views_retrato.py:65,419; app/folha/views.py:257; app/folha/tests/test_gestao_folha.py:392,830; app/folha/tests/test_smoke_gestao_folha.py:290,913; app/templates/chamados/partials/_js_resolver.html:96.

**9. Compartilhados.** Barra: Resolver, painel situacional, Fechamento, holerite, tipos de escala e painel Campo conservam `nowrap`; somente Folha liga quebra. app/templates/chamados/resolver.html:9; app/templates/colaboradores/partials/painel_situacional.html:228; app/templates/folha/_retrato_barra.html:120; app/templates/holerite/_barra_holerite.html:7; app/templates/escala/tipos_lista.html:20; app/templates/core/painel_campo.html:9.
- Motor de tabelas: carregado nas duas cascas e no painel Chamados. Tabelas completas passam pela mesma inicialização, ordenação, resize e busca; paginação automática permanece independente. A Folha sem `thead` é a exceção encontrada nos templates. app/templates/base.html:84; app/templates/base_app.html:78; app/templates/chamados/painel_gestao.html:293; app/static/js/hasner-table.js:54,132,199,233,361; app/templates/folha/_gestao_lista.html:9.
- Funcionamento efetivo em todas as demais telas [nao verificado].

**10. PDF.** Folha manda `origem=gestao`, troca vocabulário e barra descritiva. Antiga conserva vocabulário. Ambas imprimem `_vis` integral, incluindo Entram/Rescisão quando sem filtro, com mesmo nome canônico e trilha do recorte. app/folha/views_gestao.py:173; app/folha/views_retrato.py:421,438,468,505; app/folha/tests/test_retrato_pdf.py:355.

**11. Escritores/leitores.**
- Retrato: `colab,status,motivo,codigo,dono,tipo,saldo,dias,datas,motivos_por_dia,detalhe` são publicados por `montar_linhas` e lavrados pelo comando; leitores são recorte, Folha, Fechamento, PDF e Raio-X. `dono` gravado é fio; dias são contagem na competência ou janela. app/folha/retrato_folha.py:1392,1450,1528; app/folha/management/commands/lavrar_retrato_folha.py:77; app/folha/views_retrato.py:239.
- Horas: escritor `recalcular_fechamento_mes` publica horas decimais mensais, inclusive DSR; Folha lê quatro campos, Fechamento possui leitor de apuração e TXT usa campos de rubricas. app/ponto/services/fechamento.py:1233,1265,1382,1425; app/ponto/models.py:417,472,490; app/folha/views_gestao.py:97; app/ponto/views.py:1020; app/folha/export.py:437.
- Cadastro e preferência: modelos de colaborador/posto/escala, serviço de cadastro e `PreferenciaUI.set_pref`. Aprovação, TXT e trilha continuam nos escritores respectivos; PDF grava auditoria pelo componente comum. app/folha/views_retrato.py:89,164; app/colaboradores/services/colaborador.py:126; app/colaboradores/models.py:212; app/ponto/services/fechamento.py:1646; app/folha/models.py:204; app/core/auditoria.py:8; app/relatorios/pdf_base.py:95. Censo exaustivo dos escritores de cadastro [nao verificado].

**12. Juízes.** Nenhum novo juiz financeiro, de dia ou de elegibilidade identificado no diff. A apresentação usa os baldes, tipo, saldo, dono, LED e recorte existentes. Funções novas de navegação, projeção e guardas têm chamadores. app/core/juizes.py:339; app/docs/JUIZES.md:124; app/folha/retrato_folha.py:511,542,552,751; app/folha/views_gestao.py:143; app/folha/views.py:135,183.

**13. Testes.** R4 compara bytes, cinco linhas esperadas, CRLF, hash, registro, aprovação, mensal, auditoria e carimbo com rollback entre origens; cobre HE retida, turno aberto, cadastro inválido, rescisão, ausência de código e faltas. Apuração real é exercitada somente pela gaveta. app/folha/tests/test_gestao_txt.py:100,333,378.
- Faltam igualdade com apuração real nas duas portas, exceção intermediária, estados após recusas de montagem/layout e envio depois de restauração do histórico. R6 cobra mensagens e ausência de arquivo, deixando escapar B5. O smoke TXT utiliza resposta do POST previamente calculada pelo Client. app/folha/tests/test_gestao_txt.py:413; app/folha/tests/test_smoke_gestao_folha.py:1024,1129.
- Teste antigo da linha perdeu a cobrança da frase completa, substituída por verificações isoladas; R4 e R15 recuperam boa parte do comportamento. app/folha/tests/test_gestao_folha.py:186,479; app/folha/tests/test_smoke_gestao_folha.py:463.

**14. Proibido.** Pelo diff x_5, motor, `ponto/`, menu, tela antiga de Fechamento e parte B permanecem fora das alterações. A porta compartilhada de Exportar recebeu adaptações de origem e retorno autorizadas. Nenhuma alteração identificada na regra de entrada ou montagem mensal. app/docs/CORTES.md:2212; app/folha/views.py:215,257,312.

## NÃO VERIFICADO

- Produção, números por empresa, uso de Recalcular/Reavaliar, impacto efetivo, tempo de abertura, SQL medido e comportamento real dos bloqueios no navegador [nao verificado].
- x_7 registra provas parciais verdes e mutantes derrubados. Os mutantes ainda correndo e a suite integral do comboio permanecem [nao verificado]. [nao verificado]
- Confirmação independente do hash Git [nao verificado]. A leitura utilizou a cópia fornecida, sem metadados `.git`. Nenhum arquivo foi alterado ou teste executado. [nao verificado]

## 27/12 08:26 · sessao a3433356f162 · GAVETA-CARREGA-UMA-VEZ-SO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 4c13851b3ff3d2157f1b796f1c39bb4c9423982f | proximo: bateria de selos, suite do comboio e leitura final do pouso | onde: app/templates/core/_drawer_generico.html:135

A leitura sustenta a retirada do ouvinte global. Não encontrei uma porta de produção que dependa exclusivamente dele. A execução da suíte inteira permanece [nao verificado]. A cópia também não contém metadados Git para conferência independente do hash e da base informados. [nao verificado]

## 1. Quem dependia do ouvinte

As duas cascas incluem a gaveta comum. O processamento explícito da abertura foi preservado. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:34-40`.

### Censo das trocas pelo HTMX

Todos os caminhos abaixo têm processamento nativo do HTML inserido, pelo ciclo de settle do HTMX. `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

| Família de trocas | Onde |
|---|---|
| Central, lista, paginação e Fio | `app/templates/chamados/painel_gestao.html:148,177,190,200,474,708`, `chamados/partials/_paginacao_chamados.html:6,11`, `chamados/partials/_lista_resumo.html:12,17`, `chamados/partials/modal_fio.html:50,57,141,193,200,302,322,335,346,398,413,437,551,562,573,673,689,702` |
| Perguntas e prévia de lote | `app/templates/chamados/partials/_pergunta_card.html:111,130`, `_lote_preview.html:21` |
| Calendário, Espelho e geolocalização | `app/templates/colaboradores/calendario_partial.html:46-64`, `colaboradores/detalhe.html:215`, `colaboradores/partials/_calendario_grade.html:87-88`, `chamados/partials/_resolver_pessoa.html:158` |
| Painel Situacional e suas abas | `app/templates/colaboradores/partials/botao_painel_situacional.html:29-41`, `painel_situacional.html:306,319,323`, `_ps_lote.html:12`, `disponibilidade.html:4,8` |
| Listas de colaboradores, benefícios e postos | `app/templates/colaboradores/beneficios_lista.html:24`, `partials/_lista_tabela.html:55,59`, `partials/_postos_tabela.html:45,49` |
| Vínculo e fase de escala | `app/templates/colaboradores/partials/painel_vinculo.html:130,154,163,172-173,202`, `_fase_12x36.html:3,22-48`, `_calendario_fase.html:8-9` |
| Wizard e tipos de escala | `app/templates/escala/tipos_lista.html:70`, `_tipos_resultado.html:16-41`, `wizard_tipo_escala.html:139,161,217` |
| Férias | `app/templates/ferias/lista.html:23`, `_secao_colab.html:6,60,84,101,125,130,146,160,162,166` |
| Fechamento e painel operacional | `app/templates/ponto/fechamento.html:281`, `_fech_lote.html:9`, `app/templates/core/painel_operacional.html:147`, `_painel_grid.html:6`, `_painel_lote.html:8`, `_painel_card.html:62` |
| Folha, exportação e rescisão | `app/templates/folha/index.html:97`, `exportar.html:30,56`, `gestao.html:15`, `retrato_folha.html:43`, `_rescisao_drawer.html:5,14,17`, `_rescisao_colaborador.html:2`, `_rescisao_pagina_link.html:3-4`, `_rescisao_posicao.html:4` |
| Holerites e relatórios | `app/templates/holerite/matriz_dp.html:29`, `_drawer_celula.html:14`, `_drawer_modo_lote.html:15-16`, `_drawer_modo_avulso.html:18-19`, `_lote_drawer.html:19`, `_envio_progresso.html:11-13`, `_lote_progresso.html:8-9,120-121`, `app/templates/relatorios/_lote_espelho_progresso.html:12-14` |
| Troca de plantão, inclusive troca de alvo por cabeçalho | `app/templates/ponto/partials/_troca_de_plantao.html:12,24,28,35,46`, `app/ponto/views_troca_de_plantao.py:147` |

As respostas OOB têm o mesmo processamento nativo. Conferi os filtros universais, as barras de gestão e retrato, o salvar vínculo, o placar operacional e os quadrinhos de holerites. `app/templates/core/_filtro_ativos.html:9`, `_filtro_estados.html:14`, `_painel_fragment.html:2`, `app/templates/folha/_gestao_barra.html:1`, `_retrato_barra.html:13`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/templates/holerite/_barra_holerite.html:6`, `_quadrinho_celula.html:11`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

### Inserções manuais com processamento explícito

| Inserção | Quem processa |
|---|---|
| Gaveta genérica | `htmx.process(corpo)` — `app/templates/core/_drawer_generico.html:40` |
| Espelho da ficha | `htmx.process(cont)` — `app/templates/core/_drawer_generico.html:178` |
| Férias da ficha | `htmx.process(contf)` — `app/templates/core/_drawer_generico.html:191` |
| Dashboard | `htmx.process(c)` e `htmx.process(corpo)` — `app/templates/core/dashboard2.html:23,40` |
| Releitura da Resolver com `replaceWith` | `htmx.process(nova)` — `app/templates/chamados/partials/_js_resolver.html:275-276` |
| Fio da Central | `htmx.process(cont)` — `app/templates/chamados/painel_gestao.html:567,582` |
| Parcial interno do Situacional | `htmx.process(corpo)` — `app/templates/colaboradores/partials/painel_situacional.html:183-184` |
| Painel de vínculo | `htmx.process(p)` — `app/templates/colaboradores/vincular.html:154-163` |

### Inserções manuais sem processamento explícito

| Caminho | Mecanismo encontrado |
|---|---|
| Arquivados e meus arquivados | Fetch e HTML convencional. `app/templates/chamados/partials/_busca_arquivados.html:68-70`, `_meus_arquivados.html:47-50` |
| Agenda, edição do dia e modal do vínculo | Scripts próprios reinstalados pelos carregadores. `app/templates/colaboradores/partials/agenda_edit_dia.html:218-232`, `agenda_modal.html:222-239,257-273`, `app/templates/colaboradores/vincular.html:176-196` |
| Gaveta de posto | Eventos delegados, inclusive para clones e substituições de células. `app/templates/colaboradores/partials/_gaveta_posto_script.html:44,67,78,143,180,197,231,247-280` |
| Supervisores | Clones, `replaceChildren`, `adoptNode` e busca por script próprio. `app/templates/core/partials/_supervisores_script.html:57,66,78,99,109,132,215-233` |
| LiveCell | A própria biblioteca instala o temporizador no novo nó. `app/static/js/live-cell.js:46-51,65-85` |
| Atualização da lista Resolver | HTML lido com DOMParser e instalado com `replaceChildren`. Os gestos da lista usam dados e eventos delegados. `app/templates/chamados/partials/_js_resolver.html:43-51,166,193,221,525`, `app/templates/chamados/resolver.html:37-73` |
| Fechamento, ausências, turnos, tipos e justificativas | Fetches próprios. `app/templates/ponto/fechamento.html:363-365`, `ausencias.html:232-248`, `turnos_abertos.html:137-139`, `tipos_ausencia.html:67-84`, `fila_justificativas.html:148-150` |
| Solicitação de benefício | HTML e formulário convencional. `app/templates/colaboradores/fila_solicitacoes_beneficio.html:125,135-144` |
| Usuários AD | Ficha por fetch e quadro montado por JS, com eventos próprios. `app/templates/core/config/usuarios_ad.html:113-115,350-381` |
| Feed do dashboard | HTML produzido por `core/_d2_feed.html`. `app/templates/core/dashboard2.html:181`, `app/core/views.py:1175` |

A busca também encontrou HTML produzido localmente para mapas, ícones, seleção de pessoas, tabelas, mensagens, folgas, controles de senha e notificações. Nessas inserções, não identifiquei um comando HTMX novo dependente do ouvinte. `app/static/js/geo-colab-map.js:40-54`, `hasner-icons.js:51`, `hasner-table.js:314`, `app/templates/relatorios/espelho_pdf_avulso.html:132-145`, `espelho_lote.html:101-154`, `historico_chamados.html:169`, `app/templates/escala/folga_calendario_editar.html:93,104,117,181`, `plano_folgas.html:149,312,329`, `wizard_tipo_escala.html:316,355,400`, `app/templates/chamados/form_abertura.html:197-226,273-295`, `meu_atendimento.html:236,319,347`, `app/templates/inteligencia/index.html:306,320`, `app/static/pwa.js:195,199,357`.

O `insertAdjacentHTML` encontrado insere um ícone local. O clone do formulário de regularização acrescenta campos ao formulário existente. `app/templates/relatorios/espelho_pdf_avulso.html:142`, `app/templates/colaboradores/partials/_form_regularizar.html:23`.

O HTML guardado no histórico HTMX também passa por `Ue` e pela execução das tarefas, tanto em restauração do cache quanto em cache miss. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, funções `ar`, `ir` e `nr`.

**Fila 1 — hospedeiro legado `#col-painel`.** Se existir, a ficha entra por `innerHTML` sem processamento, apesar de conter formulário `hx-post`. A busca encontrou a consulta ao hospedeiro, mas nenhum elemento que o produza nesta cópia. O caminho também não emitia `afterSwap` na implementação anterior. `app/templates/core/_drawer_generico.html:119-126`, `app/templates/colaboradores/partials/painel_colaborador.html:208-210`. Porta ativa e regressão desta obra [nao verificado].

## 2. O HTMX de casa

**Sim, nos três casos perguntados.**

Na versão local 1.9.10:

- `Ie` implementa `outerHTML` e chama `m`.
- `m` percorre todas as raízes da resposta e agenda `Oe` para cada elemento inserido.
- `Oe` chama `zt`, que processa o próprio elemento mediante `_t` e depois seus descendentes mediante `Pt`.
- `Ht` reconhece `hx-post` e instala os gatilhos correspondentes.

Fonte de todos os quatro passos: `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

Quando o emissor é o próprio alvo, sua remoção não elimina as tarefas agendadas para os elementos novos. O processamento também funciona com múltiplas raízes e OOB. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, funções `Ie`, `m`, `Ee` e `Oe`.

As duas cascas solicitam exatamente `htmx.org@1.9.10`. O navegador de teste substitui essa URL pelo vendor local. `app/templates/base.html:19`, `app/templates/base_app.html:19`, `app/core/tests/navegador_com_portas.py:90,130`. Bytes efetivamente servidos em produção [nao verificado].

## 3. O caso de 27/08

O botão **Corrigir (admin)** continua habilitado para POST após cada troca da seção, pela leitura do código. A primeira instalação vem do processamento explícito da aba Férias. As seguintes vêm do `outerHTML` nativo. `app/templates/core/_drawer_generico.html:191`, `app/templates/ferias/_secao_colab.html:1,146-166`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

A confirmação também continua instalada por evento delegado no corpo do documento. `app/templates/core/_dialogo.html:251-260`.

A mesma conclusão vale para criar e excluir período, agendar, vender dias, enviar, editar e cancelar agendamento. `app/templates/ferias/_secao_colab.html:6,60,84,101,125,130,160-166`.

O teste novo executa uma correção de datas e, após a primeira troca, um cancelamento administrativo de outro agendamento. Verifica POSTs, saldo, ausências e auditoria. Após a segunda troca, verifica a presença da mensagem e a retirada do formulário cancelado. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:222-267`.

Um terceiro POST sobre a seção resultante da segunda troca ainda não é exercitado por esse roteiro. Execução desse terceiro gesto [nao verificado].

## 4. Ouvintes irmãos

A retirada preserva os mecanismos próprios de inicialização e os eventos nativos emitidos pelo HTMX.

| Ouvinte | Conferência |
|---|---|
| `contexto-volta:conteudo` | Continua emitido após os fetches e a releitura. Os consumidores fazem restauração de posição, rotulagem e atualização de estado. `app/templates/core/_drawer_generico.html:44,179`, `app/templates/chamados/partials/_js_resolver.html:277,464-471`, `app/templates/core/_posicao_volta.html:163-169` |
| Popover | Abre por eventos próprios, observa a retirada do gatilho e devolve o painel ao nó original. `app/static/js/popover-acao.js:105-108,110-142,145-162` |
| Calendário | Navegação HTMX nativa e submissões delegadas na Resolver. `app/templates/colaboradores/calendario_partial.html:46-64`, `app/templates/chamados/partials/_js_resolver.html:422,531-604` |
| LiveCell | `scan` e `wire` próprios, incluindo reinicialização após substituir a célula. `app/static/js/live-cell.js:50-51,65-85` |
| Filtro e paginador situacional | O seu `afterSwap` continua filtrado pela rota de linhas. `app/templates/colaboradores/partials/painel_situacional.html:114-123` |
| Central | Permanecem restauração de rolagem, placar, destaque de linha e movimentação do cabeçalho do Fio. `app/templates/chamados/painel_gestao.html:304-312,369-373,589-598`, `chamados/partials/_lista_chamados.html:185-192` |
| Outros | Reabertura de painéis, filtro operacional e autofill. `app/templates/colaboradores/vincular.html:168-172`, `app/templates/escala/tipos_lista.html:127-129`, `app/templates/core/painel_operacional.html:161-167`, `app/static/js/hasner-ui.js:121` |

Um ponto conferido especificamente foi a movimentação do cabeçalho do Fio antes do settle. O parcial movido não contém emissores HTMX. `app/templates/chamados/painel_gestao.html:589-598`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:6`.

Não encontrei consumidor de produção que precise de uma segunda emissão de `htmx:afterProcessNode` para funcionar. Comportamento integral no navegador [nao verificado].

## 5. Load, revealed e polling

Censo independente dos 13 elementos com `load`.

| Elementos | Comportamento esperado |
|---|---|
| Resolver, contagem da Central, disponibilidade e pendências | Uma carga por instalação de cada elemento. `app/templates/chamados/partials/_resolver_pessoa.html:158`, `app/templates/chamados/painel_gestao.html:17`, `app/templates/colaboradores/partials/painel_situacional.html:319,323` |
| Seis sentinelas de paginação | Uma carga por offset, com atraso de 150 ms e substituição da sentinela. `app/templates/core/_painel_grid.html:6`, `_painel_lote.html:8`, `app/templates/ponto/fechamento.html:281`, `_fech_lote.html:9`, `app/templates/colaboradores/partials/painel_situacional.html:306`, `_ps_lote.html:12` |
| Fase 12x36 | Uma carga inicial, seguida por parcial sem `load`. `app/templates/colaboradores/partials/painel_vinculo.html:172-173`, `_fase_12x36.html:3` |
| Dois seletores de exportação | Uma carga inicial quando há empresa selecionada e nova carga por mudança. `app/templates/folha/exportar.html:30`, `index.html:97` |

Não encontrei produtor de `hx-trigger="revealed"` na aplicação. O vendor possui implementação própria que marca o elemento revelado. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, funções `Lt`, `gt` e `mt`.

Os cinco pontos de polling também usam implementação nativa:

- Operacional, 60 s. `app/templates/core/painel_operacional.html:147`.
- Estado da porta da folha, 5 s. `app/templates/folha/_estado_da_porta.html:1`.
- Lote de holerites, 3 s. `app/templates/holerite/_lote_progresso.html:8-9`.
- Envio de holerites, 2 s. `app/templates/holerite/_envio_progresso.html:11-13`.
- Lote de espelhos, 2 s. `app/templates/relatorios/_lote_espelho_progresso.html:12-14`.

O vendor limita o `load` pelo estado `loaded`; o polling agenda o próximo ciclo e verifica se o elemento continua conectado. Reprocessar um elemento com hash de atributos alterado pode apagar esses estados. A retirada elimina essa fonte de reinicialização. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, funções `qt`, `ot`, `_t`, `Ne` e `Le`.

Contagens individuais de todos os gatilhos em execução [nao verificado].

## 6. O texto digitado

**O dado fornecido sustenta a cura da substituição indevida do calendário.**

O teste abre o menu no primeiro `afterSwap`, digita antes do settle e exige a sobrevivência do mesmo menu, do mesmo campo e do texto. Também exige exatamente um GET e nenhum POST. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:269-304`.

O resultado fornecido das 12 repetições sem rolagem foi `OK`. O código do teste continua cobrando o estado desde a primeira resposta, inclusive depois de os pedidos sossegarem. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:282-301`.

## 7. Testes e sensibilidade [nao verificado]

| Percurso | Leitura |
|---|---|
| Resolver | A volta do ouvinte deve derrubar a contagem exata de dois calendários, um por abertura e releitura. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:124-169` |
| Situacional | A volta do ouvinte deve derrubar a contagem exata das duas rotas automáticas. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:171-196` |
| Menu | A resposta excedente retira o nó original, contrariando `det.isConnected`. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:269-304` |
| Férias | Protege o funcionamento após a retirada do ouvinte. O mutante pertinente retira o processamento explícito da aba ou o processamento nativo do swap. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:202-267` |

O placar fornecido registra queda dos cinco defeitos plantados, inclusive nas duas cascas para os quatro percursos de navegador. `x_5_placar_dos_defeitos.txt:3-7`. A asserção exata atingida em cada mutante, além do selo de abertura, e sua reexecução no commit final [nao verificado]. [nao verificado]

A troca de casca é válida para testar a infraestrutura compartilhada. A Resolver estende `base_tpl` diretamente. Central e Lista declaram `base.html` e recebem a troca do pai durante o teste. A asserção verifica qual template foi efetivamente usado. `app/templates/chamados/resolver.html:1`, `app/templates/chamados/painel_gestao.html:1`, `app/templates/colaboradores/lista.html:1`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:75-98`.

Isso prova o funcionamento dos percursos sob a casca alternativa renderizada pelo teste. Disponibilidade dessas duas telas com a casca alternativa pela renderização normal de produção [nao verificado]. [nao verificado]

**Fila 2 — lacunas da cobertura.** Faltou exercer paginação automática com múltiplos offsets no Situacional e um novo ato após a segunda troca de Férias. O teste de quiescência também não acompanha temporizadores de `load delay:150ms` ainda sem XHR. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:39-52,171-196,259-267`, `app/templates/colaboradores/partials/painel_situacional.html:306`.

O selo de prévia do lote conserva a exigência de `htmx.process` após a injeção por fetch. A alteração é textual e não muda a cobrança. `app/holerite/tests/test_selo_previa_lote.py:15-16,43-51`.

## 8. Sobras

Encontrei uma referência que descreve como vigente o reprocessamento pela casca. É o comentário da troca de plantão. `app/templates/ponto/partials/_troca_de_plantao.html:3`.

A nota do selo de prévia e o comentário da gaveta já descrevem corretamente o processamento explícito do fetch. `app/holerite/tests/test_selo_previa_lote.py:15-16`, `app/templates/core/_drawer_generico.html:35-40`.

Outras referências ao ouvinte removido como mecanismo vigente [nao verificado].

## 9. O acerto dos testes [nao verificado]

**Menu:** tirar a rolagem elimina a corrida demonstrada pelo dado raspado. A regra da interface fecha o popover quando ocorre rolagem fora dele. A função de fechamento devolve o mesmo painel ao `details`, sem limpar o valor dos campos. `app/static/js/popover-acao.js:145-157,196-198`.

Nas quatro trilhas fornecidas, houve um único calendário, o menu fechou, o campo continuou no documento e o texto permaneceu intacto. A falha era de abertura e visibilidade, conforme a asserção composta do teste. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:301`.

Uma pessoa que rolar fora do menu também pode fechá-lo. A leitura do código indica que poderá reabri-lo com o texto preservado enquanto o calendário continuar instalado. `app/static/js/popover-acao.js:110-119,145-157,196-198`. A reabertura por gesto humano [nao verificado].

Pelo diff fornecido, a regra de fechamento por rolagem já existia na main. Comparação independente do arquivo com o commit-base [nao verificado]. [nao verificado]

**Fila 3 — console do Situacional.** A igualdade integral da lista de erros continua rigorosa para erros inesperados, mas ficou dependente de exatamente dois eventos de recurso inválido. Os dois inicializadores usam a mesma URL `data:image/gif;base64,@@`, e o coletor acrescenta cada evento `Log.entryAdded` recebido. `app/templates/colaboradores/partials/painel_situacional.html:217,327`, `app/core/tests/smoke_feriado_chromium.js:194-198`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:100,197-200`.

A reutilização do recurso pode tornar essa contagem instável. Variação efetiva entre rodadas [nao verificado]. Esse é o risco mais evidente de nova queda da suíte 

[truncado em 20000 de 22314 caracteres]

## 27/12 08:25 · sessao 97edc34f9e9a · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/services/lista_resolver_lavrada.py:209

## Entrega B2

Reconstrução integral, comparação anterior ao conserto e publicação atômica construídas sobre a porta de B1. O comando simula por padrão e publica mediante `--apply`. (`app/chamados/management/commands/reconstruir_lista_resolver.py:11-31`)

A conferência estática de sintaxe dos cinco arquivos passou. Execução dos testes em PostgreSQL e dos mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Trava advisory compartilhada entre frota, pessoa e caso. `lista_resolver_lavrada.py:28-38,226-228` |
| D-2 | Transação exterior em `REPEATABLE READ`, com modo explícito de leitura. `lista_resolver_lavrada.py:230-233` |
| D-3 | Invalidação do catálogo na entrada e saída da fotografia. `lista_resolver_lavrada.py:234,259-260` |
| D-4 | HE, resposta e enriquecimento recebem o mesmo instante. `lista_resolver_lavrada.py:74-85` |
| D-5 | Montagem única, enriquecimento e publicação em lotes de 50 pessoas. `lista_resolver_lavrada.py:72-85,185-192` |
| D-6 | Comparação de chaves, duplicidades, campos, versão e completude. `lista_resolver_lavrada.py:128-173` |
| D-7 | Comparação anterior à escrita pela porta existente. `lista_resolver_lavrada.py:245-255` |
| D-8 | Transação única abrangendo todos os lotes, retiradas e controle. `lista_resolver_lavrada.py:230-260` |
| D-9 | Comando manual com simulação, aplicação e recortes. `reconstruir_lista_resolver.py:14-31` |
| D-10 | Carimbo integral registrado no selo de escritores. `app/core/tests/test_contract_escritores_estado.py:34` |

## Simulação

`reconstruir_lista_resolver` apresenta JSON com escopo, versão, instante, duração, contagens por tipo e diferenças por campo. Exemplo ilustrativo, conforme `reconstruir_lista_resolver.py:28-31` e `lista_resolver_lavrada.py:128-173`:

```json
{
  "modo": "SIMULACAO",
  "escopo": "frota",
  "versao": 1,
  "agora": "2026-12-23T15:00:00+00:00",
  "duracao_s": 1.234,
  "vivos": {"chamado": 2, "he": 0},
  "gravados": {"chamado": 2, "he": 0},
  "diferencas": {
    "chamado": {
      "faltantes": 1,
      "excedentes": 1,
      "competencia_mes": 1
    }
  }
}
```

Com `--apply`, as diferenças continuam representando o estado anterior à correção. (`lista_resolver_lavrada.py:245-255`)

## Interrupção da publicação

| Ponto da interrupção | Comportamento previsto pelo código |
|---|---|
| Trava ocupada | Termina com `OCUPADO`. `reconstruir_lista_resolver.py:27` |
| Durante leitura ou comparação | Publicação anterior preservada. `lista_resolver_lavrada.py:230-245` |
| Após escrever o primeiro lote | Rollback da transação integral. `lista_resolver_lavrada.py:185-192,230` |
| Após retirar excedentes | Rollback das inserções, atualizações e retiradas. `lista_resolver_lavrada.py:254` |
| Após gravar o controle, antes do commit | Rollback também do controle. `lista_resolver_lavrada.py:255` | [nao verificado]
| Após o commit | Fotografia integral publicada. Próxima execução compara novamente. `lista_resolver_lavrada.py:230-260` | [nao verificado]

A prova de rollback inclui exceção após o primeiro lote e encerramento do processo publicador por `SIGKILL` antes do segundo. (`app/chamados/tests/test_reconstruir_lista_resolver.py:205-255`). Resultado efetivo [nao verificado].

## RED-CERTO e mutantes

Os trechos abaixo identificam o código construído e as alterações a plantar pelo Code. A mordida efetiva na BASE e a morte dos mutantes estão [nao verificado].

| RED | Motivo esperado do vermelho na BASE | Mutante | Teste | [nao verificado]
|---|---|---|---|
| R-1 | A porta exige pessoa ou caso. BASE `lista_resolver_lavrada.py:141-142` | Interromper a enumeração após o primeiro lote. | `test_reconstruir_lista_resolver.py:52` |
| R-2 | Ausência de publicação integral. BASE `lista_resolver_lavrada.py:134-154` | Retornar quando `lotes` estiver vazio. | `test_reconstruir_lista_resolver.py:72` |
| R-3 | Comando e modo de simulação inexistentes. BASE `lista_resolver_lavrada.py:148-154` | Aplicação por padrão. | `test_reconstruir_lista_resolver.py:82` |
| R-4 | Comparador inexistente. BASE `lista_resolver_lavrada.py:111-123` | Calcular o relatório após reparar. Remover também, em mutante independente, a contagem de duplicidades da fonte. | `test_reconstruir_lista_resolver.py:103` |
| R-5 | Comparação de versão e controle inexistente. BASE `lista_resolver_lavrada.py:126-131` | Suprimir individualmente comparação da versão das linhas, do controle ou validade do carimbo. | `test_reconstruir_lista_resolver.py:128` |
| R-6 | Reconstrução em múltiplos lotes inexistente. BASE `lista_resolver_lavrada.py:150-152` | Usar `READ COMMITTED`. | `test_reconstruir_lista_resolver.py:175` | [nao verificado]
| R-7 | Concorrente integral inexistente. BASE `lista_resolver_lavrada.py:141-142` | Dispensar a trava na frota. | `test_reconstruir_lista_resolver.py:186` |
| R-8 | Concorrente integral inexistente. BASE `lista_resolver_lavrada.py:134-154` | Usar chaves advisory diferentes por modalidade. | `test_reconstruir_lista_resolver.py:196` |
| R-9 | Publicação integral inexistente. BASE `lista_resolver_lavrada.py:150-154` | Confirmar cada lote em transação independente. | `test_reconstruir_lista_resolver.py:205` |
| R-10 | Comparação integral inexistente. BASE `lista_resolver_lavrada.py:69-76` | HE consulta o relógio de parede independentemente. | `test_reconstruir_lista_resolver.py:257` |
| R-11 | Invalidação associada à fotografia inexistente. BASE `lista_resolver_lavrada.py:148-154` | Retirar a invalidação inicial ou a limpeza final, separadamente. | `test_reconstruir_lista_resolver.py:269` |
| R-12 | Comando e recorte por competência inexistentes. BASE `lista_resolver_lavrada.py:134` | Buscar excedentes considerando toda a frota. | `test_reconstruir_lista_resolver.py:312` |

### Trechos para plantar os defeitos

**R-1 — Enumeração**

Código construído (`lista_resolver_lavrada.py:81`):

```python
for inicio in range(0, len(ids), LOTE_PESSOAS):
```

Mutante:

```python
for inicio in range(0, min(len(ids), LOTE_PESSOAS), LOTE_PESSOAS):
```

**R-2 — Frota vazia**

Código construído (`lista_resolver_lavrada.py:254-255`):

```python
_persistir(lotes, existentes)
_garantir_controle(agora, controle, integral=integral)
```

Mutante:

```python
if lotes:
    _persistir(lotes, existentes)
    _garantir_controle(agora, controle, integral=integral)
```

**R-3 — Simulação**

Código construído (`reconstruir_lista_resolver.py:15`):

```python
parser.add_argument('--apply', action='store_true')
```

Mutante:

```python
parser.add_argument('--apply', action='store_true', default=True)
```

**R-4 — Comparação anterior à correção**

Código construído (`lista_resolver_lavrada.py:245`):

```python
resultado = _comparar(lotes, existentes, controle, agora)
```

Mutante, substituir o resultado retornado após a publicação por:

```python
resultado = _comparar(
    lotes, list(CasoResolverLavrado.objects.all()),
    AvisoResolver.objects.filter(chave_evento=CHAVE_CONTROLE).first(),
    agora,
)
```

Para a duplicidade, retirar separadamente a linha de `lista_resolver_lavrada.py:150`:

```python
diferentes[linha.tipo]['duplicadas_fonte'] += 1
```

**R-5 — Versão e carimbo**

Retirar individualmente as verificações construídas em `lista_resolver_lavrada.py:139-142,165-166`:

```python
if linha.versao_lista != VERSAO_LISTA:
    diferentes[linha.tipo]['versao_lista'] += 1
if not _carimbo_valido(linha.lista_lavrada_em, agora):
    diferentes[linha.tipo]['lista_lavrada_em'] += 1
```

```python
if controle.versao_controle != VERSAO_LISTA:
    diferentes['controle']['versao_controle'] += 1
```

**R-6 — Isolamento**

Código construído (`lista_resolver_lavrada.py:233`):

```python
cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, ' + modo)
```

Mutante:

```python
cursor.execute('SET TRANSACTION ISOLATION LEVEL READ COMMITTED, ' + modo) [nao verificado]
```

**R-7 — Trava integral**

Código construído (`lista_resolver_lavrada.py:226`):

```python
with publicacao_exclusiva() as pegou:
```

Mutante, importando `nullcontext`:

```python
with (publicacao_exclusiva() if individual else nullcontext(True)) as pegou:
```

**R-8 — Chave compartilhada**

Código construído (`lista_resolver_lavrada.py:226`):

```python
with publicacao_exclusiva() as pegou:
```

Mutante:

```python
with publicacao_exclusiva(CHAVE_TRAVA_LISTA + int(individual)) as pegou:
```

Adaptar a aquisição e liberação para receber a chave distinta nas linhas 31 e 38 do mesmo arquivo.

**R-9 — Commit intermediário** [nao verificado]

Código construído (`lista_resolver_lavrada.py:189-190`):

```python
for lote in lotes:
    retirar.difference_update(_gravar_lote(lote, antigas))
```

Mutante, retirar a publicação da transação exterior e substituir o laço por:

```python
for lote in lotes:
    with transaction.atomic():
        retirar.difference_update(_gravar_lote(lote, antigas))
```

A prova interrompe antes da segunda escrita, momento em que esse mutante já teria confirmado a primeira.

**R-10 — Relógio**

Código construído (`lista_resolver_lavrada.py:74`):

```python
he = gestao_he.pendentes_na_central(empresas_visiveis(), hoje=timezone.localdate(agora))
```

Mutante:

```python
he = gestao_he.pendentes_na_central(empresas_visiveis(), hoje=timezone.localdate())
```

**R-11 — Cache**

Retirar separadamente cada chamada construída nas linhas 234 e 260:

```python
invalidar_cache()
```

O teste cobre o catálogo aquecido, a alteração por outro processo e a limpeza tanto no sucesso quanto no erro. (`test_reconstruir_lista_resolver.py:269-310`) [nao verificado]

**R-12 — Alcance**

Código construído (`lista_resolver_lavrada.py:239`):

```python
existentes = list(existentes)
```

Mutante:

```python
existentes = list(CasoResolverLavrado.objects.all())
```

### Idempotência da família

A prova adicional verifica que uma segunda publicação integral conserva os campos de negócio e as PKs, avançando os carimbos. (`app/chamados/tests/test_porta_chamado_e3.py:121-135`)

Mutante correspondente em `lista_resolver_lavrada.py:178`:

```python
linha.pk = None
```

## Contagem do diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/chamados/services/lista_resolver_lavrada.py:260` | 137 | 31 |
| `app/chamados/management/commands/reconstruir_lista_resolver.py:31` | 31 | 0 |
| `app/chamados/tests/test_reconstruir_lista_resolver.py:329` | 329 | 0 |
| `app/core/tests/test_contract_escritores_estado.py:34` | 2 | 2 |
| `app/chamados/tests/test_porta_chamado_e3.py:121` | 17 | 0 |
| **Total** | **516** | **33** |

Código de produção dentro do apetite, com 168 adições. Testes e selos somam 348 adições, 98 acima da estimativa superior, incluindo as provas de concorrência, encerramento do processo e retomada. [nao verificado]

## Pendências

- RED na BASE pelo motivo correto, mutantes, suíte inteira e execução dos selos [nao verificado]. [nao verificado]
- Atomicidade, trava, isolamento e retomada efetivamente demonstrados no PostgreSQL [nao verificado].
- Duração, memória e igualdade da frota em sombra e produção [nao verificado].
- Declaração manual do comando pela sessão em `app/config/crons.py:843`, exigida pelo contrato `app/chamados/tests/test_contract_crons.py:229-255`.

LEI-AKITA: origem=app/chamados/services/resolver.py:121, testemunha=app/chamados/services/resolver_caso.py:392 e app/ponto/services/gestao_he.py:459, RED=app/chamados/tests/test_reconstruir_lista_resolver.py:52, quem-mais-le=app/chamados/views_resolver.py:251-270, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:23 · sessao 25589edff9e7 · RETRATO-PDF-CORTA-POR-QUE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e prova na sombra | onde: app/relatorios/tests/test_pdf_quebra_linha.py:63

Construção entregue na cópia do hash `4c39d35902080edc4c76fe3b31244008f16e76a7`. A execução dos REDs permanece [nao verificado].

## Decisões aplicadas [nao verificado]

- **D-1.** Retrato com quebra de Colaborador, Posto, Escala, Por quê e cabeçalhos. `app/folha/views_retrato.py:468-494`
- **D-2.** Depende de permanece `str`, com largura de 43 mm e cor do LED. Selo dos rótulos com contagem de 31 dias. `app/folha/views_retrato.py:482-494` · `app/relatorios/tests/test_pdf_quebra_linha.py:230`
- **D-3.** Férias com nomes completos e `posto.nome`, aproveitando o `select_related` existente. `app/relatorios/services.py:314-315,353-354`
- **D-4.** Férias com as cores vermelho, âmbar e cabeçalho branco em negrito. `app/relatorios/services.py:337-369`
- **D-5.** HE com largura fixa, nome e posto completos, aviso quebrável e TOTAL em negrito. `app/ponto/views.py:855-879`
- **D-6.** Inteligência com quebra das células de nome, empresa e cabeçalhos nas três listas. `app/inteligencia/views.py:565-582,619-637`
- **D-7.** Histórico com valores e rótulos quebráveis nas duas tabelas superiores. Posto pelo nome. `app/relatorios/pdf_chamados.py:65-106`
- **D-8.** Saldo para registro pela sessão no BACKLOG, conforme o censo fornecido. Registro efetivo [nao verificado].
- **D-9.** Função compartilhada extraída e reutilizada pelo relatório de colaboradores. `app/relatorios/pdf_base.py:47-59` · `app/relatorios/views.py:1458-1460`
- **D-10.** Escape único dos caracteres especiais, com quebra explícita entre segmentos dos motivos. `app/relatorios/pdf_base.py:47-59` · `app/folha/views_retrato.py:473-486`
- **D-11.** `splitLongWords=1`, altura automática, `splitInRow=1` e repetição dos cabeçalhos aplicáveis. Selo de paginação com dois registros lógicos. `app/relatorios/pdf_base.py:53-59` · `app/relatorios/tests/test_pdf_quebra_linha.py:198-228`
- **D-12.** Contrato dimensional sobre caracteres extraídos do PDF e associados à célula pelo MCID. `app/relatorios/tests/test_pdf_quebra_linha.py:63-173`

## Larguras das tabelas

Todas as medidas em mm, na ordem original das colunas.

| Tabela | Antes | Depois | Soma antes → depois |
|---|---|---|---:|
| Retrato | 26/68/48/38/60/24 | 43/68/48/38/60/19 | 264 → 276 |
| Férias | 45/32/40/22/15/26 | 85/75/40/22/15/26 | 180 → 263 |
| HE | Automática | 65/29/46/12/22/20/32/25/25 | Automática → 276 |
| Inteligência, faltosos | 90/60/25 | 90/60/25 | 175 → 175 |
| Inteligência, scores | 90/60/25 | 90/60/25 | 175 → 175 |
| Inteligência, férias | 90/55/30 | 90/55/30 | 175 → 175 |
| Histórico, identificação | 35/130 | 35/130 | 165 → 165 |
| Histórico, filtros | 40/125 | 40/125 | 165 → 165 |

Fontes das medidas `app/folha/views_retrato.py:493-494` · `app/relatorios/services.py:362-363` · `app/ponto/views.py:870-871` · `app/inteligencia/views.py:619-637` · `app/relatorios/pdf_chamados.py:77-78,100-101`.

## Conta em produção

Conforme a sonda fornecida no anexo `x_3_conta_em_producao.txt:3-22`.

| PDF | Nome | Posto | Empresa |
|---|---:|---:|---:|
| Retrato, acima da coluna original | 1/560 | 56/216 | — |
| Férias, acima da coluna original | 235/560 | 216/216 | — |
| HE, acima da largura proposta | 1/560 | 51/216 | — |
| Inteligência, cada lista | 0/560 | — | 0/4 |
| Histórico, identificação original | 0/560 | 3/216 | 0/4 |

## REDs entregues

Arquivo `app/relatorios/tests/test_pdf_quebra_linha.py`.

| Selo | Motivo esperado do RED |
|---|---|
| Linha 186 | Invasão de nome e posto no Retrato, incluindo o caso ARCOS DOURADOS |
| Linha 198 | Motivo comprido, dois donos, quebra explícita e paginação |
| Linha 230 | Largura insuficiente de Depende de |
| Linha 245 | Cortes e invasão em Férias, cores das linhas |
| Linha 267 | Cortes, aviso comprido, dimensões e TOTAL da HE |
| Linha 292 | Invasão nas três listas da Inteligência |
| Linha 307 | Invasão na identificação e nos filtros do Histórico |

O instrumento exige a presença das tabelas, integridade textual, quantidade de registros, dimensões, limites horizontais dos glifos e número de passagens auditáveis. `app/relatorios/tests/test_pdf_quebra_linha.py:63-173`

## Defeitos a plantar individualmente

Trechos literais da cura e respectivas substituições para a mutação. Execução e mordida [nao verificado].

| Local | Antes de plantar | Depois de plantar |
|---|---|---|
| Retrato:483 | `celula_texto(_l.get('_nome') or '(cadastro ausente)', _cel)` | `_l.get('_nome') or '(cadastro ausente)'` |
| Retrato:484 | `celula_texto(getattr(_l.get('_posto'), 'nome', '') or '', _cel)` | `getattr(_l.get('_posto'), 'nome', '') or ''` |
| Retrato:486 | `celula_texto(_motivo, _cel)` | `_motivo` |
| Férias:353, célula crua | `celula_texto(p.colaborador.nome or '', estilo)` | `p.colaborador.nome or ''` |
| Férias:353, corte | `p.colaborador.nome or ''` | `(p.colaborador.nome or '')[:32]` |
| Férias:354, corte | `p.colaborador.posto.nome if p.colaborador.posto else '-'` | `(p.colaborador.posto.nome if p.colaborador.posto else '-')[:20]` |
| Férias:354, posto com empresa | `p.colaborador.posto.nome if p.colaborador.posto else '-'` | `str(p.colaborador.posto or '-')` |
| HE:862, célula crua | `celula_texto(c['nome'], cel)` | `c['nome']` |
| HE:862, corte | `c['nome']` | `c['nome'][:34]` |
| HE:863, corte | `c['posto'] or '—'` | `(c['posto'] or '—')[:20]` |
| HE:865, aviso cru | `celula_texto(c['he_rotulo'] or ('%.2f' % c['he_lavrada']), cel)` | `c['he_rotulo'] or ('%.2f' % c['he_lavrada'])` |
| Inteligência:580 | `celula_texto(nome, s_normal), celula_texto(empresa, s_normal)` | `nome, empresa` |
| Histórico:77 | `[[celula_texto(k, rotulo), celula_texto(v, valor)] for k, v in ident_data]` | `ident_data` |
| Histórico:100 | `[[celula_texto(k, rotulo), celula_texto(v, valor)] for k, v in filtros_legivel]` | `filtros_legivel` |
| Histórico:67 | `colab.posto.nome` | `str(colab.posto)` |
| `pdf_base.py:59` | `splitLongWords=1` | `splitLongWords=0` |
| `pdf_base.py:50` | `return s.replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')` | `return s` |
| Retrato:494 | `43 * _mm` | `26 * _mm` |
| HE:870-871 | `Table(dados, repeatRows=1, splitInRow=1, colWidths=[w * _mm for w in (65, 29, 46, 12, 22, 20, 32, 25, 25)])` | `Table(dados, repeatRows=1, splitInRow=1)` |
| Férias:351 | `textColor=cor` | `textColor=colors.black` |
| HE:856 | `fontName='Helvetica-Bold'` | `fontName='Helvetica'` |
| Retrato:493 | `repeatRows=1` | `repeatRows=0` |
| Retrato:493 | `splitInRow=1` | `splitInRow=0` |
| HE:868 | `str(vis['totais']['minutos'])` | `str(vis['totais']['minutos'] + 1)` |
| HE:860 | `for c in vis['colabs']:` | `for c in vis['colabs'][:-1]:` |

Mutantes adicionais de auditoria.

- Suprimir a chamada `registrar_emissao_pdf(...)`, atribuindo `registro = None`. `app/relatorios/pdf_base.py:179-189`
- Introduzir na Inteligência uma chamada a `registrar_emissao_pdf` após `doc.build(story)`. O selo exige uma passagem e zero novos registros auditáveis. `app/inteligencia/views.py:645` · `app/relatorios/tests/test_pdf_quebra_linha.py:145-153`

## Consumidores

- O relatório de colaboradores e o ranking Quem cobrar reutilizam o escape compartilhado. `app/relatorios/views.py:1557,1746`
- Os dois testes consumidores foram ajustados exclusivamente na leitura da representação da célula. `app/folha/tests/test_retrato_pdf.py:382-386` · `app/folha/tests/test_gestao_folha.py:735-739`
- A verificação pública continua consumindo o hash da emissão. `app/chamados/views.py:1290-1327` · `app/relatorios/pdf_base.py:176-201`

## Contagem do diff

| Classe | Adições | Remoções | Total |
|---|---:|---:|---:|
| Produto | 81 | 43 | 124 |
| Testes | 341 | 4 | 345 | [nao verificado]

Os dez arquivos da lista fechada compõem o diff. O arquivo novo tem 333 linhas.

**Verificação estática:** análise de sintaxe Python dos dez arquivos e `git diff --check` sem erros.

**Pendente:** execução dos REDs, mutantes, testes obrigatórios, suíte, imagem mascarada da sombra e verificação efetiva da geometria. O Python disponível na cópia não possui ReportLab instalado. [nao verificado] [nao verificado]

O posto de origem foi incluído no selo. Para o maior comprimento informado pela sonda, foi utilizado um posto sintético de 47 caracteres. Identidade do posto efetivamente mais comprido e competência do incidente [nao verificado].

LEI-AKITA: origem=app/relatorios/pdf_base.py:53, testemunha=portas existentes dos cinco PDFs, RED=app/relatorios/tests/test_pdf_quebra_linha.py:63, quem-mais-le=app/relatorios/views.py:1557,1746, juizes novos=0, padrao=contratos estruturais

_7459 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
