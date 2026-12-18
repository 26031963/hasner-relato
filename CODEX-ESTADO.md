# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 13:50** · publicado em **18/12/2026 13:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 13:50 · sessao f102ca76f3e8 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: redesenhar | onde: app/ponto/motor_calculo_v2.py:1739

## 0. Decisão do LAÇO (c)

**DECIDIDO PELA LEI L-001, L-002, L-084 e CLAUDE.md:164-180: REDESENHAR | contestavel.**

O disparo procede. Os dois verificadores apontam `motor_calculo_v2.py` e a contagem passou de dois para quatro bloqueios. Entre eles, x_5 restringiu expressamente o comportamento autorizado nos dias L-084 à conservação do resultado da main. `x_2_laudo_c64.md:1`, `x_1_laudo_c71.md:1`, `x_5_aval_l084.txt:2`, `CLAUDE.md:212-225`. [nao verificado]

O redesenho deve concentrar a classificação da jornada na origem, conservar as fórmulas anteriores para a jornada recusada pela L-084 e retirar as alterações de precedência da ata que excedem o aval. A cura atual espalhou a exceção pelos consumidores e introduziu divergências entre o dia geométrico e o dia pago. `app/ponto/motor_calculo_v2.py:1688,1739,2118,2412,2954-2986`, `app/ponto/turnos.py:1811-1819`.

**QUANTO AFETA:** o dado entregue contém a medida anterior de 15 dias/814 minutos de pausa parcial e o caso de origem de col1023. A partição desses minutos pela L-084, a incidência individual dos novos bloqueios e a medida por competência permanecem [nao verificado]. A decisão de desenho é contestável até a medida exigida pelo corte do LAÇO. `x_5_aval_l084.txt:2-3`, `app/docs/CORTES.md:706`.

### Conferência individual dos bloqueios

| Bloqueio | Verdade no código | Origem | Alcance produtivo | Dinheiro | Destino |
|---|---|---|---|---|---|
| B1 — releitura v3 | Sim | Novo | Releitura em memória, sem chamador produtivo identificado | +30 trabalhados no controle | Saldo O280 |
| B1 — pontualidade | Sim | Novo | Porta de fechamento existente | Pode pagar a mais | Bloqueia |
| B1 — mínimo nominal | Sim | Novo | Cadastro e fechamento existentes | Pode indenizar a mais e reduzir HE | Bloqueia |
| B2 | Sim, parcialmente | Repetições antigas, integração nova incompleta | Motor produtivo | Repetição idêntica sem efeito monetário próprio | Bloqueia a entrega |
| B3 | Sim | Nova guarda sobre herança antiga | Porta produtiva sem ata | Pode pagar HE a mais | Bloqueia |
| B4 | Sim | Nova precedência, perda por `or None` preexistente | Porta da ata e fechamento | Pode pagar a menos ou alterar a atribuição | Bloqueia enquanto permanecer o delta |

Fundamentação e ressalvas de cada classificação a seguir.

### B1a — Releitura v3

- **(a)** Procede. A main media os segmentos internos novamente. A candidata pula essa medição quando `intra_devida` contém zero. No controle de 330 minutos brutos com 30 de pausa interna, a main v3 obtém 300 trabalhados; a c71 conserva 330 do v2. `app/ponto/calculador/periodo.py:307-358,747-763`, `app/ponto/tests/test_intervalo_pre_assinalado.py:744-758`, x_3, lado removido de `app/ponto/calculador/periodo.py:747`.
- **(b)** A divergência nasceu da guarda introduzida pela obra. `app/ponto/calculador/periodo.py:747`.
- **(c)** A busca estática de chamadores de `reler` encontrou a bateria de testes. A porta de lavra do calculador usa `rubricas_por_dia`. `app/ponto/tests/test_o280_bateria_da_lei.py:3629`, `app/ponto/services/fechamento.py:1513-1517`. Chamador produtivo dinâmico [nao verificado].
- **(d)** Há diferença de +30 minutos trabalhados em memória. Gravação financeira por essa releitura [nao verificado].
- **(e)** Segue para a O280, com seu esmeril O287. Retirar da candidata a alteração específica que quebra a equivalência com a main nesse controle. `app/docs/BACKLOG.md:1762,1770`, `CLAUDE.md:166-174`.

### B1b — Pontualidade

- **(a)** Procede. A Zona 5 escolhe os períodos correspondentes aos marcos de cada bloco. A guarda diária retorna zero antes de avaliar esses marcos. `app/ponto/motor_calculo_v2.py:2412-2416,3518-3573`.
- **(b)** A guarda diária é nova. A main julgava as duas pontas do período pelos marcos recebidos. x_3, lado removido de `app/ponto/motor_calculo_v2.py:2238,3366`.
- **(c)** Alcança a produção pelo fechamento e pelo motor Partido. `app/ponto/services/fechamento.py:397-418`, `app/ponto/motor_calculo_v2.py:3463,3570`. Execução da geometria adversarial com ata real [nao verificado].
- **(d)** Paga a mais quando elimina atraso ou saída antecipada que sobreviveriam ao teto L-093. Esses descontos alimentam o mensal. `app/ponto/motor_calculo_v2.py:1320-1342`, `app/ponto/services/fechamento.py:1268-1269`.
- **(e)** Bloqueia. A obra deve conservar a pontualidade da main no recorte autorizado. A revisão geral do marco L-084 permanece na fila da MOTOR. `x_5_aval_l084.txt:2`, `x_4_aval_1135.txt:1`, `app/docs/BACKLOG.md:2538`.

### B1c — Mínimo nominal

- **(a)** Procede. A leitura antiga sem data consultava `pausas_do_dia(date.today())`, somava as pausas quando havia mais de uma e, nos demais casos, lia o primeiro par escalar. A candidata soma todas as pausas nominais. `app/ponto/juiz_batida.py:136-161`, x_3, lado removido de `app/ponto/juiz_batida.py:134`.
- **(b)** A mudança nasceu nesta obra. O `minimo_main` recebe o nominal já alterado. `app/ponto/motor_calculo_v2.py:939-943,2123-2145`.
- **(c)** O override diário pode excluir a segunda pausa nominal, e o cadastro passa pelo `save()` com `full_clean()`. `app/escala/models.py:290-317,335-354,676-703,920-934`. Ocorrência concreta na frota [nao verificado].
- **(d)** Pode indenizar a mais. A indenização maior também pode elevar o limite de HE e reduzir a HE paga. `app/ponto/motor_calculo_v2.py:1975-2013,2142-2145`, `app/ponto/services/fechamento.py:1271`.
- **(e)** Bloqueia. Restaurar a leitura sem dia da main para o contrato legado e conservar a leitura explícita da jornada para a regra nova. A mudança geral do nominal já tem registro próprio. `app/docs/BACKLOG.md:2953`.

### B2 — Julgamento único incompleto

- **(a)** Procede quanto à mesma pergunta repetida. A alimentação grava somente a resposta positiva. A janela e a tolerância podem perguntar novamente. O CE volta à janela sem entregar as bordas já julgadas. `app/ponto/motor_calculo_v2.py:1688-1692,1761-1769,2412-2416,4019`.
- **(b)** A main já continha julgamentos por par e por dia, além da segunda leitura da entrada no CE. A novidade é a classificação antecipada que conserva apenas os positivos. x_3, lado removido de `app/ponto/motor_calculo_v2.py:1732,3848`.
- **(c)** Alcançável pelo CE e Comercial usados no fechamento. `app/ponto/motor_calculo_v2.py:3765,4019-4024`, `app/ponto/services/fechamento.py:397-418`.
- **(d)** Repetir uma comparação idêntica e pura conserva seu resultado monetário. A segunda passagem pelo clipador pode republicar a acusação acima do teto. `app/ponto/motor_calculo_v2.py:2357-2373,1845-1855,4020`.
- **(e)** Bloqueia pelo contrato de integração do juiz único. Comparações de blocos com marcos efetivamente diferentes devem continuar existindo. `app/docs/LEIS.md:60,118`, `CLAUDE.md:164-180`.

### B3 — Herança libera a janela de outro dia

- **(a)** Procede. `_dia_do_turno_do_par` entrega o dia geométrico, mas o retorno antecipado da janela consulta `dia_jornada`, que pode ter sido herdado. `app/ponto/motor_calculo_v2.py:1033-1048,1737-1741,2891-2897`.
- **(b)** A herança existia na main. A guarda que cruza as duas respostas é nova. x_3, lado removido de `app/ponto/motor_calculo_v2.py:1717,2685`.
- **(c)** Existe caminho produtivo sem célula e sem ata aceita. O fechamento apura a fatia e o vínculo entrega os marcos por dia. Com ata aceita, a guarda da linha 2891 impede o contraexemplo específico. `app/ponto/services/fechamento.py:285-333,397-418`, `app/escala/models.py:1245-1275`, `app/ponto/motor_calculo_v2.py:2890-2897`.
- **(d)** No contraexemplo de x_1, a dispensa indevida pode conservar 60 minutos anteriores ao marco do segundo dia. Na agregação comercial proposta no RED abaixo, são 60 minutos adicionais de HE. `app/ponto/motor_calculo_v2.py:1739,1840-1855,3864-3874`. Execução e incidência na frota [nao verificado].
- **(e)** Bloqueia pela L-097 e por regressão da volta. A revisão estrutural da herança pertence à MOTOR-LE-O-TURNO. `app/docs/LEIS.md:117`, `app/docs/BACKLOG.md:2538`.

### B4 — Precedência da ata

- **(a)** Procede. A c71 reserva as batidas antes de verificar a L-084. A ata recusada pela L-084 pode impedir a reivindicação seguinte. `app/ponto/turnos.py:1811-1823`.
- **(b)** Na main, o descarte L-084 ocorria antes de `_dias` receber a ata. O `or None` já existia, mas agora pode receber um dicionário vazio contendo recusas. x_3, lado removido de `app/ponto/turnos.py:1708`, `app/ponto/motor_calculo_v2.py:555`.
- **(c)** A porta real do fechamento fornece os papéis ao pareador e conserva as recusas no contexto do ato. A perda no pareador existe, mas a leitura direta de `periodos_do_dia` ainda pode recuperar a recusa nesse contexto. `app/ponto/services/fechamento.py:398-418`, `app/ponto/juiz_batida.py:254-261,397-400`, `app/ponto/turnos.py:1510-1511`. Geração efetiva da ordem inversa das atas na frota [nao verificado].
- **(d)** Pode perder o par da segunda ata, pagando a menos. O efeito depende dos papéis gravados, da geometria remanescente e da atribuição de jornada. `app/ponto/motor_calculo_v2.py:677-755`, `app/ponto/adaptador_motor.py:54-79`. Valor financeiro efetivo [nao verificado].
- **(e)** Bloqueia enquanto permanecer a alteração. Restaurar a precedência da main. A classe ata versus pausa em L-084 deve ser registrada em ATA-X-TURNO-PAUSA, conforme o item 3 do aval. `x_5_aval_l084.txt:4`, `app/docs/BACKLOG.md:1930`.

## 1. Os 90 minutos de HE do quesito 4

**São consequência da regra já decidida.**

O aval x_6 item 2 manda descontar a parte alcançada da pausa e apurar o excedente pela regra normal da HE. O aval x_4 restringe a obra MOTOR. O x_5 protege os dias L-084, cuja condição exige as duas pontas a mais de 180 minutos. `x_6_aval_0900.txt:1`, `x_4_aval_1135.txt:1`, `x_5_aval_l084.txt:2`, `app/docs/LEIS.md:118`.

| Medida | Main | Regra decidida |
|---|---:|---:|
| Minutos dentro da janela | 480 | 480 |
| Pausa descontada | 0 | 30 |
| Trabalhado | 480 | 450 |
| Indenização | 120 | 0 |
| Limite de HE | 480 | 360 |
| HE paga | 0 | 90 |
| Fora da janela | 60 | 60 |

Fontes da conta: `app/ponto/tests/test_intervalo_pre_assinalado.py:780-791`, `app/ponto/motor_calculo_v2.py:1975-2013,2176-2201,3864-3874`, x_3, lado removido de `app/ponto/motor_calculo_v2.py:3506`.

A HE de 90 está dentro da janela. Os 60 minutos de ponta permanecem fora dela. `app/ponto/motor_calculo_v2.py:3711-3720,3864-3874`.

**Cadastro:** a pausa além do fim deve ser recusada na origem pela MENOS-E-MAIS. A validação dos horários escalares já impõe a geometria interna da pausa. O caminho de `horarios_por_dia` verifica presença e piso, mas permite a classe de geometria examinada. `app/escala/models.py:625-670,676-703,762-770`, `CLAUDE.md:175-180`.

Para esta fatia, o aval manda medir os cadastros existentes e entregar a lista ao admin. Uma futura correção da validação deve aproveitar `TipoEscala.clean` e sua guarda de geometria. `x_6_aval_0900.txt:1`, `app/docs/LEIS.md:124`. Quantidade desses cadastros nos 45 colaboradores [nao verificado].

## 2. Forma da cura

A L-084 participa dos seis sítios indicados.

| Sítio | Referência |
|---|---|
| Alimentação das bordas | `app/ponto/motor_calculo_v2.py:1671-1698` |
| Janela | `app/ponto/motor_calculo_v2.py:1737-1769` |
| Tolerância | `app/ponto/motor_calculo_v2.py:2412-2416` |
| Segunda leitura do CE | `app/ponto/motor_calculo_v2.py:4019` |
| Calculador, pela mesma régua e pela releitura | `app/ponto/calculador/regras.py:113,274`, `app/ponto/calculador/periodo.py:747` |
| Ata | `app/ponto/turnos.py:1818-1819` |

Além deles, a grade consulta o predicado e o fechamento do turno contém a comparação antiga. `app/escala/utils.py:641`, `app/ponto/turnos.py:1450`.

### Ponto de origem

`app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes`, na preparação das bordas cruas, depois da atribuição e antes da janela e da pausa. `app/ponto/motor_calculo_v2.py:2954-2986`.

Ali já existem as bordas ordenadas e a saída posicional fornecida pelo juiz. A rotina `_alimentar_l084_do_dia` pode publicar a resposta completa, inclusive **False** e a ausência de elementos para julgar. `app/ponto/motor_calculo_v2.py:1671-1698,2971-2982`.

O desenho deve distinguir a pergunta diária das perguntas legítimas sobre marcos próprios de um período. Um booleano diário usado indiscriminadamente voltaria a eliminar a pontualidade da Zona 5. `app/ponto/motor_calculo_v2.py:3518-3573`.

### O que sai

1. A guarda da janela pelo dia pago. A janela consome a resposta relativa às bordas e aos marcos da sua origem geométrica. `app/ponto/motor_calculo_v2.py:1737-1739`.
2. O retorno diário indiscriminado da tolerância. As comparações idênticas reutilizam a resposta, inclusive negativa. Os blocos com marcos próprios conservam o julgamento legado. `app/ponto/motor_calculo_v2.py:2412-2416,3570`.
3. A nova leitura da janela no CE. A entrada efetiva já foi carimbada no cálculo anterior, e a publicação da chegada acima do teto pertence ao clipador. `app/ponto/motor_calculo_v2.py:1845-1855,3346-3351,4019-4024`.
4. A reserva tardia da ata, o conjunto `reivindicadas` introduzido para ela e o sexto elemento de `_dias`. Restaurar a ordem antiga usando o mesmo `_cadastro_nao_descreve`. `app/ponto/turnos.py:1710-1720,1741-1744,1811-1823`.
5. A substituição do mínimo nominal legado e a alteração da releitura v3 no dia recusado. `app/ponto/juiz_batida.py:154-161`, `app/ponto/motor_calculo_v2.py:2123-2130`, `app/ponto/calculador/periodo.py:747`.

Esse desenho resolve a causa de B2/B3 e permite retirar as regressões de B1/B4. A quantidade final de linhas e a equivalência integral com a main dependem do diff e dos REDs da c72 [nao verificado].

**Limite do escopo:** preservar D1, a publicação do dia já reconhecido necessária à pausa, conforme x_7. A reforma geral da precedência, do pareamento e da herança é matéria das obras existentes ATA-X-TURNO-PAUSA e MOTOR-LE-O-TURNO, respeitando a fatia 1/N de x_4. `x_7_clausulas.md:11-13`, `x_4_aval_1135.txt:1`, `x_5_aval_l084.txt:4`, `app/docs/BACKLOG.md:1930,2132,2538`.

## 3. Sonda somente leitura

A sonda abaixo usa a porta real de fechamento, o universo oficial e as janelas por empresa. Compara a c71 com quatro alterações isoladas em memória e uma variante específica da recusa vazia. Mede B2 pela repetição da pergunta negativa idêntica.

Os deltas são **c71 menos contrafactual**, em minutos. Cada rubrica é apresentada separadamente. Os contrafactuais isolam os defeitos examinados, conforme os hunks removidos de x_3. A incidência financeira integral contra a main exige o DIFF oficial. `app/ponto/services/fechamento.py:505-568,648-676,1383-1389`, `app/docs/LEIS.md:159`.

