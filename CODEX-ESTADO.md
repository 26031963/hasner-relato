# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 01:34** · publicado em **29/12/2026 01:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 01:34 · sessao 6710eea03e3a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | classe igual sim | decisao b | precisa do Ronald nao | onde: app/chamados/services/disputa_emissao.py:941

**1. Contraexemplo confirmado por leitura.**

- H12 contém o turno noturno fechado e o turno diurno seguinte aberto. A guarda antiga do classificador devolvia `False` diante da escala diurna. Portanto, vencido o horário da saída, o classificador acusava `orfao_14h`. `app/chamados/tests/test_guard_cross_meianoite.py:196-205`, `app/escala/servico_jornada.py:234-241,394-398,476-478`.
- **Porta das entradas pendentes:** no código anterior, a acusação chegava ao gerador de perguntas. Agora `_classificar_falta` cala o dia porque encontrou o turno fechado da véspera e a competência paga. Aqui está a regressão. `app/chamados/services/disputa_emissao.py:276-305,796-802,941`.
- **Porta dos chamados órfãos:** a guarda antiga já calava o H12 pela coincidência das datas civis. A candidata troca essa retenção por `competencia_paga_na_virada` quando a competência está paga. Neste caminho, o H12 específico já era calado. `x_5_diff_produto.patch`, hunk de `_orfao_resolvido_cross_meianoite`; `app/chamados/services/disputa_emissao.py:824-851,915-919,1225-1226`.
- **Retenção:** primeiro consulta `motivo_fora_da_fabrica`. Quando este libera o chamado, ainda existe a cerca adicional da linha 217, capaz de reter indevidamente uma cobrança que passaria pelo classificador anterior. `app/chamados/services/pergunta_no_app.py:197-219`.

**2. Mesma classe? SIM.**

- x_3: “A cerca da competência entregue ou paga fora cobre só uma das duas portas”. `x_3_leitura_que_reprovou.md:8`.
- x_4: “a cerca cala cobrança que já nascia”. `x_4_leitura_de_agora.md:3`.

Ambos denunciam o alcance incorreto da mesma cerca de competência. O primeiro por insuficiência, o segundo por excesso. O LACO por classe incide. `CLAUDE.md:222-228`.

**3. É produção? Cabe em saída existente?**

É defeito de produção da candidata. A troca de vínculo é legítima e o novo turno continua com saída faltante. `app/chamados/tests/test_guard_cross_meianoite.py:196-205`.

A saída existente é a lista ao DP. A causa já possui dono administrativo e rótulo próprio. O toque administrativo também existe no produto. `app/chamados/services/pergunta_no_app.py:42`, `app/chamados/services/cobrar_dia.py:16-50`.

Aplicam-se ENTRADA-DE-OBRA (1) e (3) e MENOS-E-MAIS. `CLAUDE.md:179-184,260-272`.

**4. Quanto afeta?**

- A medida anterior declarou 16 colaboradores, zero minutos, distribuídos em 6, 7 e 3 pelas competências 11, 12 e 01/2027. `x_1_COBRANCA-MAIS-UMA.txt:3`.
- Para medir perguntas perdidas, a sessão precisa comparar `_classificar_falta` e `perguntar_entradas_pendentes`, além de `motivo_fora_da_fabrica` e `retencao`, entre produção e candidata na mesma sombra. `app/chamados/services/disputa_emissao.py:263-308,883-941`, `app/chamados/services/pergunta_no_app.py:185-219`.
- A sonda H4 está ausente da cópia. Se ela compara apenas o classificador canônico ou a retenção dos chamados órfãos, perde o H12 pela porta das entradas pendentes. A cobertura efetiva e o número de pessoas afetadas estão [nao verificado].
- A medida exigida pela lei ainda precisa distinguir ganhos e perdas de cobrança, por pessoa, dia e competência. `CLAUDE.md:250-269`.

**5. DECIDIDO PELA LEI — opção (b), encerrar esta parte sem pouso e encaminhar os casos à lista do DP.** [nao verificado]

- O teto de voltas está gasto. A lei permite redução comprovadamente dentro do teto ou encerramento pela saída existente. `CLAUDE.md:231-235,270-283`.
- A redução da cerca teria de reproduzir o alcance da guarda anterior do classificador, incluindo a exigência de escala noturna do próprio dia. Corrigir apenas esse alcance deixaria aberta a emissão direta descrita abaixo. `app/escala/servico_jornada.py:234-241`, `app/api/views.py:645-666,775`.
- O diff de `7e3b43a6f` contra o pai não está disponível. O consumo exato dos tetos de 15 linhas de produto e 60 de teste está [nao verificado].
- RED necessário para a regressão: H12 com competência 12 paga ou entregue, após o término da jornada diurna, exigindo uma pergunta por `_pendentes_20`. A candidata devolve zero por leitura. `app/chamados/tests/test_guard_cross_meianoite.py:196-205`, `app/chamados/tests/test_hx_entradas_pendentes.py:16-23`, `app/chamados/services/disputa_emissao.py:941`.
- A opção (a) exigiria comprovar a cura integral dentro do saldo. A opção (b) já está autorizada pela lei escrita, sem nova palavra para encerrar. `CLAUDE.md:197-207,277-283`.

**6. As quatro linhas da fila de x_4.**

- **Toque legado:** risco de bloqueio pelo aval. Um chamado vivo sem perguntas pode impedir nova emissão pelo cartório e, se retido como competência paga, fica fora do repasse manual. O teste R5 cobre o caminho da ata. O resultado completo para o legado está [nao verificado]. `app/ponto/services/cartorio.py:1985-1988,2079`, `app/chamados/services/cobrar_dia.py:39-46`, `app/chamados/tests/test_guard_cross_meianoite.py:366-371`.
- **Consultas adicionais:** fila de custo. `app/chamados/services/disputa_emissao.py:799-802,941`.
- **Cobertura dos sinais:** fila de qualidade dos testes. `app/chamados/tests/test_guard_cross_meianoite.py:37-55`.
- **Emissão direta pela batida: bloqueio pelo Proibido de x_1.** A rota consulta o classificador canônico sem a cerca. `app/api/urls.py:67`, `app/api/views.py:399-407,645-666`.

Há um contraexemplo pela batida retroativa. Turno 20/11 fechado às 07h de 21/11, nova entrada noturna às 19h de 21/11 e segunda entrada às 19h10, recebida após o término previsto. A API aceita batidas retroativas dentro de 48 horas e conserva o tipo compatível com o marco. `app/api/hora_do_aparelho.py:63,141-148`, `app/api/views.py:604-622,658-666`.

A guarda antiga calava esse dia. A nova acusa o turno aberto concorrente. `app/escala/servico_jornada.py:258-267,476-478`, `x_5_diff_produto.patch`.

A API chama `criar_ou_atualizar_disputa`, que executa `gerar_perguntas_disputa` **antes** da porta cercada das entradas pendentes. O gerador chega a `PerguntaDisputa.abrir`, cujo nascimento grava a pergunta sem consultar o juiz de competência paga. `app/api/views.py:775`, `app/chamados/services/disputa_emissao.py:771-777,473-480`, `app/chamados/models.py:3696-3709,4348-4357`.

Pagamento externo e tranca são estados distintos. A tranca pode calar a pergunta na leitura, enquanto o pagamento externo sozinho não impede esse nascimento. `app/folha/services/competencia_paga.py:94-113`, `app/ponto/services/fechamento.py:1857-1863`, `app/chamados/juizes.py:1629`.

O caminho permite cobrança nova proibida, por leitura. Sua reprodução executada e incidência na frota estão [nao verificado].

## 29/12 01:34 · sessao dfd87b39d8a4 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 45 linhas de 45, teste 1 de 6 | proximo: resolver fixture da busca e certificar no Code | onde: app/core/tests/test_contas_setores_tela.py:64

**Construção entregue**

- D-1. Três travas partem de `LigacaoConta`, conservando os filtros e a sequência de aquisição. `contas_setores.py:270,502`, `estrutura.py:523`.
- D-2. Praças travadas por PK em ordem, antes da consulta de elegibilidade. `contas_setores.py:136`.
- D-3. Busca pelo juiz `qs_colaborador`, conservando universo, ordenação e limite de 50. `views_contas_setores.py:404`.
- D-4. Cabeçalhos das duas bolhas em 25 linhas adicionadas, com campos completos e `@chama` conferidos pelo parser. `contas_setores.py:1`, `cobertura_setor.py:1`.
- D-5. Dublê de `tem_acao` corrigido, preservando as asserções. `test_cadastro_futuro_c3.py:245`.

**Achado na guarda**

A fixture de `test_contas_setores_tela.py:30,64` usa um termo que o juiz interpreta como referência ao PK (`core/busca.py:76,131`), mas não fixa esse PK. Recomendo ajustar a consulta do teste para `f'col{self.pessoa.pk}'`. O vizinho está fora dos cinco arquivos autorizados.

**RED e mutantes para o Code**

| Contrato | Mutante |
|---|---|
| Travas | Restaurar cada uma das quatro formas antigas. `test_e1_v7_catracas.py:387` |
| Busca | Restaurar `nome__icontains`. `test_contract_busca.py:68` |
| Bolhas | Remover `@bolha` de cada módulo. `test_selo_mapa_contrato.py:41` |
| Feriado criar e editar | Restaurar `_requer_admin` no dublê. `test_cadastro_futuro_c3.py:251,254` |

**Quem mais lê:** Contas e setores (`views_contas_setores.py:360,419`) e Gestão de campo (`views_supervisao_campo.py:80,120,244`).

Dif﻿f restrito aos cinco arquivos, sem commit. Sintaxe AST e `git diff --check` conferidos. Suíte, guardas, mutantes e caso DP04 [nao verificado]. [nao verificado]

LEI-AKITA: origem=contas_setores.py:136,270,502, testemunha=ligacoes_vivas, pracas_elegiveis_conta e qs_colaborador, RED=cinco contratos de x_2, quem-mais-le=Contas e setores e Gestão de campo, juizes novos=0, padrao=Single Source of Truth.

## 29/12 01:30 · sessao eae435b290ca · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: guardar a ref e fechar a F3 | onde: app/docs/BACKLOG.md:3070

**DIVERGENCIA**

Nenhuma encontrada. O encerramento é permitido pela ENTRADA-DE-OBRA e expressamente autorizado pelo corte. CLAUDE.md:277-283, x_1_aval.txt:1-11.

**OBSERVACAO**

1. Cada cópia removida precisa de ref de retorno própria. Respeitar também LEASE_PERDIDA e recusas do inventário. .claude/skills/raias-e-pouso/SKILL.md:75-76.
2. Manter o estado do BACKLOG em até 300 caracteres e baixar a parada com `RESPONDIDA por`. .claude/skills/relato-e-pendentes/SKILL.md:19-20, .claude/skills/paradas-e-avais/SKILL.md:53-54.
3. O plano cobre os três itens do corte, incluindo a leitura posterior na ordem autorizada. Registrar sua resposta em uma linha. x_1_aval.txt:5-11.
4. A cobrança em massa tem conferência adicional sob trava, justificando a leitura posterior. app/chamados/views_cobrar.py:66-91,140.
5. Os 25 minutos limitam a idade da tabela aceita pela tela. Não garantem prazo máximo de atualização de um ato externo. app/chamados/services/resolver_lavrado.py:20-28.

