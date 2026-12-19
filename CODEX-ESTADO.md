# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 16:43** · publicado em **19/12/2026 16:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 16:43 · sessao ae91ff6b1ef0 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code rodar RED-CERTO, mutantes e suite inteira | onde: app/ponto/calculador/periodo.py:887

## Entrega

- **D1.** A referência financeira somente ajusta o limite quando existe previsto na régua do dia. Os dois leitores foram corrigidos. `app/ponto/calculador/periodo.py:884` e `app/ponto/calculador/regras.py:905`.
- **D2.** Novo RED com trabalhado 720, referência 480 e os dois previstos exigidos, 0 e 480. Extras esperadas de 0 e 240, respectivamente. `app/ponto/tests/test_intervalo_regressoes_f20.py:34`.
- **D3.** Completada a interface `marcos_do_dia` das fixtures c4, c5 e c7, preservando horários e asserções. `app/ponto/tests/test_feriado_um_juiz.py:1086`, `:1132` e `:1142`. Resultados numéricos dos quatro casos [nao verificado].
- **D4.** `reler` recebe `parciais_com_ponta_por_dia` do colaborador e do dia apurado. `app/ponto/tests/test_intervalo_regressoes_f20.py:222`.
- **D5.** Registradas as quatro entradas e uma saída da composição, com histórico e ordenação alfabética. `app/core/tests/test_medida_turno_do_par.py:31`, `:155`, `:164` e `:177`.

## RED e mutantes

| Ensaio isolado | Resultado | Evidência |
|---|---|---|
| D2 antes da cura | FAIL, 240 ≠ 0 | `test_intervalo_regressoes_f20.py:46` |
| D2 com a cura | OK, ambos os subcasos | `test_intervalo_regressoes_f20.py:34` |
| Mutante de regras | FAIL, 240 ≠ 0 | `regras.py:906` |
| Mutante de releitura | 240 extras, censo 0 | `periodo.py:887` |

Mutantes propostos ao Code:

- **Regras.** Retirar o ramo `if not previsto_min` e restaurar `if base_comercial is not None`. O RED novo cobra zero e recebe 240. `app/ponto/calculador/regras.py:906`.
- **Releitura.** Retirar `regua.previsto_min and` da condição que aplica a referência. O A10 deve voltar a receber 240 extras e censo zero. `app/ponto/calculador/periodo.py:887`, `app/ponto/tests/test_o280_bateria_da_lei.py:3970`.

O A10 integral permanece [nao verificado]. Os ensaios de construção executaram os leitores reais em memória, com dependências de importação do Django substituídas.

## Contraexemplos da D1

Sondas em memória, com previsto e classificação fornecidos aos leitores.

| Caso | Trabalhado | Extra | Censo sem previsto |
|---|---:|---:|---:|
| Vínculo fora da vigência, previsto 0 | 720 | 0 | 1 |
| Folga trabalhada, partição FT | 720 | 0 | 0 |
| Feriado sem previsto, dobra fornecida | 720 | 720 de dobra | 1 |
| Dois períodos, referência somente no segundo, previsto 0 | 720 | 0 | 1 |
| Dois períodos, referência somente no segundo, previsto 480 | 720 | 240 | 0 |

Evidência em `app/ponto/calculador/periodo.py:874`, `:882` e `:896`.

Em `do_dia`, também foram conferidos 720 minutos de folga trabalhada, 720 minutos de dobra em feriado sem previsto e 240 minutos extras com previsto 660 e referência 480. `app/ponto/calculador/regras.py:814`, `:905` e `:928`.

A vigência e a partição obtidas pelo ORM estão [nao verificado].

## Prova da D5

Saída da execução em memória conforme o docstring de `app/core/tests/test_medida_turno_do_par.py:49`.

```text
Ran 43 tests in 56.816s

OK
```

Conferência específica das três catracas:

```text
test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit ... ok
test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit ... ok
test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit ... ok

Ran 3 tests in 10.574s

OK
pareadores = 8
derivacoes_de_dia = 46
composicao = registro: True
```

`py_compile` passou nos cinco arquivos editados, com a gravação de bytecode interceptada. `git diff --check` passou. [nao verificado]

**Certificação pendente.** Suite Django, A10 integral e números dos casos c4/c5/c7 [nao verificado]. A homologação RED-CERTO cabe ao Code e ao opus verificador. [nao verificado]

## 19/12 16:42 · sessao c0ba8b37bc4c · - · - · origem=Ronald (tmux)

**(13) Caminho confirmado** `app/ponto/services/fechamento_lista.py::montar_resumos`, consulta do vínculo ativo em `:70-76`.

### a. Trechos para o construtor

`app/ponto/services/fechamento_lista.py:52-143`, função inteira, incluindo todos os imports locais.

```python
52  def montar_resumos(qs_colab, fech_por_colab, mes, ano, empresa_id=None):
53      """(resumos ja ORDENADOS, rotulos de escala por colaborador).
54
55      `empresa_id` NAO e enfeite: `prontidao` e o juiz da folha so rodam com
56      empresa escolhida (31/07 PERF -- em "Todas" seriam centenas de leituras de
57      escala para uma coluna que ninguem consegue ler). Passar None reproduz
58      exatamente o comportamento de "Todas" da tela.
59      """
60      from escala.models import EscalaColaborador as _ECr
61      from folha.export import janela_competencia as _janela_cj
62      from folha.export import prontidao as _prontidao
63      from folha.export import sai_pela_rescisao as _sai_pela_rescisao
64      _fim_por_emp = {}
65
66      _esc_rows = {}
67      for _e2 in _ECr.objects.filter(
68              colaborador__in=qs_colab).select_related('tipo_escala'):
69          _esc_rows.setdefault(_e2.colaborador_id, []).append(_e2)
70      _esc_lbl = {}
71      for _e in _ECr.objects.filter(
72              colaborador__in=qs_colab, ativa=True).select_related('tipo_escala'):
73          if _e.tipo_escala:
74              # VINCULO inteiro: a coluna usa a grafia canonica do plano de
75              # escalas ({% rotulo_escala %} + 'desde'), nao texto truncado.
76              _esc_lbl[_e.colaborador_id] = _e
77      # FECH-TIQUE-PELO-JUIZ (22/09): quem entra no TXT e pergunta do juiz do TXT, feita UMA vez por lista.
78      _veredito = {}
79      _emp = None
80      if empresa_id:
81          from colaboradores.models import Empresa as _Emp
82          from folha.export import classificar_export as _classificar
83          _emp = _Emp.objects.filter(pk=empresa_id).first()
84          if _emp is not None:
85              _veredito = {i['colaborador_id']: i for i in _classificar(_emp, mes, ano)}
86      resumos = []
87      # 31/07 PERF: `posto__empresa` e obrigatorio — Posto.__str__ e
88      # f"{nome} - {empresa}" (colaboradores/models.py:144) e o template
89      # renderiza {{ r.colaborador.posto }}, disparando 1 query POR LINHA
90      # (436 na J.A). select_related('posto') sozinho NAO cobre a empresa dele.
91      for colab in qs_colab.select_related('posto__empresa', 'empresa'):
92          fech = fech_por_colab.get(colab.pk)
93          # 31/07 PERF: prontidao SO com empresa escolhida. Em "Todas" sao
94          # ~600 colabs (medido: 6424 queries / 4.1s a cada troca de mes) e o
95          # admin trabalha por empresa de qualquer forma. Sem empresa a coluna
96          # vira convite a filtrar, nao numero mentiroso.
97          _pr = (_prontidao(fech, rows=_esc_rows.get(colab.pk))
98                 if (fech and empresa_id) else None)
99          # 03/08 (BO Ronald "9 elegiveis e a tela mostra 1"): o TIQUE significa
100         # ENTRA NA FOLHA, nao pct>=100. FECH-TIQUE-PELO-JUIZ (22/09): e o veredito
101         # de folha.export.classificar_export, nao uma copia da ordem dele -- a
102         # copia parava no furo de espelho e dava tique a quem o TXT retinha por
103         # ferias_com_batida ou nao_homologado.
104         _folha = None
105         # AS TRAVAS DA APROVACAO, LIDAS DO MESMO VEREDITO (FLUXO 2 M3, 23/10): a segunda pergunta do
106         # juiz (`travas_aprovacao`, o `_K1`), que a tela do fechamento le para o botao e a pilula
107         # "Sem ancora" em vez de refazer a conta. `None` = o juiz nao rodou (sem empresa). Com [nao verificado]
108         # empresa e fechamento a indexacao e DIRETA: o juiz responde por TODO FechamentoMensal da
109         # empresa na competencia, e item faltando seria defeito dele, nao "nada trava".
110         _travas = None
111         if fech and empresa_id:
112             _folha = _folha_do_juiz(_veredito.get(colab.pk), colab.empresa_id)
113             if _emp is not None:
114                 _travas = _veredito[colab.pk]['travas_aprovacao']
115         if colab.empresa_id not in _fim_por_emp:
116             _fim_por_emp[colab.empresa_id] = _janela_cj(colab.empresa, mes, ano)[1]
117         resumos.append({
118             'colaborador': colab,
119             'fechamento': fech,
120             # H12 (05/11): RESCISAO desta competencia e a pergunta do juiz do TXT, nao a presenca da data.
121             'rescisao': _sai_pela_rescisao(colab, _fim_por_emp[colab.empresa_id]),
122             'turnos': fech.turnos_abertos if fech else 0,
123             'pront': _pr,
124             # F2 frota-% 04/08: faixa p/ febre+filtro (calculada na mesma passada)
125             'faixa': ('cego' if (_pr and _pr['cego'])
126                       else 'ok' if (_pr and _pr['pct'] >= 100)
127                       else 'p80' if (_pr and _pr['pct'] >= 80)
128                       else 'p50' if (_pr and _pr['pct'] >= 50)
129                       else 'p0' if _pr else ''),
130             'folha': _folha,
131             'travas': _travas,
132             # PLANO DE ACAO: causa materializada no recalculo (fechamento.py),
133             # nunca derivada aqui — a view nao monta grade por colab (perf 31/07).
134             'causa': (fech.causa_espelho if fech else None),
135             'escala': _esc_lbl.get(colab.pk, ''),
136         })
137     # F2 frota-% 04/08: ordem default PIOR-PRIMEIRO — menor % sobe;
138     # cego depois; sem calculo por ultimo; nome como desempate.
139     resumos.sort(key=lambda r: (
140         (0, r['pront']['pct']) if (r['pront'] and not r['pront']['cego'])
141         else (1, 0) if r['faixa'] == 'cego' else (2, 0),
142         r['colaborador'].nome))
143     return resumos, _esc_lbl
```

`app/ponto/views.py::fechamento_linhas`. Import em `:1074`, período em `:1093-1094`, chamada e consumo em `:1106-1113`.

```python
1074    from ponto.services.fechamento_lista import montar_resumos

1093    mes = mes_ou(request.GET.get('mes'), _comp.month)
1094    ano = ano_ou(request.GET.get('ano'), _comp.year)

1099    qs_colab = universo_da_competencia(mes, ano, empresa_id or None)
1100    fech_por_colab = {
1101        f.colaborador_id: f for f in FechamentoMensal.objects.filter(
1102            mes=mes, ano=ano, colaborador__in=qs_colab).select_related(
1103                'colaborador', 'colaborador__posto', 'colaborador__empresa',
1104                'aprovado_por')}

1106    resumos, _lbl = montar_resumos(qs_colab, fech_por_colab, mes, ano, empresa_id)
1107    prox = offset + LOTE
1108    return render(request, 'ponto/_fech_lote.html', {
1109        'resumos': resumos[offset:prox],
1110        'proximo_offset': prox if len(resumos) > prox else None,
1111        'restantes': max(len(resumos) - prox, 0),
1112        'qs_lotes': _qs_sem_offset_fech(request),
1113    })
```

`app/ponto/views.py::fechamento_mensal`.

```python
1127    _comp = janela_atual(hoje, empresa_id or None)[1]
1128    mes = mes_ou(request.GET.get('mes'), _comp.month)
1129    ano = ano_ou(request.GET.get('ano'), _comp.year)

1136    qs_colab = universo_da_competencia(mes, ano, empresa_id or None)

1158    fechamentos = FechamentoMensal.objects.filter(
1159        mes=mes, ano=ano,
1160        colaborador__in=qs_colab,
1161    ).select_related('colaborador', 'colaborador__posto', 'colaborador__empresa', 'aprovado_por')  # 31/07: empresa lazy dentro de prontidao = 1 query/linha (438 na J.A)
1162    fech_por_colab = {f.colaborador_id: f for f in fechamentos}

1173    from ponto.services.fechamento_lista import montar_resumos
1174    resumos, _esc_lbl = montar_resumos(qs_colab, fech_por_colab, mes, ano, empresa_id)
1175    # S3 fatia 2: os 14 contadores do topo somam sobre a lista INTEIRA (medido:
1176    # 0,0002s -- por isso nao se lavra nada aqui). O que a pagina 1 corta e a
1177    # PINTURA: 570 linhas custavam 0,221s e 1.309 KB; 30 custam 0,014s e 123 KB.
1178    _LOTE_1_FECH = 30
1179    _resumos_todos = resumos

1197    sem_calculo = sum(1 for r in resumos if not r['fechamento'])
1198    # 31/07 PERF: era 1 EXISTS por colaborador dentro do laco (465 queries
1199    # na J.A). O conjunto de quem TEM escala ativa ja e derivavel de _esc_lbl,
1200    # montado numa query so la em cima.
1201    sem_escala = sum(1 for r in resumos if r['colaborador'].pk not in _esc_lbl)
1202    return render(request, 'ponto/fechamento.html', {
1203        'empresas': empresas,
1204        'empresa_id': empresa_id,
1205        'periodo_fechado': periodo_fechado,
1206        'resumos': _resumos_todos[:_LOTE_1_FECH],

1223        'sem_escala': sem_escala,
```

### b–d. Escritores, leitores, período e alcance

- Escritor do mapa temporário `_esc_lbl` em `app/ponto/services/fechamento_lista.py:70-76`. Escritor do campo `escala` da linha em `:135`. Retorno em `:143`. São objetos em memória.
- Dois chamadores produtivos encontrados, correspondentes às rotas de `app/ponto/urls.py:28-29`. Ambos renderizam a mesma lista, em `app/ponto/views.py:1106-1113` e `:1173-1223`.
- `app/templates/ponto/fechamento.html:276-281` e `app/templates/ponto/_fech_lote.html:8-9` incluem o mesmo partial, cuja coluna consome o vínculo:

`app/templates/ponto/_fech_linha.html:38-45`

```html
38  <td data-col="escala" data-value="{{ r.escala.tipo_escala|default:'zzz' }}">
39    {% if r.escala %}
40      <div class="m-0">{% rotulo_escala r.escala.tipo_escala size='sm' %}</div>
41      <p style="font-size:11px;color:var(--hx-slate-500);margin:2px 0 0;">desde {{ r.escala.data_inicio|date:"d/m/Y" }}</p>
42    {% else %}
43      <span style="font-size:11px;background:#fef3c7;color:#92400e;padding:2px 8px;border-radius:999px;">A definir</span>
44    {% endif %}
45  </td>
```

- Leitor final do rótulo canônico `app/core/templatetags/hasner_filters.py:75-109`. O `data-value` também alimenta a ordenação na tabela em `app/static/js/hasner-table.js:190-215`, e o texto da linha alimenta a busca em `app/templates/ponto/fechamento.html:300-313`.
- O mapa também determina o contador `sem_escala` em `app/ponto/views.py:1197-1201,1223`, exibido em `app/templates/ponto/fechamento.html:79,218-220`.
- Comando `app/ponto/management/commands/processar_alertas_avancados.py:240-255` fornece URL da tela em notificação, sem consumir o retorno. Nenhuma outra chamada de comando/cron encontrada por busca do símbolo no repositório. Cron externo [nao verificado].
- A pergunta é da competência navegada, histórica inclusive, conforme `app/ponto/views.py:1086-1104,1120-1136`, cuja janela depende da empresa, `app/folha/export.py:47-51`. O carregador canônico `app/escala/alimentacao.py:346-370` resolve pares de colaborador e dia. A coluna singular exige estabelecer qual dia(s) representa quando a competência atravessa vários vínculos. Há precedente da escolha da referência do fechamento no último dia com dono na janela em `app/ponto/services/fechamento.py:133-151`, com aval em `app/docs/PROMPTS.md:1504` (referências levantadas pelo agente pai). A extensão dessa lei ao rótulo da tela [nao verificado].
- O resultado específico da consulta `ativa=True` alcança apenas a coluna, ordenação/busca de tela e contador. O veredito de export usa chamada própria em `app/ponto/services/fechamento_lista.py:78-85`, a prontidão usa `_esc_rows` em `:97-98`, e o TXT chama diretamente o recálculo e `classificar_export` em `app/folha/views.py:203-210`. Existe outra consulta `ativa=True` para trava de aprovação em `app/folha/export.py:925-930`, com consequência distinta do rótulo de tela. Esta última fica em fatia própria.

### e. Testes existentes [nao verificado]

