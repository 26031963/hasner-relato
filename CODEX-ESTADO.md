# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 18:14** · publicado em **28/12/2026 18:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 18:14 · sessao a407bca07b05 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: entregue | produto 8 linhas | testes 89 linhas | proximo: Code roda | onde: app/templates/base.html:150

## Decisões

- D-1 e D-2. O item passa a se chamar Folha e aponta para `/folha/gestao/`. A guarda exige somente `ver_folha`. `app/templates/base.html:137-156`, `app/folha/views_gestao.py:31-34`.
- D-3. Teste com conta de gestão que só vê, cobrindo a ausência dos botões e a recusa das três portas de gravação. `app/folha/tests/test_gestao_folha.py:247-279`.
- D-4. Retrato e tela anterior preservados. O teste segue o endereço de Tela anterior em Mais e exige 200. `app/folha/tests/test_gestao_folha.py:264-267`.
- D-5 e D-6. Selos do menu atualizados, incluindo a casca do colaborador e a unicidade do item. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:113-185`.
- D-7. Smoke Chromium escrito para clicar no menu a partir do retrato e da Folha, com a conta que só tem `ver_folha`. `app/folha/tests/test_smoke_gestao_folha.py:609-633`.
- D-8. Diff restrito aos sete arquivos autorizados. Entrega sem commit. [nao verificado]

## RED — defeitos a plantar pelo Code

| Defeito a plantar | Teste que deve derrubá-lo | [nao verificado]
|---|---|
| Voltar o href para `folha:retrato_folha` em `base.html:150` | `test_o48_passo6_menu_abre_o_retrato.py:113` |
| Restaurar Fechamento no title ou sr-only em `base.html:150-154` | `test_o48_passo6_menu_abre_o_retrato.py:153` |
| Duplicar o item em `base.html:138-156` | `test_o48_passo6_menu_abre_o_retrato.py:113-136` |
| Fazer o leitor retornar somente o primeiro item em `test_o48_passo6_menu_abre_o_retrato.py:76` | `test_o48_passo6_menu_abre_o_retrato.py:138` |
| Acrescentar o item Folha em `base_app.html` | `test_o48_passo6_menu_abre_o_retrato.py:179` |
| Restaurar a exigência de `ver_saude_sistema` em `views_gestao.py:33` | `test_gestao_folha.py:97`, `test_smoke_gestao_folha.py:609` |
| Retirar a guarda de `views_gestao.py:33-34` | `test_gestao_folha.py:97,665` |
| Retirar `and pode_editar` de `views_gestao.py:264` | `test_gestao_folha.py:247` |
| Retirar a guarda de edição em `folha/services/gestao_fechamento.py:134` | `test_gestao_folha.py:268-279` |
| Retirar a exigência de edição em `folha/views.py:132` ou `ponto/views.py:1487,1512` | `test_gestao_folha.py:262-279` |
| Suprimir o link Tela anterior em `views_gestao.py:293` | `test_gestao_folha.py:264-267` |

## Verificação e saldo

- Apetite respeitado contando as linhas acrescentadas ou substituídas. Foram retiradas 11 linhas de produto e 42 de testes. [nao verificado]
- Sintaxe Python conferida em memória nos seis arquivos Python alterados. Sintaxe Django e JavaScript [nao verificado].
- Nenhuma decisão funcional ficou de fora. Suite, Chromium, RED executado, mutantes e comparação em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/base.html:150 e app/folha/views_gestao.py:31, testemunha=app/docs/CORTES.md:2974, RED=app/folha/tests/test_gestao_folha.py:97, quem-mais-le=app/folha/views_gestao.py:298,394,402 e app/folha/views.py:131, juizes novos=0, padrao=Single Source of Truth.

## 28/12 18:12 · sessao 5726c11175c1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED, F1–F8 e DIFF na sombra | onde: app/chamados/services/disputa_emissao.py:797

### Cura entregue na cópia

- D-1 a D-4 implementadas. O carimbo corrigido ou desconhecido segue a proteção do turno aberto concorrente. Instantes equivalentes em fusos distintos casam. A saída órfã integra a fonte legada. `app/chamados/services/disputa_emissao.py:800-834`
- D-5 implementada com reaproveitamento da carga de turnos, inclusive em lote. `app/escala/servico_jornada.py:256-268,372-415`
- D-7 implementada pelo juiz `competencia_ja_paga`, com a causa `competencia_paga_na_virada` e dono `admin`. `app/chamados/services/disputa_emissao.py:835-842`; `app/chamados/services/pergunta_no_app.py:42`

**Teto respeitado.** Produto: 55 adições e 25 remoções, total 80. Testes: 145 adições e 6 remoções, total 151. Zero novos tratamentos `except`, conferido por AST. `app/chamados/services/disputa_emissao.py:804`

### RED-CERTO

Resultados esperados na BASE por inspeção. Execução ORM [nao verificado].

| Prova | Resposta esperada na BASE | Teste | [nao verificado]
|---|---|---|
| R1 | `None`, falha na igualdade com `VIRADA`. | `app/chamados/tests/test_guard_cross_meianoite.py:212` |
| R2 | Verde, controle que derruba F2. | `app/chamados/tests/test_guard_cross_meianoite.py:228` |
| R3 | `None` para o fechado, falha na igualdade com `VIRADA`. | `app/chamados/tests/test_guard_cross_meianoite.py:239` |
| R4 | `VIRADA`, falha em `assertIsNone`. | `app/chamados/tests/test_guard_cross_meianoite.py:247` |
| R5 | `(None, None, None)`, falha na comparação com `('S', 'orfao_14h', 'SAIU')`. | `app/escala/tests/test_noturno_completo_intervalo.py:71` |
| R6 | Verde, controle que derruba F6. | `app/escala/tests/test_noturno_completo_intervalo.py:96` |
| R7 | `None` na competência entregue, falha na igualdade com a causa nova. | `app/chamados/tests/test_guard_cross_meianoite.py:256` |

H13 invertido conforme D-1 e H16 com relógio congelado. `app/chamados/tests/test_guard_cross_meianoite.py:286,298`

### Defeitos plantados para a sessão

| Mutante | Patch a aplicar individualmente | Prova |
|---|---|---|
| F1 | Após resolver `chave`, retornar `None` quando `carimbo` existe e `chave` é `None`. `disputa_emissao.py:815` | R1, H13 |
| F2 | Substituir `furo_sem_identidade` por `False`. `disputa_emissao.py:816` | R2 |
| F3 | Restaurar `chave_do_turno` nas duas comparações de identidade. `disputa_emissao.py:815,831` | R3 |
| F4 | Excluir `t.entrada is None` de `fontes_legadas`. `disputa_emissao.py:823` | R4 |
| F5 | Remover o veto por furo e restaurar a seleção do turno próprio ou da véspera. `servico_jornada.py:258-261` | R5 |
| F6 | Usar somente `candidatos = do_dia`. `servico_jornada.py:261` | R6 |
| F7 | Substituir `if fechado_antes:` por `if False:`. `disputa_emissao.py:838` | R7 |
| F8 | Substituir `if fechado_antes:` por `if True:`. `disputa_emissao.py:838` | R7, cobrança preexistente |

Morte dos oito mutantes [nao verificado].

### Catracas

Conferidas localmente pelos instrumentos estáticos, sem inicializar Django.

| Medida | Resultado |
|---|---:|
| J na main `fe233b5b6` | 23 |
| J na BASE | 21 |
| J na cópia | **21** |
| B1 na cópia | 42 |
| Ocorrências da catraca de derivações | 95 |

`app/ponto/tests/test_contract_no_batida_date.py:173-174,406,427`; `app/core/tests/test_medida_turno_do_par.py:140-141,211,267`

### Alcance e lei

LEI-AKITA: origem=disputa_emissao.py:797 e servico_jornada.py:220, testemunha=ponto/turnos.py:319,1864, RED=R1–R7, quem-mais-le=repasse, fio, modal, alertas, detector e passivo, juizes novos=0, padrao=Single Source of Truth.

Leitores adicionais conferidos em `app/chamados/services/acoes_disputa.py:250`, `app/chamados/services/fio.py:759`, `app/chamados/views.py:1012`, `app/ponto/management/commands/processar_alertas_turno.py:382`, `app/ponto/management/commands/processar_alertas_avancados.py:189` e `app/ponto/management/commands/detectar_ausencias.py:815`.

D-6. Nenhum consumidor direto de cálculo de folha localizado para as duas funções. Os consumidores encontrados decidem cobrança, vitalidade e emissão. `app/chamados/services/disputa_emissao.py:1394,1427`; `app/chamados/juizes.py:813,1693`; `app/chamados/detector_anomalias.py:47`. Minutos na frota e efeitos indiretos de regularização [nao verificado].

### Sonda somente leitura

```python
import json
from chamados.catalogo.motor import VIVOS
from chamados.models import (
    ChamadoColaborador,
    MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA,
    MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA,
)
from chamados.juizes import dia_do_fato
from chamados.services.disputa_emissao import motivo_fora_da_fabrica
from escala.servico_jornada import classificar_falta
from ponto.janelas import janela_atual

qs = (
    ChamadoColaborador.objects.filter(status_local__in=VIVOS)
    .select_related('colaborador__empresa', 'celula')
    .order_by('pk')
)

for ch in qs.iterator(chunk_size=500):
    cat = (ch.categoria or '').lower().strip()
    sub = (ch.subcategoria or '').lower().strip()
    motivo = (
        MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA.get(cat)
        or MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA.get(sub)
    )
    if motivo not in ('orfao_14h', 'saida_sem_entrada'):
        continue
    c = ch.colaborador
    dia = dia_do_fato(ch)
    comp = janela_atual(dia, c.empresa_id)[1] if dia else None
    print(json.dumps({
        'colab': f'col{c.pk:03d}',
        'ch': ch.pk,
        'dia': dia.isoformat() if dia else None,
        'comp': comp.strftime('%Y-%m') if comp else None,
        'empresa': c.empresa_id,
        'fabrica': motivo_fora_da_fabrica(ch),
        'falta': classificar_falta(c, dia) if dia else None,
    }, ensure_ascii=False))
