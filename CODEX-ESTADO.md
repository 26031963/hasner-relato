# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 06:08** · publicado em **22/12/2026 06:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 06:08 · sessao 7afddd574da7 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra do dia e conferir o aval | onde: app/ponto/services/declarar_dia.py:126

```python
import io
import logging
import re
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.juizes import pergunta_viva, pergunta_respondida
from chamados.models import PerguntaDisputa, DecisaoPergunta
from chamados.services.validacao import (
    _e_aceite_de_folga,
    _resposta_de_hora,
)
from colaboradores.models import Empresa
from core.observ import engolidos
from escala.servico_jornada import escala_vigente
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia
from ponto.precedencia import ROTULOS
from ponto.services.declarar_dia import (
    checar_declaracao,
    o_dia_ja_e_folga,
)
from ponto.services.veredito_celula import _perguntas_do_dia

ANO = 2026
MESES = (11, 12)
EMPRESAS_AVAL = {2, 3, 4}
FALHA = object()
erros = []


def erro(etapa, pk, dia, classe):
    erros.append(classe)
    print('ERRO', etapa, pk, dia or '-', classe)


def caso(etapa, pk, dia, fn):
    internas = []
    saida = io.StringIO()
    antes = engolidos()['total']

    # Preserva a classe da excecao interna sem expor mensagem ou traceback.
    def capturar(logger, registro):
        if registro.exc_info and registro.exc_info[0]:
            internas.append(registro.exc_info[0].__name__)
        elif registro.levelno >= logging.ERROR:
            internas.append('RegistroErroSemExcecao')

    resultado = FALHA
    try:
        with redirect_stdout(saida), redirect_stderr(saida), \
                patch.object(logging.Logger, 'handle', capturar), \
                transaction.atomic():
            resultado = fn()
    except Exception as exc:
        erro(etapa, pk, dia, type(exc).__name__)

    faltantes = engolidos()['total'] - antes - len(internas)
    internas.extend(['EngolidoSemClasse'] * max(0, faltantes))

    if saida.getvalue():
        internas.append('SaidaInternaSuprimida')

    for classe in internas:
        erro(etapa, pk, dia, classe)

    return FALHA if internas else resultado


def respondida(p):
    return pergunta_respondida(DecisaoPergunta.composta(p))


def medidas(linhas):
    # Linha: (id pergunta, id pessoa, data).
    return (
        len(linhas),
        len({cid for _, cid, _ in linhas}),
        len({(cid, dia) for _, cid, dia in linhas}),
    )


def placar(rotulo, escopo, linhas):
    n, pessoas, dias = medidas(linhas)
    print(rotulo, *escopo, 'perg', n, 'pessoas', pessoas, 'dias', dias)


def normalizar(texto, nome=''):
    if nome and texto.startswith(nome):
        texto = '<pessoa>' + texto[len(nome):]
    texto = re.sub(
        r'\d{4}-\d{2}-\d{2}|\d{1,2}/\d{1,2}(?:/\d{2,4})?',
        '<data>', texto,
    )
    texto = re.sub(r'\d+', '#', texto)
    return ' '.join(texto.casefold().split())


def rotulo_motivo(texto):
    fixos = {
        'sem vinculo de escala nesse dia': 'SEM_VINCULO',
        'ja e folga': 'JA_FOLGA',
        'dia gerido por calendario; edite o calendario': 'CALENDARIO',
        'o dia ainda nao aconteceu': 'DIA_FUTURO',
    }
    if texto in fixos:
        return fixos[texto]
    if texto.startswith('dia de <data> -- mais de # dias atras'):
        return 'ANTIGUIDADE'
    if 'viola o minimo legal' in texto:
        return 'PISO_INTERVALO'
    if texto.startswith('<pessoa> ja tem folga lancada em '):
        return 'PRECEDENCIA_FOLGA'

    for codigo, titulo in (*Ausencia.TIPO_CHOICES, *ROTULOS.items()):
        prefixo = '<pessoa> ja tem ' + normalizar(titulo) + ' lancado em '
        if texto.startswith(prefixo):
            return 'PRECEDENCIA_' + codigo

    return 'OUTRO'


def classe_irma(p, hoje):
    if not pergunta_viva(p, hoje=hoje):
        return None
    if not respondida(p):
        return 'sem'
    if _e_aceite_de_folga(p):
        return 'folga'
    if _resposta_de_hora(p):
        return 'hora'
    return 'outra'


def previa(colab, dia):
    r = checar_declaracao(
        colaborador=colab, dias=[dia], tipo='folga',
    )
    if r['erros']:
        raise ValueError('ChecarDeclaracaoErros')

    if r['aceitos'] == [dia] and not r['recusados'] and r['ok']:
        return 'ACEITA', None

    if not r['aceitos'] and len(r['recusados']) == 1:
        data, motivo = r['recusados'][0]
        if data == dia and motivo and not r['ok']:
            return 'RECUSA', normalizar(motivo, colab.nome)

    raise ValueError('RetornoChecarInconsistente')


def escala_infratora(colab, dia):
    ec = escala_vigente(colab, dia)
    if ec is None:
        return None

    violacoes = list(ec.tipo_escala.violacoes_intervalo_piso_legal())
    if violacoes:
        return ec.tipo_escala_id
    return None


def medir():
    hoje = timezone.localdate()
    empresas = list(
        Empresa.objects.filter(ativa=True, em_rollout=True).order_by('pk')
    )
    print('DATA', hoje)
    print('EMPRESAS', len(empresas))

    a = defaultdict(list)
    d = defaultdict(list)
    dias_a = defaultdict(list)
    a_sem_respondida = 0

    for empresa in empresas:
        for mes in MESES:
            eid = empresa.pk
            janela = caso(
                'JANELA', eid, None,
                lambda: janela_fechamento(mes, ANO, empresa),
            )
            if janela is FALHA:
                continue

            ini, fim = janela
            print('JANELA', eid, mes, ini, fim)

            perguntas = caso(
                'UNIVERSO', eid, ini,
                lambda: list(
                    PerguntaDisputa.objects.filter(
                        disputa__colaborador__empresa_id=eid,
                        conversa=False,
                        data_evento__range=(ini, fim),
                    ).select_related(
                        'disputa__colaborador__empresa',
                        'disputa__chamado',
                        'celula',
                        'chamado_destino',
                    ).prefetch_related('decisoes').order_by('pk')
                ),
            )
            if perguntas is FALHA:
                continue

            for p in perguntas:
                dia = p.data_evento
                cid = p.disputa.colaborador_id

                try:
                    folga = _e_aceite_de_folga(p)
                    carimbo = (
                        p.via_resolucao == PerguntaDisputa.VIA_ADMIN_DECIDIU
                        and p.materializada_em is not None
                    )
                except Exception as exc:
                    erro('CANDIDATA', p.pk, dia, type(exc).__name__)
                    continue

                if not (folga or carimbo):
                    continue

                viva = caso(
                    'VIVA', p.pk, dia,
                    lambda: pergunta_viva(p, hoje=hoje),
                )
                if viva is FALHA or not viva:
                    continue

                respondeu = caso(
                    'RESPONDIDA', p.pk, dia, lambda: respondida(p),
                )
                linha = (p.pk, cid, dia)

                if folga:
                    a[eid, mes].append(linha)
                    dias_a[eid, mes, cid, dia].append((p, respondeu))
                    if respondeu is False:
                        a_sem_respondida += 1

                if carimbo and respondeu is True:
                    d[eid, mes].append(linha)

            placar('A_EMP', (eid, mes), a[eid, mes])

    a_total = []
    d_total = []

    for mes in MESES:
        am = [r for (_, m), ls in a.items() if m == mes for r in ls]
        dm = [r for (_, m), ls in d.items() if m == mes for r in ls]
        placar('A_COMP', (mes,), am)
        placar('D_COMP', (mes,), dm)
        a_total.extend(am)
        d_total.extend(dm)

    placar('A_TOTAL', (), a_total)
    placar('D_TOTAL', (), d_total)
    print('A_SEM_RESPONDIDA', a_sem_respondida)

    # Aval fornecido: x_2_aval.txt:2. Recontagem [nao verificado].
    aval = [
        r for (eid, mes), ls in a.items()
        if mes == 12 and eid in EMPRESAS_AVAL
        for r in ls
    ]
    n, pessoas, dias = medidas(aval)
    print('AVAL_BASE', 12, 'perg', 291, 'pessoas', 51)
    print('AVAL_SOMBRA', 12, 'perg', n, 'pessoas', pessoas, 'dias', dias)
    print('AVAL_DELTA', 'perg', n - 291, 'pessoas', pessoas - 51)
    print('AVAL_EMPRESAS_PRESENTES',
          len(EMPRESAS_AVAL & {e.pk for e in empresas}))

    hist = Counter()
    pessoas_com_irma = set()
    c = Counter()
    motivos = Counter()
    motivos_perg = Counter()
    escala_linhas = []
    escala_aval = []
    piso_recusado = []

    for (eid, mes, cid, dia), alvos in sorted(dias_a.items()):
        colab = alvos[0][0].disputa.colaborador
        linhas_dia = [(p.pk, cid, dia) for p, _ in alvos]
        n_a = len(alvos)

        # Um aceite representativo por dia. As demais respostas de A
        # continuam no universo de irmas.
        principal = min(
            alvos,
            key=lambda item: (item[1] is not True, item[0].pk),
        )[0]

        irmas = caso(
            'B_GRUPO', cid, dia,
            lambda: list(_perguntas_do_dia(colab, dia).order_by('pk')),
        )
        if irmas is not FALHA:
            ids_grupo = {p.pk for p in irmas}
            for p, _ in alvos:
                if p.pk not in ids_grupo:
                    erro('B_GRUPO', p.pk, dia, 'PerguntaAusente')

            cont = Counter()
            for p in irmas:
                if p.pk == principal.pk:
                    continue
                classe = caso(
                    'B_IRMA', p.pk, dia,
                    lambda: classe_irma(p, hoje),
                )
                if classe is not FALHA and classe is not None:
                    cont[classe] += 1

            n_resp = cont['folga'] + cont['hora'] + cont['outra']
            hist[n_resp] += 1
            if n_resp:
                pessoas_com_irma.add(cid)

            print('B_DIA', eid, mes, cid, dia,
                  'folga', cont['folga'], 'hora', cont['hora'],
                  'outra', cont['outra'], 'sem', cont['sem'])

        pre = caso('C_CHECAR', cid, dia, lambda: previa(colab, dia))
        estado = 'ERRO'

        if pre is not FALHA:
            estado, motivo = pre
            c[estado] += 1
            c[estado + '_PERG'] += n_a

            if motivo is not None:
                rotulo = rotulo_motivo(motivo)
                motivos[rotulo, motivo] += 1
                motivos_perg[rotulo, motivo] += n_a

                if rotulo == 'OUTRO':
                    erro('C_MOTIVO', cid, dia, 'MotivoNaoMapeado')
                if rotulo == 'PISO_INTERVALO':
                    piso_recusado.extend(linhas_dia)
                    print('C_RECUSA_PISO', eid, mes, cid, dia, n_a)

        ja = caso(
            'C_JA_FOLGA', cid, dia,
            lambda: o_dia_ja_e_folga(colab, dia),
        )
        if ja is True:
            c['JA_FOLGA'] += 1
            c['JA_FOLGA_PERG'] += n_a

        tipo = caso(
            'C_ESCALA', cid, dia,
            lambda: escala_infratora(colab, dia),
        )
        if tipo is not FALHA and tipo is not None:
            escala_linhas.extend(linhas_dia)
            if mes == 12 and eid in EMPRESAS_AVAL:
                escala_aval.extend(linhas_dia)

            print('C_ESCALA_VIOLADA', eid, mes, cid, dia,
                  'tipo', tipo, 'checar', estado, 'perg', n_a)

    print('B_RESPONDIDAS',
          'dias', sum(n for k, n in hist.items() if k),
          'pessoas', len(pessoas_com_irma))

    for n_irmas, n_dias in sorted(hist.items()):
        print('B_DIST', n_irmas, n_dias)

    for chave in ('ACEITA', 'RECUSA', 'JA_FOLGA'):
        print('C', chave, 'dias', c[chave],
              'perg', c[chave + '_PERG'])

    # Agrupa pela mensagem normalizada em memoria.
    # Exporta somente rotulo controlado, id do grupo e contagens.
    for grupo, chave in enumerate(sorted(motivos), 1):
        rotulo, _ = chave
        print('C_MOTIVO', grupo, rotulo,
              'dias', motivos[chave],
              'perg', motivos_perg[chave])

    placar('C_RECUSA_PISO_TOTAL', (), piso_recusado)
    placar('C_ESCALA_TOTAL', (), escala_linhas)
    placar('C_ESCALA_AVAL', (12,), escala_aval)

    if timezone.localdate() != hoje:
        erro('HORIZONTE', 0, hoje, 'MudancaDeDia')


try:
    if (
        not getattr(settings, 'HASNER_SOMBRA', False)
        or connection.settings_dict['NAME'] != 'sombra'
        or connection.settings_dict['HOST'] != 'sombra_db'
        or connection.in_atomic_block
    ):
        raise RuntimeError('GuardaSombra')

    with schema_context('juliani'), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
            )
            cursor.execute('SELECT current_database(), current_schema()')
            if cursor.fetchone() != ('sombra', 'juliani'):
                raise RuntimeError('GuardaBancoSchema')

        medir()
        transaction.set_rollback(True)

except Exception as exc:
    erro('UNIVERSO', 0, None, type(exc).__name__)

print('ERROS', len(erros))
if not erros:
    print('FIM_OK')
```

- Universo e janela — `app/colaboradores/models.py:40`, `app/ponto/janelas.py:66`.
- Vida, resposta e leitura composta — `app/chamados/juizes.py:936`, `app/chamados/juizes.py:1745`, `app/chamados/models.py:5150`.
- Folga e hora — `app/chamados/services/validacao.py:509`, `app/chamados/services/validacao.py:196`.
- Agrupador das irmãs — `app/ponto/services/veredito_celula.py:161`.
- Dry-run e folga preexistente — `app/ponto/services/declarar_dia.py:126`, `app/ponto/services/declarar_dia.py:78`.
- Escala vigente e violações — `app/escala/servico_jornada.py:15`, `app/escala/models.py:830`.
- **Achado C:** a recusa por intervalo irregular citada no backlog pertence à edição do template. `C_ESCALA_AVAL` mede o passivo de cadastro. A recusa efetiva pelo aceite O199 permanece [nao verificado]. `app/chamados/services/limbo_folgas.py:66-91`, `app/docs/BACKLOG.md:2993`.
- Motivos e exceções internas — `app/ponto/precedencia.py:514`, `app/core/observ.py:60-83`.
- Travas de sombra — `app/config/settings/sombra.py:47-60`, `bin/sombra.sh:257`.
- Conteúdo de `r.md` entregue aqui conforme a restrição de somente leitura. Execução e contagens [nao verificado].

## 22/12 06:01 · sessao fa8113f33d17 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · leitura · origem=Code

RESUMO: achado | proximo: reformular D5 pela candidata (b), provar a origem do ato e reconferir o escopo | onde: app/chamados/juizes.py:1620

## 1. Decisão pela lei escrita

**Escolho (b).** O HX-ADMIN-DECIDE-O-DIA determina que a decisão explícita do administrador sobre o mesmo dia vence a resposta do colaborador, conservando-a no histórico com trilha. A O199 determina que aceitar folga é decidir o dia. As duas regras, juntas, respondem ao problema. (`app/chamados/juizes.py:1620-1626`, `app/docs/BACKLOG.md:1659`, `2946`)

A sobrevivência das irmãs respondidas era conhecida. A O261-E F1 contornou o problema permitindo que aceites sucessivos encerrassem cada irmã. O aval atual exige um único aceite. (`app/chamados/services/validacao.py:572-578`)

- **(a) não serve porque** transforma uma decisão sobre o dia em várias validações individuais. A irmã respondida com hora demonstra o erro dessa representação. O RED existente exige expressamente zero validações dessa irmã. (`app/chamados/tests/test_o199_botao_da_folga.py:185-206`)
- **(c) não serve porque** retratação significa que o fato que originou a pergunta deixou de ser verdadeiro, retirando-a da identidade daquele fato. A via aplicável à decisão administrativa já existe, `admin_decidiu`. Ampliar o selo para permitir retratação nesse caso mudaria o significado da via. (`app/chamados/models.py:3112-3133`, `3950-3995`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:554-575`)

### A prova exigida por (b)

O ato principal é a `VALIDACAO` assinada de `FOLGA_CONTESTA`. Nas irmãs, o fechamento registra `SILENCIO` e o carimbo `VIA_ADMIN_DECIDIU`, com autor, instante e resposta preservada. (`app/chamados/services/validacao.py:163-177`, `app/ponto/services/veredito_celula.py:209-220`)

Há três insuficiências importantes.

- `FolgaDia` é uma foto do cadastro, sem autor da decisão. (`app/escala/models.py:1740-1758`)
- `SILENCIO` e `admin_decidiu` também aparecem no encerramento administrativo da disputa e no backfill. Juntos, ainda não identificam aquele aceite específico. (`app/chamados/models.py:2354-2374`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:356-362`)
- Usar `ato_motivo` como discriminador de máquina reincidiria no problema tratado pelo corte F2. O campo serve à trilha textual. (`app/docs/CORTES.md:685`, `app/chamados/models.py:4862-4881`)

O corte de 24/11 também preservou expressamente `declarar_dia` fora da mudança do Resolver. Portanto, a ampliação deve alcançar o aceite individual de folga, conforme o novo aval. (`app/docs/CORTES.md:742`)

## 2. Quem mais lê e impacto na frota

Censo nominal dos consumidores do C6 e das suas reduções, por família.