Execução da sonda [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import datetime
import inspect
import logging
from collections import Counter, defaultdict
from textwrap import dedent
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction

import ponto.motor_calculo_v2 as m
import ponto.turnos as t
from ponto.janelas import janela_fechamento
from ponto.services import dia_pago
from ponto.services.fechamento import (
    universo_da_competencia,
    recalcular_fechamento_mes,
)

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('exige transacao propria')

ANO = 2026
COMPS = (10, 11, 12)
MB = m.MotorBase
loc = m.localizar

real_mes = MB.calcular_mes
real_f = recalcular_fechamento_mes
real_p = m._periodos_pelo_marco
real_juiz = MB._cadastro_nao_descreve
real_alimenta = MB._alimentar_l084_do_dia
real_janela = MB._janela_do_dia
real_tolerancia = MB.aplicar_tolerancia
real_intervalo = MB._intervalos_da_jornada
real_ata = t.papel_por_minuto_da_ata
real_g = m.turnos_via_autoridade

# x_3, leitura nominal removida da main.
hoje = datetime.date.today()

def nominal_main(te):
    if te is None:
        return 0
    try:
        pausas = te.pausas_do_dia(hoje) or ()
    except Exception:
        pausas = ()
    def duracao(a, z):
        return ((z.hour * 60 + z.minute)
                - (a.hour * 60 + a.minute)) % 1440
    if len(pausas) > 1:
        total = sum(duracao(a, z) for a, z in pausas)
        if total:
            return total
    a = getattr(te, 'hora_inicio_intervalo', None)
    z = getattr(te, 'hora_fim_intervalo', None)
    if a and z:
        total = duracao(a, z)
        if total:
            return total
    return int(getattr(te, 'intervalo_duracao_min', None) or 0)

# Recompilação somente em memória. Recusa fonte diferente da c71.
def editar(funcao, substituicoes, adicionais=None):
    fonte = dedent(inspect.getsource(funcao))
    for antigo, novo in substituicoes:
        if fonte.count(antigo) != 1:
            raise RuntimeError('fonte divergente: ' + funcao.__name__)
        fonte = fonte.replace(antigo, novo, 1)
    globais = dict(funcao.__globals__)
    globais.update(adicionais or {})
    namespace = {}
    exec(compile(fonte, '<sonda-c71>', 'exec'), globais, namespace)
    return namespace[funcao.__name__]

guarda_pont = (
    "    if dia_jornada in getattr(self, "
    "'_l084_do_dia_acusado', ()):\n"
    "        return 0.0, 0.0\n"
)

pont_main = editar(real_tolerancia, [(guarda_pont, '')])

nom_main = editar(real_intervalo, [(
    'return max(self.intrajornada_cadastrada, '
    'piso_intervalo_art71(previsto))',
    'return max(nominal_main(self.escala), '
    'piso_intervalo_art71(previsto))',
)], {'nominal_main': nominal_main})

# B3: muda exclusivamente a chave da guarda antecipada.
jan_origem = editar(real_janela, [(
    "    if dia_jornada in getattr(self, "
    "'_l084_do_dia_acusado', ()):",
    "    if dia in getattr(self, "
    "'_l084_do_dia_acusado', ()):",
)])

# B4: recoloca o descarte antes da publicação em _dias.
guarda_ata = (
    "        if len(_dd) == 2 and "
    "_MB._cadastro_nao_descreve(_MB, *_dd):\n"
    "            continue\n"
)
ata_main = editar(real_ata, [
    (guarda_ata, ''),
    ('        _dias[_d] = ', guarda_ata + '        _dias[_d] = '),
])

# B4, efeito isolado da perda da recusa no pareador.
g_sem_perda = editar(real_g, [(
    'intra_max_s=motor.AUT_INTRA_MAX_S) or None',
    'intra_max_s=motor.AUT_INTRA_MAX_S)',
)])

MODOS = {
    'c71': None,
    'B1_pont': (MB, 'aplicar_tolerancia', pont_main),
    'B1_nominal': (MB, '_intervalos_da_jornada', nom_main),
    'B3': (MB, '_janela_do_dia', jan_origem),
    'B4': (t, 'papel_por_minuto_da_ata', ata_main),
    'B4_recusa_vazia': (m, 'turnos_via_autoridade', g_sem_perda),
}

# Rubricas independentes. As HE noturnas e de feriado
# são subconjuntos, portanto ficam fora da soma de HE.
CAMPOS = (
    'minutos_trabalhados',
    'minutos_atraso',
    'minutos_saida_antecipada',
    'minutos_intrajornada_indenizada',
    'minutos_extra_50',
    'minutos_extra_100',
    'minutos_fora_janela',
    'minutos_noturnos_legais',
    'intra_devida',
)

universo = set()
vistos = {modo: set() for modo in MODOS}
valores = {modo: {} for modo in MODOS}
exposicao = defaultdict(dict)
falhas = set()

def quadro(f, codigo):
    while f is not None and f.f_code is not codigo:
        f = f.f_back
    return f

def minutos(e, s):
    if e is None or s is None:
        return 0.0
    return max(0.0, (loc(s) - loc(e)).total_seconds() / 60)

def negar_lavra(*args, **kwargs):
    raise RuntimeError('tentativa de lavra')

def conferir_sitio(funcao, numero, trecho):
    linhas, inicio = inspect.getsourcelines(funcao)
    if trecho not in linhas[numero - inicio]:
        raise RuntimeError('sitio mudou: ' + funcao.__name__)

conferir_sitio(real_f, 1389, 'leitura[colab.pk]')
conferir_sitio(real_p, 677, 'periodos_do_dia')
conferir_sitio(real_ata, 1812, 'atas_recusadas.add')
conferir_sitio(real_janela, 1739, '_l084_do_dia_acusado')
conferir_sitio(real_tolerancia, 2412, '_l084_do_dia_acusado')

def rodar(me

[truncado em 20000 de 39968 caracteres]

## 18/12 13:46 · sessao 44b23ef5f640 · - · - · origem=Ronald (tmux)

**B1: três divergências procedentes, duas com alcance financeiro pela porta de produção.**

- **Releitura v3:** main recalculava a pausa interna; c71 pula quando `intra_devida=0` (x_3, `app/ponto/calculador/periodo.py:747-763`). O caso `14:40–23:00`, E08/S10:30/E11/S13:30, dá 330 trabalhados no v2 e 300 na releitura antiga, com indenização zero (`app/ponto/tests/test_intervalo_pre_assinalado.py:744-758`, `app/ponto/calculador/periodo.py:307-358`). Censo estático encontra `reler` somente na bateria, enquanto a lavra do oráculo usa `rubricas_por_dia` (`app/ponto/services/fechamento.py:1513-1517`). Sem alcance financeiro da releitura demonstrado, saldo para O280/O287 (`app/docs/BACKLOG.md:1762,1770`), conforme `CLAUDE.md:161-174`.
- **Pontualidade:** c71 introduziu retorno diário zero antes do julgamento do período (`app/ponto/motor_calculo_v2.py:2412-2416`). A Zona 5 fornece os marcos específicos de cada par (`app/ponto/motor_calculo_v2.py:3518-3573`). Se o teto L-093 permitir desconto, a candidata paga a mais por desconto omitido (`app/ponto/motor_calculo_v2.py:1320-1342`, `app/ponto/services/fechamento.py:1268-1269`). Bloqueia. O alcance preciso do contraexemplo abaixo pela ata real [nao verificado].
- **Mínimo nominal:** main consultava `pausas_do_dia(date.today())` e somava somente quando havia duas pausas (x_3, lado removido). C71 soma as nominais (`app/ponto/juiz_batida.py:154-161`, `app/ponto/motor_calculo_v2.py:939-943,2123-2145`). O override não herda a segunda pausa (`app/escala/models.py:290-317`). Cadastro real passa pelo `save/full_clean` (`app/escala/models.py:920-934`). Pode indenizar a mais, ou reduzir HE pelo limite acrescido (`app/ponto/motor_calculo_v2.py:1975-2013`). Bloqueia, impacto real [nao verificado].

**REDs**

- V3, reproduzir o caso c69 e chamar `reler`, exigindo 300 trabalhados, 30 desconto e I0. Mutante recoloca a guarda de `intra_devida` no dia L-084 (`app/ponto/calculador/periodo.py:747-763`).
- Partido, cadastro 08–12 +14–18, previsto 480, janela desligada. E03/S04/E09/S10/E14:30/S16/E20/S21:20. Bordas L-084, trabalho 290, Zona 5 main compara E09 e E14:30 com os marcos P1/P2, atraso bruto 90 e antecipada 240. Teto 190, rateio esperado atraso 51,82 e antecipada 138,18. Mutante reinstala guarda diária. Provar cadastro, ata e batidas pela porta real antes de afirmar o RED (`app/escala/utils.py:217-252,633-689`, `app/ponto/motor_calculo_v2.py:3518-3573,1320-1342`).
- Comercial, cadastro 14–23, pausas escalares 16–16:30 e 19–20, override para weekday do relógio de execução com pausa 16–17. E06/S13, previsto ≥420. Main I60 por piso e campo nominal de 30; candidata I90. HE0 em ambos. Mutante soma nominal no leitor sem data. Restaurar a semântica antiga de consulta sem data em `app/ponto/juiz_batida.py::intervalo_cadastrado`, preservando consulta diária explícita (`app/ponto/juiz_batida.py:136-161`, `app/ponto/motor_calculo_v2.py:2130-2145`). Execução [nao verificado].

**HE de 90 minutos:** decidida por x_6 item 2. O trecho de 30 minutos alcançado sai dos 480 da janela, previsto 360, HE50 de 90 e pendência de 60 (`app/ponto/tests/test_intervalo_pre_assinalado.py:780-791`). X_5 só exclui a pausa cadastrada em L-084, que exige ambas as pontas acima de 180 (`app/docs/LEIS.md:118`). O cadastro escalar já recusa pausa fora do turno (`app/escala/models.py:625-670`). HPD valida presença e piso, mas não geometria das pontas (`app/escala/models.py:594-623,676-703,762-770`). MENOS-E-MAIS manda trava na origem e aviso (`CLAUDE.md:175-180`), e x_6 manda lista do admin sem mecanismo novo.

Nenhuma pergunta de lei.

## 18/12 13:46 · sessao 526d75544705 · - · - · origem=Ronald (tmux)

**B4 procedente, regressão desta obra, bloqueando o pouso até a retirada do delta.** A main descartava a ata L-084 antes da reivindicação. A c71 reserva batidas mesmo quando silencia todos os papéis, podendo recusar a ata seguinte. `x_3`, hunk `turnos.py:1708`; `app/ponto/turnos.py:1710-1720,1741,1811-1823`.

O `or None` é anterior, mas a possibilidade de mapa vazio contendo recusas nasceu nesta obra. No fechamento, a recusa continua disponível no contexto do ato, embora se perca no pareamento. Portanto, a perda de recusa não é universal. `app/ponto/motor_calculo_v2.py:555,677`; `app/ponto/services/fechamento.py:404-418`; `app/ponto/juiz_batida.py:254-261,397-400`; `app/ponto/turnos.py:1510-1511`.

**RED pela porta real:** repetir a fixture c65 com vínculos contíguos, duração 60, marcos D−1 23:00–11:30 e D 03:00–08:00, batidas D 04:00 S e 08:00 S. A primeira ata tem deltas 300/210, a segunda 60/0. Confirmar ambas as atas, exigir publicação E/S e nenhuma recusa de D. A c71 pode deixar os dois S avulsos e negar a reposição pela ata, perdendo um par bruto de 240 minutos. Execução e resultado líquido [nao verificado]. `app/ponto/tests/test_intervalo_pre_assinalado.py:927-989,1164-1205`; `app/escala/utils.py:217-252,663-669,1094-1116`; `app/ponto/motor_calculo_v2.py:639,672,677,693`; `app/ponto/adaptador_motor.py:54-79`.

A flag da grade antiga é uma porta configurável, com default da nova grade. Incidência na frota [nao verificado]. `app/config/settings/base.py:160-166`; `app/escala/utils.py:2245-2251`.

**Cura de redução:** restaurar o descarte anterior à reivindicação, usando o predicado existente. Apagar `reivindicadas` e o sexto elemento da tupla `_dias`. Mutante recoloca a guarda depois da reserva. A expectativa c65 de recusar a segunda ata L-084 precisa ser revista, pois a main a excluía da disputa. Preservar separadamente D1, publicação do dia reconhecido necessária à pausa. `app/ponto/turnos.py:1710-1720,1741,1811-1823`; `app/ponto/tests/test_intervalo_pre_assinalado.py:1203`; x_7.

O aval x_5 item 3 destina a classe ata/pausa L-084 a **ATA-X-TURNO-PAUSA**, só registrada. A revisão geral do dia e precedência do turno segue as fatias existentes de MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:1930,2132,2538`. O retorno ao comportamento da main resolve a regressão sem inventar autoridade ou precedência. `CLAUDE.md:164-180,191-192`; `app/docs/LEIS.md:59-60,118,121,124`.

## 18/12 13:46 · sessao c369ea20ba8f · - · - · origem=Ronald (tmux)

**B2 confirmado parcialmente.** A c71 acrescentou classificação diária e conserva apenas decisões positivas. Repete a avaliação negativa na janela, na tolerância e no CE. A main já repetia avaliações de par e a leitura da janela no CE. A repetição idêntica não altera dinheiro isoladamente, mas impede certificar a integração do juiz único. Bloqueia a entrega da fatia. `app/ponto/motor_calculo_v2.py:1688-1692,1761-1769,2412-2416,4019`; `CLAUDE.md:164-180`; x_3, lado removido.

**B3 confirmado.** A janela ancora os marcos no dia geométrico, mas dispensa o recorte pelo dia atribuído para pagamento. A regra de herança já existia. A dispensa cruzada nasceu na obra. `app/ponto/motor_calculo_v2.py:1033-1048,1738-1740,2891-2897,2960-2986`.

O cenário comercial de x_1 tem caminho produtivo sem ata, com vínculo vigente e HPD. A porta de fechamento cobre explicitamente dias sem célula e o vínculo consulta os marcos do template por dia. `app/ponto/services/fechamento.py:285-333,397-418`; `app/escala/models.py:335-352,1245-1275`.

RED proposto, D=09/11/2026 e D+1=10/11/2026. Comercial 5x2, mesma vigência, flag True, D 08–17 com pausa 14–15, override D+1 04–12 com pausa 08–09. Janela ativa, piso zero, extra declarada zero e nenhuma decisão. Batidas E15/S23 e E03/S11. D+1 herda D, porém a janela continua julgando D+1. O segundo par deve ter 420 trabalhados e 60 fora da janela. A c71 admite 480/0. Na agregação comercial, o delta é +60 HE paga, contra a main, mantendo as demais condições. `app/ponto/motor_calculo_v2.py:2819,2891-2897,3790,3864-3874`; `app/ponto/janela_he.py:125-136`. Execução, incidência e valores efetivamente gravados [nao verificado]. Bloqueia pela L-097 e pela regressão introduzida.

Mutante B3: restaurar a guarda da linha 1739 pelo dia pago, exigindo que o RED morda no recorte, HE e pendência do motor. Não alterar a herança geral, cujo destino é MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:2538`; x_4.

**Desenho:** preparar a avaliação diária nas bordas já julgadas, antes da janela e da pausa, em `MotorBase.calcular_mes:2954-2982`. Memorizar também False e ausência de elementos. Preservar avaliações por período quando seus marcos forem efetivamente distintos. CE deve ler `periodo.efetivo_entrada`, publicado no cálculo original, dispensando a segunda leitura da janela. `app/ponto/motor_calculo_v2.py:3346-3351,4019-4024`.

Um indicador diário não resolve por si só os julgamentos por bloco do Partido, a releitura v3, o mínimo nominal ou a precedência da ata. `app/ponto/motor_calculo_v2.py:2134-2169,3520-3572`; `app/ponto/calculador/periodo.py:747`; `app/ponto/turnos.py:1811-1819`.

Censo e instruções para a sonda enviados ao agente principal. Nenhuma execução de teste, acesso a banco ou mutação de arquivo foi realizada. [nao verificado]

## 18/12 13:43 · sessao 582cba4aa017 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: construir os RED da 1/N e medir o DIFF seletivo das comps 10, 11 e 12 | onde: app/ponto/turnos.py:1453

## A. Conferência do aval

**AVAL CONFERIDO — MOTOR-1N-ALCANCE-E-DOBRA-1812-1320.** O corte Ronald resolve as duas questões que ficaram abertas no MOTOR-REDUZ, respeitando a LEI-AKITA 9 e a L-123. A cura passa a abranger a classe autorizada, e a dobra devida pelo ciclo recebe a exceção expressa no PRONTO financeiro. `x_1_aval.txt:1-4`, `CLAUDE.md:31-32`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:146`.

| Referência | Conferência |
|---|---|
| HJ026-DOMINGO-1712-1705 | Existe, de 17/12, com os dez domingos e 2.404 min. `app/docs/CORTES.md:707`. |
| TETO-VIRA-AVISO-1712-1805 | Existe, autoriza a cura pela regra e conserva as 26 h. `app/docs/CORTES.md:710`. |
| PAR-PELO-TURNO-V6 | Existe, de 23/11, com o teto diário convertido em aviso. `app/docs/PROMPTS.md:2852`. |
| COMP11-SEM-TRAVA-1712-1845 | Existe, autoriza o recálculo da 10 e 11 pela L-113. `app/docs/CORTES.md:714`. |
| MOTOR-REDUZ-1812-1135 | Confirmado pelo recorte fornecido. `x_8_recorte_vivo.md`, PROMPTS:3995. |
| MOTOR-1N-ALCANCE-E-DOBRA-1812-1320 | Confirmado pelo recorte fornecido, com registro às 13:35 do aval das 13:20. `x_8_recorte_vivo.md`, PROMPTS:4001. |
| BACKLOG:2538 | Existe na cópia e contém a MOTOR-LE-O-TURNO. A atualização dos dois avais de 18/12 consta do x_8. `app/docs/BACKLOG.md:2538`. |
| DOIS-DAS-OITO, col988, 472 min | Consta do aval x_2. Confirmação independente [nao verificado]. |

A cópia contém os registros anteriores de 17/12. Os registros posteriores são comprovados pelo x_8 fornecido. A identidade Git do hash permanece [nao verificado].

### Competência 10

O rótulo **exportada** de x_5 está incorreto perante o dado mais recente. A sonda das 12:44 informou zero TXT, pagamento manual e holerite publicado. O próprio cadastro da guarda documenta a mesma situação e a retirada da competência 10. `x_8_recorte_vivo.md`, RELATO:5, `app/ponto/services/fechamento.py:39-53`.

Pela L-113, o mensal pode recalcular. A diferença entre devido e pago manualmente vai ao DP. Permanecem a trilha, a preservação dos TXT anteriores quando existirem e o DIFF exigido pelo aval antes do opus final. `app/docs/LEIS.md:160-161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-36`, `x_1_aval.txt:4`.

A única competência guardada é 09/2026. `app/ponto/services/fechamento.py:39-53`.

## B. Critério e encaixe

**Juiz existente confirmado.** `turno_cruza_meia_noite(hi, hf)` responde à pergunta sobre a escala prevista. Retorna verdadeiro quando os dois marcos existem e `hf <= hi`. Também contempla a jornada de 24 h com marcos iguais. `app/escala/servico_jornada.py:104-111`.

O encaixe autorizado é o ramo de fechamento E→S de `parear_turnos`, depois do julgamento vigente da L-084 e antes do corte do teto diário. `app/ponto/turnos.py:1437-1463`.

- Ler a classe sobre os marcos do dia da jornada, recorrendo a `_data_do_turno`, que `_mk` já utiliza. Atenção ao fato de que `_m_fecho` atualmente consulta a data civil da entrada. Preservar o juiz de pertença e suas guardas, sem antecipar a fatia DIA. `app/ponto/turnos.py:255-331`, `app/ponto/turnos.py:1437`.
- Importar `turno_cruza_meia_noite` localmente, seguindo exatamente o precedente de `_data_do_turno`. A função recebe dois horários, é pura e dispensa consulta ao banco. `app/ponto/turnos.py:296-298`, `app/escala/servico_jornada.py:104-111`.
- Quando o par válido exceder o teto diário, mas couber nas 26 h, a classe autorizada segue pelo fecho normal e recebe o carimbo de excesso. As demais classes seguem pela separação vigente e pelo C9. `app/ponto/turnos.py:1453-1463`, `app/ponto/turnos.py:1495-1502`.
- Preservar a autoridade da L-084, a absorção de pausa, os pares degenerados e a posição da saída. `app/ponto/turnos.py:1356-1362`, `app/ponto/turnos.py:1441-1452`, `app/ponto/turnos.py:1464-1499`.

**Dia sem marcos:** o juiz da classe responde falso e `_teto_da_jornada` devolve o envelope do chamador, que no fecho em fluxo é de 26 h. Marcos iguais também devolvem esse envelope, sem teto diário a converter em aviso. `app/escala/servico_jornada.py:111`, `app/ponto/turnos.py:73-86`, `app/ponto/turnos.py:1440`.

O limite absoluto é **1.560 min**. A cura deve conservar o corte acima dele, inclusive quando o previsto somado às quatro horas exceder esse número. `app/ponto/turnos.py:390`, `app/docs/CORTES.md:710`.

O dono de cada ocorrência continua sendo o juiz da L-099, lido pela lavra. `app/ponto/services/teto_na_lista.py:68-83`, `app/ponto/management/commands/e6_oraculo.py:53`, `app/docs/LEIS.md:124`.

## C. Efeito na classe

### Medido

| Competência | C9 main | Selecionados A | Restantes do corte |
|---|---:|---:|---:|
| 10/2026 | 13 | 3 | 10 |
| 11/2026 | 13 | 8 | 5 |
| 12/2026 | 5 | [nao verificado] | [nao verificado] |

Fontes: `x_5_numeros.md:17-20`, `app/docs/CORTES.md:710`.

O universo consolidado de x_5 tem 12 colaboradores medidos, zero incompletos. Os únicos colaboradores com aumento informado são col129 e col155. `x_5_numeros.md:17-19`.

Na competência 10, os três domingos adicionais geram os seguintes deltas:

- Trabalhado +1.626,6 min.
- Noturno +1.755,6 min.
- Intrajornada +180 min.
- Ausência de aumento de HE sem decisão no consolidado dessa competência.

`x_5_numeros.md:17-18`.

Na medida consolidada, a HE sem decisão aumenta de 4.238,2894801 para 5.966,2894801 min. A diferença de **1.728 min** corresponde às quatro dobras informadas. Descontada a exceção autorizada, o delta líquido medido é zero. `x_5_numeros.md:5-17`, `x_1_aval.txt:3`.

### Outros pares da frota

**Nenhum outro par nominal está demonstrado como novo fechamento** além dos identificados no raspado. [nao verificado].

Há controles antigos que precisam ser reconsiderados pelo alcance novo:

- **col879:** o teste tem escala 20:00–05:00 e par candidato de 1.287 min, inferior às 26 h. A classe cruza meia-noite. O teste documenta botão errado, mas x_5 registra resultado indeterminado para 17/10. A validade das bordas reais permanece [nao verificado]. `app/ponto/tests/test_h_portao_teto_do_dia.py:6-36`, `x_5_numeros.md:3`.
- **col451:** com a geometria fornecida de 19:00–07:00, pertence à classe geométrica. Se as bordas forem válidas pelo juiz e o par chegar ao ramo autorizado, o novo corte o alcança. A classificação real permanece [nao verificado]. `x_6_conferencia_reduz.md`, seção B, `app/escala/servico_jornada.py:104`.
- **col788:** os marcos 14:00–22:00 citados no laudo são diurnos. Seus pares excedentes conservam o corte. Horários completos das batidas [nao verificado]. `x_3_lei_criterio.md:16`, `app/ponto/turnos.py:1453`.

### Medida que falta

O próprio x_5 contém uma inconsistência de contagem. Declara nove dos onze pares de origem medidos e três adicionais na opção A, mas publica onze pares selecionados na A. A opção B declara nove selecionados, com oito na competência 11. `x_5_numeros.md:3`, `x_5_numeros.md:17-20`.

Além disso, os dois pares de 29/11 estão expressamente fora da medida, e o corte HJ026 também situa 22/11 na competência 12. A competência efetiva de cada identidade precisa sair da janela da respectiva empresa. `x_1_aval.txt:4`, `app/docs/CORTES.md:707`, `app/ponto/services/teto_na_lista.py:70`.

O DIFF final precisa publicar, nas três competências:

- Universo completo, pares identificados pelas duas batidas, dia do turno, marcos, classe, duração, teto e resultado final.
- Validade dos papéis E/S, dono L-099 e ocorrências C9 sem duplicação.
- Janela de HE ativa ou desligada, vigência, extras declaradas, decisões e pendências.
- Trabalhadas, noturnas, intrajornada, HE50, HE100, componente feriado e cada aumento sem decisão por colaborador e dia.
- Dobra efetivamente devida pelo ciclo, com base e suprimido discriminados.
- Diferença do gravado para o DP da competência 10.

`app/docs/CORTES.md:710`, `app/docs/CORTES.md:713`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:161`, `x_1_aval.txt:4`.

O PRONTO definitivo da frota permanece [nao verificado]. Isso não altera a cor da conferência do aval.

## D. Minutos antes do marco

### Caminho até o gravado

Com a janela vigente e aplicável, o caminho existente é suficiente.

| Etapa | Autoridade |
|---|---|
| Par fechado pelo juiz | `app/ponto/turnos.py:1500` |
| Motor recebe o pareamento | `app/ponto/motor_calculo_v2.py:551` |
| Conversão em período | `app/ponto/motor_calculo_v2.py:578` |
| Consulta das duas pontas | `app/ponto/motor_calculo_v2.py:3053` |
| Cadastro, vigência, L-084 e decisão | `app/ponto/motor_calculo_v2.py:1677` |
| Recorte da entrada | `app/ponto/janela_he.py:127` |
| Publicação do excesso da entrada | `app/ponto/motor_calculo_v2.py:1895` |
| Base efetiva de cálculo da HE | `app/ponto/motor_calculo_v2.py:3058` |
| Cálculo do excedente | `app/ponto/motor_calculo_v2.py:3147` |
| Pendência que sobrevive à célula missing | `app/ponto/services/espelho.py:760` |
| Publicação de `he_fora_da_janela` | `app/ponto/services/espelho.py:817` |
| Atribuição de `sem_decisao` | `app/ponto/services/he_pendente_lavrado.py:104` |
| Gravação do retrato | `app/ponto/services/he_pendente_lavrado.py:238` |
| Gestão de HE lê o retrato | `app/ponto/views.py:942` |

O dinheiro segue pelo `FechamentoMensal` e pelo `DiaPago`, provenientes do resultado do motor. O recorte antecede a escrita das rubricas. `app/ponto/services/fechamento.py:1217-1222`, `app/ponto/services/fechamento.py:1420`, `app/ponto/services/dia_pago.py:204-207`, `app/ponto/services/dia_pago.py:395`.

### Janela desligada

**A garantia universal de HE pendente não existe com a janela desligada.** A leitura do cadastro devolve `None`, a entrada continua crua, a saída também continua crua e o espelho deixa de produzir pendências da janela. `app/ponto/motor_calculo_v2.py:1562-1567`, `app/ponto/motor_calculo_v2.py:1720-1722`, `app/ponto/motor_calculo_v2.py:1876-1878`, `app/ponto/motor_calculo_v2.py:1928-1930`, `app/ponto/services/espelho.py:743-768`.

Existe inclusive selo exigindo a preservação do cálculo com a janela desligada. `app/ponto/tests/test_janela_he_regra.py:161-168`.

Contraexemplo de fixture, em dia comum, com o par de 780 min, previsto líquido de 432 min e 60 min suprimidos:

- Janela ligada, piso zero, extra declarada zero: base 492 min. HE = 492 − (432 + 60) = **0 min**.
- Janela desligada: base 780 min. HE = 780 − (432 + 60) = **288 min**, sendo 120 HE50 e 168 HE100.

`app/ponto/janela_he.py:127-136`, `app/ponto/motor_calculo_v2.py:3053-3059`, `app/ponto/motor_calculo_v2.py:3147-3162`.

Para impor pendência mesmo com o cadastro desligado, seria necessário alterar a guarda da janela em `app/ponto/motor_calculo_v2.py:1562` e seu leitor no espelho em `app/ponto/services/espelho.py:743`. Isso mudaria expressamente o comportamento cadastral da L-097. A autorização dessa alteração está [nao verificado].

**Motor intocado na cura autorizada.** O DIFF precisa exercitar a condição desligada. Se aparecer aumento de HE crua, a condição financeira do aval impede o pouso. A configuração efetiva dos demais pares da frota está [nao verificado]. `app/docs/LEIS.md:117`, `CLAUDE.md:31-32`, `x_1_aval.txt:3`.

## E. Volta da t9

| Arquivo e função | Destino para a 1/N |
|---|---|
| `app/ponto/turnos.py:1453` — `parear_turnos` | Manter a recuperação seletiva do fecho, limitada à classe autorizada. |
| `app/ponto/turnos.py:172` — carimbo | Aproveitar o conceito de excesso da t9. Carimbar os fatos no ramo que decidiu, com situação por par. |
| `app/ponto/turnos.py:190` — leitor | Ler separados e fechados com aviso, confirmando a situação no resultado final. |
| `app/ponto/turnos.py:390` — envelope | Preservar as 26 h. |
| `app/ponto/turnos.py:1014` — O68b | Voltar integralmente à main. |
| `app/ponto/turnos.py:1091` — O95 | Voltar integralmente à main. |
| `app/ponto/turnos.py:1245` — `_vespera` | Voltar à main, incluindo a guarda de ocupação. |
| `app/ponto/turnos.py:1356` — absorção | Voltar à main, retirando `separadas_na_absorcao`. |
| `app/ponto/turnos.py:1507` — pós-passes | Voltar às chamadas da main. Retirar o julgamento tardio generalizado do excesso. |
| `app/ponto/services/teto_na_lista.py:39` — `medir` | Aproveitar a leitura do aviso, mantendo também os separados. |
| `app/ponto/services/teto_na_lista.py:110` — `lavrar` | Preservar chave histórica e idempotência. |
| `app/escala/services/cadastro_realidade.py:105` — assinatura C9 | Texto compatível com as duas situações e dono vindo do juiz. |
| `app/escala/services/cadastro_realidade.py:431` — `_teto_do_dia` | Aproveitar a formatação, com situação por item. |
| `app/ponto/management/commands/lavrar_teto_do_dia.py:26` — `handle` | Resumir o universo misto. |

### Lista do admin

A t9, como fornecida, é insuficiente. Seu leitor contempla somente fechados, e o snapshot inteiro recebe `pares_fechados=True`. A main contempla somente separados. `x_7_diff_t9_sem_testes.patch`, `app/ponto/turnos.py:190-219`.

O contrato da 1/N exige:

- Uma linha por identidade das duas batidas, por PK e identidade de instância quando não houver PK.
- Situação individual, **par separado** ou **jornada fechada, conferir excesso**.
- Validação do resultado final para descartar carimbos de candidatas posteriormente absorvidas.
- Compatibilidade com snapshots históricos, que representam pares separados.
- Contador igual ao universo lavrado, preservando horário cadastrado, horário real, vínculo do dia e dono.

`app/ponto/turnos.py:190-219`, `app/ponto/services/teto_na_lista.py:75-105`, `app/escala/services/cadastro_realidade.py:431-444`, `CLAUDE.md:28-30`.

A ausência de duplicação na futura implementação precisa do RED de troca de segmentos. [nao verificado].

## F. Censo fechado

Censo estático dos leitores diretos do teto, carimbo, pareamento e suas portas, incluindo os destinos de publicação e escrita relevantes à fatia. A integração executada dos consumidores transitivos permanece [nao verificado].

### leitores:

- `app/escala/servico_jornada.py:104` — juiz da classe.
- `app/ponto/turnos.py:190` — leitor do carimbo.
- `app/ponto/turnos.py:237` — envelope da véspera.
- `app/ponto/turnos.py:1071` — O68b.
- `app/ponto/turnos.py:1162` — O95.
- `app/ponto/turnos.py:1440` — teto do fecho.
- `app/ponto/turnos.py:1544` — batidas carregadas.
- `app/ponto/turnos.py:1958` — pareamento por segmentos.
- `app/ponto/turnos.py:2067` — encerramento do dia.
- `app/ponto/turnos.py:2123` — dias encerrados.
- `app/ponto/turnos.py:2155` — leitura de turnos.
- `app/ponto/turnos.py:2194` — leitura de turnos.
- `app/ponto/turnos.py:2310` — turno aberto vivo.
- `app/ponto/turnos.py:3224` — carga em lote.
- `app/ponto/turnos.py:3358` — `CargaDaJanela.turnos`.
- `app/ponto/turnos.py:3363` — turnos para grade.
- `app/ponto/turnos.py:3436` — leitura por dia.
- `app/ponto/motor_calculo_v2.py:551` — pareamento do motor.
- `app/ponto/motor_calculo_v2.py:985` — turnos do juiz.
- `app/ponto/adaptador_motor.py:36` — conversão em períodos.
- `app/ponto/motor_calculo_v2.py:3053` — janela do par.
- `app/ponto/motor_calculo_v2.py:3198` — janela no Partido.
- `app/ponto/motor_calculo_v2.py:3509` — janela no Comercial.
- `app/ponto/services/teto_na_lista.py:68` — lavra C9.
- `app/ponto/services/teto_na_lista.py:120` — leitura do snapshot.
- `app/escala/services/cadastro_realidade.py:431` — lista C9.
- `app/escala/services/cadastro_realidade.py:1022` — incorporação à lista.
- `app/chamados/services/vigia_fio.py:192` — fio do admin.
- `app/ponto/management/commands/lavrar_teto_do_dia.py:26` — comando da lavra.
- `app/ponto/management/commands/e6_oraculo.py:159` — turnos para julgamento do dono.
- `app/escala/utils.py:1141` — turnos pela carga.
- `app/escala/utils.py:1587` — alimentação da grade.
- `app/escala/utils.py:2050` — grade consome o juiz.
- `app/escala/servico_jornada.py:249` — turno noturno completo.
- `app/escala/servico_jornada.py:403` — classificação de falta.
- `app/escala/regua_defesa.py:153` — observado.
- `app/escala/regua_defesa.py:353` — realizado.
- `app/escala/services/semana_do_posto.py:120` — semana.
- `app/escala/services/meio_periodo.py:168` — meio período.
- `app/escala/services/propositor.py:117` — proposta.
- `app/escala/services/propositor.py:152` — pares fechados da proposta.
- `app/escala/services/propositor.py:522` — proposta por escala.
- `app/escala/services/impacto_troca.py:18` — impacto da troca.
- `app/escala/services/escala_auto.py:87` — escala automática.
- `app/escala/detector_proposta.py:65` — detector de proposta.
- `app/ponto/services/espelho.py:632` — espelho.
- `app/ponto/services/he_pendente_lavrado.py:101` — pendências de HE.
- `app/ponto/services/gestao_he.py:428` — Gestão de HE.
- `app/ponto/services/gestao_he.py:483` — Central.
- `app/folha/porta_export.py:205` — predicado de retenção por HE.
- `app/folha/export.py:1136` — retenção do colaborador.
- `app/ponto/nucleo.py:48` — materialização.
- `app/ponto/utils_turno_orfao.py:31` — órfãos.
- `app/ponto/services/diagnostico_escala.py:143` — diagnóstico.
- `app/ponto/services/piso_intervalo.py:48` — intervalo.
- `app/ponto/services/lastro.py:317` — lastro.
- `app/ponto/services/triagem_batida.py:176` — triagem.
- `app/ponto/services/passivo_s84.py:82` — passivo.
- `app/ponto/services/esmeril_espelho.py:104` — esmeril.
- `app/ponto/services/vigia_pareador_celula.py:99` — vigia.
- `app/ponto/services/bordas_realizado.py:66` — realizado.
- `app/ponto/status_dia.py:273` — estado do dia.
- `app/ponto/views.py:1603` — leitura de turnos.
- `app/ponto/views.py:1648` — entrada indexada por PK.
- `app/ponto/views.py:3440` — leitura histórica.
- `app/ponto/turno_leitura.py:89` — janela larga.
- `app/ponto/turno_leitura.py:95` — janela estreita.
- `app/chamados/juizes.py:464` — disputa.
- `app/chamados/juizes.py:2458` — cruzamento.
- `app/chamados/models.py:1413` — fato turno aberto.
- `app/chamados/services/disputa_emissao.py:783` — emissão.
- `app/chamados/services/materializacao.py:403` — materialização.
- `app/chamados/services/materializacao.py:522` — contagem.
- `app/chamados/services/fila_por_causa.py:197` — fila.
- `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:146` — migração.
- `app/colaboradores/services/feriado_do_posto.py:474` — feriado.
- `app/colaboradores/services/drawer.py:50` — presença.
- `app/colaboradores/services/calendario.py:355` — calendário.
- `app/relatorios/pdf_espelho.py:252` — PDF.
- `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:124` — divergências.
- `app/ponto/management/commands/reconciliar_fantasmas.py:96` — reconciliação.
- `app/ponto/management/commands/censo_fase_12x36.py:180` — censo de fase.
- `app/ponto/management/commands/verificar_nucleo.py:29` — conferência do núcleo.
- `app/ponto/management/commands/vigia_plantio_overnight.py:38` — vigia.
- `app/ponto/management/commands/detectar_par_relampago.py:56` — par relâmpago.
- `app/ponto/management/commands/detectar_ausencias.py:339` — ausências.
- `app/ponto/management/commands/marcar_abandono_provisorio.py:46` — abandono.
- `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88` — emissão retroativa.
- `app/ponto/management/commands/dna_x_batida_real.py:69` — DNA x realizado.

### escritores:

- `app/ponto/turnos.py:187` — carimbo em memória.
- `app/ponto/turnos.py:1453` — decisão do fecho em fluxo.
- `app/ponto/turnos.py:1500` — turno fechado.
- `app/ponto/turnos.py:1080` — fecho O68b.
- `app/ponto/turnos.py:1168` — fecho O95.
- `app/ponto/services/teto_na_lista.py:113` — snapshot C9.
- `app/config/crons.py:561` — disparo da lavra C9.
- `app/ponto/nucleo.py:63` — `TurnoMaterializado`.
- `app/ponto/motor_calculo_v2.py:2012` — rubrica da dobra.
- `app/ponto/motor_calculo_v2.py:3013` — relato Cadastro x Realidade do motor.
- `app/ponto/services/espelho.py:817` — publicação da pendência.
- `app/ponto/services/he_pendente_lavrado.py:252` — snapshot de HE.
- `app/ponto/management/commands/lavrar_he_pendente.py:38` — disparo da lavra.
- `app/ponto/portas/he.py:66` — decisão humana grava

[truncado em 20000 de 26922 caracteres]

## 18/12 13:43 · sessao fe72ccd9190a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar conferencia e seguir construtor da fatia a | onde: bin/disjuntor.py:3388

**A. Aval confere.**

- O objetivo da 3b e o congelamento estão comprovados pelos anexos x_2 e x_3. O corte posterior redefine a ordem autorizada, conforme `CLAUDE.md:208-211` e `app/docs/CORTES.md:700`.
- Os 276 turnos e 1,208 ponto de cota constam em `app/docs/BACKLOG.md:2965`. São totais de 99 minutos, equivalentes a 0,732 ponto/hora (`x_5_recorte_vivo.md:17`). Medição bruta e posterior [nao verificado].
- Sem conflito com a lei viva. A separação entre mecânica e política respeita L-002, L-004 e L-117 (`app/docs/LEIS.md:60,62,140`). A prioridade decorre do corte literal.

**B. Ordem.**

- A fatia a pode seguir com o contrato conferido, inclusive a separação dos selos pétreos. O orquestrador permanece sem construtor até o registro pousar (`x_4_contrato_registro.md:13-17`, `x_1_aval.txt:2-4`, `CLAUDE.md:293-305`).
- Atenção ao portão existente. Para nova abertura, o disjuntor exige o recibo do aval mais recente vinculado à obra. A existência desse recibo [nao verificado]. (`bin/disjuntor.py:3388-3390,3568-3577`).

**C. Dossiê futuro.**

- Quem publica o próximo passo e quem decide acordar a sessão, preservando os juízes existentes (`bin/acorda.py:85-106`, `CLAUDE.md:251-260`).
- Migração da ACORDA e do PROXIMO, com reserva única e prevenção de despacho duplicado (`bin/acorda.py:215-245`).
- Encaixe da fatia b por dependência técnica, preservando o portão da pétrea e a cobertura integral do registro (`x_4_contrato_registro.md:11-17`).
- Janelas comparáveis de 99 minutos, mesma unidade de medida e zero ociosidade entre passos efetivamente despacháveis (`x_5_recorte_vivo.md:17`, `.claude/skills/fila-e-dossie/SKILL.md:16-35`).

São definições técnicas do dossiê, regidas pela PARADA 5 (`.claude/skills/paradas-e-avais/SKILL.md:40-46`).

perguntas de lei: 0

## 18/12 13:41 · sessao 3af221f76355 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir e certificar contra a main | onde: app/ponto/motor_calculo_v2.py:1739

A comparação com a main utiliza o lado removido de x_2. A cópia não contém metadados Git que permitam executar independentemente a revisão 161af1299. Identidade integral com a main por execução [nao verificado].

## BLOQUEIOS

### B1. A L-084 não conserva integralmente o resultado da main

- **Releitura v3.** O controle de 330 minutos brutos com pausa batida de 30 afirma corretamente que o 12x36 mantém 330 minutos no v2. Entretanto, a main v3 recalculava o período pelos segmentos e descontava a pausa interna, chegando a 300. A candidata pula essa releitura quando `intra_devida` está preenchido, inclusive quando vale zero. Há divergência demonstrável entre as fórmulas. `app/ponto/tests/test_intervalo_pre_assinalado.py:744`, `app/ponto/calculador/periodo.py:334`, `app/ponto/calculador/periodo.py:747` e lado removido de x_2.
- **Pontualidade.** A guarda diária zera a tolerância inclusive quando o par, comparado aos marcos que efetivamente lhe competem, teria apenas uma ponta distante. Isso altera o julgamento por período da main e alcança a Zona 5 do Partido. `app/ponto/motor_calculo_v2.py:2412`, `app/ponto/motor_calculo_v2.py:2645`, `app/ponto/motor_calculo_v2.py:3570`.
- **Mínimo nominal.** `minimo_main` usa `self.intrajornada_cadastrada`, cuja alimentação mudou. A main consultava as pausas do dia corrente antes de decidir sobre múltiplas pausas. A candidata consulta todas as pausas nominais. Um modelo com duas pausas e override diário pode, portanto, produzir indenização diferente mesmo dentro da L-084. `app/ponto/juiz_batida.py:154`, `app/ponto/motor_calculo_v2.py:940`, `app/ponto/motor_calculo_v2.py:2123` e lado removido de x_2.

### B2. O julgamento único do dia está incompleto

O resultado negativo do julgamento diário não é reaproveitado de maneira uniforme.

- A alimentação julga as bordas em `app/ponto/motor_calculo_v2.py:1688`.
- A janela pode perguntar novamente pelo par em `app/ponto/motor_calculo_v2.py:1764`.
- A tolerância volta a perguntar em `app/ponto/motor_calculo_v2.py:2416`.
- A releitura introduzida no CE não entrega `bordas_do_dia`. Consequentemente, num dia descrito e com janela ativa, pode repetir exatamente a pergunta já feita sobre as mesmas pontas. `app/ponto/motor_calculo_v2.py:4019`.

A asserção de uma única chamada existe apenas no ramo de casos com CxR esperado. Não protege os julgamentos negativos. `app/ponto/tests/test_intervalo_pre_assinalado.py:1243`.

### B3. A herança pode liberar HE de outro dia sem decisão

O motor preserva a origem julgada da entrada, mas a guarda da janela consulta o **dia atribuído para pagamento**. Cruzar essas duas respostas permite que uma L-084 de D dispense a janela de um par reconhecido em D+1. `app/ponto/motor_calculo_v2.py:1737`, `app/ponto/motor_calculo_v2.py:2891`, `app/ponto/motor_calculo_v2.py:2959`.

Contraexemplo estático, para dois pares herdados pelo intervalo de quatro horas:

| Jornada | Cadastro | Batidas |
|---|---|---|
| D | 08:00–17:00 | 15:00–23:00 |
| D+1 | 04:00–12:00 | 03:00–11:00 |

D satisfaz L-084 pelos deltas 420 e 360. D+1 tem deltas de 60 minutos e permanece sujeito à janela. Se o segundo par herdar D, a candidata pode dispensar o recorte dos 60 minutos anteriores às 04:00. A main consultava a geometria do dia do juiz. `app/ponto/motor_calculo_v2.py:1033`, `app/ponto/motor_calculo_v2.py:1739`, `app/ponto/motor_calculo_v2.py:2870` e lado removido de x_2.

Ocorrência dessa geometria na frota [nao verificado].

### B4. A precedência da ata mudou e pode perder uma recusa

Na main, uma ata L-084 era descartada antes da reivindicação. Agora ela pode reservar batidas, calar seus papéis e impedir a reivindicação da ata seguinte. `app/ponto/turnos.py:1811`, `app/ponto/turnos.py:1818` e lado removido de x_2.

Há ainda uma consequência concreta. Se nenhum papel tiver sido publicado, o dicionário vazio pode carregar `atas_recusadas`. O `or None` do motor descarta esse objeto e sua recusa antes do pareamento. `app/ponto/motor_calculo_v2.py:555`, `app/ponto/turnos.py:1510`.

O teste c65 cobre a primeira ata descrita e a segunda L-084. Falta a ordem inversa. `app/ponto/tests/test_intervalo_pre_assinalado.py:1165`.

## Respostas aos dez quesitos

**1. Caso de origem.** A fixture monta 06/11 e 12/11, comercial 5x2, marcos 14:40–23:00, pausa 18:00–19:00, E10:00:06/S18:22:06 e uma E posterior. Exige 502 trabalhados, desconto zero, indenização 60, HE zero e pendência zero, com três combinações de janela. Pela fórmula removida da main, o desconto e a HE do motor também são zero. `app/ponto/tests/test_intervalo_pre_assinalado.py:1254`, `app/ponto/motor_calculo_v2.py:2135`, `app/ponto/motor_calculo_v2.py:3866`.

A correspondência integral com o cadastro, as batidas e o espelho reais de col1023 [nao verificado].

**2. Quatro motores.**

| Motor | Resultado da leitura |
|---|---|
| 12x36 | Reproduz o gatilho de desconto acima de 360 e a tolerância de intra de 10 minutos no ramo L-084. `app/ponto/motor_calculo_v2.py:2138` |
| Comercial | Reproduz desconto acima de 240 e indenização acima de 360 líquidos. `app/ponto/motor_calculo_v2.py:2138` |
| Partido | Reconstitui a indenização por vão, mas altera a pontualidade da Zona 5 e substitui a construção anterior do mapa dos turnos. `app/ponto/motor_calculo_v2.py:2151`, `app/ponto/motor_calculo_v2.py:3570` |
| Intermitente | Herda o cálculo do 12x36. `app/ponto/motor_calculo_v2.py:4036` |

O par sem saída retorna aberto. A alimentação diária exige saída, salvo a borda posicional reconhecida pelo juiz. O dia autorizado continua com as pontas integrais nos clipadores. `app/ponto/motor_calculo_v2.py:3338`, `app/ponto/motor_calculo_v2.py:1673`, `app/ponto/motor_calculo_v2.py:2978`, `app/ponto/motor_calculo_v2.py:1840`, `app/ponto/motor_calculo_v2.py:1894`.

Leitores de `dias_cadastro_x_realidade` incluem fechamento, espelho, lista CxR e oráculo E6. `app/ponto/services/fechamento.py:121`, `app/ponto/services/espelho.py:761`, `app/ponto/services/cxr_na_lista.py:79`, `app/ponto/management/commands/e6_oraculo.py:170`.

**3. Juiz único.** O método central permanece com `and` estrito acima de 180. Sobram chamadas repetidas, conforme B2, e a comparação própria preexistente no fechamento do turno. A janela continua devolvendo quatro ou cinco elementos. O sexto elemento introduzido em `turnos.py` transporta deltas da ata. Não apareceu causa específica de pausa parcial nos escritores examinados. `app/ponto/motor_calculo_v2.py:2370`, `app/ponto/motor_calculo_v2.py:1924`, `app/ponto/turnos.py:1450`, `app/ponto/turnos.py:1720`, `app/ponto/motor_calculo_v2.py:1692`.

**4. Pausa parcial e HE.** A interseção da pausa cadastrada com a janela efetiva é descontada, inclusive quando há vários pares agrupados. `app/ponto/motor_calculo_v2.py:2176`, `app/ponto/motor_calculo_v2.py:2201`.

Existe, expressamente, o caminho de HE paga superior à main pedido no quesito. O próprio teste usa cadastro legado: [nao verificado]

- Escala 08:00–16:00, pausa 15:30–17:30, batidas 08:00–17:00.
- Candidata: 480 na janela, desconto 30, trabalhado 450, limite 360, HE paga 90 e fora da janela 60.
- Main pela fórmula de x_2: trabalhado 480, indenização 120, limite 480, HE paga zero.

`app/ponto/tests/test_intervalo_pre_assinalado.py:780`, `app/ponto/motor_calculo_v2.py:2040`, `app/ponto/motor_calculo_v2.py:3864`.

Os 90 minutos são excedente dentro da janela, pela regra normal prevista em x_8 item 2. Distinguem-se do problema de HE de ponta sem decisão identificado no B3. A identidade nesse exemplo é `360 + 90 + 60 = 510` minutos realizados antes da exclusão dos pendentes. A conservação universal para dois pares e caudas [nao verificado].

**5. Escopo dos deltas.**

Em **x_1**, os trechos de produção têm motivação identificável:

- Restauração do relato por par, mas com repetição do julgamento — B2.
- Preservação da origem e exclusão do par herdado, mas com a guarda aplicada ao dia de pagamento — B3. [nao verificado]
- Tipagem e tratamento da saída ausente — explicados pela passagem das bordas.
- Releitura do CE para restaurar a publicação acima do teto, mas repetindo a pergunta — B2.

`app/ponto/motor_calculo_v2.py:2416`, `app/ponto/motor_calculo_v2.py:2863`, `app/ponto/motor_calculo_v2.py:2957`, `app/ponto/motor_calculo_v2.py:4019`.

Em **x_2**, os trechos que exigem lastro adicional são:

- Mudança da leitura nominal, que alcança a própria fórmula de preservação da main. `app/ponto/juiz_batida.py:154`.
- Mudança do aceite integral e da herança da ata, com efeito sobre o pareamento e o dia pago. `app/ponto/motor_calculo_v2.py:582`, `app/ponto/motor_calculo_v2.py:748`, `app/ponto/motor_calculo_v2.py:2891`, `app/ponto/turnos.py:1811`.
- Remoção da releitura antiga também para períodos classificados L-084. `app/ponto/calculador/periodo.py:747`.
- Remoção do tratamento de exceção na consulta de vínculo do calculador e introdução de consultas de cadastro por jornada. `app/ponto/calculador/alimentacao.py:549`, `app/ponto/motor_calculo_v2.py:2054`.

Os demais grupos têm relação identificável com a obra anterior de pausa: leitura do DNA, flag indenizável, apuração e transporte do intervalo, noturnas, R3 e composição do contador. `app/escala/alimentacao.py:298`, `app/ponto/juiz_batida.py:176`, `app/ponto/motor_calculo_v2.py:2107`, `app/ponto/motor_calculo_v2.py:3122`, `app/ponto/calculador/alimentacao.py:100`, `app/ponto/calculador/regras.py:780`, `app/ponto/services/fechamento.py:123`.

O limite exato do escopo já construído em c68, para atribuir cada mudança de x_2 à sua volta original, [nao verificado].

**6. Estado e ordem.** No caminho mensal, há reinicialização das listas, dos marcos, do mapa do dia e de `_l084_do_dia_acusado`. `_intervalo_preparado` é limpo em `finally`. `app/ponto/motor_calculo_v2.py:2711`, `app/ponto/motor_calculo_v2.py:2839`, `app/ponto/motor_calculo_v2.py:3069`, `app/ponto/motor_calculo_v2.py:3119`.

O caminho avulso reinicia a acusação, mas reutiliza `_ec`, `_marcos_do_dia_fn` e o mapa anterior, se presentes. A independência de uma chamada avulsa posterior ao cálculo mensal fica sem certificação. `app/ponto/motor_calculo_v2.py:2225`.

As bordas são ordenadas, porém o rateio por duração, os vãos entre pares e a escolha do portador dependem da ordem recebida. Os trechos R3 são acrescentados posteriormente. `app/ponto/motor_calculo_v2.py:2971`, `app/ponto/motor_calculo_v2.py:2198`, `app/ponto/motor_calculo_v2.py:2216`, `app/ponto/motor_calculo_v2.py:3049`. Equivalência sob permutação dos pares [nao verificado].

**7. Exportada, guarda e escrita.** Os deltas fornecidos não modificam diretamente `GUARDA_COMPETENCIA` nem os escritores de batida. O cálculo mensal trabalha sobre cópias. `app/ponto/services/fechamento.py:773`, `app/ponto/services/fechamento.py:1106`, `app/ponto/motor_calculo_v2.py:2696`.

Existe alcance indireto sobre dinheiro gravado e elegibilidade do export, pelos consumidores do resultado e das pendências. `app/ponto/services/fechamento.py:1462`, `app/ponto/services/fechamento.py:1517`, `app/folha/porta_export.py:189`. Impacto efetivo em competências exportadas [nao verificado].

**8. RED e expectativas antigas.** X_9 registra 208 testes verdes e um único `AssertionError` no mutante c71, na asserção correta do mapa vazio. O alvo corresponde à guarda em `app/ponto/turnos.py:1819` e à asserção em `app/ponto/tests/test_flip_auto_relogio.py:67`.

F9c, B19 e o feriado 15:00–23:00 têm lastro aritmético nas fórmulas da main recuperáveis de x_2. `app/ponto/tests/test_o280_bateria_da_lei.py:3462`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:201`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:183`. Os demais mutantes e a suíte integral [nao verificado].

**9. Delta c70.**

- **a)** As três linhas novas de pendência são compatíveis com o leitor da grade, que acrescenta a ponta mesmo sem recorte do motor. Entretanto, as alterações no pareamento e no mapa do dia podem modificar a alimentação da grade. Os resultados exatos das três fixtures na main [nao verificado]. `app/ponto/tests/test_intervalo_pre_assinalado.py:1297`, `app/ponto/tests/test_intervalo_pre_assinalado.py:1317`, `app/ponto/tests/test_intervalo_pre_assinalado.py:1359`, `app/ponto/janela_he.py:305`.
- **b)** A releitura usa o dia atribuído e não reaplica o desconto. Pode repetir o julgamento, conforme B2. `app/ponto/motor_calculo_v2.py:4019`.
- **c)** O controle c62 justifica preservar a origem, mas não demonstra identidade com a main em todo dia herdado. O contraexemplo do B3 impede certificação geral. `app/ponto/tests/test_intervalo_pre_assinalado.py:207`.
- **d)** A volta da pergunta por par reproduz o corpo antigo da tolerância fora da guarda diária. Dentro da guarda pode zerar pontualidade que anteriormente seria cobrada. Fora dela, o relato continua sem deduplicação por dia. `app/ponto/motor_calculo_v2.py:2412`, `app/ponto/motor_calculo_v2.py:2416`.

