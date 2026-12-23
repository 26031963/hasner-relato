# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 15:58** · publicado em **23/12/2026 15:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 15:58 · sessao a88965a403cc · O121 · leitura · origem=Code

RESUMO: achado | proximo: medir na sombra | onde: app/docs/BACKLOG.md:1415

### Entrada da O121

| Item | HEAD e condição de incidência pela função real | Saída existente e dependência | Risco do item 5 |
|---|---|---|---|
| 1. F3 — calendário misto | **Sim.** Havendo dias protegidos e abertos na mesma intenção, recusa tudo. `alcance_calendarios_de_folga(ec, projecoes, *, hoje)` (`app/escala/folgas.py:102-166`). | Porta do admin. Interseção com ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2232`). | **Não.** Recusa antes de salvar (`app/colaboradores/services/vinculo.py:510-518`). |
| 2. Central e aceite de folga | **Sim.** Resposta pendente barrada pelo TXT. `estado_aplicacao_pergunta(disputa,p,*,ato_humano=False)` e `checar_declaracao(*,colaborador,dias,tipo,ato_humano=False)` (`app/chamados/services/materializacao.py:983`, `app/ponto/services/declarar_dia.py:135`). | Central. O199-DEVOLVE encerrada sem pouso. Aceite entregue em medida pela ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2956,2232`). | **Não** na recusa. Aceite já lançado tem o risco do item 7. |
| 3. Demais mudanças de vínculo | **Sim.** Regeneração legada barrada por TXT, mesmo sem veto individual. `competencia_fechada_para_celula(empresa_id,mes,ano,colaborador_id=None,fontes=False)` (`app/folha/export.py:711`, `app/colaboradores/services/vinculo.py:358-375`). | Validação de cadastro/lista DP. ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2232`). | **Sim**, potencial divergência entre cadastro e projeção gravada (`app/colaboradores/services/pos_vinculo.py:72-105`). Dinheiro efetivo [nao verificado]. |
| 4. Cobrança humana | **Sim**, conserva a cerca do TXT durante o julgamento. `julgar_celula(colaborador,data,*,agora=None,apply_=True,write=None,forcar=False,teto_de_hoje=False,toque=False,ato_humano=False)` (`app/ponto/services/cartorio.py:1426,1677,2423`). | Porta Cobrar este dia. K1 da ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2232`). | **Não** quanto ao pulo da lavra. Resposta final após emissão [nao verificado]. |
| 5. Faltou/Justificado | **Sim.** Consulta tranca, porém omite veto do holerite/guarda. `motivo_que_barra_ato_humano(colaborador,dia,*,lavrada=None,outro_dia=None,outros_dias=(),conferir_f6=False,memo=None)` e `veto_de_lancamento(colab,tipo,data,data_fim=None,excluir_pk=None,excluir_ausencias=())` (`app/ponto/services/fechamento.py:2037`, `app/ponto/precedencia.py:514`). | Resolver/admin. RESOLVER-F1 viva (`app/docs/BACKLOG.md:2586`). | **Sim.** Cria ausência aprovada e altera insumo da célula (`app/ponto/views.py:3633-3636`, `app/ponto/services/veredito_celula.py:619-655`). |
| 6. B3 — publicação/tranca concorrente | **Sim**, possibilidade estrutural. Ato trava empresa, publicação trava lote e tranca grava diretamente. `trancar_periodo(empresa_id,mes,ano,*,por)` (`app/ponto/services/fechamento.py:1784-1814`, `app/holerite/management/commands/processar_lote_holerite.py:125-146`). | Porta administrativa. O199 encerrada (`app/docs/BACKLOG.md:2956`). Outro dono específico [nao verificado]. | **Sim**, exposição a alteração concorrente de proteção. Relavra reconfirma veto (`app/ponto/services/fechamento.py:2343-2346`). Corrupção efetiva [nao verificado]. |
| 7. B4 — aceite em férias com folga lançada | **Sim.** `o_dia_ja_e_folga(colaborador,data)` responde verdadeiro enquanto `fatos_do_dia(colab,data,*,diagnosticar=False)` responde férias. O atalho carimba o aceite (`app/ponto/services/declarar_dia.py:78`, `app/ponto/precedencia.py:274`, `app/chamados/services/validacao.py:557-579`). | Lista DP/admin. O199 encerrada (`app/docs/BACKLOG.md:2956`). | **Sim.** Carimbo e fechamento do fio indevidos (`app/chamados/services/validacao.py:565-579`). Efeito monetário [nao verificado]. |
| 8. Corrida entre grades | **Sim**, possibilidade no ensaio. `simular_trabalhou(colaborador,data,marcos,pausas,*,agora,batidas=None)` chama grades que releem vínculo/célula (`app/ponto/services/veredito_celula.py:388-484`, `app/escala/utils.py:1438-1445`). | Aviso/bateria. **RESOLVER-F1** é dona do ensaio (`app/docs/BACKLOG.md:2586`). | **Não** pelo GET. POST refaz ensaio sob trava (`app/ponto/services/veredito_celula.py:512-552`). |
| 9. `_abs_marcos` | **Sim.** Dia imperfeito com marcos chega a `_abs_marcos(data,marcos,pausas=None)`, duplicando `encadear_marcos(dia,seq)` (`app/ponto/services/veredito_celula.py:57-79,411-419`, `app/escala/utils.py:331-364`). | Bateria v3. RESOLVER-F1 e DIA-DA-BATIDA-JUIZ-UNICO (`app/docs/BACKLOG.md:2586,1943`). | Dinheiro errado [nao verificado]. Os marcos alimentam novas batidas (`app/ponto/services/veredito_celula.py:455-468`). |
| 10. F1 — erro da relavra | **Parcialmente curado** na 1/3, materialização de saída devolve motivo (`app/ponto/services/justificativa.py:820-824`). Outros atos de `resolver_horario(colaborador,data,acao,alvo,request)` ainda propagam exceção (`app/ponto/services/veredito_celula.py:287-299`, `app/ponto/views.py:3619-3622`). | Envelope existente, RESOLVER-F1 (`app/docs/BACKLOG.md:2586`). | **Não** para a falha revertida no atomic. Frequência de 500 [nao verificado]. |
| 11. F5 — reconciliação no atomic | **Sim.** Resolver bem-sucedido aciona `reconciliar_apos_vinculo(colaborador,desde,ate=None,autor=None,motivo='',ja_julgados=())` sob trava da empresa (`app/ponto/views.py:3644-3659`, `app/colaboradores/services/pos_vinculo.py:56-116`). | Aviso. Interseção ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2232`). | **Não** quanto a dinheiro errado pelo alargamento da trava. Pode conter a entrega (`app/folha/export.py:601-620`). |
| 12. F6 — mensal fora do universo | **Sim.** Mensal existente de pessoa excluída por `universo_da_competencia(mes,ano,empresa_id=None)`. Relavra retorna sem lavrar (`app/ponto/services/fechamento.py:511,2355-2368`). | Lista DP, classe `sem_devido` (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`). Dono vivo específico [nao verificado]. | **Sim.** Conserva gravado potencialmente errado consumido pela exportação (`app/folha/export.py:881-910`). |
| 13. Trabalhou já completo | **Sim.** F6 recusa mensal aprovado sem TXT antes do ensaio que responderia `([], [], '')`. `competencia_fechada(colaborador,timestamp,*,data_turno=...)` e `simular_trabalhou(...)` (`app/ponto/janelas.py:87`, `app/ponto/services/veredito_celula.py:414-420,529-551`). | Porta Resolver. RESOLVER-F1 (`app/docs/BACKLOG.md:2586`). | **Não.** Veto anterior à escrita (`app/ponto/services/veredito_celula.py:529-551`). |

### Sonda única

Shell já no schema do tenant. Universo da competência e vínculo do dia pelas autoridades existentes (`app/ponto/services/fechamento.py:511`, `app/escala/alimentacao.py:346`, `app/ponto/janelas.py:65`). Saída numérica no formato `ano, mês, item, pessoas, dias, IDs`.

```python
from collections import defaultdict
from datetime import date, timedelta
from calendar import monthrange
from unittest.mock import patch
import logging

from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Colaborador
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from escala.models import FolgaCalendario
from escala.alimentacao import vinculos_dos_dias
from escala.folgas import (
    alcance_calendarios_de_folga, meses_da_foto_do_calendario,
    datas_que_o_calendario_manda,
)
from folha.export import competencia_fechada_para_celula
from ponto.models import FechamentoMensal
from ponto.janelas import janela_fechamento, competencia_fechada
from ponto.services.fechamento import (
    universo_da_competencia, competencia_do_fato,
    motivo_que_barra_ato_humano,
)
from ponto.services.cadastro_futuro import alcance_celulas_geradas
from ponto.services.cartorio import julgar_celula
from ponto.services.declarar_dia import checar_declaracao, o_dia_ja_e_folga
from ponto.precedencia import fatos_do_dia, veto_de_lancamento, VetoDePrecedencia
from ponto.catalogo.ausencias import choices_vigentes
from ponto.portas.regen_exportada import valores_do_gravado
from ponto.services import veredito_celula as vc, simular_dia as sd
from chamados.juizes import perguntas_respondidas_a_validar, dia_da_pergunta_trancado
from chamados.services.materializacao import estado_aplicacao_pergunta
from chamados.services.validacao import _e_aceite_de_folga

logging.disable(logging.CRITICAL)

def sondar():
    assert connection.schema_name != "public"
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )

        agora = timezone.now()
        hoje = timezone.localdate(agora)
        colabs = {c.pk: c for c in Colaborador.objects.select_related("empresa")}
        perguntas = perguntas_respondidas_a_validar()
        calendarios = list(FolgaCalendario.objects.prefetch_related("tamanhos"))
        futuras = set(alcance_celulas_geradas(hoje=hoje).values_list(
            "colaborador_id", "data"
        ))
        resultado = []

        for mes in (11, 12):
            hits = defaultdict(set)
            incertos = set()
            universo = universo_da_competencia(mes, 2026)
            pares = []

            for cid, c in colabs.items():
                ini, fim = janela_fechamento(mes, 2026, c.empresa)
                pares.extend((cid, ini + timedelta(days=n))
                             for n in range((fim - ini).days + 1))

            vinculos = {p: v for p, v in vinculos_dos_dias(pares).items()
                       if v is not None}
            por_colab = defaultdict(list)
            for cid, d in vinculos:
                por_colab[cid].append(d)

            memo = {}
            for cid, dias in por_colab.items():
                c = colabs[cid]
                fontes = competencia_fechada_para_celula(
                    c.empresa_id, mes, 2026, cid, fontes=True
                )
                txt = "exportacao" in fontes
                ofertas = resolver_dia_oferecido_nas_datas(c, dias, agora=agora)

                for d in dias:
                    par = (cid, d)
                    veto = motivo_que_barra_ato_humano(c, d, memo=memo)
                    if txt and not veto and (d <= hoje or par in futuras):
                        hits[3].add(par)

                    if d >= hoje:
                        continue

                    if txt:
                        a = julgar_celula(c, d, agora=agora, apply_=False,
                                         forcar=True, toque=True)
                        b = julgar_celula(c, d, agora=agora, apply_=False,
                                         forcar=True, toque=True, ato_humano=True)
                        if a and b and a["pulados"] > b["pulados"]:
                            hits[4].add(par)

                    tranca = dia_da_pergunta_trancado(colaborador=c, dia=d)
                    if tranca:
                        continue

                    if veto:
                        tipos = ["falta"] + [
                            t for t, _ in choices_vigentes()
                            if t not in ("falta", "ferias")
                        ]
                        for tipo in tipos:
                            try:
                                veto_de_lancamento(c, tipo, d)
                            except VetoDePrecedencia:
                                continue
                            hits[5].add(par)
                            break

                    oferecido = ofertas.get(d)
                    if oferecido is None:
                        incertos.add(par)

                    veto6 = motivo_que_barra_ato_humano(
                        c, d, conferir_f6=True, memo=memo
                    )
                    if oferecido:
                        hits[11].add(par)
                        if txt and not veto6:
                            hits[6].add(par)
                            hits[10].add(par)

                    aprovado = (
                        not fontes and " aprovado " in competencia_fechada(c, d)
                    )
                    if (oferecido and not veto6) or aprovado:
                        _, marcos, pausas = vc._marcos_do_dia(c, d)
                        with patch.object(sd, "grade_dia", wraps=sd.grade_dia) as g:
                            with patch.object(vc, "_abs_marcos",
                                              wraps=vc._abs_marcos) as am:
                                r = vc.simular_trabalhou(
                                    c, d, marcos, pausas, agora=agora
                                )
                        if oferecido and not veto6:
                            if g.call_count > 1:
                                hits[8].add(par)
                            if am.called:
                                hits[9].add(par)
                        if aprovado and r == ([], [], ""):
                            hits[13].add(par)

            for p in perguntas:
                if not p.disputa_id or not p.data_evento:
                    continue
                c = p.disputa.colaborador
                d = p.data_evento
                par = (c.pk, d)
                if par not in vinculos:
                    continue

                if _e_aceite_de_folga(p):
                    if o_dia_ja_e_folga(c, d):
                        if fatos_do_dia(c, d)["faixa"] == "ferias":
                            hits[7].add(par)
                    else:
                        a = checar_declaracao(colaborador=c, dias=[d], tipo="folga")
                        b = checar_declaracao(colaborador=c, dias=[d], tipo="folga",
                                              ato_humano=True)
                        if not a["aceitos"] and b["aceitos"]:
                            hits[2].add(par)
                else:
                    a = estado_aplicacao_pergunta(p.disputa, p) or {}
                    b = estado_aplicacao_pergunta(
                        p.disputa, p, ato_humano=True
                    ) or {}
                    if (a.get("estado") in (
                        "bloqueada_competencia", "bloqueada_competencia_entregue"
                    ) and b.get("estado") == "aplicavel"):
                        hits[2].add(par)

            # F3: intenções hipotéticas sobre os dados atuais.
            ecs = {ec.pk: ec for ec in vinculos.values()}
            meses_civis = {(d.year, d.month) for _, d in vinculos}
            for ano, m in meses_civis:
                ref = min(hoje, date(ano, m, monthrange(ano, m)[1]))
                projecoes = [
                    (cal, [(x, datas_que_o_calendario_manda(cal, x.year, x.month))
                           for x in meses_da_foto_do_calendario(ref)])
                    for cal in calendarios
                ] + [(None, [])]
                for ec in ecs.values():
                    for plano in alcance_calendarios_de_folga(
                        ec, projecoes, hoje=ref
                    ).values():
                        bloqueados = {b["de"] for b in plano["barrados"]}
                        comps = {competencia_do_fato(ec.colaborador, d)
                                 for d in bloqueados}
                        if bloqueados and plano["competencias"] - comps:
                            dias = bloqueados | (plano["dias"] & plano["datas_foto"])
                            hits[1].update((ec.colaborador_id, d) for d in dias
                                           if (ec.colaborador_id, d) in vinculos)

            fora = FechamentoMensal.objects.filter(mes=mes, ano=2026).exclude(
                colaborador_id__in=universo.values("pk")
            ).select_related("colaborador__empresa")
            ids_fora = {
                f.colaborador_id for f in fora
                if valores_do_gravado(f.colaborador, mes, 2026) is not None
            }

            for item in range(1, 14):
                ids = {cid for cid, _ in hits[item]}
                ndias = len(hits[item])
                if item == 12:
                    ids, ndias = ids_fora, -1
                resultado.append((2026, mes, item, len(ids), ndias, *sorted(ids)))
            resultado.append((2026, mes, 0, len(incertos)))

        transaction.set_rollback(True)

    for linha in resultado:
        print(*linha)

try:
    sondar()
except Exception:
    print(0, -1)
```

**Limites da sonda [nao verificado].**

- F3 mede propostas sobre o cadastro atual e os dias explicitados pelo plano. Alterações exclusivamente na foto aberta podem escapar (`app/escala/folgas.py:157-166`).
- Itens 3, 5, 6, 8, 10 e 11 medem exposição. Atos realizados, corridas, exceções efetivas, minutos e dinheiro errado permanecem [nao verificado].
- Central e B4 medem perguntas atualmente vivas respondidas. Aprovação individual de exceções e aceites históricos [nao verificado].
- F6 conta pessoas com mensal fora do universo. Dias atribuíveis permanecem desconhecidos, representados por `-1` (`app/ponto/services/fechamento.py:2355-2368`).

**Conferência [nao verificado].** Sonda não executada. Hash não confirmável por ausência de `.git` na cópia. Houve um desvio da dieta na leitura delegada de 146 linhas de `app/pautas/management/commands/pauta_pago_x_devido_exportada.py`. Nenhum arquivo foi alterado.

## 23/12 15:58 · sessao 0f724790a543 · IA-RESPONDE-INDISPONIVEL · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO com dependencias reais | onde: app/core/tests/test_ia_demora_nao_e_indisponivel.py:40

### Cura

Implementada a frase aprovada quando ocorre `ReadTimeout` ou `RemoteProtocolError` e `estado_do_modulo()` confirma serviço ativo. A consulta recebe prazo de 5 segundos. (`app/core/views_ia.py:929`)

O prazo padrão segue em 60 segundos. O log registra o tipo da exceção e o tempo decorrido. (`app/core/views_ia.py:26`, `app/core/views_ia.py:936`)

### RED e controles

Criado `SimpleTestCase` dedicado, com dublê de `_chamar_servico`. (`app/core/tests/test_ia_demora_nao_e_indisponivel.py:11`)

| Caso | Base | Cópia |
|---|---|---|
| Leitura estourada, ativo | RED | Verde | [nao verificado]
| Conexão cortada, ativo | RED | Verde | [nao verificado]
| Leitura estourada, indisponível | Verde | Verde | [nao verificado]
| ConnectError e demais falhas | Verde | Verde | [nao verificado]
| Resposta normal | Verde | Verde | [nao verificado]

Resultados do ensaio substitutivo com Django e httpx simulados (`ensaio_base.txt:43`, `ensaio_copia.txt:14`). Execução com dependências reais **[nao verificado]**, pois o ambiente local carece delas.

Ruff 0.17.4 passou em todo `app/` (`ruff_ia.txt:1`). Versão fixada 0.16.4 [nao verificado]. [nao verificado]

