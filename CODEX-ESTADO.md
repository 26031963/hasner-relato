# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 21:56** · publicado em **27/12/2026 21:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 21:56 · sessao a948a5bcedc6 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: vermelho | produto 62 de 62 | teste 108 | proximo: sessao resolver pendencias e medir na pista | onde: app/core/tests/test_contract_direcao_a16.py:123

Código guardado na cópia. O limite de produto foi atingido.

## Construção

| Decisão | Alteração |
|---|---|
| D1 | Emissores transferidos para `app/chamados/services/avisos_resolver.py:7`. Receptor síncrono em `app/chamados/signals.py:19`. |
| D2 | Relógio próprio da emissão e conservação do carimbo disponível. `app/ponto/portas/celula.py:406,1725,1807`. |
| D3 | Três travas anteriores aos saves. `app/chamados/models.py:2448,2619,2639`. |
| D4 | Duas consultas eliminadas por vivo. `app/chamados/services/feriado_reavaliar.py:21`, `app/chamados/signals.py:208`. |
| D5 | Reuso das autoridades de vigência, incluindo vínculo desativado sem fim. `app/chamados/services/lista_resolver_lavrada.py:433`. |
| D6 | Captura anterior em memória e consulta preservada nos demais chamadores. `app/chamados/models.py:3637,3681`, `app/chamados/services/fio.py:1257`. |
| D7–D9 | Dublês, cobranças SQL e selos ajustados. Aprovação [nao verificado]. |

## SQL

Cada aviso tem uma tripla de SAVEPOINT, INSERT e RELEASE. O selo confere também a identidade do savepoint. `app/ponto/tests/test_selo_chokepoint_escrita.py:322`.

| Cenário | Teto original | Avisos previstos | Teto mais avisos |
|---|---:|---:|---:|
| Um furo fecha | 254 | 6 | 272 |
| Três furos fecham | 318 | 8 | 342 |
| Um furo fica | 148 | 5 | 163 |
| Três furos ficam | 225 | 10 | 255 |
| Estado sem pergunta | 30 | 1 | 33 |
| Gate fecha | 62 | 1 | 65 |
| Fronteira | 10 | 1 | 13 |

Referências `app/ponto/tests/test_selo_chokepoint_escrita.py:454,487,522,557,609`. Os quatro números de batida são estimativas estáticas cuja decomposição integral permanece [nao verificado].

- **E2:** 340 − (20 × 2) = 300 consultas adicionais previstas. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:257`. [nao verificado]
- **Vinculação:** 9 − 1 = 8 consultas, com delta diferido de 2. `app/chamados/tests/test_porta_vinculos.py:81,381`. [nao verificado]
- **C20:** 2 SQL originais + 3 do aviso = delta 5 quando fecha. `app/chamados/tests/test_c20_juiz3_outbox.py:194`. [nao verificado]

## REDs e mutantes

| Prova | Mutante a plantar |
|---|---|
| Transporte síncrono | Desligar receptor, duplicar receptor ou emitir em `on_commit`. `app/chamados/tests/test_avisos_resolver_chamados.py:402`. |
| Falha da emissão | Falhar INSERT inicial e depois ambos os INSERTs. `app/chamados/tests/test_avisos_resolver.py:78,86`. |
| Vigência | Remover o ramo sem vigência declarada ou restaurar o predicado duplicado. `app/chamados/tests/test_avisos_resolver.py:381`. |
| Status obsoleto | Retirar a guarda ou permitir que ela alcance save de status. `app/chamados/tests/test_porta_vinculos.py:381`. |
| E2 | Restaurar isoladamente cada SELECT eliminado. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:257`. |
| Reuso | Consultar novamente o alcance anterior, perder o destino anterior ou antecipar o evento. `app/chamados/tests/test_e4_expand.py:391`. |
| Reversão | Retirar o evento, antecipá-lo ao UPDATE ou deslocá-lo para fora do atomic. `app/chamados/tests/test_e4_expand.py:335`. |
| SQL | Duplicar aviso, trocar identificador do RELEASE ou acrescentar SELECT. `app/ponto/tests/test_selo_chokepoint_escrita.py:322`. |
| P3 e P4 | Retirar separadamente o atomic exterior. `app/chamados/tests/test_e1_v15g_portas.py:123,200`. |
| Disputa | Retirar separadamente cada uma das três travas. `app/chamados/models.py:2448,2619,2639`. |
| Catraca do relógio | Restaurar separadamente cada leitura interior. `app/ponto/tests/test_cadastro_futuro_c5e.py:373`. |

Execução dos REDs, mutantes e vizinhos [nao verificado].

## Import tardio e carga

A inspeção AST dos 37 arquivos alterados encontrou zero imports tardios dos emissores. O transporte depende somente de `Signal`, UUID e relógio durante a carga dos modelos. O escritor é conectado no `ready` existente, após essa carga. `app/chamados/services/avisos_resolver.py:1-5`, `app/chamados/apps.py:8-10`, `app/chamados/signals.py:18-19`.

## pendencias:

1. **Bloqueio A16.** O novo serviço inerte precisa entrar na lista reconhecida pela catraca. O arquivo está fora do escopo autorizado. `app/core/tests/test_contract_direcao_a16.py:39-44,123-137`.
2. Confirmar na pista as quantidades individuais de avisos nos quatro cenários de batida e a mordida do SELECT excedente. `app/ponto/tests/test_selo_chokepoint_escrita.py:522,557`. [nao verificado]
3. Certificar REDs, mutantes, vizinhos e abrir leitura do verificador conforme o rito. [nao verificado]

**RELATO:** excedente de nove inclusões de teste sobre as 99 previstas. Produto no limite de 62 linhas. [nao verificado na pista] [nao verificado]

LEI-AKITA: origem=app/chamados/models.py:1887 (BASE), testemunha=app/chamados/services/lista_resolver_lavrada.py:371, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:53 · sessao 4e85cb5386de · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: verde | contas julgadas supervisor de posto: 0 | proximo: parada ao Ronald | onde: app/colaboradores/mixins.py:192

```text
CONTAS ATIVAS 745 DA EQUIPE 27
JULGADAS SUPERVISOR DE POSTO 0 DA EQUIPE 0
SUPERVISOR COM editar_escalas 0 COM ver_escalas 0
SUPERVISOR QUE AGE NO DEPARTAMENTO DO CHAMADO 0
SUPERVISOR COM add/change_tipoescala NO ADMIN 0
EQUIPE SEM SUPERUSER COM add/change_tipoescala 0
CADASTRO COM PERFIL supervisor_posto 0
VINCULOS POSTO-SUPERVISOR 37
EXISTE rbac_ver_escala False
PROVA DO FILTRO: perfis das contas da equipe ['admin_ti', 'dp', 'dp_rh', 'supervisao']
```

- **Quem pode atribuir:** superusuário ativo ou conta com `rbac_gerir_usuarios`, concedida por padrão aos setores DP e TI. `app/colaboradores/mixins.py:315–325,357–367`
- **Tela:** Gestão de Usuários, em `/colaboradores/usuarios/`. `app/colaboradores/urls.py:56–57`, `app/templates/colaboradores/gestao_usuarios.html:33–38`
- **Efeito:** grava `supervisor_posto` e concede `is_staff`, sem conceder permissões de escala. `app/core/credenciais.py:126–147`
- Setores administrativos têm precedência sobre o perfil pessoal. `app/colaboradores/mixins.py:159–168`

Quantidade de contas autorizadas a atribuir o perfil e execução independente da sonda [nao verificado]. Utilizada a saída raspada fornecida.

## 27/12 21:52 · sessao 89e1f792eb1a · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: vermelho | saída da sonda sem contagem [nao verificado] | proximo: obter saída completa da sonda | onde: bin/sonda_leitura.sh:221–240

```text
sonda_leitura: sonda.py [92e7f7338c44e5e6] no cpuset 4-7, lendo saas_hasner como leitor (LEITURA)
```

- **Quem pode atribuir:** superusuários e contas ativas com `rbac_gerir_usuarios`, semeada por padrão nos setores DP e TI. `app/colaboradores/mixins.py:320–325,357–367`
- **Tela:** Gestão de Usuários, `/colaboradores/usuarios/`, seletor Perfil → Supervisor de Posto → OK. `app/colaboradores/urls.py:56–57`, `app/templates/colaboradores/gestao_usuarios.html:33–41`
- **Permissões de escala:** nenhuma concedida automaticamente. A alteração grava o perfil e ativa `is_staff`. `app/core/credenciais.py:126–147`
- **Perfil efetivo:** superusuário e competência de setor ativo têm precedência sobre o perfil pessoal. `app/colaboradores/mixins.py:145–172`
- **Quantidade atual em produção e eventual erro da sonda:** [nao verificado].

## 27/12 21:51 · sessao 35727d981192 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/chamados/views_cobrar.py:421-424

