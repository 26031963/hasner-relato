# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 18:45** · publicado em **13/12/2026 18:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 18:45 · sessao 8e577f88bedb · O143 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a matriz O143 e decidir a allowlist da lavra no selo D11 | onde: app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25

Implementei a **C14 — Batida sem vínculo** e a pauta ao DP na cópia da O143. O bloqueio constatado é o selo que autoriza a fábrica de pauta a ser chamada apenas por `perguntar_pela_celula`. A D6 acrescenta a lavra como chamador da mesma porta. Na execução isolada do selo, essa foi a única falha em 14 casos. O selo ficou sem edição. `app/escala/services/cadastro_realidade.py:136` · `app/escala/management/commands/lavrar_previsto_cego.py:77` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25,153,260`

### Decisões

| Decisão | Entrega |
|---|---|
| D1 | A carga atribui cada PK ao dia do turno e resolve o vínculo desse dia. O oráculo recebe `sem_vinculo_no_dia=True`. Uma marca apurável basta. `app/escala/services/previsto_cego.py:144` · `app/ponto/turnos.py:3389` · `app/ponto/management/commands/e6_oraculo.py:98` |
| D2 | A medida usa a competência corrente e as duas anteriores. Tranca e entrega são verificadas por competência. O lote exclui empresa inativa, isento, desligado e afastado na data da lavra. O afastamento usa o lote de `afastamentos_no_dia` com efeito `cobranca` e a guarda de situação usada por `afastado_na_batida`. `app/escala/services/previsto_cego.py:117,188` · `app/ponto/services/afastado_avisa.py:20` · `app/ponto/turnos.py:2848` |
| D3 | O detalhe do snapshot inclui `batida_sem_vinculo` com colaboradores, dias e lista inteira. O C3 mantém sua janela, seu mínimo de duas batidas e suas contas. O teste de consultas cobre o lote O143 com colaboradores cobertos e descobertos. O C3 legado ainda pode consultar célula e folga por dia quando há par e vínculo. `app/escala/services/previsto_cego.py:193,224,264` · `app/escala/tests/test_o143_batida_sem_vinculo.py:331` · `app/escala/utils.py:2417` · `app/escala/models.py:1208,1391` |
| D4 | `ultimo_lavrado()` entrega o payload legado. O leitor nominal pede `incluir_nominal=True`. A amostra legada do C3 conserva seus campos, inclusive o nome quando presente. `app/escala/services/previsto_cego.py:234,272` · `app/api/views_mensageria.py:646` |
| D5 | A C14 leva data, dono, detalhe e ação **Conferir vínculo** à lista, ao HTML e ao PDF. Aplica o recorte da empresa lavrada e da empresa visível na lista. Em conflito de assinaturas do mesmo dia, usa o dono lavrado pela C14, seguindo a precedência que o oráculo dá à falta de vínculo. A pauta viva deixa a C14 visível. A ausência de snapshot conserva `sem_medida`. `app/escala/services/cadastro_realidade.py:704,763,1060,1123,1227,1266` · `app/escala/services/previsto_cego.py:278` · `app/templates/escala/cadastro_x_realidade.html:18,31` |
| D6 | O `--apply` grava o snapshot antes da entrega. A lavra percorre os dias em ordem e usa a trava, o juiz de entrega e a porta existentes. O dry informa quantas pautas nasceriam. `app/escala/management/commands/lavrar_previsto_cego.py:34,55` · `app/chamados/services/fabrica_da_celula.py:321,371` |
| D7 | A pauta O143 usa o texto do brief e a mesma data no texto e em `prazo`. O seletor reconhece os dois prefixos entre vivas e encerradas. O texto legado foi preservado. `app/chamados/services/fabrica_da_celula.py:305,309,321,376` |
| D8 | O prazo é o fim da competência do dia mais `PRAZO_DEPOIS_DO_FIM`. Quando esse vencimento passou, vale a data da lavra. `app/escala/management/commands/lavrar_previsto_cego.py:62,75` · `app/folha/management/commands/pre_fechamento.py:30` |
| D9 | O contador de cadastro soma colaboradores distintos com pauta viva de qualquer dos dois textos. O vigia usa esse total na linha `VFM` e no carimbo. `app/chamados/services/fabrica_da_celula.py:309,343` · `app/chamados/management/commands/vigiar_fio_morto.py:205,251,299` |
| D10 | A falha da fábrica sobe depois da gravação do snapshot. As escritas da obra passam pelo snapshot existente e pela porta de pauta. `app/escala/management/commands/lavrar_previsto_cego.py:44,77` · `app/chamados/services/fabrica_da_celula.py:371,383` · `app/pautas/services.py:176,204` |
| D11 | O ponto a decidir é a inclusão da lavra na allowlist de `CHAMA_ESCRITOR`. A checagem da ordem trava → juiz → escrita passou na execução isolada. A suite Django completa fica [nao verificado]. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25,241,262` |
| D12 | Acrescentei 17 testes com datas fixas e relógio congelado. A matriz com Django e banco fica [nao verificado]. `app/escala/tests/test_o143_batida_sem_vinculo.py:36,97,352` |

### Leitores do censo

| Leitor | O que passa a ver |
|---|---|
| `cadastro_realidade._previsto_cego` | C3 e C14 a partir do mesmo snapshot. HTML e PDF recebem a mesma lista. `app/escala/services/cadastro_realidade.py:704,1302` · `app/escala/views.py:537` |
| `cadastro_realidade.dias_na_lista` | O par colaborador e dia da C14 com dono `CADASTRO`. `app/escala/services/cadastro_realidade.py:1193,1266` |
| API de mensageria | O contador C3 no formato legado, com a lista O143 reservada ao leitor nominal. `app/api/views_mensageria.py:646` · `app/escala/services/previsto_cego.py:272` |
| `contador_cadastro_sem_turno` e `vigiar_fio_morto` | A família de pautas dos dois textos, contada por colaborador nas vivas. `app/chamados/services/fabrica_da_celula.py:343` · `app/chamados/management/commands/vigiar_fio_morto.py:205,251` |
| Aba do DP | O texto da O143 e a mesma data no campo serializado `prazo`. `app/pautas/views.py:37` · `app/chamados/services/fabrica_da_celula.py:380` |
| `core/placar_estrutural.py` e `core/espelho_verdade.py` | As referências existentes ao C3 e às provas históricas. A C14 fica disponível pela lavra e pelos leitores acima. `app/core/placar_estrutural.py:362,631` · `app/core/espelho_verdade.py:61,200` |

### RED-CERTO

Compilei os cinco arquivos em memória e passei `git diff --check`. Em execução isolada, passaram seis casos estáticos de cron e os dois testes AST de leitura do C3. No contrato da escala, 15 casos terminaram com sucesso e um parou por falta de `django.db`. A execução dos testes de integração e a certificação ficam [nao verificado]. `app/chamados/tests/test_contract_crons.py:280` · `app/escala/tests/test_contador_previsto_cego.py:166` · `app/escala/tests/test_c3_na_lista_e_contador_por_codigo.py:135` · `app/escala/tests/test_contract_juiz_escala.py:358`

Conferi 33 patches com `git apply --check`. Em memória, com dependências simuladas, observei o RED de `dono`, `api`, `lista`, `visao`, `campo`, `dry`, `falha` e `snapshot`. A morte dos demais mutantes na matriz de integração fica [nao verificado]. `app/escala/services/previsto_cego.py:155,281` · `app/escala/services/cadastro_realidade.py:736` · `app/escala/management/commands/lavrar_previsto_cego.py:39,44` · `app/chamados/services/fabrica_da_celula.py:383`

| Caso | Mutante e motivo do RED esperado |
|---|---|
| Vínculo encerrado | `fim` estende a cobertura em um dia e apaga o dia 07. `app/escala/tests/test_o143_batida_sem_vinculo.py:97` |
| Vínculo futuro e marca única | `futuro` antecipa a vigência, `par` exige duas marcas e `dono` pula a chamada ao oráculo. `app/escala/tests/test_o143_batida_sem_vinculo.py:115` |
| Troca de geradora | `troca` usa o vínculo de hoje e acusa o dia 06 coberto por A. `app/escala/tests/test_o143_batida_sem_vinculo.py:131` |
| Saída noturna | `noturno` usa a data civil e acusa indevidamente o dia 07. `app/escala/tests/test_o143_batida_sem_vinculo.py:146` |
| Outro dia previsto | `previsto` omite o descoberto assim que encontra previsto na competência. `app/escala/tests/test_o143_batida_sem_vinculo.py:159` |
| Pauta viva e encerrada | `viva` permite reentrega, `familia` perde o prefixo novo, `historico` reabre no dia do fecho e `ordem` entrega o dia 09 antes do dia 08. `app/escala/tests/test_o143_batida_sem_vinculo.py:173,188` |
| Retratada | `retratada` reinsere a marca crua e cria uma entrada indevida. `app/escala/tests/test_o143_batida_sem_vinculo.py:207` |
| Exclusões | `desligado`, `afastamento`, `status`, `isento` e `inativa` admitem cada excluído. `janela` perde outubro, `tranca` readmite outubro trancado e `entrega` readmite dezembro entregue. `app/escala/tests/test_o143_batida_sem_vinculo.py:215,232` |
| Prazo | `campo` deixa `prazo` vazio, `corte` aplica o corte padrão e `vencido` grava uma data anterior à lavra. `app/escala/tests/test_o143_batida_sem_vinculo.py:252,268` |
| Dry | `dry` grava, `conta-dry` inclui a pessoa já entregue. `app/escala/tests/test_o143_batida_sem_vinculo.py:277` |
| Lista e mensageria | `lista` tira a data usada por `dias_na_lista`, `visao` inclui a empresa oculta, `api` divulga a chave nova e `sem-medida` inventa medida zero. `app/escala/tests/test_o143_batida_sem_vinculo.py:289,317` |
| Lote e lista inteira | `nmais1` carrega por pessoa e `teto` limita a lista a 20. `app/escala/tests/test_o143_batida_sem_vinculo.py:331` |
| Falha após lavra | `falha` engole a exceção e `snapshot` chama a pauta antes de gravar. `app/escala/tests/test_o143_batida_sem_vinculo.py:352` |

O bloco gera um patch unificado por nome, a partir de `app/`. Troque `fim` pelo mutante desejado. O comando abaixo confere o patch sem aplicá-lo. Os caminhos são os quatro arquivos de produção listados no brief.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - fim <<'PY' | git apply --check
from difflib import unified_diff
from pathlib import Path
import sys

M = 'escala/services/previsto_cego.py'
L = 'escala/services/cadastro_realidade.py'
F = 'chamados/services/fabrica_da_celula.py'
C = 'escala/management/commands/lavrar_previsto_cego.py'

cobertura = 'if carga.vinculo(colab, dia) is not None:'
dono = '            dono = dono_da_divergencia(marcas, False, sem_vinculo_no_dia=True)'
ler_dia = '            por_dia.setdefault(dia, []).append(pk)'
por_dia = '        for dia, marcas in sorted(por_dia.items()):'
lote = '    carga = CargaDaJanela(aptos, terceira[0], corrente[1])'
laco = '    itens = []\n    for colab in aptos:'
pautas = '        pautas = _encaminhar_ao_dp(itens, hoje, aplicar=True)\n'
gravar = (
    '        MetricaSnapshot.objects.update_or_create(\n'
    "            chave=CHAVE, escopo='frota', escopo_id=None, data_ref=hoje,\n"
    "            defaults={'data_ini': hoje, 'numerador': d['total'], 'denominador': d['universo'],\n"
    "                      'valor': None, 'detalhe': d})\n"
)

mutantes = {
    'fim': (M, cobertura, cobertura[:-1] +
            " or getattr(carga.vinculo(colab, dia - um_dia), 'data_fim', None) == dia - um_dia:"),
    'futuro': (M, cobertura, cobertura[:-1] +
               " or getattr(carga.vinculo(colab, dia + um_dia), 'data_inicio', None) == dia + um_dia:"),
    'troca': (M, cobertura,
              "if getattr(carga.vinculo(colab, hoje), 'data_inicio', _dt.date.max) <= dia:"),
    'noturno': (M, ler_dia,
                '            from ponto.models import Batida\n'
                '            from ponto.turnos import data_local\n'
                '            por_dia.setdefault(data_local(Batida.objects.get(pk=pk).timestamp), []).append(pk)'),
    'par': (M, dono, '            if len(marcas) < PAR_MINIMO:\n                continue\n' + dono),
    'dono': (M, dono, "            dono = 'CADASTRO'"),
    'previsto': (M, '    for colab in aptos:\n        por_dia = {}',
                 '    for colab in aptos:\n'
                 '        from escala.utils import minutos_previstos_do_dia\n'
                 '        if any(minutos_previstos_do_dia(colab, corrente[0] + _dt.timedelta(days=i),'
                 ' escalas=carga.vinculos_de(colab))\n'
                 '               for i in range((corrente[1] - corrente[0]).days + 1)):\n'
                 '            continue\n        por_dia = {}'),
    'retratada': (M, por_dia,
                  '        from ponto.models import Batida\n'
                  '        from ponto.turnos import data_local\n'
                  '        for b in Batida.objects.filter(colaborador=colab, retratada_em__isnull=False):\n'
                  '            por_dia.setdefault(data_local(b.timestamp), []).append(b.pk)\n' + por_dia),
    'desligado': (M, 'if not esta_desligado(c)', 'if True'),
    'afastamento': (M, ' and c.pk not in afastados', ''),
    'status': (M, 'c.situacao != SITUACAO_AFASTADO and c.pk not in afastados', 'c.pk not in afastados'),
    'isento': (M, 'empresa_id=emp.pk, isento_ponto=False', 'empresa_id=emp.pk'),
    'inativa': (M, 'Empresa.objects.filter(ativa=True)', 'Empresa.objects.all()'),
    'janela': (M, 'terceira = janela_atual(anterior[0] - um_dia, empresa)', 'terceira = anterior'),
    'tranca': (M, 'if not competencia_trancada(empresa.pk, fim.month, fim.year)', 'if True'),
    'entrega': (M, 'and not competencia_entregue(empresa.pk, fim.month, fim.year)', ''),
    'teto': (M, "'lista': batida_sem_vinculo,", "'lista': batida_sem_vinculo[:20],"),
    'nmais1': (M, lote + '\n' + laco,
               laco + '\n        carga = CargaDaJanela([colab], terceira[0], corrente[1])'),
    'api': (M, "    if not incluir_nominal:\n        d.pop('batida_sem_vinculo', None)\n", ''),
    'sem-medida': (M, "return {'total': None, 'esperado': 0, 'sem_medida': True}",
                   "return {'total': 0, 'esperado': 0, 'sem_medida': False}"),
    'lista': (L, "'codigo': 'C14', 'data': item['dia'], 'dono_do_dia': item['dono'],",
              "'codigo': 'C14', 'dono_do_dia': item['dono'],"),
    'visao': (L, "        if empresas is not None and item['empresa'] not in empresas:\n            continue\n", ''),
    'viva': (F, 'if pauta_cadastro_existente(cel.colaborador_id, cel.data):', 'if False:'),
    'historico': (F, 'timezone.localdate(fechou) >= dia', 'timezone.localdate(fechou) > dia'),
    'familia': (F, ' | Q(texto__startswith=PAUTA_BATIDA_SEM_VINCULO)', ''),
    'ordem': (C, "sorted(itens, key=itemgetter('dia', 'colaborador'))",
              "sorted(itens, key=itemgetter('dia', 'colaborador'), reverse=True)"),
    'campo': (F, 'texto=texto, prazo=prazo)', 'texto=texto)'),
    'corte': (C, "_, fim = janela_atual(dia, empresas[item['empresa']])", '_, fim = janela_atual(dia)'),
    'vencido': (C, 'prazo = max(hoje, fim + timedelta(days=PRAZO_DEPOIS_DO_FIM))',
                'prazo = fim + timedelta(days=PRAZO_DEPOIS_DO_FIM)'),
    'dry': (C, "if not o.get('apply'):", 'if False:'),
    'conta-dry': (C, 'elif not pauta_cadastro_existente(cid, dia):', 'elif True:'),
    'falha': (C, pautas, '        try:\n    ' + pautas + '        except RuntimeError:\n            pautas = 0\n'),
    'snapshot': (C, gravar + pautas, pautas + gravar),
}

arquivo, antes, depois = mutantes[sys.argv[1]]
fonte = Path(arquivo).read_text(encoding='utf-8')
assert fonte.count(antes) == 1, arquivo
mutada = fonte.replace(antes, depois, 1)
sys.stdout.writelines(unified_diff(fonte.splitlines(True), mutada.splitlines(True),
                                   'a/app/' + arquivo, 'b/app/' + arquivo))
PY
```

**Pontos para o verificador.** O alcance do teto de consultas precisa ser explicitado caso também cubra o C3 legado com pares e vínculos. A prova das oito horas verifica o pareamento e as marcas preservadas. As rubricas e os valores do fechamento em produção ficam [nao verificado]. `app/escala/utils.py:2417` · `app/escala/tests/test_o143_batida_sem_vinculo.py:97,331` · `app/ponto/services/fechamento.py:1220`

## 13/12 18:42 · sessao 41b154c44508 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: verde 1 | proximo: Code e Opus verificarem suíte, RED e mutante | onde: app/ponto/tests/test_resolver_f1a_grade.py:63

- **D1.** O apoio captura `leitor_celula` ao carregar e usa essa referência para entregar `sobras_das_linhas` ao dublê. `app/chamados/tests/e3_lu3_apoio.py:12`, `app/chamados/tests/e3_lu3_apoio.py:128`
- **Censo D1.** No `unittest` direto, os 15 pontos de import foram alcançados antes de `django.setup()` e com o dublê ausente. Em processos separados, confirmei o primeiro carregamento com o leitor real nos dois imports de topo e em um método de cada arquivo com import dentro do teste. O leitor tem apenas imports da biblioteca padrão no topo. `app/ponto/tests/test_resolver_f1a_grade.py:10`, `app/ponto/tests/test_resolver_passa_na_frente.py:14`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:786`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:109`, `app/escala/services/leitor_celula.py:11`
- **D2.** O teste instala um dublê que só oferece `grade_da_celula`, remove o atributo do pacote e compara por identidade a função entregue pelo apoio. O `finally` e o `patch.dict` restauram os dois estados. `app/ponto/tests/test_resolver_f1a_grade.py:63`
- **D3.** O diff se limita aos dois arquivos autorizados. As expectativas dos testes existentes foram preservadas. `app/chamados/tests/e3_lu3_apoio.py:12`, `app/ponto/tests/test_resolver_f1a_grade.py:62`
- **RED e mutante.** O teste novo falhou com a base e com o mutante pelo mesmo `AttributeError` em `sobras_das_linhas`. Passou com a correção e voltou a passar após reverter o mutante. `app/ponto/tests/test_resolver_f1a_grade.py:75`, `app/chamados/tests/e3_lu3_apoio.py:129` na base e no mutante.
- **Verificação e pendência.** O recorte local teve 46 testes aprovados. A execução ampliada rodou 146 testes e registrou 36 erros de import de `django.db` e 8 de `django.template`. Os seis testes originais da grade pelo runner Django ficam **[nao verificado]**. `app/ponto/tests/test_resolver_passa_na_frente.py:116`, `app/ponto/tests/test_resolver_f1a.py:62`, `app/chamados/veredito_lavrado.py:90`, `app/ponto/tests/test_resolver_f1a_grade.py:23`

O patch abaixo devolve o import ao corpo de `calendario_inteiro`. Apliquei e reverti esse patch com `git apply` na raiz da cópia. `app/chamados/tests/e3_lu3_apoio.py:12`, `app/chamados/tests/e3_lu3_apoio.py:31`

```diff
diff --git a/app/chamados/tests/e3_lu3_apoio.py b/app/chamados/tests/e3_lu3_apoio.py
--- a/app/chamados/tests/e3_lu3_apoio.py
+++ b/app/chamados/tests/e3_lu3_apoio.py
@@ -9,7 +9,6 @@ from unittest.mock import Mock, patch
 from chamados.tests.duble_pergunta import DecisaoPergunta, pergunta as pergunta_duble
 from chamados.tests.e4_apoio import funcao, juiz_respondida
 from chamados.tests.e3_portas_apoio import modulo
-from escala.services import leitor_celula
 from ponto.janela_he import ponta_recortada, recortes_da_janela_por_dia
 
 