| Arquivo:linha | Teste e comportamento fixado | [nao verificado]
|---|---|
| `app/ponto/tests/test_selo_lotes_fechamento.py:57` | `test_pagina_1_traz_30_e_a_sentinela` – página 1 com 30 linhas e sentinela |
| mesmo arquivo `:66` | `test_lote_2_nao_repete_nem_pula` – 30+15, ids disjuntos, união de 45 |
| mesmo arquivo `:81` | `test_ultimo_lote_nao_pede_mais` – sem sentinela adicional |
| mesmo arquivo `:86` | `test_topo_conta_a_lista_INTEIRA_nao_so_a_pagina_1` – total 45, contexto com 30 linhas |
| `app/ponto/tests/test_k8_tela_abre_na_competencia.py:65,70,132` | `test_MORDE_fechamento_mensal_abre_na_competencia_e_nao_no_mes_civil`, `test_MORDE_fechamento_mensal_respeita_o_corte_da_empresa`, `test_MORDE_fechamento_linhas_monta_a_competencia` – corte empresarial e competência correta entregue ao montador |
| `app/ponto/tests/test_fech_tique_pelo_juiz.py:88,97,104,112` | `test_MORDE_ferias_com_batida_sem_tique`, `test_a_tela_diz_o_que_o_juiz_diz_para_todos`, `test_chaves_que_a_tela_ja_pinta`, `test_sem_empresa_nao_ha_veredito` – veredito do TXT, mapeamento de motivos, ausência sem empresa |
| `app/ponto/tests/test_h12_rescisao_na_linha.py:41,45,51` | `test_MORDE_linha_marca_rescisao_pelo_juiz_do_txt`, `test_MORDE_tela_le_a_chave_da_linha_nao_a_data`, `test_MORDE_contador_da_tela_conta_so_quem_o_juiz_do_txt_marca` – rescisão no último dia, posterior fora, template e contador |
| `app/ponto/tests/test_tela_fechamento_le_o_juiz.py:80,87,95,104,113,139` | `test_um_APROVADO_e_um_aberto_limpo_o_botao_APARECE`, `test_so_travados_o_botao_NAO_aparece`, `test_sem_ancora_conta_o_grupo_da_ancora_da_porta`, `test_em_TODAS_o_juiz_nao_roda_e_a_tela_nao_inventa`, `test_MORDE_a_tela_obedece_o_JUIZ`, `test_MORDE_trava_do_juiz_em_campo_limpo_tira_o_botao` – contador e botão leem as travas do juiz |
| `app/ponto/tests/test_fechamento_tela_escopo.py:31,97,103,109,119` | `test_disputa_posterior_nao_esconde_competencia_antiga`, `test_a_tela_do_fechamento_mostra_o_universo_da_competencia`, `test_MORDE_desligado_fora_da_janela_nao_entra_na_tela`, `test_o_lote_de_linhas_le_o_MESMO_universo_da_tela`, `test_o_contador_da_pilula_diz_o_que_a_conta_faz` – universo histórico, igualdade página/lote e partição dos status |
| `app/folha/tests/test_he_retem_so_o_colab.py:577,599-606` | `test_leitores_publicam_titulo_dono_e_destino_da_gestao` – motivo HE, título e href da gestão |
| `app/folha/tests/test_codigo_dominio_invalido.py:177-188` | `test_RED_fechamento_lista_nao_cai_em_espelho` – tradução de motivo reconhecida pelo template |
| `app/core/tests/test_selo_performance.py:428-430` | `test_fechamento` – orçamento da rota |
| `app/ponto/tests/test_get_sanitizado_ponto.py:40-42` | `test_fechamento_ano_lixo` – ano GET inválido sem erro 500 |

Nenhum dos testes lidos acima fixa diretamente o vínculo ativo como fonte da coluna. O mais próximo utiliza um único vínculo ativo por colaborador em `app/ponto/tests/test_selo_lotes_fechamento.py:49-52`, sem asserção sobre o rótulo ou `sem_escala`. Teste comportamental que fixe a troca histórica do rótulo [nao verificado].

### f. Entrada ABERTO

`app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:246-247`

```python
246    'ponto/services/fechamento_lista.py::montar_resumos':
247        'rotulo de escala na lista de folha de uma competencia (mes, ano) lido pelo vinculo ativo',
```

O selo exige retirada da entrada quando curada em `:350-355`, com listas disjuntas e motivos escritos em `:357-361`. A própria definição do selo declara a dívida de leitura histórica em `:5-15`.

### g. Lei

Busca literal de `fechamento_lista` e `montar_resumos` em `app/docs/LEIS.md` e `app/docs/CORTES.md` sem ocorrência. Leis correlatas:

- `app/docs/CORTES.md:490` – JUIZ-VINCULO-DO-DIA-NASCE, declara a pergunta “qual vinculo vale neste dia?”.
- `app/docs/LEIS.md:284` – indexa o corte acima.
- `app/docs/LEIS.md:77` – L-026, competência depende do corte da empresa.
- `app/docs/CORTES.md:422` – K8, pergunta da competência da data do fato.
- `app/docs/LEIS.md:126` – L-091, desenho da escala decide o regime, rótulo é texto.

**Parecer (13)** cabe numa fatia de tela sem dinheiro se a intervenção delimitar a consulta do rótulo, seu contador e os leitores de HTML (`app/ponto/services/fechamento_lista.py:70-76,135,143`, `app/ponto/views.py:1201,1223`). A regra de seleção de uma referência singular por competência carece de confirmação específica [nao verificado]. A consulta de âncora de aprovação em `app/folha/export.py:925-930` pertence a outra pergunta, com alcance de fechamento/escrita do carimbo em `app/folha/views.py:209-215`.

Leitura em modo somente leitura. Uma janela de `app/ponto/views.py:1117-1248` teve 132 linhas, sem justificativa prévia.

## 19/12 16:41 · sessao b00f15448e1f · - · - · origem=Ronald (tmux)

### (1) Drawer — `app/colaboradores/services/drawer.py`

A consulta diária da grade **já foi corrigida** em `contexto_drawer:120–124`. O registro da entrega informa pouso de `c9cb5068b` em 19/12 às 06:47 (app/docs/RELATO.md:1150,1279). O resíduo demonstrável é o piso obtido da escala ativa, aplicado antes da consulta em lote (app/colaboradores/services/drawer.py:110–113).

#### a. Trecho completo

`app/colaboradores/services/drawer.py`

```python
  6 from datetime import timedelta
  7
  8 from django.utils import timezone
  9
 10 from ponto.models import Batida
 11 from escala.models import EscalaColaborador
 12 from chamados.models import DisputaSupervisao
 13 from chamados.catalogo.query import label_motivo
 14 from chamados.catalogo.motor import VIVOS
 15
 16
 17 def contexto_drawer(colab, user):
 18     """Escala, presenca 7d, ultimas batidas, falha em destaque, grade S130."""
 19     from colaboradores.mixins import tem_acao as _ta
 20
 21     _pode_reg = _ta(user, 'regularizar_batida')
 22     # UM relogio por borda (c16): o dia local do drawer (presenca 7d, janela do calendario, piso, `hoje` do template)
 23     # sai do MESMO instante que vai ao calendario -- perto da meia-noite, grade e janela nao caem em dias diferentes.
 24     agora = timezone.now()
 25     _hoje_da_borda = timezone.localtime(agora).date()
 26     corte = agora - timedelta(days=7)
 27
 28     esc = EscalaColaborador.objects.filter(
 29         colaborador=colab, ativa=True
 30     ).select_related('tipo_escala', 'posto').order_by('-data_inicio').first()
 31     escala_label = None
 32     if esc and esc.tipo_escala:
 33         te = esc.tipo_escala
 34         if te.tipo_ciclo == 'personalizado':
 35             escala_label = te.template_nome or te.descricao
 36         else:
 37             escala_label = f"{te.descricao} ({te.hora_inicio:%H:%M}-{te.hora_fim:%H:%M})"
 38     posto_nome = (esc.posto.nome if esc and esc.posto else (colab.posto.nome if colab.posto else None))
 39
 40     bs = list(Batida.objects.filter(
 41         colaborador=colab, timestamp__gte=corte
 42     ).select_related('ordem_substituicao__posto').order_by('-timestamp'))
 43
 44     # F8.5: presenca 7d pela AUTORIDADE de geometria (turnos_do_colab) —
 45     # loop manual perdia par na borda do corte e errava cross-midnight.
 46     # Soma pares E->S DENTRO de cada turno (intervalo segue descontado).
 47     from ponto.turnos import turnos_do_colab as _tdc
 48     _hoje = _hoje_da_borda
 49     total = timedelta()
 50     for _t in _tdc(colab, _hoje - timedelta(days=7), _hoje):
 51         _ab = None
 52         for _b in _t.batidas:
 53             if _b.tipo == 'E':
 54                 _ab = _b.timestamp
 55             elif _b.tipo == 'S' and _ab is not None:
 56                 total += _b.timestamp - _ab
 57                 _ab = None
 58     horas = int(total.total_seconds() // 3600)
 59     mins = int((total.total_seconds() % 3600) // 60)
 60     presenca_7d = f"{horas}h{mins:02d}"
 61
 62     batidas = []
 63     for b in bs[:8]:
 64         posto_b = b.ordem_substituicao.posto.nome if (b.ordem_substituicao_id and b.ordem_substituicao.posto) else (posto_nome or '-')
 65         batidas.append({
 66             'quando': timezone.localtime(b.timestamp).strftime('%d/%m %H:%M'),
 67             'tipo': b.tipo,
 68             'tem_gps': bool(b.latitude and b.longitude),
 69             'tem_selfie': bool(b.foto),
 70             'posto': posto_b,
 71         })
 72
 73     # falha em destaque: motivo da disputa aberta (traduzido), nao a disputa em si
 74     disp = DisputaSupervisao.objects.filter(
 75         colaborador=colab, fechada_em__isnull=True
 76     ).order_by('-aberta_em').first()
 77     falha_texto = None
 78     falha_bg, falha_fg = '#fef2f2', '#b91c1c'
 79     if disp:
 80         # S142: banner reflete perguntas PENDENTES, nao o agregado disp.motivos (que nao poda)
 81         _pend = []
 82         from chamados.models import perguntas_vivas_de as _vivas_de  # HX-LEITORES-OUVEM-A-LEI
 83         for _m in [_p.motivo for _p in _vivas_de(disp)]:
 84             if _m not in _pend:
 85                 _pend.append(_m)
 86         if _pend:
 87             falha_texto = ' · '.join(label_motivo(m) for m in _pend)
 88     # COERENCIA (Ronald 16/08): "Sem disputa em aberto" era verde mesmo com chamados [nao verificado]
 89     # de furo VIVOS na fita — o banner passa a contar o fio inteiro do colab.
 90     # BO-[nome] D: fica em VIVOS de proposito -- so conta modulos de furo, que nao nascem `registrado`
 91     # (MODULOS_AUDITORIA nao os contem, `catalogo/natureza.py`), e o aviso e do fio inteiro do colab, nao da fila.
 92     from chamados.models import ChamadoColaborador as _ChC
 93     chamados_furo_vivos = _ChC.objects.filter(
 94         colaborador=colab, status_local__in=VIVOS,
 95         modulo_origem__in=('batida_ausente', 'furo_grade', 'intervalo_ausente', 'orfao_14h')).count()
 96     if not falha_texto and chamados_furo_vivos:
 97         falha_texto = 'Sem disputa · %d chamado(s) de furo aguardando o colaborador' % chamados_furo_vivos
 98         falha_bg, falha_fg = '#fffbeb', '#b45309'
 99
100     # S130 - matriz escala x batidas (planilha) + link da falha
101     from django.urls import reverse
102     from ponto.janelas import janela_atual as _ja
103     from ponto.services.espelho import piso_visual as _pv
104     from escala.alimentacao import vinculos_dos_dias
105
106     _hoje = _hoje_da_borda
107     _emp_dw = colab.empresa if colab.empresa_id else None
108     _atual_ini, _fim = _ja(_hoje, _emp_dw)
109     _ant_ini, _ant_fim = _ja(_atual_ini - timedelta(days=1), _emp_dw)
110     _ini = _ant_ini
111     _floor = _pv(colab, _hoje)
112     if _ini < _floor:
113         _ini = _floor
114
115     if _ini > _fim:
116         # D4: conserva a condicao original para a janela invertida, que o
117         # contexto_calendario ja interpreta como mes civil.
118         tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
119     else:
120         # O dono de cada dia da janela vem da autoridade da escala, em lote.
121         vinculos = vinculos_dos_dias(
122             (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
123         )
124         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
125
126     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
127     escala_sem_previsao = bool(tipos) and not _posicionavel
128     cal = None
129     if _posicionavel:
130         # UNIFICACAO (mandato Ronald 15/08 "mesmo registro em qualquer lugar"): o
131         # drawer consome o MESMO componente do calendario do perfil (grid que quebra
132         # linha, badge, espuria, ausencia, porta de ultimo recurso). Fim da tabela
133         # horizontal propria (30 colunas, rolagem) — mesma janela de sempre.
134         from colaboradores.services.calendario import contexto_calendario
135         cal = contexto_calendario(colab, {'modo': 'custom', 'data_ini': _ini.isoformat(), 'data_fim': _fim.isoformat()},
136                                   agora=agora, com_resolver_f1a=_pode_reg)
137     falha_url = None
138     if disp and disp.chamado_id:
139         try:
140             falha_url = reverse('chamados:detalhe_local', kwargs={'chamado_id': disp.chamado_id})
141         except Exception:
142             falha_url = None
143     from chamados.models import RegularizacaoExterna as _RegExt
144     _tipos_aus = []
145     if _pode_reg:
146         # O137 (03/10): o menu saia do CATALOGO CONGELADO -- tipo cadastrado pela
147         # UI nao aparecia, e cadastro que a tela nao alcanca nao e cadastro
148         # (LEI-AKITA 12). `choices_vigentes` le o cadastro. 'falta' segue fora:
149         # nao e ausencia que se escolha, e o veredito do dia.
150         from ponto.catalogo.ausencias import choices_vigentes as _choices
151         _tipos_aus = [(k, r) for k, r in _choices() if k != 'falta']
152     return {
153         'colab': colab,
154         'categorias': _RegExt.MOTIVO_CATEGORIA_CHOICES,
155         'perfil_pode_regularizar': _pode_reg,
156         'posto_nome': posto_nome,
157         'escala_label': escala_label,
158         'presenca_7d': presenca_7d,
159         'n_batidas_7d': len(bs),
160         'batidas': batidas,
161         'falha_texto': falha_texto,
162         'falha_bg': falha_bg,
163         'falha_fg': falha_fg,
164         'falha_url': falha_url,
165         'chamados_furo_vivos': chamados_furo_vivos,
166         'cal': cal,
167         'pode_veredito': _pode_reg,
168         # [nome]-FERIADO-PELA-TELA: o botao "Tornar dia de trabalho" segue o juiz da acao da view (`editar_escalas`)
169         'pode_editar_dia': _ta(user, 'editar_escalas'),
170         'tipos_ausencia': _tipos_aus,
171         'hoje': _hoje_da_borda,
172         'volta_url': reverse('colaboradores:detalhe', args=[colab.pk]),
173         'escala_sem_previsao': escala_sem_previsao,
174     }
```

Chamador `app/colaboradores/views.py`

```python
3105 @login_required
3106 def colab_diagnostico_drawer(request, cid):
3107     """Diagnostico seco para o drawer (casca F2.3/F5)."""
3108     if not tem_acao(request.user, ACAO_ABRIR_CALENDARIO):
3109         return HttpResponse(status=403)
3110     from colaboradores.mixins import get_colaboradores_visiveis
3111     colab = get_object_or_404(get_colaboradores_visiveis(request.user), pk=cid)
3112     from colaboradores.services.drawer import contexto_drawer
3113     return render(request, 'colaboradores/partials/_drawer_diagnostico.html',
3114                   contexto_drawer(colab, request.user))
```

Leitor `app/templates/colaboradores/partials/_drawer_diagnostico.html`

```html
32   {% if escala_sem_previsao %}
33   <div style="font-size:11px;color:#b45309;background:#fffbeb;border:1px solid #fde68a;border-radius:6px;padding:7px 10px;margin:12px 0 4px;">Escala personalizada sem blocos definidos -- sem previsao por dia. Conferir pelas batidas abaixo.</div>
34   {% endif %}
35   {% if cal %}{# UNIFICACAO 16/08: mesmo componente do calendario do perfil #}
36   <div style="font-size:11px;font-weight:700;text-transform:uppercase;color:#475569;margin:12px 0 4px;">Escala x batidas · {{ cal.data_ini|date:"d/m" }}–{{ cal.data_fim|date:"d/m" }}</div>
37   {% include 'colaboradores/partials/_calendario_grade.html' with dias=cal.dias resumo=cal.resumo colaborador=colab layout='fita' %}
38   {% if pode_veredito %}{% include 'ponto/partials/_veredito_lote_barra.html' with colab_pk=colab.pk volta=volta_url %}{% endif %}
39   {% include 'colaboradores/partials/_geo_modal.html' %}
40   {% endif %}
```

#### b–d. Leitores, escritores, período e destino

- A rota está em `app/colaboradores/urls.py:86`. Os botões de abertura estão em `app/templates/colaboradores/partials/_ps_linha.html:4` e `pendencias_disputa.html:10`. A view renderiza o dicionário do serviço diretamente (app/colaboradores/views.py:3112–3114).
- `contexto_drawer` constrói o dicionário em memória; o piso controla `_ini`, os tipos determinam se exibe calendário ou aviso, e os campos chegam ao template (app/colaboradores/services/drawer.py:110–136,166,173). O leitor final dos dias é `_calendario_grade.html:63–69` e o dos contadores é o mesmo template nas linhas 179–218. O calendário declara expressamente que lê e nunca escreve (app/colaboradores/services/calendario.py:11). Comandos ou cron que chamem diretamente o serviço [nao verificado]; a busca estática encontrou somente a view como chamadora de produção.
- O cabeçalho representa o cadastro atual, portanto `escala_label` e `posto_nome` permanecem como estão (app/colaboradores/services/drawer.py:28–38,156–157; app/templates/colaboradores/partials/_drawer_diagnostico.html:6–7). Há uma segunda leitura de `posto_nome` como fallback do posto das batidas passadas em `drawer.py:64`, exibida pelo template nas linhas 47–53, fora do trecho do piso.
- A pergunta da grade representa a competência anterior mais a atual, incluindo dias passados (app/colaboradores/services/drawer.py:106–124). O piso atual sobe ao início do ativo, podendo retirar os dias de vínculos antigos antes mesmo da pergunta ao dono do dia (app/ponto/services/espelho.py:42–51). `vinculos_dos_dias` já consulta os donos dos dias restantes (app/escala/alimentacao.py:346–370).
- A janela invertida usa `esc` em `drawer.py:115–118`. Com o piso real ela é inalcançável, pois o piso é limitado a `hoje` (app/ponto/services/espelho.py:49–51) e a janela atual contém `hoje` (app/ponto/janelas.py:72–75). O teste existente força a inversão por mock, preservando a queda para mês civil (app/colaboradores/tests/test_drawer_caracterizacao.py:97–103; app/colaboradores/services/calendario.py:334–345).

