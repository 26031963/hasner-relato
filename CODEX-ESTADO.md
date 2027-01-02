# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 23:42** · publicado em **01/01/2027 23:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 23:42 · sessao c4ff6fdc318f · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte; opus verificador | onde: app/ponto/calculador/fechamento.py:123

**O280 — construção entregue na cópia**, com nove arquivos alterados. HEAD permanece em `5e3a3fe854565e6737b54435e6698fd0509310b4`.

### Decisões e RED-CERTO

Os motivos dos vermelhos abaixo foram conferidos por leitura. A execução dos REDs e dos mutantes permanece [nao verificado].

| Decisão | Cura e motivo do RED na BASE |
|---|---|
| D-1 | Corte 1 responde fevereiro civil. A BASE devolve 02/01–01/02. `app/ponto/janelas.py:23`, `app/ponto/calculador/dia_e_pares.py:111`, `app/ponto/tests/test_o280_fechamento.py:74` |
| D-2 | 480 + 4 × 528 − 2.520 = 72. A BASE retém indevidamente os 480 minutos do feriado recusado. `app/ponto/calculador/he_diaria.py:64`, `app/ponto/tests/test_v3_ajustes_semanais.py:120` |
| D-3 | 540 + 2.100 − 2.520 = 120. A BASE sobrepõe pausa indenizada e espera, oferecendo novamente 60 à semana. `app/ponto/calculador/he_diaria.py:163`, `app/ponto/tests/test_v3_ajustes_semanais.py:125` |
| D-4 | Dos 180 minutos extras, 120 são declarados a 50% e 60 esperam a 100%. A BASE atribui a espera à classe de 50%. `app/ponto/calculador/he_diaria.py:165`, `app/ponto/calculador/noturno.py:118`, `app/ponto/tests/test_o280_fechamento.py:176` |
| D-5 | 5 × 528 − 2.520 = 120 por semana, conservados na resposta semanal. A BASE atribui subtotal à HE50 apesar da classe indefinida. `app/ponto/calculador/fechamento.py:94`, `app/ponto/tests/test_o280_fechamento.py:184` |
| D-6 | Os 120 pendentes da semana e seu reflexo conservam a causa de consulta indisponível. A BASE publica falta de decisão. `app/ponto/calculador/noturno.py:116`, `app/ponto/calculador/ajustes_semanais.py:107`, `app/ponto/tests/test_o280_fechamento.py:186` |
| D-7 | Saída órfã ou marca sem par produz trabalho indeterminado. A BASE responde zero. `app/ponto/calculador/fechamento.py:54`, `app/ponto/tests/test_o280_fechamento.py:128` |
| D-8 | Isento conserva 10.080 + 240 = 10.320 trabalhados, com eventos de ponto zerados. A BASE perde os 240. `app/ponto/calculador/fechamento.py:68`, `app/ponto/tests/test_o280_fechamento.py:156` |
| D-9 | Três descansos conhecidos somam 1.260 minutos, com a quarta semana em dúvida. A BASE omite a semana indeterminada. `app/ponto/calculador/ajustes_semanais.py:149`, `app/ponto/tests/test_o280_fechamento.py:192` |
| D-10 | Plantão cíclico aberto produz reflexo não respondido. A BASE responde zero. `app/ponto/calculador/fechamento.py:84`, `app/ponto/tests/test_o280_fechamento.py:162` |
| D-11 | O selo reconhece o apelido anotado. Na BASE, `a: object = fechar_mes_v3` escapa da coleta. `app/ponto/tests/test_s5b_porta_unica.py:104`, `app/ponto/tests/test_s5b_porta_unica.py:708` |
| D-12 | Pontos 2, 8 e 14 reservados conforme x_5. A comparação de D-2 utiliza `sobra`. `app/ponto/calculador/he_diaria.py:64`, `app/ponto/calculador/pontualidade.py:73` |

### Defeitos a plantar

Cada troca é independente.

| Decisão | Trecho literal e mutante |
|---|---|
| D-1 | `fechamento.py:123` — `janela_fechamento(mes, ano, empresa, corte_minimo=1)` → `janela_fechamento(mes, ano, empresa)` |
| D-2 | `he_diaria.py:64` — `sobra(minutos) <= 0` → `not sobra(minutos)` |
| D-3 | `he_diaria.py:163` — apagar `livres = _fora(livres,_pausa(livres,intra.indenizado,janela)) if intra.indenizado is not None else livres` |
| D-4 | `he_diaria.py:165` — `pendente_100=max(0,pendencia-degrau) if pendencia is not None else 0` → `pendente_100=0` |
| D-5 | `fechamento.py:94` — `if s.trechos and s.classe is None:` → `if False:` |
| D-6 | `noturno.py:116` — `'decisão indisponível' if 'decisão indisponível' in pendencias_he else rs[0].decisao` → `rs[0].decisao` |
| D-7 | `fechamento.py:54` — retirar `or causas & {'saida orfa', 'marca sem par'}` |
| D-8 | `fechamento.py:68` — retirar `not isento_ponto(pessoa) and` |
| D-9 | `ajustes_semanais.py:149` — apagar `causas.append('descanso do horista indeterminado')` e sua condição |
| D-10 | `fechamento.py:84` — retirar `or d.causa == 'ciclo: média mensal' and None in (n.he50_min,n.he100_min)` |
| D-11 | `test_s5b_porta_unica.py:708` — `isinstance(no, (ast.Assign, ast.AnnAssign))` → `isinstance(no, ast.Assign)` |

D-12 delimita o escopo, sem mutante próprio.

### Teto medido

Por `git diff --numstat d09027da47538303ecdc66eda5240754ef754a16`.

| Grupo | BASE | Final | Teto |
|---|---:|---:|---:|
| Produto | 192 | **220** | 220 |
| Testes sem selo | 186 | **228** | 228 | [nao verificado]
| Selo excluído | 13 | 17 | — |

A contagem inicial de 199 testes incluía as 13 linhas do selo. [nao verificado]

- `except` novos: **0**.
- `fallback` novos: **0**.
- Sintaxe AST e `git diff --check`: aprovados.
- Funções de teste alteradas: todas dentro de 40 linhas. [nao verificado]
- RED executado, mutantes, suíte, propriedades e impacto em produção: [nao verificado]. [nao verificado]

**CASO-DE-ORIGEM:** fevereiro de 2027, 10.440 trabalhados, 120 pagos, 120 à espera e 20 de reflexo confirmado. Caso escrito pela janela oficial em `app/ponto/tests/test_o280_fechamento.py:71`. Resultado executado [nao verificado].

LEI-AKITA: origem=app/ponto/calculador/fechamento.py:120, testemunha=respostas julgadas do dia e da semana, RED=test_o280_fechamento.py, quem-mais-le=app/ponto/management/commands/diff_calculador.py:74, juizes novos=0, padrao=Single Source of Truth

**PERGUNTAS DE LEI: 0.** Nenhuma divergência com as decisões do brief.

## 01/01 23:37 · sessao 768cbc9019a7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: fechar os briefs e seguir a fila | onde: CLAUDE.md:214 [nao verificado]

**a) Conferência por item**

- **(1) Uniformes — verde.** Teto próprio de 40/70, uma volta e subida separada. Central e Resolver conservam 150/260. Emenda expressa em x_1_aval.txt:2,5. [nao verificado]
- **(2) Regularização — verde.** Mais uma volta exclusivamente para a linha em branco, dentro de 40/70. x_1_aval.txt:3; app/docs/BACKLOG.md:3598.
- **(3) Permissões — verde.** Manter o direito atual e registrar o caso na obra das contas respeita app/docs/CORTES.md:3018 e app/docs/BACKLOG.md:2961.
- Os dois avisos ganham RESPONDIDA. x_1_aval.txt:1.

**b) LEIS-UI**

- Nenhuma divergência encontrada. O recorte de Uniformes deve ser comum à lista, aos contadores e ao PDF. app/docs/LEIS-UI.md:13,24,69,96.
- A autorização expressa de aparência consta do aval anterior. Permanecem as medidas da casa. x_2_supervisor_grudado.txt:1; app/docs/LEIS-UI.md:204,217.

**c) VEZ, TETO e RITO**

- Leitura correta. As peças não seguram comboio montado nem uma à outra. As peças móveis 1 e 2 não esperam Uniformes; a 3 espera somente para subir. x_1_aval.txt:7.
- Estouro de teto ou volta retorna ao Ronald. x_1_aval.txt:9; x_2_supervisor_grudado.txt:21.
- O rito de construção, revisão, certificação e pouso é compatível com CLAUDE.md:150,163-178 e .claude/skills/raias-e-pouso/SKILL.md:41-49.

**Quatro observações**

1. Os anexos foram lidos pelo texto colado. Registro dos três avais na cópia, estado do c78, contagens de produção e números das duas fichas [nao verificado].
2. O brief também deve fechar o censo de escritores. .claude/skills/fila-e-dossie/SKILL.md:34.
3. A regra geral do B3 admite também liberações específicas por revisão independente. Aguardar Ronald é compatível com ela. .claude/skills/paradas-e-avais/SKILL.md:23-38.
4. Se o diff tocar JS, service worker ou template base, vale a exigência de smoke nas duas cascas antes da subida. .claude/skills/front-ui/SKILL.md:15-16.

**d) Cobertura no servidor**

O aval não responde. Sua emenda ao SUPERVISOR-NO-CELULAR trata exclusivamente da VEZ relativa a Uniformes. x_1_aval.txt:5,7.

O corte anterior dispensou a espera pela cobertura somente para as telas de leitura. app/docs/CORTES.md:3150,3624.

## 01/01 23:35 · sessao 4524499a29af · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie da peca 1, manter 2 e 3 paradas | onde: app/docs/CORTES.md:3150

**0 e a) Conferência por peça**

- **Peça 1 — verde.** Os dois defeitos estão presentes na cópia. A emenda autoriza expressamente sua cura. app/ponto/services/geofence.py:433,452, app/ponto/signals.py:342, x_1_aval.txt:20 (anexo).
- A reavaliação na transferência da pessoa continua somente registrada. app/docs/BACKLOG.md:3038.
- **Peças 2 e 3 — corretamente paradas.** A cobertura no servidor deve anteceder as telas que gravam. A exceção anterior alcança somente telas de leitura. app/docs/CORTES.md:3150,3624.
- A lei escrita já determina a ordem vigente. Somente uma nova emenda do Ronald pode dispensá-la. CLAUDE.md:201,207.
- Fora dessa dependência, os novos atos e o acesso às fotos estão expressamente autorizados pelas emendas. x_1_aval.txt:20 (anexo).
- A parada das peças 2 e 3 não impede a peça 1 de seguir. CLAUDE.md:198.

**b) Leis de UI**

- Os botões podem gravar pelos novos endereços autorizados. Os existentes conservam GET e HEAD. app/docs/CORTES.md:3620, x_1_aval.txt:22 (anexo).
- Contagem e lista devem coincidir. Botão somente quando houver ação disponível. Ação lenta exige feedback e trava do botão. app/docs/LEIS-UI.md:12,23,39,56.
- A confirmação deve usar o diálogo da casa. app/docs/LEIS-UI.md:87, app/templates/core/_dialogo.html:16.
- A volta ao contexto já tem componente e caminho próprios. app/templates/core/gestao_campo.html:15,16.

**c) Proibido**

- Peça 1 cabe nos campos existentes e no juiz atual. app/ponto/models.py:65,72,94, app/ponto/services/geofence.py:95.
- Peça 2 cabe nas coordenadas existentes e na porta de edição. app/colaboradores/models.py:265, app/colaboradores/services/estrutura.py:157.
- Peça 3 cabe nos modelos, passos, fotos e avisos existentes. app/colaboradores/models.py:1181,1201, app/colaboradores/services/uniformes.py:166.
- As duas cascas já carregam o mapa Google. Há também Leaflet local. app/templates/base.html:88, app/templates/base_app.html:80, app/templates/ponto/bater_ponto_v2.html:138.

**d) Travas**

- A ordem Posto → Colaborador já está expressa no código da gaveta GPS. É compatível com a ordem global do atendimento. app/chamados/services/acoes_chamado.py:55,65, app/chamados/models.py:3264.

**e) Encerramento do GPS**

- A edição do posto já dispara a reavaliação após o commit, com retratação e trilha pela porta existente. Nenhuma regra nova de encerramento é necessária. app/ponto/signals.py:350, app/ponto/services/geofence.py:452, app/chamados/reconciliador.py:562.
- Permanecem as recusas por retenção, competência entregue e transição. app/chamados/reconciliador.py:595,605.

**f) VEZ e TETO**

- Corretos conforme o aval. Tetos 40/90, 190/210 e 200/220, duas voltas cada. x_1_aval.txt:22,25 (anexo).
- O rito de cópia, certificação, leitura final e pouso está alinhado às regras. CLAUDE.md:150,175, .claude/skills/raias-e-pouso/SKILL.md:37,41,46.

**Observações**

1. A cópia ainda fecha pelo resultado da primeira avaliação. A cura precisa reler sob as travas. app/ponto/services/geofence.py:431,451.
2. Se houver alteração em JS compartilhado ou template base, o clique do Ronald deve anteceder o pouso. .claude/skills/front-ui/SKILL.md:15.
3. Política de conteúdo efetivamente servida e funcionamento do mapa no aplicativo [nao verificado].
4. Reservar ao Ronald a liberação do B3 é mais restritivo que a regra geral, que prevê outras formas de liberação. .claude/skills/paradas-e-avais/SKILL.md:20.
5. Medidas de produção, fila atual, comboio c78 e presença dos avais de 01/01 na cópia [nao verificado]. Conformidade efetiva com os tetos depende do futuro diff.

## 01/01 23:33 · sessao 1369119a9166 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: peça 2 cabe na estrutura existente; a cura da peça 1 é pré-requisito | proximo: RED da leitura em lote e da validação sob trava | onde: app/ponto/services/geofence.py:417

## 1. Lugar da equipe — contrato de entrada

- Função proposta em `geofence.py`, recebe os postos já carregados e `agora`, devolve um resultado por posto. Uma chamada atende lista, detalhe e validação. Anexo x_1_aval.txt:10-12.
- Consulta `Batida` com `agora - 30 dias <= timestamp <= agora`, `retratada_em__isnull=True`, `gps_accuracy__gte=0`, `gps_accuracy__lte=100`, posição completa conforme `tem_gps`. app/ponto/models.py:63-70; app/ponto/services/geofence.py:126.
- Universo, em uma consulta com dois ramos unidos por OR:
  - `posto_efetivo_id__in=ids`: substituição realizada no posto consultado, inclusive por pessoa de outra equipe.
  - `posto_efetivo__isnull=True`, `ordem_substituicao__isnull=True`, `colaborador__posto_id__in=ids`, `colaborador__situacao='ativo'`, sem histórico recente dos três motivos. app/ponto/models.py:87-106; app/colaboradores/models.py:324-325.
- A exclusão usa `NOT EXISTS` de `HistoricoVinculo` pelo colaborador, `data` no intervalo local correspondente e `motivo__in=('transferencia','vinculo','desvinculo')`. Os três motivos existem nos escritores. app/colaboradores/views.py:451,846,879.
- O histórico serve exclusivamente para excluir. A substituição registrada no posto permanece elegível mesmo quando a pessoa mudou de vínculo. Anexo x_1_aval.txt:10.
- Agrupar pelo posto efetivo ou pelo posto da ficha, contar pessoas distintas e dias distintos por `timezone.localtime(timestamp).date()`. Calcular medianas separadas dos dois campos. app/ponto/models.py:106; app/core/views_gestao_campo.py:222.
- Previsão de **uma consulta adicional**, independentemente do número de postos, usando `Exists` e `values_list`. Plano SQL real [nao verificado].
- Índices existentes: `batida_timestamp_idx` e unicidade colaborador/timestamp. Um índice composto no histórico por colaborador, data e motivo ajudaria futuramente. O aval proíbe migration nesta peça. app/ponto/models.py:111-114; app/colaboradores/models.py:572-580; anexo x_1_aval.txt:26.

## 2. Tabela de decisão e limites

Sejam N as batidas elegíveis, D os dias, C as batidas dentro do raio em torno da mediana, F as batidas fora do raio do pino atual e R o resultado de `raio_do_posto`. app/ponto/services/geofence.py:86,199; anexo x_1_aval.txt:10-11.

| Caso | Entrada | Resposta e texto proposto |
|---|---|---|
| a | N≥10, D≥3, 10C≥7N, pino existente, distância>R | Dois pontos, distância, pessoas e batidas. “A equipe bate a X m do local cadastrado.” Validar. |
| b | N≥10, D≥3, 10C≥7N, sem pino | Um ponto. “O posto está sem local cadastrado.” Validar. |
| c | N≥10, D≥3, 10C<7N e (sem pino ou 2F>N) | “A equipe bate em lugares diferentes.” |
| d | Demais combinações | Quadro ausente. |

Fonte de todas as transições: anexo x_1_aval.txt:11.
- Igualdade no raio conta dentro. Exatamente 10 batidas, três dias e 70% satisfazem os mínimos. Maioria significa estritamente mais da metade. Anexo x_1_aval.txt:10-11.
- Uma pessoa distinta: destacar “Estas batidas são de uma só pessoa”. Marca na lista para a) e b). Anexo x_1_aval.txt:11.
- `calcular_distancia` devolve metros inteiros truncados. Os limites devem usar essa mesma função, inclusive os 50 m. app/ponto/services/geofence.py:86-92.