**NAO VERIFICADO**

Hash 3637528ba, ref, condição das cópias, parada das 01:14, PROXIMO e execução em produção. [nao verificado]
Contagem de 787 linhas, duração real do atraso e eventual cobrança errada. [nao verificado]

**3. Avais anteriores**

Nenhuma obrigação de construir, provar ou esperar a F3 permanece. A emenda é expressa. x_1_aval.txt:8.
As exigências «cada um dos 31 atos», «a fatia 3 da lista prova também todo ato» e as 24 comparações estão dispensadas. app/docs/CORTES.md:2541,2598,2567.
Continuam a conferência do caso vivo no clique, a reconstrução pela L-121 e as obrigações próprias da F4 e F5. app/docs/CORTES.md:2538,2545,2893,2973-2977.

**4. Caso de origem**

Confere no código. O cron roda nos minutos 4, 14, 24, 34, 44 e 54. app/config/crons.py:431-432.
A batida externa comum fica sem aviso próprio, conforme a seleção de origem e o teste existente. app/chamados/services/lista_resolver_lavrada.py:308-323, app/chamados/tests/test_avisos_resolver.py:245-263.
Acima de 25 minutos, a tabela é rejeitada e a tela lê ao vivo. app/chamados/services/resolver_lavrado.py:20-28, app/chamados/views_resolver.py:263-268.

## 29/12 01:30 · sessao 874ba2d51ff2 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 218 de 230, teste 230 de 230 | proximo: sessão conferir guarda do Desfazer e executar RED-CERTO | onde: app/colaboradores/services/contas_setores.py:496

## 1. Entrega

Construção realizada na cópia autorizada, com HEAD conferido no hash `718a1cd81a93c96cd6764d414157a07f67ee7f41`.

- Arraste por mouse e toque, confirmação, teclado e restauração de foco. `app/static/js/contas-setores.js:29`
- Desfazer pela fotografia auditada, usando o escritor existente. `app/core/views_contas_setores.py:538`
- Proteção contra respostas atrasadas e gavetas aposentadas. `app/static/js/contas-setores.js:92`
- Smoke de JSP04 com empréstimo, Desfazer, cobertura e encerramento pelas views reais. `app/core/tests/test_smoke_contas_setores.py:288`

### Contagem de linhas adicionadas

| Entrega | Produto | Teste | [nao verificado]
|---|---:|---:|
| Lote 1, conforme anexo fornecido | 307 | 285 |
| Lote 2, medido pelo diff | 218 | 230 |
| **Total acumulado** | **525/580** | **515/540** |
| Saldo conjunto | 55 | 25 |

Referência do lote anterior: `x_9_lote1_entregue.md:1`. O lote atual inclui as 136 linhas do JS novo e as alterações nos arquivos enumerados abaixo.

## 2. Decisões implementadas

| Decisão | Implementação |
|---|---|
| D-34 | Formulário de empréstimo com origem, destino, módulo, revisão e CSRF. `app/templates/core/config/_contas_setores_setores.html:4` |
| D-35 | Eventos de ponteiro, captura e rolagem durante o gesto. `app/static/js/contas-setores.js:21` |
| D-36 | Destinos derivados de `atos_da_concessao`. Cartões recebidos ficam sem arraste. `app/core/views_contas_setores.py:303` |
| D-37 | Enter e Espaço acionam a gaveta pelo cartão. `app/static/js/contas-setores.js:75` |
| D-38 | Escape cancela o gesto ou a confirmação. Fechamento recupera o cartão acionador, inclusive após substituição do quadro. `app/static/js/contas-setores.js:81`, `app/templates/core/config/contas_setores.html:212` |
| D-39 | Soltura válida submete à confirmação da casa. `app/static/js/contas-setores.js:46`, `app/templates/core/_dialogo.html:247` |
| D-40 | Desfazer é apresentado pela revisão auditada correspondente à revisão apresentada. `app/core/views_contas_setores.py:345` |
| D-41 | Despacho para `desfazer_quadro(ato_id, **comum)`. `app/core/views_contas_setores.py:538` |
| D-42 | Fotografia, revisão nova e ato revertido vêm do escritor vigente. `app/colaboradores/services/contas_setores.py:496-515` |
| D-43 | Recusas devolvem o quadro atualizado. Prova HTTP com outra sessão preparada. `app/core/views_contas_setores.py:545`, `app/core/tests/test_contas_setores_tela.py:470` |
| D-44 | Cobertura possui seu próprio escritor. Teste recusa seu identificador como alvo de Desfazer. `app/core/tests/test_contas_setores_tela.py:358` |
| D-45 | Atividades apresenta a referência do ato revertido, pelo leitor existente. `app/core/atos_de_gestao.py:407` |
| D-46 | Gestos e gaveta usam a mesma porta e o mesmo escritor. `app/core/views_contas_setores.py:524` |
| D-47 | Fotografia conferida pela revisão e descarte de fragmentos regressivos. `app/core/views_contas_setores.py:330`, `app/static/js/contas-setores.js:92` |
| D-48 | Formulários e abertura da gaveta conservam `app=1`. `app/templates/core/config/contas_setores.html:191`, `app/templates/core/config/_contas_setores_setores.html:4` |
| D-49 | Grade existente, largura da gaveta limitada ao viewport e smoke preparado para 1440 e 375 px. `app/templates/core/config/contas_setores.html:18,193`, `app/core/tests/test_smoke_contas_setores.py:409` |
| D-50 | Smoke com POST real, CSRF obrigatório, contagem de gravações e navegações. `app/core/tests/test_smoke_contas_setores.py:434` |
| D-51 | JSP04, pessoa atribuída, redefinição, empréstimo, Atividades e comparação dos direitos. `app/core/tests/test_smoke_contas_setores.py:408`, `app/core/tests/test_contas_setores_tela.py:237` |
| D-52 | Aviso de configuração para a virada nas três superfícies. `app/templates/core/config/_contas_setores_setores.html:2`, `app/templates/core/config/_contas_setores_modulo.html:7`, `app/templates/core/config/_contas_setores_conta.html:58` |

## 3. RED-CERTO

Mutantes literais destinados à sessão. A execução dos RED e a morte dos mutantes estão **[nao verificado]**.

| RED | Defeito literal a plantar | Teste | [nao verificado]
|---|---|---|
| R33 | Retirar `form.requestSubmit()` da soltura. | `app/core/tests/test_smoke_contas_setores.py:340` |
| R34 | Introduzir `if (e.pointerType !== 'mouse') return;` no `pointerdown`. | `app/core/tests/test_smoke_contas_setores.py:412` |
| R35 | Inicializar `gesto.moveu` com `true`. | `app/core/tests/test_smoke_contas_setores.py:354` |
| R36 | Retirar `if (!e.repeat) e.target.click()` após `preventDefault()`. | `app/core/tests/test_smoke_contas_setores.py:368` |
| R37 | Retirar `data-confirmar` do formulário de arraste ou retirar a condição `cartao.dataset.arrastar.split(' ').includes(...)`. | `app/core/tests/test_smoke_contas_setores.py:337` |
| R38 | Trocar `'' if emprestado else ' '.join(...)` por `' '.join(...)`. | `app/core/tests/test_smoke_contas_setores.py:352` |
| R39 | Trocar a consulta a `atos_da_concessao` por `c.setor_id != c.modulo.setor_dono_id`, liberando também os protegidos. | `app/core/tests/test_contas_setores_sombra.py:461` |
| R40 | Retirar `foco?.focus()` no fechamento da gaveta. | `app/core/tests/test_smoke_contas_setores.py:364,373` |
| R41 | Trocar `concessao.nivel_atual = niveis[str(concessao.pk)]` por `concessao.nivel_atual = concessao.nivel_fabrica`. | `app/core/tests/test_contas_setores_tela.py:448` |
| R42 | Passar `fotografia=json.loads(dados['fotografia'])` ao escritor e substituir nele a fotografia auditada por `fotografia['niveis']`. | `app/core/tests/test_contas_setores_tela.py:455` |
| R43 | Retirar a comparação `ato.valor_depois['revisao'] != RevisaoContas.objects.get(pk=1).revisao`. | `app/core/tests/test_contas_setores_tela.py:470` |
| R44 | Admitir `CoberturaSetor/iniciar_cobertura` no filtro reversível e usar `ato.valor_antes.get('niveis', {})`. | `app/core/tests/test_contas_setores_tela.py:358` |
| R45 | Retirar `valor_depois__revisao=revisao` da consulta do botão Desfazer. | `app/core/tests/test_contas_setores_tela.py:465` |
| R46 | Retirar `Regra(_t('ConcessaoModulo', 'desfazer_quadro'), ...)`. | `app/core/tests/test_contas_setores_atividades.py:254` |
| R47 | Acrescentar ao gesto um `htmx.ajax('POST', form.action, {values: Object.fromEntries(new FormData(form))})`, conservando o envio confirmado. | `app/core/tests/test_smoke_contas_setores.py:446` |
| R48 | Trocar `receberQuadro(e, aposentada)` por `receberQuadro(e)`. | `app/core/tests/test_smoke_contas_setores.py:393` |
| R49 | Retirar o bloco que recusa `Number(novo.dataset.revisao) < Number(atual.dataset.revisao)`. | `app/core/tests/test_smoke_contas_setores.py:386` |
| R50 | Retirar `url.searchParams.set('app', '1')` ou fixar `drawer.style.width = '520px'` e `drawer.style.maxWidth = 'none'`. | `app/core/tests/test_smoke_contas_setores.py:360,449` |
| R51 | Substituir o POST confirmado pela inserção local de um cartão clonado e incremento local da revisão. | `app/core/tests/test_smoke_contas_setores.py:446-458` |
| R52 | Atribuir `c.nivel_atual = c.nivel_fabrica` às concessões da fotografia da gaveta da conta antes de chamar sua projeção. | `app/core/tests/test_smoke_contas_setores.py:362` |
| R53 | Trocar o rótulo visível por `Desfazer alteração`. | `app/core/tests/test_contas_setores_tela.py:454` |
| R54 | Inserir `location.reload()` após o POST bem-sucedido. | `app/core/tests/test_smoke_contas_setores.py:449` |

## 4. Selos ajustados

- R7 conserva a conferência integral do catálogo e acompanha o campo de destinos agregado à projeção. `app/core/tests/test_contas_setores_sombra.py:199`
- R8 admite o formulário autorizado de empréstimo e conserva as demais recusas. `app/core/tests/test_contas_setores_sombra.py:241`
- U8 exige os 11 cartões emprestáveis e identifica os três protegidos, conservando a ressalva do Campo. `app/core/tests/test_contas_setores_sombra.py:441`
- R14 ganha tentativa forjada de Desfazer uma cobertura. `app/core/tests/test_contas_setores_tela.py:358`
- O selo de Atividades ganha o ato reverso e sua autoria histórica. `app/core/tests/test_contas_setores_atividades.py:238`

A prova anterior de concorrência do Miolo permanece disponível para a sessão. `app/colaboradores/tests/test_contas_setores_escritor.py:784`

## 5. Censo dos leitores e escritores

**Leitores**

- Quadro e revisão — `app/core/views_contas_setores.py:303-350`.
- Gavetas do módulo e da conta — `app/core/views_contas_setores.py:354,461`.
- Projeção compartilhada — `app/colaboradores/queries.py:114-156`.
- Atividades e Gestão de campo — `app/core/atos_de_gestao.py:407,639,679,720`.
- Autoridade dos direitos legados — `app/colaboradores/mixins.py:334`.

