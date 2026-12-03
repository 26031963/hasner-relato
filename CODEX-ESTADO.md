# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 07:03** · publicado em **03/12/2026 07:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 07:03 · sessao 334ebf7f7f6f · FERIADO-POR-POSTO · leitura · origem=Code

RESUMO: app/ponto/services/fechamento.py:155–173 | padrao=single source of truth / um juiz por pergunta | RED: 2 casos | bloqueia: cadastro, batidas e valores de 114/278/468 [nao verificado]

### Fonte de 20/11

- **Col82, vínculo 1539:** o mensal lê o calendário `Feriado` pelo município do posto do vínculo do dia. Em 20/11, o feriado nacional alcança o vínculo mesmo sem município. O laudo mostra feriado com dobra, célula de folga, 0 min previstos e período no grupo de folga trabalhada (FT), tanto no MAIN quanto na OBRA. `app/ponto/services/fechamento.py:752–753,829–845` · `app/core/feriados.py:57–83,124–132,159–166` · `main.wrapper:17,20,22,25` · `obra.wrapper:17,20,22,25`
- **Col215, vínculo 183:** lê a mesma fonte de calendário. Em 20/11, o laudo mostra feriado com dobra, célula de trabalho, 420 min previstos e período no grupo normal nos dois lados. `app/ponto/services/fechamento.py:752–753,829–845` · `app/core/feriados.py:57–83,124–132,159–166` · `main.wrapper:43,46,48,51` · `obra.wrapper:43,46,48,51`
- **Leitores e juízes.** `vinculo_do_dia` escolhe o vínculo. `feriados_do_colab` compõe a leitura com `feriados_de` → `alcanca`, o juiz do alcance. `MotorBase.eh_feriado` lê o conjunto injetado e `_feriado_dobra_no_dia` aplica a regra do ciclo. A empresa fornece o corte da competência. O cadastro `Feriado` usa data, abrangência, UF e município. A cópia classifica 20/11 como nacional. `app/escala/alimentacao.py:228,269–287` · `app/core/feriados.py:27–29,57–83,135–166` · `app/ponto/motor_calculo_v2.py:991–1011,1050–1061` · `app/ponto/services/fechamento.py:725–726` · `app/core/models.py:5–28` · `app/core/views_config.py:112–121,140–146`
- **Posto e vínculo.** A marca `opera_em_feriado` governa o veto de cobrança do posto e pode propagar `trabalha_em_feriado` aos vínculos vigentes elegíveis. Ciclo e chave do vínculo entram em `feriado_vira_folga`. A apuração lê o previsto da célula existente, e a partição de FT pode consultar `feriado_vira_folga` para escolher a rubrica. Posto, município, cargo, ciclo exato, valores das chaves e origem das duas células [nao verificado]. `app/colaboradores/services/feriado_do_posto.py:47–71,170–189,362–371` · `app/escala/models.py:1098–1107,1378–1406` · `app/ponto/calculador/regras.py:426–449`

### Padrão quebrado e origem da cura

- **`single source of truth / um juiz por pergunta`.** Na borda, `_batidas_na_borda_do_feriado` consulta o juiz com as batidas vizinhas, retira o turno externo já fechado e entrega o recorte para novo pareamento. O juiz existente é `ponto/turnos.py::parear_turnos`, usado pela autoridade `turnos_do_colab` e pelos adaptadores do motor. `app/docs/PLANO-PADROES.md:53–59` · `app/core/juizes.py:214–222` · `app/ponto/services/fechamento.py:155–173,340–348` · `app/ponto/turnos.py:1192,1517–1535,2003–2008` · `app/ponto/motor_calculo_v2.py:480–533,2546–2556,3408–3410`
- **Cura na alimentação de `apurar_por_fatia`.** Preservar para o mesmo juiz a evidência de que houve batida posterior e atribuir períodos, valores e ocorrências à competência dona do turno. O laudo mostra 20 fechado no semanal, aberto no MAIN mensal e fechado na OBRA com a própria saída de 20. O dia atribuído coincide e 21 segue em dezembro. A rotina de pausa sem volta explica por que a evidência posterior importa. O carimbo `_intra_dur` e o ramo efetivo de cada `S` [nao verificado]. `main.wrapper:19–29,45–55` · `obra.wrapper:19–29,45–55` · `app/ponto/turnos.py:1156–1188` · `app/ponto/motor_calculo_v2.py:2546–2557,2600–2632` · `app/ponto/services/fechamento.py:1221`

### Quem mais lê — censo AST

- **Alcance do calendário.** Em 785 arquivos Python de `app`, excluídos testes, migrações e arquivos gerados, o AST encontrou **26 chamadas externas em 15 arquivos** para a API de `core.feriados`, resolvendo aliases. O total inclui carregadores, leitores de local e leitura da data anterior do cadastro. `app/core/feriados.py:27–29,70–113,124–167`
- **Folha e exibição.** `app/ponto/services/fechamento.py:698,753` · `app/ponto/services/espelho.py:1072` · `app/relatorios/pdf_espelho.py:298` · `app/colaboradores/services/calendario.py:347` · `app/colaboradores/models.py:1003`
- **Grade, cobrança e motor.** `app/escala/models.py:1406` · `app/ponto/precedencia.py:331,411` · `app/chamados/services/fila_por_causa.py:134,176–177` · `app/colaboradores/services/feriado_do_posto.py:57,90,112,289,484` · `app/ponto/motor_calculo_v2.py:41,1050–1061`
- **Diagnóstico e auxiliares.** `app/ponto/management/commands/desvio_o68b.py:113` · `app/ponto/management/commands/diff_espelho_alimentacao.py:93` · `app/relatorios/management/commands/diff_extrato_parcial.py:58,106` · `app/api/views_mensageria.py:982` · `app/core/signals.py:19`
- **Marca do posto e chave do vínculo.** Leem a marca o veto de ausência, o nascimento do vínculo, o serviço da marca e a sincronização administrativa. A chave é lida pela grade e, via `feriado_vira_folga`, pela precedência e pelos classificadores de FT. `app/ponto/management/commands/detectar_ausencias.py:616–630` · `app/escala/models.py:905–928,1380–1406` · `app/colaboradores/services/feriado_do_posto.py:69,128,200,232–235,280–291,327–370` · `app/colaboradores/management/commands/sincronizar_feriado_admin.py:52–64` · `app/ponto/precedencia.py:369–377` · `app/ponto/calculador/alimentacao.py:586–590` · `app/ponto/calculador/regras.py:416,434–448`
- **Chamadores da origem.** O mensal e o espelho passam `competencia`. O PDF também chama `apurar_por_fatia`, com `competencia=None` pelo default. Nessa chamada, o filtro de borda fica inativo. `app/ponto/services/fechamento.py:176,227–231,342,859–860` · `app/ponto/services/espelho.py:1205–1208` · `app/relatorios/pdf_espelho.py:417–420`

### RED pela regra e bloqueios

1. **Col82 / 1539.** Folga, 0 min previstos, feriado com dobra. `E06:57:06 S12:56:28 E14:23:18 S15:30:29`. Os dois trechos dão **426,5482522 min**, com zero de intervalo suprimido. O dia vale **7,1091375 h de HE 100% feriado**, incluídas na HE 100% total. O MAIN lavrou zero. No mensal, inconsistências **3→2** e abertos **1→1**, pois FT fica fora do contador de abertos. `main.wrapper:8–11,17,20,22–25` · `obra.wrapper:8–11,17,20,22–25` · `app/ponto/services/dia_pago.py:139–156,261–274,934–939` · `app/ponto/motor_calculo_v2.py:373–374`
2. **Col215 / 183.** Trabalho, 420 min previstos, saída às 20h. `E11:04:03 S16:00:11 E17:00:35 S18:01:10`. Pela L-093, `420 − 356,71275 = 63,28725 min`. A rubrica vale **63,29 min = 1,0548 h de saída antecipada**. O MAIN zerou a rubrica com o turno aberto. Abertos e inconsistências caem de **3→2**. A validade das ocorrências de 07/11 e 11/11 [nao verificado]. `main.wrapper:34–37,43,46,48–51` · `obra.wrapper:34–37,43,46,48–51` · `app/docs/LEIS.md:111` · `app/ponto/motor_calculo_v2.py:1250–1263,1310–1336` · `app/ponto/services/fechamento.py:1123–1126,1221`