print('FIM')
```

**Pendência da sessão:** RED na BASE, mutantes, H1–H17, suíte e DIFF financeiro na sombra [nao verificado]. Nenhum commit realizado. [nao verificado]

## 28/12 18:08 · sessao 2e2b467fb31e · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir construtor na vez do aval | onde: app/chamados/services/resolver_lavrado.py:30

**DIVERGENCIA**

Nenhuma encontrada. Escopo, teto, ordem e rito respeitam os cortes e as leis vigentes. (x_1_aval.txt:11-14; CLAUDE.md:175-178; app/docs/CORTES.md:921,3120-3126)

**OBSERVACAO**

1. Crédito — `particionar_verbos` consulta o universo vivo para decidir quem recebe a pergunta. Destino vivo prevalece sobre o chamado pai, inclusive entre pessoas diferentes. `_alcances` percorre ambos os vínculos até estabilizar. Cobre essa dependência. (app/chamados/services/verbos.py:30-46; app/chamados/services/raiox.py:178-186; app/chamados/services/lista_resolver_lavrada.py:104-135)

2. Âncora — a resposta e a pergunta exibida seguem o destino ou o chamado pai. `_alcances` cobre ambos e os vínculos guardados na projeção. (app/chamados/services/fio.py:98-118; app/chamados/services/resolver.py:231-254; app/chamados/services/lista_resolver_lavrada.py:115-135)

3. Transferência — o alcance reúne o dono atual do chamado e o dono registrado na lista anterior. Existe teste envolvendo três pessoas e destino encerrado. Incluir também destino vivo de outra pessoa na prova. (app/chamados/services/lista_resolver_lavrada.py:107-134; app/chamados/tests/test_resolver_lavrado.py:746-761)

4. Deduplicação — o crédito usa conjuntos de IDs, e a montagem produz uma linha por chamado. O encerramento por duplicata é lido do estado da pergunta. Nenhuma dependência adicional entre pessoas foi encontrada nessa etapa. (app/chamados/services/raiox.py:178-186; app/chamados/services/resolver.py:56-61; app/chamados/models.py:4243-4288)

5. Fonte comum — tela `_reconciliar` → `fonte_lista_resolver` → `montar_casos`. Comando `handle` → `lavrar_lista_resolver` → a mesma fonte. O parâmetro desligado por padrão protege a reconstrução integral e individual. O teste exigido verifica expressamente a partição global. (app/chamados/services/resolver_lavrado.py:30-46; app/chamados/services/lista_resolver_lavrada.py:138-144,443-455; app/chamados/management/commands/reconstruir_lista_resolver.py:73; app/chamados/tests/test_lista_resolver_lavrada.py:275-283)

6. HE — evitar tanto `pendentes_na_central` quanto a montagem descartada de `casos_de_he`. Preservar `_he_atual` e conferir a permissão de visualização. (app/chamados/services/lista_resolver_lavrada.py:140-144; app/chamados/services/resolver.py:152; app/chamados/services/resolver_lavrado.py:48-56)

7. Prova — explicitar a comparação do alcance inteiro de cada lote e a saída dos cinco casos decididos, inclusive depois da troca de motivo. São condições literais do aval. (x_1_aval.txt:4,8,14)

8. Rito — por estar empilhada sobre o conserto do relógio, fazer a dupla checagem de import tardio. Preservar também o `cmp` da árvore certificada e a linha LEI-AKITA no commit. (app/docs/CORTES.md:2386; .claude/skills/raias-e-pouso/SKILL.md:41-42; CLAUDE.md:62-69)

**NAO VERIFICADO**

- Presença do commit 012abac2f na árvore candidata, estado atual do comboio, vagas e volta do relógio em produção. [nao verificado]
- Igualdade efetiva na sombra, tempos dos cliques, aprovação dos testes e cumprimento dos portões de pouso. [nao verificado] [nao verificado]

## 28/12 18:06 · sessao bca45ebbb9f9 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: 4 fatias | andam sem a parte (2): 2 | primeira: J10 e J11 | proximo: autorizar a fatia 1 apos pouso da parte (1) | onde: app/ponto/motor_calculo_v2.py:1470

## 1. Contrato dos 17 lugares

**Limites comuns**

- As três fatias do motor exigem `!` próprio e seguem o rito de mão única. O fechamento fica reservado para decisão posterior. `CLAUDE.md:163-177`
- Os números abaixo são da fotografia de 24/12, por troca isolada. O impacto conjunto de cada fatia depois da parte (1) permanece [nao verificado].
- `Turno.data_turno` fornece o dia da jornada. `Turno.cross_meianoite` informa a virada efetivamente ocorrida num turno completo. A virada prevista continua sendo respondida por `turno_cruza_meia_noite`, inclusive nos plantões de 24 horas. `app/ponto/turnos.py:320-331`, `app/escala/servico_jornada.py:104`
- Cada fatia conserva o portão dos casos da MOTOR, os mutantes, a suíte inteira e a prova pela lei. Competência exportada intocada. `app/docs/CORTES.md:1017`, `app/docs/LEIS.md:138`, `CLAUDE.md:172-177`

### Fatia 1 — Previsto e intervalo descontado (2 lugares)

| Lugar | Função e linha atual | Troca |
|---|---|---|
| J10 | `_previsto_do_dia` — app/ponto/motor_calculo_v2.py:1470 | Recebe o dia declarado da jornada. |
| J11 | `_intervalo_descontado_no_dia` — app/ponto/motor_calculo_v2.py:1556 | Recebe o mesmo dia do previsto. |

**Sai:** a conversão `quando.date()` nos dois leitores. Os chamadores passam a fornecer o dia, incluindo o cálculo do intervalo mínimo no partido. `app/ponto/motor_calculo_v2.py:3214`, `:3284-3289`, `:3424`, `:3681`, `:3719-3720`

**ANDA SEM A PARTE (2).** O mensal já entrega `dia_jornada` a `calcular_periodo`. A fatia aproveita esse caminho, cuja origem definitiva será `Turno.data_turno`. Enquanto existir a herança, o dia recebido ainda poderá carregar seu efeito. A chamada avulsa usa a resolução existente de J09. `app/ponto/motor_calculo_v2.py:1045-1060`, `:2798-2826`, `:2878`

| Competência | Pessoas | Minutos | Linha da tabela |
|---|---:|---:|---|
| 10/2026 | 0 | 0 | x_3, J10 e J11 |
| 11/2026 | 0 | 0 | x_3, J10 e J11 |
| 12/2026 | 0 | 0 | x_3, J10 e J11 |
| 01/2027 | 0 | 0 | x_6, J10 e J11 |

- **RED primeiro:** jornada da madrugada com previstos e pausas cadastradas diferentes entre dois dias; previsto zero; cálculo avulso; partido com intervalo atravessando a meia-noite. `app/ponto/motor_calculo_v2.py:1470`, `:1556`, `:3424`
- **Testes que protegem hoje:** `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:70`, `:93`, `:107`; `app/ponto/tests/test_ramo2b_c2_base_da_he.py:343`, `:524`; catraca em `app/ponto/tests/test_contract_no_batida_date.py:301-302`.
- **Risco:** deslocar o piso da intrajornada ou o limite da HE para o dia errado. Quais testes efetivamente cairiam está [nao verificado]. [nao verificado]
- **Teto proposto:** 35 linhas de produto, 100 de teste, 1 volta. Estimativa [nao verificado]. [nao verificado]

### Fatia 2 — Pontualidade inteira (6 lugares)

Todos pertencem a `_julgar_pontualidade`, em `app/ponto/motor_calculo_v2.py:2400`.

| Lugar | Linha atual | Troca |
|---|---|---|
| J12 | app/ponto/motor_calculo_v2.py:2441 | Marcos pelo dia da jornada. |
| J13 | app/ponto/motor_calculo_v2.py:2481 | Entrada prevista nesse dia. |
| J14 | app/ponto/motor_calculo_v2.py:2506 | Dia entregue à régua da volta da pausa. |
| J15 | app/ponto/motor_calculo_v2.py:2586 | Retira o recuo manual de um dia. |
| J16 | app/ponto/motor_calculo_v2.py:2588 | Dia inicial recebido. |
| J17 | app/ponto/motor_calculo_v2.py:2598 | Saída prevista no próprio dia, quando o turno previsto não cruza. |

**Sai:** a derivação pelas datas da entrada real e efetiva e o recuo pela comparação de horas. A saída prevista continua sendo montada pelo juiz da virada prevista. `app/ponto/motor_calculo_v2.py:2573-2602`

**ANDA SEM A PARTE (2).** Comercial e 12x36 já recebem `dia_jornada` e chamam a mesma função de pontualidade. Os seis lugares precisam mudar juntos, pois J15 atualmente compensa uma derivação que será retirada. `app/ponto/motor_calculo_v2.py:3638`, `:3741`, `:3995-4006`, `:2586`

| Competência | Pessoas | Minutos | Linha da tabela |
|---|---:|---|---|
| 10/2026 | 5 | +2.312,4 atraso | x_4, J13 `horas_atraso` |
| 11/2026 | 7 | +1.771,2 atraso; −33 antecipada | x_4, J13 `horas_atraso` e `horas_saida_antecipada` |
| 12/2026 | 6 | +1.716 atraso | x_4, J13 `horas_atraso` |
| 01/2027 | 0 | 0 | x_6, J12–J17 |

J12, J14, J15, J16 e J17 tiveram zero mudança isolada nas quatro competências (x_3 e x_6, respectivas linhas). O efeito dos seis juntos está [nao verificado].

- **RED primeiro:** entrada após meia-noite, saída prevista em D+1, saída diurna que escorrega para D+1, volta legítima da pausa e teto L-093. `app/docs/LEIS.md:113`, `:119`
- **Testes que protegem hoje:** `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:190-193`; `app/ponto/tests/test_o271_pontualidade_no_comercial.py:177`, `:237`; `app/ponto/tests/test_l093_teto_pontualidade.py:90`.
- **Risco:** aumento indevido de desconto, especialmente pelo J13. O resultado da troca conjunta e os testes que cairão estão [nao verificado]. [nao verificado]
- **Teto proposto:** 70 linhas de produto, 140 de teste, 1 volta. Estimativa [nao verificado]. [nao verificado]

### Fatia 3 — O motor recebe o par com seu dia (6 lugares)

| Lugar | Função e linha atual | Troca |
|---|---|---|
| J06 | `_periodos_pelo_marco` — app/ponto/motor_calculo_v2.py:635 | Células pelo dia julgado. |
| J07 | `_periodos_pelo_marco` — app/ponto/motor_calculo_v2.py:743 | Período com dia recebido. |
| J08 | `_periodos_pelo_marco` — app/ponto/motor_calculo_v2.py:744 | Intervalo pertencente ao mesmo turno. |
| J09 | `_dia_do_turno_do_par` — app/ponto/motor_calculo_v2.py:1060 | Dia entregue pelo juiz à janela. |
| J18 | `calcular_mes` — app/ponto/motor_calculo_v2.py:2798 | Dia recebido com o período. |
| J19 | `calcular_mes` — app/ponto/motor_calculo_v2.py:2826 | Retira a herança de seis horas. |

**Sai:** o segundo pareamento para obter o mapa de dias, a reconstrução pela data civil, a substituição de pares pela ata dentro do motor e a herança por distância. O adaptador conserva `Turno.data_turno` junto às pontas e aos intervalos. `app/ponto/motor_calculo_v2.py:587-588`, `:976-1004`, `:2734-2736`, `:2798-2826`, `app/ponto/adaptador_motor.py:80-82`

**SÓ ANDA COM A PARTE (2) PRONTA.** A parte (1) corrige minutos da entrada. O desaparecimento da herança exige que o juiz já reconheça a jornada inteira, inclusive a pausa e o papel das marcas. Além disso, os quatro motores passam pelo mesmo adaptador. `app/ponto/motor_calculo_v2.py:587`, `:3177`, `:3325`, `:3636`, `:3979`

| Linha da tabela | 10/2026 | 11/2026 | 12/2026 | 01/2027 |
|---|---|---|---|---|
| J06 — x_3/x_4/x_6 | 0 | 1 pessoa; −240 trabalhados, −205,2 noturnos, −239,4 HE | 0 | 0 |
| J07 e J08 — x_3/x_6 | 0 | 0 | 0 | 0 |
| J09 — x_4/x_6 | 0 | 0 | 1 pessoa; +239,4 trabalhados, +178,2 noturnos | 0 |
| J18 — x_3/x_6 | 0 | 4 pessoas | 7 pessoas | 0 |
| J19 — x_3/x_4/x_6 | 8 pessoas | 9 pessoas | 10 pessoas | 7 pessoas |

J06/11 também reduz HE100 e HE100 feriado em 239,4 cada e HE100 noturna em 179,4, rubricas sobrepostas da x_4. J18 muda furos, distribuição diária e DSR, sem delta mensal de minutos listado na x_4.

**Minutos do J19, sem repetição:**

| Competência | Trabalhados | Noturnos | Atraso | Antecipada | Demais rubricas |
|---|---:|---:|---:|---:|---|
| 10/2026 | +1.020,6 | +143,4 | +217,2 | +133,8 | +499,8 HE; +60 intrajornada |
| 11/2026 | −1,2 | 0 | +53,4 | +1.350 | +63 HE; −326,8 DSR |
| 12/2026 | −1.486,8 | −712,8 | +439,8 | +369 | +60 intrajornada |
| 01/2027 | +1.027,2 | +484,2 | +466,2 | +87,6 | 6 furos |

Fontes das quatro linhas: x_4 `J19/competência/rubrica` e x_6 `J19/2027-01`.

O mês inteiro refeito da x_5 registra 31, 46 e 59 pessoas nas competências 10, 11 e 12. O resultado exclusivo desta fatia, depois das duas primeiras, e o mensal refeito de janeiro estão [nao verificado].

- **RED primeiro:** as 14 noites partidas do x_2, a col200 com os 240 minutos e a falta falsa, os pares da troca de vínculo, pausa fechada com tipo invertido e duas jornadas verdadeiras próximas. `app/ponto/turnos.py:158`, `app/docs/LEIS.md:119`, `:155`, `:158`
- **Testes que travam:** `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:215-227`; `app/ponto/tests/test_motor_partido_dia_do_turno.py:110`; `app/ponto/tests/test_pausa_deslocada.py:46`, `:59`; `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:105`, `:168`, `:679,`; `app/ponto/tests/test_dupla_contagem_dia20.py:30`.
- **Bloqueio confirmado no gabarito atual:** `test_ramo2_heranca_vao.py:437-464` ainda exige 540 minutos na véspera. Para a troca de vínculo descrita, a L-132 exige 240 + 300 nos respectivos dias. `app/docs/LEIS.md:155`
- **Teto proposto:** 350 linhas de produto, 320 de teste, 1 volta. Estimativa [nao verificado]. [nao verificado]

### Fatia 4 — Fechamento, somente no papel (3 lugares)

| Lugar | Função e linha atual | Contrato |
|---|---|---|
| J21 | `apurar_por_fatia` — app/ponto/services/fechamento.py:255 | Selecionar pelo `Turno.data_turno`, conservando a borda física. |
| J22 | `recalcular_fechamento_mes` — app/ponto/services/fechamento.py:1048 | Descobrir dias órfãos pelo dia julgado. |
| J23 | `recalcular_fechamento_mes` — app/ponto/services/fechamento.py:1094 | Apropriar o período órfão pelo dia recebido. |

Sai a projeção civil como dona do período. A carga física continua necessária para alcançar a saída do turno. `app/ponto/services/fechamento.py:255-257`, `:1048-1098`

**DEPENDE DA PARTE (2) E DA FATIA 3.** O motor ainda pode reatribuir o dia de um período recebido e descartá-lo fora da janela. `app/ponto/motor_calculo_v2.py:2798-2849`

Impacto isolado: zero pessoas e zero minutos nas quatro competências (x_3 e x_6, J21–J23). A medida da troca conjunta com o motor permanece [nao verificado].

**RED primeiro:** perda, duplicação, fotografia simultânea de marcas e juiz e conservação do envelope O85. Os testes existentes de referência são `app/ponto/tests/test_dupla_contagem_dia20.py:30` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:82-103`. Testes exatos da D na árvore atual [nao verificado].

**Teto autorizado agora:** zero linhas de produto, zero de teste, zero voltas. `app/docs/CORTES.md:1484-1486`

## 2. Por que a causa D parou

- A última volta perdeu 300 minutos na troca noturno → diurno, manteve duas fotografias dos fatos, encurtou a janela O85 e terminou com 17 vermelhos (x_8, verif_D4b).
- O aval encerrou D sem nova volta. Permanece o caminho de descarte pelo dia reatribuído dentro do motor. `app/docs/CORTES.md:1484-1486`, `app/ponto/motor_calculo_v2.py:2847-2850`
- Reabrir exige parte (2) pronta, fatia 3 certificada, fotografia comum, envelope O85 preservado, REDs nos dois sentidos da troca e novo aval. `app/ponto/services/fechamento.py:1048-1098`, `app/docs/LEIS.md:155`

## 3. Ordem recomendada

**1 → 2 → 3 → 4**, com a origem do dia estabilizada antes da retirada da herança e com autorização própria para reabrir o fechamento. `app/docs/CORTES.md:1017`, `:1484-1486`

**Ronald, autoriza a fatia 1 (J10 e J11) assim que a parte (1) estiver no ar, para passar o dia já recebido aos leitores do previsto e do intervalo, com risco de alterar o piso e a HE e teto proposto de 35 linhas de produto, 100 de teste e uma volta, conforme `app/ponto/motor_calculo_v2.py:1470` e `:1556`?**

## 4. O que a DIA solta

| Obra ou programa registrado | O que falta | Peça da DIA que contribui para soltar |
|---|---|---|
| ESPELHO-VERDADE | Geometria única, equivalência entre desenho e soma, certificação | Parte (2), fatia 3 e fechamento. `app/docs/BACKLOG.md:1536` |
| FOLHA-ONLINE | Fechamento e leitores sobre o mesmo fato | Fatias do motor e fechamento. Programa E5 registrado em `app/docs/BACKLOG.md:1536` |
| MOTOR-PASSA-O-TURNO-A-VOLTA | Régua recebe o turno inteiro | Parte (2) e fatia 3. `app/docs/BACKLOG.md:962` |
| O68 — Aposentar plano B | Pareamento do dinheiro pela autoridade | Parte (2) e fatia 3. `app/docs/BACKLOG.md:1571` |
| DIA-ULTIMO-DIA-SALDO | Pareamento auxiliar da virada e medida | Fatia 3 e fechamento. `app/docs/BACKLOG.md:1950` |
| DIA-GUARDA-E-PISO-SALDO | Causas F/H e proteção do dia publicado | Cobrança na virada, parte (2) e fatia 3. `app/docs/BACKLOG.md:1951` |
| JUIZ-DO-PAR-GRUPO-1 | Segundo pouso, detector | Parte (2), seguida da medida própria. `app/docs/BACKLOG.md:961` |
| E1-A2-VAZIO-MEDIR | Origem sem dia no fecho | Fechamento, após medida própria. `app/docs/BACKLOG.md:952` |
| BATERIA-DINHEIRO | Quarto parâmetro, após as espúrias | Conclusão das fatias do motor e demais pré-requisitos registrados. `app/docs/BACKLOG.md:2123` |
| APOSENTA-ORACULO | Remoção após o propositor | Parte (2) e fatia 3, além das peças restantes da DIA. `app/docs/BACKLOG.md:2969` |
| ESMERIL-V2 e O243 | Portão 20/20 e disparo autorizado | DIA completa, incluindo os lugares restantes fora deste contrato. `app/core/contratos_estruturais.py:225-230`, `app/docs/BACKLOG.md:1965`, `:1691` |

A obra específica FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO está encerrada; a dependência acima pertence ao programa de fechamento online. `app/docs/BACKLOG.md:2664`, `:1536`

**Situação:** contrato em papel. Tetos propostos, medidas atuais e execução dos testes [nao verificado]. [nao verificado]

## 28/12 18:05 · sessao fa255270b1fb · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: falta lei | teto 120/240 linhas | os 78 dias: sozinhos nao | proximo: responder as duas perguntas de lei | onde: app/ponto/turnos.py:1177

## 1. Por que nascem as pioras

A numeração da volta 3 vem do patch x_3. A numeração de hoje foi conferida diretamente na cópia. A execução de cada ramo em produção permanece [nao verificado].

| Causa | Dias explicados e caso | Volta 3 | Hoje |
|---|---|---|---|
| Luz de ata incompleta ganha autoridade sobre o dia e interrompe a jornada em curso. | 3 pioras: col1109 21/12, col868 14/10 e 18/10. | `turnos.py:1199,1366,1768,301` | `turnos.py:319,1697,1820` |
| Fechamento ampliado para 26 h entrega outro período à herança de até 6 h do motor. | 2 pioras: col820 05/10 e 28/10. | `turnos.py:1529`, `motor_calculo_v2.py:2819-2843` | `turnos.py:1453`, `motor_calculo_v2.py:2802-2826` |

