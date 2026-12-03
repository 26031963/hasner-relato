# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 14:35** · publicado em **03/12/2026 14:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 14:35 · sessao 97d7efc61fa0 · TURNO-ABERTO-CLASSE · sonda · origem=Code

RESUMO: [nao verificado] 03/12/2026 09:36–10:16 UTC−03 (app/ponto/models.py:457–482) | exportada: nao | proximo: SO_FOTO v12 + HASH_RECIBO novo

| empresa | linhas | escritor | autor | horas locais de `atualizado_em` (UTC−03) |
|---|---|---|---|---|
| 2 | 4 com toque de 533 no universo hash | [nao verificado] | [nao verificado] | 493 às 10:14:18.717026, 259 às 10:15:30.431219, 298 às 10:15:59.529346, 843 às 10:16:18.269894 (app/ponto/models.py:457–482) |
| 3 | 1 com toque de 124 no universo hash | [nao verificado] | [nao verificado] | 137 às 09:36:54.872198 (app/ponto/models.py:457–482) |

A competência **10/2026 estava aberta nas duas empresas** pela autoridade lida pela sonda. O `COMP` retornou `exportada=nao` e `fechada=nao` para ambas. (logs/sombra/ta_apply_v11.py:727–748, anexo; app/folha/export.py:661–699; app/ponto/services/fechamento.py:1600–1607)

Os cinco horários são os carimbos de última atualização registrados após o recibo das 08:11. (logs/sombra/ta_apply_v11.py:727–748, anexo; app/ponto/models.py:457–482) Origem, porta, trilha do ato, delta por linha contra o recibo e classificação como escrita canônica ou fora do escritor ficam [nao verificado].

## 03/12 14:32 · sessao dd3191ce4bd1 · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — A c6 corrige em lote a origem da falha de consultas e dos três C11. Dois selos ficam em PAREI por conflito com o contrato da obra. [app/colaboradores/services/calendario.py:125] [app/ponto/tests/test_resolver_passa_na_frente.py:460] [app/docs/CORTES.md:635]

| Teste | Nasce desta obra? | Sítio no diff `c4b20682b..fdb85b0f5` | Cura ou PAREI |
|---|---|---|---|
| `test_a_BATIDA_chama_a_porta_sem_poder_barrar` | Sim, c3 | O disparo passou a receber `dia_do_evento`, com o dia do turno quando o Resolver o fornece. [app/ponto/registro_batida.py:165] | **PAREI: `test_a_BATIDA_chama_a_porta_sem_poder_barrar` cobra a chamada literal com `timestamp`, o aval manda recalcular pelo dia do turno quando o Resolver materializa a batida.** O C5b exige que entrada e saída após a meia-noite recalculem o mesmo dia. [app/ponto/tests/test_e5_evento_mantem_o_gravado.py:91] [app/ponto/services/veredito_celula.py:388] [app/ponto/tests/test_resolver_passa_na_frente.py:460] | [nao verificado]
| `test_controle_falta_exige_razao_e_identidade_da_dependente` | Sim, c4 | A oferta passou a aceitar pergunta aberta. A fixture deixa a dependente sem absorção e relavra a célula como `furo`, que mantém a pergunta viva pelo C6. [app/colaboradores/services/calendario.py:103] [app/chamados/tests/test_e4c_f5_volta3_ausencia.py:57] [app/chamados/tests/test_e4c_f5_volta3_ausencia.py:94] [app/chamados/juizes.py:1569] | **PAREI: `test_controle_falta_exige_razao_e_identidade_da_dependente` cobra `('nada', None)` para o dia, o aval manda oferecer `Resolver dia` quando há pergunta aberta.** A própria falha fornecida mostra que a razão do marco, `ausencia_aprovada`, passou pela asserção anterior. [app/chamados/tests/test_e4c_f5_volta3_ausencia.py:99] [app/docs/CORTES.md:635] | [nao verificado]
| `test_lote_tem_queries_constantes` | Sim, c4 | A porta plural perdeu o corte que dispensava montar o calendário para dias da competência corrente. A tarefa passou a pagar essa montagem por colaborador. [fdb85b0f5:app/colaboradores/services/calendario.py:140] [app/chamados/services/tarefa_do_dia.py:765] | A porta usa as perguntas já carregadas e consulta C6 e D4 uma vez por carga para a competência corrente. O selo continua comparando os dois totais de consultas. [app/colaboradores/services/calendario.py:125] [app/colaboradores/services/calendario.py:180] [app/chamados/tests/test_e2_tarefa_do_dia.py:938] |
| `test_MORDE_C11_fora_da_lavra_fica_sem_resposta_e_nao_chama_o_motor` | Sim, c4 | A montagem nova alcança o motor bloqueado pela fixture. A falha vira oferta desconhecida, e o C11 descarta o dia ao ler o envelope `nao_sei`. [app/ponto/tests/test_cxr_tela_le_o_motor.py:397] [app/colaboradores/services/calendario.py:647] [app/colaboradores/services/calendario.py:670] [app/chamados/services/tarefa_do_dia.py:874] [app/escala/services/cadastro_realidade.py:557] | A leitura em lote responde `False` para esse dia da competência corrente com pergunta já respondida. O C11 pode então chegar à leitura da lavra. [app/ponto/tests/test_cxr_tela_le_o_motor.py:367] [app/colaboradores/services/calendario.py:135] [app/escala/services/cadastro_realidade.py:586] |
| `test_MORDE_C11_lavra_que_cobre_sem_dia_e_lista_vazia_sem_motor` | Sim, c4 | A mesma oferta desconhecida elimina o dia antes de ler a lavra vazia. [app/ponto/tests/test_cxr_tela_le_o_motor.py:423] [app/escala/services/cadastro_realidade.py:557] | Mesma cura na porta plural. [app/colaboradores/services/calendario.py:180] |
| `test_MORDE_C11_le_a_lista_lavrada_e_nao_chama_o_motor` | Sim, c4 | A mesma oferta desconhecida elimina o dia antes de ler a lavra que contém `2026-10-25`. [app/ponto/tests/test_cxr_tela_le_o_motor.py:410] [app/escala/services/cadastro_realidade.py:557] | Mesma cura na porta plural. [app/colaboradores/services/calendario.py:180] |

`py_compile` em memória e Ruff 0.17.4 passaram nos 13 arquivos do diff. A versão 0.16.4 fixada no repositório fica [nao verificado]. Ajustei os dublês para receberem `carga` e registrei na catraca o deslocamento B1 de 270 para 311. Passaram 42 testes sem banco no recorte e 35 na catraca, estes com `SimpleTestCase` substituído por `unittest.TestCase`. [app/requirements.txt:34] [app/chamados/tests/test_e3_degrau_dono_e_porta.py:643] [app/core/tests/test_medida_turno_do_par.py:282] [app/colaboradores/services/calendario.py:311] [nao verificado]

Na checagem local do selo novo, a c5 e o mutante deram uma falha de asserção cada, com zero erros. Ambos publicaram `nao_sei` nos três dias da fixture. A c6 publicou `nada`, `admin/resolver_dia` e `nada`, com uma carga de C6 e uma chamada ao D4. O total de SQL e o resultado dos seis testes da inteira ficam [nao verificado]. O D4 recebe a janela da tarefa e seu ramo A2 ainda tem leitura por colaborador quando precisa apurar um dia sem lavra. [app/chamados/tests/test_e3_r3_c5_sem_banco.py:328] [app/colaboradores/services/calendario.py:151] [app/ponto/status_dia.py:230] [nao verificado]

**Módulos para a sessão.** Os seis selos ocupam quatro módulos. Somar ao `red_c5` o selo novo, a compatibilidade da porta plural e a catraca deslocada. [app/chamados/tests/test_e3_r3_c5_sem_banco.py:281] [app/chamados/tests/test_e3_degrau_dono_e_porta.py:621] [app/core/tests/test_medida_turno_do_par.py:568]

```text
ponto.tests.test_e5_evento_mantem_o_gravado
chamados.tests.test_e4c_f5_volta3_ausencia
chamados.tests.test_e2_tarefa_do_dia
ponto.tests.test_cxr_tela_le_o_motor
ponto.tests.test_resolver_passa_na_frente
chamados.tests.test_o44_tranca_nao_barra_o_toque
chamados.tests.test_e3_r3_c5_sem_banco
chamados.tests.test_e3_degrau_dono_e_porta
core.tests.test_medida_turno_do_par
```

```json
{
  "nome": "resolver_corrente_sem_carga",
  "arquivo": "app/chamados/services/tarefa_do_dia.py",
  "antes": "sem_dono, agora=self.agora, carga=self)",
  "depois": "sem_dono, agora=self.agora)",
  "deve_cair": [
    "chamados.tests.test_e3_r3_c5_sem_banco.R6SemBanco.test_pedido_da_competencia_corrente_le_c6_e_d4_em_um_lote_sem_calendario",
    "chamados.tests.test_e2_tarefa_do_dia.SeloDeterminismoERelogio.test_lote_tem_queries_constantes",
    "ponto.tests.test_cxr_tela_le_o_motor.C11SemMotorTest.test_MORDE_C11_fora_da_lavra_fica_sem_resposta_e_nao_chama_o_motor",
    "ponto.tests.test_cxr_tela_le_o_motor.C11SemMotorTest.test_MORDE_C11_lavra_que_cobre_sem_dia_e_lista_vazia_sem_motor",
    "ponto.tests.test_cxr_tela_le_o_motor.C11SemMotorTest.test_MORDE_C11_le_a_lista_lavrada_e_nao_chama_o_motor"
  ]
}
```

```text
RESOLVER-PASSA-NA-FRENTE c6: lê a oferta da competência corrente em lote

OBRA: RESOLVER-PASSA-NA-FRENTE

A tarefa reaproveita as perguntas carregadas e consulta C6 e D4 em lote.
Registra na catraca a linha B1 deslocada no calendário.

LEI-AKITA: origem=app/colaboradores/services/calendario.py:125, testemunha=app/chamados/services/tarefa_do_dia.py:765, RED=app/chamados/tests/test_e3_r3_c5_sem_banco.py:328, quem-mais-le=app/escala/services/cadastro_realidade.py:557, juizes novos=0, padrao=juiz unico
```

## 03/12 14:32 · sessao c8a797278fd9 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: recálculo de outubro pela tela ou por comando é candidato [nao verificado] | exportada: [nao verificado] | proximo: rodar a sonda e cruzar os carimbos por empresa, hora e autor do ato

- **O que os anexos mostram.** Divergiram os hashes de 10/2026 das empresas 2 e 3, com 533 e 124 linhas na sombra. Os três hashes de setembro e o de outubro da empresa 4 bateram. A v11 seleciona `FechamentoMensal` pela empresa **atual** do colaborador e hasheia o grupo. Uma transferência entre empresas pode mudar esse universo sem alterar o carimbo do mensal. A autoria e o delta por linha estão [nao verificado]. `sombra_v10_hash.txt:4–10`, `logs/sombra/ta_apply_v11.py:727–748,764`, `app/colaboradores/views.py:1435–1458`.
- **Escritores a conferir.** O botão **Recalcular** e o comando `recalcular_fechamento --apply` chegam ao mesmo escritor, que carimba `derivado_em` e `atualizado_em`. Restauração e invalidação também podem avançar `atualizado_em`. Aprovação em lote e reabertura individual ou em lote podem mudar o hash com `atualizado_em` parado. Por isso a sonda lê as trilhas também para linhas fora da contagem horária. `app/ponto/views.py:1259–1285`, `app/ponto/management/commands/recalcular_fechamento.py:111–132`, `app/ponto/services/fechamento.py:1238–1262,1287–1291,1445–1476,1517–1522,1752–1758,1795–1804`.
- **09:09 — C7-TELA-ADMIN-ENCERRA, `57796e460`.** O relato registra deploy e aplicação da `chamados/0059`, que adiciona uma coluna à disputa. O caminho indireto a conferir é um fechamento de disputa que retome uma regularização pendente. Se isso criar uma batida cujo fato pertence a outubro, a porta agenda o recálculo de outubro. O disparo em PROD para os pares em questão está [nao verificado]. `app/docs/RELATO.md:216,250,255`, `app/chamados/migrations/0059_disputa_selecao_do_fechamento.py:4–18`, `app/chamados/views_disputa_admin.py:63–77`, `app/chamados/signals.py:126–150`, `app/chamados/services/regularizacao_ext.py:71–103,211–226`, `app/ponto/registro_batida.py:170–198`, `app/ponto/services/fechamento.py:1941–1966,1984–1985`.
- **10:00, 12:25 e 12:26 — INVENTARIO-PELA-REGRA.** O relato registra o pouso2 com deploy recusado e revertido em `231a21666`, o pouso3 recusado às 12:25 com `rc=4` e o **pouso4** `a7db5c67a` no ar às 12:26. O relato descreve o delta da obra como testes e documentação. O `git log --since` falhou porque a cópia não tem metadados Git. O diff exato dos pousos e a lista exaustiva de commits da janela estão [nao verificado]. `app/docs/RELATO.md:145–146,241–244,18188`, `app/docs/BACKLOG.md:2290`.
- **Crons na janela.** O candidato indireto com caminho até o mensal é `consumir_eventos_celula`, agendado a cada minuto. Ele lê pendências por `criado_em`, sem corte inferior por competência, e pode fechar disputas, acionando a retomada de regularização descrita acima. `vigia_de_hora --apply`, a cada 10 minutos, alimenta o outbox a partir de hoje e ontem. A recusa automática de ponta pequena do consumidor grava `DecisaoHE`; a porta de **revogação** é que relavra o mensal. `lavrar_he_pendente --apply` pode acionar essa revogação, mas é elo do cartório das 06:27 e, com os argumentos agendados, pega a competência corrente e a anterior elegível, fora de 10/2026 em 03/12. `recalcular_fechamento` está fora do cron. Às 08:30 o Esmeril grava um retrato, e às 08:40 `pautas_do_esmeril` está em dry-run. Execuções efetivas e escritas nos dois pares estão [nao verificado]. `app/config/crons.py:367–368,394,616,640–643,1158–1165,1541–1588`, `app/chamados/reconciliador.py:1407–1410,1482–1512,1575–1591,714–726`, `app/ponto/services/vigia_de_hora.py:22–30,173–185`, `app/ponto/portas/he.py:409–412,542–550`, `app/ponto/management/commands/lavrar_he_pendente.py:21–38`, `app/ponto/services/he_pendente_lavrado.py:184–207,328–344`, `app/ponto/janelas.py:10–33,36–51,60–72`, `app/ponto/services/esmeril_espelho.py:321–355`, `app/ponto/management/commands/pautas_do_esmeril.py:12–22`.
- **Exportada e fechada.** A sonda chama `competencia_entregue` para TXT vigente e `competencia_trancada` para a tranca da empresa. O código registra uma medição anterior sem exportação de outubro em 25/11. Para 03/12, ambos os estados estão [nao verificado] em ambas as empresas. `RecalculoFolha` está [nao verificado] na cópia. A origem disponível em `DiaPago` identifica a lavratura, e a de `DecisaoHE` identifica a origem da decisão. A execução da sonda está [nao verificado]. `app/folha/export.py:661–699`, `app/ponto/services/fechamento.py:37–51,1292–1337,1600–1607`, `app/ponto/models.py:376–383,1309–1336`.

