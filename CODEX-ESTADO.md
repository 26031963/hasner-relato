# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 04:38** · publicado em **19/12/2026 04:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 04:38 · sessao 4980c40b9d9b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 7 | proximo: Code certificar os REDs, mutantes e inteira | onde: app/ponto/juiz_batida.py:285

## D1 a D3 — Valoração da pausa

O juiz existente passa a distinguir `ABAIXO_PISO` de `UMA_PONTA`. A reserva do dia curto incide sobre o déficit antes da valoração histórica da ponta única. `app/ponto/juiz_batida.py:285-324`.

| Caso | Trabalhado (min) | Desconto (min) | Indenização (min) |
|---|---:|---:|---:|
| D1 — 07h–19h, pausa batida de 2 min | 720 | 0 | 60 |
| D2 — 07h–11h, uma ponta | 240 | 0 | 0 |
| D3 — B5, 07h–12h55, uma ponta | 355 | 0 | 0 |
| D3 — 07h–19h, uma ponta | 720 | 0 | 60 |

- **D1.** Os 2 minutos ficam abaixo do piso de reconhecimento de 15 minutos. Gozo zero, déficit de 60. Acrescentei a cobrança explícita do desconto zero ao RED existente. `app/ponto/turnos.py:482`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217-223`.
- **D2.** Base de 240 minutos com déficit potencial de 60 publica `DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA`. Reforcei o teste com o estado `UMA_PONTA` e os minutos conservados. `app/ponto/juiz_batida.py:311-312`, `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:258-261`.
- **D3.** Os contratos B5 são compatíveis com D1 e D2 pela leitura da regra. A jornada de 355 minutos conserva indenização zero e a de 720 conserva os 60 minutos históricos. `app/ponto/juiz_batida.py:313-318`, `app/ponto/tests/test_intervalo_reducao_f9.py:96`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:210`. Execução [nao verificado].

## D4 — Os cinco casos corrigidos

| Caso | Conta pela regra | Esperado | Onde |
|---|---|---|---|
| 37 — API | 721 − 60 = 661 min | 11,0 h online, fotografia 12,0 h | `app/api/tests/test_espelho_app_fonte_e_geometria.py:92-125` |
| 38 — G03 | Assumido: 420 − 60 = 360 min noturnos. Folga: 420 min noturnos | 6,857142… h e 8,00 h legais | `app/ponto/tests/test_o10b_editar_dia_troca.py:171-198` |
| 39 — Régua por fatia | A: 540 − 60 = 480 min noturnos. B: 420 min noturnos, pausa no diurno | 9,14 + 8,00 = 17,14 h | `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-100` |
| 40 — PDF | Mesmos 480 + 420 min noturnos de relógio | 17,14 h legais | `app/ponto/tests/test_regua_por_fatia_na_janela.py:212-224` |
| 42 — O317 | Prorrogação ligada: 480 min noturnos. Desligada: 420 min | 9,14 h e depois 8,00 h | `app/chamados/tests/test_o317_b1_lavra_unica.py:627-709` |

A duração de 60 minutos e a flag `False` estão explícitas nos cadastros corrigidos. A régua CLT está explícita no G03, que ganhou também o controle do plantão normal de 05/11 com os mesmos marcos. `app/api/tests/test_espelho_app_fonte_e_geometria.py:59`, `app/ponto/tests/test_o10b_editar_dia_troca.py:76-82,191-198`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:129-133`, `app/chamados/tests/test_o317_b1_lavra_unica.py:629`.

Ajustei ainda a alimentação do controle **isolado** das duas réguas, pois o juiz exige o vínculo e as células da fatia para decidir a pausa. A chamada continua pelo motor real e conserva sua asserção. `app/ponto/juiz_batida.py:879-882`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:170-191`.

A rejeição dos 16,00 h, as tolerâncias originais e as cobranças da lavra única foram preservadas. `app/ponto/tests/test_regua_por_fatia_na_janela.py:203-224`, `app/chamados/tests/test_o317_b1_lavra_unica.py:698-712`.

## RED-CERTO — Mutantes sobre a entrega

Os três patches abaixo foram gerados sobre o arquivo entregue e conferidos sintaticamente em memória. Aplicação e morte dos mutantes [nao verificado].

### 1. ABAIXO_PISO volta à conservação histórica

Deve morrer `test_red_10_duas_marcas_abaixo_do_piso`, pelo retorno aos 718 minutos trabalhados e 58 indenizados informados no brief. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -293,5 +293,5 @@
     deficit = 0.0
     legado = contexto.get('valoracao_main')
-    if pausa['estado'] == 'UMA_PONTA':
+    if pausa['estado'] in ('UMA_PONTA', 'ABAIXO_PISO'):
         # Uma pausa sem par não permite recompor o déficit de várias pausas.
         if quantidade != 1 or (legado is not None and legado['intervalos']):
@@ -301,5 +301,5 @@
         pausa['devido'] = devido_total
         deficit = max(0.0, devido_total - desconto_base)
-    elif pausa['estado'] in ('BATIDA', 'ABAIXO_PISO'):
+    elif pausa['estado'] == 'BATIDA':
         # L-031: duas marcas abaixo do piso comprovam supressão integral do gozo.
         if contexto['familia'] == '12x36' and bruto <= 360 and desconto > 0:
@@ -311,5 +311,5 @@
     if deficit > 0 and base <= 240:
         return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
-    if pausa['estado'] == 'UMA_PONTA':
+    if pausa['estado'] in ('UMA_PONTA', 'ABAIXO_PISO'):
         # B5: a indenização da pausa sem par conserva a valoração histórica.
         if legado is not None:
```

### 2. UMA_PONTA cria déficit indevido

Deve morrer `test_B5_uma_ponta_curta_preserva_valor_historico`, pela criação de 60 minutos de indenização no dia de 355 minutos. `app/ponto/tests/test_intervalo_reducao_f9.py:96`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -311,10 +311,4 @@
     if deficit > 0 and base <= 240:
         return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
-    if pausa['estado'] == 'UMA_PONTA':
-        # B5: a indenização da pausa sem par conserva a valoração histórica.
-        if legado is not None:
-            deficit = _valoracao_intervalo_main(contexto)['deficit']
-        else:
-            deficit = devido_total if base > 360 and devido_total > TOLERANCIA_INTRA_MIN else 0.0
     noturno = minutos_noturnos_dos_intervalos(
         e, s, recorte, prorrogacao=contexto['prorrogacao_pos5h'])
```

### 3. Dia curto perde a classe reservada

Deve morrer `test_conservacao_sem_pausa_dia_curto_e_ajuste_nao_comprovado`, pela publicação de `DETERMINADO` no lugar da classe exigida. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:229,256`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -309,6 +309,4 @@
         pausa['devido'] = devido_total if quantidade == 1 else pausa['nominal']
         deficit = max(0.0, pausa['devido'] - desconto_base)
-    if deficit > 0 and base <= 240:
-        return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
     if pausa['estado'] == 'UMA_PONTA':
         # B5: a indenização da pausa sem par conserva a valoração histórica.
```

## D5 — Conferências

- Parse AST concluído nos sete arquivos entregues.
- Censo AST antes e depois com composição idêntica de **82 funções**, oito pareadores e 53 derivações de dia. A condição para registrar alteração da composição no `r.md` ficou ausente. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:134-136`.

**LEI-AKITA** — origem `app/ponto/juiz_batida.py:285`. Testemunha da decisão da pausa consumida pelo motor e pelo calculador. Juízes novos = 0. `app/ponto/motor_calculo_v2.py:2120`, `app/ponto/calculador/regras.py:866`.

REDs, controles, mutantes executados, mypy, inteira, DIFF sombra e opus final **[nao verificado]**. A certificação cabe ao Code e ao verificador.

## 19/12 04:37 · sessao 74d619c3a4f6 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado | proximo: medir os reenvios antes do pouso | onde: app/api/views.py:1992-1993.

## 1. As duas portas

**FILA 11 confirmada por leitura.**

| Porta | Main | Versão nova (x_2) |
|---|---|---|
| Aplicativo | Cria outra justificativa pendente, ignora a recusa do vínculo e retorna sucesso. `app/api/views.py:1972-1993` | Desfaz a gravação quando o vínculo falha. O 400 é informado pelo x_1, que cita `app/ponto/services/justificativa.py:172-178`. |
| Web | Desfaz a gravação e informa que não conseguiu vincular. `app/ponto/views.py:1714-1735` | A mesma recusa passa pelo serviço compartilhado, conforme x_1, `app/ponto/views.py:1639-1648`. |

A causa é a regra **PRIMEIRO VALE**. O escritor do vínculo recusa qualquer substituição de justificativa já apontada, inclusive quando rejeitada. `app/chamados/services/vinculos.py:81-90`.

O teste existente confirma que a rejeição pelo DP conserva o chamado vivo. `app/ponto/tests/test_justificativa_encerra_origem.py:131-139`.

Há outros caminhos de contato:

- Aplicativo permite enviar mensagem no chamado pelo POST de `chamados/v2/`. `app/api/views.py:955-985`.
- Web permite declarar horário ou motivo de não trabalho nas cobranças de furo e enviar mensagens nos demais chamados. `app/chamados/views.py:1079-1143`.
- Ambas as portas permitem responder perguntas de disputa que continuem vivas. `app/api/views.py:2616-2638`, `app/chamados/views.py:1278-1320`.

Portanto, perde-se o caminho de reenvio formal da justificativa pelo aplicativo. A disponibilidade efetiva desses outros caminhos para cada colaborador rejeitado permanece [nao verificado].

A cópia fornecida não contém metadados Git para conferir o hash, nem as views novas completas. A tradução HTTP da recusa nova foi informada pelo x_1. [nao verificado]

## 2. Lei e contrato escrito

- `app/docs/PROMPTS.md:2105` determina serviço único, vínculo pelo dia do fato e abertura de envelope quando não houver cobrança.
- `app/docs/PROMPTS.md:1616`, combinado com `app/ponto/services/justificativa.py:37-55`, registra a obra que atribui à **aprovação** o efeito de encerrar o chamado.
- `app/docs/LEIS.md:153` (L-130) disciplina a resposta e a reabertura de **PerguntaDisputa**.
- `app/docs/LEIS.md:143` (L-120) exige ausência de travas sem saída decorrentes de defeito do sistema.

Não encontrei nos três documentos decisão explícita sobre o direito de reenviar uma justificativa rejeitada. O contrato D5/R4 mencionado pelo x_1 não está disponível para conferência. [nao verificado]

## 3. Sonda somente leitura

A unidade é a rejeição datada desde 01/10/2026. O mesmo dia de trabalho significa igualdade de `data_turno`, independentemente da data civil do reenvio. `app/ponto/models.py:149,169`.

Campos e autoridades utilizados:

| Campo ou regra | Fonte |
|---|---|
| Justificativa: colaborador, entrada, dia, saída | `app/ponto/models.py:141-157` |
| Status, autor e instante da decisão | `app/ponto/models.py:164-170` |
| Chamado de origem e criação | `app/ponto/models.py:178-185` |
| Chamado: colaborador, módulo, célula, estado e ponteiro | `app/chamados/models.py:52-87` |
| Módulos de cobrança e estados vivos | `app/chamados/catalogo/modulos.py:83`, `app/chamados/catalogo/motor.py:24` |
| Dia canônico | `app/chamados/juizes.py:90-141` |
| Trilha histórica de estado | `app/core/models.py:296-307`, `app/chamados/models.py:330-333,1319-1322` |

A sonda imprime totais, contagens mensais e IDs internos. Reconstrói o estado histórico pela trilha e apresenta os casos indeterminados. Execução prevista por `bin/sonda_leitura.sh <arquivo.py>`, conforme `bin/sonda_leitura.sh:3-5,239-240`.

```python
import logging
from collections import defaultdict
from datetime import datetime

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.modulos import COBRANCAS_DO_TURNO
from chamados.catalogo.motor import VIVOS
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from core.models import LogAuditoria
from ponto.models import Justificativa

inicio = timezone.make_aware(datetime(2026, 10, 1))
agora = timezone.now()

medidas = defaultdict(lambda: defaultdict(set))
reenvios_por_mes = defaultdict(set)

def registrar(mes, campo, identificador):
    medidas["TOTAL"][campo].add(identificador)
    medidas[mes][campo].add(identificador)

def mes_de(instante):
    return timezone.localtime(instante).strftime("%Y-%m")

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    rejeitadas = list(
        Justificativa.objects.filter(
            status="rejeitada",
            aprovada_em__gte=inicio,
            aprovada_em__lte=agora,
        ).values_list(
            "pk", "colaborador_id", "data_turno",
            "aprovada_em", "aprovada_por_id",
        )
    )

    chaves = {(r[1], r[2]) for r in rejeitadas}
    colabs = {r[1] for r in rejeitadas}
    dias = {r[2] for r in rejeitadas}

    cobrancas = ChamadoColaborador.objects.filter(
        colaborador_id__in=colabs,
        modulo_origem__in=COBRANCAS_DO_TURNO,
    ).select_related("celula")

    por_dia = defaultdict(list)

    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        for ch in cobrancas.iterator(chunk_size=500):
            chave = (ch.colaborador_id, dia_do_fato(ch))
            if chave in chaves:
                por_dia[chave].append(ch)
    finally:
        logging.disable(nivel_log)

    ids_ch = {ch.pk for cs in por_dia.values() for ch in cs}
    trilhas = defaultdict(list)

    for cid, instante, antes, depois in (
        LogAuditoria.objects.filter(
            modelo="ChamadoColaborador",
            objeto_id__in=ids_ch,
            acao__in=("estado_chamado", "nascimento_chamado"),
        ).order_by("criado_em", "pk").values_list(
            "objeto_id", "criado_em",
            "valor_antes__status_local",
            "valor_depois__status_local",
        ).iterator(chunk_size=2000)
    ):
        trilhas[cid].append((instante, antes, depois))

    estados = set(dict(ChamadoColaborador.STATUS_CHOICES))

    def viva_em(ch, instante):
        if ch.criado_em > instante:
            return False

        anterior = None
        posterior = ch.status_local

        for em, antes, depois in trilhas[ch.pk]:
            if em <= instante:
                anterior = depois
            else:
                posterior = antes
                break

        if anterior is None:
            if trilhas[ch.pk] and posterior in estados:
                return posterior in VIVOS
            return None

        if anterior not in estados or anterior != posterior:
            return None

        return anterior in VIVOS

    posteriores = defaultdict(list)

    for linha in Justificativa.objects.filter(
        colaborador_id__in=colabs,
        data_turno__in=dias,
        criado_em__gt=inicio,
        criado_em__lte=agora,
    ).values_list(
        "pk", "colaborador_id", "data_turno", "criado_em",
        "chamado_origem_id", "batida_entrada_id",
        "saida_informada",
    ).iterator(chunk_size=1000):
        posteriores[(linha[1], linha[2])].append(linha)

    for jid, colab, dia, rejeicao, autor in rejeitadas:
        mes = mes_de(rejeicao)
        registrar(mes, "rejeitadas_datadas", jid)

        if autor is None:
            registrar(mes, "rejeitadas_sem_autor", jid)

        cs = por_dia[(colab, dia)]
        estados_rejeicao = {ch.pk: viva_em(ch, rejeicao) for ch in cs}

        if any(v is True for v in estados_rejeicao.values()):
            registrar(mes, "rejeitadas_com_viva_pela_trilha", jid)
        elif not cs or any(v is None for v in estados_rejeicao.values()):
            registrar(mes, "rejeitadas_estado_indeterminado", jid)
        else:
            registrar(mes, "rejeitadas_sem_viva_pela_trilha", jid)

        if any(ch.status_local in VIVOS for ch in cs):
            registrar(mes, "rejeitadas_com_viva_hoje", jid)

        por_id = {ch.pk: ch for ch in cs}

        for novo, _, _, criado, origem, entrada, saida in (
            posteriores[(colab, dia)]
        ):
            if novo == jid or criado <= rejeicao:
                continue

            registrar(mes, "colabs_com_nova_justificativa", colab)

            ch = por_id.get(origem)
            if ch is None:
                continue

            if ch.justificativa_relacionada_id != jid:
                continue

            if entrada is not None or saida is not None:
                continue

            registrar(mes, "colabs_compativeis_app", colab)
            registrar(mes, "pares_compativeis_app",
                      (jid, novo, ch.pk))

            if (
                estados_rejeicao[ch.pk] is True
                and viva_em(ch, criado) is True
            ):
                registrar(mes, "colabs_compativeis_app_viva", colab)
                registrar(mes, "pares_compativeis_app_viva",
                          (jid, novo, ch.pk))

            reenvios_por_mes[mes_de(criado)].add(colab)

campos = (
    "rejeitadas_datadas",
    "rejeitadas_sem_autor",
    "rejeitadas_com_viva_pela_trilha",
    "rejeitadas_estado_indeterminado",
    "rejeitadas_sem_viva_pela_trilha",
    "rejeitadas_com_viva_hoje",
    "colabs_com_nova_justificativa",
    "colabs_compativeis_app",
    "pares_compativeis_app",
    "colabs_compativeis_app_viva",
    "pares_compativeis_app_viva",
)

medidas["TOTAL"]

for periodo, grupos in sorted(medidas.items()):
    print(periodo)
    for campo in campos:
        ids = sorted(grupos[campo])
        print(campo, len(ids), ids)

for mes, ids in sorted(reenvios_por_mes.items()):
    print("mes_do_reenvio", mes, len(ids), sorted(ids))
```

**Limites da medida:**

- O modelo não grava a porta de envio. Outra justificativa posterior, sem entrada e saída informadas, vinculada à cobrança que conserva o ponteiro rejeitado é compatível com o comportamento da API. Sua origem efetiva permanece [nao verificado]. `app/ponto/models.py:141-185`, `app/api/views.py:1982-1993`.
- Reenvios que apenas atualizaram uma pendente existente não são individualizáveis pelo registro atual. `app/api/views.py:1975-1980`.
- Rejeições automáticas não necessariamente gravam instante de decisão. `app/ponto/services/justificativa.py:329-340`.
- A trilha de estado é best effort e teve um defeito de ordenação identificado antes da correção de 26/10. `app/core/observ.py:94-110`, `app/chamados/models.py:313-333`. A situação histórica exata de todos os chamados permanece [nao verificado].
- A sonda não foi executada em produção. Frequência e quantidade real de colaboradores [nao verificado].

## 4. Recomendação

**Manter o 400**, com a mensagem “O DP já rejeitou a justificativa desta cobrança. Para complementar, envie uma mensagem no atendimento desse dia.” Menor diff: especializar a mensagem quando o ponteiro estiver rejeitado, preservando a recusa genérica nos demais casos. `app/ponto/services/justificativa.py:172-178` (x_2), `app/chamados/services/vinculos.py:81-90`.

## 19/12 04:30 · sessao 61ab63526d11 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: verificação pelo Code e opus | onde: app/core/tests/test_medida_turno_do_par.py:518

**D1 — Registro corrigido**

Os quatro nomes de `x_1` foram acrescentados em ordem, com o comentário da causa. Todos integram o juiz do turno.

- `_compor_fechos_adiados` — exige concordância dos dois donos. `app/ponto/turnos.py:1942`
- `_compor_fechos_adiados.assinatura` — identifica as peças do fecho. `app/ponto/turnos.py:1947`
- `_materializar_fecho_com_aviso` — efetiva o fecho autorizado. `app/ponto/turnos.py:1178`
- `_pks_do_turno` — identifica as batidas para verificar exclusividade. `app/ponto/turnos.py:1958`

**D2/D3 — Censo AST após a edição**

| Registro | Registrado | Medido | Local |
|---|---:|---:|---|
| Pareadores | 9 | 9 | test_medida_turno_do_par.py:131 |
| Derivações de dia | 54 | 54 | test_medida_turno_do_par.py:131 |
| A1 | 6 | 6 | test_medida_turno_do_par.py:132 |
| B1 | 51 | 51 | test_medida_turno_do_par.py:132 |
| Composição | 60 | 60 | test_medida_turno_do_par.py:133 |
| Identidades de REGISTRO | 63 | 63 | test_medida_turno_do_par.py:198 |
| Contagens por ocorrência | 117 | 117 | test_medida_turno_do_par.py:263 |
| CLASSIFICAR | 135 | 135 | test_medida_turno_do_par.py:327 |

Igualdade integral dos registros, inclusive identidades e contagens individuais. O diff contém somente quatro entradas e um comentário. `app/core/tests/test_medida_turno_do_par.py:157`

**RED-CERTO**

- Antes da edição, 3 verdes e 1 RED por ausência dos quatro nomes.
- Depois da edição, 4 verdes.
- Mutante equivalente ao estado anterior — retirar as quatro entradas acrescentadas de `COMPOSICAO_REGISTRADA`. O RED reproduzido foi `composicao mudou: registrar no MESMO commit`. `app/core/tests/test_medida_turno_do_par.py:515`

Execução em memória, sem Django e com bytecode desabilitado. `app/core/tests/test_medida_turno_do_par.py:44`

Suite completa de 131 testes e certificação pelo Code e opus: [nao verificado]. [nao verificado]

## 19/12 04:28 · sessao c5463220c830 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 5 | proximo: corrigir os cinco casos pela regra, certificar os REDs e medir na sombra | onde: app/docs/LEIS.md:82

# INTERVALO-PRE-ASSINALADO-CONTRATO

**DECIDIDO PELA LEI:** as cinco asserções precisam de correção nos casos de teste. A duração de 60 minutos integra o cadastro vigente. No G03, a célula do dia assumido declara pausa, enquanto a célula de folga carece desse marco. A distinção tem fundamento em decisões anteriores à obra. `app/docs/LEIS.md:71,82,138`, `app/docs/BACKLOG.md:1270,1669`.

A execução dos testes, a incidência atual em produção e a identidade Git do hash informado permanecem [nao verificado]. A cópia disponibilizada não oferece metadados Git. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 1. As cinco asserções pela regra

Para a conversão noturna, uma hora legal corresponde a 52,5 minutos de relógio, salvo afastamento pela CCT cadastrada. A distribuição da pausa por duração segue a resposta do Ronald na pergunta 2, com prioridade para a base e o trecho diurno. `app/docs/LEIS.md:85-86`; anexo `x_2_respostas_ronald.txt:3`.

### 37 — API, fonte dos totais

`app/api/tests/test_espelho_app_fonte_e_geometria.py:120`

**Cadastro e batidas**

- Ciclo 12x36, entrada prevista 19h, saída prevista 07h, `minutos_jornada=660`. `app/api/tests/test_espelho_app_fonte_e_geometria.py:56-65`.
- Modo derivado `duracao`, duração 60, flag `False`, sem marcos internos de pausa. `app/escala/models.py:51-56,105-109,241-251,928-932`.
- Entrada em 01/09 às 19h00 e saída em 02/09 às 07h01. A fotografia do fechamento declara 11 horas. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96-99`.

