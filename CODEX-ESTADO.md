# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 22:37** · publicado em **18/12/2026 22:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 22:37 · sessao 3cd5a4d6601c · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/folha/portas_retencao.py:357

## 1. Construção

| Arquivo | Alteração |
|---|---|
| `app/escala/services/cadastro_realidade.py:1125-1135` | D1. Retira a derivação pelo carimbo e o `except-pass`. Campo `medido_ate` ausente ou `None` conserva ambas as A11. Texto malformado propaga o erro. |
| `app/folha/portas_retencao.py:352-360` | D2. Publica `sem_acesso` a partir dos estados já devolvidos pelo C19 durante a filtragem. |
| `app/folha/fora_da_folha.py:353-365` | D2. A retenção individual lê o campo publicado e conserva o aviso cadastral. Retira os dois imports que violavam a L-129. |
| `app/folha/fora_da_folha.py:269,313` | Descarta o campo de permissão individual nas duas entradas da fotografia. |
| `app/folha/tests/test_dono_cadastral_do_dia.py:261,485,501` | Dois casos novos e atualização da fixture histórica de B2. |

### D1 — Testemunha da medição

O Esmeril inicializa `medido_ate` com `None`, recebe o fim efetivamente medido e publica a identidade do vínculo em `ecs_a11`. O leitor passa a exigir o fim medido para comparar as pendências. `app/ponto/services/esmeril_espelho.py:250-279`, `app/escala/services/cadastro_realidade.py:1125-1135,1217-1222`

A fixture `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` conserva agora `medido_ate` no segundo controle, que retira apenas `ecs_a11`. Preserva as três asserções existentes, inclusive a conservação das duas assinaturas diante da ausência de data. `app/folha/tests/test_dono_cadastral_do_dia.py:485-498`

### D2 — Permissão na publicação

`destinos_das_datas` já devolve endereços permitidos, estado da oferta e indicação de destino indisponível. `publicacoes_dos_dias` usa essa resposta para publicar `sem_acesso`, com valor falso para o app, para a lavra e para consultas sem usuário. A consulta de ofertas continua única. `app/chamados/services/tarefa_do_dia.py:1005-1058`, `app/folha/portas_retencao.py:337-360`

A apresentação individual conserva o alcance de B1, incluindo a indicação de indisponibilidade junto ao aviso cadastral. `app/folha/fora_da_folha.py:353-365`

B2 conserva a comparação de vínculo e mês medidos. B3 conserva a caminhada pelas competências abertas. B4 conserva a retirada da A11 obsoleta após a resposta do juiz atual. `app/escala/services/cadastro_realidade.py:663,1217-1222,1340-1341`

## 2. Quem mais lê e acervo

| Consumidor | Resultado por leitura |
|---|---|
| Retenção individual | Consome `sem_acesso` para apresentar o texto correspondente. `app/folha/fora_da_folha.py:353-365` |
| Retenção agregada | Continua agregando os fios e as ações publicados. `app/folha/fora_da_folha.py:257-291` |
| Retrato — dias retidos | O campo transitório é retirado antes de alimentar `tarefas_retencao`. `app/folha/fora_da_folha.py:269-270`, `app/folha/retrato_folha.py:1333,1355` |
| Retrato — turnos de férias | O campo também é retirado dessa entrada da fotografia. `app/folha/fora_da_folha.py:309-313`, `app/folha/retrato_folha.py:1336` |
| Lista do admin | Continua consumindo os avisos cadastrais datados do Retrato. `app/escala/services/cadastro_realidade.py:663-680` |

**A fotografia mantém seu formato.** O teste novo exige explicitamente a ausência de `sem_acesso` nas tarefas gravadas. `app/folha/tests/test_dono_cadastral_do_dia.py:297-300`

Chamadores adicionais encontrados são os testes `app/folha/tests/test_os6_botao_do_dia_c3.py:243`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:583` e `app/escala/tests/test_o143_batida_sem_vinculo.py:505`.

## 3. Conferência dos 13 vermelhos de x_4

Executei os corpos originais dos selos por AST, usando `unittest.TestCase` como base, fora do Django, pelo mecanismo de `app/chamados/tests/e3_pos_suite_sem_banco.py:69-81`.

| Selo | Resultado AST | Local |
|---|---|---|
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | OK | `app/core/tests/test_medida_turno_do_par.py:635` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:567` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:537` |
| `test_lista_e_detalhe_de_he_respeitam_a_fronteira_da_tarefa` | OK | `app/folha/tests/test_he_retem_so_o_colab.py:58` |
| `test_MORDE` | OK | `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:90` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | OK | `app/core/tests/test_medida_turno_do_par.py:787` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | OK | `app/core/tests/test_medida_turno_do_par.py:644` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:926` |
| `test_o_leitor_so_le_a_tarefa` | OK | `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79` |
| `test_registro_por_sitio` | OK | `app/ponto/tests/test_contract_no_batida_date.py:466` |
| `test_selo_L129_mantem_a_tarefa_como_origem` | OK | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:375` |
| `test_selo_turno_sem_derivacao_nova` | OK | `app/chamados/tests/test_e3_c8c_sem_banco.py:153` |
| `test_sem_except_pass_novo` | OK | `app/ponto/tests/test_contract_no_except_pass.py:73` |

Também passou `test_o_leitor_le_de_fato_a_porta_da_tarefa`, em `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:83`.

Recibo da execução local por AST:

```text
Ran 14 tests in 45.857s
OK
```

Os testes funcionais de B1–B4 e a suíte Django permanecem [nao verificado]. [nao verificado]

## 4. RED dos casos novos

Os motivos abaixo foram conferidos por leitura. A execução contra a BASE cabe ao Code [nao verificado].

| Decisão | Teste | RED esperado na BASE | [nao verificado]
|---|---|---|
| D1 | `test_a11_sem_fim_medido_conserva_agregada_mesmo_com_carimbo` | A derivação pelo carimbo suprime a agregada. Os controles adicionais exigem conservar ambas perante `None` e propagar `ValueError` perante texto inválido. `app/folha/tests/test_dono_cadastral_do_dia.py:501-518` |
| D2 | `test_publicacao_distingue_falta_de_acesso_do_dia_no_app_e_da_lavra` | A publicação da BASE carece do campo `sem_acesso`. O teste cobre DP, editor, app, lavra, ausência de usuário e cardinalidade das consultas de oferta. `app/folha/tests/test_dono_cadastral_do_dia.py:261-300` |

As asserções originais de B1a e B1b foram preservadas. `app/folha/tests/test_dono_cadastral_do_dia.py:216-259`

## 5. Mutantes

Os seis blocos abaixo foram conferidos individualmente com `git apply --check --no-index`, todos com rc 0. A morte pela execução dos respectivos testes permanece [nao verificado]. [nao verificado]

### M-D1

Restaura a derivação pelo carimbo e o tratamento silencioso de erro. Deve derrubar `test_a11_sem_fim_medido_conserva_agregada_mesmo_com_carimbo`. `app/folha/tests/test_dono_cadastral_do_dia.py:501`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1122,9 +1122,18 @@
     ids = {int(k) for k in por_colab} | set(cad)
     vinc = _vinculos(sorted(ids), hoje)
     # Só a mesma pendência (EC e mês civil do fim da janela medida) pode
-    # ser representada pela A11 datada. Sem fim medido, conservam-se ambas.
-    medido_ate = d.get('medido_ate')
-    dia_da_lavra = datetime.date.fromisoformat(medido_ate) if medido_ate is not None else None
+    # ser representada pela A11 datada. Lavras antigas só trazem o carimbo.
+    dia_da_lavra = None
+    try:
+        if 'medido_ate' in d:
+            dia_da_lavra = datetime.date.fromisoformat(d['medido_ate'])
+        else:
+            instante = datetime.datetime.fromisoformat(d.get('lavrado_em') or '')
+            if timezone.is_aware(instante):
+                instante = timezone.localtime(instante)
+            dia_da_lavra = instante.date() - datetime.timedelta(days=1)
+    except (TypeError, ValueError, OverflowError):
+        pass
     mes_da_lavra = dia_da_lavra.isoformat()[:7] if dia_da_lavra is not None else None
     ecs_da_lavra = {}
     if dia_da_lavra is not None:
```

### M-D2

Apaga a distinção de permissão da publicação. Deve derrubar o caso novo D2 e B1b. `app/folha/tests/test_dono_cadastral_do_dia.py:261,238`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -354,8 +354,7 @@
         registro = publicacao_da_retencao(
             colab, d, portas[data], enderecos=enderecos, vinculo=vinculo, defeito_folga=defeito)
         # O C19 já distinguiu a oferta sem permissão da ação sem destino disponível.
-        registro['sem_acesso'] = (usuario is not None and not para_lavra
-                                  and estado in ('sem_portao', 'sem_acao') and not sem_destino)
+        registro['sem_acesso'] = False
         publicacoes.append(registro)
     return publicacoes
 
```

### M-B1

Restaura a associação entre aviso sem link e falta de acesso, retirando também o aviso individual. RED esperado em B1a e B1b. `app/folha/tests/test_dono_cadastral_do_dia.py:216,238`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -356,13 +356,11 @@
         _f = _publicacao['fio']
         _links = [link_da_publicacao(_publicacao, destino) for destino in _publicacao['enderecos']]
         _dest = texto_das_portas(_links) if _publicacao['causal'] else DESTRAVA[_f]
-        if _publicacao.get('aviso_cadastral') and _publicacao['sem_acesso']:
+        if _publicacao.get('aviso_cadastral') and not _links:
             _dest = 'Sem acesso à tela da ação'
         _out.append({'data': str(d['data']), 'veredito': d['veredito'], 'motivo': d['motivo'],
                      'fio': _f, 'destrava': _dest, 'chamado': _publicacao['fila'],
                      **_publicacao['acao'], 'portas': _links, 'nao_sei': _publicacao['nao_sei']})
-        if 'aviso_cadastral' in _publicacao:
-            _out[-1]['aviso_cadastral'] = _publicacao['aviso_cadastral']
     # DESLIGADO NAO RETEM (LEI-DESLIGADO-NAO-TRAVA, corte Ronald 13/11 11:22): os dias sem decisao dele saem aqui como
     # INFORMATIVO para o DP (rescisao), nunca em `dias` (trava) -- pela porta `folha/export.py::informativo_rescisao`,
     # que pergunta ao MESMO laco do retentor. Nao desligado = lista vazia.
```

### M-B2

Restaura a supressão pelo vínculo de hoje. RED esperado nos controles de identidade de mês, vínculo e fim medidos. `app/folha/tests/test_dono_cadastral_do_dia.py:466,476,485,521,531`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1214,11 +1214,7 @@
                 continue
             if cod == 'A11':
                 da_lavra.add(cid)
-                ec_da_lavra = getattr(ecs_da_lavra.get(cid), 'pk', None)
-                ec_medido = (d['ecs_a11'] or {}).get(str(cid)) if 'ecs_a11' in d else ec_da_lavra
-                if ec_da_lavra is not None and ec_medido == ec_da_lavra and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_da_lavra
-                        and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
+                if any(a['codigo'] == 'A11' and a['ec_do_dia'] == v.get('ec_id') for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
                 _e['colabs'].add(cid)
```

### M-B3

Restaura o universo de duas competências. RED esperado em `test_a11_visita_retrato_da_terceira_competencia_aberta` e no controle inicial de `test_a11_para_na_competencia_entregue_sem_pular_para_a_anterior`. `app/folha/tests/test_dono_cadastral_do_dia.py:552,559`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -648,20 +648,19 @@
     from colaboradores.models import Empresa
     from escala.alimentacao import vinculos_dos_dias
     from folha.models import RetratoFolha
+    from folha.export import competencia_entregue
     from folha.portas_retencao import avisos_cadastrais_da_linha
-    from ponto.services.esmeril_espelho import janelas_da_lista
+    from ponto.services.he_pendente_lavrado import competencias_a_lavrar
 
     emps = Empresa.objects.filter(ativa=True)
     if empresas is not None:
         emps = emps.filter(pk__in=empresas)
     por_dia = {}
     for emp in emps.order_by('pk'):
-        fotos = RetratoFolha.objects.filter(empresa=emp)
-        mais_antiga = fotos.order_by('ano', 'mes').values_list('ano', 'mes').first()
-        if mais_antiga is None:
-            continue
-        for _, fim in janelas_da_lista(emp, hoje, competencia_minima=mais_antiga):
-            foto = fotos.filter(ano=fim.year, mes=fim.month).first()
+        for mes, ano in competencias_a_lavrar(emp, hoje):
+            if competencia_entregue(emp.pk, mes, ano):
+                continue
+            foto = RetratoFolha.objects.filter(empresa=emp, mes=mes, ano=ano).first()
             if foto is None:
                 continue
             for linha in foto.linhas or ():
```

### M-B4

Retira a remoção da A11 obsoleta. RED esperado em `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual`. `app/folha/tests/test_dono_cadastral_do_dia.py:573`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1337,8 +1337,6 @@
         for a in assinaturas:
             if a['codigo'] == 'C14' and not cadastro_do_dia(cid, dia)['sem_vinculo_no_dia']:
                 cad[cid].remove(a)
-            elif a['codigo'] == 'A11' and dono is not None and dono != 'CADASTRO':
-                cad[cid].remove(a)
             else:
                 a['dono_do_dia'] = dono
         if not cad[cid]:
```

## 6. Entrega para certificação

A construção está nos quatro arquivos autorizados. A sintaxe dos quatro foi conferida por AST. Os 13 vermelhos de x_4 passaram na conferência local fora do Django, conforme seção 3.

RED funcional, morte dos mutantes funcionais, suíte integral e resultado em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=publicacoes_dos_dias e medido_ate da lavra, testemunha=publicacao do dia e lavra do esmeril, RED=13 vermelhos de x_4 mais os dois casos novos, quem-mais-le=retenção individual, lista do admin e Retrato, juizes novos=0, padrao=juiz unico. `app/folha/portas_retencao.py:322-360`, `app/escala/services/cadastro_realidade.py:1125-1135`, `app/ponto/services/esmeril_espelho.py:250-279`.

## 18/12 22:37 · sessao 87b1e27b240e · UI-GAVETA-ESCRITOR-UNICO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda por --sonda e conferir os candidatos | onde: app/holerite/views.py:1664-1668

## Alcance da medida

| Medida | Trilha disponível |
|---|---|
| Lotes publicados | `LoteHolerite.publicado_em` e auditoria de conclusão. `app/holerite/models.py:25-30`, `app/holerite/management/commands/processar_lote_holerite.py:131-155` |
| Pares entre empresas | Disparos de prévia e publicação. A autoria registrada corresponde ao autor do upload. `app/holerite/views.py:1664-1668,1723-1725` |
| Republicações | Sobreposição de colaboradores na mesma competência. O motor pula recibos anteriormente publicados. `app/holerite/motor.py:339-376` |
| Substituições | Carimbo de substituição e auditoria avulsa. Esta última perde a referência ao lote quando apaga o documento anterior. `app/holerite/models.py:154-159`, `app/holerite/views.py:1184-1191` |
| Postos | Histórico com colaborador, posto, motivo, autor e instante da operação. `app/colaboradores/models.py:565-589` |

A abertura da gaveta e a empresa efetivamente exibida no momento do clique não ficam registradas pelas portas examinadas. A causalidade da falha em produção permanece [nao verificado]. `app/holerite/views.py:354-360,1700-1713`, `app/templates/core/_drawer_generico.html:12-39`

## Gravidade dos holerites

**Sim, com ressalva quanto ao formato.** Publicar o lote A enquanto a gaveta apresenta B continua usando o arquivo e a competência de A. O motor identifica o destinatário pelo conteúdo do documento. No formato Domínio, usa nome completo e CNPJ quando presente. No configurável, pode usar CPF e CNPJ. `app/holerite/views.py:1700-1713`, `app/holerite/management/commands/processar_lote_holerite.py:86-94`, `app/holerite/motor.py:163-170,215-259`

O documento é gravado para o colaborador encontrado pelo motor, e a consulta do titular utiliza esse vínculo. Isso reduz a gravidade específica da troca de empresa na gaveta. Correção do conteúdo, competência e intenção da publicação em produção [nao verificado]. `app/holerite/motor.py:490-511`, `app/holerite/views.py:1218-1250`

## Sonda

Janela móvel de 90 dias, pares distintos com intervalo estritamente inferior ao solicitado e dias de operação no calendário local. O wrapper já seleciona o tenant `juliani`. `bin/sonda_leitura.sh:235-240`, `app/config/settings/base.py:94-96`

O script abaixo segue o envelope de leitura de `x_2`. Sua execução em produção permanece [nao verificado].

```python
import io
import logging
import re
import signal
from collections import Counter, defaultdict, deque
from contextlib import redirect_stdout, redirect_stderr
from datetime import timedelta

from django.db import connection, transaction
from django.utils import timezone


AGORA = timezone.now()
INICIO = AGORA - timedelta(days=90)


class LimiteTempo(BaseException):
    pass


class LimiteConsultas(BaseException):
    pass


class SQLProibido(BaseException):
    pass


class PortaIncorreta(Exception):
    pass


class TrilhaInsuficiente(Exception):
    pass


class TrilhaInvalida(Exception):
    pass


class SaidaReservada(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def erro(nome, exc):
    print(f"{nome} ERRO {type(exc).__name__}")


def executar(nome, funcao):
    consultas = 0
    falha_sql = None
    anterior = signal.getsignal(signal.SIGALRM)
    nivel_log = logging.root.manager.disable

    def expirar(signum, frame):
        raise LimiteTempo()

    def limitar(execute, sql, params, many, context):
        nonlocal consultas, falha_sql
        consultas += 1
        try:
            if consultas > 500:
                raise LimiteConsultas()
            if re.search(
                r"\bFOR\s+(?:UPDATE|NO\s+KEY\s+UPDATE|SHARE|KEY\s+SHARE)\b"
                r"|\bPG_(?:TRY_)?ADVISORY_\w+\b",
                str(sql), re.IGNORECASE,
            ):
                raise SQLProibido()

            # app/chamados/management/commands/diff_e3_sombra.py:30-38
            return somente_leitura(execute, sql, params, many, context)
        except BaseException as exc:
            falha_sql = exc
            raise

    try:
        signal.signal(signal.SIGALRM, expirar)
        signal.setitimer(signal.ITIMER_REAL, 20)
        logging.disable(logging.CRITICAL)

        with redirect_stdout(SaidaReservada()), \
             redirect_stderr(SaidaReservada()):
            from chamados.management.commands.diff_e3_sombra import (
                somente_leitura,
            )
            from core.observ import engolidos

            antes = engolidos()["total"]

            # bin/sonda_leitura.sh:235-240
            schema = connection.schema_name
            if not schema or schema == "public" or connection.in_atomic_block:
                raise PortaIncorreta()

            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL "
                        "REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SET LOCAL statement_timeout = '5s'")
                    cursor.execute("SET LOCAL lock_timeout = '1s'")
                    cursor.execute(
                        "SELECT current_user, "
                        "current_setting('transaction_read_only'), "
                        "current_schema()"
                    )
                    if cursor.fetchone() != ("leitor", "on", schema):
                        raise PortaIncorreta()

                with connection.execute_wrapper(limitar):
                    linhas, pessoas, dias = funcao()

                if falha_sql is not None:
                    raise falha_sql
                if engolidos()["total"] != antes:
                    raise TrilhaInsuficiente()

                transaction.set_rollback(True)

        for rotulo, valores in linhas.items():
            texto = " ".join(f"{k}={v}" for k, v in valores.items())
            print(f"{rotulo} {texto}")
        return pessoas, dias

    except (Exception, LimiteTempo, LimiteConsultas, SQLProibido) as exc:
        erro(nome, exc)
        return None

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel_log)


def dia(instante):
    return timezone.localdate(instante)


def resumo(pessoas, dias, **contagens):
    return dict(
        contagens,
        colaboradores=len(pessoas),
        dias=len(dias),
    )


def itens_do_lote(lote, estados=None):
    # app/holerite/models.py:23-24
    # app/holerite/motor.py:374-376,391-394
    detalhe = lote["detalhe"]
    itens = detalhe.get("itens") if isinstance(detalhe, dict) else None
    if not isinstance(itens, list):
        return Counter(), False

    pessoas = Counter()
    for item in itens:
        if not isinstance(item, dict):
            raise TrilhaInvalida()
        if estados is not None and item.get("status") not in estados:
            continue
        pessoa = item.get("colaborador_id")
        if pessoa is not None:
            if not isinstance(pessoa, int):
                raise TrilhaInvalida()
            pessoas[pessoa] += 1
    return pessoas, True


def publicados(): [nao verificado]
    from holerite.models import LoteHolerite, Holerite
    from core.models import LogAuditoria

    # app/holerite/models.py:13-30
    datas = dict(
        LoteHolerite.objects.filter(
            publicado_em__range=(INICIO, AGORA) [nao verificado]
        ).values_list("pk", "publicado_em") [nao verificado]
    )

    # app/core/models.py:295-307
    # app/holerite/management/commands/processar_lote_holerite.py:149-155
    auditoria = LogAuditoria.objects.filter(
        modelo="LoteHolerite",
        acao="lote_holerite_publicado",
        criado_em__range=(INICIO, AGORA),
        objeto_id__isnull=False,
    ).order_by("criado_em").values_list("objeto_id", "criado_em")

    for lote, instante in auditoria:
        datas.setdefault(lote, instante)

    # app/holerite/models.py:13-30,53
    lotes = {
        l["pk"]: l
        for l in LoteHolerite.objects.filter(pk__in=datas).values(
            "pk", "empresa_id", "competencia_mes", "competencia_ano",
            "publicado_por_id", "publicado_em", "estado", [nao verificado]
            "total_publicados", "detalhe",
        )
    }

    # app/holerite/models.py:104-114,154-159,173-176
    documentos = list(
        Holerite.objects.filter(lote_id__in=lotes).values_list(
            "pk", "lote_id", "colaborador_id",
            "publicado_em", "substituido_em", [nao verificado]
        )
    )

    existentes = defaultdict(Counter)
    for _, lote, pessoa, _, _ in documentos:
        existentes[lote][pessoa] += 1

    originais = {}
    completos = set()
    for pk, lote in lotes.items():
        esperados, completo = itens_do_lote(lote, {"ok"})
        originais[pk] = esperados | existentes[pk]
        if completo:
            completos.add(pk)

    return datas, lotes, documentos, existentes, originais, completos


def medir_publicados():
    datas, lotes, docs, _, originais, completos = publicados() [nao verificado]
    pessoas = set().union(*(set(c) for c in originais.values()))
    dias = {dia(t) for t in datas.values()}

    return {
        "A_PUBLICADOS": resumo(
            pessoas, dias,
            lotes=len(datas),
            documentos_remanescentes=len(docs),
            lotes_sem_registro=len(datas.keys() - lotes.keys()),
            lotes_sem_placar=len(lotes.keys() - completos),
        )
    }, set(), set()


def pares_temporais(eventos, minutos):
    # Cada evento: (registro, autor, alvo, instante).
    filas = defaultdict(deque)
    pares = set()
    envolvidos = set()
    dias = set()
    limite = timedelta(minutes=minutos)

    for registro, autor, alvo, instante in sorted(
        eventos, key=lambda e: (e[3], e[0])
    ):
        if autor is None or alvo is None:
            continue

        fila = filas[autor]
        while fila and instante - fila[0][2] >= limite:
            fila.popleft()

        for anterior, outro_alvo, outro_instante in fila:
            if anterior != registro and outro_alvo != alvo:
                pares.add(tuple(sorted((anterior, registro))))
                envolvidos.update((anterior, registro))
                dias.update((dia(outro_instante), dia(instante)))

        fila.append((registro, alvo, instante))

    return pares, envolvidos, dias