### Censo de leitores

- O copiloto exibe `d.resposta`. A introdução de `demorou` dispensa alteração de JavaScript. (`app/templates/core/_copiloto.html:187`)
- A trilha consome o motivo da aplicação de propostas confirmadas. (`app/core/views_ia.py:899`, `app/core/intake_conversa.py:79`)
- O teste existente de indisponibilidade continua coberto pela mensagem anterior. (`app/core/tests/test_ia_painel.py:48`)
- A navbar continua consultando a autoridade existente com prazo padrão. (`app/core/context_processors_ia.py:26`)

### Mutantes

Os três patches passaram em `git apply --check`. A morte de cada mutante foi observada no ensaio substitutivo.

**M1 — omitir consulta de estado.** Morto pelo controle de serviço indisponível e pela exigência da consulta nos REDs. (`app/core/tests/test_ia_demora_nao_e_indisponivel.py:31`, `:46`; `ensaio_M1.txt:79`)

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -936,6 +936,5 @@
             logger.warning('IA /api/perguntar/ falhou com %s apos %.2fs',
                            type(exc).__name__, time.monotonic() - inicio)
-            if estado_do_modulo(timeout=5.0) == ATIVO:
-                return JsonResponse({'resposta': DEMOROU, 'motivo': 'demorou'})
+            return JsonResponse({'resposta': DEMOROU, 'motivo': 'demorou'})
         # servico fora do ar nao pode virar erro na cara do admin
         return JsonResponse({'resposta': FORA_DO_AR, 'motivo': 'servico_fora'})
```

**M2 — tratar qualquer exceção como demora.** Morto pelo controle `ConnectError` e demais falhas. (`app/core/tests/test_ia_demora_nao_e_indisponivel.py:54`; `ensaio_M2.txt:110`)

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -933,5 +933,5 @@
                                  'historico': _fio_do_pedido(request)})
     except Exception as exc:
-        if isinstance(exc, (httpx.ReadTimeout, httpx.RemoteProtocolError)):
+        if isinstance(exc, Exception):
             logger.warning('IA /api/perguntar/ falhou com %s apos %.2fs',
                            type(exc).__name__, time.monotonic() - inicio)
```

**M3 — retirar RemoteProtocolError.** Morto pelo RED de conexão cortada. (`app/core/tests/test_ia_demora_nao_e_indisponivel.py:43`; `ensaio_M3.txt:30`)

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -933,5 +933,5 @@
                                  'historico': _fio_do_pedido(request)})
     except Exception as exc:
-        if isinstance(exc, (httpx.ReadTimeout, httpx.RemoteProtocolError)):
+        if isinstance(exc, httpx.ReadTimeout):
             logger.warning('IA /api/perguntar/ falhou com %s apos %.2fs',
                            type(exc).__name__, time.monotonic() - inicio)
```

CASO-DE-ORIGEM: admin, 23/12 15:00:35 → mensagem de demora e convite para tentar novamente, condicionado ao serviço ativo (`app/core/views_ia.py:938`). Reprodução em produção [nao verificado].

LEI-AKITA: origem=app/core/views_ia.py:934, testemunha=app/core/views_ia.py:50, RED=app/core/tests/test_ia_demora_nao_e_indisponivel.py:40, quem-mais-le=app/templates/core/_copiloto.html:187 e app/core/context_processors_ia.py:26, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

Certificação pendente pelo Code e pelo opus verificador.

## 23/12 15:58 · sessao ef9606d6bb37 · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: medir concorrencia real e carga no core | onde: docker-compose.mensageria.yml:24

**1. B1 permanece parcialmente aberto.** Espera nominal das rotas `/api/status/` e `/health/` do mensageria sob saturação:

| Perguntas simultâneas | Hoje | Diff |
|---|---|---|
| 1 | Livre | Livre |
| 2 | ~30 s | Livre |
| 3 | ~30 s | ~75 s |
| 4 | ~30–60 s | ~75 s |

`docker-compose.mensageria.yml:24`, `mensageria/config/urls.py:7-15`.

Com cache vencido, a navbar pode esperar 60 s, desabilitar o botão e guardar a indisponibilidade por outros 60 s. `app/core/views_ia.py:24-54`, `app/core/context_processors_ia.py:22-34`.

O x_6 registra zero pares na amostra da tela e um par de mortes em 30 dias. Falta o censo das chegadas simultâneas. Saturação por três ou quatro perguntas em produção [nao verificado]. A dúvida mantém B1. `x_6_medidas.txt:2-3`, `CLAUDE.md:166-171`.

**2. O terceiro trabalhador aumenta:**

- Cópias independentes dos quatro caches locais, com novas consultas ao core quando vencem. `mensageria/nucleo/ferramentas.py:255-262,1235-1270,1319-1326,1465-1469`.
- Capacidade nominal de conexões simultâneas ao PostgreSQL de duas para três. Folga do banco [nao verificado]. `mensageria/config/settings.py:30-36`.
- Concorrência das leituras pesadas em até 50%. O consumo efetivo do core [nao verificado]. `mensageria/nucleo/ferramentas.py:372-431`.

O teto de geração é por chamada. O diário grava no banco e sua detecção de repetição já admite corrida concorrente. `mensageria/nucleo/copiloto.py:24,661-676`, `mensageria/nucleo/diario.py:89-102,128-144`.

**3. Aval.** Cabe como mitigação técnica do item (2), dentro do limite literal “tocar em qualquer coisa fora do mensageria e da frase do item (3)”. O prazo de 75 s cumpre o item. `x_5_aval.txt:4,7`, `docker-compose.mensageria.yml:24`.

**4. Fila 1 — corrigir a documentação.** O máximo simultâneo de duas perguntas carece de prova. Os 101 timeouts e sete diurnos conferem com x_6, mas atribuir todos à experiência do admin é incorreto. Registro no BACKLOG [nao verificado]. `docker-compose.mensageria.yml:23`, `x_3_mensagem.txt:3-10`, `x_6_medidas.txt:2-3`.

**5. Fila 2 — exame noturno.** O veredito já estava interrompido hoje. Os seis tiros mortos em 23/12 poderiam consumir até 270 s adicionais, reduzindo a cobertura parcial, embora possam produzir respostas válidas. Piora efetiva [nao verificado]. `x_6_medidas.txt:5`, `eval/harness.py:73-86`, `eval/noturno.py:36-44`.

## 23/12 15:56 · sessao 5ff7b8f872cc · - · - · origem=Ronald (tmux)

- **F3:** continua a recusa integral de calendário misto. `alcance_calendarios_de_folga(ec, projecoes, *, hoje)` retorna os vetos e dias atingidos. Cabe na própria porta administrativa. A recusa ocorre antes da gravação, conservando o calendário e a foto. `app/escala/folgas.py:102-166`, `app/colaboradores/services/vinculo.py:510-518`.
- **Central:** validação legada conserva K6/F6. A sonda deve comparar `estado_aplicacao_pergunta(disputa,p,*,ato_humano=False)` com a modalidade avulsa. Para aceite de folga, usar `checar_declaracao(*,colaborador,dias,tipo,ato_humano=False)`. As recusas precedem a escrita. `app/chamados/services/acoes_disputa.py:27`, `app/chamados/services/materializacao.py:893-963,983-1010`, `app/ponto/services/declarar_dia.py:135-161`.
- **Vínculos:** regeneração passada e futura ainda conservam a guarda do TXT. A exposição pode ser medida por `competencia_fechada_para_celula` e `motivo_que_barra_ato_humano`; a ocorrência efetiva depende da intenção de alterar cadastro. O pós-vínculo ainda grava projeção de furos. `app/colaboradores/services/vinculo.py:358-375`, `app/ponto/portas/celula.py:254,355-370`, `app/colaboradores/services/pos_vinculo.py:72-105`.
- **Cobrança humana:** `julgar_celula(...,apply_=False,forcar=True,toque=True)` permite medir candidatos ao pulo por competência entregue, comparando com `ato_humano=True`. A resposta efetiva após emissão continua [nao verificado]. `app/chamados/services/cobrar_dia.py:41-69`, `app/ponto/services/cartorio.py:1426-1434,1677-1681,2423-2541`.
- **B4:** o aceite carimba pergunta quando existe folga lançada, mesmo se férias vencem pela precedência. Medir `o_dia_ja_e_folga(c,d) and fatos_do_dia(c,d)['faixa']=='ferias'`, e cruzar com perguntas de aceite. Há risco de carimbo incorreto, consequência monetária [nao verificado]. `app/chamados/services/validacao.py:545-582`, `app/ponto/services/declarar_dia.py:78-96`, `app/ponto/precedencia.py:274-289,468-496`.

Nenhum teste ou escritor executado. O hash não pôde ser confirmado pela ausência de `.git` na cópia [nao verificado]. [nao verificado]

## 23/12 15:55 · sessao 326517baeb33 · - · - · origem=Ronald (tmux)

| Item | HEAD e condição | Saída e risco |
|---|---|---|
| Corrida entre grades | Ainda possível. `simular_trabalhou(colaborador,data,marcos,pausas,*,agora,batidas=None)` usa grades que releem vínculos e células. `app/ponto/services/veredito_celula.py:388-419,471-484`, `app/escala/utils.py:1438-1445` | Aviso ou bateria v3. Não há escrita pelo GET. POST refaz ensaio sob trava. `app/ponto/services/veredito_celula.py:512-552` |
| `_abs_marcos` | Duplicação permanece. Trabalho imperfeito com marcos cadastrados chega a `_abs_marcos(data,marcos,pausas=None)`; autoridade existente `cadeia_do_dia(dia,marcos,pausas)`. `app/ponto/services/veredito_celula.py:57-79,411-419`, `app/escala/utils.py:331-364` | Bateria v3. Divergência de dinheiro [nao verificado]. |
| F5 | Pós-vínculo permanece no atomic sob trava Empresa, após qualquer Resolver bem-sucedido. `reconciliar_apos_vinculo(colaborador,desde,ate=None,autor=None,motivo='',ja_julgados=())`. `app/ponto/views.py:3644-3659`, `app/colaboradores/services/pos_vinculo.py:56-116` | Bateria v3. Contenção da entrega pela trava é possível. `app/folha/export.py:601-620`. Dinheiro incorreto [nao verificado]. |
| F6 | `recalcular_por_evento` retorna sem relavra se a pessoa está fora de `universo_da_competencia(mes,ano,empresa_id=None)`. `app/ponto/services/fechamento.py:511-572,2355-2368` | Sim, mantém gravado antigo potencialmente incorreto. O leitor de exportação consulta gravados. `app/folha/export.py:881-910`. Saída existente `sem_devido`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`. |

Sonda F6 pode chamar `valores_do_gravado(colaborador,mes,ano)` (`app/ponto/portas/regen_exportada.py:77-84`) no complemento da queryset real do universo, contando pessoas e IDs de mensais. Dias atribuíveis, ocorrência de corrida, atos bem-sucedidos e sua contenção [nao verificado].

Espias com `wraps` das funções reais `grade_dia` e `_abs_marcos`, durante o simulador, contam exposição a múltiplas grades e à função duplicada. Ocorrência concreta da corrida [nao verificado].

Desvio de dieta informado ao coordenador. Uma janela de 146 linhas do comando de pauta foi lida sem justificativa prévia. Nenhum arquivo alterado.

## 23/12 15:55 · sessao 69b7b5ae93e0 · - · - · origem=Ronald (tmux)