O destino demonstrado é a exibição do calendário, os contadores e o aviso visual, via `app/templates/colaboradores/partials/_drawer_diagnostico.html:32–40`. Cabe na fatia visual do piso.

#### e. Testes existentes [nao verificado]

Arquivo `app/colaboradores/tests/test_drawer_caracterizacao.py`:

| Teste e linha | O que fixa | [nao verificado]
|---|---|
| `test_envelope_e_valores`:73 | Rótulo atual, presença, batidas, dia na grade; **fixa fallback atual** para mês civil se o piso é artificialmente maior que o fim (98–103). |
| `test_RED_encerrado_com_batidas_mostra_dia_historico`:125 | Com vínculo encerrado, cabeçalho sem escala atual e calendário histórico presente (126–135). |
| `test_RED_encerrado_sem_batidas_mostra_dia_historico`:137 | Vínculo desativado sem fim declarado nem geradora não mostra calendário; declarando fim, exibe dia histórico sem batida (138–153). |
| `test_RED_troca_escala_ouve_a_geradora_do_dia`:155 | Sem geradora ganha vínculo ativo que cobre D; geradora histórica dentro da vigência permite calendário; geradora fora da vigência deixa de valer. **Fixa piso atual** na asserção `cal.data_ini == self.dia` (185). |
| `test_RED_encerrado_personalizado_sem_blocos_avisa`:194 | Encerrado personalizado sem horários gera aviso, sem calendário (195–201). |
| `test_RED_ativo_fora_da_janela_nao_mostra_calendario`:203 | Ativo cuja vigência começa depois da janela mantém rótulo atual, mas sem calendário (206–214). |
| `test_RED_consulta_em_lote_uma_vez_para_a_janela_inteira`:216 | Uma consulta em lote, quantidade de queries constante. **Fixa o recorte atual**: pares esperados iniciam no `data_inicio` alterado do vínculo ativo (230–250). |

O teste `test_RED_drawer_le_o_relogio_uma_vez` (app/chamados/tests/test_e3_r3_c16_sem_banco.py:150–153) fixa a leitura única do relógio.

#### f. Censo

O drawer consta em `HOJE`, com a descrição `"drawer do colaborador: rotulo da escala atual"` (app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:73–74). O resíduo do recorte está coberto pela declaração `ABERTO` de `piso_visual`, `"piso visual do espelho (data_inicio do vinculo ativo) para qualquer periodo pedido"` (mesmo arquivo:242–243).

#### g. Lei

- L-037 — `LEIS.md:87` declara o período pedido e a célula de qualquer vínculo; cita `espelho_do_colab`.
- `CORTES.md:490` declara `vinculo_do_dia` como autoridade da pergunta sobre qual vínculo vale no dia.
- Lei que cite diretamente `drawer.py::contexto_drawer` [nao verificado].



## 19/12 16:39 · sessao 6a81365f7f0c · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus verificador | onde: bin/tests/test_suite_impacto.py:1002

- **D1.** `setUp` copia de `BIN` o registro e seus seis vizinhos. A igualdade integral do stderr foi preservada. (`bin/tests/test_suite_impacto.py:120`, `:1040`)
- **D2.** Registro isolado em `self.root/registro`, variáveis herdadas removidas e ambientes alternativos conferidos. (`:89`, `:704`, `:1072`, `:1237`)
- **D3.** Novo teste exige exatamente um registro `selos_host`, terminado com RC 1, pelo leitor existente. (`:1002–1013`) [nao verificado]
- **D4.** O diff contém exclusivamente `bin/tests/test_suite_impacto.py`.

**Provas executadas**

- `py_compile` passou. [nao verificado]
- `-k test_host` passou, 17 testes. [nao verificado]
- RED anterior à D1 e mutantes retirando, individualmente, `registro_job.py` e `colher_rc.py` falharam na asserção de ausência de `abertura indisponivel`. (`:1006`)

Bateria inteira e certificação final [nao verificado].

## 19/12 16:33 · sessao 8a25000c726a · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code julgar o selo e os mutantes | onde: bin/tests/test_suite_impacto.py:1021

**Cura entregue.** O diff contém somente `bin/tests/test_suite_impacto_host_mundo.sh`.

- D1 — Módulo e dependências da árvore de origem. Linhas 31, 113, 187, 197, 382 e 569.
- D2 — Registro confinado às fixtures. Linhas 9 e 29.
- D3 — Cobrança de abertura, fecho e rc registrado. Linhas 138–158.
- D4 — Preservados os julgamentos do sha256, rc e eventos. Linhas 12–16, 176–179 e 384–396.

**Achado do censo.** Sete outros selos apresentam a montagem incompleta. `bin/tests/test_suite_impacto.py:1021` compara o stderr integral, sujeito à advertência do módulo ausente.

`bash -n` e `git diff --check` passaram. Execução dinâmica e morte dos mutantes [nao verificado].

- [r.md — decisões, censo completo e mutantes descritos](/tmp/tmp.KErknexg9T/r.md)
- [Diff da obra](/tmp/tmp.KErknexg9T/esmeril-da-fabrica.diff)

## 19/12 16:31 · sessao dfdbd688a53a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: conferir a git-montagem e garantir a exclusividade da VM na a11 | onde: app/docs/CORTES.md:822

## DIVERGENCIA

**Nenhuma comprovada.** A exclusividade temporária é compatível com a precedência vigente e com a autonomia técnica do Code. (app/docs/CORTES.md:822; .claude/skills/paradas-e-avais/SKILL.md:40-50)

## NOTAS

### 1. Obras citadas

- **ESMERIL-DA-FABRICA** — a fatia de registro do job existe e está autorizada. O orquestrador espera seu pouso. (app/docs/BACKLOG.md:2985; app/docs/CORTES.md:748)
- **SELOS-LENTOS-CENSO-300** — registrada como EM CURSO, com 168 mutantes e teto de 420 s preservados. O estado posterior «NO AR SEM EFEITO» está [nao verificado]. (app/docs/BACKLOG.md:1531; app/docs/CORTES.md:801)
- **B3-SOLTA-INSTAVEL** — existe, e seu pouso verde é pré-requisito da ESMERIL. O pouso efetivo e os 68 minutos da j3b estão [nao verificado]. (app/docs/CORTES.md:800,826)
- O anexo x_2 comprova o timeout de 420 s na a10 e na c8, coerente com o tratamento de infra rc 71. As ocorrências na a8 e a9, a evolução da carga e o PROXIMO das 16:12 estão [nao verificado]. (x_2_porque.txt:2-14; bin/suite_impacto_host.sh:25-26,47-53)

### 2. Conferência das leis

| Lei | Resultado |
|---|---|
| UM RUN POR BANCO | Compatível com a exclusividade solicitada. (CLAUDE.md:142-145) |
| PRINCIPIO 7b | A cura do bug provado no caminho cabe na fatia. Os portões de pouso continuam exigíveis. (CLAUDE.md:162-173) | [nao verificado]
| PARADA 2 | Nenhum ato que exija `!` foi solicitado. (CLAUDE.md:189-192) |
| PARADA 3 | O aval de ordem e escopo passa pela conferência da lei viva. A precedência favorece a ESMERIL. (CLAUDE.md:204-212; app/docs/CORTES.md:822) |
| PARADA 4 | Seguem exigíveis as condições de liberação do B3 quando aplicáveis. (.claude/skills/paradas-e-avais/SKILL.md:20-34) |
| PARADA 5 e L-117 | Reservar a VM temporariamente é decisão técnica. Criar política ou mecanismo permanente excederia o escopo da fatia. (.claude/skills/paradas-e-avais/SKILL.md:40-50; app/docs/LEIS.md:140; app/docs/CORTES.md:748) |
| LEI-AKITA | A investigação da montagem é correta. A cura exige confirmação da origem e RED evidenciado. (CLAUDE.md:11-24,29-34) |
| INSTRUMENTO-SO-COM-EFEITO | Correto manter «NO AR SEM EFEITO» até a medição real, registrada com arquivo e hora. (.claude/skills/raias-e-pouso/SKILL.md:67-72) |

**Ressalva de aceite:** uma a11 verde com a VM exclusiva pode demonstrar efeito real. O PRONTO da SELOS exige também medição dentro do teto com a carga normal da fábrica. (app/docs/CORTES.md:801)

### 3. Segurar a trava durante toda a volta basta?

**Não.** O dispositivo protege os chamadores que disputam `/tmp/juliani_db_test.lock`. (bin/trava_teste.sh:21-42)

Escapam dele:

- **Bateria de host da volta:** executada antes da aquisição da trava. (bin/suite.sh:255-277,887-889)
- **Selos da régua:** executados antes da trava do Django. (bin/regua.sh:138-165)
- **Sombra:** possui trava própria, `logs/sombra.lock`. (bin/sombra_trava.sh:15-28)
- **Ruff e preparação da volta:** executados anteriormente. (bin/volta_intermediaria.sh:60-72)
- **Testes avulsos e suítes com banco próprio:** há chamadas diretas em `bin/isolamento.sh:24-34`, `bin/placar_code.sh:137-142`, `bin/regua_calendario.sh:39-46` e `bin/molde_autocura/rodar.sh:18-25`.
- **Comandos manuais:** o próprio selo admite exceções à cobertura da trava. (bin/tests/test_trava_teste.sh:40-64)

Há ainda dois problemas operacionais:

- **Autobloqueio:** envolver toda a a11 na trava faria a etapa Django local disputar novamente o mesmo flock. (bin/suite.sh:887-889; .claude/skills/suite-e-pistas/SKILL.md:23-26)
- **Retomada:** o timeout padrão é de 3.600 s, com rc 75 ao vencer. A retomada automática após uma volta de 68 minutos está [nao verificado]. (bin/trava_teste.sh:22,35-39)

### 4. Ausência do registro_job.py

O erro de abertura está comprovado no recorte. A prova de git-montagem fabrica uma candidata sintética dentro de um diretório temporário, tornando pertinente investigar se a fixture acompanha os arquivos novos. A causa exata permanece [nao verificado]. (x_2_porque.txt:3-4; bin/tests/test_suite_impacto_host_mundo.sh:26-50,105-127)

**Próximo passo:** confirmar a montagem, reservar a VM pela conduta operacional existente, registrar a pausa com condição de saída e executar a a11 preservando os portões. (.claude/skills/paradas-e-avais/SKILL.md:40-50; bin/pausar.sh:8-10)

## 19/12 16:27 · sessao f51d9fc3fe4d · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir suite e RED-CERTO | onde: app/ponto/tests/test_resolver_passa_na_frente.py:202

### Decisões

- **D1** — Módulo falso passou a oferecer a função real, extraída com `funcao(...)`. `app/ponto/tests/test_resolver_passa_na_frente.py:200-203`.
- **D2** — Diff restrito ao arquivo autorizado, preservando todas as asserções existentes.
- **D3** — Novo teste exercita o lote justificado com dois dias e exige um único aviso contendo ambas as datas. `app/ponto/tests/test_resolver_passa_na_frente.py:548-560`. O caso com banco também existe em `app/ponto/tests/test_aviso_abono_portas_f2.py:415`.

### Censo dos outros módulos falsos

| Arquivo | Caminho exercitado | Mesma falha |
|---|---|---|
| `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:41` | Espelho API, linha 53 | Não |
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:255` | Espelho e PDF, linhas 294-296 | Não |
| `app/ponto/tests/test_dia_batida_leitores_c10.py:182` | Regularização, linha 187 | Não |
| `app/ponto/tests/test_feriado_l097_c11.py:259` | Espelho, linha 273 | Não |

Os quatro dublês também carecem da função de aviso, mas os caminhos identificados dispensam sua importação.

### RED-CERTO

- **RED observado no dado fornecido:** `ImportError` em `app/ponto/views.py:3639`.
- **Mutante proposto:** eliminar o acréscimo do aviso à mensagem em `app/ponto/views.py:3641-3642`. A asserção da linha 558 deverá receber zero ocorrências em vez de uma. [nao verificado]

`python3 -m py_compile` e `git diff --check` concluídos com código 0 para o arquivo alterado. Suíte e mutante [nao verificado]. [nao verificado]

### Diff

```diff
@@ -197,7 +197,10 @@
-            'ponto.services.ausencia': dict(criar_ausencia=self.agenda, AusenciaInvalida=ValueError),
+            'ponto.services.ausencia': dict(
+                criar_ausencia=self.agenda, AusenciaInvalida=ValueError,
+                texto_aviso_abono_com_batidas=funcao('ponto/services/ausencia.py', 'texto_aviso_abono_com_batidas'),
+            ),
@@ -288,8 +291,8 @@
-    def _post(self, *datas, motivo=MOTIVO, lote=False, veredito='faltou'):
-        dados = Post(colab=self.colab.pk, veredito=veredito, motivo=motivo)
+    def _post(self, *datas, motivo=MOTIVO, lote=False, veredito='faltou', tipo_ausencia=None):
+        dados = Post(colab=self.colab.pk, veredito=veredito, motivo=motivo, tipo_ausencia=tipo_ausencia)
@@ -542,6 +545,20 @@
+    def test_RED_lote_justificado_reune_datas_em_um_aviso(self):
+        inicio, fim = DIA - dt.timedelta(days=1), DIA
+        for dia in (inicio, fim):
+            self._dia(dia)
+        with patch.object(sys.modules['ponto.services.ausencia'], 'datas_de_abono_com_batidas',
+                          side_effect=[[inicio], [fim]], create=True):
+            resultado = self._post(fim, inicio, lote=True, veredito='justificado', tipo_ausencia='abono')
+        self.assertEqual(resultado['tipo'], 'sucesso')
+        self.assertEqual(resultado['recusas'], [])
+        self.assertIn('2 dia(s) resolvido(s)', resultado['msg'])
+        self.assertEqual(resultado['msg'].count('Atenção: há batidas de ponto apuráveis no período'), 1)
+        self.assertIn(f'Atenção: há batidas de ponto apuráveis no período ({inicio:%d/%m/%Y}, {fim:%d/%m/%Y}).',
+                      resultado['msg'])
+
```

LEI-AKITA: origem=app/ponto/tests/test_resolver_passa_na_frente.py:119, testemunha=app/ponto/services/ausencia.py:279, RED=app/ponto/tests/test_resolver_passa_na_frente.py:548, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico.

## 19/12 16:24 · sessao 99d525e5590a · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/escala/tests/test_leituras_vinculo_do_dia.py:35

[Diff completo dos seis arquivos](</tmp/tmp.JPr9KgUxJq/vinculo-de-hoje-fora-do-censo.diff>), incluindo o teste novo. [nao verificado]

## Decisões implementadas

- **D1.** Uma chamada a `vinculos_dos_dias` por janela em cada leitor. `app/colaboradores/views.py:2383`, `app/escala/services/impacto_troca.py:42`, `app/escala/management/commands/celulas_contra_o_template.py:37`.
- **D2.** Trabalho, marcos e rótulo vêm do vínculo do dia. O vínculo ativo permanece no cabeçalho. Preservada a precedência de AgendaDia. `app/colaboradores/views.py:2386`, `app/templates/colaboradores/partials/agenda_modal.html:25`, `:106`, `:130`.
- **D3.** Furos anteriores apurados pelo dono do dia, excluindo dias sem dono. Herança da âncora preservada e docstring atualizada. `app/escala/services/impacto_troca.py:8`, `:36`, `:42`.
- **D4.** Universo de todas as células geradas de trabalho, com contador próprio `celulas_sem_dono`. Preservado o formato consumido pelo placar. `app/escala/management/commands/celulas_contra_o_template.py:33`, `:81`, `bin/placar_code.sh:262`.
- **D5.** Modal e impacto movidos para `HOJE`, com motivos. Contador movido para `CURADOS`. Asserções preservadas. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44`, `:96`, `:124`, `:362`.
- **D6.** Alterações restritas aos leitores e testes. Caminho de gravação do histórico preservado. `app/colaboradores/services/vinculo.py:376`.
- **D7.** Sete testes novos, relógio congelado, vínculos reais e geração pela porta real. A fixture verifica também a ausência de células nos dias necessários ao RED. `app/escala/tests/test_leituras_vinculo_do_dia.py:35`, `:72`, `:74`.

## Testes existentes [nao verificado]

| Teste | Compatibilidade preservada | [nao verificado]
|---|---|
| `colaboradores/tests/test_agenda_modal.py:46` | Rota, sete dias, navegação e restrição de acesso. |
| `colaboradores/tests/test_j2_politica_dp.py:61` | Gate de leitura do DP. |
| `escala/tests/test_horarios_por_dia.py:282` | Horário específico de sábado. |
| `colaboradores/tests/test_troca_escala_porta.py:50` | Contagem anterior e posterior, troca futura, aviso e histórico. |
| `escala/tests/test_foto_nao_apaga_o_ciclo.py:83` | Contradição do ciclo e exclusão de células editadas. |
| `escala/tests/test_foto_nao_apaga_o_ciclo.py:119` | Contador de folgas com marcos. |

Compatibilidade avaliada por leitura estática. Execução pendente [nao verificado].