## 3. Mapa no celular

- O mapa Leaflet do registro de ponto já usa CSS e JS locais, dois pontos e círculo. app/templates/ponto/bater_ponto_v2.html:6,138,231-251.
- O fio já ajusta o enquadramento aos dois pontos com `fitBounds`. app/templates/chamados/fio_colaborador.html:321-333.
- Outra engine existente, Google Maps, é carregada nas duas cascas e usa uma gaveta de 600 px. app/templates/base.html:88; app/templates/base_app.html:80; app/static/js/geo-colab-map.js:21,36.
- Caminho proposto: Leaflet local, mapa dentro do cartão, largura 100%, altura aproximada de 220 px, marcadores identificados e `fitBounds`. Texto permanente com os mesmos fatos do mapa. app/templates/core/gestao_campo.html:13-17; app/templates/chamados/fio_colaborador.html:323-333.
- Recursos externos: imagens dos mapas OpenStreetMap. O Leaflet já está no estático. A política CSP efetiva em produção nas duas cascas é [nao verificado]. app/config/settings/base.py:54-67; app/templates/base.html:89; app/templates/base_app.html:81.
- A página usará posições das batidas existentes. Anexo x_1_aval.txt:14.

## 4. O ato

- Nova rota proposta `webview/gestao-campo/posto/<pk>/validar/`, exclusivamente POST, com CSRF. Endereços atuais conservam seu contrato de leitura. app/core/urls.py:26-32; app/config/settings/base.py:59.
- Entrada: PK da rota e um comprovante assinado do lugar exibido, vinculado ao posto. O lugar exibido serve para comparação. Anexo x_1_aval.txt:12; implementação [nao verificado].
- Verificar `gestao_campo_liberada`, recorte atual, abrir transação, travar o posto com `select_for_update(no_key=True)` e repetir o recorte após a trava. A porta de atribuição de supervisores usa essa mesma trava. app/core/views_gestao_campo.py:44; app/colaboradores/services/estrutura.py:317,454.
- Refazer a conta. Se deixou de ser a)/b) ou o lugar mudou mais de 50 m, recusar e pedir nova leitura. Exatamente 50 m é permitido. Anexo x_1_aval.txt:12.
- Chamar `atualizar_posto(posto, ator=request.user, latitude=..., longitude=...)`. A porta grava precisamente as chaves recebidas por `update_fields`. app/colaboradores/services/estrutura.py:157-177.
- Trilha própria usando `evento`, com ator, antes e depois, `estrito=True`, na mesma transação. O horário já é campo automático. app/core/observ.py:94-153; app/core/models.py:371.
- Dois toques concorrentes: o segundo espera a trava, relê o pino já corrigido e encontra caso d). Uma gravação e uma trilha. Anexo x_1_aval.txt:12.
- Os campos têm sete casas decimais, `max_digits=10`. A mediana deve ser normalizada à precisão persistida antes da apresentação e da conta. Isso mantém a comparação consistente após gravar. app/colaboradores/models.py:265-266.
- Após commit, o sinal reavalia chamados GPS vivos. Na cópia atual, seleciona apenas colaboradores da ficha do posto e julga todas as ocorrências contra ela. A peça 1 precisa corrigir esse universo. app/ponto/signals.py:330-346; app/ponto/services/geofence.py:432-445.
- Outro sinal existente revalida disputas abertas de posto desativado quando o posto está ativo. app/colaboradores/signals.py:49-83.
- A central pode salvar posteriormente um formulário antigo com o pino anterior. Saldo expressamente aceito. app/colaboradores/views.py:1048-1071; anexo x_1_aval.txt:12.

## 5. Confirmação e portas

- Usar a confirmação da casa, “Este lugar é mesmo o posto?”, com Confirmar e Cancelar. Nas duas cascas o componente já existe. app/templates/core/_dialogo.html:119-141; app/templates/base.html:395; app/templates/base_app.html:145.
- Após confirmar, feedback durante o processamento e retorno ao detalhe por redirect. Mensagens propostas: “Local do posto atualizado” ou “O lugar mudou. Confira novamente”. app/docs/LEIS-UI.md:56; app/templates/base.html:328; app/templates/base_app.html:92.
- Posto alheio, inexistente, inativo ou perdido: 404 no GET do detalhe e no GET/POST direto do endereço novo, com requisição autenticada e CSRF válido. POST antigo continua 405. app/core/views_gestao_campo.py:143-152; anexo x_1_aval.txt:13.

## 6. MEDIR

- Universo informado: 24 postos previstos, 79 colaboradores. Anexo x_1_aval.txt:3.
- Postos a)/b): **[nao verificado]**. Postos c): **[nao verificado]**. Total de quadros a)+b)+c): **[nao verificado]**. Chamados que encerrariam: **[nao verificado]**.
- A sonda deve usar a função da peça 2 em lote, dentro de transação de leitura, e comparar a reavaliação dos chamados com o pino atual e com os pinos propostos simultaneamente. Contar chamados distintos que perderiam a premissa. app/core/views_gestao_campo.py:111-118; app/ponto/services/geofence.py:417.
- A função real é `reavaliar_chamados_geofence(chamados, aplicar=False)`: hoje lê `ch.colaborador.posto`, que pode receber o pino em memória. Após a peça 1, garantir que a leitura em seco aceite os postos propostos por identidade, inclusive substituições. app/ponto/services/geofence.py:417-445.
- Perder premissa e efetivamente encerrar são contagens distintas. Conferir `retencao_da_retratacao` e `reconciliaria()`, ambas leituras. A equivalência integral com a cerca transacional de competência permanece [nao verificado]. app/chamados/reconciliador.py:442,593-604; app/chamados/models.py:712.
- Saída agregada apenas. O comando atual imprime identificação individual, portanto sua saída bruta é inadequada ao AVISO. app/ponto/management/commands/reconciliar_geofence.py:34-39.

## 7. CENSO

**LEITORES**
- Lista e detalhe: app/core/views_gestao_campo.py:127,143; app/core/views_supervisao_campo.py:24,44; app/templates/core/gestao_campo.html:13,33.
- Dono e equipe: app/colaboradores/services/estrutura.py:242,454.
- Cerca e consumidores: app/ponto/services/geofence.py:254,417; app/ponto/signals.py:341; app/ponto/management/commands/reconciliar_geofence.py:25.
- Demais leitores do juiz: app/api/views.py:2374; app/api/views_core.py:943; app/ponto/views.py:3239; app/chamados/services/acoes_chamado.py:345; app/colaboradores/views.py:2834.

**ESCRITORES**
- Edição do pino: app/colaboradores/services/estrutura.py:157; chamada da central em app/colaboradores/views.py:1071. Admin somente leitura em app/colaboradores/admin.py:58.
- Dono do posto: app/colaboradores/services/estrutura.py:273,279,295.
- Histórico de vínculo: app/colaboradores/services/historico_vinculo.py:7,20.
- Registro da substituição: app/api/views.py:595; app/api/views_core.py:573; app/ponto/services/triagem_batida.py:702.
- Trilha e encerramento: app/core/observ.py:94; app/chamados/reconciliador.py:562.

**PROVAS**
- Leitura, ausência de escrita SQL, contagem estável, sigilo e navegação a 375 px: app/core/tests/test_gestao_campo.py:235,448,613,673.
- Reavaliação seca, fechamento, chamado ainda fora e sinal: app/ponto/tests/test_reconciliar_geofence.py:68,91,99.
- Selos do juiz, raio, porta de cadastro e diálogo: app/ponto/tests/test_contract_geofence_juiz_unico.py:44,55; app/core/tests/test_selo_raio_de_um_sitio.py:89; app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52; app/core/tests/test_contract_l8_dialogo.py:86.
- Duas cascas e mapa existente: app/colaboradores/tests/test_geo_painel.py:40.

**TESTES QUE CAEM** [nao verificado]
- O teste atual recusa escrita nas rotas antigas, exige SQL constante e impõe teto de 14 consultas na lista e 15 no detalhe. Uma consulta adicional pode estourar esse teto. Execução [nao verificado]. app/core/tests/test_gestao_campo.py:245-274.
- Com a rota de escrita independente, o teste de somente leitura continua compatível. Os selos mordem uma segunda porta de cadastro, raio duplicado ou confirmação nativa. app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52; app/core/tests/test_selo_raio_de_um_sitio.py:89; app/core/tests/test_contract_l8_dialogo.py:86.

Padrões realizados: Single Writer Principle, Clock Injection, evento após commit e idempotência do ato. app/docs/GLOSSARIO.md:12,15,19,30.

## 8. RED e oito defeitos para plantar

- Matriz RED: os quatro casos da tabela, limites 9/10 batidas, 2/3 dias, 60%/70%, dentro/no raio/fora, 50/51 m, uma pessoa, cancelamento, sucesso e desaparecimento do botão. Anexo x_1_aval.txt:10-12.
- Defeitos plantados, cada qual com teste que deve falhar: (1) posto alheio, (2) troca de dono entre abertura e toque, (3) dois toques, (4) recém-transferido contaminando mediana, (5) substituição atribuída ao posto errado, (6) retirada incluída, (7) raio ou endereço gravado junto, (8) limite de 50 m ignorado. Anexo x_1_aval.txt:23. [nao verificado]
- Caso de origem obrigatório: três chamados encerrados com trilha, quarto chamado ainda vivo e botão ausente, nas duas cascas a 375 px. Anexo x_1_aval.txt:4,27.

**Orçamento estimado** [nao verificado]:
- Produto: `geofence.py` 62, `views_gestao_campo.py` 55, `urls.py` 1, `gestao_campo.html` 34, JS do mapa 25. Total **177/190**.
- Testes: serviço 85, `test_gestao_campo.py` 115. Total **200/210**. Duas voltas. Anexo x_1_aval.txt:25. [nao verificado]

## 9. PERGUNTAS

Zero perguntas de lei. A construção tem contrato suficiente. Permanecem pendentes os números da sonda, a confirmação da CSP em produção e os resultados dos testes [nao verificado]. [nao verificado]

## 01/01 23:33 · sessao 912a56bbf689 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: quatro pontos de escape incorreto confirmados por leitura | proximo: corrigir na saida e provar no navegador | onde: app/templates/ponto/fila_justificativas.html:68

## 1. Os quatro achados

- **A — Fila de justificativas.** O `status` vem do endereço e chega ao contexto sem normalização. Entra diretamente em código JavaScript dentro de um atributo HTML. O escape automático do Django protege o HTML, mas o navegador decodifica as entidades do atributo. app/ponto/views.py:1723-1774, app/templates/ponto/fila_justificativas.html:68.
- **B1 — Turnos abertos.** O `escapejs` protege a passagem inicial do nome para JavaScript. Depois, o nome volta a ser interpretado como HTML pelo `innerHTML`. app/templates/ponto/turnos_abertos.html:78, app/templates/ponto/turnos_abertos.html:128-132.
- **B2 — Dashboard.** O nome sai do banco pelo JSON e entra diretamente na montagem de HTML da gaveta. app/core/views.py:1025-1054, app/templates/core/dashboard2.html:277-284.
- **B3 — Espelho em lote.** A busca mostra o nome corretamente com `textContent`, mas a tabela de selecionados usa `innerHTML`. app/relatorios/views.py:853-863, app/templates/relatorios/espelho_lote.html:101-102,152.

Nos três casos B, o navegador pode interpretar como marcação um texto que deveria permanecer literal. A própria casa documenta esse defeito. app/static/js/hasner-ui.js:73-88.

A execução efetiva de JavaScript e a prova no navegador ficam [nao verificado].

## 2. Permissões e cadastro

| Tela | Exigência | Fonte |
|---|---|---|
| Justificativas | `ver_justificativas` | app/ponto/views.py:1718-1721 |
| Turnos abertos | Login e `ver_painel_situacional` | app/ponto/views.py:385-388 |
| Dashboard | Login e `ver_dashboard_gestao` | app/core/views.py:144,186,992 |
| Espelho em lote | Login e `ver_relatorios` | app/relatorios/views.py:23-26,1214-1226 |

O juiz comum também recusa usuários anônimos e inativos. app/colaboradores/mixins.py:348-356.

A autorização não resolve o escape incorreto de A. O comportamento de um link externo preparado fica [nao verificado].

**Gravação do nome**

- Admissão e edição exigem `editar_cadastro`. app/colaboradores/views.py:1357-1359,1513-1515.
- O campo aceita até 200 caracteres, sem validador específico para sinal de menor. app/colaboradores/models.py:322.
- A validação de tamanho confere comprimento. app/core/validacao.py:46-59.
- O Django admin de colaboradores é somente leitura. app/colaboradores/admin.py:73, app/core/admin.py:66-79.
- A confirmação de contato pelo próprio colaborador grava telefone e e-mail. app/core/views.py:1137-1158.
- O importador localizado grava telefone e e-mail. app/colaboradores/management/commands/importar_telefones_nexti.py:110-113.

Outras portas próprias ou importadores que gravem o nome [nao verificado].

## 3. Outros pontos para revisão preventiva

A varredura textual encontrou outros lugares que merecem a mesma conferência de escape. A exploração deles [nao verificado].

| Arquivo | Linha |
|---|---:|
| app/templates/core/painel_operacional.html | 370 |
| app/templates/core/painel_tv.html | 220-233 |
| app/templates/relatorios/historico_chamados.html | 170-173 |
| app/templates/inteligencia/index.html | 255 |

## 4. Conserto e prova

A casa já possui **`hxEsc()`**, usado inclusive na busca do espelho avulso. app/static/js/hasner-ui.js:81-88, app/templates/relatorios/espelho_pdf_avulso.html:132.

- **A:** codificar o parâmetro de URL e aplicar `escapejs` no contexto JavaScript. app/templates/ponto/fila_justificativas.html:68.
- **B:** aplicar `hxEsc()` aos valores textuais inseridos no HTML ou usar `textContent`. app/templates/ponto/turnos_abertos.html:130, app/templates/core/dashboard2.html:280, app/templates/relatorios/espelho_lote.html:101.

**Teste vermelho proposto.** Aproveitar a guarda existente de valores crus em HTML e acrescentar prova de navegador com texto literal contendo caracteres especiais. app/core/tests/test_contract_template_bem_formado.py:180-184, app/core/tests/test_smoke_chromium.py:92-135.

Quatro regressões que a prova deve detectar em ambiente isolado:

1. Perda da codificação do filtro.
2. Perda da preservação literal do nome em Turnos.
3. Perda da preservação literal do nome no Dashboard.
4. Perda da preservação literal do nome no Espelho.

Resultado vermelho e mutantes executados [nao verificado].

**Estimativa inicial:** até 20 linhas de produto e 80 de teste [nao verificado]. [nao verificado]

Os dois modelos em `templates/ponto/` exigem mão única e leitura final com `APROVA-DIFF`. A classificação considera qualquer segmento `ponto/` ou `folha/` no caminho. CLAUDE.md:163-165,357-358, bin/mao_unica.py:26,233-241.

## 5. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| Já faz? | A casa tem a função de escape e a guarda, mas os quatro pontos escaparam. app/static/js/hasner-ui.js:73-88, app/core/tests/test_contract_template_bem_formado.py:180-184. |
| Quanto afeta? | Quatro telas confirmadas por leitura. Pessoas, dias, minutos e competências afetadas [nao verificado]. |
| Cabe em saída existente? | Sim, reutilizar a função e a guarda existentes. app/core/tests/test_contract_template_bem_formado.py:115-126. |
| Depende de juiz em obra viva? | Nenhuma alteração de juiz é necessária para a correção proposta. CLAUDE.md:273-275. |
| Teto | Proposta de uma fatia, duas voltas, 20 linhas de produto e 80 de teste [nao verificado]. | [nao verificado]

**Recomendação:** registrar o achado antigo e tratar a correção em uma fatia pequena de segurança, conforme o destino previsto para achados fora do marco. CLAUDE.md:172-174.

Nenhum arquivo foi criado, editado ou apagado. A revisão ficou restrita à leitura. O hash Git da cópia [nao verificado].

## 01/01 23:27 · sessao bc31c19e95da · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: achado | proximo: RED da peça 1, corrigir posto efetivo e travar antes de encerrar | onde: app/ponto/services/geofence.py:433

## 1. O posto da batida

- A batida guarda `ordem_substituicao`, FK para `OrdemSubstituicao`, e `posto_efetivo`, FK protegida para `Posto`. Ambos admitem valor nulo. `app/ponto/models.py:87-100`
- Os dois kernels da API e a triagem preenchem esses campos durante a substituição. `app/api/views.py:595-596`, `app/api/views_core.py:573-574`, `app/ponto/services/triagem_batida.py:701-702`
- A autoridade já existe: **`Batida.posto_para_calculo`**. Devolve o posto efetivo ou, na ausência dele, o posto da ficha. `app/ponto/models.py:102-105`
- O produtor `verificar_geofence` usa essa propriedade; a reavaliação usa exclusivamente `ch.colaborador.posto`. B3 confirmado na cópia. `app/ponto/services/geofence.py:258,433-444`
- A cura proposta carrega as batidas com `select_related('posto_efetivo', 'colaborador__posto')` e pergunta à propriedade de cada uma. Continua usando `calcular_distancia`, `raio_do_posto` e `classificar_posicao`. `app/ponto/services/geofence.py:442-444`