```python
import json
import re
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta

from django.db import connection, transaction
from django.db.models import Count, Max, Q
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import HistoricoVinculo
from core.models import LogAuditoria
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento
from ponto.models import Batida, DecisaoHE, DiaPago, FechamentoMensal, PeriodoFechado
from ponto.services.fechamento import competencia_trancada

NV = "[nao verificado]"
RECIBO_EM = datetime.fromisoformat("2026-12-03T08:11:00-03:00")
ANO = 2026
PARES = ((2, 10), (3, 10))
FUSO = timezone.get_default_timezone()  # app/config/settings/base.py:94–96
FONTE_HASH = "logs/sombra/ta_apply_v11.py:727–748 (anexo)"
FONTE_TOQUE = "app/ponto/models.py:457–482"
FONTE_LOG = "app/core/models.py:295–307"
ORIGENS_DIA_PAGO = {"recalcular_fechamento_mes", "backfill", "retrato"}


def local(instante):
    return timezone.localtime(instante, FUSO).isoformat() if instante is not None else None


def desde_recibo(instante):
    return instante is not None and instante >= RECIBO_EM


def autor(usuario_id=None, ator=None):
    # app/core/observ.py:22–32,112–127
    dados = {}
    if type(usuario_id) is int:
        dados["usuario_id"] = usuario_id
    if isinstance(ator, str) and re.fullmatch(r"sistema:[a-zA-Z0-9_-]{1,56}", ator):
        dados["ator"] = ator
    return dados or NV


def logs(alvos, *campos):
    return LogAuditoria.objects.filter(
        alvos, criado_em__gte=RECIBO_EM,
    ).order_by("criado_em", "pk").values(
        "pk", "acao", "modelo", "objeto_id", "usuario_id", "ator", "criado_em", *campos,
    )


def dados_do_log(log):
    return dict(
        ato=log["acao"], quando=local(log["criado_em"]), log_id=log["pk"],
        autor_do_ato=autor(log["usuario_id"], log["ator"]), fonte_auditoria=FONTE_LOG,
    )


def delta_regen(depois):
    # app/ponto/portas/regen_exportada.py:77–84,194–214
    if not isinstance(depois, dict):
        return NV
    valores, mudaram = depois.get("campos"), depois.get("campos_que_mudaram")
    if not isinstance(valores, dict) or not isinstance(mudaram, list):
        return NV
    campos_modelo = {campo.name for campo in FechamentoMensal._meta.concrete_fields}
    return {
        campo: valores[campo]
        for campo in mudaram
        if isinstance(campo, str) and campo in campos_modelo and campo in valores
        and (valores[campo] is None or type(valores[campo]) in (int, float))
    }


def trilhas_mensais(emp, mes, por_pk, por_colab, emitir, registrar):
    comp = f"{mes:02d}/{ANO}"
    # app/ponto/views.py:1453–1459,1484–1486
    # app/ponto/portas/regen_exportada.py:204–214; app/folha/views.py:254–264,294–301
    alvos = Q(modelo="FechamentoMensal") & (
        Q(acao="reabrir_fech_colab", objeto_id__in=por_pk)
        | Q(acao="regen_em_exportada", objeto_id__in=por_colab,
            descricao__startswith=f"REGEN-EM-EXPORTADA competencia {comp},")
        | Q(acao="reavaliar_vazios", objeto_id=0,
            descricao__startswith=f"Reavaliacao {comp} empresa {emp}:")
        | Q(acao="aprovacao_por_geracao", objeto_id=0,
            descricao__startswith=f"Competencia {comp} empresa {emp}:")
    )
    alvos |= Q(
        modelo="ExportacaoDominio", acao="export_txt", objeto_id=0,
        valor_depois__empresa=emp, valor_depois__mes=mes, valor_depois__ano=ANO,
    )
    for log in logs(alvos, "descricao", "valor_depois"):
        dados = dados_do_log(log)
        if log["acao"] == "reabrir_fech_colab":
            registrar(por_pk[log["objeto_id"]], fonte="app/ponto/views.py:1484–1486",
                      delta_do_ato={"status": "aberto"}, **dados)
        elif log["acao"] == "regen_em_exportada":
            registrar(por_colab[log["objeto_id"]],
                      fonte="app/ponto/portas/regen_exportada.py:184–214",
                      delta_do_ato=delta_regen(log["valor_depois"]), **dados)
        elif log["acao"] == "reavaliar_vazios":
            fonte = "app/ponto/views.py:1453–1459"
            trecho = re.search(r"\(pks ([0-9,]+)(\.\.\.)?\)\.$", log["descricao"])
            emitir("TRILHA_COMP", fonte=fonte,
                   lista_pks_truncada=bool(trecho[2]) if trecho else NV, **dados)
            if trecho:
                for pk in map(int, trecho[1].split(",")):
                    if pk in por_pk:
                        registrar(por_pk[pk], fonte=fonte, vinculo="pk_listado_no_lote",
                                  delta_do_ato={"status": "aberto"}, **dados)
        else:
            fonte = ("app/folha/views.py:294–301" if log["acao"] == "export_txt"
                     else "app/folha/views.py:254–264")
            emitir("TRILHA_COMP", fonte=fonte, **dados)

    # Reaberturas seguidas de nova tranca podem persistir só na auditoria.
    # app/ponto/services/fechamento.py:1530–1546,1559–1579; app/ponto/views.py:1572–1579
    periodos = PeriodoFechado.objects.filter(empresa_id=emp, mes=mes, ano=ANO)
    for log in logs(Q(
        modelo="PeriodoFechado", acao="editar",
        objeto_id__in=periodos.values("pk"),
        descricao__startswith=f"Reabertura de periodo {comp} empresa {emp} - motivo:",
    )):
        emitir("TRILHA_COMP", periodo_id=log["objeto_id"],
               fonte="app/ponto/views.py:1572–1579", **dados_do_log(log))
    for periodo in periodos.values("pk", "fechado_em", "fechado_por_id",
                                    "reaberto_em", "reaberto_por_id"):
        for ato, campo, usuario, fonte in (
            ("trancar_periodo", "fechado_em", "fechado_por_id",
             "app/ponto/services/fechamento.py:1527–1546"),
            ("reabrir_periodo", "reaberto_em", "reaberto_por_id",
             "app/ponto/services/fechamento.py:1559–1579"),
        ):
            if desde_recibo(periodo[campo]):
                emitir("CARIMBO_PERIODO", ato=ato, periodo_id=periodo["pk"],
                       quando=local(periodo[campo]), autor_do_ato=autor(periodo[usuario]),
                       fonte=fonte)


def trilhas_relacionadas(emp, mes, por_colab, emitir):
    # app/ponto/janelas.py:54–57; app/ponto/services/fechamento.py:1704–1715,1747–1749
    inicio, fim = janela_fechamento(mes, ANO, emp)
    de = timezone.make_aware(datetime.combine(inicio, time.min), FUSO)
    ate = timezone.make_aware(datetime.combine(fim + timedelta(days=1), time.min), FUSO)

    # app/ponto/models.py:16–26,48,82; app/ponto/registro_batida.py:170–198
    batidas = Batida.objects.filter(
        colaborador_id__in=por_colab, timestamp__gte=de, timestamp__lt=ate,
        criado_em__gte=RECIBO_EM,
    ).order_by("pk").values("pk", "colaborador_id", "origem", "criado_em")
    batidas = {linha["pk"]: linha for linha in batidas}
    origens_batida = {valor for valor, _ in Batida.ORIGEM_CHOICES}
    for batida in batidas.values():
        origem = batida["origem"]
        emitir("BATIDA_CRIADA", batida_id=batida["pk"], colaborador_id=batida["colaborador_id"],
               quando=local(batida["criado_em"]), origem=origem if origem in origens_batida else NV,
               fonte="app/ponto/models.py:16–48,82")

    # app/ponto/models.py:1309–1357; app/ponto/portas/he.py:89–99,409–412,448–453
    decisoes = dict(DecisaoHE.objects.filter(
        colaborador_id__in=por_colab, data__range=(inicio, fim),
    ).values_list("pk", "colaborador_id"))
    alvos = Q(
        modelo="Batida", objeto_id__in=batidas, acao__in=("criar", "materializar_batida", "materializar_ancora"),
    ) | Q(
        modelo="DecisaoHE", objeto_id__in=decisoes,
        acao__in=("decidir_he", "recusar_ponta_pequena", "revogar_recusa_do_sistema"),
    )
    origens_he = {DecisaoHE.ORIGEM_ADMIN, DecisaoHE.ORIGEM_SISTEMA}
    for log in logs(alvos, "valor_depois"):
        objeto_id = log["objeto_id"]
        if log["modelo"] == "Batida":
            batida = batidas[objeto_id]
            origem = batida["origem"]
            emitir("TRILHA_BATIDA", batida_id=objeto_id, colaborador_id=batida["colaborador_id"],
                   origem_atual=origem if origem in origens_batida else NV,
                   fontes=["app/chamados/services/materializacao.py:1339–1345",
                           "app/chamados/services/regularizacao_ext.py:91–103"], **dados_do_log(log))
        else:
            depois = log["valor_depois"]
            origem = depois.get("origem") if isinstance(depois, dict) else None
            emitir("TRILHA_HE", decisao_id=objeto_id, colaborador_id=decisoes[objeto_id],
                   origem_do_ato=origem if isinstance(origem, str) and origem in origens_he else NV,
                   fontes=["app/ponto/portas/he.py:89–99,226–250,409–412,448–453,542–550"],
                   **dados_do_log(log))

    # Origem correlata, por colaborador e competência. app/ponto/models.py:376–383
    lavras = DiaPago.objects.filter(
        colaborador_id__in=por_colab, mes=mes, ano=ANO, lavrado_em__gte=RECIBO_EM,
        versao__in=("motor", "oraculo"),
    ).order_by().values("colaborador_id", "versao", "evento_origem").annotate(
        linhas=Count("pk"), ultima=Max("lavrado_em"),
    ).order_by("colaborador_id", "versao", "evento_origem")
    for lavra in lavras:
        origem = lavra["evento_origem"]
        emitir("ORIGEM_DIA_PAGO", colaborador_id=lavra["colaborador_id"], versao=lavra["versao"],
               origem=origem if origem in ORIGENS_DIA_PAGO else NV, linhas=lavra["linhas"],
               ultima_lavra=local(lavra["ultima"]), autor_do_ato=NV,
               fontes=["app/ponto/services/fechamento.py:1292–1337,1381–1383",
                       "app/ponto/services/dia_pago.py:508–575"])

    # Triagem de vínculo dos colaboradores presentes no universo atual.
    # app/colaboradores/views.py:1435–1458; app/colaboradores/models.py:570–584
    mudancas = HistoricoVinculo.objects.filter(
        colaborador_id__in=por_colab, criado_em__gte=RECIBO_EM, motivo="transferencia",
    ).order_by("criado_em", "pk").values("pk", "colaborador_id", "criado_em", "registrado_por_id")
    for mudanca in mudancas:
        emitir("TRILHA_TRANSFERENCIA", historico_id=mudanca["pk"], colaborador_id=mudanca["colaborador_id"],
               quando=local(mudanca["criado_em"]), autor_do_ato=autor(mudanca["registrado_por_id"]),
               mudanca_de_empresa=NV, fonte="app/colaboradores/views.py:1435–1458")


def sondar_competencia(emp, mes):
    comp = f"{mes:02d}/{ANO}"

    def emitir(tag, **dados):
        print(tag, json.dumps(dict(empresa_id=emp, comp=comp, **dados),
                              ensure_ascii=False, sort_keys=True), flush=True)

    # Queryset literal de logs/sombra/ta_apply_v11.py:729–731 (anexo).
    qs = FechamentoMensal.objects.filter(
        colaborador__empresa_id=emp, mes=mes, ano=2026,
    )
    linhas = list(qs.order_by("-atualizado_em", "-pk").values(
        "pk", "colaborador_id", "atualizado_em", "criado_em", "previsto_em",
        "derivado_em", "aprovado_em", "aprovado_por_id",
    ))
    por_pk = {linha["pk"]: linha for linha in linhas}
    por_colab = {linha["colaborador_id"]: linha for linha in linhas}
    tocadas = [linha for linha in linhas if desde_recibo(linha["atualizado_em"])]
    horas = Counter(
        timezone.localtime(linha["atualizado_em"], FUSO)
        .replace(minute=0, second=0, microsecond=0).isoformat()
        for linha in tocadas
    )

    entregue = competencia_entregue(emp, mes, ANO)
    fechada = competencia_trancada(emp, mes, ANO)
    emitir("COMP", recibo_em=local(RECIBO_EM), universo_hash=len(linhas),
           linhas_com_toque=len(tocadas), exportada="sim" if entregue else "nao",
           fechada="sim" if fechada else "nao", recalculo_folha=NV,
           fontes=[FONTE_HASH, FONTE_TOQUE, "app/folha/export.py:661–699",
                   "app/ponto/services/fechamento.py:1600–1607"])
    for hora, total in sorted(horas.items()):
        emitir("HORA", hora_local=hora, linhas=total, campo="atualizado_em", fonte=FONTE_TOQUE)

    trilhas = defaultdict(list)

    def registrar(linha, **dados):
        trilhas[linha["pk"]].append(dados)
        emitir("TRILHA_LINHA", fechamento_id=linha["pk"],
               colaborador_id=linha["colaborador_id"], **dados)

    trilhas_mensais(emp, mes, por_pk, por_colab, emitir, registrar)
    trilhas_relacionadas(emp, mes, por_colab, emitir)
    for linha in linhas:
        if desde_recibo(linha["aprovado_em"]):
            registrar(linha, ato="aprovacao_carimbada", quando=local(linha["aprovado_em"]),
                      autor_do_ato=autor(linha["aprovado_por_id"]),
                      delta_do_ato={"status": "aprovado"},
                      fonte="app/ponto/services/fechamento.py:1445–1463")
    for linha in tocadas:
        emitir("RECENTE", fechamento_id=linha["pk"], colaborador_id=linha["colaborador_id"],
               atualizado_em=local(linha["atualizado_em"]),
               carimbos_atuais={campo: local(linha[campo])
                                for campo in ("criado_em", "previsto_em", "derivado_em")},
               trilhas_do_ato=sorted(trilhas[linha["pk"]], key=lambda ato: ato["quando"],
                                    reverse=True) or NV,
               autor_do_ultimo_toque=NV, delta_contra_recibo=NV, fonte=FONTE_TOQUE)


def sondar():
    # Host do shell de PROD em app/docs/RELATO.md:288.
    # Host do leitor dedicado em bin/sonda_leitura.sh:38–46,93–97.
    if connection.vendor != "postgresql" or connection.settings_dict["HOST"] not in {"db", "saas_db"}:
        raise RuntimeError("A sonda exige PostgreSQL no host db ou saas_db.")
    if connection.in_atomic_block or not connection.get_autocommit():
        raise RuntimeError("A sonda exige transação própria de leitura.")

    with timezone.override(FUSO), schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("saas_hasner", "juliani"):
                raise RuntimeError("A sonda exige o banco saas_hasner e o schema juliani.")
        for emp, mes in PARES:
            sondar_competencia(emp, mes)


sondar()
```

## 03/12 14:25 · sessao 3b3702a77a7e · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO — Os oito casos da O280 agora cobram a jornada líquida da L-031. `py_compile` e Ruff 0.17.4 passaram nos dez módulos do recorte. Suíte na pista, RED-CERTO e Ruff 0.16.4 [nao verificado]. [r.md:1](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/r.md:1) · [requirements.txt:34](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/requirements.txt:34) [nao verificado]

Cada expectativa cita a L-031 e o cadastro `intervalo_indenizavel=False`. As fixtures COM e D12 têm pausa de 12:00 a 13:00. Nos dois casos I26, o líquido também determina o teto de atraso pela L-093. [Fixtures:1162](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:1162) · [Cadastro:108](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/escala/models.py:108) · [L-031](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/docs/LEIS.md:79) · [L-093](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/docs/LEIS.md:111)

| Caso | Arquivo:linha | Conta pela L-031 em minutos | Antigo → novo |
|---|---|---|---|
| O280 A15 | [test_o280_bateria_da_lei.py:2568](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:2568) | Span 1.439 − pausa 60 = líquido 1.379 | `trab` 1.439 → 1.379 |
| O280 A7 | [test_o280_bateria_da_lei.py:2372](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:2372) | Span 1.560 − pausa 60 = líquido 1.500 | `trab` 1.560 → 1.500 |
| O280 A9 | [test_o280_bateria_da_lei.py:2418](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:2418) | Span 900 − pausa 60 = líquido 840 | `trab` 900 → 840 |
| O280 v3_A9 | [test_o280_bateria_da_lei.py:4882](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:4882) | Span 900 − pausa 60 = líquido 840 | `trab` 900 → 840 |
| O280 v3_A_a_resposta A7 | [test_o280_bateria_da_lei.py:4759](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:4759) | Span 1.560 − pausa 60 = líquido 1.500 | `trab` 1.560 → 1.500 |
| O280 v3_A_a_resposta A15 | [test_o280_bateria_da_lei.py:4779](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:4779) | Span 1.439 − pausa 60 = líquido 1.379 | `trab` 1.439 → 1.379 |
| I26-E2 | [test_o280_bateria_da_lei.py:5882](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:5882) | Span 630 − pausa 60 = líquido 570. Teto 660 − 570 = 90 | `trab` 630 → 570, `atraso` 30 → 90 |
| I26-E5 | [test_o280_bateria_da_lei.py:5908](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:5908) | Span 540 − pausa 60 = líquido 480. Teto 660 − 480 = 180 | `trab` 540 → 480, `atraso` 120 → 180 |

O comando exato para a sessão está em [r.md:21](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/r.md:21). Cada substituição abaixo corresponde a um trecho único e compila em memória. As falhas esperadas são 60 minutos de indenização com `False`, zero com `True` após remover a guarda, e 360 em vez de 420 minutos de adicional noturno ao usar a janela contratual. [r.md:24](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/r.md:24)

```json
[
  {
    "nome": "sempre_indenizavel",
    "arquivo": "app/ponto/motor_calculo_v2.py",
    "antes": "                or vinculo.tipo_escala.intervalo_indenizavel\n",
    "depois": "                or vinculo.tipo_escala.intervalo_indenizavel or True\n",
    "deve_cair": [
      "ponto.tests.test_he_intra_dobrada.HeIntraDobradaTest.test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia"
    ]
  },
  {
    "nome": "sem_guarda_da_flag",
    "arquivo": "app/ponto/motor_calculo_v2.py",
    "antes": "                or vinculo.tipo_escala.intervalo_indenizavel\n",
    "depois": "",
    "deve_cair": [
      "ponto.tests.test_he_intra_dobrada.HeIntraDobradaTest.test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia",
      "ponto.tests.test_e3_metade_intervalo_cadastrado.MetadeIntervaloCadastradoTest.test_ESTRUTURAL_o_motor_LE_intervalo_indenizavel"
    ]
  },
  {
    "nome": "an_pela_janela_contratual",
    "arquivo": "app/ponto/motor_calculo_v2.py",
    "antes": "        self._escrever_noturnas(periodo, e, s, intervalos)\n        # Hora extra — acima da jornada contratual\n",
    "depois": "        self._escrever_noturnas(periodo, e, s, janelas if pre_assinalado is not None else intervalos)\n        # Hora extra — acima da jornada contratual\n",
    "deve_cair": [
      "ponto.tests.test_noturno_desconta_intervalo.NoturnoDescontaIntervalo.test_RED_L031_pausa_pre_assinalada_nao_reduz_adicional_noturno"
    ]
  }
]
```

```text
INTERVALO c3: cobrar a jornada líquida da L-031 na O280

OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO

Descontar nas oito expectativas a pausa pré-assinalada do cadastro e
recalcular o teto da L-093 nos dois casos de pontualidade.

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2058, testemunha=TipoEscala.intervalo_indenizavel pelo DNA do dia, RED=test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia + test_ESTRUTURAL_o_motor_LE_intervalo_indenizavel + test_RED_L031_pausa_pre_assinalada_nao_reduz_adicional_noturno + oito casos O280 em app/r.md, quem-mais-le=motor (total:363, dobra:1937, limite de HE:1960) + DiaPago (app/ponto/services/dia_pago.py:203) + exportação (app/folha/porta_export.py:550) + calculador (app/ponto/calculador/periodo.py:741) + espelho/PDF (app/relatorios/pdf_espelho.py:850), juizes novos=0, padrao=celula soberana
```

## 03/12 14:24 · sessao 1f78be36818c · FIO-DUP · construtor · origem=Code

