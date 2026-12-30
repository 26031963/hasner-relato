# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 23:18** · publicado em **29/12/2026 23:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 23:18 · sessao 7215b8454002 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, mutantes e suíte | onde: app/templates/folha/gestao.html:194

**Cura entregue na cópia.** A falha da releitura substitui a lista antiga pela frase aprovada e preserva a guarda da gaveta aberta. `app/templates/folha/gestao.html:191`

O teste cobre a segunda geração, HTTP 503, falha de transporte, ausência da lista antiga e os dois downloads. `app/folha/tests/test_smoke_gestao_folha.py:1233,1474`

**Teto medido pelo `git diff --numstat` da fatia**

| Categoria | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto | 198 | 201 | 220 |
| Testes | 350 | 350 | 350 | [nao verificado]

Compactei linhas já introduzidas pela fatia para acomodar as novas conferências.

**Defeitos a plantar**

1. `app/templates/folha/gestao.html:194`
   - Literal: `if (corpo.contains(form) &&`
   - Troca: `if (html && corpo.contains(form) &&`
   - Queda esperada na conferência da ausência do histórico antigo. `app/folha/tests/test_smoke_gestao_folha.py:1244`

2. `app/templates/folha/gestao.html:193`
   - Literal: `.then(r => r.ok ? r.text() : '').catch(() => '');`
   - Troca: `.then(r => r.ok ? r.text() : '');`
   - Queda esperada na conferência de geração sem erro de download, no caso de falha de transporte. `app/folha/tests/test_smoke_gestao_folha.py:1243`

`git diff --check` passou. RED, mutantes e suíte [nao verificado], reservados à sessão conforme solicitado. [nao verificado]

## 29/12 23:14 · sessao 772ab2205d4b · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/core/tests/test_medida_turno_do_par.py:316

## Entrega

Diff na cópia, restrito aos quatro arquivos autorizados.

- Censo estático medido em **45 derivações de dia, 9 pareadores e 55 funções na composição do juiz**. Composição, registros, contagens e classificação conferem integralmente. `app/core/tests/test_medida_turno_do_par.py:140`
- As cinco derivações foram retiradas da porta, que passou a ler o mapa do juiz. `app/ponto/calculador/dia_e_pares.py:26`
- Os casos anteriores foram preservados e dez casos foram acrescentados à tabela da lei. `app/ponto/tests/test_o280_bateria_da_lei.py:6516`
- O caso de origem continua exigindo 654 minutos no dia 20. `app/ponto/tests/test_o280_bateria_da_lei.py:6488`

## Teto acumulado

Medido por `git diff --numstat 67e3ea0f44ff08a0d84239beccbd2398be19fb62`.

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 219 | 220 |
| Teste | 160 | 160 | [nao verificado]

`git diff --check` passou. Suíte, execução dos casos, lint, tipos e plantio dos mutantes ficam **[não verificado]**, conforme o rito da sessão. [nao verificado]

## Ramos de x_3 e defeitos finais a plantar

Todas as quedas abaixo são esperadas por leitura do código **[não verificado]**. Os casos pertencem a `V3DiaEParesTest.test_casos_da_lei`.

| Ramo de x_3 | Caso que deve derrubá-lo | Trecho literal e troca |
|---|---|---|
| a | saiu | Guarda redundante retirada de `_ivm_de`. `app/ponto/turnos.py:1233` |
| b | 22 partido eco | `borda_ata = borda_ata or (intra_max_s == 0 and _pa_b in ('E', 'S'))` → `pass`. `app/ponto/turnos.py:1322` |
| c | 21 borda sem ata | `_sem_marcos = not _ivm_de(b) and not _bm_de(b) and intra_max_s > 0` → `pass`. `app/ponto/turnos.py:1321` |
| c2 | 11 partido | `intra_max_s = getattr(papel_por_minuto, 'separadores', {}).get(dia_ref, intra_max_s)` → `pass`. `app/ponto/turnos.py:1320` |
| d | 08 vao zero | Retirar `and (not jornada_v3 or volta.timestamp > b.timestamp)`. `app/ponto/turnos.py:1352` |
| e | 11 partido | `if jornada_v3 and (borda_ata or intra_max_s == 0):` → `if False:`. `app/ponto/turnos.py:1359` |
| f | 23 pausa fora | `((not _iv and _ivm_b) or (jornada_v3 and _iv))` → `(not _iv and _ivm_b)`. `app/ponto/turnos.py:1382` |
| g | 23 pausa fora | Retirar `(jornada_v3 and _iv) or` da condição de fechamento. `app/ponto/turnos.py:1385` |
| h | 22 partido eco | Retirar `and not (jornada_v3 and borda_ata)` da guarda do eco. `app/ponto/turnos.py:1431` |
| i | 24 volta ou entrada | Retirar `and not (jornada_v3 and borda_ata)` da guarda S163. `app/ponto/turnos.py:1442` |
| j | 25 teto previsto | Retirar `None if jornada_v3 else` da atribuição de `_m_fecho`. `app/ponto/turnos.py:1464` |
| k | saiu | A guarda L-084 voltou à condição original, recebendo os marcos somente quando aplicáveis. `app/ponto/turnos.py:1464` |
| l | saiu | Guarda retirada do caminho de pausa deslocada com `_ivm` global. `app/ponto/turnos.py:1501` |
| m | 11 partido recusa | `if intra_max_s or jornada_v3 else ()` → `if intra_max_s else ()`. `app/ponto/turnos.py:1537` |
| n | 12 plantao | `cont_max_s = ENVELOPE_FECHO_SEGUNDOS` → `pass`. `app/ponto/turnos.py:1220` |
| o | 26 fecho seguinte | Retirar `, absoluto=jornada_v3`. `app/ponto/turnos.py:1534` |
| p | 27 fecho na pausa | Retirar `, absoluto=jornada_v3`. `app/ponto/turnos.py:1535` |
| q | 13 duvida | Substituir a condição iniciada por `if separadores_v3 is not None and (r.get('nao_sei')` por `if False:`. `app/ponto/turnos.py:1680` |
| r | 28 luz sem marca | `if separadores_v3 is not None and _reiv and not r.get('desalinhado'):` → `if False:`. `app/ponto/turnos.py:1706` |
| s | 29 entrada aberta | `if separadores_v3 is not None and r.get('entrada'):` → `if False:`. `app/ponto/turnos.py:1734` |
| t | 11 partido | `intra_max_s = separadores_v3.get(_d, TETO_PAUSA_SEGUNDOS)` → `pass`. `app/ponto/turnos.py:1786` |
| w | 11 partido | `if intra_max_s == 0: continue` → eliminar essa guarda. `app/ponto/turnos.py:1865` |
| x | 14 ata invertida | Retirar `('X' if _pa_b == 'Xi' else _pa_b) or` da atribuição de `t`. `app/ponto/turnos.py:1415` |
| y | 09 marco sem ata | `prova = orfas.ocupantes.get(0, (None,))[0] == e` → `prova = False`. `app/ponto/calculador/dia_e_pares.py:63` |
| z | 16 sem vinculo | `r.pendencias.append((dia, 'sem vinculo'))` → `pass`. `app/ponto/calculador/dia_e_pares.py:78` |
| z2 | 19 aviso | `r.pendencias.append((dia, 'previsto mais 4h excedido'))` → `pass`. `app/ponto/calculador/dia_e_pares.py:84` |
| z3 | 23 pausa fora | `r.pendencias.append((dia, 'marca sem par', b.pk))` → `pass`. `app/ponto/calculador/dia_e_pares.py:100` |
| z4 | 01 origem | `copy(b) for b in` → `b for b in`. `app/ponto/calculador/dia_e_pares.py:18` |

## Mutantes adicionais da catraca

- **Composição:** restaurar `montar = partial(_mk, absoluto=True) if jornada_v3 else _mk` e substituir todas as chamadas diretas de `_mk` dentro de `parear_turnos` pelas indiretas. Deve cair a composição registrada. `app/ponto/turnos.py:1386`
- **Dia da ata:** `out.dias.update((_m, _d) for _m in _luzes | set(_orfas))` → `pass`. Caso 11 partido recusa. `app/ponto/turnos.py:1864`
- **Geometria sem ata:** `dia = novo if minuto in papel.dias_da_ata else dia` → `dia = novo`. Caso 30 vespera sem ata. `app/ponto/calculador/dia_e_pares.py:53`
- **Meia-noite:** substituir a chamada de `_mk` por `r.blocos.append(t._replace(data_turno=dia))`. Caso 20 competencia. `app/ponto/calculador/dia_e_pares.py:75`
- **Classificação:** apagar a entrada `ponto/calculador/dia_e_pares.py::dia_e_pares_dos_juizes`. Deve cair `test_a_classificar_publicado_sem_entrar_como_criterio_amplo`. `app/core/tests/test_medida_turno_do_par.py:316`

Plantio e confirmação das cinco quedas adicionais **[não verificado]**.

## 29/12 23:14 · sessao 9e43e60dffe0 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · leitura · origem=Code

RESUMO: achado | rotas 15 | casos 24 | proximo: RED sobre a peca B das contas | onde: app/templates/core/partials/_supervisores_script.html:160

A cópia já contém os dois escritores necessários. Os pontos principais são a montagem dos três quadros, a fila de cliques, a criação atômica da conta com a pessoa e a atualização do Dia a dia. `app/core/views_supervisao_campo.py:180`, `app/colaboradores/services/contas_setores.py:178`, `app/docs/BACKLOG.md:3086`.

O dado fornecido informa 216 postos ativos, cinco com dono e, por diferença, 211 sem supervisor. Quantidade de supervisores, pessoas por posto, contas bloqueadas e latência em produção [nao verificado].

A leitura foi somente leitura. A identificação do hash pelo Git não foi possível porque a cópia não contém o repositório Git [nao verificado].

## mapa

| Item do aval | Já existe | Muda ou falta | Onde |
|---|---|---|---|
| 1. Supervisores | Nome, código, carga, motivo, última atividade e Soltar. | Seleção inicial, barra proporcional, seta para gaveta. Retirar atividade e Soltar da linha. | `app/templates/core/partials/_supervisores_linha.html:2` |
| 2. Postos dele | Agrupamento e carga dentro da gaveta. | Restaurar quadro central com x, totais e motivo. | `app/templates/core/partials/_supervisor_gaveta.html:14` |
| 3. Postos | Praça, pesquisa, três lados, Com gente e marcação. | Dois lados, + individual, Vincular N, busca nos dois quadros, empresa pesquisável e vazios no fim. | `app/templates/core/partials/_supervisores_quadros.html:38`, `app/core/views_supervisao_campo.py:33` |
| 4. Arrastar | Posto ou praça para supervisor. | Acrescentar quadro central e direito como destinos. Botões equivalentes. | `app/templates/core/partials/_supervisores_script.html:395` |
| 5. Posto | Gaveta compartilhada com Cadastro de postos. | Manter abertura e permissões. Retirar turno das linhas da página. | `app/templates/core/partials/_supervisores_moldes_postos.html:4` |
| 6. Rapidez | POST seguido de releitura integral bloqueante. | Fila ordenada e movimento local após confirmação. | `app/templates/core/partials/_supervisores_script.html:160` |
| 7. Confirmação | Diálogo de Soltar, aviso, ato e Desfazer. | Aplicar confirmação da casa aos lotes acima de 20. | `app/templates/core/partials/_supervisores_script.html:332` |
| 8. Habilitar | + abre Contas e setores. Escritores de criação, atribuição e reativação existem. | Busca local, previsão do código, revisão e criação com pessoa na mesma transação. | `app/templates/core/partials/_supervisores_quadros.html:28`, `app/colaboradores/services/contas_setores.py:315` |
| 9. Só vê | Portas já perguntam permissões de leitura e edição. | Condicionar controles e arraste à edição. | `app/core/views_painel_campo.py:90`, `app/core/views_supervisao_campo.py:184` |
| 10. Gaveta | Identificação, postos, Dar postos, atividade, PDF e Soltar. | Retirar os dois blocos de postos, renomear Passar e curar a atualização da atividade. | `app/templates/core/partials/_supervisor_gaveta.html:1`, `app/docs/BACKLOG.md:3086` |
| 11. Barra | Supervisores, Postos sem supervisor e Histórico. | Sem acesso e atalho Contas exclusivo do superusuário. | `app/core/views_painel_campo.py:49` |
| 12. Aparência | Barra, botões, cartões, gaveta e grade de dois quadros. | Três colunas no computador, uma em 375 px e barra proporcional. | `app/templates/core/partials/_supervisores_quadros.html:9` |

## rotas

Contagem de 15 entradas, incluindo os parâmetros antigos e os caminhos que abrem gavetas.

| Nº | Entrada atual | Destino pela F3 | Onde |
|---:|---|---|---|
| 1 | `/gestao-de-campo/` | Três quadros, Sem supervisor e seleção inicial. | `app/core/urls.py:58` |
| 2 | Atalho do painel, `?next=/` | Mesma página, conservando Voltar. | `app/colaboradores/views.py:2892` |
| 3 | Configurações → Supervisão de campo | Quadro Supervisores. | `app/templates/core/config/hub.html:16` |
| 4 | `/configuracoes/supervisao-campo/` | Redirecionamento para Supervisores, com a casca original. | `app/core/views_supervisao_campo.py:78` |
| 5 | `?aba=postos` | Quadro direito. | `app/templates/core/partials/_supervisores_script.html:721` |
| 6 | `?estado=sem` | Sem supervisor. | `app/core/views_painel_campo.py:124` |
| 7 | `?estado=com` | De outro. | `app/core/views_painel_campo.py:124` |
| 8 | `?posto=...` ou `?q=...` | Busca de postos nos quadros central e direito. | `app/core/views_painel_campo.py:95` |
| 9 | `?praca=...` | Praça nos dois quadros de postos. | `app/core/views_painel_campo.py:113` |
| 10 | `?aba=historico&dia=...&q=...` | Página com Histórico já aberto. | `app/core/views_painel_campo.py:103` |
| 11 | `?aba=historico&parcial=1` | Conteúdo da gaveta Histórico. | `app/core/views_painel_campo.py:99` |
| 12 | `/gestao-de-campo/supervisor/<pk>/` | Gaveta resumida, com Dia a dia e Passar. | `app/core/urls.py:59` |
| 13 | `/gestao-de-campo/<tipo>/<pk>/` | Dia a dia, preservando `dia_lista`, `q_lista` e volta ao Histórico. | `app/core/views_painel_campo.py:177` |
| 14 | `/gestao-de-campo/<tipo>/<pk>/pdf/` | PDF do Dia a dia. | `app/core/urls.py:61` |
| 15 | `/colaboradores/postos/<pk>/painel/` | Gaveta atual do posto, aberta pelo nome em qualquer quadro. | `app/colaboradores/urls.py:40` |

Conservar `app=1`, inclusive nos atalhos. A barra Supervisores leva à esquerda, Sem acesso leva aos supervisores impedidos e Postos sem supervisor limpa os filtros e abre o lado correspondente. `app/core/views_painel_campo.py:34`, `app/templates/core/partials/_supervisores_script.html:700`.

O novo atalho Contas aproveita `/configuracoes/contas-setores/?setor=CAMPO`, cujo destino será o quadro Campo da peça B. O endereço já é usado pelo + Supervisor. `app/templates/core/partials/_supervisores_quadros.html:28`.

## leitores

| Número | Fonte atual | Onde |
|---|---|---|
| Postos | `Posto.objects.filter(ativo=True)`, com empresa, praça e município. | `app/core/views_supervisao_campo.py:19` |
| Donos | `donos_dos_postos`, lendo os vínculos ativos em lote. | `app/colaboradores/services/estrutura.py:227` |
| Pessoas | `gaveta_posto.equipes`, colaboradores ativos pelo posto do cadastro. | `app/colaboradores/services/gaveta_posto.py:28` |
| Carga do supervisor | Soma dos postos e das respectivas equipes. | `app/core/views_supervisao_campo.py:51` |
| Sem supervisor | Postos cuja leitura de dono devolve vazio. | `app/core/views_painel_campo.py:127` |
| De outro | Hoje abrange todos os postos com dono. Na F3 exclui os do escolhido. | `app/templates/core/partials/_supervisores_script.html:31` |
| Sem acesso | Ligação de campo inexistente ou conta ligada bloqueada, dentro do universo de supervisores. | `app/colaboradores/services/estrutura.py:437` |
| Última atividade | `ultima_atividade`, maior instante das trilhas durante os períodos de ligação da pessoa. | `app/core/atos_de_gestao.py:725` |

**Leitura proposta pelo item (3)**

Uma chamada de `postos_com_equipe()` e uma de `supervisores()` alimentam a página. O navegador já recebe todos os postos num molde único. Acrescentar os três destinos de apresentação sobre esse mesmo conjunto. `app/core/views_painel_campo.py:108`, `app/templates/core/partials/_supervisores_moldes_postos.html:1`.

A propriedade a provar é:

`Sem supervisor + Postos dele + De outro = universo de postos ativos`

Com busca ou praça, a mesma igualdade vale para o universo encontrado. Os totais gerais da barra e as cargas da esquerda continuam usando o universo completo. A barra proporcional usa pessoas do supervisor divididas pela maior carga, com tratamento do total zero. `app/docs/LEIS-UI.md:12`, `app/core/views_supervisao_campo.py:51`.

A leitura de última atividade pode sair da página inicial e permanecer na gaveta, onde já existe. `app/core/views_painel_campo.py:110`, `app/core/views_painel_campo.py:168`.

Há teste de consultas constantes por posto e supervisor, com teto de 16 consultas para a leitura medida nele. Quantidade após a F3 [nao verificado]. `app/core/tests/test_supervisao_campo.py:409`, `app/core/tests/test_supervisao_campo.py:437`.

## escritores

### Postos

O escritor único efetivo é `_gravar_supervisao`, chamado por `_executar_supervisao`. Ele concentra atualização e criação de `PostoSupervisor`, dentro da transação. `app/colaboradores/services/estrutura.py:269`, `app/colaboradores/services/estrutura.py:347`.

