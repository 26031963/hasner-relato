# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 06:54** · publicado em **31/12/2026 06:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 06:54 · sessao a207a00ae13b · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: aplicar a opção (b) do aval x_5 | onde: app/templates/colaboradores/vincular.html:127

## 1. Bloqueios encontrados

**B1 — A busca atrasada ainda pode repor a lista e a barra antigas.**

A guarda protege o período com gaveta aberta ou gravações pendentes. Quando ambas terminam, mas a recarga aguarda um aviso, a guarda deixa passar uma resposta de busca anterior à gravação. O HTMX pode então substituir a lista e a barra pelo retrato antigo. `app/templates/colaboradores/vincular.html:114-129`, `app/templates/colaboradores/partials/vinculos_tabela.html:24`

**B2 — A folga recusada continua aparecendo como escolhida quando há rascunho de escala.**

A condição `!vinculoAberto.sujo` impede a releitura tanto no sucesso quanto na recusa. Consequentemente, com data digitada, a caixa continua mostrando o calendário recusado e sua projeção. No sucesso, histórico e agenda continuam antigos. `app/templates/colaboradores/vincular.html:160`, `app/templates/colaboradores/partials/painel_vinculo.html:204-226,233-259`

**B3 — A troca de posto pode perder seu aviso obrigatório.**

A porta devolve uma mensagem informando até quando a escala permanece no posto anterior, com tipo `info`. A recarga espera somente recusas e mensagens do tipo `aviso`. Fechar antes da resposta permite que a mensagem seja eliminada imediatamente pela navegação. Existe teste da porta que exige exatamente esse aviso. `app/colaboradores/services/aviso_posto.py:27-29`, `app/colaboradores/views.py:463`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:72-81`, `app/templates/colaboradores/vincular.html:152-162`

**B4 — Um pedido que nunca termina impede todas as recargas sucessivas.**

O HTMX tem timeout padrão zero. A contagem sobe no envio e somente desce após `loadend`. Uma gravação posterior bem-sucedida também fica esperando indefinidamente pelo pedido anterior. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/colaboradores/vincular.html:114,144-157`

**B5 — Sessão vencida pode ser interpretada como gravação bem-sucedida.**

Posto e escala exigem autenticação. O redirecionamento para o login devolve HTML com HTTP 200. O ouvinte aceita sucesso sem `HX-Trigger` e não confere o endereço final do XHR. Assim, pode marcar uma gravação que não ocorreu e recarregar sem apresentar o motivo da recusa. `app/colaboradores/views.py:396-400,471-484`, `app/config/settings/base.py:108`, `app/core/views.py:50-81`, `app/templates/colaboradores/vincular.html:149-155`

Reprodução no navegador dos cinco caminhos e ocorrência em produção [nao verificado].

**É pela MESMA CAUSA da leitura anterior no B1.** A releitura atrasada da lista e da barra ainda existe pela porta de busca. Os outros quatro bloqueios têm causas distintas. `app/templates/colaboradores/vincular.html:114-129`

## 2. Os quatro bloqueios anteriores

| Bloqueio de x_3 | Veredito |
|---|---|
| Segundo POST perde seu alvo | Curado no caminho dos dois POSTs. A recarga aguarda ambos e o alvo da linha é procurado novamente. `app/templates/colaboradores/vincular.html:114,144-147` |
| Página canônica | Curado. O servidor calcula a página válida e o documento atualiza o endereço. `app/colaboradores/views.py:120,140-155`, `app/templates/colaboradores/vincular.html:63-68` |
| Folga desatualizada | Parcialmente curado. Gaveta limpa relida. Gaveta suja permanece com o B2. `app/templates/colaboradores/vincular.html:160` |
| Esc após editar bloco | Curado na origem. O editor é substituído no lugar onde estava. `app/templates/colaboradores/partials/agenda_edit_dia.html:215-224` |

A função anterior `relerVinculos` e seus controles de dívida e geração saíram. O painel fixo também saiu. A busca HTMX continua usando respostas parciais, de onde vem o B1. `app/templates/colaboradores/vincular.html:23-24,43-59,91-130`

Código órfão adicional não encontrado na busca pelos identificadores removidos.

## 3. Recargas

Contagem prevista pelo código, em condições normais de resposta. `app/templates/colaboradores/vincular.html:113-169`

| Caminho | Recargas integrais |
|---|---:|
| Grava, recebe a resposta e fecha | 1 |
| Grava e fecha antes da resposta | 1, após a resposta |
| Duas pessoas, com ambos os POSTs em trânsito | 1, após ambos |
| Duas pessoas, concluindo cada ciclo separadamente | 2 |
| Fecha sem gravar | 0 |
| Recusa isolada | 0 |
| Grava uma pessoa e recebe recusa da outra | 1, após o aviso |
| Escala responde «sem alterações» | 0 |

O filtro atual e a empresa são incorporados à URL. A página permanece quando válida e é ajustada quando desaparece. As coordenadas da janela e da tabela são enviadas ao restaurador da casa. `app/templates/colaboradores/vincular.html:73-79,120-124`, `app/colaboradores/views.py:120,141`, `app/templates/core/_posicao_volta.html:115-161`

A posição exata depende de continuar sendo alcançável depois da redução da lista. Execução [nao verificado].

Não há mecanismo de recargas integrais em laço. A dívida é desligada antes de `location.replace`. A gaveta aberta impede a recarga. Fechar voluntariamente com data digitada ainda descarta o rascunho, conforme a ressalva do aval. `app/templates/colaboradores/vincular.html:114-124`, `app/docs/CORTES.md:4136`

## 4. Falhas de resposta e avisos

| Falha | Contador e apresentação |
|---|---|
| Pedido interminável | Contador permanece positivo. B4. |
| Rede efetivamente interrompida | `loadend` libera a contagem. Há aviso de rede, inclusive com emissor removido. |
| HTTP 403 ou 500 | Contagem liberada. Aviso de erro da casa. |
| Sessão vencida com redirecionamento HTTP 200 | Contagem liberada, mas falso sucesso. B5. |

`app/templates/colaboradores/vincular.html:144-162`, `app/templates/core/_dialogo.html:61-77`, `app/static/js/htmx-1.9.10.min.js:1`

Os toasts da casa são removidos após 10 segundos, mais 300 ms de transição. O laço de 100 ms termina quando o aviso desaparece, a gaveta abre novamente ou deixa de existir dívida. Não identifiquei produtor normal de aviso permanente nesse container. `app/templates/core/_dialogo.html:26-45`, `app/templates/colaboradores/vincular.html:113-124`

A exceção relevante é o aviso informativo de posto, que sequer entra na espera. B3. `app/colaboradores/views.py:463`, `app/templates/colaboradores/vincular.html:159`

## 5. `vinculo.sujo` e `filtroPendente`

- A folga gravada em gaveta limpa provoca releitura do histórico e da agenda. Com `data_inicio` editada, preserva o formulário. `app/templates/colaboradores/vincular.html:101,132-135,160`
- A busca de escala, data declarada, rádios de apuração e escolha de fase estão abrangidos pelos eventos registrados. `app/templates/colaboradores/partials/painel_vinculo.html:157-191`, `app/templates/colaboradores/partials/_fase_12x36.html:34-51`, `app/templates/colaboradores/vincular.html:132-135`
- O calendário de folga é excluído expressamente. Uma segunda escolha feita enquanto a primeira gravação responde pode ser apagada pela releitura. A proteção de uma edição parcial de data ainda sem evento `input` também está [nao verificado]. `app/templates/colaboradores/vincular.html:135,160`, `app/templates/core/_data_digitada.html:1-6`
- `#fu-q` existe em toda renderização normal de Vincular. A view sempre fornece `fu` e o parcial monta o campo de busca. `app/colaboradores/views.py:142-150`, `app/templates/core/_filtro_campos.html:135-145`
- Com filtro pendente e sem gravação, o fechamento repete a busca. Com gravação, a recarga incorpora os valores atuais dos campos. Resta a corrida do B1. `app/templates/colaboradores/vincular.html:115-129`

## 6. Editor do dia

Os três chamadores de `recarregarModalEditDia` foram adaptados ao terceiro argumento.

- Adicionar bloco. `app/templates/colaboradores/partials/agenda_edit_dia.html:187`
- Remover bloco. `app/templates/colaboradores/partials/agenda_edit_dia.html:209`
- Colar intervalo. `app/templates/colaboradores/partials/agenda_edit_dia.html:277`

A substituição preserva o pai do editor, inclusive dentro da gaveta usada pelo Retrato e pela Gestão da Folha. A resposta tardia encontra uma guarda contra editor removido ou gaveta fechada. `app/templates/colaboradores/partials/agenda_edit_dia.html:215-224`, `app/templates/folha/_retrato_o_que_fazer.html:78-85`

Execução pelos demais leitores [nao verificado].

## 7. Aval literal

### Proibido

| Texto do aval | Conferência |
|---|---|
| mudar o que o painel do vinculo grava, recusa ou pergunta | As portas e seus escritores permanecem. A apresentação da recusa e do aviso tem B2, B3 e B5. `app/colaboradores/views.py:226-309,396-545` |
| tocar em escala, posto ou folga de alguem | Intervenção em produção [nao verificado]. |
| regra nova de vinculo | Ausente no diff de produto fornecido. `app/templates/colaboradores/vincular.html:113-169` |
| mudar o que o Painel Situacional mostra ou quem o abre | Condição preservada. `app/colaboradores/views.py:137-139` |
| CSS novo onde a casa ja tem classe | Dimensionamento da tabela e camadas existentes ajustados. `app/templates/colaboradores/vincular.html:6`, `app/templates/colaboradores/partials/agenda_edit_dia.html:8` |
| migration | Ausente do anexo x_2. |
| mexer em ponto/, folha/ ou motor | Ausente dos caminhos alterados no anexo x_2. |

Texto conferido em `app/docs/CORTES.md:4142`.

### Pronto