RESUMO — Os dois fechos FIO-DUP passam `ato=<ch>.reconciliar`. A guarda da conversa continua dentro da transação do fecho, e a guarda do modelo segue restrita ao pai de `disputa_supervisao`. [cartorio.py:1720](/home/ronald/wt-codex-fio-dup-103832/app/ponto/services/cartorio.py:1720) · [cartorio.py:1736](/home/ronald/wt-codex-fio-dup-103832/app/ponto/services/cartorio.py:1736) · [fecho_runtime.py:168](/home/ronald/wt-codex-fio-dup-103832/app/chamados/services/fecho_runtime.py:168) · [models.py:734](/home/ronald/wt-codex-fio-dup-103832/app/chamados/models.py:734)

O wrapper recebe a guarda que o cartório já usava e a executa antes do ato, sob a mesma trava. Atualizei o texto das chamadas S37 e S38 no manifesto E4B para que o selo encontre os mesmos dois sítios. [cartorio.py:1690](/home/ronald/wt-codex-fio-dup-103832/app/ponto/services/cartorio.py:1690) · [fecho_runtime.py:147](/home/ronald/wt-codex-fio-dup-103832/app/chamados/services/fecho_runtime.py:147) · [e4b_c12_sitios.json:294](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/e4b_c12_sitios.json:294)

| Item | Sítio | RED | rc |
|---|---|---|---|
| Catraca O168 | [test_o168_fechadores_fora_do_gate.py:171](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171) | A cópia pré-cura acusa dois fechos fora do gate. Cada mutante que remove um `ato` acusa um. | Pré-cura `1`, mutantes `1`, c8 `0` em 9 testes com `unittest.TestCase` no lugar de `SimpleTestCase` | [nao verificado]
| Autorização do ato | [test_e4b_c12_memoria.py:36](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_memoria.py:36) | A cópia pré-cura rejeita o argumento `autorizar_ato`. Com o mutante, o gate executa apesar da recusa e o teste acusa `True is not False`. | Pré-cura `1`, mutante `1`, c8 `0` | [nao verificado]
| Selos E4B | [test_e4b_c12_selo.py:21](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_selo.py:21) · [test_e4b_c12_base_sitio_mudou.py:19](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19) | Identidade dos sítios na árvore atual e na base congelada. | `0`, 26 testes com o módulo em memória | [nao verificado]
| OS6 e selo D2 | [test_os6_turno_aberto_saida.py:90](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_os6_turno_aberto_saida.py:90) · [test_dst_l2_jz1_rejeita_justificativa.py:414](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:414) | Regressões existentes de saída e dos fechos nomeados. | `0`, 8 testes OS6 e 3 do selo D2 executado em isolamento | [nao verificado]
| Preservação da conversa na origem | [test_fechar3_troca_escala_gate.py:436](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_fechar3_troca_escala_gate.py:436) · [test_fechar3_troca_escala_gate.py:475](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_fechar3_troca_escala_gate.py:475) | Os dois REDs da c7 dependem de banco. | [nao verificado] |
| Demais módulos com banco | [test_laco_hx_x_bug31.py:45](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_laco_hx_x_bug31.py:45) · [test_fio_disputa_resolvido.py:22](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:22) · [test_selo_chokepoint_escrita.py:322](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_selo_chokepoint_escrita.py:322) | Execução pendente na pista. | [nao verificado] |
| `py_compile` e Ruff | [fecho_runtime.py:153](/home/ronald/wt-codex-fio-dup-103832/app/chamados/services/fecho_runtime.py:153) · [cartorio.py:1720](/home/ronald/wt-codex-fio-dup-103832/app/ponto/services/cartorio.py:1720) · [test_e4b_c12_memoria.py:36](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_memoria.py:36) | Compilação em memória e lint nos três arquivos Python alterados. | `0` nos dois com Ruff local `0.17.4`. A versão fixada `0.16.4` fica [nao verificado]. [requirements.txt:34](/home/ronald/wt-codex-fio-dup-103832/app/requirements.txt:34) |

Certificação pelo Code e parecer do opus verificador [nao verificado].

```json
[
  {
    "nome": "tirar_ato_fio_dup",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "transicionar_com_pauta(x, 'resolvido', None, ato=x.reconciliar,\n                                              autorizar_ato=_liberar_fecho_fio_dup)",
    "depois": "transicionar_com_pauta(x, 'resolvido', None,\n                                              autorizar_ato=_liberar_fecho_fio_dup)",
    "deve_cair": [
      "app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171",
      "app/chamados/tests/test_o168_fechadores_fora_do_gate.py:221"
    ]
  },
  {
    "nome": "tirar_ato_fio_dup_c8",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "transicionar_com_pauta(y, 'resolvido', None, ato=y.reconciliar,\n                                                               autorizar_ato=_liberar_fecho_fio_dup)",
    "depois": "transicionar_com_pauta(y, 'resolvido', None,\n                                                               autorizar_ato=_liberar_fecho_fio_dup)",
    "deve_cair": [
      "app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171",
      "app/chamados/tests/test_o168_fechadores_fora_do_gate.py:221"
    ]
  },
  {
    "nome": "ignorar_autorizacao_do_ato",
    "arquivo": "app/chamados/services/fecho_runtime.py",
    "antes": "ato = partial(_executar_ato_autorizado, chamado, autorizar_ato, ato)",
    "depois": "pass",
    "deve_cair": [
      "app/chamados/tests/test_e4b_c12_memoria.py:36"
    ]
  }
]
```

```text
FIO-DUP c8: passar os dois fechos do cartório por reconciliar

OBRA: FIO-DUP

Passa os atos de FIO-DUP e FIO-DUP-C8 por reconciliar e avalia
a guarda do cartório dentro da transação do ato.
Atualiza o texto dos sítios S37 e S38 no manifesto E4B.

LEI-AKITA: origem=app/ponto/services/cartorio.py:1690, testemunha=app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171, RED=app/chamados/tests/test_e4b_c12_memoria.py:36, quem-mais-le=app/chamados/models.py:734, juizes novos=0, padrao=juiz unico
```

## 03/12 14:18 · sessao f52f6a310650 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO — Dos 37 FAIL do anexo, classifiquei 2 como R, 27 como F e 0 como L. Oito ficaram para decisão da sessão. A catraca passou com 35 testes (`rc=0`). O verde dos módulos Django segue [nao verificado]. `docs/LEIS.md:79`, `escala/models.py:108`, `core/tests/test_medida_turno_do_par.py:566`

No 12x36 e no comercial, o adicional noturno do motor voltou a usar a pausa batida. A pausa pré-assinalada continua entrando no desconto contratual e no carimbo da jornada líquida. O `DiaPago` da versão `motor` recebe o adicional do período. A releitura v3 usa o carimbo para recalcular o noturno, e a equivalência entre as duas leituras segue [nao verificado]. `ponto/motor_calculo_v2.py:3011`, `ponto/motor_calculo_v2.py:3488`, `ponto/services/dia_pago.py:203`, `ponto/calculador/periodo.py:741`

**Triagem dos 37 blocos.** `—` indica caso fora de R/F/L, com a asserção preservada. `NV` significa `[nao verificado]` para o `rc` do módulo Django. Em F, `True` é declarado na fixture e a asserção original é preservada. `docs/LEIS.md:79`, `escala/models.py:108`

| Teste | Classe R/F/L | Regra citada | Mudança ou decisão da sessão | rc | [nao verificado]
|---|---|---|---|---|
| DiaPago `MORDE_intra_e_HE` | F | O dia sem batida «tem intra indenizada» em `ponto/tests/test_dia_pago_soma.py:170` | `DP-12x36=True` | NV |
| Feriado `B1_o_dia_em_dobra` | F | O dia paga 480 de HE100 e 60 de intra em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:203` | `COM=True` | NV |
| Feriado `CONTROLE_o_mesmo_dia` | F | Controle da mesma geometria sem feriado, com 60 de intra em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:192` | `COM=True` | NV |
| Feriado `SEM_PAUSA_noturna_da_dobra` | F | «S 60 → 420», saindo dos diurnos, em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:185` | `COM=True` | NV |
| Noturno `sem_intervalo_batido_conta_janela_cheia` | F | «Intra suprimida/indenizada» em `ponto/tests/test_noturno_desconta_intervalo.py:61` | `NI_1236=True` | NV |
| Troca `G03_substituto` | R | «AN igual ao do mesmo turno sem troca» em `ponto/tests/test_o10b_editar_dia_troca.py:186` | Corrigida a entrada do cálculo de AN no motor | NV |
| O280 `B_O273` | F | L-097 com «60 suprimidos e indenizados» em `ponto/tests/test_o280_bateria_da_lei.py:2696` | `D12=True` | NV |
| O280 `FC4` | F | Feriado sem dobra, com intra de 60, em `ponto/tests/test_o280_bateria_da_lei.py:6293` | `D12=True` | NV |
| O280 `FC5` | F | Dia comum, «os 60 são a intra», em `ponto/tests/test_o280_bateria_da_lei.py:6299` | `COM=True` | NV |
| O280 `FC6` | F | Controle do mesmo suprimido, com 120 de excesso, em `ponto/tests/test_o280_bateria_da_lei.py:6298` | `COM=True` | NV |
| O280 `FN1` | F | 60 suprimidos saem dos diurnos da dobra em `ponto/tests/test_o280_bateria_da_lei.py:6207` | `N12=True` | NV |
| O280 `FS1` | F | «540 trabalhados, 60 indenizados» em `ponto/tests/test_o280_bateria_da_lei.py:6157` | `COM=True` | NV |
| O280 `FS3` | F | Dobra de 720 menos 60 de intra no cenário indenizado em `ponto/tests/test_o280_bateria_da_lei.py:6136` e `:6173` | `D12=True` | NV |
| O280 `FS5` | F | 60 suprimidos saem dos diurnos em `ponto/tests/test_o280_bateria_da_lei.py:6198` | `N12=True` | NV |
| O280 `A15` | — | Envelope de 26 h, com asserção de 1.439 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:2556` | Para provar o fecho, o teste deve cobrar o span bruto ou o trabalhado líquido da L-031? | NV |
| O280 `A6` | F | «60 suprimidos indenizados» em `ponto/tests/test_o280_bateria_da_lei.py:2277` | `D12=True` | NV |
| O280 `A6b` | F | «60 min de intervalo suprimido indenizado» em `ponto/tests/test_o280_bateria_da_lei.py:2347` | `COM=True` | NV |
| O280 `A7` | — | Borda de 26 h e asserção de 1.560 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:2360` | A borda deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `A9` | — | L-073 e testemunha do par futuro com 900 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:2397` | A testemunha do futuro deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `v3_A6_e_A6b`, A6 | F | 60 suprimidos indenizados com excesso real em `ponto/tests/test_o280_bateria_da_lei.py:3939` | `D12=True` | NV |
| O280 `v3_A6_e_A6b`, A6b | F | «Mínimo 60, gozado 0 → 60» em `ponto/tests/test_o280_bateria_da_lei.py:3940` | `COM=True` | NV |
| O280 `v3_A9` | — | Mesmo total da testemunha do futuro em `ponto/tests/test_o280_bateria_da_lei.py:4866` | O v3 deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `v3_A_a_resposta`, A6 | F | Cenário dos «60 suprimidos indenizados» reaplicado à releitura em `ponto/tests/test_o280_bateria_da_lei.py:2277` e `:4749` | `D12=True` no subcaso | NV |
| O280 `v3_A_a_resposta`, A6b | F | Cenário dos «60 min de intervalo suprimido indenizado» em `ponto/tests/test_o280_bateria_da_lei.py:2347` e `:4752` | `COM=True` no subcaso | NV |
| O280 `v3_A_a_resposta`, A7 | — | Releitura da borda com 1.560 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:4755` | A borda em v3 deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `v3_A_a_resposta`, A15 | — | Releitura do envelope com 1.439 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:4774` | O caso em v3 deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `I26-E2` | — | L-084/L-093 fixam o teto como `660 − 630` em `ponto/tests/test_o280_bateria_da_lei.py:5874` | O teto deve usar o realizado líquido da L-031 ou o cenário deve declarar `D12=True`? | NV |
| O280 `I26-E5` | — | L-084/L-093, controle com janela cadastrada e teto `660 − 540` em `ponto/tests/test_o280_bateria_da_lei.py:5892` e `:5902` | O controle deve usar o realizado líquido ou declarar `D12=True`? | NV |
| O280 `v3_B_P4b` | F | Um só turno, com «60 min suprimidos e indenizados», em `ponto/tests/test_o280_bateria_da_lei.py:5403` | `D12=True` | NV |
| O287 `B17`, rubricas | F | L-090/L-085 e «o intervalo não gozado se indeniza» em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:267` | `N12=True` | NV |
| O287 `B17`, soma das competências | F | L-090 conserva o total do mesmo turno indenizado em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:269` | Mesma fixture de B17 | NV |
| O287 `B21`, rubricas | F | Mesmo turno de B17 com 60 de intra, em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:281` | `N12=True` | NV |
| O287 `B21`, soma de trabalho e abono | F | Uma jornada paga no mesmo cenário de B21 em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:315` | Mesma fixture de B21 | NV |
| O287 `caso_a_caso`, B19 | F | L-084 e 60 de intervalo não gozado indenizados em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:201` | `N12=True` | NV |
| O287 `caso_a_caso`, B22 | F | R3/L-115 e par fechado com «intervalo indenizado» em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:209` | `N12=True` | NV |
| V3 dobra `MORDE_gemeos_sem_pausa` | F | A dobra retira 60 suprimidos em `ponto/tests/test_v3_dobra_split_noturno_porta.py:88` | `N6=True` | NV |
| Core `CATRACA_linhas_reais_congeladas` | R | Registro das ocorrências A1/B1 e nomeadas em `core/tests/test_medida_turno_do_par.py:25` | Atualizados 11 endereços do motor em `core/tests/test_medida_turno_do_par.py:254` | **0** |

**RED e mutantes.** As sondas em memória, com a aritmética do motor da cópia, deram `rc=1` em `edf254f7d` e `rc=0` com a cura para as verificações correspondentes aos dois RED da c1. O mutante que força sempre o caminho indenizável morreu no caso `False`. O mutante que remove a guarda da flag e pré-assinala também com `True` morreu no caso `True`. O mutante que volta a alimentar o AN com a janela contratual morreu com **360 contra 420 minutos**, a mesma falha observada na c1 pela sonda do novo RED. `ponto/tests/test_he_intra_dobrada.py:78`, `ponto/tests/test_e3_metade_intervalo_cadastrado.py:152`, `ponto/tests/test_noturno_desconta_intervalo.py:66`, `ponto/motor_calculo_v2.py:2058`

A execução integral de `red_c1`, `red_c1b`, dos módulos afetados e dos vizinhos está **[nao verificado]**. O Python disponível retornou `ModuleNotFoundError` para `django.test`, e a configuração da suíte aponta para PostgreSQL. `requirements.txt:13`, `config/settings/ci.py:6`

```text
INTERVALO c2: preservar o adicional noturno na pausa pré-assinalada

OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO

Manter a pausa contratual no cálculo da jornada líquida e usar a pausa batida
no adicional noturno do motor. Declarar a flag nas fixtures indenizáveis
e registrar os endereços deslocados da catraca.

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2058, testemunha=TipoEscala.intervalo_indenizavel pelo DNA do dia, RED=test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia + test_ESTRUTURAL_o_motor_LE_intervalo_indenizavel + test_RED_L031_pausa_pre_assinalada_nao_reduz_adicional_noturno, quem-mais-le=motor (total:363, dobra:1937, limite de HE:1960) + DiaPago (app/ponto/services/dia_pago.py:203) + exportação (app/folha/porta_export.py:550) + calculador (app/ponto/calculador/periodo.py:741) + espelho/PDF (app/relatorios/pdf_espelho.py:850), juizes novos=0, padrao=celula soberana
```

## 03/12 14:11 · sessao 88c45fd59b87 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — A guarda de correção está na D1. Ela devolve `correcao_indisponivel` antes da trava e repete a leitura sob a trava. O botão usa o predicado exposto pela porta, e WEB e API traduzem o estado em toast e JSON. [app/chamados/models.py:2468](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2468) [app/chamados/models.py:2546](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2546) [app/chamados/models.py:2568](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2568) [app/chamados/views.py:1320](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:1320) [app/api/views.py:2689](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2689)

A API sem `chamado_id` passa `None` à D1, que procura um cartão vinculado elegível. A chamada interna que omite o argumento preserva a correção de disputa sem cartão. A comparação AST confirmou que a âncora da lista da c19 segue igual. [app/api/views.py:2706](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2706) [app/chamados/models.py:2475](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2475) [app/chamados/services/fio.py:97](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:97) [app/api/views.py:1015](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1015)

| item | sítio | RED e mutante | rc sem cura / com cura / mutante |
| --- | --- | --- | --- |
| D1 direta, antes da trava | [cartao_misto.py:455](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:455) | A c19 reabre. Apagar a recusa barata faz a porta chegar à trava. | `1 / 0 / 1` |
| D1 sob a trava | [cartao_misto.py:469](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:469) | A pergunta da outra disputa volta a pender antes da trava. Apagar a releitura permite a reabertura. | `1 / 0 / 1` |
| POST WEB | [cartao_misto.py:432](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:432) | O teste exige o mesmo erro da API, resposta e contador intactos e uma chamada à D1. Restaurar a pré-guarda WEB deixa a chamada em zero. | `1 / 0 / 1` | [nao verificado]
| POST API, com e sem ID | [cartao_misto.py:409](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409) | A c19 recusa antes da D1. Restaurar a pré-guarda REST volta a deixar a chamada em zero nos dois pedidos. | `1 / 0 / 1` |
| Botão | [cartao_misto.py:488](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:488) | Repor a expressão copiada no fio deixa o botão disponível quando o predicado da D1 devolve `False`. | `1 / 0 / 1` |
| Selo AST das cascas | [test_porta_disputa_ciclo.py:216](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_porta_disputa_ciclo.py:216) | O selo acusa as duas pré-guardas da c19. Reintroduzir a consulta antes da D1 em cada casca, separadamente, derruba o selo. | `1 / 0 / 1` em cada casca |
| Vocabulário da D1 | [test_porta_disputa_ciclo.py:247](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_porta_disputa_ciclo.py:247) | Trocar `correcao_indisponivel` pelo estado anterior nos dois retornos faz o literal novo faltar no selo. | `1 / 0 / 1` |