| Ato | Porta atual | Função |
|---|---|---|
| Dar ou transferir | `supervisao_campo_por` | `por_postos_supervisor` |
| Tirar | `supervisao_campo_tirar` | `tirar_posto_supervisor` |
| Passar todos | `supervisao_campo_desligar` | `_soltar`, que chama dar ou tirar |
| Desfazer | `supervisao_campo_desfazer` | `desfazer_supervisao` |

As quatro portas passam por `gravar`, que recebe os donos vistos e devolve aviso, identificador do ato ou recusa 409. `app/core/views_supervisao_campo.py:115`, `app/core/views_supervisao_campo.py:138`, `app/core/views_supervisao_campo.py:175`.

A trava dos postos vem antes da trava das ligações. O escritor confere o destinatário e os donos vistos, grava o lote inteiro e deixa uma linha de trilha por posto. `app/colaboradores/services/estrutura.py:291`, `app/colaboradores/services/estrutura.py:390`.

### Contas

| Ato | Escritor existente | Onde |
|---|---|---|
| Criar | `criar_conta` | `app/colaboradores/services/contas_setores.py:315` |
| Atribuir, trocar, liberar | `definir_pessoa` → `_definir_pessoa` | `app/colaboradores/services/contas_setores.py:352` |
| Bloquear e reativar | `agir_credencial` | `app/colaboradores/services/contas_setores.py:398` |
| Revisão e trilha | `_ato` → `_trilhar_ato` | `app/colaboradores/services/contas_setores.py:171` |

O ponto de entrada recomendado para o ato novo é ampliar `criar_conta`, aproveitando `_definir_pessoa` antes da fotografia final e dentro do mesmo `_ato`. A falha na vinculação deve reverter a conta, o código, a reserva e a sequência. `app/colaboradores/services/contas_setores.py:178`, `app/colaboradores/services/contas_setores.py:315`.

A previsão do próximo código precisa compartilhar a escolha feita por `_codigo`, sem avançar `proximo_numero`. Na confirmação, reler sob a trava, comparar revisão, código esperado e pessoa. Hoje `_codigo` já avança a sequência. `app/colaboradores/services/contas_setores.py:105`, `app/colaboradores/services/contas_setores.py:128`.

Reativação usa o código da conta bloqueada, conferindo a mesma ligação. A reativação de conta Campo já é sem senha. `app/colaboradores/services/contas_setores.py:252`, `app/colaboradores/services/contas_setores.py:269`.

## quem pode

| Porta | Permissão atual | Recusa atual |
|---|---|---|
| Página | `ver_gestao_de_campo` | Redirecionamento ao Painel. `app/core/views_painel_campo.py:90` |
| Gaveta supervisor | `ver_gestao_de_campo` | 403. `app/core/views_painel_campo.py:158` |
| Histórico, Dia a dia, PDF | `ver_gestao_de_campo` | Redirecionamento ao Painel. `app/core/views_painel_campo.py:177` |
| Lista de destinatários | `editar_gestao_de_campo` | 403. `app/core/views_supervisao_campo.py:97` |
| Dar, tirar, passar, desfazer | `editar_gestao_de_campo` | 403 por permissão, 409 por recusa do ato. `app/core/views_supervisao_campo.py:184` |
| Contas, busca de pessoas, configuração | Superusuário ativo | 404 na porta HTTP. `app/core/views_contas_setores.py:104` |
| Escritor das contas | Superusuário ativo | “Somente superusuário ativo pode configurar contas.” `app/colaboradores/services/contas_setores.py:182` |
| Gaveta do posto | `ver_postos` e `ver_cadastro` | Redirecionamento ou 404, respectivamente. `app/colaboradores/views.py:733` |

Hoje as permissões de ver e editar Gestão de campo são ambas equivalentes a `gerir_usuarios`. A F3 deve perguntar cada ação separadamente, preparando a distinção do item (9) sem mudar o juiz. `app/colaboradores/mixins.py:330`.

A frase existente para quem pode gerir postos mas não configurar contas é “O acesso de campo se dá em Contas e setores.” `app/templates/core/partials/_supervisores_quadros.html:28`.

## contrato de entrada

| Entrada | Regra |
|---|---|
| Supervisor listado | Tem conta Campo ativa ligada ou é dono de posto. `app/core/views_supervisao_campo.py:51` |
| Conta interna | Sozinha, não produz supervisor Campo. `app/core/views_supervisao_campo.py:61` |
| Bloqueado sem posto | Fora do quadro geral atual, disponível pela nova busca de habilitação. `app/core/views_supervisao_campo.py:63` |
| Busca de supervisor | Reusar `qs_colaborador` por nome sem acento ou CPF. Resultado com identificador e nome, sem expor CPF. `app/core/busca.py:116` |
| Elegíveis à criação | Pessoas ativas sem ligação Campo viva. A ligação interna pode coexistir. `app/colaboradores/services/estrutura.py:516` |
| Elegíveis à reativação | Pessoas ativas com ligação Campo bloqueada. A busca atual de pessoas livres não as inclui. `app/core/views_contas_setores.py:459` |
| Pessoa de fora | Recusada para Campo. `app/colaboradores/services/estrutura.py:548` |
| Busca de posto | Nome, praça, supervisor e nome de integrante da equipe. Acrescentar empresa para o caso de origem. `app/core/views_supervisao_campo.py:33` |
| Praça | Identificador existente no conjunto de postos ativos. Filtro cumulativo com busca. `app/core/views_painel_campo.py:113` |
| Posto inativo | Fora da página. Se inativado depois da leitura, o ato recusa. `app/colaboradores/services/estrutura.py:294` |
| Posto sem pessoa | Entra na contagem, com zero pessoas, no fim da praça e apagado. `app/core/tests/test_supervisao_campo.py:142` |
| Férias e afastamento | Exibir a situação e impedir Habilitar pelo item (8), consultando a autoridade de situação em lote. `app/colaboradores/services/situacao_exibida.py:53` |
| Desligado | Não aparece como dono efetivo. Se aparecer pela ligação, motivo de desligamento, sem Habilitar. `app/colaboradores/services/estrutura.py:227` |
| Supervisor sem conta | Conserva os postos visíveis, pode perdê-los e recebe a indicação Sem acesso de campo. `app/colaboradores/services/estrutura.py:449` |
| Supervisor bloqueado | Conserva os postos, com Acesso bloqueado. `app/colaboradores/services/estrutura.py:451` |

**Atenção ao item (8)**. O motivo atual verifica primeiro a conta e depois a situação bruta. Para Habilitar, aplicar a precedência expressa no aval e reler a situação pela autoridade existente, também no ato de confirmação. A porta de atribuição de postos conserva seu contrato atual. `app/colaboradores/services/estrutura.py:437`, `app/colaboradores/services/situacao_exibida.py:66`.

## transicoes

24 casos RED propostos pelo aval.

| Nº | Caso a provocar | Resposta certa | Onde |
|---:|---|---|---|
| 1 | Origem com três supervisores. Selecionar o terceiro, dono sem acesso. | Mostrar motivo, + apagados e Habilitar para superusuário. | `app/core/views_supervisao_campo.py:51` |
| 2 | Habilitar sem conta, confirmar código e pessoa. | Conta Campo seguinte e ligação nascem juntas. | `app/colaboradores/services/contas_setores.py:315` |
| 3 | Apertar + de um posto solto. | Passa ao meio após sucesso do servidor, com totais certos. | `app/core/views_supervisao_campo.py:138` |
| 4 | Buscar cliente com quatro postos. | Quatro achados distribuídos pelos quadros e Vincular 4 no lado correspondente. | `app/core/views_supervisao_campo.py:33` |
| 5 | Vincular N. | Move exatamente os N postos apresentados naquele lado. | `app/colaboradores/services/estrutura.py:245` |
| 6 | Apertar x no meio. | Posto fica sem supervisor, com números atualizados. | `app/core/views_supervisao_campo.py:145` |
| 7 | Arrastar posto para linha de supervisor. | Mesmo ato do +, com dono esperado. | `app/templates/core/partials/_supervisores_script.html:406` |
| 8 | Arrastar praça para outro supervisor. | Todos os postos do recorte da praça mudam num ato só. | `app/colaboradores/services/estrutura.py:245` |
| 9 | Arrastar posto para quadro central. | Atribui ao escolhido. | `app/core/views_supervisao_campo.py:138` |
| 10 | Arrastar posto próprio para a direita. | Tira o supervisor. | `app/core/views_supervisao_campo.py:145` |
| 11 | Desfazer. | Restaura os donos anteriores se o ato ainda for o último e os donos puderem receber conforme a regra de hoje. | `app/colaboradores/services/estrutura.py:326` |
| 12 | Lote de 21 postos. | Confirmação da casa, com quantidade e destinatário. Cancelar conserva tudo. | `app/templates/core/_dialogo.html:172` |
| 13 | Três + seguidos com a rede lenta. | Três POST ordenados e três postos movidos. | `app/templates/core/partials/_supervisores_script.html:160` |
| 14 | Dois usuários disputam o mesmo posto. | O primeiro ato vence. O segundo recusa pelo dono visto. | `app/colaboradores/services/estrutura.py:320` |
| 15 | Configuração de contas muda após a pergunta. | Recusa de revisão, nova pergunta com código atualizado. | `app/colaboradores/services/contas_setores.py:184` |
| 16 | Habilitar bloqueado. | Reativa a mesma conta e mantém a pessoa. | `app/colaboradores/services/contas_setores.py:398` |
| 17 | Gestor editor sem ser superusuário. | Pode mover postos conforme sua permissão. Não configura conta. | `app/core/views_supervisao_campo.py:184`, `app/core/views_contas_setores.py:113` |
| 18 | Usuário exclusivamente leitor. | Nenhum controle de gravação ou arraste, POST recusado. | `app/core/views_supervisao_campo.py:184` |
| 19 | Busca zera o lado aberto, outro tem achados. | Abre automaticamente o outro lado. | `app/templates/core/partials/_supervisores_script.html:27` |
| 20 | Posto ativo sem ninguém. | Continua contado e disponível, com zero pessoas no fim da praça. | `app/core/tests/test_supervisao_campo.py:142` |
| 21 | Pessoa de férias, afastada ou desligada. | Situação explícita e ausência de Habilitar, independentemente da conta. | `app/colaboradores/services/situacao_exibida.py:66` |
| 22 | Passar todos, simultaneamente alguém ganha outro posto. | Recusa integral, preservando a situação do servidor. | `app/core/views_supervisao_campo.py:157` |
| 23 | Transferir, abrir gaveta, trocar dia duas vezes e gravar novamente. | Dia a dia escolhido atualizado, com todos os atos daquele dia. | `app/docs/RELATO.md:138` |
| 24 | POST confirmado, releitura falha ou chega atrasada. | Aviso distingue gravação de falha de leitura. Resposta antiga não desfaz movimento confirmado. | `app/templates/core/partials/_supervisores_script.html:185` |

Recusas existentes que os RED devem conservar:

- “Um posto mudou de supervisor depois que a tela abriu; nada mudou. Confira os postos novamente.” `app/colaboradores/services/estrutura.py:223`.
- “Este posto ja mudou de novo; nada foi desfeito”. `app/colaboradores/services/estrutura.py:222`.
- “A configuração mudou. Por favor, atualize a tela e tente novamente.” `app/colaboradores/services/contas_setores.py:185`.
- “Um posto não está mais ativo.” `app/colaboradores/services/estrutura.py:296`.

## rapido

**Achado confirmado pela leitura.** Atualmente `gravar()` retorna imediatamente quando outra gravação está em curso e torna toda a unidade `inert`. O posto somente muda visualmente depois da releitura integral. `app/templates/core/partials/_supervisores_script.html:160`.

| Caminho atual | Idas ao servidor |
|---|---:|
| Dar, tirar ou desfazer na página | 2, POST e GET da página. |
| Alteração na gaveta do supervisor | Até 3, incluindo GET da gaveta. |
| Escolher outro lado ou buscar postos | 0, operação local. |

`app/templates/core/partials/_supervisores_script.html:173`, `app/templates/core/partials/_supervisores_script.html:205`, `app/templates/core/partials/_supervisores_script.html:236`, `app/templates/core/partials/_supervisores_script.html:27`.

Proposta para o item (6):

1. Registrar cada clique com os postos, donos vistos e destinatário daquele instante.
2. Enviar os POST em sequência.
3. No sucesso, alterar o molde local dos postos atingidos e redesenhar os três quadros e a barra.
4. Reutilizar `reler()` em segundo plano, aplicando apenas a leitura que continua válida diante dos atos confirmados.
5. Desfazer usa o identificador devolvido pelo servidor. Uma recusa ou falha de comunicação exige recon

[truncado em 20000 de 33167 caracteres]

## 29/12 23:11 · sessao 0dc414cd49f1 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: conferir RED-CERTO e tratar testes históricos de migration | onde: app/colaboradores/tests/test_contas_setores_migration.py:25

## Entrega da peça A

Implementada na cópia indicada.

- Entrada por código ou alias centralizada em `ModelBackend.authenticate`. `app/core/signals.py:101`
- Atos `dar_alias` e `tirar_alias`, com revisão, reserva e trilha. `app/colaboradores/services/contas_setores.py:343`
- Migration 0065 com semeadura, restrições e recusa de divergência identificada pelo número da conta. `app/colaboradores/migrations/0065_alias_da_conta.py:4`
- Admin recusa alteração do username de conta classificada. `app/core/admin.py:119`

### Teto

| Classe | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 128 | 150 |
| Teste | 299 | 300 | [nao verificado]

Contagem pelo `git diff --numstat` da base, acrescida das 38 linhas da migration nova, ainda não rastreada.

## Achados para a sessão

- A limpeza de um teste existente restaura somente até a migration 0064. Precisa acompanhar a nova migration. `app/colaboradores/tests/test_contas_setores_migration.py:25`
- Outro teste autentica enquanto o schema está na versão 0063, quando ainda inexiste `alias_ativo`. Precisa exercitar o backend histórico naquele passo. `app/colaboradores/tests/test_contas_setores_catalogo.py:460`
- A exceção de entrada sem consulta para onze algarismos impede revogar um alias legado cujo username tenha essa forma. Existe cadastro de teste dessa espécie. A ocorrência em produção permanece [nao verificado]. `app/core/signals.py:102`, `app/colaboradores/tests/test_contas_setores_escritor.py:136`

Os dois testes históricos estão fora da lista autorizada. [nao verificado]

### D-7 — outras portas

| Porta | Alcance |
|---|---|
| `app/core/views_usuarios.py:311` | Cria usuário novo. |
| `app/colaboradores/views.py:1441` | Cria usuário pessoal novo. |
| `app/colaboradores/views.py:1633` | Pode alterar uma conta classificada se ela estiver também associada diretamente a `Colaborador.usuario`. A classificação regular recusa essa associação. `app/core/credenciais.py:324` |

O booleano novo dispensa alteração no inventário de máscara, cujo padrão não abrange `alias_ativo`. `bin/sombra_regras_pessoais.py:184`, `bin/sombra_regras_pessoais.py:192`

## 14 defeitos a plantar

| Nº | Trecho literal e mutação | RED esperado |
|---:|---|---|
| 1 | `if username is not None and password is not None:` → acrescentar `request is None and`. `app/core/signals.py:119` | `test_admin`, `app/api/tests/test_login_campos.py:168` |
| 2 | `nome_normalizado=nome.casefold()` → `grafia=nome`. `app/core/signals.py:104` | `test_site` e `test_alias_recusas_e_nomes_de_outra_conta`, `app/api/tests/test_login_campos.py:165`, `app/colaboradores/tests/test_contas_setores_escritor.py:189` |
| 3 | Último `return None` do resolvedor → `return nome`. `app/core/signals.py:110` | As quatro portas passam a aceitar o alias retirado. `app/api/tests/test_login_campos.py:136` |
| 4 | Apagar `UserModel().set_password(password)`. `app/core/signals.py:122` | A contagem do hash de recusa falha. `app/api/tests/test_login_campos.py:145` |
| 5 | Apagar `or sum(c.isdecimal() for c in nome) == 11`. `app/core/signals.py:102` | `test_MORDE_cpf_senha_em_json_entra`, `app/api/tests/test_login_campos.py:70` |
| 6 | `if conta is None or conta.setor_id == 'CAMPO':` → `if conta is None:`. `app/core/signals.py:106` | `test_campo_nao_autentica`, `app/api/tests/test_login_campos.py:48` |
| 7 | Apagar o bloco `if re.fullmatch(r'(DP\|SUP\|GER\|TI\|CAMPO)[0-9]+', nome, re.IGNORECASE):`. `app/colaboradores/services/contas_setores.py:350` | `test_alias_recusas_e_nomes_de_outra_conta`, `app/colaboradores/tests/test_contas_setores_escritor.py:189` |
| 8 | `select_for_update().get_or_create(pk=1)` → `get_or_create(pk=1)`. `app/colaboradores/services/contas_setores.py:53` | `test_alias_mesmo_nome_serializado`, `app/colaboradores/tests/test_contas_setores_escritor.py:846` |
| 9 | Remover a operação `AddConstraint` de nome `conta_um_alias_ativo`. `app/colaboradores/migrations/0065_alias_da_conta.py:32` | `test_alias_restricoes_do_banco`, `app/colaboradores/tests/test_contas_setores_escritor.py:252` |
| 10 | `update(alias_ativo=False)` → `update(alias_ativo=False, tipo='alias')`. `app/colaboradores/services/contas_setores.py:373` | `test_alias_preparacao_trilha_e_rollback`, `app/colaboradores/tests/test_contas_setores_escritor.py:218` |
| 11 | Antes do retorno de `tirar_alias`, acrescentar `User.objects.filter(pk=usuario.pk).update(username=conta.codigo)`. `app/colaboradores/services/contas_setores.py:374` | `test_alias_e_codigo_conservam_sessao_e_tokens`, `app/core/tests/test_senha_da_conta_de_gestao.py:258` |
| 12 | Apagar `@transaction.atomic` dentro de `_ato`. `app/colaboradores/services/contas_setores.py:185` | `test_alias_preparacao_trilha_e_rollback`, `app/colaboradores/tests/test_contas_setores_escritor.py:218` |
| 13 | `self.instance.pk and nome != self.instance.username` → `not self.instance.pk and nome != self.instance.username`. `app/core/admin.py:123` | `test_r5_admin_permite_dona_salvar_o_proprio_nome`, `app/colaboradores/tests/test_contas_setores_escritor.py:181` |
| 14 | Apagar `.exclude(dona__contaequipe__setor_id='CAMPO')`. `app/colaboradores/migrations/0065_alias_da_conta.py:6` | `test_migration_alias_semeia_legada_e_recusa_divergencia`, `app/colaboradores/tests/test_contas_setores_escritor.py:796` |

