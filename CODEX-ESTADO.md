# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 12:15** · publicado em **03/12/2026 12:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 12:15 · sessao 65eb22df22b4 · PISTA3-CHROMIUM-SAI · leitura · origem=Code

**RESUMO — A=15, B=0, C=0, D=0. Volta c12 para corrigir o instrumento de smoke e, depois, roda a inteira de pouso na VM.** [Lançador CDP][fim] · [Asserção do clique][clique] · [Asserção de ausência][ausencia] · [Rota do pouso][rota] [nao verificado]

O diff de `c8fe9d364` até `c6ba4e466` toca cinco arquivos dos smokes. `bin/suite.sh` e `app/Dockerfile` têm os mesmos blobs nos dois commits. A inteira `--motivo "pouso …"` segue pela VM, que usa o ID inspecionado de `saas-hasner-core:latest` e monta a cópia em `/app`. A instalação de Chromium na imagem já existia. [bin/suite.sh:501][rota] · [bin/suite.sh:552][imagem] · [bin/suite.sh:564][montagem] · [app/Dockerfile:30][docker]

O `Permission denied` dos dois testes com Chromium real entra em **A** porque a própria obra passou `TMPDIR=/app` aos subprocessos. O anexo mostra falha de memória compartilhada nesse caminho. O ID efetivo da imagem, OOM e falha de recurso independente do diff ficam **[nao verificado]**. Também fica **[nao verificado]** o mesmo `FAIL` na `main` em `logs/*/inteira*/suite.log` ou uma alternância passa/falha em execução repetida. O relato versionado cita `test_MORDE_gatilho_ausente`, um caso diferente dos 15 abaixo. [test_smoke_feriado_chromium.py:41][tmp] · [app/docs/RELATO.md:15349][relato] [nao verificado]

| Falha | Classe | Evidência arquivo:linha e mensagem |
|---|---|---|
| `test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas` — `base.html`, página | A | `1 != 0` · `Render process gone.` em `Inspector.detached`, depois de `finally: pronto`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] |
| Mesmo teste — `base.html`, drawer normal | A | `1 != 0` · `Render process gone.` depois de `finally: pronto`; o stdout já tinha `fechamentoDrawer.fechado=true`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] | [nao verificado]
| Mesmo teste — `base.html`, drawer lateral | A | `1 != 0` · `Render process gone.` depois de `finally: pronto`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] | [nao verificado]
| Mesmo teste — `base.html`, drawer sem espaço | A | `1 != 0` · `Chromium sem medição concluída na etapa "abrindo o formulário"`. `abriu=false` é o esperado desse cenário. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:722][esperado] | [nao verificado]
| Mesmo teste — `base_app.html`, drawer sem espaço | A | `1 != 0` · `Chromium sem medição concluída na etapa "abrindo o formulário"`. A sonda termina nesse ramo sem registrar a etapa final. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:401][semespaco] | [nao verificado]
| `test_historico_htmx_do_feriado_e_de_inverter_retratar` — `feriado` | A | `1 != 0` · `Exceção na sonda: Cannot read properties of null (reading 'item')`, depois de `paginou=true`. A leitura que falha é `evento.detail.item` na sonda agora isolada. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:205][historico] · [smoke_feriado_chromium.js:299][isolado] |
| Mesmo teste — `batida` | A | `1 != 0` · `Exceção na sonda: Cannot read properties of null (reading 'item')`, no mesmo passo de voltar pelo histórico. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:205][historico] | [nao verificado]
| `test_MORDE_painel_recortado_na_ficha_real` | A | `1 != 0` · `Render process gone.` depois de `finally: pronto`; o stdout já tinha a divergência esperada `painelSemRecorte=false`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:628][recortado] |
| `test_MORDE_painel_sobre_o_gatilho` | A | `1 != 0` · `Render process gone.` depois de `finally: pronto`; o stdout já tinha `distancia=0` e `painelEncostado=false`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:655][sobre] |
| `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel` | A | `1 != 0` · `Runtime.evaluate: uniqueContextId not found`. O erro vem do lançador compartilhado alterado pela obra; a chamada específica a `Runtime.evaluate` fica **[nao verificado]**. [test_smoke_clique_ausencia_efeito.py:165][ausencia] · [smoke_feriado_chromium.js:226][avalia] |
| `test_salvar_atestado_como_falta_retira_linha_do_filtro_abona` | A | `1 != 0` · `Runtime.evaluate: uniqueContextId not found`, na mesma asserção do subprocesso. [test_smoke_clique_ausencia_efeito.py:165][ausencia] · [test_smoke_clique_ausencia_efeito.py:185][filtro] |
| `test_binding_da_pagina_nao_emite_veredito_imediato_nem_no_load` — `direto=False`, script imediato | A | Esperava `documento atendido sem executar a sonda`; recebeu `DevTools: Fetch.fulfillRequest: Render process gone.`. O stderr registra `Permission denied (13)` ao criar memória compartilhada em `/app`. [test_smoke_feriado_chromium.py:142][binding] · [test_smoke_feriado_chromium.py:45][tmp] |
| `test_normal_publica_a_medicao_do_html_atendido` — `direto=True` | A | `1 != 0` · `sessão CDP da página encerrou` em `Inspector.targetCrashed`, com o mesmo `Permission denied (13)` em `/app`. [test_smoke_feriado_chromium.py:86][normal] · [test_smoke_feriado_chromium.py:45][tmp] |
| `test_ponte_do_feriado_abre_e_fecha_o_drawer_para_as_duas_acoes` | A | `1 != 0` · `TypeError: containerFicha.addEventListener is not a function`. O dublê Node devolve objeto até para `calendario-container`, e a sonda tenta instalar um listener nele. [test_smoke_feriado_chromium.py:335][ponte] · [test_smoke_feriado_chromium.py:310][stub] · [test_smoke_clique_feriado_vira_trabalho.py:148][container] |
| `test_saida_zero_antes_de_pronto_reprova_o_instrumento` | A | Esperava `Chromium encerrou (0)` no stderr. O filho controlado saiu com `codigo=0` e `Page.navigate` pendente; o fd 4 fechou primeiro e já acionou a limpeza. O lançador devolveu `rc=1`, sem `pronto`. [test_smoke_feriado_chromium.py:156][saizero] · [smoke_feriado_chromium_controlado.js:451][filhozero] · [smoke_feriado_chromium_sonda.js:118][pipe] |

**Diff mínimo proposto para c12, sem `except`**

| Trecho | Mudança proposta |
|---|---|
| Fechamento CDP, 5 falhas | No caminho com medição válida e zero comandos pendentes, pedir `Target.detachFromTarget` para a sessão medida e aguardar a confirmação antes de sinalizar o filho. Correlacionar o evento de detach ao pedido. Manter a invalidação por crash, erro de comando, pipe ou saída anormal. O c11 hoje sinaliza o filho com a sessão ainda conectada e rebaixa a medição se chega `Render process gone.` durante essa limpeza. [smoke_feriado_chromium_sonda.js:104][detach] · [smoke_feriado_chromium_sonda.js:153][encerra] · [smoke_feriado_chromium.js:329][fim] |
| Drawer sem espaço, 2 falhas | No ramo `!medidas.abriu`, manter a falha quando o cenário exige abertura. Para `alturaCurta === 'sem espaço'`, registrar `medição concluída` antes do `return`, preservando `abriu=false` e as medidas de fechamento. [test_smoke_clique_feriado_vira_trabalho.py:401][semespaco] · [test_smoke_clique_feriado_vira_trabalho.py:516][terminal] |
| Histórico HTMX, 2 falhas | Na ponte existente, ouvir `htmx:historyRestore` e ler `detail.item.content` no mundo principal. Devolver a string do snapshot à sonda isolada, que continua esperando o `load` e contando os painéis órfãos. Um cache miss deve continuar falhando explicitamente. [smoke_feriado_chromium_sonda.js:228][acoes] · [test_smoke_clique_feriado_vira_trabalho.py:190][historico] · [app/core/tests/vendor/htmx-1.9.10.min.js:1][htmx] |
| Recarga de ausência, 2 falhas | Retirar da sonda de ausência o envio da parcial logo após o clique de submit. Essa é uma origem plausível do `evaluate` no documento substituído **[nao verificado]**. O próprio POST simulado já grava `inicio` em `sessionStorage`; a página recarregada entrega esse dado no veredito terminal. Confirmar os dois casos com a recarga real e manter fatal o erro de CDP nos controles existentes. [test_smoke_clique_ausencia_efeito.py:35][ausdados] · [test_smoke_clique_ausencia_efeito.py:72][auspost] · [test_smoke_clique_ausencia_efeito.py:83][ausclick] · [app/templates/ponto/ausencias.html:268][reload] · [test_smoke_feriado_chromium.py:396][contextoteste] |
| Temporário do Chromium, 2 falhas | Criar `perfil` em diretório temporário gravável fora de `/app` e trocar `TMPDIR=str(LANCADOR.parents[2])` por `TMPDIR=perfil`. Isso cobre a chamada direta e o Chromium real aberto pelo filho controlado. [test_smoke_feriado_chromium.py:39][tmp] · [smoke_feriado_chromium_controlado.js:194][spawnreal] |
| Dublê Node, 1 falha | Fazer `getElementById('calendario-container')` devolver `null` no cenário `drawer-fechado`. Preservar as três chamadas esperadas da ponte para cada ação. [test_smoke_feriado_chromium.py:310][stub] · [test_smoke_feriado_chromium.py:336][ponte] |
| Saída antecipada, 1 falha | Trocar a última asserção textual pelo evento estruturado `exit` com `codigo=0` e `Page.navigate` pendente. Manter as asserções de `rc=1`, ausência de `pronto` e motivo de falha. Assim a prova independe da ordem entre EOF do pipe e `close` do filho. [test_smoke_feriado_chromium.py:145][saizero] · [smoke_feriado_chromium.js:61][saida] · [smoke_feriado_chromium_sonda.js:118][pipe] |

A validação proposta é rodar os três módulos corrigidos e então a inteira de `pouso` pela VM. A execução de c12 e seu resultado ficam **[nao verificado]**. [bin/suite.sh:273][motivo] · [bin/suite.sh:501][rota] [nao verificado]

[rota]: /home/ronald/wt-codex-pista3-chromium-sai-175520/bin/suite.sh:501 [nao verificado]
[imagem]: /home/ronald/wt-codex-pista3-chromium-sai-175520/bin/suite.sh:552 [nao verificado]
[montagem]: /home/ronald/wt-codex-pista3-chromium-sai-175520/bin/suite.sh:564 [nao verificado]
[motivo]: /home/ronald/wt-codex-pista3-chromium-sai-175520/bin/suite.sh:273 [nao verificado]
[docker]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/Dockerfile:30
[relato]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/docs/RELATO.md:15349
[fim]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:329
[saida]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:61
[avalia]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:226
[isolado]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:299
[detach]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:104
[pipe]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:118
[encerra]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:153
[acoes]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:228
[spawnreal]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:194
[filhozero]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:451
[clique]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:614
[esperado]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:722
[semespaco]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:401
[historico]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:205
[recortado]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:628
[sobre]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:655
[container]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:148
[terminal]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:516
[htmx]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/vendor/htmx-1.9.10.min.js:1
[ausencia]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:165
[filtro]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:185
[ausdados]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:35
[auspost]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:72
[ausclick]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:83
[reload]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/templates/ponto/ausencias.html:268
[tmp]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:45
[binding]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:142
[normal]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:86
[ponte]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:335
[stub]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:310
[saizero]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:156
[contextoteste]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:396

## 03/12 12:05 · sessao 7d591589f3e3 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**RESUMO — L-031 aplicada na cópia. Com `False`, a pausa sem batidas deduz 60 min e gera 0 de intra e de HE pela pausa. Com `True`, indeniza os 60 min suprimidos.** `app/ponto/motor_calculo_v2.py:2056` · `app/ponto/tests/test_he_intra_dobrada.py:95`

A decisão é única para 12x36 e comercial. O motor consulta `escala_vigente`, que usa `vinculo_do_dia`, e lê a pausa do DNA pelo vínculo. A cura exige um turno fechado com apenas as duas batidas de borda. `_intra_minima` continua calculando o mínimo e `_limite_com_suprimido` continua limitando a HE pela intra apurada. A pergunta segue pela fábrica chamada pelo cartório. `app/ponto/motor_calculo_v2.py:1960` · `app/ponto/motor_calculo_v2.py:2000` · `app/ponto/motor_calculo_v2.py:2028` · `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/motor_calculo_v2.py:3489` · `app/escala/servico_jornada.py:62` · `app/ponto/services/cartorio.py:1073`

| Item | Sítio | RED na base `edf254f7d` | Mutante | rc |
|---|---|---|---|---|
| A · `False`, pausa ausente | `app/ponto/tests/test_he_intra_dobrada.py:95` | Intra de 60 min, esperados 0, nos dois motores | Trocar a leitura da flag por `True` na condição. Volta a indenizar 60 min com `False`. | Base 1 · cura 0 · mutante 1 |
| B · `True`, pausa ausente | `app/ponto/tests/test_he_intra_dobrada.py:95` | Controle verde na base. 720 min trabalhados, 60 de intra e 0 de HE. | Acrescentar `and False` à leitura da flag. A pausa passa a ser pré-assinalada também com `True` e a intra cai para 0. | Cura 0 · mutante 1 |
| C · Pausa completa e fronteira da curta | `app/ponto/tests/test_he_intra_dobrada.py:97` | Controles verdes na base com as duas flags. Completa deduz 60 min. Curta de 30 min deduz 30 e indeniza 30. | Remover a exigência de duas batidas. A pausa de 5 min passa indevidamente a pré-assinalada com `False`. | Cura 0 · mutante 1 |
| Selo invertido | `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152` | Encontrou 0 leituras da flag, esperada 1. | Trocar a leitura por `True` remove a única leitura e derruba o selo. | Base 1 · cura 0 · mutante 1 |
| Partes, previsto e idempotência | `app/ponto/tests/test_he_intra_dobrada.py:103` | Conferidos na mesma matriz. Previsto de 660 min para todos os casos. | Cobertos pela matriz acima. | Cura 0 |

Os três módulos vizinhos passaram no ensaio isolado com persistência em memória, **18 testes, rc 0**. A suíte Django encerrou com **rc 1** no import de `django.core`, antes de executar os testes. A certificação pelo Code e pelo opus fica **[nao verificado]**. `app/manage.py:11` · `app/ponto/tests/test_he_intra_dobrada.py:78` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152` · `app/ponto/tests/test_intervalo_ausente.py:22`

**Leitores.** `DiaPago` soma o valor do motor para lavrar a rubrica. O espelho exibe a rubrica lavrada e agrega o resultado do motor no resumo. `porta_export` lê o lavrado na conferência e usa o valor apurado no vigia de rubricas. O TXT lê `FechamentoMensal.horas_intra_indenizada`. Também há leituras no PDF, no calculador e no DIFF. `app/ponto/services/dia_pago.py:210` · `app/ponto/services/dia_pago.py:958` · `app/ponto/services/espelho.py:104` · `app/ponto/services/espelho.py:836` · `app/folha/porta_export.py:550` · `app/folha/porta_export.py:603` · `app/folha/export.py:462` · `app/relatorios/pdf_espelho.py:850` · `app/ponto/calculador/regras.py:417` · `app/ponto/management/commands/diff_calculador.py:254`

**DIFF 10/11/12 na sessão da sombra [nao verificado].** O comando usa o fechamento em leitura e desliga a cura em memória para medir a coluna `HOJE`. `app/config/settings/sombra.py:47` · `app/ponto/services/diff_frota.py:45` · `app/ponto/motor_calculo_v2.py:2028`

```bash
PYTHONDONTWRITEBYTECODE=1 DJANGO_SETTINGS_MODULE=config.settings.sombra \
python3 manage.py tenant_command shell --schema=juliani --command "$(cat <<'PY'
import json
from unittest.mock import patch

from django.db import connection
from ponto.management.commands.aplicar_09_corte_b import CAMPOS
from ponto.models import FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import diff_frota

with connection.cursor() as cursor:
    cursor.execute('SELECT current_database()')
    if cursor.fetchone()[0] != 'sombra':
        raise SystemExit('Banco diferente de sombra')

campos = tuple(c for c in CAMPOS if c not in ('mes', 'ano'))
regra = MotorBase._intervalo_pre_assinalado

def ligar(*_):
    MotorBase._intervalo_pre_assinalado = regra