**Conta**

| Parcela | Minutos |
|---|---:|
| 19h–00h | 300 |
| 00h–07h01 | 421 |
| Presença bruta | 721 |
| Pausa cadastrada | −60 |
| Trabalhado líquido | **661** |
| Intrajornada indenizada | **0** |

A L-032 determina a dedução do cadastro. O minuto posterior ao marco integra o trabalhado pela emenda da L-097. O corte do turno curto permite o desconto nessa jornada. `app/docs/LEIS.md:82,117`, `app/docs/CORTES.md:719`.

661 ÷ 60 = 11,016666… horas. Na precisão de uma casa decimal do leitor, o resultado é **11,0 horas**. `app/api/views.py:1411`.

**Veredito:** a fixture perdeu a capacidade de distinguir a fotografia da apuração online. A asserção de diferença ficou errada porque os dois valores passaram a coincidir. A lei exige a leitura online da célula. `app/api/tests/test_espelho_app_fonte_e_geometria.py:103-124`, `app/docs/CORTES.md:361,699`.

**Correção do caso:** declarar `intervalo_duracao_min=60` e `intervalo_indenizavel=False` explicitamente. Gravar fotografia de 12,0 horas e exigir:

- Rótulo `folha`.
- Autoridade online igual a 11,0 na precisão do leitor.
- Autoridade diferente da fotografia de 12,0.
- Payload igual à autoridade.

Isso conserva o teste contra a leitura da fotografia e a igualdade exata na precisão publicada. `app/api/tests/test_espelho_app_fonte_e_geometria.py:100-124`, `app/api/views.py:1411`.

### 38 — G03, troca de plantão

`app/ponto/tests/test_o10b_editar_dia_troca.py:187`

**Cadastro e batidas**

- Mesmo tipo 12x36 para substituto e controle, 19h–07h, pausa fixa 23h–00h, duração escalar padrão 60, flag `False`, jornada cadastrada de 660 minutos. `app/ponto/tests/test_o10b_editar_dia_troca.py:79-89`, `app/escala/models.py:105-109`.
- Ambos batem entrada em 03/11 às 19h00 e saída em 04/11 às 07h00. `app/ponto/tests/test_o10b_editar_dia_troca.py:172-173`.
- O substituto assume o plantão por ato de troca. O controle permanece em folga trabalhada. `app/ponto/tests/test_o10b_editar_dia_troca.py:175-185`.

Considerando a régua noturna estrita de 22h–05h com hora reduzida:

| Trecho | Dia assumido | Folga trabalhada |
|---|---:|---:|
| 19h–22h | 180 | 180 |
| 22h–23h | 60 | 60 |
| 23h–00h | 0 | 60 |
| 00h–05h | 300 | 300 |
| 05h–07h | 120 | 120 |
| Trabalhado, minutos | **660** | **720** |
| Noturno de relógio, minutos | **360** | **420** |
| Noturno legal, horas | **6,857142857…** | **8,0** |

A diferença vem da pausa declarada no dia assumido e da ausência de marco de pausa na célula de folga. `app/docs/LEIS.md:71,82,85`, `app/escala/models.py:1282-1305,1349-1355`.

**Há também uma omissão na fixture:** a empresa nasce com regime trabalhista vazio. Para certificar literalmente os dois valores acima, o caso deve declarar CLT, conforme exige a L-035 para afastar a prorrogação no 12x36. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-76`, `app/colaboradores/models.py:150-157`, `app/docs/LEIS.md:85`.

**Veredito:** a igualdade antiga está errada. O fundamento e o destino preciso do caso estão na seção 3 deste relatório.

### 39 — Régua por fatia

`app/ponto/tests/test_regua_por_fatia_na_janela.py:198`

**Cadastro**

A empresa declara CLT. A primeira escala é 6x1 e a segunda 12x36, ambas com geometria 22h–07h, `tipo_base='12x36'`, modo duração derivado, duração 60, ausência de marcos internos e flag `False`. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-132`, `app/escala/models.py:105-109,241-251`.

**Batidas**

- Fatia A: E23/09 22h00, S24/09 07h00.
- Fatia B: E10/10 22h00, S11/10 07h00.

`app/ponto/tests/test_regua_por_fatia_na_janela.py:140-152`.

**Conta pela regra**

| Parcela, minutos | A — 6x1 | B — 12x36 CLT |
|---|---:|---:|
| 22h–05h | 420 | 420 |
| 05h–07h | 120 | 120 |
| Presença | 540 | 540 |
| Noturno antes da pausa | 540 | 420 |
| Diurno antes da pausa | 0 | 120 |
| Pausa retirada do diurno | 0 | 60 |
| Pausa retirada do noturno | 60 | 0 |
| Trabalhado líquido | **480** | **480** |
| Noturno líquido de relógio | **480** | **420** |
| Intrajornada indenizada | **0** | **0** |
| Noturno legal, horas | **9,142857…** | **8,0** |

Fundamento: L-032, L-035, CLT art. 73, §§ 1º e 5º, art. 59-A, parágrafo único, e a resposta 2 do Ronald. `app/docs/LEIS.md:79-82,85`; `x_2_respostas_ronald.txt:3`.

A soma devida é **17,142857… horas noturnas**, publicada como **17,14**. Os antigos 18,29 correspondem à ausência de dedução da pausa na fatia A. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99`.

**Veredito:** asserção errada.

**Correção do caso:** explicitar duração 60 e flag `False` nos dois tipos. Alterar `NOT_FATIA_A` para `round(480 / 52.5, 2)`, conservar `NOT_FATIA_B=8` e atualizar os casos dependentes para 17,14. Manter a rejeição de 16,00, que continua sendo o resultado da aplicação da régua 12x36 às duas fatias. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,124-132,160-201`.

### 40 — PDF

`app/ponto/tests/test_regua_por_fatia_na_janela.py:214`

Utiliza exatamente o cadastro, os dois turnos e a conta da asserção 39. O total devido é **17,14 horas noturnas**, resultante de 9,142857… + 8. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-152,204-216`.

**Veredito:** asserção errada.

**Correção do caso:** compartilhar o valor corrigido `NOT_PELA_REGRA`. Preservar a cobrança de que o PDF apresenta a mesma apuração da tela e a precisão de duas casas decimais. A pergunta continua sendo a da L-095, um dinheiro para todos os leitores. `app/docs/LEIS.md:115`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:204-216`.

### 42 — O317, alteração da CCT após a lavra coberta

`app/chamados/tests/test_o317_b1_lavra_unica.py:671`

**Cadastro e batidas**

- CCT da fixture com prorrogação inicialmente ligada, escala 6x1 de base 12x36, 22h–07h, modo duração, 60 minutos por default, flag `False`, sem marcos internos. `app/chamados/tests/test_o317_b1_lavra_unica.py:615-633`, `app/escala/models.py:105-109,241-251`.
- E02/07 às 22h00, S03/07 às 07h00. `app/chamados/tests/test_o317_b1_lavra_unica.py:634-638`.
- O passivo adicional é diurno. `app/chamados/tests/test_o317_passivo_pela_porta.py:58-63,93-97,130-139`.

| Parcela, minutos | Prorrogação ligada | Prorrogação desligada |
|---|---:|---:|
| Presença | 540 | 540 |
| Noturno bruto | 540 | 420 |
| Diurno bruto | 0 | 120 |
| Desconto no diurno | 0 | 60 |
| Desconto no noturno | 60 | 0 |
| Trabalhado líquido | 480 | 480 |
| Noturno líquido de relógio | 480 | 420 |
| Noturno legal, horas | **9,142857…** | **8,0** |

`app/docs/LEIS.md:82,85`, `x_2_respostas_ronald.txt:3`, `app/chamados/tests/test_o317_b1_lavra_unica.py:674-685`.

**Veredito:** asserção errada.

**Correção do caso:** cadastrar explicitamente duração 60 e flag `False` no tipo noturno. Trocar 10,29 por **9,14** na primeira lavra. Conservar as verificações de baixa do pedido coberto, ausência de nova apuração ao consumi-lo e o valor 8,00 quando ocorre o novo fato que exige apuração pela régua alterada. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,656-712`.

## 2. Os 60 minutos por default são cadastro?

**SIM, para a aplicação da regra financeira vigente.** Há decisão anterior específica sobre o comportamento do campo vazio. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

### Origem e significado do valor

| Evidência | Resultado da leitura |
|---|---|
| Modelo | O comentário define duração deduzida das batidas. O campo possui `default=60` e a flag possui `default=False`. `app/escala/models.py:93-109`. |
| Derivação do modo | Sem par de marcos fixos escalares ou no horário por dia, o modo torna-se `duracao`. `app/escala/models.py:241-251,928-932`. |
| Migration | A `0018` introduz duração 60, flag False e modo inicialmente fixo. O preenchimento automático alcança registros preexistentes. `app/escala/migrations/0018_escala_universal_intervalo.py:12-27`. |
| Tela | A duração é campo opcional. A ajuda declara que vazio na criação grava 60, vazio na edição conserva a duração anterior e zero declara zero minutos, sujeito à validação. `app/templates/escala/wizard_tipo_escala.html:95-99`. |
| Escritor | Atribui duração recebida quando o valor contém dígitos. A omissão conserva o valor anterior ou o default na criação. `app/escala/services/cadastro_tipo.py:240-248`. |
| Validação | O cadastro verifica o piso legal aplicável à jornada. O teste O235 exige que vazio crie 60, edição vazia conserve 90 e zero seja recusado na jornada de nove horas. `app/escala/models.py:594-623`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:29-55`. |

### A decisão escrita que responde à dúvida

O aval **BO-WIZARD-DIZ-O-QUE-GRAVA**, de 10/10, reconheceu precisamente o problema do campo vazio. A tela antiga prometia ausência de desconto, embora o vazio gravasse 60. Ronald determinou acertar a informação da tela. A O235 consta concluída em 13/12. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

Consequentemente, o valor armazenado representa a duração declarada pelo cadastro para o cálculo. A intenção individual de quem criou um cadastro sob o rótulo antigo permanece [nao verificado]. `app/docs/LEIS.md:82,124`.

### O que a main já descontava

É necessário distinguir as rubricas.

- Na criação de escalas comerciais ou partidas, a derivação de `minutos_jornada` já retirava a duração quando o bruto ultrapassava seis horas e faltavam marcos de pausa. `app/escala/services/cadastro_tipo.py:271-301`.
- O previsto diário pela geometria desconta as pausas com marcos. A duração escalar, isoladamente, fica fora desse desconto. `app/escala/utils.py:2358-2395,2466-2481`.
- Desde E3-METADE, o motor já utilizava a duração cadastrada para o mínimo de indenização, substituindo o antigo 60 cravado. `app/docs/PROMPTS.md:38`, `app/ponto/motor_calculo_v2.py:922-956,2094-2118`.
- No universo R2 do dado fornecido, a main conservava no trabalhado os 60 minutos agora deduzidos. A sonda informa reduções de 58.260, 61.560 e 51.360 minutos em 971, 1.026 e 856 dias, respectivamente. Anexo x_4, seção 2, que referencia `x_1_custo.txt:170,175-176,340,345-346,510,515-516`.

A comparação independente com os bytes da main está [nao verificado]. Pelo dado fornecido, a mudança de trabalhado é precisamente a aplicação da nova política aos casos R2.

### Invariante (b) do motor

O 60 vindo de `intervalo_duracao_min` **satisfaz a invariante quanto à decisão da pausa**. O corte designa o leitor cadastral `intervalo_cadastrado`, e o juiz recebe o valor existente e determina o desconto. `app/docs/PROMPTS.md:3700`, `app/docs/CORTES.md:767`, `app/ponto/juiz_batida.py:136-157,262-272,797-830`.

O aval E3-METADE distingue expressamente a duração cadastrada da ativação financeira da flag histórica. A flag aguarda cadastro com trilha. A substituição do 60 cravado pela duração cadastral foi autorizada. `app/docs/PROMPTS.md:38`, `app/docs/LEIS.md:79`.

Existe uma ressalva registrada sobre converter o default em sentença de **indenização**, especialmente nas jornadas de quatro a seis horas. Separar 60 digitado de 60 automático foi identificado como predicado novo nessa discussão. `app/ponto/calculador/periodo.py:315-327`.

### Leis candidatas e alcance

| Lei | Resposta à dúvida |
|---|---|
| L-006 | Requer cadastro pela UI e leitor. A duração dispõe de ambos. `app/docs/LEIS.md:64`. |
| L-020 | Estabelece a soberania dos marcos do dia, indispensável diante de pausa fixa ou célula de folga. `app/docs/LEIS.md:71`. |
| L-031 | Decide indenização por intervalo não batido e registra a reserva da flag histórica. `app/docs/LEIS.md:79`. |
| L-031 complemento | Define devido cadastral de 30 ou 60 e indenização exata do suprimido batido. `app/docs/LEIS.md:80`. |
| L-031 SDF | Exceção de indenização mediante identificação cadastral própria do SDF. `app/docs/LEIS.md:81`. |
| L-032 / CLT art. 74 §2 | **Responde diretamente:** o intervalo cadastrado sai da jornada. `app/docs/LEIS.md:82`. |
| L-033 | Autoriza pagar dia com entrada e saída e furo de pausa. Seu objeto é a retenção da folha. `app/docs/LEIS.md:83`. |
| CLT art. 71 | Determina o piso de zero, 15 ou 60 minutos conforme a jornada. O piso sozinho é insuficiente para demonstrar pré-assinalação ou gozo. `app/escala/models.py:6-20`. |
| CCT PR000251/2026, cl. 35, 36 e 37 | Autoriza ajuste de 30 minutos, pré-anotação e disciplina tolerâncias de desconto e HE. A procedência individual dos 60 minutos continua indeterminada. `app/docs/LEIS.md:649-651`. |
| CCT PR000573/2026 e PR000687/2026, cl. 35 | Condicionam a pré-assinalação a ACT. A existência desses acordos nos registros de produção está [nao verificado]. `app/docs/LEIS.md:697,759`. |
| CORTE INTERVALO-TURNO-CURTO | Determina que duração cadastrada incida acima de quatro horas, preservando o dia interrompido até quatro horas. `app/docs/CORTES.md:719`. |
| O235 | **Responde diretamente à omissão:** vazio na criação grava 60 e a tela deve informar esse comportamento. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`. |
| Resposta 2 do Ronald | Determina a distribuição do desconto cadastrado, primeiro da base e do diurno. Anexo `x_2_respostas_ronald.txt:3`. |
| L-099 | Determina coerência com o cadastro existente e encaminhamento de dado incorreto ao administrador. `app/docs/LEIS.md:124`. |
| L-110 | Determina a construção do esperado pela regra aplicada ao cadastro e às batidas. `app/docs/LEIS.md:138`. |

A conferência dos instrumentos originais da CLT e das CCTs ficou limitada às disposições reproduzidas e citadas no repositório. A aplicabilidade convencional individual está [nao verificado].

## 3. G03 — por que 6,857 e 8 horas?

**DECIDIDO PELA L-020 E PELA R4.**

O tipo de escala é comum aos dois colaboradores. O cadastro efetivo dos dias difere.

- A troca escreve o dia assumido como trabalho e congela sua geometria, incluindo a pausa 23h–00h. `app/ponto/portas/celula.py:736,752-758,903-907`.
- A célula de folga possui `marcos=None`. A geração distingue expressamente trabalho de folga. `app/ponto/management/commands/gerar_celulas.py:73-93,104-112`.
- O leitor da pausa respeita a célula existente sem marcos e devolve ausência de pausa declarada. `app/escala/models.py:1282-1305,1349-1355`.

### Sítio exato da diferença

1. O motor alimenta o contexto com a condição de folga. `app/ponto/motor_calculo_v2.py:2841-2846`.
2. O juiz devolve `FOLGA_SEM_MARCO`. `app/ponto/juiz_batida.py:892-893`.
3. A decisão reservada recebe a valoração conservada. `app/ponto/juiz_batida.py:1128-1129`.
4. A valoração desconta os segmentos de pausa reconhecidos. Na ausência deles, o desconto é zero. `app/ponto/juiz_batida.py:755-780`.
5. O escritor noturno consome o abatimento decidido. `app/ponto/motor_calculo_v2.py:1110-1147`.

### A decisão anterior

A R4 corrigiu justamente a herança indevida da pausa do template em dia cuja célula existente carecia de marcos. O caso registrado passou de 661 para 721 minutos. `app/docs/PROMPTS.md:197`, `app/docs/BACKLOG.md:1270`.

Além disso:

- O contrato da troca estabelece dia assumido normal, com adicional noturno e intrajornada, sem HE100 pela troca. `app/docs/CORTES.md:374`.
- A lei da folga trabalhada assegura adicional noturno sobre as horas trabalhadas e indenização do intervalo suprimido. `app/docs/PROMPTS.md:299`, `app/docs/CORTES.md:715`.
- A reserva `FOLGA_SEM_MARCO` já possui caso específico de conservação na fatia 2. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:178-186,217-227`.

**Conclusão:** a folga trabalhada deve conservar os 60 minutos de trabalho correspondentes a 23h–00h diante daquela célula e daquelas batidas. A indenização da pausa suprimida é rubrica própria. A igualdade do adicional noturno exigida pelo G03 carece de fundamento nas leis acima. `app/docs/LEIS.md:71,82`, `app/docs/PROMPTS.md:299`.

A reserva está decidida anteriormente. A diferença de adicional noturno respeita o contrato da pausa aplicado ao dia. `app/docs/BACKLOG.md:1270`.

### Como conservar a pergunta do G03

Manter todas as verificações da troca, do status e das HE, e substituir a igualdade da linha 187 por cobranças exatas dos dois valores. `app/ponto/tests/test_o10b_editar_dia_troca.py:175-187`.

Com CLT explicitamente cadastrada:

- Assumido: `360 * (60 / 52.5) / 60`.
- Controle em folga: `420 * (60 / 52.5) / 60`.

Essas expressões preservam a precisão integral do `DiaPago`, que guarda horas em campo float e recebe minutos legais divididos por 60. `app/ponto/models.py:332`, `app/ponto/services/dia_pago.py:203,239`.

A comparação de adicional noturno com um dia normal sem troca pode ser conservada mediante um controle adicional que possua os mesmos marcos efetivos do dia assumido. `app/docs/CORTES.md:374`, `app/docs/LEIS.md:71,82`.

## 4. Destino consolidado

| Nº | Destino | Alteração |
|---|---|---|
| 37 | Corrigir caso | Duração explícita 60, fotografia 12,0, leitor 11,0. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96-124`. |
| 38 | Corrigir caso | Régua CLT explícita, cobrança da pausa efetiva do dia, AN 6,857142857… e 8,0. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-89,187`. |
| 39 | Corrigir caso | Duração explícita 60 nas duas fatias, AN total 17,14, preservando a rejeição de 16,00. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,198`. |
| 40 | Corrigir caso | PDF exige os mesmos 17,14. `app/ponto/tests/test_regua_por_fatia_na_janela.py:214`. |
| 42 | Corrigir caso | Duração explícita 60, primeira lavra 9,14, nova apuração 8,00, conservação do selo de lavra única. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,671,706-712`. |

Os cinco destinos conservam as perguntas originais e suas demais asserções. Nenhum exige ampliar a tolerância. Execução dos casos corrigidos [nao verificado].

## 5. Consulta de contagem, somente leitura

### A. Estoque cadastral

