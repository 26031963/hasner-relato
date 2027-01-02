# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 00:29** · publicado em **02/01/2027 00:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 00:29 · sessao 5bc87572c22a · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construtor do lote 2, com RED primeiro | onde: app/templates/ferias/saldo.html:46

Os cinco lugares continuam abertos. Todos podem ser fechados sem tocar em `models.py`. A simulação do DP também precisa acompanhar a correção do FE09. (`app/templates/ferias/saldo.html:46`, `:70`, `app/ferias/services.py:695`, `:889`, `app/ferias/views.py:65`, `app/relatorios/services.py:319`, `app/ferias/management/commands/listar_ferias_dp.py:100`.)

Os anexos foram consultados pelo texto fornecido na pergunta. Seus arquivos não estavam disponíveis na cópia. A identidade do commit não pôde ser confirmada por Git. Nenhum teste foi executado e nenhuma escrita foi realizada. [nao verificado: execução dos testes e identidade do commit] [nao verificado]

## 1. Mapa dos cinco lugares

| Lugar | Conta de hoje | Juiz de destino | Medida fornecida |
|---|---|---|---|
| FE05 | `saldo.html:46` | `models.py:235` — `pode_agendar` | Igual por construção |
| FE08 | `saldo.html:70` | `models.py:342` — `pode_cancelar_em` | 0 diferenças, 3 iguais |
| FE07 | `services.py:889` | `models.py:247` — `pode_excluir` | 0 diferenças, 561 iguais |
| FE25 | `views.py:65`, `relatorios/services.py:319` | `models.py:257` — `vencendo` | 0 diferenças, 39 iguais |
| FE09 | `services.py:695` | `models.py:353` — `pode_corrigir_concluida` | Concorrência não medida |

Caminhos da tabela relativos a `app/ferias/`, exceto os templates em `app/templates/ferias/` e o PDF em `app/relatorios/`. Medidas do anexo `x_2_lista_3112.md:26`, `:31`, `:32`, `:34`, `:46`.

**Lugares já curados:**

- FE05 na seção do colaborador, que consulta `p.pode_agendar`. (`app/templates/ferias/_secao_colab.html:57`)
- FE08 na mesma seção, que consulta o resultado calculado pela view com o dia recebido. (`app/ferias/views.py:846`, `app/templates/ferias/_secao_colab.html:159`)
- FE07 na oferta do botão Excluir. (`app/templates/ferias/_secao_colab.html:100`)
- FE25 no contador principal e no relatório CSV de férias a vencer. (`app/ferias/views.py:37–38`, `app/relatorios/views.py:429–430`)
- FE06 na proposta de agendamento pela IA. (`app/core/views_ia.py:594–601`)

## 2. FE05 — Agendar e a guarda

Trocar a condição do botão por `{% if p.pode_agendar %}`. A propriedade retorna exatamente a condição atualmente escrita no template. (`app/templates/ferias/saldo.html:46`, `app/ferias/models.py:235–236`)

A lista `PASSIVO_RECALCULO_PIRAMIDE` tem uma única pendência, a FE05. Deve terminar como `()`. (`app/core/juizes.py:2127–2131`)

Os dois testes que precisam de adaptação são: [nao verificado]

- `test_M3_template_volta_ao_predicado_proprio`. Substituir a leitura do template real por uma pequena string contendo o predicado antigo e seu `endif`. Preservar as verificações do template curado, do defeito reintroduzido e da exceção morta. (`app/core/tests/test_piramide_dos_juizes.py:408–422`)
- `test_M3_catraca_morde_segundo_sitio_e_excecao_morta`. Usar a mesma condição antiga como texto do próprio teste. Continuar exigindo uma ocorrência inicial, uma ocorrência adicional detectada e a detecção da exceção morta. (`app/core/tests/test_piramide_dos_juizes.py:451–466`)

O detector continua reconhecendo o predicado duplicado, inclusive quando o passivo está vazio. (`app/core/management/commands/gerar_diagrama.py:1115–1124`, `:1150–1162`)

## 3. FE08 — Cancelar

Hoje a tela oferece Cancelar para qualquer agendamento com estado `agendado`. O juiz exige também que a data de início seja posterior ao dia recebido. (`app/templates/ferias/saldo.html:70`, `app/ferias/models.py:336–343`)

O caminho mais curto é reutilizar `_contexto_secao_ferias`, passando `_hoje_ferias(request)`, e consumir `p.ags_no_dia` e `ag.cancelavel_no_dia` no template de saldo. (`app/ferias/views.py:16–20`, `:108–129`, `:833–848`)

| Consultas adicionais por agendamento | Hoje | Depois |
|---|---:|---:|
| Julgamento do botão Cancelar | 0 | 0 |

Os agendamentos já são carregados com `prefetch_related`, e o juiz consulta somente campos do objeto. O total efetivo de consultas da requisição precisa ser confirmado no teste. (`app/ferias/views.py:119–121`, `:836–846`, `app/ferias/models.py:336–343`)

**Achado de escopo:** o escritor do cancelamento comum já barra concluídos e cancelados sob trava, mas ainda admite agendados cuja data passou e agendamentos em gozo. O aval deste lote pede a cura do botão. Registrar essa diferença separadamente. (`app/ferias/services.py:661–676`, `app/ferias/models.py:307–308`, `x_1_aval.txt:7`)

## 4. FE07 — Excluir ciclo

O escritor conta somente `agendado`, `em_gozo` e `concluido`. O juiz considera impeditivo qualquer agendamento cujo estado seja diferente de `cancelado`, incluindo um estado irregular vazio. (`app/ferias/services.py:889–891`, `app/ferias/models.py:247–248`)

Depois de adquirir `_travar_periodo`, perguntar `vivo.pode_excluir`. Somente na recusa, contar os agendamentos não cancelados para preencher a mensagem existente:

> Periodo tem %d agendamento(s) ativo(s) — cancele antes de excluir.

A contagem serve à mensagem. A decisão pertence à propriedade. (`app/ferias/services.py:887–894`, `app/ferias/models.py:247–248`)

**Travas:**

- Agendamento existente, período aquisitivo, ausência, nessa ordem. (`app/ferias/services.py:636–658`)
- Criação de agendamento e exclusão de ciclo disputam a mesma trava do período. Se a criação gravar primeiro, a exclusão precisa enxergar o agendamento recém-gravado. (`app/ferias/services.py:575–594`, `:881–894`)
- Criação e edição de vários ciclos usam primeiro a trava consultiva do colaborador, depois os ciclos em ordem de PK. (`app/ferias/services.py:471–487`)
- Quando a exclusão é permitida, conservar o `delete()` individual, que limpa a ausência vinculada ao agendamento. (`app/ferias/services.py:892–894`, `app/ferias/models.py:453–456`)

## 5. FE25 — Lista e PDF a vencer

O juiz considera vencendo um período adquirido pela situação calculada, com saldo e limite dentro da janela de 60 dias. Um período com limite anterior a hoje está vencido. (`app/ferias/models.py:99–106`, `:251–263`)

Na lista, aplicar os filtros atuais de empresa e posto, preservar a ordenação e consultar `vencendo` antes do corte de 300. O filtro de estado gravado deve sair. (`app/ferias/views.py:62–76`)

No PDF, aplicar o mesmo juiz antes de formar `periodos` e calcular `total`. O PDF já percorre todos os registros selecionados da empresa e informa esse total. (`app/relatorios/services.py:312–323`, `:339`, `:369–379`)

**Quem está depois das 300?** Um período válido que hoje fica na posição 301 pode entrar na lista quando um dos anteriores for recusado pelo juiz. O contador principal já consulta o juiz sobre o universo inteiro. O PDF de gestão também pode incluir esse período, pois não tem o corte de 300. (`app/ferias/views.py:37–38`, `:76`, `app/relatorios/services.py:322–323`)

O dado fornecido registra 39 iguais. Quantos períodos existem além do limite da tela e quantos mudariam de posição em produção estão [nao verificado].

Existe ainda uma diferença de recorte entre lista e PDF. O botão do PDF encaminha empresa e situação, enquanto a lista também aceita posto. Fica fora do lote. (`app/templates/ferias/lista.html:63–70`, `app/ferias/views.py:74–75`, `:767–776`)

## 6. FE09 — Corrigir férias concluídas

A view faz a pergunta correta antes de chamar o escritor. O escritor relê o agendamento sob trava, porém, quando recebe `permitir_concluido=True`, recusa somente o estado cancelado. (`app/ferias/views.py:439–452`, `app/ferias/services.py:695–696`)

A cura cabe imediatamente depois de `_travar_agendamento` e antes da primeira alteração do saldo:

```python
if permitir_concluido and not vivo.pode_corrigir_concluida:
    raise AgendamentoNaoCancelavel(vivo.status)
```

A exceção existente transporta o estado encontrado sob trava. Isso preserva seu contrato com os outros chamadores. (`app/ferias/services.py:599–612`, `:696–706`)

Frase proposta para a recusa concorrente:

> As férias mudaram e já não estão concluídas. Atualize a tela. Nada foi alterado.

Hoje, a recusa passa por `except AgendamentoNaoCancelavel`, que responde que já estava cancelado. `_resp` devolve a seção atualizada via HTMX ou chama `resposta_acao` para voltar ao saldo. (`app/ferias/views.py:431–435`, `:456–457`)

**Cuidado com a escrita na resposta:** a renderização da seção chama `sincronizar_status` dos períodos, que pode gravar. Para a nova recusa concorrente, o próprio `resposta_acao` pode entregar o toast HTMX com HTTP 204 ou o redirecionamento convencional, evitando essa sincronização dentro do POST recusado. A trilha normal de recusa continua disponível. (`app/ferias/views.py:839–840`, `:872–879`, `app/ferias/services.py:398–402`, `app/core/respostas.py:164–192`)

Outros chamadores de `executar_cancelamento_admin`:

- Cancelamento individual do admin. (`app/ferias/views.py:398`)
- Cancelamento em massa. (`app/ferias/views.py:618`)
- Simulação do DP. (`app/ferias/management/commands/listar_ferias_dp.py:100`)
- Testes de cancelamento, realinhamento, exclusão e integração com ausências. (`app/ferias/test_cancelar_2x.py:121`, `:156`, `app/ferias/test_hj090_um_juiz.py:99`, `:141`, `app/ferias/test_hj090_volta5.py:70`, `app/ponto/tests/test_abono_a4_portas.py:672`)

## 7. Comando `listar_ferias_dp`

A simulação passa `permitir_concluido=True` para todos os históricos futuros não cancelados, inclusive os agendados e em gozo. (`app/ferias/management/commands/listar_ferias_dp.py:62`, `:77–86`, `:100`)

Trocar o argumento para `permitir_concluido=ag.pode_corrigir_concluida`. As demais férias continuam passando pelo cancelamento administrativo comum. (`app/ferias/models.py:346–357`, `app/ferias/management/commands/listar_ferias_dp.py:100–108`)

A simulação continua restrita à sombra, consulta o juiz do agendamento normal e desfaz a transação. (`app/ferias/management/commands/listar_ferias_dp.py:52–53`, `:98–116`)

## 8. Models e rito

**Zero linha em `app/ferias/models.py`.** Os cinco juízes já existem. A recusa do FE09 também pode aproveitar a exceção existente. (`app/ferias/models.py:235`, `:247`, `:257`, `:342`, `:353`, `app/ferias/services.py:609`)

O arquivo está expressamente classificado como mão única de dinheiro. De toda forma, este lote exige opus final pela concorrência e pelo aval específico. (`bin/mao_unica.py:29–31`, `.claude/skills/cura-e-selos/SKILL.md:50–57`, `x_1_aval.txt:17`)

## 9. Quem mais lê

| Consumidor | Conferência |
|---|---|
| Aplicativo do colaborador | Lista os agendamentos registrados. POST recusado com 405. (`app/api/views.py:2195–2228`) |
| Copiloto administrativo | Consulta o juiz do agendamento e usa a porta de escrita. (`app/core/views_ia.py:600`, `:738–750`) |
| Robô de mensageria | Recebe o número de férias a vencer da API e o repassa. (`app/api/views_mensageria.py:919–922`, `:965–974`, `mensageria/nucleo/ferramentas.py:1095–1113`) |
| Relatório de férias a vencer | HTML e CSV já perguntam a `vencendo`. (`app/relatorios/views.py:429–444`) |
| Mapa e ADR | Declaram a autoridade dos modelos e registram a duplicação FE05. (`app/docs/MAPA/ausencia-ferias.md:13–45`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:45–51`) |

**Achado adicional no robô:** `periodos_vencendo` ainda seleciona pelo estado gravado `adquirido`, reproduzindo a divergência do FE25. Tem dois leitores na API de mensageria. Registrar para a fila, pois esse lugar não consta do lote autorizado. (`app/ferias/services.py:256–270`, `app/api/views_mensageria.py:921`, `:1066`, `x_1_aval.txt:7`)

### Testes existentes que exigem atenção [nao verificado]

- Os dois testes M3 falham por dependerem do template antigo após sua cura, por inspeção das asserções. (`app/core/tests/test_piramide_dos_juizes.py:412`, `:461`)
- O selo 3 exige que a remoção do predicado e a retirada da pendência aconteçam juntas. (`app/core/tests/test_piramide_dos_juizes.py:166–172`)
- Preservar os testes de exclusão com agendamento vivo e somente cancelado. (`app/ferias/test_hj090_um_juiz.py:381–398`)
- Preservar a recusa do segundo cancelamento, inclusive pela porta das concluídas. (`app/ferias/test_cancelar_2x.py:144–161`)
- Preservar a justificativa obrigatória e a trilha de correção bem-sucedida. (`app/ferias/test_corrigir_concluida.py:69–87`)
- Preservar o selo de relação entre a API, o leitor de férias a vencer e a propriedade. (`app/ferias/test_services_leitura.py:61–65`)

Resultado efetivo da suíte [nao verificado]. [nao verificado]

## 10. Só registrar — Quem vê os botões sem direito

A página de saldo admite qualquer usuário autenticado com `ver_ferias`, além do próprio colaborador cujo saldo está sendo consultado. (`app/ferias/views.py:107–117`)

Por padrão, os setores Supervisão, DP e TI recebem tanto `ver_ferias` quanto `editar_ferias`. Superusuários ativos também têm ambas as ações. As permissões efetivas podem variar por conta e grupo. (`app/colaboradores/mixins.py:348–365`, `:391–433`)

Assim, os usuários afetados são:

- O próprio colaborador sem `editar_ferias`, quando possui períodos ou agendamentos que satisfazem as condições de exibição.
- Qualquer conta com `ver_ferias` e sem `editar_ferias`.

As duas portas exigem `editar_ferias`, e a de cancelamento também exige POST. (`app/templates/ferias/saldo.html:46–50`, `:70–76`, `app/ferias/views.py:289–291`, `:349–351`)

A sessão deve medir contas distintas nesses dois grupos, considerando os alvos efetivamente exibidos e os acessos à página. Os dashboards do colaborador já têm testes que exigem a ausência do link de saldo, embora a rota continue acessível ao titular. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37–55`, `app/ferias/urls.py:13`)

Quantidade de contas afetadas e acessos reais [nao verificado].

## 11. Perguntas de lei

Nenhuma pergunta de lei impede o lote.

Conferidos os princípios de juiz único, escritor único, teste pela regra, escopo literal e contador ligado ao universo, além das decisões sobre aparência e botão que oferece ação. (`CLAUDE.md:14–45`, `app/docs/LEIS.md:138`, `app/docs/LEIS-UI.md:12–25`, `:39–41`, `:203–206`)

O caso dos direitos dos botões fica registrado por determinação expressa do aval. A emenda da P4 consta do anexo fornecido. (`x_1_aval.txt:13–14`, `app/docs/CORTES.md:647`)

# BRIEF PARA O CONSTRUTOR

**OBRA PIRAMIDE-DOS-JUIZES — lote 2**

**PAPEL:** construtor. Teto de 40 linhas de produto e 90 de teste, somente linhas que entram. Duas voltas. RED primeiro, oito defeitos plantados, verificador Codex, guarda da pirâmide, suíte do comboio e opus final com APROVA-DIFF. (`x_1_aval.txt:17–20`) [nao verificado]

leitores:

```text
app/templates/ferias/saldo.html:46 — oferta de Agendar.
app/templates/ferias/saldo.html:70 — oferta de Cancelar.
app/ferias/views.py:108 — contexto do saldo.
app/ferias/views.py:65 — seleção de períodos a vencer.
app/ferias/views.py:37 — contador de períodos a vencer.
app/ferias/views.py:439 — oferta e guarda da correção concluída.
app/ferias/views.py:833 — contexto já servido pelos juízes.
app/relatorios/services.py:319 — seleção do PDF.
app/relatorios/views.py:430 — relatório já curado.
app/ferias/management/commands/listar_ferias_dp.py:100 — simulação.
app/api/views.py:2195 — registro de férias no aplicativo.
app/api/views_mensageria.py:921 — número de férias a vencer do robô.
app/core/tests/test_piramide_dos_juizes.py:166 — selo do recálculo.
app/core/management/commands/gerar_diagrama.py:1150 — detector.
app/docs/MAPA/ausencia-ferias.md:13 — autoridade do vencimento.
```

escritores:

```text
app/ferias/services.py:563 — cria agendamento.
app/ferias/services.py:661 — cancelamento comum.
app/ferias/services.py:679 — cancelamento administrativo.
app/ferias/services.py:711 — alteração concorrente de datas.
app/ferias/services.py:881 — exclusão de ciclo.
app/ferias/services.py:367 — sincronização do estado do período.
app/ferias/services.py:969 — sincronização do estado do agendamento.
app/ponto/services/ausencia.py:1756 — rejeição das ausências.
app/ferias/models.py:453 — remoção de agendamento e ausência.
app/ferias/views.py:460 — trilha de sucesso da correção.
```

decisoes:

- **L-1.** Ciclo adquirido com saldo positivo oferece Agendar pela propriedade `pode_agendar`. (`app/ferias/models.py:235`)
- **L-2.** Agendamento com início amanhã oferece Cancelar e um agendamento iniciado hoje ou antes não oferece, pelo dia entregue à view. (`app/ferias/models.py:336–343`)
- **L-3.** Ciclo com qualquer agendamento não cancelado, inclusive estado vazio, recusa exclusão sob trava com a mensagem existente. (`app/ferias/models.py:247–248`, `app/ferias/services.py:891`)
- **L-4.** Ciclo com somente agendamentos cancelados pode ser excluído pela porta existente. (`app/ferias/models.py:247–248`, `app/ferias/services.py:892–894`)
- **L-5.** Em 31/12, ciclo com saldo e limite em 29/12 fica fora da lista e do PDF de férias a vencer. (`app/ferias/models.py:99–106`, `:257–263`)
- **L-6.** A posição 301 pode entrar entre as 300 linhas visíveis quando o juiz recusar um predecessor. (`app/ferias/views.py:76`)
- **L-7.** Férias que estavam concluídas e passaram a agendadas antes da trava recusam a correção com mensagem própria, preservando saldo, datas, estado, ausências e trilha do ato concorrente. (`app/ferias/models.py:353–357`, `app/ferias/services.py:696–706`, `:738–748`)
- **L-8.** Na simulação, somente férias concluídas usam a autorização especial e todos os resultados continuam sendo desfeitos. (`app/ferias/management/commands/listar_ferias_dp.py:98–116`)

### Testes RED e controles [nao verificado]

1. **T1:** o passivo de recálculo precisa estar vazio e recolocar o predicado antigo produz uma ocorrência proibida. (`app/core/tests/test_piramide_dos_juizes.py:166`, `:408`)
2. **T2:** o saldo esconde Cancelar no dia de início, mostra no dia anterior e usa a data da view, com zero consulta adicional por agendamento. (`app/ferias/test_hj090_volta7.py:278–307`)
3. **T3:** ciclo com agendamento de estado vazio permanece integralmente gravado após tentativa de exclusão. (`app/ferias/test_hj090_um_juiz.py:381`)
4. **T4:** em duas conexões reais, a criação ganha a trava do período e a exclusão posterior preserva o ciclo e o novo agendamento. O caso regular é controle já protegido, e a variante com estado legado vazio faz o RED. (`app/ferias/services.py:575`, `:888`, `app/ponto/tests/test_abono_a4_portas.py:485–519`)
5. **T5:** a lista rejeita adquirido vencido, aceita adquirido pela regra mesmo com estado gravado atrasado e inclui o válido após 300 candidatos recusados. (`app/ferias/views.py:65–76`)
6. **T6:** o PDF entrega o total e os registros elegíveis pela regra, inclusive com estado gravado atrasado. (`app/relatorios/test_pdf_ferias.py:20–30`)
7. **T7:** duas conexões carregam a foto da concluída e uma corrige suas datas para o futuro enquanto a outra tenta cancelar pela porta da concluída. A segunda recebe recusa sem 500 e preserva o estado integral deixado pela primeira. Conferir HTMX e a resposta convencional. (`app/ferias/services.py:696–706`, `:724–750`, `app/ferias/views.py:452–457`)
8. **T8:** simular concluída, agendada e em gozo pela porta real, conferir o argumento utilizado, os vereditos apresentados e a restauração dos registros. (`app/ferias/management/commands/listar_ferias_dp.py:89–116`)

Os testes concorrentes devem usar `TransactionTestCase`, conexões independentes e espera observável pela trava. Há infraestrutura de ensaio com `pg_blocking_pids` na suíte. (`app/ponto/tests/test_abono_a4_portas.py:357`, `:485–519`)

### Oito defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| 1. Reintroduzir a condição própria de Agendar no template | T1 |
| 2. Mostrar Cancelar somente pelo estado gravado | T2 |
| 3. Excluir pela lista fechada dos três estados ativos | T3 |
| 4. Consultar `pode_excluir` antes da trava | T4 |
| 5. Restaurar o filtro de estado gravado a vencer na lista e no PDF | T5 e T6 |
| 6. Aplicar o corte de 300 antes de perguntar ao juiz | T5 |
| 7. Omiti

[truncado em 20000 de 21328 caracteres]

## 02/01 00:29 · sessao f577bda244f3 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e navegador | onde: app/ponto/services/geofence.py:105

Peça 2 construída na cópia, com o diff dentro dos dois tetos. A certificação permanece [nao verificado].

## Decisões

| Decisão | Implementação |
|---|---|
| V-1 | Leitura única em lote. `app/ponto/services/geofence.py:105` |
| V-2 | Universo de batidas, substituições e exclusão por histórico. `app/ponto/services/geofence.py:109` |
| V-3 | Medianas arredondadas, mínimos e concentração. `app/ponto/services/geofence.py:127` |
| V-4 | Quatro casos de apresentação. `app/ponto/services/geofence.py:137` |
| V-5 | Quadro, mapa, contagens e destaque de pessoa única. `app/templates/core/gestao_campo.html:23` |
| V-6 | Marca na lista, com leitura em lote. `app/core/views_gestao_campo.py:146` |
| V-7 | POST com CSRF, trava, confirmação e limite de 50 m. `app/core/views_gestao_campo.py:172` |
| V-8 | Porta única de cadastro e trilha estrita na transação. `app/core/views_gestao_campo.py:178` |
| V-9 | Releitura sob trava, impedindo a repetição do ato com o mesmo lugar. `app/core/views_gestao_campo.py:179` |
| V-10 | Recorte conferido antes e depois da trava. `app/core/views_gestao_campo.py:174` |
| V-11 | Endereço novo independente. Tetos dos testes elevados para 15 e 16 consultas. `app/core/urls.py:26`, `app/core/tests/test_gestao_campo.py:248` |
| V-12 | Comprovante assinado, vinculado ao posto. Gravação da mediana recalculada no servidor. `app/core/views_gestao_campo.py:164`, `app/core/views_gestao_campo.py:181` |

## Teto medido

