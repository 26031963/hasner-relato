# CODEX-ESTADO

> Ultima resposta processada: **24/12/2026 00:27** · publicado em **24/12/2026 00:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 24/12 00:27 · sessao 4d03116a37a8 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | escala do contrato assinado [nao verificado] | proximo: conferir e rodar a sonda | onde: app/escala/models.py:1007

```python
import sys


def sonda_lote_2():
    import json
    from collections import defaultdict
    from datetime import date, datetime, time, timedelta
    from decimal import Decimal
    from pathlib import PurePath
    from traceback import extract_tb

    from django.db import connection, transaction
    from django.db.models import Q
    from django.db.models.functions import Length
    from django.utils import timezone
    from django_tenants.utils import schema_context

    from colaboradores.models import Colaborador
    from core.models import LogAuditoria, ParametroSistema
    from core.regua_cct import REGUA_LEGAL, _aplicacao_vigente
    from escala.alimentacao import celulas_do_periodo, vinculo_do_dia
    from escala.models import EscalaColaborador, TipoEscala
    from escala.utils import minutos_previstos_do_dia
    from ponto.janelas import corte_da_empresa, janela_atual
    from ponto.juiz_batida import periodos_do_dia
    from ponto.models import Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, Justificativa
    from ponto.motor_calculo_v2 import (
        TOLERANCIA_CONFORMIDADE_DIA, TOLERANCIA_CONFORMIDADE_MIN,
        TOLERANCIA_HE_MIN_DIA, TOLERANCIA_INTRA_MIN,
    )
    from ponto.services.dia_pago import CAMPOS
    from ponto.services.he_pendente_lavrado import ler as ler_he_lavrada
    from ponto.turnos import (
        dia_das_batidas, dias_da_ausencia, dias_das_batidas_identificadas,
        marcacoes_cruas_por_dia,
    )

    casos = (
        (1023, "2026-11-06", "2026-11-06"),
        (879, "2026-10-16", "2026-10-18"),
        (211, "2026-09-03", "2026-09-04"),
        (789, "2026-10-11", "2026-10-11"),
        (428, "2026-09-25", "2026-09-25"),
        (507, "2026-10-02", "2026-10-02"),
    )
    um_dia = timedelta(days=1)
    tolerancias_cct = "tolerancia_marcacao_min tolerancia_dia_min"
    tolerancias_v2 = {
        "conformidade_por_ponta_min": TOLERANCIA_CONFORMIDADE_MIN,
        "conformidade_por_dia_min": TOLERANCIA_CONFORMIDADE_DIA,
        "he_por_dia_min": TOLERANCIA_HE_MIN_DIA,
        "intra_min": TOLERANCIA_INTRA_MIN,
    }

    def campos(obj, nomes):
        if obj is None:
            return None
        if isinstance(obj, dict):
            return {k: obj[k] for k in nomes.split() if k in obj}
        return {k: getattr(obj, k) for k in nomes.split()}

    def tamanho(valor):
        return len(valor) if isinstance(valor, str) else None

    def serializar(valor):
        if isinstance(valor, datetime):
            if timezone.is_aware(valor):
                valor = timezone.localtime(valor)
            return valor.isoformat(sep=" ", timespec="microseconds")
        if isinstance(valor, time):
            return valor.isoformat(timespec="microseconds")
        if isinstance(valor, date):
            return valor.isoformat()
        if isinstance(valor, Decimal):
            return str(valor)
        raise TypeError("Tipo nao previsto na saida da sonda")

    def erro_seguro(rotulo, exc):
        quadro = extract_tb(exc.__traceback__)[-1]
        causa = exc.__cause__
        sqlstate = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        print(
            f"ERRO {rotulo} {type(exc).__name__} "
            f"em {PurePath(quadro.filename).name}:{quadro.lineno} "
            f"sqlstate={sqlstate or '-'} mensagem_tamanho={len(str(exc))}"
        )

    def foto_auditoria(valor):
        if not isinstance(valor, dict):
            return None
        foto = campos(
            valor, "estado origem minutos revogada_em minutos_na_revogacao "
            "tipo status data data_fim hora_ini hora_fim veredito via status_dia"
        )
        foto.update({
            f"{k}_tamanho": tamanho(valor[k])
            for k in ("motivo", "revogada_motivo") if k in valor
        })
        return foto

    def trilha(modelo, ids):
        por_objeto = defaultdict(list)
        linhas = (LogAuditoria.objects.filter(modelo=modelo, objeto_id__in=ids)
                  .annotate(descricao_tamanho=Length("descricao"))
                  .order_by("criado_em", "pk")
                  .values("pk", "objeto_id", "acao", "criado_em", "descricao_tamanho",
                          "valor_antes", "valor_depois"))
        for linha in linhas:
            antes = linha.pop("valor_antes")
            depois = linha.pop("valor_depois")
            por_objeto[linha["objeto_id"]].append({
                **linha, "antes": foto_auditoria(antes), "depois": foto_auditoria(depois)
            })
        return por_objeto

    def foto_celula(celula, tipo):
        if celula is None:
            return None
        dna = celula.dna
        ata = celula.ata
        resultado = campos(
            celula, "pk trabalha origem escala_geradora_id ausencia_id julgada_em "
            "status_dia veredito veredito_via veredito_em tem_entrada tem_saida insumos_em"
        )
        resultado["veredito_admin"] = celula.veredito if celula.veredito_via == "admin" else None
        resultado["status_rotulo_tamanho"] = tamanho(celula.status_rotulo)
        resultado["dna"] = None
        if isinstance(dna, dict):
            resultado["dna"] = {
                **campos(dna, "dna_versao vinculo_id tipo_escala_id tipo_ciclo minutos_jornada intervalo_livre"),
                "marcos": campos(dna.get("marcos"), "hi hf hii hfi hii2 hfi2"),
                "extra_declarada": campos(dna.get("extra_declarada"), "antes depois"),
                "lampadas": [
                    campos(luz, "chave tipo hora instante") for luz in dna.get("lampadas") or ()
                ],
            }
        resultado["ata"] = None
        if isinstance(ata, dict):
            periodos = periodos_do_dia(celula, tipo)
            resultado["ata"] = {
                **campos(ata, "tipo_dia minutos_previstos minutos_realizados sem_ancora "
                         "n_orfas n_missing n_celulas orfas cobertura_parcial periodo_parcial ausencia_efeito"),
                "lampadas": [
                    campos(luz, "tipo hora acesa luz tipo_real isencao dispensada")
                    for luz in ata.get("lampadas") or ()
                ],
                "razoes_orfas": [
                    campos(sobra, "hora instante batida_id razao escala_nao_descreve")
                    for sobra in ata.get("razoes_orfas") or ()
                ],
                "batida_sem_par": campos(ata.get("batida_sem_par"), "marco tipo motivo"),
                "periodos": {
                    **campos(periodos, "entrada saida em_aberto desalinhado nao_sei pausas_posicionais"),
                    "intervalo": campos(periodos["intervalo"], "inicio fim pausas minutos fonte "
                                       "cadastrado_min cadastrado_fonte indenizavel"),
                    "papeis": [
                        campos(papel, "chave tipo tipo_real instante_marco instante_luz "
                               "borda_externa tipo_divergente acesa")
                        for papel in periodos["papeis"]
                    ],
                    "porque_tamanho": tamanho(periodos.get("porque")),
                    "perguntas_tamanhos": [tamanho(p) for p in periodos["perguntas"]],
                },
            }
        return resultado

    def foto_escala(colab, dia, ec, celula, celulas, vinculos):
        if ec is None:
            return None
        tipo = ec.tipo_escala
        pausas = ec.pausas_do_dia(dia, celulas=celulas)
        dna = celula.dna if celula is not None and isinstance(celula.dna, dict) else {}
        tipo_gravado = dna.get("tipo_escala_id")
        return {
            **campos(ec, "pk data_inicio data_fim ativa data_ancora_colaborador "
                     "origem_ancora trabalha_em_feriado"),
            "tipo": campos(tipo, "pk tipo_ciclo tipo_base minutos_jornada data_ancora noturno "
                           "intervalo_modo intervalo_duracao_min intervalo_indenizavel permite_hora_extra "
                           "he_extra_antes_min he_extra_depois_min"),
            "marcos_cadastro_do_dia": tipo.marcos_do_dia(dia),
            "pausas_cadastro_do_dia": tipo.pausas_do_dia(dia),
            "pausas_declaradas_do_dia": pausas,
            "pausa_fixa_candidata_a_pre_assinalacao": (
                bool(pausas) and tipo.intervalo_modo == TipoEscala.INTERVALO_FIXO
                and not tipo.intervalo_indenizavel
            ),
            "extra_declarada_antes_depois_min": ec.extra_declarada_do_dia(dia, celulas=celulas),
            "previsto_da_jornada_min": minutos_previstos_do_dia(
                colab, dia, celulas=celulas, escalas=vinculos
            ),
            "tipo_do_dna_igual_ao_do_vinculo_vigente": (
                tipo_gravado == tipo.pk if tipo_gravado is not None else None
            ),
            "escala_do_contrato_assinado": "[nao verificado]",
        }

    def foto_cct(empresa, ec, dia, regua_ativa):
        regime = (empresa.regime_trabalhista or "").strip()
        sindicato, origem = None, "piso_legal"
        if regime == "cct":
            praca = ec.posto.praca if ec is not None else None
            sindicato, origem = _aplicacao_vigente(empresa, praca, dia)
        return {
            "data_consultada": dia,
            "origem_da_selecao": origem,
            "convencao_cadastrada": campos(sindicato, "pk cct_vigencia_inicio cct_vigencia_fim"),
            "convencao_pk_com_chave_atual_no_dia": (
                sindicato.pk if regua_ativa and sindicato is not None else None
            ),
            "tolerancias_cct_ou_piso": campos(
                sindicato if sindicato is not None else REGUA_LEGAL, tolerancias_cct
            ),
        }

    def colher(cid, inicio_nominal, fim_nominal, regua_ativa):
        ini, fim = inicio_nominal - um_dia, fim_nominal + um_dia
        dias = [ini + timedelta(days=i) for i in range((fim - ini).days + 1)]
        colab = Colaborador.objects.select_related("empresa").get(pk=cid)
        empresa = colab.empresa
        celulas = celulas_do_periodo([cid], ini, fim)
        vinculos = list(EscalaColaborador.objects.filter(colaborador_id=cid)
                        .select_related("tipo_escala", "posto__praca", "posto__municipio")
                        .order_by("-ativa", "-data_inicio"))

        justificativas = defaultdict(list)
        ancoras = set()
        for j in (Justificativa.objects.filter(colaborador_id=cid, data_turno__range=(ini, fim))
                  .annotate(descricao_tamanho=Length("descricao"),
                            motivo_rejeicao_tamanho=Length("motivo_rejeicao"))
                  .order_by("data_turno", "criado_em", "pk")):
            justificativas[j.data_turno].append(campos(
                j, "pk tipo status data_turno batida_entrada_id batida_gerada_id chamado_origem_id "
                "saida_informada aprovada_em criado_em atualizado_em "
                "descricao_tamanho motivo_rejeicao_tamanho"
            ))
            ancoras.update(pk for pk in (j.batida_entrada_id, j.batida_gerada_id) if pk is not None)

        dias_juiz = dia_das_batidas(cid, ini, fim)
        dias_exibicao = {
            b.pk: dia for dia, marcas in marcacoes_cruas_por_dia(cid, ini, fim).items() for b in marcas
        }
        limite_ini = timezone.make_aware(datetime.combine(ini, time.min))
        limite_fim = timezone.make_aware(datetime.combine(fim + um_dia, time.min))
        ids_de_borda = {pk for pk, dia in dias_juiz.items() if ini <= dia <= fim}
        batidas = list(Batida.objects.filter(colaborador_id=cid).filter(
            Q(timestamp__gte=limite_ini, timestamp__lt=limite_fim)
            | Q(pk__in=ids_de_borda | dias_exibicao.keys() | ancoras)
        ).annotate(justificativa_tamanho=Length("justificativa")).order_by("timestamp", "pk"))
        extras = [b for b in batidas if b.pk not in dias_juiz and b.retratada_em is None]
        if extras:
            dias_juiz.update(dias_das_batidas_identificadas(extras))

        universo_he = DecisaoHE.objects.filter(colaborador_id=cid, data__range=(ini, fim))
        vigentes = set(DecisaoHE.objects.vigentes().filter(
            colaborador_id=cid, data__range=(ini, fim)
        ).values_list("pk", flat=True))
        logs_he = trilha("DecisaoHE", universo_he.values_list("pk", flat=True))
        decisoes = defaultdict(list)
        for h in (universo_he.annotate(motivo_tamanho=Length("motivo"),
                                        revogada_motivo_tamanho=Length("revogada_motivo"))
                  .order_by("data", "pk")):
            decisoes[h.data].append({
                **campos(h, "pk estado origem minutos_na_decisao decidida_em atualizada_em "
                         "revogada_em minutos_na_revogacao motivo_tamanho revogada_motivo_tamanho"),
                "dia_alcance": h.data, "vigente": h.pk in vigentes,
                "historico": logs_he[h.pk],
            })

        ausencias = defaultdict(list)
        linhas_aus = (Ausencia.objects.filter(colaborador_id=cid, data__lte=fim)
                      .filter(Q(data__gte=ini) | Q(data_fim__gte=ini) |
                              Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))
                      .annotate(descricao_tamanho=Length("descricao")).order_by("data", "pk"))
        logs_aus = trilha("Ausencia", linhas_aus.values_list("pk", flat=True))
        for a in linhas_aus:
            foto = {
                **campos(a, "pk tipo status data data_fim minutos dias_corridos hora_ini hora_fim "
                         "hora_extra_100 chamado_origem_id criado_em atualizado_em aprovada_em descricao_tamanho"),
                "historico": logs_aus[a.pk],
            }
            for dia in dias_da_ausencia(a.tipo, a.data, a.data_fim, ini, fim):
                ausencias[dia].append(foto)

        janelas = {dia: janela_atual(dia, empresa) for dia in dias}
        competencias = {(final.year, final.month) for _, final in janelas.values()}
        pagos = defaultdict(list)
        for p in (DiaPago.objects.filter(colaborador_id=cid, data__range=(ini, fim))
                  .annotate(evento_origem_tamanho=Length("evento_origem"))
                  .order_by("data", "ano", "mes", "versao", "pk")):
            competencias.add((p.ano, p.mes))
            pagos[p.data].append({
                **campos(p, "pk data ano mes tipo versao versao_motor versao_dna "
                         "evento_origem_tamanho furo_apurado lavrado_em"),
                "rubricas": campos(p, " ".join(CAMPOS)),
                "detalhe_numerico": campos(p.detalhe, "falta_min credito_parcial_min "
                                           "o85_dia_sem_vinculo_min folga_feriado_min folga_sem_escala_min"),
            })

        mensais = [
            {
                "ano": ano, "mes": mes,
                "linhas": list(FechamentoMensal.objects.filter(colaborador_id=cid, ano=ano, mes=mes)
                               .order_by("pk").values(
                                   "pk", "status", *CAMPOS, "horas_extras", "dias_previstos",
                                   "dias_incertos", "turnos_abertos", "inconsistencias",
                                   "semanas_dsr_ok", "semanas_dsr_perdido", "previsto_em", "derivado_em"
                               )),
            }
            for ano, mes in sorted(competencias)
        ]
        retrato_por_dia = {}
        for inicio_comp, fim_comp in sorted(set(janelas.values())):
            retrato, carimbo = ler_he_lavrada(empresa, fim_comp.month, fim_comp.year)
            registros = {
                date.fromisoformat(r["data"]): r
                for pessoa in (retrato or {}).get("colabs", [])
                if pessoa["colab"] == cid for r in pessoa["dias"]
            }
            for dia in dias:
                if inicio_comp <= dia <= fim_comp:
                    r = registros.get(dia)
                    retrato_por_dia[dia] = {
                        "calculado_em": carimbo,
                        "linha": {
                            **campos(r, "estado minutos"),
                            "pontas": [
                                campos(p, "hora marco minutos sentido") for p in r.get("pontas", [])
                            ],
                        } if r is not None else None,
                    }

        fotos_diarias = []
        for dia in dias:
            celula = celulas.get((cid, dia))
            ec = vinculo_do_dia(cid, dia, vinculos, celulas=celulas)
            tipo = ec.tipo_escala if ec is not None else None
            inicio_comp, fim_comp = janelas[dia]
            fotos_diarias.append({
                "dia": dia, "alvo": inicio_nominal <= dia <= fim_nominal,
                "competencia_atual": f"{fim_comp.year:04d}-{fim_comp.month:02d}",
                "janela_competencia": [inicio_comp, fim_comp],
                "janela_he_em_vigencia_no_dia": bool(
                    empresa.janela_he_ativa and empresa.janela_he_desde and dia >= empresa.janela_he_desde
                ),
                "celula": foto_celula(celula, tipo),
                "vinculo": foto_escala(colab, dia, ec, celula, celulas, vinculos),
                "convencao": foto_cct(empresa, ec, dia, regua_ativa),
                "he_decisoes": decisoes[dia], "he_retrato_gravado": retrato_por_dia[dia],
                "ausencias": ausencias[dia], "justificativas": justificativas[dia],
                "dias_pagos": pagos[dia],
            })

        return {
            "pessoa": f"col{cid}", "alvo": [inicio_nominal, fim_nominal], "recorte": [ini, fim],
            "empresa": {
                **campos(empresa, "dia_inicio_competencia regime_trabalhista janela_he_ativa "
                         "janela_he_desde janela_he_piso_min janela_he_teto_min janela_he_saida_ativa "
                         "janela_he_saida_teto_min limite_decisao_he_min he_pendente_trava_export"),
                "corte_efetivo": corte_da_empresa(empresa),
                "regua_cct_ativa": regua_ativa,
                "tolerancias_v2_min": tolerancias_v2,
            },
            "batidas": [{
                **campos(b, "pk timestamp tipo origem retratada_em aprovada aprovada_em is_intervalo "
                         "escala_id justificativa_tamanho"),
                "retratada": b.retratada_em is not None,
                "dia_apuracao": dias_juiz.get(b.pk),
                "dia_exibicao_no_recorte": dias_exibicao.get(b.pk),
            } for b in batidas],
            "dias": fotos_diarias, "fechamentos_mensais": mensais,
        }

    tentados = erros = 0
    try:
        if connection.vendor != "postgresql" or connection.in_atomic_block or not connection.get_autocommit():
            print("ERRO abertura requer PostgreSQL e shell fora de transacao")
            erros += 1
            return
        with schema_context("juliani"), timezone.override(timezone.get_default_timezone()):
            with transaction.atomic(durable=True):
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SELECT current_database(), current_schema()")
                    if cursor.fetchone() != ("sombra", "juliani"):
                        print("ERRO abertura requer banco sombra e schema juliani")
                        erros += 1
                        return

                chave = ParametroSistema.objects.filter(chave="regua_cct_ativa", empresa__isnull=True).first()
                regua_ativa = bool(chave and (chave.valor or "").strip() == "1")
                for cid, inicio, fim in casos:
                    tentados += 1
                    try:
                        with transaction.atomic():
                            foto = colher(cid, date.fromisoformat(inicio), date.fromisoformat(fim),

[truncado em 20000 de 24821 caracteres]

## 24/12 00:25 · sessao d13cfa03c6d4 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | proximo: registrar o Laço e o aval, conferir a base e fechar o pedido antes do construtor | onde: CLAUDE.md:219 [nao verificado]

**1. Teto e saída.** O Laço apontou “falta teto escrito para a P3”. Ronald respondeu “uma ultima volta, teto escrito de 1” e “Vermelho ou bloqueio = encerra, codigo guardado, e a P4 nao abre”. Isso cabe na regra de apetite. O rito ainda pede registrar a decisão do Laço antes de abrir construtor. A P4 segue condicionada ao pouso da P3 e à medida por camada. `anexo:x_2_laco_jp9.md:1` `anexo:x_2_laco_jp9.md:20` `anexo:x_1_aval.txt:1` `CLAUDE.md:219` `CLAUDE.md:277` `anexo:x_4_contrato.txt:11` [nao verificado]

**2. Itens (1) e (2).** O V3 diz “PROIBIDO: mudar [...] os selos da P3”. O aval posterior autoriza o ajuste estritamente necessário para cumprir as duas ordens juntas: corrigir as declarações e os dois pontos do diagrama e inscrever o ponto cego como “limite conhecido, com destino ESMERIL-V2”. O P-2 preserva a cobrança sobre os demais pares e exige que o selo acuse inscrição obsoleta ou duplicada. A frase “Par novo que essa ligacao revelar”, no P-3, fica em fila de redação: vale para os caminhos autorizados de reabertura e status. Os quatro achados do selo do corte ficam em saldo. `anexo:x_4_contrato.txt:12` `anexo:x_1_aval.txt:1` `anexo:x_3_pedido.txt:3` `anexo:x_3_pedido.txt:11` `anexo:x_3_pedido.txt:15` `app/docs/LEIS.md:62`

**3. Rito.** Continuam devidos o RED evidenciado na base, os seis mutantes executados na certificação final, o verificador Codex da volta com triagem da sessão, a suíte inteira, a bateria de host e a leitura final independente. A inteira verde precede a leitura final. O `PRONTO` de x₃ só pede `git apply --check` para os mutantes: falta explicitar o resultado de cada execução e o teste que a matou. Também faltam no pedido a etapa de pré-verificação e os recortes de código exigidos no anexo do construtor. São passos da esteira antes de declarar pronto ou pousar, conforme o caso. `CLAUDE.md:22` `anexo:x_3_pedido.txt:23` `anexo:x_3_pedido.txt:36` `app/docs/CORTES.md:812` `app/docs/CORTES.md:925` `app/docs/CORTES.md:1113` `.claude/skills/cura-e-selos/SKILL.md:38` `.claude/skills/cura-e-selos/SKILL.md:50` `.claude/skills/suite-e-pistas/SKILL.md:22`

**4. Item (5).** Sim. REGISTRO-LIMPO e o acerto do selo da PISTA-PESO cumprem o aval em pousos próprios, com inteira, bateria de host e leitura final da árvore de cada pouso, além da prova específica de cada entrega. Se o merge tocar `bin/`, vale o recibo `APROVA-DIFF` da própria obra. A certificação efetiva de ambas fica [nao verificado]. `anexo:x_1_aval.txt:1` `anexo:x_2_laco_jp9.md:18` `.claude/skills/raias-e-pouso/SKILL.md:41` `.claude/skills/codex-e-agentes/SKILL.md:28`

**5. Referências e os 11 pares.** Na cópia, `abrir` chama `_renascer_por_premissa_viva`, que passa por `_dia_em_competencia_trancada` antes de chegar a `competencia_do_chamado`. O status delega ao lote, e `checar_fracionamento` chama `AgendamentoFerias(...).clean()`. Essas referências conferem. `app/chamados/models.py:1021` `app/chamados/models.py:1111` `app/chamados/models.py:1145` `app/ponto/status_dia.py:219` `app/ferias/services.py:330`

Na cópia, `gerar_diagrama.py:914` é comentário de saída. A leitura AST está em `:555`. As coordenadas do passivo, das composições e dos selos de x₃ na base `ad0b2387…` ficam [nao verificado]. O pedido exige a tabela que tornará os 11 pares auditáveis, mas ainda remete aos grupos do Laço. Antes do despacho, a fila é conferir na base os dois símbolos, o chamador e o argumento ou ramo de cada par, corrigir P-3/P-4 para apontar aos bloqueios de x₂ e P-5 para apontar ao saldo de x₂, e alinhar o RED do status e o R-1 à checagem prevista no P-1. A contagem de 180, a prova individual das 11 remoções e o impacto em produção ficam [nao verificado]. `app/core/management/commands/gerar_diagrama.py:555` `app/core/management/commands/gerar_diagrama.py:914` `anexo:x_2_laco_jp9.md:11` `anexo:x_2_laco_jp9.md:16` `anexo:x_3_pedido.txt:4` `anexo:x_3_pedido.txt:11` `anexo:x_3_pedido.txt:19` `anexo:x_3_pedido.txt:37`

## 24/12 00:18 · sessao 4d3b850b9390 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e conferir os REDs e mutantes | onde: app/colaboradores/services/estrutura.py:182

## Diferença entregue

- A entrada **Supervisão de campo** fica entre **Passe livre** e **Auditoria do sistema**. A página usa a casca escolhida pela aplicação. O quadro mostra pílulas por posto até 12 e por praça acima disso. Os cartões mostram postos, pessoas ativas e uma barra de carga. [app/templates/core/config/hub.html:14] [app/templates/core/config/supervisao_campo.html:1] [app/core/views_supervisao_campo.py:36]
- A gaveta abre pelo componente da casa. Busca, praça e visibilidade dos postos vazios definem a lista exibida e os IDs do botão de lote. O servidor confere esses IDs com os postos travados. Os avisos da página e da gaveta oferecem **Desfazer** pelo ID do ato. [app/templates/core/config/supervisao_campo.html:89] [app/core/views_supervisao_campo.py:97] [app/templates/core/config/partials/_supervisao_campo_gaveta.html:63] [app/colaboradores/services/estrutura.py:205]
- A porta de cadastro concentra atribuição, retirada e desfazer. Trava os postos em ordem de PK, reaproveita vínculos, grava a trilha estrita na transação e recusa a reversão inteira quando um posto do ato já mudou. Página, busca, gaveta e gravação usam `gerir_usuarios`. As três rotas de escrita aceitam POST com CSRF. [app/core/portas.py:459] [app/colaboradores/services/estrutura.py:159] [app/colaboradores/services/estrutura.py:239] [app/colaboradores/services/estrutura.py:298] [app/core/views_supervisao_campo.py:36] [app/core/views_supervisao_campo.py:80] [app/core/views_supervisao_campo.py:127] [app/core/views_supervisao_campo.py:151]
- Para o caso legado de vários vínculos ativos no mesmo posto, a leitura elege o elegível de maior PK. Quando uma gravação regulariza esse posto, a trilha registra o supervisor efetivo e o vínculo anterior eleito para restauração. A ocorrência desse estado em produção está [nao verificado]. [app/colaboradores/services/estrutura.py:141] [app/colaboradores/services/estrutura.py:267]
- **Caso de origem, 23/12 às 22h51.** Os 216 postos sem vínculo vão para o quadro por praça, inclusive os 34 sem pessoas. Depois de escolher o supervisor, o lote toma os postos soltos que os filtros deixam visíveis. O teste do quadro exige 20 praças com soma de 216. [x_1_aval.txt:3] [app/core/views_supervisao_campo.py:36] [app/core/views_supervisao_campo.py:97] [app/core/tests/test_supervisao_campo.py:72] [nao verificado]

## Verificação desta volta

`py_compile` passou nos seis arquivos Python alterados ou novos, com a saída do compilador recebida em memória. `git diff --check` passou para os arquivos rastreados e foi conferido também nos cinco novos. Os nove patches abaixo passaram individualmente em `git apply --check`, sobre a cópia desta volta. [app/colaboradores/services/estrutura.py:131] [app/core/views_supervisao_campo.py:1] [app/core/portas.py:459] [app/core/urls.py:44] [app/colaboradores/tests/test_porta_posto_supervisor.py:48] [app/core/tests/test_supervisao_campo.py:30] [nao verificado]

A execução dos 25 testes, os REDs e as mortes dos mutantes, as consultas efetivas, a espera entre conexões, a compilação Django dos templates e o comportamento no navegador estão [nao verificado]. A sessão ainda precisa regenerar `MAPA.md` e `ARQUITETURA.mmd`. [app/core/tests/test_selo_diagrama_do_codigo.py:44] [nao verificado]

## RED esperado por teste [nao verificado]

Cada linha descreve a alteração que deve fazer o teste falhar. Os IDs M1–M9 remetem aos patches completos abaixo. A execução está [nao verificado]. [nao verificado]

| Caso | Alteração que deve provocar o RED |
|---|---|
| Atribuir e repetir | Retirar a saída antecipada quando o vínculo ativo já é o esperado. A repetição passa a gerar trilha. [app/colaboradores/tests/test_porta_posto_supervisor.py:52] |
| Atribuir a praça | Gerar um ID de ato por linha de auditoria. As duas linhas deixam de compartilhar o ID devolvido. [app/colaboradores/tests/test_porta_posto_supervisor.py:65] |
| Lote que perdeu a validade | Retirar a recusa do lote quando a leitura encontra dono. O ato passa a gravar apesar da seleção vencida. [app/colaboradores/tests/test_porta_posto_supervisor.py:73] |
| Posto e colaborador inativos | Retirar a validação de posto ativo ou a de recebedor ativo. A respectiva recusa deixa de ocorrer. [app/colaboradores/tests/test_porta_posto_supervisor.py:80] |
| Tirar e repetir | M3 apaga a linha que o teste exige encontrar inativa. [app/colaboradores/tests/test_porta_posto_supervisor.py:91] | [nao verificado]
| Transferir e voltar | M2 deixa o dono antigo ativo. A tentativa de criar uma nova linha na volta também viola a exigência do PK original. [app/colaboradores/tests/test_porta_posto_supervisor.py:101] |
| Desfazer atribuição | Suprimir a aplicação do estado anterior. O posto continua atribuído. [app/colaboradores/tests/test_porta_posto_supervisor.py:111] |
| Desfazer lote | Restaurar só a primeira linha do ato. Sobra um posto atribuído. [app/colaboradores/tests/test_porta_posto_supervisor.py:119] |
| Desfazer retirada | Suprimir a reativação do vínculo anterior. O teste deixa de encontrar o PK original ativo. [app/colaboradores/tests/test_porta_posto_supervisor.py:126] | [nao verificado]
| Desfazer transferência | Restaurar sempre posto solto. O supervisor anterior deixa de voltar. [app/colaboradores/tests/test_porta_posto_supervisor.py:133] |
| Desfazer após mudança, mesmo com retorno ao dono | M5 ignora o ato posterior. A reversão antiga é aceita. [app/colaboradores/tests/test_porta_posto_supervisor.py:139] |
| Falha na segunda linha de trilha | M9 deixa a gravação fora da fronteira de rollback da trilha. Os vínculos e a primeira linha permanecem após a falha. [app/colaboradores/tests/test_porta_posto_supervisor.py:149] |
| Perfis, grupos e permissões | Acoplar uma alteração de perfil, grupo ou permissão a qualquer gesto. O retrato conferido após esse gesto difere. [app/colaboradores/tests/test_porta_posto_supervisor.py:164] |
| Consultas do lote | Substituir o `bulk_create` por uma gravação por vínculo. O total de consultas fora da trilha aumenta de 1 para 60 postos. [app/colaboradores/tests/test_porta_posto_supervisor.py:195] |
| Dois toques concorrentes | M1 retira a trava do posto. O teste exige observar a segunda conexão esperando pela primeira e encontrar um único dono ao final. [app/colaboradores/tests/test_porta_posto_supervisor.py:211] | [nao verificado]
| Entrada e duas cascas | Retirar o link ou fixar `base.html` na página. Falham respectivamente a posição no hub ou o render na casca do app. [app/core/tests/test_supervisao_campo.py:63] |
| 216 em 20 praças | Agrupar as pílulas por posto acima de 12. A distribuição esperada por praça deixa de aparecer. [app/core/tests/test_supervisao_campo.py:72] |
| Limiar de 12 e quadro vazio | Agrupar já com 12 ou renderizar o quadro vazio. Falha a condição correspondente. [app/core/tests/test_supervisao_campo.py:86] |
| Desligamento, férias e afastamento | M4 conserva o desligado como dono. Tratar férias ou afastamento como desligamento também falha no respectivo subcaso. [app/core/tests/test_supervisao_campo.py:95] |
| Permissão de leitura e escrita | M6 abre a escrita. Retirar a guarda de qualquer leitura também derruba o redirecionamento esperado. [app/core/tests/test_supervisao_campo.py:112] |
| POST, CSRF e desfazer pelo ID | Suprimir a restrição de método ou a proteção CSRF efetiva, ou exigir dados além do ID para desfazer. Falha a resposta esperada do respectivo gesto. [app/core/tests/test_supervisao_campo.py:129] |
| Nomes repetidos, vazios e filtros cumulativos | Suprimir a empresa, incluir vazios por padrão ou descartar busca ou praça. As pílulas exibidas deixam de coincidir com o recorte esperado. [app/core/tests/test_supervisao_campo.py:147] |
| Lote limitado ao recorte mostrado | M7 inclui alvos fora da busca ou com posto vazio escondido. O teste confere os IDs do HTML, os vínculos gravados e a ausência do botão quando acabam os alvos. [app/core/tests/test_supervisao_campo.py:162] | [nao verificado]
| Praça inicial | Ignorar a praça recebida, a maior carga ou o desempate alfabético. Falha a seleção correspondente. [app/core/tests/test_supervisao_campo.py:182] |
| Consultas da página e gaveta | M8 faz uma consulta por posto. Contar pessoas afastadas também altera a contagem esperada no cartão. [app/core/tests/test_supervisao_campo.py:194] |

## Mutantes conferidos com `git apply --check`

Aplique cada patch independentemente a partir da raiz da cópia.

**M1 · Retira `select_for_update` dos postos.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:211].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -203,5 +203,5 @@
         if not ids:
             raise SupervisaoRecusada('Escolha pelo menos um posto.')
-        postos = dict(Posto.objects.select_for_update().filter(pk__in=ids)
+        postos = dict(Posto.objects.filter(pk__in=ids)
                       .order_by('pk').values_list('pk', 'ativo'))
         if len(postos) != len(ids) or not all(postos.values()):
```

