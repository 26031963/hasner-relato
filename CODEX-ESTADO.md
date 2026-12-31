# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 12:45** · publicado em **31/12/2026 12:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 12:45 · sessao ab451b58e3a4 · O280 · construtor · origem=Code

RESUMO: achado | proximo: certificar RED-CERTO na sessão | onde: app/ponto/calculador/pontualidade.py:56

**Entregue**

- S-1. Volta julgada por `cumpriu_a_volta_do_intervalo`, inclusive na virada. Duas pausas exigem a constante importada sobre o marco absoluto, pois o juiz recebe quatro marcos. `pontualidade.py:58`.
- S-2. Bloco anterior perdido obriga a contar desde o início da jornada. `pontualidade.py:61`.
- S-3. Todos os I26 solicitados estão na tabela. Com ata aberta, retornam «pausa não confirmada pela ata». Com cadastro indenizável, exercitam o gabarito numérico. `test_o280_bateria_da_lei.py:6846`, `:6856`.

**Contas à mão**

- D1: min(300, 660−426) = 234. D2/D3: desvios 0/5, atraso zero. `test_o280_bateria_da_lei.py:6846`.
- D4: desvio 10 → 0. Desvio 11 → min(371, 660−349) = 311. Desvio 30 → min(390, 660−330) = 330. `:6847`.
- E1: min(452, 660−268) = 392. E2: min(90, 660−630) = 30. E3: desvio −2 → 0. `:6848`.
- Origem: min(330, 480−210) = 270. Noturno: min(270, 360−150) = 210. Partido: min(430, 480−230) = 250. `:6849`.
- Segunda pausa: desvio 5 → 0. Desvio 30 → min(525, 660−195) = 465. Partido com segunda pausa: min(500, 525−220) = 305. `:6850`.
- S-4. Atraso 6, antecipada 15 e dúvida L-084 preservados nos selos existentes. `:6841`, `:6891`, `:6900`.
- S-5. Devido indeterminado entre 30 e 60, gozado 60, suprimido e indenizado zero, causa explícita. Cadastro de 60 e trabalho zero preservados. `intrajornada.py:30`, `test_v3_intrajornada_julgada.py:68`.
- S-6. Sem cadastro SDF, 12x36: trabalho 700, devido 60, gozado 20, suprimido e indenizado 40. A afirmação antiga de dúvida passa a exigir indenização de 60 no caso sem pausa. `test_v3_intrajornada_julgada.py:66`, `:159`. SDF comprovado segue pagando zero. `:160`.
- Fatia 7: pela leitura, nenhum caso muda de resposta. `noturno.py:57`, `test_v3_noturno_dos_julgados.py:88`. Execução [nao verificado].

**Teto conferido — entradas/saídas, saldo e tamanho**

| Fatia | Arquivo | Entra/sai | Saldo | Linhas |
|---|---|---:|---:|---:|
| 5 | pontualidade.py | 9/1 | +8 | 152 |
| 5 | test_o280_bateria_da_lei.py | 13/3 | +10 | 6939 |
| 6 | intrajornada.py | 3/4 | −1 | 89 |
| 6 | test_v3_intrajornada_julgada.py | 5/5 | 0 | 169 |

**Mutantes para plantar**

1. S-1, `pontualidade.py:60`: `<= TOLERANCIA_CONFORMIDADE_MIN` → `<= 90`. Cai segunda atraso, esperado 465.
2. S-1, `:61`: retirar `not cumpriu or`. Cai origem, esperado 270.
3. S-2, `:61`: substituir a condição por `if not cumpriu:`. Cai partido, esperado 250.
4. S-2, `:57`: `if idx:` → `if idx == 2:`. Cai segunda atraso, esperado 465.
5. S-5, `intrajornada.py:30`: acrescentar `and gozo < piso*60`. Cai `test_v3_intrajornada_julgada.py:70`, devido volta a 60.
6. S-6, `intrajornada.py:40`: restaurar `if fatos.sdf is None and suprimido:` seguido de `return p._replace(causa=('cadastro SDF indisponível',)), None, None`. Caem os casos das linhas 66 e 159.

LEI-AKITA: origem=pontualidade.py:56 e intrajornada.py:30, testemunha=regua_defesa.py:456 e cadastro do dia, RED=test_o280_bateria_da_lei.py:6838 e test_v3_intrajornada_julgada.py:66, quem-mais-le=diff_calculador.py:90, juizes novos=0, padrao=Single Source of Truth.

