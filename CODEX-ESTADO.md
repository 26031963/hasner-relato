# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 11:51** · publicado em **21/12/2026 11:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 11:51 · sessao 53413f3f5fd8 · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO em banco de teste e Chromium | onde: app/manage.py:11

## Cura entregue na cópia

- A volta preserva empresa, mês e ano em POST comum, HTMX e na lista de HE. (`app/folha/views.py:147-155`, `:278`)
- As duas telas apresentam a ação conforme `estado_da_porta`. O polling atualiza o botão e descarta respostas atrasadas. (`app/folha/views.py:324-357`, `app/templates/folha/_estado_da_porta.html:11-39`)
- O percurso de geração conserva o download, os avisos e a trilha do operador. (`app/folha/views.py:293-322`)

## Censo das dez voltas

| Situação | Destino | Onde |
|---|---|---|
| Sem permissão | Dashboard | `views.py:129` |
| Método inválido | Exportar | `views.py:131` |
| Entrada inválida | Exportar | `views.py:143` |
| Conferência ou recusa | Tripla preservada | `views.py:172` |
| Integração inválida | Tripla preservada | `views.py:179` |
| Sem fechamento | Tripla preservada | `views.py:202` |
| Todos retidos por HE | Lista com volta parametrizada | `views.py:278` |
| Sem eventos | Tripla preservada | `views.py:279` |
| Layout inválido | Tripla preservada | `views.py:283` |
| TXT gerado | Attachment | `views.py:306` |

As guardas de autenticação e empresa inexistente continuam nas linhas 125 e 146 de `app/folha/views.py`.

## RED e mutantes

Os ensaios de origem reproduzem empresa 4, competências 11 e 12/2026, calendário em 21/12, dois cliques humanos e execução do job entre eles. (`app/folha/tests/test_fechamento_para_folha.py:634-778`)

| Mutante solicitado | Asserção que deve detectá-lo |
|---|---|
| Restaurar redirect sem parâmetros | Seletores na volta real. `test_fechamento_para_folha.py:734` |
| Remover polling ou fixar rótulo | Pedido GET e transição para Gerar TXT. `test_fechamento_para_folha.py:748` |
| Disparar POST automaticamente quando pronta | Ausência de POST antes do clique e zero exportações. `test_fechamento_para_folha.py:752-759` |
| Suprimir proteção contra resposta atrasada | Aborto e conservação do novo recorte. `test_fechamento_para_folha.py:407` |

Cobertura adicional das recusas, HE e cinco estados em `app/folha/tests/test_porta_sem_beco.py:99`, `:463`, `app/folha/tests/test_he_retem_so_o_colab.py:312` e `app/folha/tests/test_porta_estado_na_tela.py:33`.

**Validação pendente.** A tentativa de executar a suíte parou na importação de `django.core`. A sintaxe Python e JavaScript foi conferida. RED, verde e mutantes no banco de teste e Chromium permanecem [nao verificado]. (`app/manage.py:11-15`)

## RELATO — invalidação de TXT

Reabrir período atua sobre a tranca, a fila e os fechamentos aprovados. O escritor da invalidação já existe e exige motivo, preservando conteúdo, hash e autoria. Falta a ação administrativa que o invoque e trate a vigência de um TXT invalidado sem substituta. (`app/ponto/services/fechamento.py:1791-1811`, `app/folha/models.py:143-171`, `app/folha/export.py:700-706`)

Respondem L-092, L-113 e O99. (`app/docs/LEIS.md:127`, `:160-161`, `app/docs/BACKLOG.md:1435`)

**Entrega:** diff disponível para o wrapper. Foi necessário adaptar também o mock de `app/folha/tests/test_raiox_dias_deriva.py:68`. O commit único fica a cargo do wrapper, conforme a proibição expressa de `git commit` no brief.

## 21/12 11:51 · sessao 13570c2d405f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: resolver a reversao conjunta 11/12 antes do apply | onde: app/docs/BACKLOG.md:1654,1845

## (a) Rito do mensal

**A porta do recálculo existe. A reversão completa para 11/12 está pendente.** Os dois scripts de reversão fixam a competência 10/2026. `bin/snapshot_relavratura_10_2026.py:25,62`; `bin/restore_relavratura_10_2026.py:32-33`.

| Ordem | Ato | Referência |
|---|---|---|
| 1 | Conferir exportação, tranca e guarda por empresa | `app/ponto/services/fechamento.py:1880-1932` |
| 2 | Fotografar FM e DiaPago das duas competências e provar a reversão | `app/docs/BACKLOG.md:1654,1845` |
| 3 | Executar o recálculo 11, depois 12 | `app/ponto/management/commands/recalcular_fechamento.py:77-132` |
| 4 | Provar preservação por hash e publicar prova de frota | `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24` |
| 5 | Carimbar a conferência e colher PODE-EMITIR | `app/folha/porta_export.py:1367-1407` |

### Snapshot e reversão

Lacunas dos instrumentos existentes:

- **Competência e caminho fixos.** Nenhum parâmetro de mês ou ano nos scripts. O snapshot geral também sobrescreve o JSON de destino. `bin/snapshot_relavratura_10_2026.py:25,62-64`; `bin/restore_relavratura_10_2026.py:31-34`.
- **FM incompleto.** Faltam `motivos_espelho`, `causa_espelho`, `previsto_em` e `derivado_em`. O escritor atual grava os quatro. `app/docs/BACKLOG.md:1845`; `app/ponto/services/fechamento.py:1431-1434`.
- **DiaPago incompleto.** A foto e a volta abrangem `motor`. Desde a comp 10 o recálculo também tenta lavrar `oraculo`. `bin/snapshot_relavratura_10_2026.py:34`; `bin/restore_relavratura_10_2026.py:85-86`; `app/ponto/services/fechamento.py:1495-1532`.
- **Restore pode falhar em FM aprovado.** O script usa `save()`, sujeito à recusa do modelo. Seu DRY apenas monta os objetos diários. `bin/restore_relavratura_10_2026.py:66-81`; `app/ponto/models.py:498-508`.
- O par `snapshot_o263_comp10.py` / `restore_o263_comp10.py` já resolve a FK por `attname` e protege a foto contra sobrescrita, mas tem competência e alvo fixos, além das lacunas de campos do FM e da versão oráculo. `bin/snapshot_o263_comp10.py:40-66,81-83`; `bin/restore_o263_comp10.py:23-27,50-56`.

A reversão mensal tem a seguinte interface existente (`app/ponto/services/fechamento.py:1698-1756`):

```python
restaurar_fechamento(
    cid, mes, 2026, campos_anteriores,
    motivo="Reversao INTERVALO-PRE-ASSINALADO-CONTRATO",
    retornar_motivo=True,
)
```

Essa operação repõe campos de um FM existente, exige motivo, recusa competência na guarda e atualiza o carimbo de alteração. A recuperação do DiaPago e das linhas nascidas continua dependendo da reversão conjunta. `app/ponto/services/fechamento.py:1724-1756`.

**PAREI no snapshot anterior.** Comando completo de snapshot/restore 11/12, parametrizado e com round-trip comprovado, [nao verificado].

### Comandos do recálculo, condicionados à reversão pronta

Conferência seca:

```bash
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 11 --ano 2026
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 12 --ano 2026
```

Se todas as empresas passarem pela conferência de escopo do item (b):

```bash
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 11 --ano 2026 --apply
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 12 --ano 2026 --apply
```

Sem `--empresa`, o escritor percorre a união dos universos das empresas. Havendo empresa protegida, usar `--empresa ID` somente nos alvos liberados. `--colabs` vazio seleciona a competência inteira. `app/ponto/management/commands/recalcular_fechamento.py:77-97,110-132`; `app/ponto/services/fechamento.py:550-566`.

O JSON produzido pelo apply é posterior à escrita e cobre as rubricas do FM. A ausência desse arquivo pode ocorrer mesmo após o recálculo. `app/ponto/management/commands/recalcular_fechamento.py:57-70,117-150`.

## (b) Guarda e hash

**Divergência importante em relação à premissa da pergunta.** A guarda vigente protege as empresas com exportação vigente na competência cadastrada. A cópia contém somente `(9, 2026)` na `GUARDA_COMPETENCIA`. A L-113 permite recalcular competências exportadas sem essa guarda, inclusive trancadas ou pagas. `app/ponto/services/fechamento.py:39-53,700-710,855-857,1920-1932`.

Portanto, para cumprir o corte solicitado, a seleção anterior ao apply precisa consultar:

- `competencia_entregue(empresa_id, mes, ano)` — `app/folha/export.py:668-708`.
- `competencia_trancada(empresa_id, mes, ano)` — `app/ponto/services/fechamento.py:1832-1838`.
- `GUARDA_COMPETENCIA` — `app/ponto/services/fechamento.py:39-53`.

A preservação automática de exportadas/trancadas 11/12 por uma flag específica do recálculo está [nao verificado]. Os estados atuais dessas competências também estão [nao verificado].

**Hash antes/depois:**

- FM por empresa/competência — `lavrar_dias_pagos.Command()._hash_dos_fechamentos(empresa, mes, ano)`. `app/ponto/management/commands/lavrar_dias_pagos.py:54-80`.
- TXT — comparar o `hash_sha256` registrado com `hash_do_txt(conteudo)` e preservar o conjunto de registros. `app/folha/export.py:568-579`; `app/folha/models.py:75-86,143-163`.
- DiaPago — conferir a integridade das linhas das versões motor e oráculo. O hash integral diário reutilizável por competência está [nao verificado]. `bin/snapshot_relavratura_10_2026.py:34-43,66`; `app/ponto/services/fechamento.py:1495-1532`.

Valores dos hashes de PROD: [nao verificado].

## (c) PODE-EMITIR por empresa

Depois do recálculo e da prova de frota, a porta existente para renovar a conferência é:

```bash
docker exec saas_core python manage.py tenant_command selo_leitores_no_mesmo_numero --schema=juliani --mes 11 --ano 2026 --origem manual
docker exec saas_core python manage.py tenant_command selo_leitores_no_mesmo_numero --schema=juliani --mes 12 --ano 2026 --origem manual
```

O comando mede e lavra o carimbo das empresas ativas. `--empresa ID` restringe a conferência. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:66-94,250-257`.

`estado_da_porta` exige carimbo de hoje, da tentativa vigente concluída, com zero divergência. `app/folha/porta_export.py:1367-1407`.

### Sonda de leitura

Payload para o envelope existente, seguindo a mesma chamada de `classificar_export` usada pelo gerador. Inclui as verificações de fechamento, integração, linhas e layout da porta real. `app/folha/views.py:165-213,255-283`.

```python
from collections import Counter
from colaboradores.models import Empresa
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes
from folha.export import (
    classificar_export, montar_linhas_export,
    validar_layout_dominio, codigo_no_sistema_dominio,
)
from folha.porta_export import estado_da_porta, PRONTA

for mes in (11, 12):
    for emp in Empresa.objects.order_by("pk"):
        try:
            gravados = dict(FechamentoMensal.objects.filter(
                colaborador__empresa=emp, mes=mes, ano=2026,
                status__in=("aberto", "aprovado"),
            ).values_list("colaborador_id", "turnos_abertos"))

            fechs = list(recalcular_fechamento_mes(
                mes, 2026, empresa_id=emp.pk,
                somente_leitura=True, retornar_objeto=True,
            ).values())

            itens = classificar_export(
                emp, mes, 2026, fechamentos=fechs,
                abertos_gravados=gravados,
            )
            entra = sum(i["status"] == "entra" for i in itens)
            fora = Counter(
                i["motivo"] for i in itens if i["status"] == "fora"
            )
            e = estado_da_porta(emp, mes, 2026)
            carimbo = e["carimbo"]
            motivos = []

            if e["codigo"] != PRONTA:
                motivos.append(e["codigo"])
            if not gravados:
                motivos.append("sem_fechamento")

            try:
                codigo_no_sistema_dominio(emp)
                linhas, _ = montar_linhas_export(
                    emp, mes, 2026, itens=itens, fechamentos=fechs,
                )
                if not linhas:
                    motivos.append("sem_eventos")
                if validar_layout_dominio(linhas):
                    motivos.append("layout_invalido")
            except ValueError:
                motivos.append("integracao_ou_montagem")

            print(
                f"PODE-EMITIR emp{emp.pk} {mes:02d}/2026 "
                f"{'SIM' if not motivos else 'NAO'} "
                f"porta={e['codigo']} "
                f"carimbo={carimbo.data_ref if carimbo else '-'} "
                f"universo={len(itens)} entra={entra} "
                f"fica={sum(fora.values())} motivos_fica={dict(fora)} "
                f"impedimentos={motivos}"
            )
        except Exception as exc:
            print(f"PODE-EMITIR emp{emp.pk} {mes:02d}/2026 "
                  f"[nao verificado] erro={type(exc).__name__}")
```

Execução pelo Code em PROD, com o payload salvo por ele:

```bash
bin/sonda_leitura.sh /caminho/sonda_pode_emitir.py
```

O envelope executa `tenant_command shell --schema=juliani` e aceita um único arquivo Python, sem `--sombra` para PROD. `bin/sonda_leitura.sh:56-71,235-240`.

`he_sem_decisao` já integra os motivos retornados pelo juiz real. `app/folha/export.py:1110-1152`.

**PODE-EMITIR 11 e 12 por empresa, contagens e motivos atuais:** [nao verificado]. Sonda acima conferida por leitura do código, execução [nao verificado].

## 21/12 11:48 · sessao 6b16e8930f27 · O121 · leitura · origem=Code

RESUMO: TXT vigente ainda retira portas do admin e impede relavras da célula | proximo: RED do caso de origem e migração dos leitores A | onde: app/ponto/services/veredito_celula.py:266, app/ponto/portas/celula.py:251

## 1. Achados determinantes

- O Resolver dia possui duas respostas. O ramo de horário recusa expressamente a competência entregue. O ramo de veredito do dia segue para seu próprio escritor. `app/ponto/views.py:3583`, `app/ponto/views.py:3615`, `app/ponto/services/veredito_celula.py:266`.
- A guarda de regeneração da célula reúne TXT vigente e holerite publicado do próprio colaborador. `app/folha/export.py:709`, `app/ponto/management/commands/gerar_celulas.py:182`.
- **O Plano de Folgas confirmado já possui uma abertura explícita da guarda nesta cópia.** Passa `apesar_da_lavra=motivo`, regenera a célula e recalcula o mensal. O caminho genérico de lançamento de folga ainda pode conservar a célula antiga. `app/escala/folgas.py:308`, `app/escala/folgas.py:359`, `app/escala/folgas.py:393`, `app/escala/folgas.py:414`, `app/escala/folgas.py:839`.
- Há um cuidado decisivo para o construtor. `apesar_da_lavra` atualmente dispensa a guarda inteira, inclusive sua metade holerite. A autorização da O121 precisa respeitar as três proteções exigidas pelo aval. `app/ponto/portas/celula.py:248`, `app/ponto/portas/celula.py:710`, `app/ponto/portas/celula.py:1344`, `app/folha/export.py:733`.
- A geração repetida do TXT já tem escritor próprio. Cada geração guarda conteúdo, hash e autor em um registro distinto. A vigência é determinada pelo registro mais recente. `app/folha/views.py:304`, `app/folha/models.py:127`, `app/folha/models.py:174`.
- Os 959 dias, 239 colaboradores e 0 minuto são os números informados no aval. A lista individual dos 959 dias e a contagem de perdas após o primeiro TXT não vieram no anexo. [nao verificado]

## 2. Predicados que já existem

| Pergunta | Autoridade e comportamento |
|---|---|
| Existe TXT entregue? | `competencia_entregue`, TXT vigente e sem invalidação. `app/folha/export.py:668` |
| O dia pertence a competência entregue? | `competencia_do_dia_entregue`, pela janela da empresa e K6. `app/chamados/services/vigia_fio.py:839` |
| Competência fechada para a célula? | `competencia_fechada_para_celula`, K6 ou holerite publicado. `fontes=True` identifica a autoridade. `app/folha/export.py:709` |
| **Período efetivamente trancado?** | `competencia_trancada`, existência de `PeriodoFechado` com `reaberto_em__isnull=True`. `periodo_trancado` devolve a própria linha. `app/ponto/services/fechamento.py:1823`, `app/ponto/services/fechamento.py:1832` |
| Quem tranca e reabre? | `aprovar_fechamento` chama `trancar_periodo`. `reabrir_periodo` exige permissão e motivo, e grava a reabertura. `app/ponto/views.py:1393`, `app/ponto/views.py:1546`, `app/ponto/services/fechamento.py:1759`, `app/ponto/services/fechamento.py:1791` |
| Holerite publicado da pessoa? | `Holerite` do próprio colaborador, na competência, com `lote__publicado_em__isnull=False`. `app/folha/export.py:733` |
| GUARDA_COMPETENCIA? | `empresas_com_competencia_guardada` e `competencia_guardada_do_dia`. A linha da guarda e a exportação da empresa determinam sua incidência. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1920`, `app/ponto/services/fechamento.py:1984` |