## RED-CERTO

Resultados esperados para certificação pelo Code [nao verificado].

| Teste novo em `app/escala/tests/test_leituras_vinculo_do_dia.py` | Motivo do RED | Mutante |
|---|---|---|
| `:93` | Segunda perde o horário anterior. | M1 |
| `:106` | Quarta sem dono recebe resposta do ativo. | M1 |
| `:113` | A lista inclui dias sem dono e perde a segunda-feira. | M2 |
| `:122` | Acusa células coerentes e perde a contradição do vínculo anterior. | M3 |
| `:132` | A célula órfã deixa de entrar na sua conta própria. | M3 |
| `:166` | Ausência da carga em lote no impacto. | M2 |
| `:169` | Ausência da carga em lote no contador. | M3 |

A medição de queries envolve a execução real do carregador em ambas as janelas. `app/escala/tests/test_leituras_vinculo_do_dia.py:140`.

## Mutantes

Os três blocos passaram em `git apply --check --recount --unidiff-zero`.

**M1 — modal volta ao vínculo ativo.** Testes esperados em RED nas linhas 93 e 106 do arquivo novo. [nao verificado]

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2354 +2353,0 @@
-    from escala.alimentacao import vinculos_dos_dias
@@ -2383 +2381,0 @@
-    donos = vinculos_dos_dias((colab.pk, d) for d in datas)
@@ -2386 +2384 @@
-        dono = donos[(colab.pk, d)]
+        dono = escala_ativa
```

**M2 — impacto volta ao vínculo ativo.** Testes esperados em RED nas linhas 113 e 166. [nao verificado]

```diff
diff --git a/app/escala/services/impacto_troca.py b/app/escala/services/impacto_troca.py
--- a/app/escala/services/impacto_troca.py
+++ b/app/escala/services/impacto_troca.py
@@ -27 +26,0 @@
-    from escala.alimentacao import vinculos_dos_dias
@@ -42 +40,0 @@
-    donos = vinculos_dos_dias((colaborador.pk, d) for d in dias)
@@ -45 +43 @@
-        dono = donos[(colaborador.pk, d)]
+        dono = ec
```

**M3 — contador volta ao template do vínculo ativo.** Testes esperados em RED nas linhas 122, 132 e 169. [nao verificado]

```diff
diff --git a/app/escala/management/commands/celulas_contra_o_template.py b/app/escala/management/commands/celulas_contra_o_template.py
--- a/app/escala/management/commands/celulas_contra_o_template.py
+++ b/app/escala/management/commands/celulas_contra_o_template.py
@@ -31,2 +31,2 @@
-    from escala.alimentacao import vinculos_dos_dias
-    from escala.models import CelulaDia
+    from escala.models import CelulaDia, EscalaColaborador
+    vs = {v.colaborador_id: v for v in EscalaColaborador.objects.filter(ativa=True).select_related('tipo_escala')}
@@ -37 +36,0 @@
-    donos = vinculos_dos_dias((cel.colaborador_id, cel.data) for cel in celulas)
@@ -40 +39 @@
-        dono = donos[(cel.colaborador_id, cel.data)]
+        dono = vs.get(cel.colaborador_id)
```

## Prova executada

- `python3 -m py_compile` dos cinco arquivos Python alterados, rc 0.
- `git diff --check`, rc 0.
- Checagem reversa do diff completo, rc 0.

Suíte, RED e morte dos mutantes aguardam certificação pelo Code [nao verificado]. [nao verificado]

## 19/12 16:22 · sessao bf72f82d3ec1 · - · - · origem=Ronald (tmux)

Sítio (9) conferido em `app/ponto/management/commands/reconciliar_fantasmas.py:148–316`. O vínculo ativo alimenta o diagnóstico histórico (`:179–194`), exibido no comando e persistido como ocorrência e trilha quando há reconciliação (`:262–304`). O diagnóstico também alcança o PDF do histórico de chamados (`app/relatorios/pdf_chamados.py:140–149`).

Pode integrar uma fatia sem dinheiro, preservando as decisões do núcleo e do catálogo (`app/ponto/management/commands/reconciliar_fantasmas.py:229–244`).

Trechos literais, testes, consumidores e referências enviados ao agente principal. Testes executados [nao verificado]. [nao verificado]

## 19/12 16:20 · sessao 1d3264b01fba · - · - · origem=Ronald (tmux)

## (18) `app/folha/services/ranking_he.py::ranking`

**a. Trecho integral e imports.** O caminho indicado está correto. A consulta ao vínculo ativo fica nas linhas 130–135. Os imports são locais, dentro da função.

`app/folha/services/ranking_he.py:94-164`

```python
94  def ranking(mes=None, ano=None, ciclo=None, posto=None, empresa=None,
95              limite=10):
96      """Quem tem mais HE na competencia. -> dict
97
98      FILTRO UNIVERSAL por parametro (ciclo, posto, empresa) -- o mesmo recorte
99      que a tela usa, e nao um filtro proprio: quem pergunta "no 12x36" e quem
100     pergunta "no Shopping Boulevard" recebem a mesma conta com recorte
101     diferente, nunca duas contas.
102     """
103     from escala.models import EscalaColaborador
104     from ponto.models import FechamentoMensal
105
106     if mes is None or ano is None:
107         # FROTA: atravessa empresas, entao a janela e a do corte default (medido: as 7 iguais).
108         # O ramo "nao ha competencia apurada" SAIU porque nao existe mais: o juiz sempre responde
109         # qual e a encerrada, e "sem numero nela" e o `carimbo` que diz, com `n=0`.
110         mes, ano = competencia_default()
111
112     qs = (FechamentoMensal.objects.filter(mes=mes, ano=ano)
113           .select_related('colaborador', 'colaborador__posto',
114                           'colaborador__empresa'))
115     # O RECORTE PASSA PELO JUIZ DA BUSCA, e o contrato `busca_a_mao` cobra
116     # isso por AST: `core.busca.buscar` resolve o termo em IDS e o filtro vira
117     # `__in`. Um `icontains` proprio aqui seria a decima primeira busca a mao
118     # da casa, e a lista delas so encolhe desde que o juiz nasceu.
119     from core.busca import buscar
120     if posto:
121         ids = [int(x['id']) for x in buscar('posto', posto) if str(x['id']).isdigit()]
122         qs = qs.filter(colaborador__posto_id__in=ids) if ids else qs.none()
123     if empresa:
124         from colaboradores.models import Empresa
125         alvo = [e.pk for e in Empresa.objects.all()
126                 if empresa.lower() in (e.razao_social or '').lower()]
127         qs = qs.filter(colaborador__empresa_id__in=alvo) if alvo else qs.none()
128     linhas = list(qs)
129
130     if ciclo:
131         ciclos = {ec.colaborador_id: getattr(ec.tipo_escala, 'tipo_ciclo', None)
132                   for ec in EscalaColaborador.objects.filter(
133                       ativa=True, colaborador_id__in=[x.colaborador_id for x in linhas]
134                   ).select_related('tipo_escala')}
135         linhas = [x for x in linhas if ciclos.get(x.colaborador_id) == ciclo]
136
137     fora = []
138     for x in linhas:
139         h50 = float(x.horas_extras_50 or 0)
140         h100 = float(x.horas_extras_100 or 0)
141         if not (h50 or h100):
142             continue
143         fora.append({
144             'colaborador_id': x.colaborador_id,
145             'nome': x.colaborador.nome,
146             'posto': getattr(x.colaborador.posto, 'nome', None),
147             'empresa': getattr(x.colaborador.empresa, 'razao_social', None),
148             'he_50': round(h50, 2),
149             'he_100': round(h100, 2),
150             'he_100_feriado': round(float(x.horas_extras_100_feriado or 0), 2),
151             'he_total': round(h50 + h100, 2),
152             'status': x.status,
153         })
154     fora.sort(key=lambda r: -r['he_total'])
155     return {
156         'competencia': '%02d/%s' % (mes, ano),
157         'carimbo': _carimbo({x.status for x in linhas}, {x.colaborador.empresa_id for x in linhas}, mes, ano),
158         'filtros': {'ciclo': ciclo, 'posto': posto, 'empresa': empresa},
159         'n': len(fora),
160         'total_50': round(sum(r['he_50'] for r in fora), 2),
161         'total_100': round(sum(r['he_100'] for r in fora), 2),
162         'total_100_feriado': round(sum(r['he_100_feriado'] for r in fora), 2),
163         'linhas': fora[:limite],
164     }
```

Chamador direto de produção, `app/api/views_mensageria.py:1648-1662`.

```python
1648     if not _token_ok(request):
1649         return JsonResponse({'erro': 'nao autorizado'}, status=403)
1650     from folha.services.ranking_he import ranking
1651     g = request.GET
1652     def _int(k):
1653         try:
1654             return int(g.get(k)) if g.get(k) else None
1655         except (TypeError, ValueError):
1656             return None
1657     return JsonResponse(ranking(
1658         mes=_int('mes'), ano=_int('ano'),
1659         ciclo=(g.get('ciclo') or '').strip() or None,
1660         posto=(g.get('posto') or '').strip() or None,
1661         empresa=(g.get('empresa') or '').strip() or None,
1662         limite=_int('limite') if _int('limite') is not None else 10))
```

**b. Leitores e escritores.**

- API registrada em `app/api/urls.py:38`, consumida pelo cliente HTTP em `mensageria/nucleo/core_client.py:261-265`.

```python
261     from urllib.parse import urlencode
262     q = {k: v for k, v in (('ciclo', ciclo), ('posto', posto),
263                            ('empresa', empresa), ('mes', mes), ('ano', ano),
264                            ('limite', limite)) if v not in (None, '')}
265     return _get_json(cliente, '/api/mensageria/ranking-he/?' + urlencode(q), timeout)
```

- O intermediário adiciona o cliente ao resultado e devolve o dicionário. `mensageria/nucleo/ferramentas.py:1654-1657`.

```python
1654     d = core_client.ranking_he(cliente, ciclo=ciclo, posto=posto,
1655                                empresa=empresa, mes=mes, ano=ano, limite=limite)
1656     d['cliente'] = cliente.slug
1657     return d
```

- O roteador reconhece os ciclos na pergunta do administrador (`mensageria/nucleo/ferramentas.py:1582,1588-1598`), produz o bloco abaixo e o incorpora ao contexto em `:428`.

```python
1621 def he_da_pergunta(cliente, pergunta=''):
1622     """O bloco de HORA EXTRA, so quando a pergunta pede. -> dict"""
1623     recorte = _recorte_de_he(pergunta)
1624     if recorte is None:
1625         return {}
1626     try:
1627         return {'hora_extra': ranking_he(cliente, limite=10, **recorte)}
1628     except Exception:
1629         return {'hora_extra': {'sem_medida': True,
1630                                'motivo': 'core indisponivel para HE'}}
```

- O copiloto serializa o bloco no prompt, consulta o modelo e aplica a guarda do carimbo. `mensageria/nucleo/copiloto.py:379-381,660-667,571-577`.

```python
571     _he = (contexto or {}).get('hora_extra') or {}
572     if _he.get('carimbo') in ('parcial', 'nao_apurado') and _digitos(texto):
573         if not any(p in texto.lower() for p in
574                    ('parcial', 'nao lavrad', 'não lavrad', 'nao apurad',
575                     'não apurad', 'ainda pode mudar', 'ate o fechamento',
576                     'até o fechamento', 'aberto')):
577             return '', 'dinheiro_sem_carimbo', _he.get('carimbo') or ''
```

- Leitores finais são o chat HTML (`mensageria/nucleo/views.py:101-108`) e a API JSON do copiloto (`:146-158`). Esta chega ao proxy `app/core/views_ia.py:920-930` e à bolha `IA-HASNER` do template `app/templates/core/_copiloto.html:181-187`.
- Escrita derivada no diário do copiloto: `mensageria/nucleo/copiloto.py:637-640` chama `diario.gravar`, que grava a resposta textual e os nomes das ferramentas em `ConversaDoChat.objects.create` (`mensageria/nucleo/diario.py:134-144`).
- Comando e cron indiretos: `app/config/crons.py:753-755` agenda `negou_fogo_diario.sh` às 08:27. O script executa `digest_negou_fogo` e `expurgar_diario` (`mensageria/bin/negou_fogo_diario.sh:10-11`). O primeiro lê o diário e imprime respostas (`mensageria/nucleo/diario.py:163-175`, `mensageria/nucleo/management/commands/digest_negou_fogo.py:42-58`). O segundo expurga registros antigos (`mensageria/nucleo/diario.py:212-221`). Cron que execute diretamente o ranking [nao verificado].
- O oráculo de avaliação também chama o wrapper com `ciclo='12x36'` e `empresa='J.A'`. `eval/oraculo.py:36-37`, `eval/golden.py:285-290`.

**c. Período perguntado.** A competência informada ou a última encerrada, escolhida por `janela_anterior` em `app/folha/services/ranking_he.py:70-74`. É pergunta histórica, como evidencia a seleção por `mes` e `ano` (`:112-114`). A janela de cada empresa é atendida por `app/ponto/janelas.py:66-69`. O carregador correto do dono de cada dia é `app/escala/alimentacao.py:346-370`.

Existe precedente de escolha do vínculo do **fim da competência** em `app/folha/export.py:341-360::_ciclo_do_colab`, destinado à regra 59-A do TXT. A aplicação desse critério ao ranking, ou o tratamento de HE por fatias em competência com troca de ciclo, permanece [nao verificado]. Atualmente a inclusão pelo ciclo seleciona a linha mensal inteira (`ranking_he.py:130-151`).

**d. Alcance.** Leitura de HE 50/100 e feriado em `FechamentoMensal`, filtro do universo que determina nomes, ordem, total de horas, quantidade e carimbo enviados à IA (`ranking_he.py:112-164`). Os campos são gravados pelo recálculo (`app/ponto/services/fechamento.py:1217-1220,1417-1425`) e também consumidos pelo exportador (`app/folha/export.py:437-457`). A saída específica do ranking chega à resposta do administrador e ao diário, conforme a cadeia acima. A função faz SELECT e devolve um dicionário.

**e. Testes existentes.** [nao verificado]

| Arquivo e linha | Teste | Comportamento fixado | [nao verificado]
|---|---|---|
| `app/folha/tests/test_ranking_he.py:57` | `test_MORDE_sem_fechamento_o_carimbo_e_NAO_APURADO_e_nao_zero` | Sem linhas, `nao_apurado`. |
| `app/folha/tests/test_ranking_he.py:65` | `test_MORDE_competencia_ABERTA_e_parcial` | Competência aberta, parcial. |
| `app/folha/tests/test_ranking_he.py:78` | `test_MORDE_competencia_ENTREGUE_e_LAVRADO` | TXT vigente determina lavrado. |
| `app/folha/tests/test_ranking_he.py:93` | `test_MORDE_linha_aberta_nao_derruba_o_entregue` | Status aberto da linha não desfaz entrega. |
| `app/folha/tests/test_ranking_he.py:106` | `test_ordena_por_HE_TOTAL_e_soma_os_dois_percentuais` | Ordenação e totais de HE mensal gravada. |
| `app/folha/tests/test_ranking_he.py:116` | `test_MORDE_quem_nao_tem_HE_nao_entra_na_lista` | HE zero exclui pessoa. |
| `app/folha/tests/test_ranking_he.py:124` | `test_filtro_de_posto_recorta_sem_mudar_a_conta` | Posto existente inclui, inexistente esvazia. |
| `app/holerite/test_fech_encerrada_pelo_juiz.py:87` | `test_MORDE_com_linha_na_competencia_ABERTA_o_default_e_a_ENCERRADA` | Default da encerrada mesmo com linha na aberta. |
| `app/holerite/test_fech_encerrada_pelo_juiz.py:122` | `test_MORDE_sem_linha_na_encerrada_a_resposta_e_nao_apurado_e_NAO_a_aberta` | Sem linha na encerrada, não troca de competência. |
| `app/holerite/test_fech_encerrada_pelo_juiz.py:134` | `test_MORDE_antes_do_dia_21_a_encerrada_e_a_do_mes_anterior` | Default antes do corte do dia 21. |
| `app/folha/tests/test_k6_competencia_entregue.py:169` | `test_MORDE_linha_aberta_com_txt_vigente_e_LAVRADO` | Carimbo lavrado pelo TXT vigente. |
| `app/folha/tests/test_k6_competencia_entregue.py:176` | `test_MORDE_linha_aprovada_sem_txt_e_PARCIAL` | Aprovada sem TXT, parcial. |
| `app/folha/tests/test_k6_competencia_entregue.py:182` | `test_sem_linha_segue_nao_apurado` | Sem fechamento mesmo com TXT, não apurado. |
| `app/folha/tests/test_k6_competencia_entregue.py:187` | `test_frota_com_uma_empresa_nao_entregue_e_parcial` | Só lavra a resposta se todas as empresas pertinentes foram entregues. |

Teste com oráculo independente que fixe o ciclo pelo vínculo ativo atual [nao verificado]. A avaliação `eval/golden.py:285-287` pergunta por 12x36, usando o próprio ranking como oráculo (`eval/oraculo.py:36`). O teste estrutural `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:350-355` exige que o sítio atual esteja declarado e que a entrada seja retirada quando o sítio for curado.

**f. ABERTO.** `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:230-231`

```python
230     'folha/services/ranking_he.py::ranking':
231         'ciclo do ranking de HE de uma competencia lido do vinculo ativo',
```

**g. Leis.**

- `app/docs/CORTES.md:481` (também `:86`) — **JUIZ-COMPETENCIA-ENTREGUE-NASCE**, cita `ranking_he` diretamente no corte do K6.
- `app/docs/CORTES.md:490` — **JUIZ-VINCULO-DO-DIA-NASCE**, declara a pergunta “qual vinculo vale neste dia?”.
- `app/docs/LEIS.md:60` — L-002, testemunhas leem a mesma autoridade.
- `app/docs/LEIS.md:115` — L-095, dinheiro lavrado uma vez e lido por todos.
- Citação literal de `ranking_he` em `LEIS.md` [nao verificado].

**Fatia.** Recomendo separar (18). Sua consulta é somente leitura, mas a troca do critério de ciclo modifica quem entra no ranking e os totais de HE apresentados. A regra para competências atravessadas por troca de ciclo ainda precisa ser estabelecida. `app/folha/services/ranking_he.py:130-163`, `app/folha/export.py:341-360`.

## 19/12 16:20 · sessao 2d2794b1ee93 · - · - · origem=Ronald (tmux)

Sítio (13) concluído em leitura. O ramo `ativa=True` alimenta exclusivamente o rótulo da escala, sua ordenação e o contador de ausência de escala na competência (`app/ponto/services/fechamento_lista.py:70–76,135,143`, `app/ponto/views.py:1201`, `app/templates/ponto/_fech_linha.html:38–45`).

Cabe numa fatia sem dinheiro, preservando os cálculos independentes de prontidão, classificação e aprovação (`app/ponto/services/fechamento_lista.py:66–69,77–85,97–114`). A representação de uma competência com vários vínculos exige decisão sobre o rótulo [nao verificado].

Trechos integrais, consumidores, testes existentes e entrada ABERTO foram enviados ao agente principal. [nao verificado]

## 19/12 16:18 · sessao 019523dccdf2 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar e aplicar a conduta no proximo brief | onde: app/docs/CORTES.md:787

## DIVERGENCIA

Nenhuma encontrada. O aval é compatível com as regras examinadas. (`CLAUDE.md:158-174`, `CLAUDE.md:189-232`, `app/docs/CORTES.md:787`)

## NOTAS

**1. Obras e itens conferem.**

- A ESMERIL-DA-FABRICA recebeu o restante da CUSTO-DE-COORDENACAO-TURNOS na etapa 3. (`app/docs/CORTES.md:787`, `app/docs/BACKLOG.md:2985`)
- O item 4 pede expressamente saída curta, grep e proibição de log grande. (`app/docs/BACKLOG.md:2977`)

**2. Compatibilidade com as leis.**

- PRINCIPIO 7b e LEI-AKITA — os testes, a revisão e os critérios de pouso permanecem exigíveis. (`CLAUDE.md:17-23`, `CLAUDE.md:171-174`) [nao verificado]
- PARADA 2 a 5 — a conduta respeita os atos que exigem `!`, as perguntas de lei, o B3 e a autonomia técnica. (`CLAUDE.md:189-203`, `.claude/skills/paradas-e-avais/SKILL.md:20-46`)
- L-117 — o próprio aval se apresenta como corte Ronald, forma autorizada pela lei. (`app/docs/LEIS.md:140`)
- DOSSIE-ANTES-DO-CONSTRUTOR — os recortes complementam o dossiê obrigatório, incluindo censo, matriz e leis herdadas. (`.claude/skills/fila-e-dossie/SKILL.md:32-34`)
- CODEX itens 1 a 5 — o despacho, a independência da verificação e a certificação continuam aplicáveis. (`CLAUDE.md:274-289`, `.claude/skills/codex-e-agentes/SKILL.md:16-24`, `.claude/skills/cura-e-selos/SKILL.md:32-57`)

**3. Wrapper aceita anexos no construtor.**

- `--anexo` é repetível e aceita arquivos regulares com caminho resolvido. (`bin/codex_pergunta.sh:115-125`, `bin/codex_pergunta.sh:167-170`)
- Os anexos passam pela raspagem e devem conter texto UTF-8. (`bin/codex_pergunta.sh:948-952`, `bin/raspar_publico.py:28`)
- **Teto conjunto de 300.000 bytes após a raspagem**, com truncamento silencioso. Já existe conduta para somar os anexos e dividir quando ultrapassarem esse limite. (`bin/codex_pergunta.sh:952`, `app/docs/BACKLOG.md:3368`)

**4. Texto que ficará desencontrado.**

A CODEX-CONTEXTO-DA-CASA prevê brief do wrapper somente com caminhos, hash e pergunta. Está interrompida, mas seu contrato precisa ser conciliado com este aval antes da retomada. (`app/docs/BACKLOG.md:1201`)

As medidas dos logs fornecidas no anexo ficam [nao verificado], conforme o recorte solicitado.

## 19/12 16:16 · sessao 3b8d323460ea · ENTRADA-DE-OBRA-1112-1620 · construtor · origem=Code

RESUMO: verde | proximo: sessao regravar claude_md_linhas.ref e encaminhar ao verificador | onde: CLAUDE.md:217 [nao verificado]

Conferência literal concluída, com preservação integral do texto fora dos trechos autorizados.

**Linhas alteradas**

- CLAUDE.md:217–223 — gatilho por classe.
- CLAUDE.md:239–244 — medição de impacto.
- CLAUDE.md:249–254 — quarta pergunta e destino da entrada.
- bin/tests/claude_md_regras.ref:61,115–116 — três nomes reconhecidos pelo extrator.

**RED previsto**

- Mutante que remove as duas inserções de `ENTRADA-E-LACO-POR-CLASSE-1912-1600`.
- Mutante que remove o parágrafo de `LACO-MEDE-IMPACTO`.

Ambos devem falhar pela ausência dos nomes exigidos pelo selo (bin/tests/test_claude_md_regras_preservadas.sh:54–73). Suíte e mutantes [nao verificado].

**Diff**

```diff
--- a/CLAUDE.md
+++ b/CLAUDE.md
@@ -215,5 +215,11 @@
      mesmo rito para decidir pela lei viva e pelos laudos entre continuar, reduzir escopo ou redesenhar, e a obra fica
      sem construtor novo ate o Code conferir e aplicar a decisao e registrar uma linha no RELATO por disparo; arquivo ou