**M2 · Preserva o dono anterior na atribuição.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:101].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -275,5 +275,5 @@
             ativo = vinculo.supervisor_id == destino
             existe = existe or ativo
-            if vinculo.ativo != ativo:
+            if vinculo.ativo != ativo and (restaurando or ativo or destino is None):
                 vinculo.ativo = ativo
                 atualizar.append(vinculo)
```

**M3 · Apaga a linha na retirada.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:91].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -232,4 +232,7 @@
         if not mudancas:
             return None
+        if acao == _TIRAR_SUPERVISAO:
+            from colaboradores.models import PostoSupervisor
+            PostoSupervisor.objects.filter(posto_id__in=destinos, supervisor_id=supervisor_id).delete()
         ato = uuid4().hex
         _trilhar_supervisao(acao, ato, ato_anterior, ator, mudancas)
```

**M4 · Mantém o desligado como dono.** Caso que deve matar o mutante [app/core/tests/test_supervisao_campo.py:95].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -149,5 +149,4 @@
 
     vinculos = (PostoSupervisor.objects.filter(posto_id__in=postos_ids, posto__ativo=True, ativo=True)
-                .exclude(esta_desligado(filtro=True, relacao='supervisor'))
                 .select_related('supervisor').order_by('posto_id', '-pk'))
     donos = {}
```

**M5 · Ignora mudança posterior ao desfazer.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:139].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -238,13 +238,4 @@
 
 def _destinos_do_desfazer(eventos, donos):
-    from django.db.models import Max
-
-    from core.models import LogAuditoria
-
-    ultimos = dict(LogAuditoria.objects.filter(modelo='PostoSupervisor', objeto_id__in=eventos).order_by()
-                   .values('objeto_id').annotate(ultimo=Max('pk')).values_list('objeto_id', 'ultimo'))
-    if any(ultimos.get(pk) != evento.pk or donos.get(pk) != evento.valor_depois['supervisor']
-           for pk, evento in eventos.items()):
-        raise SupervisaoRecusada(_CONFLITO_DESFAZER)
     return {pk: evento.valor_antes['vinculo_ativo'] for pk, evento in eventos.items()}
 
```

**M6 · Retira a permissão da gravação.** Caso que deve matar o mutante [app/core/tests/test_supervisao_campo.py:112].

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -155,7 +155,4 @@
 @never_cache
 def gravar(request, operacao):
-    if not tem_acao(request.user, 'gerir_usuarios'):
-        return HttpResponseForbidden()
-
     dados = request.POST
     try:
```

**M7 · Envia todos os postos sem supervisor da praça, ignorando busca e visibilidade dos vazios.** Caso que deve matar o mutante [app/core/tests/test_supervisao_campo.py:162].

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -119,5 +119,6 @@
                    ('Sem supervisor', 'por', grupos['soltos']),
                    ('Com outro supervisor', 'por', grupos['outros'])],
-        'alvos_lote': [linha['posto'].pk for linha in grupos['soltos']] if praca else [],
+        'alvos_lote': [linha['posto'].pk for linha in linhas
+                       if linha['praca'] == praca and linha['dono'] is None] if praca else [],
     })
 
```

**M8 · Consulta pessoas ativas posto a posto.** Caso que deve matar o mutante [app/core/tests/test_supervisao_campo.py:194].

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -21,6 +21,7 @@
 def _postos():
     postos = list(Posto.objects.filter(ativo=True).select_related('empresa', 'praca')
-                 .annotate(pessoas=Count('colaboradores', filter=Q(colaboradores__situacao='ativo')))
                  .order_by('praca__nome', 'praca_id', 'nome', 'empresa__razao_social', 'pk'))
+    for posto in postos:
+        posto.pessoas = posto.colaboradores_ativos()
     donos = estrutura.donos_dos_postos([posto.pk for posto in postos])
     nomes = Counter(posto.nome.casefold() for posto in postos)
```

**M9 · Grava a trilha depois da transação do ato.** Caso que deve matar o mutante [app/colaboradores/tests/test_porta_posto_supervisor.py:149].

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -233,5 +233,5 @@
             return None
         ato = uuid4().hex
-        _trilhar_supervisao(acao, ato, ato_anterior, ator, mudancas)
+    _trilhar_supervisao(acao, ato, ato_anterior, ator, mudancas)
     return ato
 
```

## Quem mais lê

- O escopo de `supervisor_posto` consulta os vínculos ativos para decidir os postos visíveis. A agregação de furos por supervisor consulta os vínculos ativos para agrupar os resultados. [app/colaboradores/mixins.py:221] [app/escala/services/furos_diarios.py:139]
- A Auditoria do sistema lê os eventos gravados. O censo de portas reconhece `tem_acao` na própria view. Seu detector de trilha procura `registrar_log` no fonte da view, enquanto estes atos auditam na porta de serviço via `core.observ.evento`. [app/core/views.py:704] [app/core/portas_da_tela.py:85] [app/core/portas_da_tela.py:149] [app/colaboradores/services/estrutura.py:298]

## Textos novos da tela

- **Supervisão de campo**, **Novo supervisor**, **Escolher supervisor · {posto ou praça}**, **{N} postos sem supervisor**, **Nenhum supervisor com postos**, **{N} postos · {N} pessoas ativas** e **Carga em postos de {supervisor}**. As contagens têm singular. [app/templates/core/config/hub.html:15] [app/templates/core/config/supervisao_campo.html:9]
- **Buscar colaborador ativo**, **Digite mais letras para refinar a busca.**, **Nenhum colaborador ativo encontrado.** [app/templates/core/config/partials/_supervisao_campo_gaveta.html:15]
- **Buscar posto**, **Praça**, **Todas as praças**, **Mostrar também postos sem ninguém**, **Dele**, **Sem supervisor**, **Com outro supervisor**, **Pôr o posto de {praça}**, **Pôr os {N} de {praça}**, **Tirar de {supervisor}**, **Pôr com {supervisor}**. [app/templates/core/config/partials/_supervisao_campo_gaveta.html:48] [app/core/views_supervisao_campo.py:118]
- **Atribuindo…**, **Atribuindo postos…**, **Retirando…**, **Desfazer**, **Desfazendo…**, **Posto atribuído.**, **Postos atribuídos.**, **Posto retirado.**, **Mudança desfeita.**, **Os postos já estão atualizados.** [app/templates/core/config/partials/_supervisao_campo_gaveta.html:6] [app/templates/core/config/partials/_supervisao_campo_gaveta.html:32] [app/templates/core/config/partials/_supervisao_campo_gaveta.html:67] [app/templates/core/config/partials/_supervisao_campo_gaveta.html:82] [app/core/views_supervisao_campo.py:162]
- **Escolha pelo menos um posto.**, **Um posto não está mais ativo.**, **O colaborador precisa estar ativo para receber postos.**, **Um posto já ganhou supervisor. Confira os postos novamente.**, **Este posto mudou de supervisor. Confira os postos novamente.**, **A mudança para desfazer não foi encontrada.**, **Este posto ja mudou de novo; nada foi desfeito**. [app/colaboradores/services/estrutura.py:138] [app/colaboradores/services/estrutura.py:171] [app/colaboradores/services/estrutura.py:201]
- **Este supervisor não está disponível.**, **Este posto mudou. Confira os postos novamente.**, **Não foi possível atualizar a gaveta.**, **Não foi possível atualizar os postos.** [app/core/views_supervisao_campo.py:87] [app/core/views_supervisao_campo.py:135] [app/templates/core/config/supervisao_campo.html:145] [app/templates/core/config/supervisao_campo.html:195]

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:159, testemunha=app/colaboradores/services/estrutura.py:141 e app/colaboradores/services/desligamento.py:27, RED=app/colaboradores/tests/test_porta_posto_supervisor.py:48 e app/core/tests/test_supervisao_campo.py:30, quem-mais-le=app/colaboradores/mixins.py:221 e app/escala/services/furos_diarios.py:139, juizes novos=leitura de dono de posto ativo pedida em D-3 (app/colaboradores/services/estrutura.py:141), padrao=single source of truth

## 24/12 00:18 · sessao 24ed585516e8 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | faltam insumos para reproduzir col879 e col211 e medir os gêmeos das fixtures corrigidas | proximo: construir os casos sustentados e colher as sondas nominais | onde: app/docs/BACKLOG.md:1779

O lote 2 tem sete fichas. Os valores da regra são o gabarito. Cada vermelho conhecido entra com `@unittest.expectedFailure`, dono escrito e gêmeo verde medido **pela mesma porta e com a mesma montagem**. O gêmeo precisa provar que a execução chegou ao número. Quando a regra passar, o `unexpectedSuccess` cobra a retirada do pino. Os números dos gêmeos das montagens novas estão [nao verificado]. [LEIS.md:138](/home/ronald/codex_ws/f93cf25caef71e38da2415621b5b34903084b5bb/app/docs/LEIS.md:138), [test_o280_bateria_da_lei.py:50](/home/ronald/codex_ws/f93cf25caef71e38da2415621b5b34903084b5bb/app/ponto/tests/test_o280_bateria_da_lei.py:50)

## 1. S2 · intra normal mais intra de folga trabalhada

- **Registro.** FALTA DADO da pessoa, data, vínculo e classificação originais. Com a identificação `colNNN` e a data da ocorrência, a sonda lê `CelulaDia` com DNA e ata, `EscalaColaborador` e `Batida` no dia e nas bordas da jornada. Para o teste de composição, fixture **sintética** em 06/10/2026, com corte 21: normal E07 S14, pausa fixa 11–12 pré-assinalada, previsto de 360, e FT já classificada E15 S22 sem gozo. Variante normal com E07 S11 E11:20 S14. A identidade e a geometria de origem estão [nao verificado]. `x_4_dossie_lote1.md:42`, `app/ponto/janelas.py:22`, `app/escala/models.py:1793`, `app/ponto/models.py:12`
- **Regra.** Pausa normal integral: zero mais 60 suprimidos na FT dá **60 min**. Pausa normal de 20: dos 60 devidos sobram 40, mais os 60 da FT dá **100 min**. Vale da competência 10 pelo item 2 de `FOLGA-TRABALHADA-NAO-APAGA-RUBRICA`, com L-031 e CLT art. 71 § 4º. A tolerância posterior de dez minutos mantém ambos os números. A L-131 disciplina o lançamento por período e o teste cobra o total do dia. `app/docs/PROMPTS.md:299`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:154`
- **Queda, vizinho e porta.** A versão anterior usou 01/09 e injetou normal e FT como se o mesmo vínculo já produzisse as duas classes pelas batidas. O motor pergunta ao vínculo pelo dia da jornada. Em `test_v3_intra_dia_misto.py`, declarar a fronteira pós-classificação e chamar `insumos_do_calculador` → `rubricas_por_dia` com a partição de FT, como faz o fechamento. O vizinho `test_dia_pago_soma.py` já prova normal e FT na mesma linha e pode orientar o controle pela porta `lavrar`. `x_1_bloqueios_s2_col1023_col879.md:15`, `app/ponto/motor_calculo_v2.py:2864`, `app/ponto/services/fechamento.py:1524`, `app/ponto/tests/test_dia_pago_soma.py:271`
- **Hoje e mutante.** Vermelho conhecido no **calculador V3**, dono **ESTRUTURA · V3/O280**. A partição do dia misto agrega trabalho e HE, e a intra segue pela conta comum sem somar a parcela FT. O gêmeo antigo deu `0/0` na montagem descartada. Medir de novo. Mutantes: descartar a intra FT, ou usar só a intra FT e perder os 40 do normal. A segunda variante distingue soma de sobrescrita. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/regras.py:885`, `app/ponto/calculador/regras.py:1006`, `x_1_bloqueios_s2_col1023_col879.md:68`

## 2. col1023 · 06/11/2026 · competência 11

- **Registro.** Escala 14:40–23:00, pausa fixa pré-assinalada 18:00–19:00, previsto 440, E10:00 S18:20, sem batidas de pausa no relato. **FALTA DADO** dos segundos, da ata integral, do vínculo gerador e da configuração efetiva da janela HE. Sonda de `Batida`, `CelulaDia`, `EscalaColaborador`, `TipoEscala` e `Empresa`, col1023, 06/11, incluindo as bordas do turno. `app/docs/RELATO.md:326`, `app/docs/RELATO.md:14774`, `x_3_lei_col1023.md:75`
- **Regra.** Das 10:00 às 18:20 são 500 minutos. A entrada fica 280 minutos antes de 14:40 e a saída 280 antes de 23:00. As duas distâncias excedem 180. Pela L-084 e pelo aval nominal das 11:42, o desconto cadastral é zero, o trabalhado é **500** e o dia vai a **Cadastro x Realidade**. O aval das 16:15 mantém col1023 no contrato. Os avais gerais posteriores retomam pausa parcial e intra zero na sua classe. Revogação da exceção nominal e valores exatos de HE e intra do caso real [nao verificado]. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3990`, `app/docs/PROMPTS.md:3996`, `app/docs/CORTES.md:859`, `app/docs/PROMPTS.md:4175`, `app/docs/PROMPTS.md:4201`
- **Queda, vizinho e porta.** A versão anterior cobrou 480 pelo corte geral e usou janela HE desligada. Em `test_v3_pausa_l084.py`, usar a geometria nominal, chamar `calcular_mes` → `insumos_do_calculador` → `rubricas_por_dia`, conferir desconto, trabalhado e publicação, e cobrir janela ligada e desligada. O vizinho `test_RED_pausa_fixa_parcialmente_alcancada` fornece o controle em que as duas pontas ficam perto dos marcos e os 20 minutos saem uma vez. `x_1_bloqueios_s2_col1023_col879.md:23`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:105`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:408`, `app/ponto/services/cxr_na_lista.py:79`
- **Hoje e mutante.** Vermelho conhecido, dono **ESTRUTURA · pausa pré-assinalada/L-084**. Satisfeitas as guardas, o ramo desconta a interseção 18:00–18:20 e chega a **480**. Esse é o gêmeo da montagem histórica. A execução do ramo no dia real está [nao verificado]. Mutante: aplicar a interseção também quando as duas pontas disparam L-084. O desconto duplicado pode ser um segundo mutante, com 460 na montagem histórica. `app/ponto/motor_calculo_v2.py:2157`, `app/ponto/motor_calculo_v2.py:2200`, `app/ponto/motor_calculo_v2.py:3674`, `x_1_bloqueios_s2_col1023_col879.md:31`

## 3. col879 · 16/10/2026 · competência 10

- **Registro.** O vizinho histórico registra E16/10 19:55, E17/10 08:00 e S18/10 05:27, com 6x1 20–05 e pausa 00–01. A fixture reprovada usou 12x36, pausa 01–02, seis batidas e previsto 480. **FALTA DADO** da sequência apurável completa, DNA e atas de D e D+1, regime/CCT, janela e trilha das decisões. Sonda de `Batida` de 16 a 18/10, `CelulaDia`, vínculo e tipo de escala de 16 e 17/10, aplicação de CCT e `DecisaoHE` vigente e histórica de 16 e 17/10, col879. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `x_4_dossie_lote1.md:40`, `app/ponto/models.py:1322`, `app/escala/models.py:1793`
- **Regra.** Pelo corte nominal e L-085/L-097, a cauda pertence a **16/10**, a autorização registrada em **17/10** tem alcance naquele dia, e no dia 16 são **zero HE paga e 747 min pendentes de decisão**. A fixture antiga tinha vão de três horas entre 05:00 e 08:00, dentro das seis horas da herança, mas sua cauda de 08:00 até 05:27 do dia seguinte soma **1.287**, ou 540 a mais que os 747 do corte. A decomposição dos **747** pelas batidas reais é **FALTA DADO**. O corte de 19/12 transferiu o caso para a DIA-DA-BATIDA-JUIZ-UNICO e manteve o caso no portão. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:869`, `app/docs/CORTES.md:907`, `app/ponto/motor_calculo_v2.py:2800`, `x_1_bloqueios_s2_col1023_col879.md:33`
- **Queda, vizinhos e porta.** O teste antigo passou 747 como fotografia à porta, fabricou ata com quatro de seis batidas e fez um controle que ignorava HE paga. Em `test_v3_cauda_he_por_dia.py`, lavrar e reler a ata real, apurar a cauda pelas batidas, registrar a decisão em D+1 com `decidir_he` e ler `autoridade_do_periodo` e `he_pendente_lavrado.apurar`. Cobrar o dia em cada perna, HE paga e pendência nos dois dias, com e sem a autorização de D+1. Uma geometria **sintética** candidata é fechar o primeiro bloco às 05:00 e fazer E08:00 S20:27 em D+1: vão de 180 e cauda de 747. A montagem precisa provar que chega ao ramo. A recusa administrativa de D merece controle próprio: o retrato a lê como `nao` e a revogação automática é exclusiva do sistema. Os vizinhos cobrem o fecho do par e a cauda da véspera. `x_1_bloqueios_s2_col1023_col879.md:39`, `app/ponto/services/cartorio.py:778`, `app/ponto/portas/he.py:178`, `app/ponto/portas/he.py:520`, `app/ponto/services/he_pendente_lavrado.py:98`, `app/ponto/tests/test_h_portao_teto_do_dia.py:32`, `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:69`
- **Hoje e mutante.** Vermelho conhecido na atribuição da cauda e da pendência, dono **ESTRUTURA · DIA-DA-BATIDA-JUIZ-UNICO**. A redecisão é do **ADMIN**, com o caso na lista do DP. O aval descreve pagamento pela autorização do dia 17, enquanto a leitura registrada da main encontrou **480 trabalhados e HE zero** em 16/10, com 747 na decisão do dia 17. O gêmeo da montagem de 1.287 é de outro cenário. O retrato completo atual de D e D+1 está [nao verificado]. Mutante: buscar autorização pela data civil da entrada da cauda e transferir a HE de D+1 para D. `app/docs/CORTES.md:869`, `app/docs/CORTES.md:908`, `app/docs/RELATO.md:3966`, `app/docs/RELATO.md:3981`, `x_1_bloqueios_s2_col1023_col879.md:71`

## 4. col211 · 03/09/2026 · competência 09

- **Registro.** Há marca às 20:00:20, duas marcas de tipo oposto às 21:01:59.219 e 21:02:07.573, e marca retroativa às 22:00. O juiz do par reconhece a pausa de 21:01 a 22:00 e a marca entre as pontas. **FALTA DADO** das bordas reais, dos tipos gravados de cada marca, do DNA/vínculo e do previsto. Sonda de `Batida` apurável, `CelulaDia`, `EscalaColaborador` e `TipoEscala` para col211, de 03 a 04/09. `x_2_bloqueio_col211.md:56`, `x_4_dossie_lote1.md:46`, `app/docs/RELATO-ARQUIVO.md:47279`, `app/docs/RELATO-ARQUIVO.md:47284`
- **Regra.** **660 min realizados**, somando o trecho anterior à ida e o posterior à volta, com a pausa externa descontada uma vez. A conta nominal por segundos depende das bordas faltantes. Um exemplo **sintético**, em minutos, é E19:00, marca concorrente às 20:00, pausa julgada 21:01–22:00 com solta às 21:02, S06:59: são 121 antes da pausa mais 539 depois, total **660**. L-085 e L-087 regem dia e papel. `RESPOSTAS-1711-1950` item 1 sustenta a preferência pela marca mais próxima no casador. A `LEI-PAR-ANINHADO` responde à figura distinta de um **par interno completo**. O registro de 23/12 confirma 660 e encaminha o caso à bateria. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:121`, `app/docs/CORTES.md:737`, `app/docs/PROMPTS.md:2003`, `app/docs/BACKLOG.md:1378`
- **Queda, vizinhos e porta.** O teste anterior omitiu a marca das 20:00 e fez duas saídas tão próximas que a deduplicação removia a segunda antes do alinhamento. Em `test_v3_par_nao_adjacente.py`, chamar `turnos_do_colab` e `montar_grade_prevista_periodo` → cartório → releitura da ata. Provar que as duas pontas e a solta chegam ao alinhamento e conferir o papel de cada marca e `minutos_realizados`. Os vizinhos cobrem marca solta e duas pausas adjacentes. `x_2_bloqueio_col211.md:50`, `app/escala/utils.py:450`, `app/escala/utils.py:1470`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:127`, `app/ponto/tests/test_bateria_lavratura.py:964`
- **Hoje e mutante.** Vermelho conhecido, **599 no recálculo contra 660 pela regra e no gravado**, diferença de 61. Dono **ESTRUTURA · PAR-NAO-ADJACENTE**, no alinhador. O gêmeo nominal é 599 quando a montagem recuperar o dia. Mutante: reintroduzir `_iz == _i + 1` e perder a pausa reconhecida pela presença da solta. O MA antigo, que só trocava a deduplicação, cobre outra falha. `app/escala/utils.py:480`, `app/docs/BACKLOG.md:1378`, `x_2_bloqueio_col211.md:59`

## 5–7. Justificativas · competência 10

A porta das três fichas é `julgar_celula` → `grade_da_celula` → `recalcular_fechamento_mes` → releitura de `DiaPago` e `FechamentoMensal`, em `test_v3_justificativa_ate_previsto.py`. O teste deve produzir a ata a partir da justificativa e dos fatos. Hoje, o mapa financeiro abona `ausencia` elegível e exclui `falta` do seu universo. O motor tem um caminho distinto que abona o previsto inteiro em dia justificado sem período normal. O corte de **14/11** manda completar o previsto com todo o trabalhado do dia, com piso zero e sem converter excedente em abono. O aval posterior reafirma a fórmula. Dono dos três pinos: **ESTRUTURA · JUSTIFICATIVA-PAGA-O-PERIODO**. `app/ponto/services/cartorio.py:2423`, `app/folha/export.py:329`, `app/ponto/services/fechamento.py:1338`, `app/ponto/services/fechamento.py:1469`, `app/ponto/services/dia_pago.py:386`, `app/ponto/motor_calculo_v2.py:3034`, `app/docs/CORTES.md:693`, `app/docs/PROMPTS.md:2312`, `app/docs/BACKLOG.md:2570`