## 2. Batidas retiradas e casos antigos

- O filtro é `retratada_em__isnull=True`. A autoridade reutilizável é `batidas_apuraveis`, inclusive para filtrar um lote em memória. `app/ponto/turnos.py:3126-3151`
- A própria Resolver já filtra as batidas ligadas ao chamado por pessoa e retratação. `app/chamados/services/acoes_chamado.py:322-326`
- Carregar primeiro as batidas ligadas, inclusive retiradas, permite distinguir uma retirada de uma ocorrência antiga sem batida encontrada. Preservar o julgamento legado com o posto da ficha e precisão desconhecida. `app/ponto/services/geofence.py:409-415,436-444`
- Se todas as ocorrências forem descartadas, manter o chamado vivo. O destino está registrado na lista do DP. `app/docs/BACKLOG.md:3030`
- Posto inexistente ou sem pino impede o encerramento. Aplicar essa guarda a cada posto utilizado. `app/ponto/services/geofence.py:434-435`
- Posto desativado continua existindo e pode ter pino. A regra atual permite julgá-lo. A exclusão física é protegida pelas relações da batida e da pessoa. `app/colaboradores/services/estrutura.py:180-184`, `app/ponto/models.py:94-100`, `app/colaboradores/models.py:324`

## 3. AS TRAVAS

| Porta | Ordem atual | Onde |
|---|---|---|
| Edição do posto | Posto, explicitamente quando grava `exigente`, e pelo UPDATE nos demais campos | `app/colaboradores/services/estrutura.py:156-176` |
| Mudança de município | Escrita do posto → regeneração dos vínculos | `app/colaboradores/services/estrutura.py:197-204` |
| Atribuição de supervisor | Postos por PK → ligações de conta por PK | `app/colaboradores/services/estrutura.py:317-326,503-504` |
| Cadastro da pessoa | Pessoa → gravação | `app/colaboradores/services/colaborador.py:72-88,156-178` |
| Troca de posto da pessoa | Empresas → pessoas → vínculos por PK → células por data | `app/colaboradores/views.py:777-784,1683-1689`, `app/colaboradores/services/vinculo.py:1242-1253` |
| Troca de calendário | Empresa → pessoa → vínculo | `app/colaboradores/services/vinculo.py:517-519` |
| Restauração de vínculo | Vínculos por PK → células | `app/colaboradores/services/vinculo.py:1133-1143,1308-1310` |
| Retratação automática | Pessoa → disputas → chamados → perguntas, quando necessárias | `app/chamados/reconciliador.py:571-599,630` |
| Produtor geofence | Pessoa → criação ou agregação ao chamado | `app/ponto/services/geofence.py:357-389` |
| Reavaliação geofence | Julgamento sem trava → porta de retratação | `app/ponto/services/geofence.py:431-457` |

A ordem global é centralizada em `PerguntaDisputa.trava_na_ordem`, com PK crescente dentro de cada grupo. `app/chamados/models.py:3264-3364`

**Sequência proposta, por chamado:**

1. Abrir `transaction.atomic()` e descobrir os postos candidatos pelas ocorrências. `app/ponto/services/geofence.py:409-415`
2. Travar os postos em PK crescente com `select_for_update(no_key=True)`. Há precedente na casa. `app/colaboradores/services/estrutura.py:317-318`
3. Travar pessoa, disputas e chamados pela porta global. `app/chamados/models.py:3264-3287`
4. Reler chamado, situação, pessoa, batidas e postos. Se apareceu posto ainda não travado, abandonar esse encerramento sem adquirir nova trava. `app/chamados/services/acoes_chamado.py:55-72`
5. Julgar novamente as ocorrências elegíveis. Havendo acusação, falta de pino ou ausência de ocorrências elegíveis, manter vivo. `app/ponto/services/geofence.py:433-446`
6. Encerrar pela mesma `retratar_com_motivo`, mantendo as travas até o commit, a trilha e as recusas existentes. `app/chamados/reconciliador.py:562-606,647-670`

**Risco de espera circular:** a marca de feriado já trava posto antes de encerrar chamados. A Resolver também trava posto antes da pessoa. Inverter essa ordem na cura permite que cada porta espere pela outra. `app/colaboradores/services/feriado_do_posto.py:348-373`, `app/chamados/services/acoes_chamado.py:55-72`

Usar `no_key=True` segue o precedente que permite referências por FK durante a trava do posto. `app/colaboradores/services/estrutura.py:316-318`

## 4. Evento e vigia

- O sinal atual seleciona somente chamados vivos de pessoas cadastradas no posto editado. `app/ponto/signals.py:342-345`
- Consulta proposta: manter esse ramo e acrescentar `Q(colaborador_id__in=batidas_apuraveis(None).filter(posto_efetivo_id=instance.pk).values('colaborador_id'))`. Uma consulta SQL de seleção, com subconsulta. `app/ponto/turnos.py:3126-3159`, `app/ponto/signals.py:342-345`
- Dentro da reavaliação, conferir se a batida efetiva pertence às ocorrências daquele chamado. Isso exclui candidatos encontrados por substituições antigas sem relação com o chamado vivo. Há consultas adicionais por chamado na releitura sob trava. Contagem executada [nao verificado].
- O contexto guarda nome, endereço, geometria e raio do posto original, além dos IDs das batidas. Falta identificador do posto por ocorrência. `app/ponto/services/geofence.py:344-351,377-394`
- Manter `transaction.on_commit`. O evento adquire suas próprias travas após a edição ser confirmada. `app/ponto/signals.py:337-346`
- B4 confirmado: hoje existe uma janela entre julgamento e encerramento. O evento posterior só encontra chamados vivos. `app/ponto/services/geofence.py:431-457`, `app/ponto/signals.py:342-345`
- O vigia das 07h24 usa `--alarme`, apenas conta candidatos e sai com código 2 quando os encontra. Com `--apply` manual, usa a mesma cura e pode encerrar candidatos diferentes dos atuais. `app/config/crons.py:554`, `app/ponto/management/commands/reconciliar_geofence.py:27-43`

## 5. CENSO

**LEITORES**

- Reavaliação, dois chamadores de produção encontrados: sinal de posto e comando de reconciliação. `app/ponto/signals.py:345`, `app/ponto/management/commands/reconciliar_geofence.py:34`
- Posto efetivo: produtor, geometria do turno e ping dos dois kernels e do ponto web. `app/ponto/services/geofence.py:222,258`, `app/api/views.py:2352`, `app/api/views_core.py:921`, `app/ponto/views.py:3220`
- Gaveta da Resolver: permanece medindo pelo posto da ficha, conforme aval. `app/chamados/services/resolver_caso.py:436-442`

**ESCRITORES**

- Registro, retirada e restauração de batidas. `app/ponto/registro_batida.py:171,399-424`
- Cadastro e edição do posto. `app/colaboradores/services/estrutura.py:127-131,156-184`
- Alertas e chamados GPS, inclusive agregação de ocorrências. `app/ponto/services/geofence.py:254-389`
- Fechamento, justificativa vinculada, perguntas e trilha de retratação. `app/chamados/reconciliador.py:647-670`

**PROVAS**