Incluídos os arquivos novos na contagem.

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/ponto/services/geofence.py:105` | 52 |
| `app/core/views_gestao_campo.py:133` | 45 |
| `app/core/urls.py:26` | 1 |
| `app/templates/core/gestao_campo.html:23` | 33 |
| `app/static/js/gestao-campo-lugar.js:1` | 26 |
| **Produto** | **157/190** |
| `app/core/tests/test_gestao_campo.py:293` | 65 |
| `app/ponto/tests/test_lugar_da_equipe.py:1` | 92 |
| `app/core/tests/test_smoke_validar_posto.py:1` | 53 |
| **Testes** | **210/210** | [nao verificado]

## Dez defeitos a plantar

| Mutante | RED que deve detectá-lo |
|---|---|
| 1. Retirar a conferência do dono | `app/core/tests/test_gestao_campo.py:301` |
| 2. Retirar a segunda conferência do dono | `app/core/tests/test_gestao_campo.py:313` |
| 3. Calcular o lugar usando o pino anterior à trava | `app/core/tests/test_gestao_campo.py:324` |
| 4. Permitir validar novamente um pino já correto | `app/core/tests/test_gestao_campo.py:343` |
| 5. Retirar a exclusão pelo histórico de vínculo | `app/ponto/tests/test_lugar_da_equipe.py:68` |
| 6. Atribuir substituição ao posto da ficha | `app/ponto/tests/test_lugar_da_equipe.py:78` |
| 7. Incluir batida retirada | `app/ponto/tests/test_lugar_da_equipe.py:84` |
| 8. Ignorar o limite de 50 m | `app/core/tests/test_gestao_campo.py:336` |
| 9. Gravar também o raio recebido no POST | `app/core/tests/test_gestao_campo.py:343` |
| 10. Aceitar concentração de 6 em 10 | `app/ponto/tests/test_lugar_da_equipe.py:46` |

Variantes complementares do RED-CERTO incluem eliminar os casos a e b, reduzir os mínimos para nove batidas e dois dias, e excluir a igualdade de 70%. `app/ponto/tests/test_lugar_da_equipe.py:34`, `:40`, `:60`.

## Certificação pendente

- Caso de origem escrito para as duas cascas a 375 px. `app/core/tests/test_smoke_validar_posto.py:25`, `:27`. Execução [nao verificado].
- Sintaxe dos seis arquivos Python conferida por AST. Verificação JavaScript pendente por ausência de Node no ambiente. `app/static/js/gestao-campo-lugar.js:1`.
- A reavaliação seca atual recarrega o posto das ocorrências ligadas à batida. A medição com pinos propostos em memória merece conferência própria antes do pouso. `app/ponto/services/geofence.py:486`.
- RED na BASE, mutantes, suíte, concorrência em conexões distintas, tempo de abertura e números de produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/geofence.py:105, testemunha=batidas com posição e cadastro do posto, RED=app/ponto/tests/test_lugar_da_equipe.py:34 e app/core/tests/test_smoke_validar_posto.py:25, quem-mais-le=app/core/views_gestao_campo.py:133 e :152, app/ponto/signals.py:332, juizes novos=0, padrao=Single Writer Principle.

## 02/01 00:27 · sessao b0e2e575e611 · TEXTO-CRU-EM-COMANDO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: conferir texto literal na prova | onde: app/core/tests/test_smoke_texto_cru.py:21

**Bloqueio**

- A sonda conta ocorrências de `data-cru`. Um texto escapado duas vezes também satisfaz essa contagem. É preciso conferir o texto literal completo. app/core/tests/test_smoke_texto_cru.py:16-37.

**1. Conferência das onze telas**

- Cobrança, hora protegida. app/templates/chamados/partials/_js_cobranca.html:55.
- Gaveta genérica, mensagem de erro protegida. app/templates/core/_drawer_generico.html:62.
- Usuários AD, senha, codename e atributos protegidos. app/templates/core/config/usuarios_ad.html:319,368,371.
- Dashboard, foto, coordenadas, justificativas, distância, histórico, cadastro, origem, terminal, escala, posto e erro protegidos. app/templates/core/dashboard2.html:249-317.
- Painel operacional, quatro campos protegidos. app/templates/core/painel_operacional.html:369-371.
- TV, nome, inicial, tempo, empresa e contagens protegidos. app/templates/core/painel_tv.html:216-237.
- Calendário, tamanho convertido em número. app/templates/escala/folga_calendario_editar.html:114.
- Justificativas e Turnos abertos, filtro e nome protegidos. app/templates/ponto/fila_justificativas.html:68, app/templates/ponto/turnos_abertos.html:130.
- Espelho e Histórico, nomes, empresas e matrícula protegidos. app/templates/relatorios/espelho_lote.html:101-102, app/templates/relatorios/historico_chamados.html:170-173.
- A correspondência individual dos 42 lugares [nao verificado]. O dossiê fornecido não os enumera.
- Foto usa `this.src`, com armazenamento de arquivos, e mapa usa coordenadas numéricas. app/templates/core/dashboard2.html:249,254,328, app/core/views.py:1023,1042-1043, app/config/settings/saas.py:109.
- Os atributos `data-*` continuam disponíveis pelo `dataset`. app/templates/core/painel_operacional.html:376, app/templates/core/config/usuarios_ad.html:391, app/templates/relatorios/historico_chamados.html:179-180.

**2–4. Escape, carregamento e valores**

- Nenhum escape duplo encontrado nos caminhos JSON conferidos. app/core/views.py:1025-1056, app/relatorios/views.py:853-863, app/ponto/views.py:3358-3368.
- O `escapejs` da TV e dos Turnos protege a passagem inicial para JavaScript. app/templates/core/painel_tv.html:146-159, app/templates/ponto/turnos_abertos.html:78.
- As duas bases carregam `hxEsc` com `defer`. Seus consumidores examinados chamam a função em eventos ou respostas assíncronas. app/templates/base.html:83, app/templates/base_app.html:77, app/templates/core/dashboard2.html:229-244, app/templates/core/config/usuarios_ad.html:300-319, app/templates/relatorios/historico_chamados.html:161.
- A TV independente carrega a peça antes da montagem inicial. app/templates/core/painel_tv.html:7,339.
- O calendário monta durante a carga e dispensa `hxEsc`. app/templates/escala/folga_calendario_editar.html:114,140.
- `hxEsc(null)` retorna `''`; `hxEsc(0)` retorna `'0'`. app/static/js/hasner-ui.js:81-87. Datas e coordenadas continuam formatadas como antes. app/templates/core/dashboard2.html:217-226,253.

**5. Guarda e fila**

- Fila 1 — a guarda ainda perde variáveis locais, campos indiretos, ternários e expressões repartidas entre linhas. Exemplos atuais de valores controlados aparecem em app/templates/core/dashboard2.html:226, app/templates/core/painel_tv.html:194-197, app/templates/core/painel_operacional.html:369. Falso positivo atual [nao verificado]. A guarda pode acusar expressões seguras por desconhecer o destino do valor. app/core/tests/test_contract_template_bem_formado.py:124-142.
- Fila 2 — Inteligência, fora das onze telas, ainda precisa proteger valores textuais da tabela. app/templates/inteligencia/index.html:313-320, app/inteligencia/views.py:240.
- Fila 3 — matrícula nula no Histórico passa de `null` visível para vazio. O modelo admite nulo, embora a gravação normal atribua matrícula. app/templates/relatorios/historico_chamados.html:170-173, app/colaboradores/models.py:304,430-440. Ocorrência em produção [nao verificado].

**6–8. Filtro, provas e teto**

- `urlencode` preserva acentos e espaços na troca de empresa. O servidor recupera o parâmetro por `GET` e aplica os mesmos filtros reconhecidos. app/templates/ponto/fila_justificativas.html:68-72, app/ponto/views.py:1723-1737. Clique efetivo [nao verificado].
- Por leitura, os vermelhos detectam a ausência da cura pelos motivos esperados. As conferências antigas continuam presentes. app/core/tests/test_smoke_texto_cru.py:39-53, app/core/tests/test_contract_template_bem_formado.py:181-211.
- O teste antigo do calendário confere a edição e a gravação dos dias. app/escala/tests/test_smoke_clique_folga_calendario.py:423-430.
- Resultado dos nove defeitos plantados [nao verificado].
- Contagem manual do patch fornecido, 36/45 linhas de produto e 80/90 de teste. `git diff --numstat HEAD` [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

## 02/01 00:25 · sessao fe4ce69737c7 · O280 · leitura · origem=Code

RESUMO: achado | proximo: guardar 11a com os REDs abaixo e submeter nova volta ao Ronald | onde: app/ponto/calculador/he_diaria.py:165

**O280 — leitura do LAÇO**

Referências abreviadas: `C/` = `app/ponto/calculador/`, `T/` = `app/ponto/tests/`. Anexos `x_N` são os fornecidos no pedido.

## 1. Mesma classe? SIM

- Anterior: “A indenização e a espera ocupam 05–06; a união desconta apenas 60 e deixa outros 60 para a semana.” `x_2`, bloqueio 4.
- Atual: “A entrada antecipada já saiu do trabalho [...] `_retidos` retira mais 60 do trabalho normal.” `x_1`, bloqueio 1.

**Classe: perda da identidade dos minutos julgados, de sua destinação e da causa da indeterminação na passagem do dia para a semana e para o mês.** `C/he_diaria.py:165`, `C/ajustes_semanais.py:36,82`, `C/fechamento.py:63–67,93`.

O número de bloqueios caiu de 14 para quatro, mas o gatilho por classe independe dessa redução. `CLAUDE.md:222–227`.

## 2. Os quatro pontos são verdadeiros?

**Ponto 1 — CONFIRMA, nas quatro variantes numéricas.**

| Variante | Pela regra | Pelo código atual |
|---|---|---|
| Diurna | 5 × 528 − 2.520 = **120** | 120 − 60 = **60** |
| Noturna | 5 × 480 × 8/7 + 60 − 2.520 − 60 = **222,857** | 282,857 − 60 × 8/7 = **214,286** |
| Partida | 480 + 4 × 528 − 2.520 = **72** | 72 − 60 = **12** |
| Horista | 2.400 / 6 = **400** | (2.400 − 60) / 6 = **390** |

Regra: `app/docs/LEIS.md:117`, `app/docs/CORTES.md:4989,4997–5001`. Código: `C/pausa_janela.py:122–126`, `C/he_diaria.py:44–50,146–165`, `C/ajustes_semanais.py:27–40,95,159`.

- Diurna e partida: `fora_entrada=60`, mas `trabalho` já começa às 08h. `sem_aval=60`. `_retidos` procura esses 60 no fim do trabalho que sobrou e retira minutos normais. `C/pausa_janela.py:120–130`, `C/he_diaria.py:62–67,127–165`.
- Noturna: a entrada 21–22 permanece efetivamente trabalhada. A retenção procura os últimos 60 minutos, 06–07, que valem 68,571 legais. A recusa atingia 21–22, que vale 60. `C/noturno.py:17–28`, `C/he_diaria.py:44–50,165`, `C/ajustes_semanais.py:30–40`.
- Horista: a espera diária de 60 gera `pendentes` contendo trabalho normal. `_extras_do_dia` mede esse trecho e a fórmula do descanso desconta 60. `C/noturno.py:117–118`, `C/ajustes_semanais.py:121,159`.

**Ponto 2 — CONFIRMA.**

- 08–17 sem pausa = 540. Indenização conhecida = 60. Dobra possível = **480**. `C/intrajornada.py:46–61,85–89`, `T/test_v3_he_diaria_dos_julgados.py:78–83`.
- A consulta falha e o retorno antecipado de `he_diaria` publica 540 pendentes, antes de retirar o intervalo. `_dia` copia 540 para HE100 e seu subconjunto feriado. `C/he_diaria.py:102–111`, `C/fechamento.py:63–67`.

**Ponto 3 — CONFIRMA.**

- 22–06 menos 60 de pausa = 420 previstos. Saída 07h acrescenta 60 de relógio, todos noturnos pela prorrogação. Espera HE50 = 60 e espera HE50 noturna = **60**. `app/docs/CORTES.md:4991,4993`, `C/noturno.py:17–28`.
- `pendentes` contém 06–07. A composição transporta 60 para HE50 e deixa zero na espera noturna, embora a interseção já seja conhecida. `C/noturno.py:117–118`, `C/fechamento.py:59–67`.

**Ponto 4 — CONFIRMA.**

- 08–14 = 360 minutos, piso de 15. 08–14h30 = 390 minutos, piso de 60. A consulta falhou e o intervalo depende da decisão. Indenização possível de 15 ou 60, portanto sem valor definitivo. `app/escala/models.py:10–24`, `C/intrajornada.py:30–47`.
- `pendente_min=None`, `semana=None`. A semana incorpora a causa numa representação textual do dicionário, com data. O reflexo fica indeterminado, mas `_rubrica` não encontra a causa literal `decisão indisponível` e responde `duvida`. O estado correto é **consulta**. `C/he_diaria.py:145–149`, `C/noturno.py:115–118`, `C/ajustes_semanais.py:81–92,141–149`, `C/fechamento.py:39,93`.

### Portas de produção

| Ponto | Existe caminho para os fatos? |
|---|---|
| 1 | Sim. Cadastro de escalas, inclusive carga acima do limite mediante motivo, `app/escala/services/cadastro_tipo.py:392–426`; vínculo `app/colaboradores/views.py:483–532`; recusa `app/ponto/portas/he.py:187–237`. |
| 1, horista | Sim, por célula explicitamente trabalhada ou cadastro com `tipo_base='intermitente'`. O intermitente comum tem previsto zero, então a montagem artificial do teste exige essa condição adicional. `app/escala/models.py:1079–1082,1364`, `app/ponto/portas/celula.py:696,785–803`, `app/escala/services/cadastro_tipo.py:176–182`, `C/regras.py:386–387`. |
| 2 | Sim. Feriado e vínculo que trabalha no feriado; intervalo indenizável pode ser cadastrado pelo admin. `app/escala/models.py:164,1155,1665–1690`, `app/escala/admin.py:20–28`, `C/cadastro.py:76–87`. |
| 3 | Sim. Marcos noturnos, prorrogação e janela de saída são fatos representáveis. `app/escala/models.py:106–109`, `app/core/models.py:75`, `app/colaboradores/models.py:102`. |
| 4 | Sim. A diferença de piso é admitida pelo juiz e a falha de consulta tem caminho explícito. `app/escala/models.py:10–24,856`, `C/dia_e_pares.py:95–100`. |

As batidas têm a porta `registrar_batida`, e são carregadas e julgadas pelo motor em `app/ponto/registro_batida.py:171,230` e `C/dia_e_pares.py:76–103`. Nos pontos 2 e 4 uma falha real afeta a consulta do lote inteiro. `C/dia_e_pares.py:93–100`.

**Impacto para a ENTRADA-DE-OBRA (2):** 0 colaboradores pagos, 0 minutos pagos alterados, nenhuma competência, conforme `x_6`, IMPACTO, e a chamada de comparação em `app/ponto/management/commands/diff_calculador.py:74–78`. Incidência e minutos candidatos por competência **[nao verificado]**. O dado fornecido não contém ocorrências individuais dessas contraprovas.

## 3. A última volta criou algum deles?

| Ponto | Antes da volta |
|---|---|
| 1 | Já existia. A linha antiga de `x_5`, hunk final de `he_diaria`, já retinha `sem_aval` sobre `livres`. |
| Horista | **A afirmação de efeito novo é falsa.** A fórmula anterior, removida em `x_5`, também descontava `base+espera`: (2.400 − 60)/6 = 390. A volta mudou a origem dos 60 descontados; nesse caso o erro numérico permaneceu igual. `x_5`, hunk final de `ajustes_semanais`; `C/ajustes_semanais.py:159`. |
| 2 | Já existia antes da última volta. O ramo de feriado não foi alterado por `x_5`. `C/he_diaria.py:102–111`. |
| 3 | Já existia na composição anterior. `x_5` acrescentou os trechos pendentes e a divisão HE50/HE100, mas continuou sem transportar a espera noturna. `C/fechamento.py:63–67`. |
| 4 | Já existia. A volta resolveu a consulta quando há espera quantificada. A consulta com quantidade indeterminada continuou sem causa literal. `x_2`, bloqueio 7; `x_5`, hunk de `descanso_e_reflexo`. |

A data exata de nascimento de cada ramo anterior à 11a **[nao verificado]**.

## 4. Reduzir cabe no teto?

Em número líquido de linhas, há trocas conservadoras para os quatro pontos. No teto de linhas que entram pelo `numstat`, o cabimento de todas é **[nao verificado]**: o contrato contabiliza adições, inclusive substituições de linhas da BASE. `x_4`, TETO.

Estas são as trocas literais possíveis para uma redução. Devem ser consideradas conjuntamente.

```diff
--- a/app/ponto/calculador/noturno.py
+++ b/app/ponto/calculador/noturno.py
@@ -115,2 +115,2 @@
-        semana = None if any(t is None for t in indenizados) else TrabalhoSemana(
+        semana = None if any(t is None for t in indenizados) or (any(h.retidos for h in hes) and any(r.base and r.envelope[0] < r.base[0] for r in rs)) else TrabalhoSemana(
             trabalho,janela,_unir(t for ts in indenizados for t in ts),_unir(tolerados),'decisão indisponível' if 'decisão indisponível' in pendencias_he else rs[0].decisao)
--- a/app/ponto/calculador/he_diaria.py
+++ b/app/ponto/calculador/he_diaria.py
@@ -102,2 +102,2 @@
         if falhou or (folga and not (autorizada or feriado and certa)):
-            return _resultado(causa=duvida,campos=campos,pendente=_medida(trabalho),retidos=trabalho)
+            return _resultado(causa=duvida,campos=campos,pendente=None if feriado and (intra.indenizado is None or sobra(intra.indenizado)) else _medida(trabalho),retidos=trabalho)
--- a/app/ponto/calculador/fechamento.py
+++ b/app/ponto/calculador/fechamento.py
@@ -60,2 +60,2 @@
         r[k] = _rubrica(getattr(n, f, 0), conhecido=sum(getattr(q, f, 0) for q in getattr(n, 'cotas', ())),
-                        causas=_textos_de_causas(n.nao_decide.get(f), {}) if n else (), decisao='falta decisão da HE')
+                        causas=_textos_de_causas(n.nao_decide.get(f), {}) if n else (), decisao=None if k.endswith('_noturna') and n and sobra(n.pendente_min or 0) else 'falta decisão da HE')
--- a/app/ponto/calculador/ajustes_semanais.py
+++ b/app/ponto/calculador/ajustes_semanais.py
@@ -142,1 +142,1 @@
-        causas.extend(t for cond,t in ((repousos not in (1,2),'repousos da semana sem cadastro'),(sobra(espera),'decisão indisponível' if consulta else 'falta decisão da HE do dia')) if cond)
+        causas.extend(t for cond,t in ((repousos not in (1,2),'repousos da semana sem cadastro'),(sobra(espera) or consulta and s.trabalho is None,'decisão indisponível' if consulta else 'falta decisão da HE do dia')) if cond)
```

- Ponto 1: semana e descanso do horista ficam sem valor quando a retenção pode ter atingido trabalho normal.
- Ponto 2: conserva o estado da consulta, sem publicar 540 como espera conhecida.
- Ponto 3: a espera noturna fica em dúvida, conservando eventual subtotal conhecido.
- Ponto 4: corrige o estado do reflexo para `consulta`.

Essas trocas custam quatro substituições, zero linhas líquidas. Perdem resposta em casos vizinhos mensuráveis, especialmente entradas noturnas corretamente retidas. A redução também precisa de testes, cujo cabimento nas 228 linhas esgotadas **[nao verificado]**. [nao verificado]

## 5. Conserto da classe, se Ronald autorizar

Há duas causas técnicas ligadas pela mesma classe: destinação física dos minutos perdida na retenção, e informação julgada perdida no transporte. A solução é conservar os trechos reais do próprio dia, medir em cada unidade apropriada e levar a causa da consulta até o consumidor. `C/he_diaria.py:129–165`, `C/ajustes_semanais.py:27–40,82`, `C/fechamento.py:59–67`.

O desconto semanal deve usar os minutos legais **dos trechos efetivamente existentes no trabalho**. A quantidade diária pode continuar em minutos de relógio, conforme a sua régua. `app/docs/CORTES.md:4997`, `C/ajustes_semanais.py:30–40`.

Proposta de diff, para nova volta, **[nao verificado] em execução**.

```diff
--- a/app/ponto/calculador/he_diaria.py
+++ b/app/ponto/calculador/he_diaria.py
@@ -13,2 +13,2 @@
 HE = namedtuple('HE', 'he50_min he100_min he50_noturna_min he100_noturna_min folga_trabalhada_min '
-                     'folga_noturna_min he100_feriado_min he100_feriado_noturna_min pendente_min cotas nao_decide retidos pendente_100_min', defaults=(0,))
+                     'folga_noturna_min he100_feriado_min he100_feriado_noturna_min pendente_min cotas nao_decide retidos pendente_100_min pendente_noturna', defaults=(0,(0,0)))
@@ -70,1 +70,1 @@
-def _resultado(cotas=(), *, causa=None, campos=RUBRICAS[:4], pendente=0, retidos=(), pendente_100=0):
+def _resultado(cotas=(), *, causa=None, campos=RUBRICAS[:4], pendente=0, retidos=(), pendente_100=0, pendente_noturna=(0,0)):
@@ -78,1 +78,1 @@
-              pendente,cotas,dict.fromkeys(campos,causa) if causa else {},retidos,pendente_100)
+              pendente,cotas,dict.fromkeys(campos,causa) if causa else {},retidos,pendente_100,pendente_noturna)
@@ -100,12 +100,14 @@
         if folga and any('classificação do cadastro indisponível' in r.pendencias for r in rs):
             return _resultado(causa='classificação do cadastro indisponível',campos=campos,pendente=None)
+        if feriado and intra.indenizado is None:
+            return _resultado(causa=(duvida,'indenização da intrajornada indisponível') if falhou else 'indenização da intrajornada indisponível',campos=campos,pendente=None)
+        trechos = _fora(trabalho,_pausa(trabalho,intra.indenizado,janela)) if feriado else trabalho
         if falhou or (folga and not (autorizada or feriado and certa)):
-            return _resultado(causa=duvida,campos=campos,pendente=_medida(trabalho),retidos=trabalho)
+            return _resultado(causa=duvida,campos=campos,pendente=_medida(trechos),retidos=trechos,
+                              pendente_100=_medida(trechos) if feriado else 0,
+                              pendente_noturna=(0,_medida(_dentro(trechos,janela))) if feriado else (0,0))
         rubrica = rubrica_da_folga(escala_certa=certa,
                                  folga_e_feriado=feriado,dobra_feriado=feriado,intermitente=False) if folga else 'horas_extras_100_feriado'
         if rubrica=='horas_trabalhadas':
             return _resultado()
-        if feriado and intra.indenizado is None:
-            return _resultado(causa='indenização da intrajornada indisponível',campos=campos,pendente=None)
-        trechos = _fora(trabalho,_pausa(trabalho,intra.indenizado,janela)) if feriado else trabalho
         return _resultado((Cota('feriado' if feriado else 'folga','relogio',trechos,0,_medida(trechos),0,_medida(_dentro(trechos,janela))),))
@@ -162,4 +164,13 @@
     livres = _fora(trabalho,_unir(t for q in cotas for t in q.trechos))
     livres = _fora(livres,_pausa(livres,intra.indenizado,janela)) if intra.indenizado is not None else livres