- **Faltou/Justificado:** permanece. A view ativa `ato_humano` exclusivamente para Trabalhou avulso, e os outros vereditos gravam ausência aprovada após consultar somente a tranca. `app/ponto/views.py:3633-3636`, `app/ponto/services/veredito_celula.py:529-535,619-630`. A exposição é o veto de `motivo_que_barra_ato_humano(colaborador,dia)` sem tranca e com `veto_de_lancamento(colab,tipo,data,data_fim=None,excluir_pk=None,excluir_ausencias=())` favorável. `app/ponto/services/fechamento.py:2037-2106`, `app/ponto/precedencia.py:514-639`. Pode alterar célula e insumo de competência protegida. `app/ponto/services/veredito_celula.py:245-248`, `app/ponto/services/ausencia.py:232-275,768-770`.
- **B3:** permanece a possibilidade de corrida. O ato avulso trava Empresa, porém a tranca grava diretamente e a publicação trava apenas o lote. `app/ponto/services/veredito_celula.py:515-535`, `app/ponto/services/fechamento.py:1784-1814`, `app/holerite/management/commands/processar_lote_holerite.py:125-146`. A relavra reconfirma veto. Consequência financeira efetiva [nao verificado]. `app/ponto/services/fechamento.py:2343-2346`.
- **Trabalhou perfeito:** permanece. A F6 recusa antes do ensaio que reconhece o dia completo. `app/ponto/services/veredito_celula.py:529-551`. Sonda chama `competencia_fechada(colaborador,timestamp,*,data_turno=...)`, `_marcos_do_dia(colaborador,data,*,carga=None)` e `simular_trabalhou(colaborador,data,marcos,pausas,*,agora,batidas=None)` para identificar mensal aprovado e retorno `([], [], '')`. `app/ponto/janelas.py:87-114`, `app/ponto/services/veredito_celula.py:27-54,388-493`. Veto impede escrita.
- **F1:** materialização da saída curada no HEAD, com rollback e motivo no envelope. `app/ponto/services/justificativa.py:820-824`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1186-1224`. Outros atos de horário ainda propagam falha de relavra na confirmação. `app/ponto/services/veredito_celula.py:287-299`, `app/ponto/views.py:3619-3622`. Uma sonda estática não identifica falhas transacionais reais [nao verificado].

`resolver_dia_oferecido_nas_datas(colaborador,datas,*,agora=None,carga=None)` permite restringir a medida à oferta-base, com `None` indicando desconhecimento. `app/colaboradores/services/calendario.py:293-339`.

## 23/12 15:53 · sessao 0fc6acc51fdf · IA-RESPONDE-INDISPONIVEL · leitura · origem=Code

RESUMO: achado | proximo: sonda SQL x cálculo nas duas rotas | onde: app/chamados/services/fila.py:134 e app/chamados/services/fila_por_causa.py:208

## 1. Onde o tempo é gasto

### `/api/mensageria/fila-idade/`

A rota executa `idade_e_vazao()` integralmente a cada chamada. Calcula:

- Estoque por cinco faixas de idade.
- Chamados criados e resolvidos em 7 e 30 dias.
- Abertos, arquivados, registrados, categorias e partição por verbo.
- Chamados sem dia do fato.

`app/api/views_mensageria.py:669-686`, `app/chamados/services/fila.py:88-142`.

**Achado principal:** a descrição da rota promete um COUNT barato, mas `_sem_dia()` percorre todos os chamados vivos e executa `dias_do_fato()`. A consulta inicial carrega somente quatro campos. O juiz acessa `chamado.celula.data` individualmente e pode carregar o histórico de batidas quando precisa recuperar o dia. `app/chamados/services/juizes_do_dia.py:92-96`, `app/chamados/juizes.py:104-105,177-232`.

Além disso, `por_verbo()` percorre novamente os vivos e as perguntas associadas. Essa parte já utiliza o veredito lavrado e consultas em lote. `app/chamados/services/fila.py:53-67`, `app/chamados/services/raiox.py:65-172`.

**Hipótese de maior custo:** `_sem_dia()`, pelas consultas individuais e pelo julgamento do histórico. A participação de cada trecho nos segundos medidos está [nao verificado].

O contexto do copiloto sequer aproveita o campo `sem_dia_do_fato` devolvido pela rota. `mensageria/nucleo/ferramentas.py:1166-1195`.

### `/api/mensageria/fila-por-causa/`

Calcula 14 gavetas de diagnóstico, respectivos donos, ações, colaboradores, chamados, toques humanos e chamados resolvíveis por toque. `app/chamados/services/fila_por_causa.py:68-112,278-333`, `app/api/views_mensageria.py:1612-1632`.

O custo cresce em três dimensões:

- **Por chamado:** resolve o dia do fato e classifica a causa.
- **Por colaborador da fila:** carrega batidas e células desde o chamado mais antigo, recuando 60 dias, e executa o pareador.
- **Por disputa:** consulta perguntas, decisões e tranca da competência.

`app/chamados/services/fila_por_causa.py:60,160-209,214-275`.

Dois pontos concretos de repetição:

1. `_gaveta_de()` chama `_disputa_do_chamado()` individualmente. Este chama um carregador em lote com apenas um chamado, fazendo até duas consultas por item. Havendo disputa, `respostas_sem_veredito()` acrescenta leituras e julgamento das perguntas. `app/chamados/services/fila_por_causa.py:221-226`, `app/chamados/services/fio.py:121-193`, `app/chamados/models.py:2082-2133`.
2. `particionar()` já devolve o mapa `dias`. `toques()` recebe essa mesma partição e executa `dias_do_fato()` novamente sobre todos os chamados. `app/chamados/services/fila_por_causa.py:208-209,318-319`.

**Hipótese de maior custo:** a soma das consultas por disputa, da recuperação repetida dos dias e do pareamento por colaborador. A divisão do tempo está [nao verificado].

### Universo percorrido

| Rota | Universo |
|---|---|
| Idade | Todos os vivos na partição por verbo e no contador sem dia. Referência histórica de 2.346 chamados em 08/09. `app/chamados/services/painel.py:135-155` |
| Causa | Todos os chamados em cobrança e seus colaboradores distintos. Referência histórica de 1.400 chamados, com 10 segundos de processamento. `app/chamados/services/fila_por_causa.py:160-209`, `mensageria/nucleo/ferramentas.py:1460-1463` |

Quantidade atual de chamados, pessoas, perguntas, batidas e células percorridas em 23/12: [nao verificado].

O código chama `fila-idade` no contexto padrão e `fila-por-causa` quando reconhece pergunta de estratégia. Os limites respectivos são 30 e 45 segundos. `mensageria/nucleo/ferramentas.py:372-390,1558-1566`, `mensageria/nucleo/core_client.py:249,397`.

## 2. Conta pronta e outros consumidores

**Já existe uma lavra parcial das duas contas**, a cada cinco minutos, em `PlacarNavbar.payload_placar`. `app/config/crons.py:411-412`, `app/core/management/commands/lavrar_badge_navbar.py:39-93`.

| Conta gravada | Consumidor |
|---|---|
| Verbo, cobrança e arquivados | Placar da Central sem filtros. `app/chamados/views.py:865-900` |
| Validar + Decidir e total da fila | Navbar. `app/core/context_processors.py:70-112,140-150` |
| Fila aberta por empresa | Inteligência. `app/inteligencia/views.py:101-105` |
| Total de toques e bloqueios de fechamento | `app/core/management/commands/lavrar_badge_navbar.py:63-78` |

A resposta completa de causa tem também cache de 300 segundos por cliente na mensageria. `mensageria/nucleo/ferramentas.py:1459-1469`.

A existência de lavra integral das faixas de idade, vazão e gavetas detalhadas por causa está [nao verificado].

**Quem repete o custo hoje pelo código:**

- A abertura da Central e seu placar filtrado repetem a partição por verbo. `app/chamados/views.py:757-775,891-900`, `app/chamados/services/painel.py:229-232`.
- A revisão semanal da supervisão repete a partição por causa, inclusive pela rota `/api/mensageria/revisao-semanal/`. `app/api/views_mensageria.py:2231-2237`, `app/escala/services/fase_12x36.py:267-278`.
- O cron da navbar também paga uma partição por causa a cada ciclo. `app/core/management/commands/lavrar_badge_navbar.py:58-65`.

Tempo atual desses consumidores: [nao verificado].

## 3. Obras vivas relacionadas

| Obra | Relação encontrada |
|---|---|
| O121 | Fatia 2/3 trata da lentidão do calendário e da gaveta, com teto de duas voltas. O mesmo gargalo das rotas está [nao verificado]. `app/docs/BACKLOG.md:1414-1415` |
| PIRAMIDE-DOS-JUIZES | Programa de unificação por camada, com migração de violações comprovadas após P3. A repetição de juízes nestas rotas é candidata à conferência do censo. `app/docs/BACKLOG.md:2421`, `app/docs/CORTES.md:970` |
| ORDEM-CADASTRO-CELULA | Trabalha na origem do vínculo e da célula. A K1 está reduzida à cobrança e ao marco. Sobreposição direta com a lentidão [nao verificado]. `app/docs/BACKLOG.md:2232` |
| DIA-DA-BATIDA-JUIZ-UNICO | Trabalha na entrada única do juiz de turno e marcos, autoridade consumida na recuperação dos dias do fato. É a dependência mais direta a conferir. `app/docs/CORTES.md:907`, `app/ponto/turnos.py:3071-3110` |

O item específico **FILA-POR-CAUSA-AS-OF** foi encerrado em 11/12 por falta de movimentação e dono. Tratava da data de referência da fase. `app/docs/BACKLOG.md:1081`.

As ocorrências de copiloto nos CORTES tratam também de RBAC e contadores estruturais. Corte específico que autorize a cura desta lentidão [nao verificado]. `app/docs/CORTES.md:511,570`.

## 4. Sonda mínima — até 55 segundos

Proposta de sonda, ainda [nao verificado] em produção.

Executar duas leituras em paralelo, na sessão que possui acesso ao banco, em transações somente leitura, com teto externo de 50 segundos.

| Leitura | Trechos instrumentados |
|---|---|
| Idade | `idade_e_vazao()`, `_sem_dia()`, `por_verbo()`. `app/chamados/services/fila.py:78-142` |
| Causa | `quadro(top=3)`, `particionar()`, `_gaveta_de()`, `dias_do_fato()` e `toques(p=q.pop('_particao'))`. `app/api/views_mensageria.py:1612-1616`, `app/chamados/services/fila_por_causa.py:139-333` |

Usar `connection.execute_wrapper` e relógio monotônico, em memória, emitindo por etapa:

- Número de consultas SQL e tempo acumulado.
- Tempo total e tempo restante fora da execução SQL.
- Consultas repetidas por formato, sem valores pessoais.
- Quantidade de chamados e colaboradores distintos.

O tempo restante inclui cálculo Python, transferência de resultados e materialização ORM. O perfil por função permite distinguir esses componentes. Se o teto chegar antes da conclusão, recolher etapa corrente e contadores parciais.

Nenhum resultado dessa sonda foi medido nesta leitura. [nao verificado].

## 5. ENTRADA-DE-OBRA

Conforme `CLAUDE.md:255-281`:

1. **Já faz ou é produção?** As contas existem. A indisponibilidade das rotas está medida, com 75 dos 100 timeouts ocorrendo durante leituras do sistema. `x_1_fatos.txt:2-6` (anexo fornecido).
2. **Quanto afeta?** Há medida da indisponibilidade. Pessoas distintas, dias e eventual efeito por competência ainda estão [nao verificado].
3. **Cabe em saída que já existe?** Existe lavra parcial utilizável para conferir o reaproveitamento na origem. `app/core/management/commands/lavrar_badge_navbar.py:39-93`.
4. **Depende de juiz em obra?** Conferir primeiro a dependência da DIA-DA-BATIDA-JUIZ-UNICO e da PIRAMIDE-DOS-JUIZES. O enquadramento como fatia depende da sonda. `CLAUDE.md:273-276`.
5. **Apetite.** Proposta de teto de duas voltas, uma de medição e outra de validação do enquadramento na origem existente. Esgotado o teto, reduzir ou encerrar conforme `CLAUDE.md:277-281`.

**Próximo passo:** executar a sonda do item 4 antes de decidir a abertura ou absorção da obra.

Leitura concluída sem alterações de arquivos. O hash por Git está [nao verificado], pois a cópia disponibilizada não contém histórico Git acessível.

## 23/12 15:53 · sessao 3bbe3e49d2ee · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: verde | proximo: devolver o aval conferido ao Code, com a origem da lentidao registrada em fila | onde: docker-compose.mensageria.yml:20 [nao verificado]

### 1. Conformidade com os cortes e leis vivas

**Itens (2) e (3) válidos.**

- A LEI-AKITA 1 determina literalmente: `Cura vai no sitio que e' a FONTE.` O comando do compose é a fonte da configuração que encerra prematuramente o trabalhador. A confirmação exigida pelo item (1) consta de `x_2_fatos.txt:2`. (`CLAUDE.md:11-13`, `app/docs/LEIS.md:59`, `docker-compose.mensageria.yml:20`)
- A lentidão das rotas do sistema fica como saldo de origem, respeitando o escopo literal do aval. A regra vigente estabelece `Achado fora do marco segue o ESMERIL.` (`x_1_aval.txt:7`, `x_2_fatos.txt:3-6`, `CLAUDE.md:31`, `CLAUDE.md:172`)
- O item (3) é compatível com o contrato existente. O caso de indisponibilidade real continua cobrado por `self.assertIn('indispon', r.json()['resposta'].lower())`. (`app/core/tests/test_ia_painel.py:48-52`)
- O corte HAIKU-OPERADOR permanece respeitado: `REGISTRAR, nao construir`. (`app/docs/CORTES.md:862`)

### 2. Publicação sem reiniciar o saas_core

**Cabe pelo HUP gracioso.** O comando literal é:

```sh
docker kill -s HUP saas_core saas_ui mensageria
```

`bin/deploy.sh:338`.

O próprio deploy declara `o master nao cai, cada worker termina a requisicao em voo e e' substituido por um novo`. O restart está restrito ao ramo `--restart`, que seria proibido pelo aval. (`bin/deploy.sh:303-321`)

O modo `--sem-migrate` recusa migrations pendentes do core. A situação desse portão no momento da publicação é [nao verificado]. (`bin/deploy.sh:197-200`)

Alteração do `command:` do mensageria exige recriação pelo compose, conforme `bin/deploy.sh:20-22`.

### 3. Leitores do compose e de `--max-requests 0`

| Leitor | Expressão literal | Efeito de acrescentar `--timeout N` |
|---|---|---|
| Selo de host | `*gunicorn*--max-requests\ 0*)` (`bin/selo_reciclagem.sh:55`) | Compatível |
| Selo do compose | `grep -q -- '--max-requests 0' docker-compose.mensageria.yml` (`bin/selo_reciclagem.sh:64`) | Compatível |
| Deploy | `bash "$RAIZ/bin/selo_reciclagem.sh"` (`bin/deploy.sh:284`, `bin/deploy.sh:404`) | Compatível |
| Teste de contrato | `CONFS = ('gunicorn.conf.py', 'gunicorn.core.conf.py')` e `valor_de(fonte, 'max_requests')` (`app/core/tests/test_contract_reciclagem.py:26`, `app/core/tests/test_contract_reciclagem.py:49-55`) | Compatível |

Outros consumidores externos à cópia: [nao verificado].

### 4. Construtor e classificação

- **`docker-compose.mensageria.yml` — Code, sessão principal**, como ato de infra. O wrapper proíbe expressamente `(r"(^|/)docker-compose", "docker-compose*")`. O subagente opus construtor também está restrito às hipóteses de `bin/disjuntor.py:4219-4223`. (`bin/codex_pergunta.sh:333`, `bin/deploy.sh:22`)
- **`app/core/views_ia.py` — Codex construtor.** A regra diz `PADRAO para todo app/ e bin/ que bin/codex_pergunta.sh permite`. (`CLAUDE.md:329-332`)

**Mão dupla**, considerando exclusivamente a alteração dos dois arquivos nomeados. Ambos passam pelos critérios de caminho e da pétrea, chegando ao retorno `return False, ('mao dupla: ...')`. (`bin/mao_unica.py:233-251`, `bin/mao_unica.py:280-293`, `bin/codex_pergunta.sh:345-358`)

### 5. Chamadores e prazos

- Admin: `TIMEOUT = 60.0`. (`app/core/views_ia.py:24`, `app/core/views_ia.py:39-40`)
- Exame noturno: `urllib.request.urlopen(req, timeout=90)`, com subprocesso de 120 s. (`eval/harness.py:24`, `eval/harness.py:53-56`)
- O cron chama `noturno.py`, às 05:02 segundo a documentação, que executa `harness.py`. (`app/config/crons.py:639-640`, `app/docs/CRONS.md:40`, `eval/noturno.py:36-37`)
- `gerar_haiku_dentes.py` lê fontes por `ast.parse(caminho.read_text(...))`. A ocorrência de `/api/perguntar/` é texto da tabela gerada. (`bin/gerar_haiku_dentes.py:27-28`, `bin/gerar_haiku_dentes.py:187-191`)

**75 s pode encerrar o trabalhador enquanto o exame ainda aguarda**, pois este espera 90 s. A existência de perguntas que efetivamente completariam entre 75 e 90 s é [nao verificado]. (`eval/harness.py:24`)

### Fila

- Corrigir no relato a origem do incidente. O trabalhador morreu lendo rotas do sistema. O modelo sequer foi chamado naquela pergunta. (`x_2_fatos.txt:3-4`)
- Registrar os 100 timeouts dos últimos 30 dias, sendo 75 nas leituras do sistema e 25 nas do modelo. Dos 100, 94 pertenciam ao exame noturno. (`x_2_fatos.txt:5`, `x_2_fatos.txt:8`)
- Considerar na conta do prazo os 57,8 s medidos de contexto e os 20 s configurados para o modelo. A soma ilustrativa chega a 77,8 s. (`x_2_fatos.txt:6`, `mensageria/nucleo/ia.py:20`)

O aceite da pergunta longa após a alteração permanece [nao verificado].

## 23/12 15:52 · sessao a6dc10f9b13f · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: resolver a regressao de disponibilidade antes do pouso | onde: docker-compose.mensageria.yml:23 [nao verificado]

## 1. A conta dos 75 s

A conta fecha como margem para o proxy do core, mas não como orçamento completo da pergunta.

- O core configura 60 s para a chamada HTTP. `app/core/views_ia.py:24,32-40`.
- As ferramentas fazem consultas sucessivas, com prazos individuais de 30, 45 e até 60 s. `mensageria/nucleo/ferramentas.py:372-430`, `mensageria/nucleo/core_client.py:249,282,316,397`.
- O modelo tem prazo de 20 s por chamada e admite uma segunda tentativa de reescrita. `mensageria/nucleo/ia.py:20,79-90`, `mensageria/nucleo/copiloto.py:661-676`.

Com os contextos medidos no anexo:

| Pergunta | Contexto | Uma chamada ao modelo | Duas chamadas |
|---|---:|---:|---:|
| Simples | 33,3 s | 53,3 s | 73,3 s |
| Escala | 57,8 s | 77,8 s | 97,8 s |

Valores calculados usando os prazos nominais, sem despesas adicionais de processamento. `x_2_fatos.txt:6`, `mensageria/nucleo/copiloto.py:661-676`.

O exame noturno também chama `/api/perguntar/` e espera 90 s. A rota `/chat/` usa o mesmo motor. Portanto, existe consumidor interessado na resposta depois dos 75 s. `eval/harness.py:18-24`, `mensageria/nucleo/views.py:84-108`.

## 2. BLOQUEIO B1 — regressão de disponibilidade

Os dois trabalhadores síncronos são compartilhados pelas rotas do mensageria. O diff aumenta de 30 para 75 s o prazo nominal de ocupação de cada trabalhador. `docker-compose.mensageria.yml:23`, `mensageria/config/urls.py:10-18`, `x_1_diff.patch`.

Com duas perguntas simultâneas suficientemente longas:

| Consumidor | Antes | Depois |
|---|---|---|
| `/api/status/` | Espera pela liberação por volta de 30 s | Pode esperar até 75 s |
| `/health/` do mensageria | Mesma fila | Até 45 s adicionais de ocupação dos trabalhadores |
| Navbar com cache vencido | Pode obter status após a liberação dos trabalhadores | Pode esgotar seus próprios 60 s |

Comparação dos prazos nominais, sujeita ao tempo de reposição dos trabalhadores e à fila de pedidos. `docker-compose.mensageria.yml:23`, `mensageria/config/urls.py:7-15`, `app/core/views_ia.py:24-54`.

**A navbar amplia o efeito para outras páginas do sistema.** O processador de contexto consulta o serviço sincronamente quando falta cache. Se a consulta expira, grava `indisponivel` por outros 60 s e o botão aparece desabilitado. Consultas concorrentes durante a falta de cache podem acumular espera na UI. `app/config/settings/base.py:77-85`, `app/core/context_processors_ia.py:12-32`, `app/templates/base.html:301-303`.

O `/health/` público pertence ao saas_core, com trabalhadores próprios. Seu impacto indireto por carga concorrente está [nao verificado]. `Caddyfile:8-10`, `app/gunicorn.core.conf.py:1-6`.

A prova de saúde do `deploy.sh` usa o cliente de testes do Django dentro do contêiner e pode passar durante a saturação do Gunicorn. `bin/deploy.sh:373-396`.

A janela de saturação adicional decorre diretamente deste diff. Sua frequência em produção está [nao verificado].

## 3. Leitores da configuração

- `bin/selo_reciclagem.sh:53-68` aceita argumentos adicionais depois de `--max-requests 0` e verifica sua presença no compose.
- `bin/deploy.sh:284,404` invoca esse selo antes e depois da publicação.
- `bin/recursos.sh:191-197` verifica o cpuset vivo e o compose principal.

Nenhuma incompatibilidade encontrada nesses leitores. A configuração efetiva do PID 1 após a recriação está [nao verificado].

## 4. Recriação

O novo contêiner executará novamente `migrate --noinput` e importará o código presente na montagem `./mensageria:/srv`. Também carregará o ambiente declarado e a configuração de recursos e exposição de porta. `docker-compose.mensageria.yml:2-26`.

O anexo informa imagem idêntica, ambiente igual, migrações pendentes zero e log antigo copiado. `x_2_fatos.txt:7`.

Perdas possíveis:

- Requisições em andamento e processos iniciados por `docker exec`.
- Memória e caches locais dos trabalhadores, incluindo o cache da fila por causa.
- Log associado ao contêiner removido.

`eval/harness.py:45-56`, `mensageria/bin/sentinela_diario.sh:16`, `mensageria/nucleo/ferramentas.py:1465-1469`, `x_2_fatos.txt:7`.

Os registros persistentes do diário utilizam PostgreSQL no serviço `db`. `mensageria/nucleo/diario.py:140-143`, `mensageria/config/settings.py:30-37`.

Igualdade do código em disco com o código carregado pelos trabalhadores atuais, configuração efetiva da rede, duração da interrupção e existência de pedidos durante a recriação estão [nao verificado]. O compose principal não pôde ser conferido.

## 5. Fila

**F1 — Corrigir o comentário e a mensagem.** A afirmação de que ninguém espera além dos 75 s é falsa para o exame noturno. A aplicação dos 60 s como teto absoluto de duração também carece de demonstração. `eval/harness.py:18-24`, `app/core/views_ia.py:32-40`, `docker-compose.mensageria.yml:22`.

**F2 — Corrigir o diagnóstico da origem da demora.** Os fatos mostram mortes em `propostas_escala` e 25 mortes durante leitura do modelo. As médias de 15–18 s e a afirmação de que a causa se restringe a duas rotas não estão sustentadas pelo anexo. Registro no BACKLOG [nao verificado]. `x_2_fatos.txt:3-6`, `x_3_mensagem.txt:7-8`.

**F3 — Conferir o orçamento do exame noturno.** O harness executa perguntas sequencialmente e tem prazo global de 1.200 s no processo pai. Permitir mais 45 s por tiro pode aumentar o risco de interrupção da rodada. Impacto real [nao verificado]. `eval/harness.py:73-86`, `eval/noturno.py:36-37`.

O diff declara os 75 s conforme o item (2) descrito no pedido. O bloqueio é exclusivamente B1, pela regressão introduzida nas rotas compartilhadas e na renderização da UI. `docker-compose.mensageria.yml:23`, `app/core/context_processors_ia.py:22-28`.

Nota de leitura — uma chamada de leitura excedeu a janela solicitada em `mensageria/nucleo/views.py:1`, com saída truncada. Nenhum arquivo foi alterado.

## 23/12 15:18 · sessao ce796473e94d · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code roda selo, mutantes pendentes e ruff na VM | onde: bin/tests/test_tentativa.sh:246

## Entrega

- `bin/tentativa.py` — **200 linhas**.
- `bin/tests/test_tentativa.sh` — **248 linhas**.