- Reavaliação, legado, dry-run, precisão e evento. `app/ponto/tests/test_reconciliar_geofence.py:68-112`
- Posto efetivo normal e substituição. `app/ponto/tests/test_motor_substituicao.py:187-206`
- Agrupamento do produtor. `app/ponto/tests/test_geofence_dedup.py:42-91`
- Juiz único, posto de referência e raio. `app/ponto/tests/test_contract_geofence_juiz_unico.py:44-71`, `app/ponto/tests/test_juiz_classificar_posicao_nasce.py:30-48`, `app/core/tests/test_selo_raio_de_um_sitio.py:89`
- Catálogo e retratação atômica com recusas. `app/ponto/tests/test_geofence_catalogo_premissa.py:67-72`, `app/ponto/tests/test_jz1_autoridade_unica.py:187`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524`
- Catraca da trava global e prova concorrente já utilizável como molde. `app/chamados/tests/test_e1_v7_catracas.py:387`, `app/chamados/tests/test_resolver_atos.py:530`

**TESTES QUE CAEM** [nao verificado]

- Se simplesmente excluir toda ocorrência sem batida encontrada, caem as provas que usam IDs históricos sem registro correspondente. `app/ponto/tests/test_reconciliar_geofence.py:41-45,83`, `app/ponto/tests/test_jz1_autoridade_unica.py:199-208`
- Se exigir batida ligada até no legado, cai também a prova da recusa por competência entregue. `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524`
- Com o desenho proposto, nenhuma quebra de teste existente identificada por leitura. Execução [nao verificado]. [nao verificado]

## 6. Contrato e matriz de testes [nao verificado]

Entrada: chamados GPS vivos, contexto novo ou legado, `aplicar=False` por padrão e relatório opcional. Preservar retorno e motivos de recusa. `app/ponto/services/geofence.py:409-429,457-465`

| Teste proposto | Resultado exigido | Onde | [nao verificado]
|---|---|---|
| R1. Batida normal corrigida | Encerra com trilha | `app/ponto/services/geofence.py:446-465` |
| R2. Substituição ainda acusando | Permanece vivo | `app/ponto/models.py:103-105` |
| R3. Substituição corrigida em outro posto | Encerra pelo evento | `app/ponto/signals.py:342-345` |
| R4. Retirada fora e outra dentro | Encerra | `app/ponto/turnos.py:3148-3151` |
| R5. Todas retiradas | Permanece vivo | `app/docs/BACKLOG.md:3030` |
| R6. Ocorrência antiga sem batida | Julgamento anterior preservado | `app/ponto/services/geofence.py:409-415` |
| R7. Posto efetivo sem pino | Permanece vivo | `app/ponto/services/geofence.py:434-435` |
| R8. Edição concorrente entre julgamento e fecho | Edição espera pela trava | `app/chamados/tests/test_resolver_atos.py:530` |
| R9. Transferência durante espera da trava | Recusa encerramento se surgir posto não travado | `app/chamados/services/acoes_chamado.py:69-72` |
| R10. Competência entregue | Recusa preservada | `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524` |

R2–R5, R7 no posto efetivo, R8 e R9 devem demonstrar os defeitos ou suas corridas. R1, R6 e R10 protegem comportamento existente. Vermelhos efetivamente executados [nao verificado].

Padrões realizados: **Single Writer Principle**, arquitetura orientada a eventos e registro imutável com evento compensatório. `app/docs/GLOSSARIO.md:12,16,28`

## 7. Seis defeitos para plantar

1. Julgar tudo pelo posto da ficha. R2. `app/ponto/services/geofence.py:433`
2. Contar batida retirada. R4. `app/ponto/turnos.py:3148`
3. Encerrar quando a lista elegível fica vazia. R5. `app/docs/BACKLOG.md:3030`
4. Liberar a trava antes de encerrar. R8, duas conexões. `app/chamados/tests/test_resolver_atos.py:530`
5. Retirar o ramo das substituições do sinal. R3. `app/ponto/signals.py:342`
6. Travar pessoa antes do posto. R8, conferindo também a ordem de aquisição. `app/colaboradores/services/feriado_do_posto.py:348-356`

## 8. Teto e perguntas

| Arquivo | Adições estimadas |
|---|---:|
| `app/ponto/services/geofence.py` | 35 |
| `app/ponto/signals.py` | 5 |
| `app/ponto/tests/test_reconciliar_geofence.py` | 56 |
| `app/chamados/tests/test_resolver_atos.py` | 34 |
| **Total produto / teste** | **40 / 90** | [nao verificado]

Cabe na estimativa, sem folga. Diff efetivo e execução dos seis defeitos [nao verificado].

**Produção:** o anexo B3 informa zero substituições entre os 237 chamados vivos medidos anteriormente. O efeito quantitativo atual da cura permanece [nao verificado]. O estoque e o evento de transferência seguem registrados em `app/docs/BACKLOG.md:3038`.

**PERGUNTAS DE LEI: 0.**

Leitura somente. Banco, logs, suíte e confirmação independente do hash Git [nao verificado]. [nao verificado]

## 01/01 23:27 · sessao 7a2dc281b261 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: a porta de Uniformes comporta o modo supervisor | proximo: RED do recorte pelo posto do pedido | onde: app/colaboradores/services/uniformes.py:75

## 1. Modo próprio do supervisor

- Hoje `proprio=True` identifica o colaborador pelo login em `pedir`, limita seus pedidos em `recorte` e permite confirmar recebimento em `_passar`. `ler_pedidos` atende à central. `app/colaboradores/services/uniformes.py:47,60,75,143,231`
- Proposta: acrescentar `campo=True`, exclusivo em relação a `proprio`, em `pedir`, `_passar` e `ler_pedidos`. Usar `recorte_gestao_campo` para obter os postos efetivamente pertencentes ao supervisor. `app/colaboradores/services/estrutura.py:454`
- Preservar integralmente `pode_ver`, `exigir` e `recorte`. As chamadas sem o modo novo continuam sujeitas aos direitos da central. `app/colaboradores/services/uniformes.py:38,42,60`
- `test_campo_recusado` já protege lista, PDF, gaveta e gravações da central. `test_pilula_sem_direito_e_barra_igual` protege a pílula. Falta repetir ambos com o login pessoal de supervisor habilitado. `app/colaboradores/tests/test_uniformes.py:168,327`

## 2. Lista e número

- Usar `PedidoUniforme.posto_id` dentro dos postos retornados pelo recorte, inclusive quando a pessoa já foi transferida. A ficha atual serve para escolher quem pode receber pedido novo. `app/colaboradores/models.py:1185-1187`
- Reutilizar `ler_pedidos`, seus dias úteis e seus relacionamentos carregados em lote. No modo campo, ordenar Separado primeiro e depois por antiguidade. Preservar a ordem da central. `app/colaboradores/services/uniformes.py:215,231-254`
- Mostrar pessoa, posto, peça, tamanho, motivo, dias úteis, foto e Entreguei quando Separado. `app/colaboradores/models.py:1181-1193`
- Na leitura proposta, estimam-se cinco consultas de dados para 100 pessoas com pedidos: duas do recorte, pedidos, passos com autores e feriados. Consultas da sessão e permissões são adicionais. `app/colaboradores/services/estrutura.py:242,454`; `app/core/feriados.py:96` [nao verificado]
- Meu dia reutiliza os IDs de postos que já possui e conta Separados pelo mesmo queryset em uma consulta `COUNT`. `app/core/views_gestao_campo.py:56`; `app/docs/LEIS-UI.md:12`
- O seletor de pessoas usa `vinculos_do_dia_carregado` em lote, com duas a três consultas previstas pelo carregador. `app/escala/alimentacao.py:340`

## 3. Entreguei e Pedir

- Entreguei chama `_passar` no modo campo, exclusivamente para `entregue`, partindo de Separado. Grava o usuário pessoal em `autor` e dispara o aviso após o commit. `app/colaboradores/services/uniformes.py:143-171`
- Preservar `recebido_em` para a confirmação posterior da própria pessoa. O comando de aviso já atende app e PWA. `app/colaboradores/services/uniformes.py:151,168`; `app/colaboradores/management/commands/avisar_uniforme.py:23-31`
- A ordem proposta de travas é posto, colaboradores envolvidos e pedido. Relê o recorte sob a trava do posto, compartilhada com a troca de supervisor. Conferir também ligação viva e alterações da equipe durante a espera. `app/colaboradores/services/estrutura.py:317,328,487`; `app/chamados/models.py:3264`
- Pedir exige pessoa ativa com posto da ficha pertencente ao supervisor. Havendo vínculo do dia, o posto desse vínculo também precisa pertencer a ele. A gravação usa a regra existente de `posto_do_pedido`. `app/colaboradores/services/estrutura.py:462`; `app/colaboradores/services/uniformes.py:71,85`
- Aplicar essa conferência no seletor e novamente na gravação, após a trava. `app/colaboradores/views_uniformes.py:167-175`; `app/colaboradores/services/uniformes.py:83`
- Continua existindo um único pedido aberto por pessoa e peça. Se estiver no posto do pedido pretendido, devolver o existente. Se estiver em outro posto, informar **Há um pedido aberto na central.** sem devolver seu identificador. `app/colaboradores/models.py:1197`; `app/colaboradores/services/uniformes.py:90-95`; anexo `x_1_aval.txt:17`
- Separar, Recusar e cadastro de peças conservam suas portas atuais. `app/colaboradores/services/uniformes.py:179,191,197`

## 4. Foto

- `/media/uniformes/` é bloqueado inclusive para staff. `app/core/media_protegida.py:11-18`
- A URL própria serve a foto ao titular ou à central autorizada, responde 404 fora do recorte e usa `FileResponse` sem cache. `app/colaboradores/views_uniformes.py:237-255`
- Acrescentar endereço de foto da Gestão de campo que reutilize essa entrega de arquivo, aplicando exclusivamente o recorte pelo posto do pedido. A porta pessoal existente continua atendendo Meus pedidos. `app/colaboradores/views_uniformes.py:239`; `app/core/views_gestao_campo.py:44`
- Endereço direto de foto ou Entreguei de outro supervisor deve responder 404, inclusive depois de troca de dono. `app/colaboradores/services/estrutura.py:454`; anexo `x_1_aval.txt:17`

## 5. Nome

- Hoje `nome_autor` reconhece o titular do pedido. Para qualquer outro autor, devolve nome completo ou username, que pode ser CPF no login pessoal. `app/colaboradores/services/uniformes.py:221-228`; `app/colaboradores/views.py:1438-1441`
- Buscar o colaborador ligado ao usuário autor por `autor__colaborador` no carregamento existente. Havendo vínculo, mostrar seu nome cadastrado. Para conta da central sem colaborador, manter o retorno atual. `app/colaboradores/models.py:353`; `app/colaboradores/services/uniformes.py:233`
- A apresentação de autores alimenta lista, histórico, PDF, gaveta e mensagem de confirmação. A expressão “A própria pessoa” na lista de abertos tem corte próprio. `app/colaboradores/views_uniformes.py:64-68,135`; `app/templates/colaboradores/uniformes/lista.html:27`; `app/templates/colaboradores/uniformes/_gaveta.html:10`; `app/docs/CORTES.md:4780`

## 6. Só registrar

- **Histórico da Gestão de campo não reconhece esses atos.** Ele lê `LogAuditoria` e `HistoricoVinculo`, enquanto Pedir e Entreguei gravam `PassoPedidoUniforme`. A atribuição histórica também segue as contas ligadas, pelo usuário da conta de gestão. `app/core/atos_de_gestao.py:577-596,640,710-724`; `app/colaboradores/services/uniformes.py:105,166`
- **Meu dia com aviso pendente:** qualquer aviso pendente ou falho impede a leitura lavrada quando há universo restrito. Meu dia então refaz a fila viva. O tempo efetivo não foi medido. `app/chamados/services/resolver_lavrado.py:137-140`; `app/core/views_gestao_campo.py:81-84` [nao verificado]

## 7. Cruzamento com a outra peça

- O supervisor escolhido na central pode cruzar `recorte`, `ler_pedidos`, `pilula` e a conferência de posto em `pedir`. Manter a seleção da central dentro de seu modo e o recorte móvel em ramo próprio. `app/colaboradores/services/uniformes.py:60,88,231,257`
- Já existe `recorte_supervisor` em estrutura, cujo resultado inclui postos e colaboradores pela ficha atual. O recorte móvel de Uniformes precisa dos postos do pedido. `app/colaboradores/services/estrutura.py:260-270`
- Aval integral e andamento da outra peça em espera [nao verificado].

## 8. CENSO

**LEITORES**

- Central: lista, histórico, PDF, gaveta, peças, seletor de pessoas e mensagens dos atos. `app/colaboradores/views_uniformes.py:45,119,133,154,184`
- Pessoa: Meus pedidos, foto e contador individual. `app/colaboradores/views_uniformes.py:214,239`; `app/colaboradores/services/uniformes.py:266,287`
- Pílula central, painel do aplicativo nos dois servidores e tela principal da PWA. `app/colaboradores/views.py:3063`; `app/api/painel_do_app.py:90`; `app/api/views.py:398`; `app/api/views_core.py:376`; `app/core/views.py:261`
- Aviso de mudança de estado e trilha de autores. `app/colaboradores/management/commands/avisar_uniforme.py:19`; `app/colaboradores/services/uniformes.py:249`
- Gestão de campo partilha a casca e o recorte entre Meu dia, Postos e Pessoa. `app/templates/core/gestao_campo.html:6-14`; `app/core/views_gestao_campo.py:56,132,148,219`

**ESCRITORES**

- Pedido e primeiro passo em `pedir`, foto em `_gravar_foto`, estados e passos em `_passar`, catálogo em `salvar_peca`. `app/colaboradores/services/uniformes.py:103,109,164,197`
- A restrição de uma porta escritora para os três modelos está registrada. `app/core/portas.py:488-490`
- Atribuição de postos pela porta `_executar_supervisao`, com trava antes da alteração. `app/colaboradores/services/estrutura.py:295,317,347`

**PROVAS**

- Estados, repetição, recusa, permissões, recorte por posto, ordem, consultas e concorrência. `app/colaboradores/tests/test_uniformes.py:56,77,139,168,185,254,433,440,449`
- Nome, foto, confirmação pessoal, aviso após commit e concorrência. `app/colaboradores/tests/test_uniformes_pessoa.py:52,75,123,161,202,256`
- Navegador nas cascas. `app/colaboradores/tests/test_smoke_uniformes.py:111`; `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:117`; `app/core/tests/test_gestao_campo.py:673`
- Selos da porta escritora, juiz dos dias úteis e ordem de travas. `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:92`; `app/core/juizes.py:772`; `app/core/tests/test_medida_turno_do_par.py:375`; `app/chamados/tests/test_e1_v7_catracas.py:387`

**TESTES QUE CAEM com a mudança** [nao verificado]

- Se alargar a central, caem as provas de direito e recorte. Se alterar a ordem comum, cai a prova dos 500 pedidos. `app/colaboradores/tests/test_uniformes.py:168,201,270`
- Se trocar a confirmação pessoal pela entrega administrativa, cai a prova de preservação do autor e de `recebido_em`. `app/colaboradores/tests/test_uniformes_pessoa.py:161-178`
- Atenção ao orçamento existente do Meu dia, 48 consultas com fonte lavrada e 95 com leitura viva. A consulta adicional precisa caber. `app/core/tests/test_gestao_campo.py:632`
- Os testes antigos de GET/HEAD e recusa de POST continuam válidos. A proposta preserva seus contratos. Nenhum teste executado nesta leitura. `app/core/tests/test_gestao_campo.py:597-611` [nao verificado]

**Contrato de entrada**

- Novos endereços de lista e foto por GET, Pedir e Entreguei por POST com CSRF. Sessão pessoal, direito `gestao_campo`, carimbo do aplicativo e recorte relido no servidor. `app/core/views_gestao_campo.py:44,111-124`; `app/config/settings/base.py:59`
- Pedir recebe pessoa, peça, tamanho e motivo. Entreguei recebe o ID do pedido. Usuário, posto autorizado e estado vêm do servidor. `app/colaboradores/services/uniformes.py:75,143`

**Matriz de transições — cada linha é um RED proposto**

| Entrada | Resultado esperado |
|---|---|
| Pedir sem aberto | Pedido e um passo, autor supervisor. `uniformes.py:103` |
| Pedir com aberto no mesmo posto | Mesmo pedido e passo. `uniformes.py:90` |
| Pedir com aberto em outro posto | Mensagem da central, zero gravações. Anexo `x_1_aval.txt:17` |
| Pedido → Entreguei | Recusa do ato. `uniformes.py:159` |
| Separado → Entreguei | Entregue, um passo e um aviso. `uniformes.py:164-170` |
| Entregue → Entreguei | Já registrado, autor original preservado. `uniformes.py:156` |
| Recusado → Entreguei | Estado preservado, zero aviso. `uniformes.py:157` |
| Entregue → Recebi pelo titular | Confirmação pessoal, passo preservado. `uniformes.py:151-158` |
| Perdeu o posto antes do ato | 404, zero gravações. `estrutura.py:454` |

Padrões realizados: **Single Writer Principle**, **Policy Enforcement Point** e contador igual ao universo. `app/docs/GLOSSARIO.md:12,33`; `app/docs/LEIS-UI.md:12,23`

**Teto estimado, linhas acrescentadas**

- Produto: `services/uniformes.py` 80, `views_gestao_campo.py` 52, `views_uniformes.py` 8, `core/urls.py` 4, `gestao_campo.html` 6, `_gestao_campo_meu_dia.html` 3, novo parcial Uniformes 40. **193/200**. [nao verificado]
- Teste: novo `test_gestao_campo_uniformes.py` 160, `test_gestao_campo.py` 50, `test_uniformes_pessoa.py` 10. **220/220**. [nao verificado] [nao verificado]

## 9. Oito defeitos para plantar

1. Recortar pela ficha atual, vazando pedido de outro posto na lista e no número. `app/colaboradores/services/uniformes.py:67`
2. Abrir foto fora do recorte. `app/colaboradores/views_uniformes.py:243`
3. Entregar pedido alheio ou de posto perdido durante a espera. `app/colaboradores/services/estrutura.py:317,454`
4. Permitir Separar ou Recusar pelo modo campo. `app/colaboradores/services/uniformes.py:179,191`
5. Permitir Pedir para pessoa com ficha em posto alheio. `app/colaboradores/services/estrutura.py:462`
6. Ignorar vínculo do dia em posto alheio. `app/colaboradores/services/uniformes.py:86`
7. Dois toques produzirem dois passos ou dois avisos. `app/colaboradores/services/uniformes.py:146,156,168`
8. Retornar o username pessoal como autor na central. `app/colaboradores/services/uniformes.py:225-228`

## 10. PERGUNTAS

Zero. As decisões de produto estão no aval fornecido, itens (8) a (11). `x_1_aval.txt:16-19`

**Produção:** a sonda informa 79 colaboradores e 24 postos. Quantidade de pedidos, fotos, tempos de abertura e hash da cópia [nao verificado]. Nenhum arquivo alterado.

## 01/01 23:26 · sessao 97448b218e20 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: iniciar peca 1 e esclarecer a dependencia das pecas 2 e 3 | onde: app/docs/CORTES.md:3150

**a) Conferência por peça**

- **Peça 1 — verde. Segue.** Corrige os dois defeitos herdados, preservando o juiz e a porta de encerramento. app/ponto/services/geofence.py:258,420-462.
- **Peças 2 e 3 — divergência comum de VEZ.** O COBERTURA-BASE exige a cobertura antes de qualquer tela do supervisor no celular. A dispensa posterior alcança somente as telas de leitura. Os itens (4), (5), (8) e (9) introduzem gravação sem emendar expressamente essa dependência. app/docs/CORTES.md:3150,3624.
- A cobertura ainda consta como registrada na cópia. Basta Ronald esclarecer a dispensa para essas ações. A peça 1 segue independentemente. app/docs/BACKLOG.md:3088.

**b) LEIS-UI**

- Contadores, listas e ações devem compartilhar a mesma fonte. Botões aparecem somente quando podem agir. Ações acima de um segundo exigem feedback. app/docs/LEIS-UI.md:12-29,39-65.
- Validar pode usar a confirmação da casa, disponível nas duas cascas. Diálogo nativo é proibido. app/docs/LEIS-UI.md:87-93, app/templates/core/_dialogo.html:16-19.
- Preservar a volta ao Meu dia ou aos Postos, usando a autoridade existente de destino. app/templates/core/gestao_campo.html:15-16, app/docs/CORTES.md:1021.
- O mapa e os três botões pedidos são compatíveis com as leis de aparência. app/docs/LEIS-UI.md:203-228.

**c) Proibido**

- Peça 1 cabe sem migration, juiz novo ou versão do aplicativo. Os campos da batida e o juiz já existem. app/ponto/models.py:63-105, app/core/juizes.py:1230.
- Peça 2 cabe usando coordenadas existentes e `atualizar_posto`, que grava somente os campos recebidos. A trilha deve ser estrita, na mesma transação. app/colaboradores/models.py:265-271, app/colaboradores/services/estrutura.py:157-176, app/core/observ.py:94-110.
- Peça 3 cabe com os modelos existentes, modo próprio e recorte do supervisor. As portas da central permanecem fechadas à conta de campo. app/colaboradores/models.py:1181-1204, app/colaboradores/services/uniformes.py:38-43,60-105.
- Ambas as cascas já carregam o código de mapas. Leaflet também existe localmente. app/templates/base.html:88-89, app/templates/base_app.html:80-81, app/templates/ponto/bater_ponto_v2.html:6,138,237.
- Política de conteúdo efetivamente servida em produção e funcionamento no aparelho [nao verificado].

**d) Ordem das travas**

- Correta. O código já declara expressamente que Posto precede Colaborador. A ordem interna Colaborador → Disputa → Chamado → Pergunta continua válida. app/chamados/services/acoes_chamado.py:55-72, app/chamados/models.py:3264-3273.

**e) Encerramento GPS**

- Já coberto. A edição do posto dispara a reavaliação após o commit, pela porta existente de retratação, com trilha e recusas preservadas. A cura da peça 1 é suficiente em desenho. app/ponto/signals.py:331-346, app/ponto/services/geofence.py:420-462, app/chamados/reconciliador.py:562-602.

**f) VEZ, TETO e rito**

- Tetos e duas voltas conforme o aval fornecido. Merge e deploy no mesmo ato e comboio montado preservado. CLAUDE.md:269-281, .claude/skills/raias-e-pouso/SKILL.md:43-47.
- Observação: se houver alteração em `static/js` ou template base, o smoke de Ronald nas duas cascas antecede o pouso. .claude/skills/front-ui/SKILL.md:14-16.
- Posição real das vagas, SUPERVISOR-GRUDADO, c78, medidas de produção e registro local do aval novo [nao verificado].

## 01/01 23:24 · sessao 26d89968ef8f · ENTRADA-LOTE71-0101 · leitura · origem=Code

RESUMO: achado | proximo: IMPORT-TARDIO-PREMISSA-DO-TOPO, RED do import de topo em memória velha | onde: bin/import_tardio_contra_o_ar.py:64

A numeração do BACKLOG na tabela segue o anexo. Na cópia, as linhas estão uma posição antes, em `app/docs/BACKLOG.md:3018-3043`. Hash conferido pelo Git [nao verificado].

## Leitura dos instrumentos

- **3019 — DIETA.** Substituída e incorporada. As duas regras estão no wrapper e têm selo próprio. Medida anterior: 12/12, 20,5 mil caracteres por sed, pico de 142 mil, 173 sessões consumindo 695 MB. Pouso registrado em 13/12, 14:06. `bin/codex_pergunta.sh:970-971`, `bin/tests/test_codex_pergunta.sh:1456-1465`, `app/docs/RELATO.md:10271`.
- **3020 — MENOS-E-MAIS.** Item 1 pousado na validação do intervalo. Item 2 incorporado literalmente ao PRINCIPIO. Pouso conjunto registrado em 11/12, 18:56. `CLAUDE.md:179-184`, `app/docs/BACKLOG.md:3024`, `app/docs/RELATO.md:8945`.
- **3021 — ENTRADA.** Já contém caso de origem, estratificação, laço por classe, impacto, teto e revisão das obras vivas. Aplicação efetiva a todas elas [nao verificado]. `CLAUDE.md:46-49,222-233,255-291`.
- **3022 — CODEX-EFFORT.** Divergência ainda presente. Em 11/12, 18:35, foi pedido medium para sonda/censo. Hoje o wrapper envia high. Custo dessa diferença [nao medido]. Sonda mínima: comparar tempo e tokens da mesma pergunta nos dois esforços. Sem dano demonstrado, fecha a entrada independente. `bin/codex_pergunta.sh:1149,1159`, `app/docs/BACKLOG.md:3021`.
- **3023 — CANÁRIO.** Itens 1 e 3 tiveram medições em 12/12, às 01:21 e 09:38, com 39 e 195 chamadas, respectivamente, sem inválidas. Item 2, comparativo de até três voltas, resultado [nao verificado]. `app/docs/RELATO.md:9202,9287-9299`, `app/docs/BACKLOG.md:3022`.
- **3024 — UPDATE.** Rito permanente escrito. Registro de 26/12 informa 0.177.3 em uso e três selos restantes. Fumaça e reversão [nao verificado]. `app/docs/CORTES.md:1025`, `app/docs/RELATO.md:653`.
- **3028 — SELO-PERFORMANCE.** Pousado 13/12, 09:47. Erro anterior: 94 consultas contra 53. A fixture agora antecede o relógio congelado, com teste específico dessa propriedade. `app/core/tests/test_selo_performance.py:339-342,375-380`, `app/docs/BACKLOG.md:3027`.
- **3029 — SMOKE.** Pousado 13/12, 09:48. Antes, prazo de 30 ms e uma queda em 20.075 testes. Hoje o teste admite 5 segundos e verifica recolhimento da pane abaixo de 1 segundo. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:66-78,100-108`.
- **3035 — IMPORT.** Defeito vivo. Em 30/12, 10:40, 48/48 conferências verdes no c56u, embora a troca de arquivos quebrasse três memórias. O checador ignora imports de topo. Deve acusar essa classe. Um trem reprovado, exceção à moratória de ferramenta. `bin/import_tardio_contra_o_ar.py:15-18,64-81`, `app/docs/RELATO.md:30833-30836`, `app/docs/BACKLOG.md:3034,3445`.
- **3036 — MAPA.** A linha perdida em 30/12, 09:35, foi reposta. O selo continua ignorando `JUIZES['tela']`. Medida: uma linha perdida. Até autorização, regenerar e comparar byte a byte. Cruza PIRAMIDE pelo leitor `app/core/juizes.py`. ESMERIL reaberta exclusivamente para a receita de prova. Autoriza corrigir o selo de todas as famílias? `bin/tests/test_mapa_juizes.sh:26-43`, `app/core/juizes.py:756-773`, `app/docs/MAPA-JUIZES.md:174`, `app/docs/CORTES.md:5147-5162`.

Para esses instrumentos, pessoas/dias de 12/2026 e 01/2027 [nao medido]. Os caminhos citados operam sobre chamadas, arquivos e provas. A sonda correspondente é contar chamadas, falhas ou selos, conforme cada caso. Teto de zero voltas novas para entradas encerradas. `CLAUDE.md:259-283`.

## Produto