Os dois dias de col820 preservam suas jornadas originais no juiz. O motor acrescenta períodos do dia seguinte, respectivamente 1.228,2 e 436,7 minutos. Isso viola a L-085. `app/docs/LEIS.md:119`, x_5 itens 4 e 15, x_a.

**As 14 jornadas longas** comportam a seguinte repartição pelo formato observado nos anexos. A contagem por ramo executado permanece [nao verificado].

| Causa | Dias | Volta 3 | Hoje |
|---|---|---|---|
| Fechamento de entrada antes aberta pelo envelope ampliado. | 3: col451 05/10 e 23/10, col302 06/12. | `turnos.py:1058,1149,1529` | `turnos.py:1071,1162,1453` |
| Continuidade aceita dentro de 26 h, mesmo com saída concorrente ou jornada seguinte. | 7: col879 26/09, col297 21/09, col924 13/09 e 21/09, col788 24/09 e 02/10, col627 17/12. | `turnos.py:1372-1432,1529` | `turnos.py:1328-1341,1474-1487` |
| Fechamento ampliado com exposição à herança do motor. | 4: col820 05/10 e 28/10, col879 16/10, col788 30/09. | `turnos.py:1529`, `motor_calculo_v2.py:2819-2843` | `turnos.py:1453`, `motor_calculo_v2.py:2802-2826` |

Há ainda um agravante transversal. A volta 3 transforma atas curtas em atas recusadas para o leitor do motor. A conta pode então divergir da jornada exibida. Quantos dias dependem dessa condição [nao verificado]. Volta 3 `app/ponto/turnos.py:1568-1586`, `app/ponto/adaptador_motor.py:54-56`. Hoje `app/ponto/adaptador_motor.py:54-77`, `app/ponto/motor_calculo_v2.py:673,743-748`.

## 2. Um desenho só

**Regra para o DP.** Cada jornada pertence ao dia em que começou. Uma pausa comprovada conserva a jornada inteira. Uma nova entrada comprovada abre outra jornada. Quando falta uma ponta e as marcas admitem mais de uma interpretação, fica uma pergunta em aberto. L-085, L-087 e L-088 (`app/docs/LEIS.md:119-122`).

| Ordem da decisão | Lei | Função existente |
|---|---|---|
| Trabalhar com marcas apuráveis e vínculo vigente. Respeitar a troca de vínculo. | L-025 e L-132 | `app/ponto/turnos.py:2997,1930` |
| Aproveitar o papel comprovado da ata. Luz isolada protege a marca, sem decidir sua jornada. | L-087 | `app/ponto/turnos.py:873,1653-1702` |
| Reconhecer a continuidade pelas marcas de trabalho dos dois lados da pausa, respeitando jornadas distintas. | L-031, L-032 e corte da cirurgia | `app/ponto/turnos.py:393,1474`; `app/docs/CORTES.md:3074` |
| Depois de pausa fechada, reconhecer a saída pela posição. | L-115 | `app/ponto/turnos.py:928` |
| Atribuir o dia uma vez, pela entrada pertencente à jornada. | L-085 | `app/ponto/turnos.py:255,319` |
| Aplicar os separadores existentes por classe, conservar o limite de 26 h e transformar previsto + 4 h em aviso C9. | TETO-VIRA-AVISO e PAR-PELO-TURNO-V6 | `app/docs/CORTES.md:922,3074`; `app/docs/PROMPTS.md:2852` |

**Entrada:** `parear_turnos` recebe batidas, marcos, papel da ata, vínculo e limites da classe. **Saída:** os `Turno` existentes, com dia, entrada, saída, marcas da pausa e estado aberto. A pausa reconhecida segue por `intervalos_do_turno`. `app/ponto/turnos.py:1177,319,485`.

A alimentação precisa usar os mesmos limites no juiz do colaborador e no caminho do motor. Hoje o primeiro usa os padrões do pareador, enquanto o segundo passa os limites da classe. `app/ponto/turnos.py:1177,1964`; `app/ponto/motor_calculo_v2.py:559-563,835-836,3310,3956`.

**Como impedir jornadas falsas de mais de 18 h:** decidir primeiro a quem pertence cada ponta. Somente depois aplicar o envelope e emitir C9. Uma saída faltante permanece em aberto quando o fechamento não está comprovado. O limite de 18 h serve à conferência, pois uma jornada real pode ultrapassá-lo pela lei vigente. `app/docs/LEIS.md:122`; `app/docs/CORTES.md:922`.

### O que esse desenho alcança nos casos já lidos

- **174 dias:** x_6 registra 53 acertos novos, 87 certos nos dois, 22 errados nos dois, 11 à parte e 1 piora. A ficha individual completa não foi fornecida. Total que o desenho acertaria [nao verificado].
- **Caso de origem, col922 20/12:** uma jornada, 525 trabalhados e zero de pausa paga. É o primeiro RED do desenho. `app/docs/CORTES.md:3072`.
- **14 casos das quatro causas anteriores:** o reconhecimento da continuidade alcança C1 a C3. C4 exige resolver a pausa com tipos invertidos. O dia segue a L-085. `app/ponto/turnos.py:308,1283-1289,1389,1474-1482`; x_8.
- **136 dias:** a volta 2 teve 54 acertos, 15 pioras, 48 erros nas duas contas, 16 sem lei e 3 de cadastro. O desenho protege os 11 dias de pausa incompleta (A/B), o dia de saída faltante (C) e os 2 de troca de vínculo (D). O dia de col820 (E) depende do motor. `app/docs/LEIS.md:82,119,122,155`; x_7. Resultado integral [nao verificado].
- **20 dias:** dos 13 acertos da volta 3, oito envolvem a parte (1), dois a pausa incompleta e três a saída posicional. Preserva-se o gabarito de col1109. Col130 29/10 entra na prova da saída posicional. `app/docs/CORTES.md:927`; `app/docs/LEIS.md:82,119,158`; x_6.

**Dependência do motor:** ainda que o juiz entregue o dia certo, a herança pode transferir o período para outro dia. Os dois casos de col820 exigem que o contrato próprio do motor elimine essa contradição. `app/ponto/motor_calculo_v2.py:2798-2826`; `app/docs/CORTES.md:3077`.

### Duas perguntas que faltam à lei

1. **Saída concorrente dentro de 26 h**, como col451 23/10 e col879 26/09. A L-087 define quem julga o papel da marca, mas o teto apenas limita a duração. Deve-se (A) manter o par em aberto quando duas interpretações subsistem, aguardando o DP, ou (B) aceitar a saída disponível quando nenhuma entrada concorrente foi comprovada? `app/docs/LEIS.md:121-122`; `app/docs/CORTES.md:922`.
2. **Pausa com tipos invertidos e ata inconclusiva**, como col220 10/11 e 12/11. A L-115 exige pausa fechada. Deve-se (A) exigir confirmação dos papéis internos pelos marcos ou pela ata, ou (B) reconhecer a pausa pela posição das quatro marcas quando houver uma única interpretação temporal? `app/docs/LEIS.md:121,158`; `app/ponto/turnos.py:897-915`.

**Teto proposto:** 120 linhas de produto, concentradas em `app/ponto/turnos.py`, e 240 de testes. Estimativa de construção [nao verificado]. O contrato do motor tem teto próprio.

## 3. Os 78 dias saem sozinhos?

**Não, com a prova disponível.** Os 14 acertos em 23 lidos são promissores, mas a mudança de pausa na volta 3 depende também do novo carimbo `_intra_posicional`, produzido pelo reconhecimento ampliado de continuidade. Isolar seu leitor não reproduz necessariamente os acertos. Volta 3 `app/ponto/turnos.py:840-843,1398-1413`; hoje `app/ponto/turnos.py:862-865`.

O x_a fornecido não discrimina individualmente os 78 dias com geometria preservada. A causa comum aos 78 permanece [nao verificado].

- Teto para eventual fatia independente: **20 linhas de produto e 80 de teste**, em `app/ponto/turnos.py:781`. Estimativa [nao verificado].
- Falta provar a independência dos produtores do carimbo, ler os 55 dias restantes pela lei e demonstrar que a fatia não altera dia, pontas, vínculo ou turno aberto. `app/docs/LEIS.md:119,159`.

## 4. O que o desenho não resolve

| Destino | Casos |
|---|---|
| Cadastro | col988 16/10, col876 08/11, col820 20/10, col899 26/09 e col949 03/11. Vigências ou jornadas cadastradas incompatíveis. L-084, L-132 (`app/docs/LEIS.md:118,155`). |
| Batida / DP | col879 26/09, col451 05/10 e 23/10, col924 13/09 e 21/09, enquanto faltar confirmação das pontas. L-087/L-088 (`app/docs/LEIS.md:121-122`). |
| Motor | col263 24/08, col911 08/09 e col788 19/12, expressamente separados pelo corte anterior. `app/docs/CORTES.md:3076`. |
| Motor | col879 16/10, herança e autorização de HE de outro dia. `app/docs/CORTES.md:978`; `app/ponto/motor_calculo_v2.py:2826`. |
| Motor | Erros de pontualidade em folga, como col1026 11/11 e col865 27/12, quando a geometria já estiver correta. L-093 (`app/docs/LEIS.md:113`). |

A classificação completa dos erros remanescentes dos 174 casos está [nao verificado]. O critério de destino é a L-099 (`app/docs/LEIS.md:124`).

## 5. Recomendação única

Ronald, aprova fechar as duas perguntas de lei antes de autorizar a construção de até 120/240 linhas no juiz existente, mantendo os 78 dias na mesma obra e a cura da herança no contrato próprio do motor? (`app/docs/CORTES.md:3077`; `app/ponto/turnos.py:1177`).

## 28/12 18:04 · sessao 46e9ede36739 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 10 | proximo: acertar o rito dos mutantes e reconferir | onde: app/docs/CORTES.md:921

**DIVERGENCIA**

1. O plano (6) antecipa a prova dos defeitos plantados à volta intermediária. A regra viva manda: “Mutante roda UMA vez por obra, na cadeia que abre o opus final”. O aval exige os defeitos plantados, mas não dispensa essa ordem. Correção mínima: RED-CERTO e testes nas voltas intermediárias, mutantes na cadeia final. (x_1_aval.txt:12; app/docs/CORTES.md:921)

**OBSERVACAO**

1. Escopo, teto, prioridade, dependência do relógio e registro da próxima fatia conferem com os anexos. O padrão escolhido consta do glossário. (x_1_aval.txt:6-14; x_3_dia_na_frente.txt:11; app/docs/GLOSSARIO.md:11)
2. Explicitar que errar o alvo de 1 s permite pousar somente com ganho de velocidade. Repetir também o caso de origem dos cinco casos decididos seguido da troca de motivo. (x_1_aval.txt:4,12-14; CLAUDE.md:46-49)
3. A comparação deve abranger todas as pessoas do alcance expandido, campo a campo, na mesma fotografia. Diferença segura o pouso. (x_1_aval.txt:8) [nao verificado]
4. O tempo duplicado está confirmado no código: `montar_casos` reparte todos os chamados e lê HE antes do corte. `_he_atual` descarta essas linhas de HE e as refaz. (app/chamados/services/resolver.py:151-155; app/chamados/services/resolver_lavrado.py:48-56)
5. Caminho compartilhado: comando → `lavrar_lista_resolver` → `fonte_lista_resolver` → `montar_casos`. A tela entra na mesma fonte por `_reconciliar`. O parâmetro desligado por padrão protege ambos os modos do comando. (app/chamados/management/commands/reconstruir_lista_resolver.py:73; app/chamados/services/lista_resolver_lavrada.py:138-143,443-454; app/chamados/services/resolver_lavrado.py:43)
6. Crédito: destino vivo vence o chamado pai. Cortar o destino indevidamente transfere o crédito ao pai. `_alcances` cobre ambos os extremos e o titular da disputa, repetindo até fechar o conjunto. (app/chamados/services/raiox.py:78-82,178-187; app/chamados/services/lista_resolver_lavrada.py:114-135)
7. Âncora: a resposta pertence ao destino ou, na sua ausência, ao chamado da disputa. O mesmo fechamento cobre essa ligação e preserva o contexto de `lidas`. (app/chamados/services/fio.py:98-119; app/chamados/services/resolver.py:231-250; app/chamados/services/lista_resolver_lavrada.py:114-135)
8. Transferência: o alcance consulta o dono atual, as referências dos avisos e as linhas antigas da projeção. Cobre a ligação entre origem e destino quando existe referência ao chamado. (app/chamados/services/resolver_lavrado.py:37-42; app/chamados/services/lista_resolver_lavrada.py:106-135)
9. Deduplicação: o crédito usa conjuntos de IDs de chamados e a partição usa mapa por ID. Não encontrei deduplicação entre pessoas nesse trecho. O teste existente exige expressamente a partição global do comando. (app/chamados/services/raiox.py:178-187; app/chamados/services/verbos.py:34-56; app/chamados/tests/test_lista_resolver_lavrada.py:275-293)
10. O restante do rito confere, incluindo import tardio, volta intermediária, certificação, pouso conjunto e limite de 30 minutos. Permanecem obrigatórios o RED evidenciado, a linha LEI-AKITA no commit e a conferência da árvore certificada. (app/docs/CORTES.md:2384-2386,3120; CLAUDE.md:62-68,150-155; .claude/skills/raias-e-pouso/SKILL.md:41-49)

**NAO VERIFICADO**

- Registro dos dois cortes novos na cópia, presença do commit do relógio no comboio e sua volta concluída em produção. [nao verificado] [nao verificado]
- Igualdade na sombra, tempos efetivos e cobertura dos vínculos existentes nos dados reais. [nao verificado]

## 28/12 17:54 · sessao d7865623248b · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: abrir leituras e conferir arquivos do construtor H | onde: .claude/skills/raias-e-pouso/SKILL.md:36

### DIVERGENCIA

Nenhuma encontrada. Os avais fornecidos emendam expressamente as restrições anteriores de construção, pouso, espera da 12 e prioridade. (app/docs/CORTES.md:3077-3082; x_1_aval.txt:10-11; x_4_a_12.txt:5-8)

### OBSERVACAO

1. Parte (1): preservar o teto de 20 linhas de produto e todas as condições de retorno previstas no aval. (x_1_aval.txt:5)
2. A entrada antecipada altera somente trabalhado e noturno, com pontualidade intacta e turno partido excluído. (app/docs/CORTES.md:927)
3. O rito de prova e pouso está correto. O checador de import tardio roda após o commit do construtor. Antes do merge, conferir os arquivos contra a árvore certificada. (app/docs/CORTES.md:2385-2387; .claude/skills/raias-e-pouso/SKILL.md:41-47)
4. A regravação exige também prova de frota depois do apply, no mesmo marco, além da medida da porta. A L-124 continua vigente. (.claude/skills/dinheiro-e-exportacao/SKILL.md:20-35; app/docs/CORTES.md:1403)
5. Causa H: incluir no pronto a prova de redução da dívida em pelo menos dois lugares. (x_1_aval.txt:14)
6. **Juiz da competência paga:** `competencia_ja_paga`, K10, responde pelos dois casos, TXT vigente ou marca externa ativa. (app/folha/services/competencia_paga.py:23-62)
7. A composição existente para cobrança já consulta a competência pelo corte da empresa, chama K10 e encaminha os excluídos ao DP. (app/chamados/services/cobranca_folha.py:72-82)
8. As leituras 6 e 7 podem abrir em paralelo, pois são somente leitura. (x_1_aval.txt:7-8,12)
9. Os arquivos autorizados para H são `app/chamados/services/disputa_emissao.py:786` e `app/escala/servico_jornada.py:220`. Confirmar ausência de arquivo comum antes de abrir o construtor. (.claude/skills/raias-e-pouso/SKILL.md:36-38)