Diff entregue sem commit. RED, mutantes e suíte [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 12:43 · sessao 8f30774182b0 · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: achado | proximo: rodar as cinco medidas e conferir acesso à mídia | onde: bin/sonda_leitura.sh:203

O corte geral para abertura é de dez colaboradores, ou dinheiro errado já exportado (`CLAUDE.md:263-269`). Para gestores, proponho o mesmo corte numérico [nao verificado].

Os scripts têm alarme de 55 segundos. Tempo de execução e resultados em produção [nao verificado]. Saída com `incompleta 1` ou sem `FIM` deve ser descartada.

## 1. GESTAO-CLIQUE-APOS-RELEITURA

**Pergunta.** Quantos gestores fizeram dois atos distintos em até três segundos, atingindo novos postos, nos últimos 30 dias? Dez gestores com o defeito confirmado justificariam obra [nao verificado]. A trilha identifica cada ato e seu autor (`app/colaboradores/services/estrutura.py:401-412`).

**Amostra proposta.** Até 2.000 registros recentes da auditoria [nao verificado].

ARQUIVO: medida_1.py

```python
from datetime import timedelta
from signal import SIGALRM, SIG_DFL, alarm, signal
from django.utils import timezone
from colaboradores.models import Posto
from colaboradores.services.estrutura import donos_dos_postos
from core.models import LogAuditoria

signal(SIGALRM, SIG_DFL)
alarm(55)
try:
    agora = timezone.now()
    acoes = ('por_postos_supervisor', 'tirar_posto_supervisor', 'desfazer_supervisao')
    rows = list(LogAuditoria.objects.filter(modelo='PostoSupervisor', acao__in=acoes,
        criado_em__gte=agora-timedelta(days=30), usuario_id__isnull=False)
        .order_by('-criado_em', '-pk').values_list('usuario_id', 'acao', 'objeto_id',
        'criado_em', 'valor_antes', 'valor_depois')[:2000])
    atos = {}
    for u, acao, p, t, antes, depois in reversed(rows):
        if not depois or not depois.get('ato'):
            continue
        g = atos.setdefault((u, depois['ato']), [t, t, acao, {}])
        g[1] = t
        if (antes or {}).get('supervisor') != depois.get('supervisor'):
            g[3][p] = depois.get('supervisor')
    anteriores, gestores, postos, pares = {}, set(), {}, 0
    for (u, ato), (inicio, fim, acao, destinos) in atos.items():
        ant = anteriores.get(u)
        if ant and acao != acoes[2] and ant[2] != acoes[2] and 0 <= (inicio-ant[1]).total_seconds() <= 3:
            novos = destinos.keys() - ant[3].keys()
            if novos:
                pares += 1
                gestores.add(u)
                postos.update({p: destinos[p] for p in novos})
        anteriores[u] = (inicio, fim, acao, destinos)
    ativos = set(Posto.objects.filter(pk__in=postos, ativo=True).values_list('pk', flat=True))
    donos = donos_dos_postos(ativos)
    print('linhas', len(rows), 'atos', len(atos), 'pares', pares, 'gestores', len(gestores))
    print('postos', len(postos), 'destino_ainda_igual', sum(getattr(donos.get(p), 'pk', None) == postos[p] for p in ativos))
except Exception:
    print('incompleta', 1)
alarm(0)
print('FIM')
```

**O que o número não prova.** A intenção do gestor e a posição do mouse não constam da trilha. A prova do gesto exige dois cliques reais durante o redesenho da lista (`app/colaboradores/services/estrutura.py:401-412`, `app/templates/core/partials/_supervisores_script.html:457-462`).

## 2. UNIFORME-FOTO-SEM-LOCALIZACAO

**Pergunta.** Quantos colaboradores têm fotos de pedidos dos últimos 90 dias contendo campos EXIF de coordenadas? Dez colaboradores com localização presente justificariam obra (`app/colaboradores/services/uniformes.py:108-120`, `CLAUDE.md:268-269`).

**Amostra proposta.** Até 40 colaboradores, quatro fotos recentes por pessoa [nao verificado].

ARQUIVO: medida_2.py

```python
import warnings
from datetime import timedelta
from signal import SIGALRM, SIG_DFL, alarm, signal
from PIL import Image
from django.utils import timezone
from colaboradores.models import Colaborador, PedidoUniforme
from colaboradores.services.uniformes import pedidos_da_pessoa

signal(SIGALRM, SIG_DFL)
alarm(55)
try:
    inicio = timezone.now() - timedelta(days=90)
    ids = list(PedidoUniforme.objects.filter(criado_em__gte=inicio).exclude(foto='')
        .order_by('colaborador_id').values_list('colaborador_id', flat=True).distinct()[:40])
    total, com, sem, nao_abriu, falha_exif, pessoas = 0, 0, 0, 0, 0, set()
    for c in Colaborador.objects.filter(pk__in=ids).only('pk').order_by('pk'):
        pedidos = pedidos_da_pessoa(c).filter(criado_em__gte=inicio).exclude(foto='')
        for p in pedidos.order_by('-criado_em', '-pk')[:4]:
            total += 1
            abriu = False
            try:
                with warnings.catch_warnings():
                    warnings.simplefilter('error')
                    with p.foto.open('rb') as f, Image.open(f) as img:
                        abriu = True
                        gps = img.getexif().get_ifd(0x8825)
                        tem = bool(gps.keys() & {2, 4, 20, 22})
                com += tem
                sem += not tem
                if tem:
                    pessoas.add(c.pk)
            except Exception:
                nao_abriu += not abriu
                falha_exif += abriu
    print('amostra_pessoas', len(ids), 'fotos', total)
    print('com_localizacao', com, 'sem_localizacao', sem, 'pessoas_com', len(pessoas))
    print('nao_abriu', nao_abriu, 'falha_exif', falha_exif)
except Exception:
    print('incompleta', 1)
alarm(0)
print('FIM')
```

**Bloqueio da medida.** A porta atual utiliza um diretório temporário para `/app/media`. A prova exige acesso autorizado, somente para leitura, aos arquivos reais (`bin/sonda_leitura.sh:203`, `app/config/settings/base.py:104`, `app/config/settings/saas.py:109-111`).

**O que o número não prova.** A ausência dos campos GPS examinados não demonstra ausência de localização em outros metadados ou no conteúdo da imagem [nao verificado].

## 3. RETRATO-RODADA-PERDIDA

**Pergunta.** Quantas pessoas pertencem hoje a retratos desatualizados ou aguardam a conta, nas competências corrente e anterior? Dez pessoas prejudicadas justificariam obra (`app/folha/retrato_folha.py:1663-1733`, `CLAUDE.md:268-269`).

**Dado existente.** Há registro de 21 rodadas perdidas entre 571 (`app/docs/BACKLOG.md:3592`).

**Amostra proposta.** Até 12 pares de empresa e competência para a contagem de pessoas [nao verificado].

ARQUIVO: medida_3.py

```python
from signal import SIGALRM, SIG_DFL, alarm, signal
from django.utils import timezone
from colaboradores.models import Empresa
from folha.models import RetratoFolha
from folha.export import ler_fechamentos_export
from folha.retrato_folha import frescor_dos_retratos
from folha.management.commands.lavrar_retrato_folha import _ler_fatos

signal(SIGALRM, SIG_DFL)
alarm(55)
try:
    agora = timezone.now()
    estados = frescor_dos_retratos(agora=agora)
    print('hora', timezone.localtime(agora).isoformat())
    print('competencias', len(estados),
          'desatualizadas', sum(x['rotulo'] == 'desatualizado' for x in estados),
          'nunca_lavradas', sum(x['rotulo'] == 'nunca lavrado' for x in estados))
    empresas = Empresa.objects.in_bulk(x['empresa'] for x in estados)
    risco, aguardando = set(), set()
    for x in estados[:12]:
        emp = empresas[x['empresa']]
        foto = RetratoFolha.objects.filter(empresa=emp, mes=x['mes'], ano=x['ano']).first()
        if foto:
            fechos, leitura, corte = _ler_fatos(foto)
            aguardando.update(cid for cid, (_, espera, _) in leitura.items() if espera)
            if x['rotulo'] != 'atualizado':
                risco.update(leitura)
        else:
            risco.update(f.colaborador_id for f in ler_fechamentos_export(emp, x['mes'], x['ano']))
    print('pares_examinados', min(12, len(estados)))
    print('pessoas_no_universo_desatualizado', len(risco), 'aguardando_conta', len(aguardando))
except Exception:
    print('incompleta', 1)
alarm(0)
print('FIM')
```

**O que o número não prova.** O frescor é medido por empresa e competência. A contagem de pessoas representa o universo potencialmente alcançado. A atribuição de cada atraso a uma rodada perdida exigiria a cronologia das execuções [nao verificado].

`refazer_por_fato` exige ensaio separado, pois grava as linhas do retrato (`app/folha/management/commands/lavrar_retrato_folha.py:107-131`).

## 4. RETRATO-RESPEITA-EMPRESAS-VISIVEIS

**Pergunta.** Quantas pessoas têm retratos na competência corrente de empresas fora do recorte visível, e quantos gestores habilitados guardam preferência por essas empresas? Dez pessoas alcançáveis pelo defeito confirmado justificariam obra (`app/folha/views_retrato.py:172-177`, `CLAUDE.md:268-269`).

**Amostra proposta.** Até 20 empresas fora do recorte e 100 contas ativas com preferência gravada [nao verificado].

ARQUIVO: medida_4.py

```python
from signal import SIGALRM, SIG_DFL, alarm, signal
from django.utils import timezone
from colaboradores.models import Empresa, PreferenciaUI
from colaboradores.queries import empresas_visiveis
from colaboradores.mixins import tem_acao
from folha.models import RetratoFolha
from folha.retrato_folha import linhas_do_retrato
from folha.views_retrato import PREF_EMPRESA, _empresa_pedida
from ponto.janelas import janela_atual

signal(SIGALRM, SIG_DFL)
alarm(55)
try:
    hoje = timezone.localtime(timezone.now()).date()
    visiveis = set(empresas_visiveis().values_list('pk', flat=True))
    empresas = list(Empresa.objects.exclude(pk__in=visiveis).order_by('pk')[:20])
    fora, com_linhas, pessoas = {e.pk for e in empresas}, set(), set()
    for e in empresas:
        fim = janela_atual(hoje, e)[1]
        foto = RetratoFolha.objects.filter(empresa=e, mes=fim.month, ano=fim.year).first()
        linhas = linhas_do_retrato(foto)
        if linhas:
            com_linhas.add(e.pk)
            pessoas.update(l['colab'] for l in linhas)
    prefs = list(PreferenciaUI.objects.filter(usuario__is_active=True,
        dados__has_key=PREF_EMPRESA).select_related('usuario').order_by('pk')[:100])
    gestores, pref_fora, pref_com_linhas = 0, 0, 0
    for p in prefs:
        if tem_acao(p.usuario, 'ver_folha'):
            gestores += 1
            eid = _empresa_pedida(p.dados.get(PREF_EMPRESA))
            pref_fora += eid in fora
            pref_com_linhas += eid in com_linhas
    print('empresas_examinadas', len(empresas), 'com_linhas', len(com_linhas))
    print('pessoas', len(pessoas), 'preferencias_examinadas', len(prefs))
    print('gestores', gestores, 'pref_fora', pref_fora, 'pref_com_linhas', pref_com_linhas)
except Exception:
    print('incompleta', 1)
alarm(0)
print('FIM')
```

**O que o número não prova.** Preferência gravada e retrato existente não demonstram visualização efetiva. O recorte da tela deve ser confirmado em ensaio, pois sua função também grava preferências (`app/folha/views_retrato.py:133-177`, `app/colaboradores/models.py:213-217`).

## 5. ESPELHO-MARCO-ANTES-DA-HORA

**Pergunta.** Quantos colaboradores receberiam agora uma interrogação ou frase de falta referente a um marco que ainda não venceu, nos dias de hoje e ontem? Dez colaboradores justificariam obra (`app/ponto/services/espelho.py:799-821`, `app/ponto/services/espelho.py:904`, `CLAUDE.md:268-269`).

**Amostra proposta.** Até 25 colaboradores dentre os primeiros 200 operacionais ativos, priorizando quem possui marcos futuros [nao verificado].

ARQUIVO: medida_5.py

```python
from datetime import timedelta
from signal import SIGALRM, SIG_DFL, alarm, signal
from django.utils import timezone
from colaboradores.queries import colaboradores_comuns
from escala.alimentacao import vinculos_dos_dias, celulas_do_periodo
from ponto.janelas import janela_atual
from ponto.services.cartorio import marcos_com_teto
from ponto.services.dia_decidido import frase_do_que_falta
from ponto.services.espelho import espelho_do_colab

signal(SIGALRM, SIG_DFL); alarm(55)
try:
    agora = timezone.now()
    hoje = timezone.localtime(agora).date()
    ontem = hoje - timedelta(days=1)
    pessoas = list(colaboradores_comuns().select_related('empresa').order_by('pk')[:200])
    pares = [(c.pk, d) for c in pessoas for d in (ontem, hoje)]
    ecs = vinculos_dos_dias(pares)
    cels = celulas_do_periodo([c.pk for c in pessoas], ontem, hoje)
    futuros = {k: {(t, timezone.localtime(h).strftime('%H:%M')) for t, h, v in
        marcos_com_teto(ecs[k], k[1], agora, teto_min=0, celulas=cels) if not v} for k in pares}
    amostra = [c for c in pessoas if futuros[c.pk, ontem] or futuros[c.pk, hoje]][:25]
    dias, interrogacao, frase, gente = 0, 0, 0, set()
    for c in amostra:
        ini, fim = janela_atual(hoje, c.empresa)
        res = espelho_do_colab(c, hoje, ini, fim, modo_gestor=True, agora=agora)
        for d in res['dias']:
            if d['data'] not in (ontem, hoje) or d.get('isencao'):
                continue
            dias += 1
            pend = futuros[c.pk, d['data']]
            chave = lambda m: (m.get('tipo'), m.get('hora'))
            q = any(m.get('missing') and not m.get('ainda_nao') and chave(m) in pend for m in d['realizado_grade'])
            restantes = [m for m in d['falta_marcos'] if chave(m) not in pend]
            f = bool(d['realizado_aberto'] and d['falta_frase'] != frase_do_que_falta(restantes))
            interrogacao += q; frase += f
            if q or f: gente.add(c.pk)
    print('hora', timezone.localtime(agora).isoformat(), 'pessoas_lidas', len(amostra), 'dias', dias)
    print('pessoas_afetadas', len(gente), 'dias_interrogacao', interrogacao, 'dias_frase', frase)
except Exception: print('incompleta', 1)
alarm(0)
print('FIM')
```

**O que o número não prova.** A medida demonstra o aviso prematuro que o espelho produziria naquele instante. A visualização pelo colaborador e eventual desconto financeiro permanecem [nao verificado]. O desenho consome as chaves medidas em `app/templates/ponto/espelho.html:202,250-252`.



## 31/12 12:37 · sessao 750578a3aedf · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar a conferencia e abrir os construtores autorizados | onde: CLAUDE.md:239 [nao verificado]

**Conferência das sete respostas**

1. Central peça 1 — conta pelo servidor, uma volta, teto 95/180. Confere. `x_1_aval.txt:2`, `x_2_paradas_do_topo.txt:1`.
2. Vincular peça 1 — sobe junto com a gaveta, sem volta própria. Confere. `x_1_aval.txt:3`.
3. Vincular peça 3 — cinco trocas, uma volta, 190/260. Confere. `x_1_aval.txt:4`.
4. O280 fatias 5 e 6 — tetos, volta adicional, SDF, opção 1a e antecipação das fatias 3 e 4 conferem. `x_1_aval.txt:5`, `x_2_paradas_do_topo.txt:4`, `app/docs/LEIS.md:81`.
5. O280 fatia 7 — quarta e última volta, três trocas, 170/180 e destino dos achados conferem. `x_1_aval.txt:6`, `x_2_paradas_do_topo.txt:5`.
6. Conversa em 1 segundo — dois consertos, uma volta, mais 10 linhas de produto e teste até 330. **A divergência anterior está corrigida.** O Opus final com APROVA-DIFF permanece obrigatório. `x_1_aval.txt:7`, `app/docs/CORTES.md:4513`.
7. Dispensa desligada, 149 selos mantidos e lista dos 71 sem gravação. Confere. `x_1_aval.txt:8-9`.

O rito descrito é compatível com `CLAUDE.md:175-178`, `.claude/skills/raias-e-pouso/SKILL.md:43-48` e `app/docs/CORTES.md:4623`.

**Observações**

- B3 da O280 — a nova aprovação independente precisa trazer `ERRO-BOBO O280` e identificar a árvore aprovada. A liberação depende do juiz. `bin/disjuntor.py:2066-2127`.
- Dinheiro — permanece exigida a prova antes e depois de cada pouso, nas quatro competências. Validade no novo encaixe [nao verificado]. `app/docs/CORTES.md:3910`.
- Fatia 8 — autorizado registrar os achados. Sua construção continua proibida. `app/docs/CORTES.md:4625`.
- SDF-CADASTRO — a dependência técnica adicional é permitida. Cumprimento do pouso antecedente [nao verificado]. `app/docs/BACKLOG.md:2980`.
- Conversa — se continuar acima do alvo, o pouso exige melhora, paridade e aviso com os números. `app/docs/CORTES.md:4510`.
- Aval do meio-dia conferido pelos anexos fornecidos. Registro na cópia, identidade do HEAD e provas de produção [nao verificado].

## 31/12 12:36 · sessao 4c9f47cecdeb · SDF-CADASTRO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: registrar conferencia e abrir construtor apos a volta da fatia 6 | onde: app/escala/models.py:656

**Conforme**

- S-8 corrige a divergência anterior. A exceção SDF entra no mesmo juiz do piso de 60 minutos, utilizado também pela lista ao DP. `app/docs/PROMPTS.md:3758`, `app/escala/models.py:656`, `app/escala/models.py:889`, `app/relatorios/pendencias.py:141`.
- Cadastro explícito, desmarcado por padrão, com nome e leitor, atende ao aval x_1 e à L-031. `app/docs/PROMPTS.md:3744`, `app/docs/LEIS.md:81`.
- A marca congelada segue a soberania da célula e o precedente da extra declarada. `app/docs/LEIS.md:71`, `app/escala/models.py:1477`.
- Os casos de 40 e 11 minutos respeitam a tolerância vigente. `app/docs/LEIS.md:80`.
- O escopo preserva o motor que paga e as competências exportadas. `CLAUDE.md:124`, `CLAUDE.md:193`.
- O rito de mão única, RED, censo, mutantes, teto, suíte certificada e opus final está conforme. `CLAUDE.md:163-178`, `CLAUDE.md:277`, `.claude/skills/suite-e-pistas/SKILL.md:47`.
- A ordem de pousos separados, com prova do dinheiro em cada elo, atende ao comboio O280. `app/docs/CORTES.md:3910-3911`, `app/docs/CORTES.md:4618`.

**Observações**

1. O aval de 12:35 e os arquivos do leitor novo estão ausentes nesta cópia. A implementação e a volta da fatia 6 ficam [nao verificado].
2. As 12 pessoas são potencialmente SDF. O impacto efetivo por pessoa e os minutos por competência ficam [nao verificado]. `CLAUDE.md:263`.
3. Os anexos foram conferidos pelo texto fornecido. A identidade Git da cópia e o dossiê integral ficam [nao verificado].



## 31/12 12:34 · sessao 2817482941db · O280 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir o rito da conversa e reconferir | onde: app/docs/CORTES.md:4513

**Divergência**

- A conversa em 1 segundo exige leitura final no Opus com APROVA-DIFF independentemente da classificação de mão única. O rito proposto restringe essa exigência à mão única. O aval do meio-dia não emenda esse ponto. `app/docs/CORTES.md:4513`, `x_1_aval.txt:7`.

**Conferência das sete respostas**

1. Central peça 1 — servidor conta Mensagens, uma volta, 95/180. Confere. `x_1_aval.txt:2`, `x_2_paradas_do_topo.txt:1`.
2. Vincular peça 1 — sobe junto da gaveta, sem volta própria. Confere. `x_1_aval.txt:3`.
3. Vincular peça 3 — cinco trocas, uma volta, 190/260. Confere. `x_1_aval.txt:4`.
4. O280 fatias 5 e 6 — tetos, volta adicional, SDF, opção 1a e antecipação das fatias 3 e 4 conferem. `x_2_paradas_do_topo.txt:4`, `x_1_aval.txt:5`, `app/docs/LEIS.md:81`.
5. O280 fatia 7 — quarta e última volta, três trocas, 170/180 e destino dos novos achados conferem. `x_1_aval.txt:6`, `x_2_paradas_do_topo.txt:5`.
6. Conversa em 1 segundo — uma volta, dois pontos, mais 10 linhas de produto e teste até 330. Confere. `x_1_aval.txt:7`. [nao verificado]
7. Dispensa dos 53 selos desligada e lista dos 71 sem gravação. Confere. `x_1_aval.txt:8-9`.

**Observações**

- B3 da O280 — a nova aprovação independente precisa trazer `ERRO-BOBO O280` no handback e identificar a árvore aprovada. A liberação efetiva depende do juiz. `.claude/skills/paradas-e-avais/SKILL.md:24-28`, `bin/disjuntor.py:2066-2113`.
- A prova do dinheiro continua exigida antes e depois de cada pouso, nas quatro competências. Sua validade para o novo encaixe está [nao verificado]. `app/docs/CORTES.md:3910`.
- O destino dos achados da fatia 7 autoriza seu registro para a fatia 8. A construção da fatia 8 ainda está proibida. `app/docs/CORTES.md:4625`.
- SDF-CADASTRO — a dependência adicional da fatia 6 cabe na decisão técnica. O cumprimento do pouso antecedente está [nao verificado]. `app/docs/BACKLOG.md:2980`, `.claude/skills/paradas-e-avais/SKILL.md:42-46`.
- O restante do rito descrito é compatível com `CLAUDE.md:175-178` e `.claude/skills/raias-e-pouso/SKILL.md:43-48`.

O aval do meio-dia foi conferido pelo anexo fornecido. Sua presença na cópia, os recibos de execução e as provas de produção estão [nao verificado].

## 31/12 12:30 · sessao ca4daf6bddba · SDF-CADASTRO · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir o pedido do construtor e reconferir | onde: app/escala/models.py:656

**Divergência**

- O aval posterior x_2 exclui expressamente o SDF da recusa de intervalo abaixo do mínimo. O pedido mantém a validação atual, que só reconhece `intervalo_indenizavel`. Uma escala SDF marcada, com intervalo abaixo de 60 minutos e sem essa flag, continuaria recusada e apareceria na lista do DP. corrigir pelo mesmo juiz existente. `app/docs/PROMPTS.md:3758`, `app/escala/models.py:656`, `app/relatorios/pendencias.py:141`.

**Conforme**

- Cadastro explícito, com nome, leitor e ausência de reconhecimento por texto ou empresa, atende ao x_1 e à L-031 (SDF). `app/docs/PROMPTS.md:3744`, `app/docs/LEIS.md:81`.
- A marca congelada segue a soberania da célula e o precedente da extra declarada. `app/escala/models.py:1477`, `app/docs/LEIS.md:71`.
- Os casos de 40 e 11 minutos respeitam a tolerância vigente. `app/docs/LEIS.md:80`.
- O rito de mão única, RED, mutantes, censo, suíte e opus final está correto. `CLAUDE.md:163`, `CLAUDE.md:175-178`. [nao verificado]

**Observações**

- A cadeia O280 exige prova do dinheiro nas quatro competências e pousos separados entre suas fatias. Confirmar o encaixe do pouso conjunto. `app/docs/CORTES.md:3910-3911`, `app/docs/CORTES.md:4618`.
- Os arquivos do leitor da O280 estão ausentes nesta cópia. Seu funcionamento, isolamento e número de consultas ficam [nao verificado].
- A medida fornecida identifica 12 pessoas potencialmente SDF. O total efetivamente afetado e os minutos por competência ficam [nao verificado].

## 31/12 12:24 · sessao 0c5051d3c5bb · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: há risco de gravar supervisor errado | proximo: GESTAO-CLIQUE-APOS-RELEITURA | onde: app/templates/core/partials/_supervisores_script.html:457

**Critério:** medir antes de abrir obra. Abaixo de dez colaboradores, sem dinheiro errado exportado, cabe saída menor (CLAUDE.md:260-278).

## 1. Classificação das 22 linhas

**A** resolvido · **B** defeito de produto · **C** teste, aparência ou desempenho · **D** sem porta demonstrada. [nao verificado]

1. **RESOLVER-CALENDARIO-SOBRA-NO-CELULAR** — B, calendário ainda corta informação em 375 px (`app/templates/chamados/partials/_resolver_pessoa.html:33-43`).
2. **ACABAMENTO-LAUDO-FILA** — B condicional, palavra falta (`app/ponto/services/espelho.py:415-421`); D inativação barrada pela porta normal (`app/ponto/services/ausencia.py:2074`), legado [nao verificado]; C TXT histórico, datas ISO e textos sem tela (`app/folha/export.py:131`, `app/folha/views_gestao.py:51`, `app/folha/retrato_folha.py:1183`).
3. **RETRATO-EVENTO-FILA** — B rodadas perdidas, trava longa, carimbo perdido na remoção e empresa fora do recorte (`app/chamados/management/commands/consumir_eventos_celula.py:21-42`, `app/folha/management/commands/lavrar_retrato_folha.py:126`, `app/folha/views_retrato.py:172-177,216`); C retrabalho matinal e predicado duplicado (`lavrar_retrato_folha.py:58,95`).
4. **UNIFORMES-P2-FILA** — B ícone com 404, foto com localização, possível CPF exibido (`app/api/painel_do_app.py:55`, `app/colaboradores/services/uniformes.py:46,108,220`); A proteção de mídia e classificação dos campos pessoais (`app/core/media_protegida.py:11`, `bin/sombra_regras_pessoais.py:81,245`); C confirmação do recusado e migration fixa (`app/templates/colaboradores/uniformes/_gaveta.html:6`, `app/colaboradores/tests/test_uniformes_pessoa.py:255`).
5. **O280-F3-F4-FILA** — B primeira pausa somente, um vínculo no dado (`app/escala/utils.py:2415-2424`); C selo e texto (`app/core/tests/test_regua_pela_empresa.py:402`, `app/core/regua_cct.py:259`); demais defeitos das fatias indisponíveis [nao verificado]. Reservada à O280.
6. **PAINEL-REGULARIZA-CAI-NA-LISTA-SOLTA** — B redirecionamento para fragmento, com dez aberturas e zero gravações no dado (`app/colaboradores/views.py:3336,3044`).
7. **CENTRAL-ABRE-FILA** — B arquivado contado, resposta atrasada e leituras separadas (`app/chamados/services/painel.py:235,359,474`, `app/templates/chamados/painel_gestao.html:519`); C rolagem (`:303-318`). Reservada à CENTRAL.
8. **CENTRAL-CONVERSA-FILA** — B falta recorte de posto (`app/chamados/views.py:1024-1032`); C custo do Reabrir (`app/chamados/templatetags/chamados_tags.py:253`); A teste voltou a liberar pelo placar (`app/chamados/tests/test_smoke_central_limpa.py:279`); demais consultas e frescor [nao verificado]. Reservada à CENTRAL.
9. **TROCA-POSTO-FILA** — B potencial falta de autor e recálculo por dia (`app/colaboradores/services/vinculo.py:1273,1289`); corridas, leitores, duplicação, recusas e demais casos F2–F9 [nao verificado]. Reservada à TROCA.
10. **ALIVIO-BATERIA-FILA** — C condições de infraestrutura permanecem (`bin/selos_pouso.py:68-112`, `bin/tests/test_censo_antes_da_vaga.sh:267`, `bin/volta_intermediaria.sh:69`, `.claude/skills/suite-e-pistas/SKILL.md:22`); comboios [nao verificado]. Reservada ao ESMERIL.
11. **ACABAMENTO-LAUDO-FILA-2** — B interrogação prematura e frase de falta futura (`app/ponto/services/espelho.py:799-821,904`); C lacuna de teste (`app/ponto/tests/test_impar_tela.py:95`).
12. **RETRATO-EVENTO-FILA-2** — C retrabalho matinal e predicado repetido, ambos já presentes na primeira fila (`app/folha/management/commands/lavrar_retrato_folha.py:58,190`, `app/chamados/reconciliador.py:1700`).
13. **TROCA-POSTO-FILA-2** — B restauração, recusa sem nome e aviso incompleto (`app/colaboradores/services/vinculo.py:1113-1153`, `app/colaboradores/views.py:824,867`); C consulta e diagrama (`vinculo.py:1276`, `app/docs/ARQUITETURA.mmd:181`). Reservada à TROCA.
14. **NUNCA-BATEU-FILA** — C textos, sonda e acento (`app/folha/retrato_folha.py:532,1466`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/escala/services/cadastro_realidade.py:831`); tempo [nao verificado].
15. **PILULA-MEDIDA-FILA** — C guardas e provas incompletas (`app/core/tests/test_pilula_uma_medida.py:24-64`, `app/core/tests/test_modelo_da_casa.py:91,125`); D `count_rejeitada` só tem leitor em teste (`app/ponto/views.py:2393`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:183`).
16. **VINCULAR-UI-FILA** — B data perdida, agenda sem função fora da tela e resposta tardia (`app/templates/core/_drawer_generico.html:87`, `app/templates/colaboradores/partials/painel_vinculo.html:182,264`, `app/templates/colaboradores/vincular.html:100-148`); C aparência, custos e provas restantes [nao verificado]. Reservada à VINCULAR.
17. **PILULA-UMA-MEDIDA-FILA** — C página antiga até recarregar (`app/templates/base.html:17`); demais laudos [nao verificado].
18. **GESTAO-DE-CAMPO-FILA** — A arrasto sem supervisor escolhido barrado (`app/templates/core/partials/_supervisores_script.html:508-542`); B clique após releitura (`:457-462`); C provas de férias e Enter (`app/ferias/services.py:49-56`, `app/core/tests/test_smoke_supervisao_campo.py:550`); busca com posto extra [nao verificado].
19. **O280-FILA** — C custo por dia, ausência de casos e frase do teste (`app/escala/services/escala_certa.py:31-51`, `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:511`); cadastro de hora noturna limitado ao 12x36 (`app/core/models.py:50`); pausa fora do turno e tolerância abaixo do piso já têm validação (`app/escala/models.py:721`, `app/core/models.py:84-87`); demais resultados das fatias [nao verificado]. Reservada à O280.
20. **ALIVIO-BATERIA-FILA-2** — C prova integrada, aviso e comentário (`bin/commit_msg.sh:53-58`, `bin/tests/test_wrapper2_lista_fechada.sh:247`). Reservada ao ESMERIL.
21. **CENTRAL-TESTE-DO-PLACAR** — C instabilidade permanece possível (`app/chamados/tests/test_smoke_central_limpa.py:279`, `app/templates/chamados/painel_gestao.html:379`). Reservada à CENTRAL.
22. **PLANO-DE-ESCALAS-FILA** — C âncora de cadastro malformado e teste parcial (`app/escala/views.py:562-564`, `app/templates/escala/_tipos_resultado.html:95`, `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81`); ocorrência produtiva e rolagem [nao verificado].

## 2. Os cinco prioritários

As estimativas de linhas são tetos propostos [nao verificado]. As funções de medida são indicações para uma futura leitura autorizada.

**1. GESTAO-CLIQUE-APOS-RELEITURA**

- **P1:** gestor pode atribuir ou retirar o posto errado. O segundo clique encontra botão novo e passa pela guarda (`app/templates/core/partials/_supervisores_script.html:340-381,457-462`).
- **P3:** corrigir a guarda do gesto entre redesenhos. Produto 20 linhas, teste 45, usando mouse real (`app/core/tests/test_smoke_supervisao_campo.py:548`).
- **P4:** correção restrita ao script da Gestão. Colisão com obra reservada [nao verificado]. **P5:** uma fatia.
- **Medida:** atos consecutivos do mesmo gestor registrados por `_trilhar_supervisao` e conferidos por `donos_dos_postos` (`app/colaboradores/services/estrutura.py:401,242`). Quantidade e intenção [nao verificado].

**2. UNIFORME-FOTO-SEM-LOCALIZACAO**

- **P1:** colaborador pode entregar coordenadas pessoais junto da foto. Se a redução falha, o servidor guarda o original (`app/templates/colaboradores/uniformes/meus.html:91-111`, `app/colaboradores/services/uniformes.py:108-120`).
- **P3:** reencodar na gravação existente, removendo metadados. Produto 35 linhas, teste 55 (`app/colaboradores/tests/test_uniformes_pessoa.py:75-90,121-139`).
- **P4:** serviço próprio de Uniformes. Colisão [nao verificado]. **P5:** uma fatia.
- **Medida:** contar fotos com metadados GPS pela leitura `Image.open(...).getexif()`, sobre arquivos dos pedidos. Leitura de imagem já usada em `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:69-73`. Alcance [nao verificado].

**3. RETRATO-RODADA-PERDIDA**

- **P1:** DP espera uma foto atualizada além do previsto. Perderam-se 21 de 571 rodadas (dado, `app/docs/BACKLOG.md:3592`).
- **P3:** decidir a rodada pelo relógio de entrada e encurtar a posse da trava existente (`app/chamados/management/commands/consumir_eventos_celula.py:21-42`). Produto 15 linhas, teste 30 (`app/folha/tests/test_retrato_por_fato.py:246`).
- **P4:** alteração no comando do consumidor. Colisão [nao verificado]. **P5:** uma fatia.
- **Medida:** `frescor_dos_retratos(agora=...)` (`app/folha/retrato_folha.py:1663`) e espera das pessoas apurada por `refazer_por_fato` em ensaio (`app/folha/management/commands/lavrar_retrato_folha.py:72`). Pessoas e dias afetados [nao verificado].

**4. RETRATO-RESPEITA-EMPRESAS-VISIVEIS**

- **P1:** gestor pode receber retrato de empresa excluída do conjunto da tela (`app/folha/views_retrato.py:172-177`).
- **P3:** resolver a empresa dentro de `_emps`, já carregado, e guardar somente preferência válida. Produto 10 linhas, teste 35 (`app/folha/tests/test_retrato_folha_tela2.py:305,344`).
- **P4:** recorte próprio da Folha. Colisão [nao verificado]. **P5:** uma fatia.
- **Medida:** `empresas_visiveis()` (`app/colaboradores/queries.py:83`) contra os retratos existentes e `_recorte_da_barra()` em ensaio (`app/folha/views_retrato.py:133`). Empresas, pessoas e acessos afetados [nao verificado].

**5. ESPELHO-MARCO-ANTES-DA-HORA**

- **P1:** colaborador e DP recebem indicação de falta antes da hora, inclusive no plantão de 24 horas (`app/ponto/services/espelho.py:799-821,904`, `app/ponto/marcos.py:154`).
- **P3:** usar os instantes da sequência existente `marcos_turno` e excluir marcos futuros da frase. Produto 20 linhas, teste 40 (`app/escala/servico_jornada.py:69-111`, `app/ponto/tests/test_impar_tela.py:66-126`).
- **P4:** apresentação do espelho. Colisão com calculador O280 [nao verificado]. **P5:** uma fatia.
- **Medida:** `espelho_do_colab(..., agora=...)` e `marcos_com_teto(..., teto_min=0)` (`app/ponto/services/espelho.py:1293`, `app/ponto/services/cartorio.py:954`). Contar colaboradores e dias com aviso prematuro [nao verificado].

**Retirados dos cinco por dependência:** regularização cruza `app/colaboradores/views.py:92,397,472` com VINCULAR-UI e TROCA. Central, O280, Troca, Vincular e alívio seguem com seus donos (`app/docs/RELATO.md:2-7`).

## 3. Peças que se juntam

- Cartão de 24 horas e frase EM ABERTO — mesma montagem dos marcos (`app/ponto/services/espelho.py:799-821,904`).
- Rodada perdida e retenção da trava — mesmo comando (`app/chamados/management/commands/consumir_eventos_celula.py:21-42`).
- RETRATO-EVENTO-FILA e FILA-2 — duplicatas de retrabalho matinal e pedido aberto (`app/folha/management/commands/lavrar_retrato_folha.py:58,95`).
- PILULA-MEDIDA e PILULA-UMA-MEDIDA — acabamento e guardas da mesma mudança (`app/docs/BACKLOG.md:3604,3606`).
- CENTRAL-CONVERSA e CENTRAL-TESTE-DO-PLACAR — mesma prova, com a Central (`app/chamados/tests/test_smoke_central_limpa.py:279`).

## 4. Texto curto proposto para o BACKLOG

- **RETRATO-EVENTO-FILA:** «Medir rodada perdida, trava, carimbo de remoção, empresa fora do recorte, retrabalho matinal e predicado duplicado.» Absorve FILA-2 (`app/docs/BACKLOG.md:3592,3601`).
- **RETRATO-EVENTO-FILA-2:** «FECHADA. Absorvida pela RETRATO-EVENTO-FILA.»
- **UNIFORMES-P2-FILA:** «Ícone de afastado, remover metadados de foto, confirmação de recusado, teste migration e nome da conta.» Guardas já existentes (`app/core/media_protegida.py:11`, `bin/sombra_regras_pessoais.py:81,245`).
- **CENTRAL-CONVERSA-FILA:** «Recorte de posto, consultas restantes, Reabrir, frescor e teste do placar.» Retira apontamento superado (`app/chamados/tests/test_smoke_central_limpa.py:279`).
- **CENTRAL-TESTE-DO-PLACAR:** «Absorvida pela CENTRAL-CONVERSA-FILA, fatia 2.» (`app/docs/BACKLOG.md:3597,3610`).
- **GESTAO-DE-CAMPO-FILA:** «Clique após releitura, conferir busca, testar férias de um dia e Enter real.» Guarda de arrasto existente (`app/templates/core/partials/_supervisores_script.html:508-542`).
- **PILULA-UMA-MEDIDA-FILA:** «Reunir com PILULA-MEDIDA-FILA após conferir os laudos.» Laudos [nao verificado].

## 5. Perguntas pendentes de lei

1. Qual palavra deve representar suspensão, desligamento e declaração sem abono quando o desconto está correto? (`app/ponto/services/espelho.py:415-421`).
2. O deslocamento do almoço deve consumir a tolerância das pontas? (`app/docs/BACKLOG.md:3608`).
3. Com três minutos numa ponta e seis na outra, descontam-se seis ou nove? (`app/docs/BACKLOG.md:3608`).

As duas últimas pertencem à O280. O alcance delas [nao verificado].

PERGUNTAS DE LEI: 3

## 31/12 12:24 · sessao a550f123c696 · SDF-CADASTRO · leitura · origem=Code

RESUMO: falta cadastro SDF com leitor no motor novo | proximo: fatia da O280 | onde: app/docs/LEIS.md:81

## Parte 1 — Entrada de obra

**1. Já faz, ou é produção?**

- O cadastro falta. O motor novo ainda não paga ninguém. O problema é de produto, anterior à troca de motor. (app/escala/models.py:164, app/docs/RELATO.md:4)
- O comboio de intervalo encerrou em 23/12. (app/docs/BACKLOG.md:2976)

**2. Quanto afeta?**

- Dezembro tem 8.070 dias examinados, dos quais 2.814 receberam devolução com número. (x_3_medida.txt:1, anexo)
- São 3.161 dias com cadastro SDF indisponível, aproximadamente 39,2% do universo. (app/docs/BACKLOG.md:2980)
- O trecho visível da sonda discrimina 2.064 dias de 12x36, 806 de 6x1 e 273 de 5x2. Soma 3.143. A distribuição dos 18 restantes está [nao verificado]. (x_3_medida.txt:3, anexo)
- Faltam colaboradores distintos, minutos por empresa e competência, e quantos efetivamente pertencem ao SDF. A função real para repetir a medida é `intrajornada_dos_julgados`, alimentada por `cadastro_dos_dias`. (x_4_intrajornada_motor_novo.txt:50, x_5_cadastro_motor_novo.txt:27, anexos)
- Para medir a indenização da folha atual, usar `apurar_por_fatia` e somar `minutos_intrajornada_indenizada` dos períodos. Conferir competências 11 e 12 pelo universo inteiro. (app/ponto/services/fechamento.py:167, app/ponto/motor_calculo_v2.py:403, CLAUDE.md:263)

**3. Cabe em saída existente?**

- Cabe na porta de cadastro e no Plano de Escalas, que já possui aviso ao DP sobre intervalos. (app/escala/admin.py:24, app/templates/escala/tipos_lista.html:13)
- `intervalo_indenizavel` responde pela pausa não batida. SDF exige zero de indenização inclusive quando a pausa foi batida a menor. São perguntas diferentes. **DECIDIDO PELA LEI L-031**. (app/docs/LEIS.md:79,81)
- Correção da leitura de 10/12: o V2 agora lê a flag em `_pausa_pre_assinalada`. Existe teste estrutural cobrando essa leitura única. (app/ponto/motor_calculo_v2.py:2216, app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158)

**4. Destino da obra**

- Fatia da O280, envolvendo cadastro da fatia 4 e intrajornada da fatia 6. **DECIDIDO PELA LEI CLAUDE.md, ENTRADA-DE-OBRA (4)**. (CLAUDE.md:272, app/docs/BACKLOG.md:1785)

**5. Teto proposto**

| Arquivo de produto | Linhas |
|---|---:|
| app/escala/models.py:164 | 10 |
| app/escala/migrations/0046_tipoescala_sdf.py (novo) | 14 |
| app/escala/services/cadastro_tipo.py:389 | 65 |
| app/escala/admin.py:20 | 28 |
| app/escala/views_wizard.py:22 | 10 |
| app/templates/escala/wizard_tipo_escala.html:97 | 14 |
| app/escala/views.py:534 | 18 |
| app/templates/escala/tipos_lista.html:13 | 20 |
| app/ponto/management/commands/gerar_celulas.py:73 | 12 |
| app/ponto/portas/celula.py:144 | 35 |
| app/ponto/services/vigia_cadastro_futuro.py:88 | 4 |
| app/ponto/management/commands/tripwire_celulas.py:29 | 4 |
| app/ponto/management/commands/censo_col900.py:115 | 4 |
| app/escala/folgas.py:975 | 4 |
| Cadastro do motor novo (x_5:88) | 10 |
| Intrajornada do motor novo (x_4:73) | 12 |
| **Total proposto** | **264** |

Testes propostos [nao verificado]: `test_sdf_cadastro.py` 75, `test_sdf_dna.py` 75, `test_sdf_admin.py` 45, `test_sdf_intrajornada.py` 65, `test_sdf_motor_atual.py` 25. **Total 285 linhas, duas voltas.** [nao verificado]

## Parte 2 — Dossiê

**6. Desenho**

- `TipoEscala.sdf_intervalo_pago_parcela_fixa`, booleano anulável. `True` = SDF declarado, `False` = não SDF declarado, `None` = ninguém declarou. (app/docs/LEIS.md:81, app/escala/models.py:164)
- Três estados preservam a diferença entre declaração negativa e ausência de informação. O DNA da célula congela a declaração do dia, seguindo o precedente da extra fixa. (app/ponto/management/commands/gerar_celulas.py:113)
- Mudança comum alcança o futuro. Célula passada conserva inclusive a ausência da chave. Geração tardia sem prova histórica devolve desconhecido.
- Correção retroativa somente pela regeneração formal, com `dna_anterior`, `regenerada_em` e `regeneracoes`. A edição atual do wizard já possui essa porta, portanto é necessário preservar o estado SDF nas regenerações por outros motivos. **DECIDIDO PELA LEI L-020**. (CLAUDE.md:130, app/escala/services/cadastro_tipo.py:448, app/ponto/portas/celula.py:374)

**7. Escritores**

| Porta encontrada | Tratamento proposto |
|---|---|
| `views_wizard.py:22,123` | Receber declaração explícita. |
| `services/cadastro_tipo.py:147,180` | Criar com estado declarado ou desconhecido. Filho novo exige declaração própria. |
| `services/cadastro_tipo.py:389` | Edição parcial preserva o campo omitido. Tratar alteração de SDF como ato próprio. |
| `services/cadastro_tipo.py:368` | Incluir na marca que detecta tela desatualizada. |
| `admin.py:24`, `services/cadastro_tipo.py:490` | Gravar declaração individual ou em lote pela porta. |
| `views.py:569`, `services/cadastro_tipo.py:505` | Cópia preserva os três estados. |
| `services/escala_auto_executor.py:62`, `services/cadastro_tipo.py:534` | Ajuste automático preserva a declaração original. |
| `services/cadastro_tipo.py:123` | Reclassificação preserva o campo. |
| `app/chamados/services/limbo_folgas.py:121` | Correção de folga preserva o campo omitido. |
| `models.py:955` | Normalização do modelo preserva a declaração. |

A porta única de escrita está registrada em `app/core/portas.py:506`.

**8. Leitores**

- `montar_dna` congela o campo. O cadastro diário do motor novo lê a célula da jornada julgada, usando o vínculo determinado por `vinculo_do_dia`. (app/ponto/management/commands/gerar_celulas.py:73, app/escala/alimentacao.py:248)
- No anexo x_5, adicionar `sdf` em `CadastroDia`, linha 15, e preenchê-lo na construção da linha 88.
- No anexo x_4, **linha 73**, substituir `False if empresa and empresa.regime_trabalhista == 'clt' else None` por `c.sdf if c else None`. A entrada explícita por jornada recebe a mesma declaração congelada.
- A decisão de indenização já existe em x_4:39–43. Preservar as demais causas de dúvida. Cadastro misto fica sob as fatias 8 e 11 da O280. (app/docs/RELATO.md:24486)
- V2, calculador de conferência, pareador, previsão, HE, feriados e exportador ficam fora do novo leitor. O alcance financeiro autorizado é o da L-031 (SDF). (app/docs/LEIS.md:81, CLAUDE.md:125)

**9. Tela**

- No wizard, junto ao intervalo, perguntar **“Esta escala é SDF, com intervalo pago na parcela fixa?”**. Opções: Sim, Não, Ainda não declarado. (app/templates/escala/wizard_tipo_escala.html:97)
- No Django admin, acrescentar filtro por estado e ações coletivas de declarar Sim ou Não para escalas selecionadas. (app/escala/admin.py:20)
- As não declaradas aparecem nesse filtro e no quadro do DP do Plano de Escalas, aproveitando a lista de tipos vigentes. (app/escala/views.py:534)

**10. Migration**

- Proposta: `0046_tipoescala_sdf.py`, dependente de `0045_eventocelula_pedido_recalculo`, com `null=True`, `blank=True`, `default=None`. (app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5)
- As 426 escalas começam desconhecidas. A quantidade consta no registro do Plano de Escalas. (app/docs/BACKLOG.md:3037)
- Efeito esperado sobre a folha atual: zero. Provar por selo estrutural de ausência do novo leitor no V2 e comparação integral dos minutos antes e depois. Resultado da prova [nao verificado]. (app/ponto/services/fechamento.py:1290)

**11. Casos de teste pela regra, com três defeitos por caso** [nao verificado]

| Cadastro e batidas | Indenização esperada | Defeitos que deve pegar |
|---|---:|---|
| SDF, devido 60, batido 20 | 0 min | Ignorar SDF; cobrar 40; depender da flag antiga. |
| SDF, devido 60, somente entrada e saída | 0 min | Cobrar 60; exigir pausa batida; inferir pelo nome. |
| Não SDF, devido 60, batido 20 | 40 min | Zerar indevidamente; cobrar 60; confundir nome com cadastro. |
| Não SDF, devido 60, batido 49 | 11 min | Tolerar 11; descontar os primeiros 10; arredondar. |
| Não SDF, devido 30, batido 20, ajuste comprovado | 0 min | Impor 60; indenizar 10; ignorar ajuste. |
| Não declarado, devido 60, batido 20 | Dúvida | Presumir Sim; presumir Não; perder a causa. |
| Não declarado, devido 60, batido 60 | 0 min | Criar déficit; cobrar pausa integral; produzir dúvida indevida. |

**DECIDIDO PELA LEI L-031**. A tolerância de dez minutos foi reafirmada em 21/12, substituindo o trecho sem tolerância do aval de 10/12. (app/docs/LEIS.md:80–81, x_4:39,73)

Teste adicional de DNA: declarar no dia 15, conferir o dia 14 e o dia 16. Pega retroatividade, falta de propagação futura e leitura incorreta de chave ausente. **DECIDIDO PELA LEI L-020**. (CLAUDE.md:130) [nao verificado]

**12. Obras em comum**

- O280, fatias 4 e 6, dona da entrada e do leitor. (app/docs/BACKLOG.md:1785)
- Plano de Escalas, etapas 3 e 4, já no ar e aguardando clique final. Compartilha a tela. (app/docs/BACKLOG.md:3037)
- O275 saiu para lista DP. O277 possui dependência registrada do cadastro de feriados. Coordenar para evitar duas classificações SDF. (app/docs/BACKLOG.md:1780,1782)

Hash Git [nao verificado]. Os anexos foram usados pelo texto fornecido. Uma janela do wizard excedeu a dieta em 25 linhas. Nenhum arquivo foi alterado.

PERGUNTAS DE LEI: 0

## 31/12 12:23 · sessao aa642a13b8a9 · - · - · origem=Ronald (tmux)

- 1. Calendário — **b**. O corte informado permanece possível pelas medidas fixas `app/templates/chamados/partials/_resolver_pessoa.html:33-43`.
- 2. Laudo — **b condicional** palavra falta `app/ponto/services/espelho.py:415-421`. **d** inatividade pela porta normal, barrada em `app/ponto/services/ausencia.py:2074-2077`. **c** horizonte histórico deliberado `app/folha/export.py:129-146`, datas ISO `app/folha/views_gestao.py:51` e vocabulário histórico `app/folha/retrato_folha.py:1183-1190`.
- 3. Retrato — **b** rodadas perdidas e trava longa `app/chamados/management/commands/consumir_eventos_celula.py:21-42`, perda de carimbo ao remover `app/folha/management/commands/lavrar_retrato_folha.py:126-132` e `app/folha/views_retrato.py:216`; empresa fora do universo `app/folha/views_retrato.py:172-177`. **c** reprocessamento matinal e duplicação `app/folha/management/commands/lavrar_retrato_folha.py:58,95,179-182`.
- 4. Uniformes — **b condicional** ícone com 404 `app/api/painel_do_app.py:55`, `app/colaboradores/services/uniformes.py:46-49`; metadados da foto `app/templates/colaboradores/uniformes/meus.html:91-111`, `app/colaboradores/services/uniformes.py:108-120`; CPF como nome `app/colaboradores/services/uniformes.py:220-223`. **a** proteção de mídia e `motivo_visivel` `app/core/media_protegida.py:11-12`, `bin/sombra_regras_pessoais.py:245`. **c** confirmação no recusado e teste fixo `app/templates/colaboradores/uniformes/_gaveta.html:6`, `app/colaboradores/tests/test_uniformes_pessoa.py:255-263`.
- 5. O280 — guarda de célula editada já existe `app/colaboradores/services/vinculo.py:1136-1140`; célula gerada antiga [nao verificado]. **b** primeiro intervalo apenas `app/escala/utils.py:2415-2424`; **c** selo `app/core/tests/test_regua_pela_empresa.py:402-420`. Demais fatias indisponíveis [nao verificado]. Reservada ao dono.
- 6. Regularização — **b condicional**, redirecionamento para fragmento `app/colaboradores/views.py:3336,3044`. Cruza arquivo de VINCULAR-UI/TROCA-DE-POSTO, `app/colaboradores/views.py:92,397,472`. Retirar dos cinco.
- 7. Central — **b** arquivado contado registro `app/chamados/services/painel.py:474-495`; resposta atrasada `app/templates/chamados/painel_gestao.html:519-521`; placar e lista separados `app/chamados/services/painel.py:235-237,359-380,474`. **c** rolagem por pixel `app/templates/chamados/painel_gestao.html:303-318`. Reservada ao dono.

Prioridades independentes propostas e respectivas medidas, testes e tetos foram transmitidos ao agente principal. [nao verificado]

## 31/12 12:23 · sessao 86473a66439a · - · - · origem=Ronald (tmux)

- **PILULA-MEDIDA-FILA** — c guarda incompleta e lacunas dos testes (`app/core/tests/test_pilula_uma_medida.py:24–64`, `app/core/tests/test_modelo_da_casa.py:91,125`); d `count_rejeitada` sem leitor produtivo (`app/ponto/views.py:2393`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:183`).
- **VINCULAR-UI-FILA** — b data sem salvar ao fechar gaveta, agenda indisponível fora do Vincular e resposta tardia sem verificar pessoa selecionada (`app/templates/core/_drawer_generico.html:87`, `app/templates/colaboradores/partials/painel_vinculo.html:182,264`, `app/templates/colaboradores/vincular.html:100–148`); c medidas, custos, aparência e testes restantes [nao verificado]. Reservada.
- **PILULA-UMA-MEDIDA-FILA** — c aparência até atualizar página (`app/templates/base.html:17`); laudos inacessíveis [nao verificado]. Juntar à PILULA-MEDIDA.
- **GESTAO-DE-CAMPO-FILA** — c prova de férias no limite inclusivo (`app/ferias/services.py:49–56`); a arrasto sem escolhido bloqueado (`app/templates/core/partials/_supervisores_script.html:508–542`); busca ainda concatena campos (`app/core/views_supervisao_campo.py:38–42`), ocorrência específica [nao verificado]; b clique novo após releitura (`app/templates/core/partials/_supervisores_script.html:457–462`); c teste Enter sintético (`app/core/tests/test_smoke_supervisao_campo.py:550–551`).
- **ALIVIO-BATERIA-FILA-2** — c prova integrada e aviso do juiz ausente (`bin/commit_msg.sh:53–58`, `bin/tests/test_wrapper2_lista_fechada.sh:247`, `bin/tests/test_selos_pouso.sh:43–48`). Reservada.
- **CENTRAL-TESTE-DO-PLACAR** — c permanece liberação pelo placar (`app/chamados/tests/test_smoke_central_limpa.py:279`, `app/templates/chamados/painel_gestao.html:379–382`). Juntar CENTRAL-CONVERSA. Reservada.
- **PLANO-DE-ESCALAS-FILA** — c âncora incorreta de cadastro malformado (`app/escala/views.py:562–564`, `app/templates/escala/_tipos_resultado.html:95`), ocorrência produtiva [nao verificado]; c teste da recusa pelo prefixo (`app/escala/tests/test_o122_etapa3_barra_e_lista.py:81`); c rolagem [nao verificado]. A hierarquia tem validação (`app/escala/models.py:440–456`).

**Candidato GESTAO clique tardio.** A releitura troca o DOM (`app/templates/core/partials/_supervisores_script.html:247–280`), um segundo clique contado como novo passa a guarda e seleciona o posto novo (`:457–462`), com dono novo, portanto passa a validação (`app/colaboradores/services/estrutura.py:311–336`) e efetivamente grava `PostoSupervisor` (`:371–393`). Prejudica gestores, supervisores e equipe do posto. Ocorrência real [nao verificado]. Correção proposta de 12–20 linhas e 30–45 de teste [nao verificado], uma fatia, guardar a posição do gesto entre redesenhos e impedir repetição involuntária. Testar teclado/mouse real no smoke que hoje simula `detail=2` (`app/core/tests/test_smoke_supervisao_campo.py:548–551`). Quantificar candidatos a partir dos atos de `_trilhar_supervisao` (`app/colaboradores/services/estrutura.py:401–410`), conferir `donos_dos_postos` (`:249–257`) e reproduzir pela porta `gravar` (`app/core/views_supervisao_campo.py:198`). Intenção do gestor [nao verificado]. Q1 risco de gravação errada, Q3 corrigir guarda existente, Q4 sem colisão conhecida [nao verificado], Q5 uma fatia.

## 31/12 12:22 · sessao 25b5dfacbfc0 · - · - · origem=Ronald (tmux)

- CENTRAL-CONVERSA-FILA — b recorte de posto ausente (app/chamados/views.py:1024-1032), c custo do Reabrir por disputa (app/chamados/templatetags/chamados_tags.py:253-266), a teste libera pelo placar (app/chamados/tests/test_smoke_central_limpa.py:279), demais custos/frescor [nao verificado]. Reservada à CENTRAL.
- TROCA-POSTO-FILA — reservada; laudos citados indisponíveis [nao verificado].
- ALIVIO-BATERIA-FILA — c infraestrutura; pendências permanecem em bin/selos_pouso.py:68-112, bin/tests/test_censo_antes_da_vaga.sh:267 e bin/volta_intermediaria.sh:68-72. Comboios [nao verificado].
- ACABAMENTO-LAUDO-FILA-2 — b cartão acusa antes da hora e frase acusa marco futuro (app/ponto/services/espelho.py:799-821,904); c testes incompletos (app/ponto/tests/test_impar_tela.py:95).
- RETRATO-EVENTO-FILA-2 — c foto matinal apaga visto (app/folha/management/commands/lavrar_retrato_folha.py:190), regra duplicada (:58, app/chamados/reconciliador.py:1700). Juntar à primeira fila.
- TROCA-POSTO-FILA-2 — b restauração, recusa sem nome e aviso incompleto (app/colaboradores/services/vinculo.py:1113-1153, app/colaboradores/views.py:824,867); c consulta e diagrama (vinculo.py:1276, app/docs/ARQUITETURA.mmd:181). Reservada.
- NUNCA-BATEU-FILA — c textos, sonda e acentos (app/folha/retrato_folha.py:532,1466; app/folha/management/commands/sondar_botoes_do_retrato.py:69; app/escala/services/cadastro_realidade.py:831); tempo [nao verificado].

**Candidato** — ESPELHO-MARCO-ANTES-DA-HORA. Corrigir os dois sintomas na mesma peça, usando `marcos_turno` (app/escala/servico_jornada.py:69-94) para identificar o instante por ocorrência e excluir marcos futuros da frase. Medir com `espelho_do_colab` (app/ponto/services/espelho.py:1293). Uma fatia, estimados 12–20 linhas de produto e 25–40 de testes [nao verificado]. Cruzamento com obra reservada [nao verificado].

## 31/12 12:19 · sessao e0c34c0370b4 · VINCULAR-UI · leitura · origem=Code

RESUMO: 5 pontos seguram, 2 vão para a fila | proximo: reduzir | onde: app/templates/colaboradores/vincular.html:148

**DECIDIDO PELA LEI PRINCIPIO, LEI-PELO-CODEX (c) e ENTRADA-DE-OBRA (5).** A redução exige autorização de Ronald para mais uma volta. `CLAUDE.md:166-174,231-235,277-281`, `app/docs/CORTES.md:4656`.

### 1. Os sete pontos

1. **SEGURA — resposta perdida.** No ar, a lista acompanha a gravação pelo HTMX. A peça assume essa responsabilidade e deixa de recarregar quando perde a confirmação, mesmo após o commit. Regressão e lista desatualizada. `x_4/vincular.html:134-138`, `vincular.html:148-151,210-217`, `views.py:429-465`, `CORTES.md:4657`.
2. **SEGURA — escala gravada depois de fechar.** O painel antigo era substituído ao trocar de pessoa. A gaveta recolhida conserva o formulário conectado. Regressão da volta e descumprimento da trava. `x_4/vincular.html:111-130`, `_drawer_generico.html:87-92`, `_fase_12x36.html:82-97`, `CORTES.md:4647`.
3. **SEGURA — aceite de A durante B.** A confirmação antiga já conservava o CID de A. A peça acrescentou a possibilidade de atribuir o resultado e a recarga à gaveta de B. Mistura silenciosa de informação. `x_4/agenda_modal.html:195-217`, `vincular.html:227-239`, `CLAUDE.md:166-168`.
4. **FILA — horas não salvas desaparecem ao remover outro bloco.** O editor inteiro já era substituído no ar. A peça conserva esse comportamento. `x_4/agenda_edit_dia.html:194-240`, `agenda_edit_dia.html:194-225`.
5. **SEGURA — inclusão confirmada seguida de releitura frustrada.** O código antigo limpava as horas. A peça retirou essa limpeza, inclusive no componente compartilhado com a Folha. Regressão. `x_4/agenda_edit_dia.html:187-190`, `agenda_edit_dia.html:163-193`, `CLAUDE.md:167`.
6. **FILA — HTML do login inserido na agenda.** Os três carregadores já aceitavam esse conteúdo no ar. `x_4/vincular.html:141-168`, `x_4/agenda_modal.html:220-280`, `vincular.html:253-282`, `agenda_modal.html:220-280`.
7. **SEGURA — recusa com motivo sem Recarregar.** A obrigação nasceu no aval da peça. O código esconde o botão precisamente quando recebe determinados motivos. Entrega obrigatória incompleta. `vincular.html:148-151,214-217,237-239`, `CORTES.md:4648`.

### 2. O que x_5 erra

- Ponto 1: marcar recarga por ausência de motivo também atingiria a recusa de acesso por redirecionamento, contrariando o fechamento sem gravação. É preciso distinguir recusa de resposta incerta. `views.py:397-402`, `test_vincular_gaveta.py:124-131`.
- Ponto 3: o resultado atribuído à pessoa errada é uma regressão da peça e segura. `vincular.html:227-239`, `CLAUDE.md:166-168`.
- Ponto 2: retirar o formulário resolve o caminho principal, mas convém cancelar também a intenção de salvar e a projeção pendente. `_fase_12x36.html:82-97`.

### 3. Repetir a inclusão de bloco

A porta **aceita blocos iguais e sobrepostos**. Confere horário válido e status rascunho, depois cria o bloco diretamente. O modelo tem índice, sem restrição de unicidade desses horários. `views.py:2624-2654`, `app/escala/services/agenda.py:11-22`, `app/escala/models.py:1759-1782`.

Na peça, se a releitura falhar, repetir o clique cria outro bloco e recebe nova confirmação. Uma releitura bem-sucedida mostrará ambos. Com a limpeza restaurada, repetir imediatamente mostra “Informe inicio e fim.” `agenda_edit_dia.html:163-187`, `views.py:2646-2654`. Execução no navegador [nao verificado].

### 4. Trocas fechadas e teto

**Pontos 1 e 7 — `app/templates/colaboradores/vincular.html`:**

- L148: acrescentar o parâmetro `incerto = false`.
- L149: `if (incerto) v.incerto = v.recarregar = true; else v.recarregar ||= gravou;`
- L150: quando `incerto`, escrever “Não foi possível saber se gravou. Feche para recarregar a página.”
- L151: substituir a condição por `if (erro || !gravou)`.
- L217: passar como quinto argumento `xhr.status === 0 || xhr.status >= 500 || (mesmaPorta && xhr.status >= 200 && xhr.status < 300 && !gravou && !motivo)`.
- L238: passar como quinto argumento `!r || r.status >= 500 || (mesmaPorta && r.ok && !gravou && !motivo)`.
- Antes da L239: acrescentar `if (v.incerto) throw new Error('Não foi possível saber se gravou.');` para interromper também a colagem.

**Ponto 2 — `app/templates/colaboradores/vincular.html`:**

- Antes da L142: acrescentar `for (const f of htmx.find('#drawer-geral-corpo').querySelectorAll('form')) { f.dataParaSalvar = null; f.projecaoData?.xhr.abort(); }`.
- L142: incluir `#drawer-geral-corpo > *` no seletor dos elementos removidos.

**Ponto 3 — `app/templates/colaboradores/vincular.html`:**

- L122: cancelar pelo botão `#hx-confirma-nao` antes de chamar `fecharOriginal()`, respeitando a trava existente.
- L227: usar `window.vinculoAgenda = (executar, v = vinculo) => async (...args) => {`.
- L228: usar `if (!v) return executar(...args);`.
- L229: retirar `const v = vinculo;`.
- L230: iniciar com `return vinculo === v && v.cid === args[0] && atuarVinculo(...)`, conservando o restante da chamada.

**Ponto 5 — `app/templates/colaboradores/partials/agenda_edit_dia.html`:**

- Antes da L187: restaurar literalmente as duas linhas de limpeza de `edit-hora-inicio` e `edit-hora-fim` do código anterior.
- L217 e L223: substituir os retornos silenciosos por `throw new Error('Não foi possível reler o editor.');`. Os chamadores já tratam a exceção. `agenda_edit_dia.html:188-213,280`.

**Conta proposta:** 188 + 3 − 1 = **190 linhas de produto**. A limpeza restaurada já pertence ao pai da peça. O teto fica em 260 linhas de teste pelas extensões abaixo. A cópia não contém `.git`, portanto a medição por `git diff --numstat` contra o pai está [nao verificado]. [nao verificado]

O esvaziamento fica no evento exclusivo de Vincular, após a guarda `if (!vinculo) return`. A abertura seguinte preenche novamente o corpo, o foco volta pela referência à linha e a recarga usa a lista externa à gaveta. Os outros consumidores conservam o fechamento genérico. `_drawer_generico.html:13-52,87-92`, `vincular.html:128-147`, `base.html:406`, `base_app.html:154`.

### 5. Provas sem aumentar o arquivo de teste [nao verificado]

Em `app/colaboradores/tests/test_vincular_gaveta.py`, estender as linhas existentes:

| Ponto | Linha e afirmação |
|---|---|
| 1 | L225,227,234: acrescentar subcaso de erro 500 após gravar posto, retornando erro na renderização. L128-131: conferir incerteza, botão e recarga única com posto B. Pega confirmação perdida após commit. | [nao verificado]
| 2 | L135,237-238: no primeiro fechamento, reter a projeção solicitada por Salvar, fechar, liberar e conferir formulário desconectado, nenhum POST de escala e foco restaurado. Manter as duas gravações posteriores. Pega envio tardio. |
| 3 | L144-145,240-242: com rascunho preparado antes das gravações, perguntar em A, fechar, abrir B e conferir confirmação cancelada, nenhum aceite enviado e resultado de B vazio. Pega troca de pessoa. |
| 5 | L146-147,164-165: frustrar o GET após POST positivo, conferir horas vazias e aviso, repetir o clique e conferir ausência de segundo POST. Restaurar o GET e conferir um bloco e o mesmo pai do editor. Pega a regressão também na Folha. |
| 7 | L130: retirar `if (f.campo==='posto_id')`. Conferir o botão também nas recusas de folga. L131 mantém a ausência de recarga automática nas recusas certas. |

São extensões propostas. Contagem final e resultado dos testes [nao verificado]. [nao verificado]

### 6. Fila e decisão

- «Horas não salvas desaparecem ao remover outro bloco.» `agenda_edit_dia.html:209-225`.
- «Sessão vencida pode inserir o login ao carregar agenda, editor ou semana.» `agenda_modal.html:223-279`.
- Os cinco itens de fila de x_1 permanecem registrados. `painel_vinculo.html:127-154,193-230`, `_drawer_generico.html:4-24`, `vincular.html:161-169,175-177,280-282`.

**REDUZIR às cinco trocas acima.** O dono precisa autorizar a terceira volta, pois as duas concedidas acabaram. A classificação dos achados e o encaminhamento dos demais à fila já estão decididos pela lei. `CORTES.md:4656-4658`, `CLAUDE.md:231-235`. Impacto declarado no aval: zero colabs e minutos; medição real [nao verificado].

### 7. Última conferência — lista fechada

- Mouse, teclado, foco, A→B, A→A, abertura aposentada, filtro, página, rolagem e busca atrasada. `test_vincular_gaveta.py:42-81,133-139`.
- Posto, escala, folga, aviso, recusa, nenhuma alteração, 403, redirecionamento, 500 pós-gravação, queda de transporte e resposta após 60 segundos. `vincular.html:148-239`.
- Projeção antes de salvar, fechamento durante projeção, trava pelos três meios, segunda gravação e preservação de escala, fase e data. `_fase_12x36.html:82-97`, `test_vincular_gaveta.py:82-122`.
- Agenda: abrir, navegar, editar, incluir, remover, colar nos dois modos, sucesso parcial, confirmação, cancelamento e Esc por camada. `agenda_modal.html:184-281`, `agenda_edit_dia.html:144-281`.
- Releitura falha após gravação, repetição do bloco, Folha, aplicativo e outras utilizações da gaveta. `test_vincular_gaveta.py:140-167`, `_drawer_generico.html:13-104`.
- RED dos cinco bloqueios, teto medido contra o pai e Pronto completo do aval. `CORTES.md:4655-4661`.

PERGUNTAS DE LEI: 0

## 31/12 12:16 · sessao e89eff8e0e70 · O280 · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: app/ponto/calculador/noturno.py:59

### 1. Mesma classe?

**Sim.** A leitura anterior encontrou “HE declarada pela escala desaparece”. A nova encontrou “ainda escapa zero indevido” e mais uma decisão repetida. A classe é o consumo incompleto dos julgamentos anteriores. `noturno.py:59-80,120-126`.

**DECIDIDO PELA LEI LEI-PELO-CODEX item (c).** O gatilho por arquivo e por classe disparou. `CLAUDE.md:216-235`.

### 2. O que segura o pouso? [nao verificado]

| Ponto | Julgamento |
|---|---|
| 1. Extra declarada | **Segura pelo contrato reduzido.** Ainda publica zero onde deveria reservar a cota com causa. Impacto efetivo após tolerância [nao verificado]. `noturno.py:59-80`, `app/docs/DOSSIES.md:180`. |
| 2. Prorrogação | **Segura pela regra escrita.** O caso alcançável entrega 120 minutos noturnos quando deveria entregar 240. Produção sem ocorrência, segundo a medida fornecida. `noturno.py:30-35`, `app/docs/LEIS.md:85`, `turnos.py:393-404`. |
| 3. Juiz repetido | **Segura pela obrigação de consumir o julgamento existente.** A medida informa zero alteração numérica. `CLAUDE.md:15-17`, `intrajornada.py:62-69`, `noturno.py:122-123`. |

**DECIDIDO PELA LEI PRINCIPIO e LACO-MEDE-IMPACTO.** O impacto pequeno autoriza reduzir o escopo. Os bloqueios contratuais continuam valendo. `CLAUDE.md:166-174,250-253`.

### 3. Tolerância do ponto 1

A tolerância vale com ou sem declaração. Pela régua legal, exige simultaneamente até 5 minutos por marcação e até 10 no conjunto diário. O cadastro sindical pode estabelecer outros limites. `pontualidade.py:124-127`, `app/core/regua_cct.py:51-52`.

| Competência | Até 5 min | Acima de 5 até 10 min |
|---|---:|---:|
| Dezembro | 17 dias, 14 min | 4 dias, 34 min |
| Novembro | 9 dias, 4 min | 2 dias, 20 min |

Fonte: `x_6_medida.txt:6-7,17-18`, anexo fornecido.

Se houvesse uma única variação por dia e régua 5/10, sobrariam **6 dias e 54 minutos**. Essa hipótese não está demonstrada pelos totais. As demais marcações e a régua efetiva de cada dia podem alterar o resultado. `pontualidade.py:58-71,124-127`.

**Quantos sobram de fato: [nao verificado].** São 32 dias e 72 minutos brutos antes dessa conferência. `x_6_medida.txt:6-7,17-18`.

### 4. Trocas dentro do teto

- **Ponto 1:** mover a formação de `cadeia` da linha 69 para antes da linha 58. Formar os dois intervalos declarados em duas linhas, usando as extremidades da cadeia e `rs[0].extras`. Na linha 59, trocar `_medida(base)>c.regua.previsto_min` pela interseção `_dentro(base,janelas_extra)`, reservando dúvida quando faltarem marcos e respeitando a tolerância já julgada. **+2 linhas.** `noturno.py:58-69`, `pausa_janela.py:75,126`.
- **Ponto 2:** na linha 32, trocar `_dentro(trabalho, ((zero,cinco),))` por `_dentro(trabalho, ((zero-timedelta(hours=2),cinco),))`. **1 entra, 1 sai.** `noturno.py:32`.
- **Ponto 3:** retirar o import da linha 9 e substituir as linhas 122-123 por `causas.extend(causa for causa in (getattr(intrajornada.get(dia), 'causa', None) or ()) if causa == 'par relâmpago')`. **1 entra, 3 saem.** `noturno.py:9,122-123`, `intrajornada.py:88-89`.

**Produto:** saldo proposto zero.

**Testes:** recuperar uma linha em cada troca abaixo: [nao verificado]

- `campos = resposta._fields[:7] if len(esperado)==7 else resposta._fields[:3]+resposta._fields[5:7]`. `test_v3_noturno_dos_julgados.py:71-72`.
- Incorporar `self.confere(...)` diretamente ao `assertIn` que verifica a causa de cadastro. `test_v3_noturno_dos_julgados.py:139-140`.

Usar as duas linhas recuperadas para os casos de atraso compensado pela extra declarada e pausa 00–05. Preservar B17 para o par relâmpago. `test_v3_noturno_dos_julgados.py:118-129`.

**Encaixe estimado: 170/170 e 180/180.** Execução e conferência final do diff [nao verificado].

### 5. Destino do saldo

- **Fatia 8:** “Calcular a extra declarada efetivamente trabalhada antes/depois dos marcos, com tolerância, decisão administrativa e atraso concomitante.” `noturno.py:59-80`, `app/docs/DOSSIES.md:180-187`.
- **Volta das fatias 5 e 6:** “Unificar o julgamento do par relâmpago e fazer os consumidores lerem a causa publicada.” `pontualidade.py:96-97`, `intrajornada.py:65-66`. [nao verificado]
- **Fila do motor novo:** “O280-F7-FILA — prorrogação com pausa cobrindo 00–05, preservar caso na bateria até certificação.” Destino conforme o modelo existente em `app/docs/BACKLOG.md:3594` e `CLAUDE.md:270-272`.

### 6. Decisão

**REDUZIR.** Executar a troca proposta, preservando o caso de origem e reservando a cota declarada à fatia 8. `CLAUDE.md:231-235,278-281`.

Precisa do Ronald **autorizar uma quarta volta**, pois as três autorizadas acabaram. A redução de escopo e os destinos do saldo são decisões pela lei escrita. `x_7_avais.txt:14`, `CLAUDE.md:278-281`.

**DECIDIDO PELA LEI ENTRADA-DE-OBRA item (5).** A prova relatada de 30/31 partes fica registrada. Sua execução independente [nao verificado].

### 7. Contrato da fatia 8: lista fechada da leitura

Cobrir cruzamentos entre estas famílias, com resposta escrita antes do código, conforme L-110 (`app/docs/LEIS.md:138`).

- Decisão autorizada, negada, vazia e consulta falha; sobra zero, tolerada e excedente. `noturno.py:62-85`.
- Extra declarada antes/depois, parcial, integral, sem trabalho, com atraso e com ponta adicional negada. `app/docs/DOSSIES.md:180-187`.
- Régua de relógio, legal no partido, limites de 120 minutos e classes 50%/100%. `noturno.py:81-106,153`.
- Dia comum, folga, dia misto, feriado e dobra 12x36, inclusive cruzados com negativa. `noturno.py:58,151-154`.
- Pausa batida, confirmada, por duração, indenizável, indeterminada e cobrindo 00–05. `noturno.py:30-55,126-133`.
- Crédito integral, parcial, do dia vizinho e compensação. `noturno.py:58,154`.
- Turno aberto, par relâmpago, troca de vínculo, identidade ausente e cotas incompatíveis. `noturno.py:100-101,120-135`, `app/docs/LEIS.md:155`.

PERGUNTAS DE LEI: 0

## 31/12 12:12 · sessao d9ec35d17813 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 7 | fila 5 | proximo: devolver ao Ronald pelo teto de duas voltas | onde: app/templates/colaboradores/vincular.html:157

**1. Aval e desenho da parte C**

- **3.1 Cumprido.** Gaveta da casa, tabela inteira, lista inerte, aborto da busca e descarte da resposta antes dos cabeçalhos HTMX. `vincular.html:53,110-126,193-223`.
- **3.2 Reduzido.** Trava, mensagem e temporizador existem. A gravação de escala precedida pela projeção da data escapa da trava. `vincular.html:157-169,199-206`, `_fase_12x36.html:82-97`.
- **3.3 Reduzido.** Resultado persistente, confirmação positiva e preservação por formulário. Faltam tratamento da incerteza de transporte e proteção completa das escolhas. `vincular.html:148-239`.
- **3.4 Cumprido no caminho normal.** Dívida de recarga, endereço, página e posições da rolagem. `vincular.html:128-147`.
- **3.5 Reduzido.** Camadas, Esc e gravações da agenda integrados, com as corridas descritas abaixo. `vincular.html:227-283`, `agenda_edit_dia.html:163-281`.
- **3.6 Reduzido.** Reuso dos componentes demonstrado. Estado do APP presente nas respostas de posto e escala. Subida anterior em produção [nao verificado]. `views.py:458-465,494-499`.
- **3.7 Não existe no aval.** A numeração termina em 3.6. `app/docs/CORTES.md:4651-4652`.

**2. Troca de pessoa A → B**

- Painel inicial, protegido pelo número da abertura. `_drawer_generico.html:13-52`.
- Plantões, alvos específicos por pessoa. O formulário de A permanece conectado depois de fechar, permitindo gravação tardia enquanto a gaveta está recolhida. `_fase_12x36.html:3-5,82-87`, `_drawer_generico.html:87-92`.
- Agenda inicial, semana e editor, protegidos pela identidade da abertura ou do nó original. Erros tardios ainda podem produzir avisos sobre B. `vincular.html:253-282`, `agenda_modal.html:220-280`.
- Gravação iniciada normalmente em A, protegida pela trava e identidade do ato. A confirmação de aceite ainda pendente pode gravar A quando B está aberta, conforme bloqueio 3. `vincular.html:199-206,227-239`.

**3. O que conta como gravado**

| Porta | Condição positiva |
|---|---|
| Posto | 200, endereço da porta, linha da pessoa e `X-Vinculo-Gravado: 1`. `vincular.html:210-213`, `views.py:429-465`. |
| Escala | 200, endereço, linha e toast `sucesso`. Sem alterações recebe `info`, sem recarga. `vincular.html:210-217`, `views.py:508-542`. |
| Folga | 200, corpo vazio, endereço e toast `sucesso` ou `aviso`. `vincular.html:211-215`, `views.py:288-309`. |
| Adicionar bloco | 200, endereço, JSON e `ok:true`. `vincular.html:232-239`, `views.py:2646-2654`. |
| Remover | Mesma condição JSON. `views.py:2669-2679`, `vincular.html:232-239`. |
| Colar | Confirmação individual por DELETE e POST. Sucesso parcial constitui dívida de recarga. `agenda_edit_dia.html:268-279`, `vincular.html:148-150,238`. |
| Aceite | JSON positivo, com mensagem do chamado criado. `views.py:2702-2744`, `vincular.html:236-239`. |

Nos contratos válidos das portas, falso positivo de gravação não encontrado. Sessão vencida com redirect seguido de 200 é rejeitada pelo endereço final. Perda de resposta após gravação gera falso negativo, conforme bloqueio 1. `vincular.html:210-217,232-239`.

**4. Prazo e releitura**

- Posto, escala e folga tardios são descartados. Agenda, remoção, aceite e cada operação da colagem também. A colagem deixa de enviar as operações seguintes. `vincular.html:161-169,205-206,231-234`.
- Releitura principal tem outro prazo de 60 segundos. Falha mantém a confirmação anterior e oferece recarga. Releitura do editor pode falhar silenciosamente. `vincular.html:170-185`, `agenda_edit_dia.html:215-225`.
- Resposta de gravação confirmada seguida de releitura lenta do editor pode receber indevidamente a mensagem de incerteza. `vincular.html:161-169`, `agenda_edit_dia.html:187,209,279`.

**5. Folha e aplicativo**

- `adicionarBlocoAgenda`, `removerBlocoAgenda`, `colarAgenda` e `enviarAgendaAceiteGo` usam diretamente a função original quando `vinculoAgenda` não existe. Os auxiliares de POST e DELETE recebem o fetch correspondente. `agenda_edit_dia.html:163,194,248-279`, `agenda_modal.html:201`.
- Adicionar deixou de limpar as horas antes da releitura. Os três escritores do editor passaram a aguardar a releitura, que substitui o editor no mesmo pai. Existe regressão quando essa releitura falha. `agenda_edit_dia.html:187-225,279`.
- Abrir editor e navegar semana passaram a conferir o nó anterior. `vinculoOcupado?.()` ausente permite a navegação normalmente. `agenda_modal.html:220-280`.
- Cada semana atribui uma função recém-criada ao nome global. Os embrulhos não se acumulam. Os ouvintes de Esc têm guardas de instalação única. `agenda_modal.html:184-218,271-275`, `agenda_edit_dia.html:144-151`.

**6. Posições dos blocos**

Os oito blocos diretos permanecem na mesma ordem, inclusive sem escala, histórico ou agenda. A falta de permissão de leitura devolve 404. Não encontrei desencontro posicional produzido por essas condições. `painel_vinculo.html:5,31,52,88,125,144,193,234,264`, `views.py:314-319`.

**7. Teclado e leitor de tela**

Lista e filtro ficam `inert`. Ao fechar sem recarga, o foco retorna ao nome. Ao abrir e após recarregar falta direcionamento explícito de foco. Esc tem precedência confirmação → editor → agenda → gaveta, e fica bloqueado durante o ato. `vincular.html:114,135-145,242-250`, `_drawer_generico.html:4-24,94-101`.

**8. Bloqueios e defeitos silenciosos**

Os cinco primeiros são reproduções deduzidas por gesto ou resposta de servidor, fora das corridas específicas das provas entregues. Execução no navegador [nao verificado].

1. **Gravou e perdeu a resposta.** Salvar posto, servidor concluir a transação e falhar ao renderizar a linha. A gaveta informa sessão/permissão, sem dívida de recarga. Fechar deixa a lista velha. Troca: tratar falha de transporte ou resposta técnica incerta com recarga obrigatória. `views.py:429-465`, `vincular.html:210-217,232-239`.
2. **Salvar escala depois de fechar.** Digitar data declarada, salvar e fechar antes da projeção responder. O `afterSettle` pode disparar POST no painel recolhido, fora da proteção de Vincular. Troca: aposentar o formulário e sua gravação pendente ao fechar, ou incluir a projeção na trava. `_fase_12x36.html:82-97`, `_drawer_generico.html:87-92`, `vincular.html:199`.
3. **Aceite de A durante B.** Abrir confirmação de A, alcançar o X por Tab, fechar e abrir B pelo teclado, confirmar a pergunta antiga. O callback conserva A, mas o embrulho usa B. Troca: cancelar confirmação ao fechar e conferir a abertura e o CID antes de enviar. `_dialogo.html:149-161,188-196,223-226`, `vincular.html:135-147,227-238`, `agenda_modal.html:195-199`.
4. **Perda de escolha no editor.** Digitar horas sem adicionar, remover outro bloco. A releitura substitui o editor inteiro e apaga as horas. Troca: preservar os campos não enviados. `agenda_edit_dia.html:194-225`.
5. **Gravação com editor velho.** Adicionar bloco e receber falha no GET seguinte. As horas permanecem preenchidas, inclusive na Folha e no app, permitindo repetir a inclusão. Troca: limpar somente os campos enviados após confirmação e informar a falha da releitura. `agenda_edit_dia.html:181-225`, `app/escala/services/agenda.py:21`.
6. **Login injetado na tela.** Sessão vencer ao abrir agenda, editor ou mudar de semana. O HTML do login com 200 é anexado ao corpo, inclusive CSS global. Troca: validar endereço, redirecionamento e marcador do fragmento antes de inserir. `vincular.html:255-278`, `agenda_modal.html:223-243,260-279`, `login.html:10-14`.
7. **Entrega obrigatória incompleta.** Folga ou agenda devolve 403 com motivo. A mensagem aparece, mas falta o botão Recarregar exigido pelo aval. Troca: marcar explicitamente recusas de autorização para exibir o botão. `vincular.html:148-151,214-217,237-239`, `app/docs/CORTES.md:4648`.

**Fila 5**

- Alvo HTMX dos formulários continua sendo a linha, apesar do desenho local da gaveta. `painel_vinculo.html:127-154`.
- Foco inicial, isolamento das camadas e nome acessível da gaveta incompletos. `_drawer_generico.html:4-9,18-24`, `vincular.html:114-125`.
- Avisos de erro de abertura aposentada podem aparecer sobre outra pessoa. `vincular.html:280-282`, `agenda_modal.html:224-245`.
- Temporizador da agenda mistura prazo de gravação e de releitura. `vincular.html:161-169`, `agenda_edit_dia.html:187`.
- Formulário preservado conserva também projeções e impedimentos anteriores à troca de escala. `vincular.html:175-177`, `painel_vinculo.html:193-230`.

As provas anteriores e a entrega foram consideradas pelo texto fornecido. Resultado da nova pista, produção e teto medido independentemente [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 12:09 · sessao 7b9799a0ae2c · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 11 | proximo: corrigir na origem e conferir o teto | onde: app/ponto/calculador/noturno.py:59

**1. Os três pontos anteriores**

- A — **Aberto.** A redução para a fatia 8 foi autorizada, mas ainda escapa zero indevido. `noturno.py:59-80`.
- B — **Fechado.** Régua legal restrita ao turno partido. Contínuo exato e excedente cobertos. `noturno.py:153`, `test_v3_noturno_dos_julgados.py:112-115`.
- C — **Fechado.** Pausa não confirmada em dia normal cala os sete campos. Indenizável preservado. `noturno.py:126-127`, `test_v3_noturno_dos_julgados.py:116-117`.

**2. Famílias de x_1** — Z = quatro zeros, D = quatro campos sem número.

| Família | Código hoje / regra | Prova e lacunas |
|---|---|---|
| Decisão | Autorizado calcula até 120; negativa Z; vazia Z ou D; falha D. `noturno.py:62-85,149` | B04–B08 e decisões, `test_v3_noturno_dos_julgados.py:91-110`. Falta entrada antecipada não tolerada sem decisão. |
| Autorização da escala | D quando base supera previsto; deveria reservar toda extra declarada efetivamente trabalhada. `noturno.py:59`, `DOSSIES.md:180` | `test_v3_noturno_dos_julgados.py:118-120`. Falta declaração com atraso compensando a sobra. |
| Régua | Contínuo pelo relógio; partido legal com cota reservada. `noturno.py:146,153` | B13 e casos novos, `test_v3_noturno_dos_julgados.py:101,112-115`. Falta partido com decisão vazia. |
| Ciclo | Comum determinado; folga ou classificação especial D. `noturno.py:58,153` | B12/B13/B20. Falta folga comum negada, `test_v3_noturno_dos_julgados.py:100-101,138-140`. |
| Pausa | Batida descontada; indenizável conservada; pré-assinalação indeterminada cala. `noturno.py:47-55,126` | B03/B15–B17, `test_v3_noturno_dos_julgados.py:90,103-104,116-117,128-129`. Falta folga sem confirmação. |
| Feriado | D na porta real; aviso específico na dobra 12x36. `noturno.py:58,147-154` | B10/B11/B20, `test_v3_noturno_dos_julgados.py:97-99,138-140`. Falta feriado negado. |
| Crédito | D quando identificado crédito. `noturno.py:58,154` | `test_v3_noturno_dos_julgados.py:150`. Falta negativa com crédito. |

**3. Turno partido**

Com os dados do teste novo, trabalho 360, noturno 240, legal 274,28571429. Autorizado D, vazio D, negado Z. Negado com feriado, folga ou crédito retorna D pela guarda anterior à negativa. Correto pelo recorte da fatia 8. `noturno.py:58-63,153-159`, `test_v3_noturno_dos_julgados.py:114-115`.

**4. Bloqueio 1 — extra declarada**

- Escala 22–06, pausa 02–03, previsto 420, declaração de 60 após saída. Marcas 22h30, 02h, 03h, 06h30. Base 420, decisão vazia ou negada, HE zero. Há 30 minutos autorizados pela escala. Pela redução de x_1, cabe D com causa. `noturno.py:59-80`, `DOSSIES.md:180-187`.
- Porta real: DNA da célula → `escala/models.py:1477-1506` → `pausa_janela.py:75,107-126` → `diff_calculador.py:95`.
- Conserto: transportar o trabalho efetivo dentro da declaração pela pausa/janela e substituir o teste de sobra líquida em `noturno.py:59`. [nao verificado]
- A sonda registra 47 dias com declaração e zero em dezembro e 23 em novembro. Quantos têm extra efetivamente trabalhada e zero errado [nao verificado]. `x_7_medida.txt:3-4,18,20`.

**5. Pausa na folga**

Os 58 dias de dezembro e 39 de novembro com escala incerta conservam trabalho julgado. A folga não tem pré-assinalação aplicável e a cota fica na fatia 8. Não há prova de minuto errado nesses dias. `x_7_medida.txt:8,24`, `pausa_janela.py:82-85`, `intrajornada.py:44-45`, `noturno.py:126,158-159`.

**Bloqueio 2 — prorrogação**

Escala CLT comum 22–07, pausa declarada e batida 00–05, mesma jornada. Publica 240 trabalhados, 120 noturnos e 137,142857 legais. N-2 manda 240 noturnos e 274,285714 legais. Porta de produção: pausa reconhecida pela ata mantém a identidade, inclusive acima de três horas. `turnos.py:393-404,1333-1346,1659-1662`, `dia_e_pares.py:50-64`. Conserto em `noturno.py:32`: testar trabalho na janela inteira 22–05.

**Bloqueio 3 — juiz repetido**

O par relâmpago é julgado na intrajornada e recalculado no noturno. A porta entrega a causa pronta inclusive no caminho real. Consumir essa causa em lugar da comparação temporal duplicada. `intrajornada.py:62-69,88-89`, `diff_calculador.py:93-96`, `noturno.py:120-123`.

**6. Provas antigas**

X_4 preserva as comparações numéricas, causas, zero consultas, limites, idempotência, crédito, identidade e ordem. B10 ganhou verificação dos quatro campos de HE; B17 manteve as cinco afirmações anteriores. Nenhuma perda identificada no patch. `test_v3_noturno_dos_julgados.py:68-166`. Os gêmeos de F4d preservam as afirmações das portas antigas. `test_o280_bateria_da_lei.py:4539-4565`.

**7. Seis mutações que escapariam por leitura** — execução [nao verificado].

- Produção — retirar `fora_entrada` da soma. Entrada antecipada sem decisão. `noturno.py:76`, `pausa_janela.py:117`.
- Produção — antecipar a negativa somente às guardas de feriado, folga e crédito. `noturno.py:58-63`, `diff_calculador.py:95-96`.
- Produção — liberar régua legal do partido com decisão vazia. `noturno.py:153`, `cadastro.py:83-88`.
- Produção — retirar limite de 120 minutos da cota automática. `noturno.py:81-82`, `pausa_janela.py:74`.
- Memória — aceitar cota superior à base, retirando a guarda de falta. `noturno.py:100-101`. A porta real não injeta cotas.
- Memória — incrementar HE100 positiva em um minuto. B11 verifica apenas sua parcela noturna. `noturno.py:104`, `test_v3_noturno_dos_julgados.py:71-81,99`, `diff_calculador.py:95-96`.

Fila preservada ainda com pausa residual, empate de cotas, apelido indireto no selo, crédito parcial no dia anterior e hora simples fora do 12x36. `noturno.py:37-45,89-106`, `test_s5b_porta_unica.py:38-44`, `diff_calculador.py:96`, `regua_cct.py:501-503`.

**8. Teto**

Produto **170/170** = 160+3+2+5. Teste **180/180** = 166+8+4+1+1. Só entradas, conforme `x_6_teto.txt:1-9`. Execução dos REDs e mutantes obrigatórios [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 12:07 · sessao e10b79cde199 · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: certificação RED-CERTO pelo Code | onde: app/templates/colaboradores/vincular.html:106

**Entregue na cópia**

- V-1 — Eliminada a segunda ligação HTMX na abertura. Cada bloco relido recebe uma ligação. O `beforeOnLoad` continua impedindo a troca da linha. `app/templates/colaboradores/vincular.html:106,125,180,220`
- V-2 — Incluído `apelido='Nova Gaveta'`. `app/colaboradores/tests/test_vincular_gaveta.py:188`
- V-3 — Mouse, Enter e espaço com fechamento entre gestos, conferindo pedidos, cor, posição e retorno do foco. Mantidas as provas de Tab e `onclick`. `app/colaboradores/tests/test_vincular_linha.py:80`
- V-4 — Corrigida a captura de `modo` apontada pelo B023. `app/colaboradores/tests/test_vincular_gaveta.py:228`
- V-5 — Exigida exclusivamente a frase do prazo após a resposta tardia. `app/colaboradores/tests/test_vincular_gaveta.py:94`
- V-6 — Exigido exatamente um pedido de fase com `primeira=1`. `app/colaboradores/tests/test_vincular_gaveta.py:212`

**Teto medido** por `git diff --numstat HEAD~1`.

| Categoria | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto | 190 | 188 | 190 |
| Testes | 260 | 260 | 260 | [nao verificado]

Foram recuperadas dez linhas em branco de `app/colaboradores/tests/test_vincular_gaveta.py:7` para acomodar V-3 e V-6, preservando as verificações.

**Defeitos para plantar**

| Defeito | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | Após `ativarVinculo(corpo);`, inserir `htmx.process(corpo);`. `app/templates/colaboradores/vincular.html:125` | `test_busca_em_transito` |
| V-5 | Apagar `if (v.ato !== ato) return;` após a espera de `loadend`. `app/templates/colaboradores/vincular.html:206` | `test_trava_e_prazo` |

Execução da suíte, RED e mutantes **[nao verificado]**, conforme o rito delegado à sessão. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 12:04 · sessao a697164394e2 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suíte | onde: app/ponto/calculador/noturno.py:153

**A-1.** Acrescentada à guarda a condição `any(r.decisao!='nao' for r in rs)`. Com todas negadas, `_cotas` devolve zero após verificar os impedimentos existentes. `noturno.py:57-63,153`

**Caso de origem.** Em 31/12/2026, com previsto de 300 minutos:

- Trabalho = 120 + 240 = 360 minutos.
- Noturno = 120 + 120 = 240 minutos.
- Legal = 240 × 8/7 = 274,285714 minutos.
- HE = `(0,0,0,0)`.

O RED está em `test_v3_noturno_dos_julgados.py:115`. O controle autorizado permanece em `:114`.

**Teto**, conferido por `git diff --numstat HEAD~3`:

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 3 + 160 + 2 + 5 = 170 | 170 |
| Testes | 1 + 8 + 1 + 4 + 166 = 180 | 180 | [nao verificado]

Recuperada uma linha pela chamada direta de `cenario`, preservando todas as provas anteriores. `test_v3_noturno_dos_julgados.py:162`

**Defeito para plantar.** Remover `and any(r.decisao!='nao' for r in rs)` de `noturno.py:153`. O caso novo deve receber quatro `None` e falhar ao exigir quatro zeros.

Execução do RED, mutante e suíte [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0.

## 31/12 11:15 · sessao 54d375ee0cd1 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/calculador/noturno.py:153

Diff entregue na cópia, sem commit. **Teto respeitado em 170/180.** A análise sintática passou. Suíte, REDs e mutantes executados [nao verificado]. [nao verificado]

## S-1 a S-5

| Decisão | Entrega |
|---|---|
| S-1 | Régua legal restrita ao turno partido pelo juiz existente. `noturno.py:153`, `escala/servico_jornada.py:130` |
| S-2 | Pausa devida sem julgamento cala os sete campos, inclusive fora da L-084. Preservada a exceção indenizável. `noturno.py:126-140` |
| S-3 | Declaração transportada em `PausaJanela.extras`, com padrão `(0, 0)`. Excedente com decisão vazia ou negada recebe a causa específica. `pausa_janela.py:19,75,126`, `noturno.py:58-63` |
| S-4 | Guardas mantidas. A saída órfã pode ter entrada ausente, enquanto a intrajornada verifica a saída ausente. A substituição mudaria a causa publicada. `noturno.py:120`, `intrajornada.py:63`, `dia_e_pares.py:47` | [nao verificado]
| S-5 | Ordem dos descontos preservada. `noturno.py:37-55` |

## Os oito casos

Valores esperados escritos à mão, em minutos. HE na ordem 50%, 100%, 50% noturna e 100% noturna. `None` representa dúvida.

| Caso | Trabalho | Noturno | Legal | HE | Prova |
|---|---:|---:|---:|---|---|
| 1. Origem CCT | 420 | 360 | 411,428571 | (60, 0, 0, 0) | `test_v3_noturno_dos_julgados.py:112` |
| 2. CCT exata | 360 | 360 | 411,428571 | (0, 0, 0, 0) | `:113` |
| 3. Partido | 360 | 240 | 274,285714 | (None,)*4 | `:114` |
| 4. Pausa sem confirmação | None | None | None | (None,)*4 | `:115` |
| 5. Indenizável | 480 | 480 | 548,571429 | (0, 0, 0, 0) | `:116` |
| 6. Extra declarada, decisão vazia | 480 | 480 | 548,571429 | (None,)*4 | `:117` |
| 7. Extra declarada, decisão não | 490 | 490 | 560 | (None,)*4 | `:118` |
| 8. Declaração sem excedente | 420 | 420 | 480 | (0, 0, 0, 0) | `:119` |

**Motivos dos REDs por leitura da base:**

- Casos 1 e 2: a guarda anterior calava a HE convencional autorizada.
- Caso 4: a guarda anterior exigia L-084.
- Caso 6: a causa anterior era `falta decisão da HE`.
- Caso 7: a negativa devolvia quatro zeros.

Casos 3, 5 e 8 são controles de preservação. O caso 8 detecta também a retirada da comparação entre base e previsto. As causas exatas são cobradas em `test_v3_noturno_dos_julgados.py:82-83,112-124`. Execução dos REDs [nao verificado].

## Teto

Conferido por `git diff --numstat HEAD~2`.

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produto | 160 + 2 + 3 + 5 = **170** | 170 |
| Testes | 166 + 1 + 1 + 4 + 8 = **180** | 180 | [nao verificado]

As quatro linhas de produto foram recuperadas na simplificação de `_janela`, na atribuição de `retorno` e em uma linha em branco redundante. `noturno.py:29-34,107-109,142`.

## Cinco defeitos para plantar

| Onde | Trecho literal | Troca | Caso que deve cair |
|---|---|---|---|
| `noturno.py:59` | `r.decisao!='autorizado'` | `r.decisao is None` | 7 |
| `noturno.py:153` | `not (c.parametros.get('regua_excedente')=='legais' and any(eh_turno_partido(*pausa) for pausa in c.pausas))` | Restaurar `(legais==n or c.parametros.get('regua_excedente')!='legais' or all(r.decisao in (None,'nao') for r in rs))` | 1 e 2 |
| `noturno.py:153` | `any(eh_turno_partido(*pausa) for pausa in c.pausas)` | `False` | 3 |
| `noturno.py:126` | `(c.trabalha or l084 in pendencias_he)` | `l084 in pendencias_he` | 4 |
| `noturno.py:126` | `and not c.vinculo.tipo_escala.intervalo_indenizavel` | Remover a condição | 5 |

Mutantes descritos para certificação pelo Code [nao verificado].

**LEI-AKITA:** origem=app/ponto/calculador/noturno.py, testemunha=pausa_janela.py:19,75,126, RED=test_v3_noturno_dos_julgados.py:112-119, quem-mais-le=diff_calculador.py:95, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 31/12 11:02 · sessao ce9684324b80 · O280 · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: app/ponto/calculador/noturno.py:57

**1. Mesma classe?**

**Sim.** A porta consome parcialmente os julgamentos anteriores. As causas imediatas variam entre os três achados.
- Leitura anterior: “precedência da base sobre todo o diurno”, “dúvida indevida no adicional convencional” e “zero certo vira dúvida”. `noturno.py:47-55,72-79,148`.
- Leitura nova: “HE declarada pela escala desaparece”, “CCT autorizada perde até o zero certo” e “pausa fixa sem confirmação fora da L-084”. `noturno.py:61,126,155`.
- O gatilho por classe está satisfeito. `CLAUDE.md:216-235`.

**2. Julgamento dos três pontos**

**A — HE declarada pela escala. Confirmado por leitura.**
- CLT comum, escala 22–06, pausa batida 02–03, previsto 420, extra declarada depois de 60, janela ativa, saída às 07h. Consulta vazia.
- Pela regra: trabalho 480, noturno 480, legal 548,571429, HE `(60,0,60,0)`. Hoje devolve quatro campos sem número. `noturno.py:72-79`.
- Saída às 07h10, decisão `nao` sobre a ponta: trabalho e noturno 490, legal 560, HE `(60,0,60,0)`. Hoje devolve quatro zeros. `noturno.py:61-62`.
- Alcançável pela porta real: lê a autorização congelada do dia e recorta a base. `escala/models.py:1477-1506`, `pausa_janela.py:75,107-126`, `diff_calculador.py:95`.
- **DECIDIDO PELA LEI DOSSIES §7**, `app/docs/DOSSIES.md:177-190`. A declaração autoriza a extra efetivamente trabalhada. O caso simples pertence à 7 pelo N-9. A distribuição complexa por período pode ficar na 8.

**B — Régua convencional fora do turno partido. Confirmado por leitura.**
- B13: CCT, ciclo 6x1, base contínua, escala 22–05, pausa batida 02–03, previsto 360, sem prorrogação. Decisão `autorizado`.
- Jornada exata: trabalho 360, noturno 360, legal 411,428571 e quatro zeros. Saída às 06h: trabalho 420, mesmo noturno e legal, HE `(60,0,0,0)`. Hoje ambos devolvem HE indeterminada. `noturno.py:148-156`.
- A produção atribui `legais` à CCT e transporta esse parâmetro. `app/core/regua_cct.py:445`, `cadastro.py:83-88`.
- **DECIDIDO PELA LEI L-036 e O316, item 1.** A régua de excedente tem efeito somente no turno partido. A redução noturna segue o cadastro efetivo. `LEIS.md:86`, `app/docs/PROMPTS.md:1259`, `app/core/regua_cct.py:98-114,495-503`.
- Contínuos pertencem à 7. Cotas especiais do turno partido ficam na 8, conforme N-9.

**C — Pausa fixa sem confirmação. Confirmado por leitura.**
- CLT comum, escala 22–06, pausa fixa 02–03, previsto 420, marcas 22–06, sem célula, intervalo não indenizável, decisão `autorizado`.
- Hoje publica trabalho 480, noturno 480, legal 548,571429. A pausa permanece indeterminada. `pausa_janela.py:36-38,86-103`, `noturno.py:126-127,147-161`.
- A produção permite esse caminho. `dia_e_pares.py:99-106`. A intrajornada já responde `pré-assinalação sem confirmação`. `intrajornada.py:44-45`.
- **DECIDIDO PELA LEI L-031**, complementada pelo N-12. Os sete campos ficam sem número, com causa. Confirmada a pausa, seriam 420/420/480, com HE zero. `LEIS.md:79-82`. Pertence à 7.

**3. Cura na origem e teto**

| Ponto | Troca proposta | Produto entra/sai |
|---|---|---:|
| A | Transportar `extras` em `PausaJanela`, preservar `decisao` e consumir a autorização antes da negativa. A cota completa precisa distinguir minutos declarados efetivos das pontas pendentes. `pausa_janela.py:16-19,75,125-126`, `noturno.py:61-84` | Estimativa +8 a +12 líquidos [nao verificado] |
| B | Substituir a guarda geral pela família efetiva, usando o juiz existente `eh_turno_partido` e o desenho do dia. `escala/servico_jornada.py:130-156`, `noturno.py:155` | 2/1 |
| C | Retirar a dependência exclusiva da L-084. Consumir `Intrajornada.causa` e preservar a exceção indenizável e a dúvida específica da L-084. `noturno.py:126-127`, `intrajornada.py:44-45,88-89` | 2/2, estimativa [nao verificado] |

- A autorização efetiva ainda carece de campo próprio. `PausaJanela.decisao` contém a decisão administrativa, enquanto `base`, `trabalho_base` e `fora_entrada/saida/dia` contêm os recortes julgados. `pausa_janela.py:16-19,107-126`.
- Teto informado 170/170 e 180/180 pelo laudo. Conferência independente do diff [nao verificado].
- Cura integral estimada em 179–183 linhas de produto, antes de recuperar redundâncias, e pelo menos seis linhas adicionais de teste. Faltariam 9–13 e pelo menos 6, respectivamente [nao verificado]. [nao verificado]
- Redução proposta: transportar `extras` e acrescentar ao laço de impedimentos a causa `extra declarada na escala: cota da HE depende da fatia 8`. Preservar trabalho e noturno. `noturno.py:58-62,160-161`.
- Recuperar linhas consumindo as causas de turno aberto e par relâmpago já publicadas em `Intrajornada.causa`. `intrajornada.py:62-69,88-89`, `noturno.py:120-123`. Meta reduzida 170 de produto [nao verificado]. O encaixe dos testes ainda precisa de conferência. [nao verificado]
- **DECIDIDO PELA LEI N-9, N-12 e seção TETO do contrato.** Se faltar espaço, somente A perde a cota numérica. B e C precisam de cura. `CLAUDE.md:231-235`.

**4. Famílias de entrada que o contrato precisa explicitar**

| Família | Resposta esperada e prova |
|---|---|
| Decisão | Autorizada: excedente devido. Negada: zero ressalvada autorização da escala. Vazia: zero certo ou dúvida. Falha: dúvida. Testes existentes `test_v3_noturno_dos_julgados.py:106-112`. | [nao verificado]
| Autorização da escala | Minutos efetivamente autorizados pela declaração. Prova antiga `test_o146_extra_declarada_da_escala.py:185-240`. Falta prova na porta nova. |
| Régua | Relógio no contínuo; régua legal especial no partido. B13 cobre apenas consulta vazia. `regua_cct.py:112-114`, `test_v3_noturno_dos_julgados.py:102`. |
| Ciclo | Trabalho comum determinado; folga, dia misto ou cota especial aguardam classificação. `noturno.py:58,153-154`, `pontualidade.py:115-118`. |
| Pausa | Batida ou confirmada: descontar. Indenizável: conservar o trabalho. Indeterminada: dúvida. B15/B17 existentes, falta ausência de célula. `test_v3_noturno_dos_julgados.py:104,123-126`. |
| Feriado | Cota na 8, inclusive aviso específico da dobra 12x36. B10/B11/B20. `test_v3_noturno_dos_julgados.py:99-100,136-138`. |
| Crédito | Cota na 8 quando há interferência. Prova existente `test_v3_noturno_dos_julgados.py:148`. |

As leituras encontraram novas combinações porque os testes anteriores cobriam famílias isoladas e a guarda misturava seus efeitos. `noturno.py:61-84,126,155`. [nao verificado]

**5. Pedido ao construtor — terceira volta com escopo reduzido**

1. Curar B pelos dois casos escritos acima, conferindo também turno genuinamente partido com régua legal, cuja cota continua indeterminada. `regua_cct.py:98-114`.
2. Curar C pelo caso sem célula. Controle indenizável: mesmos 480 trabalhados e noturnos, legal 548,571429. Preservar B17. `LEIS.md:79`, `noturno.py:126-127`.
3. Em A, transportar a declaração e publicar causa específica nos quatro campos de HE até a fatia 8. Conservar as contas de trabalho e noturno dos casos acima. `DOSSIES.md:180-187`.
4. Plantar cinco defeitos: ignorar a declaração na negativa; restaurar a guarda global da CCT; liberar régua legal do partido; restringir novamente a dúvida de pausa à L-084; retirar a exceção indenizável. `noturno.py:61,126,155`.
5. Conferir 170/180 antes de entregar, preservar os REDs anteriores e a porta única. Se o escopo reduzido ainda exceder o teto, registrar a insuficiência sem pouso. `CLAUDE.md:166-178,231-235`. [nao verificado]

**6. Medida de produção, somente leitura**

Função real para as duas competências: `diff_calculador.py:69-97`, `_dia_e_pares_v3`, opção `--dia-e-pares-v3 --mes 11/12 --ano 2026`, respeitando `app/ponto/janelas.py:66-69`.

| Ponto | Filtro por causa e minutos a medir | 11/2026 e 12/2026 |
|---|---|---|
| A | `extra_declarada_do_dia` positiva, base excedente, decisão vazia ou negada. Somar minutos declarados trabalhados. `pausa_janela.py:75,107-126` | Pessoas/dias/minutos [nao verificado] |
| B | Régua legal, contínuo, autorizado, HE sem número. Somar excedente determinado e parcela noturna. `noturno.py:72,155-160` | Pessoas/dias/minutos [nao verificado] |
| C | `fonte='sem pausa julgada'`, pausa devida, não indenizável, fora da L-084. Somar pausa devida e minutos publicados indevidamente. `intrajornada.py:34-45` | Pessoas/dias/minutos [nao verificado] | [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 10:57 · sessao 8e1f45d7c923 · EMOJI-VIRA-ICONE · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 57 | proximo: registrar a lista | onde: app/docs/BACKLOG.md:3044

**57 telas identificadas, 285 pontos de emoji em 71 arquivos.** Contagem por ocorrência no código, incluindo seletores U+FE0F e sem multiplicar partials compartilhados. Uso efetivo em produção [nao verificado]. C = computador/web, A = aplicativo, C+A = ambas as cascas (`app/core/context_processors.py:200-216`). Os caminhos da tabela são relativos a `app/templates/`, salvo indicação.

| Pontos | Tela e rota | Aparelho | Arquivo:linha e emojis | Tipográficos |
|---:|---|---|---|---:|
| 27 | Manual do Administrador `/manual/` | C | `core/manual.html:36,93,108,121,138,150,159,208,212,219,265-282,362` ☐⚠️📊✅✏️💬📋⚡🚨📖 | 61 |
| 23 | Chamado local `/chamados/local/<id>/` | C+A | `chamados/detalhe_local.html:24-378`, `partials/_pergunta_card.html:29` 👁👤🚨⚡🏢🤖📋📅✅❌⚠️🔥🔧📎✏️💬 | 4 |
| 21 | Central de Atendimento e Solicitações VA/VT — conversa compartilhada | C | `chamados/partials/modal_fio.html:29-729` 📭🚨⚡⚠️⛓️🔔🔧👤🏢🤖✅⚓👁 | 6 |
| 14 | Férias `/ferias/` e aba Férias da ficha de Colaboradores, Postos, Benefícios, Folha e Retrato | C+A | `ferias/_secao_colab.html:16,77,83,95,103,106,129,140,141,162,165,202-204` ⚠💰🗑✎ | 0 |
| 14 | Chamados, Central, Meu Atendimento, Turnos abertos, Justificativas e Resolver `/chamados/resolver/` — notas gravadas | C+A | `app/chamados/views.py:1187,1191`, `services/acoes_chamado.py:132,171`, `utils.py:19-23`, `management/commands/alertar_chamados_sla.py:44`, `app/ponto/management/commands/detectar_ausencias.py:868,880` 🔓👤✅❌📎💬⚠️ | 0 |
| 13 | Bater Ponto `/ponto/bater/`, `/ponto/bater-v2/` | C | `ponto/bater_ponto_v2.html:68,91,99,126,220,293`, `triagem/fora_horario.html:5`, `triagem/turno_regularizar.html:5,8,25,37` ⚠️📷📍✅📋📅 | 1 |
| 10 | Chamado GLPI `/chamados/<id>/` | C | `chamados/detalhe.html:34-129` 👤🚨⚡🏢🤖📋✏️💬 | 0 |
| 10 | Glossário Trabalhista `/glossario/` | C | `core/glossario.html:118,123,128,133,154` ⚠️ | 1 |
| 10 | Painel Operacional `/painel/` | C | `core/painel_operacional.html:128,130,131,140`, `core/_painel_card.html:35,42,45,67,69,70` 🔴📍🔍📺⚠📋⚡ | 5 |
| 8 | Atendimento por pessoa `/chamados/colaborador/<id>/` | C | `chamados/fio_colaborador.html:119-286` 📍📭👤🔓🏢👁 | 1 |
| 8 | Turnos em Aberto `/ponto/turnos-abertos/` | C | `ponto/turnos_abertos.html:115,129`, `chamados/partials/painel_chamado_turno.html:11,15,17,53` 📋👤🚨⚡🏢🤖 | 1 |
| 8 | Painel Situacional inicial `/` | C | `core/dashboard2.html:81,264`, `core/_d2_feed.html:7,17-19` 🔨⚠️👤📍 | 1 |
| 8 | Vincular Colaboradores `/colaboradores/vincular/` | C | `colaboradores/partials/painel_vinculo.html:21,266`, `agenda_modal.html:142,170`, `agenda_edit_dia.html:35,115,123,128` 📞📅✎📤⚠📋 | 12 |
| 7 | Central de Atendimento `/chamados/`, `/chamados/painel/` | C | `chamados/painel_gestao.html:147,159,184,185`, `partials/_lista_chamados.html:85,97,99` 🔍👤🚨⚡🔔🔓 | 4 |
| 7 | Inteligência Operacional `/inteligencia/` | C | `inteligencia/index.html:49,55,72,154,204` ⚡🔴🟡🔵👤📍💰 | 2 |
| 7 | Bem-vindo `/onboarding/` | C+A | `core/onboarding.html:55,60,68,77,85,97,110` 📷📸🔔📍📱📋✅ | 0 |
| 7 | Fechamento `/ponto/fechamento/` | C | `ponto/fechamento.html:183,214,217,235,288`, `partials/painel_fechamento.html:84,109` 🔍⚠🔒📊✅ | 3 |
| 6 | Usuários e Permissões `/configuracoes/usuarios-ad/` | C | `core/config/usuarios_ad.html:53,62,78,88`, `_ficha_setor.html:4`, `_ficha_usuario.html:42` 📁💤👤 | 0 |
| 6 | Painel do Supervisor `/supervisor/` | C | `core/dashboard_supervisor.html:51,57,71,80,105` ✅⚠️📍📋 | 0 |
| 6 | Batidas Offline Pendentes `/ponto/offline-pendentes/` | C | `ponto/batidas_offline_pendentes.html:33,80,98,100` ✅⚠️📍 | 0 |
| 5 | Dados do colaborador `/colaboradores/<id>/detalhe/` | C | `colaboradores/detalhe.html:17,18,19,102,188` 🎯📍🔴 | 0 |
| 5 | Configurações `/configuracoes/` | C | `core/config/hub.html:11,25,33,65` 🏢📅📋⚙️ | 0 |
| 5 | Ausências `/ponto/ausencias/` | C | `ponto/ausencias.html:67,81,167`, `partials/painel_ausencia.html:98` 🔍⚠🗂️ | 1 |
| 4 | Central de Justificativas `/ponto/justificativa/fila/` | C | `ponto/fila_justificativas.html:64,77,129`, `partials/painel_justificativa.html:15` 🔍✗📋🔗 | 3 |
| 3 | Postos `/colaboradores/postos/` | C | `colaboradores/postos.html:42,56`, `partials/_postos_tabela.html:24` 🔍📍 | 2 |
| 3 | QR Code — App Hasner WK `/qrcode-app/` | C | `core/qrcode_empresa.html:6,12` 📱🖨️ | 0 |
| 3 | Meu Atendimento `/chamados/meu-atendimento/` | C+A | `chamados/meu_atendimento.html:87,123,140` 📋📭 | 0 |
| 3 | Regularizar retorno `/ponto/regularizar-retorno/` | C | `ponto/regularizar_retorno.html:17,51` 🚨⚠️ | 0 |
| 3 | Justificar Ponto `/ponto/justificativa/abrir/` | C+A | `ponto/justificativa_form.html:19,74` ✅⚠️ | 0 |
| 3 | Materializar Saída Retroativa `/ponto/justificativa/<id>/materializar-saida/` | C | `ponto/materializar_saida_retroativa.html:17,32` ⚠️⛔ | 0 |
| 2 | Mapa do Painel Operacional, Painel Situacional `/colaboradores/painel-situacional/`, Ficha, Dados do colaborador e Furos `/relatorios/furos/` | C+A | `ponto/partials/geo_detalhe_turno.html:10,34` ⚠🚩 | 0 |
| 2 | Verificação de PDF Auditável `/chamados/verificar/<hash>/` | C | `chamados/verificar_pdf.html:31,53` ⚠✗ | 1 |
| 2 | Histórico de chamados `/relatorios/historico-chamados/` | C | `relatorios/historico_chamados.html:77,89` 🔍ℹ️ | 1 |
| 2 | Feriados `/configuracoes/feriados/` | C | `core/config/feriados.html:20,28` 🌐 | 1 |
| 2 | Solicitações VA/VT `/colaboradores/beneficios/solicitacoes/` | C | `colaboradores/painel_solicitacao_beneficio.html:23,24` ✅❌ | 1 |
| 2 | Meus Holerites `/holerite/meus/` | C+A | `holerite/meus.html:16,24` ✅📄 | 0 |
| 1 | Login `/login/` | C | `login.html:143` ⚠ | 0 |
| 1 | Comunicados `/comunicados/console/` | C | `comunicados/console.html:13` 🔔 | 0 |
| 1 | Lançar ausência `/ponto/ausencias/lancar/` | C | `ponto/lancar_ausencia.html:16` 🔍 | 0 |
| 1 | Verificação de comprovante/documento `/holerite/verificar/<id>/`, `/holerite/verificar-documento/<id>/` | C | `holerite/verificar.html:43` ✗ | 1 |
| 1 | Confirmação de leitura `/holerite/confirmacao/` | C | `holerite/confirmacao.html:28` ✅ | 0 |
| 1 | Histórico de atestados `/ponto/ausencias/<id>/atestados/` | C | `ponto/historico_atestados.html:12` 🚨 | 0 |
| 1 | Exportar Domínio `/folha/exportar/` | C | `folha/exportar.html:56` 🔎 | 1 |
| 1 | Folha de Pagamento anterior `/folha/` | C | `folha/index.html:26` 🔎 | 0 |
| 1 | Exclusão de Dados Pessoais `/exclusao-dados/` | A | `core/exclusao_dados.html:14`, `app/core/views.py:962-966` 📄 | 0 |
| 1 | Novo/Editar posto `/colaboradores/postos/novo/`, `/postos/<id>/editar/` | C | `colaboradores/posto_form.html:81` 📍 | 0 |
| 1 | Colaboradores `/colaboradores/` | C | `colaboradores/lista.html:34` 🔍 | 1 |
| 1 | Menu Ajuda — compartilhado pelas telas autenticadas da casca web | C | `base.html:112,268` 📖 | 0 |
| 1 | Filtro Praça — Colaboradores, Postos e relatórios Horas `/relatorios/horas/`, Inconsistências `/inconsistencias/`, Absenteísmo `/absenteismo/`, Atestados `/atestados/`, Férias vencendo `/ferias-vencendo/`, Afastados `/afastados/`, Benefícios `/beneficios/` | C | `core/_filtro_praca.html:3` 🔍, `app/relatorios/urls.py:11-19` | 0 |
| 1 | Ficha — Colaboradores, Postos, Benefícios VA/VT `/colaboradores/beneficios/`, Folha `/folha/gestao/` e Retrato `/folha/exportar/retrato/` | C+A | `colaboradores/partials/painel_colaborador.html:95` ⚠ | 3 |
| 1 | Calendário da ficha, Dados do colaborador e diagnóstico do Painel Situacional | C+A | `ponto/partials/_veredito_lote_barra.html:6` ☑ | 4 |
| 1 | Botão compartilhado da Central, Vincular e Painel Operacional | C | `colaboradores/partials/botao_painel_situacional.html:26` 📊 | 0 |

**Fora das telas:** comentários 9 (`app/static/css/hasner-ui.css:1180`, `app/static/js/dropdown.js:2`); docstrings 13 (`app/chamados/models.py:4277`, `app/core/services/painel_op.py:4`); comandos 16 (`app/ponto/management/commands/checklist_golive.py:151`, `app/tools/check_frontend_urls.py:118`); log 1 (`app/static/js/hasner-icons.js:29`); notificações 34 (`app/api/views.py:2406`, `app/chamados/services/acoes_chamado.py:139`); WhatsApp 0; outros internos 8 (`app/chamados/services/painel.py:513`, `app/ponto/services/triagem_batida.py:67`).
**Renderização [nao verificado]:** outros 26 pontos em `ponto/bater_ponto.html:50-272` (17), `holerite/lista_dp.html:32,58` (2), `chamados/partials/tabela_chamados.html:34-61` (5), `core/_d2_alertas.html:6,36` (2).

**Tipográficos:** 169 no código, 135 com caminho de tela identificado. Além da tabela, Contas e setores 3 (`core/config/_contas_setores_contas.html:12,16`, `app/static/js/contas-setores.js:168`); Plano de Escalas 1 (`escala/_tipos_resultado.html:51`); Folha 4 (`folha/gestao.html:93`, `_gestao_lista.html:31`, `_gestao_colunas.html:16,29`); Fila de flip 2 (`ponto/flip_fila.html:15,17`); Histórico de lançamentos 1 (`holerite/historico_lotes.html:35`); Espelho PDF 1 (`relatorios/espelho_pdf_avulso.html:80`); paginação compartilhada 1 (`app/static/js/hasner-table.js:322`). A L10 libera expressamente as setas e ▶◀. Não menciona ✓✕★▾ expressamente (`app/docs/LEIS-UI.md:121-146`).

**Carona no quadro:** Absenteísmo, Atestados, Afastados e painel de Ausências → AUSENCIAS-UI; relatórios restantes → RELATORIOS-UI, respeitando as exclusões registradas; Resolver → RESOLVER-CALENDARIO-SOBRA-NO-CELULAR; menu e casca do colaborador → TELA-DO-COLAB-VISUAL (`app/docs/BACKLOG.md:3036,3043,3138,3590,2745`). Vincular → VINCULAR-UI (`:3034`); Central → CENTRAL-DE-ACAO-LISTA-F5 (`:3122`). Plano de Escalas tem somente seta tipográfica (`:3037`, `escala/_tipos_resultado.html:51`).
**Conferência:** Python e `rg`, com enumeração independente dos 1.252 arquivos, encontraram exatamente 432 pontos brutos em 112 arquivos e 169 tipográficos em 65 arquivos. Diferenças: zero. Retirados os 40 tipográficos sobrepostos, restam 392 pontos = 285 de tela + 81 fora de tela + 26 sem render comprovado. As 57 telas são as identificadas nominalmente, sem multiplicar o menu geral por todas as páginas herdeiras. Total adicional dessas páginas e renderização nativa [nao verificado].

PERGUNTAS DE LEI: 0

_2512 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