```python
def main():
    import logging
    import signal
    from collections import defaultdict
    from datetime import date, timedelta
    from unittest.mock import patch

    from django.db import connection, transaction
    from django.db.models import Q
    from django.utils import timezone

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    janelas = {60: agora - timedelta(days=60),
               90: agora - timedelta(days=90)}

    from colaboradores.models import Empresa
    from colaboradores.services.desligamento import esta_desligado
    from core.models import LogAuditoria
    from chamados.models import (
        ChamadoColaborador, DecisaoPergunta, DisputaSupervisao,
        FollowupChamado, PerguntaDisputa, RegularizacaoExterna,
    )
    from chamados.catalogo.motor import VIVOS
    from chamados.catalogo.modulos import (
        MOTIVOS, MOTIVOS_APOSENTADOS, CALADOS_POR_ISENCAO,
    )
    from chamados.juizes import (
        dias_do_fato, _dia_de_turno_da_pergunta,
        perguntas_vivas_em_lote, perguntas_corrigiveis,
        pergunta_respondida, q_respondida_com_texto,
        q_nao_respondida, tranca_da_consulta,
        motivo_implausivel_validacao,
    )
    from chamados.services.validacao import (
        fila_validar_classificada, LOTE_A,
    )
    from chamados.services.fio import (
        disputas_do_chamado_em_lote,
        disputa_fechada_da_reabertura_admin,
        data_do_fato_de,
    )
    from chamados.services.disputa_emissao import motivo_fora_da_fabrica
    from chamados.services.materializacao import perguntas_prontas_da_disputa
    from chamados.services.declaracao_texto import propostas_do_chamado
    from chamados.services.verbos import particionar_verbos
    from chamados.services.cobranca_folha import (
        dia_do_chamado, muda_a_folha,
    )
    from folha.services.competencia_paga import competencias_ja_pagas
    from ponto.janelas import janela_atual

    motivos = set(dict(DisputaSupervisao.MOTIVOS_CHOICES))
    modulos = set(MOTIVOS) | set(MOTIVOS_APOSENTADOS)
    causas_externas = set(dict(RegularizacaoExterna.MOTIVO_CATEGORIA_CHOICES))
    empresas = {}
    secao = 'INICIO'

    def causa_pergunta(p):
        return p.motivo if p.motivo in motivos else 'outro_motivo'

    def causa_chamado(m):
        return m if m in modulos else 'outro_modulo'

    def competencia(emp, dia):
        if emp not in empresas or dia is None:
            return 'indeterminada'
        fim = janela_atual(dia, empresas[emp])[1]
        return '%04d-%02d' % (fim.year, fim.month)

    def acumulador():
        return defaultdict(lambda: [set() for _ in range(8)])

    def contar(t, periodo, ato, causa, ref, pessoa=None, dia=None,
               emp=None, incompleta=False, excluida=False,
               autor=None, materializada=False):
        comp = competencia(emp, dia)
        incompleta = incompleta or pessoa is None or comp == 'indeterminada'

        for chave in (
            (periodo, ato, causa, comp),
            (periodo, ato, 'TOTAL', 'TOTAL'),
        ):
            atos, pessoas, dias, pares, faltas, exclusoes, autores, mats = t[chave]
            atos.add(ref)
            if pessoa is not None:
                pessoas.add(pessoa)
            if dia is not None:
                dias.add(dia)
                if pessoa is not None:
                    pares.add((pessoa, dia))
            if incompleta:
                faltas.add(ref)
            if excluida:
                exclusoes.add(ref)
            if autor is not None:
                autores.add(autor)
            if materializada:
                mats.add(ref)

    def contar_pergunta(t, ato, ref, p, causa=None, excluida=False):
        contar(
            t, 'atual', ato, causa or causa_pergunta(p), ref,
            p.disputa.colaborador_id, _dia_de_turno_da_pergunta(p),
            p.disputa.colaborador.empresa_id, excluida=excluida,
        )

    def imprimir(t):
        linhas = [
            '== ' + secao,
            'periodo|ato|causa|competencia|atos|pessoas|dias|pares|'
            'refs_incompletas|exclusoes|autores|materializacoes',
        ]
        for chave, grupos in sorted(t.items()):
            linhas.append('|'.join(
                list(chave) + [str(len(grupo)) for grupo in grupos]
            ))
        if not t:
            linhas.append('TOTAL|0|0|0|0|0|0|0|0')
        print('\n'.join(linhas), flush=True)

    def periodos(instante):
        return [str(n) + 'd' for n, inicio in janelas.items()
                if inicio <= instante <= agora]

    def data_iso(valor):
        try:
            return date.fromisoformat(valor) if isinstance(valor, str) else None
        except ValueError:
            return None

    def perguntas_com_relacoes(qs):
        return qs.select_related(
            'disputa__colaborador__empresa',
            'disputa__chamado__celula',
            'chamado_destino__celula',
            'celula',
        ).prefetch_related('decisoes')

    class LimiteDaSonda(BaseException):
        pass

    def limite(signum, frame):
        raise LimiteDaSonda()

    # Limite de tempo e supressao de avisos com identificadores.
    # Apenas configuracao em memoria deste processo.
    log_anterior = logging.root.manager.disable
    sinal_anterior = signal.signal(signal.SIGALRM, limite)
    logging.disable(logging.CRITICAL)
    signal.setitimer(signal.ITIMER_REAL, 58)

    try:
        with patch.object(timezone, 'now', return_value=agora):
            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        'SET TRANSACTION ISOLATION LEVEL '
                        'REPEATABLE READ, READ ONLY'
                    )
                    cursor.execute("SET LOCAL statement_timeout = '55s'")

                empresas = Empresa.objects.in_bulk()

                # 1. Notas de cobranca. Dia do envio.
                # views_cobrar.py:63,137-155
                secao = 'COBRANCA HISTORICA'
                t = acumulador()

                prefixes = {
                    'cobrar_todos_notas':
                        '[COBRANCA] Push de cobranca (em massa) enviado por ', [nao verificado]
                    'cobrar_um_notas':
                        '[COBRANCA] Push de cobranca enviado por ', [nao verificado]
                }

                for ato, prefixo in prefixes.items():
                    notas = FollowupChamado.objects.filter(
                        criado_em__range=(janelas[90], agora),
                        autor_tipo='dp_rh',
                        conteudo__startswith=prefixo,
                    ).order_by().values_list(
                        'pk', 'chamado__colaborador_id',
                        'chamado__colaborador__empresa_id',
                        'chamado__modulo_origem',
                        'criado_em', 'autor_user_id',
                    )
                    for ref, pessoa, emp, modulo, quando, autor in notas:
                        for periodo in periodos(quando):
                            contar(
                                t, periodo, ato, causa_chamado(modulo),
                                ref, pessoa, timezone.localdate(quando), emp,
                                incompleta=autor is None, autor=autor,
                            )
                imprimir(t)

                # 2. Lotes externos criados nos periodos.
                # models.py:5472-5534
                secao = 'REGULARIZACAO EXTERNA HISTORICA'
                t = acumulador()

                linhas = RegularizacaoExterna.objects.filter(
                    criada_em__range=(janelas[90], agora),
                ).order_by().values_list(
                    'pk', 'colaborador_id', 'colaborador__empresa_id',
                    'criada_por_id', 'motivo_categoria', 'criada_em',
                    'materializada_em', 'itens__data',
                )

                for ref, pessoa, emp, autor, causa, quando, mat, dia in linhas:
                    causa = causa if causa in causas_externas else 'sem_causa_tipificada'
                    for periodo in periodos(quando):
                        contar(
                            t, periodo, 'regularizar_batidas', causa,
                            ref, pessoa, dia, emp,
                            incompleta=autor is None, autor=autor,
                            materializada=bool(mat and mat <= agora),
                        )
                imprimir(t)

                # 3. Auditoria humana.
                secao = 'ATOS HUMANOS HISTORICOS'
                t = acumulador()

                acoes = {
                    ('validou_lote_tela', 'PerguntaDisputa'):
                        'validar_lote_clique',
                    ('val_perg_disp', 'PerguntaDisputa'):
                        'validacao_individual_trilha',
                    ('recobrar_questionario', 'DisputaSupervisao'):
                        'reenviar_questionario',
                    ('reabrir_disputa', 'DisputaSupervisao'):
                        'reabrir_supervisao',
                    ('reabrir_disputa_admin', 'DisputaSupervisao'):
                        'reabrir_TI',
                    ('regularizar_disputa_granular', 'DisputaSupervisao'):
                        'regularizar_disputa',
                    ('iniciar_disputa_orfaos', 'DisputaSupervisao'):
                        'perguntar_orfaos',
                    ('pedir_conf_ancora', 'ChamadoColaborador'):
                        'perguntar_ancora',
                    ('conferir_data', 'PerguntaDisputa'):
                        'conferir_data',
                    ('encerrar_disputa_admin', 'DisputaSupervisao'):
                        'encerrar_disputa_TI',
                    ('pergunta_encerrada_pelo_admin', 'PerguntaDisputa'):
                        'encerramento_item_TI_trilha',
                }

                logs = list(LogAuditoria.objects.filter(
                    usuario__isnull=False,
                    criado_em__range=(janelas[90], agora),
                    acao__in={acao for acao, modelo in acoes},
                ).order_by().values_list(
                    'pk', 'acao', 'modelo', 'objeto_id',
                    'criado_em', 'usuario_id', 'valor_depois',
                ))

                logs = [l for l in logs if (l[1], l[2]) in acoes]

                ids_p = {l[3] for l in logs
                         if l[2] == 'PerguntaDisputa' and l[3]}
                ids_d = {l[3] for l in logs
                         if l[2] == 'DisputaSupervisao' and l[3]}
                ids_c = {l[3] for l in logs
                         if l[2] == 'ChamadoColaborador' and l[3]}

                pd_hist = {}
                por_disputa = defaultdict(list)

                for p in PerguntaDisputa.objects.filter(
                    Q(pk__in=ids_p) | Q(disputa_id__in=ids_d)
                ).select_related('disputa__colaborador'):
                    pd_hist[p.pk] = p
                    por_disputa[p.disputa_id].append(p)

                ds_hist = DisputaSupervisao.objects.select_related(
                    'colaborador'
                ).in_bulk(ids_d)

                ch_hist = ChamadoColaborador.objects.select_related(
                    'colaborador', 'celula'
                ).in_bulk(ids_c)

                dias_hist = dias_do_fato(ch_hist.values())

                for ref, acao, modelo, objeto, quando, autor, depois in logs:
                    ato = acoes[(acao, modelo)]
                    depois = depois if isinstance(depois, dict) else {}

                    for periodo in periodos(quando):
                        if acao == 'validou_lote_tela':
                            contar(
                                t, periodo, ato, 'lote_sem_refs_individuais',
                                ref, incompleta=True, autor=autor,
                            )
                            continue

                        if modelo == 'PerguntaDisputa':
                            p = pd_hist.get(objeto)
                            if p is None:
                                contar(t, periodo, ato, 'referencia_ausente',
                                       ref, incompleta=True, autor=autor)
                                continue

                            dia = (
                                data_iso(depois.get('data_evento'))
                                if acao == 'conferir_data'
                                else _dia_de_turno_da_pergunta(p)
                            )
                            contar(
                                t, periodo, ato, causa_pergunta(p), ref,
                                p.disputa.colaborador_id, dia,
                                p.disputa.colaborador.empresa_id,
                                incompleta=acao != 'conferir_data',
                                autor=autor,
                            )

                        elif modelo == 'ChamadoColaborador':
                            ch = ch_hist.get(objeto)
                            if ch is None:
                                contar(t, periodo, ato, 'referencia_ausente',
                                       ref, incompleta=True, autor=autor)
                                continue

                            contar(
                                t, periodo, ato, causa_chamado(ch.modulo_origem),
                                ref, ch.colaborador_id, dias_hist[ch.pk],
                                ch.colaborador.empresa_id,
                                incompleta=True, autor=autor,
                            )

                        else:
                            d = ds_hist.get(objeto)
                            if d is None:
                                contar(t, periodo, ato, 'referencia_ausente',
                                       ref, incompleta=True, autor=autor)
                                continue

                            ps = por_disputa[d.pk]
                            if acao == 'encerrar_disputa_admin':
                                ids = depois.get('perguntas_encerradas')
                                if isinstance(ids, list):
                                    ps = [p for p in ps if p.pk in ids]
                                else:
                                    ps = []

                            if not ps:
                                contar(
                                    t, periodo, ato, 'sem_perguntas_referidas',
                                    ref, d.colaborador_id,
                                    emp=d.colaborador.empresa_id,
                                    incompleta=True, autor=autor,
                                )

                            for p in ps:
                                contar(
                                    t, periodo, ato,
                                    'ref_atual/' + causa_pergunta(p), ref,
                                    d.colaborador_id,
                                    _dia_de_turno_da_pergunta(p),
                                    d.colaborador.empresa_id,
                                    incompleta=True, autor=autor,
                                )
                imprimir(t)

                # Universo atual: chamados vivos, sem filtro de operador.
                qs = ChamadoColaborador.objects.filter(status_local__in=VIVOS)
                chamados = list(qs.select_related(
                    'colaborador__empresa', 'celula',
                ).order_by('criado_em', 'pk'))
                ids_ch = {ch.pk for ch in chamados}

                # 4. Cobrar todos: universo global antes da guarda de area.
                # views_cobrar.py:69-131
                secao = 'COBRAR TODOS ATUAL'
                t = acumulador()

                mapa_verbos = particionar_verbos(qs, agora=agora)['mapa']
                cobrar = [ch for ch in chamados
                          if mapa_verbos.get(ch.pk) == 'cobrar']

                datas = {ch.pk: dia_do_chamado(ch) for ch in cobrar}
                triplas = set()
                for ch in cobrar:
                    dia = datas[ch.pk]
                    emp = ch.colaborador.empresa_id
                    if dia is not None:
                        fim = janela_atual(dia, empresas.get(emp))[1]
                        triplas.add((emp, fim.month, fim.year))

                pagamentos = competencias_ja_pagas(triplas, fontes=True)
                por_pessoa = {}

                for ch in cobrar:
                    dia = datas[ch.pk]
                    emp = ch.colaborador.empresa_id
                    recusas = {}

                    if not muda_a_folha(ch, contador=recusas, cache=pagamentos):
                        causa = next(
                            (c for c in ('exportada', 'paga_fora', 'sem_data')
                             if recusas.get(c)), 'recusa'
                        )
                        contar(
                            t, 'atual', 'cobrar_todos_exclusoes',
                            causa + '/' + causa_chamado(ch.modulo_origem),
                            ch.pk, ch.colaborador_id, dia, emp, excluida=True,
                        )
                        continue

                    por_pessoa.setdefault(ch.colaborador_id, ch)

                ja_cobrados = set(FollowupChamado.objects.filter(
                    chamado__colaborador_id__in=por_pessoa,
                    criado_em__date=hoje,
                    conteudo__startswith='[COBRANCA]',
                ).order_by().values_list('chamado__colaborador_id', flat=True))

                for pessoa, ch in por_pessoa.items():
                    causa = (
                        'ja_cobrado' if pessoa in ja_cobrados else
                        'sem_app' if not ch.colaborador.fcm_token else
                        'a_enviar'
                    )
                    contar(
                        t, 'atual', 'cobrar_todos_previa',
                        causa + '/' + causa_chamado(ch.modulo_origem),
                        pessoa, pessoa, datas[ch.pk],
                        ch.colaborador.empresa_id,
                        excluida=causa != 'a_enviar',
                    )
                imprimir(t)

                # 5. Divergencia efetiva de datas.
                secao = 'CONFERIR DATA ATUAL'
                t = acumulador()

                candidatas = perguntas_com_relacoes(
                    PerguntaDisputa.objects.filter(
                        Q(chamado_destino_id__in=ids_ch) |
                        Q(disputa__chamado_id__in=ids_ch),
                        data_conferida_em__isnull=True,
                    )
                )

                for p in candidatas:
                    if p.encerrada_no_desligamento():
                        continue
                    ev, diverge, turno = data_do_fato_de(p)
                    if diverge:
                        contar(
                            t, 'atual', 'conferir_data', causa_pergunta(p),
                            p.pk, p.disputa.colaborador_id, ev,
                            p.disputa.colaborador.empresa_id,
                        )
                imprimir(t)

                # 6. C6 em lote, reutilizado pelos atos subsequentes.
                secao = 'DISPUTAS ATUAIS'
                t = acumulador()

                eleicao = disputas_do_chamado_em_lote(ids_ch)
                eleitas = {
                    ch.pk: eleicao[ch.pk] for ch in chamados
                    if ch.pk in eleicao
                    and eleicao[ch.pk].colaborador_id == ch.colaborador_id
                }
                disputas = {d.pk: d for d in eleitas.values()}

                qs_vivas = PerguntaDisputa.objects.filter(
                    PerguntaDisputa.q_vivas()
                )
                vivas = perguntas

[truncado em 20000 de 33245 caracteres]

## 27/12 21:51 · sessao 0e1c8e57f332 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | commit 40f45fbd2cfdbd963d7042f8b29b159d863112cc | proximo: corrigir passo 3, volta 2 | onde: app/api/views.py:1182

**Bloqueio — B-R2**

O GET constrói `Response`, grava os carimbos e retorna para o DRF renderizar a resposta. Se essa renderização falhar, as mensagens estarão carimbadas sem entrega. O teste existente injeta falha somente no construtor de `Response`. A garantia de entrega obrigatória permanece incompleta. (app/api/views.py:1178-1184; app/chamados/tests/test_chamado_interno_fatia2.py:230-236; CLAUDE.md:167-171)

RED que falharia: pela mesma porta GET, provocar falha em `JSONRenderer.render` e conferir que M1 permanece com carimbo nulo. Execução e ocorrência em produção [nao verificado].

**Demais verificações**

1. **Dois bloqueios anteriores fechados na origem.** O titular gestor recebe e carimba suas mensagens nas duas rotas. A abertura escolhe o detalhe pelo ticket efetivamente vinculado, inclusive quando coincide com outro PK local. Ambas as gavetas usam essa escolha. (app/chamados/views.py:220,248-305,583-587; app/chamados/utils.py:4-7)

2. **Fotografia do GET.** A carga prévia dos followups delimita os IDs carimbados. Chegada concorrente posterior à carga e chamado ausente da janela permanecem não lidos. `novo` e `nao_lidos` conservam o estado anterior ao carimbo. (app/api/views.py:1009-1010,1117-1131,1182-1184)

3. **Portas unitária e lote.** Ambas exigem POST, restringem titularidade, IDs e autoria DP/RH. Internos ficam excluídos e carimbos antigos são preservados. A chave legada `ids` produz zero escritas, inclusive na coincidência de PKs. (app/chamados/views.py:1242-1268; app/chamados/services/janela_colab.py:49-53; app/chamados/services/nota.py:132-139)

4. **Compatibilidade.** A estrutura JSON nativa foi conservada. A página antiga perde temporariamente a confirmação pela chave legada até recarregar. Comportamento efetivo dos binários instalados [nao verificado]. (app/api/views.py:1125-1184; app/chamados/views.py:1242-1268)

5. **Tela.** Abre a aba antes de coletar seus IDs. As caixas ficam disponíveis para nova tentativa após falha HTTP, transporte, JSON ou recusa. Mensagens da aba fechada ficam fora do POST. Visualização física de cada mensagem [nao verificado]. (app/templates/chamados/meu_atendimento.html:156-191; app/templates/chamados/partials/_card_atendimento.html:61-66)

6. **Sigilo.** Lista, gaveta, GET nativo, contador e push continuam respeitando o universo autorizado. Poderes administrativos permanecem disponíveis. (app/chamados/services/janela_colab.py:49-76; app/chamados/views_arquivar.py:207; app/chamados/services/pergunta_no_app.py:146; app/chamados/services/acoes_chamado.py:362; app/chamados/views.py:260,399)

**REDs e escopo**

Por inspeção, as quedas na base correspondem aos defeitos pedidos: gestor, rota GLPI, carimbo global, GET unitário, chave legada e deduplicação por chamado. (app/chamados/tests/test_chamado_interno_colab.py:282,405,448; app/chamados/tests/test_abrir_chamado_caracterizacao.py:118; app/chamados/tests/test_chamado_interno_fatia2.py:162-250; app/core/tests/test_tela_do_colab_navegador_chromium.py:266)

A fila anterior da gaveta administrativa foi resolvida. A alteração em folha limita-se à fixture do serializador. (app/templates/chamados/partials/_busca_arquivados.html:42-44; app/folha/tests/test_os6_botao_do_dia_c6.py:313-326)

Execução independente dos 22 defeitos e identidade Git da cópia [nao verificado].

## 27/12 21:51 · sessao 7ea3726d7ff7 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar o encerramento e conferir o quadro | onde: app/docs/BACKLOG.md:3029
ITENS: (1) verde | (2) verde | (3) verde | (4) verde — x_1_aval.txt:5-9 [nao verificado]

**DIVERGENCIA**
- Nenhuma regra viva contrariada pelos quatro itens.

**OBSERVACAO**
- Item (1): encerramento autorizado após o segundo bloqueio. Registrar como ENCERRADA SEM POUSO respeita o INSTRUMENTO-SO-COM-EFEITO-0312-1515. app/docs/CORTES.md:2253; .claude/skills/raias-e-pouso/SKILL.md:68-72.
- Item (2): permanecem os 7 dias, 20 voltas e a saída por reprovação. A semana perde expressamente o papel de portão do orquestrador. app/docs/CORTES.md:2252; x_1_aval.txt:6-9.
- Item (3): registro de desenho futuro autorizado, sem abertura de construtor. O contrato de instrumento será exigível se houver retomada. .claude/skills/fila-e-dossie/SKILL.md:36.
- Item (4): as seis etapas, a atualização pela sessão, as provas e a contagem pelo painel são compatíveis com o corte vigente. app/docs/CORTES.md:2915-2921.
- O1. **DIAL-CODEX-2-1812-1805** fica com condição pendurada: voltar a quatro vagas somente após o orquestrador no ar e novo corte Ronald. Permanecem duas vagas até nova decisão. app/docs/CORTES.md:957; bin/codex_vagas.conf:1.
- O2. **ESTOQUE-PARADO-1812-1700**, itens (1) e (3): ficam pendurados o destino dos saldos na etapa 3 e a condição temporal do cron. O novo aval determina a permanência do cron. app/docs/CORTES.md:954; x_1_aval.txt:11.
- O3. As demais referências estão absorvidas ou cumpridas: a medida do ESMERIL-REGISTRO-FECHA-2612-1500 item (8) foi guardada, e a precedência do Haiku era condicional à construção. app/docs/RELATO.md:24489; app/docs/CORTES.md:2319.
- O4. BACKLOG: somente ESMERIL-DA-FABRICA e ACORDA-FATIA2-0612 mencionam literalmente os portões pesquisados. Ambas estão contempladas pelo aval. Nenhuma outra obra fica presa por esses termos. app/docs/BACKLOG.md:2438,3029.
- O5. O item (3) tem 510 caracteres, excluída a numeração. Cabe inteiro na coluna **obra**, reservando a coluna **portao** para o estado de até 300 caracteres. app/docs/BACKLOG.md:1378; app/docs/LEIS.md:137; bin/backlog_estado.py:51-58.
- Estado sugerido: `SEMANA EM CURSO (7 dias/20 voltas); registro no ar em 35f123573; orquestrador encerrado sem pouso em 27/12, guardado em 6beac8929; desenho futuro registrado na coluna obra.` Assim se preserva a atividade da semana. bin/hook_stop_fila1.py:176-188.
- Publicação documental no próximo marco conforme L-106. app/docs/LEIS.md:134.

**NAO VERIFICADO**
- Parada efetivamente respondida, ausência de lançadores/jobs armados, existência efetiva da ref guardada e apresentação do quadro no painel. São conferências da sessão executora [nao verificado].

## 27/12 21:49 · sessao 5166721dab05 · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: achado | produto 0 | testes 59 | proximo: construir o conserto sobre o bloco 4 | onde: app/ponto/tests/test_resolver_passa_na_frente.py:173

São cinco causas para as 59 quedas informadas. A execução depois dos consertos permanece [nao verificado].

## 1. Os quatro vermelhos de x_1

**RED 19 — `test_corrigir_hora_avisa_a_pergunta_confirmada` — TESTE** [nao verificado]

- O `setUp` já cria uma pergunta para `self.ana`, DIA e motivo `saida_sem_entrada`. O teste cria outra com a mesma identidade. `app/chamados/tests/test_resolver_decide.py:261–265,297–301`
- O auxiliar sempre executa `objects.create`. O modelo deriva a identidade do colaborador e do marco. A restrição `pergunta_unica_por_marco` independe do chamado e da disputa. `app/chamados/tests/test_resolver.py:73–78`, `app/chamados/models.py:4351–4354,4385–4407,4443–4447`
- O menor conserto é trocar `self.ana` por `self.bia` na criação do segundo chamado. Conserva-se a correção real do horário e a verificação do aviso. `app/chamados/tests/test_resolver_decide.py:298–306`

**RED 17 — `test_validacao_avisa_na_transacao_real` — TESTE** [nao verificado]

- A fixture cria a pergunta com `respondida_em=hora(8)`, que possui fuso UTC−03. Calcula `resposta_vista` sobre essa mesma instância. `app/chamados/tests/test_resolver.py:30–31,76–78`, `app/chamados/tests/test_avisos_resolver.py:112–125`
- A leitura composta conserva o instante da projeção, e o hash inclui literalmente `str(tela.respondida_em)`. Assim, `08:00:00-03:00` e `11:00:00+00:00` representam o mesmo instante, mas produzem entradas diferentes para o hash. `app/chamados/models.py:4974–5002,5031–5064,5157–5171`, `app/chamados/services/acoes_chamado.py:40–44`, `app/config/settings/base.py:94–96`
- A Resolver chama o fio com `estado_primeiro=True`. Sob a trava, o fio relê a pergunta e compara o hash. A guarda de `fio.py:1009` devolve `erro`, com a mensagem **“A resposta mudou. Abra a gaveta de novo.”**, antes de chamar `acao_validar_pergunta`. `app/chamados/views_resolver.py:429–437`, `app/chamados/services/fio.py:1004–1011`
- A causa demonstrada pela leitura é a guarda da resposta vista. A mensagem efetivamente retornada naquela execução está [nao verificado].
- A validação de horário implausível admite confirmação acompanhada de motivo. Há um teste irmão com os mesmos horários, que exige sucesso, materialização e aviso após informar o motivo. `app/chamados/services/validacao.py:805–819`, `app/chamados/tests/test_resolver_decide.py:569–592`
- Conserto mínimo: `p.refresh_from_db()` antes de calcular `resposta_vista`, seguindo a releitura já praticada pelo auxiliar dos demais testes. `app/chamados/tests/test_avisos_resolver.py:112–125`, `app/chamados/tests/test_resolver_decide.py:44–48`

**RED 31 — `test_flip_retratar_e_desfazer_com_identidades_distintas` — TESTE** [nao verificado]

- O `TransactionTestCase` prepara sua cena a cada `setUp`, porém depende de um motivo cadastrado pela migration. A consulta `.get(nome='Espuria / engano')` cai antes do primeiro POST. `app/chamados/tests/test_avisos_resolver.py:30–43,204–220`, `app/ponto/migrations/0066_semente_motivos_retratacao.py:10–22`
- A porta exige um motivo existente e ativo. A causa temporal da ausência da semente está [nao verificado]. `app/ponto/services/retratar_humano.py:175–180`
- Conserto mínimo: criar um motivo próprio e ativo na fixture, substituindo o `.get()`. Preservar as verificações do fato e de todas as identidades distintas. `app/chamados/tests/test_avisos_resolver.py:208–220`

**RED 36 — `test_RED_aviso_precisa_de_fato_e_do_dono_na_foto` — TESTE** [nao verificado]

- O double coloca `disputa=d` entre os campos concretos da pergunta. Cada fotografia recria `d._meta`, incluindo novas funções lambda. Isso produz uma diferença artificial em `perguntas:30`, mesmo quando `evento=False`. `app/chamados/tests/test_e4b_c4v7_memoria.py:457–465`
- A fotografia real lê os `attname` dos campos concretos. Para essa FK, o campo é `disputa_id`. A comparação do delta usa os valores fotografados. `app/chamados/models.py:3022–3026`, `app/chamados/services/foto_e4b.py:126–132,283–288`
- O aviso sem referência específica procura fatos no delta. Encontra a pergunta artificialmente alterada, herda seu alcance e passa pela cerca. `app/chamados/services/foto_e4b.py:155–198,308–309`
- Portanto, essa queda não demonstra furo na cerca do produto. O próprio teste já registra o problema dos objetos nos campos do double. `app/chamados/tests/test_e4b_c4v7_memoria.py:546`
- Conserto mínimo: retirar `disputa=d` dos argumentos de `objeto(...)` e atribuir `p.disputa = d` depois. Exigir também o conjunto exato de chaves do delta: aviso e, somente quando solicitado, evento. `app/chamados/tests/test_e4b_c4v7_memoria.py:464–465,502–510`

## 2. Os 55 vermelhos de x_2

Os 43 testes de `ResolverHoraTest` e os 12 de `SaidaNoturnaC48Test` chegam à mesma carga integral de `validacao.py`. O primeiro import novo encontra um `chamados.models` sintético sem `AvisoResolver`. `app/ponto/tests/test_resolver_f1a.py:62–66,186`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:16–20`, `app/chamados/services/validacao.py:51`