### NAO VERIFICADO

- Interseção efetiva dos arquivos das cópias vivas da falta com abono, fila da batida, avisos da Resolver e TXT da rescisão. A cópia disponível não contém seus diffs. [nao verificado]
- Hashes dos candidatos, prova r_p2, 18 defeitos, medidas de produção e teto de 80/260 linhas da causa H. [nao verificado]
- Registro dos cortes posteriores no repositório. A conferência considerou os anexos fornecidos. [nao verificado]

## 28/12 17:50 · sessao 389433ff3291 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: entregue | testes 100 linhas (+2 removidas) | sonda 330 linhas | proximo: Code roda | onde: app/folha/tests/test_gestao_volta1.py:137

**Decisões entregues**

- D-1 e D-2. As seis situações e o desaparecimento da pessoa. `app/folha/tests/test_gestao_volta1.py:137,204`
- D-3. 0% vermelho e ausência de cálculo no W5. `app/folha/tests/test_gestao_volta1.py:231`
- D-4 a D-12. Sonda dos dois pares pelo HTML, paginação, três exceções, releitura, transação somente leitura, erro plantado e saída JSON. `app/folha/tests/_sonda_pares_da_folha.py:20,92,107,175,217,257,270,295,306`

**Defeitos a plantar para o RED**

| Teste | Mutante no produto | [nao verificado]
|---|---|
| D-1 | Em `app/folha/views_gestao.py:169`, substituir o teste de pertinência pela conservação exclusiva de `sem_escala`. |
| D-2 | Em `app/folha/views_gestao.py:169`, limpar `estado['situacao']` quando a pessoa desaparecer do recorte. |
| D-3, 0% | Em `app/templates/folha/_gestao_pessoa.html:9`, trocar `elif r.pront` por `elif r.pront and r.pront.pct`. |
| D-3, sem cálculo | Em `app/templates/folha/_gestao_pessoa.html:14`, retirar o aviso `sem cálculo`. |

**Verificação.** Sintaxe conferida em memória nos dois arquivos. Execução dos testes, mutantes e sonda [nao verificado]. [nao verificado]

**Ficou de fora.** Nenhuma entrega prevista. Zero linhas de produto alteradas. A sessão deve levar a sonda para logs.

LEI-AKITA: origem=folha/views_gestao.py:163, testemunha=ponto/services/fechamento_lista.py:52, RED=folha/tests/test_gestao_volta1.py:137, quem-mais-le=folha/views_retrato.py:298 e ponto/views.py:1121, juizes novos=0, padrao=n/a (instrumento)

## 28/12 17:40 · sessao f7ebfd67e40e · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: abrir construtor na vez autorizada | onde: app/docs/CORTES.md:2974

**DIVERGENCIA**

Nenhuma contradição comprovada com lei viva não dispensada. (CLAUDE.md:31, app/docs/LEIS.md:813)

**OBSERVACAO**

1. A retirada da espera da 12 e o segundo pouso próprio respeitam as emendas expressas de x_1 e x_3. O limite de 30 minutos permanece. (.claude/skills/raias-e-pouso/SKILL.md:41-45)
2. A comparação entre telas é prova de equivalência de apresentação, compatível com a L-110 enquanto nenhuma conta for alterada. (app/docs/LEIS.md:60,138)
3. Fechamento mora em `app/templates/base.html:153`, com rótulo na linha 157. A casca do colaborador não possui esse item. (app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:167-192)
4. A troca toca obrigatoriamente o template base e exige smoke de clique nas duas cascas antes do pouso. O código permite realizar a troca sem alterar static ou service worker. (.claude/skills/front-ui/SKILL.md:15, app/templates/base.html:153-157)
5. **Permissão:** quem possui `ver_folha` já acessa ambas as telas antigas. A nova apresenta dados dessas mesmas fontes. Histórico e rescisão também possuem portas anteriores com essa permissão. Não identifiquei categoria adicional de dado acessível. (app/ponto/views.py:1123, app/folha/views_retrato.py:302, app/folha/views.py:651, app/folha/views_rescisao.py:61-77)
6. Aprovar e reabrir continuam exigindo `editar_folha`. A tela anterior esconde Reabrir quando trancada, embora a porta aceite o ato. Preservar essa distinção. (app/ponto/views.py:1467-1493, app/templates/ponto/_fech_linha.html:61)
7. A sonda precisa interceptar somente a gravação da preferência. O usuário de leitura não pode escrever nem dentro de transação posteriormente desfeita. (bin/sonda_leitura.sh:9-16, app/folha/views_retrato.py:164, app/colaboradores/models.py:212-217)
8. Comparar efetivamente todos os lotes. A tela anterior entrega contextos diferentes na primeira página e nos lotes seguintes. (app/ponto/views.py:1113-1118,1207-1214)
9. Permanecem obrigatórios o caso de origem no navegador a 1920 e 1366, a tabela de inventário das telas, o teto de três voltas do primeiro pouso e a abertura sem aumento de tempo. (app/docs/CORTES.md:2975-2978)
10. Preservar a emenda sobre retrato desatualizado, explicando que a situação é atual e a lista por motivo pertence à foto. (app/docs/CORTES.md:2989)

**NAO VERIFICADO**

- Registro dos dois cortes de 28/12 nos documentos da cópia. [nao verificado]
- Conteúdo exato do commit cc1e1bce3, os dois testes pedidos e a releitura. [nao verificado]
- Equivalência em produção, permissões efetivamente atribuídas aos usuários e tempos de abertura. [nao verificado]

## 28/12 17:38 · sessao af007b4213c0 · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: achado | produto 150 de 160, teste 293 de 320 | proximo: Code executar REDs, mutantes e suite | onde: app/folha/export.py:139

Diff entregue na cópia, dentro dos dois tetos, sem commit ou `git add`. [nao verificado]

## Decisões

| Decisão | Entrega |
|---|---|
| D-1 | Fonte única por registro e dia, compartilhada entre minutos e datas. `app/folha/export.py:139,185,228` |
| D-2 | Exclusão exclusiva da falta aprovada coberta por abono integral vencedor. `app/folha/export.py:150` |
| D-3 | Horizonte 12/2026, competência da empresa, mapa vazio de exceções por CNPJ e respeito à guarda. `app/folha/export.py:126,130` |
| D-4 | Rateio anterior à exclusão, preservando parcelas e multiplicidade das datas. `app/folha/export.py:148,228` |
| D-5 | Reutilização dos dias inteiros carregados pelo fechamento e pelo espelho. `app/ponto/services/fechamento.py:1182`, `app/ponto/services/espelho.py:1380` |
| D-6 | Preservação dos dias decididos e apresentação do desconto histórico no cartão livre. `app/relatorios/cartao_pela_celula.py:427,443`, `app/ponto/services/espelho.py:1399` |
| D-7 | Férias contam o registro pela data inicial e examinam sua extensão inteira. `app/ferias/models.py:144`, `app/folha/export.py:170` |
| D-8 | Resumo, absenteísmo, ranking, score e alertas migrados. `app/inteligencia/resumo.py:44`, `app/relatorios/views.py:214`, `app/inteligencia/views.py:15`, `app/inteligencia/management/commands/calcular_scores.py:12`, `app/inteligencia/management/commands/gerar_alertas.py:54` |
| D-9 | Exclusão aplicada na leitura das parcelas. `app/folha/export.py:139` |

## REDs e mutantes propostos

Testes escritos em `app/folha/tests/test_falta_coberta_por_abono.py`.

| RED | Defeito literal na BASE | Mutante proposto | Teste | [nao verificado]
|---|---|---|---|
| F1 | `out[d] = out.get(d, 0.0) + m` — export.py:142 | Suprimir a condição de exclusão da parcela. | :75 |
| F2 | `for a in ausencias_na_janela(...)` — export.py:140 | Considerar qualquer abono aprovado, ignorando o vencedor. | :110 |
| F3 | `for d, m in _rateio_por_dia(a, ini, fim).items()` — export.py:141 | Retirar o dia antes de calcular o denominador. | :121 |
| F4 | `descontam_vigentes()` — export.py:181 | Estender a retirada aos demais tipos descontáveis ou aos abonos parciais. | :131 |
| F5 | `return _datas_ausencia_tipo_janela(...)` — export.py:182 | Eliminar a vigência, a exceção por empresa ou a guarda. | :148 |
| F6 | `datas_decididas = _fx_falta_janela(...)` — cartao_pela_celula.py:419 | Usar somente datas descontáveis no conjunto dos decididos ou omitir a atualização do recorte livre. | :168 |
| F7 | `.count()` — ferias/models.py:152 | Contar todos os registros ou limitar a prova de cobertura ao período aquisitivo. | :187 |
| F8 | `_min_falta_por_dia(colab, _data_ini, _data_fim)` — fechamento.py:1182 | Descartar a cobertura recebida e consultá-la novamente. | :205 |
| F9 | `out[d] = out.get(d, 0.0) + m` — export.py:142 | Consultar cobertura para cobrança, admitindo pendentes, ou restaurar o desconto integral. | :236,244 |
| D8 | `.exclude(tipo__in=sorted(abonam_vigentes())).count()` — calcular_scores.py:13 | Restaurar a contagem dos registros brutos. | :264 |

## Verificação

- Sintaxe AST dos 14 arquivos e `git diff --check` conferidos.
- Em memória, as funções extraídas da cópia reproduziram o defeito da BASE e a resposta esperada para F1–F5, F7, F8 e F9. O mutante central restaurou o desconto indevido. `app/folha/export.py:139`
- Em memória, F6 preservou o dia decidido no recorte livre. O mutante que retira o dia abonado do conjunto dos decididos voltou a abri-lo. `app/relatorios/cartao_pela_celula.py:427`
- Os três testes de `app/folha/tests/test_rescisao_periodo.py:10` passaram.
- A execução dos novos testes Django foi bloqueada pela ausência de `django.contrib`. Suíte, RED-CERTO completo, PDF, DSR e contagem real de consultas **[nao verificado]**. [nao verificado]

## Vizinhos que precisam de ajuste

Conforme a guarda do brief, permanecem para o Code:

- `app/folha/tests/_inventario_c3_mutantes.py:625` — o mutante AST precisa acompanhar a nova fonte das parcelas.
- `app/relatorios/tests/test_lavratura_parcial.py:33`, `app/relatorios/tests/test_ramo2_c15_pdf.py:197`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:279` e `app/chamados/tests/e3_lu3_apoio.py:181` — os dublês precisam expor a nova resposta por registro e dia.

Nenhuma decisão D-1 a D-8 ficou de fora. A certificação permanece pendente.

**AVISO AO RONALD** — A medida fornecida indica dois dias e 1.100 minutos potencialmente corrigíveis em dezembro, zero em janeiro e zero mudanças de faixa de férias. A medida na sombra após a cura permanece [nao verificado].

LEI-AKITA: origem=app/folha/export.py:139, testemunha=app/ponto/turnos.py:2817,2872, RED=app/folha/tests/test_falta_coberta_por_abono.py:75, quem-mais-le=folha, rescisão, fechamento, espelho, cartão, férias e inteligência, juizes novos=0, padrao=Single Source of Truth.

## 28/12 17:36 · sessao dcfee9771d3b · FOLGA-NO-RESOLVER-DIA · leitura · origem=Code

RESUMO: achado | As portas existentes comportam o botão de abono e o Desfazer | proximo: preparar o pedido do construtor após FALTA-COM-ABONO | onde: app/ponto/services/veredito_celula.py:625-650

## 1. A marca no tipo

- Modelo `TipoAusencia`, com `codigo`, `nome`, `efeito`, `exige_documento` e `ativo`. A condição é `efeito='abona'` e `exige_documento=False`. `app/ponto/models.py:567-626`.
- Cadastro administrativo em `app/templates/ponto/tipos_ausencia.html:43` e `app/templates/ponto/partials/painel_tipo_ausencia.html:28-40`. O cadastro existe somente na casca administrativa, conforme `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:15-16`.
- O POST recebe os campos em `app/ponto/views_tipos_ausencia.py:65-79`. Validar a marca e a edição de tipo anteriormente marcado dentro de `gravar_tipo_ausencia`, que já tem transação e trava da linha. `app/ponto/services/ausencia.py:2026-2054`.
- O Django admin desta cópia não registra `TipoAusencia`. `app/ponto/admin.py:1-48`.
- Próxima migration **0083**, aditiva, com marca inicialmente falsa. `app/ponto/migrations/0082_semente_desconta_parcial.py:19-21`. Conflitos com migrations de cópias vivas [nao verificado].
- Declarar o consumo do campo no contrato de configuração. `app/core/configuracao_efeito.py:129-139,253`.

## 2. O juiz de hoje

| Função | Pergunta atual |
|---|---|
| `resolver_dia_oferecido` | Dia passado, sem veto de precedência, com pergunta aberta ou último recurso e status que pede decisão? `app/colaboradores/services/calendario.py:94-104` |
| `_pode_ultimo_recurso` | Dia anterior à competência corrente, sem pergunta viva respondida? `app/colaboradores/services/calendario.py:250-255` |
| `_ofertas_da_competencia_corrente` | Quais dias passados da competência corrente têm pergunta viva sem resposta e status que pede decisão? `app/colaboradores/services/calendario.py:258-290` |

Leitores completos ao final deste levantamento.

**Novo juiz:** `abono_oferecido_no_dia`, junto ao carimbo atual em `app/colaboradores/services/calendario.py:1002`. Aproveitar a carga existente:

- Turnos e batidas, linhas 446-449 e 533-536.
- Células e vínculos, linhas 529-530.
- Perguntas e decisões projetadas, linhas 690-710.
- Cobertura para cobrança e folha, linhas 714-719 e 763-768.
- Fatos da precedência e status lavrado, linhas 733-746 e 818-819.

Todas essas referências são de `app/colaboradores/services/calendario.py`. Alimentar também o histórico de ausências rejeitadas em lote, pois `decididos_do_periodo` guarda somente a vencedora. `app/ponto/services/dia_decidido.py:588-621`.

## 3. As condições da oferta

| Condição | Autoridade existente |
|---|---|
| Trabalho previsto | `fatos_do_periodo`, campo `era_dia_previsto`, pela célula ou cálculo do vínculo. `app/ponto/precedencia.py:418-437,475-488` |
| Sem batida | Carga de turnos até o instante consultado, com batidas agrupadas pelo dia do turno. `app/colaboradores/services/calendario.py:446-449,533-536` |
| Respondeu que faltou | Decisão composta, `projecao_temporal_da_pergunta`, `pergunta_respondida` e `FALTA_DIA`. `app/chamados/juizes.py:1596-1615,1769-1779`; `app/chamados/services/materializacao.py:1307-1312` |
| Nenhuma pergunta | Ausência de linha na carga, antes do filtro de perguntas vivas. `app/colaboradores/services/calendario.py:690-710` |
| Ausência viva de outro tipo | Conjunto de ausências dos fatos da precedência, inclusive as que perderam a cobertura. `app/ponto/precedencia.py:293-300,411-414,475-488` |
| Hoje, após a entrada | `_marcos_do_dia` e `_abs_marcos`, pelo DNA do dia e vínculo. `app/ponto/services/veredito_celula.py:27-81` |

Fuso `America/Sao_Paulo`. `app/config/settings/base.py:94-96`.

Guardar a presença e a resposta de falta antes do descarte pelo juiz de pergunta viva. A pergunta materializada pode estar encerrada. `app/chamados/juizes.py:1621-1649`; `app/colaboradores/services/calendario.py:690-708`.

## 4. O clique

Caminho atual do Justificado:

1. Formulário com `tipo_ausencia`, `motivo` e `veredito`. `app/templates/ponto/partials/_veredito_dia.html:47-60`.
2. URL e `veredito_celula_view`, que lê o POST e chama o serviço por dia. `app/ponto/urls.py:59`; `app/ponto/views.py:3580-3642`.
3. `veredito_celula`, com transação, travas e guardas. `app/ponto/services/veredito_celula.py:494-544`.
4. `criar_ausencia` aprovada, fecho do fio e rollback na recusa. `app/ponto/services/veredito_celula.py:625-650`.
5. `fechar_o_fio_do_dia` encerra perguntas, lavra a célula e fecha chamados. `app/ponto/services/veredito_celula.py:183-258`.
6. Trilha por `registrar_log`. `app/ponto/services/veredito_celula.py:675-677`.

**Mudança recomendada:** distinguir o botão marcado no POST avulso, conferir novamente marca, oferta e motivo preenchido no serviço, com `ato_humano=True`. Registrar o motivo na descrição da ausência e na trilha. Hoje o motivo é condicionado à pergunta aberta e `ato_humano` ao Trabalhou avulso. `app/ponto/services/veredito_celula.py:532-544,625-677`; `app/ponto/views.py:3638`.

A guarda `motivo_que_barra_ato_humano` cobre holerite, TXT, tranca e competência guardada. `app/ponto/services/fechamento.py:2043-2105`.

## 5. Sobre a falta

`abona_sobre_falta` permite sobrepor tipo abonador à falta. `linha_que_veta` verifica todas as sobreposições. `app/ponto/precedencia.py:136-179`.

A cópia ainda soma faltas aprovadas. `app/folha/export.py:125-143`. A cobertura integral já tem autoridade em `dias_com_ausencia_de_dia_inteiro`. `app/ponto/turnos.py:2817-2830`.

**Única pergunta à função da obra dependente:** esta data, pela competência desta empresa, está alcançada pela regra que exclui o desconto da falta coberta por abono integral?

Nome final, assinatura e estado da função em construção [nao verificado].

## 6. Desfazer

A tela já permite cancelar por `decidir`. `app/ponto/views.py:2938-2965`; `app/ponto/services/ausencia.py:1259-1345`.

Sequências propostas, dentro da mesma transação:

| Caso | Chamadas |
|---|---|
| Falta aprovada por baixo | `decidir(rejeitada, cancelar=True)` para o abono; `lavrar_veredito(faltou, via='admin')`. `app/ponto/services/ausencia.py:1259-1345`; `app/ponto/portas/celula.py:1928-1959` |
| Sem falta por baixo | `decidir(rejeitada, cancelar=True)`; conservar `justificado` humano; oferecer novamente pelo juiz novo. Mesmas portas, com histórico em `app/ponto/services/dia_decidido.py:588-621` |
| Clicar novamente | `criar_ausencia` reabre a rejeitada como aguardando decisão; `decidir(aprovada)`; fechar o fio. Vale para refazer Não trabalhou. `app/ponto/services/ausencia.py:519-605,1109-1126,1277-1283,1549-1581` |
| Falta mais nova que o abono reaberto | Aprovar o abono, cancelar a falta por `decidir`, fechar o fio. `app/ponto/services/ausencia.py:1259-1345`; `app/ponto/turnos.py:2906-2922` |

A vencedora é o maior par `(data, pk)`. A implementação encontrada é `cobertura_ausencia_periodo` com `_cobertura_pura`. `app/ponto/turnos.py:2872-2922`. Função literalmente chamada `vencedora_da_cobertura` [nao verificado].

**Reabertura de pergunta e tarefa hoje:**

- O sinal pós-confirmação chama `devolver_absorvidas_da_ausencia_rejeitada`. `app/ponto/signals.py:289-312`.
- Essa função reabre perguntas absorvidas quando desaparece a cobertura viva pertinente. Aprovar o abono antes de cancelar a falta preserva a cobertura. `app/chamados/services/materializacao.py:1351-1420`.
- O encerramento administrativo por silêncio permanece sem ação. Um dia vencido sem cobertura nem pergunta pode voltar à tarefa sistêmica. `app/chamados/services/tarefa_do_dia.py:193-203,307-358`.
- O resultado funcional após Desfazer ainda precisa de prova [nao verificado].

## 7. A tela

- Perfil da pessoa: `app/colaboradores/views.py:2205-2234,2260`; `app/templates/colaboradores/calendario_partial.html:72-73`.
- Gaveta: `app/colaboradores/services/drawer.py:137-179`; `app/templates/colaboradores/partials/_drawer_diagnostico.html:37-38`.
- Grade comum às duas cascas: `app/templates/colaboradores/partials/_calendario_grade.html:10-11,152-163`.
- Botões: `app/templates/ponto/partials/_veredito_dia.html:42-60`.
- Link existente para ausência por `?registro=pk`, aproveitável para Desfazer. `app/templates/colaboradores/partials/_calendario_grade.html:110`; `app/ponto/views.py:2195-2228`.

Frases propostas conforme x_1:

- “Abona o dia, a empresa paga. Se trabalhar depois num dia de folga da escala, esse dia paga 100%.” `app/docs/LEIS.md:120,123`.
- “Cancele a falta na tela de ausências.” Antes do alcance da regra dependente [nao verificado].
- Mostrar o fato que impede o lançamento, conforme o veto existente. `app/ponto/precedencia.py:545-556,587-606`.

Recomendo limitar a alteração da tela aos contextos e templates locais. Há componente comum às duas cascas, permitindo dispensar mudanças em static, service worker e template base. `app/templates/colaboradores/partials/_calendario_grade.html:10-11,152-163`.

## 8. Quem pode

| Ação | Direito e cobrança |
|---|---|
| Resolver dia | `regularizar_batida`, `app/ponto/views.py:3584` |
| Exibir Resolver | `app/colaboradores/views.py:2219`; `app/colaboradores/services/drawer.py:21` |
| Marcar tipo | `editar_ausencias`, `app/ponto/views_tipos_ausencia.py:19-20,55-59` |
| Cancelar ausência | `editar_ausencias`, `app/ponto/views.py:2943,2465` |
| Consultar ausências | `ver_ausencias`, `app/ponto/views.py:2075-2088,2195-2198` |

Direitos da conta citada no aval [nao verificado].

## 9. Testes e contratos [nao verificado]

**Testes atuais a preservar** [nao verificado]

- Predicado do juiz e template sem segunda regra. `app/chamados/tests/test_o261_vigia_fio.py:1063-1103`.
- Respostas da competência corrente, projeção temporal e consultas em lote. `app/chamados/tests/test_e4c_f8_matriz.py:110-143`.
- Falta aprovada e Justificado exige tipo. `app/ponto/tests/test_veredito_celula.py:77-91`.
- Justificado, reabertura, avisos e rollback. `app/ponto/tests/test_veredito_view.py:110-221`.
- Permissões, calendário e lote. `app/ponto/tests/test_veredito_view.py:225-280`.
- Outra cobertura viva impede devolução da pergunta. `app/chamados/tests/test_o261_e1_ausencia_rejeitada_devolve.py:118-129`.

**Contratos**

- Portas e escritores: `app/core/tests/test_contract_portas.py:31-50`; `app/core/tests/test_contract_escritores_estado.py:60-68,223-239`.
- Ausência e tipo com escritor único: `app/ponto/tests/test_chokepoint_ausencia_gate.py:51-68`.
- Juízes: `app/core/juizes.py:754-769`; `app/ponto/tests/test_contract_juiz_ausencia.py:36-54`.
- Inscrição de juiz novo: `app/core/tests/test_selo_mapa_contrato.py:41-49`; `CLAUDE.md:74-76`.

**Moldes para navegador real**

- 5x2: `app/core/tests/test_smoke_retratar_1366.py:109-131`.
- 6x1: `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:512-538`.
- 12x36: fixture em `app/chamados/tests/test_resolver_gaveta.py:63-80`.
- Clique chegando ao POST real nas duas cascas: `app/core/tests/test_smoke_resolver_portas.py:180-215,371-409`.

Reutilizar esses moldes para provar falta respondida, sem resposta, Desfazer, Não trabalhou e abono novamente. Cobrar também ausência de consultas adicionais por dia pelo molde de `app/core/tests/test_selo_performance.py:439-493`.

## 10. Tamanho

Estimativa de linhas adicionais por seção, sem contar duas vezes os mesmos trechos [nao verificado].

| Item | Produto | Teste | [nao verificado]
|---|---:|---:|
| 1. Marca | 40 | 45 |
| 2. Juiz | 24 | 30 |
| 3. Condições | 29 | 45 |
| 4. Clique | 47 | 65 |
| 5. Falta | 8 | 20 |
| 6. Desfazer | 55 | 100 |
| 7. Tela | 34 | 35 |
| 8. Direitos | 0 | 15 |
| 9. Contratos e complemento de navegador | 5 | 30 |
| **Total estimado** | **242 / 260** | **385 / 400** |

Cabe apertado, mediante reutilização das portas, cargas e moldes encontrados. O tamanho efetivo depende do diff [nao verificado]. O teto e a volta única vêm de x_1 [nao verificado].

**leitores:**

- `resolver_dia_oferecido` — `app/colaboradores/services/calendario.py:287,1002`.
- `_pode_ultimo_recurso` — `app/colaboradores/services/calendario.py:965`.
- `_ofertas_da_competencia_corrente` — `app/colaboradores/services/calendario.py:317`.
- Campo publicado, apresentação e consulta plural — `app/colaboradores/services/calendario.py:192,200,333`.
- Grade — `app/templates/colaboradores/partials/_calendario_grade.html:155`.
- Tarefa do dia — `app/chamados/services/tarefa_do_dia.py:785-799`.
- Registro TT11 — `app/core/juizes.py:767`.
- Novo juiz previsto, somente grade e gravação [nao verificado].

**escritores:**

- Tipo — `gravar_tipo_ausencia`, `app/ponto/services/ausencia.py:2026-2054`.
- Ausência — `criar_ausencia`, `app/ponto/services/ausencia.py:519-605`.
- Decisão da ausência — `decidir`, `app/ponto/services/ausencia.py:1259-1345`.
- Veredito da célula — `lavrar_veredito`, `app/ponto/portas/celula.py:1869-1959`.
- Fecho do fio — `fechar_o_fio_do_dia`, `app/ponto/services/veredito_celula.py:183-258`.

**decisoes:**

- Registrar a autorização literal do juiz novo no CORTES, conforme `CLAUDE.md:74-76`.
- Usar configuração do tipo e validação na porta existente. `CLAUDE.md:26-38`.
- Compartilhar o novo juiz entre apresentação e gravação. `app/docs/LEIS-UI.md:23-29`.
- Preservar o DNA da escala e a natureza do abono cadastrado. `app/docs/LEIS.md:71`; `app/docs/BACKLOG.md:1334`.
- Aguardar a dependência de dinheiro. A inconsistência já está registrada em `app/docs/BACKLOG.md:2310`.

**perguntas de lei: 1**

- **Falta manual mais nova abrangendo vários dias.** Se aparecer entre Desfazer e refazer, como cancelar somente o dia que a folga deve cobrir? A porta atual decide o registro inteiro, e existe teste com falta de vários dias. `app/ponto/services/ausencia.py:1328-1345`; `app/ponto/tests/test_criar_ausencia.py:56-59`. A candidata L-088 define o significado e o custo da falta por dia, mas não define o fracionamento de um registro. `app/docs/LEIS.md:122`. Os itens de x_1 sobre cancelamento e preservação dos outros dias precisam de interpretação conjunta nesse caso. Ocorrência em produção [nao verificado].

## 28/12 17:34 · sessao a17e5f25252c · - · - · origem=Ronald (tmux)

Itens 4 e 6 conferidos e comunicados.

- **Clique:** formulário → `veredito_celula_view` → `veredito_celula` → `criar_ausencia` → `fechar_o_fio_do_dia` → trilha. O botão novo deve exigir motivo e guarda do ato humano dentro da transação. `app/templates/ponto/partials/_veredito_dia.html:47-60`, `app/ponto/views.py:3580-3642`, `app/ponto/services/veredito_celula.py:494-544,625-677`.
- **Desfazer:** pela porta `decidir`. Refazer exige `criar_ausencia` para reabrir a linha rejeitada, seguido de `decidir(aprovada)`. Na falta mais nova, aprovar o abono antes de cancelar a falta. `app/ponto/services/ausencia.py:604,1259-1345,1549-1581`, `app/ponto/turnos.py:2872-2922`.
- **Reabertura:** o consumidor pós-commit devolve perguntas absorvidas somente quando nenhuma outra ausência viva cobre o dia. A decisão de silêncio do administrador permanece encerrada na tarefa. `app/ponto/signals.py:289-312`, `app/chamados/services/materializacao.py:1351-1420`, `app/chamados/services/tarefa_do_dia.py:193-203`.
- **Questão residual:** falta manual mais nova de vários dias, porque cancelá-la pela porta existente altera o período inteiro. O fluxo normal do Não trabalhou cria um único dia. `app/ponto/tests/test_editar_cancelar_ausencia.py:51-63`, `app/ponto/services/veredito_celula.py:626`.
- **Estimativa:** 85–125 linhas de produto e 160–230 de testes para estes dois itens. [nao verificado]. [nao verificado]

## 28/12 17:34 · sessao e9a60bbdda12 · - · - · origem=Ronald (tmux)

2. TT11 preservado. `resolver_dia_oferecido` exige passado, status que pede decisão, ausência de recusa de precedência e pergunta aberta ou último recurso. `_pode_ultimo_recurso` limita o recurso à competência anterior. `_ofertas_da_competencia_corrente` consulta C6 e D4 em lote para perguntas sem resposta. `app/colaboradores/services/calendario.py:94–104,250–290`.

Leitores de produção:

- Calendário e apresentação C19. `app/colaboradores/services/calendario.py:192,200,287,965,1002`.
- Consulta plural e tarefa do dia. `app/colaboradores/services/calendario.py:317,333`; `app/chamados/services/tarefa_do_dia.py:785–799`.
- Grade compartilhada. `app/templates/colaboradores/partials/_calendario_grade.html:155`.
- Registro do juiz. `app/core/juizes.py:752,767`.

Novo juiz junto ao carimbo de `1002`, alimentado pela carga de turnos, células, vínculos, perguntas, precedência e coberturas já existentes. `app/colaboradores/services/calendario.py:446–449,529–536,690–719,733–768,818–819`.

3. Condições:

- Trabalho previsto mediante `era_dia_previsto`, vindo da célula soberana ou cálculo do vínculo. `app/ponto/precedencia.py:418–437,475–488`.
- Sem batida mediante turnos do dia até o instante da consulta. `app/ponto/status_dia.py:283`; `app/colaboradores/services/calendario.py:533–536`.
- Resposta de falta pela decisão composta, projeção temporal, `pergunta_respondida` e escape `FALTA_DIA`, antes do descarte de perguntas mortas pelo C6. `app/colaboradores/services/calendario.py:690–710`; `app/chamados/juizes.py:1596–1649,1769–1779`; `app/chamados/services/materializacao.py:1307–1312`.
- Nenhuma pergunta pela ausência de linha na mesma carga de perguntas. `app/colaboradores/services/calendario.py:690–692`.
- Qualquer ausência viva pelo conjunto de tipos da A2, inclusive as que perderam na precedência. `app/ponto/precedencia.py:293–300,411–414,475–488`. Veto pela porta existente, que nomeia a ausência ou folga avulsa. `app/ponto/precedencia.py:545–556,587–606`.
- Entrada prevista mediante `_marcos_do_dia(carga=)` e `_abs_marcos`, usando o DNA e o vínculo do dia. `app/ponto/services/veredito_celula.py:27–81`. Fuso `America/Sao_Paulo`. `app/config/settings/base.py:94`.

5. `abona_sobre_falta` permite abono sobre falta, e `linha_que_veta` exige que todas as sobreposições sejam permitidas. `app/ponto/precedencia.py:136–179`. A pergunta à obra dependente é se a data, pela competência da empresa, está alcançada pela regra de exclusão da falta coberta por abono integral. Assinatura entregue [nao verificado]. A cópia ainda soma faltas aprovadas. `app/folha/export.py:125–143`.

A cobertura integral aceita tipo que admite horas quando o lançamento não tem minutos parciais. `app/ponto/turnos.py:2678–2693,2817–2830`.

Testes de preservação do juiz em `app/colaboradores/tests/test_e4cal_l1_r8_resolver_pela_lavra.py:59–101`, `app/colaboradores/tests/test_calendario_eh_trabalho_le_a_celula.py:62–78` e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:832–907`. Performance atual cobre calendário e diferença entre um e três dias pendentes, com fixture 12x36. `app/core/tests/test_selo_performance.py:439–493`.