| Caso | Registro e sonda | Regra, queda, controle e mutante |
|---|---|---|
| **col789 · 11/10** | RT-04. Dia `trabalho`, previsto 440, realizado zero, três marcos dispensados, abono diário zero e desconto zero. O motor mensal da sonda registra **440**. **FALTA DADO** dos marcos, batidas, âncora, vínculo e ata integral. Sonda de `CelulaDia`, `EscalaColaborador`/`TipoEscala`, `Batida` e `Justificativa`, col789, 11/10 e bordas do turno. `x_6_medida_justificativa.txt:67`, `x_6_medida_justificativa.txt:68`, `app/docs/CORTES.md:599` | **440 menos zero = 440 min de abono.** Vermelho conhecido na lavra diária, gêmeo **zero** no `DiaPago`. A justificativa dispensa marcos, mas o dia segue `trabalho` e o mapa perde o crédito. O vizinho da COBPARC já prova o dia justificado sem furo. Cobrar o crédito diário e a mesma soma no fechamento, além de conservar o controle de furo. Mutante: tratar `trabalho` justificado como abono zero quando o realizado é zero. `app/docs/CORTES.md:693`, `app/escala/utils.py:1386`, `app/ponto/services/dia_pago.py:408`, `app/ponto/tests/test_cobparc8_leitor_transporta_justificado.py:87` |
| **col428 · 25/09** | Dia `trabalho`, previsto 660, realizado da grade **589**, motor bruto 588,0212, zero marcos dispensados, abono zero e atraso 71,93. **FALTA DADO** da geometria das batidas, dos marcos, da âncora e da ata. Sonda de `Batida`, `CelulaDia`, `EscalaColaborador`/`TipoEscala` e `Justificativa`, col428, 25/09 e bordas do turno. `x_6_medida_justificativa.txt:65`, `x_6_medida_justificativa.txt:66` | **660 menos 589 = 71 min de abono.** Vermelho conhecido, gêmeo **zero**. Com trabalho parcial, o abono binário do motor pula o dia e a grade `trabalho` também deixa o mapa sem crédito. O vizinho da O121 cobre aprovação e relavra de justificativa ancorada. Aqui a montagem precisa comprovar os 589 da grade e aprovação sem saída informada. Mutante: exigir realizado zero para pagar abono. Efeito da cura sobre os 71,93 de atraso [nao verificado]. `app/docs/CORTES.md:693`, `app/ponto/motor_calculo_v2.py:3034`, `app/ponto/services/dia_pago.py:413`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:953`, `app/folha/export.py:463` |
| **col507 · 02/10** | Dia `falta`, previsto de origem 528, realizado zero, abono zero e falta decidida 528. A lavra reporta previsto zero. **FALTA DADO** da célula e seu vínculo, das batidas, da justificativa e da cronologia da decisão de falta. Sonda de `CelulaDia`, `EscalaColaborador`/`TipoEscala`, `Batida`, `Justificativa`, `Ausencia` e `DiaPago`, col507, 02/10 e bordas do turno. `x_6_medida_justificativa.txt:69`, `x_6_medida_justificativa.txt:70` | **528 menos zero = 528 min de abono pela justificativa.** Vermelho conhecido, gêmeo **zero de abono e 528 de falta decidida**. O rótulo `falta` expulsa o dia do mapa e oculta o previsto de origem. O vizinho de fechamento já prova que a ordem das decisões de ausência importa. Cobrar o crédito contra o previsto da jornada e observar a falta decidida em asserção própria. O cancelamento da falta e o efeito na 8792 dependem da conferência da decisão pelo DP. Mutante: usar o previsto lavrado de zero como base do abono. `app/docs/CORTES.md:693`, `app/ponto/services/dia_pago.py:400`, `app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57`, `app/folha/export.py:125`, `app/folha/export.py:215` |

## Ordem, teto e cruzamentos

1. **Uma volta proposta, só de testes.** Começar por col1023, pelo S2 na fronteira pós-classificação e pelas três justificativas na mesma porta. Para col211 e col879, fechar as premissas geométricas antes de pôr o nome do caso real no teste. Uma fixture sintética pode provar o mecanismo com seus próprios números e seu próprio gêmeo. No recorte, cobrar pino, gêmeo e mutante por caso, e rodar a suíte e o selo do inventário na mesma volta. O saldo que depender de dado fica explícito ao fim da volta. `CLAUDE.md:277`, `app/docs/BACKLOG.md:1779`, `app/ponto/tests/test_o280_bateria_da_lei.py:50`, `bin/gerar_inventario.py:225`
2. **Cruzamento de escrita nos testes: zero pelo desenho proposto.** Os cinco arquivos são novos. FOLGA-TRABALHADA-RESOLVE cruza o tema de S2 pela porta humana do veredito. O121 cruza a aprovação da justificativa e a relavra, já exercitadas em `test_o121_gerar_txt_nao_fecha.py`. O196 cruza as duas tabelas que as justificativas conferem, pela função `foto` do comando. Os arquivos de teste de candidatas em voo fora da cópia estão [nao verificado]. `app/docs/BACKLOG.md:1165`, `app/docs/BACKLOG.md:1415`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:970`, `app/docs/BACKLOG.md:1663`, `app/ponto/management/commands/recalcular_fechamento.py:57`
3. **Fora do lote:** S1, S4 e sábado, já no lote 1 pelo registro fornecido, e S3, cuja pergunta sobre incluir FT no trabalhado do teto L-093 segue sem resposta. Ficam fora também a certificação do par inteiro aninhado, a conferência financeira da 8069/8792, a cura de produção e a certificação geral das quatro pontas. O gerador julga `test_inventario_*.py` pelas etiquetas, por isso os arquivos deste lote ficam fora desse padrão. `x_8_linhas_do_backlog.txt:1781`, `app/docs/PROMPTS.md:4215`, `app/docs/PROMPTS.md:2003`, `app/docs/BACKLOG.md:1779`, `app/docs/LEIS.md:138`, `bin/gerar_inventario.py:235`

**Não feito** — sondas, execução dos testes e mutantes, conferência do hash via Git e medição dos gêmeos novos [nao verificado]. [nao verificado]

## Pedido ao construtor

**ARQUIVOS:** cinco novos em `app/ponto/tests/` — `test_v3_intra_dia_misto.py`, `test_v3_pausa_l084.py`, `test_v3_cauda_he_por_dia.py`, `test_v3_par_nao_adjacente.py`, `test_v3_justificativa_ate_previsto.py`. Escopo exclusivo desses testes. `app/docs/BACKLOG.md:1779`, `bin/gerar_inventario.py:235`

**DECISÕES:** uma volta. S2 na competência 10 e pós-classificação. Col1023 com exceção L-084. Col879 com 747 derivados da geometria, decisão datada e ata produzida pela porta. Col211 com concorrente das 20:00 e par não adjacente. Justificativas calculadas pelo previsto da jornada e realizado do dia. Todo pino vem com gêmeo medido e dono. `app/docs/PROMPTS.md:299`, `app/docs/PROMPTS.md:3996`, `app/docs/CORTES.md:869`, `app/docs/BACKLOG.md:1378`, `app/docs/CORTES.md:693`, `app/ponto/tests/test_o280_bateria_da_lei.py:50`

**LEITORES:** calculador por dia, apuração da janela HE, grade e releitura da ata, fechamento e `DiaPago`. `app/ponto/calculador/alimentacao.py:436`, `app/ponto/services/he_pendente_lavrado.py:125`, `app/folha/export.py:329`, `app/ponto/services/fechamento.py:1338`

**ESCRITORES:** somente os cinco arquivos de teste. No banco isolado de teste, chamar o cartório, a porta de HE e a lavratura já existentes. Zero alterações em produção, inclusive `ponto/motor_calculo_v2.py`. `app/ponto/services/cartorio.py:2423`, `app/ponto/portas/he.py:178`, `app/ponto/services/dia_pago.py:147`, `app/docs/BACKLOG.md:1779`

**PERGUNTAS DE LEI:** **0 novas neste lote**. S3 é uma pergunta fora do lote. Para col879 e col507, a trilha das decisões é insumo da sonda. `app/docs/PROMPTS.md:4215`, `app/docs/CORTES.md:869`, `app/docs/CORTES.md:693`, `app/escala/utils.py:1335`

**CASO-DE-ORIGEM:** S2 sintético, comp. 10 → **60/100 min de intra**. col1023, 06/11, comp. 11 → **500 trabalhados, desconto cadastral zero**. col879, 16/10, comp. 10 → **HE paga zero, 747 pendentes em 16/10**. col211, 03/09, comp. 09 → **660 realizados**. col789, 11/10, col428, 25/09, e col507, 02/10, comp. 10 → **440, 71 e 528 min de abono**, respectivamente. `app/docs/PROMPTS.md:299`, `app/docs/PROMPTS.md:3996`, `app/docs/CORTES.md:869`, `app/docs/BACKLOG.md:1378`, `app/docs/CORTES.md:693`, `x_8_linhas_do_backlog.txt:1781`

## 24/12 00:15 · sessao d95455fcdceb · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar test_ruff_zero na BASE e na cópia | onde: app/ponto/tests/test_resolver_f1a_grade.py:162

A sintaxe passou no `ast.parse`, `git diff --check` passou e `find app -name __pycache__` retornou vazio. O diff tem uma remoção e uma adição. `app/ponto/tests/test_resolver_f1a_grade.py:162`

**Mutante** — retirar o comentário `# noqa: B023` da linha 162. O RED esperado é `ContratoEsmerilTest.test_ruff_zero` acusar B023 nessa linha. RED na BASE, verde na cópia e resultado do cálculo [nao verificado]. `app/core/tests/test_contract_esmeril.py:22`

LEI-AKITA: origem=app/ponto/tests/test_resolver_f1a_grade.py:162, testemunha=app/ponto/tests/test_resolver_f1a_grade.py:165-168, RED=app/core/tests/test_contract_esmeril.py:22, quem-mais-le=Ruff em app/core/tests/test_contract_esmeril.py:23, juizes novos=0, padrao=Identity Map (app/docs/GLOSSARIO.md:31)

```diff
diff --git a/app/ponto/tests/test_resolver_f1a_grade.py b/app/ponto/tests/test_resolver_f1a_grade.py
index 0d3cb524f..b24ffc960 100644
--- a/app/ponto/tests/test_resolver_f1a_grade.py
+++ b/app/ponto/tests/test_resolver_f1a_grade.py
@@ -159,7 +159,7 @@ class FotoFolgasGradeTest(TestCase):
                     def observar(*args, **kwargs):
                         resultado = fatos(*args, **kwargs)
                         if 'celulas_geradoras' in kwargs and kwargs.get('diagnosticar'):
-                            respostas.append(resultado[dia]['era_dia_previsto'])
+                            respostas.append(resultado[dia]['era_dia_previsto'])  # noqa: B023 -- closure consumida na MESMA iteracao, late-binding inofensivo
                         return resultado
 
                     with patch.object(precedencia, 'fatos_do_periodo', side_effect=observar):
```

## 24/12 00:14 · sessao 81a09b48bcd9 · IA-LEITURAS-LENTAS · construtor · origem=Code

RESUMO: achado | proximo: Code roda os RED na BASE, a suíte e os mutantes na cópia, depois opus verifica | onde: app/chamados/tests/test_fila_por_causa.py:305

Volta 1 entregue na cópia. O [r.md](/tmp/tmp.qQIhsFLCOj/r.md) registra os casos e os sete patches. `r.md:1`

### Diff resumido

- `particionar()` carrega a célula junto, entrega a fila ao mesmo juiz de dias e elege as disputas em uma chamada em lote. A falha dessa chamada sobe. Cada disputa eleita é julgada uma vez por PK, com as mesmas instâncias de pergunta na tranca e no juiz. `_gaveta_de()` usa os resultados prontos e percorre a fila na ordem original. `app/chamados/services/fila_por_causa.py:139` `app/chamados/services/fila_por_causa.py:175` `app/chamados/services/fila_por_causa.py:222`
- `toques()` usa os dias da partição e consulta o juiz quando o mapa falta. As três âncoras do registro foram conferidas literalmente. `app/chamados/services/fila_por_causa.py:242` `app/chamados/services/fila_por_causa.py:318` `app/chamados/services/fila_por_causa.py:365` `app/core/juizes.py:500` `app/core/juizes.py:806`
- O contador carrega `colaborador_id` e a data da célula. A rota `fila-idade` omite `sem_dia_do_fato` por padrão e inclui o contador inteiro com `?sem_dia=1`. O padrão Python inclui o contador. `app/chamados/services/juizes_do_dia.py:92` `app/chamados/services/fila.py:88` `app/chamados/services/fila.py:134` `app/api/views_mensageria.py:686`

### RED esperado

| Caso | Asserção que deve falhar na BASE |
|---|---|
| R-1 | Igualdade do número de consultas entre um e seis chamados, com colaboradores e células distintos e a mesma competência. `app/chamados/tests/test_fila_por_causa.py:305` |
| R-2 | Uma única chamada ao juiz pelo PK da disputa. Container e destino devem entrar em `respondido_a_decidir`. `app/chamados/tests/test_fila_por_causa.py:326` |
| R-3 | Zero consultas em `toques(p=particao)`. O chamado sem âncora obriga o caminho antigo a consultar o banco. `app/chamados/tests/test_fila_por_causa.py:340` |
| R-4 | Igualdade do número de consultas entre uma e seis células. O total sem dia esperado é zero e os universos esperados são um e seis. `app/chamados/tests/test_e0_juizes_contador.py:153` |
| R-5 | Ausência de chamada ao contador na requisição padrão. O teste também exige a chave ausente no padrão e os quatro campos do contador com `sem_dia=1`. `app/api/tests/test_api_mensageria_fila.py:92` |

Os controles cobrem competência trancada, disputa fechada, precedência do container, cortes distintos por empresa, suporte, batida fora do posto, fila vazia e os demais campos de idade. `app/chamados/tests/test_fila_por_causa.py:353` `app/chamados/tests/test_fila_por_causa.py:366` `app/chamados/tests/test_fila_por_causa.py:376` `app/chamados/tests/test_fila_por_causa.py:390` `app/chamados/tests/test_fila_por_causa.py:402` `app/api/tests/test_api_mensageria_fila.py:109`

### Leitores e verificação

- O assistente lê seis campos de idade. Os testes F9 também chamam a função Python. Causa e toques alimentam a API, a navbar, a pauta semanal e o placar do Code. `mensageria/nucleo/ferramentas.py:1166` `mensageria/nucleo/ferramentas.py:1181` `app/chamados/tests/test_f9_contador_bate_com_a_lista.py:187` `app/api/views_mensageria.py:1612` `app/core/management/commands/lavrar_badge_navbar.py:63` `app/escala/services/fase_12x36.py:268` `bin/placar_code.sh:218`
- O comando `fila_por_causa` lê o quadro, `validar_classe_a` lê a gaveta de respostas e `pre_fechamento` lê os bloqueios. A escrita da navbar passa por `PlacarNavbar.objects.update_or_create`. `app/chamados/management/commands/fila_por_causa.py:13` `app/chamados/management/commands/validar_classe_a.py:60` `app/folha/management/commands/pre_fechamento.py:46` `app/core/management/commands/lavrar_badge_navbar.py:91`
- `ast.parse` passou nos sete arquivos, `git diff --check` passou, os sete patches passaram individualmente em `git apply --check` e `find app -name __pycache__` saiu vazio. `r.md:29` [nao verificado]
- Django e banco não foram executados nesta sessão. RED na BASE, suíte na cópia, morte dos mutantes e equivalência na sombra seguem [nao verificado]. O anexo registra 36.490 consultas e 124,97 s na leitura anterior e 57 consultas e 39,25 s no protótipo, para 5.664 chamados com gavetas, ordem e dias iguais. O desempenho desta volta segue [nao verificado]. `x_2_medida_prototipo.txt:30-33` [nao verificado]

LEI-AKITA | origem=alimentação em lote | autoridade=juízes existentes | prova=RED-CERTO nos leitores reais | padrao=single source of truth. `CLAUDE.md:11` `CLAUDE.md:29` `CLAUDE.md:39` `app/docs/LEIS.md:146` `app/docs/PLANO-PADROES.md:55`

### Mutantes

**M1** remove a célula da carga da partição. R-1 deve acusar a consulta por chamado. `app/chamados/tests/test_fila_por_causa.py:305`

```diff
diff --git a/app/chamados/services/fila_por_causa.py b/app/chamados/services/fila_por_causa.py
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -174,7 +174,7 @@
     # Sem `colaborador__posto`/`__praca` no select_related (JUIZ-VARREDURA-1 volta 5, L-111): o lugar do feriado
     # deixou de ler o posto do cadastro na volta 4 e nenhum leitor desta funcao le posto ou praca do colaborador.
     fila = list((qs_na_fila() if base is None else base)
-                .select_related('colaborador', 'celula'))
+                .select_related('colaborador'))
     dias = dias_do_fato(fila)
 
     dd = [d for d in dias.values() if d]
```

**M2** volta a julgar por chamado. R-2 deve acusar duas chamadas ao juiz para o PK compartilhado. `app/chamados/tests/test_fila_por_causa.py:326`

```diff
diff --git a/app/chamados/services/fila_por_causa.py b/app/chamados/services/fila_por_causa.py
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -148,8 +148,8 @@
     prefetch_related_objects(list(disputas.values()), 'colaborador__empresa', 'perguntas__decisoes')
     perguntas = {pk: list(disputa.perguntas.all()) for pk, disputa in disputas.items()}
     with tranca_da_consulta([p for grupo in perguntas.values() for p in grupo]):
-        return {pk for pk, disputa in disputas.items()
-                if disputa.respostas_sem_veredito(perguntas=perguntas[pk])}
+        return {pk for pk in (eleita.pk for eleita in eleicao.values())
+                if disputas[pk].respostas_sem_veredito(perguntas=perguntas[pk])}
 
 
 def particionar(base=None):
```

**M3** elege só pelo container. R-2 deve acusar a falta do destino em `respondido_a_decidir`. `app/chamados/tests/test_fila_por_causa.py:326`

```diff
diff --git a/app/chamados/services/fila_por_causa.py b/app/chamados/services/fila_por_causa.py
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -219,7 +219,7 @@
                                         data__gte=ini).only('colaborador_id', 'data'):
         previstos[cel.colaborador_id].add(cel.data)
 
-    disputas = disputas_do_chamado_em_lote([ch.pk for ch in fila])
+    disputas = disputas_do_chamado_em_lote([ch.pk for ch in fila], perguntas=())
     a_decidir = _disputas_com_resposta_a_decidir(disputas)
     gavetas = {k: [] for k, _r, _d, _a in GAVETAS}
     for ch in fila:
```

**M4** pergunta ao juiz fora de `tranca_da_consulta`. R-1 deve acusar as consultas de tranca dos colaboradores distintos. `app/chamados/tests/test_fila_por_causa.py:305` `app/chamados/juizes.py:1106`

```diff
diff --git a/app/chamados/services/fila_por_causa.py b/app/chamados/services/fila_por_causa.py
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -139,17 +139,14 @@
 def _disputas_com_resposta_a_decidir(eleicao):
     from django.db.models import prefetch_related_objects
 
-    from chamados.juizes import tranca_da_consulta
-
     # Container e destino podem eleger instancias diferentes do mesmo fio.
     disputas = {disputa.pk: disputa for disputa in eleicao.values()}
     if not disputas:
         return set()
     prefetch_related_objects(list(disputas.values()), 'colaborador__empresa', 'perguntas__decisoes')
     perguntas = {pk: list(disputa.perguntas.all()) for pk, disputa in disputas.items()}
-    with tranca_da_consulta([p for grupo in perguntas.values() for p in grupo]):
-        return {pk for pk, disputa in disputas.items()
-                if disputa.respostas_sem_veredito(perguntas=perguntas[pk])}
+    return {pk for pk, disputa in disputas.items()
+            if disputa.respostas_sem_veredito(perguntas=perguntas[pk])}
 
 
 def particionar(base=None):
```

**M5** faz `toques()` recalcular os dias. R-3 deve acusar a nova consulta. `app/chamados/tests/test_fila_por_causa.py:340`

```diff
diff --git a/app/chamados/services/fila_por_causa.py b/app/chamados/services/fila_por_causa.py
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -329,10 +329,8 @@
     # um pareamento por colaborador sobre a fila inteira -- fazer duas vezes na
     # mesma requisicao derrubou o worker da mensageria por timeout em 11/09.
     p = p if p is not None else particionar(base)
-    dias = p.get('dias')
-    if dias is None:
-        from chamados.juizes import dias_do_fato
-        dias = dias_do_fato([c for chs in p['gavetas'].values() for c in chs])
+    from chamados.juizes import dias_do_fato
+    dias = dias_do_fato([c for chs in p['gavetas'].values() for c in chs])
     fora, total, solicitacoes = [], 0, 0
     for chave, rotulo, dono, acao in GAVETAS:
         chs = p['gavetas'][chave]
```

**M6** calcula o contador em toda chamada da rota. R-5 deve acusar a execução sem pedido. `app/api/tests/test_api_mensageria_fila.py:92`

```diff
diff --git a/app/api/views_mensageria.py b/app/api/views_mensageria.py
--- a/app/api/views_mensageria.py
+++ b/app/api/views_mensageria.py
@@ -683,7 +683,7 @@
     if not _token_ok(request):
         return JsonResponse({'erro': 'nao autorizado'}, status=403)
     from chamados.services import fila
-    return JsonResponse(fila.idade_e_vazao(com_sem_dia=(request.GET.get('sem_dia') == '1')))
+    return JsonResponse(fila.idade_e_vazao(com_sem_dia=True))
 
 
 @require_GET
```

**M7** remove a célula da carga do contador. R-4 deve acusar uma consulta de célula por chamado. `app/chamados/tests/test_e0_juizes_contador.py:153`

```diff
diff --git a/app/chamados/services/juizes_do_dia.py b/app/chamados/services/juizes_do_dia.py
--- a/app/chamados/services/juizes_do_dia.py
+++ b/app/chamados/services/juizes_do_dia.py
@@ -90,8 +90,7 @@
     from chamados.models import ChamadoColaborador
 
     qs = ChamadoColaborador.objects.filter(status_local__in=VIVOS)
-    vivos = list(qs.select_related('celula').only(
-        'id', 'colaborador_id', 'celula__data', 'contexto_json', 'modulo_origem'))
+    vivos = list(qs.only('id', 'colaborador_id', 'celula_id', 'contexto_json', 'modulo_origem'))
     dias = dias_do_fato(vivos)
     sem = [c for c in vivos if dias.get(c.pk) is None]
     por_modulo = Counter(c.modulo_origem or '(sem modulo)' for c in sem)
```

## 24/12 00:13 · sessao d0ff37f40c4e · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | falta teto escrito para a P3 | proximo: registrar o Laço e decidir o destino da fatia antes de abrir construtor | onde: CLAUDE.md:277

**Mesma classe?** **x₃ × x₆: sim, em B1.** “O leitor do mapa produz ambas as referências” e “o selo do mapa publicado perde inscrições vivas” são divergências entre a projeção e o registro efetivo. B2–B4 tratam de identidade do corte, crescimento da base e colisão de nome simples. O falso juiz vindo do passivo foi curado. O Laço também dispara pelo mesmo arquivo e pela contagem de 3 para 4. `app/docs/RELATO.md:3504` `app/core/mapa/contrato.py:158` `bin/tests/test_mapa_juizes.sh:21` `bin/tests/test_juiz_novo_tem_corte.sh:31` `CLAUDE.md:216`

**x₁: não.** Antes, “perguntas de juiz composto […] na camada 1”. Agora, “declarações sem leitura alcançável”. Nas quatro leituras de instância citadas, antes faltavam arestas reais e agora elas estão declaradas. **x₂: sim.** “Quatro arestas reais escapam da guarda e a incerteza se cala” reaparece como “composição 2→2 ausente e sem incerteza” e “leitor real […] indistinguível de homônimo”. Os quatro sítios anteriores foram curados. `app/docs/RELATO.md:3501` `app/docs/RELATO.md:3503` `app/core/tests/test_piramide_dos_juizes.py:112` `app/core/management/commands/gerar_diagrama.py:914` `app/ferias/services.py:330`

**Origem e portão.** Para cada achado de x₁ e x₂, a origem exata frente à main é [nao verificado]. O x₄ traz o resumo do diff, sem o corpo anterior do censo nem das declarações. Os sete achados abaixo bloqueiam pela frase “a entrega obrigatória ou o PRONTO da fatia não cumpridos”. A guarda da P3 precisa conferir as composições e os leitores que o código efetivamente usa. `CLAUDE.md:166` `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:34` `app/core/tests/test_piramide_dos_juizes.py:51` `app/core/tests/test_piramide_dos_juizes.py:78`

| Achado | Veredito e recorte da correção |
|---|---|
| x₁.1–5 | **Bloqueiam.** Corrigir as 11 declarações sem leitura: regeneração → vínculo e virada, abertura → virada e ata, C19 → Flip, C19 → F6, totais, tolerância e dia encerrado, e duas conversas → tranca. Conferir os argumentos fixos que fazem o censo aceitar esses pares. `app/core/juizes.py:1917` `app/core/juizes.py:1777` `app/core/juizes.py:1865` `app/core/juizes.py:1877` `app/core/juizes.py:1821` `app/core/juizes.py:1977` `app/core/management/commands/gerar_diagrama.py:938` |
| x₂.1 | **Bloqueia.** Reconhecer a leitura de competência na reabertura e conferir o caminho do status pelo lote. A volta K6→K9 plantada em memória vai ao saldo. `app/chamados/models.py:1021` `app/chamados/models.py:1145` `app/ponto/status_dia.py:219` `app/core/management/commands/gerar_diagrama.py:914` `app/folha/export.py:670` |
| x₂.2 | **Bloqueia.** Distinguir o `.clean()` da pré-validação de férias dos homônimos e conferir que o selo acusa a perda do leitor real. `app/ferias/services.py:330` `app/colaboradores/models.py:927` `app/core/management/commands/gerar_diagrama.py:914` `app/core/tests/test_piramide_dos_juizes.py:78` |
| x₃.B1–B4 | **Saldo.** B1 **(ii)**, o selo do mapa é idêntico na main segundo x₄. B2 **(ii)**, o `grep` da main já busca pelo nome sem arquivo e por trecho. B3 **(ii)**, a main já subtrai a base corrente do registro. B4 **(iii)**, a condição de unicidade do nome simples é nova e a colisão depende de inscrição futura. Aplica-se “reprodução só em memória […] segue o destino do saldo”. O gerador usa o registro vivo, as 91 autoridades constam do mapa e os casos B2–B4 exigem alteração nos arquivos versionados. `bin/tests/test_mapa_juizes.sh:21` `bin/gerar_mapa_juizes.py:40` `bin/tests/test_juiz_novo_tem_corte.sh:47` `CLAUDE.md:169` |

**Impacto e saída.** Nenhum juiz real passa sem corte por B2–B4. Conferi 56 autoridades na base, incluindo as duas históricas, e corte válido para cada uma das 35 restantes. Colabs, dias e minutos de folha por competência **[nao verificado]**. Nenhum caso fornecido cabe em lista ao DP, porta do admin, validação de cadastro ou bateria do motor. Cabe aviso técnico para o saldo de x₃. A cobertura semântica dos demais pares de x₁ fica [nao verificado]. `bin/tests/juizes_antes_da_trava.txt:39` `bin/tests/test_juiz_novo_tem_corte.sh:51` `app/docs/CORTES.md:530` `app/docs/CORTES.md:550` `CLAUDE.md:250` `CLAUDE.md:270`