**3025 — INTERVALO.** Já faz. O mesmo juiz recusa o cadastro e alimenta a lista ao DP. Pouso em 13/12, 09:53. Saldo fechado em 01/01, 07:40, incluindo a fila de nove itens. Novo caso errado [nao verificado]. `app/escala/models.py:653-667,889-895`, `app/relatorios/pendencias.py:138-165`, `app/docs/BACKLOG.md:3024-3026`.

**3034 — SALDOS C60.** Complementos registrados, sem dano monetário próprio medido. `app/docs/BACKLOG.md:3033`.
- (1) O prazo vencido deixa de dar dono pelo juiz. A foto ainda imprime o prazo gravado. Exemplo de teste: 06/01/2027, 00:00, prazo 05/01; foto ainda diz "até 05/01". O corte manda a vencida ao DP pela manhã. PDF ainda tem coluna de 26 mm. Fechar entrada independente. `app/chamados/services/tarefa_do_dia.py:814-819`, `app/folha/portas_retencao.py:484-492`, `app/folha/views_retrato.py:502`, `app/docs/CORTES.md:4235-4239`.
- (2) Filtro de lado ainda seleciona a gaveta. Abrir nome em outra aba contorna o acionamento JavaScript. Caso em produção [nao medido]. Complemento da próxima intervenção na Folha/Resolver. `app/chamados/views_resolver.py:568`, `app/chamados/services/resolver.py:335`, `app/templates/folha/_gestao_lista.html:35`.
- (3) Parcial aprovada já deixa de virar falta. Consulta adicional e textos antigos permanecem. Medida da cura original em 30/12, 16:22: cinco pessoas, 887 minutos nas competências 10–12, nenhuma em 01. Medida das sobras [nao medido]. O texto de `app/ponto/views.py` cruza livro dos toques. `app/folha/export.py:132-146`, `app/relatorios/cartao_pela_celula.py:441-446`, `app/ponto/models.py:599`, `app/ponto/views.py:2873-2877`, `app/docs/CORTES.md:4210-4226`.

**3039 — GPS.** Continua registrado. Em 30/12, 08:46, 237 chamados vivos, quatro com todas as batidas dentro do posto atual. Chamado 40590: 29 de 29 dentro, deveria encerrar com trilha. A troca da pessoa ainda carece do evento. Cadastro antigo pode sobrescrever empresa, e o recálculo lê posto atual mesmo com posto efetivo na batida. Corrida de edição concorrente [nao verificado]. O estoque cabe em `reconciliar_geofence`. Cruza os leitores do juiz em `app/core/juizes.py:1230`, `app/api/views.py:2367` e `app/api/views_core.py:936`. `app/colaboradores/services/colaborador.py:169-178`, `app/ponto/services/geofence.py:433-451`, `app/ponto/signals.py:326-346`, `app/docs/CORTES.md:4074-4082,4156`. Teto próprio ainda por autorizar. Autoriza abrir GPS-REVE-NA-TROCA-DE-POSTO com a revisão e o estoque?

**3040 — QUADRO.** Corte de 30/12, 15:06, exige palavra individual. Registro sem prazo final. `app/docs/CORTES.md:4180-4182`.
- (1) Calendário móvel ainda corta: 30/12, tela 375 px, grade de 418 px. Cruza a gaveta da Resolver. Autoriza ajustar antes da abertura aos supervisores? `app/templates/chamados/partials/_resolver_pessoa.html:33-44`, `app/docs/BACKLOG.md:3593`.
- (2) Plano etapas 3 e 4 já no ar em 31/12, 10:15 e 10:18. 426 escalas, 204 com gente, 577 pessoas. Falta clique final. Teto original de uma volta cada cumprido conforme registro. `app/docs/BACKLOG.md:3040`, `app/escala/views.py:388-487`, `app/docs/CORTES.md:4201-4203`.
- (3) Cartões em lote conserva sua tela e job. Autoriza adequar a tela ao padrão? `app/templates/relatorios/espelho_lote.html:1-38`, `app/relatorios/models.py:81-145`.
- (4) Ausências ainda separadas. Cruza aparência nos templates de ausência. Autoriza unificar Absenteísmo, Atestados e Afastados? `app/templates/relatorios/index.html:170-200`, `app/docs/CORTES.md:4590`.
- (5) Relatórios ainda tem telas separadas. Espera validações da Resolver, Folha e Supervisores. Autoriza o desenho residual depois dessas validações? `app/templates/relatorios/index.html:150-210`, `app/docs/BACKLOG.md:3141`.
- (6) Regularização ainda expõe identificador de batida e lote. Espera POS-20 e CADEIA-DO-CONTRATO-20. Autoriza a adequação depois da cadeia? `app/templates/chamados/regularizacao_editar.html:46-75`, `app/docs/BACKLOG.md:1326`.
- (7) Tela do colaborador: quatro defeitos no smoke de 22/12, 23:34. Uma volta, depois da TELA-DO-COLAB-NAVEGADOR-V2 nos arquivos comuns. Autoriza a volta visual? `app/docs/BACKLOG.md:2747`. Cruzamento de leitura com PILULA em `app/static/css/hasner-ponto.css`, pelas duas cascas.
- (8) Lista de emojis pronta em 31/12, 10:57: 57 telas, 285 pontos, 71 arquivos. A troca acontece por tela, quando autorizada. Postos e ficha já têm destino na PILULA. `app/docs/BACKLOG.md:3047`, `app/docs/CORTES.md:4180,5122,5129`.

**3043 — ATESTADO.** Backend já oferece anexo pelo chamado visível e possui porta de upload. Botão do aplicativo nativo [nao verificado]. Medida específica [nao medido]. Registro sem construir até novo aval. Cruza livro dos toques e ESMERIL-V2 se mudar `app/api/views.py`. Autoriza oferecer diretamente o anexo quando se espera documento? `app/api/views.py:1045-1065,1155,3076-3133`, `app/docs/CORTES.md:4241`.

**3044 — ESCALA REPETIDA.** Wizard ainda salva sem aviso de duplicidade. Em 30/12, 15:07, 19 grupos, 41 escalas, 213 pessoas. Igualdade integral [nao verificado]. Cabe em aviso simples. Autoriza esse aviso após medir igualdade integral? `app/escala/views_wizard.py:124-160`, `app/escala/services/cadastro_tipo.py:392-423`, `app/docs/CORTES.md:4197`.

## Sondas mínimas, somente leitura

Para cada empresa `e` e competência `(m,a)=(12,2026),(1,2027)`, obter `i,f=janela_competencia(e,m,a)`. Contar no conjunto `P` de pares distintos pessoa/data `len({p[0] for p in P}),len(P)`. `app/folha/export.py:51-55`. Todas as contagens abaixo [nao medido].

- **3025:** `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),trabalha=True,escala_geradora__isnull=False)`. Para cada célula, consultar `escala_geradora.tipo_escala.violacoes_intervalo_piso_legal()` e selecionar o piso violado no dia da semana. Exposição à validação. `app/escala/models.py:889-895,1978-1996`.
- **3034(1):** `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).values_list('linhas',flat=True)`. Selecionar `(l['colab'],r['data'])` em `l['tarefas_retencao']` quando `r['acao']['prazo_documento']` antecede hoje e `tarefa_do_dia(colab,data,agora)` já não publica esse prazo. `app/folha/models.py:451-464`, `app/chamados/services/tarefa_do_dia.py:1317-1328`.
- **3034(2):** `PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f))`. Selecionar pares com `pergunta_viva(p,agora=agora)` e `chamados_por_lado(agora).get(chamado_que_lista(p))=='cobrar'`. Provar omissão na gaveta pelo navegador. `app/chamados/models.py:3051-3077`, `app/chamados/juizes.py:963`, `app/chamados/services/resolver.py:42-56`.
- **3034(3):** `Ausencia.objects.filter(colaborador__empresa=e,status='aprovada',tipo__in=('atraso','saida_antecipada'),data__lte=f)`. Expandir `datas_no_periodo(aus,i,f)`, selecionar `parcial_sem_falta(aus,d,e)`. A frequência da consulta adicional requer medição da tela. `app/ponto/models.py:775-790,840`, `app/folha/export.py:67-73,144-146`.
- **3039:** `ChamadoColaborador.objects.filter(colaborador__empresa=e,subcategoria='gps_fora_geofence',status_local__in=VIVOS)`. Usar `reavaliar_chamados_geofence(qs,aplicar=False)` e recuperar os `batida_id` por `ocorrencias_do_chamado`. Contar pares de `Batida.colaborador_id` e data local de `timestamp` dentro da janela. Separadamente, `HistoricoVinculo.objects.filter(colaborador__empresa=e,tipo='posto',data__range=(i,f)).values_list('colaborador_id','data').distinct()`. A corrida de edição exige reprodução concorrente. `app/chamados/models.py:52-81`, `app/ponto/models.py:28-29,94-105`, `app/colaboradores/models.py:550-589`.
- **3043:** `Ausencia.objects.filter(colaborador__empresa=e,data__lte=f,status='aguardando_documento').filter(Q(documento='')|Q(documento__isnull=True))`. Excluir as ausências cujos IDs aparecem em `chamados_visiveis_colab(c).filter(modulo_origem='ausencia_colab')`, pelo `contexto_json['ausencia_id']`. Expandir `dias_da_ausencia(tipo,data,data_fim,i,f)`. Mede falta de oferta no servidor. `app/ponto/models.py:771-815,835-838`, `app/ponto/turnos.py:3056-3070`, `app/chamados/services/janela_colab.py:56-76`.
- **3044:** Agrupar `TipoEscala` por todos os campos concretos, excluindo `id,codigo,descricao,template_nome,apelido`, mais `blocos_ciclo.values_list('dia_ciclo','hora_inicio','hora_fim').order_by('dia_ciclo','hora_inicio','hora_fim')`. Selecionar IDs de grupos com mais de uma escala. Para todos os pares pessoa/data da janela, contar os de `vinculos_dos_dias(pares)` cujo `tipo_escala_id` integra esses grupos. `app/escala/models.py:103-268,1130-1136,1801-1823`, `app/escala/alimentacao.py:352-360`.
- **3040:** A contagem de usuários afetados por aparência ou quebra de layout [nao verificado]. Sonda mínima de navegador a 375, 1366 e 1920 px, pelos casos e portas citados. Teto novo [nao verificado]. Nenhum dos ajustes de tela autoriza gravação de escala, vínculo, competência exportada ou migration. `CLAUDE.md:193-196`.

## Fecho

| BACKLOG do anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 3019 | DIETA a/b | JA FAZ | Wrapper e selo vigentes | `bin/codex_pergunta.sh:970` |
| 3020 | 1 | JA FAZ | Validação e lista ao DP | `app/docs/BACKLOG.md:3024` |
| 3020 | 2 | JA FAZ | Princípio incorporado | `CLAUDE.md:179` |
| 3021 | ENTRADA, inclusive 6 | JA FAZ | Perguntas e revisão escritas | `CLAUDE.md:255-291` |
| 3022 | Effort | FECHAR | Divergência sem dano medido | `bin/codex_pergunta.sh:1159` |
| 3023 | 1 | JA FAZ | Sonda medida | `app/docs/RELATO.md:9202` |
| 3023 | 2 | FECHAR | Comparativo sem resultado comprovado | `app/docs/BACKLOG.md:3022` |
| 3023 | 3 | JA FAZ | Conferente medido | `app/docs/RELATO.md:9299` |
| 3024 | Update | JA FAZ | Versão em uso, saldo de rito | `app/docs/RELATO.md:653` |
| 3025 | Intervalo | JA FAZ | Guarda pousada | `app/escala/models.py:653` |
| 3028 | Performance | JA FAZ | Relógio controlado | `app/core/tests/test_selo_performance.py:375` |
| 3029 | Smoke | JA FAZ | Prazo corrigido | `app/core/tests/test_smoke_feriado_chromium_encerramento.py:66` |
| 3034 | 1 | FECHAR | Vencimento já destinado ao DP pela manhã | `app/docs/CORTES.md:4237` |
| 3034 | 2 | FECHAR | Complemento futuro, dano não medido | `app/docs/BACKLOG.md:3033` |
| 3034 | 3 | FATIA DE livro dos toques | Texto em arquivo comum, demais sobras registradas | `app/ponto/views.py:2873` |
| 3035 | Import | OBRA | Selo cego reprovou um trem | `bin/import_tardio_contra_o_ar.py:64` |
| 3036 | Mapa | ESPERA PALAVRA | ESMERIL liberada somente para receita | `app/docs/CORTES.md:5147` |
| 3039 | GPS | ESPERA PALAVRA | Revisão automática separada e registrada | `app/docs/CORTES.md:4156` |
| 3040 | 1 Calendário | ESPERA PALAVRA | Corte exige autorização individual | `app/docs/CORTES.md:4180` |
| 3040 | 2 Plano | JA FAZ | Dois passos no ar | `app/docs/BACKLOG.md:3040` |
| 3040 | 3 Cartões | ESPERA PALAVRA | Tela registrada | `app/docs/BACKLOG.md:3045` |
| 3040 | 4 Ausências | ESPERA PALAVRA | Unificação registrada | `app/docs/CORTES.md:4590` |
| 3040 | 5 Relatórios | ESPERA PALAVRA | Espera três validações | `app/docs/BACKLOG.md:3141` |
| 3040 | 6 Regularizar | ESPERA PALAVRA | Espera cadeia e aval | `app/docs/BACKLOG.md:1326` |
| 3040 | 7 Colaborador | ESPERA PALAVRA | Quatro defeitos, autorização pendente | `app/docs/BACKLOG.md:2747` |
| 3040 | 8 Emojis | JA FAZ | Lista entregue, cura por tela autorizada | `app/docs/BACKLOG.md:3047` |
| 3043 | Anexo | ESPERA PALAVRA | Registro expresso sem construir | `app/docs/CORTES.md:4241` |
| 3044 | Escala repetida | ESPERA PALAVRA | Medir igualdade integral primeiro | `app/docs/CORTES.md:4197` |

## Pedido do construtor — IMPORT-TARDIO-PREMISSA-DO-TOPO

**CASO-DE-ORIGEM** — 30/12/2026, c56u, 10:40, 48 conferências verdes apesar da incompatibilidade entre disco e memória. Detectar a classe que deixou escapar. `app/docs/RELATO.md:30833-30836`.
**ARQUIVOS** — `bin/import_tardio_contra_o_ar.py`, `bin/tests/test_import_tardio_contra_o_ar.sh`.
**decisoes** — Corrigir a análise e a premissa de import de topo alcançado por carregamento tardio. Preservar o caso histórico. Pouso próprio pela L-105. `app/docs/LEIS.md:133-135`.
**RED** — Em cópia, módulo novo carregado tarde importa no topo símbolo ausente do módulo já carregado. Exigir vermelho. Hoje `_tardios()` só coleta imports internos a funções. `bin/import_tardio_contra_o_ar.py:64-81`.
**leitores** — Selo de host e montagem de comboio. `bin/tests/test_import_tardio_contra_o_ar.sh:23-44`, `app/docs/CORTES.md:4123`.
**escritores** — Checador emite diagnóstico e código de retorno. `bin/import_tardio_contra_o_ar.py:215-222`.
**perguntas de lei (número)** — Zero novas. L-005, L-105, L-107, L-123. `app/docs/LEIS.md:63,133-146`.
**PROIBIDO** — Alterar produto, deploy, regra de pouso, lista de exceções, motor, competência, escala, vínculo ou migration. [nao verificado]
**TETO** — Uma volta proposta. RED, mutantes e verificador antes do pouso. Se exceder, aplicar ENTRADA-DE-OBRA (5). `CLAUDE.md:277-283`. [nao verificado]

## 01/01 23:22 · sessao b6fca3b61ee1 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: quatro pontos de interpolação relatados [nao verificado] | proximo: revisar o escape contextual e os testes de segurança | onde: app/templates/ponto/fila_justificativas.html:68 [nao verificado]

- **A.** Verificar a codificação do parâmetro `status` antes de inseri-lo em JavaScript. [nao verificado]
- **B.** Verificar o tratamento de nomes nas três telas indicadas e substituir inserções de texto em `innerHTML` por `textContent`, quando aplicável. [nao verificado]
- Para valores estruturados em JavaScript, considerar `json_script`. [nao verificado]

A leitura do repositório não foi realizada. Permissões, entradas de dados, ocorrências adicionais, testes existentes e critérios de ENTRADA-DE-OBRA permanecem [nao verificado]. [nao verificado]

## 01/01 23:22 · sessao 21cabbc91b0a · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: aval define os quatro casos e o ato de validar; censo do código e MEDIR pendentes | proximo: conferir a cópia | onde: [nao verificado]

O anexo contém os requisitos da peça, mas não contém os resultados numéricos da sonda MEDIR. [nao verificado]

Não é possível confirmar consultas, índices, testes, precisão dos campos ou contagem de chamados somente pelo anexo. [nao verificado] [nao verificado]

## 01/01 23:21 · sessao af0d77daeb59 · O280 · verificador · origem=Code

TRIAGEM: bloqueia 11 | onde: app/ponto/calculador/fechamento.py:62

**O280 — 11a, triagem por leitura.** C = `app/ponto/calculador`, T = `app/ponto/tests`. Os D-1 a D-13 seguem a identificação do anexo x_1_leitura.md. Seu literal integral [nao verificado].