**Escritores**

- Porta HTTP protegida — `app/core/views_contas_setores.py:574-577`.
- Coordenador, revisão e auditoria — `app/colaboradores/services/contas_setores.py:154-177`.
- Concessões e Desfazer — `app/colaboradores/services/contas_setores.py:464-515`.
- Cobertura — `app/colaboradores/services/contas_setores.py:524-553`.
- Auditoria estrita — `app/core/observ.py:94`.

## 6. Caso JSP04 e pendências

O smoke preparado percorre arraste, toque simples, Enter, Espaço, confirmação, Desfazer, as duas gavetas, Atividades e cobertura com encerramento. Executa em 1440 px na casca web e 375 px na casca aplicativo. Os eventos de ponteiro são produzidos pelo script de teste dentro do Chromium. `app/core/tests/test_smoke_contas_setores.py:288-458`

A expiração exclusiva da cobertura DP integra também o caso JSP04 por HTTP, com relógio congelado na data final. `app/core/tests/test_contas_setores_tela.py:279`

**Achado para a sessão antes do pouso:** o escritor preexistente `desfazer_quadro` carece da releitura do ator sob trava utilizada pelos demais atos do quadro. A porta antiga pode alterar o acesso integral da conta diretamente pelo escritor de credenciais. Uma correção na origem exigiria incluir `app/colaboradores/services/contas_setores.py` na autorização de arquivos. A corrida correspondente está [nao verificado]. `app/colaboradores/services/contas_setores.py:161-177,442,496`, `app/core/views_usuarios.py:86-98`, `app/core/credenciais.py:466`

Conferências efetuadas:

- `git diff --check` sem apontamentos e análise sintática por AST dos seis arquivos Python alterados.
- Execução dos RED, mutantes, navegador, ruff e suíte [nao verificado]. [nao verificado]
- `bin/node_check.sh` pendente com a sessão, pois chama Docker, proibido nesta construção. `bin/node_check.sh:37`
- Invariância das 27 contas reais, incluindo as 891 comparações legadas e 378 equivalências [nao verificado].

**LEI-AKITA:** origem=app/colaboradores/services/contas_setores.py:154-177,464-553, testemunha=app/colaboradores/queries.py:114-156 e LogAuditoria, RED=R33-R54, quem-mais-le=quadro, gavetas, Atividades, Gestão de campo e duas cascas, juizes novos=0, padrao=Single Source of Truth.

**Perguntas de lei: 0.**

## 29/12 01:29 · sessao 4e44572b3a17 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit 869794e569d99935c0dd994cf83d6dc6f9c0a15a | proximo: corrigir alcance da cerca | onde: app/chamados/services/disputa_emissao.py:941

**BLOQUEIO 1 — a cerca cala cobrança que já nascia.**

- Reproduzir H12: turno 20/11 das 22h às 02h fechado; novo vínculo diurno em 21/11, entrada às 06h e saída faltando. Marcar a competência 12 como entregue por TXT ou paga fora.
- A guarda anterior do classificador não calava esse dia, pois o novo vínculo é diurno. A cerca nova encontra o turno fechado da véspera e cala a saída devida. `app/escala/servico_jornada.py:242`, `app/chamados/services/disputa_emissao.py:799,941`
- RED pela porta das entradas pendentes: aproveitar H12, marcar a competência 12 e chamar `_pendentes_20` para a nova entrada. A asserção de uma pergunta falharia, por leitura. `app/chamados/tests/test_guard_cross_meianoite.py:196`, `app/chamados/tests/test_hx_entradas_pendentes.py:16`

**Respostas**

1. **Item 2 de x_3:** fechado para o caso de origem. Ambas as portas consultam o juiz, que reconhece TXT vigente e pagamento externo ativo. `app/chamados/services/disputa_emissao.py:802,850,941`, `app/folha/services/competencia_paga.py:23,53`

2. **Demais turnos:**
   - Batida anulada por retratação sai do universo apurável. `app/ponto/turnos.py:3022`
   - Entrada corrigida sem concorrente conserva a absolvição do turno fechado. Com concorrente aberto, conserva a cobrança. `app/chamados/services/disputa_emissao.py:823,840`
   - Dois turnos no mesmo dia são distinguidos pelo carimbo da entrada. `app/chamados/services/disputa_emissao.py:823,840`
   - Turno da véspera com mudança de vínculo expõe o bloqueio acima.

3. **Ata e toque:** a ata tem precedência e caminho próprio de emissão. O teste do toque cobre essa modalidade. `app/chamados/services/disputa_emissao.py:896,1352`, `app/chamados/tests/test_guard_cross_meianoite.py:366`. O toque sobre chamado legado fica na fila 1.

4. **Duplicação:** o caso aberto tem teste de contagem unitária. As duas portas convergem em `PerguntaDisputa.abrir`, com trava do colaborador e deduplicação pela identidade. `app/chamados/tests/test_guard_cross_meianoite.py:355`, `app/chamados/models.py:3514,3594,4446`

5. **Causa nova:** cadastrada com rótulo e dono admin. Contador, placar e resposta ao copiloto aceitam causas dinamicamente. O comando de repasse seleciona somente `fabrica_nao_rodou`. `app/chamados/services/pergunta_no_app.py:42,270,293`, `bin/placar_code.sh:321`, `app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:22`

6. **Custo:** o classificador noturno reutiliza a carga de turnos, inclusive em lote. A cerca acrescenta leitura avulsa de turnos por classificação acusadora e, havendo vizinho, consulta do corte da empresa mais duas consultas do juiz de competência. A retenção também repete essa leitura por chamado. `app/escala/servico_jornada.py:257,412`, `app/chamados/services/disputa_emissao.py:799,941`, `app/ponto/janelas.py:59`, `app/folha/services/competencia_paga.py:33`, `app/chamados/services/pergunta_no_app.py:217`

7. **Testes:** as asserções antigas foram preservadas, mas as fixtures vizinhas passaram a usar `bulk_create`, perdendo a passagem pelos sinais de gravação. `app/chamados/tests/test_guard_cross_meianoite.py:37,49`, `app/ponto/signals.py:45,167`

**Fila (4)**

- Code — conferir toque sobre chamado legado, pois a porta manual só repassa `fabrica_nao_rodou`. Resultado após rejulgamento [nao verificado]. `app/chamados/services/cobrar_dia.py:44`
- Code — medir consultas adicionais no cron e no lote. `app/chamados/services/disputa_emissao.py:799,941`
- Code — preservar a cobertura dos sinais nos testes vizinhos. `app/chamados/tests/test_guard_cross_meianoite.py:37,49`
- Code — conferir emissão direta pela batida, que consulta o classificador sem a cerca e gera perguntas antes das entradas pendentes. Contraexemplo completo [nao verificado]. `app/api/views.py:645,775`, `app/chamados/services/disputa_emissao.py:771`

**Minutos:** nenhuma alteração direta identificada no diff fornecido. Igualdade numérica na árvore que subirá [nao verificado].

Repositório sem metadados Git disponíveis. Identidade do commit [nao verificado]. Leitura realizada sem execução de testes ou acesso à produção. [nao verificado]

## 29/12 01:25 · sessao 28fac44fc9df · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: achado | produto 12 linhas de 12, teste 274 de 320 no arquivo | proximo: resolver saldo de B1 e certificar REDs | onde: app/relatorios/cartao_pela_celula.py:439

### Bloqueios

| Bloqueio | Entrega |
|---|---|
| B1 | Cartão livre corrigido quando as datas de falta estão alcançadas pela vigência. Resta o recorte misto sem abono retirado. `app/relatorios/cartao_pela_celula.py:439` |
| B2 | Palavra do dia descontado usa o rateio da folha. `app/ponto/services/dia_decidido.py:555` |
| B3 | Mapa vazio de vigência por CNPJ, consultado na função existente. `app/folha/export.py:127` |

### Mutantes para o Code

- **B1, F6:** substituir `livre_alcancado or any(not desconta for _, _, _, desconta in parcelas)` por `any(not desconta for _, _, _, desconta in parcelas)`. RED esperado na contagem de dezembro. `app/folha/tests/test_falta_coberta_por_abono.py:172`
- **B2, F3:** substituir `minutos = _rateio_por_dia(ausencia, ausencia.data, ausencia.data).get(ausencia.data, 0)` por `minutos = ausencia.minutos`. RED esperado nas 8h das pontas. `app/folha/tests/test_falta_coberta_por_abono.py:118`
- **B3, F5:** substituir a atribuição de `horizonte` por `horizonte = HORIZONTE_FALTA_COBERTA`. RED esperado na empresa com vigência excepcional. `app/folha/tests/test_falta_coberta_por_abono.py:162`

### Saldo

O cartão recebe as horas de falta agregadas do motor. Para corrigir exclusivamente os dias alcançados em um recorte misto, preservando as horas históricas e evitando novas consultas, falta transportar os minutos por dia pelo vizinho `app/ponto/services/espelho.py:1354`. Esse arquivo está fora da lista autorizada.

### Conferência

- Quatro arquivos alterados, com 42 linhas de teste entrando e 42 saindo. [nao verificado]
- Sintaxe Python e `git diff --check` conferidos.
- REDs executados, mutantes mortos, suíte e medida de produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/export.py:95,127, testemunha=minutos_de_falta_por_dia e datas_falta_janela, RED=app/folha/tests/test_falta_coberta_por_abono.py:110,139,168, quem-mais-le=cartão, espelho, rescisão, férias e TXT, juizes novos=0, padrao=Single Source of Truth.

## 29/12 01:17 · sessao b3bb236cfefa · - · - · origem=Ronald (tmux)

Lotes 1 e 2 conferidos e referências enviadas ao coordenador. Pontos críticos adicionais:

- A migration deve invalidar fotografias da T2 tanto na ida quanto na volta. `app/colaboradores/services/contas_setores.py:496-513`.
- O teste antigo de migration precisa restaurar a folha 0063 ao terminar. `app/colaboradores/tests/test_contas_setores_migration.py:14-24`.
- Toda alteração funcional de `estrutura.py`, `contas_setores.py` e `credenciais.py` deve pertencer ao lote 2, inclusive as guardas de credenciais consumidas pelo lote 3.
- A ligação Campo bloqueada continua ocupando sua espécie e segurando a retirada do titular enquanto houver postos. `app/colaboradores/services/estrutura.py:336-340,492-516`.
- Os limites efetivos do diff e os tempos de execução permanecem [nao verificado].

## 29/12 01:17 · sessao 1e7351b6b246 · - · - · origem=Ronald (tmux)

Lote 3 conferido. As duas APIs e o site compartilham `autenticar_colaborador`; os dois refresh e JWT compartilham `confere`. Webview tem emissão e consumo independentes. `tem_acao` mantém as guardas e a disjunção atuais. `app/api/login_helpers.py:130-175`, `app/api/credencial.py:105-150,187-199`, `app/api/views.py:120,219,3021`, `app/api/views_core.py:170,199`, `app/core/views.py:47,1253`, `app/colaboradores/mixins.py:334-348`.