**Comboio.** PISTA-PESO e REGISTRO-LIMPO podem pousar separadas, com certificação própria [nao verificado]. O selo da PISTA cruza `pista.sh`, `pista_roda.sh` e `suite.sh`. REGISTRO cruza `gerar_backlog.py` com `core/juizes.py` pelo `PENDENTES` e o selo de prompts com `PROMPTS.md` e `BACKLOG.md`. O bloqueio comum é da bateria de host da junção. `bin/tests/test_pista_admissao.sh:177` `bin/tests/test_pista_admissao.sh:847` `bin/gerar_backlog.py:76` `bin/tests/test_prompt_virou_item.sh:17` `bin/suite_impacto_host.sh:20`

**Destino.** O contrato fornecido não traz teto para a P3. O item (5) exige teto para abrir. O (6) manda rever as obras vivas **de produto** na colheita ou na próxima vaga e registrar teto e destino. A PIRÂMIDE está na raia Instrumento e o texto deixa em aberto o destino desta fatia já aberta sem teto. **B**, com teto escrito, custa uma volta nos sete achados acima e nova certificação. **D** encerra a junção com os achados registrados no RELATO e no BACKLOG. Poupa a volta e deixa a P4 fechada até haver guarda e medida. `CLAUDE.md:219` `CLAUDE.md:277` `app/docs/CORTES.md:894` `app/docs/CORTES.md:970`

## 24/12 00:13 · sessao e23903c049d2 · O121 · verificador · origem=Code

RESUMO: verde | proximo: acrescentar o comentário B023 só na linha 162 do guardado e rodar a volta | onde: app/ponto/tests/test_resolver_f1a_grade.py:162

1. **Reabertura.** O “se cair, encerra e nao reabre” era a ordem anterior da O121. O novo aval do Ronald substitui esse trecho e autoriza uma única linha sobre `refs/guardado/o121-janela`. O escopo literal continua valendo, conforme a LEI-AKITA 9 e a L-004. A leitura não encontrou conflito com lei viva. `anexo:x_1_aval.txt:1` · `anexo:x_2_fatos.txt:60` · `CLAUDE.md:31–34` · `app/docs/LEIS.md:62`

2. **Cabe em uma linha.** `observar` captura `respostas`, criada em cada iteração. `contexto_calendario` importa e chama `fatos_do_periodo` de forma síncrona enquanto o `patch.object` está ativo. Ao sair do `with`, o patch é desfeito e o teste confere `respostas == [False]` antes de avançar o laço. O risco de *late binding* apontado pelo B023 não se concretiza nesse caminho. Acrescentar `# noqa: B023 -- observar é consumida na mesma iteração` na linha 162 segue o precedente da casa e atende à LEI-AKITA 1 e ao “curar na origem, nao no toml”. `anexo:x_2_fatos.txt:15–26` · `app/colaboradores/services/calendario.py:735–744` · `app/ponto/motor_calculo_v2.py:3469–3478` · `app/core/tests/test_contract_esmeril.py:22–24` · `app/docs/LEIS.md:59`

3. **Rito.** O teste em `ponto/` é mão única. A ordem está certa, com estes passos obrigatórios dentro dela: censo e prova de RED/mutantes, verificador Codex da volta com triagem da sessão, inteira verde da árvore candidata, Opus final independente e pouso da árvore certificada sob o B3, com `OBRA: O121`, linha `LEI-AKITA` no commit e merge seguido de deploy. O anexo registra o RED de `test_ruff_zero` e o recorte com `controle=OK vivos=0`. Censo, cobertura dos mutantes, verde após a mudança e portões de pouso estão **[nao verificado]**. O trecho da linha 162 vem do anexo, pois essa linha na cópia contém outro código. `CLAUDE.md:62–68` · `CLAUDE.md:162–178` · `app/docs/CORTES.md:1113–1118` · `.claude/skills/cura-e-selos/SKILL.md:38–54` · `.claude/skills/paradas-e-avais/SKILL.md:20–23` · `.claude/skills/raias-e-pouso/SKILL.md:41–48` · `anexo:x_2_fatos.txt:1–7` · `app/ponto/tests/test_resolver_f1a_grade.py:162`

4. **Saída.** Vermelho de cálculo, bloqueio confirmado pela sessão ou reprovação do Opus final encerram a O121 sem outra volta. Se o Ruff continuar vermelho, a exigência de suíte verde impede o pouso, e o aval limita a cura à mesma linha. **Fila:** a frase não explicita espera de vaga (`rc 75`) nem falha de infraestrutura (`rc 71`). Esses casos seguem o rito da pista, com o pouso pendente até haver resultado válido. A fila independente segue. `anexo:x_1_aval.txt:1` · `CLAUDE.md:166–178` · `app/docs/CORTES.md:1240–1243` · `.claude/skills/suite-e-pistas/SKILL.md:15–24`

## 24/12 00:12 · sessao 6f4399a2d741 · FOLGA-TRABALHADA-RESOLVE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: encerrar a volta e levar os bloqueios ao DP; suíte inteira e sombra de certificação pendentes | onde: app/ponto/services/veredito_celula.py:844

## Bloqueios

1. **Folga efetiva pode ser gravada como trabalho normal na folha. FT-1, FT-8, pergunta 10.** No cenário R6, uma `FolgaDia` válida prevalece sobre a célula editada `trabalha=True`. A grade oferece a ação e o POST aceita, ordena as batidas e lavra `trabalhou`. A lavratura conserva `trabalha=True`. O fechamento entrega essa célula ao motor, que lê `trabalha` e põe o período em `resultado.periodos`, fora de `periodos_ft`. Mesmo com escala certa, a hora cai em `horas_trabalhadas` no mensal e no `DiaPago`, sem a rubrica de 100% que a mesma folga receberia com a célula alinhada. **Cura mínima:** fazer a apuração financeira desse ato consumir a natureza efetiva já julgada e exigir, no R6, a rubrica gravada nas duas portas. Se o recorte impedir essa alimentação, recusar integralmente a divergência até a cura. `app/ponto/tests/test_folga_trabalhada_resolve.py:200-212`, `app/escala/utils.py:1228-1253`, `app/ponto/portas/celula.py:1753-1788`, `app/ponto/services/fechamento.py:1003-1007,1241-1268,1470-1474`, `app/escala/models.py:1232-1241`, `app/ponto/motor_calculo_v2.py:2864-2913`, `app/ponto/services/dia_pago.py:185-198,236-242`.

2. **O ato regrava turno materializado de competência protegida. FT-5, FT-7, FT-12.** Com corte 21, use um par já em ordem numa folga de 21/12, ainda sem decisão, e um turno fechado em 20/12, na 12/2026 trancada. As batidas e o dia julgados pertencem à 01/2027 aberta. O ensaio conserva a geometria do vizinho e o POST passa. Mesmo sem flip, o serviço chama `recompute_turnos` de 20 a 22/12. A porta faz `DELETE` do recorte e `bulk_create`, trocando a linha materializada de 20/12. Com flip, o recorte explícito chega a ±2 dias, além do recorte do sinal da batida. **Cura mínima:** usar os vizinhos como leitura e limitar a materialização do ato ao dia autorizado, inclusive no sinal e no escritor de flip. `app/ponto/janelas.py:35-44`, `app/ponto/services/veredito_celula.py:550-559,583-605,696-710,782-799`, `app/ponto/services/flip_batida.py:95-104`, `app/ponto/signals.py:18-47,140-145`, `app/ponto/nucleo.py:40-87`, `app/ponto/models.py:1244-1261`.

3. **O flip dispara reconciliação de todo o vínculo. FT-12.** Abra uma folga que exige flip para alguém com um chamado vivo de adesão de outro período que já tem batida apurável. O POST chega a `anotar`, cujo `save` dispara o reconciliador sem recorte por dia. O sinal também chama `fechar_adesao_com_batida`, que pode fechar aquele chamado e gravar uma ocorrência. `calado()` impede a reentrada do cartório, mas o reconciliador e o fechamento de adesão continuam rodando. **Cura mínima:** suprimir esses consumidores amplos durante os flips agrupados e deixar o fechamento explícito cuidar do dia julgado. O próprio fechamento explícito também passa por `transicionar_com_pauta`, cujo coletor pode gravar Pauta por recusa S143 de pergunta ancorada de outra competência. A ausência de Pauta no caminho de sucesso dessa ação precisa de prova específica. `app/ponto/services/veredito_celula.py:254-260,735-747,825-832`, `app/ponto/registro_batida.py:393-403`, `app/ponto/signals.py:98-112,245-275`, `app/ponto/services/cartorio.py:122-132`, `app/chamados/reconciliador.py:1848-1907`, `app/colaboradores/services/pos_vinculo.py:17-50`, `app/chamados/models.py:381-400`, `app/chamados/services/disputa_emissao.py:2310-2323`, `app/chamados/services/fecho_runtime.py:114-169`.

4. **A oferta avulsa e a consulta plural divergem do ato. FT-2, FT-7, FT-11.** No cenário R8, com `S 23:00`, `S 23:00:30` e uma `S 06:00` atribuída ao dia seguinte, a grade vê duas marcas no alvo e mostra o botão. O clique recusa porque a ordenação absorveria a marca vizinha. A recusa é útil, mas só aparece depois do clique. Na plural, uma folga corrente com três marcas ou paga fora do sistema pode publicar `resolver_dia=True` como rota de admin, embora a grade mostre apenas impedimento e o POST recuse. **Cura mínima:** fazer a oferta acionável consultar o mesmo preparo completo sobre dados de leitura, publicar o impedimento onde hoje se anuncia a ação e repetir o ensaio sob trava no POST. `app/ponto/tests/test_folga_trabalhada_resolve.py:164-173,258-284,420-435`, `app/colaboradores/services/calendario.py:202-214,286-320,1032-1044`, `app/ponto/services/veredito_celula.py:557-605`, `app/templates/ponto/partials/_veredito_dia.html:59-65`, `app/chamados/services/tarefa_do_dia.py:773-789,867-875`.

5. **O veto exclusivo da folga esconde ações antigas. FT-11, FT-12.** Use o segundo cenário do R16, com folga, batidas, pergunta aberta e status irregular, e marque a competência como paga fora entre duas visitas. A BASE oferecia as opções antigas nesse dia. Na versão final, `resolver_outras_opcoes` segue verdadeiro, mas o veto K10 preenche `resolver_f1a_impedimento` e retira o formulário inteiro. A porta antiga de horário continua com suas próprias guardas, sem K10. **Cura mínima:** aplicar o veto da ação nova só ao botão novo e conservar as opções antigas sob as guardas que já usavam. `app/colaboradores/services/calendario.py:199-215,1034-1040`, `app/colaboradores/services/calendario.py:195-229` na BASE, `app/templates/colaboradores/partials/_calendario_grade.html:151-163`, `app/ponto/services/veredito_celula.py:273-285`, `app/ponto/tests/test_folga_trabalhada_resolve.py:441-475`.

## Respostas às perguntas

**1. Ramo antigo.** No POST sem a ação nova, a view mantém o despacho F1A, a interpretação de `data` e `datas`, `ato_humano` para `trabalhou` de um dia, a trilha das recusas e a reconciliação pós-veredito. No serviço, os novos guardas e a trava ampla ficam fora desse ramo. `trabalhou` continua em `simular_trabalhou`, com o mesmo flip, motivo e trilha. `faltou` e `justificado` continuam em `criar_ausencia`, com o mesmo aviso de abono. O cartório e o mensal síncrono continuam condicionados à entrega, e o log final antigo segue em `registrar_log`. Os novos `except` preservam a propagação anterior para as exceções que o ramo antigo já deixava subir. Isso preserva as portas antigas de escrita. A apresentação das opções muda no caso do bloqueio 5. `app/ponto/views.py:3580-3690`, `app/ponto/services/veredito_celula.py:622-674,704-750,782-902`, `app/ponto/registro_batida.py:327-340,389-406`.

**2. Atomicidade do dinheiro.** `flip_tipo` relê a marca e chama `anotar`. Com `mensal_no_ato`, o `save` e a trilha estrita entram na transação, e o agendamento normal sai. Retorno falso, `RuntimeError` ou `ValueError` no flip desfazem os flips anteriores. A recusa ao fechar o fio, o retorno ausente ou barrado de `julgar_celula` e a recusa do fechamento síncrono também desfazem o ato. Outras exceções que sobem do bloco desfazem a transação antes de qualquer sucesso da view. Se um mensal gravar e a próxima competência ou a trilha final falhar, o mesmo `atomic` desfaz ambos. `app/ponto/services/flip_batida.py:19-39,58-105`, `app/ponto/registro_batida.py:343-406`, `app/core/observ.py:94-140`, `app/ponto/services/veredito_celula.py:637-638,735-750,825-890`, `app/ponto/services/fechamento.py:2354-2376`.

Há saídas silenciosas distintas de exceção. O rabo retorna quando o colaborador está fora do universo da competência, mesmo com zero mensais lavrados. A recusa `sem_dia_da_jornada` do `DiaPago` motor também pode preservar o mensal e contar como processado. Um alvo elegível do POST que alcance uma dessas saídas ficou **[nao verificado]**. Falta provar esse encaixe pela porta real. `app/ponto/services/fechamento.py:1507-1514,1572-1587,2354-2369`.

**3. Competências protegidas.** Se a proteção já está gravada quando o POST a consulta, K10 barra TXT vigente e pagamento externo, C20 em modo acervo barra tranca, K9 barra holerite pessoal publicado e F6 barra mensal aprovado ou exportado. O ato confere a competência do dia julgado, a civil de cada marca e as do vizinho cujo pareamento mudaria. Se a marca de paga entrar entre oferta e clique, ela vence pela mesma trava de Empresa e o POST relê K10 antes de gravar. Se o Resolver tomar a trava primeiro, a marca aguarda o commit. A escrita de projeção no vizinho protegido está no bloqueio 2. Aprovação, tranca e publicação que ocorram depois da última leitura ainda têm a janela de concorrência do saldo O121 delimitado no brief. `app/ponto/services/veredito_celula.py:498-517,557-559,583-599,637-655,782-790,857-879`, `app/folha/services/competencia_paga.py:23-63,93-113`, `app/folha/export.py:601-619,711-742`, `app/chamados/juizes.py:1092-1107`, `app/ponto/janelas.py:87-113`, `app/ponto/services/fechamento.py:1646-1688,1784-1814,1421-1435`, `app/holerite/management/commands/processar_lote_holerite.py:125-132`.

**4. `mensal_no_ato`.** O único chamador encontrado que ativa a chave é o ato novo, com o repasse `flip_tipo → anotar`. A API aceita uso fora dele. `gerar_celulas_periodo` valida apenas um colaborador e um dia. `anotar` aceita a chave sem exigir contexto. `flip_tipo` exige `ato_humano=True` e um conjunto de dias diferente de `None`, inclusive vazio. Esses três caminhos podem suprimir o agendamento sem que a função garanta a relavra. Fila de encapsulamento, sem outro chamador de produção encontrado. `app/ponto/portas/celula.py:1465-1472,1545-1548`, `app/ponto/registro_batida.py:343-358,393-405`, `app/ponto/services/flip_batida.py:10-22,84-104`, `app/ponto/services/veredito_celula.py:686-689,733-742,871-874`.

**5. Oferta e POST.** O R8 dá um contraexemplo estável com botão exibido e recusa útil após o clique. A consulta plural fornece o contraexemplo sem explicação ao leitor: retorna a oferta para uma folga corrente ímpar ou protegida, sem carregar o motivo que a grade e o POST conhecem. Um caso estável da própria grade com botão exibido e POST sem texto útil ficou **[nao verificado]**. `app/ponto/tests/test_folga_trabalhada_resolve.py:258-284`, `app/colaboradores/services/calendario.py:202-214,286-320`, `app/ponto/services/veredito_celula.py:557-599`.

**6. Custo e efeito nos demais.** `fatos_do_periodo` soma normalmente **6 SELECTs por pessoa com pelo menos um dia corrente com batida**: ausências, folgas lançadas, células, vínculos, foto de folgas e feriados. São 5 sem vínculo para carregar a foto, e pode haver uma consulta adicional para geradoras faltantes e consultas pontuais de feriado conforme o ciclo e o dia. Pagam também pessoas cujos dias acabam classificados como trabalho. Chamam essa carga o vigia do fio, o furo sem canal, a lista de retidos da folha e a leitura de cadastro. Sem falha na carga, o predicado antigo para trabalho continua igual. Se uma pessoa levantar exceção na montagem do mapa compartilhado, a plural devolve `None` para as datas pendentes do chamador, inclusive quando o erro veio de outra pessoa. O total em execução ficou **[nao verificado]**. `app/ponto/precedencia.py:348-399,428-445`, `app/escala/alimentacao.py:54-103,146-162`, `app/core/feriados.py:97-100,135-168`, `app/escala/models.py:1523-1552`, `app/colaboradores/services/calendario.py:286-320,343-352`, `app/chamados/services/vigia_fio.py:389-391,640-645`, `app/chamados/services/furo_sem_canal.py:93-98`, `app/folha/fora_da_folha.py:61-77,242`, `app/escala/services/cadastro_realidade.py:552-557`.

**6b. `dia_das_batidas` no lote.** São **zero SELECTs por pessoa após a primeira chamada**. A carga sem corte julga o lote inteiro uma vez: um SELECT de batidas apuráveis e, se houver contexto e a carga estiver fria, um de células. Os vínculos já vêm em `_vinculos`. Essa carga pode repetir as leituras já feitas no corte `ate=agora`, pois o mapa sem corte tem cache separado. Cada chamada copia o mapa de PKs e a plural percorre todos os pares de `ofertas` para cada pessoa. Esse custo de CPU existe mesmo quando o mapa já está em memória. `app/ponto/turnos.py:3154-3233,3333-3349,3367-3382,3406-3409`, `app/ponto/status_dia.py:281-284`, `app/colaboradores/services/calendario.py:284-295`.

**7. Botão Pauta DP.** Pelo predicado da BASE, nenhum dia perde especificamente esse botão. Se já oferecia o Resolver, ou continua pelo ramo sem folga, ou guarda a oferta antiga em `resolver_outras_opcoes` antes de ligar a ação nova. Isso mantém o DP mesmo com impedimento financeiro. O checkbox sai em toda folga marcada pela ação nova, inclusive quando havia opções antigas, como o R16 exige. `app/templates/colaboradores/partials/_calendario_grade.html:154-161` na BASE, `app/colaboradores/services/calendario.py:1032-1040`, `app/templates/colaboradores/partials/_calendario_grade.html:151-163`, `app/ponto/tests/test_folga_trabalhada_resolve.py:453-475`.

**7b. Os nove itens.** A guarda de relógio, a forma da trava, `erro_lavrada`, as duas entradas de `CLASSIFICAR`, o dublê, a releitura no R11, a data do R9, o caso de falta lançada e o DP estão no retorno. A ordem de classes é Empresa → Colaborador → Batida. O conjunto de linhas é maior: a primeira construção travava as apuráveis em ordem de instante e PK, e o retorno trava todo o histórico cru, inclusive retratadas, por PK. O flip avulso trava uma marca e o par relâmpago trava as PKs selecionadas, em ordem de PK. A ampliação do conjunto de linhas faz parte do diff além da simples troca de forma da trava. `app/ponto/portas/celula.py:1468-1471`, `app/ponto/services/veredito_celula.py:637-649,674-680,857-862`, `app/core/tests/test_medida_turno_do_par.py:320,431`, `app/chamados/tests/test_e3_r3_c5_sem_banco.py:313`, `app/ponto/tests/test_folga_trabalhada_resolve.py:225-239,330-367,441-475,538-553`, `app/ponto/services/flip_batida.py:26-36`, `app/ponto/services/par_relampago_na_lista.py:183-193`, `x_5_decisao_da_volta.md:3-18`, `x_7_retorno.md:7-17`.

**8. Provas.** R1 verifica pelo POST PKs, horários, tipos, minutos, intervalo e trilha. R12 fotografa os registros antes e depois da recusa. R10 usa duas sessões e prova a ordem entre o pagamento externo e o resultado gravado. Falta o teste da rubrica no R6: ele termina no sucesso do POST, e o R10 soma `horas_trabalhadas + horas_folga_trabalhada`, de modo que uma troca de rubrica passa. Também faltam o vizinho protegido com par já ordenado, a comparação negativa entre plural e botão e a falha após uma primeira competência já ter sido gravada. No placar anexado, **nenhum M1–M14 morreu por erro**. Os dois `ERROR` estão no RED da BASE, no R6 de falta lançada e no R16 de DP. `app/ponto/tests/test_folga_trabalhada_resolve.py:78-145,206-239,241-284,370-402,420-475,565-615`, `x_3_placar.txt:5-20`.

**9. Texto para o admin.** Nas recusas financeiras antecipadas, sim. K10 e C20 formatam mês, ano e motivo. K9 e F6 fornecem a competência e o impedimento. O ato acrescenta “O caso é do DP” e a view devolve o toast com `recusas=()`. O col502 exemplifica o texto de holerite publicado. Isso cobre a recusa, enquanto o caminho de sucesso que pode acionar o coletor S143 está no bloqueio 3. `app/ponto/services/veredito_celula.py:498-517,652-655`, `app/ponto/services/fechamento.py:2072-2106`, `app/ponto/janelas.py:106-113`, `app/ponto/views.py:3646-3649,3672-3679`, `app/core/respostas.py:160-167`, `x_8_casos_na_sombra.txt:27-35`.

**10. Rubrica e casos da sombra.** Para uma célula `trabalha=False` como as de col444 e col899, o `trabalhou/admin` muda o status exibido para `ok`. O motor continua classificando pelo dia da jornada e leva o período a `periodos_ft`. A mesma partição usada por uma folga bem batida destina a hora a `horas_folga_trabalhada` com escala certa, a `horas_trabalhadas` sem escala certa ou à rubrica de feriado quando cabe dobra. Noturno e intrajornada têm apuração própria. Além disso, completar o terceiro dia que satisfaz A8 pode mudar o juízo de escala certa para toda a competência e, assim, a rubrica de outras folgas. A foto de atribuição e minutos vizinhos do ato não mede essa troca. O caso da célula editada está no bloqueio 1. `app/ponto/status_dia.py:113-158`, `app/ponto/motor_calculo_v2.py:2864-2913`, `app/ponto/calculador/regras.py:390-398,418-474`, `app/ponto/services/fechamento.py:1241-1268`, `app/ponto/services/dia_pago.py:228-268`, `app/escala/services/escala_certa.py:19-51`, `app/ponto/services/esmeril_espelho.py:81-91,119-130`, `app/ponto/services/veredito_celula.py:528-541`.

A sonda relata **217 → 569** para col444, **122 → 542** para col899, e recusa integral de col502 por holerite de 10/2026. Nos dois sucessos, mudou só o tipo da última marca do dia entre as PKs exibidas, a segunda execução foi idempotente e a sonda desfez os atos. O zero em `horas_folga_trabalhada` na sombra deixa a rubrica efetiva em produção **[nao verificado]**. Falta a leitura da classificação de escala certa e das rubricas do dia no mesmo cenário. A recusa do oráculo de col444 é o saldo O327 indicado no anexo. O alcance fornecido lista 18 dias de 13 pessoas, com 8 mudanças nos minutos do próprio dia. O efeito mensal desse censo ficou **[nao verificado]**. `x_8_casos_na_sombra.txt:4-38`, `x_4_alcance.txt:3-20`, `app/docs/BACKLOG.md:1557,1877`, `app/ponto/services/fechamento.py:1556-1570`.

**Fila 3.** Medição SQL e isolamento da falha na consulta plural. Vincular `mensal_no_ato` à transação que assume o mensal e verificar as saídas sem lavra. Completar as provas de rubrica, proteção do vizinho e falha após escrita financeira. O placar anexado registra controle verde e 14 mutantes mortos, e os três casos fornecidos são a sonda. A suíte inteira e a sombra de certificação seguem pendentes para esta entrega **[nao verificado]**. `app/colaboradores/services/calendario.py:286-352`, `app/ponto/services/fechamento.py:2354-2369`, `app/ponto/tests/test_folga_trabalhada_resolve.py:206-212,370-402,565-615`, `x_3_placar.txt:1-20`, `x_8_casos_na_sombra.txt:37-38`.

## 24/12 00:10 · sessao 4de5907b0b53 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: reconhecer auxiliares por instancia e conferir o leitor real antes de fechar a catraca | onde: app/core/management/commands/gerar_diagrama.py:914

A volta anexada registra 21.680 testes nas três partes, zero vermelhos, Ruff verde e 144 selos de host verdes. Na cópia, rodei os 28 testes de `test_piramide_dos_juizes` em memória, com um substituto para `BaseCommand` porque o Django não estava disponível. Os 28 passaram, inclusive a comparação com o leitor do host. A execução integral local da volta, a identidade Git da cópia e o impacto em produção ficam [nao verificado]. `x_3_volta.txt:1-11`, `app/core/management/commands/gerar_diagrama.py:1487`, `app/core/tests/test_piramide_dos_juizes.py:147`

## 1. Os oito itens de x_6

| Item | Veredito |
|---|---|
| Bloqueio 1 — quatro arestas diretas | **Curado nos quatro sítios.** `minutos_previstos_do_dia` chega a `eh_dia_trabalho` e `marcos_do_dia`; `classificar_falta` chega a `marcos_do_dia`; `veto_de_lancamento` chega a `eh_dia_trabalho`. Medi os quatro caminhos com um salto. O teste exige esse comprimento e o selo 1 confere as declarações. `app/escala/utils.py:2463`, `app/escala/utils.py:2466`, `app/escala/servico_jornada.py:439`, `app/ponto/precedencia.py:623`, `app/core/tests/test_piramide_dos_juizes.py:112` |
| Bloqueio 2 — sem chamador e desconhecimento | **Parcial. BLOQUEIA 2.** Expressões soltas deixaram de contar. `getattr(obj, nome)` direto ganha coordenada e a catraca acusa incerteza nova em corpo inscrito, mesmo com outro leitor. Ainda há leitor comprovável que sai como ambíguo, e incerteza de auxiliar fica fora da catraca. O caso de férias está abaixo. `app/core/management/commands/gerar_diagrama.py:682`, `app/core/management/commands/gerar_diagrama.py:774`, `app/core/management/commands/gerar_diagrama.py:1092`, `app/core/management/commands/gerar_diagrama.py:1116` |
| Fila 1 — auxiliares | **Curada nos exemplos de x_6.** Os caminhos por `_esc_vigente_do_dia`, `fatos_do_periodo` e `sem_veredito_entre` aparecem com testemunha. O de turno por `_turnos_do_colab_puro` também aparece. A omissão que sobra em outro caminho é o **BLOQUEIA 1** abaixo. `app/core/tests/test_piramide_dos_juizes.py:120`, `app/escala/utils.py:2391`, `app/ponto/precedencia.py:424`, `app/chamados/models.py:2132`, `app/ponto/turnos.py:3238` |
| Fila 2 — alcance do recálculo | **FILA 1, aberta.** Um segundo FE05 com `dias_saldo >= 1` escapa. Um segundo HL31 com `chip in ('todos', estado)`, recebendo `estado = x['estado']`, escapa e continua excluindo `lido` de `sem_ciencia`. A linha também sai da identidade da exceção, então deslocar uma impressão idêntica no mesmo escopo preserva a baixa. `app/ferias/models.py:219`, `app/holerite/views.py:1079`, `app/holerite/matriz.py:379`, `app/core/management/commands/gerar_diagrama.py:1035`, `app/core/tests/test_piramide_dos_juizes.py:70` |
| Fila 3 — crescimento das não classificadas | **FILA 2, aberta.** Movi K9 para as não classificadas com motivo arbitrário e a saída da guarda ficou idêntica. K10 também passa se declarado camada 1, embora combine o veredito de K6 com a marca externa. Reproduzi os dois casos em memória. `app/core/juizes.py:1616`, `app/core/juizes.py:1688`, `app/folha/services/competencia_paga.py:58`, `app/core/management/commands/gerar_diagrama.py:987`, `x_2_placar.txt:16` |
| Fila 4 — avulso do status | **FILA 3, aberta.** `status_do_dia_lavrado` segue inscrito e no passivo. Seu corpo delega ao lote, que a API e o espelho usam diretamente. Chamador dinâmico exclusivo do avulso [nao verificado]. `app/core/juizes.py:208`, `app/core/juizes.py:2027`, `app/ponto/status_dia.py:219`, `app/api/views.py:1467`, `app/ponto/services/espelho.py:180`, `app/docs/LEIS.md:139` |
| Fila 5 — certificação do RED | **FILA 4, aberta.** O RED chegou a asserções e ainda registrou 10 `ERROR`, todos listados em testes do mapa. As rodadas N1–N9 têm `FAIL` e zero `ERROR` registrados. O motivo exato das falhas históricas está limitado pelo placar resumido. `x_2_placar.txt:2-11` | [nao verificado]
| Fila 6 — `desempacota` | **Curada pelo contrato atual.** O mapa lê o valor final de `JUIZES`. Uma expansão com família válida entra pelo resultado e `{**{}}` falha por registro vazio. Existem testes para ambas as bordas. `app/core/mapa/contrato.py:158`, `app/core/mapa/contrato.py:177`, `app/core/tests/test_selo_mapa_contrato.py:152`, `app/core/tests/test_selo_mapa_contrato.py:197` |