### Testes antigos ajustados [nao verificado]

- O teste dos 33 direitos agora percorre os atos de alias e termina entrando pelo código oficial. `app/colaboradores/tests/test_contas_setores_escritor.py:65`
- O caso da tela passa a usar o código com caixa trocada depois da redefinição de senha. `app/core/tests/test_contas_setores_tela.py:58`
- O teste de edição administrativa conserva a aceitação do mesmo nome e acrescenta as recusas de alteração. `app/colaboradores/tests/test_contas_setores_escritor.py:181`

**Certificação:** RED, mutantes, suíte e migration permanecem [nao verificado]. Cabe à sessão executá-los e ao verificador conferir o diff. [nao verificado]

LEI-AKITA: origem=app/core/signals.py:101 e app/colaboradores/services/contas_setores.py:343, testemunha=NomeReservadoConta, RED=R1 a R11, quem-mais-le=_em_preparacao, /admin/ e Contas e setores, juizes novos=0, padrao=Single Writer Principle.

PERGUNTAS DE LEI: 0.

## 29/12 23:07 · sessao fd929de00a4b · UNIFORMES · leitura · origem=Code

RESUMO: achado | falta 5 | proximo: corrigir as travas e reforçar os REDs | onde: app/colaboradores/services/uniformes.py:39

A cópia não contém o repositório Git. Hash, contagem do diff, execução dos testes e fotos do navegador [nao verificado]. [nao verificado]

## A. Decisões

- **D-1 — feito.** Os três modelos, as restrições e o padrão de Exigente estão presentes. `app/colaboradores/models.py:269,1162-1204`
- **D-2 — feito.** Migration aditiva, oito peças, modelo histórico, `bulk_create` e espera de trava de 4 segundos na ida e na volta. `app/colaboradores/migrations/0065_uniformes.py:6-54`
- **D-3 — diferente.** As transações existem, mas `Colaborador.objects.select_for_update()` viola a porta única de trava da casa. Usar `trava_na_ordem` e reler. A trava do pedido também precisa ter o modelo explícito para passar na catraca existente. `app/colaboradores/services/uniformes.py:39,65`; `app/chamados/tests/test_e1_v7_catracas.py:116-132`
- **D-3b — feito.** Repetição, encerramento, salto de etapa e motivo em branco tratados. `app/colaboradores/services/uniformes.py:63-95`
- **D-3c — diferente.** A validação de atividade e tamanho antecede a devolução do pedido existente. Um pedido aberto pode deixar de ser mostrado após desativação da peça. Conferir o existente sob trava antes de validar uma nova abertura. `app/colaboradores/services/uniformes.py:46-56`
- **D-3d — feito.** Peça usada protegida, cadastro sem rota de exclusão e trilhas de peça e Exigente. `app/colaboradores/models.py:1181`; `app/colaboradores/urls.py:8-15`; `app/colaboradores/services/uniformes.py:111-114`; `app/colaboradores/services/estrutura.py:129-175`
- **D-4 — feito.** Vínculo do dia, cadastro como reserva, posto nulo e gravação definitiva no pedido. `app/colaboradores/services/uniformes.py:42-59`
- **D-5 — feito.** Recorte central aplicado à leitura, aos atos, ao pedido repetido e à última entrega da gaveta. `app/colaboradores/services/uniformes.py:30-65`; `app/colaboradores/views_uniformes.py:106-108`
- **D-6 — feito.** Direitos existentes, recusa por conta de campo, proteção no servidor e botões condicionais. `app/colaboradores/services/uniformes.py:21-27,80-100`; `app/templates/colaboradores/uniformes/_gaveta.html:11-24`
- **D-7 — diferente.** O juiz e o registro estão prontos. A frase de autorização não foi localizada no CORTES.md desta cópia. Falta o registro pela sessão, conforme exige o selo. `app/core/juizes.py:771`; `app/colaboradores/services/uniformes.py:117-120`; `bin/tests/test_juiz_novo_tem_corte.sh:41-44`
- **D-8 — feito.** Leitura compartilhada, relacionamentos e feriados em lote, ordenação correta. Quantidade efetiva de consultas [nao verificado]. `app/colaboradores/services/uniformes.py:123-152`
- **D-9 — diferente.** Tela funcionalmente montada, mas introduz bloco `<style>` próprio contra a decisão de reutilizar o estilo da casa. Reaproveitar o padrão existente de botão em envio. `app/templates/colaboradores/uniformes/lista.html:4-8,11-49`
- **D-9b — feito.** Histórico, autoria, horário, última entrega, próximo passo e recusa na gaveta. `app/templates/colaboradores/uniformes/_gaveta.html:5-24`
- **D-9c — feito.** Histórico ordenado pelo encerramento e paginado de 50 em 50. `app/colaboradores/services/uniformes.py:129,141-142`; `app/colaboradores/views_uniformes.py:89`
- **D-9d — diferente.** A busca exibe o posto cadastral, embora o pedido use o vínculo do dia. Pode oferecer uma pessoa cujo posto efetivo está fora do recorte. Filtrar e exibir pelo posto efetivo, com carregamento em lote. `app/colaboradores/views_uniformes.py:143-145`; `app/templates/colaboradores/uniformes/_pedir.html:13`; `app/colaboradores/services/uniformes.py:42-45`
- **D-10 — feito.** Peça opcional, normalização da busca por CPF, chip e limpar. `app/core/filtro.py:37,51,189,215-219,248-304`
- **D-11 — feito.** Caixa, campo oculto, preservação da marca e declaração de consumo. `app/templates/colaboradores/posto_form.html:118-126`; `app/colaboradores/views.py:1074-1081`; `app/core/configuracao_efeito.py:111`
- **D-12 — feito.** Parâmetro opcional, pílula de Pedidos, cor por atraso e guarda anterior à consulta. `app/colaboradores/views.py:2872,2903,3075-3080`; `app/colaboradores/services/uniformes.py:21-33,146-152`
- **D-13 — feito.** Menu após Benefícios VA/VT, com variável protegida e endereço resolvido no processador. `app/templates/base.html:245-246`; `app/core/context_processors.py:48-53`
- **D-14 — feito.** Os três templates existentes alterados têm guardas que permitem a ausência das variáveis novas. Renderização com código antigo [nao verificado]. `app/templates/base.html:246`; `app/templates/colaboradores/posto_form.html:118-126`; `app/templates/core/_filtro_campos.html:117-124`
- **D-15 — feito.** Máscara, isenções e registro dos três modelos na porta de cadastro. `bin/sombra_regras_pessoais.py:92,221-227`; `app/core/portas.py:94,486-488`
- **D-16 — feito.** Nenhuma palavra proibida localizada nos textos fixos da tela de Uniformes. `app/templates/colaboradores/uniformes/lista.html:9-50`; `app/templates/colaboradores/uniformes/_pedir.html:1-21`; `app/templates/colaboradores/uniformes/_pecas.html:1-19`; `app/templates/colaboradores/uniformes/_gaveta.html:1-24`

## B. RED

| RED | Estado | Constatação |
|---|---|---|
| R1 | Existe | Transições, repetição, salto, motivo, atividade e tamanho. `app/colaboradores/tests/test_uniformes.py:56-111` |
| R2 | Existe | Duas conexões PostgreSQL, PIDs distintos, concorrência em Pedir e Separar. `app/colaboradores/tests/test_uniformes.py:320-385` |
| R3 | Fraco | Testa rollback somente em Separar. Falta conferir a propriedade estado/último passo nas demais operações. `app/colaboradores/tests/test_uniformes.py:113-120` |
| R4 | Existe | Calendário, feriados, ausência de município, transferência e limite do prazo. `app/colaboradores/tests/test_uniformes.py:122-149` |
| R5 | Fraco | Falta POST HTTP fora do recorte e teste de pedido sem posto ou inativo com pessoa invisível. A verificação do botão Recusar usa pedido já encerrado. `app/colaboradores/tests/test_uniformes.py:167-175,189-213` |
| R6 | Fraco | Compara 1 e 500 na leitura, mas falta confrontar PDF, painel real e lista no mesmo cenário com estados misturados. `app/colaboradores/tests/test_uniformes.py:215-243,280-300` |
| R7 | Existe | CPF, peça, chip, limpar e filtro sem declaração de peça. `app/core/tests/test_contract_filtro_universal.py:369-380` |
| R8 | Existe | Preservação sem oculto, liga, desliga, autoria e trilha. `app/colaboradores/tests/test_uniformes.py:245-262` |
| R9 | Fraco | O teste da base antiga renderiza sem `user` autenticado no contexto. A retirada da guarda pode passar porque o menu inteiro fica oculto. `app/colaboradores/tests/test_uniformes.py:312-317`; `app/templates/base.html:112,246` |
| R10 | Fraco | Exercita quatro combinações de casca/largura, mas intercepta o redirecionamento. A verificação de corte mede a tabela principal, sem medir a gaveta. `app/colaboradores/tests/test_smoke_uniformes.py:58-68,91-94,104-154` |

Resultado da execução de R1 a R10 [nao verificado].

## C. Defeitos reais, por gravidade

1. **Bloqueador de suíte.** A trava direta de `Colaborador` e a trava cuja raiz é `recorte(user)` são alcançadas pela catraca que exige zero travas indevidas ou de modelo não resolvido. Corrigir ambas no serviço. `app/colaboradores/services/uniformes.py:39,65`; `app/chamados/tests/test_e1_v7_catracas.py:116-132,387-390`
2. **Bloqueador de registro.** A autorização textual do juiz novo precisa entrar no CORTES.md pela sessão. `app/core/juizes.py:771`; `bin/tests/test_juiz_novo_tem_corte.sh:41-44`
3. **Corrida entre Pedir e encerramento.** O pedido existente é consultado como aberto e relido depois somente pelo PK. Se for encerrado nesse intervalo, a resposta pode trazer um pedido fechado como repetição de abertura. `app/colaboradores/services/uniformes.py:46-56,65-76`
4. **Recorte na seleção de pessoa.** A busca em Pedir pode oferecer uma pessoa que o ato posteriormente rejeita por causa do posto do vínculo vigente. `app/colaboradores/views_uniformes.py:143-145`; `app/colaboradores/services/uniformes.py:42-45`
5. **Teste de concorrência precisa acompanhar a correção da trava.** A porta oficial usa `FOR NO KEY UPDATE`, mas o observador do teste procura `FOR UPDATE`. `app/chamados/models.py:3315`; `app/colaboradores/tests/test_uniformes.py:348-352`
6. **Estilo próprio na tela.** Há CSS novo específico de Uniformes para os estados dos botões. `app/templates/colaboradores/uniformes/lista.html:4-8`

Conferências adicionais:

- Trava fora de transação: não localizada nas portas de Uniformes. `app/colaboradores/services/uniformes.py:36,63,80,86,92,98`
- Vazamento de pedidos por posto: não localizado na leitura ou nos atos. `app/colaboradores/services/uniformes.py:30-33,55,65,124`
- Consulta em laço: não localizada na leitura principal. `app/colaboradores/services/uniformes.py:124-140`
- Queda de template existente com código velho: não localizada por inspeção. `app/templates/base.html:246`; `app/templates/colaboradores/posto_form.html:123`; `app/templates/core/_filtro_campos.html:117`
- Palavra proibida fixa na tela: não localizada. `app/templates/colaboradores/uniformes/lista.html:10-45`

## D. Defeitos a plantar

Os 16 trechos originais foram conferidos e aparecem uma única vez nos respectivos arquivos. A queda dos testes é prevista por leitura [nao verificado]. [nao verificado]

```text
01 | app/colaboradores/services/uniformes.py:89 | return _passar(user, pk, 'entregue', ('separado',)) | return _passar(user, pk, 'entregue', ABERTOS) | test_passos_repetidos_e_encerrado:60
02 | app/colaboradores/services/uniformes.py:71 | motivo = (motivo or '').strip() | motivo = motivo or '' | test_recusar_nos_dois_estados_e_motivo:85
03 | app/colaboradores/services/uniformes.py:48 | if colab.situacao != 'ativo' or not peca.ativa: | if not peca.ativa: | test_atividade_e_tamanho_so_na_entrada:110
04 | app/colaboradores/services/uniformes.py:50 | if tamanho not in (peca.tamanhos or ['']): | if False: | test_atividade_e_tamanho_so_na_entrada:93
05 | app/colaboradores/services/uniformes.py:39 | Colaborador.objects.select_for_update() | Colaborador.objects.all() | test_dois_pedidos:365
06 | app/colaboradores/services/uniformes.py:65 | recorte(user).select_for_update(of=('self',)) | recorte(user).all() | test_dois_separar:375
07 | app/colaboradores/services/uniformes.py:75 | pedido.save(update_fields=['estado']) | pedido.save(update_fields=['tamanho']) | test_passos_repetidos_e_encerrado:72
08 | app/colaboradores/services/uniformes.py:119 | range(1, (hoje - pedido_em).days + 1) | range(0, (hoje - pedido_em).days + 1) | test_prazo_posto_congelado:130
09 | app/colaboradores/services/uniformes.py:135 | p.posto.municipio if p.posto else None | None | test_prazo_posto_congelado:139
10 | app/colaboradores/services/uniformes.py:136 | p.dias_uteis > p.peca.prazo_dias_uteis | p.dias_uteis >= p.peca.prazo_dias_uteis | test_prazo_posto_congelado:141
11 | app/colaboradores/services/uniformes.py:143 | not (p.posto and p.posto.exigente), p.criado_em, p.pk | p.criado_em, p.pk | test_leitura_queries_e_ordem:231
12 | app/colaboradores/services/uniformes.py:125 | PassoPedidoUniforme.objects.select_related('autor') | PassoPedidoUniforme.objects.all() | test_leitura_queries_e_ordem:229
13 | app/core/filtro.py:304 | return vals_limpando(_campos(leitor)) | return vals_limpando(CAMPOS) | test_peca_chips_limpar_e_cpf:380
14 | app/colaboradores/views.py:1074 | if 'exigente_presente' in request.POST: | if True: | test_exigente_trilha:255
15 | app/templates/base.html:246 | {% if navbar_uniformes_url %} | {% if 1 %} | test_menu_guardado_e_cascas:314 (após reforço do R9)
16 | app/colaboradores/services/uniformes.py:32 | Q(posto__ativo=True, posto__in=get_postos_visiveis(user)) | Q(posto__ativo=True) | test_recorte_gaveta_pdf_e_ato:204
```

Os testes citados estão em `app/colaboradores/tests/test_uniformes.py`, exceto o 13, que está em `app/core/tests/test_contract_filtro_universal.py:369-380`.

## E. Teto

Estimativa pela leitura, com as contagens iniciais fornecidas no pedido.

| | Informado hoje | Saldo | Acréscimo estimado | Total estimado |
|---|---:|---:|---:|---:|
| Produto | 640 | 60 | 30–55 | 670–695 |
| Testes | 588 | 12 | 45–75 | 633–663 | [nao verificado]

Estimativa [nao verificado].

**Produto provavelmente cabe. Testes precisam recuperar de 33 a 63 linhas das já escritas**, sobretudo aproveitando os cenários de concorrência, recorte e navegador existentes. `app/colaboradores/tests/test_uniformes.py:151-385`; `app/colaboradores/tests/test_smoke_uniformes.py:104-178`

A próxima volta deve começar pelas duas travas, pela correção de R2 e pelo teste da base antiga. `app/colaboradores/services/uniformes.py:39,65`; `app/colaboradores/tests/test_uniformes.py:314,349`

## 29/12 23:06 · sessao 819ab3b1c43e · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · leitura · origem=Code

RESUMO: achado | rotas [nao verificado] | casos [nao verificado] | proximo: conferir a cópia em leitura | onde: [nao verificado]

Não executei os comandos exigidos. Portanto, a conferência da cópia, o censo de rotas e o dimensionamento permanecem pendentes. [nao verificado] [nao verificado]

PERGUNTAS DE LEI: [nao verificado]

## 29/12 23:06 · sessao 6d0360fbf889 · UI-RESCISAO-V2 · leitura · origem=Code

RESUMO: achado | mesma classe sim | segura 2 | proximo: encerrar sem pouso e registrar | onde: CLAUDE.md:277 [nao verificado]

### 1. Mesma classe? Sim.

- **x_1, bloqueio 2:** “O dia mostrado fica congelado na abertura do formulário.”
- **x_2, bloqueio 2:** “Pode apresentar ontem no aviso e gravar hoje.”

A classe é a divergência entre o ato anunciado e o ato executado, agora restrita à janela de versões misturadas. Dispara o laço por classe. `CLAUDE.md:222-226`

### 2. Motivo com 201 letras

- **Aceita:** o formulário não limita o tamanho e o juiz verifica apenas se o motivo está vazio. `app/templates/colaboradores/_desligar_form.html:10`, `app/colaboradores/services/desligamento.py:91`
- **Gravação:** o PostgreSQL recusa o campo de 200 caracteres. A exceção desfaz a transação inteira. Nada do desligamento fica gravado. `app/colaboradores/models.py:351`, `app/colaboradores/services/desligamento.py:161,240,268`
- **No ar:** x_2 identifica o defeito como herdado do cadastro. Confirmação independente da base [nao verificado].
- **Segura o pouso:** sim, porque o defeito alcança a porta nova da fatia. `CLAUDE.md:167-171` [nao verificado]
- **Conserto mínimo:** duas linhas após a validação do motivo vazio, recusando `len(motivo) > 200` com mensagem simples. `app/colaboradores/services/desligamento.py:93`
- **Teste:** ampliar R3 para enviar 201 letras pelas duas telas, exigir recusa e conferir o registro intacto. Conferir também a aceitação de 200 letras. `app/folha/tests/test_rescisao_ato_unico.py:154`