+    retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
+    pontas = _retidos(_dentro(livres,ponta),janela,retido,fator)
+    retidos = _unir((*pontas,*_retidos(_fora(livres,pontas),janela,retido-medida(pontas),fator)))
+    if sobra(retido,medida(retidos)) > 0:
+        return _resultado(tuple(cotas),causa=(duvida,'destinação indeterminada') if falhou else 'destinação indeterminada',pendente=None)
+    espera_100 = max(0,pendencia-degrau) if pendencia is not None else 0
+    noturna = _medida(_dentro(retidos,janela))
+    espera_noturna = tuple(0 if not sobra(v,minimo=1e-7) else None if sobra(pendencia-medida(retidos)) else noturna*v/pendencia
+                          for v in ((pendencia or 0)-espera_100,espera_100))
     return _resultado(tuple(cotas),causa=duvida if pendencia or pendencia is None else None,pendente=pendencia,
-                      retidos=_retidos(livres,janela,sem_aval,fator),pendente_100=max(0,pendencia-degrau) if pendencia is not None else 0)
+                      retidos=retidos,pendente_100=espera_100,pendente_noturna=espera_noturna)
--- a/app/ponto/calculador/noturno.py
+++ b/app/ponto/calculador/noturno.py
@@ -11,2 +11,2 @@
-                     'folga_trabalhada_min folga_noturna_min he100_feriado_min he100_feriado_noturna_min pendente_min cotas semana pendentes pendente_100_min',
-                     defaults=(None,None,None,None,None,(),None,(),0))
+                     'folga_trabalhada_min folga_noturna_min he100_feriado_min he100_feriado_noturna_min pendente_min cotas semana pendentes pendente_100_min pendente_noturna',
+                     defaults=(None,None,None,None,None,(),None,(),0,(0,0)))
@@ -117,3 +117,5 @@
         pendentes = _unir(t for h in hes if h.pendente_min for t in h.retidos)
-        resposta[dia] = Noturno(_medida(trabalho),n,legais,*valores[:4],duvidas,*valores[4:],tuple(cotas),semana,pendentes,sum(h.pendente_100_min for h in hes))
+        espera_noturna = tuple(sum(h.pendente_noturna[i] for h in hes) if all(h.pendente_noturna[i] is not None for h in hes) else None
+                              for i in range(2))
+        resposta[dia] = Noturno(_medida(trabalho),n,legais,*valores[:4],duvidas,*valores[4:],tuple(cotas),semana,pendentes,sum(h.pendente_100_min for h in hes),espera_noturna)
     return resposta
--- a/app/ponto/calculador/fechamento.py
+++ b/app/ponto/calculador/fechamento.py
@@ -66,2 +66,8 @@
     if n and sobra(n.pendente_100_min):
         r['extra_100'] = r['extra_100']._replace(espera=n.pendente_100_min)
+    if n:
+        for k, minutos in zip(('extra_50_noturna','extra_100_noturna'), n.pendente_noturna):
+            if minutos is None:
+                r[k] = r[k]._replace(valor=None, estado='consulta' if r[k].estado=='consulta' else 'duvida')
+            elif sobra(minutos):
+                r[k] = r[k]._replace(espera=minutos)
--- a/app/ponto/calculador/ajustes_semanais.py
+++ b/app/ponto/calculador/ajustes_semanais.py
@@ -81,2 +81,4 @@
+            if (n.semana is None or n.pendente_min is None) and any('decisão indisponível' in causa for causa in n.nao_decide.values()):
+                causas.append('decisão indisponível')
             if None in (n.trabalho_min,n.noturno_legais_min,n.noturno_relogio_min) or n.semana is None:
                 causas.append(f'{dia}: {n.nao_decide or "trabalho ou parcelas indisponíveis"}')
```

**Contagem proposta contra a cópia atual:** 32 linhas de produto entrando, 40 de teste abaixo. Contagem acumulada contra a BASE **[nao verificado]**. Sem `.git` na cópia, o hash e o `numstat` acumulado também ficam **[nao verificado]**. [nao verificado]

A proposta conserva a divisão proporcional da parcela noturna que `_he` já utiliza. Quando a espera contém entrada excluída cuja parcela noturna não foi determinada, conserva dúvida nessa subdivisão. `C/he_diaria.py:55–57`.

**Três casos adicionais da classe:**

1. Entrada diurna excluída e saída recusada, ambas de 60: excedente semanal de 180, retenção efetiva de 60, HE semanal de 120. L-097, D-4.
2. Entrada 21h e saída 08h, grade 22–07: retenção legal de 60 + 480/7 = 128,571, HE semanal de 222,857. F9-6, D-4.
3. CCT, 180 minutos pendentes integralmente noturnos: HE50 e sua parcela noturna de 120 à espera, HE100 e sua parcela noturna de 60. `app/docs/CORTES.md:4993`, D-2.

**O que pode quebrar:** pausa indenizada que ocupa a ponta, extra declarada parcialmente consumida, jornada mista, entrada excluída com parcela noturna, e resíduos inferiores a um segundo. Preservar os controles de `T/test_v3_ajustes_semanais.py:121–125`, `T/test_o280_fechamento.py:175–177` e a régua de `C/pontualidade.py:73`. Prova da proposta nesses casos **[nao verificado]**.

## 6. REDs para a sessão rodar hoje

O primeiro diff de testes cobre as quatro variantes do ponto 1 e os dois casos adicionais de retenção. Usa as fábricas existentes em `T/test_v3_ajustes_semanais.py:19–60,203–206`.

```diff
--- a/app/ponto/tests/test_v3_ajustes_semanais.py
+++ b/app/ponto/tests/test_v3_ajustes_semanais.py
@@ -126,1 +126,23 @@
+    def test_RED_reter_so_minutos_do_trabalho(self):
+        js = dict.fromkeys(range(5), jornada('17:48',528))
+        for marcas, bruto, pontas in (('07:00 12:00 13:00 17:48',120,()), ('07:00 12:00 13:00 18:48',180,(('17:48','18:48'),))):
+            c,n = semana(JAN,js|{0:jornada('17:48',528,marcas,decisao='nao')})
+            s, = apura(c,n)
+            self.assertEqual((s.excedente,s.autorizada),(bruto,120))  # L-097, D-4: 5 x 528 - 2520 = 120; a entrada já saiu.
+            self.assertEqual(n[JAN].semana.tolerados,tuple((instante(a,JAN),instante(z,JAN)) for a,z in pontas))
+        noite = ('22:00 07:00 02:00 03:00','22:00 +02:00 +03:00 +07:00',480,{})
+        for saida, bruto, pontas in (('+07:00',282.857142857,(('21:00','22:00'),)),('+08:00',351.428571429,(('21:00','22:00'),('+07:00','+08:00')))):
+            c,n = semana(JAN,dict.fromkeys(range(5),noite)|{0:(noite[0],f'21:00 +02:00 +03:00 {saida}',480,dict(decisao='nao'))})
+            s, = apura(c,n)
+            self.assertAlmostEqual(s.excedente,bruto,6)
+            self.assertAlmostEqual(s.autorizada,222.857142857,6)  # F9-6, D-4: 5 x 480 x 8/7 - 2520.
+            self.assertEqual(n[JAN].semana.tolerados,tuple((instante(a,JAN),instante(z,JAN)) for a,z in pontas))
+        c,n = semana(JAN,js|{0:('08:00 20:00 12:00 16:00','07:00 12:00 16:00 20:00',480,dict(decisao='nao'))})
+        s, = apura(c,n)
+        self.assertEqual((s.excedente,s.autorizada),(72,72))  # L-097, D-4: 480 + 4 x 528 - 2520.
+    def test_RED_horista_entrada_ja_excluida(self):
+        js = dict.fromkeys(range(5),jornada('17:00',480,ciclo='intermitente'))
+        js[0] = jorn

[truncado em 20000 de 24061 caracteres]

## 02/01 00:22 · sessao b672695032a4 · TEXTO-CRU-EM-COMANDO · verificador · origem=Code

RESUMO: [nao verificado] | fila [nao verificado] | proximo: verificar a cópia e o resultado dos nove testes | onde: app/core/tests/test_contract_template_bem_formado.py:202

A leitura independente da cópia ainda não foi realizada. O material fornecido permite identificar a intenção das correções, mas a aprovação da obra permanece [nao verificado].

## 02/01 00:20 · sessao 941e481754f9 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: conferir a prova dos cinco defeitos na pista | onde: app/core/tests/test_modelo_da_casa.py:44

**1. Lista:** as dez coincidem com o aval, inclusive os nomes e acentos. `x_3_aval.txt:6` (anexo), `app/docs/LEIS-UI.md:222`.

**2. Provas externas conferidas individualmente:**

- `test_base_grande` — moldura a 1920×950. `app/ponto/tests/test_smoke_gaveta_ausencia.py:29,186`
- `test_base_menor` — mesma moldura a 1366×650. `app/ponto/tests/test_smoke_gaveta_ausencia.py:29,187`
- `test_app_grande` — moldura na casca app. `app/ponto/tests/test_smoke_gaveta_ausencia.py:29,188`
- `test_app_menor` — moldura na casca app menor. `app/ponto/tests/test_smoke_gaveta_ausencia.py:29,189`
- Colaboradores — título, campos e linhas de 28px. `app/colaboradores/tests/test_lista_no_modelo.py:36-44,87`
- Gaveta da ficha — arredondamento, fundo e moldura. `app/colaboradores/tests/test_gaveta_da_ficha.py:35-41,93,127`
- Ficha completa — título de 18px e tabelas de 28px. `app/colaboradores/tests/test_ficha_no_modelo.py:29-32,50,66`
- Postos — título, campos e linhas de 28px. `app/colaboradores/tests/test_postos_no_modelo.py:43-47,70,100`
- Configurações — título, moldura e botões. `app/core/tests/test_configuracoes_no_modelo.py:18-24,29,46`
- Chamado aberto — título, faixas, cores e largura. `app/chamados/tests/test_chamado_no_modelo.py:88,110,121-125`

Todas são testes descobríveis, com conferências efetivas de aparência pelo código. Execução [nao verificado]. [nao verificado]

**3. Colaboradores:** mantém a chamada no arquivo próprio, sem duplicação pelo selo. `app/colaboradores/tests/test_lista_no_modelo.py:87`, `app/core/tests/test_modelo_da_casa.py:131`.

**4. Renomear ou apagar um método citado:** derruba a trava. Apagar o arquivo também falha na importação. `app/core/tests/test_modelo_da_casa.py:52-56,131`.

**5. Importações:** a classe fica em variável local, sem acrescentar testes à suíte. A descoberta antecede a execução. `app/core/tests/test_modelo_da_casa.py:54-55`, `app/core/runner_quarentena.py:112-115`. Ordem efetiva [nao verificado].

**6. Teto:** pelo patch fornecido, 1 linha de produto e 40 de teste. Cabe exatamente. `app/docs/LEIS-UI.md:222`, `app/core/tests/test_modelo_da_casa.py:3-213`. Numstat e hash [nao verificado], pois a cópia não contém o repositório Git.

**Fila 1:** esvaziar o corpo de um teste mantendo seu nome escaparia da guarda de descoberta. Os corpos atuais contêm conferências. `app/core/tests/test_modelo_da_casa.py:55`.

Os cinco defeitos plantados têm conferências correspondentes no código. Resultado da pista [nao verificado].

## 02/01 00:19 · sessao eda4cc245bb0 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a releitura e o tratamento de falhas | onde: app/ponto/services/geofence.py:454

**Bloqueios**

- **B1 — Erro engolido.** O evento inteiro está dentro de `engolir`. Se falhar no quinto chamado, os quatro anteriores ficam encerrados, o quinto sofre rollback e os seguintes deixam de ser examinados. A central recebe sucesso. É comportamento herdado, mas alcança o caminho desta peça. `app/ponto/signals.py:337-348`, `app/core/observ.py:86-91`, `app/colaboradores/views.py:1071-1077`.
- **B2 — Divergência sem aplicar.** Carregue um chamado aberto cuja premissa morreu, encerre-o no banco e passe a instância antiga aos dois modos. O dry-run ainda o conta. O apply relê e descarta. A releitura do chamado precisa atender aos dois modos. O teste atual cobre somente dados estáveis. `app/ponto/services/geofence.py:450-467`, `app/ponto/tests/test_reconciliar_geofence.py:154-158`.

**D-1 a D-9**

| Decisão | Código e proteção |
|---|---|
| D-1 | Cumpre. Posto da própria batida e juiz existente. `app/ponto/services/geofence.py:440-461`, `app/ponto/models.py:103-105`. Teste: `app/ponto/tests/test_reconciliar_geofence.py:128-145`. |
| D-2 | Cumpre. Retiradas excluídas e universo vazio preservado. `app/ponto/services/geofence.py:439-456`. Teste: `app/ponto/tests/test_reconciliar_geofence.py:147-158`. |
| D-3 | Cumpre. Posto da ficha e precisão desconhecida. `app/ponto/services/geofence.py:440-441`. Teste legado: `app/ponto/tests/test_reconciliar_geofence.py:76-96`. |
| D-4 | Cumpre. Qualquer posto sem pino impede encerramento. `app/ponto/services/geofence.py:456-459`. Teste: `app/ponto/tests/test_reconciliar_geofence.py:152-158`. |
| D-5 | Cumpre no caminho atual. Trava ordenada, releitura, recusa de posto novo e encerramento sob trava. `app/ponto/services/geofence.py:449-470`. Testes: `app/chamados/tests/test_resolver_atos.py:533-572`, `:579-603`. |
| D-6 | Bloqueia pelo B2. Julgamento compartilhado, porém releitura exclusiva do apply. `app/ponto/services/geofence.py:450-467`. |
| D-7 | Cumpre. Uma seleção com subconsulta e conferência das ocorrências vinculadas. `app/ponto/signals.py:343-347`, `app/ponto/services/geofence.py:458`. Teste: `app/ponto/tests/test_reconciliar_geofence.py:133-145`. |
| D-8 | Preserva retorno, recusa e trilha. `app/ponto/services/geofence.py:465-478`. Testes: `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524`, `app/ponto/tests/test_reconciliar_geofence.py:145`. A auditoria continua best-effort. `app/core/observ.py:94-110`, `:156-162`. |
| D-9 | Cumpre. Evento da cerca ligado ao posto. `app/ponto/signals.py:331-348`. Teste específico da ausência de evento na transferência [nao verificado]. |

**Ordem das travas**

- Postos por PK, depois pessoa, disputa, chamado e pergunta. `app/ponto/services/geofence.py:451-453`, `app/chamados/models.py:3329-3363`.
- Os outros caminhos encontrados seguem posto primeiro. `app/chamados/services/acoes_chamado.py:55-72`, `app/colaboradores/services/feriado_do_posto.py:348-373`, `app/colaboradores/services/estrutura.py:317-322`. Caminho inverso encontrado [nao verificado].
- Nas duas edições concorrentes, a revisão começa após liberar a transação do cadastro. Postos comuns são travados na mesma ordem e cada chamado libera suas travas ao terminar. Nesse caminho, não identifiquei espera circular. `app/ponto/signals.py:348`, `app/ponto/services/geofence.py:448-478`.

**Quarta pessoa, evento e peça 2**

- A quarta pessoa escreve a resposta da **regra**. Sua batida fica aproximadamente 1.323 m do posto efetivo, com raio de 200 m e precisão de 10 m. O esperado é `aberto`. `app/ponto/tests/test_reconciliar_geofence.py:121-142`, `app/ponto/services/geofence.py:91-129`.
- O sexto caso também protege contra substituição alheia às ocorrências do chamado. `app/ponto/tests/test_reconciliar_geofence.py:134-145`.
- A peça 2 convive com a trava prévia do posto se usar `atualizar_posto` e deixar a revisão para o commit externo. `app/colaboradores/services/estrutura.py:156-177`, `app/ponto/signals.py:348`.
- O comando normal e `--alarme` chamam sem aplicar, sem escrita nem trava explícita de linha. A divergência está no B2. `app/ponto/management/commands/reconciliar_geofence.py:25-43`, `app/ponto/services/geofence.py:449-467`.
- O acerto da sessão abre transação também no dry-run. Dentro de outra transação, cria savepoint. O teste agora prende `chegou` e `ch` a cada volta. `app/ponto/services/geofence.py:449`, `app/chamados/tests/test_resolver_atos.py:587-593`.

**Fila**

1. Medir espera da tela. A revisão é síncrona após o commit, com até sete consultas por chamado antes da retratação, além das escritas. Tempo real [nao verificado]. `app/ponto/signals.py:337-348`, `app/ponto/services/geofence.py:435-468`.
2. Aplicação dentro de transação externa conserva travas entre chamados e pode perder a ordem global entre postos. Manter o evento após o commit na peça 2. `app/ponto/services/geofence.py:448-453`, `app/chamados/services/acoes_chamado.py:62-65`.
3. A previsão com pino em memória precisa de parâmetro próprio. As batidas ligadas carregam os postos do banco. Reaproveitar o julgamento existente. `app/ponto/services/geofence.py:435-441`, `:460-462`.
4. Completar proteção direta da auditoria, da ausência de evento na transferência e da concorrência envolvendo múltiplos postos. Testes específicos [nao verificado]. [nao verificado]

**Teto e placar**

- Produto 35 + 5 = **40/40**. Teste 50 + 40 = **90/90**. Contagem das adições do `x_1_peca.patch` fornecido. Numstat local e HEAD [nao verificado]. [nao verificado]
- Os dez defeitos plantados foram pegos conforme `x_5_placar.txt:1-10`. Nenhum escape registrado naquele placar. Reexecução [nao verificado].

## 02/01 00:16 · sessao 059b60c75606 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir lote 1 com RED antes | onde: app/inteligencia/views.py:115

## 1. Mapa dos lugares

Os oito lugares autorizados continuam abertos. O IN08 3/4 permanece curado.

| Lugar | Situação atual | Autoridade de destino |
|---|---|---|
| IN06 1/1 | O JavaScript substitui a data final por hoje. `app/templates/inteligencia/index.html:255` | `_filtros`, `app/inteligencia/views.py:48` |
| IN07 1/4 | Cartão multiplica passagem, viagens e dias úteis em float. `app/inteligencia/views.py:168` | `LinhaTransporte.custo_mensal`, `app/colaboradores/models.py:980` |
| IN07 2/4 | Detalhe repete a multiplicação. `app/inteligencia/views.py:475` | Mesmo método |
| IN07 3/4 | Cartão calcula VA por empresa. `app/inteligencia/views.py:170` | Função comum da Inteligência |
| IN07 4/4 | Detalhe repete o cálculo do VA. `app/inteligencia/views.py:487` | Mesma função |
| IN08 1/4 | Painel agrega os fechamentos. `app/inteligencia/views.py:129` | Função comum de totais |
| IN08 2/4 | Detalhe repete o predicado de extras superiores a dez horas. `app/inteligencia/views.py:403` | Consulta comum ao cartão |
| IN08 4/4 | PDF repete três agregações do painel. `app/inteligencia/views.py:553` | Mesma função de totais |
| IN08 3/4 | **Curado.** Detalhe de DSR consulta a competência oficial. `app/inteligencia/views.py:417` | `app/ponto/janelas.py:117` |

O defeito de origem permanece nos três filtros de férias. `app/inteligencia/views.py:108`, `:291`, `:301`.

A cópia contém o código consultado. A confirmação independente do hash é [nao verificado], pois ela não contém metadados Git. Os dois anexos foram lidos a partir do texto fornecido.

## 2. IN06 — Data final

| Etapa | Hoje | Depois |
|---|---|---|
| Formulário | GET com `data_inicio` e `data_fim`. Campo final renderiza hoje. | Renderiza a data final efetiva. `app/templates/inteligencia/index.html:17`, `:33` |
| `_filtros` | Interpreta `data_fim` em qualquer período. | Interpreta somente no personalizado. `app/inteligencia/views.py:48` |
| Painel | Consulta ausências com as duas datas, porém o contexto omite `data_fim`. | Entrega também `data_fim` ao template. `app/inteligencia/views.py:88`, `:183` |
| Texto do período | Mostra sempre hoje como término. | Mostra o término efetivo. `app/templates/inteligencia/index.html:37` |
| Detalhe | `FILTROS` envia hoje no personalizado. | Envia as duas datas efetivas. `app/templates/inteligencia/index.html:255`, `:272` |
| PDF | Recebe o mesmo `FILTROS` incorreto. | Recebe as duas datas efetivas. `app/templates/inteligencia/index.html:256` |

O PDF já filtra ausências por ambas as datas e escreve ambas no subtítulo. `app/inteligencia/views.py:532`, `:597`.

**Casos de borda**

- Data final vazia ou inválida termina em hoje. Data futura é limitada a hoje. `app/inteligencia/views.py:61–66`.
- Data inicial personalizada vazia ou inválida começa no primeiro dia do mês. `app/inteligencia/views.py:55–58`.
- Data final anterior à inicial permanece invertida, produzindo zero ausências no recorte delimitado. `app/inteligencia/views.py:67`, `:88`, `:256`, `:532`.
- Mês atual começa no primeiro dia do mês. Últimos 90 dias começa em hoje menos 90 dias. Ambos devem terminar em hoje, inclusive se chegaram datas antigas pelo formulário. `app/inteligencia/views.py:52–67`, `x_1_aval.txt:6` (anexo).

**Achado adicional:** o cartão e o detalhe de Sem ausência no período consideram apenas o limite inicial. É outra conta, comum aos dois leitores, que permanece fora dos oito lugares enumerados. `app/inteligencia/views.py:101`, `:249`.

## 3. IN07 — Benefícios

### VT

Assinatura proposta: `def custo_mensal(self, dias_uteis=None)`.

Retirar `@property`, calcular os dias somente quando o argumento for `None` e manter o retorno Decimal. Zero informado é válido e deve produzir custo zero. `app/colaboradores/models.py:979–985`.

Os outros leitores encontrados são:

- `app/colaboradores/views.py:2487` — soma da tela de linhas de transporte.
- `app/templates/colaboradores/linhas_transporte.html:59` — valor individual.

A tela de linhas de transporte pode calcular os dias uma vez, chamar o método para cada linha em memória e entregar o valor já calculado ao template.

Os dias úteis já vêm da mesma função nos dois leitores da Inteligência e no próprio modelo. Segunda a sexta, descontados feriados nacionais quando não há município. O mês é o civil de hoje. `app/inteligencia/views.py:163–164`, `:466–467`, `app/colaboradores/models.py:983–985`, `:1152–1163`, `app/core/feriados.py:57`.

Caso da lista: R$ 0,10 × 3 × 22 resulta em Decimal **6,60**. Hoje, a multiplicação em float resulta em `6.600000000000001`. O cartão mostra reais inteiros e o detalhe mostra duas casas. `app/inteligencia/views.py:168`, `:475`, `:481`, `app/templates/inteligencia/index.html:207`.

### VA

Uma função `_custos_va(hoje, empresa_id)` pode devolver configuração, quantidade de ativos e custo Decimal. A contagem deve vir de `Count` condicionado a `situacao='ativo'`, usando a relação `empresa__colaboradores`, com empresa carregada na mesma consulta. `app/colaboradores/models.py:323`, `:988–1007`, `app/inteligencia/views.py:170–176`, `:487–505`.

Somar VT e VA em Decimal, inclusive os vazios:

| VT | VA | Total |
|---:|---:|---:|
| 6,60 | 200,00 | 206,60 |
| 0 | 200,00 | 200,00 |
| 6,60 | 0 | 6,60 |
| 0 | 0 | 0 |

Casos propostos pela regra de composição do cartão. `app/inteligencia/views.py:177`, `app/docs/LEIS.md:138`.

## 4. IN08 — Jornada

O painel agrega quatro campos gravados: inconsistências, turnos abertos, horas extras e semanas de DSR perdido. O PDF agrega três deles e atualmente exibe somente inconsistências. `app/inteligencia/views.py:132–141`, `:553`, `:602–606`.

Os dois já consultam a competência corrente de cada empresa pelo juiz de janela. `app/inteligencia/views.py:129`, `:536`, `app/ponto/janelas.py:117–133`.

Unir:

- `_totais_jornada(qs_fech)` — quatro somas com zero para conjunto vazio, usadas pelo painel e pelo PDF.
- `_extras_acima_10h(qs_fech)` — queryset filtrado por `horas_extras__gt=10`, cujo `count()` abastece o cartão e cujas linhas abastecem o detalhe.

Hoje o predicado de extras é igual nos dois leitores, ambos estritamente acima de dez. `app/inteligencia/views.py:142`, `:403–414`.

O PDF conserva seus elementos atuais e passa a obter o total exibido da função comum. `app/inteligencia/views.py:602–606`.

## 5. Férias em 30 dias

