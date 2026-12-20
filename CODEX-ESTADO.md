# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 06:08** · publicado em **20/12/2026 06:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 06:08 · sessao 6b83f76af8fd · - · - · origem=Ronald (tmux)

**`julgar_vinculo` — COM EFEITO.** O relógio é lido internamente, sem parâmetro, para o piso, seguido por outras duas leituras na recusa da âncora e no impacto dos furos (`app/colaboradores/services/vinculo.py:90,99,162-171`, `app/escala/models.py:1112-1118`, `app/escala/services/impacto_troca.py:22-42`). Chamadores de produção:

- POST de vínculo (`app/colaboradores/views.py:466,478`), relógios no próprio juiz e executor (`app/colaboradores/services/vinculo.py:99,224`).
- Realocação (`app/escala/regua_defesa.py:307-314`), dia passado pela lista (`app/escala/views.py:731-741`) ou lido no serviço quando omitido (`app/escala/views.py:706`, `app/chamados/views.py:484-486`, `app/escala/regua_defesa.py:324`).
- Prévia e confirmação do chat (`app/colaboradores/services/troca_pelo_chat.py:58,72-75`), datas da proposta e timestamp próprio da prévia (`app/core/views_ia.py:965-975,1028-1029`).
- Censo `--curar` (`app/ponto/management/commands/censo_fase_12x36.py:427-428`), relógio capturado no comando (`:67-69`), mas omitido na chamada à cura (`:269`).

Caso concreto pelo POST, colaborador ativo com posto, vínculo 12x36 começando 20/12 e âncora 21/12. Piso lido 20/12 23h59, âncora julgada 21/12 00h00 passa pelo `max(hoje,data_inicio)`, gravando vínculo que teria sido recusado na borda (`app/escala/models.py:1112-1118`, `app/colaboradores/services/vinculo.py:317-330`). Também muda o trecho do impacto quando a segunda data transforma início corrente em passado (`app/escala/services/impacto_troca.py:28-42`). Efeito sobre cadastro, previstas, trilha e potencial dinheiro (`app/colaboradores/services/vinculo.py:355-384`, `app/ponto/portas/celula.py:567-581`).

**`_copiar_folga_padrao` — COM EFEITO.** Leitura interna incondicional após copiar o calendário, sem parâmetro (`app/colaboradores/services/vinculo.py:180-195`). Chamado exclusivamente nas duas ramificações do executor (`:314,330`), que já capturou `_hoje` (`:224`). Salvar vínculo novo 6x1 sem folga semanal fixa, com calendário padrão que manda folgar 30/11, começando 30/11 às 23h59. A cópia executada às 00h00 de 01/12 fotografa dezembro/janeiro, omitindo novembro. Altera `FolgaDia`, trabalho calculado e potencial dinheiro (`app/escala/folgas.py:194-213,231-234`, `app/escala/models.py:1393-1397,1430-1467`, `app/ponto/portas/celula.py:567-581`).

**`pos_vinculo.reconciliar_apos_vinculo` — COM EFEITO.** Leitura interna sem parâmetro (`app/colaboradores/services/pos_vinculo.py:56,62-63`). Chamadores:

- Executor do vínculo, dia lido em `app/colaboradores/services/vinculo.py:224`, omitido em `:373-374`.
- Correção retroativa, dias lidos em `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,227`, omitidos em `:238`.
- Resolver dia, a view chama o serviço de veredito por data e depois reconcilia (`app/ponto/views.py:3566-3578`), cada veredito captura agora após trava (`app/ponto/services/veredito_celula.py:369`).

Exemplo `corrigir_escala_retroativa --apply` com início anterior e vigência sem fim, captura de dia às 23h59 de 20/12, regeneração terminando às 06h30 de 21/12. Colaborador sem isenção/veto da régua, com célula de 21/12 prevista para 00h–06h, sem batida. Pós-vínculo inclui dia adicional, julga o turno encerrado e pode gravar furo que ficaria fora com relógio de 20/12 (`app/colaboradores/services/pos_vinculo.py:62-92`, `app/ponto/services/cartorio.py:2460-2465`, `app/escala/services/furos_diarios.py:24-56`, `app/ponto/portas/celula.py:1893-1904`). Tempo efetivo de execução e ocorrência em produção [nao verificado].

**Grupo vínculo/âncora/impacto.** JA FAZ? O piso, regeneração e suplemento já exigem dia explícito (`app/colaboradores/services/vinculo.py:64-79,355-366`, `app/ponto/portas/celula.py:165-169`, `app/ponto/services/cadastro_futuro.py:45-51`). QUANTO AFETA? Buscar `HistoricoVinculo` e `LogAuditoria` da criação/edição de vínculos perto da meia-noite, cruzar início, âncora, corte da empresa, motivo, impacto e comparar vereditos para D e D+1 (`app/colaboradores/models.py:565-584`, `app/colaboradores/services/vinculo.py:29-44,380-409`, `app/core/models.py:295-307`). Quantidade e horário da borda [nao verificado]. CABE NA ORIGEM? Sim. Passar relógio desde as views, chat e comandos, pelo juiz e executor até âncora e impacto. Arquivos citados acima e `app/escala/services/impacto_troca.py:22`.

**Grupo cópia da folga padrão.** JA FAZ? O escritor mensal recebe ano/mês, mas relavra com nova leitura interna (`app/escala/folgas.py:162,231-234,295`). QUANTO AFETA? Cruzar vínculos criados/editados perto da virada mensal e calendário padrão copiado, consultar divergências de foto nos meses D, D+1 e D+2, cruzar diferenças com células e pagamentos (`app/escala/folgas.py:94-121`, `app/colaboradores/services/vinculo.py:402-409`). Quantidade [nao verificado]. CABE NA ORIGEM? Sim, preservar relógio do executor pela cópia, geração e relavra (`app/colaboradores/services/vinculo.py:180-195`, `app/escala/folgas.py:162,179,231,263`).

**Grupo pós-vínculo.** JA FAZ? Já transmite dia explícito à apuração, incluindo hoje, e a escrita de furos é centralizada (`app/colaboradores/services/pos_vinculo.py:89-92`, `app/ponto/portas/celula.py:1877-1905`). QUANTO AFETA? Consultar auditoria de `pos_vinculo` com janela e motivo, perto da meia-noite, cruzar histórico do vínculo, decisões humanas, células e `FuroDiario` da data adicional (`app/colaboradores/services/pos_vinculo.py:99-100`, `app/ponto/services/veredito_celula.py:532-534`, `app/escala/services/leitor_celula.py:487-547`). Quantidade [nao verificado]. CABE NA ORIGEM? Sim, propagar o relógio dos chamadores até o pós-vínculo, cartório e regeneração. O regenerador ainda omite agora em `app/ponto/portas/celula.py:547`.

leitores: `app/colaboradores/services/vinculo.py:99,162,171,192,224`, `app/escala/services/impacto_troca.py:28`, `app/escala/folgas.py:295`, `app/colaboradores/services/pos_vinculo.py:62,68,80,86-89`.

escritores: `app/colaboradores/services/vinculo.py:191,313,317,380,402-409`, `app/escala/folgas.py:209-213`, `app/colaboradores/services/pos_vinculo.py:80,92,96,99`, `app/ponto/portas/celula.py:1893-1904,572`.

perguntas de lei: 0 (`x_2:101-103`, `app/colaboradores/services/vinculo.py:65,182-195`, `app/colaboradores/services/pos_vinculo.py:63,89`).

## 20/12 06:07 · sessao 1c4a161646c8 · - · - · origem=Ronald (tmux)

- **`aplicar_folgas_em_lote` — SEM EFEITO no default.** Permanece `hoje=None` com leitura interna (`app/escala/folgas.py:444,449`). O único chamador de produção injeta o mesmo `agora` e `hoje` obtidos na confirmação do Plano (`app/escala/views_plano_folgas.py:236-247`).

- **`reparentar_folga` — efeito sobre dado e possível dinheiro.** Permanece default interno (`app/escala/folgas.py:520,561`). O comando `reparentar_folgas --apply` omite o dia a cada migração (`app/escala/management/commands/reparentar_folgas.py:26-34`). O signal também omite, pelo wrapper que percorre as folgas (`app/escala/signals.py:185-204`, `app/escala/folgas.py:578-590`). Caso concreto reproduzível pelo comando, empresa corte 21, execução iniciado dia 20/10 às 23h59, folga manual de 20/10 presa em EC encerrada dia 19, EC de destino 12x36, âncora 20/10, célula gerada trabalho, competência não lavrada. Às 00h00 de 21/10, o segundo item passa a `so_rejulgar=True`, sem mês que saiu do defeito, e a célula permanece sem relavra. A leitura posterior em `relavrar_celulas_da_foto` também pode incluir D+1 (`app/escala/folgas.py:295-314,564-574`, `app/ponto/janelas.py:23-75`, `app/escala/models.py:1388-1397,1441-1467`). A FK migra, mas a regeneração que atualizaria DNA, ata e acionaria recálculo mensal pode faltar (`app/ponto/portas/celula.py:345-364,465-470,537-544,572-581,1400-1412`).

- **`recusa_ancora_futura` — efeito sobre cadastro e possível dinheiro.** Permanece default interno (`app/escala/models.py:1085,1112-1119`). `julgar_vinculo` omite data mesmo tendo lido o relógio para o piso (`app/colaboradores/services/vinculo.py:99,162-165`). O comando `corrigir_escala_retroativa` também omite, depois de ler o dia para projetar e antes de relê-lo na regeneração (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185-189,227-243`). Caso concreto, 20/10 às 23h59, colaborador ativo com posto, template 12x36, início 20/10 e âncora 21/10. Às 00h00, durante Salvar ou `--apply`, `max(hoje,data_inicio)` passa a permitir a âncora antes recusada. A porta pode gravar o vínculo e regenerar as células (`app/colaboradores/services/vinculo.py:298-326,355-371`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:192-243`).

**Grupo reparentar.** JA FAZ? A regeneração e a seleção de futuras já exigem `hoje`, o Plano já injeta (`app/ponto/portas/celula.py:140-169`, `app/ponto/services/cadastro_futuro.py:37-63`, `app/escala/views_plano_folgas.py:236-247`). QUANTO AFETA? Consultar `LogAuditoria` das migrações próximas da meia-noite do corte, cruzar antes/depois com `FolgaDia`, vigência, células geradas, DNA e rubricas de `DiaPago` e `FechamentoMensal`, aplicando a guarda de lavra. Contar candidatos e diferenças de rubricas (`app/core/models.py:294-306`, `app/escala/folgas.py:564-574`, `app/escala/models.py:1740-1762`, `app/ponto/models.py:315-350,403-449`). Incidência real [nao verificado]. CABE NA ORIGEM? Sim, injetar no comando e no caminho de salvamento do vínculo, propagando pelo signal, wrapper e relavra. Arquivos `app/escala/folgas.py:231,358,440,461,572`, `app/escala/views.py:651`, `app/escala/signals.py:185`, `app/escala/management/commands/reparentar_folgas.py:22`.