## 2. Leituras que somem no código vivo

**BLOQUEIA 1 — composição 2→2 ausente e sem incerteza.** Ao reencontrar um chamado encerrado, `ChamadoColaborador.abrir` chama `existente._renascer_por_premissa_viva`. Para colaborador ativo, fora de cascata e com módulo sujeito à tranca, o auxiliar consulta `_dia_em_competencia_trancada`, que chama `competencia_do_chamado`. Um `batida_ausente` com célula ligada em competência trancada é o caso concreto do teste do produtor. O censo perde o método no receptor retornado pelo ORM. O fallback só liga o método por nome único quando ele próprio é autoridade candidata. Medi o par ausente e zero incerteza nos dois saltos. Os selos 1 e 2 se calam. `app/chamados/models.py:1006`, `app/chamados/models.py:1021`, `app/chamados/models.py:1111`, `app/chamados/models.py:1145`, `app/chamados/tests/test_decidir642.py:35`, `app/core/juizes.py:303`, `app/core/juizes.py:309`, `app/core/management/commands/gerar_diagrama.py:914`

A mesma omissão ocorre no caminho do status inscrito. O avulso delega ao lote usado pela API. O lote consulta a `CargaDaJanela`, cujo pareamento chega a `periodos_do_dia` quando lê os papéis da ata. `_carga.turnos` e `_carga.dias_encerrados` ficam sem ligação e sem incerteza no censo medido. `app/core/juizes.py:208`, `app/api/views.py:1467`, `app/ponto/status_dia.py:219`, `app/ponto/status_dia.py:283`, `app/ponto/turnos.py:3371`, `app/ponto/turnos.py:3384`, `app/ponto/turnos.py:3238`, `app/ponto/turnos.py:1645`

**BLOQUEIA 2 — leitor real fica indistinguível de homônimo.** A tela de férias chama `checar_fracionamento`, que constrói `AgendamentoFerias(...)` e chama `.clean()` na mesma expressão. O censo deu zero leitores demonstrados para esse juiz e registrou como ambíguos tanto o construtor explícito quanto `super().clean()` de `DeviceColaborador`. Removi em memória a chamada de `checar_fracionamento`. A pré-validação passou a devolver lista vazia até para uma quarta fração, e a catraca do selo 4 continuou verde. A dúvida é nomeada no censo, mas o teste aceita qualquer motivo em `nao_sei`. `app/ferias/views.py:260`, `app/ferias/services.py:321`, `app/ferias/services.py:330`, `app/ferias/models.py:357`, `app/colaboradores/models.py:927`, `app/core/tests/test_piramide_dos_juizes.py:78`

## 3. O que passa errado e o que reprova certo

| Selo | Errado que passa | Certo que fica vermelho |
|---|---|---|
| 1 — camadas e arestas | **BLOQUEIA 1.** O par `ChamadoColaborador.abrir → competencia_do_chamado` fica invisível. A troca de camada de K10 também conserva o verde (**FILA 2**). `app/chamados/models.py:1021`, `app/chamados/models.py:1145`, `app/core/juizes.py:1617` | Declarar esse par real dá `declaracao sem aresta`. **FILA 5:** o inverso também ocorre. `cobranca_orfa` chama com `fortes=True`, que retorna antes da batida. Retirar a exceção faz o selo acusar `1 le 2` pelo ramo inalcançável. `app/core/management/commands/gerar_diagrama.py:1007`, `app/escala/services/regeneracao.py:138`, `app/chamados/juizes.py:131`, `app/core/juizes.py:2032` |
| 2 — ciclos | **BLOQUEIA 1.** K9 já chama K6. Plantei em K6 a chamada de volta `_juizes["k9"](...)`, com K9 na tabela do módulo. O ciclo executável fica com uma única aresta no grafo. `app/folha/export.py:670`, `app/folha/export.py:732`, `app/core/management/commands/gerar_diagrama.py:622`, `app/core/management/commands/gerar_diagrama.py:1015` | **FILA 5.** Em K6, `if TYPE_CHECKING: assinatura = competencia_fechada_para_celula` gera a volta fictícia e fecha o ciclo com a chamada real de K9. Conferi os dois grafos em memória. `app/folha/export.py:670`, `app/folha/export.py:732`, `app/core/management/commands/gerar_diagrama.py:769`, `app/core/management/commands/gerar_diagrama.py:1015` |
| 3 — recálculo | **FILA 1.** Os segundos sítios FE05 e HL31 acima passam com o passivo atual. `app/core/management/commands/gerar_diagrama.py:1035`, `app/core/management/commands/gerar_diagrama.py:1043` | **FILA 1.** Acrescentar o predicado de `pode_agendar` como exemplo dentro de `{% comment %}` em `saldo.html` produz uma ocorrência excedente. Conferi que o detector passa de um para dois sítios. `app/templates/ferias/saldo.html:46`, `app/ferias/models.py:233`, `app/core/management/commands/gerar_diagrama.py:1074` |
| 4 — sem chamador | **BLOQUEIA 2.** Retirar a chamada da pré-validação de férias passa. Uma simples coincidência no template também pode manter um órfão em `nao_sei`. `app/ferias/services.py:330`, `app/core/management/commands/gerar_diagrama.py:844`, `app/core/tests/test_piramide_dos_juizes.py:84` | Um consumidor correto do avulso com `ler = getattr; ler(status_dia, "status_do_dia_lavrado")(colab, dia)` deixa o juiz em `sem`. Ao dar baixa no passivo devido ao novo consumidor, o selo reprova. Reproduzi a classificação em memória. `app/ponto/status_dia.py:201`, `app/core/management/commands/gerar_diagrama.py:774`, `app/core/juizes.py:2027` |
| Catraca de incertezas | **FILA 6.** Trocar o fallback de `marcos_do_dia` para consultar `data + timedelta(days=1)` preserva a mesma impressão aceita, apesar de pedir o dia errado. A catraca ficou verde em memória. `app/escala/models.py:1280`, `app/core/juizes.py:2042`, `app/core/management/commands/gerar_diagrama.py:1116` | **FILA 6.** Em K9, usar `getattr(juizes, "competencia_entregue")` com `juizes` importado de `folha.export` preserva a chamada. O resolvedor descarta a identidade do módulo e acusa despacho literal novo. Reproduzi em memória. `app/folha/export.py:732`, `app/core/management/commands/gerar_diagrama.py:756`, `app/core/management/commands/gerar_diagrama.py:776` |

## 4. N1 a N9

Os nove morreram por `FAIL` no placar, sem erro de carga registrado. N1–N6 atingiram testes específicos coerentes com o defeito. Para N7–N9, o placar identifica o selo atingido, mas a asserção exata e a alteração aplicada ficam [nao verificado]. Nenhum traceback histórico foi fornecido. `x_2_placar.txt:3-11` [nao verificado]

| Mutante | O que a falha sustenta |
|---|---|
| N1 | Travessia recursiva de auxiliares até a primeira autoridade e origem em inicializador de constante. `x_2_placar.txt:3`, `app/core/tests/test_piramide_dos_juizes.py:373`, `app/core/tests/test_piramide_dos_juizes.py:387` |
| N2 | Resolução por instância, distinção de homônimo e consequência na matriz. `x_2_placar.txt:4`, `app/core/tests/test_piramide_dos_juizes.py:395` |
| N3 | Incerteza nova, repetida ou morta, mesmo havendo leitor demonstrado. `x_2_placar.txt:5`, `app/core/tests/test_piramide_dos_juizes.py:414` |
| N4 | Cadeia de apelidos de módulo, aresta ascendente e ciclo no ensaio. `x_2_placar.txt:6`, `app/core/tests/test_piramide_dos_juizes.py:440` |
| N5 | Reexportação renomeada e encadeada, com controle contra reexportação local fictícia. `x_2_placar.txt:7`, `app/core/tests/test_piramide_dos_juizes.py:452`, `app/core/tests/test_piramide_dos_juizes.py:464` |
| N6 | Dois casos de expressão solta, separados das entregas efetivas de valor no mesmo teste. `x_2_placar.txt:8`, `app/core/tests/test_piramide_dos_juizes.py:478` |
| N7 | Teste de camadas e caminhos dos laudos. Qual camada, aresta ou testemunha falhou [nao verificado]. `x_2_placar.txt:9`, `app/core/tests/test_piramide_dos_juizes.py:97` |
| N8 | Falharam a forma do passivo e a sua comparação com o recálculo. Campo alterado [nao verificado]. `x_2_placar.txt:10`, `app/core/tests/test_piramide_dos_juizes.py:70`, `app/core/tests/test_piramide_dos_juizes.py:134` |
| N9 | Falhou o selo 1. Qual asserção de universo, declaração, matriz ou passivo falhou [nao verificado]. `x_2_placar.txt:11`, `app/core/tests/test_piramide_dos_juizes.py:51` |

## 5. Custo

- **Por rodada de `test_piramide_dos_juizes`.** A coleta lê **800 Python + 288 HTML uma vez**, 1.088 leituras. O censo analisa os 800 Python e varre os 288 templates. O selo 3 repete as duas passagens sobre as fontes já em memória. Arestas, ciclos, leitores e incertezas reutilizam o censo. Na rodada local com cache frio, contei **2.227 chamadas a `ast.parse`** na classe viva, incluindo 623 reexports e quatro análises pontuais. Os ensaios de mutantes acrescentaram **sete leituras de arquivos e 137 chamadas a `ast.parse`**. `app/core/management/commands/gerar_diagrama.py:629`, `app/core/management/commands/gerar_diagrama.py:855`, `app/core/management/commands/gerar_diagrama.py:956`, `app/core/management/commands/gerar_diagrama.py:1066`, `app/core/tests/test_piramide_dos_juizes.py:42`, `app/core/tests/test_piramide_dos_juizes.py:147`, `app/core/tests/test_piramide_dos_juizes.py:183`, `app/core/tests/test_piramide_dos_juizes.py:220`, `app/core/tests/test_piramide_dos_juizes.py:236`, `app/core/tests/test_piramide_dos_juizes.py:261`
- **Por `gerar_diagrama`.** O censo P3 roda **zero vezes**. O caminho antigo faz oito coletas para as portas e uma para a cobertura do mapa. São **9 passagens completas de Python com `--check` (7.200 leituras)** e **10 na geração normal (8.000)**. As oito chamadas de porta analisam 799 fontes cada, pulando o arquivo que define a porta. Em cada cobertura medi também 2.652 fontes de testes coletadas e 81 análises de pendentes. A cobertura com leitores acrescentou 800 ASTs de produção e 13 de reexports. Esses números são das passagens de cobertura e portas canônicas. O comando integral ainda consulta fontes pontuais, inspeciona rotas e lê smokes. O total dessas leituras e o tempo incremental na volta ficam [nao verificado]. `app/core/management/commands/gerar_diagrama.py:120`, `app/core/management/commands/gerar_diagrama.py:210`, `app/core/management/commands/gerar_diagrama.py:1262`, `app/core/management/commands/gerar_diagrama.py:1343`, `app/core/management/commands/gerar_diagrama.py:1455`, `app/core/portas_da_tela.py:130`

## 24/12 00:08 · sessao ca1cc84dad01 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 5 | fila 0 | proximo: corrigir o alcance do selo, revisar as 11 declaracoes e concluir a leitura dos pares restantes | onde: app/core/management/commands/gerar_diagrama.py:938

## 1. Os seis bloqueios de camada

**Os seis estão curados na classificação.** Os corpos abaixo sustentam a camada 2, inclusive quando recebem um veredito já calculado pelo produtor. A unidade do ADR é a pergunta respondida pela função. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:19`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:30`

| Laudo | Resultado da leitura do corpo |
|---|---|
| x_4 nº 1 · Dia de trabalho | **Curado.** Com célula, lê `trabalha`. Sem célula, combina o ciclo com o veredito do feriado. Uma segunda-feira prevista vira folga quando o feriado alcança aquele vínculo. `app/core/juizes.py:1530`, `app/escala/models.py:1234`, `app/escala/models.py:1516`, `app/escala/models.py:1548` |
| x_4 nº 11 · Dia do turno da batida | **Curado.** `turnos_do_colab` carrega o histórico, resolve o vínculo e entrega ao pareador os papéis que `periodos_do_dia` devolve. Uma batida gravada como `S` pode abrir o turno quando a ata lhe atribui `E`. `app/core/juizes.py:217`, `app/core/juizes.py:1541`, `app/ponto/turnos.py:1880`, `app/ponto/turnos.py:3238`, `app/ponto/turnos.py:1910`, `app/ponto/turnos.py:1931`, `app/ponto/turnos.py:1645`, `app/ponto/turnos.py:1389` |
| x_4 nº 15 · Dia aberto descontada a sobra | **Curado.** Cruza os períodos que o motor julgou abertos com as sobras já vinculadas. Um período aberto às 08h sai da resposta se a sobra estiver vinculada à sua entrada. Uma sobra sem vínculo preserva o período. `app/core/juizes.py:1545`, `app/ponto/juiz_dia_aberto.py:12`, `app/ponto/services/fechamento.py:1290`, `app/ponto/services/fechamento.py:593`, `app/escala/services/leitor_celula.py:321` |
| x_4 nº 16 · Marco ocupado pela batida | **Curado.** `_match_marcos` usa os papéis do turno, lê os pares de pausa e consulta o veredito de adequação do cadastro. Com jornada prevista das 08h às 17h e turno realizado das 14h às 23h, ambas as pontas distam mais de três horas e o alinhamento por papel cede ao alinhamento por custo. `app/core/juizes.py:1546`, `app/escala/utils.py:468`, `app/escala/utils.py:628`, `app/escala/utils.py:641`, `app/escala/utils.py:660`, `app/ponto/motor_calculo_v2.py:2319` |
| x_4 nº 18 · Intervalo entre batidas | **Curado.** Lê pares marcados no turno pelo pareador e aplica o piso de 15 minutos. Um par já marcado de 10 minutos fica de fora e um de 20 minutos entra. A leitura do parecer anterior passa pelos carimbos que o pareador entrega no turno. `app/core/juizes.py:1548`, `app/ponto/turnos.py:482`, `app/ponto/turnos.py:527`, `app/ponto/turnos.py:781`, `app/ponto/turnos.py:1305` |
| x_5 nº 84 · Pares de batida do colaborador | **Curado.** É a pergunta irmã da nº 11, no mesmo corpo. O teste fornece duas batidas gravadas como `S`, às 22h e às 06h. Com os papéis `E` e `S` da ata, exige um par fechado de 480 minutos, atribuído ao dia da entrada. `app/core/juizes.py:743`, `app/core/juizes.py:752`, `app/core/juizes.py:1620`, `app/ponto/turnos.py:1864`, `app/ponto/tests/test_premarcacao_sem_marcos.py:414`, `app/ponto/tests/test_premarcacao_sem_marcos.py:434` |

## 2. Leituras reais conferidas

- **Prontidão → `dia_sem_trabalho`.** A leitura existe e é 2→1. Sem o snapshot utilizável, com previsto zero e uma ausência parcial na grade, `prontidao` chama `classificar_causa`. O classificador consulta `dia_sem_trabalho` usando `trabalha` e a ata trazidos pelo produtor. Uma única parcial com zero minuto previsto e sem jornada positiva suprimida passa pela consulta e sai como `sem_escala`. O veredito seleciona o ramo do classificador, e a prontidão só aproveita da causa a distinção `afastado` / `sem_escala`. `app/core/juizes.py:1593`, `app/core/juizes.py:1610`, `app/core/juizes.py:1955`, `app/folha/export.py:1223`, `app/folha/export.py:1272`, `app/folha/causas.py:28`, `app/folha/causas.py:51`, `app/folha/causas.py:80`, `app/folha/causas.py:162`, `app/ponto/supra_juiz.py:85`, `app/chamados/juizes.py:515`, `app/escala/services/leitor_celula.py:562`
- **As quatro leituras de instância apontadas em x_6 existem e estão declaradas.** `minutos_previstos_do_dia` consulta `eh_dia_trabalho` e `marcos_do_dia`. `classificar_falta` consulta `marcos_do_dia`. `veto_de_lancamento` consulta `eh_dia_trabalho`. Os carregadores delegam ao juiz do vínculo, que devolve `EscalaColaborador` ou `None`. São leituras de perguntas distintas. A classificação corrigida faz as duas leituras de `eh_dia_trabalho` serem 2→2. `app/core/juizes.py:1923`, `app/core/juizes.py:1933`, `app/core/juizes.py:1935`, `app/core/juizes.py:1967`, `app/escala/utils.py:2391`, `app/escala/utils.py:2457`, `app/escala/utils.py:2463`, `app/escala/utils.py:2466`, `app/escala/servico_jornada.py:63`, `app/escala/servico_jornada.py:439`, `app/ponto/precedencia.py:623`, `app/escala/alimentacao.py:240`
- **Turno e precedência.** `turnos_do_colab` lê vínculo, virada e períodos da ata. `_match_marcos` lê o juiz do intervalo e o do status do marco. `fatos_do_dia` lê, pelo corpo de lote, vínculo, folga lançada e feriado. `periodos_do_dia` lê a virada pela montagem das lâmpadas sobre o DNA. Esses caminhos entregam o veredito de cada pergunta ao leitor. `app/core/juizes.py:1927`, `app/core/juizes.py:1957`, `app/core/juizes.py:1959`, `app/core/juizes.py:2009`, `app/ponto/turnos.py:298`, `app/ponto/turnos.py:1645`, `app/ponto/turnos.py:1931`, `app/escala/utils.py:328`, `app/escala/utils.py:468`, `app/ponto/precedencia.py:288`, `app/ponto/precedencia.py:417`, `app/ponto/precedencia.py:424`, `app/ponto/precedencia.py:445`, `app/escala/models.py:1553`, `app/ponto/juiz_batida.py:269`, `app/ponto/management/commands/gerar_celulas.py:55`
- **Competência do chamado e respostas sem veredito.** `competencia_do_chamado` usa a data do catálogo, admite o degrau da batida com vínculo, virada e ata e incorpora dias de perguntas vivas. Na lista de respostas sem veredito, a forma avulsa delega ao lote, que consulta o juiz da resposta e, com `ignorar_tranca=False`, o juiz da tranca. `app/core/juizes.py:1711`, `app/core/juizes.py:1785`, `app/chamados/juizes.py:118`, `app/chamados/juizes.py:134`, `app/chamados/juizes.py:2646`, `app/chamados/juizes.py:2659`, `app/ponto/turnos.py:3074`, `app/ponto/turnos.py:3238`, `app/chamados/models.py:2098`, `app/chamados/models.py:2132`
- **Competência paga.** K10 está na camada 2 e lê K6. Um TXT vigente produz a fonte `exportacao`. Sem TXT vigente, uma marca externa ativa produz `paga_fora_do_sistema`. K1 e C19 alcançam K10 pela guarda da competência, que consome a fonte `exportacao`. K9 lê K6 para a metade TXT e consulta a publicação do lote para a metade holerite. `app/core/juizes.py:1617`, `app/core/juizes.py:1684`, `app/core/juizes.py:1686`, `app/core/juizes.py:1688`, `app/core/juizes.py:1875`, `app/folha/services/competencia_paga.py:23`, `app/folha/services/competencia_paga.py:58`, `app/folha/export.py:732`, `app/folha/export.py:911`, `app/folha/export.py:1195`, `app/chamados/services/tarefa_do_dia.py:621`, `app/ponto/services/fechamento.py:2089`, `app/ponto/services/fechamento.py:1963`, `app/ponto/services/fechamento.py:1902`, `app/ponto/services/fechamento.py:1920`

## 3. Declarações sem leitura alcançável

| Achado | Declarações e contraexemplo |
|---|---|
| **BLOQUEIA 1 · Regeneração, 2 pares** | `cobranca_orfa` → vínculo e → virada. Com `marcos_faltantes` e apenas `batida_id` no contexto, o caminho chama `dia_do_fato(fortes=True)` e devolve `None` antes do degrau da batida. Se houver `data_turno` válido, devolve a data antes desse mesmo degrau. A leitura do catálogo permanece. O próprio passivo já documenta o corte para `periodos_do_dia`, que o censo alcança pelo mesmo ramo. `app/core/juizes.py:1915`, `app/core/juizes.py:1917`, `app/core/juizes.py:1919`, `app/core/juizes.py:2033`, `app/escala/services/regeneracao.py:138`, `app/escala/services/regeneracao.py:151`, `app/chamados/juizes.py:118`, `app/chamados/juizes.py:131` |
| **BLOQUEIA 2 · Abertura de chamado, 2 pares** | `ChamadoColaborador.abrir` → virada e → períodos da ata. Na abertura sem célula e com contexto contendo apenas `batida_id`, `_celula_de` também fixa `fortes=True`. A junção devolve `None` antes do pareamento que o selo usa como testemunha das duas composições. `app/core/juizes.py:1777`, `app/core/juizes.py:1779`, `app/chamados/models.py:1057`, `app/chamados/models.py:1335`, `app/chamados/juizes.py:131`, `app/ponto/turnos.py:1645`, `app/ponto/turnos.py:298` |
| **BLOQUEIA 3 · Tarefa do dia, 1 par** | C19 → Flip. Para um dia passado que cai no calendário por falta de oferta na carga corrente, `resolver_dia_oferecido_nas_datas` chama `contexto_calendario` com `com_resolver_f1a=False`, o padrão. A oferta é lida e a simulação que consultaria `decidir_tipo_estrito` fica atrás de `if com_resolver_f1a`. `app/core/juizes.py:1865`, `app/chamados/services/tarefa_do_dia.py:781`, `app/colaboradores/services/calendario.py:330`, `app/colaboradores/services/calendario.py:365`, `app/colaboradores/services/calendario.py:1005`, `app/colaboradores/services/calendario.py:207`, `app/ponto/services/veredito_celula.py:432` |
| **BLOQUEIA 4 · Tarefa do dia, 4 pares** | C19 → F6, totais da competência, tolerância e dia encerrado. Para F6, a carga e o calendário consultam `motivo_que_barra_ato_humano` com `conferir_f6=False`. Mesmo um mensal aprovado sem TXT, que F6 reconheceria, fica fora dessa consulta. Para os outros três pares, o calendário pede o resumo de abertos, que chama `folha_manda(somente_abertos=True)`. Mesmo com mensal gravado, esse ramo lê `turnos_abertos` e pula `_ler_folha`, o caminho do censo para os totais e para o recálculo que lê tolerância e encerramento. `app/core/juizes.py:1877`, `app/core/juizes.py:1881`, `app/core/juizes.py:1891`, `app/core/juizes.py:1903`, `app/chamados/services/tarefa_do_dia.py:621`, `app/colaboradores/services/calendario.py:942`, `app/ponto/services/fechamento.py:2043`, `app/ponto/services/fechamento.py:2092`, `app/ponto/janelas.py:104`, `app/colaboradores/services/calendario.py:784`, `app/ponto/services/espelho.py:404`, `app/relatorios/cartao_pela_celula.py:351`, `app/relatorios/cartao_pela_celula.py:55` |
| **BLOQUEIA 5 · Conversas que seguram o fecho, 2 pares** | `reconciliar_por_ausencia` e `pode_executar_csf` → tranca da pergunta. A consulta de conversas passa `ignorar_tranca=True` e o `or` pula o juiz da tranca. Uma resposta com instante e texto, sem validação nem materialização, segue segurando a conversa mesmo em dia trancado. A consulta à resposta existe nos dois caminhos. `app/core/juizes.py:1821`, `app/core/juizes.py:1977`, `app/chamados/services/silencio_ausencia.py:102`, `app/ponto/supra_juiz.py:713`, `app/ponto/supra_juiz.py:758`, `app/ponto/supra_juiz.py:789`, `app/chamados/models.py:2132` |

**O selo fica verde nesses casos.** Reexecutei em memória o censo e a comparação do selo 1 sobre a cópia. Os 180 pares declarados ganharam testemunha estática, com zero `declaracao sem aresta`. A única violação bruta foi a aresta já inscrita no passivo de `cobranca_orfa` → `periodos_do_dia`. O selo acusa a declaração quando o par some do grafo, como no mutante que remove a chamada de K9 a K6. Nos casos acima, o grafo preserva a aresta porque percorre o corpo auxiliar sem levar os argumentos fixos do chamador. `app/core/juizes.py:1653`, `app/core/juizes.py:2032`, `app/core/management/commands/gerar_diagrama.py:938`, `app/core/management/commands/gerar_diagrama.py:1005`, `app/core/tests/test_piramide_dos_juizes.py:51`, `app/core/tests/test_piramide_dos_juizes.py:316`

**Cobertura restante.** Ficou [nao verificado] o juízo semântico par a par dos demais caminhos de pergunta viva, porta alcançável, fábrica, retenção, reconciliação, tarefa do dia, classificação da exportação, status lavrado, CSF e fechamentos de turno. O censo estático cobriu a tabela inteira. A identificação exata das seis alterações do commit `0fae1dd50` em relação à rodada anterior e o efeito em produção ficam [nao verificado]. `app/core/juizes.py:1653`, `app/core/juizes.py:1725`, `app/core/juizes.py:1751`, `app/core/juizes.py:1789`, `app/core/juizes.py:1833`, `app/core/juizes.py:1937`, `app/core/juizes.py:1969`, `app/core/juizes.py:1977`

## 24/12 00:06 · sessao 697b744d9d83 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | x_6 confirma divergências no J06, mas o trecho fornecido não identifica um caso por pessoa e dia | proximo: preencher o controle nominal de x_5 ou do detalhe de x_6 e rodar a sonda na cópia descartável | onde: x_6_medida_2212.md:36

Sonda entregue sem execução. Cada chamada mede uma empresa, uma competência e uma faixa do universo ordenado por PK. A sonda troca uma passagem por vez e compara a saída da mesma porta. O J21 é localizado na primeira ocorrência de `_data_local(b.timestamp)` e o J22 e o J23 são reapurados na versão da cópia. `--conferir` valida a cobertura das competências de 2026, e `--conferir --janeiro` recebe a foto de 01/2027 separadamente. [app/ponto/services/fechamento.py:255] [app/ponto/tests/test_contract_no_batida_date.py:334] [app/ponto/services/fechamento.py:1045] [não verificado]