def medir_pares_lotes():
    from holerite.models import LoteHolerite, Holerite
    from core.models import LogAuditoria
    from django.db.models import Q

    # app/core/models.py:295-307
    # app/holerite/views.py:1664-1668
    jobs = list(
        LogAuditoria.objects.filter(
            modelo="LoteHolerite",
            acao="lote_holerite_job",
            criado_em__range=(INICIO, AGORA),
        ).filter(
            Q(descricao__startswith="Job disparado (previa)")
            | Q(descricao__startswith="Job disparado (publicar)")
        ).values_list("objeto_id", "usuario_id", "criado_em", "descricao")
    )

    # app/holerite/models.py:13-30
    lotes = {
        l["pk"]: l
        for l in LoteHolerite.objects.filter(
            pk__in={j[0] for j in jobs if j[0] is not None}
        ).values("pk", "empresa_id", "detalhe", "publicado_em") [nao verificado]
    }

    eventos = [
        (pk, autor, lotes[pk]["empresa_id"], instante)
        for pk, autor, instante, _ in jobs if pk in lotes
    ]

    pares, envolvidos, dias = pares_temporais(eventos, 10)

    pessoas = set()
    sem_placar = 0
    for pk in envolvidos:
        contagem, completo = itens_do_lote(lotes[pk])
        pessoas.update(contagem)
        sem_placar += int(not completo)

    # app/holerite/models.py:104-107,173-176
    pessoas.update(
        Holerite.objects.filter(lote_id__in=envolvidos)
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    return {
        "A_PARES_JOBS_EMPRESAS_10MIN": resumo(
            pessoas, dias,
            jobs=len(jobs),
            jobs_previa=sum(
                j[3].startswith("Job disparado (previa)") for j in jobs
            ),
            jobs_publicacao=sum(
                j[3].startswith("Job disparado (publicar)") for j in jobs
            ),
            pares=len(pares),
            lotes_envolvidos=len(envolvidos),
            jobs_sem_lote=sum(pk not in lotes for pk, _, _, _ in jobs),
            jobs_sem_autor=sum(autor is None for _, autor, _, _ in jobs),
            jobs_sem_empresa=sum(alvo is None for _, _, alvo, _ in eventos),
            lotes_envolvidos_sem_placar=sem_placar,
        )
    }, pessoas, dias


def medir_reprocessamentos():
    datas, lotes, _, _, originais, completos = publicados() [nao verificado]

    anteriores = defaultdict(set)
    pares = set()
    pessoas = set()
    dias = set()
    lotes_anteriores = set()

    for pk in sorted(lotes, key=lambda k: (datas[k], k)):
        lote = lotes[pk]
        competencia = (lote["competencia_ano"], lote["competencia_mes"])

        # app/holerite/motor.py:339-376
        repetidos, _ = itens_do_lote(lote, {"ok", "ja_publicado"})

        for pessoa in repetidos:
            for anterior in anteriores[(*competencia, pessoa)]:
                if datas[anterior] < datas[pk]:
                    pares.add((anterior, pk))
                    lotes_anteriores.add(anterior)
                    pessoas.add(pessoa)
                    dias.update((dia(datas[anterior]), dia(datas[pk])))

        for pessoa in originais[pk]:
            anteriores[(*competencia, pessoa)].add(pk)

    return {
        "B_REPROCESSAMENTO_CANDIDATO": resumo(
            pessoas, dias,
            lotes_anteriores=len(lotes_anteriores),
            pares=len(pares),
            lotes_sem_placar=len(lotes.keys() - completos),
            lotes_sem_registro=len(datas.keys() - lotes.keys()),
        )
    }, pessoas, dias


def medir_substituicoes():
    datas, lotes, docs, existentes, originais, completos = publicados() [nao verificado]

    substituidos = set()
    pessoas_substituidas = set()
    dias_substituidos = set()
    documentos_substituidos = 0

    # app/holerite/models.py:154-159
    for _, lote, pessoa, _, substituido_em in docs:
        if substituido_em and datas[lote] < substituido_em <= AGORA:
            substituidos.add(lote)
            pessoas_substituidas.add(pessoa)
            dias_substituidos.update(
                (dia(datas[lote]), dia(substituido_em))
            )
            documentos_substituidos += 1

    # app/holerite/models.py:21-24,173-176
    # app/holerite/motor.py:490-511
    faltantes = set()
    pessoas_faltantes = set()
    dias_faltantes = set()
    documentos_faltantes = 0

    for pk, lote in lotes.items():
        falta = originais[pk] - existentes[pk]
        diferenca = max(
            sum(falta.values()),
            lote["total_publicados"] - sum(existentes[pk].values()),
            0,
        )
        if diferenca:
            faltantes.add(pk)
            pessoas_faltantes.update(falta)
            dias_faltantes.add(dia(datas[pk]))
            documentos_faltantes += diferenca

    from holerite.models import LoteHolerite

    # app/holerite/models.py:45-53
    divergentes = {
        pk for pk, lote in lotes.items()
        if lote["publicado_em"] is not None [nao verificado]
        and lote["estado"] != LoteHolerite.PUBLICADO [nao verificado]
    }
    pessoas_divergentes = set().union(
        *(set(originais[pk]) for pk in divergentes)
    )
    dias_divergentes = {dia(datas[pk]) for pk in divergentes}

    linhas = {
        "B_SUBSTITUIDOS_CARIMBO": resumo(
            pessoas_substituidas, dias_substituidos,
            lotes=len(substituidos),
            documentos=documentos_substituidos,
        ),
        "B_DOCUMENTOS_FALTANTES_CANDIDATO": resumo(
            pessoas_faltantes, dias_faltantes,
            lotes=len(faltantes),
            documentos=documentos_faltantes,
            lotes_sem_placar=len(lotes.keys() - completos),
        ),
        "B_ESTADO_DIVERGENTE_CANDIDATO": resumo(
            pessoas_divergentes, dias_divergentes,
            lotes=len(divergentes),
        ),
        "B_UNIAO_SINAIS": resumo(
            pessoas_substituidas | pessoas_faltantes | pessoas_divergentes,
            dias_substituidos | dias_faltantes | dias_divergentes,
            lotes=len(substituidos | faltantes | divergentes),
        ),
    }

    return (
        linhas,
        pessoas_substituidas | pessoas_faltantes | pessoas_divergentes,
        dias_substituidos | dias_faltantes | dias_divergentes,
    )


def medir_auditoria_avulsa():
    from core.models import LogAuditoria
    from holerite.models import Holerite

    # app/core/models.py:295-307
    # app/holerite/views.py:1184-1191
    # app/holerite/servicos.py:62-71
    trilha = list(
        LogAuditoria.objects.filter(
            modelo="Holerite",
            acao__in=("holerite_substituido_avulso", "holerite_nova_versao"),
            criado_em__range=(INICIO, AGORA),
        ).values_list("objeto_id", "acao", "criado_em")
    )

    # app/holerite/models.py:104-107,173-176
    recuperados = {
        pk: (lote, pessoa)
        for pk, lote, pessoa in Holerite.objects.filter(
            pk__in={r[0] for r in trilha if r[0] is not None}
        ).values_list("pk", "lote_id", "colaborador_id")
    }

    pessoas = {p for _, p in recuperados.values()}
    dias = {dia(t) for _, _, t in trilha}

    return {
        "B_TRILHA_AVULSA_90D": resumo(
            pessoas, dias,
            substituicoes_avulsas=sum(
                acao == "holerite_substituido_avulso"
                for _, acao, _ in trilha
            ),
            eventos_nova_versao=sum(
                acao == "holerite_nova_versao"
                for _, acao, _ in trilha
            ),
            eventos_sem_documento=sum(
                pk not in recuperados for pk, _, _ in trilha
            ),
            documentos_com_lote=len({
                pk for pk, (lote, _) in recuperados.items()
                if lote is not None
            }),
        )
    }, set(), set()


def medir_postos():
    from colaboradores.models import HistoricoVinculo

    # app/colaboradores/models.py:565-589
    campos = (
        "pk", "colaborador_id", "posto_id", "registrado_por_id",
        "motivo", "de", "para", "criado_em",
    )
    historico = list(
        HistoricoVinculo.objects.filter(
            tipo="posto",
            criado_em__range=(INICIO, AGORA),
        ).order_by("criado_em", "pk").values(*campos)
    )

    # app/colaboradores/views.py:693-746,378-379,1523-1528
    motivos = {"vinculo", "desvinculo", "transferencia"}
    gaveta = {"vinculo", "desvinculo"}

    atos = {
        h["pk"]: h for h in historico
        if h["motivo"] in motivos
    }

    def evento(h):
        return (
            h["pk"], h["registrado_por_id"],
            h["posto_id"], h["criado_em"],
        )

    pares, envolvidos, dias_pares = pares_temporais(
        [evento(h) for h in atos.values()], 2
    )

    pares_gaveta, envolvidos_gaveta, dias_gaveta = pares_temporais(
        [evento(h) for h in atos.values() if h["motivo"] in gaveta], 2
    )

    def pessoas_de(registros):
        return {atos[pk]["colaborador_id"] for pk in registros}

    # Uma linha anterior por colaborador para detectar retorno.
    # PostgreSQL: DISTINCT ON no tenant corrente.
    anteriores = list(
        HistoricoVinculo.objects.filter(
            tipo="posto",
            colaborador_id__in=pessoas_de(atos),
            criado_em__lt=INICIO,
        ).order_by(
            "colaborador_id", "-criado_em", "-pk"
        ).distinct("colaborador_id").values(*campos)
    )

    sequencias = defaultdict(list)
    for h in anteriores + historico:
        sequencias[h["colaborador_id"]].append(h)

    desconhecido = object()

    def estado(h):
        if h is None:
            return de

[truncado em 20000 de 25775 caracteres]

## 18/12 22:33 · sessao 63b1576d6818 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: redesenhar o pouso A | onde: bin/pista_roda.sh:132

**DECIDIDO PELA LEI — PRINCIPIO 7b, MENOS-E-MAIS e LEI-AKITA 1, 7 e 9 — contestável.** Redesenhar o controle do ciclo de vida dos jobs, preservando integralmente os avais. A c4 passou a manter em arquivos informações que o próprio Docker possui, criando novas possibilidades de divergência. `CLAUDE.md:10-34,163-180`; `bin/pista.sh:277-358`; `bin/pista_roda.sh:132-160`.

As referências aos três arquivos novos correspondem ao diff fornecido em x_3. A identidade Git da cópia, a execução dos selos e o comportamento real das pistas estão [nao verificado].

## 1. Julgamento dos cinco bloqueios

| Bloqueio | Classificação | Consequência real |
|---|---|---|
| B1 — término convertido em cancelamento | Regressão introduzida pela recuperação automática. No cancelamento explícito, o predecessor já tinha esse defeito. | Perda do resultado verdadeiro e necessidade de repetir a suíte. `bin/pista.sh:318-344`; `x_7_servidor_hoje.sh:47-54` |
| B2 — lançamento inconclusivo | Regressão. O predecessor recolhia o retorno do `docker run` e seguia para o recibo. | Uma rejeição definitiva pode paralisar a FIFO permanentemente. `x_8_roda_hoje.sh:58-73`; `bin/pista.sh:331-335,437-448` |
| B3 — preparação bloqueada | Defeito preexistente, agravado pela nova exclusão por job. | A preparação já podia prender uma vaga. Agora pode também impedir diretamente o cancelamento e a recuperação. `x_8_roda_hoje.sh:25-52`; `bin/pista_roda.sh:38-95`; `bin/pista.sh:404-425,660-661` |
| B4 — lançamento posterior ao pedido de cancelamento | Defeito preexistente e entrega não cumprida do contrato de cancelamento. | Suíte superada pode nascer depois do pedido, consumir recursos e criar bancos de teste. `x_8_roda_hoje.sh:54-64`; `bin/pista_roda.sh:132-149`; `bin/pista.sh:652-672`; `app/docs/RELATO-ARQUIVO.md:45752` |
| B5 — perda do log | Regressão da coleta. | Pode perder as provas necessárias para certificar uma execução válida. `x_8_roda_hoje.sh:58-64`; `bin/pista_roda.sh:151-160` |

### Pode produzir verde falso? [nao verificado]

- **Rc 130 falso:** a c4 devolve `cancelado`, sem recibo certificável. O cliente tenta recolher o recibo até três vezes e termina como infraestrutura, rc 71. `bin/pista.sh:578-580`; `bin/suite.sh:688-748`.
- **Log incompleto:** se faltar uma prova exigida, o certificador recusa e o cliente pode tentar a outra pista. Se todas as provas estiverem presentes, o certificador pode aceitar mesmo com linhas diagnósticas ausentes. `bin/pista_certifica.sh:48-119`; `bin/suite.sh:792-805,638-656`.
- **Verde falso efetivo decorrente dos cinco achados:** [nao verificado]. O certificador verifica identidade, camadas, seleção da inteira, contagem de testes, rc e OOM. A integridade integral do transporte do log está fora dessas verificações. `bin/pista_certifica.sh:48-111`.

O dano demonstrável predominante é de disponibilidade e perda de evidência. B2 e B3 ainda podem produzir paralisação persistente da pista. O PRINCIPIO manda bloquear regressões mesmo quando o certificador protege o resultado final. `CLAUDE.md:163-167`.

## 2. A menor entrega que cumpre o aval

| Obrigação | Entrega mínima |
|---|---|
| Admissão por peso | Peso persistido, padrão 8, reserva indivisível, capacidade respeitada e fila ordenada. `x_4_backlog.txt:1`; `bin/pista.sh:437-448` |
| Versionamento | Par servidor/executor no repositório, instalado nas duas pistas com identidade conferida. `x_5_avais.txt:1-2` |
| Retenção | Arquivar os terminados antigos, conservar consultas por ID. Manter o limite técnico de 200 da decisão anterior. `x_5_avais.txt:2`; `x_6_decisao_anterior.md:35` |
| Cancelamento | Cumprir o contrato anterior, incluindo limpeza exclusiva dos bancos, rc 130, ID exato e auditoria. `app/docs/RELATO-ARQUIVO.md:45752` |
| Instalação e volta | Drenagem comprovada, troca segura e restauração dos recibos. A automação integral dessa operação administrativa é uma escolha técnica. `x_6_decisao_anterior.md:34`; `bin/pista.sh:784-838` |

A recuperação de reservas abandonadas é necessária para o progresso da admissão. O lançamento de recuperadores destacados por consultas de `ping`, `estado` e `espera` é mecanismo novo que pode sair. `bin/pista.sh:404-434`; `CLAUDE.md:175-180`.

O PRONTO integral da obra ainda inclui a atualização do cliente, NOC e vercodex, além das quatro medidas por pista nas duas horas anteriores e posteriores. `x_4_backlog.txt:1`.

## 3. Desenho com menos estados

**Usar o Docker como autoridade sobre existência, execução e término do container da suíte.** Os arquivos continuam necessários para a fila anterior ao nascimento do container, a reserva de capacidade e os recibos históricos. `CLAUDE.md:10-29`; `bin/pista.sh:141-160,277-316,437-448`.

Proponho separar `docker create` de `docker start`. O construtor deve comprovar as garantias dessa separação no daemon real [nao verificado].

1. Aceitar o pedido e persistir identidade, ordem e peso.
2. Reservar o peso atomicamente antes da preparação.
3. Criar um container identificado pelo ID exclusivo do Docker, nome `pista_<id>` e rótulo do job.
4. Autorizar o início sob a mesma exclusão que publica o cancelamento.
5. Recolher o término pelo estado do container, incluindo ExitCode e OOM.
6. Recolher o log completo com retorno conferido. Persistir o recibo antes de remover o container.
7. Concluir a limpeza e publicar `rc` como último ato terminal.

Esse desenho substitui as transições atuais distribuídas entre lançamento, coleta, publicação e limpeza. `bin/pista_roda.sh:113-173`; `bin/pista.sh:277-395`.

### Marcas que podem desaparecer

| Marca da c4 | Substituição proposta |
|---|---|
| `lancamento`, `lancado` | Container criado, identificado e consultável. |
| `coleta` | Estado terminal comprovado pelo Docker. |
| `resultado` | Recibo persistido antes da remoção da fonte. |
| `limpeza` | Publicação do `rc` somente após concluir a limpeza. |
| `preparo` | Caminho exclusivo do worktree e limpeza pelo Git. |
| `dados_suite` | Metadados imutáveis do container necessários ao recibo. |

Fontes das marcas substituídas: `bin/pista.sh:245-344,369-383,437-448`; `bin/pista_roda.sh:91-95,135-159`.

Conservar `peso`, `ordem`, `dono`, `inicio`, `resumo`, `log`, `fim`, `rc` e uma marca de cancelamento pendente. A marca `cancelando` ainda tem função própria: impedir novo início após a aceitação de um cancelamento cuja limpeza falhou. `bin/pista_roda.sh:33-36`; `bin/pista.sh:652-675`.

### O efeito sobre os bloqueios

- **B1:** desaparece a dependência da marca `coleta`. Um container terminado permite recolher o resultado. `bin/pista.sh:318-327`.
- **B2:** desaparece a dependência de um futuro `lancado`. Uma criação definitivamente recusada pode terminar como infraestrutura. Uma resposta inconclusiva continua exigindo confirmação segura. `bin/pista.sh:331-335`.
- **B3:** exige solução adicional de prazo e encerramento dos subprocessos de preparação. `bin/pista_roda.sh:38-95`.
- **B4:** fecha mediante exclusão entre a publicação do cancelamento aceito e a autorização efetiva de início. `bin/pista_roda.sh:132-149`; `bin/pista.sh:652-672`.
- **B5:** fecha pela coleta conferida, retomável enquanto o container existir. `bin/pista_roda.sh:151-160`.

O comportamento de uma criação atrasada, de um `start` inconclusivo e da remoção concorrente pelo daemon instalado permanece [nao verificado]. Um container apenas criado deve permanecer incapaz de executar sem nova autorização. Essa propriedade é o RED central do redesenho.

## 4. Brief do construtor

### Decisões numeradas

1. **Admissão:** conservar a reserva atômica da c4, FIFO, padrão 8, ID exclusivo e recusa de peso impossível. Manter as operações demoradas fora de `.admissao`. `bin/pista.sh:437-448,486-539`.

2. **Ciclo de vida:** implementar o desenho `create`/`start`, usando a identidade imutável do container. A ausência inconclusiva de container ou uma operação de início ainda possível conserva a reserva. `bin/pista.sh:331-344`; `CLAUDE.md:10-17`.

3. **Recibo:** recolher o rc real e o log antes de destruir sua fonte. Uma suíte efetivamente terminada conserva seu resultado. Falhas de infraestrutura usam rc 71. O rc 130 representa cancelamento concluído. `bin/suite.sh:741-748,799-805`; `app/docs/RELATO-ARQUIVO.md:45752`.

4. **Cancelamento:** publicar a aceitação somente sob a exclusão que autoriza o início. Se a operação estiver inconclusiva, informar falha e conservar a reserva. Consultar término antes de cancelar, limpar exclusivamente os bancos do ID e retomar limpezas pendentes. `bin/pista.sh:350-357,632-675`.

5. **Preparação:** conservar a serialização da preparação da imagem e do Git. Estabelecer prazo para cada operação, inclusive seus descendentes. Capturar camadas e identidade da imagem de maneira consistente e executar pelo ID capturado. `bin/pista_roda.sh:53-95,137-147`.

6. **Recuperação:** aproveitar o executor da cabeça da fila e a espera pelo próprio job para reconciliar abandonados comprovados. Retirar o disparo indiscriminado de processos destacados a cada consulta. `bin/pista.sh:398-434`; `CLAUDE.md:175-180`.

7. **Histórico:** manter `runs`, `runs_antigos`, os 200 terminados visíveis e as consultas concorrentes por ID exato. A retenção deve tornar suficiente a varredura dos jobs ativos e do histórico recente, sem processo por entrada. `bin/pista.sh:457-483,541-610`.

8. **Instalação e volta:** substituir a descoberta heurística de produtores via `/proc` por procedimento administrativo com barreira efetivamente comprovada. Uma pista por vez, hashes conferidos, drenagem, backup e restauração sem sobrescrita. Preservar as consultas durante a manutenção prevista. A disponibilidade desse mecanismo administrativo nas pistas está [nao verificado]. `bin/pista.sh:696-838`; `bin/suite.sh:637-656`.

9. **Certificação:** preservar o cliente e o certificador atuais neste pouso. A certificação em parallel 8 continua obrigatória pelo aval, independentemente dos campos que o certificador utiliza como provas. `x_4_backlog.txt:1`; `bin/pista_certifica.sh:7-13`; `bin/suite.sh:815-819`.

### RED e mutantes

| Caso RED | Mutante que deve morrer |
|---|---|
| Em 10 núcleos, 8+2 entra e 8+8 espera. Pedidos simultâneos preservam reserva e unicidade. | Conferir capacidade fora da exclusão. `bin/pista.sh:437-448,503-539` |
| Cabeça de peso 8 impede ultrapassagem pelo pedido de peso 2, inclusive na virada do ano. | Admitir qualquer pedido que couber. `bin/pista.sh:141-160,437-448` |
| Morte após término real verde ou vermelho, antes de recolher o recibo. | Recuperar pela ausência de marca de coleta. `bin/pista.sh:318-327` |
| Criação recusada definitivamente, morte antes da criação e criação atrasada. | Bloquear para sempre aguardando nascimento ou liberar peso com início ainda possível. `bin/pista.sh:331-335` |
| Morte durante `worktree add` e transferência de imagem. | Conservar descritores em subprocesso sem prazo. `bin/pista_roda.sh:38-95` |
| Cancelamento aceito imediatamente antes do início, limpeza falha e repetição. | Autorizar início fora da exclusão do cancelamento. `bin/pista_roda.sh:132-149` |
| Cancelar job já terminado. Cancelar em voo preservando bancos de IDs vizinhos. | Gravar cancelamento antes de consultar término ou usar prefixo no SQL. `bin/pista.sh:350-357,670-672` |
| Falha de coleta do log de uma suíte verde, seguida de nova coleta íntegra e certificação. | Ignorar falha da coleta e remover a fonte. `bin/pista_roda.sh:151-160` |
| Arquivamento concorrente com `espera` e `log`, incluindo ID legado. | Consultar somente `runs`. `bin/pista.sh:91-98,561-610` |
| Fechamento, produtor legado suspenso, falha na troca e volta com colisão. | Trocar executor antes da drenagem ou sobrescrever histórico. `bin/pista.sh:784-838` |

Os casos de Docker devem distinguir duas provas: intercalamento determinístico nos dublês e comportamento efetivo do daemon nos pontos de criação, início e término. `CLAUDE.md:165-167`; `bin/tests/test_pista_admissao.sh:597-668`.

### Arquivos e supressões propostas

- `bin/pista.sh` — simplificar admissão, recibo, cancelamento e retenção.
- `bin/pista_roda.sh` — substituir o ciclo atual de lançamento e coleta.
- `bin/tests/test_pista_admissao.sh` — adaptar os casos às propriedades do novo desenho.
- `app/docs/PISTA.md` — registrar o procedimento administrativo e os limites do instrumento. `app/docs/PISTA.md:174-179`.

Retirar as marcas substituídas da seção 3, o mecanismo `--recupera` destacado e a automação de drenagem baseada em `/proc`. `bin/pista.sh:404-434,696-838,843-855`.

### Fila como limite declarado

| Limite | Tratamento |
|---|---|
| Daemon sem resposta e estado inconclusivo | Intervenção operacional com reserva conservada. Liberação somente após prova. `bin/pista.sh:331-335` |
| Limpeza recusada por permissões do host | Informar o passo e conservar a possibilidade de retomada. Permissões reais [nao verificado]. `bin/pista.sh:245-275` |
| Redução de capacidade durante execução | Suspender novas admissões quando a soma não couber. Variação real de capacidade [nao verificado]. `bin/pista.sh:177-184,437-448` |
| Estimativa ponderada, painéis e tratamento explícito de cancelamento pelo cliente | Pouso B e entrega dos painéis. `bin/suite.sh:496-547`; `x_4_backlog.txt:1` |

Qualquer limite que permita excesso de peso, lançamento após cancelamento aceito ou recibo verde sem provas permanece bloqueador pelo PRINCIPIO. `CLAUDE.md:163-167`. [nao verificado]

O rito é RED evidenciado, censo, mutantes, inteira de pouso, verificação e opus final com APROVA-DIFF. Os mutantes entram na cadeia que abre o opus final, conforme o corte vigente. `CLAUDE.md:171-174,306-307`; `app/docs/CORTES.md:720`.

## 5. Perguntas de lei

**0.**

- O PRINCIPIO define quais achados bloqueiam. `CLAUDE.md:163-169`.
- MENOS-E-MAIS determina a simplificação técnica. `CLAUDE.md:175-180`.
- A LEI-AKITA define origem, autoridade, escritor único e escopo literal. `CLAUDE.md:10-34`.
- A PARADA 5 atribui a decisão de implementação ao Code. `.claude/skills/paradas-e-avais/SKILL.md:40-46`.
- O contrato existente determina o comportamento do cancelamento. `app/docs/RELATO-ARQUIVO.md:45752`.

O gatilho literal do LAÇO por repetição do arquivo não ocorreu entre os dois laudos fornecidos. A repetição de falhas na inteira está [nao verificado]. `CLAUDE.md:212-219`.

Impacto em colaboradores e minutos por competência, frequência dos cinco defeitos nas pistas e medidas de disponibilidade e produtividade: [nao verificado]. A medida operacional continua devida pelo aval. `app/docs/CORTES.md:717`; `x_4_backlog.txt:1`.

**Próximo passo:** entregar ao construtor o brief do redesenho, começando pela prova de criação separada do início e pela recuperação do resultado de um container já terminado. São as duas propriedades que eliminam a origem dos estados artificiais da c4. `bin/pista.sh:318-344`; `bin/pista_roda.sh:132-160`.

Nenhum arquivo foi criado, editado ou apagado.

## 18/12 22:30 · sessao 799b15e79b22 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: vermelho | proximo: integrar a resposta do juiz ao motor e ao oráculo, completar os REDs e certificar | onde: app/ponto/juiz_batida.py:233

## 1. Entrega parcial

Construí a primeira parte da fatia 2, correspondente à decisão financeira do intervalo pela ata, quando acompanhada da testemunha temporal necessária. A decisão está dentro do juiz existente, acessível por `periodos_do_dia`. Nenhuma alteração financeira foi ativada nos consumidores. (`app/ponto/juiz_batida.py:233,426,658`)

A obra permanece aberta. O requisito de eliminar as derivações próprias do motor ainda não foi cumprido. (`app/ponto/motor_calculo_v2.py:3068,3530`)

### Arquivos alterados

| Arquivo | Alteração |
|---|---|
| `app/ponto/juiz_batida.py:225` | Resposta explícita de conservação da main, com classe e quantidades financeiras indeterminadas. |
| `app/ponto/juiz_batida.py:233` | Decisão por pausa, cadastro do dia, testemunhas reais, desconto incidente, déficit, abatimento noturno e atribuição. |
| `app/ponto/juiz_batida.py:426` | Extensão compatível da assinatura de `periodos_do_dia` por `contexto_intervalo`. |
| `app/ponto/tests/test_intervalo_nucleo_f2.py:35` | 30 métodos de teste, com relógio congelado. |

A bateria inicial foi escrita antes da implementação da decisão. Acrescentei guardas durante o refinamento, incluindo a compatibilidade da leitura nominal legada. (`app/ponto/tests/test_intervalo_nucleo_f2.py:185,277`)

## 2. Cobertura construída

| Regra | Teste | [nao verificado]
|---|---|
| RED 1 e 2, B1 fixo diurno e noturno | `test_intervalo_nucleo_f2.py:92,100` |
| RED 3 e 4, déficit exato de dois minutos | `test_intervalo_nucleo_f2.py:105,111` |
| RED 7, 8, 13 e 14, interseção da pausa fixa | `test_intervalo_nucleo_f2.py:116,124,154` |
| RED 9, uma ponta sem validação | `test_intervalo_nucleo_f2.py:129` |
| RED 10, duas marcas abaixo do piso | `test_intervalo_nucleo_f2.py:136` |
| RED 11 e 12, duração escalar noturna e jornada curta | `test_intervalo_nucleo_f2.py:144,150` |
| Duas pausas e segundos reais | `test_intervalo_nucleo_f2.py:160` |
| Flag histórica adiada | `test_intervalo_nucleo_f2.py:168` |
| Cadastros diferentes em dias consecutivos | `test_intervalo_nucleo_f2.py:174` |
| Lacunas da distribuição escalar | `test_intervalo_nucleo_f2.py:198,316` |
| Conservação L-084, crédito aberto e destinatário | `test_intervalo_nucleo_f2.py:209` |
| Dispensa, validação e insuficiência da testemunha | `test_intervalo_nucleo_f2.py:222,231,244` |
| SDF exclusivamente por nome, sem reconhecimento cadastral | `test_intervalo_nucleo_f2.py:288` |

Os testes acima exercitam a resposta do juiz. Seus efeitos nas rubricas pagas pelo motor e pelo oráculo permanecem [nao verificado]. [nao verificado]

### Sete casos do laço c71

| Caso | Situação |
|---|---|
| B1a | Releitura v3 integral [nao verificado]. |
| B1b | Pontualidade legada [nao verificado]. |
| B1c | Leitura nominal legada e conservação L-084, `test_intervalo_nucleo_f2.py:277`. Valoração integral pendente. |
| B2 | Contagem de julgamentos produtivos [nao verificado]. |
| B3 | Guarda contra contexto de outro dia, `test_intervalo_nucleo_f2.py:261`. Herança pelo motor pendente. |
| B4 | Respeito à recusa já publicada, `test_intervalo_nucleo_f2.py:253`. Precedência entre duas atas pela porta real pendente. | [nao verificado]
| 90 minutos de HE | Insumos da decisão, `test_intervalo_nucleo_f2.py:269`. HE pelo escritor real pendente. |

## 3. Mapa do motor antes e depois

Os quatro sítios abaixo continuam pendentes de migração.

| Sítio | Antes | Depois |
|---|---|---|
| `motor_calculo_v2.py:2058` | Mínimo aplicável | Idêntico |
| `motor_calculo_v2.py:3068` | Desconto e déficit 12x36 | Idêntico |
| `motor_calculo_v2.py:3530` | Desconto e déficit Comercial | Idêntico |
| `motor_calculo_v2.py:1089` | Abatimento noturno por segmentos | Idêntico |

**Contagem do núcleo no motor: 4 → 4.** O destino exigido pelo corte continua sendo zero derivações próprias da pausa. (`app/docs/CORTES.md:767`)

Outras três derivações identificadas pertencem às demais fatias.

- Crédito aberto, `app/ponto/motor_calculo_v2.py:2838`.
- Pausa interna no Partido, `app/ponto/motor_calculo_v2.py:3205`.
- Déficit dos vãos no Partido, `app/ponto/motor_calculo_v2.py:3286`.

O transporte pelo motor continua pendente em `app/ponto/motor_calculo_v2.py:664,2741`. Os escritores existentes de segmentos, base HE e noturno continuam nas linhas `2087,1987,1114`.

## 4. Quem mais lê

| Função | Leitores identificados |
|---|---|
| `periodos_do_dia` | Motor, `app/ponto/motor_calculo_v2.py:664` |
| | Pareamento, `app/ponto/turnos.py:1645` |
| | Chamados, `app/chamados/juizes.py:1107` |
| | Cadastro × Realidade, `app/escala/services/cadastro_realidade.py:301` |
| | Exportação, `app/folha/export.py:1330` |
| `_decisao_intervalo_da_ata` | `app/ponto/juiz_batida.py:658` |
| `_conservar_intervalo` | `app/ponto/juiz_batida.py:233,460` |

A leitura financeira adicional exige contexto explícito. O retorno legado e `com_intervalo=False` têm guarda de compatibilidade em `app/ponto/tests/test_intervalo_nucleo_f2.py:185`.

LEI-AKITA: origem=ponto/juiz_batida.py::periodos_do_dia, testemunha=DNA do vínculo e batidas apuráveis, RED=ponto/tests/test_intervalo_nucleo_f2.py, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico.

## 5. Mutantes para certificação pelo Code

Os diffs seguintes foram conferidos com `git apply --check` sobre a candidata. A coluna de testes indica a falha esperada por inspeção do código. A morte efetiva dos mutantes permanece [nao verificado]. [nao verificado]

Cada bloco deve ser aplicado individualmente. [nao verificado]

### M01 — B1 retorna desconto zero e déficit nominal

Teste `test_red_01_b1_fixa`, linha 92. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -369,8 +369,8 @@
                 pausa['estado'] = 'DISPENSADA' if pausa['dispensas'] else 'SEM_INSTANTE'
                 return _conservar_intervalo('LAMPADA_ACESA_SEM_INSTANTE', julgadas)
             if not li and not lf:
-                pausa['estado'] = 'B1'
-                pecas = (janela,)
+                pausa['estado'] = 'UMA_PONTA'
+                pecas = ()
             elif li != lf:
                 pausa['estado'] = 'UMA_PONTA'
                 if chaves in contexto['pausas_validadas']:
```

### M02 — Zera déficit até dez minutos

Testes `test_red_03_batida_58_sem_tolerancia` e `test_red_04_batida_58_noturna`, linhas 105 e 111. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -400,6 +400,8 @@
                     return _conservar_intervalo('MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO', julgadas)
                 pausa['devido'] = devido_total if len(pausas) == 1 else n
                 deficit = max(0.0, pausa['devido'] - desconto_base)
+                if deficit <= 10:
+                    deficit = 0.0
                 if deficit > 0 and base <= 240:
                     return _conservar_intervalo('DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA', julgadas)
             noturno = minutos_noturnos_dos_intervalos(e, s, recorte, prorrogacao=prorrogacao)
```

### M03 — Reconhece par abaixo do piso

Teste `test_red_10_piso_do_par_de_dois_minutos`, linha 136. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -380,7 +380,7 @@
                 ini, fim = instantes[a], instantes[z]
                 if ini > fim:
                     return _conservar_intervalo('PONTAS_DA_PAUSA_INVERTIDAS', julgadas)
-                if (fim - ini).total_seconds() < PISO_INTERVALO_SEGUNDOS:
+                if (fim - ini).total_seconds() < 0:
                     pausa['estado'] = 'ABAIXO_PISO'
                     pecas = ()
                 else:
```

### M04 — Uma ponta recebe valoração B1

Teste `test_red_09_uma_ponta_pergunta`, linha 129. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -372,10 +372,10 @@
                 pausa['estado'] = 'B1'
                 pecas = (janela,)
             elif li != lf:
-                pausa['estado'] = 'UMA_PONTA'
+                pausa['estado'] = 'B1'
                 if chaves in contexto['pausas_validadas']:
                     return _conservar_intervalo('VALIDADA_SEM_PAR_APURAVEL', julgadas)
-                pecas = ()
+                pecas = (janela,)
             else:
                 ini, fim = instantes[a], instantes[z]
                 if ini > fim:
```

### M05 — Deduz janela fixa inteira

Testes das linhas 116, 124, 154 e 269. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -388,7 +388,7 @@
                     pecas = ((ini, fim),)
                     pausa['gozo'] = pecas
 
-            recorte = MotorBase._intervalos_na_janela(e, s, pecas)
+            recorte = pecas if pausa['estado'] == 'B1' else MotorBase._intervalos_na_janela(e, s, pecas)
             recorte_base = MotorBase._intervalos_na_janela(e, s_he, recorte)
             desconto = MotorBase._intra_real(recorte)
             desconto_base = MotorBase._intra_real(recorte_base)
```

### M06 — Deduz duração até quatro horas

Teste `test_red_12_duracao_ate_quatro_horas`, linha 150. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -323,7 +323,7 @@
                              devido=nominal, estado='B1', gozo=(), batidas=(), dispensas=(), janela=None,
                              flag_indenizavel=te.intervalo_indenizavel, segmentos=(),
                              desconto=0.0, desconto_base=0.0, deficit=0.0, desconto_noturno=0.0))
-        if bruto > 240:
+        if bruto > 0:
             mista = 0 < n_bruto < bruto
             if s_he != s:
                 outras = ('DURACAO_SEM_DISTRIBUICAO_NOTURNO',) if mista else ()
```

### M07 — Conserva noturno bruto após desconto escalar integralmente noturno

Teste `test_red_11_duracao_inteiramente_noturna_sem_segmento_fabricado`, linha 144. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -333,7 +333,7 @@
             if nominal > bruto:
                 return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', julgadas)
             julgadas[0].update(desconto=float(nominal), desconto_base=float(nominal),
-                               desconto_noturno=float(nominal) if n_bruto == bruto else 0.0)
+                               desconto_noturno=0.0)
     else:
         marcos = celula.dna['marcos']
         if any(bool(marcos.get(a)) != bool(marcos.get(z)) for a, z in CelulaDia.PARES_PAUSA_DNA):