Ambos dentro do teto da obra. (`bin/tentativa.py:200`, `bin/tests/test_tentativa.sh:248`)

**CASO-DE-ORIGEM:** TERM com `resultado=success`, `forma=killed`, `codigo=TERM` deve produzir estado vermelho e rc 90, conforme a regra implementada e o C2. A execução desta contraprova na VM permanece [nao verificado]. (`x_3_prova_gancho.txt:7`, `bin/tentativa.py:69`, `bin/tentativa.py:90`, `bin/tests/test_tentativa.sh:169`)

## Execuções locais

| Prova | Resultado | Onde |
|---|---|---|
| RED sem supervisor | rc 1, `VERMELHO RED: bin/tentativa.py ausente` | `bin/tests/test_tentativa.sh:14` |
| C10 | Guarda local exercitada, rc 90 e diagnóstico | `bin/tests/test_tentativa.sh:107` |
| C12 | `VERDE C12` | `bin/tests/test_tentativa.sh:114` |
| C14 | `VERDE C14` | `bin/tests/test_tentativa.sh:121` |
| C15 | `VERDE C15` | `bin/tests/test_tentativa.sh:131` |
| C15 com leitor plantado | rc 1, `VERMELHO C15: leitor antes da etapa: app/leitor.py` | `bin/tests/test_tentativa.sh:140` |
| `bash -n` | rc 0 | `bin/tests/test_tentativa.sh:1` |
| AST Python | Sem erro | `bin/tentativa.py:1` |
| `ruff` | Executável ausente, rc 127 | [nao verificado] |

**O selo completo saiu vermelho**, rc 1, com a frase:

```text
VERMELHO BARRAMENTO: sem barramento de usuario: Failed to connect to bus: Operation not permitted
```

C1–C9, C11 e C13 aguardam execução. A contraprova de C10 com barramento disponível também permanece [nao verificado]. (`bin/tests/test_tentativa.sh:243`)

## Mutantes

Os nove patches abaixo passaram em `git apply --check --no-index` sobre uma cópia temporária do supervisor. A certificação cabe ao Code.

O selo aceita o número do caso como argumento para executar a contraprova individual. (`bin/tests/test_tentativa.sh:11`, `bin/tests/test_tentativa.sh:240`)

### M1 — regra sem resultado