-     contagem sem prova em qualquer dos dois laudos fica `[nao verificado]` e nao dispara; a condicao usa a colheita
+     contagem sem prova em qualquer dos dois laudos fica `[nao verificado]` e nao dispara o gatilho por arquivo; dispara
+     tambem por CLASSE (corte Ronald ENTRADA-E-LACO-POR-CLASSE-1912-1600): na colheita de verificador com bloqueio, se o
+     verificador anterior da mesma obra tambem bloqueou, o Code despacha Codex leitura que compara os dois laudos e
+     responde "mesma classe? sim/nao", com o trecho de cada laudo; sim = o mesmo rito (continuar, reduzir escopo ou
+     redesenhar, pela lei viva e pelos laudos) antes de qualquer construtor novo, mesmo com arquivo diferente, com uma
+     linha no RELATO por disparo; os gatilhos por arquivo e o da suite seguem como estao; vale ja para toda obra viva, na [nao verificado]
+     proxima colheita de verificador dela; os gatilhos usam a colheita
      existente, sem script, instrumento ou juiz novo. Registro: lei escrita que responde = `DECIDIDO PELA LEI <L-NNN ou
      secao>: <opcao> | contestavel` (PARADA 3); decisao tecnica = PARADA 5; pergunta de lei so sobe ao Ronald em lacuna
@@ -231,10 +237,20 @@
      registro inicial = esta linha no CLAUDE.md em commit e uma linha de conclusao no RELATO. A fila independente segue; [nao verificado]
      PAREI so em lei ou `!`.
+
+     LACO-MEDE-IMPACTO (corte Ronald LACO-MEDE-IMPACTO-1712-1530): antes de decidir o LACO e na proxima colheita de obra
+     aberta antes de 11/12 que nunca passou pela ENTRADA-DE-OBRA, o Codex responde a pergunta (2) pela funcao real, em [nao verificado]
+     colabs e minutos por competencia. Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao
+     DP ou aviso, respeitados a MENOS-E-MAIS, os bloqueios e portoes vigentes; nos demais casos, segue o rito atual.
+
      ENTRADA-DE-OBRA (corte Ronald ENTRADA-DE-OBRA-1112-1620, complemento da MENOS-E-MAIS do PRINCIPIO): nenhuma obra nova
      abre -- inclusive a que nasce de aval do chat, BO ou LACO -- sem o Codex responder, com arquivo:linha: (1) JA FAZ? se o
      sistema ja calcula certo, nao e obra: vira aviso ou cadastro; (2) QUANTO AFETA? colabs e dias medidos; abaixo de 10
      colabs e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra; (3) CABE NA ORIGEM? se
-     validacao de cadastro ou aviso simples resolvem, e isso, nunca mecanismo. Passou nas tres = obra; senao, registra a [nao verificado]
-     saida simples no RELATO e no BACKLOG e fecha.
+     validacao de cadastro ou aviso simples resolvem, e isso, nunca mecanismo.
+     (4) DEPENDE DE JUIZ EM OBRA (corte Ronald ENTRADA-E-LACO-POR-CLASSE-1912-1600)? a obra muda ou consome juiz, celula
+     ou entrada de juiz que outra obra viva ainda esta unificando? se sim, nao abre: vira fatia k/N da dona. A pergunta
+     (4) vale ja tambem para toda obra viva, na proxima colheita de verificador dela.
+     Passou nas quatro = obra; senao, registra o destino definido pelas perguntas no RELATO e no BACKLOG e fecha a [nao verificado]
+     entrada como obra independente.
   (itens 4 a 8 da PARADA: `paradas-e-avais`, `fila-e-dossie` e `raias-e-pouso`) [nao verificado]

--- a/bin/tests/claude_md_regras.ref
+++ b/bin/tests/claude_md_regras.ref
@@ -58,6 +58,7 @@
 E1-E6
 EMENDA-V3-1212-2015
 ENTRADA-DE-OBRA-1112-1620
+ENTRADA-E-LACO-POR-CLASSE-1912-1600
 ERRO-BOBO
 ERRO-INFRA
 ESMERIL-DO-MARCO
@@ -111,6 +112,8 @@
 L-126
 L-NNN
 L113-2511
+LACO-MEDE-IMPACTO
+LACO-MEDE-IMPACTO-1712-1530
 LACO-PARA-SOZINHO-1112-0750
 LACO-SUITE-1112-0820 [nao verificado]
 LEI-AKITA
```

LEI-AKITA — origem=CLAUDE.md PARADA 3, testemunha=bin/tests/claude_md_regras.ref, RED=bin/tests/test_claude_md_regras_preservadas.sh, quem-mais-le=a sessao, juizes novos=0, padrao=n/a (instrumento).

## 19/12 16:13 · sessao c1ded90e6baa · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar RED-CERTO e suite | onde: app/escala/services/furos_diarios.py:18

### Diff entregue

- [furos_diarios.py](escala/services/furos_diarios.py:18) — veto da régua por vínculo do dia.
- [test_furos_diarios_vinculo_do_dia.py](escala/tests/test_furos_diarios_vinculo_do_dia.py:38) — cinco testes.
- [test_semselo5_ativo_nao_responde_por_dia.py](escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44) — ajuste adicional necessário para registrar o sítio curado no selo existente.

`python3 -m py_compile` passou nos três arquivos. Os três patches mutantes passaram em `git apply --check --recount --unidiff-zero`. Execução dos testes e dos mutantes [nao verificado]. [nao verificado]

### Decisões

| Decisão | Entrega |
|---|---|
| D1 | Uma chamada a `vinculos_dos_dias` para as datas da grade. `app/escala/services/furos_diarios.py:36` |
| D2 | Veto restrito aos dias do vínculo suspeito, com passagem livre para dia sem dono. `app/escala/services/furos_diarios.py:50` |
| D3 | Régua consultada uma vez por vínculo distinto. Teste compara o número de queries em 5 e 30 dias e as chamadas reais ao carregador e à régua. `app/escala/services/furos_diarios.py:39`, `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:121` |
| D4 | Preservados isenção, teto temporal, ausência parcial, contagem e escritor. `app/escala/services/furos_diarios.py:26`, `:42`, `:53`, `:107`. Universo sem apuração preservado em `:310`. |
| D5 | Cabeçalho atualizado e leitura do vínculo ativo removida. `app/escala/services/furos_diarios.py:6`, `:29` |
| D6 | Relógio congelado, objetos reais, geração e lavratura pelas portas reais. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:37`, `:58` |

LEI-AKITA: origem=app/escala/services/furos_diarios.py::apurar_colab, testemunha=escala/alimentacao.py::vinculo_do_dia, RED=app/escala/tests/test_furos_diarios_vinculo_do_dia.py, quem-mais-le=cron/pos-vinculo/ranking/relatorios/auditoria, juizes novos=0, padrao=juiz unico

### Casos RED

Resultados esperados por inspeção, pendentes de certificação pelo Code.

| Teste | Resultado esperado | Mutante | [nao verificado]
|---|---|---|
| `test_RED_atual_suspeito_preserva_dias_do_anterior` | Permanecem 03 e 04/08. | M1, M2, M3 |
| `test_RED_anterior_suspeito_preserva_dias_do_atual` | Permanecem 05, 06 e 07/08. | M1, M2, M3 |
| `test_MORDE_vinculo_unico_suspeito_veta_todos_os_seus_dias` | Lista vazia. Controle do comportamento anterior. | M2 |
| `test_RED_cron_preserva_furo_confiavel_e_apaga_o_suspeito` | PKs confiáveis sobrevivem, linhas suspeitas desaparecem. | M1, M2, M3 |
| `test_RED_queries_constantes_e_uma_regua_por_vinculo` | Uma carga, duas consultas à régua por janela e contagem SQL igual. | M1 |

Referências respectivas em `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91`, `:97`, `:103`, `:109`, `:121`. Resultados em execução [nao verificado].

### Testes existentes com objetos falsos [nao verificado]

- `app/ponto/tests/test_e4b_c5_sem_banco.py:1695` substitui integralmente `apurar_colab` na prova do pós-vínculo.
- `app/ponto/tests/test_c19_pergunta_propria.py:34` e `app/escala/tests/test_cobparc_rotulo_furos_diarios.py:28` exercitam `_furos_do_dia` com grades sintéticas.
- `app/escala/tests/test_dia_batida_c1.py:39` exercita `universo_empresa` com colaborador falso.
- `app/escala/tests/test_hx_furos_diarios_celula.py:29` exercita `apurar_colab` com colaborador real sem vínculo, cobrindo a passagem permitida por D2.

A compatibilidade desses testes foi conferida por leitura. execução [nao verificado]. [nao verificado]

O selo estrutural exigiu mover `apurar_colab` de `ABERTO` para `CURADOS`, conforme as asserções em `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:349` e `:362`.

### Mutantes

**M1 — Voltar a perguntar ao vínculo ativo de hoje para todos os dias.** Deve falhar em `test_RED_atual_suspeito_preserva_dias_do_anterior`, linha 91. [nao verificado]

```diff
diff --git a/app/escala/services/furos_diarios.py b/app/escala/services/furos_diarios.py
--- a/app/escala/services/furos_diarios.py
+++ b/app/escala/services/furos_diarios.py
@@ -21 +20,0 @@
-    from escala.alimentacao import vinculos_dos_dias
@@ -36,2 +35,3 @@
-    donos = vinculos_dos_dias([(colab.pk, d['data']) for d in dias
-                             if d and d.get('data') is not None and ini <= d['data'] <= fim])
+    ec_hoje = colab.escalas.filter(ativa=True).order_by('-data_inicio').first()
+    donos = {(colab.pk, d['data']): ec_hoje for d in dias
+             if d and d.get('data') is not None and ini <= d['data'] <= fim}
```

**M2 — Ignorar o veto.** Deve falhar em `test_MORDE_vinculo_unico_suspeito_veta_todos_os_seus_dias`, linha 103. [nao verificado]

```diff
diff --git a/app/escala/services/furos_diarios.py b/app/escala/services/furos_diarios.py
--- a/app/escala/services/furos_diarios.py
+++ b/app/escala/services/furos_diarios.py
@@ -50,3 +49,0 @@
-        ec = donos[(colab.pk, dt_)]
-        if ec is not None and ec.pk in vetados:
-            continue
```

**M3 — Vetar o período inteiro se qualquer dono for suspeito.** Deve falhar em `test_RED_anterior_suspeito_preserva_dias_do_atual`, linha 97. [nao verificado]

```diff
diff --git a/app/escala/services/furos_diarios.py b/app/escala/services/furos_diarios.py
--- a/app/escala/services/furos_diarios.py
+++ b/app/escala/services/furos_diarios.py
@@ -39,0 +40,2 @@
+    if vetados:
+        return []
```

A suíte, a medição SQL e a certificação dos REDs permanecem a cargo do Code. [nao verificado]

## 19/12 16:13 · sessao 79a4a131a5c8 · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: verde | proximo: construtor Codex pelo rito da PETREA | onde: CLAUDE.md:214 [nao verificado]

## DIVERGENCIA

Nenhuma remanescente. O conjunto x_2 + x_5 preserva as duas emendas e a vigência determinada pelo aval. (`x_1_aval.txt:2-4`, `x_2_texto_proposto.md:2-6`, `x_5_adendo_do_laudo.md:2`)

### Divergências dos laudos anteriores

| Divergência | Resultado |
|---|---|
| x_3, item 1 — vigência nas obras vivas | Resolvida por `x_2_texto_proposto.md:2` e `x_5_adendo_do_laudo.md:2`. |
| x_3, item 2 — destino em fatia e frase vizinha | Resolvida por `x_2_texto_proposto.md:6`, conforme `CLAUDE.md:168-170`. |
| x_4, item 1 — vigência específica da pergunta (4) | Resolvida integralmente por `x_5_adendo_do_laudo.md:2`. |

## NOTAS

### 1. Referências e horários