Há ainda a guarda F6 do fechamento individual aprovado/exportado, consultada na escrita de batidas. A situação do mensal e a tranca viva do período são fatos diferentes no código. O RED precisa alcançar também essa guarda. `app/ponto/janelas.py:87`, `app/ponto/registro_batida.py:208`, `app/chamados/services/materializacao.py:928`.

## 3. Censo dos leitores

A classificação abaixo é por **uso efetivo**. Funções compartilhadas aparecem com suas chamadas administrativas, informativas ou automáticas individualizadas. Uma mudança global de K6 ou K9 alcançaria todos esses usos. `app/folha/export.py:668`, `app/folha/export.py:709`.

### A. Porta administrativa que recusa ou deixa de relavrar

| Ato e view | Leitor e recusa atual | Escritor existente para completar o ato |
|---|---|---|
| Resolver dia, validar hora, corrigir, devolver, encerrar silêncio, aprovar justificativa ou materializar saída. `app/ponto/views.py:3559`, `app/ponto/views.py:3596` | `resolver_horario`. “Competência do dia do turno entregue.” `app/ponto/services/veredito_celula.py:249`, `app/ponto/services/veredito_celula.py:266` | Escritores despachados pelo próprio serviço. Validação e materialização da pergunta, registro da batida e recálculo por evento. `app/ponto/services/veredito_celula.py:295`, `app/ponto/services/veredito_celula.py:318`, `app/chamados/services/validacao.py:850`, `app/chamados/services/validacao.py:874` |
| Validar pergunta respondida pela Central e pelo fio. `app/chamados/views.py:534`, `app/chamados/views.py:569`, `app/chamados/services/acoes_disputa.py:27` | `entrega_que_barra_a_validacao` → `_k6_que_barra` → K6. “competencia ... entregue (K6); pergunta ... preservada para Pauta DP”. Veto inicial e reconfirmação após o ato. `app/chamados/services/validacao.py:214`, `app/chamados/services/validacao.py:811`, `app/chamados/services/validacao.py:876`, `app/chamados/services/materializacao.py:877` | `_materializar_uma`, decisão da pergunta, escritor de batida e `recalcular_por_evento`. `app/chamados/services/materializacao.py:2125`, `app/chamados/services/validacao.py:850`, `app/chamados/services/validacao.py:874` |
| Oferta de Validar na Central e no Resolver. `app/chamados/services/fio.py:476`, `app/colaboradores/services/calendario.py:105` | `estado_aplicacao_pergunta` e `carga_da_tarefa` consultam a entrega. O verbo pode desaparecer, mesmo sem POST. `app/chamados/services/materializacao.py:987`, `app/chamados/services/tarefa_do_dia.py:620`, `app/chamados/services/tarefa_do_dia.py:663`, `app/colaboradores/services/calendario.py:120` | Mesma validação da linha anterior. Oferta e escrita precisam concordar. `app/chamados/services/validacao.py:214`, `app/chamados/services/validacao.py:811` |
| Metades de intervalo, inclusive universo das 163, validadas individualmente. `app/chamados/services/acoes_disputa.py:27` | `k6_consulta_a_pergunta`, `_k6_que_barra`, materializador e testemunha da aplicação. `bloqueada_competencia_entregue`. `app/chamados/services/materializacao.py:785`, `app/chamados/services/materializacao.py:872`, `app/chamados/services/materializacao.py:877`, `app/chamados/services/materializacao.py:920`, `app/chamados/services/materializacao.py:2125` | Materialização da unidade da pergunta e recálculo do colaborador. O ramo de estoque/passivo é C. `app/chamados/services/validacao.py:874`, `app/chamados/services/passivo_validado.py:391` |
| Feriado vira dia de trabalho, view `feriado_vira_trabalho_view`. `app/ponto/views.py:3666` | `editar_dia` → `_competencias_exportadas`. “1 dia(s) ... NAO foram editados: competencia LAVRADA por ...”. A view acrescenta “Nao foi possivel tornar ... dia de trabalho”. `app/ponto/portas/celula.py:711`, `app/ponto/portas/celula.py:725`, `app/ponto/views.py:3702` | `editar_dia`, `_o_chao_do_dia_mudou`, julgamento da célula e mensal. `app/ponto/portas/celula.py:663`, `app/ponto/portas/celula.py:480`, `app/ponto/portas/celula.py:543`, `app/ponto/portas/celula.py:568` |
| Alteração individual de vínculo e escala, view `vincular_escala`. `app/colaboradores/views.py:428`, `app/colaboradores/views.py:478` | Alias `_regen` → `regenerar_celulas_vinculo` → `_competencias_exportadas`. “N dia(s) entre ... NAO foram regenerados: competencia LAVRADA por ...”. `app/colaboradores/services/vinculo.py:358`, `app/ponto/portas/celula.py:251`, `app/ponto/portas/celula.py:473` | Regeneração pelo vínculo, reconciliação e efeito mensal. `app/colaboradores/services/vinculo.py:364`, `app/colaboradores/services/vinculo.py:373`, `app/ponto/portas/celula.py:1400` |
| Mesmo ato de vínculo pela régua e pelo chat. `app/escala/views.py:706`, `app/escala/regua_defesa.py:314`, `app/core/views_ia.py:1017`, `app/colaboradores/services/troca_pelo_chat.py:75` | A mesma guarda de regeneração e mensagem precedente. `app/colaboradores/services/vinculo.py:358`, `app/ponto/portas/celula.py:473` | O mesmo escritor do vínculo. `app/colaboradores/services/vinculo.py:199`, `app/colaboradores/services/vinculo.py:373` |
| Aplicar calendário de folgas a um colaborador. `app/colaboradores/views.py:220`, `app/colaboradores/views.py:245` | `gerar_foto_folgas` → `relavrar_celulas_da_foto` → regeneração. A foto de folga pode ser gravada e a célula permanecer velha. A view informa dias materializados. `app/escala/folgas.py:231`, `app/escala/folgas.py:308`, `app/colaboradores/views.py:261` | Relavra da foto e efeito mensal da célula. `app/escala/folgas.py:308`, `app/ponto/portas/celula.py:467`, `app/ponto/portas/celula.py:568` |
| Lançar/aceitar folga pelo ato individual de declaração ou validação da falta. `app/ponto/services/declarar_dia.py:191`, `app/chamados/services/validacao.py:596`, `app/core/intake.py:78` | `lancar_folga` → `relavrar_celulas_da_foto`. Aviso “celula de ... nao foi re-lavrada”. `app/escala/folgas.py:359`, `app/ponto/services/declarar_dia.py:198` | Relavra da foto e recálculo da pessoa. `app/escala/folgas.py:308`, `app/chamados/services/validacao.py:635` |
| Revisão administrativa de par relâmpago, manter/ratificar/restaurar. `app/ponto/views.py:3520`, `app/ponto/views.py:3538` | `competencia_exportada`, verificações da competência original e do alcance da restauração. “Competência entregue. Encaminhe pela Pauta DP.” `app/ponto/services/par_relampago_na_lista.py:16`, `app/ponto/services/par_relampago_na_lista.py:198`, `app/ponto/services/par_relampago_na_lista.py:323`, `app/ponto/services/par_relampago_na_lista.py:339` | A restauração existente regrava o fato e chama `recalcular_na_revisao`, que também precisa deixar passar a pessoa do ato autorizado. Manter e ratificar possuem seus atos de trilha. `app/ponto/registro_batida.py:419`, `app/ponto/services/fechamento.py:2354`, `app/ponto/services/par_relampago_na_lista.py:462`, `app/ponto/services/par_relampago_na_lista.py:512` |
| Julgamento pontual do dia pela cobrança humana. `app/chamados/views_cobrar.py:347`, `app/chamados/services/cobrar_dia.py:41` | Cartório consulta a entrega para conservar o sem-par. A cobrança recebe o resultado do julgamento. `app/ponto/services/cartorio.py:1423`, `app/ponto/services/cartorio.py:1502`, `app/ponto/services/cartorio.py:1674`, `app/chamados/services/cobrar_dia.py:51` | `julgar_celula` pelo toque humano existente, emissão e efeito mensal do dia. `app/ponto/services/cartorio.py:2061`, `app/ponto/services/cartorio.py:2420`, `app/ponto/portas/celula.py:1503` |

**Porta existente para a relavra completa:** `regenerar_em_exportada` resolve o vínculo que cobre o dia, regenera as células, chama `recalcular_fechamento_mes` para um colaborador e `retratar_exportada` para manter a lavratura coerente. É a referência para reutilização neste corte, com a preservação das proteções pedidas. `app/ponto/portas/regen_exportada.py:186`, `app/ponto/portas/regen_exportada.py:279`, `app/ponto/portas/regen_exportada.py:286`, `app/ponto/portas/regen_exportada.py:295`.

### B. Aviso, relatório, testemunha ou registro

| Leitor | Uso preservado |
|---|---|
| `app/folha/views.py:385` | Registro entregue para informar geração anterior. |
| `app/folha/export.py:767` | Comparação do TXT vigente com o gravado. |
| `app/folha/export.py:1119` | Leitura do TXT anterior na classificação de retenção/HE. |
| `app/folha/services/ranking_he.py:89` | Carimbo de competência entregue. |
| `app/folha/porta_export.py:403`, `:405`, `:485`, `:491`, `:513`, `:522` | Alias `_exp_no_escopo`, comparação entre testemunhas do fechamento. |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114` | Pauta do pago contra devido. |
| `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:93` | Pauta de folga indefinida em competência entregue. |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:44` | Selo de concordância de leitores. |
| `app/ponto/services/gestao_he.py:479` | Resumo de pendências. |
| `app/ponto/services/esmeril_espelho.py:50` | Janela informativa da lista de competências abertas. |
| `app/escala/services/cadastro_realidade.py:633`, `:666` | Universo e avisos de cadastro. |
| `app/escala/services/previsto_cego.py:143` | Universo de dias sem vínculo. |
| `app/escala/folgas.py:747`, `:834` | Foto do TXT, proteção e Pauta DP da correção. |
| `app/ponto/services/autorizacao_he_periodo.py:118`, `:288`, `:299` | Aviso e pauta do ato de autorização de HE em exportada. |
| `app/ponto/services/fechamento.py:1745` | Restauração registra movimento do gravado exportado. |
| `app/ponto/services/fechamento.py:1899`, `:1917` | Marcos e rótulo de competência. |
| `app/ponto/services/fechamento.py:67` | Contador da guarda. |
| `app/ponto/services/fechamento.py:757`, `:1186` | Recálculo L-113 e aviso DP do gravado exportado. |
| `app/ponto/management/commands/lavrar_status_competencia.py:43` | Entrega como informação para status. |
| `app/chamados/services/vigia_fio.py:833` | Classificação do dono da competência. |
| `app/chamados/services/foto_e4b.py:249`, `:256` | Foto de alcance da entrega. |
| `app/chamados/services/materializacao.py:351`, `:364` | Contador BUG-PAR. |
| `app/chamados/services/fabrica_da_celula.py:233`, `:245` | Leitura e medição de limbo em competência entregue. |
| `app/chamados/management/commands/medir_passivo_slot_celula.py:130`, `:170` | Medição do passivo com TXT e guarda. |
| `app/ponto/management/commands/gerar_celulas.py:213`, `:228` | `fonte_da_lavra` e `autoridade_da_lavra`, origem da recusa. |
| `app/escala/services/vigencia_impossivel.py:42` | Diagnóstico de vigência, distinguindo dias lavrados. |
| `app/ponto/management/commands/tripwire_celulas.py:321`, `:349` | Contagem de células exportadas. |
| `app/chamados/management/commands/auditar_invariantes_chamados.py:149`, `:376`, `:400`, `:426`, `:923`, `:939`, `:1483`, `:1579` | Auditoria, inclusive aliases `_ce`, `_ce8b` e `_ce_a4`. |
| `app/ponto/management/commands/aplicar_col900.py:64` | Foto para reversão. |
| `app/folha/management/commands/pre_fechamento.py:74` | Marcos da competência no pré-fechamento. |
| `app/ponto/management/commands/diff_calculador.py:100` | Universo protegido para o DIFF. |

A aprovação individual possui um ramo especial para competência entregue, que grava o carimbo de aprovação. É um leitor de entrega que já permite o ato. `app/ponto/services/fechamento.py:1633`, `app/ponto/services/fechamento.py:1639`, `app/ponto/views.py:1541`.

Registros e contratos encontrados na lista inicial do aval:

- `app/core/juizes.py:352`, `app/core/juizes.py:362` — autoridades K6 e K9.
- `app/core/contratos_estruturais.py:364`, `app/core/contratos_estruturais.py:378` — contrato de composição e delegação.
- `app/docs/CORTES.json:791` — registro do nascimento da guarda.

### C. Cron, processamento automático e lote