C9, frase esperada `VERMELHO C9: rc esperado 90, veio 0` [nao verificado]. C14 também produziu rc 1 e `VERMELHO C14: resultado deu verde` na execução local. (`bin/tests/test_tentativa.sh:45`, `:121`, `:204`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -68,5 +68,5 @@
 
 def verde(fechou, integro): [nao verificado]
-    return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
+    return (integro and len(fechou) == 1
             and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
 
```

### M2 — regra sem forma

C14 produziu rc 1 e `VERMELHO C14: forma deu verde`. (`bin/tests/test_tentativa.sh:128`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -69,5 +69,5 @@
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
 
 
```

### M3 — regra sem código

C14 produziu rc 1 e `VERMELHO C14: codigo deu verde`. (`bin/tests/test_tentativa.sh:128`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -69,5 +69,5 @@
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and fechou[0]['forma'] == 'exited')
 
 
```

### M4 — not-found como verde [nao verificado]

C4, frase esperada `VERMELHO C4: estado esperado sem fim`. [nao verificado] (`bin/tests/test_tentativa.sh:175`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -115,5 +115,5 @@
         palavra = 'rodando'
     else:
-        palavra = 'sem fim'
+        palavra = 'verde' if bruto.get('LoadState') == 'not-found' else 'sem fim' [nao verificado]
     print(palavra)
     print(json.dumps(dict(abriu=abriu, fechou=fechamentos, **bruto)))
```

### M5 — falha do abriu ignorada

C10, frase esperada `VERMELHO C10: porta rodou sem abriu gravado`. [nao verificado] (`bin/tests/test_tentativa.sh:111`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -131,5 +131,5 @@
     except OSError as erro:
         print(f'registro: nao gravou abriu: {erro}', file=sys.stderr)
-        return 90
+        pass
     (RAIZ / evidencia).parent.mkdir(parents=True, exist_ok=True)
     pasta = Path(args.pasta).resolve()
```

### M6 — código do cliente decide

C2, frase esperada `VERMELHO C2: lanca apos TERM esperava rc 90, veio 0`. [nao verificado] (`bin/tests/test_tentativa.sh:169`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -136,5 +136,5 @@
     gancho = f':/usr/bin/python3 -B {json.dumps(str(SCRIPT).replace("%", "%%"))} fechou {tentativa}'
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
-    subprocess.run([
+    cliente = subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
@@ -145,10 +145,5 @@
         f'--setenv=PATH={caminho}', '--', '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
-    _, fechamentos, integro = le(tentativa)
-    if verde(fechamentos, integro): [nao verificado]
-        return 0
-    codigo = codigo_saida(fechamentos, integro)
-    print(f'{tentativa}: fim sem verde (rc {codigo})', file=sys.stderr) [nao verificado]
-    return codigo
+    return cliente.returncode
 
 
```

### M7 — 75 como vermelho

C7, frase esperada `VERMELHO C7: estado esperado sem vez`. [nao verificado] (`bin/tests/test_tentativa.sh:192`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -108,5 +108,5 @@
         palavra = 'sem fim'
     elif fechamentos:
-        palavra = 'sem vez' if codigo_saida(fechamentos, integro) == 75 else 'vermelho'
+        palavra = 'vermelho'
     elif not abriu:
         palavra = 'desconhecida'
```

### M8 — fechou escrito por quem espera, sem gancho

C8, frase esperada `VERMELHO C8: estado verde nao chegou no teto`. [nao verificado] (`bin/tests/test_tentativa.sh:197`, `:73`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -134,7 +134,6 @@
     (RAIZ / evidencia).parent.mkdir(parents=True, exist_ok=True)
     pasta = Path(args.pasta).resolve()
-    gancho = f':/usr/bin/python3 -B {json.dumps(str(SCRIPT).replace("%", "%%"))} fechou {tentativa}'
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
-    subprocess.run([
+    cliente = subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
@@ -142,7 +141,9 @@
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
-        '-p', f'ExecStopPost={gancho}', *[f'--setenv={nome}' for nome in args.env],
+        *[f'--setenv={nome}' for nome in args.env],
         f'--setenv=PATH={caminho}', '--', '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
+    grava('fechou', tentativa, invocacao='mutante', resultado='success' if cliente.returncode == 0 else 'exit-code',
+          forma='exited', codigo=cliente.returncode)
     _, fechamentos, integro = le(tentativa)
     if verde(fechamentos, integro): [nao verificado]
```

### M9 — argumento na descrição

C11, frase esperada `VERMELHO C11: argumento no diario`. [nao verificado] (`bin/tests/test_tentativa.sh:222`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -138,5 +138,5 @@
     subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
-        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
+        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo} ' + ' '.join(args.argumentos[1:]),
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60',
```

### M10 — ordem da consulta

Se o leitor abrir primeiro o registro, pode encontrar apenas `abriu`. Entre essa leitura e a consulta ao systemd, o gancho grava `fechou` e a unidade desaparece. O leitor classificaria uma tentativa concluída como `sem fim`. Consultar o systemd primeiro e ler o registro depois permite observar o encerramento já gravado. (`bin/tentativa.py:98`, `:105`, `:116`)

## Conduta

O registro tem caminho derivado do script real, abertura anterior ao lançamento, escrita em `O_APPEND` com um único `os.write` e fechamento pelo `ExecStopPost`. A regra do verde é compartilhada por `estado` e `lanca`. (`bin/tentativa.py:13`, `:29`, `:69`, `:82`, `:123`)

O selo tem teto de 53 segundos, com limite adicional de 3 segundos para encerramento, e limpeza por nomes das unidades do próprio ensaio. O tempo efetivo com barramento disponível permanece [nao verificado]. (`bin/tests/test_tentativa.sh:5`, `:18`)

Houve uma janela de leitura de 144 linhas do selo novo, acima da dieta de aproximadamente 120 linhas. (`bin/tests/test_tentativa.sh:107`, antes dos ajustes finais)

LEI-AKITA: origem=bin/tentativa.py:69, testemunha=x_3_prova_gancho.txt:7, RED=bin/tests/test_tentativa.sh:14, quem-mais-le=bin/tests/test_tentativa.sh:131 e bin/suite_impacto_host.sh:392, juizes novos=regra do verde (aval ESMERIL-REGISTRO-NOVO-2312-1458), padrao=n/a (instrumento).

**Pronto pendente da execução do Code na VM e do verificador.**

## 23/12 15:10 · sessao bc66c69a7892 · ENTRADA-LOTE3-2312 · leitura · origem=Code

RESUMO: achado | proximo: JUSTIFICATIVA-PAGA-O-PERIODO — medir parcial com justificativa aprovada e incorporar o saldo COBPARC | onde: app/docs/BACKLOG.md:2570

## Decisão de entrada

Nenhuma das 12 linhas demonstrou, pelas evidências disponíveis, dinheiro errado já exportado que justifique abrir imediatamente uma obra independente. A prioridade é medir a coincidência de ausência parcial e justificativa aprovada, que conserva uma divergência no caminho da cobrança e do abono. `app/escala/utils.py:1356-1391`, `app/ponto/services/efeito_ausencia.py:40-64`, `CLAUDE.md:263-282`

**Critério comum das sondas propostas**

- Usar a competência da empresa, pelo juiz `janela_fechamento`, contar colaboradores distintos, dias e minutos por causa, conferir a competência inteira e repetir na anterior. `app/ponto/janelas.py:66`, `CLAUDE.md:263-269`
- Quando houver dinheiro envolvido, confrontar o gravado com `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False)`. `app/ponto/services/fechamento.py:654-679`
- Motor v2, gravado de exportada e alteração de dados de escala ou vínculo exigem `!`. Os tetos abaixo são propostas de entrada. `CLAUDE.md:193-196,277-282`

As medidas citadas são históricas, provenientes do BACKLOG, RELATO e RELATO-ARQUIVO. Medição atual em produção [nao medido]. A identificação independente do commit por Git ficou [nao verificado]. [nao verificado]

## 1. E4-7-D4-ABERTO-SEM-TURNO

**(0) Absorvida.** A linha permanece registrada, mas o complemento da E4-CALENDARIO-L1 distinguiu os rótulos de dia em andamento e turno aberto. Pouso em 03/11. `app/docs/BACKLOG.md:994,1025`, `app/docs/PROMPTS.md:1776`, `app/docs/RELATO-ARQUIVO.md:48021`

**(1) Já faz.** D4 pode responder aberto para um dia ainda em andamento, inclusive com pares fechados. O painel responde presença naquele instante. O teste cobre essa distinção. `app/ponto/status_dia.py:283-295`, `app/core/services/painel_op.py:285-310`, `app/ponto/tests/test_e4cal_l1_d4_natureza.py:154-172`

**(2) Medida.** Em 31/10, 171 casos no universo de 531 ativos, antes do complemento. Minutos e distribuição atual [nao medido]. `app/docs/RELATO-ARQUIVO.md:48143`

Sonda mínima: comparar `status_do_dia_lavrado`, `turno_aberto_de` e `dias_encerrados(motivos=True)` no mesmo instante. Separar andamento legítimo de turno sem saída com presença nula. Somar minutos pelo `realizado_do_dia`. `app/ponto/status_dia.py:201-219`, `app/ponto/turnos.py:757-776,2099-2149,2332-2356`

**(3) JA FAZ.** O rótulo existente responde a distinção autorizada. `app/ponto/status_dia.py:53-56,289-295`

**(4)** Eventual resíduo comprovado pertence à DIA-DA-BATIDA-JUIZ-UNICO ou à PIRAMIDE. `app/docs/BACKLOG.md:1943,2421`

**(5)** Zero voltas de construção. Uma confirmação de paridade em leitura. Nenhuma intervenção nos quatro itens protegidos. `CLAUDE.md:193-196,260-282`

## 2. COBPARC-PORTAO-PARCIAL-JUIZ-UNICO

**(0) Viva.** O item de rótulo fechou e o portão ganhou registro próprio. `app/docs/BACKLOG.md:1005-1007`, `app/docs/PROMPTS.md:1811`

**(1) Parcialmente atendida.** Existe o predicado `ausencia_parcial_cobra_o_resto`. Permanecem cinco portões compostos:

- `app/relatorios/furos.py:224`
- `app/inteligencia/calculadores.py:52,149`
- `app/escala/services/furos_diarios.py:45`
- `app/chamados/services/declaracao_texto.py:120`

O juiz `dia_sem_trabalho` considera também `cel.trabalha is False`. Essa condição precisa entrar na prova de equivalência dos leitores. `app/chamados/juizes.py:489-518`

**(2)** Em 20/12, a obra irmã COBPARC-FUROS-LEITOR-PARCIAL mediu 52 dias parciais nas competências 10–12, com zero omissões exigíveis. Divergência específica dos cinco portões e minutos [nao medido]. `app/docs/RELATO.md:3311`

Sonda: comparar `furos_por_dia`, `preenchimento_espelho`, `preenchimento_marcos`, `apurar_colab` e `_marcos_faltantes` com `dia_sem_trabalho` e as lâmpadas lavradas. Contar dias e colaboradores divergentes e respectivos minutos. `app/relatorios/furos.py:210-238`, `app/inteligencia/calculadores.py:11,115`, `app/escala/services/furos_diarios.py:18-57`, `app/chamados/services/declaracao_texto.py:87-144`

**(3)** Parcial sem período já possui saída ao DP. Em 20/12 foram 11 dias de oito colaboradores. `app/docs/RELATO.md:3311`

**(4) FATIA DE PIRAMIDE-DOS-JUIZES**, mediante prova de violação na P4. Coincide parcialmente com EMIS-LEITORES-RESTANTES e CENSO-V7. `app/docs/CORTES.md:970`, `app/docs/BACKLOG.md:1091`

**(5)** Teto proposto de duas voltas, medida e migração dos leitores comprovadamente divergentes. Arquivos dos cinco portões e `chamados/juizes.py`. Sem necessidade demonstrada de tocar motor ou dados protegidos. `CLAUDE.md:193-196,273-282`

## 3. COBPARC-FILA-MATERIALIZACAO

**(0) Viva.** Complemento candidato de PARCIAL-NA-PORTA. `app/docs/BACKLOG.md:1004,1009`, `app/docs/PROMPTS.md:1807`

**(1) Saldo presente.** `_coberto_por_ausencia` consulta o cadastro para determinar cobertura. A ausência pendente pode suspender cobrança, enquanto a aprovada tem efeito na folha. A migração para a lâmpada precisa preservar essa distinção. `app/chamados/services/materializacao.py:60-88`, `app/ponto/turnos.py:2604-2653`, `app/docs/LEIS.md:97`

**(2) [nao medido].** Comparar `_coberto_por_ausencia`, `parcial_so_lista`, ausência vencedora para cobrança e folha, e ata lavrada. Separar suspensão legítima por pendência de divergência após aprovação. Contar colaboradores, dias e minutos devidos por competência. `app/ponto/services/cartorio.py:428-459`, `app/ponto/services/fechamento.py:654-679`

**(3)** Já existe lista do admin, retenção `parcial_na_lista_do_admin` e veto no reconciliador. `app/chamados/services/disputa_emissao.py:1021-1047`, `app/chamados/services/pergunta_no_app.py:193-201`, `app/chamados/reconciliador.py:1069-1112`

**(4) FATIA DE PARCIAL-NA-PORTA.** Deve conferir o encaixe com K1 da ORDEM-CADASTRO-CELULA, que altera cobrança em competência paga. `app/docs/BACKLOG.md:1004,2232`, `app/docs/PROMPTS.md:4297`

**(5)** Duas voltas propostas, medida e unificação. Candidatos `materializacao.py`, `disputa_emissao.py`, `reconciliador.py`, `cartorio.py` e porta de nascimento em `chamados/models.py`. Motor e dados protegidos dispensáveis para esse escopo. `CLAUDE.md:193-196,273-282`

## 4. COBPARC-FILA-CENSO-V7

**(0) Viva, com absorção parcial.** COBPARC-FUROS-LEITOR-PARCIAL fechou em 20/12. `app/docs/BACKLOG.md:938,1010`, `app/docs/RELATO.md:3311`

**(1)** Restam quatro sítios com verificações próprias:

| Função | Situação |
|---|---|
| `_data_furo_da_grade` | Fallback de emissão para motivo sem data. `app/chamados/services/disputa_emissao.py:90,367-384` |
| `simular_trabalhou` | Julgamento da simulação do Resolver. `app/ponto/services/veredito_celula.py:412,547-557` |
| `dia_perfeito` | Avalia a perfeição do dia simulado. `app/ponto/services/simular_dia.py:12-24` |
| `bordas_do_realizado` | Contador diagnóstico de realizado. `app/ponto/services/bordas_realizado.py:54-91` |

A equivalência dessas perguntas com o portão de cobrança precisa ser demonstrada individualmente. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24,47-52`

**(2) [nao medido].** Sondar o fallback no universo de motivos sem data, `simular_trabalhou` em memória e `bordas_do_realizado` nas parciais com período. Comparar realizado do juiz, ata e DiaPago. `app/chamados/services/disputa_emissao.py:367-384`, `app/ponto/services/veredito_celula.py:388-412`, `app/ponto/services/bordas_realizado.py:54-91`

**(3)** Já existem relatório de bordas e porta humana Resolver. `app/ponto/management/commands/bordas_realizado.py:25`, `app/ponto/services/veredito_celula.py:547-557`

**(4)** O fallback pertence à família PORTAO/PIRAMIDE. A simulação deve entrar na avaliação da FOLGA-TRABALHADA-RESOLVE e do calendário. `app/docs/BACKLOG.md:1165,2421`, `app/colaboradores/services/calendario.py:207-210`

**(5)** Uma volta de medida. Uma volta adicional por pergunta comprovadamente divergente, dentro da dona correspondente. Os quatro módulos acima são os candidatos. O contador de bordas é somente leitura. `app/ponto/services/bordas_realizado.py:13,54-91`, `CLAUDE.md:273-282`

## 5. COBPARC-FILA-V8-PARCIAL-DEMISSAO

**(0) Viva.** A obrigação de medir após pouso permanece registrada. `app/docs/BACKLOG.md:1011`

**(1) Parcialmente atendida.** O leitor considera lâmpada dispensada como fato na borda do vínculo. Cartório usa essa decisão sobre a ata da lavra atual. Existe teste para ausência de dia inteiro que preserva o abono. A classe específica de parcial sem batida e sem marco dispensado permanece [nao verificado]. `app/escala/services/leitor_celula.py:35-36,49-74,527-572`, `app/ponto/services/cartorio.py:1631-1636`, `app/escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:83-96`

**(2)** Em 01/11, outra revisão encontrou três demissões em competência aberta com perda de abono de 660, 440 e 720 minutos. A medida exclusiva desta parcial [nao medido]. `app/docs/RELATO-ARQUIVO.md:55086`

Sonda: selecionar dia de demissão com parcial aprovada, período cadastrado e nenhuma batida apurável. Separar ata com dispensa e sem dispensa. Comparar `grade_da_celula`, `por_dia_da_grade`, DiaPago e fechamento devido. `app/escala/services/leitor_celula.py:494-585`, `app/ponto/services/dia_pago.py:386-423`, `app/ponto/services/fechamento.py:654-679`

**(3)** Diferença em exportada cabe na Pauta DP. Caso de cálculo cabe na bateria V3, conforme resultado da medida. `app/docs/LEIS.md:127,138,160-161`, `CLAUDE.md:270-272`

**(4)** Encaixe com ORDEM-CADASTRO-CELULA pela borda do vínculo e regeneração. O50-CELULA-APOS-DESLIGAMENTO já fechou em 23/12 com lista ao DP, referente às células posteriores ao desligamento. `app/docs/BACKLOG.md:2232,1525`

**(5)** Uma volta de medida. Eventual cura envolveria `escala/utils.py`, `cartorio.py`, `leitor_celula.py` e leitores financeiros identificados. Alterar regra de vínculo ou gravado exportado exige `!`. `CLAUDE.md:193-205`

## 6. COBPARC-FILA-V8-VOCABULARIO

**(0) Viva.** `app/docs/BACKLOG.md:1012`

**(1) Risco confirmado no código.** `TipoAusencia.codigo` aceita `justificativa`. A grade usa esse código como valor de `dispensada`. O cartório usa a mesma palavra como marcador da justificativa, e `_justificado_lavrado` interpreta o marcador. Uma colisão pode calar o furo restante. `app/ponto/models.py:582`, `app/escala/utils.py:1376-1382`, `app/ponto/services/cartorio.py:857`, `app/escala/services/leitor_celula.py:134-145`, `app/ponto/supra_juiz.py:453-454`

**(2)** Zero tipos com esse código em 01/11. Colaboradores, dias e minutos atuais [nao medido]. `app/docs/BACKLOG.md:1012`

Sonda: consultar catálogo, ausências aprovadas, atas com `dispensada='justificativa'` e justificativas efetivamente aprovadas. Confrontar `_justificado_lavrado` e `classificar_dia`. `app/escala/services/leitor_celula.py:134-145`, `app/ponto/supra_juiz.py:255,453-454`

**(3) CADASTRO.** Validar o código reservado na porta existente `gravar_tipo_ausencia`. `app/ponto/services/ausencia.py:2027-2056`, `app/docs/LEIS.md:64`, `CLAUDE.md:270-272`

**(4)** Se houver atas contaminadas, a migração delas entra na dona da cobertura/PIRAMIDE. `app/docs/LEIS.md:97`, `app/docs/BACKLOG.md:2421`

**(5)** Uma volta proposta para validação na porta e respectivo selo. Sem motor, gravado exportado ou dados de escala/vínculo nesse escopo. `app/ponto/services/ausencia.py:2027-2056`, `CLAUDE.md:193-196`

## 7. COBPARC-FILA-V8-PARCIAL-JUSTIF

**(0) Viva, parada.** A construção anterior ficou interrompida. `app/docs/BACKLOG.md:1013`

**(1) Divergência presente.** O ramo de ausência parcial impede alcançar o `elif` da justificativa aprovada. O supra-juiz pode devolver `FURO_SEM_COBRANCA`. O efeito financeiro inclui a justificativa nos dias justificados e acumula os minutos da ausência parcial. `app/escala/utils.py:1337,1356-1391`, `app/ponto/supra_juiz.py:448-454`, `app/ponto/services/efeito_ausencia.py:40-64`

**(2) [nao medido].** Selecionar todos os dias com cobertura parcial e justificativa aprovada coincidentes. Comparar a cobertura por marco na grade viva, ata, classificação real e fechamento em memória. Medir colaboradores, dias, minutos de abono e falta e efeito no DSR por competência. `app/escala/services/leitor_celula.py:494`, `app/ponto/services/fechamento.py:654-679`

**(3) FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO.** O corte separou a justificativa da obra COBPARC até existir pagamento do período. A lei posterior manda completar até o previsto. `app/docs/CORTES.md:608,614,693`, `app/docs/BACKLOG.md:2570`

**(4)** Depende do juiz autorizado `marcos_cobertos_por_justificativa`, cuja implementação efetiva na cópia ficou [nao verificado]. Deve ainda conferir o efeito da K1 sobre cobrança e incorporar o caso na V3-BATERIA. `app/docs/CORTES.md:598`, `app/docs/BACKLOG.md:2232,1779`, `app/docs/RELATO.md:10074`

**(5)** Uma volta de medida, seguida de uma volta proposta na dona. Arquivos candidatos `escala/utils.py`, `cartorio.py`, `leitor_celula.py`, `supra_juiz.py`, `efeito_ausencia.py` e `turnos.py`. A alternativa autorizada em 28/10 usa a porta do efeito de ausência. Alteração do motor exigiria `!` específico. `app/docs/CORTES.md:614`, `CLAUDE.md:193-196`

## 8. COBPARC-FILA-H10-PARCIAIS-09

**(0) Absorvida.** BACKFILL-UNICO recebeu expressamente esta linha em 02/11 e teve sua condição viva confirmada em 11/12. `app/docs/BACKLOG.md:1110`

**(1) Já preserva o horizonte.** A competência 09 fica na regra 1 e a versão 4 começa em 10. O fato novo tem caminho próprio. `app/ponto/services/cartorio.py:162-165,252-270,288-307,387-459`, `app/docs/LEIS.md:147`

**(2) Medida.** Em 02/11, 38 dias de 26 colaboradores, todos sem período. O ensaio com horizonte 09 produzia +15 `batida_ausente`, +56 perguntas e +12 disputas, estas sem competência discriminada. Minutos [nao medido]. `app/docs/RELATO-ARQUIVO.md:55114`, `app/docs/BACKLOG.md:1014`

Sonda: confrontar versão da ata, ausência parcial, fato novo, `julgar_celula(apply_=False)` e fechamento devido em memória. Separar motivo de cadastro, correção de fato e mudança exclusiva de regra. `app/ponto/services/cartorio.py:387-459,2423`, `app/ponto/services/fechamento.py:654-679`

**(3) FATIA DE BACKFILL-UNICO.** A lei já prevê uma lista com dono. `app/docs/BACKLOG.md:1110`, `app/docs/PROMPTS.md:1817`

**(4)** Depende dos limites de entrega da O121 e da cobrança da ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:1414,2232`

**(5)** Zero voltas independentes. O futuro backfill pode envolver `cartorio.py`, `fechamento.py`, REGEN e aviso ao DP. Gravado da 09 exige `!`. `app/docs/LEIS.md:147,161`, `CLAUDE.md:193-196`

## 9. COBPARC-FILA-H10-COL926

**(0) Absorvida.** Destino expresso em BACKFILL-UNICO. `app/docs/BACKLOG.md:1110`

**(1)** A fotografia de setembro permanece protegida pelo horizonte. A Pauta DP foi destinada à fila própria. Sua efetiva publicação [nao verificado]. `app/ponto/services/cartorio.py:162-165`, `app/docs/PROMPTS.md:1785,1809`

**(2) Medida.** Em 01/11, 15:17, na sombra, um colaborador e um dia da comp. 09, 03/09. Realizado 480 → 420 min, delta −60 min, intra +1h somente na rodada com bump. O juiz real atribuiu dono BATIDA. `app/docs/RELATO-ARQUIVO.md:55043-55044`

 Sonda: repetir `InsumosDoDono.dono` na classe BATIDA, com o caso de origem como controle, e comparar gravado, devido e Pauta existente. `app/ponto/management/commands/e6_oraculo.py:195-213`, `app/ponto/services/fechamento.py:654-679`

**(3) LISTA AO DP.** Existe `_pauta_da_competencia` para comunicação da diferença. `app/chamados/services/passivo_validado.py:168-219`, `app/docs/PROMPTS.md:1785`

**(4)** Mesma dona e dependências da H10-PARCIAIS-09. `app/docs/BACKLOG.md:1110,1414,2232`

**(5)** Zero voltas independentes. Conferir a lista existente. Qualquer retificação do gravado de setembro exige `!`. `app/docs/LEIS.md:161`, `CLAUDE.md:193-196`

## 10. PAREADOR-JANELA-ORFA

**(0) Absorvida na fonte.** A linha ainda aparece em fila. DIA-DA-BATIDA-JUIZ-UNICO tratou a instabilidade do dia da batida em função da janela. `app/docs/BACKLOG.md:1027`, `app/docs/RELATO.md:16155,16162,4262`

**(1) Já faz.** `turnos_do_colab` usa `_carregar_dias_das_batidas`, que julga o histórico antes de recortar a janela. `CargaDaJanela` usa o mesmo carregador. Existe teste de estabilidade para saídas órfãs e par de 24h10. `app/ponto/turnos.py:1864-1884,3154-3247,3367-3403`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:51-77`

**(2) Medida da causa estrutural.** Em 26/11, comp. 11, 161 PKs de 27.775 em 87 colaboradores mudavam de dia, todos com deslocamento −1 na borda. Divergência específica do D4 e minutos [nao medido]. `app/docs/RELATO.md:16162`

Sonda: comparar `status_do_dia_lavrado` e `status_dos_dias_lavrados` com `CargaDaJanela`, congelando o instante. Conferir status, rótulo, fonte, motivos e minutos de `realizado_do_dia` de ambas as respostas. `app/ponto/status_dia.py:201-245,283-300`, `app/ponto/turnos.py:757-776,3367-3403`

**(3) JA FAZ.** Cabe confirmar paridade e dar baixa. `app/docs/LEIS.md:60,124`, `CLAUDE.md:260-272`

**(4)** Eventual divergência residual pertence à DIA ou à PIRAMIDE, conforme a pergunta responsável. `app/docs/BACKLOG.md:1943,2421`

**(5)** Zero voltas construtoras. Uma confirmação de leitura. `CLAUDE.md:273-282`

## 11. LENVIVOS-A6-ALARME

**(0) Viva.** O retratador pousou em 31/10. O A6 ficou expressamente como saldo. `app/docs/BACKLOG.md:1053-1054`, `app/docs/RELATO-ARQUIVO.md:54865-54870`

**(1) Ainda diverge.** O comando alimenta `classificar_dia` com `len(vivos)` e o alarme consome `COBRANCA_SEM_FURO`. O cartório usa `len(_protestam)`, e o retratador lê `_lavra_da_cobranca` via `pode_executar_csf`. Existe teste que demonstra a divergência entre classificação do comando e lavra. `app/ponto/management/commands/supra_juiz.py:193-227,243-254`, `app/ponto/services/cartorio.py:1739-1740,1765-1767`, `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:106-111`

**(2) Medida.** Em 31/10, emp2 tinha dois dias-colaborador acusados e emp3 um. A sombra registrou três dias com mudança de decisão e zero chamados movidos. Colaboradores distintos, competência e minutos [nao medido]. `app/docs/BACKLOG.md:1054`, `app/docs/RELATO-ARQUIVO.md:54868`

Sonda mínima:

- `supra_juiz --empresa <id> --ini <inicio> --fim <fim> --dump`, em modo seco.
- Confrontar os acusados com `_lavra_da_cobranca`, `codigo_da_cobranca_indevida` e impedimentos do juiz.
- Contar falsos alarmes e omissões em ambos os sentidos, colaboradores, dias e minutos lavrados.

O modo seco e seus parâmetros estão em `app/ponto/management/commands/supra_juiz.py:8-21,52-65,193-234`, e a autoridade da lavra em `app/ponto/supra_juiz.py:633-694`.

**(3)** Cabe no próprio alarme A6. Os crons da competência anterior e corrente já existem. `app/config/crons.py:651,655`

**(4) FATIA DE PIRAMIDE-DOS-JUIZES.** Conferir a cobrança após K1, preservando a lavra como autoridade. `app/docs/LEIS.md:97`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61-66`, `app/docs/PROMPTS.md:4297`

**(5)** Uma volta de medida e uma de leitor, dentro da dona se confirmada a violação. Arquivos candidatos `ponto/management/commands/supra_juiz.py` e seus testes. O escopo é diagnóstico existente. `CLAUDE.md:263-282`

## 12. EMIS-LEITORES-RESTANTES

**(0) Viva.** A precondição de pouso da COBERTURA-PARCIAL-UM-JUIZ foi satisfeita. `app/docs/BACKLOG.md:931,1091`, `app/docs/PROMPTS.md:1766`

**(1) Há três situações distintas.**

- `etiquetas_pela_celula` ainda exige `trabalha is True` na véspera de turno noturno. Pode recusar limbo. `app/ponto/services/flip_auto.py:218-227`
- A auditoria C5 procura contradição positiva entre folga cadastrada e célula de trabalho. GRADE-FOLGA-C5 já foi fechada em 11/12. `app/chamados/management/commands/auditar_invariantes_chamados.py:1543-1584`, `app/docs/BACKLOG.md:1133`
- `_marcos_faltantes` já trata a parcial pelo predicado compartilhado, mas conserva o portão composto do item 2. `app/chamados/services/declaracao_texto.py:110-133`

**

[truncado em 20000 de 25967 caracteres]

## 23/12 15:07 · sessao 38e0a21fd8a6 · - · - · origem=Ronald (tmux)

### COBPARC-PORTAO-PARCIAL-JUIZ-UNICO

0. Viva como saldo técnico. O item anterior de rótulo fechou, mas o portão ganhou registro próprio. `app/docs/BACKLOG.md:1005-1007`, `app/docs/PROMPTS.md:1811`.
1. O código já utiliza `ausencia_parcial_cobra_o_resto` como predicado compartilhado. Restam cinco portões compostos. `app/relatorios/furos.py:224`, `app/inteligencia/calculadores.py:52,149`, `app/escala/services/furos_diarios.py:45`, `app/chamados/services/declaracao_texto.py:120`. O juiz `dia_sem_trabalho` também considera `cel.trabalha is False`, uma condição ausente desses portões. `app/chamados/juizes.py:489-518`.
2. A sonda deve comparar `furos_por_dia`, `preenchimento_espelho`, `preenchimento_marcos`, `apurar_colab` e `_marcos_faltantes` com o juiz real, usando a ata e o atributo `trabalha`, por competência inteira e anterior. Contar pessoas, dias divergentes e minutos lavrados e devidos. `app/relatorios/furos.py:210-238`, `app/inteligencia/calculadores.py:11,115`, `app/escala/services/furos_diarios.py:18-57`, `app/chamados/services/declaracao_texto.py:87-144`, `app/ponto/services/fechamento.py:654-680`. **[nao medido]** para esses cinco portões. Em 20/12, a obra irmã mediu 52 dias parciais, zero omissão exigível, e fechou. `app/docs/RELATO.md:3311`.
3. A parcial sem período já tem lista ao DP, com 11 dias de oito pessoas em 20/12. `app/docs/RELATO.md:3311`.
4. FATIA DE PIRAMIDE-DOS-JUIZES se comprovada violação de composição na P4. Também coincide em parte com EMIS-LEITORES-RESTANTES e CENSO-V7. `app/docs/CORTES.md:928,970`, `app/docs/BACKLOG.md:1091`.
5. Teto proposto de uma volta de medida e uma de leitores, condicionada à prova. Arquivos dos cinco portões e `chamados/juizes.py`. Motor e gravado dispensáveis para a unificação. `CLAUDE.md:193-195,273-278`.

### COBPARC-FILA-MATERIALIZACAO

0. Viva, candidata ao complemento de PARCIAL-NA-PORTA. `app/docs/BACKLOG.md:1004,1009`, `app/docs/PROMPTS.md:1807`.
1. `_coberto_por_ausencia` ainda consulta cadastro, usando os juízes de ausência vencedora, dia inteiro e período. `app/chamados/services/materializacao.py:60-88`, `app/ponto/turnos.py:2631-2653,2807-2814`. A distinção entre ausência pendente que suspende cobrança e ausência aprovada que altera a folha é uma lei expressa. `app/ponto/turnos.py:2604-2613`. A L-061 exige leitura da lâmpada, portanto a composição deve preservar ambas as perguntas. `app/docs/LEIS.md:97`.
2. Comparar `_coberto_por_ausencia` com `parcial_so_lista`, ata lavrada e ausência vencedora para cobrança e folha. Separar a suspensão legítima por pendência dos casos de divergência aprovada após lavra, usando a mesma hora. Contar pessoas, dias, minutos e diferença de gravado/devido em leitura. `app/ponto/services/cartorio.py:428-459`, `app/ponto/services/fechamento.py:654-680`. **[nao medido]** para divergência específica.
3. Existe lista do admin, retenção identificada como `parcial_na_lista_do_admin`, e veto no reconciliador. `app/chamados/services/disputa_emissao.py:1021-1047`, `app/chamados/services/pergunta_no_app.py:193-201`, `app/chamados/reconciliador.py:1069-1112`. O veto de nascimento em `models.py:1227-1247` continua dedicado à régua.
4. FATIA DE PARCIAL-NA-PORTA, com dependência de ORDEM-CADASTRO-CELULA K1 caso altere cobrança de competência paga. `app/docs/BACKLOG.md:1004,2232`.
5. Proposta de uma volta de medida e uma de unificação. `materializacao.py`, `disputa_emissao.py`, `reconciliador.py`, `cartorio.py`, possivelmente `chamados/models.py`. Sem mexer diretamente no motor. Alteração do gravado exportado ou dado de vínculo exigiria `!`. `CLAUDE.md:193-195,273-278`.

### COBPARC-FILA-CENSO-V7

0. Viva como saldo parcialmente absorvido. A COBPARC-FUROS-LEITOR-PARCIAL fechou em 20/12. `app/docs/BACKLOG.md:938,1010`, `app/docs/RELATO.md:3311`.
1. Ainda há verificações estritas de `tipo_dia == trabalho` em `_data_furo_da_grade`, `simular_trabalhou`, `dia_perfeito` e `bordas_do_realizado`. `app/chamados/services/disputa_emissao.py:90`, `app/ponto/services/veredito_celula.py:412`, `app/ponto/services/simular_dia.py:13`, `app/ponto/services/bordas_realizado.py:74`. O primeiro é fallback de pergunta sem data, cuja emissão desiste caso ele não responda. `app/chamados/services/disputa_emissao.py:367-384`. Os demais respondem julgamento de simulação e diagnóstico de realizado, perguntas distintas.
2. Sonda com a função real de fallback, simulação em memória e `bordas_do_realizado`, nos dias de parcial com período. Contar pessoas/dias afetados e comparar realizado do juiz com minutos lavrados e do DiaPago. `app/ponto/services/simular_dia.py:5-24`, `app/ponto/services/bordas_realizado.py:54-91`. **[nao medido]**. O próprio registro da obra fechada aponta `_data_furo_da_grade` sem caso medido. `app/docs/BACKLOG.md:938`.
3. O comando de bordas já é saída diagnóstica somente leitura. `app/ponto/management/commands/bordas_realizado.py:25`, `app/ponto/services/bordas_realizado.py:13`. O Resolver é porta humana existente. `app/ponto/services/veredito_celula.py:547-557`.
4. A simulação depende de FOLGA-TRABALHADA-RESOLVE, que toca o Resolver, e do calendário. `app/docs/BACKLOG.md:1165`, `app/colaboradores/services/calendario.py:207-210`. O fallback de emissão é da família PORTAO/PIRAMIDE. Lei falta caso se pretenda fazer o Resolver produzir trabalho na parcial sem eliminar a dispensa. As candidatas L-061, L-089, COBERTURA-PARCIAL-PERIODO e FOLGA não especificam esse ato. `app/docs/LEIS.md:97,123`, `app/docs/CORTES.md:597`, `app/docs/BACKLOG.md:1165`.
5. Proposta de uma volta de censo por função e uma volta por pergunta comprovadamente divergente, dentro da obra dona. Os quatro arquivos acima. `bordas_do_realizado` apenas conta, sem escrever dinheiro. Alterar motor, gravado exportado ou vínculo é `!`. `app/ponto/services/bordas_realizado.py:54-91`, `CLAUDE.md:193-195`.

### COBPARC-FILA-V8-PARCIAL-DEMISSAO

0. Viva como obrigação de medir efeito após pouso. `app/docs/BACKLOG.md:1011`.
1. O vínculo atualmente considera lâmpada dispensada como fato na borda. `app/escala/services/leitor_celula.py:35-36,49-74`. Cartório aplica o juiz sobre a ata da lavra atual. `app/ponto/services/cartorio.py:1631-1636`. A parcial com marco dispensado pode aparecer como ausência, e o caso sem marco dispensado ou realizado fica sujeito à regra de fora de vínculo. `app/escala/services/leitor_celula.py:527-572`. Há teste da ausência de dia inteiro, cuja expectativa preserva o abono, atualmente não prova a classe parcial. `app/escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:83-96`.
2. Sonda nos dias de demissão com ausência parcial aprovada, período cadastrado e nenhuma batida apurável. Separar atas com dispensa e sem dispensa; chamar `grade_da_celula`, `por_dia_da_grade`, `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False)` e comparar DiaPago/TXT gravado por competência. `app/escala/services/leitor_celula.py:494-585`, `app/ponto/services/dia_pago.py:386-423`, `app/ponto/services/fechamento.py:654-680`. **[nao medido]** para parcial específica. Em 01/11 foram medidos três casos de perda de abono de demissão em outra revisão, 660, 440 e 720 minutos, em aberta. `app/docs/RELATO-ARQUIVO.md:55086`. O teste documenta a classe de atestado integral e a restauração do comportamento anterior. `app/escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:1-18`.
3. Para divergência exportada, Pauta DP com gravado e devido. `app/docs/LEIS.md:127,160-161`.
4. Depende de preservar a decisão da célula e a borda do vínculo. ORDEM-CADASTRO-CELULA é dona das operações de cadastro e regeneração. `app/docs/LEIS.md:71,97`, `app/docs/BACKLOG.md:2232`. Caso a medida encontre disputa entre cobertura parcial sem fato lavrado e exclusão por demissão, falta lei específica sobre essa borda, candidatas L-020, L-061, L-089 e corte de cobertura parcial. `app/docs/LEIS.md:71,97,123`, `app/docs/CORTES.md:597`.
5. Proposta de uma volta de sonda, caso na V3-BATERIA se confirmado e abaixo do limiar. Qualquer nova regra de vínculo exige `!`; se houver ajuste de código, os sítios seriam `escala/utils.py`, `cartorio.py`, `leitor_celula.py` e leitores do dinheiro identificados pela medida. `CLAUDE.md:193-205,261-279`.

| Obra | Viva | Saída sugerida | Medida | Próximo passo |
|---|---|---|---|---|
| PORTAO | Sim | FATIA DE PIRAMIDE-DOS-JUIZES | [nao medido] | Provar diferença dos cinco leitores, CORTES:970 |
| MATERIALIZACAO | Sim | FATIA DE PARCIAL-NA-PORTA | [nao medido] | Comparar decisões de cobrança/folha/ata, BACKLOG:1004 |
| CENSO-V7 | Sim | FATIA DE FOLGA-TRABALHADA-RESOLVE e P4 | [nao medido] | Medir perguntas distintas; BACKLOG:938,1165 |
| PARCIAL-DEMISSAO | Sim | JA FAZ para ramo com dispensa; saldo de sonda | [nao medido] | Medir partial com e sem dispensa; leitor_celula.py:67-71 |

Nenhuma dessas quatro entradas contém prova atual de dinheiro errado exportado. [nao verificado]

## 23/12 15:07 · sessao 716c81315dcc · - · - · origem=Ronald (tmux)

### COBPARC-FILA-V8-VOCABULARIO

- **(0) Viva.** Registrada em `app/docs/BACKLOG.md:1012`.
- **(1) Risco presente.** O cadastro aceita o código `justificativa`, que coincide com o marcador utilizado pelo cartório. Uma ausência parcial poderia fazer o leitor identificar uma justificativa inexistente e calar o furo restante. `app/ponto/models.py:582`, `app/ponto/views_tipos_ausencia.py:87`, `app/escala/utils.py:1376`, `app/ponto/services/cartorio.py:857`, `app/escala/services/leitor_celula.py:134`, `app/ponto/supra_juiz.py:453`.
- **(2)** Em 01/11 havia zero tipos com esse código. Colabs, dias e minutos atuais [nao medido]. Sonda por catálogo, ausências aprovadas, atas com esse marcador e justificativas efetivamente aprovadas. Comparar `_justificado_lavrado` e `classificar_dia`, agrupando por competência. `app/docs/BACKLOG.md:1012`, `app/ponto/janelas.py:72`.
- **(3) CADASTRO.** Validação do código reservado em `gravar_tipo_ausencia`, conforme ENTRADA item 3 e L-006. `app/ponto/services/ausencia.py:2027`, `CLAUDE.md:270`, `app/docs/LEIS.md:64`.
- **(4)** Se aparecer acervo contaminado por esse código, a correção da ata precisa acompanhar a dona da cobertura, pela L-061 e pela PIRAMIDE. `app/docs/LEIS.md:97`, `app/docs/BACKLOG.md:2421`.
- **(5)** Uma volta proposta na porta existente e seu teste. Sem intervenção no motor, gravado exportado, dado de escala ou vínculo. `app/ponto/services/ausencia.py:2027`, `CLAUDE.md:193`.

### COBPARC-FILA-V8-PARCIAL-JUSTIF

- **(0) Viva, parada.** `app/docs/BACKLOG.md:1013`.
- **(1) Ainda diverge.** O ramo de ausência parcial impede que o `elif` da justificativa aprovada marque o dia. O supra-juiz continua podendo devolver `FURO_SEM_COBRANCA`. O efeito financeiro simultaneamente inclui a justificativa em dias justificados e soma minutos da ausência parcial. `app/escala/utils.py:1337`, `app/escala/utils.py:1386`, `app/ponto/supra_juiz.py:448`, `app/ponto/services/efeito_ausencia.py:40`.
- **(2)** [nao medido]. Sonda por cobertura parcial e justificativa aprovada coincidentes. Comparar grade viva, ata, resultado de `classificar_dia` e fechamento devido em memória. Contar dias, colabs, diferença em minutos, abono, falta e DSR por competência. `app/escala/services/leitor_celula.py:494`, `app/ponto/services/fechamento.py:654`.
- **(3) FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO.** O corte exige que justificativa cubra o marco e que o pagamento do período acompanhe a cobertura. Retorno de cobrança por mudança de regra segue lista administrativa. `app/docs/CORTES.md:597`, `app/docs/CORTES.md:608`, `app/docs/CORTES.md:693`, `app/docs/BACKLOG.md:2570`.
- **(4)** Depende também da cobrança em ORDEM-CADASTRO-CELULA. O juiz `marcos_cobertos_por_justificativa` foi autorizado, sua implementação no hash [nao verificado]. `app/docs/BACKLOG.md:2232`, `app/docs/CORTES.md:598`, `app/docs/PROMPTS.md:4297`.
- **(5)** Uma volta proposta dentro da dona, após medir. Arquivos candidatos são `escala/utils.py`, `ponto/services/cartorio.py`, `escala/services/leitor_celula.py`, `ponto/supra_juiz.py`, `ponto/services/efeito_ausencia.py`, `ponto/turnos.py` e respectivos testes. A intervenção no motor ou gravado exportado exige `!`. `app/docs/CORTES.md:614`, `CLAUDE.md:193`.

### COBPARC-FILA-H10-PARCIAIS-09

- **(0) Absorvida** em BACKFILL-UNICO. `app/docs/BACKLOG.md:1110`.
- **(1) Já preserva o horizonte.** Competência 09 segue regra 1. A versão 4 começa na 10. Regra nova sem fato novo preserva a fotografia e encaminha a cobrança parcial à lista. `app/ponto/services/cartorio.py:162`, `app/ponto/services/cartorio.py:288`, `app/ponto/services/cartorio.py:429`, `app/docs/LEIS.md:147`.
- **(2)** Medida de 02/11 01:34, 38 parciais registradas, +15 `batida_ausente`, +56 perguntas na 09 e +12 disputas sem competência discriminada no cenário de horizonte 09. FM09 intacto. Colabs distintos, dias e minutos [nao medido]. Sonda `julgar_celula(apply_=False)` e fechamento em memória com `calcular_devido=True`, confrontando fotografia e fato novo. `app/ponto/services/cartorio.py:252`, `app/ponto/services/cartorio.py:2423`, `app/ponto/services/fechamento.py:654`.
- **(3)** FATIA DE BACKFILL-UNICO, pela lista existente. `app/docs/BACKLOG.md:1110`.
- **(4)** Depende das portas de entrega e cobrança modificadas por O121 e ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:1414`, `app/docs/BACKLOG.md:2232`.
- **(5)** Zero voltas próprias agora. Futuro backfill por `cartorio.py`, `fechamento.py`, porta REGEN e aviso ao DP, conforme desenho da dona. Alterar gravado da 09 exige `!`. `app/docs/LEIS.md:161`, `CLAUDE.md:193`.

Lei falta exclusivamente para o aviso da divergência histórica sem fato novo no BACKFILL, pergunta expressa na dona. L-124 determina alcance, L-113/L-092 determinam os avisos de mudança efetiva da exportada e L-099 determina o dono. `app/docs/BACKLOG.md:1110`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:124`.

### COBPARC-FILA-H10-COL926

- **(0) Absorvida** em BACKFILL-UNICO. `app/docs/BACKLOG.md:1110`.
- **(1)** A fotografia de setembro permanece protegida pela regra 1 e pela guarda do gravado. `app/ponto/services/cartorio.py:162`, `app/docs/LEIS.md:161`.
- **(2)** Medição de 01/11 15:17, 1 colab, 1 dia, 03/09, realizado 480→420 (-60 min), intra +1h somente na rodada com bump, dono BATIDA. `app/docs/RELATO-ARQUIVO.md:55043`. Sonda relê `InsumosDoDono.dono`, aplicado à classe abrangente, e compara gravado e devido em memória. `app/ponto/management/commands/e6_oraculo.py:195`, `app/ponto/services/fechamento.py:654`.
- **(3) LISTA AO DP**, dentro de BACKFILL-UNICO. A Pauta existente recebe os dois valores. Entrega efetiva [nao verificado]. `app/chamados/services/passivo_validado.py:168`, `app/docs/PROMPTS.md:1785`, `app/docs/PROMPTS.md:1809`.
- **(4)** Depende da mesma dona e das portas O121 e ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:1110`, `app/docs/BACKLOG.md:1414`, `app/docs/BACKLOG.md:2232`.
- **(5)** Zero voltas próprias. Uma retificação do gravado 09 exigiria `!`. `CLAUDE.md:193`, `app/docs/LEIS.md:161`.

| Obra | Viva | Saída | Medida | Próximo passo |
|---|---|---|---|---|
| V8-VOCABULARIO | Sim | CADASTRO | 0 tipos em 01/11, resto [nao medido] | Validar código na porta (`BACKLOG:1012`) |
| V8-PARCIAL-JUSTIF | Sim | FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO | [nao medido] | Sonda da coincidência de cobertura (`BACKLOG:2570`) |
| H10-PARCIAIS-09 | Não | FATIA DE BACKFILL-UNICO | 38 parciais em 02/11 | Preservar horizonte e medir na dona (`BACKLOG:1110`) |
| H10-COL926 | Não | LISTA AO DP | -60 min, 1 dia, 1 colab, BATIDA 01/11 | Conferir pago/devido e Pauta na dona (`RELATO-ARQUIVO:55043`, `BACKLOG:1110`) |

As duas H10 compartilham a mesma pergunta de alcance da regra e fato novo. O caso col926 já tem dono BATIDA e saída nominal. `app/docs/BACKLOG.md:1110`, `app/docs/RELATO-ARQUIVO.md:55043`.

## 23/12 15:07 · sessao 2603a744d370 · - · - · origem=Ronald (tmux)

### E4-7-D4-ABERTO-SEM-TURNO

0. **Registrada nominalmente, absorvida pelo desenho da E4-CALENDARIO-L1.** O complemento de 01/11 distinguiu os rótulos de andamento e turno aberto. Pouso em 03/11, 01:50. `app/docs/BACKLOG.md:994,1025`; `app/docs/PROMPTS.md:1776`; `app/docs/RELATO-ARQUIVO.md:48021`.
1. **Já faz certo para a classe prevista pela lei.** D4 responde o status do dia, enquanto o painel responde presença naquele instante. Um dia em andamento com pares fechados é `aberto`, com rótulo próprio. O painel consulta D4 somente após o encerramento do dia. `app/core/juizes.py:207,219`; `app/ponto/status_dia.py:53-56,283-295`; `app/core/services/painel_op.py:285-310`. Os testes cobrem turno aberto e par fechado antes do fim previsto. `app/ponto/tests/test_e4cal_l1_d4_natureza.py:154-172`.
2. Em 31/10, às 10h, eram 171 dos 325 classificados como encerrados, no universo de 531 ativos. A contagem antecede o complemento. Minutos e distribuição atual [nao medido]. `app/docs/RELATO-ARQUIVO.md:48143`. Sonda mínima por competência da empresa, no mesmo instante, chamando `status_do_dia_lavrado`, `turno_aberto_de` e `dias_encerrados(motivos=True)`. Estratificar pelo motivo e pelo rótulo real. Medir colabs distintos, dias e minutos com `realizado_do_dia`, separando andamento legítimo de eventual turno sem saída com presença nula. `app/ponto/status_dia.py:201-219,283-295`; `app/ponto/turnos.py:757-776,2099-2149,2332-2356`; `app/folha/export.py:47`.
3. **JA FAZ**, com ressonda antes da baixa. Eventual divergência residual entre os pareamentos de presença e histórico pode exigir cura estrutural. `app/ponto/turnos.py:2245-2328,3154-3247`; `app/docs/LEIS.md:124`.
4. Caso residual pertence à autoridade do turno da DIA ou ao lote de violações comprovadas da PIRAMIDE. `app/docs/BACKLOG.md:1943,2421`; `app/docs/CORTES.md:970`. A classe corrigida dispensa construção nova. `CLAUDE.md:273-280`.
5. Zero volta construtora. Sonda apenas de leitura. Se aparecer resíduo, situar na dona e propor apetite próprio, sem escrita de motor, competência exportada, escala ou vínculo. `CLAUDE.md:193-196,263-282`.

### PAREADOR-JANELA-ORFA

0. **Fila nominal, causa absorvida pela DIA-DA-BATIDA-JUIZ-UNICO.** A obra posterior tratou expressamente a instabilidade do dia da batida em função da janela, incluindo saída órfã. `app/docs/BACKLOG.md:1027`; `app/docs/RELATO.md:16155,16162,16169,4262`.
1. O caminho atual de `turnos_do_colab` julga o histórico apurável antes de recortar a resposta pela janela. `CargaDaJanela` chama o mesmo carregador, com corte temporal comum. `app/ponto/turnos.py:1864-1884,3154-3247,3367-3403`. Há teste da série de saídas órfãs e do par de 24h10 sem marcos. `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:51-77`. A paridade de D4 em toda a frota atual permanece [nao verificado].
2. Em 26/11, a medida da DIA na comp 11 encontrou 161 PKs de 27.775, 87 colabs, cuja atribuição de dia mudava entre janela mensal e estreita. Todos tinham deslocamento −1 na borda da competência. `app/docs/RELATO.md:16162`. Essa é medida do juiz do dia da batida. A contagem específica de divergências D4/minutos é [nao medido]. Sonda mínima: `status_do_dia_lavrado(c,d,agora=t)` versus `status_dos_dias_lavrados(pares,agora=t,carga=CargaDaJanela(...))` por competência da empresa, comparando status, rótulo, fonte, motivos e assinaturas de turnos. Medir minutos com `realizado_do_dia` alimentado pelos turnos de cada forma, preservando `None` como ausência de turno. `app/ponto/status_dia.py:201-245,283-300`; `app/ponto/turnos.py:757-776,3367-3403`; `app/folha/export.py:47`.
3. **JA FAZ**, com baixa após ressonda. Lei aplicável L-002 e L-099. Caso residual comprovado vai à dona e à bateria. `app/docs/LEIS.md:60,124`; `CLAUDE.md:270-280`.
4. A DIA já incorporou a correção da fonte. Eventual violação ainda existente entra como fatia dela ou da PIRAMIDE, conforme a pergunta comprovadamente divergente. `app/docs/RELATO.md:16162,4262`; `app/docs/BACKLOG.md:1943,2421`; `app/docs/CORTES.md:970`.
5. Zero volta construtora proposta, apenas confirmação de paridade. Qualquer alteração futura dependerá do resultado dessa medição. Alterar gravado exportado, motor ou dado de escala/vínculo exige `!`. `CLAUDE.md:193-196,263-282`.

| Obra | Viva | Saída | Medida | Próximo passo |
|---|---|---|---|---|
| E4-7-D4-ABERTO-SEM-TURNO | Não, classe absorvida | JA FAZ | 171, 31/10; minutos [nao medido] (`app/docs/RELATO-ARQUIVO.md:48143`) | Resson​dar por motivo e rótulo, fechar entrada (`app/ponto/status_dia.py:283-295`) |
| PAREADOR-JANELA-ORFA | Não, causa absorvida | JA FAZ | DIA: 87 colabs, 161 PKs, 26/11; D4/minutos [nao medido] (`app/docs/RELATO.md:16162`) | Confirmar paridade D4 pela carga histórica, fechar entrada (`app/ponto/turnos.py:3154-3247`) |

Nenhum arquivo alterado.

## 23/12 15:03 · sessao ce86e361443a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e fechar o contrato de instrumento antes de construir | onde: .claude/skills/fila-e-dossie/SKILL.md:36

## 1. Conferência contra os cortes e leis

**O aval é compatível com a construção do registro redesenhado, dentro do escopo escolhido por Ronald.** `x_1_aval.txt:1`, `x_2_pergunta.txt:1`.

- **Moratória:** a autorização antiga era expressamente limitada: “excecao a moratoria de ferramenta so para esta fatia” (`app/docs/CORTES.md:821`). Sua extensão alcançava a fatia b por ser “a segunda parte do mesmo registro” (`app/docs/CORTES.md:1350`).
- **Encerramento confirmado:** “23/12 11:54 fatia a (registro unico de tentativas) ENCERRADA sem pouso [...] fatia b nao abre” (`app/docs/BACKLOG.md:3018`). Os três laudos somaram 22 bloqueios (`app/docs/RELATO.md:1596-1598`).
- **Autorização atual:** Ronald respondeu diretamente ao PAREI escolhendo a alternativa de redesenhar e incorporando seu teto, casos e pronto. Interpreto essa resposta como autorização específica posterior ao encerramento, suficiente para este redesenho. `x_1_aval.txt:1`, `x_2_pergunta.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:35-39`.
- A autorização atual altera o antigo pronto de registrar todos os jobs, medir suas causas e migrar um leitor. Altera também a necessidade da fatia b. `app/docs/CORTES.md:821`, `app/docs/CORTES.md:1351-1353`, `x_3_redesenho.md:226-244`.
- A extinção geral da moratória de ferramenta permanece [nao verificado]. Sua condição original consta em `app/docs/PROMPTS.md:3870`, item (2).

**O CONTRATO-DE-INSTRUMENTO continua obrigatório.** O trecho decisivo é:

> instrumento, hook, wrapper, cron ou regra de pista novos so depois de CONTRATO de 5 linhas no RELATO (quem chama, quem espera, falha/limite, medida, quem desliga), mandado UMA vez ao Codex.

`.claude/skills/fila-e-dossie/SKILL.md:36`.

O desenho fornece matéria para esse contrato em `x_3_redesenho.md:180-196,232-235,264`. A identidade do chamador durante a semana, a responsabilidade pela espera e quem desliga ainda precisam ser fechadas. O registro desse contrato no RELATO é [nao verificado].

O pronto de uma semana é compatível com a exigência de “PRIMEIRO EFEITO REAL medido em producao”. `.claude/skills/raias-e-pouso/SKILL.md:68-73`.

## 2. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **1. Já faz ou é produção?** | Em parte. O systemd supervisiona, mas perde a unidade verde e não fornece registro durável da tentativa. `CLAUDE.md:259-261`, `x_3_redesenho.md:62-74`. | [nao verificado]
| **2. Quanto afeta?** | Instrumento da esteira. Dos 60 bloqueios, 27 desaparecem pelo desenho, 17 ficam e 16 saem por escopo. Benefício futuro depende do orquestrador. Colabs, dias e minutos por competência [nao verificado]. `CLAUDE.md:262-268`, `x_3_redesenho.md:9-11`. |
| **3. Cabe em saída existente?** | A supervisão cabe no systemd existente. A persistência da identidade e do término permanece descoberta. `CLAUDE.md:269-271`, `x_3_redesenho.md:62-74`. |
| **4. Depende de juiz em obra?** | Não pelo escopo escrito. As portas permanecem intactas e a política dos juízes permanece onde está. `CLAUDE.md:272-275`, `x_3_redesenho.md:180,245`. |
| **5. Apetite?** | Sim. Duas voltas, 200 linhas de código e 250 de teste. `CLAUDE.md:276-281`, `x_3_redesenho.md:232`. | [nao verificado]

## 3. Pétrea, mão única e responsáveis

O arquivo novo em `bin/` fica fora da lista pétrea fechada, desde que seja realmente um arquivo independente. O trecho decisivo é:

```python
if p in FECHADA: return True
return p.startswith("bin/tests/") and any(_NOME_RE.search(t) for t in ler(p))
```

`bin/codex_pergunta.sh:348-350`.

Um selo novo que nomeie exclusivamente esse supervisor também fica fora da pétrea. O reconhecimento considera nomes dos arquivos e módulos da lista no texto do selo. `bin/codex_pergunta.sh:345-350`.

**A classificação esperada é mão dupla por caminho**, ressalvados os nomes definitivos dos arquivos e a leitura do diff. `bin/mao_unica.py:233-292`. O conteúdo definitivo é [nao verificado].

- **Construtor:** Codex, em cópia própria, incluindo código e teste. `CLAUDE.md:329-332`. [nao verificado]
- **Leitura final:** opus, pois há concorrência entre supervisor, unidade e gancho de fim. `CLAUDE.md:176-178`, `x_3_redesenho.md:186-189`.
- **Merge:** exige `APROVA-DIFF` mesmo para `bin/` comum. `.claude/skills/codex-e-agentes/SKILL.md:28-32`, `bin/disjuntor.py:2576,2600-2604`.

## 4. Casos, teto, encerramento e pronto

Os oito casos estão escritos literalmente na mesma linha.

| Nº | Caso vermelho | Fonte |
|---|---|---|
| 1 | `TERM` | `x_3_redesenho.md:233` |
| 2 | `systemctl stop` | `x_3_redesenho.md:233` |
| 3 | unidade que não existe | `x_3_redesenho.md:233` |
| 4 | ainda rodando | `x_3_redesenho.md:233` |
| 5 | pasta inexistente | `x_3_redesenho.md:233` |
| 6 | porta que devolve 75 | `x_3_redesenho.md:233` |
| 7 | quem espera morto por KILL | `x_3_redesenho.md:233` |
| 8 | tempo estourado com o principal já em 0 | `x_3_redesenho.md:233` |

**Teto** (`x_3_redesenho.md:232`)

> **2 voltas:** construir e uma correção. Até 200 linhas de código e 250 de teste (a cópia tem 868 e 1.196). [nao verificado]

**Encerramento** (`x_3_redesenho.md:234`)

> **Encerra sem nova pergunta** se um verificador achar qualquer verde falso, ou se passar do tamanho. [nao verificado]

**Pronto** (`x_3_redesenho.md:235`)

> **Pronto:** os casos verdes, e uma semana de uma porta só (sugiro a volta) em que cada "abriu" tem "fechou" ou sai como "sem fim".

As quatro cláusulas são compatíveis. A volta de correção cabe para defeitos que não constituam verde falso. O teto impede uma terceira volta. `x_3_redesenho.md:232-235`. [nao verificado]

### Fila de definições técnicas

- Os oito casos têm nomes, mas faltam os resultados esperados completos. Em particular, 75 é “sem vez”, fora da contagem dos vermelhos, e a morte do esperador permite que o trabalho termine posteriormente em verde legítimo. `x_3_redesenho.md:30,189-191,206,233`. [nao verificado]
- A lista dos casos positivos ainda precisa ser explicitada. `x_3_redesenho.md:235`.
- Faltam formato das linhas, tipos permitidos, nomes dos arquivos, campos obrigatórios e comportamento da escrita concorrente. `x_3_redesenho.md:180-189,204,209`.
- Falta definir o código devolvido ao chamador quando há sinal, parada, timeout ou ausência de fechamento comprovado. `x_3_redesenho.md:183,191-194`.
- Conteúdo recebido pelo `ExecStopPost`, morte de descendentes e timeout depois de o principal sair 0 permanecem [nao verificado]. `x_3_redesenho.md:194,251,290`.
- A garantia de ausência de argumento sensível no diário permanece [nao verificado]. `x_3_redesenho.md:140,181,208`.

## 5. Leitores existentes

**Nenhuma porta existente passa a ler o registro nesta etapa.** O desenho determina literalmente:

> O `r.rc` continua sendo o que a esteira lê. Até a etapa dos leitores, nenhuma porta pode ler o registro novo.

`x_3_redesenho.md:252`.

O orquestrador espera a semana do pronto. A migração dos leitores existentes acontece depois dele ou junto dele. `x_3_redesenho.md:242-244`.

**Limites da conferência:** as referências aos anexos contam a partir da primeira linha de seu conteúdo. A identidade Git da cópia e os resultados das provas em execução permanecem [nao verificado].

## 23/12 14:53 · sessao f5916f1f1289 · JUSTIFICATIVA-PAGA-O-PERIODO · leitura · origem=Code

RESUMO: achado | proximo: lista ao DP dos descontos e casos na V3-BATERIA | onde: app/ponto/services/dia_pago.py:408-421
SAIDA: lista ao DP | pessoas com desconto: 20 | minutos: 1886

## 1. Impacto financeiro da divergência

A contagem confere, considerando o arredondamento dos minutos de desconto por dia. As referências aos anexos abaixo numeram as linhas do conteúdo fornecido.

| Medida | Comp. 10 | Comp. 11 |
|---|---:|---:|
| Dias divergentes no x_2 | 141 | 30 |
| Dias divergentes visíveis no x_3 | 141 | 29 |
| Pessoas divergentes no x_2 | 83 | 25 |
| Dias divergentes com desconto | 24 | 3 |
| Pessoas com desconto | 17 | 3 |
| Desconto na sombra, minutos exatos | 1.758,29 | 128,71 |
| Desconto arredondado por dia | 1.757 | 129 |
| Desconto na lavratura, minutos exatos | 1.645,11 | 128,71 |
| Dias divergentes sem desconto, confirmados | 117 | 26 |

Fontes: `x_2_soma.txt:1-42`, `x_3_dias.txt:1-381`.

São **20 pessoas distintas, 27 dias e 1.887 minutos exatos** de desconto na sombra. A segunda linha deste relatório usa a medida da sessão, arredondada individualmente por dia. (`x_3_dias.txt:1-381`)

A diferença de novembro corresponde a um dia, uma pessoa e 660 minutos de abono faltante. O x_3 contém uma linha DSR de col1004, mas a identidade do dia omitido permanece [nao verificado]. (`x_2_soma.txt:25-36`, `x_3_dias.txt:110`)

### O que muda para a pessoa

| Efeito | Conclusão | Fonte |
|---|---|---|
| Rubrica 8069 | Soma atraso e saída antecipada. Há 26 dias divergentes com esses descontos. | `app/folha/export.py:453-475` |
| Rubrica 8792 | Uma falta decidida de 528 minutos, col507 em 02/10. A exportação expressa a falta em dias. | `app/folha/export.py:125-143,215-220` |
| DSR | Zero furo do motor nas datas justificadas. A proteção já funciona por esse caminho. | `app/ponto/motor_calculo_v2.py:3023-3050,3918-3924` |
| HE | O abono faltante não integra diretamente a rubrica de HE. O efeito individual sobre HE permanece [nao verificado]. | `app/folha/export.py:453-475,845-857` |
| Espelho, fechamento e prontidão | O abono faltante altera os totais apresentados e a cobertura do previsto. | `app/ponto/services/fechamento.py:1338-1342`, `app/folha/export.py:1250-1258` |

### Lista dos dias com desconto

Minutos apurados na sombra, por dia, com datas de 2026.

| Comp. | Pessoa | Dia e minutos | Rubrica | Fonte |
|---|---|---|---|---|
| 10 | col055 | 27/09 — 176,16 | 8069 | `x_3_dias.txt:304` |
| 10 | col224 | 11/10 — 14,60 | 8069 | `x_3_dias.txt:15` |
| 10 | col358 | 30/09 — 1,24 | 8069 | `x_3_dias.txt:241` |
| 10 | col373 | 16/10 — 113,49 | 8069 | `x_3_dias.txt:137` |
| 10 | col428 | 25/09 — 71,93 | 8069 | `x_3_dias.txt:34` |
| 10 | col451 | 01/10 — 15,03 | 8069 | `x_3_dias.txt:326` |
| 10 | col507 | 02/10 — 528 | 8792 | `x_3_dias.txt:331` |
| 10 | col564 | 23/09 — 162,89; 01/10 — 20,06; 10/10 — 18,15 | 8069 | `x_3_dias.txt:44,46,49` |
| 10 | col634 | 12/10 — 18,63 | 8069 | `x_3_dias.txt:264` |
| 10 | col736 | 26/09 — 56,49; 03/10 — 29,34; 10/10 — 18,45 | 8069 | `x_3_dias.txt:60-62` |
| 10 | col741 | 30/09 — 17,47 | 8069 | `x_3_dias.txt:155` |
| 10 | col826 | 10/10 — 22,84 | 8069 | `x_3_dias.txt:271` |
| 10 | col836 | 03/10 — 45,07; 10/10 — 34,80 | 8069 | `x_3_dias.txt:77-78` |
| 10 | col869 | 22/09 — 30,89 | 8069 | `x_3_dias.txt:177` |
| 10 | col922 | 01/10 — 10,53 | 8069 | `x_3_dias.txt:284` |
| 10 | col961 | 26/09 — 199,39; 29/09 — 89,08; 10/10 — 57,87 | 8069 | `x_3_dias.txt:201-204` |
| 10 | col967 | 09/10 — 5,89 | 8069 | `x_3_dias.txt:378` |
| 11 | col334 | 24/10 — 15,18 | 8069 | `x_3_dias.txt:238` |
| 11 | col788 | 27/10 — 26,54 | 8069 | `x_3_dias.txt:69` |
| 11 | col996 | 25/10 — 86,99 | 8069 | `x_3_dias.txt:108` |

Duas diferenças entre sombra e lavratura explicam os 113,18 minutos adicionais de outubro.

- col564, 23/09. Sombra 162,89, lavrado 109,71. (`x_3_dias.txt:44`)
- col373, 16/10. Sombra 113,49, lavrado 53,49. (`x_3_dias.txt:137`)

### Abono faltante sem desconto

- **Comp. 10:** 117 dias, com 36.421 minutos de abono faltante.
- **Comp. 11:** 26 dias visíveis, com 10.711 minutos de abono faltante. Pelo agregado, são 27 dias e 11.371 minutos.

Esses dias apresentam falta, atraso e saída antecipada zerados. O efeito comprovado está nos totais de abono, espelho e prontidão. (`x_2_soma.txt:1-42`, `x_3_dias.txt:1-381`, `app/folha/export.py:1250-1258`)

**Importante:** a coexistência de desconto e abono faltante ainda não demonstra quanto do desconto seria eliminado pela cura. As rubricas possuem cálculos próprios. (`app/folha/export.py:125-143,453-475`)

## 2. A regra vigente

O corte JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO de 14/11 determina literalmente:

> a justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto, nunca mais que isso e nunca negativo; todo trabalho do dia entra na soma, inclusive turno curto anterior; o que passar do previsto NAO e pago pela justificativa, vai para a lista do admin como hora alem do turno (porta da HE). Nenhum dia vira falta nem perde DSR por causa desta regra. Esqueci_saida aprovada sem saida informada segue a mesma conta. O motor e o periodos_justificados leem o MESMO juiz: um numero so.

`app/docs/CORTES.md:693`

O aval posterior confirma:

> JUSTIFICATIVA paga max(0, previsto - trabalhado) e nada alem, excedente sem porta nova

`app/docs/PROMPTS.md:2312`

O aval COBERTURA-ABONO-DO-PERIODO já havia determinado:

> NAO pousa enquanto nao houver quem pague o periodo

E exige DIFF de frota publicado antes da pergunta do motor. (`app/docs/CORTES.md:608`, `app/docs/LEIS.md:371,442`)

### Compatibilidade com as demais regras

| Regra | Conclusão |
|---|---|
| L-032 | Compatível. O intervalo cadastrado sai da jornada. A conta do abono usa o previsto e o realizado apurados respeitando essa regra. (`app/docs/LEIS.md:82`, `app/docs/CORTES.md:811`) |
| Célula soberana | Compatível. O previsto e o realizado devem vir da autoridade do dia, preservando o DNA congelado e o número único. (`app/docs/LEIS.md:60,71`) |
| Informar a hora | Compatível. O formulário pede literalmente “Informe o horário mais próximo do real”. Quando informada e vinculada à entrada, a saída pode ser materializada. Para a justificativa já aprovada sem hora informada, vale expressamente o corte de 14/11. (`app/templates/ponto/justificativa_form.html:60-63`, `app/ponto/services/justificativa.py:385-455`, `app/docs/CORTES.md:693`) |

A classe específica de `esqueci_saida` sem batida casada ao marco pertence à lista de cadastro do admin. A identificação dessa classe em cada dia da sonda permanece [nao verificado]. (`app/docs/CORTES.md:614`)

## 3. ENTRADA-DE-OBRA

| Pergunta | Veredito |
|---|---|
| **(1) Já faz ou é cadastro?** | **ESTRUTURA.** A justificativa conserva o tipo `trabalho`, enquanto o mapa financeiro exige `ausencia` para abonar. Cadastro e decisões particulares precisam de tratamento próprio. (`app/escala/utils.py:1386-1391`, `app/ponto/services/dia_pago.py:408-421`) |
| **(2) Quanto afeta?** | 17 pessoas em outubro, três em novembro, pelos descontos medidos na função real. A devolução efetivamente devida permanece [nao verificado]. (`x_3_dias.txt:1-381`, `CLAUDE.md:263-269`) |
| **(3) Cabe em saída existente?** | **Sim.** Lista ao DP para conferência financeira, porta do admin para fatos e decisões de cadastro, V3-BATERIA para a regra estrutural. (`CLAUDE.md:270-272`, `app/docs/LEIS.md:124,138`, `app/docs/BACKLOG.md:1779`) |
| **(4) Depende de juiz em obra?** | Uma construção que consuma a entrada ainda em unificação da DIA-DA-BATIDA-JUIZ-UNICO deve entrar como fatia da dona. O cruzamento preciso permanece [nao verificado]. (`CLAUDE.md:273-276`, `app/docs/BACKLOG.md:1943`) |
| **(5) Teto** | Uma entrega de lista ao DP e três casos pela regra na V3-BATERIA, como saída proposta. A abertura de construtor exigiria teto escrito próprio. (`CLAUDE.md:277-283`) |

### Outubro já pago fora do sistema

O corte confirma o pagamento externo da competência 10 das empresas 2, 3 e 4. O estado `ABERTA` da sonda verifica a existência de TXT vigente no sistema. (`app/docs/CORTES.md:709`, `app/folha/export.py:670-708`)

Isso mantém os 17 colaboradores medidos no item (2), acima do limiar de dez, e encaminha a conferência do pagamento efetivo ao DP. O holerite, o valor efetivamente descontado e eventual restituição permanecem [nao verificado]. (`CLAUDE.md:252-269`, `app/docs/LEIS.md:160`)

## 4. Decisão pela lei viva

**Lista ao DP, acompanhada dos casos da V3-BATERIA.**

O item (3) da ENTRADA-DE-OBRA admite saída existente mesmo acima de dez pessoas. Novembro já está abaixo desse limiar. (`CLAUDE.md:263-283`)

A cura integral na V2 exige `!` do Ronald.

- A tentativa anterior pela porta de ausência parcial, com motor intocado, está registrada em `app/docs/CORTES.md:614`.
- O corte JUSTIFICATIVA-B-NAO-FECHA passou a exigir que o motor leia a mesma fonte do período pago. (`app/docs/CORTES.md:631`)
- O motor recebe datas justificadas e calcula abono binário. O mapa financeiro pode ser corrigido em `por_dia_da_grade`, mas a autoridade do motor continuaria divergente. (`app/ponto/motor_calculo_v2.py:3028-3050`, `app/ponto/services/dia_pago.py:386-421`)
- O aval anterior do motor está gasto. Uma nova intervenção exige DIFF publicado e novo `!`. (`app/docs/BACKLOG.md:2570,3508`)

Portanto, a saída atual cabe na lista e na bateria. O DIFF necessário para autorizar uma cura integral na V2 permanece [nao verificado].

## 5. CASOS-DE-ORIGEM

Escolho três casos que cobrem o caso histórico, o desconto de pontualidade e a falta decidida, conforme a exigência de resposta pela regra em `CLAUDE.md:39-49`.

| Caso | Conta pela regra de 14/11 | Efeito observado |
|---|---|---|
| **col789, 11/10, comp. 10** | 440 − 0 = **440 min de abono** | Abono atual zero, desconto zero. É o RT-04 da própria obra. (`x_3_dias.txt:158`, `app/docs/BACKLOG.md:2570`) |
| **col428, 25/09, comp. 10** | 660 − 589 = **71 min de abono** | Abono atual zero, atraso de 71,93 minutos, zero marcos dispensados. (`x_3_dias.txt:34`) |
| **col507, 02/10, comp. 10** | 528 − 0 = **528 min de abono** | Abono atual zero, falta decidida de 528 minutos. Exige conferência do veredito pelo DP. (`x_3_dias.txt:331`, `app/folha/export.py:125-143`) |

A resposta dos três casos decorre de `app/docs/CORTES.md:693`. No terceiro, o cancelamento da falta decidida depende da resolução das decisões coexistentes. (`app/escala/utils.py:1335-1345`)

## Pendências de verificação

- Identidade do trigésimo dia divergente de novembro [nao verificado].
- Universo de dezembro, marcado `universo_nao_sei=4` em `x_2_soma.txt:63`.
- Pagamento efetivo, HE individual e delta financeiro após a cura [nao verificado].
- Confirmação independente do hash Git, pois a cópia não contém metadados Git [nao verificado].

Leitura concluída. Nenhum arquivo criado, editado ou apagado.

## 23/12 14:51 · sessao d5669ff94348 · - · - · origem=Ronald (tmux)

- **Comp. 10:** x3 confirma 141 dias/83 pessoas. Desconto em 24 dias/17 pessoas, total exato 1.758,29 minutos na sombra. O total informado de 1.757 resulta do arredondamento individual por dia. No lavrado, 1.645,11 minutos. O restante, 117 dias e 36.421 minutos de abono faltante, apresenta zero desconto. Dados x2/x3.
- **Comp. 11:** x3 contém 29 dias/24 pessoas, contra 30 dias/25 pessoas no x2. Falta uma linha de 660 minutos de abono. Os 3 dias com desconto somam 128,71 minutos, aproximadamente 129. A identidade do dia omitido está [nao verificado].
- **Rubricas:** 8069 soma atraso e saída antecipada. 8792 conta faltas decididas em dias, pela Ausencia aprovada. Abono não integra diretamente esses eventos ou HE. `app/folha/export.py:125-143,165-181,215-220,400-416,453-475,845-857`.
- **DSR:** nenhum furo justificado medido. A justificativa aprovada já exclui a falta injustificada do motor e preserva DSR por esse caminho. `app/ponto/motor_calculo_v2.py:3023-3050,3057-3083,3910-3947`.
- **Efeito da cura:** mudar somente o mapa de abono altera DiaPago, fechamento e prontidão, mas não reverte os descontos nas rubricas. `app/ponto/services/dia_pago.py:278-310,386-421`, `app/ponto/services/fechamento.py:1279-1288,1338-1342`, `app/folha/export.py:1250-1258`.
- **Atenção:** `grade['justificado']` depende de uma lâmpada dispensada. Há casos aprovados no x3 com zero lâmpadas dispensadas. A fonte precisa representar explicitamente a justificativa aprovada para aplicar a lei a todos os casos. `app/escala/services/leitor_celula.py:134-145,575-578`, `app/ponto/services/fechamento.py:913-918`.
- **Casos de origem:** col788 26/09, 420−59=361, sem desconto, caso expressamente exigido no corte (`app/docs/CORTES.md:693`). Col507 02/10, 528−0=528, falta decidida de 528 minutos com rubrica 8792 de um dia (`app/escala/utils.py:1335-1345`, `app/folha/export.py:215-220`). Col428 25/09, 660−589=71, atraso de 71,93 minutos em 8069 e zero marco dispensado (x3).
- **Comp. 10 paga externamente:** o corte confirma esse pagamento nas empresas 2, 3 e 4 (`app/docs/CORTES.md:709`). O estado ABERTA da sonda responde somente à ausência de TXT vigente (`app/folha/export.py:670-708`). Dinheiro efetivamente descontado no holerite permanece [nao verificado].

## 23/12 14:51 · sessao ce38a1eee7a8 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI CLAUDE.md:250-283: lista ao DP e casos na V3-BATERIA | contestável.**

1. **Já faz ou cadastro?** Há defeito estrutural comprovado. O mapa financeiro abona somente `ausencia` com efeito correspondente, enquanto a justificativa conserva `trabalho`. (`app/ponto/services/dia_pago.py:386-421`, `app/escala/utils.py:1386-1391`)

2. **Impacto.** Comp. 10 tem 24 dias de 17 pessoas com 1.758,29 minutos brutos, ou 1.757 arredondando cada dia. A lavratura soma 1.645,11 minutos devido às diferenças de saída antecipada de col564 e col373. Comp. 11 tem 3 pessoas e 128,71 minutos, arredondados para 129. São 20 pessoas distintas. Pagamento externo incorreto e abatimento que uma cura efetivamente produziria: [nao verificado]. Comp. 10 foi paga fora do sistema para as empresas 2–4, embora a sonda marque ABERTA. Isso conserva os 17 afetados pela função real e direciona a conferência financeira ao DP. (`app/docs/CORTES.md:709`, `CLAUDE.md:263-272`)

3. **Saída existente.** Lista simples ao DP para os descontos. A Pauta pago × devido de exportada não alcança ABERTA (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:113-118`). Col507, 02/10, tem 528 minutos de falta decidida, cuja autoridade é independente da justificativa (`app/folha/export.py:125-143`, `app/escala/utils.py:1335-1344`). Casos estruturais entram na bateria prevista por L-110 (`app/docs/LEIS.md:138`, `app/docs/BACKLOG.md:1779`).

4. **Dependências.** A DIA-DA-BATIDA ainda unifica a entrada do dia da jornada (`app/docs/BACKLOG.md:1943`, `app/ponto/motor_calculo_v2.py:3005-3009`). Se houver construção consumindo essa entrada, será fatia da dona conforme `CLAUDE.md:273-276`. O cruzamento específico é [nao verificado]. A K1 de ORDEM-CADASTRO-CELULA hoje alcança cobrança e marco (`app/docs/LEIS.md:647`). A lista pode seguir.

5. **Teto e motor.** A tentativa pela porta parcial sem tocar o motor foi expressamente autorizada em `app/docs/CORTES.md:614`. O aval posterior JUSTIFICATIVA-B-NAO-FECHA exigiu leitura da mesma fonte pelo motor (`app/docs/CORTES.md:631`). O corte de 14/11 exige motor e `periodos_justificados` consumindo um número só (`app/docs/CORTES.md:693`). Como o motor trabalha com conjunto de datas e abono binário (`app/ponto/motor_calculo_v2.py:3028-3050`), corrigir exclusivamente o mapa financeiro deixa a regra incompleta. O aval anterior foi gasto (`app/docs/BACKLOG.md:3508`). Uma cura integral na V2 precisa de novo `!` e DIFF prévio de frota (`CLAUDE.md:123,193-196`, `app/docs/BACKLOG.md:2570`). A saída atual cabe em uma entrega de lista e casos, sem abrir construção independente.

## 23/12 14:50 · sessao 0d92b166aabf · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: conferir mensagem do commit e executar os selos de host | onde: bin/tests/test_inventario_gerador.sh:6

## 1. Bloqueios anteriores

**Ambos resolvidos na árvore candidata.**

- **INVENTARIO:** `ler_casos` seleciona quatro módulos explícitos e arquivos `test_inventario_*.py`. O arquivo novo fica fora dos dois conjuntos. A leitura usa AST, sem seguir imports. Portanto, os testes S4 sem etiqueta ficaram fora do gerador. (`app/folha/tests/_inventario_bateria.py:8-12`, `bin/gerar_inventario.py:208-256`)
- **col211:** a busca nos arquivos Python de `app/` encontrou zero ocorrências de `col211` e da matrícula 992911. O arquivo anteriormente reprovado termina no teste da pausa interior, anterior ao acréscimo rejeitado. (`app/ponto/tests/test_bateria_lavratura.py:1549-1597`)

O registro do col211 permanece no BACKLOG com os 660 minutos pela regra, 599 recalculados e 660 gravados, conforme a decisão de retirada. (`app/docs/BACKLOG.md:1378`, `app/docs/BACKLOG.md:1779`)

## 2. S4

A classe coincide linha a linha com o x_1 fornecido, considerando o CPF raspado. Foram preservados cadastro, vínculos, batidas, fechamento, asserções, decorador e gêmeo. A igualdade literal do CPF e com a versão intermediária do x_2 está [nao verificado]. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:14-62`)

Todos os imports são utilizados:

- `unittest`, `freeze_time`, `AGORA` nos decoradores.
- `time`, `Colaborador`, `Posto`, `TipoEscala` no cadastro.
- `DiaPago`, `ANO` na consulta.
- `dia`, `NOTURNO`, `UM_DIA`, `_Inventario` na montagem e herança.

(`app/ponto/tests/test_v3_fator_noturno_vinculo.py:3-62`)

**Sem duplicação de testes pela importação.** `_Inventario` contém apenas auxiliares. A classe concreta `InventarioEscalaTest`, que possui os testes anteriores, fica no módulo original. O runner delega a descoberta ao `DiscoverRunner`. (`app/ponto/tests/test_inventario_escala.py:47-189`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:11`, `app/core/runner_quarentena.py:72-76`)

## 3. Selos

| Selo | Resultado pela leitura |
|---|---|
| Relógio | Cumpre. `freeze_time(AGORA)` satisfaz o predicado do varredor. `AGORA` é fixo. (`app/core/tests/test_selo_teste_sem_relogio.py:29-59`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:14`, `app/ponto/tests/test_inventario_escala.py:25`) |
| Nome | Fixture denominada `V3 FIXTURE FATOR NOTURNO`. O selo consulta arquivos rastreados do repositório público contra nomes do banco. Resultado efetivo [nao verificado]. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:23`, `bin/tests/test_publicacao_sem_nome.sh:37-81`) |
| Cadastro | As escritas da fixture ficam excluídas pelo censo de produção. A criação de `TipoEscala` passa pela validação do modelo. (`app/colaboradores/tests/test_chokepoint_cadastro_gate.py:46-48`, `app/core/censo_escritas.py:74-90`, `app/escala/models.py:934`) |
| Inventário pessoal | O selo examina campos de modelos Django. A classe nova apenas utiliza modelos existentes. (`bin/inventario_pessoal_dos_modelos.py:65-80`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:8-10`) |
| Proporção | O caminho novo satisfaz o critério B de arquivo de teste e fica fora da exceção nominal. (`bin/selo_proporcao.py:110-128`, `app/docs/CORTES.md:647`) |

Execução efetiva dos selos e classificação do diff pelo Git [nao verificado].

## 4. S1 e sábado

**S1 preservado.** Coincide com o x_1 raspado, inclusive gabarito de 420 minutos de relógio e 480 legais, pela L-035. (`app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182-241`, `app/docs/LEIS.md:85`)

**Sábado preservado.** Coincide com o x_1 raspado, inclusive as tuplas do pino e do gêmeo. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260-310`)

A frase do docstring permanece mais abrangente que a prova. O RED está na leitura histórica auxiliar. Os 240 minutos previstos entram como argumento e o realizado é conferido pela asserção. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:296-310`)