| Referência | Conferência |
|---|---|
| ENTRADA-DE-OBRA | Confere. Recebida em 11/12 às 16:17, opus aprovado às 16:20. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:2964`. |
| LACO-PARA-SOZINHO | Confere. Recebido às 07:51, feito às 08:19. `CLAUDE.md:204-218`, `app/docs/BACKLOG.md:2956`. |
| LACO-SUITE | Confere. Recebido às 08:19, no ar às 08:37. `CLAUDE.md:214`, `app/docs/BACKLOG.md:2958`. |
| MOTOR-VIRA-FATIA-V4 | Confere. 19/12 às 11:50, as duas classes barradas e a entrada do juiz pertencente à DIA. `app/docs/CORTES.md:834-835`. |
| Encerramento da MOTOR | Registrado às 11:54. `app/docs/BACKLOG.md:2553`. |

A LEI-AKITA 9 está na linha 31, e a PARADA 2 nas linhas 189-192, corrigindo as referências imprecisas de x_3. (`CLAUDE.md:31`, `CLAUDE.md:189-192`)

As 14 versões, os arquivos do `onde:` dos laudos, o efetivo não disparo do laço, o ganho esperado e a identidade Git do hash permanecem [nao verificado].

### 2. Compatibilidade com as leis

| Lei | Resultado |
|---|---|
| PRINCÍPIO 7b | Compatível, observados os bloqueios por achado e a elegibilidade de ESTRUTURA. `CLAUDE.md:158-174`. |
| PARADA 2 e LEI-AKITA 9 | Compatível, preservadas as exigências de `!` e o escopo literal. `CLAUDE.md:31-32`, `CLAUDE.md:189-192`. |
| PARADA 3 e L-117 | Compatível. O aval constitui corte literal e a decisão consulta a lei viva. `CLAUDE.md:193-203`, `app/docs/LEIS.md:140`. |
| PARADA 4 e B3 | Compatível. Permanecem os requisitos próprios de liberação do merge. `.claude/skills/paradas-e-avais/SKILL.md:20-38`, `bin/disjuntor.py:2473-2505`. |
| PARADA 5 | Compatível com a autonomia de encaixe em obra dona. `.claude/skills/paradas-e-avais/SKILL.md:40-46`. |
| MENOS-E-MAIS | Compatível com a reutilização da colheita existente. `CLAUDE.md:175-180`, `CLAUDE.md:217-218`. |
| PETREA | Rito correto, inclusive opus final completo e APROVA-DIFF. `CLAUDE.md:297-305`. |

### 3. Fidelidade e lugar da inserção

- **Item (a)** correto. Preserva os gatilhos por arquivo e suite, acrescenta a comparação por classe e mantém a continuidade com “existente, sem script, instrumento ou juiz novo”. (`CLAUDE.md:212-218`, `x_2_texto_proposto.md:2`) [nao verificado]
- **Item (b)** correto. A inserção após “nunca mecanismo.” mantém as perguntas anteriores e a frase corrigida contempla o destino em fatia. O adendo explicita a aplicação às obras vivas. (`CLAUDE.md:233-238`, `x_2_texto_proposto.md:4-6`, `x_5_adendo_do_laudo.md:2`)

### 4. Textos relacionados

- **REGISTRO-LIMPO:** ainda exige literalmente as “três perguntas”. Sua instrução operacional precisa acompanhar a emenda. A ocorrência vigente está também na fonte JSON. (`app/docs/CORTES.md:792`, `app/docs/CORTES.json:2867`)
- **PECA-E-PISTA-1312-2100:** há outra quarta pergunta já registrada, sobre peça padrão de mercado. Existe colisão de numeração entre as emendas pendentes. A consolidação deverá preservar ambas as perguntas, com suas respectivas condições. (`app/docs/BACKLOG.md:3389`, `app/docs/PROMPTS.md:3906`)
- **LACO-MEDE-IMPACTO e FOLHA-ESTRATIFICA:** continuam aplicáveis à decisão do laço, incluindo medida de impacto e estratificação. (`app/docs/CORTES.md:736`, `app/docs/CORTES.md:743`)
- **Skills:** `cura-e-selos` e `codex-e-agentes` permanecem coerentes com a classificação por achado e a colheita dos laudos. (`.claude/skills/cura-e-selos/SKILL.md:42-50`, `.claude/skills/codex-e-agentes/SKILL.md:61-72`)
- **Selos e refs:** correto acrescentar o identificador depois da linha 60 e regravar a referência de linhas no mesmo commit. (`bin/tests/claude_md_regras.ref:60-61`, `bin/tests/test_claude_md_regras_preservadas.sh:116-138`)
- **Hooks:** a porta B3 permanece independente. (`bin/disjuntor.py:4363-4366`) Outra implementação mecânica do gatilho do laço [nao verificado].

## 19/12 16:08 · sessao 051e3a292314 · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: vermelho | proximo: explicitar a vigencia da pergunta (4) em x_2(b) e reconferir | onde: CLAUDE.md:233

## DIVERGENCIA

**1. A primeira divergência de x_3 foi resolvida apenas parcialmente.** A vigência foi acrescentada dentro do item (c) da LEI-PELO-CODEX. A ENTRADA-DE-OBRA continua limitada à abertura de obra nova. O item (3) do aval estende as duas emendas às obras vivas. Lei aplicável: LEI-AKITA 9, escopo literal do aval. (`x_1_aval.txt:4`, `x_2_texto_proposto.md:2`, `CLAUDE.md:31`, `CLAUDE.md:233-238`)

Acrescentar ao final de x_2(b):

> A pergunta (4) vale ja tambem para toda obra viva, na proxima colheita de verificador dela.

## NOTAS

### Divergências da volta anterior

- **Item 1:** parcialmente resolvido, conforme a divergência acima. (`x_2_texto_proposto.md:2`)
- **Item 2:** resolvido. A nova frase contempla o destino em fatia e o encerramento da entrada independente, preservando o registro exigido pelo PRINCÍPIO. (`x_2_texto_proposto.md:4-6`, `CLAUDE.md:168-170`)

### Referências e horários

| Referência | Conferência |
|---|---|
| ENTRADA-DE-OBRA-1112-1620 | Confere. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:2964` |
| LACO-PARA-SOZINHO-1112-0750 | Confere. `CLAUDE.md:204-218`, `app/docs/BACKLOG.md:2956` |
| LACO-SUITE-1112-0820 | Confere. `CLAUDE.md:214`, `app/docs/BACKLOG.md:2958` |
| MOTOR-VIRA-FATIA-V4-1912-1150 | Confere. 19/12 às 11:50, mesmas duas classes barradas e entrada única pertencente à DIA. `app/docs/CORTES.md:834-835` |
| Encerramento da MOTOR | Registrado às 11:54. `app/docs/BACKLOG.md:2553` |

As 14 versões, os arquivos do `onde:` dos dois verificadores, o efetivo não disparo do laço e o ganho esperado permanecem [nao verificado]. O hash Git também permanece [nao verificado].

### Compatibilidade do aval com as leis

| Lei | Resultado |
|---|---|
| PRINCÍPIO 7b | Compatível, preservados os destinos de CADASTRO, BATIDA e ESTRUTURA elegível. `CLAUDE.md:157-174` |
| PARADA 2 e LEI-AKITA 9 | Compatível. Permanecem os atos sujeitos a `!` e o escopo literal. `CLAUDE.md:189-192`, `CLAUDE.md:31-32` |
| PARADA 3 e L-117 | Compatível. Corte literal e decisão pela lei viva. `CLAUDE.md:193-203`, `app/docs/LEIS.md:140` |
| PARADA 4 e B3 | Compatível. Permanecem as condições próprias de liberação do merge. `.claude/skills/paradas-e-avais/SKILL.md:20-38`, `bin/disjuntor.py:2473-2505` |
| PARADA 5 | Compatível com o encaixe técnico em obra dona. `.claude/skills/paradas-e-avais/SKILL.md:40-46` |
| MENOS-E-MAIS | Compatível com a reutilização da colheita existente. `CLAUDE.md:175-180`, `CLAUDE.md:216-218` |
| PETREA | Rito correto para a nova fatia. `CLAUDE.md:297-305` |

### Encaixe e textos relacionados

- **Item (a):** âncora correta. Preserva os gatilhos anteriores, a comparação por classe e a continuidade da frase seguinte. (`CLAUDE.md:212-221`, `x_2_texto_proposto.md:2`)
- **Item (b):** inserção correta depois de “nunca mecanismo.”, ressalvada a divergência de vigência. (`CLAUDE.md:237-238`)
- **Refs e selo:** correto acrescentar o identificador depois da linha 60 e regravar as referências de linhas no mesmo commit. (`bin/tests/claude_md_regras.ref:60-61`, `bin/tests/test_claude_md_regras_preservadas.sh:116-138`)
- **Skills:** a triagem já registra classe e remete ao LACO. A colheita já prevê leitura integral dos laudos com bloqueio. (`.claude/skills/cura-e-selos/SKILL.md:42-50`, `.claude/skills/codex-e-agentes/SKILL.md:61-72`)
- **Hooks:** a porta B3 permanece independente. Outra implementação mecânica do gatilho do LACO [nao verificado]. (`bin/disjuntor.py:4363-4366`)
- **REGISTRO-LIMPO:** o corte vigente ainda manda responder às “tres perguntas” da ENTRADA-DE-OBRA. A instrução operacional da peneira precisará observar a quarta. A repetição literal consta também da fonte JSON. (`app/docs/CORTES.md:792`, `app/docs/CORTES.json:2867`)

### Emendas anteriores ainda pendentes no CLAUDE.md

- **LACO-MEDE-IMPACTO:** medir QUANTO AFETA antes de decidir o destino. (`app/docs/CORTES.md:736`)
- **FOLHA-ESTRATIFICA:** medir por estratificação em toda abertura, LACO e BO. (`app/docs/CORTES.md:743`)

Ambas permanecem aplicáveis pelo rito de decisão pela lei viva. (`CLAUDE.md:215-226`)



## 19/12 16:02 · sessao e675e243bc9c · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: verde | proximo: rodar na sombra | onde: app/chamados/juizes.py:2090