for mes in (10, 11, 12):
    empresas = list(FechamentoMensal.objects.filter(mes=mes, ano=2026)
                    .order_by().values_list('colaborador__empresa_id', flat=True).distinct())
    for empresa in sorted(set(empresas) - {None}):
        with patch.object(MotorBase, '_intervalo_pre_assinalado', lambda *_: (None, ())):
            dados = diff_frota.medir(mes, 2026, [empresa], ligar, campos=campos,
                                     motivo_exportada='DIFF L-031 em sombra')
        soma, _, por_colab = diff_frota.somar(*dados, campos)
        print(json.dumps(dict(mes=mes, empresa=empresa, comparados=diff_frota.comparados(*dados),
                              soma=soma, por_colab=por_colab)))
PY
)"
```

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO

Aplicar L-031 à pausa sem batidas pelo cadastro do vínculo do dia.

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2058, testemunha=TipoEscala.intervalo_indenizavel pelo DNA do dia, RED=test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia + test_ESTRUTURAL_o_motor_LE_intervalo_indenizavel, quem-mais-le=total mensal/limite de HE/dobra do motor + DiaPago + porta_export + espelho/PDF + calculador + DIFF, juizes novos=0, padrao=celula soberana / fonte unica
```

## 03/12 12:03 · sessao b22b24b8ef29 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

RESUMO — Patch com os casos 9–15 do selo ACORDA e sete mutantes independentes. [bin/tests/test_acorda.sh:426](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/tests/test_acorda.sh:426)

~~~diff
diff --git a/bin/tests/test_acorda.sh b/bin/tests/test_acorda.sh
--- a/bin/tests/test_acorda.sh
+++ b/bin/tests/test_acorda.sh
@@ -424,7 +424,150 @@
 )
 