## 5. Mensagem do commit [nao verificado]

[nao verificado]. A cópia não contém metadados Git e os anexos não fornecem a mensagem candidata.

A linha LEI-AKITA deve refletir os três casos conservados e reconhecer o gerador do INVENTARIO, chamado pelo RELATO, cuja seleção foi respeitada pela mudança do S4. (`CLAUDE.md:62-64`, `bin/relato.sh:175`, `bin/gerar_inventario.py:232-235`)

## Fila

1. S4 ainda carece do espelho 6x1 → 12x36. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:30-35`)
2. Alcance do RED e precisão do docstring do sábado. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:296-310`)
3. Contrato histórico concorrente do override fixo vazio, que exige 60 minutos. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:204-205`)
4. Explicitar nos registros do BACKLOG que o col211 está pendente de reconstrução. (`app/docs/BACKLOG.md:932`, `app/docs/BACKLOG.md:1378`, `app/docs/BACKLOG.md:1779`)

Titularidade dos CPF de fixture, recorte, suite inteira e resultados dos selos de host [nao verificado]. [nao verificado]

Pelo PRINCIPIO, nenhum dos quatro achados de fila sustenta bloqueio nesta árvore. Os portões de execução continuam pendentes de comprovação. (`CLAUDE.md:165-178`)

## 23/12 14:50 · sessao 81e7a7105df6 · - · - · origem=Ronald (tmux)

- CORTES.md:693 determina literalmente “a justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto, nunca mais que isso e nunca negativo”. Inclui `esqueci_saida` aprovada sem saída informada, todo trabalho realizado e encaminhamento do excedente à porta de HE. PROMPTS.md:2312 confirma `max(0, previsto - trabalhado)`.
- CORTES.md:608 exige DIFF de frota publicado antes da pergunta do motor, preservando ausência de novas faltas e perdas de DSR. [nao verificado]
- A L-032 determina a composição da jornada descontada da pausa prevista, observada a exceção do turno interrompido em até quatro horas. LEIS.md:82, CORTES.md:811.
- A célula fornece o previsto e o realizado soberanos. Seus leitores devem compartilhar a mesma autoridade. LEIS.md:60,71.
- O formulário pede “Informe o horário mais próximo do real”. A API declara `requer_saida=True`, e a aprovação com entrada vinculada materializa a saída pela porta de batida. A aprovação sem saída também é possível e está expressamente contemplada pela regra de 14/11. app/templates/ponto/justificativa_form.html:60-63, app/api/views.py:1979, app/ponto/services/justificativa.py:385-455, app/docs/CORTES.md:693.
- LEIS.md:371,442 indexa os dois cortes sob a seção de atos dispensados do selo (LEIS.md:212). O conteúdo vinculante da fórmula consta de CORTES.md:693 e PROMPTS.md:2312.
- A classificação individual como cadastro por falta de casamento de batida ao marco permanece [nao verificado]. CORTES.md:614.

_6856 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