**Grupo âncora.** JA FAZ? O piso exige dia explícito e o executor reutiliza dia para fechar vigências e regenerar (`app/colaboradores/services/vinculo.py:64-80,224,248-278,355-371`). QUANTO AFETA? Consultar auditoria de criar/editar vínculo perto da meia-noite, snapshots de âncora/início, selecionar âncora D+1 e início ≤ D, cruzar células e dinheiro da competência (`app/colaboradores/services/vinculo.py:397-410`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:198-215`). Horário da borda e recusas efetivas [nao verificado]. CABE NA ORIGEM? Sim, propagar dia desde as portas existentes, incluindo `app/colaboradores/views.py:466-478`, `app/colaboradores/services/troca_pelo_chat.py:58,72-75`, `app/escala/regua_defesa.py:307-314`, `app/ponto/management/commands/censo_fase_12x36.py:427-428`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185,227`, `app/colaboradores/services/vinculo.py:99,162,224`, `app/escala/models.py:1085`.

leitores: `app/escala/folgas.py:295,449,561,574`, `app/escala/models.py:1112`, `app/colaboradores/services/vinculo.py:99,162`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185,227`.

escritores: `app/escala/folgas.py:564-569`, `app/ponto/portas/celula.py:345-356,544,572-581,1412`, `app/colaboradores/services/vinculo.py:313,317`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:196-215`, `app/core/observ.py:153`.

perguntas de lei: 0 (L-128, anexo x_2:101-103).

## 20/12 06:06 · sessao 44b66752a01b · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: corrigir a busca no navegador e resolver a regressao de termos curtos | onde: app/templates/colaboradores/partials/painel_situacional.html:57

## 1. Mesmo conjunto, ordem e paginação

**No servidor, sim, enquanto o recorte e os dados permanecerem estáveis.** As duas portas usam `colaboradores_em_operacao`, `filtrar_recorte` e ordenação por `nome, pk`. A plataforma passa pelo mesmo predicado. O período altera a janela das informações apresentadas. (`app/colaboradores/views.py:2758-2759,2814-2836,2935-2956`, `app/colaboradores/services/situacional.py:39-66,171-179`).

**BLOQUEIA 1 — segundo juiz da busca no navegador.**

O servidor encontra os 131 colaboradores do teste com `q=silva jose`. O JavaScript exige que `silva jose` seja um trecho literal de `data-nome`, que contém o nome original em minúsculas. Reprova os 131, inclusive após a chegada dos lotes. O resultado entregue pelo servidor fica invisível ao usuário. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:55-58,113-114`, `app/templates/colaboradores/partials/_ps_linha.html:1`, `app/templates/colaboradores/partials/painel_situacional.html:46-58,117-122,129-143`).

**FILA 1 — o recorte pode mudar entre lotes.**

Contraexemplo: abrir a tela sem `praca_id`, com preferência gravada A, e mudar a preferência para B em outra aba antes do lote de offset 30. A sentinela não transporta a praça efetiva, e o lote consulta novamente a preferência. Entrega as linhas de B a partir da posição 30. (`app/colaboradores/views.py:2733-2737,2886-2892,2922-2923`, `app/templates/colaboradores/partials/painel_situacional.html:306`).

Uma inclusão ou exclusão antes da posição 30 também pode provocar repetição ou salto. A data de operação é recalculada por requisição, inclusive independentemente do `agora` capturado pela view. A garantia de continuidade não atravessa uma mudança de dia ou de universo. (`app/colaboradores/queries.py:62-65`, `app/colaboradores/views.py:2748,2927,2947-2963`).

Ocorrência em produção [nao verificado].

## 2. Aviso dos cortados e rollout

A antecipação dos filtros não modifica o aviso dos cortados. Ele continua consultando separadamente todos os ativos da empresa selecionada sem vínculo vigente, independentemente da praça e da busca. O aviso de empresa fora do rollout é calculado antes de `filtrar_recorte`. (`app/colaboradores/views.py:2740-2746,2759-2782`).

Por exemplo, um colaborador sem escala da praça B continua aparecendo no aviso quando a praça A está selecionada. Essa semântica já existia no código anterior apresentado em `x_7_delta.patch`. (`app/colaboradores/views.py:2773-2782`, `app/templates/colaboradores/partials/painel_situacional.html:3-12`).

## 3. Topo, próximo offset e restantes

No caminho filtrado, os três valores do servidor são coerentes sob dados estáveis. `total_ativos` e `total_linhas` resultam das mesmas linhas materializadas, e os lotes contam o queryset ou os IDs recortados por plataforma. (`app/colaboradores/services/situacional.py:212-237`, `app/colaboradores/views.py:2835-2859,2947-2963`).

**FILA 2 — o total lavrado controla a paginação viva.**

Contraexemplo: placar lavrado com 30 colaboradores. Um novo colaborador entra em operação antes da próxima lavratura. A tela recebe 30 linhas e nenhuma sentinela. O colaborador excedente não será carregado. (`app/colaboradores/views.py:2819-2829,2856-2859`).

Existe produtor cadastrado a cada cinco minutos, com `--apply`. Sua execução efetiva em produção [nao verificado]. (`app/config/crons.py:405-410`, `app/core/management/commands/lavrar_placar_situacional.py:105-106`).

**FILA 3 — contadores de plataforma cobrem apenas a primeira página no caminho do placar.**

Com 131 colaboradores usando `app`, a tela coberta pode apresentar total 131 e cartão APP 30. `by_plat` vem da montagem das primeiras 30 pessoas e alimenta diretamente os cartões. O caminho filtrado calcula sobre todas as linhas. (`app/colaboradores/views.py:2820-2835,2689-2696`, `app/colaboradores/services/situacional.py:225-228`).

**FILA 4 — plataforma possui dois significados.**

Um colaborador com device `apk` e token mais recente `app` passa pelo recorte HTTP `plataforma=apk`, mas aparece como `app` na linha e nos contadores. O filtro de plataforma do navegador lê a plataforma exibida. (`app/colaboradores/services/situacional.py:39-44,185,228`, `app/colaboradores/views.py:3196-3209`, `app/templates/colaboradores/partials/painel_situacional.html:56`).

Além disso, dois devices ativos com o mesmo `ultimo_login` e plataformas diferentes deixam indeterminada a escolha do primeiro device. (`app/colaboradores/services/situacional.py:29-36`).

**FILA 5 — total do paginador pode ficar desatualizado no navegador.**

Contraexemplo: carregar um universo de 131 e depois filtrar para 60. O script que atribui `__psTotalServidor` é protegido por `__pfWired`, que impede sua execução numa nova renderização. O paginador pode continuar anunciando 131 enquanto carrega as 60 linhas. (`app/templates/colaboradores/partials/painel_situacional.html:23-25,96,149-152,180-184,217`).

## 4. Quem escreve e lê os parâmetros

| Parâmetro | Escritor e leitor |
|---|---|
| `empresa_id` | Select, serialização do formulário e ambas as views. `painel_situacional.html:238-242,172`, `views.py:2738,2924` |
| `praca_id` | Select e JS, incluindo valor vazio explícito. A tela grava `situacional_praca`; ambas consultam a preferência quando o parâmetro está ausente. `painel_situacional.html:244-248,174`, `views.py:2733-2737,2922-2923`, `models.py:205-216` |
| `q` | A URL alimenta ambas as views. O campo visível tem `id="ps-q"`, mas carece de `name="q"`. A busca digitada é aplicada localmente. `views.py:2739,2925`, `painel_situacional.html:46-57,250-251` | [nao verificado]
| `plataforma` | Ambas as views recebem o parâmetro HTTP. Os cartões escrevem `st.plats` em localStorage e filtram por `data-plat`. `views.py:2730,2921`, `painel_situacional.html:26-28,56,209-213` |
| `periodo` | Select e ambas as views, com default `7d`. `painel_situacional.html:233-237`, `views.py:2729,2748-2754,2920,2927-2933` |

Caminhos nesta tabela relativos a `app/colaboradores/` para Python e `app/templates/colaboradores/partials/` para HTML.

**O pedido dos lotes não transporta todos os filtros efetivos.** Transporta os parâmetros do GET original, removendo somente `offset`. A busca digitada e a plataforma escolhida pelos cartões ficam no navegador. A praça derivada da preferência pode ficar ausente da URL. São manifestações do BLOQUEIA 1 e das FILAS 1 e 4. (`app/colaboradores/views.py:2886-2892`, `app/templates/colaboradores/partials/painel_situacional.html:172-174,250-251,306`, `app/templates/colaboradores/partials/_ps_lote.html:12`).

## 5. Outros leitores

Na cópia examinada, os dois leitores HTTP do recorte SQL são `painel_situacional` e `painel_situacional_linhas`. O lavrador monta o universo global e o agrupa por empresa. (`app/colaboradores/views.py:2759,2936`, `app/core/management/commands/lavrar_placar_situacional.py:54-61`).

O serviço de chamados possui empresa, praça e busca sobre `ChamadoColaborador`, pertencente a outro painel. O atualizador de células do situacional consulta um colaborador por PK. (`app/chamados/services/painel.py:96-130`, `app/colaboradores/painel_cell.py:74-81`).

A duplicação comprovada da busca do situacional está no JavaScript, conforme BLOQUEIA 1.

## 6. Entradas inválidas

| Entrada | Resultado das portas |
|---|---|
| `empresa_id=abc` | Ambas ignoram o filtro. |
| `praca_id=abc` | Ambas ignoram o filtro SQL. A tela persiste `abc`. |
| `empresa_id=١` | Ambas convertem para ID 1. |
| `q=++` (dois espaços codificados) | Ambas fazem `strip()` e deixam o universo sem filtro de busca. |

(`app/colaboradores/services/situacional.py:20-26`, `app/colaboradores/views.py:2733-2744,2922-2936`).

**FILA 6 — `isdigit()` aceita caracteres que `int()` rejeita.**

`praca_id=²` provoca `ValueError` nas duas portas. A tela grava esse valor antes da conversão, de modo que um GET posterior sem praça explícita volta a encontrar o valor inválido. O lote não escreve a preferência. Situação equivalente de conversão ocorre para `empresa_id=²`. (`app/colaboradores/views.py:2734-2744,2922-2936`, `app/colaboradores/services/situacional.py:20-23`, `app/colaboradores/models.py:212-216`).

Status HTTP observado em produção [nao verificado].

## 7. RED, mutantes e volta

O controle passou com 76 testes. O RED e os seis mutantes registraram falhas. A volta informa 20.979 testes, zero vermelhos e Ruff zero. (`x_4_placar.txt:1-8`, `x_5_volta.txt:1`). [nao verificado]

| Execução | Conferência da mordida |
|---|---|
| RED | Compatível com a busca manual, pela falha do censo, nome sem acento, CPF mascarado e composição. `x_4_placar.txt:2`, `app/core/tests/test_contract_busca.py:69-74`, `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:103-117` |
| M1 | Falham matrícula, nome e censo, entre outros. O retorno literal dos três `icontains` preservaria a busca por matrícula. A alteração exata [nao verificado]. `x_4_placar.txt:3` |
| M2 | Falha a composição de empresa, praça e busca. Qual restrição foi retirada [nao verificado]. `x_4_placar.txt:4` |
| M3 | Falha o teste que exige 403 e nenhuma consulta à tabela de colaboradores. Compatível com quebra da autorização. `x_4_placar.txt:5`, `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:119-125` |
| M4 | Falha a composição. Distinguir sua mutação da M2 [nao verificado]. `x_4_placar.txt:6` |
| M5 | Falham gate e composição. Compatível com substituir o queryset operacional pelos resultados integrais do juiz. `x_4_placar.txt:7`, `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:103-117` |
| M6 | Falham CPF cru e mascarado, matrícula, nome e censo. Compatível com busca manual somente pelo nome. `x_4_placar.txt:8` |

**FILA 7 — há lacunas concretas nos selos.**

- O caso CPF tem um resultado. `_assert_recorte` só solicita lotes a partir de 30 resultados. Um lote que falhasse exclusivamente na busca por CPF inteiro sobreviveria a esse teste. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:89-96,108-111`).
- Os testes extraem IDs do HTML, antes da execução do segundo filtro. Portanto, aceitam o contraexemplo do BLOQUEIA 1. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:76-96`).
- O selo anterior de integração verifica presença do listener e dos atributos HTML, sem conferir quais nomes o JavaScript aprova. (`app/colaboradores/tests/test_selo_lotes_x_paginador.py:69-98`).

Os diffs individuais dos mutantes e as asserções exatas que falharam [nao verificado]. O placar sozinho não certifica o motivo de cada morte.

## 8. O recorte por PK

O filtro é uma interseção. O queryset operacional recebido continua sendo a base, e `pk__in` restringe essa base aos resultados do juiz. O colaborador sem vínculo vigente permanece excluído. (`app/colaboradores/services/situacional.py:16-26`, `app/colaboradores/queries.py:50-65`).

| Termo | Juiz e portas HTTP |
|---|---|
| Somente espaços | O juiz direto não encontra nome nem matrícula numérica contendo espaços. Ambas as portas removem os espaços e dispensam a busca. |
| `col204` | O juiz consulta exclusivamente o PK 204. As portas exigem também pertencimento ao recorte operacional. |
| CPF inteiro | Igualdade com o CPF cru ou mascarado. Ambas usam o mesmo resultado. |
| Termo sem correspondência | Queryset vazio nas duas portas. |

(`app/core/busca.py:48-76,129-149`, `app/colaboradores/models.py:302,319`, `app/colaboradores/views.py:2739,2925`, `app/colaboradores/services/situacional.py:24-26`).

O limite de 20 candidatos do formatador `_colab` não se aplica ao painel, que chama diretamente `qs_colaborador`. (`app/core/busca.py:152-156`, `app/colaboradores/services/situacional.py:25`).

## 9. Outras diferenças de resultado

**BLOQUEIA 2 — regressão de termos curtos e conectivos.**

Contraexemplo sintético: colaborador operacional chamado `ALVO DA [nome]`.

- Antes, `q=da` encontrava o colaborador pelo `nome__icontains`, e o filtro JavaScript também o aprovava.
- Agora, `palavras_do_nome('da')` devolve uma lista vazia. O juiz procura somente matrícula contendo `da`, devolvendo zero resultados para esse colaborador.

O mesmo ocorre com uma única letra, como `q=a`. Essa perda ultrapassa as mudanças explicitadas na pergunta. (`x_7_delta.patch`, hunk de `views.py` a partir da antiga linha 2779, `app/core/busca.py:56,63-65,139-146`, `app/templates/colaboradores/partials/painel_situacional.html:57`).

O campo promete busca por nome, CPF e matrícula. Na interação normal, o navegador consulta exclusivamente `data-nome`. A promessa de busca por CPF e matrícula continua sem cumprimento, conforme BLOQUEIA 1. (`app/templates/colaboradores/partials/painel_situacional.html:46-57,250-251`, `app/templates/colaboradores/partials/_ps_linha.html:1`).

## 10. Censo

**Confere.** As oito ocorrências restantes de `nome__icontains` em `views.py` estão nas linhas 46, 49, 683, 1160, 1831, 1833, 1840 e 1842. O contrato contabiliza também as ocorrências em nomes de campos relacionados. `situacional.py` utiliza `qs_colaborador` e não contém ocorrência da expressão censada. (`app/colaboradores/views.py:46,49,683,1160,1831,1833,1840,1842`, `app/core/tests/test_contract_busca.py:37-45,61`, `app/colaboradores/services/situacional.py:16-26`).

A migração SQL está correta. Os dois bloqueios recaem sobre o comportamento da busca oferecido ao usuário. As sete filas cobrem condições de paginação, contadores, parâmetros inválidos e lacunas de prova, com ocorrência efetiva em produção [nao verificado].

## 20/12 06:04 · sessao 87bf8010c1fc · SELOS-LENTOS-CENSO-300 · censo · origem=Code

RESUMO: achado | proximo: baratear a sondagem de descritores dos shims e medir novamente os seis lotes | onde: bin/tests/test_codex_n_vagas.sh:205

## 4. Estado dividido entre casos

**O selo já roda em paralelo.** São seis lotes com cenários próprios, disputando 57 casos e 88 mutantes por meio de uma fila. O `mkdir` de `tomada.<n>` atribui cada unidade a um único lote. `bin/tests/test_codex_n_vagas.sh:108-125,112,1275-1280,1417-1423`.

| Estado | Efeito sobre o paralelismo | Evidência |
|---|---|---|
| Pastas | Cada lote possui seu próprio `$T`, repositório vivo, worktrees e executáveis falsos. | `bin/tests/test_codex_n_vagas.sh:125-168,307-309` |
| Configuração de vagas | Cada lote modifica seu próprio `refs/heads/main`. Casos simultâneos dentro do mesmo lote disputariam essa configuração. | `bin/tests/test_codex_n_vagas.sh:182-193` |
| Travas | Vagas, meta, gêmea legada, diretórios das worktrees, gate, slots e respostas pertencem ao cenário do lote. | `bin/codex_admissao.py:231-278`, `bin/codex_pergunta.sh:731-748,1001-1061` |
| arquivos de resultado | `cap_*`, `saida_*`, `rc_*` e `rc_bg` reutilizam nomes entre casos. Exigem execução sequencial dentro de cada cenário. | `bin/tests/test_codex_n_vagas.sh:323-346,839-865` |
| Código mutado | Cada lote sobrescreve suas próprias cópias do wrapper, titular e `pausar.sh`. Dois mutantes no mesmo cenário interfeririam entre si. | `bin/tests/test_codex_n_vagas.sh:1383-1400` |
| Processos | As buscas de PID partem dos lançadores dos casos. O guarda adota órfãos e encerra seus descendentes antes da limpeza final. | `bin/tests/test_codex_n_vagas.sh:38-107,384-395,855-865` |
| Relógio | A janela `+%H%M` é simulada. Os demais horários, prazos e esperas usam relógio real. | `bin/tests/test_codex_n_vagas.sh:233-237,479-482,603-605,777-797` |
| Portas | O helper de saúde recebe um `curl` falso pelo `PATH`, com resposta e latências controladas pelo selo. | `bin/codex_health.sh:11-13`, `bin/tests/test_codex_n_vagas.sh:288-295,313-316` |
| CPU | Cada lote escolhe uma CPU da máscara disponível, por módulo. Com menos de seis CPUs, alguns lotes compartilham CPU. | `bin/tests/test_codex_n_vagas.sh:169-175` |

**Risco do paralelismo:** os cenários são independentes no disco, mas a carga de CPU e a duração das esperas podem alterar o resultado das provas temporais. Há casos que exigem resposta em menos de 15 segundos e outros que esperam acontecimentos específicos mediante sondagens limitadas. A distribuição efetiva de CPU e o gargalo da VM são [nao verificado]. `bin/tests/test_codex_n_vagas.sh:601-605,759-762,849-865,876-880`.

A máscara de cada lote precisa continuar contendo pelo menos duas CPUs. Fixar o lote inteiro em uma CPU tornaria indistinguível a retirada do `taskset` que os mutantes `cpu_construtor` e `cpu_leitura` julgam. `bin/tests/test_codex_n_vagas.sh:171-173,498-510,1329-1330`.

O ambiente merece atenção. `_env` acrescenta os caminhos e controles do cenário ao ambiente herdado. O wrapper também aceita `CODEX_LOGD`, cujo valor o selo não fixa expressamente. Os valores herdados na VM são [nao verificado]. `bin/tests/test_codex_n_vagas.sh:312-334,841-844`, `bin/codex_pergunta.sh:171`.

A suíte oferece isolamento adicional por `bwrap`, com rede e PID isolados, raiz somente leitura e `/tmp` próprio. `bin/suite_impacto_host.sh:218-221`.

## 5. Barateamentos possíveis

Em ordem de prioridade para experimentação. O ganho em segundos de cada proposta é [nao verificado].

### A. Baratear a sonda de descritores

**Achado principal.** `_env` habilita `SHIM_FD` em todas as chamadas. Os shims de `git` e `python3` percorrem `/proc/$$/fd/*` e lançam um `readlink` individual para cada descritor. O shim de Docker repete a operação. `bin/tests/test_codex_n_vagas.sh:198-207,281-285,317`.

O único consumidor encontrado dos arquivos `fd_vaga.*` é `c_lease_fds`. Ele exige ausência de descritores de vaga nos auxiliares, além de examinar separadamente os descritores do executor. `bin/tests/test_codex_n_vagas.sh:685-695`.

Dois barateamentos possíveis:

- Agrupar os `readlink` numa única invocação por shim, preservando a identificação de todos os descritores.
- Habilitar expressamente o rastreamento durante todo o `c_lease_fds`, que contém a asserção correspondente, deixando os demais casos livres desse custo. `bin/tests/test_codex_n_vagas.sh:205,283,317,685-695`.

**Risco:** uma sonda desativada ou que inspecione o PID errado tornaria vacuamente verdadeira a ausência de `fd_vaga.*`. `bin/tests/test_codex_n_vagas.sh:694`.

**Prova proposta:** fazer chegar deliberadamente um descritor de vaga aos shims numa rodada descartável de validação e exigir o diagnóstico existente `lease_fds: git/docker/python3 viram fd de vaga:`. Depois exigir verde no caso original e na bateria completa. Preservar também os demais comportamentos dos shims, especialmente o bloqueio de `PY_BLOQ`. `bin/tests/test_codex_n_vagas.sh:203-207,694,1125-1139`.

### B. Reutilizar os objetos Git imutáveis da configuração

Cada `_limpa_vagas` repõe `N=2`. Para isso, `_conf` executa `hash-object`, dois `mktree`, `commit-tree` e `update-ref`, mesmo quando o conteúdo é igual ao de reposições anteriores. `bin/tests/test_codex_n_vagas.sh:183-193,378-382`.

É possível reutilizar o identificador da árvore Git por conteúdo integral da configuração, dentro do mesmo repositório descartável, mantendo `commit-tree` e `update-ref` em cada publicação. `bin/tests/test_codex_n_vagas.sh:183-190`.

**Risco:** reutilizar a árvore errada eliminaria justamente as transições de N e as configurações inválidas que o selo pretende julgar. `bin/tests/test_codex_n_vagas.sh:447-457,936-965`.

**Prova proposta:** conferir o blob publicado em cada transição, incluindo arquivo ausente, N inválido e meta inválida. Exigir as mortes existentes de `conf`, `vagas_n`, `meta_s`, `vagas_n_m6` e `adm:confere_n`. `bin/tests/test_codex_n_vagas.sh:1290-1306,1345`.

### C. Evitar o cenário completo no processo agregador

O pai monta repositório, commits, shims, série de saúde, arquivos de entrada e vagas antes de lançar os seis lotes. Cada lote repete a montagem. `bin/tests/test_codex_n_vagas.sh:121-309,1417-1418`.

Na execução integral, o pai usa as fontes originais para conferir as guardas, valida a tabela e agrega os resultados. O cenário completo pode ficar reservado aos lotes e à modalidade `SO_CASOS`. `bin/tests/test_codex_n_vagas.sh:1259-1264,1370-1381,1417-1450`.

Há também uma economia menor. `HASH3` é produzido por um commit de renomeação, mas não possui consumidor identificado no selo. `HASH2`, por sua vez, é usado pelo caso de base velha. `bin/tests/test_codex_n_vagas.sh:157-161,594`.

**Risco:** suprimir acidentalmente verificações de inicialização, a exigência de duas CPUs, o universo da admissão ou a montagem necessária a `SO_CASOS`. `bin/tests/test_codex_n_vagas.sh:125,171-195,1260-1264`.

**Prova proposta:** preservar essas verificações e seus diagnósticos, conferir a modalidade isolada e exigir o inventário integral e as mesmas mortes na execução normal. `bin/tests/test_codex_n_vagas.sh:1370-1381,1441-1450`.

### D. Limitar o acúmulo de worktrees descartáveis

`_nova_wt` cria uma worktree para cada chamada que precisa de uma nova cópia. A limpeza ordinária de vagas deixa as worktrees anteriores registradas. O wrapper consulta a lista completa das worktrees em seu pre-check. `bin/tests/test_codex_n_vagas.sh:307-309,323-334,378-382,839-844`, `bin/codex_pergunta.sh:714-716`.

Vale medir a remoção das worktrees de unidades concluídas, após comprovar o término dos seus processos. Isso pode reduzir o custo das consultas Git posteriores e o volume da limpeza final. A economia líquida, descontado o custo das remoções, é [nao verificado].

**Risco:** remoção prematura mascararia uma lease ainda presa, alteraria o teste de reutilização da mesma worktree ou destruiria a evidência de uma recusa. `bin/tests/test_codex_n_vagas.sh:799-835,1083-1096,1202-1225`.

**Prova proposta:** manter todas as worktrees durante cada unidade, inclusive seus subcenários, e conservar a limpeza final do guarda. Exigir especialmente as mortes de `adm:wt_lease`, `adm:wt_passa`, `adm:confere_wt`, `vivo_fim` e `recusa_flock`. `bin/tests/test_codex_n_vagas.sh:1342-1346,1362-1364`.

### E. Calibrar a quantidade de lotes

`LOTES=6` já fornece distribuição dinâmica por unidade. A quantidade pode ser calibrada pela duração real das unidades e pela máscara disponível, preservando a fila e a agregação existentes. `bin/tests/test_codex_n_vagas.sh:111,171-175,1275-1280,1417-1423`.

**Risco:** aumentar a concorrência pode ampliar a latência das sondagens e derrubar provas temporais legítimas. `bin/tests/test_codex_n_vagas.sh:603-605,759-762,849-865`.

**Prova proposta:** medir a bateria integral repetidamente na VM, inclusive na condição de carga das voltas, exigindo conclusão abaixo do teto vigente e veredito idêntico. `bin/suite_impacto_host.sh:19,47-59`.

### Esperas que fazem parte das provas

Preservaria os seguintes intervalos até existir uma prova equivalente por acontecimento observado:

- Consulta de saúde de 9 segundos, interrompida pelo prazo de 5 segundos, inclusive o mutante `timeout 20`. `bin/tests/test_codex_n_vagas.sh:479-482,1323`.
- FIFO com leitor ou escritor atrasado e limite de 15 segundos para a recusa. `bin/tests/test_codex_n_vagas.sh:601-611,759-768`.
- Controles de meta presa aquém e além do prazo. `bin/tests/test_codex_n_vagas.sh:771-798`.
- Espera de slot, resposta, pulso de pausa e morte ordenada do executor. `bin/tests/test_codex_n_vagas.sh:868-919,1161-1177,1227-1235`.

**Critério comum de aceitação de qualquer cura:** 57 casos distintos, 88 mutantes distintos, 88 executados, 88 mortos pela `FALHA` esperada de cada unidade, zero falhas contra a base e todos os lotes terminados em rc 3. O pai deve continuar sendo quem emite o veredito final. `bin/tests/test_codex_n_vagas.sh:112,1370-1450`.

## 6. Censo fechado das partes candidatas à cura

### A. Sondagem de descritores

| Arquivo ou variável | Escritores | Leitores |
|---|---|---|
| `SHIM_FD` | `_env` | Shims de Git, Python e Docker. `bin/tests/test_codex_n_vagas.sh:205,283,317` |
| `$T/fd_vaga.*` | Os três shims | `c_lease_fds`. `_limpa_vagas` remove. `bin/tests/test_codex_n_vagas.sh:205,283,381,694` |
| `$T/fakebin/git`, `python3`, `docker` | Montagem do cenário | Comandos chamados pelo wrapper pelo `PATH`. `bin/tests/test_codex_n_vagas.sh:199-208,281-285,313` |
| `$CAPTURA.fds` | Codex falso | `c_lease_fds`. `_limpa_vagas` remove. `bin/tests/test_codex_n_vagas.sh:219,381,687-692` |
| `PY_BLOQ` e respectivos arquivos de sincronização | `_env`, shim Python e `c_go_morto` | Shim Python e `c_go_morto`. `bin/tests/test_codex_n_vagas.sh:203,318,1127-1131` |

### B. Configuração e objetos Git

- `_conf` escreve blob, árvores, commit e `refs/heads/main`. `_n` fornece o conteúdo, inclusive nas reposições de `_limpa_vagas`. `bin/tests/test_codex_n_vagas.sh:183-193,378-382`.
- Os demais escritores pela via `_n`/`_conf` são os cenários de teto, redução de N, valores inválidos, vaga única, meta, leases, M6, gêmea, morte do titular, GO e TERM. `bin/tests/test_codex_n_vagas.sh:423-460,559,661-706,773-800,927-961,1053-1072,1127,1162,1206`.
- O wrapper lê o blob na admissão e novamente na autorização. Também lê o SHA de main para a projeção. `bin/codex_pergunta.sh:616-624,807,1102-1104`.
- O titular recebe N pelos argumentos e pelo protocolo `CONFERE`, consultando o universo e as leases. `bin/codex_admissao.py:67-72,202-225,231-278`.
- `HASH`, `HASH2` e `HASH3` nascem na montagem Git. `HASH` alimenta configuração e chamadas, `HASH2` alimenta o caso de base velha, e não foi encontrado leitor de `HASH3`. `bin/tests/test_codex_n_vagas.sh:153-161,190,309,325-334,594,843`.

### C. Cenário do pai e worktrees

- O guarda cria a raiz e exporta `TMPDIR`. Cada pai ou lote cria seu `$T`. O guarda é responsável pela remoção final da raiz. `bin/tests/test_codex_n_vagas.sh:45-57,90-107,125`.
- As fontes `orig.sh`, `orig_adm.py` e `orig_pz.sh` são escritas na montagem. O pai lê as fontes para o inventário das guardas. Os lotes as leem para restaurar e aplicar mutantes. `bin/tests/test_codex_n_vagas.sh:133,165-167,1370-1375,1383-1399`.
- `UNI` é escrito pela consulta `--universo` e lido por `_prov`. `CPU_SELO` e `CPU_OUTRA` são escritos por `_cpu_do_lote` e lidos pela montagem de recursos e pelo caso de afinidade. `bin/tests/test_codex_n_vagas.sh:171-175,195-197,498-510`.
- `N` é inicializado na montagem e incrementado por `_nova_wt`, com compensação expressa quando `_roda` é lançado em subshell. `WTN` é escrito por `_nova_wt` ou `_roda` com `WT_X`. `bin/tests/test_codex_n_vagas.sh:299,307-309,325,572`.
- Os leitores diretos de `WTN` são os lançadores e os casos que examinam descritores, reutilizam worktree, trocam inode, matam titular, executam descarte ou verificam commit. `bin/tests/test_codex_n_vagas.sh:326-334,689-692,801-812,843,949-952,1074,1207,1249`.
- O Git registra cada worktree criada. O wrapper consulta registro, HEAD, Git comum, backpointer e inventário. O titular trava o diretório e compara seu inode na autorização. `bin/tests/test_codex_n_vagas.sh:309`, `bin/codex_pergunta.sh:714-722,800-803,1107-1113`, `bin/codex_admissao.py:202-225,228-244,272-278`.
- Os escritores especiais da worktree são a ação do Codex falso, a troca de diretório em M6, o descarte executado em `recusa_morte` e o commit da porta em `enc_limpa`. `bin/tests/test_codex_n_vagas.sh:227,949-951,1220-1224,1242-1250`.

### D. Fila e quantidade de lotes

| Estado | Escritor | Leitor |
|---|---|---|
| `LOTES` | Declaração inicial | Laços de lançamento e coleta do pai. `bin/tests/test_codex_n_vagas.sh:111,1418-1419` |
| `LK` | Argumento de `--lote` | Escolha de CPU, declaração e despacho. `bin/tests/test_codex_n_vagas.sh:122,172,1275-1280,1370` |
| `declaradas.<k>` | `_vez` | Pai, comparação de listas e inventário. `bin/tests/test_codex_n_vagas.sh:1276,1422,1435-1442` |
| `tomada.<n>` | `_vez`, por `mkdir` | Demais concorrentes de `_vez`. `bin/tests/test_codex_n_vagas.sh:1276` |
| `res.<n>` | `_fecha_vez` | Agregador de resultados. `bin/tests/test_codex_n_vagas.sh:1269-1274,1435-1439` |
| `tab.<n>` | Executor do mutante | `_confere_tab`. `bin/tests/test_codex_n_vagas.sh:1383,1400-1406,1425-1433` |
| `lote.<k>` | Redirecionamento do pai | Pai, após `wait`. `bin/tests/test_codex_n_vagas.sh:1418-1422` |
| `mutantes.txt` | Pai, via `_confere_tab` | Contagem, impressão e veredito final. `bin/tests/test_codex_n_vagas.sh:1429,1434,1443-1450` |

### Quem chama o selo

- `bin/suite_impacto_host.sh` percorre `bin/tests/test_*.sh` da candidata e aplica o teto de 300 segundos neste selo. `bin/suite_impacto_host.sh:16-26,47-59,433-438`.
- `bin/regua.sh` também percorre e executa todos os `tests/test_*.sh`. `bin/regua.sh:138-145`.
- `bin/volta_intermediaria.sh` chama a bateria de host, inclusive na modalidade `--somente-host`. `bin/volta_intermediaria.sh:16-33,75`.
- A via de impacto passa por `suite.sh`, `vizinhos_da_volta.py` e `suite_impacto.py`. `bin/suite.sh:265-272`, `bin/vizinhos_da_volta.py:33`, `bin/suite_impacto.py:289-306`.
- O próprio selo relança a si mesmo por meio do guarda, do pai e dos lotes. `bin/tests/test_codex_n_vagas.sh:117-123,1418`.
- O teto de 300 segundos também possui asserção explícita em `bin/tests/test_suite_impacto.py:965-973`.

Outros lançamentos manuais, automações externas e a identidade das duas voltas que atingiram o teto são [nao verificado]. A economia efetiva das propostas permanece [nao verificado].

## 20/12 06:04 · sessao 611abff9f316 · SELOS-LENTOS-CENSO-300 · censo · origem=Code

RESUMO: achado | proximo: medir duracao por caso, mutante e lote, discriminando esperas e custo dos processos | onde: bin/tests/test_codex_n_vagas.sh:1279 e :1403

## 1. Mapa dos casos e mutantes

O selo declara **57 casos e 88 mutantes, totalizando 145 unidades**. São 78 tags de mutação distintas, distribuídas em 70 mutantes do wrapper, 13 de `codex_admissao.py` e 5 de `pausar.sh`. Cada mutante executa novamente seu caso inteiro e precisa produzir a falha específica esperada. (`bin/tests/test_codex_n_vagas.sh:112,1255-1258,1282-1369,1383-1411`)

### Grupos de prova

Na tabela, cada caso apresenta entre parênteses **número de mutantes / número de chamadas previstas ao wrapper por execução do caso**, considerando o percurso completo até o fim.

| Grupo | Casos | Mutantes | Casos e chamadas previstas |
|---|---:|---:|---|
| Capacidade, configuração e reuso | 8 | 7 | `vagas_n` (3/9), `vagas_n_m6` (1/1), `teto` (1/5), `n_presas` (0/2), `n_mais_1` (1/5), `n_alem` (1/3), `reuso` (0/3), `vagas1` (0/2). `bin/tests/test_codex_n_vagas.sh:398-463,956-969` |
| Portão por concorrência, saúde e legado | 8 | 16 | `carga` (1/2), `janela` (4/6), `health` (3/5), `health_lento` (4/5), `comum` (0/3), `estado_alheio` (1/2), `portao_vaga1` (1/3), `gemea_so` (2/4). `bin/tests/test_codex_n_vagas.sh:465-495,512-533,1029-1050` |
| Provisionamento, meta-trava, pausa e censo | 6 | 5 | `vaga_io` (1/4), `provisao` (1/2), `meta_abre` (1/2), `meta_ocupada` (1/1), `pausa_espera` (1/2), `censo_sem_vaga` (0/1). `bin/tests/test_codex_n_vagas.sh:534-587` |
| Afinidade de CPU | 1 | 4 | `cpuset` (4/4), incluindo leitura e verificador. `bin/tests/test_codex_n_vagas.sh:497-511` |
| Trilha, projeção, histórico e resultados | 9 | 15 | `trilha` (4/5), `trilha_fecha` (2/2), `publica` (1/1), `estado_leitor` (0/0), `normaliza` (1/3), `fim_motivo` (1/3), `historico` (3/3), `registro_naoreg` (2/4), `fecho_meta` (1/2). `bin/tests/test_codex_n_vagas.sh:588-658,712-798` |
| Leases, descritores e exclusividade da wt | 7 | 6 | `lease_dono_morto` (1/2), `lease_titular_morto` (1/3), `lease_fds` (0/2), `lease_legado` (0/2), `lease_pid` (0/1), `mesma_wt` (2/5), `gemea_n2` (2/2). `bin/tests/test_codex_n_vagas.sh:660-710,799-836,1052-1068` |
| Espera, pausa e revalidação M5/M6 | 9 | 22 | `m5_slot` (4/1), `m5_gate_preso` (2/1), `m5_resposta` (2/2), `m6` (7/6), `m5_pz_meta` (1/0), `pz_seq10` (1/0), `pz_soltar_duplo` (1/0), `trava_quebrada` (3/3), `prazo_espera` (1/1). `bin/tests/test_codex_n_vagas.sh:868-955,970-1028,1227-1236` |
| Morte de processos e proteção da wt | 8 | 12 | `mesma_wt_morte` (1/2), `vaga_inutil` (2/2), `fecho_sem_titular` (1/1), `go_morto` (1/1), `sigpipe` (2/1), `sigterm` (3/1), `coproc_morto` (1/1), `recusa_morte` (1/1). `bin/tests/test_codex_n_vagas.sh:1069-1226` |
| Encadeamento | 1 | 1 | `enc_limpa` (1/1). Prova a recusa de armar a cadeia quando o hook deixa a wt suja. `bin/tests/test_codex_n_vagas.sh:1237-1254` |
| **Total** | **57** | **88** | Contagem das listas em `bin/tests/test_codex_n_vagas.sh:1255-1258,1282-1369` |

### Paralelismo

- **Seis lotes paralelos**, cada um com cenário, repositório vivo e shims próprios. A distribuição é dinâmica, por `mkdir` exclusivo na fila de unidades. (`bin/tests/test_codex_n_vagas.sh:108-112,125-149,1275-1279,1417-1423`)
- Dentro de cada lote, os casos são executados em série, seguidos dos mutantes em série. Um lote pode começar mutantes enquanto outro ainda executa um caso original. (`bin/tests/test_codex_n_vagas.sh:1279,1383-1411`)
- Dentro dos casos há concorrência deliberada. `_prende` lança um wrapper em segundo plano e aguarda sua chegada ao Codex antes de prosseguir. `_bg` permite interferir na chamada enquanto ela está admitida. Os casos também criam detentores de travas e processos de leitura/escrita em FIFO. (`bin/tests/test_codex_n_vagas.sh:331-342,411-416,602-606,839-854`)
- `pz_soltar_duplo` executa duas retiradas de pausa simultaneamente, ambas aguardando a meta. (`bin/tests/test_codex_n_vagas.sh:997-1008`)
- `SO_CASOS` executa somente os casos selecionados, em série, sem mutantes, com veredito próprio. (`bin/tests/test_codex_n_vagas.sh:1259-1264`)

## 2. Onde o tempo pode ir

### 2.1. Volume de processos e operações repetidas

Contagem estática dos percursos completos dos casos, ponderada pela tabela de mutantes. Saídas antecipadas e desvios provocados pela mutação podem alterar a quantidade efetivamente executada.

| Operação | Originais | Mutantes | Total |
|---|---:|---:|---:|
| Wrapper via `_roda` | 85 | 175 | 260 |
| Wrapper via `_prende` | 35 | 44 | 79 |
| Wrapper via `_bg` | 19 | 62 | 81 |
| Wrapper direto de leitura/verificador | 2 | 8 | 10 |
| **Chamadas ao wrapper** | **141** | **289** | **430** |
| Chamadas a `pausar.sh` | 10 | 19 | 29 |

Fontes da contagem: corpos dos casos em `bin/tests/test_codex_n_vagas.sh:398-1254`, tabela de repetição em `bin/tests/test_codex_n_vagas.sh:1282-1369`.

Outros custos identificáveis:

- **Sete montagens de cenário**, considerando o pai e os seis lotes. Cada montagem cria um Git temporário, commits, arquivos de prova, shims e configuração. (`bin/tests/test_codex_n_vagas.sh:125-197,1417-1418`)
- **Até 409 criações de worktrees** nos percursos contabilizados, descontadas as chamadas de leitura e as reutilizações explícitas de wt. A limpeza entre unidades conserva as worktrees existentes. Isso faz crescer a listagem consultada pelo wrapper dentro de cada lote. (`bin/tests/test_codex_n_vagas.sh:307-309,325,378-382,807-830,1087`; `bin/codex_pergunta.sh:714-716`)
- Cada unidade concluída impõe uma limpeza adicional pelo executor da fila. São 145 chamadas de limpeza, além das internas aos casos. Cada limpeza republica a configuração mediante cinco comandos Git quando `_n 2` segue o percurso normal. Estas limpezas externas representam 725 chamadas Git previstas. (`bin/tests/test_codex_n_vagas.sh:183-193,378-382,1279,1403`)
- Cada mutante restaura três arquivos e lança um Python para aplicar a alteração. São **264 comandos `cp` e 88 lançamentos de Python** previstos apenas na preparação das mutações. (`bin/tests/test_codex_n_vagas.sh:1388-1400`)
- Há cópia explícita da árvore da wt no cenário de troca de inode de `m6`, uma vez no caso e até sete vezes em suas repetições mutantes. (`bin/tests/test_codex_n_vagas.sh:945-953,1288-1292,1345,1362`)
- No ramo de leitura de `cpuset`, a primeira chamada que encontra a cópia por hash ausente executa `git archive | tar`, seguido de `chmod -R`. A cópia existente é reutilizada. (`bin/codex_pergunta.sh:928-938`; `bin/tests/test_codex_n_vagas.sh:502-508`)

### 2.2. Custo interno de uma chamada ao wrapper

Uma chamada construtora normal, bem-sucedida, com o primeiro slot livre, percorre aproximadamente **25 invocações Git e 28 lançamentos de Python**, além de comandos auxiliares de shell. A contagem segue os sítios abaixo.

| Custo | Sítios |
|---|---|
| Git de identificação do repo, hash e configuração | `bin/codex_pergunta.sh:134,143,616` |
| Git de registro, topologia e base da wt | `bin/codex_pergunta.sh:714-720,796` |
| Três inventários da árvore, cada um com quatro consultas Git ordinárias, leitura dos arquivos e cálculo dos blobs | `bin/codex_pergunta.sh:360-425,799,1107,1199` |
| Git adicional na projeção e revalidação | `bin/codex_pergunta.sh:807,1102,1110-1113` |
| Pythons de fronteira, universo, censo, titular, projeção, trilha, abertura de arquivos, inventário e preparação do prompt | `bin/codex_pergunta.sh:191,218,248,574,599,619,729,754,799,807-809,836,854,870,900,908,1000,1018,1048,1072-1073,1107,1115,1138,1194-1199,1255` |

Há ainda uma amplificação relevante:

- **Todo Git e Python lançado pelo wrapper passa por um shim Bash**, que percorre os descritores em `/proc` e chama `readlink` para detectar herança indevida de vagas antes de executar o binário real. (`bin/tests/test_codex_n_vagas.sh:198-207,312-318`)
- `codex_admissao.py` é carregado na consulta `--universo`, no titular e novamente por `importlib` na projeção de abertura. (`bin/codex_pergunta.sh:462-466,619,754,807`; `bin/codex_admissao.py:42-49,310-320`)
- O `disjuntor.py --censo` do cenário sai pelo caminho falso antes do `exec(compile(...))` que carregaria o módulo real. O wrapper atual chama esse caminho CLI. (`bin/tests/test_codex_n_vagas.sh:136-148`; `bin/codex_pergunta.sh:729`)
- O cenário prepara uma lista falsa de nomes, mas não copia `raspar_publico.py` para a raiz temporária. A tentativa de raspagem está no percurso do wrapper e tem fallback de pergunta retida. (`bin/tests/test_codex_n_vagas.sh:132-168,297,313`; `bin/codex_pergunta.sh:894-913`)

O custo efetivo de inicialização de processos, Git, importações, descritores, E/S e concorrência pelos vCPU permanece **[nao verificado]**.

### 2.3. Prazos de trava e de protocolo

| Prazo | Onde pode ser consumido |
|---|---|
| **30 s** padrão da meta | Admissão, revalidação e fecho. `bin/tests/test_codex_n_vagas.sh:192`; `bin/codex_pergunta.sh:597,747,1099` |
| **1 s** de meta | `meta_ocupada`, uma execução original e uma mutante. `bin/tests/test_codex_n_vagas.sh:558-565,1310` |
| **2 s + 2 s** potenciais | Em `m6_meta`, a meta fica presa enquanto se espera o rc. Podem vencer sucessivamente a autorização e a tentativa de fecho. O caso tem sete mutantes. `bin/tests/test_codex_n_vagas.sh:927-929`; `bin/codex_pergunta.sh:597,1099` |
| **2 s e 8 s** de meta | As duas fases de `fecho_meta`, repetidas pelo mutante correspondente. `bin/tests/test_codex_n_vagas.sh:773-797,1339` |
| **30 s** | `pausar.sh`, publicação e retirada sob a meta. `bin/pausar.sh:23-30,53,88` |
| **60 s** | Aquisição de trava pelos detentores artificiais dos casos. `bin/tests/test_codex_n_vagas.sh:411,560,569,776,789` |
| **1 s por tentativa** | Esperas de gate, slot e resposta do construtor. `bin/codex_pergunta.sh:988-992,1007-1057` |
| **2 s / 3 s** | Prazo forçado da resposta em `m5_resposta` e do slot em `prazo_espera`. `bin/tests/test_codex_n_vagas.sh:914-918,1227-1235` |
| **20 s por leitura** | Resposta inicial do titular, `CONFERE` e prova de vida. `bin/codex_pergunta.sh:553-559,758,1104-1106` |
| **30 s / 50 s** | Escalada de encerramento do executor e espera de RC após [nome]. `bin/codex_pergunta.sh:561-567,1140`; `bin/codex_admissao.py:139-145` |
| **1929 s** | TIMEOUT padrão do construtor, empregado em orçamentos sucessivos de espera e execução. `bin/codex_pergunta.sh:151-165,1006,1056,1145` |
| **75 s** | Trava de encadeamento `lanca.lock`. `bin/codex_pergunta.sh:658-675` |
| **1800 s**, depois **20 s** e **60 s por comando de limpeza** | Guarda do selo, encerramento e limpeza de processos/temporários. `bin/tests/test_codex_n_vagas.sh:38,72-106` |
| **300 s**, com escalada após **5 s** | Teto externo efetivo deste selo na suite host. `bin/suite_impacto_host.sh:18-36,47-52` |

O wrapper também aguarda o RC após GO por um `read` sem prazo próprio. O titular supervisiona o executor pelo pipe e pelo pidfd. (`bin/codex_pergunta.sh:1153`; `bin/codex_admissao.py:148-163`)

### 2.4. Esperas por estado, em laços

Os valores abaixo são as pausas entre sondagens e seus limites nominais, aos quais se soma o tempo das próprias sondagens.

| Espera | Frequência e limite | Fonte |
|---|---|---|
| Chegada ao Codex em `_prende` | 0,1 s × até 300. Até 79 entradas nos percursos contabilizados | `bin/tests/test_codex_n_vagas.sh:331-337` |
| Saída em `_solta` | 0,1 s × até 300, para chamadas presas, inclusive na limpeza | `bin/tests/test_codex_n_vagas.sh:339-346` |
| Liberação das vagas | 0,1 s × até 100, sondando todas as vagas e a legada. Uma verificação por limpeza, além das explícitas | `bin/tests/test_codex_n_vagas.sh:370-382` |
| Soltura de shims e detentores artificiais | 0,1 s × até 1800 por retenção | `bin/tests/test_codex_n_vagas.sh:203,229,252,261,411,560,569` |
| Aquisição de trava pelo cenário | 0,05 s × até 100 em `n_mais_1`, `meta_ocupada`, `pausa_espera`. Os dois subcasos de `fecho_meta` usam 0,1 s × 50 cada | `bin/tests/test_codex_n_vagas.sh:412,561,570,777,790` |
| Chegada à espera da admissão | 0,05 s × até 200 em `pausa_espera` | `bin/tests/test_codex_n_vagas.sh:573-574` |
| Liberação de vaga específica | 0,1 s × até 50 em `n_alem`, `reuso` e `portao_vaga1` | `bin/tests/test_codex_n_vagas.sh:435,442,530` |
| Chegada a `abriu` | 0,1 s × até 150, nos cenários que invocam `_ate_abriu` | `bin/tests/test_codex_n_vagas.sh:849-852` |
| Espera por rc | 0,1 s × 80, 100 ou 150, segundo a chamada de `_ate_rc` | `bin/tests/test_codex_n_vagas.sh:854,884,900,910,916` |
| Encerramento em `_fim_bg` | Até 10 s por rc, mais 10 s após TERM se necessário, mais 10 s pelo lançador | `bin/tests/test_codex_n_vagas.sh:861-865` |
| Transição do gate | 0,05 s × até 100 em `m5_slot`, repetido por quatro mutantes | `bin/tests/test_codex_n_vagas.sh:875-880,1282-1285,1294` |
| Dois processos na fila da meta | 0,1 s × até 100 em `pz_soltar_duplo`, repetido por um mutante | `bin/tests/test_codex_n_vagas.sh:1002-1004,1297` |
| Morte ou liberação das leases | Laços de 0,1 s, até 50 ou 100 iterações por ocorrência, nos cenários de morte de dono/titular e mesma wt | `bin/tests/test_codex_n_vagas.sh:664-667,675-680,823-834,1056-1067,1079,1212` |
| Chegada às fases interceptadas | 0,1 s × até 150 em `_a_sem_titular`, `go_morto`, `sigterm`, `recusa_morte` | `bin/tests/test_codex_n_vagas.sh:1075,1129,1167,1208` |
| Coproc colhido | 0,1 s × até 200, em `coproc_morto` e seu mutante | `bin/tests/test_codex_n_vagas.sh:1191,1367` |
| Colheita final dos processos | 0,01 s entre rodadas de encerramento da guarda | `bin/tests/test_codex_n_vagas.sh:82-91` |

A quantidade de iterações efetivamente consumidas por cada uma dessas esperas é **[nao verificado]**.

## 3. Classificação das esperas fixas

| Espera fixa | Ocorrências previstas | Parte da prova ou espera por estado? |
|---|---|---|
| **9 s**, curl falso | Uma no caso `health` e uma em cada repetição que alcança a consulta com `SONO_X=9`. Dos três mutantes, o de `portao` suprime essa consulta e o de prazo amplia o timeout para 20 s. | **Parte da prova temporal.** A consulta precisa durar mais que os 5 s permitidos. O marcador `acordou` distingue conclusão da consulta de interrupção pelo prazo. `bin/tests/test_codex_n_vagas.sh:291,477-486,1315,1322-1323`; `bin/codex_pergunta.sh:781` |
| **20 s**, leitor de FIFO atrasado, com `timeout 45` | Uma em `trilha` e uma em cada um de seus quatro mutantes. | **Parte da prova temporal.** Demonstra que a abertura do FIFO recusa antes de 15 s, enquanto o leitor ainda não chegou. `bin/tests/test_codex_n_vagas.sh:598-610,1333-1336` |
| **20 s**, escritor de FIFO atrasado, com `timeout 25` | Uma em `registro_naoreg` e uma em cada um de seus dois mutantes. | **Parte da prova temporal.** A abertura do registro precisa recusar antes de 15 s, sem aguardar o escritor. `bin/tests/test_codex_n_vagas.sh:755-769,1346-1347` |
| **8 s**, detentor da meta | Uma em `fecho_meta` e uma em seu mutante. | **Parte da prova de vencimento da meta de 2 s.** O requisito é manter a trava até a recusa. O processo detentor pode ser coordenado pelo estado da chamada. `bin/tests/test_codex_n_vagas.sh:773-785,1339` |
| **2 s**, detentor da meta | Uma em `fecho_meta` e uma em seu mutante. | **Parte do controle de espera bem-sucedida.** A soltura precisa ocorrer dentro dos 8 s de prazo. O instante da soltura pode ser coordenado pela chegada do fecho à trava. `bin/tests/test_codex_n_vagas.sh:786-797` |
| **1,5 s** | Uma em `m5_gate_preso`, mais duas repetições mutantes. | **Espera por estado observável.** Interessa que o wrapper esteja aguardando o gate quando ocorre o pulso da pausa. `bin/tests/test_codex_n_vagas.sh:889-904,1284,1295` |
| **1 s** | Uma em `m5_resposta`, mais duas repetições mutantes. | **Espera por estado observável.** Interessa que a chamada esteja na espera da trava da resposta antes da pausa. `bin/tests/test_codex_n_vagas.sh:905-919,1286-1287` |
| **1 s + 1 s** | Duas em `m5_pz_meta` e duas no seu mutante. | **Espera por estado observável.** A prova é a publicação e retirada ordenadas pela meta. O próprio selo já possui uma sonda de descendente `flock` para cenário semelhante. `bin/tests/test_codex_n_vagas.sh:970-985,994-1004,1293` |
| **1 s** no tratador TERM do Codex falso | Armado uma vez em `sigterm` e uma vez em cada um dos três mutantes correspondentes. Consumo depende da entrega do sinal. | **Parte da montagem da prova de ordem.** Cria intervalo entre TERM e morte, permitindo verificar que o wrapper aguardou o executor. A duração exata de 1 s não é uma asserção. `bin/tests/test_codex_n_vagas.sh:217,1161-1177,1355-1356,1358` |
| **1,5 s** no titular artificial | Uma em `coproc_morto` e uma em seu mutante. | **Espera artificial, substituível por estado.** A prova é o coproc já colhido e seus descritores ausentes. O wrapper modificado pelo selo já aguarda `ADM_PID` desaparecer. `bin/tests/test_codex_n_vagas.sh:1184-1199,1367` |
| **30 s** no Python de abertura segura de arquivo | Uma por abertura que alcance essa linha. Uma chamada construtora bem-sucedida ordinária tem nove dessas aberturas. | **Retenção artificial do descritor.** O wrapper recebe PID/fd/inode, reabre o descritor e mata o auxiliar com KILL. Os 30 s servem como limite de retenção e não são uma espera integral planejada. `bin/codex_pergunta.sh:206-225,854,870,1000,1018,1048,1072-1073,1194,1255` |

As pausas fixas de 1,5 s e 1 s nos cenários M5 e nas duas fases de `m5_pz_meta` somam **11,5 segundos de trabalho serial distribuído entre unidades**, contando os originais e mutantes que percorrem essas linhas. (`bin/tests/test_codex_n_vagas.sh:894,908,974,980,1284-1287,1293,1295`)

Todos os laços de sondagem da seção 2.4 aguardam um estado explícito. A preservação da prova exige conservar a condição observada e seu tratamento de falha. (`bin/tests/test_codex_n_vagas.sh:336-341,370-376,849-865,875-880,1002-1004,1191`)

**O que somente a medição responde:** a contribuição de cada unidade para o caminho crítico dos seis lotes, quais mutantes consomem seus prazos integrais, quanto tempo os detentores artificiais permanecem vivos após a tentativa de encerramento, e quanto dos 257 s informados decorre de criação de processos, Git, E/S, sondagens ou disputa de CPU. As duas voltas que atingiram 300 s e a duração isolada informada permanecem **[nao verificado]**.

## 20/12 06:03 · sessao 714413cf9267 · HJ-066 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37

## HJ-066 — volta c1

### Decisões implementadas

- **D1.** Removidos os cards completos de Férias e Benefícios das duas dashboards, inclusive a segunda linha do Financeiro na v2. (`app/templates/core/dashboard_colaborador_v2.html:96`, `app/templates/core/dashboard_colaborador.html:134`)
- **D2.** Financeiro e Holerites preservados. Na v2, aplicado o espaçador de Ausência e retirada a margem inferior da última linha. (`app/templates/core/dashboard_colaborador_v2.html:92`, `:98`, `:99`, `:104`)
- **D3.** Comparação integral com o HEAD confirmou a preservação byte a byte dos demais trechos, incluindo os modais de cadastro. (`app/templates/core/dashboard_colaborador_v2.html:111`, `app/templates/core/dashboard_colaborador.html:158`)
- **D4.** Preservadas as rotas, views e telas de Férias e Benefícios. (`app/ferias/urls.py:13`, `app/ferias/views.py:108`, `app/colaboradores/urls.py:73`, `app/colaboradores/views.py:2067`)

### Quem mais leva às telas

- A navbar de gestão mantém Férias, Solicitações VA/VT e Benefícios VA/VT. (`app/templates/base.html:254`, `:255`, `:256`)
- Os botões Cancelar de criação de período e agendamento continuam levando ao saldo de férias. (`app/templates/ferias/criar_periodo.html:28`, `app/templates/ferias/agendar.html:31`)
- O serviço de ausências fornece o endereço do saldo de férias para correção. (`app/ponto/services/ausencia.py:120`, `:129`, `:154`)
- Os retornos das operações de férias continuam apontando para o saldo. (`app/ferias/views.py:148`, `:242`, `:305`, `:331`, `:365`, `:368`, `:387`, `:435`, `:498`, `:722`, `:910`, `:911`, `:933`, `:934`, `:951`, `:960`, `:979`, `:1030`, `:1045`)
- A notificação ao DP por férias recusadas mantém o link para o saldo. (`app/ferias/views.py:1012`)
- Meu Atendimento mantém a confirmação e recusa de férias. (`app/templates/chamados/meu_atendimento.html:5`, `app/templates/ferias/_meu_atendimento_ferias.html:8`, `:12`)

A rota `beneficios_colaborador` permanece disponível ao próprio colaborador e aos usuários autorizados. A busca estática encontrou como referências diretas remanescentes sua declaração e sua view. (`app/colaboradores/urls.py:73`, `app/colaboradores/views.py:2067`)

### Testes e RED-CERTO [nao verificado]

| Teste | Mordida esperada | Referência | [nao verificado]
|---|---|---|
| T1 | Na base, o GET real da v2 contém os dois links proibidos | `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37` |
| T2 | A remoção de Holerites ou Ausência provoca falha | `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:43` |
| T3 | Na base, a renderização da v1 contém os dois links proibidos | `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:48` |

Os testes usam `reverse()` e inspecionam os links das âncoras, com relógio congelado conforme o padrão existente. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:13`, `:26`, `:32`, `:41`, `:45`, `:55`)

Comando exato para o Code executar os três testes: [nao verificado]

```bash
bash /home/ronald/wt-codex-hj-066-055816/bin/suite.sh \ [nao verificado]
  --dir /home/ronald/wt-codex-hj-066-055816 \
  --only "core.tests.test_dashboard_colab_sem_ferias_beneficios"
```

**Prova executada.** `python3 -m py_compile` retornou rc 0, com `PYTHONDONTWRITEBYTECODE=1` e cache temporário removido após a compilação. `git diff --check` também passou. Os três arquivos solicitados são as únicas alterações da cópia. [nao verificado]

**RED, GREEN e morte dos mutantes em execução permanecem [nao verificado].** A certificação cabe ao Code e ao opus verificador.

## Mutantes

Os quatro patches abaixo passaram em `git apply --check --recount --unidiff-zero` a partir da raiz da cópia.

**M1 — Restaura Férias na v2.** Deve derrubar T1. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:41`)

```diff
diff --git a/app/templates/core/dashboard_colaborador_v2.html b/app/templates/core/dashboard_colaborador_v2.html
--- a/app/templates/core/dashboard_colaborador_v2.html
+++ b/app/templates/core/dashboard_colaborador_v2.html
@@ -105,0 +106,7 @@
+      <div class="flex gap-2">
+        <a href="{% url 'ferias:saldo_ferias' colaborador.id %}" style="flex:1;min-width:0;display:flex;flex-direction:column;align-items:center;text-align:center;padding:11px 6px;border-radius:14px;background:#f8fbff;border:1px solid #eef3fa;text-decoration:none;">
+          <div style="width:54px;height:54px;border-radius:15px;background:#fbd0e0;display:flex;align-items:center;justify-content:center;flex-shrink:0;"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#A32D2D" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg></div>
+          <p style="font-size:14px;font-weight:700;color:#1a1a2e;margin:8px 0 0;">Férias</p>
+        </a>
+        <div style="flex:1;min-width:0;"></div>
+      </div>
```

**M2 — Restaura Benefícios na v2.** Deve derrubar T1. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:41`)

```diff
diff --git a/app/templates/core/dashboard_colaborador_v2.html b/app/templates/core/dashboard_colaborador_v2.html
--- a/app/templates/core/dashboard_colaborador_v2.html
+++ b/app/templates/core/dashboard_colaborador_v2.html
@@ -104 +104,4 @@
-        <div style="flex:1;min-width:0;"></div>
+        <a href="{% url 'colaboradores:beneficios_colaborador' colaborador.id %}" style="flex:1;min-width:0;display:flex;flex-direction:column;align-items:center;text-align:center;padding:11px 6px;border-radius:14px;background:#f8fbff;border:1px solid #eef3fa;text-decoration:none;">
+          <div style="width:54px;height:54px;border-radius:15px;background:#d0ecd3;display:flex;align-items:center;justify-content:center;flex-shrink:0;"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#1f7a4d" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="5" width="20" height="14" rx="2"/><line x1="2" y1="10" x2="22" y2="10"/></svg></div>
+          <p style="font-size:14px;font-weight:700;color:#1a1a2e;margin:8px 0 0;">Benefícios</p>
+        </a>
```

**M3 — Restaura Férias na v1.** Deve derrubar T3. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:55`)

```diff
diff --git a/app/templates/core/dashboard_colaborador.html b/app/templates/core/dashboard_colaborador.html
--- a/app/templates/core/dashboard_colaborador.html
+++ b/app/templates/core/dashboard_colaborador.html
@@ -152,0 +153,12 @@
+
+    <a href="{% url 'ferias:saldo_ferias' colaborador.id %}"
+       style="display:flex;align-items:center;gap:10px;padding:7px 10px;border-radius:10px;background:#f8fbff;border:1px solid #dce8f5;text-decoration:none;margin-bottom:5px;">
+      <div style="width:36px;height:36px;border-radius:10px;background:#fcebeb;display:flex;align-items:center;justify-content:center;flex-shrink:0;">
+        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#A32D2D" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
+      </div>
+      <div class="flex-1">
+        <p style="font-size:13px;font-weight:700;color:#1a1a2e;margin:0;">Férias</p>
+        <p style="font-size:11px;color:#8896ab;margin:1px 0 0;">Saldo e solicitações</p>
+      </div>
+      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#1a1a2e" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="opacity:.3;flex-shrink:0;"><path d="M9 5l7 7-7 7"/></svg>
+    </a>
```

**M4 — Remove Holerites da v2.** Deve derrubar T2. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:45`)

```diff
diff --git a/app/templates/core/dashboard_colaborador_v2.html b/app/templates/core/dashboard_colaborador_v2.html
--- a/app/templates/core/dashboard_colaborador_v2.html
+++ b/app/templates/core/dashboard_colaborador_v2.html
@@ -100,4 +99,0 @@
-        <a href="{% url 'holerite:meus' %}" style="flex:1;min-width:0;display:flex;flex-direction:column;align-items:center;text-align:center;padding:11px 6px;border-radius:14px;background:#f8fbff;border:1px solid #eef3fa;text-decoration:none;">
-          <div style="width:54px;height:54px;border-radius:15px;background:#dcecc3;display:flex;align-items:center;justify-content:center;flex-shrink:0;"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#3B6D11" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg></div>
-          <p style="font-size:14px;font-weight:700;color:#1a1a2e;margin:8px 0 0;">Holerites</p>
-        </a>
```

**LEI-AKITA:** origem=app/templates/core/dashboard_colaborador_v2.html:96 e app/templates/core/dashboard_colaborador.html:134, testemunha=HTML da rota core:dashboard (app/core/views.py:269), RED=app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37 e :48, quem-mais-le=app/core/views.py:269, app/ponto/tests/test_envio_justificativa_unico.py:668 e :717, app/tools/check_frontend_urls.py:28, juizes novos=0, padrao=Single Source of Truth (app/docs/GLOSSARIO.md:11).

## 20/12 06:00 · sessao c32f27446468 · A4-PUSH-FILA-DO-VERIF-PB2 · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e fechar os RED da PWA antes do construtor | onde: app/ponto/views.py:2695-2701, CLAUDE.md:233-238

**OBRA A4-PUSH-FILA-DO-VERIF-PB2 — Dossiê de leitura** [nao verificado]

Hash informado: `464118b3a9b25803794a14d77755f54f929984c6`. A cópia está sem metadados Git, portanto a identidade do HEAD por conferência independente está [nao verificado].

## 1. Mapa das portas e disparos

A autoridade de nascimento da ausência é `criar_ausencia`. A abertura do atendimento persistente ao DP é `abrir_chamado_ausencia_colab`. Esta última tem dois chamadores diretos de produção, a PWA e a API. (`app/ponto/views.py:2685-2696`, `app/api/views.py:1791-1827`, `app/ponto/services/ausencia.py:942-990`)

### Disparos da família de ausência

| Emissor | Condição | Título | Corpo | Link |
|---|---|---|---|---|
| Serviço `abrir_chamado_ausencia_colab` | Chamado efetivamente criado | `TIPO - [SEM DOCUMENTO -] NOME - PERÍODO`, com prefixo `CONFERIR TIPO` quando pertinente | `ESPERA` do estado real, com inicial maiúscula e ponto. Para estado legado, `get_status_display()` | `/ponto/ausencias/?registro=<id>` |
| View PWA `submeter_ausencia` | Chegou normalmente ao retorno do serviço de abertura | `Nova ausência — NOME` | Rótulo vigente do tipo e intervalo de datas | `/ponto/ausencias/` |

Fontes dos dois disparos e da condição adicional do título: `app/ponto/services/ausencia.py:904-918,953-989`, `app/ponto/views.py:2695-2701`.

**Deduplicação.** O serviço usa a chave colaborador + módulo `ausencia_colab` + `contexto_json.ausencia_id`. O gate serializa a consulta e o nascimento sob trava do colaborador. Chamado existente retorna `criado=False`, inclusive quando renasce. A view PWA dispara independentemente desse resultado. (`app/ponto/services/ausencia.py:965-989`, `app/chamados/models.py:998-1024`, `app/ponto/views.py:2695-2701`)

**Destinatários.** Ambos chamam o mesmo `push_dp`. Recebem os usuários dos grupos `dp_rh`, `admin_ti` e dos setores ativos com competência `dp`, sem filtro de empresa. A seleção deduplica usuários, e o envio percorre as subscriptions ativas do colaborador vinculado a cada usuário. Não há deduplicação entre duas chamadas de `push_dp`. (`app/chamados/push_utils.py:12-86`)

O número abaixo é de invocações de `push_dp`. O número de notificações entregues ou vistas em produção está [nao verificado]. [nao verificado]

### PWA — `/ponto/ausencias/submeter/`

`app/ponto/urls.py:66`, `app/ponto/views.py:2615-2623`.

| Caso | Pushes atuais | Resultado | [nao verificado]
|---|---:|---|
| Nova ausência, chamado criado | **2** | Serviço e view |
| Reenvio com ausência não rejeitada sobreposta | 0 | Veto anterior à abertura |
| Reenvio de rejeitada, sem chamado anterior, chamado criado | **2** | Mesma ausência reaberta, novo chamado |
| Reenvio de rejeitada, chamado anterior vivo | **1** | View |
| Reenvio de rejeitada, chamado encerrado apto a renascer | **1** | Gate renasce o chamado; view avisa |
| Chamado encerrado cuja reabertura é recusada | **1** | View |
| Abertura retorna `None, False` | **1** | View, sem chamado criado |
| Abertura levanta exceção antes do push | 0 | Resposta de erro | [nao verificado]

Fontes: `app/ponto/views.py:2673-2708`, `app/ponto/turnos.py:2941-2989`, `app/ponto/services/ausencia.py:515-575,1527-1558`, `app/chamados/models.py:998-1024,1105-1126`.

### API do aplicativo — `/api/ausencias/`

`app/api/urls.py:82`, `app/api/views.py:1655-1666`.

| Caso | Pushes atuais | Resultado | [nao verificado]
|---|---:|---|
| Nova ausência, chamado criado | **1** | Serviço |
| Reenvio do mesmo fato vivo | 0 | `ja_recebido`, mesmo ID |
| Reenvio do mesmo fato com anexo faltante | 0 | Anexa na linha existente |
| Reenvio de rejeitada | **0** | Ausência reaberta, retorno antecipado `ja_recebido` |
| Reenvio de rejeitada cujo chamado estava encerrado | **0** | O gate do chamado sequer é consultado |
| Nova ausência, abertura retorna `None, False` | 0 | API responde `ok` |
| Abertura levanta exceção antes do push | 0 | Exceção propaga | [nao verificado]

Fontes: `app/api/views.py:1791-1828`, `app/ponto/services/ausencia.py:515-526,986-990,1192-1216,1527-1558`.

O veto real de sobreposição da API tem aviso ao próprio colaborador, além do HTTP 409. É FCM de recusa, com deduplicação por colaborador/data/motivo/dia. Não integra a contagem de `push_dp`. (`app/api/views.py:1800-1818,1891`, `app/docs/PROMPTS.md:1355`)

### Falha de abertura do chamado

Há distinção entre recusa normal do gate e exceção:

- A recusa de nascimento por desligamento devolve `None, False`. A PWA prossegue para seu push; a API prossegue sem push. Os vetos próprios dos módulos de turno e furo têm outro universo, do qual `ausencia_colab` está fora. (`app/chamados/models.py:1003-1004,1062-1069,1204-1246`, `app/chamados/services/trilha_reabertura.py:8-26`, `app/ponto/services/furos_vetados.py:78-85`)
- A criação da ausência tem seu próprio bloco transacional. Uma exceção posterior na abertura pode deixar a ausência gravada sem atendimento. O reenvio vivo da API retorna `ja_recebido` e o da PWA encontra a sobreposição. (`app/ponto/services/ausencia.py:474-492`, `app/api/views.py:1819-1828`, `app/ponto/views.py:2673-2677,2707-2708`)
- Se a exceção ocorrer dentro do próprio `push_dp` do serviço, houve uma tentativa e o disparo subsequente da PWA fica inacessível. Entrega efetiva [nao verificado]. (`app/ponto/services/ausencia.py:986-990`, `app/ponto/views.py:2696-2708`)

### Demais portas censadas

| Porta | Ato | `push_dp` imediato | Fonte | [nao verificado]
|---|---|---:|---|
| Copiloto, confirmação por usuário com `editar_ausencias` | Lançamento aprovado pela porta comum | 0 | `app/core/views_ia.py:983-1013`, `app/ponto/services/checar_ausencia.py:43-48` |
| Tela administrativa de lançamento | Criação pela porta comum | 0 | `app/ponto/views.py:2479-2485,2547-2557,2580-2608` |
| Resposta de disputa, PWA e API | Materialização de falta ou atestado com chamado de origem | 0 | `app/chamados/views.py:1269-1323`, `app/api/views.py:2540-2596`, `app/chamados/services/disputa_emissao.py:1765-1770`, `app/chamados/services/materializacao.py:1098-1134` |
| Entrega posterior de documento pelo app | Anexa, muda estado e atualiza chamado vivo | 0 | `app/api/views.py:3074-3101`, `app/ponto/services/ausencia.py:1192-1216` |
| Anexo pelo DP | Anexa pela mesma autoridade | 0 | `app/ponto/views.py:2146-2168` |
| Regularização de retorno, web/app/CORE | Pode garantir faltas intermediárias | 0 | `app/ponto/services/regularizacao.py:106-140`, `app/ponto/views.py:3365-3404`, `app/api/views.py:2827-2839`, `app/api/views_core.py:1162-1174` |
| `marcar_abandono_provisorio` | Garante falta | 0 | `app/ponto/management/commands/marcar_abandono_provisorio.py:104-114` |
| `fechar_chamados_ausencia` e `reabrir_chamados_ausencia_aberta` | Reconciliação do passivo | 0 | `app/ponto/management/commands/fechar_chamados_ausencia.py:24-44`, `app/ponto/management/commands/reabrir_chamados_ausencia_aberta.py:28-55` |
| `escalonar_documentos_ausencia` | Cobrança ao colaborador e Pauta ao DP após vencimento | 0 | `app/ponto/services/ausencia.py:1354-1481`, `app/ponto/management/commands/escalonar_documentos_ausencia.py:24-30` |

O consumidor do evento de ausência reconcilia cobranças e fecha chamados de ausências decididas. Ele não abre o atendimento inicial ao DP. (`app/ponto/signals.py:289-323`)

Existem ainda portas adjacentes com push próprio. [nao verificado]

- **Declaração de que não trabalhou.** A view registra a declaração no chamado e envia um push, inclusive quando o serviço responde `ja_declarado`. Título `<nome> informou que nao trabalhou`, corpo da resposta do serviço limitado a 80 caracteres, link `/chamados/fio/<id>/`. Não há dedup do push. O ato grava contexto e nota do chamado. (`app/chamados/views.py:1100-1118`, `app/chamados/services/declaracao_texto.py:190-214`)
- **Abertura manual de solicitação web.** Pode usar o módulo `ausencia_colab` sem criar uma `Ausencia`. Um push ao DP se a área não for supervisão e o chamado nascer. Título `Novo chamado — <nome>`, corpo do assunto limitado a 80 caracteres, link `/chamados/`. A criação não tem dedup por ausência. (`app/chamados/views.py:147-215`, `app/chamados/services/abertura.py:19-88`, `app/chamados/rotulos.py:26-33`, `app/chamados/models.py:1157-1201`)
- **Solicitação genérica do app.** Cria chamado `app_colaborador`. Um push da view se destinado ao DP, com título `Nova solicitação — <nome>`, assunto integral e link `/chamados/local/<id>/painel/`. Recusa do nascimento resulta em zero push. (`app/api/views.py:2090-2120`)
- **SLA posterior.** `alertar_chamados_sla` pode enviar um push por chamado de ausência elegível, com título `⚠️ SLA estourado — <nome>`, corpo identificando chamado e horas sem resposta, link `/chamados/`. Deduplica pela nota de SLA já emitida, aplica corte do passivo e limita a 20 por execução. É um alerta posterior condicionado ao estado do chamado. (`app/chamados/management/commands/alertar_chamados_sla.py:22-53`, `app/chamados/services/sla.py:13-53`, `app/config/crons.py:433`)

## 2. Quando o push da view é o único [nao verificado]

**A retirada incondicional de `app/ponto/views.py:2697-2701` perderia avisos hoje existentes.**

Na PWA, isso ocorre quando o serviço encontra chamado anterior, quando o chamado renasce retornando `criado=False` e quando a abertura retorna `None, False`. O push da view é o único nos três casos. (`app/chamados/models.py:1003-1024`, `app/ponto/services/ausencia.py:986-990`, `app/ponto/views.py:2695-2701`)

A declaração de não trabalho e a solicitação genérica da API também têm o disparo único nas respectivas views. São outros atos, com contratos próprios. (`app/chamados/views.py:1112-1113`, `app/api/views.py:2116-2120`)

Consequentemente, o item 4 da triagem está confirmado para nascimento do chamado. A retirada simples sugerida no anexo x_2 não cobre os demais ramos. (`app/ponto/views.py:2695-2701`, `app/ponto/services/ausencia.py:986-990`)

## 3. Censo fechado dos textos de espera

### Autoridade e leitores

`ESPERA` contém os dois textos curtos que distinguem a próxima ação:

- `aguardando_documento` → `aguardando documento`.
- `aguardando_decisao` → `aguardando decisao do DP`.

A finalidade declarada é o encurtamento da apresentação do estado. (`app/ponto/services/dia_decidido.py:144-149`)

Há **três sítios de leitura direta** encontrados no código de produção:

| Leitor | Uso |
|---|---|
| `app/ponto/services/dia_decidido.py:475-479` | Palavra de um dia com ausência pendente |
| `app/ponto/services/dia_decidido.py:668-674` | Rótulo do lançamento na linha do tempo |
| `app/ponto/services/ausencia.py:953,986-989` | Corpo do push do chamado |

Os principais consumidores transitivos são:

- Espelho e API do espelho, por `aplicar_palavra_do_dia`. (`app/ponto/services/espelho.py:301-334,1388`, `app/api/views.py:1354-1374,1499,1567`)
- PDF do espelho e apresentação da posição rescisória. (`app/relatorios/pdf_espelho.py:641`, `app/folha/services/rescisao.py:98-104`, `app/templates/folha/_rescisao_posicao.html:55`)
- Histórico no drawer da ausência. (`app/ponto/views.py:2016-2037`, `app/templates/ponto/partials/painel_ausencia.html:198,228`)
- Lote de atestados. (`app/ponto/services/atestados_lote.py:53-64,128`, `app/templates/relatorios/atestados_lote.html:79,94`)

Existe também a apresentação longa de `Ausencia.STATUS_CHOICES`, cujos rótulos atuais distinguem corretamente os dois donos da espera. Ela é lida por `get_status_display` e tem contrato explícito nos selos das duas cascas. (`app/ponto/models.py:706-709`, `app/api/views.py:1846`, `app/templates/ponto/espelho.html:206`, `app/templates/ponto/partials/painel_ausencia.html:24,112`, `app/templates/ponto/partials/painel_justificativa.html:43`, `app/templates/ponto/partials/painel_fechamento.html:56`, `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:88-121`)

### Escritores manuais

| Sítio | Texto | Mesma pergunta de `ESPERA`? |
|---|---|---|
| `app/ponto/views.py:2704-2706` | `Falta o documento: envie ate...` ou `aguardando aprovacao do DP` | **Sim**, acrescida de recibo e prazo |
| `app/ponto/views.py:2741-2744` | `o colaborador (falta o anexo)` ou `o DP (o anexo ja esta la)` | **Sim**, acrescida de afirmação sobre anexo |
| `app/chamados/services/materializacao.py:1087-1095` | `Aguarda aprovacao do DP.` | **Sim** |
| `app/templates/ponto/partials/painel_ausencia.html:319-341` | `Aguardando o documento` | **Sim** |
| `app/templates/ponto/ausencias.html:179-182` | `Pendente` | Não. Agrupa estados abertos |
| `app/templates/ponto/partials/painel_ausencia.html:257` | Contagem de aguardando | Não. Resume um conjunto |
| `app/ponto/views.py:2697-2701` | `Nova ausência` e tipo/período | Não. Anuncia o recebimento |
| `app/ponto/services/ausencia.py:1430-1440` | Cobrança de documento com prazo | Não. Instrui uma ação |
| `app/ponto/services/ausencia.py:1465-1479` | Decisão do DP após o vencimento | Não. É uma Pauta que pede providência |
| `app/ponto/services/vigia_ausencia.py:222-232` | Idade e quantidade da fila | Não. Mede o estoque |
| `app/ponto/models.py:589` | Orientação sobre pedido sem comprovante | Não. Descreve a regra de entrada |

### Divergências confirmadas

**Reversão de rejeição.** O estado inicial pode ser `aguardando_decisao` mesmo sem documento, quando o tipo dispensa comprovante. Logo, a frase `o anexo ja esta la` pode afirmar um fato inexistente. (`app/ponto/services/ausencia.py:1099-1105,1543`, `app/ponto/views.py:2741-2744`)

**Materialização.** A frase é gravada na descrição da **Ausencia** vinculada à disputa. A declaração de atestado pode nascer esperando documento, apesar da descrição afirmar espera pela aprovação. A descrição permanece disponível para reapresentação pela API e pelo drawer. (`app/chamados/services/materializacao.py:1064-1095`, `app/chamados/models.py:4676-4679`, `app/api/views.py:1847`, `app/templates/ponto/partials/painel_ausencia.html:56-57,203`)

**Confirmação PWA.** O ramo que informa a dívida documental exige também prazo preenchido. Um registro em `aguardando_documento` sem prazo cai na frase de espera do DP. A existência de ficha produtiva que percorra essa borda está [nao verificado]. (`app/ponto/views.py:2704-2706`)

**Histórico.** O link navega na aba corrente, o formulário integra o painel e a página de histórico volta à lista. A estrutura apontada pelo anexo existe. Perda efetivamente observada em navegador [nao verificado]. (`app/templates/ponto/partials/painel_ausencia.html:148-174,258`, `app/templates/ponto/historico_atestados.html:52`)

leitores: app/ponto/services/dia_decidido.py:479,674; app/ponto/services/ausencia.py:987; app/ponto/services/espelho.py:329-334,1388; app/api/views.py:1373,1499,1567,1846-1847; app/relatorios/pdf_espelho.py:641; app/ponto/views.py:2016-2037; app/ponto/services/atestados_lote.py:53-64; app/templates/ponto/partials/painel_ausencia.html:24,112,198,203,228; app/templates/ponto/espelho.html:206; app/templates/ponto/partials/painel_justificativa.html:43; app/templates/ponto/partials/painel_fechamento.html:56; app/templates/relatorios/atestados_lote.html:79-94.

escritores: app/ponto/services/dia_decidido.py:146-149 (ESPERA); app/ponto/models.py:706-709 (rótulos longos); app/ponto/views.py:2704-2706,2741-2744 (manuais); app/chamados/services/materializacao.py:1094-1095 (manual persistido); app/templates/ponto/partials/painel_ausencia.html:341 (manual); app/templates/ponto/ausencias.html:179-182 (agregado); app/ponto/services/ausencia.py:1430-1440,1465-1479 (cobrança e Pauta).

## 4. Leis herdadas

| Lei | Aplicação nesta obra |
|---|---|
| L-001 | Cura no emissor e na autoridade de origem. `app/docs/LEIS.md:59` |
| L-002 | A mesma pergunta deve consultar a mesma autoridade. `app/docs/LEIS.md:60` |
| L-003 | Medição pela função real. `app/docs/LEIS.md:61` |
| L-007 | Escritor único de estado com trilha. `app/docs/LEIS.md:65` |
| L-070 | Selo com caso que morde a derivação paralela. `app/docs/LEIS.md:99` |
| L-099 | Defeito estrutural separado de problemas de dado. `app/docs/LEIS.md:124` |
| L-110 | Referência do teste conforme a regra. `app/docs/LEIS.md:138` |
| L-117 | Lei existente antes de corte novo. `app/docs/LEIS.md:140` |
| L-123 | Identificar o padrão realizado pela cura. `app/docs/LEIS.md:146` |

**CORTES e registros do aval:**

- `RESPOSTAS-COERENCIA-1.1` determina a recepção da ausência sem comprovante no estado correspondente à dívida documental. (`app/docs/CORTES.md:589`)
- `AUSENCIAS-DRAWER-E-LOTE` define o molde, a linha do tempo e a apresentação pela palavra da autoridade. (`app/docs/CORTES.md:420`)
- `A4-ESPELHO-ESCOPO-2511` limita a cura da frase à distinção dos dois estados, preservando a regra do dia. `A4-FILA-TEXTO-2511` registra uma fonte para o rótulo ESPERA. (`app/docs/PROMPTS.md:2954,2993`)
- A reversão conserva identidade, motivo e trilha. (`app/docs/PROMPTS.md:50`, `app/ponto/services/ausencia.py:1527-1558`)
- O contrato do reenvio vivo exige `ja_recebido`, mesmo ID e possibilidade de completar o anexo. (`app/docs/PROMPTS.md:1355`)
- O dedup vigente distingue chamado vivo e encerrado com premissa restabelecida. (`app/docs/CORTES.md:504`, `app/chamados/models.py:1007-1024`)

**CLAUDE.md.** Origem, testemunha leitora, RED antes da cura, escritor único e medição na fonte regem a intervenção. A entrada exige defeito demonstrado, alcance medido e exame da saída simples. (`CLAUDE.md:11-32,175-178,192-200,233-238`)

Quanto à exportada, a L-113 alterou a L-092, mantendo guardas específicas. Os ajustes de aviso e apresentação devem preservar os contratos de estado, cálculo e tranca pertinentes. (`app/docs/LEIS.md:127,160-161`, `app/docs/PROMPTS.md:3714`)

## 5. Contrato de entrada

| Campo | Contrato |
|---|---|
| Fonte | `Ausencia`, transições auditadas em `LogAuditoria`, atendimento identificado por `contexto_json.ausencia_id` e `dias_da_ausencia`. `app/core/models.py:285-310`, `app/ponto/services/ausencia.py:965-985,1176-1185`, `app/ponto/turnos.py:2922-2938` |
| Unidade funcional | Um ato de submissão, uma ausência e as invocações de `push_dp` que dele decorrem. `app/ponto/views.py:2685-2701`, `app/api/views.py:1791-1828` |
| Unidade de alcance | Colaboradores distintos e pares colaborador/dia distintos, expandindo pelo juiz `dias_da_ausencia`. `app/ponto/turnos.py:2922-2938`, `CLAUDE.md:235-236` |
| Universo | Submissões aceitas pela PWA e API, reaberturas de rejeitadas, reversões e materializações alcançadas pelos textos. `app/ponto/views.py:2615-2706,2730-2744`, `app/api/views.py:1791-1828`, `app/chamados/services/materializacao.py:1064-1095` |
| Exclusões da duplicidade inicial | GET, validações recusadas, lançamento administrativo, cobrança posterior de SLA e escrituras automáticas sem envio inicial. `app/api/views.py:1800-1833`, `app/ponto/views.py:2673-2694`, `app/ponto/services/checar_ausencia.py:43-48`, `app/chamados/management/commands/alertar_chamados_sla.py:22-53` |

### Escala disponível

| Achado | Alcance fornecido |
|---|---|
| Reabertura de rejeitada pela API | Zero reaberturas e zero colaboradores segundo x_2, item 1.1. Conferência produtiva independente [nao verificado] |
| Push duplo PWA | Colaboradores, dias e entregas efetivas [nao verificado] | [nao verificado]
| Reversão com frase errada | Colaboradores e dias [nao verificado] |
| Materialização com espera errada | Colaboradores e dias [nao verificado] |
| Histórico com edição abandonada | Ocorrências e colaboradores [nao verificado] |
| Lacuna do selo | Cinco testes atuais, sem mutação de ESPERA. `app/ponto/tests/test_push_diz_a_espera.py:21-71` |

O BACKLOG registra uma medição anterior de 25 chamados esperando documento em 90 dias, abrangendo 12 pessoas. Aquela medição corresponde à frase do push da obra anterior. O alcance dos pushes duplicados da PWA continua [nao verificado]. (`app/docs/BACKLOG.md:3485`)

**Entrada de obra.** Pelo dado fornecido, o item isolado da API tem alcance zero. Os demais itens 

[truncado em 20000 de 29454 caracteres]

## 20/12 05:58 · sessao 6bbe2368e88a · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: rodar a medida na sombra | onde: app/docs/CORTES.md:744

```python
import datetime as dt
import json
import logging
import signal
import sys
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from decimal import Decimal
from unittest.mock import patch


def medir():
    inicio = time.monotonic()
    limite = inicio + 900
    um = dt.timedelta(days=1)
    ano = 2026
    meses = tuple(range(8, 13))
    caso_id = 502
    caso_dia = dt.date(2026, 10, 10)
    caso_ref = 35892
    saida = sys.stdout
    motivo = 'concluido'

    erros = Counter()
    erros_internos = Counter()
    excecoes_motor = Counter()
    falhas_etapa = Counter()

    universo = defaultdict(lambda: {
        'colabs': set(), 'dias': 0, 'batidas': 0,
    })
    mapeados = set()
    grades_lidas = set()
    dias_com_grade = Counter()
    linhas_a = []
    ids = []
    caso = {
        'colaborador_id': caso_id,
        'referencia_id': caso_ref,
    }
    linha_caso = None

    a_finalizada = False
    a_emitida = False
    b_finalizada = False

    plano_b = []
    alvos_b = defaultdict(list)
    tentadas_b = Counter()
    medidas_b = Counter()
    dias_medidos_b = Counter()
    sem_gravado_b = Counter()
    grade_indeterminada_b = Counter()
    rubricas_ausentes_b = Counter()
    rubricas_b = {}
    trabalhadas_b = {}

    FALHA = object()
    NV = '[nao verificado]'

    class Prazo(BaseException):
        pass

    class JuizIndeterminado(Exception):
        pass

    class HipoteseNaoConsumida(Exception):
        pass

    class FechamentoSemResposta(Exception):
        pass

    class Mudo:
        def write(self, texto):
            return len(texto)

        def flush(self):
            pass

    class Coletor(logging.Handler):
        def emit(self, registro):
            if registro.exc_info and registro.exc_info[0]:
                erros_internos[registro.exc_info[0].__name__] += 1
            elif registro.levelno >= logging.ERROR:
                erros_internos['ErroDeLogSemClasse'] += 1

    def emitir(registro, **campos):
        print(
            json.dumps(
                {'registro': registro, **campos},
                ensure_ascii=False,
                allow_nan=False,
            ),
            file=saida,
            flush=True,
        )

    def parar(*_):
        raise Prazo()

    def contar_erro(exc):
        erros[type(exc).__name__] += 1
        if exc.__cause__ is not None:
            erros[type(exc.__cause__).__name__] += 1

    def ler(etapa, funcao):
        anterior = engolidos()['total']
        logs_antes = sum(erros_internos.values())

        try:
            with transaction.atomic():
                resposta = funcao()
                if (
                    engolidos()['total'] != anterior
                    or sum(erros_internos.values()) != logs_antes
                    or connection.needs_rollback
                ):
                    raise JuizIndeterminado()
            return resposta

        except Exception as exc:
            contar_erro(exc)
            falhas_etapa[etapa] += 1
            return FALHA

        finally:
            delta = engolidos()['total'] - anterior
            registrados = sum(erros_internos.values()) - logs_antes
            if delta > registrados:
                erros_internos['EngolidoSemClasse'] += delta - registrados

    def numero(valor):
        if valor is None:
            return NV
        return int(valor) if isinstance(valor, bool) else valor

    def contagem(rows):
        return {
            'dias': len(rows),
            'colabs': len({r['cid'] for r in rows}),
        }

    estados = (
        'lavrado', 'humano', 'oferecido',
        'entregue', 'fechada', 'trancada', 'protegida',
        'entregue_atual', 'fechada_atual', 'trancada_atual',
        'entregue_historica', 'fechada_historica',
        'trancada_historica', 'vinculo_ausente',
        'empresa_divergente', 'inversao_intocavel',
    )

    def emitir_a():
        for m in meses:
            u = universo[m]
            emitir(
                'A_universo', ano=ano, mes=m,
                colabs=len(u['colabs']),
                dias=u['dias'], batidas=u['batidas'],
                dias_com_grade=dias_com_grade[m],
                dias_sem_grade=u['dias'] - dias_com_grade[m],
            )

            for classe in ('par_em_ordem', 'par_fora_ordem', 'impar'):
                rs = [
                    r for r in linhas_a
                    if r['mes'] == m and r['classe'] == classe
                ]

                placar = {}
                for estado in estados:
                    placar[estado] = contagem([
                        r for r in rs if r.get(estado) is True
                    ])
                    placar[estado + '_indeterminado'] = contagem([
                        r for r in rs if r.get(estado) is None
                    ])

                emitir(
                    'A_folga', ano=ano, mes=m, classe=classe,
                    **contagem(rs),
                    sem_veredito=contagem([
                        r for r in rs if r['lavrado'] is False
                    ]),
                    sem_veredito_humano=contagem([
                        r for r in rs if r['humano'] is False
                    ]),
                    estados=placar,
                )

        universo_total = set().union(
            *(universo[m]['colabs'] for m in meses)
        )
        fora_sem_lavra = [
            r for r in linhas_a
            if r['classe'] == 'par_fora_ordem' and not r['lavrado']
        ]
        fora_sem_humano = [
            r for r in linhas_a
            if r['classe'] == 'par_fora_ordem' and not r['humano']
        ]

        emitir(
            'A_total',
            varredura_finalizada=int(a_finalizada),
            colabs_envelope=len(ids),
            colabs_mapeados=len(mapeados),
            colabs_com_grade=len(grades_lidas),
            colabs_universo=len(universo_total),
            folgas_com_batida=contagem(linhas_a),
            par_fora_sem_veredito=contagem(fora_sem_lavra),
            par_fora_sem_humano=contagem(fora_sem_humano),
        )

        dados_caso = dict(caso)
        if linha_caso is not None:
            dados_caso.update({
                'mes': linha_caso['mes'],
                'batidas': linha_caso['n_batidas'],
                'folga': numero(linha_caso['folga']),
                'par_em_ordem': int(
                    linha_caso['classe'] == 'par_em_ordem'
                ),
                'par_fora_ordem': int(
                    linha_caso['classe'] == 'par_fora_ordem'
                ),
                'impar': int(linha_caso['classe'] == 'impar'),
                **{
                    chave: numero(linha_caso.get(chave))
                    for chave in estados
                },
            })
        else:
            dados_caso['estado_dia'] = NV

        emitir('A_caso', **dados_caso)

    def instante(dia):
        return timezone.make_aware(
            dt.datetime.combine(dia, dt.time.min)
        )

    def competencia(c, dia):
        fim = janela_atual(dia, c.empresa)[1]
        return fim.month, fim.year

    def mapear(cid):
        c = Colaborador.objects.select_related('empresa').get(pk=cid)
        ini = janela_fechamento(8, ano, c.empresa)[0]
        fim = janela_fechamento(12, ano, c.empresa)[1]

        carga = turnos.CargaDaJanela(
            [c], ini, fim, dias_anteriores=1,
        )
        mapa = carga.dia_das_batidas(c, ate=agora)
        historico = carga._batidas_lidas.get(agora, {}).get(cid, [])

        if set(mapa) - {b.pk for b in historico}:
            raise JuizIndeterminado()

        grupos = defaultdict(list)
        for b in historico:
            dia = mapa.get(b.pk)
            if dia is not None:
                mes, a = competencia(c, dia)
                if a == ano and mes in meses:
                    grupos[dia].append(b)

        return c, ini, fim, carga, grupos

    def classificar(c, ini, fim, carga, grupos):
        # Mesma montagem plural da grade, usada pelo calendario.
        marcas = sorted(
            {
                b.pk: b
                for t in carga.turnos(c, ate=agora)
                for b in t.batidas
            }.values(),
            key=lambda b: (b.timestamp, b.pk),
        )
        grade = grade_espelho_janela(
            c, marcas, ini, fim, agora=agora, carga=carga,
        )
        itens_grade = grade['dias']
        if len(itens_grade) != (fim - ini).days + 1:
            raise JuizIndeterminado()

        celulas = CelulaDia.objects.filter(
            colaborador=c, data__range=(ini, fim),
        )
        humanas = datas_com_decisao_humana(celulas)
        lavras = dict(celulas.values_list('data', 'veredito'))

        datas = set(grupos)
        if c.pk == caso_id:
            datas.add(caso_dia)

        resultado = []
        golden = None

        for d in sorted(datas):
            bs = sorted(
                grupos.get(d, []),
                key=lambda b: (b.timestamp, b.pk),
            )
            mes, _ = competencia(c, d)
            tipo_dia = itens_grade[(fim - d).days].get('tipo_dia')
            if not tipo_dia:
                raise JuizIndeterminado()

            alteracoes = {
                b.pk: ('E' if i % 2 == 0 else 'S', b.timestamp)
                for i, b in enumerate(bs)
                if b.tipo != ('E' if i % 2 == 0 else 'S')
            }
            if not bs:
                classe = None
            elif len(bs) % 2:
                classe = 'impar'
            elif alteracoes:
                classe = 'par_fora_ordem'
            else:
                classe = 'par_em_ordem'

            r = {
                'cid': c.pk,
                'dia': d,
                'mes': mes,
                'n_batidas': len(bs),
                'classe': classe,
                'folga': tipo_dia == 'folga',
                'lavrado': bool(lavras.get(d)),
                'humano': d in humanas,
                'instantes': tuple(b.timestamp for b in bs),
                'alteracoes': alteracoes if classe == 'par_fora_ordem'
                else {},
                'inversao_intocavel': (
                    any(
                        b.pk in alteracoes
                        and (
                            b.origem in ORIGENS_INTOCAVEIS
                            or b.aprovada_por_id is not None
                        )
                        for b in bs
                    )
                    if classe in ('par_em_ordem', 'par_fora_ordem')
                    else None
                ),
            }

            if bs and r['folga']:
                resultado.append(r)
            if c.pk == caso_id and d == caso_dia:
                golden = r

        return resultado, golden

    def ofertas(c, rows):
        datas = [r['dia'] for r in rows]
        ini, fim = min(datas), max(datas)
        contexto = contexto_calendario(
            c,
            {
                'modo': 'custom',
                'data_ini': ini.isoformat(),
                'data_fim': fim.isoformat(),
                'mes': str(ini.month),
                'ano': str(ini.year),
            },
            agora=agora,
        )
        # Campo carimbado pelo proprio resolver_dia_oferecido.
        return {
            d['data']: d['resolver_dia_oferecido']
            for d in contexto['dias']
        }

    def algum(valores):
        if True in valores:
            return True
        if None in valores:
            return None
        return False

    memo_entregue = {}

    def entregue(eid, m, a):
        k = eid, m, a
        if k not in memo_entregue:
            memo_entregue[k] = competencia_entregue(eid, m, a)
        return memo_entregue[k]

    def guardas(c, r, memo, memo_vinculo):
        dias = {r['dia']}
        dias.update(timezone.localdate(t) for t in r['instantes'])

        def estado_na_empresa(empresa, d):
            f = janela_atual(d, empresa)[1]
            k = empresa.pk, f.month, f.year

            if k not in memo:
                cc = copy(c)
                cc.empresa = empresa

                # F6 recebe uma data desta competencia.
                # O dia civil e o dia do turno sao consultados.
                ts = timezone.make_aware(
                    dt.datetime.combine(d, dt.time(12))
                )
                memo[k] = (
                    entregue(empresa.pk, f.month, f.year),
                    bool(competencia_fechada(cc, ts, data_turno=d)),
                    bool(dia_da_pergunta_trancado(
                        colaborador=cc, dia=d,
                    )),
                )
            return memo[k]

        atuais = []
        historicas = []
        ausente = False
        divergente = False

        for d in sorted(dias):
            atuais.append(estado_na_empresa(c.empresa, d))

            if d not in memo_vinculo:
                memo_vinculo[d] = vinculo_do_dia_carregado(c.pk, d)

            v = memo_vinculo[d]
            if v is None:
                ausente = True
                historicas.append((None, None, None))
            else:
                empresa_h = v.posto.empresa
                divergente |= empresa_h.pk != c.empresa_id
                historicas.append(estado_na_empresa(empresa_h, d))

        resposta = {
            'vinculo_ausente': ausente,
            'empresa_divergente': divergente,
        }
        for i, nome in enumerate(('entregue', 'fechada', 'trancada')):
            atual = algum([x[i] for x in atuais])
            historica = algum([x[i] for x in historicas])
            resposta[nome + '_atual'] = atual
            resposta[nome + '_historica'] = historica
            resposta[nome] = algum([atual, historica])

        resposta['protegida'] = algum([
            resposta['entregue'],
            resposta['fechada'],
            resposta['trancada'],
        ])
        return resposta

    def verificar_referencia():
        ch = ChamadoColaborador.objects.filter(pk=caso_ref).first()
        if ch is None:
            return {'referencia_chamado_encontrada': 0}
        return {
            'referencia_chamado_encontrada': 1,
            'referencia_chamado_confere': int(
                ch.colaborador_id == caso_id
                and dia_do_fato(ch, fortes=True) == caso_dia
            ),
        }

    def verificar_grade_caso(c):
        bs = list(Batida.objects.filter(
            colaborador=c,
            timestamp__gte=instante(caso_dia),
            timestamp__lt=instante(caso_dia + 2 * um),
        ).order_by('timestamp', 'pk'))

        _, dia = grade_dia(c, bs, caso_dia, agora=agora)
        if not dia.get('tipo_dia'):
            raise JuizIndeterminado()
        return int(dia['tipo_dia'] == 'folga')

    def fase_a():
        nonlocal ids, linha_caso

        # Envelope que contem os cortes possiveis das comps 08..12.
        ini, fim = turnos.janela_com_pad(
            dt.date(ano, 7, 1), dt.date(ano, 12, 31),
        )
        ids = list(
            turnos.batidas_apuraveis(None)
            .filter(
                timestamp__gte=instante(ini),
                timestamp__lt=instante(fim + um),
                timestamp__lte=agora,
            )
            .order_by('colaborador_id')
            .values_list('colaborador_id', flat=True)
            .distinct()
        )

        referencia = ler('A_referencia', verificar_referencia)
        if referencia is not FALHA:
            caso.update(referencia)

        # Prioriza o caso nomeado, inclusive se estiver fora do envelope.
        existe = Colaborador.objects.filter(pk=caso_id).exists()
        caso['colaborador_encontrado'] = int(existe)
        ordem = [cid for cid in ids if cid != caso_id]
        if existe:
            ordem.insert(0, caso_id)

        for cid in ordem:
            leitura = ler('A_mapa', lambda: mapear(cid))
            if leitura is FALHA:
                continue

            c, ini, fim, carga, grupos = leitura
            mapeados.add(cid)

            for d, bs in grupos.items():
                m, _ = competencia(c, d)
                u = universo[m]
                u['colabs'].add(cid)
                u['dias'] += 1
                u['batidas'] += len(bs)

            achados = ler(
                'A_grade',
                lambda: classificar(c, ini, fim, carga, grupos),
            )
            if achados is FALHA:
                continue

            rows, golden = achados
            linhas_a.extend(rows)
            grades_lidas.add(cid)

            for d in grupos:
                m, _ = competencia(c, d)
                dias_com_grade[m] += 1

            consultas = list(rows)
            if golden is not None:
                linha_caso = golden
                if not any(r is golden for r in rows):
                    consultas.append(golden)

                folga_isolada = ler(
                    'A_grade_caso', lambda: verificar_grade_caso(c)
                )
                if folga_isolada is not FALHA:
                    caso['folga_grade_dia'] = folga_isolada

            if not consultas:
                continue

            of = ler('A_oferta', lambda: ofertas(c, consultas))
            if of is not FALHA:
                for r in consultas:
                    r['oferecido'] = of.get(r['dia'])

            memo = {}
            memo_vinculo = {}
            for r in consultas:
                g = ler(
                    'A_guardas',
                    lambda: guardas(c, r, memo, memo_vinculo),
                )
                if g is not FALHA:
                    r.update(g)

    def calcular(cid, m):
        # Observa tambem excecoes na propria funcao que podem
        # terminar nos except internos da montagem da grade.
        def local(frame, evento, arg):
            if evento == 'exception':
                classe = arg[0]
                if not issubclass(
                    classe, (StopIteration, GeneratorExit, Prazo)
                ):
                    excecoes_motor[classe.__name__] += 1
            return local

        def rastrear(frame, evento, arg):
            if (
                evento == 'call'
                and frame.f_code is recalcular_fechamento_mes.__code__
            ):
                frame.f_trace_lines = False
                return local
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(rastrear)
            resultado = recalcular_fechamento_mes(
                m, ano,
                colaborador_ids=[cid],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            ).get(cid)
        finally:
            sys.settrace(anterior)

        if resultado is None:
            raise FechamentoSemResposta()
        return resultado

    def minutos(valor):
        v = Decimal(str(valor)) * Decimal(60)
        if not v.is_finite():
            raise ValueError('valor financeiro invalido')
        return v

    def vetor(fech, mapa_rubricas):
        valores = defaultdict(Decimal)
        faltantes = Counter()

        for evento, horas in eventos_do_fechamento_da_competencia(fech):
            if not horas:
                continue

            rub = mapa_rubricas.get(evento)
            if rub is None:
                faltantes['RubricaSemMapa'] += 1
                continue
            if rub.tipo != 'horas':
                faltantes['RubricaSemUnidadeHoras'] += 1
                continue

            codigo = rub.codigo_fopag
            if not codigo.isascii() or not codigo.isdigit():
                faltantes['RubricaSemCodigoNumerico'] += 1
                continue

            valores[int(codigo)] += minutos(horas)

[truncado em 20000 de 35609 caracteres]

## 20/12 05:57 · sessao b242c7ea0a3b · - · - · origem=Ronald (tmux)

Leis, contrato e selos conferidos por leitura.

- L-001, L-002, L-003, L-007, L-070, L-110, L-117 e L-123 regem origem, autoridade única, medição real, escrita de estado, RED e padrões. `app/docs/LEIS.md:59-65,99,138-140,146`.
- A deduplicação distingue chamado vivo de encerrado, mas ambos retornam `criado=False`. `app/chamados/models.py:1007-1024`. Quantidade adicional de pushes no renascimento não consta dos cortes localizados [nao verificado].
- Reenvio de ausência viva deve responder `ja_recebido`, mantendo a identidade e anexando pela porta. `app/docs/PROMPTS.md:1355`. Isso precisa sobreviver à cura da reabertura.
- Entrada exige medida de colaboradores/dias pelas funções reais, além da pergunta sobre dependência de juiz em unificação. `CLAUDE.md:233-238`, `app/docs/CORTES.md:854-855`. A escala disponível permanece insuficiente para comprovar entrada.
- L-113 prevalece sobre a L-092 fora da guarda específica da competência 09/2026. `app/docs/LEIS.md:160-161`, `app/docs/PROMPTS.md:3714`.
- Padrões pertinentes são fonte única, juiz único, idempotência pela chave do fato e selo pelo significado. `app/docs/GLOSSARIO.md:11-15,30`.
- Selos pertinentes: `app/ponto/tests/test_push_diz_a_espera.py:21-71`, `app/ponto/tests/test_reverter_rejeicao.py:51-109`, `app/chamados/tests/test_declara_falta.py:37-73`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:117-181`, `app/api/tests/test_bo_atestado_409_mudo.py:47-64`, `app/ponto/tests/test_lost_update_ausencia_c5.py:195-239`.

Nenhuma execução de teste. Resultados dinâmicos [nao verificado]. [nao verificado]

## 20/12 05:57 · sessao 472b8cb2a707 · - · - · origem=Ronald (tmux)

- PWA cria ausência e chama dois `push_dp` quando o chamado nasce, um no serviço e um na view. Em reabertura de rejeitada com chamado existente, o serviço retorna `criado=False`, deixando somente o push da view. Se a abertura retorna `None,False`, também sobra apenas aquele push. Se levanta exceção, a view não chega ao segundo disparo. (`app/ponto/views.py:2673-2708`, `app/ponto/services/ausencia.py:942-990,1550-1558`, `app/chamados/models.py:998-1024`)
- API cria com um push, retorna `ja_recebido` sem push tanto no reenvio idempotente quanto na reabertura efetiva, deixando o chamado anterior encerrado. (`app/api/views.py:1791-1828`, `app/ponto/services/ausencia.py:515-526,1550-1558`)
- O gate do chamado recusa nascimento se o colaborador estiver desligado. Os vetos de célula e régua excluem `ausencia_colab`. (`app/chamados/services/trilha_reabertura.py:8-26`, `app/chamados/models.py:1213-1216,1237-1246`, `app/ponto/services/furos_vetados.py:78-85`)
- O único push da view também existe na declaração de não trabalho e na abertura genérica de solicitação do app, caminhos adjacentes que não materializam ausência. (`app/chamados/views.py:1100-1118`, `app/chamados/services/declaracao_texto.py:190-214`, `app/api/views.py:2090-2120`)
- A resposta de disputa materializa faltas aprovadas ou atestados aguardando documento, sem push ao DP nas portas examinadas. Anexos, lançamento administrativo, copiloto e regularização de retorno também não disparam diretamente `push_dp`. (`app/chamados/services/disputa_emissao.py:1765-1770`, `app/chamados/services/materializacao.py:1098-1134,1265-1268`, `app/api/views.py:3074-3101`, `app/ponto/views.py:2146-2168,2547-2557`, `app/ponto/services/checar_ausencia.py:43-48`, `app/ponto/services/regularizacao.py:106-140`)
- O comando de SLA admite um push posterior por chamado elegível, inclusive ausência do colaborador, com deduplicação pela nota, corte do passivo e teto de 20 por execução. (`app/chamados/management/commands/alertar_chamados_sla.py:22-53`, `app/chamados/services/sla.py:13-53`, `app/chamados/catalogo/natureza.py:18-38`)

As referências completas, títulos, corpos, URLs, destinatários e condições foram encaminhados ao agente principal. Contagem de entregas e incidência produtiva [nao verificado]. A cópia não contém `.git`, portanto a identificação independente do HEAD permanece [nao verificado].

## 20/12 05:55 · sessao d78a76aa1733 · - · - · origem=Ronald (tmux)

**Censo ESPERA.** Três consumidores diretos de produção encontrados: `app/ponto/services/dia_decidido.py:479,674` e `app/ponto/services/ausencia.py:987`. O mapa é a apresentação curta da espera (`dia_decidido.py:144-149`).

**Escritas manuais confirmadas:**

- Confirmação do envio PWA, com frase de documento/prazo ou aprovação pelo DP. Responde ao dono da espera e também acusa o recebimento. O ramo de documento exige prazo preenchido. `app/ponto/views.py:2704-2706`.
- Reversão de rejeição afirma que o anexo já existe quando volta ao DP. Tipos dispensados de documento voltam à decisão mesmo sem anexo. Responde à mesma pergunta de ESPERA, acrescida de afirmação documental falsa. `app/ponto/views.py:2741-2744`, `app/ponto/services/ausencia.py:1099-1105,1543`.
- Descrição persistida da ausência materializada afirma “Aguarda aprovacao do DP.” Para ATESTADO, sem anexo, a autoridade determina espera do documento. Responde à mesma pergunta. `app/chamados/services/materializacao.py:1064-1095`, `app/chamados/models.py:4676-4679`, `app/ponto/services/ausencia.py:1099-1105`.
- Rodapé do painel escreve “Aguardando o documento” quando a ausência está aberta e não pode ser aprovada. Responde à mesma pergunta. `app/templates/ponto/partials/painel_ausencia.html:319-341`, `app/ponto/models.py:716-746`.
- Badge `Pendente` agrupa estados abertos. Responde à pergunta aberto/encerrado, sem identificar o dono. `app/templates/ponto/ausencias.html:179-182`.
- Push suplementar da PWA anuncia chegada, tipo e período. Não expressa a espera. `app/ponto/views.py:2697-2701`.
- Cobrança informa ação e prazo, pauta informa decisão requerida após vencimento, vigia informa idade da fila. São perguntas distintas. `app/ponto/services/ausencia.py:1430-1440,1465-1479`, `app/ponto/services/vigia_ausencia.py:222-232`.

O modelo também possui rótulos longos semanticamente coerentes com ESPERA, consumidos pelas telas e API, com selo deliberado para ambas as cascas e ambos os donos. `app/ponto/models.py:706-709`, `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:88-121`.

O Histórico tem link na mesma aba, com formulário no painel e retorno à lista. Perda real em navegador [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:148-174,258`, `app/templates/ponto/historico_atestados.html:52`.

**Selos pertinentes:** `app/ponto/tests/test_push_diz_a_espera.py:21-71` testa literais, idempotência e legado, sem mutar ESPERA. A técnica exigida já existe em `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:52-55,131-149`. Materialização precisa provar estado e descrição (`app/chamados/tests/test_declara_falta.py:37-74`), reversão precisa provar texto com tipo sem documento obrigatório (`app/ponto/tests/test_reverter_rejeicao.py:51-67`). Painel precisa provar leitura da autoridade e preservação da navegação (`app/ponto/tests/test_drawer_ausencia_no_molde.py:137-143,227-228`). A docstring antiga do PDF permanece em `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:4-11`; os testes já exigem as palavras corretas em `:36-47`.

A execução dos testes e a identidade Git do HEAD estão [nao verificado]. A cópia não tem metadados `.git` acessíveis [nao verificado]. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 20/12 05:55 · sessao e3542a148d0a · ORFAS-FILA-DO-VERIFICADOR · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/core/views.py:728

**ORFAS-FILA-DO-VERIFICADOR — s1**

Cura e cinco testes entregues. `py_compile` concluído com rc 0. Suite e resultado dos mutantes pendentes de certificação pelo Code e opus. [nao verificado] [nao verificado]

### Decisões implementadas

- **D1.** Ações distintas da trilha com ordenação explícita. `app/core/views.py:728-730`
- **D2.** Rótulos provenientes de `LogAuditoria.ACOES`, usando o próprio verbo quando desconhecido. `app/core/views.py:733-734`
- **D3.** Inclusão da ação solicitada no GET quando ausente da trilha. `app/core/views.py:731-732`
- **D4.** Preservados os filtros, a permissão, o limite de 500 e o contrato do template. `app/core/views.py:684-724`, `app/templates/core/log_auditoria.html:23-28`

### RED-CERTO

| Teste | Resultado esperado | Onde | [nao verificado]
|---|---|---|
| T1 | Base falha por ausência do verbo. M2 falha por duplicidade. | `app/core/tests/test_auditoria_seletor_de_acao.py:32` |
| T2 | M4 falha por rótulo incorreto. | `app/core/tests/test_auditoria_seletor_de_acao.py:39` |
| T3 | M1 falha por ausência da opção selecionada. | `app/core/tests/test_auditoria_seletor_de_acao.py:45` |
| T4 | M3 falha por ausência da opção solicitada. | `app/core/tests/test_auditoria_seletor_de_acao.py:54` |
| T5 | M5 falha por ausência do redirecionamento. | `app/core/tests/test_auditoria_seletor_de_acao.py:61` |

Resultados de execução [nao verificado]. Os testes utilizam GET real, permissão RBAC e registros gravados por `evento`. A diferença temporal é garantida na preparação das linhas. `app/core/tests/test_auditoria_seletor_de_acao.py:12-30`

### Comando dos testes [nao verificado]

A executar pelo Code, a partir de `app/`, no ambiente de testes previsto em `bin/suite.sh:895-896`.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test core.tests.test_auditoria_seletor_de_acao --settings=config.settings.ci --noinput --parallel 1
```

### Mutantes

Os cinco patches passaram em `git apply --check --recount --unidiff-zero`. A morte dos mutantes permanece [nao verificado]. Aplicar individualmente a partir da raiz da cópia curada.

**M1 — Voltar às opções fixas de ACOES.** Deve derrubar T1 e T3.

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -728,7 +727,0 @@
-    acoes_distintas = list(
-        LogAuditoria.objects.values_list('acao', flat=True).distinct().order_by('acao')
-    )
-    if acao and acao not in acoes_distintas:
-        acoes_distintas.append(acao)
-    rotulos_acoes = dict(LogAuditoria.ACOES)
-    acoes = [(codigo, rotulos_acoes.get(codigo, codigo)) for codigo in acoes_distintas]
@@ -741 +734 @@
-        'acoes': acoes,
+        'acoes': LogAuditoria.ACOES,
```

**M2 — Remover a ordenação explícita.** Deve derrubar a unicidade de T1, pois `Meta.ordering` inclui `criado_em`. `app/core/models.py:312`

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -729 +729 @@
-        LogAuditoria.objects.values_list('acao', flat=True).distinct().order_by('acao')
+        LogAuditoria.objects.values_list('acao', flat=True).distinct()
```

**M3 — Remover a inclusão da ação pedida no GET.** Deve derrubar T4.

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -731,2 +730,0 @@
-    if acao and acao not in acoes_distintas:
-        acoes_distintas.append(acao)
```

**M4 — Usar sempre o verbo como rótulo.** Deve derrubar T2.

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -733,2 +733 @@
-    rotulos_acoes = dict(LogAuditoria.ACOES)
-    acoes = [(codigo, rotulos_acoes.get(codigo, codigo)) for codigo in acoes_distintas]
+    acoes = [(codigo, codigo) for codigo in acoes_distintas]
```

**M5 — Remover a guarda de permissão.** Mutante adicional para conferir a mordida de T5.

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -684,2 +683,0 @@
-    if not tem_acao(request.user, 'ver_saude_sistema'):  # J3 classe-2 20/07
-        return redirect('core:dashboard')
```

### Entrega

`git status` apresentou somente os dois arquivos autorizados, sem artefatos de compilação.

- [app/core/views.py](app/core/views.py:728)
- [app/core/tests/test_auditoria_seletor_de_acao.py](app/core/tests/test_auditoria_seletor_de_acao.py:11)

LEI-AKITA: origem=app/core/views.py:682, testemunha=LogAuditoria.acao (app/core/models.py:296), RED=app/core/tests/test_auditoria_seletor_de_acao.py:32, quem-mais-le=app/templates/core/log_auditoria.html:25, juizes novos=0, padrao=Single Source of Truth.

## 20/12 05:50 · sessao d80b35211a0d · - · - · origem=Ronald (tmux)

**Fase B — caminho recomendado**

Use `recalcular_fechamento_mes(mes, 2026, colaborador_ids=[cid], somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True, retornar_objeto=True, propagar_falha=True, agora=agora)` nas duas passadas. O retorno de leitura é um dicionário indexado por colaborador, com objetos `FechamentoMensal` destacados mediante `retornar_objeto=True`. `app/ponto/services/fechamento.py:648-675,1179-1185,1382-1387,2171-2175`.

A hipótese pode alimentar a montagem financeira integral através do carregador real, preservando suas consultas.

```python
from copy import copy
from unittest.mock import patch
from ponto import turnos

real_bap = turnos.batidas_apuraveis

def bap_hipotetica(colab, ini=None, fim=None, *, batidas=None):
    resposta = real_bap(colab, ini, fim, batidas=batidas)

    def copiar(b):
        if b.pk in tipos_hipoteticos:
            recebidas.add(b.pk)
            b = copy(b)
            b.tipo = tipos_hipoteticos[b.pk]
        return b

    if batidas is not None:
        return [copiar(b) for b in resposta]

    class Copiadas(resposta._iterable_class):
        def __iter__(self):
            for b in super().__iter__():
                yield copiar(b)

    resposta._iterable_class = Copiadas
    return resposta

with patch.object(turnos, 'batidas_apuraveis', bap_hipotetica):
    hipotese = recalcular_fechamento_mes(
        mes, 2026, colaborador_ids=[cid],
        somente_leitura=True, lavrar_dias_pagos=False,
        calcular_devido=True, retornar_objeto=True,
        propagar_falha=True, agora=agora,
    ).get(cid)
```

O carregador permanece responsável pelo universo, filtros e ordenação. O fechamento materializa seu resultado e chama a autoridade financeira `apurar_por_fatia`, inclusive com nova consulta de batidas frescas para tratar órfãs. `app/ponto/turnos.py:2992-3025,3158-3163`, `app/ponto/services/fechamento.py:869-870,991-994,1034-1058`. Execução do wrapper na sombra [nao verificado].

Para a medição, obter três vetores e acumular diferenças assinadas e absolutas:

- `FechamentoMensal` gravado, atual devido e hipotético ordenado. Os campos `horas_*` são expressos em horas. `app/ponto/models.py:403-438,467-470`.
- Os eventos das rubricas de exportação podem ser obtidos por `eventos_do_fechamento_da_competencia(fech)` e mapeados por `_rubricas_map(fech.colaborador.empresa)`. São pares evento/horas e objetos `RubricaDominio` respectivamente. Considerar códigos numéricos cadastrados com `tipo='horas'`. `app/folha/export.py:388-397,419-472,1154-1163`, `app/folha/models.py:46-54`.
- Faltas exportadas em datas constituem outra unidade. `app/folha/export.py:843-854`.

**Limites**

- `txt_vigente_x_gravado` compara o TXT vigente ao gravado integral da empresa, sem atribuir diferenças a esta obra. `app/folha/export.py:743-791`.
- A hipótese conserva as atas lavradas, lidas pela grade do mensal. A relavratura consequente ao ato administrativo permanece sem medir. `app/folha/export.py:329-338`, `app/escala/services/leitor_celula.py:487-566`.
- O fechamento propaga falhas gerais com `propagar_falha=True`, mas possui exceções internas da grade que convertem seus campos em `None`. `app/ponto/services/fechamento.py:1354-1373,1573-1578`.
- Dinheiro efetivamente exportado errado ou pago [nao verificado].

## 20/12 05:49 · sessao f70ba9e97b1a · - · - · origem=Ronald (tmux)

- `batidas_apuraveis(None)` fornece o universo por queryset, excluindo retratadas e incluindo pendentes de DP. `app/ponto/turnos.py:2992-3024`.
- `CargaDaJanela([c], ini, fim, dias_anteriores=1)` permite chamar `carga.dia_das_batidas(c, ate=agora)` e obter o histórico apurável por `carga._batidas_lidas[agora].get(c.pk, [])`. O mapa preserva órfãs por PK e recorta a apresentação. `app/ponto/turnos.py:3105-3113,3140-3236,3295-3383`.
- `janela_com_pad(ini,fim)` amplia dois dias à esquerda e um à direita. `_data_do_turno` situa a entrada ou saída órfã no dia civil ou na véspera. Assim, a consulta de colaboradores candidatos pode selecionar as batidas nesse envelope, usando limites aware e superior exclusivo. O julgamento ainda recebe o histórico inteiro. `app/ponto/turnos.py:255-332,1848-1861,3140-3236`.
- `grade_espelho_janela(c, batidas, ini, fim, agora=agora, carga=carga)` monta a grade real. A chamada do calendário alimenta as batidas dos seus turnos, deduplicadas por PK. Equivalência entre a grade de período e a consulta isolada em `grade_dia` [nao verificado]. `app/escala/utils.py:2484-2502`, `app/colaboradores/services/calendario.py:443-447`, `app/ponto/services/simular_dia.py:5-8`.
- `carga.vinculo(c,d)` ou `vinculo_do_dia_carregado(c.pk,d)` fornece o vínculo válido, cujo posto identifica a empresa daquele vínculo. `app/ponto/turnos.py:3385-3390`, `app/escala/alimentacao.py:240-344`, `app/escala/models.py:1008-1009`, `app/colaboradores/models.py:219-221`.
- A ordenação real é `(timestamp, pk)` por colaborador. Os tipos são `E` e `S`. Para julgamento contrafactual, copiar todo o histórico, alterar somente o tipo das PKs escolhidas e alimentar `_carregar_dias_das_batidas([cid], ini, fim, batidas_exibicao=copias)`. A cópia rasa já é usada pelo pareador. `app/ponto/turnos.py:1947-1952,3140-3236`, `app/ponto/models.py:12-16,29`.
- As inversões intocáveis são identificadas pela constante `ORIGENS_INTOCAVEIS` e pela aprovação; o escritor também veda retratadas e competência fechada. `app/ponto/services/veredito_celula.py:20,420`, `app/ponto/services/flip_batida.py:29-54`.

## 20/12 05:48 · sessao ea7ec8a7d2dc · - · - · origem=Ronald (tmux)

- `grade_espelho_janela(c, batidas, ini, fim, agora=agora, carga=carga)` consulta a mesma autoridade usada por `grade_dia`. A ordem de `grade['dias']` é `fim - timedelta(days=i)`. A classificação requerida é `tipo_dia == 'folga'`. `app/ponto/services/simular_dia.py:5-8`, `app/escala/utils.py:1007-1025,1944-1999,2484-2503`.
- `contexto_calendario` aceita janela customizada de até 366 dias e retorna `dias`, contendo `data` e `resolver_dia_oferecido`. A própria função chama o juiz. `None` significa oferta desconhecida. `app/colaboradores/services/calendario.py:96-104,334-345,840-884,897-901,929-936`.
- `datas_com_decisao_humana(queryset_celulas)` identifica decisões administrativas. Para toda lavra, consulte também `CelulaDia.veredito`, distinguindo as vias `admin` e `cartorio`. `app/ponto/catalogo/vereditos.py:3,16-17`, `app/escala/models.py:1929-1932`.
- `ORIGENS_INTOCAVEIS`, `aprovada_por_id` e `retratada_em` identificam restrições às inversões. `app/ponto/services/veredito_celula.py:20,417-421`, `app/ponto/services/flip_batida.py:34-35`.
- A identidade do chamado #35892 pode ser investigada por `ChamadoColaborador` e `dia_do_fato(chamado, fortes=True)`. O dado fornecido não identifica explicitamente o modelo desse número. `[nao verificado]`. `app/chamados/models.py:52-66`, `app/chamados/juizes.py:90-132`, `app/docs/BACKLOG.md:1159`.
- A grade repareia consultando banco ou carga. Trocar simplesmente o argumento `batidas` não garante uma simulação integral da geometria. `app/escala/utils.py:1584-1587,2027-2049`.
- O calendário possui capturas internas de exceções. Um coletor de classes via `logging` sem emitir mensagens ou rastros, acompanhado de `engolidos()`, permite identificar essas falhas. `app/colaboradores/services/calendario.py:522-524,539-541,615-617`, `app/core/observ.py:60-82`.

## 20/12 05:46 · sessao 33e30a6d8911 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir os defeitos vivos pela fonte e fechar a guarda de cadastro | onde: app/ponto/services/ausencia.py:1989

Leitura da cópia indicada, sem alterações em arquivos. A identidade do hash não pôde ser confirmada por Git [nao verificado]. Os números de produção abaixo provêm exclusivamente do anexo fornecido.

Aplicam-se L-001 (cura na origem), L-002 (testemunha lê a autoridade), L-003 (medição pela função real) e L-004 (escopo literal do aval). A abertura exige medir colaboradores e dias, verificar dinheiro exportado e examinar a solução simples. `app/docs/LEIS.md:59-62`, `CLAUDE.md:233-239`. Também deve ser verificada a dependência de juiz em outra obra viva. `app/docs/CORTES.md:855`

## 1. HJ-066 — Cards de Férias e Benefícios

**Já faz? SIM, a pendência permanece.**

Os cards continuam nos dois templates.

- `app/templates/core/dashboard_colaborador.html:154-175`
- `app/templates/core/dashboard_colaborador_v2.html:104-113`

A porta atual seleciona a V2. A URL antiga redireciona para a dashboard principal. `app/core/views.py:269-270`, `app/core/urls.py:17-18`

**Quanto afeta?** Usuários autenticados que entram no ramo de colaborador, sem a ação `ver_dashboard_gestao`. `app/core/views.py:179,228-270`

A medida deve reproduzir `tem_acao` e a escolha efetiva do template, contando colaboradores elegíveis que recebem os cards. Dias de exposição efetiva exigiriam registros de acesso [nao verificado]. A retirada dos cards é exclusivamente apresentação. `app/templates/core/dashboard_colaborador_v2.html:104-113`

**Cabe na origem?** Sim, diretamente nos dois templates.

**Arquivos da cura:** 2, os templates acima. Pré-requisito de triagem é medir o defeito, conforme `app/docs/BACKLOG.md:3450`.

## 2. HJ-068 — Fio lateral do administrador

### 2.1. Mostrar somente acionáveis

**Existe: SIM.** `montar_chamados_fio`, com `so_janela=False`, reúne os chamados do colaborador sem limitar a lista aos acionáveis. O template percorre esse conjunto, inclusive resolvidos. `app/chamados/services/fio.py:448-470`, `app/templates/chamados/partials/modal_fio.html:69-76`

### 2.2. Encerrados em Histórico explícito

**Existe: SIM.** Os encerrados aparecem misturados no mesmo percurso do fio. `app/templates/chamados/partials/modal_fio.html:69-76`

### 2.3. Contador igual aos acionáveis

**Existe: SIM, parcialmente curado.** O contador da renderização completa já utiliza `qs_na_fila().count()`. A lista continua utilizando outro universo. O contexto parcial também recompõe o fio sem devolver esse contador. `app/chamados/views.py:929-932,983`, `app/chamados/services/fio.py:706-753`

**Quanto afetam os três itens?** Porta `/chamados/modal/<id>/`, acessível a staff, DP/RH, gestor e administrador de TI. `app/chamados/urls.py:42`, `app/chamados/views.py:27-41,907-918`

Consulta de leitura:

- Obter os chamados apresentados por `montar_chamados_fio`.
- Comparar seus IDs com `qs_na_fila` e as classes de `particionar_verbos`, incluindo Validar, Cobrar e Decidir. `app/chamados/services/painel.py:188-190`, `app/chamados/services/verbos.py:30-62`
- Contar encerrados misturados, divergências do contador, colaboradores e pares distintos colaborador/dia mediante `dias_do_fato`. `app/chamados/services/juizes_do_dia.py:86-92`

A própria requisição HTTP marca mensagens como lidas. A sonda deve utilizar os leitores diretamente. `app/chamados/views.py:915-918`

Impacto financeiro indireto por omissão de ato [nao verificado].

**Cabe na origem?** Sim. A composição do fio deve fornecer o universo acionável e o histórico, com contador derivado da mesma autoridade. L-002. `app/docs/LEIS.md:60`

**Arquivos da cura:** 3 estimados.

- `app/chamados/services/fio.py`
- `app/chamados/views.py`
- `app/templates/chamados/partials/modal_fio.html`

Sem pré-requisito nomeado na linha. Escopo de tela. `app/docs/BACKLOG.md:3451`

## 3. HJ-071-NO-APP-NATIVO — Horário da declaração

**Já faz? SIM, a API ainda omite o horário.**

A fonte do espelho já entrega `periodo_ausencia_cracha` e `periodo_ausencia_palavra`. A tela e o PDF consomem o resultado. `app/ponto/services/espelho.py:322-337`, `app/templates/ponto/espelho.html:207`, `app/relatorios/pdf_espelho.py:683`

A API monta o mapa de dias e os dois formatos de resposta sem esses campos. `app/api/views.py:1366-1379,1497-1505,1559-1567`

**Quanto afeta?** GET autenticado do colaborador em `/api/espelho/v2/`. `app/api/urls.py:81`, `app/api/views.py:1307-1314`

Consulta pela função `_espelho_do_mes`, contando colaboradores e dias distintos nos quais o período da declaração está preenchido na fonte e ausente na resposta da API. A autoridade exige declaração no dia inicial com ambas as horas preenchidas. `app/api/views.py:1295-1304`, `app/ponto/services/dia_decidido.py:434-440`

É perda de informação na apresentação. Alteração de dinheiro ou de competência exportada por essa omissão [nao verificado].

**Cabe na origem?** Sim. Repassar os campos existentes nas duas montagens da API, conforme L-002. `app/docs/LEIS.md:60`

**Arquivos da cura:** 1 conhecido, `app/api/views.py`. Necessidade de alteração no consumidor nativo [nao verificado].

**Pré-requisito:** HJ-071, registrada como fechada em 17/12. A entrega do horário já está presente nesta árvore. `app/docs/BACKLOG.md:3452-3453`, `app/ponto/services/espelho.py:322-337`

## 4. HJ-073 — Decidir × permissão do supervisor

**Já faz? SIM, permanece a divergência entre fila e ato disponível.**

O painel particiona os chamados vivos sem receber o usuário. A pílula Decidir apresenta esse total. O fio calcula a autorização contextual por departamento e o POST reafirma o veto. `app/chamados/services/painel.py:198-232`, `app/templates/chamados/painel_gestao.html:82-84`, `app/chamados/utils.py:24-72`, `app/chamados/services/fio.py:982-996`

O formulário efetivamente depende de `pode_agir_map`. `app/templates/chamados/partials/modal_fio.html:692-725`

**Quanto afeta?** Gestores e staff através de `/chamados/` e `/painel/`. `app/chamados/urls.py:10,25`, `app/chamados/views.py:27,38-41,756-774`

O dado fornecido registra:

- 29 de 161 chamados na competência sem ato para cinco supervisores.
- 23 colaboradores.
- 252 chamados sem dia do fato excluídos da conta.

Medida informada na linha `app/docs/BACKLOG.md:3454`. Validação independente da sonda [nao verificado].

Consulta de leitura por causa, área e perfil:

1. Particionar `qs_vivos()` por `particionar_verbos`, intersectando Decidir com `qs_na_fila`. `app/chamados/services/verbos.py:30-62`, `app/chamados/services/painel.py:158-190`
2. Consultar `pode_agir_chamado`, `pode_mover_chamado_no_fio` e `alvos_disponiveis_no_fio` para cada supervisor. `app/chamados/utils.py:24-72`, `app/chamados/services/fio.py:400-445`
3. Contar chamados, colaboradores e dias distintos por `dias_do_fato` e `janela_atual`. Publicar os sem dia separadamente. `app/chamados/juizes.py:177-220`, `app/ponto/janelas.py:72-75`

O possível reflexo em dinheiro decorre de decisão pendente. Valor ou exportação afetada [nao verificado].

**Cabe na origem?** Parcialmente. O aviso de restrição já existe no fio. Mostrar o responsável e os atos disponíveis desde o painel pode resolver a porção de legibilidade. `app/templates/chamados/partials/modal_fio.html:721-725`. Aplicam-se L-002 e L-120. `app/docs/LEIS.md:60,143`

**Arquivos da cura:** 3–5 estimados, entre `app/chamados/services/painel.py`, `app/chamados/views.py`, `app/chamados/services/fio.py`, `app/templates/chamados/painel_gestao.html` e o parcial `_lista_resumo.html`.

**Pré-requisito:** censo completo e F0, expressamente exigidos. `app/docs/BACKLOG.md:3447,3454`

## 5. HJ-058-MEDIA-AUSENCIAS — Arquivos anômalos

**Já faz? A origem dos arquivos de produção é [nao verificado]. Há uma lacuna atual de validação comprovada.**

O código reconhece assinaturas PDF, JPEG, PNG e HEIC. `normalizar_nome_documento` devolve arquivos de conteúdo desconhecido. A criação exclui `documento` do `full_clean`. Anexar e reabrir também aceitam o documento sem validar seu conteúdo. `app/ponto/services/ausencia.py:861-901,635-680,1192-1215,1527-1550`

Já existe limpeza de arquivos escritos em atos recusados e isolamento de armazenamento na CI. `app/ponto/services/ausencia.py:315-354,688-724,746-750`, `app/config/settings/ci.py:22-26`

**Quanto afeta?** O anexo informa 3.838 arquivos `text/plain`, três vazios e um MP4. A origem permanece desconhecida. `app/docs/BACKLOG.md:3459`

Portas alcançáveis:

- PWA do colaborador, `/ponto/ausencias/submeter/`. `app/ponto/urls.py:66`, `app/ponto/views.py:2616-2642`
- Lançamento e anexo pelo DP com `editar_ausencias`. `app/ponto/urls.py:57,73`, `app/ponto/views.py:2146-2168,2479-2481,2515-2516`
- API de ausências e de documentos. `app/api/urls.py:82-83`, `app/api/views.py:1746-1760,3023-3075`

A presença de documento participa da decisão de estado, e ausências aprovadas entram no universo da folha. Portanto, existe caminho potencial até dinheiro. `app/ponto/services/ausencia.py:1087-1105,1192-1215`, `app/ponto/turnos.py:2599-2608`. Dano efetivo [nao verificado].

Consulta de leitura:

1. Inventariar tamanho e conteúdo pelo `tipo_real_documento`, no armazenamento `MEDIA_ROOT/ausencias`. `app/config/settings/base.py:102-103`, `app/ponto/services/ausencia.py:861-889`
2. Cruzar caminho com `Ausencia.documento` e `documento_referencia`, separando arquivos órfãos. `app/ponto/models.py:782-808`
3. Cruzar os registros associados com `ausencias_do_periodo`, por competência, contando colaboradores e dias distintos. `app/ponto/turnos.py:2599-2647`
4. Consultar autoria e trilha de criação/anexação para atribuir origem. `app/ponto/services/ausencia.py:732-740,1210-1212`, `app/core/models.py:295-307`

**Cabe na origem?** Sim, após identificar os formatos admitidos. A validação deve viver na porta central de gravação, com erro compreensível nas interfaces. L-001. `app/docs/LEIS.md:59`. A L-009 veda apagar arquivos usados em produção. `app/docs/LEIS.md:67`

**Arquivos da cura:** 3 estimados, `app/ponto/services/ausencia.py`, `app/ponto/views.py` e `app/api/views.py`.

**Pré-requisito:** censo de origem obrigatório. `app/docs/BACKLOG.md:3459`

## 6. CLOCK-INJECTION-RESTO

**A classe permanece.** A L-128 formaliza Clock Injection. A leitura do relógio deve ocorrer na borda e ser propagada aos julgamentos. `app/docs/LEIS.md:152`, `app/docs/PLANO-PADROES.md:97-105`

Para todos os itens, a medida precisa distinguir o default existente de uma divergência efetivamente alcançada por produção. Reconstituir a mesma entrada com os instantes relevantes, contar somente resultados divergentes e agrupar por colaborador e dia. Utilizar a competência do fato e verificar a entrega pelo leitor real. `app/ponto/services/fechamento.py:1991`, `app/folha/export.py:668`

Número de ocorrências reais e dinheiro exportado afetado [nao verificado].

### 6.1. `aplicar_folgas_em_lote`

**Existe: SIM, residual.** O default permanece e o ramo de relavra pode consultar novamente o relógio. A tela do Plano já injeta `agora` e `hoje`. `app/escala/folgas.py:296-314,444-471`, `app/escala/views_plano_folgas.py:236-247`

**Alcance:** POST do Plano de Folgas, perfil `editar_escalas`. `app/escala/views_plano_folgas.py:29-32,179-184`. Medir os dias alterados por `previa_folgas` cujo resultado diverge na virada. `app/escala/folgas.py:713-774`. Existe caminho até fechamento pela conclusão de folgas corrigidas. `app/escala/folgas.py:794`

**Origem e arquivos:** propagar o instante recebido inclusive à relavra. 1 arquivo conhecido, `app/escala/folgas.py`.

### 6.2. `reparentar_folga`

**Existe: SIM.** O default é lido e utilizado na janela que determina relavra ou rejulgamento. `app/escala/folgas.py:520,561-574`

**Alcance:** pós-vínculo via signal e comando `reparentar_folgas`. `app/escala/signals.py:204`, `app/escala/management/commands/reparentar_folgas.py:26-34`

Medir folgas manuais migráveis por `reparentar_folga(aplicar=False)` e identificar quais mudam de tratamento entre as janelas dos dois instantes. Contar colaborador/dia. `app/escala/folgas.py:533-574`. Há caminho de rejulgamento da competência no mesmo trecho.

**Origem e arquivos:** 3 conhecidos, `app/escala/folgas.py`, `app/escala/signals.py` e o comando acima.

### 6.3. `recusa_ancora_futura`

**Existe: SIM.** O default continua e a comparação da âncora depende de `hoje`. `app/escala/models.py:1085,1112-1117`

**Alcance:** julgamento de vínculo e comando de correção retroativa. Ambos possuem chamada sem injeção. `app/colaboradores/services/vinculo.py:162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185`

Medir entradas nas quais `recusa_ancora_futura(ancora, hoje=..., data_inicio=...)` muda de veredito. Contar colaboradores e dias das células cuja fase pode mudar. Pedidos antigos recusados [nao verificado]. O possível reflexo financeiro passa pela alteração de vínculo e relavra. `app/colaboradores/services/vinculo.py:347-370`

**Origem e arquivos:** 3 conhecidos, os arquivos citados acima.

### 6.4. `escala_auto_executor`

**Existe: SIM.** Há leituras independentes em `inicio_do_efeito`, aplicação, desfazimento e `ajustes_recentes`. `app/escala/services/escala_auto_executor.py:24-31,98-108,127-148,155-161`

**Alcance:** comando `ajustar_escalas_auto`, incluindo desfazimento. A aplicação exige propostas automáticas e aval `!`. `app/escala/management/commands/ajustar_escalas_auto.py:32-54,95-98`

Medir as propostas de `dry_da_frota(hoje=...)`, comparar `inicio_do_efeito` e os limites dos ajustes recentes e de desfazimento. Contar colaboradores e dias futuros de regeneração. `app/escala/services/escala_auto.py:163-182`, `app/escala/services/escala_auto_executor.py:107-108,128-148`

A aplicação normal tem início estritamente futuro. `app/escala/services/escala_auto_executor.py:98-108`. Chamador produtivo de `ajustes_recentes` e efeito imediato em competência exportada [nao verificado].

**Origem e arquivos:** 3 estimados, executor, `app/escala/services/escala_auto.py` e o comando.

### 6.5. `furos_diarios.apurar_colab`

**Existe: SIM, residual.** A assinatura ainda recebe default, embora `apurar` e o pós-vínculo já injetem data. `app/escala/services/furos_diarios.py:18-28,65-67,98`, `app/colaboradores/services/pos_vinculo.py:89`

**Alcance:** cron `apurar_furos_diarios`, cujo comando chama `apurar` sem congelar a data para todas as empresas. `app/config/crons.py:1650`, `app/escala/management/commands/apurar_furos_diarios.py:7-19`

Medir o universo real de colaboradores em operação e as janelas utilizadas por `apurar`, comparando os resultados de `apurar_colab` com os tetos injetados. Contar colaboradores e dias divergentes. `app/escala/services/furos_diarios.py:67-98`. Dinheiro direto [nao verificado].

**Origem e arquivos:** 2, `app/escala/services/furos_diarios.py` e o comando.

### 6.6. `julgar_vinculo`

**Existe: SIM.** Lê `hoje`, mas chama a recusa de âncora e o impacto da troca sem propagar a mesma data. `app/colaboradores/services/vinculo.py:90-102,162-171`, `app/escala/services/impacto_troca.py:22-30`

**Alcance:** POST de vínculo com `editar_escalas`, troca pelo chat, realocação e comando de censo de fase. `app/colaboradores/views.py:427-466`, `app/colaboradores/services/troca_pelo_chat.py:50-75`, `app/escala/regua_defesa.py:283-317`, `app/ponto/management/commands/censo_fase_12x36.py:427`

Medir `piso_do_inicio_do_vinculo`, `recusa_do_piso_do_vinculo`, `recusa_ancora_futura` e `impacto_da_troca` sob a mesma data de referência. `app/colaboradores/services/vinculo.py:64,83,162-171`. Contar resultados e dias de efeito divergentes. O executor pode relavrar passado e futuro. `app/colaboradores/services/vinculo.py:347-374`

**Origem e arquivos:** 6 conhecidos, `vinculo.py`, os quatro chamadores acima e `impacto_troca.py`.

### 6.7. `_copiar_folga_padrao`

**Existe: SIM.** Determina os meses atual e seguinte com leitura própria do relógio. O executor do vínculo já possui `_hoje` e deixa de passá-lo. `app/colaboradores/services/vinculo.py:180-195,223-224,314,330`

**Alcance:** criação ou reativação de vínculos com calendário padrão e sem calendário próprio. `app/colaboradores/services/vinculo.py:186-195`

Medir as diferenças entre os pares de meses na virada mensal por `datas_que_o_calendario_manda` e avaliar os dias com `previa_folgas`. `app/escala/folgas.py:175-176,736`. Pode afetar o previsto por materialização das folgas.

**Origem e arquivos:** 2 estimados, `app/colaboradores/services/vinculo.py` e `app/escala/folgas.py`.

### 6.8. `pos_vinculo`

**Existe: SIM.** `reconciliar_apos_vinculo` lê `hoje`, limita o intervalo e chama `julgar_celula` sem o mesmo instante. `app/colaboradores/services/pos_vinculo.py:56-92`

**Alcance:** execução do vínculo, tela Resolver dia e comando de correção retroativa. `app/colaboradores/services/vinculo.py:373`, `app/ponto/views.py:3518,3578`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:238`

Medir células no intervalo limitado por `hoje`, utilizando `datas_com_decisao_humana` e a mesma exclusão dos dias já julgados. Comparar o resultado de furos pelo leitor `apurar_colab`. `app/colaboradores/services/pos_vinculo.py:63-97`. Efeito direto em dinheiro [nao verificado].

**Origem e arquivos:** 5 estimados, `pos_vinculo.py`, `vinculo.py`, `app/ponto/views.py`, comando retroativo e `app/ponto/services/cartorio.py`.

### 6.9. `cartorio.julgar_celula`

**Existe: SIM, parcialmente curado.** A função já deriva `hoje` de `agora`, propaga ambos e preserva o instante no callback. O default ainda permanece. `app/ponto/services/cartorio.py:2406-2426,2437-2444,2460-2465,2491-2494`

**Alcance:** o vigia de hora já injeta instante. `app/ponto/services/vigia_de_hora.py:128,183`. Continuam chamadas sem injeção nos seguintes caminhos:

- Batida e ausência, `app/ponto/signals.py:114,168,180`.
- Chamados, `app/chamados/signals.py:241`.
- Porta da célula, `app/ponto/portas/celula.py:547`.
- Reconciliação, `app/chamados/reconciliador.py:901`.
- Pós-vínculo, `app/colaboradores/services/pos_vinculo.py:80`.
- Cobranças, `app/chamados/services/cobrar_dia.py:41`, `app/ponto/services/furos_sem_cobranca.py:128`.
- Comandos `rejulgar_ausencia_em_folga.py:78` e `curar_residuo_bug115.py:146`, em `app/ponto/management/commands/`.

A medida candidata é `julgar_celula(apply_=False, agora=...)`, comparando vereditos de células nas datas-limite. A garantia integral de ausência de escrita nesse modo [nao verificado]. Deve ser confirmada antes da sonda. O efeito financeiro pode então ser examinado pelo caminho `recalcular_fechamento_mes(somente_leitura=True)`. `app/ponto/services/fechamento.py:648`

**Origem e arquivos:** cartório mais nove chamadores sem injeção identificados, mínimo de 10 arquivos.

**Conclusão da linha CLOCK:** cadastro e aviso são insuficientes para eliminar relógios independentes. A propagação é a cura da classe pela L-128. Nenhum pré-requisito é nomeado na linha `app/docs/BACKLOG.md:3438`. Cruzamento com juízes em obras ainda vivas [nao verificado].

## 7. LASTRO-GUARDA-NO-CADASTRO

### 7.1. Cadastro de tipo ativo sem faixa

**Já faz? SIM, o defeito permanece.**

`gravar_tipo_ausencia` atribui diretamente os campos e salva, ou cria o registro. Aceita `ativo=True` sem consultar `faixa_de`. `app/ponto/services/ausencia.py:1989-2002`

A autoridade já existe. `faixa_de` levanta `TipoSemFaixa` para códigos ausentes do mapa. A criação e a edição de ausências já utilizam `_exigir_faixa`. `app/ponto/precedencia.py:96-109`, `app/ponto/services/ausencia.py:75-81,418,779`

O vigia detecta posteriormente tipos ativos sem faixa, inclusive sem uso. `app/ponto/services/vigia_ausencia.py:135-137,217-221`

**Quanto afeta?** Superusuário ou usuário com `editar_ausencias`, pelos POSTs de criação e edição de tipo. `app/ponto/views_tipos_ausencia.py:19-20,53-96`, `app/ponto/urls.py:85-86`

Consulta de leitura:

- Chamar `vigia_ausencia.contadores` para medir o passivo de tipos ativos. `app/ponto/services/vigia_ausencia.py:78,135-137`


[truncado em 20000 de 26187 caracteres]

## 20/12 05:46 · sessao f7bffc654a7f · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir os casos reais e priorizar as falhas estruturais independentes | onde: CLAUDE.md:233

## Regra de entrada aplicada [nao verificado]

- **L-001 e L-002** determinam cura na origem e leitura pela autoridade única. `app/docs/LEIS.md:59-60`
- **L-003** exige medição pela função real do sistema. `app/docs/LEIS.md:61`
- A ENTRADA-DE-OBRA exige medir colaboradores e dias. Abaixo de dez colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. `CLAUDE.md:233-238`
- Se outra obra estiver unificando o juiz necessário, a cura integra aquela obra. `app/docs/CORTES.md:855`

Os tamanhos indicados abaixo são estimativas de implementação. Os números de colaboradores, dias afetados e dinheiro efetivamente incorreto permanecem **[nao verificado]**.

## 1. LASTRO-SALDO-BORDAS

A autoridade atual é `faixa_de`, que levanta `TipoSemFaixa` para tipo desconhecido. Existe uma função própria de leitura em lote, `recusas_de_faixa(pares)`, para medir o alcance. `app/ponto/precedencia.py:104-110,309-330`

| Borda | Já faz? | Porta e consequência |
|---|---|---|
| 1. Espelho API | Parcialmente curada. O espelho incorpora a recusa em `palavra_dia` e a API copia essa palavra. `app/ponto/services/espelho.py:326-327`, `app/api/views.py:1371-1374,1566-1568` | GET autenticado do colaborador. Cobertura da recusa fora da janela do espelho [nao verificado]. `app/api/views.py:1307-1336` |
| 2. Feriado | Sim, falta tratamento próprio da recusa. `app/chamados/services/feriado_reavaliar.py:24-41` | Evento e comando `reavaliar_ausencias_feriado`. Pode alcançar fechamento de chamado. `app/chamados/services/feriado_reavaliar.py:44-61`, `app/chamados/management/commands/reavaliar_ausencias_feriado.py:38-39` |
| 3. Detector | Sim. `app/ponto/management/commands/detectar_ausencias.py:623-625` | Cron a cada cinco minutos, alcança cobrança. `app/config/crons.py:399` |
| 4. Abriu e não bateu | Sim. `app/ponto/services/abriu_nao_bateu.py:94-124` | Cron de log. `app/config/crons.py:317` |
| 5. Faltas de hoje | Sim. `app/ponto/services/faltas_de_hoje.py:57-65` | Comando homônimo. `app/ponto/management/commands/faltas_de_hoje.py:15-16` |
| 6. Deslogados | Sim. `app/ponto/services/deslogados.py:163-168` | Contador de deslogados. Chamador de produção [nao verificado]. |
| 7. Sem furo | Sim. `app/folha/services/sem_furo.py:16-32` | Contagem de colaboradores sem furo. Consequência na exportação [nao verificado]. |
| 8. Mensageria | Sim, a borda omite a recusa que a grade já conserva. `app/escala/services/semana_do_posto.py:153-160`, `app/api/views_mensageria.py:2136-2154` | API registrada em `app/api/urls.py:56`. |

**Quanto afeta.** Obter os pares colaborador/dia do universo de cada leitor e passar à função `recusas_de_faixa`. Contar pares distintos, colaboradores distintos e competência. Na mensageria, conferir também os buracos com recusa retornados por `grade_do_posto`. `app/ponto/precedencia.py:309-330`, `app/escala/services/semana_do_posto.py:153-160`

**Dinheiro.** As portas de reavaliação e detecção alcançam chamados. O efeito posterior em diária, desconto ou competência exportada é [nao verificado].

**Cabe na origem?** Se forem tipos de ausência cadastrados sem faixa, cabe identificar o cadastro e entregar lista ao DP. Para a recusa já produzida pela autoridade, cabe propagá-la nos leitores. `CLAUDE.md:11-16,176-179`

**Arquivos.** Os sete leitores com lacuna confirmada e seus testes, conforme a medição de cada borda. Espelho API depende da confirmação da lacuna residual. Estimativa de 2 arquivos por borda curada [nao verificado]. [nao verificado]

**Pré-requisito.** Caso real medido, conforme a ENTRADA-DE-OBRA. `CLAUDE.md:233-238`

## 2. LASTRO-SALDO-CARTA-DE-TROCA

**Já faz?** O conflito ainda existe. O diagnóstico de precedência exclui a carta de troca como fato vencedor, enquanto a cobertura de ausência trabalha com o filtro por efeito e expande os períodos incluídos. `app/ponto/precedencia.py:450-454`, `app/ponto/turnos.py:2599-2608,2888-2920`

**Quanto afeta.** A troca tem porta atômica e recalcula a célula. O fechamento possui abonação de ausência paga por cobertura parcial. `app/ponto/portas/celula.py:815,932`, `app/ponto/services/fechamento.py:931`

Medir as cartas existentes chamando `cobertura_ausencia_periodo` para os efeitos folha e cobrança, confrontando com `fatos_do_dia` nos mesmos pares colaborador/dia. Contar divergências por competência. A abonação efetiva em dinheiro e a diária da troca permanecem [nao verificado]. `app/ponto/turnos.py:2888-2920`, `app/ponto/precedencia.py:274-290`

**Cabe na origem?** A divergência está na classificação do efeito da ausência. Uma validação de cadastro só resolveria se a medição identificasse cadastro inválido. `app/ponto/turnos.py:2599-2608`, `CLAUDE.md:176-179`

**Arquivos.** `app/ponto/turnos.py` e teste de contrato de cobertura, com eventual ajuste do consumidor conforme o RED. Estimativa de 2–3 arquivos [nao verificado].

**Pré-requisito.** Caso real medido. `CLAUDE.md:233-238`

## 3. O261-E-F5C-FILA-DO-OPUS

### (1) Silêncio vencido

A pergunta de lei permanece registrada, com duas opções de comportamento. `app/docs/RELATO-ARQUIVO.md:48333`

O juiz da fila admite silêncio vencido, mas o fluxo atual da tarefa exclui determinados resíduos históricos. A existência do defeito no fluxo completo permanece [nao verificado]. `app/chamados/juizes.py:1813-1832,1948-1959`, `app/chamados/services/tarefa_do_dia.py:833-844`

Medir com `censo_alcance` e a tarefa do dia para os chamados com `silenciado_ate <= agora`, contando colaboradores e dias. `app/chamados/services/vigia_fio.py:524`

Saída depende da resposta de lei F5C-1. Arquivos potenciais `juizes.py`, `tarefa_do_dia.py` e teste. Alcance financeiro [nao verificado]. [nao verificado]

### (2) Dono de escala que não descreve o dia

A pergunta F5C-2 está registrada. Os conjuntos de donos hoje têm os mesmos elementos, embora continuem declarados em dois lugares. `app/docs/RELATO-ARQUIVO.md:48334`, `app/chamados/services/vigia_fio.py:150`, `app/ponto/services/pautas_dos_discordantes.py:41`

Medir `censo_alcance` e `dias_na_lista`, confrontando colaboradores e dias fora da lista do admin. `app/chamados/services/vigia_fio.py:524`, `app/escala/services/cadastro_realidade.py:1365`

Pela L-099, cadastro é tratado por seu dono. A decisão de encaminhamento permanece pré-requisito. `app/docs/LEIS.md:124`

Arquivos potenciais `vigia_fio.py`, `pautas_dos_discordantes.py` e teste [nao verificado]. [nao verificado]

### (3) `date.today()` em `_jornada_que_mente`

**Sim.** O uso permanece, agora em `app/escala/services/cadastro_realidade.py:287`. A lista chama essa função em `app/escala/services/cadastro_realidade.py:1040`.

Atinge o universo de cadastro do admin. Medir `dias_na_lista` e `_jornada_que_mente` nos dias julgados, isolando discrepâncias quando a data julgada difere da data civil. Consequência financeira [nao verificado]. `app/escala/services/cadastro_realidade.py:1365,287`

A cura cabe na origem temporal da função, com data de julgamento explícita. Estimativa de 2 arquivos incluindo teste [nao verificado]. [nao verificado]

### (5a) Escritores de `validada_em`

A denúncia documental foi parcialmente superada. O documento atual distingue o escritor do ato de validar dos demais escritores da coluna. `app/docs/JUIZES.md:43-44`

A materialização chama `p.carimbar`. A resposta do colaborador ainda desfaz o carimbo, com trilha. `app/chamados/services/materializacao.py:2240`, `app/chamados/services/disputa_emissao.py:1704-1715,1743-1753`

A violação atual de escritor único permanece [nao verificado]. Medir perguntas materializadas e posteriormente descarmibadas pelo fluxo real, agrupando colaborador e dia do fato. A lei aplicável é o escritor único de estado. `CLAUDE.md:24-26`

Arquivos potenciais `materializacao.py`, `disputa_emissao.py`, teste e registro de autoridade [nao verificado]. [nao verificado]

### (5b) Segunda tabela verbo → dono

**Sim quanto à duplicação.** `ficha.py` tem tradução própria, enquanto `FIO_DO_VERBO` está no juiz dos chamados. `app/colaboradores/services/ficha.py:159-160`, `app/chamados/juizes.py:1894-1910`

Chega à ficha e ao copiloto pela mensageria. `app/colaboradores/services/ficha.py:275-277`, `app/api/views_mensageria.py:1128-1150`

Medir a mesma partição de chamados vivos pela ficha e pelo juiz, contando divergências por colaborador/dia. Divergência funcional e financeira [nao verificado].

Cura potencial em `ficha.py` e teste, sob L-002. `app/docs/LEIS.md:60`

### (5c) Selo de `DONOS_DE_PAUTA`

**Sim.** O teste AST se restringe ao módulo `vigia_fio`, enquanto `DONOS_DE_PAUTA` continua declarado em outro módulo. `app/chamados/tests/test_o261e_f5_alcance.py:324-331`, `app/ponto/services/pautas_dos_discordantes.py:41,157`

Hoje os conjuntos têm os mesmos elementos. A deficiência é de proteção estrutural. `app/chamados/services/vigia_fio.py:150`

Cura em três arquivos, as duas declarações e o teste, condicionada à definição de autoridade da F5C-2 [nao verificado]. [nao verificado]

### (6) Número no drawer do chamado

**A passagem de `fila` à lavra já foi curada.** A publicação serializa a lista e `fora_da_folha` a incorpora ao fio chamado. `app/folha/portas_retencao.py:405-407`, `app/folha/fora_da_folha.py:362`

O drawer usa portas gravadas e rótulos por data. A exibição literal do número permanece [nao verificado]. `app/folha/retrato_folha.py:1178-1205`

Medir `fora_da_folha(com_itens=True, com_motivos_por_dia=True)` e `publicacoes_dos_dias`, agrupando por colaborador/dia e presença de `fila`. `app/folha/portas_retencao.py:358-364`

Possível cura residual em `retrato_folha.py` e teste. Pré-requisito da lavra cumprido. `app/docs/CORTES.md:568`

### (7) Painel versus juiz da porta

A diferença de universos permanece. O juiz exclui silêncio futuro, enquanto a partição preserva chamado com verbo `None`. `app/chamados/juizes.py:1813-1832`, `app/chamados/services/verbos.py:47-52`, `app/chamados/services/painel.py:316-331`

A tarefa também exclui determinados resíduos sem ação exigível. Existe resposta de lei F5C-3 pela lista padrão. Classificar essa diferença como defeito vigente exige conferir o caso com essa resposta. `app/chamados/services/tarefa_do_dia.py:833-844`, `app/docs/RELATO-ARQUIVO.md:48310,48325`

Medir a diferença entre `particionar_verbos(qs_vivos)`, `qs_na_fila` e a porta alcançável, por colaborador/dia. Cura potencial em `painel.py`, `juizes.py` e teste. Efeito financeiro [nao verificado]. [nao verificado]

## 4. LENVIVOS-SOBRAS-ESMERIL

### (2) Teste sem lavra [nao verificado]

**Sim, proteção incompleta.** O teste confirma estado vivo e presença de `CSF_SEM_LAVRA`, sem afirmar explicitamente ausência de retratação nesse cenário. `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134-140`

Atinge a cobertura do selo. Cabe completar a asserção no próprio teste, 1 arquivo. Colaboradores e dias de produção não se aplicam à deficiência do teste. `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134-140`

### (3) `CSF_SEM_LAVRA` sem alarme

**Sim.** O comando contabiliza essa classe, porém `--alarme` verifica apenas outros dois contadores. `app/ponto/management/commands/supra_juiz.py:234,242-249`

Chega aos crons do suprajuiz. `app/config/crons.py:648,651,655`

Medir pelos julgamentos atuais do suprajuiz e pelo predicado `pode_executar_csf`, agrupando os casos sem lavra por colaborador/dia. `app/ponto/supra_juiz.py:647-664,777-788`

Cabe aviso simples no comando, com teste. Estimativa de 2 arquivos [nao verificado]. Dinheiro afetado [nao verificado]. [nao verificado]

### (4) Censo de leitores incompleto

As referências mudaram. `export.py:1147` é atualmente um campo de competência e `:1228` abre comentário relacionado à prontidão. O reconciliador continua consultando perguntas e seu estado vivo. `app/folha/export.py:1147,1228`, `app/chamados/reconciliador.py:829-849`

A identidade exata dos leitores omitidos na revisão citada permanece [nao verificado].

Cabe refazer o inventário de leitores diretos da lavra, 1 arquivo documental estimado [nao verificado].

### (5) Colaborador sem batida pulado

**Sim.** A seleção usa `Exists` de batidas apuráveis antes de consultar grade e lavra. `app/ponto/management/commands/supra_juiz.py:101-126,214-234`

Chega ao comando agendado do suprajuiz. `app/config/crons.py:648,651,655`

Medir colaboradores ativos excluídos pelo `Exists` na janela real, cruzar os chamados vivos pelo `dia_do_fato` e consultar `pode_executar_csf` para cada célula. Contar colaboradores e dias omitidos. `app/ponto/management/commands/supra_juiz.py:81-115,172`, `app/ponto/supra_juiz.py:777-788`

Cabe corrigir a seleção na origem do comando. Estimativa de 2 arquivos incluindo teste [nao verificado]. Impacto monetário [nao verificado]. [nao verificado]

**Pré-requisito da linha.** O anexo condiciona o tratamento ao ESMERIL-V2. Há referência à pausa em `app/docs/CORTES.md:829`. Cumprimento atual [nao verificado].

## 5. ORFAS-FILA-DO-VERIFICADOR

### (1) Ação ausente do seletor de auditoria

**Sim.** A ação `pergunta_reate_na_emissao` é gravada pelo serviço, mas está ausente de `ACOES`. O seletor usa essa lista, embora o GET aceite a ação literal. `app/chamados/services/disputa_emissao.py:507,515`, `app/core/models.py:285-296`, `app/core/views.py:682-706,729-735`

Alcança o perfil `ver_saude_sistema`. Medir `LogAuditoria` com `acao='pergunta_reate_na_emissao'` e `modelo='PerguntaDisputa'`, relacionando o objeto à disputa, colaborador e dia do fato. `app/core/views.py:682-706`

Cabe incluir a ação no catálogo de auditoria. `app/core/models.py` e teste, 2 arquivos estimados. Dinheiro direto [nao verificado].

### (2) Autoria lida antes do savepoint

**Sim.** `evento()` resolve usuário, ator e IP antes de entrar no `transaction.atomic`. A escrita do evento está protegida, mas a avaliação do usuário pode disparar consulta antes desse savepoint. `app/core/observ.py:110-139`

Alcança eventos de requests e comandos. `app/core/observ.py:96-102`

Medir ocorrências reais de erro na avaliação da autoria em transações e identificar os colaboradores/dias do ato original. A ocorrência histórica pede logs ou reprodução controlada e permanece [nao verificado].

Cabe corrigir a fronteira do savepoint em `app/core/observ.py` e teste transacional. Estimativa de 2 arquivos, sob escritor único e trilha. `CLAUDE.md:24-26`

### (3) Concorrência na foto de exceção

**Sim quanto à janela estrutural.** A fotografia de `materializada_em` é tomada antes do atomic do reate. O caminho da exceção publica a fotografia fora dele. `app/chamados/services/disputa_emissao.py:490-511`

A porta principal possui atomic externo. Há outro chamado à geração na fábrica da célula, cuja proteção completa não foi confirmada. `app/chamados/services/disputa_emissao.py:718-720,769-771`, `app/chamados/services/fabrica_da_celula.py:160-176`

Medir eventos de reate com `valor_depois__falhou=True`, associar pergunta, disputa, colaborador e dia e confrontar com a trilha concomitante. Provar a corrida exige demonstrar um produtor real desprotegido. [nao verificado]

Cura potencial em `disputa_emissao.py` e teste concorrente, condicionada à prova do produtor. Consequência financeira [nao verificado]. [nao verificado]

## 6. PREVISTO-FILA-DO-OPUS

### (1) Edição simultânea à primeira exportação ou transferência

**Sim.** O invalidador consulta a guarda antes do UPDATE, com atomic próprio e sem a trava da empresa que protege a entrega. A transferência de colaborador pode mudar sua empresa. `app/ponto/services/fechamento.py:2019-2031,2053,2069-2081`, `app/folha/export.py:599-618`, `app/colaboradores/views.py:1491-1517`

Alcança a exportação e a edição de postos. `app/folha/views.py:155-158`

Medir mensais com `previsto_em` ou `derivado_em` preenchidos, usando `empresas_com_competencia_guardada`, `competencias_do_fato` e `competencia_entregue(..., registro=True)`. Cruzar edição, transferência e primeira entrega por colaborador/dia. `app/ponto/services/fechamento.py:1932-1944,1962-1988`, `app/folha/export.py:668-706`

A cura cabe na fronteira de concorrência da entrega e invalidação. Estimativa de 3–5 arquivos envolvendo fechamento, exportação, transferência e testes. Pré-requisito explícito de caso real medido. `app/docs/CORTES.md:803`

### (2) Aprovar, reabrir e reabrir período exportado

**Sim.** Permanecem caminhos de escrita nessas operações. `app/ponto/services/fechamento.py:1633-1687,1803-1823`

Chegam por POSTs de edição de folha e pela reabertura de período de administração. `app/ponto/views.py:1459-1511,1540-1573`

Medir empresas guardadas pelo juiz da entrega, mensais aprovados/reabertos e `periodo_trancado`. Cruzar os atos efetivamente registrados na auditoria e expandir pela janela de fechamento. `app/ponto/services/fechamento.py:1835,1932-1944`, `app/ponto/views.py:1479-1480,1570-1573`

Cabe aviso ou guarda na origem dos atos, conforme a lei da competência exportada. `app/docs/LEIS.md:161`

Estimativa de 2–3 arquivos, fechamento, porta e teste. Caso real exigido. `app/docs/CORTES.md:803`

### (3) Carimbo preenchido após saída da guarda

**Sim, risco presente.** Os invalidadores pulam o UPDATE durante a guarda. O teste existente prova uma edição posterior à revogação, deixando sem demonstração a limpeza no instante da saída. `app/ponto/services/fechamento.py:2027-2031,2073-2081`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:158-173`

Atinge a prontidão, que lê os carimbos. `app/folha/export.py:1221-1256`

Medir mensais anteriormente guardados, agora livres, com carimbo preenchido, confrontando o gravado com a `grade_do_fechamento`. `app/folha/export.py:1271-1277`

Cabe lista de reconciliação ao DP após medição. Eventual invalidação na saída da guarda toca fechamento, exportação e teste, 2–3 arquivos estimados. A própria saída da guarda tem condicionante. `app/ponto/services/fechamento.py:37-44`

### (4) Mutante do UPDATE fora do savepoint

**Código atual protegido. Lacuna do teste presente.** O UPDATE está dentro do atomic. O teste de erro do UPDATE existente cobre `derivado_em`, enquanto o teste correspondente de `previsto_em` exercita outra falha. `app/ponto/services/fechamento.py:2026-2031`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:229-266,287-305`

Cabe completar o teste adversarial, 1 arquivo. Sem impacto direto em produção pelo defeito do mutante. `CLAUDE.md:22-23` [nao verificado]

### (5) Custo em lote sem medida

Existe instrumento de medição em modo leitura para universo da competência e invalidação da frota. Resultado efetivamente medido [nao verificado]. `app/scripts/medir_custo_frota_razao.py:18-64`

Medir tamanho do universo, tempo total e tempo por colaborador, discriminando competência. Zero arquivos para medir com o instrumento existente. `app/scripts/medir_custo_frota_razao.py:52-64`

### (6) Pergunta repetida

**Sim.** A porta pergunta pela guarda e o invalidador volta a perguntar. Há diferença entre a empresa da instância e a FK atual consultada pelo fechamento. `app/ponto/portas/celula.py:118-132`, `app/ponto/services/fechamento.py:1884-1886,2073`

Medir divergência e custo pela modalidade de leitura de `invalidar_mensal_da_frota` e `invalidar_fechamento`, por colaborador/dia. `app/ponto/services/fechamento.py:2053-2081`

Cabe manter a pergunta na autoridade, com ajuste em `celula.py` e teste. Estimativa de 2 arquivos. Falso descarte e dinheiro errado [nao verificado]. [nao verificado]

### (7) Teste com PK fixo [nao verificado]

**Sim.** A fixture fixa `pk=612`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:44-46`

Cabe corrigir no teste, 1 arquivo. Alcance restrito à fixture. [nao verificado]

### (8) Comentário velho

**Sim.** O comentário sobre o significado do snapshot preenchido não reflete a preservação dos carimbos durante a guarda. `app/folha/export.py:1216-1225`, `app/ponto/services/fechamento.py:2019-2031`

Cabe atualizar o comentário na origem, 1 arquiv

[truncado em 20000 de 29648 caracteres]

## 20/12 05:45 · sessao b3ee2e911a8c · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir duplicidade de push e divergencias do BO antes de abrir obra | onde: app/ponto/views.py:2695-2701, app/folha/retrato_folha.py:580-608

## Critério de entrada

A ENTRADA-DE-OBRA exige defeito existente, alcance medido e impossibilidade de resolver por cadastro ou aviso simples. Abaixo de 10 colaboradores, sem dinheiro errado exportado, o destino é cadastro ou lista ao DP. A medição deve chamar a autoridade real. (`CLAUDE.md:233-238`, `app/docs/LEIS.md:59-61`)

Os tamanhos de cura abaixo são estimativas dos arquivos de produção e dos selos pertinentes. O alcance efetivo sem medição fornecida está [nao verificado].

## 1. A4-PUSH-FILA-DO-VERIF-PB2 [nao verificado]

**1.1. Reenvio de ausência rejeitada pela API — SIM.**

- **Já faz?** O serviço reabre a ausência e devolve `_criada=False`, `_reaberta=True`. A API retorna `ja_recebido` quando `_criada=False`, antes de abrir o chamado do DP. (`app/ponto/services/ausencia.py:1550-1558`, `app/api/views.py:1819-1827`)
- **Alcance.** Colaborador autenticado pela API de ausência. Contar registros de auditoria de transição rejeitada para espera, cruzar com `ChamadoColaborador` pelo `ausencia_id` e contar colaboradores e dias distintos usando `dias_da_ausencia`. O dado fornecido de 20/12 informa zero reaberturas e zero colaboradores. Alteração monetária posterior [nao verificado]. (`app/api/urls.py:82`, `app/api/views.py:1656-1661`, `app/ponto/services/ausencia.py:965-985,1176-1185`, `app/ponto/turnos.py:2922-2938`, `linhas.md:1`)
- **Origem e cura.** Fazer a porta API encaminhar também a reabertura pelo serviço canônico. Dois arquivos estimados, `api/views.py` e selo. Pela medição fornecida, **não admite obra agora**. (`app/api/views.py:1819-1827`, `CLAUDE.md:233-238`)

**1.2. Dois pushes na PWA — SIM.** [nao verificado]

- **Já faz?** A abertura do chamado já dispara push quando criado. A view chama a abertura e depois dispara outro push. (`app/ponto/services/ausencia.py:986-989`, `app/ponto/views.py:2695-2701`)
- **Alcance.** Colaborador vinculado autenticado na PWA. Consultar ausências e chamados efetivamente criados pela chave da ausência, contar pessoas e dias por `dias_da_ausencia`. Quantidade de notificações efetivamente entregues [nao verificado]. A duplicidade está na notificação, sem escrita financeira nesse trecho. (`app/ponto/views.py:2615-2623`, `app/ponto/urls.py:66`, `app/ponto/turnos.py:2922-2938`)
- **Origem e cura.** Retirar o segundo disparo da view. Dois arquivos, `ponto/views.py` e `test_push_diz_a_espera.py`. L-001 e L-002. Pré-requisito nomeado [nao verificado]. (`app/docs/LEIS.md:59-60`)

**1.3. Textos de espera escritos à mão — SIM.**

- **Já faz?** A view mantém frases próprias e a materialização escreve `Aguarda aprovacao do DP.` mesmo obtendo o estado inicial pelo juiz. Existe o mapa canônico `ESPERA`. (`app/ponto/views.py:2704-2706,2741-2744`, `app/chamados/services/materializacao.py:1087-1095`, `app/ponto/services/dia_decidido.py:146-149`)
- **Alcance.** Reversão de ausência pelo DP com permissão `editar_ausencias` e materialização da pergunta de declaração de falta. Medir as ausências alcançadas por essas transições, agrupando pelo estado e dias retornados por `dias_da_ausencia`. Efeito financeiro causado pela frase [nao verificado]. (`app/ponto/views.py:2730-2735`, `app/chamados/services/materializacao.py:1064-1081,1882`, `app/ponto/turnos.py:2922-2938`)
- **Origem e cura.** Consumir `ESPERA` a partir do estado real. Dois arquivos de produção e um selo, eventualmente o compositor compartilhado. L-002. (`app/docs/LEIS.md:60`)

**1.4. Link Histórico perde formulário — SIM no caminho de navegação.**

- **Já faz?** O formulário está dentro do painel e o link navega para outra página. O retorno conduz à lista, sem identificação do painel anterior. Perda observada em clique real [nao verificado]. (`app/templates/ponto/partials/painel_ausencia.html:148-174,258`, `app/templates/ponto/historico_atestados.html:52`)
- **Alcance.** DP com acesso ao painel e permissão `ver_ausencias`. Medir os colaboradores e dias da população devolvida por `_historico_do_colab` e `linha_do_tempo`. Número de edições abandonadas [nao verificado]. (`app/ponto/views.py:2009-2037,3003-3018`, `app/ponto/services/dia_decidido.py:625-656`)
- **Origem e cura.** Preservar o formulário ao abrir o histórico. Um template e selo de navegação. (`app/templates/ponto/partials/painel_ausencia.html:258`)

**1.5. Selo não morde cópia de ESPERA — SIM.**

- **Já faz?** O selo de push verifica frases literais e idempotência, sem alterar o mapa `ESPERA`. Outro teste da família já demonstra a técnica de alterar o mapa. (`app/ponto/tests/test_push_diz_a_espera.py:21-71`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:131-142`)
- **Alcance.** Cobertura de regressão dos emissores de push. Colaboradores efetivamente prejudicados pela insuficiência do selo [nao verificado]. [nao verificado]
- **Origem e cura.** Um arquivo de teste, alterando o mapa durante a prova. Pode integrar a cura dos itens 1.2 e 1.3. L-070. (`app/docs/LEIS.md:99`)

## 2. A4-HISTORICO-FILA-DO-OPUS

**2.1. Espera manual que afirma existir anexo — SIM.**

A numeração mudou. O trecho correspondente está na reversão da rejeição, que compõe a frase manualmente e afirma a existência do documento. A porta, a consulta de alcance e a cura são as mesmas do item 1.3. A frase deve ler o estado e a situação efetiva do documento. (`app/ponto/views.py:2730-2744`, `app/ponto/services/dia_decidido.py:146-149`)

**2.2. Espera escrita no template — SIM.**

- O ramo do painel escreve literalmente `Aguardando o documento`. A porta AJAX exige `ver_ausencias`, com ação condicionada a `editar_ausencias` e `somente_decisao`. (`app/templates/ponto/partials/painel_ausencia.html:341`, `app/ponto/views.py:2075-2097`)
- Medir os colaboradores e dias retornados pelo painel nesse ramo, usando a linha do tempo e o estado real. Efeito financeiro [nao verificado]. (`app/ponto/services/dia_decidido.py:625-656`)
- Cura em `ponto/views.py`, `painel_ausencia.html` e selo, fornecendo ao template a palavra da autoridade. L-002. (`app/docs/LEIS.md:60`)

**2.3. Nome encurtado de licença — SIM.**

- Maternidade e paternidade recebem ambas o rótulo `Licença`. `rotulo_curto` privilegia o catálogo, e o juiz da palavra o consome. (`app/ponto/catalogo/ausencias.py:135-136,161-175`, `app/ponto/services/dia_decidido.py:249-251`)
- Medir os colaboradores e dias desses dois tipos através de `linha_do_tempo` e `rotulo_curto`. O trecho altera apresentação. Efeito financeiro [nao verificado]. (`app/ponto/services/dia_decidido.py:625-656`)
- Cura no catálogo, com ajuste do teste correspondente. Dois arquivos estimados. L-001 e L-002. (`app/docs/LEIS.md:59-60`)

**2.4. Emoji no histórico de atestados — SIM.**

O símbolo aparece quando `alerta_15dias` é verdadeiro. Medir pela seleção de atestados aprovados e pelo cálculo existente de `empresa_paga >= 15`, que utiliza `dias_da_ausencia`. A remoção do emoji exige um template e afeta apresentação. (`app/templates/ponto/historico_atestados.html:12`, `app/ponto/views.py:3012-3018,3045-3065`)

**2.5. Docstring antiga — SIM.**

A docstring descreve o ramo literal anterior. O teste atual verifica a palavra composta pelo juiz. Cura documental em um arquivo. Alcance sobre colaboradores e dinheiro [nao verificado]. (`app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:4-11,36-47`, `app/ponto/services/dia_decidido.py:146-149,674`)

O agrupamento dessas duas linhas A4 consta no anexo. Dependência obrigatória adicional [nao verificado]. (`linhas.md:1-2`)

## 3. BO-ROTULO-FILA-DO-LAUDO-J1

As portas comuns são a lista Cadastro × Realidade, acessível ao perfil `ver_escala`, e a gaveta do colaborador, com `ver_cadastro` e `ver_folha`. A lista também alimenta o vigia. (`app/escala/urls.py:14`, `app/escala/views.py:23,746-766`, `app/colaboradores/urls.py:48`, `app/colaboradores/views.py:981-991,1081-1094`, `app/chamados/services/vigia_fio.py:185-208`)

**3.1. `ec_id` sem leitor — SIM.**

- É produzido por `_vinculos`, mas as ações datadas buscam `ec_do_dia`. Leitor do `ec_id` nesse caminho [nao verificado]. (`app/escala/services/cadastro_realidade.py:873-885,928,1155`)
- Medir os vínculos devolvidos por `_vinculos` e os pares colaborador/dia que chegam à lista com esse campo. Consequência funcional ou financeira direta [nao verificado].
- Cura de limpeza em `cadastro_realidade.py`, um arquivo. L-111 fundamenta a retirada do componente sem leitor. (`app/docs/LEIS.md:139`)

**3.2. `medido_ate` inválido derruba lista — SIM, possibilidade demonstrada no código.**

- O leitor converte a data diretamente por `date.fromisoformat`. O produtor normal grava ISO, e o leitor da lavra aceita o dicionário. Existe teste que espera `ValueError` diante de entrada inválida. (`app/escala/services/cadastro_realidade.py:671-673,1106-1107,1136-1138`, `app/escala/services/esmeril_espelho.py:268-279,405-424`, `app/folha/tests/test_dono_cadastral_do_dia.py:520-554`)
- Pode atingir lista, PDF e vigia, inclusive sua execução por cron. Produtor inválido pelas portas de produção [nao verificado]. Medir com `ler_lavra()` e `avisos_cadastrais_da_linha()`, registrando quais lavras falham e a população de colaboradores/dias correspondente. (`app/escala/views.py:746-766`, `app/chamados/services/vigia_fio.py:185-208`, `app/config/crons.py:1861`)
- Cabe na origem. Validar o aviso na fronteira da lavra e tratar explicitamente a ausência de medida no leitor, revendo o contrato do selo. Dois a três arquivos. (`CLAUDE.md:175-178`, `app/escala/services/cadastro_realidade.py:1136-1138`)

**3.3. Rótulo por data somente em linha com aviso cadastral — SIM.**

- As funções retornam cedo quando não há aviso cadastral. Resumo e gaveta dependem dessa condição para compor os rótulos datados. (`app/folha/retrato_folha.py:580-608,1121-1127,1192-1205`)
- Medir `RetratoFolha.linhas` com tarefas datadas e `avisos_cadastrais_da_linha()` vazio, consultando `_rotulos_dos_dias_publicados`, `portas_e_dias_da_linha` e `o_que_fazer`. Contar pares distintos colaborador/dia. As funções examinadas são leitoras. Dano financeiro [nao verificado].
- Cura na composição do retrato, um a dois arquivos, incluindo selo. L-002. (`app/docs/LEIS.md:60`)

**3.4. C11 ou C14 ao lado de A11 no mesmo dia — SIM.**

- `um_dono_por_dia` conserva etiquetas do mesmo dono. C11 permanece; C14 e A11 têm condições específicas de remoção. O oráculo pode devolver CADASTRO tanto para folga indefinida quanto para ausência de vínculo. (`app/escala/services/cadastro_realidade.py:1314-1325,1342-1347`, `app/ponto/management/commands/e6_oraculo.py:98-99`)
- Medir por `lista()`, agrupando A11 com C11/C14 por colaborador/data e confrontando `dias_na_lista`, que resolve o dono publicado. Separar os casos com vínculo atual dos sem vínculo. (`app/escala/services/cadastro_realidade.py:1205-1215,1380-1387`)
- Cura no serviço da lista e seu selo. Um a dois arquivos. A necessidade de suprimir toda coexistência de causas distintas [nao verificado]. L-040 exige lista única e L-099 separa dado de estrutura. (`app/docs/LEIS.md:90,124`)

**3.5. Lavra antiga mostra agregada e datada juntas — SIM, comportamento deliberado.**

O agregado só é suprimido quando existem metadados suficientes para identificar vínculo e mês medido. O teste exige conservar ambos quando esses metadados são desconhecidos. (`app/escala/services/cadastro_realidade.py:1134-1138,1220-1232`, `app/folha/tests/test_dono_cadastral_do_dia.py:520-554`)

Medir pela `lista()`, encontrando assinaturas A11 agregadas e datadas da mesma população. Cabe um aviso simples de medida desconhecida. Alterar a supressão exige rever o contrato do leitor e o selo, dois arquivos. (`CLAUDE.md:175-178`)

**3.6. Retrato gravado só muda na próxima lavra — SIM, por desenho.**

O comando `lavrar_retrato_folha --apply` grava a fotografia. A gaveta lê o retrato gravado da empresa e competência. Há execução por cron. (`app/folha/management/commands/lavrar_retrato_folha.py:43-79`, `app/config/crons.py:1774`, `app/colaboradores/views.py:1081-1094`)

Medir divergências entre avisos gravados e `avisos_cadastrais_da_linha()` confrontados com o cadastro vigente. O efeito monetário dessa defasagem [nao verificado]. Um aviso de data da fotografia cabe na origem da apresentação. Relavra dirigida envolveria dois a três arquivos e precisa preservar a competência exportada pela L-092. (`app/docs/LEIS.md:127`, `app/folha/retrato_folha.py:1121-1127`)

**3.7. Folga cadastrada sai da lista imediatamente e da gaveta na próxima lavra — SIM.**

- A lista revalida `defeito_folga_nao_definida` do vínculo. A gaveta conserva o aviso gravado no retrato. (`app/escala/services/cadastro_realidade.py:675-694`, `app/escala/models.py:1388-1397`, `app/folha/retrato_folha.py:1121-1127`)
- A porta Plano de Folgas permite o cadastro e sua conclusão chega à competência e ao recálculo, passando pelo juiz de exportação. O atraso do rótulo em si afetar o dinheiro [nao verificado]. (`app/escala/views_plano_folgas.py:132-176`, `app/escala/folgas.py:794-839`)
- Medir avisos gravados cujo vínculo já responde falso a `defeito_folga_nao_definida`, utilizando `vinculos_dos_dias`, `lista()` e `portas_e_dias_da_linha`. Separar competências abertas e entregues.
- O cadastro já dispõe da correção da folga. Para a defasagem, cabe primeiro aviso de frescor; eventual relavra dirigida tocaria `escala/folgas.py`, `lavrar_retrato_folha.py` e `retrato_folha.py`. L-092. (`app/docs/LEIS.md:127`)

Nenhum pré-requisito de outra obra foi nomeado na linha BO. Os itens 3.6 e 3.7 compartilham a decisão sobre atualização do retrato. (`linhas.md:3`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`)

## 4. PORTA-DE-[nome]-LE-A-TRANCA

**SIM.**

- **Já faz?** A porta `PerguntaDisputa.abrir` entra em contrato atômico, resolve o dia, procura pergunta existente e pode criar outra sem perguntar previamente a C20. O juiz `dia_da_pergunta_trancado` já aceita o par colaborador/dia, inclusive no acervo. (`app/chamados/models.py:3424-3440,3467-3473,3497-3505,3534-3583,3673-3687`, `app/chamados/juizes.py:1092-1114,1197-1218`)
- **Portas diretas.** Emissores de disputa e declaração por texto, fábrica de perguntas da célula, triagem de batida e API. (`app/chamados/services/disputa_emissao.py:471,938`, `app/chamados/services/declaracao_texto.py:403,709`, `app/chamados/services/fabrica_da_celula.py:160-176`, `app/ponto/services/triagem_batida.py:747`, `app/api/views.py:757`)
- **Alcance.** O dado fornecido registra 58 casos distribuídos em três colaboradores. Dias distintos e quantos nasceram depois do instante efetivo da tranca [nao verificado]. (`linhas.md:4`)
- **Consulta.** Selecionar perguntas datadas, excluindo conversa. Resolver cada dia pelo juiz e consultar `dias_trancados`/C20 com `acervo=True`. Cruzar a emissão auditada `pergunta_emitida` com o instante da tranca. Contar colaboradores e pares colaborador/dia distintos. A inserção é uma pergunta; consequência posterior no dinheiro e na exportada [nao verificado]. (`app/chamados/juizes.py:1113-1126,1197-1208`, `app/chamados/models.py:3443-3452,3691-3696`)
- **Origem e arquivos.** Perguntar a C20 dentro da porta atômica, antes do nascimento datado, preservando o contrato próprio de conversa. Estimativa inicial de `chamados/models.py` e selo, sujeita ao censo. L-051 preserva o passivo histórico. (`app/docs/LEIS.md:94`, `app/docs/CORTES.md:578`)
- **Pré-requisito.** Censo dos emissores pelo Codex, expressamente nomeado. A linha determina que a construção aguarde. (`linhas.md:4`)

## 5. JUIZ-NOVO-SEM-FRASE-NO-CORTES

**NÃO. Curado nesta árvore.**

As dez entradas estão na fonte `CORTES.json`, incluindo `esta_desligado`, `tem_gps`, `tarefa_do_dia`, `motivo_do_veto` e `porta_alcancavel_do_dia`. O Markdown gerado contém as respectivas frases. (`app/docs/CORTES.json:1729-1792`, `app/docs/CORTES.md:571-580,588`)

A comparação somente leitura do registro com a base do selo encontrou:

- 87 autoridades registradas.
- 33 posteriores à base.
- Zero posteriores sem a frase exigida.

A comparação segue o critério de `bin/tests/test_juiz_novo_tem_corte.sh:27-45`. O selo completo pode escrever arquivos temporários, motivo pelo qual sua execução integral permanece [nao verificado]. (`bin/tests/test_juiz_novo_tem_corte.sh:47-60`)

**Alcance:** portão de registro de autoridades, cuja unidade é juiz registrado. Não há contagem financeira pertinente a este achado. A lei que resolve é L-011. Cura adicional de zero arquivos. (`app/docs/LEIS.md:69`, `CLAUDE.md:70-72`)

## 6. CORTES-RECEBIDO-FORA-DA-PAUSA

**NÃO. Curado nesta árvore.**

Conferi os treze registros marcados com a atualização de 15/11 e confirmei os estados:

- Seis `no ar`.
- Seis `construindo`.
- Um `registrado`.

(`app/docs/CORTES.json:902,909,916,923,1021,1028,1056,1063,1070,1091,1098,1154,1161`)

A consulta somente leitura às funções reais `sem_fatia()` e `atrasados()` devolveu zero cortes sem fatia, 12 atrasados e zero atrasados fora de `COBRE`. (`bin/gerar_cortes.py:60-71,143-151`, `cortes.alarme.pausado:5`)

A pausa antiga ainda declara sua condição de saída. Sua situação efetiva em produção [nao verificado]. (`cortes.alarme.pausado:1-5`)

**Alcance:** alarme e Pauta de sistema. O selo confronta atrasos com a cobertura da pausa. A unidade de contagem é corte. As leis pertinentes são L-060, L-062 e L-079. Zero arquivos necessários para corrigir os treze casos originais. (`bin/tests/test_cortes_registrados.sh:34-68`, `app/docs/LEIS.md:96,98,108`)

O selo completo aponta para a árvore viva por caminho absoluto; a conferência acima utilizou a cópia. (`bin/tests/test_cortes_registrados.sh:11,24,35`)

## 7. DIAPAGO-ABONADOS-ACEITA-NULO

**SIM.**

- **Já faz?** `minutos_abonados` é `FloatField(default=0.0)`. O escritor inicializa os minutos em zero e há coerção do insumo de abono com `float(m or 0)`. (`app/ponto/models.py:354`, `app/ponto/services/dia_pago.py:191-195,319-323`)
- **Alcance.** O fechamento mensal consulta `por_dia_da_grade` e lavra DiaPago. Há também comando de lavra retroativa e porta de recálculo autenticada. O export consome abono do mensal. O dado de 17/12 informa uma pessoa, cinco dias com zero sem ata e zero leitor somando. Dano monetário ou TXT incorreto por causa desses zeros [nao verificado]. (`app/ponto/services/fechamento.py:1333-1337,1461-1474`, `app/ponto/management/commands/lavrar_dias_pagos.py:108`, `app/ponto/views.py:1251-1252,1278`, `app/folha/export.py:1254`, `linhas.md:7`)
- **Consulta.** Selecionar `DiaPago` diário, versão motor, com `minutos_abonados=0`, confrontando cada par colaborador/data com `grade_da_celula` e `por_dia_da_grade` para identificar ausência de ata ou célula. Contar colaboradores e dias distintos. Censar consumidores de `soma_da_competencia`, incluindo o contador da porta de exportação. (`app/escala/services/leitor_celula.py:514-526,547-557`, `app/ponto/services/dia_pago.py:421-437,583-602`, `app/folha/porta_export.py:441-456,514-530`)
- **Origem e arquivos.** É contrato de esquema e escritor. `ponto/models.py`, migration, `ponto/services/dia_pago.py`, selo e leitores censados. Pelo menos quatro arquivos. Deve distinguir ausência de ata de zero decidido e preservar a exportada pela L-092. (`app/docs/LEIS.md:127`)
- **Pré-requisito.** `JUSTIFICATIVA-PAGA-O-PERIODO`, explicitamente nomeado, antes da mudança do campo. (`linhas.md:7`, `app/docs/CORTES.md:629`)

## Quadro final

| Linha e item | Existe hoje | Alcance a medir | Tamanho da cura em arquivos | Pré-requisito |
|---|---|---|---:|---|
| A4-PUSH 1. API | Sim | Zero colabs no dado. Reaberturas/dias (`api/views.py:1819`) | 2 | Entrada de obra não satisfeita |
| A4-PUSH 2. Push duplo | Sim | Ausências com chamado criado (`ponto/views.py:2695`) | 2 | — |
| A4-PUSH 3. Frases | Sim | Ausências/Perguntas por estado (`materializacao.py:1095`) | 3–4 | — | [nao verificado]
| A4-PUSH 4. Histórico | Sim | Painéis com histórico (`ponto/views.py:2037`) | 2 | — |


[truncado em 20000 de 23233 caracteres]

## 20/12 05:45 · sessao bcf6ca0f5daa · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: redesenhar | proximo: medir impacto e encaixar a cura nas autoridades existentes antes de abrir construtor | onde: app/docs/CORTES.md:744

## 1. Julgamento dos cinco bloqueios

O laço disparou corretamente. Os dois laudos registram cinco bloqueios e apontam para `app/ponto/services/veredito_celula.py:349`. A condição da PARADA 3 está satisfeita. `CLAUDE.md:212-219`.

A árvore disponível contém a base anterior ao diff. A função `veredito_celula` ainda começa na linha 349 e recusa a folga. As referências à candidata abaixo correspondem às alterações apresentadas em x_3 e examinadas em x_2. A identidade Git da cópia está [nao verificado]. `app/ponto/services/veredito_celula.py:349,400-401`.

### B1 — Inversão da ordem das travas

**BLOQUEIA.**

- **Na candidata:** existe. A nova aquisição de Empresa antecede Colaborador em todo `trabalhou`, inclusive nos dias de trabalho.
- **Na main:** a declaração de folga já pode adquirir Colaborador → Empresa. A classe de inversão também preexiste contra a revisão de pares. O ciclo específico envolvendo o Resolver nasce do diff.

`app/ponto/services/veredito_celula.py:367` (base), `app/ponto/services/veredito_celula.py:421-425` (candidata), `app/ponto/services/par_relampago_na_lista.py:184-186`.

O produtor de produção está demonstrado pela cadeia:

1. A validação aceita a declaração sob trava do colaborador. `app/chamados/services/validacao.py:589-597,800`.
2. A declaração chama `lancar_folga`. `app/ponto/services/declarar_dia.py:179-194`.
3. A porta relavra as células. `app/escala/folgas.py:306-311,349-360`.
4. Havendo cobrança viva no intervalo, a regeneração tenta adquirir Empresa. `app/ponto/portas/celula.py:270-280`.

A candidata acrescenta um participante ao ciclo de espera e altera a concorrência do dia de trabalho expressamente preservado pelo pedido. Enquadra-se em regressão criada pela volta e bug provado no caminho da fatia. `CLAUDE.md:163-167`, `app/docs/BACKLOG.md:1159`.

Deadlock efetivamente ocorrido em produção [nao verificado].

### B2 — Aprovação e trancamento concorrentes

**BLOQUEIA.**

- **Na candidata:** existe. F6 pode responder aberto, outra transação aprovar a competência e o flip escrever depois.
- **Na main:** a janela concorrente já existe no Resolver de trabalho. A candidata estende o caminho à folga.

`app/ponto/services/flip_batida.py:41-54` (base), `app/ponto/services/veredito_celula.py:478-488` (base), `app/ponto/services/veredito_celula.py:373-393` (candidata).

Os produtores são as portas HTTP de aprovação individual, aprovação em lote e trancamento. Seus escritores carecem da coordenação pelas travas que protegem o novo ato. `app/ponto/views.py:1388-1393,1484-1535`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`.

O fechamento em modo somente leitura também deixa de adquirir as travas condicionadas à escrita. `app/ponto/services/fechamento.py:1105-1139,2178-2187`.

É bug no caminho da nova escrita. A origem anterior do defeito não o torna saldo elegível para fila quando a candidata passa a depender dele. `CLAUDE.md:20-25,163-169`.

Dinheiro efetivamente alterado por essa corrida [nao verificado].

### B3 — FolgaDia e célula editada dão respostas diferentes

**BLOQUEIA.**

- **Na candidata:** existe. O calendário acrescenta o veto `celula.trabalha=True`, enquanto o clique obedece ao `tipo_dia` da grade.
- **Na main:** a divergência entre a foto de folga e a célula já pode existir. A promessa contraditória acompanhada da nova correção de batidas nasce do diff.

`app/escala/utils.py:1244-1253,1992`, `app/colaboradores/services/calendario.py:795-801` (candidata), `app/ponto/services/veredito_celula.py:461-469` (candidata).

Há produtor real. A porta de lançamento cria `FolgaDia`. A edição posterior do feriado escreve `CelulaDia.trabalha=True`, preservando a possibilidade de aplicação do overlay. `app/escala/folgas.py:350-360`, `app/ponto/views.py:3647-3658`, `app/ponto/portas/celula.py:736-756`.

A lei da célula soberana e a autoridade da folga lançada precisam ser respeitadas conjuntamente. O veto exclusivo da tela cria uma segunda resposta e deixa de cumprir a promessa da ação. `app/docs/LEIS.md:60,71,124`, `app/docs/CORTES.md:575`.

Enquadra-se em regressão e descumprimento da entrega obrigatória. `CLAUDE.md:163-166`, `app/docs/BACKLOG.md:1159`.

Incidência da combinação em produção [nao verificado].

### B4 — Paridade calculada sobre universos diferentes

**BLOQUEIA.**

- **Na candidata:** existe. O calendário conta as batidas dos turnos apresentados. O Resolver conta também as apuráveis sem reclamante, atribuídas pelo mapa ao dia civil.
- **Na main:** os dois universos já existem para finalidades distintas. A utilização deles para responder à mesma pergunta de paridade nasce do diff.

`app/colaboradores/services/calendario.py:357-361,437-440,737` (base), `app/ponto/turnos.py:3027-3054,3105-3113`, `app/colaboradores/services/calendario.py:797-801` (candidata), `app/ponto/services/veredito_celula.py:358-367` (candidata).

O contraexemplo das três batidas é produzível pelas portas existentes. Há materialização manual de intervalo, retração administrativa e lançamento de folga. O pareador pode deixar o intervalo sem reclamante e produzir as duas saídas órfãs. `app/ponto/services/veredito_celula.py:448,490-491`, `app/ponto/views.py:3450-3457`, `app/escala/folgas.py:399`, `app/ponto/turnos.py:1378-1383,1501-1502`.

A recusa do ímpar está correta isoladamente. A oferta fundada em outra contagem é a regressão. A autoridade apurável e o mapa por PK já existem. `app/docs/LEIS.md:60,76,124`, `CLAUDE.md:163-166`.

Ocorrência do conjunto exato em produção [nao verificado].

### B5 — Promessa do lote

**BLOQUEIA.**

- **Na candidata:** existe. O checkbox acompanha a ampliação da oferta e a barra continua prometendo trabalho no horário da escala.
- **Na main:** a barra e os checkboxes já existem. Uma folga alcançada pelo Resolver era recusada no `trabalhou`. O sucesso mediante inversão de tipos sob a promessa antiga nasce do diff.

`app/templates/colaboradores/partials/_calendario_grade.html:155-158`, `app/templates/ponto/partials/_veredito_lote_barra.html:10`, `app/ponto/services/veredito_celula.py:400-401` (base), `app/ponto/services/veredito_celula.py:461-474` (candidata).

O produtor é o próprio POST coletivo, que chama o serviço por data. Um lote misto pode materializar marcos no trabalho e inverter tipos na folga. `app/ponto/views.py:3564-3572`.

É regressão da promessa e consequência direta da ampliação do universo selecionável. `CLAUDE.md:163-166`, `app/docs/LEIS.md:60,124`.

Uso desse lote misto em produção [nao verificado].

**Placar do julgamento: cinco bloqueios mantidos.** Nenhum depende exclusivamente de fixture artificial sem produtor de produção. A eventual ausência de ocorrências observadas não elimina os contraexemplos pelo critério escrito do PRINCÍPIO. `CLAUDE.md:163-169`.

## 2. Pedido original versus crescimento do diff

O contrato original está reproduzido em `app/docs/BACKLOG.md:1159`. O aval também explicita proteção das batidas retratadas e intocáveis, RED e idempotência em `app/docs/PROMPTS.md:1666`.

### Partes exigidas pela encomenda

| Parte da candidata | Fundamento |
|---|---|
| Ramo de folga no `trabalhou`, alternância E,S,E,S e recusa explicada do ímpar | PRONTO original. `app/ponto/services/veredito_celula.py:349-371,461-474` (candidata). |
| Uso de `flip_tipo`, autor e motivo determinados | Escritor único e trilha. `app/docs/BACKLOG.md:1159`, `app/docs/LEIS.md:65`. |
| Preservação das PKs e horários, exclusão das retratadas e proteção das inversões intocáveis | Aval original e universo apurável. `app/docs/PROMPTS.md:1666`, `app/docs/LEIS.md:76`. |
| Lavratura pelo fio existente, inclusive quando já existem tipos em ordem | Veredito administrativo pedido. `app/ponto/services/veredito_celula.py:598-605` (candidata). |
| Ampliação da oferta pelo juiz existente e texto avulso correspondente | `app/docs/BACKLOG.md:1159`, `app/colaboradores/services/calendario.py:96-108` (candidata). |
| RED, controle do dia de trabalho e idempotência | `app/docs/PROMPTS.md:1666`, `CLAUDE.md:22-23`, `app/docs/LEIS.md:138`. |

A extração de `tipos_fora_da_ordem` compartilha uma operação determinada pelo pedido. É compatível com o escritor único e evita duas implementações da alternância. `app/ponto/services/flip_batida.py:10-12` (candidata), `app/docs/LEIS.md:60,65`.

### Partes acrescentadas para responder aos laudos

| Ampliação | Origem e lei aplicável |
|---|---|
| C20 e K6 nas datas do turno e civis, extração de `dias_da_competencia` | B1 de x_1. Proteção da competência e derivação única. L-026, L-085 e PRINCÍPIO. `app/docs/LEIS.md:77,119`, `CLAUDE.md:163-164`. |
| Empresa → Colaborador e releitura da empresa | B2 de x_1. A lei exige consistência do ato e proteção da exportada. A implementação concreta deve obedecer à ordem global existente. `app/folha/export.py:599-665`, `CLAUDE.md:163-174`. |
| Mapa ampliado D−1 a D+1 e comparação integral após os flips | B3 de x_1. Protege atribuição ao dia e coerência. L-085 e L-099. `app/docs/LEIS.md:119,124`. |
| Captura de `tipo_dia` da grade e veto sobre `celula.trabalha` | B4 de x_1. A promessa uniforme é exigida por L-002. O veto adicional específico não decorre da lei e introduz B3 de x_2. `app/docs/LEIS.md:60,71`. |
| Guarda explícita de vínculo histórico válido | B5 de x_1. Protege a jurisdição do ato pela autoridade existente do vínculo. `app/escala/alimentacao.py:280-297,332-342`, `CLAUDE.md:33-36`. |
| Geração de célula, rollback e recompute | Infraestrutura para assegurar a lavratura da própria entrega. A necessidade da integridade decorre da L-007 e L-099. `app/docs/LEIS.md:65,124`. |
| Dublês, registro da medida e catraca de data civil | Consequências das extrações e importações. A lei exige selos que mordem e censo proporcional. `CLAUDE.md:22-23,171-174`, `app/core/tests/test_medida_turno_do_par.py:213,271` (candidata). |

A aquisição de Empresa para **todo** `trabalhou` ultrapassa a fronteira da folga. O pedido preserva expressamente o dia de trabalho. `app/ponto/services/veredito_celula.py:421-425` (candidata), `app/docs/BACKLOG.md:1159`, `app/docs/LEIS.md:62`.

Há ainda uma decisão de oferta a explicitar. A candidata restringe o último recurso de `folga_trabalhada` ao par fora da ordem. O pedido menciona folga com batida e recusa do ímpar no clique. O registro resumido não determina expressamente essa restrição adicional. `app/colaboradores/services/calendario.py:96-108` (candidata), `app/docs/BACKLOG.md:1159`. Aceitação dessa restrição pelo caso real [nao verificado].

As guardas de competência precisam respeitar a alteração da L-092 pela L-113. Existe autorização geral para recálculo fora da guarda, preservados o TXT anterior e a trilha. O escopo desta obra continua sujeito à PARADA 2 para tocar o gravado exportado. `app/docs/LEIS.md:127,160-161`, `CLAUDE.md:190-192`.

## 3. Ordem das travas e as três saídas

### Censo das entradas relevantes

| Entrada de produção | Ordem observada |
|---|---|
| Resolver avulso e lote, `trabalhou` | Colaborador na base. Empresa → Colaborador → Batida na candidata. `app/ponto/views.py:3514-3519,3564-3572`, `app/ponto/services/veredito_celula.py:367` (base), `:424-425` (candidata). |
| Resolver `faltou` e `justificado` | Colaborador → porta de ausência. A ausência verifica a ordem antes de adquirir Empresa. `app/ponto/services/ausencia.py:84-94`. |
| Declaração interna de falta | Entra exclusivamente pelo `faltou`. `app/ponto/services/declarar_dia.py:213-219`. |
| Declaração de folga | Colaborador → regeneração que pode adquirir Empresa. Alcança também o fechamento do fio. `app/ponto/services/declarar_dia.py:179-211`, `app/ponto/portas/celula.py:270-280`. |
| F1a pelo mesmo POST | Colaborador primeiro. Validação de horário delimitada à pergunta. `app/ponto/views.py:3536-3555`, `app/ponto/services/veredito_celula.py:249-346`, `app/chamados/services/validacao.py:196-204,790-800`. |
| Revisão de pares | Empresas → Colaborador → Batidas. `app/ponto/services/par_relampago_na_lista.py:184-186`. |
| Aprovação individual/coletiva e tranca | Escritores sem a coordenação necessária com o novo Resolver. `app/ponto/services/fechamento.py:1633-1671,1771-1796`. |
| Exportador e fechamento | Autoridade de Empresa anterior ao dono e verificação de precedência. `app/folha/export.py:599-665`, `app/ponto/services/fechamento.py:1105-1139`. |

A ordem interna do fio também precisa ser preservada, Colaborador → Disputa → Chamado → Pergunta. `app/chamados/models.py:3230-3308`.

Chamador de produção de `trabalhou` entrando com Colaborador previamente travado [nao verificado].

### A. Continuar com o escopo integral

Arquivos que a próxima construção teria de alcançar:

- `app/ponto/services/veredito_celula.py`, para a operação nova e sua atomicidade.
- `app/chamados/services/validacao.py`, `app/ponto/services/declarar_dia.py` e a porta de regeneração, nos pontos responsáveis pela ordem inversa.
- `app/ponto/services/fechamento.py` e os chamadores das aprovações e trancas.
- `app/colaboradores/services/calendario.py`, `app/ponto/turnos.py` e a fonte da natureza do dia na grade.
- Os templates avulso e coletivo e os respectivos selos.

Locais responsáveis: `app/chamados/services/validacao.py:589-597`, `app/ponto/portas/celula.py:270-280`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`, `app/colaboradores/services/calendario.py:437-440`, `app/escala/utils.py:1244-1253`, `app/templates/ponto/partials/_veredito_lote_barra.html:10`.

**O que deixa sem cura.** As dívidas de regularização externa, trilha best-effort e efeitos posteriores ao lote permanecem sujeitas a avaliação individual. `app/chamados/services/regularizacao_ext.py:148-166`, `app/core/observ.py:108-151`, `app/colaboradores/services/pos_vinculo.py:67-90`.

**Risco.** A pequena porta humana passa a exigir mudanças em escritores de aprovação, tranca, escala e fechamento compartilhados por outras operações. É especialmente inadequado repetir a ampliação local de guardas enquanto as autoridades correspondentes estão em unificação. `CLAUDE.md:176-179`, `app/docs/CORTES.md:855`, `app/docs/BACKLOG.md:1929,2546`.

### B. Reduzir

Há duas reduções possíveis.

- **Somente avulso:** retirar a nova folga da seleção coletiva, usando a mesma autoridade de oferta. Arquivos mínimos envolvidos são o calendário, o template da grade, o template avulso, a view e o serviço do veredito. Resolve B5, mas deixa B1, B2, B3 e B4 alcançáveis no próprio clique. `app/templates/colaboradores/partials/_calendario_grade.html:155-158`, `app/ponto/views.py:3564-3572`, `app/ponto/services/veredito_celula.py:349` (candidata).
- **Lista ao DP/admin:** manter a base e encaminhar os casos identificados para as portas humanas existentes. É a redução determinada pelo corte posterior quando o impacto medido fica abaixo de dez colaboradores e inexiste dinheiro exportado errado. `app/docs/CORTES.md:744`, `app/docs/LEIS.md:124`.

**O que deixa sem cura.** Na segunda redução, permanece por entregar a automação de um clique do col502. Na primeira, permanecem quatro bloqueios. `app/docs/BACKLOG.md:1159`, `CLAUDE.md:163-167`.

**Risco.** Declarar a obra reduzida e pronta sem provar o critério quantitativo faria o PRONTO desaparecer por uma decisão técnica sem fundamento suficiente. `app/docs/CORTES.md:744`, `app/docs/LEIS.md:62`.

### C. Redesenhar

O desenho deve separar o ato administrativo das correções das autoridades que ele consome.

1. **Dia da batida e universo.** Calendário e Resolver devem consumir a mesma atribuição por PK e o mesmo universo apurável, aproveitando a carga existente. A exibição de marcações conserva seu universo cru, conforme L-025. `app/ponto/turnos.py:2992-3054,3380-3383`, `app/docs/LEIS.md:76`.

2. **Natureza do dia.** Resolver na fonte a combinação da célula editada com a folga lançada. Uma resposta comum alimenta grade, oferta e ação. `app/escala/utils.py:1244-1253`, `app/ponto/precedencia.py:244-269`, `app/docs/LEIS.md:60,71`, `app/docs/CORTES.md:575`.

3. **Competência e concorrência.** Coordenar as portas de declaração, aprovação e tranca pela ordem existente de Empresa e Colaborador, antes da leitura decisória. Revalidar empresa, universo e jurisdição após a aquisição das travas. O caminho interno de falta precisa continuar compatível com a entrada sob Colaborador. `app/folha/export.py:599-665`, `app/ponto/services/declarar_dia.py:213-219`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`.

4. **Ato da folga.** Conservar a alternância, o escritor `flip_tipo` e a lavratura pelo fio. Validar a geometria antes e depois da alteração pela autoridade existente. A comparação exclusiva de PK → data é insuficiente para demonstrar igualdade de papéis, minutos e assinaturas de turnos. `app/ponto/turnos.py:3252-3278`, `app/docs/BACKLOG.md:1159`.

Os arquivos de responsabilidade seriam `turnos.py`, `calendario.py`, `escala/utils.py` e a precedência, as portas de validação e fechamento identificadas acima, `veredito_celula.py` e os templates. O conjunto exato de arquivos de cada fatia depende do encaixe nas obras donas. `app/docs/CORTES.md:842-843,855`.

**O que deixa sem cura.** Até a conclusão das dependências e da porta humana, o col502 continua sem o novo comportamento solicitado. As dívidas independentes seguem a classificação individual do PRINCÍPIO. `app/docs/BACKLOG.md:1159`, `CLAUDE.md:168-170`.

**Risco.** Alterar uma autoridade compartilhada pode atingir outros leitores e escritores. Por isso o redesenho exige o censo da dona, RED pela regra e medição de impacto. `CLAUDE.md:22-23,28-29,171-174`.

## 4. Decisão pela lei viva

**A saída técnica sustentada é redesenhar, condicionada à medição exigida pelo corte posterior.**

A L-001 determina a cura na origem. A L-002 determina autoridade comum entre leitores. A L-099 exige coerência estrutural mesmo diante de dado imperfeito. Os cinco bloqueios demonstram que a candidata encontrou problemas nas próprias fronteiras dessas autoridades. `app/docs/LEIS.md:59-60,124`.

Há dois cortes decisivos.

- **LACO-MEDE-IMPACTO-1712-1530.** Antes da escolha efetiva, é obrigatório medir colaboradores e minutos por competência pela função real. Abaixo de dez colaboradores e sem dinheiro exportado errado, a saída é reduzir para lista ou aviso. `app/docs/CORTES.md:744`.
- **ENTRADA-E-LACO-POR-CLASSE-1912-1600.** Se a solução depende de autoridade cuja entrada ainda está sendo unificada por obra viva, o novo trabalho entra como fatia da dona. `app/docs/CORTES.md:854-859`.

A DIA-DA-BATIDA-JUIZ-UNICO está viva e trabalha precisamente sobre a atribuição e a entrada comum que B4 necessita. O desenho deve ser encaixado nela. A parte de competência precisa ser conferida com a COMPETENCIA-PAGA-UM-JUIZ, também registrada como viva, preservando a distinção das perguntas K6, C20 e F6. `app/docs/CORTES.md:778-783,842-843`, `app/docs/BACKLOG.md:1929,2546`, `app/folha/export.py:668-741`.

### Registro da decisão

`DECIDIDO PELA LEI L-001/L-002/L-099 e CORTES.md:854-859: redesenhar a candidata pelas autoridades existentes | contestavel`

A aplicação definitiva dessa decisão fica condicionada à medida de `app/docs/CORTES.md:744`. O dado fornecido identifica o caso golden, mas não fornece o universo apurado nem os minutos por competência. Limiar de redução [nao verificado].

**Perguntas de lei: 0.** A insuficiência é de medição e de desenho técnico. A regra escrita já determina o destino de cada resultado possível da medição. `CLAUDE.md:193-203,214-229`, `app/docs/CORTES.md:744`.

## 5. Medição pendente e casos RED do redesenho

### Consulta de leitura necessária

O caso col502, 10/10, #35892, está nomeado no PRONTO. Suas batidas, competência, vínculo, estado financeiro e resultado de um clique estão [nao verificado]. `app/docs/BACKLOG.md:1159`.

A consulta para responder ao corte de impacto deve:

1. Obter os colaboradores com batidas por `batidas_apuraveis(None)` e atribuir as PKs aos di

[truncado em 20000 de 24813 caracteres]

## 20/12 05:44 · sessao 96ae4f161be1 · - · - · origem=Ronald (tmux)

O261-E-F5C-FILA-DO-OPUS

- **(1)** Pergunta de lei registrada em `app/docs/RELATO-ARQUIVO.md:48333`. `qs_na_fila` inclui silêncio vencido (`app/chamados/services/painel.py:189-190`), mas a tarefa atual exclui resíduos históricos (`app/chamados/services/tarefa_do_dia.py:833-844`). O juiz anterior conserva a porta (`app/chamados/juizes.py:1948-1959`). Medir pelo `censo_alcance` e pela tarefa do dia, agrupando colaborador/dia. A decisão sobre a regra permanece [nao verificado].
- **(2)** A pergunta consta em `app/docs/RELATO-ARQUIVO.md:48334`. Os conjuntos de donos permanecem duplicados, embora equivalentes (`app/chamados/services/vigia_fio.py:150`, `app/ponto/services/pautas_dos_discordantes.py:41,157`). O selo inspeciona somente o módulo do vigia (`app/chamados/tests/test_o261e_f5_alcance.py:324-331`). A decisão depende do corte previsto na pergunta de lei. Medir pela lista real e pelos censos `vigia_fio.py:296,524`. Três arquivos para unificar a fonte e selar, caso aprovado.
- **(3)** Sim. `app/escala/services/cadastro_realidade.py:287` usa `date.today()` independentemente do instante fornecido à lista (`:1009,1030,1040`). A porta é `cadastro-x-realidade/`, condicionada à ação correspondente (`app/escala/urls.py:14`, `app/escala/views.py:746-766`). Medir pela própria `_jornada_que_mente`, que usa `periodos_do_dia` (`cadastro_realidade.py:270-301`). O diagnóstico cadastral envolve jornada que influencia dinheiro, mas efeito monetário do relógio [nao verificado]. Cura na passagem do dia da borda, em `cadastro_realidade.py` e teste.
- **(5)** A documentação atual distingue o ato de validar, de escritor único, da coluna com vários escritores (`app/docs/JUIZES.md:43-44`), tornando a objeção original parcialmente superada. Materialização usa `p.carimbar` (`app/chamados/services/materializacao.py:2240`), enquanto resposta desfaz a validação e grava trilha (`app/chamados/services/disputa_emissao.py:1704-1715,1743-1753`). A divergência ato/coluna deve ser medida pela autoridade `DecisaoPergunta.composta` e pelo invariante `app/chamados/models.py:5167`. Defeito atual [nao verificado].
- **Dono da ficha.** Sim, existe segunda tradução (`app/colaboradores/services/ficha.py:159-160` versus `app/chamados/juizes.py:1894-1910`). Divergência funcional [nao verificado], pois os vocabulários são distintos. Entrada pelo copiloto (`app/api/views_mensageria.py:1128-1150`, `app/colaboradores/services/ficha.py:275-277`). Medir fichas e partição real por chamado/dia. Cura potencial em `ficha.py` e selo, pela L-002 (`app/docs/LEIS.md:60`).
- **(6)** Curado no requisito de lavra. `app/folha/portas_retencao.py:405-407` serializa `fila`, e `app/folha/fora_da_folha.py:362` publica o dado. O número literal na gaveta [nao verificado], pois a apresentação lê rótulos dos endereços gravados (`app/folha/retrato_folha.py:1178-1205`, `app/folha/portas_retencao.py:477-480`). Medir pela saída de `fora_da_folha` e `publicacoes_dos_dias`, contando dias e colaboradores com fio chamado. Corte `app/docs/CORTES.md:568`.
- **(7)** Diferença de universos confirmada. O verbo None não recebe o véu em `app/chamados/services/verbos.py:47-52`; o painel exclui pelos verbos (`app/chamados/services/painel.py:316-331`), enquanto o juiz usa `qs_na_fila` (`app/chamados/juizes.py:1813-1832`). A opção b foi respondida no relato (`app/docs/RELATO-ARQUIVO.md:48310,48325`), mas a tarefa atual exclui None residual (`app/chamados/services/tarefa_do_dia.py:833-844`). Defeito funcional atual [nao verificado]. Medir a diferença entre as consultas reais, agrupando colaborador/dia, e conferir as saídas da tarefa.

ORFAS-FILA-DO-VERIFICADOR

- **(1)** Sim. A ação `pergunta_reate_na_emissao` é gravada (`app/chamados/services/disputa_emissao.py:507,515`), mas ausente em `ACOES` (`app/core/models.py:285-296`). O seletor lê essa lista, embora a consulta aceite ação literal (`app/core/views.py:682-706,729-735`). Porta auditoria, perfil com `ver_saude_sistema` (`app/core/urls.py:32`, `app/core/views.py:684`). Medir `LogAuditoria` pela ação e modelo, associando objeto à pergunta e ao colaborador/dia. Cura `core/models.py` e selo. Efeito monetário direto [nao verificado].
- **(2)** Sim. Autoria preguiçosa é avaliada antes do savepoint (`app/core/observ.py:110-139`). Uma falha de banco nesse trecho pode comprometer o isolamento do negócio. Frequência e impacto real [nao verificado]. Medição exige falhas observadas e reprodução transacional. Cura em `core/observ.py` e selo, pela L-007 (`app/docs/LEIS.md:65`).
- **(3)** O risco estrutural permanece. A foto precede o savepoint e pode ser publicada após exceção (`app/chamados/services/disputa_emissao.py:490-511`). O chamador principal é atômico (`:718-720,769-771`), e a fábrica tem segunda chamada direta (`app/chamados/services/fabrica_da_celula.py:160-176`). Produtor real concorrente desprotegido [nao verificado]. Medir eventos de reate com `falhou=True`, relacionando pergunta, colaborador e dia e conferindo atos concorrentes. Cura potencial em `disputa_emissao.py` e selo, após provar o produtor.

_5472 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