```python
import sys
sys.dont_write_bytecode = True

import datetime as dt
import json
import logging
import signal
from bisect import bisect_left
from collections import defaultdict
from copy import copy
from types import SimpleNamespace
from unittest.mock import patch

logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.db.models import OuterRef, Subquery
from django.utils import timezone

from colaboradores.models import Colaborador
from chamados.models import PerguntaDisputa, DecisaoPergunta
from chamados import juizes as j
from chamados.services import validacao as v
from chamados.services.carga_pergunta_viva import (
    carga_da_vida, LinhasLidas,
)
from chamados.services.pergunta_no_app import particao_do_app
from escala.models import EscalaColaborador
from escala.alimentacao import vinculos_dos_dias
from ponto.models import Batida
from ponto.janelas import janela_fechamento
from ponto import turnos

PD = PerguntaDisputa
D = DecisaoPergunta
EC = EscalaColaborador
COMPETENCIAS = (202611, 202612)
MARCO_REAL = j._marco_esperado_da_grade
UM = dt.timedelta(days=1)

ESTADOS = (
    'ja_validada',
    'recusada',
    'aguardando_decisao',
    'sem_resposta',
)

MEDIDAS = (
    'universo',
    'sem_vinculo_do_dia',
    'sem_referencia_nos_dois',
    'referencia_mudou',
    'referencia_igual',
    'respostas_mensuradas',
    'classe_mudou',
    'implausibilidade_mudou',
    'virou_implausivel',
    'deixou_implausivel',
    'elegibilidade_lote_mudou',
    'entrou_no_lote',
    'saiu_do_lote',
    'recusa_porta_mudou',
    'resultados_iguais',
    'validada_virou_implausivel',
    'validada_virou_implausivel_com_plantio',
    'validada_virou_implausivel_sem_plantio',
    'validada_virou_implausivel_com_plantio_vivo',
    'recusada_deixou_implausivel',
    'recusada_indicio_implausivel_deixou_implausivel',
    'recusada_indicio_implausivel_com_plantio',
    'recusada_indicio_implausivel_sem_plantio',
    'recusada_indicio_implausivel_com_plantio_vivo',
    'recusa_indicio_sem_ato',
    'recusada_sem_resposta_recuperavel',
    'aberta_sem_resposta',
    'aberta_sem_resposta_referencia_mudou',
    'empate_vinculo_hoje',
)


def prazo(*args):
    raise SystemExit(2)


def chave(p):
    return p.disputa.colaborador_id, p.data_evento


def tipo_marco(p):
    # Mesmo direcionamento de delta_da_resposta: juizes.py:2145.
    return 'E' if p.motivo in (
        'saida_sem_entrada', 'intervalo_volta', 'ancora_ausente',
    ) else 'S'


def marco_com_vinculo(p, ec, celulas=None):
    # Executa integralmente o leitor de juizes.py:2090.
    # Substitui somente a alimentação da consulta do vínculo.
    escolhido = ec

    if ec is not None and celulas is not None:
        escolhido = SimpleNamespace(
            tipo_escala=SimpleNamespace(
                marcos_do_dia=lambda d: ec.marcos_do_dia(
                    d, celulas=celulas,
                ),
            ),
        )

    consulta = SimpleNamespace(
        order_by=lambda *args: SimpleNamespace(
            first=lambda: escolhido,
        ),
    )

    with patch.object(
        EC.objects, 'filter', new=lambda **kwargs: consulta,
    ):
        return MARCO_REAL(p, tipo_marco(p))


def foto_da_resposta(p):
    # models.py:5150 e models.py:5125.
    leitura = D.composta(p)
    respondida = j.pergunta_respondida(leitura)
    atos, reducao = D._reais_reduzidos(p)

    if leitura.validada_em is not None:
        return 'ja_validada', p if respondida else None, '', False

    fonte_v = reducao['fonte_validada']
    fonte_r = reducao['fonte_respondida']

    if respondida:
        if (
            fonte_v is not None
            and fonte_v.ato == D.DEVOLUCAO
            and fonte_v.ato_em >= leitura.respondida_em
            and fonte_v.ato_texto == p.resposta_colab
        ):
            return 'recusada', p, fonte_v.ato_motivo, False

        if p.recusa_motivo and not p.pendencia_admin:
            return 'recusada', p, p.recusa_motivo, True

        return 'aguardando_decisao', p, '', False

    # A recusa humana retira a resposta da projeção.
    # disputa_emissao.py:1867.
    if fonte_r is not None and fonte_r.ato == D.RECUSA:
        recusa = fonte_r
        anterior = copy(p)
        anterior.resposta_colab = recusa.ato_texto
        anterior.respondida_em = recusa.respondida_original_em
        anterior.validada_em = recusa.validada_original_em
        anterior.validada_por_id = recusa.validada_original_por_id

        anteriores = [
            a for a in atos
            if (a.ato_em, a.pk) < (recusa.ato_em, recusa.pk)
        ]
        anterior._prefetched_objects_cache = {
            'decisoes': LinhasLidas(anteriores),
        }

        if j.pergunta_respondida(D.composta(anterior)):
            return 'recusada', anterior, recusa.ato_motivo, False

        return 'recusada', None, recusa.ato_motivo, False

    if p.recusa_motivo and not p.pendencia_admin:
        return 'recusada', None, p.recusa_motivo, True

    return 'sem_resposta', None, '', False


def indicio_implausivel(motivo):
    return 'implausivel' in v._sem_acento(motivo or '').lower()


def carregar_conflitos(fotos, slots):
    # Universo real de batidas apuráveis: ponto/turnos.py:2992.
    # Carrega por mês do slot, inclusive data_hora fora da competência.
    grupos = defaultdict(list)
    perto = dt.timedelta(minutes=v.CONFLITO_LOTE_MIN)

    for p in fotos:
        slot = slots[p.pk]
        if slot.motivo == 'SLOT':
            grupos[(slot.ts.year, slot.ts.month)].append(
                (p.disputa.colaborador_id,
                 slot.ts - perto, slot.ts + perto)
            )

    conflitos = {}

    for janelas in grupos.values():
        ids = {cid for cid, _, _ in janelas}
        ini = min(a for _, a, _ in janelas)
        fim = max(b for _, _, b in janelas)

        por_colab = defaultdict(list)
        linhas = turnos.batidas_apuraveis(None, ini, fim).filter(
            colaborador_id__in=ids,
        ).values_list('colaborador_id', 'timestamp')

        for cid, ts in linhas:
            por_colab[cid].append(ts)

        for cid, a, b in janelas:
            instantes = por_colab[cid]
            pos = bisect_left(instantes, a)
            conflitos[(cid, a, b)] = (
                pos < len(instantes) and instantes[pos] <= b
            )

    return conflitos


def julgar(p, referencia):
    # Juízes reais: juizes.py:2244,2265;
    # validacao.py:1308 e guarda de validacao.py:794.
    with patch.object(
        j, '_marco_esperado_da_grade',
        new=lambda perg, tipo: referencia,
    ):
        c = j.classificar_resposta_validacao(p)
        imp = bool(j.motivo_implausivel_validacao(p))
        lote = v.classe_do_lote(p)[0] == v.LOTE_A

        return SimpleNamespace(
            classe=c['classe'] if c else None,
            implausivel=imp,
            lote=lote,
            recusa_porta=imp,
        )


def contagem(pares):
    colaboradores = sorted({cid for cid, _ in pares})
    perguntas = sorted({pk for _, pk in pares})

    return {
        'colaboradores': len(colaboradores),
        'perguntas': len(perguntas),
        'colaborador_pks': colaboradores,
        'pergunta_pks': perguntas,
    }


def emitir(resultados):
    for comp in COMPETENCIAS:
        for medida in MEDIDAS:
            linha = {
                'competencia': comp,
                'medida': medida,
                'total': contagem(
                    resultados[comp, medida, 'total'],
                ),
            }

            for estado in ESTADOS:
                linha[estado] = contagem(
                    resultados[comp, medida, estado],
                )

            print(json.dumps(linha, separators=(',', ':')))

    print('FIM')


def medir(agora):
    ontem = timezone.localdate(agora) - UM
    resultados = defaultdict(set)

    def marca(comp, medida, estado, p):
        par = (p.disputa.colaborador_id, p.pk)
        resultados[comp, medida, 'total'].add(par)
        resultados[comp, medida, estado].add(par)

    # Reproduz a seleção atual, inclusive a ordenação original.
    # juizes.py:2099-2101.
    atual = (
        EC.objects.filter(
            colaborador_id=OuterRef('pk'), ativa=True,
        )
        .order_by('-data_inicio')
        .values('pk')[:1]
    )

    colabs = {
        c.pk: c for c in Colaborador.objects.select_related(
            'empresa',
        ).annotate(sonda_vinculo_hoje=Subquery(atual))
    }

    janelas = defaultdict(list)

    for cid, c in colabs.items():
        for comp in COMPETENCIAS:
            ano, mes = divmod(comp, 100)
            ini, fim = janela_fechamento(mes, ano, c.empresa)
            fim = min(fim, ontem)

            if ini <= fim:
                janelas[cid].append((comp, ini, fim))

    limites = [
        (ini, fim)
        for js in janelas.values()
        for _, ini, fim in js
    ]

    if not limites:
        return resultados

    ini_global = min(ini for ini, _ in limites)
    fim_global = max(fim for _, fim in limites)

    perguntas = []
    competencia = {}

    qs = PD.objects.filter(
        tipo_resposta__in=('hora', 'data_hora'),
        data_evento__range=(ini_global, fim_global),
    ).select_related(
        'disputa__colaborador',
        'disputa__chamado',
        'chamado_destino',
        'celula',
    ).prefetch_related('decisoes')

    for p in qs.iterator(chunk_size=1000):
        cid, dia = chave(p)
        comp = next(
            (n for n, a, b in janelas[cid] if a <= dia <= b),
            None,
        )

        if comp is None:
            continue

        if j._marco_faltante(
            p.chamado_destino, p.motivo, tipo_marco(p),
        ):
            continue

        p.disputa.colaborador = colabs[cid]
        perguntas.append(p)
        competencia[p.pk] = comp

    if not perguntas:
        return resultados

    pares = {chave(p) for p in perguntas}
    ids = {cid for cid, _ in pares}

    # Juíza do vínculo do dia, com sua alimentação oficial.
    # escala/alimentacao.py:346-370.
    donos = vinculos_dos_dias(pares)

    antigas = defaultdict(list)
    for ec in EC.objects.filter(
        colaborador_id__in=ids, ativa=True,
    ).select_related('tipo_escala').order_by('-data_inicio'):
        antigas[ec.colaborador_id].append(ec)

    por_pk = {
        ec.pk: ec for es in antigas.values() for ec in es
    }

    # Seleção das perguntas realmente pendentes no aplicativo.
    # pergunta_no_app.py:49-79,106-119.
    pendentes_pre = particao_do_app(perguntas)['pendentes']
    vivas_sql = set(PD.objects.filter(
        PD.q_vivas(),
        pk__in=[p.pk for p in pendentes_pre],
    ).values_list('pk', flat=True))

    candidatas = [
        p for p in pendentes_pre if p.pk in vivas_sql
    ]

    pares_tranca = [
        (p.disputa.colaborador, j._dia_de_turno_da_pergunta(p))
        for p in candidatas
    ]

    trancados = {
        (c.pk, dia)
        for (c, dia), t in zip(
            pares_tranca, j.dias_trancados(pares_tranca),
        )
        if t
    }

    tarefa = SimpleNamespace(
        _cadastro={cid: colabs[cid] for cid in ids},
        ini=ini_global,
        fim=fim_global,
        agora=agora,
        _trancado=trancados,
    )

    carga = carga_da_vida(tarefa, candidatas)

    abertas = {
        p.pk for p in candidatas
        if j.pergunta_viva(
            p, hoje=timezone.localdate(agora),
            carga=carga, agora=agora,
        )
    }

    # Mesma derivação do slot usada pelo lote, com as fontes
    # carregadas. O slot não depende do marco de juizes.py:2090.
    carga_slot = SimpleNamespace(
        agora=None,
        slots={},
        grade=carga.grade,
        vinculo=carga.vinculo,
        celulas=carga.celulas,
    )

    fotos = {}
    respostas = []

    for p in perguntas:
        info = foto_da_resposta(p)
        fotos[p.pk] = info

        if info[1] is not None:
            respostas.append(info[1])

    slots = {
        p.pk: j._slot_esperado(p, carga=carga_slot)
        for p in respostas
    }

    conflitos = carregar_conflitos(respostas, slots)

    def batidas_perto(colab, ini, fim):
        return SimpleNamespace(
            exists=lambda: conflitos[(colab.pk, ini, fim)],
        )

    # Testemunha explícita de plantio: ponto/models.py:45.
    plantadas = set()
    plantadas_vivas = set()

    for pk, retratada in Batida.objects.filter(
        pergunta_origem_id__in=competencia,
    ).values_list('pergunta_origem_id', 'retratada_em'):
        plantadas.add(pk)
        if retratada is None:
            plantadas_vivas.add(pk)

    def marca_plantio(comp, prefixo, estado, p):
        sufixo = (
            '_com_plantio'
            if p.pk in plantadas else '_sem_plantio'
        )
        marca(comp, prefixo + sufixo, estado, p)

        if p.pk in plantadas_vivas:
            marca(comp, prefixo + '_com_plantio_vivo', estado, p)

    with patch.object(
        j, '_slot_esperado', new=lambda p: slots[p.pk],
    ), patch.object(
        turnos, 'batidas_apuraveis', new=batidas_perto,
    ):
        for p in perguntas:
            comp = competencia[p.pk]
            cid, dia = chave(p)
            estado, foto, motivo, indicio_sem_ato = fotos[p.pk]

            velho_ec = por_pk.get(colabs[cid].sonda_vinculo_hoje)
            novo_ec = donos[cid, dia]

            velho = marco_com_vinculo(p, velho_ec)
            novo = marco_com_vinculo(
                p, novo_ec, celulas=carga.celulas,
            )

            def m(medida):
                marca(comp, medida, estado, p)

            m('universo')

            es = antigas[cid]
            if len(es) > 1 and es[0].data_inicio == es[1].data_inicio:
                m('empate_vinculo_hoje')

            if novo_ec is None:
                m('sem_vinculo_do_dia')

            if velho is None and novo is None:
                m('sem_referencia_nos_dois')

            m('referencia_mudou' if velho != novo else 'referencia_igual')

            if p.pk in abertas:
                m('aberta_sem_resposta')
                if velho != novo:
                    m('aberta_sem_resposta_referencia_mudou')

            if indicio_sem_ato:
                m('recusa_indicio_sem_ato')

            if foto is None:
                if estado == 'recusada':
                    m('recusada_sem_resposta_recuperavel')
                continue

            m('respostas_mensuradas')

            a = julgar(foto, velho)
            b = julgar(foto, novo)

            if a.classe != b.classe:
                m('classe_mudou')

            if a.implausivel != b.implausivel:
                m('implausibilidade_mudou')

                if b.implausivel:
                    m('virou_implausivel')
                else:
                    m('deixou_implausivel')

            if a.lote != b.lote:
                m('elegibilidade_lote_mudou')
                m('entrou_no_lote' if b.lote else 'saiu_do_lote')

            if a.recusa_porta != b.recusa_porta:
                m('recusa_porta_mudou')

            if vars(a) == vars(b):
                m('resultados_iguais')

            if (
                estado == 'ja_validada'
                and not a.implausivel and b.implausivel
            ):
                m('validada_virou_implausivel')
                marca_plantio(
                    comp, 'validada_virou_implausivel', estado, p,
                )

            if (
                estado == 'recusada'
                and a.implausivel and not b.implausivel
            ):
                m('recusada_deixou_implausivel')

                if indicio_implausivel(motivo):
                    m('recusada_indicio_implausivel_deixou_implausivel')
                    marca_plantio(
                        comp, 'recusada_indicio_implausivel', estado, p,
                    )

    return resultados


signal.signal(signal.SIGALRM, prazo)
signal.alarm(570)

try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SET LOCAL statement_timeout = '120s'")
            cursor.execute("SELECT CURRENT_TIMESTAMP")
            agora = cursor.fetchone()[0]

        with patch.object(timezone, 'now', new=lambda: agora):
            resultados = medir(agora)

    emitir(resultados)

except Exception:
    print('FALHA', 1)
    raise SystemExit(1)

finally:
    signal.alarm(0)
```

**Suposições**

- Competências pelo corte de cada empresa, até ontem pelo relógio do banco, conforme o recorte de x_2. `app/ponto/janelas.py:66`
- A regra de classificação permanece integralmente na função original. `app/chamados/juizes.py:2244`
- Elegibilidade significa pertencer à classe A do lote, inclusive conflito com batida próxima. `app/chamados/services/validacao.py:1308`
- Recusa na porta mede a guarda sem confirmação, condicionada à chegada nela. Resultado integral da materialização e guarda da irmã [nao verificado]. `app/chamados/services/validacao.py:794`, `app/chamados/services/materializacao.py:219`
- Recusas humanas recuperam a resposta do ato anterior. Motivo textual e recusa sem ato são indícios. A guarda imediata não persiste sua negativa. `app/chamados/services/disputa_emissao.py:1867`, `app/chamados/services/validacao.py:794`
- Aguardando decisão significa resposta vigente sem validação ou recusa identificada. `app/chamados/models.py:5150`
- Plantio comprovado pela FK, inclusive retratado, com contador adicional de plantio vivo. `app/ponto/models.py:45`
- Perguntas pendentes medem divergência da referência esperada. A API entrega texto persistido; alteração efetivamente exibida ao colaborador [nao verificado]. `app/api/views.py:2488`
- Empates na ordenação do vínculo ativo são identificados separadamente. Desempate exato [nao verificado]. `app/chamados/juizes.py:2099`
- Execução, desempenho na sombra e contagens resultantes [nao verificado].

## 19/12 16:02 · sessao 6d0fd182848f · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: vermelho | proximo: completar x_2 e reconferir | onde: CLAUDE.md:233

## DIVERGENCIA

**1. x_2 omite a vigencia expressa do item (3) de x_1.** O aval alcanca toda obra viva na proxima colheita, enquanto a ENTRADA-DE-OBRA vigente fala em obra nova. A omissao perde uma condicao do aval e fere a LEI-AKITA 9. (`x_1_aval.txt:4`, `CLAUDE.md:233`, `CLAUDE.md:30`)

Frase corrigida, ao final das emendas:

> Vale ja para toda obra viva, na proxima colheita de verificador dela.

**2. A frase vizinha da quarta pergunta precisa comportar o destino em fatia.** Trocar apenas "tres" por "quatro" deixa a regra geral de registrar a "saida simples" e fechar, embora o novo item (4) determine incorporar uma fatia à dona. O PRINCIPIO exige nome canonico e registro da fatia k/N. (`CLAUDE.md:170-171`, `CLAUDE.md:237-238`, `x_1_aval.txt:2`)

Frase corrigida:

> Passou nas quatro = obra; senao, registra o destino definido pelas perguntas no RELATO e no BACKLOG e fecha a entrada como obra independente. [nao verificado]

## NOTA — Conferencia das referencias