**10. Delta c71. Verde no recorte apresentado.** Ambos os dublês carregam a constante e o método da fonte real por AST. As duas asserções antigas foram preservadas. O novo teste verifica duas pontas distantes e cada ponta distante isoladamente. `app/ponto/tests/dia_batida_c1_apoio.py:41`, `app/ponto/tests/dia_batida_c1_apoio.py:149`, `app/chamados/tests/e4_apoio.py:14`, `app/ponto/tests/test_flip_auto_relogio.py:48`, `app/ponto/tests/test_flip_auto_relogio.py:59`, `app/ponto/tests/test_flip_auto_relogio.py:67`.

O mutante fornecido morde pela asserção certa, conforme x_9. O outro dublê com `MotorBase=object` substitui também o módulo de turnos. Nenhum outro dublê alcançando o pareador foi identificado na busca estática. `app/ponto/tests/test_atela_pergunta_sem_par.py:250`. Censo dinâmico completo [nao verificado].

## FILA

1. **Comparação própria das duas pontas no fechamento do turno**, preexistente no trecho que x_2 não altera. `app/ponto/turnos.py:1450`.
2. **Pendência da grade independente do recorte do motor**, mecanismo preexistente que merece conciliação com o relato e a porta de export. `app/ponto/janela_he.py:305`, `app/ponto/services/espelho.py:747`.
3. **Memos preexistentes por data sem reinicialização equivalente à acusação diária**, incluindo previsto, intervalo declarado e decisões HE. O agravamento decorrente dos novos leitores de pausa [nao verificado]. `app/ponto/motor_calculo_v2.py:1398`, `app/ponto/motor_calculo_v2.py:1482`, `app/ponto/motor_calculo_v2.py:1568`.