## 28/12 17:34 · sessao 891fbecc8b2a · - · - · origem=Ronald (tmux)

- **Marca do tipo:** `efeito='abona'` e `exige_documento=False`, em `app/ponto/models.py:586-589,624-626`. Validar criação e edição na porta atômica `gravar_tipo_ausencia`, em `app/ponto/services/ausencia.py:2026-2054`.
- **Cadastro:** `app/ponto/views_tipos_ausencia.py:55-97`, `app/templates/ponto/partials/painel_tipo_ausencia.html:28-40`. Existe somente na casca administrativa, conforme `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:15-16`. Não encontrei registro de `TipoAusencia` no Django admin (`app/ponto/admin.py:1-48`).
- **Migration:** próxima 0083, a partir de `app/ponto/migrations/0082_semente_desconta_parcial.py:19-21`. Nenhuma 0083 encontrada nos caminhos examinados das outras cópias. Estado vivo e conflitos futuros [nao verificado].
- **Tela:** grade compartilhada pelas duas cascas (`app/templates/colaboradores/partials/_calendario_grade.html:10-11,152-163`), botões em `app/templates/ponto/partials/_veredito_dia.html:42,59-60`. Contextos do perfil e da gaveta em `app/colaboradores/views.py:2219-2234` e `app/colaboradores/services/drawer.py:151-179`. Link existente para ausência por registro na grade, linha 110.
- **Direitos:** resolver `regularizar_batida` (`app/ponto/views.py:3584`), marcar tipo `editar_ausencias` (`app/ponto/views_tipos_ausencia.py:19-20,57-59`), cancelar `editar_ausencias` (`app/ponto/views.py:2943`), consultar `ver_ausencias` (`app/ponto/views.py:2075-2088`). Direitos da conta real [nao verificado].
- **Estimativas:** item 1, 35–45 linhas produto e 40–55 teste. Item 7, 30–42 produto e 30–50 teste. Item 8, 0–3 produto e 15–25 teste. Estimativas de construção [nao verificado]. [nao verificado]

## 28/12 17:34 · sessao eed85c1d7781 · ORDEM-VIVA-1912-1012 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: acertar a fila | onde: .claude/skills/paradas-e-avais/SKILL.md:40

**DIVERGENCIA**

Nenhuma encontrada. A retirada das esperas está expressamente autorizada pelo aval fornecido e respeita o escopo literal (CLAUDE.md:31-32).

**OBSERVACAO**

1. A ordem por dependência de código está autorizada. Preservar os tetos, os casos de origem, os mutantes e os censos obrigatórios (CLAUDE.md:46-48,176-178).

2. Aplicar o POUSO-REGRAVA a todo pouso que mudar conta de folha. Dia anteriormente correto que passe a errado continua segurando o pouso (.claude/skills/dinheiro-e-exportacao/SKILL.md:30-35; CLAUDE.md:166-170).

3. A marca de pagamento da 12 libera a espera para gerar rescisões elegíveis. A própria competência 12 permanece excluída dos arquivos de rescisão pela regra de prevenção de pagamento duplicado (app/docs/CORTES.md:2253).

4. Conferir também a leitura de HE da gaveta da Resolver e o descanso depois da meia-noite, ambos alcançados pela EMENDA (app/docs/CORTES.md:2573; app/docs/BACKLOG.md:2961).

5. Não encontrei outra espera viva fora do alcance do plano. As esperas da janela do registro constam como cumpridas, e as listas ao DP continuam úteis (app/docs/CORTES.md:2780-2785,2808-2812,1020,1495).

6. Caminho da tela: Administração → Folha → Competências pagas fora do sistema → Adicionar (app/config/urls.py:24; app/folha/models.py:93; app/folha/admin.py:42).

7. Sem TXT vigente, `competencia_entregue` responde falso. A marca externa faz `competencia_ja_paga` responder verdadeiro e retira a cobrança da folha paga (app/folha/export.py:670-709; app/folha/services/competencia_paga.py:58-62; app/chamados/services/cobranca_folha.py:78-82).

8. A guarda contém somente a 09/2026. A porta do TXT da competência seguinte exige o carimbo da própria competência, sem exigir a entrega da anterior (app/ponto/services/fechamento.py:39-53; app/folha/porta_export.py:1377-1417).

9. O cron continua medindo a competência anterior enquanto estiver sem TXT vigente, inclusive depois da marca de pagamento. Mede a anterior antes da corrente (app/ponto/services/he_pendente_lavrado.py:330-346; app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:85-95).

10. Existe risco de o ensaio ultrapassar o corredor de 250 minutos. O código recusa o render quando a duração medida excede o espaço disponível (app/config/crons.py:242-249,291-309).

**NAO VERIFICADO**

- Os avais FALTA-COM-ABONO, AVISOS-ULTIMA-VOLTA, TXT-ULTIMA-VOLTA e DIA-PARTE-UM de 28/12 não foram localizados na cópia. [nao verificado]
- Dependência efetiva entre as cópias, estado atual das provas e do comboio. [nao verificado]
- Marcações existentes em produção, duração real do ensaio e quantas noites ainda cabem. [nao verificado]

## 28/12 17:31 · sessao 53aef5adca18 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | produto 12 de 15, teste 36 de 40 | proximo: Code executar RED-CERTO da D-1 e encaminhar saldo da D-2 | onde: app/ponto/signals.py:175

## Decisões

- **D-1 — Implementada.** O aviso 1 exige nascimento ou alteração efetiva de campo da apuração. A comparação reaproveita a versão anterior já carregada. O julgamento da célula continua em todos os casos. `app/ponto/signals.py:43-45,175-186`.
- **D-2 — Pendente pelo aval da D-4.** O INSERT continua na transação original da porta. `app/ponto/registro_batida.py:230-233`.
- **D-3 — Censo dos cinco receptores realizado.** Resultado abaixo.
- **D-4 — Aplicada pelos seguintes três motivos.** [nao verificado]
  1. O `SELECT pg_notify` tem erro engolido sem savepoint próprio. `app/ponto/realtime.py:42-46`.
  2. O receptor de onboarding, fora da lista autorizada, pode propagar erro SQL e desfazer a batida. `app/colaboradores/signals.py:87-102`.
  3. O atomic externo prolongaria as travas das escritas do núcleo e dos reconciliadores. `app/ponto/nucleo.py:61-64`, `app/chamados/services/fecho_runtime.py:164-172`.

## D-3 — Receptores de `post_save`

Consequências previstas caso se acrescentasse somente o atomic externo da D-2.

| Receptor | Consequência de falha SQL para a batida |
|---|---|
| Núcleo | Risco de rollback por falha na leitura anterior ao atomic interno. `app/ponto/nucleo.py:45,61`, `app/ponto/signals.py:20-34`. |
| Realtime | Risco de transação abortada após erro SQL engolido. `app/ponto/realtime.py:42-46`. |
| Cartório | O juiz pode abortar a transação. O INSERT do aviso possui isolamento próprio. `app/ponto/signals.py:105-120`, `app/chamados/services/lista_resolver_lavrada.py:383-401`. |
| Reconciliador | Tanto a reconciliação quanto o fechamento de adesão têm caminhos de erro engolido sem isolamento integral. Risco de rollback. `app/ponto/signals.py:269-292`. |
| Onboarding | Erro propagado desfaria o INSERT da batida. `app/colaboradores/signals.py:87-102`, `app/colaboradores/services/colaborador.py:126-137`. |

## RED-CERTO

| RED | Defeito literal anterior | Resultado exigido após a cura |
|---|---|---|
| V1 | `com_fato=True` na gravação da selfie. `app/ponto/signals.py:177` da base. | Foto gravada e avisos iguais a `[dia]`. `app/api/tests/test_api_bater_pwa.py:108-112`. |
| V2 | `batida=True` incondicional. `app/ponto/signals.py:178` da base. | Anotações conservam `avisos.count() == 1`. Mudanças de tipo e horário acrescentam avisos. `app/chamados/tests/test_avisos_resolver_chamados.py:133-158`. |
| V3 | `with _batida_que_agenda_mensal(colaborador, timestamp)` sem atomic. `app/ponto/registro_batida.py:230`. | Pendente pela D-4. O teste existente fornece atomic externo. `app/chamados/tests/test_avisos_resolver_chamados.py:499-504`. |
| V4 | `usando_savepoint=None` no julgamento da batida. `app/ponto/signals.py:100,185-186`. | Pendente pela D-4. Existe guarda de falha SQL do aviso na retratação. `app/chamados/tests/test_avisos_resolver_chamados.py:181-197`. |
| V5 | Contagem existente de `3 * esperado` para SQL dos avisos. `app/ponto/tests/test_selo_chokepoint_escrita.py:334`. | Acréscimo previsto de zero consultas com a D-1. Medição efetiva [nao verificado]. |

### Mutantes para o Code

- **V1 e V2:** substituir o cálculo de `fato` por `fato = True`. Deve ressurgir o aviso duplicado. `app/ponto/signals.py:183-184`.
- **V2:** substituir por `fato = created`. Devem faltar os avisos das alterações reais. `app/chamados/tests/test_avisos_resolver_chamados.py:153-158`.
- **V2:** retirar `campos &= update_fields`. A alteração em memória excluída da gravação parcial produzirá aviso indevido. `app/ponto/signals.py:182`, `app/chamados/tests/test_avisos_resolver_chamados.py:147-152`.

### V5 — Tetos antes e depois

| Cenário | Antes | Depois previsto |
|---|---:|---:|
| Sem pergunta | 26 | 26 |
| Três perguntas | 62 | 62 |
| Órfã vetada | 32 | 32 |
| Um furo fecha | 254 | 254 |
| Três furos fecham | 318 | 318 |
| Um furo fica | 148 | 148 |
| Três furos ficam | 226 | 226 |

Tetos preservados em `app/ponto/tests/test_selo_chokepoint_escrita.py:110-111,218,254,277,293,298`. A contagem executada antes e depois está [nao verificado].

**LEI-AKITA:** origem=app/ponto/signals.py:175, testemunha=aviso 1, RED=V1 a V5 conforme D-4, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:459, juízes novos=0, padrão=Architectural Invariants + Fitness Functions.

**Conferência:** diff sem erros de whitespace e sintaxe AST dos três arquivos alterados. Suíte, REDs executados, mutantes, latência, atomicidade e produção [nao verificado]. [nao verificado]

## 28/12 17:30 · sessao 51603cefc66f · ORDEM-VIVA-1912-1012 · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | observacoes 10 | proximo: completar o plano | onde: x_1_aval.txt:4

**DIVERGENCIA**

1. O item 1 do plano omite a dispensa do prazo de estar no ar antes do TXT. O aval o derruba expressamente. Acrescentar essa dispensa. x_1_aval.txt:4; CLAUDE.md:31.
2. Faltam duas entregas obrigatórias do aval: a linha com o caminho da tela de pagamento externo e o aviso no topo do RELATO com obras, pendências e ordem. Acrescentar ambas. x_1_aval.txt:8; x_1_aval.txt:15.
3. A medida da madrugada precisa informar também quantas noites ainda cabem. Completar o item 6. x_1_aval.txt:10.

**OBSERVACAO**

1. O corte em si é compatível com a lei viva. Preserva os `!`, as provas e a decisão técnica da ordem. CLAUDE.md:194; .claude/skills/paradas-e-avais/SKILL.md:40.
2. Preservar os trabalhos em andamento e o comboio já montado. x_1_aval.txt:9; x_1_aval.txt:12.
3. A conta de admitido depois ainda precisa passar pela ENTRADA-DE-OBRA. app/docs/CORTES.md:2742.
4. Outra espera viva fora da EMENDA e da fila nominal do plano: TOLERANCIA-SEM-LEITOR, incorporada à obra do juiz do turno. Já alcançada pelo item (1) do aval. app/docs/BACKLOG.md:1870.
5. A ordem entre Folha e rescisão precisa respeitar a dependência efetiva das cópias. app/docs/CORTES.md:2976.
6. Todo pouso que mudar conta deve cumprir o POUSO-REGRAVA. Dia anteriormente certo que passe a errado continua bloqueando. .claude/skills/dinheiro-e-exportacao/SKILL.md:30; x_1_aval.txt:7.
7. A guarda contém somente 09/2026. A porta de exportação consulta o carimbo da própria competência. A ausência do TXT da 12 não bloqueia diretamente a 01. app/ponto/services/fechamento.py:39; app/folha/porta_export.py:1393.
8. O cron mede a competência corrente e a anterior enquanto esta não tiver TXT vigente. A 12 permanece nessa varredura até deixar de ser a anterior imediata. app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:92; app/ponto/services/he_pendente_lavrado.py:344.
9. A marca de pagamento externo responde pelo K10 e retira a cobrança. O K6 continua sem entrega. A trava da rescisão mantém a exclusão dos valores já pagos. app/folha/services/competencia_paga.py:58; app/chamados/services/cobranca_folha.py:79; app/docs/CORTES.md:2253.
10. O risco automático é o tempo do ensaio. Se a duração ultrapassar o corredor, o render do cron recusa e a falta de ensaio verde pode barrar o deploy. app/config/crons.py:302; bin/deploy.sh:144.

**NAO VERIFICADO**

- Textos integrais de FALTA-COM-ABONO, AVISOS-ULTIMA-VOLTA, TXT-ULTIMA-VOLTA e DIA-PARTE-UM de 28/12. [nao verificado]
- Estado real das cópias, duração atual do ensaio e selos em produção. [nao verificado]

## 28/12 17:29 · sessao 6075a33b7537 · FOLGA-NO-RESOLVER-DIA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: registrar o corte e preparar o pedido do construtor | onde: CLAUDE.md:255 [nao verificado]

**DIVERGENCIA**

Nenhuma encontrada nas regras vivas conferidas. (CLAUDE.md:74,130,197 e 255)

**OBSERVACAO**