@@ -36,6 +35,8 @@ def calendario_inteiro(agora, *, falha=None, aberto=False, batida=None,
     C21 e a projecao temporal executam os corpos reais; a estampa e de fora de transacao.
     folha_manda e ate_ontem sao os corpos reais, inclusive o except do contexto.
     """
+    from escala.services import leitor_celula
+
     entrada = agora - datetime.timedelta(days=3)
     dia = entrada.date()
     colab = N(pk=7, empresa=None, empresa_id=None)
```

## 13/12 18:41 · sessao ff8e31a06fae · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 19 | fila 8 | proximo: reduzir escopo e provar paridade da porta generica da exportada antes do pouso | onde: app/ponto/services/fechamento.py:978

## 1. Lista única

Concordo com a correção da premissa. Na troca confirmada pelos dois juízos, `20:00–00:00` fica em D e `05:00–09:00` fica em D+1, mesmo com feriado em D. No mesmo vínculo, o vão de 300 minutos permite que o segundo par herde D. A L-132 também põe o par único que atravessa a troca no dia da entrada. **A6 e C1 saem da contagem.** A menção ao alerta de interjornada na L-132 tem uma ressalva no BACKLOG, que o registra como ainda sem construção. `x_l132.txt:1` · `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/docs/BACKLOG.md:2157` · `app/ponto/motor_calculo_v2.py:2799` · `app/ponto/motor_calculo_v2.py:2809` · `x_contrato_v5_2.md:137`

Dos 23 apontamentos originais, retiro A6/C1, junto A11/B1/B2 e B3/C3, e incluo o segundo vermelho da suíte. C4 conta uma vez, pelas lacunas obrigatórias. As oito linhas de fila consolidam os apontamentos relacionados dos três laudos. Ocorrência e valores efetivamente gravados em produção [nao verificado]. As portas abaixo foram conferidas por leitura. Os REDs são propostas para banco de teste. `x_laudo_a.md:1` · `x_laudo_b.md:1` · `x_laudo_c.md:1` · `x_vizinhos.txt:26` · `x_emenda_v3.txt:1` · `app/docs/LEIS.md:159`

| Nº | Achado | Código do hash, origem e porta | Contrato e veredito |
|---|---|---|---|
| 1 | A1, crédito duplo no Partido | A obra registra contenção da segunda receita só para envelopes com mais de um bloco. O veto mensal depende desse registro. As quatro marcas espaçadas entram por `registrar_batida` e chegam ao mensal. `app/ponto/adaptador_motor.py:132` · `app/ponto/adaptador_motor.py:176` · `app/ponto/motor_calculo_v2.py:2707` · `app/ponto/registro_batida.py:187` · `app/ponto/services/fechamento.py:414` | **BLOQUEIA.** Envelope e fragmento podem creditar o mesmo trecho e a mesma ponta. Seleção, D4, P7, C06b/C07. `x_contrato_v5_2.md:21` · `x_contrato_v5_2.md:58` · `x_contrato_v5_2.md:98` · `x_contrato_v5_2.md:141` |
| 2 | A2, `StopIteration` no fecho | A passagem nova do juiz exige que a última marca julgada esteja sozinha em outro turno. O julgamento posicional também devolve uma marca do próprio turno. O `next()` falha antes do tratamento por colaborador. O registro aceita essas marcas. Na main, a `_borda_posicional` era lida no realizado. `app/ponto/turnos.py:672` · `app/ponto/turnos.py:1546` · `app/ponto/turnos.py:1555` · `app/ponto/registro_batida.py:213` · `app/ponto/services/fechamento.py:977` · `app/ponto/services/fechamento.py:1103` | **BLOQUEIA.** Um lote admitido interrompe a apuração. D2 e transporte do fecho. `x_contrato_v5_2.md:22` · `x_contrato_v5_2.md:54` · `app/docs/LEIS.md:158` |
| 3 | A3, Intermitente com C9 | A obra passa C9 do juiz ao motor e repõe a saída bruta depois do corte da janela. O Intermitente herda esse ramo. Cadastro com DNA e batidas reais alcançam o mensal. O laudo identifica o corte financeiro de 720 min no corpo da main **para a mesma geometria**. O diff do juiz também mostra que a main podia separar o par acima do teto do dia. `app/ponto/turnos.py:1462` · `app/ponto/turnos.py:1620` · `app/ponto/motor_calculo_v2.py:2886` · `app/ponto/motor_calculo_v2.py:3221` · `app/ponto/motor_calculo_v2.py:3980` · `x_laudo_a.md:11` | **BLOQUEIA.** A obra amplia o crédito num regime de compatibilidade expressa. D6(d), C32 e §5. `x_contrato_v5_2.md:77` · `x_contrato_v5_2.md:185` · `x_contrato_v5_2.md:234` |
| 4 | A4, HE da versão antiga do 12x36 | A obra aplica o piso da cauda autorizada ao cálculo antigo por par. A fábrica já distingue a versão de HE pelo horizonte, e a decisão entra pela porta de HE. No vetor de outubro, a cauda de 30 vira HE onde o excedente antigo sobre 480 era zero. `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/motor_calculo_v2.py:3331` · `app/core/regua_cct.py:462` · `app/core/regua_cct.py:484` · `app/ponto/portas/he.py:178` · `x_laudo_a.md:13` | **BLOQUEIA.** Muda a rubrica anterior a 11/2026. C37 e §5. `x_contrato_v5_2.md:190` · `x_contrato_v5_2.md:238` · `app/docs/BACKLOG.md:2426` |
| 5 | A5, dono do excedente diário | A imputação ao último par vem da main. A obra a usa para publicar a contribuição por par, permitindo 90 min de HE num par de 30 e contribuição de −60, enquanto os 540 do primeiro ficam no banco. Comercial e Partido diário chamam o escritor. `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/motor_calculo_v2.py:3596` · `app/ponto/motor_calculo_v2.py:3825` · `x_laudo_a.md:15` | **BLOQUEIA.** A igualdade do total esconde o mesmo minuto no banco e na HE pela atribuição por par. D3, tabela do banco e P4. `x_contrato_v5_2.md:56` · `x_contrato_v5_2.md:86` · `x_contrato_v5_2.md:95` |
| 6 | A7, foto de HE por fatia | A main lia sob demanda. A obra antecipa a foto ao juiz de `calcular_mes`, mas o fechamento já consulta os dois juízos da virada e chama um motor por fatia. O O85 também chama outro motor. Uma decisão entre chamadas pode entrar na mesma apuração. `app/ponto/services/fechamento.py:372` · `app/ponto/services/fechamento.py:414` · `app/ponto/services/fechamento.py:1060` · `app/ponto/motor_calculo_v2.py:2653` · `app/ponto/motor_calculo_v2.py:2700` · `x_laudo_a.md:19` | **BLOQUEIA.** O mensal pode combinar fotos. Foto única e P12. `x_contrato_v5_2.md:9` · `x_contrato_v5_2.md:109` |
| 7 | A8, DSR do Comercial após falha de HE | A segunda passada do Comercial é legada. A obra pulou a semana desconhecida no laço base e deixou a segunda passada pular somente falha do previsto. Na aberta, o escritor preserva a lavra anterior se recebeu o aviso. `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3871` · `app/ponto/motor_calculo_v2.py:3885` · `app/ponto/services/fechamento.py:1195` | **BLOQUEIA.** O resultado da porta já afirma DSR numa semana sem resposta. C30 e P8. `x_contrato_v5_2.md:23` · `x_contrato_v5_2.md:99` · `x_contrato_v5_2.md:178` |
| 8 | A9, aviso descartado no O85 | O segundo motor é legado. A obra coleta os novos avisos antes dele e depois lê só seus períodos. Um buraco entre vigências com batidas aciona o O85 e pode entregar zero após falha de HE sem levar o aviso à lavra. `app/ponto/services/fechamento.py:983` · `app/ponto/services/fechamento.py:1025` · `app/ponto/services/fechamento.py:1060` · `app/ponto/services/fechamento.py:1071` · `app/ponto/motor_calculo_v2.py:1776` | **BLOQUEIA.** Um desconhecido produzido no próprio mensal pode virar total parcial silencioso. P8 e C30. `x_contrato_v5_2.md:99` · `x_contrato_v5_2.md:178` |
| 9 | A10, falha ao buscar empresa | A obra antecipou a busca e retirou a captura que, segundo o diff descrito, desativava a janela na main. A busca ficou fora do savepoint da foto. A porta do espelho pode receber o vínculo com colaborador e empresa ainda por carregar. `app/ponto/motor_calculo_v2.py:1615` · `app/ponto/motor_calculo_v2.py:1635` · `app/ponto/motor_calculo_v2.py:2662` · `app/ponto/services/espelho.py:1030` · `app/escala/alimentacao.py:154` · `x_laudo_a.md:25` | **BLOQUEIA.** A regressão interrompe a leitura em vez de publicar a falha. P8 e C30. `x_contrato_v5_2.md:23` · `x_contrato_v5_2.md:99` · `x_contrato_v5_2.md:178` |
| 10 | A11/B1/B2, escrita de exportada | Recalcular, aceitar motivo vazio, relavrar ata e gravar retrato têm caminhos legados. A obra põe o novo cálculo na porta genérica, muda o tratamento da lavra e pode levar conteúdo novo à ata e ao retrato por comandos próprios. A guarda da 09 continua presente. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:978` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/cartorio.py:751` · `app/ponto/services/cartorio.py:2191` · `app/folha/management/commands/lavrar_retrato_folha.py:77` · `x_laudo_b.md:5` | **BLOQUEIA.** Há delta da PAR em portas que podem escrever dado já entregue. §0 e §5. `x_contrato_v5_2.md:14` · `x_contrato_v5_2.md:238` |
| 11 | B3/C3, evidência perdida no TXT | A obra criou o atestado. `medir` salta `cadastro_zero` se o aviso gravado faltar, e a lavra carimba versão e exceções sem transportar a evidência positiva de dia, base e estado. O selo real produz o carimbo consumido pelas três portas. `app/folha/porta_export.py:585` · `app/folha/porta_export.py:669` · `app/folha/porta_export.py:797` · `app/folha/porta_export.py:889` · `app/folha/porta_export.py:1495` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` | **BLOQUEIA.** Ausência de evidência pode virar `[]` limpo. Transporte e veto obrigatórios, inclusive para zero. `x_contrato_v5_2.md:15` · `x_contrato_v5_2.md:246` · `x_contrato_v5_2.md:247` |
| 12 | B4, falso veto de HE autorizada | A comparação já existia. A obra entrega base sem cauda de um lado e HE com cauda autorizada do outro. No vetor Comercial, compara 30 de HE a teto 0. O selo inclui a divergência no veto. `app/ponto/motor_calculo_v2.py:2136` · `app/ponto/motor_calculo_v2.py:3825` · `app/folha/porta_export.py:356` · `app/folha/porta_export.py:687` · `app/folha/porta_export.py:789` | **BLOQUEIA.** A mudança de significado pode barrar TXT válido. A conta refeita é diagnóstico no aceite da PAR. `x_contrato_v5_2.md:248` · `x_contrato_v5_2.md:249` |
| 13 | B5, crédito parcial por data civil | Legado. O fechamento passa os períodos sem o mapa julgado. `atraso_por_dia` usa a data local da entrada, e mensal e lavra recebem esse mapa. O recálculo e a relavra por evento têm produtor para jornada noturna ancorada na véspera. `app/ponto/turnos.py:244` · `app/ponto/services/credito_parcial.py:73` · `app/ponto/services/fechamento.py:1275` · `app/ponto/services/dia_pago.py:305` · `x_laudo_b.md:13` | **BLOQUEIA.** Pode abater atraso com crédito de outro dia e lavrar na data errada. Dia do juiz e coerência mensal/lavra. `x_contrato_v5_2.md:24` · `x_contrato_v5_2.md:54` · `app/docs/LEIS.md:119` |
| 14 | B6, aviso de HE vira recusa acionável | A obra publica `pendente=0` no desconhecido e ainda publica a medida para exibição. O espelho entrega os avisos ao somador usado pelo reconciliador. A porta protege decisão vigente e competência entregue. Numa aberta sem decisão vigente, essas guardas permitem gravar `nao`. Chamada produtiva direta com `data=None` [nao verificado]. `app/ponto/motor_calculo_v2.py:2152` · `app/ponto/services/espelho.py:419` · `app/ponto/services/he_pendente_lavrado.py:86` · `app/ponto/services/ponta_pequena.py:74` · `app/chamados/reconciliador.py:1609` · `app/ponto/portas/he.py:366` | **BLOQUEIA.** Um estado desconhecido pode virar decisão do sistema. D1b e leitores mínimos do aviso. `x_contrato_v5_2.md:23` · `x_contrato_v5_2.md:44` |
| 15 | B7, devido desconhecido some da Pauta | A obra omite o colaborador no retorno `calcular_devido=True` sem objeto. A correção de folga lê com `.get` e o formatador aceita ausência como lista vazia. Podem subsistir itens da correção de folga, enquanto somem a comparação e seu aviso. `app/ponto/services/fechamento.py:1195` · `app/ponto/services/fechamento.py:1414` · `app/escala/folgas.py:840` · `app/pautas/services.py:117` | **BLOQUEIA.** Regressão da entrega de linha e do aviso ao DP. P8 e item 4 do aval. `x_contrato_v5_2.md:99` · `x_aval.txt:1` |
| 16 | C2, fuzz da grade | A obra acrescenta `identidade_batida` à célula casada, inclusive com identidade de objeto sem PK, e o cartório copia a chave para a ata. O fuzz exige seis chaves. A falha veio na suíte do SHA. `app/escala/utils.py:328` · `app/escala/utils.py:734` · `app/escala/tests/test_grade_fuzz.py:96` · `app/ponto/services/cartorio.py:751` · `x_vizinhos.txt:2` | **BLOQUEIA.** Suíte vermelha por um delta de grade/ata que sai no recorte. C37 exige versão e grupo de HE. `x_contrato_v5_2.md:8` · `x_contrato_v5_2.md:11` · `x_contrato_v5_2.md:190` · `x_contrato_v5_2.md:241` |
| 17 | C4, provas obrigatórias incompletas | O comparador da matriz não cobra IDs, papéis nem rubricas. C19 aceita referência AST como chamador. O teste do TXT pode recusar por `valor=1` antes de atingir a lista não vazia. São lacunas da bateria da obra, com as portas identificadas na seção 5 abaixo. `app/ponto/tests/test_par_pelo_turno_he_c20.py:14` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:73` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:47` · `app/folha/porta_export.py:1500` | **BLOQUEIA.** Falta prova de aceite. P9, rótulos, C19, C30 e §6. `x_contrato_v5_2.md:101` · `x_contrato_v5_2.md:126` · `x_contrato_v5_2.md:158` · `x_contrato_v5_2.md:178` · `x_contrato_v5_2.md:241` |
| 18 | C5, C9 fechado gravado como separado | Na main a projeção exigia E aberta e S órfã com carimbo. A obra projeta todo C9, que agora nasce em par fechado. `lavrar_teto_do_dia --apply` persiste o rótulo antigo, repetido no Cadastro × Realidade. `app/ponto/turnos.py:204` · `app/ponto/turnos.py:1620` · `app/ponto/services/teto_na_lista.py:100` · `app/ponto/services/teto_na_lista.py:109` · `app/escala/services/cadastro_realidade.py:438` | **BLOQUEIA.** O snapshot grava estado falso. A projeção fica fora da lista normal, com a exceção da emenda para mistura silenciosa. `x_contrato_v5_2.md:13` · `x_contrato_v5_2.md:32` · `x_emenda_v3.txt:1` |
| 19 | Segundo vizinho, teste do riscado | A obra publica o aviso de seis minutos com identidade do par e instante. O espelho o entrega, e o teste procura um dicionário completo de quatro chaves. O traceback mostra os quatro valores esperados presentes. `app/ponto/motor_calculo_v2.py:2159` · `app/ponto/services/espelho.py:687` · `app/ponto/services/espelho.py:737` · `app/colaboradores/tests/test_relogio_riscado_calendario.py:155` · `x_vizinhos.txt:26` | **BLOQUEIA.** A suíte está vermelha por formato da asserção. O portão exige a inteira. `x_contrato_v5_2.md:241` · `x_emenda_v3.txt:1` |

| Fila | Código, origem, produtor e motivo |
|---|---|
| F1. Semanal, A fila 1 | **FILA.** O DSR roda antes da HE semanal. A sonda usa `semanal_44`, mas a fábrica do mensal oferece `relogio` ou `legais`. Origem do zero de reflexo na main e produtor de `semanal_44` pelo mensal [nao verificado]. Regime semanal fica fora da cura. A conta C26 continua na bateria. `app/core/regua_cct.py:40` · `app/core/regua_cct.py:378` · `app/ponto/motor_calculo_v2.py:3082` · `app/ponto/motor_calculo_v2.py:3619` · `x_contrato_v5_2.md:238` · `x_contrato_v5_2.md:249` |
| F2. Deduplicação, A fila 2/B fila 2 | **FILA.** A obra desempata por identidade, onde a main guardava a primeira. A chave do banco impede duas marcas persistidas do mesmo colaborador no mesmo instante. Eco de mesmo tipo entre 60 s e 180 s tem produtor e já podia cair na main. Perda de marca legítima com dano [nao verificado]. A garantia mínima P10/C06 continua no aceite. `app/ponto/models.py:109` · `app/ponto/registro_batida.py:187` · `app/ponto/motor_calculo_v2.py:1066` · `app/ponto/motor_calculo_v2.py:1082` · `x_contrato_v5_2.md:116` · `x_contrato_v5_2.md:123` |
| F3. Reservas, A fila 3 | **FILA.** Há reserva de 480 no Comercial e tentativas no leitor de intervalo. O fallback do template aparece no trecho da main descrito pelo laudo. A porta executa esses leitores, mas o caso cadastral que produziria gravado errado e a origem dos demais fallbacks [nao verificado]. A revisão geral sai. C10 e C30 continuam obrigatórios. `app/ponto/motor_calculo_v2.py:1512` · `app/ponto/motor_calculo_v2.py:3800` · `app/ponto/juiz_batida.py:159` · `x_contrato_v5_2.md:148` · `x_contrato_v5_2.md:178` |
| F4. Conta da sombra, A fila 4/B fila 3/C fila 4 | **FILA.** A obra injeta no ramo C9 a HE já publicada pelo motor, e o noturno compartilhado pode mudar o diagnóstico. Fechamento e DIFF produzem `versao='oraculo'` no savepoint. Dano autônomo na lavra oficial [nao verificado]. A conta da sombra sai do aceite e da correção desta volta. `app/ponto/calculador/alimentacao.py:623` · `app/ponto/calculador/regras.py:886` · `app/ponto/services/fechamento.py:1525` · `app/docs/BACKLOG.md:2887` · `x_contrato_v5_2.md:34` |
| F5. `reler`, A fila 5 e parte de B fila 3/C fila 4 | **FILA.** A zeragem nova também alcança folga-feriado sem C9. Os chamadores encontrados para essa figura são testes. A sombra do fechamento chama `rubricas_por_dia`. Produtor financeiro da mutação [nao verificado]. `app/ponto/calculador/periodo.py:550` · `app/ponto/calculador/periodo.py:826` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:40` · `app/ponto/services/fechamento.py:1535` · `x_contrato_v5_2.md:34` |
| F6. Projeções, B fila 1/C filas 1–2 | **FILA.** A projeção ainda colide em `HH:MM` e sentido, e há perdas de prova da ata antiga, do calendário, do espelho e do PDF. Há portas de tela e emissão. A perda de cobertura desde c28 consta no laudo, com origem integral contra a main e dano autônomo [nao verificado]. Famílias e projeções seguem nas fatias 2–4. As escritas de exportada já entram no nº 10. `app/ponto/janela_he.py:210` · `app/ponto/services/espelho.py:748` · `app/escala/services/leitor_celula.py:177` · `app/folha/views.py:247` · `x_contrato_v5_2.md:31` · `x_contrato_v5_2.md:33` |
| F7. Pauta comparativa da exportada, C fila 3 | **FILA.** O comando pede leitura única, que pode devolver o gravado na guardada. Produz Pauta. A retirada dos testes contra a main e efeito sobre o gravado [nao verificado]. A comparação dupla da 09 é extra. O sumiço efetivo do aviso de desconhecido é o nº 15. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197` · `app/ponto/services/fechamento.py:778` · `x_contrato_v5_2.md:238` |
| F8. Catálogos e catracas, C fila 5 | **FILA.** Os deltas descritos são de inventário e selos, com funções ainda presentes. Origem integral contra a main e produtor financeiro [nao verificado]. C19 continua obrigatório para qualquer órfão desta volta. `app/core/tests/test_medida_turno_do_par.py:138` · `app/core/tests/test_medida_turno_do_par.py:640` · `app/ponto/turnos.py:1658` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957` · `x_contrato_v5_2.md:158` · `x_emenda_v3.txt:1` |

## 2. Curas agrupadas por origem e REDs

**Juiz e adaptador, nº 1–2.** No adaptador, associe a proposta contida a todo envelope fechado vencedor, inclusive se tiver um bloco. Use a identidade nas pontas coincidentes e mantenha os blocos legítimos quando o envelope não for creditado. No juiz posicional, feche no próprio turno quando ele já contém a última marca. Consuma outro turno apenas quando o julgamento identificar a marca isolada nele. O mensal, o realizado e a lavra leem essas respostas. `app/ponto/adaptador_motor.py:67` · `app/ponto/adaptador_motor.py:132` · `app/ponto/turnos.py:716` · `app/ponto/turnos.py:1546` · `app/ponto/motor_calculo_v2.py:2707` · `app/ponto/services/dia_pago.py:213`

- **RED 1.** Partido 6x1, 08–17, pausa cadastrada 11–14, janela ativa. Registre `06:45 E, 11:30 S, 11:45 S, 20:30 S` e passe pelo mensal. Cobre envelope `1/4` uma vez, seus 825 min na figura reproduzida, e uma só medida de 75 na Gestão. O fragmento `1/2` de 210 fica sem crédito. Controle de contato e de blocos legítimos. Mutante `len(blocos)>1` na lista de envelopes que podem vetar. `app/ponto/registro_batida.py:187` · `app/ponto/adaptador_motor.py:132` · `app/ponto/services/fechamento.py:414` · `x_laudo_a.md:7` · `x_contrato_v5_2.md:140`
- **RED 2.** Mesmo cadastro, `09:00 E, 10:45 E, 11:00 S, 13:30 S`. Cobre IDs `1/4`, pausa posicional `2/3`, 270 min de envelope e 255 após a pausa de 15 no realizado, cada marca usada uma vez, mensal e linha do dia presentes. Gabarito de rubricas adicionais dessa fixture [nao verificado]. Mutante `next()` que exige um turno unitário externo. `app/ponto/turnos.py:672` · `app/ponto/turnos.py:716` · `app/ponto/turnos.py:1555` · `app/ponto/services/fechamento.py:977`

**Ramos financeiros, nº 3–5.** Preserve no Intermitente a resposta da main no juiz e no corte financeiro, inclusive quando o novo sinal de C9 alcançaria a reposição da saída. No 12x36 antigo, retire o piso da cauda do ramo de excedente por par e use a versão j

[truncado em 20000 de 47873 caracteres]

## 13/12 18:41 · sessao a173b2ff59de · TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO · censo · origem=Code

RESUMO: achado | proximo: fechar sem código pelo recorte medido | onde: app/docs/BACKLOG.md:806

## 1. Mapa da resposta até o espelho

1. **Colaborador responde.** O formulário web e o POST do app chegam ao mesmo núcleo. Ele valida `tipo_resposta` e opções, grava o ato `RESPOSTA` e registra a pergunta e a resposta no fio. No atendimento web, o colaborador lê “Resposta enviada”, o horário que informou e “Aguardando a supervisão conferir”. `app/chamados/views.py:1233` `app/api/views.py:2564–2618` `app/chamados/services/disputa_emissao.py:1470–1508,1598–1603,1640–1647` `app/templates/chamados/partials/_card_atendimento.html:93–108`
2. **Admin valida.** Detalhe e modal chegam a `acao_validar_pergunta` → `validar_pergunta`. A porta relê a resposta sob trava, carimba a validação e chama o plantio. O admin vê a resposta, o horário previsto quando há comparação, os alertas aplicáveis e o resultado geral da validação, inclusive reuso ou recusa. `app/chamados/views.py:483–502` `app/chamados/services/fio.py:843–880` `app/chamados/services/acoes_disputa.py:13–25,57–74` `app/chamados/services/validacao.py:764–797,811–847,892–915` `app/templates/chamados/partials/_pergunta_card.html:33–67` `app/templates/chamados/partials/modal_fio.html:221–234,285–322`
3. **A batida nasce ou é reaproveitada.** `_tipo_pelo_marco` usa primeiro o marco cobrado (`t1`), depois o marco mais próximo na grade (`t2`). Se divergem, `t1` prevalece e a divergência vai à observação interna. Se ambos faltam, há caminho que usa o motivo e grava pendência para o admin. Há também recusas, inclusive para resposta de escape e certas divergências no par de intervalo. A porta `registrar_batida` distingue criação efetiva de reuso, e o plantio vincula a pergunta de origem. `app/chamados/services/materializacao.py:547–611,714–780,1572–1605,1702–1716,1760–1786` `app/ponto/registro_batida.py:219–230`
4. **Depois do ato.** O espelho da API entrega hora, tipo e origem gravados. O calendário mostra as marcações e, quando há inversão posterior, indica de qual tipo para qual, quando e por quem. Essa inversão tem porta e trilha próprias. A renderização do espelho no APK instalado está [nao verificado]. `app/api/views.py:1436–1442` `app/templates/colaboradores/partials/_calendario_grade.html:136–137` `app/ponto/services/flip_batida.py:10–53,64–103`

## 2. Censo dos leitores da pergunta

| Superfície | O que lê hoje |
|---|---|
| Card do admin | Enunciado, estado, resposta e evidências. Quando pode validar, mostra alerta de horário incompatível ou a frase de validação existente. `app/templates/chamados/detalhe_local.html:284–287` `app/templates/chamados/partials/_pergunta_card.html:24–67,90–110` |
| Modal do fio | Enunciado, dia do fato, resposta, pendência e ações. A correção de hora já tem ramo próprio. A gaveta de detalhes repete o enunciado abreviado. `app/templates/chamados/partials/modal_fio.html:159–186,221–234,285–351,481–486` |
| Atendimento web do colaborador | Enunciado e dia, opções para escolha, relógio e opções de escape para hora. No histórico, enunciado, resposta e desfecho. `app/templates/chamados/partials/_card_atendimento.html:90–108,110–179,183–194` |
| Lote do admin | Prévia com enunciado truncado, resposta, previsto e diferença. A classe A pode incluir `hora` e `data_hora`; a classe, por si, não identifica o escopo do aviso. `app/chamados/views_cobrar.py:375–393` `app/templates/chamados/partials/_lote_preview.html:13–27` `app/chamados/services/validacao.py:1300–1337` |
| Histórico do fio | Respostas anteriores e atos da decisão. O follow-up de resposta também leva uma cópia do enunciado. `app/templates/chamados/partials/modal_fio.html:207–219` `app/chamados/models.py:4311` `app/chamados/services/disputa_emissao.py:1640–1647` |
| Outras telas do admin | “No app dele agora” lista pergunta, dia e marco. Encerramento de disputa lista pergunta, estado, marco e dia. “Resolver dia” mostra pergunta, hora declarada e ação disponível. `app/templates/colaboradores/partials/painel_colaborador.html:194–205` `app/templates/chamados/disputa_admin.html:21–29` `app/templates/ponto/partials/_veredito_dia.html:9–22` `app/colaboradores/services/calendario.py:106–138` |
| API do colaborador | `/chamados/v2/` mistura pendentes e histórico da disputa aberta em `perguntas_disputa`. `/disputa/perguntas/` usa `_item` para `perguntas`, `respondidas` e `historico`. Ambos já entregam `pergunta` e `tipo_resposta`. `app/api/views.py:988–1012,1126–1146,2485–2489,2502–2558` |
| API interna de mensageria | A fila de validação entrega enunciado, tipo, resposta e previsto. A consulta do dia entrega enunciado, resposta e vitalidade. `app/api/views_mensageria.py:524–575,1979–1980` `app/ponto/services/dia_do_colab.py:65–75` |
| Push | Abertura e recobrança convidam a responder. A regularização avisa o resultado geral. Esses corpos usam rótulos de motivo ou texto genérico. `app/chamados/services/disputa_emissao.py:1882–1887,1913–1941` `app/chamados/services/fio.py:950–961` |

A fonte para distinguir os formatos é **`PerguntaDisputa.tipo_resposta`**. O catálogo já distingue `hora`, `escolha` e `data_hora`; `conversa` é um atributo separado. Há precedente para compor um texto em `chamados/rotulos.py` e servi-lo aos dois cartões. O filtro de resposta existente é voltado à validação. O aviso preventivo pode ter um único literal no mesmo módulo, com cada leitor usando o estado que já recebe. `app/chamados/models.py:2953–2962,3331–3338` `app/chamados/catalogo/perguntas.py:41–60,112–134` `app/chamados/rotulos.py:114` `app/chamados/templatetags/chamados_tags.py:162–173` `app/templates/chamados/partials/modal_fio.html:309`

## 3. Cliente instalado e menor diff, se o aviso for mantido

**Campo novo no APK instalado:** [nao verificado]. A cópia documenta o cliente Android em outro repositório e cita as duas telas nativas, mas a leitura disponível não comprova o que a versão instalada faz com uma chave nova. O campo existente a aproveitar é **`pergunta`**, somente na apresentação da pergunta pendente. Em `/disputa/perguntas/`, aplique no uso de `_item` que monta `perguntas`. Em `/chamados/v2/`, use a pertença à partição `pendentes`, pois a lista também inclui histórico. Assim a forma do JSON fica igual e o texto gravado, usado em outras telas, continua sendo a fonte do enunciado. A exibição do campo em ambas as telas do APK instalado está [nao verificado]. `app/docs/APP-ATESTADO.md:3–6,157–164` `app/api/views.py:1005–1012,1126–1146,2502–2558` `app/chamados/services/pergunta_no_app.py:106–117`

**Diff proposto.** Um formatador puro em `app/chamados/rotulos.py` e um adaptador em `app/chamados/templatetags/chamados_tags.py`. O card e o modal chamariam o adaptador junto da validação disponível de uma hora declarada. O atendimento web o chamaria junto ao relógio da pergunta pendente. `api_chamados_v2` e `api_disputa_perguntas` usariam o mesmo formatador na apresentação de `pergunta`. É uma proposta de encaixe, com a inclusão do web para cobrir o formulário que o colaborador já usa. O conjunto fica em `chamados/`, seus templates e `api/`, fora de `ponto/`, `folha/`, fechamento e célula. `app/chamados/rotulos.py:114` `app/chamados/templatetags/chamados_tags.py:280–291` `app/chamados/services/validacao.py:195–204` `app/templates/chamados/partials/_pergunta_card.html:54` `app/templates/chamados/partials/modal_fio.html:285` `app/templates/chamados/partials/_card_atendimento.html:100–118` `app/api/views.py:1138,2512,2556` `CLAUDE.md:175–180`

- **Colaborador:** “Quando a marcação pedida está identificada, ela define se a batida será de entrada ou de saída. Confira a hora e o tipo no espelho.” `app/chamados/services/materializacao.py:547–563,749–765` `app/api/views.py:1436–1442`
- **Admin:** “Quando a marcação pedida está identificada, ela define se a batida será de entrada ou de saída. Confira a hora e o tipo no espelho do colaborador.” `app/chamados/services/materializacao.py:547–563,749–765` `app/chamados/services/validacao.py:905–915`

## 4. RED proposto

| Caso | Resultado esperado e um mutante |
|---|---|
| Hora | Uma ocorrência na pergunta pendente do colaborador e na validação correspondente do admin. **Mutante:** formatador sempre devolve vazio. `app/templates/chamados/partials/_card_atendimento.html:117` `app/templates/chamados/partials/_pergunta_card.html:54` `app/templates/chamados/partials/modal_fio.html:285` `app/api/views.py:2556` |
| Escolha | Uma pergunta de escolha fica sem aviso, mesmo com “horário” no enunciado. **Mutante:** decide pelo texto do enunciado. `app/chamados/catalogo/perguntas.py:82–85` |
| Batida falsa | A conferência de identidade de uma batida existente fica sem aviso de plantio. **Mutante:** estende o aviso a toda pergunta sobre uma batida existente. A equivalência entre “batida falsa” e algum motivo específico em produção está [nao verificado]. `app/chamados/catalogo/perguntas.py:112–115` `app/chamados/models.py:2957–2962` |
| Já respondida | Some da apresentação preventiva do colaborador. Com hora declarada, aparece ao admin enquanto a validação estiver disponível; após a validação, fica fora. **Mutante:** acrescenta a frase a toda saída de `_item`, inclusive ao histórico. `app/chamados/services/pergunta_no_app.py:106–117` `app/api/views.py:2523–2536` `app/chamados/services/fio.py:380–383` |
| Conversa | Uma conversa com `tipo_resposta='hora'` fica sem aviso. **Mutante:** remove a condição de `conversa`. `app/chamados/models.py:3331–3338` `app/chamados/tests/test_e1_v15f.py:70` |
| Texto escapado | Enunciado com `<b>&</b>` aparece como texto no HTML, com o aviso legível; no JSON, o valor decodificado continua sendo texto. **Mutante:** marca o enunciado composto como HTML seguro. `app/templates/chamados/partials/_pergunta_card.html:33` `app/templates/chamados/partials/modal_fio.html:163` `app/api/views.py:1138,2512` |

## 5. Padrão e arquivos em comum

**Single Source of Truth / fonte única.** A apresentação lê formato, estado e hora declarada das fontes já usadas. A frase tem uma origem, como o texto de validação compartilhado pelos cartões. L-001 e L-002 regem a origem e os leitores; L-007 rege a escrita do estado; L-130 define resposta vigente. `app/docs/GLOSSARIO.md:11` `app/docs/LEIS.md:59–60,65,153` `app/templates/chamados/partials/_pergunta_card.html:90–98`

| Obra | Interseção com o diff proposto |
|---|---|
| O143 | Nenhuma com os quatro arquivos indicados. `app/escala/services/previsto_cego.py:114` `app/escala/management/commands/lavrar_previsto_cego.py:23` `app/escala/services/cadastro_realidade.py:703` `app/chamados/services/fabrica_da_celula.py:354` `app/docs/BACKLOG.md:1592` |
| PAR-PELO-TURNO | Nenhuma nos pontos documentados para o núcleo e as fatias de TXT, grade/ata/espelho e retrato. Interseção com o diff em andamento [nao verificado]. `app/docs/BACKLOG.md:2160,3323–3325` |
| LOST-UPDATE-AUSENCIA | Nenhuma no serviço de ausência apontado pela fila. `app/docs/BACKLOG.md:2665` `app/ponto/services/ausencia.py:614,1743` |
| DP-LOTE-SEM-TRAVA | A porta principal documentada fica em `ponto/views.py`. `app/api/views.py` é comum **ao achado de fila** sobre justificativa, em outro trecho. Inclusão desse trecho no diff da obra [nao verificado]. `app/docs/BACKLOG.md:2488,3318` `app/ponto/views.py:1938` `app/api/views.py:1950–1970` |
| ESPURIA-TELA-RETRATADA-UM-JEITO | Nenhuma nas telas de calendário, espelho e PDF listadas. `app/docs/BACKLOG.md:2268` |
| TROCA-DE-POSTO-SEM-VINCULO | Nenhuma. O aviso daquela obra está apontado para `vincular_posto`. `app/docs/BACKLOG.md:884` `app/colaboradores/views.py:329` |

O anexo mais recente registra espera pela **SAÍDA NOTURNA** por `materializacao.py` em comum. O recorte de apresentação acima fica fora desse arquivo. A linha 807 da cópia ainda traz o registro anterior. `x3_backlog.md:1` `app/docs/BACKLOG.md:807,2602` `app/chamados/services/materializacao.py:696`

## 6. Decisão da obra e perguntas de lei

**Fechar sem código é a decisão que recomendo pelo recorte.** O HJ-092(A) já decidiu a precedência e destinou os **15 casos em que a grade estava certa** à lista do admin por colaborador e dia. Os **469** ficaram sem ação porque o recorte não permitiu dizer qual tipo estava certo. Entrega efetiva da lista, número de colaboradores distintos, inversões posteriores e dinheiro errado já exportado estão [nao verificado]. Pela L-099, o passivo de batida tem como saída a lista do admin. Pela ENTRADA-DE-OBRA, cabe registrar a saída simples e fechar. `app/docs/PROMPTS.md:2239` `app/docs/RELATO-ARQUIVO.md:46332` `app/docs/BACKLOG.md:806–807` `app/docs/LEIS.md:124` `CLAUDE.md:233–238`

O texto preventivo escolhido no anexo explica a regra antes do envio. Ele apareceria tanto quando os tipos concordam quanto quando divergem e não diria que uma batida específica mudou. O dado sustenta a lista dos 15, mas o alcance de uma queixa de comunicação ainda ativa está [nao verificado]. Isso deixa o aviso geral sem benefício demonstrado no recorte e potencialmente repetitivo. `x1_entrada.md:5,7` `x3_backlog.md:1` `app/chamados/services/materializacao.py:603–611` `CLAUDE.md:175–180,233–238`

**Perguntas de lei a subir: nenhuma neste escopo.** HJ-092(A) responde qual tipo prevalece, L-099 responde o destino do passivo e o anexo escolhe a pergunta de hora como lugar do texto. HJ-092(A) trata do plantio e, por isso, não decide aviso de inversão posterior. A ocorrência dessas inversões no recorte e sua inclusão na queixa estão [nao verificado]. Pela regra de parada, uma lacuna factual desse tipo não sobe como pergunta de lei. `app/docs/PROMPTS.md:2239` `app/docs/LEIS.md:124` `x1_entrada.md:3,7` `app/ponto/services/flip_batida.py:64–103` `CLAUDE.md:199–203`

A leitura foi feita na cópia fornecida. A confirmação independente do hash Git está [nao verificado].

## 13/12 18:40 · sessao c4b6041ec227 · RC1-1-AUSENCIA-SEM-COMPROVANTE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e o RED-CERTO com banco, depois passar ao opus | onde: app/ponto/services/ausencia.py:475

- **D1.** O campo agora diz “Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.” A `0080` existente usa a mesma frase, e o teste confere os dois literais. `app/ponto/models.py:588` · `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16` · `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:70`
- **D2.** O teste usa datas fixas e relê os lançamentos feitos por `criar_ausencia`. O pedido do colaborador entra em `aguardando_documento` e passa a `aguardando_decisao` após o anexo. Os dois lançamentos administrativos sem anexo nascem `aprovada`. O tipo que exige comprovante recebe prazo de 30/06/2026, e o tipo sem exigência recebe `None`. A condição que impede prazo nulo no primeiro caso é `if _precisa_prazo`, calculada pelo tipo e pela presença de anexo. O status explícito é aplicado separadamente. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:27` · `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:55` · `app/ponto/services/ausencia.py:475` · `app/ponto/services/ausencia.py:486` · `app/ponto/services/ausencia.py:942`
- **D3.** O diff contém só os três arquivos do brief. Em produção, as duas alterações se limitam aos literais de `help_text`. `git diff --check` passou. `app/ponto/models.py:588` · `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16` · `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:21`

**RED.** A candidata passou no ensaio em memória com persistência, precedência e efeitos externos simulados. O teste c2 sobre a base c1 falhou na comparação do `help_text` do modelo por faltar “do colaborador”. Cada patch abaixo passou isoladamente em `git apply --check` sobre a candidata e produziu a falha indicada no mesmo ensaio. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37` · `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:74`

**Dúvidas e pendências.** A suíte Django, o RED com persistência real, o SQL efetivo da `0080` e o estado em produção seguem [nao verificado]. [nao verificado]

### Mutantes independentes para `git apply` na raiz

**M1 — Modelo volta à frase c1.** Falha na comparação do `help_text`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:71`

```diff
diff --git a/app/ponto/models.py b/app/ponto/models.py
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -587,3 +587,3 @@
     exige_documento = models.BooleanField(default=False,
-        help_text='Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.')
+        help_text='Sem comprovante, o pedido é recebido e fica aguardando o documento.')
     bloqueia_ponto = models.BooleanField(default=False,
```

**M2 — Migration volta à frase c1.** Falha na comparação do `help_text` da `0080`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:74`

```diff
diff --git a/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py b/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
--- a/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
+++ b/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
@@ -15,3 +15,3 @@
                 default=False,
-                help_text='Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.',
+                help_text='Sem comprovante, o pedido é recebido e fica aguardando o documento.',
             ),
```

**M3 — Restaura a recusa do pedido sem comprovante.** Falha com `Documento obrigatorio`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -475,2 +475,4 @@
     _st_inicial, _precisa_prazo = estado_inicial(tipo, bool(documento))
+    if _precisa_prazo and not status:
+        raise AusenciaInvalida('Documento obrigatorio')
     _prazo_doc = None
```

**M4 — Retira o prazo do pedido do colaborador.** A asserção recebe `None` em vez de 30/06/2026. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:41`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo and status:
         import datetime as _dt_a4
```

**M5 — Suprime a transição após o anexo.** O estado permanece `aguardando_documento`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:49`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1033,3 +1033,3 @@
             antes={'documento': _nome_antes}, depois={'documento': getattr(ausencia.documento, 'name', None)})
-    if ausencia.status == 'aguardando_documento':
+    if False:
         mudar_estado(ausencia, 'aguardando_decisao', por=por,
```

**M6 — Ignora a aprovação explícita.** Os dois lançamentos administrativos falham na asserção de `aprovada`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:66`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -485,3 +485,3 @@
         data_fim=data_fim, minutos=minutos, hora_extra_100=hora_extra_100,
-        descricao=descricao, status=(status or _st_inicial),
+        descricao=descricao, status=_st_inicial,
         prazo_documento=_prazo_doc, registrado_por=registrado_por,
```

**M7 — Retira o prazo da aprovação para tipo que exige comprovante.** A asserção recebe `None` em vez de 30/06/2026. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:67`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo and status != 'aprovada':
         import datetime as _dt_a4
```

**M8 — Atribui prazo à aprovação para tipo sem exigência.** A asserção recebe 30/06/2026 em vez de `None`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:67`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo or status == 'aprovada':
         import datetime as _dt_a4
```

## 13/12 18:38 · sessao ec274b2b125a · - · - · origem=Ronald (tmux)

A6 e C1 caem. A L-132 faz prevalecer a troca confirmada de vínculo mesmo com feriado em D. O motor já aplica essa ordem e mantém `< 6 h` para a herança sem a troca. `app/docs/LEIS.md:155` · `app/ponto/motor_calculo_v2.py:2799` · `x_contrato_v5_2.md:69` · `x_contrato_v5_2.md:138`

- **A1 bloqueia.** O adaptador da obra só vincula fragmentos a envelopes com mais de um bloco. O veto mensal depende desse vínculo. A cura é casar propostas estritamente contidas com todo envelope fechado vencedor, conservando identidade nas pontas coincidentes. RED Partido 08–17, pausa 11–14, E06:45/S11:30/S11:45/S20:30 pela porta de batidas. Crédito só a 1/4, ponta 75 uma vez, sem 1/2. Mutante `len(blocos)>1`. `app/ponto/adaptador_motor.py:67` · `app/ponto/adaptador_motor.py:138` · `app/ponto/adaptador_motor.py:180` · `app/ponto/motor_calculo_v2.py:2710` · `app/ponto/registro_batida.py:171` · `x_contrato_v5_2.md:99` · `x_contrato_v5_2.md:142`
- **A2 bloqueia.** A pós-passagem criada pela obra presume que a marca final está num turno unitário. Na figura 08–17, pausa 11–14, E09/E10:45/S11/S13:30, o juiz propõe E1/S4, pausa 2/3, com a última marca no próprio turno aberto. Fechar no próprio turno e transportar a pausa julgada, conservando o caminho unitário para as outras figuras. RED pela batida humana e fechamento, sem duplicar marca ou abortar, realizado posicional 270−15=255. Mutante `next()` sem guarda. Rubrica financeira exata [nao verificado]. `app/ponto/turnos.py:581` · `app/ponto/turnos.py:672` · `app/ponto/turnos.py:716` · `app/ponto/turnos.py:1555` · `app/ponto/registro_batida.py:213` · `app/ponto/services/fechamento.py:977`
- **A3 bloqueia.** O Intermitente herda a reconstrução bruta do C9 e passa de 720 a 975 trabalhados. Preservar seu recorte legado e carregar o sinal C9. RED DNA 19–07, janela ativa, E19/S11:15+1, sem decisão, T720/HE0. Mutante `if c9` restaura bruto indistintamente. `app/ponto/motor_calculo_v2.py:3221` · `app/ponto/motor_calculo_v2.py:3980` · `app/docs/PROMPTS.md:3160` · `x_contrato_v5_2.md:78`
- **A4 bloqueia.** O novo piso pela cauda autorizada alcança a versão antiga do 12x36. Restaurar a faixa legada sob a versão antiga já fornecida. RED competência 10 aberta, escala 08–16 prevista 480, E07:30/S11:30, aprovação 30 pela porta, HE0 no mensal e na lavra; preservar o controle 240/360 de C37. Mutante repõe o piso na versão antiga. `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/motor_calculo_v2.py:3331` · `app/core/regua_cct.py:462` · `app/ponto/portas/he.py:178` · `x_contrato_v5_2.md:190` · `x_contrato_v5_2.md:238`
- **A5 bloqueia.** O lançamento final legado ganha uma nova contribuição de banco por par e mistura duração de dois pares. Alocar o excedente diário aos trechos que o compõem e manter as pontas com seus donos. RED Comercial aberto 08–16 sem pausa declarada, janela desligada, E06/S15 e E19/S19:30 no mesmo D, base 540+30, HE60+30, contribuições 480+0. O mutante põe 90 no último par e passa na soma mensal. Fixture completa em banco [nao verificado]. `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:2198` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/motor_calculo_v2.py:3599` · `app/ponto/motor_calculo_v2.py:3825` · `x_contrato_v5_2.md:87`
- **A7 a A10 bloqueiam.** Uma foto por colaborador desde antes dos juízos de borda, incluindo o O85, corrige o carregador repetido. A falha da empresa deve chegar ao mesmo estado desconhecido em vez de abortar ou se confundir com janela desligada. O segundo escritor de DSR precisa da mesma guarda de HE desconhecida. O mensal deve colher avisos relevantes do O85 antes de decidir preservação. REDs independentes para alteração concorrente entre fatias, falha de consulta sem DSR novo, feriado órfão com aviso e preservação da lavra, e falha seletiva de empresa com a linha presente. Mutantes deslocam a foto, omitem a falha de HE, descartam as anomalias órfãs ou removem o savepoint. `app/ponto/services/fechamento.py:372` · `app/ponto/services/fechamento.py:414` · `app/ponto/services/fechamento.py:983` · `app/ponto/services/fechamento.py:1060` · `app/ponto/motor_calculo_v2.py:1615` · `app/ponto/motor_calculo_v2.py:1635` · `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3885` · `x_contrato_v5_2.md:100` · `x_contrato_v5_2.md:110` · `x_contrato_v5_2.md:178`
- **B5 bloqueia.** O erro legado já tem produtor. Escala 12x36, D 23:55–08:00, E00:20/S08 de D+1 julgados em D, parcial paga de 25 min sem período em D pela porta. A chave civil perde o crédito do atraso de 25 min. Consumir o mapa do dia julgado no fechamento e na lavra. O mutante volta a converter a entrada em data civil. `app/ponto/turnos.py:297` · `app/ponto/motor_calculo_v2.py:2474` · `app/ponto/views.py:2628` · `app/ponto/services/credito_parcial.py:73` · `app/ponto/services/fechamento.py:1275` · `app/ponto/services/dia_pago.py:308` · `x_contrato_v5_2.md:54`
- **C5 bloqueia.** A obra substitui o critério aberto+órfã por todo C9 e o snapshot conserva a classificação antiga. Tirar o C9 fechado da origem de “pares separados”, preservando seu sinal de conferência. RED do lavrador com 08–12, E07/S17, teto480/vão600, par fechado e C9 presente no motor, sem item falso de aberto+órfã. Mutante volta a selecionar todos os C9. `app/ponto/turnos.py:204` · `app/ponto/turnos.py:1620` · `app/ponto/services/teto_na_lista.py:68` · `app/ponto/services/teto_na_lista.py:110` · `app/escala/services/cadastro_realidade.py:438` · `app/ponto/tests/test_col129_teto_vira_lista.py:209`

FILA para o semanal sem produtor encontrado, política de marcas legítimas simultâneas impedidas pela chave do banco e revisão geral dos valores de reserva. Determinismo P10 e os controles de ausência continuam exigidos. `app/core/regua_cct.py:40` · `app/core/regua_cct.py:378` · `app/ponto/models.py:109` · `app/ponto/motor_calculo_v2.py:1512` · `app/ponto/motor_calculo_v2.py:3800` · `x_contrato_v5_2.md:115` · `x_contrato_v5_2.md:238`

## 13/12 18:36 · sessao 021f22b299be · - · - · origem=Ronald (tmux)

- **A11/B1/B2 — BLOQUEIA.** A main já permitia o recálculo genérico de exportada fora da 09/2026 guardada. O POST e o `--apply` vazio chegam sem motivo e o serviço registra a ausência. Decisão de HE, batida, célula e regeneração chegam por eventos ou pela mesma porta. K6 consulta TXT vigente, com holerite como marco distinto. A obra entrega a mesma apuração nova a exportadas, exclui a exportada da preservação mensal e acrescenta preservação por dia ao DiaPago. A combinação pode gravar mensal parcial com lavra antiga, ou relavrar também o ajuste se o aviso vier sem dia. Teste pela porta genérica com competência 10 sinteticamente entregue, 12x36 08–16, E07:30/S11:30, previsto 480 e `sim`, para a diferença 0→30 descrita em A4. Restaurar igualdade exige equivalência de apuração, conteúdo e escrita pelo caminho existente. Voltar só a condição de preservação ou exigir motivo deixa a diferença. A seleção de uma apuração integral da main por mecanismo já existente fica [nao verificado]. O cartório e o retrato têm atos independentes. Restaurar a forma legada de ata na relavra entregue e testar separadamente `processar_cartorio --apply --forcar`; a identidade pode continuar em memória. No retrato, exigir paridade no novo motivo que vem do fechamento/classificador antes de propor qualquer tratamento local. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:728` · `app/ponto/services/fechamento.py:978` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1105` · `app/ponto/services/fechamento.py:1439` · `app/ponto/services/fechamento.py:1505` · `app/ponto/services/fechamento.py:1854` · `app/ponto/services/fechamento.py:2247` · `app/ponto/services/dia_pago.py:416` · `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/portas/he.py:250` · `app/ponto/services/cartorio.py:751` · `app/ponto/services/cartorio.py:2191` · `app/folha/management/commands/lavrar_retrato_folha.py:77` · `app/docs/LEIS.md:160` · `app/docs/LEIS.md:161`
- **B5 — BLOQUEIA.** O legado agrupa o atraso pela entrada civil, embora o motor e o DiaPago recebam a jornada julgada. RED proposto com Comercial, D 23:50–07:50, E00:20/S07:50 de D+1 e declaração de 30 min sem período em D+1. O atraso de 30 pertence a D e continua devido. O controle declara em D e abate. A cura usa o mapa do motor no agrupamento comum do qual dependem mensal e lavra. O mutante restaura `.date()` da entrada. Execução da fixture [nao verificado]. `app/ponto/turnos.py:244` · `app/ponto/motor_calculo_v2.py:2479` · `app/ponto/motor_calculo_v2.py:2564` · `app/ponto/services/credito_parcial.py:73` · `app/ponto/services/fechamento.py:1275` · `app/ponto/services/dia_pago.py:308` · `app/ponto/tests/test_credito_no_proprio_dia.py:70`
- **B6 — BLOQUEIA.** A obra separa `medida` de `pendente` na origem e perde essa distinção na lista que a recusa automática soma. O reconciliador pode gravar `não` com a foto desconhecida se a consulta prévia de decisão vigente e a escrita ainda funcionarem. RED no fluxo vigia/outbox existente de 08–18, E07:51/S18, piso zero e limite 15, dia julgado e competência aberta. Falhar apenas a consulta da foto, exigir 9 visíveis e nenhuma recusa. Controle com foto vazia autoriza a avaliação automática. Matar mutante que soma aviso visual ou converte ausência em zero. `app/ponto/motor_calculo_v2.py:1630` · `app/ponto/motor_calculo_v2.py:2152` · `app/ponto/janela_he.py:197` · `app/ponto/services/espelho.py:419` · `app/ponto/services/he_pendente_lavrado.py:69` · `app/ponto/services/ponta_pequena.py:65` · `app/chamados/reconciliador.py:1609` · `app/ponto/portas/he.py:366` · `app/ponto/tests/test_ponta_pequena_prazo_evento.py:9`
- **B7 — BLOQUEIA.** A obra omite o colaborador no recorte de `calcular_devido`, o leitor de correção de folga obtém `None` e a Pauta perde o comparativo/aviso apesar de poder conservar itens da alteração. Usar a resposta com aviso existente e a mesma Pauta, sem publicar o gravado como devido. RED no POST existente de folga em 09 guardada, janela ativa, par com ponta e falha da consulta de HE. Cobrar gravado intacto e um aviso ao DP com motivo, batidas e escala. O mutante omite o colaborador ou substitui desconhecido pelo gravado. `app/ponto/services/fechamento.py:1195` · `app/ponto/services/fechamento.py:1414` · `app/ponto/services/fechamento.py:2149` · `app/escala/folgas.py:840` · `app/escala/views_plano_folgas.py:174` · `app/escala/tests/test_folga_alcanca_o_dia.py:269` · `app/pautas/services.py:117` · `x_aval.txt:1`
- **C5 — BLOQUEIA.** A main projetava E aberta com S órfã carimbada. A obra projeta todo C9, produzido em turno fechado, para snapshot e texto que continuam dizendo “par separado”. RED pela lavra real com escala 08–12, E08/S18, teto 480 e vão 600; exigir C9 fechado e nenhuma publicação como separado. Menor recorte no sítio de origem é retirar o C9 fechado da lista legada, mantendo seu significado financeiro e deixando para a fatia 3 a projeção administrativa que o represente como fechado. Mutante readmite todo C9 na lista. `z_diff_fechamento_turnos.patch:1` · `app/ponto/turnos.py:204` · `app/ponto/turnos.py:1620` · `app/ponto/services/teto_na_lista.py:100` · `app/ponto/services/teto_na_lista.py:109` · `app/escala/services/cadastro_realidade.py:438` · `app/ponto/tests/test_col129_teto_vira_lista.py:201`

## 13/12 18:35 · sessao d33e547d2164 · RC1-1-AUSENCIA-SEM-COMPROVANTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: alinhar a frase ao alcance do pedido comum | onde: app/ponto/models.py:588

- **D1 — Cumprida.** O campo contém a frase literal do brief. `app/ponto/models.py:588`
- **D2 — Cumprida na cópia.** A `0080` contém um `AlterField`, depende de `0079_alter_batida_origem_s84` e é a única folha de `ponto`. Só muda `help_text`: sem DDL ou alteração de dados da aplicação esperados, além do registro da migration como aplicada. SQL efetivo e colisão na main viva [nao verificado]. `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6` `app/ponto/migrations/0051_tipoausencia.py:20`
- **D3 — Cumprida no diff.** Só mudam campo, migration e teste. Estado, prazo, anexo e fila do DP seguem pelo código existente. `x_diff_obra.txt:1` `app/ponto/services/ausencia.py:475` `app/ponto/services/ausencia.py:1034` `app/ponto/services/ausencia.py:1139`
- **D4 — Cumprida no teste.** Usa datas fixas e as portas reais, relê estado, prazo e anexo e confere a frase exata. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:20`

**BLOQUEIA**

1. **A obra criou a promessa ampla; os estados já existiam.** App web e API recebem pedidos novos sem anexo em `aguardando_documento` quando o tipo exige. Painel e INSS administrativo gravam `aprovada`, assim como copiloto, veredito do dia e férias materializadas. Férias avulsas são barradas pela origem. A API de anexar exige arquivo para anexar. O cron encaminha ao DP depois do vencimento; a criação automática de falta usa o escritor comum. App nativo [nao verificado]. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/ponto/views.py:2636` `app/ponto/views.py:2648` `app/ponto/services/checar_ausencia.py:47` `app/ponto/services/veredito_celula.py:505` `app/ponto/services/ausencia.py:1391` `app/ponto/services/ausencia.py:330` `app/api/views.py:3093` `app/ponto/services/ausencia.py:1178` `app/ponto/management/commands/marcar_abandono_provisorio.py:76`

**FILA**

1. **Preexistente.** A ajuda do app web manda anexar e a tela mostra “obrigatório” por tipo pago, embora o campo permita enviar vazio. Cadastro e lista usam rótulos próprios. `app/templates/ponto/submeter_ausencia.html:9` `app/templates/ponto/submeter_ausencia.html:52` `app/templates/ponto/submeter_ausencia.html:84` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/templates/ponto/tipos_ausencia.html:43`
2. **Preexistente.** Atestados Lote consulta e exporta. O lote de aprovação pode barrar uma ausência já recebida sem anexo e atribuir o bloqueio a “anexo com tipo que desconta”. `app/relatorios/views.py:385` `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2455` `app/ponto/views.py:2472`
3. **Preexistente.** A frase antiga literal fica na `0051`. A documentação registra a recusa histórica; o docstring do selo ainda fala dela no presente, embora o teste confira o recebimento. `app/ponto/migrations/0051_tipoausencia.py:20` `app/docs/TICKETS.md:1039` `app/ponto/tests/test_a4_estados_com_porta.py:27` `app/ponto/tests/test_a4_estados_com_porta.py:112`

**RED.** O anexo registra candidata verde e quatro falhas pelos motivos esperados: frase antiga, recusa, prazo `None` e transição ausente. Os quatro patches passaram em `git apply --check`. A linha `volta rc=0` só informa o retorno. Execução independente na base e suíte Django [nao verificado]. `x_red.txt:1` `x_red.txt:2` `x_red.txt:3` `x_red.txt:4` `x_red.txt:5` `x_red.txt:6` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:4`

## 13/12 18:35 · sessao dff3bef1073d · - · - · origem=Ronald (tmux)

- **B3/C3, BLOQUEIA.** O atestado perde a publicação positiva e trata `cadastro_zero` sem aviso gravado como lista limpa. A cura fica no `medir → concluir → lavrar → estado_da_porta`, transportando dia, base inclusive zero e estado, e declarando `NÃO MEDIDO` quando falta evidência. O RED em 11/2026 passa C30 sem dia pelo mensal, classificador e selo com outro colaborador apto, e confere as três recusas. Mata `continue` no retido sem aviso, base lida de trabalhado e carimbo que descarta prova positiva. A conta por família fica na bateria e na fatia 2/4. `app/folha/porta_export.py:585` · `app/folha/porta_export.py:669` · `app/folha/porta_export.py:797` · `app/folha/porta_export.py:889` · `app/folha/porta_export.py:1385` · `app/folha/porta_export.py:1495` · `x_contrato_v5_2.md:246` · `x_contrato_v5_2.md:249`
- **B4, BLOQUEIA.** Comercial 6x1, 08–16, sem pausa declarada, janela ativa, batidas 08:00/16:30 e `sim` produzem estaticamente T510/base480/HE30/intra60. O teto lê base 480 menos previsto 480 e a porta compara com HE30 e veta. Manter a 7ª testemunha legada no seu domínio e tirar a comparação incompatível do veto PAR, mantendo diagnóstico e prova financeira independente. O mutante reinsere esse diagnóstico em `falhas_proprias`. Execução ponta a ponta [nao verificado]. `app/escala/models.py:603` · `app/escala/utils.py:2385` · `app/ponto/motor_calculo_v2.py:2023` · `app/ponto/motor_calculo_v2.py:2091` · `app/ponto/motor_calculo_v2.py:2233` · `app/ponto/motor_calculo_v2.py:3676` · `app/ponto/motor_calculo_v2.py:3825` · `app/folha/porta_export.py:371` · `app/folha/porta_export.py:789` · `x_contrato_v5_2.md:248`
- **C4, BLOQUEIA na entrega obrigatória.** C16/C17 Partido e C26 Partido noturno exigem a conta pela regra e P9. A exigência adicional de reproduzir exatamente cada geometria injetada pelo juiz em lavra integral é extra. C06 com PKs invertidos cobra o filtro. C27 aceita a composição 60/245. A unicidade no banco impede as batidas simultâneas que essas exigências adicionais pressupõem. C30a/b/c exigem lote → fechamento → foto TXT, inclusive no caso `cadastro_zero` sem data. O produtor natural de C30a sem injeção fica [nao verificado]. C19 exige chamador de produção, e o selo atual aceita referência. O RED do TXT deve isolar lista não vazia com `valor=0` nas três portas. P9 e os rótulos distintos de C38 seguem obrigatórios. `app/docs/LEIS.md:159` · `app/ponto/models.py:109` · `app/ponto/tests/test_par_pelo_turno_he_c31.py:43` · `app/ponto/tests/test_par_pelo_turno_he_c22.py:102` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:106` · `app/ponto/tests/test_par_pelo_turno_he_c27.py:108` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:125` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:73` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:47` · `x_contrato_v5_2.md:241` · `x_contrato_v5_2.md:246` · `x_contrato_v5_2.md:247`
- **Dois vermelhos.** No recorte reduzido, o fuzz cura no produto ao retirar a serialização de `identidade_batida` em célula e ata. Os únicos leitores da chave nova são testes, e a identidade interna do juiz segue em `turnos.py:56`. O riscado falha porque o mesmo aviso de 6 min chega com `identidade_par` e `instante_batida`. Se o transporte mínimo conserva esses campos, a cura é comparar os quatro campos do aviso no teste e preservar as asserções de riscado e de conta. `app/escala/utils.py:328` · `app/ponto/services/cartorio.py:751` · `app/escala/tests/test_grade_fuzz.py:96` · `app/ponto/motor_calculo_v2.py:2159` · `app/ponto/services/espelho.py:737` · `app/colaboradores/tests/test_relogio_riscado_calendario.py:155`
- **Laço.** O gatilho histórico fica [nao verificado] porque o anexo só traz nomes e o recibo da inteira prova duas falhas em uma volta. **REDUZIR ESCOPO** vem da ordem explícita do aval. `CLAUDE.md:204` · `x_laudos_anteriores.txt:1` · `x_vizinhos.txt` [nao verificado] · `x_aval.txt:1`

## 13/12 18:32 · sessao 788b7d98378f · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 6 | proximo: executar a sonda na cópia de ensaio | onde: app/chamados/services/fio.py:1480

```python
import sys

sys.dont_write_bytecode = True

import logging
import re
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from functools import lru_cache
from importlib import import_module
from types import SimpleNamespace
from unittest.mock import patch

from django.db import DatabaseError, connection, transaction
from django.db.models import BooleanField, Case, OuterRef, Q, Value, When
from django.utils import timezone

NV = "[nao verificado]"
COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
UM_DIA = timedelta(days=1)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)


class FalhaDeLeitura(BaseException):
    def __init__(self, tipo):
        self.tipo = tipo


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def somente_leitura(executar, sql, params, many, contexto):
    # A transação READ ONLY também é imposta pelo PostgreSQL.
    if not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise FalhaDeLeitura("ComandoForaDaLeitura")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise FalhaDeLeitura("BloqueioDeLinha")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        # Preserva a falha mesmo quando o leitor da aplicação captura Exception.
        raise FalhaDeLeitura(type(erro).__name__) from erro


def falha_registrada(_logger, _operacao, erro, **_contexto):
    # app/core/observ.py:73 — leva a falha ao resultado, sem publicar o log.
    raise FalhaDeLeitura(type(erro).__name__) from erro


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    # app/core/utils.py:6 — lê a identidade que o juiz espera, sem inicializá-la.
    from django.contrib.auth.models import User

    try:
        return User.objects.only("pk").get(username="sistema")
    except User.DoesNotExist as erro:
        raise FalhaDeLeitura(type(erro).__name__) from erro


def observar(funcao, *args, campo=None):
    # app/chamados/juizes.py:525 e app/chamados/services/disputa_emissao.py:47
    # Os dois leitores têm except best-effort. O trace se limita ao corpo chamado.
    observado = None

    def eventos(frame, evento, arg):
        nonlocal observado
        if evento == "exception" and isinstance(arg[1], Exception):
            raise FalhaDeLeitura(type(arg[1]).__name__) from arg[1]
        if evento == "return" and campo is not None:
            observado = frame.f_locals.get(campo)
        return eventos

    def entrar(frame, evento, _arg):
        if evento == "call" and frame.f_code is funcao.__code__:
            return eventos
        return None

    anterior = sys.gettrace()
    try:
        sys.settrace(entrar)
        resposta = funcao(*args)
    finally:
        sys.settrace(anterior)
    return resposta, observado


class Contagem:
    def __init__(self):
        self.unidades = set()
        self.colabs = set()
        self.dias = set()
        self.sem_dia = set()
        self.referencias_sem_turno = set()
        self.grupos = set()

    def incluir(self, cid, dia, unidade, referencia, grupo):
        self.unidades.add(unidade)
        self.colabs.add(cid)
        if dia is None:
            self.sem_dia.add(unidade)
            if referencia is not None:
                self.referencias_sem_turno.add((cid, referencia))
        else:
            self.dias.add((cid, dia))
        if grupo is not None:
            self.grupos.add(grupo)

    def resumo(self, entregue):
        return {
            "unidades": len(self.unidades),
            "colaboradores_distintos": len(self.colabs),
            "colab_dias_turno_distintos": len(self.dias),
            "colab_dias_turno_em_competencia_exportada": len(self.dias) if entregue else 0,
            "unidades_sem_dia_do_turno": len(self.sem_dia),
            "colab_datas_de_referencia_sem_turno": len(self.referencias_sem_turno),
            "colab_datas_de_referencia_em_competencia_exportada": (
                len(self.referencias_sem_turno) if entregue else 0
            ),
            "grupos_indice_distintos": len(self.grupos),
        }


class Sonda:
    def __init__(self):
        from chamados.services.vigia_fio import _em_operacao
        from colaboradores.queries import empresas_visiveis
        from folha.export import competencia_entregue
        from folha.models import ExportacaoDominio, anotar_vigencia, so_vigentes
        from ponto.janelas import janela_fechamento

        # app/chamados/services/vigia_fio.py:282,556
        self.empresas = {e.pk: e for e in _em_operacao(empresas_visiveis())}
        self.janelas = {
            (eid, mes, ano): janela_fechamento(mes, ano, empresa)
            for eid, empresa in self.empresas.items()
            for mes, ano in COMPETENCIAS
        }
        self.dados = defaultdict(Contagem)
        self.secoes = {}

        registros = ExportacaoDominio.objects.filter(
            empresa_id__in=self.empresas, mes__in=(10, 11, 12), ano=2026,
        ).only("empresa_id", "mes", "ano", "gerado_em", "invalidada_em")
        vigentes = defaultdict(list)
        for reg in so_vigentes(anotar_vigencia(list(registros))):
            vigentes[reg.empresa_id, reg.mes, reg.ano].append(reg)
        self.entregas = {
            chave: competencia_entregue(*chave, exportacoes=vigentes[chave])
            for chave in self.janelas
        }

    def secao(self, universo, *casos):
        self.secoes[universo] = casos

    def chave(self, colab, dia):
        from ponto.janelas import janela_atual

        if dia is None or colab.empresa_id not in self.empresas:
            return None
        _, fim = janela_atual(dia, self.empresas[colab.empresa_id])
        chave = (colab.empresa_id, fim.month, fim.year)
        return chave if chave in self.janelas else None

    def marcar(self, secao, colab, dia, *casos, unidade=None, referencia=None, grupo=None):
        chave = self.chave(colab, dia if dia is not None else referencia)
        if chave is None:
            return
        if unidade is None:
            unidade = (colab.pk, dia)
        for rotulo in ("universo", *casos):
            self.dados[chave, secao, rotulo].incluir(
                colab.pk, dia, unidade, referencia, grupo,
            )

    def publicar(self, item):
        if not self.janelas:
            print({"item": item, "universo": "universo vazio"}, flush=True)
            return
        for chave in sorted(self.janelas):
            eid, mes, ano = chave
            for secao, casos in self.secoes.items():
                base = {
                    "item": item, "empresa_id": eid,
                    "competencia": f"{mes:02d}/{ano}", "recorte": secao,
                }
                universo = self.dados[chave, secao, "universo"]
                entregue = self.entregas[chave]
                if not universo.unidades:
                    print({**base, "universo": "universo vazio"}, flush=True)
                    continue
                print({**base, "universo": universo.resumo(entregue)}, flush=True)
                print({
                    **base, "resultado": {
                        caso: self.dados[chave, secao, caso].resumo(entregue)
                        for caso in casos
                    },
                }, flush=True)


def perguntas(sonda):
    from chamados.models import PerguntaDisputa

    return PerguntaDisputa.objects.filter(
        disputa__colaborador__empresa_id__in=sonda.empresas,
    )


def carregar_perguntas(qs):
    return qs.select_related(
        "disputa__colaborador__empresa", "celula",
        "chamado_destino__celula", "disputa__chamado__celula",
    ).prefetch_related("decisoes")


def envelope(sonda):
    return (
        min(ini for ini, _ in sonda.janelas.values()),
        max(fim for _, fim in sonda.janelas.values()),
    )


def bloco_1(s):
    from chamados.juizes import _celula_furada, dia_sem_trabalho
    from chamados.services.materializacao import _coberto_por_ausencia
    from colaboradores.models import Colaborador
    from ponto.catalogo.ausencias import parciais_vigentes
    from ponto.models import Ausencia
    from ponto.services.lastro import marcos_apagados
    from ponto.turnos import (
        CargaDaJanela, _pelo_efeito, _q_cobertura, cobre_parte_do_dia,
        dia_do_turno_da_celula,
    )

    sec = "parcial_vencedora_na_cobranca"
    s.secao(sec, "ambos_calam", "ambos_calam_com_prova_no_rotulo_de_ausencia",
            "a_cala_b_acusa", "a_cala_b_sem_resposta", "b_cala_a_nao")
    parciais = parciais_vigentes()
    for eid, mes, ano in s.janelas:
        ini, fim = s.janelas[eid, mes, ano]
        ids = _pelo_efeito(Ausencia.objects.filter(
            colaborador__empresa_id=eid, tipo__in=parciais,
        ), "cobranca").filter(_q_cobertura(ini, fim)).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        carga = CargaDaJanela(colabs, ini, fim)
        for colab in colabs:
            for data, ausencia in carga.cobertura(colab, "cobranca").items():
                if not cobre_parte_do_dia(ausencia, parciais=parciais):
                    continue
                dia = dia_do_turno_da_celula(data)
                a = _coberto_por_ausencia(colab, dia)
                b, _ = observar(_celula_furada, colab, dia.isoformat())
                casos = []
                if a and b is False:
                    casos.append("ambos_calam")
                    cel = carga.celula(colab.pk, data)
                    if (
                        cel is not None and cel.trabalha is not False
                        and (cel.ata or {}).get("tipo_dia") == "ausencia"
                        and dia_sem_trabalho(cel)
                        and marcos_apagados(cel, incluir_sem_par=True, apenas_apagados=True)
                    ):
                        casos.append("ambos_calam_com_prova_no_rotulo_de_ausencia")
                if a and b is True:
                    casos.append("a_cala_b_acusa")
                if a and b is None:
                    casos.append("a_cala_b_sem_resposta")
                if not a and b is False:
                    casos.append("b_cala_a_nao")
                s.marcar(sec, colab, dia, *casos)


def bloco_2(s):
    from chamados.catalogo.query import texto_pergunta_com_data
    from chamados.juizes import ausencia_parcial_cobra_o_resto
    from chamados.models import DisputaSupervisao
    from chamados.services.disputa_emissao import MOTIVOS_DATADOS_SET, _data_furo_da_grade
    from colaboradores.models import Colaborador
    from escala.models import CelulaDia
    from escala.services.leitor_celula import grade_da_celula
    from folha.causas import classificar_causa
    from ponto.services.fechamento import vinculo_de_referencia
    from ponto.turnos import CargaDaJanela, dia_do_turno_da_celula
    from relatorios.furos import contagem_de_marcos, marcos_apagados

    s.secao("causa", "omite_previsto", "omite_furo_nominal", "muda_causa",
            "furo_sem_marco_nominal_na_grade")
    s.secao("emissao_sem_data", "leitor_sem_data", "leitor_devolve_dia")
    parciais_com_furo = defaultdict(set)
    for chave, (ini, fim) in s.janelas.items():
        eid, _, _ = chave
        ids = CelulaDia.objects.filter(
            colaborador__empresa_id=eid, data__range=(ini, fim),
            ata__cobertura_parcial=True,
        ).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        carga = CargaDaJanela(colabs, ini, fim)
        for colab in colabs:
            cels = carga.celulas_de(colab.pk, ini, fim)
            escalas = carga.vinculos_de(colab.pk)
            grade = grade_da_celula(
                colab, ini, fim, celulas={d: c for (_, d), c in cels.items()},
                escalas=escalas,
            )
            if grade["isento_ponto"]:
                continue
            esc = vinculo_de_referencia(colab.pk, ini, fim, escalas, cels)
            regua = {"classe": getattr(esc, "regua_classe", "") or ""}
            atual = classificar_causa(grade, regua=regua)
            for i, linha in enumerate(grade["dias"]):
                if not ausencia_parcial_cobra_o_resto(linha):
                    continue
                dia = dia_do_turno_da_celula(linha["data"])
                _, furados = contagem_de_marcos(linha)
                if furados:
                    parciais_com_furo[colab.pk].add(dia)
                # Mede a sensibilidade do classificador ao rótulo com o resto da grade intacto.
                dias = list(grade["dias"])
                dias[i] = dict(linha, tipo_dia="trabalho")
                contraste = classificar_causa(dict(grade, dias=dias), regua=regua)
                casos = []
                if contraste["dias_previstos"] > atual["dias_previstos"]:
                    casos.append("omite_previsto")
                if contraste["dias_furo"] > atual["dias_furo"] and marcos_apagados(
                    linha["celulas"], linha["marcos"],
                ):
                    casos.append("omite_furo_nominal")
                if contraste["causa"] != atual["causa"]:
                    casos.append("muda_causa")
                if furados and not marcos_apagados(linha["celulas"], linha["marcos"]):
                    casos.append("furo_sem_marco_nominal_na_grade")
                s.marcar("causa", colab, dia, *casos)

    disputas = DisputaSupervisao.objects.filter(
        colaborador_id__in=parciais_com_furo,
    ).select_related("colaborador__empresa", "chamado")
    for disputa in disputas.iterator(chunk_size=500):
        motivos = [
            motivo for motivo in set(disputa.motivos or ()) & MOTIVOS_DATADOS_SET
            if texto_pergunta_com_data(motivo, disputa.contexto) is None
        ]
        if not motivos:
            continue
        resposta, dia = observar(_data_furo_da_grade, disputa, campo="ref")
        if dia not in parciais_com_furo[disputa.colaborador_id]:
            continue
        caso = "leitor_sem_data" if resposta is None else "leitor_devolve_dia"
        for motivo in motivos:
            s.marcar("emissao_sem_data", disputa.colaborador, dia, caso,
                     unidade=(disputa.pk, motivo))


def bloco_3(s):
    from chamados.management.commands.backfill_decisoes_pergunta import admin_decidiu_sem_ato
    from chamados.models import PerguntaDisputa
    from chamados.services.fio import perguntas_sobre_batida_retratada

    s.secao("retratadas", "admin_sem_ato")
    s.secao("familia_do_indice", "em_grupo_duplicado", "grupo_pre_horizonte",
            "grupo_misto", "grupo_colide_0053", "grupo_com_linha_sem_referencia",
            "em_grupo_duplicado_e_admin_sem_ato")
    migracao = import_module("chamados.migrations.0053_pergunta_unica_por_familia")
    indice = next(c for c in PerguntaDisputa._meta.constraints
                  if c.name == "pergunta_unica_por_episodio")
    retratadas = perguntas_sobre_batida_retratada()["pks"]
    sem_ato = set(admin_decidiu_sem_ato(pks=retratadas))
    linhas = list(perguntas(s).filter(pk__in=retratadas)
                  .select_related("disputa__colaborador__empresa").annotate(
                      elegivel_0053=Case(When(indice.condition, then=Value(True)),
                                          default=Value(False), output_field=BooleanField()),
                  ))
    grupos = defaultdict(list)
    for p in linhas:
        s.marcar("retratadas", p.disputa.colaborador, None,
                 *(("admin_sem_ato",) if p.pk in sem_ato else ()),
                 unidade=p.pk, referencia=p.data_evento)
        if p.motivo in migracao.MOTIVOS_BATIDA:
            grupos[p.batida_origem_id, p.motivo].append(p)

    for chave, membros in grupos.items():
        elegiveis = sum(p.elegivel_0053 for p in membros)
        pre = sum(p.data_evento is not None and p.data_evento < migracao.HORIZONTE_DO_FATO
                  for p in membros)
        grupo_casos = []
        if len(membros) > 1:
            grupo_casos.append("em_grupo_duplicado")
            if pre == len(membros):
                grupo_casos.append("grupo_pre_horizonte")
            if pre and elegiveis:
                grupo_casos.append("grupo_misto")
            if elegiveis >= 2:
                grupo_casos.append("grupo_colide_0053")
            if any(p.data_evento is None for p in membros):
                grupo_casos.append("grupo_com_linha_sem_referencia")
        for p in membros:
            casos = list(grupo_casos)
            if grupo_casos and p.pk in sem_ato:
                casos.append("em_grupo_duplicado_e_admin_sem_ato")
            s.marcar("familia_do_indice", p.disputa.colaborador, None, *casos,
                     unidade=p.pk, referencia=p.data_evento, grupo=chave)


def bloco_4(s):
    from chamados.juizes import perguntas_corrigiveis, q_respondida_com_texto
    from chamados.models import DisputaSupervisao
    from ponto.turnos import batidas_apuraveis

    sec = "respondidas_com_origem_fora_da_apuracao"
    s.secao(sec, "corrigiveis", "corrigiveis_conversa")
    candidatas = perguntas(s).filter(
        q_respondida_com_texto(), data_evento__range=envelope(s),
        batida_origem__isnull=False,
    ).exclude(batida_origem_id__in=batidas_apuraveis(None).order_by().values("pk"))
    por_disputa = defaultdict(list)
    for p in candidatas.select_related("disputa__colaborador__empresa").iterator(chunk_size=500):
        if s.chave(p.disputa.colaborador, p.data_evento):
            por_disputa[p.disputa_id].append(p)
    for disputa in DisputaSupervisao.objects.filter(pk__in=por_disputa):
        corrigiveis = set(perguntas_corrigiveis(disputa).values_list("pk", flat=True))
        for p in por_disputa[disputa.pk]:
            casos = []
            if p.pk in corrigiveis:
                casos.append("corrigiveis")
                if p.conversa:
                    casos.append("corrigiveis_conversa")
            s.marcar(sec, p.disputa.colaborador, None, *casos,
                     unidade=p.pk, referencia=p.data_evento)


def bloco_5(s):
    from chamados.catalogo.motor import VIVOS
    from chamados.reconciliador import no_ato_de_aprovar, retencao_da_retratacao
    from ponto.models import Justificativa
    from ponto.turnos import dia_do_turno_da_celula

    sec = "justificativas_aprovadas"
    s.secao(sec, "sem_autor", "sem_instante", "sem_autor_ou_instante", "origem_viva",
            "sem_autor_ou_instante_e_origem_viva", "origem_viva_retida",
            "origem_viva_sem_retencao_nesse_leitor")
    qs = Justificativa.objects.filter(
        colaborador__empresa_id__in=s.empresas, status="aprovada",
        data_turno__range=envelope(s),
    ).select_related("colaborador__empresa", "chamado_origem")
    for j in qs.iterator(chunk_size=500):
        colab = j.colaborador
        dia = dia_do_turno_da_celula(j.data_turno)
        if not s.chave(colab, dia):
            continue
        casos = []
        if j.aprovada_por_id is None:
            casos.append("sem_autor")
        if j.aprovada_em is None:
            casos.append("sem_instante")
        sem_trilha = bool(casos)
        if sem_trilha:
            casos.append("sem_autor_ou_instante")
        ch = j.chamado_origem
        if ch is not None and ch.status_local in VIVOS:
            casos.append("origem_viva")
            if sem_trilha:
                casos.append("sem_autor_ou_instante_e_origem_viva")
            with no_ato_de_aprovar(j.pk):
                retida = retencao_da_retratacao(ch)
            casos.append("origem_viva_retida" if retida else
                         "origem_viva_sem_retencao_nesse_leitor")
      

[truncado em 20000 de 40191 caracteres]

## 13/12 18:30 · sessao 6f06fbbb604c · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte, os REDs e os mutantes no PostgreSQL, seguido da verificação pelo opus | onde: app/ponto/services/ausencia.py:704

Verde no Ruff 0.17.4 nos dois arquivos alterados. Usei a versão disponível no cache local. A versão 0.16.4 fixada em `app/requirements.txt:34` ficou [nao verificado].

- **D1** `_lancar_ausencia` limpa o upload novo se uma exceção escapar da trilha ou do acordador, inclusive do SELECT do teto. A limpeza compara com o nome anterior e relança a exceção original. `app/ponto/services/ausencia.py:180`, `app/ponto/services/ausencia.py:278`, `app/ponto/services/ausencia.py:663`, `app/ponto/services/ausencia.py:690`.
- **D2** O `atomic` de `criar_ausencia` desfaz o INSERT na porta genérica e também no INSS, que abre outro `atomic` na view. O espelho de férias pula o `atomic` da porta e pode chegar à cauda com o INSERT confirmado. A guarda exclui esse caminho da limpeza. `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:707`, `app/ponto/services/ausencia.py:1557`, `app/ponto/views.py:2628`.
- **D3** A limpeza por commit recusado mantém a guarda existente. Na falha de cauda, `_lancar_ausencia` relança antes de devolver a linha. `linha` fica `None` na porta e `ausencia` fica `None` na view, evitando uma segunda tentativa de apagar. `app/ponto/services/ausencia.py:429`, `app/ponto/services/ausencia.py:443`, `app/ponto/services/ausencia.py:450`, `app/ponto/views.py:2623`, `app/ponto/views.py:2655`.
- **D4** As consultas e a escrita da Pauta passam pelo savepoint próprio. A falha retorna `False` após registrar o erro fora do savepoint, preservando a transição do item e a contagem esperada de `vencidos=1, pautas=0`. `app/ponto/services/ausencia.py:1323`, `app/ponto/services/ausencia.py:1357`, `app/ponto/services/ausencia.py:1408`, `app/ponto/services/ausencia.py:1430`.
- **D5** A ordem das travas, o dry, os textos e a contagem normal seguem os caminhos existentes. A única captura nova limpa o upload e relança. `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:706`, `app/ponto/services/ausencia.py:1323`, `app/ponto/services/ausencia.py:1413`.
- **D6** Cinco testes com relógio fixo injetam `22012` pelo `execute_wrapper`. Cobrem a porta genérica, a view do INSS, o anexo antigo homônimo e as duas consultas da Pauta. Os casos do cron leem a transição de novo após o ato e conferem a cobrança da linha seguinte na mesma rodada. `app/ponto/tests/test_lost_update_ausencia_c10.py:25`, `app/ponto/tests/test_lost_update_ausencia_c10.py:34`, `app/ponto/tests/test_lost_update_ausencia_c10.py:69`, `app/ponto/tests/test_lost_update_ausencia_c10.py:105`.
- **D7** Os dois patches abaixo passaram em `git apply --check`, a partir de `app/`. Os motivos de falha são previstos por leitura. Execução PostgreSQL da suíte, dos REDs e dos mutantes, certificação e identidade Git da base [nao verificado]. `app/ponto/services/ausencia.py:706`, `app/ponto/services/ausencia.py:1408`.

**Mutante D1.** Remove a limpeza da cauda. Os testes da porta genérica, do INSS e do anexo homônimo devem falhar na listagem do storage. O INSERT é desfeito e o PDF novo fica na pasta. `app/ponto/tests/test_lost_update_ausencia_c10.py:69`, `app/ponto/tests/test_lost_update_ausencia_c10.py:75`, `app/ponto/tests/test_lost_update_ausencia_c10.py:91`.

```diff
--- a/ponto/services/ausencia.py
+++ b/ponto/services/ausencia.py
@@ -705,7 +705,4 @@
         a._criada = True
     except Exception:
-        # O atomic da porta desfaz o INSERT. No espelho, o INSERT ja pode ter comitado.
-        if agendamento_ferias is None:
-            _apagar_anexo_escrito_agora(a, _nome_antes)
         raise
     return a
```

**Mutante D4.** Retira o savepoint da Pauta. Os dois testes do cron devem falhar na releitura da vencida. O erro SQL aborta a transação do item e a linha continua em `aguardando_documento`, apesar de o resultado contar um vencimento. `app/ponto/tests/test_lost_update_ausencia_c10.py:117`, `app/ponto/tests/test_lost_update_ausencia_c10.py:124`, `app/ponto/tests/test_lost_update_ausencia_c10.py:127`.

```diff
--- a/ponto/services/ausencia.py
+++ b/ponto/services/ausencia.py
@@ -1408,3 +1408,3 @@
-        with transaction.atomic():
+        with nullcontext():
             if _pauta_aberta_do_a4(ausencia).exists():
                 return False
```

## 13/12 18:28 · sessao a145c1417f30 · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: verde | proximo: aguardar o pouso da habilitação da pétrea e usar a primeira vaga Codex de ferramenta elegível | onde: CLAUDE.md:303 [nao verificado]

1. **Sítios conferidos.** `disjuntor.py:30` e `:32` descrevem a regra atual, `:2726` lê a cota, `:2837` abre a porta do Stop e `statusline_cota.py:6` identifica o escritor único. `escada` é a decisão comum: Agent novo e Stop chamam a mesma função. `bin/disjuntor.py:2803–2817,2837–2839`

2. **O corte abre uma exceção expressa ao item 1 da F1 v2:** a escada arma em 98%, sem restaurar as faixas antigas. Li “próxima vaga” como primeira vaga com o pré-requisito pousado, conforme a regra da fila. A recusa ainda registrada em LEIS.md é coerente com a transição da pétrea. O literal da F1 v2 está [nao verificado]. `x_aval.txt:2,5`, `bin/disjuntor.py:30–34`, `app/docs/LEIS.md:149`, `app/docs/CORTES.md:681–682`, `.claude/skills/fila-e-dossie/SKILL.md:15–18`

3. **O Codex constrói o disjuntor e o selo.** Ambos estão na JUIZ-FECHADA. É mão única, com opus final completo e `APROVA-DIFF` antes do merge. A frase que governa a espera é “parte entregue ao Codex em obra nova espera esse pouso como pre-requisito (DEPENDENCIA-PUXA).” O wrapper da cópia ainda recusa o diff. `bin/codex_pergunta.sh:297–302,355–366`, `bin/tests/test_disjuntor.sh:31`, `CLAUDE.md:297–305`

4. **Selo.** Inverta a expectativa de Agent e Stop a 99% e cubra as duas portas com 97% passa, 98% arma e ilegível passa com aviso. No AST, permita `ler_cota` só em `escada`. Exercite `freio-religado-agent` e `b4-aviso-calado` a 97%. Preserve as bordas antigas, a escada pela palavra, Codex a 99% com orçamento estourado e os mutantes `freio-religado-codex` e `freio-religado-estado`. `x_aval.txt:4–5`, `bin/tests/test_disjuntor.sh:507–514,551–563,581–627,2009–2014`

5. **Retomada.** Com o handoff válido, o B4 encerra o turno em silêncio. O clear documentado exige `! CLEAR`, `rc_sem_colher` lista pendências e a ACORDA dispara passos mecânicos. O keepalive respeita `PAREI` quando o vê no painel. O comportamento efetivo dos scripts externos do host está [nao verificado]. Com o corte, a cota anterior ≥98% mantém a escada armada até uma gravação válida abaixo de 98% ou até o reset semanal invalidá-la. O `session_id` é só forense. `bin/disjuntor.py:2710–2729,2852–2856`, `bin/statusline_cota.py:8–13,45–54`, `bin/hook_stop_fila1.py:144–150,1875–1877`, `app/docs/PROMPTS.md:3275`, `bin/rc_sem_colher.py:901–926`, `bin/acorda.py:2–14`, `bin/keepalive.sh:5–8`, `app/config/crons.py:345–347`

## 13/12 18:28 · sessao 5af5b2019324 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 11 | fila 5 | proximo: corrigir os bloqueios e repetir os casos pelas portas do mensal | onde: app/ponto/adaptador_motor.py:176

Conferi os fontes da cópia e usei o diff anexado para comparar com a main. A cópia veio sem metadados Git. Onde o diff não dá a origem do defeito, marquei `[nao verificado]`. As reproduções citadas rodaram em memória, com as fronteiras de banco substituídas. Ocorrência e valores gravados em produção `[nao verificado]`. `z1_diff_motor.patch:1` · `x_emenda_v3.txt:1`

## BLOQUEIO

1. **Partido — dois pares recebem crédito pelo mesmo trecho.** Reproduzi com escala `08:00–17:00`, intervalo `11:00–14:00` e marcas `06:45 E, 11:30 S, 11:45 S, 20:30 S`. O mensal creditou **825 min** ao envelope `1/4` e mais **210 min** ao fragmento `1/2`, com **75 min de antecipação pendente em ambos**. O adaptador só procura fragmentos contidos nos envelopes com blocos, e o veto mensal exige o vínculo que o adaptador deixou de registrar. A obra introduziu esse caminho pela segunda receita. As marcas têm produtor em `registrar_batida` e chegam pelo fechamento. O mensal soma o trabalhado duplicado e a lavra recebe os dois períodos. Efeito em exportada `[nao verificado]`. `app/ponto/adaptador_motor.py:132` · `app/ponto/adaptador_motor.py:176` · `app/ponto/motor_calculo_v2.py:2710` · `app/ponto/registro_batida.py:187` · `app/ponto/services/fechamento.py:414` · `app/ponto/services/dia_pago.py:213` · `z1_diff_motor.patch:1`

2. **Fecho posicional — um lote admitido pela porta interrompe a apuração.** Na mesma escala, `09:00 E, 10:45 E, 11:00 S, 13:30 S` reproduziu `StopIteration` no juiz. O fecho escolhe a última marca e exige, com `next()` sem reserva, que ela seja a única marca de um turno. A porta de batida admite marcas nesses intervalos, inclusive pela via humana quando há colisão de tipo oposto. O fechamento chama o juiz antes do trecho que captura erro por colaborador. O defeito interrompe a apuração antes do aviso e da lavra do colaborador. Gravação errada ou efeito em exportada `[nao verificado]`. Origem na main `[nao verificado]`. `app/ponto/turnos.py:1546` · `app/ponto/turnos.py:1555` · `app/ponto/registro_batida.py:171` · `app/ponto/registro_batida.py:213` · `app/ponto/services/fechamento.py:977` · `app/ponto/services/fechamento.py:1100`

3. **Intermitente — C9 muda a compatibilidade expressa com a main.** Com DNA `19:00–07:00`, janela ativa, `19:00 E / 11:15 S` e sem decisão, a cópia publicou **975 min trabalhados**, dos quais **255 min de cauda**, e HE zero. No corpo removido da main, o Intermitente seguia o corte da saída no marco, que dá **720 min** nessa geometria. A obra passou a restaurar a saída bruta quando recebe C9, inclusive no Intermitente. Cadastro com marcos e batidas são os produtores. A diferença entra no trabalhado mensal e na lavra. Efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:2886` · `app/ponto/motor_calculo_v2.py:3221` · `app/ponto/motor_calculo_v2.py:3980` · `app/escala/models.py:1128` · `app/ponto/services/fechamento.py:1224` · `app/docs/PROMPTS.md:3160` · `z1_diff_motor.patch:1`

4. **12x36 — a versão antiga mantém o agrupamento antigo, mas mudou a HE do par.** Reproduzi em **20/10**, com versão abaixo de 6, escala `08:00–16:00`, par `07:30–11:30`, previsto 480 e decisão `sim`. A cópia publicou **30 min de HE**. O corpo da main pagava o excedente positivo sobre o previsto, que nesse caso era zero. A obra acrescentou o piso pela cauda autorizada também ao ramo antigo. A decisão pode vir da porta de HE, e o fechamento escreve a rubrica. O corte de agrupamento em 11 existe nos dois ramos da fábrica. O exemplo prova mudança na regra antiga da comp. 10. Ocorrência nas comps. 08 e 09 e efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/motor_calculo_v2.py:3331` · `app/core/regua_cct.py:437` · `app/core/regua_cct.py:462` · `app/core/regua_cct.py:484` · `app/ponto/services/cartorio.py:165` · `app/ponto/portas/he.py:178` · `app/ponto/services/fechamento.py:1225` · `z1_diff_motor.patch:1`

5. **Comercial e Partido diário — a ponta autorizada tem dono, mas o excedente da base pode cair num par sem minutos suficientes.** No Comercial, reproduzi pares de **540 e 30 min**, previsto 480 e HE diária 90. O escritor pôs as **90 min de HE no par de 30**, manteve os **540 min** do primeiro na contribuição ao banco e publicou contribuição de **−60 min** no segundo. O total isolado fecha em 480 min de banco, mas a atribuição financeira por par fica errada. O lançamento no último par é legado documentado. A obra criou a publicação da contribuição por par com esse lançamento e o Partido diário chama o mesmo escritor. O produtor é o mensal com mais de um par no dia. Diferença no total desse exemplo ou em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/motor_calculo_v2.py:3596` · `app/ponto/motor_calculo_v2.py:3825` · `app/ponto/calculador/periodo.py:566` · `z1_diff_motor.patch:1`

6. **Feriado com troca confirmada — a prioridade está invertida em relação ao corte dado nesta verificação.** O motor testa a troca antes da herança `< 6 h`. O teste fixa essa prioridade para `20:00–00:00` seguido de `05:00–09:00`. Pelo corte dado, o segundo par herda o feriado também na troca. A prioridade da troca já estava no trecho removido da main e foi mantida pela obra. A montagem real produz os dois juízos da virada. A ordem muda o dia que governa a dobra e pode mudar o dinheiro gravado. Efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:2799` · `app/ponto/motor_calculo_v2.py:2809` · `app/ponto/tests/test_par_pelo_turno_p1.py:442` · `app/ponto/services/fechamento.py:350` · `app/ponto/motor_calculo_v2.py:3771` · `z1_diff_motor.patch:1`

7. **Foto de HE — correta dentro de uma chamada, tardia na virada e repetida no fechamento por fatias.** `calcular_mes` lê antes do seu próprio juiz. Na porta real, `apurar_por_fatia` já chamou o juiz dos dois vínculos da virada e só depois chama `calcular_mes`. Cada fatia roda um motor e pode tirar outra foto. Uma decisão gravada entre essas etapas pode entrar na mesma passagem do mensal, contrariando a foto única no início. A main lia sob demanda. A obra moveu a leitura, mas deixou esse produtor fora do selo da c42. O caminho pode misturar duas fotografias na mesma gravação. Ocorrência da corrida em produção e efeito em exportada `[nao verificado]`. `app/ponto/services/fechamento.py:343` · `app/ponto/services/fechamento.py:372` · `app/ponto/services/fechamento.py:414` · `app/ponto/motor_calculo_v2.py:2662` · `app/ponto/motor_calculo_v2.py:2700` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:33` · `z1_diff_motor.patch:1`

8. **Comercial — a segunda passada de DSR dá veredito em semana com decisão de HE desconhecida.** Reproduzi falha da consulta com o par em `nao_sei`, aviso emitido e **uma semana de DSR OK**. O laço base pula a semana por falha do previsto ou da HE. O Comercial zera os contadores e refaz o DSR, pulando somente falha do previsto. A guarda para falha de HE foi introduzida na obra e ficou incompleta nesse segundo escritor. O fechamento aberto com aviso preserva o gravado, mas o resultado do motor já carrega o veredito contraditório. O efeito financeiro isolado em exportada fica `[nao verificado]`. `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3165` · `app/ponto/motor_calculo_v2.py:3871` · `app/ponto/motor_calculo_v2.py:3885` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1195` · `z1_diff_motor.patch:1`

9. **O85 — o segundo motor perde o próprio “não sei”.** O fechamento coleta os avisos do motor das fatias, decide se preserva a lavra e só depois roda o motor para dias órfãos de vínculo. Deste segundo resultado, lê os períodos e descarta as anomalias. Em feriado sem previsto, uma falha da foto pode bloquear o par, devolver trabalhado zero e produzir aviso no segundo motor. O fechamento consome o zero sem receber o aviso. O produtor é o próprio mensal para batida fora dos dias cobertos. O O85 é legado. A perda do novo estado `nao_sei` é da obra. O caminho pode gravar trabalhado menor em silêncio. Efeito em exportada `[nao verificado]`. `app/ponto/services/fechamento.py:983` · `app/ponto/services/fechamento.py:1025` · `app/ponto/services/fechamento.py:1060` · `app/ponto/services/fechamento.py:1071` · `app/ponto/motor_calculo_v2.py:1732` · `app/ponto/motor_calculo_v2.py:1776`

10. **Falha ao buscar a empresa aborta antes do tratamento de “não sei”.** A busca da empresa roda antes do savepoint da foto e antes do tratamento por colaborador. O vínculo da porta do espelho pode chegar com a relação de colaborador e empresa ainda por carregar. A main capturava essa exceção e desativava a janela. A obra retirou a captura e antecipou a busca, deixando a falha subir sem publicar a linha com aviso. O efeito direto é interrupção da apuração. Dinheiro errado ou efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1615` · `app/ponto/motor_calculo_v2.py:1635` · `app/ponto/motor_calculo_v2.py:2662` · `app/ponto/services/espelho.py:1030` · `app/escala/alimentacao.py:154` · `app/ponto/services/fechamento.py:977` · `z1_diff_motor.patch:1`

11. **Exportada fora da guarda — a porta genérica deixa o motivo vazio passar e o mensal pode substituir totais parciais.** O comando com `--apply` omite o argumento quando vazio. O serviço registra “sem motivo declarado” e segue. A guarda da 09 continua no código. Para exportada fora dela, a obra exclui o caso da preservação da lavra quando há aviso, e o serviço segue até a gravação dos totais. O efeito demonstrado pela árvore é sobre o **gravado da competência**, por essa porta genérica. Substituição do TXT emitido `[nao verificado]`. A origem da aceitação de motivo vazio na main fica `[nao verificado]`. `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:743` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1225` · `app/ponto/services/fechamento.py:1423` · `x_avais_2207_0015_0115.txt:3`

## FILA

1. **Semanal.** Em memória, cinco jornadas de 600 min no Partido `semanal_44` publicaram **360 min de HE50** e **zero de reflexo DSR**. O laço do DSR roda antes do escritor da HE semanal, que põe o excedente no último par da semana. A origem na main fica `[nao verificado]`. A árvore mostra a fábrica com régua `relogio` ou `legais`. Produtor de `semanal_44` nas portas de produção e efeito em gravação ou exportada `[nao verificado]`. `app/core/regua_cct.py:40` · `app/core/regua_cct.py:378` · `app/core/regua_cct.py:464` · `app/ponto/motor_calculo_v2.py:3082` · `app/ponto/motor_calculo_v2.py:3165` · `app/ponto/motor_calculo_v2.py:3619`

2. **Deduplicação.** Com identidades estáveis e distintas, o filtro atual ordena por instante e identidade. A main retinha a primeira recebida no empate. O filtro conserva a alternância estrita e a marca a `3:00`, corta a de mesmo tipo a `2:59` sem oposta retida entre as duas e derruba uma das duas simultâneas do mesmo tipo. A porta normal e a chave do banco impedem duas marcas do mesmo colaborador no mesmo instante. A porta aceita mesmo tipo depois de 60 s, então uma marca entre `1:00` e `3:00` pode chegar e cair **antes** de a ata atribuir o papel. Esse corte pelo tipo gravado já existia na main. Que uma marca descartada fosse legítima, que uma retida fosse eco e que isso tenha gravado dinheiro errado ou mexido em exportada fica `[nao verificado]`. `app/ponto/models.py:109` · `app/ponto/registro_batida.py:187` · `app/ponto/motor_calculo_v2.py:1051` · `app/ponto/motor_calculo_v2.py:1069` · `app/ponto/motor_calculo_v2.py:1082` · `app/ponto/tests/test_par_pelo_turno_he_c32.py:24` · `z1_diff_motor.patch:1`

3. **Valores de reserva.** O Comercial ainda começa pelo limite de **480 min** e engole exceção da leitura de marcos. Há também a reserva pela jornada do template quando `_jornada_do_dia` recebe ausência sem falha registrada, e o leitor do intervalo cadastrado captura erro e tenta outros campos. O fallback do template consta na main do anexo. Origem dos outros dois e reprodução com dado ausente por porta de produção `[nao verificado]`. O fallback comercial é executável no caminho que calcula HE. Diferença efetivamente gravada ou em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1512` · `app/ponto/motor_calculo_v2.py:3800` · `app/ponto/motor_calculo_v2.py:3825` · `app/ponto/juiz_batida.py:159` · `z1_diff_motor.patch:1`

4. **Sombra — cotejo de HE perdido no dia de trabalho com C9 e cauda autorizada positiva.** A c40 passa a somar **as cinco rubricas de HE de todos os pares de trabalho daquele dia**, inclusive os pares sem C9. Na regra, isso pula o cálculo independente de limite, excedente, faixas, dobra e split de HE noturna, e remove os respectivos estados sem decisão. Intra, noturno trabalhado e pontualidade ainda passam pela regra. A folga que retorna antes desse ponto segue a partição de FT. Nos demais dias, o `else` mantém a conta legada local, mas a sombra inteira pode mudar porque a função compartilhada de noturno passou a medir a união das janelas. Identidade integral com os dois arquivos da main `[nao verificado]`. Os produtores são o fechamento da sombra e o DIFF. Escreve a versão `oraculo`; a lavra `motor` vem antes, e a falha da sombra fica registrada no savepoint próprio. Alteração em dinheiro oficial ou TXT emitido `[nao verificado]`. `app/ponto/calculador/alimentacao.py:413` · `app/ponto/calculador/alimentacao.py:623` · `app/ponto/calculador/regras.py:777` · `app/ponto/calculador/regras.py:845` · `app/ponto/calculador/regras.py:886` · `app/ponto/calculador/regras.py:969` · `app/ponto/motor_calculo_v2.py:122` · `app/ponto/services/fechamento.py:1508` · `app/ponto/services/fechamento.py:1527` · `app/ponto/services/fechamento.py:1563` · `app/ponto/management/commands/diff_calculador.py:416`

5. **`reler` — a c40 também zera HE de folga-feriado autorizada sem C9.** Reproduzi uma folga-feriado Comercial com `sim` e **480 min** trabalhados. Antes da releitura, os campos davam **480/480/True**. Depois, **0/0/False**, com as **8 h de FT** intactas. A janela comum pula a FT, e o `sim` da folga sai sem criar a medida que a nova exceção da zeragem procura. A c40 testa a exceção do C9 autorizado. Os chamadores encontrados são de teste, incluindo a bateria e o controle c40. A sombra real chama `rubricas_por_dia`, e a dobra de FT sem C9 na lavra usa o trabalhado e a partição de FT. Produtor em porta de produção para essa mutação, dinheiro oficial errado e efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1736` · `app/ponto/motor_calculo_v2.py:1832` · `app/ponto/calculador/periodo.py:826` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:40` · `app/ponto/tests/test_o280_bateria_da_lei.py:165` · `app/ponto/services/fechamento.py:1535` · `app/ponto/services/dia_pago.py:151` · `x_entrega_c40.md:1`

## Fecho dos invariantes

- **Partição, crédito único e dono da HE.** O escritor da partição é compartilhado por 12x36, 24x48 e Intermitente, com chamadas próprias no Comercial e no Partido. O Partido fura o crédito único no bloqueio 1. O Intermitente conserva ainda um recorte legado que pode incluir distância anterior à entrada, fora da soma dos trechos. No 12x36 por jornada, a faixa é imputada par a par. No Comercial e no Partido diário, a autorização fica no par da ponta, com o furo do excedente descrito no bloqueio 5. No semanal o excedente vai ao último par da semana. Garantia universal nas seis famílias `[nao verificado]`. `app/ponto/motor_calculo_v2.py:2059` · `app/ponto/motor_calculo_v2.py:2137` · `app/ponto/motor_calculo_v2.py:3314` · `app/ponto/motor_calculo_v2.py:3379` · `app/ponto/motor_calculo_v2.py:3627` · `app/ponto/motor_calculo_v2.py:3670` · `app/ponto/motor_calculo_v2.py:3948`
- **Juiz, dia e intervalo.** A geometria principal continua em `parear_turnos`. O Partido roda o mesmo juiz com outra receita, que pode fornecer dia e pausa vazia para um par ausente na primeira, como mostra o bloqueio 1. No laço mensal, par sem identidade julgada vira aviso sem data. O teste de data civil na cobertura do Partido é uma condição de herança, e o dia civil usado para escolher batidas de borda é seleção de entrada. A indenização segue sem leitura da flag, inclusive para pausa não batida, comportamento já presente na main. O aval de 01:15 mantém a flag adiada e remete essa regra a INTERVALO. Pausa batida a menor tem regra própria no complemento da L-031. `app/ponto/motor_calculo_v2.py:608` · `app/ponto/adaptador_motor.py:183` · `app/ponto/motor_calculo_v2.py:2775` · `app/ponto/motor_calculo_v2.py:2790` · `app/ponto/services/fechamento.py:252` · `app/ponto/motor_calculo_v2.py:2233` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `x_avais_2207_0015_0115.txt:3` · `z1_diff_motor.patch:1`
- **Limite e reuso da foto.** Dentro de `calcular_mes`, a vigência da janela tem só limite inferior, e o laço financeiro descarta dias julgados fora da apuração. Uma janela ativa em dia efetivamente calculado passa na guarda da borda. O `SELECT` filtra por colaborador e estado, sem recorte por data. Cada chamada limpa foto, erro, empresa e indicadores de leitura. Fora dela, o censo encontrou `montar_periodos` para geometria. A consulta avulsa com dia e janela alimentados pode chegar a `None` sem foto, mas produtor financeiro dessa chamada avulsa `[nao verificado]`. A exceção do `SELECT` retorna `desconhecida`, distinta de `nao`, e publica aviso por dia consultado. Os bloqueios 7 a 10 descrevem onde essa garantia deixa de chegar ao consumidor. `app/ponto/motor_calculo_v2.py:1623` · `app/ponto/motor_calculo_v2.py:1643` · `app/ponto/motor_calculo_v2.py:1651` · `app/ponto/motor_calculo_v2.py:2615` · `app/ponto/motor_calculo_v2.py:2653` · `app/ponto/motor_calculo_v2.py:2851` · `app/ponto/selecao_periodo.py:37`
- **Dia sem veredito e C9.** O caminho principal do fechamento aberto conserva a linha e a lavra anterior, grava o aviso e a porta do TXT tem o veto de `par_nao_medido`. O C9 retido mantém sua contribuição de trabalhado, pois a HE automática é zerada antes do cálculo dessa contribuição. A suíte integral, o DIFF da frota e a leitura final ficam para os portões posteriores. `app/ponto/services/fechamento.py:1195` · `app/folha/porta_export.py:1502` · `app/ponto/motor_calculo_v2.py:1662` · `app/ponto/motor_calculo_v2.py:3175` · `x_aval.txt:1` · `x_aval_motor_2130.txt:1`

## 13/12 18:27 · sessao a1aab5ca23e7 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code roda a suíte HTTP, o RED na base e os mutantes | onde: app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:27

O aviso mostra o posto gravado no cadastro e o posto do vínculo que responde pelo dia. O painel de postos usa `fetch` e insere apenas o corpo da resposta. Por isso, o aviso também aparece no fragmento devolvido a esse painel. `app/colaboradores/services/aviso_posto.py:4`, `app/templates/colaboradores/postos.html:96`, `app/colaboradores/views.py:637`

### Decisões e RED esperado

| Decisão | Implementação e falha esperada |
|---|---|
| D1 | O serviço chama `vinculo_do_dia_carregado(colaborador, hoje)`. Na base, a troca fica sem aviso. O mutante escolhe o vínculo mais recente em B e omite o aviso que deveria informar A, posto da geradora da célula. `app/colaboradores/services/aviso_posto.py:6`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:92` |
| D2 | O texto distingue cadastro em B e cadastro sem posto. Na base, falta o texto nos dois casos. O mutante apaga a primeira frase e falha na comparação da mensagem completa. `app/colaboradores/services/aviso_posto.py:10`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:146` |
| D3 | Posto igual, ausência de vínculo e vínculo sem posto deixam a resposta sem aviso. Os três testes incluem uma troca divergente de controle, que acusa a falta do aviso na base. O mutante emite aviso indevido nos casos que deveriam ficar silenciosos. O caso sem posto usa um substituto do carregador porque o FK é obrigatório. `app/colaboradores/services/aviso_posto.py:7`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:105`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:120`, `app/escala/models.py:1001` |
| D4 | `resposta_acao` recebe o aviso após a confirmação. A renderização HTMX usa `showToast` com `info`, que fica fora dos tipos de recusa. Os casos HTTP acusam a falta do aviso na base e no mutante que o retira das quatro portas. `app/colaboradores/views.py:382`, `app/colaboradores/views.py:637`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:716`, `app/colaboradores/views.py:1504`, `app/core/respostas.py:172`, `app/core/recusa_critica.py:34`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:139` |
| D5 | Cada porta usa uma leitura de `timezone.localdate()` para o aviso e consulta o vínculo depois do `atomic`. `vincular_posto` reutiliza a data do histórico. O teste congela o relógio em um instante em que São Paulo e UTC estão em dias diferentes e confere o posto e o histórico já gravados. Na base, falta a consulta. O mutante faz uma segunda leitura do relógio. `app/colaboradores/views.py:354`, `app/colaboradores/views.py:382`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:26`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:164` |
| D6 | A falha na leitura do aviso se propaga. Na base, a leitura não ocorre e o teste não recebe a exceção esperada. O mutante captura a falha e a converte em aviso vazio. Os contratos citados dispensaram edição. `app/colaboradores/views.py:357`, `app/colaboradores/views.py:382`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:189`, `app/core/tests/test_contract_excecoes_engolidas.py:112`, `app/ponto/tests/test_bo0611_05_leitores_geo.py:114`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:352`, `app/core/juizes.py:1109` |
| D7 | Os testes HTTP conferem posto, empresa e histórico, incluindo a empresa de destino na transferência e o posto de origem no histórico da retirada. As três portas que já datavam o histórico com `date.today()` continuam usando essa data. Na base, os casos positivos acusam a falta do aviso. O mutante elimina o posto de origem do histórico da retirada, com o aviso ainda presente. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:64`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:146`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:153`, `app/colaboradores/views.py:687`, `app/colaboradores/views.py:712`, `app/colaboradores/views.py:1493` |

### Verificação local

Passaram os quatro testes de geolocalização, 17 verificações estruturais com `unittest.TestCase` no lugar de `SimpleTestCase` e cinco casos do serviço com o carregador substituído. A sintaxe dos três arquivos passou e os sete patches passaram em `git apply --check`. `app/ponto/tests/test_bo0611_05_leitores_geo.py:114`, `app/core/tests/test_contract_excecoes_engolidas.py:112`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:352`, `app/core/tests/test_contract_juiz_tela.py:23`, `app/colaboradores/services/aviso_posto.py:4`

A suíte HTTP com banco, a execução do RED na base, a queda dos testes sob os mutantes e a exibição no navegador ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [nao verificado]

### Patches dos mutantes

Cada bloco pode ser aplicado separadamente com `git apply` na raiz da cópia. [nao verificado]

**D1 · Escolher o vínculo mais recente.** `app/colaboradores/services/aviso_posto.py:6`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -5,3 +5,3 @@
     """Descreve a divergência entre o cadastro gravado e o vínculo do dia."""
-    vinculo = alimentacao.vinculo_do_dia_carregado(colaborador, hoje)
+    vinculo = colaborador.escalas.order_by('-data_inicio').first()
     if vinculo is None or vinculo.posto_id is None or vinculo.posto_id == colaborador.posto_id:
```

**D2 · Apagar a primeira frase do aviso.** `app/colaboradores/services/aviso_posto.py:10`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -10,5 +10,5 @@
     if colaborador.posto_id is None:
-        cadastro = 'Cadastro sem posto.'
+        cadastro = ''
     else:
-        cadastro = f'Posto do cadastro: {colaborador.posto.nome}.'
+        cadastro = ''
     return f'{cadastro} Para escala e feriado, o vínculo de hoje segue no posto {vinculo.posto.nome}.'
```

**D3 · Emitir aviso nos três casos de silêncio.** `app/colaboradores/services/aviso_posto.py:7`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -7,3 +7,3 @@
     if vinculo is None or vinculo.posto_id is None or vinculo.posto_id == colaborador.posto_id:
-        return ''
+        return 'Aviso indevido.'
 
```

**D4 · Retirar o aviso das quatro portas.** `app/colaboradores/views.py:382`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:716`, `app/colaboradores/views.py:1504`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -381,3 +381,3 @@
         return resposta_acao(request, ok=False, msg=f'Erro: {e}', redirect_url=reverse('colaboradores:vincular'))
-    aviso = aviso_posto(colaborador, hoje)
+    aviso = ''
     if is_htmx:
@@ -692,3 +692,3 @@
         )
-    return painel_posto(request, pid, aviso=aviso_posto(colab, timezone.localdate()))
+    return painel_posto(request, pid)
 
@@ -715,3 +715,3 @@
         )
-    return painel_posto(request, pid, aviso=aviso_posto(colab, timezone.localdate()))
+    return painel_posto(request, pid)
 
@@ -1503,3 +1503,3 @@
     from django.urls import reverse
-    aviso = aviso_posto(colaborador, timezone.localdate())
+    aviso = ''
     msg = f'{colaborador.nome} transferido para {novo_posto.nome}.'
```

**D5 · Ler o relógio pela segunda vez.** `app/colaboradores/views.py:382`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -381,3 +381,3 @@
         return resposta_acao(request, ok=False, msg=f'Erro: {e}', redirect_url=reverse('colaboradores:vincular'))
-    aviso = aviso_posto(colaborador, hoje)
+    aviso = aviso_posto(colaborador, timezone.localdate())
     if is_htmx:
```

**D6 · Silenciar a falha do carregador.** `app/colaboradores/views.py:382`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -381,3 +381,6 @@
         return resposta_acao(request, ok=False, msg=f'Erro: {e}', redirect_url=reverse('colaboradores:vincular'))
-    aviso = aviso_posto(colaborador, hoje)
+    try:
+        aviso = aviso_posto(colaborador, hoje)
+    except RuntimeError:
+        aviso = ''
     if is_htmx:
```

**D7 · Omitir o posto no histórico da retirada.** `app/colaboradores/views.py:712`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -711,3 +711,3 @@
         registrar_evento_de_vinculo(
-            colab, posto=posto, data=date.today(),
+            colab, posto=None, data=date.today(),
             motivo='desvinculo', obs=f'Desvinculado do posto {posto}.',
```

## 13/12 18:25 · sessao ad39a891f655 · O143 · censo · origem=Code

RESUMO: achado | proximo: preparar os REDs da lista e da pauta e definir o vencimento | onde: app/escala/services/previsto_cego.py:109

## 1. Mapa de hoje

1. **Batida → dia.** `registrar_batida` grava a marca sem exigir vínculo para o dia. `batidas_apuraveis` inclui marca pendente de DP e exclui retratada. `dia_das_batidas` responde por PK com o dia do turno que reclama a marca ou, se nenhum a reclamar, com o dia local em que ocorreu. O fechamento já tem o tratamento O85 para somar o realizado de dias descobertos quando a competência tem vínculo em outra fatia. O corte da O143 manda preservar o trabalho realizado. Rubricas e valores dos casos da sonda [nao verificado]. `app/ponto/registro_batida.py:199`, `app/ponto/turnos.py:3001`, `app/ponto/turnos.py:3036`, `app/ponto/services/fechamento.py:983`, `app/ponto/services/fechamento.py:1221`, `app/docs/BACKLOG.md:1592`
2. **Dia → dono.** `vinculo_do_dia` julga a vigência da geradora da célula e devolve `None` se ela estiver fora da vigência. Sem geradora, procura vínculo que cubra a data. `cadastro_do_dia` leva a resposta ao supra, que já emite `PREVISTO_COM_DIA_INDEFINIDO` nos ramos pertinentes. `dono_da_divergencia` responde `CADASTRO` antes de considerar paridade ou batida fora de turno. `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/ponto/supra_juiz.py:162`, `app/ponto/supra_juiz.py:446`, `app/ponto/supra_juiz.py:458`, `app/ponto/management/commands/e6_oraculo.py:98`
3. **Dia → lista.** O C3 mede a competência corrente por colaborador ativo e não isento com pelo menos duas batidas apuráveis. `_causa_do_colab` encerra ao encontrar qualquer dia previsto. `medir` guarda até 20 exemplos e `_previsto_cego` monta uma assinatura sem `data`. Até quando o C3 exibe a pessoa e o motivo “nenhum vinculo cobre os dias do periodo”, `dias_na_lista` só reconhece assinaturas que nomeiam uma data. A assinatura que pôs o único dia da sonda na lista [nao verificado]. `app/escala/services/previsto_cego.py:61`, `app/escala/services/previsto_cego.py:78`, `app/escala/services/previsto_cego.py:131`, `app/escala/services/previsto_cego.py:167`, `app/escala/services/previsto_cego.py:189`, `app/escala/services/cadastro_realidade.py:703`, `app/escala/services/cadastro_realidade.py:1245`
4. **Dia → pauta.** No julgamento ou no consumo de evento, `perguntar_pela_celula` pode encaminhar ao DP uma célula passada de colaborador ativo, após as guardas de adesão e dia sem trabalho, quando `vencidos_no_instante` devolve `None`. `pauta_cadastro_sem_turno` trava por colaborador, consulta se a pendência já foi entregue e chama `pautas.services.escrever` sem `prazo`. Esse caminho depende da célula e da falta de turno previsto. `app/ponto/services/cartorio.py:1158`, `app/chamados/services/fabrica_da_celula.py:35`, `app/chamados/services/fabrica_da_celula.py:178`, `app/chamados/services/fabrica_da_celula.py:288`, `app/chamados/services/fabrica_da_celula.py:354`

**Sonda anexada.** Cada linha abaixo conta colaboradores naquela competência e pares dia-colaborador. Os anexos são a origem desses números. `x4_medida.txt:1`, `x4_medida.txt:2`, `x4_medida.txt:3`

| Empresa | Competência não exportada | Colaboradores | Dias-colaborador | Dias na lista | Dias cujo colaborador tinha outro dia previsto |
|---|---|---:|---:|---:|---:|
| 2 | 10/2026 | 4 | 13 | 0 | 13 `x4_medida.txt:1` |
| 2 | 11/2026 | 8 | 22 | 1 | 18 `x4_medida.txt:1` |
| 2 | 12/2026 | 2 | 10 | 0 | 5 `x4_medida.txt:1` |
| 3 | 10/2026 | 1 | 1 | 0 | 1 `x4_medida.txt:2` |

São **13 pessoas distintas**, **12 fora da lista** pelo campo da sonda, **45 de 46 dias-colaborador fora da lista** e **37 de 46** com outro dia previsto. As três empresas somam zero casos exportados, zero pautas de cadastro e zero batidas sem dia no mapa. A empresa 4 tem zero casos. Tranca, afastamento e desligamento por caso [nao verificado]. A cópia tem o hash no nome do diretório e veio sem metadados Git para confirmação independente [nao verificado]. `x4_medida.txt:1`, `x4_medida.txt:2`, `x4_medida.txt:3`

## 2. Censo de escritores e leitores

| Objeto | Escritores e produtores | Leitores |
|---|---|---|
| Cadastro x Realidade | `lista` monta a lista em memória. Reúne vigências, jornada, afastamento, nunca bateu e folga indefinida com as lavras de previsto cego, régua, vínculo divergente, teto, fase, motor, par relâmpago e esmeril. Para o C3, `lavrar_previsto_cego.Command.handle` é quem grava o `MetricaSnapshot`, no cron existente. `app/escala/services/cadastro_realidade.py:956`, `app/escala/services/cadastro_realidade.py:978`, `app/escala/services/cadastro_realidade.py:1004`, `app/escala/services/cadastro_realidade.py:1046`, `app/ponto/services/esmeril_espelho.py:344`, `app/escala/management/commands/lavrar_previsto_cego.py:30`, `app/config/crons.py:554` | `cadastro_x_realidade` lê com o recorte das empresas visíveis e entrega a mesma lista ao HTML e ao PDF. `ListaDoAdmin` lê `dias_na_lista` e `dias_da_pauta_dp`. Os fechadores de avisos leem C7 e C8. A API de mensageria lê a lavra do C3 diretamente. `app/escala/views.py:526`, `app/templates/escala/cadastro_x_realidade.html:25`, `app/escala/services/cadastro_realidade.py:1281`, `app/chamados/services/vigia_fio.py:192`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31`, `app/api/views_mensageria.py:636` |
| Pauta de cadastro ao DP | `pauta_cadastro_sem_turno` é o emissor da família e `escrever` é a porta de gravação. A família atual é identificada pelo prefixo `CADASTRO: PASSADO SEM TURNO PREVISTO`, âncora de colaborador, DP e pauta sem pai. `app/chamados/services/fabrica_da_celula.py:305`, `app/chamados/services/fabrica_da_celula.py:354`, `app/pautas/services.py:176` | `pauta_cadastro_existente` lê a família e aceita uma viva ou uma encerrada no dia do fato ou depois. `contador_cadastro_sem_turno` lê as vivas para `vigiar_fio_morto`. A aba do DP lê `listar_por_aba` e mostra `p.texto`. `dias_da_pauta_dp` lê o encaminhamento do C13 da lista, um caminho distinto. `app/chamados/services/fabrica_da_celula.py:317`, `app/chamados/services/fabrica_da_celula.py:339`, `app/chamados/management/commands/vigiar_fio_morto.py:203`, `app/pautas/services.py:332`, `app/pautas/views.py:28`, `app/templates/core/_copiloto.html:406`, `app/escala/services/cadastro_realidade.py:1270` |
| `Pauta.prazo` | `escrever` persiste a data opcional. O compositor manual repassa a data escolhida. O gerador de **férias** usa 30 dias. O escritor de cadastro omite o campo. `app/pautas/models.py:90`, `app/pautas/services.py:176`, `app/pautas/views.py:72`, `app/templates/core/_copiloto.html:545`, `app/ferias/management/commands/pautas_de_ferias.py:35`, `app/ferias/management/commands/pautas_de_ferias.py:169`, `app/chamados/services/fabrica_da_celula.py:369` | A aba serializa `prazo`; o painel hoje renderiza o texto. `lavrar` conta vivas com `prazo < hoje` e `lavrar_pautas` atualiza esse total com a passagem do tempo. `app/pautas/views.py:42`, `app/templates/core/_copiloto.html:406`, `app/pautas/services.py:395`, `app/pautas/management/commands/lavrar_pautas.py:5`, `app/config/crons.py:417` |

## 3. Contrato de entrada

- **Fonte e unidade.** Uma ou mais `batidas_apuraveis`, agrupadas por empresa, colaborador e **dia atribuído pelo turno**. Cada par dia-colaborador elegível gera uma assinatura datada. A pauta continua com uma pendência viva por colaborador. O C3 mantém seu mínimo de duas batidas e sua pergunta sobre previsto. Para a O143, basta uma batida apurável e outro dia previsto na competência é irrelevante. `app/docs/PROMPTS.md:600`, `app/ponto/turnos.py:3001`, `app/ponto/turnos.py:3036`, `app/chamados/services/fabrica_da_celula.py:317`, `app/escala/services/previsto_cego.py:61`
- **Juízes e exclusões.** `vinculo_do_dia` responde se o dia tem vínculo, e `dono_da_divergencia` responde `CADASTRO` quando recebe `sem_vinculo_no_dia`. Usar `esta_desligado` e a guarda de afastamento já usada pelo Cartório, `afastado_na_batida`, no instante da emissão. Para tranca ou exportação, aplicar `competencia_trancada` e `competencia_entregue` à competência **do dia julgado**, definida por `janela_atual` da empresa. Retratação fica na autoridade de `batidas_apuraveis`. Essas guardas determinam a entrada na O143. `app/escala/alimentacao.py:281`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/colaboradores/services/desligamento.py:26`, `app/ponto/services/cartorio.py:1576`, `app/ponto/services/afastado_avisa.py:20`, `app/ponto/services/fechamento.py:1779`, `app/folha/export.py:668`, `app/ponto/janelas.py:72`, `app/ponto/turnos.py:3023`
- **Escala da leitura.** Usar a carga por lote de colaboradores e janela, com `CargaDaJanela.dia_das_batidas` e `.vinculo`, incluindo as geradoras e as marcas das bordas. Considerar as competências elegíveis do recorte, inclusive 10, 11 e 12 na prova da obra. O auxiliar de HE cobre só a corrente e a anterior e deixaria outubro de fora nesse recorte. Publicar todos os pares elegíveis pela lavra existente, fora do request. Teto de consultas e duração em frota [nao verificado]. `app/ponto/turnos.py:3304`, `app/ponto/turnos.py:3389`, `app/ponto/services/he_pendente_lavrado.py:328`, `app/escala/services/cadastro_realidade.py:703`, `x4_medida.txt:1`

## 4. Menor diff proposto

1. `previsto_cego.medir` acrescenta os dias julgados ao detalhe do **mesmo snapshot**. `Command.handle` usa o mesmo resultado para publicar a lavra e entregar os candidatos à fábrica existente no `--apply`. `ultimo_lavrado` pode entregar o detalhe nominal aos leitores que o pedem, preservando o payload atual da mensageria. `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:217`, `app/escala/management/commands/lavrar_previsto_cego.py:30`, `app/api/views_mensageria.py:646`
2. `cadastro_realidade._previsto_cego`, `lista` e `acao` acrescentam a assinatura **Batida sem vínculo**, com `data`, dono lavrado e a ação existente de abrir o cadastro do vínculo. A assinatura participa de `DONO_PELO_JUIZ` e fica visível na mesa mesmo com pauta aberta. HTML, PDF e `dias_na_lista` já leem esse formato. `app/escala/services/cadastro_realidade.py:703`, `app/escala/services/cadastro_realidade.py:736`, `app/escala/services/cadastro_realidade.py:970`, `app/escala/services/cadastro_realidade.py:1177`, `app/escala/services/cadastro_realidade.py:1245`, `app/escala/services/cadastro_realidade.py:1313`
3. `fabrica_da_celula.pauta_cadastro_sem_turno` recebe o colaborador, o dia já julgado e o vencimento para a O143, usando a mesma trava e a mesma porta. `_pautas_cadastro` reconhece os dois textos na mesma família, inclusive o histórico. No painel, exibir o `prazo` já serializado pela aba. **Prazo existente de cadastro: nenhum na criação atual.** Os 30 dias encontrados têm regra própria de férias. `app/chamados/services/fabrica_da_celula.py:308`, `app/chamados/services/fabrica_da_celula.py:354`, `app/pautas/services.py:176`, `app/pautas/views.py:42`, `app/templates/core/_copiloto.html:406`, `app/ferias/management/commands/pautas_de_ferias.py:169`

O diff atua sobre a lavra da lista e a pauta. As provas de batida, escala, vínculo e fechamento entram como leitura e comparação de resultados. `CLAUDE.md:175`, `app/docs/BACKLOG.md:1592`

## 5. Matriz para RED

Casos propostos com empresa visível e competência elegível por padrão. As datas são de outubro de 2026. Cada mutante abaixo altera uma regra. Resultados de execução [nao verificado]. `app/ponto/janelas.py:72`, `app/docs/PROMPTS.md:600`

| Cadastro e batidas | Resultado esperado | Mutante que o RED deve matar |
|---|---|---|
| Vínculo termina dia 06. E 08h, S 16h no dia 07. | Dia 07 em CADASTRO, uma pauta nova com prazo, realizado preservado. `app/escala/alimentacao.py:281`, `app/ponto/services/fechamento.py:1221` | Aceitar o dia seguinte ao fim como coberto. |
| Primeiro vínculo começa dia 08. Uma E às 08h do dia 07. | Dia 07 em CADASTRO, uma pauta nova, marca preservada. O realizado segue o pareador. `app/escala/alimentacao.py:292`, `app/ponto/management/commands/e6_oraculo.py:98` | Usar vínculo futuro para cobrir o dia da marca. |
| A termina dia 06, B começa dia 07 e as geradoras correspondem. E/S diurnas nos dois dias. | Nenhuma assinatura O143 e nenhuma pauta O143. `app/escala/alimentacao.py:281` | Resolver todo o período pelo vínculo ativo hoje. |
| Último dia coberto é o 06, com turno previsto 22h–06h. E dia 06 às 22h, S dia 07 às 06h, reclamada pelo turno do dia 06. | Ambas pertencem ao dia 06. Nenhuma O143 no dia 07. `app/ponto/turnos.py:3036`, `app/ponto/turnos.py:3114` | Atribuir a saída ao dia civil da marca. |
| Dia 07 descoberto com E/S. Repetir com dois cadastros, um com outro dia previsto na competência e um sem. | Dia 07 em CADASTRO nos dois casos, com pauta quando ainda não entregue. `app/docs/PROMPTS.md:600`, `app/escala/services/previsto_cego.py:109` | Encerrar a leitura O143 no primeiro dia previsto. |
| Dia 07 descoberto com E/S e pauta de cadastro viva. Repetir a entrega em duas chamadas. | Dia 07 na lista, mesmo ID de pauta, zero novas. `app/chamados/services/fabrica_da_celula.py:317`, `app/chamados/services/fabrica_da_celula.py:364` | Remover a guarda de pauta existente. |
| Dia 07 descoberto, com uma única marca retratada. | Zero assinatura e zero pauta O143 na lavra. `app/ponto/turnos.py:3001` | Ler `Batida.objects` sem o filtro da autoridade. |
| Dia 07 descoberto com E/S. Repetir com afastado no instante, desligado, só trancada e só exportada. | Zero nova entrada O143 em cada variante. `app/ponto/services/cartorio.py:1576`, `app/colaboradores/services/desligamento.py:26`, `app/ponto/services/fechamento.py:1779`, `app/folha/export.py:668` | Retirar, isoladamente, a respectiva guarda em cada variante. |
| Dia 07 descoberto com E/S, sem pauta anterior. Relógio e vencimento fixados pela regra a definir. | Uma pauta com `prazo` igual ao vencimento e data visível ao DP. `app/docs/PROMPTS.md:603`, `app/pautas/services.py:208`, `app/pautas/views.py:42` | Omitir `prazo` da chamada de criação. |

## 6. Padrão

**Single source of truth / um juiz por pergunta.** A lista e a pauta consomem o mesmo dia julgado. O mapa por PK responde pelo dia, a juíza do vínculo responde pela cobertura e o oráculo responde pelo dono. A lavra publica as respostas. `app/docs/PLANO-PADROES.md:53`, `app/ponto/turnos.py:3389`, `app/escala/alimentacao.py:240`, `app/ponto/management/commands/e6_oraculo.py:98`

## 7. Arquivos em comum

| Obra | Cruzamento com a O143 |
|---|---|
| PAR-PELO-TURNO | `app/ponto/turnos.py` é dependência direta. `app/escala/utils.py` delega à mesma juíza de vínculo. `app/ponto/services/espelho.py` e `app/ponto/services/fechamento.py` são pontos de conferência do realizado. Há registro de toque da PAR em `app/escala/services/cadastro_realidade.py` pelo C9, o arquivo da lista que a O143 também precisa editar. Interseção com o diff da volta em voo [nao verificado]. `app/ponto/turnos.py:3389`, `app/escala/utils.py:2303`, `app/ponto/services/espelho.py:741`, `app/ponto/services/fechamento.py:983`, `app/docs/RELATO-ARQUIVO.md:58675`, `app/docs/BACKLOG.md:3323` |
| LOST-UPDATE-AUSENCIA | A obra atua em `app/ponto/services/ausencia.py`, na escrita da ausência. A O143 lê o afastamento pela autoridade de `turnos` usada pelo Cartório. Nenhum arquivo de escrita em comum no diff proposto. `app/docs/BACKLOG.md:2665`, `app/ponto/services/ausencia.py:614`, `app/ponto/services/afastado_avisa.py:20`, `app/ponto/turnos.py:2866` |
| DP-LOTE-SEM-TRAVA | O ponto documentado da obra é `app/ponto/views.py::rejeitar_lote_justificativas`. O diff O143 usa a trava da fábrica de pauta. Nenhum arquivo de escrita em comum identificado. `app/docs/BACKLOG.md:2488`, `app/ponto/views.py:1938`, `app/chamados/services/fabrica_da_celula.py:364` |
| SAIDA-NOTURNA-NO-DIA-CERTO | Ponto comum de leitura em `app/ponto/turnos.py`. A O143 usa o **dia do turno** para consultar o vínculo. A outra obra usa também a **data do marco** na pergunta, em `app/chamados/juizes.py` e `app/chamados/services/disputa_emissao.py`. Nenhum arquivo de escrita em comum no diff proposto. `app/ponto/turnos.py:3036`, `app/chamados/juizes.py:313`, `app/chamados/services/disputa_emissao.py:273`, `app/docs/PROMPTS.md:2161`, `app/docs/BACKLOG.md:2602` |

## 8. Pergunta de lei

**Uma. Qual é o vencimento da pauta O143, contado de qual data e em dias corridos ou úteis?** O corte de 03/10 exige prazo. A regra de passado sem turno fixa destino e uma pauta por colaborador, sem fixar vencimento. A porta aceita uma data opcional e a única duração encontrada pertence a férias. O corte resolve o restante dos casos. `app/docs/PROMPTS.md:600`, `app/docs/PROMPTS.md:2004`, `app/chamados/services/fabrica_da_celula.py:369`, `app/pautas/services.py:176`, `app/ferias/management/commands/pautas_de_ferias.py:169`

## 9. Texto exato proposto

- **Lista** — **Batida sem vínculo** (Há registro de ponto em `{dia}` e nenhum vínculo cobre esse dia, CADASTRO) — **Conferir vínculo**. `app/templates/escala/cadastro_x_realidade.html:31`, `app/docs/PROMPTS.md:602`
- **Pauta do DP** — **Batida sem vínculo. Há registro de ponto de `{nome}` em `{dia}` e nenhum vínculo cobre esse dia. Confira o cadastro do vínculo. Prazo até `{data_limite}`.** A data do último período da frase vem do campo `prazo`. `app/chamados/services/fabrica_da_celula.py:369`, `app/pautas/views.py:42`, `app/templates/core/_copiloto.html:406`

## 13/12 18:25 · sessao d450bda49246 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: corrigir os sete achados e repetir a verificação da obra inteira | onde: app/ponto/services/fechamento.py:989

## BLOQUEIO

1. **O caminho genérico regrava mensal e DiaPago de exportada ou paga com a régua da PAR.** A permissão de regravar e o `--apply` sem motivo efetivamente obrigatório já existiam na main. A obra põe a nova apuração nesse caminho e desliga `preservar_lavra` justamente na exportada. Com aviso datado, o mensal pode gravar o parcial enquanto o DiaPago conserva a linha antiga e o ajuste. Com aviso sem data, a lista de dias a preservar fica vazia e a lavra pode substituir dias e ajuste. Os produtores são o POST de recálculo, o comando de recálculo e a relavra por decisão de HE. A guarda continua protegendo a 09 exportada. Holerite publicado é um marco separado e não protege, por si, o gravado do recálculo. O regerador também continua capaz de registrar substituta e invalidar o TXT anterior, operação que já existia na main. Há escrita financeira e possibilidade de misturar duas apurações na mesma competência. Ocorrência em produção [nao verificado]. `07659dc8a:app/ponto/services/fechamento.py:1369` · `07659dc8a:app/folha/management/commands/regerar_txt_dominio.py:127` · `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/portas/he.py:250` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1111` · `app/ponto/services/fechamento.py:1439` · `app/ponto/services/fechamento.py:1505` · `app/ponto/services/fechamento.py:1900` · `app/ponto/services/dia_pago.py:415` · `app/folha/management/commands/regerar_txt_dominio.py:138`

2. **A obra pode alterar a ata e o retrato de competência já entregue.** A escrita já existia. O novo conteúdo é `identidade_batida` nas lâmpadas da ata e o novo motivo de retenção que chega ao retrato. O cartório tem guardas para casos específicos. Um dia com vínculo normal pode passar na relavra forçada e gravar a nova ata. O produtor é `processar_cartorio --apply --forcar`. O retrato, por sua vez, percorre o classificador alterado e faz `update_or_create` na competência pedida, inclusive em `lavrar_retrato_folha --apply --mes … --ano …`. São escritas em dado de competência entregue, ainda que nenhuma delas, por si, grave uma rubrica. Ocorrência em produção [nao verificado]. `app/escala/utils.py:327` · `app/ponto/services/cartorio.py:751` · `app/ponto/services/cartorio.py:1295` · `app/ponto/services/cartorio.py:1659` · `app/ponto/services/cartorio.py:2191` · `app/ponto/portas/celula.py:1249` · `app/ponto/management/commands/processar_cartorio.py:27` · `app/folha/fora_da_folha.py:151` · `app/folha/retrato_folha.py:1220` · `app/folha/management/commands/lavrar_retrato_folha.py:57` · `app/folha/management/commands/lavrar_retrato_folha.py:77`

3. **O atestado perde o transporte positivo e pode ler ausência como lista limpa.** A obra criou o atestado da PAR. `medir` consulta dia, base e estado, mas `lavrar` recebe somente a versão e `par_nao_medido` com colaborador e dia. Base zero publicada, outra base medida e estado conhecido não chegam ao atestado exigido na seção 6. Para um `cadastro_zero`, o job lê somente `motivos_espelho` gravado e segue adiante se estiver vazio. Assim, um fechamento antigo sem o aviso fica fora da medição. O teste indicado injeta um aviso **já gravado e datado**, deixando sem prova o aviso sem dia descoberto na apuração. O produtor é `selo_leitores_no_mesmo_numero`. Um verde incompleto pode liberar a emissão dos demais colaboradores. TXT emitido nessa condição [nao verificado]. `x_contrato_v5_2.md`, §6 · `app/ponto/tests/test_par_pelo_turno_he_c30.py:289` · `app/folha/porta_export.py:398` · `app/folha/porta_export.py:585` · `app/folha/porta_export.py:669` · `app/folha/porta_export.py:797` · `app/folha/porta_export.py:889` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`

4. **A testemunha de HE veta ponta autorizada usando um teto em outra base.** A comparação já existia. A regressão está em alimentar a comparação com a nova base sem a cauda e manter do outro lado a HE total, que inclui a cauda autorizada. Na sonda em memória, com **510 min trabalhados, base 480, 30 min de HE autorizada, previsto 480 e 60 min de intra indenizada sem intervalo declarado**, a main devolveu lista vazia e a cópia acusou `30 > 0`. O Comercial publica a ponta autorizada e o job real ainda executa essa comparação e soma a divergência ao veto. Por si, o defeito bloqueia um TXT válido. O vetor foi reproduzido na testemunha isolada. Execução ponta a ponta e ocorrência em produção [nao verificado]. `07659dc8a:app/ponto/motor_calculo_v2.py:281` · `07659dc8a:app/ponto/motor_calculo_v2.py:1933` · `app/ponto/motor_calculo_v2.py:2140` · `app/ponto/motor_calculo_v2.py:3828` · `app/folha/porta_export.py:356` · `app/folha/porta_export.py:371` · `app/folha/porta_export.py:687` · `app/folha/porta_export.py:789`

5. **Crédito de ausência parcial ainda abate atraso pelo dia civil.** Já estava na main. O fechamento entrega períodos a `atraso_por_dia` sem o mapa do motor. O serviço usa a data local da entrada, enquanto a lavra principal usa o dia atribuído à jornada. Quando as datas divergem, um crédito da data civil pode abater atraso de outra jornada, ou um crédito do dia julgado pode deixar de abater. Os produtores são o recálculo mensal e a relavra por evento. A diferença chega a `horas_atraso` e à chave do abatimento do DiaPago sem aviso. Caso efetivo no dado fornecido [nao verificado]. `07659dc8a:app/ponto/services/credito_parcial.py:73` · `app/ponto/motor_calculo_v2.py:2781` · `app/ponto/motor_calculo_v2.py:2811` · `app/ponto/services/credito_parcial.py:73` · `app/ponto/services/fechamento.py:1275` · `app/ponto/services/dia_pago.py:213` · `app/ponto/services/dia_pago.py:305`

6. **Ponta pequena recebe a medida de uma decisão desconhecida como se fosse acionável.** A obra publica `pendente=0` quando a decisão é `desconhecida`, mas inclui a medida positiva em `avisos_he_do_par`. O espelho entrega essa lista a `minutos_fora_por_dia`, que soma os avisos sem carregar o estado. Também devolve zero para `data=None`. O produtor de falha é a leitura de `DecisaoHE` do motor. O consumidor de produção é o reconciliador, que pode encaminhar a medida à recusa automática. A porta protege uma decisão já existente e a competência entregue. O efeito demonstrado é perder a distinção entre medida para exibição, pendência e ausência de resposta no caminho que decide. Gravação indevida efetiva [nao verificado]. `app/ponto/motor_calculo_v2.py:1630` · `app/ponto/motor_calculo_v2.py:2150` · `app/ponto/services/espelho.py:419` · `app/ponto/services/he_pendente_lavrado.py:69` · `app/ponto/services/he_pendente_lavrado.py:86` · `app/ponto/services/ponta_pequena.py:74` · `app/ponto/services/ponta_pequena.py:101` · `app/chamados/reconciliador.py:1609` · `app/ponto/portas/he.py:317`

7. **A Pauta DP perde a linha quando o devido fica desconhecido.** A obra passou a omitir o colaborador no retorno `calcular_devido=True` sem `retornar_objeto`. A correção de folga usa essa forma para a guardada, faz `.get(colab.pk)` e entrega `None` ao formatador, que devolve lista vazia. O aviso mensal desse ramo também fica sem persistência. O produtor é a correção de folga em competência guardada. O efeito é sumir com o aviso da comparação pago × devido. Esse caminho de leitura não regrava dinheiro da guardada. A entrega à lista única do DP com **motivo, batidas e escala** também fica [nao verificado]. `x_aval.txt:1` · `app/ponto/services/fechamento.py:1195` · `app/ponto/services/fechamento.py:1414` · `app/escala/folgas.py:840` · `app/escala/folgas.py:846` · `app/pautas/services.py:117`

## FILA

1. **Projeções das fatias 2–4.** O espelho já diferencia o pago lavrado do realizado de relógio. A obra muda as pontas do espelho, mas o riscado ainda junta por `HH:MM` e sentido, podendo ficar vazio se duas ocorrências disputarem a chave. A emissão por família e a apresentação no retrato também continuam nos seus leitores próprios. Os produtores são o montador do espelho, o gerador do TXT e o lavrador do retrato. Os efeitos de escrita em exportada estão no bloqueio 2. Divergência monetária autônoma dessas projeções [nao verificado]. `app/ponto/janela_he.py:210` · `app/ponto/services/espelho.py:687` · `app/ponto/services/espelho.py:748` · `app/folha/views.py:247` · `app/folha/retrato_folha.py:1240`
2. **Duas marcas legítimas de mesmo tipo e mesmo instante.** A main retinha a primeira recebida. A obra ordena por instante e identidade e pode descartar uma antes de entregar as batidas à ata e ao juiz. A entrada normal é o lote de batidas da apuração. Um par legítimo perdido por esse desempate em porta de produção ou no dado fornecido [nao verificado]. `07659dc8a:app/ponto/motor_calculo_v2.py:1008` · `app/ponto/motor_calculo_v2.py:1051` · `app/ponto/motor_calculo_v2.py:1069` · `app/ponto/motor_calculo_v2.py:1082`
3. **Sombra e releitura ainda têm conta própria.** A obra passou a transportar HE autorizada C9 em horas e zerar HE do dia só de FT em `reler`. O produtor da comparação é o fechamento e o comando de DIFF. A escrita da sombra usa `versao='oraculo'`. Efeito dessas mudanças por si no gravado financeiro `motor` [nao verificado]. `app/ponto/calculador/alimentacao.py:623` · `app/ponto/calculador/periodo.py:826` · `app/ponto/calculador/regras.py:886` · `app/ponto/services/fechamento.py:1530` · `app/ponto/services/fechamento.py:1560` · `app/ponto/management/commands/diff_calculador.py:416`

## Respostas aos seis pontos

1. **Leitores da lista fechada.** `periodos_de_turnos`, `_periodos_via_autoridade` e `calcular_mes` transportam e selecionam por identidade E/S, e o mensal veta envelope e fragmento creditados juntos. `_marcos_do_pareamento`, `_turnos_do_juiz`, `turnos_via_autoridade`, `parear_turnos` e `_pares_marcados` trabalham sobre entradas do juiz e da ata. `realizado_dos_turnos` ainda mede o relógio e desconta a pausa da sua própria projeção. O Partido ainda mede o gozo entre blocos pela pausa julgada e refaz o casamento da pontualidade com `_match_marcos`. `_janela_do_dia` e `aplicar_tolerancia` leem o `cadastro_x_realidade` do pareamento. `get_motor_cct` alimenta a versão nos dois ramos e o vigia a passa explicitamente. `montar_periodos_de` usa a fábrica para geometria. O corte de HE por jornada começa na competência 11. `app/ponto/adaptador_motor.py:90` · `app/ponto/motor_calculo_v2.py:594` · `app/ponto/motor_calculo_v2.py:608` · `app/ponto/motor_calculo_v2.py:994` · `app/ponto/motor_calculo_v2.py:1051` · `app/ponto/motor_calculo_v2.py:1859` · `app/ponto/motor_calculo_v2.py:2372` · `app/ponto/motor_calculo_v2.py:2707` · `app/ponto/motor_calculo_v2.py:3445` · `app/ponto/motor_calculo_v2.py:3501` · `app/ponto/turnos.py:716` · `app/ponto/turnos.py:789` · `app/ponto/turnos.py:1309` · `app/core/regua_cct.py:462` · `app/core/regua_cct.py:484` · `app/ponto/management/commands/vigiar_motor_autoridade.py:58` · `app/ponto/selecao_periodo.py:37` · `app/ponto/services/cartorio.py:163` · `app/ponto/motor_calculo_v2.py:3331`

   No dinheiro, as funções de noturno, HE e dobra leem a partição e a ponta autorizada. `_aplicar_he_noturna` ainda mede a HE de duração no fim da base. O Comercial ainda aplica a meta semanal ao banco. `particionar_ft` ainda classifica a rubrica pelo vínculo e pelo ciclo, e a dobra de folga sem C9 ainda é calculada em `dobra_da_folga_feriado`. O fechamento e a lavra somam a publicação, com contas próprias para falta decidida, crédito parcial e campos da grade. No espelho e na ponta pequena, o valor vem da publicação, com a perda de estado do bloqueio 6. No TXT, `avisos_de_apuracao` e `classificar_export` transportam motivos, o selo mede e conclui, `lavrar` persiste o carimbo e `estado_da_porta`/`conferir` o leem nas três entradas de emissão. A testemunha ainda refaz a conta dos bloqueios 3 e 4. `app/ponto/motor_calculo_v2.py:1153` · `app/ponto/motor_calculo_v2.py:1186` · `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:2173` · `app/ponto/motor_calculo_v2.py:3842` · `app/ponto/calculador/regras.py:400` · `app/ponto/services/dia_pago.py:137` · `app/ponto/services/fechamento.py:1206` · `app/ponto/services/fechamento.py:1343` · `app/folha/export.py:1084` · `app/folha/export.py:1439` · `app/folha/porta_export.py:1379` · `app/folha/porta_export.py:1495`

2. **Campos e unidades.** `TrechoDoPar` mede bruto e liberável em segundos. `_publicar_particao` escreve trabalhado, base, recorte e desconto em minutos, e arredonda a ponta consolidada em minutos inteiros. O recorte de `minutos_fora_janela` é bruto. O riscado e o aviso usam medida líquida, e o intermitente conserva o acréscimo legado fora do envelope no recorte. `pausa_julgada` conserva os instantes da pausa. `intra_descontada` mede o que saiu e `minutos_intrajornada_indenizada` segue em rubrica própria. O motor mantém noturno de relógio e noturno legal separados. Mensal e DiaPago convertem rubricas de minutos para horas e conservam os campos de grade em minutos. O banco lê a contribuição do par antes da meta e conserva o C9 enquanto a HE está retida. Os instantes do motor são locais com fuso, os da lâmpada antiga vêm de `HH:MM` e do marco, e o dia financeiro viaja em `dia_da_jornada`. As divergências de chave e medida estão nos bloqueios 4–6. `app/config/settings/base.py:94` · `app/ponto/motor_calculo_v2.py:96` · `app/ponto/motor_calculo_v2.py:211` · `app/ponto/motor_calculo_v2.py:1171` · `app/ponto/motor_calculo_v2.py:1663` · `app/ponto/motor_calculo_v2.py:2068` · `app/ponto/motor_calculo_v2.py:2136` · `app/ponto/motor_calculo_v2.py:2150` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/motor_calculo_v2.py:3227` · `app/ponto/juiz_batida.py:90` · `app/ponto/services/dia_pago.py:213` · `app/ponto/services/dia_pago.py:331`

   Na herança, o vão usa a saída **julgada**. A cópia dá precedência à troca **confirmada pelos dois juízos** e aplica `< 6 h` no feriado no ramo seguinte, inclusive com C9. Essa ordem é a do D6/C04 e diverge da leitura literal da frase do pedido de que a herança vence também na troca. A aplicação em frota [nao verificado]. `x_contrato_v5_2.md`, D6(b) e C04 · `app/ponto/motor_calculo_v2.py:2799` · `app/ponto/motor_calculo_v2.py:2808` · `app/ponto/motor_calculo_v2.py:2845`

3. **Dia sem veredito.** Sem dia julgado, o motor guarda batidas e identidade no aviso, deixa o par fora do trabalhado, HE e desconto e não abre novo veredito de falta/DSR naquele lote. Falha de previsto ou da foto de HE conserva a geometria conhecida e publica `nao_sei`. O DSR base pula a semana afetada. O Comercial faz uma segunda passada que pula a falha de previsto, mas não a falha de decisão de HE. Na não exportada, **o mensal inteiro anterior permanece**, inclusive rubricas, DSR e banco. O escritor atualiza só o aviso e não chama a lavra. Sem mensal anterior, cria a linha com os defaults numéricos e o aviso. O teste E5 explicita que o outro dia apurado em 540 fica lavrado em 480. Na exportada, vale a inconsistência do bloqueio 1. `app/ponto/motor_calculo_v2.py:2775` · `app/ponto/motor_calculo_v2.py:2904` · `app/ponto/motor_calculo_v2.py:3004` · `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3885` · `app/ponto/services/fechamento.py:1188` · `app/ponto/services/fechamento.py:1195` · `app/ponto/models.py:415` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:207`

4. **Exportada ou paga.** Há caminhos de regravação para mensal, DiaPago, ata da célula e retrato, detalhados nos bloqueios 1 e 2. O veto mínimo de emissão a partir de 11/2026 recusa carimbo legado, versão ou lista ausente, lista não vazia e tentativa diferente. O POST consulta o carimbo antes de aprovar. O registro confere antes do `create` e o regerador confere antes de publicar `NOVO` ou substituir. Essas guardas protegem a emissão contra um carimbo inválido. O bloqueio 3 descreve como a medição pode produzir um carimbo incompleto. `app/folha/views.py:136` · `app/folha/views.py:229` · `app/folha/models.py:179` · `app/folha/management/commands/regerar_txt_dominio.py:84` · `app/folha/management/commands/regerar_txt_dominio.py:138` · `app/folha/porta_export.py:1495`

5. **Ata e lavra antigas.** A ata antiga continua legível por marco e `HH:MM`. O leitor de papéis ainda usa o minuto local e se abstém se mais de uma marca ocupa o minuto, inclusive quando a lâmpada nova já tem identidade. O DiaPago antigo continua legível por colaborador, versão e data, sem identidade de par. Os leitores de pago e rubricas conservam as horas lavradas. O atestado novo não recupera a evidência histórica só dessa lavra. O ponto cego está no bloqueio 3. Compatibilidade de todos os leitores transitivos [nao verificado]. `app/ponto/juiz_batida.py:109` · `app/ponto/turnos.py:884` · `app/ponto/turnos.py:1817` · `app/ponto/services/dia_pago.py:928` · `app/ponto/services/dia_pago.py:963` · `app/ponto/services/dia_pago.py:974` · `app/folha/porta_export.py:669`

6. **Migration e transação.** O diff de `folha/models.py` acrescenta a conferência ao método `registrar`, sem alteração de campo, índice ou constraint. Não há migration devida por esse diff. O mensal e a lavra `motor` entram no mesmo `atomic`. Falha da lavra do motor marca rollback e propaga quando o chamador pede. Falha da alimentação ou da lavra da sombra reverte o savepoint dela, fica registrada e deixa o mensal e a lavra `motor` seguirem. Rollback em banco, suíte integral, DIFF de frota e leitura final [nao verificado]. `app/folha/models.py:174` · `app/ponto/services/fechamento.py:1103` · `app/ponto/services/fechamento.py:1517` · `app/ponto/services/fechamento.py:1530` · `app/ponto/services/fechamento.py:1563` · `app/ponto/services/fechamento.py:1580`

## 13/12 18:24 · sessao a74744dd044a · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: corrigir C04, o selo da grade e a prova do TXT, fechar a matriz e preservar o estado do C9 | onde: app/ponto/tests/test_par_pelo_turno_he_c20.py:30

A cópia disponível veio sem metadados Git. Conferi as mudanças visíveis no z1 contra os arquivos atuais. O anexo termina no meio de B27c, então o inventário completo desde `152158124` e a origem de cada mudança contra `07659dc8a` ficam [nao verificado]. Suíte inteira, DIFF de frota e leitura final ficam para as etapas indicadas. A falta dessas execuções ficou fora da contagem de bloqueios. `x_aval.txt:1` · `x_emenda_v3.txt:1`

## BLOQUEIO

1. **C04 fixa o resultado inverso ao corte informado para o feriado.** `20:00–00:00 = 240`, `05:00–09:00 = 240`, com vão de 300 min. Aplicando a precedência dada neste pedido, os 480 min pertencem a D. A matriz v5.2 ainda diz `240 em D + 240 em D+1`, o teste crava essa divisão e o motor verifica a troca confirmada antes da herança de feriado. Há prova pelo fechamento com vínculos reais de teste: ela exige 4 h de HE100 feriado e 240 min pendentes em D+1, onde a herança daria 8 h de HE100 na fixture. Portanto o gabarito protege uma diferença de **240 min de HE100** no escritor. Efeito em exportada e presença do caso na frota [nao verificado]. A incompatibilidade da cópia é provada. A origem da mesma precedência na main fica [nao verificado]. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:155` · `app/ponto/tests/test_par_pelo_turno_he_c20.py:30` · `app/ponto/motor_calculo_v2.py:2801` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1892` · `app/ponto/services/fechamento.py:1423`

2. **O fuzz da grade rejeita o campo que a obra passou a publicar.** O gabarito pede exatamente seis chaves. O montador singular entrega a batida como quarto elemento e `_celula_do_marco` acrescenta `identidade_batida`. A fixture usa objetos sem PK, mas eles também ganham identidade. Portanto uma célula casada já contradiz a asserção por leitura estática. O acréscimo da obra é o que o RED de C37 cobra nos dois montadores. A falha é do selo e, por si, não altera dinheiro, exportada ou dado gravado. `app/escala/tests/test_grade_fuzz.py:96` · `app/escala/tests/test_grade_cenarios.py:56` · `app/escala/utils.py:327` · `app/escala/utils.py:734` · `app/escala/utils.py:830` · `app/ponto/turnos.py:56` · `app/ponto/tests/test_par_pelo_turno_he_c37.py:40`

3. **A testemunha pode declarar limpa uma família que não mediu.** O motor publica `regime_he='semanal'` e `regime_he='comercial'`. A cobertura da porta ignora os dois campos. Num par semanal diurno, com dia e base presentes, sem C9, grupo, dobra ou intra indenizada, a cobertura deixa o dia passar e o diagnóstico também o pula porque `_intra <= 0`. Com as demais verificações limpas, o resultado pode sair com `par_nao_medido=[]`. O teste fabrica seis famílias, omite a semanal e a Comercial diurna, e usa para `grupo_he` `(1, 2)` no lugar da identidade publicada pelo motor. Além disso, o teste do zero chama auxiliares, e o carimbo guarda versão e lista de exceções, sem evidência do dia, base e estado do par medido. É falha na entrega obrigatória introduzida pelo atestado da obra. O produtor é `medir → concluir → lavrar`, consumido pelas três portas do TXT. A brecha permite liberar emissão sem a evidência requerida. Gravação de valor incorreto em produção ou alteração efetiva de exportada [nao verificado]. `app/ponto/motor_calculo_v2.py:3344` · `app/ponto/motor_calculo_v2.py:3573` · `app/ponto/motor_calculo_v2.py:3831` · `app/folha/porta_export.py:358` · `app/folha/porta_export.py:398` · `app/folha/porta_export.py:797` · `app/folha/porta_export.py:887` · `app/folha/porta_export.py:1385` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:300` · `app/ponto/tests/test_par_pelo_turno_he_c34.py:90`

4. **Faltam provas obrigatórias pela porta real.** Encontrei as seguintes lacunas na bateria da obra. Elas bloqueiam pelo aceite do v5.2. Cada lacuna é de prova e, por si, não grava dinheiro, não altera exportada e não corrompe dado. `x_emenda_v3.txt:1` · `app/docs/LEIS.md:159`

   - **C06 com PKs invertidos no contato** tem prova do filtro. A lavra integral dessa orientação fica [nao verificado]. Os produtores são o juiz chamado pelo mensal e a montagem que o segue. `app/ponto/tests/test_par_pelo_turno_he_c31.py:33` · `app/ponto/motor_calculo_v2.py:2700`
   - **C16, C17 Partido e C26 Partido noturno** chegam ao cálculo com resposta do juiz injetada. Cobrem a conta após o julgamento. A prova dessas mesmas figuras desde as batidas, pelo juiz ligado ao mensal, fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c22.py:37` · `app/ponto/tests/test_par_pelo_turno_he_c22.py:102` · `app/ponto/tests/test_par_pelo_turno_he_c22.py:136` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:106` · `app/ponto/motor_calculo_v2.py:2700`
   - **C27 60/245** apura as identidades em chamadas separadas. A sobrevivência dos dois pares legítimos no mesmo lote fica [nao verificado], como o próprio contrato registra. **C30a** força a divergência alterando um PK na montagem. O teste cobre a reação ao erro, mas um produtor natural desse contraexemplo pela porta de produção fica [nao verificado]. A prova do TXT injeta separadamente a linha `cadastro_zero` e o aviso mensal. `app/ponto/tests/test_par_pelo_turno_he_c27.py:108` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:125` · `app/ponto/tests/test_par_pelo_turno_he_c28.py:182` · `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:21`
   - **P9 e rótulos da matriz.** C04, C05, C23b e C38 passam pelo mesmo comparador de instantes, dia e trabalhado, que deixa de cobrar IDs, papéis e rubricas. A classe também mistura C38 comum e feriado sem os rótulos distintos exigidos. **C19** aceita qualquer leitura AST de um nome como prova de chamador. Uma mera referência passa por esse selo. `app/ponto/tests/test_par_pelo_turno_he_c20.py:13` · `app/ponto/tests/test_par_pelo_turno_he_c20.py:68` · `app/ponto/tests/test_par_pelo_turno_he_c20.py:84` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:32`
   - **Veto do TXT.** As três entradas exercitam o código de recusa. No subcaso de lista não vazia, a fixture também põe `valor=1`, então as três podem recusar pela divergência anterior sem exercitar a guarda da lista. O teste com `valor=0` e lista não vazia chega só a `estado_da_porta`. `app/ponto/tests/test_par_pelo_turno_he_c30.py:47` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:70` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:110` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:207` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:29` · `app/folha/porta_export.py:1500`

5. **O C9 fechado é gravado como se fosse um par separado.** O juiz põe C9 em turno fechado, e a lista recolhe qualquer turno com C9. O produtor `lavrar_teto_do_dia` grava o snapshot com rótulo de aberto mais saída órfã. Cadastro × Realidade ainda imprime “par separado” para todos os itens. O z1 removeu justamente o teste que distinguia as duas lavras. O substituto confere o turno fechado e o dono, mas deixa o texto falso passar. É mistura silenciosa de estado no snapshot da lista, produzida pela combinação que a obra deixou. A origem exata do formatador na main fica [nao verificado]. O escritor identificado grava a lista administrativa. Efeito sobre rubrica ou TXT [nao verificado]. `app/ponto/turnos.py:204` · `app/ponto/turnos.py:1620` · `app/ponto/services/teto_na_lista.py:68` · `app/ponto/services/teto_na_lista.py:100` · `app/ponto/services/teto_na_lista.py:109` · `app/escala/services/cadastro_realidade.py:430` · `app/ponto/tests/test_col129_teto_vira_lista.py:209`

## Gabaritos refeitos

| Mudança visível | Conta e fundamento |
|---|---|
| API, foto `10 → 11 h` | `11` é dado arbitrário da fixture. `19:00–07:01 = 721 min = 12,0167 h`, exibidos como `12,0`. Descontando 60 min, seriam `661 min = 11,0167 h`, exibidos como `11,0`. O teste exige diferença da foto e igualdade com o próprio leitor, portanto prova a fonte e a precisão, e a correção dos 721 minutos fica [nao verificado]. O dia de `06:57` continua 31/08 no gabarito, agora sem a célula explícita da véspera. `app/api/tests/test_espelho_app_fonte_e_geometria.py:97` · `app/api/tests/test_espelho_app_fonte_e_geometria.py:119` · `app/api/tests/test_espelho_app_fonte_e_geometria.py:292` · `app/api/views.py:1410` |
| F7b/F7c e intervalo | `09:30–15:00 = 330`; menos `12:00–13:00 = 60` dá **270**. F7b fixa a regra. F7c mudou de `270/60` para `330/0`, número da compatibilidade do 12x36 abaixo de 360, autorizado para ficar na INTERVALO. O pino separado ainda pede `270/60`. No calculador, `540/0` sem previsto recoloca `60 min = 1 h` do piso sobre o fato. Para `363,7` realizados com previsto `360`, o previsto dá piso 15 e o cadastro de 60 prevalece quando presente. A legenda que diz que 6 h exatas dispensam intervalo conflita com o piso de 15 min acima de 4 h. O zero do teste é da compatibilidade do ramo. A retirada de `675−660=15` deixa ali só `668−660=8`, que fica abaixo de 10. `app/ponto/tests/test_o280_bateria_da_lei.py:2087` · `app/ponto/tests/test_o280_bateria_da_lei.py:3407` · `app/ponto/tests/test_calculador_regras.py:78` · `app/ponto/tests/test_calculador_regras.py:93` · `app/ponto/tests/test_calculador_regras.py:113` · `app/escala/models.py:6` · `app/ponto/motor_calculo_v2.py:3236` · `x_avais_2207_0015_0115.txt:3` |
| Col129 e BOB | `21:30–05:42 = 492`, teto `492+240=732`, real `17:30–06:30 = 780`. Na outra figura, `08:00–12:00 = 240`, teto `480`, real `07:00–17:00 = 600`. Corrigir o cadastro para 10 h leva o teto a `840`. A troca de duas órfãs por uma é alteração do insumo. No BOB, a ponta pertence ao segundo par `16:00–17:30 = 90`, delimitada pela entrada dele, com os IDs 3/4. O marco nominal `15:20` daria 130 min se fosse usado sozinho. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56` · `app/ponto/tests/test_col129_teto_vira_lista.py:209` · `app/ponto/tests/test_col129_teto_vira_lista.py:223` · `app/ponto/tests/test_col129_teto_vira_lista.py:256` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:216` |
| B-B27/B27c e B22 | `08–12 + 13–18 = 240+300 = 540`, pausa `60`, em `4! = 24` ordens. Sai a distribuição histórica `540×14`, `600×4`, `300×6`. O novo valor sai das batidas. B27b exige invariância e ao menos um aberto, deixando passar uma contagem uniformemente inflada. Em B22, `19–07 = 720` em D e a E de `07:05` deixa **zero abertos em D e um em D+1**, com zero crédito nessa janela. O `60` de intra de D foi preservado. `app/ponto/tests/test_o280_bateria_da_lei.py:4943` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:216` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:383` |
| Dobra, sombra e foto de HE | `540−60=480` de HE100 e 60 de intra, ou `8 h + 1 h`. O mutante `540/60/480` passou de excesso acusado a família **NÃO MEDIDA**, conforme o recorte do TXT. No C13 da sombra, `07:02–12:59 = 357 min = 5,95 h`. Preservar esse mensal, a lavra `motor` e a sombra anterior segue o aval. Na foto de HE, `08:00–12:00 = 240`, e `12:00–12:30 = 30` só entra na apuração seguinte, que dá `270`. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:377` · `app/ponto/tests/test_feriado_um_juiz.py:373` · `app/ponto/tests/test_feriado_um_juiz.py:619` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:44` · `x_aval.txt:1` |

Na amostra restante, **C01** dá T244, B235, G9 e N124 de relógio, ou `124×8/7 = 992/7` legais. **C16** dá `800−60−20=720`, com B660 e G60. Sem a pausa interna, T780 e B720. **C25** dá `14×60−60=780` de HE100, com BH0 após o `sim`. **C33** dá `round(29,5/60)+round(29,5/60)=0`. **C37** dá `(240−120)×2=240` na antiga e `240+240−120=360` na nova. A versão nova começa em 11/2026, mantendo 08, 09 e 10 na anterior. `app/ponto/tests/test_par_pelo_turno_he_c23.py:60` · `app/ponto/tests/test_par_pelo_turno_he_c22.py:102` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:168` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:193` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:229` · `app/ponto/services/cartorio.py:163`

## FILA

1. **Grade e ata histórica.** O z1 apaga a prova dos quatro estados da lâmpada legada e a prova integrada da saída `05:05:45`, que espera 6 min. Pelo `HH:MM`, a conta dá 5. O teste atual chama `_status_da_luz(None)` diretamente e deixa passar a perda do instante absoluto. O produtor é o cartório, e o leitor real é `_celulas_da_ata`. A retirada desde c28 é visível. A origem na main e um efeito sobre dinheiro ou exportada ficam [nao verificado]. A projeção pertence à fatia 3. `app/escala/tests/test_leitor_status_pela_fonte.py:27` · `app/escala/services/leitor_celula.py:70` · `app/escala/services/leitor_celula.py:177` · `app/ponto/services/cartorio.py:751`

2. **Calendário, espelho e PDF.** O teste de falha LU3 trocou duas consultas e dois avisos exatos por “algum aviso”. O teste do marco passou a iterar sobre as marcações sem exigir que exista uma, e o selo do espelho passou de transporte das duas pontas a presença de nomes na AST. Saíram ainda as contraprovas da ata legada ambígua, dos dois relógios de mesma hora e do PDF da saída posicional. A prova do PDF c36 cobre aviso sem data, outra figura. Os produtores são o calendário e os montadores de espelho/PDF. São perdas de cobertura desde c28 em projeções das fatias seguintes. Regressão funcional contra a main, dano no gravado e alteração de exportada [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:822` · `app/colaboradores/services/calendario.py:697` · `app/colaboradores/tests/test_relogio_riscado_calendario.py:167` · `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:147` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1239` · `app/ponto/tests/test_par_pelo_turno_he_c36.py:47`

3. **Pauta da exportada.** O z1 remove cinco testes sobre versões, concorrência de batida, TTL do catálogo, parcelas que se anulam e guarda da leitura explícita. A conta removida é `pago 3`, `antigo 4`, `novo 6 h`, com `cura 2`, `outras origens 1` e `total 3`. Fechar outro par de 4 h com 2 h previstas acrescentaria 2 h a ambas as regras na foto seguinte, dando 6 e 8 h. Na cópia, o comando pede uma leitura única e, na composição guardada, essa chamada pode devolver o gravado. O comando é produtor de Pauta, e a comparação dupla da 09 está fora da fatia pedida. Equivalente para os testes de concorrência e origem da retirada contra a main [nao verificado]. Esse caminho escreve Pauta, sem demonstração de alteração no mensal, no DiaPago ou no TXT. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197` · `app/ponto/services/fechamento.py:778` · `app/docs/PROMPTS.md:3840`

4. **Sombra.** As asserções antigas de transporte e paridade pela lavra `oraculo` saíram do teste de porta, que conserva mensal e lavra `motor`. C40 recupera uma prova em memória de `120+120 min` de HE C9 e de FT `480/480/True → 480/0/False`. A conta da sombra também mudou no código, além do isolamento de falha autorizado. O produtor de produção grava `versao='oraculo'` depois da lavra oficial, em savepoint próprio. Origem de cada delta contra a main e efeito na frota [nao verificado]. A conta legada da sombra segue fora desta fatia. `app/ponto/tests/test_feriado_um_juiz_porta.py:970` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:40` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:72` · `app/ponto/services/fechamento.py:1525` · `x_aval.txt:1`

5. **Catálogos e catracas.** A composição acrescenta `copiar_batida_para_parear` e `identidade_da_batida` e retira `folgas_do_periodo` e `_geometria_do_plantao`. As retiradas são da lista da composição, pois as funções continuam na árvore. `segmentos_do_motor` e `reler` entram na classificação informativa `A2_menos_A1`, cuja igualdade também tem selo. Os registros mostram 8 pareadores e 52 derivações. Atribuição integral do delta à PAR contra a main [nao verificado]. Há catálogo desatualizado: B-B27 ainda descreve o pino e a distribuição antiga, embora o teste cobre 540 nas 24 ordens. A catraca de LU3 também passa de 144 para 143 junto com o afrouxamento. São registros de teste, sem produtor de dinheiro ou de exportada. `app/core/tests/test_medida_turno_do_par.py:138` · `app/core/tests/test_medida_turno_do_par.py:190` · `app/core/tests/test_medida_turno_do_par.py:330` · `app/core/tests/test_medida_turno_do_par.py:640` · `app/escala/alimentacao.py:83` · `app/ponto/turnos.py:1658` · `app/ponto/tests/test_o280_bateria_da_lei.py:868` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957` · `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`

**Dublês e contagem de abertos.** Além do dublê do TXT no bloqueio 3, o teste de espelho substituiu `PeriodoCalculo` por um `SimpleNamespace` que omite pontas efetivas, identidade, partição e estado. Ele serve às asserções de posicionamento das batidas. Uma falha de produção encoberta por esse dublê fica [nao verificado]. Na bateria, `ps + fts` conta ocorrências. Um `calcular_mes` deduplica candidatos por identidade e põe cada período em um único ramo, portanto o B22 não demonstra contagem dupla. A composição entre fatias concatena as listas, e o teste B22 não verifica disjunção por identidade nessa junção. Aberto duplicado produzido pelas portas reais fica [nao verificado]. `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:39` · `app/ponto/motor_calculo_v2.py:249` · `app/ponto/tests/test_o280_bateria_da_lei.py:175` · `app/ponto/motor_calculo_v2.py:2715` · `app/ponto/motor_calculo_v2.py:2936` · `app/ponto/services/fechamento.py:423` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256`

## 13/12 18:24 · sessao b3ce5bc8962a · FILA-LIVRE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir se o destino comum pode fechar com resposta ainda a validar fora do CSF | onde: app/docs/CORTES.md:532

## 1. O que a sonda mediu

**O item 1 original fica sem caso na amostra.** O anexo x3 registra **0 pais legados com resposta sem veredito**. Para chamados vivos de outra categoria que são destinos de pergunta e ficaram elegíveis em `reconciliaria()`, registra **1 colaborador / 1 dia em 10/2026**, **16 / 13 em 11/2026** e **29 / 18 em 12/2026**, todos em competências classificadas como não exportadas. A contagem é por competência. O número de pessoas distintas entre os três meses fica **[nao verificado]**. `x3_medida.txt:1` `app/docs/BACKLOG.md:1616` `app/ponto/supra_juiz.py:688`

**O `True` é da porta interna.** O anexo x4 troca a aquisição da trava por uma função vazia. A releitura do estado, a decisão do motor, a guarda da premissa e o plano da pergunta viva continuam rodando. Se ainda houver pergunta viva ancorada no chamado após simular o fechamento, o plano só passa quando encontra destino legítimo para todas as vivas. No ato, a porta relê sob trava, executa o reaponte e grava o estado na mesma transação. A sonda também deixa de fora as guardas do chamador e o que acontece durante a escrita. `x4_funcao.txt:1` `app/chamados/models.py:679` `app/chamados/models.py:701` `app/chamados/models.py:769` `app/chamados/models.py:403` `app/chamados/models.py:437`

## 2. Quem tenta fechar e onde a resposta aparece

- **Batida salva e evento de célula.** O `post_save` da batida roda por evento. O consumidor de `EventoCelula` está configurado para rodar **a cada minuto**. Ambos chegam ao retratador por premissa morta. Para módulos de furo, ele consulta o CSF ou a guarda de conversa antes da transição. A unidade de retratação também aplica a retenção BUG 31 ao destino comum. Nesse universo, uma resposta como a da sonda já pode barrar a chamada antes de `reconciliar()`. `app/ponto/signals.py:233` `app/config/crons.py:429` `app/chamados/reconciliador.py:1683` `app/chamados/reconciliador.py:1796` `app/chamados/reconciliador.py:1824` `app/chamados/reconciliador.py:454` `app/chamados/reconciliador.py:593`
- **Varreduras e caminho direto.** `supra_juiz --executar` está configurado diariamente a partir de **07:31 por empresa** e recusa CSF com conversa. `reconciliar_chamados` e `reconciliar_fantasmas` estão configurados **a cada 15 minutos** com `--alarme`. Há um caminho direto demonstrável em `detectar_ausencias`, configurado **a cada 5 minutos**: o ramo de afastamento chama a transição para `batida_ausente` viva com premissa morta, sem consulta prévia de conversa nesse ramo. O ramo de entrada atrasada do mesmo comando consulta a guarda pelo lastro. O cruzamento dos candidatos de x3 com esses atos, a cadência instalada e os fechamentos efetivos ficam **[nao verificado]**. `app/config/crons.py:397` `app/config/crons.py:427` `app/config/crons.py:648` `app/ponto/management/commands/supra_juiz.py:209` `app/ponto/supra_juiz.py:683` `app/ponto/management/commands/detectar_ausencias.py:340` `app/ponto/management/commands/detectar_ausencias.py:843` `app/ponto/management/commands/detectar_ausencias.py:404` `app/ponto/services/lastro.py:228`
- **Na tela, fechar o chamado e perder a resposta são resultados distintos.** O chamado sai da fila ativa e entra no histórico. Se a resposta segue viva e estava ancorada nele em competência aberta, o gate exige reaponte válido para fechar. O modal do gestor lista a pergunta pelo destino atual, mostra o texto e oferece **Validar** quando a guarda do formulário libera. Se o destino fecha sem reaponte, o S143 ainda pode reabrir o pai para recuperar crédito na fila. A fila global de validação seleciona perguntas respondidas e vivas pelo C6. O modal também carrega chamados encerrados e pode exibir a resposta no fio. Em dia trancado, o C6 retira a pergunta da fila ativa e a porta da tranca encaminha a resposta sem veredito à Pauta do DP. O destino de cada resposta de x3 e o botão que seu validador veria ficam **[nao verificado]**. `app/chamados/services/painel.py:158` `app/chamados/services/painel.py:302` `app/chamados/models.py:377` `app/chamados/models.py:437` `app/chamados/services/fio.py:117` `app/chamados/services/fio.py:344` `app/chamados/views.py:891` `app/templates/chamados/partials/modal_fio.html:222` `app/templates/chamados/partials/modal_fio.html:283` `app/chamados/services/disputa_emissao.py:2221` `app/chamados/juizes.py:1988` `app/chamados/services/fio.py:465` `app/chamados/juizes.py:1623` `app/chamados/services/competencia_trancada.py:236`

## 3. O que a lei escrita decide

| Fonte | Resposta para este caso |
|---|---|
| **O168 — JUIZ-CSF e JUIZ-DO-VEREDITO** | Decide o **CSF**: a resposta sem veredito protege pai e destino. A resposta validada ou materializada libera essa guarda. O aval anterior nomeava o gate **do pai**. O alcance a todos os fechadores do destino comum fica em aberto. `app/docs/CORTES.md:531` `app/docs/CORTES.md:532` `app/docs/PROMPTS.md:2191` |
| **O261 — FIO-MORTO-E-ESTRUTURAL e FIO-LE-O-JUIZ** | A célula governa a vida da pergunta e o fechamento deve preservar o alcance de uma pergunta viva. Isso fundamenta reatar ou recusar e permite listar uma viva até em disputa fechada. O corte deixa em aberto se a própria conversa deve manter **aquele chamado** aberto quando a resposta continua acessível por outro chamado. `app/docs/CORTES.md:412` `app/docs/CORTES.md:475` `app/docs/PROMPTS.md:1685` |
| **L-130** | Decide o que é resposta: **instante e texto não vazio**. O efeito dessa resposta sobre o fechamento do destino comum fica a cargo da regra que usa o juiz. `app/docs/LEIS.md:153` |
| **CLAUDE.md** | A regra manda buscar a decisão na lei vigente, medir na fonte e subir a lacuna com números e opções. O limiar de entrada de obra exige colaboradores e dias **afetados**. Os candidatos da porta interna ainda precisam passar pelo recorte do ato real. `CLAUDE.md:23` `CLAUDE.md:31` `CLAUDE.md:193` `CLAUDE.md:233` |

**Pai foi o escopo do aval da guarda interna. Categoria foi escolha de construção.** O predicado testa `pk` e `categoria == 'disputa_supervisao'`. A relação real de pai é `DisputaSupervisao.chamado_id`, usada na sonda. O destino comum continua coberto nos caminhos que consultam CSF ou BUG 31. `app/docs/PROMPTS.md:2191` `app/chamados/models.py:727` `app/ponto/supra_juiz.py:693` `app/chamados/juizes.py:2344` `x4_funcao.txt:1`

## 4. Veredito

**FECHA SEM OBRA para o item 1 na amostra. LEI QUE FALTA para a classe nova:** fora dos caminhos já cobertos por CSF ou BUG 31, a resposta sem veredito deve manter o destino comum aberto mesmo quando outro chamado pode recebê-la e oferecer validação? `x3_medida.txt:1` `app/docs/CORTES.md:532` `app/chamados/models.py:727` `app/chamados/models.py:437` `CLAUDE.md:193`

- **A. Manter o destino aberto até o veredito.** Estender a guarda central pelo mesmo juiz. O custo é reter também fechamentos legítimos por deduplicação que hoje podem reapontar a pergunta, além de ampliar a consulta no caminho de fechamento. `app/chamados/models.py:714` `app/chamados/models.py:403` `app/chamados/models.py:815`
- **B. Permitir o fechamento com acesso à validação preservado.** Manter as proteções já decididas e, nos demais atos, exigir que a resposta ainda a julgar fique em uma porta utilizável pelo validador, com reaponte atômico quando necessário. O custo é provar esse resultado da escrita até o botão para cada caminho alcançado. Um crédito na fila ou um texto no histórico, sozinho, não prova que a ação está disponível. `app/chamados/models.py:459` `app/chamados/services/raiox.py:65` `app/chamados/services/fio.py:380` `app/chamados/services/tarefa_do_dia.py:814`

O número que falta para decidir a entrada de obra é **colaboradores e dias que passam pelas guardas do ato real e qual acesso à validação sobra depois**. Esse número, o impacto financeiro e a confirmação independente do hash no diretório sem metadados Git ficam **[nao verificado]**. `CLAUDE.md:233` `app/chamados/reconciliador.py:593` `app/chamados/services/fio.py:380`

## 13/12 18:20 · sessao fc97ed857644 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 6 | proximo: medir colaboradores distintos e conferir o exportado antes de abrir obra | onde: app/chamados/services/fio.py:1480

**Leitura da cópia indicada.** O diretório tem o nome do hash pedido. A identidade do commit ficou [nao verificado], pois a cópia veio sem metadados Git. A análise foi só leitura. Os REDs abaixo são casos propostos e a execução deles ficou [nao verificado]. [nao verificado]

**O que bloqueia.** Seis itens ficam sem autorização para virar obra nesta triagem. Para cada um, o número decisivo é o de **colaboradores distintos com o efeito específico**, acompanhado de dias do turno distintos e do valor errado já exportado. Abaixo de dez, com erro exportado igual a zero, fica cadastro, aviso ou lista, conforme a regra do pedido. Os anexos deixam esses dois números [nao verificado] para os oito itens. A conferência de dinheiro precisa ligar a pessoa, a competência e a rubrica à versão do TXT que saiu e confrontá-la com a regra. Diferença estrutural ou mudança em recálculo, por si só, não comprova pagamento errado. A L-113 alterou o alcance da L-092 e preservou a versão anterior do TXT e a trilha. Nesta leitura, a conferência proposta é sem gravação. `app/folha/export.py:668`, `app/folha/haiku_export.py:59`, `app/folha/haiku_export.py:88`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:160-161`

### 1. E1-RECUSAS-SEM-CONTADOR

**FECHA SEM OBRA para a falta de contador geral.** O backlog descreve a 15c. Hoje, a porta da pergunta datada recusa com os motivos `origem_inexistente`, `origem_de_outro_colaborador` e `origem_sem_dia_do_turno`. As três causas entram no total `SEM_DIA_NA_SAIDA` do dry. O operador vê o total agregado e a linha separada `PERGUNTA_SOBRE_RETRATADA`. A causa individual aparece na recusa da porta. Contador separado por motivo, vigia de tentativas recusadas e mensagem efetivamente mostrada ao DP ou ao colaborador em cada rota ficam [nao verificado]. `app/docs/BACKLOG.md:941`, `app/chamados/models.py:3404-3420`, `app/chamados/services/fio.py:1480-1511`, `app/chamados/services/fio.py:2003-2046`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:580-598`

**Medida e menor diff.** Rodar o dry existente e, sobre os PKs de `sem_dia_na_saida()`, chamar `dia_do_turno_da_linha()` e agrupar as exceções pelo `motivo` real. Contar colaboradores e pares colaborador/dia por motivo. Para uma linha sem dia pelo juiz, manter um grupo `sem dia`; a data gravada pode aparecer como referência do acervo. Isso mede linhas persistidas. Frequência de tentativas recusadas e efeito no exportado ficam [nao verificado]. Se a lista precisar do detalhe, basta o resumo do próprio dry. Validação de cadastro só cabe onde a lista demonstrar erro de origem corrigível pela porta que o produziu. `app/chamados/services/fio.py:1493-1511`, `app/chamados/services/fio.py:2022-2046`, `app/chamados/services/fio.py:2152-2163`, `CLAUDE.md:11-16`, `CLAUDE.md:29-38`

**Lei e casos do detalhe por motivo.** O aval da retratada exigiu seu contador. A volta 15e ampliou o contrato para saída sem dia com contador. Para detalhá-lo, os leitores diretos são o dry e a triagem da migração, e a fonte continua sendo a recusa de `fio.py`. Alteração eventual em `fio.py` e na impressão do dry. REDs e mutantes, respectivamente: origem ausente → uma `origem_inexistente`, mutar para causa genérica; origem de outra pessoa → uma `origem_de_outro_colaborador`, retirar a comparação de dono; origem própria e apurável cujo juiz devolve `None` → uma `origem_sem_dia_do_turno`, retirar a contagem desse ramo. A retratada continua no total geral e na sua linha específica, com uma ocorrência em cada universo. `app/docs/PROMPTS.md:1986`, `app/docs/PROMPTS.md:1989-1990`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:428-437`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:580-598`, `app/chamados/tests/test_e1_v15c.py:133-147`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:409`

### 2. E1-DUPLICATA-SOBRE-RETRATADA

**TEXTO/AVISO, como lista de acervo.** A retratada sai do fecho do fato. Por isso, duas linhas da mesma chave podem aparecer na busca inicial e desaparecer quando `grupos_de_colisao()` exige um fecho com duas linhas. Há uma diferença importante: a guarda da migration 0053 agrupa pela chave `(batida_origem_id, motivo)` no horizonte e pode recusar a instalação do índice por um grupo que o dry deixa de mostrar. Com a constraint instalada, duas linhas elegíveis à mesma chave dentro do horizonte ficam impedidas pelo banco. Ainda pode haver acervo dos dois lados do horizonte. Estado da migration em produção [nao verificado]. `app/docs/BACKLOG.md:942`, `app/chamados/services/fio.py:2257-2271`, `app/chamados/services/fio.py:2470-2474`, `app/chamados/services/fio.py:2494-2508`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:31-66`

**O segundo achado procede em código.** `admin_decidiu_sem_ato()` seleciona pelo estado legado, pelo horizonte e pela ausência de decisão. O apply repete a seleção sob trava e pode gravar `SILENCIO` para uma pergunta sobre retratada. É uma linha nova no histórico da decisão. O efeito na tela de DP ou do colaborador fica [nao verificado]. O operador, no dry, tem o total de retratadas e a seleção de `sem_ato`, sem o cruzamento dos dois. O aval exclui a retratada como fato e proíbe gerar ou reatar pergunta sobre ela. O destino do mérito entre duas linhas históricas e a autorização para reconstruir esse `SILENCIO` ficam [nao verificado]. Exemplo da lacuna: uma das duas linhas tem resposta histórica e a outra tem carimbo legado sem ato. `app/chamados/management/commands/backfill_decisoes_pergunta.py:121-135`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:328-365`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:519-522`, `app/docs/PROMPTS.md:1986`, `app/docs/PROMPTS.md:1973-1975`

**Sonda, censo e diff.** Cruzar `perguntas_sobre_batida_retratada().pks` com `admin_decidiu_sem_ato()` e, em separado, agrupar as retratadas pela chave real do índice. Exibir grupos pré-horizonte, mistos e elegíveis à 0053, com pessoas e dias distintos em cada ramo e na união. Dinheiro errado exportado [nao verificado]. Leitores diretos: `universo_do_grupo`, `grupos_de_colisao`, backfill, dedup e guarda 0053. Escritores atuais: apply do backfill, via `DecisaoPergunta.registrar` e `retratar_para_canonica`. Menor diff para a lista: `backfill_decisoes_pergunta.py` e seu teste, com predicado compartilhado em `fio.py` se houver segundo leitor. RED: duas linhas da mesma retratada, uma de cada lado do horizonte, → um grupo no aviso e zero eleição pelo fecho. Mutante: usar o fecho para montar o aviso. RED do cruzamento: retratada elegível a `sem_ato` → aparece na lista antes do apply. Mutante: retirar a interseção. A escrita histórica só entra em eventual obra com decisão sobre o mérito. `app/chamados/services/fio.py:2401-2436`, `app/chamados/services/fio.py:2447-2512`, `app/chamados/management/commands/dedup_perguntas_fato.py:59`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:335-365`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:36-46`

### 3. RETRATADA-CONVERSA-E-REABRIR

**TEXTO/AVISO enquanto se mede. O corte segue parcial.** Na emissão, a última batida é consultada pelo juiz do turno quando falta a data. Sem dia, pergunta de hora é pulada e fica no log. Se a execução alcança o ramo sem dia de outro tipo, abre conversa sem transportar a origem consultada. Portanto, esse ramo perde a distinção entre conversa legítima e uma tentativa que partiu de episódio retratado. Conversa legítima, como a de âncora de ciclo, grava dia civil. Na correção, uma pergunta respondida sem carimbo passa pelo critério de corrigibilidade mesmo com origem retratada. Se enviada ao escritor, o lote pode guardar a foto da resposta e zerar resposta, validação e carimbo. A via terminal `motivo_retratado` protege a própria linha da pergunta. A retratação da batida de origem é uma condição diferente. O colaborador pode pedir correção no HTML e no app, e a supervisão vê a contagem anunciada no modal. Ocorrências reais por rota [nao verificado]. `app/chamados/services/disputa_emissao.py:394-462`, `app/chamados/services/disputa_emissao.py:1414-1423`, `app/chamados/models.py:2910`, `app/chamados/models.py:3331-3339`, `app/chamados/models.py:3908-3947`, `app/chamados/juizes.py:1712-1716`, `app/chamados/juizes.py:1980-1985`, `app/chamados/views.py:1338`, `app/api/views.py:2673`, `app/templates/chamados/partials/modal_fio.html:405-411`

**Sonda e menor diff.** Testar `gerar_perguntas_disputa()` nos contextos de emissão com origem conhecida, interceptando a abertura antes de escrever. No acervo, cruzar o contador da retratada com a saída de `perguntas_corrigiveis()` e com os alvos das chamadas diretas de `reabrir_para_correcao()`. Contar a união de pessoas cujo nascimento ou correção indevidos seriam recusados e separar dias do turno, referências gravadas e tentativas sem dia. A taxa de conversas antigas atribuíveis à retratada e dinheiro errado exportado ficam [nao verificado]. O menor diff de obra, se a medida habilitar, conserva a origem no chamador até a decisão e usa a mesma recusa tipada na seleção e no escritor de correção sob trava, antes da foto, do update e do evento. A exclusão deve aparecer na contagem já usada pela tela. `app/docs/PROMPTS.md:1986`, `app/docs/RELATO-ARQUIVO.md:47359`, `app/chamados/models.py:4239-4254`, `app/chamados/services/fio.py:2114-2128`, `app/chamados/services/disputa_emissao.py:1696-1751`

**Censo e REDs.** Nascimentos de conversa entram pela emissão, pela âncora e pela ação administrativa, todos em `PerguntaDisputa.abrir_conversa`. A seleção da correção tem como leitores a tag do modal, a supervisão sob trava e a porta do colaborador. O escritor também recebe validação, materialização e o comando de cura do limbo. Alterar `app/chamados/services/disputa_emissao.py`, `app/chamados/juizes.py` e testes dessas portas. RED de emissão: episódio R do mesmo colaborador com caminho que iria virar conversa → recusa `batida_retratada`, zero pergunta. Mutante: descartar o episódio antes da decisão. RED de correção: R respondida sem carimbo ao lado de K legítima → tela anuncia uma, POST direto de R grava zero ato e zero update, K volta a pendente. Mutantes: retirar o filtro da seleção e retirar, em outro ensaio, a guarda do escritor. A tela de marc ação retratada é uma raia adjacente. O diff proposto usa as portas da pergunta e a contagem existente do modal. `app/chamados/services/disputa_emissao.py:449`, `app/chamados/services/disputa_emissao.py:1416`, `app/chamados/services/acoes_disputa.py:105-117`, `app/chamados/services/acoes_disputa.py:272`, `app/chamados/templatetags/chamados_tags.py:247-248`, `app/chamados/models.py:2690-2729`, `app/chamados/views.py:1426-1434`, `app/chamados/services/validacao.py:1033`, `app/chamados/services/materializacao.py:1383`, `app/chamados/management/commands/curar_perguntas_em_limbo.py:71`, `app/docs/BACKLOG.md:2268`

### 4. JUSTIFICATIVA-ADMIN-FORA-DA-PORTA

**TEXTO/AVISO ao operador enquanto se mede.** O Django Admin registra `JustificativaAdmin` editável. Ali é possível gravar `aprovada` fora das rotas que atribuem autor e instante, invalidam o fechamento e tentam encerrar a cobrança de origem. O DP tem esses efeitos na aprovação individual, no lote de aprovação e na materialização de saída. O fechamento lê a justificativa aprovada, e a origem pode seguir cobrando se a gravação veio do admin. A trilha da porta e o aviso ao colaborador estão no fluxo de DP. A existência e o conteúdo de entradas do log próprio do Django Admin em produção ficam [nao verificado]. O aval é aprovação e encerramento no mesmo atomic, com as guardas da origem. `app/ponto/admin.py:18-22`, `app/ponto/services/justificativa.py:37-68`, `app/ponto/services/justificativa.py:225-273`, `app/ponto/services/justificativa.py:528-558`, `app/ponto/views.py:1873-1916`, `app/ponto/services/fechamento.py:871-881`, `app/docs/PROMPTS.md:1616`, `CLAUDE.md:26-28`

**Medida e menor diff.** Buscar mudanças de status atribuíveis ao admin e cruzar com a trilha de aprovação e com a origem viva. Interceptar a escrita de `encerrar_chamado_de_origem()` para separar os casos que a porta fecharia das retenções por irmã ou outra justificativa. Contar pessoas e dias por competência. O número de mudanças atribuíveis ao admin e o dinheiro errado exportado ficam [nao verificado]. Lista provisória para o DP tratar pela porta existente. Se a medida habilitar obra, o menor diff é aplicar o `SoLeitura` já usado em `AusenciaAdmin`, com teste no admin. `app/ponto/services/justificativa.py:37-68`, `app/chamados/reconciliador.py:442-466`, `app/core/models.py:285`, `app/core/admin.py:53-74`, `app/ponto/admin.py:37-45`, `app/docs/BACKLOG.md:952`

**Censo e RED.** A aprovação vem pelo individual e pela célula, pelo lote, pela materialização e pelo admin genérico. Os escritores vizinhos são os cadastros do pedido web/API, a rejeição individual, a rejeição em lote e a rejeição automática. Leitores da classe afetada: lista do DP, fechamento e encerramento da origem. Alteração em `app/ponto/admin.py` e no selo `app/core/tests/test_admin_so_leitura.py`. RED: operador autorizado a ver uma justificativa pendente consegue consultá-la, e uma tentativa de gravar `aprovada` pelo admin fica recusada sem mudar estado. A aprovação pela porta do DP invalida o fechamento e tenta fechar a origem no mesmo ato. Mutante: remover `SoLeitura` da classe. Há vizinhança direta com **DP-LOTE-SEM-TRAVA** em `ponto/views.py`. O diff proposto fica no admin. **LOST-UPDATE-AUSENCIA** é precedente de porta e trilha, em outro escritor. `app/ponto/views.py:1715`, `app/ponto/views.py:1783`, `app/ponto/views.py:1842-1916`, `app/ponto/views.py:1938-1954`, `app/ponto/views.py:1990-2007`, `app/api/views.py:1960`, `app/ponto/services/veredito_celula.py:319-345`, `app/ponto/services/justificativa.py:317`, `app/ponto/services/justificativa.py:476`, `app/core/tests/test_admin_so_leitura.py:65-112`, `app/docs/BACKLOG.md:2488`, `app/docs/BACKLOG.md:2665`

### 5. REATAR-ESCREVE-EM-DIA-TRANCADO

**TEXTO/AVISO enquanto se mede. A reata ainda tem caminhos de escrita.** A batida e a emissão chamam a mesma porta. O filtro de órfãs admite a pergunta trancada. A cerca da O261(C) tira a pergunta do HIST novo pelo juiz, mas deixa o HIST legado por igualdade. Com candidato único, pode costurar e chamar o resolver. No `c1`, C6 devolve falso pela própria tranca, o que deixa a pergunta sem resposta passar à tentativa de carimbo `sem_turno_aberto`. Há também a costura direta em candidato vivo. A cerca do HIST verifica competência **entregue**, uma condição diferente da tranca viva. O colaborador já perde a pergunta viva pela leitura do C6 e pode perder a volta esperada ao destrancar se ficar um carimbo. A L-051 preserva a história, e o corte posterior fez o silêncio reversível por leitura de `dia_da_pergunta_trancado`. O toque humano é consultado pelo próprio juiz. `app/ponto/signals.py:242`, `app/chamados/services/disputa_emissao.py:469-475`, `app/chamados/reconciliador.py:1842-1863`, `app/chamados/reconciliador.py:1947-1979`, `app/chamados/reconciliador.py:2002-2028`, `app/chamados/reconciliador.py:403-418`, `app/chamados/services/fio.py:1704-1726`, `app/chamados/juizes.py:1110-1147`, `app/chamados/juizes.py:1621-1627`, `app/docs/LEIS.md:94`, `app/docs/CORTES.md:379`, `app/docs/CORTES.md:523`

**Medida, diff e REDs.** Passar as candidatas reais de `perguntas_orfas_reatavies()` por `reatar_pergunta_orfa()` com interceptação de carimbo, costura, emissão e fecho. Contar somente quem chegaria a uma escrita com a tranca viva no dia da pergunta ou do destino, por ramo e na união. Quantidade atual e erro no exportado [nao verificado]. A primeira fronteira de cura é `app/chamados/reconciliador.py`, usando o juiz já registrado antes de liberar a escrita em cada destino efetivo, e o teste existente da O261(C). Leitores são emissão e reconciliação da batida. Escritores alcançados são `carimbar`/fecho no `c1`, `reapontar_resolvedora` e resolver no HIST, `reemitir_chamado_do_dia` no `c2` e `reapontar_resolvedora` no ramo direto. As alças próximas citadas em x2 precisam entrar no censo da classe antes de alargar o diff. `app/chamados/reconciliador.py:403-418`, `app/chamados/reconciliador.py:951`, `app/chamados/reconciliador.py:1760`, `app/chamados/reconciliador.py:1883`, `app/chamados/reconciliador.py:1976-2028`, `app/chamados/services/disputa_emissao.py:474`, `app/docs/RELATO-ARQUIVO.md:45935`

- Órfã `orfao_14h`, muda, dia trancado e sem turno aberto → zero carimbo e zero fecho. Mutante: liberar o `c1` na tranca. `app/chamados/reconciliador.py:335-376`, `app/chamados/reconciliador.py:403-418`
- Órfã com um chamado histórico que casa por igualdade, inclusive sem data própria mas com destino trancado → zero costura e zero resolução. Mutante: deixar o HIST legado fora da guarda. Os R8/R9 atuais cobrem o alcance novo com intervalo. `app/chamados/reconciliador.py:1949-1967`, `app/chamados/reconciliador.py:2002-2017`, `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:258-282`
- Destino vivo de dia trancado → zero costura direta. Mesmo caso com a tranca levantada pelo juiz → volta ao fluxo ordinário. Mutante: aplicar a guarda só depois da derivação que já encontrou o destino vivo. `app/chamados/reconciliador.py:1913-1915`, `app/chamados/reconciliador.py:2023-2028`, `app/chamados/juizes.py:1110-1117`

### 6. TRAVA-COLAB-X-DISPUTA

**FECHA SEM OBRA para a inversão nominal do backlog.** O aval de outubro registrou `Disputa → Colaborador` naquele HEAD e mandou reproduzir a hipótese. A ordem vigente na cópia é `Colaborador → Disputa → Chamado → Pergunta`. A retratação adquire o universo do colaborador antes da transição e do signal. O signal pode chegar ao cartório, e há uma postergação explícita para lavras que exigem a trava da entrega. `ChamadoColaborador.abrir`, o repasse dos órfãos e a declaração de texto passam pela catraca com Colaborador primeiro. A composição descrita em x1 perdeu o lado inverso. Isso responde à hipótese por leitura do código. Execução concorrente e incidentes reais percebidos pelo operador, DP ou colaborador [nao verificado]. `app/docs/BACKLOG.md:948`, `app/docs/PROMPTS.md:1604`, `app/docs/PROMPTS.md:1971`, `app/chamados/models.py:969-973`, `app/chamados/models.py:3150-3228`, `app/chamados/reconciliador.py:571-599`, `app/chamados/signals.py:222-230`, `app/ponto/services/cartorio.py:2421-2447`, `app/chamados/services/disputa_emissao.py:1012-1038`, `app/chamados/services/declaracao_texto.py:290-304`

**Prova que faltaria para reabrir.** Em banco de teste, instrumentar a catraca e executar a retratação no atomic externo em paralelo com repasse ou declaração para o mesmo colaborador. A ordem esperada é a mesma nos dois lados. Mutante do selo: adquirir Disputa antes de Colaborador no repasse. Para impacto, contar transações da composição de fato abortadas e os colaboradores e dias distintos ligados a elas. Sem banco nem log, esse número e erro exportado ficam [nao verificado]. Cadastro e rótulo não ordenam locks. O diff é zero para a hipótese nominal. O repasse tem chamador em `detectar_ausencias`; a hipótese examinada usa as travas de chamados e disputas, em vez dos escritores de ausência da raia LOST. `app/chamados/tests/test_e1_v7_catracas.py:387`, `app/chamados/services/disputa_emissao.py:1012-1038`, `app/ponto/management/commands/detectar_ausencias.py:816-828`, `app/docs/BACKLOG.md:2665`

### 7. C6-TETO-MARCO-PENDENTE

**TEXTO/AVISO enquanto se mede e se fecha o resultado esperado.** O cartório grava `pendente=True, acesa=None`. C6 já protege a pergunta contra absolvição por veredito provisório sem luz confirmada. Ainda devolve `True` direto quando o veredito do dia acusa. Em pausa, a leitura booleana também deixa `None` e `False` com o mesmo efeito no `all()`. Isso prova a

[truncado em 20000 de 27987 caracteres]

## 13/12 18:20 · sessao 62e3e76b4588 · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar as falhas de lançamento com upload e de contagem do cron, depois rodar os REDs | onde: app/ponto/services/ausencia.py:702

## BLOQUEIO

1. **O lançamento aprovado ainda pode desfazer a linha e deixar o arquivo novo.** A c7 colocou o SELECT de `_insumo_da_folha` no `atomic` do `save`, mas `_acordar_projecao` ainda consulta o teto quando o insumo que entrou na folha tem `data_fim=None`. Se essa consulta falhar, `_lancar_ausencia` ainda não devolveu a linha. O `atomic` externo desfaz o INSERT e a limpeza encontra `linha=None`. O painel produz esse caso com lançamento aprovado, upload e um dia. No INSS, a limpeza da view também depende de `criar_ausencia` já ter retornado. A consulta já podia falhar na main, onde o lançamento comum em autocommit já teria confirmado a linha. **A obra criou a combinação de linha desfeita e arquivo órfão.** O teste da c8 falha em outro SELECT. Incidência [nao verificado]. `app/ponto/services/ausencia.py:180`, `app/ponto/services/ausencia.py:228`, `app/ponto/services/ausencia.py:427`, `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:664`, `app/ponto/services/ausencia.py:702`, `app/ponto/models.py:915`, `app/ponto/views.py:2631`, `app/ponto/views.py:2655`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`.
2. **O cron pode perder a transição e ainda contá-la como vencida.** As consultas de Pauta aberta e de autor rodam depois da mudança de estado, dentro do `atomic` do item e fora do savepoint de `escrever`. Um erro SQL que aborte a transação é capturado em `_pauta_de_vencido`, que devolve `False`. Se o encerramento da transação resultar em rollback silencioso, o laço soma `fila=1`, `vencidos=1`, `pautas=0` apesar de a ausência continuar em `aguardando_documento`. Uma falha no próprio `escrever` tem savepoint e pode deixar a transição confirmada com `pautas=0`. A main já aceitava transição sem Pauta em caso de falha na Pauta, mas a transição já estava confirmada antes dessas consultas. **A obra criou a possibilidade de contar uma transição desfeita no cron de produção.** Resultado executado e incidência [nao verificado]. `app/ponto/services/ausencia.py:1316`, `app/ponto/services/ausencia.py:1350`, `app/ponto/services/ausencia.py:1396`, `app/ponto/services/ausencia.py:1422`, `app/pautas/services.py:175`, `app/config/crons.py:766`.

A cópia contém o código e os testes finais, mas veio sem metadados Git. A comparação com a main e a c6 usa o material colado. O texto recebido termina no meio do laudo da c6, antes das linhas raspadas de produção, do laudo separado da escalada e de `x_mutantes.txt`/`x_red.txt`. Identidade Git, ocorrências em produção, resultados do recorte final e resultado nominal dos mutantes [nao verificado]. [nao verificado]

## 1. Decisões D1–D9 da c7

| Decisão | Veredito |
|---|---|
| D1 | **Cumprida.** `order_by('pk')`, transação única e rollback do dry. O teste observa os dois FOR UPDATE em dias já vivos. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/management/commands/marcar_abandono_provisorio.py:39`, `app/ponto/management/commands/marcar_abandono_provisorio.py:98`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72`. |
| D2 | **Cumprida na fronteira pedida.** O commit da própria porta limpa criada ou reaberta, e a viva devolvida fica fora. Os dois testes distinguem essas saídas. `app/ponto/services/ausencia.py:440`, `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:487`, `app/ponto/services/ausencia.py:1488`, `app/ponto/tests/test_lost_update_ausencia_c7.py:95`, `app/ponto/tests/test_lost_update_ausencia_c7.py:124`. |
| D3 | **Mudança literal cumprida, garantia incompleta.** O SELECT pedido está com o `save`. O evento e o acordador seguem na cauda, inclusive em férias. A premissa sobre o acordador falha no SELECT do teto. O selo estrutural já tinha mudado contra a main para reconhecer `_lancar_ausencia`. `app/ponto/services/ausencia.py:185`, `app/ponto/services/ausencia.py:667`, `app/ponto/services/ausencia.py:690`, `app/ponto/services/ausencia.py:702`, `app/ponto/services/ausencia.py:1549`, `app/ponto/tests/test_lote7_selo_escritor_acorda.py:303`. |
| D4 | **Cumprida.** A releitura compara só `colaborador_id`. Se a nova Empresa estiver fora das travas, o cartório permite a lavra ordinária e adia após o commit a que exige a entrega. O teste c3 distingue os dois campos e o c7 exige dois vencidos. `app/ponto/services/ausencia.py:95`, `app/ponto/services/cartorio.py:2426`, `app/ponto/services/cartorio.py:2445`, `app/ponto/services/cartorio.py:2495`, `app/ponto/tests/test_lost_update_ausencia_c3.py:76`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`. |
| D5 | **Cumprida.** Gate e foto usam a peça local. O teste recusa o clique na irmã e aprova o grupo pela raiz. O dublê perdeu o campo da referência. `app/ponto/services/ausencia.py:856`, `app/ponto/services/ausencia.py:873`, `app/ponto/services/ausencia.py:1190`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1785`. |
| D6 | **Cumprida no predicado.** Status e prazo governam a fila, férias ficam fora e a peça local não exclui. C5 conserva a corrida do prazo. A falha de Pauta do bloqueio 2 fica fora dessa prova. `app/ponto/services/ausencia.py:1334`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`, `app/ponto/tests/test_lost_update_ausencia_c5.py:356`. |
| D7 | **Cumprida por leitura.** Os seis casos estão no arquivo da c7, com relógio fixo, ganchos de SQL e sem função criada em laço capturando variável. Ruff desta cópia [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:25`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`. |
| D8 | **Entregue no anexo.** Os sete patches e os testes esperados estão na entrega colada. Aplicabilidade nesta cópia e mortes observadas [nao verificado]. Os alvos de teste estão em `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:95`, `app/ponto/tests/test_lost_update_ausencia_c7.py:124`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`. |
| D9 | **Inventário entregue, com uma correção.** A view da main já substituía tipo vazio pelo tipo da foto. A obra deslocou o fallback para a linha travada. A entrega também registra que o acordador pode consultar o teto, consequência examinada no bloqueio 1. `app/ponto/views.py:3044`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/ausencia.py:228`. |

## 2. Quem escreve e quem lê

| Campos | Escritores e leitores de produção |
|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Lançamento e edição escrevem as entradas. `Ausencia.save` deriva fim, dias e minutos. Transição e curador persistem os derivados. Leem sobreposição, precedência, folha, cartório e H06. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:759`, `app/ponto/services/ausencia.py:1114`, `app/ponto/services/ausencia.py:1915`, `app/ponto/models.py:881`, `app/ponto/turnos.py:2950`, `app/ponto/precedencia.py:430`, `app/folha/export.py:70`, `app/ponto/signals.py:142`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:144`. |
| `status`, `prazo_documento` | Lançamento inicializa. Transição escreve o estado e limpa prazo. Rejulgamento e reabertura repõem prazo. Anexo, DP e cron delegam à transição. Férias têm escritor próprio de `status`. Leem cron, painel, app, folha e consumidor de chamados. `app/ponto/services/ausencia.py:580`, `app/ponto/services/ausencia.py:802`, `app/ponto/services/ausencia.py:1103`, `app/ponto/services/ausencia.py:1156`, `app/ponto/services/ausencia.py:1334`, `app/ponto/services/ausencia.py:1482`, `app/ponto/services/ausencia.py:1655`, `app/ponto/views.py:2845`, `app/api/views.py:3066`, `app/folha/export.py:87`, `app/ponto/signals.py:277`. |
| `documento`, `descricao` | Lançamento, anexo e reabertura gravam a peça. Lançamento, edição, decisão e reabertura gravam o texto. Leem gate, download, reenvio, lote de atestados, cartas de troca e backfill de férias. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:764`, `app/ponto/services/ausencia.py:873`, `app/ponto/services/ausencia.py:1151`, `app/ponto/services/ausencia.py:1232`, `app/ponto/services/ausencia.py:1475`, `app/ponto/services/ausencia.py:1674`, `app/ponto/views.py:2206`, `app/api/views.py:1807`, `app/ponto/services/atestados_lote.py:46`, `app/ponto/portas/celula.py:801`. |
| `aprovado_por`, `aprovada_em`, `hora_ini`, `hora_fim`, `atualizado_em` | Lançamento aprovado e decisão põem os carimbos. O modelo deriva a data faltante. Aprovação com período e correção do período gravam as horas. Edição, curador, período e rejeição de férias incluem `atualizado_em`. Leem cartão, cobertura parcial, cartório e reversão H06. `app/ponto/services/ausencia.py:594`, `app/ponto/services/ausencia.py:763`, `app/ponto/services/ausencia.py:1174`, `app/ponto/services/ausencia.py:1226`, `app/ponto/services/ausencia.py:1657`, `app/ponto/services/ausencia.py:1915`, `app/ponto/models.py:827`, `app/ponto/models.py:881`, `app/ponto/services/dia_decidido.py:555`, `app/ponto/turnos.py:2731`, `app/ponto/services/cartorio.py:383`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:154`. |
| `colaborador`, `registrado_por`, `chamado_origem`, `agendamento_ferias`, `hora_extra_100`, `criado_em`, `documento_referencia` | INSERT grava identidade, autor, origens e opção de HE. O modelo carimba criação. Backfill/reversão gravam a FK de férias. A referência documental é lida por download e grupos, e tem `SET_NULL` na exclusão da raiz. Escritor atual de negócio da referência [nao verificado]. Dono é lido no escopo e na trava, autor no gate, chamado na origem do ato, agendamento no espelho e criação na ordenação da API. Leitor de `Ausencia.hora_extra_100` [nao verificado]. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:599`, `app/ponto/services/ausencia.py:1759`, `app/ponto/services/ausencia.py:1868`, `app/ponto/models.py:789`, `app/ponto/models.py:804`, `app/ponto/models.py:826`, `app/ponto/services/ausencia.py:95`, `app/ponto/services/ausencia.py:885`, `app/ponto/views.py:2206`, `app/api/views.py:1817`, `app/core/juizes.py:509`. |

**FILA — composição pela foto, herdada e com produtor.** Os dois saves integrais saíram e `mudar_estado` relê. Rejeição em lote e cancelamento individual/em lote ainda montam `descricao` com o texto anterior à trava. Se Corrigir gravar uma descrição nesse intervalo, `decidir` pode sobrescrevê-la com o texto composto pela view. O antes da auditoria de cancelamento também vem da foto. A preservação de CID na árvore F3 [nao verificado]. `app/ponto/services/ausencia.py:769`, `app/ponto/services/ausencia.py:1092`, `app/ponto/services/ausencia.py:1232`, `app/ponto/services/ausencia.py:1915`, `app/ponto/views.py:2494`, `app/ponto/views.py:2530`, `app/ponto/views.py:2978`, `app/docs/BACKLOG.md:2658`.

## 3. Pares de trava e duração

| Caminhos que se cruzam | Comparação |
|---|---|
| Lançamento ou ato genérico × INSS, Resolver ou lançamento concorrente | A porta genérica toma Empresa → Colaborador → Ausência ou chave do INSERT. O caminho inverso da main era Ausência/chave → signal → Empresa → Colaborador. A obra fecha essa volta entre produtores genéricos antes da consulta de conflito. INSS e Resolver já entram com Colaborador, e a lavra que exige Empresa é adiada. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:437`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:1055`, `app/ponto/services/cartorio.py:2422`, `app/ponto/views.py:2628`, `app/ponto/services/veredito_celula.py:365`. |
| Abandono × regularização externa de um fio com vários donos | A c6 podia tomar os mesmos Colaboradores em sequência inversa, inclusive em dias já vivos que na main retornavam antes da lavra. Hoje o abandono percorre PK crescente e a regularização toma o conjunto em PK crescente antes de Disputa e Chamado. A inversão específica fechou. `app/ponto/management/commands/marcar_abandono_provisorio.py:35`, `app/ponto/services/ausencia.py:558`, `app/api/views.py:2964`, `app/chamados/services/regularizacao_ext.py:104`, `app/chamados/models.py:3180`. |
| Plantio × ato genérico com lavra síncrona | Plantio toma Colaborador → Disputa → Chamado → Pergunta → Ausência. No sentido inverso, o save da ausência pode chegar a Disputa/Chamado pela lavra. O Colaborador comum serializa os dois caminhos. A main já tinha essas chamadas e também podia entrar pela Ausência sem a trava inicial do dono. Ciclo que feche por vínculos entre donos diferentes [nao verificado]. `app/chamados/services/materializacao.py:1105`, `app/chamados/services/materializacao.py:2338`, `app/chamados/services/materializacao.py:2463`, `app/chamados/models.py:3201`, `app/ponto/services/cartorio.py:1090`, `app/ponto/services/cartorio.py:1128`, `app/ponto/signals.py:299`. |
| Troca de plantão × ato genérico | A troca toma as Ausências e depois os Colaboradores. INSS/Resolver já ofereciam a volta na main pela reabertura. Corrigir, Anexar e outros atos ampliam o lado Colaborador → Ausência. **FILA.** Chamador de produção da troca [nao verificado]. `app/ponto/portas/celula.py:703`, `app/ponto/portas/celula.py:789`, `app/ponto/portas/celula.py:812`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/ausencia.py:1145`, `app/ponto/views.py:2628`. |
| Férias × portas de Empresa/Colaborador/Ausência | Cancelar ou remarcar toma Agendamento → Período → Ausência e o signal pode pedir Empresa e Colaborador. Agendamento novo começa pelo Período. O backfill trava Agendamentos com o Período no join e depois Ausências. São caminhos herdados. A porta genérica recusa a derivada antes da trava, e a consulta de conflito é leitura. A volta que feche ciclo sobre o mesmo Agendamento, Período ou espelho [nao verificado]. `app/ferias/services.py:575`, `app/ferias/services.py:636`, `app/ferias/services.py:691`, `app/ferias/models.py:444`, `app/ponto/services/ausencia.py:92`, `app/ponto/services/ausencia.py:1644`, `app/ponto/services/ausencia.py:1835`, `app/ponto/turnos.py:2950`. |

**Quem já entra em transação.** INSS entra com Colaborador, assim como Resolver. O plantio pode entrar com Colaborador, Disputa, Chamado e Pergunta. A resposta simples materializa depois do seu `atomic` local, embora uma transação do chamador possa sobreviver. O backfill do fio toma Empresas antes dos donos. A regularização de turno entra após a Justificativa, cujo signal pode já ter tomado Empresa/Colaborador. O abandono entra pelo `atomic` do comando e acumula travas. Férias entram pelo agendamento ou período quando a origem os detém e passam pelo ramo que pula as travas genéricas. `app/ponto/views.py:2628`, `app/ponto/services/veredito_celula.py:365`, `app/ponto/services/veredito_celula.py:505`, `app/chamados/services/materializacao.py:2463`, `app/chamados/services/disputa_emissao.py:1520`, `app/chamados/services/disputa_emissao.py:1632`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/ponto/services/regularizacao.py:87`, `app/ponto/signals.py:188`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/services/ausencia.py:437`.

**Por quanto tempo.** A batida comum não cria ausência. Sua lavra síncrona e o recálculo pós-commit podem esperar a mesma Empresa. No app, PWA, painel comum e copiloto, Empresa fica presa desde antes do conflito até o commit ou rollback da porta. O anexo do reenvio pode tomar Empresa de novo em outro ato. Na aprovação/rejeição individual de intervalo, a trava dura até o fim do grupo. Nos lotes HTTP, até o fim de cada item. No cron de documentos, até o fim do item com ação, inclusive Pauta, antes do push. No passivo de status e no curador, por linha. No H06, também no dry e durante `fsync` no apply. Na regularização, até o fim da Justificativa, ausências, chamados e auditoria no mesmo `atomic`. No abandono, da primeira chamada que toma Empresa até o fim de **todo** o comando, inclusive no dry. Na main isso dependia de uma escrita disparar lavra elegível. Agora vale mesmo se todos aqueles dias já estiverem cobertos. Essa retenção alcança o TXT da mesma empresa. Tempos e volume real de espera [nao verificado]. `app/ponto/registro_batida.py:222`, `app/ponto/registro_batida.py:254`, `app/ponto/services/fechamento.py:2216`, `app/ponto/services/ausencia.py:437`, `app/api/views.py:1809`, `app/ponto/views.py:2766`, `app/core/views_ia.py:997`, `app/ponto/views.py:2451`, `app/ponto/views.py:2870`, `app/ponto/views.py:2942`, `app/ponto/services/ausencia.py:1316`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:27`, `app/ponto/services/ausencia.py:1903`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:136`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:255`, `app/ponto/services/regularizacao.py:142`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/folha/views.py:135`.

## 4. Nascimento, reabertura e reenvio

| Chamador | Saída observável |
|---|---|
| App | INSERT devolve HTTP 200 `ok` com ID e abre chamado no DP. Viva da mesma chave ou rejeitada reaberta devolve 200 `ja_recebido` com o mesmo ID. Com upload, a reabertura já o grava, e a viva só recebe o upload se o campo local ainda estiver vazio. Veto `sobreposicao` vira 409 com aviso. Outras recusas da criação viram 400, inclusive `estado_mudou` se alcançar esse ramo. Erro de banco sobe e o anexo do reenvio está fora da captura da criação. `app/api/views.py:1777`, `app/api/views.py:1785`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:484`, `app/ponto/services/ausencia.py:1145`, `app/ponto/services/ausencia.py:1488`. |
| Painel, PWA e copiloto | Usam veto no lançamento. Recebem a criada ou a rejeitada reaberta. Viva conflitante pode recusar. O PWA tem veto antes da porta e usa o estado devolvido para orientar o usuário. Painel e PWA traduzem recusa de negócio. O PWA também traduz outras exceções em erro de tela. `app/ponto/views.py:2631`, `app/ponto/views.py:2661`, `app/ponto/views.py:2754`, `app/ponto/views.py:2773`, `app/ponto/views.py:2785`, `app/ponto/services/checar_ausencia.py:43`, `app/core/views_ia.py:997`. |
| Abandono e regularização de turno | `garantir_ausencia` devolve `(linha, True)` no INSERT e `(linha, False)` na devolução por conflito ou na reabertura. Só o INSERT aumenta o contador. Erro de banco desfaz a transação do chamador. `app/ponto/services/ausencia.py:525`, `app/ponto/services/ausencia.py:558`, `app/ponto/services/ausencia.py:707`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/ponto/services/regularizacao.py:116`. |
| Resolver, plantio e férias | Resolver usa a linha para anunciar o ato e traduz `AusenciaInvalida`. Plantio pede `retornar_mesmo_tipo`, pode receber a viva ou reaberta e segue a materialização. Férias passam a origem e contam a chamada bem-sucedida como criada. Recusa de negócio do espelho entra no relatório de recusadas. Erro de banco segue além desse `except`. `app/ponto/services/veredito_celula.py:505`, `app/chamados/services/materializacao.py:1105`, `app/chamados/services/materializacao.py:1144`, `app/ponto/services/ausencia.py:541`, `app/ponto/services/ausencia.py:1549`. |
| Reversão e upload direto | Reversão exige motivo e rejeitada atual. A view de reversão não envia upload. No upload do app, o filtro exige a própria ausência e a porta reconfirma aberta, com 404 se sumir e 409 se deixar de estar aberta. O painel pode substituir em qualquer estado permitido pela guarda de férias. `app/ponto/services/ausencia.py:1459`, `app/ponto/views.py:2813`, `app/api/views.py:3062`, `app/api/views.py:3095`, `app/ponto/views.py:2224`. |

**Disco e commit.** Veto anterior ao save não grava no storage do mo

[truncado em 20000 de 37418 caracteres]

_3106 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