### 3. Janela entre merge e recarga

Pelo x_3, o servidor anterior já usa o dia do clique. O aviso antigo de bloqueio imediato era verdadeiro nesse caso. A comparação com `main` está [nao verificado], pois a cópia não contém metadados Git.

A gravação continua igual, mas o aviso novo pode anunciar uma data ou um agendamento incorreto enquanto o servidor antigo ainda atende. A divergência constitui regressão no aviso. `app/templates/core/_dialogo.html:229-235`, `bin/deploy.sh:4-8`

**Segura o pouso:** sim. O item obrigatório de confirmação fica comprometido. `CLAUDE.md:167-171` [nao verificado]

Conserto integral dentro do teto [nao verificado]. O destino é registrar a pendência.

### 4. Teto

| Medida | Aval x_4 | Consumido |
|---|---:|---:|
| Voltas após a primeira leitura | 1 | 1, pela sequência x_1 → x_2 |
| Linhas de produto | 140 | 134 no x_3 |
| Linhas de teste | 320 | 318 no x_3 | [nao verificado]

Contagem atual de linhas [nao verificado]. A validação custa duas linhas de produto, mas outra volta excede o aval. `CLAUDE.md:277-281`

O aval declara impacto de pouso de zero colaboradores e zero minutos. A quantidade realmente atingida pelos defeitos, por competência, está [nao verificado]. `CLAUDE.md:263-269` [nao verificado]

### 5. Decisão

**DECIDIDO PELA LEI — encerrar a fatia sem pouso, registrar a trava de 200 caracteres na origem e a pendência da janela de publicação | contestável.** `CLAUDE.md:270-272,277-281` [nao verificado]

## 29/12 23:06 · sessao 317f55510b38 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 16 | proximo: plano em vaga de leitura | onde: app/colaboradores/services/contas_setores.py:315

**DIVERGENCIA**

Nenhuma regra viva contrariada sem emenda identificada. O escritor único permanece preservado (app/core/portas.py:472-481).

**ENTRADA-DE-OBRA — CLAUDE.md:255-284**

- (a) Parcialmente. Já dá, tira, passa e desfaz postos. Falta criar conta com pessoa num ato único (app/core/views_supervisao_campo.py:138-175).
- (b) Nenhuma mudança de cálculo prevista. Os atos atingem cadastro e acesso. O impacto declarado é zero (app/core/portas.py:88-90, x_1_aval.txt:3).
- (c) Não cabe em aviso, lista ou cadastro existente. A criação e a vinculação são atos separados hoje (app/core/views_contas_setores.py:612-621).
- (d) Nenhuma dependência de juiz em unificação encontrada. Existe dependência de escritor compartilhado com a peça B (app/core/portas.py:475).
- (e) Sim. 450 linhas de produto, 500 de teste e duas voltas (x_1_aval.txt:21). [nao verificado]

**OBSERVACAO — conferência item por item**

1. Supervisores. Reusar cargas e motivos existentes. O selecionado inicial é estado da tela (app/core/views_supervisao_campo.py:51-74).
2. Postos dele. Reusar a leitura coletiva de equipes e donos (app/core/views_supervisao_campo.py:19-48).
3. Postos. Preservar a partição completa e distinguir contadores gerais dos filtrados. Incluir empresa na busca, exigida pelo caso de origem e ausente hoje (app/core/views_supervisao_campo.py:33-36, app/docs/LEIS-UI.md:12).
4. Arrastar. Manter os mesmos donos esperados por posto e os botões equivalentes (app/core/views_supervisao_campo.py:115-123).
5. Gaveta do posto. Preservar as permissões existentes (app/core/views_painel_campo.py:124).
6. Rapidez. Hoje a gravação bloqueia toda a tela e descarta novo clique. É necessária uma fila ordenada, preservando a recusa do servidor (app/templates/core/partials/_supervisores_script.html:160-162).
7. Confirmação. Usar `hxConfirmar` para lotes acima de 20. Desfazer continua condicionado à elegibilidade e à última alteração (app/templates/core/_dialogo.html:172, app/core/views_supervisao_campo.py:170-172).
8. Habilitar. A situação de afastamento deve vir da autoridade existente, inclusive na busca e na conferência do ato. A situação bruta do cadastro é insuficiente (app/colaboradores/services/situacao_exibida.py:53-80).
9. Quem só vê. Preservar o universo atual do computador e a distinção entre ver e editar. O recorte móvel permanece próprio (app/core/views_painel_campo.py:90-120, app/colaboradores/services/estrutura.py:426-434).
10. Gaveta. A retirada da volta e a cura do Dia a dia estão autorizadas expressamente (app/docs/LEIS.md:139, app/docs/BACKLOG.md:3086).
11. Barra. Contar bloqueados dentro do universo dos supervisores. Bloqueados sem posto continuam disponíveis pela busca de habilitação (app/core/views_supervisao_campo.py:61-74, x_1_aval.txt:12).
12. Aparência. Reusar componentes da casa. O sinal apagado com motivo explícito foi pedido no aval (app/docs/LEIS-UI.md:39, x_1_aval.txt:4).
13. EMENDA. A criação nesta tela e eventual rota necessária ao item 8 estão liberadas. Permanece o escritor único e a recusa de destinatário inválido (app/docs/CORTES.md:3572-3574, x_1_aval.txt:17).
14. VEZ. A construção depende da peça B construída. O pouso depende dela no ar. Ordem expressamente autorizada (x_1_aval.txt:19). [nao verificado]
15. QUEM E COMO. Mão única correta. Incluir censo fechado, conferência da amostra e ambas as cascas nos selos de front (.claude/skills/fila-e-dossie/SKILL.md:34, .claude/skills/front-ui/SKILL.md:16).
16. A linha própria F3 no BACKLOG precisa entrar junto dos documentos previstos pelo aval (x_1_aval.txt:1).

**3 — Plano da sessão**

- (1) Entrada e teto conformes. (2) Plano conforme, incluindo contrato, censo e padrão no dossiê (.claude/skills/fila-e-dossie/SKILL.md:34).
- (3) Ordem conforme. (4) Transação única e portas existentes conformes (x_1_aval.txt:19, app/core/portas.py:472-481).
- (5) Rito conforme. Explicitar provas de endereços antigos, consultas constantes, conflito entre donos e ambas as cascas (app/docs/CORTES.md:2692, app/core/tests/test_supervisao_campo.py:409-500).
- (6) Medida sem bloqueio conforme. (7) Sonda somente leitura conforme. (8) Documentos conformes, acrescidos do BACKLOG (x_1_aval.txt:10,22-23).

**4 — Proibido.** Compatível. Nenhum arquivo fechado ao construtor parece necessário. Nem migration nem alteração de `crons.py`, `models/`, `.git*` ou instrumentos protegidos (.claude/skills/codex-e-agentes/SKILL.md:37-40).

**5 — Escritor das contas**

- Reusar `criar_conta`, `_definir_pessoa`, `estrutura.ligar_conta` e `_ato`. Falta integrar criação e vínculo sob uma revisão, transação e trilha (app/colaboradores/services/contas_setores.py:178-193,315-368).
- Reativar por `agir_credencial`, conservando a pessoa conferida e recusando mudança de situação. A busca precisa incluir bloqueados elegíveis (app/colaboradores/services/contas_setores.py:398-430, app/core/views_contas_setores.py:459-465).
- `_codigo` hoje consome a sequência. Falta previsão sem consumo e conferência do código confirmado. A peça B retira a praça obrigatória, conforme anexo x_2, item 8. Implementação da peça B [nao verificado] (app/colaboradores/services/contas_setores.py:105-145).

**6 — Seguram o pouso (x_1_aval.txt:21-23)** [nao verificado]

- Posto mudando de dono sem ordem.
- Posto dado a destinatário recusado pela porta.
- Conta criada sem a pessoa correspondente.
- Criação ou habilitação indevida por quem não tem permissão.
- Número errado em qualquer quadro.
- Clique perdido.
- Regressão de comportamento existente, caso de origem ou demais provas obrigatórias.
- Portões do rito, inclusive certificação, leitura final e peça B no ar (CLAUDE.md:175-177, x_1_aval.txt:19-20).

**NAO VERIFICADO:** situação atual da produção, medida de latência, desenho externo, código futuro da peça B e registro local dos dois cortes mais recentes. Os 216 postos ativos e cinco com dono são os números informados no anexo.

## 29/12 23:00 · sessao 5bf6147511cb · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir os dois bloqueios e rodar a suite inteira | onde: app/templates/folha/gestao.html:191

### 1. Aval, item por item

- **(1) Cumprido.** Hora cinza, data e ano quando necessários, avisos no title e uso da foto mais antiga. `app/folha/views_gestao.py:319`
- **(2) Cumprido.** Saíram os dois Raio-X, Mais, legenda e os três quadros. Motivo, Situação e Dias permanecem como informações da pessoa. O endereço com saldo conserva uma etiqueta removível. `app/folha/views_gestao.py:337`, `app/templates/folha/_gestao_barra.html:7`
- **(3) Cumprido.** Seis blocos ordenados, grade de larguras iguais, zeros inertes e tabela abaixo. `app/templates/folha/_gestao_lista.html:7`
- **(4) Cumprido.** Ver em colunas à direita e Situação somente em colunas. `app/templates/folha/_gestao_empresa.html:9`, `app/folha/views_gestao.py:304`
- **(5) Cumprido.** PDF de 128 × 30 px acompanha o bloco e desaparece em colunas. `app/templates/core/_filtro_campos.html:138`
- **(6) Cumprido pelo código.** As três formas recebem a classe e a L9 foi emendada. `app/templates/core/_btn_pdf.html:34`, `app/docs/LEIS-UI.md:118`
- **(7) Parcial — bloqueio 1.** Se a geração termina e a releitura do histórico falha, o erro é silenciado. A versão anterior pode continuar aparecendo como vigente na gaveta após a geração da nova. `app/templates/folha/gestao.html:191`
- **(8) Parcial — bloqueio 2.** Quem edita e vê Folha, mas não acessa Configurações, perde o caminho direto que tinha para Rubricas. As portas antigas existem, mas perderam a entrada pela Folha habitual. `app/folha/views_gestao.py:239`, `app/core/views_config.py:35`, `app/templates/core/config/hub.html:58`

### 2. Os seis blocos

- Somam Falta resolver em cada empresa e em Todas, sem Responsável escolhido. Com Responsável escolhido, somam a pílula dele, conforme D-3. A conta é a mesma de `recortar`. `app/folha/retrato_folha.py:1078`, `app/folha/tests/test_gestao_folha.py:149`
- Os números informados no caso de origem somam 336. A conferência com a foto real permanece [nao verificado].
- `tipo` antigo abre o primeiro bloco correspondente e desaparece dos filtros. `aberto` explícito prevalece. Bloco vazio fica recolhido. Busca, Entram e Rescisão mostram a lista direta. `app/folha/views_gestao.py:79`, `app/folha/views_gestao.py:266`
- `saldo` continua restringindo pessoas e pode ser retirado pela etiqueta Dias. `app/folha/retrato_folha.py:552`, `app/templates/folha/_gestao_barra.html:7`

### 3. PDF

- Bloco aberto leva todos os tipos dele e todas as páginas. Recolhido leva o recorte integral. O endereço antigo é normalizado pela tela antes de construir o PDF. `app/folha/views_gestao.py:309`, `app/folha/tests/test_gestao_folha.py:839`
- O papel lê os mesmos filtros e identifica o motivo correto. `app/folha/views_retrato.py:418`, `app/folha/views_retrato.py:443`

### 4. Histórico

- O juiz continua sendo `anotar_vigencia` e `so_vigentes`. O segundo SELECT busca todas as tentativas das competências representadas, inclusive fora das 200 primeiras. Nenhuma versão antiga é eleita por causa do corte. `app/folha/services/exportacoes.py:17`, `app/folha/models.py:305`
- As palavras vale, substituída e invalidada seguem D-7b. Sem cópia aparece sem link. `app/folha/services/exportacoes.py:29`, `app/templates/folha/_gestao_txts.html:25`
- **Fila 1.** No histórico geral falta desempate por PK antes do limite. Num empate na fronteira das 200, a competência pode desaparecer da lista se a vigente ficar fora da primeira consulta. `app/folha/services/exportacoes.py:14`, `app/folha/models.py:322`

### 5. Permissão

- Histórico exige `ver_folha`. Empresa inexistente, inativa ou de diagnóstico recebe 404 na consulta individual. O seletor de empresas é geral. `app/folha/views_gestao.py:375`, `app/colaboradores/queries.py:83`
- As duas rotas de download continuam exigindo `ver_folha`. A exposição das tentativas anteriores é a autorizada no item 7. `app/folha/views.py:668`, `app/folha/views.py:961`

### 6. Trocas parciais

- A troca comum preserva o campo de busca. Pedidos cruzados são protegidos por `hx-sync` e pela comparação do XHR. `app/templates/folha/gestao.html:7`, `app/templates/folha/gestao.html:85`
- **Fila 2.** Quando PDF ou Situação entra ou sai por troca parcial, `replaceWith` destrói os campos, podendo perder foco, digitação pendente e clique. A troca de modo pelo link normal faz navegação inteira. `app/templates/folha/gestao.html:100`, `app/templates/folha/_gestao_empresa.html:9`

### 7. Botão PDF

- A regra vence a azul, inclusive no hover, preserva o estado desligado e não altera padding, altura ou tamanho de fonte. Afeta somente a classe PDF. `app/static/css/hasner-ponto.css:368`, `app/static/css/hasner-ponto.css:389`, `app/static/css/hasner-ponto.css:554`
- Medição em todas as telas, barra escura, impressão e celular [nao verificado].

### 8. Rubricas

- O Voltar funciona para Configurações ou Folha, conforme o direito existente. `app/templates/folha/rubricas_quadro.html:4`
- A combinação de direitos que causa o bloqueio 2 é possível e consta do teste. Quantas contas reais a possuem [nao verificado]. `app/folha/tests/test_gestao_atalhos.py:149`

### 9. Entre merge e recarga

- As chaves novas dos templates são opcionais e as rotas já existem. Não identifiquei quebra por variável ou rota ausente nessa combinação. Execução dessa transição [nao verificado]. `app/templates/core/_filtro_campos.html:117`, `app/folha/urls.py:24`

### 10. Conta e teto

- Pela alteração fornecida, o cálculo, a classificação, a gravação e o nome canônico do TXT foram preservados. `app/folha/views.py:269`, `app/folha/views.py:341`, `app/folha/export.py:590`
- Histórico sem consulta por linha. O teste exige duas consultas tanto para uma quanto para cinco competências. `app/folha/tests/test_gestao_folha.py:422`
- Teto informado de 198/220 linhas de produto e 349/350 de teste. A cópia não contém metadados Git para conferência independente [nao verificado]. [nao verificado]

### 11. Testes e prova [nao verificado]

- Os três testes acertados acompanham a mudança de interface e conservam as verificações centrais de aprovação, reabertura e PDF. `app/folha/tests/test_gestao_atos.py:148`, `app/folha/tests/test_smoke_gestao_atos.py:49`, `app/folha/tests/test_retrato_pdf.py:363`
- **Fila 3.** O teste auxiliar de Situação passou a recalcular as contagens diretamente, e a sonda de clique passou a ler o href. Houve redução pontual de cobertura da interface. `app/folha/tests/test_gestao_situacao.py:74`, `app/folha/tests/test_smoke_gestao_folha.py:206`
- O x_4 informa a queda dos 14 defeitos, incluindo m9 e m13 na segunda rodada. O motivo exato de cada falha, sem os erros completos, permanece [nao verificado].
- O x_9 informa 178 testes da Folha e 121 de fonte verdes. Suite inteira do novo topo ainda pendente [nao verificado]. [nao verificado]

## 29/12 22:59 · sessao 50719966a313 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: voltar ao dono, suíte inteira no topo novo, bateria de selos e leitura final | onde: app/colaboradores/services/desligamento.py:213,268

### 1. Data envelhecida

- O conserto fecha o ponto 1 de x_6 com o servidor atualizado. Qualquer data preenchida em página de ontem provoca recusa, mesmo quando ainda seria futura. Vale nas duas telas. `app/colaboradores/services/desligamento.py:213-215`
- Data vazia no cadastro também provoca recusa após a virada. Na gaveta, continua obrigatória. `app/folha/views_rescisao.py:211`

### 2. Confirmação ausente

- Página nova com JavaScript funciona. Sem JavaScript, envia `confirmado` vazio e recebe recusa. Com o script antigo em memória, a função ausente impede o envio. `app/templates/colaboradores/_desligar_form.html:6-8`
- **Fila 1.** Pedido sem o campo permanece aceito. Conserva a compatibilidade com o cadastro antigo, inclusive sua falha anterior de confirmação, e alcança a porta nova. Nenhuma página nova normal omite esse campo. `app/colaboradores/services/desligamento.py:212-217`, `x_6_laudo_final.md`, item 3.

### 3. Correspondência entre aviso e ato

- Espaços comuns nas extremidades, barra vertical e acentos conferem. A comparação é do texto inteiro. Data vazia no cadastro representa hoje. `app/templates/core/_dialogo.html:229-235`, `app/colaboradores/services/desligamento.py:65,91,214`
- **Fila 2.** JavaScript `trim()` e Python `strip()` diferem para alguns caracteres Unicode. A divergência provoca recusa. `app/templates/core/_dialogo.html:230`, `app/colaboradores/services/desligamento.py:214`
- **Bloqueio 1.** Motivo com 201 letras passa pelo formulário, pela confirmação e pelo juiz, mas ultrapassa o campo de 200 caracteres do PostgreSQL. A gravação falha sem tratamento dessa exceção. Defeito herdado do cadastro que agora alcança a gaveta. `app/templates/colaboradores/_desligar_form.html:10`, `app/colaboradores/models.py:351`, `app/colaboradores/services/desligamento.py:91,217-219,240,268`, `app/config/settings/saas.py:85`