| Leitor | Alcance que fica |
|---|---|
| `app/chamados/models.py:416` | Perguntas vivas que seguram o encerramento automático. |
| `app/chamados/services/fio.py:1143` | Costura de pergunta e fio terminal. |
| `app/chamados/services/fio.py:1740`, `:1488`, `:1818`, `:1907` | `veto_de_competencia` e usos na cerca, rechaveamento e deduplicação. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py:286`, `:505`, `:532` | Backfill de decisões e composição do grupo. |
| `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:326` | Migração da data do turno sob veto. |
| `app/chamados/reconciliador.py:943`, `:954`, `:1153`, `:2059` | Alcance e reconciliação automática O261C. |
| `app/chamados/services/rejuncao.py:149`, `app/chamados/services/fio.py:1333` | Consumidores indiretos do alcance do reconciliador. |
| `app/chamados/services/disputa_emissao.py:2150` | Reabertura automática de credor. |
| `app/chamados/services/disputa_emissao.py:1231` | Emissão de pergunta sem-par em competência entregue, para chamadas automáticas. |
| `app/chamados/services/acoes_disputa.py:252` | Emissão para conjunto de órfãos do colaborador. |
| `app/chamados/services/fabrica_da_celula.py:233` | Roteamento automático do limbo. |
| `app/chamados/services/passivo_validado.py:144`, `:391`, `:443`, `:549` | Roteamento, releitura sob trava e materialização do passivo. |
| `app/chamados/services/validacao.py:372`, `:438`, `app/chamados/services/bug_par_103.py:59`, `:76`, `:122` | Estoque BUG-PAR e guarda de materialização. |
| `app/chamados/views_cobrar.py:279`, `:405`, `app/chamados/management/commands/validar_classe_a.py:132` | Validação em lote. |
| `app/chamados/services/tarefa_do_dia.py:662` | Borda especial da carga do apply E4B, `pela_guarda`. |
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:273`, `:440`, `:507` | Diagnóstico e recorte do backfill. |
| `app/chamados/services/foto_e4b.py:78`, `app/ponto/services/fechamento.py:2300` | Efeito mensal na cerca do lote. |
| `app/chamados/services/cobranca_folha.py:68`, `app/chamados/views_cobrar.py:88`, `:95` | Alias `_muda_a_folha`, filtro de envio de cobrança em massa. |
| `app/ponto/services/ponta_pequena.py:58`, `app/ponto/portas/he.py:397` | Recusa automática de HE. |
| `app/ponto/services/he_pendente_lavrado.py:344` | `competencias_a_lavrar`, recorte cron da competência anterior. |
| `app/ponto/management/commands/lavrar_he_pendente.py:36`, `app/ponto/management/commands/recusar_ponta_pequena.py:58` | Consumidores do recorte anterior. |
| `app/ponto/services/cartorio.py:1314`, `:1487`, `:1634` | K9 na lavra automática fora do vínculo. |
| `app/ponto/services/cartorio.py:1423`, `:1502`, `:1674` | K6 no julgamento automático do sem-par. |
| `app/ponto/services/par_relampago_na_lista.py:247`, `app/ponto/management/commands/lavrar_estoque_par_relampago.py:62` | Classificação e lavratura automática do estoque. |
| `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:114` | Recusa da rederivação em entregue. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:99` | Recusa do comando em entregue. |
| `app/ponto/management/commands/gerar_celulas.py:182`, `:323` | `_competencias_exportadas` para regeneração automática. |
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82`, `:231` | Dry e apply da correção retroativa. |
| `app/ponto/portas/celula.py:1046`, `:1050` | Barreira da permuta de quatro células. |
| `app/ponto/portas/celula.py:1345`, `app/ponto/management/commands/aplicar_col900.py:188` | Reversão sem autorização explícita de lavra. |
| `app/ponto/services/cadastro_futuro.py:65`, `:95` | Regeneração de cadastro futuro. |
| `app/escala/views.py:611`, `:644`, `app/escala/services/cadastro_tipo.py:325`, `:354`, `app/escala/views_wizard.py:108` | Aplicações de calendário e template à frota. |
| `app/escala/signals.py:73`, `:81`, `:125`, `:132`, `app/core/signals.py:35`, `:43` | Regenerações disparadas por sinais. |
| `app/escala/folgas.py:231`, `:440`, `:461`, `:572`, `app/escala/management/commands/lavrar_foto_folgas.py:170` | Foto, lançamento e migração automáticos das folgas. |
| `app/escala/services/escala_auto_executor.py:107`, `:147`, `app/escala/management/commands/ajustar_escalas_auto.py:32` | Ajuste automático de escala. |
| `app/colaboradores/services/vinculo.py:943`, `:992`, `app/colaboradores/services/feriado_do_posto.py:371` | Regenera frota por alteração de feriado ou município do posto. |
| `app/ponto/management/commands/censo_fase_12x36.py:428` | Chamador em lote do executor de vínculo, inclusive com autor. |
| `app/ponto/management/commands/lavrar_dias_pagos.py:106` | Roteamento conforme exportação. |
| `app/ponto/services/fechamento.py:774`, `:1112`, `:1129`, `:2017`, `:2061`, `app/ponto/services/dia_pago.py:536` | Proteção do gravado, invalidação das projeções e lavratura sob GUARDA_COMPETENCIA. |
| `app/ponto/portas/regen_exportada.py:156` | Restaur

[truncado em 20000 de 40537 caracteres]

## 21/12 11:47 · sessao fefcefb807ba · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code executar mutantes e suite DN | onde: app/escala/tests/test_razao_sobra_fonte.py:86

## Entrega ga4

- **B1:** cura do anexo x_2 aplicada integralmente. Sobras alinhadas e livres consultam o mesmo mapa julgado por identidade. (`app/escala/utils.py:1965-1990`)
- **C3:** PK 72 publicada uma única vez em 21/11, com sua razão correspondente. Demais asserções preservadas. (`app/escala/tests/test_razao_sobra_fonte.py:151-162`)
- **Catracas:** registros conferidos em memória, com 9 pareadores e 46 derivações. (`app/core/tests/test_medida_turno_do_par.py:133,519-535`)

**BASE/HEAD:** `93dbb012052292daed8153787a307b055886691f`. Alterações entregues na cópia. O commit cabe à sessão, conforme proibição expressa do wrapper. SHA final [nao verificado]. (`bin/codex_pergunta.sh:962-964`)

## 1. RED-CERTO

Comando reproduzível a partir de `app/`. Executar com `BASE=1` e depois com `BASE=0`.

```bash
PYTHONDONTWRITEBYTECODE=1 BASE=1 python3 - <<'PY'
import datetime as dt
import os
import subprocess
import unittest
from types import SimpleNamespace
from chamados.tests.e4_catracas import FONTES_MUTADAS
from ponto.tests.dia_batida_c1_apoio import arvore, executar

if os.environ.get('BASE') == '1':
    FONTES_MUTADAS['escala/utils.py'] = subprocess.check_output([
        'git', 'show',
        '93dbb012052292daed8153787a307b055886691f:app/escala/utils.py'
    ], text=True)

arquivo = 'escala/tests/test_razao_sobra_fonte.py'
ns = {'dt': dt, 'SimpleNamespace': SimpleNamespace,
      'MemoryTestCase': unittest.TestCase}
executar(arquivo, [no for no in arvore(arquivo).body
                  if getattr(no, 'name', '') == 'DiaDaSobraTest'], ns)
suite = unittest.TestSuite(ns['DiaDaSobraTest'](nome) for nome in ( [nao verificado]
    'test_sobra_alinhada_sem_reclamante_conserva_o_dia_julgado',
    'test_sobra_alinhada_na_ponta_fim_conserva_a_linha_da_regua',
))
raise SystemExit(not unittest.TextTestRunner(verbosity=2).run(suite).wasSuccessful()) [nao verificado]
PY
```

**RED observado na base**, nos modos avulso e lote.

```text
B1: AssertionError: Lists differ: [] != ['07:20']
C3: AssertionError: Lists differ: ['2026-11-20'] != ['2026-11-21']

Ran 2 tests
FAILED (failures=4)
```

(`app/escala/tests/test_razao_sobra_fonte.py:119,156`)

**Verde observado na cura.** [nao verificado]

```text
Ran 2 tests in 0.369s
OK
```

O mutante específico de B1 restaura a publicação da sobra alinhada pelo dia do envelope. A substituição em memória pela fonte da base reproduziu os quatro REDs indicados acima. (`app/escala/utils.py:1961-1990`)

## 2. Placar da execução local

| Recorte em memória | Resultado | Onde |
|---|---:|---|
| DiaDaSobraTest | 3 verdes | `app/escala/tests/test_razao_sobra_fonte.py:85` |
| PausaRazaoSobraTest | 1 verde | `app/escala/tests/test_razao_sobra_fonte.py:361` |
| PredicadoSobraNaBordaTest | 5 verdes | `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:425` |
| C1 | 10 verdes | `app/escala/tests/test_dia_batida_c1.py:18` |
| Disputa | 3 verdes | `app/chamados/tests/test_cross_meianoite_nucleo.py:58` |
| Vigia | 1 verde | `app/ponto/tests/test_vigia_pareador_celula.py:17` |
| Catraca de datas | 11 verdes | `app/ponto/tests/test_contract_no_batida_date.py:426` |
| Catraca de derivações | 43 verdes | `app/core/tests/test_medida_turno_do_par.py:465` |

**Pendências da certificação:**

- Suite DN integral pelo Django [nao verificado]. O ambiente retornou `ModuleNotFoundError: No module named 'django.test'`. [nao verificado]
- Ruff [nao verificado]. Retornou `No module named ruff`.
- O teste de setembro da suíte DN também contém uma expectativa de sobra na linha D para batidas separadas por 88 segundos. O resultado dessa fixture com a cura está [nao verificado]. (`app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:48-56,233-246`)

## 3. Mutantes isolados

Os três patches foram gerados contra a fonte final da cópia. Sua execução e certificação pela sessão estão [nao verificado].

**M_disputa**

Testemunha indicada: `DiaDaCobrancaTest.test_entrada_atrasada_e_saida_na_madrugada_resolvem_so_o_plantao`. (`app/chamados/tests/test_cross_meianoite_nucleo.py:87-99`)

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -801,6 +801,7 @@
     # o par E22:00 -> S00:30(almoco) como "cross-meia-noite resolvido" num
     # noturno SEM saida real ⇒ chamado_orfao_e_regularizavel devolvia False e
     # o orfao legitimo nunca virava pergunta de regularizacao.
+    from django.utils import timezone as _tz
     from ponto.turnos import _limites_civis_do_turno_aberto, turnos_do_colab
     turnos = turnos_do_colab(colaborador, dref - _d.timedelta(days=2), dref + _d.timedelta(days=3))
     if saida_sem_entrada:
@@ -816,8 +817,9 @@
             continue
         if (t.saida.timestamp - t.entrada.timestamp) > _d.timedelta(hours=26):
             continue
-        if t.cross_meianoite and (t.data_turno == dref
-                                 or (saida_sem_entrada and inicio <= t.saida.timestamp < fim)):
+        de = _tz.localtime(t.entrada.timestamp).date()
+        ds = _tz.localtime(t.saida.timestamp).date()
+        if de != ds and dref in (de, ds):
             return True
     return False
 
```

**M_sobra**

Testemunha indicada: `DiaDaSobraTest.test_sobra_da_madrugada_e_da_linha_reclamante_inclusive_na_borda`, PKs 51 e 53. (`app/escala/tests/test_razao_sobra_fonte.py:164-220`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1965,15 +1965,9 @@
     _idx_por_data = {ref - datetime.timedelta(days=_i): _i for _i in range(dias)}
     _sobras = [(loc, True) for loc in _sobras_alinhadas]
     _sobras.extend((loc, False) for loc, ocupado in zip(locs, consumed) if not ocupado)
-    _dias_das_marcas = {}
-    if _sobras:
-        from ponto.turnos import dia_das_batidas
-
-        _dias_das_marcas = dia_das_batidas(colab, _ini_al, ref, batidas_apresentadas=[loc[3] for loc, _ in _sobras],
-                                         dias_julgados=_dias_julgados)
     _sobras_por_linha = {d: [] for d in _idx_por_data}
     for _loc, _alinhada in _sobras:
-        _dia_sobra = _dias_das_marcas[identidade_batida(_loc[3])]
+        _dia_sobra = _loc[0].date()
         _idx = _idx_por_data.get(_dia_sobra)
         if _idx is None:
             continue
```

**M_reconc**