Contar tipos distintos com `intervalo_duracao_min=60`, modo `duracao`, vinculados a `EscalaColaborador.ativa=True`. Contar colaboradores distintos desses vínculos e publicar também o recorte de situação ativa. `app/escala/models.py:93-109,1007-1013`, `app/colaboradores/models.py:295-300,321-325`.

Essa população constitui o teto cadastral da exposição. A origem automática comprovada exige evidência adicional. `app/docs/BACKLOG.md:1669`.

### B. Dias das competências 10, 11 e 12

Para cada empresa e competência de 2026:

1. Usar a janela de fechamento da empresa. `app/ponto/janelas.py:65-70`.
2. Resolver o vínculo vigente no dia da jornada, incluindo os vínculos encerrados que

[truncado em 20000 de 23515 caracteres]

## 19/12 04:25 · sessao 788d1c2de1d3 · - · - · origem=Ronald (tmux)

### Questão 2 — os 60 minutos são cadastro

**DECIDIDO PELA LEI.** O valor armazenado de 60 minutos no modo duração integra o cadastro financeiro. O juiz aplica a L-032 à duração cadastral em jornadas acima de quatro horas. A existência desse valor não comprova que o administrador o digitou pessoalmente. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:719`, `app/docs/BACKLOG.md:1669`.

- O modelo define duração mínima de intervalo deduzido, com `default=60`, e flag `False`. A ausência de marcos escalares ou por dia determina o modo duração. `app/escala/models.py:93-109,241-250,914-935`.
- A migration introduziu duração 60, flag False e modo fixo como defaults dos campos adicionados. `app/escala/migrations/0018_escala_universal_intervalo.py:12-27`.
- A tela atual declara expressamente que vazio na criação grava 60, vazio na edição conserva o valor e zero declara ausência de pausa sujeita à validação. `app/templates/escala/wizard_tipo_escala.html:95-99`.
- O POST encaminha o campo e o serviço só atribui um novo valor quando recebe dígitos. O comentário antigo promete `None`, mas a implementação mantém o default. `app/escala/views_wizard.py:30-34`, `app/escala/services/cadastro_tipo.py:177-180,240-248`.
- A validação exige piso legal segundo a jornada. O teste existente exige que vazio na criação grave 60, que vazio na edição conserve 90, que zero em quatro horas seja aceito e zero em nove horas seja recusado. `app/escala/models.py:594-623`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:29-55`.

**Existe decisão anterior diretamente aplicável.** O235, `BO-WIZARD-DIZ-O-QUE-GRAVA`, reconheceu em outubro que a tela prometia ausência de desconto quando o vazio gravava 60. Ronald determinou corrigir a explicação da tela. A obra consta como concluída em 13/12. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

O que já havia na main tem três consequências distintas:

- O cadastro de comercial/partido derivava `minutos_jornada` deduzindo a duração quando bruto >360. `app/escala/services/cadastro_tipo.py:271-301`.
- O previsto diário desconta somente pausas com marcos, sem consultar `intervalo_duracao_min`. O auxiliar que informa quanto o previsto já descontou retorna zero na ausência de marcos. `app/escala/utils.py:2358-2388,2391-2395,2466-2481`.
- O motor desde E3-METADE já lia a duração como mínimo de indenização. A política de desconto de duração sem batida ficou pendente. `app/docs/PROMPTS.md:38`, `app/ponto/motor_calculo_v2.py:922-956`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:1-23,63-66`.

A sonda fornecida demonstra que a alteração do trabalhado em 2.853 dias R2 é exatamente −60 minutos por dia. Ronald autorizou na resposta 2 dedução primeiro da base e do diurno. `x_4_leitura_das_lacunas.md`, seção 2, e `x_2_respostas_ronald.txt`, pergunta 2, transcritos no enunciado.

**A invariante (b) permanece satisfeita quanto ao campo.** O valor armazenado chega pelo leitor único designado e a decisão financeira é feita no juiz. O antigo número de 60 cravado no motor foi expressamente substituído pelo cadastro. `app/docs/PROMPTS.md:38,3700`, `app/docs/CORTES.md:767`, `app/ponto/juiz_batida.py:136-157,185-188,262-272`.

Leis candidatas:

| Lei | Resposta |
|---|---|
| L-032, CLT art. 74 §2 | Determina a dedução do cadastrado. `app/docs/LEIS.md:82`. |
| L-031 | Governa indenização. A ativação da flag histórica foi adiada até existir declaração com trilha. A reserva expressa incide na flag. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:38`. |
| L-031 complemento, CLT art. 71 §4 | Define montante devido e déficit batido, independentemente da flag. `app/docs/LEIS.md:80`. |
| Art. 71 | Piso zero até 240 minutos, 15 até 360 e 60 acima. O piso sozinho não prova pré-assinalação ou gozo. `app/escala/models.py:6-20`. |
| CCT PR000251, cl. 35/36/37 | Autoriza ajuste de 30 minutos, pré-anotação e tolerância de marcações de desconto/HE. Não resolve a procedência de um valor omitido. `app/docs/LEIS.md:649-651`. |
| CCT PR000573 cl. 35 e PR000687 cl. 35 | Exigem ACT para substituir marcação pela pré-assinalação. Existência do ACT aplicável [nao verificado]. `app/docs/LEIS.md:697,759`. |
| Corte do turno curto | Autoriza a duração cadastrada acima de 240 minutos, preservando os dias interrompidos até quatro horas. `app/docs/CORTES.md:719`. |
| L-099 | O sistema deve ser coerente com o cadastro que tem. Erro do dado vai ao administrador. `app/docs/LEIS.md:124`. |

A distinção entre 60 digitado e automático foi reconhecida como predicado novo para indenização, com o risco de converter o default em sentença. `app/ponto/calculador/periodo.py:315-327`. A intenção individual dos administradores sob a tela antiga permanece [nao verificado]. A lei interna autoriza calcular pelo valor cadastral existente.

### Questão 5 — consulta de exposição e procedência

1. Contar IDs distintos de tipos com `intervalo_duracao_min=60`, `intervalo_modo='duracao'`, vinculados a `EscalaColaborador.ativa=True`. Contar colaboradores distintos desses vínculos, publicando também o recorte `situacao='ativo'`. `app/escala/models.py:93-109,1007-1013`, `app/colaboradores/models.py:295-300,321-325`.
2. Para as competências 10/11/12, usar a janela de fechamento de cada empresa e o vínculo válido no dia da jornada, incluindo vínculos encerrados cuja vigência atravessa a competência. `app/folha/export.py:47-51`, `app/escala/alimentacao.py:240-298`.
3. Em leitura, apurar por fatia com a classe efetiva do motor. Contar separadamente exposição cadastral e dias efetivos com pausa duração B1 determinada, sem pares internos reconhecidos e desconto positivo de 60. Dias de até quatro horas e respostas reservadas integram contadores próprios. Agrupar por empresa, competência, tipo distinto, colaborador distinto e dia-colaborador distinto. `app/core/regua_cct.py:428-479`, `app/ponto/services/fechamento.py:167-223`, `app/ponto/juiz_batida.py:255-272,783-830`.
4. Consultar `LogAuditoria` por modelo/objeto e campos antes/depois, eventual registro de criação ou ato explícito relativo ao valor. `app/core/models.py:285-316`. O wizard salva e retorna sem registro específico de procedência do campo. `app/escala/views_wizard.py:101-126`. O histórico do vínculo registra escala, posto, âncora e folgas, sem campo de procedência da duração. `app/colaboradores/models.py:548-585`. O DNA congela modo livre e marcos, sem duração ou origem da atribuição dos minutos. `app/ponto/management/commands/gerar_celulas.py:104-132`.
5. Publicar somente “explicitamente comprovado”, “automático comprovado” e “origem indeterminada”, utilizando eventual documentação positiva. A ausência de auditoria não prova omissão. A cópia de tipo também omite a atribuição explícita da duração. `app/escala/services/cadastro_tipo.py:391-412`.

O registro histórico O235 já constatou que o valor não é nullable e que o tipo não tinha campo de criação nem trilha apta a separar vazio de 60 digitado. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`. Contagem efetiva de dezembro e procedência individual [nao verificado]. Nenhum arquivo alterado.

## 19/12 04:24 · sessao ece238a74ccd · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code validar Ruff, REDs, mutantes e suite | onde: app/colaboradores/tests/test_drawer_caracterizacao.py:234

## Entrega

- `x_1` aplicado integralmente por `git apply`. [nao verificado]
- Correção exclusiva do B023 em [test_drawer_caracterizacao.py:234](colaboradores/tests/test_drawer_caracterizacao.py:234), com captura explícita da lista de cada iteração.

```diff
-            def carregar(pares):
+            def carregar(pares, perguntas=perguntas):
```

- [drawer.py](colaboradores/services/drawer.py) idêntico byte a byte ao x_1, confirmado pelo hash `82d37b010076c19264c888300b985ebbc9ddf903`.
- A reversão isolada da assinatura de `carregar` reproduz exatamente o hash do teste em x_1. Todas as asserções foram preservadas. [nao verificado]

## Decisões preservadas

| Decisão | Implementação |
|---|---|
| D1 | Rótulo e posto respondem pela escala atual. `drawer.py:28-38` |
| D2 | Consulta em lote dos vínculos da janela inteira. `drawer.py:119-136` |
| D3 | Aviso condicionado aos tipos dos vínculos válidos. `drawer.py:124-128` |
| D4 | Janela, piso visual e instante único preservados. `drawer.py:24-25,106-118,135-136` |
| D5 | Seis novos testes pela porta HTTP existente e controles de caracterização. `test_drawer_caracterizacao.py:68-103,125-250` | [nao verificado]
| D6 | Autoridade existente reutilizada. `drawer.py:121-124`, `app/escala/alimentacao.py:346-370` |

A janela invertida conserva a condição original e o tratamento de mês civil, exercitado por piso simulado. `drawer.py:115-118`, `app/colaboradores/services/calendario.py:331-342`, `test_drawer_caracterizacao.py:97-103`.

## RED-CERTO

Respostas da base inferidas pela leitura de `drawer.py:28-30,103-127` no hash `1cce2d11c5e377bf164361cfffc323869b6d8038`. Execução dos REDs [nao verificado].

| Caso | Resposta da base | Asserção da entrega em `test_drawer_caracterizacao.py` |
|---|---|---|
| A — Encerrado com batidas | `cal=None` | Calendário presente e D na lista. `:134-135` |
| B — Encerrado sem batidas | `cal=None` | Calendário presente e D na lista. `:152-153` |
| C — Inativo sem fim nem geradora | `cal=None` | Controle preservado. `:139-145` |
| D — Ativo | Calendário presente | Caracterização preservada. `:73-95` |
| E — Troca de escala | `cal=None`, aviso verdadeiro | Calendário presente, aviso falso. `:183-186` |
| F — Consulta em lote | Nenhuma chamada à autoridade | Uma chamada por janela completa e igualdade de consultas. `:248-250` |
| Personalizado histórico sem blocos | Aviso falso | Aviso verdadeiro, `cal=None`. `:200-201` |
| Ativo fora da janela | Calendário presente | `cal=None`, aviso falso. `:213-214` |

O caso E exercita a precedência da geradora válida, o desempate pelo ativo na ausência de geradora e a perda de autoridade quando a geradora deixa de cobrir D. `test_drawer_caracterizacao.py:155-192`, `app/escala/alimentacao.py:281-298`.

## Mutantes

Os quatro diffs passaram em `git apply --check` sobre a entrega. A morte efetiva dos mutantes permanece [nao verificado].

**M1 — Retornar à condição do vínculo ativo.**

Devem falhar os casos A, B, E, F, personalizado histórico e ativo fora da janela. `test_drawer_caracterizacao.py:134,152,183,250,201,213`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,5 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M2 — Substituir a autoridade por filtro próprio.**

Deve falhar o controle inicial do caso E, pois o candidato histórico com blocos abre indevidamente o calendário. `test_drawer_caracterizacao.py:169-173`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,11 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        from django.db.models import Q
+        candidatos = EscalaColaborador.objects.filter(
+            colaborador=colab, data_inicio__lte=_fim,
+        ).filter(Q(ativa=True) | Q(data_fim__isnull=False)).filter(
+            Q(data_fim__isnull=True) | Q(data_fim__gte=_ini),
+        ).select_related('tipo_escala')
+        tipos = [v.tipo_escala for v in candidatos]

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M3 — Ignorar o tipo do vínculo escolhido para o dia.**

Devem falhar o controle inicial do caso E e o personalizado histórico sem blocos. `test_drawer_caracterizacao.py:172,200`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -124,5 +124,5 @@
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

-    _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
+    _posicionavel = bool(tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
     cal = None
```

**M4 — Consultar individualmente cada dia.**

Deve falhar o caso F pela contagem crescente de consultas e pela violação do contrato de chamada única. `test_drawer_caracterizacao.py:248-250`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,7 +119,7 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
+        vinculos = {}
+        for i in range((_fim - _ini).days + 1):
+            vinculos.update(vinculos_dos_dias([(colab.pk, _ini + timedelta(days=i))]))
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

```

## Comandos para a sessão verificadora

Ruff e volta intermediária, conforme `bin/volta_intermediaria.sh:3,62-71`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/volta_intermediaria.sh" \
  "$COPIA_ENTREGA" \
  1cce2d11c5e377bf164361cfffc323869b6d8038 \
  "$SAIDA"
```

RED sobre a base com os testes entregues, conforme `bin/suite.sh:25-34`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_RED/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_RED" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"
```

Recorte da entrega.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --only "colaboradores.tests.test_drawer_caracterizacao ponto.tests.test_e3_badge_chamado ponto.tests.test_o137_esmeril_ausencia_le_o_cadastro chamados.tests.test_e3_r3_c16_sem_banco escala.tests.test_semselo5_ativo_nao_responde_por_dia"
```