```python
import sys

sys.dont_write_bytecode = True

import argparse
import ast
import copy
import inspect
import io
import json
import logging
import os
import re
import shlex
import signal
import textwrap
import time
from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stderr, redirect_stdout
from datetime import date, datetime, timedelta
from types import FunctionType
from unittest.mock import patch

OUT = sys.stdout
ANO_COMP = ("2026-10", "2026-11", "2026-12", "2027-01")
J = tuple(f"J{i:02}" for i in range(1, 24))
MOTOR = frozenset(J[5:19] + J[20:23])
UM_DIA = timedelta(days=1)
ESTADO = {"universo": 0, "erros": 0, "etapa": "argumentos"}


class Incompleta(Exception):
    pass


class Prazo(BaseException):
    pass


class Silencio(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def emitir(tipo, **dados):
    print(json.dumps(dict(tipo=tipo, **dados), default=lambda d: d.isoformat(),
                     ensure_ascii=False, allow_nan=False), file=OUT, flush=True)


def col(pk):
    return f"col{pk:03d}"


def exigir(condicao, motivo):
    if not condicao:
        raise Incompleta(motivo)


def fonte(fn):
    linhas, inicio = inspect.getsourcelines(fn)
    return ast.parse(textwrap.dedent("".join(linhas))), inicio


def forma(no):
    return ast.dump(no, include_attributes=False)


def achar(raiz, texto, *, total=1, ordem=1):
    modelo = forma(ast.parse(texto).body[0])
    encontrados = []
    for no in ast.walk(raiz):
        if isinstance(no, ast.expr):
            candidato = ast.Expr(value=no)
        elif isinstance(no, ast.stmt):
            candidato = no
        else:
            continue
        if forma(candidato) == modelo:
            encontrados.append(no)
    encontrados.sort(key=lambda n: (n.lineno, n.col_offset))
    exigir(len(encontrados) == total and 1 <= ordem <= total, "ancora")
    return encontrados[ordem - 1]


def compilar(fn, arvore, inicio):
    raiz = arvore.body[0]
    raiz.decorator_list = []
    raiz.returns = None
    raiz.args.defaults = []
    raiz.args.kw_defaults = [None] * len(raiz.args.kwonlyargs)
    for no in ast.walk(raiz.args):
        if isinstance(no, ast.arg):
            no.annotation = None
    ast.fix_missing_locations(arvore)
    ast.increment_lineno(arvore, inicio - 1)
    ns = {}
    exec(compile(arvore, inspect.getsourcefile(fn), "exec"), fn.__globals__, ns)
    codigo = ns[fn.__name__].__code__
    exigir(codigo.co_freevars == fn.__code__.co_freevars, "closure")
    return codigo


def recortar(fn, transformar, **nomes):
    arvore, inicio = fonte(fn)
    transformar(arvore.body[0])
    codigo = compilar(fn, arvore, inicio)
    novo = FunctionType(codigo, dict(fn.__globals__, **nomes), fn.__name__,
                        fn.__defaults__, fn.__closure__)
    novo.__kwdefaults__ = fn.__kwdefaults__
    return novo


def expressao(texto):
    return ast.parse(texto, mode="eval").body


def chamada(nome, *args):
    return ast.Call(func=ast.Name(id=nome, ctx=ast.Load()), args=list(args), keywords=[])


def trocar_nos(arvore, trocas):
    class Instrumentar(ast.NodeTransformer):
        def visit(self, no):
            novo = trocas.get(id(no))
            return ast.copy_location(novo, no) if novo is not None else super().visit(no)
    Instrumentar().visit(arvore)


def instalar(pilha, fn, specs, ganchos, extra=None):
    arvore, inicio = fonte(fn)
    raiz = arvore.body[0]
    trocas = {}
    for j, texto, bruto, total, ordem, mascarada in specs:
        no = achar(raiz, texto, total=total, ordem=ordem)
        if isinstance(no, ast.Assign):
            no = no.value
        exigir(id(no) not in trocas, "ancora sobreposta")
        trocas[id(no)] = chamada("_sonda_evento", ast.Constant(j), no,
                                 expressao(bruto), expressao(mascarada))
        caminho = "app/" + inspect.getsourcefile(fn).rsplit("/app/", 1)[-1]
        emitir("ANCORA", lugar=j, onde=f"{caminho}:{inicio + no.lineno - 1}")
    trocar_nos(arvore, trocas)
    if extra is not None:
        extra(raiz)
    pilha.enter_context(patch.dict(fn.__globals__, ganchos))
    pilha.enter_context(patch.object(fn, "__code__", compilar(fn, arvore, inicio)))


def s(j, texto, bruto, total=1, ordem=1, mascara="False"):
    return (f"J{j:02}", texto, bruto, total, ordem, mascara)


def classe_erro(exc):
    if isinstance(exc, Incompleta) and exc.args and exc.args[0] in {
        "sem mensal", "sem rubricas", "alvo mudou", "alvo ausente", "erro interno",
        "data hora invalida",
    }:
        return exc.args[0]
    return type(exc).__name__


def controle(texto):
    if texto is None:
        return None
    m = re.fullmatch(
        r"([1-4])/([0-9]{4}-[0-9]{2})/(col[0-9]{3,})/"
        r"([0-9]{4}-[0-9]{2}-[0-9]{2})/(J[0-9]{2})", texto,
    )
    exigir(m is not None, "formato controle")
    emp, comp, pessoa, dia, j = m.groups()
    exigir(comp in ANO_COMP and j in J, "escopo controle")
    return int(emp), comp, pessoa, date.fromisoformat(dia), j


def conferir(janeiro, esperado):
    ESTADO["etapa"] = "consolidacao"
    comps = ("2027-01",) if janeiro else ANO_COMP[:3]
    chaves = {(e, c) for e in range(1, 5) for c in comps}
    lotes = defaultdict(list)
    for linha in sys.stdin:
        if linha.startswith('{"tipo": "LOTE",'):
            r = json.loads(linha)
            chave = r["empresa"], r["comp"]
            if chave in chaves:
                lotes[chave].append(r)

    completo = set(lotes) == chaves
    viu_controle = False
    exposicao_j06 = Counter()
    for chave, rs in sorted(lotes.items()):
        rs.sort(key=lambda r: r["inicio"])
        cursor = 0
        total, foto = rs[0]["total"], rs[0]["foto"]
        tabela = {j: Counter() for j in J}
        pares = defaultdict(Counter)
        for r in rs:
            n = r["fim"] - r["inicio"]
            certo = (
                r["inicio"] == cursor and 0 < n <= total
                and r["total"] == total and r["foto"] == foto
                and n == r["universo"] and not r["erros"] and r["integro"]
            )
            completo &= certo
            cursor = r["fim"]
            ESTADO["universo"] += r["universo"]
            ESTADO["erros"] += r["erros"]
            if esperado is not None:
                prova = [*esperado[:3], esperado[3].isoformat(), esperado[4]]
                viu_controle |= r["controle"] == prova and r["controle_visto"]
            for j, valores in r["lugares"].items():
                tabela[j].update(valores)
            for origem, valores in r["pares"].items():
                pares[origem].update(valores)
        completo &= cursor == total
        exposicao_j06[chave[1]] += tabela["J06"]["divergencias"]
        emitir("CONSOLIDADO", empresa=chave[0], comp=chave[1], foto=foto,
               total=total, lugares=tabela, pares=pares)

    exposicao_ok = all(exposicao_j06[c] > 0 for c in ("2026-11", "2026-12"))
    # x_6_medida_2212.md:36-37 contém a exposição conjunta, sem o caso nominal.
    controle_ok = (janeiro and esperado is None) or viu_controle
    if not janeiro:
        controle_ok &= exposicao_ok
    emitir("VALIDACAO", universo_completo=completo, controle_nominal=viu_controle,
           exposicao_J06=dict(exposicao_j06))
    return 0 if completo and controle_ok and not ESTADO["erros"] else 2


def executar(a, esperado):
    from django.db import connection, transaction
    from django.utils import timezone as tz

    from chamados import reconciliador
    from chamados.models import ChamadoColaborador, PerguntaDisputa
    from chamados.services import disputa_emissao as de
    from chamados.services import materializacao as mat
    from colaboradores.models import Empresa
    from escala import utils as grade
    from escala.models import CelulaDia
    from ponto import janelas, motor_calculo_v2 as motor, propositor, registro_batida, turnos
    from ponto.calculador import nucleo
    from ponto.management.commands.e6_oraculo import InsumosDoDono
    from ponto.models import Batida, FechamentoMensal
    from ponto.services import dia_pago as dp
    from ponto.services import fechamento as fech

    foto = datetime.fromisoformat(a.foto)
    exigir(tz.is_aware(foto), "foto sem fuso")
    foto = tz.localtime(foto)
    inicio_execucao = tz.localtime(tz.now())
    inicio_relogio = time.monotonic()
    ano, mes = map(int, a.comp.split("-"))
    meta = (a.empresa, a.comp)
    estado = {}
    lugares = {j: Counter() for j in J}
    pares = {"motor": Counter(), "turnos_de_batidas": Counter()}
    sem_apuracao = set()
    sem_referencia = defaultdict(set)
    vistos = set()
    achou_controle = False
    log_erros = []

    def log_seguro(logger, registro):
        if registro.levelno < logging.ERROR:
            return
        if (registro.msg == "best-effort falhou: operacao=%s %s causa=%r"
                and registro.args and registro.args[0] == "tipo_marco_divergente"):
            return
        log_erros.append(registro.levelno)

    def prazo(signum, frame):
        raise Prazo()

    def pk_de(bruto):
        if isinstance(bruto, datetime):
            candidatos = estado["instantes"].get(motor.localizar(bruto), ())
            return next(iter(candidatos)) if len(candidatos) == 1 else None
        return getattr(bruto, "pk", None)

    def entrada_do_periodo(quando, frame):
        # Mesma identificação de entrada crua usada em x_2, inclusive na saída de p_atual.
        while frame:
            loc = frame.f_locals
            periodo = loc.get("p_atual")
            if periodo is not None and periodo.saida is not None:
                if motor.localizar(periodo.saida) == motor.localizar(quando):
                    return periodo.entrada
            if (frame.f_code.co_name == "calcular_periodo"
                    and frame.f_code.co_filename.endswith("/ponto/motor_calculo_v2.py")):
                return loc.get("entrada")
            frame = frame.f_back
        return quando

    def dia_julgado(j, bruto):
        mapa = estado["mapa"]
        if j == "J04":
            dias = {mapa.get(pk_de(ts)) for ts in bruto}
            return next(iter(dias)) if len(dias) == 1 else None
        if j == "J05":
            return turnos.dia_do_turno_da_batida(estado["colab"], tentativa=(bruto, "E"))
        if j in ("J10", "J11"):
            bruto = entrada_do_periodo(bruto, sys._getframe(2).f_back)
        return mapa.get(pk_de(bruto))

    def evento(j, antigo, bruto, mascarada):
        nonlocal achou_controle
        if j not in estado.get("ativos", ()) or (j == "J05" and not estado.get("f6")):
            return antigo
        estado["ordem"][j] += 1
        ordem = estado["ordem"][j]
        alvo = estado["alvo"]
        if alvo is not None:
            if (j, ordem) == alvo[:2]:
                exigir(antigo == alvo[2] and not mascarada, "alvo mudou")
                estado["atingiu"] = True
                return alvo[3]
            return antigo

        cr = lugares[j]
        cr["passagens"] += 1
        novo = dia_julgado(j, bruto)
        if novo is None:
            cr["sem_referencia"] += 1
            sem_referencia[j].add(col(estado["colab"].pk))
        elif novo != antigo:
            cr["divergencias"] += 1
            pessoa = col(estado["colab"].pk)
            if esperado is not None and esperado[:3] == (*meta, pessoa):
                if esperado[4] == j and esperado[3] in (antigo, novo):
                    achou_controle = True
            if mascarada:
                cr["sem_efeito"] += 1
            else:
                estado["candidatos"].append((j, ordem, antigo, novo))
        return antigo

    def kwargs_do_motor(raiz):
        calls = [
            n for n in ast.walk(raiz)
            if isinstance(n, ast.Call) and isinstance(n.func, ast.Name)
            and n.func.id == "_lavrar_dia_pago"
            and any(k.arg == "versao" and isinstance(k.value, ast.Constant)
                    and k.value.value == "motor" for k in n.keywords)
        ]
        exigir(len(calls) == 1, "chamada lavrar")
        n = copy.deepcopy(calls[0])
        n.func.id = "_sonda_linhas"
        return n

    def linhas_em_memoria(raiz):
        # app/ponto/services/dia_pago.py:354-384
        ultimo = raiz.body[-2]
        exigir(isinstance(ultimo, ast.With), "persistencia DiaPago")
        achar(ultimo, "DiaPago.objects.bulk_create(novas)")
        exigir(forma(raiz.body[-1]) == forma(ast.parse("return len(novas)").body[0]),
               "retorno DiaPago")
        raiz.body[-2:] = [ast.copy_location(ast.Return(value=expressao("novas")), ultimo)]

    def fechamento_em_memoria(raiz):
        no = achar(raiz, "leitura[colab.pk] = _forma_da_leitura(fechamento, retornar_objeto)")
        no.value = chamada("_sonda_mensal", no.value, kwargs_do_motor(raiz))

    def colher_mensal(obj, linhas):
        estado["linhas"] = linhas
        return obj

    def colher_par(dia, entrada, saida, ini, fim):
        if estado.get("base_motor") and saida is not None:
            estado["pares_motor"].add(
                (pk_de(entrada), pk_de(saida), dia, ini, fim, motor.localizar(entrada),
                 motor.localizar(saida))
            )
        return dia

    def gancho_par(raiz):
        no = achar(raiz, "_prev_dj = data_jornada")
        no.value = chamada("_sonda_par", no.value, *map(expressao, (
            "entrada", "saida", "data_ini", "data_fim",
        )))

    def colher_turnos(resultado):
        if estado.get("base_motor"):
            for t in resultado:
                e, s_ = pk_de(t.entrada), pk_de(t.saida)
                pks = tuple(b.pk for b in t.batidas)
                estado["turnos_fatia"].add((e, s_, t.data_turno, pks))
        return resultado

    def gancho_turnos(raiz):
        retornos = [n for n in raiz.body if isinstance(n, ast.Return)]
        exigir(len(retornos) == 1 and isinstance(retornos[0].value, ast.Call)
               and isinstance(retornos[0].value.func, ast.Name)
               and retornos[0].value.func.id == "parear_turnos", "retorno turnos")
        retornos[0].value = chamada("_sonda_turnos", retornos[0].value)

    def cortar_registro(raiz):
        # Executa dedup, F6 e colisão. Para antes da primeira escrita.
        corte = achar(raiz, "dia_do_evento = data_turno if data_turno is not None else timestamp")
        raiz.body[raiz.body.index(corte):] = ast.parse("return None, conflito").body

    registrar_em_memoria = recortar(registro_batida.registrar_batida, cortar_registro)

    def registrar_f6(*args, **kw):
        estado["f6"] = True
        try:
            return registrar_em_memoria(*args, **kw)
        finally:
            estado["f6"] = False

    def cortar_ancora(raiz):
        ns = [
            n for n in raiz.body if isinstance(n, ast.Assign)
            and isinstance(n.value, ast.Call) and isinstance(n.value.func, ast.Name)
            and n.value.func.id == "registrar_batida"
        ]
        exigir(len(ns) == 1, "plantio ancora")
        no = ns[0]
        no.value.func.id = "_sonda_registrar"
        raiz.body[raiz.body.index(no):] = [ast.copy_location(ast.Return(no.value), no)]

    ancora_em_memoria = recortar(mat._materializar_resposta_data_hora, cortar_ancora,
                                 _sonda_registrar=registrar_f6)

    def cortar_porta(raiz):
        alvo = achar(raiz, "_batida_ok = _materializar_resposta_data_hora("
                           "disputa, p, request_user, erros)")
        blocos = [n for n in raiz.body if isinstance(n, ast.Try) and alvo in ast.walk(n)]
        exigir(len(blocos) == 1, "porta da ancora")
        alvo.value.func.id = "_sonda_ancora"
        raiz.body[raiz.body.index(blocos[0]):] = [
            ast.copy_location(ast.Return(alvo.value), blocos[0])
        ]

    def sem_escrita(*args, **kwargs):
        return None

    porta_ancora = recortar(
        mat._materializar_uma, cortar_porta, _sonda_ancora=ancora_em_memoria,
        trilha_do_veto_k6=sem_escrita, _carimbar_recusa=sem_escrita,
        _anotar_espera_163=sem_escrita,
    )
    lavra_em_memoria = recortar(dp.lavrar, linhas_em_memoria)
    hooks = {"_sonda_evento": evento, "_sonda_par": colher_par,
             "_sonda_turnos": colher_turnos, "_sonda_mensal": colher_mensal,
             "_sonda_linhas": lavra_em_memoria}
    M = motor.MotorBase
    provas = [
        (de._orfao_resolvido_cross_meianoite, [
            s(1, "_tz.localtime(t.entrada.timestamp).date()", "t.entrada"),
            s(2, "_tz.localtime(t.saida.timestamp).date()", "t.saida"),
        ], None),
        (grade.montar_grade_prevista_periodo_por_turno, [
            s(3, "locs[_k][0].date()", "locs[_k][3]"),
        ], None),
        (nucleo.minutos_do_oraculo, [s(4, "tu[0].date()", "tu")], None),
        (janelas.competencia_fechada, [
            s(5, "_tz.localtime(timestamp).date()", "timestamp"),
        ], None),
        (motor._periodos_pelo_marco, [
            s(6, "localizar(b.timestamp).date()", "b"),
            s(7, "localizar(e).date()", "e", mascara="localizar(e) in _dmap"),
            s(8, "localizar(k).date()", "k", mascara="localizar(k) in _dmap"),
        ], None),
        (M._dia_do_turno_do_par, [s(9, "_ent.date()", "_ent")], None),
        (M._previsto_do_dia, [s(10, "quando.date()", "quando")], None),
        (M._intervalo_descontado_no_dia, [s(11, "quando.date()", "quando")], None),
        (M._julgar_pontualidade, [
            *(s(j, "e.date()", "entrada", 5, j - 11) for j in range(12, 17)),
            s(17, "localizar(entrada).date()", "entrada"),
        ], None),
        (M.calcular_mes, [
            s(18, "entrada_local.date()", "entrada_local", 2, 1,
              "entrada_local in _dia_turno_juiz"),
            s(19, "data_jornada = _prev_dj", "entrada_local"),
        ], gancho_par),
        (propositor.dia_posicional_completo, [
            s(20, "_tzp.localdate(b.timestamp)", "b"),
        ], None),
        (fech.apurar_por_fatia, [s(21, "_data_local(b.timestamp)", "b", 2, 1)], None),
        (fech.recalcular_fechamento_mes, [
            s(22, "timezone.localtime(b.timestamp).date()", "b"),
            s(23, "timezone.localtime(_p_orf.entrada).date()", "_p_orf.entrada"),
        ], fechamento_em_memoria),
        (turnos.turnos_de_batidas, [], gancho_turnos),
    ]

    def contar_linhas():
        return {m.__name__: m.objects.count()
                for m in (Batida, CelulaDia, FechamentoMensal)}

    def reducao_pares(ini, fim):
        referencia = defaultdict(set)
        for t in estado["juiz"]:
            referencia[(pk_de(t.entrada), pk_de(t.saida))].add(t.data_turno)
        mapa = estado["mapa"]
        unicos = {"motor": {}, "turnos_de_batidas": {}}
        for e, s_, dia, lo, hi, te, ts in estado["pares_motor"]:
            ref = mapa.get(e)
            if lo is None or hi is None or not any(
                d is not None and lo <= d <= hi for d in (dia, ref)
            ):
                continue
            unicos["motor"][(te, ts, dia)] = (e, s_, dia, ref)
        for e, s_, dia, pks in estado["turnos_fatia"]:
            ref = mapa.get(e if e is not None else s_)
            if e

[truncado em 20000 de 36397 caracteres]

## 24/12 00:05 · sessao 40a43950669a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 24/12 00:05 · sessao 40283ecbdfe1 · IA-LEITURAS-LENTAS · construtor · origem=Code

RESUMO: achado | proximo: Code roda RED-CERTO e suíte nas pistas, depois opus verifica o diff | onde: app/chamados/services/fila_por_causa.py:206

## Diff resumido

- `particionar()` carrega colaborador e célula, entrega a fila ao mesmo juiz do dia e faz uma chamada de eleição em lote. Erros da eleição sobem ao chamador. Cada disputa eleita é julgada uma vez por PK, com colaborador, empresa, perguntas e decisões carregados em lote. A tranca e o juiz recebem as mesmas instâncias de pergunta. A ordem da fila e a precedência das gavetas seguem pelo laço original. `app/chamados/services/fila_por_causa.py:160,206,216,231`
- `toques()` lê o mapa de dias da partição e consulta o juiz quando recebe uma partição sem a chave `dias`. As três âncoras do registro foram conferidas contra a base. `app/chamados/services/fila_por_causa.py:240,316,329,364`, `app/core/juizes.py:500,806,808`
- O contador de chamados sem dia carrega `colaborador_id` e a data da célula. A API inclui `sem_dia_do_fato` somente com `sem_dia=1`. Em Python, `idade_e_vazao()` continua entregando a resposta integral por padrão. `app/chamados/services/juizes_do_dia.py:92`, `app/chamados/services/fila.py:88,134`, `app/api/views_mensageria.py:687`

## RED esperado

| RED | Falha esperada na base | Mutantes que o caso deve matar |
|---|---|---|
| R-1 | Seis chamados de colaboradores distintos, na mesma empresa e competência, geram mais consultas que um. O teste também confere os dias e a ordem dos PKs na gaveta. `app/chamados/tests/test_fila_por_causa.py:294` | M1 volta a buscar a célula por chamado. M4 volta a consultar a tranca por pergunta. `app/chamados/juizes.py:104,1109,1197` |
| R-2 | Container e destino entram na gaveta `respondido_a_decidir`, mas o juiz recebe duas chamadas para o mesmo PK. `app/chamados/tests/test_fila_por_causa.py:312` | M2 julga duas vezes. M3 deixa o destino fora da gaveta. `app/chamados/services/fila_por_causa.py:206,226,238` |
| R-3 | Os dias vêm das perguntas das disputas. Recalculá-los na chamada a `toques(p=p)` quebra a asserção de zero consultas. `app/chamados/tests/test_fila_por_causa.py:327`, `app/chamados/juizes.py:204` | M5 recalcula os dias. `app/chamados/services/fila_por_causa.py:330` |
| R-4 | O contador mantém total zero e universos de um e seis, mas a carga antiga acrescenta uma consulta por célula. `app/chamados/tests/test_e0_juizes_contador.py:144`, `app/chamados/juizes.py:104` | M7 retira a célula da carga. `app/chamados/services/juizes_do_dia.py:93` |
| R-5 | O GET padrão traz `sem_dia_do_fato` e chama o contador. Com `sem_dia=1`, o teste exige o contador inteiro e confere a igualdade dos demais campos. `app/api/tests/test_api_mensageria_fila.py:91` | M6 calcula o contador em toda chamada da rota. `app/api/views_mensageria.py:687` |

Os controles cobrem o dia trancado em uma empresa e aberto na outra, disputa fechada, precedência do container sobre o destino, suporte, batida fora do posto, fila vazia e equivalência da idade integral. `app/chamados/tests/test_fila_por_causa.py:336,355,367,382,393`, `app/api/tests/test_api_mensageria_fila.py:112`

**Verificações executadas.** `py_compile` compilou os sete arquivos sem gravar bytecode. `git diff --check` passou e cada patch abaixo passou separadamente em `git apply --check` contra a cópia. `app/chamados/services/fila_por_causa.py:139`, `app/chamados/services/fila.py:88`, `app/chamados/services/juizes_do_dia.py:75`, `app/api/views_mensageria.py:669`, `app/chamados/tests/test_fila_por_causa.py:294`, `app/chamados/tests/test_e0_juizes_contador.py:144`, `app/api/tests/test_api_mensageria_fila.py:91`

**Nas pistas.** A sessão está sem Django funcional ou banco. RED na base, verde na cópia, morte dos mutantes, suíte e equivalência de gavetas, ordem e dias no caso de 5.664 chamados ficam [nao verificado]. A igualdade de consultas pedida em R-1 cobre uma empresa e uma competência. A tranca consulta por empresa e competência distintas, e o degrau fraco por timestamp ainda pode pedir pareamento individual. `app/chamados/tests/test_fila_por_causa.py:294`, `app/chamados/juizes.py:144,1197`

## Quem mais lê

- O assistente lê seis campos de idade e recebe o quadro por causa com toques e alavanca. Os testes da fila também chamam `idade_e_vazao()` diretamente. `mensageria/nucleo/ferramentas.py:1166,1448`, `app/api/views_mensageria.py:1613`, `app/chamados/tests/test_f9_contador_bate_com_a_lista.py:187`
- A navbar usa a mesma partição para toques e bloqueios e grava o placar. Os comandos de causa e classe A leem o quadro e a gaveta de respostas, respectivamente. O placar do Code lê a saída de causa e o total de toques. `app/core/management/commands/lavrar_badge_navbar.py:63,91`, `app/chamados/management/commands/fila_por_causa.py:13`, `app/chamados/management/commands/validar_classe_a.py:60`, `bin/placar_code.sh:218,223`
- O pré-fechamento lê os bloqueios. A pauta semanal lê os toques e a gaveta de grade errada. `app/folha/management/commands/pre_fechamento.py:46`, `app/escala/services/fase_12x36.py:268`, `app/chamados/services/fila_por_causa.py:410`

`LEI-AKITA: origem=app/chamados/services/fila_por_causa.py:160 e app/chamados/services/fila.py:88, testemunha=app/chamados/juizes.py:177,1308 e app/chamados/models.py:2082, RED=app/chamados/tests/test_fila_por_causa.py:294,312,327 e app/chamados/tests/test_e0_juizes_contador.py:144 e app/api/tests/test_api_mensageria_fila.py:91, quem-mais-le=app/api/views_mensageria.py:687,1613 e app/core/management/commands/lavrar_badge_navbar.py:63 e app/escala/services/fase_12x36.py:268, juizes novos=0, padrao=single source of truth`

## Mutantes

**M1 — tira a célula da carga da partição. Caso R-1.** `app/chamados/tests/test_fila_por_causa.py:294`

```diff
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -158,7 +158,7 @@
     # Sem `colaborador__posto`/`__praca` no select_related (JUIZ-VARREDURA-1 volta 5, L-111): o lugar do feriado
     # deixou de ler o posto do cadastro na volta 4 e nenhum leitor desta funcao le posto ou praca do colaborador.
     fila = list((qs_na_fila() if base is None else base)
-                .select_related('colaborador', 'celula'))
+                .select_related('colaborador'))
     dias = dias_do_fato(fila)
 
     dd = [d for d in dias.values() if d]
```

**M2 — volta a julgar por chamado. Caso R-2.** `app/chamados/tests/test_fila_por_causa.py:312`

```diff
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -204,12 +204,11 @@
         previstos[cel.colaborador_id].add(cel.data)
 
     eleitas = disputas_do_chamado_em_lote([ch.pk for ch in fila])
-    a_decidir = _disputas_com_resposta_a_decidir(eleitas.values())
     gavetas = {k: [] for k, _r, _d, _a in GAVETAS}
     for ch in fila:
         feriados = por_mun.get(getattr(munis[ch.pk], 'pk', None)) or set()
         gavetas[_gaveta_de(ch, dias.get(ch.pk), turnos, previstos, feriados,
-                           colabs_fase, eleitas.get(ch.pk), a_decidir)].append(ch)
+                           colabs_fase, eleitas.get(ch.pk))].append(ch)
     return {'total': len(fila), 'gavetas': gavetas, 'lido_em': timezone.now(), 'dias': dias}
 
 