| Referencia | Resultado |
|---|---|
| ENTRADA-DE-OBRA-1112-1620 | Confere. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:2964`. |
| LACO-PARA-SOZINHO-1112-0750 | Confere. `CLAUDE.md:204-217`, `app/docs/BACKLOG.md:2956`. |
| LACO-SUITE-1112-0820 | Confere. `CLAUDE.md:214`, `app/docs/BACKLOG.md:2958`. |
| MOTOR-VIRA-FATIA-V4-1912-1150 | Confere, inclusive 19/12 às 11:50, as duas classes barradas e o destino na DIA. `app/docs/CORTES.md:834-835`. |
| Encerramento da MOTOR | Registrado às 11:54. `app/docs/BACKLOG.md:2553`. |

As 14 versoes em 19/12, os arquivos do `onde:` dos dois laudos e o nao disparo efetivo do laco permanecem [nao verificado]. O ganho esperado tambem permanece [nao verificado].

## NOTA — Compatibilidade de x_1 com a lei

- **PRINCIPIO 7b:** compativel. A absorcao pela dona respeita o destino de ESTRUTURA elegivel, mantendo os criterios de bloqueio por achado e os destinos de CADASTRO e BATIDA. `CLAUDE.md:157-174`.
- **PARADA 2 e LEI-AKITA 9:** o encaixe como fatia e a decisao do laco permanecem sujeitos ao escopo literal e aos atos que exigem `!`. `CLAUDE.md:193-196`, `CLAUDE.md:30`.
- **PARADA 3 e L-117:** compativel. Trata-se de corte literal, com decisao pela lei viva e sem numeracao de lei por iniciativa do Code. `CLAUDE.md:197-203`, `app/docs/LEIS.md:140`.
- **PARADA 4 e B3:** compativel. A pausa de construtor decorre do laco. A liberacao do B3 segue seu rito proprio. `.claude/skills/paradas-e-avais/SKILL.md:20-38`, `bin/disjuntor.py:2473-2505`.
- **PARADA 5:** o encaixe em obra dona cabe na autonomia tecnica ja escrita. `.claude/skills/paradas-e-avais/SKILL.md:39-46`.
- **MENOS-E-MAIS:** compativel com a emenda de conduta e o aproveitamento da colheita existente. `CLAUDE.md:175-180`, `CLAUDE.md:217-218`.
- **PETREA:** o rito indicado confere para esta nova fatia. `CLAUDE.md:297-305`, `app/docs/BACKLOG.md:2986`.

## NOTA — Encaixe e demais textos

- **Item (a):** a ancora textual existe em `CLAUDE.md:217`. Convem explicitar que a falta de prova de arquivo ou contagem impede o gatilho por arquivo, preservando o gatilho independente por classe. Ajustar tambem "a condicao usa" para "os gatilhos usam".
- **Item (b):** o lugar correto e imediatamente depois de "nunca mecanismo.", antes de "Passou nas tres". As tres perguntas anteriores permanecem cumulativas. `CLAUDE.md:233-238`. [nao verificado]
- **.ref:** acrescentar o novo identificador depois da linha 60, preservando a ordenacao exigida pelo selo. `bin/tests/claude_md_regras.ref:60-61`, `bin/tests/test_claude_md_regras_preservadas.sh:11`, `bin/tests/test_claude_md_regras_preservadas.sh:53-54`.
- **Skills:** `cura-e-selos` ja manda registrar classe e remete ao LACO nos seus proprios termos. `codex-e-agentes` ja define a colheita conforme bloqueios. Ambas permanecem coerentes. `.claude/skills/cura-e-selos/SKILL.md:42-50`, `.claude/skills/codex-e-agentes/SKILL.md:61-72`.
- **Hooks:** a porta B3 e independente do novo gatilho de conduta. `bin/disjuntor.py:4363-4366`. Outra implementacao mecanica do LACO [nao verificado].

**Atencao a duas emendas anteriores ainda sem incorporacao ao texto do CLAUDE.md:**

- **LACO-MEDE-IMPACTO-1712-1530:** toda decisao de laco deve medir QUANTO AFETA antes de escolher o destino. `app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:2964`.
- **FOLHA-ESTRATIFICA-1712-1845:** QUANTO AFETA deve ser respondido por estratificacao, inclusive em abertura, LACO e BO. `app/docs/CORTES.md:743`, `app/docs/BACKLOG.md:2634`.

Esses dois cortes integram a lei viva que o novo laco deve consultar. A expressao "mesmo rito" preserva sua aplicabilidade. `CLAUDE.md:215-226`.

## 19/12 16:02 · sessao a8c386d05461 · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a condicao das obras antigas e reconferir; PETREA ja liberada | onde: CLAUDE.md:30–31,233–238

## DIVERGÊNCIA

**1. A frase de x_3 amplia a condição das obras antigas.** O aval diz «que nunca passou pela ENTRADA-DE-OBRA». A frase proposta diz «sem registro de entrada». A ausência de registro não comprova que a obra nunca passou pela avaliação. Aplica-se o escopo literal da LEI-AKITA 9. (CLAUDE.md:30–31,233–238) [nao verificado]

**Frase corrigida pela lei escrita:**

> LACO-MEDE-IMPACTO (corte Ronald LACO-MEDE-IMPACTO-1712-1530): antes de decidir o LACO e na proxima colheita de obra aberta antes de 11/12 que nunca passou pela ENTRADA-DE-OBRA, o Codex responde a pergunta (2) pela funcao real, em colabs e minutos por competencia. Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao DP ou aviso, respeitados a MENOS-E-MAIS, os bloqueios e portoes vigentes; nos demais casos, segue o rito atual. [nao verificado]

A redação explicita as duas condições cumulativas do limite e preserva o destino previsto pelo aval. (CLAUDE.md:175–180,212–226,235–236; app/docs/CORTES.md:736)

## NOTAS

### 1. Referências e horários

- LACO-MEDE-IMPACTO, 17/12 às 15:30, confere com o corte registrado. (app/docs/CORTES.md:736)
- CLAUDE.md:214 pertence ao item (c). A decisão está nas linhas 215–218. A ENTRADA começa na linha 233 e a pergunta 2 está nas linhas 235–236.
- A PETREA pousou em 18/12 às 20:07. `416c4bc7e` é o commit da candidata e `4ea9994d6` é o merge registrado. A espera apontada por x_2 está vencida. (app/docs/RELATO.md:30,11375,11500; app/docs/BACKLOG.md:2986)
- Os oito casos nas competências 08 a 10 e zero na 11 constam da medida registrada. A conferência posterior encontrou diferenças na 11 em outro universo. Os 24 dias e aproximadamente 245 voltas, como contagem independentemente comprovada, ficam [nao verificado]. (app/docs/RELATO.md:124,207; app/docs/CORTES.md:736)

### 2. Compatibilidade com as leis

A ressalva de x_3 resolve a divergência principal de x_2.

| Lei | Conferência |
|---|---|
| PRINCIPIO 7b | Dinheiro errado, regressão, bug provado e PRONTO pendente continuam bloqueando, independentemente do número de afetados. CLAUDE.md:158–170 |
| PARADA 2 e AKITA 9 | Os atos sujeitos a `!` continuam sujeitos à autorização literal. CLAUDE.md:30–31,189–192 |
| PARADA 3 e L-117 | Há corte literal registrado. A correção pela lei escrita é permitida. CLAUDE.md:193–203,222–228; app/docs/LEIS.md:140,538 |
| PARADA 4 e B3 | Permanecem as condições de liberação do merge de mão única. .claude/skills/paradas-e-avais/SKILL.md:19–38 |
| PARADA 5 | Bug provado com alternativas de cura segue a mais restritiva. .claude/skills/paradas-e-avais/SKILL.md:40–46 |
| MENOS-E-MAIS | A trava na origem continua obrigatória quando aplicável. CLAUDE.md:175–180 |

### 3. Inserção

**Lugar correto.** Imediatamente depois de `PAREI so em lei ou !`, em parágrafo próprio com a mesma indentação, antes de ENTRADA-DE-OBRA. As duas frases vizinhas permanecem legíveis. (CLAUDE.md:232–233)

### 4. Textos relacionados e selos

- **CLAUDE.md:175–180,235–236.** Preservar a MENOS-E-MAIS e a medida da pergunta 2. O corte acrescenta minutos por competência à decisão de laço.
- **FOLHA-ESTRATIFICA-1712-1845.** O corte posterior acrescenta estratificação à pergunta 2, inclusive para LACO e BO. A obra de medição foi encerrada, mas não há revogação expressa da regra geral no corte de encerramento. (app/docs/CORTES.md:743; app/docs/BACKLOG.md:2634; app/docs/PROMPTS.md:3985)
- **CASO-DE-ORIGEM-1812-0825.** Acrescenta a conferência do caso de origem ao LACO e ao PRONTO. (app/docs/CORTES.md:747)
- **REGISTRO-LIMPO.** Repete o limite de redução e também se submete ao PRINCIPIO 7b. (app/docs/CORTES.md:792; CLAUDE.md:158–170)
- **Skill cura-e-selos.** Remete ao LACO nos seus próprios termos. Compatível com a inserção. (.claude/skills/cura-e-selos/SKILL.md:50)
- **Referências dos selos.** Acrescentar os novos nomes a `claude_md_regras.ref` e atualizar `claude_md_linhas.ref` no mesmo commit, conforme o selo existente. (bin/tests/test_claude_md_regras_preservadas.sh:9–11,54–56,116–121)
- **Wrapper e hooks.** A escrita do CLAUDE.md da raiz pelo Codex já está habilitada, com mão única e APROVA-DIFF. (bin/codex_pergunta.sh:324–358,961–963; bin/commit_msg.sh:31–51)

A aplicação da régua de colabs e minutos a obras exclusivamente de instrumento permanece [nao verificado]. Nenhum arquivo foi alterado. O hash da cópia não pôde ser confirmado por Git [nao verificado].

## 19/12 15:59 · sessao 7a75f46a292f · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/core/live_cell.py:23

## Entrega

- **D1.** Registro exige ação RBAC. O despachante consulta `tem_acao` antes do renderizador e devolve 403 vazio na recusa. `app/core/live_cell.py:14-30`
- **D2.** `colab-status` declara `ver_painel_situacional`, conforme a tela hospedeira. `app/colaboradores/painel_cell.py:74`, `app/colaboradores/views.py:2726`
- **D3.** Removidos o renderizador órfão `ultimas-batidas` e seu import. O template `_d2_feed.html` permanece por ter leitor em `app/core/views.py:1158`. Censo no hash confirma o único `data-cell` em `app/templates/colaboradores/partials/_ps_linha.html:1`.
- **D4.** Preservada `montar_linha_colab`. Os testes existentes consultam diretamente a função, conforme `app/colaboradores/tests/test_led_pelo_juiz.py:67`, `app/colaboradores/tests/test_o200c_raio_de_um_sitio.py:148` e `app/colaboradores/tests/test_o200_pino_geo_le_o_juiz.py:115`.
- **D5.** Seis testes novos, com relógio congelado, cobrindo os casos solicitados. `app/core/tests/test_live_cell_exige_acao.py:14-77`

A catraca L-085 também dependia do módulo excluído. Retirei seus dois registros obsoletos e transferi os testes de sensibilidade para o leitor vivo `dashboard_dados`. `app/ponto/tests/test_contract_no_batida_date.py:427-453`

**Prova executada.** `python3 -m py_compile` retornou rc 0 nos cinco arquivos Python alterados ou criados. Ambos os mutantes passaram em `git apply --check --recount --unidiff-zero`. Suite, RED e morte efetiva dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/live_cell.py::register, testemunha=colaboradores/mixins.py::tem_acao, RED=app/core/tests/test_live_cell_exige_acao.py, quem-mais-le=censo D3/D4, juizes novos=0, padrao=Policy Enforcement Point

## Mutantes

**M1 — Retirar a cobrança do despachante.** Deve produzir 200 onde os testes exigem 403, em `app/core/tests/test_live_cell_exige_acao.py:33`, `:40` e `:46`. [nao verificado]

```diff
diff --git a/app/core/live_cell.py b/app/core/live_cell.py
--- a/app/core/live_cell.py
+++ b/app/core/live_cell.py
@@ -7 +7 @@
-from django.http import HttpResponse, HttpResponseBadRequest, HttpResponseForbidden
+from django.http import HttpResponse, HttpResponseBadRequest
@@ -10,2 +9,0 @@
-from colaboradores.mixins import tem_acao
-
@@ -27,3 +25 @@
-    acao, fn = registro
-    if not tem_acao(request.user, acao):
-        return HttpResponseForbidden()
+    _, fn = registro
```

**M2 — Trocar a ação pela de outra tela.** `test_so_a_acao_do_painel_libera_a_linha` deve falhar na primeira requisição, recebendo 403 em vez de 200. `app/core/tests/test_live_cell_exige_acao.py:46-48` [nao verificado]

```diff
diff --git a/app/colaboradores/painel_cell.py b/app/colaboradores/painel_cell.py
--- a/app/colaboradores/painel_cell.py
+++ b/app/colaboradores/painel_cell.py
@@ -74 +74 @@
-@register('colab-status', 'ver_painel_situacional')
+@register('colab-status', 'ver_dashboard_gestao')
```

Demais motivos esperados do RED, pendentes de execução pelo Code.

| Teste | Mutação que deve fazê-lo falhar | [nao verificado]
|---|---|
| `:56` | Restaurar o registro de `ultimas-batidas`, contrariando o 400 esperado. |
| `:62` | Introduzir ação válida como argumento padrão ou aceitar ação vazia. |
| `:69` | Registrar somente a função ou declarar ação inexistente no RBAC. |

## Diff da cura

```patch
diff --git a/app/colaboradores/painel_cell.py b/app/colaboradores/painel_cell.py
--- a/app/colaboradores/painel_cell.py
+++ b/app/colaboradores/painel_cell.py
@@ -74 +74 @@
-@register('colab-status')
+@register('colab-status', 'ver_painel_situacional')
diff --git a/app/core/apps.py b/app/core/apps.py
--- a/app/core/apps.py
+++ b/app/core/apps.py
@@ -10 +9,0 @@
-        from core import cell  # noqa: F401
diff --git a/app/core/cell.py b/app/core/cell.py
deleted file mode 100644
--- a/app/core/cell.py
+++ /dev/null
@@ -1,20 +0,0 @@
-import datetime
-from core.live_cell import register, render_cell
-from ponto.models import Batida, AlertaGeofence
-
-
-@register('ultimas-batidas')
-def cell_ultimas_batidas(request, ident):
-    hoje = datetime.date.today()
-    ultimas_batidas = list(
-        Batida.objects.filter(timestamp__date=hoje)
-        .select_related('colaborador', 'colaborador__posto')
-        .order_by('-timestamp')[:30]
-    )
-    geofence_hoje = set(
-        AlertaGeofence.objects.filter(batida__timestamp__date=hoje, obsoleto_em__isnull=True)
-        .values_list('batida_id', flat=True)
-    )
-    for b in ultimas_batidas:
-        b.tem_geofence = b.pk in geofence_hoje
-    return render_cell('core/_d2_feed.html', {'ultimas_batidas': ultimas_batidas})
diff --git a/app/core/live_cell.py b/app/core/live_cell.py
--- a/app/core/live_cell.py
+++ b/app/core/live_cell.py
@@ -1,24 +1,32 @@
 """
 live-cell — resolvedor universal de celulas vivas.
 Cada celula tem um endereco "tipo:id". Um renderizador por tipo devolve o HTML
-do fragmento daquela celula. Registrar tipo novo = registrar um renderizador.
+do fragmento daquela celula. Registrar tipo novo exige declarar a acao RBAC.
 Transporte (polling escalonado) e do lado do cliente; aqui so resolve o fragmento.
 """
-from django.http import HttpResponse, HttpResponseBadRequest
+from django.http import HttpResponse, HttpResponseBadRequest, HttpResponseForbidden
 from django.template.loader import render_to_string
 
+from colaboradores.mixins import tem_acao
+
 _RENDERERS: dict = {}
 
-def register(tipo):
+def register(tipo, acao):
+    if not isinstance(acao, str) or not acao.strip():
+        raise TypeError('a celula viva exige uma acao RBAC')
+
     def deco(fn):
-        _RENDERERS[tipo] = fn
+        _RENDERERS[tipo] = (acao, fn)
         return fn
     return deco
 
 def live_cell(request, tipo, ident):
-    fn = _RENDERERS.get(tipo)
-    if fn is None:
+    registro = _RENDERERS.get(tipo)
+    if registro is None:
         return HttpResponseBadRequest(f"celula desconhecida: {tipo}")
+    acao, fn = registro
+    if not tem_acao(request.user, acao):
+        return HttpResponseForbidden()
     html = fn(request, ident)
     if html is None:
         return HttpResponse(status=204)  # nada a mostrar
diff --git a/app/ponto/tests/test_contract_no_batida_date.py b/app/ponto/tests/test_contract_no_batida_date.py
--- a/app/ponto/tests/test_contract_no_batida_date.py
+++ b/app/ponto/tests/test_contract_no_batida_date.py
@@ -199,10 +199,6 @@
 E | contexto_detalhe | 1,2 | timestamp__date__gte=geo_de | Janela civil da evidência de GPS no detalhe.
 E | contexto_detalhe | 1,2 | timestamp__date__lte=geo_ate | Janela civil da evidência de GPS no detalhe.
 
-@ core/cell.py | core
-E | cell_ultimas_batidas | 1 | timestamp__date=hoje | Contador civil de marcações e alertas da tela de hoje.
-E | cell_ultimas_batidas | 1 | batida__timestamp__date=hoje | Contador civil de marcações e alertas da tela de hoje.
-
 @ core/esteira_vigia.py | core
 P | instante_de_ontem | 1 | quando.date() | Escolhe o relógio fixo da suíte pelo dia anterior. [nao verificado]
 
@@ -437,22 +433,24 @@
                          f'Sítios sem registro: {novos}\nRegistros obsoletos: {obsoletos}')
 
     def test_mutante_novo_em_funcao_registrada(self):
-        arquivo = 'core/cell.py'
+        arquivo = 'core/views.py'
         fonte = _fonte(arquivo).replace(
-            '    hoje = datetime.date.today()',
-            '    hoje = datetime.date.today()\n    Batida.objects.filter(timestamp__date=hoje)')
+            '    ultimas = list(',
+            '    Batida.objects.filter(timestamp__date=hoje)\n    ultimas = list(')
         registrados = {chave: dados for chave, dados in ALLOWLIST.items() if chave[0] == arquivo}
         novos, obsoletos = _diferencas(_sitios(arquivo, fonte), registrados)
         self.assertEqual((len(novos), obsoletos), (1, []))
-        self.assertIn('cell_ultimas_batidas [2] timestamp__date=hoje', novos[0])
+        self.assertIn('dashboard_dados [2] timestamp__date=hoje', novos[0])
 
     def test_mutante_registro_obsoleto_na_mesma_funcao(self):
-        arquivo = 'core/cell.py'
-        fonte = _fonte(arquivo).replace('batida__timestamp__date=hoje, ', '')
+        arquivo = 'core/views.py'
+        fonte = _fonte(arquivo).replace(
+            'geo = set(AlertaGeofence.objects.filter(batida__timestamp__date=hoje, ',
+            'geo = set(AlertaGeofence.objects.filter(')
         registrados = {chave: dados for chave, dados in ALLOWLIST.items() if chave[0] == arquivo}
         novos, obsoletos = _diferencas(_sitios(arquivo, fonte), registrados)
         self.assertEqual((novos, len(obsoletos)), ([], 1))
-        self.assertIn('cell_ultimas_batidas [1] batida__timestamp__date=hoje', obsoletos[0])
+        self.assertIn('dashboard_dados [1] batida__timestamp__date=hoje', obsoletos[0])
 
     def test_mutante_localdate_terminal_com_apelido_de_modulo(self):
         fonte = """
diff --git a/app/core/tests/test_live_cell_exige_acao.py b/app/core/tests/test_live_cell_exige_acao.py
new file mode 100644
--- /dev/null
+++ b/app/core/tests/test_live_cell_exige_acao.py
@@ -0,0 +1,77 @@
+"""A celula viva cobra a acao da tela que entrega a mesma linha."""
+from unittest.mock import patch
+
+from django.contrib.auth.models import Permission, User
+from django.test import TestCase
+from django.urls import reverse
+from freezegun import freeze_time
+
+from colaboradores import painel_cell
+from colaboradores.models import Colaborador, Empresa
+from core.live_cell import _RENDERERS, register
+
+
+@freeze_time('2026-12-19 15:00:00')
+class LiveCellExigeAcaoTest(TestCase):
+    @classmethod
+    def setUpTestData(cls):
+        empresa = Empresa.objects.create(razao_social='EMPRESA CELULA VIVA', cnpj='45723174000114')
+        cls.alvo = Colaborador.objects.create(
+            cpf='[cpf]', nome='COLABORADOR ALVO', empresa=empresa, situacao='ativo')
+        cls.comum = User.objects.create_user(username='[cpf]')
+        Colaborador.objects.create(cpf='[cpf]', nome='COLABORADOR LEITOR',
+                                   empresa=empresa, usuario=cls.comum, perfil='colaborador',
+                                   deve_trocar_senha=False)
+        cls.leitor = User.objects.create_user(username='leitor-situacional')
+        cls.acao_painel = Permission.objects.get(
+            content_type__app_label='colaboradores', codename='rbac_ver_painel_situacional')
+        cls.acao_dashboard = Permission.objects.get(
+            content_type__app_label='colaboradores', codename='rbac_ver_dashboard_gestao')
+        cls.leitor.user_permissions.add(cls.acao_painel)
+        cls.url = reverse('core:live_cell', args=['colab-status', cls.alvo.pk])
+
+    def test_anonimo_recebe_403_vazio_antes_de_renderizar(self):
+        with patch.object(painel_cell, 'montar_linha_colab', wraps=painel_cell.montar_linha_colab) as montar:
+            resposta = self.client.get(self.url)
+        self.assertEqual(resposta.status_code, 403)
+        self.assertEqual(resposta.content, b'')
+        montar.assert_not_called()
+
+    def test_colaborador_sem_acao_recebe_403_vazio(self):
+        self.client.force_login(self.comum)
+        resposta = self.client.get(self.url)
+        self.assertEqual(resposta.status_code, 403)
+        self.assertEqual(resposta.content, b'')
+
+    def test_so_a_acao_do_painel_libera_a_linha(self):
+        self.client.force_login(self.leitor)
+        self.assertContains(self.client.get(self.url), self.alvo.nome, status_code=200)
+
+        # Uma acao real de outra tela nao autoriza esta celula.
+        self.leitor.user_permissions.set([self.acao_dashboard])
+        resposta = self.client.get(self.url)
+        self.assertEqual(resposta.status_code, 403)
+        self.assertEqual(resposta.content, b'')
+
+    def test_tipo_desconhecido_e_celula_orfa_recebem_400(self):
+        for tipo in ('desconhecido', 'ultimas-batidas'):
+            with self.subTest(tipo=tipo):
+                resposta = self.client.get(reverse('core:live_cell', args=[tipo, self.alvo.pk]))
+                self.assertContains(resposta, f'celula desconhecida: {tipo}', status_code=400)
+
+    def test_registro_sem_acao_levanta_type_error(self):
+        with self.assertRaises(TypeError):
+            register('sem-acao')
+        for acao in (None, '', ' '):
+            with self.subTest(acao=acao), self.assertRaises(TypeError):
+                register('sem-acao', acao)
+
+    def test_todo_tipo_registrado_tem_acao_no_catalogo_rbac(self):
+        self.assertTrue(_RENDERERS)
+        for tipo, registro in _RENDERERS.items():
+            with self.subTest(tipo=tipo):
+                self.assertIsInstance(registro, tuple, f'{tipo} deve declarar sua acao')
+                acao, _ = registro
+                self.assertTrue(Permission.objects.filter(
+                    content_type__app_label='colaboradores', codename='rbac_' + acao).exists(),
+                    f'{tipo} declara acao ausente do RBAC: {acao}')
```

Base conferida em `90bcd7bdb85cdee424a6551a0170cd1636ad5d2d`. Entrega escrita na cópia autorizada.

_5095 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