Existe uma segunda dependência dessa carga. A linha seguinte importa o produtor de avisos, cujo módulo integral requer `connection` e `CasoResolverLavrado`, ausentes do ambiente sintético compartilhado. A queda nessa segunda dependência ainda está [nao verificado]. `app/chamados/services/validacao.py:52`, `app/chamados/services/lista_resolver_lavrada.py:16–23`, `app/ponto/tests/test_resolver_passa_na_frente.py:168–182`

### Inventário dos carregadores integrais

| Consumidor | Carregamento |
|---|---|
| `test_resolver_f1a.py` | `app/ponto/tests/test_resolver_f1a.py:63–66,186` |
| `test_saida_noturna_c48_sem_banco.py` | `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:17–20` |
| `test_resolver_f1a_grade.py` | `app/ponto/tests/test_resolver_f1a_grade.py:113–117` |
| `test_fio_k6_sem_banco.py` | `app/chamados/tests/test_fio_k6_sem_banco.py:14–20` |

Todos convergem para `_carregar` e o mapa de módulos sintéticos de `MatrizResolverTest`. O conserto compartilhado fica em **um único arquivo**. `app/ponto/tests/test_resolver_passa_na_frente.py:108–117,168–182,222`

### Outros módulos com os imports

- `app/chamados/services/resolver_he.py:12–15`
- `app/chamados/services/limbo_folgas.py:14–16`
- `app/chamados/signals.py:15–16,410`
- `app/chamados/views.py:22,29`

Na busca da cópia, somente a carga integral de `validacao.py` foi encontrada executando esses imports com `chamados.models` falso. A confirmação experimental da completude permanece [nao verificado].

### Extratores de declarações também examinados

Esses carregadores compilam funções selecionadas, dispensando os imports de topo. `app/chamados/tests/e4_apoio.py:8–19,52–75`

| Fonte | Extratores encontrados |
|---|---|
| `validacao.py` | `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:97–108,177–178`, `app/chamados/tests/test_e4_expand.py:153–180`, `app/chamados/tests/test_fila_validar_lote.py:28,187–200`, `app/chamados/tests/test_bug_par_sem_banco.py:139–147`, `app/chamados/tests/test_bug_par_c2_sem_banco.py:93–109`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:59–60` |
| `signals.py` | `app/chamados/tests/test_e4b_c4v7_memoria.py:112–117`, `app/chamados/tests/test_e4b_c6_memoria.py:280–284`, `app/chamados/tests/test_e4_backfill_porta_c3.py:563–565`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1781–1790`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:558–576` |
| `views.py` | `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:346,365`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:150–151`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:248–253`, `app/folha/tests/test_os6_botao_do_dia_c2.py:78,115–117` |

O extrator C48 de `detalhe_chamado_local` executa `corrigir_resposta`, fora do novo ramo de atos de escala. `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:208,248–253`, `app/chamados/views.py:459–484,562–575`

O conserto compartilhado deve acrescentar ao mapa `AvisoResolver.TipoAto.DECIDIR_PERGUNTA=12` e o módulo sintético `chamados.services.lista_resolver_lavrada`, com `requisicao_resolver` retornando `None` e emissor que acuse eventual chamada indevida. São ensaios isolados da porta de negócio. `app/ponto/tests/test_resolver_passa_na_frente.py:173–182`, `app/chamados/models.py:5715`, `app/chamados/services/lista_resolver_lavrada.py:291–318`, `app/chamados/services/validacao.py:1092–1094`

## 3. PEDIDO DE CONSTRUÇÃO

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA-F4 — conserto dos vermelhos do bloco 2, após o bloco 4.

APETITE: 1 passada. Teto de 0 linhas de produto e 20 linhas de teste que entram. Contagem efetiva [nao verificado]. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: Decisão real confirma o fato e emite seu aviso na transação correspondente. As fixtures e os carregadores devem permitir que as provas existentes alcancem esse caminho. `app/chamados/views_resolver.py:429–437`, `app/chamados/signals.py:423–438`

ARQUIVOS:

- `app/chamados/tests/test_resolver_decide.py`
- `app/chamados/tests/test_avisos_resolver.py`
- `app/chamados/tests/test_e4b_c4v7_memoria.py`
- `app/ponto/tests/test_resolver_passa_na_frente.py`

leitores:

- `app/chamados/services/fio.py:1004–1011` — guarda da resposta vista.
- `app/chamados/services/foto_e4b.py:126–198` — delta e cerca.
- `app/ponto/tests/test_resolver_f1a.py:186` — consumidor da carga compartilhada.

escritores:

- `app/chamados/models.py:4351–4354,4443–4447` — identidade da pergunta.
- `app/chamados/services/validacao.py:168–183` — carimbo real.
- `app/chamados/signals.py:423–438` — aviso síncrono.
- `app/chamados/services/lista_resolver_lavrada.py:307–336` — emissão e identidade do aviso.

decisoes:

- D1. Usar outra pessoa na segunda fixture do RED 19, preservando tipo, marco, horário e asserções. `app/chamados/tests/test_resolver_decide.py:298–306`
- D2. Reler a pergunta gravada antes de produzir o hash do RED 17. `app/chamados/tests/test_avisos_resolver.py:112–129`
- D3. Cadastrar motivo próprio ativo para a matriz do RED 31, conservando a ampliação feita pelo bloco 4. `app/chamados/tests/test_avisos_resolver.py:204–220`
- D4. Corrigir a FK sintética e exigir delta exato nos três subcasos do RED 36. Conservar também a prova de rollback acrescentada pelo bloco 4. `app/chamados/tests/test_e4b_c4v7_memoria.py:457–465,502–510`
- D5. Completar as duas dependências no mapa compartilhado, uma única vez. Manter todos os chamadores e suas asserções. `app/ponto/tests/test_resolver_passa_na_frente.py:173–182,222`

RED:

- **19 / D1.** Restaurar `self.ana` no segundo chamado reproduz a colisão de identidade. Retirar a emissão da correção deve derrubar a existência do aviso. `app/chamados/tests/test_resolver_decide.py:298–306`
- **17 / D2.** Retirar a releitura reproduz a divergência do hash. Mutar `if campos & {'validada_em', 'data_conferida_em'}:` para `if campos & {'data_conferida_em'}:` deve derrubar a verificação do aviso 12 dentro do atomic. `app/chamados/services/fio.py:1009`, `app/chamados/signals.py:434`, `app/chamados/tests/test_avisos_resolver.py:119–129`
- **31 / D3.** Restaurar a dependência do motivo semeado reproduz a queda informada. Acrescentar `chave_evento=UUID(int=colaborador_id)` à chamada do produtor deve derrubar a prova das identidades distintas. `app/chamados/tests/test_avisos_resolver.py:208–220`, `app/chamados/services/lista_resolver_lavrada.py:309–310`
- **36 / D4.** Reintroduzir `disputa=d` nos campos concretos deve derrubar a igualdade exata do delta. Mutar `if not linha['aviso_do_colaborador']:` para `if False:` deve derrubar o caso de terceiro. Mutar `if not alcances:` para `if not alcances and not chave.startswith('avisos_resolver:'):` deve derrubar o caso sem fato. `app/chamados/tests/test_e4b_c4v7_memoria.py:464–465,505–510`, `app/chamados/services/foto_e4b.py:158,189`
- **55 quedas / D5.** Retirar `AvisoResolver` do dublê deve reproduzir os erros de carga. Os quatro consumidores devem conservar suas provas de negócio após a correção. `app/ponto/tests/test_resolver_passa_na_frente.py:173`, `app/ponto/tests/test_resolver_f1a.py:186`

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, mudança em produto, fallback, import tardio para satisfazer teste, except que engula erro, afrouxar, apagar ou pular teste, reduzir a matriz do bloco 4, py_compile, criar __pycache__, rodar suite ou migrate, commit. [nao verificado]

ENTREGA: relatório com decisões e referências atualizadas à BASE do bloco 4, cada RED e mutante literal correspondente, linhas que entram contra o teto e pendências [nao verificado]. LEI-AKITA: origem=app/chamados/views_resolver.py:435, testemunha=app/chamados/signals.py:438, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:329, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:48 · sessao d3c2f5398a5e · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | commit 81f8c12dff39a233f0d28aba3e865ee1d94799 | proximo: decisão do Ronald | onde: app/chamados/views.py:457

## BLOQUEIOS

**B11 — Escrita pelo chamado contorna a recusa central.** Supervisor de posto staff, sem setor administrativo, pode enviar POST `/chamados/local/<id>/` com `aceitar_folga_limbo`, `corroborar_regua` ou `realocar_regua`. O controle departamental admite conta sem setor. `app/chamados/views.py:42,382,447–478`, `app/chamados/utils.py:61–72`
- Com chamado LIMBO válido, grava a folga semanal do template compartilhado. Com régua válida, altera o escore ou realoca o vínculo. `app/chamados/services/limbo_folgas.py:66–84`, `app/escala/regua_defesa.py:283–310,648–670`
- RED: repetir `app/chamados/tests/test_limbo_folgas.py:106` com supervisor staff e exigir retrato intacto. Acrescentar os dois POSTs da régua. Brecha anterior à volta, proteção obrigatória pendente. `CLAUDE.md:166–172`

**B12 — Admin possui escritor independente do RBAC.** Supervisor staff com permissão nativa `escala.add_tipoescala` pode cadastrar tipo pelo admin; com `change_tipoescala`, pode editá-lo. `app/config/urls.py:24`, `app/escala/admin.py:19–28`
- RED: repetir o POST válido de `app/escala/tests/test_intervalo_piso_art71_cadastro.py:578` com supervisor recortado e permissão nativa individual. Exigir recusa e ausência do tipo. Brecha anterior à volta.

**B13 — A interface oferece edição recusada pelo servidor.** GET dos tipos e calendários com `ver_escalas` mostra criação, edição e cópia, mesmo sem `editar_escalas`. A troca apresenta botão mediante permissões nativas, embora o juiz agora recuse. Viola L4. `app/escala/views.py:427–438`, `app/templates/escala/_tipos_resultado.html:16,28,38,52–54`, `app/templates/escala/folga_calendarios_lista.html:8,16,28`, `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/docs/LEIS-UI.md:39–53`
- RED: ampliar `app/escala/tests/test_escopo_do_supervisor.py:142,179` e `app/ponto/tests/test_o10d_troca_na_tela.py:568` para exigir ausência dos controles. A divergência com permissão individual nasceu nesta volta.

**B14 — Calendário de tipo oculto pode aparecer como livre.** DP cria calendário e o define como padrão de um tipo exclusivo de outro posto, cujos vínculos já possuem outro calendário. Supervisor abre `/escala/folgas/` e vê o nome do novo calendário: o recorte considera somente a FK direta dos vínculos. `app/escala/models.py:145,1146`, `app/escala/services/cadastro_tipo.py:197–208,389–445`, `app/escala/escopo.py:18–25`, `app/escala/views.py:625–649`
- RED: ampliar `app/escala/tests/test_escopo_do_supervisor.py:179` com calendário associado exclusivamente pelo padrão do tipo oculto. Proteção incompleta desde a primeira construção.

## FILA

1. Fatia 2 — precedência dos setores sobre o perfil pessoal e permissões do futuro perfil limitado. `app/colaboradores/mixins.py:145–172`
2. EC141/ESMERIL — ciclo preexistente tipo/Empresa na edição ampla. `app/escala/services/cadastro_tipo.py:396,467`, `app/colaboradores/services/vinculo.py:324,365`
3. ESMERIL — leitores vizinhos de cadastro e fase autorizados por outra ação. `app/colaboradores/views_fase.py:37–47`
4. ESCOPO-POR-BASE — conferir a existência em produção da permissão singular `ver_escala`, que abre Cadastro x Realidade sem recorte. `app/escala/views.py:25,864–866`, existência [nao verificado].
5. ESMERIL — retirar os dois stubs sem consumidores do teste sem banco. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:103–104`