Para cada mutante aplicado individualmente. [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_MUTANTE/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_MUTANTE" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"
```

Suite inteira, conforme `bin/suite.sh:30`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --motivo "pre-opus VINCULO-DE-HOJE-FORA-DO-CENSO"
```

## LEI-AKITA

LEI-AKITA: origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=casos a, b, e de D5, quem-mais-le=colaboradores/views.py e o parcial do drawer, juizes novos=0, padrao=juiz unico

Referências:

- Origem — `app/colaboradores/services/drawer.py:121-136`.
- Testemunha — `app/escala/alimentacao.py:346-370`.
- Porta HTTP — `app/colaboradores/views.py:3105-3110`.
- Renderização — `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-39`.

## Verificação e limites

- AST dos dois arquivos válido e `git diff --check` aprovado.
- Uma chamada a `timezone.now()` e uma a `vinculos_dos_dias`. `drawer.py:24,121`.
- Ruff indisponível no executável e no Python local. Resultado do lint [nao verificado]. A execução oficial utiliza Docker em `bin/volta_intermediaria.sh:61-63`.
- Motivo efetivo dos REDs, morte dos mutantes, contagem de consultas, suite inteira e efeito em produção [nao verificado]. [nao verificado]
- Demais sítios do BACKLOG [nao verificado].

A entrega contém exclusivamente os dois arquivos autorizados. Django não foi executado. A certificação cabe ao Code e ao opus verificador.

## 19/12 04:24 · sessao fd048654000c · - · - · origem=Ronald (tmux)

**G03 — corrigir a asserção da fixture, com fundamento na L-020 e na decisão R4.** `app/docs/LEIS.md:71`, `app/docs/PROMPTS.md:197`, `app/docs/BACKLOG.md:1270`.

- Cadastro comum de 12x36, 19h–07h, pausa fixa 23h–00h, jornada 660 minutos, flag `False` e duração padrão 60. `app/ponto/tests/test_o10b_editar_dia_troca.py:79-89`, `app/escala/models.py:105-109,915-930`.
- Ambos batem entrada às 19h de 03/11 e saída às 07h de 04/11. `app/ponto/tests/test_o10b_editar_dia_troca.py:172-173`.
- Assumido: 720 − 60 = 660 minutos trabalhados. Noturno de relógio: 420 − 60 = 360 minutos, equivalentes a 6,857142857 horas legais. `app/docs/LEIS.md:82,85`, `app/ponto/motor_calculo_v2.py:1097-1122`.
- Controle: 720 minutos trabalhados, com 420 noturnos de relógio, equivalentes a 8 horas legais. A célula de folga carece de pausa declarada. A R4 impede herdar os marcos do template nesse caso. `app/escala/models.py:1282-1305,1349-1355`, `app/docs/BACKLOG.md:1270`.

A troca escreve `trabalha=True` e congela os marcos do dia assumido. A folga do controle conserva `marcos=None`. `app/ponto/portas/celula.py:905-907,736,752-758`, `app/ponto/management/commands/gerar_celulas.py:73-93,104-112`.

O sítio exato da reserva é `app/ponto/juiz_batida.py:892-893`, que devolve `FOLGA_SEM_MARCO`. `:1128-1129` encaminha a valoração reservada, cujo desconto depende dos segmentos efetivamente reconhecidos (`:763-780`). Já existe controle explícito dessa reserva em `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:178-186,217-227`.

O contrato da troca exige dia normal com AN/intra e sem HE100. O contrato da folga trabalhada exige o adicional noturno sobre os minutos trabalhados e indenização pela pausa suprimida. As duas leis são compatíveis com a diferença entre os dias. `app/docs/CORTES.md:374,715`, `app/docs/PROMPTS.md:299`.

**Destino do teste:** conservar as verificações do status e das HE, substituindo a igualdade de `:187` pelos dois valores calculados acima, com verificação explícita da pausa declarada no DNA. Declarar também `regime_trabalhista='clt'` no caso, pois a empresa atualmente nasce com regime vazio, enquanto a L-035 condiciona a janela estrita à CLT declarada ou à CCT correspondente. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-76,175-187`, `app/colaboradores/models.py:150-157`, `app/docs/LEIS.md:85`.

Execução e incidência em produção [nao verificado].

## 19/12 04:23 · sessao fea81b8a27be · - · - · origem=Ronald (tmux)

**39 e 40 — corrigir os casos.** As duas escalas são cadastradas em 22h–07h, sem horários de pausa, com duração padrão de 60 minutos e flag False. Os ciclos são 6x1 e 12x36, ambos com empresa CLT declarada. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-152`; `app/escala/models.py:105-109,241-251,928-932`.

- **6x1, 23/09:** E22h, S07h do dia seguinte. 420 minutos de janela noturna + 120 de prorrogação − 60 de pausa = 480 minutos trabalhados, integralmente noturnos. 480 ÷ 52,5 = **9,14 h**. L-032, L-035, CLT art. 73 §§1º e 5º, `app/docs/LEIS.md:82,85`; `x_2_respostas_ronald.txt:3`.
- **12x36, 10/10:** E22h, S07h do dia seguinte. 420 minutos noturnos e 120 diurnos. A pausa sai primeiro dos diurnos, restando 480 trabalhados e 420 noturnos. 420 ÷ 52,5 = **8 h**. L-035, CLT art. 59-A, parágrafo único, `app/docs/LEIS.md:85`; `x_2_respostas_ronald.txt:3`.

**Total devido pela regra: 17,14 h noturnas**, com indenização zero pela flag False e pausa pre-assinalada. `app/docs/LEIS.md:79,82`; `app/docs/CORTES.md:719`.

Declarar expressamente os 60 minutos e a flag False nas duas fixtures e mudar `NOT_FATIA_A` para `round(480 / 52.5, 2)`. A soma passa a 17,14. Conservar a rejeição de 16 h, que continuaria sendo o resultado de aplicar a régua 12x36 às duas fatias. O controle isolado, o espelho e o PDF devem cobrar os mesmos valores novos, sem mudar tolerâncias. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,124-132,160-216`; `app/docs/LEIS.md:115,138`.

**42 — corrigir o caso.** A CCT fictícia está inicialmente cadastrada com prorrogação True, e a escala 6x1/base12x36 tem E22h de 02/07 e S07h de 03/07. Modo duração derivado, 60 minutos por default, sem marcos e flag False. `app/chamados/tests/test_o317_b1_lavra_unica.py:615-638`; `app/escala/models.py:105-109,241-251,928-932`.

- Antes da edição, `(540 − 60) ÷ 52,5 = 9,14 h`.
- Após a edição que desliga a prorrogação, os 60 minutos saem dos 120 diurnos, deixando `420 ÷ 52,5 = 8 h`.

`app/docs/LEIS.md:82,85`; `x_2_respostas_ronald.txt:3`; `app/chamados/tests/test_o317_b1_lavra_unica.py:674-685,706-712`.

O passivo adicional é diurno, com escala 08h–17h, saída 17h02 e entrada 08h03 validada. `app/chamados/tests/test_o317_passivo_pela_porta.py:43,58-63,93-97,130-139,157-168`.

Declarar os 60 minutos e a flag False no tipo noturno, corrigir 10,29 para 9,14 na asserção da lavra e manter 8 h após a nova apuração. Conservar todas as verificações da baixa, da lavra única e da ausência de reapuração no consumo do pedido coberto. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,656-712`.

As conclusões financeiras pressupõem a validade cadastral dos 60 minutos. Execução dos testes [nao verificado]. Nenhuma escrita realizada. [nao verificado]

## 19/12 04:20 · sessao 0848a1b2c0b7 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 5 | proximo: resolver a compatibilidade dos valores históricos, certificar REDs e rodar DIFF na sombra | onde: app/ponto/juiz_batida.py:262

A redução f9 foi implementada na cópia. Os cinco bloqueios técnicos B1–B5 têm alterações de produção e casos de regressão preparados. A execução desses casos permanece [nao verificado].

Identifiquei cinco asserções históricas cuja compatibilidade com o contrato da pausa continua pendente. Elas estão discriminadas abaixo.

## 1. Entrega por decisão

| Decisão | Alteração |
|---|---|
| D1 | Excedente restaurado dentro de `Motor12x36.calcular_periodo`, acessível pelo Plantão. Helper `_escrever_excedente_12x36` removido. `app/ponto/motor_calculo_v2.py:3275` |
| D2 | Retiradas a HE recomposta por jornada, `por_dia` e `he_pontas_credito`. Conservada a recomposição da pausa e o transporte do crédito. `app/ponto/motor_calculo_v2.py:2950`, `app/ponto/motor_calculo_v2.py:3002` |
| D3 | A decisão da pausa declara `base_integral_noturna`. Motor e calculador consomem essa resposta pela função compartilhada de split. `app/ponto/juiz_batida.py:343`, `app/ponto/motor_calculo_v2.py:458`, `app/ponto/calculador/regras.py:949` |
| D4 | Pendência de crédito produz `nao_decide` quando há autoridade para o dia. A recusa de procedência histórica permanece disponível nos dias sem essa autoridade. `app/ponto/juiz_batida.py:1116`, `app/ponto/calculador/alimentacao.py:605` |
| D5 | `UMA_PONTA` e `ABAIXO_PISO` conservam a valoração histórica. O déficit exato da pausa batida permanece no ramo `BATIDA`. `app/ponto/juiz_batida.py:294` |
| D6 | Corrigidos os sítios de acesso aos testemunhos incompletos, leitura da validação, leitura de `acesa`, carimbo, corpo do Partido e registro da catraca. Cinco asserções financeiras permanecem com compatibilidade pendente. `app/ponto/juiz_batida.py:859`, `app/ponto/juiz_batida.py:470`, `app/ponto/juiz_batida.py:488`, `app/core/tests/test_medida_turno_do_par.py:134` |
| D7 | Cinco casos com valores literais da regra, passando pela apuração por fatia e pelo motor mensal. B2–B5 também exercitam o oráculo e a lavra. `app/ponto/tests/test_intervalo_reducao_f9.py:20`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:96` |
| D8 | Publicação da L-084 conservada, inclusive precedência da pontualidade. Tolerância da HE mantida e déficit batido exato preservado. `app/ponto/motor_calculo_v2.py:1861`, `app/ponto/motor_calculo_v2.py:2325`, `app/ponto/motor_calculo_v2.py:3285`, `app/ponto/juiz_batida.py:313` |

## 2. Saldo de produção contra a main

Comparação por leitura do patch x_4 fornecido e do código entregue.

| Arquivo | Diferença que permanece e fundamento |
|---|---|
| `app/ponto/juiz_batida.py:224` | Contrato financeiro dentro da autoridade existente `periodos_do_dia`. Conservação histórica, mínimo legado, pausa localizada e duração escalar. |
| `app/ponto/juiz_batida.py:323` | Consolidação dos descontos e declaração da integralidade noturna determinada pela pausa. |
| `app/ponto/juiz_batida.py:859` | Conferência da autoridade do vínculo, jornada, ata e cadastro. |
| `app/ponto/juiz_batida.py:980` | R1, composição da parte fechada, distribuição da pausa pelas parcelas e declaração das pendências. |
| `app/ponto/motor_calculo_v2.py:263` | Portador da decisão da pausa. |
| `app/ponto/motor_calculo_v2.py:586` | Identificação da testemunha da ata e do dia julgados. |
| `app/ponto/motor_calculo_v2.py:1097` | Abatimento noturno decidido pelo juiz, consumido pelo escritor existente. |
| `app/ponto/motor_calculo_v2.py:1147` | Split histórico com leitura adicional da consequência noturna determinada. |
| `app/ponto/motor_calculo_v2.py:1845` | Publicação da L-084 da f8. |
| `app/ponto/motor_calculo_v2.py:2094` | Leitura do mínimo legado e consumo financeiro da decisão da pausa. |
| `app/ponto/motor_calculo_v2.py:2746` | Alimentação das testemunhas por jornada. |
| `app/ponto/motor_calculo_v2.py:2950` | Crédito da parte fechada com aplicação da R1. Excedente por jornada removido. |
| `app/ponto/motor_calculo_v2.py:3205` | Consumo da pausa no 12x36, com o excedente novamente no corpo histórico. |
| `app/ponto/motor_calculo_v2.py:3629` | Consumo da pausa no Comercial. |
| `app/ponto/calculador/alimentacao.py:35` | Transporte dos segmentos e escalares do juiz. |
| `app/ponto/calculador/alimentacao.py:605` | Recusa das rubricas de composição pendente. |
| `app/ponto/calculador/alimentacao.py:620` | Leitura do envelope recomposto e, em R1, conservação das HE apuradas pelo motor. |
| `app/ponto/calculador/periodo.py:335` | Consumo dos escalares da pausa na releitura. |
| `app/ponto/calculador/periodo.py:627` | Conservação financeira das composições abertas determinadas e pendentes. |
| `app/ponto/calculador/regras.py:66` | Desconto noturno escalar declarado pelo juiz. |
| `app/ponto/calculador/regras.py:866` | Déficit determinado pelo juiz. |
| `app/ponto/management/commands/diff_calculador.py:57` | Projeção R1/R2, pendências, casos de uma ponta, rubricas recusadas e escalares noturnos para medição. |

Identidade integral contra a main na execução [nao verificado].

## 3. D6 — tratamento das 57 falhas

Os destinos abaixo descrevem a cura implementada por inspeção. O resultado da inteira f9 permanece [nao verificado].

| Nº | Teste | Causa e destino | [nao verificado]
|---:|---|---|
| 1 | `test_he_nao_acumula_no_banco` | Vínculo incompleto. Guarda de testemunha em `app/ponto/juiz_batida.py:859`. |
| 2 | `test_jornada_exata_44h_semana_saldo_zero` | Mesma guarda em `app/ponto/juiz_batida.py:859`. |
| 3 | `test_MORDE_6x1_semana_cortada_no_sabado_nao_joga_o_dia_inteiro_no_banco` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 4 | `test_MORDE_folga_trocada_para_quarta_conta_o_sabado` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 5 | `test_conservacao_plantao` | Helper exclusivo do 12x36 retirado. `app/ponto/motor_calculo_v2.py:3275`. |
| 6 | `test_folga_trabalhada_ciclo_impar` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 7 | `test_plantao_24h` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 8 | `test_plantao_24h_inclui_noturno` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 9 | `test_MORDE_folga_na_celula_dia_par_e_folga_trabalhada` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 10 | `test_MORDE_troca_de_fase_na_celula_dia_impar_e_trabalho` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 11 | `test_alimentacao_do_chamador_chega_ao_vinculo` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 12 | `test_dia_sem_previsao_no_vinculo_nao_vira_folga` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 13 | `test_sem_celula_segue_a_fase_declarada` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 14 | `test_MORDE_intervalo_do_dna_nao_fecha_o_turno` | Testemunha sem dados de vigência ou modo. `app/ponto/juiz_batida.py:875`. |
| 15 | `test_v3_B_I27f_o_plantao_de_24h_MORDE_a_comparacao_que_nao_e_juiz` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 16 | `test_plantao_2x_semana_reflexo_conservador` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 17 | `test_plantao_24h_sem_intra_gera_16h_he` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 18 | `test_plantao_24h_distribui_he50_he100` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 19 | `test_limite_mensal_comercial_vem_da_celula` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 20 | `test_controle_entrada_antes_da_meia_noite_nao_muda` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 21 | `test_entrada_depois_da_meia_noite_com_d1_de_folga_tem_atraso_abatido_pela_parcial` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 22 | `test_sem_parcial_o_atraso_e_o_bruto` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 23 | `test_comercial_banco_semanal_exclui_cauda_de_30_minutos` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 24 | `test_plantao_trabalhado_noturno_e_base_param_no_marco` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 25 | `test_comercial_sem_cauda_usa_limite_e_saldo_do_main` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 26 | `test_saida_no_marco_e_um_minuto_depois_tem_a_he_e_o_banco_do_main` — 07:00 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 27 | Mesmo teste — 07:01 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 28 | Mesmo teste — 07:20 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 29 | `test_RED_c10_R2_fechado_nao_declara_dono_para_o_aberto` | Guarda da autoridade e D4. `app/ponto/juiz_batida.py:859`, `app/ponto/calculador/alimentacao.py:581`. |
| 30 | `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 31 | `test_RED_c14_resumo_publica_zero_falhas_tecnicas` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 32 | `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 33 | `test_c10_R7_duas_passadas_preservam_os_valores_e_o_retorno` | Vínculo incompleto e conservação da recusa histórica. `app/ponto/calculador/alimentacao.py:581`. |
| 34 | `test_RED_alerta_de_folga_semanal_nomeia_o_dia_herdado` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 35 | `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira` | Vínculo incompleto. `app/ponto/juiz_batida.py:879`. |
| 36 | `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera` | Vínculo incompleto. `app/ponto/juiz_batida.py:879`. |
| 37 | `test_MORDE_com_fechamento_gravado_o_payload_diz_FOLHA` | **Pendente.** Duração de 60 minutos faz a fixture coincidir com a foto. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`. |
| 38 | `test_G03_substituto_dia_assumido_e_normal_sem_HE100_e_deixa_de_ser_folga_trabalhada` | **Pendente.** Pausa fixa no dia normal e conservação histórica da folga. `app/ponto/tests/test_o10b_editar_dia_troca.py:187`. |
| 39 | `test_RED_a_testemunha_paga_a_regua_de_hoje_na_janela_inteira` | **Pendente.** 17,14 × 18,29 horas. `app/ponto/tests/test_regua_por_fatia_na_janela.py:198`. |
| 40 | `test_RED_o_cartao_em_pdf_mostra_o_mesmo_numero_da_regra` | **Pendente.** Mesmo efeito financeiro. `app/ponto/tests/test_regua_por_fatia_na_janela.py:214`. |
| 41 | `test_ninguem_julga_vitalidade_por_carimbo_cru` | Leitura pela face existente `q_validada_pelo_ato`. `app/ponto/juiz_batida.py:488`. |
| 42 | `test_r13_cct_alterada_pela_tela_depois_da_lavra_coberta` | **Pendente.** 9,14 × 10,29 horas. `app/chamados/tests/test_o317_b1_lavra_unica.py:671`. |
| 43 | `test_mypy_zero` | Anotações dos portadores e retirada do chamado de classe irmã. `app/ponto/motor_calculo_v2.py:833`, `app/ponto/motor_calculo_v2.py:2691`, `app/ponto/motor_calculo_v2.py:2746`. Mypy [nao verificado]. |
| 44 | `test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit` | Composição registrada pela medida real. `app/core/tests/test_medida_turno_do_par.py:136`. |
| 45 | `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | Ocorrências registradas. `app/core/tests/test_medida_turno_do_par.py:285`. |
| 46 | `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | Números registrados. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 47 | `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | Registro atualizado. `app/core/tests/test_medida_turno_do_par.py:347`. |
| 48 | `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | Registro atualizado. `app/core/tests/test_medida_turno_do_par.py:136`. |
| 49 | `test_MORDE_dia_novo_sobe_contador_2_e_catraca_fica_RED` | Piso medido atualizado. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 50 | `test_MORDE_pareador_novo_sobe_contador_1_e_catraca_fica_RED` | Piso medido atualizado. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 51 | `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | Publicação registrada. `app/core/tests/test_medida_turno_do_par.py:347`. |
| 52 | `test_partido_e_partido_noturno_tem_o_corpo_do_main` | Corpo restaurado, hash conferido. `app/ponto/motor_calculo_v2.py:3300`. |
| 53 | `test_MORDE_o_escritor_do_carimbo_e_UM` | Escritor único chamado pelos três ramos e pela recomposição. `app/ponto/motor_calculo_v2.py:2167`. |
| 54 | `test_selo_turno_sem_derivacao_nova` | Registro atualizado pela medida real. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 55 | `test_leitores_delegam_a_interpretacao_do_campo_acesa` | Leitura por `estado_da_lampada`. `app/ponto/juiz_batida.py:470`. |
| 56 | `test_RED_c10_R1_aberto_preserva_357_min_e_conta_recusa` | Preservação do universo histórico da recusa. `app/ponto/calculador/alimentacao.py:581`. |
| 57 | `test_RED_c13_recusa_de_procedencia_nao_propaga_na_revisao` | Mesma conservação da recusa. `app/ponto/calculador/alimentacao.py:581`. |

### Os cinco bloqueios de compatibilidade

Há três situações financeiras distintas entre as cinco asserções.

- **API.** A presença de 721 minutos menos a duração de 60 resulta em 661 minutos, que o leitor apresenta como 11,0 horas. A asserção antiga exige diferença em relação à foto de 11,0 horas. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`, `app/ponto/juiz_batida.py:262`.

- **Régua por fatia, PDF e O317.** Em 22h–07h com prorrogação, descontar uma duração de 60 minutos dos 540 noturnos deixa 480 minutos de relógio, equivalentes a 9,14 horas legais. As fixtures exigem 10,29 horas legais. A soma das duas fatias torna-se 17,14 em vez de 18,29. O modelo fornece duração padrão de 60 e deriva o modo pela ausência dos marcos fixos. `app/escala/models.py:109`, `app/escala/models.py:928`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:198`, `app/chamados/tests/test_o317_b1_lavra_unica.py:671`.

- **G03.** O cadastro contém pausa fixa 23h–00h. O dia assumido tem 360 minutos noturnos líquidos, equivalentes a 6,857 horas legais. A folga trabalhada conserva a valoração histórica de 420 minutos, equivalentes a 8 horas legais. A asserção exige igualdade. `app/ponto/tests/test_o10b_editar_dia_troca.py:79`, `app/ponto/tests/test_o10b_editar_dia_troca.py:187`.

A distinção entre duração de 60 minutos preenchida pelo administrador e duração de 60 minutos recebida automaticamente pelo cadastro está [nao verificado]. Introduzir um discriminador sem esse dado comprometeria o caso B3 e os controles R2. Preservei as asserções antigas e a regra autorizada.

## 4. Medida da catraca

Executei o censo AST puro de `app/core/medida_turno_do_par.py:447`.

| Contador | Registro anterior | Medida da entrega |
|---|---:|---:|
| Pareadores | 9 | 8 |
| Derivações de dia | 54 | 53 |
| A1 | 6 | 5 |
| B1 | 51 | 50 |

A queda decorre da entrada de `_pares_marcados` e `minutos_noturnos` na composição transitiva do juiz. O registro contém também as 28 entradas adicionais de composição. `app/core/tests/test_medida_turno_do_par.py:131`.

Conferi igualdade entre o censo e os seis registros, incluindo identidades, ocorrências e candidatos amplos. `app/core/tests/test_medida_turno_do_par.py:134`, `app/core/tests/test_medida_turno_do_par.py:136`, `app/core/tests/test_medida_turno_do_par.py:222`, `app/core/tests/test_medida_turno_do_par.py:285`, `app/core/tests/test_medida_turno_do_par.py:347`.

A execução dos testes Django da catraca permanece [nao verificado]. [nao verificado]

## 5. RED-CERTO

Os casos foram escritos em `app/ponto/tests/test_intervalo_reducao_f9.py`. A fixture permite a passagem por `apurar_por_fatia`, com a régua alimentada explicitamente. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:81`.

| RED | Minutos exigidos | Resultado na base f8 |
|---|---|---|
| B1, linha 20 | Trabalhado 1.440, HE50 120, HE100 840 | `AttributeError` relatado em x_5. Minutos efetivamente obtidos [nao verificado]. |
| B2, linha 35 | Trabalhado 780, pausa realizada 30, déficit 30, HE50/100 zero | HE50 de 90 pela leitura aritmética da recomposição f8. Execução [nao verificado]. |
| B3, linha 55 | Trabalhado/base/noturno 390, déficit zero, HE50 30, HE50 noturna 30 | HE50 noturna zero pelo ancoramento bruto descrito em x_2. Execução [nao verificado]. |
| B4, linha 82 | Trabalhado 300, desconto e indenização zero, dois abertos, oráculo conserva 300 | Possibilidade de zero no oráculo, descrita em x_2. Execução [nao verificado]. |
| B5, linha 96 | Trabalhado 355, desconto zero, indenização zero, HE zero | Déficit de 60 pela fórmula f8 neste cadastro. Execução [nao verificado]. |

### Controles

- R1 determinada, anteriormente paga e pendente. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:57`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:62`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:105`.
- R2 diurna, mista, toda noturna, com cauda e dia curto. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:126`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:129`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:151`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:178`.
- Controle do split misto com 660 minutos trabalhados, 420 noturnos e HE50 de 30, integralmente diurna. `app/ponto/tests/test_intervalo_reducao_f9.py:68`.
- Controle Intermitente de 600 minutos trabalhados e HE zero. `app/ponto/tests/test_intervalo_reducao_f9.py:27`.
- Déficit batido exato e jornada longa com uma ponta. `app/ponto/tests/test_intra_tolerancia.py:19`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:210`.
- Col1023 e publicação L-084. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:267`, `app/ponto/tests/test_l084_acusa_com_dia.py:65`, `app/ponto/tests/test_l084_acusa_com_dia.py:85`.

Execução dos REDs e controles [nao verificado].

## 6. Mutantes para certificação pelo Code

Patches preparados sobre a entrega, sem aplicação na cópia. Resultado dos mutantes [nao verificado].

### D1 — retirar o excedente do Plantão

Morre `test_B1_plantao_24x48_excedente_da_oitava_hora`, pela perda dos 960 minutos de HE. `app/ponto/tests/test_intervalo_reducao_f9.py:20`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3280,4 +3280,6 @@
             extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], e)
                                if _prev_dia else duracao)
+            if not isinstance(self, Motor12x36):
+                extra = 0.0
             # A6-CURA / bug A (aval Ronald 19/09): Art. 58 par.1 CLT + Sumula 366 tambem no 12x36 -- variacao de ate
             # 10 min no dia nao e extraordinaria; passou do teto, conta INTEGRAL. Mesmo teto (TOLERANCIA_HE_MIN_DIA) que o [nao verificado]
```

### D2 — reintroduzir HE por jornada aberta

Morre `test_B2_borda_posicional_sem_he_por_jornada`, pelos 90 minutos de HE indevida. `app/ponto/tests/test_intervalo_reducao_f9.py:35`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3013,4 +3013,12 @@
                 else:
                     self._escrever_base_da_he(_portador, _base_a, _saida_base_a)
+                if _continua and not _comercial and not _portador.decisao_intervalo['conservar_main']:
+                    _financeiros = _pagos_dia + [_portador]
+                    _base_dia = sum(_trabalhado_da_base_da_he(p) for p in _financeiros)
+                    extra = _base_dia - self._limite_com_suprimido(self._jornada_do_dia(_d_a), _financeiros, _d_a)
+                    if extra > TOLERANCIA_HE_MIN_DIA:
+                        _portador.minutos_extra = extra
+                        _portador.minutos_extra_50 = min(extra, 120.0)
+                        _portador.minutos_extra_100 = max(0.0, extra - 120.0)
                 _abs[0].alertas.append(
                     'Turno aberto em %s: %d min contados dos pares fechados (juiz de turno), sem saida '
```

### D3 — ignorar a base líquida integralmente noturna

Morre `test_B3_base_liquida_noturna_inclui_toda_he`, pela perda dos 30 minutos do subconjunto noturno. `app/ponto/tests/test_intervalo_reducao_f9.py:55`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -456,6 +456,4 @@
     if total_extra <= 0:
         re

[truncado em 20000 de 25281 caracteres]

## 19/12 04:18 · sessao e47361ec3263 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code validar REDs, mutantes e suite | onde: app/colaboradores/services/drawer.py:121

## Construção entregue

- **D1.** `escala_label` e `posto_nome` conservam a consulta da escala atual. `app/colaboradores/services/drawer.py:28-38`.
- **D2.** Uma chamada a `vinculos_dos_dias` cobre toda a janela, inclusive suas extremidades. O calendário é montado quando algum vínculo escolhido tem previsão por dia. `app/colaboradores/services/drawer.py:119-136`.
- **D3.** O aviso de escala sem previsão exige vínculo válido na janela e ausência de tipos posicionáveis. `app/colaboradores/services/drawer.py:124-128`.
- **D4.** Janela, piso visual e instante único preservados. O caso de janela invertida conserva a condição original, incluindo o tratamento de mês civil pelo calendário. `app/colaboradores/services/drawer.py:24-25,106-118,135-136`, `app/colaboradores/services/calendario.py:333-342`.
- **D5.** Seis novos testes pela porta HTTP existente, além dos controles incorporados à caracterização. `app/colaboradores/tests/test_drawer_caracterizacao.py:68-103,125-250`.

Arquivos alterados:

- [drawer.py](app/colaboradores/services/drawer.py)
- [test_drawer_caracterizacao.py](app/colaboradores/tests/test_drawer_caracterizacao.py)

## RED-CERTO

Respostas da base inferidas por leitura de `drawer.py:28-30,103-127` do hash `1cce2d11c5e377bf164361cfffc323869b6d8038`. Execução dos REDs [nao verificado].

| Caso | Resposta esperada da base | Asserção da entrega |
|---|---|---|
| A — Encerrado com batidas | `cal=None` | `cal` presente e D na lista. `test_drawer_caracterizacao.py:125-135` |
| B — Encerrado sem batidas | `cal=None` | `cal` presente e D na lista. `test_drawer_caracterizacao.py:137-153` |
| C — Inativo sem fim nem geradora | `cal=None` | Controle preservado. `test_drawer_caracterizacao.py:139-145` |
| D — Ativo | Calendário presente | Caracterização preservada. `test_drawer_caracterizacao.py:73-95` |
| E — Troca para personalizado sem blocos | `cal=None`, aviso verdadeiro | Calendário presente, aviso falso. `test_drawer_caracterizacao.py:155-192` |
| F — Consulta em lote | Nenhuma chamada à autoridade | Uma chamada para cada janela completa e igualdade da contagem de consultas. `test_drawer_caracterizacao.py:216-250` |
| Personalizado histórico sem blocos | Aviso falso | Aviso verdadeiro e `cal=None`. `test_drawer_caracterizacao.py:194-201` |
| Ativo fora da janela | Calendário presente | `cal=None`, aviso falso. `test_drawer_caracterizacao.py:203-214` |

O caso E usa uma fronteira inclusiva entre os dois vínculos. Sem geradora, vence o ativo. Com a geradora histórica válida, vence o antigo. Ao encerrar a vigência antes de D, a geradora perde autoridade. Essa sequência preserva o piso visual real e exercita a precedência existente. `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`, `app/escala/alimentacao.py:281-298`.

### Janela invertida

O piso real é limitado a hoje e a janela corrente contém hoje. A inversão é, portanto, inalcançável pelas implementações atuais dessas duas funções. A compatibilidade solicitada está preservada e tem controle com piso simulado. `app/ponto/services/espelho.py:44-51`, `app/ponto/janelas.py:36-45`, `app/colaboradores/tests/test_drawer_caracterizacao.py:97-103`.

## Mutantes

Os quatro diffs abaixo passaram em `git apply --check` sobre a entrega. A morte dos mutantes durante os testes permanece [nao verificado]. [nao verificado]

**M1 — Voltar à condição do vínculo ativo.**

Devem falhar os casos A, B, E, personalizado histórico e ativo fora da janela. `app/colaboradores/tests/test_drawer_caracterizacao.py:134,152,183,201,213`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,5 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M2 — Substituir a autoridade por filtro próprio de candidatos.**

Deve falhar o caso E antes mesmo de gravar a geradora, pois o filtro encontra o vínculo antigo com blocos e abre indevidamente o calendário. `app/colaboradores/tests/test_drawer_caracterizacao.py:169-173`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,11 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        from django.db.models import Q
+        candidatos = EscalaColaborador.objects.filter(
+            colaborador=colab, data_inicio__lte=_fim,
+        ).filter(Q(ativa=True) | Q(data_fim__isnull=False)).filter(
+            Q(data_fim__isnull=True) | Q(data_fim__gte=_ini),
+        ).select_related('tipo_escala')
+        tipos = [v.tipo_escala for v in candidatos]

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M3 — Ignorar o tipo escolhido para o dia.**

Devem falhar o personalizado histórico e o controle inicial do caso E. `app/colaboradores/tests/test_drawer_caracterizacao.py:172,200`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -124,5 +124,5 @@
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

-    _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
+    _posicionavel = bool(tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
     cal = None
```

**M4 — Reintroduzir uma consulta por dia.**

Deve falhar o caso F pela contagem crescente de consultas e pela violação do contrato de chamada única. `app/colaboradores/tests/test_drawer_caracterizacao.py:248-250`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,7 +119,7 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
+        vinculos = {}
+        for i in range((_fim - _ini).days + 1):
+            vinculos.update(vinculos_dos_dias([(colab.pk, _ini + timedelta(days=i))]))
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

```

## Comandos para a sessão verificadora

Na cópia RED, preparar os testes entregues sobre o `drawer.py` da base. Executar o mesmo recorte sobre a entrega e, individualmente, sobre cada mutante. A porta de recorte está em `bin/suite.sh:25-34`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_RED/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_RED" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"

PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --only "colaboradores.tests.test_drawer_caracterizacao ponto.tests.test_e3_badge_chamado ponto.tests.test_o137_esmeril_ausencia_le_o_cadastro chamados.tests.test_e3_r3_c16_sem_banco escala.tests.test_semselo5_ativo_nao_responde_por_dia"
```

Para cada cópia com um mutante aplicado: [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_MUTANTE/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_MUTANTE" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"
```

Suite inteira da entrega, conforme `bin/suite.sh:30`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --motivo "pre-opus VINCULO-DE-HOJE-FORA-DO-CENSO"
```

## LEI-AKITA

LEI-AKITA: origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=casos a, b, e de D5, quem-mais-le=colaboradores/views.py e o parcial do drawer, juizes novos=0, padrao=juiz unico

Referências:

- Origem e consumo da autoridade — `app/colaboradores/services/drawer.py:121-136`.
- Testemunha — `app/escala/alimentacao.py:346-370`.
- Porta HTTP — `app/colaboradores/views.py:3105-3110`.
- Renderização — `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-39`.

## Verificação e limites

Validação sintática por AST concluída nos dois arquivos. `git diff --check` passou. A inspeção AST encontrou uma chamada a `timezone.now()` e uma a `vinculos_dos_dias`. `app/colaboradores/services/drawer.py:24,121`.

- Motivos efetivos dos REDs e mortes dos mutantes [nao verificado].
- Contagem efetiva das consultas HTTP. O teste mede duas janelas com a mesma presença de sete dias e calendário dispensado, isolando a mudança solicitada. `app/colaboradores/tests/test_drawer_caracterizacao.py:216-250` [nao verificado].
- Suite inteira, renderização em execução e impacto pós-cura em produção [nao verificado]. [nao verificado]
- Demais sítios do BACKLOG [nao verificado].

Django não foi executado nesta construção. A certificação permanece com o Code e o opus verificador.

## 19/12 04:16 · sessao 0d5c8a062344 · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a prontidão da competência integralmente suprimida | onde: app/folha/export.py:1227-1247

## 1. Prontidão

**O achado que faltava no dossiê é a contradição entre o previsto da folha e o previsto da prontidão.**

- Sim. Corrigir somente o abono transforma os 100% de um afastamento integral em 0%, quando existe previsto positivo e nenhuma batida. No caminho ao vivo, a derivação antiga continuaria respondendo 100%. `app/folha/export.py:1252-1256,1272-1289`
- O catálogo determina expressamente que SUPRIME retira o dia do previsto. O serviço de efeito da ausência confirma essa interpretação. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/efeito_ausencia.py:10-13`
- O fechamento já aplica essa regra ao alimentar o motor. Exclui as datas suprimidas das previstas para trabalho. `app/ponto/services/fechamento.py:930-938,966-977`
- A projeção mensal contradiz essa regra ao incluir indiscriminadamente `trabalho` e `ausencia`. Também calcula o previsto independentemente do mapa retornado pelo derivador. `app/ponto/services/fechamento.py:1319-1337,1356-1359`
- B-B21 estabelece o teto diário da cobertura pelas batidas. Seu comando disciplina quanto abonar quando existe abono. `app/docs/CORTES.md:464`, `app/ponto/services/dia_pago.py:410-419`

**Censo dos consumidores**

| Consumidor | Consequência |
|---|---|
| Tela e tooltip de prontidão | Percentual, horas, barra e cores nas faixas 100/80/50. `app/templates/ponto/_fech_linha.html:5-11` |
| Ordem padrão e paginação | Pior-primeiro, depois cegos e sem cálculo. `app/ponto/services/fechamento_lista.py:9-15,137-143` |
| Ordenação manual | Valor numérico da coluna. `app/templates/ponto/fechamento.html:264`, `app/static/js/hasner-table.js:190-209` |
| Contadores e filtros | Faixas `ok`, `p80`, `p50`, `p0`, `cego`. `app/ponto/services/fechamento_lista.py:124-129`, `app/ponto/views.py:1240-1244`, `app/templates/ponto/fechamento.html:196-200` |
| Aprovação do fechamento | Travas próprias por conta vazia, turno aberto e ausência de âncora. `app/folha/export.py:945-965`, `app/ponto/views.py:1319-1321,1528-1531` |
| Elegibilidade do TXT | Código, rescisão, férias com batida, cadastro, espelho, homologação e HE pendente. `app/folha/export.py:983-1151` |
| Simulação | `apto_folha` dos retidos contém `pct`, `cego` e `motivo`. Uma mudança isolada pode aumentar `DIFF_FOLHA`. `app/folha/management/commands/simular_folha.py:64-90,208-225` |
| Inteligência e mensageria | Prontidão por empresa mede elegíveis/total pelo `classificar_export`. `app/inteligencia/calculadores.py:208-234,269-294`, `app/api/views_mensageria.py:196,212,264` |
| Alertas de ausência | Consultam cadastro e cobertura. `app/inteligencia/management/commands/gerar_alertas.py:53-69`, `app/ponto/services/alertas_ausencia.py:49-50` |
| Cartão e espelho | Horas de abono do mensal ou da lavratura. `app/relatorios/cartao_pela_celula.py:111,133-143,176-177,424-425` |
| PDF e posição rescisória | Dias e horas de abono. `app/relatorios/pdf_espelho.py:474-485`, `app/templates/folha/_rescisao_posicao.html:33-35` |
| Contagem de dias abonados | DiaPago com `minutos_abonados > 0`. `app/ponto/services/dia_pago.py:726-738` |
| Agregações e conferência | Soma diária/mensal, comparação do gravado com lavratura e grade. `app/ponto/services/dia_pago.py:34-47,583-602,834-836`, `app/folha/porta_export.py:514-530` |
| Instrumentos de DIFF e reversão | Campo incluído nas fotos, idempotência e restauração. `app/ponto/management/commands/aplicar_09_corte_b.py:76`, `bin/r5_idempotencia_frota.py:75`, `bin/restore_relavratura_10_2026.py:29-34` |

O tique de entrada na folha consulta o veredito do export. A divergência da soma de DiaPago tem publicação própria e está fora de `falhas` da porta. Portanto, a queda isolada do percentual afeta a apresentação, a ordem e a simulação dos retidos. `app/ponto/services/fechamento_lista.py:99-114`, `app/folha/porta_export.py:713-732`

**Desenho proposto, sem migration**

- Lavrar o efeito da ausência na ata, preservando os minutos originais da grade. A ata já é JSON. `app/escala/models.py:1934-1938`
- Estender `por_dia_da_grade` para representar o previsto exigível pela folha. ABONA conserva o previsto e completa somente o descoberto. DESCONTA conserva o previsto e zera o abono. SUPRIME zera o previsto exigível e o abono. `app/ponto/services/efeito_ausencia.py:10-13`, `app/ponto/services/dia_pago.py:410-419`
- Preservar o realizado pelas batidas, limitado ao previsto original do dia. Para a prontidão, considerar apenas o realizado que cobre previsto exigível daquele mesmo dia. `app/ponto/services/dia_pago.py:417-436`
- Materializar mensal e DiaPago pelos mesmos mapas. Eliminar a soma independente do previsto mensal. `app/ponto/services/fechamento.py:1321-1337,1356,1473,1533`
- O caminho gravado usa os mapas diários lavrados. O caminho ao vivo usa os mapas produzidos pelo mesmo derivador sobre a ata. Ambos reduzem `100 × Σ(min(realizado_dia, previsto_exigível_dia) + abono_dia) / Σ(previsto_exigível_dia)`, mantendo teto 100. Desenho sustentado pelos campos existentes em `app/ponto/models.py:354-356,437-451`.

**Prova da insuficiência dos três totais mensais**, se o realizado do afastamento for preservado.

| Caso sintético | Previsto exigível | Realizado | Abono | Prontidão |
|---|---:|---:|---:|---:|
| INSS com 300 min batidos + trabalho sem batida | 660 | 300 | 0 | 0% |
| INSS sem batida + trabalho com 300 min batidos | 660 | 300 | 0 | 45% |

Os totais são idênticos e as respostas diárias diferem. Há informação suficiente na ata e nas linhas de DiaPago para resolver os dois casos sem coluna nova. `app/ponto/models.py:354-356`, `app/ponto/services/dia_pago.py:417-437`

A alteração do previsto também alcança horas previstas e saldo do cartão. Esses valores precisam entrar no DIFF. `app/relatorios/cartao_pela_celula.py:110-114,158-162`

## 2. Ata e relavra

**O efeito deve entrar pela grade e ser lavrado pelo cartório.**

- `_marcar_ausencias` já possui a ausência aprovada vencedora e seu tipo. Acrescentar o efeito proveniente dessa mesma instância. `app/escala/utils.py:1309-1345`, `app/ponto/models.py:856-857`
- `ata_do_dia` transporta a informação para a ata, seguindo o precedente de `cobertura_parcial`. Os dois ramos do cartório passam por essa função. `app/ponto/services/cartorio.py:763-806,1466,1606-1608`
- `grade_da_celula` transporta a chave lavrada. L-061 exige que o consumidor leia a resposta, e L-020 protege o DNA histórico da célula. `app/escala/services/leitor_celula.py:547-565`, `app/docs/LEIS.md:71,97`
- Consultar o catálogo vigente durante a leitura permitiria que uma edição de tipo mudasse retroativamente a interpretação da ata. A edição atualmente grava o tipo e invalida o cache do catálogo. `app/ponto/services/ausencia.py:1974-1987`, `app/ponto/models.py:1281-1284`

**Portas existentes**

- Julgamento da ata tem duas entradas, `julgar_celula` unitário e `julgar_colab` em lote. A entrada unitária delega à segunda. `app/ponto/services/cartorio.py:2397-2399,2482-2485`
- A escrita converge na porta de lavra e carimbo da célula. `app/ponto/services/cartorio.py:1516,2183,2212`, `app/ponto/portas/celula.py:1817-1838`
- Para DiaPago existem duas portas, `lavrar` e `retratar_exportada`. Nas abertas utiliza-se o recálculo normal, que alimenta a primeira. `app/ponto/services/dia_pago.py:160,440-458`, `app/ponto/services/fechamento.py:1473,1533`

**Passivo das atas abertas**

Usar a versão de regra do cartório dentro do horizonte de L-124. O lote já rejulga quando a impressão muda. `app/ponto/services/cartorio.py:284-303,500-529,1656-1659`, `app/docs/LEIS.md:147`

O comando `processar_cartorio --forcar` também existe, porém seu universo atual abrange todas as células passadas da empresa. A relavra desta obra precisa respeitar o horizonte autorizado. `app/ponto/management/commands/processar_cartorio.py:25-29,50-70`, `app/docs/CORTES.md:549`

Incluir o efeito entre os insumos da impressão, dentro da versão aplicável. Atualmente a assinatura recebe o status da ausência e a cobertura parcial. `app/ponto/services/cartorio.py:500-514,1631-1637`

Para ata legada sem a chave, a resposta deve conservar a derivação histórica. Exemplo, ausência com previsto 660 e realizado 300 continua retornando abono 360 até sua relavra autorizada. `app/ponto/services/dia_pago.py:428-437`, `app/docs/LEIS.md:147`

## 3. DESCONTA

**Sim, um tipo DESCONTA criado pela tela abona hoje.**

A tela permite efeito DESCONTA e código próprio. A grade identifica como falta somente o código literal `falta`. Qualquer outro código aprovado entra como `ausencia`. `app/ponto/views_tipos_ausencia.py:64-94`, `app/escala/utils.py:1332-1345`

Consequentemente, os outros DESCONTA recebem o saldo descoberto como abono. Simultaneamente, o TXT consulta os tipos que descontam pelo catálogo. `app/ponto/services/dia_pago.py:430-431`, `app/folha/export.py:169-181`

Há uma segunda assimetria, pois `falta` literal fica fora do universo atual de previsto da projeção, embora a regra determine que DESCONTA conserve o previsto. A bateria deve cobrir ambos os códigos. `app/ponto/services/dia_pago.py:422-423`, `app/ponto/services/efeito_ausencia.py:13`

## 4. Exportada 09

- `retratar_exportada` retorna `barrado_pela_guarda=True` antes de chamar o derivador, quando a empresa está protegida pela guarda vigente da 09. `app/ponto/services/dia_pago.py:481-497`, `app/ponto/services/fechamento.py:39-45,1932-1944`
- `_gravado_x_grade` lê diretamente o derivador. Retorna verdadeiro quando a soma diária coincide com a grade e o escalar mensal diverge. Uma alteração retroativa da derivação pode trocar a classificação dessa divergência. `app/folha/porta_export.py:128-151,522-530`
- É possível preservar a resposta histórica por construção. A chave ausente mantém a derivação legada e a nova chave nasce somente no horizonte aplicável. O recorte usa a versão existente do cartório. `app/ponto/services/cartorio.py:284-303`, `app/docs/CORTES.md:549`
- L-113 protege a versão anterior do TXT, e L-124 preserva a foto até o ato correspondente. A guarda específica da 09 permanece declarada. `app/docs/LEIS.md:147,160`, `app/ponto/services/fechamento.py:39-45`

Quantidade de atas, minutos e divergências efetivamente preservados na 09 **[nao verificado]**.

## 5. Dinheiro no TXT

**Zero rubricas consomem `minutos_abonados` diretamente.** Censo do emissor único:

- HE50, HE100 normal, HE100 feriado e folga trabalhada. `app/folha/export.py:437-460`
- Adicional noturno e intrajornada. `app/folha/export.py:461-462`
- 8069, atraso mais saída antecipada. `app/folha/export.py:400-416,465-466`
- Falta, datas de ausência aprovada cujo efeito é DESCONTA. `app/folha/export.py:179-181,851-855`
- A autoridade auxiliar da 8932 consulta os tipos ABONA do catálogo. O montador atual emite os eventos-hora e o bloco de falta. `app/folha/export.py:193-206,843-857`

O próprio DiaPago identifica os três campos como campos de grade. `app/ponto/services/dia_pago.py:46-47`

A identidade efetiva do TXT antes/depois e o impacto indireto sobre elegibilidade **[nao verificado]**.

## 6. Contrato para o construtor

**Arquivos de construção propostos**

- `app/escala/utils.py:1310` — transportar efeito.
- `app/ponto/services/cartorio.py:500,763,1466,1606` — impressão, horizonte e ata.
- `app/escala/services/leitor_celula.py:547` — leitura da chave.
- `app/ponto/services/dia_pago.py:399` — derivação única.
- `app/ponto/services/fechamento.py:1319` — materialização pelo mesmo mapa.
- `app/folha/export.py:1201` — prontidão pelos mapas.
- `app/templates/ponto/_fech_linha.html:5-11` — motivo correspondente à decisão de lei.

**Casos RED propostos** — jornadas de 660 min, salvo indicação. Valores sintéticos pela regra do catálogo, B-B21 e teto diário. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/dia_pago.py:410-419`

| Caso | Previsto exigível | Realizado | Abono | Prontidão |
|---|---:|---:|---:|---:|
| ABONA, nenhuma batida | 660 | 0 | 660 | 100% |
| ABONA, 300 min batidos | 660 | 300 | 360 | 100% |
| ABONA, jornada cumprida | 660 | 660 | 0 | 100% |
| DESCONTA cadastrado, nenhuma batida | 660 | 0 | 0 | 0% |
| Falta literal, nenhuma batida | 660 | 0 | 0 | 0% |
| INSS integral | 0 | 0 | 0 | A decidir |
| INSS integral, 300 min batidos | 0 | 300 | 0 | A decidir |
| INSS integral + trabalho cumprido | 660 | 660 | 0 | 100% |
| INSS com 300 min batidos + trabalho sem batida | 660 | 300 | 0 | 0% |
| Ausência pendente/rejeitada, nenhuma batida | 660 | 0 | 0 | 0% |
| Folga, ABONA aprovado | 0 | 0 | 0 | Sem régua |
| Ata legada de ausência, 300 min batidos | 660 | 300 | 360 | 100% |

Acrescentar igualdade gravado/ao vivo, ausência de transferência de excedente entre dias, idempotência da relavra e preservação da ata legada e do TXT exportado. `app/docs/LEIS.md:138,147,160`

**Pergunta de lei — 1**

Quando todos os dias previstos são SUPRIME, a competência tem **0 minutos exigíveis e 0 abonados**. A prontidão deve mostrar percentual indefinido, com motivo próprio de afastamento integral, ou 100% por competência resolvida?

Candidatas conferidas:

- Catálogo e serviço de efeito determinam a supressão do previsto, deixando indefinida a apresentação do percentual. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/efeito_ausencia.py:10-13`
- L-024 determina a fonte única do previsto. `app/docs/LEIS.md:75`
- L-089 restringe o efeito aos dias de trabalho. `app/docs/LEIS.md:123`
- B-B21 determina a cobertura pelas batidas. `app/docs/CORTES.md:464`
- A prontidão atual trata denominador zero como rescisão ou sem escala. O afastamento integral é uma terceira causa, com escala conhecida. `app/folha/export.py:1227-1247`

Proposta para a resposta de lei: percentual indefinido com motivo de afastamento integral. O denominador é zero e existe resposta do cadastro.

Nenhum arquivo alterado. Execução da bateria, hash Git e impacto em produção **[nao verificado]**.

## 19/12 04:07 · sessao efdf5734ad50 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 28 | proximo: ABONO-LE-O-CATALOGO | onde: app/ponto/services/dia_pago.py:430

## 1. Peneira das dívidas

**ABONO-LE-O-CATALOGO passa nas três perguntas da ENTRADA-DE-OBRA.** Existe erro de cálculo demonstrável, o alcance supera dez colaboradores por competência e a correção cabe na cadeia de alimentação existente. `app/docs/BACKLOG.md:2311`, `app/ponto/services/dia_pago.py:421-437`, `CLAUDE.md:233-238`.

Convenções da tabela:

- Números apresentados como **colabs/dias**, por competência de 2026, salvo janeiro de 2027.
- `EE` representa o campo `exportada_errada` da sonda. `?` significa **[nao verificado]**.
- `A*` indica competência aberta para efeitos de cálculo pelo corte de 17/12. `G*` indica setembro protegido por esse corte. O estado efetivo da exportação por empresa depende de `competencia_entregue`. `app/docs/CORTES.md:725`, `app/folha/export.py:668-707`.
- As referências aos anexos contam a primeira linha `sonda_leitura` como linha 1. Os IDs foram conferidos diretamente no BACKLOG.

| ID e BACKLOG | Medida por competência | Dinheiro / EE | Competência | Balde | Razão |
|---|---|---|---|---|---|
| APP-MENSAGENS-MSG-0 — `app/docs/BACKLOG.md:2693` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Zero divergência de cobrança no recorte. `x_2_medidas_d1.txt:3-4` |
| ABSOLVIDA-PELA-FOLGA — `app/docs/BACKLOG.md:2725` | 07: 0/0 · 08: 11/13 · 09: 15/18 · 10: 14/14 · 11: 16/16 · 12: 2/2 | ? | 07–08 ? · 09 G* · 10–12 A* | OBRA | 63 dias reconhecíveis pelo turno. Outros 493 casos sem prova ficam fora dessa contagem. `x_2_medidas_d1.txt:5-10` |
| REGULARIZAR-TRAVA-PELO-DIA — `app/docs/BACKLOG.md:2606` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Zero itens confirmados atingidos pela guarda atual. `x_2_medidas_d1.txt:11-12` |
| FERIADO-NASCER-ACHADOS-V1 — `app/docs/BACKLOG.md:2239` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Exposição medida zerada. `x_2_medidas_d1.txt:13-14` |
| DATA-EVENTO-CRU — `app/docs/BACKLOG.md:2708` | 11: 1/1 · 12: 0/0 | ? | A* | ADMIN | Caso isolado. A autoridade do dia do turno já existe. `x_2_medidas_d1.txt:15-16`, `app/chamados/juizes.py:346-350` |
| O70 — `app/docs/BACKLOG.md:1553` | 08, 09, 11 e 12: 0/0 | ? | 08 ? · 09 G* · 11–12 A* | FECHA POR ZERO | Zero célula sem geradora com vínculo no recorte. `x_2_medidas_d1.txt:17-20` |
| PAR-NAO-ADJACENTE — `app/docs/BACKLOG.md:1369` | 08: 13/14 · 09: 3/4 · 10: 3/4 · 11: 3/3 · 12: 0/0 | Dinheiro ? · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | OBRA | 25 papéis de par omitidos. A restrição por adjacência persiste. `x_3_medidas_d2.txt:3-24`, `app/escala/utils.py:476-485` |
| ABONO-LE-O-CATALOGO — `app/docs/BACKLOG.md:2311` | 08: 14/149 · 09: 5/66 · 10: 17/273 · 11: 16/253 · 12: 16/243 | 676.495 min medidos · R$ ? · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | **OBRA** | Ausência que SUPRIME entra na derivação do abono. `x_3_medidas_d2.txt:4-25`, `app/ponto/services/dia_pago.py:430-431` |
| BUG-8792 — `app/docs/BACKLOG.md:1402` | 08: 0/0 · 09: 5/8 · 10–12: 0/0 | FN/FP zero · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | ADMIN | Resíduo abaixo do piso. O leitor cru ainda existe. `x_3_medidas_d2.txt:5-26`, `app/folha/export.py:169-181` |
| LASTRO-FILA-PREVERIF-C11 — `app/docs/BACKLOG.md:2832` | 09: 132/380 · 10: 100/246 · 11: 124/303 · 12: 93/148 | ? · EE não em 10–12 | 09 G* · 10–12 A* | OBRA | A medição alcança a mesma causa do LASTRO, fallback de faixa. Os demais achados C11 ainda carecem de medida própria. `x_3_medidas_d2.txt:6-23`, `app/ponto/precedencia.py:52-79` |
| REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO — `app/docs/BACKLOG.md:2235` | 09 e 10: 0/0 · 11: 2/54 · 12: 3/31 | ? · EE não em 10–12 | 09 G* · 10–12 A* | ADMIN | Exposição em até cinco colaboradores somados nas duas competências. `x_3_medidas_d2.txt:10-28`, `app/ponto/portas/celula.py:333-356` |
| FERIADO-L097-FILA-OPUS-FINAL — `app/docs/BACKLOG.md:2702` | 10: 12/42 · 11: 5/6 · 12: 14/35 | FN/FP zero · EE não | A* | AVISO | A recusa sistêmica revogada é considerada intencionalmente pelo motor. `x_3_medidas_d2.txt:15-27`, `app/ponto/motor_calculo_v2.py:1584-1590` |
| H12H06-B-FILA-OPUS — `app/docs/BACKLOG.md:2799` | 05, 06, 11, 12: 0/0 · 01/27: 69/2139 | ? · EE não | 05–06 ? · 11–12 A* · 01/27 ? | AVISO | A projeção futura é contemplada expressamente pelo código e pelo teste. `x_4_medidas_d3.txt:3-24`, `app/ponto/services/ausencia.py:181-208`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:419-424` |
| O67b — `app/docs/BACKLOG.md:1549` | 08: 3/4 · 09: 25/69 · 10: 17/34 · 11: 19/40 · 12: 20/50 | Abono zero nos casos medidos · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | AVISO | Item 9, rótulo de abonado em folga. O cálculo usa o previsto, que é zero nesse caso. `x_4_medidas_d3.txt:5-22`, `app/ponto/services/dia_pago.py:422-435`, `app/ponto/services/dia_decidido.py:526-555` |
| VINCULO-DE-HOJE-FORA-DO-CENSO — `app/docs/BACKLOG.md:1941` | 09 e 10: 0/0, zero examinados · 11: 89/1626 · 12: 33/426 | ? · EE não | 09 G* · 10–12 A* | **OBRA** | O drawer exclui vínculos históricos válidos pela seleção do vínculo ativo. `x_4_medidas_d3.txt:7-23`, `app/colaboradores/services/drawer.py:28-30`, `:100-127` |
| [nome]-PRECEDENCIA-FERIADO-EDITADA — `app/docs/BACKLOG.md:2193` | 11: 8/13 · 12: 2/2 | ? · EE não | A* | ADMIN | FP do filtro 6 em novembro e zero em dezembro. `x_4_medidas_d3.txt:10-17`, `app/ponto/precedencia.py:369-383` |
| LASTRO-FAIXA-SEM-DEFAULT — `app/docs/BACKLOG.md:2254` | 11: 124/304 · 12: 93/148 | ? · EE não | A* | OBRA | 17 tipos ativos sem faixa, com fallback. Cura estrutural já pertencente ao LASTRO. `x_4_medidas_d3.txt:11-18`, `app/ponto/precedencia.py:52-79` |
| FAIXA-NO-CADASTRO — `app/docs/BACKLOG.md:2830` | 11: 124/304 · 12: 93/148 | ? · EE não | A* | ADMIN | Mesma população da 2254. Cadastro absorvido pela causa existente, sem duplicar a medida. `x_4_medidas_d3.txt:12-19` |
| TIPO-ATA-12-CHAVES-B — `app/docs/BACKLOG.md:2844` | 11: 517/7989 · 12: 518/7012 | ? · EE não | A* | FALTA MEDIR | Muito estoque sem instante explícito. O leitor consegue derivar o instante relativo aos marcos, faltando medir respostas efetivamente erradas. `x_4_medidas_d3.txt:13-20`, `app/ponto/juiz_batida.py:89-119` |
| MODO-COMUM-PASSE-LIVRE-PELO-DIA — `app/docs/BACKLOG.md:2091` | 10: 0/0 · 11: 1/3 · 12: 1/10 | ? | A* | ADMIN | Resíduo pequeno. Os indeterminados carecem de prova adicional. `x_5_medidas_d4.txt:18-36`, `app/core/constants.py:13-18` |
| REG-EXTERNA-FATO-DE-CHAO — `app/docs/BACKLOG.md:2135` | 05–07: 0/0 · 08: 2/2 · 09–12: 0/0 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Dois casos para a porta existente e lista DP. `x_5_medidas_d4.txt:3-37`, `app/chamados/services/regularizacao_ext.py:67-73` |
| E1-PREVISAO-24H — `app/docs/BACKLOG.md:2151` | 05–07: 0/0 · 08: 1/15 · 09: 1/6 · 10: 1/15 · 11: 1/16 · 12: 1/15 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Validação no cadastro do tipo de escala. `x_5_medidas_d4.txt:4-38`, `app/escala/models.py:356-361` |
| E1-INTERMITENTE-PAR-LONGO — `app/docs/BACKLOG.md:2155` | 10–12: 0/0 | ? | A* | FECHA POR ZERO | Zero par fechado fora da regra medida. `x_5_medidas_d4.txt:21-39` |
| MESA-VALIDA-SEM-BATIDA — `app/docs/BACKLOG.md:2163` | 10: 38/88 · 11: 25/46 · 12: 5/5 | ? | A* | AVISO | O escritor atual exige prova da materialização e desfaz a tentativa recusada. Resta etiqueta enganosa no estoque. Dano do escritor atual [nao verificado]. `x_5_medidas_d4.txt:22-40`, `app/chamados/services/materializacao.py:2185-2206`, `:948-976` |
| FDS-C6-ESC12-SAIDA-NA-PAUSA — `app/docs/BACKLOG.md:2358` | 10 e 11: 0/0 · 12: 1/1 | ? | A* | ADMIN | Um caso residual, no pareador ocupado. `x_5_medidas_d4.txt:23-41`, `app/ponto/turnos.py:1217-1237` |
| INVENTARIO-CLASSES-SEM-OBRA-T2 — `app/docs/BACKLOG.md:2405` | 10: 13/30 · 11: 12/32 · 12: 18/45 | ? | A* | AVISO | AUS-03 é classificação de atestado em folga, com apuração pelos dias previstos. ESC-12 ADMIN. CMP-14 FALTA MEDIR. `x_5_medidas_d4.txt:24-42`, `app/docs/LEIS.md:185`, `app/ponto/motor_calculo_v2.py:2888-2915` |
| E4D-CONTRATO-ATO-FUTURO — `app/docs/BACKLOG.md:2416` | 10–12: 0/0 | ? | A* | FECHA POR ZERO | Zero divergência da leitura da tarefa. `x_5_medidas_d4.txt:25-43` |
| E4B-FILA-OPUS-C14 — `app/docs/BACKLOG.md:2596` | 05–09: 0/0 · 10: 1/1 · 11–12: 0/0 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Uma âncora aberta e zero limbo sem exportada. `x_5_medidas_d4.txt:5-44`, `app/chamados/services/disputa_emissao.py:2124-2174` |

Os demais IDs destinados a MEDIR em x_1, sem resultado em x_2 a x_5, permanecem **FALTA MEDIR**.

## 2. Arquivos e cruzamento com as obras em voo

Confirmei todos os caminhos ocupados fornecidos.

| Raia | Caminhos confirmados |
|---|---|
| INTERVALO | `app/ponto/motor_calculo_v2.py:30`, `app/ponto/juiz_batida.py:75`, `app/ponto/calculador/nucleo.py:28`, `app/ponto/calculador/periodo.py:187`, `app/ponto/calculador/alimentacao.py:35`, `app/ponto/calculador/regras.py:39` |
| MOTOR | `app/ponto/turnos.py:46` |
| LASTRO | `app/ponto/precedencia.py:72`, `app/ponto/services/ausencia.py:59`, `app/ponto/services/vigia_ausencia.py:46` |
| APP | `app/chamados/reconciliador.py:84`, `app/ponto/services/justificativa.py:16`, `app/ponto/views.py:44`, `app/api/views.py:17` |
| BO-ROTULO | `app/ponto/services/esmeril_espelho.py:31` |
| COMPETENCIA | `app/ponto/services/fechamento.py:57` |

| Obra | Arquivos da cura | Cruzamento |
|---|---|---|
| ABONO-LE-O-CATALOGO | `escala/utils.py:1304-1345`, `ponto/services/cartorio.py:763-808`, `escala/services/leitor_celula.py:547-576`, `ponto/services/dia_pago.py:421-437`, `folha/export.py:1271-1290`, sob `app/` | Livre perante os caminhos ocupados informados. |
| VINCULO-DE-HOJE-FORA-DO-CENSO | `app/colaboradores/services/drawer.py:100-127`, `app/colaboradores/tests/test_drawer_caracterizacao.py:63-86` | Livre na fatia medida do drawer. |
| PAR-NAO-ADJACENTE | `app/escala/utils.py:476-485`, `app/escala/tests/test_montador_realizado_pela_autoridade.py:24` | Compartilha `escala/utils.py` com ABONO. |
| ABSOLVIDA-PELA-FOLGA | `app/chamados/services/fio.py:1313`, `app/chamados/reconciliador.py:829-858` | APP. |
| LASTRO-FAIXA-SEM-DEFAULT e medida correspondente de LASTRO-FILA-PREVERIF-C11 | `app/ponto/precedencia.py:52-79`, `app/ponto/services/ausencia.py:1974-1987` | LASTRO. |

Interseções adicionais com diffs em andamento fora dos caminhos informados **[nao verificado]**.

## 3. Ordem das obras livres

1. **ABONO-LE-O-CATALOGO.** 984 dias e 676.495 minutos medidos. Prioridade pelo erro em campo de dinheiro da lavratura. `x_3_medidas_d2.txt:4-25`, `app/ponto/services/dia_pago.py:40-41`.
2. **VINCULO-DE-HOJE-FORA-DO-CENSO.** 2.052 dias excluídos do drawer em novembro e dezembro. Maior alcance visual medido. `x_4_medidas_d3.txt:16-23`, `app/colaboradores/services/drawer.py:100-127`.

PAR-NAO-ADJACENTE fica imediatamente atrás do ABONO pelo arquivo comum. Tem 25 dias medidos. `x_3_medidas_d2.txt:3-24`, `app/escala/utils.py:476-485`.

### Dossiê 1 — ABONO-LE-O-CATALOGO

**Já faz?** Parcialmente. A autoridade do catálogo distingue ABONA, DESCONTA e SUPRIME. A derivação da grade soma abono sem consultar esse efeito e a prontidão repete a derivação. `app/ponto/catalogo/ausencias.py:293-310`, `app/ponto/services/dia_pago.py:430-431`, `app/folha/export.py:1276-1277`.

**Contrato de entrada**

Dia, previsto, realizado, ausência aprovada que cobre a folha e seu efeito pelo catálogo existente. O efeito acompanha a grade e a ata até o leitor. O universo do previsto e a cobertura pelas batidas seguem a regra existente. `app/ponto/turnos.py:2599-2609`, `:2867-2890`, `app/ponto/services/fechamento.py:1288-1291`, `app/ponto/services/dia_pago.py:399-437`.

**Censo da derivação e dos campos atingidos**

| Responsabilidade | Sítio |
|---|---|
| Cadastro e autoridade do efeito | `app/ponto/services/ausencia.py:1974`, `app/ponto/catalogo/ausencias.py:293` |
| Cobertura folha e montagem da grade | `app/ponto/turnos.py:2867-2890`, `app/escala/utils.py:1304-1345` |
| Escritor da ata e porta da célula | `app/ponto/services/cartorio.py:763-808`, `:1466`, `:2212`, `app/ponto/portas/celula.py:1817-1839` |
| Leitura da grade | `app/escala/services/leitor_celula.py:487-576`, `app/folha/export.py:329-339` |
| Derivação | `app/ponto/services/dia_pago.py:399-437` |
| Três chamadores diretos da derivação | `app/ponto/services/fechamento.py:1334`, `app/ponto/services/dia_pago.py:497`, `app/folha/porta_export.py:145` |
| Derivação paralela a absorver | `app/folha/export.py:1271-1290` |
| Escrita mensal e diária | `app/ponto/services/fechamento.py:1335`, `:1441`, `:1473`, `:1533`, `app/ponto/services/dia_pago.py:319-321`, `:509-572` |
| Leitores dos campos | `app/relatorios/cartao_pela_celula.py:111`, `:142`, `:176`, `:424-425`, `app/relatorios/pdf_espelho.py:476-477`, `app/folha/export.py:1254`, `app/ponto/services/fechamento_lista.py:62`, `:97` |
| Conferência e retrato | `app/folha/porta_export.py:145`, `:524`, `app/ponto/portas/regen_exportada.py:302`, `app/ponto/services/dia_pago.py:738` |

**Leis herdadas.** L-002, L-061, L-089, L-095, L-099, L-110, L-124 e B-B21, que limita o abono à parte do previsto descoberta pelas batidas. `app/docs/LEIS.md:60`, `:97`, `:123-124`, `:115`, `:138`, `:147`, `app/ponto/services/dia_pago.py:410-419`.

**Matriz de casos pela regra**

Exemplos sintéticos para a bateria, com jornada prevista de 660 minutos nos dias de trabalho.

| Cadastro | Batidas | Resposta esperada |
|---|---|---|
| Atestado aprovado, ABONA | Nenhuma | Abono 660 min. |
| Atestado aprovado, ABONA | 07h–12h | Realizado 300 min, abono 360 min. |
| Atestado aprovado, ABONA | Previsto integral cumprido | Abono zero. |
| INSS, SUPRIME | Nenhuma | Abono zero. |
| INSS, SUPRIME | 07h–12h | Realizado 300 min, abono zero. |
| Ausência DESCONTA | Nenhuma | Abono zero, efeito pelo catálogo. |
| Atestado pendente ou rejeitado | Nenhuma | Zero cobertura de folha por essa ausência. |
| Folga, previsto zero | Nenhuma | Abono zero. |
| Ata legada sem efeito registrado | Batidas históricas | Preservar foto e usar a relavra existente quando autorizada. |

Fontes da matriz: `app/ponto/services/dia_pago.py:410-437`, `:440-495`, `app/ponto/catalogo/ausencias.py:89-94`, `app/ponto/turnos.py:2599-2609`.

**Arquivos da construção.** Os cinco arquivos indicados na seção 2, conferência do contrato em `app/folha/porta_export.py:128-150` e testes existentes `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:46`, `app/ponto/tests/test_retrato_exportada.py:43`.

**Pronto.** Bateria pela regra, DIFF por dia e rubrica nas abertas, foto guardada preservada. Alteração efetiva do TXT **[nao verificado]**. `app/docs/LEIS.md:127`, `:159`.

**Perguntas de lei — 0. Juízes novos — 0.** O efeito já tem autoridade escrita. `app/ponto/catalogo/ausencias.py:293-310`, `app/docs/BACKLOG.md:2311`.

### Dossiê 2 — VINCULO-DE-HOJE-FORA-DO-CENSO

**Já faz?** A autoridade do vínculo por dia existe. O drawer condiciona a renderização do período à escala ativa atual, escondendo dias de vínculos históricos válidos. `app/escala/alimentacao.py:240-299`, `app/colaboradores/services/drawer.py:28-30`, `:100-127`.

A obra cabe na **fatia medida do drawer**. O impacto dos demais sítios mencionados no BACKLOG permanece [nao verificado]. `app/docs/BACKLOG.md:1941`, `x_4_medidas_d3.txt:7-23`.

**Censo fechado da fatia**

| Responsabilidade | Sítio |
|---|---|
| Entrada HTTP | `app/colaboradores/urls.py:86`, `app/colaboradores/views.py:3105-3110` |
| Seleção atual e montagem do contexto | `app/colaboradores/services/drawer.py:28-39`, `:61-68`, `:100-127`, `:143-165` |
| Autoridade existente | `app/escala/alimentacao.py:280-299`, `:346-370` |
| Consumidor do calendário | `app/colaboradores/services/calendario.py:350-360`, `:431-470` |
| Seleção diária | `app/ponto/precedencia.py:316-349` |
| Escritores das fontes | `app/colaboradores/services/vinculo.py:608`, `:854`, `app/ponto/portas/celula.py:346-352` |
| Renderização | `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7`, `:31-39` |

O escritor da projeção é o próprio `contexto_drawer`, que entrega seu contexto à view. `app/colaboradores/services/drawer.py:143-165`, `app/colaboradores/views.py:3110`.

**Leis herdadas.** L-002, L-021, L-099, L-110 e O69. A autoridade é o vínculo do dia e a geradora da célula. `app/docs/LEIS.md:60`, `:72`, `:124`, `:138`, `app/docs/BACKLOG.md:1552`.

**Contrato de entrada.** Colaborador, janela da empresa, data de referência, vínculos que cobrem cada dia e célula geradora. A consulta em lote existente entrega os vínculos diários. `app/escala/alimentacao.py:213-223`, `:346-370`.

**Matriz de casos pela regra**

| Cadastro | Batidas | Resposta esperada |
|---|---|---|
| 12x36 vigente, previsto 07h–19h | E07/S19 | Dia visível pelo vínculo vigente. |
| Vínculo encerrado hoje, válido durante D | E07/S19 em D | D histórico visível pelo vínculo de D. |
| Mesmo vínculo histórico válido | Nenhuma | D visível, estado pela autoridade existente. |
| Vínculo inativo sem fim declarado e sem geradora válida | Nenhuma | Ausência de vínculo válido, lista de cadastro. |
| Vínculo novo ativo e geradora histórica válida em D | E07/S19 em D | Geradora histórica selecionada em D. |
| Geradora fora da vigência declarada | Nenhuma | Autoridade retorna ausência de vínculo válido. |

Fonte da matriz: `app/escala/alimentacao.py:240-299`, `app/ponto/precedencia.py:316-349`.

**Arquivos da construção.** `app/colaboradores/services/drawer.py:100-127` e `app/colaboradores/tests/test_drawer_caracterizacao.py:63-86`.

**Perguntas de lei — 0. Juízes novos — 0.** A cura usa o seletor diário existente. `app/escala/alimentacao.py:346-370`.

---

**Decisão de despacho:** liberar **ABONO-LE-O-CATALOGO** para a vaga disponível. Manter **VINCULO-DE-HOJE-FORA-DO-CENSO**, na fatia do drawer, como próxima obra independente.

Leitura realizada sem alteração de arquivos. Hash Git da cópia [nao verificado].

## 19/12 04:04 · sessao 3cdc8e8252ae · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado 1 | proximo: continuar, selar a decisão de costura sob a trava existente | onde: app/chamados/reconciliador.py:1031

**DECIDIDO PELA LEI — PRINCIPIO e L-081: continuar | contestavel.** A brecha antecede a obra, mas está no caminho diretamente alterado pela D1. Existem produtores de produção para o renascimento indevido. `CLAUDE.md:158-170`, `app/docs/LEIS.md:110`, `app/chamados/reconciliador.py:1031-1033,1105-1137`.

## 1. O bloqueio de x_1 se confirma?

**Sim, por leitura estática, com uma ressalva importante no primeiro passo.**

| Passo | Porta de produção |
|---|---|
| 1. B e T vivos, pergunta órfã de intervalo | C2 produz B. O alertador produz T pela sua chave própria. `gerar_perguntas_disputa` cria a pergunta sem destino quando o derivador não resolve a ambiguidade. `app/chamados/reconciliador.py:1125-1137`, `app/ponto/management/commands/processar_alertas_turno.py:335-354`, `app/chamados/services/disputa_emissao.py:230-248,426-479`. |
| 2. C2 lê B vivo | O encerramento de outro filho pode disparar o reconciliador por `on_commit`, sem a trava anterior retida. O C2 fixa `_costura_no_vivo=True`. `app/chamados/signals.py:383-403`, `app/chamados/reconciliador.py:1031-1032,1784-1785,1903-1911,2001-2004`. |
| 3. Outra transação encerra B | O cartório fecha pela porta `reconciliar`, inclusive quando todo o fio está carimbado como duplicata. C8 preserva T, o mais novo. `app/ponto/services/cartorio.py:1957-1984`, `app/chamados/models.py:841-854`, `app/docs/CORTES.md:528`. |
| 4. C2 usa a decisão antiga | A c9 dispensa a consulta D1 para costura. `abrir` toma a trava, encontra B encerrado pela mesma chave e solicita seu renascimento. `app/chamados/reconciliador.py:1105-1137`, `app/chamados/models.py:998-1024`. |
| 5. B renasce | B emitido pelo C2 pode ter marcos nomeados sem `entrada_timestamp`. O juiz de irmão vivo devolve `None`. Com os demais vetos satisfeitos, `reabrir` grava a transição para vivo. `app/chamados/reconciliador.py:880-898`, `app/chamados/juizes.py:2495-2502,2550-2552`, `app/chamados/models.py:1105-1126,1452-1464,1544-1547`. |

### Guardas que restringem o contraexemplo

- **Desempate pelo turno.** O alertador grava `entrada_timestamp`. Se T corresponde à única entrada efetivamente aberta, o derivador escolhe T e sequer chega ao C2. O contraexemplo exige ausência desse desempate. Um turno fisicamente encerrado, com intervalo faltante e T ainda vivo, é compatível com as portas existentes. `app/ponto/management/commands/processar_alertas_turno.py:335-354`, `app/chamados/services/disputa_emissao.py:138-167`, `app/chamados/models.py:831-854`.
- **Trava anterior.** A emissão imediata da pergunta já possui a trava de Colaborador. O contraexemplo concorrente precisa de um chamador como o callback após commit. `app/chamados/services/disputa_emissao.py:490-504,704-720`, `app/chamados/signals.py:397-403`.
- **Costura posterior.** A porta relê o estado do destino e recusa pendurar pergunta viva em chamado terminal de competência aberta. Essa guarda pode impedir a costura depois de um novo fechamento de B. `app/chamados/services/fio.py:1033-1069`.

Execução integral do intercalamento em PostgreSQL e ocorrência real em produção [nao verificado].

## 2. MAIN, regressão ou resíduo?

**Brecha anterior, no caminho da fatia.** Pelo diff inteiro x_3, a MAIN já fazia a leitura de `_ex` antes da trava de `abrir`. Também permitia renascer B na presença de T, mesmo sequencialmente, pois ainda não existia o veto D1. `app/chamados/reconciliador.py:1028-1033,1105-1137`, `app/chamados/models.py:998-1024`.

A c8 fechou a corrida do nascimento concorrente. A c9 recuperou o custo da costura, deixando a classificação antiga autorizar o renascimento. O defeito antecede ambas as voltas, mas demonstra cumprimento incompleto da entrega D1 da própria obra. `app/chamados/reconciliador.py:1031-1033,1105-1125`.

O PRINCIPIO manda bloquear bug provado no caminho da fatia e entrega obrigatória incompleta. O destino de saldo exige demonstrar ausência de produtor pertinente. As portas acima existem. A dúvida restante também bloqueia. `CLAUDE.md:163-170`.

A cura cabe na origem e no padrão já autorizado da obra, sem novo juiz. Redesenhar seria desproporcional. `app/docs/LEIS.md:59,110`, `app/docs/BACKLOG.md:2693`.

## 3. QUANTO AFETA

| Efeito | Limite demonstrável |
|---|---|
| Celular | B renascido representa até **uma cobrança adicional por execução**, reutilizando o mesmo PK. Pode aparecer novamente ao colaborador e receber a pergunta órfã. `app/chamados/models.py:1020-1024,1544-1558`, `app/api/views.py:986-1013`. |
| Dinheiro | A transição grava estado, carimbos e trilha. O receiver pode provocar lavra e recálculo mensal. Alteração de minutos ou valores [nao verificado]. `app/chamados/models.py:261-286,330-337`, `app/chamados/signals.py:216-241`, `app/ponto/portas/celula.py:1557-1577`. |
| Exportada | O contraexemplo de intervalo exige competência aberta pela cerca existente. Os motivos C1 anteriores têm alcance distinto. `app/chamados/reconciliador.py:926-948,1003,1035-1042,1101-1102`, `app/docs/LEIS.md:160-161`. |

### Contagem necessária, somente leitura

Aproveitar o leitor existente `trocas_de_estado_em_loop` e as trilhas já gravadas. `app/chamados/services/vigia_loop.py:20-58`.

Contar os episódios que satisfaçam conjuntamente:

1. B, `batida_ausente`, passou de vivo a encerrado por `fechamento_por_dedup`, identificando T como sobrevivente. `app/chamados/models.py:748-751,849-854`.
2. A próxima transição de B foi de encerrado para vivo, enquanto T continuava vivo, pelo mesmo dia forte. `app/chamados/models.py:327-337`, `app/chamados/juizes.py:2505-2521`.
3. Não houve fato novo entre os dois atos, consultando a mesma autoridade utilizada pelo vigia de loops. `app/chamados/services/vigia_loop.py:20-58`.

Apurar, por competência, **eventos distintos de renascimento, colab-dias distintos e colaboradores distintos**. Essa contagem mede o sintoma registrado. A trilha não registra o valor antecipado de `_costura_no_vivo`, portanto a atribuição causal à corrida específica permanece [nao verificado].

Os 126 colab-dias mencionados em x_1 e x_2 representam coexistência intermodular. O subconjunto efetivamente atingido pelo renascimento [nao verificado].

O corte LACO-MEDE-IMPACTO exige a medida e prevê redução abaixo de dez colaboradores, sem dinheiro exportado errado. O próprio registro informa que a incorporação da frase aguarda pouso. Com os dados fornecidos, o requisito quantitativo para reduzir permanece [nao verificado]. `app/docs/CORTES.md:717`, `CLAUDE.md:233-238`.

## 4. Cura mínima e custo

**Escolha: releitura seletiva sob a trava existente, aproveitando a posse de Colaborador quando já registrada.**

O registro `colaboradores_travados()` existe, custa zero consultas e acompanha a duração transacional da trava. `app/chamados/services/trava_do_colaborador.py:32-84`.

| Alternativa | Consequência |
|---|---|
| Mover incondicionalmente `_ex` para um atomic antecipado | Fecha a corrida, porém pode acrescentar SAVEPOINT, trava e RELEASE inclusive em órfã vetada. Ameaça os tetos de 224 e 32. `app/chamados/reconciliador.py:1031-1033`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296`. |
| Reler sempre dentro da trava | Acrescenta uma consulta redundante quando Colaborador já está travado. O teto de 224 tem folga zero. `app/ponto/tests/test_selo_chokepoint_escrita.py:291`. |
| Releitura seletiva | Quando C já está retido, a leitura original vale. Sem C, a leitura antecipada serve às recusas sem escrita. Somente quem alcança a autorização de `abrir` toma C e relê `_ex`. `app/chamados/reconciliador.py:726-733,1031-1107`, `app/chamados/services/trava_do_colaborador.py:55-84`. |

### Efeito por ramo

- **B continua vivo:** costura pela porta existente, sem veto D1. Se Colaborador já estiver travado, conserva o custo da c9.
- **B deixou de estar vivo:** aplica novamente os vetos de emissão anteriormente dispensados — piso, protesto, parcial e régua — e consulta D1 sob C. Se T responde ao motivo, retorna `False`.
- **B inexistente ou encerrado:** mantém nascimento ou renascimento autorizado somente após os vetos e a consulta D1 sob C.
- **Recusa barata:** conserva a possibilidade de sair antes da aquisição da trava, sem escrita.

`app/chamados/reconciliador.py:1031-1099,1105-1137`.

A batida real pode chegar sem Colaborador retido. O selo de 224 usa `TestCase` e cria chamados pela porta antes da medição. O selo de 32 prepara uma órfã sem essa mesma garantia. Por isso a antecipação universal do atomic merece descarte. `app/ponto/registro_batida.py:223-230`, `app/ponto/tests/test_selo_chokepoint_escrita.py:322,404-414,512-534`, `app/chamados/models.py:1157-1165`.

Custo exato da solução proposta [nao verificado]. O teto permanece 224, e o selo de 32 também deve passar.

### RED e mutante

Reutilizar o intercalador PostgreSQL existente. `app/chamados/tests/test_emissao_reemite_c2.py:327-384`.

- Primeira conexão encerra B pela porta real `reconciliar`, conservando T e retendo C antes do commit. [nao verificado]
- Segunda conexão inicia o reate, aguarda C, comprovadamente pelo PostgreSQL.
- Primeira confirma. O C2 deve devolver `False`, B permanece terminal, T é o único vivo e a pergunta conserva destino e materialização.
- Exigir **zero transições de renascimento de B na trilha**, mesmo que um receiver pudesse fechá-lo novamente.

`app/chamados/models.py:748-751,841-854,327-337`, `app/chamados/tests/test_emissao_reemite_c2.py:402-428`.

**Mutante:** retirar somente a releitura sob C, tornando novamente decisiva a classificação antecipada. O novo RED precisa morrer, com R1 preservado. `app/chamados/reconciliador.py:1031-1032,1105-1125`.

## 5. Contrato fechado da próxima volta

- **Arquivos:** `app/chamados/reconciliador.py`, `app/chamados/tests/test_emissao_reemite_c2.py` e, se necessário, somente dublês em `app/chamados/tests/test_e4b_c4v11_memoria.py:69-121`.
- **Regra:** a decisão que autoriza nascer ou renascer deve refletir o estado sob C. Reutilizar `abrir`, C8, `dia_do_fato`, `motivos_atendidos` e a catraca existente. `app/chamados/reconciliador.py:1105-1137`.
- **Fronteira:** preservar o isolamento da emissão e manter `reapontar_resolvedora` posterior ao atomic. `app/chamados/reconciliador.py:1105-1137,1169`.
- **Verificação adicional:** `_ctx_c2` pode provocar lavra antes de `abrir`. Conferir se essa lavra pode invalidar a própria classificação no mesmo ato. A conjunção concreta necessária [nao verificado]. `app/chamados/reconciliador.py:882-903`, `app/ponto/services/cartorio.py:2421-2447`.
- **Pronto:** RED comprovado, mutante morto, R1–R3 verdes, asserções anteriores preservadas, tetos 224 e 32 verdes, suíte integral e verificação final. `app/chamados/tests/test_emissao_reemite_c2.py:402-440`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296`, `CLAUDE.md:171-175`.

**LEI-AKITA:** origem=`reemitir_chamado_do_dia`, testemunha=`_ex` + C8 sob trava de Colaborador, RED=fechamento concorrente de B, quem-mais-le=reates por batida, emissão e encerramento de filho, juizes novos=0, padrao=Single Writer Principle. `CLAUDE.md:59`, `app/docs/BACKLOG.md:2693`.

A obra fica bloqueada para pouso até fechar a D1. O quantitativo de produção deve orientar a aplicação do corte de impacto antes de nova construção. `CLAUDE.md:163-175,212-218`, `app/docs/CORTES.md:717`.

**Registro:** leitura exclusiva, sem alteração de arquivos, execução de testes ou acesso a banco e logs. Hash Git independente [nao verificado]. [nao verificado]

## 19/12 04:04 · sessao 6f2ff8d0fa98 · - · - · origem=Ronald (tmux)

ABONO-LE-O-CATALOGO passa na ENTRADA-DE-OBRA. Soma 68 colaboradores por competência, 984 dias e 676.495 minutos medidos em x3. A derivação ainda abona qualquer ausência, em `app/ponto/services/dia_pago.py:430-431`, e a prontidão repete o defeito em `app/folha/export.py:1276-1277`.

A cura deve transportar o efeito do catálogo pela cobertura da folha, grade, ata e leitura existente, em `app/escala/utils.py:1304-1345`, `app/ponto/services/cartorio.py:763-808` e `app/escala/services/leitor_celula.py:547-576`. Esses caminhos não estão entre os ocupados informados. A competência guardada conserva a foto pela lei L-092 e pelo contrato de `retratar_exportada`, em `app/ponto/services/dia_pago.py:440-495`.

PAR-NAO-ADJACENTE também tem defeito demonstrável na transcrição em `app/escala/utils.py:476-485`. Compartilha o arquivo da cura do ABONO, portanto deve sucedê-la. ABSOLVIDA-PELA-FOLGA compartilha `app/chamados/reconciliador.py:829-858` com APP, mesmo com SAIDA-NOTURNA já pousada (`app/docs/RELATO.md:6034`).

Classificações, censo e matriz enviados ao agente principal.

## 19/12 04:03 · sessao 8258ccce82c7 · - · - · origem=Ronald (tmux)

**VINCULO-DE-HOJE-FORA-DO-CENSO** pode andar imediatamente na fatia medida do drawer, sem cruzar arquivos ocupados. A escala ativa de hoje impede a renderização de dias pertencentes a vínculos históricos válidos. O calendário já dispõe da autoridade necessária. `app/colaboradores/services/drawer.py:28-30`, `:100-127`, `app/escala/alimentacao.py:240-299`.

A correção cabe em `app/colaboradores/services/drawer.py` e `app/colaboradores/tests/test_drawer_caracterizacao.py:63`, com zero perguntas de lei. O censo, matriz e demais classificações foram encaminhados ao agente principal.

## 19/12 04:03 · sessao 8f639251f88a · - · - · origem=Ronald (tmux)

**Cura indicada, se continuar:** conciliar as duas exigências usando o registro de trava existente, com recusa barata prévia quando necessário.

- Se C já está travado, classificar `_ex` diretamente sob essa trava. Preservar o atomic de `abrir` na costura, e o savepoint da c8 na emissão. O registro existente custa zero SQL. `app/chamados/services/trava_do_colaborador.py:32-62`, `app/chamados/models.py:998-1024`.
- Se C está livre, conservar a leitura preliminar exclusivamente para recusas baratas. Quando o caminho prosseguir, tomar C em atomic e reler `_ex` antes de aplicar os vetos dependentes de `_costura_no_vivo`. A mesma forma de recusa prévia já existe. `app/chamados/reconciliador.py:726-733,1031-1033,1062-1068,1093-1124`.
- Mover toda leitura para um atomic universal arrisca reprovar o teto 32 da órfã vetada. O teto 224 mede chamados criados antes da captura, por porta que já toma C. A batida real não garante uma transação compartilhada pelos receivers. `app/ponto/tests/test_selo_chokepoint_escrita.py:296,322,404-414,512-534`, `app/chamados/models.py:1157-1165`, `app/ponto/registro_batida.py:30-38,223-230`.
- `_ctx_c2` pode provocar lavra com escrita, inclusive alcançar dedup no cartório. A possibilidade concreta da combinação específica com ata sem lâmpadas [nao verificado]. `app/chamados/reconciliador.py:880-903`, `app/ponto/services/cartorio.py:1893-1898,1957-1984,2426-2447`.

**RED:** fechar B pela porta real de reconciliação em uma transação que retém C; iniciar C2 em segunda conexão; confirmar somente após observar a espera pelo SQL de trava. Exigir B terminal, T único vivo, pergunta intacta, zero transição de renascimento e zero ocorrência `renascido`. O mutante antecipa a classificação autorizadora para antes da trava, preservando o R1 anterior. `app/chamados/tests/test_emissao_reemite_c2.py:327-384,402-440`, `app/ponto/services/cartorio.py:1957-1984`, `app/chamados/models.py:1123-1126,1544-1547`.

Cumprimento efetivo dos tetos 224 e 32 e execução do RED [nao verificado].

## 19/12 04:02 · sessao bdf3f41f2cb3 · - · - · origem=Ronald (tmux)

O laudo x_1 confirma uma janela de corrida no código. A condição necessária é que o derivador não encontre destino único e que o C2 execute sem a trava do colaborador previamente retida. `app/chamados/services/disputa_emissao.py:230-248`, `app/chamados/signals.py:383-403`, `app/chamados/reconciliador.py:1031-1032`.

A ressalva importante é que o alertador grava `entrada_timestamp`. Se T corresponder à única entrada aberta, o desempate escolhe T e impede a passagem pelo C2. T pode contudo permanecer vivo depois do encerramento físico do turno quando ainda falta um marco de intervalo, pois o fechamento consulta a premissa da célula e a sobrevivência pelo C8. `app/ponto/management/commands/processar_alertas_turno.py:335-354`, `app/chamados/services/disputa_emissao.py:138-167`, `app/chamados/models.py:831-854`.

O cartório possui produtor efetivo de fechamento por dedup, e `abrir` permite o renascimento posterior quando o irmão não tem identidade de turno demonstrável. `app/ponto/services/cartorio.py:1957-1984`, `app/chamados/models.py:1001-1024,1452-1464`, `app/chamados/juizes.py:2550-2552`.

A ocorrência integral desse intercalamento em produção permanece [nao verificado]. Nenhum arquivo foi alterado e nenhum teste foi executado. [nao verificado]

## 19/12 04:02 · sessao 76d1646a7d9a · - · - · origem=Ronald (tmux)

- **2091 MODO-COMUM-PASSE-LIVRE-PELO-DIA — ADMIN**, outubro 0/0, novembro 1/3, dezembro 1/10. O juiz consulta a flag atual (`app/core/constants.py:13-18`), e a dívida de vigência está no `BACKLOG.md:2091`. Indeterminados não demonstram dano adicional.
- **2135 REG-EXTERNA-FATO-DE-CHAO — ADMIN**, agosto 2/2, demais competências de maio a dezembro zero. A chamada omite `fato_de_chao` e o default efetivamente pula a guarda (`app/chamados/services/regularizacao_ext.py:67-73`, `app/ponto/registro_batida.py:203-210`). A saída legal já registrada é Pauta DP, `app/docs/BACKLOG.md:2135`.
- **2151 E1-PREVISAO-24H — ADMIN**, maio–julho zero, agosto 1/15, setembro 1/6, outubro 1/15, novembro 1/16, dezembro 1/15. Validação na origem do cadastro (`app/escala/models.py:356-361`, `app/docs/BACKLOG.md:2151`).
- **2155 E1-INTERMITENTE-PAR-LONGO — FECHA POR ZERO**, outubro–dezembro zero. `app/docs/BACKLOG.md:2155`.
- **2163 MESA-VALIDA-SEM-BATIDA — AVISO**, outubro 38/88, novembro 25/46, dezembro 5/5. O escritor atual exige prova de materialização, desfaz a tentativa recusada e preserva o motivo (`app/chamados/services/materializacao.py:2185-2206,2236-2248`, `app/chamados/services/validacao.py:831-850,881-913`). A etiqueta ainda confia no carimbo histórico (`materializacao.py:948-976`), e Corrigir usa mensagem genérica (`acoes_disputa.py:449-453`). O juiz existente distingue falta de prova no slot (`app/chamados/services/vigia_carimbo.py:65-79`). Dano do escritor atual não isolado na medida [nao verificado].
- **2358 FDS-C6-ESC12-SAIDA-NA-PAUSA — ADMIN**, outubro e novembro zero, dezembro 1/1. Fallback da pausa do template persiste (`app/ponto/turnos.py:1217-1237`), arquivo ocupado por MOTOR.
- **2405 INVENTARIO-CLASSES-SEM-OBRA-T2 — AVISO** para AUS03, outubro 13/30, novembro 12/32, dezembro 18/45 incluindo ESC12 1 dia. A classificação de atestado em folga é intencional, enquanto a apuração respeita dias previstos (`app/docs/LEIS.md:123,185`, `app/escala/utils.py:1324-1353`, `app/ponto/motor_calculo_v2.py:2888-2915`). ESC12 ADMIN, CMP14 FALTA MEDIR (`app/docs/BACKLOG.md:2405`).
- **2416 E4D-CONTRATO-ATO-FUTURO — FECHA POR ZERO**, outubro–dezembro zero. Compensação usa o máximo conforme contrato (`app/chamados/models.py:5231-5264`).
- **2596 E4B-FILA-OPUS-C14 — ADMIN**, maio–setembro zero, outubro 1/1, novembro e dezembro zero. Guarda examina a carga do credor (`app/chamados/services/disputa_emissao.py:2124-2174`). 

Todos os números constam do anexo x_5. Minutos, erro exportado e estado efetivo das competências [nao verificado]. Nenhuma dívida d4 reúne as três condições para abrir obra nova imediatamente (`CLAUDE.md:233-238`).

## 19/12 04:01 · sessao 3664f3c3ede9 · - · - · origem=Ronald (tmux)

**Dano demonstrável:** uma transição extra de B para `em_analise`, acompanhada de uma nota de sistema e possível cobrança adicional no celular. O renascimento pode devolver perguntas elegíveis à fila, mas exclui duplicatas carimbadas. A costura relê o estado do destino e recusa vincular pergunta viva a chamado terminal em competência aberta. `app/chamados/models.py:1121-1126,1544-1558,1600-1608,2992`, `app/chamados/catalogo/motor.py:113`, `app/chamados/services/fio.py:1033-1069`, `app/api/views.py:986-1013`.

A escrita direta altera estado, urgência, carimbos e trilha. O receiver pode provocar nova lavra e recálculo mensal. A retenção financeira consulta a célula, cujos vereditos `furo` e `cobrado` são ambos acusadores. Alteração efetiva de dinheiro, minutos ou TXT [nao verificado]. `app/chamados/models.py:261-286,330-337`, `app/chamados/signals.py:216-241`, `app/ponto/portas/celula.py:1557-1577`, `app/folha/export.py:1482-1486`, `app/escala/models.py:1927-1928`.

A hipótese específica de intervalo exige competência aberta. A cerca impede seu alcance à entregue ou trancada. Os motivos C1 anteriores seguem sujeitos à regra geral que permite renascimento em exportada. `app/chamados/reconciliador.py:926-948,1003,1035-1042,1101-1102`, `app/chamados/models.py:1095-1112`, `app/docs/LEIS.md:160-161`.

**Contagem somente leitura:** aproveitar `trocas_de_estado_em_loop`, restringindo os pares de transição a `batida_ausente` encerrado por dedup de `turno_aberto` e depois renascido, com T ainda vivo no instante, mesmo colab-dia e ausência de fato novo. Contar eventos distintos de renascimento, colab-dias distintos e colaboradores distintos. A trilha de dedup contém dia e PK sobrevivente. `app/chamados/services/vigia_loop.py:20-58`, `app/chamados/models.py:748-751,849-854,1319-1322`.

Essa medida quantifica o sintoma registrado. A trilha não contém o valor anteriormente lido de `_costura_no_vivo`, e a nota de renascimento serve a todos os emissores. A trilha também é best-effort. Contagem causal exata desse intercalamento e ocorrência efetiva em produção [nao verificado]. `app/chamados/models.py:327-333,1123-1126`, `app/core/observ.py:94-110`, `app/chamados/reconciliador.py:1031-1032`.

## 19/12 04:01 · sessao 35964ee72d6f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 5 | proximo: reduzir, f9 por subtracao dos mecanismos de HE e restricao da resposta do juiz | onde: app/ponto/motor_calculo_v2.py:3311

## 1. Decisão do LAÇO

**DECIDIDO PELA LEI — reduzir escopo | contestável.**

O LAÇO disparou corretamente: quatro bloqueios passaram a cinco, com o mesmo arquivo no `onde:`. A condição de `CLAUDE.md:212-218` está satisfeita pelos dois laudos.

A f9 deve conservar a refatoração para `periodos_do_dia`, retirando a reclassificação financeira que excede o contrato da pausa. O corte exclui expressamente HE por jornada e manda concentrar a decisão da pausa no juiz declarado. `app/docs/CORTES.md:713,767`, `app/docs/BACKLOG.md:2903`, `CLAUDE.md:175-180`.

A decisão técnica é reduzir. A confirmação quantitativa exigida pelo LAÇO ainda está pendente. X5 contém somente o cabeçalho da sonda, sem resultados. Incidência por bloqueio e impacto exportado [nao verificado]. `app/docs/CORTES.md:717`.

## 2. B1–B5 — confirmação e comparação com a main

A porta comum de produção é `get_motor_cct` → `apurar_por_fatia` → `calcular_mes`, utilizada pelo fechamento. `app/ponto/services/fechamento.py:395-418,961-991`.

| Bloqueio | Confirmação e produtor | A main já fazia? |
|---|---|---|
| **B1** | **Confirmado.** `MotorPlantao` herda `MotorBase` e chama o método da classe irmã. O helper extraído pertence exclusivamente a `Motor12x36`. Qualquer par que alcance esse ramo pode quebrar, mesmo com HE zero. `MotorIntermitente` herda `Motor12x36` e possui o helper. `app/ponto/motor_calculo_v2.py:3311,3314,3943,3969,4006` | **Não.** O corpo do excedente estava dentro do método reutilizado, conforme lado removido de x3. `app/ponto/motor_calculo_v2.py:3311` |
| **B2** | **Confirmado.** R3 transporta créditos de partes fechadas. A obra zera as HE das parcelas e calcula um excedente único pela base do dia. Há produtor pela borda posicional do pareador. `app/ponto/turnos.py:621-688`, `app/ponto/motor_calculo_v2.py:2950-2964,3019-3048`. O contraexemplo específico do laudo usa pareador substituído por testemunha. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:38-57` | **Não.** A main transportava trabalhado, fora da janela e base; descartava a HE do crédito temporário, conforme x3. `app/ponto/motor_calculo_v2.py:2973-3037` |
| **B3** | **Confirmado.** A pausa por duração determina abatimento escalar, deixando vazios os segmentos. O split recua pela geometria bruta e pode devolver HE noturna zero mesmo quando todo o trabalho líquido é noturno. `app/ponto/juiz_batida.py:255-272`, `app/ponto/motor_calculo_v2.py:432-477,1184-1194` | O algoritmo do split fechado já existia. A incompatibilidade com o novo abatimento escalar nasce da obra. `app/ponto/motor_calculo_v2.py:1184-1194` |
| **B4** | **Confirmado.** O produtor real é R3. O teste C6 já contém dois turnos abertos com crédito histórico de 300 minutos. O juiz pode devolver pendência e o calculador introduzir zero na rubrica da versão oráculo. `app/ponto/tests/test_o280_bateria_da_lei.py:3255-3281`, `app/ponto/juiz_batida.py:1072-1075`, `app/ponto/calculador/alimentacao.py:581-625` | A main não acrescentava esse zero por pendência de composição. A substituição ocorre na versão oráculo. Consequência efetiva no TXT [nao verificado]. `app/ponto/services/fechamento.py:1504-1543`, `app/ponto/services/dia_pago.py:345-365` |
| **B5** | **Confirmado.** A ata fixa com entrada, saída e apenas uma ponta interna produz `UMA_PONTA`, com peças vazias. O déficit novo alcança esse estado mesmo abaixo do gatilho histórico de 360 minutos. `app/ponto/motor_calculo_v2.py:665-746`, `app/ponto/juiz_batida.py:294-302,437-473,742-751` | **Não**, para o dia curto do contraexemplo. A main podia indenizar a jornada longa sem pausa apurável. Essa valoração histórica precisa ser preservada enquanto a ativação da flag estiver adiada. `app/docs/LEIS.md:79-80`, `app/docs/CORTES.md:460` |

## 3. Causa comum a B2, B3 e B5

**Existe uma causa comum de desenho:** a resposta que deveria valorar a pausa passou a reclassificar outras consequências financeiras da jornada. Os três efeitos possuem sítios distintos. `app/ponto/motor_calculo_v2.py:1154-1179,3019-3048`, `app/ponto/juiz_batida.py:294-302`.

A supressão necessária é:

- Voltar o cálculo do excedente 12x36 ao corpo da main e retirar a recomposição de HE por jornada. Fecha B1 e B2. `app/ponto/motor_calculo_v2.py:3019-3022,3040-3048,3311-3338`.
- Retirar o split especial do portador aberto, inclusive `por_dia` e `he_pontas_credito`. `app/ponto/motor_calculo_v2.py:263,1144-1179,3853`.
- Restringir o déficit novo à pausa efetivamente apurada e autorizada pela regra. `UMA_PONTA` sem resposta financeira suficiente conserva a valoração histórica. Fecha B5. `app/ponto/juiz_batida.py:294-306,454-473,729-754`, `app/docs/LEIS.md:79-80`.

B3 exige ainda a leitura coerente da resposta R2. Quando todo o trabalho líquido da base é noturno, toda HE dessa base é necessariamente noturna. Essa consequência deve vir da decisão existente do juiz e ser consumida pelos escritores atuais. `app/ponto/juiz_batida.py:262-272`, `app/ponto/motor_calculo_v2.py:1184-1194`, `app/ponto/calculador/regras.py:939-955`.

Restaurar isoladamente o split da main deixaria B3 aberto.

### O que x4 continua exigindo

- **R1:** recompor a parte fechada, aplicar a pausa uma vez e conservar a entrada aberta. Os 27 dias sem projeção completa seguem para a lista administrativa. `x_4_aval_duas_lacunas.txt:2`, `app/docs/CORTES.md:699`, `app/docs/LEIS.md:124`.
- **R2:** desconto primeiro da base e do trecho diurno, inclusive quando há cauda. Preservar a resposta escalar do juiz. `x_4_aval_duas_lacunas.txt:3`, `app/ponto/juiz_batida.py:262-272`.

## 4. QUANTO AFETA — consulta faltante na sombra

X4 informa **365 dias R1, 27 pendentes e 2.853 dias R2**. Esses números são universos das respostas autorizadas, sem identificação da incidência dos bloqueios. `x_4_aval_duas_lacunas.txt:2-3`.

A consulta deve usar o mesmo insumo na main e na candidata, pelas competências 10, 11 e 12, agrupando por empresa, colaborador distinto e dia do juiz. A classe efetiva do motor deve ser obtida pela fábrica, pois o rótulo do cadastro pode divergir da geometria. `app/ponto/motor_calculo_v2.py:4084-4132`, `app/docs/CORTES.md:717,767`.

| B | Universo elegível | Predicado exato para contar |
|---|---|---|
| B1 | Plantão efetivo, qualquer pausa ou flag | Par fechado alcança o ramo de excedente e candidata levanta `AttributeError`. Contar colabs, dias e minutos devidos pela main. `app/ponto/motor_calculo_v2.py:3282-3314,3943-3972` |
| B2 | 12x36 efetivo, exceto Intermitente, composição R1 determinada, qualquer modo e flag | `composicao_aberta=True` e HE paga candidata diferente da main. Destacar aumento sem `DecisaoHE`, excluindo a dobra devida pelo ciclo. `app/ponto/motor_calculo_v2.py:2983-3048`, `app/docs/CORTES.md:732` |
| B3 | Comercial e 12x36 contínuos, duração B1, qualquer flag | Decisão determinada, segmentos vazios, desconto positivo, HE positiva e base integralmente noturna líquida, mas HE noturna inferior à HE total. Estratificar prorrogação, cauda e casos mistos. `app/ponto/juiz_batida.py:255-272`, `app/ponto/motor_calculo_v2.py:1184-1194` |
| B4 | Comercial e 12x36 contínuos, jornada aberta pendente, qualquer pausa ou flag | `pendencia_credito=True`, crédito histórico positivo e rubrica afirmada pelo oráculo inferior ao trabalhado conservado. Contar separadamente perda integral e parcial. `app/ponto/calculador/alimentacao.py:581-625` |
| B5 | Comercial e 12x36 contínuos, pausa fixa, ata com `UMA_PONTA` | Decisão determinada, sem validação, déficit diferente do histórico. Separar flag True/False e base até/acima de 360, incluindo eventual delta de HE por alteração do suprimido. `app/ponto/juiz_batida.py:294-306,454-473,742-751` |

Resultado dessas cinco consultas, quantidade de colaboradores distintos e minutos efetivamente afetados **[nao verificado]**.

O DIFF atual publica R1/R2 e pendências, mas pula empresas guardadas. Sua saída isolada é insuficiente para provar identidade das exportadas. `app/ponto/management/commands/diff_calculador.py:110-120,516-532`.

**Aplicação do limite:** menos de dez colaboradores e nenhum dinheiro errado exportado levam à redução para lista ao DP ou aviso. Essa condição ainda precisa ser medida. As regressões introduzidas pela própria candidata devem sair antes do pouso. `CLAUDE.md:162-169,233-238`, `app/docs/CORTES.md:717`.

## 5. Contrato fechado da f9

**Escopo de arquivos**

| Arquivo | Alteração autorizada |
|---|---|
| `app/ponto/motor_calculo_v2.py` | Restaurar excedente e split anteriores à obra. Conservar transporte de crédito, consumo da pausa decidida e publicação L-084. |
| `app/ponto/juiz_batida.py` | Restringir déficit sem par apurável. Conservar R1/R2 e entregar a consequência noturna determinada da pausa. |
| `app/ponto/calculador/alimentacao.py` | Retirar dependência do split especial de crédito. Pendência financeira usa a recusa existente `nao_decide`. |
| `app/ponto/calculador/regras.py` e `periodo.py` | Consumir a mesma decisão e conservar a contribuição histórica quando indeterminada. |
| `app/ponto/management/commands/diff_calculador.py` | Usar a projeção existente para medir e declarar as pendências sem transformá-las em zero financeiro. |
| `app/ponto/tests/` | REDs abaixo e controles já existentes. |

Fundamento do recorte: `app/docs/CORTES.md:713,767`, `app/ponto/services/dia_pago.py:198-211,355-365`, `app/ponto/calculador/regras.py:671-676`.

### REDs pela regra, antes do código

Minutos esperados, com execução [nao verificado].

| RED | Cadastro e batidas | Resposta exigida |
|---|---|---|
| **B1** | Plantão 24x48, previsto 480, sem pausa, E07/S07 do dia seguinte | Trabalhado 1.440, HE50 120, HE100 840. Sem exceção. Controle Intermitente pela herança própria. `app/ponto/tests/test_plantao_he_8a_hora.py:19-49`, `app/ponto/tests/test_plantao_he_distribuicao.py:23-31` |
| **B2** | 12x36 07–19, previsto 660, pausa fixa 08–09, janela desligada. E07/S12/E12:30/E20:30 | Pela borda posicional, trabalhado 780, pausa realizada 30, déficit 30, HE50/100 zero. A recomposição atual pode escrever HE50 90. `app/ponto/turnos.py:621-688`, `app/ponto/motor_calculo_v2.py:2950-2964,3040-3048`, `app/docs/LEIS.md:80,154` |
| **B3** | 12x36 22–04, previsto bruto 360, pausa duração 60, E22/S05:30 autorizada, prorrogação afastada e hora de relógio | Trabalhado 390, base 390, noturno 390, indenização zero, HE50 30 e HE50 noturna 30. `app/ponto/juiz_batida.py:262-272`, `app/ponto/motor_calculo_v2.py:432-477,3314-3337` |
| **B4** | 12x36 07–19, pausa fixa 12–13, E07/S12/E13/E19, última marca gravada como entrada | R3 conserva trabalhado 300, desconto zero, indenização zero e dois turnos abertos. Oráculo conserva 300 e publica pendência. `app/ponto/tests/test_o280_bateria_da_lei.py:3255-3281`, `app/ponto/services/dia_pago.py:198-211,355-365` |
| **B5** | 12x36 07–19, previsto 660, pausa fixa 12–13, flag False, ata E07/S12/S12:55, pergunta sem validação, janela desligada | Trabalhado 355, desconto zero, indenização zero, HE zero, pergunta preservada. Controle longo existente conserva os 60 minutos históricos. `app/ponto/juiz_batida.py:454-473,742-751`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:203-215` |

### Controles obrigatórios da f9

- R1 determinada, anteriormente paga e pendente. R2 diurna, mista, integralmente noturna, com cauda e dia interrompido até 240 minutos. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:59-211`, `app/docs/CORTES.md:719`.
- Déficit de pausa batida exato, sem tolerância. Tolerância da HE mantida. `app/docs/LEIS.md:80`, `app/ponto/motor_calculo_v2.py:3327,3844`.
- Col1023 e publicação L-084, com precedência da pontualidade e uma linha da janela por dia. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260-268`, `app/ponto/tests/test_l084_acusa_com_dia.py:65-137`.
- DIFF sombra 10/11/12 por dono e rubrica, exportadas intocadas, suíte inteira e opus final. `app/docs/CORTES.md:767`, `app/docs/PROMPTS.md:3700`.

## 6. Saldo

| Saldo | Destino |
|---|---|
| Partido e regras financeiras históricas de Plantão/Intermitente | Conservar nesta fatia. `app/ponto/juiz_batida.py:847` |
| Os 27 dias R1 sem projeção completa | Lista do admin, com classe e crédito preservado. `x_4_aval_duas_lacunas.txt:2`, `app/docs/LEIS.md:124` |
| Split misto por duração cuja localização permaneça indeterminada | Medida específica pela função real e lista ao DP, conforme incidência. `app/docs/CORTES.md:717`, `app/ponto/juiz_batida.py:262-272` |
| Flag histórica, SDF, realizado factual do espelho e duplicações entre fatias | Saldo registrado. `app/docs/LEIS.md:79-81`, `app/docs/BACKLOG.md:2906`, `app/ponto/services/espelho.py:284-289`, `app/ponto/services/fechamento.py:423-430` |

## 7. Perguntas de lei

**Zero para os cinco REDs da f9.** L-031 responde ao déficit batido e à conservação da flag adiada. L-032 e o corte do turno curto respondem ao desconto. X4 resolve R1/R2. A exclusão da HE por jornada está expressa no corte de 17/12. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:713,719`, `x_4_aval_duas_lacunas.txt:2-3`.

A eventual lacuna do split misto seria a posição da pausa escalar entre dois trechos diurnos. X4 fixa prioridade diurna, L-035 fixa a janela noturna e L-097 rege a autorização da HE. Nenhuma fixa essa posição. A incidência dessa geometria com HE paga está [nao verificado], portanto ainda falta fundamento quantitativo para subir pergunta. `app/docs/LEIS.md:85,117`, `CLAUDE.md:199-202`.

**Pronto da f9:** remover a ampliação financeira, passar os cinco REDs pela porta real e concluir a medida obrigatória. A autorização de pouso permanece pendente. `app/docs/CORTES.md:717,767`.

Leitura somente. Nenhum arquivo criado, editado ou apagado.

_4801 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