Os rc do selo AST foram medidos sobre o código-fonte. Os rc comportamentais foram medidos em memória com dublês de ORM, HTTP e trava. Execução da suíte Django com banco e certificação pelo Code e Opus [nao verificado]. [nao verificado]

**Quem-mais-lê (`git grep -n`)**

- `reabrir_por_colab` — os dois POSTs. [app/chamados/views.py:1320](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:1320) [app/api/views.py:2689](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2689)
- `pode_solicitar_correcao` — o serializador da API, o montador do fio e o template WEB. [app/api/views.py:1162](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1162) [app/chamados/services/fio.py:526](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:526) [app/templates/chamados/partials/_card_atendimento.html:199](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/templates/chamados/partials/_card_atendimento.html:199)
- `aguarda_o_colaborador` — o predicado da D1, `todas_respondidas` no fio e o relatório de disputas. [app/chamados/models.py:2473](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2473) [app/chamados/services/fio.py:527](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:527) [app/chamados/relatorios_disputa.py:28](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/relatorios_disputa.py:28)

```text
OBRA: E4C-F5-82-FALTA
Aplica a guarda de correção do cartão na porta D1

LEI-AKITA: origem=app/chamados/models.py::DisputaSupervisao.reabrir_por_colab, testemunha=app/chamados/services/fio.py::aguarda_o_colaborador, RED=app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409 e app/chamados/tests/test_porta_disputa_ciclo.py:216 (rc 1/0/1 em memória), quem-mais-le=app/chamados/views.py:1320 + app/api/views.py:2689 + app/api/views.py:1162 + app/chamados/services/fio.py:526 + app/chamados/relatorios_disputa.py:28 + app/templates/chamados/partials/_card_atendimento.html:199, juizes novos=0, padrao=Policy Enforcement Point

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 03/12 13:54 · sessao 2ba1e3385b13 · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — Atualizei duas linhas de `LINHAS_REGISTRADAS`. O módulo passou sem banco com **35 testes, rc=0**. [Registro](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/core/tests/test_medida_turno_do_par.py:282) [Comando documentado](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/core/tests/test_medida_turno_do_par.py:28) [nao verificado]

A comparação da c4 com o commit pai `e3bed7c8` encontrou os mesmos sítios A1, B1 e nomeados. As duas expressões registradas são idênticas às do pai. [Censo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/core/medida_turno_do_par.py:392)

| Chave | Linha antes | Linha depois | Por que mudou |
|---|---:|---:|---|
| `colaboradores/services/calendario.py::contexto_calendario` · B1 | 273 | [270](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/calendario.py:270) | O hunk de `resolver_dia_oferecido_nas_datas` encurtou em três linhas o trecho acima da ocorrência. [Hunk da c4](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/calendario.py:140) |
| `ponto/janelas.py::competencia_fechada` · B1 | 120 | [84](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/janelas.py:84) | O hunk no topo removeu 36 linhas com `recorte_do_resolver`, `trechos_do_resolver` e seus imports. [Hunk da c4](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/janelas.py:7) |

**RED e mutante.** Antes da edição, o mesmo comando retornou `rc=1` com falha apenas na igualdade de `LINHAS_REGISTRADAS`. O mutante restaurou em memória `[273]` e `[120]` nas duas entradas. O teste focal retornou `rc=1` pela mesma asserção, pois o censo mediu `[270]` e `[84]`. [Asserção](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/core/tests/test_medida_turno_do_par.py:569) [nao verificado]

**Comando executado em `app/`**

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B - <<'PY'
import pathlib
import types
import unittest

path = pathlib.Path('core/tests/test_medida_turno_do_par.py').resolve()
suite = types.ModuleType('suite_turno') [nao verificado]
suite.__file__ = str(path) [nao verificado]
source = path.read_text().replace('from django.test import SimpleTestCase',
                                  'from unittest import TestCase as SimpleTestCase')
exec(compile(source, str(path), 'exec'), suite.__dict__) [nao verificado]
unittest.main(module=suite, verbosity=1) [nao verificado]
PY
```

```text
OBRA: RESOLVER-PASSA-NA-FRENTE

Atualiza na catraca as duas linhas B1 deslocadas pela c4.

LEI-AKITA: origem=app/core/tests/test_medida_turno_do_par.py, testemunha=app/core/tests/test_medida_turno_do_par.py:569, RED=red_c4 GREEN 1 falha da catraca, quem-mais-le=app/chamados/tests/e3_r3_c12_verificar.py:78 e app/chamados/tests/e3_pos_suite_sem_banco.py:23, juizes novos=0, padrao=n/a (instrumento).
```

## 03/12 13:53 · sessao 32e2afd2c9c4 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: O filtro fica. Sem ele, o fechamento sobrescreve a contagem do juiz. No teste sem banco, o resumo manteve `1` com o filtro e publicou `2` com o mutante. `relatorios/cartao_pela_celula.py:202–212, 351–355` · `ponto/tests/test_razao_sobra_c11_sem_banco.py:156–195`

A tela e o PDF põem a contagem do juiz em `turnos_abertos` antes de chamar `folha_manda`. Na competência, `fechamento_lido` pode devolver a linha gravada quando ela está sob guarda. O mapeamento copia `fe.turnos_abertos`, e `aplicar_nos_totais` grava todo valor diferente de `None`. A lavratura atual retorna seus totais sem essa chave. `ponto/services/espelho.py:595–598, 677–681, 1341–1342` · `relatorios/pdf_espelho.py:550–569` · `ponto/services/fechamento.py:659–672` · `relatorios/cartao_pela_celula.py:69–76, 112, 173–212`

| Item | Sítio | Causa | Correção | rc |
|---|---|---|---|---|
| Sem banco | `ponto/tests/test_razao_sobra_c11_sem_banco.py:156–195` | A folha traz `2` e o juiz admite `1` | O resumo mantém `1` e recebe as horas da folha. Passaram 24 testes locais. | `0` |
| RED | `relatorios/cartao_pela_celula.py:353–355` · `ponto/tests/test_razao_sobra_c11_sem_banco.py:195` | O mutante remove a exclusão de `turnos_abertos` antes da aplicação dos totais | O mesmo recorte teve uma única falha, `2 != 1`, com o mutante aplicado em memória. | `1` |
| HTML e PDF | `ponto/tests/test_razao_sobra_leitores.py:151–200` · `templates/ponto/espelho.html:90–94` · `relatorios/pdf_espelho.py:624–633, 921` | A folha traz `1` e a entrada vinculada à sobra deixa `0` para publicação | O teste passa a conferir `0` nos dois resumos, a ausência do aviso no HTML e a sinalização por linha no PDF. | `1` no import de `django.template`. Resultado da integração [nao verificado]. |

Comando `--only` para o Code, a partir de `app/`. A execução na Pista e a verificação do opus ficam [nao verificado]. `bin/suite.sh:25–26, 320–329`

```bash
PYTHONDONTWRITEBYTECODE=1 ../bin/suite.sh \
  --dir /home/ronald/wt-codex-razao-da-sobra-121013 \
  --only "ponto.tests.test_razao_sobra_c11_sem_banco ponto.tests.test_razao_sobra_leitores"
```

```json
{
  "mutantes": [
    {
      "nome": "MUT_FOLHA_SOBRESCREVE_ABERTOS",
      "arquivo": "app/relatorios/cartao_pela_celula.py",
      "antes": "        if _tot:\n            _tot = {chave: valor for chave, valor in _tot.items() if chave != 'turnos_abertos'}\n        aplicar_nos_totais(resumo, _tot)",
      "depois": "        aplicar_nos_totais(resumo, _tot)"
    }
  ]
}
```

```text
Fixa a contagem do juiz quando o resumo recebe os totais da folha

OBRA: RAZAO-DA-SOBRA
LEI-AKITA: origem=ponto/juiz_dia_aberto.py:4, testemunha=relatorios/cartao_pela_celula.py:352, RED=red_c16 MUT_FOLHA_SOBRESCREVE_ABERTOS sobrevive, quem-mais-le=templates/ponto/espelho.html:90 e relatorios/pdf_espelho.py:556 e api/views.py:1433, juizes novos=0, padrao=fonte unica
```

## 03/12 13:52 · sessao 1dc44ae97081 · FIO-DUP · construtor · origem=Code

RESUMO: achado | próximo: Code rodar os RED de integração e o Ruff | onde: app/ponto/tests/test_fechar3_troca_escala_gate.py:436

O gate de `reconciliar()` voltou a aplicar O168 à categoria `disputa_supervisao`. Os dois fechos FIO-DUP do cartório consultam o mesmo juiz sob a trava do fecho. O materializador delega o fecho dessa categoria ao gate e mantém a leitura do veredito no universo do crédito para o destino comum. [app/chamados/models.py:734] [app/ponto/services/cartorio.py:1690] [app/chamados/services/materializacao.py:1375]

O BUG 31 usa `DisputaSupervisao.respostas_sem_veredito` no universo do crédito. A declaração O168 responde pela conversa do chamado no fecho pelo sistema. A distinção está no universo consultado. [app/chamados/juizes.py:2213] [app/core/juizes.py:315]

| item | sítio | RED | rc |
|---|---|---|---|
| 1. FIO-DUP | `app/ponto/services/cartorio.py:1720` | A base fecha com resposta pendente na origem. A c7 conserva o chamado e registra a recusa. `app/ponto/tests/test_fechar3_troca_escala_gate.py:436` | Base `1`, c7 `0`, mutante `1` em memória |
| 1. FIO-DUP-C8 | `app/ponto/services/cartorio.py:1736` | A base fecha o irmão C8 com resposta pendente na origem. A c7 conserva o irmão. `app/ponto/tests/test_fechar3_troca_escala_gate.py:475` | Base `1`, c7 `0`, mutante `1` em memória |
| 2. BUG 31 × O168 | `app/chamados/services/materializacao.py:1375` | Ao morrer o destino, a base muda a trilha do pai para BUG 31. A c7 mantém a recusa O168. `app/chamados/tests/test_laco_hx_x_bug31.py:133` | Base `1`, c7 `0`, mutante `1` em memória |
| 3. Rótulos e fixtures | `app/chamados/juizes.py:2713`, `app/docs/JUIZES.md:113` | O contador filtra a categoria. O RED do cartório cobre o fecho comum e a exclusão da contagem. As fixtures de S143 e OS6 voltaram ao escopo da base. `app/ponto/tests/test_fechar3_troca_escala_gate.py:458`, `app/chamados/tests/test_fio_disputa_resolvido.py:117`, `app/chamados/tests/test_os6_relogio_memoria.py:462`, `app/ponto/tests/test_os6_turno_aberto_saida.py:479` | Ambos os mutantes `1` em memória |
| 4. Verificação | `app/chamados/tests/e4b_c12_sitios.json:294`, `app/requirements.txt:34` | 91 testes sem banco passaram. `py_compile` em memória passou em 11 arquivos e `git diff --check` passou. | `0`. Ruff indisponível nesta cópia. RED de integração e módulos Django [nao verificado] |

O RED direto de c6 foi retirado junto com a regra generalizada. A cobertura ficou no RED do cartório, que verifica o fecho comum antes de verificar a retenção no FIO-DUP. Uma rodada adicional parou na importação de `django.test` e `django.utils`. A certificação em Django fica com o Code. [app/chamados/tests/test_fio_disputa_resolvido.py:117] [app/ponto/tests/test_fechar3_troca_escala_gate.py:458] [app/ponto/tests/test_out_do_lote.py:24] [app/core/fmt.py:8]

**Comandos de integração para o Code**, em cópia de verificação com os testes da c7, a partir da raiz. A rodada c7 deve dar `0`. Cada execução com produção de `c4b20682b` deve dar `1` pelo motivo da tabela. [nao verificado]

```bash
r1=ponto.tests.test_fechar3_troca_escala_gate.TrocaDeEscalaNaoPrendeOChamadoTest.test_RED_fio_dup_preserva_resposta_sem_veredito_so_na_origem
r2=ponto.tests.test_fechar3_troca_escala_gate.TrocaDeEscalaNaoPrendeOChamadoTest.test_RED_fio_dup_c8_preserva_irmao_com_resposta_so_na_origem
r3=chamados.tests.test_laco_hx_x_bug31.LacoHxBug31Test.test_RED_materializacao_delega_o_fecho_do_pai_ao_o168

teste() { [nao verificado]
    (cd app && PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings.ci "$@")
}

teste "$r1" "$r2" "$r3" [nao verificado]

git checkout c4b20682b -- app/chamados/models.py app/chamados/juizes.py app/ponto/supra_juiz.py app/ponto/services/cartorio.py
teste "$r1" [nao verificado]
teste "$r2" [nao verificado]

git checkout c4b20682b -- app/chamados/services/materializacao.py
teste "$r3" [nao verificado]
```

```json
[
  {
    "nome": "MUT_sem_guarda_cartorio",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "                if pendentes:\n                    chamado._registrar_recusa_por_conversa(pendentes)\n                    return False\n",
    "depois": "",
    "deve_cair": [
      "test_RED_fio_dup_preserva_resposta_sem_veredito_so_na_origem",
      "test_RED_fio_dup_c8_preserva_irmao_com_resposta_so_na_origem"
    ]
  },
  {
    "nome": "MUT_gate_sem_categoria",
    "arquivo": "app/chamados/models.py",
    "antes": "if not self.pk or self.categoria != 'disputa_supervisao':",
    "depois": "if not self.pk:",
    "deve_cair": ["test_RED_fio_dup_preserva_resposta_sem_veredito_so_na_origem"]
  },
  {
    "nome": "MUT_contador_sem_categoria",
    "arquivo": "app/chamados/juizes.py",
    "antes": "pais = ChamadoColaborador.objects.filter(pk__in=_ids, categoria='disputa_supervisao')",
    "depois": "pais = ChamadoColaborador.objects.filter(pk__in=_ids)",
    "deve_cair": ["test_RED_fio_dup_preserva_resposta_sem_veredito_so_na_origem"]
  },
  {
    "nome": "MUT_sobrepoe_credito_ao_o168",
    "arquivo": "app/chamados/services/materializacao.py",
    "antes": "pend = [] if alvo.categoria == 'disputa_supervisao' else irmas_respondidas_sem_consumo(alvo)",
    "depois": "pend = irmas_respondidas_sem_consumo(alvo)",
    "deve_cair": ["test_RED_materializacao_delega_o_fecho_do_pai_ao_o168"]
  }
]
```

```text
OBRA: FIO-DUP

Restaurar o escopo do O168 e preservar a conversa nos fechos FIO-DUP

LEI-AKITA: origem=app/chamados/models.py:734 e app/ponto/services/cartorio.py:1690, testemunha=app/core/juizes.py:315-316, RED=app/ponto/tests/test_fechar3_troca_escala_gate.py:436 e :475 e app/chamados/tests/test_laco_hx_x_bug31.py:133 (base e mutantes rc=1 em memória, c7 rc=0 em memória, integração [nao verificado]), quem-mais-le=app/chamados/services/materializacao.py:1375 e app/chamados/juizes.py:2713 e app/ponto/management/commands/supra_juiz.py:261, juizes novos=0, padrao=juiz unico
```

## 03/12 13:50 · sessao c9b8ff2ac36e · PISTA3-NA-ESTEIRA · verificador · origem=Code

APROVA

Os dois pontos do c21 foram resolvidos. Dentro do delta, cada afirmação de cobertura tem asserção no selo indicado. `bin/tests/test_suite_rota_pista.sh:7–12,530`

- **Conversão `3/75 → 1`.** Os dois casos e os dois mutantes exercitam `--only appA`. `--volta HEAD` exige o pedido `--only appA.tests`, `rc 0` e zero chamadas à trava. A conversão em `--volta` e na inteira `pre-opus` continua sem caso direto, limite agora explícito no cabeçalho. `bin/tests/test_suite_rota_pista.sh:11,185–195,227–233,301–307,415–416,515–516,530`
- **Verde do pouso pela pista.** O selo de rota usa o certificador real e exige `pede`, `espera` e `log` do job esperado, `CERTIFICA`, `certifica_rc=0`, `rc` final `0` e zero chamadas à trava. O certificador confere o ID do recibo contra o do log. O selo de pouso exige uma ida à trava na queda antes do aceite, na recusa do certificador com `espera=0` e no vermelho remoto provado. `bin/tests/test_suite_rota_pista.sh:37,309–324` · `bin/pista_certifica.sh:59–70` · `bin/tests/test_suite_pouso_na_pista.sh:626–632,674–705`
- **Demais cláusulas do OK.** O selo exige pedido à pista para `--only` e `--volta`, e `pede`, `espera` e `log` do mesmo ID para a inteira `pre-opus`. Exige uma chamada à trava e zero à pista para recorte de pouso, chamada sem `--dir`, `REGUA_DB=test_raia` e `-- --failfast`. Para `--seco`, exige zero chamadas a ambos. Para a inteira com motivo inválido, exige também `rc 2`. `bin/tests/test_suite_rota_pista.sh:167–176,185–195,227–250,326–330`

A sessão informou `rota=0` e `pouso=0` às 13:47. Execução independente nesta revisão [nao verificado]. [nao verificado]

## 03/12 13:39 · sessao 4b195e024372 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

EXPORTADA: ESCREVE (nova)