- **Contraexemplo à remoção indiscriminada do corte.** Comercial 6x1, corte 21, feriado só em 20. `E18:00 S22:00` em 20 e `E03:00 S07:00` em 21, com vão de 5 h. São **4 h HE100 feriado em novembro e 4 h normais em dezembro**, uma vez cada. Outro controle mantém aberto o turno 07h–17h com intervalo 12h–13h, só `E07:02 S12:01`, consultado às 12h30. Execução dos testes [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:1022–1078` · `app/ponto/tests/test_turno_aberto_de_marcos.py:28–36,50–60`
- **Dependência e `!`.** Os dois casos documentados apontam para código na alimentação da borda, com feriado e previsto já reconhecidos. O desenho começa no recorte compartilhado. Se a implementação tocar `motor_calculo_v2.py`, gravar dado de escala/vínculo ou alterar gravado exportado, exige `!` literal para esse ato. Aval específico para esses atos e situação da exportação [nao verificado]. `main.wrapper:17,20–25,43,46–51` · `obra.wrapper:17,20–25,43,46–51` · `app/ponto/services/fechamento.py:155–173,340–348` · `CLAUDE.md:31–32,117,170–175`

## 03/12 07:02 · sessao bcaa6eeb9fed · - · - · origem=Ronald (tmux)

O censo AST de 785 módulos encontrou 26 chamadas externas à API `core.feriados`, em 15 arquivos. A consulta ORM direta aparece no juiz e no CRUD. Rodei também a catraca de chamadas sem município, que retornou zero violações fora do fallback declarado. [Contrato AST](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/contrato_feriado.py:30)

O filtro da borda tem um chamador, `apurar_por_fatia`, usado pelo mensal, pelo espelho e pelo PDF. A chamada do PDF omite `competencia` e não ativa esse filtro. [Fechamento](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/services/fechamento.py:340) · [Espelho](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/services/espelho.py:1205) · [PDF](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/relatorios/pdf_espelho.py:417)

O contraexemplo registrado usa 6x1 comercial, feriado em 20, corte em 21 e dois turnos separados por cinco horas. A regra exige 4 h de HE 100% feriado em novembro e 4 h trabalhadas sem HE de feriado em dezembro. A variação 6x1→12x36 está marcada `expectedFailure` com `PAREI !`. [RED da borda](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/tests/test_feriado_um_juiz.py:1069) · [Variação](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/tests/test_feriado_um_juiz.py:1087)

## 03/12 07:01 · sessao 4a82be8b3256 · - · - · origem=Ronald (tmux)

- **Fonte de 20/11 para col82 e col215:** o fechamento carrega `Feriado` em lote, resolve o município do posto do vínculo que responde pelo dia e injeta o calendário no motor. A regra de alcance nacional vale mesmo sem município. O código registra 20/11 como nacional. A empresa fornece o corte de competência. A marca `opera_em_feriado` é usada na cobrança do posto e, por propagação, pode ajustar a chave `trabalha_em_feriado` do vínculo, lida na geração de folga dos ciclos elegíveis. `app/ponto/services/fechamento.py:692–698,725–726,752–753,829–845` · `app/core/feriados.py:27–29,57–83,124–132,150–167` · `app/escala/alimentacao.py:228,269–287` · `app/core/views_config.py:112–121,140–146` · `app/ponto/motor_calculo_v2.py:991–1011,1050–1061` · `app/colaboradores/services/feriado_do_posto.py:47–71,170–189,362–371` · `app/escala/models.py:1378–1406`
- **Efeito individual:** col82 vínculo 1539 tem célula folga/0 e FT. A partição consulta dobra e, segundo certeza, a regra de o feriado virar folga. Col215 vínculo 183 tem célula trabalho/420 e período normal. O previsto usa a célula existente. Postos, flags, cargos e linhas efetivas consultadas [nao verificado]. Para col114/278/468, vínculo em 20/11, fonte efetiva, batidas e rubricas [nao verificado]. `main.wrapper:17,20,22,25,43,46,48,51` · `obra.wrapper:17,20,22,25,43,46,48,51` · `app/ponto/calculador/regras.py:426–449` · `app/escala/models.py:1080–1107`
- **Origem e padrão:** `single source of truth / um juiz por pergunta`. `_batidas_na_borda_do_feriado` pergunta ao juiz com o contexto do vizinho e retira as batidas usadas como evidência. O motor volta ao juiz sobre o conjunto reduzido, inclusive pela via que monta períodos. A cura preserva a evidência para o juiz existente e a atribuição de cada turno à sua competência. A rotina de pausa sem volta exige ocorrência posterior, porém o ramo e o carimbo exatos da `S` dos dois casos permanecem [nao verificado]. `app/docs/PLANO-PADROES.md:53–62` · `app/ponto/services/fechamento.py:155–173,227–231,297–307,340–348` · `app/ponto/motor_calculo_v2.py:480–558,944–959,2546–2556,2624–2632,3408–3410` · `app/ponto/turnos.py:1156–1188,1500–1502,1517–1535`
- **Onde a origem é chamada:** mensal e espelho com `competencia`. O PDF também chama `apurar_por_fatia`, mas a chamada omite `competencia`, condição necessária ao ramo. `app/ponto/services/fechamento.py:227–231,859–861` · `app/ponto/services/espelho.py:1205–1208` · `app/relatorios/pdf_espelho.py:417–420`
- **Contraexemplo da regra disponível no código:** corte 21, 6x1 comercial, previsto 0, feriado apenas em 20. E–S 18h–22h em 20 e E–S 03h–07h em 21, com vão de 5h. Espera-se HE100 de feriado de 4h em novembro e 4h simples em dezembro. Com troca 6x1→12x36, a variante escrita está marcada `@expectedFailure` e explicita `PAREI ! FERIADO-L097-MOTOR`. Outro controle preserva 7h de HE100 em um único turno que começa no feriado às 21h e segue até 05h, com pausa 00h–01h e sem pendências. `app/ponto/tests/test_feriado_um_juiz.py:1022–1104` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1282–1289`
- **Dependência:** a divergência dos dois goldens acompanha código/insumo de borda com calendário e escala observados iguais nas duas apurações. Edição de dado de escala/vínculo, toque em `motor_calculo_v2.py` ou alteração do gravado exportado exigem `!`. O aval de inclusão da fatia, por si, não documenta autorização literal desses atos. `main.wrapper:17,20–25,43,46–51` · `obra.wrapper:17,20–25,43,46–51` · `CLAUDE.md:31–32,170–175`

## 03/12 07:01 · sessao 855dc12befe5 · - · - · origem=Ronald (tmux)

- **RED 1, col82, vínculo 1539.** Folga em 20/11, zero previsto, feriado com dobra. E06:57:06–S12:56:28 e E14:23:18–S15:30:29 somam 426,5482522 min com a precisão do dump. O dia vale 7,1091375 h de HE 100% feriado. Inconsistências 3→2, abertos 1→1 porque FT fica fora do grupo normal. `obra.wrapper:8–11,17,20,22–25` · `app/ponto/services/dia_pago.py:139–154,261–274,934–939` · `app/ponto/motor_calculo_v2.py:373–374`.
- **RED 2, col215, vínculo 183.** Trabalho previsto de 420 min até 20h. E11:04:03–S16:00:11 e E17:00:35–S18:01:10 somam 356,71275 min. Pela L-093, a saída antecipada tem teto de 63,29 min, ou 1,0548 h. Abertos e inconsistências 3→2. `obra.wrapper:34–37,43,46,48–51` · `app/ponto/motor_calculo_v2.py:1118–1121,1250–1263,1310–1336` · `app/ponto/services/dia_pago.py:316–323`.
- **Dois controles.** 6x1 na virada, 20/11 feriado E18–S22 e 21/11 comum E03–S07, vão de 5 h. São dois turnos, 4 h HE100 feriado em novembro e 4 h trabalhadas em dezembro. `app/ponto/tests/test_feriado_um_juiz.py:1022–1033,1042–1078`. Em escala 07–17 com intervalo 12–13, E07:02/S12:01 e consulta às 12:30, o turno em pausa segue aberto. `app/ponto/tests/test_turno_aberto_de_marcos.py:28–36,50–60` · `app/ponto/turnos.py:1120–1128,1170–1175`.
- **Origem estrutural provável.** `apurar_por_fatia` já recebe o dia seguinte, mas `_batidas_na_borda_do_feriado` julga os dois dias com contexto e corta o turno externo antes de novo pareamento. O juiz comum exige batida posterior para recuperar uma `S` interna como saída, e o caminho mensal omite o provedor que `turnos_do_colab` usa. Preservar a evidência para o juiz existente e cobrar pelo dia de início, sem duplicar a apuração. O `_intra_dur` e o ramo efetivamente tomado em produção seguem [nao verificado]. `app/ponto/services/fechamento.py:155–173,297–307,340–348` · `app/ponto/turnos.py:1126–1144,1156–1188,1517–1535,2003–2008` · `app/ponto/motor_calculo_v2.py:480–533,944–959,2624–2632`. Padrão **single source of truth / um juiz por pergunta**. `app/docs/PLANO-PADROES.md:49,55–59`.
- **Cadastro.** Célula define trabalho/folga, ciclo e chave do vínculo definem folga por feriado, município do posto no vínculo do dia governa o alcance local. A marca do posto propaga para vínculos semanais vigentes não administrativos. O defeito observado é no contexto da apuração com o feriado já reconhecido. Chaves reais, posto, município e motivo da célula [nao verificado]. Escrita em escala/vínculo ou no motor exigiria `!` específico. `app/escala/models.py:1098–1107,1384–1406` · `app/core/feriados.py:124–132,159–166` · `app/colaboradores/services/feriado_do_posto.py:167–189,362–371` · `CLAUDE.md:117,172–175`.
- **114/278/468.** Sem linhas do juízo18 demonstrando cadastro, batidas, rubricas ou nexo com a borda, ficam [nao verificado]. O registro de col468 em `app/docs/RELATO.md:15496` é de outra sonda. A contagem contém dois casos literais de RED, com execução [nao verificado].

## 03/12 06:59 · sessao 2220bc1d9a31 · TURNO-ABERTO-CLASSE · sonda · origem=Code

RESUMO: c | proximo: `conferir_foto_guardada` só depois de `conferir_base` passar | onde: ta_apply_v8.py:308

Na sonda, a empresa 2 divergiu do recibo em **09 e 10/2026**. Nas duas linhas, o hash cru já divergia e a máscara produziu o mesmo hash. As quatro linhas das empresas 3 e 4 bateram com o recibo. (`ta_apply_v8.py:385–392`, `ta_apply_v8.py:741`)

- `HASH emp=2 comp=09/2026 linhas=463 cru=156f27f2b0cc mascarado=156f27f2b0cc recibo=f59f45f0929f igual_cru=False igual_mascarado=False` (`ta_apply_v8.py:386`)
- `HASH emp=2 comp=10/2026 linhas=533 cru=2928c7a321ed mascarado=2928c7a321ed recibo=14aaf408f4b0 igual_cru=False igual_mascarado=False` (`ta_apply_v8.py:387`)

A guarda exige igualdade nos seis hashes. Os hashes efetivamente lidos pela execução da `sombra_v8` e quais dados mudaram desde o recibo ficam [nao verificado]. (`ta_apply_v8.py:739–741`)

## 03/12 06:55 · sessao 2703918a5049 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO — A sonda compara os seis pares de empresa e competência com o recibo, em uma única transação `READ ONLY`, e aplica a máscara de `observacao` em memória (`ta_apply_v8.py:385-392`, `ta_apply_v8.py:469-474`, `ta_apply_v8.py:723-727`, `bin/sombra_regras_pessoais.py:29-33`, `bin/sombra_regras_pessoais.py:110`). Resultado em PROD [nao verificado].

```python
import hashlib
import json
import re
from hashlib import sha256

from django.db import connection, transaction
from django_tenants.utils import schema_context

from ponto.models import FechamentoMensal


# ta_apply_v8.py:385-392 (anexo).
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


# ta_apply_v8.py:404-405 (anexo).
def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


# ta_apply_v8.py:419-420 (anexo).
def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


# ta_apply_v8.py:436-438 (anexo).
def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


# bin/sombra_regras_pessoais.py:21-24.
MANTER = r'^(\d{4}-\d{2}-\d{2}([T ][0-9:.+Z-]{2,32})?|\d{1,2}:\d{2}(:\d{2})?|[a-z][a-z0-9_]{0,19}|[A-Z]{1,4}|\d+x\d+|True|False|None|\d{1,6}([.,]\d+)?)$'
MASCARADO = r'^(\[[A-Z0-9/_ .-]{2,40}\] ?)?… [0-9a-f]{10}$'
_MANTER, _MASCARADO = re.compile(MANTER), re.compile(MASCARADO)
_MARCADOR = re.compile(r'^(\[[A-Z0-9/_ .-]{2,40}\] ?)')


# bin/sombra_regras_pessoais.py:29-33.
def texto(s):
    if not isinstance(s, str) or s == '' or _MANTER.match(s) or _MASCARADO.match(s):
        return s
    m = _MARCADOR.match(s)
    return '%s… %s' % (m.group(1) if m else '', hashlib.sha1(s.encode('utf-8')).hexdigest()[:10])


def sondar_hashes():
    # bin/sonda_leitura.sh:38-46, bin/sonda_leitura.sh:93-97.
    if connection.vendor != "postgresql" or connection.settings_dict["HOST"] != "saas_db":
        raise RuntimeError("A sonda exige PostgreSQL no host de produção saas_db.")
    if connection.in_atomic_block or not connection.get_autocommit():
        raise RuntimeError("A sonda exige uma transação própria de leitura.")

    # ta_apply_v8.py:469-474 (anexo), app/chamados/tests/cef_c3_sonda.py:20-22.
    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("saas_hasner", "juliani"):
                raise RuntimeError("A sonda exige o banco saas_hasner e o schema juliani.")

        for (emp, mes), recibo in HASH_RECIBO.items():
            # ta_apply_v8.py:723-727 (anexo).
            linhas = valores(FechamentoMensal.objects.filter(
                colaborador__empresa_id=emp, mes=mes, ano=2026,
            ))
            cru = digest(serializar(linhas))

            # bin/sombra_regras_pessoais.py:110, bin/sombra_mascara_pessoal.py:44-55.
            linhas_mascaradas = [
                {**linha, "observacao": texto(linha["observacao"])}
                for linha in linhas
            ]
            mascarado = digest(serializar(linhas_mascaradas))

            print(
                f"HASH emp={emp} comp={mes:02d}/2026 linhas={len(linhas)} "
                f"cru={cru[:12]} mascarado={mascarado[:12]} recibo={recibo[:12]} "
                f"igual_cru={cru == recibo} igual_mascarado={mascarado == recibo}",
                flush=True,
            )


sondar_hashes()
```

## 03/12 06:52 · sessao 664861da6467 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: a guarda parou antes do lote, só em 10/2026 da empresa 2 (`sombra.out:4-10`, `ta_apply_v8.py:306-312`) | proximo: medir os seis hashes em prod, com e sem a transformação de `observacao` (`ta_apply_v8.py:723-727`, `bin/sombra_regras_pessoais.py:29-33`) | onde: `HASH_RECIBO` em `ta_apply_v8.py:385-392`

### 1. De onde vem o esperado

O v8 lê o esperado da constante `HASH_RECIBO`. Para emp. 2, 10/2026, espera `14aaf408f4b0…`; a sombra leu 533 linhas e calculou `6746a6a25edd…`. A guarda compara os seis SHA-256 por igualdade. A contagem é emitida para diagnóstico. `ta_apply_v8.py:385-392, 723-741`; `sombra.out:4-10`.

O RELATO registra que o script foi guardado em `logs/TURNO-ABERTO-CLASSE/apply_v8/ta_apply_v8.py` às 22:20 de 02/12, e que a guarda de 09/10 já existia no v3 às 20:23. O caminho do recibo **original**, quem extraiu os seis hashes, o comando usado e a hora da leitura que produziu `14aaf408…` estão **[nao verificado]**. A foto de reversão é outro artefato. O v8 a grava na sombra antes da guarda, e em `SO_FOTO` só a grava depois da guarda. O destino de prod é `/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json`. `app/docs/RELATO.md:82,211`; `ta_apply_v8.py:277-300,349`; `sombra.out:3`.

O hash cobre todas as linhas de `ponto_fechamentomensal` das empresas 2, 3 e 4, em setembro e outubro de 2026. O FK de `Colaborador` serve para filtrar pela empresa atual. O conteúdo é `pk` mais **todos os campos concretos** de `FechamentoMensal`, em ordem de `pk`: `colaborador_id`, mês, ano, status, horas e rubricas, minutos e dias, DSR, banco, inconsistências, motivos e causa do espelho, `observacao`, `aprovado_por_id` e todos os carimbos, inclusive `criado_em`, `atualizado_em`, `previsto_em` e `derivado_em`. O script serializa com `json.dumps(default=str, ensure_ascii=False, sort_keys=True)` e aplica SHA-256 ao UTF-8. `ta_apply_v8.py:404-405,419-420,436-438,723-727`; `app/ponto/models.py:401-482`.

### 2. A máscara explica a divergência?

**A máscara toca o hash. A causa desta divergência está [nao verificado].** O `--refazer` restaura o dump e roda a máscara pessoal. Ela aplica `R.texto` a `FechamentoMensal.observacao` e grava só essa coluna nas linhas alteradas. Vazio, códigos aceitos e texto já mascarado ficam como estão. Outro texto vira `… <sha1[:10]>`, preservando o marcador inicial quando houver. Isso pode mudar o SHA com as mesmas 533 linhas e os mesmos valores de folha. `bin/sombra.sh:236-273`; `bin/sombra_regras_pessoais.py:21-33,110`; `bin/sombra_mascara_pessoal.py:44-65`; `ta_apply_v8.py:436-438,723-727`.

A regra roda para toda a tabela, sem condição de empresa ou mês. Se o recibo veio do gravado bruto e só esse grupo tinha texto que a regra transformaria no snapshot comparado, o padrão de um único par divergente é compatível com a máscara. A distribuição das observações e a origem bruta ou mascarada do recibo estão **[nao verificado]**. A hora no nome da reversão identifica a execução do v8. O dump pode vir do backup mais recente ou de `--dump-agora`, conforme a chamada. `bin/sombra_mascara_pessoal.py:44-65`; `bin/sombra.sh:239-253`; `ta_apply_v8.py:275-282`; `sombra.out:3-9`.

### 3. Sonda SELECT em prod

Para cada um dos seis pares, emitir `n`, `sha_bruto`, `sha_com_mascara` e a contagem de observações transformadas, sem imprimir o texto. No corpo da sonda, copiar `texto` e seus padrões literalmente de `bin/sombra_regras_pessoais.py:16-33`. A consulta e a serialização são as da guarda. `ta_apply_v8.py:404-405,419-420,436-438,723-727`.

```python
from hashlib import sha256
import json

from django.db.models import F
from ponto.models import FechamentoMensal

def digest(linhas):
    payload = json.dumps(linhas, default=str, ensure_ascii=False, sort_keys=True)
    return sha256(payload.encode("utf-8")).hexdigest()

campos = [
    campo.attname for campo in FechamentoMensal._meta.concrete_fields
    if not campo.primary_key
]
grupos = {(emp, mes): [] for emp in (2, 3, 4) for mes in (9, 10)}
qs = FechamentoMensal.objects.filter(
    ano=2026, mes__in=(9, 10), colaborador__empresa_id__in=(2, 3, 4),
)
for linha in qs.order_by("pk").values("pk", *campos, empresa=F("colaborador__empresa_id")):
    grupos[linha.pop("empresa"), linha["mes"]].append(linha)

for (emp, mes), bruto in sorted(grupos.items()):
    mascarado = [dict(linha, observacao=texto(linha["observacao"])) for linha in bruto]
    mudou = sum(a["observacao"] != b["observacao"] for a, b in zip(bruto, mascarado))
    print(emp, mes, len(bruto), digest(bruto), digest(mascarado), mudou)
```

Se, **para o mesmo snapshot do dump**, o bruto reproduzir `14aaf408…` e a transformação reproduzir `6746a6a25edd…`, a máscara explica o resultado. Se o bruto já divergir de um recibo comprovadamente bruto, comparar as duas fotos por `pk` e por campo, incluindo linhas que entraram ou saíram do filtro de empresa. Uma sonda de hoje mede o estado de hoje. Sem a foto original ou o dump correspondente, a diferença histórica por linha fica **[nao verificado]**. `ta_apply_v8.py:436-438,723-741`; `bin/sombra.sh:239-260`; `sombra.out:5`.

Para atribuir uma alteração em prod, usar a janela entre a leitura **original do recibo** e o snapshot **do dump**. As duas horas estão **[nao verificado]**. No ORM, `q = FechamentoMensal.objects.filter(colaborador__empresa_id=2, mes=10, ano=2026)` é o recorte. Os sinais são estes. `ta_apply_v8.py:723-727`.

| Hipótese | SELECT e interpretação |
|---|---|
| **Reabertura ou aprovação** | Ler `PeriodoFechado.objects.filter(empresa_id=2, mes=10, ano=2026).values("pk", "ativo", "reaberto_em", "reaberto_por_id")`. No `LogAuditoria` da janela, buscar `reabrir_fech_colab` com `objeto_id__in=q.values("pk")`, `reavaliar_vazios` para emp. 2/10 e `editar` de `PeriodoFechado` pelo PK do período. Reabertura individual ou em lote pode mudar status e aprovação sem atualizar `atualizado_em`. Aprovar em lote também pode escrever `observacao`. `app/ponto/services/fechamento.py:1445-1476,1559-1579`; `app/ponto/views.py:1390-1395,1443-1459,1482-1486,1575-1579`. |
| **Regeneração, invalidação ou recálculo** | Ler `q.values("pk", "colaborador_id", "status", "criado_em", "atualizado_em", "previsto_em", "derivado_em", "aprovado_em")` e cruzar com `CelulaDia.objects.filter(colaborador__empresa_id=2, data__range=janela_fechamento(10, 2026, 2), regenerada_em__range=(t0, t1))` e a auditoria `regenerar_celulas_vinculo` dos vínculos desses colaboradores. A regeneração pode chamar recálculo pela competência do fato. Um recálculo pode criar linha ou mover carimbos com rubricas iguais. A invalidação pode apenas zerar um carimbo de frescor. `app/ponto/janelas.py:36-57`; `app/ponto/portas/celula.py:369-394,490-503`; `app/ponto/services/fechamento.py:1050-1054,1237-1262,1287-1290,1752-1758,1793-1801`. |
| **Apply anterior** | O v8 desta execução parou antes do lote. A lista de DML do v8 exclui `FechamentoMensal`. Um apply de **recálculo** é candidato, mas `derivado_em` sozinho não identifica o comando nem o autor. O comando `recalcular_fechamento --apply` tem foto própria em `/app/logs/recalculo/`. A execução anterior e sua autoria estão **[nao verificado]**. `sombra.out:10-12`; `ta_apply_v8.py:306-312,427-429,788-802`; `app/ponto/management/commands/recalcular_fechamento.py:117-147`. |

### 4. O que refazer e qual aval vale

**Refazer a coleta do recibo antes de `SO_FOTO`.** O v8 em `SO_FOTO` já exige o recibo, então serve para gerar a reversão após a conferência. O comando original do recibo está **[nao verificado]**. Para a nova etapa, com nomes propostos para os arquivos da obra, a chamada exata do wrapper é esta. `ta_apply_v8.py:297-300,739-741`; `bin/codex_pergunta.sh:10-13,787-798`.

```bash
CODEX_OBRA=TURNO-ABERTO-CLASSE CODEX_PAPEL=sonda \
  bin/codex_pergunta.sh \
  --sonda logs/TURNO-ABERTO-CLASSE/recibo_v8/sonda.py \
  dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362 \
  logs/TURNO-ABERTO-CLASSE/recibo_v8/pergunta.md \
  logs/TURNO-ABERTO-CLASSE/recibo_v8/resposta.md
```

- **Se for só máscara**, preservar os seis esperados brutos para `SO_FOTO` e `APPLY`, e fornecer ao `SOMBRA_REAL` os seis esperados calculados com a máscara a partir da mesma base verificada. Manter a igualdade integral dos seis hashes na entrada e a comparação integral antes/depois em cada ambiente. Se houver **mudança real**, identificar e registrar o delta em relação ao recibo anterior antes de aceitar a nova base. O RELATO aponta o reensaio em `logs/TURNO-ABERTO-CLASSE/sombra_v8/lanca.sh`. O conteúdo do lançador está **[nao verificado]**. `ta_apply_v8.py:348-349,385-392,739-741,788-802`; `bin/sombra.sh:482-493`; `app/docs/RELATO.md:39,82`.
- **A coleta SELECT não exige aval de apply.** Para saber se a competência está entregue agora, consultar `competencia_entregue(emp, mes, 2026, registro=True)` para 09/10 nas empresas 2, 3 e 4 e para 11 nas empresas 2 e 3. O predicado é TXT vigente. O registro de 02/12 às 19:46 apontava 09 exportada nas três, 10 paga sem export em 2/3 e 11 aberta. O estado atual em prod está **[nao verificado]**. `bin/codex_pergunta.sh:21-27`; `app/folha/export.py:661-699`; `app/docs/RELATO.md:184`.
- **O apply autorizado da obra é o de 11**, condicionado à reversão prévia, à prova de preservação e à prova de frota. O v8 veta 11 entregue em 2 ou 3. Se a investigação pedir correção em **09 guardada**, isso exige `!` pela regra de dinheiro. **10 saiu da guarda** pelo aval GUARDA-10-B-2511. Se houver diferença entre devido e pago à mão, o destino registrado é a lista ao DP. Emitir um novo recibo por SELECT apenas mede esses estados. `app/docs/PROMPTS.md:2967,3358`; `ta_apply_v8.py:350-353,713-718`; `app/ponto/services/fechamento.py:37-50`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:18-34`.

## 03/12 06:48 · sessao 1c26e5176c4f · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

RESUMO: c11 recomposta na cópia sobre `dc4b9867d`, sem commit | proximo: Code executar o recorte e certificar os REDs | onde: app/chamados/models.py:2095 e app/chamados/juizes.py:1617

**Resolução das sete marcas**

- `juizes.py:1617` e `:1629` — `fio_vivo` aceita `agora=None` e `**corte`. Encaminha o instante quando recebido e preserva os demais argumentos do C6.
- `models.py:2049` e `:2084` — `sem_veredito_entre` conserva a projeção temporal da OS6. `pode_fechar` passa o mesmo corte à lista de respostas sem veredito e ao C6. `fechar` aceita `perguntas=` e `agora=` (`models.py:2095`).
- `models.py:2210` e `:2228` — a guarda calcula o instante efetivo sob a trava no modo por pergunta, filtra as respostas pendentes pela seleção e usa o mesmo corte para escolher as vivas.
- `models.py:2304` e `:2315` — o carimbo, a releitura final e o signal recebem o instante efetivo. O mesmo `save` grava a seleção e mantém em `fechada_em` o relógio do ato, preservando a ordem dos fechamentos (`models.py:2330`).

A migration `0059` está idêntica à da c10. O `MAPA.md` passou de 171 para 172 portas de escrita ao somar a rota da C7 à contagem do main (`chamados/migrations/0059_disputa_selecao_do_fechamento.py:9`, `docs/MAPA.md:236`, `chamados/urls.py:24`).

**Verificação local e RED**

- Três testes estáticos passaram. Trocar `except RecusaDaPorta` por `except ValueError` derrubou o teste da view. Remover o descarte do prefetch derrubou o teste Q4(b). O teste estático da guarda da OS6 passou com `**corte` (`chamados/tests/test_c7_tela_admin_encerra.py:786`, `chamados/tests/test_f5_v4_guarda_sob_trava.py:351`, `chamados/tests/test_contract_dedup_status.py:135`).
- Quatro cenários em memória, com dublês de ORM, passaram. Os mutantes falharam ao reler o relógio com `agora` já injetado, omitir o corte da guarda inicial, omiti-lo da releitura final, entregar ao signal o instante anterior à compensação ou gravar o instante compensado em `fechada_em` (`chamados/models.py:2093`, `:2215`, `:2278`, `:2330`, `:2338`).
- O recorte Django e os REDs de integração seguem **[não verificado]**. `suite.sh --dir --only` usa rede e pode recorrer ao Docker. As regras da volta também vedam o commit, por isso a entrega ficou na cópia (`bin/suite.sh:320`, `:436`, `:564`, instruções da volta).

LEI-AKITA: origem=app/chamados/models.py, testemunha=juizes de chamados, RED=chamados.tests.test_c7_tela_admin_encerra, quem-mais-le=leitores de fio_vivo/pode_fechar/fechar/respostas_sem_veredito, juizes novos=0, padrao=Single Source of Truth

## 03/12 06:47 · sessao d2cf69bd6c8e · E4C-F5-82-FALTA · leitura · origem=Code

RESUMO: C2 (b), teste preso a um recorte de 2.200 caracteres. Smoke (b), `Chromium encerrou (0)` | proximo: testar o contrato da janela pelo GET | onde: `app/chamados/tests/test_c2_endpoints_janela.py:58`, `app/core/tests/smoke_feriado_chromium.js:41`

1. **C2 — (b), fragilidade do teste.** A asserção exige o literal `chamados_visiveis_colab` nos primeiros 2.200 caracteres a partir de `def api_chamados_v2`. A segunda asserção proíbe `[:30]` no mesmo trecho. A primeira falha porque o recorte acaba em `chamados_visiveis_c`, quatro caracteres antes do fim do nome. O GET ainda importa e chama o juiz da janela. (`app/chamados/tests/test_c2_endpoints_janela.py:58–66`, `app/api/views.py:965`, `app/api/views.py:1006–1007`)

   Na cópia, o import de `chave_ordem_pergunta` fica antes do juiz da janela e serve para ordenar as perguntas por chamado. A remoção **em memória** só dessa linha já faz o literal caber no recorte. O delta exato da c14 contra o merge-base com `dc4b9867d` fica **[nao verificado]**. A cópia foi extraída por `git archive` e `git merge-base` retornou `not a git repository`. (`app/api/views.py:998–1007`, `app/api/views.py:1037–1038`, `bin/codex_pergunta.sh:775–781`)

2. **Smoke — (b), Chromium, mesma assinatura registrada na tri12.** A linha da saída é `Error: Chromium encerrou (0)` (`/app/core/tests/smoke_feriado_chromium.js:41:49`). O Node retornou `1` em `_mede`, antes de o teste conferir a exceção simulada. A assinatura deste anexo é a de encerramento. A causa do encerramento fica **[nao verificado]**. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:619–620`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764–767`, `app/docs/RELATO.md:155`, `app/docs/RELATO.md:162`)

3. **Nenhum (a) identificado nestas duas falhas.** Para o C2, a próxima volta pode conferir pelo GET se a lista segue o juiz da janela e devolve mais de 30 chamados elegíveis. (`app/chamados/tests/test_c2_endpoints_janela.py:58–66`, `app/api/views.py:1002–1007`, `app/api/urls.py:73`)

## 03/12 06:47 · sessao a5fbc3ba70d7 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: `hash_09_10_antes` barrou a sombra por divergência só em 10/2026 da empresa 2, com zero commits (`sombra.out:4–12`) | proximo: refazer a medida de referência da etapa `ANTES` e validar o recibo antes de repetir o ensaio | onde: `conferir_base` → `exigir` (`sombra.out:39–42`) [nao verificado]

1. **O que compara.** O anexo mostra que `conferir_base` exige que os SHA-256 de fechamento medidos na fase `ANTES`, por empresa e competência, coincidam com os esperados do recibo (`igual_recibo`). O medido vem do banco `sombra`, no schema `juliani`, onde `--rodar` executa o script. O RELATO identifica a guarda original como hash de `FechamentoMensal` de 09/10. O v8 está referenciado em `logs/`, fora desta cópia por `git archive`. A chave ou constante que fornece o esperado, o arquivo de origem do recibo e os campos exatos que entram no hash ficam [nao verificado]. `sombra.out:4–10,39–42`, `bin/sombra.sh:483–492`, `app/docs/RELATO.md:82,211`, `.gitignore:53`, `bin/codex_pergunta.sh:775–781`

2. **Por que parou.** A empresa 2 em **10/2026** deu `igual_recibo: false`, com **533 linhas** e SHA-256 `6746a6a25edd…`. Setembro bateu nas três empresas, e outubro bateu nas empresas 3 e 4. Isso estabelece uma diferença entre a sombra e o recibo naquele recorte. A base e a hora do carimbo esperado, o que mudou no conteúdo e se houve alteração em **prod** desde o carimbo ficam [nao verificado]. O `--refazer` restaura os backups selecionados e aplica máscaras. Uma delas alcança `FechamentoMensal.observacao`. Se esse campo entrou no hash ou explica a divergência fica [nao verificado]. `sombra.out:4–9`, `bin/sombra.sh:248–273`, `bin/sombra_regras_pessoais.py:110`, `bin/sombra_mascara_pessoal.py:44–65`

3. **Como avançar.** Sim. A guarda interrompeu o lote diante de uma base que divergiu da referência, com zero commits e 21 pendentes. A etapa a refazer é a **medição `ANTES` de 09/10**, com a mesma rotina de hash do v8 e na base que vai receber a execução. Para o ensaio, a nova referência deve vir da sombra já restaurada e mascarada. Para o apply em prod, a referência precisa ser validada em prod em leitura, pela etapa de hash antes/depois da **DINHEIRO 1(b)**. A cópia fornece o envelope `bin/sonda_leitura.sh [--sombra] <arquivo.py>`. O comando específico da obra que gera o recibo esperado, inclusive se `SO_FOTO` faz isso, fica [nao verificado]. O carimbo de `--refazer` registra o estado da sombra, e o SHA divergente do anexo serve para diagnosticar a recusa. `sombra.out:5,10–12`, `bin/sombra.sh:301–305`, `bin/sonda_leitura.sh:4–5`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–23`

## 03/12 06:40 · sessao 546c16309ab3 · RAMO2-HERANCA-VAO · construtor · origem=Code

RESUMO: NAO SEPARA -- o filtro literal do main retira o par de 300 min que o RED exige manter em 20/11 (`b81fa076e:app/ponto/services/fechamento.py:170`, `ponto/tests/test_ramo2_heranca_vao.py:730`) | proximo: Ronald decidir qual regra prevalece nesse caso | onde: `ponto/services/fechamento.py:390`

No caso do RED, o primeiro par vai de 20/11 às 22h a 21/11 às 02h. O segundo vai de 06h a 11h, após um vão de 4h. O juízo do vínculo anterior atribui o segundo par a 21/11, enquanto o juízo do vínculo seguinte o atribui a 20/11. Sem acordo entre os dois, a herança mantém o segundo par em 20/11. O filtro do main consulta o vínculo da fatia e retira as duas batidas do segundo par antes de o motor aplicar a herança. [Caso do RED](ponto/tests/test_ramo2_heranca_vao.py#L708) · [Consulta aos dois vínculos](ponto/services/fechamento.py#L365) · [Regra de herança](ponto/motor_calculo_v2.py#L2595)

Ensaiei o encaixe em memória, com substitutos para as dependências de Django e sem acesso ao banco. O RED existente passou no HEAD e falhou na asserção de 20/11 com a chamada restaurada: esperava **240 + 300 min** e recebeu **240 min**. A retirada da chamada é o mutante que devolve os 300 min nesse ensaio. A cópia ficou sem alterações. [Asserção](ponto/tests/test_ramo2_heranca_vao.py#L730) · [Entrada do motor](ponto/services/fechamento.py#L390)

- **VOLTA-(c), ensaiado em memória.** Corpo literal do main (`b81fa076e:app/ponto/services/fechamento.py:155`), cortes por competência (`:225`) e chamada depois de montar `batidas_fatia`, antes de `calcular_mes` (`:340`). A chamada é o ponto em que o RED perde o par.
- **FICA-HERANCA.** A coleta dos dois juízos e a entrega de `_turnos_na_virada` ao motor preservam a regra testada. Manter o par com o filtro ativo exigiria contrariar a decisão de retirada do main nesse caso. [Coleta dos juízos](ponto/services/fechamento.py#L345) · [Entrega ao motor](ponto/services/fechamento.py#L393)

Suite do Code [nao verificado]. O comando com `--dir` usa a pista remota. [bin/suite.sh:321](../bin/suite.sh#L321)

```bash
bin/suite.sh --dir /home/ronald/wt-codex-ramo2-heranca-vao-000938 --only "ponto.tests.test_fechamento_escritor_guardas ponto.tests.test_composicao_de_fatias_e_total ponto.tests.test_janela_fechamento_corte ponto.tests.test_dupla_contagem_dia20 ponto.tests.test_ramo2_heranca_vao ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_um_juiz_porta ponto.tests.test_feriado_l097_c11 ponto.tests.test_dia_da_jornada_e_legivel ponto.tests.test_espelho_tela_le_o_juiz_do_dia ponto.tests.test_motor_partido_dia_do_turno ponto.tests.test_noturno_v8_ft_no_dia_da_lavra ponto.tests.test_o116_lavratura_le_o_dia_do_motor core.tests.test_medida_turno_do_par relatorios.tests.test_falta_um_significado relatorios.tests.test_pdf_nao_calcula relatorios.tests.test_ramo2_c15_pdf"
```

## 03/12 06:39 · sessao f2b24ca6830c · SITUACAO-LEITOR-CRU · leitura · origem=Code

RESUMO: FORA=0 (ferias=0, deduzido) | proximo: seguir com a avaliação do item 2, preservando a regra de cada guarda | onde: saída de s.py:2–6, app/api/views.py:403 e :116, app/api/views_core.py:389 e :172

**Saída literal de `s.py`** — linhas 1–6 do dado fornecido, contando a partir de `CHOICES`.

```text
CHOICES ['ativo', 'afastado', 'ferias', 'desligado']
SITUACAO 'afastado' n=11
SITUACAO 'ativo' n=544
SITUACAO 'desligado' n=419
TOTAL 974 universo 974
FORA_DE_ATIVO_AFASTADO_DESLIGADO 0
```

`ferias=0` é deduzido do total fora da lista e da soma `11 + 544 + 419 = 974`. A sonda não imprimiu uma linha `SITUACAO 'ferias'`. `saída de s.py:2–6`

**Batida e juiz na cópia**

- **BARRA.** Com `situacao='ferias'`, `api_bater_ponto` devolve HTTP **403** com `codigo='colab_ferias'`. A segunda implementação da API faz o mesmo. [app/api/views.py:403](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/api/views.py:403) · [app/api/views_core.py:389](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/api/views_core.py:389)
- **`esta_desligado` devolve `False`** para `ferias`. O juiz testa igualdade com `'desligado'`. [app/colaboradores/services/desligamento.py:32](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/colaboradores/services/desligamento.py:32)

**Outras guardas**

- **Refresh JWT, nas duas implementações:** exige `ativo` e barra `ferias` com HTTP **401**, `detail='colaborador desligado'`. Uma troca direta por `esta_desligado` também faria `afastado` passar por essa guarda. A sonda contou **11** nesse valor. [app/api/views.py:116](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/api/views.py:116) · [app/api/views_core.py:172](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/api/views_core.py:172) · [app/colaboradores/services/desligamento.py:32](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/colaboradores/services/desligamento.py:32) · `saída de s.py:2`
- **Login API e web:** o helper compartilhado exige `ativo` e recusa `ferias` com `colab_inativo`. As duas APIs devolvem HTTP **403** e o login web exibe o erro no formulário. [app/api/login_helpers.py:141](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/api/login_helpers.py:141) · [app/api/login_helpers.py:38](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/api/login_helpers.py:38) · [app/api/views.py:211](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/api/views.py:211) · [app/api/views_core.py:197](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/api/views_core.py:197) · [app/core/views.py:53](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/views.py:53) · [app/core/views.py:72](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/views.py:72)
- **Batida web:** na triagem, o antigo ramo para `situacao == 'ferias'` aparece em comentário. A leitura crua no aviso de afastamento testa `afastado`, e `ferias` não aciona esse ramo. [app/ponto/views.py:279](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/views.py:279) · [app/ponto/services/triagem_batida.py:68](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/services/triagem_batida.py:68) · [app/ponto/services/afastado_avisa.py:41](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/services/afastado_avisa.py:41)

Hash Git da cópia [nao verificado]. `git rev-parse HEAD` retornou `fatal: not a git repository (or any of the parent directories): .git`.

## 03/12 06:35 · sessao 47e98eadced2 · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

RESUMO: B08 reforçado, duas regressões corrigidas na grade e dois selos de diagrama conferidos em memória | proximo: Code roda o recorte e certifica os REDs, depois revisão do opus [nao verificado] | onde: `app/escala/utils.py:1270`, `app/ponto/tests/test_dst_l2_cartorio_pergunta_ao_juiz.py:135`, `app/docs/ARQUITETURA.mmd:240`

1. **B08.** A expectativa antiga de `ausencia` ficou superada pela cura da volta 16. A parcial paga conserva a jornada como `trabalho`, conforme o caso da madrugada, e a regra do aval EMIS-ORDEM de 31/10 cobra o restante. O teste agora exige 08:00 e 12:00 dispensadas, 13:00 e 17:00 apagadas, `n_missing=2` e chamado vivo. O teor integral do ver15 fica [nao verificado]. `app/chamados/juizes.py:484`, `app/ponto/tests/test_abono_parcial_madrugada_d1.py:121`, `app/ponto/tests/test_dst_l2_cartorio_pergunta_ao_juiz.py:135`
2. **Órfã das 23:45, nas duas classes do anexo.** O teste antigo está certo. Pelo aval PARCIAL-BORDA-V2-2511, a S no início da parcial dá `fora`. A volta 16 reinseria na linha D a E das 23:45:40, encaixada pela grade em D+1. Corrigi a origem para o pareador suplementar a linha só a partir da meia-noite seguinte, preservando a leitura da madrugada da jornada. A asserção `fora` foi mantida. `app/docs/CORTES.md:648`, `app/escala/utils.py:1177`, `app/escala/utils.py:1270`, `app/ponto/tests/test_parcial_borda_v2_direcao.py:263`
3. **C2b.** O teste antigo está certo. Pelo corte de 13/09, a ausência aprovada prevalece sobre a folga. A grade volta a projetar `tipo_dia='ausencia'` com `cobertura_parcial=True`. O teste mantém as exigências de `ausencia_id`, veredito `concorde` e marcador `sem_adesao` até o rejulgamento. `app/docs/TICKETS.md:1225`, `app/escala/utils.py:1294`, `app/ponto/tests/test_x1_folga_sem_adesao.py:121`
4. **Diagrama e MAPA.** Rodei `PYTHONDONTWRITEBYTECODE=1 python3 -` em `app/`, chamando `core.management.commands.gerar_diagrama.gerar()` pelo stdin. Com o Django indisponível localmente, carreguei `CHAVES_DO_ATO` por AST e alimentei o gerador com os totais de portas já registrados no MAPA. O recenso pelo resolvedor Django fica [nao verificado]. A única aresta nova liga `Ausencia` a `_cartorio_pre_save_ausencia`. O contador passou de 4 para 5, e o MAPA ganhou a entrada do mesmo `pre_save`. `app/core/management/commands/gerar_diagrama.py:841`, `app/core/management/commands/gerar_diagrama.py:911`, `app/ponto/signals.py:156`, `app/docs/ARQUITETURA.mmd:240`, `app/docs/MAPA.md:34`, `app/docs/MAPA.md:237`

**RED-CERTO.** Nas sondas em memória, forçar `ausencia` no B08 derrubou a expectativa de `trabalho`, e suprimir a dispensa dos marcos produziu 4 faltantes em vez de 2. Retirar o filtro da meia-noite fez a órfã dar `dentro`. Retirar o ramo da folga devolveu `folga` no C2b. Os dois selos do diagrama passaram com o mesmo censo de portas em memória, incluindo a rejeição da aresta fictícia. `app/escala/utils.py:1275`, `app/escala/utils.py:1295`, `app/escala/utils.py:1306`, `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/core/tests/test_selo_diagrama_do_codigo.py:85`

O recorte em memória passou 11 testes de colisão, incluindo os três invariantes, e 35 testes da catraca. Na catraca, atualizei apenas os endereços deslocados. Os tetos do `SeloChokepointEscritaTest` ficam como na base. A execução ORM dos seis FAILs, dos REDs restantes e do selo de teto fica [nao verificado]. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:114`, `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:123`, `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:140`, `app/core/tests/test_medida_turno_do_par.py:289`, `app/ponto/tests/test_selo_chokepoint_escrita.py:322`, `bin/suite.sh:26`

```bash
bin/suite.sh --dir /home/ronald/wt-codex-abono-x-saida-antecipada-045441 --only "ponto.tests.test_dst_l2_cartorio_pergunta_ao_juiz ponto.tests.test_parcial_borda_v2_direcao ponto.tests.test_x1_folga_sem_adesao core.tests.test_selo_diagrama_do_codigo ponto.tests.test_abono_parcial_abate_a_ponta ponto.tests.test_abono_parcial_madrugada_com_abono_em_d ponto.tests.test_abono_parcial_madrugada_d1 ponto.tests.test_aus_celula_pelo_juiz ponto.tests.test_cobparc_marco_no_periodo ponto.tests.test_cobparc_v4_procedentes escala.tests.test_cobertura_parcial_periodo escala.tests.test_cobparc7_legacy_carrega_parcial core.tests.test_medida_turno_do_par ponto.tests.test_selo_chokepoint_escrita"
```

## 03/12 06:33 · sessao 53bd37641a81 · - · - · origem=Ronald (tmux)

O teste da órfã está certo. A grade entrega a S das 23:45 na linha D e a E das 23:45:40 na linha D+1. O suplemento da volta 16 reintroduzia a E na linha D pelo pareador. A prova em memória reproduziu `dentro` na volta 16 e `fora` com o suplemento restrito às batidas a partir da meia-noite seguinte. Mutante proposto para o RED existente é retirar o filtro de meia-noite. `escala/utils.py:1177-1188`, `escala/utils.py:1270-1284`, `ponto/tests/test_parcial_borda_v2_direcao.py:215-267`, `docs/CORTES.md:648`.

C2b conserva `ausencia` na projeção da folga, com cobertura parcial, veredito `concorde` e marcador de adesão. A precedência A2 e o teste em memória sustentam essa leitura. `ponto/precedencia.py:45-51`, `escala/utils.py:1291-1299`, `ponto/tests/test_e3_nb_impressao_memoria.py:372-384`.

A catraca executou 35 testes em memória e o módulo de impressão executou 24. Suite Django e integração ORM [nao verificado]. `core/tests/test_medida_turno_do_par.py:28-79`, `ponto/tests/test_e3_nb_impressao_memoria.py:1-5`.

## 03/12 06:31 · sessao f77dee782760 · - · - · origem=Ronald (tmux)

O recorte cobre os seis FAILs, todos os módulos de teste tocados nas voltas 13–16 e o selo de teto. Os três invariantes estão em `ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:114`, `:123` e `:140`. O comando foi enviado ao agente principal. `bin/suite.sh:26` encaminha esse recorte à pista por SSH, por isso o resultado Django fica [nao verificado].

Em memória, o gerador acrescentou somente `Ausencia --> _cartorio_pre_save_ausencia` e passou de quatro para cinco receivers em `docs/ARQUITETURA.mmd:240`. O MAPA ganhou o registro do mesmo receiver em `docs/MAPA.md:34`. O censo de portas manteve os números que já constavam em `docs/MAPA.md:236`, pois a instalação local carece de `django.core` e `django.conf`. A obtenção desses números pelo resolvedor Django fica [nao verificado].

O aval `ABONO-COBERTURA-0303-0400` aparece em `escala/utils.py:1237`, `ponto/services/credito_parcial.py:24` e `ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:155`. O teor literal do laudo ver15 fica [nao verificado].

## 03/12 06:30 · sessao 3aaee0b0dfc5 · FLAKE-SMOKE-CHROMIUM · leitura · origem=Code

## (a) Interceptação e corrida

O helper usa CDP por pipe. Quando recebe fixtures, habilita `Fetch.enable` para `*` no estágio `Request`, antes de `Page.navigate`. Para cada `Fetch.requestPaused`, usa o `requestId` e o `sessionId` do evento. Responde a GETs da origem virtual com `Fetch.fulfillRequest` (fixture, estático ou 404) e bloqueia os demais pedidos com `Fetch.failRequest`. O helper envia um comando terminal por evento de pausa. [smoke_feriado_chromium.js:18](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:18) · [smoke_feriado_chromium.js:58](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:78) · [smoke_feriado_chromium.js:110](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:110)

**`Invalid InterceptionId.` nasce no Chromium quando o comando chega e o ID já está ausente da tabela de interceptações.** Cancelar o pedido entre a pausa e o comando produz essa condição. Enviar um segundo comando depois que o primeiro removeu o ID também produz. O timeout local de 30 s segue outro ramo, com mensagem própria. [Chromium `devtools_url_loader_interceptor.h:256`](https://chromium.googlesource.com/experimental/chromium/src/%2B/HEAD/content/browser/devtools/devtools_url_loader_interceptor.h#256) · [Chromium `devtools_url_loader_interceptor.cc:1192`](https://chromium.googlesource.com/experimental/chromium/src/%2B/HEAD/content/browser/devtools/devtools_url_loader_interceptor.cc#1192) · [Chromium `devtools_url_loader_interceptor.cc:1987`](https://chromium.googlesource.com/experimental/chromium/src/%2B/HEAD/content/browser/devtools/devtools_url_loader_interceptor.cc#1987) · [smoke_feriado_chromium.js:113](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:113)

Na ausência, `aguardando o GET após o clique` é a última etapa publicada pela sonda. O helper copia `mensagem.error.message` para `motivo`, sem registrar o comando, o ID ou a URL rejeitados. A hipótese é que a recarga cancelou uma requisição entre a pausa e a resposta. Qual pedido perdeu o ID e se houve cancelamento ou comando duplicado ficam **[nao verificado]**. No feriado, `red12` registra `Chromium encerrou (0)`. O helper tem uma corrida de encerramento demonstrável: só observa a rejeição de `responde()` e só marca a intenção de encerrar quando há `urlRecarga`, argumento que o feriado omite. Se o `exit(0)` daquele log veio antes da medição ou durante a limpeza fica **[nao verificado]**. [Ausência:35](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) · [Helper:34](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:34) · [Helper:51](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:51) · [Helper:132](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:132) · [Feriado:566](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566) · [red12:4568](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/red12/suite.log:4568)

## (b) Censo no hash solicitado

**Sim, ambos chamam `smoke_feriado_chromium.js`.** O `git grep -n -w -e CHROMIUM_JS -e smoke_feriado_chromium` no commit encontrou **zero outros módulos de teste** que chamam esse helper. Por método, são **12 usuários** nos dois módulos: 2 da ausência e 10 do feriado. Tomando como referência o caso da ausência citado e o `test_MORDE_excecao_na_medicao` do `red12`, são **10 outros métodos**. [Ausência:162](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/test_smoke_clique_ausencia_efeito.py:162) · [Ausência:175](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/test_smoke_clique_ausencia_efeito.py:175) · [Feriado:34](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:34) · [Feriado:588](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:588) · [Feriado:764](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764)

## (c) Logs adicionais

Nos 140 arquivos que batiam com `logs/*/*/suite.log`, `Invalid InterceptionId.` apareceu só nos dois citados. Houve **cinco logs adicionais** com `FAIL` no módulo do feriado. [SITUACAO-LEITOR-CRU/inteira2/suite.log:7878](/home/ronald/saas-hasner/logs/SITUACAO-LEITOR-CRU/inteira2/suite.log:7878) · [E4C-F5-82-FALTA/red12/suite.log:4481](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/red12/suite.log:4481)

| `suite.log` | Falha | [nao verificado]
|---|---|
| [ABONO-X-SAIDA-ANTECIPADA/inteira15:7931](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/inteira15/suite.log:7931) | `test_MORDE_gatilho_ausente`, [Chromium encerrou (0):7984](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/inteira15/suite.log:7984) |
| [CRON-NAO-CABE-SOMBRA-87-MIN/inteira1:7852](/home/ronald/saas-hasner/logs/CRON-NAO-CABE-SOMBRA-87-MIN/inteira1/suite.log:7852) | `test_MORDE_painel_sobre_o_gatilho`, [Chromium encerrou (0):7905](/home/ronald/saas-hasner/logs/CRON-NAO-CABE-SOMBRA-87-MIN/inteira1/suite.log:7905) |
| [FERIADO-BOTAO-CORTADO/s4:13](/home/ronald/saas-hasner/logs/FERIADO-BOTAO-CORTADO/s4/suite.log:13) | `test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas`, [5 subtestes:85](/home/ronald/saas-hasner/logs/FERIADO-BOTAO-CORTADO/s4/suite.log:85) |
| [FERIADO-BOTAO-CORTADO/s6:8](/home/ronald/saas-hasner/logs/FERIADO-BOTAO-CORTADO/s6/suite.log:8) | Mesmo método, [4 subtestes:46](/home/ronald/saas-hasner/logs/FERIADO-BOTAO-CORTADO/s6/suite.log:46) |
| [FERIADO-BOTAO-CORTADO/s7:13](/home/ronald/saas-hasner/logs/FERIADO-BOTAO-CORTADO/s7/suite.log:13) | Mesmo método, [5 subtestes:61](/home/ronald/saas-hasner/logs/FERIADO-BOTAO-CORTADO/s7/suite.log:61) |

## (d) Cura no helper, em cinco linhas

1. Sirva as fixtures e os estáticos por HTTP em `127.0.0.1` com porta efêmera, eliminando as pausas `Fetch` e seus IDs desse caminho. [Helper:78](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:78)
2. Abra a página inicial nessa origem e deixe o clique disparar o `location.reload()` real, com o GET atendido pela fixture da URL filtrada. [ausencias.html:267](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/templates/ponto/ausencias.html:267) · [Fixture da ausência:156](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/test_smoke_clique_ausencia_efeito.py:156)
3. Correlacione o `pronto` à sessão, ao frame principal e ao contexto do documento esperado. Na ausência, exija o documento do GET de recarga. [Helper:54](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:54) · [REDs de recarga:155](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/test_smoke_feriado_chromium.py:155)
4. Observe todos os comandos CDP e propague erros com método, sessão, etapa e URL quando disponível. Trate saída do Chromium antes do veredito como falha do instrumento. [Helper:34](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:34) · [Helper:70](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:70)
5. Marque o encerramento planejado para ambos os consumidores antes de fechar o pipe e recolher o Chromium. Publique um único veredito. [Helper:128](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/core/tests/smoke_feriado_chromium.js:128) · [RED de encerramento:70](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/test_smoke_feriado_chromium.py:70)

**RED determinístico existente, na c5 da PISTA3.** O filho CDP controlado entrega o binding `pronto` antes da rejeição do `Fetch.fulfillRequest` da recarga. A c4 publicou sucesso indevido. A c5 devolveu a rejeição e saiu com código 1. Há também o RED com Fetch pendente durante o encerramento planejado. A reprodução, em Chromium real, da invalidação específica vista nos dois logs da ausência segue **[nao verificado]**. [RED da recarga:164](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/test_smoke_feriado_chromium.py:164) · [Verificação c5:9](/home/ronald/saas-hasner/logs/PISTA3-CHROMIUM-SAI/ver_c5/r.md:9) · [RED de encerramento:70](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/test_smoke_feriado_chromium.py:70)

## 03/12 06:29 · sessao 79c85e7f70b8 · - · - · origem=Ronald (tmux)

- **B08** deve esperar `trabalho`. A declaração tem abono e cobre parte da jornada. A grade dispensa 08:00 e 12:00 e mantém 13:00 e 17:00 apagadas. Preserve a cobrança viva. O aval EMIS-ORDEM de 31/10 está registrado em `chamados/juizes.py:505`, e a expectativa de `trabalho` já está nos testes da volta 16 em `ponto/tests/test_abono_parcial_madrugada_d1.py:125` e `escala/tests/test_cobertura_parcial_periodo.py:342`. Mutante de rótulo que força `ausencia` mata a nova expectativa em `ponto/tests/test_dst_l2_cartorio_pergunta_ao_juiz.py:139`.
- **C2b** deve continuar esperando `ausencia` e `cobertura_parcial=True` sobre folga, com ID e marcador `sem_adesao` preservados. O corte Ronald de 13/09 define a precedência em `docs/TICKETS.md:1225`, e a regra do marcador consta em `docs/relato_fio_e0_v4_e3_x1.txt:21`. Corrigir a origem em `escala/utils.py:1293` com `if preserva_b5s or dia.get('tipo_dia') == 'folga':`. Mutante que apaga a condição da folga restaura a falha em `ponto/tests/test_x1_folga_sem_adesao.py:133`. O mutante preexistente do marcador permanece em `ponto/tests/x1_mutantes.py:45`.
- As referências de linha da catraca em `core/tests/test_medida_turno_do_par.py:289` precisam acompanhar qualquer deslocamento da grade. Execução ORM e mutantes [nao verificado].

## 03/12 06:09 · sessao 83730e56d3e1 · RAMO2-HERANCA-VAO · leitura · origem=Code

**Col82 — OBRA CERTA: 7,1091 h de HE 100% em 20/11. Col215 — OBRA CERTA: 1,0548 h de saída antecipada em 20/11 e correção mensal de 3 para 2 nos dois contadores.** `main.wrapper:22–25,46–51` · `obra.wrapper:22–25,46–51`

### Col82 · vínculo 1539 · MotorComercial

| Dia | Batidas locais (UTC−03, à precisão de segundos) | Célula e feriado | Turno semanal → jornada no MAIN / na OBRA | JSONDUMPs de `main.wrapper` e `obra.wrapper`, nas mesmas linhas |
|---|---|---|---|---|
| 19/11 | E 06:56:57 · S 13:01:35 · E 14:30:29 · S 15:50:32 | Trabalho, 440 min. `hi/hii/hfi/hf` 07:00 / 14:00 / 15:30 / 15:50. Feriado não. | Semanal fechado em 19. Fechado e normal em 19 nos dois. | `4–7 batida`, `16 celula`, `19 pareamento_semanal`, `20 fatia`, `21 periodo_motor`, `24 dia` |
| 20/11 | E 06:57:06 · S 12:56:28 · E 14:23:18 · S 15:30:29 | Folga, 0 min, sem marcos. Feriado sim. | Semanal fechado em 20. MAIN aberto em 20, sem saída. OBRA fechado em 20, com a saída das 15:30:29. FT de feriado nos dois. | `8–11 batida`, `17 celula`, `19 pareamento_semanal`, `20 fatia`, `22 periodo_motor`, `25 dia` |
| 21/11 | E 06:57:28 · S 13:00:32 · E 14:30:04 · S 15:50:04 | Trabalho, 440 min. `hi/hii/hfi/hf` 07:00 / 14:00 / 15:30 / 15:50. Feriado não. | Semanal fechado em 21. Fechado e normal em 21 nos dois, na competência 12. | `12–15 batida`, `18 celula`, `19 pareamento_semanal`, `26 fatia`, `27 periodo_motor`, `29 dia` |

### Col215 · vínculo 183 · MotorComercial

| Dia | Batidas locais (UTC−03, à precisão de segundos) | Célula e feriado | Turno semanal → jornada no MAIN / na OBRA | JSONDUMPs de `main.wrapper` e `obra.wrapper`, nas mesmas linhas |
|---|---|---|---|---|
| 19/11 | E 12:00:04 · S 16:00:04 · E 17:00:18 · S 20:00:35 | Trabalho, 420 min. `hi/hii/hfi/hf` 12:00 / 16:00 / 17:00 / 20:00. Feriado não. | Semanal fechado em 19. Fechado e normal em 19 nos dois. | `30–33 batida`, `42 celula`, `45 pareamento_semanal`, `46 fatia`, `47 periodo_motor`, `50 dia` |
| 20/11 | E 11:04:03 · S 16:00:11 · E 17:00:35 · S 18:01:10 | Trabalho, 420 min. `hi/hii/hfi/hf` 12:00 / 16:00 / 17:00 / 20:00. Feriado sim. | Semanal fechado em 20. MAIN aberto em 20, sem saída. OBRA fechado em 20, com a saída das 18:01:10. Grupo normal nos dois. | `34–37 batida`, `43 celula`, `45 pareamento_semanal`, `46 fatia`, `48 periodo_motor`, `51 dia` |
| 21/11 | E 12:00:03 · S 16:00:18 · E 17:00:06 · S 20:00:45 | Trabalho, 420 min. `hi/hii/hfi/hf` 12:00 / 16:00 / 17:00 / 20:00. Feriado não. | Semanal fechado em 21. Fechado e normal em 21 nos dois, na competência 12. | `38–41 batida`, `44 celula`, `45 pareamento_semanal`, `52 fatia`, `53 periodo_motor`, `55 dia` |

### O que mudou

- **Mudou o fechamento do turno de 20/11 dentro da fatia mensal.** Em ambos os colaboradores, `dia_motor` e `dia_lavra` coincidem nos dois lados. Os vãos entre jornadas consecutivas ficam entre 15 e 18 horas, acima do limite de 6 horas para herança. Na OBRA, as quatro batidas de 21 chegam à fatia de novembro como contexto, e o turno de 21 segue apurado em dezembro. O MAIN entrega ao motor de novembro somente as batidas de 19 e 20 entre os dias sondados. `main.wrapper:20–22,26–27,46–48,52–53` · `obra.wrapper:20–22,26–27,46–48,52–53` · `app/ponto/motor_calculo_v2.py:2600–2632`
- **O próprio feriado de 20/11 ativa a regra de borda.** É o feriado nacional da Consciência Negra, Lei 14.759/2023. A borda da competência é 20→21 e `dobra` vale `true` no dia 20 nos dois lados. O código da cópia prevê retirar do contexto da fatia o turno fechado do dia vizinho quando o juiz separa os dois turnos. Preservar esse contexto na OBRA coincide com o fechamento de 20 usando a própria saída de 20. A rotina que fecha uma última `S` tratada como pausa exige uma batida posterior e explica esse comportamento. O carimbo interno da `S` e o ramo exato executado em cada caso estão [nao verificado]. `main.wrapper:20,25,46,51` · `obra.wrapper:20,25,46,51` · `app/core/views_config.py:112–121` · `app/ponto/services/fechamento.py:155–173,227–231,297–307,340–348` · `app/ponto/turnos.py:1156–1188`

### Quanto vale 20/11

- **Col82, HE 100% e HE 100% feriado — OBRA CERTA.** Cadastro 1539, folga em feriado com dobra e zero previsto. As batidas formam dois trechos trabalhados, das 06:56? **06:57:06 às 12:56:28** e das **14:23:18 às 15:30:29**. Com as frações de segundo do dump, somam **426,5482522 min**, com zero de intervalo suprimido. Pela regra dada, o dia vale **7,1091375 h** em `horas_extras_100_feriado`, incluídas em `horas_extras_100` e no total `horas_extras`. O MAIN lavrou zero com o turno aberto. `main.wrapper:8–11,17,20,22,25` · `obra.wrapper:8–11,17,20,22,25` · `app/ponto/services/dia_pago.py:139–154,261–274,934–939`
- **Col215, saída antecipada — OBRA CERTA.** Cadastro 183, trabalho previsto de **420 min**, com saída marcada para 20:00. As batidas de **11:04:03–16:00:11** e **17:00:35–18:01:10** somam **356,71275 min** realizados pela jornada. A grade mostra **357 min**. Com os instantes completos, `420 − 356,71275 = 63,28725 min`, que dá **63,29 min = 1,0548 h** na rubrica. A saída ocorreu cerca de 118,83 min antes do marco, e o teto diário limita a cobrança aos 63,29 min que faltaram. O MAIN zerou a antecipada com o turno aberto. `main.wrapper:34–37,43,46,48,51` · `obra.wrapper:34–37,43,46,48,51` · `app/ponto/motor_calculo_v2.py:1250–1263,1310–1336` · `app/ponto/services/dia_pago.py:316–323`
- **Col215, mensal — OBRA CERTA na correção de 3 para 2 em `turnos_abertos` e em `inconsistencias`.** A saída das 18:01:10 fecha a entrada das 11:04:03 e elimina a ocorrência de 20/11. As ocorrências de 07/11 e 11/11 seguem listadas nos dois lados. A validade dessas duas ocorrências está [nao verificado] porque suas batidas não vieram no anexo. No col82, o mensal mostra **1→1 aberto** e **3→2 inconsistências**. O contador de abertos soma apenas os períodos do grupo normal, e o de 20/11 era FT. `main.wrapper:20,22–23,46,48–49` · `obra.wrapper:20,22–23,46,48–49` · `app/ponto/adaptador_motor.py:37–44` · `app/ponto/motor_calculo_v2.py:373–374` · `app/ponto/services/fechamento.py:1126,1221`

## 03/12 06:05 · sessao 4c36cc31bb20 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO — Em 20/11, o col82 ganhou **7,109 h** nas três rubricas de HE e o col215 ganhou **1,0548 h** de saída antecipada. O código sustenta hipóteses de mudança de jornada e de pareamento. A causa de cada delta está [nao verificado]. `comparacao.txt:1–5` · `app/ponto/motor_calculo_v2.py:2546` · `app/ponto/motor_calculo_v2.py:2588` (obra)

### 1. Hunks e hipóteses

A rubrica15 chama de borda o dia que tem feriado **na véspera ou no dia seguinte**. O `borda_feriado=nao` dos dois registros deixa em aberto se o próprio dia 20 acionou a dobra ou a exceção à herança. O diff anexado e a comparação de frota também têm bases diferentes. A contribuição dessa diferença está [nao verificado]. `diff_ramo2_rubrica.py:110–119` · `comparacao.txt:2,5` · `r.md:3` · `app/docs/RELATO.md:17687`

- **Col82.** Se as mesmas batidas formarem um turno fechado em 19 e outro em 20, com vão de 0 a 6 h, o hunk mantém a jornada do dia 20 quando o juiz confirma os dois pares e a condição de feriado em dobra se cumpre. Se o período ficar no grupo normal, Partido/Comercial passam a calcular a dobra pelo dia publicado. Se ficar em **folga trabalhada**, a nova partição pode promovê-lo a HE de feriado pelo dia publicado e pelo vínculo da fatia. Os dois caminhos são **pretendidos** e compatíveis com as três altas iguais. Se primeiro mudar a lista de batidas entregue à fatia ou o par formado, a hipótese passa a ser **colateral**. Batidas, célula, vão e caminho efetivo [nao verificado]. `app/ponto/motor_calculo_v2.py:2549,2588,3151,3519` (obra) · `app/ponto/calculador/regras.py:395,414` (obra) · `app/ponto/services/fechamento.py:342,1116` (obra) · `app/ponto/services/dia_pago.py:261`
- **Col215.** A hipótese **colateral** é o hunk de `apurar_por_fatia` mudar as marcações de 19–21 entregues ao motor. Uma saída antes órfã pode passar a fechar uma entrada, liberando a comparação com o marco da célula de 20. Com os mesmos pares, há uma hipótese **pretendida** para a antecipada: um vão de até 6 h muda a jornada de um par ou o separa do aberto que zerava a pontualidade do grupo. No Partido, também pode mudar qual saída ocupa o marco. O motor registra as anomalias **antes** de decidir a herança, então essa segunda hipótese, sozinha, não explica a queda mensal de inconsistências. A coincidência entre o aberto removido e a antecipada de 20 está [nao verificado]. `app/ponto/services/fechamento.py:342` (obra) · `app/ponto/motor_calculo_v2.py:2588,3151` (obra) · `app/ponto/motor_calculo_v2.py:1250,2554,3228,3276` · `app/ponto/services/fechamento.py:1126,1221` · `comparacao.txt:4–5`

### 2. Sonda só leitura

Passe o bloco pela entrada padrão de `python -B manage.py tenant_command shell --schema=juliani`, na mesma foto da sombra para os dois lados. O pareamento de diagnóstico recebe a semana inteira de **16–22/11**, com o contexto das pontas, em cada geometria de vínculo. `dia_turno` é a resposta desse pareamento. `dia_motor` e `dia_lavra` mostram a atribuição da apuração mensal antes e depois da partição de folga trabalhada. Se 21 cair na competência seguinte, a sonda apura essa competência também. As batidas retornadas por `batidas_apuraveis` têm `retratada_em=None` pelo filtro da própria função. A sintaxe foi conferida em memória. Execução na sombra [nao verificado]. `bin/sombra.sh:378` · `app/ponto/turnos.py:1192,1847,2941` · `app/ponto/janelas.py:54,60` · `app/ponto/services/fechamento.py:611,1231` · `app/ponto/services/dia_pago.py:389`

```python
import json
import sys
from copy import copy
from datetime import date, datetime, time, timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
from escala.utils import marcos_dna_periodo, minutos_previstos_do_dia
from ponto import turnos
from ponto.janelas import janela_atual
from ponto.models import DiaPago
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import dia_pago, fechamento

ANO, MES = 2026, 11
DIAS = tuple(date(ANO, MES, d) for d in (19, 20, 21))
SEMANA = (date(ANO, MES, 16), date(ANO, MES, 22))
UM = timedelta(days=1)
CAMPOS = (
    ("ft_certa", "_ft_certa"), ("ft_feriado", "_ft_feriado"),
    ("ft_sem_escala", "_ft_sem_escala"), ("orfaos_por_dia", "_orfaos_por_dia"),
    ("faltas_por_dia", "_faltas_por_dia"), ("atraso_por_dia", "_atrasos_dia"),
    ("credito_por_dia", "_creditos_dia"), ("abono_por_dia", "_abono_dia"),
    ("previsto_por_dia", "_prev_dia_m"), ("realizado_por_dia", "_real_dia_m"),
    ("furos_do_motor", "_furos_afirmaveis"),
)


def emitir(tipo, cid, **dados):
    print("JSONDUMP " + json.dumps(dict(tipo=tipo, colab=cid, **dados),
                                   default=str, allow_nan=False), flush=True)


def local(ts):
    return timezone.localtime(ts).isoformat() if ts is not None else None


def turno(t):
    return dict(dia_turno=t.data_turno, aberto=t.aberto, batidas=[b.pk for b in t.batidas],
                entrada=local(t.entrada.timestamp) if t.entrada else None,
                saida=local(t.saida.timestamp) if t.saida else None)


def semanal(colab):
    cid = colab.pk
    ini, fim = turnos.janela_com_pad(*SEMANA)
    lo = timezone.make_aware(datetime.combine(ini, time.min))
    hi = timezone.make_aware(datetime.combine(fim + UM, time.min))
    bs = list(turnos.batidas_apuraveis(colab, lo, hi).filter(timestamp__lt=hi))
    for b in bs:
        if timezone.localtime(b.timestamp).date() in DIAS:
            emitir("batida", cid, pk=b.pk, timestamp=local(b.timestamp), tipo_gravado=b.tipo,
                   intervalo=b.is_intervalo, retratada_em=local(b.retratada_em))

    celulas = celulas_do_periodo([cid], ini, fim)
    escalas = escalas_do_periodo(cid, ini, fim,
                                mais=[c.escala_geradora_id for c in celulas.values()])
    donos = {}
    for d in (SEMANA[0] + i * UM for i in range(7)):
        ec = vinculo_do_dia(cid, d, escalas, celulas=celulas)
        donos[getattr(ec, "pk", None)] = ec
        if d in DIAS:
            c = celulas.get((cid, d))
            if c is None:
                emitir("celula", cid, dia=d, tipo_dia="sem_celula")
            else:
                tipo = {True: "trabalho", False: "folga", None: "indefinido"}[c.trabalha]
                emitir("celula", cid, dia=d, tipo_dia=(c.ata or {}).get("tipo_dia") or tipo,
                       trabalha=c.trabalha, marcos=(c.dna or {}).get("marcos"), origem=c.origem,
                       regenerada_em=local(c.regenerada_em), geradora=c.escala_geradora_id,
                       vinculo=getattr(ec, "pk", None),
                       previsto_min=minutos_previstos_do_dia(colab, d, celulas=celulas))

    dna = marcos_dna_periodo(cid, ini, fim, celulas=celulas)
    papel = turnos.papel_por_minuto_da_ata(
        colab, ini, fim, celulas={d: c for (_, d), c in celulas.items()}, batidas=bs)
    for vinculo, ec in donos.items():
        mi, mb = turnos.marcos_do_template(ec.tipo_escala if ec else None)
        entrada = [copy(b) for b in bs]
        turnos._marca_ecos_flush(entrada)
        pares = turnos.parear_turnos(
            entrada, marcos_intervalo=mi, marcos_borda=mb,
            marcos_por_dia=dna if len(mi or ()) <= 2 else None,
            papel_por_minuto=papel)
        emitir("pareamento_semanal", cid, semana=SEMANA, pad=(ini, fim),
               vinculo=vinculo, turnos=[turno(t) for t in pares])


def mensal(colab, mes):
    cid = colab.pk
    recalcular = fechamento.recalcular_fechamento_mes
    forma = fechamento._forma_da_leitura
    apurar = fechamento.apurar_por_fatia
    calcular = MotorBase.calcular_mes
    captura = {}

    def colher(objeto, retornar_objeto):
        frame = sys._getframe(1)
        if frame.f_code is recalcular.__code__ and frame.f_locals.get("fechamento") is objeto:
            captura.update(frame.f_locals)
            captura["objeto"] = objeto
        return forma(objeto, retornar_objeto)

    def antes_da_ft(*args, **kwargs):
        ap = apurar(*args, **kwargs)
        captura["antes_ft"] = dict(getattr(ap.resultado, "dia_da_jornada", {}) or {})
        return ap

    def ver_fatia(motor, batidas, ini, fim, tipo_escala=None, escala_colaborador=None,
                  colaborador_id=None):
        r = calcular(motor, batidas, ini, fim, tipo_escala, escala_colaborador, colaborador_id)
        if ini <= DIAS[-1] + UM and fim >= DIAS[0] - UM:
            emitir("fatia", cid, mes=mes, janela=(ini, fim), motor=type(motor).__name__,
                   vinculo=getattr(escala_colaborador, "pk", None),
                   batidas=[b.pk for b in batidas if timezone.localtime(b.timestamp).date() in DIAS],
                   juizo=[turno(t) for t in motor._turnos_juiz_calc
                          if t.data_turno in DIAS or any(
                              timezone.localtime(b.timestamp).date() in DIAS for b in t.batidas)],
                   viradas={d.isoformat(): [[turno(t) for t in juizo] for juizo in juizos]
                            for d, juizos in getattr(motor, "_turnos_na_virada", {}).items()
                            if d in DIAS},
                   dobra={d.isoformat(): motor._feriado_dobra_no_dia(d) for d in DIAS},
                   anomalias=repr(r.anomalias))
        return r

    with patch.object(fechamento, "_forma_da_leitura", colher), \
         patch.object(fechamento, "apurar_por_fatia", antes_da_ft), \
         patch.object(MotorBase, "calcular_mes", ver_fatia):
        leitura = recalcular(mes, ANO, colaborador_ids=[cid], somente_leitura=True,
                             lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True)
    if cid not in leitura or leitura[cid] is not captura.get("objeto"):
        raise RuntimeError(f"sem apuracao corrente em {mes:02d}/{ANO}")

    r, obj = captura["resultado"], leitura[cid]
    mapa = r.dia_da_jornada
    promovidos = {id(f.periodo) for f in captura["_ft_feriado"]}
    for grupo, periodos in (("normal", r.periodos), ("FT", r.periodos_ft)):
        for p in periodos:
            d = dia_pago._dia_de(p, mapa)
            antes = captura["antes_ft"].get(id(p))
            if (d in DIAS or antes in DIAS
                    or any(ts and timezone.localtime(ts).date() in DIAS for ts in (p.entrada, p.saida))):
                emitir("periodo_motor", cid, mes=mes, dia_motor=antes, dia_lavra=d, grupo=grupo,
                       ft_feriado=id(p) in promovidos, entrada=local(p.entrada), saida=local(p.saida),
                       aberto=p.turno_aberto, trabalhado_min=p.minutos_trabalhados,
                       suprimido_min=p.minutos_intrajornada_indenizada,
                       he_feriado_min=p.minutos_extra_100_feriado,
                       antecipada_min=p.minutos_saida_antecipada)

    linhas = []
    destino = SimpleNamespace(filter=lambda **_: SimpleNamespace(delete=lambda: None),
                              bulk_create=linhas.extend)
    with patch.object(DiaPago, "objects", destino):
        total = dia_pago.lavrar(
            colab, mes, ANO, versao="motor", periodos=r.periodos, dia_da_jornada=mapa,
            reflexo_dsr=obj.horas_reflexo_dsr, banco=obj.saldo_banco_horas,
            **{k: captura[v] for k, v in CAMPOS})
    por_dia = {linha.data: linha for linha in linhas if linha.tipo == DiaPago.TIPO_DIA}
    ajustes = sum(linha.tipo == DiaPago.TIPO_AJUSTE for linha in linhas)
    if ajustes != 1 or len(por_dia) + 1 != total or total != len(linhas):
        raise RuntimeError(f"lavra em memoria incompleta em {mes:02d}/{ANO}")

    ini, fim = captura["_data_ini"], captura["_data_fim"]
    emitir("mensal", cid, mes=mes, janela=(ini, fim), abertos=obj.turnos_abertos,
           inconsistencias=obj.inconsistencias)
    for d in DIAS:
        linha = por_dia.get(d)
        if ini <= d <= fim or linha is not None:
            valores = {k: float(getattr(linha, k, 0.0)) for k in dia_pago.CAMPOS_DIA}
            valores["horas_extras"] = dia_pago.rubricas_do_dia(linha)["minutos_extra"] / 60
            valores["horas_reflexo_dsr"] = None
            emitir("dia", cid, mes=mes, dia=d, na_janela=ini <= d <= fim,
                   feriado=d in captura["feriados"], tem_linha=linha is not None, rubricas=valores)


if connection.settings_dict["HOST"] != "sombra_db" or not connection.get_autocommit():
    raise RuntimeError("use sombra_db com autocommit")

erros = 0
with transaction.atomic(durable=True):
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SELECT current_database(), current_schema()")
        if cursor.fetchone() != ("sombra", "juliani"):
            raise RuntimeError("alvo deve ser sombra/juliani")
    for cid in (82, 215):
        try:
            with transaction.atomic():
                colab = Colaborador.objects.get(pk=cid)
                semanal(colab)
                meses = {MES} | {janela_atual(d, colab.empresa)[1].month for d in DIAS}
                for mes in sorted(meses):
                    mensal(colab, mes)
                if transaction.get_rollback():
                    raise RuntimeError("transacao do colaborador marcada para rollback")
        except Exception as exc:
            print(f"ERRO {cid} {exc!r}", flush=True)
            erros += 1
    transaction.set_rollback(True)

print(f"SUMARIO erros={erros}", flush=True)
raise SystemExit(1 if erros else 0)
```

### 3. Valor esperado por condição

- **Col82, HE em 20/11.** Se as batidas fecharem trabalho da jornada iniciada em 20, o feriado for elegível à dobra pelo ciclo e os minutos trabalhados menos o intervalo suprimido indenizado somarem **426,5483 min**, o dia vale **7,1091 h** em `horas_extras_100_feriado`, com a mesma parcela em `horas_extras_100` e `horas_extras`. Se as batidas forem só a cauda de 19, ou se o ciclo aplicar feriado simples do art. 59-A, essa parcela vale **0 h** em 20 nos três campos. Eventual HE comum segue o excedente elegível sobre o previsto da célula, pela regra aplicável do art. 59 e da L-097. A intra indenizável e o noturno são calculados à parte, conforme pausa efetiva, arts. 71 e 73 e a régua aplicável. `comparacao.txt:2` · `app/docs/LEIS.md:79,83,115,117–118` · `app/ponto/motor_calculo_v2.py:753,991,1063,1942,2005,3328` · `app/ponto/services/dia_pago.py:261,934`
- **Col215, antecipada em 20/11.** Se as batidas fecharem o par da jornada de 20 e a saída válida ficar **63,29 min** antes do marco que a célula declara para aquele par, o dia vale **1,0548 h**, desde que tolerância, abono e teto preservem esses 63,29 min. O teto da L-093 limita **atraso + antecipada** ao previsto líquido menos o trabalhado. Se o par terminar no marco ou depois, o grupo continuar aberto, ou a célula declarar folga, a antecipada vale **0 h**. Se o par pertencer a 19 ou 21, ele contribui **0 h** à antecipada de 20. Os contadores mensais só caem de 3 para 2 por esse caso se ele eliminar exatamente um aberto e uma inconsistência, com o restante igual [nao verificado]. `comparacao.txt:4–5` · `app/docs/LEIS.md:111,116–117` · `app/ponto/motor_calculo_v2.py:373,1250,1264,1310,2151,3276` · `app/ponto/services/dia_pago.py:222` · `app/ponto/services/fechamento.py:1126,1221`

## 03/12 06:03 · sessao 4f85754989a4 · DESLIGADOS-RETIDOS-UNIVERSO · construtor · origem=Code

RESUMO — As duas lambdas agora capturam os buffers de cada iteração por argumentos default. O teste existente passou. [test_desligados_retidos_por_furo_espelho.py:24](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py:24) [nao verificado]

Ruff [nao verificado]: executável indisponível. Os mutantes em memória reverteram, separadamente, `_j=json_gravado` e `_s=saida` às referências diretas. Cada reversão fez a lambda da primeira iteração usar o buffer da segunda. [Captura do JSON](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py:112) · [Captura da saída](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py:114)

```diff
--- a/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py
+++ b/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py
@@ -109,9 +109,9 @@
                 with self.subTest(motivo=motivo):
                     linha['motivo'] = motivo
                     saida, json_gravado = StringIO(), StringIO()
-                    comando['open'] = lambda *a, **kw: nullcontext(json_gravado)
+                    comando['open'] = lambda *a, _j=json_gravado, **kw: nullcontext(_j)
                     vigia = comando['Command']()
-                    vigia.stdout = SimpleNamespace(write=lambda texto: saida.write(texto + '\n'))
+                    vigia.stdout = SimpleNamespace(write=lambda texto, _s=saida: _s.write(texto + '\n'))
                     vigia.handle(empresa='', celulas=False, alarme=False, alarme_passivo=False)
                     carimbo = json.loads(json_gravado.getvalue())
                     self.assertIn(CHAVE, carimbo['censo'])
```

_9765 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