```

### M08 — Permite nova valoração de L-084

Testes das linhas 209 e 277. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -264,9 +264,7 @@
         return _conservar_intervalo('CONTEXTO_INTERVALO_INCOMPLETO')
     if contexto['familia'] not in ('comercial', '12x36'):
         return _conservar_intervalo('FAMILIA_FORA_DA_FATIA_2')
-    if contexto['cadastro_descreve'] is False:
-        return _conservar_intervalo('L084_COM_PAUSA')
-    if contexto['cadastro_descreve'] is not True:
+    if contexto['cadastro_descreve'] is None:
         return _conservar_intervalo('L084_SEM_MARCOS')
     if contexto['destinatario_unico'] is not True:
         return _conservar_intervalo('SEM_DESTINATARIO_UNICO_DA_PAUSA')
```

### M09 — Ativa a flag histórica sem fundamento cadastral

Teste `test_flag_historica_adiada`, linha 168. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -369,8 +369,8 @@
                 pausa['estado'] = 'DISPENSADA' if pausa['dispensas'] else 'SEM_INSTANTE'
                 return _conservar_intervalo('LAMPADA_ACESA_SEM_INSTANTE', julgadas)
             if not li and not lf:
-                pausa['estado'] = 'B1'
-                pecas = (janela,)
+                pausa['estado'] = 'UMA_PONTA' if te.intervalo_indenizavel else 'B1'
+                pecas = () if te.intervalo_indenizavel else (janela,)
             elif li != lf:
                 pausa['estado'] = 'UMA_PONTA'
                 if chaves in contexto['pausas_validadas']:
```

### M10 — Reconhece SDF pelo nome

Teste `test_nome_sdf_sem_cadastro_nao_dispensa_deficit`, linha 288. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -399,7 +399,7 @@
                 if devido_total is None:
                     return _conservar_intervalo('MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO', julgadas)
                 pausa['devido'] = devido_total if len(pausas) == 1 else n
-                deficit = max(0.0, pausa['devido'] - desconto_base)
+                deficit = 0.0 if 'SDF' in te.descricao else max(0.0, pausa['devido'] - desconto_base)
                 if deficit > 0 and base <= 240:
                     return _conservar_intervalo('DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA', julgadas)
             noturno = minutos_noturnos_dos_intervalos(e, s, recorte, prorrogacao=prorrogacao)
```

### M11 — Trunca segundos reais

Teste `test_duas_pausas_e_segundos_reais`, linha 160. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -385,7 +385,7 @@
                     pecas = ()
                 else:
                     pausa['estado'] = 'BATIDA'
-                    pecas = ((ini, fim),)
+                    pecas = ((ini.replace(second=0, microsecond=0), fim.replace(second=0, microsecond=0)),)
                     pausa['gozo'] = pecas
 
             recorte = MotorBase._intervalos_na_janela(e, s, pecas)
```

### M12 — Ignora a segunda pausa

Testes das linhas 160 e 185. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -349,7 +349,7 @@
             else:
                 devido_total = None
 
-        for chaves, par in zip(CelulaDia.PARES_PAUSA_DNA, pausas):
+        for chaves, par in zip(CelulaDia.PARES_PAUSA_DNA, pausas[:1]):
             a, z = chaves
             pi, pf = por_chave[a], por_chave[z]
             n, _ = intervalo_cadastrado(te, dia=celula.data, cadastro=True, pausas=(par,))
```

### M13 — Substitui o DNA do dia pelos horários escalares

Teste `test_dias_consecutivos_cadastro_do_dna`, linha 174. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -353,7 +353,8 @@
             a, z = chaves
             pi, pf = por_chave[a], por_chave[z]
             n, _ = intervalo_cadastrado(te, dia=celula.data, cadastro=True, pausas=(par,))