@@ -228,14 +227,14 @@
         return {pk for pk, d in disputas.items() if d.respostas_sem_veredito(perguntas=perguntas[pk])}
 
 
-def _gaveta_de(ch, dia, turnos, previstos, feriados, colabs_fase, disp, a_decidir):
+def _gaveta_de(ch, dia, turnos, previstos, feriados, colabs_fase, disp):
     """O degrau que este chamado ocupa. -> chave da gaveta"""
     if eh_solicitacao(ch):
         return 'suporte_outra_fila'
     from chamados.catalogo.natureza import MODULOS_DO_ADMIN_VALIDAR
     if ch.modulo_origem in MODULOS_DO_ADMIN_VALIDAR:
         return 'batida_fora_do_posto'
-    if disp is not None and disp.pk in a_decidir:
+    if disp is not None and _disputas_com_resposta_a_decidir([disp]):
         return 'respondido_a_decidir'
     if dia and dia in feriados:
         return 'feriado_nao_lido'
```

**M3 — elege só pelo container. Caso R-2.** `app/chamados/tests/test_fila_por_causa.py:312`

```diff
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -203,7 +203,7 @@
                                         data__gte=ini).only('colaborador_id', 'data'):
         previstos[cel.colaborador_id].add(cel.data)
 
-    eleitas = disputas_do_chamado_em_lote([ch.pk for ch in fila])
+    eleitas = disputas_do_chamado_em_lote([ch.pk for ch in fila], perguntas=())
     a_decidir = _disputas_com_resposta_a_decidir(eleitas.values())
     gavetas = {k: [] for k, _r, _d, _a in GAVETAS}
     for ch in fila:
```

**M4 — pergunta fora de `tranca_da_consulta`. Caso R-1.** `app/chamados/tests/test_fila_por_causa.py:294`

```diff
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -216,16 +216,12 @@
 def _disputas_com_resposta_a_decidir(eleitas):
     from django.db.models import prefetch_related_objects
 
-    from chamados.juizes import tranca_da_consulta
-
     disputas = {d.pk: d for d in eleitas}
     if not disputas:
         return set()
     prefetch_related_objects(list(disputas.values()), 'colaborador__empresa', 'perguntas__decisoes')
     perguntas = {pk: list(d.perguntas.all()) for pk, d in disputas.items()}
-    # A tranca da consulta guarda o resultado pela identidade da pergunta.
-    with tranca_da_consulta([p for grupo in perguntas.values() for p in grupo]):
-        return {pk for pk, d in disputas.items() if d.respostas_sem_veredito(perguntas=perguntas[pk])}
+    return {pk for pk, d in disputas.items() if d.respostas_sem_veredito(perguntas=perguntas[pk])}
 
 
 def _gaveta_de(ch, dia, turnos, previstos, feriados, colabs_fase, disp, a_decidir):
```

**M5 — `toques` recalcula os dias. Caso R-3.** `app/chamados/tests/test_fila_por_causa.py:327`

```diff
--- a/app/chamados/services/fila_por_causa.py
+++ b/app/chamados/services/fila_por_causa.py
@@ -327,11 +327,8 @@
     # um pareamento por colaborador sobre a fila inteira -- fazer duas vezes na
     # mesma requisicao derrubou o worker da mensageria por timeout em 11/09.
     p = p if p is not None else particionar(base)
-    if 'dias' in p:
-        dias = p['dias']
-    else:
-        from chamados.juizes import dias_do_fato
-        dias = dias_do_fato([c for chs in p['gavetas'].values() for c in chs])
+    from chamados.juizes import dias_do_fato
+    dias = dias_do_fato([c for chs in p['gavetas'].values() for c in chs])
     fora, total, solicitacoes = [], 0, 0
     for chave, rotulo, dono, acao in GAVETAS:
         chs = p['gavetas'][chave]
```

**M6 — a rota calcula o contador sempre. Caso R-5.** `app/api/tests/test_api_mensageria_fila.py:91`

```diff
--- a/app/api/views_mensageria.py
+++ b/app/api/views_mensageria.py
@@ -684,7 +684,7 @@
     if not _token_ok(request):
         return JsonResponse({'erro': 'nao autorizado'}, status=403)
     from chamados.services import fila
-    return JsonResponse(fila.idade_e_vazao(com_sem_dia=(request.GET.get('sem_dia') == '1')))
+    return JsonResponse(fila.idade_e_vazao())
 
 
 @require_GET
```

**M7 — tira a célula da carga do contador. Caso R-4.** `app/chamados/tests/test_e0_juizes_contador.py:144`

```diff
--- a/app/chamados/services/juizes_do_dia.py
+++ b/app/chamados/services/juizes_do_dia.py
@@ -90,8 +90,7 @@
     from chamados.models import ChamadoColaborador
 
     qs = ChamadoColaborador.objects.filter(status_local__in=VIVOS)
-    vivos = list(qs.select_related('celula').only(
-        'id', 'colaborador_id', 'celula_id', 'celula__data', 'contexto_json', 'modulo_origem'))
+    vivos = list(qs.only('id', 'colaborador_id', 'celula_id', 'contexto_json', 'modulo_origem'))
     dias = dias_do_fato(vivos)
     sem = [c for c in vivos if dias.get(c.pk) is None]
     por_modulo = Counter(c.modulo_origem or '(sem modulo)' for c in sem)
```

## 24/12 00:04 · sessao 0f7d541c461c · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | a foto de produção e a duração das passadas estão [nao verificado] | proximo: rodar a sonda em cópia autorizada | onde: app/ponto/motor_calculo_v2.py:2827

Sonda não executada. A parte dos 59 casos observa o motor pela porta de fechamento em memória e usa `turnos_do_colab` e `dia_das_batidas` como referência. A parte do propositor usa as linhas abertas materializadas das empresas 1 a 4 na foto e mede o veto pela chamada real do reconciliador. `app/ponto/services/fechamento.py:678`, `app/ponto/services/fechamento.py:1007`, `app/ponto/turnos.py:1864`, `app/ponto/turnos.py:3041`, `app/chamados/reconciliador.py:84`

```python
# Entrada por stdin, a partir de app/, com DJANGO_SETTINGS_MODULE da cópia:
# python -B - --schema ESQUEMA_DA_COPIA
# A sonda usa PostgreSQL, conforme app/config/settings/saas.py:84.
import argparse
import datetime as dt
import functools
import logging
import multiprocessing as mp
import re
import signal
import sys
import time
from collections import Counter, defaultdict
from contextlib import contextmanager
from unittest.mock import patch
from zoneinfo import ZoneInfo

sys.dont_write_bytecode = True

from django.conf import settings
from django.db import connection, connections, transaction
from django.utils import timezone

UM_DIA = dt.timedelta(days=1)
LOTE = 16
NUCLEOS = 4
SEGUNDOS_POR_PESSOA = 8 * 60
CONTROLE = (922, "2026-12-16", "07:09", "23:39")
FONTE_MOTOR = "app/ponto/motor_calculo_v2.py:2798"
FONTE_JUIZ = "app/ponto/turnos.py:3041"
FONTE_POS = "app/ponto/propositor.py:341"
FONTE_VETO = "app/chamados/reconciliador.py:114"

# x_4_casos_m14_mede.py.txt:8. Dia civil, minuto local, dia usado no anexo,
# dia do cabeçalho do anexo e minutos do anexo, na ordem das 59 linhas.
DADO = """
439  2026-10-11 02:22 2026-10-10 2026-10-11 81
439  2026-10-11 07:28 2026-10-10 2026-10-11 0
516  2026-09-23 07:04 2026-09-22 2026-09-23 0
788  2026-09-26 03:54 2026-09-25 2026-09-26 59
788  2026-09-26 06:00 2026-09-25 2026-09-26 0
820  2026-10-06 00:11 2026-10-05 2026-10-06 0
879  2026-10-17 08:00 2026-10-16 2026-10-17 0
922  2026-09-27 12:09 2026-09-26 2026-09-27 0
949  2026-10-17 01:32 2026-10-16 2026-10-17 0
277  2026-10-03 06:56 2026-10-02 - 0
277  2026-10-19 06:56 2026-10-18 - 0
354  2026-09-24 07:01 2026-09-24 2026-09-23 475
354  2026-09-25 07:01 2026-09-25 2026-09-24 476
81   2026-11-12 00:05 2026-11-11 2026-11-12 0
130  2026-10-30 07:06 2026-10-29 2026-10-30 0
174  2026-11-15 05:30 2026-11-14 2026-11-15 62
219  2026-11-14 07:03 2026-11-13 2026-11-14 1
220  2026-11-11 06:00 2026-11-10 2026-11-11 0
250  2026-11-07 08:00 2026-11-06 2026-11-07 0
515  2026-10-28 07:10 2026-10-27 2026-10-28 0
820  2026-10-29 00:43 2026-10-28 2026-10-29 0
820  2026-11-04 00:32 2026-11-03 2026-11-04 0
922  2026-10-26 07:00 2026-10-25 2026-10-26 970
922  2026-10-27 03:35 2026-10-25 2026-10-27 65
922  2026-10-28 07:02 2026-10-27 2026-10-28 964
922  2026-10-29 04:07 2026-10-27 2026-10-29 174
1011 2026-11-04 06:09 2026-11-03 2026-11-04 0
37   2026-11-15 02:00 2026-11-15 2026-11-14 0
200  2026-10-30 02:00 2026-10-30 2026-10-29 0
727  2026-11-11 01:00 2026-11-11 2026-11-10 0
841  2026-11-16 03:53 2026-11-16 2026-11-15 0
999  2026-11-10 07:56 2026-11-10 2026-11-09 479
999  2026-11-11 07:51 2026-11-11 2026-11-10 467
220  2026-12-20 07:00 2026-12-19 2026-12-20 913
250  2026-12-19 08:00 2026-12-18 2026-12-19 0
382  2026-12-18 00:58 2026-12-17 2026-12-18 239
382  2026-12-19 01:27 2026-12-18 2026-12-19 215
382  2026-12-20 03:01 2026-12-19 2026-12-20 119
474  2026-12-18 01:00 2026-12-17 2026-12-18 239
474  2026-12-19 01:00 2026-12-18 2026-12-19 240
474  2026-12-20 01:00 2026-12-19 2026-12-20 0
474  2026-12-21 01:00 2026-12-20 2026-12-21 0
627  2026-12-18 07:06 2026-12-17 2026-12-18 653
865  2026-12-14 05:24 2026-12-13 2026-12-14 0
922  2026-12-11 05:51 2026-12-10 2026-12-11 0
922  2026-12-16 07:09 2026-12-15 2026-12-16 990
922  2026-12-19 06:16 2026-12-18 2026-12-19 187
1052 2026-12-10 06:11 2026-12-09 2026-12-10 0
1052 2026-12-13 11:00 2026-12-12 2026-12-13 0
1069 2026-12-09 01:05 2026-12-08 2026-12-09 292
1102 2026-12-19 01:00 2026-12-18 2026-12-19 354
1103 2026-12-21 00:22 2026-12-20 2026-12-21 0
37   2026-12-15 02:00 2026-12-15 2026-12-14 0
272  2026-12-04 00:42 2026-12-04 2026-12-03 0
515  2026-12-07 01:51 2026-12-07 2026-12-06 0
852  2026-12-16 01:00 2026-12-16 2026-12-15 0
857  2026-12-06 00:59 2026-12-06 2026-12-05 0
992  2026-12-18 00:00 2026-12-18 2026-12-17 0
1105 2026-12-18 02:00 2026-12-18 2026-12-17 0
"""
CASOS = defaultdict(list)
for ordem, linha in enumerate(DADO.strip().splitlines(), 1):
    cid, dia, hora, usado, cabecalho, minutos = linha.split()
    CASOS[int(cid)].append((ordem, dia, hora, usado, cabecalho, int(minutos)))

MUDO = {*range(10, 14), *range(28, 34), *range(53, 60)}


def col(cid):
    return f"col{cid:03d}"


def local(ts):
    return timezone.localtime(ts) if timezone.is_aware(ts) else ts


def instante(ts):
    return local(ts).isoformat() if ts is not None else "-"


def minuto(ts):
    return local(ts).strftime("%Y-%m-%d %H:%M")


def lista_datas(dias):
    return ",".join(sorted(str(d) for d in set(dias) if d is not None)) or "-"


def membros(t):
    return {b.pk for b in (*t.batidas, t.entrada, t.saida) if b is not None}


def linha_turno(prefixo, t):
    ent = instante(t.entrada.timestamp) if t.entrada else "-"
    sai = instante(t.saida.timestamp) if t.saida else "-"
    return f"{prefixo} dia={t.data_turno} entrada={ent} saida={sai} aberto={int(t.aberto)}"


def cabecalho_caso(cid, caso):
    ordem, dia, hora, usado, cabecalho, minutos = caso
    lugar = "MUDO" if ordem in MUDO else "HERANCA"
    return (
        f"CASO {ordem:02d} {col(cid)} {dia} {hora} lugar={lugar} "
        f"dia_anexo={usado} juiz_cabecalho_anexo={cabecalho} min_anexo={minutos} "
        "fonte=x_4_casos_m14_mede.py.txt:8"
    )


@contextmanager
def foto_em_leitura(schema, snapshot=None):
    if hasattr(connection, "set_schema"):
        connection.set_schema(schema)
    elif schema != "public":
        raise RuntimeError("backend sem seleção de esquema")
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            if snapshot is not None:
                if not re.fullmatch(r"[0-9A-Fa-f]+-[0-9A-Fa-f]+-[0-9]+", snapshot):
                    raise ValueError("snapshot inválido")
                cursor.execute(f"SET TRANSACTION SNAPSHOT '{snapshot}'")
            cursor.execute("SET LOCAL statement_timeout = '90s'")
        try:
            yield
        finally:
            transaction.set_rollback(True)


def contagens():
    from escala.models import CelulaDia
    from ponto.models import Batida, FechamentoMensal

    return {
        "batida": Batida.objects.count(),
        "celula": CelulaDia.objects.count(),
        "fechamento": FechamentoMensal.objects.count(),
    }


def observar_motor(c, fim, foto):
    from ponto.motor_calculo_v2 import MotorBase
    from ponto.services.fechamento import recalcular_fechamento_mes

    funcao = MotorBase.calcular_mes
    # Pontos de observação da cópia, sem executar novamente nenhum predicado.
    esperadas = {
        2791: "self._turnos_juiz_calc = _turnos_juiz or []",
        2799: "_na_virada = False",
        2827: "_prev_dj = data_jornada",
        2877: "periodo = self.calcular_periodo(",
    }
    import inspect

    fonte, primeira = inspect.getsourcelines(funcao)
    if any(fonte[n - primeira].strip() != texto for n, texto in esperadas.items()):
        raise RuntimeError("âncoras do motor mudaram")

    pares, turnos = [], []
    fatias = 0

    def rastrear(frame, evento, valor):
        nonlocal fatias
        if evento != "call" or frame.f_code is not funcao.__code__:
            return None
        if frame.f_locals.get("colaborador_id") != c.pk:
            return None
        fatias += 1
        base = registro = None

        def linha(f, evento, valor):
            nonlocal base, registro
            if evento != "line" or f.f_lineno not in esperadas:
                return linha
            v = f.f_locals
            if f.f_lineno == 2791:
                turnos.extend(v["_turnos_juiz"] or ())
            elif f.f_lineno == 2799:
                base = v["data_jornada"]
            elif f.f_lineno == 2827:
                entrada, saida = v["_par"]
                registro = [entrada, saida, base, v["data_jornada"], False]
                pares.append(registro)
            elif f.f_lineno == 2877:
                registro[4] = True
            return linha

        return linha

    anterior = sys.gettrace()
    sys.settrace(rastrear)
    try:
        recalcular_fechamento_mes(
            fim.month, fim.year, colaborador_ids=[c.pk],
            somente_leitura=True, calcular_devido=True,
            propagar_falha=True, agora=foto,
        )
    finally:
        sys.settrace(anterior)
    return pares, turnos, fatias


def contar_dias(tabela, rotulo, totais):
    for respostas in tabela.values():
        totais[f"{rotulo}_vistos"] += 1
        if any(ref is None for _, ref in respostas):
            totais[f"{rotulo}_sem_referencia"] += 1
        elif len(respostas) != 1:
            totais[f"{rotulo}_ambiguos"] += 1
        else:
            usado, ref = next(iter(respostas))
            totais[f"{rotulo}_comparaveis"] += 1
            totais[f"{rotulo}_discordam"] += int(usado != ref)


def apurar_casos(c, foto):
    from ponto.janelas import janela_atual
    from ponto.turnos import batidas_apuraveis, dia_das_batidas, turnos_do_colab

    linhas, faltam = [], []
    pares, secundarios = defaultdict(set), defaultdict(set)
    saida_motor, carga = {}, {}
    totais = Counter()
    controle = False
    for caso in CASOS[c.pk]:
        ordem, iso, hora, usado, _, _ = caso
        d = dt.date.fromisoformat(iso)
        ini, fim = d - 2 * UM_DIA, d + UM_DIA
        if d not in carga:
            lo = timezone.make_aware(dt.datetime.combine(ini, dt.time.min))
            hi = timezone.make_aware(dt.datetime.combine(fim + UM_DIA, dt.time.min))
            bs = list(batidas_apuraveis(c, lo).filter(timestamp__lt=hi)
                      .order_by("timestamp", "pk"))
            carga[d] = (bs, turnos_do_colab(c, ini, fim), dia_das_batidas(c, ini, fim))
        bs, juiz, dias = carga[d]
        alvo = [b for b in bs if minuto(b.timestamp) == f"{iso} {hora}"]
        alvo_pks = {b.pk for b in alvo}
        por_instante = defaultdict(list)
        for b in alvo:
            por_instante[b.timestamp].append(b)

        bloco = [cabecalho_caso(c.pk, caso)]
        bloco.append(f"  JANELA {ini}..{fim} fonte={FONTE_JUIZ}")
        for b in bs:
            tipo = b.tipo if b.tipo in {"E", "S", "D"} else "outro"
            reclamantes = lista_datas(t.data_turno for t in juiz if b.pk in membros(t))
            bloco.append(
                f"  B {instante(b.timestamp)} tipo={tipo} "
                f"alvo={int(b.pk in alvo_pks)} dia_juiz={dias.get(b.pk, '-')} "
                f"dias_turno_reclamante={reclamantes}"
            )
        bloco.extend(linha_turno("  T_JUIZ", t) for t in juiz)

        janelas = {janela_atual(a, c.empresa) for a in (d, dt.date.fromisoformat(usado))}
        achou_par = achou_fatia = False
        for _, fim_comp in sorted(janelas):
            if fim_comp not in saida_motor:
                saida_motor[fim_comp] = observar_motor(c, fim_comp, foto)
            pp, tt, fatias = saida_motor[fim_comp]
            achou_fatia |= bool(fatias)
            for en, sa, base, efetivo, apurado in pp:
                candidatas = por_instante.get(en, ())
                if not candidatas:
                    continue
                achou_par = True
                ref = dias.get(candidatas[0].pk) if len(candidatas) == 1 else None
                lugar = base if ordem in MUDO else efetivo
                bloco.append(
                    f"  PAR_MOTOR entrada={instante(en)} saida={instante(sa)} "
                    f"fim_comp={fim_comp} dia_lugar={lugar} dia_antes_heranca={base} "
                    f"dia_efetivo={efetivo} entrou_na_fatia={int(apurado)} "
                    f"dia_juiz_entrada={ref or '-'} fonte={FONTE_MOTOR}"
                )
                if apurado:
                    pares[en, sa].add((efetivo, ref))
            for t in tt:
                pks = membros(t)
                if not alvo_pks.intersection(pks):
                    continue
                entrada = t.entrada.pk if t.entrada else None
                saida = t.saida.pk if t.saida else None
                ref = dias.get(entrada)
                secundarios[entrada, saida, frozenset(pks)].add((t.data_turno, ref))
                bloco.append(
                    linha_turno("  T_TURNOS_DE_BATIDAS", t)
                    + f" fim_comp={fim_comp} dia_juiz_entrada={ref or '-'} "
                    "fonte=app/ponto/motor_calculo_v2.py:976"
                )
        if not achou_par:
            bloco.append(f"  SEM_PAR_MOTOR_NA_MARCA fonte={FONTE_MOTOR}")
        if not alvo or not achou_fatia or any(b.pk not in dias for b in alvo):
            faltam.append(iso)
            bloco.append("  SEM_APURACAO motivo=marca_fatia_ou_dia_de_referencia_ausente")
        else:
            totais["casos_apurados"] += 1

        if (c.pk, iso, hora) == CONTROLE[:3]:
            controle = any(
                t.data_turno == d and t.entrada and t.saida and not t.aberto
                and t.entrada.pk in alvo_pks and dias.get(t.entrada.pk) == d
                and minuto(t.saida.timestamp) == f"{iso} {CONTROLE[3]}"
                for t in juiz
            )
        linhas.append((ordem, bloco))

    contar_dias(pares, "pares_motor", totais)
    contar_dias(secundarios, "turnos_de_batidas", totais)
    return linhas, totais, faltam, controle


def abertos_materializados(hoje):
    from ponto.models import TurnoMaterializado

    # Censo das linhas de entrada sem saída que podem integrar as janelas
    # até a foto. O veto é perguntado em app/chamados/reconciliador.py:84.
    return TurnoMaterializado.objects.filter(
        colaborador__empresa_id__in=(1, 2, 3, 4),
        data_turno__lte=hoje, entrada__isnull=False, saida__isnull=True,
    )