A fronteira recomendada coloca `app/core/credenciais.py` integralmente no lote 2. O lote 3 testa as recusas dos escritores e fecha as demais portas. A criação Campo precisa conservar `User/criar_usuario_adm`, sem senha ou marca, pois essa é a trilha que Atividades lê. `app/core/credenciais.py:338-355`, `app/core/atos_de_gestao.py:327,414`.

A árvore também admite autenticação por sessão na API e expõe `/admin/` no schema público, cuja lista de aplicativos exclui `colaboradores`. As novas guardas devem preservar esse caminho. `app/config/settings/base.py:34-41`, `app/config/urls_public.py:7`, `app/config/settings/saas.py:22-49`.

As referências, exceções, textos propostos e ajustes dos testes antigos foram encaminhados ao agente principal. Nenhum arquivo gravado, nenhuma suíte executada. [nao verificado]

## 29/12 01:17 · sessao 2352141a714f · - · - · origem=Ronald (tmux)

Conferência do lote 5 concluída em leitura. Remeter ao lote 2 o escritor canônico de postos e ligações, incluindo `motivos_para_receber_postos` e as travas. `app/colaboradores/services/estrutura.py:190-244,349-403`

**Achados que o contrato precisa incorporar:**

- O Desfazer de Soltar exige retirar a supressão explícita do ato no JavaScript e comparar os postos com o destino efetivamente selecionado. `app/templates/core/partials/_supervisores_script.html:178,197-202`
- A gaveta permanece aberta após Soltar quando a pessoa continua no quadro por ter Campo ativa. A linha permanece mesmo sem postos. `app/core/views_supervisao_campo.py:69-101`
- O filtro de destino de + Supervisor já aceita `?setor=CAMPO`. Preservar `app=1`. `app/core/views_contas_setores.py:395-401`
- O histórico já reúne os períodos de uma pessoa por conta. Acrescentar o código de cada ato, preservando o PK consumido por Atividades, e apresentá-lo em HTML e PDF. `app/core/atos_de_gestao.py:625-635,677-715`, `app/templates/core/partials/_painel_campo_dia.html:25`, `app/core/views_painel_campo.py:203-209`
- Os testes das rotas eliminadas também estão em `app/core/tests/test_chave_contas.py:484,511,816-818,960` e `app/colaboradores/tests/test_ligacao_conta.py:525,766-829`. Devem pertencer exclusivamente aos lotes anteriores, migrando os casos ainda pertinentes para os escritores da T1.
- Fixtures de postos adicionais precisam receber Campo em vez de depender da conta interna: `app/colaboradores/tests/test_gaveta_do_posto.py:90,98,114`, `app/core/tests/test_smoke_gaveta_do_posto.py:233`, `app/core/tests/test_painel_campo_postos.py:112,160,224,233`.
- A remoção da busca, escolha de conta e ligação pelo quadro inclui os estados JavaScript órfãos, o fragmento `_supervisores_pessoas.html` e as respectivas rotas. `app/core/urls.py:57,65-68`, `app/core/views_supervisao_campo.py:52-66,118-154,208-251`, `app/templates/core/partials/_supervisores_script.html:265-484`, `app/docs/LEIS.md:139`

Cabimento efetivo, REDs, navegador e contagem por diff [nao verificado].

## 29/12 01:16 · sessao 026451197f71 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | produto 190 de 190, teste 220 de 220 | proximo: sessão executar RED-CERTO e provas | onde: app/core/tests/test_gestao_campo.py:170

## Fatia 1/3 — Postos

Construção entregue na cópia, sobre a base solicitada.

- Recorte compartilhado pelo login pessoal, ligação válida e dono efetivo do posto. `app/colaboradores/services/estrutura.py:341`
- Lista, busca e detalhe territorialmente restritos, com equipe, escala vigente e turno aberto. `app/core/views_gestao_campo.py:22-52`
- Portas limitadas a GET e HEAD, protegidas pelo direito e carimbo existentes. `app/core/views_gestao_campo.py:11-42`
- Template compartilhado, com retorno do detalhe para Postos. `app/templates/core/gestao_campo.html:1-37`

### Diff entregue

| Arquivo | Entraram | Saíram |
|---|---:|---:|
| `estrutura.py` | 12 | 0 |
| `gestao_campo_exemplo.py` | 0 | 50 |
| `urls.py` | 1 | 0 |
| `views_gestao_campo.py` | 39 | 6 |
| `views_supervisao_campo.py` | 7 | 4 |
| `gestao_campo.html` | 33 | 38 |
| **Produto** | **92** | **98** |
| `test_gestao_campo.py` | 126 | 94 |
| **Total** | **218** | **192** |

Saldo disponível de **0 linhas de produto e 0 de teste**. Totais conferidos por `git diff --numstat`. [nao verificado]

## RED-CERTO

Testes escritos antes da alteração do produto. Sintaxe Python conferida por AST e `git diff --check` sem apontamentos. [nao verificado]

A execução HTTP, a falha observada e a morte dos mutantes estão **[nao verificado]**, pois esta chamada proíbe acesso ao banco e execução da suíte pelo construtor. [nao verificado]

| RED | Defeito a plantar |
|---|---|
| R1 | Chamar `postos_com_equipe()` sem recorte. |
| R2 | Buscar o posto diretamente pelo PK. |
| R3 | Retirar a restrição de pessoas de `qs_colaborador`. |
| R4 | Reutilizar na sessão os IDs anteriormente autorizados. |
| R5 | Aceitar qualquer ligação vigente, inclusive conta desativada. |
| R6 | Devolver todos os postos na ausência de pessoa ou ligação. |
| R7 | Conceder visão integral ao superusuário. |
| R8 | Trocar `carimbo_app` por `modo_app` ou retirar `tem_acao`. |
| R9 | Retirar a guarda dos métodos de qualquer porta. |
| R10 | Inserir `LogAuditoria.objects.create()` durante GET. |
| R11 | Contar os postos antes da busca. |
| R12 | Eliminar postos sem integrantes. |
| R13 | Restringir turnos à data civil corrente. |
| R14 | Contar toda a equipe como presente. |
| R15 | Acrescentar `Completos 0` ou aba Semana. |
| R16 | Carregar equipes por posto ou escalas por pessoa. |
| R17 | Exibir incondicionalmente o posto da escala. |
| R18 | Retirar o link do detalhe ou impor largura superior a 375 px. |

Asserções correspondentes em `app/core/tests/test_gestao_campo.py:170-260`, incluindo 100 integrantes, captura de SQL, renderização das duas cascas e navegação.

## Inventário

- **Origem do recorte:** `app/colaboradores/services/estrutura.py:149-164,326-350`.
- **Leitores de equipe e escala:** `app/core/views_supervisao_campo.py:23-52`, `app/colaboradores/services/gaveta_posto.py:28-51`.
- **Consumidores administrativos:** `app/core/views_painel_campo.py:107,158`.
- **Escritores existentes:** atribuição e retirada de postos, `app/colaboradores/services/estrutura.py:167-305`. Ligação e troca de conta, `app/colaboradores/services/estrutura.py:420-480`. Privilégios, `app/core/admin.py:114-160`.

**ENTRADA-DE-OBRA** já registrada na base em `app/docs/RELATO.md:27843`.

## AVISO AO RONALD — preparado para o pouso [nao verificado]

1. No Django Admin, em `/admin/auth/user/`, conceder ao login pessoal a permissão **Gestao de campo no app**. `app/core/admin.py:114-160`
2. Em `/gestao-de-campo/`, ligar a conta de gestão válida à pessoa e depois atribuir seus postos. `app/core/urls.py:49,62-65`
3. No aparelho, entrar pelo login pessoal e tocar **Gestão**, no painel Administração ou no quadro SUPERVISÃO de Chamados. `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:758`

Medianas de dez aberturas, bateria, suíte inteira, parecer do verificador e pouso individual **[nao verificado]**. A fatia aguarda essas provas antes do APROVA-DIFF. [nao verificado]

## 29/12 01:11 · sessao 2014828ad923 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: nao cabe | produto 602 de 450, teste 568 de 550 | lotes 6 | perguntas de lei: 0 | onde: app/colaboradores/models.py:690

Os tamanhos são orçamentos de linhas incluídas mais excluídas, sem diff construído. [nao verificado]

## 1. Censo dos leitores

| Leitor | Pergunta de hoje → pergunta da fatia |
|---|---|
| app/colaboradores/services/desligamento.py:187 | Uma conta da pessoa → ambas. |
| app/colaboradores/services/estrutura.py:327 | Contas de gestão válidas → exclusivamente internas. |
| app/colaboradores/services/estrutura.py:336 | Ligações vivas, inclusive bloqueadas → ambas, com filtro no consumidor. |
| app/colaboradores/services/estrutura.py:349 | Pessoa com conta de gestão válida → pessoa com Campo ativa. |
| app/colaboradores/services/estrutura.py:379 | Ligações a travar por pessoa → ambas, conservando a ordem de trava. |
| app/colaboradores/services/estrutura.py:418 | Conta elegível para ligação → interna pelas regras atuais, Campo exclusivamente pelo ato autorizado da T1. |
| app/colaboradores/services/estrutura.py:429 | Pessoa livre de qualquer conta → livre da espécie pretendida. |
| app/colaboradores/services/estrutura.py:476 | Conta já ocupada ou pessoa já ligada → conta ocupada ou pessoa ligada à mesma espécie. |
| app/colaboradores/services/estrutura.py:490 | Postos impedem liberar conta de gestão → impedem liberar ou trocar titular de Campo. |
| app/core/views_supervisao_campo.py:69 | União dos donos de postos e pessoas ligadas a contas → união dos donos e titulares de Campo ativa. |
| app/core/views_supervisao_campo.py:118 | Contas de gestão livres → leitor sai com a escolha de conta. |
| app/core/views_supervisao_campo.py:137 | Destinos com conta de gestão válida → destinos com Campo ativa. |
| app/core/views_supervisao_campo.py:150 | Busca entre colaboradores → sai. |
| app/core/views_supervisao_campo.py:239 | Excluir supervisor e ligação → soltar postos, conservando as contas. |

**Leitores por usuário da conta.** Continuam singulares porque cada conta conserva um titular por vez. Abrangem admissão, troca, cobertura, retrato da lista, gaveta, histórico da conta e credencial. A busca de titulares da gaveta passa a receber a espécie da conta. `app/colaboradores/services/contas_setores.py:140,187,248,484`, `app/core/views_contas_setores.py:359,403,415,439,469`, `app/core/credenciais.py:459`.

**Donos dos postos.** A pergunta sobre propriedade continua independente de qualquer conta. Conferidos os consumidores em `app/colaboradores/mixins.py:229`, `app/colaboradores/views.py:724`, `app/chamados/services/resolver.py:270`, `app/escala/services/furos_diarios.py:144`, `app/core/views_supervisao_campo.py:27,239` e `app/colaboradores/services/estrutura.py:223,303,496`.

**Direito no celular.** Conservam a pergunta `tem_acao(user, 'gestao_campo')` o ícone da API e a página. O atendimento pessoal consome a mesma resposta. `app/api/painel_do_app.py:58`, `app/core/views_gestao_campo.py:9`, `app/chamados/views.py:740,758`, `app/templates/chamados/meu_atendimento.html:51`.

**Nome e identidade.** O login pessoal continua sendo `Colaborador.usuario`. O normalizador aceita texto como nome de usuário. A identificação de CAMPO01 vem de `ContaEquipe.setor_id`, sem depender do prefixo digitado. `app/colaboradores/models.py:351,751`, `app/core/identifiers.py:81`, `app/colaboradores/services/contas_setores.py:88`.