**Consulta comum:** contar colaboradores distintos por competência, usando o universo de `app/ponto/services/fechamento.py:511-572`. Para casos derivados, carregar somente os campos abaixo e aplicar os juízes existentes em `C/cadastro.py:27` e `C/dia_e_pares.py:75`.

- Cadastro: `EscalaColaborador(colaborador_id, tipo_escala_id, data_inicio, data_fim, ativa, posto_id)`, `CelulaDia(data, trabalha, dna, escala_geradora_id)` — `app/escala/models.py:1130,1975`.
- Batidas e decisões: `Batida(colaborador_id, timestamp, tipo, is_intervalo)` e `DecisaoHE(colaborador_id, data, estado, origem, revogada_em)`, pelo predicado de `C/dia_e_pares.py:94` — `app/ponto/models.py:25,1359,1389`.
- Convenção, carga e feriado: `AplicacaoConvencao(empresa_id, praca_id, sindicato_id, ativo)`, `CargaSemanal(inicio, fim, minutos_semana, repousos_semana, posto_id, ativo)` e `Feriado(data, abrangencia, uf, municipio)` — `app/core/models.py:8,122,190`.

| Nº | Conferência e obrigação | Produção e consulta mínima | Destino e troca (produto/teste) | [nao verificado]
|---|---|---|---|
| 1 | **Confirma.** Corte 1 vira 2 e fevereiro retorna 02/01–01/02. D-1, caso de origem expressamente aprovado na 11a. `app/ponto/janelas.py:27,62` | [nao verificado]. Contar colaboradores com `empresa__dia_inicio_competencia=1`. O formulário atual limita a 2. `app/colaboradores/models.py:46`; `app/colaboradores/views.py:601` | **CURA AGORA.** Admitir corte 1 por parâmetro explícito no juiz das janelas, usado pelo motor novo, inclusive na classificação da folga. Fevereiro deve retornar 01–28/02. Retirar a injeção de janela do teste mensal civil. **11/1**, estimativa. `C/fechamento.py:119`; `C/dia_e_pares.py:111`; `T/test_o280_fechamento.py:51` |
| 2 | **Confirma.** Em fevereiro civil, corte 21, a competência que começou em 21/01 pode ficar incompleta na carga. D-1/D-3, alimentação da fatia 2. A dúvida fica explícita. `C/dia_e_pares.py:111`; `C/he_diaria.py:100` | [nao verificado]. O uso de janela injetada não é dado de cadastro. Para a borda real, contar pessoas com folga trabalhada cuja competência oficial não esteja inteiramente carregada. | **CASO ESCRITO — 11b.** Folga autorizada de 240 minutos na borda, com escala certa na competência oficial, responde 240 de folga trabalhada. A carga deve alcançar a competência necessária ao juiz. `C/he_diaria.py:102-111` |
| 3 | **Confirma.** 480+4×528−2.520=72; `_retidos(-48)` retira indevidamente 480. D-4 e segundo achado do adendo da 11a. `C/he_diaria.py:62-67,99`; `C/ajustes_semanais.py:95` | [nao verificado]. Contar pessoas com feriado previsto em dobra, decisão negativa, trabalho inferior ao previsto e excedente semanal positivo. | **CURA AGORA.** Trocar `not sobra(minutos)` por `sobra(minutos) <= 0` em `_retidos`; acrescentar −48 ao teste já existente. **0/0**. `T/test_o280_fechamento.py:132` |
| 4 | **Confirma.** 420×8/7+60+4×525−2.520=120. A indenização e a espera ocupam 05–06; a união desconta apenas 60 e deixa outros 60 para a semana. D-4, adendo da 11a. `C/he_diaria.py:164`; `C/noturno.py:101`; `C/ajustes_semanais.py:36` | [nao verificado]. Contar pessoas com jornada noturna sem prorrogação, pausa indenizada e HE pendente que se sobreponham, com excedente semanal. `app/core/models.py:75`; `app/escala/models.py:164` | **CURA AGORA.** Antes de reservar os minutos sem aval, excluir de `livres` os trechos de `_pausa(livres,intra.indenizado,janela)`. Os outros 60 físicos passam a ocupar trecho distinto. Plantar a semana descrita. **0/4**, estimativa. `C/he_diaria.py:163-164` |
| 5 | **Confirma com precisão.** HE100 tem valor indeterminado, mas espera zero; os 60 pendentes foram atribuídos à classe errada. D-2, 11a. O degrau já foi consumido pelos 120 declarados. `C/he_diaria.py:150-164`; `C/fechamento.py:62` | [nao verificado]. Contar CCT com extra declarada, cota HE50 consumida e excesso pendente além de 120. `app/escala/models.py:139-147`; `app/colaboradores/models.py:151` | **CURA AGORA.** Publicar a espera de HE100 por jornada, calculada após o degrau remanescente; somá-la em `Noturno` e repartir a espera em `_dia`. Reutilizar o teste de HE pendente. **2/3**, estimativa. |
| 6 | **Confirma.** 5×528−2.520=120; a classe convencional é `None`, mas HE50 recebe 120 conhecidos e HE100 responde zero. D-2, 11a. `C/ajustes_semanais.py:96-114`; `C/fechamento.py:85-89` | [nao verificado]. Contar CCT com `s.autorizada>0` e `s.classe is None`, pela semana julgada. | **CURA AGORA.** Quando houver excedente sem classe, deixar HE50, HE100 e seus subconjuntos noturnos indeterminados, sem subtotal atribuído; conservar os 120 na semana. A definição da classe exige resposta do dono, pois `app/docs/CORTES.md:4995-5001` não a determina. **2/3**, estimativa. |
| 7 | **Confirma.** 2.640−2.520=120 pendentes; a falha da consulta vira decisão ausente na HE semanal e no reflexo. D-2, vedação expressa do aval, item (2). `C/dia_e_pares.py:99`; `C/noturno.py:115`; `C/fechamento.py:39,84` | [nao verificado]. Falha transitória da consulta não consta de `DecisaoHE`. Sem consulta de cadastro capaz de contar sua ocorrência histórica. | **CURA AGORA.** Transportar a falha em `TrabalhoSemana`, registrar sua causa nos trechos semanais pendentes e aproveitar a causa diária no reflexo. Estender o teste dos três estados. **2/3**, estimativa. `T/test_o280_fechamento.py:155` |
| 8 | **Confirma a soma vazia**, mas há distinção de vigências. Sem vínculo durante o emprego existe dia lavrado em dúvida; sem nenhum dia dentro das datas de emprego, não há previsto exigível. `C/lavratura_dia.py:46`; `C/fechamento.py:43,101,110` | [nao verificado]. Contar separadamente `data_admissao>fim` ou `data_demissao<inicio` e pessoas empregadas sem vínculo julgado. `app/colaboradores/models.py:326-327` | **CASO ESCRITO — 11b/12a.** Pessoa fora do período de emprego, sem batidas, tem zero movimento e nenhuma exigência. Pessoa empregada sem vínculo tem dúvida de cadastro; o universo e a causa devem distinguir os dois casos. |
| 9 | **Confirma.** Saída órfã não forma par; a soma dá zero, apesar da dúvida registrada pelo juiz. D-8/D-2, 11a. `C/dia_e_pares.py:49`; `C/fechamento.py:53-57` | [nao verificado]. Contar pessoas com `saida orfa` em dia sem vínculo, mas com vínculo em outro dia da competência. | **CURA AGORA.** Considerar também `saida orfa` e marca sem par na determinação de trabalho indeterminado do órfão. Estender o RED de hora sem vínculo. **0/2**, estimativa. `T/test_o280_fechamento.py:115` |
| 10 | **Confirma.** A folga de 240 é retirada de trabalhado e depois sua rubrica própria é zerada pela isenção. D-9, 11a. `C/fechamento.py:66-73` | [nao verificado]. Contar `isento_ponto=True` com folga trabalhada autorizada. `app/colaboradores/models.py:296` | **CURA AGORA.** Restringir `propria` aos não isentos. Preservar trabalho efetivo e zerar os eventos de ponto do isento. Acrescentar o isento ao teste de folga. **0/1**, estimativa. `T/test_o280_fechamento.py:138` |
| 11 | **Confirma.** Semana de horista indeterminada devolve `horista=None` sem a causa que faria `_semana` transportar a rubrica. D-2, 11a. `C/ajustes_semanais.py:143-154`; `C/fechamento.py:93` | O anexo x_6 registra 11 horistas em 13 vínculos, todos intermitentes. Quantos têm semana indeterminada [nao verificado]. Contar `tipo_ciclo` ou `tipo_base='intermitente'` com descanso indeterminado. `C/regras.py:386` | **CURA AGORA.** Emitir causa específica quando houver horista e descanso indeterminado. Acrescentar prova mensal de que a rubrica permanece em dúvida. **1/2**, estimativa. |
| 12 | **Confirma.** No ciclo com turno aberto, cotas vazias mais espera nula dão `ha=False`, logo reflexo zero. D-2/D-10, 11a. `C/noturno.py:70`; `C/fechamento.py:81-83` | [nao verificado]. Contar ciclos 12x36/24x48 com HE indeterminada. `app/escala/models.py:461` | **CURA AGORA.** Considerar HE50/100 indeterminada no predicado `ha` da cíclica. Preservar reflexo zero para SDF, cuja parcela fixa já o contém. **0/2**, estimativa. `app/docs/CORTES.md:5000` |
| 13 | **Confirma por leitura.** O selo não recolhe o apelido de atribuição anotada. D-13, 11a. `T/test_s5b_porta_unica.py:94,706` | Sem consulta de pessoas possível. É guarda estrutural. Execução do mutante [nao verificado]. | **CURA AGORA.** Incluir `ast.AnnAssign` e seu alvo na coleta, com mutante correspondente. **0/0 no teto**, pela exclusão expressa do selo no aval, emenda. |
| 14 | **Confirma.** A lista mensal não contém HE total. A1/A5; contrato mensal e diário da 11b. `C/fechamento.py:29-31` | A ausência é estrutural para toda resposta candidata. Quantidade de pessoas [nao verificado]. | **CASO ESCRITO — 11b.** Dia com 120 HE50 e 60 HE100 responde HE total de 180. Mês e ajuste conservam essa soma e sua indeterminação quando faltar resposta. |

**1. Teto.** As curas somam aproximadamente **18 linhas de produto e 21 de teste**, contra as 13 e 1 restantes. Com x_5, o teto necessário estimado é **210/220**, dentro da margem de 15% do aval (anexo x_3, item TETO). Os 205/200 originais não comportam todas as curas. O numstat exato [nao verificado]. [nao verificado]

**2. Números errados publicados como certos.** Prioridade aos pontos **1, 3, 4, 6, 9, 10, 11 e 12**. O 5 publica quantidade de espera na rubrica errada; o 7 publica estado incorreto; o 13 dá proteção estrutural incompleta. `C/fechamento.py:39-110`; `C/he_diaria.py:67,164`; `T/test_s5b_porta_unica.py:706`.

**3. Comboio.** O ponto 3 nasce em `_retidos`, acrescentado pela 11a. O ponto 4 alcança a conta semanal da 9a e seu reflexo na 9b: o minuto pendente já podia reaparecer antes da 11a. **Segura a 11a e a peça 9a/9b se a árvore que sobe contiver o defeito**. A fatia 7 isolada pode seguir. A ausência de pagamento atual não dispensa a prova pela regra. `app/docs/CORTES.md:3932-3933,5001,5010`; `C/ajustes_semanais.py:36,95,139`. A composição efetiva do comboio e seu pouso [nao verificado].

Leitura somente. Nenhum arquivo alterado, banco consultado ou teste executado. Hash Git e presença efetiva dos casos em produção [nao verificado]. [nao verificado]

## 01/01 23:21 · sessao 60eae959c2e3 · - · - · origem=Ronald (tmux)

- 3040/1 — **ESPERA PALAVRA**. Calendário ainda usa 418 px de grade para tela de 375 px. Defeito registrado em 30/12, população afetada [nao medido]. `app/templates/chamados/partials/_resolver_pessoa.html:33-44`, `app/docs/BACKLOG.md:3593`, `app/docs/CORTES.md:4180`.
- 3040/2 — **JA FAZ**. Ambos os passos no ar em 31/12, às 10:15 e 10:18, com 426 escalas e 577 pessoas. `app/docs/BACKLOG.md:3040`, `app/escala/views.py:388-487`.
- 3040/3–7 — **ESPERA PALAVRA**, conforme a ordem e condições do corte `app/docs/CORTES.md:4180`. Evidências atuais de telas separadas ou antigas em `app/templates/relatorios/index.html:133-210`, `app/templates/chamados/regularizacao_editar.html:46-75`, `app/docs/BACKLOG.md:1326,2747,3141`.
- 3040/8 — **JA FAZ** o registro dos emojis, 57 telas, 285 pontos, 71 arquivos, 31/12 às 10:57. A cura espera autorização por tela. `app/docs/BACKLOG.md:3047`, `app/docs/CORTES.md:4180`.
- 3043 — **ESPERA PALAVRA**. Backend oferece anexo em chamado visível de `ausencia_colab`, mas o botão nativo [nao verificado]. `app/api/views.py:1045-1065,1155,3076-3133`, `app/docs/CORTES.md:4241`.
- 3044 — **ESPERA PALAVRA**. Medida de 30/12 às 15:07: 19 grupos, 41 escalas, 213 pessoas. Igualdade integral [nao verificado]. Wizard ainda grava e confirma sem aviso de duplicidade. `app/escala/views_wizard.py:124-160`, `app/escala/services/cadastro_tipo.py:392-423`, `app/docs/CORTES.md:4197`.

Consultas e cruzamentos detalhados enviados ao agente principal. Nenhuma gravação realizada.

## 01/01 23:21 · sessao 9c11c16107c7 · - · - · origem=Ronald (tmux)

3025, 3028 e 3029 **JA FAZ**. Os três pousos de 13/12 estão registrados em `app/docs/BACKLOG.md:3024-3028` e confirmados pelos caminhos de código enviados.

3034, itens 1–3, **FECHAR como obras independentes**, preservando os complementos previstos em `app/docs/BACKLOG.md:3033`. Impacto próprio dos saldos [nao medido]. O item 3 compartilha `app/ponto/views.py` com o livro dos toques.

As quatro sondas de leitura, referências dos modelos, cortes e endereços atualizados foram transmitidos ao agente principal. Nenhuma consulta a produção ou teste executado. [nao verificado]

## 01/01 23:21 · sessao 77e79b589fb8 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/chamados/views_cobrar.py:467

Diff entregue na cópia, sem commit. Conferência estática concluída. Certificação dos testes [nao verificado]. [nao verificado]

### Decisões e mutantes

| Decisão | Cura e RED | Defeito a plantar |
|---|---|---|
| S-1 | Prévia e envio usam o supervisor da aba, inclusive Todos e valor torto. `views_cobrar.py:467`, `:504`, `test_supervisor_grudado.py:154`. | Trocar a chamada recortada por `f = fila_validar_classificada()`. No envio, retirar `pessoas=corte[1] if corte else None`. |
| S-2 | A Resolver relê o supervisor do envelope e recusa envelopes antigos. `views_resolver.py:404`, `test_resolver_validacao_lote.py:94`, `:101`. | Retirar o bloco que filtra `selecionados` por `permitidos`. Separadamente, trocar a leitura obrigatória por `consulta.get('supervisor_id', [''])[0]`, retirando a recusa 403. |
| S-3 | O escritor aplica o recorte na releitura sob trava. `services/validacao.py:1351`, `test_resolver_validacao_lote.py:217`. | Retirar `if pessoas is not None:` e `qs = qs.filter(disputa__colaborador_id__in=pessoas)`. O RED deve acusar a validação da pessoa transferida. |
| S-4 | Posto atual divergente da lavra aciona a leitura viva. `services/resolver_lavrado.py:142`, `test_supervisor_grudado.py:168`. | Retirar o bloco iniciado por `if entradas.get('supervisor_id') and universo is None:`. |
| S-5 | `colab` abre a pessoa de B mantendo A na sessão. `views.py:859`, `:866`, `test_supervisor_grudado.py:43`. | Retirar `'colab'` da tupla de links externos. Separadamente, restaurar `f_colab=request.GET.get('colab_id', '')`. |
| S-6 | Arquivados aplica o recorte da Central. `views_arquivar.py:184`, `test_f9_busca_historico.py:53`. | Trocar `montar_qs_filtrado(f_supervisor=request.GET.get('supervisor_id', ''), leve=True)` por `montar_qs_filtrado(leve=True)`. |

**Mutantes adicionais de S-1**

- Retirar `+ supervisorDaCentral()` do botão, em `templates/chamados/painel_gestao.html:17`.
- Apagar o campo oculto `supervisor_id`, em `templates/chamados/partials/_lote_preview.html:22`.
- Retirar `&& !e.detail.elt.closest('[data-lote-previa]')`, em `templates/chamados/painel_gestao.html:309`.

Morte esperada pelos testes em `test_supervisor_grudado.py:154` e `test_fila_validar_lote.py:425` [nao verificado]. [nao verificado]

### Teto

Contagem medida por `git diff --numstat`, primeira coluna, excluindo `app/docs`.

| Base | Produto | Teste | [nao verificado]
|---|---:|---:|
| `ccaf98ae1a` | 43 | 80 |
| `fd1b01ccfc` | **150/150** | **260/260** |