| Família | Sítios |
|---|---|
| Autoridade e reduções | `app/chamados/juizes.py:936`, `1698`, `1704`, `1720`, `1869`, `1976`, `2646`, `2702` |
| Fechamento, carimbo e ressuscitação | `app/chamados/models.py:420`, `471`, `743`, `1652`, `2146`, `2287`, `3718`, `3904`, `4293` |
| Fio e ações administrativas | `app/chamados/services/fio.py:437`, `538`, `975`, `996`, `1171`, `1402`, `2767`, `2772`, `app/chamados/services/acoes_chamado.py:363`, `app/chamados/services/acoes_disputa.py:174`, `app/chamados/views.py:1286`, `1493`, `app/chamados/views_cobrar.py:172` |
| Central e colaborador | `app/chamados/services/tarefa_do_dia.py:694`, `698`, `app/chamados/services/pergunta_no_app.py:69`, `223`, `app/chamados/services/cobranca.py:242`, `app/api/views.py:2581`, `app/api/foto_recebida.py:126` |
| Emissão e materialização | `app/chamados/services/disputa_emissao.py:1690`, `2122`, `2337`, `2410`, `app/chamados/services/materializacao.py:2346`, `app/chamados/services/validacao.py:437` |
| Reconciliação e vigias | `app/chamados/reconciliador.py:403`, `623`, `849`, `957`, `1400`, `2060`, `app/chamados/services/vigia_fio.py:770`, `830`, `app/chamados/services/relavra_via.py:255`, `app/chamados/rejuncao.py:149`, `app/chamados/services/raiox.py:59` |
| Competência, folha e calendário | `app/chamados/services/competencia_trancada.py:144`, `167`, `app/folha/previa.py:154`, `app/colaboradores/services/calendario.py:244`, `636`, `app/colaboradores/services/desligamento.py:287`, `app/colaboradores/services/drawer.py:109` |
| Dia e cartório | `app/ponto/services/veredito_celula.py:208`, `299`, `508`, `app/ponto/services/dia_do_colab.py:75`, `app/ponto/services/cartorio.py:1654`, `1993` |

O censo é de referências no código. A execução de todos esses caminhos permanece [nao verificado].

A guarda do botão também tem quatro leitores diretos, na numeração atual da cópia. (`app/chamados/services/fio.py:547`, `app/chamados/templatetags/chamados_tags.py:299`, `306`, `app/colaboradores/services/calendario.py:129`)

**Classe de impacto fora do clique:** perguntas respondidas anteriormente carimbadas `admin_decidiu`, incluindo declarações administrativas de dia e encerramentos de disputa. Tornar essa via terminal genericamente poderia retirar essas perguntas das filas sem uma decisão nova. (`app/ponto/services/declarar_dia.py:236`, `app/ponto/services/veredito_celula.py:608`, `app/chamados/models.py:2363-2374`)

Antes de autorizar qualquer ampliação desse alcance, a sessão deve:

1. Comparar BASE × candidata chamando `chamados.juizes.pergunta_viva` no mesmo horizonte temporal, sobre todo o universo candidato.
2. Estratificar as transições por origem do ato, competência, colaboradores, dias e minutos, incluindo respostas posteriores ao carimbo e o controle da competência anterior.
3. Conferir consequências nas filas e na retenção da folha, empregando as autoridades existentes.

É a medida exigida pela L-003 e pela ENTRADA-DE-OBRA, item 2. (`app/docs/LEIS.md:61`, `CLAUDE.md:250-280`, `app/chamados/services/vigia_fio.py:296`, `524`)

O tamanho desse passivo, as mudanças de retenção e os minutos envolvidos estão [nao verificado].

## 3. Contrato da cura

**Origem:** `fechar_o_fio_do_dia`. **Juiz:** o degrau existente da resposta em `_pergunta_viva_calc`. **Escritor:** `fechar_por_admin`, pela sequência de decisões existente. (`app/ponto/services/veredito_celula.py:174-220`, `app/chamados/juizes.py:1595-1640`, `app/chamados/models.py:3724-3742`)

### Desenho recomendado

A prova mais localizada é vincular estruturalmente o `SILENCIO` da irmã à `VALIDACAO` do aceite principal. A sequência já possui escritor único, que retorna os atos gravados. O vínculo pode ser lido na carga de decisões existente, sem consultar outra pergunta por cartão. Trata-se de uma proposta de implementação, seguindo o precedente de proveniência tipada dos atos. (`app/chamados/models.py:4862-4881`, `5024-5064`, `5296-5355`)

Isso exige uma ampliação nominal do brief. A proibição de mexer em `models.py` do x_2 impede aplicar esse desenho no escopo atual. Além disso, a composição canônica proíbe ler a sequência por fora para julgar perguntas. (`app/chamados/models.py:5150-5163`; restrição do x_2 fornecido)

O contrato é:

- Sob a trava Empresa → Colaborador, reconferir autorização, competência, dia, resposta e população viva do mesmo dia de turno. Capturar as vivas antes da declaração, como a porta de veredito já faz. (`app/chamados/services/validacao.py:763-834`, `app/ponto/services/veredito_celula.py:161-173`, `508`)
- Gravar um único aceite principal. Depois de confirmada a folga, nova ou preexistente, fechar as irmãs pela porta existente, com a prova daquele aceite, dentro da mesma transação. (`app/chamados/services/validacao.py:560-630`, `app/ponto/services/declarar_dia.py:197-241`)
- O C6 reconhece a decisão assinada que alcançou a resposta. O horizonte usa a ordem temporal da sequência, inclusive o desempate por PK. (`app/chamados/models.py:5066-5084`, `app/chamados/juizes.py:1572-1640`)
- A idempotência distingue a repetição do mesmo ato de uma irmã ainda viva com carimbo anterior. A guarda atual de `fechar_por_admin` retorna `False` para qualquer carimbo anterior da mesma via, caso que precisa entrar no RED. (`app/chamados/models.py:3732-3742`)
- Recusar POST tardio de irmã efetivamente encerrada, inclusive quando outra pergunta de outro dia mantém a disputa aberta. A validação atual verifica resposta e validação anterior, o que torna insuficiente testar somente o encerramento do chamado. (`app/chamados/services/validacao.py:790-834`, `app/chamados/services/fio.py:970-996`)

Preservar a declaração única, uma trilha do aceite do dia, o `SILENCIO` individual das irmãs, o texto das respostas, Cadastro x Realidade, O246 e as guardas da O121. (`app/docs/BACKLOG.md:1659`, `1683`, `1726`, `2946`, `app/docs/LEIS.md:160-161`)

### REDs pela regra, antes da cura

| Caso | Gabarito |
|---|---|
| Quatro respostas de folga | Um clique, uma declaração, quatro perguntas encerradas, uma trilha do aceite. `app/docs/BACKLOG.md:1659`, `2946` |
| Irmã com hora e irmã muda | Ambas encerradas, hora preservada, zero validações da irmã. `app/chamados/tests/test_o199_botao_da_folga.py:185-206` |
| Dia já declarado | Clique encerra as irmãs, zero nova declaração. `app/chamados/services/validacao.py:566-589` |
| Irmã viva previamente carimbada | O novo ato efetivo encerra a irmã uma vez. `app/chamados/models.py:3732-3742` |
| Folga de calendário, cron ou encerramento genérico | Preservada a regra vigente do C6 em ausência da decisão humana específica. `app/chamados/juizes.py:1620-1634`, `app/chamados/models.py:2363-2374` |
| Resposta posterior legítima | Viva quando o ato anterior não a alcançou e os demais degraus do C6 a conservam. `app/chamados/models.py:4134-4149`, `app/chamados/juizes.py:1580-1640` |
| Outro dia ou conversa | Fora do fechamento. `app/ponto/services/veredito_celula.py:161-173` |
| Reenvio pelos dois POSTs, inclusive disputa ainda aberta | Zero escrita ou trilha adicional. `app/chamados/services/validacao.py:790-834` |
| Recusas, horas inválidas e guardas D1–D4 | Preservar todos os REDs da f1. `app/chamados/tests/test_o199_botao_da_folga.py:142-337` |

**Mutantes adicionais:** aceitar `admin_decidiu` isoladamente, aceitar folga de cadastro como prova humana, dispensar o vínculo ao aceite, inverter a ordem temporal, ignorar irmã previamente carimbada, fechar outro dia e permitir POST tardio da irmã. Todos devem ser mortos pelos casos acima. (`app/chamados/juizes.py:1620-1640`, `app/chamados/models.py:3732-3742`, `app/ponto/services/veredito_celula.py:161-220`)

**ARQUIVOS propostos para o contrato integral revisado** — inclui a ampliação técnica necessária. A migration abaixo é nome proposto [nao verificado], ainda não construída.

```text
ARQUIVOS: app/chamados/services/fio.py app/chamados/services/materializacao.py app/chamados/services/validacao.py app/chamados/templatetags/chamados_tags.py app/ponto/services/veredito_celula.py app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py app/chamados/tests/test_o199_botao_da_folga.py app/chamados/services/acoes_disputa.py app/chamados/views.py app/chamados/juizes.py app/ponto/services/declarar_dia.py app/chamados/models.py app/chamados/migrations/0062_decisao_aceite_folga_origem.py app/chamados/tests/duble_pergunta.py
```