## RESPOSTAS

**1.** Não. Censo dos escritores encontrados:
- Tipos, cópia, exclusão, remoção, calendário, wizard, toggle e lote passam pelo juiz central. Vincular escala, vincular folga e transformar feriado em trabalho também. `app/escala/views.py:472,487,595,656,716`, `app/escala/views_wizard.py:81,121,168,243`, `app/escala/views_plano_folgas.py:32,150,197`, `app/colaboradores/views.py:242,494`, `app/ponto/views.py:3711`
- Troca e desfazimento exigem ambas as ações. Proposta pelo fio e IA também possuem guarda. `app/ponto/services/troca_de_plantao.py:32–35`, `app/ponto/portas/celula.py:893,1299,1432`, `app/chamados/services/proposta_no_fio.py:136,168`, `app/core/views_ia.py:885–886`
- Sem `tem_acao('editar_escalas')`: chamados e admin (B11/B12), validação de folga contestada e recusa pessoal de mudança de escala, que reverte o vínculo. `app/chamados/views.py:490,513–526`, `app/chamados/services/validacao.py:598`, `app/chamados/services/acoes_chamado.py:189–199`
- API de escala é leitura pessoal. Mensageria usa token próprio. Comandos de foto, régua, vigência e encerramento escrevem pela autoridade operacional. `app/api/views.py:895–910`, `app/api/views_mensageria.py:33–38`, `app/escala/management/commands/lavrar_foto_folgas.py:144`, `app/escala/management/commands/termometro_regua.py:22`, `app/escala/management/commands/corrigir_vinculo_vigencia.py:45`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:28`. Censo exaustivo das escritas indiretas da API [nao verificado].

**2.** As três portas laterais recusam inclusive staff recortado, antes de buscar o objeto. `app/escala/views.py:788–790,797–812,830–832`

**3.** Outros consumidores incluem vínculo, drawer, feriado, troca, IA, proposta no fio, resolução de caso e censo das portas. A ação composta preserva as demais permissões. Para os perfis amplos, o veredito de `tem_acao` permanece igual. `app/colaboradores/views.py:386,1137,2237`, `app/colaboradores/services/drawer.py:176`, `app/chamados/services/resolver_caso.py:279`, `app/core/portas_da_tela.py:186`, `app/colaboradores/mixins.py:322–335`
- Custo adicional por chamada que encontra `editar_escalas`: DP e supervisão por setor +1 SELECT; gerência pessoal +1 e até +1 para carregar colaborador; superuser +0. O perfil não usa o cache de competências. Total por pedido concreto [nao verificado]. `app/colaboradores/mixins.py:110–172,329–335`

**4.** Sim, B13. A linha 53 dos tipos fica dentro do quadro condicionado ao DP. Os controles gerais representam o problema mais imediato. `app/templates/escala/tipos_lista.html:29,53`, `app/escala/views.py:439–448`

**5.** As onze portas restauradas correspondem a x_7, inclusive `_travar_correcao`; a decisão ampla continua passando pelos juízes originais. `app/escala/views.py:473,488,596,657,717`, `app/escala/views_wizard.py:82,122,172,244`, `app/escala/views_plano_folgas.py:132,152,199`

**6.** Plano, lista, JSON por tipo, busca e contagens de vínculos diretos aplicam o recorte. Endereços forjados do Plano são recusados. Ressalvas B14 e fila 4. `app/escala/views_plano_folgas.py:50–71`, `app/escala/views.py:214–229,355–360,455–465,544,569–585,625–649`

**7.** Sim, para fotografia completa do mês: ambos os caminhos perguntam pela existência de qualquer folga daquele vínculo naquele mês. Os demais chamadores conservam a consulta original. `app/escala/models.py:1508–1520`, `app/escala/alimentacao.py:83–103`, `app/escala/folgas.py:371,380`, `app/ponto/supra_juiz.py:250`, `app/folha/portas_retencao.py:355`

**8.** B7, B9 e B10 desapareceram das portas restauradas pela retirada da escrita recortada. B8 recebeu a cura específica com folgas carregadas, coberta pelo RED 6x1. `app/escala/escopo.py:8–25`, `app/escala/views_plano_folgas.py:125,132,150,197`, `app/colaboradores/mixins.py:333–335`, `app/escala/tests/test_escopo_do_supervisor.py:401–434`

**9.** R4 é preservação e deve passar na base. R1, R2, R3 e R5 possuem cobranças dependentes da mudança. Os stubs residuais estão na fila 5. `app/escala/tests/test_escopo_do_supervisor.py:126,200,273,289,401,479`

**10.** O import local elimina a dependência de `estrutura` durante a carga de `mixins`; o corpo da trava voltou ao anterior. Ordem de carga normal coerente estaticamente, todas as ordens possíveis [nao verificado]. `app/colaboradores/mixins.py:204–207`, `app/colaboradores/services/estrutura.py:14,369–394`
- P04 preserva as recusas cruzadas com outro ator e acrescenta a recusa integral ao supervisor, incluindo cartas, fotos e trilha. O contrato vizinho E01 ainda omite o supervisor recortado e permanece vulnerável à divergência B13. `app/ponto/tests/test_o10d_troca_na_tela.py:499–538,568–577`

## NAO VERIFICADO

Hash por Git, execução independente dos REDs, 19 defeitos, suíte, navegador HTTP real, resultados da sombra e impacto efetivo nas contas atuais [nao verificado]. A classificação acima decorre exclusivamente da cópia e dos anexos fornecidos, conforme `CLAUDE.md:166–172`. [nao verificado]

## 27/12 21:48 · sessao 2c0ffa8bff67 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | commit 8aaab57f11f39b72b79bbc39024f01fb9a7dc7a0 | proximo: devolver ao Ronald pelo x_1 | onde: app/templates/core/partials/_supervisores_script.html:633

## BLOQUEIOS

**B8 — Duas gravações podem deixar o Dia a dia desatualizado**, pelo princípio de `CLAUDE.md:166-174`.

- Pela porta: iniciar transferência de Norte pela gaveta do posto, abrir Ana pela última atividade, escolher ontem e, depois da resposta, escolher hoje. Liberar a transferência e prender a releitura automática de hoje. `_gaveta_posto_script.html:171-188`; `_supervisores_script.html:750-767`.
- Ainda na gaveta de Ana, dar outro posto disponível e esperar a gravação. A releitura completa pede ontem, preserva a seção pendente e permite que a resposta anterior à segunda gravação entre. `_supervisores_script.html:567,613-635,660-663,723-737`.
- O dia escolhido permanece correto, mas falta a atividade da segunda gravação da própria Ana. `atos_de_gestao.py:365,599-624`; `views_supervisao_campo.py:189-193`.
- RED proposto: ampliar `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, prendendo essa releitura e exigindo os dois atos. `test_smoke_supervisao_campo.py:1056-1168`. Execução [nao verificado].
- Defeito anterior à volta: a preservação da seção já existia em `_supervisores_script.html:633-635`, fora das alterações de x_6.

## FILA

1. Aviso recuperado pelo retorno e omissão dos nomes mudados. `_supervisores_script.html:221,574,597-598`.
2. Perda do Desfazer válido na falha isolada da releitura. `_supervisores_script.html:140-148,785-790`.

## RESPOSTAS

**1. B7.** A nova linha cura a escolha do dia nas releituras parciais. `_supervisores_script.html:723-767`.

- Escolha pendente ou respondida: usa o valor escolhido; escolha que falhou: usa o valor restaurado. `_supervisores_script.html:737-767`.
- Campo vazio: usa o último dia apresentado. Dia futuro: o servidor limita a hoje. `_supervisores_script.html:767`; `views_painel_campo.py:27-33`.
- Duas releituras parciais consecutivas ou nova escolha durante a releitura: vence a última pelo contador. A combinação com a gravação da própria gaveta tem B8. `_supervisores_script.html:723-737,613-635`.

**2. Histórico.** O envio do filtro abre nova leitura, invalida a anterior e registra a releitura pendente. A digitação ainda não enviada é preservada. `_painel_campo_historico.html:2-13`; `_drawer_generico.html:14-45`; `_supervisores_script.html:730-733,763-775`.

**3.** A classe de concorrência de B3 permanece em B8. As proteções de identidade, trava, Desfazer, foco e reconciliação permanecem. `_supervisores_script.html:162-233,265,580-585,616-643,726`. Definições originais de B1/B2 [nao verificado].

**4.** Os dois modos novos conferem. `outro_dia` rejeita o pedido pelo dia anterior do campo; `dia_vazio` rejeita `?dia=` no mutante sem fallback. Os seis modos antigos conservam as cobranças e a comparação integral de pedidos. `test_smoke_supervisao_campo.py:31-44,577,1103-1168`.

**5.** Pelos anexos x_4 e x_6, produto **18/40**, testes **100/160**. O acerto x_7 já integra as duas linhas de produto de x_6. Diff acumulado independente [nao verificado]. [nao verificado]

**6.** Os dois itens anteriores seguem fila, sem agravamento identificado. `_supervisores_script.html:140-148,221,574,597-598,785-790`.

**7. ACERTO.** Com duas seções ou seção aninhada, o seletor encontra a seção pedida independentemente da posição. As portas reais retornam os parciais individualmente. `_supervisores_script.html:727-737`; `views_painel_campo.py:97,182`; `_painel_campo_historico.html:1`; `_painel_campo_dia.html:3`.
- Login redirecionado e HTTP 500 continuam recusados; corpo vazio continua dando aviso. Nenhuma gravação muda. `_supervisores_script.html:152-156,722-745`.
- Nenhuma outra ocorrência dos padrões posicionais encontrada nos templates da fatia. `selo_js.py:13-25`; `test_selo_js_por_posicao.py:14-22`. Outros contratos de fonte [nao verificado].

## NAO VERIFICADO

HEAD independente, execução do RED de B8, mutantes, pista, demais selos e produção [nao verificado].

## 27/12 21:47 · sessao 848571e163a0 · - · - · origem=Ronald (tmux)

- `perguntas_prontas_da_disputa` é leitor puro da carga do plantio. A guarda adicional da regularização exige que todas as perguntas vivas estejam respondidas. `app/chamados/services/materializacao.py:2445-2458`, `app/chamados/services/acoes_disputa.py:161-188`.
- `data_do_fato_de` calcula divergência de datas por leitura. A porta de conferência grava e deve ficar de fora. `app/chamados/services/fio.py:40-116`, `app/chamados/services/validacao.py:1166-1183`.
- `propostas_do_chamado` lê e retorna propostas, inclusive as recusadas. Emite aviso com identificador quando falta ata. Suprimir logging no processo da sonda evita essa emissão. `app/chamados/services/declaracao_texto.py:64-73,623-669`.
- Encerramento administrativo pode ter candidatos aferidos pelos leitores C6 e `sem_veredito_entre`. A aceitação final pelo carimbo permanece [nao verificado]. `app/chamados/models.py:2112-2143,2278-2301,2359-2389`.

## 27/12 21:47 · sessao becac909a8a9 · - · - · origem=Ronald (tmux)