**Pendente de certificação:** os 15 dias/814 minutos, a lista dos cadastros com pausa além do fim da escala e o DIFF das competências 10/11/12 [nao verificado].

## 18/12 13:39 · sessao c50f9b43cfee · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: achado | proximo: construir o residual pela apuração compartilhada e incluir a carga semanal na prova da lavra O317 | onde: app/ponto/services/fechamento.py:167

# BRIEF DO CONSTRUTOR

PAPEL: construir — mão única, RED pela regra antes do código. `CLAUDE.md:39–49,168–174`

OBRA: EC141-JORNADA-42H-1012-1110 — fatia mínima para fechar corretamente a competência 12/2026, de 21/11 a 20/12 nas empresas com corte 21. `app/docs/PROMPTS.md:3651,3733,3751` · `app/ponto/janelas.py:22–33,66–69`

BASE: `63582266e3c2c61d5480f70b41a00b3a7a3b1872`, informada como INTERVALO c71, acrescida do cadastro x_1 e da O317 f5 x_3. A cópia permite conferir o código da c71. Identidade Git, integração efetiva dos dois patches e pousos em produção [nao verificado]. A PAR encerrou sem pouso e deixou de travar esta obra. `app/docs/BACKLOG.md:2010–2011,2165`

ARQUIVOS:

- `app/core/regua_cct.py` — leitor da vigência por dia e posto comprovado. `app/core/regua_cct.py:297–380`
- `app/core/configuracao_efeito.py` — atualizar a declaração de efeito da carga entregue por x_1. `app/core/configuracao_efeito.py:34–39,254–265`
- `app/core/views_config.py` — corrigir o aviso de carga sem efeito entregue por x_1. `x_1_cadastro.patch`, hunk `app/core/views_config.py:438`
- `app/core/tests/test_carga_semanal.py` — adequar o selo do efeito entregue por x_1. `x_1_cadastro.patch`, arquivo `app/core/tests/test_carga_semanal.py:1–258`
- `app/ponto/motor_calculo_v2.py` — eliminar as referências fixas de carga nos cálculos abrangidos e publicar a classificação dos minutos. `app/ponto/motor_calculo_v2.py:3648–3684,3695,3880–3963`
- `app/ponto/services/fechamento.py` — alimentação, composição, fotografia dos insumos, lavra e guarda da obra. `app/ponto/services/fechamento.py:167,419–444,648,1454–1498`
- `app/ponto/services/espelho.py` — levar a competência correta à autoridade compartilhada. `app/ponto/services/espelho.py:1029,1222–1227,1300`
- `app/ponto/calculador/alimentacao.py` — alimentar o oráculo com a parcela residual decidida pela autoridade comum. `app/ponto/calculador/alimentacao.py:409–428,579–610`
- `app/ponto/services/dia_pago.py` — assegurar que a classificação residual chegue às rubricas lavradas, inclusive quando a partição classificar FT como trabalho comum. `app/ponto/services/dia_pago.py:197–245,280–302`
- `app/folha/export.py` — publicar lacunas e conferir a destinação das rubricas pela porta existente. `app/folha/export.py:802–855,879–912,1094–1144`
- `app/folha/views.py` — conferir K6 sob a trava da entrega no ato desta obra. `app/folha/views.py:103–105,133–140`
- `app/ponto/tests/test_ramo2b_c2u_escopo.py` — atualizar exclusivamente os selos de corpo atingidos pelo aval nominal do motor. `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–82` · `app/docs/PROMPTS.md:3733`
- `app/ponto/tests/test_ec141_competencia_12.py` — arquivo novo proposto para os REDs e mutantes. `CLAUDE.md:39–49,168–174`

## CENSO FECHADO

### Reconferência da c56 para a c71

O delta integral Git entre as duas bases está [nao verificado]. O histórico disponível e o código presente permitem fechar as seguintes mudanças que interessam à EC141.

| Mudança | Consequência para o construtor |
|---|---|
| c57 e c58 levaram a autoridade da pausa à juíza do vínculo, incluindo a origem congelada da célula por `para_dna=True`. | Alimentar a carga pelo vínculo vigente do dia, preservando a origem do DNA usada para apurar a pausa. São perguntas distintas. `app/docs/RELATO.md:9630,9662–9665` · `app/ponto/motor_calculo_v2.py:2044–2088` · `app/escala/alimentacao.py:240–298` |
| c59 corrigiu o dia civil da pausa, a perda da apuração do aberto, os defaults e a interrupção da frota por cadastro indisponível. c60 preservou o tipo declarado no cálculo avulso sem identidade. | O residual lê o dia julgado e os minutos já publicados, inclusive o crédito comprovado de turno aberto. `app/docs/RELATO.md:9730–9737,9742,9756` · `app/ponto/motor_calculo_v2.py:2990–3058,3105–3149` |
| Os selos posteriores cobrem ata legada, herança da pausa, janela fixa, dois dias julgados e L-084. | Preservar os resultados da INTERVALO. A identificação de cada commit posterior à c60 está [nao verificado]. `app/ponto/tests/test_intervalo_pre_assinalado.py:207,293,416,987,1031,1056,1089,1131,1165` |
| O aplicador de pausa está presente nos três motores, inclusive no Partido. | A EC141 recebe a base produzida depois da pausa, sem uma segunda dedução. `app/ponto/motor_calculo_v2.py:2222–2255,3345,3454,3711` |
| A composição da c71 preserva a geometria da virada e o mapa do dia da jornada. | A vigência semanal entra como insumo financeiro. Preservar o pareamento e a atribuição existentes. `app/ponto/services/fechamento.py:155–169,349–392,434–439` |
| O oráculo continua produzindo HE pela referência diária e lendo as pontas do motor para a divisão noturna. | Uma HE semanal publicada somente no motor produziria divergência na segunda lavra. Alimentar o residual comum também nessa composição. `app/ponto/calculador/regras.py:888–929` · `app/ponto/services/fechamento.py:1510–1543` |

### Mapa atualizado das referências de x_2

| Sítio | c71 |
|---|---|
| Base admitida da HE | `app/ponto/motor_calculo_v2.py:284–288` |
| `_aplicar_intervalo`, antes em 2161 | `app/ponto/motor_calculo_v2.py:2222–2255` |
| `MotorBase.calcular_mes`, identidade dos períodos e crédito de abertos | `app/ponto/motor_calculo_v2.py:2696,2851–2926,2990–3058,3105–3149` |
| DSR no motor base | `app/ponto/motor_calculo_v2.py:3150–3240` |
| `Motor12x36.calcular_periodo` e HE diária | `app/ponto/motor_calculo_v2.py:3336–3425` |
| Partido, antes em 3302 e 3496–3526 | `app/ponto/motor_calculo_v2.py:3427,3445,3463,3648–3684` |
| Comercial, constante de 44 h | `app/ponto/motor_calculo_v2.py:3686,3695` |
| Comercial, diária, banco e DSR | `app/ponto/motor_calculo_v2.py:3840–3878,3880–3915,3916–3963` |
| Apuração compartilhada e montagem mensal | `app/ponto/services/fechamento.py:167,419–444,972,991–993` |
| Espelho, antes em 1021 e 1212–1219 | `app/ponto/services/espelho.py:1029,1169,1222–1224,1300` |
| Partição de folga e publicação mensal | `app/ponto/services/fechamento.py:1216–1236,1244–1255` |
| Lavra e fechamento em memória | `app/ponto/services/fechamento.py:1383–1389,1454–1498,1510–1543,2169–2177` |
| PA15, cláusulas anteriormente citadas em LEIS 598/608/618 | `app/docs/LEIS.md:615,625,635` |
| Registro da obra e encerramento da PAR | `app/docs/BACKLOG.md:2010–2011` |

### leitores:

- **Carga e convenção:** `core.regua_cct.regua_para` resolve o vínculo do dia. O leitor `_carga_na_data`, trazido por x_1, seleciona a vigência inclusiva ativa e prioriza o posto sobre a regra geral. `get_motor_cct` tem um retorno antecipado quando o switch convencional está desligado. A entrada da carga será independente desse switch. `app/core/regua_cct.py:297–339,428–458` · `x_1_cadastro.patch`, `app/core/regua_cct.py:299–310`
- **Autoridade comum:** `apurar_por_fatia` monta motores, chama `calcular_mes` e compõe os períodos e seus dias julgados. É o ponto de fechamento do residual depois de reunir as fatias de vínculo. `app/ponto/services/fechamento.py:167,419–444,972,991–993`
- **Ciclo e geometria:** `get_motor` escolhe a classe pela geometria e pelo cadastro. Um ciclo semanal pode usar a classe de geometria 12×36. A incidência semanal ou mensal da EC141 segue o ciclo comprovado, inclusive quando a classe do motor for compartilhada. `app/ponto/motor_calculo_v2.py:3970–4044,4064–4160`
- **Partição da FT:** `particionar_ft` distingue folga remunerada em rubrica própria, feriado em dobro e trabalho comum. O fechamento ainda executa essa partição depois da apuração compartilhada. Antecipar sua resposta para alimentar a classificação residual e reutilizá-la nos leitores. `app/ponto/calculador/regras.py:398–431` · `app/ponto/services/fechamento.py:1224–1255`
- **Mensal, espelho e PDF:** o painel lê `fechamento_lido`, a lista lê `FechamentoMensal` gravado e o espelho chega à apuração por `autoridade_do_periodo`. O resumo visual pode ter extensão diferente da competência financeira. O cartão e o PDF consomem essa composição. `app/ponto/views.py:1005–1015,1157–1163` · `app/ponto/services/fechamento.py:2169–2177` · `app/ponto/services/espelho.py:1222–1224,1293–1326,1363–1370` · `app/relatorios/cartao_pela_celula.py:55–69,289–351` · `app/relatorios/pdf_espelho.py:176–181,292–309`
- **Lavra e Gestão de HE:** `dia_pago.lavrar` recebe os períodos classificados e o mapa dos dias. A Gestão lê a HE lavrada e acrescenta a informação de pontas pendentes pelo espelho. Uma HE residual dentro dos marcos pode aumentar a HE lavrada com zero minutos novos de ponta pendente. `app/ponto/services/dia_pago.py:197–208,768–795` · `app/ponto/services/gestao_he.py:256–279` · `app/ponto/services/he_pendente_lavrado.py:60–96`
- **Outros consumidores da autoridade:** a autorização de HE por período e a conferência da porta do export devem receber a mesma classificação quando abrangerem a competência. `app/ponto/services/autorizacao_he_periodo.py:72–103` · `app/folha/porta_export.py:73–77`
- **TXT:** `classificar_export` determina a entrada do colaborador. `montar_linhas_export` usa o fechamento em memória e o mapa de rubricas. A emissão é em horas, com as unidades próprias dos eventos de falta e afastamento. `app/folha/export.py:215–220,802–855,879–912,1154–1161`

### escritores:

- O cadastro pertence à porta de x_1, `carga_semanal.cadastrar` e `corrigir`, com vigências, fechamento, desativação e trilha transacional. `x_1_cadastro.patch`, `app/core/services/carga_semanal.py:50–129`.
- O motor publica os períodos. `recalcular_fechamento_mes` grava o mensal e chama a lavra de `DiaPago`, incluindo a versão do oráculo quando aplicável. `app/ponto/services/fechamento.py:648,1383–1498,1510–1543`.
- A O317 f5 acrescenta `ContextoDaLavra`, a fotografia de entrada, a conferência da prova e a cobertura de pedidos dentro do ato. `x_3_o317_f5.patch`, `app/ponto/services/efeito_mensal.py:16–152` e `app/ponto/services/fechamento.py:634–769,1776–1801`, linhas resultantes do anexo.
- O TXT entregue é registrado em `ExportacaoDominio`, com conteúdo e hash. `app/folha/views.py:234–237,264–269` · `app/folha/models.py:174–186`.

### DECISOES:

1. **Vigência pelo cadastro, em cada dia da jornada.** Consumir `carga_semanal_min`, `repousos_semana` e `carga_fonte` de x_1. Carregar os dias necessários em lote, inclusive os repousos, usando o vínculo julgado. A exceção documentada de posto vence a regra geral. Para PA3, somar o trabalho do mesmo vínculo no dia e aplicar o menor limite diário comprovado dos postos efetivos. O limite diário depende do título e da grade documentada. A carga semanal de x_1, isoladamente, não demonstra uma divisão diária. Preservar a seleção convencional e tornar verdadeiro o aviso das telas de carga. `app/core/regua_cct.py:328–380,428–458` · `app/ponto/models.py:84–105` · `app/escala/utils.py:2391–2440` · `app/docs/LEIS.md:64` · `app/docs/PROMPTS.md:3680,3733` · `x_1_cadastro.patch`, `app/core/regua_cct.py:299–310`.

2. **Lacuna de cadastro.** Uma resposta `None` deixa indeterminado o teto ou repouso dependente. Publicar os dias, postos, fonte e efeito pendente para o DP. Preservar trabalhado, previsto, batidas e rubricas decididas por fundamento independente. Liberar zero minutos novos pelo componente indeterminado e impedir a liquidação silenciosa dessa parcela pelo export. Uma lavra incompleta quanto à carga também não satisfaz a prova de cobertura financeira integral. Distinguir dia sem vínculo de dia vinculado sem cadastro de carga. `app/escala/alimentacao.py:281–298` · `app/docs/LEIS.md:64,122,138` · `app/folha/export.py:843–849,1094–1144` · `x_1_cadastro.patch`, `app/core/regua_cct.py:299–310`.

3. **Um residual semanal para os ciclos abrangidos.** Compor a semana de segunda a domingo depois das fatias de vínculo.

   - Teto da semana, em minutos, igual à soma da carga vigente de cada dia elegível dividida por sete.
   - Calcular `max(0, base elegível − HE diária já reconhecida − teto)`, respeitando a partição de FT e dobra. A base nasce de `_trabalhado_da_base_da_he`, da pausa e da janela já julgadas.
   - Atribuir à faixa concreta prevista pelo instrumento. No silêncio dele, à última faixa elegível, com o percentual devido e o correspondente split noturno.
   - Usar a precisão dos minutos até a apresentação. Desativar o residual anterior de `semanal_44` e a segunda tolerância desse ramo quando a apuração comum assumir a classificação.
   - Incluir o crédito comprovado dos turnos abertos publicado pela c71. Preservar L-031, L-032, L-084 e L-097. [nao verificado]
   - Para a primeira semana da competência, 16–22/11, ler o antecedente necessário em memória. Publicar apenas as parcelas cujo dia da jornada pertence à competência julgada. O pad atual de batidas e células é insuficiente para abranger a semana inteira.
   - O oráculo diário mantém suas verificações próprias e recebe a parcela residual pela origem publicada. A classificação da HE noturna já transportada pelas pontas entra uma vez. [nao verificado]

   `app/docs/PROMPTS.md:3651,3653,3680` · `app/docs/LEIS.md:79–82,117,119,138` · `app/ponto/motor_calculo_v2.py:284–288,3105–3149,3607,3648–3684` · `app/ponto/janelas.py:9–19` · `app/ponto/turnos.py:1851–1864` · `app/ponto/calculador/regras.py:398–431,888–929`.

   **PA4 condicional.** A hipótese documental de HE75 tem resposta pela regra, mas a representação atual dispõe de HE50 e HE100 e respectivos subconjuntos noturnos. A incidência concreta de HE75 e seu mapeamento [nao verificado]. Se encontrada na 12, resolver sua destinação antes da emissão. `app/ponto/motor_calculo_v2.py:208–226` · `app/folha/models.py:13–36` · `app/folha/export.py:419–475`.

4. **12×36 válida.** A semana serve ao controle. Preservar a HE diária da prorrogação real admitida e apurar o residual mensal pela carga vigente nos dias de vínculo. Aplicar PA1 quando instrumento e grade provarem que a projeção regular completa cabe no teto correspondente. Aplicar PA14 proporcionalizando o teto pelo dia de gala ou nojo, mantendo o trabalho computado pelas batidas. Liquidar a parcela determinada até o corte. A referência mensal usada pelo título e a janela financeira têm funções próprias. Na janela 21/11–20/12 completa, a soma proporcional geral é `(25 × 2640 + 5 × 2520)/7 = 78.600/7 min`. O controle do mês civil de dezembro de PA10 tem referência própria e será concluído quando existirem seus fatos posteriores ao corte. `app/docs/PROMPTS.md:3653,3680,3751` · `app/ponto/motor_calculo_v2.py:3336–3425` · `app/escala/utils.py:2391–2440` · `app/ponto/services/efeito_ausencia.py:10–30`.

5. **Banco pelo título válido.** No comercial, usar a referência de grade pactuada ou de teto proporcional conforme o instrumento. Sem título comprovado, constituir zero débito novo. Na 12×36, destinar à folga adicional exclusivamente o residual estrutural abrangido por cláusula expressa e prazo. Pagar a prorrogação real, o saldo vencido e o saldo de rescisão segundo PA7. Os campos convencionais de compensação servem à triagem, pois ainda não são consumidos pelo cálculo. Resolver a incidência da 12 por lastro concreto. `app/docs/PROMPTS.md:3653,3680` · `app/core/regua_cct.py:72–89` · `app/ponto/motor_calculo_v2.py:3880–3915`.

6. **Repousos, DSR, tolerância e fatos decididos.** Ler os repousos separadamente da carga. PA2 exige o segundo repouso mesmo na exceção pública de 44 h vigente. PA12 admite diferimento ou ciclo especial exclusivamente com requisitos documentados. Compor o DSR uma vez por semana, depois da classificação das extras, preservando a elegibilidade no vínculo parcial e o efeito de falta decidida. PA8 cumpre 5 min por marcação e 10 min absolutos no dia. PA13 preserva os minutos positivos decididos, aplicando o rateio existente. Furo continua pergunta em aberto. O primeiro DSR do horista e o reflexo são tratados pela folha, com zero evento próprio de DSR no TXT do ponto. `app/docs/PROMPTS.md:3170,3680` · `app/docs/LEIS.md:89,115,119,122` · `app/docs/CORTES.md:529` · `app/ponto/motor_calculo_v2.py:3150–3240,3916–3963` · `app/ponto/models.py:890–901` · `app/folha/export.py:95–143,169–185,467–475`.

7. **K6 e competência exportada.** Excluir do ato EC141 toda tripla empresa/mês/ano entregue por `competencia_entregue`. Fazer a seleção antes da apuração para escrita e reconferir sob `travar_entrega`, respeitando a ordem Empresa → Colaborador. O veto antecede também a reutilização de prova O317 e a abertura da porta do TXT. A guarda atual lista 09 e o caminho genérico aceita recálculo de entregue fora dela pela L-113. Vale a proibição específica desta obra, inclusive para 10, 11 e 12 entregue. Preservar mensal, diárias, registro vigente, conteúdo e hash. A eventual diferença informativa usa Pauta DP com entregue e devido em memória. O entregue vem do conteúdo vigente do TXT. Liquidação efetiva [nao verificado]. `app/ponto/services/fechamento.py:39–53,746–799,1106–1140` · `app/folha/export.py:599–619,668–705` · `app/ponto/portas/regen_exportada.py:265–286` · `app/folha/views.py:133–140` · `app/folha/services/vigia_txt.py:53–96,120–192` · `app/pautas/services.py:113–123` · `app/docs/LEIS.md:160–161` · `app/docs/PROMPTS.md:3651,3733,3751`.