A extensão do dublê decorre do selo de conformidade da leitura composta. (`app/chamados/tests/duble_pergunta.py:17-34`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:52-68`)

`LEI-AKITA: origem=app/ponto/services/veredito_celula.py:174, testemunha=app/chamados/juizes.py:1595, RED=app/chamados/tests/test_o199_botao_da_folga.py:185, quem-mais-le=censo acima, juizes novos=0, padrao=Single Writer Principle` (`app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:146`)

## 4. Irmã respondida com hora

Fecha junto e conserva a hora declarada no histórico. O supervisor decidiu que o dia era folga, e essa decisão prevalece sobre a resposta de horário. Nenhuma batida é plantada pela irmã e nenhuma aprovação individual de hora deve ser registrada. (`app/chamados/juizes.py:1620-1626`, `app/chamados/tests/test_o199_botao_da_folga.py:185-206`)

O supervisor deve ver o dia decidido, sem ação de validação pendente nas irmãs. O fio conserva o histórico e o detalhe filtra pelas perguntas vivas. Se outro dia ainda exigir atendimento, o respectivo fio permanece aberto. A apresentação depois da cura deverá ser provada pelo RED de tela. (`app/chamados/services/fio.py:400-443`, `app/chamados/services/acoes_chamado.py:355-369`)

## 5. Imports de `timezone`

**Manter os cinco imports locais.** O predicado `_e_aceite_de_folga` é puro e passou a ser consumido pela testemunha e pela guarda. As funções que usam o relógio continuam importando-o no próprio sítio de uso. (`app/chamados/services/validacao.py:168`, `310`, `390`, `480`, `516-518`, `1183`, `app/chamados/services/materializacao.py:872-878`)

Isso preserva a testabilidade sem banco da autoridade compartilhada. (`app/chamados/tests/test_fio_k6_sem_banco.py:31-54`)

## 6. Teto

**Uma fatia continua sendo um recorte coerente.** A confirmação de que cabe nas duas voltas depende da ampliação técnica do contrato, da sonda de impacto e do RED-CERTO, incluindo o teto do modal. Duas voltas disponíveis conforme x_2, execução não conferida [nao verificado]. (`CLAUDE.md:151-154`, `277-283`, `app/chamados/tests/test_selo_teto_modal.py:155-163`)

No escopo literal original, D5 permanece vermelho por falta de autorização dos arquivos necessários à prova proposta. (`app/docs/LEIS.md:62`, `app/chamados/models.py:5150-5163`)

A recontagem das 291 respostas, a lista das recusas por escala antiga infratora e o smoke real permanecem [nao verificado]. (`app/docs/BACKLOG.md:2946`, `2993`)

## 7. Falta lei?

**Zero perguntas de lei.** O HX-ADMIN-DECIDE-O-DIA e a O199 respondem ao mérito. O que falta é ajustar o escopo técnico para que a decisão fique comprovada pela trilha canônica, sem produzir absolvições indevidas na frota. (`app/chamados/juizes.py:1620-1626`, `app/docs/BACKLOG.md:1659`, `2946`, `app/docs/LEIS.md:65`)

## 22/12 05:57 · sessao 4aaa2809ad07 · - · - · origem=Ronald (tmux)

**Conclusão:** a candidata (b) responde ao aval, mediante prova do ato humano que alcançou a resposta. A folga lançada, isoladamente, é insuficiente. A extensão deve respeitar o corte que preservou `declarar_dia` fora do Resolver. (app/chamados/juizes.py:1620-1634; app/docs/CORTES.md:742; app/docs/BACKLOG.md:2946.)

- A irmã deve conservar a resposta, inclusive uma hora divergente, na trilha do dia decidido. Sua validação individual e o plantio de batida seriam indevidos. (app/chamados/juizes.py:1620-1627; app/ponto/services/veredito_celula.py:209-220.)
- A prova exige o aceite assinado de `FOLGA_CONTESTA`, o carimbo `admin_decidiu` e o ato de encerramento da irmã, temporalmente compatíveis. `FolgaDia` não guarda autor, `SILENCIO` também existe no fechamento de disputa e no backfill, e `ato_motivo` tem significado textual próprio. (app/chamados/services/validacao.py:163-177,566-619; app/escala/models.py:1740-1758; app/chamados/models.py:2354-2373,4871-4880; app/chamados/management/commands/backfill_decisoes_pergunta.py:356-362.)
- Uma resposta nova que não tenha sido alcançada pelo ato humano continua sujeita ao C6. O POST tardio sobre irmã efetivamente encerrada deve ser recusado, inclusive se a disputa permanecer aberta por outro dia. (app/chamados/juizes.py:1572-1640; app/ponto/tests/test_resolver_passa_na_frente.py:330-339; app/chamados/services/fio.py:970-996; app/chamados/views.py:522-537.)
- A prova de frota, o número dos casos históricos e o desempenho após a cura permanecem [nao verificado].

Censo nominal e achados de carga enviados ao agente principal. Nenhum arquivo alterado.

## 22/12 05:57 · sessao 74943bdfb64b · - · - · origem=Ronald (tmux)

- **Manter os imports locais de `timezone`.** O predicado canônico compara somente o código da resposta e é consumido por testemunhas que podem ser importadas sem Django. Os cinco escritores importam o relógio onde efetivamente precisam dele. `app/chamados/services/validacao.py:168,310,390,480,516,1183`; `app/chamados/services/materializacao.py:872-878`; `app/chamados/tests/test_fio_k6_sem_banco.py:31-54`.
- **(a) não serve porque** validação é ato individual registrado e encerramento do dia é outro ato. A irmã com resposta de hora deve encerrar sem `VALIDACAO`, conforme o RED existente. `app/chamados/services/validacao.py:19-26`; `app/chamados/tests/test_o199_botao_da_folga.py:185-206`.
- **(c) não serve porque** retratação remove definitivamente a identidade do fato. A via pertinente já existe, `admin_decidiu`. `app/chamados/models.py:3112-3133,3950-3964`; `app/chamados/tests/test_o261e_f2_porta_carimbo.py:554-575`.
- **(b)** deve reconhecer no C6 a decisão explícita sobre o dia, preservando resposta posterior. A porta atual já grava `SILENCIO` com resposta, autor, instante e motivo `dia_decidido_pelo_admin`. Carimbo isolado é insuficiente, pois a outra porta também carimba a via. `app/chamados/juizes.py:1615-1640`; `app/ponto/services/veredito_celula.py:217-220`; `app/chamados/models.py:2363-2372`.
- A prova pela sequência deve passar pela composição canônica. Alterar `LeituraComposta` implica ampliar os arquivos autorizados, incluindo o dublê e seu contrato. `app/chamados/models.py:5150-5163`; `app/chamados/tests/duble_pergunta.py:17-34`; `app/chamados/tests/test_e4c_f5_duble_conforme.py:52-64`.
- A mesma porta atende declaração pelo chat e os três vereditos da célula. A O246 também foi autorizada pela declaração por dia. Qualquer alteração de alcance exige comparar a frota pela função C6 real. `app/core/intake.py:76-89`; `app/ponto/services/veredito_celula.py:608`; `app/ponto/services/declarar_dia.py:236`; `app/docs/BACKLOG.md:1683`. Contagens [nao verificado].

## 22/12 05:56 · sessao ca28889f123d · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI: candidata (b), com prova específica do ato humano de aceite.** O HX-ADMIN-DECIDE-O-DIA protege a resposta, salvo decisão explícita do administrador sobre aquele dia. A exceção preserva resposta, histórico e autoria. O aval atual manda fechar todas as irmãs em um único aceite. `app/chamados/juizes.py:1620-1626`, `app/docs/BACKLOG.md:2946`.

- **(a) Não serve porque** fechar o dia exige decidir o destino também da irmã respondida com hora. Validá-la registraria aprovação de horário que o supervisor não fez. A validação tem escritor único e sentido próprio. `app/chamados/services/validacao.py:20-35`.
- **(c) Não serve porque** retratação declara que desapareceu o fato original, retira a pergunta da identidade daquele fato e permite nascimento de outra pergunta caso retorne. A ação realizada foi decisão administrativa. `app/chamados/models.py:3103-3133`, `3985-3995`.
- A insuficiência da decisão da folga era conhecida. A O261-E F1 contornava a sobrevivência das irmãs com aceites sucessivos. O aval atual exige a cura dessa insuficiência. `app/chamados/services/validacao.py:572-578`.
- `admin_decidiu` isolado, mesmo com SILENCIO assinado, é insuficiente. O encerramento administrativo genérico usa ambos sem necessariamente decidir o dia. `app/chamados/models.py:2148-2183`, `2360-2370`. A foto de folga igualmente não demonstra decisão humana. `app/escala/models.py:1740-1756`.
- A prova deve ligar o ato explícito de folga ao dia, autor, carimbo e horizonte da resposta. Resposta posterior validamente recebida não pode ser encerrada por ato anterior. `app/chamados/juizes.py:1580-1626`. Evitar derivar autoridade de `ato_motivo`, destinado à trilha. `app/chamados/models.py:4864-4883`.
- Atenção ao corte específico do Resolver. Este autorizava a sua via sem arrastar `declarar_dia`, particularmente falta. O novo aval autoriza o aceite de folga, preservando as demais declarações. `app/docs/CORTES.md:742`.
- O log existente `val_perg_folga*` é posterior ao fechamento e pode falhar sem abortar. Não constitui prova crítica suficiente na forma atual. `app/chamados/services/validacao.py:579-584`, `612-617`, `app/core/auditoria.py:8-26`. O escritor único suporta registro estrito com autor e valores estruturados. `app/core/observ.py:94-144`.
- Medir antes de avançar pelo juiz real `pergunta_viva`, inclusive o passivo que mudaria. Estratificar por competência, pessoas, dias e minutos, testando o filtro no universo inteiro e na competência anterior. `app/docs/LEIS.md:61`, `CLAUDE.md:250-280`.
- Manter as importações locais do relógio preserva o predicado puro e o acesso dos leitores sem Django. `app/chamados/services/validacao.py:1-18`, `168`, `310`, `390`, `480`, `516`, `1183`.
- Há teto para uma fatia, duas voltas, conforme dado fornecido. RED-CERTO precede o verificador, mutantes rodam na cadeia que abre o opus final. `CLAUDE.md:151-154`, `277-283`, `app/docs/CORTES.md:773`.

A lei existente responde. O desenho técnico deve provar o ato sem criar juiz, novo escritor de estado ou derivação paralela. `app/docs/LEIS.md:59-65`, `146`.

## 22/12 05:50 · sessao a37668fb1c65 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · construtor · origem=Code

RESUMO: vermelho | proximo: concluir D5 e rodar RED-CERTO | onde: app/chamados/tests/test_o261e_f2_porta_carimbo.py:543

Construí a devolução do botão, os vetos de competência, o contexto avulso da O121 e os dois POSTs autorizados. `app/chamados/services/fio.py:478`, `app/chamados/services/validacao.py:552`, `app/chamados/views.py:536`.

**D5 permanece bloqueada.** Encerrar as irmãs respondidas exige ampliar a lista de chamadores autorizados da via de identidade existente, num selo fora de ARQUIVOS. `app/chamados/tests/test_o261e_f2_porta_carimbo.py:543-575`.

Verificação local:

- 68 testes sem banco passaram. [nao verificado]
- 11 erros adicionais foram reproduzidos na BASE.
- RED ORM, mutantes e teto do modal [nao verificado].

**Entrega:** alterações na cópia autorizada e [r.md](/tmp/tmp.fPEXq62clQ/r.md) com LEI-AKITA, RED esperados, mutantes e bloqueio de D5. Nenhum commit realizado. [nao verificado]

## 22/12 05:49 · sessao d714befc3d79 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os sete apontamentos corrigidos e os mutantes | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306

# O121 — Entrega t11c

## 1. Julgamento dos vermelhos

| Item | Julgamento | Cura e fundamento |
|---|---|---|
| 1 | Produção errada — D42 | Escape `\u00ea` compatível com a declaração ASCII. Mensagem preservada. `app/escala/management/commands/lavrar_foto_folgas.py:97` |
| 2 | Produção errada — D47, L-002 | O alcance passou a consumir a leitura existente da foto, reutilizando as candidatas carregadas. `app/escala/folgas.py:125`, `:169` |
| 3 | Teste errado — D42 | O TXT carimbava a aprovação, invalidando a premissa necessária para distinguir a proteção automática da F6 legada. Reabertura explícita na fixture antes da tranca. `app/folha/views.py:236`, `app/ponto/services/fechamento.py:1669`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:344` |
| 4 | Teste errado — D41 e D43 | A competência 01/2027 alcança 25/12/2026, dentro do plano inicialmente recusado. Construídos dois cenários no mesmo selo, com recusa integral do plano e extensão futura após plano permitido. `app/escala/folgas.py:162`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:368` |
| 5 | Teste errado — D43 | Decodificação JSON do `HX-Trigger` antes das asserções de data e motivo. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:451` |
| 6 | Produção e teste errados — D44 | A célula ainda permitia selecionar para o lote um dia com impedimento conhecido de Trabalhou. A seleção passou a ler esse impedimento. O selo distingue a oferta avulsa da barra genérica e exige ausência da seleção da data protegida. `app/templates/colaboradores/partials/_calendario_grade.html:157`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:790` |
| 7 | Teste errado — D42 | A preparação do previsto passou para antes da geração do TXT, respeitando a proteção do model contra alteração do aprovado. `app/ponto/models.py:497`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:310` |

## 2. Asserções modificadas

| Decisão | Alteração |
|---|---|
| D42 | A expectativa de F6 vazia foi preservada. A fixture agora estabelece essa condição antes da tranca. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:344` |
| D42 | Acrescentada a exigência de que os três mensais protegidos tenham previsto preenchido antes da invalidação. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:322` |
| D41 | No cenário misto, respostas 400 JSON e 204 HTMX, com data, motivo e igualdade integral dos registros. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:377` |
| D43 | No cenário de extensão futura, preservado o status 200, a recusa datada, a igualdade da célula protegida e a correção da célula livre. A competência protegida passou para 02/2027, fora do alcance inicial. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:404` |
| D43 | Asserções sobre o texto da regeneração realizadas sobre a mensagem JSON decodificada. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:451` |
| D44 | A asserção de ausência de `value="trabalhou"` incide sobre todos os formulários avulsos. Acrescentadas as exigências de impedimento por holerite no contexto e ausência da seleção da data para o lote. A barra genérica existente permanece no calendário. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:790`, `app/templates/colaboradores/calendario_partial.html:73` |

## 3. RED e verificações locais

Os sete apontamentos têm RED registrado no controle x_1 fornecido.

- Reproduzido localmente o erro de compilação dos bytes do comando sobre a BASE. O módulo já possui importação direta no selo `app/escala/tests/test_foto_folga_continua.py:37`.
- Reproduzido o achado proibido de `alcance_calendarios_de_folga` sobre a BASE. A catraca passou após a cura. `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177`
- Compilação pelos bytes concluída com sucesso nos três Python alterados.
  - `app/escala/folgas.py:169`
  - `app/escala/management/commands/lavrar_foto_folgas.py:97`
  - `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306`
- Cinco seletores estruturais passaram no ensaio em memória com `unittest.TestCase` como substituto de `SimpleTestCase`. `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177`, `app/core/tests/test_medida_turno_do_par.py:492`, `:518`, `:548`, `app/ponto/tests/test_contract_no_batida_date.py:431`
- O ensaio em memória do leitor da foto preservou origem, mês, vínculo e folga manual, com zero consultas adicionais. `app/escala/folgas.py:190`

Catraca de 47 e seus registros preservados no ensaio estrutural. `app/core/tests/test_medida_turno_do_par.py:131`

Resultado ORM, RED-CERTO certificado, suite integral e opus final [nao verificado]. [nao verificado]

## 4. Censo D44

| Oferta | Escrita | Selo |
|---|---|---|
| Aprovação DP — `app/ponto/views.py:1678` | `app/ponto/services/justificativa.py:380` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:939` |
| Materializar saída — `app/ponto/views.py:3351` | `app/ponto/services/justificativa.py:754` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:983` |
| Flip no calendário — `app/colaboradores/services/calendario.py:153` | `app/ponto/services/flip_batida.py:68` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775` |
| Flip na fila — `app/ponto/views.py:3570` | `app/ponto/services/flip_batida.py:68` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775` |
| Trabalhou avulso — `app/colaboradores/services/calendario.py:165` | `app/ponto/services/veredito_celula.py:503` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:748`, `:775` |
| Seleção da data para lote — `app/templates/colaboradores/partials/_calendario_grade.html:157` | `app/ponto/views.py:3634` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:801` |
| Folga pelo chat — `app/core/views_ia.py:801` | `app/ponto/services/declarar_dia.py:182` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1144` |
| Calendário — `app/colaboradores/views.py:321` | `app/colaboradores/services/vinculo.py:511` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:171`, `:430` |
| Extensão futura — `app/colaboradores/views.py:263` | `app/escala/folgas.py:833` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:368` |
| Resolver horário — `app/colaboradores/services/calendario.py:126` | `app/ponto/services/veredito_celula.py:271` | `app/ponto/tests/test_resolver_f1a.py:475`, `:504`, `:524` |
| Feriado vira trabalho — `app/colaboradores/services/calendario.py:878` | `app/ponto/portas/celula.py:767` | `app/ponto/tests/test_kaua_feriado_pela_tela.py:105` |
| Revisão C13 — `app/ponto/services/par_relampago_na_lista.py:397` | `app/ponto/services/par_relampago_na_lista.py:454` | `app/ponto/tests/test_revisar_par_relampago.py:347` |
| Plano de Folgas — `app/escala/views_plano_folgas.py:135` | `app/escala/folgas.py:479` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:141` |

As ampliações administrativas da D44/D46 permanecem retiradas, conforme x_2. `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`, `app/chamados/services/tarefa_do_dia.py:1011`

## 5. Portas e caso de origem

As portas avulsas construídas na t11b permanecem candidatas à certificação. O calendário misto continua recusado integralmente. `app/escala/folgas.py:162`

Os três selos do caso de origem estão preservados. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:141`, `:144`, `:149`

As verificações de conteúdo e hash do primeiro TXT e igualdade dos registros da pessoa apta permanecem exigidas. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:520`, `:538`, `:545`

Verde do caso de origem com banco e resultado em produção [nao verificado]. [nao verificado]

## 6. Mutantes anteriores

M96–M139 permanecem pertinentes. M114 e M134 recebem os contextos atualizados abaixo. Os demais diffs fornecidos em x_2 conservam suas transformações, com deslocamentos de linhas em `app/escala/folgas.py`.

Os diffs originais de M99, M100, M101, M104, M107 e M109 não constam dos anexos recebidos. Correspondência exata [nao verificado].

Quanto aos mutantes declarados inaplicáveis no brief:

| Identificadores | Correspondência verificável |
|---|---|
| M77–M80 | Correspondência individual [nao verificado]. A recusa integral da D41 é coberta por M111. `app/escala/folgas.py:162` |
| M83–M85 | Correspondência individual [nao verificado]. A ampliação administrativa saiu da fatia pela D46. `app/folha/fora_da_folha.py:67` |
| M92 | Correspondência individual [nao verificado]. O diff original não foi fornecido. |

### M114 atualizado — Retorna à F6 legada na medição automática

Selo `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:329`. A fixture exige F6 vazia e conserva TXT com tranca. Certificação [nao verificado].

```diff
--- a/app/escala/management/commands/lavrar_foto_folgas.py
+++ b/app/escala/management/commands/lavrar_foto_folgas.py
@@ -86,4 +86,3 @@
     """A mensagem do juiz de mes fechado para o (ano, mes) deste vinculo, ou ''. -> str"""
-    from folha.export import competencia_fechada_para_celula
-    from ponto.services.fechamento import competencia_do_fato, motivo_que_barra_ato_humano
+    from ponto.janelas import competencia_fechada
 
@@ -91,8 +90,5 @@
     for d in (_dt.date(ano, mes, 1), _dt.date(ano, mes, ultimo)):
-        m = motivo_que_barra_ato_humano(ec.colaborador, d, conferir_f6=True)
+        m = competencia_fechada(ec.colaborador, timezone.make_aware(_dt.datetime.combine(d, _dt.time(12))))
         if m:
             return m
-        comp = competencia_do_fato(ec.colaborador, d)
-        if competencia_fechada_para_celula(ec.colaborador.empresa_id, *comp, ec.colaborador_id):
-            return 'Compet\u00eancia %02d/%s entregue.' % comp
     return ''
```

### M134 atualizado — Repete a projeção do calendário

Selo `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:208`. Motivo esperado do RED, repetição de consultas à fonte. Certificação [nao verificado].

```diff
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -124,4 +124,3 @@
     for mes in (inicio, proximo):
-        foto = divergencia_foto_x_calendario(ec, mes.year, mes.month,
-                                             candidatas=candidatas, somente_foto=True)
+        foto = divergencia_foto_x_calendario(ec, mes.year, mes.month)
         origens.update(foto['origens'])
```

## 7. Mutantes novos

### M140 — Restaura a leitura paralela da origem

Selo `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177`. Achado proibido reproduzido localmente sobre a BASE.

```diff
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -118,14 +118,12 @@
     candidatas = folgas_lancadas_do_periodo(ec.colaborador, inicio, fim)
     fotos = {d for d, fs in candidatas.items() if folga_lancada_do_dia(fs, ec) is not None}
     manuais = {d for d, fs in candidatas.items() if folga_lancada_do_dia(fs, None) is not None}
-    # Reusar a carga no leitor da foto, sem repetir a projeção do calendário.
-    origens = {}
-    manuais_do_vinculo = set()
-    for mes in (inicio, proximo):
-        foto = divergencia_foto_x_calendario(ec, mes.year, mes.month,
-                                             candidatas=candidatas, somente_foto=True)
-        origens.update(foto['origens'])
-        manuais_do_vinculo.update(foto['manual'])
+    # A carga já contém as fotos e suas origens, sem consultar novamente
+    # a regra do calendário selecionado.
+    origens = {d: f.calendario_origem_id for d, fs in candidatas.items() for f in fs
+               if f.escala_colaborador_id == ec.pk and f.calendario_origem_id is not None}
+    manuais_do_vinculo = {d for d, fs in candidatas.items() for f in fs
+                          if f.escala_colaborador_id == ec.pk and f.calendario_origem_id is None}
     celulas = {d: (origem, trabalha) for d, origem, trabalha in CelulaDia.objects.filter(
         colaborador_id=ec.colaborador_id, data__range=(inicio, fim)).values_list('data', 'origem', 'trabalha')}
     edicoes = {d for d, (origem, trabalha) in celulas.items() if origem == 'editada' and trabalha}
```

### M141 — Restaura o caractere incompatível com ASCII

Selo `app/escala/tests/test_foto_folga_continua.py:37`. Falha de compilação pelos bytes reproduzida localmente sobre a BASE.

```diff
--- a/app/escala/management/commands/lavrar_foto_folgas.py
+++ b/app/escala/management/commands/lavrar_foto_folgas.py
@@ -94,5 +94,5 @@
             return m
         comp = competencia_do_fato(ec.colaborador, d)
         if competencia_fechada_para_celula(ec.colaborador.empresa_id, *comp, ec.colaborador_id):
-            return 'Compet\u00eancia %02d/%s entregue.' % comp
+            return 'Competência %02d/%s entregue.' % comp
     return ''
```

### M142 — Oferece a seleção da data protegida para Trabalhou em lote

Selo `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:801`. Motivo esperado do RED, checkbox da data protegida presente no HTML. Certificação [nao verificado].

```diff
--- a/app/templates/colaboradores/partials/_calendario_grade.html
+++ b/app/templates/colaboradores/partials/_calendario_grade.html
@@ -156,5 +156,3 @@
       {% if not dia.resolver_f1a_impedimento %}
-      {% if not dia.trabalhou_impedimento %}
       <input type="checkbox" name="datas" value="{{ dia.data|date:'Y-m-d' }}" form="lote-veredito" title="Selecionar este dia para resolver em lote" style="margin:0;">
-      {% endif %}
       {% include 'ponto/partials/_veredito_dia.html' with colab_pk=colaborador.pk data=dia.data volta=volta_url opcoes_f1a=dia.resolver_f1a_opcoes trabalhou_impedimento=dia.trabalhou_impedimento %}
```

## 8. Recorte da t11c para certificação

```text
ponto.tests.test_o121_gerar_txt_nao_fecha
ponto.tests.test_catraca_folga_lancada_um_juiz
escala.tests.test_foto_folga_continua
colaboradores.tests.test_ui_vinculo_mostra_calendario
ponto.tests.test_previsto_zerado_sem_guarda
ponto.tests.test_resolver_f1a
ponto.tests.test_resolver_f1a_grade
ponto.tests.test_veredito_view
ponto.tests.test_contract_no_batida_date
core.tests.test_medida_turno_do_par
```

Recorte integral [nao verificado]. A certificação anterior da t11b continua subordinada à suite e ao opus. [nao verificado]

## 9. Arquivos entregues

- `app/escala/folgas.py:125`
- `app/escala/management/commands/lavrar_foto_folgas.py:97`
- `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306`
- `app/templates/colaboradores/partials/_calendario_grade.html:157`

`git diff --check` sem apontamentos. Entrega na cópia, sem commit. [nao verificado]

LEI-AKITA: origem=app/escala/folgas.py:169 e app/colaboradores/services/calendario.py:165, testemunha=app/escala/folgas.py:125 e app/templates/colaboradores/partials/_calendario_grade.html:157, RED=app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177 e app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306, quem-mais-le=app/colaboradores/views.py:325 e app/colaboradores/services/vinculo.py:511, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

perguntas de lei: 0

## 22/12 05:39 · sessao ce857ffb228f · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED e mutantes e completar a prova de montagem | onde: bin/tests/test_suite_impacto_host_mundo.sh:33

## Cura

- D3 retirada integralmente. O runner publica o resumo do censo somente após a bateria verde. (`bin/suite_impacto_host.sh:71`, `:83`)
- Porteiro sem emissão do motivo, preservando a conferência das entradas e do SHA do recibo. (`bin/tests/test_censo_antes_da_vaga.sh:167`, `:301`, `:336`)
- Dublê Python corrigido e seis casos negativos exigindo retorno e stderr vazios. (`bin/tests/test_suite_impacto.py:714`, `bin/tests/test_censo_antes_da_vaga.sh:666`, `:728`)
- Preservados os 168 mutantes históricos, oito origens, oito controles e teto de 420 s. (`bin/tests/test_censo_antes_da_vaga.sh:34`, `bin/suite_impacto_host.sh:28`)

## RED antes e depois

| Testemunha | Antes | Depois |
|---|---|---|
| Porta real com censo verde seguido de selo vermelho | rc 71 | rc 1, diagnóstico inicial correto | [nao verificado]
| Mundo sem encaminhamento do motivo | VERMELHO | VERDE | [nao verificado]
| Porteiro com stderr vazio | VERMELHO | rc 3, falhas=0 |

Evidências em `red-porta.out:8`, `red-mundo.out:1`, `red-porteiro.out:4`, `impacto-depois.out:5`, `mundo-depois.out:3` e `porteiro-depois.out:53`, sob `/tmp/tmp.sLMzWv9PJ5/`.

## Mutantes

- `mundo-motivo` — reinsere a impressão imediata no runner. VERMELHO. A mesma reinserção devolveu rc 71 no novo teste Python. (`mundo-depois.out:1`, `mutante-porta.out:8`) [nao verificado]
- `porteiro-emite-motivo` — reintroduz a emissão em stderr quando a decisão intermediária retorna SHA vazio. Os seis casos produziram VERMELHO. (`porteiro-depois.out:31-36`)
- Preservados os mutantes `sha-so-relato`, `sha-curto`, `sha-ausente`, `relato-diverge`, `sem-colheita` e `mundo-candidata-antiga`. Todos produziram VERMELHO. (`porteiro-depois.out:22-30`, `mundo-depois.out:2`)

## Execução na cópia

| Comando | Resultado |
|---|---|
| `bash -n` | OK (`syntax.out:1-3`) |
| `SO_CASOS=casos_porteiro` | rc 3, falhas=0 (`porteiro-depois.out:53`) |
| `test_suite_impacto_host_mundo.sh` | Contrato do executor OK, rc 1 por restrição do sandbox (`mundo-depois.out:3-4`) |
| `python3 -B bin/tests/test_suite_impacto.py` | 89 testes, OK (`impacto-depois.out:3-5`) |
| `test_volta_intermediaria_rc.sh` | OK (`volta-depois.out:41`) |

O sandbox impediu a criação da worktree descartável em `/tmp/selos-worktree.XXXXXX`. A prova de montagem integral permanece [nao verificado].

Diff restrito aos quatro arquivos autorizados. HEAD continua na BASE. (`verificacao-diff.out:1-10`)

LEI-AKITA: origem=bin/suite_impacto_host.sh:71, testemunha=bin/volta_intermediaria.sh:24, RED=bin/tests/test_suite_impacto.py:743, quem-mais-le=bin/suite_impacto.py:303, juizes novos=0, padrao=Architecture Conformance Test (armadilha: selar a FORMA e nao o SIGNIFICADO)

(`app/docs/GLOSSARIO.md:15`)

Certificação pendente pelo Code e pelo opus verificador.

Perguntas de lei: 0.

## 22/12 05:36 · sessao 255347b6b480 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: certificar os portões da sessão e o cb1 | onde: CLAUDE.md:175 [nao verificado]

## 1. K4 e K9 — bloqueios encerrados

- **K4 morto.** O teste executa o comando real com `rollout=True`, dublando somente `medir`. Exercita o juiz, a gravação do carimbo e o resumo reais. Exige novembro PRONTA, dezembro FALHA, rc 2 e resumo exclusivamente de dezembro. `app/folha/tests/test_porta_sem_beco.py:403-424`
- **K9 morto.** Executa o comando real com quatro medições, exige novembro = 12 e dezembro = 9. O escritor é dublado, mas devolve o resultado do juiz real. A soma e a impressão são reais. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:134-158,299-313`

Pelas alterações dos mutantes descritas em x_2, as falhas esperadas são precisamente:

- K4 — novembro aparece no resumo onde deveria aparecer dezembro. `app/folha/tests/test_porta_sem_beco.py:423`
- K9 — aparecem 5 e 6 em lugar de 12 e 9. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:312`

X_5 confirma a morte de cada mutante pelo respectivo teste novo. A linha efetiva do traceback está [nao verificado]. [nao verificado]

## 2. Certificação

| Prova | Resultado informado |
|---|---|
| Controle | OK |
| RED | 13 falhas, incluindo os dois testes novos | [nao verificado]
| Mutantes | 9 mortos, 0 vivos |
| Volta | 21.258 testes OK | [nao verificado]
| Ruff | rc 0 |

Fonte: anexo `x_5_recorte.txt:1-11`.

O resultado é compatível com o esperado. A execução independente e os logs completos estão [nao verificado].

## 3. Escopo da m2

Os hashes dos quatro arquivos da cópia conferem com os pós-imagens de x_1. A m2 apresentada acrescenta os dois testes, com as asserções exigidas e datas fixas. `app/folha/tests/test_porta_sem_beco.py:403-424`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:299-313`

Nenhuma alteração de produção ou afrouxamento de asserção aparece na entrega fornecida. A comparação independente m1→m2 e a ausência de arquivos fora do diff estão [nao verificado], pois a cópia não contém metadados Git.

## 4. Saldo antes do pouso [nao verificado]

Além dos portões de sessão enumerados na pergunta:

- Completar o **CASO-DE-ORIGEM** no PRONTO, com competência exata e resultado observado. `CLAUDE.md:46-49`
- Cumprir o **cb1**, conforme x_4. Realização [nao verificado].
- A parte (2) permanece pendente, sujeita à ordem do grupo (b) prevista no aval. O contador ainda é executado por alvo. `app/folha/porta_export.py:691-699`

A ressalva de x_3 sobre exceção na seleção inicial permanece como possibilidade de interrupção explícita da rodada. Ocorrência real [nao verificado]. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:89-95,121-128`

**Aval da parte (1) verde.** Os dois bloqueios de prova de x_3 estão encerrados. Nenhum achado adicional demonstrado que satisfaça o critério de bloqueio do PRINCÍPIO. `CLAUDE.md:166-178` [nao verificado]

## 22/12 05:33 · sessao a5aa479e4d87 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: retirar D3 e provar o contrato de saida | onde: bin/suite_impacto_host.sh:72

## 1. Mesma classe?

**Sim.** Regressão de compatibilidade entre a bateria de host e seus chamadores.

- B1: “repassa ao selo da CANDIDATA sem ver se ele conhece o argumento”. (`x_1_laudo_p2.md:4`)
- B2: “selo vermelho depois do censo sai VOLTA_INFRA em vez de VOLTA_VERMELHA”. (`x_2_laudo_p3.md:4`)

Ambos quebram o contrato da mesma porta. O LAÇO dispara também pelo arquivo coincidente e pela contagem de bloqueios, que permaneceu em 1. (`CLAUDE.md:217-226`)

## 2. Quanto afeta?

A bateria entra quando a volta toca `bin/`, `app/docs/`, `.claude/` ou `CLAUDE.md`. (`bin/suite_impacto.py:199-217`)

| Medida disponível | Minutos |
|---|---:|
| Selo integral da base, carga 8,5 (`app/docs/RELATO.md:1545`) | 6,49 |
| Experimento c420 encerrado, carga 16 (`app/docs/RELATO.md:1545`) | 10,03 |
| Selo integral na main, carga 8–10 (`app/docs/RELATO.md:2041`) | 5,39 |
| p1b interrompida pelo teto (`app/docs/RELATO.md:1008`) | 7,00 |

O levantamento histórico registrou 60 voltas em oito dias, equivalentes a 7,5 voltas/dia no universo geral. (`app/docs/RELATO.md:8565`)

- Quantas dessas voltas acionaram a bateria de host: [nao verificado].
- Economia efetiva por volta com a PROVA-POR-ENTRADA: [nao verificado].
- Tempo do porteiro da p3 em condições comparáveis: [nao verificado].

O impacto operacional já está demonstrado pelas quatro interrupções da pr7 e pelas três da a16c. (`app/docs/RELATO.md:1489`)

## 3. Teto e consumo

**Teto de uma volta**, escrito no aval. O tempo máximo do selo continua em 420 s. (`app/docs/PROMPTS.md:4161`; `x_4_aval_0845.txt:4-6`)

O BACKLOG registra a fatia e sua prioridade, além da meta de 200 s referente à SELOS-LENTOS. Contrato independente com teto adicional desta fatia: [nao verificado]. (`app/docs/BACKLOG.md:3008`)

- Uma volta aberta e já consumida: p1, cuja tentativa p1b terminou por infraestrutura. (`app/docs/RELATO.md:1564`, `:1008`)
- A primeira largada da p1 foi cancelada ainda na fila. (`app/docs/RELATO.md:1568`)
- Duas leituras antecipadas do opus, ambas com bloqueio. A p3 foi expressamente definida como continuação da mesma volta. (`x_1_laudo_p2.md:2`; `x_2_laudo_p3.md:2`; `x_3_brief_p3.md:2`)

**As leituras antecipadas contam para o LAÇO.** A contagem de voltas e a de leituras opus são distintas no rito de registro. Há três estados de construção, uma volta formal iniciada e nenhuma cadeia completa demonstrada. A definição contratual de consumo por entrega intermediária está [nao verificado]. O apetite de uma volta já foi alcançado. (`CLAUDE.md:217-233`; `.claude/skills/cura-e-selos/SKILL.md:58`)

## 4. Decisão

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (3)(5), L-081 e LEI-AKITA 9: retirar D3 | contestavel.** (`CLAUDE.md:271-279`; `app/docs/LEIS.md:110`; `CLAUDE.md:26-27`)

Guardar o motivo até o verde exige menos alterações textuais. Retirar D3 produz a solução mais simples e restritiva entre as que preservam a entrega aprovada. Encerrar seria a restrição máxima de escopo. O aval exige a identificação do commit que serviu de prova, enquanto o motivo da ausência de dispensa nasceu no brief da p3. (`bin/suite_impacto_host.sh:68-85`; `x_3_brief_p3.md:11`; `x_4_aval_0845.txt:2-3`)

**A retirada não restaura a saída da main byte a byte.** Restaura o contrato de classificação dos vermelhos e mantém o resumo novo de certificação exigido pela obra. A linha `SELOS HOST: N verde(s)` continua sendo o fecho da bateria verde. (`bin/volta_intermediaria.sh:18-28`; `bin/suite_impacto_host.sh:83-85`; `bin/tests/test_censo_antes_da_vaga.sh:410-414`)

## 5. Censo fechado dos leitores da cópia

| Leitor | Contrato e efeito |
|---|---|
| `bin/volta_intermediaria.sh:18-28` | Classifica rc 1 pelo início da saída. D3 quebra esse contrato. |
| `bin/volta_intermediaria.sh:87` | Conta labels pelo separador ` <- `. |
| `bin/suite.sh:267-282` | Recolhe diagnóstico no `.porque` e propaga rc. |
| `bin/vizinhos_da_volta.py:27-33` | Encaminha a volta ao seletor. |
| `bin/suite_impacto.py:301-306` | Encaminha a saída do host ao stderr e propaga rc. |
| `bin/tests/test_censo_antes_da_vaga.sh:235-239` | Lê o primeiro token do `r.rc`. |
| `bin/tests/test_censo_antes_da_vaga.sh:247-278` | Seleciona linhas de recibo e exige resumo integral e contagem de selos. |
| `bin/tests/test_censo_antes_da_vaga.sh:334-343` | Consome recibos de host e certificação da inteira. |
| `bin/tests/test_suite_impacto_host_mundo.sh:355-380`, `:450-475`, `:490-507` | Confere saída, ocasião, motivo e candidata antiga. |
| `bin/tests/test_suite_impacto.py:710-737`, `:1020-1050` | Confere propagação do argumento, prova, vermelho e diagnóstico. |
| `bin/tests/test_volta_intermediaria_rc.sh:54-100` | Confere rc, diagnóstico e ocasião na porta. |

Outros leitores em lançadores particulares de `logs/`: [nao verificado].

**Achado adicional na saída D3:** um caminho contendo ` <- ` pode entrar no motivo e ser contado como label pelo wrapper. A emissão escapa quebras de linha, mas preserva esse separador. A retirada elimina também essa possibilidade. (`bin/tests/test_censo_antes_da_vaga.sh:169`, `:193-205`; `bin/volta_intermediaria.sh:87`)

O resumo legítimo do censo contém somente contagens, SHA ou `indisponivel`. Sua publicação acontece após todos os selos verdes e é compatível com os leitores identificados. (`bin/tests/test_censo_antes_da_vaga.sh:410-414`; `bin/suite_impacto_host.sh:77-85`)

**Outro achado concreto:** o dublê de `test_ocasiao_positiva_so_no_censo_da_volta` espera receber o argumento, mas não declara o ramo que o runner agora exige. A asserção da linha 720 deve falhar pela leitura estática. Execução [nao verificado]. (`bin/tests/test_suite_impacto.py:714-720`; `bin/suite_impacto_host.sh:48-50`)

## 6. Patch descrito

### Produção do instrumento

Em `bin/suite_impacto_host.sh:72`, retirar exatamente:

```diff
-          'PROVA-POR-ENTRADA: '*) printf '%s\n' "$linha" ;;
```

Preservar a captura de `resumo_censo` e sua publicação após a bateria verde. (`bin/suite_impacto_host.sh:71`, `:84-85`)

Em `bin/tests/test_censo_antes_da_vaga.sh`, retirar a implementação de D3 inteira:

- Excluir `sem_dispensa` e `diferente`. Substituir suas chamadas pelos respectivos retornos `""` e `False`. (`:167-228`)
- Remover o parâmetro `diagnostico` das três funções e respectivas chamadas. Excluir as atribuições de `motivo` em `certificado`. (`:280-362`)
- Voltar a `print(decidir(raiz, *args))`. (`:421`)
- Preservar os seis casos negativos de dispensa, passando a exigir retorno vazio e stderr vazio. Substituir o mutante `sem-motivo` por mutante que reintroduz a emissão. Ajustar as âncoras textuais dos mutantes afetadas pelas assinaturas. (`:670-693`, `:743-748`, `:824-838`)

### RED e mutante

1. No teste do mundo, manter um censo sintético que emite a antiga linha de motivo. Exigir resumo integral, fecho verde e ausência de encaminhamento do motivo. Substituir o mutante atual pela reinserção da linha removida. (`bin/tests/test_suite_impacto_host_mundo.sh:440-475`)
2. Corrigir o dublê Python, incluindo nele o ramo `0/|1/--volta-intermediaria)`. Acrescentar o caso de censo verde com motivo seguido de `test_z_vermelho.sh`, pela porta real `--somente-host ... --volta-intermediaria`. Exigir rc 1 e saída começando pelo diagnóstico do selo vermelho. (`bin/tests/test_suite_impacto.py:714-737`)
3. MORDE esperado: reinserir a impressão imediata produz rc 71 nesse caso. (`bin/volta_intermediaria.sh:24-28`)

O arquivo Python precisa constar do brief da redução, pois já integra a obra e contém a testemunha incompatível com D1. (`x_5_diff_inteiro.patch`, `bin/tests/test_suite_impacto.py:710-737`)

### Testes a rodar na cópia gravável [nao verificado]

- `bash -n` nos shells alterados.
- `SO_CASOS=casos_porteiro bash bin/tests/test_censo_antes_da_vaga.sh`, esperando rc 3 e `SO_CASOS falhas=0`. (`bin/tests/test_censo_antes_da_vaga.sh:949-952`)
- `bash bin/tests/test_suite_impacto_host_mundo.sh`.
- `python3 -B bin/tests/test_suite_impacto.py`.
- `bash bin/tests/test_volta_intermediaria_rc.sh`.

Depois dos REDs e mutantes, colher a bateria e seguir os portões do aval, preservando os 168 mutantes históricos, oito origens, oito controles e o teto de 420 s. (`bin/tests/test_censo_antes_da_vaga.sh:34`; `bin/suite_impacto_host.sh:27`; `app/docs/PROMPTS.md:4161`)

Resultados dos testes [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

**Perguntas de lei: 0.** A redução está expressamente prevista no LAÇO e o encaixe técnico cabe à PARADA 5. (`CLAUDE.md:231-236`; `.claude/skills/paradas-e-avais/SKILL.md:40-46`)

## 22/12 05:31 · sessao a614777a9e79 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor f1 sobre a t11 da O121 | onde: app/docs/RELATO.md:997

## 1. Reconferência de x_4 contra x_5

| Item | Resultado |
|---|---|
| D1 | Atendido. Exceção exclusiva da folga, preservando a F6 dos demais casos. `app/chamados/services/materializacao.py:885-892,1067-1069` |
| D2/D3 | Atendidos. Contexto avulso, autoridade existente, veto antes do carimbo, ordem das travas e releitura explicitados. `app/chamados/services/validacao.py:214-229,758-817`, `app/ponto/services/declarar_dia.py:197-221` |
| ARQUIVOS | Atendido. As duas entradas solicitadas foram incluídas. `app/chamados/services/acoes_disputa.py:19-32`, `app/chamados/views.py:514-534` |
| RED | Atendido. Itens 9–14 incorporam as provas solicitadas, inclusive a repetição do clique. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1212-1240`, `app/chamados/services/validacao.py:788-789` |
| PRONTO | Atendido. Incorpora deploy, smoke real, recontagem, lista para a dona, Cadastro x Realidade e O246. `app/docs/BACKLOG.md:1683,1726,2993` |
| Escritores | Os quatro sítios conferem na BASE. `app/chamados/services/validacao.py:165`, `app/ponto/services/declarar_dia.py:221`, `app/escala/folgas.py:478`, `app/ponto/services/veredito_celula.py:218` |

**Ajustes exclusivamente de redação**, resolvíveis no próprio brief:

- Em D2, substituir “com o mesmo ato_humano que o chamador ja passa” por “com o contexto avulso definido em D2/D3”. O parágrafo acrescentado já estabelece essa obrigação. `app/chamados/services/validacao.py:214-229,758-761`
- Completar CASO-DE-ORIGEM com “competência [nao verificado]”. `app/chamados/services/validacao.py:526-528`
- Completar o censo dos escritores com “encerramento pela porta canônica `app/chamados/models.py:3724`”.
- Nas referências aos anexos fornecidos, corrigir “aval x_2” para “aval x_1” e “corte x_6” para “corte x_7”. `app/docs/PROMPTS.md:4179,4184`

## 2. Competência entregue

**DECIDIDO PELA LEI L-113 e pelo corte GERAR-TXT-NAO-FECHA-2112-1140.**

O corte contém o `!` para o gravado da pessoa atingida pelo ato individual do admin em mês com TXT gerado e não trancado. A L-113 sustenta essa autorização e preserva as proteções aplicáveis. `app/docs/PROMPTS.md:4179`, `app/docs/LEIS.md:160-161`

A BASE confirma a distinção:

- K6 identifica TXT vigente. `app/folha/export.py:668-706`
- O ato individual consulta tranca, holerite próprio e GUARDA_COMPETENCIA. `app/ponto/services/fechamento.py:2007-2046`
- A declaração avulsa de folga já utiliza essa autoridade. `app/ponto/services/declarar_dia.py:109-117`

O aval posterior x_1 preserva o veto de competência. Sua aplicação deve seguir a autoridade vigente para esse ato, conforme o rito de decisão de escopo pela lei escrita. O aceite individual está coberto e o caminho genérico continua sujeito ao K6. `CLAUDE.md:209-215`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1212-1240`

**Perguntas de lei novas: zero.** `CLAUDE.md:197-207`

## 3. Abertura

O PODE-EMITIR e o pouso do cb1 estão registrados. A construção dependente da O121, com uma fatia e duas voltas, está autorizada. O B3 da DIA ordena o merge. `app/docs/RELATO.md:2,8-10,93,997,1000,1074`, `CLAUDE.md:273-282`

Restam a implementação e as provas do construtor e do verificador, inclusive os dois POSTs, Central, encerramento das irmãs e idempotência. `app/chamados/services/fio.py:537,970-981`, `app/chamados/juizes.py:1615-1640`

Resultados dos RED, recontagem das 291, incidência da escala infratora e smoke real [nao verificado].

**Pode abrir o construtor.** `app/docs/RELATO.md:997`

## 22/12 05:29 · sessao 249ec946de58 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: retirar D3 integralmente, com RED e mutante, na mesma volta | onde: bin/suite_impacto_host.sh:72

## 1. Mesma classe? Sim.

Regressão no contrato entre a bateria de host e seus consumidores.

- **B1:** «repassa ao selo da CANDIDATA sem ver se ele conhece o argumento». Quebra do contrato de entrada. `x_1_laudo_p2.md:4`, `bin/suite_impacto_host.sh:49`.
- **B2:** «imprime PROVA-POR-ENTRADA no meio da bateria». Quebra do contrato de saída, transformando vermelho em infra. `x_2_laudo_p3.md:4`, `bin/volta_intermediaria.sh:24`.

O LACO dispara também pelo critério original de mesmo arquivo e contagem de bloqueios 1 → 1. `CLAUDE.md:216-227`.

## 2. ENTRADA-DE-OBRA (2) — impacto medido

| Medição | Minutos de VM | Fonte |
|---|---:|---|
| Volta cl2, 142 selos verdes | 94,50 | `app/docs/RELATO.md:1899` |
| Bateria cb1c, 143 selos verdes, carga 2,32 | 48,33 | `app/docs/RELATO.md:989` |
| Censo da base, carga 8,5 | 6,49 | `app/docs/RELATO.md:1473` |
| Censo c420 abandonado, carga 16 | 10,03 | `app/docs/RELATO.md:1473` |

O acionamento alcança inclusive mudanças exclusivamente documentais. A pr7 sofreu três quedas pelo teto do censo após regeneração de `app/docs/MAPA.md`. `bin/suite_impacto.py:199-218`, `app/docs/RELATO.md:1362`.

- Frequência geral registrada em levantamento anterior: 60 voltas em oito dias, equivalentes a 7,5/dia. `app/docs/RELATO.md:8493`.
- Frequência diária das voltas que acionam especificamente a bateria de host: **[nao verificado]**.
- Economia efetiva da PROVA-POR-ENTRADA por volta: **[nao verificado]**.

## 3. Teto e consumo

- **Teto:** uma volta e 420 s para o selo. `x_4_aval_0845.txt:4`, `x_4_aval_0845.txt:6`, `app/docs/PROMPTS.md:4161`.
- O BACKLOG registra a fatia no tempo 2. A meta de 200 s pertence à SELOS-LENTOS-CENSO-300. `app/docs/BACKLOG.md:3008`.
- **Consumo demonstrado:** uma volta aberta, zero voltas executadas e concluídas. A volta_p1 foi cancelada ainda na fila, antes de começar. `app/docs/RELATO.md:1492-1499`.

As duas leituras antecipadas acionam o LACO, porém integram a mesma volta. O brief p3 declara expressamente essa continuidade e o rito define a bateria antes do verificador. `x_3_brief_p3.md:2`, `CLAUDE.md:150-154`, `CLAUDE.md:216-227`.

Execução posterior da bateria desta fatia **[nao verificado]**.

## 4. Decisão

**DECIDIDO PELA LEI L-081 E ENTRADA-DE-OBRA (5): RETIRAR D3 | contestavel.** `app/docs/LEIS.md:110`, `CLAUDE.md:278-281`.

D3 nasceu da fila do primeiro laudo. O aval exige a identificação do commit que serviu de prova, registrada pelo resumo do censo. `x_1_laudo_p2.md:11`, `x_3_brief_p3.md:11`, `x_4_aval_0845.txt:2`. [nao verificado]

Retirar D3 é a cura mais restritiva em escopo e a mais simples em comportamento. Guardar o motivo em variável produziria um diff menor, mantendo a funcionalidade adicional. `app/docs/LEIS.md:110`, `CLAUDE.md:179-184`.

**A retirada volta exatamente à saída da main? Não.** Recupera o contrato do prefixo vermelho. A saída verde continua trazendo o resumo do censo seguido de `SELOS HOST: N verde(s)`, conforme necessário à prova e ao recibo integral. `bin/suite_impacto_host.sh:54-67` da cópia, `bin/suite_impacto_host.sh:65-87` em x_5.

## 5. Censo fechado dos leitores encontrados

| Leitor | Efeito da saída nova |
|---|---|
| `bin/volta_intermediaria.sh:18-28` — `_roda_host` | B2 confirmado estaticamente. O motivo antecipado quebra o prefixo exigido para rc 1. |
| `bin/volta_intermediaria.sh:84-107` | Outro efeito possível de D3: um caminho contendo ` <- ` pode inflar a contagem de labels. O veredito é calculado pelo rc. |
| `bin/suite_impacto.py:302-306` | Repassa diagnóstico ao stderr e julga pelo rc. |
| `bin/vizinhos_da_volta.py:27-33` | Repassa o resultado do seletor. |
| `bin/suite.sh:267-283` | Separa diagnóstico em `.porque` da seleção de labels pelo stdout. |
| `bin/tests/test_censo_antes_da_vaga.sh:248-277` em x_5 | Exige resumo integral, contagem de selos verdes e identidade da árvore. D3 fica fora dos prefixos reconhecidos. |
| `bin/tests/test_censo_antes_da_vaga.sh:294-343` em x_5 | Vincula recibos ao pouso colhido e à árvore certificada. |
| `bin/acorda.py:82`, `bin/rc_sem_colher.py:219-221,313-315` | Leitores genéricos de rc dos recibos. |

Testemunhas existentes do contrato:

- `bin/tests/test_suite_impacto.py:957-1043`.
- `bin/tests/test_suite_impacto_host_mundo.sh:132,351-359`.
- `bin/tests/test_volta_intermediaria_rc.sh:54-77`.

**Outro achado:** o resumo integral e o resumo por prova são distinguíveis pelos campos `mutantes_executados` e `mutantes_por_prova`, enquanto `SELOS HOST: N verde(s)` sozinho é indistinguível. O lançador externo de pouso mencionado na fila 4 de x_1 precisa ser conferido. Sua implementação está **[nao verificado]**. `bin/tests/test_censo_antes_da_vaga.sh:262-277` em x_5.

Há ainda uma regressão estática na fixture `test_ocasiao_positiva_so_no_censo_da_volta`. Ela espera receber o argumento positivo, embora o selo fictício careça do ramo que D1 passou a exigir. `bin/tests/test_suite_impacto.py:707` em x_5, `bin/suite_impacto_host.sh:48-51` em x_5.

## 6. Patch exato proposto

Sobre a p3 fornecida em x_5.

**A. Executor — `bin/suite_impacto_host.sh:72`**

```diff
-          'PROVA-POR-ENTRADA: '*) printf '%s\n' "$linha" ;;
```

Preservar a captura de `resumo_censo` e sua publicação após todos os selos verdes. `bin/suite_impacto_host.sh:65-87` em x_5.

**B. Porteiro — retirada integral de D3**

No hunk `+118,849` de `bin/tests/test_censo_antes_da_vaga.sh` em x_5:

- Excluir `sem_dispensa`, o parâmetro `diagnostico` e a função local `diferente`. Substituir os retornos de `diferente(...)` por `False` e os de `sem_dispensa(...)` por `""`.
- Excluir a variável acumuladora `motivo` de `certificado` e suas atribuições.
- Retirar `diagnostico=diagnostico` das chamadas e `diagnostico=True` da chamada de `decidir` no `__main__`.
- Excluir `fixture_motivo`, `caso_motivo`, suas chamadas, o mutante `sem-motivo` e os imports exclusivos desses casos.
- Atualizar as âncoras textuais dos mutantes `dispensa-sempre`, `executa-sempre` e `motivo-final` às assinaturas resultantes. Preservar suas testemunhas.

As comparações e condições de dispensa de D1/D2 permanecem exigidas pelo aval. `x_4_aval_0845.txt:2-4`.

**C. RED e mutante**

- Substituir `_motivo_integral` e seu mutante de presença obrigatória do motivo pelo teste de preservação do contrato de saída. `bin/tests/test_suite_impacto_host_mundo.sh:429` em x_5.
- Na fixture Python, acrescentar o ramo real `0/|1/--volta-intermediaria)` que D1 reconhece. `bin/tests/test_suite_impacto.py:707` em x_5.
- Selo fictício do censo emite motivo e resumo integral, sai 0. `test_z_vermelho.sh` sai 1.
- Pela porta real `volta_intermediaria.sh --somente-host <wt> --volta-intermediaria`, exigir rc 1 e saída iniciada por `SELOS HOST: test_z_vermelho.sh vermelho`. Sem o selo vermelho, exigir rc 0, resumo integral e contagem verde, sem motivo. [nao verificado]
- **Mutante:** reinserir exatamente a linha removida em A. A testemunha deve cair por rc 71 no cenário vermelho.

O RED atende à condição de classificação de `bin/volta_intermediaria.sh:24`.

**Testes a rodar na mesma volta** [nao verificado]

```bash
SO_CASOS=casos_porteiro bash bin/tests/test_censo_antes_da_vaga.sh
bash bin/tests/test_suite_impacto_host_mundo.sh
bash bin/tests/test_volta_intermediaria_rc.sh
bash bin/tests/test_suite_impacto.sh
```

Também `bash -n` nos arquivos shell tocados, conforme `x_3_brief_p3.md`. Depois, bateria intermediária, verificador e portões integrais previstos no aval. `CLAUDE.md:150-154`, `app/docs/PROMPTS.md:4161`.

LEI-AKITA proposta — `juizes novos=0 padrao=n/a (instrumento)`. `app/docs/LEIS.md:146`.

**Perguntas de lei: 0.** A lei resolve a redução de escopo. `CLAUDE.md:231-236`, `app/docs/LEIS.md:110`.

Nenhum arquivo foi escrito. Resultado do RED, mutante, testes e economia após a retirada **[nao verificado]**. [nao verificado]

## 22/12 05:27 · sessao 25eb23bdfaf2 · - · - · origem=Ronald (tmux)

**Saída da bateria.** A retirada de D3 restabelece o contrato de classificação dos vermelhos. A saída verde ainda inclui o resumo do censo, exigido pela prova e pelo recibo integral. A main imprime somente `SELOS HOST: N verde(s)` no sucesso (`bin/suite_impacto_host.sh:54-67`, x_5, `bin/suite_impacto_host.sh:65-87`).

Leitores identificados:

- `bin/volta_intermediaria.sh:18-28` — classifica pelo rc e pelo prefixo no erro.
- `bin/volta_intermediaria.sh:84-107` — contabiliza labels procurando ` <- ` e registra o veredito pelo rc. D3 pode inflar a contagem caso o nome de uma entrada contenha esse separador.
- `bin/suite_impacto.py:302-306` — repassa a saída ao stderr e julga pelo rc.
- `bin/vizinhos_da_volta.py:27-33` — repassa o rc do seletor.
- `bin/suite.sh:267-283` — separa stderr diagnóstico de stdout seleção e julga pelo rc.
- x_5, `bin/tests/test_censo_antes_da_vaga.sh:248-277` — leitor dos recibos filtra os prefixos conhecidos e exige resumo integral, contagem verde e identidade da árvore.
- `bin/acorda.py:82`, `bin/rc_sem_colher.py:219-221,313-315` — leitores genéricos de rc.
- `bin/tests/test_suite_impacto.py:710-714,740-757,957-1043,1099-1157`, `bin/tests/test_suite_impacto_host_mundo.sh:132,351-359`, `bin/tests/test_volta_intermediaria_rc.sh:54-77` — testemunhas dos contratos.
- Lançadores externos de recibos — [nao verificado]. x_1, fila 4, identifica a insuficiência da contagem verde isolada. [nao verificado]

**Achado adicional.** O teste `test_ocasiao_positiva_so_no_censo_da_volta`, introduzido em x_5, `bin/tests/test_suite_impacto.py:710`, usa uma fixture sem o ramo reconhecido pelo novo `grep` da D1. A expectativa de receber `--volta-intermediaria` contradiz `bin/suite_impacto_host.sh:48-51` do mesmo diff. Corrigir a fixture com um ramo real e executar esse teste. Execução [nao verificado].

Nenhum arquivo foi escrito e nenhum teste executado. [nao verificado]

## 22/12 05:27 · sessao 0b30ffe41ce4 · - · - · origem=Ronald (tmux)

- **Mesmo tipo de bloqueio:** sim, regressão no protocolo entre executor de host e consumidores, por argumento incompatível (x_1/B1, `bin/suite_impacto_host.sh:49`) e saída incompatível (x_2/B2, `bin/suite_impacto_host.sh:72`). O gatilho por arquivo e contagem já é suficiente (`CLAUDE.md:216-227`).
- **Impacto:** o selo integral mediu 389,67 s (6,49 min); c420 abandonada 601,84 s (10,03 min), sob cargas diferentes (`app/docs/RELATO.md:1444,1473`). Baterias antigas de três voltas consumiram 1290 s (21,5 min) cada (`app/docs/RELATO.md:6199-6201`). O comboio sofreu duas quedas em 699 e 664 s (`app/docs/RELATO.md:11323`). Frequência diária específica das voltas com host e economia efetiva desta cura [nao verificado].
- **Teto:** uma volta (`app/docs/PROMPTS.md:4161`, aval x_4 item 5). Uma volta aberta, nenhuma execução conclusiva demonstrada. A p1 foi cancelada enquanto esperava a trava, antes de começar (`app/docs/RELATO.md:1492,1496,1498-1499`). As antecipações pertencem à mesma volta, segundo x_3, e precedem a volta formal definida em `CLAUDE.md:150-154`.
- **Decisão:** retirar D3, menor superfície e menor complexidade, preservando o compromisso literal do aval x_4. A cura mais restritiva decorre da L-081 (`app/docs/LEIS.md:110`), com redução autorizada por `CLAUDE.md:231-234,278-281`. A saída de falha recupera o prefixo original. O resumo verde do censo ainda difere da main por causa do recibo obrigatório de prova (x_5, `bin/suite_impacto_host.sh:67-84`).
- **Perguntas de lei:** 0. A falta de medida específica permanece [nao verificado], e não exige lei nova (`CLAUDE.md:203-207`).

## 22/12 05:27 · sessao 50648b8ca6b0 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o contexto do ato humano e os arquivos do brief, depois abrir como fatia da O121 | onde: app/chamados/services/validacao.py:758

## 1. Os bloqueios anteriores

**ENTRADA-DE-OBRA (4) e (5): atendidos.** Construir sobre a t11 como fatia dependente da O121, com teto de uma fatia e duas voltas, respeita a lei. A junção indicada está registrada e o FOCO foi cumprido. `CLAUDE.md:273-282`, `app/docs/RELATO.md:93,996`.

**Bloqueio de x_3: atendido no desenho.** D2 e D3 exigem a consulta antes da invalidez, do aceite e do carimbo, inclusive quando o dia já é folga. Correspondem à correção registrada. `app/docs/BACKLOG.md:2946`.

Há, porém, um impedimento de implementação no contexto herdado da t11. `app/chamados/services/validacao.py:708-815`.

## 2. Competência entregue

**DECIDIDO PELA LEI L-113, L-002 e GERAR-TXT-NAO-FECHA-2112-1140:** deve-se consultar a autoridade da O121 para o ato humano individual. O corte autoriza expressamente o gravado da pessoa atingida pelo ato do admin quando existe TXT gerado e a competência permite o ato. `app/docs/LEIS.md:60,160-161`, `app/docs/PROMPTS.md:4179`.

A base distingue dois contextos.

- K6 continua identificando a existência de TXT vigente. `app/folha/export.py:668-706`.
- O ato humano consulta os impedimentos reais, inclusive tranca, holerite próprio e `GUARDA_COMPETENCIA`. `app/ponto/services/fechamento.py:2007-2046`.

O veto do aval deve acompanhar a autoridade vigente nesse contexto. O caminho genérico continua sujeito ao K6, expressamente protegido por teste da O121. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1212-1240`.

**Problema do brief:** hoje o fio e o cartão chamam a porta sem `ato_humano=True`. A entrada existente com esse argumento exige `somente_pergunta=True`, que recusa respostas de folga. D2 e D3, como escritos, deixam essa incompatibilidade aberta. `app/chamados/services/acoes_disputa.py:27-32`, `app/chamados/services/fio.py:463`, `app/chamados/services/validacao.py:758,795`.

## 3. Dependência da DIA

**Ordena o pouso.** A O199 consome o dia já estabelecido em `data_evento`. A DIA é dona da unificação dessa origem, e seu B3 segura somente o merge. A construção pode avançar sobre a O121, respeitando a ordem de integração e a certificação da árvore final. `app/chamados/juizes.py:346-350`, `app/chamados/services/disputa_emissao.py:478`, `app/docs/RELATO.md:2`, `app/docs/BACKLOG.md:9`.

## 4. Conferência do brief contra a BASE

| Decisão | Veredito |
|---|---|
| D1 | Corrigir somente a exceção da folga. `bloqueada_competencia` também representa a F6 antiga, portanto o veto desse estado precisa preservar os demais caminhos. `materializacao.py:997-1005,1067` |
| D2 | Reutilizar `entrega_que_barra_a_validacao`, garantindo o contexto correto da folga. `validacao.py:214-229` |
| D3 | Incompleta. Falta explicitar a entrada humana avulsa e tomar a trava da entrega antes da trava do colaborador. `validacao.py:758-815`, `declarar_dia.py:197-219` |
| D4 | Correta. Os dois cartões consomem o rótulo compartilhado. `chamados_tags.py:194-219`, `modal_fio.html:325`, `_pergunta_card.html:114` |
| D5 | Correta como requisito. O C6 ainda pode conservar uma irmã respondida viva apesar do carimbo de encerramento. `juizes.py:1615-1640`, `veredito_celula.py:209-218` |
| D6 | Correta. Provar também a repetição após o primeiro encerramento. `validacao.py:557-579,785-789` |

Referências da tabela relativas aos respectivos módulos em `app/`.

### Leitores e escritores

Os quatro leitores diretos da guarda permanecem os mesmos na BASE.

- `app/chamados/templatetags/chamados_tags.py:294,301`
- `app/chamados/services/fio.py:537`
- `app/colaboradores/services/calendario.py:129`

Nenhum quinto leitor direto encontrado. O Resolver conserva seu filtro de aplicabilidade de horário. `app/colaboradores/services/calendario.py:126-134`.

Dois consumidores merecem prova explícita.

- A Central publica o destino após consultar a disponibilidade do fio e possui sua própria carga de competência. `app/chamados/services/tarefa_do_dia.py:289,611-638,1049-1059`.
- Existe uma validação inline que percorre várias respostas. Ela deve permanecer fora da autorização avulsa da O121. `app/chamados/views_cobrar.py:172,205-226`.

Censo dos escritores reconferido.

- Carimbo de validação permanece em `app/chamados/services/validacao.py:165`.
- Declaração passou para `app/ponto/services/declarar_dia.py:221`, chamando o escritor em `app/escala/folgas.py:478-527`.
- Encerramento permanece em `app/ponto/services/veredito_celula.py:218`, pela porta de `app/chamados/models.py:3724`.

### Texto exato a acrescentar ao brief

**D2/D3 — substituir o trecho relativo ao `ato_humano`:**

> O clique individual de Aceitar folga do dia, autorizado ao supervisor, usa o contexto avulso da O121 na testemunha e na porta. Adequar a entrada existente para aceitar essa classe sem ampliar a validação de horário, inline, lote ou automática. Consultar a mesma autoridade antes do aceite e de qualquer carimbo, inclusive folga já declarada. Preservar a ordem de travas Empresa → Colaborador, a releitura sob trava e os efeitos da declaração individual existentes.

Fundamento em `app/chamados/services/validacao.py:758-815`, `app/chamados/services/fio.py:970-981`, `app/ponto/services/veredito_celula.py:260-286`.

**ARQUIVOS — acrescentar:**

> app/chamados/services/acoes_disputa.py app/chamados/views.py

São as entradas compartilhada e de detalhe que precisam distinguir o clique avulso do caminho genérico. `app/chamados/services/acoes_disputa.py:19-32,65-70`, `app/chamados/views.py:514-534`.

**RED — acrescentar:**

> TXT vigente sem impedimento permite o aceite individual pela regra da O121; tranca com TXT, holerite próprio e GUARDA_COMPETENCIA recusam, inclusive dia já declarado. Validação genérica com TXT continua recusada. Provar os dois POSTs reais, a disponibilidade publicada pela Central e a preservação da F6 nos demais casos. Resposta isolada do colaborador não declara folga. [nao verificado]

Fundamento em `app/ponto/services/fechamento.py:2007-2046`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1212-1240`, `app/chamados/services/materializacao.py:997-1005`.

**PRONTO — acrescentar o que falta do aval:**

> Pouso depois da O121 e da entrada correspondente da DIA, deploy, smoke de um aceite real pelo supervisor, recontagem das 291 respostas pela função real e lista das recusas por escala antiga infratora para a obra dona. Preservar Cadastro x Realidade e O246. CASO-DE-ORIGEM: col951, 24/09, competência [nao verificado]. [nao verificado]

`CLAUDE.md:29-32,46-49`, `app/docs/BACKLOG.md:1659,1683,1726,2993`, `app/chamados/services/vigia_fio.py:259-274`.

## 5. Perguntas de lei

**Zero perguntas de lei novas.** As divergências identificadas são de contrato técnico e migração para a autoridade existente. `CLAUDE.md:197-215`, `app/docs/LEIS.md:59-62`.

Com as correções textuais acima, a abertura pode seguir como fatia dependente. A execução dos RED, o fechamento efetivo das quatro irmãs, a contagem atualizada e a incidência da escala infratora permanecem [nao verificado].

## 22/12 05:27 · sessao 0c7cbfd870cc · - · - · origem=Ronald (tmux)

- **Impacto medido:** bateria verde de 143 selos em 2.900 s (48 min 20 s), carga 2,32, em `app/docs/RELATO.md:989`. Outra bateria verde de 142 selos em 5.670 s (94,5 min), em `app/docs/RELATO.md:1899`.
- Censo anterior em 389,67 s (6,49 min), tentativa c420 em 601,84 s (10,03 min), cargas diferentes e tentativa encerrada. `app/docs/RELATO.md:1473`. Ganho efetivo da PROVA antes/depois e número diário de voltas que acionam host [nao verificado].
- Três tentativas da pr7 entre 18:06 e 01:29, pela alteração de `app/docs/MAPA.md`, todas cortadas pelo teto de 420 s. `app/docs/RELATO.md:1362`. A n9 perdeu 39 min 37 s em quatro quedas, duas no censo. `app/docs/RELATO.md:284`.
- Teto de **uma volta**, 420 s por censo, `app/docs/PROMPTS.md:4161`, aval x_4(5). A meta de 200 s da SELOS-LENTOS é distinta, `app/docs/BACKLOG.md:3008`, `app/docs/PROMPTS.md:4193`.
- Uma volta em curso, nenhuma rodada concluída demonstrada. A primeira ficou na fila sem começar, `app/docs/RELATO.md:1496-1499`. As duas leituras antecipadas integram essa mesma volta, conforme x_3 e a definição da volta do meio em `CLAUDE.md:150-154`. Elas acionam o LACO independentemente da execução da bateria, `CLAUDE.md:216-228`.

## 22/12 05:22 · sessao 4922e774b8e5 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED e mutantes e completar a prova de montagem do mundo | onde: bin/tests/test_suite_impacto_host_mundo.sh:33

## Cura

- **D1** — O runner confere o ramo de argumentos do selo da candidata antes de passar `--volta-intermediaria`. Há uma única execução. (`bin/suite_impacto_host.sh:49`)
- **D2** — O SHA completo vem do `r.rc` da etapa colhida no RELATO da main. A referência ao commit, quando presente na prosa, precisa concordar com o recibo. (`bin/tests/test_censo_antes_da_vaga.sh:280`)
- **D3** — O motivo da execução integral aparece no log com o prefixo `PROVA-POR-ENTRADA`, distinto do prefixo dos recibos. (`bin/tests/test_censo_antes_da_vaga.sh:167`, `bin/suite_impacto_host.sh:72`)
- **D4** — Mantidos 168 mutantes, oito origens, oito controles e teto de 420 s. (`bin/tests/test_censo_antes_da_vaga.sh:34`, `bin/suite_impacto_host.sh:28`)

## RED antes e depois

| Testemunha | Antes da cura | Depois da cura |
|---|---|---|
| Candidata antiga | Exit 2 do selo | Verde | [nao verificado]
| Pouso com prosa fora da regex antiga | rc 2, SHA devolvido vazio | Verde | [nao verificado]
| Motivo da execução integral | Ausente do log | Verde | [nao verificado]

Testemunhas em `bin/tests/test_suite_impacto_host_mundo.sh:458` e `:490`, `bin/tests/test_censo_antes_da_vaga.sh:737`.

O porteiro terminou com `SO_CASOS falhas=0`, rc 3.

- Antes — **10,90 s** (`/tmp/tmp.w2UR0l2LnA/porteiro-base.out:41`).
- Depois — **12,79 s** (`/tmp/tmp.w2UR0l2LnA/porteiro-depois.out:55`).

A diferença de 1,89 s representa 0,45% do teto de 420 s. O custo em produção permanece [nao verificado].

## Mutantes

Todos abaixo produziram VERMELHO pelas respectivas testemunhas locais.

| Mutante | Regra retirada |
|---|---|
| `mundo-candidata-antiga` | Conferência do ramo que aceita o argumento |
| `sha-so-relato` | Aceitação do pouso pela autoridade do recibo | [nao verificado]
| `sha-curto` | Exigência do SHA completo |
| `sha-ausente` | Exigência do SHA presente no recibo |
| `relato-diverge` | Concordância entre RELATO e recibo |
| `sem-colheita` | Vínculo obrigatório com a etapa colhida |
| `sem-motivo` | Emissão do diagnóstico |
| `mundo-motivo` | Encaminhamento do diagnóstico pelo runner |

(`bin/tests/test_censo_antes_da_vaga.sh:798`, `bin/tests/test_suite_impacto_host_mundo.sh:471`, `:506`)

## Limite da execução

O `bash -n` passou nos três arquivos autorizados. O caso do mundo chegou a `contrato do executor OK`, mas terminou com rc 1 porque o sandbox impediu a criação da worktree descartável em `/tmp`. (`/tmp/tmp.w2UR0l2LnA/mundo-depois.out:3`, `bin/tests/test_suite_impacto_host_mundo.sh:33`)

Selo integral, pre-opus e bateria de pouso [nao verificado]. Certificação pendente pelo Code e pelo opus verificador. [nao verificado]

LEI-AKITA: origem=bin/suite_impacto_host.sh:50, testemunha=bin/tests/test_censo_antes_da_vaga.sh:588, RED=bin/tests/test_censo_antes_da_vaga.sh:737, quem-mais-le=bin/tests/test_censo_antes_da_vaga.sh:351, juizes novos=0, padrao=Architecture Conformance Test (armadilha: selar a FORMA e nao o SIGNIFICADO)

(`app/docs/GLOSSARIO.md:15`)

Perguntas de lei: 0.

## 22/12 05:19 · sessao 203cb9fa1e21 · RESOLVER-F1 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e regressões | onde: app/ponto/services/veredito_celula.py:504

## Cura

A devolução de uma batida retratada agora provoca rollback do ato inteiro e retorno imediato com `ok=False` e `acoes=[]`, antes da recomposição e do fechamento do fio. (`app/ponto/services/veredito_celula.py:504-512`)

Mensagem ao admin: “Há uma batida retratada em 09/12 às 14:00. Confira essa batida antes de resolver o dia.” (`app/ponto/services/veredito_celula.py:507-508`)

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:499, testemunha=app/ponto/registro_batida.py:195, RED=app/ponto/tests/test_veredito_view.py:500, quem-mais-le=censo da seção 4 de x_1, juizes novos=0, padrao=escritor unico

## RED-CERTO

Três testes escritos antes da cura, com relógio congelado pela fixture existente. (`app/ponto/tests/test_veredito_view.py:280`)

| Teste | Resultado esperado na BASE | Testemunha | [nao verificado]
|---|---|---|
| Retratada às 14h | Sucesso indevido | `app/ponto/tests/test_veredito_view.py:500` |
| Retratada às 15h | Sucesso indevido | `app/ponto/tests/test_veredito_view.py:503` |
| Filtro nas duas passagens | Verde | `app/ponto/tests/test_veredito_view.py:506` |

A segunda testemunha confere inclusive que o escritor criou efetivamente a primeira ponta antes da colisão. A fotografia integral e a observação da chamada de fechamento distinguem rollback ausente e rollback tardio. (`app/ponto/tests/test_veredito_view.py:487-498`)

Resultados de execução [nao verificado].

## Mutantes

**M8 — restaurar a aceitação da retratada.** Deve morrer na asserção do toast dos dois primeiros REDs. (`app/ponto/tests/test_veredito_view.py:492`)

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -501,11 +501,6 @@
                                                         data_turno=data if motivo is not None else None)
                         if gravada is None:
                             raise ValueError(err or 'registrar_batida recusou')
-                        if gravada.retratada_em is not None:
-                            transaction.set_rollback(True)
-                            return {'ok': False, 'veredito': veredito, 'acoes': [],
-                                    'erros': ['Há uma batida retratada em %s. Confira essa batida antes de resolver o dia.'
-                                              % timezone.localtime(nb.timestamp).strftime('%d/%m às %H:%M')]}
                         acoes.append('materializou %s %s' % (nb.tipo, timezone.localtime(nb.timestamp).strftime('%d/%m %H:%M')))
                     except Exception as e:  # colisao S148 / guard competencia -- fail-loud
                         erros.append('marco %s %s: %s' % (nb.tipo, timezone.localtime(nb.timestamp).strftime('%H:%M'), e))
```

**M9 — recusar sem rollback.** Deve morrer na igualdade da fotografia do segundo RED. (`app/ponto/tests/test_veredito_view.py:497,503`)

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -502,7 +502,6 @@
                         if gravada is None:
                             raise ValueError(err or 'registrar_batida recusou')
                         if gravada.retratada_em is not None:
-                            transaction.set_rollback(True)
                             return {'ok': False, 'veredito': veredito, 'acoes': [],
                                     'erros': ['Há uma batida retratada em %s. Confira essa batida antes de resolver o dia.'
                                               % timezone.localtime(nb.timestamp).strftime('%d/%m às %H:%M')]}
```

**M10 — recusar depois de fechar o fio, mesmo com rollback.** Deve morrer na asserção `fechar.assert_not_called()`. (`app/ponto/tests/test_veredito_view.py:498`)

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -363,6 +363,7 @@
     if veredito not in VEREDITOS:
         return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['veredito invalido']}
     acoes, erros = [], []