| Filtro atual | Defeito |
|---|---|
| Cartão, `app/inteligencia/views.py:108–115` | Busca `aprovado` e conta períodos aquisitivos distintos. |
| Detalhe externo, `app/inteligencia/views.py:291–298` | Repete a seleção de períodos. |
| Detalhe interno, `app/inteligencia/views.py:301–305` | Repete o filtro e consulta os agendamentos de cada período. |

Os quatro estados válidos são `agendado`, `em_gozo`, `concluido` e `cancelado`. O literal `aprovado` não pertence ao catálogo. `app/ferias/models.py:298–321`.

Uma função comum deve consultar diretamente `AgendamentoFerias`, pela data de início, excluindo `AgendamentoFerias.CANCELADO`. O cartão conta os agendamentos e o detalhe lê os mesmos agendamentos, com colaborador e empresa carregados juntos. A L1 exige a mesma unidade entre contador e lista. `app/ferias/models.py:307–315`, `app/docs/LEIS-UI.md:12–20`.

Caso de origem, em dados de teste: [nao verificado]

| Hoje | Início | Estado | Entra |
|---|---|---|---|
| 05/01/2027 | 04/01/2027 | em_gozo | Não |
| 05/01/2027 | 05/01/2027 | em_gozo | Sim |
| 05/01/2027 | 20/01/2027 | agendado | Sim |
| 05/01/2027 | 04/02/2027 | concluido | Sim |
| 05/01/2027 | 05/02/2027 | agendado | Não |
| 05/01/2027 | 20/01/2027 | cancelado | Não |

Resultado esperado desse conjunto: **3 agendamentos e 3 linhas**, independentemente da situação gravada dos três não cancelados. `x_1_aval.txt:6` (anexo), `app/ferias/models.py:298–303`.

Para a pessoa isolada do caso de origem, resultado esperado: **1 no cartão e uma linha com seu nome**, em 05/01/2027. `x_1_aval.txt:4` (anexo).

Existem duas funções de férias próximas, com outros universos:

- `comecam_entre` admite somente agendado e em gozo. `app/ferias/services.py:46`, `:243–252`.
- `ferias_na_janela` admite agendamentos não cancelados que tocam o intervalo, inclusive os iniciados anteriormente. `app/ferias/services.py:49–56`.

O recorte específico autorizado cabe na função comum da Inteligência.

### Baixa da pendência

Sai a entrada inteira de duas linhas de `app/core/juizes.py:992–993`, família `tela`, grupo 5, e sua publicação derivada TELA-76. `app/docs/BACKLOG.md:3239`, `bin/gerar_backlog.py:145–155`.

Contagem estática do registro nesta cópia: **105 → 104** entradas. O contador deriva do tamanho da lista. `app/core/juizes.py:778–1080`, `:1519–1521`.

O selo que acusa a impressão desaparecida é `test_MORDE_pendente_curado_sai_da_lista`, em `app/core/tests/test_contract_juiz_tela.py:34–38`.

O teto atual é 106. Ao baixar, conferir o tamanho real, ajustar o teto a 104 e nomear a folga anterior de uma entrada, conforme as instruções do próprio teste. `app/core/tests/test_contract_juiz_tela.py:56–104`.

O `PASSIVO_RECALCULO_PIRAMIDE` contém FE05, destinado ao lote 2. `app/core/juizes.py:2127–2131`.

## 6. Leitores, testes e documentos existentes [nao verificado]

| Arquivo | Relação com o lote |
|---|---|
| `app/inteligencia/urls.py:6–9` | Entradas do painel, detalhes e PDF. |
| `app/core/tests/test_setas_voltar_origem.py:262` | Preservação dos filtros personalizados no retorno à Inteligência. |
| `app/inteligencia/tests/test_intel_juiz.py:64` | Exercita o painel inteiro. |
| `app/colaboradores/tests/test_dia_util_pelo_feriado.py:26` | Calendário nacional e municipal. |
| `app/ponto/tests/test_contract_juiz_feriado.py:82` | Exige consulta ao juiz de feriados. |
| `app/ponto/tests/test_selo_turnos_abertos_gravados.py:16` | Protege leitores do fechamento gravado. |
| `app/ponto/tests/test_aus_f6_vencidas_pelo_juiz.py:37` | Protege férias vencidas nos três leitores. |
| `app/core/tests/test_medida_turno_do_par.py:365` | Classifica a leitura do relógio em `LinhaTransporte.custo_mensal`. |
| `app/core/tests/test_piramide_dos_juizes.py:166` | Guarda dos recálculos por lugar. |
| `app/docs/TICKETS.md:970` | Registra a unificação da conta de dias úteis. |
| `app/docs/PENDENTES_RONALD.json:1328` | Registra efeito informativo do calendário de VT. |

**Testes que podem cair:** o selo de impressão desaparecida cai se a baixa de férias faltar. A classificação do relógio precisa de conferência caso a implementação altere a chamada de data atual. Mantendo-a dentro do ramo sem `dias_uteis`, preserva-se a leitura de hoje. `app/core/tests/test_contract_juiz_tela.py:34`, `app/core/tests/test_medida_turno_do_par.py:647`.

Nenhuma execução de teste foi feita nesta leitura. Resultado efetivo da suíte [nao verificado]. [nao verificado]

## 7. Consultas

Contagem estática das consultas diretamente identificáveis. Total HTTP com autenticação, middleware e template base [nao verificado].

| Caminho | Hoje | Proposta |
|---|---:|---:|
| VT cartão | 2 | 2 |
| VT detalhe | 2 | 2 |
| VA cartão, V configurações | 1 + 2V | 1 |
| VA detalhe, V configurações | 2 + V | 1 |
| Férias cartão | 1 | 1 |
| Férias detalhe, P períodos encontrados | 1 + P | 1 |
| Jornada cartão, E empresas | 3 + E | 3 |
| Jornada detalhe de extras | 2 + E | 2 |
| Jornada no PDF | 2 + E | 2 |

Fontes: `app/inteligencia/views.py:108–142`, `:163–176`, `:291–305`, `:403–406`, `:466–496`, `:536–553`.

Há ainda duas economias de carregamento necessárias para tornar fixo o número da tela:

- Carregar o dia de corte junto da empresa e entregar o objeto a `janela_atual`, evitando consultar novamente cada empresa. `app/ponto/janelas.py:48–64`, `:127–133`.
- Carregar o colaborador junto dos alertas. Hoje o template pode consultar um colaborador por alerta. `app/inteligencia/views.py:148`, `app/templates/inteligencia/index.html:61–62`.

Com essas duas pequenas alterações, o painel passa de **27 + E + 2V + A para 27 consultas identificáveis**, sendo A os alertas com colaborador acessado. Estimativa estática a confirmar no teste, incluindo as consultas descritas acima. `app/inteligencia/views.py:77–216`.

O ranking do PDF continua com seu leitor oficial de ausências, cujo custo completo depende dos registros. `app/folha/export.py:181–192`.

---

# 8. BRIEF — Pedido pronto ao construtor

**OBRA:** PIRAMIDE-DOS-JUIZES, lote 1.

Executar RED, cura, oito defeitos plantados, verificador e suíte. Teto de 65 linhas de produto e 100 de teste adicionadas, conforme `x_1_aval.txt:17–19` (anexo). Padrão: fonte única, sem autoridade nova no registro. `CLAUDE.md:14–16`, `app/docs/GLOSSARIO.md:11–12`.

### leitores:

```text
app/inteligencia/views.py:77 — painel e filtros.
app/inteligencia/views.py:224 — detalhe e filtros.
app/inteligencia/views.py:291 — detalhe de férias.
app/inteligencia/views.py:403 — detalhe de extras.
app/inteligencia/views.py:460 — detalhes financeiros.
app/inteligencia/views.py:511 — PDF.
app/templates/inteligencia/index.html:33 — campo final.
app/templates/inteligencia/index.html:117 — contador de férias.
app/templates/inteligencia/index.html:180 — cartões de jornada.
app/templates/inteligencia/index.html:207 — cartões de benefícios.
app/templates/inteligencia/index.html:255 — parâmetros do detalhe e PDF.
app/colaboradores/views.py:2487 — total individual de VT.
app/templates/colaboradores/linhas_transporte.html:59 — custo individual de VT.
app/ponto/janelas.py:117 — universo da competência.
app/core/juizes.py:992 — pendência do caso de origem.
app/core/views.py:440 — outro leitor do juiz de competência.
app/ferias/services.py:243 — consulta de início com universo próprio.
app/core/tests/test_contract_juiz_tela.py:34 — selo da pendência.
```

### escritores:

```text
app/colaboradores/services/beneficios.py:36 — criação de linha de VT.
app/colaboradores/services/beneficios.py:41 — desativação de linha de VT.
app/colaboradores/services/beneficios.py:47 — configuração de VA.
app/colaboradores/services/colaborador.py:126 — gravação cadastral, inclusive situação.
app/colaboradores/services/estrutura.py:90 — alteração do corte empresarial.
app/core/views_config.py:43 — cadastro de feriados.
app/ferias/services.py:273 — agendamento de férias.
app/ferias/services.py:679 — cancelamento administrativo.
app/ferias/services.py:758 — remarcação.
app/ferias/services.py:765 — aprovação de solicitação.
app/ferias/services.py:957 — alinhamento de status.
app/ponto/services/ausencia.py:391 — registro de ausência.
app/ponto/services/fechamento.py:1235 — gravação de horas extras.
app/ponto/services/fechamento.py:1292 — gravação de turnos abertos.
app/ponto/services/fechamento.py:1380 — gravação de inconsistências e DSR perdido.
```

O lote altera leitores e carregamento de dados. Os escritores de negócio acima estão fora do patch, pelo proibido do aval. `x_1_aval.txt:19` (anexo).

### decisoes:

Identificadores locais do brief, conforme a certificação por casos da L-110. `app/docs/LEIS.md:138`.

- **L-1** — Personalizado de 01/12 a 10/12, ausência em 15/12, resulta em zero no painel, detalhe de faltosos e PDF. `app/inteligencia/views.py:88`, `:256`, `:532`.
- **L-2** — Ao voltar de 01/12 a 10/12 para Mês atual, em 31/12, o término passa a 31/12 e a ausência do dia 15 entra uma vez. `app/inteligencia/views.py:48–67`.
- **L-3** — Data final vazia ou inválida termina em hoje, data futura é limitada a hoje e intervalo invertido conserva zero ausências delimitadas. `app/inteligencia/views.py:61–67`.
- **L-4** — Passagem Decimal 0,10, três viagens e 22 dias úteis resulta em 6,60 nos dois leitores, com zero dias resultando em 0. `app/colaboradores/models.py:980–985`.
- **L-5** — VA de 100 para dois ativos resulta em 200, e adicionar VT de 6,60 resulta em 206,60, inclusive quando qualquer parcela está vazia. `app/colaboradores/models.py:993`, `app/inteligencia/views.py:175–177`.
- **L-6** — Dois fechamentos correntes com inconsistências 2 e 3, abertos 1 e 4, extras 10 e 12, DSR 0 e 2 resultam em totais 5, 5, 22 e 2. `app/inteligencia/views.py:132–141`.
- **L-7** — Extras de 9,99h, 10h e 10,01h produzem contador 1 e uma única linha no detalhe. `app/inteligencia/views.py:142`, `:403`.
- **L-8** — Em 05/01/2027, férias agendadas para 20/01 produzem contador 1 e uma linha nominal, com os limites 05/01 e 04/02 incluídos. `x_1_aval.txt:4–6` (anexo).
- **L-9** — Duas frações válidas do mesmo período aquisitivo produzem contador 2 e duas linhas. `app/docs/LEIS-UI.md:12–20`, `app/ferias/models.py:311–315`.

### Testes vermelhos propostos [nao verificado]

- T1 — Conferir campo, texto, `FILTROS` renderizado, detalhe e conteúdo do PDF com a data final personalizada. `app/templates/inteligencia/index.html:33`, `:37`, `:255`.
- T2 — Reenviar a data final antiga com `periodo=mes` e `periodo=trimestre`, exigindo término em hoje. `app/inteligencia/views.py:61`.
- T3 — Exigir custo VT Decimal, argumento de dias úteis respeitado e consulta de feriados feita uma vez, mesmo com várias linhas. `app/inteligencia/views.py:168`, `:475`.
- T4 — Exigir que cartão e detalhe chamem o método de VT, além de conferir o valor formatado. `app/colaboradores/models.py:980`.
- T5 — Exigir função comum de VA, empresa sem ativos, exclusão de inativos e soma dos benefícios com cada parcela vazia. `app/inteligencia/views.py:170–177`, `:487–505`.
- T6 — Conferir totais pela competência oficial de empresas com cortes distintos e comprovar que painel e PDF chamam a mesma função. `app/ponto/janelas.py:117`, `app/inteligencia/views.py:553`.
- T7 — Conferir a fronteira estrita de 10h e o mesmo queryset nos dois leitores. `app/inteligencia/views.py:142`, `:403`.
- T8 — Conferir o caso de origem, ambas as pontas, cancelado, outra empresa e duas frações do mesmo período, incluindo o limite de uma consulta no detalhe. `app/inteligencia/views.py:108–115`, `:291–305`.

Os testes de identidade da função comum são necessários nos lugares em que a conta antiga já dava o resultado esperado. `CLAUDE.md:14–25`. [nao verificado]

### Oito defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| M1 — Reintroduzir hoje no `FILTROS`. `app/templates/inteligencia/index.html:255` | T1 |
| M2 — Aceitar a data final antiga em Mês atual. `app/inteligencia/views.py:61` | T2 |
| M3 — Voltar à multiplicação float no cartão de VT. `app/inteligencia/views.py:168` | T3 |
| M4 — Voltar à multiplicação própria no detalhe de VT. `app/inteligencia/views.py:475` | T4 |
| M5 — Reintroduzir a conta própria no detalhe de VA. `app/inteligencia/views.py:495–496` | T5 |
| M6 — Reintroduzir agregação própria no PDF. `app/inteligencia/views.py:553` | T6 |
| M7 — Trocar `gt=10` por `gte=10`. `app/inteligencia/views.py:403` | T7 |
| M8 — Voltar a contar períodos aquisitivos distintos nas férias. `app/inteligencia/views.py:115` | T8 |