1. O-FOLGA-DIA-ERRADO permanece respeitada. O abono cadastrado não altera a escala nem cria veredito de folga. (app/docs/BACKLOG.md:1334)
2. A célula soberana permanece respeitada. `lavrar_veredito` permite trocar a decisão humana sem alterar o DNA da escala. (app/ponto/portas/celula.py:1928–1959)
3. O juiz novo está expressamente autorizado. Registrar sua frase literal e preservar todos os leitores do juiz anterior, inclusive a tarefa do dia. (CLAUDE.md:74; app/chamados/services/tarefa_do_dia.py:785)
4. As duas funções de oferta confirmam o relato do aval. Na competência corrente, a oferta depende de pergunta viva sem resposta. `FALTA_DIA` materializa falta aprovada. (app/colaboradores/services/calendario.py:250–290; app/chamados/services/materializacao.py:1310)
5. O Justificado cria ausência aprovada e fecha o fio. Hoje o motivo só é obrigatório com pergunta aberta, e a guarda `motivo_que_barra_ato_humano` depende de `ato_humano`. Os botões novos precisam das duas garantias. (app/ponto/services/veredito_celula.py:532–544,625–650)
6. O rito da ausência aprovada cabe nas portas existentes. `abona_sobre_falta` permite a sobreposição, mas o desconto ainda soma faltas aprovadas nesta cópia. (app/ponto/precedencia.py:136–164; app/folha/export.py:125–143)
7. Refazer é possível hoje mediante duas operações na mesma transação: `criar_ausencia` reabre a mesma linha como aguardando decisão, depois `decidir` aprova. A aprovação direta da rejeitada é recusada pela porta. Vale também para refazer Não trabalhou. (app/ponto/services/ausencia.py:604,1126,1277,1567)
8. A ordem do item (6) está correta. Vence o maior par `(data, pk)`. Aprovar o abono antes de cancelar a falta mais nova também preserva a proteção contra reabertura das perguntas absorvidas. (app/ponto/turnos.py:2887–2922; app/chamados/services/materializacao.py:1362–1377)
9. Os direitos existentes são `regularizar_batida` e `editar_ausencias`. (app/ponto/views.py:3584,2943)
10. O rito do plano é compatível com a construção e o pouso. Se a cópia estiver empilhada, executar o import tardio com as duas bases previstas no corte vigente. (CLAUDE.md:330–333; app/docs/CORTES.md:2385)

**NAO VERIFICADO**

- Conteúdo do item (5) do FALTA-COM-ABONO-2812-1710, estado das dependências e ordem real da fila. [nao verificado]
- Direitos da conta citada, cadastro real e números das sondas. [nao verificado]
- Resultado funcional do caso de origem e do Desfazer, reservado à prova da construção. [nao verificado]

## 28/12 17:25 · sessao 4c54b914f3ef · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 376 de 400, teste 549 de 550 | proximo: Code conferir RED, mutantes e suíte | onde: app/core/credenciais.py:271

### Construção

| Decisão | Entrega |
|---|---|
| D-1 | Modelo de marca persistente, escritor exclusivo e migration aditiva. `app/core/models.py:386`, `app/core/portas.py:468` |
| D-2 | Semeadura em lote com corte de 10/09/2026 e reversão. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:9` |
| D-3 | Juiz existente consulta a marca e conserva a regra pessoal e a exceção public. `app/colaboradores/mixins.py:271` |
| D-4 | Carimbo na sessão pelo sinal de login e pelo diagnóstico. `app/core/signals.py:82`, `app/core/management/commands/health_crawl.py:88` |
| D-5 | Middleware de cobrança e encaminhamento da troca pelo admin. `app/core/middleware.py:7`, `app/config/urls.py:25` |
| D-6 | Tela de troca com estrutura própria, Sair visível e sem pedidos de fundo dispensáveis. `app/core/views.py:330`, `app/templates/core/trocar_senha.html:7` |
| D-7 | Guardas no login, renovação e emissão WebView. `app/api/views.py:129,236,3045`, `app/api/views_core.py:179,216` |
| D-8 | SSE consulta a marca na sessão persistida e verifica a sobrevivência da sessão durante a conexão. `app/sse_server.py:35,105` |
| D-9 | Redefinir e Exigir implementados no serviço, preservando `last_login`. **Pendente a apresentação da recusa na tela antiga.** `app/core/credenciais.py:277,303,324` |
| D-10 | Criação digitada e gerada com marca, nas duas portas. `app/core/views_usuarios.py:322`, `app/core/admin.py:193` |
| D-11 | Mínimo e diferença da senha centralizados. `app/core/credenciais.py:61,67` |
| D-12 | Bloqueio da conta ligada, trilha estrita, retorno e histórico do desligamento. `app/core/credenciais.py:352`, `app/colaboradores/services/desligamento.py:244,271` |
| D-13 | Guarda de privilégio preservada nos novos atos. `app/core/credenciais.py:90,277,352` |

### RED-CERTO

Testes escritos para certificação pelo Code. Execução do RED, mutantes e GREEN **[nao verificado]**. [nao verificado]

| RED | Defeito literal antes | Cura e mutante a aplicar |
|---|---|---|
| S1 | `user.last_login = None` | Restaurar essa atribuição no reset ou suprimir a cobrança do middleware. `app/core/tests/test_senha_da_conta_de_gestao.py:60`, `app/core/tests/test_smoke_senha_da_conta.py:63` |
| S2 | `return user.last_login is None` | Restaurar a expressão no juiz do tenant em lugar da consulta à marca. `app/colaboradores/mixins.py:280`, `app/core/tests/test_senha_da_conta_de_gestao.py:80` |
| S3 | `return self.get_response(request)` sem guarda de troca | Antecipar esse retorno no middleware, inserir consulta incondicional no caminho sem marca e retirar `not dados.get('troca_obrigatoria_conta')` no SSE. `app/core/middleware.py:7`, `app/sse_server.py:60`, `app/core/tests/test_senha_da_conta_de_gestao.py:88,111,126` |
| S4 | Serviço Exigir inexistente na BASE | Suprimir `_marcar_troca(user, request)` ou o `evento('exigir_troca_senha_adm', ...)`. `app/core/credenciais.py:303`, `app/core/tests/test_senha_da_conta_de_gestao.py:141` |
| S5 | Reset sem invalidação explícita das sessões | Suprimir `revogar_acesso_web(user)` ou a recusa de login pessoal. `app/core/credenciais.py:277,324`, `app/core/tests/test_senha_da_conta_de_gestao.py:155` |
| S6 | `u.last_login = None` como marca de criação | Retirar `credenciais.marcar_conta_criada(...)` de cada porta de criação. `app/core/views_usuarios.py:322`, `app/core/admin.py:193`, `app/core/tests/test_senha_da_conta_de_gestao.py:180` |
| S7 | `len(senha_nova) < 6` | Fixar o mínimo em `6`, eliminar a comparação com a senha atual ou impor `8` ao colaborador. `app/core/credenciais.py:56,67`, `app/core/tests/test_senha_da_conta_de_gestao.py:202,228` |
| S8 | `tokens = get_tokens(user)` sem guarda da marca | Eliminar as guardas `colab is None and _precisa_trocar_senha(user)` nas duas APIs, ou a guarda equivalente no WebView. `app/api/views.py:129,236,3045`, `app/core/tests/test_senha_da_conta_de_gestao.py:259` |
| S9 | Semeadura inexistente na BASE | Retirar o filtro do corte, a exclusão do colaborador, a retirada por troca posterior ou a inclusão por acesso nulo. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:9`, `app/core/tests/test_senha_da_conta_de_gestao.py:294` |
| S10 | `credenciais._gravar_acesso(conta, colaborador, False, request, 'desligamento')` como único bloqueio | Suprimir o bloqueio ligado, trocar `estrito=True` por `estrito=False` ou retirar as proteções especiais. `app/core/credenciais.py:352`, `app/colaboradores/tests/test_desligamento_bloqueia_conta.py:52,55,58,73,80` |
| S11 | Ausência da nova prova de sigilo | Incluir `senha_temp` na trilha ou devolver a senha digitada na mensagem de erro. `app/core/credenciais.py:324`, `app/core/tests/test_senha_da_conta_de_gestao.py:278` |

### Testes antigos ajustados [nao verificado]

- `app/core/tests/test_criar_usuario_senha.py:29` — marca nas duas criações e limites de senha.
- `app/core/tests/test_novo_usuario_admin.py:88` — prova da marca persistente.
- `app/core/tests/test_u3c_ficha_acoes.py:28` — preservação do último acesso após Redefinir.
- `app/core/tests/test_chave_contas.py:166,347` — recusa do reset híbrido, preservação da prova da promoção e inclusão da marca no retrato das escritas.

### Achados e vizinhos

- **Recusa na tela antiga.** O servidor devolve a indicação do cadastro da pessoa. O JavaScript exibe literalmente `showToast('Falha ao redefinir.', 'erro')`, descartando a mensagem recebida. Falta ajustar `app/templates/core/config/usuarios_ad.html:228`, caminho fora da lista autorizada.
- **Ordem de travas.** `ligar_conta` consulta a situação antes de travar a conta. `desligar_conta` trava a ligação antes das contas. Ambos permanecem pendências de concorrência conforme D-12. `app/colaboradores/services/estrutura.py:408,448-461`.
- **Leitor de Atividades.** O verbo `exigir_troca_senha_adm` precisa entrar no registro previsto para a T1/T2. `app/core/atos_de_gestao.py:376-382`.
- **Inventário e selos.** Conferência pendente do modelo novo e da rota de troca do admin. `app/core/tests/test_censo_escritas.py:326`, `app/core/tests/test_contract_portas.py:38`, `bin/inventario_pessoal_dos_modelos.py:52`.
- **SSE.** A leitura mínima decodifica o JSON base64, inclusive comprimido, da sessão assinada obtida diretamente do banco. A assinatura criptográfica não é verificada pelo processo SSE. `app/sse_server.py:35-60`.

### Conferência

- AST dos 25 arquivos Python analisado e `git diff --check` sem apontamentos.
- Suíte, RED pelo motivo certo, mutantes, migration aplicada, Chromium, contagens de produção e APROVA-DIFF **[nao verificado]**. [nao verificado]

A entrega permanece abaixo dos dois tetos. O achado da mensagem da tela antiga impede declarar D-9 integralmente concluída. `app/templates/core/config/usuarios_ad.html:228`.

## 28/12 17:19 · sessao c535eeeff7b3 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: achado | A folha soma registros de falta que perderam na cobertura do dia; há leitores diretos, leitores do gravado e um caminho adicional no cartão de período livre | proximo: unificar a leitura em uma porta de folha, com vigência fixa por empresa | onde: app/folha/export.py:125

## 1. Os leitores

### Folha, rescisão e cartão

| Sítio | O que lê hoje e contexto disponível | Veredito |
|---|---|---|
| app/folha/export.py:71 | Registros aprovados que intersectam o período. | NAO MUDA. Conserva a seleção de registros. |
| app/folha/export.py:125 | Soma minutos dos tipos que descontam. Recebe período, precisa receber empresa e cobertura. | PASSA A LER A REGRA. |
| app/folha/export.py:169 | Expande e lista todas as datas descontáveis. Período livre. | PASSA A LER A REGRA. |
| app/folha/export.py:184 | Converte empresa e competência em janela. | PASSA A LER A REGRA pela porta anterior. |
| app/folha/export.py:215,853 | Monta 8792 com `len(datas)` e uma linha 11 por data. Recalcula datas ao emitir. | PASSA A LER A REGRA. A montagem permanece. |
| app/folha/export.py:1183 | Homologação da rubrica de falta. Empresa e competência disponíveis. | PASSA A LER A REGRA. |
| app/folha/export.py:419,467 | Rubricas de horas do fechamento. O reflexo do DSR é calculado no Domínio. | NAO MUDA. |
| app/folha/services/rescisao.py:103,128 | Datas descontáveis do início da competência até o desligamento, limitadas aos dias encerrados. Empresa disponível. | PASSA A LER A REGRA. |
| app/folha/services/rescisao.py:107,129 | Relação histórica de ausências aprovadas. | NAO MUDA. |
| app/relatorios/cartao_pela_celula.py:73,85 | Datas recalculadas e horas fornecidas pelo fechamento. Empresa e competência disponíveis. | PASSA A LER A REGRA nas datas. |
| app/relatorios/cartao_pela_celula.py:119,140,178 | Datas recalculadas e horas da lavratura diária. Aceita período livre. | PASSA A LER A REGRA nas datas. |
| app/relatorios/cartao_pela_celula.py:419,425,473 | Datas de falta, resumo parcial e dias em aberto. | PASSA A LER A REGRA, preservando os dias decididos. |
| app/relatorios/pdf_espelho.py:241,479 | Recebe o espelho e imprime dias e horas. | PASSA A LER A REGRA por `folha_manda`. |

**Rescisão e TXT:** o TXT mensal exclui quem sai pelo módulo próprio da rescisão. As rotas encontradas na cópia oferecem posição, lista, histórico e PDF. TXT específico da rescisão [nao verificado]. app/folha/export.py:54,985; app/folha/urls.py:13.

### Ponto, telas e app

| Sítio | O que pergunta | Veredito |
|---|---|---|
| app/ponto/services/fechamento.py:933,1181 | Minutos de falta por dia. Já possui empresa, competência, cobertura folha e dias inteiros. | PASSA A LER A REGRA, entregando a cobertura carregada. |
| app/ponto/services/dia_pago.py:149,292 | Recebe o mapa de faltas e grava horas. | LE O GRAVADO nos consumidores. O escritor recebe o mapa corrigido. |
| app/ponto/services/dia_decidido.py:348 | Dias com furo, órfãs ou turno aberto ainda sem decisão. | NAO MUDA o derivador. Corrigir o conjunto recebido. |
| app/ponto/services/efeito_ausencia.py:29 | Dias justificados, suprimidos, inteiros e abono parcial. | JA SEGUE A COBERTURA. |
| app/escala/utils.py:1289 | Classificação do dia pela ausência vencedora. | JA SEGUE A COBERTURA. |
| app/ponto/status_dia.py:288,307 | Estado lavrado da célula e classificação do dia. | LE O GRAVADO ou JA SEGUE A COBERTURA, conforme a entrada. |
| app/colaboradores/services/calendario.py:718,867,1010 | Palavra do dia, rubricas lavradas e contagem de estados. | JA SEGUE A COBERTURA e LE O GRAVADO. |
| app/ponto/services/espelho.py:609,1354,1376 | Cobertura do dia e totais, incluindo caminho de período livre. | PASSA A LER A REGRA por `folha_manda`. |
| app/colaboradores/services/situacional.py:117 | Presença, adesão, turnos, disputas e justificativas pendentes. | NAO MUDA. |
| app/folha/retrato_folha.py:135,1364 | Retrato e causas gravadas. | LE O GRAVADO. |
| app/api/views.py:1560 | Estado do dia e palavra do espelho para o app. | JA SEGUE A COBERTURA e LE O GRAVADO. |
| app/api/views.py:1867 | Últimos registros de ausência, status e minutos originais. | NAO MUDA. Histórico de atos. |
| app/ponto/views.py:2195,2253 | Lista administrativa de ausências e seus efeitos individuais. | NAO MUDA. Permite ao DP localizar os registros. |
| app/ponto/services/dias_em_aberto.py:80 | Conta os dias em aberto publicados pelo espelho/PDF. | PASSA A LER A REGRA indiretamente. |

### Inteligência, comandos e férias