+    recusa_retratada = None
     datas_aviso_abono = []
     with transaction.atomic():
         from chamados.models import PerguntaDisputa as _PD_ordem
@@ -502,10 +503,10 @@
                         if gravada is None:
                             raise ValueError(err or 'registrar_batida recusou')
                         if gravada.retratada_em is not None:
-                            transaction.set_rollback(True)
-                            return {'ok': False, 'veredito': veredito, 'acoes': [],
-                                    'erros': ['Há uma batida retratada em %s. Confira essa batida antes de resolver o dia.'
-                                              % timezone.localtime(nb.timestamp).strftime('%d/%m às %H:%M')]}
+                            recusa_retratada = {'ok': False, 'veredito': veredito, 'acoes': [],
+                                                'erros': ['Há uma batida retratada em %s. Confira essa batida antes de resolver o dia.'
+                                                          % timezone.localtime(nb.timestamp).strftime('%d/%m às %H:%M')]}
+                            break
                         acoes.append('materializou %s %s' % (nb.tipo, timezone.localtime(nb.timestamp).strftime('%d/%m %H:%M')))
                     except Exception as e:  # colisao S148 / guard competencia -- fail-loud
                         erros.append('marco %s %s: %s' % (nb.tipo, timezone.localtime(nb.timestamp).strftime('%H:%M'), e))