| Texto do aval | Situação |
|---|---|
| o caso de origem no navegador, em 1920, 1366 e 375 de largura | Roteiro presente. `app/colaboradores/tests/test_vincular_ui_filtros.py:191-220` |
| cada pilula com o numero igual ao da lista, sozinha e somada a outra | Provas presentes. `app/colaboradores/tests/test_vincular_ui_filtros.py:78-100` |
| os sete enderecos antigos | Prova presente. `app/colaboradores/tests/test_vincular_ui_filtros.py:116-132` |
| no passo 2, trocar o posto, a escala e a folga pela gaveta, com o mesmo resultado gravado de hoje e uma recusa mostrada | Escritores preservados e provas escritas. Restam B1 a B5. `app/colaboradores/tests/test_vincular_ui_gaveta.py:179-217,228-236` |
| e as provas de hoje do vinculo verdes, com a troca que o (5) diz | Afirmações dos dois testes nomeados permanecem. Resultado verde [nao verificado]. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:421-460`, `app/colaboradores/tests/test_smoke_data_digitada.py:99-119` |
| nenhum emoji na barra, na lista e na linha | SVGs presentes. `app/templates/core/_barra_gestao.html:68`, `app/templates/colaboradores/partials/vinculo_row.html:12,32-45` |

Texto conferido em `app/docs/CORTES.md:4143`.

## 8. O que mudou nas provas

- Os novos testes cobrem recarga, página canônica, posição e dois POSTs pendentes. `app/colaboradores/tests/test_vincular_ui_gaveta.py:38-78`
- A folga ganhou verificação efetiva do histórico, da agenda e da recusa com gaveta limpa. Falta a recusa com rascunho. `app/colaboradores/tests/test_vincular_ui_gaveta.py:87-102`
- O editor ganhou prova após adicionar bloco. `app/colaboradores/tests/test_vincular_ui_gaveta.py:115-119`
- Perderam-se as afirmações explícitas da identidade da gaveta B enquanto A responde e da preservação do aplicativo OK após recusa de posto. Os novos casos conferem outros resultados. `app/colaboradores/tests/test_vincular_ui_gaveta.py:60-78,86-100`, anexo x_1_volta.diff.

## 9. Teto

A contagem de linhas adicionadas no diff integral de produto fornecido em x_2 resulta em **119/120**.

| Arquivo | Adições |
|---|---:|
| `views.py` | 7 |
| `agenda_edit_dia.html` | 16 |
| `agenda_modal.html` | 7 |
| `vincular.html` | 89 |
| **Total** | **119** |

O teste da gaveta tem 236 linhas. A volta acrescentou 40 linhas líquidas nesse arquivo, compatíveis com a passagem de 200 para 240 informada nos anexos x_1, x_3 e x_4. `app/colaboradores/tests/test_vincular_ui_gaveta.py:236`

A medição independente contra `a577061da5` ficou [nao verificado], pois a cópia não contém o repositório Git.

## 10. Fila — cinco itens

1. Resposta perdida depois de gravar no servidor e cabeçalho de confirmação inválido. Ocorrência real [nao verificado]. `app/templates/colaboradores/vincular.html:149-153`
2. Proteção de data parcialmente digitada antes de haver evento de alteração. `app/templates/core/_data_digitada.html:1-6`
3. Isolamento de foco e confirmação ao fechar com rascunho, esta última expressamente admitida na fila. `app/templates/core/_drawer_generico.html:87-101`, `app/docs/CORTES.md:4136`
4. Reposição das afirmações retiradas dos testes e cobertura dos demais caminhos de resposta. `app/colaboradores/tests/test_vincular_ui_gaveta.py:60-102`
5. Prova complementar de posição horizontal e vertical em recortes de tamanhos diferentes. `app/colaboradores/tests/test_vincular_ui_gaveta.py:42-57,122-128`

Pista, fotos, suíte e aviso de entrega permanecem [nao verificado], conforme a exclusão expressa do portão nesta leitura. [nao verificado]

O B1 satisfaz a condição da opção (b) do aval fornecido. Os demais achados reforçam o bloqueio pelo princípio de `CLAUDE.md:166-173`. O acerto isolado do estado do aplicativo está presente nas três renderizações de linha. `app/colaboradores/views.py:450-451,461-462,495-496`

PERGUNTAS DE LEI: 0

## 31/12 06:54 · sessao 5d22aff4a9ae · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: dossie da peca 1 apos liberacao da trava | onde: CLAUDE.md:24 [nao verificado]

**Peça 1**

- (1.1) Verde. Emenda a atualização da lista. Observação 1: o servidor já marca a leitura antes de entregar a conversa. A falha da resposta preserva a linha na tela. `app/chamados/views.py:1035`
- (1.2) Verde. Observação 2: manter pessoas lidas na lista é a exceção expressa à L1 e ao corte anterior, preservando a contagem de não lidas. `app/docs/LEIS-UI.md:12`, `app/docs/CORTES.md:4017`
- (1.3) Verde. A marca solicitada complementa o destaque da conversa. `app/docs/CORTES.md:4517`
- (1.4) Verde. Corrige a preservação insuficiente da rolagem. `app/templates/chamados/painel_gestao.html:318`
- (1.5) Verde. Preserva telefone, abertura da pessoa e botão Abrir fio. `app/templates/chamados/partials/_lista_resumo.html:84`
- (1.6) Verde. Observação 3: preservar a medida universal das pílulas e aplicar a quebra excepcional prevista no aval. `app/docs/CORTES.md:4359`

**Peça 2**

- (2.1) Verde. A exceção parcial à L6 está expressa. Observação 4: a prova das medidas dos campos da Central fica na peça 2, conforme a emenda ao MODELO. `app/docs/LEIS-UI.md:68`, `app/docs/CORTES.md:4547`
- (2.2) Verde. Preserva o contrato dos oito campos e o aplicador atual. `app/chamados/views.py:853`
- (2.3) Verde. Colunas continua condicionado à visão Detalhada e Resolver ao direito existente. `app/templates/chamados/painel_gestao.html:217`
- (2.4) Verde. Ajuste localizado no quadro e na altura da lista. `app/templates/chamados/painel_gestao.html:260`
- (2.5) Verde. O número já conta pessoas. A remissão ao (1.6) conserva sua exceção de largura. `app/chamados/services/painel.py:242`
- (2.6) Verde. Observação 5: o título da janela conserva o emoji existente por determinação expressa do aval. `app/templates/colaboradores/partials/botao_painel_situacional.html:26`
- (2.7) Verde. O balão existe no sprite e a troca do retrato está autorizada. `app/templates/includes/icons.html:47`

**Conferência geral**

- Nenhuma contradição interna identificada no aval fornecido. [nao verificado]
- Observação 6: o selo de front deve cobrir as duas cascas ou demonstrar o grafo de includes. `.claude/skills/front-ui/SKILL.md:16`
- Observação 7: liberação da trava, medidas no navegador e situação em produção [nao verificado]. Aval novo conferido pelo anexo textual fornecido.

## 31/12 06:54 · sessao 62a19a69eeb3 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: corrigir a aparência no retorno da regularização | onde: app/colaboradores/views.py:3349

## 1. Gaveta

A volta resolve a paginação nas três telas. Central, Vincular e Painel Operacional incluem a mesma gaveta. `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`

| Situação | Resultado pela leitura |
|---|---|
| Primeira carga, inclusive fechada | Capacidade igual ao número de linhas recebidas. |
| Chegada de cada lote | Filtro reaplicado e capacidade atualizada. |
| Saúde escondida | Capacidade independente da altura da aba. |
| Aplicar filtro | Todas as linhas aprovadas disponíveis. |
| Limpar filtro | Todas as linhas recebidas novamente disponíveis. |
| Trocar período ou empresa | Fragmento substituído, com novo total e nova capacidade. |

`app/templates/colaboradores/partials/painel_situacional.html:43-81,115-162,166-188,219`

O rótulo informa quantas linhas passaram pelo filtro e, enquanto chegam lotes, informa também o total publicado pelo servidor. A rolagem permanece no corpo da gaveta. `app/templates/colaboradores/partials/painel_situacional.html:130-154`, `app/templates/colaboradores/partials/botao_painel_situacional.html:29`

Execução real e consistência dos números de produção [nao verificado].

## 2. Antes das fatias

Pelas linhas retiradas em x_2, a medição antiga recaía em `tab.parentElement` na gaveta. Com a tabela aberta, essa caixa crescia com o conteúdo, permitindo a lista inteira por rolagem. A volta torna esse comportamento explícito, inclusive quando Saúde está escondida. `app/templates/colaboradores/partials/painel_situacional.html:79-96`

A empresa comprida passa a aparecer abreviada visualmente, com o nome integral no atributo `title`. É uma consequência da aparência de tabela autorizada. `app/templates/colaboradores/partials/_ps_linha.html:9`, `app/static/css/hasner-ponto.css:442-468`

## 3. Setas

As duas permanecem visíveis, com opacidade 0,3. Os cliques executam o paginador, que limita a página a zero. Na situação antiga de lista inteira, o efeito era equivalente. `app/templates/colaboradores/partials/painel_situacional.html:139-162,261-263`

## 4. Página inicial e o caminho restante

A página inicial conserva sua caixa de medição e a repaginação na abertura. `app/templates/core/dashboard2.html:10,100`, `app/templates/colaboradores/partials/painel_situacional.html:81-96`

O seletor retirado procurava um ancestral, enquanto o `overflow:auto` da tabela está num descendente. `app/templates/colaboradores/partials/painel_situacional.html:277-278`

**B1 — Regressão de aparência na porta de regularização.**

- O formulário de regularização executa um POST convencional. `app/templates/colaboradores/partials/_form_regularizar.html:2-26`
- O sucesso redireciona diretamente ao Painel Situacional, cuja view devolve o fragmento. Esse é o caminho que ainda alcança `tab.parentElement`. `app/colaboradores/views.py:3349,3057`, `app/templates/colaboradores/partials/painel_situacional.html:83`
- x_2 retirou as medidas inline da tabela e dos filtros. Nesse retorno direto, o fragmento não carrega a folha CSS que contém as medidas substitutas. A folha é carregada pela base. `app/templates/colaboradores/partials/painel_situacional.html:235-254,286-304`, `app/templates/base.html:17`

A regressão é identificável na resposta HTML dessa porta. Sua aparência efetiva no navegador [nao verificado]. Classifico como bloqueio pelo PRINCÍPIO. `CLAUDE.md:166-171`

## 5. Retirada do `__psPaginar` na abertura

Correta para a gaveta. A capacidade deixou de depender de qualquer medida geométrica. A instalação do fragmento e cada chegada de lote acionam o paginador mesmo com a gaveta fechada. `app/templates/colaboradores/partials/painel_situacional.html:81,115-128,219`

## 6. Prova

As afirmações anteriores ainda aplicáveis foram conservadas. Altura de 28 px, GPS de 20 px, primeira instalação, chegada com Saúde escondida e atualização do total para 55. As afirmações dependentes de paginação por altura foram substituídas pelo comportamento autorizado. `app/core/tests/test_modelo_da_casa.py:132-142`

**Fila 1 — Cobertura da integração.** A prova usa somente Vincular como origem da gaveta e instala os fragmentos artificialmente. A troca real de período ou empresa nas três origens permanece sem prova específica de navegador. `app/core/tests/test_modelo_da_casa.py:118-130`

## 7. Proibido e Pronto

| Cláusula | Conferência |
|---|---|
| Desenho novo | Medidas autorizadas, ressalvado B1. `app/static/css/hasner-ponto.css:342-348,427-470` |
| Número, filtro, ordem, endereço, texto ou direito | Preservados nos caminhos examinados. `app/ponto/views.py:2255-2330,2363-2378`, `app/colaboradores/views.py:2925-3064` |
| PDF, menu do alto, aplicativo, motor e migration | Ausentes das alterações de x_2 fornecidas. |
| Aparência de outra tela | Mudanças apresentadas restritas às peças autorizadas, ressalvado B1. |
| Caso de origem a 1920 e 1366 | Prova escrita. `app/core/tests/test_modelo_da_casa.py:64-94,117-142` |
| Tab e Enter nos sete contadores | Prova escrita. `app/core/tests/test_modelo_da_casa.py:96-104` |
| Barra byte a byte | Prova preservada. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:522-535` |
| Dois testes antigos de Ausências | Alterações restritas aos seletores. `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57` |
| Fotos, pista, suíte e aviso na subida | [nao verificado] | [nao verificado]

## 8. Teto

A conta final confere com x_2 e o teste presente na cópia. [nao verificado]

| Rubrica | Entregue | Teto atualizado |
|---|---:|---:|
| Produto | 94 | 103 |
| Teste | 172 | 175 | [nao verificado]
| Lei | 13 | Fora do teto |

Testes: 166 linhas do teste novo, mais 6 dos antigos. `app/core/tests/test_modelo_da_casa.py:166`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:66`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57`

Lei: `app/docs/LEIS-UI.md:215-227`.