| Sítio | Pergunta e unidade atual | Veredito recomendado |
|---|---|---|
| app/inteligencia/resumo.py:40,44 | Quantidade de registros aprovados que descontam, sem janela de competência. | PASSA A LER A REGRA. Registro continua contado enquanto tiver dia descontável. |
| app/inteligencia/management/commands/calcular_scores.py:7 | Penalidade de assiduidade por registro não rejeitado e não abonado. Inclui pendentes. | PASSA A LER A REGRA para o subconjunto de faltas aprovadas. |
| app/inteligencia/management/commands/calcular_scores.py:24,91 | Horas de falta e atraso para pontualidade. Lê `fechamento_lido`. | PASSA A LER A REGRA indiretamente. |
| app/inteligencia/management/commands/gerar_alertas.py:54 | Recorrência de três ou mais registros não rejeitados e não abonados. | PASSA A LER A REGRA para faltas aprovadas integralmente cobertas. |
| app/inteligencia/views.py:239,539 | Ranking denominado «Top faltosos», atualmente conta todos os registros, inclusive abonos e pendentes. | PASSA A LER A REGRA apenas para retirar faltas aprovadas alcançadas. A correção geral do ranking fica fora. |
| app/inteligencia/views.py:128 | Inventário de registros por tipo. | NAO MUDA. |
| app/relatorios/views.py:206,227 | Absenteísmo por quantidade de registros e dias aprovados, em mês civil. Empresa carregada. | PASSA A LER A REGRA. Retira dias efetivos de falta e mantém ocorrência enquanto sobrar dia. |
| app/api/views_mensageria.py:709,1043 | Copiloto, inventário de ausências por tipo/status. | NAO MUDA. |
| app/colaboradores/services/detalhe.py:104,115 | Histórico 360 e fechamento mensal. | NAO MUDA o histórico. LE O GRAVADO no fechamento. |
| app/ferias/models.py:144 | Registros aprovados de falta no período aquisitivo. | PASSA A LER A REGRA especial do item (4). |
| app/ferias/services.py:405 | Converte quantidade de faltas em dias de direito. | PASSA A LER A REGRA pelo modelo. |
| app/ponto/management/commands/rejulgar_ausencia_em_folga.py:24 | Diagnóstico de ausência em folga. | NAO MUDA. |
| app/ponto/management/commands/ausencias_sem_efeito_na_celula.py:29,51 | Diagnóstico de ausência e efeito na célula. | NAO MUDA. |

Os comandos de score, alerta, ranking e absenteísmo trabalham com registros ou janelas civis. Precisam receber a competência da empresa e cobertura para a parcela alcançada. O impacto nesses indicadores não consta da sonda [nao verificado].

**Lista de juízes:** autoridades de ausência e férias em `app/core/juizes.py:264`, leitores de espelho/cartão em `:885`, score e copiloto em `:979`, relatórios em `:1047`. A obra migra leitores das autoridades existentes.

## 2. O ponto único

Recomendo uma porta interna em `app/folha/export.py:125`, compartilhada pelas funções públicas atuais:

```python
faltas_na_janela(
    colaborador, ini, fim, *,
    empresa=None, competencia=None,
    cobertura=None, dias_inteiros=None,
)
```

A resposta precisa conservar parcelas por registro e dia, com minutos e indicação de desconto efetivo. Isso permite produzir:

- Mapa de minutos somados por dia.
- Lista ordenada de datas descontáveis, inclusive multiplicidade.
- Conjunto de datas originalmente decididas.
- Registros que ainda possuem algum dia descontável.

Hoje os minutos são agregados em mapa e as datas são acrescentadas a uma lista. Transformar diretamente as chaves do mapa em datas alteraria a contagem quando coexistem registros descontáveis no mesmo dia. app/folha/export.py:140,159.

**Consultas**

- Com empresa carregada, `janela_atual` resolve a competência sem SQL por dia. Pode-se percorrer competência por competência, como já faz `competencias_do_intervalo`. app/ponto/janelas.py:48,71; app/ponto/services/dia_pago.py:786.
- Fechamento entrega `_dias_aus_inteira` ou `_cob_folha` já calculados. app/ponto/services/fechamento.py:936.
- Espelho entrega os dias inteiros de `_aut.efeitos` no recorte correspondente. app/ponto/services/espelho.py:1358; app/ponto/services/efeito_ausencia.py:65.
- Para os demais leitores, consultar cobertura somente quando existir falta em dia elegível. `None` significa cobertura ainda não consultada. Um mapa vazio também é resposta. A carga em lote existente faz uma consulta para todos os colaboradores da janela por finalidade. app/ponto/turnos.py:3426.

Meta de custo adicional no fechamento e no cartão com cobertura carregada: **zero consultas de cobertura**. A confirmação por testes de consultas ainda está [nao verificado]. [nao verificado]

## 3. Desde quando

Há três fatos distintos no código.

- Competência do dia é o mês/ano do fim da janela de apuração da empresa. app/ponto/janelas.py:48,71.
- `GUARDA_COMPETENCIA` possui atualmente a linha 09/2026. A guarda efetiva de escrita também exige exportação vigente. app/ponto/services/fechamento.py:39,1951.
- `competencia_entregue` verifica existência de TXT vigente e não invalidado. Possui entrada para exportações previamente carregadas. app/folha/export.py:670,696.

**Decisão recomendada:** declarar a vigência da falta em um único lugar na porta de exportação. No pouso, fixar início em 12/2026 e cadastrar as empresas com início em 01/2027 caso já tenham entregue dezembro. Reaproveitar o precedente do horizonte literal, que permanece independente de quando o TXT é gerado. app/ponto/services/cartorio.py:288; app/docs/LEIS.md:147.

O estado de entrega na hora da leitura não pode determinar novamente o início, pois `competencia_entregue` responde ao estado vigente do arquivo naquele momento. app/folha/export.py:704.

| Dia no cartão livre | Resposta pretendida pelo corte |
|---|---|
| Competência 11/2026 | Conta antiga da falta. |
| Competência 12/2026, empresa elegível | Conta nova, excluindo exclusivamente falta coberta por abono integral vencedor. |
| Competência 12/2026, empresa que entregou antes do pouso | Conta antiga. | [nao verificado]
| Competência 12/2026, empresa que entregar depois do pouso | Mantém a conta nova. | [nao verificado]

A tabela expressa o aval fornecido. A configuração por empresa ainda precisa ser determinada no pouso [nao verificado]. [nao verificado]

## 4. Falta de vários dias

O rateio usa a expansão completa do registro como denominador, mesmo quando o recorte pega apenas parte dele. app/folha/export.py:95,117.

Exemplo proposto para teste: falta de três dias com 1.440 minutos. Um dia coberto deixa de descontar, e os outros dois continuam com 480 minutos cada. [nao verificado]

- O rateio ocorre antes da exclusão.
- A competência é avaliada para cada dia.
- Se o registro cruza 11 e 12, seus dias antigos conservam a parcela original.
- Falta descoberta com zero minutos continua contando como data.

Fundamento: app/folha/export.py:95,125; app/folha/tests/test_bug8792_rateio_da_falta_por_dia.py:70,101.

## 5. O que não muda

O catálogo vigente é consultado em `app/ponto/catalogo/ausencias.py:269,336`. A sonda fornecida informa seis tipos descontáveis em produção [nao verificado independentemente].

| Caso de sobreposição | Conta atual | Conta do corte |
|---|---|---|
| Falta e abono integral vencedor | Desconta falta. | Retira falta no dia elegível. |
| Falta vencedora | Desconta falta. | Conserva o desconto. |
| Falta e abono parcial | Desconta falta. | Conserva o desconto. |
| Falta e vencedora INSS ou feriado em folga com efeito SUPRIME | Desconta o registro de falta. | Conserva o desconto. |
| Atraso, saída antecipada, suspensão, desligamento ou declaração de acompanhante sem abono, com abono integral vencedor | Desconta os registros cujo efeito é DESCONTA. | Conserva esses registros. |

Fundamento: app/folha/export.py:140,181; app/ponto/turnos.py:2678,2808; app/folha/export.py:465.

A suspensão merece RED próprio. Seu valor no catálogo estático é SUPRIME, enquanto a sonda informa DESCONTA no catálogo vigente. app/ponto/catalogo/ausencias.py:89,269.

A porta comum permite lançamento de abono sobre falta. Existe também caminho de criação com `retornar_mesmo_tipo`, e a restrição do modelo diferencia tipo e data inicial. Assim, a coexistência de outros tipos é representável no armazenamento. app/ponto/precedencia.py:136,514; app/ponto/services/ausencia.py:607; app/ponto/models.py:842.

Casos reais em produção envolvendo os outros cinco tipos, INSS, feriado em folga ou parcial sobre a falta [nao verificado].

## 6. Status

`cobertura_ausencia_periodo(..., para='folha')` considera ausências aprovadas. A cobertura para cobrança admite ausências ainda não rejeitadas. app/ponto/turnos.py:2604.

**Pendente não retira falta aprovada.** A retirada exige a vencedora da cobertura folha, efeito ABONA e cobertura integral, segundo `dias_com_ausencia_de_dia_inteiro`. app/ponto/turnos.py:2808,2872.

O desempate continua por data inicial mais recente e PK maior. A falta lançada no meio de um atestado iniciado anteriormente pode continuar vencendo. app/ponto/turnos.py:2880,2912.

## 7. Tela e folha do mesmo dia

**Primeira borda: dias em aberto.** Hoje `datas_falta_janela` também fornece o conjunto de dias decididos que `datas_em_aberto_de` subtrai dos furos, órfãs e turnos abertos. Retirar uma data dos descontos e do conjunto de decisões pode reabrir indevidamente o dia. app/relatorios/cartao_pela_celula.py:419,473; app/ponto/services/dia_decidido.py:348.

Recomendação: conservar no subtraendo as datas de falta retiradas pelo abono. A falta financeira desaparece e a decisão humana permanece.

**Segunda borda: cartão livre.** Fora de uma competência exata, o caminho comum ainda pode publicar `dias_falta` e `horas_falta` vindos do motor, mesmo tendo consultado as datas decididas da folha. app/ponto/services/espelho.py:1354; app/relatorios/cartao_pela_celula.py:380,419,421.

O construtor precisa aplicar a mesma resposta de falta ao trecho elegível do período livre. O RED que cruza 11 e 12 deve provar também a preservação do trecho antigo. Uma diferença adicional nesse trecho bloqueia o pouso pelo aval [nao verificado]. [nao verificado]

**Terceira borda: gravado desatualizado.** Estado da célula e dinheiro do dia podem ser lidos do gravado. Provar após a relavratura a concordância entre calendário, espelho, cartão, PDF, app e fechamento. app/ponto/status_dia.py:288; app/colaboradores/services/calendario.py:867.

**DSR:** já considera datas justificadas e suprimidas obtidas da cobertura. Há teste das duas ordens de lançamento: falta vencedora perde o DSR, abono vencedor preserva. app/ponto/services/fechamento.py:936; app/ponto/motor_calculo_v2.py:3028,3905; app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57,67.

## 8. Férias

`faltas_periodo` conta registros cuja data inicial pertence ao período aquisitivo. O registro pode possuir vários dias e vale uma unidade. app/ferias/models.py:144.

`aplicar_art130` converte essa quantidade em 30, 24, 18, 12 ou zero dias de direito. `sincronizar_status_periodo` chama o cálculo e grava o período. app/ferias/models.py:52; app/ferias/services.py:367,405.

Recomendação para o item (4):

1. Preservar a seleção dos registros pela data inicial.
2. Verificar se o início está em competência elegível.
3. Expandir todos os dias do registro, inclusive os que ultrapassam o período aquisitivo.
4. Excluir uma unidade somente se todos os dias estiverem integralmente cobertos pela regra.

Fundamento: app/ferias/models.py:144; app/ponto/turnos.py:2927; app/folha/export.py:95.

**Consultas estimadas**

- Hoje: um `COUNT`.
- Proposta: um `SELECT` de registros.
- Havendo candidatos: uma consulta de cobertura para toda a janela necessária, reaproveitável.
- Colaborador e empresa não carregados: até duas consultas adicionais. Catálogo frio: mais uma leitura.

app/ferias/models.py:147; app/ferias/services.py:490; app/ponto/turnos.py:2893; app/ponto/catalogo/ausencias.py:240. Contagem executada [nao verificado].

Saldo, venda e situação das férias leem `dias_direito` gravado. Também existe edição administrativa desse campo. app/ferias/models.py:219,237; app/ferias/situacao.py:179; app/ferias/services.py:846.

A sonda fornecida encontrou **13 períodos e zero mudanças de faixa** [nao verificado independentemente].

## 9. O gravado

A chamada recomendada para uma pessoa é:

```python
recalcular_fechamento_mes(
    mes, ano,
    empresa_id=empresa_id,
    colaborador_ids=[colab_id],
    propagar_falha=True,
    retornar_barrados=True,
)
```

A porta aceita esse escopo em `app/ponto/services/fechamento.py:654,731`.

Ela regrava:

- Horas trabalhadas, extras, noturnas, atraso, saída, falta e intrajornada.
- DSR, saldo de banco, previsão, abono e realização.
- Inconsistências, causas e carimbos.
- `DiaPago`, versões motor e oráculo.

app/ponto/services/fechamento.py:1423,1465,1540; app/ponto/services/dia_pago.py:381.

A célula é lida pela grade. Escrita direta de célula, cadastro de autorização de HE ou lançamento independente de banco nesta porta [nao verificado]. app/ponto/services/fechamento.py:849,1003; app/folha/export.py:329.

**Antes, depois e reversão**

- Reutilizar `bin/snapshot_o263_comp10.py:98,123` para fotografar o mensal e ambas as versões diárias, inclusive ausências de linha antes da aplicação.
- Ensaiar a restauração conjunta existente em `bin/restore_o263_comp10.py:122,140`. A ferramenta possui transação, conferência e modo DRY.
- Adaptar o escopo para 12/2026 e 01/2027, com veto às empresas já entregues. A restauração recria IDs artificiais de DiaPago e renova o carimbo mensal, comportamento documentado em `bin/snapshot_o263_comp10.py:20`.
- Comparar rubrica por rubrica, dia por dia, TXT, células e hashes das competências protegidas antes e depois. Fundamento: `.claude/skills/dinheiro-e-exportacao/SKILL.md:21,36`.

Há teste de reversão conjunta, remoção de mensal nascido depois da foto e rollback em falha. app/ponto/tests/test_reversao_mensal.py:212,231,268.

Pouso e ensaio de reversão desta obra [nao verificado]. [nao verificado]

## 10. Testes existentes e REDs [nao verificado]

| Teste na cópia | O que afirma | Destino | [nao verificado]
|---|---|---|
| app/folha/tests/test_export_range.py:27,40 | `test_falta_range_expande_todos_os_dias`, `test_range_cruzando_borda_da_janela_recorta` | Preservar e acrescentar exclusão de um dia. |
| app/folha/tests/test_integracao.py:74,92 | `test_bloco_8792_e_datas`, `test_janela_status_tipo_ordem` | Preservar layout, status e ordem. |
| app/folha/tests/test_bug8792_rateio_da_falta_por_dia.py:53,70,82,101 | Rateio completo, cruzamento, frações e data com zero minutos. | Preservar. |
| app/folha/tests/test_inventario_folha.py:219,242 | `test_FOL_07_falta_decidida_na_rubrica`, `test_FOL_08_falta_e_dsr_ficam_em_rubricas_distintas` | Preservar. |
| app/relatorios/test_espelho_ausencia_pela_autoridade.py:43,56 | Falta ou atestado vence conforme ordem. | Acrescentar a prova financeira de 12 em diante. |
| app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57,67 | Ordem da cobertura decide DSR. | Preservar DSR e provar a falta zerada. |
| app/relatorios/tests/test_falta_um_significado.py:121 | `test_MORDE_o_furo_sem_decisao_nao_vira_falta_e_nao_some` | Acrescentar abono vencedor sem reabrir decisão. |
| app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:140 | Abono integral restitui DSR e parcial não restitui. | Preservar. |
| app/folha/tests/test_rescisao.py:287,322 | PDF parcial distingue falta decidida, abono lavrado e furo. | Acrescentar sobreposição. |
| app/ponto/tests/test_aus_espelho_2.py:28,43 | Resumo, score, alertas e absenteísmo. | Adaptar contratos da chamada e manter unidades. |
| app/ferias/test_art130.py:6 | Faixas de direito por quantidade de 

[truncado em 20000 de 25992 caracteres]

_8074 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