A tela antiga seleciona contas pelo `is_staff`. O `/admin/` alcança usuários diretamente e exige proteção própria. `app/core/views_usuarios.py:93,164,213,349`, `app/core/admin.py:139`.

**Retrato e trilha.** O retrato da T2 continua agrupado por usuário da conta. O histórico já reúne vínculos por pessoa e intervalo de tempo. Passa a apresentar também o código da conta em cada ato, no HTML e no PDF. `app/core/views_contas_setores.py:124,192,359`, `app/core/atos_de_gestao.py:595,604,655,698`, `app/core/views_painel_campo.py:203`.

O recorte das três futuras telas junta somente ligações Campo ativas e `donos_dos_postos`. Essa junção pertence à obra das três telas, conforme x_1(6), sobre as fontes de `app/colaboradores/services/estrutura.py:150,336`.

## 2. Onde mora a espécie

Uma coluna `especie`, obrigatória, em `LigacaoConta`, com valores `interna` e `campo`. A trava parcial passa a ser:

```python
UniqueConstraint(
    fields=['colaborador', 'especie'],
    condition=Q(fim__isnull=True),
    name='ligacao_conta_uma_conta_por_vez',
)
```

Conserva-se a unicidade de titular vivo por usuário. Campo exige colaborador, enquanto interna admite pessoa de fora. `app/colaboradores/models.py:670-700`.

O escritor `ligar_conta` deriva a espécie do setor de `ContaEquipe`. Conta antiga ainda sem classificação é interna. `ligar_externo` escreve exclusivamente interna. `app/colaboradores/services/estrutura.py:434,457`, `app/colaboradores/models.py:751`.

O banco confere os dois lados por gatilho:

- Inserção ou alteração da ligação confere o setor.
- Inserção ou exclusão da identidade da conta confere as ligações existentes.
- Ambos serializam a conferência pela mesma linha de `auth_user`. Aproveita-se a imutabilidade de setor já protegida pela 0060. `app/colaboradores/migrations/0060_contas_e_setores.py:101-119`.

**Migration 0063**, se a T2 terminar em 0062. Uma transação adiciona a coluna, preenche as ligações existentes como internas, instala a nova unicidade e os gatilhos. Conserva IDs, titulares, datas e todas as linhas. `app/colaboradores/migrations/0062_conta_praca.py:6`, `app/colaboradores/models.py:688-699`.

A volta imediata é possível. Depois de existirem duas ligações vivas por pessoa, a volta à restrição antiga deve recusar atomicamente até que a situação seja resolvida pelos escritores autorizados. `app/colaboradores/models.py:690`.

A sonda x_7 informa uma ligação. O preenchimento envolve esse pequeno universo, mas o tempo real de aquisição e duração das travas em produção é [nao verificado].

## 3. Quem responde `gestao_campo`

**Escolha: derivar a resposta no próprio `tem_acao`.**

Depois das guardas atuais de usuário ativo e superusuário, consultar uma ligação viva de espécie Campo cujo colaborador tenha o login pessoal consultado e cuja conta esteja ativa. Excluir `gestao_campo` da consulta de permissões nativas, preservando o OR quando forem pedidas outras ações. `app/colaboradores/mixins.py:334-348`.

| Saída | Consequência |
|---|---|
| Derivação pela ligação | Uma consulta `EXISTS` quando se pergunta pelo Campo. Nenhuma consulta adicional nas demais ações. |
| Gravar e retirar permissão | Exige sincronizar atribuição, liberação, troca, bloqueio, reativação e desligamento, além de tratar as concessões avulsas existentes. |

A primeira atende origem única, juiz único e escritor único. As duas fontes efetivas são o titular e o estado da própria conta. `CLAUDE.md:11-15,26-28`, `app/core/juizes.py:3-8`, `app/core/portas.py:471-474`.

A permissão avulsa já cadastrada permanece como registro inerte. Alterá-la no quadro antigo, em grupos ou no `/admin/` não concede nem retira acesso efetivo ao Campo. `app/core/views_quadro.py:17-48`, `app/core/admin.py:139,239`, `app/colaboradores/mixins.py:334`.

Pela sonda x_7, um login pessoal perde o acesso conferido exclusivamente por essa permissão. Os dez superusuários ativos conservam sua resposta. [nao verificado na produção após o pouso] [nao verificado]

## 4. A conta que não entra

Campo nasce ativa, sem senha utilizável, sem `is_staff`, sem `is_superuser` e sem grupos administrativos. `app/colaboradores/services/contas_setores.py:288-301`.

| Porta | Recusa proposta |
|---|---|
| Site e PWA | `autenticar_colaborador` recusa Campo explicitamente. `app/core/views.py:47`, `app/api/login_helpers.py:132`. |
| API e aplicativo | Mesma recusa, nos dois kernels. `app/api/views.py:219`, `app/api/views_core.py:199`. |
| Token existente e renovação | Recusa em `confere`, antes do ramo de token legado. `app/api/credencial.py:105,185`, `app/api/views.py:117`, `app/api/views_core.py:169`. |
| Entrada da webview | Recusa na emissão e antes de consumir o token que faz login direto. `app/api/views.py:3021`, `app/core/views.py:1253`. |
| `/admin/` | Sem senha e sem staff. Formulário administrativo recusa Campo explicitamente. Edição, senha e exclusão também recusadas. `app/config/urls.py:25`, `app/core/admin.py:139-229`. |
| Redefinir e exigir troca | Recusa no escritor de credenciais. `app/core/credenciais.py:329-395`. |
| Troca pelo titular | Recusa no escritor, compartilhada pelas três portas. `app/core/credenciais.py:500`, `app/core/views.py:291`, `app/api/views.py:2888`, `app/api/views_core.py:1194`. |

Senha inutilizável impede autenticação por senha. Tokens e a entrada direta da webview precisam das suas próprias guardas. `app/api/credencial.py:105`, `app/core/views.py:1267`.

`is_admin_user`, tanto na forma de objeto como na forma de filtro, exclui Campo pelo setor. `app/api/login_helpers.py:88-100`.

Porta autônoma de recuperação de senha esquecida não localizada. [nao verificado]

## 5. Os atos

| Ato | Escritor e mudança |
|---|---|
| Criar | `criar_conta` chama `_setor` permitindo Campo exclusivamente nessa porta, usa `_codigo`, não gera senha nem marca provisória. `app/colaboradores/services/contas_setores.py:69,88,288`. |
| Atribuir, trocar, liberar | `definir_pessoa` e o escritor de ligação, com disponibilidade por espécie. Recusa externo e alteração de titular Campo com postos. `app/colaboradores/services/contas_setores.py:303`, `app/colaboradores/services/estrutura.py:429,490`. |
| Bloquear | Escritor de credenciais, conservando os postos e a ligação Campo. `app/core/credenciais.py:412,445`. |
| Reativar | Mesmo escritor, permitindo Campo sem redefinir senha. Conserva a recusa para titular desligado. `app/core/credenciais.py:445-465`. |
| Praças | `definir_pracas`, com validação e trilha atuais. `app/colaboradores/services/contas_setores.py:303-399`. |

Redefinir, exigir, promover e rebaixar recebem recusa no escritor de credenciais. Cobrir recebe recusa tanto na origem como no destino Campo. Emprestar para Campo permanece recusado. `app/core/credenciais.py:329,466`, `app/colaboradores/services/contas_setores.py:411,489`, x_8, hunk `atos_da_concessao`.

Desligamento relê e bloqueia as duas contas dentro da transação existente, conserva as exceções de acesso integral, admin e sistema e junta os avisos. Falha na segunda trilha desfaz o ato inteiro. `app/colaboradores/services/desligamento.py:184,241,270`, `app/core/credenciais.py:412-426`.

## 6. Gestão de campo no computador