def apurar_propositor(c, foto, esperado):
    from chamados import reconciliador as rec
    from chamados.catalogo import premissa
    from chamados.models import ChamadoColaborador
    from escala.alimentacao import celulas_do_periodo
    from escala.servico_jornada import escala_vigente
    from ponto import propositor
    from ponto.juiz_batida import periodos_do_dia
    from ponto.turnos import batidas_apuraveis, dias_encerrados, turnos_do_colab

    hoje = timezone.localdate(foto)
    mat = list(abertos_materializados(hoje).filter(colaborador=c)
               .select_related("entrada").order_by("data_turno", "entrada__timestamp", "pk"))
    if len(mat) != esperado:
        raise RuntimeError("universo do núcleo divergente")
    dias_mat = {t.data_turno for t in mat}
    janelas = {hoje} | dias_mat | {d + UM_DIA for d in dias_mat if d < hoje}
    turnos = turnos_do_colab(c, None, None, ate=foto)
    por_entrada, por_dia = defaultdict(list), defaultdict(list)
    for t in turnos:
        por_dia[t.data_turno].append(t)
        if t.entrada is not None:
            por_entrada[t.entrada.pk].append(t)

    celulas = celulas_do_periodo([c.pk], min(dias_mat), max(dias_mat))
    por_minuto = defaultdict(list)
    for b in batidas_apuraveis(c, fim=foto):
        por_minuto[minuto(b.timestamp)].append(b)

    @functools.cache
    def saida_da_ata(dia, entrada_pk):
        celula = celulas.get((c.pk, dia))
        if celula is None:
            return None
        ec = escala_vigente(c, dia)
        ata = periodos_do_dia(celula, ec.tipo_escala if ec else None)
        if ata["entrada"] is None or ata["saida"] is None or ata["em_aberto"]:
            return None
        ee = por_minuto[minuto(ata["entrada"])]
        ss = por_minuto[minuto(ata["saida"])]
        if len(ee) == len(ss) == 1 and ee[0].pk == entrada_pk and ss[0].timestamp > ee[0].timestamp:
            return ss[0].timestamp
        return None

    @functools.cache
    def encerrado(dia):
        return dias_encerrados(c, dia, dia, agora=foto, turnos=por_dia[dia])[dia]

    posicional_real = propositor.dia_posicional_completo

    @functools.cache
    def completo(dia):
        return posicional_real(c, dia)

    def posicional_lido(colab, dia):
        if colab.pk != c.pk:
            return posicional_real(colab, dia)
        return completo(dia)

    chamados = [
        ch for ch in ChamadoColaborador.objects.filter(colaborador=c, status_local__in=rec.VIVOS)
        if premissa.fato_da_classe(ch.modulo_origem, ch.subcategoria) == premissa.FATO_TURNO_ABERTO
    ]
    with patch.object(propositor, "dia_posicional_completo", posicional_lido):
        com = {dia: {t.pk for t in rec.turnos_abertos_de(c, dia)} for dia in janelas}
        prem_com = {ch.pk: rec._veredito_premissa(ch) for ch in chamados}
    with patch.object(propositor, "dia_posicional_completo", return_value=False):
        sem = {dia: {t.pk for t in rec.turnos_abertos_de(c, dia)} for dia in janelas}
        prem_sem = {ch.pk: rec._veredito_premissa(ch) for ch in chamados}
    if set().union(*sem.values()) != {t.pk for t in mat}:
        raise RuntimeError("universo do reconciliador divergente")

    totais = Counter(abertos_apurados=len(mat))
    linhas = []
    for t in mat:
        d = t.data_turno
        candidatos = por_entrada[t.entrada_id]
        fechados = {
            (j.data_turno, j.saida.pk, j.saida.timestamp)
            for j in candidatos if not j.aberto and j.saida is not None
        }
        juiz_sozinho = len(fechados) == 1 and not any(j.aberto for j in candidatos)
        mesmo_dia = juiz_sozinho and next(iter(fechados))[0] == d and encerrado(d)
        saida_ata = saida_da_ata(d, t.entrada_id)
        saida_com_evidencia = bool(fechados) or saida_ata is not None
        pos = completo(d)
        vetos = {dia for dia in janelas if t.pk in sem[dia] - com[dia]}
        retido = {dia for dia in janelas if t.pk in com[dia]}
        medidas = {
            "propositor_completo": pos,
            "propositor_completo_e_mesmo_dia_encerrado_no_juiz": pos and mesmo_dia,
            "escapa_propositor_com_saida": not pos and saida_com_evidencia,
            "juiz_sozinho": juiz_sozinho,
            "juiz_sozinho_entre_escapes": not pos and juiz_sozinho,
            "veto_em_alguma_janela": bool(vetos),
            "veto_na_janela_de_hoje": hoje in vetos,
            "resta_aberto_na_janela_de_hoje": hoje in retido,
            "resta_aberto_hoje_com_saida": hoje in retido and saida_com_evidencia,
        }
        totais.update({chave: int(v) for chave, v in medidas.items()})
        campos = " ".join(f"{chave}={int(v)}" for chave, v in medidas.items())
        saidas = ",".join(sorted(f"{dia}/{instante(ts)}" for dia, _, ts in fechados)) or "-"
        linhas.append(
            f"ABERTO {col(c.pk)} dia={d} entrada={instante(t.entrada.timestamp)} "
            f"saidas_juiz={saidas} saida_ata={instante(saida_ata)} "
            f"veto_janelas={lista_datas(vetos)} retido_janelas={lista_datas(retido)} "
            f"{campos} fontes={FONTE_POS},{FONTE_VETO},app/ponto/juiz_batida.py:351"
        )

    vetos_chamado = Counter()
    for ch in chamados:
        antes, depois = prem_sem[ch.pk], prem_com[ch.pk]
        if antes is not None and depois is not None and antes.viva and not depois.viva:
            dia = rec._dia_do_fato(ch, estruturado=ch.modulo_origem in premissa.MODULOS_FANTASMAS)
            vetos_chamado[dia] += 1
    totais["chamados_vivos_com_premissa_vetada"] = sum(vetos_chamado.values())
    for dia, n in sorted(vetos_chamado.items(), key=lambda item: str(item[0])):
        linhas.append(
            f"VETO_PREMISSA {col(c.pk)} dia={dia or '-'} chamados={n} "
  

[truncado em 20000 de 28482 caracteres]

## 24/12 00:02 · sessao 3c3ca9ff0eef · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: conferir a autoridade completa na trava e ler o registro vivo no selo do mapa | onde: bin/tests/test_juiz_novo_tem_corte.sh:47

## 1. Os seis itens de x_7

| Item | Veredito na cópia |
|---|---|
| Bloqueio 1 — passivo confundido com juiz novo | **Curado.** O selo usa `referencias_juizes()`, que recolhe os valores de `JUIZES`. `PeriodoAquisitivo.pode_agendar` e `_filtrar_universal` ficam fora dessa leitura. `bin/tests/test_juiz_novo_tem_corte.sh:31-40`, `app/core/mapa/contrato.py:158-179`, `app/core/juizes.py:2018-2024`. |
| Bloqueio 2 — família ou pergunta sobrescrita | **Curado no mapa de contratos.** Uma família primeiro apontada para `eh_feriado` e depois para `destino_volta` deixa só `destino_volta`. O teste de pergunta duplicada também exige o último valor. O selo do mapa publicado ainda perde escritas canônicas, conforme B1. `app/core/mapa/contrato.py:163-179`, `app/core/tests/test_selo_mapa_contrato.py:116-130`. |
| Bloqueio 3 — `globals()` altera o registro em silêncio | **Curado no mapa de contratos.** A troca por `globals()['JUIZES']` é refletida no valor final. A admissão por `mao_unica` recusa essa forma, conforme F3. `app/core/mapa/contrato.py:163-179`, `app/core/tests/test_selo_mapa_contrato.py:131-137`, `bin/mao_unica.py:55-57,93-97`. |
| Fila 1 — compatibilidade sem execução demonstrada | **FILA F1 na certificação.** Rodei isoladamente o corpo do teste de paridade na cópia completa e a igualdade passou. O cenário sem `bin/mao_unica.py` ainda pula o teste. A identidade do `skip` de x_2 é [nao verificado]. `app/core/tests/test_piramide_dos_juizes.py:147-154`, `bin/suite.sh:893-895`, `x_2_placar.txt:1`. |
| Fila 2 — mutante `desempacota` | **Curada a lacuna apontada.** `JUIZES = {**{}}` agora é rejeitado pelo resultado vazio. Uma expansão que produz uma família válida é aceita e testada. `app/core/mapa/contrato.py:163-178`, `app/core/tests/test_selo_mapa_contrato.py:152-162,197-201`. |
| Fila 3 — diagnóstico perdido no placar | **FILA F2 continua.** Com `JUIZES = {}`, a leitura lança `ValueError`. O placar descarta o stderr e imprime `mapa_sem_contrato= (de  juizes/portas declarados...)`. `app/core/mapa/contrato.py:177-178`, `bin/placar_code.sh:271-272`. |

## 2. Leitores do registro

Na cópia, `_registro` devolveu o mesmo dicionário que o import de `JUIZES`, com **104 perguntas e 91 autoridades distintas**. `referencias_juizes()` devolveu essas 91 referências. O mapa de contratos contou **43 arquivos de juiz, 40 de porta e 76 na união**, sem `holerite/views.py`. O gerador do mapa de juízes e a API leem o registro importado. `bin/mao_unica.py:84-142`, `app/core/mapa/contrato.py:158-199`, `bin/gerar_mapa_juizes.py:15-19,40-42`, `app/api/views_mensageria.py:1462-1475`.

- **BLOQUEIA B1 — O selo do mapa publicado perde inscrições vivas.** Seu leitor AST coleta **79 das 91 referências** porque ignora as atribuições `JUIZES['família'] = {...}`. Retirei `core/respostas.py::destino_volta` do texto do mapa em memória. O leitor ficou verde. Como controle, retirar `ponto/turnos.py::turnos_do_colab` produziu `JUIZ_SEM_LINHA`. Os leitores de turno também divergem numa sobrescrita canônica de `JUIZES['turno/marcos']`: continuam lendo o literal inicial. `app/core/juizes.py:217,755-769`, `app/docs/MAPA-JUIZES.md:167`, `bin/tests/test_mapa_juizes.sh:21-53`, `app/core/medida_turno_do_par.py:246-258`, `bin/esmeril_turno_censo.py:200-224`.
- **FILA F3 — As gramáticas aceitas divergem.** `.update()`, atribuição de pergunta, `|=` e `**` são aceitos e testados pelo mapa. `_registro` devolve `None` e a admissão cai em mão única com diagnóstico. No sentido inverso, uma referência Python válida como `x.py::é_feriado` passa pela gramática de `_registro`, mas levanta `ValueError` no mapa pela inicial ASCII obrigatória. Ocorrência dessas divergências no registro atual [nao verificado]. `app/core/tests/test_selo_mapa_contrato.py:139-178`, `bin/mao_unica.py:53-90,216-221,263-265`, `app/core/mapa/contrato.py:171-175`.

## 3. Trava do juiz novo

- **BLOQUEIA B2 — Um homônimo reaproveita corte alheio.** Acrescentei em memória a inscrição `core/respostas.py::DisputaSupervisao.pode_fechar`. A verificação aceitou a frase que já autoriza `chamados/models.py::DisputaSupervisao.pode_fechar`. O primeiro `grep` usa apenas `Classe.metodo` e ignora o arquivo. Por ser busca de trecho, também aceitaria `corte Ronald: juiz Nome nasce` dentro de `corte Ronald: juiz Nome nasceria`. `bin/tests/test_juiz_novo_tem_corte.sh:47-68`, `app/core/juizes.py:302`, `app/docs/CORTES.md:550`.
- **BLOQUEIA B3 — Uma inscrição simultânea na base dispensa o corte.** Com `ponto/juiz_batida.py::juiz_novo_xyz` acrescentado só ao registro em memória, a verificação deu `rc=1`. Acrescentado também à base em memória, deu `rc=0`. A trava compara os dois arquivos atuais e deixa passar o crescimento da base quando a entrada também está no registro. `bin/tests/test_juiz_novo_tem_corte.sh:13-19,51-82`.
- **BLOQUEIA B4 — Um corte simples válido pode ficar vermelho.** `MotorBase.calcular_periodo` passa hoje com a frase simples `calcular_periodo nasce`. Se o método existente `MotorComercial.calcular_periodo` ganhar uma inscrição e seu próprio corte qualificado, o selo reprova o **primeiro** método. A contagem do nome simples sobe para dois e o corte anterior deixa de valer. Reproduzi a decisão com o registro e o segundo corte em memória. `app/core/juizes.py:1224-1226`, `app/ponto/motor_calculo_v2.py:3622-3638`, `app/docs/CORTES.md:530`, `bin/tests/test_juiz_novo_tem_corte.sh:58-68`.

**Base ausente** dá `rc=1` sem criar a base. **Saída deliberada** dá `rc=1` se a linha antiga ficar na base. Tirar essa linha junto com a inscrição satisfaz a regra de saída. **Nome simples de método** passa quando identifica uma única autoridade no registro inteiro. `bin/tests/test_juiz_novo_tem_corte.sh:13-16,42-45,61-82,109-115`.

A **régua** chama o selo pelo laço de `bin/tests/test_*.sh` e encerra com `rc=1` antes da suíte se ele falhar. A **bateria de host** chama pelo mesmo padrão, retorna `1` para selo vermelho e `71` quando confirma timeout. Na volta inteira, o vermelho do host impede a chamada da suíte e vira `VOLTA_VERMELHA`. `bin/regua.sh:134-145`, `bin/suite_impacto_host.sh:16-26,53-67,450-457`, `bin/volta_intermediaria.sh:16-28,76-93`.

## 4. As duas entradas históricas

- **`CICLOS_FERIADO_SIMPLES`.** O registro inscreve a constante e seu próprio comentário data essa inscrição na fatia de **14/09**. O motor contém a definição. É anterior à trava de **24/09** pela documentação do próprio código. `app/core/juizes.py:64-66,321-324`, `app/ponto/motor_calculo_v2.py:4068-4075`, `bin/tests/test_juiz_novo_tem_corte.sh:2,17-19`, `bin/tests/juizes_antes_da_trava.txt:39`.
- **`MotorBase.aplicar_tolerancia`.** A inscrição está no bloco de turno cuja primeira fatia é datada de **13/09**. O comentário do consumidor e o teste datado de **14/09** já nomeiam o método como autoridade, antes de **24/09**. O commit exato da primeira inscrição de cada uma é [nao verificado] na cópia sem histórico Git. `app/core/juizes.py:215-227`, `app/ponto/motor_calculo_v2.py:2339,2486-2490`, `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:1,50-55`, `bin/tests/test_juiz_novo_tem_corte.sh:2`, `bin/tests/juizes_antes_da_trava.txt:40`.

## 5. K1 a K7

- **K1.** A falha registrada bate com a guarda de referência inválida. O teste exige `ValueError` com família e pergunta para entradas como `nova.py::`. Qual entrada e qual alteração mataram K1 [nao verificado]. `x_2_placar.txt:12`, `app/core/tests/test_selo_mapa_contrato.py:180-184`, `app/core/mapa/contrato.py:171-175`.
- **K2.** As três falhas batem com as três formas de registro vazio, `{}`, `{'f': {}}` e `{**{}}`, todas sujeitas à mesma guarda. O patch e o traceback do mutante são [nao verificado]. `x_2_placar.txt:13`, `app/core/tests/test_selo_mapa_contrato.py:197-201`, `app/core/mapa/contrato.py:176-178`.
- **FILA F4 — K3, K4, K5, K6 e K7.** Para cada um, x_2 informa `rc=1` e base intacta. O motivo individual é [nao verificado]. Por exemplo, o mesmo `rc=1` pode vir da guarda de base ausente antes de qualquer comparação, ou da detecção de juiz sem corte. O placar não traz a alteração nem a mensagem de cada execução para distinguir esses caminhos. `x_2_placar.txt:14`, `bin/tests/test_juiz_novo_tem_corte.sh:42-45,68,87-115`.

Usei somente leitura. Os contraexemplos foram verificados em memória. A volta de três partes, o Ruff e os 144 selos verdes são os resultados fornecidos em x_3. Banco, logs de produção e repetição integral da volta [nao verificado]. `x_3_volta.txt:1-11`.

## 24/12 00:00 · sessao 534d597b39b9 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergencia sobre a escalada obrigatoria ao Opus | onde: .claude/skills/cura-e-selos/SKILL.md:52

**1. As leituras que voltam são as mesmas.** Os dois textos enumeram “leitura de laudo e de log, as perguntas da ENTRADA-DE-OBRA, a decisao do LACO, a resposta de lei pela lei viva e a pre-leitura de diff”. O CODEX item 2 atribui ao Codex “conferencia de laudo), pre-verificacao de diff, leitura de LOG”. A ENTRADA exige “sem o Codex responder, com arquivo:linha”. Para lei viva e LAÇO, o Code “despacha Codex leitura” e “despacha ali mesmo Codex leitura pelo mesmo rito”. `anexo:x_1_aval.txt:3` · `anexo:x_2_avais_citados.txt:21` · `CLAUDE.md:209–211,218–220,258–259,325–329`

Os itens (1), (3) e (5) do V2 são compatíveis com o retorno das leituras. O Codex fica com “construir; conferir aval; o verificador de volta […] e o censo”; “o opus final continua sendo outro agente”; volta que só teve verificador Opus no intervalo do 0750 refaz o verificador Codex antes do pouso. O item (4) fixa “26/12 18:58” para o regime antigo, cujo teto de “ate 5 […] carga acima de 8 cai para 3” era dos verificadores do QUEIMA. A ordem de abrir e reabrir esses verificadores cessa pelo novo (2). O novo “Vale ate 30/12 18:00” rege a conduta deste aval. Os prazos são compatíveis. `anexo:x_2_avais_citados.txt:3,11,18–25` · `anexo:x_1_aval.txt:3–4,7` [nao verificado]

**2. Vermelho.** As duas exceções cobrem o Opus final obrigatório “em mao unica, concorrencia, schema ou multi-tenant”, o final completo da pétrea e o recibo `APROVA-DIFF`, que “so o verificador final da propria obra […] grava”. Também cobrem a construção reservada ao Opus pelo CODEX item 2 e pela pétrea, inclusive obra antiga que “termina no rito antigo (opus constroi)”. `anexo:x_1_aval.txt:4,8` · `CLAUDE.md:175–178,330–335,348–357` · `.claude/skills/codex-e-agentes/SKILL.md:28–32` · `app/docs/LEIS.md:149`

Sobra a escalada obrigatória. “Mais de 3 voltas Codex na mesma obra -> [nome] ao opus sem esperar (nao e o opus final; vale quando o PRINCIPIO exige opus).” Quando esse gatilho dispara e exige nova abertura, o “nao abre agente opus novo alem” impede cumprir o rito. `anexo:x_1_aval.txt:4` · `.claude/skills/cura-e-selos/SKILL.md:50–54`

**3. A colheita tem exceções à leitura curta.** O rito manda abrir “o r.md inteiro” quando a linha disser “achado, bloqueia ou vermelho”, ou a decisão for “de lei, `!` ou pouso”. Aplicar “a sessao nao le inteiro” também a esses retornos contradiz o rito. A conferência das referências da LEI-PELO-CODEX cabe expressamente no item (3): o Code “confere as referencias citadas e aplica a resposta”. A sessão também conserva a “leitura do diff” e “confere TODO achado recebido”. A pré-verificação formal do diff continua em `CODEX_PAPEL=verificador`. `anexo:x_1_aval.txt:5,8` · `.claude/skills/codex-e-agentes/SKILL.md:68–71` · `CLAUDE.md:209–211,218–220` · `.claude/skills/cura-e-selos/SKILL.md:35–43`

**4. O item (4) cabe no CODEX item 2 e na PARADA 1.** “SONNET em subagente SO para leitura, censo ou sonda com rc LIMITE (75) ou falha do Codex” delimita a exceção. O aval escolhe esperar. Fica em fila a mensagem do wrapper, “siga pelo caminho anterior (sonnet), sem esperar nem repetir”. Nesse ramo o wrapper imprime a orientação e sai com `MOTIVO=LIMITE`. O pedido de troca cabe como aviso no topo, onde “fila pendente so AVISA”. A forma `PAREI: ! COTA` tem porta própria. Já há uma obrigação compatível de registrar “o que fechou, o que ficou no meio e em que passo” quando a cota zerar. `anexo:x_1_aval.txt:6` · `CLAUDE.md:191–192,335–338` · `bin/codex_pergunta.sh:1230–1232` · `app/docs/CORTES.md:1474`

**5. Outros cortes.**

- `DIA-POR-CAUSA-V3-2212-1300` exige que o aval de abertura de A ou B venha “com a medida e com a leitura do opus sobre o mapa na mao”. É leitura anterior à abertura da construção, com atribuição própria. Se a condição ocorrer durante o novo aval e exigir agente novo, há conflito com o item (2). `app/docs/CORTES.md:1218,1231` · `anexo:x_1_aval.txt:4`
- `DIA-LISTA-UNICA-AO-DP-V3-2312-0935` também tem atribuição própria, “Quem le e agente opus verificador, com PAPEL: verificar”. Apesar do “em execucao” no CORTES, a cópia do RELATO registra “Largados 2 agentes opus verificador” às 09:10 e “PRONTO” às 12:00. A execução registrada é anterior ao novo aval. `app/docs/CORTES.md:1502` · `app/docs/RELATO.md:1569,1603` · `anexo:x_1_aval.txt:4`
- `CODEX-COM-BATERIA-V2-2312-0100` remete ao que o V2 “ja deixa com ele”, mas consta “encerrado 23/12 11:36”. O dossiê `TXT-A-QUALQUER-MOMENTO-DOSSIE-2212-1800` remete a “Codex papel censo” pelo item (1) do V2 e consta cumprido. `app/docs/CORTES.md:1268,1272,1411,1413`
- `DIA-TABELA-PAR-COM-DIA-2312-2215` consta da pergunta, sem linha própria na cópia ou nos anexos. O trecho citado sugere que a atribuição acompanha o V2. Texto integral, vigência e papel exato da medida **[nao verificado]**.

**6. Omitidos e Pronto.** Os dois motivos conferem. O 0750 foi “substituido inteiro pelo” V2. `VERIFICADOR-EM-FABLE` consta como “saiu da GRADE -- POUSADA” em 11/12, e o agente está configurado com `model: inherit`. A dispensa do leitor independente tem precedente para ordem que “so retira uma ordem de conduta e devolve a regra que ja valia”. O gatilho exato do selo para a palavra trocada **[nao verificado]**. `anexo:x_1_aval.txt:12–14` · `app/docs/LEIS.md:615` · `app/docs/GRADE-MESTRA.md:1559` · `.claude/agents/verificador.md:5` · `app/docs/CORTES.md:1480–1481`

O Pronto diário pode registrar zero aberturas e convive com o Proibido de pular leitura final, verificador ou conferência. Fica em fila explicitar a convivência com o Pronto do V2, que ainda pede “o ritmo do Codex em %/h antes e depois e quantas chamadas de leitura sairam do Codex. Se o ritmo nao cair, volta ao chat.” O novo Pronto mede o Claude e pode ser registrado junto. Contagens, ritmos e troca efetiva de conta **[nao verificado]**. `anexo:x_1_aval.txt:6,8–9` · `anexo:x_2_avais_citados.txt:27`

## 23/12 23:12 · sessao d14970b9e981 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: verde | proximo: Code nas pistas e opus verificador | onde: app/ponto/services/veredito_celula.py:678

[Relatório r.md completo](</tmp/tmp.b091nFtbmf/r.md>)

## Nove itens

| Item | Entrega e RED |
|---|---|
| V-1 | Guarda `hoje is None` restaurada como primeira. `app/ponto/portas/celula.py:1468` |
| V-2 | Trava explícita de Batida, seguida da leitura por `batidas_apuraveis`. `app/ponto/services/veredito_celula.py:678-680` |
| V-3 | Variável `erro_lavrada` corrigida. `app/ponto/services/veredito_celula.py:860-862` |
| V-4 | Duas entradas de CLASSIFICAR registradas. `app/core/tests/test_medida_turno_do_par.py:320,431` |
| V-5 | Dublê responde `dia_das_batidas` vazio. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:313` |
| V-6 | R11 relê o colaborador em cada caso e preserva as seis proteções. `app/ponto/tests/test_folga_trabalhada_resolve.py:330-367` |
| V-7 | R9 usa 20/12/2026, com declaração real e prazos preservados. `app/ponto/tests/test_folga_trabalhada_resolve.py:503,534-553` |
| V-8 | Caso de falta lançada em folga, oferta recusada e fotografia integral preservada no POST. `app/ponto/tests/test_folga_trabalhada_resolve.py:225-239,78-102` |
| V-9 | DP condicionado às opções anteriores, com ambos os lados exercitados no R16. `app/templates/colaboradores/partials/_calendario_grade.html:157-163`, `app/ponto/tests/test_folga_trabalhada_resolve.py:441-475` |

## Conferências executadas

- Catraca de travas, varredura de 800 arquivos, zero achados. Os analisadores de ordem de trava, universo apurável e escrita de estados também retornaram zero no arquivo alterado. `app/chamados/tests/test_e1_v7_catracas.py:158`, `app/chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:114`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:112`, `app/chamados/tests/test_selo_status_so_pelas_portas.py:320`.
- Censo de dívida preservado em **9 pareadores, 45 derivações de dia, 95 ocorrências de derivação**. CLASSIFICAR e composição conferem. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:140,256,311`.
- `py_compile` limpo nos cinco Python alterados, interceptada somente a gravação final do bytecode. `git diff --check` limpo.
- Os três patches abaixo passaram em `git apply --check` contra a cópia final.

## Mutantes

**M11** — morte esperada pelo R6 falta em folga, na recusa do POST (`app/ponto/tests/test_folga_trabalhada_resolve.py:239,100-102`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -558,7 +558,7 @@
     if erro:
         return [], marcas, None, erro
     fatos = fatos_do_dia(colaborador, data, diagnosticar=True)
-    if fatos['faixa'] not in ('folga', 'feriado'):
+    if False:
         return [], marcas, None, 'O dia não é uma folga efetiva.'
     if data >= timezone.localdate(agora) or any(b.timestamp > agora for b in marcas):
         return [], marcas, None, 'Aguarde o encerramento do dia.'
```

**M13** — morte esperada pelo R11 trancada, na asserção da oferta (`app/ponto/tests/test_folga_trabalhada_resolve.py:357-359`). A guarda genérica do POST ainda recusa a tranca, mas sua mensagem carece de competência e destino DP (`app/ponto/services/veredito_celula.py:656-657`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -510,8 +510,6 @@
         if fonte:
             motivo = 'entregue' if fonte == 'exportacao' else 'paga fora do sistema'
             return f'Competência {mes:02d}/{ano} {motivo}. O caso é do DP.'
-        if dia_da_pergunta_trancado(colaborador=colaborador, dia=dia):
-            return f'Competência {mes:02d}/{ano} trancada. O caso é do DP.'
     veto = motivo_que_barra_ato_humano(colaborador, data, outros_dias=datas, conferir_f6=True)
     return f'{veto.rstrip(".")}. O caso é do DP.' if veto else ''
 
```

**M14** — morte esperada na asserção do DP do R16 com pergunta aberta (`app/ponto/tests/test_folga_trabalhada_resolve.py:474`).

```diff
--- a/app/templates/colaboradores/partials/_calendario_grade.html
+++ b/app/templates/colaboradores/partials/_calendario_grade.html
@@ -159,7 +159,7 @@
       {% endif %}
       {% include 'ponto/partials/_veredito_dia.html' with colab_pk=colaborador.pk data=dia.data volta=volta_url opcoes_f1a=dia.resolver_f1a_opcoes trabalhou_impedimento=dia.trabalhou_impedimento folga_trabalhada=dia.folga_trabalhada outras_opcoes=dia.resolver_outras_opcoes %}
       {% endif %}
-      {% if not dia.folga_trabalhada or dia.resolver_outras_opcoes %}
+      {% if not dia.folga_trabalhada %}
       <button type="button" title="Abrir Pauta DP sobre este dia (leva colaborador e data)" onclick="hxPautasAbrir('dp', {colab: {{ colaborador.pk }}, data: '{{ dia.data|date:'Y-m-d' }}'})" style="cursor:pointer;font-size:9px;padding:1px 3px;border-radius:999px;background:#eef2ff;color:#3730a3;border:1px solid #c7d2fe;font-weight:700;line-height:1.2;white-space:nowrap;">DP</button>
       {% endif %}
     </div>
```

## Pendências de certificação

Suíte, recorte, REDs funcionais, morte dos mutantes, mypy, ruff e golden de col444 com 569 minutos pós-patch **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:674-680, testemunha=app/ponto/turnos.py:2997 e app/ponto/precedencia.py:274, RED=app/ponto/tests/test_folga_trabalhada_resolve.py:225,330,441,538, quem-mais-le=app/colaboradores/services/calendario.py:202,275,1033 e app/chamados/services/tarefa_do_dia.py:775 e app/ponto/views.py:3587, juizes novos=0, padrao=Single Writer Principle.

## 23/12 23:12 · sessao 39b797984016 · O121 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code | onde: app/escala/tests/test_dia_batida_c1.py:203

**Dublês corrigidos**

- `app/escala/tests/test_dia_batida_c1.py:193,203` — função real carregada por `AmbienteDaFonte`. Corrige os dois vermelhos de x_1, nas linhas 160 e 218.
- `app/ponto/tests/test_atela_pergunta_sem_par.py:248` — função real carregada por `funcao`. Corrige o vermelho de x_1 da linha 229.

**Verificação**

- Os três REDs da BASE apresentam o mesmo `ImportError`, conforme x_1 e `app/escala/utils.py:1582`.
- `py_compile` passou nos dois arquivos, com gravação de bytecode suprimida. [nao verificado]
- `git diff --check` limpo. Diff restrito aos dois dublês.
- Os quatro mutantes de x_2 passaram em `git apply --check`:
  - M1 — retira a margem da grade (`app/escala/utils.py:1593`).
  - M2 — retira a margem final da carga (`app/ponto/turnos.py:3464`).
  - M3 e M4 — retiram respectivamente as margens inicial e final (`app/escala/alimentacao.py:90`).

Mutante do complemento: remover as chaves adicionadas restaura a ausência do import de x_1.

VERDE dos testes, morte dos mutantes e caso de origem em execução nas pistas: [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/escala/tests/test_dia_batida_c1.py:203 e app/ponto/tests/test_atela_pergunta_sem_par.py:248, testemunha=app/escala/alimentacao.py:83, RED=x_1, quem-mais-le=app/escala/utils.py:1582 e app/ponto/turnos.py:3451 e app/colaboradores/services/calendario.py:735,758, juizes novos=0, padrao=Identity Map (app/docs/GLOSSARIO.md:31).

## 23/12 23:06 · sessao b70b30419d1b · O196 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: rito de pouso | onde: app/ponto/management/commands/recalcular_fechamento.py:234

**1. Bloqueio resolvido.** Para 10/2026, no mesmo segundo, os arquivos serão:

- Empresas distintas: `recalculo_10-2026_emp2_<carimbo>_<uuid1>.json` e `recalculo_10-2026_emp3_<carimbo>_<uuid2>.json`.
- Mesma empresa: mesmo prefixo e carimbo, com UUID independente por execução.
- Sem empresa: `recalculo_10-2026_todas_<carimbo>_<uuid>.json`, com `empresa=null` no JSON.

`recalcular_fechamento.py:233-242`.

**2. Aval cumprido.** O delta altera exclusivamente a composição do nome e acrescenta os testes. Pasta, modo de abertura, conteúdo, saída e tratamento de erro preservados. `x_1_delta.patch:1-23`, `recalcular_fechamento.py:231-246`. [nao verificado]

**3. Leitores.** Os testes consomem o caminho emitido, enumeram a pasta ou interceptam o JSON. Nenhuma dependência do formato antigo encontrada. O uso humano permanece compatível. `test_o208_contador_do_recalculo.py:118-129,410-429`, `test_guarda_10_b.py:82-103`, `test_feriado_guarda_c11n.py:207-214`, `app/docs/PENDENTES_RONALD.json:2726`.

A retenção comprime somente `.log` de suite; a rotação alcança os arquivos de acesso. `bin/retencao_disco.py:385-408,536-540`, `rotacionar_access_log.py:27-32,69-82`. Rotinas externas [nao verificado].

**4. Mordida confirmada pelo placar fornecido.** Controle 55 OK; RED três falhas; M1 três, M2 duas, M3 uma. A porta real confere existência, cardinalidade, nomes e conteúdo com relógio congelado. `x_3_placar.txt:2-7`, `test_o208_contador_do_recalculo.py:50,410-447`. Patches efetivos dos mutantes e execução independente [nao verificado].

**5. Diff inteiro.** DRY retorna antes do escritor e da gravação da foto. APPLY conserva a chamada ao escritor existente. Campos fotográficos derivados das listas canônicas. `recalcular_fechamento.py:37-38,58-61,64-92,200-218`, `test_o208_contador_do_recalculo.py:310-338`.

**Fila — ESMERIL**

1. Emparelhamento de ajustes repetidos, já registrado na volta 2. `recalcular_fechamento.py:95-105,162-173`.
2. Falha de gravação permite sucesso, preexistente pela porta `--apply` quando ocorre `OSError`. `recalcular_fechamento.py:243-246`.
3. Permissões e retenção efetiva das fotos em produção [nao verificado].
4. Conversão preexistente de `None` em zero na fotografia mensal; finitude dos valores diários [nao verificado]. `recalcular_fechamento.py:72-75`.
5. `--empresa=0` seleciona a frota por falsidade do filtro, embora o JSON registre zero. Defeito preexistente da porta CLI, sem ampliação do escopo nesta volta. `recalcular_fechamento.py:68-69,85-86,114,234-238`, `fechamento.py:561-572,758`.

_6936 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