### 4. Recuperação após recusa

- A gaveta devolve a posição atualizada com a mensagem de recusa e formulário vazio. O cadastro retorna à edição com mensagem de erro. Basta preencher novamente e confirmar. `app/folha/views_rescisao.py:218-222`, `app/templates/folha/_rescisao_previa.html:10`, `app/colaboradores/views.py:1750`, `app/core/respostas.py:173-195`
- **Fila 3.** Alterar campos por Tab continua possível. Mudança da data ou do motivo conferido provoca recusa. `app/templates/core/_dialogo.html:159,231,276`, `app/colaboradores/services/desligamento.py:213`

### 5. Clique duplo

- **Fila 4.** A sonda nas duas larguras é inconclusiva na gaveta. Todos os retângulos do botão começam fora da área visível. A gaveta nasce deslocada horizontalmente e tem transição de abertura. As medidas não comprovam a posição final. `x_4_prova.txt:13-18`, `app/templates/core/_drawer_generico.html:4,22`
- No servidor, repetição de desligamento efetivado é recusada e agendamento idêntico não grava novamente. `app/colaboradores/services/desligamento.py:64,164-181,237-239`
- **Fila 5.** Enter segurado continua podendo responder à confirmação, cujo foco nasce no Sim. `app/templates/core/_dialogo.html:195`

### 6. Confirmação da casa

- A caixa desconectada do documento passa a cancelar em todas as telas. Bater ponto conserva sua exceção. As demais mudanças específicas dependem de `data-desligamento`. `app/templates/core/_dialogo.html:184,249-252,272-276`, `app/templates/ponto/bater_ponto_v2.html:359`

### 7. Comboio e permissões

- O encaixe está coerente. A Folha abre a rota existente de rescisão, e o novo POST devolve a posição ao mesmo conteúdo da gaveta. `app/templates/base.html:141`, `app/folha/views_gestao.py:243`, `app/folha/urls.py:13-24`, `app/templates/colaboradores/_desligar_form.html:5`
- Visibilidade e permissões são conferidas novamente sob trava. TXT continua exigindo `editar_folha`. O executor permanece único. `app/folha/views_rescisao.py:184-215,289-298`, `app/colaboradores/services/desligamento.py:161-181`
- A regra de TXT e HE permanece conforme o diff fornecido. Sem TXT usa a saída vigente e a consulta em lote. `app/folha/services/rescisao.py:49-82`, `app/folha/services/rescisao_veredito.py:112,151-154`
- A comparação independente com a base pelo Git ficou [nao verificado]. A cópia não contém metadados Git.

### 8. Testes [nao verificado]

- Os seis defeitos foram capturados por R3 e R6 segundo o placar. A alteração individual plantada e sua mensagem de falha estão [nao verificado]. `x_4_prova.txt:3-9`
- Navegador e banco usam o mesmo formato de confirmação. R3 também confere que a recusa preserva o registro. `app/folha/tests/test_rescisao_ato_unico.py:72,164-166,244,257`
- **Fila 6.** R6 intercepta o envio. Continua faltando prova integral de navegador até banco. `app/folha/tests/test_rescisao_ato_unico.py:228-231`
- **Fila 7.** Linha de aviso ao DP pendente. `x_6_laudo_final.md`, item 6.

### 9. Merge, recarga e volta atrás

- A rota ausente esconde o formulário da gaveta antes da recarga. `app/templates/folha/_rescisao_posicao.html:102-105`
- **Bloqueio 2.** Cadastro com template novo e servidor antigo, inclusive após reversão, pode apresentar ontem no aviso e gravar hoje. O servidor anterior ignora `confirmado`. O conserto depende do código Python atualizado. `app/templates/core/_dialogo.html:229-235`, `app/colaboradores/views.py:1750-1752` (base, x_1).
- **Fila 8.** Página antiga recebendo a gaveta nova impede o envio silenciosamente. `app/templates/colaboradores/_desligar_form.html:6`

Suíte inteira do topo novo, bateria de selos e leitura final ainda pendentes. `x_9_suite.txt:5` e [nao verificado]. [nao verificado]

## 29/12 22:54 · sessao b4989bc59b4f · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda de classificação abaixo | onde: app/chamados/services/resolver.py:191 e app/chamados/juizes.py:1628

## A. De onde podem sair os 51

Inconsistências por posto conta **furos de batida na ata**. A Resolver conta **chamados com ação atribuída**, descontando competências já entregues. São universos diferentes. `app/ponto/worklist.py:11-76`, `app/chamados/services/resolver.py:42-56`, `app/chamados/services/resolver.py:191-196`.

Pelo anexo x_2, os 449 chamados se repartem em 238 para Resolver, 160 para Cobrar e 51 ausentes dos dois lados. A composição dos 51 permanece [nao verificado].

| Diferença | Exemplo hipotético | Código |
|---|---|---|
| Chamado arquivado | Turno incompleto silenciado até uma data futura. | `app/chamados/services/verbos.py:48-51` |
| Chamado histórico | Turno incompleto cujo prazo de arquivamento venceu. | `app/chamados/services/verbos.py:13-15` |
| Competência entregue | Saída faltante em competência com TXT vigente ou marcada como paga fora do sistema. | `app/chamados/juizes.py:2798-2837`, `app/folha/services/competencia_paga.py:58-62` |
| Fotografia desatualizada | Chamado acionável ausente da fotografia, enquanto a ata já mostra o furo. | `app/chamados/services/resolver_lavrado.py:20-46`, `:109-136` |
| Período | Furo anterior ao período inicial da Resolver. | `app/chamados/views_resolver.py:125-139` |
| Dia desconhecido | A worklist encontrou a data em `pendentes`, mas o juiz da data devolveu `None`. | `app/ponto/worklist.py:59-65`, `app/core/filtro.py:206-212` |
| Posto diferente | Escala ativa aponta para posto A e cadastro atual aponta para posto B. | `app/ponto/worklist.py:55-57`, `app/chamados/services/resolver.py:59-70` |
| Empresa selecionada | Furo de uma pessoa da empresa B quando a Resolver está filtrada pela empresa A. | `app/chamados/services/resolver.py:105-109` |

**Eliminações importantes para a contagem específica dos 51:**

- Período, busca, empresa selecionada e posto selecionado foram retirados na sonda anterior. Portanto, esses filtros não explicam os 51 daquela execução. `app/chamados/views_resolver.py:114-139`, anexo x_1.
- Os dois módulos da worklist, `turno_aberto` e `entrada_bloqueada_turno_aberto`, pertencem ao motivo Batida e são acionáveis. `app/chamados/catalogo/premissa.py:22`, `app/chamados/catalogo/modulos.py:207-210`, `app/chamados/catalogo/natureza.py:18-38`.
- Ambas as fontes usam os estados `aberto`, `em_analise` e `registrado`. O estado `registrado`, isoladamente, não exclui um chamado da Resolver. `app/chamados/catalogo/motor.py:24`, `app/ponto/worklist.py:46-48`, `app/chamados/services/painel.py:153-155`, `app/chamados/services/verbos.py:44-52`.
- Não existe exclusão automática de empresas inativas nem de pessoas sem posto na montagem integral da lista Resolver. `empresas_visiveis()` limita as opções do filtro. A worklist também aceita posto vazio. `app/chamados/views_resolver.py:114-123`, `app/chamados/services/resolver.py:59-70`, `app/colaboradores/queries.py:83-92`, `app/ponto/worklist.py:96`.
- O vínculo fora da vigência é examinado pelo leitor da célula utilizado pela worklist. `app/escala/services/leitor_celula.py:524-530`, `app/ponto/worklist.py:23-25`.

Os **104 sem correspondência no mesmo dia e posto** constituem outra comparação do anexo x_2. A divergência de posto ou de dia pode explicar parte desse número, mesmo quando o chamado aparece na Resolver. `app/ponto/worklist.py:55-76`, `app/chamados/services/resolver.py:59-70`, `:95-102`.

## B. Quando a ausência seria defeito

O juiz que responde se alguém precisa agir sobre determinado dia é `tarefa_do_dia`, C19. Ele identifica a ação, o responsável e a porta disponível. `app/chamados/services/tarefa_do_dia.py:1-27`, `:45-58`, `:1300-1311`.

| Causa | Julgamento pelo código |
|---|---|
| Fotografia omite chamado que a leitura viva considera acionável e cuja competência não foi entregue | Candidato direto a defeito da Resolver. `app/chamados/services/lista_resolver_lavrada.py:138-155` |
| Arquivado ou histórico | Exclusão prevista, mas pode esconder um problema ainda pendente. O arquivamento preserva o furo e a apuração. `app/chamados/management/commands/arquivar_prescritos.py:1-7` |
| Competência entregue | Exclusão prevista da lista. Ainda pode existir uma correção que dependa do DP. A própria Resolver encaminha o contador à Central. `app/chamados/views_resolver.py:38-40`, `:288-291` |
| Isenção de ponto, competência trancada sem toque posterior ou marco ainda não vencido | Nenhuma ação exigível segundo o C19. `app/chamados/services/tarefa_do_dia.py:229-257`, `:325-327` |
| Ausência aguardando documento ou decisão | Existe ação do colaborador ou do administrador, respectivamente. `app/chamados/services/tarefa_do_dia.py:328-336` |

Uma diferença importante é a resposta validada cujo efeito ainda falta. O C19 prevê a tarefa `materializar`, atribuída ao **sistema**. Mandar o colaborador responder novamente seria inadequado. `app/chamados/services/tarefa_do_dia.py:184-192`.

Quantos dos 51 ainda exigem ação humana ou do sistema? [nao verificado].

## C. As 35 perguntas nas disputas fechadas

### O caminho que permite fechar antes de gravar

**Encontrei a condição que permite esse estado.**

1. O materializador seleciona perguntas com validação, instante de resposta e sem carimbo de materialização. `app/chamados/services/materializacao.py:2445-2458`.
2. O C6 considera a pergunta morta assim que encontra a validação vigente. `app/chamados/juizes.py:1626-1629`.
3. O C7 permite fechar a disputa quando nenhuma pergunta está viva e nenhuma resposta aguarda veredito. `app/chamados/models.py:2149-2158`.
4. A própria cauda do materializador utiliza o C7 para fechar a disputa. `app/chamados/services/materializacao.py:2348-2379`.
5. O fechamento dispara o S144, que tenta carimbar as perguntas restantes somente quando o juiz confirma a materialização de fato. Uma reprovação deixa a pergunta sem carimbo. `app/chamados/signals.py:162-183`, `app/chamados/services/materializacao.py:2621-2634`.

Portanto, uma disputa pode fechar por **veredito** mesmo quando a validação ainda não produziu o efeito esperado. `app/chamados/juizes.py:1628`, `app/chamados/models.py:2313`.

Existe uma proteção posterior para a resposta de hora cuja gravação foi recusada com motivo registrado. Ela devolve a validação ao administrador e pode reabrir a disputa. Isso tem escopo específico. `app/chamados/services/validacao.py:199-208`, `:248-270`, `:874-897`.

### Motivos de fechamento registrados

| Motivo | Significado |
|---|---|
| `veredito` | C6 e C7 liberaram o fechamento. |
| `vazia` | A disputa não tinha perguntas ao fechar. |
| `admin_encerra` | Administrador encerrou perguntas com motivo registrado. |
| `desligamento` | Encerramento pela cascata do desligamento. |
| `competencia_trancada` | Fechamento autorizado pela competência trancada. |
| Vazio | Fechamento legado sem motivo estruturado registrado. |

Fonte dos seis estados: `app/chamados/models.py:2024-2056`. A migração admite o legado vazio. `app/chamados/migrations/0049_disputa_motivo_fechamento.py:15`.

### Pode ter dinheiro em jogo?

**Pode.** Uma validação que não gerou a batida esperada pode deixar o turno incompleto. O catálogo de recusas reconhece inclusive situações em que o turno incompleto deixa de contar horas ou abonos. `app/chamados/catalogo/recusa.py:78-84`.

Há também situações em que:

- A batida esperada já existe e a validação não precisa criar outra. `app/chamados/juizes.py:830-865`.
- A resposta é uma escolha que resolve sem produzir batida. `app/chamados/services/materializacao.py:2514-2517`.
- A gravação foi recusada para preservar a marcação existente. `app/chamados/services/materializacao.py:969-980`.
- Falta conferir a data ou o tipo da marcação, corrigir o cadastro ou aguardar a solução de Declarado × Gravado. `app/chamados/services/materializacao.py:2218-2250`, `app/chamados/services/explicador.py:113-148`.

Quantas das 35 efetivamente provocaram pagamento a menor? [nao verificado].

### Onde aparece hoje

- **Central, modal do fio do colaborador, detalhes do chamado.** O explicador exibe “Já validada”, “Não gravado”, a causa e quem resolve. `app/chamados/services/fio.py:685-711`, `app/templates/chamados/partials/modal_fio.html:483-491`.
- **Histórico do fio.** Mostra a informação de disputa fechada. `app/templates/chamados/partials/modal_fio.html:422-428`.
- **Painel situacional, aba Falta materializar.** O relatório seleciona disputas abertas, portanto exclui as 35 perguntas em disputas fechadas. `app/colaboradores/views.py:3378-3387`, `app/chamados/relatorios_disputa.py:47-50`.
- **Administração de disputas.** Também lista somente as abertas. `app/chamados/views_disputa_admin.py:43-50`.

Uma tela que reúna exatamente o estoque das 35 perguntas fechadas sem materialização [nao verificado].

## D. Sonda de classificação

Para E, a ordem exclusiva será competência paga na fonte da tela, outro motivo, fora do universo vivo, sem verbo, arquivado, histórico, divergências entre a fotografia e a leitura viva. O saldo entra em `sem_causa`. As regras vêm de `app/chamados/services/resolver.py:42-56`, `:112-115`, `:182-196`.

Para D, a sonda usa o motivo de fechamento registrado, a competência do dia da pergunta e o juiz oficial de exportação K6. O mês corresponde à janela da competência da empresa atual. `app/chamados/models.py:2053-2056`, `app/chamados/juizes.py:373-377`, `app/ponto/services/fechamento.py:2011-2018`, `app/folha/export.py:724-762`.

Ela também conta testemunhas de materialização e recusas registradas, usando os leitores da casa. `app/chamados/juizes.py:765-768`, `app/chamados/services/materializacao.py:921-934`, `:2627-2633`.

O prazo máximo programado é de 52 segundos. O tempo efetivo em produção está [nao verificado]. O invólucro `wraps` apenas captura os argumentos entregues à função real que separa os casos pagos.