A contagem acumulada cabe integralmente no teto devido às reescritas das linhas da peça anterior.

**LEI-AKITA**: origem=app/chamados/views_cobrar.py:467, testemunha=app/colaboradores/services/estrutura.py:260, RED=app/chamados/tests/test_supervisor_grudado.py:154, quem-mais-le=app/core/views_ia.py:200, juizes novos=0, padrao=Single Source of Truth.

**O que não coube:** nenhum dos cinco pontos. Uniformes e fio aberto seguem fora pelo escopo do brief.

**Perguntas de lei:** 0.

RED executado na BASE, morte dos mutantes, suíte e navegador aguardam certificação pela sessão [nao verificado]. [nao verificado]

## 01/01 23:20 · sessao 00b672abc794 · - · - · origem=Ronald (tmux)

- **3019, DIETA (real 3018): JA FAZ.** Cabeçalho vigente em `bin/codex_pergunta.sh:970-971`, selos `bin/tests/test_codex_pergunta.sh:1456-1465`. Antes, 20,5k caracteres/sed, pico 142k, 695M em 173 sessões (`app/docs/BACKLOG.md:3018`). Registro pouso 13/12 14:06 `app/docs/RELATO.md:10271`.
- **3020, MENOS-E-MAIS (real 3019): JA FAZ.** Item 2 incorporado em `CLAUDE.md:179-184`. Item 1 pousou (`app/docs/BACKLOG.md:3024`). Registro pouso conjunto 11/12 18:56 `app/docs/RELATO.md:8945`.
- **3021, ENTRADA (real 3020): JA FAZ.** Todos os textos vivem em `CLAUDE.md:46-49,222-233,250-291`. Aplicação a todas as obras [nao verificado].
- **3022, CODEX-EFFORT (real 3021): FECHAR ou ESPERA PALAVRA.** Aval de 11/12 18:35: sonda/censo medium, demais high. Hoje ambos os ramos enviam high (`bin/codex_pergunta.sh:1149,1159`). Dano [nao medido]. Sem vaga própria. Moratória restringe obras novas (`app/docs/BACKLOG.md:3445`), não comprova suspensão literal desta antiga. Se retomada, rito pétreo antigo (`CLAUDE.md:348-352`), uma volta.
- **3023, CANÁRIO (real 3022): FECHAR a entrada independente.** Itens 1 e 3 medidos em 12/12: 39 e 195 chamadas, zero inválidas (`app/docs/RELATO.md:9202,9287-9299`). Item 2 isolado, até três voltas, execução [nao verificado] (`app/docs/BACKLOG.md:3022`).
- **3024, UPDATE (real 3023): JA FAZ, saldo de rito.** `app/docs/CORTES.md:1025` registra rito permanente. Dois selos e três chamadas; 26/12 19:23 registro de 0.177.3 já usado, faltam três selos (`app/docs/RELATO.md:653`). Reversão e fumaça [nao verificado].
- **3035, IMPORT-TARDIO (real 3034): OBRA.** Em 30/12, um trem reprovado. O selo ignora import de topo (`bin/import_tardio_contra_o_ar.py:15-18,64-81,168-173`). Registro 10:44: três memórias quebravam, nenhuma após cura daquele trem; 48/48 conferências ficaram verdes no trem velho (`app/docs/RELATO.md:30833,30836`). Exceção à moratória por bug que trava pouso (`app/docs/BACKLOG.md:3445`). Contrato único, `bin/import_tardio_contra_o_ar.py` e `bin/tests/test_import_tardio_contra_o_ar.sh`, RED reproduz módulo novo importado tarde com símbolo ausente no módulo antigo em memória. Exigir vermelho, mantendo caso histórico. Leitores selo e montagem (`CLAUDE.md:151`, `app/docs/CORTES.md:4123`), escritores somente stdout/rc. L-107 (`app/docs/LEIS.md:135`), uma volta proposta, pouso próprio (`.claude/skills/raias-e-pouso/SKILL.md:48-49`). Nenhuma alteração em produto.
- **3036, SELO-MAPA (real 3035): ESPERA PALAVRA.** Linha reposta (`app/docs/MAPA-JUIZES.md:174`), selo continua cego à atribuição `JUIZES['tela']` (`bin/tests/test_mapa_juizes.sh:26-43`, `app/core/juizes.py:756-773`). Uma linha perdida em 30/12, 15:09 registro (`app/docs/RELATO.md:31035`). Regenerar e comparar até liberação. ESMERIL reaberta exclusivamente para receita da prova (`app/docs/CORTES.md:5147,5157-5162`). Pergunta: libera a correção do selo para todas as famílias?

Instrumentos não têm consulta ORM de pessoas/dias. Impacto indireto [nao medido], sonda de chamada, selo ou trem conforme cada instrumento.

## 01/01 23:15 · sessao f55623b40c89 · O280 · verificador · origem=Code

TRIAGEM: segue | onde: app/ponto/calculador/ajustes_semanais.py:141

**1. A leitura da lei se sustenta.**

- Extra diária comum em relógio, conforme `app/docs/CORTES.md:4638` e `app/ponto/calculador/he_diaria.py:120-129`.
- Extra semanal em minutos legais, conforme `app/docs/CORTES.md:4997`.
- Reflexo de um sexto do total semanal, conforme `app/docs/CORTES.md:4989` e `app/docs/LEIS.md:912`.
- A soma nas unidades pagas decorre da leitura conjunta dessas regras. A citação literal de D-5 e D-9 no contrato está [nao verificado].

**2. Mensalista: conta certa.**

- Trabalho legal: 2.580 + 180/7 = 2.605,714286. Extra semanal: 2.605,714286 − 2.520 − 68,571429 = 17,142857. (`ajustes_semanais.py:27-40,86-105`)
- Base: 60 + 17,142857 = **77,142857**. Reflexo: base ÷ 6 = **12,857143**. (`ajustes_semanais.py:118-156`)

**3. Os dois casos estão escritos com gabarito.** (`x_4_casos.md:26-27`)

- A cura do horista produz (2.468,571429 − 68,571429)/6 = **400**, preservando a base do mensalista, conforme o patch fornecido (`x_6_cura_ensaiada_na_11a.patch:12-17,35`). Execução do ensaio [nao verificado].

**4. Nenhum bloqueio restante comprovado nesta triagem.**

- O único chamador fora dos testes publica o resultado no comando de comparação (`app/ponto/management/commands/diff_calculador.py:114-117`). O PRINCIPIO admite encaminhar esse saldo à bateria (`CLAUDE.md:166-174,269-271`).
- O horista tem cura prevista antes da fatia 13 e zero casos informados na sonda (`x_4_casos.md:22-27`). Incidência histórica [nao verificado].

## 01/01 23:14 · sessao 33d0fe4c07a9 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: leitura final | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:96

**Conferências**

1. Os três arquivos coincidem integralmente com os hashes de retorno do anexo x_2. Cor restaurada em `_calendario_grade.html:110` e `espelho.html:206`. Teste da cor retirado de `test_chip_ausencia_duas_linhas.py:221`. Mensagem do commit [nao verificado]. [nao verificado]
2. Os dez escapes permanecem. `editar.html:234,256,263,288`; `gestao_usuarios.html:65,73`; `painel_colaborador.html:25`; `_fech_linha.html:3,63`; `flip_fila.html:17`.
3. Na varredura, nenhum outro comando com nome, razão social ou título cru foi encontrado. Cobertura absoluta [nao verificado].
4. Nenhuma conferência antiga foi retirada ou afrouxada no patch. Inclusive a devolução do foco ao posto. `test_gaveta_da_ficha.py:87-91,118`.
5. Oito grupos da cura passaram, com um teste pulado. Os cinco defeitos plantados foram capturados. `x_5_placar.txt:1-13`. [nao verificado]
6. Nenhuma mudança de consulta, gravação ou informação exibida no patch de produto. Teto respeitado, **10/25 produto e 18/100 teste**. `x_1_peca.patch`; `x_7_construtor.md:4-5`. [nao verificado]

**Fila**

- Ampliar a prova para razão social, título e texto efetivamente exibido na confirmação. Os mutantes previstos já caíram. `test_gaveta_da_ficha.py:96-107`.
- Melhorar a legibilidade da linha longa do onboarding, sem efeito funcional identificado. `editar.html:263`.

## 01/01 23:10 · sessao 6d44ebb395cd · O280 · verificador · origem=Code

RESUMO: bloqueia 14 | fila 3 | proximo: corrigir e plantar os casos abaixo | onde: app/ponto/calculador/fechamento.py:62

C = `app/ponto/calculador/`. T = `app/ponto/tests/`. M = `T/test_o280_fechamento.py`.

**BLOQUEIOS — contraprovas por leitura**

1. D-1. Corte 1 é permitido pelo cadastro, mas vira corte 2. Fevereiro retorna 02/01–01/02. O RED contorna isso passando janela explícita. `app/colaboradores/models.py:46`, `app/ponto/janelas.py:62`, M:51.
2. D-1/D-3. Janela civil com empresa de corte 21 deixa competências oficiais incompletas na carga. Folga autorizada pode ficar indeterminada mesmo com cadastro suficiente. C/dia_e_pares.py:111, C/he_diaria.py:100.
3. D-4. Segunda de feriado recusado, 480 trabalhados de 528 previstos, demais quatro dias completos: 480+4×528−2.520=72 extras semanais. `_retidos(-48)` devolve os 480 inteiros. A semana perde os 72. C/he_diaria.py:67,99, C/ajustes_semanais.py:95.
4. D-4. CCT sem prorrogação, jornada 22–05, previsto 360, trabalho 22–06 sem pausa, decisão pendente: 60 indenizados e 60 extras pendentes. Ambos ocupam 05–06. Com quatro dias diurnos de 525, excedente semanal=540+2.100−2.520=120. Desconta somente 60 e reaproveita outros 60. C/he_diaria.py:26,146,164, C/noturno.py:101, C/ajustes_semanais.py:36.
5. D-2. CCT, 180 extras, primeiras 120 declaradas, restantes 60 pendentes. O degrau de 50% já acabou. A composição lança espera de 60 em HE50 e zero em HE100. C/he_diaria.py:150, C/fechamento.py:62.
6. D-2. CCT, cinco dias de 528, carga 2.520: 120 extras semanais autorizadas sem classe definida. Publica 120 conhecidos em HE50 e HE100 zero respondido. A destinação permanece desconhecida. C/ajustes_semanais.py:96, C/fechamento.py:87.
7. D-2. Mesma semana de 2.640 com consulta de decisões indisponível: espera de 120 sai como `decisao`. A falha da consulta se perde no transporte semanal e no reflexo. C/dia_e_pares.py:99, C/noturno.py:115, C/fechamento.py:39,84.
8. D-8. Mês inteiro fora da vigência, sem dias lavrados: existe pendência de vínculo, mas previsto e trabalhado saem zero respondido por soma vazia. C/fechamento.py:43,101,110.
9. D-8/D-2. Uma saída isolada no buraco entre vínculos gera `saida orfa`, sem par. `_dia` responde trabalhado zero e não registra pendência desse dia. C/dia_e_pares.py:49, C/fechamento.py:53,104.
10. D-9. Isento com 240 minutos efetivamente trabalhados em folga autorizada: `propria` zera trabalhado e a atualização do isento zera também folga trabalhada. Os 240 desaparecem dessas rubricas. C/fechamento.py:66,71–73.
11. D-2. Horista com semana em dúvida: `horista=None`, sem texto específico de descanso do horista. A composição omite a rubrica e o mês pode responder zero ou somente as outras semanas. C/ajustes_semanais.py:143–154, C/fechamento.py:93.
12. D-2/D-10. Plantão cíclico com turno aberto e HE indeterminada: cotas vazias e pendência nula fazem `ha=False`. Reflexo mensal vira zero respondido. C/noturno.py:70, C/ajustes_semanais.py:119, C/fechamento.py:82.
13. D-13. O selo escapa de apelido por atribuição anotada: `a: object = fechar_mes_v3`, seguido de `a()`. Reconhece `ast.Assign`, mas não `ast.AnnAssign`. T/test_s5b_porta_unica.py:94,706. Execução desse mutante [nao verificado].
14. A1/A5. Falta a rubrica financeira total de HE50+HE100 na resposta mensal e nas partes. C/fechamento.py:29–31. Seu preenchimento na 11b [nao verificado].

**ONZE CASOS E ORIGEM — contas refeitas**

- A1. 20×504=10.080, dividido em quatro semanas conservadas. Teste correto. M:61, C/fechamento.py:58,110.
- A2 e origem. 10.080+3×120=10.440. Conhecidos 120, pendentes 120, reflexo conhecido 120/6=20 e outros 20 pendentes. Teste correto na janela injetada. M:66, C/ajustes_semanais.py:139,151.
- A3. 10.080−504−504−120=8.952. Falta 504, abono 504+60=564, atraso 60. Perde um descanso. M:72, C/ajustes_semanais.py:141.
- A4. 14×660=9.240. Dobra cadastrada acrescenta 660 à HE100, também identificada no subconjunto feriado. Reflexo zero. M:78, C/he_diaria.py:108–113.
- A5. 20×420=8.400 relógio; 8.400×8/7=9.600 legais. Teste correto. M:85, C/noturno.py:78.
- A6. Março: 23×504+120=11.712; abril: 22×504=11.088, mais reflexo 20 no domingo 04/04. M:88, C/ajustes_semanais.py:52.
- A7. Dez dias×504=5.040. Limites inclusivos de 08 a 21/02. M:94, C/fechamento.py:129.
- A8. 10×504+7×660=9.660; menos 60 de atraso e 120 de antecipada=9.480. M:99, C/fechamento.py:27.
- A9. Isento sem batidas: previsto 10.080, trabalho e rubricas de ponto zero. Teste correto para esse recorte. M:106, C/fechamento.py:72.
- A10. 19×504+240=9.816 conhecidos; saldo 264 em dúvida. Teste correto. M:110, C/fechamento.py:68.
- A11. 10.080+120=10.200 trabalhados, sem adicional presumido no órfão. Teste usa 13/02, portanto a virada ficou sem prova. M:115, C/fechamento.py:52.

**CONFERÊNCIA D-1 A D-13**

- D-1: porta e cargas em lote, C/fechamento.py:116–146, M:46. Ressalvas 1–2.
- D-2: estrutura e soma corretas; ressalvas 5–7, 11–12. C/fechamento.py:35–46, M:155.
- D-3: domingo para semana, dia para extra diária. M:88, C/fechamento.py:98–100.
- D-4: origem fica correta, contrastada pelos bloqueios 3–4. M:120, C/noturno.py:107.
- D-5: resto do dia correto nos cinco controles: 480−480=0; 480−300−180=0; 480−540+60=0; folga e feriado em folga: 0−540+540=0. C/lavratura_dia.py:90–92, T/test_v3_lavratura_dia.py:93–97.
- D-6: dia calado torna extra semanal indeterminada. C/fechamento.py:86, M:150.
- D-7: folga de 240 autorizada ou pendente fica na rubrica própria, trabalho 10.080; recusada dá 10.320 trabalhados. Reflexo zero. M:138, C/fechamento.py:66.
- D-8: órfão fechado correto, ressalvas 8–9. M:115, C/fechamento.py:52–57.
- D-9: controle sem batidas correto, ressalva 10. M:106, C/fechamento.py:72.
- D-10: cíclica e SDF excluídas da semana. Extra cíclica de 60 dá reflexo não respondido. M:143, C/ajustes_semanais.py:19–24, C/fechamento.py:80–83.
- D-11: reutiliza `sobra`, com ressalva na FAMILIA. C/he_diaria.py:64, C/lavratura_dia.py:90.
- D-12: resposta financeira em memória, sem campos administrativos. C/fechamento.py:23–32.
- D-13: chamadores diretos e apelido simples cobertos. Ressalva 13. T/test_s5b_porta_unica.py:67–102.

**GUARDAS E FILA**

- Soma das partes: `_soma` conserva subtotais e esperas; o teste confirma a identidade, mas aceita subtotais semanticamente errados dos bloqueios 5–6. C/fechamento.py:43–46, M:52–59.
- Consultas: cargas principais chamadas em lote, como no patch anterior. Contagem real por pessoa e dia [nao verificado]. C/fechamento.py:121–127.
- Comando: formato e ordem das linhas preservados no caminho concluído. Valores corrigidos mudam. `app/ponto/management/commands/diff_calculador.py:74–78`. Igualdade em produção [nao verificado].
- Teto: pelo patch fornecido, 184/205 produto, 181/200 testes, 13 do selo excluídas. `numstat` e hash [nao verificado], pois a cópia acessível não tem `.git`. [nao verificado]
- Placar fornecido informa os 33 defeitos pegos e as quatro curas verdes. Execução independente [nao verificado].
- FAMILIA 1. Comparação direta de `he100_feriado_min` com zero ignora `sobra`. Resíduo inferior a um segundo fica na fila. C/lavratura_dia.py:90.
- Fila 2. O teste mensal embaralha batidas, mas sempre passa uma pessoa. Falta provar ordem e isolamento entre pessoas. M:40–51,159. [nao verificado]
- Fila 3. Falta RED mensal específico para SDF e órfão exatamente na virada. M:115,143; cobertura semanal em T/test_v3_ajustes_semanais.py:224.

