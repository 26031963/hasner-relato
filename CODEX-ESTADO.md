# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 14:26** · publicado em **18/12/2026 14:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 14:26 · sessao 683f6e435b7e · - · - · origem=Ronald (tmux)

Sonda completa enviada ao agente principal, com leitura do retrato gravado e derivação atual em memória, comparação diária de dono e ação, censo por competência e mês civil, consulta à lista Cadastro × Realidade e identificação por matrícula. A proteção da transação PostgreSQL é somente leitura. `app/folha/retrato_folha.py:1027`, `app/folha/retrato_folha.py:1079`, `app/folha/retrato_folha.py:1224`, `app/escala/services/cadastro_realidade.py:1278`, `app/colaboradores/models.py:301`.

A execução contra dados de produção permanece [nao verificado].

## 18/12 14:25 · sessao 119928a84773 · UI-SETAS-CLASSE · leitura · origem=Code

RESUMO: achado | proximo: RED da preservacao de empresa e competencia na ida e na volta | onde: app/folha/views.py:87-100

**O defeito principal está comprovado no código de chegada.** O atalho do Fechamento envia empresa e competência corretamente. A tela de Exportar descarta os parâmetros e inicializa os seletores pelo mês civil atual. Existe inclusive um teste que exige esse descarte. (`app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87-100`, `app/folha/tests/test_volta_do_fechamento.py:125-146`)

## 1. Censo das saídas

Considerando empresa `E` e competência 11/2026, foram identificadas quatro saídas explícitas para o namespace Folha, além da seta de retorno contextual. (`app/templates/ponto/fechamento.html:6-11,86-87`, `app/templates/base.html:153,259`)

| Local | URL gerada | Resultado |
|---|---|---|
| Fechamento, **Folha / Exportar** | `/folha/exportar/?empresa=E&mes=11&ano=2026` | **Perde ambos na chegada.** `app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87-100` |
| Fechamento, **Raio-X da competência** | `/folha/exportar/raiox/?empresa=E&mes=11&ano=2026` | Preserva ambos quando válidos. `app/templates/ponto/fechamento.html:87`, `app/folha/views.py:594-610` |
| Navbar, **Fechamento** | `/folha/exportar/retrato/` | Perde o contexto explícito. Recupera empresa pela preferência e calcula competência corrente. `app/templates/base.html:153`, `app/folha/views_retrato.py:149-184` |
| Menu Gestão, **Folha/Exportação** | `/folha/` | **Perde ambos.** `app/templates/base.html:259`, `app/folha/views.py:458-475` |
| **Voltar**, no Fechamento | Destino variável do `contexto_volta` ou dos parâmetros legados | Preserva a URL de origem quando devidamente informada. Folha e Exportar descartam o recorte recebido. `app/templates/ponto/fechamento.html:6-11`, `app/core/respostas.py:38-48,80-114` |

### Barra do Fechamento novo — Retrato

| Controle | Destino e parâmetros |
|---|---|
| PDF | `/folha/exportar/retrato.pdf?empresa=E&mes=11&ano=2026`, mais filtros do recorte. Preserva ambos. `app/templates/folha/_retrato_barra.html:51`, `app/folha/views_retrato.py:321,341` |
| Raio-X | `/folha/exportar/retrato-raiox/?empresa=E&mes=11&ano=2026`, mais filtros. Preserva ambos, inclusive na abertura por JS. `app/templates/folha/_retrato_barra.html:72-75`, `app/folha/views_retrato.py:349` |
| Pílulas e LEDs | Query relativa ao Retrato, com empresa, competência e filtros. `app/folha/views_retrato.py:237-239`, `app/folha/retrato_folha.py:609,886` |
| Setas de competência | Retrato com empresa e filtros, substituindo mês/ano pela competência solicitada. `app/templates/folha/_retrato_barra.html:15-19`, `app/folha/views_retrato.py:272-278` |

A barra genérica renderiza os `href` e `onclick` recebidos de seus produtores. O JS do Fechamento antigo abre o painel de Ponto, e os links dinâmicos das linhas levam à Gestão de HE. (`app/templates/core/_barra_gestao.html:67`, `app/templates/ponto/fechamento.html:361`, `app/templates/ponto/_fech_linha.html:27-29`, `app/ponto/services/fechamento_lista.py:45-48`)

Há também dois destinos associados:

- **Holerites**, no menu, abre `/holerite/` sem parâmetros. Possui contrato próprio de competência. (`app/templates/base.html:258`, `app/holerite/urls.py:7`, `app/holerite/views.py:55-75`)
- **Quadro de rubricas**, alcançável pela ação de retenção no painel individual, recebe empresa. (`app/folha/portas_retencao.py:70-71`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/templates/folha/_retrato_o_que_fazer.html:73-79`)

## 2. Como cada chegada resolve o contexto

| Tela | Empresa | Competência | Referência |
|---|---|---|---|
| Folha | Seletor vazio | Mês e ano civis atuais | `app/folha/views.py:458-475`, `app/templates/folha/index.html:83-116` |
| Exportar | Seletor vazio | Mês e ano civis atuais | `app/folha/views.py:87-100`, `app/templates/folha/exportar.html:26-46` |
| Retrato, PDF e Raio-X do Retrato | GET `empresa`, preferência persistida ou primeira empresa visível. Aceita `todas` | GET `mes`, `ano`, com default da competência corrente pelo corte da empresa | `app/folha/views_retrato.py:149-184,260,397-398,520-524` |
| Raio-X da exportação | GET `empresa` | GET `mes`, `ano`, sem default | `app/folha/views.py:594-610` |
| Prévia da exportação | GET `empresa` | GET `mes`, `ano`, sem default | `app/folha/views.py:319-338` |
| Holerites | Todas as empresas visíveis | GET `comp=AAAA-MM`, padrão última competência fechada | `app/holerite/views.py:55-75` |

### Persistência e nomes

- Folha e Exportar ignoram os parâmetros GET e não consultam sessão, cookie ou preferência para inicializar esses seletores. (`app/folha/views.py:87-100,458-475`)
- O Retrato utiliza `PreferenciaUI`, persistida em banco por usuário. O parâmetro explícito prevalece sobre a preferência. (`app/folha/views_retrato.py:153-166`, `app/colaboradores/models.py:197-216`)
- Fechamento e Folha compartilham os nomes GET `empresa`, `mes`, `ano`. `empresa_id` é usado internamente no contexto do Fechamento. (`app/ponto/views.py:1122-1133,1203-1212`, `app/folha/views.py:329-335`)
- Holerites utiliza `comp`. O envelope de retorno admite também `competencia`. (`app/holerite/views.py:64-69`, `app/core/respostas.py:33,109-111`)

## 3. Origem do defeito e sentido inverso

**Há dois pontos de perda na classe.**

1. O menu gera URLs sem o recorte. (`app/templates/base.html:153,259`)
2. As views principais de Folha descartam o recorte, inclusive quando o emissor o envia corretamente. (`app/folha/views.py:87-100,458-475`)

### Mecanismo existente

Já existe `next_para`, que recebe os parâmetros da tela de destino e monta o `contexto_volta`. `envelope_volta` empacota origem e filtros. `destino_volta` valida e resolve o retorno. (`app/core/templatetags/nav_extras.py:60-107`, `app/core/respostas.py:80-114`)

Esse mecanismo já é utilizado pelas setas de competência do Fechamento, pelo atalho do Retrato e pelos links de aprovação da Prévia e Raio-X da Folha. (`app/templates/ponto/fechamento.html:36-40`, `app/templates/folha/_retrato_barra.html:93`, `app/folha/views.py:386-391,724-728`)

O envelope não inicializa automaticamente os seletores da tela receptora. (`app/core/templatetags/nav_extras.py:91-107`, `app/folha/views.py:87-100`)

### Folha → Fechamento → Folha

| Origem | Ida ao Fechamento | Retorno |
|---|---|---|
| Folha principal | JS acrescenta empresa, mês e ano quando há empresa selecionada | Origem `/folha/` sem seleção. `app/templates/folha/index.html:17-48` |
| Prévia e Raio-X | Enviam o trio por `next_para` | Origem recuperada pelo referer, possivelmente sem os seletores atuais. `app/folha/views.py:386-391,724-728`, `app/core/respostas.py:83-90` |
| Retrato, **Tela anterior** | Envia empresa, mês e ano | Envelope contém o recorte do Retrato. `app/templates/folha/_retrato_barra.html:93`, `app/folha/views_retrato.py:343` |

Logo, também existe perda no percurso inverso completo, principalmente no retorno à Folha principal e ao Exportar. (`app/folha/tests/test_volta_do_fechamento.py:195-244`, `app/core/tests/test_setas_voltar_origem.py:207-235`)

## 4. A qual obra pertence

**UI-SETAS-CLASSE.**

A evidência histórica é particularmente direta. A decisão da obra registrada em `app/docs/RELATO.md:8953` reduziu seu escopo e retirou expressamente o preenchimento de Folha e Exportar pela URL.

| Obra | Evidência documental e arquivos |
|---|---|
| **UI-SETAS-CLASSE** | Classificação Up/Back e migração para a tag `voltar`. `app/docs/BACKLOG.md:3380` |
| **UI-SETAS-CLASSE** | Fechamento e Retrato incluídos na fatia. `app/docs/RELATO.md:8400-8411` |
| **UI-SETAS-CLASSE** | Alterações de navegação em `app/templates/ponto/fechamento.html:39-40` e teste `app/folha/tests/test_volta_do_fechamento.py:275-288`, atribuídos à obra em `app/docs/RELATO.md:9637-9640` |
| **WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA** | Alcance da fase do vínculo, data inicial e piso permitido. `app/docs/BACKLOG.md:1278`, `app/colaboradores/views_fase.py:69-115`, `app/escala/services/fase_na_tela.py:125-166`, `app/colaboradores/services/vinculo.py:64-102`, `app/templates/colaboradores/partials/_fase_12x36.html:51-52` |

O requisito atual reabre exatamente o comportamento retirado da UI-SETAS-CLASSE. (`app/docs/RELATO.md:8953`, `app/folha/tests/test_volta_do_fechamento.py:125-146`)

O diff integral dos commits de cada obra ficou [nao verificado]. [nao verificado]

## 5. Contrato de cura da classe inteira

### Sítios a mudar e consumidores

| Sítio | Cura proposta e consumidores |
|---|---|
| `app/folha/views.py:87-100,458-475` | Resolver o trio GET autorizado nas duas telas principais. |
| `app/templates/folha/index.html:76-125`, `app/templates/folha/exportar.html:26-56` | Refletir a seleção nos campos e alimentar a prévia existente. |
| `app/templates/base.html:153,259` | Transportar o recorte efetivo quando a navegação partir do Fechamento. |
| `app/templates/ponto/fechamento.html:6-11,86-87` | Aplicar o mecanismo existente de origem e retorno aos atalhos pertinentes. |
| `app/templates/folha/index.html:17-48`, `app/folha/views.py:386-391,724-728` | Preservar no envelope o recorte efetivamente escolhido. |
| `app/folha/views_retrato.py:149-184` | Validar empresa antes de selecioná-la e persistir a preferência. Afeta Retrato, PDF e Raio-X. |
| `app/api/views_mensageria.py:50-67` | Atualizar o catálogo de navegação, que atualmente declara Exportar sem parâmetros. |

O trio validado deve alimentar também a prévia, Raio-X e eventual POST explícito de geração do TXT. Esses consumidores recebem os mesmos campos. (`app/templates/folha/index.html:76-125`, `app/folha/views.py:105-133,429-452,594-610`)

### Permissão e parâmetros inválidos

`empresas_visiveis()` filtra empresas ativas e exclui cadastros de diagnóstico. `tem_acao()` verifica permissão global da ação. A visibilidade individual dos colaboradores possui regras por perfil, setor e posto. (`app/colaboradores/queries.py:78-87`, `app/colaboradores/mixins.py:238-266,322-331`)

A cura deve reutilizar essas autoridades de acesso conforme o escopo aplicável à Folha. Uma autorização única específica por empresa e ação de Folha ficou [nao verificado].

Já existem sanitizadores para inteiro, mês e ano, incluindo limites do PostgreSQL. (`app/core/sanitiza.py:11-35`)

Há pontos adicionais a cobrir porque Retrato e Raio-X consultam diretamente a empresa recebida, e o Retrato grava a preferência antes de validá-la. (`app/folha/views_retrato.py:155-166`, `app/folha/views.py:606-610`)

### Casos RED obrigatórios

| Cenário | Resultado exigido e referência |
|---|---|
| Fechamento com E, 11/2026, relógio em dezembro | Chegar em Folha/Exportar com E, 11/2026 selecionados. `app/templates/ponto/fechamento.html:86`, `app/folha/tests/test_volta_do_fechamento.py:125-146` |
| Menu e navbar partindo do Fechamento | Mesmo recorte efetivo. `app/templates/base.html:153,259` |
| Ida e volta pela Folha, Prévia e Raio-X | Restaurar origem e seleção efetiva. `app/folha/tests/test_volta_do_fechamento.py:195-244`, `app/core/tests/test_setas_voltar_origem.py:207-235` |
| Trocar filtros via HTMX e depois navegar | Transportar os valores novos. `app/folha/tests/test_volta_do_fechamento.py:164-172` |
| Acesso direto sem parâmetros, trio parcial e seleção de todas as empresas | Degradação coerente com o contrato de cada tela. `app/folha/views.py:87-100`, `app/folha/views_retrato.py:153-184` |
| Empresa inexistente, inativa, diagnóstica ou ID inválido | Recusa controlada, sem 500 ou seleção indevida. `app/core/sanitiza.py:11-35`, `app/colaboradores/queries.py:78-87` |
| Pessoa autorizada à empresa A tenta acessar B pela URL | Recusar acesso aos dados, prévia e exportação de B. `app/colaboradores/mixins.py:238-266,322-331` |
| Pessoa sem permissão de visualizar ou editar Folha | Respeitar os respectivos portões das views. `app/folha/views.py:90-91,106-107,459-460` |
| Mês 0/13, ano inválido, inteiro gigantesco e virada dezembro/janeiro | Sanitização e navegação coerentes. `app/core/sanitiza.py:11-35`, `app/ponto/views.py:1150-1153` |
| GET de navegação com trio válido | Selecionar os campos, mantendo a geração do TXT condicionada ao POST autorizado. `app/folha/views.py:105-133` |

**Atenção aos testes existentes:** as asserções que exigem ignorar o GET e voltar com os seletores civis precisam ser revistas junto com a cura. (`app/folha/tests/test_volta_do_fechamento.py:125-146,195-244`, `app/core/tests/test_setas_voltar_origem.py:149-235`)

### As duas cascas

- **saas_ui:** executar RED e smoke dos cliques reais. Contém as rotas de Ponto e Folha. (`app/config/urls.py:29,34`, `Caddyfile:8-10`)
- **saas_core:** verificar a integridade do URLConf restrito a health e API. (`app/config/urls_core.py:4-7`, `bin/prova_de_casca.py:68`)

**Veredito:** o contrato requerido pode ser atendido reutilizando `next_para`, `envelope_volta`, `destino_volta` e os sanitizadores existentes. A correção precisa alcançar emissores, receptores e os testes que hoje exigem a perda do contexto. (`app/core/templatetags/nav_extras.py:60-107`, `app/core/respostas.py:80-114`, `app/core/sanitiza.py:11-35`, `app/folha/tests/test_volta_do_fechamento.py:125-146`)

---

Auditoria somente de leitura. Execução dos RED, reprodução no ambiente de produção e confirmação independente do hash [nao verificado].

Limitação da dieta de leitura: duas janelas excederam aproximadamente 120 linhas (`app/ponto/views.py:1115-1248`, `app/folha/tests/test_volta_do_fechamento.py:120-249`).

## 18/12 14:25 · sessao 209740d74d82 · O317 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: medir impacto e fechar a fronteira entre lavra sincrona e fato novo silencioso | onde: app/docs/CORTES.md:706

# CONTRATO — O317, fatia 2/2

**MAO UNICA. REDESENHAR.** Reunir os pedidos pendentes do mensal antes de chamar seu escritor, mantendo a entrega financeira da fatia 1/2 e estendendo a composição à competência aberta e à lavra da célula. O PRONTO atualizado está no registro fornecido, posterior ao BACKLOG da cópia. `x_3_registro.txt:1`, `app/docs/BACKLOG.md:1809`, `CLAUDE.md:157-170`.

Há dois impedimentos para abrir o construtor: a medida de impacto exigida pelo corte de 17/12 e a garantia universal de lavra única diante de alterações silenciosas posteriores a uma lavra síncrona. A contagem de colaboradores efetivamente afetados e os minutos errados por competência estão [nao verificado]. `app/docs/CORTES.md:706`, `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564`.

## 1. Desenho

### 1.1. Unidade de composição

A chave é **(empresa_id, colaborador_id, mes, ano)**, relativa à competência do fato, determinada por `competencia_do_fato`. A origem deve declarar todos os dias da jornada atingidos, inclusive a competência vizinha. `app/ponto/services/fechamento.py:2175-2221`, `app/ponto/registro_batida.py:254-261`, `app/docs/LEIS.md:77,125`.

A unidade de entrega é o conjunto de pedidos pendentes dessa chave que pertence à mesma fronteira causal. O construtor deve conservar os motivos, os pedidos duráveis, os coletores de pauta e as obrigações `apos_lavra` de cada participante. `app/ponto/services/fechamento.py:863-872,2438-2507`, `app/ponto/portas/celula.py:1525-1553`.

### 1.2. Nascimento e entrega

| Momento | Contrato |
|---|---|
| Declaração | O grupo nasce na origem do despacho, em `recalcular_por_evento`, usando `EfeitoMensalDeUmDia` e a fila já utilizada por ele. As declarações de batida com vários dias precisam participar da mesma composição. `app/ponto/services/efeito_mensal.py:12-18`, `app/ponto/services/fechamento.py:2475-2517`. |
| Savepoint | Cada pedido pertence ao savepoint que o registrou. A fila transacional determina quais declarações sobreviveram. Um pedido revertido desaparece, inclusive quando o grupo nasceu antes do savepoint. O mesmo vale para uma entrega síncrona revertida. `app/ponto/services/efeito_mensal.py:43-65,105-113`. |
| Commit | Entregar os pedidos sobreviventes, agrupados, antes de qualquer consumidor que dependa do mensal. Chamar `recalcular_fechamento_mes` uma vez para cada chave efetivamente reunida. `app/ponto/services/fechamento.py:833-838`, `app/ponto/management/commands/aplicar_col900.py:199-203`. |
| Autocommit | A propriedade do grupo pertence à operação produtora explicitamente delimitada. O `on_commit` em autocommit executa imediatamente, portanto registrar outro callback para tentar formar uma cauda é insuficiente. `app/ponto/portas/celula.py:523-525`. |
| Travas | Resolver a empresa atual e a competência sob a ordem Empresa → Colaborador. Preservar os vetos e a releitura da empresa da GUARDA. `app/ponto/services/fechamento.py:1318-1350,2546-2567`. |
| Encerramento | Entregar o resultado às obrigações daquele grupo e descartá-lo. Um ato independente, outra conexão ou outra transação recebe suas próprias declarações. `app/ponto/services/efeito_mensal.py:76-81,116-153`, `app/chamados/tests/test_o317_b1_lavra_unica.py:797-806,962-969,1258-1302`. |

O aproveitamento das sentinelas existentes deve servir à propriedade e à composição dos pedidos sobreviventes. A confirmação armazenada das lavras passadas deixa de decidir se uma solicitação posterior merece cálculo. `app/ponto/services/efeito_mensal.py:55-113`, `app/docs/LEIS.md:59,65`.

### 1.3. Efeitos encadeados e ordem

A fila contém também produtores de novos fatos e consumidores do gravado. A composição precisa respeitar essa ordem.

- Os rabos conhecidos que produzem pedidos financeiros devem completar suas declarações antes da entrega do grupo, sempre que a ordem operacional permitir. Exemplos são o julgamento, a reavaliação de faltas e os rabos de troca e permuta. `app/ponto/portas/celula.py:610-626,791-812`, `app/ponto/services/cartorio.py:2429-2437`.
- Quando um callback seguinte pode observar o mensal ou executar uma alteração independente, deve existir uma fronteira de entrega antes dele. Pedidos posteriores pertencem à próxima composição. R35 exige expressamente observar **10,29 h antes** da alteração e **8 h depois**. `app/chamados/tests/test_o317_b1_lavra_unica.py:1111-1130`.
- Callbacks desconhecidos conservam suas fronteiras e sua posição na fila. A autorização para executar callbacks dentro da E4B continua sendo a lista censada da própria cerca. `app/chamados/services/foto_e4b.py:30-95`.
- Na E4B, reunir os pedidos admitidos e entregá-los dentro do atomic, sob a cerca e antes da foto. Consumir também a cauda produzida pelos efeitos admitidos. Preservar as recusas de efeito fora do colaborador, competência alvo ou condições permitidas. `app/chamados/services/foto_e4b.py:54-95`, `app/ponto/services/fechamento.py:2523-2542`.
- Em comandos com vários commits, a composição integral exige fronteira explícita na operação produtora e tratamento dos fatos já efetivados caso uma etapa posterior falhe. A segurança dessa composição permanece [nao verificado] para a correção retroativa e `aplicar_col900 --reverter`. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:212-248`, `app/ponto/management/commands/aplicar_col900.py:174-203`.

### 1.4. Entrega síncrona obrigatória

A chamada síncrona encerra e entrega o grupo de pedidos anteriores que pode legitimamente absorver. O escritor deve terminar dentro da transação exigida pelo chamador.

| Porta | Obrigação |
|---|---|
| Revogação de recusa HE | Recalcular e executar `relavrar_colaborador` antes de retornar, com propagação de falha. `app/ponto/portas/he.py:549-550`, `app/ponto/services/fechamento.py:2454-2469`. |
| Restauração de batida | Recalcular no atomic da revisão, sob Empresa → Colaborador → Batida, antes de pedir nova medição à porta do export. `app/ponto/registro_batida.py:389-405`, `app/ponto/services/fechamento.py:2569-2595`, `app/ponto/services/par_relampago_na_lista.py:434-453`. |
| E4B | Lavrar antes da foto e dentro da cerca transacional. `app/chamados/services/foto_e4b.py:71-95`. |
| Plano de Folgas | Entregar o resultado antes da comparação e publicação de pauta. Preservar o cálculo devido em memória quando guardada. `app/escala/folgas.py:833-862`. |
| REGEN | Lavrar antes do retrato, do fechamento da régua e da comparação antes/depois. `app/ponto/portas/regen_exportada.py:269-335`. |

O grupo só pode retirar da fila os pedidos efetivamente satisfeitos por essa entrega. `apos_lavra` deve executar para cada obrigação satisfeita, ainda que vários pedidos tenham participado da mesma escritura financeira. `app/ponto/services/fechamento.py:2462-2467,2496-2507`.

### 1.5. REGEN e pedido durável

O par do passivo é a fronteira natural de composição da fatia exportada, pois o plantio e a REGEN já pertencem ao mesmo atomic. `app/chamados/services/passivo_validado.py:431-447,521-552`.

A ordem contratada é:

1. Plantar pelas portas oficiais e concluir os fatos que a lavra precisa ler. `app/chamados/services/passivo_validado.py:533-541`.
2. Reunir as demandas da chave alvo, incluindo as originadas pela batida e pela célula. Preservar separadamente as competências vizinhas. `app/ponto/registro_batida.py:254-261`, `app/ponto/portas/celula.py:1402-1411`.
3. Executar a REGEN síncrona pelo escritor existente, com suas condições de autorização e pauta própria. `app/ponto/portas/regen_exportada.py:186-211,269-286`.
4. Publicar a conclusão integral da chave somente com grade completa, diária motor bem-sucedida e oráculo aplicável bem-sucedido. Hash financeiro igual continua sendo lavra. `app/ponto/services/fechamento.py:1715-1719,1761-1798`, `app/chamados/tests/test_o317_b1_lavra_unica.py:172-190`.
5. Baixar apenas os IDs de pedidos pertencentes à entrega integral daquele grupo, no atomic correspondente. A entrega da célula ao consumidor continua pendente. Pedidos anteriores independentes e pedidos vizinhos conservam sua obrigação financeira. `app/ponto/portas/celula.py:1517-1553`, `app/ponto/portas/regen_exportada.py:297-305`.
6. Preservar retrato, hash, régua, pauta, autoria, motivo e relógio da borda. `app/ponto/portas/regen_exportada.py:269-335`.

O retorno de conclusão deve distinguir lavra efetiva, entrega integral, veto e falha. O contador `processados` continua contando escrituras efetivas. Grade incompleta deixa aberta a recuperação do grupo. O consumidor durável independente conserva o contrato da main, conforme B2. `app/ponto/services/fechamento.py:867-872,1777-1807`, `app/chamados/reconciliador.py:1640-1664`.

### 1.6. Limite demonstrado do PRONTO

| Caso | Cabe no redesenho? |
|---|---|
| Dois pedidos conhecidos, ambos pendentes antes da primeira lavra | Sim, composição pela chave. `app/chamados/tests/test_o317_b1_lavra_unica.py:755-766`. |
| Ausência, feriado ou CCT alterados por callback interposto entre dois pedidos | Sim, por fronteira entre as entregas. São duas lavras necessárias. `app/chamados/tests/test_o317_b1_lavra_unica.py:786-796,1061-1130`. |
| Julgamento adiado altera a ata | Sim, o fato posterior demanda sua própria entrega. R36 espera duas lavras. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`. |
| Julgamento adiado conserva a ata | Cabe quando os pedidos ainda podem ser reunidos antes da lavra ou a porta produz evidência de que nenhum novo efeito foi declarado. R37 precisa de testemunha própria. `app/ponto/portas/celula.py:1826-1863`, `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`. |
| REGEN síncrona concluída, seguida de alteração independente sem novo pedido financeiro | A garantia universal está [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564`. |

**O último caso é a lacuna estrutural.** R10/R11 inserem uma callback de teste entre a REGEN e o despacho da batida. Ela representa uma escrita concorrente que venceu a corrida após o commit e usa produtores reais de feriado e alteração do corte. A barreira visível dessa fixture permite preservar duas lavras. `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564`, `app/colaboradores/services/estrutura.py:18-22`.

Uma escrita equivalente realizada por outra transação, sem declaração financeira observável pelo grupo, pode deixar a mesma sequência de pedidos tanto quando houve alteração quanto quando nada mudou. A origem já dispõe de portas que apenas invalidam projeções, e essa invalidação admite falha absorvida. `app/ponto/services/fechamento.py:2256-2311`.

Nesse caso, suprimir a segunda lavra arrisca perder atualização financeira. Conservá-la incondicionalmente pode descumprir a lavra única da fatia 1/2. A existência de um sinal universal que resolva essa distinção está [nao verificado].

## 2. Destino do diff x_2

### 2.1. Sai

| Mudança | Destino |
|---|---|
| **B2** | Restaurar a condição da main `lavrados or veto == 'competencia_entregue'` no consumidor durável independente. Retirar seus argumentos `ato` e `lavras_completas`. `app/chamados/reconciliador.py:1640-1664`. |
| **B3** | Retirar o import de `transaction` e o `@transaction.atomic` externo de `_aplicar`. Preservar as fronteiras anteriores da correção retroativa. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:23,165-166,212-248`. |
| Fotografia de autoridades | Retirar `_feriados_da_lavra`, `_insumos_da_lavra`, `_gravado_da_lavra`, `_insumos_da_lavra_conferem` e `_fotografar_insumos_da_lavra`. Inclui a fotografia estreita herdada da fatia 1/2. `app/ponto/services/fechamento.py:627-770`. |
| Supressão dentro do escritor | Retirar `_entregar_cobertura`, `_sob_trava_da_lavra`, ativação de contexto, conferências e recargas exclusivas da fotografia. Adquirir as travas na entrada operacional do grupo. `app/ponto/services/fechamento.py:787-832,935-941,1053-1069,1351-1354`. |
| Publicação da prova | Retirar as cópias de entrada, gravado, furos e sobras associadas à prova. Preservar as leituras financeiras efetivamente utilizadas pelo escritor. `app/ponto/services/fechamento.py:1489-1494,1785-1796`. |
| Despacho condicionado a lavra passada | Retirar o gatilho `registrar_pedido` baseado em prova anterior. O pedido passa a integrar a composição antes da entrega. `app/ponto/portas/celula.py:1529,1549-1553`. |

A retirada de B3 também elimina a inversão potencial Vínculo → Empresa/Colaborador. O Plano de Folgas adquire Empresa → Colaborador → Vínculo. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:212-248`, `app/escala/views_plano_folgas.py:115-124`.

### 2.2. Fica

| Sítio | Contrato preservado |
|---|---|
| `app/ponto/services/efeito_mensal.py:12-18` | Declaração `EfeitoMensalDeUmDia`. |
| `app/chamados/services/passivo_validado.py:521-552` | Plantio, REGEN e pauta por par. |
| `app/ponto/registro_batida.py:254-261` | Todos os dias atingidos pela batida e retirada do mapa anexado às instâncias do colaborador. |
| `app/chamados/services/validacao.py:809-827` | Evento da resposta validada, inclusive quando não cria batida, na data do fato. |
| `app/ponto/portas/celula.py:407-420,467-482,1402-1411,1517-1547` | Pedido durável, agrupamento de dias e retirada do parâmetro `lavras_regen`. |
| `app/ponto/portas/regen_exportada.py:186-211,269-335` | REGEN síncrona, chave integral no retorno, retrato, motivo, hash, pauta própria e relógio da borda. |
| `app/ponto/services/fechamento.py:1777-1798` | Critério de completude, contador efetivo e entrega da pauta. |
| `app/ponto/services/fechamento.py:2438-2595` | Portas existentes, entrega síncrona e diferida, propagação ou absorção de falha conforme o chamador. |
| `app/escala/folgas.py:833-862` | Conclusão financeira e leitura devida guardada. |
| `app/chamados/services/foto_e4b.py:30-95` | Cerca, whitelist, recusa de desconhecido, consumo de cauda e sentinela da trava. |

Conservar o encadeamento dos callbacks em `app/chamados/signals.py:158,269,319,348,379,415`, `app/ponto/signals.py:313,350`, `app/ponto/portas/celula.py:626,812` e `app/ponto/services/cartorio.py:2437`. Os wrappers ficam somente quando servirem à composição real, preservando a identidade dos callbacks e o `robust=True` existente.

### 2.3. Órfãos que saem no mesmo commit — L-111 [nao verificado]

- `_RegistroDaLavra`, `confirmadas`, `prova`, `publicar` e os componentes exclusivos do cache de lavras. Revisar `_PedidoDoAto`, `_AtoNaTransacao`, `callback_do_ato`, `contexto_da_lavra`, `em_callback_da_lavra`, `SENTINELAS_DA_LAVRA`, `weakref` e `unwrap` conforme os leitores que restarem da composição. `app/ponto/services/efeito_mensal.py:23-155`, `app/chamados/services/foto_e4b.py:51-94`.
- `_baixar_pedidos_da_lavra`, se a baixa dos IDs integrantes do grupo passar diretamente pela porta existente. `app/ponto/services/fechamento.py:773-785`, `app/ponto/portas/celula.py:1517-1522`.
- Testes exclusivos da fotografia D11 e f5. As provas financeiras de retratação, catálogo e lote por colaborador devem sobreviver pelos caminhos reais. `app/chamados/tests/test_o317_b1_lavra_unica.py:1457-1616`.
- Asserções sobre `ato.prova`, igualdade de dicionários de insumos e chamadas de conferência. Reformular os REDs para observar pedidos sobreviventes, lavras, grade, ata e rubricas. `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564,733-737,922-938,1226-1255,1433-1455`.
- A promessa de rollback integral acrescentada pelo D12, conservando a prova de contagem e a segurança das fronteiras anteriores. `app/chamados/tests/test_o317_b1_lavra_unica.py:1617-1654`.
- A entrada `_insumos_da_lavra` em `CLASSIFICAR`, preservando o selo de igualdade do censo. `app/core/tests/test_medida_turno_do_par.py:440,637`.
- Os dublês e argumentos exclusivos do contexto antigo. `app/chamados/tests/test_e4b_c4v7_memoria.py:207-251`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:35,62`, `app/chamados/tests/test_dia_batida_c1.py:146`, `app/ponto/tests/test_juiz_unico_eventos.py:653`.

A condição de saída é zero chamador ou leitor órfão, com lápide e remoção dos testes que certificavam exclusivamente o sítio retirado, conforme `app/docs/LEIS.md:139`.

## 3. Censo fechado da cópia

Censo estático por nomes, aliases e encaminhamentos do mensal, incluindo comandos e scripts fora de `app`. A cobertura de invocações externas à cópia está [nao verificado].

### 3.1. Agendadores imediatos

| Origem | Sítio |
|---|---|
| Validação e aceite de folga | `app/chamados/services/validacao.py:636,817` |
| Decisão de HE e revogação síncrona | `app/ponto/portas/he.py:250,549-550` |
| Registro e anotação de batida | `app/ponto/registro_batida.py:228,254-261,372` |
| Retratação, restauração e exclusão | `app/ponto/registro_batida.py:377-405,431` |
| Células agrupadas por competência | `app/ponto/portas/celula.py:570,1402-1411,1493` |
| Pedido tardio da candidata | `app/ponto/portas/celula.py:1553` |
| Lavra de veredito ou ata | `app/ponto/portas/celula.py:1566-1586` |
| Restauração de vínculo e referências | `app/colaboradores/services/vinculo.py:1073,1176` |
| Pedido durável de regeneração | `app/ponto/portas/celula.py:407-422,1525-1553` |

A composição antecipada já existente entre batida e célula está em `app/ponto/registro_batida.py:30-51` e `app/ponto/portas/celula.py:1585`. Ela recolhe os dias que precisarão integrar o pedido da batida.

### 3.2. Produtores que chegam aos agendadores

| Família | Sítios |
|---|---|
| Passivo validado | `app/chamados/services/passivo_validado.py:431-447,533-541` |
| Escrita de célula, edição e reversão | `app/ponto/portas/celula.py:379,410-422,465-470,784,1299,1395` |
| Troca e permuta | `app/ponto/portas/celula.py:808,932,1255` |
| Veredito, limpeza e carimbos | `app/ponto/portas/celula.py:1709,1726,1741,1812,1846,1861` |
| Vigência e âncora | `app/escala/signals.py:73,125` |
| Cadastro futuro | `app/ponto/services/cadastro_futuro.py:65` |
| Ajuste automático e reversão | `app/escala/services/escala_auto_executor.py:107,147` |
| Plano de Folgas e regenerações | `app/escala/folgas.py:308,408,414,841`, `app/escala/views_plano_folgas.py:175,252` |
| Vínculo, trabalho em feriado e alteração de cadastro | `app/colaboradores/services/vinculo.py:943,992,996` |
| Gerador | `app/ponto/management/commands/gerar_celulas.py:323` |
| Correção retroativa | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:233-248` |
| Col900 | `app/ponto/management/commands/aplicar_col900.py:188` |
| Cartório e vigia | `app/ponto/management/commands/processar_cartorio.py:68`, `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`, `app/ponto/services/vigia_de_hora.py:183` |

### 3.3. Callbacks que podem produzir novos pedidos

| Callback | Sítio |
|---|---|
| Retomada de regularização | `app/chamados/signals.py:146-158`, `app/chamados/services/regularizacao_ext.py:67,228` |
| Fechamento de beco | `app/chamados/signals.py:264-269`, `app/chamados/services/becos.py:80` |
| Silêncio dos isentos | `app/chamados/signals.py:314-319,343-348`, `app/chamados/services/silencio_isentos.py:52` |
| Feriado | `app/chamados/signals.py:374-379`, `app/chamados/services/feriado_reavaliar.py:66,88` |
| Filho encerrado acorda pai | `app/chamados/signals.py:409-415`, `app/chamados/reconciliador.py:1742` |
| Ausência | `app/ponto/signals.py:293-313`, `app/ponto/services/silencio_ausencia.py:123`, `app/ponto/services/ausencia.py:986` |
| Cerca do posto | `app/ponto/signals.py:338-350`, `app/ponto/services/geofence.py:417` |
| Rabos de célula | `app/ponto/portas/celula.py:610-626,805-812` |
| Julgamento adiado | `app/ponto/services/cartorio.py:2429-2437` |
| Consumo dentro da E4B | `app/chamados/services/foto_e4b.py:71-95`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:547` |

### 3.4. Entradas diretas do escritor mensal

| Natureza | Sítio |
|---|---|
| Frota | `app/ponto/services/fechamento.py:573,580` |
| Evento sínc

[truncado em 20000 de 45250 caracteres]

## 18/12 14:24 · sessao 3dc790eb048b · - · - · origem=Ronald (tmux)

**Censo consolidado**

| Origem | URL gerada para empresa E, 11/2026 | Resultado |
|---|---|---|
| Atalho Folha / Exportar, `app/templates/ponto/fechamento.html:86` | `/folha/exportar/?empresa=E&mes=11&ano=2026` | Envia o trio, porém a view ignora os parâmetros e renderiza mês civil e empresa vazia (`app/folha/views.py:87-100`, `app/templates/folha/exportar.html:26-48`). |
| Raio-X, `app/templates/ponto/fechamento.html:87` | `/folha/exportar/raiox/?empresa=E&mes=11&ano=2026` | Conserva o trio (`app/folha/views.py:594-610`). |
| Menu Fechamento, `app/templates/base.html:153` | `/folha/exportar/retrato/` | Descarta o trio na URL e resolve preferência de empresa e competência corrente (`app/folha/views_retrato.py:153-184`). |
| Gestão → Folha/Exportação, `app/templates/base.html:259` | `/folha/` | Descarta o trio, renderiza empresa vazia e mês civil (`app/folha/views.py:458-477`, `app/templates/folha/index.html:83-117`). |
| Voltar, `app/templates/ponto/fechamento.html:6-11` | Origem presente no envelope ou dashboard | Origem nua da Folha perde seleção; origem do Retrato conserva recorte (`app/templates/folha/index.html:18`, `app/folha/views_retrato.py:343`, `app/core/respostas.py:80-119`). |

Os dois menus ficam na navbar de usuário autenticado e staff (`app/templates/base.html:112,126,265-267`). As rotas são definidas em `app/config/urls.py:29,34`, `app/folha/urls.py:7,20,27,31`.

O Retrato também navega dentro da própria Folha: setas de competência, PDF, Raio-X e pílulas. Todos carregam empresa e competência pelo recorte existente (`app/templates/folha/_retrato_barra.html:15-19,51,72-75,120`, `app/folha/views_retrato.py:275-278,321-349`, `app/folha/retrato_folha.py:819-826,886`). A barra genérica apenas renderiza os destinos recebidos (`app/templates/core/_barra_gestao.html:67`).

O painel situacional oferece entrada em `/ponto/fechamento/?next=/`, sem trio (`app/colaboradores/views.py:2707-2708`). As linhas de Fechamento levam à Gestão de HE, painel de ponto e operações de fechamento (`app/templates/ponto/_fech_linha.html:27-29`, `app/ponto/services/fechamento_lista.py:45-48`, `app/templates/ponto/partials/painel_fechamento.html:16,20,86,116`, `app/templates/ponto/fechamento.html:361`). Outros destinos Folha dinâmicos [não verificado].

**Sentido inverso**

- Folha → Fechamento usa `next_para` com origem nua e JS que anexa o trio somente se houver empresa selecionada (`app/templates/folha/index.html:17-47`).
- Prévia e Raio-X enviam o trio ao Fechamento, porém usam o referer como origem da volta, que pode conter seleção anterior à escolha nos seletores (`app/folha/views.py:385-391,723-728`, `app/core/respostas.py:83-90`).
- Retrato → Tela anterior envia trio com origem completa, inclusive após troca HTMX (`app/templates/folha/_retrato_barra.html:93`, `app/folha/views_retrato.py:343,351-352`).

**Contrato existente a revisar**

Os testes atualmente exigem ignorar deliberadamente GET na Folha e Exportar (`app/folha/tests/test_volta_do_fechamento.py:125-147`), retornar à Folha sem parâmetros pelo botão Voltar e descartar seleção nos seletores (`app/core/tests/test_setas_voltar_origem.py:149-169,207-235`). O catálogo consumido pela mensageria declara Exportar com parâmetros vazios (`app/api/views_mensageria.py:62-67`).

O mecanismo comum é `next_para` e `envelope_volta` (`app/core/templatetags/nav_extras.py:60-106`). O JS compartilhado de volta captura formulários e requisições HTMX (`app/templates/core/_posicao_volta.html:57-110`).

A visibilidade de empresas exclui inativas e diagnósticas, mas recebe zero argumentos relativos ao usuário (`app/colaboradores/queries.py:78-87`). `tem_acao` autoriza por codename global (`app/colaboradores/mixins.py:322-331`). Restrição individual por empresa [não verificado].

Como limite adjacente, o menu também oferece Holerites (`app/templates/base.html:258`), `/holerite/`, com universo de empresas visíveis e parâmetro `comp=ano-mes`, padrão última competência fechada (`app/config/urls.py:33`, `app/holerite/urls.py:7`, `app/holerite/views.py:55-75`).

## 18/12 14:24 · sessao 038bffc8bb6a · - · - · origem=Ronald (tmux)

**Autoridade registrada**

- `app/docs/JUIZES.md:86-101`, `app/core/juizes.py:152-158,313` e `app/docs/CORTES.md:539` registram o C19 `tarefa_do_dia` como autoridade sobre as ações exigíveis por instância de marco, responsável e porta.
- `app/docs/LEIS.md:151` estabelece a L-129, com prioridade do colaborador que deve resposta. `app/docs/CORTES.md:567` esclarece que o responsável é o primeiro com ação alcançável na ordem colaborador, admin, ou sem porta.
- A classificação da divergência pela L-099 tem autoridade em `app/ponto/management/commands/e6_oraculo.py:53-110`, conforme `app/docs/LEIS.md:124` e `app/docs/CORTES.md:648`. Folga indefinida implica CADASTRO inclusive com batidas ímpares.

**Lista do admin**

A assinatura C11 exige cumulativamente:

1. Empresa ativa, competência atual ou anterior ainda não entregue, até ontem. `app/escala/services/cadastro_realidade.py:612-641`, `app/ponto/services/he_pendente_lavrado.py:330-346`.
2. Colaborador ativo, célula indefinida e protesto `PREVISTO_COM_DIA_INDEFINIDO`. `app/escala/services/cadastro_realidade.py:538-542`.
3. Pergunta viva e `porta_da_tarefa(...) is None`. `app/escala/services/cadastro_realidade.py:546-560`.
4. Alguma pergunta viva ancorada em chamado terminal, ou todas as vivas sem âncora e respondidas. `app/escala/services/cadastro_realidade.py:575-585`.
5. Defeito de folga no cadastro do dia. `app/escala/services/cadastro_realidade.py:585`, `app/escala/models.py:1388-1397`.

O dono vem de `InsumosDoDono.dono` e a ação apresentada é cadastrar a folga no Plano de Folgas do mês civil e posto do vínculo do dia. A existência de pai LIMBO vivo é dispensável. `app/escala/services/cadastro_realidade.py:592-607,799-804,827-841,1106-1110`.

Qualquer condição que deixe de valer retira C11. Outra assinatura pode manter o mesmo dia na lista. `app/escala/services/cadastro_realidade.py:538-585,1278-1300`. A11 também lista colaboradores cujo vínculo no fim da janela tem classe LIMBO, porém a assinatura é agregada e não identifica dias específicos. `app/ponto/services/esmeril_espelho.py:26,96-101,231-258`, `app/escala/services/cadastro_realidade.py:1141-1147,1283-1284`.

A presença dos dois dias relatados na lista em produção permanece [nao verificado].

**Ponto adicional para a cura**

`app/folha/retrato_folha.py:1189-1221` gera avisos cadastrais para dias `espelho_indefinida`, consultando o vínculo do dia, o defeito de folga e o juiz L-099. A lavra incorpora o resultado em `app/folha/retrato_folha.py:1263,1311`, e o leitor o consulta em `app/folha/retrato_folha.py:1057`. A regra da tela registrada em `app/docs/BACKLOG.md:1259` exige que o próximo responsável diário venha de `tarefa_do_dia`.

## 18/12 14:24 · sessao 9e366e61fc48 · - · - · origem=Ronald (tmux)

- **Defeito comprovado na chegada.** O atalho `Folha / Exportar` envia `/folha/exportar/?empresa=ID&mes=11&ano=2026`, mas a view ignora a querystring. As duas telas principais de Folha inicializam empresa vazia e mês/ano civis atuais. (`app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87-100,458-475`, `app/templates/folha/exportar.html:26-46`, `app/templates/folha/index.html:83-116`).
- **Teste cristaliza o comportamento.** `test_folha_e_exportar_renderizam_os_seletores_civis_independente_do_get` exige empresa vazia e dezembro de 2026 inclusive quando recebe o trio válido. O contrato desse teste precisa mudar juntamente com os consumidores. (`app/folha/tests/test_volta_do_fechamento.py:124-146`).
- **Origem histórica documentada.** UI-SETAS-CLASSE retirou o preenchimento pela URL ao reduzir o escopo na s8. O requisito atual exige reabrir esse ponto. (`app/docs/RELATO.md:8952-8954`).
- **Autorização.** `empresas_visiveis()` filtra empresas ativas e exclui diagnósticas, sem considerar o usuário. `tem_acao()` verifica permissões globais. A regra individual existente para colaboradores usa perfil, setor e posto. (`app/colaboradores/queries.py:78-88`, `app/colaboradores/mixins.py:238-266,322-331`).
- **Contexto de navegação existente.** `next_para` monta querystring e envelope de retorno. `destino_volta` valida e resolve a volta. Os parâmetros diretos são `empresa`, `mes`, `ano`, enquanto `empresa_id` aparece no contexto interno de Fechamento. (`app/core/templatetags/nav_extras.py:91-105`, `app/core/respostas.py:76-114`, `app/ponto/views.py:1122-1133,1203-1212`).
- **Duas cascas.** As telas estão no URLConf de saas_ui e no correspondente CI. saas_core registra apenas health e API própria. (`app/config/urls.py:29,34`, `app/config/urls_ci.py:10,15`, `app/config/urls_core.py:4-7`, `app/core/tests/test_rota_pede_sessao.py:50-57`).

## 18/12 14:24 · sessao 3451cf95b791 · - · - · origem=Ronald (tmux)

A navegação pertence à **UI-SETAS-CLASSE**. A fatia f2 inclui expressamente Fechamento e Retrato, com registros de correções posteriores em `fechamento.html` e `test_volta_do_fechamento.py`. (`app/docs/BACKLOG.md:3380`, `app/docs/RELATO.md:8400-8411`, `app/docs/RELATO.md:9637-9640`).

A redução de escopo da obra retirou deliberadamente o preenchimento de Folha e Exportar via URL. Os testes atuais cristalizam esse comportamento, inclusive o retorno sem seleção. (`app/docs/RELATO.md:8953`, `app/folha/tests/test_volta_do_fechamento.py:125-146`, `app/core/tests/test_setas_voltar_origem.py:207-235`).

O Wizard trata do alcance da correção de fase do vínculo, da data proposta e do piso permitido. (`app/docs/BACKLOG.md:1278`, `app/colaboradores/views_fase.py:69-115`, `app/escala/services/fase_na_tela.py:125-166`, `app/colaboradores/services/vinculo.py:64-102`, `app/templates/colaboradores/partials/_fase_12x36.html:51-52`). A lista integral dos arquivos alterados por commit permanece [nao verificado].

**Contrato RED proposto**

- Validar o trio `empresa`, `mes`, `ano` recebido por GET e refletir a seleção em ambos os templates, na prévia e no POST explícito de exportação. (`app/folha/views.py:88-102`, `app/folha/views.py:458-478`, `app/templates/folha/index.html:76-125`, `app/templates/folha/exportar.html:20-56`).
- Aproveitar `next_para`, `envelope_volta` e `destino_volta` para transportar o trio efetivamente escolhido nos dois sentidos. (`app/core/templatetags/nav_extras.py:60-108`, `app/core/respostas.py:80-115`).
- Cobrir acesso direto sem seleção, troca de empresa, troca de competência, virada de ano, todas as empresas, retorno via HTMX, empresa inexistente/inativa/diagnóstica, parâmetros malformados e acesso a outra empresa. `empresas_visiveis()` filtra visibilidade cadastral e `tem_acao()` determina a autorização global da ação. O escopo individual já possui leitores próprios. (`app/colaboradores/queries.py:78-87`, `app/colaboradores/mixins.py:239-265`, `app/colaboradores/mixins.py:322-331`).
- Atualizar os testes que exigem o descarte da seleção e conservar os testes das duas setas de competência, inclusive sem empresa. (`app/folha/tests/test_volta_do_fechamento.py:125-146`, `app/folha/tests/test_volta_do_fechamento.py:195-288`, `app/core/tests/test_setas_voltar_origem.py:149-235`).
- Exercitar a navegação na `saas_ui` e seu equivalente CI. A `saas_core` possui URLConf de API e health, cuja segregação deve ser testada. (`Caddyfile:8-10`, `app/config/urls.py:29-34`, `app/config/urls_ci.py:10-15`, `app/config/urls_core.py:4-7`, `app/core/tests/test_rota_pede_sessao.py:95-96`).

## 18/12 14:23 · sessao e65f7d2a1224 · O317 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir gravacoes sobreviventes e divergencia financeira na sombra | onde: app/docs/CORTES.md:706

## A. Histórico gravado — somente leitura

A quantidade de pessoas que receberam múltiplas lavras mensais pelo mesmo ato e tiveram resultados diferentes está **[nao verificado]**.

| Registro | Evidência disponível |
|---|---|
| `FechamentoMensal` | Uma linha por colaborador e competência, sobrescrita pelo escritor. `app/ponto/models.py:490-493`, `app/ponto/services/fechamento.py:1612-1668` |
| `DiaPago` | Substituição das linhas anteriores da mesma versão. `app/ponto/services/dia_pago.py:394-395` |
| `EventoCelula` | Evento da célula e eventual baixa financeira, inclusive por cobertura ou veto. `app/ponto/portas/celula.py:1514-1553` |
| `derivado_em` | Carimbo da última derivação, sujeito a invalidação. `app/ponto/services/fechamento.py:1656,2294-2300` |
| `LogAuditoria` | A REGEN conserva os valores anteriores e posteriores à porta. A multiplicidade de lavras internas permanece [nao verificado]. `app/ponto/portas/regen_exportada.py:313-326` |

Nenhum desses registros examinados individualmente permite reconstruir a sequência completa de lavras mensais vinculada ao mesmo ato. A existência de outra fonte histórica suficiente está [nao verificado].

O bloco mede a cobertura do gravado e o movimento comprovado pela auditoria REGEN. Universo de 10, 11 e 12/2026, unidade pessoa-competência e custo de zero passagens pelo motor. Execução [nao verificado].

```python
from collections import Counter
from django.db import connection, transaction
from ponto.models import FechamentoMensal
from core.models import LogAuditoria

MESES = (10, 11, 12)
assert not connection.in_atomic_block

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute("SET TRANSACTION READ ONLY")

    mensais = Counter()
    derivados = Counter()
    pessoas = set()

    for cid, mes, carimbo in (
        FechamentoMensal.objects
        .filter(ano=2026, mes__in=MESES)
        .order_by()
        .values_list("colaborador_id", "mes", "derivado_em")
        .iterator()
    ):
        pessoas.add(cid)
        mensais[mes] += 1
        derivados[mes] += int(carimbo is not None)

    movimentos = set()
    for cid, antes, depois in (
        LogAuditoria.objects
        .filter(acao="regen_em_exportada", modelo="FechamentoMensal")
        .order_by()
        .values_list("objeto_id", "valor_antes", "valor_depois")
        .iterator()
    ):
        a = (antes or {}).get("campos")
        d = (depois or {}).get("campos")
        if not isinstance(a, dict) or not isinstance(d, dict):
            continue
        if d.get("ano") != 2026 or d.get("mes") not in MESES:
            continue
        if any(a[k] != d[k] for k in a.keys() & d.keys()
               if k not in ("mes", "ano")):
            movimentos.add((cid, d["mes"]))

    for mes in MESES:
        print(2026, mes, "pares_gravados", mensais[mes],
              "derivados", derivados[mes],
              "pares_movimento_regen",
              sum(m == mes for _, m in movimentos))
        print(2026, mes, "lavras_repetidas_mesmo_ato",
              "[nao verificado]",
              "gravados_divergentes", "[nao verificado]")

    print("pessoas_gravadas", len(pessoas))
    print("pares_gravados", sum(mensais.values()))
    print("motor", 0)
```

## B. Impacto pela função real — sombra com rollback

A medida proposta compara três resultados financeiros.

- Primeira lavra sobrevivente da cadeia da main.
- Gravado final da main, depois de todos os callbacks e pedidos financeiros nascidos no caso.
- Gravado final da candidata O317.

Essa comparação permite medir também o efeito de conservar somente a primeira lavra. O R36/R37 demonstra uma situação em que a ata muda entre os efeitos e exige nova lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.

**Universo do ensaio**

- Caso 1 — censo dos pares admitidos pelo DRY do passivo em competência aberta, aplicados pela porta real. `app/chamados/services/passivo_validado.py:316-447`.
- Caso 2 — julgamento real de cada célula existente até o dia do ensaio, dentro das janelas oficiais do universo do escritor. `app/ponto/services/cartorio.py:2397-2460`, `app/ponto/services/fechamento.py:505,2219`.
- Caso 3 — reprodução da composição de efeitos do R36/R37 nas células existentes com `batida_sem_par` na ata. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.

Exclusões propostas: competências trancadas, empresas barradas pela GUARDA, células futuras, pedidos anteriores ao caso e processamento posterior da etapa de chamados do outbox. A incidência histórica dos casos 2 e 3 permanece [nao verificado].

**Como rodar:** o mesmo bloco na main real, seguido da candidata, sobre restaurações equivalentes da sombra. Na segunda execução, fornecer a linha JSON produzida pela primeira. A equivalência das restaurações e a disponibilidade da main estão [nao verificado].

O uso das duas árvores é necessário porque desabilitar apenas a fotografia na candidata preservaria as alterações do despacho tardio e da baixa durável. `app/ponto/portas/celula.py:1545-1553`, `app/chamados/reconciliador.py:1652-1663`.

```python
import inspect
import json
import logging
import io
import re
import time
import traceback

from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager, redirect_stdout, redirect_stderr
from datetime import datetime
from decimal import Decimal
from functools import wraps
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.db.models import Max
from django.utils import timezone
from freezegun import freeze_time

from colaboradores.models import Colaborador
from escala.models import CelulaDia, EventoCelula
from chamados.models import PerguntaDisputa
from chamados import reconciliador
from chamados.services import passivo_validado as pv
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services import fechamento as fe, cartorio as ca, dia_pago as dp
from ponto.motor_calculo_v2 import MotorBase, MotorComercial, MotorTurnoPartido
from ponto.portas.regen_exportada import valores_do_gravado
from ponto.management.commands.aplicar_09_corte_b import CAMPOS

with connection.cursor() as cur:
    cur.execute("SELECT current_database()")
    assert cur.fetchone()[0] == "sombra"
assert connection.settings_dict["HOST"] == "sombra_db"
assert not connection.in_atomic_block
assert not connection.run_on_commit

MESES = (10, 11, 12)
RUBRICAS = tuple(k for k in CAMPOS if
                 k.startswith(("horas_", "minutos_")) or
                 k == "saldo_banco_horas")
NOVA = "ato" in inspect.signature(
    fe.recalcular_fechamento_mes).parameters

BASE = json.loads(input("JSON MAIN: ")) if NOVA else None
AGORA = datetime.fromisoformat(BASE["agora"]) if BASE else timezone.now()
HOJE = timezone.localdate(AGORA)

autor = get_user_model().objects.filter(
    is_active=True, is_staff=True, is_superuser=True
).order_by("pk").first()
assert autor is not None

def foto(cid, mes, ano):
    v = valores_do_gravado(cid, mes, ano)
    if v is None:
        return None
    return [
        None if v[k] is None else str(
            Decimal(str(v[k])) *
            (1 if k.startswith("minutos_") else 60)
        )
        for k in RUBRICAS
    ]

class ErroCaso(RuntimeError):
    pass

# Commit lógico por savepoint, dentro do rollback físico. [nao verificado]
@contextmanager
def sombra(erros, cont):
    conn = connection
    root = transaction.atomic()
    Atomic = transaction.Atomic
    enter_real, exit_real = Atomic.__enter__, Atomic.__exit__

    def proibido(*args, **kwargs):
        raise ErroCaso("fronteira fisica")

    def drenar():
        fila, conn.run_on_commit = conn.run_on_commit, []
        # A fila mantém vivos os registros referenciados pela sentinela.
        while fila:
            _, cb, robust = fila.pop(0)
            cont["callbacks"] += 1
            cont[type(cb).__name__] += 1
            if cont["callbacks"] > 5000:
                raise ErroCaso("teto callbacks")
            try:
                cb()
            except Exception as exc:
                erros.append(["callback", type(cb).__name__,
                             type(exc).__name__])
                if not robust:
                    raise

    def entrar(obj):
        externa = not conn.in_atomic_block
        if not externa:
            return enter_real(obj)
        conn.in_atomic_block = True
        savepoint = obj.savepoint
        obj.savepoint = True
        try:
            return enter_real(obj)
        finally:
            obj.savepoint = savepoint

    def sair(obj, *exc):
        externa = len(conn.atomic_blocks) == 2
        resultado = exit_real(obj, *exc)
        if externa:
            if conn.needs_rollback:
                raise ErroCaso("rollback logico pendente")
            conn.in_atomic_block = False
            drenar()
        return resultado

    with root:
        root._from_testcase = True
        try:
            with ExitStack() as stack:
                stack.enter_context(patch.object(Atomic, "__enter__", entrar))
                stack.enter_context(patch.object(Atomic, "__exit__", sair))
                stack.enter_context(patch.object(
                    conn, "get_autocommit", lambda: not conn.in_atomic_block))
                for metodo in ("commit", "rollback", "set_autocommit", "close"): [nao verificado]
                    stack.enter_context(patch.object(conn, metodo, proibido))

                conn.in_atomic_block = False
                yield
                assert conn.atomic_blocks == [root]
                assert not conn.run_on_commit
        finally:
            conn.in_atomic_block = True
            transaction.set_rollback(True)

# Censo das portas.
pares = {}
exclusoes = Counter()
casos = []

with freeze_time(AGORA):
    for mes in MESES:
        for c in fe.universo_da_competencia(mes, 2026).select_related(
                "empresa").order_by("pk"):
            if fe.competencia_trancada(c.empresa_id, mes, 2026):
                exclusoes[(mes, "trancada")] += 1
                continue
            if fe.empresas_com_competencia_guardada(
                    mes, 2026, empresa_id=c.empresa_id):
                exclusoes[(mes, "guardada")] += 1
                continue

            exp = int(bool(competencia_entregue(c.empresa_id, mes, 2026)))
            pares[(c.pk, mes, 2026)] = exp
            ini, fim = janela_fechamento(mes, 2026, c.empresa)

            for pk, dia, ata in CelulaDia.objects.filter(
                    colaborador_id=c.pk, data__range=(ini, min(fim, HOJE))
            ).order_by("pk").values_list("pk", "data", "ata"):
                casos.append((2, c.pk, mes, 2026, pk, exp))
                if (ata or {}).get("batida_sem_par"):
                    casos.append((3, c.pk, mes, 2026, pk, exp))

    # O DRY tem warning de resumo normal.
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        dry = pv.reparar(
            apply=False, hoje=HOJE,
            competencias={(m, 2026) for m in MESES})

    for l in dry["competencias"]:
        chave = (l["colab_id"], l["mes"], l["ano"])
        if chave in pares and pares[chave] == 0 and not l["exportada"]:
            casos.append((1, *chave, 0, 0))

casos = sorted(set(casos))
print("universo", len(pares), "casos", len(casos))
print("exclusoes", sorted((m, t, n)
                          for (m, t), n in exclusoes.items()))
print("dry_erros", len(dry["erros"]))

ATUALIZACOES = FechamentoMensal._meta.db_table.lower()
update_real = re.compile(r'"id"\s*=\s*%s', re.I)

def executar(caso):
    tipo, cid, mes, ano, celpk, exp = caso
    alvo = (cid, mes, ano)
    erros, journal, marcas = [], [], {}
    cont = Counter()
    log_original = logging.Logger.handle
    lavrar_real = dp.lavrar
    profundidade_motor = 0

    # Toda gravação observada entra no journal.
    # ROLLBACK TO SAVEPOINT retira as gravações revertidas.
    def sqlspy(execute, sql, params, many, ctx):
        resultado = execute(sql, params, many, ctx)
        s = sql.strip()
        u = s.upper()

        if u.startswith("SAVEPOINT "):
            marcas[s.split()[-1]] = len(journal)
        elif u.startswith("ROLLBACK TO SAVEPOINT "):
            sid = s.split()[-1]
            del journal[marcas[sid]:]
        elif u.startswith("RELEASE SAVEPOINT "):
            marcas.pop(s.split()[-1], None)

        elif (u.startswith("UPDATE ") and
              ATUALIZACOES in s.lower().split(" SET ")[0] and
              '"horas_trabalhadas"' in s and '"derivado_em"' in s):
            n = ctx["cursor"].rowcount
            if n != 1 or many:
                raise ErroCaso("rowcount mensal")

            pos = u.index(" WHERE ")
            match = update_real.search(s, pos)
            if match is None:
                raise ErroCaso("identidade mensal")
            pk = params[s[:match.end()].count("%s") - 1]
            chave = FechamentoMensal.objects.filter(pk=pk).values_list(
                "colaborador_id", "mes", "ano").get()
            journal.append(("mensal", chave, foto(*chave)))
        return resultado

    def diaria(c, m, a, *args, **kwargs):
        n = lavrar_real(c, m, a, *args, **kwargs)
        if not isinstance(n, int) or n <= 0:
            raise ErroCaso("diaria sem escrita")
        journal.append(("diaria", (c.pk, m, a),
                        kwargs.get("versao", "motor"), n))
        return n

    # Motor conta custo computacional, nunca lavras.
    def observar_motor(original):
        @wraps(original)
        def rodar(*args, **kwargs):
            nonlocal profundidade_motor
            externa = profundidade_motor == 0
            profundidade_motor += 1
            try:
                if externa:
                    cont["motor_passagens"] += 1
                return original(*args, **kwargs)
            finally:
                profundidade_motor -= 1
        return rodar

    # Registra localização e nível, sem formatar mensagens do sistema.
    def log_seguro(logger, registro):
        if registro.levelno < logging.WARNING:
            return
        if (registro.name == pv.__name__ and
                str(registro.msg).startswith("O317 passivo:")):
            return
        erros.append(["log", registro.name,
                      registro.lineno, registro.levelno])

    # Saídas externas substituídas por respostas locais.
    def transporte_bloqueado(*args, **kwargs):
        erros.append(["transporte", 1])
        raise ErroCaso("transporte externo")

    resultado = None
    inicio = time.perf_counter()

    try:
        with freeze_time(AGORA), ExitStack() as stack:
            stack.enter_context(redirect_stdout(io.StringIO()))
            stack.enter_context(redirect_stderr(io.StringIO()))
            stack.enter_context(patch.object(
                logging.Logger, "handle", log_seguro))
            stack.enter_context(patch(
                "pywebpush.webpush", return_value=None))
            stack.enter_context(patch(
                "chamados.fcm_utils.push_fcm", [nao verificado]
                return_value={"ok": True, "motivo": "sombra",
                              "token_invalido": False}))
            stack.enter_context(patch(
                "socket.socket.connect", transporte_bloqueado))
            stack.enter_context(patch(
                "socket.socket.connect_ex", transporte_bloqueado))
            stack.enter_context(patch.object(dp, "lavrar", diaria))

            for cls in (MotorBase, MotorComercial, MotorTurnoPartido):
                stack.enter_context(patch.object(
                    cls, "calcular_mes", observar_motor(cls.calcular_mes)))

            with sombra(erros, cont), connection.execute_wrapper(sqlspy):
                c = Colaborador.objects.select_related("empresa").get(pk=cid)
                antes = foto(*alvo)
                ev0 = EventoCelula.objects.aggregate(pk=Max("pk"))["pk"] or 0

                if tipo == 1:
                    kw = {}
                    if "agora" in inspect.signature(pv.reparar).parameters:
                        kw["agora"] = AGORA
                    r = pv.reparar(
                        apply=True, user=autor, hoje=HOJE,
                        empresas=[c.empresa],
                        competencias={(mes, ano)},
                        colaboradores=[cid], **kw)
                    cont["plantadas"] = r["plantada"]
                    cont["recusadas"] = sum(r["recusada"].values())
                    if r["erros"]:
                        erros.append(["passivo", len(r["erros"])])

                else:
                    cel = CelulaDia.objects.get(pk=celpk)
                    if tipo == 2:
                        ca.julgar_celula(
                            c, cel.data, agora=AGORA, forcar=True)
                    else:
                        # Composição R36/R37 usando as portas reais.
                        with transaction.atomic():
                            PerguntaDisputa.trava_na_ordem(cid)
                            kw = {}
                            if NOVA:
                                from ponto.services.efeito_mensal import (
                                    contexto_da_lavra)
                                kw["ato"] = contexto_da_lavra()
                            fe.recalcular_fechamento_mes(
                                mes, ano, colaborador_ids=[cid],
                                propagar_falha=True, **kw)
                            ca.julgar_celula(
                                c, cel.data, agora=AGORA, forcar=True)
                            fe.recalcular_por_evento(
                                c, cel.data, motivo="O317 medida",
                                serializar=True)

                # Etapa financeira real dos pedidos nascidos neste ensaio.
                vistos = set()
                while True:
                    pendentes = list(EventoCelula.objects.filter(
                        pk__gt=ev0, pedido_recalculo__isnull=False,
                        recalculado_em__isnull=True
                    ).order_by("pk").values_list("pk", flat=True))
                    if not pendentes:
                        break
                    for pk in pendentes:
                        if pk in vistos or len(vistos) >= 500:
                            raise ErroCaso("pedido sem baixa")
                        vistos.add(pk)
                        reconciliador._consumir_recalculo_da_regen(pk, AGORA)

                # Escritas laterais exigem ampliação do caso.
                if any(e[1] != alvo for e in journal):
                    erros.append(["lavra_fora_do_par", 1])

                mensais = [e[2] for e in journal
                           if e[0] == "mensal" and e[1] == alvo]
                for e in journal:
                    if e[0] == "diaria":
                        cont["lavras_" + e[2]] += 1
                        cont["linhas_" + e[2]] += e[3]

                cont["mensais"] = len(mensais)
                final = foto(*alvo)

                if mensais:
                    if not cont["lavras_motor"]:
                        erros.append(["mensal_sem_motor", 1])
                    if final is None or any(v is None for v in final):
                        erros.append(["grade_ou_mensal_incompleto", 1])

                resultado = {
                    "caso": list(caso),
                    "antes": antes,
                    "primeira": mensais[0] if mensais else None,
                    "final": final,
                    "cont": dict(cont),
                }

    except Exception as exc:
        frame = traceback.extract_tb(exc.__traceback__)[-1]
        erros.append(["exception", type(exc).__name__,
                      frame

[truncado em 20000 de 26205 caracteres]

## 18/12 14:22 · sessao 519f1dd6a937 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: verde | proximo: validar em tela com Só em uso marcado | onde: app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314

### 1. Comportamento atual

A rota `tipos/` chama `lista_tipos_escala`, que executa os seguintes passos. (`app/escala/urls.py:12`)

- Carrega o catálogo completo de tipos de escala. (`app/escala/views.py:126-131`)
- Obtém os vínculos de hoje pela função `vinculos_do_dia_carregado`, que delega a decisão a `vinculo_do_dia`. (`app/escala/views.py:166-168`, `app/escala/alimentacao.py:332-370`)
- Recorta os colaboradores pelo posto do vínculo e agrupa-os por escala. (`app/escala/views.py:185-199`, `app/core/filtro.py:181-183`, `app/escala/views.py:237-243`)
- Calcula `uso` por tipo e aplica o toggle na montagem da árvore. (`app/escala/views.py:277-278`, `app/escala/views.py:246-263`)

| Estado | Resultado |
|---|---|
| Desmarcado | Catálogo completo, com tipos de uso zero exibidos com `opacity:.5`. (`app/escala/views.py:259-263`, `app/templates/escala/_tipos_resultado.html:4,30`) |
| Marcado | Somente tipos com uso no recorte, preservando raízes que tenham descendentes em uso. (`app/escala/views.py:259-263`) |

A página completa e a resposta HTMX consomem o mesmo contexto e o mesmo partial de resultados. (`app/escala/views.py:300-319,353`, `app/templates/escala/tipos_lista.html:85`)

### 2. Contrato da obra

- **BACKLOG:** “universo = vinculo HOJE pela juiza `vinculo_do_dia`” e “toggle 'so em uso'”. (`app/docs/BACKLOG.md:1916`)
- **PROMPTS:** “escala com 0 apagada, toggle 'so em uso'”. (`app/docs/PROMPTS.md:1524`)
- **CORTES:** determina o compartilhamento do componente de filtro universal. (`app/docs/CORTES.md:467`)

**O comportamento relatado é compatível com o pedido.** A interpretação de “apagada” como visualmente atenuada está materializada no template e expressamente exigida pelo teste. O contrato textual deixa implícita a extensão do catálogo quando o toggle está desmarcado. (`app/docs/PROMPTS.md:1524`, `app/templates/escala/_tipos_resultado.html:4,30`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:324-332`)

### 3. Contagens

- **Pessoas por escala:** são do posto selecionado, considerando os demais filtros, em ambos os estados do toggle. (`app/escala/views.py:197-243,275-278`)
- **Quantidade de filhos:** corresponde a todos os descendentes cadastrados daquela raiz. (`app/escala/views.py:258-261`)
- **Contador geral do filtro:** apresenta o número de pessoas do recorte sobre o total da população carregada. (`app/escala/views.py:241,308`)

A indicação ao usuário é indireta. O filtro mostra o posto selecionado, mas os contadores individuais têm apenas os textos “Pessoas nesta escala” ou “Ver pessoas nesta escala”, sem explicitar o alcance da contagem. (`app/templates/core/_filtro_campos.html:82-89`, `app/templates/escala/_tipos_resultado.html:18-22,39-43`)

### 4. Teste existente [nao verificado]

`test_so_em_uso_preserva_raiz_com_uso_proprio_ou_de_filha` fixa exatamente o cenário relatado. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314-335`)

Ele exige:

- Desmarcado — raiz e filha de outro posto aparecem atenuadas. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:324-332`)
- Marcado — desaparecem os tipos sem uso no recorte, preservando raízes com uso próprio ou de uma filha. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:324-329`)

Outro teste exige igualdade das pessoas e contagens na página completa, no fragmento HTMX e no JSON. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:159-181`)

### 5. Correção e RED

Uma exigência de ocultar tipos de outros postos mesmo com o toggle desmarcado demandaria revisão do contrato e da expectativa expressa no teste existente. (`app/docs/PROMPTS.md:1524`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:324-332`)

O resultado da execução dos testes e o comportamento efetivo em produção permanecem [nao verificado]. [nao verificado]

## 18/12 14:21 · sessao ee0ce5b30f8b · - · - · origem=Ronald (tmux)

A sonda deve simular cada commit lógico com um savepoint dentro de um `atomic` físico revertido ao final. A fila sobrevivente deve ser desanexada antes da execução e drenada integralmente, inclusive `_AtoNaTransacao` e `_RegistroDaLavra`. A primeira sentinela exige `in_atomic_block=False` e referências fortes aos registros ainda na fila. O julgamento adiado também exige essa fronteira. `app/ponto/services/efeito_mensal.py:43-65,105-153`, `app/ponto/services/cartorio.py:2424-2437`.

A contagem mensal deve observar o `UPDATE` dos campos financeiros e seu `rowcount`. A contagem diária observa o retorno positivo de `lavrar`, que efetivamente substitui as linhas. Escritas revertidas por savepoints devem sair do contador. `app/chamados/tests/test_o317_b1_lavra_unica.py:94-111`, `app/ponto/services/fechamento.py:1633-1664`, `app/ponto/services/dia_pago.py:379-396`.

Para minutos, use os campos canônicos do mensal, convertendo horas e saldo do banco por 60. Os três campos `minutos_*` já estão na unidade pedida. `app/ponto/management/commands/aplicar_09_corte_b.py:71-79`, `app/ponto/models.py:418-453`.

Desabilitar a conferência da fotografia ainda preservaria mudanças da candidata no despacho tardio e na baixa do pedido. A igualdade com a main exigiria a main real ou permaneceria [nao verificado]. `app/ponto/portas/celula.py:1545-1553`, `app/chamados/reconciliador.py:1652-1663`.

A execução, o impacto financeiro e o custo atual permanecem [nao verificado].

## 18/12 14:20 · sessao 7a5d352f0aaf · - · - · origem=Ronald (tmux)

Matriz RED e referências encaminhadas ao agente principal.

O impedimento estrutural está demonstrado em `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564,1111-1130`. R35 exige que a primeira lavra esteja disponível antes da edição da CCT, enquanto R10/R11 simulam mudança concorrente após uma REGEN síncrona. Reunir pedidos pendentes é possível, assim como estabelecer fronteiras antes de efeitos observáveis. A inexistência de fatos externos silenciosos entre essas fronteiras permanece [nao verificado].

R37 requer testemunha própria. R36 demonstra mudança da ata e duas lavras, mas a conservação dos insumos pelo julgamento adiado ainda está [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.

Os REDs propostos preservam a referência pela regra, as contagens de escrita, a baixa financeira e a separação de atos independentes. `app/docs/LEIS.md:138,159`. Sua execução está [nao verificado].

## 18/12 14:20 · sessao 25dc20242f62 · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal, incluindo entradas do escritor mensal, agendadores, callbacks encadeados, consumidores da cobertura e escritores alternativos.

Achado adicional: o callback de conclusão do Col900 depende da ordem FIFO para registrar hash e pautas após as lavras. Isso exige preservar a entrega financeira antes desse leitor. `app/ponto/management/commands/aplicar_col900.py:94-115,199-203`.

Nenhuma execução financeira ou acesso à produção foi realizado. Uma janela de leitura ultrapassou o limite solicitado, conforme informado ao agente principal.

## 18/12 14:20 · sessao d3fb158840a6 · - · - · origem=Ronald (tmux)

## Diff e L-111

- **B2 volta à main.** Em `app/chamados/reconciliador.py:1635-1664`, restaurar `lavrados or veto == 'competencia_entregue'` e retirar a passagem de contexto e `lavras_completas` desse consumidor independente.
- **B3 volta à main.** Retirar o import e o decorator atomic de `app/colaboradores/management/commands/corrigir_escala_retroativa.py:23,165`, preservando as fronteiras anteriores em `:233-248`.

Retirar de `app/ponto/services/fechamento.py`:

- Fotografia e conferência, inclusive a fotografia estreita da fatia 1/2, em `:627-770`.
- Entrega mediante prova anterior e decorator específico do contexto em `:787-832`.
- Ativação do contexto, supressão e recargas específicas da fotografia em `:935-941,1053-1069,1351-1354`.
- Materialização de sobras para prova em `:1489-1494`, preservando a leitura financeira.
- Publicação da fotografia em `:1785-1796`, preservando o critério de completude de `:1777-1784,1797-1798`.

Em `app/ponto/services/efeito_mensal.py:12-18`, conservar `EfeitoMensalDeUmDia`. Em `:23-154`, substituir o mecanismo de cache da lavra pela composição de pedidos sobreviventes. Saem `_RegistroDaLavra`, `confirmadas`, `prova`, `publicar` e os componentes exclusivamente destinados à prova anterior. Sentinelas, contexto e wrappers têm lugar somente enquanto servirem à composição efetiva da fila.

Manter:

- Plantio, REGEN e pauta no atomic do par. `app/chamados/services/passivo_validado.py:520-552`.
- Dias da jornada entregues pela porta da batida. A remoção do antigo mapa anexado às instâncias fica. `app/ponto/registro_batida.py:254-261`.
- Evento da validação mesmo sem batida criada, com a data do fato. `app/chamados/services/validacao.py:809-827`.
- Pedido durável e baixa financeira independente da entrega da célula. Substituir o gatilho tardio condicionado à prova por participação no grupo vivo. `app/ponto/portas/celula.py:407-420,1517-1553`.
- REGEN síncrona, retrato, hash, régua, trilha, motivo, relógio injetado e chave completa no retorno. `app/ponto/portas/regen_exportada.py:186-211,269-335`.
- Entrega síncrona e pauta do Plano de Folgas, incluindo leitura devida em competência guardada. `app/escala/folgas.py:833-860`.
- Reconhecimento de efeito mensal pela E4B, whitelist, recusa desconhecida, consumo de cauda e sentinela da trava. `app/chamados/services/foto_e4b.py:54-95`.

Ajustar os encaminhamentos dos callbacks em `app/chamados/signals.py:158,269,319,348,379,415`, `app/ponto/signals.py:313,350`, `app/ponto/services/cartorio.py:2437` e `app/ponto/portas/celula.py:626,812`. Preservar o `robust=True` do julgamento adiado. `app/ponto/services/cartorio.py:2437`.

**Órfãos e testes no mesmo commit**, conforme L-111 (`app/docs/LEIS.md:139`):

- Remover a classificação da fotografia em `app/core/tests/test_medida_turno_do_par.py:440`, mantendo a igualdade do censo em `:637`.
- Retirar os testes exclusivos da fotografia D11 e f5 em `app/chamados/tests/test_o317_b1_lavra_unica.py:1457-1561`, substituindo-os por provas financeiras pelas portas.
- Reformular as testemunhas dependentes de `ato.prova` e comparação dos insumos em `:476-560,733-737,922-934,1226-1255,1433-1455`.
- Retirar a promessa adicional de rollback integral de D12 em `:1617-1654`. Preservar a certificação das fronteiras anteriores e da contagem.
- Preservar a prova financeira de alimentação dos dois colaboradores em `:1562-1616`, retirando a exigência de um mecanismo particular de `kwdefaults` se a reatribuição do lote individual sair.
- Adaptar os dublês em `app/chamados/tests/test_e4b_c4v7_memoria.py:207-251`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:35,62`, `app/chamados/tests/test_dia_batida_c1.py:146` e `app/ponto/tests/test_juiz_unico_eventos.py:653`.

## Cruzamento das obras

A ordem viva coloca O317 antes de INTERVALO e MOTOR. `app/docs/BACKLOG.md:9`.

- **INTERVALO:** preservar o escritor da intrajornada e da grade em `app/ponto/services/fechamento.py:1487,1502-1538`. Na prova combinada, exigir uma lavra por chave e os valores das leis L-031/L-032, os 30 minutos de indenização no último período do caso 15 L-131 e o turno de até quatro horas integralmente contado quando não houve pausa batida nem horário cadastrado. `app/docs/LEIS.md:79-82,154` e `app/docs/CORTES.md:708`.
- **MOTOR-LE-O-TURNO:** a alteração do teto previsto mais quatro horas para aviso, preservado o corte de 26 horas, pertence a `app/ponto/turnos.py:1453-1462`, segundo `app/docs/CORTES.md:707,710`. A regra vale nas competências abertas, inclusive 10 e 11, mantendo a guarda da 09. `app/docs/CORTES.md:714`.
- O317 deve preservar o consumo do juiz real em `app/ponto/services/fechamento.py:587-609,1174-1206,1268-1277` e as APIs `app/ponto/turnos.py:1864,3027,3288`. Remover a fotografia também elimina suas consultas paralelas a essas autoridades. `app/ponto/services/fechamento.py:652-684,748-755`.

`turnos.py` e `motor_calculo_v2.py` ficam fora dos arquivos de implementação da O317. Compatibilidade entre as candidatas e execução dos REDs combinados [nao verificado]. Hash Git independente [nao verificado], pois a cópia não dispõe de `.git`.

## 18/12 14:20 · sessao 61699d36fe1a · - · - · origem=Ronald (tmux)

- O universo da aberta pode ser obtido por `passivo_validado.reparar(apply=False, competencias={(10,2026),(11,2026),(12,2026)}, hoje=hoje)` e recortado por competência e colaborador na aplicação real. O R14/R20 demonstra três plantios e uma lavra. `app/chamados/services/passivo_validado.py:316-343,407-447`, `app/chamados/tests/test_o317_b1_lavra_unica.py:755-765`.
- A porta da célula é `cartorio.julgar_celula(colab, dia, agora=agora, forcar=True)`, que chega a `salvar_e_emitir` e agenda o mensal quando grava ata ou veredito. O ensaio pode percorrer todas as células existentes até hoje na janela oficial dos pares elegíveis. `app/ponto/services/cartorio.py:2397-2437`, `app/ponto/portas/celula.py:1566-1586`, `app/ponto/services/fechamento.py:505,2219`.
- O R36/R37 demonstra um caso em que duas lavras são necessárias por alteração da ata entre efeitos. Suprimir toda passagem posterior indiscriminadamente pode alterar dinheiro. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.
- A contagem deve usar rowcount de UPDATE mensal que grava `horas_trabalhadas`, descartando escrituras de savepoints revertidos. A própria fixture observa esse UPDATE. `app/chamados/tests/test_o317_b1_lavra_unica.py:94-111`, `app/ponto/services/fechamento.py:1633-1662,1667-1719`.
- A drenagem deve executar todos os callbacks sobreviventes, destacando a fila na fronteira lógica de commit e preservando referências fortes dos registros. Simular `in_atomic_block=False` exclusivamente para a sentinela e o teste de julgamento adiado, sem alterar a conexão física. `app/ponto/services/efeito_mensal.py:55-65,105-113`, `app/ponto/services/cartorio.py:2431-2437`, `app/chamados/services/trava_do_colaborador.py:55-65`.
- Para comparar os mesmos insumos temporais, congelar o relógio via `freezegun`, disponível nas dependências. O argumento explícito `agora` do escritor desativa a cobertura. `app/requirements.txt:43`, `app/ponto/services/fechamento.py:937-941`.
- Custo histórico de referência: p50 122 ms, p95 243 ms por passagem por colaborador, em 12 amostras da competência 09. Extrapolação para 10–12 [nao verificado]. `app/ponto/registro_batida.py:242`.
- Drivers externos de push precisam de dublês na sombra para evitar envio durante rollback. `app/chamados/push_utils.py:12-60`, `app/chamados/fcm_utils.py:49-85`.

O resultado financeiro e a equivalência integral entre a candidata e a main permanecem [nao verificado]. A cópia permite uma comparação contrafactual da cadeia sem cobertura, sujeita às diferenças de implementação restantes.

## 18/12 14:19 · sessao 1ff54fd9f700 · - · - · origem=Ronald (tmux)

A: a quantidade histórica de lavras repetidas pelo mesmo ato e suas divergências permanece [nao verificado].

- O mensal conserva uma única linha por pessoa e competência, sobrescrita pelo escritor financeiro. `app/ponto/models.py:490-493`, `app/ponto/services/fechamento.py:1612-1668`.
- A diária é substituída integralmente por versão. `app/ponto/services/dia_pago.py:394-395`.
- O pedido guarda autoria, motivo e baixa financeira, inclusive por veto ou cobertura anterior. `app/ponto/portas/celula.py:1517-1522,1534-1553`, `app/chamados/reconciliador.py:1653-1664`.
- A auditoria REGEN conserva antes/depois da porta, com escrita best-effort. `app/ponto/portas/regen_exportada.py:313-326`, `app/core/auditoria.py:8-26`.

Bloco sugerido para A, com custo zero de motor e diagnóstico do universo persistido. Execução [nao verificado].

```python
from collections import Counter
from django.db import connection, transaction
from ponto.models import FechamentoMensal
from core.models import LogAuditoria

assert not connection.in_atomic_block

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")

    meses = (10, 11, 12)
    mensais = Counter()
    derivados = Counter()
    pessoas = set()

    for cid, mes, derivado in (
        FechamentoMensal.objects
        .filter(ano=2026, mes__in=meses)
        .order_by()
        .values_list("colaborador_id", "mes", "derivado_em")
        .iterator()
    ):
        pessoas.add(cid)
        mensais[mes] += 1
        derivados[mes] += int(derivado is not None)

    movimentos_regen = set()
    for cid, antes, depois in (
        LogAuditoria.objects
        .filter(
            modelo="FechamentoMensal",
            acao="regen_em_exportada",
        )
        .order_by()
        .values_list("objeto_id", "valor_antes", "valor_depois")
        .iterator()
    ):
        a = (antes or {}).get("campos")
        d = (depois or {}).get("campos")
        if not isinstance(a, dict) or not isinstance(d, dict):
            continue
        if d.get("ano") != 2026 or d.get("mes") not in meses:
            continue
        if any(a[k] != d[k] for k in a.keys() & d.keys()
               if k not in ("mes", "ano")):
            movimentos_regen.add((cid, d["mes"]))

    for mes in meses:
        print(2026, mes, "mensais", mensais[mes],
              "carimbados", derivados[mes],
              "pares_com_movimento_regen",
              sum(m == mes for _, m in movimentos_regen))
        print(2026, mes, "duplicadas_mesmo_ato", "[nao verificado]",
              "diferentes_entre_lavras", "[nao verificado]")

    print("pessoas_com_mensal", len(pessoas))
    print("pares_com_mensal", sum(mensais.values()))
    print("motor", 0)
```

O contador de movimentos REGEN demonstra alterações entre os retratos da porta, sem identificar multiplicidade de lavras no mesmo ato. `app/ponto/portas/regen_exportada.py:313-326`.

## 18/12 14:19 · sessao fa5708d95622 · ORFAS-VOLTOU · leitura · origem=Code

RESUMO: vermelho | proximo: RED do nascimento com destino e da validacao das quatro respostas pela porta existente | onde: app/chamados/models.py:3674–3685

# Dossiê ORFAS-VOLTOU

## 1. [nome]

### Censo dos criadores

No código de produção da cópia, há seis funções chamadoras, com sete chamadas diretas às portas de nascimento. `abrir` e `abrir_conversa` convergem em `_sob_contrato`, que chama `_nascer`. `app/chamados/models.py:3424–3469`

| Chamador | Quando o destino pode ficar nulo |
|---|---|
| `gerar_perguntas_disputa` | Na emissão de pergunta datada, quando a derivação não encontra destino. A conversa também admite destino omitido. `app/chamados/services/disputa_emissao.py:414–479` |
| `_criar_pergunta_se_couber` | Recebe o chamado explicitamente no repasse. `app/chamados/services/disputa_emissao.py:901–931` |
| `criar_disputa_ancora_de_chamado` | Passa explicitamente o chamado de limbo à conversa. `app/chamados/services/disputa_emissao.py:1527–1534` |
| `declarar_hora_colab` | Passa o chamado explicitamente. `app/chamados/services/declaracao_texto.py:403–404` |
| `aplicar_proposta` | Passa o chamado explicitamente. `app/chamados/services/declaracao_texto.py:709–710` |
| Reabertura administrativa | Chama `abrir_conversa` omitindo o destino. `app/chamados/services/acoes_disputa.py:275–285` |

**Distinção necessária para o construtor.** A conversa grava o dia civil, possui contrato próprio e pode nascer sem chamado de destino. A pergunta de escolha sobre a disputa também possui teste que a exclui da violação I8. A regra nova desta obra deve alcançar as perguntas de fato dos quatro motivos medidos. `app/chamados/models.py:3443–3451`; `app/chamados/tests/test_b2_data_conversa.py:14–33`; `app/chamados/tests/test_selo_i8_fio_solto.py:105–110`

### Censo dos escritores de `chamado_destino`

| Escritor | Comportamento |
|---|---|
| `PerguntaDisputa._nascer` | Valida a resolvedora quando fornecida. No reuso, pode preservar a FK nula. No INSERT, aceita expressamente `None`. Grava `pergunta_emitida`. `app/chamados/models.py:3538–3549,3628–3666,3674–3699` |
| `fio.reapontar_resolvedora` | Costura existente, sob guarda. Aceita também descostura para `None`. `app/chamados/services/fio.py:1114–1125,1223–1261`; `app/chamados/juizes.py:2593–2594` |
| Exclusão do chamado | A FK é `SET_NULL`. O apagador explícito localizado é a porta de ensaio, usada por `zerar_dados_operacionais`. Deleção causadora de órfãs em produção [nao verificado]. `app/chamados/models.py:617–625,4302–4309`; `app/chamados/management/commands/zerar_dados_operacionais.py:84` |

Chamam a costura o gate de fechamento, o reconciliador, o fio, a declaração de texto e o tratamento de limbo de folgas. O comando de reversão do reate ao limbo pode passar `None`. `app/chamados/models.py:489`; `app/chamados/reconciliador.py:1144,2003,2024`; `app/chamados/services/fio.py:2705`; `app/chamados/services/declaracao_texto.py:397`; `app/chamados/services/limbo_folgas.py:245,283`; `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123–137`

O censo acima considera o código ativo de produção, excluídos testes, fixtures e migrações históricas. O contrato de escrita do estado também declara o campo. `app/core/tests/test_contract_escritores_estado.py:61`

### Por que o nascimento termina nulo

`_derivar_chamado_destino` procura chamado vivo, diferente do pai, compatível com o motivo e com a data do fato. Também considera perguntas já associadas ao candidato. Resultado vazio ou ambíguo devolve `None`. `app/chamados/services/disputa_emissao.py:195–248`

A emissão persiste a pergunta e **só depois tenta reatá-la**, dentro de savepoint. Se o reate devolver falso ou levantar exceção, a pergunta pode permanecer gravada sem destino. Esta é a brecha de origem. `app/chamados/services/disputa_emissao.py:466–501`

O reate possui três possibilidades.

- Histórico de chamados encerrados, descartável quando a pergunta permanece viva no alcance C. `app/chamados/reconciliador.py:906–948,1913–1981`
- C1, restrito a `orfao_14h` e `saida_sem_entrada`, sem resposta e mediante as guardas de turno e vitalidade. `app/chamados/reconciliador.py:365–419`
- C2, sujeito a chave do chamado, atividade do colaborador, piso, ausência, protesto cobrador, veto da célula, parcial, régua, alcance e validade da costura. `app/chamados/reconciliador.py:998–1144`

| Dia | Por que pode permanecer órfão |
|---|---|
| `indefinida` | Os protestos que originam esse veredito não pertencem ao conjunto de protestos cobradores do C2. Sem chamado vivo na chave, essa condição impede a reemissão. `app/escala/models.py:1770–1778`; `app/ponto/services/furos_sem_cobranca.py:35`; `app/chamados/reconciliador.py:1059–1060` |
| `furo` | O veredito admite, por exemplo, `FURO_PRE_ADOCAO` e `FURO_COM_REGUA_DEGENERADA`. Mesmo um protesto cobrador ainda enfrenta as demais guardas do C2. `app/chamados/reconciliador.py:998–1100`; `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:54–70` |

A primeira guarda efetivamente responsável pelas 99 respondidas em `furo` e pelas 209 em `indefinida` está [nao verificado]. A sonda não mediu o conjunto de protestos nem os candidatos à resolvedora de cada pergunta.

Há inclusive teste que exige o nascimento de órfã em dia pré-adoção. Ele documenta precisamente o comportamento que o novo corte de nascimento precisa substituir. `app/chamados/tests/test_emissao_reata_orfa.py:102–109`

## 2. CASO DE ORIGEM

### Da resposta à validação

| Etapa | Porta |
|---|---|
| Resposta web do colaborador | `app/chamados/views.py:1266–1320` |
| Resposta pelo app | `api_disputa_responder` em `app/api/views.py:2590–2644` |
| Escritor comum da resposta | `responder_pergunta_disputa_core`, sob trava, com texto, instante, ato `RESPOSTA` e trilha. `app/chamados/services/disputa_emissao.py:1616–1720,1734–1768` |
| Detalhe administrativo | `app/chamados/views.py:583–586` → `app/chamados/services/acoes_chamado.py:351–381` → `app/templates/chamados/detalhe_local.html:287–290` |
| Formulário e validação | `app/templates/chamados/partials/_pergunta_card.html:28–55,105–111` → `app/chamados/views.py:516–535` → `app/chamados/services/validacao.py:705–842` |
| Modal do fio | `app/chamados/views.py:904–924,962–968` → `app/templates/chamados/partials/modal_fio.html:285–322` → `app/chamados/services/fio.py:845–882` |

### Onde as quatro saem do caminho

**A exclusão comprovável é do cartão do chamado do dia.** `chamado_que_lista` devolve o destino e, na ausência dele, o chamado-pai. A carga agrupa as perguntas pela âncora devolvida. As quatro, com destino nulo, não são atribuídas ao cartão do furo do dia. `app/chamados/services/fio.py:98–118,331–347`

Há outros filtros relevantes.

1. O fio elege uma disputa aberta para o container. A eleição efetiva da disputa 8979 perante eventuais outras disputas do pai 45261 está [nao verificado]. `app/chamados/services/fio.py:137–183,260–276`
2. No detalhe, o destino nulo impede a coleta de determinadas evidências físicas. A pergunta pode continuar no container. `app/chamados/services/acoes_chamado.py:351–381`
3. No calendário, perguntas vivas **já respondidas** não entram em `_perg_aberta`. O último recurso também exige que não haja pergunta viva. Se as quatro forem todas as perguntas vivas de 11/12, essa combinação pode retirar a oferta de **Resolver dia**. A existência de outras perguntas nesse dia está [nao verificado]. `app/colaboradores/services/calendario.py:96–103,177–182,608–611,854,892`
4. A opção individual do calendário exige correspondência com a instância da tarefa, ação administrativa e estado permitido. `app/colaboradores/services/calendario.py:106–138,155–164`
5. A fila global lê pergunta viva e respondida com texto. A prévia de validação em lote, porém, apresenta nominalmente apenas a classe A. As outras classes são agrupadas. A classificação das quatro está [nao verificado]. `app/chamados/juizes.py:2009–2014`; `app/chamados/services/validacao.py:1308–1344,1382–1407`; `app/chamados/views_cobrar.py:375–410`; `app/templates/chamados/partials/_lote_preview.html:13–28`

**Importante para o RED de origem.** Já existe validação sob o pai, inclusive validação inline da disputa eleita. Existem testes de pergunta sem destino listada no container e de materialização de hora sem destino após validação. `app/chamados/views_cobrar.py:145–172,205–226`; `app/chamados/tests/test_validar_pergunta_listada.py:61–81`; `app/chamados/tests/test_materializar_sem_destino.py:23–43`

Portanto, os dados provam a orfandade das 72012–72015. A sua invisibilidade em todas as telas administrativas está [nao verificado]. O primeiro RED deve reproduzir a entrada real da tela e verificar se o admin consegue chegar à validação pelo pai 45261.

## 3. NASCE COM DESTINO OU NÃO NASCE

### Sítios que precisam mudar

- `gerar_perguntas_disputa` precisa obter a resolvedora admissível antes do nascimento, usando a autoridade existente. A tentativa posterior ao INSERT explica por que a garantia atual falha. `app/chamados/services/disputa_emissao.py:195–248,466–501`
- `_nascer` precisa impor a garantia sob a mesma trava que protege identidade, reuso e INSERT, para os motivos de fato abrangidos. Uma guarda apenas no chamador deixa as outras entradas disponíveis. `app/chamados/models.py:3424–3469,3538–3666,3674–3685`
- A recusa precisa chegar a `criar_ou_atualizar_disputa`. Hoje existe rollback quando as identidades foram recusadas e nenhuma pergunta ou identidade viva restou. Um `continue` silencioso pode deixar disputa sem filho e alterar a condição do push. `app/chamados/services/disputa_emissao.py:480–483,722–763`
- O reuso e `reapontar_resolvedora` precisam respeitar a distinção entre nascimento regular, passivo e descostura autorizada. `app/chamados/models.py:3628–3666`; `app/chamados/services/fio.py:1223–1261`

### O que acontece com o colaborador

O próprio juiz do fio declara que a cobrança vem da pergunta viva. Quando falta pergunta para um marco exigível, a tarefa publica `sem_pergunta`, com ação de SISTEMA/PERGUNTAR. A porta RESPONDER do colaborador depende de pergunta alcançável no app. `app/chamados/juizes.py:1745–1758`; `app/chamados/services/tarefa_do_dia.py:347–350,790–851`

| Motivo | Instância cobrada | Se a pergunta não nascer |
|---|---|---|
| `saida_sem_entrada` | `hi`, entrada | A batida continua registrada. Pode haver cobrança do dia pela fábrica/cartório, condicionada aos seus vetos. `app/chamados/juizes.py:1034–1039`; `app/ponto/services/triagem_batida.py:715,746–773`; `app/ponto/services/cartorio.py:2054–2112` |
| `orfao_14h` | `hf`, saída | Pode haver chamado de ausência de batida e tarefa do dia. A cobrança pelo app exige pergunta alcançável. `app/chamados/juizes.py:1034–1039`; `app/ponto/management/commands/detectar_ausencias.py:683–725,803–831` |
| `intervalo_saida` | `hii`, saída para pausa | Existe emissão específica por intervalo e tratamento do furo parcial. `app/chamados/services/disputa_emissao.py:1267–1292`; `app/ponto/services/cartorio.py:2132–2156` |
| `intervalo_volta` | `hfi`, retorno da pausa | Mesma porta de intervalo, com instância própria do marco. Pode restar somente a indicação ao admin nos casos de parcial dispensada de cobrança automática. `app/chamados/services/disputa_emissao.py:1267–1292`; `app/ponto/services/cartorio.py:2147–2150` |

A cobertura também depende do veredito e da causa da lavra.

| Veredito | Consequência da supressão |
|---|---|
| `indefinida` | A lista C11 pode receber o dia. Atualmente exige, entre outras condições, pergunta viva sem porta. Retirar a pergunta pode retirar também a elegibilidade à C11. `app/escala/services/cadastro_realidade.py:535–608` |
| `furo` | A emissão por protesto cobrador pode produzir chamado do dia. Pré-adoção, régua degenerada, piso, isenção e parcial possuem condições próprias. Cobertura universal [nao verificado]. `app/ponto/services/cartorio.py:2054–2156`; `app/chamados/reconciliador.py:998–1100` |
| `nunca_bateu` | A fábrica cala a pergunta. A lista C5 oferece tratamento administrativo dentro do seu universo temporal e cadastral. `app/chamados/services/fabrica_da_celula.py:105–106,185–186`; `app/escala/services/cadastro_realidade.py:165–176,206–245` |
| `concorde` | Fora dos vereditos acusadores. A fábrica pode dispensar a cobrança do fato. `app/escala/models.py:1927–1928`; `app/chamados/services/fabrica_da_celula.py:120–121` |
| `discordante` | Acusa, porém o respectivo veredito sozinho não autoriza C2. Depende da causa e do dono na lista. `app/escala/models.py:1770–1778,1927–1928`; `app/escala/services/cadastro_realidade.py:827–841` |
| `fato_sem_previsao` | Fora dos acusadores. Pode haver assinatura de cadastro quando falta vínculo ou previsto sustentável. `app/escala/models.py:1927–1928`; `app/escala/services/cadastro_realidade.py:725–744` |
| `fato_em_ausencia` | Há ação VALIDAR do admin para fato em dia sem trabalho, nas condições próprias da tarefa. `app/chamados/services/tarefa_do_dia.py:376–383` |
| `cobrado` | O veredito sozinho não prova chamado vivo nem porta alcançável. `app/escala/models.py:1927–1928`; `app/chamados/reconciliador.py:998–1100` |
| `sem_celula` | A tarefa devolve falta de leitura. Há registro de cadastro em determinados caminhos do funil. A entrega administrativa de todos esses casos está [nao verificado]. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/ponto/management/commands/detectar_ausencias.py:642–676` |

O veto `FOLGA` tem julgamento independente do rótulo do veredito. `app/ponto/marcos.py:201–210`

**Conclusão do item.** Uma cura que somente recusa nascer com FK nula pode retirar do colaborador a sua ação e retirar o dia da C11. O contrato precisa comprovar qual porta remanesce para o dia exigível, inclusive quando a porta remanescente pertence ao admin. `app/chamados/services/tarefa_do_dia.py:790–861`; `app/escala/services/cadastro_realidade.py:549–599`

A batida de chão nunca deve ser barrada pela recusa da pergunta. L-030 e a ordem atual da triagem dão essa resposta. `app/docs/LEIS.md:78`; `app/ponto/services/triagem_batida.py:715,746–773`

## 4. FIM DAS QUE EXISTEM

### Universo medido

A função usada pela sonda seleciona destino nulo, disputa aberta, materialização nula e os quatro motivos. A vitalidade é medida posteriormente. `app/chamados/reconciliador.py:1839–1863`; anexo `x_3_sonda.py.txt`

| Grupo | Perguntas |
|---|---:|
| Com instante de resposta, vivas | 349 |
| Com instante de resposta, mortas | 4 |
| Sem instante de resposta, vivas | 4.011 |
| Sem instante de resposta, mortas | 394 |
| **Total** | **4.758** |

Fonte dos quatro números, anexo `x_2_medida.txt:7–12`. Pelo juiz L-130, a confirmação da resposta exige também texto. A sonda mediu o instante para agrupar as 353. `app/docs/LEIS.md:153`; `app/chamados/juizes.py:2009–2014`

### Portas existentes de destino terminal

| Porta | Condição | Via e trilha |
|---|---|---|
| Validação humana | Resposta viva apresentada ao admin, observadas as guardas de validação | Ato de validação e materialização regular quando aplicável. `app/chamados/services/validacao.py:705–842` |
| Absolvição pela célula | Pergunta sem resposta, célula julgada que absolve, materialização e validação nulas, guardas satisfeitas | `celula_absolveu`, carimbo, ator e instante. O caminho puro de carimbo atualmente não produz nova linha de `DecisaoPergunta`. `app/chamados/reconciliador.py:748–862`; `app/chamados/models.py:3795–3809,3864,3890–3892` |
| Lâmpada | `orfao_14h` ou `saida_sem_entrada`, sem resposta, marco próprio comprovado, dia passado e encerrado | `fantasma`, evento `pergunta_fantasma_pela_lampada`, fechamento da disputa pelo C7 quando permitido. `app/chamados/reconciliador.py:1243–1257,1287–1309,1371–1396`; `app/chamados/models.py:4119–4127` |
| CSF e retratação | Pergunta sem resposta, ancorada, relativa ao mesmo dia/célula, com a lavra e as guardas pertinentes | Retirada do motivo, `motivo_retratado` e trilha de RETRATAÇÃO. `app/chamados/reconciliador.py:609–644`; `app/chamados/models.py:2495–2508,2546–2553` |
| S128 sem credor | Disputa aberta, pai ausente ou fora dos vivos, nenhum destino vivo, pergunta morta pelo C6 e guardas satisfeitas | Via do fato ou `chamado_encerrado`, trilha `fecho_sem_credor`. Fecha a disputa somente pelo C7. `app/chamados/services/disputa_emissao.py:2369–2436` |
| Encerramento explícito pelo admin | Pergunta muda viva escolhida, motivo obrigatório | `admin_decidiu`, ato `SILENCIO`, evento `pergunta_encerrada_pelo_admin`. Admite pergunta sem destino. `app/chamados/views_disputa_admin.py:38–77`; `app/chamados/models.py:2274–2287,2342–2388,2410–2420` |
| Resolver dia | Decisão explícita do admin sobre o fato, sob guarda e com motivo | Encerramento pela porta do ato. Há consulta à competência entregue e encaminhamento pertinente. `app/ponto/services/veredito_celula.py:161–246,262–315`; `app/docs/CORTES.md:664` |

O consumidor dos eventos da célula já chama as portas de absolvição, CSF e lâmpada. `app/chamados/reconciliador.py:1670–1689`

### Matriz do estoque por veredito

As colunas numéricas são os marginais da medida. O cruzamento **veredito × vitalidade × validação × competência** está [nao verificado].

| Veredito | Respondidas | Sem resposta | Tratamento existente, condicionado às respectivas guardas |
|---|---:|---:|---|
| `indefinida` | 209 | 2.857 | Validação humana das vivas respondidas ou lista cadastral C11. `app/chamados/services/validacao.py:705–842`; `app/escala/services/cadastro_realidade.py:535–608` |
| `furo` | 99 | 794 | Validação das respondidas. Para mudas, lâmpada/CSF se houver testemunha de resolução, ou entrega ao admin. `app/chamados/reconciliador.py:609–644,1247–1309` |
| `nunca_bateu` | 0 | 698 | C5. O veredito pertence aos acusadores e não comprova morte da pergunta. `app/escala/models.py:1927–1928`; `app/escala/services/cadastro_realidade.py:140–245` |
| `concorde` | 37 | 5 | As respondidas vivas seguem à validação. Mudas mortas candidatas à absolvição. `app/chamados/juizes.py:1637–1669`; `app/chamados/reconciliador.py:798–862` |
| `discordante` | 3 | 39 | Validação das respostas e decisão do dado pelo dono. `app/escala/services/cadastro_realidade.py:827–841` |
| `fato_sem_previsao` | 3 | 2 | Validação das vivas respondidas. Mudas mortas candidatas à absolvição, além das possíveis assinaturas de cadastro. `app/chamados/reconciliador.py:798–862`; `app/escala/services/cadastro_realidade.py:725–744` |
| `fato_em_ausencia` | 1 | 2 | Ação administrativa sobre o fato ou validação da resposta. `app/chamados/services/tarefa_do_dia.py:376–383` |
| `cobrado` | 0 | 5 | Juiz de vitalidade e prova do fato resolvido. O rótulo sozinho deixa o fecho [nao verificado]. `app/chamados/services/disputa_emissao.py:2369–2436` |
| `sem_celula` | 1 | 3 | Validação pela identidade do fato, se a porta admitir. Absolvição pela célula e prova de lâmpada indisponíveis enquanto faltar sua fonte. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/chamados/reconciliador.py:798–826,1287–1309` |
| **Total** | **353** | **4.405** | Anexo `x_2_medida.txt:7–9` |

As quatro respondidas mortas precisam ser examinadas pela via efetiva e pela testemunha de sua resolução. A igualdade numérica com as quatro validadas não prova que sejam as mesmas perguntas. [nao verificado]

### Grupos sem porta automática demonstrada

- Mudas vivas sem marco próprio comprovado pela lâmpada e sem as condições do CSF. A lâmpada tem ainda a exclusão específica dos motivos de intervalo. `app/chamados/reconciliador.py:609–644,1247–1309`
- Mudas mortas que não satisfazem absolvição nem S128, inclusive quando o pai permanece vivo. `app/chamados/reconciliador.py:798–862`; `app/chamados/services/disputa_emissao.py:2369–2412`
- Perguntas sem célula e sem outra testemunha válida de resolução. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/chamados/reconciliador.py:1287–1309`
- Respondidas vivas cuja âncora, eleição ou opção de tela não torna a validação alcançável. `app/chamados/services/fio.py:260–276,331–386`; `app/colab

[truncado em 20000 de 41319 caracteres]

## 18/12 14:18 · sessao 7de42ce27ad0 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: vermelho 48 | proximo: abrir a fatia de esmeril_espelho | onde: app/ponto/services/esmeril_espelho.py:181

## 1. Censo da catraca

| Universo | Anexo x_1 | Registro da cópia |
|---|---:|---:|
| Fora do motor | 35 | 34 |
| Dentro do motor | 14 | 14 |
| **Total** | **49** | **48** |

Contagem feita pelos ordinais de classe J do próprio `REGISTRO`, conforme o algoritmo que constrói `DIVIDA_DIA_DA_BATIDA`. A diferença de um sítio em relação ao anexo está constatada. A identidade do sítio baixado desde o levantamento de 49 está [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:431-445`

A célula `turno/marcos — um juiz por pergunta` permanece declarada vermelha e tem a dívida entre suas exceções. `app/core/contratos_estruturais.py:225-230`

## 2. Autoridade disponível

| Leitor existente | Pergunta que responde |
|---|---|
| `dia_das_batidas` | Mapa das PKs para o dia julgado, com histórico e bordas. `app/ponto/turnos.py:3027-3054` |
| `dias_das_batidas_identificadas` | Recorte por PK de um lote de batidas, inclusive de vários colaboradores. `app/ponto/turnos.py:3057` |
| `dia_do_turno_da_batida` | Uma batida identificada ou uma tentativa `(timestamp, tipo)` ainda sem PK. `app/ponto/turnos.py:3070` |
| `CargaDaJanela.dia_das_batidas` | Mapa que compartilha a carga histórica de turnos do lote. `app/ponto/turnos.py:3380` |

Batida reclamada pertence ao dia do turno. Batida apurável sem turno reclamante pertence ao dia local do instante. Retratada fica fora do universo, salvo reapresentação expressamente solicitada. A chave é a PK. `app/ponto/turnos.py:3027-3101`

**Risco comum de N+1.** Cada chamada isolada ao juiz pode carregar histórico, células, vínculos e DNA. Os leitores em laço devem aproveitar o lote ou o julgamento disponível no ato. `app/ponto/turnos.py:3140-3232`

## 3. Os 34 sítios fora do motor

Cada item abaixo identifica uma ocorrência J, sua pergunta, a alimentação possível, o consumidor e o caso RED proposto. Os REDs são especificações pela regra, com execução [nao verificado]. Para os caminhos classificados como indiretos, a alteração efetiva de dinheiro ou de exportação em produção está [nao verificado].

### API e chamados

01. `app/api/views.py:632` — `api_bater_ponto` — `agora_local.date()` — Dia provisório da saída sem entrada. Tem tentativa, ainda sem PK. O singular aceita `tentativa=(ts_efetivo, tipo)`, chamada que já ocorre em `:628`. Após gravar, o código substitui a data pelo juiz em `:739-747`, antes de criar a disputa em `:760`. Reaproveitar a resposta ou preencher somente no estágio que já possui a PK. **RED:** saída retroativa após meia-noite recebe o dia julgado, sem depender do relógio da recepção. Efeito direto no resultado final atual [nao verificado].

02. `app/api/views_core.py:620` — `api_bater_ponto` — `agora_local.date()` — Gêmeo do 01. Tentativa disponível em `:616`, batida gravada consultada em `:727-735`, consumidor disputa em `:748`. **RED:** mesma saída retroativa pela rota core, com o mesmo contexto da outra API. Reaproveitar o julgamento evita consulta adicional.

03. `app/chamados/juizes.py:174` — `_dia_do_contexto_fraco` — `_dt.datetime.fromisoformat(bruto).date()` — Dia do fato de chamado legado, extraído de texto. `dia_do_fato` já tenta `batida_id` pelo juiz em `:135`, e o lote usa `dias_das_batidas_identificadas` em `:208-210`. Se houver `ultima_batida.id`, há identidade aproveitável, conforme `app/api/views.py:753-757`. Texto sozinho carece de identidade comprovada. Entra nos leitores singular e em lote em `:143` e `:237`, com repercussão possível na cobrança. **RED:** contexto com PK de saída noturna recebe D, contexto exclusivamente textual permanece fraco para decisão de plantio. Consulta deve ser em lote.

04. `app/chamados/juizes.py:283` — `_plantio_na_hora_do_slot` — `_local.date()` — Âncora física de busca da marca plantada quando falta `p.data_evento`. Recebe `PerguntaDisputa`, instante e queryset de plantadas. A PK da batida aparece depois da seleção em `:294`. Consumidor `_decisao_materializacao_de_fato`, `:853`. A pergunta envolve o estado de materialização. **RED:** slot de madrugada com âncora D procura a marca física em D+1, preservando a janela de ±20 minutos. Evitar chamar o juiz para cada candidata. A projeção física é uma pergunta distinta, conforme registro P em `app/ponto/tests/test_contract_no_batida_date.py:197`.

05. `app/chamados/services/desvio_escala.py:65` — `medir_desvio` — `t.date()` — Dia de agrupamento das marcas para medir desvio dos marcos. A consulta descarta a PK em `:61`. Pode conservar os objetos `Batida` e receber mapa em lote. O recuo próprio de madrugada em `:66-67` interfere também no dia. Consumidor `texto_desvio`, `:103-110`, e explicador em `app/chamados/services/explicador.py:201`. **RED:** turno com retorno de intervalo depois da meia-noite reúne as marcas no dia D, mantendo a coordenada horária correta. N+1 especialmente relevante porque `texto_desvio` examina colegas do template.

06. `app/chamados/services/disputa_emissao.py:790` — `_orfao_resolvido_cross_meianoite` — `_tz.localtime(t.entrada.timestamp).date()` — Dia físico da entrada para detectar travessia de meia-noite e suprimir cobrança. Tem `t.entrada.pk` e `t.data_turno`. Consumidor `motivo_fora_da_fabrica`, `:861`. **RED:** um turno fechado que atravessa a meia-noite resolve seu próprio dia D, enquanto uma entrada aberta distinta permanece cobrável. Preservar a comparação física, usando a resposta do turno para identificar o dia do fato. Turnos já carregados em `:783`.

07. `app/chamados/services/disputa_emissao.py:791` — `_orfao_resolvido_cross_meianoite` — `_tz.localtime(t.saida.timestamp).date()` — Dia físico da saída. Tem PK e turno já julgados. Alimenta o mesmo predicado do 06, inclusive a participação indevida possível de D+1 em `:792`. **RED:** saída de D+1 pertencente a D e órfã independente de D+1 coexistem, sem que o par de D absolva a órfã. A troca cega das duas datas pelo mesmo dia julgado faria desaparecer a condição `de != ds`.

08. `app/chamados/services/limbo_folgas.py:36` — `sugerir_folga` — `_tz.localtime(t).date()` — Dias trabalhados para inferir folga semanal. Hoje recebe timestamps via `values_list`, `:37-38`. Conservar as entradas com PK e consultar em lote. Consumidores `aplicar_sugestao`, `:63-70`, e `app/ponto/management/commands/detectar_ausencias.py:237`. **RED:** volta de intervalo após meia-noite em dia de folga pertence à jornada anterior e não aumenta a frequência de trabalho do dia seguinte. A sugestão pode chegar ao cadastro pela aceitação em `:73`.

09. `app/chamados/services/limbo_folgas.py:158` — `semana_muda` — `timestamp__date__gte=ini` — Borda inferior de sete dias corridos sem marca apurável. Consulta de existência, sem PK materializada. Consumidor `pode_calar`, `:167`, chamada por `app/ponto/management/commands/detectar_ausencias.py:770`. **RED:** marca física na primeira madrugada da janela impede declarar sete dias sem comparecimento, inclusive quando pertence ao turno anterior. A pergunta civil está explícita em `:145-158`. Um mapa de jornadas, sozinho, responde outra pergunta.

10. `app/chamados/services/limbo_folgas.py:158` — `semana_muda` — `timestamp__date__lte=data` — Borda superior da mesma guarda. **RED:** marca que ocorre fisicamente na última data conta como comparecimento, marca no dia seguinte fica fora. A guarda interfere na cobrança, conforme `:161-170`. Evitar transformar o `exists()` em julgamento por marca de toda a semana.

11. `app/chamados/services/materializacao.py:454` — `_plantio_preenche_furo_na_data` — `loc.date()` — Seleção da célula para plantio sem pergunta. Tem apenas instante, sem tipo ou PK. O ramo normal lê a célula dona ou `_dia_do_plantio` em `:455-461`. Os três chamadores encontrados passam `pergunta=p`, em `:236`, `:1032`, `:1607`. **RED:** célula D+1 sem furo e célula D com furo não permitem absolvição genérica pela véspera. O corte preserva expressamente o dia civil do plantio sem pergunta, `app/docs/CORTES.md:599`. A ancoragem de pergunta sem dia forte está protegida pelo corte posterior `app/docs/CORTES.md:690`.

### Escala e folha

12. `app/escala/utils.py:188` — `_eh_abertura` — `dt_local.date()` — Dia cujos marcos decidem se a entrada é abertura ou retorno. O chamador tem a batida em `t.entrada`, `app/ponto/management/commands/reconciliar_fantasmas.py:105`. Pode transmitir `t.data_turno`, já julgado, sem nova consulta. Consumidor `_completude`, chamado em `:192`. **RED:** entrada após 00h reclamada pelo turno D usa os marcos de D, mesmo com configuração diferente em D+1. A presença do comando no cron está em `app/config/crons.py:427`.

13. `app/escala/utils.py:1965` — `montar_grade_prevista_periodo_por_turno` — `locs[_k][0].date()` — Destino da sobra ainda não consumida pela grade. Tem objeto e PK em `locs[_k][3]`, conforme `:1454`. Já dispõe de `_turnos_pre`, `:1604-1607`, e de `CargaDaJanela`, `:1583-1587`. A sobra alimenta órfãs, cobertura de ausência e a ata que será lavrada, `:1966-1998`. **RED:** uma sobra reclamada por turno D aparece em D, e uma sobra genuinamente sem turno aparece no dia físico. Risco de dependência circular se o julgamento for solicitado novamente sobre uma ata que a própria montagem ainda está construindo, `:2011-2038`. Aproveitar o julgamento da montagem.

14. `app/folha/export.py:518` — `dias_ferias_com_batida` — `_tz.localdate(b.timestamp)` — Presença física dentro do período de férias. Tem PK. O código já obtém separadamente os dias de turno em `:525-528`. Consumidor direto do **gate TXT**, `:1000-1009`. **RED:** férias iniciam em D+1, saída física em D+1 pertence a D, e a retenção conserva a evidência de marca dentro das férias junto ao dia de turno correto. A distinção está contemplada em `app/folha/tests/test_os6_fio_unico_sem_banco.py:357-401`. Trocar a data física pela jornada altera o critério da retenção.

### Calculador e comandos

15. `app/ponto/calculador/nucleo.py:141` — `minutos_do_oraculo` — `_e.date()` — Dia do segmento quando o par chega sem terceiro elemento. Recebe instante ou tupla, sem PK. O contrato aceita o dia julgado no terceiro elemento, `:135-141`. Consumidores `app/ponto/calculador/alimentacao.py:518-522` e `app/ponto/calculador/periodo.py:350`. Afeta agrupamento de minutos e rubricas. **RED:** dois segmentos do mesmo turno, segundo iniciado após meia-noite, somam no mesmo D. O núcleo é puro e deve receber a atribuição pronta, conforme `:128-132`.

16. `app/ponto/calculador/nucleo.py:241` — `minutos_do_oraculo` — `tu[0].date()` — Dia do agrupamento contrafactual sem pares fornecidos. Recebe somente instantes. `app/ponto/management/commands/e6_oraculo.py:152-153` fornece essa lista sem PK. **RED:** turno aberto e turno independente após a meia-noite conservam as ocorrências e os minutos conforme a regra, com identidade de jornada fornecida pela origem quando disponível. Há proteção específica da independência do oráculo em `nucleo.py:181-185`. Importar o julgador ORM dentro do núcleo introduziria dependência e consulta incompatíveis com sua pureza.

17. `app/ponto/janelas.py:96` — `competencia_fechada` — `_tz.localtime(timestamp).date()` — Competência física do instante. O código considera também `data_turno`, quando distinta, em `:98-101`. Chamadores `app/ponto/registro_batida.py:208`, `app/ponto/services/flip_batida.py:43` e `app/chamados/services/materializacao.py:948`. **RED:** turno do último dia da competência termina na primeira madrugada da próxima, preservando a guarda das duas competências quando aplicável. A PK ou o dia julgado pode vir do chamador. A conversão civil é necessária à comparação de duas fronteiras.

18. `app/ponto/management/commands/diff_calculador.py:244` — `Command.handle._dia_do` — `_l.date()` — Dia do período comparado no DIFF quando falta atribuição. O resultado já contém mapa por `id(p)` em `:214-225`; o chamador imediato tem `p` em `:247-250`. **RED:** período iniciado depois da meia-noite é comparado no dia do mapa, inclusive quando o horário poderia coincidir com outro registro. Consumidor soma rubricas em `:253-268`. Sem necessidade de consulta ORM ao juiz por período.

19. `app/ponto/management/commands/e6_piso_autopsia.py:91` — `Command.handle` — `tu[0].date()` — Dia dos minutos do instrumento de autópsia. A origem descaracteriza as batidas em timestamps em `:73-76`. Pode conservar PKs e consultar o lote. Consumidor `bat_dia` em `:92-96` e laudo em `:118-126`. **RED:** blocos fechados de D e D+1 saem nos dias julgados, mantendo os minutos calculados pelo instrumento. Efeito direto em dinheiro [nao verificado].

20. `app/ponto/management/commands/emitir_furo_retroativo.py:71` — `Command.handle` — `_tz.localdate(_p.timestamp)` — Piso de adesão. Tem PK da primeira batida. Já consulta o mapa para contar marcas de D na janela em `:52`. Pode aproveitar o mapa quando este abranger a PK da primeira marca. Consumidor `classificar_dia`, `:99-109`, emissão retroativa. **RED:** primeira marca após meia-noite reclamada por D faz o piso corresponder a D. Achado adicional, a seleção em `:70` inclui retratadas, ao contrário da L-025 (`app/docs/LEIS.md:76`). Essa diferença deve ser tratada explicitamente, sem misturá-la silenciosamente à troca do dia.

21. `app/ponto/management/commands/marcar_abandono_provisorio.py:56` — `Command.handle` — `timezone.localtime(ult_e.timestamp).date()` — Dia inicial do turno aberto que ancora as faltas posteriores. Tem PK e o turno `_abertos[-1]`, `:46-50`. Consumidor criação de ausência para D+1 até ontem, `:69-81`. **RED:** entrada física após 00h pertencente a D gera a sequência de datas a partir do dia do turno, conservando o limite de 72 horas baseado no instante real. Pode ler `t.data_turno` sem recarregar.

22. `app/ponto/management/commands/reconciliar_grade.py:90` — `Command.handle` — `timezone.localtime(row['p']).date()` — Piso de adesão obtido por `Min('timestamp')`. A PK se perde na agregação em `:88`. Pode selecionar a primeira marca identificada por colaborador em lote. Consumidor `PRE_ADOCAO`, `:132-135`, reconciliação da grade. **RED:** primeira entrada de madrugada reclamada pela véspera faz a grade considerar o dia julgado. A seleção crua de marcas e o universo apurável precisam de conferência pela L-025, `app/docs/LEIS.md:76`. N+1 de frota se a primeira PK ou o juiz forem buscados individualmente.

23. `app/ponto/management/commands/supra_juiz.py:121` — `Command.handle` — `_tz.localdate(_p.timestamp)` — Piso de adesão. Tem PK, `:118`, e mapa anteriormente consultado, `:100`. Consumidor `classificar_dia` em `:192`. **RED:** a primeira marca atribuída à véspera dá o mesmo piso que a adesão do cartório. A consulta crua, assim como no 20, exige conferir retratadas pela L-025. Aproveitar carga por colaborador.

### Serviços de ponto

24. `app/ponto/propositor.py:364` — `dia_posicional_completo` — `_tzp.localdate(b.timestamp)` — Seleção de marcas pertencentes ao dia examinado para completude posicional. Tem PK e carga de dias vizinhos em `:359-364`. Consumidor `turnos_abertos_de`, `app/chamados/reconciliador.py:113-114`. **RED:** marcas reclamadas por D entram na completude de D mesmo após meia-noite, e marcas de um turno independente ficam fora. Risco de consulta por turno, pois o chamador usa `all(...)` sobre os turnos.

25. `app/ponto/services/cartorio.py:1419` — `_julgar_colab_corpo` — `_tz.localdate(_p.timestamp)` — Piso de adesão da primeira batida viva. Tem PK, `:1417-1418`. Consumidor classificação e lavra da célula em `:1726`. **RED:** primeira marca de madrugada reclamada pela véspera dá o piso D e a ausência de batidas vivas continua levando ao ramo próprio de adesão, `:1425`. Usar a carga histórica do ato, preservando a impressão e os julgamentos do cartório.

26. `app/ponto/services/credito_parcial.py:77` — `dia_do_periodo` — `timezone.localtime(p.entrada).date()` — Dia de débito de atraso para crédito de ausência parcial. Recebe período, sem PK. O chamador dispõe de `resultado.dia_da_jornada`, mas atualmente passa apenas `resultado.periodos`, `app/ponto/services/fechamento.py:1265`. **Dinheiro direto:** crédito utilizado reduz `fechamento.horas_atraso`, `:1267-1268`. **RED:** crédito de D abate atraso do segmento de D iniciado após meia-noite, sem consumir crédito de D+1. Transmitir o mapa existente elimina consultas por período.

27. `app/ponto/services/dia_pago.py:132` — `_dia_de` — `timezone.localtime(p.entrada).date()` — Dia de rubrica do período quando falta o mapa. Recebe período sem PK. Já lê `mapa[id(p)]` em `:127-131`. Consumidores `lavrar`, `:198`, `:250`, `:262`, `:276`, e **gate/testemunha TXT** em `app/folha/porta_export.py:108` e `:346`. **RED:** período após meia-noite atribuído a D conserva todas as rubricas na linha D, inclusive folga e feriado. A origem de um período antigo sem mapa precisa ser demonstrada, e a PK nesses casos está [nao verificado]. Usar o mapa sem query adicional.

28. `app/ponto/services/esmeril_espelho.py:181` — `assinaturas_do_colab` — `timezone.localtime(p.entrada).date()` — Dia de ocorrência A1, atraso ou antecipada maior que 180 minutos. Tem resultado do motor em `:175-176`, com mapa por `id(p)`. Consumidor A1 em `:183-184` e `anomalias_do_colab`, `:206`. **RED:** três períodos iniciados em madrugadas referentes a três jornadas anteriores aparecem nos três dias julgados em A1. Diagnóstico, sem consulta adicional.

29. `app/ponto/services/esmeril_espelho.py:188` — `assinaturas_do_colab` — `timezone.localtime(p.entrada).date()` — Dia de ocorrência A6, repetição de HE. Mesmo resultado e identidade do período. Consumidor A6 em `:189-191`, API em `app/api/views_mensageria.py:1825`. **RED:** três ocorrências de HE aparecem nas jornadas respectivas, inclusive a cauda após meia-noite, conservando os minutos. Sem consulta adicional.

30. `app/ponto/services/fechamento.py:253` — `apurar_por_fatia` — `_data_local(b.timestamp)` — Alimentação física da fatia e seleção por vigência. Tem objetos e PKs. A projeção participa tanto do pad quanto do filtro de dias donos em `:384-397`. Consumidores fechamento em `:991` e espelho em `app/ponto/services/espelho.py:1221`. **Dinheiro e competência. RED:** dois vínculos sucessivos, par de D que fecha em D+1 e par independente de D+1, cada qual apurado uma vez. Preservar carga física para o julgamento, distinguindo-a da atribuição de jornada. Consultar o histórico por batida ou por fatia é risco de N+1 e de respostas diferentes nas fronteiras.

31. `app/ponto/services/fechamento.py:1031` — `recalcular_fechamento_mes` — `timezone.localtime(b.timestamp).date()` — Dia com marca que ficou fora da cobertura de qualquer fatia. Tem PK. Consumidor `_dias_orfaos`, `:1033-1034`, que aciona apuração complementar. **Dinheiro direto. RED:** saída após a meia-noite de turno já coberto por D não cria um falso dia órfão em D+1. Um dia efetivamente sem vínculo continua identificável. Usar mapa em lote antes da seleção.

32. `app/ponto/services/fechamento.py:1077` — `recalcular_fechamento_mes` — `timezone.localtime(_p_orf.entrada).date()` — Dia do período na apuração complementar. Tem período, e o resultado `_r_orfa` disponível em `:1066`. **Dinheiro direto:** alimenta `_orfaos_por_dia` e `_min_orfaos`, `:1078-1081`. **RED:** dois segmentos pertencentes a D somam somente ao dia órfão D, sem duplicar horas de dias vizinhos já cobertos. Ler `_r_orfa.dia_da_jornada[id(_p_orf)]`, evitando consultas adicionais.

33. `app/ponto/services/fechamento.py:1958` — `_so_a_data` — `timezone.localtime(quando).date()` — Normalização civil de datetime aware, usada também em eventos com dias de turno próprios. Recebe instante ou data. `competencias_do_fato` consome em `:1984-1989`; `recalcular_na_revisao` reúne explicitamente o dia físico e os dias do fato em `:2355`. **RED:** saída de madrugada na fronteira da competência conserva as duas competências da revisão. A PK e os dias julgados já chegam pelos chamadores de revisão, `app/ponto/registro_batida.py:413-420`.

34. `app/ponto/servic

[truncado em 20000 de 39096 caracteres]

## 18/12 14:17 · sessao 3d2c850298ab · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Construção c72 entregue, com as decisões D12–D17 implementadas.

O [r.md](</home/ronald/wt-codex-intervalo-pre-assinalado-contrato-135652/app/r.md:1>) contém os sete REDs esperados, os sete mutantes em diff e o saldo de produção contra a main.

A sintaxe dos cinco arquivos e o contexto dos mutantes foram conferidos. Execução dos testes e certificação pelo Code permanecem [nao verificado]. [nao verificado]

Perguntas de lei: 0, conforme o brief.

## 18/12 14:16 · sessao 8397c63791ca · O317 · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: REDESENHAR a composicao dos efeitos na origem | onde: app/ponto/services/fechamento.py:636

O LAÇO está caracterizado. Os dois verificadores apontam `fechamento.py`, e os bloqueios subiram de 2 para 3. A condição da PARADA 3(c) foi satisfeita. `x_2_verif_b11.md:1`, `x_1_verif_f5.md:1`, `CLAUDE.md:211-220`.

## 1. PRONTO da O317

O registro atualizado de 18/12 estabelece literalmente **“uma lavra por pessoa e competencia em todos os caminhos”**. A fatia 1/2, exportada, consta como pousada. A fatia 2/2 abrange a aberta e a lavra da célula, incluindo a recuperação de grade incompleta e as alterações de ausência ou CCT entre callbacks. `x_6_backlog.txt:1`.

O BACKLOG da cópia ainda contém a formulação anterior, centrada no `materializar_passivo_validado --apply`. `app/docs/BACKLOG.md:1809`.

**O que a candidata já entrega pelo código:**

- Publicação da cobertura condicionada à grade completa, à diária motor e ao sucesso do oráculo aplicável. `app/ponto/services/fechamento.py:1777-1798`.
- Identificação da lavra por empresa, colaborador e competência, com tratamento de savepoints revertidos. `app/ponto/services/fechamento.py:1054`, `app/ponto/services/efeito_mensal.py:83-113`.
- Conferência da cobertura depois dos vetos da GUARDA. `app/ponto/services/fechamento.py:1345-1353`.
- Testes específicos para grade incompleta, ausência e CCT alteradas entre efeitos. `app/chamados/tests/test_o317_b1_lavra_unica.py:903-921,1061-1130`.

A execução independente desses testes e o cumprimento universal do PRONTO estão [nao verificado]. [nao verificado]

**O diff excede o PRONTO em dois pontos:** altera o contrato de baixa financeira do consumidor durável entre atos independentes e acrescenta atomicidade integral ao comando de correção retroativa. A exigência adicional de rollback integral está explícita no D12. `app/chamados/reconciliador.py:1652-1663`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165`, `app/chamados/tests/test_o317_b1_lavra_unica.py:1617-1654`.

## 2. A fotografia tem fim demonstrável?

**Duas voltas documentadas encontraram omissões de insumos.**

| Volta | Insumos omitidos |
|---|---|
| b11 | Ausência e CCT. A prova comparava somente janela e feriados. `x_2_verif_b11.md:1` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1061-1130` |
| f5 | Recusas de HE revogadas e certeza histórica da escala, A2/A8. `app/ponto/services/fechamento.py:700,754-755` · `app/ponto/motor_calculo_v2.py:1585-1589` · `app/ponto/calculador/regras.py:398-431` |

A f5 também registra correções da seleção de batidas e do catálogo efetivo. São outras divergências da fotografia em relação aos leitores financeiros, com testemunhas próprias. `app/chamados/tests/test_o317_b1_lavra_unica.py:1508-1561`.

A fotografia mantém uma relação manual de autoridades independente dos carregamentos do motor. O D11 chega a exigir que a fotografia permaneça igual depois da inserção de histórico distante, embora a certeza da escala consulte o histórico completo. `app/ponto/services/fechamento.py:636-717`, `app/chamados/tests/test_o317_b1_lavra_unica.py:1488-1506`, `app/escala/services/escala_certa.py:38-51`, `app/ponto/turnos.py:3158-3225`.

**A completude dessa lista está [nao verificado].**

### Sinais que já existem

| Sinal | Alcance comprovado |
|---|---|
| `EfeitoMensalDeUmDia` | Declara colaborador e dia. O E4B já sabe reconhecer e consumir esse efeito. `app/ponto/services/efeito_mensal.py:12-18`, `app/chamados/services/foto_e4b.py:69-95` |
| Transação | Identifica os registros sobreviventes ao rollback. `app/ponto/services/efeito_mensal.py:43-65,105-113` |
| `EventoCelula` | Identifica o fato da célula e sua baixa financeira. `app/escala/models.py:2006-2030` |
| `derivado_em` | Marca a projeção mensal invalidada em determinadas portas. A invalidação pode falhar e ser absorvida. `app/ponto/services/fechamento.py:2256-2311` |

Esses sinais permitem **agrupar solicitações antes da lavra**, dentro de uma fronteira causal comprovada. O mesmo ato, distribuído entre callbacks e commits, pode alterar a própria ata. O R36/R37 exige duas lavras justamente nessa situação. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.

Um carimbo existente que certifique universalmente a estabilidade dos insumos entre transações está [nao verificado].

## 3. Classificação dos bloqueios e menor cura

### B1 — PRONTO não cumprido, com risco introduzido pela supressão

A candidata pode dispensar uma lavra necessária porque sua fotografia desconhece autoridades financeiras efetivamente consultadas. Isso mantém o bloqueio pelo PRINCÍPIO, independentemente da reprodução de prejuízo financeiro em produção, que está [nao verificado]. `CLAUDE.md:162-170`, `app/ponto/services/fechamento.py:700,739-755`.

A menor correção pontual seria compartilhar a carga de HE do motor e a resposta efetiva do juiz da escala. `app/ponto/motor_calculo_v2.py:1585-1589`, `app/escala/services/escala_certa.py:38-51`.

A cura estrutural escolhida é reunir as demandas pela chave da competência antes da execução do escritor, aproveitando a declaração de efeitos já existente. A composição precisa respeitar os efeitos síncronos obrigatórios, a REGEN e os fatos posteriores. `app/ponto/services/efeito_mensal.py:12-18`, `app/ponto/services/fechamento.py:2438-2517`, `app/ponto/portas/celula.py:1503-1553`, `app/docs/LEIS.md:59,65`.

### B2 — Regressão criada pela volta

A candidata transforma uma grade incompleta ou uma recusa de procedência do oráculo em motivo para repetir uma lavra cuja escrita financeira já aconteceu. `app/chamados/reconciliador.py:1652-1663`, `app/ponto/services/fechamento.py:1761-1798`.

**Menor cura:** restaurar no consumidor independente a condição `if lavrados or veto == 'competencia_entregue'`. Preservar a comprovação de cobertura dos pedidos originados no mesmo ato. `app/chamados/reconciliador.py:1652-1663`, `app/ponto/portas/celula.py:1540-1553`.

A main volta a baixar o pedido segundo o contrato anterior. A insuficiência antiga desse contrato quanto à grade permanece saldo identificado pela b11. A alteração pode ser retirada sem abandonar o PRONTO da lavra única. `x_3_producao.diff:1-24`, `app/docs/BACKLOG.md:1809`, `x_6_backlog.txt:1`.

### B3 — Regressão criada pela volta

O novo atomic retém a trava do vínculo durante a aquisição posterior de Empresa e Colaborador, invertendo a ordem do Plano de Folgas. Também permite que um push já emitido sobreviva ao rollback da correção. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165,212-248`, `app/ponto/portas/celula.py:269-281`, `app/escala/views_plano_folgas.py:115-124`, `app/ponto/management/commands/detectar_ausencias.py:790-799`.

**Menor cura:** retirar o atomic externo acrescentado ao comando e restaurar as fronteiras transacionais anteriores. Se o agrupamento integral do comando exigir atomicidade, sua entrada deve adquirir as travas na ordem Empresa → Colaborador → Vínculo e condicionar o push ao commit. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165-166`, `app/escala/views_plano_folgas.py:115-124`.

A contagem de uma lavra por competência nesse comando continua sendo obrigação de certificação. Seu cumprimento após retirar o atomic está [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:1617-1654`.

## 4. REDs do redesenho

Pela L-110 e pela L-114, os casos devem certificar a regra financeira e a contagem de escrituras pelas portas operacionais. `app/docs/LEIS.md:138,159`.

| Caso RED | Exigência |
|---|---|
| Passivo aberto e exportado, incluindo competência vizinha | Uma lavra mensal e diária por chave, retrato preservado e pedido vizinho entregue. `app/chamados/tests/test_o317_b1_lavra_unica.py:139-238,755-765` |
| Grade ou diária falha na primeira tentativa | Recuperação efetiva na seguinte, sem supressão prematura. `app/chamados/tests/test_o317_b1_lavra_unica.py:767-784,903-921` |
| HE revogada e histórico altera A2/A8 | Rubrica conforme a autoridade financeira, mesmo com fotografia local igual. `app/ponto/motor_calculo_v2.py:1585-1589,1652`, `app/ponto/calculador/regras.py:398-431` |
| Ausência, CCT ou ata mudam entre efeitos | Lavra posterior incorpora o fato novo. Julgamento adiado que conserva os insumos exige uma única lavra, testemunha R37 ainda faltante. `app/chamados/tests/test_o317_b1_lavra_unica.py:1061-1130,1226-1255` |
| Consumidor durável independente | Baixa anterior preservada diante de grade incompleta ou recusa de procedência. Falha financeira efetiva mantém possibilidade de recuperação. `app/chamados/reconciliador.py:1645-1664` |
| Correção retroativa concorrente com Plano de Folgas | Ausência de inversão de travas, contagem correta das lavras e nenhum push correspondente a alteração revertida. `app/escala/views_plano_folgas.py:115-124`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:240-248` |

Execução dos novos REDs [nao verificado].

### Cruzamento com INTERVALO-PRE-ASSINALADO-CONTRATO

As obras compartilham o escritor que materializa a intrajornada indenizada e a grade. `app/ponto/services/fechamento.py:1487,1502-1538`.

O redesenho da O317 deve permitir que a INTERVALO altere sua regra financeira sem exigir manutenção de uma segunda relação manual de insumos. O RED combinado deve conferir a pré-assinalação pela L-031/L-032 e a lavra única. Também deve incluir o corte do turno de até quatro horas sem pausa batida nem horário cadastrado. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

A ORDEM VIVA coloca O317 antes de INTERVALO. O conflito textual entre as candidatas está [nao verificado]. `app/docs/BACKLOG.md:9,2010,2903`.

## 5. Decisão pela lei viva

**REDESENHAR**, retirando as ampliações responsáveis por B2 e B3 e preservando o PRONTO integral da fatia 2/2. A redução apenas à exportada repetiria a fatia já pousada e deixaria a aberta e a célula por entregar. `x_6_backlog.txt:1`, `CLAUDE.md:162-180`.

A medida exigida pelo corte LACO-MEDE-IMPACTO continua pendente. O laço anterior mediu 43 colaboradores expostos e 0,34 minuto de motor em leitura. Colaboradores efetivamente afetados e minutos de folha exportada errados estão [nao verificado]. Portanto, não está demonstrada a condição para reduzir pelo limite de impacto. `x_4_laco_b1.md:7`, `app/docs/CORTES.md:706`.

O rumo técnico está decidido. A medida de impacto deve preceder sua execução, conforme esse corte. A L-001, a L-007 e o PRINCÍPIO já respondem à questão de desenho. `app/docs/LEIS.md:59,65`, `CLAUDE.md:162-180,195-220`.

**DECIDIDO PELA LEI L-001, L-007 e CLAUDE.md PRINCIPIO, PARADA 3(c): REDESENHAR | contestavel**.

## 18/12 14:15 · sessao 3a30bbf4b61b · - · - · origem=Ronald (tmux)

**B1 — Entrega do PRONTO ainda incompleta.** A fotografia enumera os insumos separadamente da carga financeira. Duas voltas documentadas apresentam omissões: b11, com ausência e CCT, e f5, com recusa de HE revogada e certeza histórica da escala. A suficiência dessa enumeração permanece [nao verificado]. `app/ponto/services/fechamento.py:663-717,741-755` · `app/ponto/motor_calculo_v2.py:1585-1589,1637-1654` · `app/ponto/calculador/regras.py:398-431`

A menor correção local seria compartilhar a consulta financeira de HE e a resposta efetiva do juiz da escala. A L-097 já determina expressamente a união das decisões vigentes com as recusas do sistema. `app/docs/LEIS.md:117` · `app/escala/services/escala_certa.py:38-51`

Existem sinais para **redesenhar a composição dos efeitos**:

- `EfeitoMensalDeUmDia` declara colaborador e dia. O E4B já reconhece esse efeito e consegue consumi-lo dentro do ato, validando a competência. `app/ponto/services/efeito_mensal.py:12-18` · `app/chamados/services/foto_e4b.py:69-95` · `app/ponto/services/fechamento.py:2523-2542`
- A fila transacional registra sobrevivência ao rollback. A identidade do ato continua válida mesmo com mutações intermediárias, como demonstra R36/R37, que exige duas lavras quando a ata muda. `app/ponto/services/efeito_mensal.py:43-65,83-113` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`
- `derivado_em` já expressa invalidação da projeção, mas sua atualização pode falhar e a edição de CCT grava diretamente o sindicato. Um carimbo universal dos insumos permanece [nao verificado]. `app/ponto/services/fechamento.py:2256-2277,2294-2311` · `app/core/views_config.py:305-324`

**REDESENHAR** o agrupamento das solicitações na origem, antes da lavra definitiva, usando a identidade dos efeitos sobreviventes e a chave da competência. A equivalência entre estados de transações distintas permanece [nao verificado]. `app/ponto/services/fechamento.py:2438-2448,2474-2495`

REDs exigidos pela regra incluem HE revogada com alteração da rubrica financeira, mudança histórica de A2/A8 com foto local conservada, julgamento adiado que mantém a ata, falha transitória de grade e alterações de CCT ou ausência entre efeitos. Execução e ocorrência em produção [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:903-921,1061-1130,1167-1185,1226-1255,1488-1506`

_4267 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