```python
# CENTRAL-DE-ACAO-LISTA-F5
# bash bin/sonda_leitura.sh <arquivo.py>
# Entrada: bin/sonda_leitura.sh:239
# Leitura executada pelo shell Django.

import signal
from collections import Counter
from functools import lru_cache
from time import monotonic
from types import SimpleNamespace
from unittest.mock import patch

inicio = monotonic()


def limite(signum, frame):
    raise SystemExit("Prazo atingido. Sonda incompleta.")


signal.signal(signal.SIGALRM, limite)
signal.setitimer(
    signal.ITIMER_REAL,
    max(0.001, 52 - (monotonic() - inicio)),
)

from django.db import connection, transaction
from django.db.models import Count, Q
from django.utils import timezone

from chamados.catalogo.modulos import (
    MOTIVO_BATIDA,
    motivo_do_modulo,
)
from chamados.catalogo.recusa import traduzir_recusa
from chamados.juizes import (
    _dia_de_turno_da_pergunta,
    _pergunta_materializada_de_fato,
    chamados_de_folha_paga,
    pergunta_respondida,
)
from chamados.models import (
    DecisaoPergunta,
    DisputaSupervisao,
    PerguntaDisputa,
)
from chamados.services import resolver, resolver_lavrado
from chamados.services.materializacao import (
    ACAO_PAR_RECUSADO_NO_FECHO,
    perguntas_prontas_da_disputa,
)
from chamados.services.verbos import ARQUIVADO, HISTORICO
from chamados.views_resolver import _leitura_get
from colaboradores.queries import empresas_visiveis
from core.models import LogAuditoria
from folha.export import competencia_entregue
from ponto.services.fechamento import competencia_do_fato
from ponto.worklist import coletar_gaps_dp, agrupar_por_posto


@lru_cache(maxsize=None)
def exportada(empresa_id, mes, ano):
    # app/folha/export.py:724
    return int(competencia_entregue(empresa_id, mes, ano))


def contar_d(agora):
    # Mesmo universo da sonda anterior.
    # app/chamados/services/materializacao.py:2450
    prontas = perguntas_prontas_da_disputa(
        SimpleNamespace(perguntas=PerguntaDisputa.objects.all())
    )

    abertas = Q(disputa__fechada_em__isnull=True)
    saldo = prontas.aggregate(
        total=Count("pk"),
        abertas=Count("pk", filter=abertas),
        disputas_abertas=Count(
            "disputa_id", filter=abertas, distinct=True
        ),
    )

    fechadas = list(
        prontas.filter(disputa__fechada_em__isnull=False)
        .select_related(
            "disputa__colaborador__empresa",
            "disputa__chamado",
            "chamado_destino",
            "celula",
        )
        .prefetch_related("decisoes")
    )

    assert len(fechadas) == saldo["total"] - saldo["abertas"]

    print(
        f"D universo_total={saldo['total']}"
        f" abertas={saldo['abertas']}"
        f" disputas_abertas={saldo['disputas_abertas']}"
        f" fechadas={len(fechadas)}"
        f" disputas_fechadas={len({p.disputa_id for p in fechadas})}",
        flush=True,
    )

    motivos = dict(DisputaSupervisao.MOTIVOS_FECHAMENTO)
    grupos = Counter()
    evidencias = Counter()
    recusas = Counter()

    for p in fechadas:
        d = p.disputa
        motivo = d.motivo_fechamento

        # app/chamados/models.py:2053-2056
        if not motivo:
            motivo = "legado_sem_motivo"
        elif motivo not in motivos:
            motivo = "motivo_desconhecido"

        # Conversa nao tem competencia de turno.
        # app/chamados/juizes.py:373
        dia = _dia_de_turno_da_pergunta(p)

        if dia is None:
            mes, ano, entregue = 0, 0, -1
        else:
            mes, ano = competencia_do_fato(d.colaborador, dia)
            entregue = (
                exportada(d.colaborador.empresa_id, mes, ano)
                if d.colaborador.empresa_id is not None
                else -1
            )

        grupos[motivo, ano, mes, entregue] += 1

        # Valida a leitura atual do ato e a testemunha real.
        # app/chamados/models.py:5161
        # app/chamados/juizes.py:765
        leitura = DecisaoPergunta.composta(p, agora=agora)

        evidencias["validacao_vigente"] += int(
            leitura.validada_em is not None
        )
        evidencias["resposta_com_texto_vigente"] += int(
            pergunta_respondida(leitura)
        )
        evidencias["juiz_confirma_materializacao"] += int(
            _pergunta_materializada_de_fato(p, agora=agora)
        )
        evidencias["pendencia_admin_registrada"] += int(
            bool(p.pendencia_admin)
        )

        # app/chamados/catalogo/recusa.py:96
        if p.recusa_motivo.strip():
            codigo, _, _ = traduzir_recusa(p.recusa_motivo)
            recusas[codigo] += 1
        else:
            recusas["SEM_MOTIVO_REGISTRADO"] += 1

    ids = [p.pk for p in fechadas]

    # Trilhas existentes. Conta perguntas distintas.
    # app/chamados/services/materializacao.py:921-934
    # app/chamados/services/materializacao.py:2627-2633
    auditoria = LogAuditoria.objects.filter(
        modelo="PerguntaDisputa",
        objeto_id__in=ids,
    )

    for acao in (
        "veto_competencia_do_fato",
        ACAO_PAR_RECUSADO_NO_FECHO,
    ):
        n = (
            auditoria.filter(acao=acao)
            .order_by()
            .values("objeto_id")
            .distinct()
            .count()
        )
        print(f"D trilha_{acao}={n}", flush=True)

    for (motivo, ano, mes, entregue), n in sorted(grupos.items()):
        print(
            f"D motivo={motivo} ano={ano} mes={mes}"
            f" exportada={entregue} n={n}",
            flush=True,
        )

    for chave, n in sorted(evidencias.items()):
        print(f"D {chave}={n}", flush=True)

    for codigo, n in sorted(recusas.items()):
        print(f"D recusa={codigo} n={n}", flush=True)

    assert sum(grupos.values()) == len(fechadas)


def contar_e(agora):
    # Worklist real.
    # app/ponto/worklist.py:38-76
    gaps, sem_class = coletar_gaps_dp()
    agrupado = agrupar_por_posto(gaps)

    ids_gaps = {
        pk for _, _, _, _, pks in gaps for pk in pks
    }

    empresas = list(empresas_visiveis())
    leitura, _, _, _ = _leitura_get(
        {"ver_todos": "1"},
        agora=agora,
        empresas=empresas,
        legado=True,
    )

    # Mesmo recorte da sonda anterior.
    assert not leitura["entradas"]
    assert not leitura["empresa"]

    # Captura os casos ANTES da separacao dos entregues.
    # A funcao original continua executando normalmente.
    # app/chamados/services/resolver.py:191
    with patch.object(
        resolver,
        "separar_entregues",
        wraps=resolver.separar_entregues,
    ) as separacao:
        dados, integral = resolver_lavrado.fila(
            leitura["entradas"],
            leitura["empresa"],
            None,
            agora,
            user=None,
            empresas=empresas,
        )

        if dados is None:
            dados = resolver.fila(
                leitura["entradas"],
                leitura["empresa"],
                None,
                agora,
                user=None,
            )

        assert separacao.call_count == 1
        fonte = separacao.call_args.args[1]

    casos = {
        c["chamado"].pk: c
        for c in fonte
        if c["chamado"] is not None
    }

    por_lado = {
        lado: {
            c["chamado"].pk
            for c in resolver.do_quadro(
                dados["vivos"], lado, MOTIVO_BATIDA
            )
            if c["chamado"] is not None
        }
        for lado in resolver.LADOS
    }

    ids_resolver = por_lado[resolver.RESOLVER]
    ids_cobrar = por_lado[resolver.COBRAR]
    ausentes = ids_gaps - (ids_resolver | ids_cobrar)

    print(
        f"E gaps={sum(b['total'] for b in agrupado)}"
        f" chamados={len(ids_gaps)}"
        f" resolver={len(ids_gaps & ids_resolver)}"
        f" cobrar={len(ids_gaps & ids_cobrar)}"
        f" ausentes={len(ausentes)}"
        f" sem_classificar={len(sem_class)}"
        f" leitura_lavrada={int(integral is not None)}",
        flush=True,
    )

    # Consulta integral da particao viva.
    # Preserva os creditos entre pai e chamado-destino.
    # app/chamados/services/resolver.py:42-56
    verbos = {}
    lados_vivos = resolver.chamados_por_lado(
        agora, verbos=verbos
    )

    # Somente ausentes que o juiz vivo considera acionaveis.
    candidatos = ausentes - casos.keys()
    candidatos_vivos = resolver.casos_de_chamado({
        pk: lados_vivos[pk]
        for pk in candidatos
        if pk in lados_vivos
    })

    vivos_por_id = {
        c["chamado"].pk: c for c in candidatos_vivos
    }

    # Mesmo juiz do dia e K10 da montagem original.
    # app/chamados/services/resolver.py:95-102, 172-179
    if candidatos_vivos:
        dias = resolver._com_dia(candidatos_vivos)
        pagos_vivos = chamados_de_folha_paga(
            [c["chamado"] for c in candidatos_vivos],
            agora=agora,
            dias=dias,
        )
    else:
        pagos_vivos = set()

    ordem = (
        "folha_paga_na_fonte",
        "outro_motivo_na_fonte",
        "fora_do_universo_vivo",
        "sem_verbo",
        "arquivado",
        "historico",
        "lavra_ausente_outro_motivo_vivo",
        "lavra_ausente_folha_paga_viva",
        "lavra_ausente_acionavel_vivo",
        "sem_causa",
    )

    contagem = Counter()

    for pk in ausentes:
        caso = casos.get(pk)
        vivo = vivos_por_id.get(pk)

        if caso is not None:
            if caso["folha_paga"]:
                causa = "folha_paga_na_fonte"
            elif caso["motivo"] != MOTIVO_BATIDA:
                causa = "outro_motivo_na_fonte"
            else:
                causa = "sem_causa"

        elif pk not in verbos:
            causa = "fora_do_universo_vivo"

        elif verbos[pk] is None:
            causa = "sem_verbo"

        elif verbos[pk] == ARQUIVADO:
            causa = "arquivado"

        elif verbos[pk] == HISTORICO:
            causa = "historico"

        elif integral is not None and vivo is not None:
            if motivo_do_modulo(
                vivo["chamado"].modulo_origem
            ) != MOTIVO_BATIDA

[truncado em 20000 de 21426 caracteres]

## 29/12 22:51 · sessao 8bdafc2317ba · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/chamados/tests/test_resolver_conversa.py:104

**Diff entregue:** 19 linhas inseridas, 2 removidas, zero linhas de produto. Teto de 20 respeitado. Apenas os dois testes solicitados foram alterados. `git diff --numstat` conferido. [nao verificado]

**RED esperado [não verificado por execução]:**

- **G03** — remover `_exige_acesso` (`app/chamados/views_resolver.py:594`). O envelope agora pertence à conta autenticada. A linha 104 do teste receberá 200 em vez de 404.
- **G12** — substituir `transaction.atomic()` por `if True` (`app/chamados/views_resolver.py:603`). A linha 221 confirma a leitura dentro da falha. A linha 227 deverá cair porque o carimbo persiste.

A prova anterior de falha na renderização foi preservada (`app/chamados/tests/test_resolver_conversa.py:203`).

**Outros testes:** nenhum identificado como obsoleto na classe. Os testes de leitura efetiva já confirmam o recibo (`app/chamados/tests/test_resolver_conversa.py:74`, `:133`, `:195`, `:238`).

Certificação dos REDs e da suíte pendente pelo Code. [nao verificado]

## 29/12 22:50 · sessao a3b3d45e9d72 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: certificação pela sessão | onde: app/folha/views_gestao.py:93

**Cura entregue**

- D-1 aplicada em `app/folha/views_gestao.py:93`.
- D-2 aplicada com leitura única de `motivo_aberto` em `app/folha/views_gestao.py:303`.
- D-3 aplicada em `app/templates/folha/_gestao_barra.html:7`.

A busca nos dois arquivos não encontrou outra ocorrência ofensora aos contratos (`app/chamados/tests/test_contract_status_literal.py:41` e `app/core/tests/test_selo_volta_ao_contexto.py:288`).

**Teto pelo diff contra a BASE**

| Arquivo | Entram | Saem |
|---|---:|---:|
| app/folha/views_gestao.py | 4 | 3 |
| app/templates/folha/_gestao_barra.html | 1 | 1 |
| **Produto** | **5/8** | **4** |
| **Testes** | **0/0** | **0** | [nao verificado]

**Dois defeitos a plantar**

1. `app/folha/views_gestao.py:93`  
   Trocar `m |= {'aberto': esta_aberto}` por `m['aberto'] = esta_aberto`.  
   Derruba `test_nenhuma_tupla_literal_de_status_fora_do_catalogo` (`app/chamados/tests/test_contract_status_literal.py:50`).

2. `app/templates/folha/_gestao_barra.html:7`  
   Trocar `{% for dia in saldo_ativo %}`, `{{ dia.href }}` e `{{ dia.rotulo }}` pelas respectivas formas com `p`.  
   Derruba `test_templates_leem_a_volta_pela_tag` (`app/core/tests/test_selo_volta_ao_contexto.py:412`).

RED de origem registrado em x_2. Mutantes, suíte e comportamento no navegador [não verificado]. Nenhuma suíte ou compilação executada. [nao verificado]

## 29/12 22:49 · sessao b9cb80561a64 · O280 · construtor · origem=Code

RESUMO: achado | proximo: verificação independente, RED e mutantes | onde: app/ponto/calculador/dia_e_pares.py:16

## Entrega

- Juiz `vao_da_jornada` registrado, com herança inclusiva de seis horas. `app/ponto/turnos.py:394`, `app/core/juizes.py:217`.
- Porta nova em memória, carga em lote e recorte por competência após o julgamento. `app/ponto/calculador/dia_e_pares.py:16`, `:104`.
- Opção exclusiva de teto de 26 horas no pareador. `app/ponto/turnos.py:1194`.
- DIFF com `--dia-e-pares-v3`. `app/ponto/management/commands/diff_calculador.py:61`.
- Bateria R1–R6 escrita e pino A6 identificado como testemunha do legado. `app/ponto/tests/test_o280_bateria_da_lei.py:2359`, `:6445`, `app/ponto/tests/test_s5b_porta_unica.py:49`.

### Teto

| Arquivo | Linhas adicionadas |
|---|---:|
| `ponto/turnos.py` | 84 |
| `ponto/calculador/dia_e_pares.py` | 118 |
| `core/juizes.py` | 1 |
| `ponto/management/commands/diff_calculador.py` | 17 |
| **Produto** | **220/220** |
| `ponto/tests/test_o280_bateria_da_lei.py` | 136 |
| `ponto/tests/test_s5b_porta_unica.py` | 24 |
| **Teste** | **160/160** | [nao verificado]

Contagem conferida pelo `git diff --numstat` contra a base indicada, incluindo separadamente as 118 linhas do arquivo novo, ainda não rastreado. `git diff --check` sem apontamentos.

## Os 20 casos pela lei

Resultados esperados inscritos na bateria. Execução [nao verificado].

| Caso | Dia e resultado pela lei | Teste | [nao verificado]
|---|---|---|
| 01. Origem | Dia 20, **364 + 290 = 654 min** | `test_o280_bateria_da_lei.py:6498` |
| 02. Madrugada | Dia 20, 525 min | `:6499` |
| 03. Madrugada | Dia 19, 523 min | `:6500` |
| 04. Virada | Dia 20, 360 min | `:6501` |
| 05. Vão inferior a 6 h | Dia 20, 540 min e 1 s | `:6502` |
| 06. Seis horas exatas | Dia 20, 540 min | `:6503` |
| 07. Seis horas e 1 s | Dia 20, 240 min. Dia 21, 299 min e 59 s | `:6504` |
| 08. Vão zero | Dia 20, 300 min, dois blocos | `:6505` |
| 09. Entrada nova comprovada | Dia 20, 360 min. Dia 21, 240 min | `:6506` |
| 10. Troca de vínculo | Dia 20, 240 min. Dia 21, 300 min | `:6508` |
| 11. Partido | Dia 20, 480 min, dois blocos | `:6509` |
| 12. Plantão | Dia 20, 900 min | `:6511` |
| 13. Saída disputada | Aberto, zero minutos fechados | `:6512` |
| 14. Ata invertida | Dia 20, 419 min | `:6513` |
| 15. Aberto anterior | Dia 20 aberto. Dia 21, 240 min | `:6514` |
| 16. Saída órfã | Zero pares fechados, pendência | `:6516` |
| 17. Degenerado | Até 60 s, sobra. 61 s, par | `:6518` |
| 18. Teto absoluto | 26 h, 1.560 min. 26 h + 1 s, aberto | `:6521` |
| 19. Teto cadastral | Dia 20, 1.020 min e aviso | `:6524` |
| 20. Competência | Dia 20, 480 min, inclusive com repetição e ordem invertida | `:6525` |

## 18 defeitos a plantar

A coluna RED identifica o teste que deve derrubar cada mutante. A morte dos mutantes ainda está [nao verificado]. [nao verificado]

| Nº | Arquivo e trecho literal | Troca | RED |
|---:|---|---|---|
| 1 | `turnos.py:402` — `vao > 21600` | `vao >= 21600` | 06 |
| 2 | `turnos.py:402` — `vao > 21600` | `vao > 21601` | 07 |
| 3 | `turnos.py:400` — `if vao < 0:` | `if vao <= 0:` | 08 |
| 4 | `turnos.py:402` — `entrada_nova or vinculo_anterior != vinculo_novo or` | Apagar ambas as exceções | 09, 10 |
| 5 | `turnos.py:1871` — `if intra_max_s == 0:` | Apagar a guarda e seu `continue` | 11 |
| 6 | `dia_e_pares.py:86` — `sorted(_pares_marcados(t))` | `()` | 01, 12, R3 |
| 7 | `dia_e_pares.py:69` — `if dia in recusadas or novo in recusadas or motivo == 'aberto':` | `if motivo == 'aberto':` | 11 recusa, 13 |
| 8 | `turnos.py:1419` — atribuição de `t` pelo papel da ata | Usar somente `(getattr(b, "tipo", "") or "").upper()[:1]` | 14 |
| 9 | `dia_e_pares.py:73` — `anterior = inicio, dia, s, dono` | `anterior = inicio, dia, s or e, dono` | 15 sem prova |
| 10 | `dia_e_pares.py:80` — `if e is None:` | Acrescentar par com entrada fictícia uma hora antes da saída | 16 |
| 11 | `turnos.py:139` — `dur_s <= DURACAO_ECO_SEG` | `dur_s < DURACAO_ECO_SEG` | 17 |
| 12 | `turnos.py` — `ENVELOPE_FECHO_SEGUNDOS = 26 * 3600` | `27 * 3600` | 18 |
| 13 | `dia_e_pares.py` — `papel_por_minuto=papel, jornada_v3=True` | `jornada_v3=False` | 19 |
| 14 | `dia_e_pares.py:74` — `if not ini <= dia <= fim:` | Recortar pela data local da entrada | 20 |
| 15 | `dia_e_pares.py:20` — `b.timestamp.astimezone(dt.timezone.utc)` | Acrescentar `.replace(second=0, microsecond=0)` | 05, 07, 17 |
| 16 | `dia_e_pares.py:114` — `celulas_do_periodo(ids, lo, hi)` | Consultar individualmente dentro de laço por pessoa | R4 |
| 17 | `diff_calculador.py:78` — `if o.get('dia_e_pares_v3'):` | Apagar o desvio e seu retorno | R5 |
| 18 | `turnos.py:1194` — `jornada_v3=False` | `jornada_v3=True` | R6 |

## Achado e pendências

- A porta nova delega a geometria aos juízes existentes, que ainda possuem leituras de constantes do legado. A ausência absoluta de import transitivo do v2 merece conferência em `app/ponto/turnos.py:1755` e `app/escala/utils.py:307`.
- Igualdade dos leitores atuais, custo da batida e do recálculo, dinheiro, espelho, TXT, RED e suíte inteira permanecem [nao verificado]. [nao verificado]
- Pausa paga e janela de HE pertencem à fatia 3. A retirada das cópias legadas pertence à fatia 13, conforme D-12 do brief. O mapa fica com a sessão, conforme D-13.

**LEI-AKITA:** origem=`app/ponto/calculador/dia_e_pares.py:16`, testemunha=`parear_turnos`, `vinculo_do_dia` e `vao_da_jornada`, RED=R1–R6, quem-mais-le=`diff_calculador.py:63`, juízes novos=1, padrão=Single Source of Truth.

**Perguntas de lei: 0.**

## 29/12 22:46 · sessao 315389093193 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: rodar suite inteira do topo e repetir igualdade na sombra | onde: x_9_suite.txt:5 [nao verificado]

**Tetos cumpridos.** Produto com 40 adições e 18 remoções pelo diff fornecido. Teste com exatamente 200 linhas, conferido na cópia. Caiu o bloqueio da leitura anterior. (x_1_diff.patch:1, x_2_aval.txt:13, app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:200)

**1. Busca, filtros, números, ordem e paginação**

- Busca por nome e CPF, filtros por empresa, dia, posto e praça e catálogo usam campos presentes no caso leve. (app/chamados/services/resolver.py:105-148, app/core/filtro.py:153-218)
- Pílulas, entregues e dica de HE usam `lado`, `motivo` e `folha_paga`. (app/chamados/views_resolver.py:234-297, app/chamados/services/resolver.py:191-195)
- Ordem usa dia, abertura, PK do chamado, nome e PK da pessoa. Página corta os principais em 50. (app/chamados/services/resolver.py:198-214, app/chamados/views_resolver.py:330-347)
- `contados` usa todos os vivos das pessoas da página. `chave_contada` conserva chave, empresa, competência HE e PK da pessoa. (app/chamados/views_resolver.py:364-370, app/chamados/services/resolver.py:234-238)

**2. Fotografia única**

- A porta de produção executa as duas adaptações e a renderização em `REPEATABLE READ, READ ONLY`. (app/chamados/urls.py:31, app/chamados/views_resolver.py:303-311)
- Os testes novos usam `TransactionTestCase` e GET real. A comparação direta abre sua própria fotografia. (app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:22, app/chamados/tests/test_resolver_lavrado.py:97-111, app/chamados/tests/test_resolver.py:100-103)
- **Fila 1.** Referência ausente na primeira adaptação aciona leitura viva. Se a segunda devolver `None`, o `zip` lança `TypeError`. Nenhuma porta de produção exposta a essa corrida foi encontrada. (app/chamados/services/resolver_lavrado.py:75-78,142-157, app/chamados/views_resolver.py:303-329)

**3. Respostas**

- Permanecem o corte histórico, a igualdade do carimbo, o juiz da resposta e a conferência anterior ao filtro de motivo e à página. O texto usa a resposta já conferida. (app/chamados/services/resolver_lavrado.py:97-119,147-162)

**4. Outros leitores**

- Resolver, Meu dia e a comparação de testes são os leitores identificados. `_adaptar` tem as duas chamadas internas e a instrumentação do teste. (app/chamados/views_resolver.py:324,349, app/core/views_gestao_campo.py:80, app/chamados/tests/test_resolver_lavrado.py:57, app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:46-70)
- Publicação, reconciliação, cobrança e validação em massa conservam suas fontes próprias. (app/chamados/services/lista_resolver_lavrada.py:138-156, app/chamados/services/resolver_lavrado.py:43-45, app/chamados/views_cobrar.py:55-63,177,458-511)

**5. Consultas**

- Oito nas duas adaptações quando presentes as quatro referências. Para 500 pessoas, oito por página e 80 ao percorrer dez páginas, nas mesmas condições. (app/chamados/services/resolver_lavrado.py:59-74,142,156)
- **Fila 2.** Postos e praças são consultados novamente. O teste mede as adaptações de 52 pessoas. Total do GET e medição com 500 pessoas [nao verificado]. (app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:41-85)

**6. Defeitos plantados**

- M1–M6, M8 e M10 caíram nos testes esperados. M7 e M9 também caíram, com erros de execução cuja causa exata está [nao verificado]. N1 derrubou o teste da Meu dia, mas seu trecho literal está [nao verificado]. (x_4_prova.txt:2-13) [nao verificado]
- Falta o teste de desaparecimento de referência entre adaptações. A ausência atual é plantada antes do GET. Já consta na fila 1. (app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:184-200)

**7. Merge e recarga**

- Template recebe os casos completos, com os campos e tokens esperados. (app/chamados/views_resolver.py:348-370, app/templates/chamados/resolver.html:85-112)
- Coexistência efetiva dos processos durante a recarga [nao verificado].

**8. Meu dia**

- `universo` fornecido implica `leve=False` e `restrito=True`. Permanecem verbo, dia do fato, hora e preenchimento da resposta. (app/chamados/services/resolver_lavrado.py:86-92,106-116,142-147)
- O recorte continua limitado à equipe ativa dos postos do supervisor, excluindo seus próprios chamados. (app/colaboradores/services/estrutura.py:426-435, app/core/views_gestao_campo.py:54-108)
- Os serviços consumidos pela Meu dia recebem chamados completos. O verbo determina dono e validação, e o template exibe dia e hora da resposta. (app/core/views_gestao_campo.py:84-108, app/templates/core/_gestao_campo_meu_dia.html:23-29)
- Testes cobrem sigilo, igualdade, ausência de gravações e limites de consultas. (app/core/tests/test_gestao_campo.py:552-590,613-668)

**9. Sobras e fechamento**

- **Fila 3.** Documentação do módulo desatualizada quanto ao contrato leve e à Meu dia. Argumento `empresas` segue sem uso. (app/chamados/services/resolver_lavrado.py:1-6,122)
- Igualdade anterior à junção informa 223 páginas, 5.593 pessoas e zero diferenças. (x_8_igualdade.txt:1-11)
- Correção do relógio com 41 testes verdes. Suite inteira do topo e igualdade posterior à junção pendentes. (x_9_suite.txt:5-7, x_8_igualdade.txt:1-2) [nao verificado]
- Cinco comandos pedidos executados. `git grep` executado, mas a cópia não contém repositório Git. Censo completado com `grep` e `rg`. Hash independente [nao verificado].

## 29/12 22:46 · sessao e513eccee96e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: rodar a suite inteira do topo novo | onde: x_9_suite.txt:1 [nao verificado]

**1. Itens do corte**

- (1) Cumprido. Botão entre Colunas e Raio-X, mesmo estilo, ícone existente e sem número. `app/templates/chamados/painel_gestao.html:254`
- (2) Cumprido. Lê os filtros no clique e navega na mesma aba. `app/templates/chamados/painel_gestao.html:679`
- (3) Cumprido. Grava os sete filtros no endereço e retira os identificadores da pessoa e do chamado. `app/templates/chamados/painel_gestao.html:681`
- (4) Cumprido. Usa a permissão existente e testa presença e ausência do botão. `app/chamados/views.py:858`, `app/chamados/tests/test_resolver.py:147`
- Registro da etapa 3 cumprido pelo texto fornecido. Bloqueio anterior encerrado. `app/docs/BACKLOG.md:3074`, anexo x_6.

**2. Clique**

- Duas trocas de empresa, pílula acesa ou apagada, Arquivados, filtro por pessoa e busca ainda não enviada funcionam pela leitura direta dos campos. `app/templates/chamados/painel_gestao.html:461`, `app/templates/chamados/painel_gestao.html:681`
- Pedidos pendentes não interferem. Sem rede, o botão permanece habilitado e tenta navegar. `app/templates/chamados/painel_gestao.html:679`
- A Resolver mantém seu período inicial e usa a mesma fonte de empresas visíveis da Central. `app/chamados/views_resolver.py:124`, `app/chamados/services/painel.py:438`

**3. Volta**

- A view aceita os sete filtros gravados. A página restaurada da memória do navegador é recarregada. `app/chamados/views.py:842`, `app/static/pwa.js:431`
- O campo oculto da pessoa nasce vazio. A lista volta à primeira página. `app/templates/chamados/painel_gestao.html:152`, `app/templates/chamados/painel_gestao.html:686`
- O quadro lateral ainda pode abrir o primeiro chamado da lista, pelo comportamento existente. `app/templates/chamados/painel_gestao.html:504`
- `contexto_volta` e seus nomes legados podem alimentar o botão Voltar existente, mediante outro clique. A abertura automática da pessoa depende dos identificadores retirados. `app/core/respostas.py:38`, `app/templates/chamados/painel_gestao.html:12`, `app/templates/chamados/painel_gestao.html:489`

**4. Quem vê**

- Uma chamada à permissão por página cheia. Botão, função e destino protegidos pela mesma condição. O ramo parcial retorna antes dessa chamada. `app/chamados/views.py:856`, `app/templates/chamados/painel_gestao.html:254`, `app/templates/chamados/painel_gestao.html:678`

**5. Outros componentes e importação**

- Nenhuma alteração nos demais botões pelo diff fornecido. `x_1_diff.patch`, `app/templates/chamados/painel_gestao.html:261`
- O import de retorno é local à função. O teste que executa a view extraída da fonte usa o ramo parcial. `app/colaboradores/mixins.py:370`, `app/core/tests/test_selo_volta_ao_contexto.py:347`

**6. Merge e recarga**

- Com código antigo, o template novo omite o botão e a função pela ausência da variável de permissão. `app/templates/chamados/painel_gestao.html:254`, `app/templates/chamados/painel_gestao.html:678`

**7. Prova e tetos**

- **Fila 1.** O Chromium mede destino, endereço de origem, histórico e pedidos pendentes. Faltam retorno efetivo, desligamento da pílula e filtro por pessoa ativo. `app/chamados/tests/test_smoke_central_abre_resolver.py:55`
- **Fila 2.** Os nove vermelhos foram informados. Motivo individual das falhas [nao verificado].
- **Fila 3.** Foto da barra [nao verificado].
- Tetos respeitados pelo diff fornecido, 26 linhas de produto e 80 de teste. `app/templates/chamados/painel_gestao.html:254`, `app/chamados/views.py:858`, `app/chamados/tests/test_resolver.py:147`
- A suite inteira do novo topo continua pendente e segura o pouso. `x_9_suite.txt:1` [nao verificado]

## 29/12 22:43 · sessao 27a50da544cb · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: devolver excesso do teto ao dono e rodar suite do topo | onde: app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:201

**Bloqueio único — teto de testes.** São 201 linhas para um teto de 200. A leitura anterior registrava 199. A correção do relógio acrescentou duas linhas. Adotei a contagem literal do teto do aval. (`x_2_aval.txt:13`, `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:26-28,201`)

**1. Busca, filtros, números, ordem e paginação**

- Todos os campos necessários permanecem no caso leve. Empresa, dia, nome, CPF, posto e praça sustentam os filtros e o catálogo. (`app/chamados/services/resolver.py:105-148`, `app/core/filtro.py:153-218`)
- As pílulas usam `lado`, `motivo` e `folha_paga`. A dica de HE usa lado e motivo. (`app/chamados/views_resolver.py:234-297`, `app/chamados/services/resolver.py:191-195`)
- A ordem usa dia, abertura, PK do chamado, nome e PK da pessoa. A paginação corta os principais em 50. (`app/chamados/services/resolver.py:198-214`, `app/chamados/views_resolver.py:330-347`)
- `contados` conserva todos os casos vivos das pessoas da página. `chave_contada` mantém chave, competência HE, empresa e PK da pessoa. (`app/chamados/views_resolver.py:364-370`, `app/chamados/services/resolver.py:234-238`)

**2. Fotografia e referências ausentes**

- A porta de produção envolve ambas as adaptações e a renderização em `REPEATABLE READ, READ ONLY`. (`app/chamados/urls.py:31`, `app/chamados/views_resolver.py:303-311`)
- Os testes novos usam `TransactionTestCase` com GET real. A comparação direta abre sua própria fotografia. Chamadas dentro de `TestCase` herdam a transação existente. (`app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:22`, `app/chamados/tests/test_resolver_lavrado.py:97-111`, `app/chamados/tests/test_resolver.py:35,100`)
- **Fila 1.** Ausência na primeira adaptação provoca leitura viva. Se a segunda devolver `None`, o `zip` lança `TypeError`. Nenhuma porta de produção exposta a essa corrida foi identificada. (`app/chamados/services/resolver_lavrado.py:75-78,142-157`, `app/chamados/views_resolver.py:303-329`)

**3. Respostas**

- A conferência conserva o corte histórico, a igualdade do carimbo e o juiz da resposta. O texto nasce depois, usando a resposta conferida. Nenhuma mudança de julgamento encontrada. (`app/chamados/services/resolver_lavrado.py:97-119,147-162`)

**4. Outros leitores**

- A Resolver chama `fila` e `apresentar`. Meu dia chama `fila` com universo restrito. A comparação de testes chama `apresentar` para todo o recorte. (`app/chamados/views_resolver.py:324,349`, `app/core/views_gestao_campo.py:80`, `app/chamados/tests/test_resolver_lavrado.py:57`)
- Comando de publicação, reconciliação, cobrança e validação em massa conservam suas fontes próprias de casos completos. (`app/chamados/services/lista_resolver_lavrada.py:138-156,456`, `app/chamados/views_cobrar.py:55-63,177,458-511`)

**5. Consultas**

- Oito consultas nas duas adaptações quando presentes as quatro referências. Para 500 pessoas, oito por página e 80 ao percorrer dez páginas, nas mesmas condições. (`app/chamados/services/resolver_lavrado.py:59-74,142,156`)
- **Fila 2.** Postos e praças são consultados novamente. O teste mede as adaptações de 52 pessoas. O total do GET e o volume de 500 pessoas não foram medidos no dado entregue. (`app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:42-85`, `app/chamados/models.py:4488-4511`)

**6. Defeitos plantados**

- M1–M6, M8 e M10 apresentam falhas coerentes com os testes esperados. M7 e M9 também caíram. N1 derrubou o teste específico da Meu dia. (`x_4_prova.txt:2-12`) [nao verificado]
- A causa exata dos erros de execução e o trecho literal de N1 estão [nao verificado].
- Falta testar o desaparecimento de referência entre as duas adaptações. O teste atual planta a ausência antes do GET. Já registrado na fila 1. (`app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:185-201`)

**7. Merge e recarga**

- O template continua recebendo casos completos, com os mesmos campos e formato dos tokens. (`app/chamados/views_resolver.py:348-370`, `app/templates/chamados/resolver.html:85-112`)
- A coexistência efetiva dos processos durante a recarga está [nao verificado].

**8. Meu dia**

- `leve=universo is None` preserva a montagem completa para o supervisor. Verbo, dia do fato e hora da resposta permanecem disponíveis. (`app/chamados/services/resolver_lavrado.py:86-92,142-147`)
- `restrito=True` continua preenchendo a resposta e conferindo o vínculo da pergunta com a pessoa e o chamado. (`app/chamados/services/resolver_lavrado.py:106-116`)
- O recorte permanece limitado à equipe ativa dos postos do supervisor, excluindo seus próprios chamados. (`app/colaboradores/services/estrutura.py:426-435`, `app/core/views_gestao_campo.py:54-108`)
- Os testes cobrem sigilo, igualdade entre fotografia e leitura viva, ausência de gravações e limites de consultas. (`app/core/tests/test_gestao_campo.py:552-590,613-668`)

**9. Sobras e fechamento**

- **Fila 3.** Documentação do módulo desatualizada quanto ao contrato leve e à Meu dia. Argumento `empresas` continua sem uso. (`app/chamados/services/resolver_lavrado.py:1-6,122`)
- Produto dentro das 80 linhas. Testes acima do teto literal. (`x_1_diff.patch:1`, `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:201`)
- Igualdade anterior à junção informada em 223 páginas, 5.593 pessoas, zero diferenças. (`x_8_igualdade.txt:1-11`)
- Correção do relógio com 41 testes verdes. A suite inteira do topo novo permanece pendente. (`x_9_suite.txt:5-7`) [nao verificado]
- Os cinco comandos pedidos foram executados. `git grep` falhou pela ausência do repositório Git na cópia. O censo foi completado com `grep` e `rg`. Hash independente e igualdade posterior à junção [nao verificado].

## 29/12 22:42 · sessao 0818acab8594 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: registrar etapa 3 e rodar a suite inteira do topo novo | onde: app/docs/BACKLOG.md:3074

**1. Itens do corte**

- (1) Cumprido. Botão entre Colunas e Raio-X, mesmo estilo, ícone existente e sem número. `app/templates/chamados/painel_gestao.html:254`
- (2) Cumprido. Abre na mesma aba, com empresa e lado escolhidos no instante do clique. `app/templates/chamados/painel_gestao.html:679`
- (3) Cumprido. Grava os sete filtros no endereço e remove os identificadores da pessoa e do chamado. `app/templates/chamados/painel_gestao.html:681`
- (4) Cumprido. Permissão compartilhada com a Resolver e teste de presença e ausência do botão. `app/chamados/views.py:858`, `app/chamados/tests/test_resolver.py:147`
- **Bloqueio 1.** O registro obrigatório da etapa 3 continua com a redação anterior, inclusive sobre substituir o Raio-X. `app/docs/BACKLOG.md:3074`

**2. Clique**

- Duas trocas de empresa, pílula acesa ou apagada, Arquivados e busca ainda sem envio funcionam pela leitura direta dos campos. `app/templates/chamados/painel_gestao.html:461`, `app/templates/chamados/painel_gestao.html:681`
- O filtro por pessoa e os pedidos pendentes não interferem na escolha. Sem rede, o botão permanece habilitado e tenta navegar. `app/templates/chamados/painel_gestao.html:679`
- O período inicial continua sendo definido pela Resolver. `app/chamados/views_resolver.py:124`

**3. Volta**

- A view aceita todos os filtros gravados. A página restaurada da memória é recarregada pelo PWA. `app/chamados/views.py:842`, `app/static/pwa.js:431`
- O campo oculto da pessoa nasce vazio. O quadro lateral pode abrir o primeiro chamado da lista, conforme o comportamento existente. `app/templates/chamados/painel_gestao.html:152`, `app/templates/chamados/painel_gestao.html:504`
- `contexto_volta` e os nomes legados podem alimentar o botão Voltar já existente, mediante outro clique. A abertura automática do fio usa os identificadores removidos. `app/core/respostas.py:38`, `app/templates/chamados/painel_gestao.html:12`, `app/templates/chamados/painel_gestao.html:489`

**4. Permissão**

- Uma chamada a `pode_abrir_resolver` por página cheia. Botão, função e endereço estão protegidos pela mesma condição. A resposta parcial sai antes dessa chamada. `app/chamados/views.py:856`, `app/templates/chamados/painel_gestao.html:254`, `app/templates/chamados/painel_gestao.html:678`

**5. Outros componentes e importação**

- Nenhuma alteração funcional nos demais botões pelo diff fornecido. O import de retorno é local à função, evitando o ciclo na carga. `app/chamados/views.py:12`, `app/colaboradores/mixins.py:370`
- O teste que executa a função extraída da fonte usa o ramo parcial, anterior à nova chamada. `app/core/tests/test_selo_volta_ao_contexto.py:347`

**6. Merge e recarga**

- Template novo com contexto antigo omite o botão e sua função pelas condições do template. `app/templates/chamados/painel_gestao.html:254`, `app/templates/chamados/painel_gestao.html:678`

**7. Prova e tetos**

- **Fila 1.** O smoke mede destino, endereço de origem, histórico e ausência de espera. Falta testar o retorno efetivo pelo navegador, desligar a pílula e ativar o filtro por pessoa. `app/chamados/tests/test_smoke_central_abre_resolver.py:55`
- **Fila 2.** Os nove vermelhos foram informados. Sem os mutantes e as falhas detalhadas, o motivo individual permanece [nao verificado].
- **Fila 3.** Foto da barra [nao verificado].
- Tetos respeitados pelo diff fornecido, com 26 linhas de produto e 80 de teste. `app/templates/chamados/painel_gestao.html:254`, `app/chamados/views.py:858`, `app/chamados/tests/test_resolver.py:147`, `app/chamados/tests/test_smoke_central_abre_resolver.py:1`
- Suite inteira do topo novo ainda pendente, conforme x_9. Resultado final [nao verificado]. [nao verificado]

## 29/12 22:41 · sessao 9eae77826a3a · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: rodar suite inteira do topo novo | onde: x_9_suite.txt:4 [nao verificado]

**1. Contas pela regra**

- **Regra 25:** L-035 manda respeitar a prorrogação cadastrada. L-036 fixa a hora em 60 minutos. `app/docs/LEIS.md:85-86`.
- Trabalhado = 780 − 60 = 720 min. Previsto = 720 − 60 = 660 min. HE50 = 60 min.
- Noturno com prorrogação = 600 − 60 = 540 min. A extra das 07h às 08h é inteiramente noturna: 60 min. Sem prorrogação, o noturno cai para 360 min e a extra noturna para zero. `test_o280_bateria_da_lei.py:4509-4552`.
- **Regra 51:** segunda tem 540 − 480 = 60 min de HE. Terça tem 570 − 480 = 90 min. Sexta tem 300 min de dobra, excluídos pelo aval. Reflexo = 150 ÷ 5 × 2 = **60 min**, inclusive no controle sem feriado. `test_o280_bateria_da_lei.py:1562-1615`, `x_3_regra51.txt:1`.
- Os dois resultados legais são constantes calculadas previamente. `test_o280_bateria_da_lei.py:1598,4523`.

**2. Pino e gêmeo**

- Correto. O pino exige (60, 60) e o gêmeo exige (0, 0), nas duas portas. Se houver cura, o pino dará sucesso inesperado e o gêmeo falhará. `test_o280_bateria_da_lei.py:50-61,4507-4538`.
- O defeito está no recorte isolado da extra, que perde a passagem anterior às 05h. As duas portas usam a mesma função. `motor_calculo_v2.py:107-116,473-480`, `calculador/regras.py:956-970`.

**3. Cadastro, batidas e calendário**

- F4d cadastra CCT vigente, ativa a régua, afasta a hora reduzida, confere a fonte e exercita o N12 real em dia de trabalho. `test_o280_bateria_da_lei.py:1182-1186,4554-4596`.
- F12 usa COM 5x2, confirma cinco dias trabalhados, uma semana com DSR válido e 300 minutos trabalhados na sexta, com a dobra efetivamente presente. `test_o280_bateria_da_lei.py:1173-1177,1562-1597`.
- Datas fixas, feriados explícitos e relógios congelados nos cinco testes. `test_o280_bateria_da_lei.py:1562-1615,4507-4583`. [nao verificado]

**4. Defeitos plantados**

- Regra 51 confirmada: inclusão da dobra dá 180 min, um repouso dá 30 min e divisão por sete dá 42,857 min. O controle sem feriado resistiu ao primeiro defeito. `x_4_prova.txt:4-15`.
- Regra 25: M1 inverteu o pino e derrubou o gêmeo. M2 derrubou o gêmeo e M3 derrubou o controle sem prorrogação. `x_4_prova.txt:2`.
- **Fila 1:** faltam as asserções numéricas dos defeitos F4d para confirmar o motivo exato de cada queda. [nao verificado].
- As curas fornecidas registram 183 e 185 testes verdes, com 14 falhas esperadas. `x_4_prova.txt:1,3`. [nao verificado]

**5. Cobertura da regra 51**

- **Fila 2:** F12 cobre a conta comercial, que sobrescreve a geral. Falta nesta fatia um caso que cobre a exclusão da dobra diretamente na conta geral. `motor_calculo_v2.py:3096-3118,3944-3989`.

**6. Integridade da fatia**

- Pelo diff fornecido, nenhum teste antigo saiu ou afrouxou e nenhum produto mudou. Foram acrescentadas 2 + 10 + 55 + 91 = 158 linhas, dentro do teto de 180. `x_1_diff.patch:1-4`, `x_2_aval.txt:1`. [nao verificado]
- A comparação independente pelo Git ficou indisponível porque a base indicada não está acessível. [nao verificado].
- O pouso segue condicionado à suite inteira do topo novo. `x_9_suite.txt:4`. [nao verificado]

## 29/12 22:41 · sessao 6f9a4133f0d9 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda em producao | onde: app/chamados/services/regularizacao_ext.py:351

```python
# CENTRAL-DE-ACAO-LISTA-F5
# Executar com bash bin/sonda_leitura.sh <arquivo.py>
# Entrada pelo shell Django: bin/sonda_leitura.sh:239.
# Resultados de producao, tempo de execucao e identidade Git:
# [nao verificado].