| Escritor | Porta | Filtro de exportada (arquivo:linha) | Nova no delta? |
|---|---|---|---|
| Cartório, `lavrar_veredito` → `carimbar` | Cron → `processar_cartorio --apply` por empresa (`app/config/crons.py:616`) | **Não.** O cron usa a seleção do comando, que passa ao cartório as células anteriores a hoje (`app/ponto/management/commands/processar_cartorio.py:49`, `:61`, `:65`). | A chave é nova. A mesma porta já gravava `lampadas`, `minutos_previstos` e outros campos da ata na base (`8cca5719b`, `app/ponto/services/cartorio.py:757`, `:1905`, `:1930`). |
| Mesmo escritor | Comando `processar_cartorio` manual (`app/ponto/management/commands/processar_cartorio.py:25`) | **Não.** `--apply` habilita a escrita e `--forcar` permite rejulgar com impressão igual. Nenhuma das opções consulta o estado da exportação (`app/ponto/management/commands/processar_cartorio.py:27`, `:29`, `:61`, `:65`; `app/ponto/services/cartorio.py:1443`). | Chave nova na lavra já existente da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`, `:1930`). |
| Mesmo escritor, via `julgar_celula` | Signals de save/delete de batida e ausência e save de justificativa (`app/ponto/signals.py:85`, `:136`, `:143`, `:148`, `:155`, `:166`) | **Não.** O signal evita reentrada. `julgar_celula` verifica existência da célula e teto temporal, e chama o mesmo lote com uma célula (`app/ponto/signals.py:90`, `:93`; `app/ponto/services/cartorio.py:2095`, `:2103`, `:2116`). | Chave nova na lavra já existente da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`, `:2113`). |
| Mesmo escritor, via `julgar_celula` | Signal de criação ou mudança de `status_local` de chamado (`app/chamados/signals.py:195`, `:200`, `:224`) | **Não.** `dia_do_fato` escolhe o dia, e `em_julgamento()` evita reentrada. As operações que usam `cartorio.calado()` também suprimem esse signal (`app/chamados/signals.py:218`, `:221`; `app/chamados/services/competencia_trancada.py:202`, `:279`; `app/ponto/services/cartorio.py:120`). | Chave nova na mesma lavra da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| Mesmo escritor, via `julgar_celula` | View **Cobrar este dia** → `cobrar_dia` (`app/chamados/views_cobrar.py:324`, `:343`) | **Não.** A view checa permissão e área. O serviço exige dia anterior a hoje e chama com `forcar=True, toque=True` (`app/chamados/views_cobrar.py:331`, `:334`; `app/chamados/services/cobrar_dia.py:28`, `:41`). | Chave nova na mesma lavra da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| Mesmo escritor, via `julgar_celula` | View **Resolver dia** e edição de vínculo → `reconciliar_apos_vinculo` (`app/ponto/views.py:3558`, `:3560`; `app/colaboradores/views.py:448`; `app/colaboradores/services/vinculo.py:347`) | **Não** nesse rejulgamento. O serviço pula dias com veredito humano e dias já rejulgados, e força o julgamento dos demais. A lavra administrativa direta recebe só o veredito (`app/colaboradores/services/pos_vinculo.py:56`, `:62`, `:73`; `app/ponto/services/veredito_celula.py:357`). | Chave nova na lavra do cartório que já existia na base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| Mesmo escritor, via `julgar_celula` | Regeneração de vínculo por signal ou correção de cadastro (`app/escala/signals.py:73`, `:125`; `app/colaboradores/services/vinculo.py:330`; `app/ponto/portas/celula.py:479`) | **Sim** na regeneração ordinária. `competencia_fechada_para_celula` consulta `competencia_entregue` ou holerite publicado. A regeneração pula as janelas protegidas. A retificação explícita usa `apesar_da_lavra` para abrir essa guarda (`app/folha/export.py:702`, `:723`; `app/ponto/management/commands/gerar_celulas.py:181`; `app/ponto/portas/celula.py:218`, `:275`, `:284`, `:338`; `app/ponto/portas/regen_exportada.py:179`). | Chave nova na mesma lavra da base, quando o dia chega ao cartório (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| Mesmo escritor, via `julgar_celula` | Cron `vigia_de_hora --apply` (`app/config/crons.py:367`; `app/ponto/management/commands/vigia_de_hora.py:28`) | **Não.** O recorte é hoje e ontem, com os critérios de turno e marcos vencidos (`app/ponto/services/vigia_de_hora.py:22`, `:30`, `:164`, `:182`). | Chave nova na mesma lavra da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| `carimbar_precedencia` | Depois de `julgar_celula`, nas portas que passam pelo julgamento avulso (`app/ponto/services/cartorio.py:2070`, `:2127`) | **Sem filtro próprio.** Se `precedencia` mudou, salva a ata inteira e conserva as chaves que já estavam nela (`app/ponto/portas/celula.py:1246`, `:1253`). | Já gravava `precedencia` na base. Pode regravar o JSON com `chamados_acusadores` presente. Os IDs são calculados pela lavra do cartório (`app/ponto/portas/celula.py:1249`; `app/ponto/services/cartorio.py:1910`). |

A escrita nova é a lista de IDs na ata. Com `apply_` e veredito efetivo `cobranca_indevida`, o cartório acrescenta a chave e entrega a ata a `lavrar_veredito`. A comparação do JSON em `celula.py:1095` basta para marcar a ata como alterada, e `carimbar` a inclui no `save`. Uma célula já julgada com impressão igual pode ser pulada antes da lavra. O piso do cartório rege a emissão de chamados. Ocorrência efetiva em produção [nao verificado]. `app/ponto/services/cartorio.py:1443`, `:1782`, `:1905`, `:1933`; `app/ponto/portas/celula.py:1095`, `:1127`, `:1236`, `:1000`.

**Leitores de `chamados_acusadores` — `git grep -w`**

- `app/folha/export.py:1411` é o único leitor direto da chave na ata. Copia os IDs para o detalhe de `espelho_cobranca_indevida` quando `com_lastro` está ativo, via `com_dias=True`. `app/folha/export.py:1336`, `:1412`; `app/folha/fora_da_folha.py:121`.
- `app/folha/portas_retencao.py:113` lê a cópia, cruza os IDs com a fila publicada e monta os destinos dos chamados. Esses destinos chegam ao retrato e a “O que segura”. `app/folha/portas_retencao.py:114`; `app/folha/fora_da_folha.py:222`, `:283`; `app/folha/retrato_folha.py:1037`.
- O restante do censo é a atribuição do cartório e ocorrências de teste. `app/ponto/services/cartorio.py:1910`; `app/ponto/tests/test_os6_lastro_sem_banco.py:39`, `:46`, `:62`; `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:19`, `:43`; `app/folha/tests/test_os6_fio_unico_sem_banco.py:141`.

**Dinheiro, TXT e holerite.** O censo da chave aponta para os links de retenção. O motor usa outros campos da ata, como `lampadas` e `orfas`. O TXT usa o veredito na classificação de elegibilidade e o `FechamentoMensal` na montagem dos valores. O download lê o conteúdo já registrado, e o holerite armazena o PDF recebido. `app/ponto/motor_calculo_v2.py:643`; `app/ponto/juiz_batida.py:162`; `app/folha/export.py:819`, `:836`, `:1086`, `:1442`; `app/folha/views.py:588`; `app/holerite/views.py:1251`, `:1259`.

## 03/12 13:38 · sessao c1dbc42ca6ac · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

**RESUMO** — Atualizei somente `app/core/tests/test_medida_turno_do_par.py`. Os 35 testes passaram com **rc 0**. Ao carregar em memória apenas esse arquivo da base `6ebf8989d`, os mesmos 35 testes deram **rc 1**, com duas falhas. [Procedimento de teste](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:28)

| Entrada | Antes | Depois | Sítio | rc do módulo |
|---|---|---|---|---|
| `_pares_marcados` · A1 | `[812]` | `[820]` | [turnos.py:820](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:820) | 1 → 0 |
| `_julgar_colab_corpo` · B1 | `[1238, 1395]` | `[1249, 1406]` | [cartorio.py:1249](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/services/cartorio.py:1249), [cartorio.py:1406](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/services/cartorio.py:1406) | 1 → 0 |
| `_dia_das_batidas_puro` · B1 | `[3058]` | `[3066]` | [turnos.py:3066](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:3066) | 1 → 0 |
| `dia_do_turno_da_batida` · B1 | `[3035]` | `[3043]` | [turnos.py:3043](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:3043) | 1 → 0 |
| `par_completo` · B1 | `[2237]` | `[2245]` | [turnos.py:2245](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:2245) | 1 → 0 |
| `Command._processar` · `B2_menos_B1` | Ausente | Registrado | [processar_cartorio.py:67](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/management/commands/processar_cartorio.py:67), [registro:452](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:452) | 1 → 0 |

As cinco entradas de linha têm chamadas idênticas na AST quando se desconsideram as coordenadas. Em `Command._processar`, a forma da chamada mudou de `_tz.localdate()` no antigo `Command.handle` (`fce03aeb3:app/ponto/management/commands/processar_cartorio.py:38`) para `agora.date()`. O operando vem do relógio local e `hoje` continua sendo o corte civil da fila. A nova forma entra em B2 pela chamada `.date()` e fica fora de B1 pela origem do operando. [Origem de `agora`](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/management/commands/processar_cartorio.py:66) [Filtro da fila](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/management/commands/processar_cartorio.py:77) [Critério AST](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/medida_turno_do_par.py:216)

**RED e mutantes.** Restaurar isoladamente cada um dos cinco valores da coluna **Antes** fez falhar a igualdade de `LINHAS_REGISTRADAS`. Remover apenas `Command._processar` de `CLASSIFICAR['B2_menos_B1']` fez falhar a igualdade de `CLASSIFICAR`. A reversão conjunta do arquivo reproduziu essas duas falhas no módulo completo. [Asserção de linhas](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:569) [Asserção de classificação](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:575)

```text
OBRA: ABONO-X-SAIDA-ANTECIPADA

Atualiza as ocorrências AST registradas na catraca do turno do par

LEI-AKITA (origem=app/core/tests/test_medida_turno_do_par.py, testemunha=a catraca por AST, RED=modulo vermelho sem a volta, quem-mais-le=so a catraca, juizes novos=0, padrao=n/a (instrumento))

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 03/12 13:37 · sessao 307f46a78227 · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

**RESUMO — c4 implementada.** O Resolver consulta o `_C20` antes de escrever em dia trancado, oferece a resolução de perguntas abertas em dias passados da competência corrente e restaura a reconciliação do intervalo do lote. O app mantém a pergunta resolvida no histórico até o fim da competência da decisão. A matriz local passou com 15 testes. [veredito_celula.py:271](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/veredito_celula.py:271) [calendario.py:97](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/calendario.py:97) [views.py:3560](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/views.py:3560) [pergunta_no_app.py:80](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/pergunta_no_app.py:80) [matriz:471](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:471) [nao verificado]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| R1 | `ponto/services/veredito_celula.py:271` | c3 recusou com zero chamadas ao `_C20`. c4 recusou com contagens de Batida e decisão iguais às iniciais. [teste:471](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:471) | M1 gravou 2 batidas e 1 decisão na fixture. | c3 `1`, c4 `0`, M1 `1` |
| R2 | `colaboradores/services/calendario.py:816` | c3 devolveu oferta `False`. c4 ofereceu, resolveu e gravou o silêncio. [teste:496](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:496) | M2 restringe a oferta à competência passada. | c3 `1`, c4 `0`, M2 `1` |
| R3 | `chamados/services/pergunta_no_app.py:89` | c3 omitiu a pergunta no histórico em 18 e 20/11. c4 mostrou a pergunta nos dois dias e a retirou na virada de 21/11. [teste:504](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:504) | M3 volta a filtrar pela competência do dia da pergunta. | c3 `1`, c4 `0`, M3 `1` |
| R4 | `colaboradores/services/calendario.py:117` | Dia da competência corrente sem pergunta ficou sem oferta nas duas voltas. [teste:516](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:516) | M4 oferece independentemente da pergunta aberta. | c3 `0`, c4 `0`, M4 `1` |
| R5 | `ponto/views.py:3560` | c3 pulou o dia intermediário sem pergunta. c4 reconciliou o intervalo inteiro. [teste:521](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:521) | M5 suprime a reconciliação do lote. | c3 `1`, c4 `0`, M5 `1` |
| R6 | `chamados/tests/test_o44_tranca_nao_barra_o_toque.py:377` | A porta tem registro próprio pelo aval. Os três testes estruturais O44 passaram via R6. [teste:530](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:530) | M6 devolve o recorte ao cartório. Caíram o selo do cartório e o inventário de leitores. | c4 `0`, M6 `1` |

O `_C20` lê o acervo fechado quando recebe o par colaborador e dia. A consulta por pergunta preserva o efeito do toque posterior sobre a vitalidade. A recusa do ato direto acontece na porta. A reconciliação do lote e o recompute voltam a receber seus intervalos completos, como no `main`. [juizes.py:1031](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/juizes.py:1031) [views.py:3560](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/views.py:3560) [nucleo.py:40](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/nucleo.py:40)

- **c4 local:** `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_resolver_passa_na_frente`, 15 testes, `rc=0`. Outros 23 testes do recorte de relógio, oferta e recompute também passaram com `rc=0`. Atualizei as expectativas vizinhas que exigiam o corte antigo. [matriz:471](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:471) [test_e3_r3_c5_sem_banco.py:256](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e3_r3_c5_sem_banco.py:256) [test_e3_degrau_dono_e_porta.py:792](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e3_degrau_dono_e_porta.py:792) [nao verificado]
- **c3 e mutantes:** executei os testes com as fontes de `e3bed7c83a2e2bbe25670ddc9bdc31ef8dbe3e9c` lidas por `git show` e substituídas em memória. R1, R2, R3 e R5 falharam por asserção, com dois subcasos em R3. R4 passou. Cada mutante caiu com `rc=1` nos alvos indicados, sem erros de execução. [e4_catracas.py:1](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/e4_catracas.py:1) [matriz:471](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:471)
- **`--only` e lint:** `PYTHONDONTWRITEBYTECODE=1 bash ../bin/suite.sh --dir "$PWD/.." --only 'ponto.tests.test_resolver_passa_na_frente chamados.tests.test_o44_tranca_nao_barra_o_toque.O44SeloEstruturalTest' --seco` retornou `rc=0`. A rota real usa Git e SSH, então a execução ficou no modo seco. `ruff check --no-cache --config ruff.toml` nos Python alterados retornou `rc=0`. Suite Django, integração e produção [nao verificado]. [suite.sh:302](/home/ronald/wt-codex-resolver-passa-na-frente-130357/bin/suite.sh:302) [suite.sh:436](/home/ronald/wt-codex-resolver-passa-na-frente-130357/bin/suite.sh:436) [ruff.toml:1](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ruff.toml:1)

**Quem mais lê**

- `_C20` e sua forma em lote são lidos pelo C6, pelo reconciliador, pela emissão de disputa, pelo encerramento no modelo e pela tarefa do dia. [C6:1522](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/juizes.py:1522) [reconciliador:804](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/reconciliador.py:804) [emissão:2115](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/disputa_emissao.py:2115) [modelo:2080](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/models.py:2080) [tarefa:600](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/tarefa_do_dia.py:600)
- A grade e a tarefa do dia leem a oferta. A API do app lê o histórico. Os formulários avulso e em lote usam a mesma URL do Resolver, e `declarar_dia` também usa o serviço de veredito. [grade:138](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/templates/colaboradores/partials/_calendario_grade.html:138) [tarefa:764](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/tarefa_do_dia.py:764) [API:2560](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/api/views.py:2560) [avulso:17](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/templates/ponto/partials/_veredito_dia.html:17) [lote:2](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/templates/ponto/partials/_veredito_lote_barra.html:2) [declarar_dia:215](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/declarar_dia.py:215)
- Os sinais e o flip chamam o recompute. Cobrar dia e pós-vínculo chamam o cartório. A exportação lê a janela de competência. [signals:27](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/signals.py:27) [flip:55](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/flip_batida.py:55) [cobrar_dia:41](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/cobrar_dia.py:41) [pós-vínculo:73](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/pos_vinculo.py:73) [exportação:50](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/folha/export.py:50)

**`mut.json`**

```json
[
  {
    "nome": "M1_SEM_C20",
    "arquivo": "ponto/services/veredito_celula.py",
    "antes": "if dia_da_pergunta_trancado(colaborador=colaborador, dia=data):",
    "depois": "if False:",
    "deve_cair": ["test_r1_tranca_do_acervo_recusada_pelo_c20_antes_da_escrita"]
  },
  {
    "nome": "M2_SO_COMPETENCIA_PASSADA",
    "arquivo": "colaboradores/services/calendario.py",
    "antes": "pergunta_aberta=_dia['data'] in _perg_aberta",
    "depois": "pergunta_aberta=(_dia['data'] in _perg_aberta and _dia['data'] < _ini_comp_atual)",
    "deve_cair": ["test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve"]
  },
  {
    "nome": "M3_CORTE_PELA_DATA_DA_PERGUNTA",
    "arquivo": "chamados/services/pergunta_no_app.py",
    "antes": "inicio, _ = janela_atual(timezone.localdate(agora), colab.empresa)\n    inicio_da_competencia = timezone.make_aware(datetime.datetime.combine(inicio, datetime.time.min))\n    dias_decididos = (CelulaDia.objects.filter(colaborador=colab, veredito_via=VIA_HUMANA)",
    "depois": "inicio, fim = janela_atual(timezone.localdate(agora), colab.empresa)\n    inicio_da_competencia = timezone.make_aware(datetime.datetime.combine(inicio, datetime.time.min))\n    dias_decididos = (CelulaDia.objects.filter(colaborador=colab, data__range=(inicio, fim), veredito_via=VIA_HUMANA)",
    "deve_cair": ["test_r3_historico_do_dia_passado_ate_o_fim_da_competencia_da_decisao"]
  },
  {
    "nome": "M4_OFERECE_SEM_PERGUNTA",
    "arquivo": "colaboradores/services/calendario.py",
    "antes": "pergunta_aberta=_dia['data'] in _perg_aberta",
    "depois": "pergunta_aberta=True",
    "deve_cair": ["test_r4_competencia_corrente_sem_pergunta_segue_sem_oferta"]
  },
  {
    "nome": "M5_SEM_RECONCILIACAO_DO_LOTE",
    "arquivo": "ponto/views.py",
    "antes": "if oks:\n        from colaboradores.services.pos_vinculo import reconciliar_apos_vinculo\n        reconciliar_apos_vinculo(colab, min(datas), max(datas), autor=request.user, motivo='resolver_dia')",
    "depois": "if oks and min(datas) == max(datas):\n        from colaboradores.services.pos_vinculo import reconciliar_apos_vinculo\n        reconciliar_apos_vinculo(colab, min(datas), max(datas), autor=request.user, motivo='resolver_dia')",
    "deve_cair": ["test_r5_lote_reconcilia_intervalo_inclusive_dia_nao_selecionado_sem_pergunta"]
  },
  {
    "nome": "M6_CARTORIO_RECORTA",
    "arquivo": "ponto/services/cartorio.py",
    "antes": "from ponto.management.commands.detectar_ausencias import Command as _Emissor\n    hoje = _tz.localdate()",
    "depois": "from ponto.management.commands.detectar_ausencias import Command as _Emissor\n    from chamados.juizes import dia_da_pergunta_trancado\n    if apply_ and dia_da_pergunta_trancado(colaborador=colaborador, dia=data):\n        return None\n    hoje = _tz.localdate()",
    "deve_cair": [
      "test_r6_o44_registra_a_porta_e_rejeita_recorte_do_cartorio",
      "test_o_cartorio_nao_le_mais_a_TRANCA",
      "test_quem_le_a_tranca_em_producao"
    ]
  }
]
```

**Mensagem de commit** [nao verificado]

```text
OBRA: RESOLVER-PASSA-NA-FRENTE

Consulta a tranca na porta do Resolver e restaura a reconciliação do lote
Oferece o Resolver na competência corrente com pergunta aberta e publica o histórico pela competência da decisão

LEI-AKITA (origem=RESOLVER-B3-0312-1325 + CONTRATO-RESOLVER-REDUZIDO-V2-2411-1520, testemunha=chamados/juizes.py::dia_da_pergunta_trancado, RED=ponto/tests/test_resolver_passa_na_frente.py:471 R1-R6, quem-mais-le=chamados/juizes.py:1522 + chamados/reconciliador.py:804 + chamados/services/disputa_emissao.py:2115 + chamados/models.py:2080 + chamados/services/tarefa_do_dia.py:600, juizes novos=0, padrao=juiz unico)
```

## 03/12 13:34 · sessao 15e54bf4b1a7 · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 2

1. **Selo sem mordida no `--volta`.** A frase põe `--only` e o recorte derivado de `--volta` sob a conversão `3/75 → 1`. Os casos e os dois mutantes de conversão usam apenas `--only appA`. O caso `--volta HEAD` exige o pedido `--only appA.tests`, `rc 0` e zero idas à trava. O código usa a mesma conversão nos dois recortes e na inteira `pre-opus`. `bin/tests/test_suite_rota_pista.sh:227–233,301–307,415–416,515–516,530` · `bin/suite.sh:210–226,654–677,683–686`
2. **Texto que promete o que o código não faz.** “A inteira de pouso […] só é verde pelo certificador” precisa limitar o verde à pista. O próprio selo exige `pede`, `espera` e `log` do job esperado, usa o certificador real e exige `certifica_rc=0`, `rc 0` e zero idas à trava. A recusa é exercitada em outro arquivo. Em caso de recusa com `espera` igual a `0`, a suite pode seguir para a VM e devolver o código da rodada pela trava, inclusive `0`. `bin/tests/test_suite_rota_pista.sh:37,309–324,530` · `bin/tests/test_suite_pouso_na_pista.sh:626–632` · `bin/suite.sh:654–663,691,758–761,820–821`

**Demais trechos conferidos no próprio selo**

- Com `--dir`, `--only appA` e o recorte de `--volta HEAD` têm pedido à pista assertado. A inteira `pre-opus` tem um `pede` para o SHA esperado, `espera` e `log` para o ID derivado desse pedido, e `rc 0`. A frase deixa a conversão fora da cláusula da inteira. `bin/tests/test_suite_rota_pista.sh:60–65,167–176,185–195,227–233,530`
- O recorte de pouso exige uma ida à trava e zero chamadas à pista. `--seco` exige zero chamadas a ambas e `rc 0` na inteira `pre-opus` e no recorte. `bin/tests/test_suite_rota_pista.sh:243–248,326–330`
- Sem `--dir`, com `REGUA_DB=test_raia` e com `-- --failfast`, os casos exigem uma ida à trava e zero chamadas à pista. A frase nomeia a flag exercitada e reserva a recusa por motivo inválido à inteira, cujo caso exige `rc 2` e zero chamadas a ambas. `bin/tests/test_suite_rota_pista.sh:237–250,530`

**Delta.** O blob da cópia bate com `c4413221e`. A reversão em memória do texto do `echo` reproduz `ca76c36fc`. As asserções, os mutantes, a condição `OK`/`RED` e `exit "$falhou"` são idênticos. `delta.diff:2,5–11` · `bin/tests/test_suite_rota_pista.sh:527–531`

Execução funcional do selo e dos mutantes [nao verificado].

## 03/12 13:31 · sessao 9a341b1c95e6 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

**DELTA — Atualize no mesmo commit as cinco entradas de `LINHAS_REGISTRADAS` e inclua `Command._processar` em `CLASSIFICAR['B2_menos_B1']`.** `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`

Rodei apenas o módulo da catraca em memória, pelo procedimento de `app/core/tests/test_medida_turno_do_par.py:28`. A wt `6ebf8989d` reproduziu as duas falhas em 35 testes. O `main` atual `bb88e1691` passou os 35, e os dois testes também passaram no ancestral comum `dc4b9867d`. A correção dessas falhas independe de recompor a wt com o `main`. `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`

A catraca lê os `.py` de produção sob `app/` e congela a linha da ocorrência na AST. O `812 → 820` do anexo é o mesmo `zip` de `_pares_marcados`: o delta da ABONO acrescentou oito linhas acima, e a entrada do registro continuou em `[812]`. O delta também alterou `cartorio.py`, `processar_cartorio.py` e parte do próprio registro. `app/core/medida_turno_do_par.py:203`, `app/core/medida_turno_do_par.py:448`, `app/ponto/turnos.py:820`, `app/ponto/services/cartorio.py:1249`, `app/ponto/management/commands/processar_cartorio.py:67`, `app/core/tests/test_medida_turno_do_par.py:259`, `app/core/tests/test_medida_turno_do_par.py:325`

| Entrada de `LINHAS_REGISTRADAS` | Registro na wt | Valor medido |
|---|---|---|
| `_pares_marcados` · A1 | `app/core/tests/test_medida_turno_do_par.py:259` | `[812]` → `[820]` em `app/ponto/turnos.py:820` |
| `_julgar_colab_corpo` · B1 | `app/core/tests/test_medida_turno_do_par.py:325` | `[1238, 1395]` → `[1249, 1406]` em `app/ponto/services/cartorio.py:1249` e `app/ponto/services/cartorio.py:1406` |
| `_dia_das_batidas_puro` · B1 | `app/core/tests/test_medida_turno_do_par.py:343` | `[3058]` → `[3066]` em `app/ponto/turnos.py:3066` |
| `dia_do_turno_da_batida` · B1 | `app/core/tests/test_medida_turno_do_par.py:344` | `[3035]` → `[3043]` em `app/ponto/turnos.py:3043` |
| `par_completo` · B1 | `app/core/tests/test_medida_turno_do_par.py:345` | `[2237]` → `[2245]` em `app/ponto/turnos.py:2245` |

Em `CLASSIFICAR['B2_menos_B1']`, insira `ponto/management/commands/processar_cartorio.py::Command._processar` entre as linhas 451 e 452. O `agora.date()` é a única entrada nova nessa lista. Com essas seis mudanças aplicadas só em memória, passaram os dois testes que falharam e os de contagem e composição, com as asserções originais. `app/core/tests/test_medida_turno_do_par.py:451`, `app/ponto/management/commands/processar_cartorio.py:67`, `app/core/tests/test_medida_turno_do_par.py:525`, `app/core/tests/test_medida_turno_do_par.py:551`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`

## 03/12 13:17 · sessao fd11daaba397 · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 2

1. **Selo sem mordida.** A inteira `pre-opus` com `--dir` tem asserção de `pede`, `espera` e `log`, com `rc 0`. A conversão de `3` e `75` em `1` é exercitada pelos casos e mutantes somente com o recorte `--only appA`. O código aplica a conversão aos dois caminhos. No pouso, o selo usa o certificador real e exige `certifica_rc=0`, `rc 0` e zero chamadas à trava. A recusa do certificador é exercitada em outro arquivo. `bin/tests/test_suite_rota_pista.sh:37,185–198,301–307,309–324,415–416,515–516` · `bin/suite.sh:654–677,683–691` · `bin/tests/test_suite_pouso_na_pista.sh:626–632`
2. **Texto que promete o que o código não faz.** A frase limita corretamente a conversão de `3` e `75` ao recorte e ao `pre-opus` e retira a promessa de `ROTA VM` para a chamada sem `--dir`. Ainda generaliza a recusa por motivo inválido, que só vale para a inteira. Um recorte efetivo com `--motivo pre-opus` pode seguir para a pista. Também generaliza a ida à trava com flag após `--`. O caso usa `--failfast`, e uma flag fora da lista sai com `rc 2` antes da trava. `delta.diff:9–10` · `bin/tests/test_suite_rota_pista.sh:237–246` · `bin/suite.sh:243–259,283–309,431–432,675–691`

**Demais asserções no próprio arquivo**

- Com `--dir`, `--only appA` e o recorte derivado de `--volta` exigem pedido à pista. O recorte com motivo `pouso` exige uma ida à trava e zero chamadas à pista. A inteira de pouso exige `pede`, `espera` e `log` do job esperado. `bin/tests/test_suite_rota_pista.sh:164–176,227–233,309–330`
- `--seco` exige zero chamadas à pista e à trava, com `rc 0`, tanto na inteira `pre-opus` quanto no recorte. `bin/tests/test_suite_rota_pista.sh:243–248`
- Sem `--dir`, com `REGUA_DB=test_raia` e com `-- --failfast`, os casos exigem uma chamada à trava e zero à pista. A inteira com motivo inválido exige `rc 2` e zero chamadas a ambas. `bin/tests/test_suite_rota_pista.sh:237–250`

**Delta.** A reversão em memória da linha 530 reproduziu o prefixo do blob c19 (`60a0122ca`), e a cópia bate com o prefixo c20 (`ca76c36fc`). Só mudou o texto do `echo`. As asserções, os mutantes, a condição de `OK`/`RED` e `exit "$falhou"` ficaram iguais. `delta.diff:2,5–11` · `bin/tests/test_suite_rota_pista.sh:527–531`

Execução funcional do selo e dos mutantes [nao verificado].

## 03/12 13:14 · sessao 6072f7205fbc · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — Achados 2 e 5 corrigidos. Achados 1 e 4 bloqueados pela autorização de leitura da tranca na porta do Resolver. [Relato da volta](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/r.md:1)

| Achado | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1 | [Selo O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:360) | C5 compara as contagens antes e depois do pedido avulso trancado. Ao retirar a guarda, aparecem três escritas, um log e uma nota. [Asserção C5](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:380) | `m1` remove a recusa existente em c2. | 1 |
| 2 | [Dia do turno](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/veredito_celula.py:370) e [evento de fechamento](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/registro_batida.py:165) | C5b confirma que a saída às 05h do dia 21 pertence ao turno do dia 20. Os dois eventos de fechamento usam o dia 20. [Asserções C5b](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:428) | `m2` volta a decidir pela data civil e recusa a saída. | Base 1, mutante 1 |
| 4 | [Reconciliação do intervalo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/views.py:3559) | Restaurar `min(datas)..max(datas)` em memória fez C5 registrar reconciliação no dia trancado. [Asserção C5](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:388) | `m3` remove a reconciliação do intervalo após a cura. | Contraprova 1. Mutante [nao verificado] |
| 5 | [Leitor da API](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/api/views.py:2573) | C7 injeta `validada` na fronteira do modelo e uma ação de admin na tarefa. A API publica os dois valores. [Asserções C7](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:344) | `m4` força `resolvida` pela presença do rótulo. | Base 1, mutante 1 |

O O44 admite `periodo_trancado` na view para painel e reabertura, e `dia_em_competencia_trancada` para o cron. `dias_trancados` tem a exceção de toque do C6. A troca da guarda, a retirada dos recortes de c2 e a reconciliação integral ficam pendentes. O pós-vínculo grava e apaga furos no intervalo que recebe. [Papéis do O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:362) [Juiz do C6](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/juizes.py:1062) [Pós-vínculo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/pos_vinculo.py:79)

**Matriz C1–C7** `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_resolver_passa_na_frente` — 9 testes, rc 0. O44 estrutural — 3 testes, rc 0. O44 integral — [nao verificado], requer as fixtures de banco. [Matriz](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:110) [O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:60) [nao verificado]

Os quatro mutantes estão em [mut.json](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/mut.json:1), também incluído no [r.md](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/r.md:22).

```text
OBRA: RESOLVER-PASSA-NA-FRENTE
Usa o dia do turno no Resolver e o estado da pergunta no histórico do app

LEI-AKITA (origem=ponto/turnos.py:2971 e chamados/models.py:3503,
testemunha=ponto/tests/test_resolver_passa_na_frente.py:395 e :344,
RED=C5b/m2 e C7/m4,
quem-mais-le=ponto/services/espelho.py:470 e api/views.py:2573,
juizes novos=0, padrao=juiz unico)
```

## 03/12 13:09 · sessao fdc9f2a4755e · ESCALA-NAO-DESCREVE · leitura · origem=Code

RESUMO — A correção pontual de folga alcança o dia pela porta existente em qualquer competência, com DIFF antes de gravar. O K6 decide o efeito financeiro. Na 09/2026 guardada, a Pauta DP recebe a diferença e o gravado financeiro fica intacto. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:125,155,156` · `app/ponto/services/fechamento.py:37,1696`

**Leitura da matriz.** “Aberta” significa sem entrega pelo K6, inclusive quando a janela do dia já passou. “RED sim” indica uma divergência identificada por leitura. “RED não” indica uma contraprova ou um resultado que ainda depende de lei. Execução dos testes [nao verificado]. `app/docs/LEIS.md:136,154` · `app/docs/CORTES.md:422,657` · `app/ponto/janelas.py:60`

| Caso | Cadastro | Dia | Origem | Regra diz | Lei | Código hoje — impacto | RED sim/não |
|---|---|---|---|---|---|---|---|
| **1. K6 sem entrega** · ATRAVESSA | Escala prevê trabalho sem a folga errada. Vínculo cobre o dia. Competência anterior aberta. | Passado lavrado como folga, com batidas apuráveis de jornada. | Navegador individual | `alterar_folga` para retirar. Mostra o DIFF, aceita e re-lavra. O dia vale trabalho, o previsto vem dos marcos corrigidos e o realizado vem das batidas preservadas. | Corte da fatia, L-020, L-024, L-124. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71,75,145` | O navegador barra a célula antiga preenchida antes do POST. POST direto, com foto manual e vínculo ativo, devolve `competencia_anterior` na retirada. `app/templates/escala/plano_folgas.html:172,180` · `app/escala/views_plano_folgas.py:132,143` | **Sim** — retirar no fluxo real e conferir o dia relavrado. `app/docs/CORTES.md:657` |
| **2. K9 só holerite** · ATRAVESSA | Mesmo cadastro do caso 1, com holerite publicado do próprio colab e sem TXT vigente. Aberta pelo K6. | Passado lavrado como folga, com jornada batida. | Navegador individual | `alterar_folga` para retirar. Aceita e re-lavra com prévia, com o mesmo resultado do caso 1. Em um lançamento válido, só o holerite também deixa o K6 em “sem entrega”. | Corte da fatia e definição do K6. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:71` | A retirada antiga para antes. Isolando o K9, `alterar_folga` grava a foto antes de a re-lavra barrar a célula. No lançamento individual, `respeitar_k9=True` barra antes da foto. `app/escala/views_plano_folgas.py:140,143` · `app/escala/folgas.py:336,345,396` · `app/folha/export.py:723` · `app/ponto/portas/celula.py:284` | **Sim** — provar a retirada e o lançamento válido com holerite e sem TXT. `app/docs/CORTES.md:422,657` |
| **3. TORNEIRA** · ATRAVESSA | Escala previa trabalho, vínculo cobre o dia, competência anterior aberta. | Passado lavrado como trabalho, sem foto, batidas ou fato prevalente. | Lote | `lancar_folga` pelo ato de lote existente. DIFF antes de gravar, foto e re-lavra no mesmo ato. Vale folga, com zero minuto previsto. A célula registra a reescrita e o dia é rejulgado antes do dinheiro. | Corte da fatia, célula soberana L-020, escritor único L-007, TORNEIRA. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:65,71` · `app/escala/folgas.py:247` | O lote recusa com `competencia` antes da foto. Em datas aceitas, a re-lavra atual pode alcançar até hoje e futuras já geradas. Também pode rejulgar o mês que saiu do defeito de folga indefinida. `app/escala/folgas.py:267,283,293,298,427` · `app/ponto/portas/celula.py:305,467,490` | **Sim** — inverter a expectativa do selo de competência anterior. `app/escala/tests/test_bug136_plano_em_lote_relavra.py:75` · `app/docs/CORTES.md:657` |
| **4. C10, proposta de fase** · ATRAVESSA | 12×36 com âncora deslocada, vínculo do dia, competência anterior aberta e dono lavrado **CADASTRO**. | Passado lavrado, com plantões completos em folgas previstas e plantões previstos sem batida. | C10 | A linha oferece ação para o vínculo do dia. Quando o pedido é retirar uma `FolgaDia` errada, `alterar_folga` aceita com DIFF e re-lavra, mesmo antes do piso da proposta. Quando o ato é aceitar a proposta de fase, usa o aceite existente. A âncora aceita fornece o previsto e as batidas fornecem o realizado. | Corte da fatia, V-FASE-ACAO-DO-PASSADO, célula soberana e L-024. `app/docs/CORTES.md:657` · `app/docs/PROMPTS.md:1658,1669,1686` · `app/docs/LEIS.md:71,75` | Com `aplicavel=False`, C10 exibe “Competencia anterior: so listado”, sem ação. O censo marca `aplicavel` pelo piso. O aceite usa `aplicar_desde` por padrão e chama a correção retroativa do vínculo. `app/escala/services/cadastro_realidade.py:781,790` · `app/ponto/management/commands/censo_fase_12x36.py:235,241` · `app/escala/services/propositor.py:560,597,755,765` | **Sim** — a data antiga deixa de derrubar a ação da linha e a correção pontual alcança o dia. `app/docs/CORTES.md:657` |
| **5a. Entregue fora da guarda** · ATRAVESSA | Mesmo erro do caso 1, com TXT vigente para empresa e competência, fora da `GUARDA_COMPETENCIA`. | Passado lavrado, com mesmas batidas. | Lote | `alterar_folga` para retirar. Aceita e re-lavra após o DIFF do dia. Se a correção mudar o export, segue L-113 com trilha, TXT substituto, conteúdo e hash do anterior preservados e aviso ao DP com os dois valores. Em ato de frota, publica o DIFF de impacto antes. | Corte da fatia, K6 e L-113 com a emenda de 25/11. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:155,156` | Lote antigo devolve `competencia`. Se a data passa pelo filtro, a foto manual pode mudar antes de o K9 barrar a célula. O motor financeiro já admite recálculo fora da guarda quando acionado. `app/escala/folgas.py:427,431,437` · `app/ponto/portas/celula.py:218,284` · `app/ponto/services/fechamento.py:625,640,971` | **Sim** — provar que o pedido chega à re-lavra e que a mudança segue L-113. `app/docs/LEIS.md:155,156` · `app/docs/CORTES.md:657` |
| **5b. Entregue sob guarda** · ATRAVESSA | Mesmo erro, em **09/2026**, para empresa com TXT vigente. | Passado lavrado, com as mesmas batidas. | Lote | `alterar_folga` para retirar. Após o DIFF, a correção vale no dia e a célula é relavrada. Havendo diferença financeira, sai **Pauta DP** com pago e devido. `FechamentoMensal`, `DiaPago` e TXT vigente ficam intactos pelo ato. | Corte da fatia, L-020 e L-092 no alcance preservado pela L-113. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71,125,155,156` | O lote antigo para em `competencia`. A regeneração comum também barra a célula por K9. Quando chamados, o fechamento e o retrato de `DiaPago` barram a escrita financeira guardada. `app/escala/folgas.py:427` · `app/ponto/portas/celula.py:284` · `app/ponto/services/fechamento.py:37,975,1696` · `app/ponto/services/dia_pago.py:481,492` | **Sim** — cobrar dia corrigido, Pauta com os dois valores e gravado intacto no mesmo cenário. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:125,156` |
| **6. Caso-prova col991, 01/11** · ATRAVESSA | Escala `1425`, calendário `151`, `FolgaDia` `2405`. Vínculo, batidas, célula gravada e entrega efetiva [nao verificado]. `app/docs/BACKLOG.md:2742` | 01/11 pertence à competência 11 pela janela do fato. O anexo relata folga trabalhada. Estado lavrado em produção [nao verificado]. `app/ponto/janelas.py:24,36,60` | Navegador individual e lote, com folga de calendário | `alterar_folga` para desmentir **01/11**. DIFF à vista, correção pontual e re-lavra pelo cadastro do dia. O calendário e os outros dias ficam como estavam. Preservar as batidas. No teste, cobrir K6 sem entrega e K6 entregue fora da guarda, conforme casos 1 e 5a. Minutos e rubricas reais [nao verificado]. | Corte da fatia, L-020 e L-113. `app/docs/CORTES.md:508,657` · `app/docs/LEIS.md:71,155,156` | Com vínculo ativo e foto de origem `151`, em 03/12 o navegador barra a célula preenchida. O POST individual direto dá 409 de calendário antes do corte de data. O lote dá `competencia` primeiro. `app/templates/escala/plano_folgas.html:175` · `app/escala/views_plano_folgas.py:114,117,132` · `app/escala/folgas.py:427,432` | **Sim** — reproduzir os dois caminhos com os dados conhecidos e variar o K6 no banco de teste. `app/docs/BACKLOG.md:2742` · `app/docs/CORTES.md:657` |
| **7. Calendário volta a materializar** | Calendário vinculado ainda manda folga na data. O cadastro corrigido prevê trabalho nesse dia. Vínculo vigente, competência aberta. | Passado lavrado, com folga de calendário errada. | Calendário vinculado, correção pontual pelo Plano | `alterar_folga` aceita com DIFF e re-lavra só o dia corrigido. Se a rotina mensal rodar de novo, a folga continua desmentida e as demais datas do calendário conservam seu efeito. | Corte da fatia e GRADE-FOLGA-JUIZ. `app/docs/CORTES.md:508,657` | A alteração direta levanta `ValueError`. Se a linha simplesmente faltar quando a rotina mensal roda, o materializador a recria se o calendário ainda mandar aquela data. `app/escala/folgas.py:157,180,187,193,369` | **Sim** — corrigir e materializar novamente antes de conferir o dia e seus vizinhos. `app/docs/CORTES.md:657` |
| **8. Célula editada por pessoa** | Competência aberta, vínculo cobre o dia. O cadastro de folga diverge da edição humana. | Passado com `origem=editada`, marcando trabalho. | Navegador individual | A re-lavra de cadastro preserva o trabalho decidido pela edição humana. `lancar_folga` pede o resultado oposto. O destino da foto e a resposta do ato dependem da pergunta abaixo. | Célula soberana e edição humana. `app/docs/LEIS.md:71` · `CLAUDE.md:124,131` · `app/docs/PROMPTS.md:1901` | Num dia antigo vazio que passe pelo K9, `lancar_folga` cria a foto. A re-lavra comum só atualiza a célula existente de origem `gerada`. `app/escala/views_plano_folgas.py:135,140,152` · `app/escala/folgas.py:352,354` · `app/ponto/portas/celula.py:297` | **Não** para o ato inteiro, pendente da lei abaixo. A preservação da célula entra como contraprova. `app/docs/LEIS.md:71,136` |
| **9. Futuro já gerado** | Vínculo cobre o dia futuro, competência aberta, escala prevê trabalho. | Futuro com célula gerada de trabalho, sem foto anterior. | Lote | `lancar_folga` aceita após DIFF e atualiza a célula futura existente pela mesma porta no ato. O dia passa a prever folga. | Corte da fatia, L-020 e BUG-CADASTRO-NAO-ALCANCA-O-FUTURO. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71` · `app/docs/BACKLOG.md:3172` | O lote grava e a TORNEIRA chama a regeneração das futuras geradas já existentes, pelo vínculo que responde pelo dia. `app/escala/folgas.py:298,431,437` · `app/ponto/services/cadastro_futuro.py:21,44,51,58` | **Não** para o alcance da célula futura. Cobrar a prévia comum nas propriedades. `app/docs/BACKLOG.md:3172` · `app/docs/CORTES.md:657` |
| **10. Fato humano prevalente** | Competência aberta, vínculo cobre o dia, atestado humano já lançado. | Passado lavrado, sem foto de folga. | Navegador individual | `lancar_folga` recusa com o motivo **atestado já lançado**. A folga e a re-lavra pedidas ficam sem efeito. | A2, precedência de fatos humanos. `app/ponto/precedencia.py:24,46,430,461` | A porta levanta `VetoDePrecedencia` antes da foto. O toggle chama a porta sem capturar essa exceção nesse trecho. `app/escala/folgas.py:352,354` · `app/escala/views_plano_folgas.py:129,156` | **Sim** para receber o motivo pelo Plano. A recusa na porta é contraprova. `app/ponto/precedencia.py:26,29,463` |
| **11. Vínculo encerrado hoje, vigente no dia** | Vínculo com fim declarado posterior ou igual à data do fato. Competência anterior aberta. | Passado lavrado como folga errada. | Navegador individual ou lote | `alterar_folga` aceita com DIFF e re-lavra pelo vínculo do dia. | Corte da fatia e regra de vigência do dia. `app/docs/CORTES.md:508,657` · `app/docs/LEIS.md:72` · `app/escala/alimentacao.py:205,228` | O grid omite o vínculo. O POST individual dá `vinculo`/404, e o lote marca `vinculo` antes de chamar a porta. `app/escala/views_plano_folgas.py:60,114,193` | **Sim** — o vínculo encerrado aparece e aceita o ato para a data que cobre. `app/docs/CORTES.md:657` · `app/escala/alimentacao.py:205` |
| **12. Vínculo sem vigência declarada** | Vínculo inativo sem data de fim. Competência aberta. | Passado, com pedido de alterar uma foto ligada ao vínculo. | Navegador individual | Recusa `alterar_folga` com motivo **vínculo sem vigência declarada**. A célula fica como está e o cadastro vai à ação C6. | PRECEDENCIA-VINCULO-ENCERRADO e E4-REGENERAR-VINCULO-SEM-VIGENCIA. `app/escala/alimentacao.py:189,205` · `app/ponto/portas/celula.py:147,162` | O Plano devolve `vinculo`/404. A regeneração, quando chamada diretamente nesse vínculo, registra a recusa com motivo. `app/escala/views_plano_folgas.py:114` · `app/ponto/portas/celula.py:153,162` | **Sim** para o motivo no Plano, com contraprova de célula intacta. `app/ponto/portas/celula.py:147,162` |

### Propriedades fixas e testes [nao verificado]

| Propriedade | Teste que mede | [nao verificado]
|---|---|
| **Idempotência** | Repetir o lançamento, a retirada e a troca para o mesmo tipo. Comparar o estado após a primeira e a segunda confirmação. Cobrar zero novas regenerações, trilhas de reescrita, Pautas ou versões de TXT para o mesmo efeito. No caso 7, repetir também a materialização. `app/docs/LEIS.md:136,154` · `app/escala/tests/test_bug136_plano_em_lote_relavra.py:84,105` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:244` |
| **Um escritor da célula** | Rodar o selo estrutural de `CelulaDia` e confirmar que ele acusa uma escrita direta fora da porta. Exercitar individual, lote, correção de calendário e entrada pelo C10 e observar que toda mudança de DNA passa pela porta da célula. Num dia passado reescrito, conferir DNA anterior, carimbo, contador e trilha de autor e motivo. `app/docs/LEIS.md:65,71` · `app/escala/tests/test_d3_guarda_da_linha_celula.py:199,215` · `app/ponto/portas/celula.py:297,305` |
| **Previsto independe do realizado** | Fixar escala, vínculo e célula num caso canônico da fatia. Variar somente as batidas de nenhuma para um turno completo. O previsto segue os mesmos marcos e o realizado muda. Em seguida, manter as batidas e corrigir a folga. Conferir o previsto pelos marcos da célula corrigida e o realizado pela apuração das mesmas batidas. `CLAUDE.md:39,42,123,133` · `app/docs/LEIS.md:75` · `app/escala/utils.py:2284,2320` · `app/ponto/turnos.py:774` |
| **Todo leitor lê o mesmo número** | Com a mesma competência e o mesmo dia corrigido, comparar previsto e realizado na ata, na grade, no espelho, no calendário e no PDF. Para folha e TXT, comparar a mesma rubrica e o mesmo período na versão correspondente. Na guardada, comparar separadamente a leitura do devido e a fotografia do pago com os valores da Pauta. `app/docs/LEIS.md:60,85,86,125,154,156` · `app/escala/services/leitor_celula.py:350` · `app/folha/export.py:795` |
| **Exportada intocada no alcance da guarda** | No caso 5b, capturar todas as linhas de `FechamentoMensal` e `DiaPago` do escopo e o identificador, conteúdo e hash do TXT vigente. Aplicar a correção e exigir igualdade desses dados, mudança na célula e Pauta com os dois valores. No caso 5a, exigir preservação do conteúdo e hash do TXT anterior e substituição do vigente quando o export mudar. `app/docs/LEIS.md:125,155,156` · `app/ponto/services/dia_pago.py:481` · `app/folha/models.py:149,174` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:99,185` |
| **DIFF antes de gravar** | Em competência aberta, entregue fora da guarda e guardada, abrir a prévia e conferir o antes e o depois do dia. Comparar foto, célula, batidas e financeiro antes e depois de abrir e cancelar. Após confirmar, o resultado do dia deve corresponder à prévia nas mesmas condições. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:155,156` |
| **As partes somam o total** | Nos casos financeiros com movimento, somar os dias da mesma versão por rubrica e conferir com o mensal correspondente, usando a precisão de cada campo. Na guardada, fazer a conferência de pago e devido com as respectivas fontes. `CLAUDE.md:39,42` · `app/docs/LEIS.md:125,154` · `app/ponto/services/dia_pago.py:473` |

### Perguntas de lei (1)

`lei: DESTINO DA FOTO QUANDO A CÉLULA EDITADA CONTRADIZ O PEDIDO` — No caso 8, o ato inteiro é recusado com motivo ou a foto pode ser corrigida com a edição humana prevalecendo no dia? O **CORTES da fatia** diz que a correção pontual alcança o dia, mas silencia sobre uma edição humana conflitante. A **L-020 / célula soberana** autoriza reescrever passado errado por cadastro, mas não decide se a foto pode ser gravada quando a célula preserva uma decisão humana. O **P13 e o aval da edição humana** identificam o ato que edita a célula. A **L-007 / escritor único** identifica a autoridade de escrita e exige trilha. **K6, L-092 e L-113** decidem entrega e consequência financeira. Nenhuma dessas regras fixa o destino da foto nesse conflito. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:65,71,125,155,156` · `CLAUDE.md:124,131` · `app/docs/PROMPTS.md:1901`

## 03/12 13:04 · sessao a420953bd72f · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

**RESUMO** O corte define `competencia_ja_paga` por empresa, mês e ano como **TXT vigente ou cadastro ativo de pagamento externo**. A cópia ainda usa holerite para o marco `paga`, uma tupla manual para a guarda da 09 e apenas entrega para parte da cobrança e do fio. A troca precisa pousar inteira, com a 09 intacta e a 10/2026 das emp2/3/4 reconhecida como paga e recalculável pela L-113. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:577` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/fechamento.py:37,1667–1670`

## 1. Censo

Usei só a árvore fornecida e o anexo. `git rev-parse HEAD` e `git grep` retornaram `not a git repository`. As linhas abaixo são da cópia no diretório do hash pedido. A correspondência criptográfica ao commit é **[nao verificado]**. [nao verificado]

```sh
git grep -n -w -E 'competencia_ja_paga|competencia_entregue|competencia_fechada_para_celula|competencia_do_dia_entregue|marcos_da_competencia|GUARDA_COMPETENCIA|ExportacaoDominio|PeriodoFechado|FechamentoMensal|Holerite' 01ad290eb24e77a923f05377f0197125be5226fe -- app bin
rg -n -w 'competencia_ja_paga|GUARDA_COMPETENCIA|marcos_da_competencia|empresas_exportadas_no_escopo|periodo_trancado|competencia_fechada' app -g '*.py' -g '!**/tests/**' -g '!**/migrations/**'
rg -n -w 'competencia_entregue|competencia_fechada_para_celula|competencia_do_dia_entregue|so_vigentes|anotar_vigencia|ExportacaoDominio' app -g '*.py' -g '!**/tests/**' -g '!**/migrations/**'
```

Cruzei os resultados com `PYTHONDONTWRITEBYTECODE=1 python3 -B - <<'PY'`, usando `ast.parse` nos `.py` de `app`, `ast.walk` em `Import`, `ImportFrom`, `Name`, `Attribute` e `keyword`, e resolvendo `asname` pelo escopo. Isso capturou, por exemplo, `_FM`, `_exp_no_escopo`, `_periodo_trancado`, `_trancada` e `_ce8b`. `app/ponto/janelas.py:83–87` · `app/folha/porta_export.py:348–350` · `app/ponto/views.py:1157–1158` · `app/chamados/models.py:2195–2197` · `app/chamados/management/commands/auditar_invariantes_chamados.py:894,920,936`

### Sítios indicados no anexo

| Sítio na cópia | Predicado e leitor | Diferença em relação ao corte |
|---|---|---|
| `app/ponto/services/fechamento.py:37,513,640–677,971–1003,1410–1424,1688–1700` | A guarda efetiva combina `(9, 2026)` com K6 por empresa. O recálculo em lote escolhe o caminho de travas pela tupla, reconfere a empresa na escrita, devolve o mensal gravado na leitura protegida e registra os bloqueios. Evento, botão, CLI e `fechamento_lido` passam pela porta. `app/ponto/services/fechamento.py:28–34,1896–1904` | A tupla é a seleção manual que o corte manda retirar. Guarda do gravado tem alcance próprio pela L-113 × DINHEIRO 2. `app/docs/BACKLOG.md:2415` · `app/docs/LEIS.md:156` |
| `app/ponto/management/commands/recalcular_fechamento.py:99–108,117–138` | O DRY imprime linhas da guarda sem K6 em empresa ativa. O apply delega ao serviço e usa a tupla diretamente para imprimir contador e condição de saída. Leitor é o operador do comando. | O relatório pode chamar o mês de guardado pelo calendário, enquanto a porta decide por empresa. `app/ponto/services/fechamento.py:55–72,1688–1700` |
| `app/chamados/services/fio.py:1291–1295,1307–1334,1533–1543,1621,1710` | A linha 1307 abre o contador de reuso. O veto compartilhado dá `None` se algum dia é desconhecido, `True` se algum dia tem K6 e `False` nos demais casos. Reuso, migração de data, cerca de escrita e coletor leem esse resultado. | Pagamento externo sozinho passa pelo ramo de dia conhecido sem entrega. Dia desconhecido continua com resposta própria. `app/chamados/services/vigia_fio.py:833–855` · `app/docs/BACKLOG.md:2415` |
| `app/chamados/models.py:338–357,375–395` e `app/chamados/services/fio.py:809–836,913–958` | `models.py:364` hoje é comentário de SQL. `_vivas_entre` só manda ao C6 a pergunta de competência com K6 `is False`, nos gates do chamado. `fio.py:815` hoje é comentário sobre materialização, cujo POST delega em `:836`. Na costura, o ramo que pode recusar exige destino terminal, K6 `is False` e pergunta viva pelo C6. Reapontamento e reuso leem a costura. `app/chamados/models.py:237,409,3448–3449` · `app/chamados/services/fio.py:1115` | Cadastro externo sozinho continua no lado aberto desses filtros. Fechamento e costura precisam trocar juntos a leitura de pagamento. `app/docs/CORTES.md:577` · `app/docs/RELATO.md:4303` |
| `app/folha/export.py:620,647–658,661–699,702–733` | As coordenadas antigas `620/658` hoje ficam na infraestrutura da trava de entrega. O K6 lê o último TXT válido e oferece o próprio registro. O K9 compõe K6 com holerite de lote publicado do próprio colaborador. Preview, comparação do TXT e guarda de célula consomem essas respostas. `app/folha/views.py:376–390` · `app/folha/export.py:760` · `app/ponto/management/commands/gerar_celulas.py:170–214` | K6 responde entrega. No K9, pagamento externo sozinho fica de fora, e holerite isolado já protege aquela célula por corte próprio. `app/docs/CORTES.md:422–423` · `app/docs/BACKLOG.md:2415` |
| `app/folha/services/vigia_txt.py:207–224,231–259,367` | Q1 enumera a última versão por tripla, trata revogação sem substituta como `INCOMPARAVEL` e usa `txt_vigente_x_gravado` para comparar. O pacote do vigia e o cron leem Q1. `app/folha/export.py:736–783` · `app/config/crons.py:1617–1624` | A comparação exige arquivo. Cadastro externo sozinho não produz hash ou linha de Q1. A fila FURO4 muda a fonte das faltas no TXT guardado. `app/docs/PROMPTS.md:3341` · `app/folha/export.py:844–848` |
| `app/ponto/portas/celula.py:218–221,251–254,272–285,619–625,845–847` | Regenerar, editar e reverter consultam janelas de K9. A regeneração tem abertura motivada via `apesar_da_lavra`. Geração de células, folgas e instrumentos também leem a mesma família. `app/ponto/management/commands/gerar_celulas.py:135–188` · `app/escala/folgas.py:336–351` · `app/escala/services/vigencia_impossivel.py:42` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82` | Falta a metade cadastral. Hoje a enumeração parte de TXT ou holerite, portanto trocar apenas o booleano deixaria de fora as triplas que só têm cadastro. A fonte exibida também vem do K9. `app/ponto/management/commands/gerar_celulas.py:170–188,210–214` |

### Sítios fora da lista

| Sítio | Predicado, leitor e diferença |
|---|---|
| **Marco `paga`** | `marcos_da_competencia` usa holerite de lote publicado por `empresa_folha`, com fallback para a empresa do colaborador. `pre_fechamento` lê os marcos e violações, e `marco_da_competencia` seleciona o rótulo mais adiantado. Pode dar falso com TXT vigente e verdadeiro só com holerite. `app/ponto/services/fechamento.py:1648–1685` · `app/folha/management/commands/pre_fechamento.py:72–74` |
| **Restauração, HE, retrato e instrumentos da guarda** | A restauração barra pela tupla sozinha. A porta de HE a usa para precedência da trava de entrega. `aplicar_09_corte_b`, `celula_veredito_velho` e `diff_reclassificar_partido` a usam para selecionar regime de ensaio. `retratar_exportada`, `diff_calculador` e `_feriado_no_mensal` leem a guarda composta, respectivamente para DiaPago, leitura do gravado e ramo de cálculo do TXT. Todos precisam acompanhar a retirada da tupla, com a distinção entre guarda e pagamento. `app/ponto/services/fechamento.py:1507–1508` · `app/ponto/portas/he.py:151–167` · `app/ponto/management/commands/aplicar_09_corte_b.py:184–192` · `app/ponto/management/commands/celula_veredito_velho.py:60–68` · `app/ponto/management/commands/diff_reclassificar_partido.py:69–80,240–245` · `app/ponto/services/dia_pago.py:481–493` · `app/ponto/management/commands/diff_calculador.py:98` · `app/folha/export.py:392,822,897,1138–1143` |
| **Fechada para batida, F6** | Janela da empresa e `FechamentoMensal.status in ('aprovado', 'exportado')` para aquele colaborador. Alimenta registro e inversão de batida, materialização e foto de folgas. Pode recusar em competência sem TXT e sem marca externa. O corte do BUG-PAR preserva F6 como condição própria. `app/ponto/janelas.py:75–89` · `app/ponto/registro_batida.py:157–159` · `app/ponto/services/flip_batida.py:37–38` · `app/chamados/services/materializacao.py:874–876` · `app/escala/management/commands/lavrar_foto_folgas.py:92–95` · `app/docs/CORTES.md:578` |
| **Tranca viva, K4/K7 e projeção por dia** | `PeriodoFechado.reaberto_em IS NULL` já tem leituras direta, booleana e por janela. Alimenta telas de tranca/reabertura, C20 e fechamento por lastro. Uma competência trancada sem TXT e sem marca pode estar trancada e ter `paga=False`. `app/ponto/services/fechamento.py:1591–1607` · `app/ponto/views.py:1059,1157–1158,1572` · `app/chamados/juizes.py:1088,1136,2243–2261` · `app/chamados/services/competencia_trancada.py:88–95,350` |
| **Última versão, histórico e regeneração do TXT** | `e_vigente`/`so_vigentes` elegem o último registro, inclusive se revogado. Recentes, histórico e Haiku usam essa resposta. No regenerador, a seleção de `velho` usa esse último registro, mas o comparador retorna nenhum `export_id` quando ele foi revogado sem substituta. A guarda de igualdade aborta antes de registrar a nova versão. O aviso de reexportação usa qualquer histórico, por desenho. `app/folha/models.py:120–137,174–200,203–226` · `app/folha/views.py:305–314,472–479,568–572` · `app/folha/haiku_export.py:65–75,136,160` · `app/folha/management/commands/regerar_txt_dominio.py:74–76,111–129` |
| **Cobrança, tarefa e alcance do fio** | `muda_a_folha` exclui da prévia e do envio pelo K6, via `_exp_no_escopo` equivalente e janela do chamado. A tarefa do dia carrega K6 em lote e o usa para suprimir extensões da tarefa do admin. Reconciliador, fábrica, emissão, vigia e backfill E4B leem janela + K6 para alcance, balde ou destino. São consumidores do mesmo fato, com consequências distintas. Onde a pergunta é se ainda há cobrança ou destino interno de ressuscitada, o caso pago fora fica do lado errado. `app/chamados/services/cobranca_folha.py:39–72` · `app/chamados/views_cobrar.py:84–107` · `app/chamados/services/tarefa_do_dia.py:281–296,372–379,608–624,661–664` · `app/chamados/reconciliador.py:878–895` · `app/chamados/services/fabrica_da_celula.py:225–231` · `app/chamados/services/disputa_emissao.py:1955–1973` · `app/chamados/services/vigia_fio.py:821–855` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:195,335,385` · `app/docs/CORTES.md:594` |
| **Políticas que hoje leem K6** | Autorização de HE usa K6 no ramo que devolve `exportada` e gera Pauta DP, com consumidores no POST e na prévia. Passivo validado confere K6 na classificação e sob trava para decidir REGEN/Pauta. Ponta pequena usa K6 para recusar, e o cron de HE só inclui a anterior enquanto sem K6. Esses leitores distinguem aberta de entregue, mas não veem pagamento externo. O efeito de cada troca deve seguir o corte do ato, inclusive o recálculo da 10. `app/ponto/services/autorizacao_he_periodo.py:113–118,286–302` · `app/ponto/views.py:770–784` · `app/templates/ponto/gestao_he_periodo_previa.html:31` · `app/chamados/services/passivo_validado.py:121–134,405–410,479–506` · `app/ponto/services/ponta_pequena.py:58–59` · `app/ponto/portas/he.py:386–398` · `app/ponto/services/he_pendente_lavrado.py:328–344` · `app/docs/PROMPTS.md:2967` |
| **Leitores de entrega efetiva** | K6 alimenta o carimbo do ranking, o aviso com registro, a trilha de recálculo em exportada, os instrumentos BUG-PAR/par-relâmpago e pautas específicas de entregue. `porta_export._exp_no_escopo` usa K6 para o universo de comparação de DiaPago. A pauta pago × devido hoje rotula sem K6 como aberta e toma o mensal gravado como pago. Para a 10 externa, o corte já especificou outro número para a lista ao DP: o DIFF antes/depois do recálculo. `app/folha/services/ranking_he.py:80–90` · `app/folha/views.py:376–390` · `app/ponto/services/fechamento.py:621–632` · `app/chamados/services/materializacao.py:803–842` · `app/ponto/services/par_relampago_na_lista.py:190–202` · `app/folha/porta_export.py:346–352,429–435` · `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:93–96` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–141` · `app/docs/RELATO.md:1008` |
| **Sonda legada e horizonte** | `bin/gate_cobranca.sh` fixa 09/2026 e conta registros brutos de TXT, holerite e FM aprovado/exportado para o placar. `cartorio.sem_adesao_no_horizonte` usa um horizonte de versão para conservar a foto até a 10. São medidas ou limites de alcance, com respostas próprias. `bin/gate_cobranca.sh:29–34,59–70` · `app/ponto/services/cartorio.py:276–313,316–340` |

## 2. Autoridade viva e fonte do juiz

- **Entrega** é K6, `app/folha/export.py:661–699`. A seleção do último registro por `(gerado_em, pk)` mora em `app/folha/models.py:120–137,192–226`. K6 exige que o eleito esteja sem invalidação e devolve o registro quando pedido. A revogação do último sem substituta derruba a entrega, sem ressuscitar o anterior. `app/docs/CORTES.md:422` · `app/folha/tests/test_k6_competencia_entregue.py:65–91`
- **Pagamento pelo corte** deve compor K6 com a marca externa efetiva da mesma tripla. `marcos_da_competencia['paga']` passa a consumir essa resposta. `['exportada']` já consome K6, `['aprovada']` lê FM, e `['trancada']` lê a tranca viva. Os estados de FM são `aberto`, `aprovado` e `exportado`. `app/docs/BACKLOG.md:2415` · `app/ponto/services/fechamento.py:1662–1674` · `app/ponto/models.py:401–413`
- **Célula e dinheiro** têm condições adicionais escritas. O K9 deve incorporar a resposta de pagamento à leitura da célula e conservar a proteção do holerite individual. A guarda monetária tem seleção própria e a L-113 prevalece fora dela. Para a 10 sem TXT, o corte posterior manda recalcular e listar a diferença para o DP. `app/docs/CORTES.md:423` · `app/docs/LEIS.md:155–156` · `app/docs/PROMPTS.md:2967` · `app/docs/RELATO.md:1008`

## 3. Cadastro de pagamento externo

A busca na cópia não encontrou model, campo, migration ou tela para marcar pagamento externo. `ExportacaoDominio`, `FechamentoMensal`, `PeriodoFechado` e `Holerite` guardam fatos diferentes. O admin de folha está vazio e o admin de ponto registra outros modelos. Existência de cadastro externo em produção **[nao verificado]**. `app/folha/models.py:75–118` · `app/ponto/models.py:401–413,923–950` · `app/holerite/models.py:103–139` · `app/folha/admin.py:1–2` · `app/ponto/admin.py:1–48`

Faltam o model em `models/`, com um estado efetivo por empresa/mês/ano, a migration de esquema e a carga inicial das competências anteriores a 09/2026 de todas as empresas. A tela do admin precisa marcar e desfazer pela mesma porta, com usuário, antes, depois e motivo. Já existe infraestrutura de auditoria para esses dados. O registro de 10/2026 das emp2/3/4 é ato pela tela no pouso, com ensaio prévio na sombra usando o cadastro real. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:577` · `app/docs/LEIS.md:64–65` · `app/core/models.py:285–307` · `app/core/auditoria.py:8–22`

## 4. Colisões por arquivo

| Arquivo | Colisão registrada |
|---|---|
| `app/chamados/services/fio.py` | **E4C-F5-82-FALTA** disputa eleição, cartão e POST; a linha da obra manda esperar F5 em voo. O registro da cópia ainda aponta bloqueio de desenho mesmo após a inteira. **FIO-DUP** precede esta obra, com sobreposição confirmada em `app/chamados/models.py` no gate e na lista de perguntas de origem/destino. Hunk direto de FIO-DUP em `fio.py` **[nao verificado]**. A ordem incorporada pela 0950 é FIO-DUP → PERGUNTA-DUPLICATA-1110 → esta obra, depois da E4C-F5-82. `app/docs/BACKLOG.md:1963–1964,2155,2189,2415` · `app/docs/RELATO.md:18,36,82,189,194` |
| `app/folha/fora_da_folha.py` | Ordem registrada **OS6 → RAIOX C4 recomposta → DESLIGADOS c5**. O ponto comum é `dias_que_seguram`, que expõe retidos, dias e o contador `desligados_retidos`. O último desenho preserva a chave e restringe a contagem ao universo com dias. A RAIOX da cópia ainda deriva a matriz por `furos_por_dia` e recorte de demissão. `app/docs/BACKLOG.md:1964` · `app/docs/RELATO.md:25,71,201,209` · `app/folha/fora_da_folha.py:124–183` · `app/folha/views.py:613–643` |
| `app/ponto/services/veredito_celula.py` e `app/ponto/janelas.py` | **RESOLVER-PASSA-NA-FRENTE** cruza a porta do ato, a escrita de ausência, a tranca e a data. O delta registrado em `veredito_celula.py` usa o recorte da tranca e a data civil da porta. `janelas.py` é a dependência de competência e F6. Hunk direto de RESOLVER em `janelas.py` **[nao verificado]**. O aviso de ausência em entregue consulta K6 pelo corte do FURO4. `app/ponto/services/veredito_celula.py:216–232,336–364` · `app/ponto/janelas.py:60–89` · `app/docs/RELATO.md:117,120` · `app/docs/BACKLOG.md:2109` · `app/docs/PROMPTS.md:3341` |

## 5. Casos RED pela regra

São cenários de teste especificados para a obra. Execução dos REDs do juiz novo **[nao verificado]**. [nao verificado]

| Cadastro e competência | O leitor deve responder |
|---|---|
| **Emp2, 09/2026**, TXT vigente, sem marca externa e sem holerite | `competencia_ja_paga=True`, `marcos['paga']=True`, K6 retorna o TXT. Com a seleção da guarda da 09 efetiva, a leitura do recálculo fornece o gravado. `app/docs/BACKLOG.md:2415` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:659–672` |
| **Emp2, 10/2026**, marca externa ativa, sem TXT | `paga=True`, `entregue=False`. A ressuscitada vai à lista textual do DP. O recálculo da 10 segue pela L-113. Desfeita a marca, com trilha e ainda sem TXT, `paga=False`. Repita para emp3/4 e use outra empresa sem marca como controle de isolamento. `app/docs/CORTES.md:577,594` · `app/docs/PROMPTS.md:2967` |
| **Emp2, 11/2026**, sem TXT e sem marca | `paga=False` e `entregue=False`. A ressuscitada fica com o admin. Em controles separados, FM aprovado aciona F6, e holerite individual publicado aciona K9, com `paga=False` nos dois. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:423,594` · `app/ponto/janelas.py:75–89` |
| **Emp2, 09/2026**, última exportação revogada, sem substituta e sem marca | `paga=False`, K6 sem registro, Q1 `INCOMPARAVEL`. Ao registrar um novo TXT válido, K6 retorna o novo, `paga=True` e a versão anterior permanece no acervo. Com marca externa ativa, `paga=True` mesmo no intervalo sem TXT. Exercitar também o regenerador, cuja guarda atual de IDs barra o caso revogado antes do registro. `app/folha/tests/test_k6_competencia_entregue.py:72–91` · `app/folha/services/vigia_txt.py:215–224` · `app/folha/management/commands/regerar_txt_dominio.py:74–76,111–129` · `app/docs/BACKLOG.md:2415` |
| **Qualquer empresa, 08/2026**, carga inicial ativa e sem TXT | `paga=True` pelo cadastro. Controle de borda em 09/2026, outra tripla sem cadastro e sem TXT, `paga=False`. `app/docs/BACKLOG.md:2415` · `app/docs/PROMPTS.md:2416` |
| **09/2026 guardada**, ausência criada ou aprovada depois da entrega | A montagem lê a falta congelada e o ato gera aviso ao DP com os dois números. A cópia hoje monta o bloco de faltas pelas datas vigentes da janela. `app/docs/PROMPTS.md:3341` · `app/folha/export.py:169–185,844–848` · `app/ponto/services/ausencia.py:262,1057,1112–1125` |

## 6. Fatias e impacto

1. **Preparar cadastro, juiz e REDs no mesmo conjunto de entrega.** Cobrir a carga histórica, o ato reversível da 10, as duas origens do `True` e o lote de leitores por empresa/competência. A classificação paga alimenta os marcos. Entrega, aprovação, tranca e proteção individual continuam disponíveis para os leitores desses fatos. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:422–423,577` · `app/ponto/services/fechamento.py:1662–1685`
2. **Trocar a espinha inteira antes do pouso.** Migrar juntos o veto/reuso do fio, o gate de `models.py`, a costura, a tarefa, a cobrança e os leitores de célula que precisam perceber o cadastro. Medir por tripla, chamado com destino e colaborador afetado, incluindo janelas cujo único fato é a marca externa. Em 10/2026 emp2/3/4, usar **1.134 chamados vivos** e **620 colaboradores** como referências do anexo e registrar a diferença observada na sombra. Quantidades atuais por leitor, por emp

[truncado em 20000 de 21797 caracteres]

_9929 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