8. **PA9 e PA10.** O TXT segue em horas. O DP altera Horas mês para 210 no Domínio, com data de 16/12/2026, antes de calcular dezembro. O aval admite o efeito do divisor 210 sobre a HE de 1–15/12. A jornada iniciada em 20/12 pertence à competência 12, inclusive sua cauda em 21/12. O saldo conhecido somente depois do corte entra uma vez na folha seguinte, marcado com origem dezembro, descontada a parcela já liquidada. A execução desse saldo posterior constitui a próxima fatia. `app/docs/PROMPTS.md:3751` · `app/docs/LEIS.md:77,119` · `app/folha/export.py:34–45,843–855`.

9. **Carga semanal na fotografia da lavra O317. SIM, é insumo obrigatório.** Acrescentar à `_insumos_da_lavra` de x_3 as vigências capazes de interferir na resposta financeira, gerais e específicas, para o envelope efetivamente consultado pelo cálculo. Incluir os postos dos vínculos e os postos efetivos comprovados. Quando a prova de PA3 ler uma ordem de substituição, fotografar também a linha correspondente da ordem.

   A fotografia precisa conservar a identidade, alcance, início, fim, atividade, minutos, repousos e fonte das linhas relevantes, em ordem determinística. A ausência de uma linha aplicável também faz parte da resposta. Usar a alimentação correspondente à fotografia efetivamente consumida pela apuração.

   A inclusão, substituição, desativação, encerramento ou alteração relevante de vigência deve tornar falsa a conferência da prova anterior. A ampliação do envelope para completar a semana inicial inclui as demais autoridades utilizadas nesses dias. Uma prova completa, com iguais insumos e gravado, permite cobertura sem segunda lavra. A publicação e a confirmação continuam dentro do contexto transacional entregue por x_3. `x_3_o317_f5.patch`, `app/ponto/services/fechamento.py:634–769,1050–1066,1776–1801` e `app/ponto/services/efeito_mensal.py:16–152` · `app/ponto/models.py:84–103,1087–1101`.

   **Integração anterior necessária.** O anexo f5 retira o argumento `lavras_regen` de `recalcular_por_evento`. Existem chamados com esse argumento na cópia c71. Conferir o pouso completo da O317 antes de abrir a obra, inclusive a compatibilidade desses chamados. Integração final desses sítios [nao verificado]. `app/ponto/portas/celula.py:570–571,1400–1409` · `app/ponto/portas/regen_exportada.py:211,274–305` · `x_3_o317_f5.patch`, `app/ponto/services/fechamento.py:2436–2510`.

perguntas de lei: 0

PA1–PA8 e PA11–PA14 têm os critérios decididos pelo dossiê e pelo aval de 10/12. PA9 e PA10 foram respondidos literalmente em 11/12. PA15 está registrado como zero dobra convencional na PR000251/2026. A cláusula 10, p. 5, disciplina o adicional noturno, a cláusula 38, pp. 16–17, a 12×36, e a cláusula 25, pp. 11–12, o SDF. PA16 obedece à proibição 

[truncado em 20000 de 41711 caracteres]

## 18/12 13:38 · sessao 5f3d6a77b8b8 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar conferencia e abrir construtor da fatia a | onde: x_6_texto_corrigido.md:13 [nao verificado]

### A. Item D do LAÇO

Os quatro textos foram incorporados no sentido literal.

- Linha 9 — cobertura das chamadas diretas, identidade única e vínculo ao pai.
- Linha 11 — censo fechado, zero DESCOBERTO, zero ilegível e cobertura integral.
- Linha 13 — inclusão das portas comuns, respeitando a pétrea.
- Linha 23 — execução comprovadamente não nascida, identidade incerta, RC bruto e prova da decisão final.

Nenhuma frase anterior contraria essas quatro correções. (`x_4_conferencia_4.md:30-35`, `x_6_texto_corrigido.md:9,11,13,23`)

### B. Aval e lei

Sem contradição remanescente. A cobertura integral, o escritor único, a política externa e a preservação do RC atendem ao aval e às leis aplicáveis. (`x_1_aval.txt:2-6`, `app/docs/LEIS.md:59-65,103`, `x_6_texto_corrigido.md:18-30`)

A marca administrativa no BACKLOG continua exigida pelo aval, expressamente preservado em x_6. Sua aplicação está [nao verificado]. (`x_1_aval.txt:5`, `x_6_texto_corrigido.md:1`)

**Construção e RED, sem bloquear o texto**

- Atomicidade, recuperação de órfãos, identidade do executor e prazo de 2 s. (`x_6_texto_corrigido.md:19-23,30`)
- Censo efetivo das nascentes e ausência de duplicação entre pai e filho. (`x_6_texto_corrigido.md:7-11,24`)
- Preservação da lease e do protocolo da ACORDA. (`bin/acorda.py:195-245`)
- Equivalência do leitor, exigida no RED da b. (`x_6_texto_corrigido.md:16`)

### C. Fatia a

**Pode abrir**, após registrar o contrato e colher o recibo válido da conferência. (`CLAUDE.md:223-225`, `.claude/skills/fila-e-dossie/SKILL.md:36`)

Arquivos previstos:

- `bin/registro_job.py` e selo próprio.
- `bin/suite.sh`, `bin/volta_intermediaria.sh`, `bin/acorda.py`.
- `bin/sombra.sh`, `bin/suite_impacto_host.sh`.

Nenhuma dessas portas integra a JUIZ-FECHADA. (`x_6_texto_corrigido.md:13`, `bin/codex_pergunta.sh:297-302`)

Selos pétreos identificados:

- `bin/tests/test_acorda.sh:60-61`
- `bin/tests/test_suite_rota_pista.sh:15,44`
- `bin/tests/test_sombra_guarda_num_sitio.sh:8`

A necessidade efetiva de alterá-los está [nao verificado]. Se necessária, aplica-se a separação e a dependência da PETREA previstas em `x_6_texto_corrigido.md:14`, conforme `CLAUDE.md:301-305`.

Publicação do contrato e recibo da conferência [nao verificado].

perguntas de lei: 0

## 18/12 13:35 · sessao 6f26470b338b · - · - · origem=Ronald (tmux)

A c71 mantém `apurar_por_fatia` como composição compartilhada, agora com juízo da virada, geometria e identidade dos períodos pelo dia da jornada. O residual deve ser composto depois das fatias, respeitando a partição de folga já existente. `app/ponto/services/fechamento.py:155–169,349–440` · `app/ponto/calculador/regras.py:398–431`

A fotografia de x_3 precisa incluir as vigências de carga e as demais autoridades realmente consultadas para fechar as semanas. O RED deve alterar exclusivamente a vigência entre a primeira lavra e o callback, exigir recusa da prova antiga e nova lavra com o valor corrigido. Há um molde desse teste na cópia. `x_3_o317_f5.patch`, `app/ponto/services/fechamento.py:633–842` · `app/chamados/tests/test_o317_b1_lavra_unica.py:472–529`

A sombra deve chamar `recalcular_fechamento_mes(12, 2026, ..., somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, calcular_devido=True, agora=instante_fixo)` nas duas árvores, preservando lacunas e usando a classificação em minutos dos períodos para explicar causas. O ensaio `diff_frota.medir` executa mutações dentro de rollback, portanto seu método de comparação pode ser aproveitado sem executar a mutação. `app/ponto/services/fechamento.py:648–671,746,2162–2177` · `app/ponto/services/diff_frota.py:45–98,101–126`

A versão oráculo de `DiaPago` também precisa receber a parcela residual pela autoridade compartilhada, pois atualmente recompõe HE diária. `app/ponto/services/fechamento.py:1510–1543` · `app/ponto/calculador/alimentacao.py:579–610` · `app/ponto/calculador/regras.py:888–929`

O pouso completo de x_3 permanece por confirmar, pois o anexo remove o argumento `lavras_regen`, ainda presente nos chamadores da cópia. `app/ponto/portas/celula.py:570–571,1400–1409` · `app/ponto/portas/regen_exportada.py:274–305` · `x_3_o317_f5.patch`, `app/ponto/services/fechamento.py:2436–2449`. SHA Git, dados reais e execução dos REDs [nao verificado].

## 18/12 13:34 · sessao 1279a7ec747b · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: colher recibo e abrir construtor da fatia a | onde: x_6_texto_corrigido.md:13 [nao verificado]

### A. Incorporação do LAÇO

Os quatro textos foram incorporados no sentido literal.

- Cobertura das chamadas diretas, identidade por tentativa e vínculo ao pai. (`x_6_texto_corrigido.md:9`)
- Censo fechado, zero DESCOBERTO, zero ilegível e término com causa. (`x_6_texto_corrigido.md:10`)
- Inclusão das portas comuns na fatia a, respeitando a pétrea. (`x_6_texto_corrigido.md:13-14`)
- Fecho órfão condicionado à prova de morte e à decisão final da porta. RC bruto insuficiente para determinar veredito. (`x_6_texto_corrigido.md:23`)

Nenhuma frase anterior contradiz essas correções. (`x_6_texto_corrigido.md:7-17,19-26`)

### B. Aval e lei

**Sem contradição restante.** O texto respeita L-001, L-003 e L-007, preserva o RC e mantém a política nas portas existentes. A declaração imutável e a marcação do BACKLOG continuam exigidas pelo aval original. (`app/docs/LEIS.md:59-65`, `x_6_texto_corrigido.md:1,19-30`, `x_1_aval.txt:2-6`)

**Lista para construção e RED**

- Provar reserva exclusiva, durabilidade, idempotência e recuperação após morte ou reinício. (`x_6_texto_corrigido.md:20-26`)
- Provar cobertura das chamadas diretas e ausência de duplicação entre pai e filho. (`x_6_texto_corrigido.md:7-11,24`)
- Provar preservação do RC, inclusive falha de registro, RC composto e prazo de 2 s. (`x_6_texto_corrigido.md:8,30`)
- Usar a mensagem efetiva `SELOS HOST: bwrap indisponível` como evidência. (`bin/suite_impacto_host.sh:293`)

### C. Fatia a

**Pode abrir pelo texto conferido**, mediante registro do contrato e recibo válido da reconferência. Esses atos estão [nao verificado]. (`CLAUDE.md:223-225`, `app/docs/PISTA.md:174-180`)

Arquivos da parte comum, todos fora da JUIZ-FECHADA (`x_6_texto_corrigido.md:13`, `bin/codex_pergunta.sh:297-302`):

- `bin/registro_job.py` e selo próprio.
- `bin/suite.sh`
- `bin/volta_intermediaria.sh`
- `bin/acorda.py`
- `bin/sombra.sh`
- `bin/suite_impacto_host.sh`
- Eventualmente `bin/colher_rc.py`, pela extração da mecânica de publicação. (`bin/colher_rc.py:66-85`)

Selos pétreos com cruzamento comprovado:

- `bin/tests/test_acorda.sh:60-61`
- `bin/tests/test_suite_rota_pista.sh:15,44`
- `bin/tests/test_sombra_guarda_num_sitio.sh:8`
- `bin/tests/test_deploy_portoes_antes_do_migrate.sh:16-17`

A necessidade efetiva de alterá-los está [nao verificado]. Se necessária, a parte dependente sai da a e puxa a PETREA, conforme o próprio texto e o rito vigente. (`x_6_texto_corrigido.md:14`, `CLAUDE.md:301-307`)

perguntas de lei: 0

## 18/12 13:33 · sessao f5139c205104 · - · - · origem=Ronald (tmux)

- **K6 e escrita.** `app/ponto/services/fechamento.py:746–799,1106–1140` limita o veto atual às competências guardadas. A EC141 deve filtrar todas as entregues antes da apuração de escrita e reconferir K6 sob a trava de Empresa, anterior à trava do colaborador. `app/folha/export.py:599–619,668–705`.
- **Emissão.** Inserir a conferência antes de `_abrir_porta`, dentro da transação de `gerar_dominio_txt`, que já toma a trava de Empresa. `app/folha/views.py:103–105,133–140`. Cada geração registra novo TXT com conteúdo e hash. `app/folha/models.py:174–186`.
- **Lacuna cadastral.** O classificador ainda carece de tratamento para carga ausente. A montagem simplesmente omite rubricas sem mapeamento. Incluir `app/folha/export.py` na lista fechada. `app/folha/export.py:843–849,1094–1144`.
- **Sombra.** Comparar gravado, motor c71 e motor integrado com `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, calcular_devido=True)`, fixando o mesmo instante e retrato. Usar `classificar_export`, `montar_linhas_export` e `_rubricas_map`. `app/ponto/services/fechamento.py:648–671` · `app/folha/export.py:802–855,879–912,1154–1161`. Pessoa e impacto real [nao verificado].
- **Entregue versus devido.** Consultar K6 com `registro=True` e ler o conteúdo entregue pela autoridade `diff_de_linhas`. `app/folha/services/vigia_txt.py:53–96,120–192`. A Pauta pode usar `itens_pago_x_devido(..., rotulos=('entregue','devido'))`. `app/pautas/services.py:113–123`. O comando existente chama o gravado de pago, portanto esse rótulo exige prova adicional. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:5–20`.
- **PA15.** Já decidido em zero pela CCT. O registro correto é `app/docs/BACKLOG.md:2011`. Cláusula 10, p. 5, em `app/docs/LEIS.md:615`, cláusula 25 do SDF em `:625`, cláusula 38 em `:635`. PA9/10 respondidos em `app/docs/PROMPTS.md:3751`.
- **PA13.** Preservar falta aprovada com minutos positivos. `app/ponto/models.py:890–901`. Rateio e lavra pela autoridade `app/folha/export.py:95–143` e `app/ponto/services/fechamento.py:1151–1165`. A 8792 transmite dias e datas, quando mapeada. `app/folha/export.py:215–220`.
- **PA4.** A hipótese de HE75 do dossiê exige prova documental e rubrica, pois a emissão atual dispõe de HE ordinária, HE100 e feriado. `app/folha/models.py:13–36` · `app/folha/export.py:419–475`. Incidência efetiva [nao verificado].
- **Rótulo de x1.** O patch entregue exibe `ROTULO_SEM_EFEITO` nas telas do novo cadastro, que deve passar a descrever o efeito real. `x_1_cadastro.patch`, hunk de `app/core/views_config.py` +438,89 e `app/core/configuracao_efeito.py` +234,15. Incluir as alterações correspondentes e selos atuais na lista fechada.
- SHA Git e diff direto entre c56 e c71 [nao verificado]. A cópia não possui metadados Git acessíveis.

## 18/12 13:33 · sessao 9272c91db22b · - · - · origem=Ronald (tmux)

A c71 já julga e valora a pausa antes de calcular os períodos. A EC141 deve usar os minutos publicados, incluindo os créditos comprovados em turnos ainda abertos, sem uma segunda dedução de pausa ou novo pareamento. `app/ponto/motor_calculo_v2.py:2952–3069,3105–3149`

- A pausa observa o vínculo julgado e a origem congelada da célula. `app/ponto/motor_calculo_v2.py:2044–2088`
- Dias acusados pela L-084 preservam as fórmulas anteriores de cada motor. `app/ponto/motor_calculo_v2.py:2118–2170`
- O ramo semanal fixo do Partido está em `app/ponto/motor_calculo_v2.py:3648–3678`.
- O banco fixo do Comercial está em `app/ponto/motor_calculo_v2.py:3882–3915`.
- O DSR é calculado na base e novamente no Comercial. A composição compartilhada precisa fechar a semana uma única vez após classificar a HE. `app/ponto/motor_calculo_v2.py:3150–3240,3916–3963`
- A decisão de teto semanal ou mensal precisa seguir o ciclo cadastrado. A classe do motor também representa a geometria de ciclos diferentes. `app/ponto/motor_calculo_v2.py:3970–4044,4064–4160`

Os controles de intervalo, os deslocamentos de linhas e os REDs adicionais foram comunicados ao agente principal. O delta Git integral c56–c71 permanece [nao verificado].

## 18/12 13:31 · sessao d6eb2279dd05 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: fechar cobertura na origem e veredito orfao | onde: x_6_texto_corrigido.md:9

### A. Reconferência

- **Universo:** corrigido na definição. Sobra a porta efetiva. Há chamadas diretas à sombra pelo cron e pelo deploy, fora dos lançadores previstos nas duas fatias. (`x_6_texto_corrigido.md:7-15`, `app/config/crons.py:386`, `bin/deploy.sh:144`)
- **Morte sem `r.rc`:** houve avanço. As três fontes adicionais ampliam a cobertura, mas zero DESCOBERTO ainda não demonstra cobertura integral. (`x_6_texto_corrigido.md:10-11`, `x_1_aval.txt:4`)
- **Executor vivo:** respondido. O recuperador aguarda prova da morte de ambos. (`x_6_texto_corrigido.md:23`)
- **Equivalência do leitor:** respondida como condição obrigatória da fatia b. A demonstração cabe ao RED da b. (`x_6_texto_corrigido.md:15-16`, `bin/hook_stop_fila1.py:715-749`)
- **Comparabilidade histórica e bwrap:** corrigidas. (`x_6_texto_corrigido.md:3-5,9`, `bin/suite_impacto_host.sh:293`)

### B. Contradições e detalhes

Sobram dois problemas de contrato.

1. A cobertura universal exige fechamento do universo das nascentes. (`x_1_aval.txt:4`, `app/docs/LEIS.md:59-61`)
2. Fechar o órfão pelo RC do executor pode registrar um veredito incorreto. O wrapper ainda julga inventário e promoção depois desse RC. (`x_6_texto_corrigido.md:23`, `bin/codex_pergunta.sh:1083-1139,1170-1194`)

Atomicidade, implementação do recuperador, prazo de 2 s e preservação dos RCs compostos são detalhes de construção e RED. (`x_6_texto_corrigido.md:19-26,30`, `CLAUDE.md:22-23`)

### C. Abertura da fatia a

Após corrigir esses dois pontos e colher conferência verde, **sim**. A b conserva dossiê, conferência e pré-requisito da pétrea próprios. (`CLAUDE.md:223-225,293-307`, `x_6_texto_corrigido.md:14-17`) [nao verificado]

Publicação do contrato no RELATO e recibo da conferência [nao verificado].

### D. LAÇO

**DECIDIDO PELA LEI L-001, L-003 e L-007: redesenhar somente a cobertura e o fecho órfão | contestavel**. (`app/docs/LEIS.md:59-65`, `CLAUDE.md:213-220`)

Texto exato para a sessão incorporar em x_6:

- **Linha 9:** «As portas de sombra e selos de host garantem registro também nas chamadas diretas, com identidade única por tentativa e vínculo ao pai quando houver.»
- **Linha 11:** «PRONTO 1 exige censo fechado das nascentes, zero DESCOBERTO, zero ilegível e todos os jobs do período com estado final e causa. Cobertura indeterminada impede declarar PRONTO.»
- **Linha 13:** «A fatia a inclui as portas comuns necessárias à cobertura do item (iii), respeitada a separação da pétrea da linha seguinte.»
- **Linha 23:** «Reserva órfã com execução comprovadamente não nascida pode terminar. Nascimento incerto ou executor vivo mantém o registro aberto. RC do executor é fato bruto. O veredito recuperado exige prova da decisão final da porta. Sem essa prova, SEM CAUSA ou AMBIENTE comprovado.»

Essas correções preservam o objetivo integral e o corte em duas fatias. (`x_1_aval.txt:2-6`, `x_6_texto_corrigido.md:12-17`)

perguntas de lei: 0

## 18/12 13:30 · sessao 4cb19ef80891 · FERIADO-BOTAO-FAIXA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suite, RED e mutantes | onde: app/colaboradores/tests/test_feriado_botao_cortado.py:196

**Diff entregue na cópia.** Dois arquivos alterados.

- [_calendario_grade.html](templates/colaboradores/partials/_calendario_grade.html:99) — cura c1 adaptada, com faixa própria acima da rolagem.
- [test_feriado_botao_cortado.py](colaboradores/tests/test_feriado_botao_cortado.py:196) — testes estruturais, controles e geometria.

**Item 2.** Confirmado. O serviço inicializa `badges`, insere o feriado primeiro e acrescenta os demais badges depois. `dia.feriado` recebe a mesma condição `data in feriados`. Portanto, `dia.badges.0` é a seleção correta. [calendario.py:795](colaboradores/services/calendario.py:795), [calendario.py:865](colaboradores/services/calendario.py:865).

**REDs esperados**

- `test_faixa_feriado_no_mes_tem_espaco_proprio_com_ou_sem_acao` — falha porque a faixa está dentro do conteúdo, em vez de ser filha direta da célula. [test_feriado_botao_cortado.py:203](colaboradores/tests/test_feriado_botao_cortado.py:203)
- `test_geometria_da_faixa_feriado_e_acao_com_quatro_batidas` — falha na geometria da faixa em relação à região rolável. [test_feriado_botao_cortado.py:241](colaboradores/tests/test_feriado_botao_cortado.py:241)

**Mutantes para certificação**

1. Devolver a faixa à região rolável. Ambos os REDs devem matar.
   - Linha 99, antes `layout == 'mes' and dia.feriado and dia.badges`, depois `False`.
   - Linha 164, antes `layout != 'mes' or not dia.feriado or not forloop.first`, depois `True`.
2. Restaurar a dependência da oferta da ação. O RED estrutural deve matar nos casos sem ação.
   - Linha 69, antes `dia.feriado`, depois `pode_editar_dia and dia.feriado`.
   - Linha 105, antes `layout == 'mes' and dia.feriado`, depois `layout == 'mes' and pode_editar_dia and dia.feriado_vira_trabalho_oferecido`.

**Verificação:** `git diff --check` e análise sintática Python passaram. O ambiente local carece de `django.test` e Chromium. Suite, geometria, identidade byte a byte da fita e dos furos e morte dos mutantes seguem [nao verificado], para certificação pelo Code. [nao verificado]

## 18/12 13:27 · sessao 29202a20cf6b · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: fechar universo, cobertura e recuperação dos jobs | onde: x_6_texto_corrigido.md:7-10

**A. Parcial.** Contrato, condição da pétrea, reserva atômica e identidade dos filhos foram respondidos. Sobram cobertura integral, comparabilidade histórica e recuperação com executor ainda vivo. A divergência sobre `bwrap` permanece, pois sua ausência hoje provoca rc 1. (`x_6_texto_corrigido.md:3-30`, `bin/suite_impacto_host.sh:293`). Identidade Git da cópia [nao verificado].

**B. Conta correta.** (75 + 9 + 309)/942 = 393/942 = 41,72%. Denominador inclui SEM CAUSA. O limite estritamente superior a 42% em três dias confere com o aval. A melhora histórica por tentativa continua [nao verificado], devido às duplicatas e unidades diferentes. (`x_2_mapa_parte_a.md:21-40`, `x_6_texto_corrigido.md:3-5`, `x_1_aval.txt:4`).

**C. Ainda encolhe.** A entrada `executa` cobre os `lanca.sh`, mas faltam garantias para sondas, baterias de host e mutantes autônomos. O censo de `r.rc` não detecta jobs que morreram antes de escrevê-lo nem tentativas sem esse recibo. Zero DESCOBERTO por essa régua é insuficiente para declarar PRONTO 1. (`x_2_mapa_parte_a.md:3-8`, `bin/sombra.sh:618-628`, `bin/suite.sh:909-943`, `x_6_texto_corrigido.md:7-10`).

**D. Contrato de cinco linhas corrigido.** Contém falha, timeout, limite, medida, desligamento, reversão e primeiro efeito real. Publicação no RELATO [nao verificado]. (`app/docs/PISTA.md:174-180`, `.claude/skills/raias-e-pouso/SKILL.md:68-72`, `x_6_texto_corrigido.md:26-30`).

O escritor único está especificado, mas sua garantia permanece incompleta. O recuperador pode terminar um registro após a morte do dono enquanto seu executor ainda trabalha. Deve reconciliar a execução antes do veredito irreversível. (`x_6_texto_corrigido.md:17-24`, `bin/codex_admissao.py:148-164`, `bin/suite.sh:912-941`, `app/docs/LEIS.md:65`).

**E. Verde no desenho.** Suite, volta e ACORDA são arquivos comuns. `test_acorda.sh` e `test_suite_rota_pista.sh` são pétreos, assim como qualquer selo que nomeie item da JUIZ-FECHADA. (`bin/codex_pergunta.sh:293-303`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_suite_rota_pista.sh:44`).