Leitura somente. Nenhum teste, banco ou arquivo alterado. [nao verificado]

## 01/01 23:08 · sessao 7847d16a014a · ENTRADA-LOTE70-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1361

O anexo foi fornecido na mensagem. O arquivo `x_1_linhas.md` e o histórico Git não estão disponíveis na cópia, portanto o hash está [nao verificado]. As referências do BACKLOG estão deslocadas em uma linha.

## Instrumentos da fábrica

Teto de todas as entregas encerradas: zero voltas. Os instrumentos abaixo não exigem mudanças de motor, competência exportada, escala, vínculo ou migration. A entrada independente fecha conforme CLAUDE.md:255-283.

**3003 — DISJUNTOR-CENSO-SO-BRIEF-VIVO.** Já faz. Em 26/11, 10:0x, um brief superado recusou a volta 2. Hoje vale o mais recente, preservada a herança de leitores e escritores. Brief antigo ilegível ainda provoca recusa pela guarda vigente. Ocorrência atual [nao verificado]. Sonda: contar recusas causadas exclusivamente por decisão superada. Corte original registrado em app/docs/PROMPTS.md:3019; contrato vivo em .claude/skills/fila-e-dossie/SKILL.md:32-37 e bin/disjuntor.py:3204-3268.

**3008 — VIGIA-OCIOSA.** Absorvida pelo juiz único. Em 07/12, 07:36, um PAREI do ORÁCULO não calou o alarme. Hoje `!` e `lei:` são reconhecidos no bloco inteiro. PAREI comum na segunda linha continua sujeito ao alarme por regra deliberada. Qual era a classe do caso original [nao verificado]. Sonda: contar alarmes contra paradas legítimas. bin/rc_sem_colher.py:801-817; bin/hook_stop_fila1.py:950-970,1732-1756; app/docs/PROMPTS.md:3619.

**3009(1) — INVENTÁRIO, pousos falsos.** Entregue em 07/12 às 10:12. Foram 25+19 candidatos examinados; total confirmado de pousos falsos [nao verificado]. Sonda: confrontar cada declaração POUSADO com o merge citado e `git show --stat`. A entrega fecha, sem construtor. app/docs/RELATO.md:7759,7762,7784.

**3009(2) — INVENTÁRIO, gabarito.** Entregue em 07/12 às 10:12. Insumo de 603 linhas, 887 divergências da competência 11 às 09:50. L-099 encaminha cadastro ao DP e divergência estrutural à dona. Competências 12 e 01 [nao medido]. app/docs/RELATO.md:7755,7764,7776,7784; app/docs/LEIS.md:124.
Sonda de exposição por rubrica, em cada `(mes,ano)` de 12/2026 e 01/2027 — ler `FechamentoMensal.objects.filter(mes=mes,ano=ano)` e `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao='motor')`; aplicar `eventos_do_fechamento_da_competencia` e `_rubricas_map(empresa)`; selecionar valores não zero nos códigos 25/150/200/243/8069/8792, incluindo `datas_falta` na rubrica correspondente. Contar colaboradores distintos e pares `(colaborador_id,data)` distintos. Divergências exigem o gabarito dessas competências, ausente. app/ponto/models.py:341-363,431-452; app/folha/export.py:239-245,449-535,1231-1240.

**3010(1) — PISTA.** Já faz. Em 07/12 às 09:42, dois recortes seguiram pela pista 3 e outro pela VM. Sonda: contar RED de worktree encaminhado à rota incorreta. app/docs/RELATO.md:7760; bin/suite.sh:368-390,678.

**3010(2) — PAR C9.** Encerrada sem pouso em 17/12. A candidata de 07/12 às 05:39 acrescentava 432 minutos de HE100 em cada um de quatro dias, duas pessoas. Certo pela regra: zero HE automática, aviso à Gestão. Corte de 17/12 às 18:05 mediu cinco pares, três colaboradores na competência 12. Destino atual: lista ao DP; a dívida do motor cruza O280 em `motor_calculo_v2.py`. app/docs/RELATO.md:1541; app/docs/CORTES.md:1033,1042,3693-3705; app/docs/BACKLOG.md:1951.
Sonda B — `r=medir(hoje=date(2027,1,1),competencias=2)` de `ponto.services.teto_na_lista`. Exigir `not r['erros']`; para cada competência, contar `len({x['colab'] ...})` e `len({(x['colab'],x['data']) ...})` em `r['itens']`, filtrando `x['competencia']`. Conta exposição C9. app/ponto/services/teto_na_lista.py:39-97; app/ponto/models.py:27-28.

**3011 — AVAL-CONFERIDO.** Pousado em 11/12 às 18:55, `e53f6d4ed`. Confere aval exigível mais recente, recibo rc=0 e hash do relatório, ou dispensa expressa. Em 11/12 às 07:04 havia zero negativas reais após o marco. Efeito posterior [nao verificado]. Sonda: contar construtores recusados por falta de conferência válida. app/docs/BACKLOG.md:2048; app/docs/RELATO.md:8497,8943; bin/disjuntor.py:3493-3533,3883-3948.

**3012 — AVAL-DO-CHAT.** Pousado em 11/12 às 08:18. Conferência v2 vermelha às 07:59, v5 verde às 08:09. Hoje ordem e escopo passam pela lei viva antes da construção, preservados cortes e `!`. Sonda: aval versus conferência e despacho. CLAUDE.md:208-216,232-245; app/docs/LEIS.md:140; app/docs/RELATO.md:8551.

**3013 — LAÇO.** Pousado junto. Em 11/12 às 07:51, ORÁCULO repetiu dois bloqueios e abriu leitura. A emenda de 19/12 também reconhece repetição da classe entre arquivos distintos, após caso de 14 versões. Sonda: repetição de classe versus despacho de leitura. CLAUDE.md:217-245; app/docs/RELATO.md:8519; app/docs/CORTES.md:1148-1153.

**3014 — TUDO-ANDA.** Aplicação encerrada. Em 11/12 às 07:57 havia 2/4 vagas ocupadas; às 08:05 as duas livres foram destinadas a SAÍDA e ORÁCULO. Hoje o dial é dois construtores; voltar a quatro depende da palavra posterior ao orquestrador. Sonda: minutos de vaga livre com dossiê andável. .claude/skills/fila-e-dossie/SKILL.md:16-24; app/docs/RELATO.md:8529,8538; app/docs/CORTES.md:1092,1475,2672; bin/codex_vagas.conf:1.

**3016 — JUIZ-VE-AVAIS.** Pousado em 12/12 às 07:33, `40e30c8b8`. Recibo HOOK-9G das 20:10 de 11/12 ficou sem colher até 22:43. Hoje o juiz lê raiz e versões, devolvendo rc=3 para conferência pendente. Sonda: recibos sem marca de colheita. app/docs/RELATO.md:9106,9236; bin/rc_sem_colher.py:504-532,926; app/docs/CORTES.md:1024.

**3017 — VOLTA-DO-MEIO.** Pousado em 12/12 às 07:39, `6d4b3f393`. Às 00:50, a FOLHA levou 1.004 segundos, encontrou nove B023 e um selo vermelho. Hoje a volta precede verificador e inteira, incluindo import tardio. Sonda: recortes entregues ao verificador sem volta válida. CLAUDE.md:150-154; bin/volta_intermediaria.sh:54-108; app/docs/RELATO.md:9185,9237; app/docs/CORTES.md:2501-2512.

Para os instrumentos de fábrica, pessoas, dias e dinheiro [nao medido]. As sondas contam eventos da fábrica em dezembro e janeiro. Nenhum cruzamento de arquivos de produto foi encontrado nesses instrumentos, excetuados PAR e o contraste de rubricas. Os literais antigos não localizados em CORTES estão [nao verificado].

## Produto

**3004 — FERIADO-12X36 (FN2 e FD6).** Vivo. Os dois `expectedFailure` permanecem, agora em app/ponto/tests/test_o280_bateria_da_lei.py:6426-6487.
- A — casos sintéticos de 02/09/2026. FN2, 19h–20h e 23h10–07h: HE100 noturna 50→110 minutos. FD6, 07h–13h40 e 17h–19h: HE100 120→100 minutos. O motor ainda desconta por par, embora o juiz aceite a passada por dia. O vigia existente identifica FD6. app/ponto/motor_calculo_v2.py:788-828,2102-2124,3302; app/folha/porta_export.py:321-375.
- B — [nao medido]. Sonda em leitura, para cada `Colaborador.objects.select_related('empresa').iterator()` e competência: obter `ini,fim=janela_fechamento(mes,ano,c.empresa)` e `r=autoridade_do_periodo(c,ini,fim,competencia=(ano,mes)).resultado`. Observar em memória `_escrever_dobra_do_dia` somente em `Motor12x36` e `Motor12x36ComEscala`. Antes do escritor, copiar cada período, recompor HE100 com `_trabalhado_da_base_da_he(p)` e aplicar `_aplicar_he_noturna` à cópia. Agrupar `r.periodos` por `r.dia_da_jornada[id(p)]`, com dois ou mais pares. Comparar a soma atual de `minutos_extra_100_feriado` e `minutos_extra_100_noturna` com as somas retornadas por `dobra_sem_o_suprimido([(trabalhado,intrajornada_indenizada,noturna_cheia),...])`. Contar diferenças por pessoa e pessoa-dia, somando minutos por componente. Conferir o lavrado em `DiaPago` pelo `colaborador_id,mes,ano,data,tipo='dia',versao='motor'`. app/ponto/services/espelho.py:1057; app/ponto/models.py:341-365; app/ponto/janelas.py:66.
- Lei e portão — L-031, L-085, L-086, L-095, L-097; C1 em app/docs/PROMPTS.md:2956. Cruza a bateria O280 e `app/ponto/calculador/regras.py:317-379`. Corte V3 proíbe alteração no v2. Teto autorizado [nao verificado]. **Autoriza ! restrito à passada por dia FN2/FD6, após medição e coordenação com O280?** app/docs/LEIS.md:79,115,117,119-120; app/docs/CORTES.md:3934,5006; CLAUDE.md:123.

**3006 — UI-RESCISAO-V2.** Fatia 1 no ar em 30/12 às 13:04. Desligar, conferir e gerar TXT na mesma gaveta já funciona. O restante segue congelado. app/docs/BACKLOG.md:1546; app/docs/CORTES.md:3804.

- Histórico/estado — há histórico de PDF com autor, data e arquivo, além do acervo de TXT. A lista ainda mostra Efetivado mesmo quando já existe TXT vigente. Exemplo sintético de 05/01/2027 às 12h locais, uma pessoa da prova R7: Efetivado; pela L3 deve aparecer o fato mais adiantado. Impacto [nao medido]. app/folha/tests/test_rescisao_ato_unico.py:33,271-296; app/folha/services/rescisao.py:49-105; app/templates/folha/_rescisao_lista.html:12; app/docs/LEIS-UI.md:31.
- Prazo — permanece registrado, sem campo de quitação verificado. A data efetiva de pagamento e eventual atraso [nao verificado]. Confirmar a regra com DP. app/docs/CORTES.md:3804; app/folha/models.py:261-286.
- Guarda — `julgar_desligamento` ainda aceita data anterior à admissão. Exemplo em memória, 05/01/2027 às 12h, admissão 04/01 e demissão 03/01: aceita; deveria recusar. Caso real documentado: col510, demissão 06/02/2026, admissão 27/04/2026, 32,45 horas fora do TXT da competência 11. Em 23/12 às 16:27, zero pessoas com batidas após a saída nas competências 12 e 01, nessa classe examinada. Caso já encaminhado ao DP. app/colaboradores/services/desligamento.py:59-104; app/docs/RELATO.md:3149-3150.
- B — por empresa e `janela_fechamento`, selecionar `Colaborador.objects.filter(empresa=e,data_demissao__range=(ini,fim))`. Anotar `com_estado_do_desligamento(q)` e `Exists(ExportacaoRescisaoParticipante.objects.filter(colaborador_id=OuterRef('pk'),data_demissao=OuterRef('data_demissao'),substituido_por__isnull=True))`. Contar pessoas e pares pessoa/data de saída por estado e existência do TXT. Para prazo, essa consulta delimita o universo; atraso real depende da quitação. Para guarda, selecionar toda a frota com `data_demissao__lt=F('data_admissao')`; por competência, contar `(c.pk,d)` distintos de `CargaDaJanela([c],ini,fim).dia_das_batidas(c).values()` onde `ini<=d<=fim` e `d>c.data_demissao`. app/colaboradores/models.py:321-327; app/folha/models.py:270-286; app/ponto/turnos.py:3535-3538.
- Teto anterior de uma volta valeu somente à fatia 1. Novo teto [nao verificado]. Guarda consome o juiz registrado na PIRÂMIDE em app/core/juizes.py:287; correção de cadastro/vínculo real exige palavra própria. **Autoriza descongelar histórico pelo fato mais adiantado, prazo confirmado pelo DP e validação de data na porta existente?** app/docs/CORTES.md:3804,881; app/docs/PROMPTS.md:3588.

**3007 — LISTA-DE-GESTAO-TEM-PDF.** Registrada e ainda congelada. Folha já usa o recorte compartilhado com o PDF. O lote de atestados oferece CSV/ZIP, e o parâmetro `formato=pdf` segue para HTML. Caso sintético de 25/09/2026 às 12h, recorte de 12/09, uma linha: HTML; pela regra pretendida, PDF daquela linha. app/folha/views_gestao.py:260-317; app/folha/views_retrato.py:383-431; app/relatorios/views.py:384-398; app/relatorios/tests/test_atestados_lote_tela.py:20,128-135.
- B — [nao medido]. Por empresa e competência 12/01, `linhas=LOTE.linhas(Colaborador.objects.filter(empresa=e),ini,fim,tipos=sorted(CAT.TIPOS_MEDICOS),status=['aprovada'])`. Contar pessoas distintas e pares `(x['colaborador'].pk,d)` para `d in dias_da_ausencia(x['tipo'],x['data'],x['data_fim'],ini,fim)`. São pessoas/dias do universo sem PDF; uso efetivo [nao verificado]. app/ponto/services/atestados_lote.py:32-82; app/ponto/models.py:774-808; app/ponto/turnos.py:3056.
- Cruza aparência e PILULA em `app/templates/ponto/ausencias.html`, componentes de filtro e botão padrão. L1, L6, L9 e L-038 exigem fonte e filtro comuns. Corte de 30/12 registra a entrega junto a RELATORIOS-UI, esperando palavra. Teto novo [nao verificado], zero voltas agora. **Autoriza abrir RELATORIOS-UI com PDF das listas filtradas restantes?** app/docs/CORTES.md:4180,4565-4588; app/docs/LEIS-UI.md:12,68,95; app/docs/LEIS.md:88.

## Fecho

Numeração da primeira coluna conforme o anexo; última coluna conforme a cópia.

| Linha | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 3003 | Brief vivo | JA FAZ | Censo escolhe decisões vigentes | bin/disjuntor.py:3204 |
| 3004 | FN2 | ESPERA ! | Motor inviolável, erro de HE noturna | app/ponto/tests/test_o280_bateria_da_lei.py:6432 |
| 3004 | FD6 | ESPERA ! | Motor inviolável, excesso de 20 minutos | app/docs/BACKLOG.md:1361 |
| 3006 | Histórico/estado | ESPERA PALAVRA | Histórico existe, promoção de estado congelada | app/docs/CORTES.md:3804 |
| 3006 | Prazo | ESPERA PALAVRA | Prazo reservado à etapa posterior | app/docs/CORTES.md:3804 |
| 3006 | Guarda | ESPERA PALAVRA | Caso no DP, validação ainda congelada | app/docs/RELATO.md:3150 |
| 3007 | PDF | ESPERA PALAVRA | Absorvido na revisão futura de relatórios | app/docs/CORTES.md:4180 |
| 3008 | Vigia | JA FAZ | Juiz reconhece paradas de lei e aval | bin/hook_stop_fila1.py:1732 |
| 3009 | 1 | FECHAR | Inventário entregue | app/docs/RELATO.md:7784 |
| 3009 | 2 | FECHAR | Contraste entregue, destinos definidos pela L-099 | app/docs/RELATO.md:7776 |
| 3010 | 1 | JA FAZ | RED já segue pela pista | bin/suite.sh:368 |
| 3010 | 2 | LISTA AO DP | PAR encerrada, jornada longa vira aviso | app/docs/CORTES.md:1042 |
| 3011 | Censo de aval | JA FAZ | Conferência exigida mecanicamente | bin/disjuntor.py:3493 |
| 3012 | Aval do chat | JA FAZ | Regra publicada | CLAUDE.md:208 | [nao verificado]
| 3013 | Laço | JA FAZ | Repetição provoca leitura | CLAUDE.md:217 |
| 3014 | Vagas | FECHAR | Despachos efetuados, dial posterior vigente | app/docs/CORTES.md:1092 |
| 3016 | Juiz de avais | JA FAZ | Recibo pendente entra na colheita | bin/rc_sem_colher.py:504 |
| 3017 | Volta do meio | JA FAZ | Regra e script vigentes | CLAUDE.md:150 |

**Nenhuma obra independente abre.** As três pendências da rescisão ficam agrupadas na UI-RESCISAO-V2, aguardando palavra. Não há pedido de construtor liberado. app/docs/CORTES.md:3804; CLAUDE.md:255-283.

_3252 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