Confirmação por Git [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 06:50 · sessao d0f800b2e0c4 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/ponto/calculador/pausa_janela.py:80

### Cura

- **Q-1.** Restaurada a guarda de `intervalo_indenizavel` para pausas fixa e por duração, preservando `pausa_devida` e a pausa batida. `app/ponto/calculador/pausa_janela.py:76`, `:80`, `:100`.
- **Q-2.** Geradora nula passa a permitir a pendência de confirmação, preservando o tratamento da célula alheia. `app/ponto/calculador/pausa_janela.py:89`.

### Teto conferido

| Arquivo | Linhas inseridas | Teto |
|---|---:|---:|
| `app/ponto/calculador/pausa_janela.py:80` | 4 | 4 |
| `app/ponto/tests/test_o280_bateria_da_lei.py:6641` | 8 | 14 |

`git diff --numstat HEAD` conferido. `git diff --check HEAD` passou. [nao verificado]

### RED na bateria da lei

Referências em `app/ponto/tests/test_o280_bateria_da_lei.py`.

| Caso | BASE, por leitura | Esperado | Linha |
|---|---|---|---:|
| 13 marca sem trilha | 181 min, desconto de 60 | 241 min, sem pausa nem pendência | 6642 |
| Fixa marcada confirmada | 480 min | 540 min, sem pausa nem pendência | 6672 |
| Fixa marcada sem confirmação | 540 min, com pendência | 540 min, sem pendência | 6673 |
| Sem geradora | 540 min, sem pendência | 540 min, com pendência | 6674 |
| Fixa não marcada | 480 min | 480 min | 6678 |
| Célula alheia | 540 min, sem pendência | 540 min, sem pendência | 6666 |

Os motivos dos REDs decorrem da ausência da guarda e da comparação restrita à geradora na BASE. `app/ponto/calculador/pausa_janela.py:80`, `:88`.

### Quatro defeitos a plantar

Todos em `app/ponto/calculador/pausa_janela.py`. Os casos pertencem a `V3PausaJanelaTest.test_casos_da_lei`.

| Mutante | Linha | Trecho literal | Troca | Caso que deve cair |
|---|---:|---|---|---|
| M1 | 80 | `not getattr(te, 'intervalo_indenizavel', False)` | `(not getattr(te, 'intervalo_indenizavel', False) or fonte_cadastro == 'duracao declarada')` | 13, linha 6642 |
| M2 | 80 | `not getattr(te, 'intervalo_indenizavel', False)` | `(not getattr(te, 'intervalo_indenizavel', False) or fonte_cadastro == 'janela declarada')` | Fixa marcada, linhas 6672 e 6673 |
| M3 | 89 | `cel.escala_geradora_id in (None, ec.pk)` | `cel.escala_geradora_id == ec.pk` | Sem geradora, linha 6674 |
| M4 | 89 | `cel.escala_geradora_id in (None, ec.pk)` | `True` | Célula alheia, linha 6666 |

Dif entregue na cópia. Execução dos REDs, mutantes e suíte pela sessão [nao verificado]. [nao verificado]

**Perguntas de lei:** 0.

## 31/12 06:47 · sessao b9a276a26953 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir test_paginacao_e_lote | onde: app/templates/colaboradores/partials/painel_situacional.html:83

**V-4.** Retirada a gaveta da caixa de medição.

- `[style*="overflow:auto"]` saiu. A caixa com esse estilo é descendente de `tab-saude` (`painel_situacional.html:277-278`).
- `parentElement` ficou. O POST de regularização redireciona diretamente ao fragmento, fora das duas cascas (`app/colaboradores/views.py:3349`).
- A página inicial conserva sua caixa e seu cálculo (`app/templates/core/dashboard2.html:100`, `painel_situacional.html:83-96`).

**V-5.** Retirada a chamada de `__psPaginar` na abertura (`botao_painel_situacional.html:38-41`). O arquivo está idêntico ao anterior à fatia.

A primeira carga e a chegada dos lotes já acionam a paginação, inclusive com a gaveta fechada (`painel_situacional.html:219,75,81,115-154`).

**Teto conferido:** produto +1/-2, testes +0. Diff entregue na cópia, sem commit. [nao verificado]

**RED existente:** apagar a linha 81 deve derrubar a exigência de 30 linhas em `app/core/tests/test_modelo_da_casa.py:135`.

Suíte, mutante e resultado visual [nao verificado]. [nao verificado]

## 31/12 06:45 · sessao 68c07b5eb2cc · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e suíte | onde: app/templates/colaboradores/vincular.html:113

Diff entregue na cópia, em três arquivos. `git diff --check` passou. Navegador, RED executado, mutantes e suíte permanecem [nao verificado]. [nao verificado]

### H-1 a H-7

| Decisão | Implementação |
|---|---|
| H-1 | Retirada da releitura em pedaços. `vincular.html:113-130` |
| H-2 | Recarga integral com filtros atuais, endereço canônico e `_posicao_volta`. `vincular.html:44,63-85,120-124` |
| H-3 | Contagem dos POSTs em trânsito e espera pelo fechamento da gaveta. `vincular.html:114,138-169` |
| H-4 | Recarga condicionada à retirada do aviso de recusa. `vincular.html:117-118,154-159` |
| H-5 | Releitura da folga condicionada à existência de edição pendente. `vincular.html:101,132-135,160` |
| H-6 | Editor substituído na posição original, com guarda contra resposta tardia. `agenda_edit_dia.html:215-224` |
| H-7 | Lambda captura `trocar` pelo argumento padrão. `test_vincular_ui_gaveta.py:186` |

### Teto acumulado

Medição por `git diff --numstat a577061da524d5cfd71c5ebdda9b0f71a5d7f78b`.

| Categoria | Base | Entrega | Teto |
|---|---:|---:|---:|
| Produto | 92 | **119** | 120 |
| Testes | 200 | **240** | 240 | [nao verificado]

### RED e oito defeitos a plantar

Resultados esperados escritos nos roteiros antes da alteração do produto. Eficácia dos mutantes [nao verificado].

| Prova esperada | Arquivo e trecho literal | Mutante | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 1. Uma recarga, 29 pessoas e posição preservada | `vincular.html:44` — `data-volta-scroll` | Retirar o atributo | `test_a_origem_posto_barra_linha_ate_fechar`, caso normal |
| 2. Página 2 desaparece e endereço acompanha | `vincular.html:68` — `history.replaceState(history.state, '', url);` | Retirar a instrução | Mesmo teste, subcaso `pagina` | [nao verificado]
| 3. A e B gravados, uma recarga após ambas as respostas | `vincular.html:114` — `gravacoesPendentes \|\|` | Retirar a condição | `test_dois_posts_tardios_e_recusa_lida`, subcaso `False` |
| 4. Fechar sem gravar produz zero recargas | `vincular.html:116` — `if (!gravouVinculo) return;` | Retirar a guarda | `test_f_larguras_e_fechar_sem_gravar` |
| 5. Recusa tardia permanece visível até sair | `vincular.html:117` — `if (avisoPendente?.isConnected)` | Trocar por `if (false)` | `test_dois_posts_tardios_e_recusa_lida`, subcaso `True` |
| 6. Folga sem rascunho atualiza histórico e agenda | `vincular.html:160` — `(tipo !== 'folga' \|\| !vinculoAberto.sujo)` | Trocar por `(tipo !== 'folga')` | `test_folga_limpa_rele_historico_e_recusa` |
| 7. Folga com data digitada preserva o rascunho | `vincular.html:160` — `(tipo !== 'folga' \|\| !vinculoAberto.sujo)` | Trocar por `true` | `test_b_escala_equivale_ao_post_folga_e_recusa` |
| 8. Esc fecha a gaveta após adicionar bloco | `agenda_edit_dia.html:224` — `old.replaceWith(modal, s);` | Trocar por `old.remove(); document.body.append(modal, s);` | `test_e_camadas_e_escape` |

### Provas da BASE que mudaram de afirmação

- `test_a_origem_posto_barra_linha_ate_fechar` passa a exigir recarga integral e restauração da posição. `test_vincular_ui_gaveta.py:40-58,179-190`
- `test_b_escala_equivale_ao_post_folga_e_recusa` divide a prova de folga entre gaveta limpa e gaveta com rascunho. `test_vincular_ui_gaveta.py:80-102,198-217`
- `test_h_resposta_antiga_nao_apaga_a_barra_nova` e `test_lista_tarde_preserva_nova_gaveta_e_rele_ao_fechar` cedem lugar à prova dos dois POSTs pendentes e da recusa tardia. `test_vincular_ui_gaveta.py:60-78,228-236`
- `test_e_camadas_e_escape` passa a adicionar efetivamente um bloco antes do Esc. `test_vincular_ui_gaveta.py:115-119`

A sonda preserva etapa e número de cargas no `sessionStorage`. `test_vincular_ui_gaveta.py:25-26,55-57`

**PERGUNTAS DE LEI: 0**

## 31/12 06:34 · sessao 613f8353610f · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: fechar o clique tardio após releitura com novos postos | onde: app/templates/core/partials/_supervisores_script.html:459

## Bloqueio

**B1 — A releitura ainda pode trocar os postos atingidos pelo mesmo botão Vincular 1, dentro do mesmo lado.**

Sequência permitida pelo código:

1. Ana está escolhida. A busca mostra somente P em Sem supervisor. A pessoa aperta Vincular 1.
2. O servidor confirma. P sai da lista e o botão desaparece.
3. Outro operador tira Q de Bruno. Q também corresponde à busca.
4. A releitura chega, instala o HTML novo e volta a mostrar Vincular 1, agora para Q.
5. O segundo clique atrasado recolhe os postos da lista nova e vincula Q a Ana.

O servidor aceita porque o pedido contém o dono atual de Q. A conferência de concorrência funciona, mas o pedido já nasceu com um posto diferente daquele apresentado quando a pessoa começou a clicar.

Referências: `app/templates/core/partials/_supervisores_script.html:74`, `:279`, `:378`, `:459`; `app/colaboradores/services/estrutura.py:330`.

A prova acrescentada mantém vazio o lado Sem supervisor após a releitura. Falta o caso em que ele recebe outro posto durante a operação. `app/core/tests/test_smoke_supervisao_campo.py:533`.

Sequência demonstrada pela leitura do código. Reprodução no navegador [nao verificado]. Enquadra-se no bloqueio por bug no caminho da fatia de `CLAUDE.md:166`.

## Conferência dos nove itens

| Item | Resultado |
|---|---|
| 1. Férias | As três consultas usam o mesmo juiz e a data local. Canceladas ficam fora, futuras ficam fora, início e término hoje entram. Agendamento concluído com datas vigentes também entra. `app/ferias/services.py:49`, `:59`; `app/core/views_supervisao_campo.py:75`, `:219`; `app/colaboradores/services/contas_setores.py:445`. |
| 2. Supervisor em férias | Conserva os postos, permanece na lista e pode passá-los. Com conta ativa e cadastro ativo, continua elegível para receber. A regra anterior de atribuição permanece. `app/core/views_supervisao_campo.py:58`, `:73`, `:172`; `app/colaboradores/services/estrutura.py:452`; `app/core/tests/test_supervisao_campo.py:198`. |
| 3. Cliques atrasados | Proteção parcial. Permanece B1. `app/templates/core/partials/_supervisores_script.html:339`, `:459`. |
| 4. Escolha vazia | Guarda central impede que destino vazio vire retirada. A porta de retirada aceita pedidos válidos com dono conferido, portanto a guarda da tela é necessária. `app/templates/core/partials/_supervisores_script.html:340`; `app/core/views_supervisao_campo.py:161`; `app/colaboradores/services/estrutura.py:330`. |
| 5. Recorte | Abertura e mudança de busca ou praça permitem troca automática. Releitura, gravação e Desfazer preservam o lado. Praça desaparecida limpa o filtro e preserva o lado, podendo ampliar a lista atingida por B1. `app/templates/core/partials/_supervisores_script.html:34`, `:39`, `:47`, `:283`. |
| 6. Habilitar | A seleção da pessoa habilitada e a restauração da escolha anterior em caso de falha estão presentes. `app/templates/core/partials/_supervisores_script.html:415`, `:418`. |
| 7. Consultas | Uma consulta de férias em lote na página e uma subconsulta na busca. A porta pergunta sob as travas de revisão, colaborador e ligações. `app/core/views_supervisao_campo.py:77`, `:221`; `app/colaboradores/services/contas_setores.py:437`. |
| 8. Provas antigas | As substituições correspondem às mudanças pedidas. A prova de Habilitar voltou a exigir a seleção automática. `app/core/tests/test_supervisao_campo.py:198`, `:632`, `:774`; `app/core/tests/test_smoke_supervisao_campo.py:194`, `:754`. |
| 9. Proibido e teto | Conferem pelos diffs fornecidos. A medição do Git da cópia está [nao verificado]. |

### Ordem das respostas e proteção de cada ato

| Ato | O que acontece |
|---|---|
| Vincular individual, Vincular todos e tirar | A fila serializa os POSTs e elimina pedidos idênticos pendentes. O servidor recusa um dono visto que mudou. B1 permanece quando o botão já recolhe a lista nova. `app/templates/core/partials/_supervisores_script.html:339`, `:355`, `:459`; `app/colaboradores/services/estrutura.py:330`. |
| Arrastar | Guarda os postos da origem e limpa o arrasto após soltar. A mudança concorrente do dono é conferida na porta. `app/templates/core/partials/_supervisores_script.html:500`, `:538`; `app/colaboradores/services/estrutura.py:330`. |
| Desfazer | Impede gravações simultâneas e exige que o ato desfeito continue sendo o último. `app/templates/core/partials/_supervisores_script.html:173`; `app/colaboradores/services/estrutura.py:341`. |
| Habilitar | Ocupa a tela, espera a fila, confirma código e pessoa e relê. `app/templates/core/partials/_supervisores_script.html:396`, `:405`. |
| Releituras invertidas | Descarta respostas anteriores à última leitura iniciada. `app/templates/core/partials/_supervisores_script.html:246`, `:255`. |

### Proibido conferido

Pelos diffs fornecidos:

- Segunda função de gravação de dono ausente. Permanece o escritor de `app/colaboradores/services/estrutura.py:280`.
- Gaveta do posto preservada. A consulta de seus destinos continua com `com_situacao=False`. `app/core/views_supervisao_campo.py:110`.
- Elegibilidade para receber postos preservada. `app/colaboradores/services/estrutura.py:452`.
- Juiz de férias reutilizado. `app/ferias/services.py:49`.
- Nenhuma migration, alteração em `ponto/`, `folha/`, `escala/`, aplicativo, CSS ou `app/static/js/` consta dos anexos. Diff integral contra a base [nao verificado].
- Nenhuma criação de conta ou mudança de posto em produção demonstrada pelos dados fornecidos. [nao verificado].

**Teto:** contei nos anexos 30 adições de produto e 117 de testes, dentro de 45 e 120. A cópia disponível não contém metadados Git para confirmar a medição contra a base. [nao verificado]. [nao verificado]

## Fila

1. Sem supervisor escolhido, o arrasto antigo ainda pode acender o quadro da direita como destino aceitável. `mover` impede a gravação, mas a indicação visual promete uma ação que será recusada. `app/templates/core/partials/_supervisores_script.html:512`, `:533`, `:340`.
2. As provas novas cobrem férias vigentes, canceladas e futuras. Falta exercitar explicitamente os limites de início e término hoje nas três portas. A inclusão de ambos os limites está correta no juiz. `app/core/tests/test_supervisao_campo.py:804`; `app/ferias/services.py:53`.

RED, mutantes, suíte, fotos, bateria e dados efetivos de produção [nao verificado]. Não os contabilizei como bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 06:34 · sessao c7cf1edc1fc4 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir endereço legado e transição de deploy | onde: app/templates/escala/_tipos_resultado.html:106

## Bloqueios

**B1 — O endereço navegável perdeu a utilidade sem JavaScript.** Antes, a resposta de `painel=<id>` trazia as pessoas em HTML visível. Agora ficam dentro de um `<template>` inerte, cuja abertura depende exclusivamente do JavaScript. O contador anuncia N pessoas, mas o endereço aberto sem JavaScript não mostra nenhuma. Regressão do endereço legado exigido pelo item 7 do aval. (`app/templates/escala/_tipos_resultado.html:106`, `app/templates/escala/tipos_lista.html:125-135`, `app/docs/CORTES.md:4137`)

**B2 — Incompatibilidade entre template novo e processo Python antigo.** Durante a janela entre merge e deploy, a view anterior entrega `grupos_painel`, enquanto o template novo espera `quem_usa`. O clique pede `formato=gaveta`, que a view anterior ignora, devolvendo uma página inteira. A gaveta recebe essa página sem encontrar `#quem-usa`. No sentido inverso, uma página antiga ainda aberta faz o pedido HTMX, recebe o `<template>` novo e não possui o código que o abre. A própria prova anterior documenta essa janela de deploy. (`app/escala/views.py:425`, versão anterior no anexo x_1, `app/templates/escala/tipos_lista.html:103-135`, `app/templates/escala/_tipos_resultado.html:106`, `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:62`)

Ambos se enquadram como regressão ou entrega obrigatória comprometida pelo PRINCÍPIO. (`CLAUDE.md:166-168`)

## 1. Mesmas pessoas

| Caso | Conferência estática |
|---|---|
| Escala comum, mãe e sem mãe | Contador e gaveta consomem `pessoas[pk]`. A mãe contextual fica fora da contagem. `views.py:450`, `_tipos_resultado.html:30-36,98` |
| Quem usa | Usa todo o conjunto elegível, agrupado por escala. `views.py:411-426` |
| Modelo, praça, posto, carga e uso | Todos passam pelo leitor existente antes do agrupamento. `views.py:290-355` |
| Busca | O anúncio e a gaveta de busca usam `dados['encontrados']`. `views.py:412,493` |
| PDF | Achata exatamente os grupos apresentados na gaveta. Título e quantidade saem dessas linhas. `views.py:427-428,477-482` |

Não encontrei divergência de contagem ou ordem para dados estáveis, fora dos B1 e B2. Cada pedido HTTP relê os vínculos vigentes, portanto alterações entre pedidos podem modificar o resultado. (`app/escala/views.py:443-450`)

## 2. Recorte do supervisor

- Os três formatos passam pela mesma autorização e pelo mesmo leitor. Os vínculos fora dos postos visíveis são descartados antes do agrupamento. (`app/escala/views.py:438-450,254-257`, `app/escala/escopo.py:8-25`)
- Uma escala fora do catálogo permitido produz seleção vazia e título genérico. (`app/escala/views.py:413-428`)
- O link da ficha exige a mesma ação `ver_cadastro` que a própria ficha. (`app/escala/views.py:433`, `app/templates/escala/_quem_usa.html:12`, `app/colaboradores/views.py:562-573`)

Não identifiquei ampliação do recorte pela nova gaveta ou PDF. A execução da prova do supervisor permanece [nao verificado].

## 3 e 4. Endereço, navegador e gaveta

- Carga inicial e troca HTMX com `painel` funcionam pelo código novo. Painel inexistente, inválido ou vazio de pessoas apresenta zero pessoas. (`app/templates/escala/tipos_lista.html:125-135`, `app/escala/views.py:410-436`, `app/templates/escala/_quem_usa.html:19`)
- `numeroAberturaDrawer` pertence à casa. Respostas aposentadas são descartadas, erros da rede aparecem no corpo e Esc fecha a gaveta. (`app/templates/core/_drawer_generico.html:12-52,87-100`)
- O clique comum intercepta o endereço. Ctrl, Shift, Meta e Alt preservam a navegação nativa. (`app/templates/escala/tipos_lista.html:113-120`)
- O foco retorna ao acionador conectado. A volta pelo navegador com página persistida provoca recarga. (`app/templates/escala/tipos_lista.html:121-124`, `app/static/pwa.js:467`)

## 5. PDF

O botão, o download direto, a ordem das pessoas e os filtros usam os componentes previstos pelo aval. A matrícula nula aparece como travessão na gaveta e célula vazia no PDF. (`app/templates/escala/_quem_usa.html:3-14`, `app/escala/views.py:477-485`, `app/core/relatorio_pdf.py:64-84`)

A renderização integral de 577 pessoas e a ausência de cortes em nomes compridos ainda estão [nao verificado].

## 6. Consultas

- Nenhuma consulta nova por pessoa ou escala nos laços introduzidos. Empresa, posto e praça já vêm carregados. (`app/escala/views.py:250,271-283,413-436`)
- Sem `painel`, `_quem_usa` sequer é chamado. A quantidade efetiva de consultas permanece [nao verificado]. (`app/escala/views.py:473`)
- `tem_acao('ver_cadastro')` roda uma vez por pedido com painel. Reutiliza as permissões do usuário consultadas pelo decorador `ver_escalas`. (`app/escala/views.py:433,439`, `app/colaboradores/mixins.py:348-386`)

## 7. Provas antigas

As afirmações sobre contadores, pessoas selecionadas, preservação dos grupos, filtros e atalhos permanecem. (`app/escala/tests/test_o122_etapa2_clique.py:204-239`, `app/escala/tests/test_o122_etapa3_barra_e_lista.py:129-131`, `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:65-69`)

Há uma perda de cobertura na compatibilidade do endereço legado durante a troca HTMX. A prova anterior foi substituída pelo pedido `formato=gaveta`. Além disso, `_Markup` conta pessoas dentro do `<template>` mesmo quando invisíveis no navegador. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:61-78,927-942`, `app/escala/tests/test_o122_etapa4_quem_usa.py:109-114`)

## 8. Proibido, Pronto e teto

| Exigência do aval | Resultado |
|---|---|
| Criar, mudar, arquivar ou excluir escala | Respeitada no diff fornecido. `views.py:410-485` |
| Wizard, cópia e recusas do Excluir | Respeitada. `_tipos_resultado.html:8-10,25,48,62` |
| Recorte e conta de pessoas | Preservados. `views.py:243-360,448-450` |
| Migration, ponto, folha e motor | Nenhuma alteração no diff fornecido. Estado integral do commit [nao verificado]. | [nao verificado]
| Consulta dentro de laço | Respeitada. `views.py:413-436` |
| Item 7 — gaveta e endereço legado | **Bloqueado por B1 e B2.** `_tipos_resultado.html:106` |
| Item 8 — atalho Quem usa | Implementado. `views.py:522-524` |
| Item 9 — PDF | Implementado. `views.py:477-485` |
| Pronto — origem nas três larguras | Prova escrita. Execução [nao verificado]. `test_o122_etapa4_quem_usa.py:116-147` |
| Pronto — mesmas pessoas e supervisor | Provas escritas. Execução [nao verificado]. `test_o122_etapa4_quem_usa.py:40-107` |

**Teto confere pelo diff fornecido.** Produto: 52 + 20 + 12 + 33 = **117/150**. Testes: 3 + 37 + 9 + 4 + 147 = **200/200**. Sobram 33 linhas de produto e zero de testes. A comparação independente com o commit-base não foi possível porque a cópia não contém `.git`. [nao verificado]. (`app/docs/CORTES.md:4144`)

## Fila

1. Certificar o PDF com nomes compridos e 577 pessoas. A tabela usa larguras automáticas, sem garantia demonstrada contra cortes. (`app/core/relatorio_pdf.py:79-98`)
2. Filtro de posto ou praça ausente das opções pode aparecer no PDF pelo identificador numérico. (`app/escala/views.py:460-471`, `app/core/filtro.py:267`)
3. Exercitar resposta antiga chegando depois da nova, volta do navegador e abertura em outra aba. No endereço legado de busca ou de todas as escalas, também falta um acionador válido para devolver o foco. (`app/escala/tests/test_o122_etapa2_clique.py:72-84,107-117`, `app/templates/escala/tipos_lista.html:121-129`)

Suíte, fotos, bateria e certificação dos mutantes permanecem [nao verificado] e não foram contabilizadas como bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 06:31 · sessao 8e25ea17ffc1 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suíte, RED e mutantes | onde: app/templates/colaboradores/partials/painel_situacional.html:81

### Entrega

- **V-1.** Gaveta com todas as linhas carregadas em uma página, inclusive durante a chegada dos lotes, com filtro e rolagem. `painel_situacional.html:81`
- **V-2.** Conta e guarda da página inicial preservadas. `painel_situacional.html:82-96`
- **V-3.** Prova exige 30 de 30 antes do lote e 45 de 45 depois, nas duas larguras. As afirmações da inicial permanecem literais. `test_modelo_da_casa.py:132-142`

### Teto conferido

| Arquivo | Linhas adicionadas | Teto |
|---|---:|---:|
| `painel_situacional.html:81` | 1 | 3 |
| `test_modelo_da_casa.py:124` | 15 | 15 |

`git diff --check HEAD` sem ocorrências. Diff entregue na cópia, sem commit. [nao verificado]

### Três defeitos a plantar

Todos em `app/templates/colaboradores/partials/painel_situacional.html:81`. Teste julgador `ModeloDaCasaTest.test_paginacao_e_lote`.

1. **Restaurar a regressão.** Apagar a linha literal:
   ```js
   if(tab.closest('#painel-sit-corpo'))return Math.max(1,tab.querySelectorAll('tr.ps-row').length);
   ```
   Cai a exigência de 30 linhas na gaveta. `test_modelo_da_casa.py:135`

2. **Perder a atualização com a aba oculta.** Mover essa mesma linha para depois de:
   ```js
   if(!tab.getClientRects().length)return ultimaPorPagina;
   ```
   Cai a capacidade inicial com a gaveta fechada. `test_modelo_da_casa.py:135`

3. **Contaminar a página inicial.** Trocar `'#painel-sit-corpo'` por `'#painel-sit-corpo,#painel-aninhado-corpo'`. Cai `self.assertGreater(n,velho)` na inicial. `test_modelo_da_casa.py:140`

Suíte, RED, mutantes e resultado visual [nao verificado], reservados ao julgamento da sessão. [nao verificado]

## 31/12 06:28 · sessao 6c566784ad83 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutante | onde: app/templates/core/partials/_supervisores_script.html:415

- **F-7:** as três linhas voltaram literalmente de `8bb6170c14`, incluindo a restauração da escolha anterior caso a releitura falhe. `app/templates/core/partials/_supervisores_script.html:415`
- **F-8:** roteiro e expectativa originais restaurados palavra por palavra. As demais provas foram preservadas. `app/core/tests/test_smoke_supervisao_campo.py:194,754`

Durante Habilitar, a tela permanece travada, a fila termina antes da gravação e `reler()` descarta respostas antigas. O HTML novo é instalado antes de `desenhar()`, preservando a escolha da pessoa habilitada. `app/templates/core/partials/_supervisores_script.html:172,253,279,286,398,403,424`

**Defeito para plantar:** remover `estado.destinatario = String(feito.supervisor);` na linha 416. Deve cair `test_o_caso_de_origem_inteiro_nas_duas_larguras_e_cascas`, na linha 733 do teste. [nao verificado]

**Teto conferido** por `git diff --numstat 8bb6170c14`.

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 30 | 45 |
| Testes | 117 | 120 | [nao verificado]

Diff entregue somente nos dois arquivos autorizados, sem commit. `git diff --check HEAD` passou. [nao verificado]

RED, mutante e suíte [nao verificado]. [nao verificado]

**Perguntas de lei: 0.**

## 31/12 06:26 · sessao 0747882a6d1b · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO pelo Code e verificador | onde: app/escala/tests/test_o122_etapa4_quem_usa.py:40

Diff entregue na cópia, sem commit. Base conferida em `3506a4a3cd3a433f932eefcca33e78f4c2c6b85e`.

## Entrega e mutantes para o RED-CERTO

Na tabela, os cinco testes RED pertencem a `app/escala/tests/test_o122_etapa4_quem_usa.py`.

| Item | Implementação | Defeito a plantar | Teste que deve cair | [nao verificado]
|---|---|---|---|
| G-1 | Leitura única, com escopo e filtro. `views.py:448` | Na chamada `_pessoas_por_tipo`, trocar `filtro` por `{k: v for k, v in filtro.items() if k != 'posto'}`. | `test_RED_origem_gaveta_pdf_mesma_leitura_e_ordem:40` |
| G-2 | Gaveta e PDF na rota existente. `views.py:474-485` | Trocar `if quem_usa and request.GET.get('formato') == 'gaveta':` por `if False:`. | RED da origem:47-48 |
| G-3 | Grupos por posto ou escala, título e campos completos. `views.py:411-428`, `_quem_usa.html:7-14` | Trocar `por_escala = painel in ('todos', 'busca')` por `por_escala = True`. | RED da origem:50 |
| G-4 | Ficha pela permissão `ver_cadastro`. `views.py:433`, `_quem_usa.html:12` | Trocar `tem_acao(request.user, 'ver_cadastro')` por `True`. | `test_RED_supervisor_e_porta_da_ficha:87` |
| G-5 | Painel retirado, memória dos grupos e endereço legado preservados. `tipos_lista.html:84-136` | Apagar `document.addEventListener('DOMContentLoaded', abrirLegado);`. | `test_RED_mouse_tab_enter_esc_foco:116`, endereço legado:146 |
| G-6 | Contador das escalas sem mãe abre a gaveta. `_tipos_resultado.html:98` | Retirar o atributo `href` de `id="uso-{{ grupo.tipo.pk }}"`. | `test_RED_todos_sem_mae_busca_e_atalho:75` |
| G-7 | Atalho Quem usa. `views.py:522-524` | Trocar `extra={'painel': 'todos'}` por `extra={'painel': 'busca'}`. | RED de todos:78 |
| G-8 | PDF com a ordem dos grupos, filtros por extenso e download. `views.py:427-485`, `_quem_usa.html:3` | Trocar `linhas = quem_usa['linhas']` por `linhas = list(reversed(quem_usa['linhas']))`. | RED da origem:59,65 |
| G-9 | Clique, Tab, Enter, Esc e retorno do foco. `tipos_lista.html:103-122` | Apagar `origem.focus()` da condição de fechamento. | RED do navegador:116 |
| G-10 | Provas do recorte, agrupamento, permissão, endereço direto e três larguras. `test_o122_etapa4_quem_usa.py:40-147` | Trocar `selecionadas = dados['encontrados'] if painel == 'busca' else pessoas` por `selecionadas = pessoas`. | RED de todos:85 |

## Afirmações antigas alteradas

- `test_o122_etapa2_filtro_em_tipos.py:247,301,339-340,380,410,934-940` — grupos da gaveta, seleção vazia, ausência de nomes soltos e abertura pelo contador.
- `test_o122_etapa2_clique.py:209,211-218,221-227,237` — carregamento da gaveta, conservação dos grupos, resposta mais recente e ausência de abertura espontânea.
- `test_o122_etapa3_barra_e_lista.py:68,129-131` — busca sem abertura automática e clique que abre a gaveta.
- `test_o122_etapa1_barra_em_tipos.py:65,69,153` — ajuste adicional necessário pelo G-7. Três atalhos, três ícones e dez elementos medidos. A comparação de estilo do wizard permanece.

## Teto conferido

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto, quatro arquivos | 117 | 150 |
| Testes existentes | 53 | | [nao verificado]
| Teste G-10 novo | 147 | | [nao verificado]
| **Testes, total** | **200** | **200** | [nao verificado]

Contagem por `git diff --numstat` contra a base, incluindo os dois arquivos novos.

**Pendente de certificação:** RED, mutantes, execução em Chromium, PDF efetivamente extraído e suíte [nao verificado]. Conferência estática do Python e `git diff --check` concluída. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 06:16 · sessao bd7052456ad4 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: fechar os briefs e seguir o rito | onde: CLAUDE.md:214 [nao verificado]

1. O280 fatia 3 — verde. B1 confere com a L-031 e com o motor vigente. app/docs/LEIS.md:79; app/ponto/motor_calculo_v2.py:2216.
   B2 tem produtor possível no código. A volta autorizada cabe no escopo e a fatia 4 pode subir sozinha. app/colaboradores/services/vinculo.py:1135; app/docs/CORTES.md:3903.
2. VINCULAR-UI — verde. A opção escolhida emenda o desenho e o teto anteriores. app/docs/CORTES.md:4136; app/docs/CORTES.md:4141.
3. PILULA fatia 2 — verde. Restaurar a rolagem cumpre o desenho original da gaveta. app/docs/CORTES.md:4545.
4. PILULA fatia 1 — verde. A emenda expressa resolve a restrição do aviso, permitindo seguir separadamente. app/docs/CORTES.md:4360.
5. Rito — compatível, inclusive certificação, leitura final, B3 e pouso. .claude/skills/suite-e-pistas/SKILL.md:17; .claude/skills/paradas-e-avais/SKILL.md:24; app/docs/LEIS.md:135.

Observações:

- O1. O registro antigo do intervalo ainda consta sem a revogação informada no laudo. app/docs/CORTES.md:1072; app/docs/LEIS.md:566. Literal de 21/12 [nao verificado].
- O2. Vincular deve preservar o campo digitado e comparar a gravação com a TROCA-DE-POSTO-S­EM-VINCULO. app/docs/CORTES.md:4431; anexo x_2_as_paradas.txt:3.
- O3. A prova da gaveta do Painel precisa comparar com a caixa anterior à regressão. anexo x_4_laudo_pilula.md:7.
- O4. Execução das provas, situação do B3 e dados de produção independentes dos anexos [nao verificado].

## 31/12 06:12 · sessao 25c0771f15d5 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/core/views_supervisao_campo.py:74

Diff entregue na cópia, com HEAD em `8bb6170c14be067ce69b4715021de43d280e3e95`. `git diff --check HEAD` passou.

## Entrega

| Item | Cura | Referência |
|---|---|---|
| F-1 | Férias consultadas em lote. Desligamento e afastamento conservam a precedência. | `app/core/views_supervisao_campo.py:74` |
| F-2 | Exclusão das férias vigentes antes do limite de oito resultados. | `app/core/views_supervisao_campo.py:221` |
| F-3 | Recusa de habilitação pela data do ato, antes da criação ou reativação. | `app/colaboradores/services/contas_setores.py:445` |
| F-4 | Busca e praça controlam a troca automática de lado. Gravações e releituras preservam o lado escolhido. | `app/templates/core/partials/_supervisores_script.html:39` |
| F-5 | Seleção automática na abertura. Supervisor desaparecido deixa a seleção vazia. A guarda de `mover` impede a retirada indevida. Habilitar preserva a escolha. | `app/templates/core/partials/_supervisores_script.html:34`, `:340`, `:414` |
| F-6 | Provas de férias reais, recusas, consultas constantes e cliques atrasados nas duas cascas, com conferência dos donos nas portas reais. | `app/core/tests/test_supervisao_campo.py:774`, `app/core/tests/test_smoke_supervisao_campo.py:534` |

## Afirmações alteradas

- Férias cadastrais artificiais substituídas por agendamento vigente com cadastro ativo. A prova conserva o dono do posto e verifica a situação exibida. `app/core/tests/test_supervisao_campo.py:198`
- Teto de consultas da página passa de 16 para 17. A contagem constante e uma consulta envolvendo agendamentos são verificadas. `app/core/tests/test_supervisao_campo.py:456`, `:831`
- A recusa de transferência por situação cadastral passa a usar afastamento. `app/core/tests/test_supervisao_campo.py:632`
- A recusa de habilitação verifica a mensagem completa e conserva conta, contador e revisão. Acrescentada prova específica de reativação. `app/core/tests/test_supervisao_campo.py:719`, `:774`, `:787`
- Férias vigentes suprimem Habilitar nos três estados de conta. Canceladas e futuras conservam o botão e a presença na busca. `app/core/tests/test_supervisao_campo.py:804`
- Smoke da busca passa a usar agendamento real. `app/core/tests/test_smoke_supervisao_campo.py:510`
- Habilitar conserva o supervisor escolhido. O roteiro seleciona explicitamente a pessoa habilitada antes de vincular postos. `app/core/tests/test_smoke_supervisao_campo.py:194`
- Releitura após transferência mantém o lado vazio e apresenta a contagem do outro lado. `app/core/tests/test_smoke_supervisao_campo.py:273`
- Desaparecimento do escolhido deixa a seleção vazia. `app/core/tests/test_smoke_supervisao_campo.py:1349`

## Defeitos para plantar

| Item | Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|---|
| F-1 | `if chave == 'ativo' and pk in ferias:` → `if False:` | `test_r8_linha_situacao_habilitar_e_motivo` (`test_supervisao_campo.py:804`) |
| F-2 | Remover `.exclude(pk__in=ferias)` | `test_r6_situacoes_fora_da_busca_e_recusa_direta` (`test_supervisao_campo.py:774`) |
| F-3 | Remover o `if em_gozo_hoje(timezone.localdate(agora), colaborador=pessoa).exists():` e seu `raise` | `test_ferias_recusam_reativacao_sem_mudar_conta_contador_ou_revisao` (`test_supervisao_campo.py:787`) e R6 |
| F-4 | `if (mudouBusca) {` → `if (true) {` | `test_vincular_tardio_nao_transfere_posto_de_outro` (`test_smoke_supervisao_campo.py:534`) |
| F-5 | `if (inicial) estado.destinatario` → `if (!linhaDe(estado.destinatario)) estado.destinatario` | `test_sumiu_escolhido_clique_e_arrasto_tardios_nao_tiram_de_outro` (`test_smoke_supervisao_campo.py:564`) |
| F-5, guarda | Remover `|| (!pk && !estado.destinatario)` | Mesmo teste, pela tentativa de clique ou arrasto atrasado | [nao verificado]
| F-5, habilitação | Reinserir `estado.destinatario = String(feito.supervisor);` antes da releitura | `test_o_caso_de_origem_inteiro_nas_duas_larguras_e_cascas` (`test_smoke_supervisao_campo.py:734`) |
| F-6 | Trocar a consulta em lote de `ferias` por `{pk for pk in cargas if ferias_na_janela(hoje, hoje, colaborador_ids=[pk]).exists()}` | `test_r9_consultas_busca_e_pagina_constantes` (`test_supervisao_campo.py:831`) |

Execução dos REDs, mutantes e suíte [nao verificado]. Certificação a cargo do Code e do opus verificador. [nao verificado]

## Teto conferido

Medição por `git diff --numstat HEAD`.

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | **31** | 45 |
| Testes | **120** | 120 | [nao verificado]

LEI-AKITA: origem=app/core/views_supervisao_campo.py, testemunha=ferias.services.ferias_na_janela, RED=app/core/tests/test_supervisao_campo.py, quem-mais-le=a página e a gaveta do supervisor, juizes novos=0, padrao=Single Source of Truth

**Perguntas de lei: 0.**

## 31/12 06:04 · sessao 46a070910c8f · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: conferir mutantes e suíte | onde: app/escala/tests/test_o122_etapa3_barra_e_lista.py:83

### 1. Bloqueio anterior curado

As consultas medidas em x_7 permanecem idênticas.

| Conta | Página antes/depois | Pedaço antes/depois |
|---|---:|---:|
| Admin | 15/15 | 8/8 |
| DP | 23/23 | 14/14 |
| Supervisão | 21/21 | 14/14 |
| Supervisor de posto | 24/24 | 18/18 |

Fonte: `x_7_consultas.txt:2-18`.

A chamada adicional de `tem_acao` saiu. O laço trabalha sobre as referências previamente anotadas. `app/escala/views.py:156-175`, `:432-433`.

**As 28 consultas:** o teste aquece os caches da própria conta mediante uma leitura completa antes da medição, com o relógio congelado. Os caches da IA e das pautas conhecidos nesse caminho ficam aquecidos independentemente da ordem anterior dos testes. Não identifiquei causa de instabilidade por essa ordem. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:16`, `:91-96`, `app/core/context_processors_ia.py:22-32`, `app/pautas/context_processors.py:16-33`.

Execução efetiva das 28 consultas na fixture [nao verificado].

### 2. Recorte preservado

- Página e pedaço compartilham os contadores provenientes das pessoas visíveis. `app/escala/views.py:243-256`, `:289-295`, `:343-358`, `:421`, `:485-486`.
- O número de filhas provém do catálogo visível. `app/escala/escopo.py:18-25`, `app/escala/views.py:362-383`.
- O JSON calcula o total sobre as pessoas devolvidas pelo mesmo leitor. `app/escala/views.py:503-515`.
- A linha recebe somente a palavra da trava. As contagens globais usadas na decisão de exclusão deixaram de aparecer no HTML e no `title`. `app/escala/views.py:164-175`, `:433`, `app/templates/escala/_tipos_resultado.html:8-10`.

### 3. Item (5) integralmente cumprido

A lista e o Excluir usam `_trava_exclusao`, com a mesma precedência.

| Ordem | Motivo |
|---:|---|
| 1 | do sistema |
| 2 | é raiz |
| 3 | em uso em outro posto ou data |
| 4 | tem histórico |
| 5 | tem filhas |

`app/escala/views.py:164-175`, `:433`, `:544-547`.

A confirmação da casa permanece. A retirada da frase atende ao texto literal do aval. `app/templates/escala/_tipos_resultado.html:9`, `app/docs/CORTES.md:4134`.

### 4. Lixeira e compatibilidade

A condição comum distingue corretamente palavra vazia de atributo ausente. Com zero pessoas, a palavra vazia permite a lixeira e o atributo ausente impede sua exibição. `app/templates/escala/_tipos_resultado.html:8-10`.

As três chamadas estão corretas.

- Raiz elegível, excluída a mãe meramente contextual. `app/templates/escala/_tipos_resultado.html:37`.
- Filha, com seu contador. `app/templates/escala/_tipos_resultado.html:63`.
- Escala inalcançável pela árvore, com o tamanho do grupo. `app/templates/escala/_tipos_resultado.html:99`.

A renderização intermediária usada pela busca também ocorre antes de preencher o atributo, passando pela mesma guarda. `app/escala/views.py:183-198`, `:317`, `:433`.

### 5. Teste modificado [nao verificado]

As afirmações pertinentes ao produto foram preservadas ou fortalecidas. O teste associa a palavra à linha, verifica a ausência do endereço de exclusão e confirma que a tentativa recusada preservou a escala. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-85`.

**Fila 1 — precisão da prova da recusa.** O `startswith` aceita alterações no restante das frases. A decisão de redução previa igualdade integral. As frases reais permanecem corretas no produto, portanto o achado fica na fila. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-83`, `app/escala/views.py:164-175`.

### 6. Proibido, Pronto e teto

**Proibido:** sem violação identificada no diff fornecido. O recorte, a origem dos vínculos, as recusas e o retorno do wizard e da cópia permanecem dentro do aval. `app/escala/escopo.py:8-25`, `app/escala/views.py:251-256`, `:432-433`, `:519-551`, `app/escala/views_wizard.py:159`, `app/docs/CORTES.md:4145`.

**Pronto:** caso de origem, filtros cumulativos, soma dos modelos e três larguras cobertos pelo código e pelos testes. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:25-96`, `:121-148`. Fotos informadas como boas, execução dos mutantes, suíte e aviso de produção [nao verificado].

**Teto:** recontagem das adições de produto em x_2.

| Arquivo | Entram |
|---|---:|
| `app/core/filtro.py` | 1 |
| `app/escala/views.py` | 121 |
| `app/escala/views_wizard.py` | 2 |
| `app/templates/escala/_tipos_resultado.html` | 24 |
| `app/templates/escala/tipos_lista.html` | 7 |
| **Total** | **155/170** |

Fonte: diff x_2, limite em `app/docs/CORTES.md:4144`.

Os **220/220** de teste são compatíveis com a redução, que mantém o tamanho do trecho modificado. A recontagem acumulada independente contra a base Git permanece [nao verificado]. [nao verificado]

Nenhum achado satisfaz o critério de bloqueio do `CLAUDE.md:166-170`.

PERGUNTAS DE LEI: 0

## 31/12 06:00 · sessao b030fb6c9a08 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · leitura · origem=Code

RESUMO: achado | proximo: medir em produção e construir F4 | onde: app/core/views_supervisao_campo.py:73

## 1. Entrada da obra

**(a) Já faz? Parcialmente.**

- Página: a situação vem de `situacao_exibida.palavra`, o motivo de `motivos_para_receber_postos` e Habilitar depende de conta inativa e situação vazia. `app/core/views_supervisao_campo.py:72-80`.
- A linha prioriza mostrar a situação sobre o motivo e condiciona o botão à permissão. `app/templates/core/partials/_supervisores_linha.html:2-6`.
- O + busca cadastros ativos, exclui contas de campo ativas e afastamentos, limitando a resposta a oito pessoas. Férias agendadas passam. `app/core/views_supervisao_campo.py:204-217`.
- A porta `habilitar_campo` cria ou reativa a conta e verifica a situação dentro da transação. Também deixa passar férias agendadas quando o cadastro está ativo. `app/colaboradores/services/contas_setores.py:430-456`.
- `palavra` consulta afastamento e desligamento. Férias vêm apenas do valor cadastral. `app/colaboradores/services/situacao_exibida.py:53-66`.

**(b) Saída existente?** Cabe na obra registrada, pois é uma falha da leitura e da habilitação. A lista do DP existente trata outras divergências de férias. `app/docs/BACKLOG.md:3110`; `app/ferias/management/commands/listar_ferias_dp.py:1-9`. Impacto ainda [nao verificado].

**(c) Juiz da casa.**

- Individual: `ferias.services.em_gozo_hoje(hoje, colaborador=pessoa)`. Em lote: `ferias_na_janela(hoje, hoje, colaborador_ids=pks)`. `app/ferias/services.py:49-70`.
- Universo: agendamentos cujas datas cobrem o dia, inclusive concluídos, excluindo cancelados. `app/ferias/services.py:53-65`.
- Consumidores: painel de férias, mensageria, aviso da batida, bloqueio da batida, folha e rescisão. `app/ferias/views.py:34`; `app/api/views_mensageria.py:919,1064`; `app/ponto/services/aviso_da_batida.py:74`; `app/ponto/utils.py:100`; `app/folha/export.py:568`; `app/folha/services/rescisao.py:154`.
- HJ-090 consta pousada e FERIAS-SALDO-SEM-TRAVA fechada. Obra viva alterando especificamente esse juiz [nao verificado]. `app/docs/BACKLOG.md:2348-2349`.

**(d) Teto proposto:** 45 linhas de produto e 120 de teste, uma volta de verificação. Estimativa [nao verificado]. [nao verificado]

## 2. Quanto afeta

O material fornecido não contém a contagem atual de pessoas em férias. [nao verificado].

Sonda para o shell Django do tenant de produção, somente leitura. Usa `postos_com_equipe`, `supervisores` e `_pessoas_habilitaveis`, exatamente as funções da página. `app/core/views_painel_campo.py:114-115`; `app/core/views_supervisao_campo.py:204-217`.

A consulta individual do + evita o teto de oito resultados. Limitei essas consultas aos candidatos afetados para poupar o banco. `app/core/views_supervisao_campo.py:208-217`.

```python
from datetime import timedelta
from django.utils import timezone
from colaboradores.models import Colaborador
from core.views_supervisao_campo import (
    postos_com_equipe, supervisores, _pessoas_habilitaveis,
)
from ferias.services import em_gozo_hoje, ferias_na_janela

hoje = timezone.localdate()
amanha = hoje + timedelta(days=1)
fim = hoje + timedelta(days=60)
campo = 'periodo_aquisitivo__colaborador_id'
gozo = set(em_gozo_hoje(hoje).values_list(campo, flat=True))
futuras = set(ferias_na_janela(amanha, fim)
              .filter(data_inicio__gte=amanha).values_list(campo, flat=True))
cadastro = set(Colaborador.objects.filter(situacao='ferias')
               .values_list('pk', flat=True))
pagina = {c['dono'].pk for c in supervisores(postos_com_equipe(), com_equipe=True)}
mais = {pk for pk in gozo | futuras | cadastro
        if _pessoas_habilitaveis('', pk)}

for rotulo, universo in [('supervisores', pagina), ('mais', mais)]:
    for tipo, grupo in [('hoje', gozo), ('60dias', futuras), ('cadastro', cadastro)]:
        pks = sorted(universo & grupo)
        print(rotulo, tipo, len(pks), pks)
print('cadastro_total', len(cadastro), sorted(cadastro))
```

Os próximos 60 dias excluem hoje e contam pessoas distintas com início de férias na janela, pela regra de datas do juiz. `app/ferias/services.py:49-56`. A sonda não foi executada [nao verificado].

## 3. Os outros três pontos

**(a) Testes com situação artificial de férias** [nao verificado]

- `app/core/tests/test_supervisao_campo.py:759` — `test_r6_situacoes_fora_da_busca_e_recusa_direta`: agendamento real, testar exclusão da busca e recusa de criação e reativação.
- `app/core/tests/test_supervisao_campo.py:782` — `test_r8_linha_situacao_habilitar_e_motivo`: agendamento com cadastro ativo, testar conta ativa, bloqueada e ausência de conta. A elegibilidade existente continua regida por `estrutura.py:452-471`.
- `app/core/tests/test_smoke_supervisao_campo.py:512` — `test_busca_com_e_sem_supervisor_e_com_gente`: agendamento real, preservar as verificações de busca, situação e ausência do botão.
- `app/core/tests/test_supervisao_campo.py:190,616` — os dois testes exercitam elegibilidade de postos. Trocar a situação artificial por desligamento ou afastamento e testar férias reais separadamente, respeitando a regra de recebimento vigente. `app/colaboradores/services/estrutura.py:467-470`.
- A mesma artificialidade existe nos testes da gaveta, ligação de conta e porta de postos. `app/colaboradores/tests/test_gaveta_do_posto.py:122`; `app/colaboradores/tests/test_ligacao_conta.py:134`; `app/colaboradores/tests/test_porta_posto_supervisor.py:216`. Destino na fila, pois exercitam contratos distintos.

**(b) Sem supervisor → De outro.** Procede.

- Após o POST aceito, o código atualiza os donos locais e redesenha. O lado vazio troca automaticamente e o mesmo botão recebe outro lote. `app/templates/core/partials/_supervisores_script.html:360-370,41-43,66-71`.
- O clique tardio lê os novos postos visíveis e os donos atuais. Até 20 postos dispensa confirmação. `app/templates/core/partials/_supervisores_script.html:448-453,331-341`.
- A porta aceita a transferência quando os donos conferem e o destinatário é elegível. Portanto, um segundo clique pode transferir postos que a pessoa não pretendia transferir. `app/colaboradores/services/estrutura.py:323-334`. Ocorrência efetiva em produção [nao verificado].

**(c) Troca do supervisor escolhido.** Procede.

- Ao perder o último posto, a linha sem acesso desaparece. `desenhar` escolhe automaticamente outro supervisor. `app/templates/core/partials/_supervisores_script.html:368-370,33`.
- Um segundo clique tardio no × pode tirar um posto do novo escolhido. O + pode dar um posto ao novo destinatário. Ambos montam pedidos válidos com a fotografia atual. `app/templates/core/partials/_supervisores_script.html:448-453`; `app/colaboradores/services/estrutura.py:315-334`.
- Nas duas situações existe caminho de gravação indevida pela porta de produção. O código depende de um novo clique ou gesto para gravar. Caso ocorrido [nao verificado].

## 4. Conserto e provas

- **Férias, linha:** em `app/core/views_supervisao_campo.py:73-80`, perguntar `ferias_na_janela` uma vez pela frota e derivar `situacao`, preservando a precedência do desligamento. +1 consulta por página, zero por pessoa.
- **Férias, busca:** em `app/core/views_supervisao_campo.py:213-217`, excluir os pks em gozo antes do limite de oito. +1 consulta em lote.
- **Férias, porta:** em `app/colaboradores/services/contas_setores.py:430-433`, consultar `em_gozo_hoje` com a data do ato. A verificação final já está dentro da transação. +1 consulta por habilitação normal.
- RED `test_ferias_agendadas_impedem_habilitar`: agendamento cobrindo hoje, cadastro ativo, criação e reativação recusadas, estado e revisão iguais. Plantar a retirada de cada uma das três verificações. Cobrir também cancelado e futuro. Modelo de fixture em `app/ferias/test_ferias_hoje_pelas_datas.py:30-57`.
- Outros leitores: página, gaveta e lista de destinos. A última usa `com_situacao=False`. `app/core/views_painel_campo.py:115,167-173`; `app/core/views_supervisao_campo.py:109-113`. Preservar os contratos de Contas e setores em `app/core/views_contas_setores.py:658,686`.
- **Troca de lado:** em `app/templates/core/partials/_supervisores_script.html:41-43,66-71,447-453`, manter a troca automática, mas impedir novo Vincular até escolha explícita da pílula após troca decorrente de gravação ou releitura. Zero consultas.
- RED `test_vincular_tardio_nao_transfere_outro_dono`: último solto recebido, lado muda, clique tardio não produz POST; escolha explícita libera. Plantar a remoção da guarda. Usar o roteiro de respostas das portas reais. `app/core/tests/test_smoke_supervisao_campo.py:400-423`.
- **Troca de pessoa:** em `app/templates/core/partials/_supervisores_script.html:33,368-370,754`, selecionar automaticamente somente na abertura inicial. Ao desaparecer o escolhido, esvaziar a seleção e exigir escolha explícita. Zero consultas.
- RED `test_sumiu_escolhido_nao_escolhe_outro`: retirar último posto do legado, tentar novamente sobre o quadro, conferir donos e trilhas. Plantar a seleção automática antiga. Reprovar alteração indevida do destino. `app/core/tests/test_supervisao_campo.py:103-117`.
- Quem mais lê a seleção: botões, arrasto, foco, barra e releituras. `app/templates/core/partials/_supervisores_script.html:121,263-280,502-507,743`.

## 5. Destino das sobras

- **F4:** férias, testes diretamente afetados e as duas trocas silenciosas. `app/docs/BACKLOG.md:3110`.
- **Fila:** demais testes de elegibilidade e pendências da leitura final anterior. `app/docs/BACKLOG.md:3109`.
- **Lista ao DP:** somente eventuais registros cadastrais inconsistentes que a sonda encontrar. `CLAUDE.md:268-272`.
- **Hash:** `git log -1 --format=%H` não encontrou repositório Git na cópia. Hash efetivo [nao verificado].
- **Perguntas de lei: 0.** Leitura somente, nenhum arquivo alterado.

## 31/12 05:51 · sessao 6b6708238bc3 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/escala/tests/test_o122_etapa3_barra_e_lista.py:71

Diff entregue na cópia, nos três arquivos autorizados.

- **F-1** — Motivo reduzido à palavra e consulta de permissão retirada. `app/escala/views.py:16,433`.
- **F-2** — `title` retirado. Texto vazio permite a lixeira e motivo ausente continua impedindo sua exibição. `app/templates/escala/_tipos_resultado.html:8`.
- **F-3** — Cinco palavras, recusas reais, precedência e ausência da contagem cobertas pelo teste. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-96`.
- **F-4** — Supervisor recebe ambas as permissões e a leitura exige 28 consultas. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:91-95`.

**Teto acumulado**, conferido pelo `git diff --numstat` contra `697332d136d4e8f35f452ac40735f934a6ea5c08`.

| Categoria | Entram | Teto |
|---|---:|---:|
| Produto | 155 | 170 |
| Testes | 220 | 220 | [nao verificado]

**Defeitos a plantar**

| Item | Troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| F-1 | Trocar `_trava_exclusao(tipo)[0]` por `_trava_exclusao(tipo)` e restaurar `title="{{ f.trava_exclusao.1 }}">{{ f.trava_exclusao.0 }}` no span. | `test_RED_travas_e_supervisor`, linha 84 |
| F-2 | Trocar `f.trava_exclusao != None` por `f.trava_exclusao`. | `test_lixeira_depende_das_referencias_e_das_filhas`, linha 818 |
| F-3 | Mover o bloco `if tipo.historico:` acima de `if tipo.ativos:` em `app/escala/views.py:169-172`. | `test_RED_travas_e_supervisor`, linha 83 |
| F-4 | Restaurar o import de `tem_acao` e inserir `pode_editar = tem_acao(request.user, 'editar_escalas')` antes do laço. | `test_RED_travas_e_supervisor`, linha 94 |

Execução dos REDs, mutantes, orçamento de consultas e suíte: [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/escala/views.py:433, testemunha=_trava_exclusao, RED=app/escala/tests/test_o122_etapa3_barra_e_lista.py:71, quem-mais-le=recusa do Excluir (views.py:545), juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 05:47 · sessao 4cb457a2d06b · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · leitura · origem=Code

RESUMO: achado | proximo: reduzir o item (5) à palavra pedida no aval | onde: app/escala/views.py:432

## 1. MESMA CLASSE? sim.

- **B1, x_1:** “A mensagem com esse número é entregue no `title` da linha.” `app/escala/views.py:169`, `app/templates/escala/_tipos_resultado.html:8`.
- **B3, x_2:** “A volta introduziu uma consulta para contas não superusuárias com a permissão nativa de editar escalas.” `app/escala/views.py:432`, `app/colaboradores/mixins.py:360`.

Os dois bloqueios nascem da mesma informação adicional. Sua exposição causou B1. A condição para escondê-la causou B3. Dispara o LAÇO por classe. `CLAUDE.md:222-226`.

## 2. O aval

O item (5) diz literalmente:

> (5) SEM NINGUEM DIZ O PORQUE. Onde hoje o Excluir so some, a linha diz numa palavra: tem historico, tem filhas, e raiz, do sistema, ou em uso em outro posto ou data, pelas mesmas cinco travas que excluir_tipo_escala ja confere, app/escala/views.py. O Excluir segue como hoje, um por vez, com a confirmacao da casa.

`app/docs/CORTES.md:4134`.

**Sim, retirar o `title` cumpre integralmente o item (5).** Os `title` exigidos pelo item (6) são os da legenda e do lápis. `app/docs/CORTES.md:4135`.

## 3. Hipótese de redução

**Resolve os dois bloqueios pelo código.**

- Retirar a importação global de `tem_acao` e `pode_editar`. `app/escala/views.py:16`, `:432`.
- Atribuir `tipo.trava_exclusao = _trava_exclusao(tipo)[0]`. `app/escala/views.py:433-435`.
- No template, usar `{% if not n %}{% if f.trava_exclusao %}` para mostrar a palavra ou a lixeira. Essa alteração é indispensável porque a palavra vazia representa uma escala excluível. `app/escala/views.py:175`, `app/templates/escala/_tipos_resultado.html:8-10`.
- Preservar as cinco travas, suas frases, sua ordem e a recusa da ação. `app/escala/views.py:164-175`, `:542-554`.

A projeção das consultas é:

| Conta | Antes página/fragmento | x_5 depois | Após redução |
|---|---:|---:|---:|
| Admin | 15/8 | 15/8 | 15/8 |
| DP | 23/14 | 23/14 | 23/14 |
| Supervisão | 21/14 | 22/15 | 21/14 |
| Supervisor de posto | 24/18 | 25/19 | 24/18 |

Fonte `x_5_medida_consultas.txt:2-18`. A projeção decorre da retirada da chamada em `app/escala/views.py:432` e do caminho em `app/colaboradores/mixins.py:150`, `:197`, `:360`. A medição após a redução está [nao verificado].

Pelo código, nenhuma das quatro contas fica com consulta adicional atribuível a B3.

Nenhuma informação da tela anterior descrita pelo aval se perde. Os editores deixam de receber a frase adicional introduzida nesta obra, cuja versão integral continua disponível na recusa do Excluir. `app/docs/CORTES.md:4134`, `app/escala/views.py:547-549`. A tela efetivamente renderizada em produção está [nao verificado].

## 4. Conta

Linhas da redução sobre a cópia atual:

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/escala/views.py:16,432-435` | 2 | 4 |
| `app/templates/escala/_tipos_resultado.html:8` | 1 | 1 |
| `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-96` | 7 | 7 |

Produto com redução líquida de duas linhas. Mesmo contabilizando conservadoramente as três entradas contra as 158 informadas, fica em **161/170**. O teste novo mantém **220/220**, pela troca de sete linhas por sete. A recontagem acumulada contra a base Git está [nao verificado]. [nao verificado]

**Preservação da prova da recusa**, no teste de etapa 3. [nao verificado]

- Linha 81: ampliar cada par `(tipo, palavra)` para `(tipo, palavra, frase_esperada)`, com as cinco frases literais de `app/escala/views.py:164-174`.
- Linha 83: afirmar conjuntamente o status 302, a igualdade da mensagem real com `frase_esperada` e a existência do tipo após a tentativa de exclusão.
- Linha 84: conferir a palavra no `span`, sem o `title`.
- Linha 85: conservar a afirmação de ausência do endereço de exclusão.

São três linhas substituídas por três. O teste continua provando a razão apresentada na lista e passa a fixar independentemente a mensagem da recusa real. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-85`.

## 5. Prova das consultas

**Cabe no teto.**

No mesmo teste: [nao verificado]

- Linha 91: conceder ao supervisor as permissões nativas de visualizar e editar escalas.
- Linha 94: colocar a leitura existente dentro de `with self.assertNumQueries(N):`.
- Linhas 95-96: reunir numa afirmação de tupla o status 200, a presença da palavra e a ausência da frase com a contagem.

Quatro linhas substituídas por quatro. A permissão nativa de edição é necessária para alcançar o ramo regressivo. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:91-96`, `app/colaboradores/mixins.py:360-361`.

O valor fixo de `N` deve ser medido na fixture, com a consulta excedente identificada. Seu valor está [nao verificado]. Os números de produção de x_5 pertencem às contas da sonda.

A medida refeita na pista prova o requisito quantitativo para as quatro contas. O RED e o defeito plantado continuam exigidos pelo aval. `app/docs/CORTES.md:4143`, `:4146`, `CLAUDE.md:22-23`.

## 6. Decisão

**DECIDIDO PELA LEI CLAUDE.md:231-233,277-281: reduzir como no item 3 | contestavel.**

ENTRADA-DE-OBRA (2) — impacto declarado de zero colaboradores, zero minutos e nenhuma competência. O corte autoriza expressamente a obra de tela apesar desse impacto. `app/docs/CORTES.md:4127`, `:4141`. Execução do caso de origem após a redução [nao verificado].

Itens da redução, com seus defeitos a plantar:

1. Mostrar somente a palavra — plantar novamente o `title` com a contagem global. `app/templates/escala/_tipos_resultado.html:8`.
2. Preservar a lixeira quando a palavra estiver vazia — plantar a condição que a esconde nesse caso. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:817-819`.
3. Fixar as cinco recusas reais — plantar alteração de frase, supressão de trava ou inversão da precedência. `app/escala/views.py:164-175`.
4. Fixar o orçamento de consultas do supervisor — plantar novamente a chamada de `tem_acao` na lista. `app/escala/views.py:432`.
5. Preservar a prova restaurada em B2 — plantar cálculo incorreto de afetados na busca vazia. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:1092-1101`.

O pouso depende dos defeitos plantados, da nova medida de x_5, do caso de origem e da suíte verde. `app/docs/CORTES.md:4143-4146`, `CLAUDE.md:167-176`.

A única volta já foi consumida. A redução cabe no escopo literal e no teto informado. `app/docs/CORTES.md:4144`, `CLAUDE.md:277-281`.

PERGUNTAS DE LEI: 0

## 31/12 05:44 · sessao 98f5128d6d59 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: certificar na pista | onde: app/core/tests/test_modelo_da_casa.py:125

## 1. Os dois bloqueios de x_3

**B1 — Curado por leitura do código.**

- Saúde escondida: a paginação utiliza a última capacidade conhecida, inicialmente 20. Ao clicar em Saúde, a aba torna-se visível antes da nova medição. `app/templates/colaboradores/partials/painel_situacional.html:78-94,256`
- Gaveta fechada durante a chegada: ao abrir, o código mostra a gaveta e recalcula a capacidade. `app/templates/colaboradores/partials/botao_painel_situacional.html:38-42`
- Painel inicial fechado: `_pa_aplicar(true)` mostra o painel e recalcula a capacidade. `app/templates/core/dashboard2.html:6-14`

**B2 — Curado por leitura do código.**

Nas duas cascas, trocar a empresa dispara a busca do fragmento correspondente. A resposta substitui o conteúdo anterior e publica o novo total. Mesmo com `__pfWired` já instalado, o paginador lê o atributo do fragmento corrente. Assim, uma troca de 45 para 55 pessoas utiliza 55 enquanto houver lotes pendentes. `app/templates/colaboradores/partials/painel_situacional.html:150-153,163-188,218,276`, `app/colaboradores/views.py:3059-3076`

Execução desses caminhos no navegador [nao verificado].

## 2. Ordem da abertura

| Situação | Resultado pela leitura |
|---|---|
| Função ainda ausente | A chamada é protegida por `if(window.__psPaginar)`. |
| Função instalada, corpo vazio | O paginador retorna imediatamente se não encontrar `tab-saude`. |
| Fragmento antigo presente | Pagina o conteúdo existente. A nova resposta reaplica os filtros e a paginação. |
| Memória de abertura e busca | Continuam sendo executadas depois da repaginação. |

Referências: `app/templates/colaboradores/partials/painel_situacional.html:125-127,218`, `app/templates/colaboradores/partials/botao_painel_situacional.html:38-42`, `app/templates/core/dashboard2.html:10-24`.

Nenhum caminho normal de abertura apresentou quebra demonstrável nessas linhas.

## 3. Preservação da página

Com a mesma capacidade efetiva e o mesmo conjunto de pessoas, permanecem a página e a primeira pessoa exibida. O listener conserva `__psPage` e o paginador somente ajusta o índice aos limites existentes. `app/templates/colaboradores/partials/painel_situacional.html:112-143`

Com mudança de capacidade, permanece o número da página, quando válido. Por exemplo, na página 2, reduzir a capacidade de 20 para 15 desloca a primeira pessoa da posição 21 para a 16. É coerente com a nova divisão das páginas. `app/templates/colaboradores/partials/painel_situacional.html:139-143`

A prova de redimensionamento ocorre na primeira página. A preservação da primeira pessoa em páginas posteriores [nao verificado]. `app/core/tests/test_modelo_da_casa.py:126`

## 4. Origem e unicidade do total

- O fragmento principal contém `data-ps-total` incondicionalmente. A view fornece o total tanto pelo placar quanto pela soma viva. `app/templates/colaboradores/partials/painel_situacional.html:276`, `app/colaboradores/views.py:3044,3059,3076`
- O endpoint dos lotes entrega linhas e a próxima sentinela. `app/templates/colaboradores/partials/_ps_lote.html:11-12`
- A inicial utiliza seu próprio contêiner. As gavetas pertencem à Central, Vincular e Painel Operacional. Não encontrei uma composição dessas telas que produza dois `tab-saude` simultaneamente. `app/templates/core/dashboard2.html:97-102`, `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`

## 5. Conservação da prova anterior

Comparação das afirmações de x_1 com a cópia atual.

| Afirmação anterior | Conservada |
|---|---|
| Capacidade após Próxima igual à inicial | Sim, `n2 == n` |
| Linha inicial e linha do lote com 28 px | Sim |
| GPS com 20 px | Sim |
| Mais pessoas por página que antes | Sim |
| Rótulo inicial informando 30 de 45 | Sim |
| Mesma primeira pessoa antes e depois do lote | Sim |
| Rótulo final e página preservados | Sim |
| Estado preservado com Saúde escondida | Sim |

Todas as afirmações permanecem em `app/core/tests/test_modelo_da_casa.py:128-129`.

**Fila 1 — Perda de um cenário da prova anterior.** O lote agora chega exclusivamente com Saúde escondida. A chegada com Saúde à vista deixou de ter uma prova específica de navegador. Os testes estruturais continuam verificando o listener, e a leitura do código confirma seu caminho visível. Classifico como lacuna de cobertura, pois não foi demonstrada regressão de produto nem descumprimento de uma exigência literal do aval sobre os dois estados da aba. `app/core/tests/test_modelo_da_casa.py:125`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:69-77`, `app/templates/colaboradores/partials/painel_situacional.html:112-123`

## 6. Proibido e Pronto

### Proibido

| Cláusula do aval | Conferência |
|---|---|
| Desenho novo | As mudanças correspondem às peças autorizadas. `app/templates/ponto/ausencias.html:31-68`, `app/templates/colaboradores/partials/painel_situacional.html:231-301` |
| Número, filtro, ordem, endereço, texto ou direito | Preservados nos caminhos examinados. `app/ponto/views.py:2363-2378`, `app/colaboradores/views.py:2937-3060` |
| Botão PDF, menu do alto, aplicativo do colab, motor ou migration | Fora das alterações apresentadas em x_2. Conferência independente do diff integral [nao verificado]. |
| Aparência de outra tela | As classes novas atendem às três telas e à gaveta autorizada. A regra existente de `.hx-table` conserva suas propriedades. `app/static/css/hasner-ponto.css:342-348,427-469` |

### Pronto

| Entrega | Situação |
|---|---|
| Caso de origem a 1920 e 1366 | Provas escritas nas duas larguras. `app/core/tests/test_modelo_da_casa.py:64-87,117-130` |
| Tab e Enter pelos sete contadores | Entregue, incluindo conferência de destino e número. `app/core/tests/test_modelo_da_casa.py:96-104` |
| Barra das demais telas byte a byte | Retrato preservado no diff fornecido e prova adicional da opção de link. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:522-535`, `app/core/tests/test_modelo_da_casa.py:142-150` |
| Dois testes antigos de Ausências | Alterações restritas à localização dos contadores. `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57` |

A L13 está registrada, com lista vazia e guarda no navegador. O registro do item (6) foi entregue em x_5. `app/docs/LEIS-UI.md:216-227`, `app/core/tests/test_modelo_da_casa.py:89-94`, `app/templates/base.html:129-269`

Fora das pendências excluídas pelo pedido, resta comprovar a subida prévia da fatia da Central e a separação dos commits exigida pelo aval. A entrega x_6 declara a segunda volta sem commit. Histórico e cumprimento da precedência [nao verificado]. [nao verificado]

## 7. Teto

Recontagem das linhas acrescentadas em x_2.

| Produto | Linhas |
|---|---:|
| View de Ausências | 19 |
| CSS | 17 |
| Central | 8 |
| Linha do Painel | 10 |
| Painel Situacional | 26 |
| Gaveta | 1 |
| Barra comum | 3 |
| Página inicial | 2 |
| Template de Ausências | 8 |
| **Total** | **94** |

A conta de produto confere com os hunks de x_2, inclusive as chamadas novas em `app/templates/colaboradores/partials/painel_situacional.html:256`, `app/templates/colaboradores/partials/botao_painel_situacional.html:40` e `app/templates/core/dashboard2.html:10`.

- **Testes:** 154 + 1 + 3 + 2 = **160**. `app/core/tests/test_modelo_da_casa.py:154`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:66`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57`
- **Lei:** 13 linhas. `app/docs/LEIS-UI.md:215-227`

Restam seis linhas de produto e zero de teste perante o teto de x_4. A confirmação por `git diff --numstat` está [nao verificado], pois a cópia não possui metadados Git acessíveis. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:42 · sessao 9c27c0e12d68 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: levar o custo de E-1 ao dono após a medida na pista | onde: app/escala/views.py:432

## Bloqueio

**B3 — A volta introduziu uma consulta para contas não superusuárias com a permissão nativa de editar escalas.**

`tem_acao` chama `recortado_por_posto`, que chama `get_perfil`. Este consulta os setores novamente, sem reutilizar o cache de `competencias_do_user`. A consulta adicional é demonstrável pelo código e contraria a condição de E-1, que exigia a verificação sem consulta nova. `app/escala/views.py:432`, `app/colaboradores/mixins.py:120`, `:137`, `:151`, `:197`, `:360`, `CLAUDE.md:167`.

O saldo total de consultas contra a versão em produção permanece [nao verificado]. A pendência da medição está fora da contagem de bloqueios.

## 1. B1 — Curado

- Página inteira e fragmento recebem a palavra da trava, com a frase completa reservada a quem pode editar. `app/escala/views.py:432`, `:435`, `:487`, `app/templates/escala/_tipos_resultado.html:8`.
- Os contadores de pessoas e afetados continuam sujeitos ao recorte do supervisor. `app/escala/views.py:243`, `:256`, `:289`, `:336`, `:421`.
- O número de filhas vem do catálogo visível. `app/escala/escopo.py:18`, `app/escala/views.py:380`.
- O JSON devolve somente as pessoas visíveis e seu total. `app/escala/views.py:505`, `:515`.
- A expressão pedida pelo item 5 do aval permanece. O editor recebe a mesma frase produzida pela função que decide a recusa. `app/docs/CORTES.md:4134`, `app/escala/views.py:164`, `:435`, `:547`.

## 2. B2 — Curado

A afirmação sobre `afetados_carga` voltou a ser incondicional, inclusive com `ids=[]`. O teste captura a instância do catálogo entregue à última chamada de `_contar_afetados`, antes de pedir o segundo fragmento. É a instância usada pela própria resposta examinada. `app/escala/views.py:336`, `:418`, `:454`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:1092`, `:1095`, `:1098`, `:1101`.

## 3. Afirmações juntadas na volta

Conferidas individualmente contra x_1.

| Trecho | Resultado |
|---|---|
| Ausência de opacidade nas duas linhas e da caixa antiga | 3 afirmações preservadas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:361` |
| Busca de Lia e painel explícito | 2 preservadas. Mesmo arquivo, `:375` |
| Pessoas na lista, pessoas no painel e existência do painel | 3 preservadas. Mesmo arquivo, `:409` |
| Busca por horário, dois contadores e ausência da noturna | 3 preservadas. Mesmo arquivo, `:449` |
| Destaque, presença do contador e seu valor | 3 preservadas. Mesmo arquivo, `:706` |
| Afetados também na busca vazia | Afirmação restaurada. Mesmo arquivo, `:1101` |
| Caso de origem, mãe contextual e números | 4 preservadas. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:28`, `:29` |
| Supervisor, lista e JSON | 2 preservadas, com a verificação da exposição corrigida. Mesmo arquivo, `:93`, `:95`, `:96` |
| Criar, editar e copiar | Endereço, destaque e contador preservados para as três ações. Mesmo arquivo, `:99`, `:112` |

A sequência de `confere` está correta. Cada ação é seguida imediatamente da leitura da página de retorno, antes da ação seguinte. As duas novas expressões regulares verificam a faixa dessa resposta. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:101`, `:103`, `:104`, `:106`, `:112`.

A chave estrutural foi transferida com seu motivo original para `_referencias_exclusao`. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:145`.

## 4. Faixa da mensagem

Com as etiquetas padrão do Django, os pares decorrentes de `resposta_acao` são os seguintes. `app/core/respostas.py:25`, `:161`, `:184`.

| Tipo | `m.tags` | Faixa |
|---|---|---|
| Sucesso | `sucesso success` | Verde | [nao verificado]
| Erro | `erro error` | Vermelha |
| Aviso | `aviso warning` | Vermelha |
| Informação | `info info` | Vermelha |

O wizard, a cópia e o Excluir usam `ok=True` para sucesso e `ok=False` para recusa. O aviso de carga anexado à mensagem de uma gravação bem-sucedida conserva o tipo sucesso. `app/escala/views_wizard.py:135`, `:159`, `app/escala/views.py:536`, `:538`, `:549`, `:553`.

A condição nova pinta corretamente esses tipos. `app/templates/escala/tipos_lista.html:66`.

## 5. Foco HTMX — Correto

A biblioteca guarda o elemento ativo antes de executar a troca.

```js
var e=document.activeElement;
```

Dentro de `je`, processa as trocas por fora antes da principal.

```js
Ce(r,o,i);o=Be(r,o,a);Re(o);return Fe(e,r,t,o,i)
```

Depois de `je`, procura no documento inteiro o id do elemento removido e restaura seu foco.

```js
if(t.elt&&!se(t.elt)&&ee(t.elt,"id")){
  var i=document.getElementById(ee(t.elt,"id"));
  // ...
  i.focus(a)
}
```

Os três trechos estão em `app/static/js/htmx-1.9.10.min.js:1`. A barra chega por `hx-swap-oob` e as pílulas conservam seus ids. `app/templates/escala/_tipos_resultado.html:3`, `app/escala/views.py:399`.

O teste de navegador conserva as afirmações de foco no clique, Enter e Espaço. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:126`, `:133`.

## 6. Custo do RBAC

| Conta | Custo da chamada acrescentada |
|---|---|
| Superusuário | Retorno imediato. `app/colaboradores/mixins.py:355` |
| Conta somente com leitura | Sem nova consulta de perfil por esse ramo. Mesmo arquivo, `:359`, `:360` |
| Editor não superusuário | Nova leitura dos setores. Mesmo arquivo, `:120`, `:151`, `:360` |
| Supervisor com permissão nativa de edição | Nova leitura dos setores, seguida da retirada da permissão. Mesmo arquivo, `:360`, `:361` |

O teste de orçamento existente utiliza superusuário e contabiliza tabelas de dados da escala. Portanto, ele não cobre esse custo específico. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:143`, `:837`, `:850`.

## 7. Regressões

Além do custo de RBAC, nenhuma regressão nova identificada na releitura de x_2.

- Barra, filtros cumulativos e retorno dos contadores pelo mesmo universo preservados. `app/escala/views.py:289`, `:343`, `:392`.
- Abertura em Em uso, mãe contextual e busca explícita preservadas. `app/escala/views.py:116`, `:380`, `:425`.
- Retorno marcado de criar, editar e copiar preservado. `app/escala/views.py:431`, `:521`, `:536`, `app/escala/views_wizard.py:159`.
- SVGs e ajudas presentes. `app/templates/escala/_tipos_resultado.html:25`, `:53`, `:62`, `app/templates/escala/tipos_lista.html:10`, `app/escala/views.py:405`.

## 8. Proibido, Pronto e teto

### Proibido

| Exigência | Conferência |
|---|---|
| Alterar escalas por programa | Nenhuma operação adicional em x_2. `app/escala/views.py:412`, `:535`, `:552` |
| Wizard e cópia limitados à volta | Cumprido. `app/escala/views_wizard.py:159`, `app/escala/views.py:536` |
| Preservar recusas do Excluir | Cumprido, inclusive ordem e frases. `app/escala/views.py:164`, `:547` |
| Preservar recorte por posto | Cumprido após a cura de B1. `app/escala/escopo.py:8`, `app/escala/views.py:435` |
| Preservar conta de pessoas | Cumprido. `app/escala/views.py:252`, `:352` |
| Migration, ponto, folha e motor | Ausentes do diff de produto x_2. |
| Consulta por pessoa ou escala dentro de laço | Nenhuma introduzida. `app/escala/views.py:156`, `:387`, `:418`, `:432` |

### Pronto

- Caso de origem e três larguras cobertos pelo teste. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:114`, `:148`. Execução e fotos informadas pelo solicitante [nao verificado].
- Contadores cumulativos e soma dos modelos conferidos pelo leitor comum. `app/escala/views.py:343`, `:396`.
- Supervisor limitado ao próprio recorte. `app/escala/views.py:243`, `:256`.
- Consultas totais antes e depois [nao verificado]. Aplica-se o achado B3.
- Aviso de produção ao Ronald [nao verificado].
- Os dois trabalhos destinados somente a registro constam no backlog. `app/docs/BACKLOG.md:3034`, `:3035`.

### Teto

| Categoria | Linhas que entram | Limite |
|---|---:|---:|
| Produto, recontado em x_2 | 158 | 170 |
| Testes, declarado em x_6 | 220 [nao verificado] | 220 | [nao verificado]

O produto confere pela soma das adições dos cinco arquivos do diff. A conferência independente das adições acumuladas de teste ficou impossibilitada pela ausência dos metadados Git na cópia. Limites em `app/docs/CORTES.md:4144`.

Pista, mutantes e suíte inteira permanecem [nao verificado], conforme as pendências expressamente excluídas desta leitura. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:37 · sessao 6b7e5cceeff8 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e mutantes | onde: app/core/tests/test_modelo_da_casa.py:117

### Entrega

- **V-1 —** Repaginação ao mostrar Saúde, abrir a gaveta e abrir o painel inicial. Preservada `ultimaPorPagina`. `painel_situacional.html:78,256`, `botao_painel_situacional.html:40`, `dashboard2.html:10`.
- **V-2 —** Total publicado em `data-ps-total` e lido diretamente do fragmento atual. Selo atualizado. `painel_situacional.html:151,276`, `test_selo_lotes_x_paginador.py:66`. [nao verificado]
- **V-3 —** Provas escritas a 1920 e 1366, na inicial e em Vincular, cobrindo lote recebido com Saúde escondida, redimensionamento, primeira abertura e troca de 45 para 55 pessoas. O parâmetro `vazio` permite simular a primeira chegada com o painel fechado. `test_modelo_da_casa.py:50,117-130`.

### Teto da fatia inteira

Medido por `git diff --numstat` contra `76a4fd313f8970b6c41116a4ffe02f49138b2268`.

| Categoria | Antes | Agora | Teto |
|---|---:|---:|---:|
| Produto | 88 | 94 | 100 |
| Testes | 160 | 160 | 160 | [nao verificado]

### Defeitos a plantar

| Local | Mutação literal | RED esperado |
|---|---|---|
| `painel_situacional.html:256` | Remover `if(window.__psPaginar)window.__psPaginar();` do botão Saúde | Comparação `redimensionada[0]` com `redimensionada[1]` |
| `botao_painel_situacional.html:40` | Remover `if(window.__psPaginar)window.__psPaginar();` de `abrir()` | Comparação `aberta[0]` com `aberta[1]`, em Vincular |
| `dashboard2.html:10` | Remover `if(window.__psPaginar)window.__psPaginar();` de `_pa_aplicar` | Mesma comparação, na página inicial |
| `painel_situacional.html:125,151` | Inserir `window.__psTotalServidor={{ total_linhas\|default:0 }};` antes da definição do paginador e substituir a leitura por `var _srv=window.__psTotalServidor\|\|0;` | Rótulo permanece com 45; falha em `total55.endswith('(de 55, carregando…)')` |

Todos os RED esperados correspondem a `test_modelo_da_casa.py:130`. Execução e morte dos mutantes [nao verificado].

Diff entregue na cópia, em cinco arquivos, sem commit. Conferências estáticas de sintaxe e `git diff --check` concluídas. Suíte e navegador [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

_9114 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