A correção retira o lançador dependente e seu selo da fatia a, puxa a PETREA e exige mão única, opus final e APROVA-DIFF. A fatia b segue o mesmo rito. Fluxo, leases e política preservados na implementação [nao verificado]. (`x_6_texto_corrigido.md:12-15`, `CLAUDE.md:293-307`).

**F. Candidato válido, equivalência pendente.** Deve preservar inclusive a prova durante a espera por slot, rejeição de ancestrais e argumentos inertes. Uma falha do registro que deixa o wrapper vivo pode mudar a decisão do Stop. Essa equivalência precisa ser demonstrada antes da migração. (`bin/codex_pergunta.sh:934-971`, `bin/hook_stop_fila1.py:715-749`, `867-922`, `x_6_texto_corrigido.md:14,28`).

perguntas de lei: 0

## 18/12 13:26 · sessao 6baf012ea620 · O317 · construtor · origem=Code

**O317 f5 entregue.** As cinco causas foram tratadas nos arquivos autorizados. [Relatório r.md](r.md:1)

- Três novos casos RED preparados. `app/chamados/tests/test_o317_b1_lavra_unica.py:1508`
- As 72 asserções anteriores foram preservadas, com a contagem atualizada para 73. `app/chamados/tests/test_e4c_f5_duble_conforme.py:35`
- Os cinco mutantes f5 passaram em `git apply --check`. `app/r.md:75`

Os 14 blocos restantes de x_2, a suíte, a morte dos mutantes e a igualdade financeira permanecem **[nao verificado]**. [nao verificado]

Certificação pendente pelo Code e pelo verificador.

## 18/12 13:19 · sessao 660d167ced05 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o universo, completar o contrato e condicionar a fatia a à pétrea | onde: x_6_texto_corrigido.md:7-17

**A. Vermelho anterior — parcialmente respondido.** A régua, o primeiro efeito real, o leitor escolhido e a dependência da pétrea foram explicitados. Sobram a comparabilidade histórica, a cobertura dos lançadores avulsos, o contrato incompleto e os selos pétreos da fatia a. A divergência do mapa sobre `bwrap` permanece (`bin/suite_impacto_host.sh:293`). Identidade Git da cópia [nao verificado].

**B. PRONTO 2 — conta correta.** 393/942 = 41,72%. Numerador, denominador e limite estritamente superior a 42% em três dias conferem. Os 45 são diferença líquida entre as contagens. A identificação de exatamente 45 registros ausentes [nao verificado]. A comparação histórica por tentativa continua sem comprovação. (`x_2_mapa_parte_a.md:21-40`, `x_1_aval.txt:4`, `CLAUDE.md:29-30`).

**C. PRONTO 1 — encolheu.** O aval exige todo job da esteira. Faltam os `lanca.sh` avulsos, suas esperas e vereditos compostos, além da cobertura das candidatas com lançadores anteriores ao pouso. Implantar os quatro lançadores é condição necessária, ainda insuficiente. (`x_1_aval.txt:2-4`, `.claude/skills/relato-e-pendentes/SKILL.md:37`, `bin/suite.sh:815-819`).

**D. Contrato — incompleto.**

- Faltam tratamento de timeout, limite do Codex e condição de desligamento. A reversão precisa contemplar o leitor dependente da fatia b. (`app/docs/PISTA.md:174-180`, `x_6_texto_corrigido.md:15-17`).
- Primeiro efeito real corretamente exigido. O estado `NO AR SEM EFEITO` deve constar no PROXIMO e no verpouso. (`.claude/skills/raias-e-pouso/SKILL.md:68-72`).
- Escritor único é declarado, mas falta definir reserva atômica, autoridade por transição, recuperação de órfãos e tripwire concorrente. A ACORDA hoje descarta o RC terminal. A chamada interna `suite --na-vez` precisa conservar o mesmo ID. (`app/docs/LEIS.md:65`, `bin/acorda.py:207-212`, `bin/suite.sh:886-895`).

**E. Pétrea — fatia a condicionada.** Suite, volta e ACORDA são arquivos comuns. Porém: [nao verificado]

- `test_acorda.sh` nomeia itens protegidos (`bin/tests/test_acorda.sh:60-61`).
- `test_suite_rota_pista.sh` nomeia o certificador (`bin/tests/test_suite_rota_pista.sh:44`).
- Qualquer selo novo que nomeie um item fechado também será pétreo (`bin/codex_pergunta.sh:294-302`).

Se precisar alterar esses selos, a parte dependente deve esperar e puxar a PETREA, com mão única, opus final e APROVA-DIFF. Falta essa condição em x_6. A fatia b prevê o rito correto. Preservação do fluxo e da política na implementação [nao verificado]. (`CLAUDE.md:293-307`, `.claude/skills/fila-e-dossie/SKILL.md:35`).

**F. `_prova_censo` — candidato válido.** Deve consultar o registro preservando obra exata, papel leitura/censo, raiz, UID, identidade e vida do wrapper, inclusive durante as esperas anteriores à execução. Registro órfão ou PID reciclado não pode provar espera. A equivalência depende dos REDs existentes e da recuperação terminal. (`bin/hook_stop_fila1.py:715-749`, `867-922`, `bin/tests/test_hook_esperando_com_prova.sh:211-217`, `232-236`).

perguntas de lei: 0

## 18/12 13:19 · sessao a8e25d9df8a5 · CDV-D2-ROTULO-MENSAGERIA · sonda · origem=Code

RESUMO: achado | proximo: saida simples | onde: mensageria/nucleo/ferramentas.py:1250

**A. Alcance medido**

| Competência | Colabs | Empresas afetadas | Motivos crus |
|---|---:|---:|---|
| 10/2026 | 1 | 1 de 4 | `ferias_com_batida` (1) |
| 11/2026 | 4 | 2 a 3 de 4 | `codigo_dominio_invalido` (3), `ferias_com_batida` (1) |
| 12/2026 | 0 | 0 medidas | Nenhum medido |

Dado fornecido, com cruzamento em `mensageria/nucleo/ferramentas.py:1198` e `app/folha/views.py:16`. Sobreposição de empresas em novembro [nao verificado].

**B.** A chave crua chega ao modelo (`ferramentas.py:1250`, `copiloto.py:379`). O prompt pede linguagem natural (`copiloto.py:295`), mas a guarda não contém essas chaves (`ia.py:24`). A interface exibe a resposta recebida (`app/templates/core/_copiloto.html:187`). Vazamento efetivo ao usuário [nao verificado].

**C.** Não passa na ENTRADA-DE-OBRA (`CLAUDE.md:233-238`).

- Já faz? A fonte possui ambos os rótulos corretos (`app/folha/views.py:19,25`).
- Quanto afeta? Cinco ocorrências mensais, abaixo de dez colabs. Dias [nao verificado]. Dinheiro errado exportado [nao verificado].
- Cabe na origem? Sim, o rótulo já está disponível em `app/folha/retrato_folha.py:78`.

**D.** Não abre obra. Saída simples: lista ao DP, conforme `CLAUDE.md:235-238`.

## 18/12 13:11 · sessao 0c09349c2c13 · ESMERIL-DA-FABRICA · censo · origem=Code

RESUMO: achado | bloqueia 1 | proximo: fechar a cobertura dos lancadores avulsos e puxar o pre-requisito da petrea | onde: bin/acorda.py:195

# ESMERIL-DA-FABRICA — Dossiê do registro do job

**Bloqueio do PRONTO 1:** os quatro lançadores não constituem uma porta universal para os jobs. Existe lançamento avulso pela sessão, e a ACORDA delega a execução a scripts `lanca.sh` externos. Instrumentar somente as quatro portas deixa tentativas sem registro. (`.claude/skills/relato-e-pendentes/SKILL.md:37`, `bin/acorda.py:195-207`)

A identidade Git da cópia e os diffs das worktrees em voo estão [nao verificado]. O censo abaixo usa o código presente e os dados dos anexos. Nenhum arquivo foi criado, editado ou apagado.

## 1. Mapa curto dos lançadores

| Lançador | Nascente | Saída ordinária | Recusa antes da execução |
|---|---|---|---|
| Codex | Argumentos, `CODEX_OBRA`, `CODEX_PAPEL`, hash e insumos | RC do executor, posteriormente julgado pela porta. Construtor via titular da lease, demais papéis via `timeout` | RC 2, 3, 4 ou 75, conforme a etapa. Há recusas anteriores aos dois traps de saída. (`bin/codex_pergunta.sh:112-191`, `483-548`, `664-750`, `874-883`, `1075-1194`) |
| Suite | Argumentos, seleção, árvore, motivo e recursos | RC da rota pista ou do processo da VM, incluindo tradução de determinados RCs | RC 2 por uso, 3 por execução inviável, 71 por infraestrutura, 75 por vez da trava. (`bin/suite.sh:155-182`, `195-287`, `337-364`, `790-849`, `876-943`, `bin/trava_teste.sh:35-42`) |
| Volta | Cópia, base, saída e motivo opcional | Decisão em memória sobre Ruff, suite e selos. RC 0, 1, 2, 3, 71 ou 75 | Uso inválido sai 2 antes da criação das trilhas. `--somente-host` tem caminho próprio. (`bin/volta_intermediaria.sh:16-42`, `43-109`) |
| ACORDA | Plano armado, SHA, RC precedente e `lanca.sh` elegível | Titular lança o script e devolve PID. A ACORDA grava `LANCADO`, mas seu leitor auxiliar descarta o RC final | Pausa, plano inelegível, RC anterior vermelho ou admissão recusada impedem a abertura. (`bin/acorda.py:44-105`, `147-245`) |

### Saídas excepcionais

| Saída | Codex | Suite | Volta | ACORDA | [nao verificado]
|---|---|---|---|---|
| Timeout | Executor limitado em segundos. Construtor tem escalada KILL de 30 s. (`bin/codex_pergunta.sh:158-161`, `1070-1090`) | Prazos de SSH, Git, imagem e trava. Teto global da execução [nao verificado]. (`bin/suite.sh:429`, `501-523`, `559-568`, `876`, `bin/trava_teste.sh:35-38`) | Herdado dos filhos. Selos têm teto individual. (`bin/volta_intermediaria.sh:60-103`, `bin/suite_impacto_host.sh:18-60`) | Espera de resposta do titular de 5 s. Teto global do `lanca.sh` [nao verificado]. (`bin/acorda.py:134-137`, `195-212`) |
| TERM, INT, HUP | Construtor trata os sinais e tenta encerrar o executor antes do fecho. Mesma garantia para os demais papéis [nao verificado]. (`bin/codex_pergunta.sh:489-508`, `1087-1090`) | Na VM, enfileira e repassa sinais, preservando o RC do processo. (`bin/suite.sh:898-943`) | Fecho depende de chegar ao final do script, sem tratador próprio comprovado. (`bin/volta_intermediaria.sh:42-109`) | Titular pode colher o RC do filho sinalizado. O leitor da ACORDA o descarta. (`bin/codex_admissao.py:135-164`, `301-307`, `bin/acorda.py:207-212`) |
| Morte do executor | Titular recolhe RC. Perda do próprio titular pode produzir `LEASE_PERDIDA`. (`bin/codex_admissao.py:148-164`, `bin/codex_pergunta.sh:1083-1085`, `1129-1139`) | Pai usa arquivo temporário ou `wait` inteiro. (`bin/suite.sh:909-941`) | Se o pai sobreviver, decide pelo RC do filho. (`bin/volta_intermediaria.sh:62-103`) | Titular conhece o RC. Publicação de término pela ACORDA inexistente. (`bin/acorda.py:207-212`, `239-245`) |
| Morte do lançador | EOF pode fazer o titular matar o grupo. Fecho durável pelo titular inexistente. (`bin/codex_admissao.py:148-175`, `301-307`) | Publicação final depende do pai sobreviver. (`bin/suite.sh:912-943`) | Pode sobrar `.log` parcial sem `.fim`. (`bin/volta_intermediaria.sh:42-109`) | Pode sobrar `RESERVADO` ou `LANCADO`. O executor tem sessão própria. (`bin/acorda.py:195-245`) |
| Queda da máquina | Recuperador de veredito [nao verificado]. | Recuperador local ou remoto [nao verificado]. | Recuperador [nao verificado]. | Reserva envelhece, mas a trilha não estabelece o destino do executor. (`bin/rc_sem_colher.py:351-369`) |

**Onde ninguém publica conclusão hoje:**