### Estimativa de linhas adicionadas

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/inteligencia/views.py` | 46 | |
| `app/inteligencia/index.html` em `app/templates/` | 3 | |
| `app/colaboradores/models.py` | 5 | |
| `app/colaboradores/views.py` | 5 | |
| `app/templates/colaboradores/linhas_transporte.html` | 1 | |
| `app/ponto/janelas.py` | 2 | |
| `app/core/juizes.py` — baixa e ponteiro | 2 | |
| `app/inteligencia/tests/test_piramide_lote1.py` — proposto | | 94 |
| `app/core/tests/test_contract_juiz_tela.py` | | 3 |
| **Total estimado** | **64/65** | **97/100** |

Estimativa de implementação, diff ainda [nao verificado].

## 9. Perguntas de lei e conferência do aval

- **Intervalo invertido:** o aval determina o transporte da data final, mas não especifica recusa ou correção automática quando ela precede a inicial. Preservar a resposta existente de intervalo vazio nesta fatia. Qualquer mudança desse comportamento pede decisão própria. Lei lida: `app/docs/LEIS.md:138`, `app/inteligencia/views.py:61–67`.
- **Sem ausência no período:** há autorização para ampliar o IN06 a esse contador, que ignora a ponta 

[truncado em 20000 de 20774 caracteres]

## 02/01 00:15 · sessao 6db3e109e38c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: corrigir abertura da gaveta fora do recorte | onde: app/colaboradores/views_uniformes.py:114

**Bloqueio**

- Com A escolhido, Pedir permite buscar uma pessoa de B. Se ela já tiver um pedido aberto da peça, a volta abre automaticamente a gaveta desse pedido, mantendo o aviso de A. A lista respeita o recorte, mas a gaveta exibe B. `app/colaboradores/services/uniformes.py:90`, `app/colaboradores/views_uniformes.py:114`, `:130`, `:146`, `:177`.
- A correção deve preservar a escolha da aba e impedir essa abertura automática fora do recorte, conservando os direitos existentes.

**Demais verificações**

1. **Quem vê.** Lista, barra, Histórico e PDF partem do universo autorizado e depois aplicam o supervisor. Central, supervisão e contas sem direito conservam suas permissões. Foto e Pedir mantêm as autorizações anteriores. `app/colaboradores/views_uniformes.py:48`, `:55`, `:165`, `:250`, `app/colaboradores/services/uniformes.py:60`.
2. **De quem é o pedido.** Vale o posto do pedido, inclusive após mudança da ficha. Posto sem dono, inativo ou ausente entra em Sem supervisor. Com dois donos ativos elegíveis, vence o vínculo de maior PK. `app/colaboradores/views_uniformes.py:55`, `app/colaboradores/services/estrutura.py:242`.
3. **Escolha.** A sessão recebe somente os gestos marcados. Endereço explícito, inclusive vazio, prevalece sobre a sessão. X, troca e retorno pela própria aba seguem esse contrato. Valores inválidos produzem lista vazia. `app/core/filtro.py:75`, `:176`, `app/templates/core/_vendo_so.html:5`, `app/colaboradores/views_uniformes.py:34`.
4. **Números.** Barra, lista e PDF usam o mesmo universo recortado. A pílula do Painel continua global, conforme o aval. `app/colaboradores/views_uniformes.py:55`, `:72`, `:88`, `app/colaboradores/services/uniformes.py:257`.
5. **Outras telas.** O campo continua opcional. A Central conserva seu layout e os demais consumidores dos mixins conservam o comportamento anterior pelo argumento padrão. `app/templates/core/_filtro_campos.html:30`, `app/chamados/views.py:885`, `app/colaboradores/mixins.py:203`, `:243`.
6. **Consultas.** Um mapa compartilhado de donos, carregamento conjunto dos pedidos e passos, recorte em memória. A prova cobre 500 pedidos e 11 postos adicionais. `app/colaboradores/views_uniformes.py:50`, `app/colaboradores/services/uniformes.py:231`, `app/colaboradores/tests/test_uniformes.py:294`.
7. **Celular.** A casca do aplicativo ignora a sessão, oculta o campo e aceita o parâmetro explícito. A futura peça 3 ainda precisa de sua própria porta, pois a conta de Campo continua barrada. `app/core/filtro.py:78`, `app/colaboradores/views_uniformes.py:105`, `app/colaboradores/services/uniformes.py:38`.
8. **Gravação.** As portas de pedido, passos e catálogo conservam suas regras. `app/colaboradores/services/uniformes.py:75`, `:143`, `:197`.
9. **Teto.** Conferido pelos acréscimos do patch fornecido, 36/40 de produto e 70/70 de teste. `x_3_construtor.md:21`, `:22`. [nao verificado]
10. **Provas.** O placar fornecido registra quatro curas verdes e os 11 defeitos plantados capturados. `x_2_placar.txt:1`, `:5`, `:15`. Execução nesta cópia [nao verificado].

**Fila**

1. `q=` ou `pedido=` vazio no endereço também suspende a escolha guardada. Ocorrência por navegação normal [nao verificado]. `app/colaboradores/views_uniformes.py:52`.
2. Caso de origem completo das três telas, por mouse e teclado, e comportamento da futura peça 3 [nao verificado]. A sonda de Uniformes dispara a escolha por JavaScript. `app/colaboradores/tests/test_smoke_uniformes.py:112`.

## 02/01 00:14 · sessao 375d606c0c9f · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir as contraprovas e plantar os REDs | onde: app/ponto/calculador/he_diaria.py:165

C = `app/ponto/calculador/`; T = `app/ponto/tests/`; M = `T/test_o280_fechamento.py`.

**BLOQUEIOS — contas pela regra, respostas deduzidas do código**

1. **Retém minutos normais.** CLT, cinco dias de 528 min, carga 2.520. Segunda com entrada às 07h, marco 08h, saída 17h48, pausa 12–13h e HE recusada. A entrada antecipada já saiu do trabalho. Semana deve 5×528−2.520=120. `_retidos` retira mais 60 do trabalho normal. A semana responde 60. `app/docs/LEIS.md:117`, C/pausa_janela.py:122–126, C/he_diaria.py:146–165, C/ajustes_semanais.py:95.
   - **Noite:** cinco jornadas 22–07, pausa 02–03, segunda entra às 21h, HE recusada. Excedente legal=5×480×8/7+60−2.520=282,857. Retirar 60 diurnos deixa 222,857. O código retém 60 noturnos legais de 68,571 e oferece 214,286. C/he_diaria.py:44–50,67; C/ajustes_semanais.py:27–40.
   - **Partido:** segunda 07–12/16–20, grade 08–12/16–20, recusa; quatro dias de 528. Excedente=480+2.112−2.520=72. Retém 60 já excluídos da entrada e oferece 12. C/he_diaria.py:129–165.
   - **Efeito novo no horista:** cinco dias de 480, segunda antecipa 60 sem decisão, janela exclui a entrada. Normais=2.400/6=400. A volta incorpora os retidos indevidos em `legais` e responde 390. C/ajustes_semanais.py:121,159.

2. **Feriado com pausa suprimida.** Grade 08–17, previsto 480, feriado em dobra, intervalo de 60 indenizável, batidas 08–17, consulta falhou. Espera correta da dobra=540−60=480. Código publica 540 em HE100 e seu subconjunto feriado, incluindo os 60 já indenizados. C/he_diaria.py:102–111, C/fechamento.py:63–67; controle autorizado T/test_v3_he_diaria_dos_julgados.py:78–83.

3. **Espera noturna perdida.** CLT, grade 22–06, pausa 02–03, saída 07h sem decisão, prorrogação vigente. Esperam 60 de HE50, todos noturnos. HE50 recebe espera 60; HE50 noturna recebe espera zero. A subdivisão é conhecida. C/noturno.py:117–118, C/fechamento.py:59–67.

4. **Consulta vira dúvida.** Grade CLT 08–14, intervalo indenizável, saída 14h30, consulta indisponível. Autorização muda o piso de intervalo de 15 para 60. A intrajornada devolve causa de consulta; semana incorpora a causa numa representação textual com data. O reflexo sai `duvida`, pois `_rubrica` procura a causa literal. `app/escala/models.py:10–24`, C/intrajornada.py:30–47, C/ajustes_semanais.py:82–92,141–149, C/fechamento.py:39,93.

**D-1 A D-11 — casos do brief**

- D-1. Cumpre. Fevereiro de 2027, 20×504+3×120=10.440, 120 pagos, 120 pendentes, reflexo conhecido 20. C/fechamento.py:123, M:71–79.
- D-2. Cumpre. 480+4×528−2.520=72; retenção negativa vazia. C/he_diaria.py:64, T/test_v3_ajustes_semanais.py:118–120.
- D-3. Cumpre o caso original. 420×8/7+60+4×525−2.520=120. Pausa e espera distintas; extra semanal zero. C/he_diaria.py:162–165, T/test_v3_ajustes_semanais.py:121–126. Ressalva do bloqueio 1.
- D-4. Cumpre o caso original. 180−120=60 à espera em HE100. C/he_diaria.py:150–165, M:175–177. Bloqueios 2–3.
- D-5. Cumpre. 5×528−2.520=120 por semana, sem atribuição a nenhuma das quatro classes. C/fechamento.py:94–95, M:178–184.
- D-6. Cumpre o caso original: 120 pendentes semanais e reflexo 120/6=20, ambos `consulta`. C/noturno.py:116, C/ajustes_semanais.py:107,141–142. Bloqueio 4.
- D-7. Cumpre. Saída órfã, zero conhecido, trabalho indeterminado. C/fechamento.py:54–57, M:128–130.
- D-8. Cumpre. 10.080+240=10.320 trabalhados pelo isento. C/fechamento.py:68–75, M:155–156.
- D-9. Cumpre. Três semanas conhecidas, 3×2.520/6=1.260, quarta em dúvida. C/ajustes_semanais.py:149, C/fechamento.py:96–97, M:188–192.
- D-10. Cumpre. Plantão aberto, HE indeterminada, reflexo não respondido. C/fechamento.py:84–85, M:161–162.
- D-11. Cumpre. `AnnAssign` recolhe `a` e identifica `a()`. Os ramos autorizados são verificados e retirados da busca externa. T/test_s5b_porta_unica.py:72–94,104–105,708–711.

As contas acima derivam dos casos do brief. Execução independente [nao verificado].

**PONTOS DA LEITURA ANTERIOR**

- Fechados: 1, 3, 9, 10, 11, 12 e 13, conforme D-1, D-2 e D-7 a D-11 acima.
- Reservados: 2, 8 e 14, conforme triagem fornecida. C/dia_e_pares.py:112, C/fechamento.py:104,31.
- Ainda abertos: 4, 5 e 7, pelas contraprovas 1–4. C/he_diaria.py:102,165, C/fechamento.py:63–67,93.
- Ponto 6 fechado. C/fechamento.py:94–95.

**CONTROLES ADICIONAIS**

- Pausa no meio: jornada 22–08 sem pausa, sem prorrogação, previsto 360. Indeniza 05–06 e retém 04–05 mais 06–08: 60+180 relógio, distintos. C/he_diaria.py:26–34,162–165.
- Degrau parcialmente consumido: 60 declarados e 90 pendentes resultam em espera 60 a 50% e 30 a 100%. Folga pendente de 240 fica na rubrica própria. C/he_diaria.py:150–165, C/fechamento.py:63–67.
- Janela corte 1: fevereiro 01–28, abril 01–30, março 01–31. Cortes 2 a 28 conservam a fórmula anterior. Padrão continua 2 para os leitores existentes, inclusive `app/folha/export.py:55` e `app/ponto/views.py:1024`. `app/ponto/janelas.py:23–79`.
- Partes somam conhecido e espera por construção. Repetição com ordem invertida coberta pelo teste mensal. C/fechamento.py:43–46,114, M:193–197.
- Teto pelo anexo x_1: produto 16+1+150+21+3+9+15+5=**220**; testes 197+19+2+10=**228**, selo excluído. Numstat independente e hash [nao verificado]. [nao verificado]
- Placar fornecido: 2.572 testes, 12 defeitos plantados pegos. Anexo x_8:1–15. [nao verificado]

**FAMILIA / FILA**

1. Comparação direta de dobra com zero. C/lavratura_dia.py:90.
2. Espera HE100 inferior a um segundo pode ser subtraída de HE50 sem chegar à HE100. C/fechamento.py:65–67.
3. Ordem e isolamento entre várias pessoas ainda sem prova mensal. M:193–197.
4. RED mensal específico de SDF e órfão exatamente na virada ainda [nao verificado]. M:123–130,157–162.

Ocorrência das contraprovas em produção [nao verificado]. Leitura somente.

## 02/01 00:13 · sessao a32f5a7c691b · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: conferir e escrever o lote 1 | onde: CLAUDE.md:214 [nao verificado]

**a) Conferência por lote**

1. **Inteligência — verde.** Caso de origem confirmado: status `aprovado` inexistente nas férias. IN06 também confirmado. `app/inteligencia/views.py:111,255` e `app/ferias/models.py:298`.
2. **Férias — verde.** Juízes existentes. A conferência após a trava reforça a proteção do saldo. `app/ferias/models.py:235,247,342,353` e `app/ferias/services.py:695`.
3. **Holerites — verde.** A emenda expressa da L3 permite a mudança pretendida. A ciência continua sendo ato do titular. `app/docs/LEIS-UI.md:31` e `app/holerite/views.py:1485`.
4. **Robô e aplicativo — verde.** A consulta do lote é somente leitura. A validação das opções já tem autoridade definida. `app/chamados/services/validacao.py:1583` e `app/chamados/services/disputa_emissao.py:1616`.
5. **Miúdos — verde.** As três mudanças reaproveitam regras existentes. `app/pautas/services.py:322`, `app/escala/models.py:1235` e `app/core/regua_cct.py:279`.
6. **Ponto e folha — verde.** Adesão, DNA e descrição de rubricas têm fontes existentes. `app/ponto/services/adesao.py:32`, `app/escala/models.py:378` e `app/folha/rubricas.py:11`.
7. **Crons — verde.** A travessia da produção pode servir ao ensaio. Construtor opus correto. `app/config/crons.py:1984,2106` e `.claude/skills/codex-e-agentes/SKILL.md:24`.
8. **SO REGISTRAR — verde.** Observação 1: o defeito atual contraria a L4, mas seu destino foi expressamente determinado pelo aval. As portas recusam quem não tem direito. `app/docs/LEIS-UI.md:39` e `app/ferias/views.py:290,350`.

**b) Dinheiro, gravado, migration e registro**

Nenhum lote prevê alterar valor pago, gravar fechamento exportado, criar migration ou declarar juiz novo. FE09 acrescenta uma recusa antes das escritas existentes. `CLAUDE.md:193`, `app/ferias/services.py:695` e `app/core/juizes.py:2127`. Resultado futuro na sombra [nao verificado].

**c) Holerites**

A emenda é compatível com a matriz, que conta pessoas com pelo menos um recibo sem assinatura. A seleção para envio já utiliza o recibo da linha. `app/holerite/matriz.py:154` e `app/holerite/views.py:584`.
O primeiro visto pelo titular é compatível com a regra de entrega e com o comportamento atual do aplicativo. `app/api/views.py:1273` e `app/holerite/views.py:1463`.
Observação 2: o caso de PDF indisponível merece prova, pois a entrega pode devolver 404. `app/holerite/views.py:1368`.
Observação 3: o AVISO sobre lembrete precisa de precisão. O reenvio manual considera o visto, mas o cron continua lembrando quem não assinou. `app/holerite/servicos.py:103` e `app/holerite/management/commands/lembrar_holerites.py:76`.

**d) Extra declarada**

Só troca a fonte da leitura da célula nova. O método de `TipoEscala` devolve os mesmos dois valores. Não exige `!` nesse escopo. `app/escala/models.py:378,392,1480`, `app/ponto/management/commands/gerar_celulas.py:128` e `CLAUDE.md:193`.

**e) Mão única**

Executei `bin/mao_unica.py` sobre os caminhos previstos. Mão única: **3, 5 e 6**. O **2** também será se tocar `ferias/models.py`. Seus demais caminhos previstos deram mão dupla. **1, 4 e 7** deram mão dupla. A classificação definitiva depende do diff. `bin/mao_unica.py:26,31,254`. A leitura final dos cinco lotes expressamente exigidos permanece obrigatória.

**f) Vez, alternância e teto**

Corretos. Lote impedido cede a vaga ao seguinte. Respeitam-se a alternância, os tetos individuais, as duas voltas e o comboio montado. `CLAUDE.md:214,277` e `.claude/skills/raias-e-pouso/SKILL.md:42`.

Observação 4: preservar os consumidores atuais da propriedade `custo_mensal` ao permitir dias úteis previamente calculados. `app/colaboradores/views.py:2487`.
Observação 5: anexos locais ausentes. Conferência feita pelos textos fornecidos. Estado efetivo da produção, construtores abertos e registro dos avais recentes [nao verificado].

## 02/01 00:10 · sessao dacf60baf390 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/core/tests/test_modelo_da_casa.py:44

**Construção entregue na cópia.**

- **L-1.** Dez telas na linha da L13. `app/docs/LEIS-UI.md:222`
- **L-2.** Quatro provas locais executadas e dez referências externas conferidas pelo carregador. `app/core/tests/test_modelo_da_casa.py:23-57,127-131`
- **L-3.** Retirada a chamada duplicada de Colaboradores. `app/core/tests/test_modelo_da_casa.py:30,127-131`
- **L-4.** Rejeição de lista vazia, nome repetido, nome sem prova e referência inexistente. `app/core/tests/test_modelo_da_casa.py:48-56`
- **L-5.** Importação dos módulos externos por `import_module` durante os testes. `app/core/tests/test_modelo_da_casa.py:54`
- **L-6.** Medidas preservadas. `app/core/tests/test_modelo_da_casa.py:90-125`

**RED-CERTO — resultados esperados [nao verificado por execução]**

| Teste | Motivo do RED na BASE | Mutante | [nao verificado]
|---|---|---|
| `test_dez_telas_aprovadas` | Lista vazia | Esvaziar a lista da L13 |
| `test_prova_inexistente` | Referência inexistente aceita | Retirar a conferência pelo `TestLoader` |
| `test_guarda_da_lei` | Nome repetido aceito | Retirar a comparação dos comprimentos |

`app/core/tests/test_modelo_da_casa.py:201-213`

**Cinco defeitos a plantar [nao verificado por execução]**

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| Acrescentar `"Sem prova"` | `test_dez_telas_aprovadas:211` |
| Repetir `"Central"` | `test_guarda_da_lei:204` |
| Apontar Postos para método inexistente | `test_prova_inexistente:207` |
| Aumentar linha de Postos para 30px | `app/colaboradores/tests/test_postos_no_modelo.py:47` |
| Retirar arredondamento da gaveta de Ausências | `app/ponto/tests/test_smoke_gaveta_ausencia.py:29` |

Os três primeiros testes pertencem a `app/core/tests/test_modelo_da_casa.py`.

**Teto conferido por `git diff --numstat HEAD`.**

| Arquivo | Entram | Teto |
|---|---:|---:|
| `app/docs/LEIS-UI.md` | 1 | 10 |
| `app/core/tests/test_modelo_da_casa.py` | 40 | 40 |

Conferência estática das dez telas e 14 referências concluída. Diff entregue sem commit. Suíte, RED e mutantes [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0.

## 02/01 00:05 · sessao 4f103959e0a6 · TEXTO-CRU-EM-COMANDO · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED-CERTO e APROVA-DIFF | onde: app/templates/ponto/fila_justificativas.html:68

**Troca aplicada integralmente.** Os 13 hashes dos arquivos resultantes coincidem com os do anexo `x_1_troca.patch`. HEAD permanece na BASE solicitada. [nao verificado]

### Decisões

- **T-1:** escape na saída com `hxEsc`. Gravadores preservados. `app/templates/core/dashboard2.html:261`, `app/chamados/services/regularizacao_ext.py:71`, `app/colaboradores/views.py:1587`.
- **T-2:** aplicado `urlencode`. `app/templates/ponto/fila_justificativas.html:68`.
- **T-3:** guarda ampliada por forma, sem lista de exceções. `app/core/tests/test_contract_template_bem_formado.py:129`.
- **T-4:** foto abre por `this.src`. `app/templates/core/dashboard2.html:249`.
- **T-5:** aparência no navegador [nao verificado].
- **T-6:** TV carrega `hxEsc` antes da montagem inicial. Calendário usa `Number(t.tamanho)` durante a carga. `app/templates/core/painel_tv.html:7`, `app/templates/escala/folga_calendario_editar.html:114`.

Concordo com a troca proposta.

### RED e mutantes

| Teste | Mutante a aplicar | [nao verificado]
|---|---|
| Dashboard, `test_smoke_texto_cru.py:39` | Retirar `hxEsc` da observação. |
| Turnos, `test_smoke_texto_cru.py:44` | Retirar `hxEsc` do nome. |
| TV, `test_smoke_texto_cru.py:47` | Retirar `hxEsc` de `exib`. |
| Status, `test_smoke_texto_cru.py:50` | Retirar `urlencode`. |
| Guarda, `test_contract_template_bem_formado.py:205` | Suprimir a detecção de campos após textos entre aspas. |

Sintaxe Python conferida. Execução dos RED, mutantes e suíte [nao verificado], conforme atribuição à sessão. [nao verificado]

### Teto

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 36 | 45 |
| Testes | 80 | 90 | [nao verificado]

Contagem conferida por `git diff --numstat HEAD`, somando as 53 linhas do novo `app/core/tests/test_smoke_texto_cru.py:1`.

Diff entregue na cópia, pendente de certificação.

## 02/01 00:04 · sessao be6f3736e468 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | defeitos T=6 B=2 | proximo: RED e construção em dois commits | onde: app/templates/colaboradores/partials/painel_posto.html:90

## A — A caça

O arquivo `x_1_aval.txt` não estava na cópia. Usei o aval transcrito no pedido. A confirmação do hash e os resultados em produção ficam [nao verificado].

Nas referências abaixo, `painel_posto.html`, `_posto_semana.html` e `_gaveta_posto_script.html` são os arquivos de `app/templates/colaboradores/partials/`.

### Inventário da gaveta

| Elemento na tela | Promessa e funcionamento comprovado |
|---|---|
| Nome do posto em Postos | Abre por clique ou Enter no botão da linha. `_postos_tabela.html:14-17` → `abrirPainelPosto`, `_gaveta_posto_script.html:26-33`. |
| Nome do posto em Gestão de campo | Abre a mesma gaveta quando possui os dois direitos de leitura. `app/templates/core/partials/_supervisores_moldes_postos.html:4`, `app/core/views_painel_campo.py:130`. |
| Fechar × | Fecha a gaveta e dispara `drawer:fechou`. Escape também fecha. `app/templates/core/_drawer_generico.html:8,100-120`. |
| Nome, empresa, praça, supervisor | Cadastro do posto e dono consultado por `donos_dos_postos`. `painel_posto.html:14-16`, `app/colaboradores/views.py:729-733`. |
| Aguardando revisão do DP | Depende de `posto.revisar`. `painel_posto.html:25-27`. |
| Trocar | Abre a lista de supervisores somente no clique. `_gaveta_posto_script.html:182-203`. |
| Escolher | Mesmo mecanismo quando o posto está sem supervisor. `painel_posto.html:18`. |
| Campo Supervisor | Lista os habilitados e a opção sem supervisor. Preserva o titular impedido de receber novos postos. `_gaveta_posto_script.html:182-197`. |
| Gravar supervisor | POST de `supervisor` e `visto`, pela porta da supervisão. `_gaveta_posto_script.html:205-211`, `app/core/views_supervisao_campo.py:154-164`. |
| Sem supervisor | POST para retirar o supervisor atual. `_gaveta_posto_script.html:210`, `app/core/views_supervisao_campo.py:161`. |
| Desfazer | Envia o identificador do ato à porta `supervisao_campo_desfazer`. `_gaveta_posto_script.html:275-276`, `app/core/views_supervisao_campo.py:167-169`. |
| Equipe (N) | Mostra os colaboradores ativos vinculados no cadastro. `painel_posto.html:34`, `app/colaboradores/services/gaveta_posto.py:28-42`. |
| Matrícula | `c.matricula_hasner`. A ficha completa mostra o mesmo campo. `painel_posto.html:57`, `app/templates/colaboradores/detalhe.html:12`. |
| Escala de hoje | Tipo do vínculo vigente no dia e eventual divergência de posto. `painel_posto.html:58`, `app/colaboradores/services/gaveta_posto.py:39-50`. |
| Entrada | Horário da entrada do turno aberto, com data quando anterior a hoje. `painel_posto.html:59`. |
| Marca verde | Existe se houver turno aberto. `painel_posto.html:56,70`, `app/colaboradores/services/gaveta_posto.py:31-35`. |
| Abrir | Abre a ficha da pessoa no drawer genérico. `painel_posto.html:61`, `app/templates/core/_drawer_generico.html:129-151`. |
| Tirar do posto | Confirma e envia `colab_id`. `_gaveta_posto_script.html:174-178`, `app/colaboradores/views.py:857-884`. |
| Adicionar colaborador | Abre a aba e solicita a lista de candidatos. `painel_posto.html:36-37`, `_gaveta_posto_script.html:35-40`. |
| Sem posto | Restringe a ativos sem posto cadastrado. `app/colaboradores/views.py:758-761`. |
| Mesma praça | Restringe aos postos da praça, excluindo o destino. `app/colaboradores/views.py:759-763`. |
| Todos | Ativos de fora do posto atual. `app/colaboradores/views.py:758-764`. |
| Buscar por nome ou CPF | Consulta cumulativa a partir de dois caracteres. Uma letra mantém o universo do recorte. `app/colaboradores/views.py:755-763`, `test_gaveta_do_posto.py:406-413`. |
| Caixa de seleção de pessoa | Guarda pessoa e posto observado, inclusive entre filtros diferentes. `_gaveta_posto_script.html:92-125`. |
| Desmarcar × | Retira a seleção local e desmarca a caixa correspondente. `_gaveta_posto_script.html:122-126`. |
| Pôr N pessoas no posto | N vem das marcações locais. Envia `colab_id` e `posto_de_<id>`. `_gaveta_posto_script.html:128-132,291-299`. |
| Semana | Busca `?semana=` somente quando a aba é aberta. `_gaveta_posto_script.html:39,43-53`, `app/colaboradores/views.py:725-727`. |
| ← Semana anterior | Solicita a segunda-feira anterior. `_posto_semana.html:13`, `app/colaboradores/services/gaveta_posto.py:63`. |
| Período da semana | Segunda a domingo, incluindo ano. `_posto_semana.html:14`, `app/escala/services/semana_do_posto.py:51`. |
| → Semana seguinte | Solicita a segunda-feira seguinte. `_posto_semana.html:15`. |
| Sete datas e estados diários | Vêm de `grade_do_posto` e `CelulaDia`. `_posto_semana.html:23-29`, `app/colaboradores/services/gaveta_posto.py:53-69`. |
| Oito estados da legenda | Vêm de `SITUACOES`, na ordem definida pelo serviço. `_posto_semana.html:38-39`, `app/colaboradores/services/gaveta_posto.py:16-25`. |
| Dados do posto | Exibe praça, cidade, endereço, número e estado. `painel_posto.html:98-107`. |
| Latitude, longitude e raio | Campos do cadastro, coordenadas exibidas com cinco casas. `painel_posto.html:110-116`, `app/templates/colaboradores/posto_form.html:89-97`. |
| Mapa | Carrega Google Maps ao abrir Dados, com marcador, zoom 16 e círculo do raio. `_gaveta_posto_script.html:55-69`. |
| Abrir no Google Maps | Link externo com as coordenadas cadastradas. `painel_posto.html:118-119`. |
| Editar posto | GET `postos/<pid>/editar/`, função `form_posto`. `painel_posto.html:128-130`, `app/colaboradores/urls.py:49`. |
| Desativar posto | Confirma e envia POST. Recusa enquanto houver colaboradores ativos. `painel_posto.html:131-135`, `app/colaboradores/views.py:1085-1098`. |
| Reativar posto | Mesma porta, grava `ativo=True`. `app/colaboradores/views.py:1099-1103`. |
| Avisos e recusas | Busca, semana e mapa exibem falhas. POST 409 informa motivo e atualiza a seleção ou gaveta. `_gaveta_posto_script.html:43-88,137-172`. |

### Números comparados

- **Equipe:** bate com Colab. de Postos (`app/colaboradores/models.py:281`) e com Gestão de campo (`app/core/views_supervisao_campo.py:44-53`). O teste `test_a_tabela_e_a_gaveta_contam_a_mesma_gente` cobra quatro pessoas e um turno aberto (`app/core/tests/test_painel_campo_postos.py:95-102`).
- **Durante a gravação:** a lista de fundo permanece temporariamente antiga. O teste exige 1 antes, 1 com a gaveta aberta e 3 depois de fechar. É comportamento existente que deve ser preservado (`app/core/tests/test_smoke_gaveta_do_posto.py:231-254`).
- **Semana:** compartilha `grade_do_posto` com a apuração semanal. Cadastro e escala podem divergir legitimamente. `test_e_a_grade_do_posto_com_hoje_e_futuro_em_previsto` compara célula por célula (`test_gaveta_do_posto.py:472-485`).
- **Pessoas marcadas:** o número do botão corresponde aos campos enviados. O escritor elimina IDs duplicados (`_gaveta_posto_script.html:103-132`, `app/colaboradores/views.py:811-814`).
- **Raio:** a origem é `posto.raio_metros` nas duas telas. A condição de existência do GPS diverge, conforme T3 abaixo.
- **Escala da ficha:** a gaveta do posto usa vínculo vigente hoje. A gaveta individual usa `escala_ativa`. Igualdade em todas as transições de vínculo [nao verificado] (`app/colaboradores/services/gaveta_posto.py:43-49`, `painel_colaborador.html:96-98`).

### Defeitos encontrados

| Classe | Defeito, caso e troca proposta |
|---|---|
| T1 | **Texto falso.** `painel_posto.html:90` promete que a escala fica como está. Dora transferida do Sul para Norte ganha novo vínculo no destino, preservando empresa (`test_gaveta_do_posto.py:212-223`). Trocar por `O posto do cadastro muda na hora. O vínculo de escala, quando aplicável, muda a partir de amanhã. A empresa fica como está.` |
| T2 | **Setas sem efeito no limite de um ano.** `gaveta_posto.py:63,72-79`, `_posto_semana.html:13,15`. Caso: ampliar `test_a_semana_pedida_e_o_pedido_ilegivel` com as duas datas extremas. Entregar `anterior` somente se `segunda > hoje - timedelta(days=365)` e `seguinte` somente se `domingo < hoje + timedelta(days=365)`. Envolver cada botão em `{% if anterior %}` ou `{% if seguinte %}`. |
| T3 | **GPS contraditório.** A lista aceita latitude sozinha, enquanto Dados exige latitude e longitude. Caso já montado com longitude nula em `test_gaveta_do_posto.py:183-194`. Trocar as duas condições `if p.latitude` por `if p.latitude and p.longitude` em `_postos_tabela.html:24-25`. |
| T4 | **Editar e Desativar/Reativar perdem a origem e os filtros.** Caso: Norte aberto por Gestão de campo com praça selecionada, ou Postos com empresa filtrada. `painel_posto.html:128-131`, `app/colaboradores/views.py:1077,1091-1103`, `app/templates/colaboradores/posto_form.html:8,134`. Usar `{% next_para 'colaboradores:editar_posto' posto.pk da_pagina_pai=True %}` e o equivalente para `toggle_posto`. Resolver a volta por `destino_volta`, propagar `voltar_url` aos renders do formulário e usar esse destino em Voltar, Cancelar e nas respostas. O juiz já existe em `app/core/respostas.py:80-120`. |
| T5 | **Motivo da recusa pode desaparecer se a releitura falhar.** `_gaveta_posto_script.html:164-172`. Caso: Caio mudou de posto antes de Tirar e o GET seguinte falha (`test_gaveta_do_posto.py:342`). Acrescentar `dizer(raiz, recusa.erro);` antes de solicitar a releitura. |
| T6 | **Semana pode receber resposta antiga.** `_gaveta_posto_script.html:39,43-53`. Caso: pedir semana anterior, abrir Equipe, retornar à Semana antes da resposta. Acrescentar `lugar.dataset.carregando = '1'`, limpar no `finally` e impedir nova leitura enquanto existir essa marca. Caso de navegador ainda [nao verificado]. |
| B1 | BACKLOG — Postos oferece abertura da gaveta à conta com `ver_postos` sem `ver_cadastro`, que recebe 404. A porta de Gestão de campo já exige ambos. Caso: conta equivalente à de `test_painel_campo_postos.py:194-202`, aberta em Postos. `app/colaboradores/views.py:719-723,888-890`, `_postos_tabela.html:14-17`. |
| B2 | BACKLOG — A porta Pôr aceita destino inativo, enquanto Desativar recusa posto com ativos. Caso proposto: desativar Norte vazio e pôr Dora sem escala. `app/colaboradores/views.py:809-845,1093-1098`, `painel_posto.html:36-37`. |

- **Filtros:** os três recortes da busca têm prova. Uma letra sem refinamento é comportamento explicitamente testado (`test_gaveta_do_posto.py:399-413`).
- **Vazio:** Equipe vazia, semana sem escala e dia sem escala definida possuem mensagens distintas (`painel_posto.html:72`, `_posto_semana.html:17,36`, `test_gaveta_do_posto.py:468`).
- **Teclado:** os controles internos são botões, campos e links. Falta à abertura do posto receber o foco da moldura, previsto em 4a (`app/templates/core/_drawer_generico.html:40,108`).
- **Texto cru:** nomes usam interpolação escapada, `textContent`, `new Option` e `format_html`. Não achei caminho de nome do banco chegando cru neste painel (`_gaveta_posto_script.html:97-99,189-193`, `app/colaboradores/views.py:740`). A segurança geral do drawer genérico permanece [nao verificado].

## B — Dossiê da peça

### 1. Trocas do aval

- **4a, moldura:** acrescentar `[data-gaveta-posto]` aos seletores `:is([data-aus-painel],[data-colab-painel])` em `app/static/css/hasner-ponto.css:440-446,454`. Preservar o raio `12px 0 0 12px`.
- **4a, abrirDrawer:** em `app/templates/core/_drawer_generico.html:16`, acrescentar à expressão existente `|| /^\/colaboradores\/postos\/\d+\/painel\/(?:[?#]|$)/.test(url || '')`. Acrescentar o marcador aos seletores de foco das linhas 40 e 108. O título permanece Posto, pois a substituição por Colaborador depende exclusivamente de `ficha`, linha 22.
- **4a, rolagem:** aplicar ao painel do posto `height:100%;overflow-y:auto;min-height:0;box-sizing:border-box` e espaço interno. Na regra móvel existente, acrescentar o posto aos três seletores. O aval cita corretamente o início do bloco em `hasner-ponto.css:485`, com regras em 486-488.
- **4a, após gravar:** preservar a devolução de foco mesmo quando o nó do painel for substituído e conservar o aviso que precede a raiz no POST. `_gaveta_posto_script.html:142,169,224`, `app/colaboradores/views.py:737-741`.
- **4b, cabeçalho:** nome e identificação já estão em `painel_posto.html:14-24`. Usar um cabeçalho flexível e mover o link das linhas 128-130 para lá, com `Editar` dentro do mesmo `{% if pode_editar %}`.
- **4b, Dados:** conservar integralmente o formulário de Desativar/Reativar das linhas 131-135.
- **4c, Equipe:** trocar a tabela da linha 48 por `<table class="hx-table-modelo">`, retirar estilos concorrentes de cabeçalho, borda e padding. Preservar `data-equipe`, `data-em-turno`, conteúdo e botões.
- **4c, Semana:** mesma troca em `_posto_semana.html:20-29`, mantendo realce de hoje, todas as etiquetas e dicas.
- **4c, Dados:** aproveitar `class="colab-dados"` e `class="colab-linha"` do modelo existente (`hasner-ponto.css:465-469`), com rótulo e valor em duas células. Manter endereço condicional e estado (`painel_posto.html:98-107`).
- **4c, mapa:** conservar o bloco 109-125 e `desenharMapa`, `_gaveta_posto_script.html:55-69`.
- **5:** manter IDs das abas, atributos `data-*`, payloads, permissões e métodos HTTP. As rotas estão enumeradas em `app/colaboradores/urls.py:49-54` e `app/core/urls.py:63-70`.

### 2. Leitores e escritores

- As duas cascas carregam o mesmo CSS e drawer genérico (`app/templates/base.html:17,406`, `app/templates/base_app.html:17,154`). Postos estende `base.html`, linha 1. Gestão de campo estende `base_tpl` (`painel_campo.html:1`).
- `painel_posto.html` é renderizado por `painel_posto` no GET e após Pôr/Tirar (`app/colaboradores/views.py:718-741,853,884`). `_posto_semana.html` é o fragmento do GET com `semana`, linhas 725-727.
- O controlador comum é incluído por `app/templates/colaboradores/postos.html:57` e `app/templates/core/painel_campo.html:23`. Espera os marcadores e IDs existentes.
- GPS depende da opção de abertura com moldura para invalidar resposta atrasada (`app/static/js/geo-colab-map.js:35`). O acréscimo deve ser específico para a rota do posto.
- Pôr grava cadastro, histórico e eventual vínculo de escala por `colaborador.gravar`, `registrar_evento_de_vinculo` e `levar_vinculo_para_posto` (`app/colaboradores/views.py:832-850`).
- Tirar grava posto nulo e histórico (`app/colaboradores/views.py:869-884`). Supervisor e Desfazer escrevem por `estrutura.por_postos_supervisor`, `tirar_posto_supervisor`, `desfazer_supervisao` (`app/core/views_supervisao_campo.py:154-169`).
- Editar usa `estrutura.atualizar_posto`, Desativar/Reativar usa `estrutura.gravar_posto_ativo` (`app/colaboradores/views.py:1069-1077,1102-1103`). Nenhum escritor precisa mudar sua gravação.

### 3. Testes leitores [nao verificado]

Em `app/colaboradores/tests/test_gaveta_do_posto.py`:

- **EquipeTest, 90-178:** `test_o_topo_diz_posto_empresa_praca_e_supervisor`, `test_o_supervisor_do_posto_so_se_troca_com_gerir_usuarios_e_em_posto_ativo`, `test_a_lista_de_supervisores_so_vem_no_clique_e_so_com_quem_esta_ativo`, `test_a_equipe_diz_quem_esta_em_turno_a_entrada_e_a_escala_de_hoje`, `test_entrada_de_ontem_mostra_o_dia`, `test_quem_foi_desligado_nao_aparece`, `test_as_consultas_nao_crescem_por_pessoa`, `test_abrir_a_gaveta_nao_calcula_a_semana`.
- **Cai e pode mudar:** `test_o_mapa_e_as_acoes_moram_em_dados_do_posto`, linha 183. Retirar Editar do conjunto exigido dentro de Dados e exigir a rota no cabeçalho. Manter mapa, endereço e toggle.
- **PorVariasPessoasTest, 198-323:** `test_tres_pessoas_entram_com_tres_linhas_de_historico`, `test_o_posto_e_a_escala_mudam_sem_trocar_empresa`, `test_o_aviso_da_escala_diz_o_nome_de_cada_pessoa`, `test_uma_recusa_no_meio_nao_grava_nenhuma`, `test_quem_saiu_do_posto_que_a_tela_mostrava_tambem_recusa`, `test_a_recusa_deixa_no_log_quem_pediu_e_por_que`, `test_pessoa_que_saiu_do_cadastro_recusa_o_pedido_inteiro`, `test_a_mudanca_que_chega_antes_da_trava_tambem_recusa`, `test_falha_no_meio_da_gravacao_desfaz_as_anteriores`, `test_a_mesma_pessoa_duas_vezes_grava_uma_linha_so`, `test_pedido_sem_ninguem_ou_ilegivel_nao_grava`.
- **TirarDoPostoTest, 334-342:** `test_tirar_grava_uma_linha_e_devolve_a_gaveta`, `test_quem_ja_saiu_do_posto_nao_perde_o_lugar_novo`.
- **PermissaoTest, 362-378:** `test_sem_editar_postos_nada_de_por_tirar_editar_ou_desativar`, `test_quem_nao_abre_a_gaveta_tambem_nao_grava_por_ela`.
- **BuscaTest, 399-430:** `test_os_tres_filtros`, `test_acha_por_nome_sem_acento_e_por_cpf`, `test_uma_letra_ainda_nao_busca`, `test_cada_pessoa_diz_o_posto_atual_e_o_cpf_nao_sai`, `test_trinta_por_vez_e_diz_que_ha_mais`, `test_so_ativos`.
- **SemanaTest, 462-512:** `test_cada_dia_tem_o_seu_nome_e_de_hoje_em_diante_e_previsto`, `test_semana_que_a_escala_ainda_nao_alcancou_nao_diz_que_ninguem_trabalha`, `test_e_a_grade_do_posto_com_hoje_e_futuro_em_previsto`, `test_quando_o_juiz_recusa_o_dia_fica_a_conferir`, `test_a_tela_tem_legenda_setas_e_diz_que_segue_a_escala`, `test_a_semana_pedida_e_o_pedido_ilegivel`, `test_quem_foi_posto_so_no_cadastro_nao_aparece`, `test_a_semana_pede_as_mesmas_permissoes_da_gaveta`.
- **Cai e pode mudar:** `app/colaboradores/tests/test_gaveta_da_ficha.py:82-84`, `test_gaveta_nas_portas_e_cascas`, linha 131. O caso Posto está em `outras`, linha 143. Exigir padding zero e cantos arredondados, mantendo título Posto e a prova de resposta atrasada.

Outros leitores localizados:

- `app/core/tests/test_smoke_gaveta_do_posto.py:231-361`: `test_o_caso_de_origem_nas_duas_cascas`, `test_a_pagina_de_postos_abre_a_mesma_gaveta_com_mapa_semana_e_tirar`, `test_a_recusa_aparece_na_gaveta_e_quem_mudou_sai_da_marcacao`, `test_a_pressa_nao_troca_a_lista_nem_a_gaveta_e_grava_uma_vez`, `test_fechar_o_posto_cancela_a_busca_antes_de_abrir_o_historico`, `test_trocar_posto_por_pessoa_cancela_busca_pendente_nas_duas_cascas`, `test_o_censo_ve_o_clique_e_o_registro_solta_a_porta`.
- `app/core/tests/test_smoke_supervisao_campo.py:731,918,1236,1426,1574`: `test_o_caso_de_origem_arrastando`, `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, `test_permissao_da_gaveta_entra_e_sai_pela_releitura`, `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`, `test_a_gaveta_nao_tira_sem_querer_o_posto_de_quem_nao_esta_ativo`.
- `app/core/tests/test_painel_campo_postos.py:79,95,104,194,237`: `test_empresa_equipe_e_em_turno_agora`, `test_a_tabela_e_a_gaveta_contam_a_mesma_gente`, `test_uma_equipe_alimenta_os_postos_as_pracas_e_a_carga_do_supervisor`, `test_a_linha_abre_so_com_as_duas_permissoes_da_gaveta`, `test_as_paginas_que_abrem_a_gaveta_usam_o_mesmo_script`.
- `app/colaboradores/tests/test_postos_no_modelo.py:70` — `test_postos_no_modelo`. `app/core/tests/test_selo_performance.py:432` — `test_postos_painel`. `app/colaboradores/tests/test_contas_setores_catalogo.py:324` — `test_r8_as_duas_flags_de_campo`.
- Guardas compartilhadas: `test_smoke_gaveta_ausencia.py:186-191`, `test_drawer_ausencia_no_molde.py:98`, `test_retrato_no_drawer.py:273`, `test_volta_calendario_drawer.py:21`, `test_hx_nao_se_captura_no_load.py:67`, `test_pilula_uma_medida.py:39`.
- Previsão: as duas provas explicitamente identificadas acima caem pela aparência antiga. As demais devem ser preservadas. Resultado da suíte e censo exaustivo dos leitores indiretos [nao verificado]. [nao verificado]

### 4. RED e dez defeitos para plantar

| RED proposto | Motivo atual ou guarda de regressão |
|---|---|
| `test_posto_tem_moldura_nas_duas_portas_e_cascas` | Hoje os seletores excluem `data-gaveta-posto`. CSS:440-446. Exercitar 1920×950 e 1366×650, mouse e teclado. |
| `test_editar_no_alto_e_toggle_em_dados` | Editar ainda fica em Dados (`painel_posto.html:128`). |
| `test_equipe_semana_e_dados_no_modelo` | As tabelas ainda têm estilo próprio (`painel_posto.html:48`, `_posto_semana.html:20`). |
| `test_posto_roda_ate_o_fim_no_celular` | Guarda da extensão da regra móvel de CSS:485-488. |
| `test_posto_por_tirar_semana_supervisor_desfazer` | Guarda funcional da aparência nova, reutilizando o smoke existente. Não há RED funcional demonstrado hoje. |
| `test_post

[truncado em 20000 de 22947 caracteres]

## 02/01 00:03 · sessao 63b73f13abff · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | defeitos T=22 B=8 | proximo: RED da peça 1 | onde: app/templates/colaboradores/calendario_partial.html:43

O aval veio pelo anexo raspado. O arquivo `x_1_aval.txt` está ausente da cópia. Das 22 ocorrências T, 4 pertencem ao item (3), 5 são correções adicionais propostas e 13 ficam na fila por restrição do aval. Casos descritos para dados de teste, execução [nao verificado]. [nao verificado]

## A. CAÇA — AS PORTAS

- **Espelho na gaveta da ficha** — carrega o calendário por GET, ao selecionar a aba. `app/templates/colaboradores/partials/painel_colaborador.html:54,177`, `app/templates/core/_drawer_generico.html:185`.
- **Calendário de Ponto na ficha completa** — carrega automaticamente o mesmo GET. `app/templates/colaboradores/detalhe.html:170–186`.
- **Resolver** — HE abre semana, demais casos abrem competência. Exige direito de cadastro. `app/chamados/views_resolver.py:594–608`.
- **Cadastro x realidade** — ação C5 abre ficha completa, sem período explícito. `app/escala/services/cadastro_realidade.py:829–831`, `app/templates/escala/cadastro_x_realidade.html:31`.
- **Furos** — inclui diretamente legenda e grade, em datas livres. `app/templates/relatorios/furos.html:36–50`, `app/relatorios/furos.py:184–188`.
- **Voltar do chamado** — pílula leva envelope com período, pessoa e origem. O Voltar o consome e a gaveta reabre. `app/templates/colaboradores/calendario_partial.html:2–3`, `app/templates/chamados/detalhe_local.html:12–13`, `app/templates/core/_drawer_generico.html:128–200`.

### Controles do calendário

Todos os seis controles de período chegam à rota `colaboradores:calendario_ponto`, `app/colaboradores/urls.py:34`, função `app/colaboradores/views.py:2257`.

- **←** — promete período anterior, envia mês anterior e perde Quinzena/Semana. `app/templates/colaboradores/calendario_partial.html:46–48`.
- **→** — mesmo defeito no sentido seguinte. `app/templates/colaboradores/calendario_partial.html:50–52`.
- **Mês** — mês civil correspondente ao par mês/ano recebido. `app/templates/colaboradores/calendario_partial.html:56`, `app/colaboradores/services/calendario.py:459`.
- **Quinzena** — envia invariavelmente `dia=1`. `app/templates/colaboradores/calendario_partial.html:59`.
- **Semana** — omite dia, serviço usa o dia de hoje mesmo em outro mês. `app/templates/colaboradores/calendario_partial.html:62`, `app/colaboradores/services/calendario.py:429–437`.
- **Competência** — usa corte da empresa. Correto pelo código. `app/templates/colaboradores/calendario_partial.html:65`, `app/colaboradores/services/calendario.py:424–428`.
- **ADMIN** — aparece quando descrição da escala acende, abre Resolver filtrada pela pessoa. `app/colaboradores/views.py:2294–2296`, `app/chamados/views_resolver.py:77–85`.
- **Ponto de presença geo** — abre detalhes da entrada principal. `app/templates/colaboradores/partials/_calendario_grade.html:85–90`, `app/ponto/views.py:3517`.
- **× do detalhe geo** — fecha modal. `app/templates/colaboradores/partials/_geo_modal.html:6`.
- **Trocar plantão** — abre gaveta de troca. `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/ponto/urls.py:60–63`.
- **Tornar dia de trabalho** — alteração de feriado pela porta existente. `app/templates/colaboradores/partials/_calendario_grade.html:98–100`, `app/ponto/views.py:3744`.
- **Chip de ausência** — abre registro em Ausências. Na Resolver é informativo. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/ponto/views.py:2219–2247`.
- **#Chamado** — abre chamado local ou seleciona caso da Resolver. `app/templates/colaboradores/partials/_calendario_grade.html:121`, `app/chamados/views.py:410`.
- **Horário** — abre opções de decisão da marcação para quem regulariza. `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- **Inverter tipo** — POST de inversão. `app/ponto/views.py:3531–3542`.
- **Motivo da retratação** — catálogo ativo, obrigatório. `app/templates/colaboradores/partials/_calendario_grade.html:142`, `app/colaboradores/views.py:2278–2284`.
- **Observação** — complemento opcional da retratação. `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- **Não foi trabalho (retratar)** — POST de retratação. `app/ponto/views.py:3548–3557`.
- **Desfazer retratação** — POST sujeito ao prazo existente. `app/templates/colaboradores/partials/_calendario_grade.html:146`, `app/ponto/views.py:3560–3568`.
- **Ver ausência/Desfazer** — abre registro, não executa o desfazer diretamente. `app/templates/colaboradores/partials/_calendario_grade.html:156`.
- **Checkbox do dia** — seleciona data para lote. `app/templates/colaboradores/partials/_calendario_grade.html:162`.
- **Resolver dia** — abre decisões disponíveis. `app/templates/ponto/partials/_veredito_dia.html:7–81`.
- **Confirmar horário implausível** — confirmação obrigatória quando oferecida. `app/templates/ponto/partials/_veredito_dia.html:24`.
- **Motivo implausível** — texto obrigatório, máximo 300 caracteres. `app/templates/ponto/partials/_veredito_dia.html:29`.
- **Validar horário** — POST F1a. `app/templates/ponto/partials/_veredito_dia.html:32`, `app/ponto/views.py:3648–3655`.
- **Motivo** — texto enviado junto ao veredito. `app/templates/ponto/partials/_veredito_dia.html:53`.
- **Trabalhou no horário da escala** — POST `trabalhou`. `app/templates/ponto/partials/_veredito_dia.html:58`.
- **Não trabalhou (falta)** — POST `faltou`. `app/templates/ponto/partials/_veredito_dia.html:61,71`.
- **Tipo de ausência** — escolha do catálogo. `app/templates/ponto/partials/_veredito_dia.html:62`.
- **Justificado** — POST com o tipo escolhido. `app/templates/ponto/partials/_veredito_dia.html:62`.
- **Cobrar este dia** — aciona pergunta no aplicativo. `app/templates/ponto/partials/_veredito_dia.html:64`, `app/chamados/views_cobrar.py:419–441`.
- **Motivo do abono** — campo obrigatório. `app/templates/ponto/partials/_veredito_dia.html:79`.
- **Botões de abono** — rótulos e códigos do catálogo. `app/templates/ponto/partials/_veredito_dia.html:80`.
- **DP** — abre pauta ancorada na pessoa e no dia. `app/templates/colaboradores/partials/_calendario_grade.html:167`.
- **Motivo em lote** — texto compartilhado pelas datas selecionadas. `app/templates/ponto/partials/_veredito_lote_barra.html:8`.
- **Trabalharam no horário da escala** — veredito coletivo. `app/templates/ponto/partials/_veredito_lote_barra.html:10`.
- **Faltas** — veredito coletivo. `app/templates/ponto/partials/_veredito_lote_barra.html:11`.
- **Tipo de ausência em lote** — catálogo. `app/templates/ponto/partials/_veredito_lote_barra.html:12`.
- **Justificados** — veredito coletivo. Os três POST chegam a `app/ponto/views.py:3618–3703`.

### Números e telas irmãs

O rodapé conta os próprios dias produzidos pelo calendário. Furos inclui a mesma grade e chama o mesmo serviço. Para janelas iguais, a fonte é comum. `app/colaboradores/services/calendario.py:1090–1107`, `app/relatorios/furos.py:184–188`.

- **Título e números das setas** — datas de navegação, com defeitos descritos abaixo. `app/colaboradores/services/calendario.py:1041–1048,1133`.
- **Dia do mês** — data da linha, mesma data do espelho. `app/templates/colaboradores/partials/_calendario_grade.html:83`, `app/templates/ponto/espelho.html:154`.
- **Horários** — batidas vivas e retratadas, compartilhadas com espelho. `app/colaboradores/services/calendario.py:876–889`, `app/templates/ponto/espelho.html:160–163`.
- **Fim da ausência** — data do próprio registro. `app/colaboradores/services/calendario.py:935–944`.
- **Número do chamado** — ID do chamado vivo indexado pelo dia. `app/colaboradores/services/calendario.py:690–707`.
- **Extra 50%/100%** — rubricas lavradas. Espelho usa mesma origem, com diferença de apresentação e tolerância. `app/colaboradores/services/calendario.py:949–958,994–1011`, `app/templates/ponto/espelho.html:301–314`.
- **Atraso** — minutos da rubrica, espelho apresenta horas. Mesma origem. `app/colaboradores/services/calendario.py:949–958`, `app/templates/ponto/espelho.html:301–314`.
- **Antecipada** — idem, rubrica própria. `app/colaboradores/services/calendario.py:949–958`.
- **Ok** — `resumo.ok`, status D4. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:189`.
- **Falta decidida** — `resumo.faltas`, status falta. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:193`.
- **Com HE** — dias com selo HE. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:197`.
- **Trab. folga** — conta `folga_trabalhada`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:201`.
- **Irreg.** — conta `irregular`, coincide com `nfuro` de Furos para a mesma janela. `app/templates/colaboradores/partials/_calendario_grade.html:205`, `app/relatorios/furos.py:146–169`.
- **Escala?** — conta `escala_suspeita`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:209`.
- **Folgas** — conta `folga`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:213`.
- **Abertos** — conta `aberto`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:217`.
- **Sem certidão** — conta `sem_certidao`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:221`.
- **Sem dados** — conta `sem_dados`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:225`.
- **Detalhe geo** — amostras, dentro, fora, mock, distância máxima e medidas individuais. Fonte `app/ponto/services/presenca.py:108–139`. Tela irmã [nao verificado].
- **Furos: Empresa**, **De**, **Até**, **Gerar** e **PDF** filtram o conjunto por empresa/janela. `app/templates/relatorios/furos.html:8–17`, `app/relatorios/views.py:1598–1633`.
- **Universo**, **Com pendência**, **Limpos** — pessoas, sendo limpos a diferença entre universo e pendentes. **Mostrar** acrescenta `todos=1`. `app/relatorios/views.py:1611–1615`, `app/templates/relatorios/furos.html:18`.
- **LIMBO** — quantidade de escalas do diagnóstico. **+N** — quantidade de descrições de furos além das primeiras 12. `app/templates/relatorios/furos.html:22,47`.

### Defeitos T que entram

- **T1. Setas perdem modo.** Caso de origem, 20/01/2027. Troca no dossiê abaixo. `app/templates/colaboradores/calendario_partial.html:43–52`.
- **T2. Dia inicial errado.** Quinzena de 20/01 abre 01–15, Semana de dezembro usa dia 20. Entregar `dia_modo` pelo serviço. `app/templates/colaboradores/calendario_partial.html:59–63`.
- **T3. Título errado.** Quinzena/Semana exibem mês, Março sem cedilha. Entregar intervalo pronto. `app/colaboradores/services/calendario.py:1133`.
- **T4. Teclado.** Seis âncoras sem `href`, não entram na navegação normal por Tab. Acrescentar `href` igual a `hx-get`. `app/templates/colaboradores/calendario_partial.html:46–67`.
- **T5. Volta da Quinzena.** GET sem dia, envelope antigo `dia=20`, chamado em 05/01. Volta pode abrir segunda metade. Trocar argumento por `data_ini.day if modo == 'quinzena' else GET.get('dia')`. `app/colaboradores/services/calendario.py:1135`.
- **T6. Falha silenciosa da gaveta.** Simular GET 403/500. Trocar por `.then(function(r){ if(!r.ok) throw Error('Falha no calendário'); return r.text(); })` e acrescentar `.catch(function(){ cont.textContent='Calendário indisponível. Reabra a aba para tentar novamente.'; });`. `app/templates/core/_drawer_generico.html:193–200`.
- **T7. Nome fixo da aba.** Janeiro aberto, navegar dezembro, aba continua janeiro. Trocar `Espelho {{ mes_atual }}` por `Espelho`. `app/templates/colaboradores/partials/painel_colaborador.html:56`.
- **T8. Título externo da Resolver.** Abrir HE, selecionar Mês, cabeçalho continua semana. Trocar título externo por `Espelho`, mantendo título dinâmico interno. `app/templates/chamados/partials/_resolver_pessoa.html:229`.
- **T9. Lote sem alvo.** Pessoa somente com folgas/dias futuros. Formulário aparece sem checkbox. Produzir `tem_lote = any(d['resolver_dia_oferecido'] and not d.get('resolver_f1a_impedimento') for d in dias)` e exigir `pode_veredito and tem_lote` no include. `app/templates/colaboradores/calendario_partial.html:75`, `app/templates/colaboradores/partials/_calendario_grade.html:161–162`, `app/ponto/views.py:3635`.

### T na fila — a grade, as dicas e o relatório estão congelados neste aval

- **T10. Ausências e previstos sem total.** Atestado em 01/07/2026 prova o primeiro. Exibir os dois campos já produzidos. `app/colaboradores/tests/test_calendario_conta_ausencia.py:22–44`, `app/colaboradores/services/calendario.py:1102–1104`.
- **T11. HE zero sem apuração.** Caso sem DiaPago. Mostrar indisponibilidade como no espelho. `app/colaboradores/tests/test_calendario_le_dia_pago.py:224–237`, `app/templates/ponto/espelho.html:291–294`.
- **T12. Geo só por mouse.** Trocar `span` por `button type="button"` com nome acessível. `app/templates/colaboradores/partials/_calendario_grade.html:85–90`.
- **T13. Geo de outro turno.** Dois turnos, primeiro verde e segundo vermelho. A cor é a pior, o clique abre a primeira entrada. `app/colaboradores/services/calendario.py:961–963`.
- **T14. Distância máxima zero escondida.** Caso todas amostras a 0m. Mostrar valor quando presente. `app/templates/ponto/partials/geo_detalhe_turno.html:12`.
- **T15. Dica Ok exige batida.** Isento pode ser Ok sem batidas. Corrigir dica nas duas representações da legenda. `app/templates/colaboradores/partials/_calendario_legenda.html:4`, `app/ponto/status_dia.py:150–154`.
- **T16. Dica Extra 100% restringe a domingo/feriado.** Terça com três horas extras tem contraexemplo. `app/templates/colaboradores/partials/_calendario_legenda.html:19`, `app/ponto/tests/test_he50_isolada.py:48–54`.
- **T17. Dica Tipo corrigido diz decisão humana.** Fixture correção automática. Incluir texto sobre sistema. `app/templates/colaboradores/partials/_calendario_legenda.html:26`, `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- **T18. Volta da ausência perde período HTMX.** Navegar mês anterior, abrir ausência, voltar. Usar envelope do período exibido. `app/templates/colaboradores/partials/_calendario_grade.html:110,156`.
- **T19. Volta dos POST de marcação.** Envelope sai como texto solto, sem input. Acrescentar `<input type="hidden" name="contexto_volta" value="{% envelope_volta volta_url %}">`. `app/templates/colaboradores/partials/_calendario_grade.html:142,146`, `app/ponto/views.py:3541,3556,3567`.
- **T20. Chamado GLPI aponta para detalhe local.** Caso chamado vivo externo. Usar `url_detalhe_chamado`, que distingue as portas. `app/colaboradores/services/calendario.py:690–707`, `app/chamados/utils.py:4`, `app/chamados/views.py:419`.
- **T21. Limpos inclui pessoas sem certidão.** Trocar rótulo por “sem dias irregulares”. `app/relatorios/views.py:1615`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:136–145`.
- **T22. PDF perde Mostrar todos.** Uma pessoa irregular e uma limpa, Mostrar, PDF. Incluir `{% if todos %}<input type="hidden" name="todos" value="1">{% endif %}` no formulário. `app/templates/relatorios/furos.html:8–18`.

### B — linhas propostas para o BACKLOG

- **B1. Cadastro x realidade oferece ficha a quem tem apenas ver_escala.** `app/escala/views.py:947–955`, `app/colaboradores/views.py:564`.
- **B2. Geo oferecido sem ver_painel_situacional.** Fixture com apenas ver_cadastro e entrada geo. `app/templates/colaboradores/partials/_calendario_grade.html:85`, `app/ponto/views.py:3521`.
- **B3. Trocar plantão oferecido a supervisor recortado por posto.** Permissão nativa diverge de `tem_acao`. `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/colaboradores/mixins.py:360–361`.
- **B4. Cobrar exibido fora da Resolver para área recusada.** Fixture regularizador fora da supervisão. `app/templates/ponto/partials/_veredito_dia.html:64`, `app/chamados/views_cobrar.py:427–433`.
- **B5. Validar F1a sem direito específico na ficha.** Fixture regularizador sem avaliar justificativas. `app/colaboradores/views.py:2297–2315`, `app/ponto/views.py:3648–3655`.
- **B6. Chip de ausência oferecido sem ver_ausencias.** Fixture apenas ver_cadastro com atestado. `app/templates/colaboradores/partials/_calendario_grade.html:110,156`, `app/ponto/views.py:2222`.
- **B7. Chamado oferecido a leitor de cadastro sem acesso ao chamado alheio.** Fixture não gestor com permissão de cadastro. `app/chamados/views.py:55,414–419`.
- **B8. Falha de leitura da célula/chamado desaparece da tela.** Simular exceção na indexação. Há warning no servidor, mas a tela segue sem sinal. `app/colaboradores/services/calendario.py:659–711`.
- **Texto cru:** nos três partials examinados não encontrei `safe` ou `autoescape off`. Há outro candidato na ficha, `pontos_mapa_json|safe`, em `app/templates/colaboradores/detalhe.html:195`. Materialização de defeito com dado admissível [nao verificado].

## B. DOSSIÊ DA PEÇA

**Troca proposta, literal por sítio:**

- **(3a)** Preservar `mes_ant/ano_ant/mes_prox/ano_prox` em `app/colaboradores/services/calendario.py:1041–1048`, inclusive a âncora textual de `app/core/juizes.py:897`. Acrescentar `modo_seta = modo if modo in ('quinzena', 'semana', 'competencia') else 'mes'`. Para Quinzena, destinos `data_ini - datetime.timedelta(days=1)` e `data_fim + datetime.timedelta(days=1)`. Para Semana, `data_ref ± datetime.timedelta(days=7)`. Entregar `seta_ant`, `seta_prox` com mês, ano, dia e rótulo.
- **(3b)** Acrescentar `dia_modo = hoje.day if (mes, ano) == (hoje.month, hoje.year) else 1`. Na Quinzena e Semana substituir o dia fixo/omitido por `dia=dia_modo`. `app/colaboradores/services/calendario.py:411–445`, `app/templates/colaboradores/calendario_partial.html:59–63`.
- **(3c)** Entregar `periodo_rotulo` como `f'{data_ini:%d} a {data_fim:%d/%m/%Y}'` para Quinzena, `f'{data_ini:%d/%m/%Y} a {data_fim:%d/%m/%Y}'` para Semana. Trocar `Marco` por `Março`. Preservar título atual de Competência, Mês e custom. `app/colaboradores/services/calendario.py:1127–1135`.
- **(3d)** Nas seis âncoras usar `class="hx-btn{% if modo == 'mes' %} hx-btn-primary{% endif %}"`, com o modo correspondente em cada botão. Repetir destino em `href` e `hx-get`. Nas setas, acrescentar dia somente quando presente: `{% if seta_ant.dia %}&amp;dia={{ seta_ant.dia }}{% endif %}`. Grupo com `flex-wrap:wrap`. `app/templates/colaboradores/calendario_partial.html:46–67`, `app/static/css/hasner-ponto.css:352–395`.
- **Legenda:** substituir `font-size:8px` do HE e `font-size:12px` das duas marcas de decisão por `font-size:inherit`. Preservar palavras, ordem, cores e dicas. `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28`.
- **(3e), (5)** A grade fica intocada. A função de status, rubricas e POST existentes também. `app/colaboradores/services/calendario.py:864–929,1090–1107`.
- **Linhas do aval:** linha 44 é comentário do filtro, a imposição do modo está na 43 e sua aplicação na 46/50. Linha 59 continua exatamente o botão Quinzena. `app/templates/colaboradores/calendario_partial.html:43–59`.

**Leitores e escritores.** Além das cinco portas, o serviço é lido por Gestão de campo (`app/core/views_gestao_campo.py:243–248`), diagnóstico (`app/colaboradores/services/drawer.py:142`), oferta da Resolver (`app/colaboradores/services/calendario.py:369`), feriado e veredito (`app/ponto/views.py:3772`, `app/ponto/services/veredito_celula.py:549`). A legenda tem contrato com a ponte do copiloto (`app/colaboradores/legenda_calendario.py:43`). Escritores existentes estão nas rotas inventariadas. Navegação da peça é GET.

**Cascas.** Ambas carregam CSS, HTMX e gaveta (`app/templates/base.html:17,19,406`, `app/templates/base_app.html:17,19,154`). Ficha completa estende `base.html` fixamente (`app/templates/colaboradores/detalhe.html:1`). O parcial pode ser ensaiado nas duas cascas por hospedeiro de teste. Ficha completa publicada em `base_app.html` [nao verificado].

### Testes existentes — previsão de impacto [nao verificado]

- **Caem e podem mudar:**

[truncado em 20000 de 25306 caracteres]

## 02/01 00:03 · sessao 14e036619479 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | defeitos T=5 B=8 | proximo: RED da peça 3, separar caça da aparência | onde: app/templates/colaboradores/editar.html:25

Leitura da cópia indicada. O arquivo `x_1_aval.txt` não existe nela. Usei o aval anexado ao pedido. Hash, ocorrência dos defeitos em produção e execução dos casos [nao verificado].

## A. CAÇA

Nas referências abaixo, `editar.html` é `app/templates/colaboradores/editar.html`, e `views.py` é `app/colaboradores/views.py`. As rotas estão em `app/colaboradores/urls.py:60-75`.

### Inventário da tela

- Nome — identifica a pessoa pelo cadastro. `editar.html:8`, `views.py:1516`.
- Situação — Ativo, Afastado, Férias ou Desligado, pelo juiz compartilhado com a lista. `editar.html:10-13`, `app/colaboradores/models.py:446-460`.
- Voltar — retorna à origem pelo envelope de navegação, com fallback para Colaboradores. `editar.html:14`, `app/core/templatetags/nav_extras.py:42`.
- Foto — envia arquivo multipart e substitui a foto quando recebido. `editar.html:32-39`, `views.py:1618`.
- Nome completo — grava `nome`, sujeito ao juiz de cadastro. `editar.html:44`, `views.py:1543-1590`.
- CPF (login do app) — grava CPF validado e sincroniza o usuário vinculado. `editar.html:49`, `views.py:1573-1589`, `app/colaboradores/services/colaborador.py:156-180`.
- CPF mostrado — campo oculto que distingue alteração intencional de formulário antigo. `editar.html:48`, `views.py:1620-1642`.
- Matrícula — somente leitura, `matricula_hasner`, sem envio. Mesma fonte da lista e ficha completa. `editar.html:54`, `partials/_lista_tabela.html:18`, `detalhe.html:12`, `app/colaboradores/models.py:440`.
- PIS/PASEP — grava `pis`. Outra tela exibindo o mesmo número [nao verificado]. `editar.html:58`, `views.py:1590-1618`.
- Código folha — `codigo_folha` grava `codigo_dominio`, exige número. Vazio mantém anterior. Folha diagnostica sua validade. `editar.html:64`, `views.py:1543-1546,1614`, `app/templates/folha/_gestao_colunas.html:31`.
- Matrícula folha — `matricula_folha` grava `matricula_nexti` quando preenchida. Número equivalente em outra tela [nao verificado]. `editar.html:68`, `views.py:1614-1618`.
- Cargo — grava `cargo`. `editar.html:74`, `views.py:1591`.
- Data admissão — grava data quando preenchida. Lista e gaveta leem o mesmo atributo. `editar.html:78`, `views.py:1590-1618`, `partials/_lista_tabela.html:46`, `partials/painel_colaborador.html:106`.
- Empresa — grava FK escolhida entre empresas apresentadas. Há defeito B3 abaixo. `editar.html:82-84`, `views.py:1517,1592`.
- Nascimento — grava data quando preenchida. `editar.html:95`, `views.py:1590-1618`.
- Gênero — grava `genero`. `editar.html:99-104`, `views.py:1590-1618`.
- Estado civil — grava `estado_civil`. `editar.html:108-115`, `views.py:1590-1618`.
- RG — grava `rg`. `editar.html:121`, `views.py:1590-1618`.
- Emissor — grava `rg_emissor`. `editar.html:125`, `views.py:1590-1618`.
- Telefone — grava `telefone`. `editar.html:129`, `views.py:1590-1618`.
- Telefone 2 — grava `telefone2`. `editar.html:133`, `views.py:1590-1618`.
- E-mail — grava `email_pessoal`. `editar.html:137`, `views.py:1590-1618`.
- Logradouro — grava `end_rua`. `editar.html:148`, `views.py:1590-1618`.
- Número — grava `end_numero`. Outra tela com o número residencial [nao verificado]. `editar.html:152`, `views.py:1590-1618`.
- Complemento — grava `end_complemento`. `editar.html:156`, `views.py:1590-1618`.
- Bairro — grava `end_bairro`. `editar.html:160`, `views.py:1590-1618`.
- Cidade — grava `end_cidade`. `editar.html:164`, `views.py:1590-1618`.
- UF — grava `end_uf` em maiúsculas. `editar.html:168`, `views.py:1590-1618`.
- CEP — valida e normaliza `end_cep`. Outra tela irmã com o mesmo CEP [nao verificado]. `editar.html:172`, `views.py:1543-1618`.
- Salvar dados — POST `/editar/`, `editar_colaborador`, gravação transacional por `salvar_inteiro`. `editar.html:177`, `views.py:1513,1620-1657`, `app/colaboradores/services/colaborador.py:156-180`.
- Histórico de vínculos — Data, Motivo, Posto e Observação, relação `historico_vinculos`. Vincular mostra seis recentes e o total da mesma relação. As fontes batem. `editar.html:181-194`, `views.py:379-380,405-406`, `app/templates/colaboradores/painel_vinculo.html:53-58`.
- Banco e conta — relação `conta_bancaria`. Mesma fonte da tela bancária. `editar.html:205`, `views.py:1930`, `app/templates/colaboradores/conta_bancaria.html:20-23`.
- Editar/Cadastrar conta — GET `/conta-bancaria/`, `conta_bancaria`. POST grava pela porta bancária e registra histórico. `editar.html:207-208`, `views.py:1923-1963`, `app/colaboradores/services/conta_bancaria.py:8-43`.
- Posto atual — mostra vínculo atual, também exibido na ficha e gaveta. `editar.html:216`, `detalhe.html:13`, `partials/painel_colaborador.html:82`.
- Selecione posto — envia `posto_id` da lista de postos ativos. `editar.html:219-221`, `views.py:1518,1675`.
- Motivo da transferência — envia `obs` ao histórico. `editar.html:223`, `views.py:1664-1709`.
- Transferir — POST `/transferir/`, leva vínculo ao destino a partir de amanhã, incluindo empresa e histórico. `editar.html:224`, `views.py:1664-1709`.
- Resetar para CPF — POST `/resetar-senha/`, redefine senha e exige troca. `editar.html:236`, `views.py:1787-1800`, `app/core/credenciais.py:124-143`.
- Senha temporária — `nova_senha`, mínimo seis caracteres, também conferido no servidor. `editar.html:242`, `views.py:1889-1897`.
- Definir senha manual — POST `/definir-senha-manual/`, grava senha temporária. `editar.html:244`, `views.py:1879-1902`, `app/core/credenciais.py:146-161`.
- Informação do reset — dica fixa sobre os efeitos do onboarding. `editar.html:247-248`.
- Resetar onboarding — POST `/resetar-onboarding/`, apaga foto, token e pareamentos. Defeito B5 abaixo. `editar.html:258`, `views.py:1804-1821`, `app/core/credenciais.py:240-268`.
- Disparar onboarding — POST `/disparar-onboarding/`, sinaliza etapas pendentes. Defeito B6. `editar.html:265`, `views.py:1827-1844`.
- Data de desligamento — `data_demissao`, pode ficar vazia para desligamento imediato. `app/templates/colaboradores/_desligar_form.html:9`, `app/colaboradores/services/desligamento_tela.py:9-25`.
- Motivo de desligamento — `motivo_desligamento`, obrigatório, máximo 200. `app/templates/colaboradores/_desligar_form.html:10`.
- Desligar — POST `/desligar/`, com assinatura oculta `confirmado`; efetiva ou agenda. `app/templates/colaboradores/_desligar_form.html:8-11`, `views.py:1739-1750`.
- Em/Motivo — data e motivo de quem está desligado. A data coincide com a fonte usada pela rescisão. `editar.html:281-282`, `app/templates/folha/_rescisao_posicao.html:10-11`, `app/folha/services/rescisao.py:14-18`.
- Reativar — POST `/reativar/`, limpa desligamento, reativa conta e registra histórico. `editar.html:290`, `views.py:1718-1734`, `app/colaboradores/services/desligamento.py:340-362`.

Sem filtros, abas ou contadores agregados próprios. Histórico vazio fica oculto; banco e posto ausentes têm texto explícito. Igualdade dos números efetivamente existentes em produção [nao verificado]. `editar.html:181-216`.

Recusa principal devolve HTTP 200 com mensagem e dados sobrepostos em memória. Datas e foto têm ressalvas T1. Transferência recusada perde a observação; senha recusada não é reapresentada; a conta bancária apresenta os dados anteriores. `views.py:1520-1541,1673-1711,1893-1897,1944-1947`, `app/core/reexibir.py:21-46`.

Sem `editar_cadastro`, a abertura redireciona ao painel. Alvo superusuário protegido deixa CPF somente leitura e esconde ações de conta para operador comum. `views.py:1514-1515,1655`, `editar.html:49,228-277,284-293`.

### Defeitos T — casos de teste propostos, execução [nao verificado] [nao verificado]

- **T1 — Recusa perde datas e seleção de foto.** CEP inválido, datas válidas novas e foto selecionada. `app/core/reexibir.py:21-46` entrega datas textuais ao filtro `date`. Em `editar.html:78,95`, usar `{% if request.method == 'POST' %}{{ request.POST.data_admissao }}{% else %}{{ colaborador.data_admissao|date:'Y-m-d'|default:'' }}{% endif %}`, análogo para nascimento. Após foto: `{% if request.FILES.foto %}<small>Selecione a foto novamente.</small>{% endif %}`.
- **T2 — Perda da volta.** Entrar pela ficha com período/filtro, recusar ou salvar: perde origem. Após CSRF em `editar.html:26`, inserir `{% tem_contexto_volta as tem_volta %}{% if tem_volta %}<input type="hidden" name="contexto_volta" value="{% envelope_volta herdar=True %}" data-volta-repassar>{% endif %}`. Em `views.py:1648-1650`, preservar a URL da própria edição acrescentando `urlencode({'contexto_volta': contexto_volta(request)})` quando houver envelope. Import no topo. `app/core/respostas.py:38-49,185-193`.
- **T2, saldo da mesma causa —** Conta bancária e demais formulários laterais também perdem volta. Para a ida bancária, `{% next_para 'colaboradores:conta_bancaria' colaborador.pk %}` em `editar.html:207`; na irmã, `{% voltar fallback=voltar_url_tmp rotulo='Colaborador' %}`. Propagar envelope no POST e redirect. Cura integral ultrapassa o teto desta caça; registrar saldo. `conta_bancaria.html:6`, `views.py:1957`.
- **T3 — Transferir confirma antes de validar.** Posto vazio abre confirmação e tenta POST; servidor recusa. Mover `onclick="return hxConfirmSubmit(this, 'Confirma transferência?')"` do botão para `onsubmit` do form. `editar.html:217-224`, `app/templates/core/_dialogo.html:237-256`.
- **T4 — Ajuda do reset dependente do mouse.** Teclado não alcança o `span` com `title`. Trocar por `<details><summary>Detalhes do reset</summary><span>…texto integral do title atual…</span></details>`. Testar Tab/Enter. `editar.html:247-248`.
- **T5 — Rótulos sem associação.** Clicar Nome ou Foto não direciona foco. Acrescentar `id="dados-colaborador"` ao form e, no script existente, associar cada `label` ao primeiro `input:not([type=hidden]),select` do seu pai, usando `el.id=el.id||'editar-'+(el.name||'matricula'); lab.htmlFor=el.id;`. Acrescentar `aria-label` a posto, observação e senha temporária. `editar.html:25,38-173,219-223,242,298-300`.

### Defeitos B — linhas propostas para o BACKLOG, sem cura nesta peça

- **B1 TRANSFERIR-SEM-DIREITO** — DP com `editar_cadastro` sem `editar_postos` vê Transferir e recebe recusa. `editar.html:213-224`, `views.py:1666`, `app/colaboradores/mixins.py:401-410`.
- **B2 CREDENCIAIS-SEM-DIREITO** — editor de cadastro sem `gerir_credenciais_app` vê senha/onboarding para alvo comum. Mesmo operador autorizado vê reset de senha para pessoa sem usuário. `views.py:1655,1788-1794,1811,1831,1889-1897`.
- **B3 EMPRESA-SOME-DA-EDICAO** — pessoa de empresa inativa ou excluída da lista: opção atual desaparece; salvar telefone pode mandar outra empresa selecionada pelo navegador. `app/colaboradores/queries.py:83-92`, `editar.html:82-84`, `views.py:1592`.
- **B4 EDICAO-EXIGE-CADASTRO-COMPLETO** — pessoa com RG vazio não consegue corrigir telefone no navegador, embora o juiz aceite cadastro com pendências. Afeta admissibilidade da gravação. `editar.html:299-300`, `app/colaboradores/services/cadastro.py:63-76`, `app/colaboradores/tests/test_bug109b_pendencia_de_cadastro.py:111`.
- **B5 RESET-ONBOARDING-INCOMPLETO** — pessoa com câmera e GPS concedidos pode continuar com `onboarding_completo=True` depois do reset. O `save` recalcula o flag. `app/core/credenciais.py:253-259`, `app/colaboradores/models.py:408-427`.
- **B6 DISPARAR-SEM-ETAPAS** — pessoa com todas as etapas satisfeitas recebe promessa de modal; o `save` desarma o pendente e o modal exige etapas faltantes. A confirmação ainda cita notificações, ausentes do catálogo. `editar.html:263`, `app/colaboradores/models.py:408-427`, `app/core/views.py:180-184`.
- **B7 RECUSA-DE-CONTA-PROTEGIDA-PERDE-DIGITADO** — alvo promovido enquanto formulário está aberto: proteção redireciona e perde os campos. Exige preservar o contrato de proteção. `views.py:1500-1507`.
- **B8 CONTA-BANCARIA-DIREITO-DIVERGENTE** — operador com permissão de cadastro e sem `is_staff` pode ter a edição escondida; inverso pode ver formulário recusado. `app/templates/colaboradores/conta_bancaria.html:17-39`, `views.py:1930-1941`.

Sem texto universal “Sem login” nesta tela. Confirmações com nome usam `escapejs`; diálogo usa `textContent`. Não encontrei entrada de texto cru do banco nesse caminho. `editar.html:234,256,263,288`, `app/templates/core/_dialogo.html:190,228-235`.

### Alcance de badge-info e hx-input

**badge-info:** 14 ocorrências, todas receberão fundo `#dbeafe`, texto `#1e40af` nas cascas comuns, pela regra proposta abaixo.

- Editar, Férias e motivo de vínculo (`editar.html:12,189`); lista Colaboradores (`partials/_lista_tabela.html:42`).
- Férias na gaveta (`app/templates/ferias/_secao_colab.html:42,120`); Saldo (`saldo.html:20,63`); Lista (`_tabela_ferias.html:29,42`).
- Configurações, Sindicatos e Feriados (`app/templates/core/config/sindicatos.html:27`, `feriados.html:43`).
- Ficha do usuário, ficha do setor e usuários AD (`app/templates/core/config/_ficha_usuario.html:42`, `_ficha_setor.html:5`, `usuarios_ad.html:54`).

**SO REGISTRAR hx-input:** 15 templates com aplicação real e sem regra geral carregada pelas cascas comuns.

- Colaboradores: `admitir.html:33`; Uniformes `uniformes/_pedir.html:5`, `_pecas.html:8`, `_gaveta.html:23`.
- Folha, rescisão: `app/templates/folha/_rescisao_drawer.html:8`, `_rescisao_previa.html:48`.
- Ponto: `app/templates/ponto/partials/painel_tipo_ausencia.html:13`, `_veredito_dia.html:79`, `app/templates/ponto/gestao_he.html:29`; Relatórios `furos.html:9`; Chamados `disputa_admin.html:34`.
- Configuração Contas e Setores: `app/templates/core/config/_contas_setores_contas.html:32`, `_contas_setores_conta.html:15`, `_contas_setores_atividades.html:10`; filtro universal `app/templates/core/_filtro_campos.html:105`.
- Dois resultados adicionais do grep: variável CSS em `app/templates/core/_dialogo.html:127` e regra local parcial em `app/templates/core/config/contas_setores.html:28`.

## B. DOSSIÊ DA PEÇA

### 1. Aval → troca proposta

- **(2)** Caça acima. T em commit separado. B registrado para apreciação. `app/docs/LEIS-UI.md:34-44`, `CLAUDE.md:162-184`.
- **(4d) Cabeçalho:** `editar.html:5,8` → raiz `id="editar-colaborador"` e `<h1 style="margin:0">{{ colaborador.nome }}</h1>`. Manter situação e Voltar.
- **(4d) Campos:** `editar.html:43-173,219-223,242` → `class="hx-campo-filtro" style="width:100%"`, preservando margens necessárias, atributos e nomes. Retirar `class="hx-label"`. Foto, ocultos e partial compartilhado ficam conforme seu contrato.
- **(4d) Quadros:** substituir molduras inline de `editar.html:29-285` por `class="hx-card"`, conservar espaçamentos. Uma regra de quadro: `#editar-colaborador .hx-card { background:#fff; padding:12px; }`. Modelo em `app/static/css/hasner-ponto.css:492-499`. Grade de duas colunas em `editar.html:21`.
- **(4e)** Títulos laterais neutros `color:#64748b`; fundos brancos. `editar.html:247-290`. Manter cores existentes dos botões com `!important` em background, color e border-color: amarelo `#fbbf24/#78350f/#f59e0b`, azul `#2563eb/#fff/#1d4ed8`, verde `#16a34a/#fff/#16a34a`. [nao verificado]
- **Atenção:** hoje a regra global força todos os submits ao azul. Desligar deve receber `#editar-colaborador #btn-desligar:not(:disabled) {background:#dc2626!important;color:#fff!important;border-color:#dc2626!important}`. Neutralizar bordas dos campos do desligamento por CSS local se necessário. Partial intacto. `app/static/css/hasner-ponto.css:378-395`, `app/templates/colaboradores/_desligar_form.html:9-11`.
- **(4f)** Acrescentar `.badge-info { background:var(--hx-primary-bg); color:var(--hx-primary-text); }`. `app/static/css/hasner-ponto.css:9,590-595`.
- **Linhas do aval:** CSS 590 confirma falta de `badge-info`. BACKLOG 3602 e 3604 conferem. `hasner-ui.css:1384` aponta `.hx-label--xs`; regra `hx-label` está em 1383 e `hx-input` em 1391. Apenas `app/templates/login.html:8` carrega esse CSS.
- **(5)** Manter nomes, ordem, ações, direitos, valores e ruas publicadas. Nenhuma mudança na gravação proposta. `editar.html:25-300`, `views.py:1513-1963`. [nao verificado]
- **SO REGISTRAR:** encerrar COLABORADORES-FERIAS-SEM-COR; registrar hx-input e segundo bloco Gestão de HE, Cartões em lote e Relatórios. Destinos: Cartões redesenhados; Absenteísmo/Atestados/Afastados juntos; Horas/Inconsistências/Extrato parcial na Folha; Auditoria na Resolver; Benefícios a decidir. Acesso baixo não condena tela, aguardar destino no ar, conforme anexo [nao verificado]. `app/docs/BACKLOG.md:3045,3046,3141,3602,3604`.

### 2. Leitores e escritores

- Editar estende literalmente `base.html:1` (`editar.html:1`). Ambas as cascas carregam `hasner-ponto.css` na linha 17 e `_dialogo.html` em `app/templates/base.html:395`, `base_app.html:145`. `base_tpl` existe para templates optantes. `app/core/context_processors.py:201-216`.
- Chamadores de Editar: ficha completa `detalhe.html:19`; gaveta `partials/painel_colaborador.html:15`; Conta `conta_bancaria.html:6`; Linhas transporte `linhas_transporte.html:10`; Contas/Setores `app/templates/core/config/_contas_setores_conta.html:50`. Esperam a rota atual.
- Partial de desligamento tem dois leitores, `editar.html:275` e `app/templates/folha/_rescisao_posicao.html:104`. Espera colaborador e URL, usando modo gaveta na Folha. `app/templates/colaboradores/_desligar_form.html:1-13`.
- Escritores: cadastro `services/colaborador.py:156-180`, transferência `views.py:1664-1709` e `services/vinculo.py:1238`, histórico `services/historico_vinculo.py:7-27`, desligamento/reativação `services/desligamento.py:217-289,340-362`, credenciais `app/core/credenciais.py:124-161,240-268`, banco `services/conta_bancaria.py:8-43`, todos sob `app/colaboradores/` salvo o arquivo de credenciais.

### 3. Testes existentes [nao verificado]

Nos arquivos seguintes, as referências identificam os testes pertinentes. Nenhuma queda constatada por execução [nao verificado]. [nao verificado]

- `app/colaboradores/tests/test_bug109_form_nao_descarta.py:69-91`: `test_MORDE_post_invalido_devolve_200_e_nao_302`, `test_MORDE_os_valores_digitados_voltam_no_html`, `test_nada_foi_salvo`, `test_o_erro_chega_junto`, `test_sucesso_continua_redirecionando`.
- `test_bug109b_pendencia_de_cadastro.py:111,123`: `test_MORDE_editar_so_com_nome_agora_GRAVA`, `test_MORDE_sem_nome_recusa_e_devolve_o_HTML_com_o_digitado`.
- `test_codigo_dominio_numerico.py:108-118`: `test_GUARDA_edicao_com_codigo_numerico_grava`, `test_GUARDA_edicao_com_campo_vazio_mantem_o_anterior`, `test_RED_edicao_recusa_codigo_com_letras_e_nada_grava`.
- `test_editar_cpf.py:35-49`: `test_cpf_novo_atualiza_e_sincroniza_username`, `test_cpf_duplicado_rejeita`, `test_cpf_invalido_rejeita`; `test_obrigatorios_cadastro.py:94`, `test_contas_setores_escritor.py:168`.
- `test_gaveta_da_ficha.py:97` (`test_RED_nome_com_apostrofo_nao_derruba_a_confirmacao`); `test_selo_situacao_e_lampada.py:132` (`test_MORDE_a_tela_de_editar_mostra_a_palavra_do_juiz`); `test_detalhe_caracterizacao.py:144`, `test_ficha_no_modelo.py:50`, `test_lista_no_modelo.py:87`.
- `test_troca_de_posto_leva_a_escala.py:97-278` e `test_troca_de_posto_avisa_o_vinculo.py:194-249`; `test_gate_postos.py:31`; `test_colab_views_s109.py:151-261`; `test_lote3_c5_recusa_e_trava.py:56-108`.
- `test_desligar_guards.py:37,58`, `test_reativar_colaborador.py:41,51`, `test_guarda_views_smoke.py:46,51`, `test_tamanho_campos.py:45,76`, `test_contas_setores_catalogo.py:249`. Até aqui, todos sob `app/colaboradores/tests/`.
- `app/core/tests/test_chave_contas.py:392-491,680-735,757-833,872-886`: proteção de conta, CPF mostrado, senha, onboarding, desligamento e reativação. Preservar `name="cpf_mostrado" value="..."` e `name="nome" value="..."` contíguos.
- `app/core/tests/test_bug116_credencial_deixa_trilha.py:65-108`, `test_contract_form_nao_descarta.py:83-118`, `test_contas_setores_tela.py:243-255`, `test_painel_campo.py:196`.
- `app/folha/tests/test_rescisao_ato_unico.py:87-216`, inclusive `test_R6_navegador_confirmacao_cancelar_e_falh

[truncado em 20000 de 24161 caracteres]

## 02/01 00:03 · sessao 5a1e07b4b3a8 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: reforçar a regressão | onde: app/core/tests/test_smoke_chromium_interceptacao.py:242

**1. Causa compatível.** Tanto o gesto quanto o aviso passam pela mesma cadeia de promessas. O driver rejeita a promessa com a mensagem recebida do CDP, e o antigo `.catch(falha)` encerrava a medição. `app/core/tests/test_smoke_supervisao_campo.py:151-153`, `app/core/tests/smoke_feriado_chromium.js:202`

Qual dos dois comandos provocou a queda de 01/01 permanece [nao verificado].

**2. As proteções continuam funcionando.**

- Chromium morre: o evento `exit` chama `falha`. `app/core/tests/smoke_feriado_chromium.js:188-191`
- Aba fecha ou página nova nunca responde: sem veredito válido, o prazo externo de 120 segundos derruba o teste. `app/core/tests/smoke_processo.py:13`, `app/core/tests/smoke_processo.py:74-78`
- O veredito é relido no contexto atual, e o chamador rejeita medições com motivo de falha. `app/core/tests/smoke_feriado_chromium.js:83-100`, `app/core/tests/test_smoke_chromium.py:183`

**3. FILA — aviso pode soltar o gesto da página nova.** A avaliação usa a sessão sem indicar o contexto de origem. Se a página nova já instalou seu próprio `campoEntradaFeita`, o aviso anterior pode resolver a promessa dela. Essa possibilidade já existia antes da alteração. `app/core/tests/test_smoke_supervisao_campo.py:151-153`, `app/colaboradores/tests/test_ficha_no_modelo.py:18-22`

**4. FILA — ordem do navegador falso limitada.** Ele entrega erro, troca de contexto e veredito novo juntos, sempre nessa ordem. Faltam entregas separadas e em ordem invertida. A ordem do Chromium real permanece [nao verificado]. `app/core/tests/test_smoke_chromium_interceptacao.py:236-244`

Por leitura do código, os testes discriminam as duas mutações corretamente. [nao verificado]

- Sem a cura, RED falha pelo motivo recebido e MORDE passa.
- Engolindo qualquer erro, RED passa e MORDE falha pela ausência de `Internal error`.

`app/core/tests/test_smoke_chromium_interceptacao.py:262-270`, `app/core/tests/smoke_feriado_chromium.js:79-81`

**5. NODE_OPTIONS.** `patch.dict` restaura o ambiente ao sair do bloco, inclusive em caso de exceção. `app/core/tests/test_smoke_chromium_interceptacao.py:256-258`

Execução dos testes e comportamento em produção [nao verificado]. [nao verificado]

## 02/01 00:01 · sessao a9f7e772456f · - · - · origem=Ronald (tmux)

**Inventário e defeitos entregues ao agente principal**, com referências e casos de teste propostos. [nao verificado]

- Os totais de status usam os dias do próprio calendário. Furos lê o mesmo D4 e conta os irregulares. `app/colaboradores/services/calendario.py:1090–1107`, `app/relatorios/furos.py:146–188`.
- A grade esconde os totais de ausências e previstos, apresenta HE zero sem lavratura e contém ações que não conferem os mesmos direitos das respectivas rotas. Os casos e a classificação foram enviados ao agente principal.
- A legenda contém três descrições contrariadas por casos do código. `app/templates/colaboradores/partials/_calendario_legenda.html:4,19,26`.

Execução dos casos, navegador e comportamento em produção [nao verificado]. Nenhum arquivo alterado e nenhum teste executado. [nao verificado]

## 02/01 00:00 · sessao 2450c7b10379 · - · - · origem=Ronald (tmux)

- Gaveta da ficha e ficha completa abrem o mesmo GET `colaboradores:calendario_ponto`, com `ver_cadastro`. `app/colaboradores/urls.py:34`, `views.py:51,562,1163,2257-2272`, `painel_colaborador.html:54,174-181`, `detalhe.html:170-186`.
- Resolver oferece calendário da semana para HE e competência para os demais casos elegíveis, inclusive Folha sem casos. `app/chamados/views_resolver.py:594-608`. A seleção interna de caso recalcula o período, `app/templates/chamados/partials/_js_resolver_gaveta.html:327-331`.
- Furos compartilha grade, legenda, produtor e status. `app/templates/relatorios/furos.html:36-45`, `app/relatorios/furos.py:140-188`. `nfuro` conta dias irregulares.
- Cadastro x realidade, assinatura C5, abre ficha completa sem indicar o período. `app/escala/services/cadastro_realidade.py:19,829-831`, `app/templates/escala/cadastro_x_realidade.html:31`.
- Ambas cascas carregam CSS, HTMX e gaveta (`app/templates/base.html:17,19,406`, `base_app.html:17,19,154`). Ficha completa e chamado aberto estendem `base.html` fixamente (`detalhe.html:1`, `detalhe_local.html:1`).
- Volta do chamado pela pílula usa envelope com filtros atuais e destino validado. `calendario_partial.html:2-3`, `_calendario_grade.html:121`, `chamados/detalhe_local.html:12-13`, `app/core/templatetags/nav_extras.py:41-45`, `app/core/respostas.py:80-120`. Gaveta reabre aplicando os filtros, `_drawer_generico.html:128-156,177-200`.
- T: Quinzena sem dia conserva dia antigo do envelope. Troca proposta `data_ini.day if modo == 'quinzena' else GET.get('dia')` em `app/colaboradores/services/calendario.py:1135`. Caso envelope antigo dia 20, quinzena 1–15 sem dia, voltar de chamado do dia 5; deve conservar primeira quinzena.
- T: fetch da gaveta sem verificação da resposta nem tratamento de rejeição; 403 fica vazio com `data-loaded=1`. `_drawer_generico.html:191-200`. Adicionar verificação `r.ok` e mensagem de falha com possibilidade de recarregar.
- T: títulos fixos da aba Espelho e do espelho na Resolver mentem após mudar período. `painel_colaborador.html:56`, `views.py:1259`, `_resolver_pessoa.html:229`. Trocar o texto fixo por “Espelho”, preservando título do período no próprio calendário.
- T, fora da grade autorizada: flip, retratação e desfazer publicam envelope como texto solto, sem input, perdendo retorno ao calendário. `_calendario_grade.html:142,146`, `nav_extras.py:60-87`, `_posicao_volta.html:56-58`, `app/ponto/views.py:3541,3556,3567`. Links de ausência igualmente perdem período navegado, `_calendario_grade.html:110,156`.
- B, direitos: geo oferecido sem `ver_painel_situacional` (`_calendario_grade.html:85-90`, `ponto/views.py:3517-3521`); Cobrar oferecido fora da supervisão na ficha (`_veredito_dia.html:64`, `chamados/views_cobrar.py:427-433`); Validar F1a oferecido sem permissões específicas fora da Resolver (`colaboradores/views.py:2297-2315`, `ponto/views.py:3648-3655`); link C5 disponível com `ver_escala` sem `ver_cadastro` (`escala/views.py:947-955`, `colaboradores/views.py:564-565`). Casos de teste isolam cada permissão.
- Escritores de ações existentes: flip, retratar e desfazer em `ponto/views.py:3531-3568`; veredito/lote e F1a em `:3618-3703`; feriado em `:3744-3782`; cobrar em `chamados/views_cobrar.py:419-441`; troca em `ponto/views_troca_de_plantao.py:62,80,92,101,114`.
- ADMIN é GET opcional cuja resposta é link Resolver?pessoa=ID somente com indicação de escala problemática. `colaboradores/views.py:2294-2296`, `chamados/views_resolver.py:75-85`.
- Testes de volta existentes em `app/colaboradores/tests/test_volta_calendario_chamado.py:81,85,89,105,118,137,153,169,184`, `test_volta_calendario_drawer.py:21`.
- Leitura estática concluída, execução dos casos [nao verificado].

## 02/01 00:00 · sessao 77c750c64961 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | proximo: ligar as dez provas existentes, sem duplicação | onde: app/docs/LEIS-UI.md:222

**1. A trava hoje**

- A lista contém **zero nomes**. O selo extrai o JSON de uma única linha e procura cada nome em `PROVAS`. Nome desconhecido dá `KeyError`. Linha ausente dá `AssertionError`. `app/core/tests/test_modelo_da_casa.py:28-32`
- Nome repetido roda uma vez, porque o resultado é um dicionário. `Ausencias` e `Ausências` também apontam para a mesma prova. `app/core/tests/test_modelo_da_casa.py:21-32`
- Lista vazia deixa quatro provas rodando obrigatoriamente. Uma mudança nas medidas cobradas por elas fica vermelha. A autorização do Ronald é uma exigência da L13, cuja frase o teste não interpreta. `app/core/tests/test_modelo_da_casa.py:66-108`, `app/docs/LEIS-UI.md:216-222`

**2. As dez provas e os nomes propostos para a lista**

| Nome | Arquivo, classe e função | Já roda sozinho? |
|---|---|---|
| Painel Situacional | `app/core/tests/test_modelo_da_casa.py:85` — `ModeloDaCasaTest.prova_painel` | Pelo selo |
| Ausências com a gaveta | `app/core/tests/test_modelo_da_casa.py:88` — `ModeloDaCasaTest.prova_ausencias`; `app/ponto/tests/test_smoke_gaveta_ausencia.py:186-189` — `SmokeGavetaAusenciaTest.test_base_grande`, `test_base_menor`, `test_app_grande`, `test_app_menor` | Selo + testes próprios |
| Colaboradores | `app/colaboradores/tests/test_lista_no_modelo.py:85-87` — `ListaNoModeloTest.test_lista_no_modelo` | Sim |
| Gaveta da ficha | `app/colaboradores/tests/test_gaveta_da_ficha.py:131` — `GavetaDaFichaTest.test_gaveta_nas_portas_e_cascas` | Sim |
| Ficha completa | `app/colaboradores/tests/test_ficha_no_modelo.py:50` — `FichaNoModeloTest.test_ficha_no_modelo` | Sim |
| Postos | `app/colaboradores/tests/test_postos_no_modelo.py:70` — `PostosNoModeloTest.test_postos_no_modelo` | Sim |
| Configurações | `app/core/tests/test_configuracoes_no_modelo.py:29` — `ConfiguracoesNoModeloTest.test_hub_direitos_e_modelo` | Sim |
| Chamado aberto | `app/chamados/tests/test_chamado_no_modelo.py:88` — `ChamadoNoModeloTest.test_navegador` | Sim |
| Central | `app/core/tests/test_modelo_da_casa.py:91` — `ModeloDaCasaTest.prova_central` | Pelo selo |
| Vincular Colaboradores | `app/core/tests/test_modelo_da_casa.py:94` — `ModeloDaCasaTest.prova_vincular` | Pelo selo |

**Nenhuma das dez carece de prova de aparência.** Todas têm verificações de medidas, geometria ou cores nos testes acima. Resultado efetivo da execução [nao verificado]. [nao verificado]

**3. Desenho proposto**

Substituir `app/docs/LEIS-UI.md:222` por exatamente esta linha.

```text
Telas aprovadas: ["Painel Situacional", "Ausências com a gaveta", "Colaboradores", "Gaveta da ficha", "Ficha completa", "Postos", "Configurações", "Chamado aberto", "Central", "Vincular Colaboradores"]
```

Em `app/core/tests/test_modelo_da_casa.py:21-37,103-108,178-180`, acrescentar os imports, substituir `PROVAS`, retirar o import de `prova_colaboradores` da classe e aplicar os trechos abaixo nos respectivos métodos. Proposta [nao verificado por execução].

```python
import unittest
from importlib import import_module
PROVAS = {
    'Painel Situacional': ('prova_painel',),
    'Ausências com a gaveta': ('prova_ausencias',
        'ponto.tests.test_smoke_gaveta_ausencia.SmokeGavetaAusenciaTest.test_base_grande',
        'ponto.tests.test_smoke_gaveta_ausencia.SmokeGavetaAusenciaTest.test_base_menor',
        'ponto.tests.test_smoke_gaveta_ausencia.SmokeGavetaAusenciaTest.test_app_grande',
        'ponto.tests.test_smoke_gaveta_ausencia.SmokeGavetaAusenciaTest.test_app_menor'),
    'Colaboradores': ('colaboradores.tests.test_lista_no_modelo.ListaNoModeloTest.test_lista_no_modelo',),
    'Gaveta da ficha': ('colaboradores.tests.test_gaveta_da_ficha.GavetaDaFichaTest.test_gaveta_nas_portas_e_cascas',),
    'Ficha completa': ('colaboradores.tests.test_ficha_no_modelo.FichaNoModeloTest.test_ficha_no_modelo',),
    'Postos': ('colaboradores.tests.test_postos_no_modelo.PostosNoModeloTest.test_postos_no_modelo',),
    'Configurações': ('core.tests.test_configuracoes_no_modelo.ConfiguracoesNoModeloTest.test_hub_direitos_e_modelo',),
    'Chamado aberto': ('chamados.tests.test_chamado_no_modelo.ChamadoNoModeloTest.test_navegador',),
    'Central': ('prova_central',),
    'Vincular Colaboradores': ('prova_vincular',),
}
# Em provas_aprovadas, substituir o retorno:
    nomes = json.loads(linha[1])
    provas = {prova: nome for nome in nomes for prova in PROVAS[nome]}
    if len(nomes) != len(set(nomes)) or set(nomes) != set(PROVAS):
        raise AssertionError('L13: lista e provas divergem')
    return provas
# Em test_telas_do_modelo, substituir de hoje = ... até o fim:
        for prova, tela in provas_aprovadas(lei).items():
            with self.subTest(tela=tela, prova=prova):
                if '.' not in prova:
                    getattr(self, prova)()
                else:
                    modulo, nome, metodo = prova.rsplit('.', 2)
                    classe = getattr(import_module(modulo), nome)
                    self.assertTrue(issubclass(classe, unittest.TestCase) and classe.__module__ == modulo)
                    self.assertIn(metodo, unittest.TestLoader().getTestCaseNames(classe))
# Acrescentar a test_guarda_da_lei:
        with self.assertRaises(AssertionError): provas_aprovadas('Telas aprovadas: []')
        linha = 'Telas aprovadas: ' + json.dumps(list(PROVAS))
        with self.assertRaises(AssertionError): provas_aprovadas(linha[:-1] + ', "Central"]')
```
Importar o módulo permite consultar a classe sem expô-la à descoberta de testes do selo. Importar diretamente a classe no escopo global pode duplicar sua descoberta. Duplicação efetiva pelo runner [nao verificado]. A duplicação de Colaboradores ocorreria pela chamada manual já existente. `app/core/tests/test_modelo_da_casa.py:37,108`, `app/colaboradores/tests/test_lista_no_modelo.py:87`

**4. Outros leitores.** Só encontrei o selo lendo a lista. `test_leis_indice.sh` lê `CORTES.json` e `LEIS.md`, assim como seu teste em `bin/tests/test_grade_fonte_em_dados.py:739-760`. A suíte inteira inclui os quatro aplicativos envolvidos. `bin/regua.sh:23`

**5. RED e cinco defeitos a plantar na construção** [nao verificado por execução].

RED inicial, exigir lista não vazia em `test_guarda_da_lei`, hoje vermelho pela leitura de `app/core/tests/test_modelo_da_casa.py:32`.

1. Acrescentar `"Sem prova"` — `test_guarda_da_lei` e `test_telas_do_modelo`.
2. Repetir `"Central"` — `test_guarda_da_lei` reforçado.
3. Apontar Postos para método inexistente — `test_telas_do_modelo`.
4. Aumentar a linha de Postos para 30px — `test_postos_no_modelo.py:47`.
5. Tirar o arredondamento da gaveta de Ausências — `test_smoke_gaveta_ausencia.py:28`.

**6. Teto.** Proposta de 1 linha de produto e 34 de teste, sem contar comentários de localização. Contaria conservadoramente `LEIS-UI.md` como produto. Regra específica de contabilização [nao verificado]. Cabe no aval fornecido, em uma volta. [nao verificado]

**7. PERGUNTAS DE LEI: 0.** A L13 e o aval fornecido resolvem o desenho. `app/docs/LEIS-UI.md:216-227`, `CLAUDE.md:197-207`. O anexo `x_1_aval.txt` estava ausente na cópia, por isso usei o texto colado. Hash, RED e suíte [nao verificado].

_3287 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