- O carregador integral atingido é único: `app/ponto/tests/test_resolver_passa_na_frente.py:108–117,173–182,222`. Complete o dublê `chamados.models` com `AvisoResolver.TipoAto.DECIDIR_PERGUNTA` (valor 12, `app/chamados/models.py:5715`) e acrescente o módulo sintético `chamados.services.lista_resolver_lavrada`, com `requisicao_resolver()` retornando `None` e emissor instrumentado para acusar emissão indevida.
- Consumidores: `app/ponto/tests/test_resolver_f1a.py:63–66,186`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:17–20`, `app/ponto/tests/test_resolver_f1a_grade.py:113–117`, `app/chamados/tests/test_fio_k6_sem_banco.py:14–20`.
- Imports equivalentes também existem em `app/chamados/services/resolver_he.py:12–15`, `app/chamados/services/limbo_folgas.py:14–16`, `app/chamados/signals.py:15–16,410` e `app/chamados/views.py:22,29`.
- Os extratores AST, por construção, compilam declarações selecionadas, sem executar imports do módulo (`app/chamados/tests/e4_apoio.py:8–19,52–75`). Nenhum dos extratores encontrados exercita os novos ramos que dependem desses imports. Todos os resultados de execução posteriores ficam [nao verificado].

## 27/12 21:47 · sessao d06f02316b2d · - · - · origem=Ronald (tmux)

Leitores confirmados para a sonda:

- Validação em lote e classes. `app/chamados/services/validacao.py:1371-1412,1452-1475`.
- Eleição de disputa por chamado em lote. `app/chamados/services/fio.py:121-195`.
- Perguntas vivas em lote. `app/chamados/juizes.py:2717-2731,2865-2888`.
- Corrigíveis por disputa. `app/chamados/juizes.py:1986-1992`.
- Órfãos e causas de exclusão. `app/chamados/services/disputa_emissao.py:845-894`.
- Dias do fato em lote. `app/chamados/juizes.py:197-256`.
- Divergência de data. `app/chamados/services/fio.py:40-106`.
- Cobrança e exclusões de competência. `app/chamados/services/verbos.py:30-61`, `app/chamados/services/cobranca_folha.py:29-79`.

As referências, ressalvas e propostas de implementação foram encaminhadas ao agente principal. Tempo em produção e equivalência final das portas sob trava [nao verificado].

## 27/12 21:46 · sessao e512e8ad980e · - · - · origem=Ronald (tmux)

- Histórico reconstruível pelas referências em `LogAuditoria`, conforme `app/core/models.py:349-375`. Dias afetados por atos de disputa só têm referência atual, pois o log não registra o subconjunto de perguntas.
- `encerrar_disputa_admin` registra os IDs das perguntas encerradas em `valor_depois`, quando encerra efetivamente a disputa. `app/chamados/views_disputa_admin.py:85-100`.
- `conferir_data` registra a data do fato na própria auditoria. `app/chamados/services/validacao.py:1177-1182`.
- `validou_lote_tela` registra objeto neutro e quantidades. `app/chamados/views_cobrar.py:421-424`. A atribuição de validações individuais a lotes específicos é [nao verificado].
- A ação “Perguntar ao colaborador” corresponde a `iniciar_disputa_orfaos`. `app/templates/chamados/partials/modal_fio.html:674-678`.
- A aplicação de declaração escrita termina na validação canônica sem trilha própria de aplicação. `app/chamados/services/declaracao_texto.py:670-757`. Seu alcance histórico específico está [nao verificado].
- `dias_do_fato` é o leitor em lote e usa o mesmo juiz singular. `app/chamados/juizes.py:197-263`.
- `janela_atual` recebe a empresa pré-carregada e calcula a competência segundo seu corte. `app/ponto/janelas.py:22-73`.
- Cobrança em massa gera notas de sucesso com prefixo fixo. `app/chamados/views_cobrar.py:137-155`. A porta deduplica notas por referência e tipo. `app/chamados/services/nota.py:75-110`.
- Regularização externa possui criação, criador, causa tipada, materialização e itens por data. `app/chamados/models.py:5472-5534`. Itens podem ser adicionados ou removidos posteriormente. `app/chamados/services/regularizacao_ext.py:333-348`.
- A data da pergunta pode mudar por re-chaveamento com trilha antes/depois. `app/chamados/services/fio.py:1464-1541`.

As referências detalhadas e propostas de consultas foram encaminhadas ao agente principal.

## 27/12 21:46 · sessao 38ab5eab46e1 · - · - · origem=Ronald (tmux)

- **TESTE — RED 19.** A fixture duplica a identidade única de `self.p`, criada em `setUp`. Trocar a pessoa do novo cenário para `self.bia` elimina a colisão e conserva a correção real de horário. `app/chamados/tests/test_resolver_decide.py:261–265,297–306`; `app/chamados/models.py:4385–4407,4443–4447`.
- **TESTE — RED 17.** O hash usa a string do instante com UTC−03 no objeto criado e UTC na pergunta relida. A guarda anterior à validação devolve `erro` quando `resposta_vista` diverge. Acrescentar `p.refresh_from_db()` antes de calcular o hash, preservando todas as asserções transacionais. `app/chamados/tests/test_resolver.py:30–31,73–78`; `app/chamados/services/acoes_chamado.py:40–44`; `app/chamados/services/fio.py:1004–1011`; `app/chamados/tests/test_avisos_resolver.py:112–129`.
- A fixture de horário implausível tem confirmação e motivo válidos. Existe teste irmão com os mesmos dados que exige sucesso e materialização. `app/chamados/services/validacao.py:806–819`; `app/chamados/tests/test_resolver_decide.py:569–592`. A mensagem efetivamente retornada e a execução após o conserto permanecem [nao verificado].

## 27/12 21:45 · sessao 3efcdd7ecc18 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | proximo: corrigir o custo da sobreposição e certificar os REDs | onde: app/chamados/services/resolver_lavrado.py:45

### Achado bloqueante

A montagem global é compartilhada, mas `_alcances` realiza consultas por pessoa pendente. O RED 68 exige custo constante para 1, 5 e 20 pessoas. A correção envolve arquivos fora do escopo autorizado deste bloco. `app/chamados/services/resolver_lavrado.py:45–51`, `app/chamados/services/lista_resolver_lavrada.py:90–119`

### Decisões

| Decisão | Entrega |
|---|---|
| D-18 | Comparação em fotografia e relógio comuns. `app/chamados/tests/test_resolver_lavrado.py:90` |
| D-19 | Ensaio separado de 5.000 pessoas e 46 mil casos. `app/chamados/tests/test_resolver_lavrado.py:614` |
| D-20 | Diferenças por identidade e campo, cobertura e contadores. `app/chamados/tests/test_resolver_lavrado.py:98–108` |
| D-31 | Função reutilizável `comparar_telas`. `app/chamados/tests/test_resolver_lavrado.py:90` |
| D-32 | Cem medições por recorte no ensaio separado. `app/chamados/tests/test_resolver_lavrado.py:629` |
| D-33 | Complementos dos REDs 25, 30, 31 e 36. `app/chamados/tests/test_resolver_decide.py:321,1233`, `app/chamados/tests/test_avisos_resolver.py:204`, `app/chamados/tests/test_e4b_c4v7_memoria.py:512` |
| D-34 | Teste escrito. A implementação atual apresenta crescimento de consultas por pessoa. `app/chamados/tests/test_resolver_lavrado.py:589–612` |
| D-35 | Variáveis do laço vinculadas por argumentos padrão. `app/chamados/tests/test_resolver_lavrado.py:585–587` |

### REDs e mutantes

Os resultados experimentais permanecem **[nao verificado]**.

| RED | Asserção esperada | Trecho vigente → mutante |
|---|---|---|
| 61 | Diferença nominal em `frase` | Retirar `'frase'` de `CAMPOS_CASO`. `app/chamados/tests/test_resolver_lavrado.py:30–32,543–554` |
| 62 | Faltante, excedente e alteração de `outros` | `[dict(c) for c in dados['vivos']]` → `[dict(l['caso']) for l in resolver.por_pessoa(dados['vivos'])]`. `app/chamados/tests/test_resolver_lavrado.py:49,556–566` |
| 63 | Número alterado da pílula detectado | Retirar `'quadros'` de `CAMPOS_TELA`. `app/chamados/tests/test_resolver_lavrado.py:33,568–587` |
| 64 | Ordem invertida detectada | `[resolver.chave_contada(l['caso']) for l in tela['pagina']]` → `sorted(resolver.chave_contada(l['caso']) for l in tela['pagina'])`. `app/chamados/tests/test_resolver_lavrado.py:67,568–587` |
| 65 | Pessoa retirada da segunda página detectada | `if not token:` → `if True:` após obter `proxima_pagina`. `app/chamados/tests/test_resolver_lavrado.py:80–82,568–587` |
| 66 | Campo sem preenchimento acusado | `if not all(c[k] for c in preenchidos)` → `if False`. `app/chamados/tests/test_resolver_lavrado.py:106–107,552` |
| 67 | `montar.assert_not_called()` | Inserir `resolver.montar_casos(leitura['entradas'], empresa, he_central, agora)` após a leitura preparada. `app/chamados/views_resolver.py:263–265`, `app/chamados/tests/test_resolver_lavrado.py:637` |
| 68 | Uma partição global e consultas constantes | `for lote in lavra.fonte_lista_resolver(agora=agora, pessoas=alcance)` → `for pessoa in pessoas for lote in lavra.fonte_lista_resolver(agora=agora, pessoas={pessoa})`. `app/chamados/services/resolver_lavrado.py:50`, `app/chamados/tests/test_resolver_lavrado.py:605–612` |

### Saldos do bloco 2

| RED | Asserção | Defeito a plantar |
|---|---|---|
| 25 | Chamado e vínculo conservam seus fatos | Antes de `return DecisaoProposta.objects.create(`, fechar indevidamente os chamados indicados pela proposta. `app/escala/services/propositor.py:717`, `app/chamados/tests/test_resolver_decide.py:1233` |
| 30 | Cada ramo adicional emite aviso | `if rota in _PORTAS_DO_CALENDARIO:` → condicionar também à exclusão de cada `acao_f1a` testada, individualmente. `app/chamados/services/lista_resolver_lavrada.py:301`, `app/chamados/tests/test_resolver_decide.py:321–335` |
| 31 | Cada ato gera identidade própria | Acrescentar `chave_evento=UUID(int=colaborador_id)` à chamada de `emitir_aviso_resolver`. `app/chamados/services/lista_resolver_lavrada.py:309`, `app/chamados/tests/test_avisos_resolver.py:219` |
| 36 | Comando recusa alcance de terceiro e desfaz o fato | `if not linha['aviso_do_colaborador']:` → `if False:`. `app/chamados/services/foto_e4b.py:158`, `app/chamados/tests/test_e4b_c4v7_memoria.py:512–525` |

### Apetite

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produção | 0 | 40 |
| Testes | 260 | 260 | [nao verificado]

Contagem conferida por `git diff --numstat`. AST dos quatro arquivos alterados e `git diff --check` passaram.

### Pendências de certificação

- REDs 61–66 exercitam o comparador novo. Sua mordida experimental está [nao verificado].
- O estado ocupado do RED 31 foi exercitado com a advisory na mesma conexão. A prova entre conexões distintas permanece [nao verificado].
- O comparador utiliza o contexto real da tela. A igualdade de HTML renderizado e a classificação das alterações intervenientes em produção permanecem [nao verificado].
- Suíte, mutantes, ensaio de desempenho e resultados de produção permanecem [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/chamados/views_resolver.py:242, testemunha=app/chamados/services/resolver.py:173, RED=25,30,31,36,61–68, quem-mais-le=app/chamados/services/resolver_lavrado.py:147, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:45 · sessao efae8999db1a · - · - · origem=Ronald (tmux)

- **RED31 — TESTE.** `AvisosResolverTest` usa `TransactionTestCase`, recria sua cena em `setUp` e consulta uma semente ausente antes de qualquer POST do ensaio. A semente vem de migration, enquanto a porta exige somente um motivo cadastrado e ativo. Criar motivo próprio no teste, mantendo as verificações dos três atos e das identidades distintas. `app/chamados/tests/test_avisos_resolver.py:30–43,204–220`, `app/ponto/migrations/0066_semente_motivos_retratacao.py:10–22`, `app/ponto/services/retratar_humano.py:175–180`. A origem temporal da ausência da semente é [nao verificado].

- **RED36 — TESTE.** O double coloca `disputa=d` nos campos concretos da pergunta. Cada fotografia fabrica `d._meta` com novas funções, produzindo desigualdade artificial em `perguntas:30`. A fotografia real usa `attname` da FK, `disputa_id`. A diferença artificial fornece alcance ao aviso, que passa pela cerca. Corrigir o double retirando `disputa=d` da construção de `p` e atribuindo `p.disputa = d` em seguida. Exigir também igualdade exata das chaves do delta nos três subcasos. `app/chamados/tests/test_e4b_c4v7_memoria.py:15,457–465,502–510,546`, `app/chamados/models.py:3022–3026`, `app/chamados/services/foto_e4b.py:126–132,155–198,283–309`.

- **Mutantes RED36:** substituir `if not linha['aviso_do_colaborador']:` por `if False:` em `app/chamados/services/foto_e4b.py:158`; substituir `if not alcances:` por `if not alcances and not chave.startswith('avisos_resolver:'):` em `app/chamados/services/foto_e4b.py:189`.
- **Mutante RED31:** adicionar `chave_evento=UUID(int=colaborador_id)` à chamada do produtor em `app/chamados/services/lista_resolver_lavrada.py:309–310`, que normalmente gera UUID em `:336`.

## 27/12 21:45 · sessao 1456612fab06 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e guardas, conferir expectativa P-5 do Raio-X e submeter ao opus | onde: app/folha/tests/test_raiox_dias_deriva.py:144

B1d construído, com 17 métodos de teste cobrindo R-1 a R-18. Análise sintática AST e `git diff --check` conferidos. Execução dos testes e certificação [nao verificado]. [nao verificado]

[Relato completo — r.md](/tmp/tmp.yp3lNd2b78/r.md), com as 16 decisões, respectivos testes e mutantes literais. [nao verificado]

## Achado para o aceite

O teste do Raio-X espera somente 09/10 no informativo de uma pessoa desligada em 10/10, cuja saída ficou sem célula e sem vínculo. P-5 determina acrescentar 10/10. A expectativa antiga está fora dos quatro arquivos autorizados. `app/folha/tests/test_raiox_dias_deriva.py:129-144`, `app/folha/export.py:1496-1498`.

A execução dessa guarda permanece [nao verificado].

## Decisões implementadas

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| D-1 | Resposta individual em memória | `rescisao_veredito.py:55`, R-12 |
| D-2 | Data inicial obrigatória e precedência | `rescisao_veredito.py:66`, R-8 |
| D-3 | Participação transversal por PK, via K6 | `rescisao_veredito.py:25`, R-1 a R-3 |
| D-4 | Ausência comprovada e legado desconhecido | `rescisao_veredito.py:34`, R-4 |
| D-5 | Histórico, confirmação e motivo | `rescisao_veredito.py:89`, R-5 |
| D-6 | Marca externa e exceção da correção | `rescisao_veredito.py:101`, R-7 |
| D-7 | Transferência formal entre empresas | `rescisao_veredito.py:93`, R-6 |
| D-8 | Competência anterior pelo mensal | `rescisao_veredito.py:77`, R-9 |
| D-9 | Correção pelo mesmo episódio | `rescisao_veredito.py:109`, R-10 |
| D-10 | Momento pelo dia civil local | `rescisao_veredito.py:41`, R-14 |
| D-11 | Julgamento da célula e lavratura da batida | `rescisao_veredito.py:46`, R-11 a R-13 |
| D-12 | Informativo da saída sem célula | `app/folha/export.py:1496`, R-12 |
| D-13 | Montagem única pelo B1c | `rescisao_veredito.py:118`, R-15/R-16 |
| D-14 | Segunda via e histórico guardados | `rescisao_veredito.py:72`, R-10 |
| D-15 | Travas ordenadas e releitura | `rescisao_veredito.py:135`, R-17 |
| D-16 | Prévia somente leitura | `rescisao_veredito.py:55`, R-18 |

Os caminhos completos das implementações e testes estão no [r.md](/tmp/tmp.yp3lNd2b78/r.md). [nao verificado]

## Mutantes para o Code

| RED | Defeito a plantar | Teste em `app/folha/tests/test_rescisao_veredito.py` |
|---|---|---|
| R-1 | Substituir o veto individual pelo K10 booleano | :49 |
| R-2 | Restringir à empresa atual ou exigir linhas no TXT | :53 |
| R-3 | Substituir `colaborador_id=colab.pk` por `codigo_dominio=colab.codigo_dominio` | :49 |
| R-4 | Converter legado desconhecido em ausência ou descartar arquivos históricos | :61 |
| R-5 | Trocar `confirmado and motivo` por `confirmado`, omitir invalidado ou reativar anterior | :73 |
| R-6 | Remover o filtro do marcador CNPJ ou restringir o histórico à empresa atual | :87 |
| R-7 | Ignorar a marca quando existe mensal ou trocar a exceção por `if marca:` | :98 |
| R-8 | Aceitar início nulo, inverter precedência ou comparar com início da competência | :107 |
| R-9 | Trocar o ramo H12 por `if False:` | :115 |
| R-10 | Remover a comparação da saída, selecionar por empresa ou dispensar motivo | :125 |
| R-11 | Exigir célula de trabalho ou batida para finalizar | :134 |
| R-12 | Tornar célula ausente pendência ou remover o novo ramo P-5 | :141 |
| R-13 | Ignorar `julgada_em` ou a batida sem linha lavrada | :149 |
| R-14 | Trocar `_hoje(agora)` por `agora.date()`, aceitar hoje ou dispensar efetivação | :159 |
| R-15 | Ignorar o recuo da montagem ou a ausência de dia encerrado | :167 |
| R-16 | Autorizar somente por `momento == 'final'`, reter ou pagar HE pendente | :180 |
| R-17 | Travar somente empresa atual, inverter ordem, antecipar leitura ou dispensar conferência do catálogo | :196 |
| R-18 | Inserir `travar_entrega(...)` ou `colaborador.save()` na leitura | :214 |

O relato contém os trechos literais antes/depois de cada variante. RED na BASE pela ausência de `app/folha/services/rescisao_veredito.py`, confirmado por inspeção do HEAD. Execução e morte dos mutantes [nao verificado].

## Apetite

| Grupo | Entram | Saem |
|---|---:|---:|
| Produção | 166 | 4 |
| Testes | 220 | 1 | [nao verificado]
| **Total** | **386** | **5** |

Contagem dos quatro arquivos por `wc -l` e `git diff --numstat`. Os tetos foram respeitados.

## Pendências

- Execução de B1a, B1b, B1c, guardas vizinhas e medições reais de consultas [nao verificado].
- R-17 usa interleaving controlado antes das travas reais. Contenção entre conexões independentes [nao verificado]. `app/folha/tests/test_rescisao_veredito.py:196-213`.
- **Dependência do B1e:** criar o campo persistido de início, sua migration e tela de cadastro. A entrada travada recebe `ler_data_inicio` obrigatório, aplicado à empresa relida sob trava. `app/colaboradores/models.py:40-175`, `app/folha/services/rescisao_veredito.py:135-149`.

LEI-AKITA: origem=app/folha/services/rescisao_veredito.py:55, testemunha=K6+lista guardada+cadastro+lavratura, RED=R-1..R-18, quem-mais-le=censo do informativo, juizes novos=0, padrao=Single Source of Truth

## 27/12 21:42 · sessao 14cdd34b9498 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit 811396a994d23b04957c87523a145201d5ba7880 | proximo: juncao | onde: app/core/runner_quarentena.py:92

1. **Subtestes.** O substituto conserva ID, texto, descrição e tipo de falha. Falhas e erros seguem pela mesma chamada ao resultado remoto, sem chamada duplicada nem supressão de exceção. `app/core/runner_quarentena.py:72-95`
   - O R-1 cobra identificação com parâmetros, mensagem, uma falha, dois testes executados e retorno 1. `app/core/tests/test_contract_tblib_no_paralelo.py:79-84`
   - Contagem efetiva com vários subtestes vermelhos, erros e diferentes números de processos [nao verificado].

2. **Contagem e saída.** A alteração acontece no resultado remoto. A montagem, poda e execução serial seguem pelas portas anteriores. `app/core/runner_quarentena.py:92-145`
   - `suite.sh` continua classificando `FAILED` com `Ran` positivo e SHA correspondente como rc 1. `bin/suite.sh:799-805`
   - O certificador continua exigindo rc 0 e `Found - podados = Ran`. `bin/pista_certifica.sh:76,107-111`
   - O vigia e a quarentena extraem e deduplicam o ID do teste principal. `bin/vigia_arvore.sh:105-113`, `app/core/esteira_vigia.py:740`
   - Entram três métodos de teste novos, conforme os contratos. A contagem total efetiva [nao verificado]. `app/core/tests/test_contract_tblib_no_paralelo.py:51`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:79`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:530`

3. **Esperas.** As sete sondas passam a compartilhar 110 s desde a abertura da página, dentro dos 120 s do processo. O orçamento não se renova por etapa. `app/core/tests/test_smoke_resolver_portas.py:85-94`, `app/core/tests/smoke_processo.py:14`
   - Uma tela funcional que responda após o antigo teto de 1,5–3 s poderá passar, conforme D-3 do pedido. Existência de requisito de desempenho independente [nao verificado].
   - A ausência de resposta continua cobrada pelo R-2. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:79-96`

4. **Encerramento.** A espera adicional termina no evento `exit` ou em 2 s. O alarme externo e a guarda do grupo permanecem ativos. `app/core/tests/smoke_feriado_chromium.js:69-74`, `app/core/tests/smoke_processo.py:49-84`
   - O líder zumbi com outra thread viva continua reprovado. `app/core/tests/test_smoke_processo_prazo.py:272-284`
   - Tempo efetivo dos verdes em máquina livre [nao verificado].

5. **Descoberta.** O substituto nasce durante `addSubTest`, depois da montagem da suíte. Os percursos da quarentena e do mapa operam sobre a árvore montada. `app/core/runner_quarentena.py:27-33,92-95,111-135`, `bin/suite_impacto_runner.py:9-11`

6. **Escopo.** Pelo diff fornecido, foram preservados os predicados de conclusão e as cobranças existentes nas sete sondas. O prazo foi alterado conforme o pedido. Conferência independente contra a BASE [nao verificado].

**Fila 1 — destino ESMERIL, ferramenta de teste.** O transporte do subteste pulado permanece delegado ao Django, sem substituição equivalente. Existe produtor concreto em `app/ponto/tests/test_inventario_escala.py:175-177,200-201`. A preservação dos parâmetros no relatório paralelo está [nao verificado]. É uma lacuna anterior, fora da entrega D-1, que trata falhas e erros.

**Portão 7b:** nenhum bloqueio demonstrado na fatia. `CLAUDE.md:166-174`

## 27/12 21:41 · sessao 6d388d90fefc · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: medir o alcance por pessoa e dia, colher a F4 e abrir o pedido do link | onde: app/docs/CORTES.md:2927

# PARTE A — Dossiê

## A.0. Base, escopo e decisões já tomadas

A leitura é da cópia fornecida, identificada como `dbb1630a27925ba5d87e905b24511189a44f0f89`, bloco 2 da F4. A cópia não contém os metadados Git necessários para conferir HEAD e limpeza [nao verificado].

O corte RESOLVER-NADA-FALTA-2712-2020 está na árvore. O TRES-RESPOSTAS-2712-2125 entra pelo literal x_2 fornecido. Seu registro na árvore e a marcação RESPONDIDA por ainda estão [nao verificado]. `app/docs/CORTES.md:2927-2946`.

**Usar x_4 integralmente como tabela de comparação no RELATO.** São 64 ações e 16 leituras, conforme o anexo fornecido. A decisão posterior de Ronald fecha os dez destinos pendentes daquela comparação [nao verificado na árvore].

| Linha da parada | Destino decidido |
|---|---|
| 1. C03, validar todas as respostas do chamado | Resolver, pela validação individual existente. `app/chamados/views_cobrar.py:159` |
| 2. C09, marcar conversa como lida | Resolver, pelo clique Ver a conversa. `app/chamados/services/nota.py:126` |
| 3. L14, telefone | Resolver, na gaveta. `app/templates/chamados/partials/_lista_chamados.html:57` |
| 4 a 10. C10, C11, D08, G02, L07, L08, L11 | Central exclusivamente. `app/colaboradores/views.py:2865,3242`, `app/chamados/views.py:1644,304`, `app/templates/chamados/painel_gestao.html:172,150`, `app/static/js/hasner-table.js:199` |

Resgatar arquivados, comunicados, nova solicitação, busca histórica, PDF, anexação de espelho e batida sem localização continuam nas portas atuais. A retirada dos botões da Central, fio e detalhe pertence à etapa 3. `app/docs/CORTES.md:2065-2069,2931,2941`.

### O que a F5 recebe da F4

| Entrega | Situação e dependência |
|---|---|
| Fotografia e avisos | Existem nesta cópia. `app/chamados/models.py:5625,5695` |
| Reconhecimento da origem Resolver | Existe, com lista fechada de rotas e marcador de sessão para falhas. `app/chamados/services/lista_resolver_lavrada.py:280-319` |
| Escritor único e baixa de avisos | Existem nesta cópia. `app/chamados/services/lista_resolver_lavrada.py:383-446` |
| Bloco 3, x_5 | Deve entregar seleção preparada, sobreposição de pessoas pendentes, identidade da resposta, geração da lista e tratamento da sessão. Implementação [nao verificado]. |
| Bloco 4, x_6 | Deve entregar comparação integral e medida de tempo. Implementação e resultado [nao verificado]. |

A F5 usa o contrato efetivamente entregue pelos blocos 3 e 4, conferido antes de abrir o construtor. A seleção dos filtros e a atualização dos casos precisam encaixar nesse leitor. `app/docs/CORTES.md:2848-2855`.

## A.1. O link

**Decisão técnica.** Acrescentar a pílula Resolver à barra de baixo da Central, ao lado de Resumo, Colunas e Raio-X. A rota já existe. `app/templates/chamados/painel_gestao.html:218-255`, `app/chamados/urls.py:31`.

| Central | Destino |
|---|---|
| Validar ou Decidir | Lado Resolver |
| Cobrar | Lado Cobrar |
| Empresa selecionada | Mesma empresa |
| Período | Período próprio da Resolver |

Fonte do mapeamento e período: `app/docs/CORTES.md:2932`, `app/chamados/views_resolver.py:54-79`.

A Central troca filtros por HTMX. O endereço do navegador pode conservar os anteriores. O link deve acompanhar `#filtros-efetivos`, já devolvido pelos dois parciais, para guardar busca, urgência, status, verbo, empresa, praça, colaborador, modo e página no envelope de volta da casa. `app/templates/chamados/partials/_lista_chamados.html:2`, `app/templates/chamados/partials/_lista_resumo.html:4`, `app/core/templatetags/nav_extras.py:60-103`.

A Resolver conserva esse envelope ao trocar lado, motivo, filtros, página e Ver todos. O envelope identifica a origem da navegação e fica separado da assinatura do recorte da lista. Hoje `_busca` e `_quadros` montam os endereços sem essa origem. `app/chamados/views_resolver.py:118-121,196-223`, `app/templates/chamados/partials/_js_resolver.html:149-187`.

**Guarda:** compartilhar o predicado de acesso completo, `_is_gestor` e `tem_acao('ver_saude_sistema')`, extraído literalmente da guarda atual. A Central pergunta pelo predicado para exibir o link e a Resolver continua conferindo-o no servidor. `app/chamados/views_resolver.py:40-43`, `app/chamados/views.py:45`.

**Número:** entregar sem número. Nesta cópia, obter o número correto exige a composição do universo, período, HE e filtros. A F4 ainda precisa provar se oferece essa conta gratuitamente no contexto da Central. O corte autoriza expressamente a pílula sem número. `app/chamados/views_resolver.py:196-270`, `app/docs/CORTES.md:2932`.

**Pouso:** próprio, no comboio da F4 ou no seguinte. Fica proibido antecipá-lo no menu ou na caixa de Atalhos. `app/docs/CORTES.md:2242,2940`.

## A.2. Validar várias na lista

A guarda é `_pode_validar_lote`, com `gerir_chamados` e autorização de supervisão. Preserva gestor geral e a exceção legada de departamento. DP exclusivamente DP recebe recusa. `app/chamados/views_cobrar.py:370-376`, `app/chamados/utils.py:47-81`.

**Fluxo decidido:**

1. A abertura normal da lista entrega a identidade da resposta apresentada, sem classificar para o lote.
2. O botão abre a marcação apenas para a página atual.
3. Nesse pedido, o servidor consulta as perguntas correspondentes às respostas efetivamente apresentadas e aplica `classe_do_lote`.
4. Marcar todas seleciona somente as elegíveis daquela página.
5. A prévia mostra pessoa, dia, pergunta, resposta e alcance da confirmação.
6. O POST recebe referências autenticadas pelo servidor e executa pela mesma `validar_lote_tela` e `validar_lote_classe_a`.
7. Cada item devolve seu resultado real. A recusa permanece com o motivo da porta quando o caso continua no recorte.

Fontes: `app/chamados/services/resolver.py:209-238`, `app/chamados/services/validacao.py:1212-1300,1377,1458`, `app/chamados/views_cobrar.py:410-424`.

**Identidade da marca.** A fotografia possui `resposta_pergunta_id`, `resposta_em` e `pergunta_exibida_id`. A pergunta cuja resposta aparece pode ter papel diferente da pergunta usada para apresentar o caso. A marca deve acompanhar `resposta_pergunta_id` e o conteúdo efetivamente exibido. `app/chamados/models.py:5640-5643`, `app/chamados/services/resolver.py:209-238`.

Reaproveitar o identificador `resposta_vista`, já usado para confirmar uma resposta da gaveta. Vincular PK, instante e hash ao recorte e à página em envelope autenticado pelo servidor. Conferir novamente sob trava antes da escrita. O instante isolado é insuficiente para distinguir respostas diferentes com o mesmo carimbo. `app/chamados/services/acoes_chamado.py:40-44`, `app/chamados/services/resolver_caso.py:106`, `app/chamados/services/fio.py:1009`.

O ponto de encaixe depende da entrega D-16 e do RED 56 de x_5. A F5 precisa receber a identidade da mesma resposta que a F4 conseguiu mostrar em leitura coerente [nao verificado].

A regra de classe A permanece. PREVIEW-REOFERECE-RECUSADA continua encerrada. `app/docs/CORTES.md:2063`, `app/docs/LEIS.md:637`.

## A.3. Validar todas as respostas do chamado

A Central já possui `validar_inline`. A porta exige `gerir_chamados` e autorização de área, e percorre as respostas vivas da disputa aberta associada ao chamado. Ela admite casos além da classe A. `app/chamados/views_cobrar.py:159-244`.

Na gaveta da Resolver, acrescentar a confirmação com estas condições:

- A disputa aberta pertence ao chamado apresentado.
- A prévia enumera todas as respostas vivas respondidas dessa disputa, inclusive as associadas a outros cartões dela.
- O envio recebe somente aquelas identidades confirmadas.
- Cada resposta é relida e conferida sob a trava existente, individualmente, antes de chamar `acao_validar_pergunta`.
- Uma resposta alterada, desaparecida, retirada da disputa ou já decidida recebe resultado próprio. Nenhuma resposta nova é acrescentada silenciosamente ao envio.

Fontes: `app/chamados/views_cobrar.py:187-244`, `app/chamados/services/acoes_disputa.py:19-80`, `app/chamados/models.py:3237-3246`. A confirmação explícita vem de x_2, item (3), ainda [nao verificado] na árvore.

### Achado que precisa entrar no RED

A validação canônica pode validar automaticamente a resposta irmã de um intervalo. Existe também a materialização de respostas anteriormente validadas da mesma disputa. `app/chamados/services/validacao.py:662-710,880-913`.

A trava de plantio já guarda a eleição estrutural da irmã, mas seus dados não contêm o conteúdo da resposta vista pelo administrador. `app/chamados/services/materializacao.py:198-255,2388-2443`.

**Decisão:** empregar `travar_o_ato_do_plantio` e `par_do_intervalo`. Se a porta puder validar uma segunda resposta, a confirmação precisa abranger também essa resposta. Se a irmã ainda não validada ficou fora da seleção ou mudou desde a prévia, recusar o ato dependente e identificar o motivo. Uma irmã já validada pode ser materializada como efeito da porta atual, com o alcance anunciado. Assim se preserva a unidade do intervalo. `app/chamados/services/validacao.py:662-710`, `app/chamados/services/materializacao.py:2421-2443`.

**A2 e A3 cabem numa função comum para executar os itens confirmados.** Essa função recebe os itens, confere identidade, trava, chama o escritor existente e devolve resultados individuais. A classe A, o universo da disputa aberta e as guardas permanecem nas respectivas portas. `app/chamados/views_cobrar.py:159-244,370-424`, `app/chamados/services/validacao.py:1212-1300`.

A extração comum deve alcançar também a verificação do resultado por carimbo efetivo, pois a porta de validação pode devolver aviso ou recusa com detalhes da materialização. `app/chamados/services/validacao.py:913-962,1269-1300`.

## A.4. Ver a conversa

O botão abre a conversa completa do chamado escolhido. A gaveta atual já lê algumas mensagens recentes para explicar o caso. `app/chamados/services/resolver_caso.py:345-355`, `app/templates/chamados/partials/_resolver_pessoa.html:110`.

**Decisão:** POST exclusivo, com CSRF, guarda completa da Resolver e vínculo conferido entre pessoa, chamado e caso apresentado. O servidor lê as mensagens daquele chamado e chama `nota.marcar_lidas` com lado DP, autor colaborador e o chamado exato. A leitura pode restringir-se aos IDs das mensagens que devolveu, para uma mensagem concorrente ainda não apresentada continuar não lida. `app/chamados/services/nota.py:126-133`, `app/chamados/views_resolver.py:40,304-370`.

### Censo dos sítios que chamam `marcar_lidas`

| Porta atual | GET pode marcar | Alcance |
|---|---|---|
| Modal da Central, `app/chamados/views.py:985-996` | Sim | Lado DP, mensagens do colaborador em todos os chamados da pessoa |
| Marcar lido individual, `app/chamados/views.py:1246-1255` | Sim | Lado colaborador, mensagens DP do chamado |
| Marcar lidos em lote, `app/chamados/views.py:1258-1270` | GET sem dados retorna zero | Lado colaborador, IDs recebidos no POST |
| API de mensagens, `app/api/views.py:960-1032` | Sim | Lado colaborador, chamados que ele pode acessar |

A Resolver não deve usar o GET do modal da Central. A lista e a gaveta continuam sem DML, inclusive quando existem mensagens não lidas. `app/chamados/views_resolver.py:242-370`, `app/chamados/tests/test_lista_resolver_lavrada.py:319`.

### Efeito da leitura

- Na lista Resolver, a leitura da mensagem não equivale a validar uma resposta, mudar de lado ou encerrar o caso. `app/chamados/services/resolver.py:168-178,209-263`.
- A fotografia não armazena o carimbo `lido_dp_em`. `app/chamados/models.py:5625-5654`.
- Na próxima leitura da Central detalhada, desaparece o destaque correspondente às mensagens marcadas. O resumo continua agrupando pelos verbos. `app/chamados/services/painel.py:362-370,397-400,449-505`.
- A operação é idempotente porque o escritor atual atualiza somente carimbos ainda nulos. `app/chamados/services/nota.py:126-133`.

As portas antigas conservam seu comportamento. A obra CHAMADOS-NAO-LIDO-FORA-DA-TELA mantém a responsabilidade pelas leituras do lado colaborador. `app/docs/BACKLOG.md:3044`.

## A.5. Telefone

A Central usa `Colaborador.telefone`, com link `tel:` e interrupção da propagação do clique da linha. `app/colaboradores/models.py:339`, `app/templates/chamados/partials/_lista_chamados.html:57`, `app/templates/chamados/partials/_lista_resumo.html:39`.

Na gaveta, aproveitar o colaborador já carregado. Exibir o atalho somente quando houver telefone no cadastro, seguindo o mesmo formato da Central. Sem telefone, omitir o controle. `app/chamados/views_resolver.py:310`, `app/templates/chamados/partials/_resolver_pessoa.html:110-147`.

## A.6. Cobrar todos e a cura dos dois cliques

### Seleção

A massa e a cobrança individual possuem diferenças expressas nas portas atuais.

| Condição | Massa | Individual |
|---|---|---|
| Gerir chamados e área | Exige | Exige |
| Chamado vivo, verbo Cobrar | Exige | Porta atual não exige |
| Competência exportada ou paga fora | Exclui | Recusa |
| Sem data | Exclui | Admite |
| Unidade do envio | Uma pessoa | Uma pessoa |
| Limite diário | Por pessoa | Por pessoa |

Fontes: `app/chamados/views_cobrar.py:24-65,76-155`, `app/chamados/services/cobranca_folha.py:39-82`.

**Decisão técnica:** conservar `cobrar_massa` como função única da regra de seleção, prévia e envio, recebendo opcionalmente o recorte produzido no servidor pela Resolver. A Central continua fornecendo seu queryset atual. A Resolver fornece os IDs dos casos de Cobrar após todos os filtros, antes do agrupamento por pessoa e da paginação. `app/chamados/views_cobrar.py:69-129`, `app/chamados/services/resolver.py:95-102,168-196`.

A função comum:

1. Recebe somente chamados do universo escolhido.
2. Confere ao vivo VIVOS, verbo Cobrar, autorização de área e `muda_a_folha`.
3. Escolhe um chamado por colaborador segundo a ordem atual.
4. Consulta as cobranças do dia, reservas e disponibilidade de push. [nao verificado]
5. Devolve a prévia sem escrita nem envio.
6. Na confirmação, repete as verificações vivas sobre o universo anunciado e autorizado. Pessoa nova exige outra prévia.

Fontes: `app/chamados/views_cobrar.py:84-155`, `app/chamados/services/cobranca_folha.py:39-82`, `app/chamados/services/verbos.py:30-61`.

A confirmação leva o recorte e as identidades anunciadas autenticadas pelo servidor. O cliente não escolhe IDs de pessoas por conta própria. O botão Cobrar todos considera todas as páginas do recorte. `app/docs/LEIS-UI.md:12-43`, `app/docs/CORTES.md:2934`.

A Resolver exclui entregues na apresentação da lista. A Central também contabiliza as exclusões na prévia. A comparação obrigatória é do conjunto elegível ao envio e dos respectivos destinatários. Quando a fonte F4 permitir apresentar o universo anterior à exclusão, usar esse mesmo universo para discriminar os motivos. `app/chamados/services/resolver.py:168-178`, `app/chamados/views_cobrar.py:108-129`.

A implementação do leitor de candidatos preparados depende de x_5. A conferência viva restrita pode reutilizar `particionar_verbos` sobre queryset reduzido. A fonte de reconstrução da tabela possui trabalho adicional e fica fora dessa conferência. `app/chamados/services/lista_resolver_lavrada.py:121-134`, `app/chamados/services/verbos.py:30-61`.

### Concorrência e resposta perdida

O defeito atual ocorre nas duas portas. Ambas verificam a cobrança anterior, enviam o push e só depois gravam a nota. `app/chamados/views_cobrar.py:44-65,130-148`.

A chave da nota é específica do chamado e do tipo de evento. Individual e massa utilizam tipos diferentes. Ela não fecha a janela de concorrência da cobrança. `app/chamados/services/nota.py:49-50,62-111`.

**Decisão: reserva persistida por pessoa e dia local usando a auditoria existente.**

| Momento | Operação |
|---|---|
| Antes do push | Transação própria, trava de pessoa por `PerguntaDisputa.trava_do_colaborador`, releitura da elegibilidade, da nota legada e das reservas | [nao verificado]
| Reserva | Evento estrito `cobranca_reserva`, modelo Colaborador, objeto PK da pessoa, dia da tentativa e chamado selecionado |
| Commit | Confirma a reserva antes de qualquer envio externo | [nao verificado]
| Push | Executado uma vez pelo dono da reserva | [nao verificado]
| Resultado confirmado | Registra resultado associado à reserva e a nota de cobrança pelo escritor existente |
| Resultado perdido ou incerto | Conserva a reserva, informa tentativa incerta e impede novo envio no dia |
| Não envio comprovado | Desfecho explícito de não envio, permitindo tentativa posterior legítima |
| Falha ao reservar | Zero push | [nao verificado]

Molde da trava: `app/chamados/models.py:3237-3246,3294-3319`. Molde da transação própria: `app/chamados/services/lista_resolver_lavrada.py:405`. Escritor estrito: `app/core/observ.py:94-153`.

A consulta da reserva independe de chamado, tela, autor e modalidade. O argumento `unica=True` da auditoria considera também a autoria e, sozinho, não garante essa identidade. A exclusão concorrente vem da mesma trava de pessoa nas duas modalidades. `app/core/observ.py:104-108,138-151`.

O caso de sem token pode ser identificado antes do envio. Uma resposta estrutural que comprova token inválido permite registrar não envio. Falhas genéricas e perda de comunicação conservam a possibilidade de que o push tenha chegado. `app/chamados/fcm_utils.py:20-26,85-106`.

A nota `[COBRANCA]` representa sucesso confirmado. Resultado incerto recebe contagem própria, descontada dos próximos destinatários elegíveis. A Central mantém o mesmo botão e as mesmas permissões, com a mensagem de resultado ampliada para dizer a verdade sobre a reserva. `app/templates/chamados/painel_gestao.html:68-81`, `app/templates/chamados/partials/_js_cobranca.html:51-62`.

Essa garantia é de **evitar outro envio diante de resultado incerto**. Garantia de confirmação de entrega exatamente uma vez pelo serviço externo ainda está [nao verificado].

## A.7. Mais e Regularizar batidas

O montador novo deve acrescentar as ofertas à gaveta pelo contexto vivo do caso, empregando os predicados e guardas das portas atuais. `app/chamados/services/resolver_caso.py:300-371`, `app/docs/LEIS-UI.md:21-43`.

| Ato | Quando aparece e quem pode | Porta e devolutiva |
|---|---|---|
| Reenviar questionário | Gestor, com gerir chamados ou autorização de área. Disputa aberta própria, respostas corrigíveis ou perguntas mudas vivas para recobrar. | `app/chamados/views.py:1503-1607`. Reusar `_responder`, `:1531-1538`, com a PK e contagem anunciadas. |
| Reabrir pela TI | Staff/admin_ti, área, disputa fechada própria elegível, motivo, justificativa mínima de 20 caracteres, vínculo que permite e limite de reaberturas disponível. | `app/chamados/services/fio.py:937-970`, `app/chamados/services/acoes_disputa.py:265-342`, `app/chamados/models.py:2637-2701`. |
| Perguntar ao colaborador | Gestor, com órfãos regularizáveis pelo juiz atual. A operação abrange os órfãos elegíveis da pessoa. | `app/chamados/services/fio.py:928-930`, `app/chamados/services/acoes_disputa.py:241-262`, `app/chamados/services/disputa_emissao.py:845-894,1148-1217`. |
| Regularizar disputa | Gestor e área, disputa aberta associada, resolução escrita, ausência de pergunta viva muda e materialização alcançável. | `app/chamados/services/fio.py:1050-1104`, `app/chamados/services/materializacao.py:2450-2458,2504-2574`. |
| Conferir data | Gerir chamados, divergência ainda não conferida, situação aceita pela porta e justificativa escrita. | `app/chamados/views.py:1412-1439`, `app/chamados/services/validacao.py:1131-1191`. Já devolve `resposta_acao`. |
| Aplicar hora escrita | Gestor e área. Proposta vigente de conversa, hora compatível com marco faltante e aceita pela porta. | `app/chamados/services/fio.py:952-954`, `app/chamados/services/acoes_disputa.py:13-16`, `app/chamados/services/declaracao_texto.py:623-754`. |
| Encerrar disputa | Staff/admin_ti, disputa própria, motivo e perguntas mudas vivas escolhidas. | `app/chamado

[truncado em 20000 de 80380 caracteres]

## 27/12 21:41 · sessao cf5893947bf3 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | cabe em 62 de produto: sim, 61 | testes 99 | proximo: construir o pedido inteiro | onde: app/chamados/services/fio.py:1248

A conta é de construção proposta. A contagem efetiva do diff e os resultados dos testes estão [nao verificado]. [nao verificado]

## 1. Conta de produto

### Rota (b) de x_3, reduzida de 53 para 47 linhas

| Alteração | Entram |
|---|---:|
| Serviço próprio com os três emissores, UUID, relógio de emissão e sinal síncrono. `app/chamados/models.py:1887-1909` | 26 |
| Imports de topo nos 12 arquivos chamadores | 12 |
| Correção dos imports mistos. `app/chamados/veredito_lavrado.py:248`, `app/chamados/services/fio.py:1251`, `app/chamados/signals.py:294` | 3 |
| Substituição da chamada por `_modelos`. `app/chamados/services/fio.py:2012` | 1 |
| Import do escritor e ligação síncrona. `app/chamados/signals.py:9`, `app/chamados/apps.py:8-10` | 2 |
| Carimbos dos avisos sem novas leituras do relógio do ato. `app/ponto/portas/celula.py:406,1730,1814` | 3 |
| **Subtotal** | **47** |

As 26 linhas do serviço compreendem três imports, uma declaração de `Signal`, oito linhas em branco, quatro do primeiro emissor, oito do emissor coletivo e três do emissor de pergunta, descontada uma linha em branco na transição dos imports. Preservar os corpos de `app/chamados/models.py:1887-1909`.

A ligação cabe em duas linhas, importando o módulo escritor e usando `sinal_aviso.connect(lambda sender, signal, **kwargs: L.emitir_aviso_resolver(**kwargs), weak=False, dispatch_uid='aviso_resolver')`. O escritor conserva seus dois savepoints e registros de falha. `app/chamados/services/lista_resolver_lavrada.py:370-402`.

### Complementos que faltavam

| Linha que entra | Produto |
|---|---:|
| Trava em `aparar_motivo_respondido`. `app/chamados/models.py:2471` | 1 |
| Trava em `anotar_contexto`. `app/chamados/models.py:2641` | 1 |
| Trava em `renovar_contexto`. `app/chamados/models.py:2660` | 1 |
| Carregar a célula junto ao colaborador. `app/chamados/services/feriado_reavaliar.py:24` | 1 |
| Guarda do pre-save para vinculação da célula sem escrita de status. `app/chamados/signals.py:207` | 1 |
| Copiar o status da instância para `_b5_status_antes`. Mesmo local | 1 |
| Retornar dessa guarda. Mesmo local | 1 |
| Corrigir a descrição do custo da porta. `app/chamados/services/vinculos.py:39` | 1 |
| Importar as duas autoridades de vigência. `app/escala/alimentacao.py:207,227` | 1 |
| Substituir o predicado repetido. `app/chamados/services/lista_resolver_lavrada.py:431` | 1 |
| Acrescentar parâmetro `anterior=None`. `app/chamados/services/fio.py:1248` | 1 |
| Consultar alcance anterior somente se o parâmetro estiver ausente. `app/chamados/services/fio.py:1256` | 1 |
| Capturar alcance anterior de `ex` em memória. `app/chamados/models.py:3658` | 1 |
| Passar a captura ao escritor. `app/chamados/models.py:3701` | 1 |
| **Complementos** | **14** |

**47 + 14 = 61. Sobra uma linha de produto.** A conta considera as retiradas dos imports tardios a custo zero, conforme o critério fornecido em x_1.

## 2. As 40 consultas excedentes

O teste prepara 20 chamados vivos sem célula e cobra até 15 consultas adicionais por chamado. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:220,236-257`.

| Origem | Por vivo | 20 vivos |
|---|---:|---:|
| Busca da célula para religar. `app/chamados/rejuncao.py:88-89` | 1 | 20 |
| Porta de vinculação, incluindo travas e save. `app/chamados/tests/test_porta_vinculos.py:75-81` | 6 | 120 |
| SAVEPOINT, INSERT e RELEASE do aviso. `app/chamados/services/lista_resolver_lavrada.py:380-389` | 3 | 60 |
| Carga diferida de `ch.celula`. `app/chamados/juizes.py:103-104`, `app/chamados/services/feriado_reavaliar.py:24,31` | 1 | 20 |
| Seis cargas da precedência. `app/ponto/precedencia.py:349-402` | 6 | 120 |
| **Total** | **17** | **340** |

Reconstrução estática do custo: 280 consultas anteriores, mais 60 dos avisos, menos 20 de folga existente, resultando nas 40 excedentes. A confirmação por SQL individual está [nao verificado].

A cura elimina duas consultas por vivo:

- `select_related('colaborador', 'celula')` elimina a carga diferida. `app/chamados/services/feriado_reavaliar.py:24`.
- Após as guardas de criação e `raw`, se `update_fields` contém `celula` e omite `status_local`, o pre-save copia o status da instância e retorna. Elimina a leitura redundante do status em vinculação. `app/chamados/signals.py:202-218`.

Resultado previsto: **340 − 40 = 300**. Preservar os avisos individuais e o isolamento da falha de cada INSERT ou UPDATE, expressamente cobrados em `app/chamados/tests/test_porta_vinculos.py:160-192`. Medição [nao verificado].

## 3. Sobre retirar escritores com a F4 no ar

A F4 descrita no pedido é uma outra cópia, cuja implementação não está demonstrada nesta árvore. Aqui, ambos os comandos ainda estão declarados fora da grade. `app/config/crons.py:845-852`.

Considerando os receivers e a reconstrução decenal informados:

- Batidas anotadas, retratadas ou apagadas ainda precisam do aviso imediato, pois são fatos externos à Resolver. `app/ponto/registro_batida.py:388,461`.
- Geração, edição, permuta, reversão, emissão do fato e insumos da célula precisam conservar a cobertura. Incluem escritas em lote e atos externos à Resolver. `app/ponto/portas/celula.py:406,810,1401,1482,1604,1730,1758,1814,2125`.
- Descarimbo e decisões em lote, relavra coletiva e retratação para canônica precisam de aviso explícito, inclusive dos alcances anteriores. `app/chamados/models.py:4150,5385`, `app/chamados/veredito_lavrado.py:255`, `app/chamados/services/fio.py:1259-1263,2012`.
- Os avisos dos saves de chamado, disputa e pergunta são candidatos à unificação com a F4, mediante prova de cobertura integral dos campos, origens e alcances. `app/chamados/signals.py:132-139,215-216,294-303`, `app/chamados/models.py:340`, `app/chamados/services/arquivo.py:176,218`.

A equivalência dos receivers da F4 está [nao verificado]. Como o conserto cabe, nenhuma retirada de cobertura é necessária.

## 4. PEDIDO INTEIRO

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2 de 4, segundo conserto.

APETITE: uma passada, até 62 linhas de produto, contando as que entram, incluindo substituições. Previsão de 61 de produto e 99 de teste. Excedente exclusivamente de teste vai ao RELATO, conforme x_1 item 4. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: saída fecha turno, grava o fato da célula e avisa a tabela pronta na mesma transação. `app/ponto/nucleo.py:61-97`.

ARQUIVOS

Produto:

- `app/chamados/services/avisos_resolver.py` — novo, origem em `app/chamados/models.py:1887-1909`.
- `app/chamados/models.py:1887,2471,2641,2660,3658,3701`.
- `app/chamados/signals.py:135,202,215,294`.
- `app/chamados/veredito_lavrado.py:248,297`.
- `app/chamados/services/fio.py:1251-1263,2012`.
- `app/chamados/services/relavra_via.py:128`.
- `app/chamados/services/arquivo.py:172,215`.
- `app/chamados/services/validacao.py:1177`.
- `app/chamados/services/vinculos.py:39,90,104`.
- `app/chamados/services/contexto.py:79,107,132,170`.
- `app/chamados/services/texto.py:37`.
- `app/chamados/services/lista_resolver_lavrada.py:431`.
- `app/chamados/services/feriado_reavaliar.py:24`.
- `app/ponto/portas/celula.py:405,809,1400,1481,1603,1688,1730,1753,1814,2122`.
- `app/ponto/registro_batida.py:388,461`.

Testes, com inclusões previstas e justificativa: [nao verificado]

| Arquivo | Linhas | Ajuste |
|---|---:|---|
| `app/chamados/tests/e4_apoio.py:8-57` | 7 | Dublês nos carregadores compartilhados, preservando os explícitos |
| `app/ponto/tests/test_cadastro_futuro_c5.py:84-91` | 2 | Carregador próprio |
| `app/ponto/tests/test_cadastro_futuro_c5b.py:74-80` | 2 | Carregador próprio |
| `app/ponto/tests/test_e3_nb_impressao_memoria.py:56-65` | 2 | Carregador próprio |
| `app/ponto/tests/test_juiz_unico_eventos.py:135-157` | 1 | Import real em ambiente sintético |
| `app/chamados/tests/duble_pergunta.py:45-50` | 1 | Veredito ausente |
| `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-525` | 2 | Célula e ambiente |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1005-1007` | 1 | Instante do evento |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:225,356,419` | 1 | Ambiente do aviso |
| `app/chamados/tests/test_os6_relogio_memoria.py:339-371` | 4 | Fotografia anterior e emissor sintético |
| `app/chamados/tests/test_e4_expand.py:335-344,387-411` | 8 | Atomic da reversão e captura do reuso |
| `app/chamados/tests/test_avisos_resolver.py:33,373` | 9 | Patch efetivo e RED de alcance |
| `app/chamados/tests/test_e1_v15g_portas.py:119,123,194,200` | 4 | Atomic exterior |
| `app/chamados/tests/test_e4c_f5_duble_conforme.py:34` | 1 | Igualdade de 76 asserts |
| `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:859-871` | 3 | Aceitar atribuição e retorno correspondente |
| `app/chamados/tests/test_c20_juiz3_outbox.py:179-194` | 8 | Cobranças SQL independentes |
| `app/ponto/tests/test_selo_chokepoint_escrita.py:343-595` | 26 | Separar triplas exatas dos avisos |
| `app/chamados/tests/test_porta_vinculos.py:75-87,375-393` | 10 | Novo custo exato e RED de status obsoleto |
| `app/chamados/tests/test_e4b_classe_e_memoria.py:344` | 1 | Preservar dublê explícito |
| `app/chamados/tests/test_raiz_disputa_costura.py:99-109` | 1 | Preservar emissores explícitos |
| `app/ponto/tests/test_resolver_passa_na_frente.py:168-222` | 1 | Proteger carregador e derivados |
| `app/chamados/tests/test_avisos_resolver_chamados.py:401-428` | 4 | Transporte síncrono e unicidade |
| **Total previsto** | **99** | Diff efetivo [nao verificado] |

leitores:
- `app/ponto/nucleo.py:61-97` — fato do turno.
- `app/chamados/juizes.py:90-112` — dia do fato.
- `app/escala/alimentacao.py:207-237` — vigência.
- `bin/import_tardio_contra_o_ar.py:64-82,168-203` — trava do pouso.

escritores:
- `app/chamados/services/lista_resolver_lavrada.py:370-402` — único escritor do aviso.
- `app/ponto/portas/celula.py:1753-1758` — fato da célula.
- `app/chamados/services/fio.py:1248-1267` — costura.
- Todos os chamadores enumerados em ARQUIVOS conservam sua emissão.

decisoes:
- **D1.** Transferir os emissores e ligar o escritor pelo sinal síncrono no `ready` existente. Preservar UUID, alcance, atomicidade e falhas registradas. Retirar todos os imports tardios dos avisos. `app/chamados/models.py:1887-1909`, `app/chamados/apps.py:8-10`.
- **D2.** Receber o carimbo disponível ou utilizar o relógio próprio da emissão quando `agora=None`. `app/ponto/portas/celula.py:406,1730,1814`.
- **D3.** Inserir as três travas antes do save, com colaborador, disputa, chamado-pai e universo aberto. Preservar no-op sem consulta. `app/chamados/models.py:2471,2641,2660,3274-3296`.
- **D4.** Eliminar as duas consultas por vivo descritas no item 2. Cobrar 300 no E2, oito na porta de vinculação e conservar o delta dois dos campos diferidos. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:257`, `app/chamados/tests/test_porta_vinculos.py:375-393`.
- **D5.** Usar `q_vinculo_cobre_a_data(dia) | (q_sem_vigencia_declarada() & Q(data_inicio__lte=dia))`. Conserva inclusive os cadastros testemunhados sem vigência declarada. `app/chamados/services/lista_resolver_lavrada.py:431`, `app/escala/alimentacao.py:207-237`.
- **D6.** Capturar os campos anteriores do reuso sob a trava, antes da mutação, e passá-los a `salvar_costura`. Conservar a consulta anterior dos demais chamadores. `app/chamados/models.py:3654-3658,3701`, `app/chamados/services/fio.py:1248-1263`.
- **D7.** Adequar carregadores e dublês conforme a tabela, preservando suas cobranças e fronteiras de isolamento. `app/chamados/tests/e4_apoio.py:8-57`.
- **D8.** Cobrar cada tripla SAVEPOINT/INSERT/RELEASE do aviso, com o mesmo identificador de savepoint, separadamente do SQL original. Fixar a quantidade esperada por cenário após a medição focal. Manter tetos, callbacks e C12. `app/ponto/tests/test_selo_chokepoint_escrita.py:343-405`, `app/chamados/tests/test_e4b_c12_uma_entrada.py:22-47`.
- **D9.** Corrigir os selos estruturais e de atomicidade sem retirar asserts. `app/chamados/tests/test_e1_v15g_portas.py:119,123,194,200`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:34`, `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:859-871`.

RED:

- **120 erros Ponto:** 81 cadastro futuro, 17 juiz único, 10 justificativas C10/C13/C14, oito E4b C5, dois razão sobra e dois reversão exportada — D1/D7. Distribuição de x_3; rastros individuais ausentes [nao verificado].
- **59 falhas da catraca** — D2. Todos os mutantes existentes continuam mordendo. `app/ponto/tests/test_cadastro_futuro_c5e.py:373-386,586-649`.
- **Oito OS6** — D1/D7. Conservar fato `(12, dia)`, rollback, repetição e zero engolidos indevidos. `app/ponto/tests/test_os6_turno_aberto_saida.py:103-124,569,666-668`.
- **Sete SQL Ponto** — D8: quatro cenários de furos, gravação de estado, gate da premissa e fronteira. Plantar aviso duplicado e SELECT adicional, ambos devem cair. `app/ponto/tests/test_selo_chokepoint_escrita.py:435-440,468-472,509-552,587-595`. Quantidade individual de avisos [nao verificado].
- **Chamados, C11 reuso e reaponte histórico** — D6/D7. Plantar consulta no reuso, perda do destino anterior e evento antes do save. `app/chamados/tests/test_e4_expand.py:387-411`, `app/chamados/tests/test_os6_relogio_memoria.py:339-380`.
- **S2 resposta anterior** — D7. `app/chamados/tests/test_os6_relogio_memoria.py:417`.
- **C20 custo 5 contra 2** — D8. Cobrar dois SQL originais e uma tripla do aviso somente quando fecha. `app/chamados/tests/test_c20_juiz3_outbox.py:179-194`.
- **E2 340 contra 300** — D4. Plantar novamente cada consulta eliminada e confirmar a regressão. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:236-257`.
- **P3 e P4** — D9. Positivos exigem profundidade mínima `ent+2`; remover o atomic exterior de cada porta deve derrubar sua própria prova. `app/chamados/tests/test_e1_v15g_portas.py:119-123,194-200`.
- **Deus-objeto** — D1. `app/chamados/tests/test_contract_deus_objeto.py:19-28`.
- **Disputa** — D3. Retirar cada uma das três travas isoladamente. `app/chamados/tests/test_e1_v9.py:532-552`.
- **Contagem de asserts e selo par ato/coluna** — D9. Preservar os 76 asserts e a cobrança de `**outros` no UPDATE cujo resultado é devolvido. `app/chamados/tests/test_e4c_f5_duble_conforme.py:34,88-98`, `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:859-871`.
- **C11 reversão** — D7. Cobrar ordem UPDATE do DNA, aviso, evento com `avisar=False`, dentro do atomic. Plantar retirada, antecipação e deslocamento do evento. `app/chamados/tests/test_e4_expand.py:335-344`.
- **Escala, duas quedas** — D5/D7. Plantar vigência duplicada e verificar a guarda L3. `app/escala/tests/test_contract_juiz_escala.py:370-381`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50,181`.
- **Import tardio e transporte** — D1. Plantar import tardio de símbolo novo, desligar o receptor, mover o aviso para `on_commit` e simular falha de INSERT. `bin/import_tardio_contra_o_ar.py:168-203`, `app/chamados/tests/test_avisos_resolver.py:61-130`, `app/chamados/tests/test_avisos_resolver_chamados.py:401-428`.

perguntas de lei: 0

PROIBIDO: py_compile, criar `__pycache__`, `except` que engula erro, afrouxar ou pular teste, retirar cobrança, alterar selos C12, subir teto de consulta ou de relógio, rodar suite ou migrate, commit. [nao verificado]

ENTREGA: conta final das inclusões, REDs e mutantes individualizados, SQL dos sete contratos e do E2, prova da trava do import tardio, código guardado. A leitura do verificador abre somente com os vizinhos verdes na pista. Passar exclusivamente a previsão de linhas de teste vira registro no RELATO, conforme x_1 item 4. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado.

_7694 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