import signal
from datetime import timedelta
from time import monotonic
from types import SimpleNamespace

inicio = monotonic()

from django.contrib.auth import get_user_model
from django.db import connection, transaction, OperationalError
from django.db.models import Q, F, Count
from django.utils import timezone

from core.models import LogAuditoria
from chamados.models import (
    ChamadoColaborador,
    FollowupChamado,
    RegularizacaoExterna,
    PerguntaDisputa,
)
from chamados.views import GRUPOS_GESTOR, _is_gestor
from chamados.utils import pode_agir_chamado
from chamados.services.materializacao import perguntas_prontas_da_disputa
from chamados.services.painel import qs_vivos
from chamados.services import resolver, resolver_lavrado
from chamados.views_resolver import _leitura_get
from chamados.catalogo.modulos import MOTIVO_BATIDA
from colaboradores.mixins import tem_acao
from colaboradores.models import Posto
from colaboradores.queries import empresas_visiveis
from ponto.worklist import coletar_gaps_dp, agrupar_por_posto
from ponto.management.commands.reconciliar_fantasmas import MODULOS_ALVO


class PrazoE(BaseException):
    pass


def limite_e(signum, frame):
    raise PrazoE("Prazo da comparacao integral atingido")


def limite_total(signum, frame):
    raise SystemExit("Prazo total atingido. Sonda incompleta.")