+# bin/acorda.py:29-30.
+caso_9() (
+  set -e
+  _arvore 9
+  _publica red 0
+  _plano red inteira
+  sed 's/^- estado: armada$/- estado: aberta/' "$O/PROXIMO.md" > "$O/PROXIMO.md.novo"
+  mv -T -- "$O/PROXIMO.md.novo" "$O/PROXIMO.md"
+  _passa
+  _rastro
+  _quieto 0
+  _plano red inteira
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:29-30.
+caso_10() (
+  set -e
+  _arvore 10
+  _publica red 0
+  _plano red inteira
+  sed 's/^- quem: pista$/- quem: sessao/' "$O/PROXIMO.md" > "$O/PROXIMO.md.novo"
+  mv -T -- "$O/PROXIMO.md.novo" "$O/PROXIMO.md"
+  _passa
+  _rastro
+  _quieto 0
+  _plano red inteira
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:25-28.
+caso_11() (
+  set -e
+  _arvore 11
+  _publica red 0
+  _plano red inteira
+  {
+    cat "$O/PROXIMO.md"
+    printf '%s\n' '- estado: armada'
+  } > "$O/PROXIMO.md.novo"
+  mv -T -- "$O/PROXIMO.md.novo" "$O/PROXIMO.md"
+  _passa
+  _rastro
+  _quieto 0
+  _plano red inteira
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:53-58; bin/pausar.sh:34-40,49-63,74-91.
+caso_12() (
+  set -e
+  _arvore 12
+  mkdir -p "$A/bin"
+  cp "$R/bin/pausar.sh" "$A/bin/"
+  _publica red 0
+  _plano red inteira
+  pausa="$A/logs/acorda/pausada"
+  timeout -k 1 10 bash "$A/bin/pausar.sh" "$pausa" selo pulso soltar >/dev/null
+  [[ -f "$pausa" ]]
+  _passa
+  _rastro
+  _quieto 0
+  timeout -k 1 10 bash "$A/bin/pausar.sh" --soltar "$pausa" selo >/dev/null
+  [[ ! -e "$pausa" && ! -L "$pausa" ]]
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira 1)"
+)
+
+# bin/acorda.py:38-39.
+caso_13() (
+  set -e
+  _arvore 13
+  _publica red 0
+  _plano red inteira
+  _publica inteira 0
+  _passa
+  _rastro
+  _quieto 0
+  rm -- "$O/inteira/r.rc"
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:35-41. O r.rc de entrada da mesma etapa tambem e o recibo
+# do lancador. Isole a consulta ao recibo para exercitar o portao de diretorio.
+caso_14() (
+  set -e
+  _arvore 14
+  _lancador red
+  _publica red 0
+  _plano red red
+  passa_sem_marcador() {
+    SELO_CONTADOR="$C" timeout -k 1 10 python3 -B - "$R/bin/acorda.py" "$A" "$O/$1/r.rc" <<'PY'
+import os
+import runpy
+import sys
+
+script, raiz, recibo = sys.argv[1:]
+lexists_real = os.path.lexists
+
+def lexists(caminho):
+    return os.fspath(caminho) != recibo and lexists_real(caminho)
+
+os.path.lexists = lexists
+sys.argv = [script, '--raiz', raiz, '--uma-vez']
+runpy.run_path(script, run_name='__main__')
+PY
+  }
+  passa_sem_marcador red
+  _rastro
+  _quieto 0
+  _plano red inteira
+  passa_sem_marcador inteira
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:15-16,40.
+caso_15() (
+  set -e
+  _arvore 15
+  _publica red 0
+  _plano red inteira
+  mv -T -- "$O/inteira/lanca.sh" "$O/inteira/lanca.real"
+  ln -s -- lanca.real "$O/inteira/lanca.sh"
+  _passa
+  _rastro
+  _quieto 0
+  rm -- "$O/inteira/lanca.sh"
+  mv -T -- "$O/inteira/lanca.real" "$O/inteira/lanca.sh"
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
 falhou=0
-for n in {1..8}; do
+for n in {1..15}; do
   "caso_$n"
   rc=$?
   if (( rc == 0 )); then
~~~

| Mutante | Patch | Caso que morre |
|---|---|---|
| Remove a exigência de `estado: armada` | `mutante 9` | 9, plano com `estado: aberta`. [bin/acorda.py:29](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:29) |
| Remove a exigência de `quem: pista` | `mutante 10` | 10, plano com `quem: sessao`. [bin/acorda.py:29](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:29) |
| Remove a rejeição de campo duplicado | `mutante 11` | 11, duas linhas idênticas de `estado`. [bin/acorda.py:26](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:26) |
| Remove o retorno quando `pausada` existe | `mutante 12` | 12, `_passa` durante a pausa. [bin/acorda.py:55](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:55) |
| Remove a consulta ao `r.rc` do lançador | `mutante 13` | 13, `inteira/r.rc` já presente. [bin/acorda.py:38](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:38) |
| Remove a exigência de diretórios distintos | `mutante 14` | 14, `red/r.rc` e `red/lanca.sh` na mesma etapa. [bin/acorda.py:38](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:38) |
| Remove a comparação com o caminho resolvido | `mutante 15` | 15, `lanca.sh` é um symlink para um arquivo regular. [bin/acorda.py:16](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:16) |

Cada chamada de `mutante` emite um diff independente para stdout e exige que o trecho original apareça uma única vez. [bin/acorda.py:15](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:15) [bin/acorda.py:26](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:26) [bin/acorda.py:38](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:38) [bin/acorda.py:55](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:55)

```bash
mutante() {
  python3 -B - "$1" <<'PY'
import difflib
import sys
from pathlib import Path

arquivo = 'bin/acorda.py'
portao = "    if (campos.get('- estado'), campos.get('- quem')) != ('armada', 'pista'):\n"
recibo = "os.path.lexists(lanca.with_name('r.rc'))"
etapa = 'rc.parent == lanca.parent'
linha = f'    if {etapa} or {recibo}:\n'
mutantes = {
    '9': (portao, "    if campos.get('- quem') != 'pista':\n"),
    '10': (portao, "    if campos.get('- estado') != 'armada':\n"),
    '11': ('            if chave in campos:\n                return None\n', ''),
    '12': ("        if os.path.lexists(registro / 'pausada'):\n            return\n", ''),
    '13': (linha, f'    if {etapa}:\n'),
    '14': (linha, f'    if {recibo}:\n'),
    '15': ('    return p.is_file() and p.resolve() == p\n', '    return p.is_file()\n'),
}
antes, depois = mutantes[sys.argv[1]]
fonte = Path(arquivo).read_text()
count = fonte.count(antes)
assert count == 1, (sys.argv[1], count)
mudado = fonte.replace(antes, depois, 1)
sys.stdout.writelines(difflib.unified_diff(
    fonte.splitlines(keepends=True), mudado.splitlines(keepends=True),
    fromfile='a/' + arquivo, tofile='b/' + arquivo,
))
PY
}
```

No caso 14, o `r.rc` de entrada também é o `r.rc` consultado para o lançador. O teste substitui `lexists` apenas para esse caminho. Com a consulta real, M14 ainda barra o lançamento pelo `r.rc` existente. [bin/acorda.py:35](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:35) [bin/acorda.py:38](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:38)

Os oito diffs passaram em `git apply --check` na cópia local, e o selo proposto passou em `bash -n`. Na simulação em memória de `_passagem`, cada negativo barrou no original, lançou com seu mutante e lançou no controle positivo com o original. [bin/tests/test_acorda.sh:426](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/tests/test_acorda.sh:426) [bin/acorda.py:52](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:52)

Execução integral do selo com `mktemp`, vínculo da cópia ao hash informado e cotejo com `fatia2/r.md` [nao verificado].

## 03/12 12:01 · sessao fb9db13640ca · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

RESUMO — A tarefa do dia publica o fio único da retenção. A Folha e os vigias leem a mesma porta. [tarefa_do_dia.py:773](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/chamados/services/tarefa_do_dia.py:773) · [portas_retencao.py:93](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/portas_retencao.py:93) · [vigia_fio.py:636](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/chamados/services/vigia_fio.py:636)

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1 e 3 · Fio único | `chamados/services/tarefa_do_dia.py:773` | Em 10/11 a base publica `colab/porta_app` na tarefa. Em 25/10 publica `nada`. O Retrato publica `admin/porta_acao` nos dois. `folha/tests/test_os6_fio_unico_sem_banco.py:103` | Suprimir a publicação da ação do DP. Em ensaio separado, retirar o seletor de `espelho_indefinida` da tabela. | Base **1** / cura **0** / ambos **1** |
| 1 · Tabela única | `folha/portas_retencao.py:42`, `chamados/services/tarefa_do_dia.py:890` | Retirar a tela de férias da tabela ainda deixa o bloqueio antigo publicar o botão. `folha/tests/test_os6_fio_unico_sem_banco.py:173` | Repor a tabela local `alvos` em `publicacao_do_bloqueio`. | Base **1** / cura **0** / mutante **1** |
| 2 · Escritor | `ponto/services/cartorio.py:1910` | A ata entregue à lavra perde os IDs `[41, 42]`. `ponto/tests/test_os6_lastro_sem_banco.py:17` | Apagar a atribuição de `ata['chamados_acusadores']`. | Base **0** / cura **0** / sem a regra **1** |
| 2 · Propagador | `folha/export.py:1410` | O dia retido devolve `()` onde a ata fornece `(41, 42)`. `ponto/tests/test_os6_lastro_sem_banco.py:42` | Fazer `_retem` devolver `()` no campo `chamados_acusadores`. | Base **0** / cura **0** / sem a regra **1** |
| 4 · Legado e L-129 | `folha/portas_retencao.py:251`, `folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:16` | O Retrato antigo com fio lavrado perde o endereço da ausência. O teste restaurado exige o filtro pelo colaborador da linha. `folha/tests/test_retrato_porta_pelo_motivo.py:510` | Esvaziar a leitura de `destinos_retencao` no legado. | Base **1** / cura **0** / mutante **1** |
| 5 · Ata exportada | [`r.md`](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/r.md:3) | Leitura da guarda em `ponto/portas/celula.py:1095`. | — | — |

O smoke em memória passou com balde **Admin** e os botões de 01/11 **Conferir chamado**, 10/11 **Conferir ausência**, 25/10 **Plano de Folgas** e 31/10 **Validar no fio**. Para os dois dias com tela do DP, os testes fornecem a mesma célula aos leitores e verificam a porta consumida por cada um. [Casos do smoke](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/tests/test_os6_fio_unico_sem_banco.py:103) · [Paridade dos leitores](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/tests/test_os6_fio_unico_sem_banco.py:162) [nao verificado]

**Execução local:** 108 testes sem banco passaram, além de 22 verificações com dublês de Django, incluindo o selo L-129. A suíte Django completa e o smoke em produção ficam [nao verificado]. [Selos dos leitores](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/chamados/tests/test_e3_r3_c6_sem_banco.py:218) · [L-129](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:78) [nao verificado]

Se a célula é relavrada entre leituras, o botão segue a porta publicada pela tarefa sobre a célula carregada. O `censo_alcance` também conta a rota publicada para `c5`. [Teste de relavra](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/tests/test_retrato_porta_pelo_motivo.py:472) · [Contagem do vigia](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/chamados/services/vigia_fio.py:636) [nao verificado]

```text
Publica o fio do dia retido pela tarefa do dia

OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA (origem=chamados/services/tarefa_do_dia.py:773 via porta_da_tarefa,
testemunha=folha/fora_da_folha.py:222 e folha/portas_retencao.py:93,
RED=test_os6_fio_unico_sem_banco.py:103/173/188 e test_os6_lastro_sem_banco.py:17/42,
quem-mais-le=vigia_fio.censo/censo_alcance + pautas_dos_discordantes + furo_sem_canal + cadastro_realidade,
juizes novos=0, padrao=Single Source of Truth)
```

## 03/12 12:00 · sessao f2ea0314e9f9 · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

RESUMO — A relavra pelo cartório recuperou os 240 minutos de C1 no teste em memória. Os quatro testes novos deram `rc 1` na base e `rc 0` com a cura. [test_relavra_abono_parcial.py](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/tests/test_relavra_abono_parcial.py:149) [nao verificado]

A grade persistida é o JSON `CelulaDia.ata`. O cartório monta a grade da jornada com batidas apuráveis e parciais pagas, copia `minutos_abonados` em `ata_do_dia` e grava pela porta `lavrar_veredito`. A folha lê essa ata via `grade_da_celula`. `dia_pago` recebe os minutos persistidos. `escala/models.py:1791` · `escala/utils.py:1234,2161` · `ponto/services/cartorio.py:788,1210,1922` · `ponto/portas/celula.py:1069` · `folha/export.py:329` · `escala/services/leitor_celula.py:433` · `ponto/services/dia_pago.py:431`

O modo `--abono-parcial` do comando existente seleciona, dentro da competência, os dias cujo abono projetado é positivo. Ele pula a competência exportada e imprime `exportadas_puladas`. O recorte mantém os eventos das atas lavradas e deixa as varreduras E2 e de cluster fora desse ato. `ponto/management/commands/processar_cartorio.py:32,51,77,96` · `ponto/services/cartorio.py:1022,1071,1215` · `ponto/portas/celula.py:994`

| Item | Sítio | RED na base | Mutante rejeitado | rc base / cura / mutante |
|---|---|---|---|---|
| C1 e idempotência | `ponto/tests/test_relavra_abono_parcial.py:149` | A ata seguiu sem os 240 minutos | Retirar a relavra e pagar 240 pelo ramo de chave ausente em `dia_pago`. Forçar novo carimbo na segunda passada | `1 / 0 / 1, 1` |
| Escopo | `ponto/tests/test_relavra_abono_parcial.py:164` | A base gravou o dia sem período e o dia de outra competência | Retirar o filtro de abono positivo. Retirar o filtro da janela | `1 / 0 / 1, 1` |
| Exportada | `ponto/tests/test_relavra_abono_parcial.py:171` | DRY omitiu a contagem e o apply gravou | Processar mesmo com `competencia_entregue=True` | `1 / 0 / 1` |
| DRY | `ponto/tests/test_relavra_abono_parcial.py:182` | A projeção de 240 não apareceu | Passar `apply_=True` ao cartório no DRY | `1 / 0 / 1` |

**DRY na sombra.** O comando usa as empresas do roteiro de frota da cópia e as competências 10, 11 e 12 de 2026. `bin/r5_idempotencia_frota.py:26` · `app/config/settings/sombra.py:29` · `app/ponto/management/commands/processar_cartorio.py:29`

```bash
for empresa in 2 3 4; do
  for mes in 10 11 12; do
    PYTHONDONTWRITEBYTECODE=1 DJANGO_SETTINGS_MODULE=config.settings.sombra \
      python3 manage.py tenant_command processar_cartorio --schema=juliani \
      --empresa "$empresa" --abono-parcial "$mes" 2026 || exit
  done
done
```

O recorte local somou 37 testes verdes com dublês de Django e ORM, incluindo os vizinhos de abono, `dia_pago` e cartório. O teste novo recebe a grade C1 como fixture e executa o caminho de relavra e leitura. Execução na sombra, contagem real de exportadas e suíte Django completa [nao verificado]. `ponto/tests/test_relavra_abono_parcial.py:37,50,149` · `escala/tests/test_abono_parcial_sem_par_fechado.py:16` · `ponto/tests/test_retrato_exportada.py:43` · `ponto/tests/test_out_do_lote.py:188`

```text
OBRA: ABONO-X-SAIDA-ANTECIPADA

Relavra o abono parcial pela grade da jornada

LEI-AKITA: origem=escala/utils.py:2161 e ponto/services/cartorio.py:788, testemunha=dia_pago le a grade, RED=ponto/tests/test_relavra_abono_parcial.py:149, quem-mais-le=ponto/services/fechamento.py:1181 e folha/porta_export.py:145 e folha/export.py:1202, juizes novos=0, padrao=projecao reconstruivel
```

## 03/12 11:53 · sessao 46f66a8a213a · INTERVALO-PRE-ASSINALADO-CONTRATO · censo · origem=Code

## CENSO

- ESCRITORES: No HEAD `edf254f7d744180d1fa65868d8e695080662c543`, o **12x36** desconta a pausa reconhecida e grava o suprimido acima de 10 min quando a jornada bruta passa de 360 min. O **comercial** desconta a pausa acima de 240 min brutos e apura a indenização acima de 360 min líquidos. O **partido** exige pelo menos dois períodos no dia, confere o vão com a autoridade de turno e grava no período seguinte. O plantão delega ao 12x36. Há também uma escrita de zero quando a guarda de jornada sem previsto bloqueia o período. `app/ponto/motor_calculo_v2.py:69,235,1645–1654,2959–2985,3165–3209,3434–3453,3729–3730`
  - **Sítio único proposto.** Fazer uma única decisão para o **intervalo não batido**, com o vínculo e a evidência de pausa do dia já resolvidos, antes de fixar o desconto da jornada e a indenização. Hoje os ramos decidem separadamente. `_intra_minima` calcula o mínimo numérico, com precedência do perfil e depois `max(cadastrado, piso)`. `_limite_com_suprimido` já consome o resultado e devolve ao teto de HE no máximo o que o previsto descontou. Apenas zerar a rubrica deixa a jornada cheia e retira essa compensação do teto. A lista vazia também pode resultar de par incompleto, geometria ou recorte de janela, então a decisão precisa da evidência do dia. `app/ponto/motor_calculo_v2.py:557–558,643–650,716–750,899–909,1471–1499,1985–2031,2081–2112,2658–2660,2971–2985,3042,3341,3480,3602`
  - **Como a flag chega ao dia.** O DNA congela IDs do vínculo e do tipo, marcos, lâmpadas e `intervalo_livre`. A flag vem do `TipoEscala` do vínculo selecionado para o dia, com precedência da geradora vigente da célula. O fechamento entrega esse tipo ao motor por fatia. `periodos_do_dia(cel, motor.escala)` lê ata e DNA, retorna pausa batida com as duas pontas, cadastrado quando falta ponta de pausa fixa e, por duração, consulta `celula.data`. A flag sai em `intervalo['indenizavel']`. Hoje o motor extrai dali os pares com batidas reais. O partido pula essa passagem pela ata e usa a geometria. `app/escala/models.py:108` · `app/ponto/management/commands/gerar_celulas.py:85–112` · `app/escala/alimentacao.py:269–286` · `app/ponto/services/fechamento.py:239–245,324–346` · `app/ponto/juiz_batida.py:153–178,277–340` · `app/ponto/motor_calculo_v2.py:585–597,638–643,716–750,3180–3191`
  - **Pergunta e S2.** A pergunta operacional nasce no cartório e na fábrica a partir dos faltantes da ata, com vencimento e deduplicação. No S2 fornecido, **568 dias** combinam rubrica gravada, pausa reconhecida zero, pré-assinalação no juiz e flag `False`. O total de dias que satisfazem todas as condições do aval fica [nao verificado]. `app/ponto/services/cartorio.py:1061–1073` · `app/chamados/services/fabrica_da_celula.py:52–74,139–157,207–219` · `app/chamados/services/declaracao_texto.py:43–47` · `sonda/anexos:3` · `app/docs/RELATO.md:16`

- LEITORES: A rubrica sai do período em minutos e chega à lavratura diária e ao fechamento mensal em horas. A ata repassa a flag, e os leitores de cadastro e de template a usam para rotular o intervalo. A decisão monetária do motor ainda segue os ramos acima. `app/ponto/motor_calculo_v2.py:235,370,899,2971–2984` · `app/ponto/juiz_batida.py:337` · `app/escala/models.py:554–575` · `app/core/templatetags/hasner_filters.py:173–196`

  | Leitor | Fonte do valor |
  |---|---|
  | **DiaPago** | Na lavratura `motor`, soma os minutos já apurados dos períodos e das folgas trabalhadas, converte para horas e grava. `linhas_do_periodo`, `rubricas_do_dia` e a soma da competência leem o gravado. A lavratura `oraculo` recebe rubricas recompostas pelo calculador a partir dos pares e pausas. `app/ponto/services/dia_pago.py:210,240,325–333,377–395,583–596,866–889,934–958` · `app/ponto/services/fechamento.py:1300–1305,1344–1363,1374–1382` · `app/ponto/calculador/periodo.py:309–358,741–744,819–821` |
  | **Fechamento** | Recalcula por fatia, soma `ResultadoMes.horas_intrajornada_indenizada`, arredonda e grava `FechamentoMensal`. `fechamento_lido` usa a linha gravada na competência guardada e recalcula nas demais. `app/ponto/services/fechamento.py:659–676,859,1125,1245,1896–1904` · `app/ponto/motor_calculo_v2.py:370` |
  | **`porta_export`** | O vigia lê a intra já apurada nos períodos do espelho e recompõe o **teto de HE** para conferir duplicidade, inclusive na dobra. Também compara o mensal e a lavratura gravados. `app/folha/porta_export.py:385–395,476–485,541–580,601–612` |
  | **`folha/export.py` e TXT** | A montagem lê `horas_intra_indenizada` do fechamento recebido e emite o evento `intrajornada_diurna`. Sem injeção, lê o mensal gravado. Na geração do TXT pela tela, o clique injeta os fechamentos da leitura oficial, com reapuração fora da guarda e gravado na guardada. Para a retenção L-033, a folha lê os papéis da ata com `tipo_escala=None`. `app/folha/export.py:462,819–843,1266–1297` · `app/folha/views.py:215–220,270–276` · `app/ponto/services/fechamento.py:659–676` |
  | **Espelho e tela** | A intra de cada dia vem do `DiaPago` gravado. O resumo começa na soma do motor e, em janela de competência, usa o fechamento lido ou a soma da lavratura quando disponível. A tela imprime esses valores. `app/ponto/services/espelho.py:104,426–430,828–836,1205–1211,1330–1333` · `app/relatorios/cartao_pela_celula.py:69–101,141–146,181,325–350` · `app/templates/ponto/espelho.html:85–87,287–288` |
  | **PDF** | O PDF do espelho apura via fatia ou motor direto e usa o mesmo resumo da tela. A coluna `INTRAJ` exibe a lavratura diária. A apuração do motor também pode habilitar a coluna. A prévia PDF do export usa o mensal gravado e o PDF do TXT arquivado lê o conteúdo da exportação gravada. `app/relatorios/pdf_espelho.py:417–438,501–503,596–603,628,847–862,913–917` · `app/folha/validacao_pdf.py:58–68` · `app/folha/pdf_export.py:54–66,173–185` |
  | **Selos e conferência** | `test_ESTRUTURAL_o_motor_NAO_le_intervalo_indenizavel` exige por AST ausência do atributo e do literal, o oposto da L-031 para a decisão do intervalo não batido. O outro E3 sela o mínimo igual nas duas flags e o repasse pelo juiz. A enumeração de minutos e horas está no medidor estrutural do dia, e os selos S5b, lote e O280 enumeram a rubrica na saída do cálculo. O DIFF soma os minutos do motor. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179` · `app/ponto/tests/test_e3_completa_o_marco_manda.py:176–210` · `app/docs/LEIS.md:79` · `app/core/medida_leitor_do_dia.py:47–59` · `app/ponto/tests/test_s5b_vinculo_do_dia_efeito.py:53` · `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:49` · `app/ponto/tests/test_o280_bateria_da_lei.py:176,1415–1424,4648,5449` · `app/ponto/management/commands/diff_calculador.py:254` |

- Arquivos em comum com obras em voo: Pelo critério de commits à frente de `main`, 23 worktrees têm histórico nos arquivos pedidos e 19 têm diff líquido desde a base comum. As faixas abaixo são linhas na própria worktree, agrupadas por proximidade. A checagem com `main` em `c0cfa6d888a9` deu a mesma lista que a base `edf254f7`. Nenhuma das 23 trouxe mudança em `app/ponto/juiz_batida.py`. `/home/ronald/saas-hasner/.git/refs/heads/main:1` · `/home/ronald/saas-hasner/.git/refs/heads/codex/intervalo-pre-assinalado-114642:1`

  | Worktree | `app/ponto/motor_calculo_v2.py` | `app/ponto/turnos.py` |
  |---|---|---|
  | `wt-codex-abono-x-saida-antecipada-045441` | — | 707–803, 2568–2861 |
  | `wt-codex-abono-x-saida-antecipada-184735` | 453–483, 1244–1324 | 248–262, 1314, 2665–2701 |
  | `wt-codex-abono-x-saida-antecipada-235957` | — | 2560–2853 |
  | `wt-codex-dia-da-batida-juiz-unico-100254` | — | 2951–3158 |
  | `wt-codex-dia-da-batida-juiz-unico-103044` | — | 1835–2032, 2901–3129 |
  | `wt-codex-dia-da-batida-juiz-unico-221940` | — | 1835–2034, 2915–3162 |
  | `wt-codex-feriado-sem-limite-do-suprimido-003136` | 726–764, 1860–1909, 2670–2689, 2938–2982, 3223–3235, 3392–3565 | — |
  | `wt-codex-heranca-pouso-091551` | 293, 1149, 1617, 2552–2706, 2800–2939, 3146–3165, 3522–3689 | — | [nao verificado]
  | `wt-codex-par-pelo-turno-010806` | — | 4–508, 1004–1523, 1858–2040, 3001–3187 |
  | `wt-codex-par-pelo-turno-111717` | — | 4–507, 1003–1523, 1855–2378, 3020–3270 |
  | `wt-codex-par-pelo-turno-215214` | — | 56–324, 987–1502 |
  | `wt-codex-par-pelo-turno-222914` | — | 4–328, 991–1505, 1840–2020, 3002–3156 |
  | `wt-codex-ramo2-b-em-turno-que-cruza-084712` | 235–287, 828–1139, 1681–2035, 2826–2847, 3046–3087, 3523–3891 | — |
  | `wt-codex-ramo2-b-em-turno-que-cruza-111717` | 235–301, 792–1102, 1630–1971, 2260–2332, 2763–2786, 2985–3389, 3473–3784 | — |
  | `wt-codex-ramo2-b-em-turno-que-cruza-163306` | 235–295, 1518–1859, 2645–2668, 2867–3264, 3348–3492 | — |
  | `wt-codex-ramo2-b-em-turno-que-cruza-221946` | 235–301, 792–1103, 1631–1979, 2765–2788, 2987–3028, 3470–3841 | — |
  | `wt-codex-ramo2-heranca-vao-000938` | 293, 1149, 1617, 2552–2706, 2800–2939, 3146–3165, 3522–3689 | — |
  | `wt-codex-ramo2-heranca-vao-150705` | 2576–2701, 2795–2860, 3140–3170, 3533–3700 | — |
  | `wt-codex-tela-diz-tipo-do-toque-005710` | — | 2332, 2502–2533, 2972–2978 |

  As quatro ocorrências apenas no histórico são `wt-codex-e1-previsao-24h-083708` e `wt-codex-e1-previsao-24h-223128`, com a v6 `f8d398282` desfeita por `8d81e64c5`, e `wt-codex-o30-f3-construir-225036` e `wt-codex-o30f3-c18-224306`, cujo merge `4cca2e935` importou trechos já presentes no `main`. A worktree de FERIADO na tabela é anterior ao pouso documentado `03e430f59`. `f8d398282:app/ponto/motor_calculo_v2.py:3404–3412` · `8d81e64c5:app/ponto/motor_calculo_v2.py:3404–3428` · `4cca2e935:app/ponto/motor_calculo_v2.py:453–479,1214–1259,1292–1315` · `4cca2e935:app/ponto/turnos.py:1850–1928,2193–2239,2971–3024` · `app/docs/BACKLOG.md:2083` · `app/docs/RELATO.md:17488`

DECISOES:

- **L-031 e O49.** Vale o aval `L031-E-PARADAS-0312-1150` fornecido no enunciado. Para intervalo não batido, `False` aplica a pré-assinalação, sem HE pela pausa e sem indenização, e a batida faltante vira pergunta. `True` indeniza só o suprimido. A decisão escrita fecha a questão que ainda aparece aberta no `RELATO` do hash auditado. `app/docs/LEIS.md:79` · `app/docs/BACKLOG.md:1488` · `app/docs/RELATO.md:16`
- **L-032 e L-033.** O cadastrado sai da jornada, e a batida de pausa dentro do envelope vale como intervalo. Dia com entrada e saída batidas e furo apenas de pausa continua pagável, com a pergunta aberta. O corte do miolo liga a pergunta à lâmpada apagada da célula e prevê a pausa deslizante sem pergunta. `app/docs/LEIS.md:80–81` · `app/docs/CORTES.md:420` · `app/folha/export.py:1272–1297`
- **INTERVALO-LEIS-1-4-2611.** `PROMPTS` e `RELATO` registram como respondidos os quatro pontos do dossiê sobre cobrança, testemunho parcial, pausa por duração e efeito no noturno. O teor individual das quatro respostas fica [nao verificado] na cópia. `app/docs/PROMPTS.md:3026` · `app/docs/RELATO.md:892` · `app/docs/CORTES.md:420`
- **Fora do aval.** O intervalo **batido curto** segue a apuração atual do suprimido, com a tolerância vigente. O V2 usa o cadastro existente, alcança da competência 11 em diante e destina 09/10 à Pauta DP. `app/docs/PROMPTS.md:2900–2901` · `app/docs/BACKLOG.md:2763` · `app/ponto/motor_calculo_v2.py:69,2971–2984,3436–3452`

perguntas de lei: 0

## 03/12 11:52 · sessao d8a63ad1aba1 · - · - · origem=Ronald (tmux)

Censo Git ancorado em `edf254f7d744180d1fa65868d8e695080662c543`. Entre 96 worktrees `wt-codex-*`, 58 tinham commits fora da `main` da cópia, 23 tinham histórico nos arquivos procurados e 19 tinham mudanças líquidas em relação ao ancestral comum. Nenhuma tocava `app/ponto/juiz_batida.py`. Enviei as 19 worktrees e as faixas de cada arquivo ao coordenador. O avanço documental de `main` para `c0cfa6d88` produziu o mesmo censo. `/home/ronald/saas-hasner/.git/refs/heads/main:1`

As duas cópias E1 retêm a mudança de v6 e sua reversão, `app/ponto/motor_calculo_v2.py:3404–3428` em `8d81e64c5`. As duas O30 têm o mesmo merge `4cca2e935`, que propaga mudanças já presentes na `main`, `app/ponto/motor_calculo_v2.py:453–479,1214–1259,1292–1315` e `app/ponto/turnos.py:1850–1928,2193–2239,2971–3024` nesse merge. A cópia antiga do FERIADO satisfaz o filtro Git e a versão posterior da obra já consta como pousada. `app/docs/BACKLOG.md:2083` · `app/docs/RELATO.md:17488`

## 03/12 11:51 · sessao c842c23e20ce · - · - · origem=Ronald (tmux)

- **DiaPago e fechamento.** `DiaPago.lavrar` soma os minutos entregues pelo motor em horas e grava `horas_intra_indenizada`. `soma_da_competencia`, `linhas_do_periodo` e `rubricas_do_dia` leem a lavratura. O fechamento reapura pela fatia, soma a rubrica do resultado do motor, grava o mensal e entrega os mesmos períodos a `DiaPago`. A leitura `fechamento_lido` usa o mensal gravado na competência guardada e deriva nas demais. `app/ponto/services/dia_pago.py:210,240,377–395,583–596,866–889,934–958` · `app/ponto/services/fechamento.py:659–676,859,1125,1245,1300–1304,1896–1904` · `app/ponto/motor_calculo_v2.py:370`
- **Folha, TXT e vigias.** `eventos_do_fechamento` lê `horas_intra_indenizada` do objeto recebido. `montar_linhas_export` usa o mensal gravado quando chamado sem objetos. A geração real do TXT injeta os objetos de `recalcular_fechamento_mes(somente_leitura=True)`, com reapuração fora da guarda e foto na guardada. `porta_export.medir` lê intra calculada no resultado do espelho, recompõe o teto de HE e compara também lavraturas gravadas. A exceção L-033 lê os papéis do juiz com `tipo_escala=None`. `app/folha/export.py:462,819–843,1266–1279` · `app/folha/views.py:215–220,270–289` · `app/folha/porta_export.py:385–395,458–473,476–485,541–580`
- **Espelho e PDFs.** O espelho apura via motor e lê a intra diária de `DiaPago`. O resumo usa a autoridade comum `folha_manda`: fechamento lido, soma de `DiaPago` ou soma do motor conforme o período e a disponibilidade. O PDF do espelho apura via fatia ou chamada direta, aplica `folha_manda` e obtém os dias da tela. A coluna INTRAJ usa o valor lavrado e a existência de minutos no motor também pode habilitar sua exibição. O PDF de validação do export monta a prévia a partir do mensal gravado. O PDF do TXT arquivado interpreta o conteúdo de `ExportacaoDominio`. `app/ponto/services/espelho.py:104,426–430,459,828–836,1206–1211,1330–1333` · `app/templates/ponto/espelho.html:85–87,287–288` · `app/relatorios/cartao_pela_celula.py:69–76,141–146,181,325–350` · `app/relatorios/pdf_espelho.py:417–438,501–503,596–603,628,788,847–862,913–917` · `app/folha/validacao_pdf.py:58–68` · `app/folha/pdf_export.py:54–66,173–185`
- **Flag e selos.** O juiz repassa a flag e o cadastro/filtro a lê para o rótulo visual. A L-031 já registra a falta do leitor monetário e o selo que cobra o oposto, por AST de atributo e literal. O outro selo E3 mantém o mínimo igual com ambas as flags e verifica o repasse pelo juiz. O medidor estrutural da lavratura enumera o campo de minutos do motor e o correspondente campo de horas persistidas. `app/ponto/juiz_batida.py:337` · `app/escala/models.py:554–575` · `app/core/templatetags/hasner_filters.py:173–196` · `app/docs/LEIS.md:79` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179` · `app/ponto/tests/test_e3_completa_o_marco_manda.py:176–210` · `app/ponto/tests/test_juiz_batida.py:87–90` · `app/core/medida_leitor_do_dia.py:47–59`
- **Leitores técnicos.** O DIFF soma minutos entregues pelo motor. O calculador tem apuração e materialização próprias e lê a rubrica no ramo histórico de dobra. O CSV de horas mensal lê `FechamentoMensal` gravado. `app/ponto/management/commands/diff_calculador.py:254` · `app/ponto/calculador/periodo.py:330–358,741–744,820` · `app/ponto/calculador/regras.py:417` · `app/relatorios/views.py:72–99`

## 03/12 11:50 · sessao 24f7f78cc310 · - · - · origem=Ronald (tmux)

- **ESCRITORES:** No HEAD, o 12x36 desconta a pausa reconhecida em janela e grava o mínimo menos a pausa, acima da tolerância de 10 min. O comercial desconta em jornada bruta superior a 240 min e indeniza se a líquida supera 360 min. O partido examina o vão entre dois períodos do dia e grava no período seguinte. O plantão delega ao 12x36. `app/ponto/motor_calculo_v2.py:69,2959–2985,3170–3209,3434–3453,3729–3730`
- **Sítio único proposto:** decisão compartilhada de intervalo não batido, com a pausa já qualificada pela autoridade, antes de calcular desconto e indenização. `_intra_minima` dá o piso numérico e `_limite_com_suprimido` consome a rubrica para evitar HE duplicada, com teto no desconto do previsto. Hoje o motor só menciona a flag em comentário. A lista vazia pode decorrer de meia batida, geometria ou recorte e exige o contexto da ata. `app/ponto/motor_calculo_v2.py:643,659–750,899–909,1471–1499,1985–2031,2081–2112,2658–2660`
- **Flag e dia:** o DNA congela `vinculo_id`, `tipo_escala_id`, marcos e `intervalo_livre`. `vinculo_do_dia` aplica a geradora vigente. Fechamento monta a fatia com o tipo desse vínculo. `periodos_do_dia` compara ata/DNA e repassa a flag em `intervalo['indenizavel']`, lendo o `TipoEscala` recebido. Em pausa fixa incompleta devolve valor cadastrado e diagnóstico. Por duração consulta `celula.data`, sem janela ou pergunta nesse ramo. A pergunta operacional nasce na fábrica pela ata, vencimento e deduplicação. `app/ponto/management/commands/gerar_celulas.py:85–112` · `app/escala/alimentacao.py:269–286` · `app/ponto/services/fechamento.py:239–245,324–346,829–858` · `app/ponto/motor_calculo_v2.py:643` · `app/ponto/juiz_batida.py:153–180,277–341` · `app/ponto/services/cartorio.py:1061–1073` · `app/chamados/services/fabrica_da_celula.py:52–74,139–157,218–219`
- **Oráculo:** a lavra `motor` recebe o mesmo resultado do fechamento. A lavra `oraculo` recompõe a rubrica a partir dos intervalos reconhecidos. `app/ponto/services/fechamento.py:1296–1305,1326–1329,1344–1363,1375–1382` · `app/ponto/calculador/periodo.py:309–333,349–358,741–744,819–821`
- **Leis:** L-031 fixa a flag para o intervalo não batido. L-032 fixa dedução do cadastrado e reconhecimento da pausa no envelope. L-033 torna pagável o dia fechado cujo único furo é a pausa, com a pergunta aberta. PROMPTS e RELATO registram as quatro perguntas do dossiê como respondidas. O corte do miolo manda perguntar pela lâmpada apagada e distingue a pausa livre. O BACKLOG V2 registra “sem cobrança” e preserva a regra atual de intervalo batido curto. O literal `L031-E-PARADAS-0312-1150` está no enunciado e não consta nos arquivos consultados [nao verificado]. `app/docs/LEIS.md:79–81` · `app/docs/PROMPTS.md:3026` · `app/docs/RELATO.md:892` · `app/docs/CORTES.md:420` · `app/docs/BACKLOG.md:2763`

## 03/12 11:34 · sessao b5f2fdeec7bb · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO — S2 **339** · S3 **382** · S4 **54** colaboradores. `sonda/anexos:6`

```text
{"secao": "S2_AGREGADO", "n": 339, "n_por_total": {"1,0": 56, "2,0": 21, "outro": 262}, "combinacoes": [{"pausa_zero": false, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": false, "n_dias": 154}, {"pausa_zero": false, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": true, "n_dias": 21}, {"pausa_zero": false, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": false, "n_dias": 4}, {"pausa_zero": false, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": true, "n_dias": 9}, {"pausa_zero": true, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": false, "n_dias": 10}, {"pausa_zero": true, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": true, "n_dias": 568}, {"pausa_zero": true, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": false, "n_dias": 0}, {"pausa_zero": true, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": true, "n_dias": 1669}, {"pausa_zero": false, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": null, "n_dias": 8}, {"pausa_zero": true, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": null, "n_dias": 17}, {"pausa_zero": true, "intervalo_indenizavel": null, "pre_assinalada_no_juiz": null, "n_dias": 1}, {"pausa_zero": true, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": null, "n_dias": 10}, {"pausa_zero": null, "intervalo_indenizavel": null, "pre_assinalada_no_juiz": null, "n_dias": 6}, {"pausa_zero": false, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": null, "n_dias": 1}], "quadrantes_o49": [{"intra_gravada": false, "intervalo_indenizavel": false, "n_dias": 3129}, {"intra_gravada": false, "intervalo_indenizavel": true, "n_dias": 633}, {"intra_gravada": true, "intervalo_indenizavel": false, "n_dias": 778}, {"intra_gravada": true, "intervalo_indenizavel": true, "n_dias": 1693}, {"intra_gravada": false, "intervalo_indenizavel": null, "n_dias": 28}, {"intra_gravada": true, "intervalo_indenizavel": null, "n_dias": 7}]}
{"secao": "S3_AGREGADO", "n": 382, "n_com_par_22h_trabalhadas": 3, "n_com_par_22h_normais": 3, "n_com_par_22h_HE100_e_folga": 0, "n_HE100_zero_nas_celulas": 349, "n_sem_lavratura_em_alguma_celula": 33, "n_HE100_zero_no_mensal": 361, "n_sem_mensal": 17}
{"secao": "S4_AGREGADO", "n": 54, "n_com_25_datas": 0, "n_com_25_dias_distintos": 0, "comum_25": {}, "perfis_25": []}
FIM S2=339 S3=382 S4=54
```

As referências `sonda/anexos:N` contam as linhas do anexo colado a partir de `sonda_leitura`, incluindo a linha em branco.

### S2 · Intrajornada 0243

Dos **339 colaboradores**, **56** têm **1,0 h**, **21** têm **2,0 h** e **262** têm outro total. Em **2.237 dos 2.478 dias com intrajornada gravada (90,3%)**, a pausa reconhecida foi zero e o juiz indicou pré-assinalação. Foram **568 dias** com `intervalo_indenizavel=False` e **1.669** com `True`. `sonda/anexos:3`

| Pausa reconhecida = 0 | `intervalo_indenizavel` | Pré-assinalada no juiz | Dias · `sonda/anexos:3` |
|---|---|---|---:|
| `false` | `false` | `false` | 154 |
| `false` | `false` | `true` | 21 |
| `false` | `true` | `false` | 4 |
| `false` | `true` | `true` | 9 |
| `true` | `false` | `false` | 10 |
| `true` | `false` | `true` | 568 |
| `true` | `true` | `false` | 0 |
| `true` | `true` | `true` | 1.669 |
| `false` | `false` | `null` | 8 |
| `true` | `false` | `null` | 17 |
| `true` | `null` | `null` | 1 |
| `true` | `true` | `null` | 10 |
| `null` | `null` | `null` | 6 |
| `false` | `true` | `null` | 1 |

**O49.** Com a flag `False`, foram **778 dias com** intrajornada indenizada gravada e **3.129 sem**. Com a flag `True`, foram **1.693 com** e **633 sem**. Com `null`, foram **7 com** e **28 sem**. `sonda/anexos:3`

**A saída, sozinha, não prova que o motor ignora a flag.** Ela prova que `False` **não impediu a indenização gravada em 778 dias**, dos quais **568** tinham pausa zero e pré-assinalação no juiz. Esse é o grupo que mais diretamente contrasta com a O49, que prevê `False` sem indenização para intervalo não batido. Na cópia, o código confirma que o motor não consulta a flag para decidir a indenização. O ramo 12x36 calcula o mínimo menos a pausa reconhecida e grava o suprimido acima da tolerância. `sonda/anexos:3` · `app/docs/BACKLOG.md:1488` · `app/ponto/motor_calculo_v2.py:899` · `app/ponto/motor_calculo_v2.py:2971`

**INTERVALO-PRE-ASSINALADO-CONTRATO** explicaria o padrão de intervalo cadastrado que o juiz trata como pré-assinalado enquanto o motor reconhece zero de pausa e grava o suprimido. No `colab_id` 32, em 22/10, a amostra mostra janela declarada, pausa zero e 60 min indenizados com a flag `False`. A regra proposta no BACKLOG descontaria o intervalo cadastrado da jornada, zeraria a intra e dispensaria cobrança no dia sem batida de intervalo. Com batida curta, seguiria indenizando o suprimido. Quantos dos **2.237 dias** satisfazem todas as condições da proposta [nao verificado]. `sonda/anexos:3` · `sonda/anexos:14` · `app/ponto/juiz_batida.py:302` · `app/docs/BACKLOG.md:2761`

### S3 · HE100 0200 no 12x36 em 02/11, 15/11 e 20/11

| Medida | Resultado | Fonte |
|---|---|---|
| Colaboradores no recorte | 382 | `sonda/anexos:4` |
| Com pelo menos um par de 22,0 h | **3** em horas trabalhadas, **3** em horas normais e **0** em HE100 + folga | `sonda/anexos:4` |
| HE100 nas células gravadas | **349** com zero. **33** sem lavratura em pelo menos uma célula | `sonda/anexos:4` |
| HE100 no mensal | **361** com zero, **4** com valor diferente de zero e **17** sem mensal | `sonda/anexos:4` |
| Traço no detalhe visível | Feriado reconhecido nas três datas. A flag sindical aparece como `false` ou `null`. Onde há lavratura no trecho, a dobra do motor aparece como `false`. | `sonda/anexos:8` · `sonda/anexos:13` · `sonda/anexos:24` |

O padrão visível é coerente com o BUG 91. No 12x36, o código parte de hora simples no feriado e habilita a dobra por cláusula cadastrada. Os `colab_id` dos três pares de 22,0 h e a flag sindical específica desses casos ficam [nao verificado]. `app/core/models.py:49` · `app/core/regua_cct.py:473` · `sonda/anexos:4`

### S4 · 8792

| Medida | Resultado | Fonte |
|---|---|---|
| Colaboradores no recorte | 54 | `sonda/anexos:5` |
| Com 25 datas ou com 25 dias distintos | **0** em ambas as contagens | `sonda/anexos:5` |
| Tipos, situação e afastamento em comum no grupo de 25 | Grupo vazio, com `comum_25={}` e `perfis_25=[]`. O perfil dos casos da auditoria do DP fica [nao verificado]. | `sonda/anexos:5` · `app/docs/BACKLOG.md:2758` |

Na cópia, a 8792 conta as datas de ausências aprovadas cujo efeito vigente é desconto, recortadas à competência. O catálogo-base classifica `falta` como desconto e `afastamento_inss` como supressão. `app/folha/export.py:88` · `app/folha/export.py:179` · `app/folha/export.py:218` · `app/ponto/catalogo/ausencias.py:88` · `app/ponto/catalogo/ausencias.py:93`

## 03/12 11:30 · sessao a312d402c22d · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

**RESUMO — 17/17 testes classe A verdes na cópia. A matriz do Resolver passou com 8/8 casos, incluindo o novo RED.** `app/core/tests/test_medida_turno_do_par.py:552`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:419`, `app/core/tests/test_contract_esmeril.py:22`, `app/chamados/tests/test_e3_c8c_sem_banco.py:151`, `app/ponto/tests/test_os6_turno_aberto_saida.py:91`, `app/ponto/tests/test_resolver_passa_na_frente.py:368`

A validação do Resolver e o recorte consultam `marcos_da_competencia()['trancada']` pela mesma porta, sob a trava do colaborador. As batidas reais e planejadas usam `_so_a_data`, a conversão civil do fechamento. O contador voltou a **81**. Atualizei a linha deslocada de `competencia_fechada` e publiquei os dois candidatos B2 medidos, o histórico do app e a data do relógio usada para gerar a célula. `app/ponto/services/veredito_celula.py:268`, `app/ponto/janelas.py:37`, `app/ponto/services/fechamento.py:1668`, `app/ponto/services/veredito_celula.py:371`, `app/core/tests/test_medida_turno_do_par.py:111`, `:292`, `:388`, `:467`

| Teste | Classe | Sítio curado | rc | [nao verificado]
|---|---|---|---:|
| `test_quem_le_a_tranca_em_producao` | A | `app/ponto/janelas.py:37`, `app/ponto/services/veredito_celula.py:274` | 0 |
| `test_ruff_zero` | A | `app/ponto/services/veredito_celula.py:220` | 0 |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A | `app/core/tests/test_medida_turno_do_par.py:292` | 0 |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | A | `app/core/tests/test_medida_turno_do_par.py:388`, `:467` | 0 |
| `test_selo_turno_sem_derivacao_nova` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |

**Comandos na cópia**

- `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest -v ponto.tests.test_resolver_passa_na_frente ponto.tests.test_os6_turno_aberto_saida` deu **rc 0**, 16 testes. `app/ponto/tests/test_resolver_passa_na_frente.py:114`, `app/ponto/tests/test_os6_turno_aberto_saida.py:90`
- `PYTHONDONTWRITEBYTECODE=1 python3 -B -`, com `unittest.TextTestRunner` em memória, deu **rc 0** nos oito testes do O44, da catraca e do C8c selecionados na tabela. Usei o rito sem Django da catraca e carreguei a classe estrutural do O44 por AST. `app/core/tests/test_medida_turno_do_par.py:28`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:331`, `app/chamados/tests/test_e3_c8c_sem_banco.py:151`
- `RUFF_NO_CACHE=true ruff check . --output-format concise`, pelo `test_ruff_zero`, e `ruff check --config ruff.toml --no-cache` nos cinco arquivos tocados deram **rc 0**. Usei Ruff `0.17.4`, disponível em cache. A versão `0.16.4` fixada pela casa, a suíte inteira e a classe B estão **[nao verificado]** nesta volta. `app/core/tests/test_contract_esmeril.py:22`, `app/ruff.toml:1`, `app/requirements.txt:34`

**RED e mutantes**

- **Tranca.** Restaurei em memória a chamada direta a `competencia_trancada` em cada um dos dois sítios da c1, isoladamente. Cada mutante deu **rc 1** e o O44 nomeou o respectivo arquivo na asserção. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:433`
- **Data civil.** O novo teste falhou com **rc 1** ao carregar em memória o serviço de `4b7fbba13`, pois as duas batidas planejadas deixaram de passar pela porta civil. O mutante que trocou `_so_a_data(b.timestamp)` por `timezone.localdate(b.timestamp)` nas duas coleções reproduziu o RED e fez o C8c cair com **82 > 81**, ambos com **rc 1**. `app/ponto/tests/test_resolver_passa_na_frente.py:394`, `app/ponto/services/veredito_celula.py:371`, `app/core/tests/test_medida_turno_do_par.py:517`
- **Escrita após a meia-noite.** Substituir a guarda das batidas que alcançam outro dia por `if False:` deu **rc 1**. O novo teste recebeu `sucesso` onde exigia recusa. `app/ponto/services/veredito_celula.py:373`, `app/ponto/tests/test_resolver_passa_na_frente.py:390`
- **B023.** Remover o argumento default `ato_motivo=ato_motivo` da lambda deu **rc 1**, com B023 na captura do motivo do laço. `app/ponto/services/veredito_celula.py:220`

Certificação pelo Code e verificação pelo opus **[nao verificado]**.

```text
OBRA: RESOLVER-PASSA-NA-FRENTE

Usa o recorte da competência para validar o Resolver sob a trava
do colaborador e consome a data civil já apurada pelo fechamento.
Vincula o motivo de cada iteração, atualiza o censo e completa o
dublê da OS6.

LEI-AKITA (origem=app/ponto/janelas.py:37 e app/ponto/services/fechamento.py:1703, testemunha=app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:419 e app/ponto/tests/test_resolver_passa_na_frente.py:368, RED=chamada direta e derivação civil reintroduzidas morrem, quem-mais-le=app/ponto/nucleo.py:46 e app/ponto/services/cartorio.py:2084 para o recorte e app/ponto/services/par_relampago_na_lista.py:106 para a data civil, juizes novos=0, padrao=Single Source of Truth)
```

## 03/12 11:30 · sessao 44ca43b18067 · INVENTARIO-PELA-REGRA · sonda · origem=Code

A última linha da saída fornecida é `DETALHE CORTADO na sonda: 775 linhas por colab, impressas ate 200 KB`, fora do formato exigido `FIM S2=.. S3=.. S4=..`. Referência no arquivo original [nao verificado].

## 03/12 11:22 · sessao 8d9d2f5dea30 · INVENTARIO-PELA-REGRA · sonda · origem=Code

O anexo termina no meio da linha de S3 abaixo, sem o rodapé `FIM S2=.. S3=.. S4=..`. A conclusão da execução em PROD fica [nao verificado].

```text
{"secao": "S3", "colab_id": 567, "dias": [{"data": "2026-11-15", "tipo_ciclo": "12x36", "c---- FIM DO DADO ----
```

## 03/12 11:22 · sessao 37729800a5de · RESOLVER-PASSA-NA-FRENTE · leitura · origem=Code

**RESUMO — 17 A, 1 B, 0 C.** As 18 classificações têm a asserção e a origem na tabela.

| Teste | Classe | Prova arquivo:linha | Cura sugerida | [nao verificado]
|---|---|---|---|
| `test_quem_le_a_tranca_em_producao` | A | O diff acrescentou duas chamadas diretas a `competencia_trancada`, em `app/ponto/janelas.py:37` e `app/ponto/services/veredito_celula.py:276`. O selo encontrou os dois arquivos em `fora` e esperava `{}` em `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:433`. | Concentrar a consulta ao juiz de tranca em uma porta com papel explícito no O44, usada tanto na validação quanto no recorte. Preservar a consulta sob a trava do colaborador. |
| `test_ruff_zero` | A | **B023** em `app/ponto/services/veredito_celula.py:222:58`. A lambda do diff captura `ato_motivo`, variável do laço atribuída na linha 219. Na base, o motivo era calculado dentro da lambda a partir de `data` (`57796e460`, mesmo arquivo, linha 202). O selo exigia `returncode == 0` e recebeu `1` em `app/core/tests/test_contract_esmeril.py:24`. | Vincular o motivo de cada iteração ao criar o callback e manter a correção no serviço. |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A | A igualdade dos mapas falhou em `app/core/tests/test_medida_turno_do_par.py:567`. A inserção em `app/ponto/janelas.py:8` deslocou a ocorrência registrada de `competencia_fechada` de `84` para `120`. O diff também adicionou a entrada B1 de `app/ponto/services/veredito_celula.py:373–374`. O registro anterior está em `app/core/tests/test_medida_turno_do_par.py:292`. | Resolver a nova derivação B1 e regenerar `LINHAS_REGISTRADAS` sobre o diff final, no mesmo commit. |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | A | As duas conversões de `b.timestamp` em `app/ponto/services/veredito_celula.py:373–374` entram como uma função B1 nova. A chamada em `app/core/tests/test_medida_turno_do_par.py:551` cai na linha 515 com `82 <= 81` falso. O censo conta entradas por função em `app/core/medida_turno_do_par.py:426–429`. | Fazer o Resolver consumir datas civis já apuradas pela porta responsável pela competência da batida e conferir que o contador volta a 81. |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | A | A chamada com o mutante em `app/core/tests/test_medida_turno_do_par.py:722` já recebe o B1 extra de `app/ponto/services/veredito_celula.py:373–374`. A linha 515 falha com `82 <= 81` antes das asserções sobre o candidato amplo. | Retirar a derivação B1 do Resolver e manter a prova de que os candidatos amplos do mutante passam pela catraca. |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | A | A chamada com o mutante em `app/core/tests/test_medida_turno_do_par.py:584` falha na linha 515 com `82 <= 81` pelo B1 de `app/ponto/services/veredito_celula.py:373–374`, antes da checagem de composição da linha 587. | Retirar a derivação B1 do Resolver e preservar a prova de mudança na composição. |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | A | O mutante subtrai 1 na linha 861 e espera `AssertionError` com `MESMO commit` na linha 862 de `app/core/tests/test_medida_turno_do_par.py`. Com o B1 do diff em `app/ponto/services/veredito_celula.py:373–374`, `82 − 1 = 81`, exatamente o registrado. A catraca aceita o valor. | Restabelecer a medição real em 81 para que o mutante volte a exercitar a queda para 80. |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | A | `timezone.localdate(agora)` no código novo de `app/chamados/services/pergunta_no_app.py:89` acrescentou `encerradas_pelo_resolver` a `B2_menos_B1`. Foi a única mudança nas listas de candidatos medidas. A igualdade com `CLASSIFICAR` falhou em `app/core/tests/test_medida_turno_do_par.py:573`. | Se o cálculo da competência vigente ficar nesse leitor, publicar o novo candidato em `CLASSIFICAR` no mesmo commit. Manter os critérios do censo. |
| `test_MORDE_o_produto_tem_UM_nome` | B | O teste e `app/docs/PROMPTS.md` têm blobs idênticos na base e na c1. `recado` é proibido em `app/pautas/tests/test_contract_vocabulario.py:19`. Nas duas árvores, a única ocorrência apurada foi `app/docs/PROMPTS.md:3391`, que quebra `ruins == []` em `app/pautas/tests/test_contract_vocabulario.py:46`. | **A `main` consultada, `d55aa5f79`, já tem a cura.** `fa3c4d7e8` trocou `recado velho` por `aviso velho` em `app/docs/PROMPTS.md:3391`. A varredura das fontes rastreadas na `main` deu zero ocorrências. |
| `test_selo_turno_sem_derivacao_nova` | A | O selo chama a mesma `_catraca` em `app/chamados/tests/test_e3_c8c_sem_banco.py:160`. O B1 acrescentado em `app/ponto/services/veredito_celula.py:373–374` faz `82 <= 81` falhar em `app/core/tests/test_medida_turno_do_par.py:515`. A checagem de `CargaDaVida` na linha 161 do selo só vem depois. | Corrigir a derivação no Resolver e manter o selo C8c como está. |
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | A | O cenário entra em `app/ponto/tests/test_os6_turno_aberto_saida.py:92`. O import novo em `app/ponto/nucleo.py:45` aborta a recomputação com o dublê da linha 462. A asserção da linha 512 recebe `[]` em vez de `[(cel.pk, dia)]`. | Completar o dublê da OS6 com o comportamento de `app/ponto/janelas.py:25–29` fora do Resolver. |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:98`. O import de `app/ponto/nucleo.py:45` falha no dublê e a lista de eventos fica vazia na linha 512, antes da falha simulada de C7 na linha 544. | Completar o dublê da linha 462 e preservar a prova da segunda passada. |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:104`. O import de `app/ponto/nucleo.py:45` falha no dublê e o evento esperado na linha 512 falta antes do cenário de carimbo. | Completar o dublê da linha 462 e preservar as asserções do carimbo. |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:101`. O import de `app/ponto/nucleo.py:45` falha no dublê e `[]` quebra a asserção da linha 512 antes do cenário de C6. | Completar o dublê da linha 462 e preservar a prova da repetição. |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:107`. O import de `app/ponto/nucleo.py:45` falha no dublê e falta o evento na linha 512. O ramo de setembro começa na linha 523. | Completar o dublê da linha 462 e preservar a simulação da competência entregue. |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:113`. O import de `app/ponto/nucleo.py:45` falha no dublê e o evento esperado na linha 512 já falta antes da fábrica. | Completar o dublê da linha 462 e preservar as asserções de evento pendente, carimbo e fecho. |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:110`. O import de `app/ponto/nucleo.py:45` falha no dublê e `[]` quebra a asserção da linha 512 antes do cenário de retenção. | Completar o dublê da linha 462 e preservar a falha simulada de inserção K6. |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:95`. O import de `app/ponto/nucleo.py:45` falha no dublê e a asserção do primeiro evento na linha 512 já recebe `[]`. | Completar o dublê da linha 462 e preservar o cenário do evento posterior. |

Os oito `test_RED_*` são da **FIM-DE-SEMANA-JA-OS-6-DO-RETRATO**. O pouso `dc4b9867d` trouxe a r9 (`798966abd`) para a ancestralidade de `57796e460`, a base pós-C7 escolhida para o Resolver. A r9 já trazia a cura anterior no dublê de `Decisoes`. O nome `RED` identifica os casos de regressão. Executei os oito em memória e obtive **8 passaram na base, 8 falharam na c1 e 8 passaram na c1 com o dublê completado**. `app/docs/BACKLOG.md:2107`, `app/docs/BACKLOG.md:2125`, `app/ponto/tests/test_os6_turno_aberto_saida.py:168`, `app/ponto/tests/test_os6_turno_aberto_saida.py:512`.

No cenário OS6, a c1 também introduziu o mesmo import em `app/ponto/services/cartorio.py:2083`. As duas fronteiras toleram a exceção durante a batida. Por isso o traceback do anexo chega à asserção com o evento ausente. `app/ponto/signals.py:19–31`, `app/ponto/signals.py:85–93`, `app/ponto/nucleo.py:72–74`.

A comparação em memória dos seis testes da catraca deu **6 passaram na base e 6 falharam na c1**. A triagem foi feita em leitura, sem sonda em banco. Resultado da suíte inteira na base e na `main` **[nao verificado]**. `app/core/tests/test_medida_turno_do_par.py:512–518`, `app/core/tests/test_medida_turno_do_par.py:550–587`, `app/core/tests/test_medida_turno_do_par.py:718–724`, `app/core/tests/test_medida_turno_do_par.py:857–863`.

## 03/12 11:21 · sessao 8645b7dda563 · ESCOPO-POR-BASE · leitura · origem=Code

**RESUMO —** Hoje, `supervisao` vê os postos ativos das empresas dos seus setores. O acesso geral é compartilhado por vários perfis, incluindo `gestor_regional`. `Posto.praca` já aponta para um cadastro de praças. [app/colaboradores/mixins.py:210](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:210) [app/colaboradores/models.py:230](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:230)

### 1. Perfis e papéis

| Onde | Regra atual |
|---|---|
| `Colaborador.perfil` | Campo ligado ao `auth.User`. Choices: `colaborador` (padrão), `supervisor_posto`, `dp_rh`, `gestor_regional`, `admin_ti`. [app/colaboradores/models.py:284](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:284) [app/colaboradores/models.py:351](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:351) |
| `Setor.competencia` + Django `Group` | Cada setor pertence a uma empresa. Choices: `supervisao`, `dp`, `rh`, `financeiro`, `ti`, `juridico`, `seguranca`, `comercial`, `hasner`. `supervisao` é a competência usada no recorte por empresa. `supervisor_posto` é o perfil legado com recorte por posto. São aliases nas checagens de perfil. [app/colaboradores/models.py:595](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:595) [app/colaboradores/mixins.py:33](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:33) [app/colaboradores/mixins.py:78](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:78) [app/colaboradores/mixins.py:213](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:213) |
| `get_perfil(user)` | Ordem: `is_superuser` → `admin_ti`; competência de maior prioridade entre setores ativos dos grupos; `Colaborador.perfil`; fallback `is_staff` → `dp_rh`; padrão `colaborador`. [app/colaboradores/mixins.py:110](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:110) [app/colaboradores/mixins.py:154](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:154) |
| Opções na criação de usuários | **Supervisão** atribui `gestor` e os grupos de setores de supervisão existentes. **DP** atribui `dp_rh` e os grupos de DP existentes. **Chefe** combina os dois conjuntos, com `is_superuser=False`. **[nome]** usa o grupo `admin_ti` e ativa `is_superuser`. A criação grava grupos e flags. Com setor DP ativo, **Chefe** resolve para `dp`, que tem prioridade sobre `supervisao`. [app/core/views_usuarios.py:35](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:35) [app/core/views_usuarios.py:295](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:295) [app/colaboradores/mixins.py:59](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:59) |
| Gerência e leitores | O juiz atual tem um ramo geral compartilhado, sem perfil exclusivo `gerencia`. `get_postos_visiveis` e `get_colaboradores_visiveis` leem o perfil efetivo. O dashboard usa `tem_acao('ver_dashboard_gestao')` para a entrada e encaminha `supervisor_posto` ao painel próprio. Chamados também usa `is_staff` ou os grupos legados `dp_rh`, `gestor`, `admin_ti` para acesso ao painel de gestão. [app/colaboradores/mixins.py:209](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:209) [app/colaboradores/mixins.py:247](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:247) [app/core/views.py:159](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:159) [app/core/views.py:229](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:229) [app/chamados/views.py:24](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/chamados/views.py:24) [app/chamados/views.py:731](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/chamados/views.py:731) |

### 2. `get_postos_visiveis`

| Ramo ou chamada | Comportamento |
|---|---|
| Assinatura | `get_postos_visiveis(user)` retorna um `QuerySet` de `Posto`. [app/colaboradores/mixins.py:200](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:200) |
| Geral | Todos os postos ativos, sem filtro de empresa, para `admin_ti`, `dp_rh`, `dp`, `rh`, `financeiro`, `juridico`, `seguranca`, `comercial`, `ti`, `gestor_regional`. Superusuário entra via `admin_ti`. [app/colaboradores/mixins.py:163](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:163) [app/colaboradores/mixins.py:210](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:210) |
| Supervisão | `supervisao` recebe postos ativos das empresas dos setores ativos de supervisão dos seus grupos. `supervisor_posto` recebe postos ativos vinculados por `PostoSupervisor.ativo=True`. [app/colaboradores/mixins.py:213](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:213) |
| Demais perfis | Próprio posto, inclusive se inativo. Sem posto, queryset vazio. [app/colaboradores/mixins.py:229](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:229) |
| Duas chamadas diretas localizadas | `core.views.dashboard_supervisor`, rota `/supervisor/`, usa os postos para buscar colaboradores ativos. `get_colaboradores_visiveis` chama o juiz para `gestor_regional` e `supervisor_posto`. O ramo `supervisao` desse segundo helper aplica seu próprio filtro por empresa. [app/core/urls.py:28](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:28) [app/core/views.py:354](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:354) [app/colaboradores/mixins.py:251](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:251) |

### 3. Praça, Base e Regional

| Item | Evidência |
|---|---|
| `Posto.praca` | FK obrigatória para `Praca`, com `on_delete=PROTECT`. `Praca` tem `nome`, `cidade`, `estado` e `ativa`. [app/colaboradores/models.py:177](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:177) [app/colaboradores/models.py:230](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:230) |
| Base e Regional | Cadastro próprio de `Base` ou `Regional` [nao verificado]. Os cadastros próximos encontrados são `Praca` e `Setor`. `Setor` tem nome e empresa. `gestor_regional` é uma choice de perfil. [app/colaboradores/models.py:177](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:177) [app/colaboradores/models.py:284](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:284) [app/colaboradores/models.py:604](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:604) |
| `A definir` | O relato histórico identifica o rótulo como praça sem nome no cadastro. A tabela de postos renderiza `p.praca`, cujo texto vem de `Praca.nome` e `estado`. Origem do registro operacional [nao verificado]. [app/docs/RELATO-ARQUIVO.md:11867](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/docs/RELATO-ARQUIVO.md:11867) [app/templates/colaboradores/partials/_postos_tabela.html:20](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/colaboradores/partials/_postos_tabela.html:20) [app/colaboradores/models.py:193](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:193) |
| `T` | O teste `ToleranciaExcedente` cria explicitamente uma praça `T`. Origem do `T` operacional [nao verificado]. [app/ponto/tests/test_tolerancia_excedente.py:16](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/ponto/tests/test_tolerancia_excedente.py:16) |

### 4. Telas de cadastro

| Referência | Onde fica |
|---|---|
| Posto e praça | Rotas de lista, criação e edição em `colaboradores/urls.py`. Views `form_posto` e `form_praca`, com templates `posto_form.html` e `praca_form.html`. [app/colaboradores/urls.py:32](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/urls.py:32) [app/colaboradores/views.py:583](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:583) [app/colaboradores/views.py:739](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:739) |
| Entidade com nome e várias praças | Cadastro de **Sindicato**. O formulário tem campo de nome e checkboxes de praças. `form_sindicato` lê `request.POST.getlist('pracas')`. [app/core/urls.py:46](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:46) [app/templates/core/config/sindicato_form.html:9](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/sindicato_form.html:9) [app/templates/core/config/sindicato_form.html:41](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/sindicato_form.html:41) [app/core/views_config.py:273](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_config.py:273) |
| Vínculo usuário → entidade | **Usuários e Permissões**, em `/configuracoes/usuarios-ad/`. A ficha do usuário tem controles de vincular e desvincular setor, tratados por `vincular_setor_usuario`. [app/core/urls.py:65](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:65) [app/templates/core/config/_ficha_usuario.html:38](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/_ficha_usuario.html:38) [app/core/views_usuarios.py:191](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:191) |
| Supervisor | A Gestão de Usuários dos colaboradores edita `supervisor_posto` pelo seletor de perfil. Tela dedicada ao vínculo `PostoSupervisor` [nao verificado]. [app/colaboradores/urls.py:56](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/urls.py:56) [app/colaboradores/views.py:1512](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:1512) [app/templates/colaboradores/gestao_usuarios.html:33](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/colaboradores/gestao_usuarios.html:33) |

Leitura estática do snapshot, sem escrita ou consulta ao banco. Hash Git [nao verificado].

## 03/12 11:20 · sessao 0ce2a38adb2a · INVENTARIO-PELA-REGRA · sonda · origem=Code

A última linha do anexo termina com `... "fonte_intervalo_juiz": "duracao declarada"}---- FIM DO DADO ----` (`S2`, `colab_id=195`). O marcador esperado `FIM S2=.. S3=.. S4=..` está ausente. Conclusão da sonda [nao verificado].

## 03/12 11:18 · sessao af10eff5489b · ESCOPO-POR-PRACA · leitura · origem=Code

**RESUMO — (a) 33 leitores para usuário e (b) 17 usos internos sem `get_postos_visiveis`, conforme as tabelas.**

`app/core/views.py:652` conta todos os postos ativos, sem recorte por empresa. `app/core/views.py:846` lista os ativos e aplica empresa somente quando selecionada. A grade do painel operacional e seus lotes têm uma terceira consulta, compartilhada, com filtro opcional de empresa. O `dashboard_supervisor` usa `get_postos_visiveis(request.user)`. `app/core/views.py:611–617`, `app/core/views.py:635–656`, `app/core/views.py:846–848`, `app/core/services/painel_op.py:274–277`, `app/core/views.py:354–356`

**Censo.** O diretório foi lido com `--no-index`. SHA pelo Git e permissões efetivas no banco [nao verificado]. A busca ampla retornou **3.567 linhas brutas**, das quais **630** após retirar testes e migrações. A busca literal de `Posto.objects` retornou **55 linhas** com o mesmo filtro. Os totais do resumo contam cada lista ou bloco de KPI uma vez por categoria. Página, fragmentos e lotes que compartilham a montagem ficam na mesma linha. `app/core/views.py:605–621`, `app/core/views.py:632–656`

```bash
git grep -n -w --no-index -e Posto -e PostoSupervisor -e get_postos_visiveis \
  -e posto_set -e postos -e 'posto__[[:alnum:]_]*' \
  -e 'colaborador__posto[[:alnum:]_]*' \
  -- '*.py' '*.html' '*.js' '*.sql' '*.sh' | wc -l

git grep -n -w --no-index -e Posto -e PostoSupervisor -e get_postos_visiveis \
  -e posto_set -e postos -e 'posto__[[:alnum:]_]*' \
  -e 'colaborador__posto[[:alnum:]_]*' \
  -- '*.py' '*.html' '*.js' '*.sql' '*.sh' \
  ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l

git grep -n -w --no-index -F 'Posto.objects' \
  -- '*.py' ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l
```

### (a) Tela, KPI, export ou API que abastece usuário

Nas linhas com ação RBAC, vale a permissão efetiva da conta ou o passe de superusuário. Os perfis entre parênteses são os padrões de semeadura. **Copiloto** indica login e qualquer ação da união do mapa, com acesso de serviço por token. O pedido ao serviço leva cliente, pergunta e histórico. `app/colaboradores/mixins.py:322–331`, `app/colaboradores/mixins.py:354–386`, `app/core/ia_acoes.py:22–69`, `app/core/views_ia.py:857–866`, `app/core/views_ia.py:907–910`, `app/api/views_mensageria.py:33–38`

| Arquivo:linha | Função/view | O que chega ao usuário | Juiz? | Acesso |
|---|---|---|---|---|
| `app/core/views.py:652` | `painel_operacional` | Total global de ativos usado no KPI de cobertura, sem escala e percentual. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:624–627` |
| `app/core/views.py:846` | `painel_tv` | Lista de postos ativos e cobertura por posto, com empresa opcional. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:752–755` |
| `app/core/services/painel_op.py:274` | `montar_painel_operacional` | Cartões por posto, com cobertura, pessoas em turno, geofence e chamados. Abastece página e lotes. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:592–617`, `app/core/views.py:624–640` |
| `app/core/busca.py:173` | `_posto` → `buscar` | Autocomplete de posto para âncora de pauta. A mesma busca resolve candidatos no Copiloto. | Não | Login + GET + `is_staff` na busca web. Copiloto na busca de semana. `app/core/views.py:87–103`, `app/templates/core/_copiloto.html:507–520`, `app/api/views_mensageria.py:2084`, `app/api/views_mensageria.py:2110–2117` |
| `app/core/views_config.py:530` | `saude_sistema` | Total de postos ativos. | Não | Login + `ver_saude_sistema` (`ti`). `app/core/views_config.py:512–515` |
| `app/colaboradores/views.py:275` | `painel_vinculo` | Seletor de postos ativos no painel lateral de vínculo. `app/templates/colaboradores/partials/painel_vinculo.html:120` | Não | `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:268–271` |
| `app/colaboradores/views.py:709` | `lista_postos` | Cadastro filtrável por empresa, praça e status, com total de pessoas ativas por posto. `app/colaboradores/views.py:710–735`, `app/templates/colaboradores/partials/_postos_tabela.html:29` | Não | Login + `ver_postos` (`supervisao`, `ti`). `app/colaboradores/views.py:705–708` |
| `app/colaboradores/views.py:626` | `painel_posto` | Lista e total de pessoas ativas no posto aberto. Inclusão e remoção reapresentam o painel. `app/templates/colaboradores/partials/painel_posto.html:45–47`, `app/colaboradores/views.py:679`, `app/colaboradores/views.py:702` | Não | Login + `ver_postos` e `ver_cadastro` (`supervisao`, `ti`). `app/colaboradores/views.py:619–627` |
| `app/colaboradores/views.py:1147` | `admitir_colaborador` | Seletor de postos ativos na admissão. `app/templates/colaboradores/admitir.html:80` | Não | `editar_cadastro` (`dp`, `ti`). `app/colaboradores/views.py:1143–1145` |
| `app/colaboradores/views.py:1290` | `editar_colaborador` | Seletor de postos ativos na edição. `app/templates/colaboradores/editar.html:219` | Não | Login + `editar_cadastro` (`dp`, `ti`). `app/colaboradores/views.py:1284–1287` |
| `app/colaboradores/views.py:1816` | `lista_beneficios` | Sugestões de nomes distintos de postos ligados a colaboradores ativos. `app/colaboradores/views.py:1817–1819`, `app/templates/colaboradores/beneficios_lista.html:57` | Não | Login + `ver_beneficios` (`dp`, `ti`). `app/colaboradores/views.py:1727–1730` |
| `app/templates/colaboradores/empresas.html:40` | `lista_empresas` | `e.postos.count`, total de postos por empresa. | Não | Login + `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:501–506` |
| `app/templates/colaboradores/pracas.html:31` | `lista_pracas` | `p.postos.count`, total de postos por praça. | Não | Login + `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:574–579` |
| `app/ponto/worklist.py:49`, `app/ponto/worklist.py:77` | `painel_inconsistencias_posto` | Inconsistências agrupadas por posto e total de postos com lacunas. `app/colaboradores/views.py:3098–3106` | Não | Login + `ver_inconsistencias` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:3090–3097` |
| `app/colaboradores/admin.py:32` | `PostoAdmin` | Lista do Django admin por nome, empresa, praça e status. | Não | Staff ativo com permissão Django de visualização do modelo, via admin. `app/config/urls.py:24`, `app/core/admin.py:53–75` |
| `app/colaboradores/admin.py:92` | `DeviceColaboradorAdmin` | Autocomplete de posto no cadastro de aparelho, com pesquisa por nome do `PostoAdmin`. `app/colaboradores/admin.py:32–36` | Não | Staff ativo com permissão Django de visualização de `Posto` no autocomplete. `app/config/urls.py:24`, `app/colaboradores/admin.py:74–93` |
| `app/comunicados/views.py:123` | `console` | Seletor de posto para definir destinatários de comunicado. `app/templates/comunicados/console.html:67` | Não | Login + `gerir_comunicados` (`supervisao`, `dp`, `ti`). `app/comunicados/views.py:91–100` |
| `app/escala/views_plano_folgas.py:45` | `plano_folgas` | Seletor de postos com escala ativa de colaboradores da empresa selecionada. | Não | Login + `user_passes_test` com `ver_escalas` (`supervisao`, `dp`, `ti`). `app/escala/views_plano_folgas.py:18–30` |
| `app/ferias/views.py:52` | `lista_ferias` | Sugestões de posto no filtro de férias. `app/templates/ferias/lista.html:33–35` | Não | Login + `ver_ferias` (`supervisao`, `dp`, `ti`). `app/ferias/views.py:22–25` |
| `app/inteligencia/views.py:67` | `index` | KPIs de total de postos, sem GPS e sem colaborador. `app/inteligencia/views.py:107–109` | Não | Login + `ver_dashboard_gestao` (`supervisao`, `dp`, `ti`). `app/inteligencia/views.py:24–28`, `app/inteligencia/views.py:53–55` |
| `app/inteligencia/views.py:213` | `api_kpi` | Listas dos três modais de postos em Inteligência. `app/inteligencia/views.py:300–316` | Não | Login + `ver_dashboard_gestao` (`supervisao`, `dp`, `ti`). `app/inteligencia/views.py:24–28`, `app/inteligencia/views.py:200–202` |
| `app/relatorios/views.py:909` | `filtro_search_ajax` | Autocomplete de postos no caderno de espelhos, com quantidade de pessoas por opção. `app/relatorios/views.py:873–879`, `app/relatorios/views.py:909–914` | Não | `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:885–886` |
| `app/relatorios/views.py:1567` | `relatorio_builder` | Seletor de postos das empresas retornadas por `empresas_visiveis()`. `app/templates/relatorios/builder.html:24–25` | Não | Login + `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:19–22`, `app/relatorios/views.py:1494–1497` |
| `app/relatorios/views.py:1504`, `app/relatorios/views.py:1427` | `_grupos_por_posto` → `relatorio_builder` | CSV e PDF opcionais agrupados pela lotação cadastral, com total por grupo no PDF. `app/relatorios/views.py:1484–1488`, `app/relatorios/views.py:1547–1562` | Não | Login + `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:19–22`, `app/relatorios/views.py:1494–1497` |
| `app/relatorios/views.py:1650` | `_pilulas` → `ranking_furos` | Filtro de posto com percentual de furos e quantidade de colaboradores. `app/relatorios/views.py:1643–1659`, `app/relatorios/views.py:1711` | Não | `is_staff`. `app/relatorios/views.py:1662–1667` |
| `app/folha/views_retrato.py:301` | `retrato_folha` | Seletor dos postos do universo do retrato, via cadastro ou escala. `app/folha/views_retrato.py:104–121` | Não | Login + `ver_folha` (`dp`, `ti`). `app/folha/views_retrato.py:251–258` |
| `app/holerite/views.py:463` | `drawer_celula` | Seletor dos postos da célula de empresa e competência, via escala ou cadastro. `app/holerite/views.py:306–312`, `app/holerite/views.py:445–453` | Não | Login + `ver_folha` (`dp`, `ti`). `app/holerite/views.py:414–423` |
| `app/chamados/services/disputa_emissao.py:343` | `gerar_perguntas_disputa` | Opções gravadas de postos ativos da empresa para o seletor da pergunta no fio e no app. `app/chamados/services/disputa_emissao.py:448–458`, `app/templates/chamados/partials/_card_atendimento.html:153–160` | Não | Colaborador autenticado, no próprio atendimento ou na API `IsAuthenticated`. `app/chamados/views.py:566–577`, `app/api/views.py:2536–2554` |
| `app/api/views_mensageria.py:611` | `api_mensageria_saude` | Ranking de postos com pior preenchimento e contagem de postos sem medida. `app/api/views_mensageria.py:608–626`, `mensageria/nucleo/ferramentas.py:380` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:581–594` |
| `app/api/views_mensageria.py:1302` | `_postos_sem_coordenada` | Lista e total de postos ativos sem coordenadas nas pendências de cadastro. `app/api/views_mensageria.py:1271`, `mensageria/nucleo/ferramentas.py:1373` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:1207–1215` |
| `app/escala/services/semana_do_posto.py:229` | `contador_por_posto` | Ranking semanal de postos com dias sem explicação e pares prováveis. `app/api/views_mensageria.py:2091–2102` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2067–2085`, `mensageria/nucleo/ferramentas.py:422` |
| `app/api/views_mensageria.py:2118` | `api_mensageria_semana_do_posto`, com termo | Totais de pessoas, dias sem explicação e batidas sem previsão para o posto selecionado. `app/api/views_mensageria.py:2122–2136` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2067–2085` |
| `app/colaboradores/services/geofence_raios.py:41` | `raios_fora_do_padrao` → revisão semanal | Totais e amostras de postos com problemas de cerca ou raio. `app/colaboradores/services/geofence_raios.py:78–102`, `app/escala/services/fase_12x36.py:274`, `app/api/views_mensageria.py:2227–2232` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2204–2216`, `mensageria/nucleo/ferramentas.py:411` |

Duas listas ficam no contexto de renderização, fora do total de saídas visíveis. `vincular_colaboradores` carrega `postos`, mas a tabela usa o posto de cada colaborador. `gestao_he` carrega as opções de posto, mas o formulário atual exibe empresa, competência e busca. `app/colaboradores/views.py:56`, `app/colaboradores/views.py:126–135`, `app/templates/colaboradores/partials/vinculo_row.html:16–21`, `app/ponto/views.py:981–989`, `app/templates/ponto/gestao_he.html:26–35`

### (b) Cron, comando, motor ou serviço interno

| Arquivo:linha | Função/entrada | Uso | Juiz? |
|---|---|---|---|
| `app/api/views_mensageria.py:439` | `api_mensageria_sinais` | Lista postos sem coordenadas para o coletor de sinais, com total de ativos por posto. `mensageria/nucleo/management/commands/coletar_sinais.py:18` | Não |
| `app/colaboradores/management/commands/backfill_municipio_posto.py:53` | `_rodar` | Varre postos ativos e conta os que têm município. `app/colaboradores/management/commands/backfill_municipio_posto.py:70–73` | Não |
| `app/inteligencia/management/commands/gerar_alertas.py:145` | `handle` | Conta postos vazios para alerta do cron. `app/config/crons.py:746` | Não |
| `app/ponto/management/commands/checklist_golive.py:77` | `handle` | Conta postos ativos, sem GPS e com nome provisório. `app/ponto/management/commands/checklist_golive.py:77–79` | Não |
| `app/ponto/management/commands/detectar_vinculo_divergente.py:36` | `handle` | Conta postos ativos sem latitude. | Não |
| `app/ponto/management/commands/reconciliar_alertas_geofence.py:32` | `handle` | Mapa de coordenadas e raios de postos para reconciliar alertas. | Não |
| `app/ponto/management/commands/zerar_dados_operacionais.py:64` | `handle` | Total de postos no inventário do comando. | Não |
| `app/ponto/services/vinculo_na_lista.py:48` | `achar` | Lista de postos geolocalizados para detectar vínculo divergente. `app/ponto/management/commands/detectar_vinculo_divergente.py:34–35` | Não |
| `app/ponto/services/pautas_do_esmeril.py:31`, `app/ponto/services/pautas_do_esmeril.py:74` | `alvo_da_lavra` → `sincronizar` | Agrupa por posto e ação e carrega os postos das pautas automáticas. | Não |
| `app/colaboradores/services/feriado_do_posto.py:95` | `presenca_em_feriado` | Percentuais por posto para o comando de sugestões de feriado. `app/colaboradores/services/feriado_do_posto.py:114–145`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:50–64` | Não |
| `app/colaboradores/management/commands/marcar_feriado_do_posto.py:112` | `_marcar` | Contagens de chamados, vínculos e células afetadas no posto escolhido. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:79–101`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:129–141` | Não |
| `app/escala/services/furos_diarios.py:118`, `app/escala/services/furos_diarios.py:159` | `ranking` | Agregado de furos no eixo posto. Chamador de produção [nao verificado]. | Não |
| `app/escala/services/meio_periodo.py:152`, `app/escala/services/meio_periodo.py:187` | `observado_meio_periodo` | Lista e total de postos com sinal de meio período, via API com token. Chamador humano [nao verificado]. `app/api/views_mensageria.py:1374–1399`, `eval/oraculo.py:77` | Não |
| `app/inteligencia/calculadores.py:38`, `app/inteligencia/calculadores.py:77` | `preenchimento_espelho` | Métrica por posto para o snapshot do cron. `app/inteligencia/calculadores.py:99–105`, `app/config/crons.py:400` | Não |
| `app/escala/services/cadastro_realidade.py:850`, `app/escala/services/cadastro_realidade.py:1170` | `lista` | Agrupamento `dados['postos']` consumido pela vigia e pelos comandos. A tela e o PDF usam posto como coluna da lista de pessoas. `app/chamados/services/vigia_fio.py:198`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:30`, `app/escala/services/cadastro_realidade.py:943–945` | Não |
| `app/ponto/management/commands/worklist_dp.py:20` | `handle` | Saída de console com lacunas por posto, pelo agrupador do painel. `app/ponto/management/commands/worklist_dp.py:22–30`, `app/ponto/worklist.py:77` | Não |
| `app/ponto/management/commands/vigiar_familia_escala.py:33` | `handle` | Reusa o diagnóstico de raio e cerca na vigia semanal. `app/escala/services/fase_12x36.py:274`, `app/colaboradores/services/geofence_raios.py:41` | Não |

### Juiz, vínculo de supervisão e praça

| Item | O que existe |
|---|---|
| Assinatura e resolução de perfil | `get_postos_visiveis(user)` retorna queryset de `Posto`. `get_perfil(user)` resolve, em ordem, superusuário como `admin_ti`, competência prioritária de Setor ativo via grupo, perfil cadastral, staff como `dp_rh` e padrão `colaborador`. `app/colaboradores/mixins.py:110–123`, `app/colaboradores/mixins.py:154–179`, `app/colaboradores/mixins.py:200–212` |
| Ramos do juiz | `admin_ti`, `dp_rh`, `dp`, `rh`, `financeiro`, `juridico`, `seguranca`, `comercial`, `ti` e `gestor_regional` veem todos os postos ativos. `supervisao` vê os ativos das empresas de seus Setores ativos de supervisão. `supervisor_posto` vê postos ativos com vínculo ativo em `PostoSupervisor`, com retorno vazio em caso de exceção. O ramo restante devolve o posto cadastral mesmo se inativo, ou vazio. `app/colaboradores/mixins.py:209–235` |
| Quem usa o juiz | `dashboard_supervisor` **sim**, diretamente. `get_colaboradores_visiveis` **sim**, nos ramos `gestor_regional` e `supervisor_posto`. `app/core/views.py:354–356`, `app/colaboradores/mixins.py:258–260` |
| `PostoSupervisor` e leitores | Modelo com FK para colaborador de perfil `supervisor_posto`, FK para `Posto`, flag `ativo` e par supervisor/posto único. As leituras ORM localizadas são o juiz e `furos_diarios.ranking` no eixo `supervisor`. Chamador de produção desse eixo [nao verificado]. `app/colaboradores/models.py:646–664`, `app/colaboradores/mixins.py:223–225`, `app/escala/services/furos_diarios.py:140–152` |
| Praça e cidade no posto | `Posto.praca` é FK obrigatória, `Posto.municipio` é FK opcional e `Posto.cidade` é texto opcional. As relações reversas de empresa, praça e município se chamam `postos`. `app/colaboradores/models.py:221`, `app/colaboradores/models.py:230–231`, `app/colaboradores/models.py:237` |
| Cadastro de praça | Existe. `Praca` tem nome, cidade e UF. Há lista com `ver_cadastro`, criação e edição com `editar_cadastro`, além de registro no Django admin. `app/colaboradores/models.py:177–180`, `app/colaboradores/urls.py:32–34`, `app/colaboradores/views.py:574–611`, `app/colaboradores/admin.py:22–29` |

## 03/12 11:16 · sessao 972b8fe4d467 · - · - · origem=Ronald (tmux)

`get_postos_visiveis(user)` fica em `app/colaboradores/mixins.py:200`. `get_perfil` resolve superuser como `admin_ti`, depois competência de Setor, perfil cadastral e fallback de staff ou colaborador (`app/colaboradores/mixins.py:154–179`). O juiz retorna todos os ativos para os perfis globais (`:209–212`), ativos das empresas dos Setores ativos da supervisão (`:213–220`), ativos dos vínculos ativos de `supervisor_posto` (`:221–228`) ou apenas o posto cadastral, mesmo inativo, com fallback vazio (`:229–235`). Aplicação direta no dashboard em `app/core/views.py:354` e indireta em `app/colaboradores/mixins.py:259`.

`PostoSupervisor` fica em `app/colaboradores/models.py:646–664`, com par único supervisor/posto e flag `ativo`. Os leitores ORM localizados são `app/colaboradores/mixins.py:223` e `app/escala/services/furos_diarios.py:143`, este último no ranking por supervisor. `app/core/portas.py:83` registra a entidade no inventário.

`Posto` tem FK obrigatória `praca` em `app/colaboradores/models.py:230`, FK opcional `municipio` em `:231` e texto opcional `cidade` em `:237`. `Praca` tem nome, cidade e UF em `:177–180`. O cadastro existe nas rotas `app/colaboradores/urls.py:32–34`, com leitura controlada por `ver_cadastro` e criação/edição por `editar_cadastro` em `app/colaboradores/views.py:574–611`, e no admin em `app/colaboradores/admin.py:22–29`.

As listas e contadores indiretos localizados, sem juiz, incluem Empresas e Praças (`app/templates/colaboradores/empresas.html:40`, `app/templates/colaboradores/pracas.html:31`), benefícios (`app/colaboradores/views.py:1816`), inconsistências por posto (`app/colaboradores/views.py:3099`, `app/ponto/worklist.py:49`), painel lateral de um posto (`app/colaboradores/views.py:626`, `app/templates/colaboradores/partials/painel_posto.html:46`), retrato da folha (`app/folha/views_retrato.py:301`), entrega de holerites (`app/holerite/views.py:463`), gestão HE (`app/ponto/services/gestao_he.py:293`, `app/ponto/views.py:986`), builder PDF/CSV agrupado (`app/relatorios/views.py:1427`, `:1486`, `:1551`, `:1562`) e autocomplete Django de aparelho (`app/colaboradores/admin.py:92`).

A mensageria entrega ao copiloto a saúde por posto (`app/api/views_mensageria.py:611`, `mensageria/nucleo/ferramentas.py:380`), pendências sem GPS (`app/api/views_mensageria.py:1302`, `mensageria/nucleo/ferramentas.py:1373`), semana por posto (`app/escala/services/semana_do_posto.py:229`, `mensageria/nucleo/ferramentas.py:422`) e revisão de geofence (`app/colaboradores/services/geofence_raios.py:41`, `app/api/views_mensageria.py:2231`, `mensageria/nucleo/ferramentas.py:411`). O login e a permissão de copiloto são conferidos em `app/core/views_ia.py:857–866` e `app/core/ia_acoes.py:63–69`.

Entre os internos, `preenchimento_espelho` gera snapshot por posto (`app/inteligencia/calculadores.py:38`, `:77`, `:100`, `app/config/crons.py:400`). A sugestão de feriado por posto é lida no comando (`app/colaboradores/services/feriado_do_posto.py:95`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:50`). A API de sinais abastece o coletor (`app/api/views_mensageria.py:439`, `mensageria/nucleo/management/commands/coletar_sinais.py:3`). O comando de worklist reaproveita o agrupador do painel (`app/ponto/management/commands/worklist_dp.py:12`), e a vigia de escala reaproveita o diagnóstico de geofence da revisão (`app/ponto/management/commands/vigiar_familia_escala.py:33`). O meio período agrupa por posto em `app/escala/services/meio_periodo.py:152`, `:188`, com API de serviço em `app/api/views_mensageria.py:1374`, e chamador humano [nao verificado].

`git grep --no-index -n -w -e Posto -e posto_set -e get_postos_visiveis -e PostoSupervisor -- '*.py' '*.html' ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l` retornou 319 linhas de busca, entre elas 55 com `Posto.objects` [nao verificado no histórico Git].

## 03/12 11:15 · sessao fe1c41890211 · - · - · origem=Ronald (tmux)

Fora de `app/core`, identifiquei 28 sítios com saída para usuário e 12 usos internos sob a regra de uma linha por função que monta a lista ou KPI. Esse recorte inclui o Copiloto, o admin Django e seletores derivados de relações. O censo literal retornou 55 linhas com `Posto.objects` e o ampliado retornou 630 linhas candidatas, conforme os comandos enviados.

- Os contadores reversos de postos aparecem em `app/templates/colaboradores/empresas.html:40` e `app/templates/colaboradores/pracas.html:31`.
- O seletor de postos de Vínculos está no painel lateral, em `app/colaboradores/views.py:275` e `app/templates/colaboradores/partials/painel_vinculo.html:120`. A consulta de `app/colaboradores/views.py:56` só entrega o queryset ao contexto da tela principal, cujas linhas exibem o posto atual do colaborador. `app/colaboradores/views.py:121`, `app/templates/colaboradores/partials/vinculos_tabela.html:1`, `app/templates/colaboradores/partials/vinculo_row.html:16`.
- O seletor de disputa usa postos ativos da empresa do colaborador e fica gravado nas opções da pergunta, servidas no fio e na API do colaborador. `app/chamados/services/disputa_emissao.py:343`, `app/chamados/services/disputa_emissao.py:448`, `app/templates/chamados/partials/_card_atendimento.html:153`, `app/api/views.py:2538`, `app/api/views.py:2578`.
- `PostoSupervisor` tem dois leitores ORM de produção encontrados, em `app/colaboradores/mixins.py:223` e `app/escala/services/furos_diarios.py:143`. O cadastro de praça tem modelo, rotas operacionais de lista/criação/edição e registro no Django admin. `app/colaboradores/models.py:177`, `app/colaboradores/urls.py:32`, `app/colaboradores/admin.py:22`.

## 03/12 11:14 · sessao 63a283568438 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO — Sonda para `bin/sonda_leitura.sh`, com janela fixa de 21/10 a 20/11/2026. Ela lê o mensal da 0243, as células e a lavratura diária para a 0200 e as datas aprovadas da 8792. Contagens de produção e interseção com o CSV do DP [nao verificado]. [bin/sonda_leitura.sh:235–241; app/folha/export.py:388–397,437–462,844–848]

| Saída | Fonte na cópia |
|---|---|
| **S2 · total e unidade da 0243** | O export lê `FechamentoMensal.horas_intra_indenizada`. O mensal soma os períodos normais e de folga trabalhada. A sonda exige o mapeamento ativo para `0243` e inclui todos os fechamentos gravados com valor emitível pelo leitor do evento. [app/folha/export.py:434–462,836–843,1102–1109; app/ponto/services/fechamento.py:1125; app/ponto/motor_calculo_v2.py:363–370] |
| **S2 · dia, pausa, mínimo, cadastro e O49** | A indenização vem de `DiaPago`. Pausa e mínimos vêm da leitura em memória do espelho, pelos segmentos efetivos do motor e pelo juiz de turnos no partido. `intervalo_modo` é o campo que o cadastro usa para declarar pausa por duração. `pre_assinalada_no_juiz` indica que o juiz respondeu com a pausa cadastrada. A flag `intervalo_indenizavel` é lida separadamente para cruzar com a indenização gravada. Os quadrantes incluem todos os dias lavrados dos colabs de S2, inclusive os dias com zero. O vínculo ausente entra com `null`. [app/ponto/services/dia_pago.py:197–210,238–240,583–596,934–959; app/ponto/services/espelho.py:1205–1212,1239–1240; app/ponto/motor_calculo_v2.py:899–909,2005–2042,2092–2112,2964–2984,3165–3208,3433–3452; app/ponto/turnos.py:502–546; app/escala/models.py:103–110,243–250; app/ponto/juiz_batida.py:294–340; app/docs/BACKLOG.md:1488] |
| **S3 · célula, feriado e sindicato** | Trabalho e origem vêm da célula. Os marcos vêm do DNA, assim como o ciclo quando presente. O vínculo do dia resolve o ciclo quando o DNA não o traz. O feriado vem do calendário que alimenta o motor. A cláusula é consultada na data inicial da fatia da régua aplicada e o carimbo gravado sai junto. A cláusula histórica em si [nao verificado]. [app/escala/models.py:1682–1712; app/escala/alimentacao.py:228–286,334–358; app/ponto/management/commands/gerar_celulas.py:104–112; app/core/feriados.py:135–167; app/core/models.py:56–58; app/core/regua_cct.py:231–275,328–380,428–479; app/ponto/services/fechamento.py:332–339; app/ponto/models.py:376–383] |
| **S3 · horas e 22,0 h** | Os campos de hora vêm de `DiaPago`. HE100 de feriado já integra HE100. A sonda conta pares de células com 22,0 h trabalhadas, marca o subconjunto sem HE ou folga e também conta pares com 22,0 h de HE100 mais folga. HE100 zero nas células exige lavratura em todas as células selecionadas. O mensal tem contador próprio. [app/ponto/models.py:328–336; app/ponto/services/dia_pago.py:197–208,249–274,934–949; app/folha/export.py:437–460; app/ponto/services/fechamento.py:1073–1098] |
| **S4 · datas, tipo, situação e afastamento** | `datas_falta_janela` é o leitor da 8792 para a janela explícita. A sonda preserva ocorrências repetidas e conta também os dias distintos. Situação vem do cadastro e do leitor da tela na data de corte. Afastamento no período vem das ausências aprovadas do tipo que o juiz de afastamento reconhece. [app/folha/export.py:63–92,146–185,215–220,844–848; app/ponto/catalogo/ausencias.py:331–333; app/colaboradores/models.py:323–325; app/colaboradores/services/situacao_exibida.py:37–63; app/ponto/turnos.py:2785–2813; app/folha/export.py:54–60] |

Para a leitura em memória, a sonda passa **20/11/2026** onde o leitor legado de intervalo usaria a data corrente. Os valores de pausa, mínimo e régua dessa leitura descrevem os insumos disponíveis na execução. A coincidência com os insumos da lavratura original [nao verificado]. Conferi a sintaxe, as restrições estáticas e casos sintéticos de S2, S3 e S4 em memória. Execução pelo envelope contra o banco [nao verificado]. [app/ponto/juiz_batida.py:106–131,277–278,311–321; app/ponto/services/espelho.py:1014–1032,1205–1212; app/ponto/models.py:376–383]

```python
import json
from collections import Counter, defaultdict
from datetime import date
from itertools import combinations, product
from unittest.mock import patch

from colaboradores.models import Colaborador
from colaboradores.services.situacao_exibida import palavra
from core.regua_cct import fonte_da_regua, impressao_da_regua, regua_para
from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
from escala.models import CelulaDia, TipoEscala
from folha.export import (
    _feriado_no_mensal, _rubricas_map, ausencias_na_janela, datas_falta_janela,
    datas_no_periodo, eventos_do_fechamento_da_competencia, sai_pela_rescisao,
)
from ponto import juiz_batida
from ponto.catalogo.ausencias import descontam_vigentes
from ponto.models import Ausencia, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorTurnoPartido
from ponto.services.dia_pago import _dia_de, rubricas_do_dia, soma_da_competencia
from ponto.services.espelho import autoridade_do_periodo
from ponto.turnos import TIPOS_AFASTADO, intervalos_do_turno, turnos_do_colab

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
DATAS_S3 = tuple(date(ANO, MES, dia) for dia in (2, 15, 20))
CICLO = TipoEscala.CICLO_12x36
INTERVALO_CADASTRADO = juiz_batida.intervalo_cadastrado


def intervalo_com_data_fixa(tipo_escala, dia=None):
    # app/ponto/juiz_batida.py:126-131,277-278
    return INTERVALO_CADASTRADO(tipo_escala, dia=FIM if dia is None else dia)


def emitir(secao, **campos):
    print(json.dumps({"secao": secao, **campos}, ensure_ascii=False, default=str))


def mensais_s2(mensais):
    config = {}
    for cid, mensal in mensais.items():
        if not mensal.horas_intra_indenizada:
            continue
        empresa = mensal.colaborador.empresa
        if mensal.colaborador.empresa_id not in config:
            config[mensal.colaborador.empresa_id] = (
                _rubricas_map(empresa).get("intrajornada_diurna"),
                _feriado_no_mensal(MES, ANO, mensal.colaborador.empresa_id),
            )
        rubrica, feriado_no_mensal = config[mensal.colaborador.empresa_id]
        if rubrica and rubrica.codigo_fopag.zfill(4) == "0243":
            eventos = dict(eventos_do_fechamento_da_competencia(
                mensal, feriado_no_mensal=feriado_no_mensal,
            ))
            valor = eventos.get("intrajornada_diurna")
            if valor:
                yield cid, (valor, rubrica.tipo)


def ciclo_do_dia(celula, tipo_escala):
    congelado = (celula.dna or {}).get("tipo_ciclo") if celula else None
    return congelado if congelado is not None else (
        tipo_escala.tipo_ciclo if tipo_escala else None
    )


def medidas_intra(colab, autoridade, datas):
    resultado = autoridade.resultado
    por_dia = defaultdict(list)
    for periodo in (*resultado.periodos, *resultado.periodos_ft):
        dia = _dia_de(periodo, resultado.dia_da_jornada)
        if dia in datas and periodo.efetivo_saida is not None:
            contexto = (autoridade.contexto_por_periodo_ft.get(id(periodo))
                        or autoridade.contexto_por_dia.get(dia))
            if contexto is not None:
                por_dia[dia].append((periodo, contexto[0]))

    turnos_por_dia = defaultdict(list)
    if any(isinstance(m, MotorTurnoPartido) for pares in por_dia.values() for _, m in pares):
        for turno in turnos_do_colab(colab, INI, FIM):
            turnos_por_dia[turno.data_turno].append(turno)

    medidas = {}
    for dia, pares in por_dia.items():
        pares.sort(key=lambda item: item[0].entrada)
        partido = any(isinstance(m, MotorTurnoPartido) for _, m in pares)
        if partido:
            pausas = [par for t in turnos_por_dia[dia] for par in intervalos_do_turno(t)]
            pausa = pares[0][1]._intra_real(pausas) if turnos_por_dia[dia] else None
        else:
            pausa = sum(m._intra_real(p.intervalos_do_motor) for p, m in pares)

        normais = [(p, m) for p, m in pares if not p.folga_trabalhada]
        anteriores = {id(p): anterior for (anterior, _), (p, _) in zip(normais, normais[1:])}
        minimos = set()
        for p, motor in pares:
            if not p.minutos_intrajornada_indenizada:
                continue
            if isinstance(motor, MotorTurnoPartido):
                anterior = anteriores.get(id(p))
                if anterior is not None:
                    bruto = sum(q.minutos_trabalhados for q, m in normais if m is motor)
                    minimos.add(motor._intra_minima(anterior.saida, bruto))
            else:
                bruto = (p.efetivo_saida - p.efetivo_entrada).total_seconds() / 60
                minimos.add(motor._intra_minima(p.efetivo_entrada, bruto))
        medidas[dia] = (pausa, sorted(minimos) or None)
    return medidas


def sondar_s2(colab, valor_unidade, linhas, vinculos, celulas, autoridade, contagens):
    valor, unidade = valor_unidade
    faixa = {1.0: "1,0", 2.0: "2,0"}.get(valor, "outro")
    totais, combinacoes, quadrantes = contagens
    totais[faixa] += 1
    intra = {d: rubricas_do_dia(linha)["intra"] for d, linha in linhas.items()}
    medidas = medidas_intra(colab, autoridade, {d for d, h in intra.items() if h})
    soma = soma_da_competencia(colab, MES, ANO)
    dias = []
    for dia, horas in sorted(intra.items()):
        par = (colab.pk, dia)
        ec = vinculos[par]
        tipo = ec.tipo_escala if ec else None
        flag = tipo.intervalo_indenizavel if tipo else None
        quadrantes[bool(horas), flag] += 1
        linha = dict(data=dia, intra_indenizada_min=horas * 60, intervalo_indenizavel=flag)
        if horas:
            celula = celulas.get(par)
            intervalo = juiz_batida.periodos_do_dia(celula, tipo)["intervalo"] if celula and tipo else None
            pre = None if intervalo is None else (
                intervalo["minutos"] > 0
                and intervalo["fonte"] in ("janela declarada", "duracao declarada")
            )
            pausa, minimos = medidas.get(dia, (None, None))
            combinacoes[None if pausa is None else pausa == 0, flag, pre] += 1
            linha |= dict(
                tipo_ciclo=ciclo_do_dia(celula, tipo),
                intervalo_modo=tipo.intervalo_modo if tipo else None,
                pausa_reconhecida_min=pausa,
                minimos_exigidos_min=minimos,
                pre_assinalada_no_juiz=pre,
                fonte_intervalo_juiz=intervalo["fonte"] if intervalo else None,
            )
        dias.append(linha)
    emitir("S2", colab_id=colab.pk, total_h=valor, faixa_h=faixa, unidade_rubrica=unidade,
           soma_lavratura_comp_h=soma["horas_intra_indenizada"] if soma else None, dias=dias)


def clausula_aplicada(colab, dia, autoridade):
    contexto = autoridade.contexto_por_dia.get(dia)
    if contexto is None:
        return None, None
    motor, _ = contexto
    if motor.regua_excedente != "legais":
        return None, motor.feriado_em_dobra
    fonte, impressao = fonte_da_regua(motor), impressao_da_regua(motor)
    inicios = [
        ini for ini, fim, origem, carimbo in autoridade.regua_por_fatia
        if ini <= dia <= fim and origem == fonte and carimbo == impressao
    ]
    if not inicios:
        return None, motor.feriado_em_dobra
    ciclo = motor.escala.tipo_ciclo
    regua = regua_para(colab, inicios[-1], tipo_ciclo=ciclo)
    return regua["feriado_12x36_em_dobra"], motor.feriado_em_dobra


def sondar_s3(colab, celulas, linhas, mensal, autoridade, contagem):
    dias, lavrados = [], {}
    for cel in celulas:
        dia = cel.data
        linha = linhas.get(dia)
        clausula, dobra = clausula_aplicada(colab, dia, autoridade)
        campos = None if linha is None else {
            "horas_trabalhadas": linha.horas_trabalhadas,
            "horas_extras_50": linha.horas_extras_50,
            "horas_extras_100": linha.horas_extras_100,
            "horas_extras_100_feriado": linha.horas_extras_100_feriado,
            "horas_folga_trabalhada": linha.horas_folga_trabalhada,
        }
        if campos is not None:
            campos["horas_normais_sem_HE_ou_folga"] = (
                linha.horas_trabalhadas if not any(
                    campos[k] for k in ("horas_extras_50", "horas_extras_100",
                                        "horas_extras_100_feriado", "horas_folga_trabalhada")
                ) else None
            )
        dias.append(dict(
            data=dia, tipo_ciclo=CICLO,
            celula=dict(eh_dia_trabalho=cel.trabalha, origem=cel.origem,
                        marcos={chave: hora for _, chave, hora in cel.marcos_presentes(
                            (cel.dna or {}).get("marcos"))}),
            feriado_reconhecido=dia in autoridade.feriados,
            sindicato_feriado_12x36_em_dobra=clausula,
            motor_feriado_em_dobra=dobra,
            regua_lavrada=linha.versao_motor if linha else None,
            horas_gravadas=campos,
        ))
        if linha is not None:
            lavrados[dia] = campos

    pares_22h, pares_22h_normais, pares_22h_he100_e_folga = [], [], []
    for a, b in combinations(lavrados, 2):
        par = (lavrados[a], lavrados[b])
        if round(sum(d["horas_trabalhadas"] for d in par), 2) == 22:
            pares_22h.append((a, b))
            if all(d["horas_normais_sem_HE_ou_folga"] is not None for d in par):
                pares_22h_normais.append((a, b))
        if round(sum(d["horas_extras_100"] + d["horas_folga_trabalhada"] for d in par), 2) == 22:
            pares_22h_he100_e_folga.append((a, b))

    completo = len(lavrados) == len(celulas)
    he100_zero = all(d["horas_extras_100"] == 0 for d in lavrados.values()) if completo else None
    mensal_he100 = mensal.horas_extras_100 if mensal else None
    contagem["n"] += 1
    contagem["n_com_par_22h_trabalhadas"] += bool(pares_22h)
    contagem["n_com_par_22h_normais"] += bool(pares_22h_normais)
    contagem["n_com_par_22h_HE100_e_folga"] += bool(pares_22h_he100_e_folga)
    contagem["n_HE100_zero_nas_celulas"] += he100_zero is True
    contagem["n_sem_lavratura_em_alguma_celula"] += not completo
    contagem["n_HE100_zero_no_mensal"] += mensal_he100 == 0
    contagem["n_sem_mensal"] += mensal is None
    emitir("S3", colab_id=colab.pk, dias=dias, pares_22h_trabalhadas=pares_22h,
           pares_22h_normais=pares_22h_normais, pares_22h_HE100_e_folga=pares_22h_he100_e_folga,
           HE100_zero_nas_celulas=he100_zero, HE100_mensal_h=mensal_he100)


def sondar_s4(colab, datas, tipos_desconto):
    tipos = sorted({a.tipo for a in ausencias_na_janela(colab, tipos_desconto, INI, FIM)
                    if datas_no_periodo(a, INI, FIM)})
    afastamentos = [(a, datas_no_periodo(a, INI, FIM))
                    for a in ausencias_na_janela(colab, TIPOS_AFASTADO, INI, FIM)]
    afastamentos = [(a, ds) for a, ds in afastamentos if ds]
    perfil = dict(
        tipos=tipos, situacao_cadastro=colab.situacao,
        situacao_em_20_11=palavra(colab, dia=FIM),
        tipos_afastamento=sorted({a.tipo for a, _ in afastamentos}),
        sai_pela_rescisao=sai_pela_rescisao(colab, FIM),
    )
    emitir("S4", colab_id=colab.pk, n_datas=len(datas), n_dias_distintos=len(set(datas)),
           datas=datas, afastamentos=[
               dict(tipo=a.tipo, status=a.status, inicio=a.data, fim=a.data_fim, n_dias=len(ds))
               for a, ds in afastamentos
           ], **perfil)
    return perfil


def main():
    mensais = {m.colaborador_id: m for m in FechamentoMensal.objects.filter(
        ano=ANO, mes=MES,
    ).select_related("colaborador__empresa")}
    s2 = dict(mensais_s2(mensais))
    candidatos_s3 = list(CelulaDia.objects.filter(
        data__in=DATAS_S3, trabalha=True,
    ).order_by().values_list("colaborador_id", flat=True).distinct())
    celulas = celulas_do_periodo(sorted(set(s2) | set(candidatos_s3)), INI, FIM)
    pares_s3 = {par for par, cel in celulas.items() if par[1] in DATAS_S3 and cel.trabalha is True}
    vinculos_s3 = vinculos_dos_dias(pares_s3)
    s3 = defaultdict(list)
    for par in sorted(pares_s3):
        ec = vinculos_s3[par]
        if ciclo_do_dia(celulas[par], ec.tipo_escala if ec else None) == CICLO:
            s3[par[0]].append(celulas[par])

    linhas = defaultdict(dict)
    for linha in DiaPago.objects.filter(
        colaborador_id__in=sorted(set(s2) | set(s3)), ano=ANO, mes=MES, versao="motor",
        tipo=DiaPago.TIPO_DIA, data__range=(INI, FIM),
    ):
        linhas[linha.colaborador_id][linha.data] = linha
    vinculos_s2 = vinculos_dos_dias((cid, d) for cid in s2 for d in linhas[cid])

    tipos_desconto = descontam_vigentes()
    candidatos_s4 = list(Ausencia.objects.filter(
        status="aprovada", data__lte=FIM, tipo__in=tipos_desconto,
    ).order_by().values_list("colaborador_id", flat=True).distinct())
    colabs = Colaborador.objects.in_bulk(set(s2) | set(s3) | set(candidatos_s4))
    totais = Counter({faixa: 0 for faixa in ("1,0", "2,0", "outro")})
    combinacoes = Counter({chave: 0 for chave in product((False, True), repeat=3)})
    quadrantes = Counter({chave: 0 for chave in product((False, True), repeat=2)})
    contagem_s3 = Counter()
    with patch.object(juiz_batida, "intervalo_cadastrado", new=intervalo_com_data_fixa):
        for cid in sorted(set(s2) | set(s3)):
            colab = colabs[cid]
            autoridade = autoridade_do_periodo(colab, INI, FIM, competencia=(ANO, MES))
            if cid in s2:
                sondar_s2(colab, s2[cid], linhas[cid], vinculos_s2, celulas, autoridade,
                          (totais, combinacoes, quadrantes))
            if cid in s3:
                sondar_s3(colab, s3[cid], linhas[cid], mensais.get(cid), autoridade, contagem_s3)

    perfis, n4, n25_datas, n25_dias = Counter(), 0, 0, 0
    for cid in sorted(candidatos_s4):
        colab = colabs[cid]
        datas = datas_falta_janela(colab, INI, FIM)
        if not datas:
            continue
        n4 += 1
        perfil = sondar_s4(colab, datas, tipos_desconto)
        tem25_datas, tem25_dias = len(datas) == 25, len(set(datas)) == 25
        n25_datas += tem25_datas
        n25_dias += tem25_dias
        if tem25_datas or tem25_dias:
            perfis[json.dumps(perfil, sort_keys=True, ensure_ascii=False)] += 1

    emitir("S2_AGREGADO", n=len(s2), n_por_total=totais,
           combinacoes=[
               dict(pausa_zero=p, intervalo_indenizavel=i, pre_assinalada_no_juiz=a, n_dias=n)
               for (p, i, a), n in combinacoes.items()
           ], quadrantes_o49=[
               dict(intra_gravada=g, intervalo_indenizavel=i, n_dias=n)
               for (g, i), n in quadrantes.items()
           ])
    emitir("S3_AGREGADO", **{chave: contagem_s3[chave] for chave in (
        "n", "n_com_par_22h_trabalhadas", "n_com_par_22h_normais", "n_com_par_22h_HE100_e_folga",
        "n_HE100_zero_nas_celulas", "n_sem_lavratura_em_alguma_celula",
        "n_HE100_zero_no_mensal", "n_sem_mensal",
    )})
    grupos_25 = [dict(n=n, **json.loads(perfil)) for perfil, n in sorted(perfis.items())]
    comum = {}
    if grupos_25:
        for campo in ("situacao_cadastro", "situacao_em_20_11", "sai_pela_rescisao"):
            valores = {g[campo] for g in grupos_25}
            if len(valores) == 1:
                comum[campo] = valores.pop()
        for campo in ("tipos", "tipos_afastamento"):
            comum[campo] = sorted(set.intersection(*(set(g[campo]) for g in grupos_25)))
    emitir("S4_AGREGADO", n=n4, n_com_25_datas=n25_datas, n_com_25_dias_distintos=n25_dias,
           comum_25=comum, perfis_25=grupos_25)
    print(f"FIM S2={len(s2)} S3={len(s3)} S4={n4}")


main()
```

_9896 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