Testemunha indicada: `DiaDaSobraTest.test_sobra_da_madrugada_e_da_linha_reclamante_inclusive_na_borda`, subcaso E21h/S08h com janela restrita ao dia D. (`app/escala/tests/test_razao_sobra_fonte.py:222-241`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -2100,7 +2100,6 @@
     # cai no `tipo`. Convergente, nao oscilante: selo `test_a_ata_CURADA_mantem_o_par_fechado`.
     # ------------------------------------------------------------------
     from ponto.motor_calculo_v2 import MotorBase as _MB_rec
-    _linha_da_sobra = {identidade_batida(loc[3]): d for d, sobras in _sobras_por_linha.items() for loc in sobras}
     for _t in _turnos_juiz:
         # (a) o turno esta FECHADO pelo JUIZ, com as duas bordas.
         if _t.aberto or _t.entrada is None or _t.saida is None or _t.data_turno is None:
@@ -2112,6 +2111,9 @@
         if _ixt is None or len(_ptas) < 2:
             continue
         _cl_t = dias_out[_ixt].get('celulas') or []
+        _ix_s = _ixt
+        if getattr(_t, 'cross_meianoite', False):
+            _ix_s = _idx_por_data.get(_t.data_turno + datetime.timedelta(days=1))
         _abs_t = _abs_por_data.get(_t.data_turno) or []
         _bordas = [(_ptas[0], _t.entrada), (_ptas[-1], _t.saida)]
         # (d) CADASTRO QUE NAO DESCREVE O DIA FICA EXATAMENTE COMO ESTA -- L-084, as DUAS pontas a
@@ -2134,9 +2136,8 @@
             _inst_t = timezone.localtime(_batida_t.timestamp)
             if _slot_t >= len(_cl_t):
                 continue
+            _ix_orf = _ixt if _i_borda == 0 else _ix_s
             _id_t = identidade_batida(_batida_t)
-            _dia_orf = _linha_da_sobra.get(_id_t)
-            _ix_orf = _idx_por_data.get(_dia_orf)
             if _ix_orf is None or not dias_out[_ix_orf]['orfas']:
                 continue
             # (b) a celula da ponta esta MISSING -- celula com batida real fica INTACTA.
@@ -2146,6 +2147,7 @@
             # (c) a borda esta DECLARADA orfa daquele dia -- so se move o que a grade jogou fora;
             # nunca se fabrica batida (`ponto/registro_batida.py` segue o chokepoint unico).
             _hhmm_t = _inst_t.strftime('%H:%M')
+            _dia_orf = _t.data_turno + datetime.timedelta(days=_ixt - _ix_orf)
             _lista_orf = _sobras_por_linha[_dia_orf]
             _ocorrencia = next((loc for loc in _lista_orf if identidade_batida(loc[3]) == _id_t), None)
             if _ocorrencia is None:
```

## 4. Censo

| Autoridade ou leitor | Onde |
|---|---|
| Mapa julgado por identidade | `app/ponto/turnos.py:3116-3133` |
| Grade e razões | `app/escala/utils.py:1028-1058,2221-2222,2475-2494` |
| Cobertura parcial | `app/escala/utils.py:1372-1374,2004-2006` |
| Cartório | `app/ponto/services/cartorio.py:818,1629` |
| DiaPago | `app/ponto/services/dia_pago.py:399-428` |
| Disputa e vigia | `app/chamados/services/disputa_emissao.py:786-824`, `app/ponto/services/vigia_pareador_celula.py:84-103` |

## 5. Mensagem para o commit único [nao verificado]

```text
DIA-DA-BATIDA-JUIZ-UNICO ga4: sobras no dia julgado

LEI-AKITA: origem=escala/utils.py::montar_grade_prevista_periodo_por_turno, testemunha=ponto/turnos.py::dia_das_batidas, RED=test_sobra_alinhada_sem_reclamante_conserva_o_dia_julgado+test_sobra_alinhada_na_ponta_fim_conserva_a_linha_da_regua, quem-mais-le=grade/cobertura parcial/cartorio/dia_pago/disputa/vigia, juizes novos=0, padrao=Single Source of Truth
```

Padrão registrado em `app/docs/GLOSSARIO.md:11`.

Certificação final pelo Code e verificador [nao verificado].

## 21/12 11:46 · sessao 130c7b7aa148 · NOTURNO-NAO-APURADO · verificador · origem=Code

RESUMO: verde | proximo: registrar o corte com a redacao corrigida e seguir INTERVALO > NOTURNO > TELA | onde: app/docs/PROMPTS.md:4179

**Aval conferido.** O corte Ronald tem autoridade para alterar temporariamente a ORDEM VIVA. [CLAUDE.md:207-211](CLAUDE.md#L207)

### 1. Correções e conferência

- **ATALHO desatualizado:** GERAR-TXT-NAO-FECHA-2112-1140 já está registrado. Sua execução fica adiada pelo item (4) do novo corte. `app/docs/PROMPTS.md:4179`, `app/docs/BACKLOG.md:1411`.
- A prioridade temporária substitui a precedência anterior até o PODE-EMITIR da comp 11. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2027`.
- NOTURNO mantém o limite da e5c, o mesmo `!`, o DIFF 11/12 e a saída pela lista ao DP. `app/docs/PROMPTS.md:4170`, `app/docs/BACKLOG.md:2146`.
- Se INTERVALO pousar sozinha, precisa recompor sua cópia sobre a main e conferir novamente os portões nessa árvore. `app/docs/BACKLOG.md:2937`, `CLAUDE.md:33-34`, `CLAUDE.md:157-173`.
- A tela permanece restrita à fatia 1/2, com geração humana e preservação de empresa e competência. `app/docs/BACKLOG.md:2537`.

### 2. Porta do recálculo

A porta existente é o comando `recalcular_fechamento`, que chama o escritor canônico `recalcular_fechamento_mes`. Para cada competência, 11 e 12 de 2026, usa-se `--mes`, `--ano` e `--apply`. `app/ponto/management/commands/recalcular_fechamento.py:77-97`, `:130-132`.

**Atenção à reversão:** o JSON do próprio comando é gravado depois do recálculo. O corte exige snapshot anterior, abrangendo `FechamentoMensal` e `DiaPago`. `app/ponto/management/commands/recalcular_fechamento.py:117-146`, `app/docs/BACKLOG.md:1654`.

A porta de reversão mensal é `restaurar_fechamento`, com motivo obrigatório. Os scripts existentes de snapshot e restore conjunto são específicos da comp 10 e têm lacunas registradas. A reversão executável completa das comps 11/12 ainda está [nao verificado]. `app/ponto/services/fechamento.py:1698-1753`, `bin/restore_relavratura_10_2026.py:33-86`, `app/docs/BACKLOG.md:1845`.

Valem o hash de preservação da exportada e a prova de frota posterior. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24`.

### 3. PODE-EMITIR por empresa

Ler o juiz `folha/export.py::classificar_export`, com a mesma apuração usada pelo gerador. Contar `status=entra` e `status=fora`, agrupando os excluídos por `motivo`, inclusive `he_sem_decisao`. `app/folha/export.py:879-889`, `:1110-1152`, `app/folha/views.py:204-213`.

A liberação efetiva exige também `estado_da_porta=PRONTA`, com carimbo válido da conferência do dia. `app/folha/porta_export.py:1367-1407`.

Contagens atuais por empresa, estado das conferências e situação de exportação das comps 11/12: [nao verificado].

## 21/12 11:44 · sessao 94015d23a7cc · - · - · origem=Ronald (tmux)

**Censo K9 — `competencia_fechada_para_celula`**

O predicado combina TXT vigente e holerite publicado do próprio colaborador. `fontes=True` discrimina ambos. `app/folha/export.py:729-738`.

### A — Atos administrativos

- Alterar vínculo individual, `app/colaboradores/views.py:428,478` → alias `_regen`, `app/colaboradores/services/vinculo.py:352-368`. Mensagem de recusa parcial anexada ao sucesso.
- Vincular calendário individual, `app/colaboradores/views.py:220,252-265` → `app/escala/folgas.py:231,308`. A recusa da regeneração fica sem aviso ao usuário.
- Aceitar resposta de folga, `app/chamados/views.py:534` → `app/chamados/services/acoes_disputa.py:27` → `app/chamados/services/validacao.py:596,809` → `app/ponto/services/declarar_dia.py:191-198`. Grava folga, porém pode informar “celula de ... nao foi re-lavrada”. O mensal é chamado também em `app/chamados/services/validacao.py:635-636`.
- Tornar feriado dia de trabalho, `app/ponto/views.py:3666,3702-3716` → `app/ponto/portas/celula.py:711-725`. Recusa “Nao foi possivel tornar ... dia de trabalho -- ... competencia LAVRADA por ...”.

A regeneração existente usa `app/ponto/portas/celula.py:251,336,467-476`, encaminhando pelo `_o_chao_do_dia_mudou`, que rejulga e agenda mensal por competência em `app/ponto/portas/celula.py:480,543,568-580,1400`.

**Divergência da cópia:** o Plano confirmado já abre a guarda com `apesar_da_lavra=motivo`, inclusive sem TXT e com holerite publicado. `app/escala/views_plano_folgas.py:172-175,245-252`, `app/escala/folgas.py:393-414`. O mensal já é recomposto individualmente em `app/escala/folgas.py:839-845`. Há selo explícito permitindo holerite publicado em `app/escala/tests/test_folga_alcanca_o_dia.py:185-205`, portanto o veto exigido pelo aval precisa ser coberto expressamente.

### B — Avisos e contagens

- `app/ponto/management/commands/gerar_celulas.py:213,228`, composição da mensagem de lavra.
- `app/escala/services/vigencia_impossivel.py:42-48`.
- `app/ponto/management/commands/tripwire_celulas.py:321,349`.
- `app/chamados/management/commands/auditar_invariantes_chamados.py:149,376,400,426,923,939,1483,1579`, incluindo aliases `_ce`, `_ce8b`, `_ce_a4`.
- `app/ponto/management/commands/aplicar_col900.py:64-75`, fotografia de reversão.
- Registro existente em `app/core/juizes.py:355-362`, `app/core/contratos_estruturais.py:363-365`, `app/docs/CORTES.json:791-793`.

### C — Guardas automáticas, comandos e lotes

- Guarda compartilhada, `app/ponto/management/commands/gerar_celulas.py:182`, deve preservar a semântica para esses leitores.
- Regeneração por comando, `app/ponto/management/commands/gerar_celulas.py:323`.
- Correção retroativa, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82,231`.
- Reversão, `app/ponto/portas/celula.py:1345-1347`, consumida por `app/ponto/management/commands/aplicar_col900.py:188`.
- Permuta, `app/ponto/portas/celula.py:1046-1051`, e troca, `app/ponto/portas/celula.py:907`. View chamadora [nao verificado].
- Cartório O66, `app/ponto/services/cartorio.py:1314,1487,1634`.
- Signals de vigência e âncora, `app/escala/signals.py:73,81,125,132`.
- Regeneração futura, `app/ponto/services/cadastro_futuro.py:65,95`.
- Foto de calendário, `app/escala/folgas.py:231,461,572`, incluindo cron `app/escala/management/commands/lavrar_foto_folgas.py:170`.
- Aplicação a todos os vínculos, `app/escala/views.py:611,644-659`.
- Edição de template para frota, `app/escala/services/cadastro_tipo.py:325,354`.
- Ajuste automático, `app/escala/services/escala_auto_executor.py:107,147`.
- Feriado e município do posto, `app/colaboradores/services/vinculo.py:943,992`.
- Passivo com porta explícita, `app/chamados/services/passivo_validado.py:549`, `app/ponto/portas/regen_exportada.py:279-286`.

O autor sozinho não distingue o ato administrativo de lote. `app/ponto/management/commands/censo_fase_12x36.py:428` chama o executor do vínculo com autor.

### Selos a inverter

- `app/ponto/tests/test_hx_regen_nao_toca_exportado.py:68-89,191-208` — ato humano sobre TXT vigente e extensão de alcance.
- `app/ponto/tests/test_kaua_feriado_pela_tela.py:224-237,310-317` — trocar recusa por sucesso, trilha e consequência mensal.
- `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:330-351` — vínculo individual exige DNA velho e mensagem de dias recusados.

Preservar o piso dos dias alheios ao ato em `app/escala/tests/test_f3_beco1_cadastro_entrou.py:93-135`. Preservar as guardas por pessoa, fonte, comandos, lotes e reversão em `app/folha/tests/test_k6_fechada_para_celula.py:67-118`, `app/ponto/tests/test_contract_competencia_lavrada.py:61-136`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:530-554`, `app/ponto/tests/test_cadastro_futuro_c4.py:84-90` e `app/ponto/tests/test_porta_celula_dia.py:159-178,226-242`.

A cópia já contém prova de alteração da folga com TXT entregue fora da guarda, recálculo mensal e TXT anterior preservado. `app/escala/tests/test_folga_alcanca_o_dia.py:239-263`. Resultado executado na sombra [nao verificado].

## 21/12 11:44 · sessao 506fca728366 · - · - · origem=Ronald (tmux)

Censo K6 e dia-entregue encaminhado ao agente principal, incluindo chamadas indiretas, aliases, recusa das metades de intervalo, oferta administrativa da tarefa, revisão par-relâmpago e julgamento sem-par.

Atenção adicional à guarda F6 em `app/ponto/janelas.py:87`, consumida pelo plantio em `app/ponto/registro_batida.py:208`. A alteração exclusiva de K6 pode deixar a validação humana bloqueada pelo status do mensal individual.

Os selos da validação, materialização compartilhada, tarefa e revisão foram identificados e enviados com as referências e as distinções necessárias entre atos individuais e lotes.

Nenhum arquivo foi modificado. [nao verificado por inspeção de status do Git]

## 21/12 11:44 · sessao 6ab9cb540a8b · - · - · origem=Ronald (tmux)

A sonda histórica `portas11` e sua lista de 959 pares não estão no material fornecido. A contagem de perdas efetivas permanece [nao verificado].

**Sonda:** a fonte real do universo é `dias_que_seguram`, em `app/folha/fora_da_folha.py:129-179`, e a fonte da porta é `carga_da_tarefa` + `porta_da_tarefa`, em `app/chamados/services/tarefa_do_dia.py:1198-1220` e `:1259-1278`. A execução exige preservar os mesmos pares antes e depois do primeiro TXT. O modo `censo_alcance(competencia=(11,2026))` desativa a leitura da entrega para esse julgamento, portanto distorceria a medição (`app/chamados/services/vigia_fio.py:639-644`, `app/chamados/services/tarefa_do_dia.py:663-666`).

O script de duas execuções foi enviado ao agente principal, com medição independente de publicação da porta, veto K6 de `resolver_horario` e guarda K9 da regeneração genérica. A guarda do formulário da Central também é diretamente consultável por `entrega_que_barra_a_validacao` (`app/chamados/services/validacao.py:214-231`).

**Divergência importante com o aval:** o Plano de Folgas confirmado já repassa `apesar_da_lavra` às portas da célula e recalcula o mensal com Pauta DP (`app/escala/folgas.py:387-419`, `:794-866`; `app/escala/views_plano_folgas.py:135-176`). A regeneração genérica conserva a guarda (`app/escala/folgas.py:263-315`). `apesar_da_lavra` esvazia todas as fontes de guarda, incluindo holerite (`app/ponto/portas/celula.py:248-251`), portanto o RED deve garantir a preservação dos vetos do aval atual.

**RED e mutantes:** encaminhados ao principal. O ensaio usa a geração real `app/folha/views.py:127`, `:282-320`, a validação pelo Resolver `app/ponto/views.py:3583-3596`, a confirmação do Plano e a prova da preservação de conteúdo/hash do primeiro TXT em `app/folha/models.py:102-141`, `:174-190`.

A lista histórica dos seis selos de O121 consta em `app/docs/BACKLOG.md:1411`. A cópia atual já inverteu o selo de período fechado para ato cadastral (`app/colaboradores/tests/test_janela_apuracao.py:52`), conserva o piso do motor (`:42`) e os selos de guarda genérica (`app/ponto/tests/test_hx_regen_nao_toca_exportado.py:68`, `:191`; `app/ponto/tests/test_porta_celula_dia.py:160`). A afirmação da lei nova precisa distinguir o ato humano autorizado e os caminhos de cron/lote.

## 21/12 11:41 · sessao 2f195fe00bbb · O121 · verificador · origem=Code

RESUMO: verde | proximo: censo do item (1), com as correções abaixo | onde: app/ponto/services/veredito_celula.py:266

**Aval conferido.** O defeito está demonstrado no código e o `!` cobre literalmente a alteração pretendida. (app/docs/LEIS.md:160, CLAUDE.md:189, anexo x_1_aval.txt:1)

### Defeito

- **Confirmado:** `resolver_horario` recusa competência entregue antes de validar a hora. A chamada pela tela está em app/ponto/views.py:3596 e a recusa em app/ponto/services/veredito_celula.py:266.
- **Confirmado:** o juiz consultado em app/ponto/management/commands/gerar_celulas.py:182 alimenta a guarda que impede a regeneração em app/ponto/portas/celula.py:251 e :336.
- **Assimetria confirmada:** o caminho de trabalhou, faltou e justificado consulta a tranca, sem a mesma recusa por entrega. (app/ponto/services/veredito_celula.py:350, :376)
- **Correção de redação:** o Plano de Folgas confirmado já utiliza `apesar_da_lavra`. O caminho da declaração de folga ainda passa pela guarda. O RED deve identificar precisamente a porta defeituosa. (app/escala/views_plano_folgas.py:168, app/escala/folgas.py:393, :308, app/ponto/services/declarar_dia.py:191)

### Lei e alcance do `!`

- O100, O44 grupo C e L-113 sustentam a correção e a substituição do TXT, preservando seu histórico. (app/docs/BACKLOG.md:1434, app/docs/CORTES.md:446, app/docs/LEIS.md:160)
- A regra de Pauta DP sem tocar o gravado consta no CLAUDE.md:196. A L-113 prevalece fora da `GUARDA_COMPETENCIA`, mantendo aviso ao DP com os dois números. A REGEN-EM-EXPORTADA permanece obrigatória para a competência guardada, excluída deste aval. (app/docs/LEIS.md:161, .claude/skills/dinheiro-e-exportacao/SKILL.md:30)
- Os cortes FORA163 e U163 efetivamente bloqueiam plantio em competência entregue. O novo corte os supera somente no ato autorizado do admin, preservando as listas históricas. (app/docs/CORTES.json:2094, :2110, anexo x_1_aval.txt:8)
- K6 e K9 permanecem válidos. K9 inclui o holerite publicado do próprio colaborador. Atenção ao `apesar_da_lavra`, que atualmente esvazia toda a guarda. (app/docs/CORTES.json:786, :791, app/folha/export.py:709, app/ponto/portas/celula.py:248)
- A O121 já registra o leitor não migrado e a inversão dos seis selos. Sua redação antiga também retirava a recusa por tranca. A presente fatia preserva expressamente a tranca. (app/docs/BACKLOG.md:1411, :1207, anexo x_1_aval.txt:9)

### Impacto

**239 colaboradores, 959 dias, 0 min, competência 11.** Fonte declarada no anexo x_1_aval.txt:4, sonda `portas11` de 21/12 às 10:39.

A contagem independente e quantos desses dias efetivamente perdem a porta após o primeiro TXT estão [nao verificado]. O item (1) deve fechar essa medida.

**Segue o censo.** Nenhuma nova pergunta de lei ou `!` é necessária dentro do escopo conferido. (CLAUDE.md:209, anexo x_1_aval.txt:1)

## 21/12 11:39 · sessao 96ee86489567 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: sessao executar RED-CERTO, mutantes e suite | onde: app/ponto/motor_calculo_v2.py:2113

### Entrega

- Decisão financeira única em `MotorBase._pausa_pre_assinalada`, consumida pelo 12x36 e Comercial. `app/ponto/motor_calculo_v2.py:2113,3190,3656`
- Casos solicitados e guardas adversariais escritos pela porta `get_motor_cct(...).calcular_mes(...)`. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:20`
- Dois selos adequados ao aval INTERVALO-CONSTROI-JA-2112-1120. `app/ponto/tests/test_intervalo_universal.py:60`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158`

**HEAD:** `34becde3fe4f2dc5aeb619a31f39f8249571a64d`. Diff disponível na cópia. Commit pendente do wrapper, conforme a proibição expressa nas REGRAS do brief.

### Verificação

| Etapa | Resultado |
|---|---|
| Checagem AST da leitura da marca na base | Vermelho, zero leituras |
| Checagem AST na cópia | Verde, uma leitura | [nao verificado]
| Sintaxe Python dos quatro arquivos | OK |
| `git diff --check` | OK |
| REDs financeiros e oito módulos | [nao verificado] |
| Ruff | [nao verificado] |

A execução Django, tentada antes e depois da cura, falhou na inicialização.

```text
ModuleNotFoundError: No module named 'django.core'
```

`ruff check --no-cache` retornou `ruff: command not found`. [nao verificado]

### Mutantes para a sessão

**M1** — Nos dois consumidores, manter o zeramento da indenização e retirar o desconto pré-assinalado. O invariante deve acusar HE 60. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:178`

```diff
- intervalos = pre_assinalada or self._intervalos_na_janela(_e_he, s, intervalos)
+ intervalos = self._intervalos_na_janela(_e_he, s, intervalos)
```

**M2** — Aplicar o desconto também à escala marcada. O caso te#177 deve falhar. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:105`

```diff
- if te.intervalo_indenizavel:
+ if te.intervalo_indenizavel and False:
```

**M3** — Retirar as guardas de presença da pausa batida. O caso 60/20 deve falhar. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:128`

```diff
- if intervalos or getattr(self, '_folga_do_par', {}).get(periodo.entrada):
+ if getattr(self, '_folga_do_par', {}).get(periodo.entrada):

- if len(turnos) != 1 or intervalos_do_turno(turnos[0]) or pausas_abaixo_do_piso(turnos[0]):
+ if len(turnos) != 1:

- if pausa.get('fonte') == 'batido' or resposta['desalinhado'] or resposta['em_aberto']:
+ if resposta['desalinhado'] or resposta['em_aberto']:
```

### Pendências para conferência

- Nos fixtures te#187, usei janela de HE ativa. Essa configuração histórica está [nao verificado]. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:86,95`
- A releitura do desconto está coberta no teste. O cálculo do excedente do oráculo ainda utiliza o previsto bruto por duração, constituindo um ponto de divergência a conferir. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:111`, `app/ponto/calculador/periodo.py:408,856`
- Quantidade de casos pendentes pela D2 e cobertura SDF [nao verificado].

`LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2113, testemunha=app/escala/models.py:1313 e app/ponto/juiz_batida.py:136, RED=app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:86, quem-mais-le=app/ponto/calculador/alimentacao.py:37 e app/ponto/services/fechamento.py:1449, juizes novos=0, padrao=Single Writer Principle`

## 21/12 11:38 · sessao ebafc36fb0c9 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho | proximo: relancar a inteira_cb1 uma vez | onde: app/core/tests/smoke_feriado_chromium.js:226

**Triagem dos nove vermelhos**

| Nº | Teste | Classificação e motivo | [nao verificado]
|---|---|---|
| 1 | Aviso F2 — aprovar | INFRA provável. `KeyError: 'pronto'` na medição após recarga. `app/ponto/tests/test_aviso_abono_portas_f2.py:524,606` |
| 2 | Aviso F2 — cancelar | INFRA provável. Mesma falha da sonda. `app/ponto/tests/test_aviso_abono_portas_f2.py:524,606` |
| 3 | Aviso F2 — rejeitar | INFRA provável. Mesma falha da sonda. `app/ponto/tests/test_aviso_abono_portas_f2.py:524,606` |
| 4 | MORDE exceção na medição | **INFRA.** Chromium esgotou o prazo antes da exceção simulada. `app/core/tests/smoke_feriado_chromium.js:226`; `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:765` |
| 5 | Histórico HTMX — feriado | INFRA provável. Mesmo instrumento Chromium, traceback incompleto. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571,707` |
| 6 | Histórico HTMX — batida | INFRA provável. Mesmo instrumento Chromium, causa específica [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571,712` |
| 7 | MORDE comparação de estilo | INFRA possível. A medição pode estourar o prazo ou falhar na comparação de padding. Asserção efetiva [nao verificado]. `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203,210`; `app/core/tests/smoke_processo.py:70` |
| 8 | MORDE sonda pauta lida | INFRA provável. Antecedente registrado de falha do instrumento no mesmo teste. `app/docs/RELATO.md:9997` |
| 9 | MORDE câmera alternativa | INFRA provável. `NotAllowedError` é injetado deliberadamente pelo teste. A asserção que falhou permanece [nao verificado]. `app/ponto/tests/test_camera_alternativa_previa.py:43,180` |

**Evidências decisivas**

- Nos três erros de aviso F2, a recusa de permissão e o estado esperado já haviam passado pelas asserções. A falha ocorre na leitura da sonda, cujo resultado inicial pode sair sem a chave `pronto`. `app/ponto/tests/test_aviso_abono_portas_f2.py:506,521,606`; `app/core/tests/smoke_feriado_chromium.js:33,226`.
- Pauta e câmera já falharam juntas em outra inteira cuja repetição passou na mesma árvore. `app/docs/RELATO.md:13547,13565,13511`.
- A main retornou `rc=71`, com zero testes executados. Comparação dos vermelhos com a main [nao verificado]. `x_3_rc_main.txt:1`. [nao verificado]
- A cópia entregue não contém metadados Git para comparar o comboio com sua base. A relação causal de cada vermelho com o diff permanece [nao verificado].

**Despacho:** relançar a inteira_cb1 uma vez, no mesmo SHA, preservando todos os testes e recolhendo os tracebacks completos. Há precedente de recuperação por repetição em `app/docs/RELATO.md:13511`. A atribuição de qualquer vermelho à OBRA permanece [nao verificado].

## 21/12 11:38 · sessao 57e46aeac16a · - · - · origem=Ronald (tmux)

**Aviso abono f2 — três ERROR (aprovar, cancelar e rejeitar): provável INFRA/sonda.**

- As três recusas HTTP 403 e a preservação do estado da ausência passaram. O erro ocorreu na leitura de `medidas['pronto']`. `app/ponto/tests/test_aviso_abono_portas_f2.py:515-524,606`.
- A sonda registra `pronto` antes e depois da recarga. O executor Chromium pode devolver JSON de falha sem essa chave, inclusive ao atingir seu prazo interno de 30 segundos. `app/ponto/tests/test_aviso_abono_portas_f2.py:659,669-678,695-696`, `app/core/tests/smoke_feriado_chromium.js:33,42-54,225-232`.
- O motivo específico da falha da sonda e o diff contra a base estão [nao verificado].

**Próximo passo:** relançar a inteira uma vez. Se repetir, colher o JSON completo de `medidas` para diagnosticar o teste. `app/ponto/tests/test_aviso_abono_portas_f2.py:606,696`.

## 21/12 11:38 · sessao 1d184b69d9fa · - · - · origem=Ronald (tmux)

**Pauta lida — INFRA/ambiente provável.** O teste usa HTML sintético, espera desenhar a lista uma vez e registra um POST simulado. Depende do Chromium e da chegada do veredito da sonda. Há antecedente de SEM-LINHA no mesmo teste classificado como falha de instrumento. `app/pautas/tests/test_smoke_clique_pauta_lida.py:125-175`, `app/docs/RELATO.md:9997`. Causa específica no cb1 [nao verificado].

**Câmera alternativa — INFRA/ambiente provável.** `NotAllowedError` é deliberadamente injetado pelo teste. A falha pode decorrer da ausência de veredito ou de divergência nas medidas esperadas da interface. Ambos os testes já apareceram juntos em rodada anterior vermelha. `app/ponto/tests/test_camera_alternativa_previa.py:43-50,167-184`, `app/docs/RELATO.md:13547`. Causa específica no cb1 [nao verificado].

**Próximo passo:** relançar a inteira uma vez na mesma árvore, preservando os testes, conforme antecedente registrado em `app/docs/RELATO.md:19815-19816`. Diff contra a base [nao verificado].

## 21/12 11:37 · sessao ef3fced19cb8 · - · - · origem=Ronald (tmux)

- **MORDE exceção na medição — INFRA.** O prazo interno do Chromium venceu aos 30 segundos antes de a sonda registrar qualquer medida. O teste esperava a exceção simulada no gatilho. Há antecedente documentado da mesma assinatura. Relançar a inteira uma vez. `app/core/tests/smoke_feriado_chromium.js:33,226-231`; `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:328,617-618,765-766`; `app/docs/RELATO.md:12719`.
- **Histórico HTMX — feriado e batida (2 vermelhos).** INFRA provável, pois usam o mesmo instrumento Chromium. Ambos os tracebacks estão incompletos no dado fornecido, e a causa efetiva permanece [nao verificado]. Relançar a inteira uma vez, colhendo os tracebacks completos. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561-583,690-712,763-768`.

O diff contra a base permanece [nao verificado]. O escopo instrumental previsto para o comboio consta em `app/docs/RELATO.md:3`.

## 21/12 11:35 · sessao d1bae1bd6901 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval com as correcoes de redacao e despachar ga4/gb2 na vez | onde: app/docs/RELATO.md:2

**Aval conferido, sem bloqueio de lei.** A opção (a) responde integralmente ao PAREI das 11:23. A exceção de teto é válida exclusivamente para ga4 e gb2. (`app/docs/RELATO.md:2`, `app/docs/CORTES.md:927-928,931`)

### 1. ga4

Confere. A PK 72 deve aparecer uma única vez em 21/11, conforme o julgamento registrado. Os 88 segundos superam o piso de 60 segundos. Preservam-se os demais selos de C2/C3, conforme L-002, L-085 e L-110. (`app/docs/RELATO.md:1420,1428`, `app/ponto/turnos.py:124-138,3105-3114`, `app/ponto/management/commands/detectar_par_relampago.py:13`, `app/docs/LEIS.md:60,119,138`)

### 2. gb2 — classificação conferida

| Família | Classificação | Evidência |
|---|---|---|
| calculador_regras | FORMA | `app/ponto/tests/test_calculador_regras.py:171,187` |
| o140_furo_lavrado | FORMA | `app/ponto/tests/test_o140_furo_lavrado.py:81,97,107,157,160,171,175` |
| porta_do_export | FORMA | `app/folha/tests/test_porta_do_export.py:502-512` |
| feriado_um_juiz | FORMA | `app/ponto/tests/test_feriado_um_juiz.py:916-934` |
| ramo2b_c2u_export | ASSERÇÃO | `app/ponto/tests/test_ramo2b_c2u_export.py:22-34` |

**4 FORMA + 1 ASSERÇÃO**, conforme x_2 e o registro das 11:23. (`app/docs/RELATO.md:1428`)

### 3. Trava do gb2

Confere. A proibição de dia desconhecido reter TXT ou derrubar mensal está expressa no MOTOR-14-VOLTA, que mantém as demais condições do DIA-POR-CLASSE. O texto integral deste último está [nao verificado]. (`app/docs/CORTES.md:928`)

A necessidade da trava é demonstrável pelo código. A testemunha de HE chama `_dia_de` e sua eventual recusa pode alcançar `medir`. Uma exceção na lavratura motor provoca rollback da transação que inclui o mensal. (`app/folha/porta_export.py:346,586-591`, `app/ponto/services/fechamento.py:1100-1105,1487-1491`)

Para certificar o gb2, medir os três contadores exigidos pelo aval nas competências 11 e 12, empresas 2, 3 e 4. Mensais derrubados e pessoas retiradas do TXT devem ser zero. Resultados da sombra [nao verificado].

### 4. Correções de redacão e contagem

- Especificar **cinco famílias de fixtures**, das quais quatro exigem adequação do insumo e uma exige correção da expectativa. (`app/docs/RELATO.md:1428`)
- Distinguir os cinco arquivos de produção do gb dos três sítios J cuja baixa foi projetada para esse grupo. (`app/docs/RELATO.md:1272,1377`)
- Atualizar as referências do RELATO em x_2: 1180 → 1183, 1285 → 1287, 1334 → 1337, 1365 → 1368 e 1374 → 1377. (`app/docs/RELATO.md:1183,1287,1337,1368,1377`)
- Os cinco chamadores diretos de D2 do gb2 conferem. A sexta referência corresponde à adequação de um mock. (`app/ponto/tests/test_e4b_c5_sem_banco.py:1246-1248`)

### 5. Destino

Registrar o aval, manter gd e cl1 seguindo e respeitar a vez da NOTURNO e da INTERVALO. Se ga4 ou gb2 esgotarem a última volta, aplicar o item (4) e nomear o saldo J. (`app/docs/RELATO.md:1-2`, `app/docs/CORTES.md:927-928`)

Certificação das cópias, mutantes, DIFF, opus final, pouso e J efetivo permanecem [nao verificado]. [nao verificado]

## 21/12 11:30 · sessao 47fbe38d1972 · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: achado | proximo: executar DIFF na sombra das comps 11 e 12 e conferir N12 | onde: app/ponto/motor_calculo_v2.py:1338

O blob do motor da cópia é `2c6116374cc5e590b5617481d1837c72bf5a8237`, correspondente à base do delta x_1. A sonda reconstrói o motor e5c integralmente em memória mediante o patch embutido e exige o hash de destino `61ac2eb96`. `x_1_delta_motor_e5.patch:3`

A pontualidade diária é capturada dentro da apuração mensal, inclusive após o crédito de atraso no próprio dia. `app/ponto/services/fechamento.py:1164-1165,1265-1271`

O veredito considera alterações individuais nas duas competências e o bloqueante sintético N12. A contagem `pessoas_outras` considera exclusivamente PKs da sombra, sem duplicar pessoas presentes nas duas competências. A execução e os resultados estão [nao verificado].

```python
import datetime as dt
import hashlib
import inspect
import json
import logging
import re
import sys

from collections import defaultdict
from contextlib import contextmanager, redirect_stdout, redirect_stderr
from decimal import Decimal
from pathlib import Path
from types import ModuleType

sys.dont_write_bytecode = True

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from escala.models import TipoEscala
from folha.export import (
    _rubricas_map,
    datas_falta,
    eventos_do_fechamento_da_competencia,
)
from ponto import motor_calculo_v2 as motor
from ponto.services import fechamento as servico
from ponto.services.credito_parcial import abater_no_proprio_dia
from ponto.services.dia_pago import _dia_de


ANO = 2026
MESES = (11, 12)
BASE = "2c6116374cc5e590b5617481d1837c72bf5a8237"
ALVO = "61ac2eb96"

# x_1_delta_motor_e5.patch, integral.
DELTA = r"""@@ -236,8 +236,9 @@ class PeriodoCalculo:
     # meia-noite, a cauda DEPOIS do marco de saida CONTA no trabalhado e no noturno -- ela ja esta DENTRO de
     # `minutos_trabalhados` -- e a L-097 so CLASSIFICA a HE dela. A base do excedente e da dobra e o trecho
     # ate o marco, liquido da pausa nesse trecho. Com os dois campos em `None`, a base e `minutos_trabalhados`.
-    # `MotorBase._escrever_base_da_he` grava minutos e instante juntos. O leitor dos minutos e
-    # `_trabalhado_da_base_da_he`. O oraculo recorta os segmentos pelo instante em `segmentos_do_motor`.
+    # V2 (CORTES.md:766): a entrada também pode ser recuperada. `entrada_da_base_da_he` conserva
+    # o marco de entrada nesse caso. `_escrever_base_da_he` grava a medida e as pontas juntas;
+    # `_trabalhado_da_base_da_he` lê a medida e `segmentos_do_motor` lê as pontas.
     # Historia da retirada do ganho noturno: docs/LAPIDES.md#lap-74 (L-111).
     minutos_base_da_he: Optional[float] = None
     saida_da_base_da_he: Optional[datetime.datetime] = None
@@ -260,10 +261,12 @@ class PeriodoCalculo:
     # col81 25/09, 59,8 min numa jornada de 5h20.
     intra_descontada: float = 0.0
     alertas: List[str] = field(default_factory=list)
+    entrada_da_base_da_he: Optional[datetime.datetime] = None

     def __post_init__(self):
-        # L-007: o construtor valida os dois campos pela porta de escrita.
-        MotorBase._escrever_base_da_he(self, self.minutos_base_da_he, self.saida_da_base_da_he)
+        # L-007: o construtor valida a base da HE pela porta de escrita.
+        MotorBase._escrever_base_da_he(self, self.minutos_base_da_he, self.saida_da_base_da_he,
+                                     self.entrada_da_base_da_he)

     @property
     def horas_trabalhadas(self) -> float:
@@ -1137,7 +1140,8 @@ class MotorBase:
         # leitores da base (`_trabalhado_da_base_da_he`, `segmentos_do_motor`): campo ausente = par sem cauda.
         _fim_base = getattr(periodo, 'saida_da_base_da_he', None)
         not_50, not_100 = he_noturna(
-            entrada=periodo.entrada, saida=periodo.saida if _fim_base is None else _fim_base,
+            entrada=getattr(periodo, 'entrada_da_base_da_he', None) or periodo.entrada,
+            saida=periodo.saida if _fim_base is None else _fim_base,
             extra_50_min=periodo.minutos_extra_50, extra_100_min=periodo.minutos_extra_100,
             prorrogacao=self.prorrogacao_noturna_pos5h,
             intervalos=periodo.intervalos_do_motor)
@@ -1656,10 +1660,14 @@ class MotorBase:
         periodo.minutos_fora_janela = float(periodo.minutos_fora_janela or 0) + _m
         # RAMO2-B c2: a base da HE volta a `None` (= le o trabalhado, que agora e zero), nunca fica com o numero velho.
         self._escrever_base_da_he(periodo, None, None)
-        for _f in ('minutos_trabalhados', 'minutos_noturnos_relogio',
-                   'minutos_noturnos_legais', 'minutos_extra',
+        # NOTURNO-FOLGA-E-ENTRADA-1712-1505 (CORTES.md:755): a FT deve o adicional
+        # já medido, seja a HE pendente ou recusada. Feriado isolado conserva o bloqueio.
+        _zerar: tuple[str, ...] = ('minutos_trabalhados', 'minutos_extra',
                    'minutos_extra_50', 'minutos_extra_100', 'minutos_extra_100_feriado', 'minutos_extra_50_noturna',
-                   'minutos_extra_100_noturna', 'minutos_intrajornada_indenizada'):
+                   'minutos_extra_100_noturna', 'minutos_intrajornada_indenizada')
+        if not _por_folga:
+            _zerar += ('minutos_noturnos_relogio', 'minutos_noturnos_legais')
+        for _f in _zerar:
             setattr(periodo, _f, 0.0)
         # A TESTEMUNHA LE O MESMO PAR (L-099, LEI-AKITA 2): o oraculo (`alimentacao.py::segmentos_do_motor`) monta os
         # segmentos de `efetivo_entrada/efetivo_saida`, nao de `minutos_*` -- MEDIDO na sombra: ele pagava o dia que
@@ -1941,16 +1949,20 @@ class MotorBase:
         if _passou_teto:
             self._acusa_cadastro_x_realidade(
                 j['dia'], 'saida fora da janela de HE', saida, j['hf'], fora)
-        from escala.servico_jornada import turno_cruza_meia_noite
-        if (com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
-                and turno_cruza_meia_noite(j['hi'], j['hf'])):
+        if self._pontas_do_turno_que_cruza_no_trabalhado(j, com_base_da_he):
             return saida, 0.0, marco
         return marco, fora, marco

-    def _janela_do_par(self, entrada, saida=None, *, com_base_da_he=False):
+    def _pontas_do_turno_que_cruza_no_trabalhado(self, janela, com_base_da_he):
+        from escala.servico_jornada import turno_cruza_meia_noite
+        return (com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
+                and turno_cruza_meia_noite(janela['hi'], janela['hf']))
+
+    def _janela_do_par(self, entrada, saida=None, *, com_base_da_he=False, com_entrada_da_base=False):
         """As DUAS pontas que contam, com UMA leitura de cadastro e UM julgamento da L-084. -> (e, s, fe, fs)

-        Com `com_base_da_he=True` -> (e, s, fe, fs, s_he). A ARIDADE e decidida SO pela opcao (RAMO2-B c2x): o
+        Com `com_base_da_he=True` -> (e, s, fe, fs, s_he). Com `com_entrada_da_base=True`,
+        acrescenta-se e_he (V2, CORTES.md:766). A ARIDADE e decidida SO pela opcao (RAMO2-B c2x): o
         chamador que nao pede (o Partido, com o corpo do main) recebe os quatro valores do main e a saida no marco.
         `s_he` e ate onde a base da HE le (RAMO2-B, `_saida_efetiva`): `== s` fora do turno que cruza com cauda; no
         que cruza, o marco -- e a cauda so entra com a opcao E a flag `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO` da
@@ -1963,33 +1975,42 @@ class MotorBase:
         que o corte de 28/09 18:5x pediu para poder decidir.
         """
         j = self._janela_do_dia(entrada, saida)
-        e, fe = self._entrada_efetiva(entrada, saida, _j=j)
+        e_he, fe = self._entrada_efetiva(entrada, saida, _j=j)
+        e = e_he
+        # V2: a mesma autorização da cauda alcança a entrada; a base conserva o recorte.
+        if fe and self._pontas_do_turno_que_cruza_no_trabalhado(j, com_base_da_he):
+            e, fe = entrada, 0.0
         s, fs, s_he = self._saida_efetiva(entrada, saida, _j=j, com_base_da_he=com_base_da_he)
         if not com_base_da_he:
             return e, s, fe, fs
         if s is not None and s_he != s:
             # o marco fica DENTRO do par efetivo: par todo depois do marco = base vazia (`s_he = e`), todo cauda.
             s_he = min(max(s_he, e), s)
+        if com_entrada_da_base:
+            return e, s, fe, fs, s_he, e_he
         return e, s, fe, fs, s_he

     @staticmethod
-    def _escrever_base_da_he(periodo, base_min, saida_da_base):
-        """Porta unica dos minutos e do instante da base da HE (LEI-AKITA 7).
+    def _escrever_base_da_he(periodo, base_min, saida_da_base, entrada_da_base=None):
+        """Porta única da medida e das pontas da base da HE (LEI-AKITA 7).

-        Os dois ficam em `None` no par sem cauda. Ambos sao preenchidos para o par com cauda.
-        A porta rejeita com `ValueError` um campo isolado antes de gravar.
+        Medida e saída são preenchidas juntas quando a base difere do par integral. A entrada
+        é preenchida quando difere da entrada efetiva. A porta rejeita campos isolados.
         """
-        if (base_min is None) != (saida_da_base is None):
+        if (base_min is None) != (saida_da_base is None) or (base_min is None and entrada_da_base is not None):
             raise ValueError('base da HE: minutos e instante vao juntos, recebido %r' % ((base_min, saida_da_base),))
         periodo.minutos_base_da_he = None if base_min is None else float(base_min)
         periodo.saida_da_base_da_he = saida_da_base
+        periodo.entrada_da_base_da_he = entrada_da_base

-    def _gravar_base_da_he(self, periodo, base_min, s, s_he):
-        """Entrega a porta a medida liquida do chamador e o marco do par com cauda."""
-        if s_he is None or s_he == s:
+    def _gravar_base_da_he(self, periodo, base_min, e, s, e_he, s_he):
+        """Carimba a base líquida e as pontas recortadas, inclusive quando só a entrada foi recuperada."""
+        if s_he is None or (s_he == s and e_he == e):
             self._escrever_base_da_he(periodo, None, None)
             return
-        self._escrever_base_da_he(periodo, base_min, s_he)
+        # Par inteiro antes do marco: a base é vazia, ancorada dentro do par efetivo.
+        entrada_da_base = min(e_he, s_he) if e_he != e else None
+        self._escrever_base_da_he(periodo, base_min, s_he, entrada_da_base)

     def _escrever_dobra_do_dia(self, periodos):
         """Grava a dobra do feriado nos pares de UM dia, sem o suprimido. -> minutos de HE 100 do dia
@@ -2657,6 +2678,7 @@ class MotorBase:
         self._dia_turno_juiz_calc = _dia_turno_juiz
         self._l084_do_dia_acusado = set()
         _dia_jornada_por_periodo = {}
+        _ft_bloqueadas_vistas: set[tuple] = set()
         for entrada, saida in periodos:
             entrada_local = localizar(entrada)
             _par = (entrada_local, localizar(saida))
@@ -2739,10 +2761,19 @@ class MotorBase:
             # `localizar(entrada)`, e e por essa chave que a janela pergunta -- assim `data_jornada` (cauda
             # herdada da 29/07, turno que cruza a meia-noite) nao se reconstroi num segundo lugar.
             self._folga_do_par[localizar(entrada)] = bool(folga_do_vinculo or folga_pelo_dia)
+            # RELATO.md:13125, col200 30/10: o mesmo par cru na mesma jornada só paga uma FT.
+            # O portão alcança a parcela cujo noturno foi preservado pelo bloqueio da L-097.
+            chave_ft = (data_jornada, _par)
+            if self._folga_do_par[entrada_local] and chave_ft in _ft_bloqueadas_vistas:
+                continue
             periodo = self.calcular_periodo(
                 entrada, saida, intervalos_por_entrada.get(entrada, ()), dia_jornada=data_jornada)
             _dia_jornada_por_periodo[id(periodo)] = data_jornada
             self._dia_sem_previsto_fora_da_janela(data_jornada, entrada, periodo)
+            if (self._folga_do_par[entrada_local] and saida is not None
+                    and periodo.efetivo_entrada == periodo.efetivo_saida
+                    and periodo.minutos_noturnos_legais > 0):
+                _ft_bloqueadas_vistas.add(chave_ft)

             # CELULA F1 sitio 1 (14/09): o dia e de folga pelo VINCULO -- quem responde e
             # EscalaColaborador.eh_dia_trabalho (a celula do dia; sem celula, a fase declarada
@@ -3050,30 +3081,30 @@ class Motor12x36(MotorBase):
         # JANELA DE HE, AS DUAS PONTAS (L-097 + BLOQUEIO TOTAL, aval Ronald 30/09 15:1x): a entrada que
         # CONTA pode ser o MARCO de entrada e a saida que CONTA pode ser o MARCO de saida -- e ai duracao,
         # noturnas, excedente e pontualidade seguem sozinhos, sem um segundo lugar onde descontar nada.
-        e, s, _min_fora_janela, _min_fora_saida, _s_he = self._janela_do_par(
-            localizar(entrada), localizar(saida), com_base_da_he=True)
-        # RAMO2-B: a cauda do turno que cruza conta no trabalhado e no noturno (`s` e a batida); a base da HE --
-        # excedente, dobra -- e o trecho ate o marco `_s_he`, MEDIDO (c2), e a pausa sai da metade onde ela cai.
-        duracao = (_s_he - e).total_seconds() / 60
+        e, s, _min_fora_janela, _min_fora_saida, _s_he, _e_he = self._janela_do_par(
+            localizar(entrada), localizar(saida), com_base_da_he=True, com_entrada_da_base=True)
+        # V2 (CORTES.md:766): as duas pontas podem contar no trabalhado e no noturno. Excedente,
+        # dobra e intervalo indenizado leem o trecho recortado da base da HE.
+        duracao = (_s_he - _e_he).total_seconds() / 60
         _liq = (s - e).total_seconds() / 60    # o trabalhado INTEGRAL, com a cauda -- medido, nunca base + cauda
-        # O272: o intervalo conta so a parte dentro da janela -- UM recorte, antes do carimbo,
-        # para que soma, carimbo e noturno leiam o MESMO par.
-        intervalos = self._intervalos_na_janela(e, s, intervalos)
+        # O272 e V2 (CORTES.md:766): a pausa conserva o recorte anterior à recuperação da entrada.
+        # O mesmo recorte alimenta desconto, carimbo, noturno e releitura.
+        intervalos = self._intervalos_na_janela(_e_he, s, intervalos)
         self._carimbar_segmento(periodo, e, s, intervalos)
-        _itv_base = intervalos if _s_he == s else self._intervalos_na_janela(e, _s_he, intervalos)
+        _base_integral = _e_he == e and _s_he == s
+        _itv_base = intervalos if _base_integral else self._intervalos_na_janela(_e_he, _s_he, intervalos)
         # Intrajornada — se turno > 6h (360min), obrigatória
-        # RAMO2-B c2m (L-032 + L-097 emenda (b)): o gatilho que tira a pausa julgada do trabalhado e o par INTEGRAL
-        # `_liq` -- com a cauda --, e a pausa sai da metade onde cai: a da base tambem da base. Sem cauda `_liq` e
-        # `duracao` sao o mesmo numero e nada se move; com cauda curta a base de 350 nao esconde a pausa da cauda.
-        if _liq > 360:
+        # RAMO2-B c2m (L-032 + L-097 emenda (b)) + V2: o gatilho inclui a cauda, desde a entrada
+        # da base. A entrada recuperada aumenta o trabalhado e o noturno, sem acionar o desconto.
+        if (s - _e_he).total_seconds() / 60 > 360:
             # Art.71 §4 CLT (pos Reforma 13.467/2017): indeniza somente
             # o periodo suprimido da intrajornada minima.
             # Fix 16/05/2026: calcula intra real e indeniza so o que faltou.
             intra_real = self._intra_real(intervalos)
-            _intra_base = intra_real if _s_he == s else self._intra_real(_itv_base)
+            _intra_base = intra_real if _base_integral else self._intra_real(_itv_base)
             suprimido = 0
             if duracao > 360:   # o minimo do Art.71 se mede na BASE (c2f); sem cauda, base == integral
-                _minimo = self._intra_minima(e, duracao)
+                _minimo = self._intra_minima(_e_he, duracao)
                 # RAMO2-B c2f (aval RAMO2-B-C2-RESPOSTA-PAUSA-2611-1600, L-032 + L-031 + L-097 emendada): o gozo que
                 # abate o minimo do Art.71 e a pausa DENTRO da base; a pausa da cauda nao e o intervalo, so reduz o
                 # trabalhado.
@@ -3091,7 +3122,7 @@ class Motor12x36(MotorBase):
                 )
                 periodo.minutos_intrajornada_indenizada = suprimido
         periodo.minutos_trabalhados = max(0, _liq)
-        self._gravar_base_da_he(periodo, max(0, duracao), s, _s_he)
+        self._gravar_base_da_he(periodo, max(0, duracao), e, s, _e_he, _s_he)
         # o minuto que a janela tirou nao desaparece: ele viaja para o teto da L-093
         periodo.minutos_fora_janela = float(_min_fora_janela or 0) + float(_min_fora_saida or 0)
         # Noturnas
@@ -3143,12 +3174,12 @@ class Motor12x36(MotorBase):
             # outra regra: e a recusa de declarar hora extra sem saber qual era a jornada. O contrario
             # (limite 0) transformaria o dia inteiro em HE por falta de cadastro, que e o erro mais
             # caro possivel para quem recebe.
-            _prev_dia = self._jornada_do_dia(e)
+            _prev_dia = self._jornada_do_dia(_e_he)
             if not _prev_dia:
                 self._dias_sem_previsto += 1
             # BUG-HE-INTRA-DOBRADA: o previsto do juiz e LIQUIDO; o suprimido indenizado entra no
             # limite, senao a mesma hora sai como HE e como intra.
-            extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], e)
+            extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], _e_he)
                                if _prev_dia else duracao)
             # A6-CURA / bug A (aval Ronald 19/09): Art. 58 par.1 CLT + Sumula 366 tambem no 12x36 -- variacao de ate
             # 10 min no dia nao e extraordinaria; passou do teto, conta INTEGRAL. Mesmo teto (TOLERANCIA_HE_MIN_DIA) que o [nao verificado]
@@ -3506,11 +3537,11 @@ class MotorComercial(MotorBase):
         # JANELA DE HE, AS DUAS PONTAS (L-097 + BLOQUEIO TOTAL, aval Ronald 30/09 15:1x): a entrada que
         # CONTA pode ser o MARCO de entrada e a saida que CONTA pode ser o MARCO de saida -- e ai duracao,
         # noturnas, excedente e pontualidade seguem sozinhos, sem um segundo lugar onde descontar nada.
-        e, s, _min_fora_janela, _min_fora_saida, _s_he = self._janela_do_par(
-            localizar(entrada), localizar(saida), com_base_da_he=True)
-        # RAMO2-B: a cauda do turno que cruza conta no trabalhado e no noturno (`s` e a batida); a base da HE --
-        # trecho ate o marco `_s_he`, MEDIDO (c2), e a pausa sai da metade onde ela cai.
-        duracao = (_s_he - e).total_seconds() / 60
+        e, s, _min_fora_janela, _min_fora_saida, _s_he, _e_he = self._janela_do_par(
+            localizar(entrada), localizar(saida), com_base_da_he=True, com_entrada_da_base=True)
+        # V2 (CORTES.md:766): as duas pontas podem contar no trabalhado e no noturno. Excedente,
+        # dobra e intervalo indenizado leem o trecho recortado da base da HE.
+        duracao = (_s_he - _e_he).total_seconds() / 60
         _liq = (s - e).total_seconds() / 60    # o trabalhado INTEGRAL, com a cauda -- medido, nunca base + cauda
         # desconta intrajornada registrada
         # BUG 100 (09/09) -- ARMADILHA DA TROCA. O guard era
@@ -3520,24 +3551,25 @@ class MotorComercial(MotorBase):
         # exatamente no caso que a Sumula 437 existe para punir -- quem nao
         # gozou intervalo NENHUM. A pergunta nunca foi "ha batidas?": e'
         # "a jornada passou de 4h?". [nao verificado]
-        # O272: o intervalo conta so a parte dentro da janela -- UM recorte, antes do carimbo,
-        # para que soma, carimbo e noturno leiam o MESMO par.
-        intervalos = self._intervalos_na_janela(e, s, intervalos)
+        # O272 e V2 (CORTES.md:766): a pausa conserva o recorte anterior à recuperação da entrada.
+        # O mesmo recorte alimenta desconto, carimbo, noturno e releitura.
+        intervalos = self._intervalos_na_janela(_e_he, s, intervalos)
  

[truncado em 20000 de 46304 caracteres]

## 21/12 11:28 · sessao 506e0f54f830 · LOTE-CONHECE-A-IRMA · construtor · origem=Code

RESUMO: verde | proximo: Code executar HTTP, módulos completos, Ruff e conferir mutante | onde: app/chamados/services/materializacao.py:151

**Cura entregue.** A identidade compartilhada exige instantes distintos, inclusive quando os tipos são complementares. A irmã S às 13h mantém a volta E às 13h em B. (`materializacao.py:140–151,251–252`, `validacao.py:1388–1391`)

### RED na base

Base `76c601c8a3ba254611109ec3fb99a72f362352ad`.

Comando executado antes da cura, carregando a classe de testes em memória através da AST, sem banco. [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
import ast
import datetime
import unittest
from pathlib import Path
from types import SimpleNamespace
from unittest.mock import patch

arquivo = 'chamados/tests/test_fila_validar_lote.py'
arvore = ast.parse(Path(arquivo).read_text())
classe = next(n for n in arvore.body
              if isinstance(n, ast.ClassDef)
              and n.name == 'LoteIrmaMemoriaTest')
ambiente = dict(
    __name__='chamados.tests.test_fila_validar_lote',
    datetime=datetime, MemoryTestCase=unittest.TestCase,
    SimpleNamespace=SimpleNamespace, patch=patch,
    DatabaseError=type('DatabaseError', (Exception,), {}),
)
exec(compile(ast.Module(body=[classe], type_ignores=[]),
             arquivo, 'exec'), ambiente)
suite = unittest.TestSuite([ [nao verificado]
    ambiente[classe.name]('test_RED_lote_recusa_irma_no_instante_do_plantio')
])
raise SystemExit(not unittest.TextTestRunner(verbosity=2).run(suite).wasSuccessful()) [nao verificado]
PY
```

Saída relevante do RED (`test_fila_validar_lote.py:212`):

```text
AssertionError: Expected 'mock' to not have been called.
Called 1 times.

Ran 1 test
FAILED (failures=1)
```

### Controle e mutante

- **Controle:** 7 testes em memória, todos verdes. [nao verificado]
- **Mutante:** uma falha, precisamente no RED novo. Os outros seis testes permaneceram verdes. (`test_fila_validar_lote.py:78,115,125,139,191,216`, `test_bug_par_projetado.py:56`) [nao verificado]

Mutante reproduzível em `materializacao.py:150–151`:

```diff
-            and (tipos is None or set(tipos) == {'S', 'E'})
-            and (instantes is None or instantes[0] != instantes[1]))
+            and (tipos is None or set(tipos) == {'S', 'E'}))
```

O teste HTTP está escrito em `test_fila_validar_lote.py:577–594`. Sua execução, os módulos Django completos e o Ruff estão pendentes [nao verificado]. O ambiente não dispõe de `django.contrib` nem de Ruff. [nao verificado]

### LEI-AKITA

LEI-AKITA: origem=app/chamados/services/validacao.py:1388+app/chamados/services/materializacao.py:140, testemunha=app/ponto/registro_batida.py:199–201, RED=app/chamados/tests/test_fila_validar_lote.py:191,577, quem-mais-le=validacao.py:1224,1245,1441+views_cobrar.py:306,371,384+core/views_ia.py:140+api/views_mensageria.py:560+materializacao.py:168,251, juizes novos=0, padrao=juiz unico (GLOSSARIO.md:12).

**Handback:** três arquivos modificados, `git diff --check` verde. O HEAD permanece na base por força da proibição de commit do wrapper. A homologação cabe ao Code e ao Opus. [nao verificado]

## 21/12 11:27 · sessao 7eb35ecfd283 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: limpo | bloqueia 0 | fila 0 | proximo: opus final | onde: app/folha/export.py:519

### 1. Autoridade única e baixa da dívida

**Reclassificação honesta.** A implementação distingue corretamente as duas perguntas.

- Presença física em férias pela data local da batida apurável, recortada pela competência. (`app/folha/export.py:509-521`)
- Dia do turno pelo mapa de PKs de `dia_das_batidas`, cuja carga usa `batidas_apuraveis`. (`app/folha/export.py:529-530`, `app/ponto/turnos.py:3050-3054`, `app/ponto/turnos.py:3158`)

A baixa de **30 para 29 J** corresponde à reclassificação de um único sítio. O contrato continua fiscalizando sua identidade e a catraca lexical mantém sua ocorrência B1. (`app/ponto/tests/test_contract_no_batida_date.py:244,409,431-437`, `app/core/tests/test_medida_turno_do_par.py:272,521-553`)

### 2. Testemunhas e mutantes

As testemunhas executam o classificador que efetivamente decide a entrada no TXT e a montagem das portas do Retrato, com fontes sintéticas e resposta do juiz injetada. (`app/folha/tests/test_ferias_com_batida.py:156-216`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-92`, `app/folha/export.py:828-845`)

| Mutante | Motivo da morte |
|---|---|
| M_turno | Perde a retenção pela presença física do dia 07/11 e na competência de dezembro. `test_retrato_portas_ferias_com_batida.py:82`, `test_ferias_com_batida.py:214` |
| M_cruas | Retém indevidamente a saída retratada. `test_ferias_com_batida.py:197-204` |
| M_recorte | Inclui as duas datas físicas em cada competência. `test_ferias_com_batida.py:211-215` |
| M_mapa | Publica a data civil como dia do turno, contrariando a asserção do endereço julgado. `test_ferias_com_batida.py:216`, `test_retrato_portas_ferias_com_batida.py:84` |
| M_date | A entrada local de 20/11 às 23h50 passa para 21/11 em UTC, perdendo a retenção em novembro. `test_ferias_com_batida.py:132-137,214`, `app/config/settings/base.py:94-96` |

Os cinco vermelhos registrados são coerentes com essas falhas. O ponto exato de cada asserção falhada e a identidade textual dos mutantes executados [nao verificado]. (`x_4_placar.txt:2-6`)

O RED por M_turno satisfaz o caso adversarial previsto em D7, diante da implementação já correta descrita em D8. (`x_4_placar.txt:2`, `app/folha/export.py:517-530`)

### 3. Afrouxamento e regressão

Nenhuma asserção anterior foi afrouxada no diff fornecido. Os controles existentes permanecem e os novos exigem status, motivo, datas civis, dias julgados e destinos das portas. (`app/folha/tests/test_ferias_com_batida.py:79-111,197-216`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-92`)

- Controle N: 753 testes, OK. (`x_4_placar.txt:1`) [nao verificado]
- Volta: 21.160 testes, zero vermelhos, zero fora da catraca, Ruff zero. (`x_5_volta.txt:1`) [nao verificado]

### 4. Dinheiro, competência exportada e gravação

O diff de produção altera exclusivamente comentários. A decisão de retenção, a seleção da competência e a publicação dos dias conservam a mesma lógica. Nenhuma alteração econômica ou de gravação decorre desse diff. (`app/folha/export.py:501-533,1001-1012`)

Impacto medido nas competências 10/11/12, identidade Git independente da cópia e opus final [nao verificado].

**Veredito:** nenhum achado bloqueante pelo PRINCÍPIO. Segue ao opus final, obrigatório pelo rito de mão única. (`CLAUDE.md:159-174`)

## 21/12 11:25 · sessao afbc67d73502 · PORTA-MEDE-A-QUE-VAI-SAIR · leitura · origem=Code

RESUMO: achado | proximo: RED em banco de teste | onde: app/folha/views.py:162

# 1. CENSO

## Voltas de `gerar_dominio_txt`

São **10 retornos explícitos**, sendo seis por `resposta_acao`, dois redirects diretos e duas respostas HTTP próprias. (`app/folha/views.py:127-320`)

| Situação | Retorno | Empresa, mês e ano levados hoje |
|---|---|---|
| Sem permissão | `app/folha/views.py:129` | Dashboard, sem parâmetros. |
| Método diferente de POST | `app/folha/views.py:131` | Exportar, sem parâmetros. |
| Entrada inválida | `app/folha/views.py:142-143` | Exportar, sem parâmetros. |
| Porta recusou ou disparou conferência | `app/folha/views.py:162` | Exportar, sem parâmetros. **Defeito de origem.** |
| Integração Domínio inválida | `app/folha/views.py:171` | Exportar, sem parâmetros. |
| Nenhum fechamento calculado | `app/folha/views.py:196` | Empresa e competência na mensagem, ausentes da URL. |
| Todos retidos por HE | `app/folha/views.py:271-274` | HTML com lista e link de retorno à exportação sem parâmetros. |
| Nenhum evento a exportar | `app/folha/views.py:275` | Exportar, sem parâmetros. |
| Layout inválido | `app/folha/views.py:281` | Exportar, sem parâmetros. |
| TXT gerado | `app/folha/views.py:320` | Download com nome canônico da empresa e competência, registro da tripla e eventuais avisos por cookie. (`app/folha/export.py:534-548`, `app/folha/views.py:298-319`) |

Nas seis chamadas de `resposta_acao`, um POST comum recebe redirect 302 com mensagem. Um POST HTMX recebe 204 com `HX-Trigger` de toast. Nenhuma delas transporta explicitamente o recorte para uma nova leitura da tela. (`app/core/respostas.py:167-178`)

Há ainda duas saídas implícitas a considerar no RED adversarial, a autenticação obrigatória e o 404 por empresa inexistente. (`app/folha/views.py:125`, `app/folha/views.py:145`)

A perda do recorte está demonstrada pelo código. `_seletores_folha` lê empresa, mês e ano do GET. Sem empresa selecionada válida, toma mês e ano do calendário. (`app/folha/views.py:88-113`)

## As duas telas

| Tela | Entrada e POST atual |
|---|---|
| Folha de Pagamento | `app/templates/folha/index.html:87` contém o formulário POST direto. O botão tem rótulo fixo `Gerar TXT` em `app/templates/folha/index.html:132-135`. |
| Exportar Domínio | `app/templates/folha/exportar.html:30-57` carrega a prévia por HTMX. O formulário POST é produzido por `app/folha/views.py:464-472`, com os três campos ocultos e rótulo fixo de geração. |

O índice também recebe o formulário da prévia, portanto pode apresentar dois botões de geração. (`app/templates/folha/index.html:86-99`, `app/folha/views.py:464-472`)

Ambas já sabem restaurar o recorte vindo do GET e carregar automaticamente a prévia quando existe empresa selecionada. (`app/folha/views.py:122`, `app/folha/views.py:490-493`, `app/templates/folha/index.html:97`, `app/templates/folha/exportar.html:30`)

## Autoridade e atualização automática

**O leitor de estado já existe.** (`app/folha/urls.py:25`)

- Modelo `MetricaSnapshot`, identificado por `chave`, `escopo`, `escopo_id` e `data_ref`, com `valor` e `detalhe` JSON. (`app/inteligencia/models.py:81-105`)
- Pedido `porta_export_pedido:AAAA-MM`, com `detalhe.estado` e `detalhe.tentativa`. Carimbo `porta_export_leitores:AAAA-MM`, com resultado em `valor` e identidade da tentativa. (`app/folha/porta_export.py:18`, `app/folha/porta_export.py:924`, `app/folha/porta_export.py:938-946`, `app/folha/porta_export.py:1095-1111`, `app/folha/porta_export.py:795-800`)
- Autoridade `estado_da_porta(empresa, mes, ano)`, que devolve `codigo`, `carimbo` e `pedido`. Os estados publicados são `sem_medicao`, `em_conferencia`, `falha`, `divergente` e `pronta`. (`app/folha/porta_export.py:1367-1407`)
- `abrir_a_porta` consulta essa autoridade, dispara a conferência quando cabível e devolve a resposta de `conferir`. (`app/folha/porta_export.py:1448-1462`)
- A prévia já inclui `bloco_do_estado`, que consulta a mesma autoridade. (`app/folha/views.py:397-398`, `app/folha/porta_export.py:1420-1433`)
- A rota GET `folha:estado_da_porta` já devolve esse bloco com a tripla informada. O template atual faz polling a cada cinco segundos enquanto em conferência. (`app/folha/views.py:323-337`, `app/templates/folha/_estado_da_porta.html:1`)

A lacuna é atualizar também o botão quando a autoridade muda de estado. Hoje o polling substitui somente o bloco informativo, enquanto os botões permanecem com seus rótulos fixos. (`app/templates/folha/_estado_da_porta.html:1`, `app/templates/folha/index.html:134`, `app/folha/views.py:471`)

## Testes existentes que leem as voltas [nao verificado]

| Volta ou contrato | Testes existentes | [nao verificado]
|---|---|
| Entrada inválida | `app/folha/tests/test_post_sanitizado_folha.py:19-26` — mês inválido, ausência de dados e empresa inválida, exigindo ausência de 5xx. |
| Conferência disparada | `app/folha/tests/test_porta_sem_beco.py:69-90` — argumentos do job, estado e mensagem. |
| Recusa enquanto conferindo | `app/folha/tests/test_porta_sem_beco.py:92-97`, `app/folha/tests/test_porta_sem_beco.py:278-284` — 302, ausência de attachment e de exportação. |
| Recusa sob trava concorrente | `app/ponto/tests/test_revisar_par_relampago.py:460-464` — 302, mensagem e ausência de exportação. |
| Nenhum evento/código fora do catálogo | `app/folha/tests/test_integracao.py:154-171` — ausência do código indevido no `HX-Trigger`. |
| Todos retidos por HE | `app/folha/tests/test_he_retem_so_o_colab.py:312-322` — mensagem, lista, link para decidir HE e ausência de TXT. |
| Segundo clique gera | `app/folha/tests/test_porta_sem_beco.py:385-404` — primeiro POST, execução do job, segundo POST com attachment. Usa competência 05/2026. |
| Geração válida | `app/folha/tests/test_integracao.py:211-228`, `app/folha/tests/test_integracao.py:289-293`, `app/folha/tests/test_he_retem_so_o_colab.py:137-147`. |
| Conteúdo e attachment | `app/folha/tests/test_inventario_folha.py:121-130`, `app/folha/tests/test_sm1_monster_export.py:136-139`, `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:175-185`. |

Cobertura específica da tela já disponível:

- Cinco estados e horário real da conclusão, prévia contendo polling, GET sem escrita e encerramento do polling ao concluir. (`app/folha/tests/test_porta_estado_na_tela.py:33-89`)
- Seleção restaurada e trio do formulário POST. (`app/folha/tests/test_volta_do_fechamento.py:111-147`, `app/folha/tests/test_volta_do_fechamento.py:196-217`)
- Chegada às duas telas, recorte, formulário e respostas atrasadas de HTMX, com infraestrutura Chromium. (`app/folha/tests/test_fechamento_para_folha.py:58-124`, `app/folha/tests/test_fechamento_para_folha.py:136-205`, `app/folha/tests/test_fechamento_para_folha.py:324-379`)

Testes específicos do destino das recusas por integração, ausência de fechamento e layout, assim como o percurso completo do caso de origem pelas duas telas, [nao verificado]. [nao verificado]

# 2. ENTRADA-DE-OBRA-1112-1620

**(1) JÁ FAZ?** Parcialmente. A conferência, publicação do estado e polling existem. Falta conservar a seleção na volta e atualizar o comando disponível ao DP. (`app/folha/views.py:162`, `app/folha/porta_export.py:1428-1433`, `app/templates/folha/_estado_da_porta.html:1`)

**(2) QUANTO AFETA?** Empresa 4, competências 11 e 12, dois cliques, duas conferências verdes, zero TXT, zero colaboradores e zero minutos alterados, conforme `x_1_aval.txt` fornecido. [nao verificado]

**(3) CABE NA ORIGEM?** Sim. Corrigir as respostas da view e a apresentação dos estados nas telas existentes. A origem da perda é a URL sem parâmetros. A autoridade, a rota GET e a infraestrutura de atualização já estão disponíveis. (`app/folha/views.py:162`, `app/folha/views.py:88-113`, `app/folha/urls.py:25`)

**Veredito:** saída simples na origem, pela fatia exclusivamente de tela já avalizada. A entrada não justifica mecanismo novo nem obra de cálculo. (`CLAUDE.md:233-238`)

# 3. BRIEF DO CONSTRUTOR CODEX

PAPEL: construir

OBRA: PORTA-MEDE-A-QUE-VAI-SAIR — fatia 1/2.

AVAL: TXT-TELA-NAO-PERDE-A-EMPRESA-2112-1120, conforme anexo fornecido. [nao verificado]

ARQUIVOS: app/folha/views.py app/templates/folha/index.html app/templates/folha/exportar.html app/templates/folha/_estado_da_porta.html app/folha/tests/test_porta_sem_beco.py app/folha/tests/test_porta_estado_na_tela.py app/folha/tests/test_fechamento_para_folha.py app/folha/tests/test_volta_do_fechamento.py app/folha/tests/test_he_retem_so_o_colab.py

TAREFA:

- Preservar a tripla válida do POST em todas as voltas, inclusive a recusa com lista de HE. Reutilizar as telas e seletores existentes. Conservar as guardas de autenticação, permissão e entrada inválida. (`app/folha/views.py:88-145`, `app/folha/views.py:271-275`)
- Ler `estado_da_porta` para apresentar a ação correspondente. Sem medição ou falha, conferir. Em conferência, indicar espera. Divergente, apresentar recusa. Pronta, oferecer gerar respeitando as guardas existentes. (`app/folha/porta_export.py:1367-1407`, `app/folha/porta_export.py:1448-1462`)
- Atualizar texto e botão pela rota GET existente, inclusive após a conclusão, preservando o recorte e evitando respostas atrasadas de outra competência. Reutilizar o polling. (`app/folha/urls.py:25`, `app/templates/folha/_estado_da_porta.html:1`, `app/folha/tests/test_fechamento_para_folha.py:324-379`)
- Preservar download, avisos, lista de retidos e trilha do ato de gerar. (`app/folha/views.py:271-274`, `app/folha/views.py:287-320`)

**RED pelo caso de origem**

Em banco de teste, reproduzir empresa 4 com competências 11/2026 e 12/2026, calendário em 21/12/2026. Exercitar ambas as telas. Caso proveniente do aval. [nao verificado] [nao verificado]

1. Selecionar a empresa e competência. Botão indica conferir.
2. Primeiro clique humano. Conferência registrada, nenhum attachment, nenhuma `ExportacaoDominio`.
3. Seguir a volta real e conferir empresa, mês e ano selecionados.
4. Executar o job pelo caminho existente, concluindo em zero.
5. Exercitar o polling da tela. Estado pronto e botão gerar aparecem para a mesma tripla.
6. Antes do segundo clique, confirmar zero TXT gerado.
7. Segundo clique humano. Receber o attachment e verificar o registro da empresa e competência solicitadas.

Reaproveitar o ensaio de dois cliques em `app/folha/tests/test_porta_sem_beco.py:385-404`, a autoridade real de `app/folha/porta_export.py:1367-1407` e a infraestrutura Chromium de `app/folha/tests/test_fechamento_para_folha.py:58-124`.

Cobrir também as demais voltas do censo, POST comum e HTMX, lista de HE, falha, divergência e troca de empresa/competência durante polling. (`app/core/respostas.py:167-178`, `app/folha/tests/test_he_retem_so_o_colab.py:312-322`, `app/folha/tests/test_porta_estado_na_tela.py:33-89`)

**Mutante**

- Restaurar o redirect sem parâmetros de `app/folha/views.py:162`. O RED deve detectar a perda da seleção.
- Remover a atualização automática ou manter o rótulo fixo. O RED deve detectar ausência do botão correto após a conferência. (`app/templates/folha/_estado_da_porta.html:1`, `app/folha/views.py:471`)
- Disparar POST automaticamente ao receber estado pronto. O RED deve detectar TXT antes do segundo clique humano. (`app/folha/tests/test_porta_sem_beco.py:385-404`)

leitores:
- app/folha/views.py:88 — seletores das duas telas.
- app/folha/views.py:158 — resposta da porta no POST.
- app/folha/views.py:323 — GET de estado.
- app/folha/views.py:398 — estado na prévia.
- app/folha/porta_export.py:1367 — autoridade do estado.
- app/templates/folha/_estado_da_porta.html:1 — polling.
- app/templates/folha/index.html:87 — formulário direto.
- app/folha/views.py:466 — formulário da prévia.

escritores:
- app/folha/porta_export.py:1095 — pedido da conferência.
- app/folha/porta_export.py:1038 — transição de estado.
- app/folha/porta_export.py:784 — carimbo da medição.
- app/folha/porta_export.py:1257 — conclusão da tentativa.
- app/folha/models.py:174 — registro do TXT.
- app/folha/views.py:291 — auditoria da geração.

decisoes:
- D0 PROIBIDO do aval: mudar quando a porta abre; tocar `app/folha/porta_export.py` enquanto o grupo (b) da DIA-DA-BATIDA-JUIZ-UNICO nao pousar; tela ou rota nova; gerar TXT real em producao para testar. [nao verificado]
- D1 Reutilizar a autoridade e os seletores existentes. (`app/folha/porta_export.py:1367`, `app/folha/views.py:88`)
- D2 Polling somente de leitura. Geração mediante segundo clique humano, conforme aval. (`app/folha/views.py:323-337`)
- D3 A medição adicional da competência anterior pertence à fatia 2/2. (`app/docs/BACKLOG.md:2537`)

leis lidas: LEI-AKITA 1, 2, 4, 5, 7, 8, 9 e 10 (`CLAUDE.md:11-34`); L-123 (`CLAUDE.md:61-66`); ENTRADA-DE-OBRA (`CLAUDE.md:233-238`); padrão Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

perguntas de lei: 0

PRONTO: RED evidenciado, verde e mutantes mortos, censo no RELATO, opus final e pouso próprio, com apetite de duas voltas de verificador. Conferência em produção somente pela abertura da tela. Conforme aval fornecido. [nao verificado] [nao verificado]

# 4. LEITURA À PARTE — INVALIDAR TXT POR ENGANO

## ENTRADA-DE-OBRA

**(1) JÁ FAZ?** A tela Reabrir período não resolve a invalidação do TXT. Ela exige motivo, chama a porta de reabertura, desativa `PeriodoFechado`, reabre a fila e devolve fechamentos aprovados para aberto. (`app/templates/ponto/fechamento.html:238-246`, `app/ponto/views.py:1546-1574`, `app/ponto/services/fechamento.py:1791-1811`)

O escritor de invalidação já existe. `ExportacaoDominio.invalidar` exige motivo, grava data, eventual substituta e auditoria com ator e antes/depois. Preserva conteúdo e hash. O chamador de produção localizado é o comando `regerar_txt_dominio`. (`app/folha/models.py:143-171`, `app/folha/management/commands/regerar_txt_dominio.py:123-129`)

**(2) QUANTO AFETA?** O anexo não fornece ocorrências de TXT gerado por engano, colaboradores afetados ou dinheiro exportado incorretamente. [nao verificado]

**(3) CABE NA ORIGEM?** A eventual ação humana cabe no histórico existente, reutilizando o escritor de invalidação, motivo obrigatório, permissão administrativa e trilha. Hoje o histórico oferece baixar cópia e PDF. (`app/templates/folha/historico_exportacoes.html:26-33`, `app/folha/models.py:143-171`)

Há um leitor que precisaria ser considerado nessa eventual obra. O histórico marca vigente pelo registro mais recente, enquanto `competencia_entregue` já exclui o vigente invalidado. Revogar sem substituta pode deixar a tela oferecendo como vigente um arquivo que o juiz considera revogado. (`app/folha/models.py:203-225`, `app/folha/export.py:700-706`, `app/templates/folha/historico_exportacoes.html:24-28`)

## Lei que responde

- **L-092:** preservação do gravado na competência exportada, com as alterações posteriores da L-113. (`app/docs/LEIS.md:127`)
- **L-113:** preserva a versão anterior e a trilha. A guarda especial subsiste nas competências cadastradas na `GUARDA_COMPETENCIA`. (`app/docs/LEIS.md:160-161`)
- **O99:** correção provada com TXT anterior invalidado pela porta e preservado. Registra o tratamento de competência não paga/não importada e a diferença encaminhada ao DP após pagamento. (`app/docs/BACKLOG.md:1435`)
- **LEI-AKITA 7:** escritor único, motivo, ator e antes/depois. (`CLAUDE.md:26-28`)

**Saída para o RELATO:** escritor existente, ação humana ausente nas telas examinadas, impacto não medido. Registrar o achado sem abrir obra nova, pela ENTRADA-DE-OBRA. (`CLAUDE.md:233-238`)

Nenhum arquivo criado, editado ou apagado. Nenhum teste executado nesta leitura. [nao verificado]

## 21/12 11:24 · sessao 6d6ab75b3730 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | proximo: registrar aval e despachar fatia 1/2 na primeira vaga prevista | onde: app/folha/views.py:162

## 1. Conferência do aval

**Aval confere, com ajuste de redação em “TODA volta”.**

- O desdobramento em duas fatias respeita o escopo literal do corte Ronald. A obra já está registrada no BACKLOG. [CLAUDE.md:31](CLAUDE.md:31), [CLAUDE.md:207](CLAUDE.md:207), [app/docs/BACKLOG.md:2537](app/docs/BACKLOG.md:2537).
- A fatia 2/2 preserva o aval de 28/11: medir também a competência anterior enquanto estiver sem TXT vigente, usando a autoridade existente. O `--rollout` atualmente seleciona somente a competência corrente. [app/docs/PROMPTS.md:3238](app/docs/PROMPTS.md:3238), [app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:80](app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:80).
- **934 s conferidos**, equivalentes a 15 min e 34 s, para `selo_leitores_no_mesmo_numero`. O custo adicional da fatia 2/2 permanece [nao verificado]. [app/config/crons_duracao.json:87](app/config/crons_duracao.json:87).
- A fatia 1/2 tem defeito funcional demonstrável no código, corte explícito e apetite definido de duas voltas. Cabe na obra existente, considerando as emendas à ENTRADA-DE-OBRA. [app/folha/views.py:162](app/folha/views.py:162), [app/docs/CORTES.md:868](app/docs/CORTES.md:868), [app/docs/CORTES.md:927](app/docs/CORTES.md:927).

Contagem do anexo coerente internamente. Empresa 4, competências 11 e 12, dois cliques, duas conferências verdes, zero TXT, zero colaboradores e zero minutos de diferença reportada. Fonte: `x_1_aval.txt:3-4`. Confirmação independente em produção [nao verificado].

## 2. Defeito confirmado

`gerar_dominio_txt` chama `abrir_a_porta` e, quando recebe a mensagem de bloqueio, retorna para `folha:exportar` sem parâmetros. O destino explícito é preservado por `resposta_acao`. [app/folha/views.py:155](app/folha/views.py:155), [app/folha/views.py:162](app/folha/views.py:162), [app/core/respostas.py:175](app/core/respostas.py:175).

Sem os parâmetros GET, `_seletores_folha` deixa a empresa sem seleção e assume mês e ano do calendário. A causa descrita no aval está confirmada. [app/folha/views.py:88](app/folha/views.py:88).

Já existem rota de estado e atualização a cada cinco segundos durante a conferência. A fatia pode aproveitar essa infraestrutura. [app/folha/urls.py:25](app/folha/urls.py:25), [app/templates/folha/_estado_da_porta.html:1](app/templates/folha/_estado_da_porta.html:1).

## 3. As duas telas

| Tela | Origem do POST |
|---|---|
| `folha:index` | [app/templates/folha/index.html:87](app/templates/folha/index.html:87) |
| `folha:exportar` | Formulário produzido pela prévia carregada em [app/templates/folha/exportar.html:30](app/templates/folha/exportar.html:30) e montado em [app/folha/views.py:464](app/folha/views.py:464). |

A prévia também é carregada no index. Portanto, há duas telas e dois sítios produtores de formulário a conferir. [app/templates/folha/index.html:96](app/templates/folha/index.html:96), [app/folha/views.py:466](app/folha/views.py:466).

## 4. Censo das voltas

São **10 retornos explícitos** em `gerar_dominio_txt`, oito dos quais apontam para a exportação.

| Situação | Linha |
|---|---|
| Sem permissão | [views.py:129](app/folha/views.py:129) |
| Método diferente de POST | [views.py:131](app/folha/views.py:131) |
| Competência ou empresa inválida | [views.py:142](app/folha/views.py:142) |
| Conferência bloqueia | [views.py:162](app/folha/views.py:162) |
| Integração inválida | [views.py:171](app/folha/views.py:171) |
| Sem fechamento | [views.py:196](app/folha/views.py:196) |
| Todos retidos por HE, com link de volta | [views.py:274](app/folha/views.py:274) |
| Sem eventos | [views.py:275](app/folha/views.py:275) |
| Layout inválido | [views.py:281](app/folha/views.py:281) |
| Download do TXT | [views.py:320](app/folha/views.py:320) |

**Redação a corrigir:** toda volta à exportação com empresa e competência válidas deve preservar o trio. As recusas de acesso e entradas inválidas seguem suas guardas. O sucesso entrega o arquivo por download. [app/folha/views.py:128](app/folha/views.py:128), [app/folha/views.py:138](app/folha/views.py:138), [app/folha/views.py:304](app/folha/views.py:304).

Testes existentes relevantes para o RED e a regressão: [nao verificado]

- Clique, disparo e retorno da conferência — [test_porta_sem_beco.py:69](app/folha/tests/test_porta_sem_beco.py:69).
- Segundo clique com TXT — [test_porta_sem_beco.py:393](app/folha/tests/test_porta_sem_beco.py:393).
- Seletores das duas telas — [test_volta_do_fechamento.py:125](app/folha/tests/test_volta_do_fechamento.py:125).
- Atualização automática do estado — [test_porta_estado_na_tela.py:54](app/folha/tests/test_porta_estado_na_tela.py:54).
- Retenção integral por HE — [test_he_retem_so_o_colab.py:312](app/folha/tests/test_he_retem_so_o_colab.py:312).
- POST inválido — [test_post_sanitizado_folha.py:19](app/folha/tests/test_post_sanitizado_folha.py:19).

Execução dos testes [nao verificado]. [nao verificado]

## 5. Invalidação de TXT — leitura à parte

**Reabrir período não resolve.** A ação desativa a tranca, registra motivo e autoria, devolve chamados à fila e fechamentos ao estado aberto. [app/ponto/services/fechamento.py:1791](app/ponto/services/fechamento.py:1791).

A invalidação tem escritor único, motivo obrigatório, data, autoria na trilha e preservação do conteúdo e hash. O chamador de produção encontrado é `regerar_txt_dominio`, que substitui o TXT anterior. [app/folha/models.py:143](app/folha/models.py:143), [app/folha/management/commands/regerar_txt_dominio.py:127](app/folha/management/commands/regerar_txt_dominio.py:127).

Falta expor uma ação administrativa autorizada que invoque esse escritor com motivo e usuário. Há também um detalhe a resolver nessa eventual ação: o histórico filtra pelo registro mais recente, enquanto `competencia_entregue` considera a invalidação sem substituta. [app/folha/urls.py:20](app/folha/urls.py:20), [app/folha/models.py:192](app/folha/models.py:192), [app/folha/export.py:703](app/folha/export.py:703).

A lei responde:

- **L-092:** proteção da competência exportada, conforme suas emendas. [app/docs/LEIS.md:127](app/docs/LEIS.md:127).
- **L-113:** permite correção conforme a guarda, preservando TXT anterior, trilha e aviso ao DP. [app/docs/LEIS.md:160](app/docs/LEIS.md:160), [app/docs/LEIS.md:161](app/docs/LEIS.md:161).
- **O99:** estabelece substituição com hash e invalidação pela porta, preservando o anterior. [app/docs/BACKLOG.md:1435](app/docs/BACKLOG.md:1435).

**DECIDIDO PELA LEI ENTRADA-DE-OBRA: registrar a leitura no RELATO, sem abrir obra de invalidação.** O anexo não apresenta caso real de TXT emitido por engano [nao verificado]. Aplica-se a saída existente e a avaliação de impacto. [CLAUDE.md:233](CLAUDE.md:233), [app/docs/CORTES.md:927](app/docs/CORTES.md:927).

_6179 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