agora = timezone.now()
corte30 = agora - timedelta(days=30)
corte90 = agora - timedelta(days=90)
User = get_user_model()

signal.signal(signal.SIGALRM, limite_total)
signal.setitimer(
    signal.ITIMER_REAL, max(0.001, 52 - (monotonic() - inicio))
)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )
        cursor.execute("SET LOCAL statement_timeout = '5s'")

    # A — Eventos efetivos de atribuicao.
    # A nota e a auditoria nascem quando mudou o responsavel.
    # app/chamados/views.py:1152-1163
    # A auditoria pode falhar: app/core/auditoria.py:22.
    # Conferir as duas trilhas sem somar uma a outra.

    auditoria = LogAuditoria.objects.filter(
        modelo="ChamadoColaborador",
        criado_em__range=(corte30, agora),
    )

    notas = FollowupChamado.objects.filter(
        autor_tipo="sistema",
        criado_em__range=(corte30, agora),
    )

    print(
        "A ultimos_30_dias"
        f" assumir_auditoria={auditoria.filter(acao='assumir').count()}"
        f" liberar_auditoria={auditoria.filter(acao='liberar').count()}"
        f" assumir_notas={notas.filter(conteudo__startswith='👤 Chamado assumido por ').count()}"
        f" liberar_notas={notas.filter(conteudo__startswith='🔓 Chamado liberado por ').count()}"
        " app/chamados/views.py:1152-1163",
        flush=True,
    )

    # B — Regularizacao externa.
    # Existe data de criacao.
    # app/chamados/models.py:5476-5498
    # O envio altera o status e dispara push, sem trilha datada [nao verificado]
    # vinculada ao lote.
    # app/chamados/services/regularizacao_ext.py:351-356
    # app/chamados/views_regularizacao.py:158-188

    criados = RegularizacaoExterna.objects.filter(
        criada_em__range=(corte90, agora)
    ).count()

    print(
        f"B lotes_criados_90_dias={criados}"
        " lotes_enviados_90_dias=[nao verificado: sem trilha datada]"
        " app/chamados/models.py:5496"
        " app/chamados/services/regularizacao_ext.py:351",
        flush=True,
    )

    # C — Mesmo teste do botao, inclusive a permissao contextual. [nao verificado]
    # Universo: chamados de ancora abertos nos quais pelo menos
    # um gestor ativo pode agir.
    # app/templates/chamados/partials/modal_fio.html:684
    # app/chamados/views.py:47-50
    # app/chamados/utils.py:76-80

    gestores = User.objects.filter(is_active=True).filter(
        Q(is_staff=True) | Q(groups__name__in=GRUPOS_GESTOR)
    ).distinct().order_by("-is_superuser", "-is_staff", "pk")

    gestores = [u for u in gestores if _is_gestor(u)]

    ancoras = list(ChamadoColaborador.objects.filter(
        categoria="ancora_limbo",
        status_local="aberto",
    ))

    com_botao = sum(
        any(pode_agir_chamado(u, ch) for u in gestores)
        for ch in ancoras
    )

    print(
        f"C ancoras_abertas={len(ancoras)}"
        f" com_botao_para_algum_gestor_ativo={com_botao}"
        " app/templates/chamados/partials/modal_fio.html:684"
        " app/chamados/utils.py:76",
        flush=True,
    )

    # D — Inventario real do materializador.
    # O seletor recebe .perguntas e aplica a regra inteira.
    # Passar o queryset de todas as perguntas permite contar em lote.
    # app/chamados/services/materializacao.py:2445-2458
    # app/chamados/services/materializacao.py:2539
    # Sao entradas do materializador. O ato ainda possui guardas
    # e pode recusar a gravacao:
    # app/chamados/services/acoes_disputa.py:174
    # app/chamados/services/materializacao.py:2559-2565

    prontas = perguntas_prontas_da_disputa(
        SimpleNamespace(perguntas=PerguntaDisputa.objects.all())
    )

    abertas = Q(disputa__fechada_em__isnull=True)

    saldo = prontas.aggregate(
        perguntas=Count("pk"),
        perguntas_abertas=Count("pk", filter=abertas),
        disputas_abertas=Count(
            "disputa_id", filter=abertas, distinct=True
        ),
    )

    print(
        f"D perguntas_prontas_total={saldo['perguntas']}"
        f" em_disputas_abertas={saldo['perguntas_abertas']}"
        f" em_disputas_fechadas={saldo['perguntas'] - saldo['perguntas_abertas']}"
        f" disputas_abertas_com_saldo={saldo['disputas_abertas']}"
        " app/chamados/services/materializacao.py:2450"
        " app/chamados/services/materializacao.py:2539",
        flush=True,
    )

    # F — Preparada antes de E para preservar a contagem se E
    # atingir seu limite.
    # Porta administrativa:
    # app/chamados/views_disputa_admin.py:38
    # app/chamados/services/acoes_disputa.py:275
    # Permissao efetiva: app/colaboradores/mixins.py:348-371.
    # Entradas: last_login e trilha de login da propria casa.
    # app/core/views.py:62-73
    # app/core/views_contas_setores.py:124-130

    admins = list(
        User.objects.filter(is_active=True).filter(
            Q(is_staff=True) | Q(groups__name="admin_ti")
        ).distinct()
    )

    sem_saude = [
        u for u in admins
        if not tem_acao(u, "ver_saude_sistema")
    ]

    entraram = {
        u.pk for u in sem_saude
        if u.last_login and corte30 <= u.last_login <= agora
    }

    entraram.update(
        LogAuditoria.objects.filter(
            modelo="User",
            acao="login",
            usuario_id__in=[u.pk for u in sem_saude],
            objeto_id=F("usuario_id"),
            criado_em__range=(corte30, agora),
        ).order_by().values_list("usuario_id", flat=True).distinct()
    )

    linha_f = (
        f"F contas_ativas_staff_ou_admin_ti={len(admins)}"
        f" sem_ver_saude_sistema={len(sem_saude)}"
        f" dessas_entraram_30_dias={len(entraram)}"
        " app/chamados/views_disputa_admin.py:38"
        " app/chamados/services/acoes_disputa.py:275"
        " app/colaboradores/mixins.py:348"
        " app/core/views.py:73"
    )

    # E — Cobertura da pagina de inconsistencias.
    # O juiz da pagina consulta a ata por chamado e dia.
    # app/ponto/worklist.py:38-78
    # app/escala/services/leitor_celula.py:494
    # O custo integral em producao esta [nao verificado].
    #
    # Comecar pelo universo candidato e pela particao real.
    # Se houver tempo, chegar a comparacao integral das duas telas.

    candidatos = set(
        qs_vivos().filter(
            modulo_origem__in=MODULOS_ALVO
        ).order_by().values_list("pk", flat=True)
    )

    linha_e = (
        f"E chamados_vivos_candidatos_a_worklist={len(candidatos)}"
        " app/ponto/worklist.py:38-48"
        " app/chamados/services/painel.py:135"
    )

    sinal_anterior = signal.signal(signal.SIGALRM, limite_e)
    signal.setitimer(
        signal.ITIMER_REAL,
        max(0.001, 44 - (monotonic() - inicio)),
    )

    try:
        with transaction.atomic():
            lados = resolver.chamados_por_lado(agora)

            linha_e = (
                f"E chamados_vivos_candidatos_a_worklist={len(candidatos)}"
                f" candidatos_sem_lado_na_resolver={len(candidatos - lados.keys())}"
                " app/ponto/worklist.py:38-48"
                " app/chamados/services/resolver.py:42"
            )

            gaps, sem_class = coletar_gaps_dp()
            agrupado = agrupar_por_posto(gaps)

            total_gaps = sum(b["total"] for b in agrupado)
            ids_gaps = {
                pk for _, _, _, _, pks in gaps for pk in pks
            }

            linha_e = (
                f"E gaps_reais_da_worklist={total_gaps}"
                f" chamados_dos_gaps={len(ids_gaps)}"
                f" chamados_dos_gaps_sem_lado={len(ids_gaps - lados.keys())}"
                f" entradas_sem_classificar={len(sem_class)}"
                " app/ponto/worklist.py:38"
                " app/chamados/services/resolver.py:42"
            )

            # Mesma escolha da tela entre fotografia e leitura viva.
            # app/chamados/views_resolver.py:324-329
            # Ver todos remove o periodo inicial: :125-139.
            # HE nao integra a comparacao de chamados de Batida.

            empresas = list(empresas_visiveis())

            leitura, _, _, _ = _leitura_get(
                {"ver_todos": "1"},
                agora=agora,
                empresas=empresas,
                legado=True,
            )

            dados, integral = resolver_lavrado.fila(
                leitura["entradas"],
                leitura["empresa"],
                None,
                agora,
                user=None,
                empresas=empresas,
            )

            if dados is None:
                dados = resolver.fila(
                    leitura["entradas"],
                    leitura["empresa"],
                    None,
                    agora,
                    user=None,
                )

            # Considerar Batida nos dois lados e todas as paginas.
            # app/chamados/services/resolver.py:112
            # app/chamados/services/resolver.py:191

            casos = [
                c for lado in resolver.LADOS
                for c in resolver.do_quadro(
                    dados["vivos"], lado, MOTIVO_BATIDA
                )
                if c["chamado"] is not None
            ]

            ids_lista = {c["chamado"].pk for c in casos}
            ids_resolver = {
                c["chamado"].pk for c in casos
                if c["lado"] == resolver.RESOLVER
            }

            # A worklist devolve o rotulo do posto.
            # Comparar chamado, dia e esse mesmo rotulo.
            # app/ponto/worklist.py:55-76
            # app/colaboradores/models.py:277

            postos = Posto.objects.filter(
                pk__in={c["posto"].pk for c in casos if c["posto"]}
            ).select_related("empresa")

            rotulos = {p.pk: str(p) for p in postos}

            chaves = {
                (
                    c["chamado"].pk,
                    c["dia"],
                    rotulos[c["posto"].pk] if c["posto"] else None,
                )
                for c in casos
            }

            gaps_sem_equivalente = sum(
                not chaves.intersection(
                    (pk, dia, posto) for pk in pks
                )
                for posto, _, dia, _, pks in gaps
            )

            linha_e = (
                f"E gaps_reais_da_worklist={total_gaps}"
                f" chamados_dos_gaps={len(ids_gaps)}"
                f" chamados_ausentes_do_lado_resolver={len(ids_gaps - ids_resolver)}"
                f" chamados_ausentes_dos_dois_lados={len(ids_gaps - ids_lista)}"
                f" gaps_sem_caso_no_mesmo_dia_e_posto={gaps_sem_equivalente}"
                f" entradas_sem_classificar={len(sem_class)}"
                f" leitura_lavrada={int(integral is not None)}"
                " app/ponto/worklist.py:38"
                " app/colaboradores/views.py:3405-3411"
                " app/chamados/views_resolver.py:324-329"
            )

    except PrazoE:
        linha_e += (
            " comparacao_integral=[nao verificado: prazo atingido]"
        )

    except OperationalError as erro:
        causa = erro.__cause__
        codigo = (
            getattr(causa, "sqlstate", None)
            or getattr(causa, "pgcode", None)
        )
        if codigo != "57014":
            raise
        linha_e += (
            " comparacao_integral=[nao verificado: consulta cancelada 57014]"
        )

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, sinal_anterior)
        signal.setitimer(
            signal.ITIMER_REAL,
            max(0.001, 52 - (monotonic() - inicio)),
        )

    print(linha_e, flush=True)
    print(linha_f, flush=True)

signal.setitimer(signal.ITIMER_REAL, 0)
print("FIM", flush=True)
```

_8581 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