-            janela = (localizar(pi['instante_marco']), localizar(pf['instante_marco']))
+            janela = (localizar(pi['instante_marco']).replace(hour=te.hora_inicio_intervalo.hour, minute=te.hora_inicio_intervalo.minute),
+                      localizar(pf['instante_marco']).replace(hour=te.hora_fim_intervalo.hour, minute=te.hora_fim_intervalo.minute))
             pausa = dict(chaves=chaves, modo='fixo', fonte=fonte, nominal=n, devido=n,
                          flag_indenizavel=te.intervalo_indenizavel, janela=janela,
                          batidas=tuple((k, instantes[k]) for k in chaves if k in instantes),
```

### M14 — Escolhe distribuição da duração mista

Testes das linhas 198 e 316. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -325,11 +325,6 @@
                              desconto=0.0, desconto_base=0.0, deficit=0.0, desconto_noturno=0.0))
         if bruto > 240:
             mista = 0 < n_bruto < bruto
-            if s_he != s:
-                outras = ('DURACAO_SEM_DISTRIBUICAO_NOTURNO',) if mista else ()
-                return _conservar_intervalo('DURACAO_SEM_DISTRIBUICAO_BASE_HE', julgadas, outras_classes=outras)
-            if mista:
-                return _conservar_intervalo('DURACAO_SEM_DISTRIBUICAO_NOTURNO', julgadas)
             if nominal > bruto:
                 return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', julgadas)
             julgadas[0].update(desconto=float(nominal), desconto_base=float(nominal),
```

### M15 — Oculta crédito aberto e destinatário indeterminado

Teste `test_guardas_l084_aberto_e_destinatario`, linha 209. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -255,9 +255,7 @@
     if (contexto['dia'], contexto['colaborador_id'], contexto['vinculo_id']) != (
             celula.data, celula.colaborador_id, vinculo.pk):
         return _conservar_intervalo('CONTEXTO_DE_OUTRA_JORNADA')
-    if contexto['jornada_aberta'] is True:
-        return _conservar_intervalo('CREDITO_FATIA_4')
-    if (contexto['jornada_aberta'] is not False
+    if (contexto['jornada_aberta'] not in (True, False)
             or contexto['batidas'] is None
             or contexto['pausas_validadas'] is None
             or contexto['prorrogacao_pos5h'] not in (True, False)):
@@ -268,8 +266,6 @@
         return _conservar_intervalo('L084_COM_PAUSA')
     if contexto['cadastro_descreve'] is not True:
         return _conservar_intervalo('L084_SEM_MARCOS')
-    if contexto['destinatario_unico'] is not True:
-        return _conservar_intervalo('SEM_DESTINATARIO_UNICO_DA_PAUSA')
     if fora['em_aberto'] or fora['desalinhado'] or fora['orfas']:
         return _conservar_intervalo('ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA')
 
```

### M16 — Converte dispensa em lâmpada apagada

Teste `test_dispensa_sem_instante`, linha 222. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -362,7 +362,7 @@
             julgadas.append(pausa)
             if janela[0] >= janela[1]:
                 return _conservar_intervalo('PONTAS_DA_PAUSA_CADASTRADA_INVERTIDAS', julgadas)
-            li, lf = pi['acesa'], pf['acesa']
+            li, lf = bool(pi['acesa'] and a in instantes), bool(pf['acesa'] and z in instantes)
             if li not in (True, False) or lf not in (True, False):
                 return _conservar_intervalo('LAMPADA_SEM_ESTADO_LAVRADO', julgadas)
             if (li and a not in instantes) or (lf and z not in instantes):
```

### M17 — Ignora validação sem par apurável

Teste `test_uma_ponta_validada_sem_par`, linha 231. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -373,8 +373,6 @@
                 pecas = (janela,)
             elif li != lf:
                 pausa['estado'] = 'UMA_PONTA'
-                if chaves in contexto['pausas_validadas']:
-                    return _conservar_intervalo('VALIDADA_SEM_PAR_APURAVEL', julgadas)
                 pecas = ()
             else:
                 ini, fim = instantes[a], instantes[z]
```

### M18 — Substitui ausência de modo e pausa positiva por uma resposta presumida

Teste `test_dna_sem_modo_ou_sem_pausa_positiva`, linha 237. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -276,13 +276,11 @@
     te = vinculo.tipo_escala
     livre = celula.dna.get('intervalo_livre')
     if livre is not True and livre is not False:
-        return _conservar_intervalo('DNA_SEM_MODO_DE_INTERVALO')
+        livre = te._intervalo_livre()
     if livre and pausas:
         return _conservar_intervalo('MODO_DURACAO_COM_MARCOS_FIXOS')
     nominal, fonte = intervalo_cadastrado(te, dia=celula.data, cadastro=True,
                                          pausas=None if livre else pausas)
-    if nominal <= 0:
-        return _conservar_intervalo('SEM_PAUSA_POSITIVA_DECLARADA')
 
     # As luzes identificam os papéis. A batida apurável fornece o timestamp,
     # inclusive segundos. Mais de uma batida no minuto impede a atribuição.
```

### M19 — Admite testemunha ambígua ou incompleta

Teste `test_ata_exige_testemunha_univoca_e_integral`, linha 244. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -293,7 +293,7 @@
             continue
         minuto = localizar(papel['instante_luz'])
         candidatos = [t for t in raw if t.replace(second=0, microsecond

[truncado em 20000 de 28282 caracteres]

## 18/12 22:30 · sessao 60f58b70ff55 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code certificar REDs e mutantes e obter ! de Ronald | onde: app/ponto/motor_calculo_v2.py:2663

## 1. Construção

Alterado [test_teto_vira_aviso.py](/home/ronald/wt-codex-motor-le-o-turno-222045/app/ponto/tests/test_teto_vira_aviso.py:131).

- BASE conferida pelo HEAD informado.
- Análise sintática e `git diff --check` passaram.
- Ambos os mutantes passaram em `git apply --check`.
- Execução dos testes e morte dos mutantes [nao verificado]. [nao verificado]

Relato completo salvo em [r.md](/tmp/tmp.YLlqNGLbEo/r.md).

## 2. Gabaritos pela regra

### Col879

A fixture usa horários representativos, pois os horários completos e o cadastro original estão [nao verificado].

- Primeiro turno de 19:55 a 05:00, com 545 − 5 recusados − 60 gozados = 480 min trabalhados.
- Segundo turno de 08:00 a 05:27 do dia seguinte, com 1.287 min trabalhados.
- Vão de 180 min. Ambos pertencem ao dia 16.
- Recusa de 5 min no dia 16 e autorização de 747 min no dia 17, gravadas pelas portas reais.

Referências `app/ponto/tests/test_teto_vira_aviso.py:571-633`, `app/docs/LEIS.md:117-119`.

| Rubrica em minutos | Devido em 16/10 |
|---|---:|
| Trabalhadas | 1.767 |
| Noturnas legais | 891,428571 |
| HE50 | 0 |
| HE100 | 0 |
| HE50 noturna | 0 |
| HE100 noturna | 0 |
| HE100 feriado/dobra | 0 |
| Intrajornada indenizada | 0 |
| Previsto | 480 |

Noturnas pela conta `(360 + 420) × 60 / 52,5`. A base de HE do segundo par é zero. Todas as rubricas são cobradas em `app/ponto/tests/test_teto_vira_aviso.py:622-633`.

O valor da pendência reapurada e a incidência dos 4,622 min citados em x_1 continuam [nao verificado]. Ficaram fora das asserções.

### Pertença dos pares seguintes

| Caso | Vão | Dia dos pares | Realizado |
|---|---:|---|---|
| Diurno | 30 min | D / D | 1.050 em D |
| Sem marcos | 30 min | D / D | 1.050 em D |
| Marcos iguais | 30 min | D / D | 1.050 em D |
| D+2 | 1.470 min | D / D+2 | 870 em D e 180 em D+2 |

Identidades, durações individuais de 870 e 180 min e dia financeiro conferidos pelo teste. (`app/ponto/tests/test_teto_vira_aviso.py:521-569`)

### N9 e dobra

As expectativas existentes estão de acordo com o gabarito pedido. (`app/ponto/tests/test_teto_vira_aviso.py:707-714,762-826`)

| Caso | Trabalhadas | Intra | HE devida |
|---|---:|---:|---:|
| Janela desligada | 780 | 60 | 0 |
| Vigência None | 780 | 60 | 0 |
| Vigência futura | 780 | 60 | 0 |
| Saída desligada | 540 | 60 | 0 |
| L-084 integral | 1.320 | 60 | 0 |
| Dobra pelo ciclo | — | 60 | 432 HE100 feriado |

A dobra conserva a conta 492 − 60 = 432.

## 3. Vermelhos previstos na BASE

Previsões por leitura. Execução [nao verificado].

| Caso | Asserção no teste | Causa na BASE | [nao verificado]
|---|---|---|
| Col879, pertença | `:610` | `turnos.py:293-317` |
| Col879, HE total, HE50/100 e noturnas | `:632` | `motor_calculo_v2.py:1719,1837,2663-2693,3147-3162` |
| Col879, intra e base da cauda | `:632-633` | `motor_calculo_v2.py:1928-1948,3054-3099` |
| x2 diurno | `:548` | `turnos.py:293-317` |
| x2 sem marcos | `:548` | `turnos.py:293-317` |
| x2 marcos iguais | `:548` | `turnos.py:293-317` |
| N9 janela desligada | `:773` | `motor_calculo_v2.py:1562,3147-3162` |
| N9 vigência None | `:785` | `motor_calculo_v2.py:1565-1567,3147-3162` |
| N9 vigência futura | `:785` | `motor_calculo_v2.py:1565-1567,3147-3162` |
| N9 saída desligada | `:794` | `motor_calculo_v2.py:1928-1929,3147-3162` |
| N9 L-084 integral | `:826` | `motor_calculo_v2.py:1743-1758,3147-3162` |

As linhas da segunda coluna pertencem a `app/ponto/tests/test_teto_vira_aviso.py`.

As contas dos contraexemplos financeiros são:

- Col879: 1287 − (480 + 60) = 747, repartidos em 120 HE50 e 627 HE100.
- Janela desligada e ambos os casos sem vigência: 780 − 492 = 288, repartidos em 120/168.
- Saída desligada: 780 − 240 − 492 = 48 HE50.
- L-084 integral: 1320 − 492 = 828, repartidos em 120/708.

Referências `app/ponto/motor_calculo_v2.py:3054-3099,3147-3162`.

## 4. Mutantes sobreviventes

### `r_sem_l084`

Novo teste em `app/ponto/tests/test_teto_vira_aviso.py:131-154`.

- 13:00–10:00 = 1.260 min. Distâncias de 510 e 258 min. A L-084 permite o fechamento ordinário, C9 vazio e nenhuma declaração.
- Controle 18:30–10:00 = 930 min. Distâncias de 180 e 258 min. O teto de 732 produz aviso de 198 min.

O mutante faz surgir C9 no primeiro subcaso. Morte prevista na asserção de C9 vazio.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1243,12 +1243,6 @@
     def _teto_do_fecho(marcos, entrada, saida):
         # O teto do dia cede ao envelope de 26 h quando a L-084 se aplica.
         teto, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
-        if marcos and marcos[0] and marcos[1]:
-            from ponto.motor_calculo_v2 import MotorBase as _MB
-            de = _dist_marco(entrada.timestamp, [marcos[0]])
-            ds = _dist_marco(saida.timestamp, [marcos[1]])
-            if de > _MB.CADASTRO_NAO_DESCREVE_MIN and ds > _MB.CADASTRO_NAO_DESCREVE_MIN:
-                return ENVELOPE_FECHO_SEGUNDOS, False
         return teto, do_dia
 
     def _vespera(c, saida=None):
```

### `sem_excesso`

Novo teste em `app/ponto/tests/test_teto_vira_aviso.py:156-179`.

O vão de 390 min supera o teto civil de 360 e cabe no teto da véspera de 960. O teste cobra o carimbo de separado **antes** da chamada real a O68b. Depois da recuperação, exige o par fechado na véspera, 390 min realizados e C9 vazio. [nao verificado]

O mutante suprime esse carimbo, fazendo falhar a asserção em `:168`, mesmo com a recuperação final preservada.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1461,9 +1461,6 @@
                         separado = (_m_fecho, _teto_fecho) if _excesso_do_dia else None
                         pendentes.append((cur["entrada"], b, _dia_fecho, _m_jornada,
                                           _teto_jornada, _vao_fecho, separado))
-                    elif _excesso_do_dia:
-                        _declara_excesso_do_teto(cur["entrada"], b, _m_fecho, _teto_fecho,
-                                                _vao_fecho, PAR_SEPARADO_PELO_TETO)
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     cur = None
```

Aplicabilidade dos dois diffs conferida. Execução na BASE e morte dos mutantes [nao verificado].

## 5. Menor cura, somente em leitura

1. **Juiz.** Resolver a pertença pelo predecessor fechado após O68b, O95 e efetivação dos pendentes, aproveitando a autoridade única de vão estabelecida pelo QUATRO-B. (`app/ponto/turnos.py:1515-1545`, `app/docs/PROMPTS.md:3497`)
2. **Motor.** Consumir a pertença final do juiz no mapa usado pela janela, decisão de HE, previsto e publicação financeira. (`app/ponto/motor_calculo_v2.py:1039-1054,2657-2693,2744`)
3. **L-084.** Aplicar a autoridade às pontas cruas do dia inteiro quando disponíveis. O retorno antecipado pela L-084 individual impede essa resposta no segundo par. (`app/ponto/motor_calculo_v2.py:1743-1809`)
4. **N9.** Consultar a decisão do dia antes de escrever HE extraordinária originada pelo fecho com aviso, preservando trabalhadas, intra devida e dobra pelo ciclo. (`app/ponto/motor_calculo_v2.py:1562-1592,1820-1837,3108-3162`)

### Achado na revisão dos controles vizinhos

A aplicação da herança única também exige alinhar expectativas antigas, preservando os pares físicos.

| Controle | Resposta pela regra | Asserção antiga |
|---|---|---|
| N8 pausa deslocada | 930 em D | `:293-296` |
| Pausa deslocada pela porta | 1.560 em D | `:650-653` |
| Pendentes por identidade | 1.050 no dia do predecessor | `:376-379` |
| Véspera, vão de 210 min | 420 em D | `:198-209` |
| V1/V2 com predecessor recuperado | 540 em D | `:219-239` |
| Teto civil com O68b | 600 na véspera | `:670-679` |

Referências em `app/ponto/tests/test_teto_vira_aviso.py` e `app/docs/PROMPTS.md:3497`.

Essas expectativas estão fora das janelas de escrita dos testes existentes do censo fechado. Foram preservadas nesta volta. Para todos os controles ficarem verdes, a cura precisará alinhar essas asserções pela mesma lei. [nao verificado]

LEI-AKITA: origem=ponto/turnos.py (dia do par) e motor_calculo_v2.py (decisao pelo dia), testemunha=turnos_do_colab, RED=test_teto_vira_aviso, quem-mais-le=censo do brief, juizes novos=0, padrao=juiz unico.

**Pendente:** certificação pelo Code e opus, cura autorizada do motor e do juiz e DIFF financeiro das competências 10, 11 e 12 [nao verificado].

## 18/12 22:29 · sessao f75c70b08277 · UI-GAVETA-ESCRITOR-UNICO · leitura · origem=Code

RESUMO: achado | proximo: medir impacto antes de abrir a obra | onde: app/templates/core/_drawer_generico.html:12-39

**1. JÁ FAZ? Não.** A cópia ainda permite que respostas superadas escrevam na gaveta vigente. A cura x_3 continua necessária. `app/templates/core/_drawer_generico.html:12-39,74-79`

**Holerites — existe sequência de cliques pelo código:**

1. Abrir o quadrinho A, fechar antes da resposta e abrir B. Receber B primeiro e A depois. O título permanece B enquanto o formulário passa a ser A. `app/templates/holerite/_quadrinho_celula.html:17` `app/templates/core/_drawer_generico.html:12-39`
2. Analisar o PDF de A. O formulário interno é substituído pela prévia, cujo cabeçalho omite a empresa. `app/templates/holerite/_drawer_modo_lote.html:9-19` `app/templates/holerite/_lote_progresso.html:35-49`
3. Publicar envia `lote_id` de A. A porta verifica permissão, existência e publicação anterior. O job processa o arquivo e a competência de A, identificando a empresa pelo CNPJ impresso. Nenhuma dessas conferências compara a empresa exibida na gaveta. `app/templates/holerite/_lote_progresso.html:119-127` `app/holerite/views.py:1672-1676,1700-1713` `app/holerite/management/commands/processar_lote_holerite.py:86-94` `app/holerite/motor.py:490-511`

Outras portas:

- **Histórico +Lote:** análise atrasada escreve no corpo global após fechar e reabrir. O título é genérico. `app/templates/holerite/historico_lotes.html:7` `app/templates/holerite/_lote_drawer.html:19`
- **Erro da matriz:** devolve o formulário com alvo global. Alcance desse retorno por clique normal [nao verificado]. `app/holerite/views.py:1584-1593,1716-1718`
- **Postos:** o POST grava a operação em A e pode reinjetar seu painel enquanto B está selecionado. `app/colaboradores/views.py:693-746` `app/templates/colaboradores/postos.html:62-65,94-101`
- **Folha:** trocar o trio mantém o Raio-X anterior aberto. `app/templates/folha/index.html:25-33,84-117`

Reprodução executada e ocorrência em produção [nao verificado].

**2. QUANTO AFETA?** Universo de usuários autorizados, lotes, titulares dos holerites e vínculos alcançados pelas portas. Quantidade afetada [nao verificado]. `app/holerite/views.py:1671-1676,1724-1735` `app/colaboradores/views.py:693-746`

**Sonda somente leitura proposta:** por tenant e competência, cruzar requisições temporalmente sobrepostas do mesmo usuário com auditoria de publicação e históricos de vínculo. Emitir exclusivamente contagens de candidatos, lotes, colaboradores distintos, dias, documentos publicados e vistos, com cobertura temporal. `app/gunicorn.conf.py:48-49,83` `app/holerite/management/commands/processar_lote_holerite.py:149-155` `app/colaboradores/models.py:548-589`

A trilha disponível no código carece da identidade da abertura e empresa exibida. Confirmação causal dos candidatos [nao verificado]. `app/gunicorn.conf.py:48-49` `app/holerite/views.py:1664-1668`

**3. CABE NA ORIGEM? Sim.** Aplicar x_3, fechar na troca do recorte e fazer todo escritor respeitar a mesma identidade de abertura, inclusive alvos HTMX, retornos de erro e callbacks. Razão social na prévia ajuda a detectar a divergência, mas o botão continuaria publicando pelo ID antigo. `app/templates/core/_drawer_generico.html:12-39` `app/templates/folha/index.html:84-117` `app/templates/holerite/_lote_progresso.html:119-127`

### Mapa da candidata a obra

As duas cascas compartilham `_drawer_generico.html`. `app/templates/base.html:403` `app/templates/base_app.html:154`

| Escritores e arquivos a tocar | Sítio |
|---|---|
| Autoridade comum, abertura e fechamento | `app/templates/core/_drawer_generico.html:12-39,74-79` |
| Folha, troca do recorte | `app/templates/folha/index.html:84-117` |
| Postos, reinjeção | `app/templates/colaboradores/postos.html:94-101` |
| Holerites, formulários, progresso e erro | `app/templates/holerite/_lote_drawer.html:19`, `_drawer_modo_lote.html:13-19`, `_lote_progresso.html:7-9,119-127`, `app/holerite/views.py:1584-1593` |
| Mapas, abertura e callbacks | `app/static/js/geo-colab-map.js:33-89`, `app/templates/chamados/fio_colaborador.html:311-337`, `app/templates/chamados/painel_gestao.html:605-643` |
| Arquivados, reinjeção | `app/templates/chamados/partials/_busca_arquivados.html:64-72`, `_meus_arquivados.html:45-52` — ativação normal [nao verificado] |

Leitores da autoridade incluem calendário, restauração de posição, eventos de conteúdo e popover. `app/templates/core/_drawer_generico.html:98-184` `app/templates/core/_posicao_volta.html:144-164` `app/static/js/popover-acao.js:40,174`

**RED:** preservar os casos de x_3 e acrescentar troca de trio pendente/carregado, POST A após abertura B em Postos, quadrinhos A/B e publicação efetiva em banco de teste, histórico reaberto, mapas e arquivados nas duas cascas. `app/templates/folha/index.html:84-117` `app/templates/colaboradores/postos.html:94-101` `app/templates/holerite/_lote_drawer.html:19` `app/static/js/geo-colab-map.js:33-89`

**Obra viva cruzando sítio:** UI-SETAS-CLASSE, fatia aberta de Fechamento → Folha. Há também o achado TELA-PREFIXO-SEM-GUARDA na gaveta genérica. `app/docs/BACKLOG.md:3380,1106`

**Mão única:** juiz executado sobre os caminhos propostos, rc 1 por `app/templates/folha/index.html`. `bin/mao_unica.py:240-292,343-350`

**Leis suficientes:** L-001, L-002, L-003 e L-007, origem, autoridade, medida e escritor único. O corte de impacto exige medir antes de decidir. `app/docs/LEIS.md:59-65` `app/docs/CORTES.md:717`

**Veredito:** candidata estrutural com risco grave. A entrada como obra ainda depende da resposta 2, conforme o corte Ronald. `CLAUDE.md:233-238`

**Perguntas de lei: 0.** Juízes novos: 0. Padrão Single Writer Principle. `CLAUDE.md:26-28,193-202` `app/docs/GLOSSARIO.md:512`

Identidade Git independente do hash [nao verificado].

## 18/12 22:29 · sessao b0e45e9111fa · - · - · origem=Ronald (tmux)

**Universo e medida faltante:** usuários autorizados às gavetas de Folha, Postos e Holerites, incluindo lotes, colaboradores e vínculos alcançados. Ocorrência e dimensão em produção [nao verificado]. `app/holerite/views.py:1671-1676,1724-1735`, `app/colaboradores/views.py:693-746`.

**Sonda somente leitura:** por schema e período disponível, exclusivamente por agregação:

- Ler `access-ui.log*`, contar usuários e requisições por porta, identificar intervalos HTTP sobrepostos entre duas aberturas distintas do mesmo usuário.
- Cruzar candidatos com eventos `lote_holerite_job`, `lote_holerite_publicado` e históricos de vínculo/desvínculo. Contar lotes, holerites, colaboradores distintos, avisados, vistos e assinados.
- Emitir somente contagens por competência, estado e porta, incluindo cobertura temporal. `app/gunicorn.conf.py:48-49,83`, `app/core/portas_da_tela.py:109-125`, `app/holerite/management/commands/processar_lote_holerite.py:149-155`, `app/holerite/models.py:103-176`, `app/colaboradores/models.py:548-589`.

O log disponível registra rota, duração e usuário, sem identidade da abertura ou empresa exibida. A auditoria do job atribui o ator ao criador do lote. A publicação sobrescreve `empresa` e `detalhe` do lote, inclusive a empresa esperada. Assim, a sonda produz candidatos. Número de publicações efetivamente autorizadas sob empresa divergente [nao verificado]. `app/gunicorn.conf.py:48-49`, `app/holerite/views.py:1664-1668,1724-1729`, `app/holerite/motor.py:423-433`.

## 18/12 22:29 · sessao 330cc153e9ff · - · - · origem=Ronald (tmux)

**Há sequência de cliques capaz de publicar A sob título B:** abrir quadrinho A, fechar antes da resposta, abrir B e receber o GET de A por último. O código atual injeta A sem alterar o título B. Analisar o PDF A substitui o formulário interno pela prévia, que omite a razão social. O botão envia `lote_id` de A. `app/templates/holerite/_quadrinho_celula.html:17`, `app/templates/core/_drawer_generico.html:12-39,74-79`, `app/templates/holerite/_drawer_modo_lote.html:9-19`, `app/templates/holerite/_lote_progresso.html:35-49,119-127`

A publicação verifica permissão, existência e estado já publicado. A conferência de CNPJ esperado ocorre na análise. O job publica o arquivo e competência de A, atribuindo os documentos conforme o CNPJ impresso. Reprodução executada [nao verificado]. `app/holerite/views.py:1672-1676,1700-1713`, `app/holerite/management/commands/processar_lote_holerite.py:86-94,108-122`, `app/holerite/motor.py:490-511`

O histórico mantém escritor global concorrente. A porta de erro da matriz devolve esse formulário global. Seu alcance por clique comum [nao verificado], pois o arquivo é obrigatório e o teste existente realiza POST direto. `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/_lote_drawer.html:19`, `app/holerite/views.py:1584-1593,1714-1716`, `app/templates/holerite/_drawer_modo_lote.html:30`, `app/holerite/tests/test_drawer_erro.py:24-28`

**Cura:** x_3 mais vincular toda escrita, swap, polling e retorno de erro à identidade vigente. Preservar o recorte nos erros da matriz. A razão social na prévia permite perceber a divergência, mas o POST continua selecionando pelo ID. `app/templates/holerite/_lote_progresso.html:7-9,119-127`, `app/holerite/views.py:1700-1713`

## 18/12 22:28 · sessao 7d2ee756ac8f · - · - · origem=Ronald (tmux)

**A classe existe na cópia.** O corpo persistente recebe diretamente respostas antigas, inclusive erros, sem testemunha da abertura. Ambas as cascas incluem a autoridade comum. `app/templates/core/_drawer_generico.html:12-39,74-86`; `app/templates/base.html:403`; `app/templates/base_app.html:154`.

- **Folha:** Raio-X captura o trio, mas os três seletores apenas atualizam a prévia. Fechar e invalidar a abertura ao mudar o trio. `app/templates/folha/index.html:25-33,84-117`.
- **Postos:** linha B fica ativa, enquanto o POST anterior pode reinjetar o painel A. O POST realmente grava vínculo/desvínculo e retorna o painel daquele posto. `app/templates/colaboradores/postos.html:62-65,94-101,129-136`; `app/colaboradores/views.py:650-667,693-744`.
- **Mapas:** três aberturas escrevem título e corpo diretamente. Também há callbacks que utilizam IDs ou instâncias globais. Migrar abertura e callbacks para a identidade comum. `app/templates/chamados/fio_colaborador.html:311-337`; `app/templates/chamados/painel_gestao.html:605-643`; `app/static/js/geo-colab-map.js:33-89`.
- **Arquivados:** buscas reinjetam respostas no corpo global. A ativação dos scripts inline no fluxo inicial permanece [nao verificado]. `app/templates/chamados/partials/_busca_arquivados.html:22,64-72`; `app/templates/chamados/partials/_meus_arquivados.html:19,45-52`.
- **Leitores:** restauração do calendário, eventos de conteúdo e posição, popover. Abas internas capturam contêiner próprio. `app/templates/core/_drawer_generico.html:98-120,129-184`; `app/templates/core/_posicao_volta.html:144-164`; `app/static/js/popover-acao.js:40,174`.

**Menor cura proposta:** aplicar x₃, centralizar abertura e escrita protegida, prender alvos HTMX à abertura de origem e fechar na troca do trio. O padrão de alvo interno já existe. `app/templates/chamados/partials/_lote_preview.html:21`; `app/templates/holerite/_lote_progresso.html:120-121`.

RED com respostas adversariais, POST efetivo no banco de teste em Postos, troca de recorte pendente e carregado, mapa entre duas aberturas, busca arquivada nas duas cascas. Execução dessas provas [nao verificado]. [nao verificado]

## 18/12 22:28 · sessao da473958f000 · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | proximo: corrigir termino, lancamento e recuperacao | onde: bin/pista.sh:318

## BLOQUEIO

### B1. Uma suíte concluída ainda pode virar cancelada [nao verificado]

**Parcialmente corrigido.** A persistência de `resultado` protege o rc contra falhas posteriores de inspect, remoção e limpeza. Resta um intercalamento anterior à coleta. `bin/pista.sh:277-316`

1. A suíte termina e o container fica em estado `exited`. [nao verificado]
2. O executor morre antes de gravar `coleta`.
3. A recuperação encontra o container terminado, mas não consulta seu resultado porque falta a marca `coleta`.
4. Remove o container, limpa os bancos e publica 130.
   
Esse caminho decorre de `bin/pista_roda.sh:151-160` e `bin/pista.sh:318-358,369-383`.

O cancelamento explícito também pode destruir o resultado de um container já terminado, pois grava `cancelando` antes de consultar seu estado. `bin/pista.sh:670-672`

**Correção mínima:** recuperar o resultado de todo container comprovadamente terminado antes de decidir seu cancelamento. Acrescentar RED com morte entre o término da suíte e a gravação de `coleta`. [nao verificado]

### B2. Uma falha definitiva de lançamento pode prender a pista indefinidamente

A cura de F1 introduziu uma condição sem saída.

O executor grava `lancamento`, mas qualquer retorno não zero de `docker run` vira lançamento inconclusivo. Mesmo quando o Docker rejeita definitivamente o comando e nenhuma criação acontece, a recuperação exige que apareça um container para prosseguir. `bin/pista_roda.sh:136-149`, `bin/pista.sh:331-335`

O peso permanece reservado, o cancela sempre falha e a FIFO pode ficar permanentemente parada. O selo atual só exercita a variante em que o container aparece posteriormente. `bin/tests/test_pista_admissao.sh:634-655`

Inclusive uma interrupção do executor entre a gravação de `lancamento` e a chamada ao Docker produz essa condição.

**Correção mínima:** distinguir rejeição definitiva, lançamento ainda em processamento e lançamento comprovadamente concluído. Garantir resolução recuperável de cada estado.

### B3. Uma operação por job pode nunca liberar suas travas

A preparação executa SSH, inspeção de imagem, carga, consulta ao PostgreSQL e Git sem timeout, transmitindo aos subprocessos os descritores de `.operacao` e `.prepara`. `bin/pista_roda.sh:38-44,53-95`

Se um desses subprocessos permanecer bloqueado:

- A morte do executor pode deixar ambas as travas ocupadas.
- A recuperação automática pula o job.
- O cancelamento explícito espera indefinidamente.
- Outros executores podem reservar peso e ficar esperando `.prepara`.

`bin/pista.sh:404-425,660-661`, `bin/pista_roda.sh:116-128`

**Correção mínima:** estabelecer prazo e encerramento verificável para as operações de preparação, inclusive seus descendentes. Cobrir morte do executor durante `git worktree add` e durante a transferência da imagem.

### B4. O cancelamento ainda permite lançamento posterior ao pedido

Intercalamento diretamente reproduzível pela porta:

1. O executor grava `lancamento` e é suspenso antes de chamar Docker.
2. `cancela` registra o pedido, mas deixa de gravar `cancelando` justamente porque existe `lancamento`.
3. O executor volta a executar e cria o container.
4. Somente depois o cancela adquire `.operacao`.

`bin/pista_roda.sh:132-149`, `bin/pista.sh:652-672`

Isso contraria a decisão 12. O selo de cancelamento anterior ao lançamento suspende a preparação em um ponto anterior a essa janela. `bin/tests/test_pista_admissao.sh:519-554,657-668`

**Correção mínima:** coordenar a autorização efetiva de lançamento com a publicação do cancelamento e resolver separadamente operações já recebidas pelo daemon.

### B5. A coleta do log perdeu tratamento de falhas

O predecessor capturava diretamente stdout e stderr do `docker run`. O novo executor chama `docker logs -f`, ignora seu retorno e prossegue para publicar o resultado. `x_7_roda_atual.sh:58-64`, `bin/pista_roda.sh:151-160`

Uma falha de coleta pode produzir rc 0 com log incompleto, impedindo a certificação de uma suíte realmente verde. `bin/pista.sh:308-316`, `bin/pista_certifica.sh:48-111`

**Correção mínima:** comprovar a coleta íntegra antes de remover a fonte do log, permitindo nova coleta quando houver falha.

## FILA

1. **Retenção e resposta do cancela.** Entre `conclui_limpeza` e a impressão da resposta, outro arquivador pode mover a pasta. O cancela lê o caminho antigo e imprime `ja terminou rc=` vazio. Uma morte depois de publicar rc e antes de arquivar também deixa recibo terminal fora da retenção até outro `estado`. Capturar o rc sob exclusão e assegurar retomada da retenção. `bin/pista.sh:369-383,457-483,672-675`

2. **Permissões da cópia e helper órfão.** O cancelamento depende de remoção pelo usuário do host. O predecessor usava o container auxiliar para remover arquivos produzidos pela suíte. Se a remoção pelo host for permanentemente recusada, repetir cancela conserva a reserva. O helper normal também pode exceder o timeout sem comprovação de sua saída no daemon. Permissões e comportamento efetivos nas pistas [nao verificado]. `x_7_roda_atual.sh:71-73`, `bin/pista.sh:245-275`

3. **Capacidade variável e recuperação repetida.** Uma capacidade reduzida depois do `nproc` pode invalidar a admissão. Um peso já aceito pode tornar-se impossível e segurar a fila. Recuperadores também são relançados a cada consulta elegível, sem intervalo próprio de repetição. Tratar mudanças de capacidade e limitar novas tentativas por job. `bin/pista.sh:177-184,404-448`, `bin/pista_roda.sh:115-123`

4. **Consumidores do pouso B.** O cliente atual aceita a gramática ampliada, mas continua decidindo por duas vagas e desconhece o cancelamento. A adaptação pertence ao pouso B. `bin/suite.sh:501-547,685-748`

5. **Drenagem.** A identificação por `/proc` continua sujeita a mudanças entre observações e considera somente processos do UID do instalador. Executar a instalação com outro UID e o HOME da pista pode deixar produtores legados invisíveis. A configuração administrativa real [nao verificado]. Exigir a identidade correta e comprovar a barreira com o predecessor real. `bin/pista.sh:696-781`

6. **Selo.** Ainda há lacunas de intercalamento, prazos curtos e identificação inicial por PID, detalhadas abaixo. `bin/tests/test_pista_admissao.sh:203-239,597-655`

7. **Auditoria.** Uma morte depois da trilha de conclusão e antes da publicação do rc permite repetir o registro de conclusão. Tornar a conclusão auditável idempotente. A identidade individual do solicitante SSH [nao verificado]. `bin/pista.sh:362-383,633`

## 0. Reavaliação do laudo anterior

| Achado de x_9 | Situação | Evidência |
|---|---|---|
| B1 — resultado convertido em cancelamento | Parcial | Resultado persistido, mas resta a janela anterior à coleta. `bin/pista.sh:277-344` |
| B2 — Docker sob admissão | Fechou | Operações demoradas passaram à exclusão por job. `bin/pista_roda.sh:126-160` |
| B3 — espera legada impede recuperação | Fechou | Produtores são drenados antes de aguardar os leitores. `bin/pista.sh:735-781` |
| B4 — cópias abandonadas | Parcial | Remoção e retomada implementadas. Garantia dependente das permissões do host. `bin/pista.sh:245-275` |
| F1 — lançamento inconclusivo | Parcial | Conserva a reserva, mas pode conservá-la para sempre. `bin/pista.sh:331-335` |
| F2 — progresso da fila | Parcial | `nproc` ganhou timeout. Preparação continua sem prazo. `bin/pista.sh:177-184`, `bin/pista_roda.sh:38-95` |
| F3 — retenção na recuperação | Parcial | Recuperação chama arquivamento. Persistem as janelas descritas na fila 1. `bin/pista.sh:427-434,672-675` |
| F4 — consumidores | Parcial | Compatibilidade sintática comprovada por leitura. Semântica pendente do B. `bin/suite.sh:501-547,685-748` |
| F5 — drenagem | Parcial | Containers terminais são tratados. Barreira de processos permanece incompleta. `bin/pista.sh:696-781` |
| F6 — selo | Parcial | Eventos, resultados vermelhos e pidfd acrescentados. Restam fragilidades. `bin/tests/test_pista_admissao.sh:203-259,556-655` |
| F7 — auditoria e entrega | Parcial | Trilha anterior ao rc implementada. Mutantes apresentados em x_8. Execução efetiva [nao verificado]. `bin/pista.sh:369-383` |

## 1. Docker lento e recuperação em segundo plano

Não encontrei chamada de Docker, Git ou limpeza de worktree executada com `.admissao` tomada. `bin/pista.sh:245-358,404-425`, `bin/pista_roda.sh:53-95,126-160`

A recuperação passa o descritor de `.operacao` ao filho, impedindo duas recuperações simultâneas do mesmo job enquanto a exclusão permanecer válida. Os recuperadores são destacados, sem supervisor ou limite global de quantidade. `bin/pista.sh:404-434`

O selo exercita ping e estado diante de três donos mortos e Docker lento, mas deixa de exercitar `pede` durante a demora. `bin/tests/test_pista_admissao.sh:597-631`

**Prazo de 30 segundos nas pistas:** [nao verificado]. O estado ainda aguarda `.arquivo` e pode percorrer o histórico inteiro durante o fechamento. `bin/pista.sh:457-483,541-559`

## 2. As 12 decisões

| Decisão | Julgamento | Evidência |
|---|---|---|
| 1. Admissão por peso | Cumprida | Peso persistido, default 8, admissão por soma. `bin/pista.sh:437-448,486-539` |
| 2. FIFO | Parcial | Ordem persistida, mas existem condições de bloqueio permanente. `bin/pista.sh:141-160,437-448` |
| 3. Reserva | Parcial | Exclusão correta para capacidade constante. Lançamento incerto pode prender a reserva. `bin/pista.sh:331-335,437-448` |
| 4. Instalação e volta | Parcial | Fechamento, hashes e restauração implementados. Drenagem ainda incompleta. `bin/pista.sh:696-838` |
| 5. Retenção | Parcial | 200 visíveis, consultas aos dois diretórios. Restam janelas de recuperação. `bin/pista.sh:91-98,427-483` |
| 6. Custo por entrada | Cumprida | Índice de ativos e leitura em Python. `bin/pista.sh:105-160,541-559` |
| 7. Protocolo | Parcial | Gramática preservada em geral. Perda de resultado e de log comprometem o recibo. `bin/pista.sh:290-358`, `bin/pista_roda.sh:153` |
| 8. Cliente fora do A | Cumprida por leitura | O selo utiliza `_rp_estima` atual. `bin/tests/test_pista_admissao.sh:729-757` |
| 9. Porta e credenciais | Cumprida | Caracteres e verbos delimitados. Credenciais permanecem no host. `bin/pista.sh:612-678`, `bin/pista_roda.sh:137-147` |
| 10. ID exclusivo | Cumprida | Colisões verificadas nos dois diretórios sob exclusão. `bin/pista.sh:503-539` |
| 11. Contrato operacional | Parcial | Instrumento e limite implementados. RELATO, medições e certificação efetiva [nao verificado]. `bin/pista.sh:437-448,612-627` |
| 12. Cancela | Parcial | SQL delimitado e retomada implementados. Permanecem B1, B3 e B4 deste laudo. `bin/pista.sh:318-395,632-675` |

Com `nproc` constante, pelo par novo e índice íntegro, não encontrei intercalamento que produza reserva acima da capacidade ou ultrapassagem da FIFO após a publicação do pedido. A ordem, a conferência da soma e a gravação de `inicio` estão serializadas. `bin/pista.sh:437-448,503-539`, `bin/pista_roda.sh:115-123`

A fila pode travar permanentemente nas condições dos bloqueios B2 e B3.

## 3. Resultado e leitores

| Saída do servidor | Comportamento do consumidor atual |
|---|---|
| Verde com provas completas | Certifica pelas verificações existentes. `bin/pista_certifica.sh:48-119` |
| Vermelho com provas completas | Retorna 1. `bin/suite.sh:799-802` |
| Cancelado, rc 130 | Tenta recolher recibo até três vezes e termina como infraestrutura 71. `bin/suite.sh:688-748` |
| Abandono por infraestrutura, rc 130 | Recebe o mesmo tratamento do cancelamento explícito. `bin/pista.sh:379-380,578-580`, `bin/suite.sh:741-748` |
| Suíte que retorna 130 | Grava `resultado=130`, publica rc 1. Sem prova de vermelho, o pouso trata como infraestrutura. O recorte pode devolver 1 mesmo sem essa prova. `bin/pista.sh:293-296`, `bin/suite.sh:799-809` |
| Falha de inspect | Conserva o rc e publica `oom=1`. Certificador recusa a prova. `bin/pista.sh:301-316`, `bin/pista_certifica.sh:70-79` |

A divergência entre `resultado=130` e `rc=1` é deliberada no código. Sua semântica precisa ser considerada pelo consumidor.

Não encontrei caminho que publique cancelamento concluído em 130 e posteriormente o converta em verde. A autorização do executor verifica `rc` e `cancelando`. `bin/pista_roda.sh:33-36,133-136,155-159`

O leitor de impacto aceita somente 0 ou 1 no TSV. A adaptação do escritor desse registro [nao verificado]. `bin/suite_impacto_estado.py:48-56`

## 4. Cancela e bancos

**Delimitação correta.** O SQL usa igualdade para `test_<id>` e expressão ancorada para `test_<id>_[0-9]+`. Nem um ID legado de sete caracteres alcança outro de oito pelo prefixo. `bin/pista.sh:31,91-98,350-357`

O `psql` recebe `"$POSTGRES_USER"` dentro de `pista_db`, sem senha no texto. Autenticação efetiva [nao verificado]. `bin/pista.sh:355-357`

O impedimento de nascimento posterior ao pedido de cancelamento permanece bloqueado conforme B4 deste laudo.

## 5. Instalação e volta

A drenagem reconhece Bash suspenso por argumento ou descritor do script antigo, `setsid` e `nohup` pelo caminho do executor, além de `docker logs` pelo argumento `pista_<id>`. `bin/pista.sh:696-747`

A dependência circular da espera legada foi corrigida. Containers terminais remanescentes também passaram a receber tratamento. `bin/pista.sh:751-781`

Ainda pode esperar indefinidamente por uma preparação bloqueada, um produtor suspenso ou um `docker logs` que nunca encerre. `bin/pista.sh:756-781`, `bin/pista_roda.sh:38-95,153`

A volta verifica colisões antes dos renames, devolve o histórico e restaura o executor antes da porta antiga. Dentro da exclusão prevista, preserva o histórico sem sobrescrever. `bin/pista.sh:816-838`

A cobertura integral dos produtores reais permanece [nao verificado].

## 6. Comparação com x_6/x_7

| Aspecto | Resultado |
|---|---|
| Variáveis, CPU, memória 6 GB, rede, montagens, argumentos Django | Preservados. `x_7_roda_atual.sh:58-63`, `bin/pista_roda.sh:137-147` |
| Shm e ulimits | Ambos usam os padrões do Docker. Mesmas referências acima. |
| Imagem | Melhora ao capturar e executar pelo ID sob `.prepara`. `bin/pista_roda.sh:84-87,146` |
| Limpeza normal | Passa a tentar Git antes do helper Docker. `x_7_roda_atual.sh:71-72`, `bin/pista.sh:245-275` |
| Log | Captura destacada por `docker logs -f`, com regressão B5. `bin/pista_roda.sh:151-153` |
| Diagnóstico de lançamento | Preserva stderr do erro, mas pode deixar o job indefinidamente sem recibo. `bin/pista_roda.sh:148-149,170-173` |
| SHA de sete caracteres | Novo pedido recusado. Consulta histórica preservada. `x_6_servidor_atual.sh:13-14`, `bin/pista.sh:31,486-489` |

## 7. Selo

Fragilidades restantes:

- `lancamento_incerto` sempre faz aparecer posteriormente o container. Falta exercitar rejeição definitiva e morte antes de entregar o comando ao Docker. `bin/tests/test_pista_admissao.sh:634-655`
- `docker_lento` verifica ping e estado, mas deixa de testar `pede` concorrente. `bin/tests/test_pista_admissao.sh:597-631`
- `remocao_falha` cobre falhas posteriores à coleta. Falta morte com container genuinamente terminado antes de `coleta`. `bin/tests/test_pista_admissao.sh:556-595`
- `morto` observa o nascimento do container sem exigir a gravação de `lancado` antes de matar o executor. A corrida corrigida em `retencao_recuperada` permanece possível nesse caso. `bin/tests/test_pista_admissao.sh:327-358,690-708`
- `mata` usa pidfd, mas abre o descritor pelo PID gravado sem conferir a identidade inicial. Se o PID já tiver sido reutilizado, pode atingir outro processo. `bin/tests/test_pista_admissao.sh:203-211`
- `encerra` melhorou a identificação pelo HOME, mas faz uma única varredura sem comprovar a saída de todos os descendentes. `bin/tests/test_pista_admissao.sh:213-230`
- Timeout de Docker de 2 s, `ate` de 8 s e comunicações de 5 s continuam sensíveis à carga. Frequência efetiva de oscilação [nao verificado]. `bin/tests/test_pista_admissao.sh:166-168,232-238,474`
- O predecessor simulado cobre suspensão e travas, mas ainda não reproduz o lançamento e a limpeza Docker do predecessor real. `bin/tests/test_pista_admissao.sh:760-809`, `x_7_roda_atual.sh:58-73`

## 8. Shell/Python, SSH e HOME

A estrutura dupla é compatível por inspeção com execução direta pelo shell e carregamento por `runpy`. O HOME é resolvido por `Path.home()`, e `SSH_ORIGINAL_COMMAND` continua selecionando o verbo remoto. As APIs utilizadas são compatíveis com Python 3.9. `bin/pista.sh:1-31,840-868`, `bin/pista_roda.sh:1-31`

A configuração efetiva do comando forçado, a versão de Python, o HOME e o suporte do kernel a pidfd nas pistas permanecem [nao verificado].

**Veredito: pouso A bloqueado pelos cinco achados.** Execução dos REDs, mutantes, certificação e APROVA-DIFF [nao verificado]. Revisão realizada exclusivamente por leitura. [nao verificado]

## 18/12 22:22 · sessao 882126a0545a · UI-SETAS-CLASSE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: REDUZIR ESCOPO e separar a concorrencia da gaveta generica | onde: app/templates/holerite/_lote_drawer.html:19

## 1. Origem dos dois bloqueios

Ambos são preexistentes, conforme a reconstrução da main pelo diff integral fornecido.

| Achado | Main | s16 | Comparação |
|---|---|---|---|
| 1 — Trocar competência com gaveta aberta | `app/templates/folha/index.html:25-33,80-110` | `app/templates/folha/index.html:30-38,91-129` | Melhor. O cabeçalho identifica a empresa, mas a troca ainda deixa a abertura vigente. |
| 2 — Postos reinjeta resposta antiga | `app/templates/colaboradores/postos.html:94-101,129-136` | Mesmas linhas, ausentes do diff x_3 | Igual no caminho do POST. |
| 2 — Holerites escreve no corpo global | `app/templates/holerite/_lote_drawer.html:17-19` | Mesmas linhas, ausentes do diff x_3 | Igual no caminho do POST. |

A cura de s15 melhorou a concorrência entre chamadas de `abrirDrawer` e o fechamento. A main escrevia incondicionalmente em `app/templates/core/_drawer_generico.html:26-39`. A s16 verifica a identidade da abertura em `app/templates/core/_drawer_generico.html:30-48,83-89`.

Identidade Git independente da main e do HEAD [nao verificado]. A comparação utiliza x_3 e x_5.

## 2. Aplicação do PRINCIPIO

| Critério de bloqueio | Bloqueio 1 | Bloqueio 2 |
|---|---|---|
| Dinheiro errado gravado | [nao verificado] | [nao verificado] |
| Competência exportada tocada | [nao verificado] | [nao verificado] |
| Corrupção ou mistura silenciosa | Fragmento identifica o recorte consultado. `app/folha/views.py:674-678` | Há risco de associação silenciosa entre a prévia apresentada e a publicação autorizada. `app/templates/holerite/_lote_progresso.html:35-37,119-127` |
| Ato sem volta | [nao verificado] | Publicação indevida consumada [nao verificado] |
| Regressão criada pela volta | Ausente no diff x_5 | Escritores preexistentes, ausentes do diff x_5 |
| Bug provado no caminho da fatia | Reprodução pelo teclado [nao verificado] | Reprodução concorrente [nao verificado] |
| Entrega obrigatória descumprida | O clique do aval está atendido. `app/folha/views.py:95-105` | Fora do item do aval. `x_4_item_do_aval.txt:1` |

**Julgo o primeiro como achado e mantenho o segundo como bloqueio por dúvida enquanto a gaveta compartilhada integrar o diff.** O PRINCIPIO determina expressamente esse tratamento. `CLAUDE.md:162-169`

### Holerites — correção importante do laudo s16

Existem dois caminhos diferentes.

- **Quadrinho da matriz.** A view vigente renderiza `matriz_dp.html`, cujo quadrinho abre `_drawer_modo_lote.html`. O POST tem alvo interno `#drawer-modo`, substituído quando outra abertura ocupa o corpo. `app/holerite/views.py:95-101,355-360`, `app/templates/holerite/matriz_dp.html:67`, `app/templates/holerite/_drawer_modo_lote.html:9-19`
- **+ Lote do histórico.** Este caminho realmente utiliza o corpo global como alvo. Fechar e iniciar outro lote na mesma página pode deixar uma resposta anterior atingir o novo formulário. `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/_lote_drawer.html:17-19`

A combinação específica entre o formulário global e o quadrinho de outra empresa, descrita em x_2, permanece [nao verificado]. Existe ainda uma porta de erro que devolve o formulário global, relevante para a prova na matriz. `app/holerite/views.py:1584-1593,1716-1718`

**O que acontece se a prévia antiga de A ocupar a abertura de B?**

- A prévia mostra competência, contagens e exceções. O botão mostra quantos holerites serão publicados. A razão social do lote não integra o cabeçalho da prévia. `app/templates/holerite/_lote_progresso.html:35-49,107-127`
- O formulário envia `acao=publicar` e o `lote_id` de A. `app/templates/holerite/_lote_progresso.html:123-124`
- O POST recupera A pelo ID e dispara o job de publicação daquele lote. `app/holerite/views.py:1700-1715`
- O job utiliza o arquivo, formato e competência gravados em A. O motor grava os holerites dos colaboradores encontrados e identifica a empresa do documento pelo CNPJ impresso. `app/holerite/management/commands/processar_lote_holerite.py:86-94`, `app/holerite/motor.py:490-507`

Portanto, quem publica pode estar vendo o título da empresa B enquanto autoriza o lote A. A ocorrência efetiva desse cenário e seu impacto permanecem [nao verificado].

## 3. Bloqueio 1 — menor cura na origem

O aval exige que o clique Fechamento → Folha conserve empresa e competência. Esse caminho está atendido pelo código e possui testes correspondentes. `x_4_item_do_aval.txt:1`, `app/templates/base.html:345-356`, `app/folha/views.py:95-105`, `app/folha/tests/test_fechamento_para_folha.py:333-347`

A menor cura complementar cabe em **uma linha de alteração funcional**, no `hx-on:change` já existente, fechando a gaveta quando estiver aberta. O `fecharDrawer()` da s16 já invalida a resposta pendente. `app/templates/folha/index.html:92`, `app/templates/core/_drawer_generico.html:83-89`

Essa cura depende da proteção de identidade introduzida em s15. Sua execução pelo teclado e seus efeitos em outras aberturas da Folha [nao verificado].

## 4. Bloqueio 2 — classe própria

Nome canônico proposto **UI-GAVETA-ESCRITOR-UNICO**, pelo padrão Single Writer Principle. `app/docs/GLOSSARIO.md:12`, `CLAUDE.md:26-28`

O censo deve abranger:

- Autoridade da abertura e fechamento. `app/templates/core/_drawer_generico.html:12-48,83-89`
- Reinjeção de Postos. `app/templates/colaboradores/postos.html:94-101,129-136`
- Análise, progresso e publicação de Holerites. `app/templates/holerite/_lote_drawer.html:19`, `app/templates/holerite/_drawer_modo_lote.html:13-19`, `app/templates/holerite/_lote_progresso.html:7-9,119-127`
- Mapas e buscas de arquivados. `app/templates/chamados/fio_colaborador.html:313-318`, `app/templates/chamados/painel_gestao.html:607-612`, `app/static/js/geo-colab-map.js:33-44`, `app/templates/chamados/partials/_busca_arquivados.html:70`, `app/templates/chamados/partials/_meus_arquivados.html:50`
- As duas cascas. `app/templates/base.html:416`, `app/templates/base_app.html:154`

**Prova exigida:** duas aberturas distintas, respostas reais das views entregues em ordem adversarial, POST efetivo no banco de teste e conferência da identidade apresentada e gravada. A resposta superada deve perder o direito de modificar a abertura vigente. `CLAUDE.md:23-25,164-173` [nao verificado]

Quantidade de colaboradores e lotes afetados em produção [nao verificado]. O registro da classe é cabível. Sua abertura como obra independente deve cumprir ENTRADA-DE-OBRA. `CLAUDE.md:233-238`

## 5. Decisão pela lei viva

**DECIDIDO PELA LEI PRINCIPIO 7b e PARADA 3(c): REDUZIR ESCOPO | contestavel.** `CLAUDE.md:162-179,212-224`

- **Fica na UI-SETAS-CLASSE** a navegação do aval, a preservação do recorte na volta, os seletores e a proteção das prévias que alimentam o TXT. `app/templates/ponto/fechamento.html:88`, `app/templates/folha/index.html:18-57,85-129`, `app/templates/folha/exportar.html:23-56`
- **Passa à classe própria** a alteração da gaveta genérica de x_5, seus testes de concorrência e a cura complementar do bloqueio 1. Preservar a cura já construída como ponto de partida dessa classe. `app/templates/core/_drawer_generico.html:12-48,83-89`, `app/folha/tests/test_fechamento_para_folha.py:567-652`

O LACO foi corretamente disparado pela passagem de um para dois bloqueios no mesmo arquivo, mas os achados revelam uma classe de concorrência que ultrapassa o contrato de navegação. A redução segue MENOS-E-MAIS e o escopo literal da LEI-AKITA 9. `x_1_laudo_s14.md:1`, `x_2_laudo_s16.md:1`, `CLAUDE.md:175-179,212-218,30-31`

A L-111 obriga eliminar órfãos deixados pela própria volta. Os escritores examinados são anteriores a ela. `app/docs/LEIS.md:139`

### Validade das provas

| Prova s16 | Destino após alteração |
|---|---|
| Volta de s15 | Evidência histórica da cura original. Preservar seus casos na classe nova. |
| Recorte | Reexecutar RED/GREEN e testes do escopo resultante. | [nao verificado]
| Inteira em curso | Aproveitar como diagnóstico da s16. O novo hash exige própria certificação. |

Fundamento de certificação: `app/docs/LEIS.md:159`, `bin/pista_certifica.sh:54-58,74-75`, `CLAUDE.md:171-174`.

Os 50 verdes, quatro RED e dez mutantes mortos constam de x_2. Logs originais e resultado final da inteira [nao verificado]. Os mutantes seguem exigidos no portão final, conforme o corte vigente. `app/docs/CORTES.md:709`

## 6. Brief para construtor

**Navegação:** preservar os testes de chegada, ida e volta, prévia e parâmetros do POST. Separar o delta compartilhado de x_5. `app/folha/tests/test_fechamento_para_folha.py:173-207,244-347,361-416`

**Gaveta:** quando despachada, exigir estes RED pela regra:

- Trocar o trio com Raio-X aberto, pendente e carregado. Mutante que retira o fechamento na troca. `app/templates/folha/index.html:92`
- Posto A retorna após abertura de B. Mutante que permite reinjeção no corpo global. `app/templates/colaboradores/postos.html:96-101`
- Histórico + Lote reaberto durante análise anterior, incluindo retorno de erro à matriz. Mutante que restaura o alvo global sem vínculo com a abertura. `app/templates/holerite/_lote_drawer.html:19`, `app/holerite/views.py:1584-1593`
- Conferir empresa apresentada, ID submetido e holerites efetivamente gravados. `app/templates/holerite/_lote_progresso.html:119-127`, `app/holerite/motor.py:490-507`

`LEI-AKITA: origem=app/templates/core/_drawer_generico.html:12-48 + app/templates/folha/index.html:92, testemunha=identidade da abertura vigente, RED=troca de recorte e respostas concorrentes de Postos/Holerites, quem-mais-le=censo da secao 4, juizes novos=0, padrao=Single Writer Principle`

## 7. Pergunta de lei

A decisão está coberta pelo PRINCIPIO, pela PARADA 3(c), por MENOS-E-MAIS e pela LEI-AKITA. As incertezas restantes são de reprodução e impacto. `CLAUDE.md:162-179,193-218`

perguntas de lei: 0

## 18/12 22:21 · sessao c47f0880cb73 · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: curar persistencia e identidade temporal do disparo | onde: bin/disjuntor.py:2960

## 1. Bloqueios da c3

| Achado | Veredito c4 | Evidência |
|---|---|---|
| B5 | Fora desta volta e da contagem | Atualização após LIMPEZA-3-ORIGEM, antes do pouso da ESCADA. `.claude/skills/paradas-e-avais/SKILL.md:14` |
| B6 | Curado | Observação e remoção seletiva ocorrem sob a mesma trava. `bin/disjuntor.py:399`, `:2946`, `:2955` |
| B7 | Parcialmente curado. **Bloqueia** | AVISO recuperado e falha de persistência diagnosticada. Autorização antiga ainda pode valer. `bin/disjuntor.py:2960`, `:2967`, `:3007` |
| B8 | Curado | Cinco formas de ilegibilidade, ambas as portas, disparo previamente atendido e preservação de chaves alheias. `bin/tests/test_disjuntor.sh:914`, `:947`, `:2671` |
| B9 | Curado | Existência da cópia, RC, decisão na trilha temporária e preservação dos logs nas duas modalidades. `bin/tests/test_hook_stop_vivo.sh:51`, `:62`, `:76`, `bin/tests/test_disjuntor.sh:1036` |

A mordida dessas testemunhas é demonstrável por inspeção. Resultados efetivos dos controles e mutantes relatados em x_4 [nao verificado].

## 2. B7 — Limite da falha de persistência

**Bloqueia pelo D3 literal.** A seção 4 de x_4 reconhece precisamente o estado incorreto que D3 exigia eliminar.

- Disparo anterior atendido.
- Agent observa 80%, tenta remover `b4_para` e a gravação falha.
- Agent passa, com diagnóstico na trilha.
- Cota retorna a 98%. Stop aceita o handoff anterior. `bin/disjuntor.py:409`, `:2955`, `:2967`, `:3007`.

O mesmo saldo existe quando falha a aquisição da trava. A observação recuperada permite a passagem, mas nenhuma remoção ocorre. `bin/disjuntor.py:2963-2966`.

A testemunha atual introduz obrigatoriamente outra observação desarmada bem-sucedida antes do retorno a 98%. Portanto, cobra a recuperação posterior, deixando escapar a sequência defeituosa. `bin/tests/test_disjuntor.sh:907-910`.

O relato do construtor não comprova uma alteração do aval que dispense D3. Essa dispensa [nao verificado]. Pelo PRINCÍPIO 7b, a entrega obrigatória continua incompleta. `CLAUDE.md:163-167`.

## 3. B10 — Identidade temporal do novo disparo

**Bloqueia, inclusive quando todas as gravações funcionam.** O instante registrado em `desde` é obtido antes da aquisição da trava e da observação que arma a escada. `bin/hook_stop_fila1.py:1698`, `bin/disjuntor.py:2947`, `:3005`.

Intercalação possível:

1. Stop A começa em T0 e demora a adquirir a trava.
2. Em T1, outro Stop aceita o handoff do disparo anterior.
3. Agent observa 97% e remove `b4_para`.
4. A cota retorna a 98%.
5. Stop A retoma, observa 98% e grava `desde=T0`.
6. O próximo Stop aceita o handoff de T1, pois T1 é posterior a T0, embora pertença ao disparo anterior.

A comparação que permite isso está em `bin/disjuntor.py:3005-3008`. As portas compartilham o mesmo estado em `bin/disjuntor.py:141`, `:4451` e `bin/hook_stop_fila1.py:1700`.

A testemunha concorrente fornece ao Stop posterior um `agora` artificialmente posterior, deixando essa inversão temporal sem cobrança. `bin/tests/test_disjuntor.sh:812`, `:827`.

**Destino:** bloqueia por violar a identidade do disparo exigida em D1. `CLAUDE.md:163-167`. Reprodução executada e ocorrência real [nao verificado].

## 4. Travas e latência

- **Posse alongada:** sim. A seção crítica passa a incluir a leitura e análise de até aproximadamente 4 MiB do transcript, a leitura da cota e eventualmente a escrita do AVISO. `bin/disjuntor.py:2865-2903`, `:2937-2949`.
- **Espera adicional:** mesmo um Agent com escada armada tenta adquirir a trava. São 20 tentativas não bloqueantes, com espera acumulada nominal de um segundo em caso de contenção. `bin/disjuntor.py:383-389`, `:2959`.
- **Reentrada:** não encontrei. `_b4_so_aviso` chama `trilha`, que abre e escreve o arquivo diretamente. O caminho termina em I/O, sem chamada a `_com_estado`. `bin/disjuntor.py:216-233`, `:2980-2987`.
- **Inversão de travas:** não encontrei caminho novo de estado para RELATO. O rearme B3 conserva RELATO → estado. A consulta a `sombra.lock` pelo Stop já existia e usa `LOCK_NB`. `bin/disjuntor.py:2258-2269`, `:440-459`, `:3001`.

Impacto de latência e contenção sob carga real [nao verificado]. Destino na fila, F6.

## 5. Exceções e estado indisponível

| Situação | Resultado |
|---|---|
| Agent armado | Continua negado pela observação recuperada. `bin/disjuntor.py:2963`, `:2975` |
| Agent desarmado | Passa com AVISO quando cabível. `bin/disjuntor.py:2938-2942`, `:2977` |
| Stop armado | Devolve `None` ao hook, que segue seu caminho normal de recuperação. `bin/disjuntor.py:2965`, `:3012`, `bin/hook_stop_fila1.py:1875-1887` |
| Erro após observação | Continua propagado ao tratador da porta. `bin/disjuntor.py:2961-2962` |

As negativas anteriores do censo, do juiz do aval e do modelo continuam ocorrendo antes de B4. `bin/disjuntor.py:4443-4451`, `:4518-4527`.

O Stop continua respondendo, mas pode deixar de exigir o handoff quando o estado está indisponível. Essa recuperação já existia na porta do Stop. `bin/hook_stop_fila1.py:1718-1725`. O reaproveitamento posterior da autorização integra B7.

## 6. Selo do Stop

- **Múltiplas linhas:** a busca aceita qualquer linha nova correspondente ao padrão, independentemente de avisos intermediários. `bin/tests/test_hook_stop_vivo.sh:76`.
- **BLOCK:** as quatro saídas de bloqueio usam o mesmo escritor e formato, com motivos diferentes aceitos pelo padrão. `bin/hook_stop_fila1.py:48`, `:1858`, `:1881`, `:1890`, `:1896`.
- **Raiz sem logs:** `_trilha` cria o diretório. A ausência da trilha original gera apenas alarme. `bin/hook_stop_fila1.py:46`, `bin/tests/test_hook_stop_vivo.sh:93-99`.
- **Silêncio por falha aberta:** fica corretamente vermelho no cenário neutro, pois exige `ALLOW fila 1 vazia`. `bin/tests/test_hook_stop_vivo.sh:65`, `:76`, `bin/hook_stop_fila1.py:1973`.

Os testes concorrentes usam eventos para ordenar a execução, mas dependem do prazo real de aquisição da trava e dos timeouts de 15 segundos. Sob atraso suficiente, podem falhar por carga. `bin/tests/test_disjuntor.sh:785`, `:803-826`, `bin/disjuntor.py:383-389`. Ocorrência [nao verificado]. F6.

## 7. Censo de leitores e escritores

| Objeto | Resultado |
|---|---|
| `escada` | Juiz único, palavra prioritária e limiar inclusivo. `bin/disjuntor.py:2913-2927` |
| `b4_decide` e `b4_stop` | Usam a transição comum. `bin/disjuntor.py:2974`, `:3012` |
| `ler_cota` | Delega ao leitor existente. `bin/disjuntor.py:2836-2839` |
| `cota.json` | Escritor existente preserva publicação atômica. `bin/statusline_cota.py:45-54` |
| Codex | Decisão continua pelo anexo, sem freio de cota. `bin/disjuntor.py:3140-3156` |
| ESTADO | Continua consumindo a medida existente. `bin/disjuntor.py:4655`, `bin/gerar_estado.py:279` |
| R15 | Leitor direto recebe raiz vazia explícita. `bin/tests/test_orcamento_contexto.sh:798` |

Não encontrei segundo juiz, segundo escritor de cota ou derivação paralela no caminho examinado. `bin/disjuntor.py:2820`, `:2930`, `bin/statusline_cota.py:54`.

## 8. Fila

| Achado | Estado incorreto ou saldo | Destino |
|---|---|---|
| F1 | AST admite leitura indireta fora das funções enumeradas. `bin/tests/test_disjuntor.sh:1122` | Fila |
| F2 | ESTADO e status line ainda arredondam 97,9% para 98%. `bin/disjuntor.py:4892`, `bin/statusline_cota.py:62` | Fila |
| F3 | Leitor aceita booleano produzido externamente. O produtor normal o rejeita. `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno sem observação pelas portas conservam o disparo. `bin/disjuntor.py:2947`, `bin/statusline_cota.py:54` | Fila |
| F5 | Selo principal chamado diretamente pode gerar bytecode. `bin/tests/test_disjuntor.sh:124-127` | Fila |
| F6 | Sensibilidade dos prazos concorrentes à carga e aumento da posse da trava. `bin/tests/test_disjuntor.sh:785-826`, `bin/disjuntor.py:383-389` | Fila |
| F7 | Desaparecimento da base entre a escolha da raiz do selo e a execução do checador pode provocar escrita na raiz julgada. Produtor concorrente [nao verificado]. `bin/tests/test_hook_stop_vivo.sh:47`, `bin/relato_afirma_com_prova.py:101` | Fila |

Classificação pelo `CLAUDE.md:166-168`.

## 9. Portão do pouso [nao verificado]

Permanecem B5 na ordem decidida em D6, a dependência registrada da PETREA-CODEX, selo integral verde, opus final e APROVA-DIFF. `app/docs/BACKLOG.md:3367`, `CLAUDE.md:172-174`, `:301`.

Pouso dos pré-requisitos, resultados do selo integral e aprovações [nao verificado]. [nao verificado]

**Veredito: devolver pelos dois bloqueios B7 e B10.** Ambos permitem reaproveitar autorização de disparo anterior após desarme efetivamente observado. `bin/disjuntor.py:2965-2968`, `:3005-3008`, `CLAUDE.md:163-167`.

Inspeção exclusivamente estática, sem executar selos ou modificar arquivos.

## 18/12 22:20 · sessao 2ec1390bdcfb · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, certificar pouso A e colher opus final/APROVA-DIFF | onde: bin/tests/test_pista_admissao.sh:944

OBRA PISTA-PESO, volta C4, base `19c71b7c79381c48c30fdc643b1a99eec66f11f0`.

## Entrega

- **B1.** O rc real da suíte é persistido em `resultado` antes de inspect, remoção e limpeza. O recibo pode ser publicado com a reserva ainda mantida. A recuperação conserva o resultado conhecido. Uma suíte que retorna 130 conserva esse valor em `resultado` e publica rc 1 no protocolo. `bin/pista.sh:119,199,277,290,318`.
- **B2.** A exclusão `.admissao` protege as transições de estado. A operação demorada usa `.operacao` por job. Ping, estado e espera podem disparar recuperação em segundo plano. `bin/pista.sh:41,404,427,437,541,562,612`, `bin/pista_roda.sh:126`.
- **B3.** A drenagem comprova primeiro a saída dos produtores legados, recupera os abandonados e aguarda os leitores antes de trocar o executor. `bin/pista.sh:696,751,785`.
- **B4.** Cancelamento antes ou depois do lançamento remove a cópia pelo host. A limpeza contempla também uma remoção parcial que deixou o diretório sem `.git`. A falha conserva a possibilidade de repetição. `bin/pista.sh:245,318,369`.
- **F1.** Lançamento comprometido sem resposta, com `ps` vazio, conserva a reserva. A presença posterior do container permite resolver a limpeza. `bin/pista_roda.sh:136,149`, `bin/pista.sh:329-337`.
- **F3.** Recuperações disparadas por ping ou espera acionam a retenção. A varredura e ordenação do histórico ocorrem fora da exclusão de admissão. `bin/pista.sh:404,427,457`.
- **F6.** O Docker falso passou a produzir resultados vermelhos, atrasos parametrizados por etapa e eventos de intercalamento. A identificação e espera pela morte dos processos do selo usam pidfd. `bin/tests/test_pista_admissao.sh:26,203,213,241,556,597`.
- **F7.** A trilha registra o pedido antes da operação e a conclusão antes da publicação terminal do cancelamento. `bin/pista.sh:362,369,652`.

O diff ficou restrito a `bin/pista.sh`, `bin/pista_roda.sh` e `bin/tests/test_pista_admissao.sh`, com o cliente do pouso B preservado. `bin/suite.sh:496-547`, `bin/tests/test_pista_admissao.sh:729`.

## Execução local

**19 casos verdes. 14 mutantes mortos, todos com rc 1.** Os diffs foram aplicados individualmente em cópias temporárias por `git apply`. O selo final retornou rc 0. `bin/tests/test_pista_admissao.sh:944`.

Comando executado:

```bash
PYTHONDONTWRITEBYTECODE=1 TMPDIR=/tmp/tmp.R4gtoYQhEi \
  bash bin/tests/test_pista_admissao.sh
```

A certificação oficial pelo Code, a suíte contra as pistas atuais e o opus final permanecem [nao verificado]. [nao verificado]

## REDs

| Regra | Falha observada sem a cura | Selo |
|---|---|---|
| B1 | Rc real ausente quando a limpeza falha | `bin/tests/test_pista_admissao.sh:556` |
| B2 | Consulta expira após 30 s | `bin/tests/test_pista_admissao.sh:597` |
| B3 | Espera legada expira aguardando o executor morto | `bin/tests/test_pista_admissao.sh:904` |
| B4 | Cópia criada antes do lançamento permanece | `bin/tests/test_pista_admissao.sh:657` |
| F1 | Lançamento inconclusivo termina indevidamente em 130 | `bin/tests/test_pista_admissao.sh:634` |
| F3 | Ping recupera o job, mas deixa o recibo fora da retenção | `bin/tests/test_pista_admissao.sh:690` |
| F7 | Rc terminal publicado antes da trilha | `bin/tests/test_pista_admissao.sh:711` |
| B4 parcial | Remoção inconclusiva da cópia cujo `.git` desapareceu | `bin/tests/test_pista_admissao.sh:657` |

Durante a execução, a fixture de retenção revelou uma corrida entre o nascimento do container e a confirmação do lançamento. Corrigi o teste para aguardar `lancado` antes de matar o dono e simular a saída do container. O caso final passou e o mutante F3 continuou vermelho. `bin/tests/test_pista_admissao.sh:690`.

## Mutantes aplicáveis

Cada bloco deve ser aplicado isoladamente sobre a entrega C4, seguido do caso indicado. [nao verificado]

### D1 — admissão por peso

`capacidade` falhou em `8+8 em 10`. `bin/tests/test_pista_admissao.sh:263`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -441,7 +441,7 @@
     fila = [o for o in ds if not (o / "rc").exists() and not (o / "inicio").exists()]
     if not fila or min(fila, key=ordem) != d:
         return False
-    if medida(ds)["voo"] + peso(d) > capacidade:
+    if False:
         return False
     grava(d / "limpeza", agora())
     grava(d / "inicio", agora())
```

### D2 — FIFO

`fifo` falhou em `ultrapassou dezembro`. `bin/tests/test_pista_admissao.sh:288`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -439,7 +439,7 @@
     if not d.is_dir() or (d / "rc").exists() or (d / "cancelando").exists():
         return False
     fila = [o for o in ds if not (o / "rc").exists() and not (o / "inicio").exists()]
-    if not fila or min(fila, key=ordem) != d:
+    if not fila:
         return False
     if medida(ds)["voo"] + peso(d) > capacidade:
         return False
```

### D3 — conservação da reserva

`morto` falhou na conservação do peso do container vivo. `bin/tests/test_pista_admissao.sh:327,344`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -333,7 +333,7 @@
                 # ps vazio nao prova que o daemon terminou um run sem resposta.
                 raise Recusa(f"pista: {d.name}: lancamento inconclusivo")
             grava(d / "lancado", agora())
-        if (automatico and not normal and not legado_terminal and
+        if (False and automatico and not normal and not legado_terminal and
                 not (d / "cancelando").exists() and estado and
                 estado not in ("exited", "dead", "created")):
             return False
```

### D4 — fechamento

`instala_volta` falhou na recusa de pedido pela porta fechada. `bin/tests/test_pista_admissao.sh:846`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -501,7 +501,7 @@
     capacidade = nucleos()
     segundo = subprocess.check_output(["date", "+%m%d%H%M%S"], text=True).strip()
     with trava():
-        if FECHADA.exists():
+        if False:
             raise Recusa("pista: fechada")
         if par > capacidade:
             raise Recusa(f"pista: peso {par} excede os nucleos")
```

### D5 — retenção

`historico` falhou na contagem de 200 terminados. `bin/tests/test_pista_admissao.sh:435`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -468,7 +468,7 @@
             if rc:
                 (visiveis if fim_visivel(d, rc) else ocultos).append(d)
         visiveis.sort(key=ordem)
-        antigos = visiveis[:-200] + ocultos
+        antigos = ocultos
         ARQUIVO.mkdir(exist_ok=True)
         for inicio in range(0, len(antigos), 32):
             with trava():
```

### D12 — cancelamento impede lançamento

`copia_cancelada` falhou em `lancou apos cancelar`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista_roda.sh b/bin/pista_roda.sh
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -130,8 +130,6 @@
                 return
             il, img_id, pg, labels = preparado
             with trava():
-                if not autorizado():
-                    return
                 grava(R / "dados_suite", json.dumps({"sha": sha, "il": il, "img_id": img_id, "pg": pg}))
                 grava(R / "lancamento", pista["agora"]())
             r = docker("run", "-d", "--name", "pista_" + id, "--cpus", par,
```

### B1 — persistência do resultado real

`remocao_falha` falhou em `rc real nao foi gravado antes da limpeza`. `bin/tests/test_pista_admissao.sh:556`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -280,7 +280,7 @@
         raise Recusa(f"pista: {d.name}: docker wait ilegivel")
     # Testemunha do rc real, anterior a inspect, rm, ps e remocao da copia.
     with trava():
-        grava(d / "resultado", saida)
+        pass
 
 
 def resultado_conhecido(d):
```

### B2 — exclusão durante consulta Docker

`docker_lento` expirou após 30 segundos. `bin/tests/test_pista_admissao.sh:597`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -229,7 +229,8 @@
 
 
 def container(id, fd):
-    return containers(fd).get("pista_" + id, "")
+    with trava():
+        return containers(fd).get("pista_" + id, "")
 
 
 def passo(d, nome, operacao):
```

### B3 — drenagem dos leitores

`instala_abandonado` expirou esperando o recibo legado. `bin/tests/test_pista_admissao.sh:904`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -740,7 +740,7 @@
             pedido = next((v.split(b"=", 1)[1] for v in env if v.startswith(b"SSH_ORIGINAL_COMMAND=")), b"")
             verbo = pedido.split()[:1]
             if verbo in ([b"espera"], [b"log"], [b"ping"], [b"estado"]):
-                if leitores:
+                if True:
                     encontrados.append(proc.name)
                 continue
         if filho_roda or filho_porta or roda in nomes or porta_antiga:
```

### B4 — remoção da cópia

`copia_cancelada` falhou em `copia anterior ao run sobrou`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -355,7 +355,6 @@
             passo(d, "limpar bancos", lambda: docker("exec", "-i", "pista_db", "sh", "-c",
                   'exec psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d postgres',
                   fd=fd, entrada=sql))
-    limpa_copia(d, fd, normal)
     return True
 
 
```

### F1 — lançamento sem resposta

`lancamento_incerto` recebeu indevidamente resposta de cancelamento concluído. `bin/tests/test_pista_admissao.sh:634`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -329,9 +329,6 @@
     if em_voo:
         estado = container(d.name, fd)
         if (d / "lancamento").exists() and not (d / "lancado").exists():
-            if not estado:
-                # ps vazio nao prova que o daemon terminou um run sem resposta.
-                raise Recusa(f"pista: {d.name}: lancamento inconclusivo")
             grava(d / "lancado", agora())
         if (automatico and not normal and not legado_terminal and
                 not (d / "cancelando").exists() and estado and
```

### F3 — retenção após recuperação

`retencao_recuperada` falhou em `ping nao arquivou a recuperacao`. `bin/tests/test_pista_admissao.sh:690`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -431,7 +431,6 @@
             cancela_job(d, fd, "dono morto", automatico=True)
         except Recusa:
             return  # Falha conserva o estado e a reserva, para nova tentativa.
-    arquiva()
 
 
 def admite(d, capacidade):
```

### F7 — auditoria anterior ao rc

`auditoria_previa` falhou em `rc saiu antes da trilha`. `bin/tests/test_pista_admissao.sh:711`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -371,15 +371,15 @@
         # A trilha precede a publicacao terminal. A medida posterior projeta
         # a retirada deste job, ainda sob a mesma exclusao.
         depois = medida([o for o in pendentes() if o != d])
-        if not resultado_conhecido(d):
-            trilha(d.name, quem, antes, depois, "limpeza concluida" if legado_terminal else "cancelado")
-        elif quem != "termino" and quem != "dono morto":
+        if resultado_conhecido(d) and quem != "termino" and quem != "dono morto":
             trilha(d.name, quem, antes, depois, f"ja terminou rc={le(d / 'rc')}")
         (d / "limpeza").unlink(missing_ok=True)
         if not (d / "rc").exists():
             terminal(d, 130)
         else:
             (ATIVOS / d.name).unlink(missing_ok=True)
+        if not resultado_conhecido(d):
+            trilha(d.name, quem, antes, depois, "limpeza concluida" if legado_terminal else "cancelado")
 
 
 def cancela_job(d, fd, quem, automatico=False, legado_terminal=False):
```

### B4 adicional — retomada de remoção parcial

`copia_cancelada` falhou em `remover copia inconclusiva`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -253,14 +253,6 @@
                                    capture_output=True, pass_fds=(fd, preparo_fd), timeout=DOCKER_TIMEOUT)
             except (OSError, subprocess.TimeoutExpired) as e:
                 raise Recusa(f"pista: {d.name}: remover copia: {e}") from None
-            if r.returncode and w.exists() and not (w / ".git").exists():
-                # O git pode ter removido o registro antes de falhar. A
-                # pasta restante continua exclusiva do ID e pode ser podada.
-                try:
-                    shutil.rmtree(w)
-                except OSError as e:
-                    if not normal:
-                        raise Recusa(f"pista: {d.name}: remover copia: {e}") from None
             if r.returncode and w.exists() and normal and (d / "dados_suite").exists():
                 # A suite roda como root na imagem. O helper original e apenas [nao verificado]
                 # para a limpeza normal, nunca para um cancelamento.
```

## Censo dos 24 casos de x_5

| Caso | Destino |
|---|---|
| 1, 2, 3, 8 | Publicação atômica, dono identificado, executor suspenso e staging incompleto em `bin/tests/test_pista_admissao.sh:478`. O abandono depende da identidade do dono. `bin/pista.sh:398`. |
| 4, 5 | Falhas de remoção e Docker inconclusivo em `bin/tests/test_pista_admissao.sh:327,556,634`. |
| 6 | Publicação, retenção, cancelamento e auditoria em `bin/tests/test_pista_admissao.sh:360,453,556,711`. |
| 7 | Colisão em `runs` e arquivo, concorrência e virada anual em `bin/tests/test_pista_admissao.sh:288,307`. |
| 9 | ID exato, prefixos inválidos e recibos legados de sete hexadecimais em `bin/tests/test_pista_admissao.sh:360,395`. |
| 10, 11 | Cancelamentos concorrentes, SQL delimitado, falhas e retomada em `bin/tests/test_pista_admissao.sh:360,657`. |
| 12 | Arquivo concorrente com espera, log e cancela em `bin/tests/test_pista_admissao.sh:395,453`. |
| 13 | Pede durante exclusão do arquivo e histórico de 5.566 entradas em `bin/tests/test_pista_admissao.sh:395`. A varredura ocorre fora da admissão em `bin/pista.sh:457`. |
| 14 | Restauração do histórico e colisão na volta em `bin/tests/test_pista_admissao.sh:825`. |
| 15 | Reconhecimento de cancelamento pelo cliente pertence ao pouso B. `bin/suite.sh:685-754`. |
| 16 | Recusa de peso impossível no servidor em `bin/tests/test_pista_admissao.sh:263`. Elegibilidade antecipada pertence ao B. `bin/suite.sh:589-606`. |
| 17 | Falha de nproc e compatibilidade do ping em `bin/tests/test_pista_admissao.sh:263,729`. Validação dos campos novos pelo cliente pertence ao B. `bin/suite.sh:501-516`. |
| 18 | Conciliação entre ping e estado pertence à fórmula do pouso B. `bin/suite.sh:501-547`. |
| 19 | Fronteira fracionária e mutante C16 pertencem ao B. `bin/tests/test_suite_pista_c16.sh:225-233,365`. |
| 20 | Default remoto 8 em `bin/tests/test_pista_admissao.sh:263`. Default local preservado em `bin/suite.sh:191,665-668`. |
| 21 | Troca concorrente da tag em `bin/tests/test_pista_admissao.sh:519`. |
| 22 | Barreira de instalação, hashes, abandono legado e falhas em `bin/tests/test_pista_admissao.sh:825,904,919`. |
| 23, 24 | Fixtures do ping antigo e âncoras dos mutantes pertencem ao B. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_rota_pista.sh:59,477,721-746,830-839`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_acorda.sh:386`. |

## Decisões técnicas a conferir

- Um lançamento já comprometido pela marca `lancamento` pode ter sido recebido pelo daemon. O cancela registra o pedido imediatamente e coordena sua resolução pela exclusão do job. O peso permanece retido perante incerteza, com o ID identificável no estado. `bin/pista_roda.sh:132-149`, `bin/pista.sh:329-337,652-673`.
- Falha de inspect conserva o rc real e registra `oom=1` conservadoramente quando falta a prova de `OOMKilled=false`. A certificação continua exigindo `oom=0`. `bin/pista.sh:290`, `bin/pista_certifica.sh:70-79`.
- A limpeza cancelada utiliza a remoção pelo host. Se permissões do diretório a impedirem, o passo falha e a reserva permanece pendente para repetição. O helper Docker original está reservado à limpeza normal. As permissões efetivas das cópias nas pistas estão [nao verificado]. `bin/pista.sh:245-275`.
- A identificação dos processos legados depende de `/proc`, argumentos, descritores e ambiente. Sua correspondência com os processos reais das duas pistas permanece [nao verificado]. `bin/pista.sh:696`.

## Instalação e volta pela sessão

1. Code conclui a revisão dos REDs, certifica o pouso A com `bin/suite.sh` atual contra as pistas atuais e colhe opus final/APROVA-DIFF. `bin/tests/test_pista_admissao.sh:729,944`. Certificação efetiva [nao verificado].

2. Instalar primeiro `pista` e depois `pista3`, uma por vez. Medir a janela anterior e preparar o par executável em staging, conferindo os SHA256. `bin/pista.sh:681,785`. Operação real [nao verificado].

3. Em cada pista, por acesso administrativo autorizado, executar:

   ```bash
   env -u SSH_ORIGINAL_COMMAND \
     "$staging/pista.sh" --instala "$staging/pista_roda.sh" "$backup"
   ```

   O backup exclusivo conserva o par e os hashes. A porta nova fecha a entrada, drena produtores, abandonados e leitores, troca o executor, confere o par e reabre. `bin/pista.sh:751,785`.

4. Conferir os hashes instalados, ping com `fechada=0`, recibos antigos e um pedido completo com parallel 8. Concluir a primeira pista antes de iniciar a segunda. `bin/pista.sh:486,562,591,785`. Operação real [nao verificado].

5. Medir duas horas antes e duas horas depois por pista, considerando suítes/hora, duração média, tempo do estado e carga. A sessão registra os números no RELATO. O instrumento usa o pedido SSH do `bin/suite.sh`, quem pediu espera o job, o limite é a capacidade da pista e Docker inconclusivo conserva peso. Desligamento por decisão expressa de Ronald. `bin/suite.sh:496-547,665-712`, `bin/pista.sh:437,486,562`. Medições completas [nao verificado].

6. Para desligar, a sessão primeiro reverte, certifica e publica o cliente com ambas as pistas novas abertas. Depois, em cada pista separadamente:

   ```bash
   env -u SSH_ORIGINAL_COMMAND \
     "$staging/pista.sh" --volta "$backup"
   ```

   A volta fecha a entrada, drena, verifica colisões, restaura o histórico, restaura o executor e por último a porta anterior. Conferir hashes, recibos antigos e pedido completo. `bin/pista.sh:816`, `bin/tests/test_pista_admissao.sh:825`. Operação real [nao verificado].

LEI-AKITA — origem `bin/pista.sh` e `bin/pista_roda.sh`, testemunhas `peso`, `inicio` e `resultado`, RED `bin/tests/test_pista_admissao.sh`, consumidor `bin/suite.sh`, juízes novos 0. `bin/pista.sh:277,437,486`, `bin/tests/test_pista_admissao.sh:944`.

## 18/12 22:19 · sessao 507dda4edca2 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a pertença no juiz, preparar os REDs e pedir ! para a cura financeira | onde: app/ponto/motor_calculo_v2.py:2663

## 1. O dia certo é 16/10

A L-085 atribui a jornada ao dia em que começou. A regra da cauda determina que o período iniciado até seis horas depois do encerramento do anterior herda seu dia. Neste caso, o vão é de exatamente 180 minutos. (`app/docs/LEIS.md:119`, `app/ponto/motor_calculo_v2.py:2663-2693,2697-2707`).

O confronto entre os cortes resolve-se assim.

- O corte de 11 h do PAR-PELO-TURNO-V3 também daria continuidade à jornada. Foi sucedido pelo V6, reafirmado expressamente mesmo após o encerramento da PAR. (`app/docs/PROMPTS.md:2829,2852`, `app/docs/CORTES.md:710`).
- O V6 preserva os separadores de pausa por classe. O QUATRO-B posterior estabelece a autoridade única do vão de seis horas para determinar o fim da jornada. É essa autoridade que deve responder à pertença. (`app/docs/PROMPTS.md:3494,3497-3498`).
- O limite de 26 h incide sobre o fechamento do par. O par de col879 tem 1.287 min, dentro dos 1.560 min permitidos. (`app/ponto/turnos.py:1443-1457`, `x_2_diff_n1g_879.json`, fornecido).

**O juiz erra ao atribuir o par ao dia 17.** A entrada às 08:00 supera o marco das 05:00 da véspera e cai no dia civil pela regra atual do pareador. O motor acerta a pertença ao herdar o dia 16, mas consulta a autorização pelo dia que recebeu do juiz. (`app/ponto/turnos.py:293-317`, `app/ponto/motor_calculo_v2.py:1714-1737,2663-2693`).

Consequência pela L-097: a autorização de 747 min do dia 17 não alcança essa jornada. Os 747 min de HE pagos no dia 16 são indevidos perante a decisão correspondente. (`app/docs/LEIS.md:117`, `x_1_avisos_19.jsonl:19`).

## 2. O dinheiro pela regra

Considerando os períodos fornecidos em x_2 e o recorte da base de HE pela L-097 emendada, o gabarito do dia 16 é:

| Rubrica, em minutos | Medido no candidato | Devido |
|---|---:|---:|
| Trabalhadas | 1.767 | 1.767 |
| Noturnas | 891,428571 | 891,428571 |
| HE50 | 120 | 0 |
| HE100 | 627 | 0 |
| HE50 noturna | 67,469880 | 0 |
| HE100 noturna | 352,530120 | 0 |
| HE100 feriado/dobra | 0 | 0 |
| Intrajornada indenizada | 60 | 0 |
| Previsto | 480 | 480 |

Fontes do medido: x_2, `/dias_que_mudam`, dia 16. Gabarito derivado de `app/docs/LEIS.md:117-119` e `app/ponto/motor_calculo_v2.py:1928-1948,3054-3099,3147-3162`.

O segundo par contribui com 1.287 min trabalhados e 480 min noturnos reduzidos. Integralmente posterior ao marco de saída da jornada do dia 16, sua base de HE é zero. A cauda também não gera intrajornada indenizada quando a base está zerada. (`app/ponto/motor_calculo_v2.py:3054-3099`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:264-276`).

**Há um segundo defeito a enfrentar na cura.** Se apenas corrigirmos o dia do juiz, a L-084 do par poderá afastar a janela. As duas pontas desse segundo par estarão distantes dos marcos do dia 16. Pela L-084 do dia inteiro, a primeira entrada está a aproximadamente cinco minutos do marco. Portanto, apenas uma ponta está distante. (`app/docs/LEIS.md:118`, `app/ponto/motor_calculo_v2.py:1743-1785,2186-2203`).

A recusa original cobre cinco minutos. A pendência deve ser reapurada pela autoridade existente, considerando seu limite cadastrado. O valor exato da nova pendência está [nao verificado]. (`app/docs/PROMPTS.md:1226,1228`, `app/ponto/portas/he.py:461-469`).

O corte posterior da entrada antecipada pode acrescentar 4,622 min trabalhados, conforme a classe aplicável. Sua incidência neste caso está [nao verificado]. (`app/docs/CORTES.md:704,715`).

## 3. PRONTO — não cumprido

| Condição | Veredito |
|---|---|
| HE paga literalmente sem decisão | Delta medido de zero. |
| HE paga sem autorização | Aumento de 747 min, integralmente em HE recusada. |
| Dobra devida pelo ciclo | Sem alteração no caso col879. |
| Regressão criada pela volta | Provada. Na main, HE zero. No candidato, HE de 747 min. |

Fonte: x_2, `/he_por_colab_comp`; critério em `x_3_aval_1320.txt:1-5` e `CLAUDE.md:162-170`.

A coluna estrita `sem_decisao` passa no caso medido. O objetivo expresso do aval, impedir HE crua, falha perante a HE recusada. Independentemente dessa interpretação do contador, a regressão financeira criada pela volta bloqueia o pouso pelo PRINCÍPIO 7b. (`app/docs/LEIS.md:117`, `CLAUDE.md:162-170`).

Além disso, os 10.019 dias sem leitura do motor impedem certificar o PRONTO integral de frota. O censo do sucessor também não demonstra a pertença perante o predecessor, justamente o mecanismo que produziu o caso col879. Certificação integral [nao verificado]. (`app/ponto/motor_calculo_v2.py:2665-2693`).

## 4. As três saídas

| Saída | A lei permite? | Efeito sobre os demais 18 |
|---|---|---|
| Cura estrutural no juiz e no consumidor financeiro | **Sim, mediante o ! necessário.** | Devem conservar seus resultados corretos. Impacto efetivo [nao verificado]. |
| Lista ao DP pela L-099 | **Sim, como destino da pendência e comunicação do impacto.** | Conserva os resultados atuais, inclusive o erro financeiro de col879. |
| Restringir o fechamento com aviso quando o motor herdaria o dia | **Não.** Contraria a regra da classe e reproduz no pareador um julgamento financeiro. | Um filtro que reproduzisse exatamente a divergência conservaria os 18 observados. Um filtro pelo vão pode alcançar outros pares [nao verificado]. |

Referências: `app/docs/LEIS.md:124,146`, `app/docs/CORTES.md:710,713-714`, `CLAUDE.md:11-15,162-179,233-238`.

A ENTRADA-DE-OBRA determina lista ao DP para ocorrências abaixo de dez colaboradores sem dinheiro errado já exportado. Aqui existe uma particularidade decisiva: o erro foi introduzido pela própria fatia em execução. O PRINCÍPIO 7b obriga resolver essa regressão antes do pouso. A abertura de uma obra nova seria indevida. (`CLAUDE.md:158-170,233-238`). [nao verificado]

MENOS-E-MAIS favorece aproveitar a autoridade de vão já determinada pelo QUATRO-B. Copiar o predicado de seis horas para `turnos.py` criaria dois juízes. Impedir o fechamento para evitar a manifestação do erro financeiro contrariaria o TETO-VIRA-AVISO. (`CLAUDE.md:11-15,175-179`, `app/docs/PROMPTS.md:3497`, `app/docs/CORTES.md:710`).

## 5. Os cinco testes vermelhos [nao verificado]

| Teste | Decisão | [nao verificado]
|---|---|
| `test_x2_pertenca_dos_pares_seguintes_pela_porta` | **Corrigir a expectativa pela lei.** Nos três casos com vão de 30 min, ambos os pares pertencem a D. Preservar os pares e suas durações de 870 e 180 min, exigir total realizado de 1.050 min em D e conferir o mesmo dia financeiro. O controle D+2 permanece. |
| `test_n9_janela_desligada_contraexemplo_do_diff` | Mantém zero HE nova. Contraexemplo 120/168. |
| `test_n9_janela_sem_vigencia_contraexemplo_do_diff` | Mantém zero HE nova nos dois subcasos. Contraexemplo 120/168. |
| `test_n9_saida_desligada_contraexemplo_do_diff` | Mantém zero HE nova. Contraexemplo 48/0. |
| `test_n9_janela_integral_afastada_pela_l084` | Mantém zero HE nova. Contraexemplo 120/708. |

Referências: `app/ponto/tests/test_teto_vira_aviso.py:471-514,643-707`, `app/docs/PROMPTS.md:3497`, aval x_3.

O primeiro exige corrigir o juiz. O motor já publica D nas três geometrias. Os quatro N9, preservado o fechamento autorizado, exigem cura financeira no motor. Seus testes devem continuar cobrando os minutos trabalhados e a intrajornada devida, além de HE zero. (`app/ponto/tests/test_teto_vira_aviso.py:505-514,643-707`, `app/ponto/motor_calculo_v2.py:3044-3162`).

Rever também os casos de pausa deslocada e N8 quanto à pertença, preservando o julgamento das identidades e a separação física dos pares. (`app/ponto/tests/test_teto_vira_aviso.py:230-251,516-537`).

## 6. Decisão

**DECIDIDO PELA LEI L-085, L-097, QUATRO-B-0412-1335 e PRINCÍPIO 7b: redesenhar a cura pela autoridade única do dia da jornada, preservando o fechamento pela classe e corrigindo o pagamento | contestavel.**

O `!` anterior de 2663–2690 não está eficaz, pois sua condição de pouso do comboio não se cumpriu. O aval de 2691 pertence à VAO-DA-JORNADA-JUIZ e exige valor igual. (`app/docs/PROMPTS.md:3497,3609,3787`, `app/docs/BACKLOG.md:2397`, anexo x_4).

**Pedido pronto ao Ronald**

> PAREI: ! MOTOR-LE-O-TURNO. Autoriza corrigir `app/ponto/motor_calculo_v2.py:2663-2693`, incluindo o encaixe com a VAO-DA-JORNADA-JUIZ, e os pontos financeiros `:1562-1567`, `:1743-1795`, `:1820-1838`, `:1928-1948` e `:3044-3162`, conforme os REDs?
>
> Dos 19 pares com aviso, um colaborador apresenta regressão medida. Col879 ganhou 747 min de HE recusada, sendo 120 HE50 e 627 HE100. A jornada pertence a 16/10. A autorização de 17/10 não a alcança.
>
> A cura faz o motor ler a pertença e a decisão da mesma autoridade, aplica a L-084 pelas pontas do dia e preserva trabalhadas, noturnas e dobra devida. O `!` anterior dependia de um comboio que não pousou. [nao verificado]

Referências do pedido: `app/docs/PROMPTS.md:3787`, `CLAUDE.md:189-192`, x_1:19 e x_2.

## 7. Brief do próximo construtor — sem !

- Escrever o RED de col879 pela porta real, com dois pares identificados, ambos em 16/10, decisões distintas nos dias 16 e 17 e cobrança do gabarito financeiro acima. (`CLAUDE.md:18-19`, `app/ponto/tests/test_teto_vira_aviso.py:471-514`).
- Corrigir as expectativas de pertença pela lei, conservar os quatro N9 e o controle de dobra de 432 min. (`app/ponto/tests/test_teto_vira_aviso.py:471-514,588-595,643-707`).
- Preparar o censo pelo predecessor, pelo sucessor e pelo dia financeiro da autoridade, cobrindo todos os dias das três competências abertas. (`app/docs/CORTES.md:713-714`, `app/ponto/motor_calculo_v2.py:2663-2693`).

### Mutantes sobreviventes

| Mutante | Caso faltante |
|---|---|
| `r_sem_l084` | Escala 21:30–05:42, E às 13:00 de D e S às 10:00 de D+1. Distâncias de 510 e 258 min, vão de 1.260 min contra teto ordinário de 732. Exigir fechamento ordinário, C9 vazio e nenhuma declaração de excesso. Controle positivo com E às 18:30, exatamente 180 min do marco, deve produzir aviso. |
| `sem_excesso` | Véspera 23:00–11:00, civil 04:00–06:00, E 00:00 e S 06:30. Vão de 390 min, teto civil 360 e teto efetivo da véspera 960. Exigir carimbo de separado antes da entrada em O68b, recuperação final na véspera e C9 vazio. A recuperação pode ocultar o mutante na saída final. |

Referências: `app/ponto/turnos.py:334-347,1243-1252,1455-1466,1515-1518`, `app/ponto/tests/test_teto_vira_aviso.py:141-157`.

Diff literal dos mutantes e certificação de sua morte [nao verificado].

---

**Limites da leitura.** A cópia fornecida está no diretório do hash informado, mas está sem metadados `.git`. Identidade independente do HEAD [nao verificado]. Os cortes posteriores ausentes da cópia foram considerados pelos anexos fornecidos. Execução dos testes, cura e novo DIFF [nao verificado]. [nao verificado]

Nenhum arquivo criado, editado ou apagado.

## 18/12 22:17 · sessao ac762237fb7c · - · - · origem=Ronald (tmux)

## Testes e próximos REDs [nao verificado]

- `test_x2_pertenca_dos_pares_seguintes_pela_porta`: corrigir os três casos de vão de 30 min para a jornada iniciada em D, inclusive no juiz e no financeiro. Preservar identidade dos pares, durações individuais de 870 e 180 min e controle D+2. Fundamento: L-085 e herança de 6 h. (`app/ponto/tests/test_teto_vira_aviso.py:471-514`, `app/docs/PROMPTS.md:3401`, `app/docs/LEIS.md:119`).
- Os quatro métodos N9 mantêm a exigência de zero HE nova sem decisão, conforme o PRONTO do aval x_3. Mantido o fechamento dos pares, exigem cura financeira no motor.

| Teste | HE50/HE100 previstas pelo motor | HE50/HE100 exigidas | [nao verificado]
|---|---:|---:|
| Janela desligada (:643) | 120/168 | 0/0 |
| Janela sem vigência (:656) | 120/168 | 0/0 |
| Saída desligada (:668) | 48/0 | 0/0 |
| Janela afastada pela L-084 (:677) | 120/708 | 0/0 |

Referências: `app/ponto/tests/test_teto_vira_aviso.py:643-707`, anexo x_6. Execução individual [nao verificado].

A dobra devida continua com controle de 432 min. (`app/ponto/tests/test_teto_vira_aviso.py:588-595`).

**Casos para os mutantes**

- `r_sem_l084`: escala 21:30–05:42, E às 13:00 de D, S às 10:00 de D+1. Distâncias de 510 e 258 min, vão de 1.260 contra teto ordinário de 732. Ambas as pontas afastadas pela L-084. Exigir fecho ordinário em D, C9 vazio e nenhuma declaração de excesso. (`app/ponto/turnos.py:334-347,1243-1252,1442-1457`).
- `sem_excesso`, se remove a condição da linha 1456: véspera 23:00–11:00, civil 04:00–06:00, E 00:00/S 06:30. Vão de 390 excede teto civil de 360, cabe no teto efetivo de 960. A recuperação O68b pode tornar o mutante indistinguível no resultado final. Acrescentar ao controle existente uma testemunha que exija o carimbo civil SEPARADO na entrada de O68b, com recuperação final na véspera e C9 vazio. (`app/ponto/tests/test_teto_vira_aviso.py:141-157`, `app/ponto/turnos.py:1455-1466,1069-1088,1515-1518`).

Diff literal dos dois mutantes e certificação da morte [nao verificado].

## 18/12 22:17 · sessao 67d8668d165f · - · - · origem=Ronald (tmux)

- **Dia 16/10, pela pertença da jornada:** a autorização de 17/10 não se transfere. A janela deve consultar o mesmo dia que recebe o pagamento. (`app/ponto/motor_calculo_v2.py:1039-1055,1714-1737,1827-1838`; `app/docs/LEIS.md:117,119`).
- **Rubricas esperadas no dia 16:** 1.767 min trabalhados, 891,428571 min noturnos legais, HE50, HE100, respectivas noturnas, dobra e intrajornada indenizada zeradas. O segundo par contribui com 1.287 min trabalhados e 480 min noturnos, integralmente após o marco de saída de 17/10 às 05:00. A cauda não gera intra indenizada sem autorização. (`app/ponto/motor_calculo_v2.py:1928-1948,3054-3099`; `app/ponto/calculador/regras.py:850-868`; valores do anexo x_2).
- **Atenção à cura:** deslocar o dia do juiz sozinho afastaria a janela pela L-084 do par no HEAD, pois ambas as pontas do segundo par ficariam distantes. Pela L-084 do dia inteiro, a primeira entrada está somente 4,622 min distante e apenas a última saída está longe. A lei não autoriza afastar a janela nesse caso. (`app/docs/LEIS.md:118`; `app/ponto/motor_calculo_v2.py:1743-1785,2186-2203`).
- A recusa sistêmica de 5 min deve ser revista se a pendência viva ultrapassar o limite cadastrado, mantendo a trilha. Os 747 min pagos indevidamente não representam automaticamente o valor da pendência. O limite de decisão, a pendência rejulgada e o resultado financeiro executado estão [nao verificado]. (`app/docs/PROMPTS.md:1226,1228`; `app/ponto/portas/he.py:461-520`).
- O corte da entrada antecipada em obra própria pode acrescentar 4,622 min trabalhados conforme a classe aplicável, totalizando 1.771,622 min; aplicação ao caso [nao verificado]. (`app/docs/CORTES.md:704,715`).

## 18/12 22:17 · sessao c379b75ff3db · - · - · origem=Ronald (tmux)

**16/10 é o dia da jornada.** O vão real de 180 minutos satisfaz a regra de continuidade de 6 h, vinculada à L-085. O corte de 11 h do V3 foi substituído pelo V6, reafirmado após encerramento da PAR. A regra posterior de evidência de fim da jornada usa o vão instantâneo e exige autoridade única. (`LEIS.md:119`, `PROMPTS.md:2829,2852,3494,3497`, `CORTES.md:710`).

O juiz atual usa o dia civil quando a entrada ocorre depois do marco final da véspera. Aqui, 08:00 supera 05:00. O motor, corretamente quanto à pertença deste par, herda 16/10. A autorização de 17/10 não autoriza esse trabalho. (`turnos.py:293-317`, `motor_calculo_v2.py:2663-2693`).

A solução estrutural deve corrigir a autoridade do dia, reaproveitando a autoridade de vão prevista no QUATRO-B, e impedir pagamento de HE recusada. O `!` antigo do vão exige valor igual e pertence à VAO-DA-JORNADA-JUIZ. O `!` condicionado das linhas 2663–2690 continua ineficaz. (`PROMPTS.md:3497,3609,3787`, `BACKLOG.md:2397,2538`).

Limitar o fecho com aviso para esconder a herança contrariaria o alcance pela classe e o teto convertido em aviso. Reproduzir o predicado do motor em `turnos.py` criaria uma segunda autoridade. A lista ao DP é cabível para diferenças e dados, mas insuficiente para divergência estrutural. (`CORTES.md:710,714`, `LEIS.md:124,146,156`, `PROMPTS.md:3497`).

Os outros 18 já apresentam concordância de dia e HE zero segundo o anexo x_1. O impacto de uma cura geral ou filtro por vão sobre seus predecessores e os 10.019 dias sem leitura do motor está [nao verificado].

## 18/12 22:15 · sessao cd1d67e1783c · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: completar a invalidação das respostas da gaveta diante de qualquer troca de recorte ou escritor | onde: app/templates/core/_drawer_generico.html:12-48

## 1. Conferência do laudo anterior

| Item de s14 | Resultado em s16 | Evidência |
|---|---|---|
| Bloqueio 1 — Resposta antiga na gaveta da Folha | **Fechou no cenário original** | `app/templates/core/_drawer_generico.html:30-48,83-89` |
| Fila 1 — Navegação e recortes parciais | Aberta | `app/templates/ponto/fechamento.html:37-60` |
| Fila 2 — Visibilidade e sanitização | Aberta | `app/folha/views.py:134-145,348-361,622-626` |
| Fila 3 — Custo da prévia automática | Aberta | `app/folha/fora_da_folha.py:150-178` |
| Fila 4 — Fixture sem produtor vivo | Aberta | `app/folha/tests/test_volta_do_fechamento.py:186-193` |
| Fila 5 — Limites do selo | Aberta, com melhora | `app/folha/tests/test_fechamento_para_folha.py:567-652` |
| Fila 6 — Competência civil e relógio | Aberta | `app/folha/views.py:93-105` |
| Fila 7 — Comentário falso | Aberta | `app/templates/folha/retrato_folha.html:26` |

A cura de s15 efetivamente impede que uma abertura superada escreva o fragmento, execute o callback ou entregue o corpo pela promessa. Fechar também invalida a abertura pendente. `app/templates/core/_drawer_generico.html:12-48,83-89`

## 2. PRONTO

| Caminho | Resultado |
|---|---|
| Fechamento → atalho Exportar | Preserva o trio selecionado no clique. `app/templates/ponto/fechamento.html:88` |
| Fechamento → menu Folha | Preserva o mesmo trio. `app/templates/base.html:259,345-356` |
| Fechamento → Voltar à Folha | Recupera o recorte empacotado na ida. `app/templates/folha/index.html:18-24,44-57` |
| Fechamento → Voltar a Exportar | Recupera o recorte quando existe envelope de origem. `app/folha/views.py:405-414,738-745` |
| Retrato → menu Folha | Recupera o recorte inicial ou o selecionado posteriormente. `app/templates/folha/retrato_folha.html:28-50` |

**O clique específico do aval está atendido pelo código.** Uma empresa visível em 11/2026 chega selecionada em ambas as telas, inclusive quando o mês civil é dezembro. `app/folha/views.py:95-105` `app/folha/tests/test_fechamento_para_folha.py:173-207,333-347`

Execução com J.A em produção [nao verificado].

**FILA 1 — Perdas de recorte restantes.**

- Todas as empresas em 11/2026 abre Folha sem empresa, no mês civil. `app/folha/views.py:99-105`
- Filtrar no Fechamento perde o envelope de volta. Avançar competência conserva o envelope anterior. `app/templates/ponto/fechamento.html:37-60`
- Abrir pelo menu de contexto do navegador pode utilizar o endereço anterior à troca, pois a atualização ocorre no evento `click`. `app/templates/base.html:345-356`
- Partir de Todas as empresas e selecionar E mantém o atalho Raio-X ausente até submeter o filtro. `app/templates/ponto/fechamento.html:53-60,89`

## 3. SEMÂNTICA

| Etapa | Escritor ou leitor |
|---|---|
| Chegada | `_seletores_folha` resolve o GET e a seleção visível. `app/folha/views.py:88-113` |
| Formulário | Os seletores recebem o trio resolvido. `app/templates/folha/index.html:95-129` `app/templates/folha/exportar.html:28-49` |
| Prévia | HTMX envia o trio e `dias_que_seguram` classifica a competência. `app/folha/views.py:348-361` |
| POST | Os campos do formulário principal ou os ocultos da prévia fornecem o trio. `app/templates/folha/index.html:87-137` `app/folha/views.py:465-475` |
| TXT | O POST sanitizado alimenta a classificação, a montagem, o nome e o registro do arquivo. `app/folha/views.py:134-158,204-210,260-303` |

Com corte 21, competência 11/2026 significa 21/10–20/11. O valor padrão da chegada continua sendo o mês civil. `app/ponto/janelas.py:22-45` `app/folha/views.py:93-105`

A prévia antiga é removida quando os seletores mudam. Os formulários ficam independentes e o TXT utiliza os parâmetros efetivamente submetidos. O contraexemplo do POST contendo a empresa anterior permanece corrigido. `app/templates/folha/index.html:85-99` `app/templates/folha/exportar.html:23-27` `app/folha/tests/test_fechamento_para_folha.py:361-416`

TXT incorreto efetivamente gerado em produção [nao verificado].

## 4. VISIBILIDADE

| Entrada | Resultado na chegada |
|---|---|
| Usuário sem a ação necessária | Redirecionamento ao dashboard. `app/folha/views.py:117-122,480-482` |
| Empresa inexistente, inativa ou de diagnóstico | Empresa vazia, competência civil. `app/folha/views.py:95-105` `app/colaboradores/queries.py:78-87` |
| Empresa textual ou ID excessivo | Mesmo fallback. `app/core/sanitiza.py:11-27` |
| Empresa válida, mês 0 ou 13 | Mês civil. `app/core/sanitiza.py:30-31` |
| Empresa válida, ano fora de 2000–2100 | Ano civil. `app/core/sanitiza.py:34-35` |
| Somente empresa válida | Mês e ano civis. `app/folha/views.py:99-105` |
| Somente mês e ano | Empresa vazia, competência civil. `app/folha/views.py:99-105` |

**FILA 2 — Portas diretas com validações diferentes.**

- A prévia consulta `Empresa.objects.get` e converte mês e ano com `int`. Empresa inativa pode ser consultada e mês 13 pode provocar erro na janela. `app/folha/views.py:348-361` `app/ponto/janelas.py:22-33`
- O Raio-X entrega o ID bruto ao ORM. `empresa=lixo` pode falhar antes da validação de competência. `app/folha/views.py:622-626`
- O POST sanitiza competência, mas consulta o gerente geral de empresas. O Retrato também consulta esse gerente. `app/folha/views.py:134-145` `app/folha/views_retrato.py:149-166`

A visibilidade do dropdown é determinada pela atividade e pelo CNPJ. O RBAC verifica ações do usuário. `app/colaboradores/queries.py:78-87` `app/colaboradores/mixins.py:322-331`

O código SaaS configura isolamento por schema. Vazamento entre clientes e aplicação dessa configuração na produção [nao verificado]. `app/config/settings/saas.py:34-95`

## 5. CHEGADA SEM RECORTE

O menu das demais telas conserva o comportamento da main descrito no diff fornecido. Empresa vazia, mês e ano civis, sem prévia automática. `app/templates/base.html:259` `app/folha/views.py:93-105` `app/templates/folha/index.html:97` `app/templates/folha/exportar.html:30`

**FILA 3 — Custo automático.** Uma empresa válida na chegada dispara a classificação de exportação e o detalhamento individual dos dias retidos. `app/folha/views.py:361` `app/folha/fora_da_folha.py:150-178`

A prévia consulta o estado da porta. O disparo da medição e o registro da exportação pertencem ao caminho POST. `app/folha/porta_export.py:1367-1459` `app/folha/views.py:156-158,298-303`

Custo real para J.A [nao verificado].

## 6. CASCAS

- São duas cascas distintas. A autoridade `app_shell` fornece `base_tpl`. As telas Folha, Exportar, Fechamento e Retrato estendem diretamente `base.html`. `app/core/context_processors.py:194-210` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1` `app/templates/ponto/fechamento.html:1` `app/templates/folha/retrato_folha.html:1`
- Os blocos novos do menu ficam vazios nas demais telas administrativas. O ouvinte retorna quando inexiste formulário associado. `app/templates/base.html:259,345-348`
- O Retrato mantém seu formulário durante as substituições parciais HTMX. O selo exercita trocas sucessivas da empresa e competência. `app/templates/folha/retrato_folha.html:36-55` `app/folha/tests/test_fechamento_para_folha.py:282-331`
- Voltar pelo navegador pode reconstruir o recorte original da URL. O `pageshow` força recarga em restauração do cache e a URL prevalece sobre a preferência. Permanece na fila 1. `app/static/pwa.js:431` `app/folha/views_retrato.py:155-159`

Smoke de restauração pelo navegador, página inteira inserida por HTMX e WebView [nao verificado].

## 7. RAIO-X

| Caso | Resultado |
|---|---|
| Troca em Exportar | Limpa prévia e Raio-X, cancela a resposta pendente. `app/templates/folha/exportar.html:23-27` |
| Prévia e Raio-X simultâneos | Sincronizações independentes. `app/templates/folha/exportar.html:24,56` |
| Dois cliques em Exportar | `hx-sync` substitui a requisição anterior. `app/templates/folha/exportar.html:56` |
| Dois cliques na gaveta | Apenas a abertura vigente escreve. `app/templates/core/_drawer_generico.html:12-48` |
| Fechar e reabrir com outro recorte | Resposta e erro antigos são descartados. `app/templates/core/_drawer_generico.html:30-48,83-89` |
| Todas as empresas | Exportar devolve mensagem de seleção e Folha exige empresa. `app/folha/views.py:622-626` `app/templates/folha/index.html:34-38` |
| Cabeçalho | A razão social passa por `escape` no produtor comum do fragmento. `app/folha/views.py:674-678` |

### BLOQUEIA 1 — Troca de recorte com a gaveta ainda aberta

Contraexemplo deduzido do código.

1. Abrir Raio-X de E, 11/2026. `app/templates/folha/index.html:30-38`
2. Alcançar pelo teclado o seletor de mês e trocar para outubro. A gaveta utiliza uma sobreposição visual e os campos da página continuam habilitados. `app/templates/core/_drawer_generico.html:3-9,16-22` `app/templates/folha/index.html:91-129`
3. A troca limpa somente a prévia. A abertura do Raio-X permanece vigente e sua resposta de novembro ainda pode ser escrita. `app/templates/folha/index.html:91-92` `app/templates/core/_drawer_generico.html:30-31`

O contrato de acompanhar toda troca de recorte permanece incompleto nesse caminho. A reprodução pelo teclado em navegador [nao verificado].

## 7b. GAVETA GENÉRICA

### Censo dos chamadores

| Chamador | Efeito da cura |
|---|---|
| Folha, Raio-X e Rescisão | Prevalece a última abertura. `app/templates/folha/index.html:16,37-38` |
| Retrato, Raio-X e ficha | Mesmo comportamento. `app/templates/folha/_retrato_barra.html:74` `app/templates/folha/_retrato_lista.html:61` `app/templates/folha/_retrato_raiox.html:70` |
| Retrato, editor | O callback ativa o script somente na abertura vigente. `app/templates/folha/_retrato_o_que_fazer.html:79-86` |
| Atendimento, arquivados e validação em lote | A abertura superada perde o direito de escrever. `app/templates/chamados/meu_atendimento.html:45` `app/templates/chamados/painel_gestao.html:17,435` |
| Atendimento, Raio-X | O callback instala os eventos das linhas vigentes. `app/templates/chamados/painel_gestao.html:647-660` `app/templates/chamados/partials/_raiox_lente.html:5` |
| Holerites | As aberturas iniciais passam pela proteção. `app/templates/holerite/_quadrinho_celula.html:17` `app/templates/holerite/historico_lotes.html:7` `app/templates/holerite/lista_dp.html:12` |
| Ausências e férias | Prevalece a última ficha solicitada. `app/templates/ponto/ausencias.html:229` `app/templates/ferias/lista.html:81` |
| Benefícios e diagnósticos | Prevalece o último painel solicitado. `app/templates/colaboradores/beneficios_lista.html:86` `app/templates/colaboradores/partials/_ps_linha.html:4` `app/templates/colaboradores/partials/pendencias_disputa.html:10` |
| Cadastro | O consumidor da promessa verifica `corpo` antes de restaurar o calendário. `app/templates/core/_drawer_generico.html:124-132` |
| Postos | O callback inicializa o mapa da abertura vigente. `app/templates/colaboradores/postos.html:65-73` |

A restauração de posição pode provocar outra abertura durante o evento `contexto-volta:conteudo`. A verificação posterior ao evento protege o retorno da primeira promessa. `app/templates/core/_posicao_volta.html:144-165` `app/templates/core/_drawer_generico.html:42-43`

Dependência legítima de executar uma resposta superada depois de fechar [nao verificado].

### BLOQUEIA 2 — Escritores concorrentes fora da proteção

Há produtores efetivos capazes de substituir o conteúdo da abertura vigente.

**Contraexemplo em Postos**

1. Abrir posto A e solicitar um vínculo ou desvínculo. `app/templates/colaboradores/postos.html:65,129-136`
2. Fechar a gaveta e abrir posto B. `app/templates/core/_drawer_generico.html:83-89` `app/templates/colaboradores/postos.html:65`
3. O POST de A retorna seu painel, e `reinjeta` busca o corpo global e escreve nele. O B pode estar selecionado na lista enquanto o painel exibe A. `app/colaboradores/views.py:693-746` `app/templates/colaboradores/postos.html:63-65,94-101`

**Contraexemplo em Holerites**

O DP inicia a análise de um lote, fecha a gaveta e abre o quadrinho de outra empresa. O POST anterior conserva como alvo `#drawer-geral-corpo`. Seu retorno contém o progresso ou a prévia do lote anterior, podendo substituir o conteúdo sob o título da empresa posterior. Há formulário de publicação com o ID daquele lote. `app/templates/holerite/_lote_drawer.html:17-19` `app/templates/holerite/_quadrinho_celula.html:17` `app/holerite/views.py:1724-1735` `app/templates/holerite/_lote_progresso.html:120-124`

O HTMX local conserva o alvo no contexto da requisição. A identidade criada por s15 é verificada somente dentro da cadeia de `abrirDrawer`. `app/core/tests/vendor/htmx-1.9.10.min.js:1` `app/templates/core/_drawer_generico.html:23-48`

São caminhos preexistentes, com mistura de conteúdo ainda possível após a cura compartilhada. Ocorrência real ou publicação de lote errado [nao verificado].

Outros escritores diretos encontrados:

- Mapas escrevem título e corpo sem trocar a identidade da abertura. `app/templates/chamados/fio_colaborador.html:312-318` `app/templates/chamados/painel_gestao.html:606-612` `app/static/js/geo-colab-map.js:33-44`
- Buscas internas de arquivados escrevem no corpo global quando recebem resposta. Ativação desses scripts pelo fluxo normal da gaveta [nao verificado]. `app/templates/chamados/partials/_busca_arquivados.html:64-72` `app/templates/chamados/partials/_meus_arquivados.html:45-52`

### FILA 8 — Reinjeção do script e cobertura das duas cascas

Ambas incluem o mesmo partial, portanto recebem a cura. `app/templates/base.html:416` `app/templates/base_app.html:154`

Se o script executar novamente no mesmo documento, reinicializa `aberturaDrawerAtual` e registra ouvintes adicionais. Uma abertura pendente pode ser invalidada pela reinicialização. Dois ouvintes de Escape também podem fechar o lightbox e a gaveta no mesmo gesto. `app/templates/core/_drawer_generico.html:12,90-97,138-140`

Reinserção efetiva preservando a gaveta anterior em produção [nao verificado].

## 8. SELO

O anexo informa **50 testes verdes, RED de s15 com quatro falhas e dez mutantes mortos**, dos quais cinco pertencem à cura da gaveta. `x_3_red_mutantes.txt:1-12` [nao verificado]

Os novos testes mordem pela regra: [nao verificado]

- Identidade do fragmento preservada após resposta atrasada.
- Ausência de callback e evento da abertura superada.
- Promessa antiga resolvida com `undefined`.
- Uma única escrita e sequência correta de processamento na abertura vigente.

`app/folha/tests/test_fechamento_para_folha.py:592-603,635-652`

**FILA 4 — Fixture impossível pelo produtor vivo.** A retenção `nao_aprovado` continua sendo fabricada pelo mock para fazer nascer uma seta. O juiz declara aprovação como consequência da geração e deixou de emitir esse motivo. `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:879-892,968-972`

**FILA 5 — Limites do selo.** As empresas da fixture são representáveis pelo modelo. Os testes novos entregam fragmentos reais, mas a elegibilidade é fabricada nos testes de prévia, o POST é interceptado e a preferência testada usa chave artificial. `app/colaboradores/models.py:40-44` `app/folha/tests/test_fechamento_para_folha.py:164-207,398-416,567-574`

## 9. CLASSES HISTÓRICAS

**FILA 6 — Competência civil e relógio.** Em 25/12/2026, com corte 21 e somente empresa no GET, a Folha seleciona 12/2026 enquanto `janela_atual` responde 01/2027. O desvio segue registrado no juiz K8. `app/folha/views.py:93-105` `app/ponto/janelas.py:36-45,72-75` `app/core/juizes.py:837`

Permanece também a leitura independente do relógio entre classificação e detalhamento dos dias. `app/folha/fora_da_folha.py:141-152` `app/folha/export.py:1432-1439`

**FILA 7 — Comentário falso.** O Retrato afirma estar fora do menu, embora seja o destino de Fechamento. `app/templates/folha/retrato_folha.html:26` `app/templates/base.html:153`

| Classe histórica | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas em `_seletores_folha`. Fila 6. |
| Derivação paralela | Bloqueios 1 e 2, fila 1. |
| Relógio fora da borda | Fila 6. |
| Selo sem mordida | Filas 4 e 5. |
| Campo com dois significados | Fila 6. |
| Órfão deixado pela volta | Fila 4. |
| Comentário falso | Fila 7. |

**Veredito:** o clique do aval e o bloqueio anterior estão corrigidos no código. A gaveta ainda admite divergência por troca de recorte sem fechamento e por escritores concorrentes que escapam à identidade da abertura. `app/templates/folha/index.html:34-38,91-99` `app/templates/core/_drawer_generico.html:12-48` `app/templates/colaboradores/postos.html:94-101`

Identidade Git do hash, execução independente da suíte e efeitos em produção [nao verificado]. [nao verificado]

## 18/12 22:14 · sessao c1f151c4036d · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e sessao rodar selo integral | onde: bin/disjuntor.py:2930

## 1. Diff por função

| Local | Alteração |
|---|---|
| `bin/disjuntor.py:2930` | `_b4_transicao` concentra a observação e a transição de estado sob a mesma trava nas duas portas. Remove somente `b4_para` quando desarmada. |
| `bin/disjuntor.py:2958` | Recupera a observação e o AVISO quando o estado está indisponível. Confere `gravou` e registra a falha de desarme. |
| `bin/disjuntor.py:2972` | `b4_decide` utiliza a transição comum e preserva a negativa do Agent com escada armada. |
| `bin/disjuntor.py:2997` | `b4_stop` utiliza a mesma transição, com a guarda DIFF/apply e a autorização por handoff. |
| `bin/tests/test_hook_stop_vivo.sh:51` | Confere a existência do hook após a escolha da cópia. |
| `bin/tests/test_hook_stop_vivo.sh:59` | Exige RC 0 e decisão recém-gravada na trilha temporária. O silêncio exige `ALLOW fila 1 vazia`. |
| `bin/tests/test_disjuntor.sh:747` | Rearme serial com reset absoluto fixo. |
| `bin/tests/test_disjuntor.sh:767` | Testemunhas novas de concorrência, indisponibilidade, persistência e ilegibilidade. |
| `bin/tests/test_disjuntor.sh:1017` | Fotografia adicional dos logs após o controle e testes de execução defeituosa do hook copiado. |
| `bin/tests/test_disjuntor.sh:2623` | Mutantes adaptados ao redesenho e novas cobranças registradas no inventário. |

O auxiliar `_b4_desarma` foi retirado. A transição usa o escritor existente `_com_estado`. `bin/disjuntor.py:367`, `:2930`.

## 2. RED e cura

Os casos foram executados com `python -B` e `PYTHONDONTWRITEBYTECODE=1`, extraindo as funções do selo candidato e utilizando cópias temporárias dos instrumentos.

**Base:** 11 passaram e quatro falharam.

**Cura:** 15 passaram.

| Caso | RC base | RC cura | Referência |
|---|---:|---:|---|
| `escada_rearme_concorrente` | 1 | 0 | `bin/tests/test_disjuntor.sh:767` |
| `escada_estado_indisponivel` | 1 | 0 | `bin/tests/test_disjuntor.sh:836` |
| `escada_desarme_sem_gravar` | 1 | 0 | `bin/tests/test_disjuntor.sh:866` |
| `escada_rearme_ilegivel` | 0 | 0 | `bin/tests/test_disjuntor.sh:914` |
| `hook_stop_vivo_execucao` | 1 | 0 | `bin/tests/test_disjuntor.sh:1041` |
| `hook_stop_vivo_isolado` | 0 | 0 | `bin/tests/test_disjuntor.sh:1017` |
| `escada_rearme` | 0 | 0 | `bin/tests/test_disjuntor.sh:747` |
| `escada_cota` | 0 | 0 | `bin/tests/test_disjuntor.sh:687` |
| `escada_estado_sem_disparo` | 0 | 0 | `bin/tests/test_disjuntor.sh:954` |
| `escada_leitura` | 0 | 0 | `bin/tests/test_disjuntor.sh:975` |
| `escada_aviso_stop` | 0 | 0 | `bin/tests/test_disjuntor.sh:1003` |
| `escada_aviso_precisao` | 0 | 0 | `bin/tests/test_disjuntor.sh:1011` |
| `b4` | 0 | 0 | `bin/tests/test_disjuntor.sh:623` |
| `b4_sem_freio` | 0 | 0 | `bin/tests/test_disjuntor.sh:1092` |
| `escada_palavra` | 0 | 0 | `bin/tests/test_disjuntor.sh:673` |

Saídas completas em [base.log](/tmp/tmp.tIZwwEjLUA/c4-prova/base.log) e [cura.log](/tmp/tmp.tIZwwEjLUA/c4-prova/cura.log).

### Diagnósticos do RED

**D2 — concorrência.** A base apresentou:

```text
Agent: disparo posterior apagado: {'sentinela': 42}
Stop: disparo posterior apagado: {'sentinela': 42}
```

A sincronização utiliza eventos de leitura, contenção da trava e conclusão do Stop concorrente. `bin/tests/test_disjuntor.sh:767`.

**D3 — estado indisponível e persistência.** A base apresentou:

```text
trava/80: Agent nao passou com AVISO novo [nao verificado]
trava/ilegivel: Agent nao passou com AVISO novo [nao verificado]
ilegivel/80: Agent nao passou com AVISO novo [nao verificado]
ilegivel/ilegivel: Agent nao passou com AVISO novo [nao verificado]
Agent: confirmacao da falha de desarme ausente
Stop: confirmacao da falha de desarme ausente
```

A falha de persistência foi reproduzida por `PermissionError` injetado no `os.replace` do estado. A testemunha verifica os bytes conservados no disco, a linha de diagnóstico, a tentativa seguinte e a exigência de novo handoff. `bin/tests/test_disjuntor.sh:836`, `:866`.

**D4 — RED já verde na base.** As cinco formas de ilegibilidade, partindo de disparo atendido, passaram também na base. A testemunha foi mantida e derruba os mutantes que condicionam o desarme à medida legível ou apagam as demais chaves. `bin/tests/test_disjuntor.sh:914`.

**D5 — execução do selo.** A base aceitou os quatro hooks defeituosos com RC 0. Saída na cura:

```text
ausente: selo vermelho (rc=1)
rc: selo vermelho (rc=1)
sem_decisao: selo vermelho (rc=1)
raiz_errada: selo vermelho (rc=1)
CASO hook_stop_vivo_execucao rc=0
```

O controle com hook que efetivamente decide também passou. A testemunha de isolamento passou na base e na cura. `bin/tests/test_disjuntor.sh:1017`, `:1041`.

## 3. Mutantes executados

**37 mutantes, 37 casos vermelhos**, com âncoras encontradas e código mutado sintaticamente válido. [mutantes.log](/tmp/tmp.tIZwwEjLUA/c4-prova/mutantes.log).

| Mutante e regra retirada | Caso que falhou | RC | Declaração |
|---|---|---:|---|
| `escada-observa-fora-trava` — observa antes da trava | `escada_rearme_concorrente` | 1 | `bin/tests/test_disjuntor.sh:2643` |
| `escada-stop-desarma-medida-velha` — remove pela observação anterior | `escada_rearme_concorrente` | 1 | `bin/tests/test_disjuntor.sh:2650` |
| `escada-aviso-apos-estado` — posterga AVISO para após operação falível | `escada_estado_indisponivel` | 1 | `bin/tests/test_disjuntor.sh:2658` |
| `escada-descarte-gravou` — descarta confirmação da gravação | `escada_desarme_sem_gravar` | 1 | `bin/tests/test_disjuntor.sh:2670` |
| `escada-so-desarma-legivel` — conserva disparo com cota ilegível | `escada_rearme_ilegivel` | 1 | `bin/tests/test_disjuntor.sh:2671` |
| `escada-apaga-estado` — substitui `pop` por `clear` | `escada_rearme_ilegivel` | 1 | `bin/tests/test_disjuntor.sh:2672` |
| `escada-cota-limiar-estrito` — troca `>=` por `>` | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2627` |
| `escada-cota-igual` — troca `>=` por `==` | `escada_cota` | 20 | `bin/tests/test_disjuntor.sh:2632` |
| `hook-stop-vivo-sem-rc` — descarta RC do hook | `hook_stop_vivo_execucao` | 1 | `bin/tests/test_disjuntor.sh:2677` |
| `hook-stop-vivo-sem-trilha` — dispensa decisão na trilha | `hook_stop_vivo_execucao` | 1 | `bin/tests/test_disjuntor.sh:2678` |
| `hook-stop-vivo-raiz-sem-base` — usa raiz julgada na fase sem base | `hook_stop_vivo_isolado` | 5 | `bin/tests/test_disjuntor.sh:2679` |
| `hook-stop-vivo-copia-inexistente` — aponta para hook ausente | `hook_stop_vivo_isolado` | 5 | `bin/tests/test_disjuntor.sh:2676` |
| `escada-stop-sem-guarda` — retira proteção DIFF/apply | `escada_cota` | 22 | `bin/tests/test_disjuntor.sh:2623` |
| `escada-cota-limiar-99` — sobe limiar para 99 | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2626` |
| `escada-cota-ilegivel-arma` — arma com medida ilegível | `escada_cota` | 14 | `bin/tests/test_disjuntor.sh:2628` |
| `escada-cota-sem-ramo` — retira acionamento por cota | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2631` |
| `escada-rearme-agent` — retira desarme do Agent | `escada_rearme` | 4 | `bin/tests/test_disjuntor.sh:2633` |
| `escada-rearme-stop` — retira desarme do Stop | `escada_rearme` | 8 | `bin/tests/test_disjuntor.sh:2634` |
| `escada-estado-regrava` — força gravação desnecessária | `escada_estado_sem_disparo` | 1 | `bin/tests/test_disjuntor.sh:2635` |
| `escada-cota-rele-agent` — relê medida no Agent | `escada_leitura` | 1 | `bin/tests/test_disjuntor.sh:2636` |
| `escada-cota-rele-stop` — relê medida no Stop | `escada_leitura` | 1 | `bin/tests/test_disjuntor.sh:2637` |
| `escada-stop-aviso-calado` — retira AVISO do Stop | `escada_aviso_stop` | 2 | `bin/tests/test_disjuntor.sh:2642` |
| `escada-aviso-arredonda` — arredonda a medida | `escada_aviso_precisao` | 2 | `bin/tests/test_disjuntor.sh:2673` |
| `hook-stop-vivo-sem-raiz` — retira raiz temporária | `hook_stop_vivo_isolado` | 1 | `bin/tests/test_disjuntor.sh:2674` |
| `hook-stop-vivo-base-escapa` — dispensa cópia na ausência da base | `hook_stop_vivo_isolado` | 6 | `bin/tests/test_disjuntor.sh:2675` |
| `escada-sem-palavra` — retira gatilho pela palavra | `escada_palavra` | 2 | `bin/tests/test_disjuntor.sh:2680` |
| `escada-qualquer-lugar` — aceita palavra em qualquer posição | `escada_palavra` | 5 | `bin/tests/test_disjuntor.sh:2681` |
| `escada-le-harness` — aceita mensagem do harness | `escada_palavra` | 3 | `bin/tests/test_disjuntor.sh:2682` |
| `escada-le-tool-result` — aceita resultado de ferramenta | `escada_palavra` | 3 | `bin/tests/test_disjuntor.sh:2683` |
| `freio-religado-agent` — volta freio gradual do Agent | `b4_sem_freio` | 1 | `bin/tests/test_disjuntor.sh:2594` |
| `freio-religado-codex` — volta freio do Codex | `b4_sem_freio` | 5 | `bin/tests/test_disjuntor.sh:2597` |
| `freio-religado-estado` — volta indicação de freio | `b4_sem_freio` | 11 | `bin/tests/test_disjuntor.sh:2600` |
| `b4-aviso-calado` — suprime AVISO numérico | `b4_sem_freio` | 2 | `bin/tests/test_disjuntor.sh:2601` |
| `P5-diff-cala-tudo` — suspende também negativa B4 | `b4` | 23 | `bin/tests/test_disjuntor.sh:2869` |
| `P6-nan-na-cota` — aceita NaN no leitor | `b4` | 5 | `bin/tests/test_disjuntor.sh:2872` |
| `P6-nan-na-statusline` — aceita NaN no produtor | `b4` | 16 | `bin/tests/test_disjuntor.sh:2873` |
| `P7-tipo-solto` — dispensa validação do payload | `b4` | 18 | `bin/tests/test_disjuntor.sh:2874` |

## 4. Limite aceito em D3

**Se a gravação falhar e nenhuma nova observação desarmada ocorrer antes do retorno a 98%, a autorização antiga ainda vale.** A falha fica registrada na trilha e a próxima observação desarmada tenta remover novamente o disparo. `bin/disjuntor.py:2959`, `:2967`, `:3006`.

## 5. Conferência final

- LEI-AKITA: origem `escada`, testemunha `ler_cota_e_reset`, portas `b4_decide` e `b4_stop`. Juízes novos: 0. `bin/disjuntor.py:2820`, `:2913`, `:2972`, `:2997`.
- Inventário de casos, controles e mutantes conferido, sem nomes ausentes ou duplicados. `bin/tests/test_disjuntor.sh:2982`.
- `bash -n` e `git diff --check` passaram. O diff contém os três arquivos autorizados.
- `find` em `bin/` e `app/` retornou vazio para `__pycache__`.
- Cópia sem commit. [nao verificado]

**Pendências:** selo integral, execução da fila integral de controles e mutantes, certificação pelo Code, opus final e APROVA-DIFF [nao verificado]. B5 permanece para após o pouso da LIMPEZA-3-ORIGEM, conforme D6 do brief. [nao verificado]

A ocorrência dos cenários em produção permanece [nao verificado].

## 18/12 22:13 · sessao efbae5ae4609 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: medir o impacto e corrigir a alimentação do juiz histórico | onde: app/ponto/turnos.py:1950

A cópia contém a B3 descrita no anexo. A confirmação criptográfica do HEAD está [nao verificado], pois a cópia não contém `.git`.

## 1. Causa

**Hipótese confirmada, com um segundo defeito no consumo do mapa.**

O caminho completo é:

| Sítio | Comportamento |
|---|---|
| `app/ponto/turnos.py:1864` | `turnos_do_colab` consulta o histórico. |
| `app/ponto/turnos.py:3222` | O carregador fornece `marcos_dna_periodo`. |
| `app/escala/utils.py:85` | O mapa contém exclusivamente dias com DNA e marcos preenchidos. |
| `app/ponto/turnos.py:1926` | O dono de cada dia é consultado corretamente. |
| `app/ponto/turnos.py:1898` | Os marcos de reserva saem dos atributos crus do template, via `marcos_do_template`. |
| `app/ponto/turnos.py:1950` | O segmento entrega esses marcos e o mapa ao pareador. |
| `app/ponto/turnos.py:1218` | `_ivm_de` procura a pausa pela data civil da batida. |

No sábado do teste, o template declara 09–18, pausa 12–13. A S12:01 está a um minuto da pausa e a 181 minutos da borda mais próxima do template. O pareador a consome como interna. O turno permanece aberto e `_completude` contabiliza zero saídas externas, produzindo `incompleto 0<1`. `app/ponto/tests/test_completude_marcos_do_dia.py:25`, `app/ponto/turnos.py:1366`, `app/ponto/management/commands/reconciliar_fantasmas.py:111`.

**Preencher o mapa sozinho é insuficiente.** Mesmo se receber `(08:00, 12:00, None, None)`, `_ivm_de` encontra `_cand` vazio e retorna a pausa crua do template. O empate de distância entre pausa e borda continua favorecendo a pausa. `app/ponto/turnos.py:1218–1224`, `app/ponto/turnos.py:1371`.

## 2. Decisão pela lei viva

**DECIDIDO PELA LEI L-001, L-020 e CLAUDE.md seção 4 — defeito do juiz.**

| Situação | Autoridade |
|---|---|
| Dia sem célula | Vínculo dono do dia, consultando os marcos do dia da semana. `app/escala/alimentacao.py:255`, `app/escala/models.py:335`, `app/escala/models.py:1280`. |
| Célula com marcos | DNA congelado. `app/escala/models.py:1271`. |
| Célula existente com marcos nulos | A previsão conserva seu contrato de consulta ao template. A pausa declarada para o realizado é vazia. `app/escala/models.py:1282`, `app/escala/models.py:1349`. |

A distinção do terceiro caso é expressa no corte RESPOSTAS-COERENCIA-1.5, que preserva a previsão com pausa do template quando os marcos são nulos. A regra R4 de `intervalo_do_dia` impede descontar do realizado uma pausa que a célula jamais declarou. `app/docs/CORTES.md:555`, `app/escala/models.py:1282–1311`.

### Portas de produção

**Batida apurável sem célula é um estado alcançável.**

- A API consulta o vínculo e registra a batida pela porta comum. `app/api/views_core.py:575`, `app/api/views_core.py:648`.
- PWA e regularização externa também alimentam essa porta. `app/ponto/services/triagem_batida.py:713`, `app/chamados/services/regularizacao_ext.py:53`.
- `registrar_batida` cria a batida sem exigir célula. `batidas_apuraveis` seleciona pelo estado de retratação, colaborador e instantes. `app/ponto/registro_batida.py:171–230`, `app/ponto/turnos.py:3017`.
- O cartório retorna quando falta célula. O núcleo pode materializar o turno independentemente dela. `app/ponto/services/cartorio.py:2415`, `app/ponto/nucleo.py:40`, `app/ponto/nucleo.py:90`.
- A geração de células tem janela limitada e condições de exclusão. A regeneração também pode encontrar competência lavrada e preservar um buraco. `app/ponto/management/commands/gerar_celulas.py:290`, `app/ponto/portas/celula.py:336`, `app/ponto/portas/celula.py:1460`.

**Célula existente com marcos nulos também é alcançável.** `montar_dna` declara marcos quando `trabalha is True`. Folga e dia indefinido podem produzir DNA com marcos nulos, inclusive pelas portas de geração e edição humana. `app/ponto/management/commands/gerar_celulas.py:73–109`, `app/ponto/portas/celula.py:729`, `app/ponto/portas/celula.py:1465`.

A existência de ocorrências concretas dessas duas classes nas competências 10, 11 e 12 está [nao verificado].

## 3. Quem mais lê e qual o risco

`turnos_do_colab`, `dia_das_batidas`, o julgamento de uma batida reapresentada e a leitura em lote convergem para o mesmo carregador histórico. `app/ponto/turnos.py:1876`, `app/ponto/turnos.py:3051`, `app/ponto/turnos.py:3091`, `app/ponto/turnos.py:3358`.

| Família potencialmente afetada | Leitores |
|---|---|
| Núcleo e alertas | `app/ponto/nucleo.py:40`, `app/ponto/signals.py:19`, `app/ponto/management/commands/processar_alertas_turno.py:67` |
| Faltas e abandono | `app/escala/servico_jornada.py:249`, `app/ponto/management/commands/marcar_abandono_provisorio.py:54` |
| Chamados e disputas | `app/chamados/juizes.py:464`, `app/chamados/juizes.py:2458`, `app/chamados/services/disputa_emissao.py:783` |
| Espelho, API, calendário e PDF | `app/ponto/services/espelho.py:483`, `app/api/views.py:1418`, `app/colaboradores/services/calendario.py:355`, `app/relatorios/pdf_espelho.py:252` |
| Esmeril e diagnóstico de escala | `app/ponto/services/esmeril_espelho.py:107`, `app/ponto/services/esmeril_espelho.py:186`, `app/escala/detector_proposta.py:65`, `app/escala/regua_defesa.py:353` |
| Fechamento | `app/ponto/services/fechamento.py:603`, `app/ponto/services/fechamento.py:1273`, `app/ponto/services/fechamento.py:1487` |

### Motor e dinheiro

O motor utiliza o mesmo fornecedor `marcos_dna_periodo` e o mesmo pareador por dois caminhos:

- `turnos_via_autoridade`. `app/ponto/motor_calculo_v2.py:501–522`.
- `MotorBase._turnos_do_juiz`, via `turnos_de_batidas`. `app/ponto/motor_calculo_v2.py:970–998`, `app/ponto/turnos.py:1526`.

Uma alteração restrita à alimentação de `_turnos_do_colab_puro` deixa esses dois caminhos com sua alimentação atual. Uma alteração no fornecedor compartilhado ou no pareador pode modificar períodos e dinheiro. O próprio contrato da 4-tupla documenta esse risco. `app/escala/utils.py:36–39`.

Há também efeito potencial sobre dinheiro pelo fechamento, pelas sobras de turnos e pela materialização de `turnos_abertos`. Este último participa das retenções do export. `app/ponto/services/fechamento.py:603`, `app/ponto/services/fechamento.py:1273`, `app/folha/export.py:945`, `app/folha/export.py:1096`.

O TXT lê os fechamentos gravados. Qualquer diferença efetiva em competência entregue precisa observar L-092 com a emenda L-113, preservando a fotografia anterior e medindo o impacto. `app/folha/export.py:830–849`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160`.

Dias, valores, rubricas e competências efetivamente afetados pela cura estão [nao verificado].

## 4. Cura menor na origem

A classe da cura é **alimentar o juiz com a autoridade do dia da jornada**, preservando os estados distintos de existência da célula. `CLAUDE.md:11–21`, `CLAUDE.md:126–132`.

Sítios da cura:

1. `_turnos_do_colab_puro`, em `app/ponto/turnos.py:1922` e `app/ponto/turnos.py:1950`. Completar a alimentação histórica consultando `EC.marcos_do_dia` do vínculo dono quando faltar célula, com DNA soberano quando existir.
2. `parear_turnos`, em `app/ponto/turnos.py:1218`. Distinguir resposta explícita de ausência de pausa de ausência de informação. Para célula existente com marcos nulos, respeitar `EC.pausas_do_dia`. `app/escala/models.py:1313–1355`.
3. Os consumidores dos marcos precisam respeitar o dia da jornada durante a travessia da meia-noite. Revisar `_ivm_de`, `_bm_de`, `_vespera` e o teto do fechamento. `app/ponto/turnos.py:1218`, `app/ponto/turnos.py:1226`, `app/ponto/turnos.py:1287`, `app/ponto/turnos.py:1437`, `app/docs/LEIS.md:119`.

A cura necessita preservar os caminhos de intervalo por duração e segundo intervalo, que hoje têm guardas próprias. `app/ponto/turnos.py:1208`, `app/ponto/turnos.py:1954`, `app/escala/models.py:290`.

### Casos adicionais pela regra

| Caso | Resultado exigido | Mutante derrubado |
|---|---|---|
| Sábado com DNA congelado 08–12 sem pausa, template 09–18 com pausa 12–13. E08 S12:01. | Um turno fechado, respeitando o DNA. | Sobrescrever DNA pelo template vivo ou recuperar pausa do template quando a pausa do dia é vazia. `app/ponto/turnos.py:1221`. |
| Célula com `dna.marcos=null`, template e override declarando pausa 12–13. E08 S12:01, sem ata declarando pausa. | Saída externa fecha o turno, sem inventar pausa. | Equiparar célula existente sem marcos a célula ausente. `app/escala/models.py:1349`. |
| Sexta 23–09, pausa 07–08, sábado com override 08–12 sem pausa. E23 sexta, S07 E08 S09 sábado. | Um turno de sexta, com pausa interna 07–08. | Consultar os marcos de sábado para julgar a continuação da jornada de sexta. `app/ponto/turnos.py:1219`, `app/ponto/turnos.py:1227`, `app/docs/LEIS.md:119`. |

A execução desses três casos e seus mutantes está [nao verificado]. O teste de entrada na madrugada pertencente à véspera já existe em `app/ponto/tests/test_completude_marcos_do_dia.py:70`.

### Destino da B3

**Conservar a B3 na cópia pendente e manter o bloqueio.** O reconciliador consulta o histórico inteiro e emprega a completude como diagnóstico. O núcleo decide o encerramento. `app/ponto/management/commands/reconciliar_fantasmas.py:91`, `app/ponto/management/commands/reconciliar_fantasmas.py:179`, `app/ponto/management/commands/reconciliar_fantasmas.py:224`.

A origem da regressão está fora da lista de arquivos do brief f17. O encaixe técnico proposto é a obra existente MOTOR-LE-O-TURNO, que já possui o assunto do dia do par, como dependência do pouso da B3, sujeito à medida da ENTRADA-DE-OBRA. `app/docs/BACKLOG.md:2132`, `app/docs/BACKLOG.md:2538`.

A obrigação de corrigir a regressão permanece pelo portão de pouso. `CLAUDE.md:162–170`. Reintroduzir o pareamento com marcos fixos de d0 faria retornar o defeito histórico cobrado pelo RED da B3, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119`.

## 5. ENTRADA-DE-OBRA

- **Já faz?** A fonte dos marcos por dia já existe. A alimentação histórica perde sua resposta quando falta célula, e o pareador perde a ausência explícita de pausa. `app/escala/models.py:335`, `app/ponto/turnos.py:1898`, `app/ponto/turnos.py:1218`.
- **Quanto afeta?** [nao verificado]. O placar raspado demonstra uma regressão de teste. Não fornece população afetada em produção. [nao verificado]
- **Cabe na origem?** Sim, pela alimentação e pelo consumo dos marcos no juiz existente. `app/ponto/turnos.py:1950`, `app/ponto/turnos.py:1218`. Abrir uma fatia adicional depende da medida prevista em `CLAUDE.md:233–238`.

### Sonda somente leitura

A sonda usa as competências das empresas, o universo apurável e o dia atribuído pelo juiz atual. Consulta o histórico inteiro para preservar a vizinhança das jornadas noturnas. `app/ponto/janelas.py:66`, `app/ponto/turnos.py:2992`, `app/ponto/turnos.py:3140`.

Compara duas alimentações experimentais no mesmo pareador:

- `marcos_do_dia` literal, inclusive sua resposta para célula nula.
- Marcos respeitando também a soberania da célula nula quanto à pausa e à ausência de marcos declarados. `app/escala/models.py:1245`, `app/escala/models.py:1313`.

A alteração experimental ocorre exclusivamente na memória do processo. Ela permite medir a sensibilidade aos marcos e à ausência explícita de pausa. O resultado final da cura, inclusive uma eventual alteração da ancoragem noturna e dos modos de intervalo, continua [nao verificado].

Envelope existente: `bin/sonda_leitura.sh:233–241`. Sonda preparada por leitura, execução [nao verificado].

```python
import inspect
from collections import defaultdict
from copy import copy
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from ponto.janelas import janela_fechamento
from ponto import turnos as juiz

MESES = (10, 11, 12)
ANO = 2026

# Executa uma variante exclusivamente em memoria do pareador real.
# app/ponto/turnos.py:1218-1232
fonte = inspect.getsource(juiz.parear_turnos)

for funcao, fornecedor in (
    ("_ivm_de", "_sonda_pausas"),
    ("_bm_de", "_sonda_bordas"),
):
    trecho = f"    def {funcao}(b):\n"
    assert fonte.count(trecho) == 1
    fonte = fonte.replace(
        trecho,
        trecho
        + "        dia = timezone.localdate(b.timestamp)\n"
        + f"        if dia in {fornecedor}:\n"
        + f"            return {fornecedor}[dia]\n",
    )

codigo_pareador = compile(fonte, "<sonda-pareador>", "exec")
codigo_corpo = compile(
    inspect.getsource(juiz._turnos_do_colab_puro),
    "<sonda-corpo>",
    "exec",
)


def contrafactual(cid, marcos, pausas):
    # Isola a alimentacao experimental no corpo historico.
    contexto = dict(vars(juiz))
    contexto["_sonda_pausas"] = {
        dia: [hora for par in pares for hora in par]
        for dia, pares in pausas.items()
    }
    contexto["_sonda_bordas"] = {
        dia: [hora for hora in m[:2] if hora is not None]
        for dia, m in marcos.items()
    }

    exec(codigo_pareador, contexto)
    pareador = contexto["parear_turnos"]

    def parear_com_marcos(*args, **kwargs):
        mapa = dict(kwargs.get("marcos_por_dia") or {})
        mapa.update(marcos)
        kwargs["marcos_por_dia"] = mapa
        return pareador(*args, **kwargs)

    contexto["parear_turnos"] = parear_com_marcos
    exec(codigo_corpo, contexto)

    with patch.object(
        juiz,
        "_turnos_do_colab_puro",
        contexto["_turnos_do_colab_puro"],
    ):
        return juiz._carregar_dias_das_batidas(
            [cid], None, None
        ).get(cid, ([], {}))


def assinatura_por_dia(resposta):
    turnos, dias = resposta
    resultado = defaultdict(set)

    # Inclui toda PK apuravel, inclusive marca sem reclamante.
    # app/ponto/turnos.py:3105
    for pk, dia in dias.items():
        resultado[dia].add(("batida", pk))

    for turno in turnos:
        resultado[turno.data_turno].add((
            "turno",
            getattr(turno.entrada, "pk", None),
            getattr(turno.saida, "pk", None),
            tuple(b.pk for b in turno.batidas),
            turno.aberto,
            turno.cross_meianoite,
        ))

    return resultado


@lru_cache(maxsize=None)
def janelas(empresa_id):
    return {
        mes: janela_fechamento(mes, ANO, empresa_id)
        for mes in MESES
    }


def mes_do_dia(dia, empresa_id):
    for mes, (ini, fim) in janelas(empresa_id).items():
        if ini <= dia <= fim:
            return mes
    return None


def override_diferente(te, dia):
    # Consulta a mesma autoridade com e sem HPD,
    # em copia do objeto, sem save.
    if not te._override_do_dia(dia):
        return False

    template = copy(te)
    template.horarios_por_dia = {}

    return (
        te.marcos_do_dia(dia),
        te.pausas_do_dia(dia),
    ) != (
        template.marcos_do_dia(dia),
        template.pausas_do_dia(dia),
    )


contagem = defaultdict(set)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    ids = (
        juiz.batidas_apuraveis(None)
        .order_by()
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    colaboradores = (
        Colaborador.objects.filter(pk__in=ids)
        .order_by("pk")
        .values_list("pk", "empresa_id")
    )

    for cid, empresa_id in colaboradores.iterator(chunk_size=100):
        base = juiz._carregar_dias_das_batidas(
            [cid], None, None
        ).get(cid, ([], {}))

        dias_alvo = {
            dia: mes_do_dia(dia, empresa_id)
            for dia in set(base[1].values())
        }
        dias_alvo = {
            dia: mes
            for dia, mes in dias_alvo.items()
            if mes is not None
        }

        if not dias_alvo:
            continue

        ini, fim = min(dias_alvo), max(dias_alvo)
        celulas = celulas_do_periodo([cid], ini, fim)
        escalas = escalas_do_periodo_por_colab(
            [cid],
            ini,
            fim,
            mais=[
                c.escala_geradora_id
                for c in celulas.values()
                if c.escala_geradora_id is not None
            ],
        ).get(cid, ())

        candidatos = {}
        marcos_literais = {}
        pausas_literais = {}
        marcos_soberanos = {}
        pausas_soberanas = {}

        for dia, mes in dias_alvo.items():
            ec = vinculo_do_dia(
                cid, dia, escalas, celulas=celulas
            )

            if ec is None:
                continue

            if not override_diferente(ec.tipo_escala, dia):
                continue

            cel = celulas.get((cid, dia))

            if cel is None:
                classe = "a_sem_celula"
            elif (cel.dna or {}).get("marcos") is None:
                classe = "b_marcos_nulos"
            else:
                continue

            candidatos[dia] = (mes, classe)
            contagem[mes, classe, "total"].add((cid, dia))

            m = ec.marcos_do_dia(dia, celulas=celulas)
            marcos_literais[dia] = m

            pausas_literais[dia] = (
                ((m[2], m[3]),)
                if m[2] is not None and m[3] is not None
                else ()
            )

            if cel is None:
                marcos_soberanos[dia] = m
            else:
                marcos_soberanos[dia] = (None, None, None, None)

            pausas_soberanas[dia] = ec.pausas_do_dia(
                dia, celulas=celulas
            )

        if not candidatos:
            continue

        antes = assinatura_por_dia(base)

        literal = assinatura_por_dia(
            contrafactual(cid, marcos_literais, pausas_literais)
        )
        soberano = assinatura_por_dia(
            contrafactual(cid, marcos_soberanos, pausas_soberanas)
        )

        for dia, (mes, classe) in candidatos.items():
            if antes[dia] != literal[dia]:
                contagem[mes, classe, "mudam_marcos_do_dia"].add(
                    (cid, dia)
                )

            if antes[dia] != soberano[dia]:
                contagem[mes, classe, "mudam_celula_soberana"].add(
                    (cid, dia)
                )

for mes in MESES:
    for classe in ("a_sem_celula", "b_marcos_nulos"):
        print(f"COMP={mes:02d}/{ANO} CLASSE={classe}")

        for medida in (
            "total",
            "mudam_marcos_do_dia",
            "mudam_celula_soberana",
        ):
            dias_colab = contagem[mes, classe, medida]
            pks = sorted({cid for cid, _ in dias_colab})

            print(
                f"  {medida}"
                f" dias_colab={len(dias_colab)}"
                f" colabs={len(pks)}"
                f" pks={pks}"
            )

print("FIM")
```

A medida de mudança considera dia atribuído, composição das batidas, entrada, saída e estado aberto do turno. As intervenções são simultâneas nos dias candidatos de cada colaborador. O deslocamento de minutos e o efeito monetário ainda precisam de medida própria. `app/ponto/turnos.py:43`, `app/docs/CORTES.md:706`.

## 6. Perguntas de lei

**Zero.**

- LEI-AKITA 1 e 2 determinam origem única e consumidores da autoridade. `CLAUDE.md:11–16`.
- LEI-AKITA 4 determina aplicar a lei existente. `CLAUDE.md:19–21`.
- L-020 responde pela soberania do DNA. `app/docs/LEIS.md:71`.
- L-085 responde pelo dia da jornada noturna. `app/docs/LEIS.md:119`.
- W12X36-HPD responde pela prevalência dos horários por dia. `app/docs/CORTES.md:377`.
- RESPOSTAS-COERENCIA-1.5 e a regra R4 respondem pela distinção entre previsão e pausa declarada da célula nula. `app/docs/CORTES.md:555`, `app/escala/models.py:1282`.

Resta uma decisão técnica condicionada à medida de impacto. A regra de negócio está escrita. `CLAUDE.md:193–203`, `CLAUDE.md:233–238`.

_4588 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