| Superfície | Contrato |
|---|---|
| Quadro Supervisores | Campo ativa com ou sem posto, mais donos sem acesso válido. Vermelho com **“Sem acesso de campo”** ou **“Acesso bloqueado”**. Sai o seletor de conta. `app/core/views_supervisao_campo.py:69`, `app/templates/core/partials/_supervisores_linha.html:2`. |
| Gaveta do supervisor | Código da conta, motivo no alto e Dar postos somente para pessoa elegível. `app/templates/core/partials/_supervisor_gaveta.html:1,19`. |
| Gaveta do posto e destinos | Apenas elegíveis pela mesma função de motivos. `app/core/views_supervisao_campo.py:137`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:221`. |
| + Supervisor | Superusuário vai a Contas e setores, filtro Campo. Para os demais, **“O acesso de campo se dá em Contas e setores.”** `app/templates/core/partials/_supervisores_quadros.html:21`. |
| Excluir | Vira **“Soltar”**, na linha e na gaveta. Transfere ou tira postos, conservando as contas. `app/core/views_supervisao_campo.py:225`, `app/templates/core/partials/_supervisor_gaveta.html:34`. |
| Desfazer | Oferecido quando a pessoa solta tem Campo ativa. A porta relê a validade, inclusive após bloqueio entre cliques. `app/colaboradores/services/estrutura.py:221-244`. |
| Histórico | Por pessoa, reúne as contas e apresenta o código de cada ato. `app/core/atos_de_gestao.py:595,655`, `app/core/views_painel_campo.py:203`. |

Saem os leitores de contas livres, a busca geral, a rota de ligar conta pelo painel e seus manipuladores JavaScript. `app/core/views_supervisao_campo.py:118,150,208,249`, `app/core/urls.py:56,64`, `app/templates/core/partials/_supervisores_script.html:161,265,349,387,458`.

A validação do destino em `por_postos_supervisor` e no desfazer passa pela função existente `motivos_para_receber_postos`, sob as travas de ligações e postos. `app/colaboradores/services/estrutura.py:221,349,379`.

## 7. Contas e setores

O filtro já contém Campo e `_equipe` já inclui contas classificadas sem depender de staff. A criação abre Campo. Classificar conta antiga e cobrir continuam com Campo recusado. `app/core/views_contas_setores.py:124,385`, `app/colaboradores/services/contas_setores.py:69,265,288,489`.

| Setor | Retirada do padrão de fábrica e atual |
|---|---|
| SUP | Minha equipe |
| GER | Minha equipe |
| Campo | Faltas, Férias, Escala e Postos |

A coluna Campo fica exclusivamente com Minha equipe e **“Só no celular”**. `app/colaboradores/migrations/0060_contas_e_setores.py:13-25`, `app/core/views_contas_setores.py:300-317`.

A migration guarda a fotografia dos níveis afetados, trava o quadro, desativa somente `concessao_fixa`, atualiza os níveis e reativa o gatilho dentro da mesma transação. A volta restaura a fotografia e o padrão anterior. `app/colaboradores/migrations/0060_contas_e_setores.py:61-87`.

Empréstimos internos existentes fora das concessões proibidas são conservados. Qualquer concessão atual indevida para Campo é zerada. O escritor de níveis impede sua recriação. `app/colaboradores/services/contas_setores.py:411,446,451`.

**Sobre a T2 de x_8:**

- `_fotografia` continua lendo por usuário e inclui Campo.
- `_contexto_modulo` inclui as contas Campo em Minha equipe.
- `atos_da_concessao` recusa todos os níveis proibidos.
- Os formulários novos de Cobrir e Encerrar não aparecem para Campo.
- Campo fica fora da comparação e da futura tabela da virada.

Pontos de encaixe na T1: `app/core/views_contas_setores.py:209,300,353,436`, `app/colaboradores/services/contas_setores.py:408,489`.

A migration incrementa `RevisaoContas`, invalidando o Desfazer de uma fotografia anterior ao pouso. O escritor também confere os níveis a restaurar. O lote 1 da T2 ainda não apresenta o botão Desfazer, mas o escritor já existe. `app/colaboradores/services/contas_setores.py:461-481`.

## 8. Estado no minuto depois do pouso [nao verificado]

Segundo x_7, com as consequências previstas pelo contrato:

| Dado | Estado esperado |
|---|---|
| 1 ligação existente | Conservada, espécie interna. |
| 216 postos ativos | Conservados. |
| 5 postos com dono, 1 dono distinto | Mesmos pares posto e dono. A pessoa aparece com “Sem acesso de campo”. |
| 1 login pessoal com direito direto | Permissão registrada, resposta efetiva falsa enquanto não receber Campo ativa. |
| 10 superusuários ativos | Resposta de superusuário preservada. |
| Perfil Supervisor de Posto | Continua com zero pessoas. |

A identidade comum entre o titular da ligação, o dono dos postos e o login com direito direto é [nao verificado]. As consequências acima decorrem de `app/colaboradores/models.py:670-700`, `app/colaboradores/services/estrutura.py:150` e `app/colaboradores/mixins.py:334`.

**Sonda de pouso, somente leitura.** Antes e depois, chamar `donos_dos_postos` para todos os IDs de postos ativos. Comparar a lista ordenada dos pares `(posto_id, dono_id ou None)`, ou seu hash, incluindo os postos soltos. A igualdade exige os mesmos 216 IDs e os mesmos cinco pares com dono. `app/colaboradores/services/estrutura.py:150-164`.

## 9. Tamanho e lotes

Estimativa bruta, por arquivo, sobre a T2 fornecida. Os números representam **entrada/saída** e são [nao verificado].

| Produto | + | − |
|---|---:|---:|
| app/colaboradores/models.py | 5 | 2 |
| app/colaboradores/migrations/0063 (nova) | 95 | 0 |
| app/colaboradores/services/estrutura.py | 25 | 12 |
| app/colaboradores/services/contas_setores.py | 37 | 15 |
| app/colaboradores/services/desligamento.py | 5 | 5 |
| app/colaboradores/mixins.py | 7 | 1 |
| app/api/login_helpers.py | 7 | 2 |
| app/api/credencial.py | 3 | 0 |
| app/api/views.py | 2 | 0 |
| app/core/views.py | 3 | 0 |
| app/core/admin.py | 15 | 1 |
| app/core/credenciais.py | 12 | 3 |
| app/core/views_quadro.py | 3 | 1 |
| app/core/views_contas_setores.py | 15 | 10 |
| app/core/views_supervisao_campo.py | 16 | 86 |
| app/core/views_painel_campo.py | 2 | 4 |
| app/core/urls.py | 0 | 3 |
| app/core/atos_de_gestao.py | 4 | 1 |
| app/templates/core/config/_contas_setores_conta.html | 8 | 6 |
| app/templates/core/config/_contas_setores_contas.html | 2 | 1 |
| app/templates/core/partials/_supervisores_quadros.html | 3 | 23 |
| app/templates/core/partials/_supervisores_linha.html | 3 | 10 |
| app/templates/core/partials/_supervisor_gaveta.html | 3 | 4 |
| app/templates/core/partials/_supervisores_pessoas.html | 0 | 10 |
| app/templates/core/partials/_supervisores_script.html | 15 | 110 |
| app/templates/core/partials/_painel_campo_dia.html | 1 | 1 |
| **Total** | **291** | **311** |

Testes, arquivos sob os respectivos diretórios `tests/`: [nao verificado]

| Arquivo | + | − |
|---|---:|---:|
| test_supervisao_campo.py | 45 | 45 |
| test_smoke_supervisao_campo.py | 40 | 45 |
| test_ligacao_conta.py | 10 | 10 |
| test_chave_contas.py | 10 | 10 |
| test_contas_setores_catalogo.py | 6 | 6 |
| test_contas_setores_quadro.py | 20 | 8 |
| test_contas_setores_sombra.py | 10 | 12 |
| test_contas_setores_tela.py | 4 | 4 |
| test_painel_campo.py | 5 | 1 |
| test_contas_setores_migration.py | 52 | 0 |
| test_contas_setores_escritor.py | 45 | 8 |
| test_porta_posto_supervisor.py | 22 | 10 |
| test_desligamento_bloqueia_conta.py | 25 | 4 |
| test_gestao_campo.py | 28 | 14 |
| test_painel_do_app.py | 8 | 4 |
| test_app_35.py | 5 | 2 |
| test_credencial_por_estado.py | 20 | 0 |
| test_login_campos.py | 12 | 0 |
| test_contrato_trocar_senha.py | 10 | 0 |
| test_r15_token_por_credencial.py | 8 | 0 |
| **Total** | **385** | **183** |

**Ordem dos lotes**, com RED antes de cada implementação e um único pouso ao final. Durações [nao verificado]. [nao verificado]

| Lote | Minutos | Entrega |
|---|---:|---|
| 1 | 28 | Modelo, migration reversível, gatilhos, unicidade concorrente e padrão de fábrica. |
| 2 | 32 | Escritores, separação das espécies, atos permitidos e desligamento atômico. |
| 3 | 30 | Todas as portas de entrada e juiz `tem_acao`. |
| 4 | 30 | Contas e setores, sobre a T2, incluindo cobertura, quadro e Desfazer. |
| 5 | 32 | Gestão de campo, Soltar, destinos, gavetas e retirada dos caminhos órfãos. |
| 6 | 30 | Histórico, provas integradas das duas ordens de bloqueio e regressões de interface. |

Excesso estimado de **152 linhas de produto e 18 de teste**. Só a adaptação da Gestão de campo representa aproximadamente 290 linhas brutas, principalmente retiradas. `app/templates/core/partials/_supervisores_script.html:161-484`, `app/core/views_supervisao_campo.py:69-249`.

Podem ir para a lista acabamentos visuais do quadro antigo e melhorias de apresentação da trilha, desde que a origem do ato continue identificável. O corte deixa os demais achados que não bloqueiam o pouso para a lista da obra, conforme x_1, TETO. [nao verificado]

A retirada dos caminhos que perdem todos os chamadores é exigida pela L-111. Mesmo postergando esses acabamentos, o orçamento completo continua acima do teto. `app/docs/LEIS.md:139`.

## 10. Os testes que caem antes [nao verificado]

**REDs de origem e do corte:**

| Caso | Prova |
|---|---|
| Origem, ordem 1 | A possui SUP04 e CAMPO01. Bloquear Campo retira ícone e página na sessão pessoal já aberta, conserva SUP04 e os postos com aviso. |
| Origem, ordem 2 | Reativar Campo sem senha, bloquear SUP04 e confirmar que Campo e postos continuam válidos. Repetir partindo das duas ativas. |
| Pessoa B | Apenas DP01, sem posto. Fora do quadro, busca e destinos. Login pessoal recusado, inclusive com permissão direta legada. |
| (1) | Uma viva de cada espécie,

[truncado em 20000 de 24187 caracteres]

## 29/12 01:10 · sessao a959a2068d43 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: encerrar | falta: frescor dos atos externos e prova para afrouxar o relógio | produto 0, teste 0 | precisa do Ronald: sim | onde: app/docs/CORTES.md:2862

## 1. Por ato

- **I:** aviso gravado, pessoa e alcance relidos no próximo pedido da tela, antes dos filtros e contadores. `app/chamados/services/resolver_lavrado.py:30-46,104-130`
- **R:** próxima reconstrução, programada a cada 10 minutos. Uma rodada demorada ou pulada pode prolongar o atraso. `app/config/crons.py:431-432`
- As referências marcadas **F3** são as linhas de destino do patch fornecido em x_6.

| Ato | Dentro da Resolver hoje | Fora hoje | O que a F3 acrescenta |
|---|---|---|---|
| Batida nova | I se decorrente de porta reconhecida | R | Aviso pelo julgamento da célula, inclusive quando falta célula. F3 `app/ponto/signals.py:113-120` |
| Batida anulada ou ordem trocada | I | R | Aviso na alteração e exclusão. F3 `app/ponto/registro_batida.py:386-395,450-468` |
| Justificativa ou foto | I nos efeitos gravados pelas portas reconhecidas | R | Avisos indiretos de célula, vínculo e chamado. F3 `app/chamados/services/vinculos.py:88-105` |
| Resposta da pessoa | Sem porta direta identificada | R | Aviso pela escrita da resposta. F3 `app/chamados/models.py:5357-5370` |
| Chamado aberto, fechado ou reaberto | I | R | Aviso no nascimento e transição. F3 `app/chamados/signals.py:216-221`, `app/chamados/models.py:338-342` |
| Disputa | I | R | Aviso nas alterações e nas perguntas. F3 `app/chamados/signals.py:134-143,293-310` |
| Ausência decidida | I | R | Avisos pelos efeitos em células e chamados. F3 `app/ponto/portas/celula.py:1803-1808` |
| Célula editada | I | R | Aviso direto de edição e regeneração. F3 `app/ponto/portas/celula.py:403-406,805-808` |
| Folga | I | R | Avisos na permuta, desfazimento e regeneração. F3 `app/ponto/portas/celula.py:1396-1401,1476-1480` |
| Vínculo e escala | I nas portas reconhecidas | R | Aviso pelos efeitos da regeneração. F3 `app/ponto/portas/celula.py:403-406` |
| Feriado | I para feriado que vira trabalho | R | Efeitos indiretos nas células e chamados. F3 `app/ponto/portas/celula.py:805-808` |
| Hora extra decidida | Ao vivo no próximo pedido | Ao vivo no próximo pedido | Nenhuma emissão específica adicional demonstrada. `app/chamados/services/resolver_lavrado.py:48-56`; x_7_f3_arquivos.txt:1-62 |
| Desligamento | Porta direta não identificada | R | Efeitos indiretos nos chamados e perguntas. F3 `app/chamados/models.py:338-342,5357-5370` |
| Cron que muda caso | Não se aplica | R | Avisos nas portas comuns e lavras em lote. F3 `app/chamados/veredito_lavrado.py:245-262` |

A cobertura atual da tabela acima vem do reconhecimento da origem e dos sinais em `app/chamados/services/lista_resolver_lavrada.py:301-323`, `app/chamados/signals.py:408-489`, `app/chamados/services/limbo_folgas.py:97,130` e `app/chamados/services/resolver_he.py:133-134,167-168`.

A tela lê a lista pronta quando válida, relê as pessoas avisadas e monta a HE na hora. A gaveta é sempre viva. Com tabela inválida, aviso falho ou geração superior a 25 minutos, volta à leitura viva. `app/chamados/services/resolver_lavrado.py:20-56,104-130`; `app/chamados/views_resolver.py:327-370`.

## 2. O que ainda falta de verdade

- **Frescor externo:** os atos feitos fora da Resolver podem aguardar o relógio. Esse atraso foi expressamente aceito para a F4. `app/docs/CORTES.md:2863-2864`
- **Afrouxar o relógio:** ainda depende da cobertura dos atos externos e das 24 comparações previstas. `app/docs/CORTES.md:2518,2862`
- **Casos decididos:** uma decisão avisada pela Resolver fica protegida contra o retorno pela fotografia antiga. Uma decisão externa pode continuar aparecendo até a reconstrução, ou reaparecer transitoriamente por fotografia concorrente. `app/chamados/services/resolver_lavrado.py:30-46`; `app/chamados/services/lista_resolver_lavrada.py:445-479`
- **Cobrança:** a cobrança em massa revalida casos vivos sob trava; a lista atrasada pode omitir casos cobravelmente novos. A cobrança individual nasce da gaveta viva, mas sua porta tem uma proteção menor contra alterações concorrentes. Esse risco independe da F3. `app/chamados/views_cobrar.py:66-107,135-177`; `app/chamados/services/resolver_caso.py:362-366`

Cobrança efetivamente errada por atraso da tabela em produção: [não verificado].

## 3. Um escritor só

**Fica o emissor da F4.** Ele preserva a ocorrência, trata falha e invalida o controle quando necessário. Sai o emissor homônimo da F3, que tem outro contrato de retorno e outro tratamento de falha. `app/chamados/services/lista_resolver_lavrada.py:326-403`; F3 `app/chamados/services/lista_resolver_lavrada.py:365-405`; `CLAUDE.md:11-16,23-25`

| Parte da F3 | Aproveitamento |
|---|---|
| `avisos_resolver.py` | Interface de sinal reaproveitável futuramente, ligada ao emissor vigente. F3 `app/chamados/services/avisos_resolver.py:1-27` |
| `consumir_avisos_resolver` | Dispensável com a cadência atual. O relógio já publica e confirma. `app/chamados/services/lista_resolver_lavrada.py:445-479` |
| Campos novos do aviso | Reservados aos alcances gerais e comparações futuras. F3 `app/chamados/models.py:5769-5837` |
| Emissão nas portas de `ponto/` | Aproveitável quando houver novo pedido de frescor externo, preservando a transação e o custo da batida. `app/docs/CORTES.md:2520` |
| Migration 0064 | **Colide.** A `0064_origem_mensagem_dp.py` também sucede a 0063. Se necessária futuramente, a migration da F3 precisa suceder a já existente. `app/chamados/migrations/0064_origem_mensagem_dp.py:5`; F3 `app/chamados/migrations/0064_avisos_resolver.py:5` |

## 4. Junção mínima

Para manter a entrega aceita da F4, a junção mínima é **zero linhas**. `app/docs/CORTES.md:2863-2866`

| Arquivos | Produto | Teste | [nao verificado]
|---|---:|---:|
| Emissor, sinais e serviços de chamados | 0 | 0 |
| Portas de ponto | 0 | 0 |
| Comando, migration e cron | 0 | 0 |
| Testes correspondentes | 0 | 0 | [nao verificado]
| **F3 inteira** | **787** | **1.491** |

A F3 inteira representa 62 arquivos, 2.278 adições e 226 exclusões. A divisão acima é a contagem do patch fornecido, incluindo documentação e scripts em produto. `x_6_f3_produto.patch`; `x_7_f3_arquivos.txt:63`

Já existem testes de emissão dentro da Resolver, batida externa sem SQL adicional e decisões que permanecem fora da lista. `app/chamados/tests/test_avisos_resolver.py:212-285`; `app/chamados/tests/test_resolver_lavrado.py:826-858`

## 5. Decisão pela lei viva

**(c) Encerrar a F3, mantendo o relógio de 10 minutos e colocando o frescor externo na lista.** A ENTRADA-DE-OBRA permite encerrar pelo caminho existente quando se esgota o teto, e o MENOS-E-MAIS favorece a solução já disponível. `CLAUDE.md:179-183,255-281`

A saída custa zero linhas e nenhuma volta adicional. O x_2 autorizou 100 linhas de produto e 220 de teste exclusivamente para o bloco 2. O x_3 autorizou 15 e 40 exclusivamente para dois pontos determinados. Nenhum deles autoriza uma reconstrução geral da F3. `app/docs/CORTES.md:2846-2849`; `x_3_ultima_volta.txt:1`

**Precisa de palavra nova para encerrar definitivamente**, porque o corte da F4 manteve expressamente a entrega posterior da F3 e as comparações para afrouxar o relógio. `app/docs/CORTES.md:2862,2872`; `CLAUDE.md:27-28`

## 6. O que se perde

- **Juntar:** perde a economia de uma solução já implantada e reabre o custo de integrar dois emissores. `x_6_f3_produto.patch`; `CLAUDE.md:23-25`
- **Reduzir:** preserva parte do frescor externo, mas exige novo teto e delimitação das portas e provas restantes. `app/docs/CORTES.md:2518,2846`
- **Encerrar:** perde a atualização imediata por atos externos e a possibilidade prevista de afrouxar o relógio. `app/docs/CORTES.md:2862-2864`

### Não conferido

- Frequência e duração reais do atraso externo em produção. [não verificado]
- Entrega da competência 12/2026 nas três empresas. [não verificado]
- Resultado efetivo das 24 comparações e dos testes. [não verificado] [nao verificado]
- Custo da emissão da F3 na batida real após a junção. [não verificado]

## 29/12 01:09 · sessao deee1df14f93 · - · - · origem=Ronald (tmux)

- A LEI-AKITA exige origem, testemunha e escritor único (`CLAUDE.md:11-16,23-25`). F4 deve manter o gravador existente.
- A ENTRADA-DE-OBRA permite encerrar quando a solução existente atende, registrando o restante na lista (`CLAUDE.md:255-283`). MENOS-E-MAIS evita criar mecanismo desnecessário (`CLAUDE.md:179-183`).
- O atraso externo de uma volta foi aceito expressamente (`app/docs/CORTES.md:2863-2866`). As 24 comparações para afrouxar o relógio permanecem pendentes (`app/docs/CORTES.md:2862`).
- O teto x₂ autoriza apenas uma volta do bloco 2, 100 linhas de produto e 220 de teste (`app/docs/CORTES.md:2846-2849`). X₃ autoriza exclusivamente dois pontos, 15/40, conforme anexo fornecido. A junção ampla exige novo aval.
- A migração F3 0064 depende da 0063, assim como a 0064 existente (`app/chamados/migrations/0064_origem_mensagem_dp.py:5`). Há duas folhas concorrentes.
- F3 inteira, pelos anexos x₆/x₇, soma 787 adições de produto e 1.491 de teste, respectivamente 151 e 75 exclusões. [nao verificado]
- O atraso da lista sozinho não provoca cobrança errada, pois a gaveta consulta a pessoa novamente (`app/chamados/views_resolver.py:328-360`). Existe corrida independente entre abrir a gaveta e cobrar; a cobrança individual não reconfere o verbo vivo (`app/chamados/views_cobrar.py:66-108,135-140`). A F3 fornecida não altera essa porta.

## 29/12 01:09 · sessao b2a67cad9a9b · - · - · origem=Ronald (tmux)

F4 usa a lista pronta nas consultas da página e relê imediatamente as pessoas avisadas (app/chamados/views_resolver.py:263-268; app/chamados/services/resolver_lavrado.py:30-45). Atos externos aguardam a próxima fotografia, normalmente a cada 10 minutos (app/config/crons.py:431). A gaveta é viva e HE consulta decisões vigentes a cada leitura (app/chamados/views_resolver.py:340; app/ponto/services/gestao_he.py:489-502).

- Batidas novas materializadas pela decisão, flip e retratação: sinais F4 dentro da Resolver (app/chamados/signals.py:413,459-462). F3 estende aos atos externos, inclusive exclusões (x_6, alterações de ponto/signals.py e registro_batida.py).
- Justificativa, resposta, abertura, fechamento, reabertura e disputa: sinais F4 condicionados à origem (app/chamados/signals.py:424-474). F3 amplia a emissão nas portas e nas alterações externas (x_6, models.py, signals.py e serviços de chamados).
- Ausência, célula, folga, escala e feriado convertido em trabalho: cobertura F4 nas portas autorizadas (app/chamados/services/lista_resolver_lavrada.py:301-323; app/chamados/signals.py:451-489; app/chamados/services/limbo_folgas.py:130). F3 amplia células e seus eventos, inclusive os efeitos indiretos dos demais atos (x_6, ponto/portas/celula.py).
- HE decidida por qualquer tela já é lida vigente (app/ponto/services/gestao_he.py:489-502). Desligamento e cron externo não estão nas portas F4 (app/chamados/services/lista_resolver_lavrada.py:301-323). Não há emissão direta deles no patch fornecido da F3.
- F3 não traz emissão explícita completa para os 41 atos nem agendamento do consumidor (x_6, config/crons.py:846; app/chamados/models.py:5707-5748).
- A lista atrasada não determina a cobrança em massa: há confirmação viva sob trava (app/chamados/views_cobrar.py:66-90,169-177). Cobrança individual origina-se na gaveta viva (app/chamados/services/resolver_caso.py:362-366), porém sua POST não reverifica o verbo/status (app/chamados/views_cobrar.py:77-79,135-140). Uma gaveta já aberta pode cobrar um caso alterado, risco anterior e independente da tabela.
- F4 tem teste de decisões que não reaparecem e teste de batida externa sem aviso nem SQL adicional (app/chamados/tests/test_resolver_lavrado.py:826-858; app/chamados/tests/test_avisos_resolver.py:245-285). A abrangência da F3 implica refazer este último contrato de custo.

## 29/12 01:08 · sessao f24d0da13b1d · - · - · origem=Ronald (tmux)

**Modelo.** `LigacaoConta` ganha `especie`, com valores interna/campo, restrição de titular colaborador para Campo e unicidade parcial por `(colaborador, especie)`, conservando a unicidade por usuário (`app/colaboradores/models.py:670-700`). O escritor `estrutura.ligar_conta` deriva a espécie do setor sob trava do usuário (`app/colaboradores/services/estrutura.py:434-455`). Conta não classificada permanece interna. Triggers nos dois lados conferem a correspondência sob a mesma trava, aproveitando a imutabilidade de `ContaEquipe` (`app/colaboradores/migrations/0060_contas_e_setores.py:101-119`). A migration atômica 0063 reclassifica a linha existente como interna e troca a restrição; a volta imediata cabe com x7. Depois de duas ligações vivas coexistirem, voltar à restrição antiga sem perder períodos é impossível: a reversão deve recusar essa situação. Tempo real de trava [não verificado].

**Portas.**

- Site e aplicativo, ambos os kernels: `autenticar_colaborador` recusa explicitamente Campo. `is_admin_user` exclui Campo em ambas as formas, objeto e filtro (`app/api/login_helpers.py:88-100,132-173`; `app/core/views.py:47-80`; `app/api/views.py:219-238`; `app/api/views_core.py:199-218`).
- JWT access e refresh: guarda no início de `confere`, já compartilhado (`app/api/credencial.py:105,185-199`; `app/api/views.py:79-145`; `app/api/views_core.py:129-195`).
- Bridge: autenticação JWT na emissão e recusa explícita antes do login direto no consumo (`app/api/views.py:3021-3056`; `app/core/views.py:1253-1275`).
- `/admin/`: sem staff e sem senha utilizável, recusa antes do login. Proteger alteração de senha, privilégios, edição e exclusão de CAMPO na classe existente, e autenticação administrativa explicitamente se houver senha artificial (`app/core/admin.py:139-227`; `app/config/urls.py:25-26`).
- Troca de senha do dono e redefinição: guarda no escritor, inclusive caminhos administrativos (`app/core/credenciais.py:329-395,500-528`; `app/core/views.py:291-335`; `app/api/views.py:2888-2952`; `app/api/views_core.py:1194-1258`). Recuperação autônoma de senha [não verificado].

**Atos.** `_setor` recebe parâmetro permissivo apenas de `criar_conta`; criação Campo usa gerador existente, ativa, sem staff, sem senha, sem gerar marca de troca (`app/colaboradores/services/contas_setores.py:69-115,265-301`). `atos_da_conta` admite apenas os atos do corte e recusa pessoa de fora. `definir_pessoa` e `definir_pracas` continuam escritores. Reativação exclui Campo de `_em_preparacao` e passa sem redefinição. Cobertura recusa origem e destino Campo, inclusive os formulários novos da T2. Liberação e troca consultam postos exclusivamente para Campo (`app/colaboradores/services/contas_setores.py:180-242,303-399,482-510`; `app/core/credenciais.py:313-324,445-486`; `app/colaboradores/services/estrutura.py:492-518`). Desligamento substitui `.first()` pela lista relida das duas contas e chama `bloquear_conta_de_desligado` para ambas, juntando os avisos na mesma transação (`app/colaboradores/services/desligamento.py:187-200,241-246,270-272`; `app/core/credenciais.py:412-426`).

Estimativa incremental de produto, excluídos quadro e migration do padrão de fábrica [não verificado].

| Arquivo | Entra | Sai |
|---|---:|---:|
| `models.py` | 5 | 2 |
| Migration da espécie | 65 | 0 |
| `estrutura.py` | 25 | 12 |
| `contas_setores.py` | 25 | 12 |
| `credenciais.py` | 12 | 3 |
| `desligamento.py` | 5 | 5 |
| `api/login_helpers.py` | 5 | 2 |
| `api/credencial.py` | 3 | 0 |
| `api/views.py` | 2 | 0 |
| `core/views.py` | 3 | 0 |
| `core/admin.py` | 15 | 1 |
| `views_contas_setores.py` | 8 | 5 |
| `_contas_setores_conta.html` | 4 | 3 |

Mutantes adicionais: unicidade antiga `['colaborador']`; remoção da unicidade composta para corrida ORM em transações independentes; incompatibilidade da espécie `NEW.especie <> especie_conta` → `FALSE`; guarda de login Campo retorna `user,None,None` em vez da recusa, com senha forjada na fixture; remoção da guarda de JWT e do bridge; criação `password=None` → senha fixa; desligamento `list(...)` → `[:1]`; retirada da restrição de edição de Campo no admin. [não verificado]

## 29/12 01:08 · sessao d1d7390e963e · - · - · origem=Ronald (tmux)

Itens 6 e 7 enviados ao agente principal, com censo, alterações sobre T2, reversão da migration, mutantes e estimativas brutas.

A gestão de campo exige aproximadamente 290 linhas de alteração, incluindo remoção dos leitores e atos que ficam órfãos. `app/docs/LEIS.md:139`, `app/core/views_supervisao_campo.py:69-249`, `app/templates/core/partials/_supervisores_script.html:161-484`. Estimativa [não verificado].

A mudança do quadro exige invalidar o Desfazer anterior pela revisão e conservar os empréstimos dos setores internos. `app/colaboradores/services/contas_setores.py:461-481`, `app/colaboradores/migrations/0060_contas_e_setores.py:61-87`.

Nenhuma alteração ou teste executado. [nao verificado]

## 29/12 01:08 · sessao 5b9743f6836e · - · - · origem=Ronald (tmux)

Censo concluído, enviado ao agente principal com referências, escolha do juiz, pontos de adaptação da T2 e testes afetados. [nao verificado]

A recomendação é julgar `gestao_campo` diretamente pela ligação de campo viva e ativa em `app/colaboradores/mixins.py:334-348`, preservando o superusuário e ignorando concessões avulsas desse direito. A ligação permanece sob o escritor registrado em `app/core/portas.py:471`, conforme `CLAUDE.md:11-15,23-25`.

A latência real da migration em produção permanece [não verificado].

## 29/12 01:05 · sessao ca763a006184 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: escrever o contrato em leitura | onde: app/docs/JUIZES.md:56

**DIVERGENCIA:** nenhuma confirmada contra as regras vivas consultadas (CLAUDE.md:26 e :163; x_1_aval.txt:12).

**OBSERVACOES**

1. Registrar a ENTRADA-DE-OBRA no RELATO e manter o teto aprovado (x_1_aval.txt:3 e :14).
2. Explicitar no contrato as proibições de converter espécies, atribuir Campo a pessoa de fora, redefinir, exigir, promover, cobrir ou emprestar (x_1_aval.txt:5-6).
3. Preservar a recusa de liberar ou trocar conta de campo com postos, o Desfazer condicionado à conta ativa e o histórico por pessoa, identificando a conta de cada ato (x_1_aval.txt:8).
4. Incluir o destino do + Supervisor, a retirada da busca geral de colaboradores, a nota Só no celular, a exclusão de Campo da tabela da virada e o registro do futuro login CAMPO no BACKLOG (x_1_aval.txt:7-9).
5. Manter o censo dos escritores, a trilha e os selos contra escrita paralela. O escritor registrado de LigacaoConta é estrutura.py (app/core/portas.py:467; CLAUDE.md:26).
6. Nas três telas, preservar os pousos separados, o recorte por posto, a leitura exclusiva e os limites de tempo do aval anterior (app/docs/CORTES.md:3517-3526).
7. Se o login pessoal passar por ser superusuário, o AVISO deve dizer que esse teste não prova a conta de campo (x_1_aval.txt:7). [nao verificado]

**NAO VERIFICADO:** o hash da T1, a migration 0060, o cabimento efetivo nos tetos e o número atual de logins com gestao_campo. O dado fornecido não contém essa contagem.

**3. Alcance das emendas:** os oito avais são alcançados nos pontos alterados. Nenhum trecho remanescente contrário foi identificado (x_1_aval.txt:12). A regra anterior de ligação neutra permanece aplicável às contas internas (app/docs/CORTES.md:1847).

**4. Juiz:** cabe no existente. A autoridade registrada para permissão de tela é `tem_acao` (app/docs/JUIZES.md:56; app/colaboradores/mixins.py:322). O ícone e a página já consultam essa função (app/api/painel_do_app.py:58; app/core/views_gestao_campo.py:10). A escolha da fonte da resposta é técnica, sujeita ao escritor único (CLAUDE.md:26).

## 29/12 01:01 · sessao 98c1622e5d29 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

RESUMO: verde | produto 1 de 8, teste 7 de 12 | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/services/veredito_celula.py:569

- D-1: teto 55 → 56, justificado ao lado do número. A leitura existente usa cache de 60 segundos, e a leitura fresca da grade é condicional e descarta a marca do botão. A consulta adicional é fixa. Medida fornecida: 56 consultas, 254 ms. `app/core/tests/test_selo_performance.py:260`, `app/ponto/catalogo/ausencias.py:249,261,308`, `app/escala/utils.py:1310`, `app/colaboradores/services/calendario.py:1045`.
- D-2: união de conjuntos com `|= set(...)`, preservando a leitura. `app/ponto/services/veredito_celula.py:569`.
- D-3: função registrada na classificação existente. `app/core/tests/test_medida_turno_do_par.py:362`.
- D-4: confirmado por contagem estática que o único campo adicional é `TipoAusencia.botao_no_resolver_dia`. CONSUMIDO passa a 46 e DECLARACAO a 73. `app/core/configuracao_efeito.py:132`, `app/core/tests/test_contract_configuracao_nao_mente.py:253`.

**Mutantes para reproduzir os quatro RED de x_9**

- `test_calendario`: restaurar `'colaboradores/N/calendario': 55,` — `app/core/tests/test_selo_performance.py:262`.
- `test_nenhum_escritor_fora_do_censo`: restaurar `abertas_antes.update(chamados_models.PerguntaDisputa.objects.filter(` — `app/ponto/services/veredito_celula.py:569`.
- `test_a_classificar_publicado_sem_entrar_como_criterio_amplo`: excluir `'colaboradores/services/calendario.py::abono_oferecido_no_dia',` — `app/core/tests/test_medida_turno_do_par.py:362`.
- `test_o_numero_do_E0_esta_de_pe`: restaurar `self.assertEqual(len(consumido), 45, 'o CONSUMIDO mudou de tamanho: %s' % sorted(consumido))` — `app/core/tests/test_contract_configuracao_nao_mente.py:254`.

Diff conferido, sintaxe válida nos quatro arquivos. Sem commit. [nao verificado]
Suite, execução dos mutantes e nova medição de consultas após a cura: [nao verificado]. [nao verificado]

## 29/12 00:59 · sessao 761f2ef797cc · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 2 de 2 | proximo: medida na sombra | onde: app/ponto/motor_calculo_v2.py:3244

### B2 — Ensaio da pausa

- **12x36:** `desconta_pausa = pre_assinalada or bool(intervalos) or _liq > 360`. (`app/ponto/motor_calculo_v2.py:3244`)
- **Comercial:** mesma mudança, mantendo o limite de 240. (`app/ponto/motor_calculo_v2.py:3712`)
- Ambas usam o recorte `intervalos` já calculado nas linhas 3238 e 3708.
- Diff conferido. Exatamente duas linhas substituídas, inclusive com os comentários preservados.

### Caso de origem — 19/12/2026

- Presença informada: 582,03 min.
- Antes, com a guarda falsa: 582,03 − 0 = **582,03 min**. (`app/ponto/motor_calculo_v2.py:2098`)
- Depois, com intervalo reconhecido no recorte: 582,03 − 58,40 = **523,63 min**. (`app/ponto/motor_calculo_v2.py:2096-2098`)
- Gabarito fornecido: 523,64 min. A diferença de 0,01 min e a janela efetivamente usada no caso estão [nao verificado].

### Leitores e guardas

- `desconta_pausa`: guardas nas linhas 3245 e 3713 e `_recuperar_entrada`, na linha 2095.
- `intra_descontada`: recuperação da entrada e teto de pontualidade (`app/ponto/motor_calculo_v2.py:1175-1185,2094-2098`), segmentação e releitura (`app/ponto/calculador/alimentacao.py:37,156`, `app/ponto/calculador/periodo.py:764`).
- `calcular_mes`: recebe o período na linha 2914. Leitores do resultado incluem fechamento, DiaPago, espelho e esmeril (`app/ponto/services/fechamento.py:419,1265,1472`, `app/ponto/services/espelho.py:1311`, `app/ponto/services/esmeril_espelho.py:208`).
- Dia curto sem pausa cadastrada ganha indenização por esta mudança? **Não.** As guardas internas permanecem nas linhas 3252 e 3721.

Quatro invariantes preservadas no diff. A medida por competência permanece [nao verificado]. (`app/docs/CORTES.md:1011`)

LEI-AKITA: origem=motor_calculo_v2.py:3244,3712 | testemunha=intervalos do juiz | RED=medida na sombra | juízes novos=0 | padrão=Single Source of Truth.

Ensaio entregue na cópia, sem commit e sem execução de testes. [nao verificado]

_8192 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