- Codex, antes da instalação dos traps. Depois do primeiro trap, certas recusas emitem somente `CODEX_RESULTADO` no stderr. (`bin/codex_pergunta.sh:121-187`, `547-548`, `669-743`)
- Codex, com `_INI` ausente ou falho, não publica a linha `fim` pelo trap. O sidecar `.rc` depende também do papel construtor e da trava da resposta. (`bin/codex_pergunta.sh:800-831`, `858`)
- Suite, nas recusas iniciais e nos términos ordinários, depende do chamador para o recibo persistente. O arquivo de RC interno é temporário. (`bin/suite.sh:195-212`, `909-943`)
- Volta, no uso inválido, morte do lançador ou falha de escrita antes do `.fim`. As escritas finais não têm confirmação de durabilidade. (`bin/volta_intermediaria.sh:33-42`, `105-109`)
- ACORDA, em toda recusa anterior a `RESERVADO` e em todo término posterior a `LANCADO`. (`bin/acorda.py:227-245`)

**`lanca.sh` solto:** o script externo fica fora da ACORDA quando a sessão o lança diretamente. As chamadas que ele faz ao wrapper, suite ou volta entram nas respectivas portas, mas o job externo, suas recusas, esperas e RC composto continuam sem cobertura própria. O conteúdo dos lançadores reais em `logs/` está [nao verificado]. (`.claude/skills/relato-e-pendentes/SKILL.md:37`, `bin/codex_pergunta.sh:95-101`, `bin/acorda.py:195-207`)

Há ainda um problema de implantação. A inteira de pouso executa `suite.sh` da própria candidata. Uma candidata anterior ao pouso do registro pode continuar usando o lançador antigo. (`bin/suite.sh:815-819`)

## 2. Leitores e escritores do estado atual

### Leitores

- `r.rc` — `acorda._zero/_passo`, `rc_sem_colher._obras_vivas`, `sem_colher_avais`, `colher_rc` e `rito`. (`bin/acorda.py:81-105`, `bin/rc_sem_colher.py:229-281`, `505-532`, `bin/colher_rc.py:35-49`, `bin/rito.py:41-47`)
- `r.md.rc` — entra na varredura genérica de arquivos terminados em `.rc` de `rc_sem_colher`. Consumidores externos [nao verificado]. (`bin/rc_sem_colher.py:253-266`)
- `r.md.id` e demais `<resposta>.id` — triagem B3 e conferência de aval, com verificação de identidade e digest. (`bin/disjuntor.py:1660-1707`, `3590-3668`)
- `<saida>.fim` da volta — leitor de produção [nao verificado]. O contrato de publicação está em `bin/volta_intermediaria.sh:9-13`.
- `<resposta>.lock` — wrapper em exclusão e triagem em trava compartilhada. (`bin/codex_pergunta.sh:973-993`, `bin/disjuntor.py:1678-1701`)
- `chamadas.log` — `codex_limite_estado`, ESTADO, `gerar_codex_estado`, disjuntor e retenção. (`bin/codex_limite_estado.py:49-97`, `185-216`, `bin/gerar_estado.py:258-269`, `bin/gerar_codex_estado.py:176`, `bin/disjuntor.py:3646-3668`, `4675-4677`, `bin/retencao_disco.py:151-182`)
- `limite.log` — `codex_limite_estado.ler`, publicado pelo ESTADO. (`bin/codex_limite_estado.py:21-47`, `bin/gerar_estado.py:258-261`)
- `vagas.log` — `codex_vagas_estado.ler`, publicado pelo ESTADO. (`bin/codex_vagas_estado.py:18-56`, `bin/gerar_estado.py:262-269`)
- `vaga.k.json` — projeção anterior lida pelo próprio wrapper, `rc_sem_colher._jsons_da_obra/_lease_viva`. (`bin/codex_pergunta.sh:382-442`, `bin/rc_sem_colher.py:735-765`)
- `historico/<id>.json` — conferido pelo wrapper antes da publicação do histórico. Outros leitores [nao verificado]. (`bin/codex_pergunta.sh:406-424`)
- `vaga.k`, `meta.lock`, lease da WT, slots — titular, wrapper, ACORDA e sondagem de vida por `rc_sem_colher`. (`bin/codex_admissao.py:93-101`, `179-269`, `bin/codex_pergunta.sh:915-993`, `bin/acorda.py:147-193`, `bin/rc_sem_colher.py:747-765`)
- `disparos.tsv` — ACORDA confere integridade da trilha e `rc_sem_colher._trilha/Acorda` reconstrói reservas e lançamentos. (`bin/acorda.py:227-234`, `bin/rc_sem_colher.py:289-412`)
- `PROXIMO.md` — ACORDA, wrapper, `rc_sem_colher` e colheita. (`bin/acorda.py:44-105`, `bin/codex_pergunta.sh:590-628`, `bin/rc_sem_colher.py:331-348`, `604-650`, `bin/colher_rc.py:86-125`)
- `*.jsonl`, `.err`, `.inventario`, `.recusa` do wrapper — o próprio wrapper lê sessão, eventos, erros e inventário. O Stop também pode provar progresso pelo mtime do JSONL declarado em `ESPERANDO`. (`bin/codex_pergunta.sh:997-1018`, `1115-1167`, `bin/hook_stop_fila1.py:765-851`, `1015-1017`)
- RC temporário da suite — `_espera_rc` e leitura final do `_RCF`. (`bin/suite.sh:925-943`)
- Trava da VM e `.quem` — `trava_teste`, chamadores que consultam `--quem`. (`bin/trava_teste.sh:21-42`)
- Log da suite, recibo da pista, `AMBIENTE`, imagem e SHA — cliente de rota, certificador e retenção de disco. (`bin/suite.sh:684-808`, `bin/pista_certifica.sh:15-25`, `55-75`, `bin/retencao_disco.py:370-409`)
- `.porque` da volta — a própria volta incorpora o conteúdo ao log. (`bin/volta_intermediaria.sh:65-84`)
- Recibos temporários dos selos de host — consumidor do `SELOS_MUNDO_DIR` e bateria correspondente. (`bin/suite_impacto_host.sh:4-14`, `378-437`)

### Escritores

- `r.rc` — `lanca.sh` da sessão, conforme o contrato do wrapper. Implementações reais [nao verificado]. (`bin/codex_pergunta.sh:95-101`)
- `r.md.rc` — `_saida` do wrapper construtor, sob a trava da resposta, com temporário e rename. (`bin/codex_pergunta.sh:808-820`)
- `r.md.id` — wrapper, em RC 0 e resposta promovida desta chamada. (`bin/codex_pergunta.sh:1171-1183`)
- `<saida>.fim` — `volta_intermediaria.sh`, que retira o marcador anterior e cria o novo no fim. (`bin/volta_intermediaria.sh:42`, `108`)
- `<resposta>.lock` — wrapper e triagem abrem o arquivo. O kernel mantém a exclusão. (`bin/codex_pergunta.sh:979-993`, `bin/disjuntor.py:1686-1693`)
- `chamadas.log` — wrapper, linhas `ini` e `fim`. (`bin/codex_pergunta.sh:796-829`, `858`)
- `limite.log` — wrapper, quando reconhece limite do executor. (`bin/codex_pergunta.sh:1148-1157`)
- `vagas.log` — `_LOG_PY` do wrapper, eventos `abriu` e `fechou`. (`bin/codex_pergunta.sh:446-460`, `515`, `749-750`)
- `vaga.k.json` e histórico — `_PROJ_PY`, modos `abre`, `inicia` e `fecha`. (`bin/codex_pergunta.sh:368-442`)
- Leases e slots — kernel, por descritores tomados pelo titular, wrapper e chamadores atuais. (`bin/codex_admissao.py:224-295`, `bin/codex_pergunta.sh:915-993`)
- `disparos.tsv` — ACORDA `_registra`, com flush e fsync, para `SHA_PLANO`, `RESERVADO` e `LANCADO`. (`bin/acorda.py:109-115`, `242-245`)
- `PROXIMO.md` — wrapper `_enc_grava` e `colher_rc`. Outros escritores da sessão [nao verificado]. (`bin/codex_pergunta.sh:590-628`, `bin/colher_rc.py:137-170`)
- JSONL, stderr e resposta nova — executor Codex; o wrapper promove a resposta e grava inventário e recusa. (`bin/codex_pergunta.sh:1075-1106`, `1115-1139`)
- RC temporário da suite — subshell de `_run`; o pai o remove após colher. (`bin/suite.sh:909-941`)
- `.quem` — `trava_teste`, na aquisição e no EXIT. (`bin/trava_teste.sh:39-42`)
- `.log` e `.porque` da volta — volta, suite e seletor de impacto. (`bin/volta_intermediaria.sh:43-107`, `bin/suite.sh:259-277`, `bin/vizinhos_da_volta.py:27-34`)
- Recibo e log remotos — escritor na pista [nao verificado]. A suite é cliente, imprime e, no pouso, guarda temporariamente as provas recebidas. (`bin/suite.sh:659-808`)
- Linhas `AMBIENTE` — `AmbienteDoRunTest.test_imprime_o_ambiente_do_run`. (`app/core/tests/test_ambiente_do_run.py:40-59`)
- Recibos de host — `medir_rc` e preparação temporária de `SELOS_MUNDO_DIR`. (`bin/suite_impacto_host.sh:82-86`, `378-429`)

## 3. Contrato de entrada do registro

Proposta de contrato para o construtor. Os campos são fatos entregues pelas portas atuais. O registro valida identidade e transição, enquanto o julgamento permanece no chamador, conforme `x_1_aval.txt:2-3`.

### Declaração imutável

| Campo | Fonte existente | Unidade e momento da escrita |
|---|---|---|
| `id_job` | `_ID` e identidade remota da pista. (`bin/codex_pergunta.sh:746`, `bin/suite.sh:669-678`) | Identificador exclusivo da tentativa, reservado antes de executar pelo lançador. Identidade comum a todos os tipos ainda precisa nascer. |
| `id_pai` | Relação de chamada da ACORDA e da volta. (`bin/acorda.py:195-245`, `bin/volta_intermediaria.sh:65-81`) | Identificador opcional do job que chamou. Campo explícito atual [nao verificado]. |
| `obra` | `CODEX_OBRA`, caminho do plano, motivo da inteira. (`bin/codex_pergunta.sh:141-144`, `bin/acorda.py:66-79`, `bin/suite.sh:337-345`) | ID textual entregue pelo chamador. Recortes avulsos sem obra declarada ficam com ausência explícita. |
| `tipo` | `CODEX_PAPEL`, `--only`, `--volta`, motivo, tipo do passo da cadeia. (`bin/codex_pergunta.sh:144`, `bin/suite.sh:198-209`, `bin/acorda.py:70-105`) | Enum declarado pelo lançador. |
| `comando` | Argumentos efetivos, `_ARGV`, pedido à pista, chamada do `lanca.sh`. (`bin/codex_pergunta.sh:1072-1082`, `bin/suite.sh:665-668`, `886-895`, `bin/acorda.py:198-202`) | Vetor de argumentos permitidos, preservando fronteiras entre argumentos. |
| `insumos` | Pergunta, anexos, sonda, labels, base, mapa de impacto e script de lançamento. (`bin/codex_pergunta.sh:123-167`, `425-437`, `bin/suite.sh:259-289`, `bin/vizinhos_da_volta.py:27-34`, `bin/acorda.py:66-79`) | Referências autorizadas e digest SHA-256 quando disponível. |
| `recurso_exigido` | CPUSET, memória, paralelismo, prazo, lease e rota solicitada. (`bin/recursos.sh:41-82`, `bin/codex_pergunta.sh:158-161`, `1019-1023`, `bin/suite.sh:193-209`, `601-605`) | CPUs por lista, memória na unidade declarada, paralelismo em processos, tempo em segundos. |
| `arvore` | Hash completo, WT/git-dir, base da volta, medida da suite, SHA da ACORDA. (`bin/codex_pergunta.sh:139`, `425-429`, `641-662`, `bin/suite.sh:144-172`, `611-642`, `bin/acorda.py:62-79`, `bin/volta_intermediaria.sh:39`) | Identidade da árvore pedida, declarada antes da execução. |
| `reservado_em` | Relógio usado nas projeções e na ACORDA. (`bin/codex_pergunta.sh:395-429`, `bin/acorda.py:109-115`) | Instante absoluto com fuso ou epoch. Gravado na reserva. |

A árvore fotografada, imagem efetiva, host remoto e PID podem ser conhecidos somente depois da declaração. Devem entrar como fatos da execução, preservando a declaração original. (`bin/suite.sh:611-678`, `876-895`, `bin/codex_admissao.py:293-301`)

### Estados e veredito

| Campo | Fonte | Escrita |
|---|---|---|
| `reservado` | Reserva ACORDA ou abertura da projeção. (`bin/acorda.py:243`, `bin/codex_pergunta.sh:425-430`) | Uma vez, antes do efeito externo. |
| `rodando` | PID devolvido pelo titular, nascimento do subshell da suite ou aceite remoto. (`bin/codex_admissao.py:301`, `bin/suite.sh:669-678`, `912-913`) | Uma vez, com identidade do executor. Aceite remoto exige distinguir enfileirado de execução comprovada. |
| `executor` | PID, host, identidade remota, início do processo. (`bin/codex_admissao.py:150`, `301`, `bin/hook_stop_fila1.py:678-682`, `bin/suite.sh:678`) | PID inteiro, starttime em ticks, identificador de host e job remoto. Identificador persistente de boot [nao verificado]. |
| `terminado` | Trap, `wait` inteiro, decisão da volta ou recibo remoto. (`bin/codex_pergunta.sh:800-831`, `bin/suite.sh:930-943`, `bin/volta_intermediaria.sh:85-109`) | Uma vez, com instante terminal. |
| `rc_executor` | RC bruto retornado pelo processo, titular ou pista. (`bin/codex_admissao.py:135-164`, `bin/suite.sh:743-750`, `bin/codex_pergunta.sh:1083-1090`) | Inteiro, ou ausência declarada se a execução nunca nasceu. |
| `rc_job` | RC que a porta entrega ao chamador depois das regras atuais. (`bin/codex_pergunta.sh:1146-1194`, `bin/suite.sh:800-808`, `943`, `bin/volta_intermediaria.sh:109`) | Inteiro, ou ausência explícita se o processo morreu sem recibo recuperável. |
| `duracao_s` | Diferença de instantes, já usada pelo wrapper e volta. (`bin/codex_pergunta.sh:814-815`, `bin/volta_intermediaria.sh:107`) | Segundos. Separar espera da duração executada quando houver ambas as medidas. |
| `veredito`, `motivo`, `evidencia` | Decisão do lançador, fato bruto do executor e caminho identificável da prova. (`bin/codex_pergunta.sh:470-475`, `bin/suite.sh:410`, `bin/volta_intermediaria.sh:85-103`) | Um resultado terminal com classe fechada `verde`, `CODIGO`, `AMBIENTE`, `SUPERADO` ou `SEM CAUSA`, motivo estruturado e referência à evidência. |

Recusa anterior à execução admite `reservado → terminado`, sem fabricar PID ou início. O precedente já existe nas reservas publicadas antes do `GO`. (`bin/acorda.py:242-245`)

**Fora do registro:** conteúdo de perguntas, anexos, sonda, prompt, ambiente inteiro, credenciais, tokens, senha de banco, nomes, CPF e argumentos livres que possam carregá-los. O wrapper possui raspagem própria, e a suite possui env-file de credenciais. A bateria de host também manipula dados pessoais temporários. O registro deve receber apenas referências e campos explicitamente permitidos. Digests de valores pessoais ou segredos de baixa entropia também ficam fora. (`bin/codex_pergunta.sh:832-884`, `bin/suite.sh:834-837`, `bin/suite_impacto_host.sh:389-392`, `app/docs/LEIS.md:105`)

## 4. Mecânica M a reaproveitar

| Necessidade | Peça existente | Lacuna |
|---|---|---|
| Identidade | `id_legivel` e `_ID`. (`bin/codex_admissao.py:59-62`, `bin/codex_pergunta.sh:746`) | O formato obra/data/hora/PID depende do relógio e permite colisão após reciclagem. Falta reserva exclusiva do identificador de tentativa. |
| Reserva atômica | `_abre_vaga`, `_tenta`, `_mesmo_inode`, `_abre_wt`; trava de `_passagem`. (`bin/codex_admissao.py:74-101`, `179-192`, `219-269`, `bin/acorda.py:215-245`) | Extrair a primitiva genérica de exclusão. N, vaga, saúde e precedência pertencem às portas atuais. Falta tornar durável a associação reserva–job. |
| Publicação durável | `colher_rc._publica`, com arquivo temporário, fsync, confirmação de versão, rename e fsync da pasta. (`bin/colher_rc.py:54-85`) | Reaproveitar essa publicação física, desacoplando-a da colheita. Para declaração e veredito, falta publicação exclusiva sem substituição. |
| Escrita uma vez | `_PROJ_PY::desta`, conferência de dono e histórico. Como complemento, `retencao_disco.comprimir` usa `os.link` para publicar somente nome novo. (`bin/codex_pergunta.sh:397-442`, `bin/retencao_disco.py:420-458`) | Proibir segunda conclusão divergente, inclusive pelo mesmo dono. A projeção atual aceita novo `fecha` e usa `os.replace`. |
| Prova de vida | `codex_admissao._executa` usa pidfd, `_segura` mantém o protocolo e `_vivo_tit` pede resposta ao titular. (`bin/codex_admissao.py:148-175`, `bin/codex_pergunta.sh:494-503`) | A vida do titular e a do executor são fatos distintos. Falta identidade persistente através de reinício, reconciliação de registros órfãos e prova remota do job aceito. |
| RC observável | `_rc`, `_espera_rc` e arquivo de RC do subshell. (`bin/codex_admissao.py:135-136`, `bin/suite.sh:909-941`) | Guardar RC bruto, RC entregue e evento que motivou a saída antes de descartar qualquer deles. |

A peça mais completa para persistência física já está em `colher_rc._publica`. A peça mais completa para acompanhar processo está em `codex_admissao._executa`. Ambas merecem reaproveitamento, respeitando a fronteira pétrea da segunda. (`bin/codex_pergunta.sh:297`, `bin/colher_rc.py:66-85`, `bin/codex_admissao.py:148-175`)

## 5. Causa do vermelho

O núcleo recebe o fato e publica o veredito. A porta que presenciou o acontecimento fornece a causa específica. (`x_1_aval.txt:2-3`)

| Acontecimento | Causa demonstrável | Quem a conhece na origem |
|---|---|---|
| Codex entrega RC 0 | `verde` da execução, conforme a promoção e o resultado final da porta | Wrapper. (`bin/codex_pergunta.sh:1171-1194`) |
| Codex sem vaga, meta ocupada ou espera de slot vencida | `AMBIENTE`, pelo predicado de recurso indisponível | Wrapper e titular. (`bin/codex_pergun

[truncado em 20000 de 39695 caracteres]

_4239 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