@@ -540,6 +541,9 @@
             veredito=veredito,
             resumo=lambda a: 'Resolvido pelo admin na celula do dia (%s): %s.'
                              % (veredito, '; '.join(a) or 'sem escrita'))
+        if recusa_retratada is not None:
+            transaction.set_rollback(True)
+            return recusa_retratada
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

**M7 — retirar o filtro das batidas ensaiadas.** Deve morrer na conferência das identidades entregues ao juiz. (`app/ponto/tests/test_veredito_view.py:533-536`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1459,7 +1459,7 @@
     if janela_ensaio is not None:
         from ponto.turnos import batidas_apuraveis
         inicio_ensaio, fim_ensaio = janela_ensaio
-        batidas = sorted((b for b in batidas_apuraveis(colab, batidas=batidas)
+        batidas = sorted((b for b in batidas
                           if inicio_ensaio <= b.timestamp < fim_ensaio),
                          key=lambda b: (b.timestamp, b.pk))
         historico_ensaio = list(batidas_apuraveis(colab).exclude(
```

## Conferência da entrega

- Sintaxe Python conferida nos dois arquivos autorizados e nas quatro variantes dos mutantes, em memória. `git diff --check` passou. (`app/ponto/services/veredito_celula.py:504`, `app/ponto/tests/test_veredito_view.py:424`)
- Diff limitado aos dois arquivos autorizados, com 120 linhas acrescentadas.
- CASO-DE-ORIGEM col502 preservado nos testes existentes. (`app/ponto/tests/test_veredito_view.py:379-389`)

REDs, execução dos mutantes, regressões, suíte inteira, sombra e conferência pela tela [nao verificado]. Certificação pendente do Code e do opus verificador. [nao verificado]

## 22/12 05:14 · sessao 5e608c34a039 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar as portas construídas e o caso de origem | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:452

# O121 — Entrega t11b, fatia 1/3

## 1. Conferência de x_8 contra as decisões

| Decisão | Estado encontrado e conclusão da t11b |
|---|---|
| D41 | A recusa integral estava construída. Reintroduzi as asserções positivas da troca integralmente permitida, pelas opções explícita e padrão. `app/escala/folgas.py:160`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:169` |
| D42 | A invalidação delimitada e a proteção do escritor automático estavam construídas. Completei o selo de conservação da foto, célula, mensal e DiaPago. `app/ponto/services/fechamento.py:2058`, `app/escala/folgas.py:274`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:326` |
| D43 | A propagação das recusas estava construída. Completei os selos da regeneração direta e dos extras em JSON e HTMX. `app/colaboradores/services/vinculo.py:544`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:394`, `:1097` |
| D44 | Completei os selos das ofertas avulsas e a publicação da recusa conhecida pelo simulador. Retirei a ampliação administrativa das listas. `app/colaboradores/services/calendario.py:170`, `app/ponto/tests/test_resolver_f1a.py:850`, `:1037` |
| D45 | A composição dos dias julgados estava construída. Completei os selos do juiz da célula, da outra PK, das três competências e do envelope. Catraca medida em 47. `app/ponto/tests/test_resolver_f1a.py:790`, `:910`, `:995`, `app/core/tests/test_medida_turno_do_par.py:131` |
| D46 | Ampliação inteira retirada, conforme a condição do brief. `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298` |
| D47 | Leitura única construída em x_8. Selo original preservado. `app/escala/folgas.py:123`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:208` |
| D48 | `is_naive` estava acrescentado. Completei o dublê necessário à chamada do simulador extraído. As asserções da grade ficaram intactas nesta volta. `app/chamados/tests/e3_lu3_apoio.py:47`, `:144`, `app/ponto/tests/test_resolver_f1a_grade.py:208` |

**Certificação integral pelo Code e pelo opus: [nao verificado].**

## 2. Retirada integral das listas administrativas

A ampliação exigia alcançar também os consumidores legados da carga, incluindo os dublês fora de ARQUIVOS. `app/chamados/tests/e3_v8_apoio.py:54`, `app/chamados/tests/test_e3_r3_c6_sem_banco.py:152`

Restabeleci o comportamento do ancestral `7051de2c0` nestes sítios.

- Carga das listas e da retenção. `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`
- Publicação direta da retenção. `app/folha/portas_retencao.py:367`
- Destinos da Central. `app/chamados/services/tarefa_do_dia.py:1011`
- Selos da retenção e das pautas. `app/folha/tests/test_os6_fio_unico_sem_banco.py:243`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py:73`

A autorização da carga usada especificamente pelo Resolver avulso permanece necessária à porta do calendário. `app/colaboradores/services/calendario.py:195`

O caso administrativo real da D46 e sua migração ponta a ponta ficam retirados desta fatia. Certificação dessa ampliação [nao verificado].

## 3. Asserções retiradas ou modificadas

| Asserção anterior | Decisão e substituição |
|---|---|
| Opção mista habilitada no GET | D41. Opção mista desabilitada e opção integral habilitada. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:203`, `:229` |
| POST misto com status 200 | D41. Status 400 no misto, 200 no integral. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:208`, `:232` |
| `dados['ok']` verdadeiro no misto | D41. Falso no misto, verdadeiro no integral. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:210`, `:233` |
| Folga aberta materializada no misto | D41. Asserção recolocada no positivo integral. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:234` |
| Célula aberta virava folga no misto | D41. Asserção recolocada no positivo integral. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:236` |
| Previsto mensal aberto diminuía no misto | D41. Asserção recolocada no positivo integral. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:237` |
| Igualdade da fotografia fechada | D41/D42. Igualdade ampliada à pessoa, às fotos e ao vínculo inteiro na recusa. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:193` |
| HTMX misto com status 200 | D41. Status 204 com motivo e data. Positivo HTMX preservado na extensão permitida. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:219`, `:362` |
| Lista administrativa com `fio='admin'` na fixture antiga | D46, retirada integral das listas. Permanecem os selos administrativos legados em `app/folha/tests/test_os6_fio_unico_sem_banco.py:243`, `:249` |
| `_carga` chamada com `ato_humano=True` | D44/D46, retirada integral. Chamada legada restabelecida em `app/folha/fora_da_folha.py:67` |
| Carga da gaveta chamada com `ato_humano=True` | D44/D46, retirada integral. Chamada legada restabelecida em `app/folha/portas_retencao.py:298` |
| Porta passada a `destinos_das_datas` igual à da lista | D44/D46, retirada integral. Cobertura legada da rota vigente preservada em `app/folha/tests/test_os6_fio_unico_sem_banco.py:315` |
| Fixture substituta com `fato_em_ausencia`, nenhuma pergunta viva e `fio='admin'` antes/depois do TXT | D46, retirada integral. Caso real pós-TXT fica na porta retirada, com execução [nao verificado]. |
| Contexto administrativo explícito nas duas chamadas da fixture substituta | D46, retirada integral. Chamadas legadas em `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298` |
| Destino sem Central na fixture substituta e na publicação direta | D44/D46, retirada integral. Projeção legada em `app/chamados/services/tarefa_do_dia.py:1011`, `app/folha/portas_retencao.py:367` |
| Contexto `ato_humano=False` explícito nas pautas e avisos | D46, retirada integral. Seleção legada e seus selos em `app/ponto/services/pautas_dos_discordantes.py:85`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py:73` |

As substituições relativas às listas são cobertura do contrato legado. O RED administrativo da ampliação retirada fica pendente para sua própria fatia.

## 4. Censo D44 — oferta, escrita e selo

| Sítio | Oferta | Escrita | Selo |
|---|---|---|---|
| Aprovar DP | `app/ponto/views.py:1678` | `app/ponto/services/justificativa.py:380` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:908` |
| Materializar saída DP | `app/ponto/views.py:3351` | `app/ponto/services/justificativa.py:754` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:908`, `:936` |
| Flip no calendário | `app/colaboradores/services/calendario.py:153`, `app/templates/colaboradores/partials/_calendario_grade.html:141` | `app/ponto/services/flip_batida.py:68`, `:89` | `app/ponto/tests/test_resolver_f1a.py:1037`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:770` |
| Flip na fila humana | `app/ponto/views.py:3570`, `app/templates/ponto/flip_fila.html:17` | `app/ponto/services/flip_batida.py:68` | Mesmos selos das duas ofertas acima |
| Trabalhou | `app/colaboradores/services/calendario.py:165`, `:173`, `app/templates/ponto/partials/_veredito_dia.html:54` | `app/ponto/services/veredito_celula.py:503`, `:538`, `:575` | `app/ponto/tests/test_resolver_f1a.py:835`, `:850`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:712` |
| Chat de folga | `app/core/views_ia.py:801` | `app/ponto/services/declarar_dia.py:182`, `app/escala/folgas.py:436` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1097` |
| Calendário, plano e regeneração | `app/colaboradores/views.py:321`, `app/templates/colaboradores/partials/painel_vinculo.html:207` | `app/colaboradores/services/vinculo.py:511`, `:537`, `:544` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:169`, `:394`, `:1097` |
| Extensão futura | Resposta em `app/colaboradores/views.py:263` | `app/escala/folgas.py:820`, `:854`, `:882` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:362` |
| Destinos VALIDAR/DECIDIR | Retirada. `app/chamados/services/tarefa_do_dia.py:932`, `:1011` | Central legada. `app/chamados/services/fio.py:458` | Legado: `app/folha/tests/test_os6_fio_unico_sem_banco.py:243` |
| Retenção vigente | Retirada. `app/folha/portas_retencao.py:281` | Central legada. `app/chamados/services/fio.py:534` | Legado: `app/folha/tests/test_os6_fio_unico_sem_banco.py:315` |
| Publicação dos dias | Retirada. `app/folha/portas_retencao.py:326` | Destinos legados. `app/chamados/services/tarefa_do_dia.py:1011` | Legado: `app/folha/tests/test_os6_fio_unico_sem_banco.py:243`, `:249` |
| Publicação direta | Retirada. `app/folha/portas_retencao.py:367` | Destinos legados. `app/chamados/services/tarefa_do_dia.py:974` | Legado: `app/folha/tests/test_os6_fio_unico_sem_banco.py:295` |
| Resolver horário | `app/colaboradores/services/calendario.py:126` | `app/ponto/services/veredito_celula.py:271`, `app/chamados/services/materializacao.py:1043` | `app/ponto/tests/test_resolver_f1a.py:352`, `:475`, `:504`, `:524` |
| Feriado vira trabalho | `app/colaboradores/services/calendario.py:918` | `app/ponto/views.py:3730`, `app/ponto/portas/celula.py:767` | `app/ponto/tests/test_kaua_feriado_pela_tela.py:105`, `:149` |
| Revisão C13 | `app/ponto/services/par_relampago_na_lista.py:397` | `app/ponto/services/par_relampago_na_lista.py:454` | `app/ponto/tests/test_revisar_par_relampago.py:347`, `:369`, `:416` |
| Plano de Folgas | `app/escala/views_plano_folgas.py:172`, `:245` | `app/escala/folgas.py:479` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:139` |

## 5. RED e execução local

### RED observado sobre 274ac29df

| Selo | Falha observada |
|---|---|
| `app/ponto/tests/test_resolver_f1a.py:835` | Ausência do impedimento F6 da marca simulada |
| `app/ponto/tests/test_resolver_f1a.py:850` | Ausência do motivo da recusa do simulador |
| `app/ponto/tests/test_resolver_f1a.py:880` | Dia perfeito protegido declarado resolvido |
| `app/ponto/tests/test_resolver_f1a.py:890` | RuntimeError da relavra escapou do envelope |
| `app/ponto/tests/test_resolver_f1a.py:900` | Plantio aceitou outra competência trancada |
| `app/ponto/tests/test_resolver_f1a.py:910` | Plantio aceitou o ato que alcançava três competências |
| `app/ponto/tests/test_resolver_f1a.py:995` | Flip aceitou o dia reassociado |
| `app/ponto/tests/test_resolver_f1a.py:1037` | Oferta de flip sem o impedimento |
| `app/chamados/tests/test_e3_c8c_sem_banco.py:153` | Dublê sem `is_naive` |
| `app/ponto/tests/test_resolver_f1a.py:790` | Nenhuma chamada ao juiz do dia da célula |

Os nove primeiros seletores apresentaram nove falhas de asserção sobre a t10 e nove sucessos na construção. O décimo apresentou a falha de asserção da chamada ausente, com sucesso após restauração da construção. Certificação pelo Code [nao verificado].

### RED encaminhado ao Code

| Decisão | Selo e motivo esperado |
|---|---|
| D41 | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:169`. Oferta mista habilitada e aplicação indevida |
| D42 | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:285`, `:304`. Invalidação dos mensais alheios ou protegidos |
| D42 | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:326`, `app/escala/tests/test_foto_folga_continua.py:136`. Falta protegida selecionada ou escrita e origem da foto substituída |
| D43 | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:362`, `:394`, `:1097`. Recusa, data ou motivo ausente da resposta |
| D44 | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:712`, `:739`, `:770`, `:908`, `:936`. Oferta conhecida diverge da confirmação |
| D45 | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:804`, `:825`. FuroDiario protegido alterado ou relavra sem envelope e rollback |
| D46 | Retirada integral, conforme seção 2 |
| D47 | `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:208`, `:229`. Repetição de perguntas à fonte |
| D48 | `app/ponto/tests/test_resolver_f1a_grade.py:208`, `:223`, `:248`, `:273`. Quatro erros registrados em x_3 |

Execução ORM dos RED acima [nao verificado]. A máquina desta chamada carece de Django. Consegui exercitar a leitura da grade em memória, incluindo a oferta de entrada respondida. Renderização dos templates e resultado dos quatro selos da grade [nao verificado].

### Catraca

Medição local pelo censo existente e pelos registros de `app/core/tests/test_medida_turno_do_par.py:131`, `:492`, `:518`, `:548`, `:616`.

| Medida | Resultado |
|---|---:|
| Pareadores | 9 |
| Derivações de dia | 47 |
| A1 | 6 |
| B1 | 44 |
| A2 | 15 |
| B2 | 165 |

Os quatro seletores de registro e `app/ponto/tests/test_contract_no_batida_date.py:431` passaram no ensaio em memória. Nenhum registro residual novo exigido pelo censo.

Os 21 testes de `app/chamados/tests/test_e3_r3_c6_sem_banco.py` passaram no ensaio local. Os três seletores de retenção legada e os testes de `app/chamados/tests/test_e3_r3_c11_sem_banco.py` também passaram no recorte dirigido.

## 6. Portas da entrega

**Construídas para certificação**

- Resolver horário, inclusive corrigir, devolver e encerrar silêncio. `app/ponto/tests/test_resolver_f1a.py:475`, `:504`, `:524`
- Aprovação DP e materialização de saída. `app/ponto/services/justificativa.py:380`, `:754`
- Trabalhou avulso e flip. `app/ponto/services/veredito_celula.py:503`, `:625`, `app/ponto/services/flip_batida.py:68`, `:105`
- Folga pelo chat. `app/ponto/services/declarar_dia.py:182`
- Troca integralmente permitida de calendário. `app/colaboradores/services/vinculo.py:511`, `:552`
- Feriado vira trabalho e revisão C13. `app/ponto/views.py:3730`, `app/ponto/services/par_relampago_na_lista.py:454`

**Retiradas**

- Listas administrativas e gaveta da retenção, D44/D46. `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`
- Central, vínculo geral, cobrança e aprovação individual de exceção, fatia 2/3. `app/chamados/services/acoes_disputa.py:27`, `app/colaboradores/services/vinculo.py:358`, `app/chamados/services/cobrar_dia.py:41`, `app/chamados/services/acoes_chamado.py:46`
- Calendário parcialmente permitido, fatia 3/3. `app/escala/folgas.py:160`

### Caso de origem

Os três testes de origem foram preservados em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:139`, `:142`, `:147`. A reprodução confere classificação, refazimento da hora, refazimento da folga, segundo TXT, conteúdo e hash do primeiro e igualdade do gravado da pessoa apta em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:452`, `:484`, `:509`.

**Verde do caso de origem na suite com banco, sombra dos 959 dias e resultado em produção: [nao verificado].** [nao verificado]

D25. Os selos O44 indicados permanecem iguais ao ancestral 7051de2c0. `app/chamados/tests/test_validacao_respeita_tranca.py:57`, `:68`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:252`, `app/chamados/tests/test_cobrar_dia.py:45`. Resultado ORM [nao verificado].

D27. A fixture possui superusuário ativo para o sistema. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:29`. Ruff [nao verificado].

## 7. Recorte para certificação

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_f1a_grade \
  ponto.tests.test_resolver_passa_na_frente \
  ponto.tests.test_flip_batida \
  ponto.tests.test_flip_auto \
  ponto.tests.test_veredito_celula \
  ponto.tests.test_contract_no_batida_date \
  ponto.tests.test_contract_competencia_lavrada \
  ponto.tests.test_previsto_zerado_sem_guarda \
  ponto.tests.test_declarar_dia \
  ponto.tests.test_o320_pauta_dos_discordantes \
  ponto.tests.test_kaua_feriado_pela_tela \
  ponto.tests.test_revisar_par_relampago \
  core.tests.test_ia_declarar_dia \
  core.tests.test_medida_turno_do_par \
  escala.tests.test_foto_folga_continua \
  colaboradores.tests.test_ui_vinculo_mostra_calendario \
  colaboradores.tests.test_o207_vinculo_inicio_declarado \
  chamados.tests.test_e3_c8c_sem_banco \
  chamados.tests.test_e3_r3_c6_sem_banco \
  chamados.tests.test_e3_r3_c11_sem_banco \
  chamados.tests.test_validacao_respeita_tranca \
  chamados.tests.test_o44_tranca_nao_barra_o_toque \
  chamados.tests.test_cobrar_dia \
  folha.tests.test_os6_fio_unico_sem_banco
```

Recorte integral [nao verificado]. A inspeção sintática dos 12 arquivos Python modificados e `git diff --check` terminaram sem erro. Alterações entregues na cópia, sem commit. [nao verificado]

LEI-AKITA: origem=app/ponto/services/fechamento.py:2058 e app/escala/folgas.py:160, testemunha=app/ponto/services/fechamento.py:2007 e app/ponto/turnos.py:3246, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:169 e app/ponto/tests/test_resolver_f1a.py:835, quem-mais-le=app/colaboradores/services/calendario.py:142 e censo D44, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

perguntas de lei: 0

## 8. Mutantes anteriores

**M77–M95:** os diffs respectivos não vieram no material desta chamada. Os identificadores atingidos pela inversão do calendário parcial e pela retirada das listas estão [nao verificado]. M111 substitui a regra da aplicação parcial pela recusa integral da D41. Os mutantes exclusivos da ampliação administrativa retirada deixam de integrar esta fatia.

**M96–M110:** os quinze mutantes foram ensaiados isoladamente na construção atual e apresentaram falhas de asserção.

M99, M100, M101, M104, M107 e M109 conservam a transformação original de x_4. Os equivalentes dos demais, com os contextos atuais, seguem abaixo. Certificação pelo Code [nao verificado].

### M96 equivalente — Recoloca F6 no plantio

Selo `app/ponto/tests/test_resolver_f1a.py:790`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -560,3 +560,3 @@
                             dia_turno = dia_do_turno_da_celula(data)
-                            opcoes_ato['fato_de_chao'] = True
+                            opcoes_ato['fato_de_chao'] = False
                         gravada, err = registrar_batida(colaborador, nb.timestamp, nb.tipo, 'manual', autoridade_humana=True,
```

### M97 equivalente — Dispensa F6 da outra competência antes do plantio

Selo `app/ponto/tests/test_resolver_f1a.py:817`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -538,3 +538,3 @@
                     veto = motivo_que_barra_ato_humano(colaborador, data, outros_dias=sorted(instantes_afetados),
-                                                       conferir_f6=True)
+                                                       conferir_f6=False)
                     if veto:
```

### M98 equivalente — Retira as duas guardas anteriores ao plantio

Selo `app/ponto/tests/test_resolver_f1a.py:865`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -503,3 +503,3 @@
             veto = motivo_que_barra_ato_humano(colaborador, data, conferir_f6=True)
-            if veto:
+            if False:
                 return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [veto]}
@@ -539,3 +539,3 @@
                                                        conferir_f6=True)
-                    if veto:
+                    if False:
                         return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [veto]}
```

### M102 equivalente — Retira autorização do botão

Selo `app/ponto/tests/test_resolver_f1a.py:949`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3496,3 +3496,3 @@
     try:
-        ok, msg = flip_tipo(b, request=request, motivo=(request.POST.get('motivo') or '').strip(), ato_humano=True)
+        ok, msg = flip_tipo(b, request=request, motivo=(request.POST.get('motivo') or '').strip(), ato_humano=False)
     except RuntimeError as erro:
```

### M103 equivalente — Recoloca a guarda legada no flip humano

Selo `app/ponto/tests/test_resolver_f1a.py:949`.

```diff
--- a/app/ponto/services/flip_batida.py
+++ b/app/ponto/services/flip_batida.py
@@ -67,3 +67,3 @@
 
-        

[truncado em 20000 de 38070 caracteres]

## 22/12 05:07 · sessao d3a0298565c6 · PORTA-MEDE-A-QUE-VAI-SAIR · leitura · origem=Code

RESUMO: achado | proximo: medir a m1 na sombra antes do pouso | onde: app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:79

## 1. Selo da manhã na sombra

O comando correspondente ao cron é:

```bash
python manage.py tenant_command selo_leitores_no_mesmo_numero \
  --schema=juliani --rollout --origem cron
```

O seletor da m1 já está na cópia. Seleciona empresas ativas em rollout, fixa a data uma vez e mede todas as anteriores sem TXT vigente antes das correntes. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:79-100, app/config/crons.py:1933-1936`

### Universo e custo

| Medida | Resultado |
|---|---|
| Empresas ativas em rollout | N |
| Anteriores sem TXT vigente | A |
| Alvos da rodada | N + A |
| Empresa 2, espera anterior informada | 576 s |
| Quatro empresas, espera anterior informada | 1.260 s |
| Duração individual dos demais alvos | [nao verificado] |

Recorte pelo código em `app/ponto/services/he_pendente_lavrado.py:330-346`. Tempos informados em `x_3_aval.txt:2`.

Se N=4, haverá entre quatro e oito alvos. A quantidade efetiva e os IDs elegíveis estão [nao verificado].

Em 22/12/2026, o corte de cada empresa determina a competência:

| Corte | Anterior | Corrente |
|---|---|---|
| Até dia 22 | 12/2026 | 01/2027 |
| Após dia 22 | 11/2026 | 12/2026 |

`app/ponto/janelas.py:34-83`

### Entrada pela porta existente

Na sessão autorizada a executar o ensaio:

```bash
cd /home/ronald/saas-hasner

COPIA=/home/ronald/codex_ws/c0243aaf84d3ab054f4c63962c6ff6b0bf989f4b

bin/sombra.sh --conferir

SOMBRA_ARVORE="$COPIA/app" bin/sombra.sh \
  --rodar medida_selo.py porta_m1
```

- `--conferir` verifica carimbo do dia, status e existência do banco. `bin/sombra.sh:545-570,598`
- `--rodar` procura o script em `logs/sombra/`, toma a trava e entra no schema `juliani`. `bin/sombra.sh:618-628`
- `SOMBRA_ARVORE` monta a cura em `/app:ro`, com logs e media em tmpfs. A cópia precisa ter esses pontos de montagem. `bin/sombra.sh:179-192`
- O banco e servidor são fixados em `sombra` e `sombra_db`, com guarda adicional antes do comando. `app/config/settings/sombra.py:30-51, bin/sombra.sh:80`
- A própria porta repõe a lavra, mediante leitura de prod e gravação na sombra. `bin/sombra.sh:136-166,624`

**Achado sobre o relógio:** o `--bloco` da sombra usa o relógio real. A receita disponível para congelamento com avanço do tempo é `freezegun.freeze_time(..., tick=True)`. O roteiro aplica essa receita à manhã de 22/12/2026. `bin/sombra.sh:477-518, bin/regua_calendario.sh:29-34, app/requirements.txt:43`

### Persistência e recuperação

O selo grava:

- Pedido, tentativa e carimbo diário por empresa e competência, em `MetricaSnapshot`. `app/folha/porta_export.py:784-821,1136-1193,1257-1283`
- Retrato de HE quando aplicável e quando ainda não existe TXT vigente. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61`
- Fechamento de tentativas mortas e eventuais recusas críticas no log. `app/folha/porta_export.py:1333-1354, app/core/recusa_critica.py:70-86`

O próximo `--refazer` completo basta para eliminar as modificações do ensaio, pois recria o banco a partir do dump e reaplica a máscara. Restaurar exatamente o instante anterior ao ensaio exigiria uma cópia daquele instante, cuja existência está [nao verificado]. `bin/sombra.sh:348-358,391-402,572-585`

## 2. Tempo do clique

O caminho real é:

```text
Gerar TXT
  → folha:gerar_txt
  → gerar_dominio_txt
  → travar_entrega
  → porta_export.abrir_a_porta
      → estado_da_porta
      → pedir
      → on_commit(disparar)
          → selo_leitores_no_mesmo_numero
```

`app/templates/folha/index.html:87, app/folha/urls.py:21, app/folha/views.py:127-166, app/folha/porta_export.py:1448-1493`

Devem sair três tempos por empresa elegível:

- **Antes, resposta do clique:** `abrir_a_porta`, partindo de `SEM_MEDICAO`.
- **Antes, espera pela conferência:** execução do selo real, adotando a tentativa aberta pelo clique.
- **Depois:** `abrir_a_porta`, partindo de `PRONTA`, incluindo o custo de `travar_entrega`.

`app/folha/porta_export.py:1197-1235,1448-1483`

O clique anterior responde enquanto a medição prossegue em segundo plano. Os 9,6 minutos informados representam a espera pela conferência. O tempo de entrega completa do TXT permanece [nao verificado], pois a view ainda executa trabalho após abrir a porta. `app/folha/views.py:165-311, x_3_aval.txt:2`

**Acima de 20 segundos depois da medida, volta ao chat.** `x_3_aval.txt:10`

## 3. Corredor da manhã

Projeção com o orçamento existente na cópia:

| Elo | Fim orçado |
|---|---:|
| `vigiar_fio_morto` | 08:38:33 |
| `vigiar_carimbo_sem_registro` | 08:39:45 |
| `vigiar_ausencia_x_veredito` | 08:40:15 |
| `vigia_pareador_celula` | 08:40:45 |
| `lavrar_cxr_do_motor` | 08:58:18 |
| `selo_leitores_no_mesmo_numero` | 09:13:52 |
| Selo acrescido dos 21 min | 09:34:52 |
| Selo acrescido dos 21 min com folga de 50% | 09:45:22 |

Projeção derivada de `app/config/crons.py:671,1861,1899-1936, app/config/crons_duracao.json:87,113-123, app/config/orcamento_cron.py:32-50`.

O selo é o último elo. Portanto, **zero sucessores encadeados são empurrados** pela extensão dele. A concorrência efetiva com os outros trabalhos da manhã está [nao verificado]. `app/config/crons.py:1933-1936`

O placar das 08:40 tem 87 segundos de folga em relação ao fim orçado do vigia. O término efetivo do vigia e a leitura do carimbo naquele horário estão [nao verificado]. `app/config/crons.py:801-803, app/core/management/commands/pipeline_placar.py:87-110,148-149`

### Qual número entra no orçamento

O medidor existente é `bin/crons_duracao.py`. Ele calcula, para a chave global `selo_leitores_no_mesmo_numero`:

```text
orçamento_s = max(30, round(p95(durações integrais) × 1,5))
```

Usa as corridas dos últimos sete dias, com exit 0 ou 2. A amostra é a rodada completa. `bin/crons_duracao.py:29-40,69-101`

O orçamento atual é 934 s. O cenário de 21 minutos adicionais representa 2.194 s projetados, ou 2.824 s aplicando a folga também ao acréscimo bruto. O orçamento novo efetivamente medido está [nao verificado]. `app/config/crons_duracao.json:87, x_3_aval.txt:8`

Há um segundo corredor a conferir. A sombra da virada tem orçamento de 11.986 s e teto de 225 minutos. Se os 21 minutos adicionais também ocorrerem integralmente nesse bloco, com folga de 50%, o orçamento projetado passa a 232 minutos. O custo efetivo desse bloco está [nao verificado]. `app/config/crons_duracao.json:91, app/config/crons.py:235-243,291-304`

## 4. Scripts prontos

Os três scripts abaixo são entregues como texto, para execução posterior na sessão autorizada. Sua execução está [nao verificado].

### Script 1 — `medida_clique.py`

**Grava temporariamente na sombra, com rollback.** O ensaio anterior retira apenas os dois registros diários da porta daquele alvo, abre um pedido real e executa o corpo do job. O rollback descarta os gravados e o callback que dispararia o subprocesso. A fase posterior usa o carimbo deixado pelo rollout. `app/folha/porta_export.py:938-947,1095-1123,1448-1462`

```python
import io
import math
import time

from django.core.management import call_command
from django.db import transaction
from django.utils import timezone

from folha import porta_export as pe
from folha.export import travar_entrega
from inteligencia.models import MetricaSnapshot


def clock():
    return time.clock_gettime(time.CLOCK_MONOTONIC)


def ms(t):
    return math.ceil((clock() - t) * 1000)


def medir_clique(alvos, fase, emitir):
    ruins = 0

    for emp, mes, ano in alvos:
        with transaction.atomic():
            t = clock()
            travar_entrega(emp.pk)
            trava_ms = ms(t)

            estado = pe.estado_da_porta(emp, mes, ano)
            abertura_ms = espera_ms = -1
            rc = 0
            pronta = False

            if fase == 0 and estado["codigo"] != pe.EM_CONFERENCIA:
                MetricaSnapshot.objects.filter(
                    escopo="empresa",
                    escopo_id=emp.pk,
                    data_ref=timezone.localdate(),
                    chave__in=[
                        pe.chave_do_pedido(mes, ano),
                        pe.chave_do_carimbo(mes, ano),
                    ],
                ).delete()

                assert pe.estado_da_porta(
                    emp, mes, ano
                )["codigo"] == pe.SEM_MEDICAO

                t = clock()
                barra = pe.abrir_a_porta(emp, mes, ano)
                abertura_ms = trava_ms + ms(t)

                pedido = pe.estado_da_porta(emp, mes, ano)
                assert barra
                assert pedido["codigo"] == pe.EM_CONFERENCIA

                try:
                    call_command(
                        pe.CMD_DA_MEDICAO,
                        empresa=emp.pk,
                        mes=mes,
                        ano=ano,
                        origem="clique",
                        tentativa=pedido["pedido"].detalhe["tentativa"],
                        stdout=io.StringIO(),
                        stderr=io.StringIO(),
                    )
                except SystemExit as exc:
                    rc = int(exc.code or 0)

                espera_ms = trava_ms + ms(t)
                pronta = pe.estado_da_porta(
                    emp, mes, ano
                )["codigo"] == pe.PRONTA

            elif fase == 1 and estado["codigo"] == pe.PRONTA:
                t = clock()
                barra = pe.abrir_a_porta(emp, mes, ano)
                abertura_ms = trava_ms + ms(t)
                espera_ms = abertura_ms
                pronta = not barra

            transaction.set_rollback(True)

        ruim = (
            not pronta or rc != 0 or
            (fase == 1 and abertura_ms > 20000)
        )
        ruins += int(ruim)

        emitir(
            "CLIQUE", fase, emp.pk, mes, ano,
            abertura_ms, espera_ms, rc,
            int(pronta), int(ruim)
        )

    emitir("CLIQUE_FIM_OK", fase, len(alvos), ruins)
    return ruins
```

A fase 0 mede o corpo do job na mesma conexão e transação do ensaio. Boot do subprocesso, `nice`, contenção externa e atualização visual estão [nao verificado]. O subprocesso real está definido em `app/folha/porta_export.py:1479-1493`.

### Script 2 — `medida_selo.py`

**Grava na sombra.** Executa o antes, a rodada real da m1 e o depois sob a mesma trava da sombra. Instrumenta a duração sem substituir a medição ou seu veredito. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:214-286`

```python
import io
import logging
import math
import runpy
import sys
import time

from contextlib import (
    ExitStack, contextmanager, redirect_stdout, redirect_stderr,
)
from datetime import date, datetime
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.conf import settings
from django.core.management import call_command
from django.db import connection
from django.utils import timezone
from freezegun import freeze_time

from colaboradores.models import Empresa
from folha import porta_export as pe
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio
from ponto.janelas import janela_anterior, janela_atual

from relatorios.management.commands.selo_leitores_no_mesmo_numero import (
    Command,
)

HOJE = date(2026, 12, 22)

sa_ext = sys.stdout


def emitir(*campos):
    print(*campos, file=sa_ext, flush=True)


def clock():
    return time.clock_gettime(time.CLOCK_MONOTONIC)


def ms(t):
    return math.ceil((clock() - t) * 1000)


def chave(emp, mes, ano):
    return emp.pk, mes, ano


def tentativa(emp, mes, ano):
    pedido = pe.estado_da_porta(emp, mes, ano)["pedido"]
    return pedido.detalhe.get("tentativa") if pedido else None


def txts():
    return list(
        ExportacaoDominio.objects.order_by("pk").values_list(
            "pk", "hash_sha256", "invalidada_em"
        )
    )


def rodar():
    assert settings.DATABASES["default"]["HOST"] == "sombra_db"

    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        assert cursor.fetchone() == ("sombra", "juliani")

    assert timezone.localdate() == HOJE

    anteriores, correntes = [], []
    empresas = list(
        Empresa.objects.filter(
            ativa=True, em_rollout=True
        ).order_by("id")
    )

    for emp in empresas:
        _, anterior = janela_anterior(HOJE, emp)
        _, corrente = janela_atual(HOJE, emp)

        entregue = competencia_entregue(
            emp.pk, anterior.month, anterior.year
        )

        emitir(
            "EMP", emp.pk,
            anterior.month, anterior.year,
            corrente.month, corrente.year,
            int(entregue)
        )

        if not entregue:
            anteriores.append(
                (emp, anterior.month, anterior.year)
            )

        correntes.append(
            (emp, corrente.month, corrente.year)
        )

    alvos = anteriores + correntes
    esperados = [chave(*a) for a in alvos]
    anteriores_ids = {chave(*a) for a in anteriores}
    originais = {chave(*a): tentativa(*a) for a in alvos}
    txt_antes = txts()

    clique = runpy.run_path(
        "/sombra/medida_clique.py"
    )["medir_clique"]

    ruim_antes = clique(anteriores, 0, emitir)

    medir_real = pe.medir
    trava_real = pe.trava_da_medicao
    seletor_real = Command._alvos

    medicoes, tempos, pegou_trava, numeros = {}, {}, {}, {}

    def selecionar(self, opcoes):
        encontrados = seletor_real(self, opcoes)
        assert [chave(*a) for a in encontrados] == esperados
        return encontrados

    def medir(emp, mes, ano):
        k = chave(emp, mes, ano)
        t = clock()
        try:
            r = medir_real(emp, mes, ano)
            numeros[k] = (
                r["universo"],
                -1 if r["falhas"] is None else r["falhas"],
            )
            return r
        finally:
            medicoes[k] = ms(t)

    @contextmanager
    def trava(emp, mes, ano, **kw):
        k = chave(emp, mes, ano)
        t = clock()
        try:
            with trava_real(emp, mes, ano, **kw) as pegou:
                pegou_trava[k] = int(pegou)
                yield pegou
        finally:
            tempos[k] = (ms(t), ms(inicio_rodada))

    saida = io.StringIO()
    rc = 0

    with (
        patch.object(Command, "_alvos", selecionar),
        patch.object(pe, "medir", medir),
        patch.object(pe, "trava_da_medicao", trava),
    ):
        inicio_rodada = clock()
        try:
            call_command(
                pe.CMD_DA_MEDICAO,
                rollout=True,
                origem="cron",
                stdout=saida,
                stderr=io.StringIO(),
            )
        except SystemExit as exc:
            rc = int(exc.code or 0)

        rodada_ms = ms(inicio_rodada)

    prontas = 0
    anterior_pronta = 0

    for emp, mes, ano in alvos:
        k = chave(emp, mes, ano)
        e = pe.estado_da_porta(emp, mes, ano)
        pedido = e["pedido"]

        pronta = (
            e["codigo"] == pe.PRONTA
            and pe.conferir(emp, mes, ano) == ""
        )

        nova = bool(
            pedido
            and pedido.detalhe.get("origem") == "cron"
            and pedido.detalhe.get("tentativa") != originais[k]
        )

        comprovada = pronta and nova and k in medicoes
        prontas += int(comprovada)
        anterior_pronta += int(
            comprovada and k in anteriores_ids
        )

        duracao, fim = tempos.get(k, (-1, -1))
        universo, falhas = numeros.get(k, (-1, -1))

        emitir(
            "ALVO", *k, int(k in anteriores_ids),
            pegou_trava.get(k, 0),
            medicoes.get(k, -1), duracao, fim,
            universo, falhas, int(pronta), int(nova)
        )

    verde = int("SELO VERDE:" in saida.getvalue()) [nao verificado]
    sem_veredito = int(
        "SELO SEM VEREDITO" in saida.getvalue()
    )

    emitir(
        "RODADA", rodada_ms, rc, verde, sem_veredito, [nao verificado]
        len(alvos), len(medicoes), prontas
    )

    ruim_depois = clique(anteriores, 1, emitir)

    txt_igual = int(txt_antes == txts())

    volta_chat = int(
        rc != 0 or not verde or sem_veredito [nao verificado]
        or len(alvos) != prontas
        or ruim_depois != 0 or not txt_igual
    )

    assert timezone.localdate() == HOJE

    emitir(
        "TOTAL", len(empresas), len(anteriores),
        len(correntes), anterior_pronta,
        ruim_antes, ruim_depois, txt_igual, volta_chat
    )


captura = io.StringIO()

try:
    with (
        ExitStack() as stack,
        redirect_stdout(captura),
        redirect_stderr(captura),
        freeze_time(
            datetime(
                2026, 12, 22, 8, 0,
                tzinfo=ZoneInfo("America/Sao_Paulo"),
            ),
            tick=True,
        ),
    ):
        loggers = [logging.getLogger()] + [
            l for l in logging.Logger.manager.loggerDict.values()
            if isinstance(l, logging.Logger)
        ]

        handlers = {h for l in loggers for h in l.handlers}

        for h in handlers:
            if isinstance(h, logging.StreamHandler) and not isinstance(
                h, logging.FileHandler
            ):
                stack.enter_context(patch.object(h, "stream", captura))

        rodar()

except (Exception, KeyboardInterrupt):
    emitir("ERRO", 1)
    raise SystemExit(1)

emitir("FIM_OK")
```

**Leitura da saída**

| Linha | Campos |
|---|---|
| `EMP` | ID, anterior, corrente, TXT anterior vigente |
| `CLIQUE` | Fase, ID, mês, ano, abertura ms, espera ms, rc, pronta, ruim |
| `ALVO` | ID, mês, ano, anterior, trava, medição ms, alvo inteiro ms, fim relativo ms, universo, falhas, pronta, tentativa nova |
| `RODADA` | Total ms, rc, verde, sem veredito, alvos, medidos, comprovados | [nao verificado]
| `TOTAL` | Empresas, anteriores elegíveis, correntes, anteriores comprovadas, ruins antes/depois, TXT preservado, volta ao chat |

A comprovação emprega o juiz real `estado_da_porta` e exige tentativa nova do cron, carimbo correspondente e `conferir` vazio. `app/folha/porta_export.py:824-837,1367-1407`

O `FIM_OK` indica conclusão da coleta. O resultado de negócio está nos campos `RODADA` e `TOTAL`, pois uma rodada compartilhada também pode retornar sem exit vermelho. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:395-407`

### Script 3 — `medida_corredor.py`

**Somente leitura.** Reutiliza o p95, a folga e o piso do medidor existente. Substitui o orçamento apenas em memória para projetar o corredor. `bin/crons_duracao.py:69-101, app/config/orcamento_cron.py:32-50`

```python
import sys
import math
import importlib.util

from datetime import date, datetime
from pathlib import Path
from zoneinfo import ZoneInfo

raiz = Path(sys.argv[1]).resolve()
amostras = [
    math.ceil(int(v) / 1000)
    for v in sys.argv[2:]
]
assert amostras and all(v > 0 for v in amostras)

spec = importlib.util.spec_from_file_location(
    "medidor", raiz / "bin/crons_duracao.py"
)
medidor = importlib.util.module_from_spec(spec)
spec.loader.exec_module(medidor)

from config import crons
from config.orcamento_cron import (
    corrente_com_prazos, duracao_s,
    _disparos_fixos, dias_da_semana,
)

dia = date(2026, 12, 22)
fuso = ZoneInfo("America/Sao_Paulo")
zero = int(datetime(2026, 12, 22, tzinfo=fuso).timestamp())

nome = "selo_leitores_no_mesmo_numero"
antigo = duracao_s(nome)
p95 = medidor.p95(amostras)
novo = max(medidor.PISO_S, round(p95 * medidor.FOLGA))

print("ORCAMENTO", len(amostras), p95, novo, math.ceil(novo / 60))

for caso, valor in (
    (0, antigo),
    (1, novo),
    (2, antigo + 21 * 60),
    (3, antigo + round(21 * 60 * medidor.FOLGA)),
):
    crons.DUR_MAX_S[nome] = valor

    for cmd, _, _, prazo, _, _ in corrente_com_prazos(
        "processar_cartorio", dia, fuso
    ):
        inicio = prazo - zero
        fim = inicio + duracao_s(cmd)

  

[truncado em 20000 de 22933 caracteres]

_6417 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
