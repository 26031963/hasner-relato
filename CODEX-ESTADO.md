# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 18:28** · publicado em **20/12/2026 18:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 18:28 · sessao 8494664e6fed · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: vermelho | proximo: completar i3 e diagnosticar a ausência de publicação nos dias mistos | onde: app/ponto/calculador/alimentacao.py:720-753

**Sonda parcial por prazo.** A saída registra `estado=parcial_prazo`, após o limite de 240 segundos previsto no anexo `mede.py`. A medida permanece inconclusiva para o LAÇO. `app/docs/CORTES.md:717`.

### Impacto observado

| Competência | Colabs apurados | Colabs distintos com dias mistos | Dia-colab misto | Colabs entregues com dias mistos |
|---|---:|---:|---:|---:|
| 10 | 698/698 | 11/512 | 16/7.745 | 0 |
| 11 | 89/654 | 2/81 | 2/1.192 | 0 |
| 12 | 0/0 | — | — | — |
| **Total** | **787/1.352 colab-comp** | **13/514** | **18/8.937** | **0** |

Fonte dos números: S3 raspado. Autoridades de apuração e classificação em `app/ponto/services/fechamento.py:1222-1227` e `app/ponto/calculador/alimentacao.py:45-64,612-619`.

- **13 colabs distintos, 18 dia-colab** apresentam composição mista. O universo de colabs efetivamente prejudicados permanece [nao verificado].
- **0/13 colabs e 0/18 dias** tiveram publicação capturada. Portanto, nenhuma contraprova financeira foi concluída. `app/ponto/calculador/alimentacao.py:720-753`.
- **11 colabs, 16 dias** possuem ambas as versões diárias gravadas, com divergência zero nas cinco rubricas examinadas. `app/ponto/services/fechamento.py:1453-1543`.
- **0/787 colab-comp** apresentou período normal sem dia atribuído, no recorte alcançado. `app/ponto/calculador/alimentacao.py:120-133`.

### Delta financeiro

Na competência 10, o S3 encontrou estas diferenças entre o mensal recalculado e o mensal gravado, em 11 comparações por rubrica. `app/ponto/services/fechamento.py:1215-1221`.

| Rubrica | Minutos líquidos | Minutos absolutos |
|---|---:|---:|
| HE 100% | +1.243,8 | 1.363,8 |
| HE 100% feriado | +1.243,8 | 1.363,8 |
| HE 100% noturna | −60 | 60 |
| HE 50% | 0 | 0 |
| HE 50% noturna | 0 | 0 |

As rubricas de HE 100% possuem sobreposição e sua soma duplicaria parcelas. `app/ponto/calculador/regras.py:905-913`.

A atribuição dessas diferenças à publicação mista está [nao verificado].

**Dinheiro errado exportado em reais: [nao verificado].** Houve zero TXT vigente capturado no universo alcançado e zero comparações efetivas de TXT. `app/folha/export.py:668-707,802-856`.

### Subestimação e superestimação

- **Subestimação:** novembro ficou parcial e dezembro sequer foi alcançado. O consumidor também pode deixar de chegar à publicação por ausência de dia valorável ou pendência de crédito. A causa concreta nos 18 dias está [nao verificado]. `app/ponto/calculador/alimentacao.py:595-643`.
- **Superestimação:** contar os 13 colabs mistos como afetados financeiramente confundiria exposição com alteração comprovada. A contraprova necessária compara a resposta com e sem publicação. `app/ponto/calculador/regras.py:905-921`.

**Decisão do LAÇO: vermelho.** Os 13 colabs expostos já ultrapassam o limiar de dez, mas a quantidade de afetados permanece [nao verificado]. A execução parcial e a ausência de comparação do dinheiro exportado impedem autorizar a saída simples. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:27 · sessao 555bb33e8075 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: diverge | proximo: voltar ao chat antes de registrar | onde: bin/handoff_sessao.sh:263-270

## 1. Fatos

- **Confere.** A trava usa `flock -w "$ESPERA" 9`, sem mecanismo explícito de ordenação por chegada. O código não garante FIFO. `bin/trava_teste.sh:35-42`.
- **Diverge.** `bin/handoff_sessao.sh` também tenta adquirir `/tmp/juliani_db_test.lock` mediante `flock -n "$_arq" true`. É uma sondagem breve de disponibilidade, sem execução de suite, mas adquire a mesma trava. `bin/handoff_sessao.sh:263-270`.

**O `ps` fornecido** mostra cinco processos `flock -w 43200 7` com idades de 03:18:21, 02:39:33, 02:33:46, 01:24:08 e 00:16:42. `anexo x_2_flock_vivos.txt:1-7`.

Há três limitações da prova:

- A cópia usa FD **9**, enquanto esses cinco processos usam FD **7**. `bin/trava_teste.sh:35-36`.
- O `ps` não identifica o arquivo aberto pelo FD 7, os chamadores, nem o instante de aquisição da trava. [nao verificado]
- As ultrapassagens atribuídas à volta_pr7 e à sonda_45b constam do aval, mas o `ps` isolado não as comprova. [nao verificado]

## 2. Dona pela ORDEM VIVA

**ESMERIL-DA-FABRICA.**

| Evidência | Conferência |
|---|---|
| `app/docs/BACKLOG.md:9` | ESMERIL-DA-FABRICA integra a raia INSTRUMENTO vigente. |
| `app/docs/BACKLOG.md:973` | TRAVA-MENOS-FILA trata da redução e medição da espera. |
| `app/docs/BACKLOG.md:3425` | TRAVA-SEM-DUPLICATA declara complemento de instrumento de `bin/trava_teste.sh`, com destino runner (ESMERIL). |
| `app/docs/BACKLOG.md:3428` | TRAVA-HIST-E-ESTADO tem o mesmo destino. |
| `app/docs/BACKLOG.md:1637` | O182 curada em 04/10, pela porta única da suite. |
| `app/docs/BACKLOG.md:2985` | ESMERIL-DA-FABRICA contém o programa de evolução do runner e seus contratos. |

O enquadramento como fatia da ESMERIL-DA-FABRICA confere. O encaixe técnico compete ao Code pela PARADA 5. `CLAUDE.md:207-211`, `app/docs/CORTES.md:756`.

## 3. Sobreposição com volta_a16c

**[nao verificado].** A cópia fornecida não contém `logs/ESMERIL-DA-FABRICA/` nem metadados Git para conferir:

- `volta_a16c/sha`;
- `volta_a16c/lanca.sh`;
- os arquivos alterados pelo commit testado; [nao verificado]
- o contrato integral dos itens 1 a 7.

O BACKLOG registra os contratos das etapas 3, 4 e 5, e o RELATO registra a dependência dos sete itens em relação à a13. Esses registros não demonstram o conjunto de arquivos da a16c. `app/docs/BACKLOG.md:2985`, `app/docs/RELATO.md:1891`, `app/docs/RELATO.md:1902`.

O encaixe sobre a a16c permanece [nao verificado].

## 4. CLAUDE.md, leis vivas e desenho

### Os “não respondem”

| Candidata | Conferência |
|---|---|
| O182 | Confere. Define a porta única e a exclusão mútua. `app/docs/BACKLOG.md:1637` |
| ESMERIL-3B, V2 e V3 | Confere quanto às substituições registradas. `app/docs/PROMPTS.md:3925-3934` |
| RUNNER-ORQUESTRADOR | Disciplina despacho dos passos e acionamento da sessão. `app/docs/CORTES.md:762-766` |
| DIAL-CODEX-2 | Disciplina vagas Codex. `app/docs/CORTES.md:798` |
| ESTOQUE-PARADO | Destina os saldos à etapa 3 da ESMERIL. `app/docs/CORTES.md:795` |
| ACORDA-FATIA2 | Encerrada em direção ao orquestrador. `app/docs/BACKLOG.md:2409` |

A ressalva é que o contrato anterior menciona uma fatia denominada “vez, falha e morte”. Seu conteúdo integral permanece [nao verificado]. `app/docs/RELATO.md:7268`.

### Existe lei escrita sobre a ordem da vez?

**Não encontrei uma regra FIFO geral para a aquisição da trava da VM.** Existem, contudo, precedências que precisam ser consideradas:

- **L-074** exige um run por vez e preservação do rc do processo. `app/docs/LEIS.md:103`.
- **PISTA-2-EM-USO-1611** determina que, quando a pista não responde, a lateral entra na VM atrás da espinha. As regras posteriores alteraram o roteamento, mas a revogação expressa dessa precedência permanece [nao verificado]. `app/docs/CORTES.md:638`, `app/docs/PROMPTS.md:2977`, `.claude/skills/suite-e-pistas/SKILL.md:16-19`.
- **ORDEM-VIVA-1912-1012** define precedência de vagas de Codex, volta e pista. Sua aplicação à aquisição de uma trava já solicitada permanece [nao verificado]. `app/docs/CORTES.md:830`.
- **ESMERIL-VOLTA-SOZINHA-V2** estabelece exclusividade temporária da VM durante a bateria de selos de host, seguida de retomada da fila. `app/docs/CORTES.md:862`.

A compatibilidade do FIFO com essas precedências merece conferência no encaixe da fatia. `CLAUDE.md:199-225`.

### PROIBIDO e PRONTO

**A implementação é plausível nos dois arquivos**, condicionada à conferência da a16c e à resolução da divergência sobre o handoff. O dispositivo e o selo isolado já existem. `bin/trava_teste.sh:21-42`, `bin/tests/test_trava_teste.sh:86-136`.

Desenho mínimo proposto, ainda [nao verificado]:

1. Registrar cada pedido com senha crescente, sob um `flock` curto do estado interno da própria fila. A chegada fica definida pelo instante desse registro.
2. Permitir somente ao primeiro da fila tentar adquirir o lock global existente.
3. Associar a cada pedido uma prova de posse por arquivo, liberada pelo kernel quando o esperante morre. PID vivo, sozinho, contraria a regra escrita. `bin/trava_teste.sh:11-12`.
4. Preservar o prazo de `--espera`, o default de 3600 segundos, o rc 75 e o rc do comando executado. `bin/trava_teste.sh:18-42`.
5. Preservar o FD da trava herdado pelos filhos, pois `suite.sh --na-vez` depende dessa posse. `bin/suite.sh:104-109`.
6. Manter o formato atual de `.quem` e acrescentar a fila à resposta de `--quem`. `bin/trava_teste.sh:28,37,40-41`.

O selo atual comprova serialização entre A e B e timeout com rc 75. Ainda faltam os REDs de três esperantes com ordem conhecida, morte na espera e exibição da fila. `bin/tests/test_trava_teste.sh:116-136`.

O pouso próprio de instrumento e o rito de concorrência continuam exigíveis, incluindo revisão, mutante e censo. `app/docs/LEIS.md:133`, `CLAUDE.md:171-175`.

### Censo de leitores

**Chamadores efetivos da trava:**

- `bin/suite.sh:888`
- `bin/pre-push.sh:142`
- `bin/regua.sh:165`
- `bin/regua_relogio.sh:51`
- `bin/vigia_arvore.sh:83,131`
- `bin/molde_fatia/rodar.sh:40`

**Outros consumidores do contrato:**

- `bin/handoff_sessao.sh:263-270` sonda diretamente o lock.
- `bin/tests/test_trava_teste.sh:102-114` copia e reaponta o script para isolamento.
- `bin/tests/test_suite_sh.sh:71-72` cobra a passagem pela trava.
- `bin/tests/test_handoff_sessao.sh:202` cobra a presença do lock no handoff.

**Arquivo `.quem`:** as leituras diretas encontradas estão no próprio script, em `bin/trava_teste.sh:28,37`. A interface de consulta para a sessão consta em `CLAUDE.md:144-149`. Leitores externos adicionais em produção [nao verificado].

## 5. ENTRADA-DE-OBRA e reincidência

ENTRADA-DE-OBRA não se aplica, pois a fatia pertence à obra existente. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:3425,3428`.

A repetição do episódio das 18:18 está **[nao verificado]**. O histórico `logs/trava_teste.hist` está indisponível nesta cópia. Existe contrato anterior para registrar pedido, início, fim, chamador, obra e rc. `app/docs/RELATO-ARQUIVO.md:48147`. Há também registro anterior da ausência desse histórico no main. `app/docs/RELATO-ARQUIVO.md:55046`.

**Conclusão:** dona identificada, desenho plausível, divergência comprovada na exclusividade de aquisição da trava, sobreposição e reincidência sem comprovação. O aval deve voltar ao chat antes do registro. `app/docs/BACKLOG.md:3425`, `bin/handoff_sessao.sh:263-270`, `anexo x_1_aval.txt:6`.

**Desvio da dieta:** a busca inicial listou de uma vez as 144 linhas de `bin/tests/test_trava_teste.sh`, excedendo a janela solicitada.

## 20/12 18:26 · sessao af3a6fba596f · - · - · origem=Ronald (tmux)

- L-074 exige exclusividade do banco e veredito pelo rc do processo. A regra viva do O182 fixa o comando da suite, o encaminhamento à trava e o significado do rc 75. Ambas deixam a ordem de aquisição indefinida. `app/docs/LEIS.md:103`, `CLAUDE.md:142-149`, `.claude/skills/suite-e-pistas/SKILL.md:13-25`.
- Candidata adicional relevante, PISTA-2-EM-USO-1611, estabelece que, na indisponibilidade da pista, a lateral entra na VM atrás da espinha. O roteamento posterior mudou os critérios de ingresso na VM, mas a revogação literal dessa precedência permanece [nao verificado]. `app/docs/CORTES.md:227`, `app/docs/CORTES.md:638`, `app/docs/PROMPTS.md:2977`, `.claude/skills/suite-e-pistas/SKILL.md:16-19`.
- ORDEM-VIVA-1912-1012 determina precedência de vagas Codex, volta e pista para SELOS-LENTOS → B3 → ESMERIL e PISTA-PESO. A aplicação dessa precedência à aquisição interna de uma trava já solicitada permanece [nao verificado]. `app/docs/CORTES.md:830`.
- A prioridade da principal sobre a raia BOs consta historicamente em `app/docs/PROMPTS.md:1101`; os limites dessa raia são referenciados em `.claude/skills/raias-e-pouso/SKILL.md:36-39`. ESMERIL-VOLTA-SOZINHA-V2 determinava exclusividade temporária durante a bateria de host da a11, já cumprida. `app/docs/CORTES.md:862`.
- RUNNER-ORQUESTRADOR, ESTOQUE-PARADO e DIAL-CODEX-2 tratam de despacho/acordar sessão, retirada de ACORDA da ordem viva e redução de vagas Codex, respectivamente. Nenhum estabelece FIFO da trava. `app/docs/CORTES.md:762-766`, `app/docs/CORTES.md:795`, `app/docs/CORTES.md:798`.
- A implementação deve respeitar RED primeiro, suite verde, verificação Codex, opus final, mutante e censo obrigatórios em concorrência, pouso próprio de instrumento e encaixe técnico pelo Code. `CLAUDE.md:171-175`, `app/docs/LEIS.md:133`, `CLAUDE.md:199-225`, `.claude/skills/paradas-e-avais/SKILL.md:41-46`.
- Para detectar desistências, a posse de um token por `flock` com liberação automática na morte é um desenho plausível [nao verificado]. PID como sinal suficiente contraria a lição escrita no próprio script. `bin/trava_teste.sh:11-12`, `.claude/skills/crons-e-tabuleiro/SKILL.md:19`. A divergência do outro adquirente, `bin/handoff_sessao.sh:263-270`, impede atestar exclusividade absoluta da solução restrita aos dois arquivos.
- ENTRADA-DE-OBRA incide sobre abertura de obra nova. `CLAUDE.md:233-238`.

## 20/12 18:25 · sessao 44c5df3ece8d · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda f6b em producao | onde: app/pautas/services.py:382-398

SONDA f6b:

```python
from collections import defaultdict
from datetime import date, timedelta
from functools import lru_cache
import logging
import re
import signal

from django.db import connection, transaction
from django.utils import timezone


def medir(hoje):
    from pautas.models import Pauta, ContadorPauta
    from pautas.services import _dia_da_ancora
    from chamados.models import ChamadoColaborador, PerguntaDisputa
    from chamados.juizes import dia_do_fato, _dia_de_turno_da_pergunta
    from chamados.services.fecho_runtime import MARCADOR
    from colaboradores.models import Colaborador, Empresa
    from ponto.janelas import janela_atual
    from folha.export import competencia_entregue
    from pautas.management.commands.pauta_pago_x_devido_exportada import (
        MARCA as MARCA_PAGO,
    )
    from ponto.services.autorizacao_he_periodo import MARCADOR_PAUTA as MARCA_HE

    linhas = []
    ontem = hoje - timedelta(days=1)

    def emitir(rotulo, **numeros):
        linhas.append(
            'f6b ' + rotulo + ' ' +
            ' '.join(f'{k}={int(v)}' for k, v in numeros.items())
        )

    # Universo REAL de pautas vivas.
    # app/pautas/models.py:57-64
    vivas = Pauta.objects.vivas().order_by()
    pautas = {
        p.pk: p for p in vivas.only(
            'destinatario_departamento',
            'destinatario_user_id',
            'ancora_tipo',
            'ancora_id',
            'texto',
        ).iterator(chunk_size=2000)
    }

    por_destino = defaultdict(set)
    for p in pautas.values():
        chave = (p.destinatario_departamento, p.destinatario_user_id)
        por_destino[chave].add(p.pk)

    # Fotografia integral dos valores lavrados.
    # app/pautas/models.py:159-171
    todos_cp = list(ContadorPauta.objects.order_by())

    cp = {}
    invalidos = []

    for c in todos_cp:
        if bool(c.departamento) == (c.user_id is not None):
            invalidos.append(c)
        else:
            cp[(c.departamento, c.user_id)] = c

    destinos_vivos = set(por_destino)
    destinos = set(cp) | destinos_vivos

    emitir(
        'universo',
        contadores=len(todos_cp),
        contadores_chave_valida=len(cp),
        contadores_chave_invalida=len(invalidos),
        destinatarios_vivos=len(destinos_vivos),
        destinatarios_uniao=len(destinos),
        destinatarios_vivos_sem_contador=len(destinos_vivos - cp.keys()),
        contadores_sem_pauta_viva=len(cp.keys() - destinos_vivos),
        pautas_vivas=len(pautas),
        invalidos_nao_lidas_gravadas=sum(c.nao_lidas for c in invalidos),
        invalidos_atrasadas_gravadas=sum(c.atrasadas for c in invalidos),
    )

    # Predicado literal de lavrar sobre o queryset REAL.
    # app/pautas/services.py:386-395
    def vencidas(base, dia):
        return base.filter(
            prazo__isnull=False,
            prazo__lt=dia,
        ).count()

    registros = {}
    divergentes = set()
    reais = set()
    so_virada = set()
    so_calendario_antigo = set()

    for i, chave in enumerate(
        sorted(destinos, key=lambda k: (k[0], k[1] or 0)), 1
    ):
        dep, uid = chave
        c = cp.get(chave)

        # Mesma selecao de destinatario de lavrar.
        # app/pautas/services.py:382-395
        base = (
            vivas.filter(destinatario_departamento=dep)
            if dep else vivas.filter(destinatario_user_id=uid)
        )

        n = base.filter(lido_em__isnull=True).count()
        a = vencidas(base, hoje)
        venceram_ontem = base.filter(prazo=ontem).count()

        ng = c.nao_lidas if c is not None else 0
        ag = c.atrasadas if c is not None else 0

        dn = n - ng
        da = a - ag

        # Contrafactual exclusivamente temporal, no universo vivo atual.
        # app/pautas/models.py:163
        # app/pautas/services.py:389-395
        # app/pautas/management/commands/lavrar_pautas.py:1-9
        dia_lavra = (
            timezone.localdate(c.lavrado_em)
            if c is not None else hoje
        )

        lavra_antiga = c is not None and dia_lavra < hoje

        a_data_lavra = (
            vencidas(base, dia_lavra) if lavra_antiga else a
        )

        novas_vencidas = a - a_data_lavra
        residuo = a_data_lavra - ag

        explicavel = (
            c is not None
            and lavra_antiga
            and da > 0
            and residuo == 0
        )

        a_virada = explicavel and novas_vencidas == venceram_ontem
        a_calendario_antigo = explicavel and not a_virada
        a_real = da != 0 and not explicavel

        bruto = c is None or dn != 0 or da != 0
        real = c is None or dn != 0 or a_real

        if bruto:
            divergentes.add(chave)
        if real:
            reais.add(chave)
        elif a_virada:
            so_virada.add(chave)
        elif a_calendario_antigo:
            so_calendario_antigo.add(chave)

        r = dict(
            linha=i,
            departamento=bool(dep),
            tem_contador=c is not None,
            vivas=len(por_destino[chave]),
            nao_lidas_gravadas=ng,
            nao_lidas_exatas=n,
            diff_nao_lidas=dn,
            atrasadas_gravadas=ag,
            atrasadas_exatas=a,
            diff_atrasadas=da,
            prazo_ontem=venceram_ontem,
            lavrado_antes_de_hoje=lavra_antiga,
            atrasadas_na_data_lavra=a_data_lavra,
            novas_vencidas_desde_lavra=novas_vencidas,
            diff_atrasadas_na_data_lavra=residuo,
            atrasadas_explicaveis_ultima_virada=a_virada,
            atrasadas_explicaveis_calendario_antigo=a_calendario_antigo,
            atrasadas_divergencia_real=a_real,
            divergencia_bruta=bruto,
            divergencia_real=real,
        )
        registros[chave] = r
        emitir('destinatario_anonimo', **r)

    valores = list(registros.values())
    existentes = [r for r in valores if r['tem_contador']]

    emitir(
        'igualdade_exata',
        contadores_comparados=len(existentes),
        contadores_iguais=sum(
            not r['divergencia_bruta'] for r in existentes
        ),
        contadores_diff_nao_lidas=sum(
            r['diff_nao_lidas'] != 0 for r in existentes
        ),
        contadores_diff_atrasadas=sum(
            r['diff_atrasadas'] != 0 for r in existentes
        ),
        contadores_diff_qualquer=sum(
            r['divergencia_bruta'] for r in existentes
        ),
        destinatarios_divergentes_brutos=len(divergentes),
        destinatarios_divergentes_reais=len(reais),
        destinatarios_somente_virada=len(so_virada),
        destinatarios_somente_calendario_antigo=len(so_calendario_antigo),
        contadores_atrasadas_explicaveis_ultima_virada=sum(
            r['atrasadas_explicaveis_ultima_virada'] for r in existentes
        ),
        contadores_atrasadas_explicaveis_calendario_antigo=sum(
            r['atrasadas_explicaveis_calendario_antigo'] for r in existentes
        ),
        contadores_atrasadas_divergencia_real=sum(
            r['atrasadas_divergencia_real'] for r in existentes
        ),
    )

    # Excesso e falta separados, sem cancelamento entre destinatarios.
    for campo in ('nao_lidas', 'atrasadas'):
        diffs = [r['diff_' + campo] for r in valores]
        emitir(
            'unidades_' + campo,
            gravadas=sum(r[campo + '_gravadas'] for r in valores),
            exatas=sum(r[campo + '_exatas'] for r in valores),
            faltantes=sum(max(d, 0) for d in diffs),
            excedentes=sum(max(-d, 0) for d in diffs),
        )

    residuos = [
        r['diff_atrasadas_na_data_lavra']
        for r in existentes if r['diff_atrasadas'] != 0
    ]
    emitir(
        'residuo_atrasadas_apos_calendario',
        faltantes=sum(max(d, 0) for d in residuos),
        excedentes=sum(max(-d, 0) for d in residuos),
    )

    # Identidade dos fatos pelas ancoras persistidas.
    # app/pautas/models.py:27-41
    # app/pautas/services.py:419-425
    donos = defaultdict(set)
    dias = defaultdict(set)
    competencias = {}
    chamado_por_pauta = {}
    perguntas_por_pauta = {}
    perguntas_declaradas = {}

    # Identificadores explicitos dos escritores de pautas de competencia.
    # app/chamados/services/fecho_runtime.py:43-84,116-125
    molde_e4b = re.compile(
        r'^' + re.escape(MARCADOR)
        + r' Lote [0-9a-f]{16}\. Competencia [^;]+;'
          r' chamado #(\d+)\. (\d+) pergunta\(s\):'
          r' (.*?)\. Reabertura recusada:'
    )

    # app/chamados/services/competencia_trancada.py:139,241-260
    molde_tranca = re.compile(
        r'^\[TRANCA\] Competencia \d{2}/\d{4} trancada: '
        r'(\d+) resposta\(s\).*? Perguntas: (.*)$'
    )

    # app/pautas/management/commands/pauta_pago_x_devido_exportada.py:37-54,169-171
    molde_pago = re.compile(
        r'^' + re.escape(MARCA_PAGO)
        + r' col(\d+) (\d{4}-\d{2})(?: -- | > )'
    )

    # app/ponto/services/autorizacao_he_periodo.py:180-189
    molde_he = re.compile(
        r'^' + re.escape(MARCA_HE)
        + r' col(\d+) \. competencia (\d{2})/(\d{4}) EXPORTADA \.'
    )

    teto = Pauta._meta.get_field('texto').max_length

    for pk, p in pautas.items():
        if p.ancora_tipo == 'dia':
            cid, dia = _dia_da_ancora(p.ancora_id)
            if cid is not None and dia is not None:
                donos[pk].add(cid)
                dias[pk].add((cid, dia))

        elif p.ancora_tipo == 'colab' and p.ancora_id.isdecimal():
            donos[pk].add(int(p.ancora_id))

        elif p.ancora_tipo == 'chamado' and p.ancora_id.isdecimal():
            chamado_por_pauta[pk] = int(p.ancora_id)

        elif p.ancora_tipo == 'competencia':
            try:
                eid, aaaamm = p.ancora_id.split(':', 1)
                d = date.fromisoformat(aaaamm + '-01')
                competencias[pk] = (int(eid), d.month, d.year)
            except ValueError:
                continue

            m = molde_e4b.match(p.texto)
            if m:
                chamado_por_pauta[pk] = int(m[1])
                perguntas_declaradas[pk] = int(m[2])
                perguntas_por_pauta[pk] = {
                    int(x) for x in re.findall(r'#(\d+)', m[3])
                }
                continue

            m = molde_tranca.match(p.texto)
            if m:
                lista = m[2]

                # Evita aceitar como PK um numero cortado no teto.
                # app/pautas/services.py:203-209
                if len(p.texto) == teto:
                    lista = re.sub(r'#\d+$', '', lista)

                perguntas_declaradas[pk] = int(m[1])
                perguntas_por_pauta[pk] = {
                    int(x) for x in re.findall(r'#(\d+)', lista)
                }
                continue

            m = molde_pago.match(p.texto)
            if m and m[2] == aaaamm:
                donos[pk].add(int(m[1]))
                continue

            m = molde_he.match(p.texto)
            if m and f'{m[3]}-{m[2]}' == aaaamm:
                donos[pk].add(int(m[1]))

    chamados = (
        ChamadoColaborador.objects.select_related('celula')
        .only(
            'colaborador_id', 'celula__data',
            'contexto_json', 'modulo_origem',
        )
        .in_bulk(set(chamado_por_pauta.values()))
    )

    qids = set().union(*perguntas_por_pauta.values())
    perguntas = (
        PerguntaDisputa.objects.select_related('disputa')
        .only('disputa__colaborador_id', 'conversa', 'data_evento')
        .in_bulk(qids)
    )

    # Dia forte do chamado e dia de turno da pergunta pelos juizes reais.
    # app/chamados/juizes.py:90-136,346-350
    for pk, chid in chamado_por_pauta.items():
        ch = chamados.get(chid)
        if ch is None:
            continue

        cid = ch.colaborador_id
        donos[pk].add(cid)

        if pautas[pk].ancora_tipo == 'chamado':
            d = dia_do_fato(ch, fortes=True)
            if d is not None:
                dias[pk].add((cid, d))

    for pk, ids in perguntas_por_pauta.items():
        for qid in ids & perguntas.keys():
            q = perguntas[qid]
            cid = q.disputa.colaborador_id
            donos[pk].add(cid)

            d = _dia_de_turno_da_pergunta(q)
            if d is not None:
                dias[pk].add((cid, d))

    colabs = (
        Colaborador.objects.select_related('empresa')
        .only('empresa_id', 'empresa__dia_inicio_competencia')
        .in_bulk(set().union(*donos.values()))
    )

    empresas = Empresa.objects.only('pk').in_bulk({
        t[0] for t in competencias.values()
    })

    comp_identificada = defaultdict(set)
    comp_entregue = defaultdict(set)
    colabs_entregues = defaultdict(set)
    dias_entregues = defaultdict(set)
    dias_com_comp = defaultdict(set)

    @lru_cache(None)
    def entregue(e, m, a):
        # Juiz unico da entrega vigente.
        # app/folha/export.py:668-707
        return competencia_entregue(e, m, a)

    for pk, p in pautas.items():
        donos[pk] &= colabs.keys()
        dias[pk] = {
            (cid, d) for cid, d in dias[pk]
            if cid in colabs
        }

        if p.ancora_tipo == 'competencia':
            t = competencias.get(pk)
            if t is not None and t[0] in empresas:
                comp_identificada[pk].add(t)
                dias_com_comp[pk] |= dias[pk]

                if entregue(*t):
                    comp_entregue[pk].add(t)
                    colabs_entregues[pk] |= donos[pk]
                    dias_entregues[pk] |= dias[pk]

            continue

        for cid, d in dias[pk]:
            emp = colabs[cid].empresa

            # Competencia que contem o dia, pelo corte real da empresa.
            # app/ponto/janelas.py:72-75
            _, fim = janela_atual(d, emp)
            t = (emp.pk, fim.month, fim.year)

            comp_identificada[pk].add(t)
            dias_com_comp[pk].add((cid, d))

            if entregue(*t):
                comp_entregue[pk].add(t)
                colabs_entregues[pk].add(cid)
                dias_entregues[pk].add((cid, d))

    def uniao(mapa, ids):
        return set().union(*(mapa[pk] for pk in ids))

    def alcance(rotulo, ids, **extras):
        cs = uniao(donos, ids)
        ds = uniao(dias, ids)

        emitir(
            rotulo,
            **extras,
            pautas=len(ids),
            colabs_distintos=len(cs),
            dia_colab_distintos=len(ds),
            pautas_competencia_identificada=sum(
                bool(comp_identificada[pk]) for pk in ids
            ),
            pautas_competencia_entregue=sum(
                bool(comp_entregue[pk]) for pk in ids
            ),
            colabs_competencia_entregue=len(
                uniao(colabs_entregues, ids)
            ),
            dia_colab_competencia_entregue=len(
                uniao(dias_entregues, ids)
            ),
            dia_colab_competencia_identificada=len(
                uniao(dias_com_comp, ids)
            ),
            pautas_sem_colab_identificado=sum(
                not donos[pk] for pk in ids
            ),
            pautas_sem_dia_colab_identificado=sum(
                not dias[pk] for pk in ids
            ),
            referencias_perguntas_declaradas=sum(
                perguntas_declaradas.get(pk, 0) for pk in ids
            ),
            referencias_perguntas_localizadas=sum(
                len(perguntas_por_pauta.get(pk, set()) & perguntas.keys())
                for pk in ids
            ),
        )

    alcance('alcance_universo', set(pautas))

    for chave in divergentes:
        alcance(
            'alcance_destinatario_anonimo',
            por_destino[chave],
            linha=registros[chave]['linha'],
        )

    alcance(
        'alcance_divergencia_bruta',
        uniao(por_destino, divergentes),
    )
    alcance(
        'alcance_divergencia_real',
        uniao(por_destino, reais),
    )
    alcance(
        'alcance_somente_virada',
        uniao(por_destino, so_virada),
    )
    alcance(
        'alcance_somente_calendario_antigo',
        uniao(por_destino, so_calendario_antigo),
    )

    # Contadores malformados podem apontar simultaneamente para dois
    # destinatarios. Mede o alcance identificavel dessas chaves.
    candidatos_invalidos = set()
    for c in invalidos:
        if c.departamento:
            candidatos_invalidos.add((c.departamento, None))
        if c.user_id is not None:
            candidatos_invalidos.add(('', c.user_id))

    alcance(
        'alcance_chaves_invalidas',
        uniao(por_destino, candidatos_invalidos),
    )

    return linhas


def limite(*args):
    raise TimeoutError()


nivel = logging.root.manager.disable
antigo = signal.signal(signal.SIGALRM, limite)
logging.disable(logging.CRITICAL)
signal.alarm(235)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute(
                    'SET TRANSACTION ISOLATION LEVEL '
                    'REPEATABLE READ, READ ONLY'
                )
                cursor.execute("SET LOCAL statement_timeout = '30s'")
                cursor.execute('SELECT statement_timestamp()')
                instante = cursor.fetchone()[0]

            linhas = medir(timezone.localdate(instante))
        finally:
            transaction.set_rollback(True)

    for linha in linhas:
        print(linha)

    print('f6b sonda completa = 1/1')

except Exception:
    print('f6b sonda completa = 0/1')

finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, antigo)
    logging.disable(nivel)
```

## 1. O que cada número responde

| Saída | Pergunta respondida | Fonte |
|---|---|---|
| `universo` | Quantos contadores existem, quantos destinatários têm pautas vivas e quantos estão sem contador? | `app/pautas/models.py:57-64,143-171` |
| `destinatario_anonimo` | Quais são os valores gravados, os COUNTs exatos e as diferenças de cada destinatário? | `app/pautas/services.py:382-398` |
| `igualdade_exata` | Quantos contadores coincidem integralmente com seus universos reais? | `app/pautas/services.py:386-395` |
| `unidades_nao_lidas` e `unidades_atrasadas` | Quantas unidades faltam ou sobram, inclusive quando diferenças entre destinatários se compensariam na soma? | `app/pautas/services.py:394-395` |
| `residuo_atrasadas_apos_calendario` | Quanto da diferença permanece após considerar a data da última lavra? | `app/pautas/models.py:163`, `app/pautas/services.py:389-395` |
| `alcance_divergencia_bruta` | Quantas pautas, colaboradores distintos e dia-colab pertencem aos destinatários com alguma divergência? | `app/pautas/models.py:27-41,57-64` |
| `alcance_divergencia_real` | Qual é o alcance identificado das divergências que exigem a decisão da conferência? | `CLAUDE.md:233-238` |
| `competencia_entregue` | Qual parcela desse alcance está associada a competência com TXT vigente? | `app/folha/export.py:668-707` |

A sonda chama o queryset real `Pauta.objects.vivas()` e aplica os filtros literais de leitura de `lavrar`. A função `lavrar` contém operações de escrita, enquanto os dois COUNTs estão disponíveis diretamente pelo queryset. `app/pautas/models.py:57-64`, `app/pautas/services.py:382-398`.

## 2. Separação da virada do dia

- **Última virada:** contador lavrado antes de hoje, déficit de atrasadas exatamente explicado pelas pautas atualmente vivas com prazo igual a ontem.
- **Calendário antigo:** déficit integralmente explicável pelos vencimentos acumulados desde uma lavra anterior.
- **Divergência real:** diferença de não lidas, ausência de contador ou diferença de atrasadas incompatível com a passagem da data no universo vivo atual.

A fundamentação está no campo `lavrado_em`, no predicado de vencimento e na finalidade declarada do cron. `app/pautas/models.py:163`, `app/pautas/services.py:389-395`, `app/pautas/management/commands/lavrar_pautas.py:1-9`

[truncado em 20000 de 21653 caracteres]

## 20/12 18:25 · sessao 4b9e0c460cc2 · - · - · origem=Ronald (tmux)

**Dono confirmado: ESMERIL-DA-FABRICA.** Está na raia INSTRUMENTO vigente (`app/docs/BACKLOG.md:9`). TRAVA-SEM-DUPLICATA e TRAVA-HIST-E-ESTADO têm destino explícito `runner (ESMERIL)` e citam o próprio `bin/trava_teste.sh` (`app/docs/BACKLOG.md:3425,3428`). TRAVA-MENOS-FILA trata da redução e medição da espera (`app/docs/BACKLOG.md:973`).

Os “não respondem” conferem, com ressalvas:

- O182 curada em 04/10 institui a porta única da suite (`app/docs/BACKLOG.md:1637`).
- Os avais anteriores do orquestrador foram substituídos (`app/docs/PROMPTS.md:3925,3931–3934`). O contrato antigo tinha uma fatia denominada “vez, falha e morte”, cujo conteúdo integral está [nao verificado] (`app/docs/RELATO.md:7268`).
- RUNNER-ORQUESTRADOR disciplina despacho de etapas e acionamento da sessão (`app/docs/CORTES.md:762–764`).
- DIAL regula vagas Codex; ESTOQUE-PARADO destina saldos ao orquestrador; ACORDA-FATIA2 foi encerrada (`app/docs/CORTES.md:798,795`, `app/docs/BACKLOG.md:2409`).

**Restrição de encaixe:** o corte da fatia REGISTRO DO JOB proíbe mudar fluxo ou ordem dos jobs (`app/docs/CORTES.md:756`). A cura da ordem da VM exige fatia própria, preservando a exclusividade da VM durante a bateria de selos de host da ESMERIL (`app/docs/CORTES.md:862`).

O diretório `logs/ESMERIL-DA-FABRICA` está ausente da cópia. Contratos integrais e sobreposição com a volta_a16c estão [nao verificado].

## 20/12 18:24 · sessao 2332dc682444 · - · - · origem=Ronald (tmux)

### Sobreposição — item 3

- A cópia fornecida não contém `logs/ESMERIL-DA-FABRICA/`, nem metadados Git. A leitura do `sha`, do `lanca.sh` e do diff testado pela `volta_a16c` é [nao verificado].
- O BACKLOG registra os contratos das etapas 3, 4 e 5, mas não enumera seus arquivos. O RELATO informa que sete itens dependem da a13. `app/docs/BACKLOG.md:2985`, `app/docs/RELATO.md:1891`, `app/docs/RELATO.md:1902`.
- A eventual sobreposição com `bin/trava_teste.sh` ou `bin/tests/test_trava_teste.sh` permanece [nao verificado].

### Histórico — item 5

- O contrato anterior previa histórico de pedido, início, fim, obra, chamador e rc. `app/docs/RELATO-ARQUIVO.md:48147`.
- Há registro anterior de que `trava_teste.hist` não existia no main. `app/docs/RELATO-ARQUIVO.md:55046`.
- O histórico está ausente da cópia fornecida. A própria regra de medição manda declarar essa lacuna. Repetição da ultrapassagem de 18:18 [nao verificado]. `app/docs/RELATO.md:12712`.

### Ressalvas sobre as regras vigentes

- A exclusividade da ESMERIL na VM termina com a bateria de selos de host. `app/docs/CORTES.md:862`, `app/docs/LEIS.md:573`.
- O fallback de lateral à VM prevê entrada atrás da espinha. `app/docs/CORTES.md:638`.
- A ORDEM VIVA possui precedência de despacho para determinadas obras na primeira vaga de Codex, volta ou pista. `app/docs/CORTES.md:830`.
- A decisão explícita por ordem de chegada sem ultrapassagem refere-se à PISTA-PESO. `app/docs/RELATO.md:11799`, `app/docs/RELATO.md:11844`.
- A L-074 determina um run por vez e veredito pelo rc. `app/docs/LEIS.md:103`.

## 20/12 18:22 · sessao 433ac2f692e6 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: saida simples | proximo: consolidar i2 com i1 e i3 no LACO | onde: app/docs/CORTES.md:717

**i2 — resultado no snapshot fornecido.** Estado `completo`, com zero candidatos à sobreposição escalar examinada. `app/ponto/management/commands/reconciliar_grade.py:193-201`.

| Comp. | Colabs candidatos/universo | Dia-colab afetados | Colabs em comp. entregue |
|---|---:|---:|---:|
| 10 | 0/557 | 0/0 | 0/557 |
| 11 | 0/558 | 0/0 | 0/558 |
| 12 | 0/556 | 0/0 | 0/556 |
| **Total** | **0/558** | **0/0** | **0/558** |

Fonte numérica: dado raspado S2. Autoridades: `app/ponto/management/commands/reconciliar_grade.py:82-105,193-201`, `app/folha/export.py:668-707`.

- **1.671 colab-comp:** soma dos universos das três competências, correspondentes a 558 colaboradores distintos.
- **Zero afetados:** nenhuma ata escalar candidata, cobrança obsoleta ou falta nominal descartada observada. `reconciliar_grade.py:193-201,228-247,308-323`.
- **Grade obtida 0/0:** nenhum candidato chegou à avaliação da grade. `reconciliar_grade.py:115-120,193-201`.
- **Delta em dinheiro:** [nao verificado]. A entrega por TXT vigente foi zero no universo medido. `app/folha/export.py:668-707`.

**Limites**

- Subestima a incidência potencial após nova lavratura pela f21f, pois depende de atas escalares previamente gravadas. `app/ponto/services/cartorio.py:1773-1800`.
- Pode superestimar cobranças efetivamente alteradas ao incluir CREATE planejado e órfãs com fio preso. Nesta rodada, ambos deram zero. `reconciliar_grade.py:242-247,485-493`.

**LAÇO:** saída simples para o recorte observado de i2, com zero afetados e zero em competência entregue. A redução da obra inteira, a incidência pós-lavratura e a ausência histórica de dinheiro errado exportado permanecem [nao verificado]. `app/docs/CORTES.md:717`.

## 20/12 18:22 · sessao 0a5b5e98957c · O38 · construtor · origem=Code

RESUMO: achado | proximo: certificar REDs e mutantes no Code | onde: app/chamados/services/validacao.py:1284

## Diff

Cura construída na cópia da O38. Quatro arquivos alterados, com 246 inserções e 28 remoções.

- B1 — Releitura final da identidade da validação e da materialização. `app/chamados/services/validacao.py:1284`
- B2 — Avisos das irmãs filtrados pelo estado final, com atualização da causa por dono. Inline e lote usam a mesma função. `app/chamados/services/validacao.py:1256`, `app/chamados/views_cobrar.py:240`, `app/chamados/services/validacao.py:1419`
- B3 — Copiloto apresenta os avisos e condiciona “Todos entraram” à ausência de pendências. `app/templates/core/_copiloto.html:255`

A distinção entre batida criada e reaproveitada conserva a informação do materializador, condicionada ao carimbo final. `app/chamados/services/validacao.py:1243`, `app/chamados/services/validacao.py:1316`

## REDs e mutantes para certificação

| RED | Mutante |
|---|---|
| B1 inline — `test_validar_diz_o_desfecho.py:450` | Em `validacao.py:1307`, trocar `if sem_gravar:` por `if sem_gravar or erros:`. |
| B1 lote — `test_validar_diz_o_desfecho.py:493` | Em `validacao.py:1248`, trocar `pk not in validacoes` por `pk in validacoes`. |
| B2 irmã posteriormente materializada — `test_validar_diz_o_desfecho.py:526` | Em `validacao.py:1299`, retirar `sem_gravar and` da condição. |
| B2 mudança de causa — `test_validar_diz_o_desfecho.py:526` | Em `validacao.py:1256`, trocar a atribuição por `irmas.setdefault(dono, [erro])`. |
| B3 apresentação — `test_validar_diz_o_desfecho.py:573` | Remover `_copiloto.html:260`. |
| B3 mensagem de sucesso — `test_validar_diz_o_desfecho.py:573` | Em `_copiloto.html:258`, trocar o `else if` por `else`. |

## Prova

- `ast.parse` dos três arquivos Python e `git diff --check` passaram.
- Conferência isolada do JavaScript reproduziu B3 na base. Os quatro cenários passaram na cópia e os dois mutantes B3 falharam nessa conferência. `app/templates/core/_copiloto.html:248`
- Ruff indisponível e suíte Django não executada. REDs e mutantes B1/B2 aguardam certificação pelo Code. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/chamados/services/validacao.py::recolher_validacoes_do_clique, testemunha=leitura do ato no fim do clique, RED=chamados.tests.test_validar_diz_o_desfecho, quem-mais-le=toast inline, JSON do lote, botao do Copiloto, chat do Copiloto, juizes novos=0, padrao=juiz unico.

## 20/12 18:20 · sessao 66d882c8a3e5 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: vermelho | proximo: confirmar cobertura da i1 e apurar dinheiro exportado | onde: app/docs/CORTES.md:717

**S1 — execução completa**, uma execução, sem erro reportado no dado raspado. `mede.py:217-240` (anexo).

| Competência | Colabs distintos afetados | Dia-colab afetados | Colabs em entregue |
|---|---:|---:|---:|
| 10 | 0/0 | 0/0 | 0/0 |
| 11 | 0/0 | 0/0 | 0/0 |
| 12 | 0/0 | 0/0 | 0/0 |
| Total deduplicado | 0/0 | 0/0 | 0/0 |

Fonte: saída S1 fornecida, `mede.py:261-271`.

**O que os zeros respondem**

- `entregues`, `fora_horizonte`, `alvos`: universo filtrado vazio. `mede.py:118-168`.
- `julgados`, `guarda_examinada`, `sem_guarda_examinada`: nenhuma célula submetida ao julgamento. `mede.py:170-178`.
- `pulos_legados` e suas duas variantes: nenhuma reprodução observada. `mede.py:180-186`.
- `afetados` e suas subdivisões: nenhuma alteração de DNA demonstrada. `mede.py:188-206`.
- `trilha_inconclusiva`, `trilha_sem_contraexemplo`: nenhuma trilha examinada. `mede.py:188-206`.
- Delta financeiro em minutos ou reais: [nao verificado].

**Limites da sonda**

- **Subestima:** exclui impressões com separador, células sem reescrita posterior ao julgamento e competências fora do recorte. `mede.py:118-150`, `app/ponto/services/cartorio.py:595-608`.
- **Pode superestimar:** uma diferença de DNA com versão e marcos iguais pode ser contabilizada como afetação sem demonstrar mudança no veredito ou nas rubricas. `mede.py:194-204`.

**Decisão do LAÇO:** zero afetados no universo filtrado. A cobertura desse universo e a ausência de dinheiro errado exportado permanecem [nao verificado]. A condição para saída simples ainda não está demonstrada. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:18 · sessao 7da6cd29048f · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado — 2 obras, 3 fatias com saída simples e f6 dependente de uma medida | proximo: contratar f1 e f4-credenciais e medir a igualdade exata dos contadores da f6 | onde: CLAUDE.md:233-238, app/pautas/services.py:382-398

## 1. Resultado da ENTRADA-DE-OBRA

| Fatia | Decisão | Número decisivo |
|---|---|---|
| f1 — Vínculo, folga e célula | **OBRA** | 15 colabs e 106 dia-colab com mudança contrafactual de A2 |
| f2 — Regularização | **SAÍDA SIMPLES — aviso** | 0 colabs no universo auditado |
| f3 — Matrícula | **SAÍDA SIMPLES — aviso cadastral** | 0/1.016 colabs atualmente sem matrícula |
| f4 — Normalização | **SAÍDA SIMPLES — aviso cadastral** | 0 candidatos à normalização |
| f4 — Credenciais | **OBRA** | 220 desligados alcançáveis pelo reset padrão, com 702 dia-colab associados |
| f5 — Lotes de atendimento | **SAÍDA SIMPLES — aviso** | 0 colabs e 0 coortes de múltiplos donos no recorte |
| f6 — ContadorPauta | **MEDIDA PENDENTE** | 0/4 contadores certamente divergentes por excesso. Divergência exata [nao verificado] |

Fonte dos números: anexos x_1 a x_6 fornecidos. Critério decisório: `CLAUDE.md:233-238`.

**Ressalva da conferência.** Os anexos contêm os laudos com os números consolidados e referências ao `mede.py`. A saída bruta integral e o código das sondas não estão disponíveis. Foi possível conferir a coerência aritmética e os seletores de negócio na cópia. A recontagem independente dos universos e a identidade Git do hash informado permanecem [nao verificado].

O corte exige alcance medido em colaboradores e dias. Para f1, adoto o impacto contrafactual medido. Para f4-credenciais, o alcance direto do escritor existente quando executado. A quantidade de vítimas de concorrência efetivamente ocorrida permanece [nao verificado]. `CLAUDE.md:233-238`.

## 2. Conferência por fatia

### f1 — Vínculo, folga e célula

**1. JÁ FAZ? Parcialmente.**

Já existe produtor único do DNA e julgamento da célula. A regeneração adquire Empresa e Colaborador condicionalmente à presença de cobrança, enquanto a edição humana adquire Colaborador e CelulaDia antes da escrita. A regeneração ainda pode decidir sobre vínculo ultrapassado e sobrescrever o DNA de uma edição concorrente. `app/ponto/management/commands/gerar_celulas.py:73-90`, `app/ponto/portas/celula.py:267-282,341-357,726-741`.

**2. QUANTO AFETA?**

| Medida | Colabs | Dia-colab |
|---|---:|---:|
| Examinados | 723 | 55.165 |
| Geradora sem cobertura | 160 | 3.807 |
| Juiz sem dono | 156 | 4.760 |
| Dono diferente sem célula | 10 | 160 |
| DNA comparável | 693 | 50.623 |
| DNA divergente até hoje | 17 | 186 |
| DNA divergente futuro | 2 | 22 |
| Previsto mudaria | 17 | 119 |
| A2 mudaria | **15** | **106** |

Todos os recortes informados têm zero colabs e zero dias em competência entregue. Delta absoluto de previsto de 70.120 minutos. Fonte: x_1, referências `mede.py:220-248`.

Conferência dos contadores:

- 49.468 + 1.155 = 50.623 dias comparáveis. Restam 4.542 dias excluídos da comparação.
- 186 + 22 = 208 dias divergentes. Os colaboradores do passado e do futuro podem coincidir.
- Os 106 dias com A2 alterado pertencem ao universo de 208 dias divergentes.
- Edição × regeneração registrou somente 3 colabs e 3 dias coincidentes. Nas reescritas com alteração cadastral, houve 5/282 colabs e 47/7.598 dias com DNA divergente.

Fonte: x_1, referências `mede.py:220-248,260-318`.

A comparação financeira teve universo vazio. Dinheiro errado efetivamente exportado [nao verificado]. x_1, referência `mede.py:323-399`.

**Limites.** A sonda superestima possível dano ao incluir divergência histórica legitimamente irretroativa e coincidência por dia civil. Subestima ao excluir células editadas, ausentes e dias sem DNA comparável. A alteração de A2 inclui mudança em `era_dia_previsto`. `app/ponto/management/commands/tripwire_celulas.py:1-7`, `app/ponto/portas/celula.py:341-357`, x_1, referências `mede.py:208-215,220-228,260-318`.

**3. CABE NA ORIGEM? Sim.**

A aquisição antecipada e a releitura cabem nas portas existentes. É necessário alcançar também os chamadores que já escreveram vínculo ou travaram célula antes da regeneração. `app/colaboradores/services/vinculo.py:313-425`, `app/ponto/services/cadastro_futuro.py:30-66`.

**DECISÃO — OBRA**, pelo alcance contrafactual de 15 colabs e 106 dias, associado à lacuna estrutural demonstrada. `CLAUDE.md:233-238`, `app/ponto/portas/celula.py:267-357`, x_1.

### f2 — Regularização de turno

**1. JÁ FAZ? Parcialmente.** Utiliza o pareador oficial, mas decide antes do atomic e escreve Justificativa antes de tratar ausências e chamados. A aprovação do DP já oferece o molde de aquisição antecipada dos donos. `app/ponto/services/regularizacao.py:52-66,87-135`, `app/ponto/services/justificativa.py:319-335`.

**2. QUANTO AFETA?** Zero atos auditados, justificativas, colaboradores e dia-colab. Zero em entregue e zero justificativas comparadas nos dois TXT. O universo começa em 21/09/2026 e está vazio. x_2, referência `mede.py:25-78`.

A sonda subestima atos sem auditoria e estados posteriormente modificados. A auditoria admite falha sem desfazer o negócio. Uma coincidência temporal, caso existisse, poderia superestimar concorrência. `app/core/observ.py:94-154`, `app/ponto/services/regularizacao.py:98-121,143-151`.

**3. CABE NA ORIGEM? Sim.** Existe a aquisição antecipada utilizada pela aprovação, reaproveitável caso apareça alcance suficiente. `app/ponto/services/justificativa.py:319-335`.

**DECISÃO — SAÍDA SIMPLES, aviso de universo auditado vazio.** Número decisivo: **0 colabs observados**. Dano fora da auditoria e dinheiro errado exportado [nao verificado]. `CLAUDE.md:233-238`, x_2.

### f3 — Matrícula

**1. JÁ FAZ? Parcialmente.** O `save()` trava e relê a maior matrícula. Entretanto, a edição integral pode adquirir primeiro o colaborador editado, e uma gravação parcial pode deixar a matrícula calculada fora de `update_fields`. Sem atomic externo, a trava interna pode terminar antes do `save` principal. `app/colaboradores/models.py:419-439`, `app/colaboradores/services/colaborador.py:126-160`.

**2. QUANTO AFETA?**

| Medida | Colabs | Dia-colab |
|---|---:|---:|
| Matrícula ausente atual | **0/1.016** | — |
| Atos com trilha | 538 | 624 |
| Última atualização | 532 | 532 |
| Edição genérica | 171 | 176 |
| Adição ao posto | 20 | 21 |
| Transferência | 80 | 100 |
| Adição × transferência no mesmo dia | 0/99 | 0/121 |
| Adição × edição no mesmo dia | 0/190 | 0/197 |
| Adição × última atualização no mesmo dia | 1/537 | 1/552 |

Zero colabs e zero dias em entregue. Fonte: x_3, referências `mede.py:89-139`.

Os denominadores diários conciliam: 21 + 100 = 121, 21 + 176 = 197 e 21 + 532 − 1 = 552. Os universos de colaboradores são uniões de distintos. Os 538 colaboradores com trilha medem atividade cadastral. x_3, referências `mede.py:103-134`.

A sonda subestima matrículas historicamente ausentes e transações abortadas. Superestima conflito ao utilizar edição genérica e coincidência civil. O TXT utiliza `codigo_dominio`. `app/folha/export.py:838-850`, x_3, referências `mede.py:37-84,118-139`.

**3. CABE NA ORIGEM? Sim.** A geração da matrícula já está concentrada no escritor de Colaborador. `app/colaboradores/models.py:427-439`.

**DECISÃO — SAÍDA SIMPLES, aviso cadastral sem pendências atuais.** Número decisivo: **0/1.016**. Dano histórico e dinheiro errado exportado [nao verificado]. `CLAUDE.md:233-238`, x_3.

### f4 — Normalização e credenciais

Há dois resultados distintos nesta fatia.

**1. JÁ FAZ? Parcialmente.**

- Normalização já valida identificadores, mas escreve Colaborador antes de Empresa. `app/colaboradores/management/commands/normalizar_identificadores.py:89-112`.
- Credenciais já possui porta central. O reset grava User integralmente antes de atualizar Colaborador. O desligamento adquire Colaborador antes de bloquear User. `app/core/credenciais.py:47-80`, `app/colaboradores/services/desligamento.py:158,230-232`.

**2. QUANTO AFETA?**

| População | Colabs | Dia-colab |
|---|---:|---:|
| CPF candidato | 0 | 0 |
| CNPJ candidato | 0 | 0 |
| Mesmo par C-E | 0 | 0 |
| Reset padrão | 264 | 3.819 |
| Reset force | 1.016 | 54.034 |
| Desligados no padrão | **220** | **702** |
| Desligados no force | 443 | 9.076 |

Zero colabs e dias em entregue. Reset consumado, desligamento consumado e coincidências também aparecem zerados no recorte. Fonte: x_4.

O padrão está contido no force. Os 220 desligados do padrão estão contidos nos 443 do force. Os dias são associados às populações selecionadas. A notação «planejados/inválidos 0/1.016 e 0/7» é ambígua quanto à rotulagem dos denominadores. Quantidade independente de identificadores inválidos [nao verificado]. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-48`, x_4.

A execução com aplicação alcançaria todos os candidatos aptos. O objeto utilizado pode ter sido carregado antes de um desligamento, e o `save()` integral permite repor estado antigo de acesso. A sonda mede exposição direta à porta escritora. Vítimas consumadas [nao verificado]. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`, `app/core/credenciais.py:53-57`.

**3. CABE NA ORIGEM? Sim.** A ordem e a releitura cabem na própria porta de credenciais, compartilhada pelos chamadores. `app/core/credenciais.py:47-149`.

**DECISÃO:**

- **Normalização — SAÍDA SIMPLES**, aviso cadastral pelos **0 candidatos**.
- **Credenciais — OBRA**, pelo alcance direto de **220 desligados no reset padrão**, com 702 dias associados. O risco decorre da ordem e da escrita integral, independentemente da política de seleção dos desligados.

`CLAUDE.md:233-238`, x_4, `app/core/credenciais.py:47-64`.

### f5 — Lotes de atendimento

**1. JÁ FAZ? Parcialmente.** Arquivamento e revalidação adquirem travas por item. Os atomics externos podem conservar as travas anteriores enquanto o próximo dono é adquirido. A ordem coletiva já existe na porta de atendimento. `app/chamados/views_arquivar.py:146-159`, `app/chamados/services/arquivo.py:170-175`, `app/colaboradores/services/estrutura.py:66-78`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:3277-3306`.

**2. QUANTO AFETA?** Zero colabs, zero dia-colab, zero coortes com múltiplos colaboradores, zero interseções com desligamento e zero em entregue na janela medida. x_5.

O acervo integral contém uma revalidação com carimbo utilizável fora da janela. O contador 0/1 corresponde às revalidações sem carimbo utilizável. x_5.

A sonda subestima transações abortadas e fatos sem trilha recuperável. Coortes reconstruídas por dia civil podem superestimar simultaneidade. `app/core/observ.py:94-139`, `app/chamados/juizes.py:177-236`.

**3. CABE NA ORIGEM? Sim.** `trava_na_ordem` já permite adquirir o conjunto aplicado pelo lote. `app/chamados/models.py:3277-3306`.

**DECISÃO — SAÍDA SIMPLES, aviso.** Número decisivo: **0 colabs e 0 coortes de múltiplos donos**. Deadlocks efetivos e dinheiro errado exportado [nao verificado]. `CLAUDE.md:233-238`, x_5.

### f6 — ORDEM-GLOBAL-CONTADORPAUTA

**1. JÁ FAZ? Parcialmente.** E4B adquire antecipadamente o contador do DP. As portas comuns escrevem Pauta antes de `lavrar`, que calcula os totais antes de atualizar ContadorPauta. `app/chamados/services/fecho_runtime.py:130-142`, `app/pautas/services.py:203-211,295-299,382-398`.

A identidade do contador na cobertura foi confirmada na cópia. Os dois ramos alcançam **supervisão**, um seguindo Pauta → contador → atendimento e o outro atendimento → Pauta → contador. `app/ponto/services/cobertura.py:244-249,312-347`.

**2. QUANTO AFETA?**

| Recorte | Colabs | Dia-colab | Colabs/dias em entregue |
|---|---:|---:|---:|
| 920 pautas vivas | 145 | 46 | 24/46 |
| Contadores certamente divergentes | 0 | 0 | 0/0 |
| E4B, 34 pautas | 12 | 34 | 12/34 |
| E4B × outras, mesmo contador/dia | 17 | 34 | 12/34 |
| E4B × outras, mesmo contador no intervalo | 88 | 34 | 12/34 |
| Donos comuns no intervalo | 3 | 0 | 0/0 |
| Cruzamentos de cobertura | 0 | 0 | 0/0 |

Fonte: x_6.

**O problema da medida está identificado.**

- 0/4 contadores certamente divergentes significa zero excessos detectados pelo limite superior.
- Os excessos mínimos de 0/919 e 0/64 não demonstram igualdade com os predicados reais.
- Os 17 e 88 colaboradores são uniões de populações. Somente três donos são comuns no intervalo.
- Das 920 pautas, 728 ficaram sem colaborador identificável e 874 sem dia-colab.

x_6, `app/pautas/services.py:382-398`, `app/pautas/models.py:27-41,57-64`.

**3. CABE NA ORIGEM? Sim.** A porta `travar_contador` já existe. Os destinatários e os donos do atendimento podem ser adquiridos na ordem existente, e os COUNTs calculados sob a proteção correspondente. `app/pautas/services.py:367-398`, `app/ponto/services/cobertura.py:312-347`.

#### A única medida que falta

**DIFF exato do contador contra seu universo real, com alcance por destinatário divergente.**

Em uma única fotografia consistente, mediante transação somente leitura:

1. Enumerar os contadores existentes e os destinatários das pautas vivas.
2. Para cada destinatário, contar as pautas vivas com `lido_em IS NULL` e as pautas vivas com prazo anterior à data local.
3. Comparar ambos os resultados com `nao_lidas` e `atrasadas` gravados.
4. Nos destinatários divergentes, medir as pautas e os colabs/dia-colab identificáveis, inclusive em competência entregue.

Esses são os predicados reais de `app/pautas/services.py:382-398`, `app/pautas/models.py:57-64`, com classificação de entrega em `app/folha/export.py:668-707`.

O comando `lavrar_pautas` em dry-run retorna zero sem calcular essa divergência. A aplicação escreve. A virada do dia também pode produzir divergência temporária de atrasadas. `app/pautas/management/commands/lavrar_pautas.py:1-9,42-52`.

**Decisão:** se o DIFF exato for zero, cabe aviso. Se houver divergência, aplica-se o corte de dez ao alcance identificado do contador errado, considerando eventual dinheiro errado exportado. O prejuízo individual causado pela concorrência permanece [nao verificado]. `CLAUDE.md:233-238`.

Com os números atuais, **a f6 continua pendente dessa única medida**.

## 3. Contratos mínimos das obras aprovadas

### ORDEM-CADASTRO-CELULA — f1

**O que muda e onde**

- Na origem dos atos, adquirir Empresa quando requerida a proteção da entrega, depois todos os Colaboradores envolvidos por PK, antes de escrever vínculo ou célula. Reutilizar as portas existentes. `app/folha/export.py:599-618`, `app/chamados/models.py:3239-3249,3277-3306`.
- Relêr colaborador, vínculo, vigência, célula e condições necessárias à decisão. Usar os objetos relidos na regeneração. `app/chamados/services/trava_do_colaborador.py:103-123`, `app/ponto/portas/celula.py:267-357`.
- Alcançar a origem da propagação em lote, a criação e alteração de vínculos, a folga e o cadastro futuro. `app/escala/services/cadastro_tipo.py:342-372`, `app/colaboradores/services/vinculo.py:313-425`, `app/escala/folgas.py:173-234,308-314`, `app/ponto/services/cadastro_futuro.py:30-66`.

A guarda condicionada à cobrança precisa deixar de determinar a proteção de Colaborador. O encaixe de Empresa precisa ocorrer nos chamadores, pois adquirir C antecipadamente pode alterar a fronteira da lavra. `app/ponto/portas/celula.py:267-282`, `app/ponto/services/cartorio.py:2444-2458`.

**RED a escrever**

- Regeneração sem cobrança × edição humana, com barreira depois da leitura. A edição deve conservar seu DNA.
- Vínculo futuro com aceite × desligamento ou edição da célula futura.
- Foto mensal de folgas × plano com cobrança viva.
- Propagação de template em lote × alteração de cadastro de um dos donos.

Mutantes devem restaurar a trava condicional, o objeto anterior à releitura e a aquisição intercalada de donos. `app/ponto/portas/celula.py:267-357,726-741`, `app/colaboradores/services/vinculo.py:313-425`, `app/escala/services/cadastro_tipo.py:342-372`.

**Quem mais lê:** produtor do DNA, cartório, fechamento e reconciliação pós-vínculo. A cobertura de x_8 acrescenta `pos_vinculo.py`, `regua_defesa.py` e o gerador ao exame das fronteiras transacionais. `app/ponto/management/commands/gerar_celulas.py:73-90`, `app/ponto/portas/celula.py:519-547`, `app/colaboradores/services/pos_vinculo.py:80`, `app/escala/regua_defesa.py:717-723`.

### ORDEM-CREDENCIAL — f4

**O que muda e onde**

- Atomizar reset e senha temporária na porta existente, adquirir Colaborador antes de User, reler ambos e gravar somente os campos do ato. `app/core/credenciais.py:47-80`.
- No comando em lote, adquirir todos os colaboradores por PK antes da primeira escrita e reconfirmar a seleção sob a proteção. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-48,64-70`.
- Cobrir os escritores da mesma credencial que alteram acesso, perfil ou a troca obrigatória de senha. A troca pelo próprio dono também possui gravações separadas de User e Colaborador. `app/core/credenciais.py:84-149,207-231`, `app/api/views_core.py:1230-1238`, `app/api/views.py:2895-2903`, `app/core/views.py:292-305`.

**RED a escrever**

- Carregar uma instância de credencial ativa, efetivar o desligamento pela porta real e executar reset a partir da instância antiga. O acesso deve conservar o estado de desligamento.
- Reset individual × desligamento e reset em lote × desligamento, com duas conexões e verificação do término e estado final.
- Troca pelo próprio dono × reset, verificando que senha e flag de troca obrigatória correspondem ao ato vencedor.

Mutantes devem restaurar `User → Colaborador`, gravação integral e aquisição de Colaborador por iteração. `app/core/credenciais.py:47-124,207-231`, `app/colaboradores/services/desligamento.py:157-184,230-232`.

**Quem mais lê:** telas de cadastro, diagnóstico de login, autenticação do aplicativo e web, reativação e auditoria de credenciais. `app/colaboradores/views.py:1614,1631,1723,1738`, `app/colaboradores/management/commands/diagnostico_login.py:32-34`, `app/api/views.py:121,240`, `app/api/views_core.py:175,224`, `app/colaboradores/services/desligamento.py:315-330`.

## 4. Ordem e dependências

**F1 e F4 são independentes por código nos contratos delimitados.** Ambas reutilizam a aquisição de Colaborador que já existe. A correção de credenciais pode avançar em paralelo. `app/chamados/models.py:3277-3306`, `app/core/credenciais.py:47-149`, `app/ponto/portas/celula.py:267-357`.

F1 tem precedência de entrega por desbloquear **P4-SYNC-FERIADO**, dependência expressamente registrada em `app/docs/BACKLOG.md:2214-2215`.

A quarta pergunta do corte posterior também exige conferir se alguma entrada de juiz alcançada pela f1 está em unificação na DIA-DA-BATIDA-JUIZ-UNICO. A f1 usa o cartório existente e seu contrato trata da serialização e releitura. A coincidência integral com entradas ainda em construção permanece [nao verificado]. `app/docs/CORTES.md:854-855`, `app/docs/BACKLOG.md:1929`, `app/ponto/portas/celula.py:530-547`.

## 5. Fechamento

A cobertura x_8 examinou 24 famílias, com zero certificadas até a última trava de todos os ramos. Esse dado impede declarar encerrado o censo universal, cuja certificação permanece [nao verificado].

Os dois contratos propostos realizam a ordenação e a releitura pelas portas existentes. Os resultados cadastrais e os universos vazios ficam com seus avisos. A única medição adicional requerida para decidir a f6 é a comparação exata dos contadores. `CLAUDE.md:175-180,233-238`, `app/pautas/services.py:382-398`.

**Zero leis novas necessárias.** Os contratos utilizam as proteções existentes, conforme a L-117. `app/docs/LEIS.md:140`.

Nenhum arquivo criado, editado ou apagado nesta leitura.

## 20/12 18:17 · sessao ef21752e59f8 · - · - · origem=Ronald (tmux)

**f2 — SAÍDA SIMPLES, aviso.** O pareador existe, mas a regularização julga antes do atomic e escreve Justificativa antes do atendimento. A aprovação DP já oferece a ordem correta. `app/ponto/services/regularizacao.py:52-135`, `app/ponto/services/justificativa.py:281-335`. O número decisivo é zero colaboradores, zero dias e zero entregues no universo auditado. `x_2_sonda_f2.md`, `mede.py:25-78`. A auditoria pode falhar, de modo que alcance histórico e dano financeiro permanecem [nao verificado].

**f3 — SAÍDA SIMPLES, aviso cadastral.** Zero matrículas ausentes dentre 1.016 colaboradores. Os 538 colaboradores/624 dias de atos representam exposição. O máximo cruzamento diário é 1/537 colaboradores, 1/552 dias. `x_3_sonda_f3.md`, `mede.py:99-139`. A alocação já trava e relê a maior matrícula, embora sua transação interna termine antes do `super().save()` quando inexiste atomic externo. Saves parciais podem omitir a matrícula calculada. `app/colaboradores/models.py:427-439`, `app/colaboradores/services/colaborador.py:126-160`. O TXT usa `codigo_dominio`. `app/folha/export.py:841`.

**f4 — OBRA para credenciais, saída simples para normalização.** A normalização tem zero candidatos CPF/CNPJ e zero pares C–E no dado fornecido. A geração padrão alcançaria 264 colaboradores, 220 deles desligados, e a forçada 1.016, incluindo 443 desligados. Os 702 dias do conjunto padrão desligado representam células existentes. Zero atos concorrentes auditados e zero competência entregue. `x_4_sonda_f4.md`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-70`. A obra se justifica pelo universo direto medido de 220 colaboradores, com dano consumado [nao verificado]. O reset integral de User pode restaurar estado antigo de acesso e inverte a precedência do desligamento. `app/core/credenciais.py:47-80`, `app/colaboradores/services/desligamento.py:157-184,230-232`.

**ORDEM-CREDENCIAL:** adquirir C pela porta existente, reler cadastro/User, escrever campos específicos de User e flag do colaborador no mesmo atomic. No lote adquirir todos C por PK antes da primeira escrita e reconfirmar seleção. `app/chamados/models.py:3239-3306`, `app/core/credenciais.py:47-149`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`.

A troca do próprio dono também separa a escrita User da flag C e precisa da mesma porta. `app/core/credenciais.py:207-231`, `app/api/views_core.py:1230-1238`, `app/api/views.py:2895-2903`, `app/core/views.py:292-305`. A tela de usuários de sistema aceita User staff vinculado a C, exigindo conferir essa condição. `app/core/views_usuarios.py:325-353`.

RED principal: carregar C/User ativo, desligar e então resetar a partir da instância antiga. O acesso deve continuar bloqueado e senha/flag corresponderem ao reset. RED concorrente em duas transações, incluindo lote multidono, deve verificar conclusão e ordem de aquisição, matando o retorno de User → C. Preservar os testes de trilha e segredo. `app/core/tests/test_bug116_credencial_deixa_trilha.py:65-124`.

F4 pode avançar independentemente de F1, pois reutiliza a trava C já existente. F1 tem prioridade pela dependência registrada de P4. `app/chamados/models.py:3239-3306`, `app/docs/BACKLOG.md:2214-2215`.

As saídas simples seguem `CLAUDE.md:233-238`. Recontagem independente das sondas permanece [nao verificado], pois o dado entregue contém os laudos e tabelas, sem os arquivos integrais de saída ou os scripts `mede.py`. Nenhum arquivo foi criado, editado ou apagado.

## 20/12 18:16 · sessao 88a31fcf57d9 · - · - · origem=Ronald (tmux)

**F5 — SAÍDA SIMPLES, aviso.** Zero colaboradores, zero dia-colab, zero competência entregue no universo observado. O arquivamento adquire travas por item dentro do atomic, e a revalidação faz o mesmo pelo signal. A aquisição coletiva já existe na origem. A única revalidação do acervo ocorreu fora da janela da sonda. `app/chamados/views_arquivar.py:146-159`, `app/chamados/services/arquivo.py:170-175`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:2516-2524,3277-3306`. Dano histórico e dinheiro errado exportado [nao verificado].

**F6 — falta uma medida decisória.** Os zero contadores certamente divergentes de quatro medem somente excesso sobre pautas vivas. Os 17 e 88 colaboradores representam uniões, com apenas três donos comuns e zero dia-colab comum. Dano efetivo [nao verificado].

Medir, numa fotografia consistente somente leitura, a divergência exata por destinatário entre:

- `nao_lidas` gravadas e pautas vivas com `lido_em IS NULL`.
- `atrasadas` gravadas e pautas vivas com prazo anterior à data local.

Contar os destinatários divergentes e o alcance identificável em colaboradores, dia-colab e competência entregue. Os colaboradores vinculados ao destinatário constituem alcance do contador errado, enquanto o prejuízo individual permanece [nao verificado]. `app/pautas/services.py:382-398`, `app/pautas/models.py:57-64`, `app/folha/export.py:668-707`.

**Atenção:** o comando `lavrar_pautas` em dry-run retorna zero sem calcular divergências. O `--apply` escreve. A medição exige consultas de leitura com os predicados acima. A virada do dia também explica divergência temporária de atrasadas. `app/pautas/management/commands/lavrar_pautas.py:1-9,42-52`.

A identidade do contador na cobertura foi confirmada na cópia. Os dois ramos usam **supervisao**, com ordem invertida CP → atendimento e atendimento → CP. O E4B trava separadamente o contador **dp**. `app/ponto/services/cobertura.py:244-249,312-347`, `app/chamados/services/fecho_runtime.py:130-142`.

As tabelas fornecidas permitem conferir a coerência dos números relatados. Recontagem independente das saídas integrais e do `mede.py` [nao verificado].

## 20/12 18:16 · sessao 84f2ddbcbdbc · - · - · origem=Ronald (tmux)

**F1 — OBRA: ORDEM-CADASTRO-CELULA.** Passa nas três perguntas pelo alcance contrafactual medido de 15 colaboradores e 106 dia-colab com alteração A2. Dano efetivo atribuível à corrida [nao verificado]. `CLAUDE.md:233-238`, `mede.py:220-248` (referência do anexo x_1).

- **Já faz?** Parcialmente. A regeneração trava C/E apenas quando encontra cobrança, usa vínculo recebido e células lidas sem trava. Pode sobrescrever o DNA de uma edição concorrente. `app/ponto/portas/celula.py:267-282,341-357,726-741`.
- **Quanto afeta?** 723 colaboradores, 55.165 dias examinados. 50.623 dias comparáveis, 4.542 excluídos. 186 divergentes até hoje + 22 futuros = 208. A2 mudaria em 106 dias de 15 colaboradores, previsto em 119 dias, com delta absoluto de 70.120 minutos. Zero dias em entregue, comparação financeira com universo vazio. `mede.py:220-248,323-399` (anexo x_1). A comprovação independente do universo e dos números permanece [nao verificado].
- **Cabe na origem?** Sim. E antes de C quando requerida a proteção da entrega, todos os C do ato antes de V/CD, releitura de vínculo, cadastro e células sob proteção. A antecipação precisa começar nos chamadores que já escrevem V ou travam CD. `app/colaboradores/services/vinculo.py:313-425`, `app/ponto/services/cadastro_futuro.py:30-66`, `app/escala/services/cadastro_tipo.py:342-372`.

**RED mínimo:** REGEN sem cobrança × edição humana, vínculo futuro com aceite × desligamento, plano × foto mensal com cobrança e propagação de template em lote. Preservar o DNA humano e a ordem julgamento→dinheiro, detectar mutantes que restauram aquisição condicional ou releitura anterior à trava. `app/ponto/portas/celula.py:267-357,519-547,726-741`.

**Limites:** divergência histórica pode ser irretroatividade legítima. Coincidência por dia civil mede exposição. A sonda exclui células editadas e ausentes. `app/ponto/management/commands/tripwire_celulas.py:1-7`, `mede.py:57-64,140-144,260-318` (anexo x_1).

**Dependência:** P4-SYNC-FERIADO espera esta entrega. A porta usa os leitores de DNA e cartório existentes. A eventual sobreposição da entrada do cartório com a DIA-DA-BATIDA-JUIZ-UNICO viva exige a quarta pergunta antes de abrir construtor. `app/docs/BACKLOG.md:1929,2214-2215`, `app/docs/CORTES.md:854-855`, `app/ponto/portas/celula.py:530-547`.

## 20/12 18:14 · sessao 14c20919d728 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: executar as tres medidas na sombra com a arvore f21f | onde: app/docs/CORTES.md:717

## 1. Condições da medida

As três sondas medem comportamentos específicos da obra. A correspondência com a main `52c5cb239` está [nao verificado].

O envelope aceita `SONDA_ARVORE=<copia>/app` juntamente com `--sombra`, permitindo consultar o banco de ensaio pelo código da f21f. `bin/sonda_leitura.sh:227-240`.

Cada sonda tem limite de 240 segundos no Python, transação somente leitura, rollback obrigatório e saída agregada. O tempo necessário para completar a frota está [nao verificado]. Uma execução parcial impede concluir que o impacto está abaixo do limite legal. `app/docs/CORTES.md:717`.

A competência é determinada pela janela da empresa. A entrega é determinada pelo TXT vigente, pela função `competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None)`. `app/folha/export.py:47,668-707`.

## 2. Proteção legada

**Onde roda:** sombra f21f. A reprodução legada que interessa à medida está na guarda específica da obra. `app/ponto/services/cartorio.py:1467-1494`.

**Autoridade:** `julgar_celula(colaborador, data, *, agora=None, apply_=True, write=None, forcar=False, teto_de_hoje=False, toque=False)`. A sonda observa a guarda real durante o julgamento forçado, em modo leitura. `app/ponto/services/cartorio.py:2533-2624`.

A trilha da reversão registra o DNA anterior e o restaurado, permitindo distinguir exposição de alteração comprovada. `app/ponto/portas/celula.py:1366,1381-1386`.

SONDA i1:

```python
import io
import logging
import signal
import sys
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr

from django.db import connection, transaction
from django.db.models import F, Q
from django.utils import timezone

from colaboradores.models import Empresa
from core.models import LogAuditoria
from escala.models import CelulaDia, EscalaColaborador
from escala.services.regeneracao import reescrita_da_celula
from folha.export import janela_competencia
from chamados.services.vigia_fio import competencia_do_dia_entregue
from ponto.janelas import janela_atual
from ponto.services import cartorio

MESES = (10, 11, 12)
S = defaultdict(set)
memo = {}
agora = timezone.now()


def dna_anterior(cel, reescrita):
    if reescrita == cel.editada_em:
        qs = LogAuditoria.objects.filter(
            acao="editar_dia",
            modelo="CelulaDia",
            objeto_id=cel.pk,
        )
        origem = "edicao"
    elif cel.dna_anterior:
        return cel.dna_anterior, "regeneracao"
    else:
        qs = LogAuditoria.objects.filter(
            acao="regenerar_celulas_vinculo",
            modelo="EscalaColaborador",
            objeto_id__in=EscalaColaborador.objects.filter(
                colaborador_id=cel.colaborador_id
            ).values("pk"),
            descricao__startswith=f"celula {cel.data} REVERTIDA ",
            valor_depois__revertida=True,
        )
        origem = "reversao"

    antes = qs.filter(
        criado_em__gte=reescrita,
        valor_depois__dna=cel.dna,
    ).order_by(
        "criado_em", "pk"
    ).values_list("valor_antes", flat=True).first()

    return (antes or {}).get("dna"), origem


def consultar_guarda(cel):
    resultado = set()

    def tracer(frame, event, arg):
        if (
            event != "call"
            or frame.f_code.co_name != "_proteger_ata_entregue"
            or frame.f_globals is not vars(cartorio)
        ):
            return None

        entrou_reproducao_legada = False

        def local(f, evento, valor):
            nonlocal entrou_reproducao_legada

            # cartorio.py:1486
            if evento == "line" and f.f_lineno == 1486:
                entrou_reproducao_legada = not f.f_locals["reproduz"]

            if evento == "return":
                resultado.add("guarda_examinada")
                if valor is True:
                    if entrou_reproducao_legada:
                        resultado.add("pulo_mesma_versao")
                    elif (
                        f.f_locals.get("reproduz") is True
                        and "comum" not in f.f_locals
                    ):
                        resultado.add("pulo_versao_anterior")
            return local

        return local

    anterior = sys.gettrace()
    sys.settrace(tracer)
    try:
        cartorio.julgar_celula(
            cel.colaborador,
            cel.data,
            agora=agora,
            apply_=False,
            forcar=True,
        )
    finally:
        sys.settrace(anterior)

    return resultado


def medir():
    janelas = [
        janela_competencia(e, m, 2026)
        for e in Empresa.objects.all()
        for m in MESES
    ]
    if not janelas:
        return

    qs = CelulaDia.objects.filter(
        data__gte=min(j[0] for j in janelas),
        data__lte=max(j[1] for j in janelas),
        julgada_em__isnull=False,
        dna__intervalo_livre=True,
        impressao__regex=r"^[0-9a-f]{64}$",
    ).filter(
        Q(regenerada_em__gt=F("julgada_em"))
        | Q(editada_em__gt=F("julgada_em"))
    ).select_related("colaborador__empresa").order_by("pk")

    alvos = []

    for cel in qs.iterator(chunk_size=500):
        emp = cel.colaborador.empresa
        fim = janela_atual(cel.data, emp)[1]

        if fim.year != 2026 or fim.month not in MESES:
            continue

        ata = cel.ata or {}
        if any(ata.get(x) for x in (
            "batida_sem_par",
            "marcos_intervalo_faltantes",
            "marcos_intervalo_acesos",
        )):
            continue

        reescrita = reescrita_da_celula(
            cel.regenerada_em, cel.editada_em
        )
        if reescrita is None or reescrita <= cel.julgada_em:
            continue

        k = (fim.month, cel.colaborador_id, cel.data)
        S["universo"].add(k)

        entregue = competencia_do_dia_entregue(
            cel.data, emp, memo=memo
        )
        if entregue:
            S["entregues"].add(k)

        versao = cartorio.versao_para(cel.data, emp) or 0
        if versao < cartorio.VERSAO_INTERVALO_ESCALAR:
            S["fora_horizonte"].add(k)
            continue

        if entregue:
            S["alvos"].add(k)
            alvos.append((cel, reescrita, k))

    for cel, reescrita, k in alvos:
        observacao = consultar_guarda(cel)
        S["julgados"].add(k)

        for rotulo in observacao:
            S[rotulo].add(k)

        if "guarda_examinada" not in observacao:
            S["sem_guarda_examinada"].add(k)

        if not observacao.intersection({
            "pulo_mesma_versao",
            "pulo_versao_anterior",
        }):
            continue

        S["pulos_legados"].add(k)

        antes, origem = dna_anterior(cel, reescrita)

        if not isinstance(antes, dict):
            S["trilha_inconclusiva"].add(k)
            continue

        atual = cel.dna
        if (
            antes != atual
            and antes.get("dna_versao") == atual.get("dna_versao")
            and antes.get("marcos") == atual.get("marcos")
        ):
            S["afetados"].add(k)
            S["afetados_" + origem].add(k)

            if "pulo_mesma_versao" in observacao:
                S["afetados_mesma_versao"].add(k)
        else:
            S["trilha_sem_contraexemplo"].add(k)


class Prazo(BaseException):
    pass


def interromper(*_):
    raise Prazo()


estado = "completo"
logging.disable(logging.CRITICAL)
signal.signal(signal.SIGALRM, interromper)
signal.setitimer(signal.ITIMER_REAL, 240)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
                cursor.execute("SET LOCAL statement_timeout = '10000ms'")

            with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
                medir()
        finally:
            transaction.set_rollback(True)
except Prazo:
    estado = "parcial_prazo"
except Exception:
    estado = "parcial_erro"
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)

print(f"S1 estado={estado} universo_execucoes=1")

bases = {
    "entregues": "universo",
    "fora_horizonte": "universo",
    "alvos": "universo",
    "julgados": "alvos",
    "guarda_examinada": "alvos",
    "sem_guarda_examinada": "alvos",
    "pulos_legados": "guarda_examinada",
    "pulo_mesma_versao": "guarda_examinada",
    "pulo_versao_anterior": "guarda_examinada",
    "afetados": "alvos",
    "afetados_mesma_versao": "alvos",
    "afetados_reversao": "alvos",
    "afetados_regeneracao": "alvos",
    "afetados_edicao": "alvos",
    "trilha_inconclusiva": "pulos_legados",
    "trilha_sem_contraexemplo": "pulos_legados",
}

for mes in (*MESES, "total"):
    def recorte(nome):
        return {k for k in S[nome] if mes == "total" or k[0] == mes}

    for rotulo, base in bases.items():
        a, b = recorte(rotulo), recorte(base)
        print(
            f"S1 comp={mes} medida={rotulo} universo={base} "
            f"colabs={len({k[1] for k in a})}/{len({k[1] for k in b})} "
            f"dia_colab={len(a)}/{len(b)}"
        )
```

### O que os números respondem

| Medida | Resposta ao LAÇO |
|---|---|
| `alvos` | Universo entregue exposto à reprodução legada após reescrita. `cartorio.py:1476-1494` |
| `afetados_mesma_versao` | Bloqueio específico da f21f com mudança de DNA comprovada. `cartorio.py:1486` |
| `afetados_reversao` | Casos com testemunha da reversão registrada. `portas/celula.py:1381-1386` |
| `trilha_inconclusiva` | Pulos observados cuja alteração anterior precisa de comprovação. |
| Dinheiro errado exportado | [nao verificado]. |

O `total` deduplica colaboradores entre as três competências. A proteção medida responde pela relavratura impedida. O efeito financeiro exige comprovação adicional. `app/ponto/services/cartorio.py:1742-1746`.

## 3. Reconciliador de cobranças escalares antigas

**Onde roda:** sombra f21f. A sobreposição da ata antiga, o CREATE escalar e a inibição da retratação pertencem ao comportamento examinado da obra. `app/ponto/management/commands/reconciliar_grade.py:193-201,242-247,308-323`.

**Autoridades conferidas:**

- `Command.handle(self, *a, **o)` e `_relavrar_orfa(self, ch, marks, apply)`. `app/ponto/management/commands/reconciliar_grade.py:73,449`.
- `classificar_falta(colaborador, data_evento, celulas=None, *, carga=None, agora=None)`. `app/escala/servico_jornada.py:280`.
- `periodos_do_dia(celula, tipo_escala, *, com_intervalo=True, vinculos_por_id=None, ata_recusada=False, conferir_tipo_nominal=False, contexto_intervalo=None, batidas_para_perguntas=None, turnos_para_perguntas=())`. `app/ponto/juiz_batida.py:1305-1307`.

A sonda usa o comando real em shadow. A seleção em memória, após colher seu universo, restringe o processamento às pessoas com ata escalar no período. A presença dessa ata é condição necessária da sobreposição investigada. `app/ponto/management/commands/reconciliar_grade.py:82-105,193-201`.

SONDA i2:

```python
import io
import logging
import signal
import sys
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from types import SimpleNamespace

from django.db import connection, transaction

from colaboradores.models import Empresa
from escala.alimentacao import celulas_do_periodo
from escala.servico_jornada import classificar_falta
from folha.export import competencia_entregue, janela_competencia
from ponto.marcos import marco_escalar
from ponto.juiz_batida import periodos_do_dia
from ponto.services import cartorio
from ponto.management.commands import reconciliar_grade as RG

MESES = (10, 11, 12)
S = defaultdict(set)
U = set()
UCAND = set()
UGRADE = set()
UENTREGUE = set()
entregues = set()


def identidade(m):
    return (m.get("marco"), m.get("motivo"), m.get("tipo"), m.get("hora"))


def julgar_atual(colab, data, agora):
    atual = None

    def tracer(frame, event, arg):
        if (
            event == "call"
            and frame.f_code is cartorio._julgar_colab_corpo.__code__
        ):
            return local
        return None

    def local(frame, event, arg):
        nonlocal atual

        # Ata atual, imediatamente antes da guarda de entrega.
        # cartorio.py:1701
        if event != "line" or frame.f_lineno != 1701:
            return local

        l = frame.f_locals
        cel, dia = l["cel"], l["dia"]

        if cel.data != data or dia is None:
            return local

        # Condições da publicação escalar real, cartorio.py:1773-1776.
        if (
            l["classe_vinculo"].dispensa_falta_de_batida
            or l["_isento"]
            or cel.trabalha is not True
            or (cel.dna or {}).get("intervalo_livre") is not True
            or dia.get("tipo_dia") != "trabalho"
            or dia.get("justificado")
            or not l["_turno_encerrado"](data)
            or (l["_regra_do_dia"](data) or 0)
                < cartorio.VERSAO_INTERVALO_ESCALAR
        ):
            atual = set()
            return local

        ec = l["vinculo_da_lavra"](data)
        if ec is None:
            return local

        n_bat = sum(
            isinstance(x, dict)
            and not x.get("missing")
            and not x.get("dispensada")
            for x in (dia.get("celulas") or [])
        ) + len(dia.get("orfas") or [])

        turnos = (
            tuple(t for t in l["_turnos_para_intervalo"]()
                  if t.data_turno == data)
            if n_bat > 2 else ()
        )

        testemunha = SimpleNamespace(
            data=data,
            dna=cel.dna,
            ata=l["ata"],
            colaborador_id=colab.pk,
            escala_geradora_id=cel.escala_geradora_id,
        )

        resposta = periodos_do_dia(
            testemunha,
            ec.tipo_escala,
            vinculos_por_id={ec.pk: ec},
            batidas_para_perguntas=(
                n_bat, tuple(b.timestamp for b in l["bs"])
            ),
            turnos_para_perguntas=turnos,
        )

        atual = {
            identidade(m)
            for m in resposta.get("marcos_intervalo_faltantes", []) or []
            if marco_escalar(m)
        }
        return local

    anterior = sys.gettrace()
    sys.settrace(tracer)
    try:
        cartorio.julgar_celula(
            colab, data, agora=agora, apply_=False, forcar=True
        )
    finally:
        sys.settrace(anterior)

    return atual


def medir_competencia(emp, mes):
    ini, fim = janela_competencia(emp, mes, 2026)
    entregue = competencia_entregue(emp.pk, mes, 2026)

    overlays = {}
    acoes = {}
    existentes = {}
    retratados = set()
    instante = None

    def tracer(frame, event, arg):
        if event != "call":
            return None
        if frame.f_code is RG.Command.handle.__code__:
            return comando
        if frame.f_code is RG.Command._relavrar_orfa.__code__:
            return orfa
        return None

    def orfa(frame, event, arg):
        if event == "return":
            pai = frame.f_back
            if pai.f_code is RG.Command.handle.__code__:
                l = pai.f_locals
                k = (mes, l["c"].pk, l["dt"])
                acoes[k] = arg or "KEEP"
        return orfa

    def comando(frame, event, arg):
        nonlocal instante

        if event != "line":
            return comando

        l = frame.f_locals
        linha = frame.f_lineno

        # Universo original do comando, antes da carga histórica, :105.
        if linha == 105:
            instante = l["_agora_do_ato"]
            colabs = l["colabs"]
            ids = [c.pk for c in colabs]

            U.update((mes, cid) for cid in ids)
            if entregue:
                UENTREGUE.update((mes, cid) for cid in ids)

            carga = celulas_do_periodo(ids, ini, fim)
            candidatos = set()

            for (cid, dt), cel in carga.items():
                if (
                    dt < l["hoje"]
                    and cel.trabalha is True
                    and (cel.dna or {}).get("intervalo_livre") is True
                    and any(
                        marco_escalar(m)
                        for m in (cel.ata or {}).get(
                            "marcos_intervalo_faltantes", []
                        )
                    )
                ):
                    k = (mes, cid, dt)
                    S["atas_escalares"].add(k)
                    candidatos.add(cid)
                    if entregue:
                        entregues.add(k)

            UCAND.update((mes, cid) for cid in candidatos)

            # Poda em memória. Os demais não podem entrar no ramo :200.
            colabs[:] = [c for c in colabs if c.pk in candidatos]

        elif linha == 193:
            UGRADE.add((mes, l["c"].pk))

        elif linha == 200:
            k = (mes, l["c"].pk, l["dt"])
            overlays[k] = (
                l["c"],
                list(l["escalares"]),
                list(l["furo"].get(l["dt"], [])),
            )
            S["sobreposicao"].add(k)

        elif linha == 227:
            ck = (mes, l["c"].pk)
            existentes.setdefault(
                ck,
                (list(l["existing"]), dict(l["por_dia"])),
            )

        elif linha == 229:
            k = (mes, l["c"].pk, l["dt"])
            acoes[k] = "SUPPRESS_SUBST"

        elif linha == 244:
            k = (mes, l["c"].pk, l["dt"])
            acoes[k] = "CREATE"

        elif linha == 337:
            retratados.update(r[3] for r in l["retracts"])

        return comando

    cmd = RG.Command(stdout=io.StringIO(), stderr=io.StringIO())
    anterior = sys.gettrace()

    sys.settrace(tracer)
    try:
        cmd.handle(
            apply=False,
            empresa=str(emp.pk),
            ref=fim.isoformat(),
            dias=(fim - ini).days + 1,
            limit=0,
            so_retratar=False,
            verbosity=0,
        )
    finally:
        sys.settrace(anterior)

    for k, (colab, antigos, nominais) in overlays.items():
        dt = k[2]
        acao = acoes.get(k)
        if acao is None:
            S["acao_indeterminada"].add(k)
            continue

        if acao == "SUPPRESS_SUBST":
            S["cobertos"].add(k)
            continue

        S["acoes_observadas"].add(k)

        tipo, motivo, _ = classificar_falta(
            colab, dt, agora=instante
        )
        isento = RG.isento_art62(colab)

        if not motivo:
            S["lei_nominal_cala"].add(k)

        if nominais:
            S["nominal_descartado_grade"].add(k)
            if not isento and any(
                m[0] == motivo and m[1] == tipo for m in nominais
            ):
                S["nominal_descartado_confirmado"].add(k)

        vigentes = (
            set() if isento else julgar_atual(colab, dt, instante)
        )

        if vigentes is None:
            S["juizo_atual_indeterminado"].add(k)
            continue

        S["juizo_atual_obtido"].add(k)
        anteriores = {identidade(m) for m in antigos}
        obsoletas = anteriores - vigentes

        if not obsoletas:
            S["escalares_conservados_legitimos"].add(k)
            continue

        S["escalares_obsoletos"].add(k)

        if acao == "CREATE":
            S["create_com_escalar_obsoleto"].add(k)

            if not vigentes and (isento or motivo is None):
                S["create_falso"].add(k)

            if isento:
                S["create_falso_isento"].add(k)

        if acao.startswith("ORFA_"):
            S[acao.lower() + "_obsoleta"].add(k)

        existentes_colab, por_dia = existentes.get(
            (mes, colab.pk), ([], {})
        )

        ch = por_dia.get(dt)
        if (
            ch is not None
            and ch.pk not in retratados
        ):
            ctx = ch.contexto_json or {}
            cobradas = {
                identidade(m)
                for m in ctx.get("marcos_faltantes", []) or []
            

[truncado em 20000 de 41617 caracteres]

## 20/12 18:13 · sessao 90e022dcbd6a · MAPA-TRAVAS · sonda · origem=Code

RESUMO: obra | proximo: corrigir a ordem Colaborador → User na porta de credenciais | onde: app/core/credenciais.py:55

**Sonda f4 completa: 1/1**, conforme dado raspado. Execução independente [nao verificado].

### 1. JÁ FAZ?

- **Normalização:** já valida o formato de CPF/CNPJ e aborta diante de identificadores inválidos. Ainda escreve Colaborador antes de Empresa, ordem inversa à do fechamento mensal. `app/colaboradores/management/commands/normalizar_identificadores.py:89-112`, `app/ponto/services/fechamento.py:2323-2325`.
- **Credenciais:** falta ordenar as escritas. O reset grava User antes de Colaborador. O desligamento trava Colaborador antes de bloquear User. O reset também executa `u.save()` integral, permitindo sobrescrever um estado de acesso anteriormente lido. `app/core/credenciais.py:53-57`, `app/colaboradores/services/desligamento.py:158,230-231`.

### 2. QUANTO AFETA?

Números do dado raspado, segundo os seletores indicados.

| População | Colabs distintos | Dia-colab | Colabs / dia-colab exportados |
|---|---:|---:|---:|
| CPF candidato | 0 | 0 | 0 / 0 |
| CNPJ candidato | 0 | 0 | 0 / 0 |
| Mesmo par C-E | 0 | 0 | 0 / 0 |
| Senha padrão | 264 | 3.819 | 0 / 0 |
| Senha force | 1.016 | 54.034 | 0 / 0 |
| Padrão já desligado | 220 | 702 | 0 / 0 |
| Force já desligado | 443 | 9.076 | 0 / 0 |

Seletores: `app/colaboradores/management/commands/normalizar_identificadores.py:31-55`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-48`, `app/colaboradores/services/desligamento.py:27-54`, `app/folha/export.py:668-707`.

- CPF planejados/inválidos: 0/1.016. CNPJ planejados/inválidos: 0/7.
- Reset, desligamento consumado, coincidência entre ambos e carimbos mensais: todos 0/0 no dado raspado.
- Dinheiro errado efetivamente exportado e colaboradores prejudicados por corrida [nao verificado].

### 3. CABE NA ORIGEM?

- **Normalização — saída simples.** Aviso de cadastro já normalizado, com zero candidatos atuais. `app/colaboradores/management/commands/normalizar_identificadores.py:99-102`.
- **Credenciais — obra.** Pela exposição medida, inclusive 220 desligados aptos no modo padrão. A correção cabe na porta existente, adquirindo Colaborador antes de User e relendo sob a trava. Um aviso isolado não resolve a concorrência. `app/chamados/models.py:3239-3282`, `app/core/credenciais.py:47-64`. Critério `CLAUDE.md:233-238`.

### Limites da sonda

- **Superestima:** aptidão para reset e células existentes medem exposição potencial. Necessidade real de reset e dano consumado [nao verificado]. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-62`.
- **Subestima:** auditoria best effort e transações abortadas podem escapar da contagem. `app/core/auditoria.py:17-27`.
- **Subestima:** normalizações anteriores e derivações mensais substituídas ou invalidadas escapam da fotografia atual. `app/colaboradores/services/colaborador.py:164-173`, `app/ponto/services/fechamento.py:1384,1434,2069`.
- A exportação é julgada pela competência da empresa atual e pela vigência do TXT. Histórico de transferências e valores efetivamente entregues [nao verificado]. `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-707`.

**Parecer:** obra para credenciais pelo alcance potencial superior ao corte de dez colaboradores. Saída simples para normalização. Ocorrência efetiva da corrida [nao verificado]. `CLAUDE.md:233-238`.

## 20/12 18:10 · sessao 0a106a9ef48e · MAPA-TRAVAS · sonda · origem=Code

RESUMO: saida simples | proximo: registrar f3 como inventário sem lacunas atuais | onde: CLAUDE.md:233-238

**Sonda f3 concluída 1/1.** Recorte desde 21/09/2026 até a execução (`mede.py:18-20,155`, anexo).

### 1. JÁ FAZ?

Sim, parcialmente. O `save()` já calcula a próxima matrícula, trava o colaborador de maior matrícula e relê o máximo (`app/colaboradores/models.py:427-439`).

Persistem duas fragilidades:

- A edição completa pode adquirir a trava do colaborador editado antes da trava do alocador (`app/colaboradores/services/colaborador.py:84-92,152-160`).
- A edição parcial pode calcular uma matrícula sem persistir esse campo (`app/colaboradores/services/colaborador.py:126-148`, `app/colaboradores/models.py:419-439`).

### 2. QUANTO AFETA?

| Medida | Colabs distintos | Dia-colab | Colabs em entregue | Fonte |
|---|---:|---:|---:|---|
| Matrícula ausente atual | 0/1016 | — | — | `mede.py:99-101` |
| Atos com trilha | 538 | 624 | 0 | `mede.py:103` |
| Última atualização | 532 | 532 | 0 | `mede.py:105-116` |
| Edição genérica | 171 | 176 | 0 | `mede.py:105-116` |
| Adição ao posto | 20 | 21 | 0 | `mede.py:105-116` |
| Transferência | 80 | 100 | 0 | `mede.py:105-116` |
| Adição e transferência no mesmo dia | 0/99 | 0/121 | 0 | `mede.py:118-121` |
| Adição e edição no mesmo dia | 0/190 | 0/197 | 0 | `mede.py:127-130` |
| Adição e última atualização no mesmo dia | 1/537 | 1/552 | 0 | `mede.py:131-134` |
| Atos de atualmente sem matrícula | 0 | 0 | 0 | `mede.py:136-139` |

Todos os dia-colab em competência entregue também resultaram em zero (`mede.py:89-97`, anexo).

Os 538 colaboradores representam alcance observado das trilhas. O número comprovado de vítimas de corrida permanece [nao verificado].

Dinheiro errado já exportado [nao verificado]. O identificador utilizado no TXT é `codigo_dominio` (`app/folha/export.py:838-850`).

### 3. CABE NA ORIGEM?

Sim. A alocação está concentrada no `Colaborador.save()` e as operações passam pela porta existente de colaborador (`app/colaboradores/models.py:415-439`, `app/colaboradores/services/colaborador.py:126-160`).

Para a população atualmente medida, basta registrar a ausência de pendências cadastrais, conforme o critério da ENTRADA-DE-OBRA (`CLAUDE.md:233-238`, `mede.py:99-101`).

### O que a sonda subestima ou superestima

- **Subestima** episódios históricos porque usa a matrícula atual, o último carimbo de atualização e trilhas selecionadas. Transações abortadas e matrículas posteriormente preenchidas permanecem [nao verificado] (`mede.py:37-84`).
- **Superestima** possíveis conflitos ao considerar edições genéricas e coincidências por dia civil como aproximação de concorrência (`mede.py:57-66,118-134`).
- **Pode subestimar ou superestimar** a exposição a competências entregues ao usar a empresa atual e o dia do ato. A transferência pode mudar a empresa do colaborador (`mede.py:22-35,90`, `app/colaboradores/views.py:1514-1529`).

**Veredito:** saída simples pelo dano cadastral observado de zero colaboradores, sem ocorrência medida em competência entregue. A dimensão histórica do risco de concorrência permanece [nao verificado] (`CLAUDE.md:233-238`, `mede.py:99-139`).

## 20/12 18:09 · sessao 1d7ea0aae488 · - · - · origem=Ronald (tmux)

**Sonda 2 — sombra f21f.** O comportamento escalar introduzido em `reconciliar_grade.py:193-201,242-247,308-312` é específico da obra. Correspondência com main 52c5cb239 [nao verificado].

O `Command.handle` com `apply=False` permite capturar o comportamento real, mantendo o universo e a janela do comando, com saída absorvida em memória. Pontos de captura:

| Linha em `app/ponto/management/commands/reconciliar_grade.py` | Informação |
|---|---|
| 98–105 | Universo real e histórico para piso |
| 119 | Falha da grade |
| 200 | Escalares antigos e marcas nominais que serão descartadas |
| 227 | Cobranças existentes, datas reivindicadas e índice das órfãs |
| 229 | Cobertura que suprime a cobrança |
| 240 | `KEEP` ou resultado real de `_relavrar_orfa(..., False)` |
| 244 | CREATE escalar contado |
| 323 | Chamado que seria retratado |

A comparação vigente deve reconstruir a testemunha antes da proteção da competência em `app/ponto/services/cartorio.py:1701`, dentro de `julgar_celula(..., apply_=False, forcar=True)`. A chamada a `periodos_do_dia` precisa receber a ata recém-construída e `batidas_para_perguntas`, de acordo com `cartorio.py:1759-1787` e `juiz_batida.py:1305`. Sem essa testemunha, o juiz relê os escalares antigos. `juiz_batida.py:796-799`.

A classificação nominal usa `classificar_falta(colaborador, data_evento, celulas=None, *, carga=None, agora=None)` em `app/escala/servico_jornada.py:280`. Sua resposta isolada não demonstra invalidez do escalar antigo, pois um dia nominalmente limpo pode dever a pausa escalar. `app/escala/servico_jornada.py:420-487`.

Contar distintos colaboradores e dias-colaborador com escalar obsoleto, CREATE falso, `ORFA_DRY`, `ORFA_JA_CONFERE`, `ORFA_FIO_PRESO`, cobrança vigente sem RETRACT e marca nominal descartada ainda devida. Cobranças cobertas e respostas indeterminadas devem ter contadores próprios. `reconciliar_grade.py:227-247,284-323,449-494`.

A ausência de atas escalares persistidas mede o estado capturado. A incidência futura sob a obra permanece [nao verificado]. A medida não estabelece dinheiro errado exportado, e o fechamento da regra do laço depende da sonda financeira. `app/docs/CORTES.md:717`.

Nenhuma sonda executada. Nenhum arquivo alterado.

## 20/12 18:08 · sessao 9356e81c3e42 · MAPA-TRAVAS · sonda · origem=Code

RESUMO: saida simples | proximo: registrar aviso de universo auditado vazio no RELATO e BACKLOG | onde: CLAUDE.md:233-238

### Saída da f2

`f2 sonda completa / pedida 1/1`. Todos os indicadores retornaram `0/0` no dado raspado, cujo universo inicial é a auditoria `regul_retorno` desde 21/09/2026. `mede.py:25-78` (anexo).

### ENTRADA-DE-OBRA

**1. JÁ FAZ? Parcialmente.**

A regularização já usa o pareador oficial para verificar se o turno está aberto. Entretanto, realiza essa verificação antes da transação e escreve a justificativa antes de tratar os chamados. A aprovação do DP já adquire os donos antes de travar a justificativa. `app/ponto/services/regularizacao.py:60-104`, `app/ponto/services/justificativa.py:319-335`.

**2. QUANTO AFETA?**

| Indicador | Resultado |
|---|---:|
| Atos auditados | 0 |
| Justificativas referidas | 0 |
| Colaboradores distintos | 0 |
| Dia-colab | 0 |
| Colaboradores em competência entregue | 0 |
| Dia-colab em competência entregue | 0 |
| Justificativas comparadas nos dois TXT | 0 |

Fonte dos números: dado raspado da f2. Universo definido em `mede.py:25-78` (anexo).

Dinheiro errado já exportado permanece [nao verificado]. O universo vazio deixou a comparação financeira sem casos.

**3. CABE NA ORIGEM? Sim.**

A própria regularização dispõe do pareador, e a aprovação oferece o molde existente de aquisição dos donos. Pelo alcance observado, cabe um aviso simples. `app/ponto/services/regularizacao.py:60-104`, `app/ponto/services/justificativa.py:319-335`, `CLAUDE.md:233-238`.

### Limitações da sonda

- **Subestima:** a auditoria admite falhas sem desfazer o ato de negócio. Regularizações sem trilha ficam fora da população medida. `app/core/observ.py:94-154`.
- **Subestima:** ausências intermediárias e estados históricos posteriormente alterados ficam fora da contagem dos dias atuais das justificativas. `app/ponto/services/regularizacao.py:98-121`.
- **Superestima potencialmente:** a auditoria também registra regularizações que encontraram justificativas com saída já informada. Coincidência de atos no mesmo dia civil pode incluir operações sucessivas sem corrida. `app/ponto/services/regularizacao.py:98-104,143-151`.
- **Limite financeiro:** a comparação usa fechamentos gravados, sem reapuração. Dinheiro incorreto atribuível à concorrência permanece [nao verificado]. `app/folha/export.py:802-821`.

**Veredicto:** saída simples para o universo observado, com alcance real em produção [nao verificado]. `CLAUDE.md:233-238`.

Uma janela de leitura excedeu a dieta, com 143 linhas em `app/ponto/services/justificativa.py:281-423`.

## 20/12 18:08 · sessao ff6cd5b1f871 · - · - · origem=Ronald (tmux)

A sonda 3 deve usar a **sombra com a árvore f21f**. A publicação mista depende de `he_publicada`, introduzida pela obra segundo o anexo x_2. A presença desse comportamento na main 52c5cb239 permanece [nao verificado].

A captura segura consiste em interceptar em memória `particionar_ft`, preservar seu resultado original e chamar `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)`. O caminho chama `apurar_por_fatia` e conserva o resultado e os insumos usados pela lavra real. `app/ponto/services/fechamento.py:648-672,746,991-994,1222-1227`.

A captura anteriormente empregada no DIFF, com `lavrar_dias_pagos=True`, ativa o ramo escritor. Deve permanecer desativada nesta sonda. `app/ponto/management/commands/diff_calculador.py:137-158`; `app/ponto/services/fechamento.py:746,774-790,1453-1543`.

Os indicadores necessários são:

- Cobertura da avaliação por competência, usando `universo_da_competencia(mes, ano, empresa_id=None)`. `app/ponto/services/fechamento.py:505-566`.
- Dias normais sobreviventes, dias mistos e dias efetivamente publicados, pelas funções `periodos_bloqueados_do_motor` e `tem_decisao_do_dia`. `app/ponto/calculador/alimentacao.py:45-64,612-619,720-731`.
- Contribuição das parcelas sem decisão, por rubrica, e diferença em minutos entre a chamada real de `do_dia` e a mesma chamada com `he_publicada=None`, registrando valores sem autoridade como incomparáveis. `app/ponto/calculador/regras.py:697-708,905-919`.
- Colaboradores afetados em competências entregues e com matrícula efetivamente presente no TXT, usando `competencia_entregue(..., registro=True)` e `partes_da_linha(linha)`. `app/folha/export.py:224-256,668-705`.
- Comparação das versões gravadas de `DiaPago` por dia e das linhas exportadas pelo `diff_de_linhas`. `app/ponto/models.py:286-350`; `app/folha/services/vigia_txt.py:120-195`.

O resultado financeiro do oráculo permanece distinto da fonte efetiva do TXT, constituída pelo mensal gravado. Uma divergência contemporânea do TXT, isoladamente, não comprova erro exportado causado pela publicação mista. `app/ponto/services/fechamento.py:1216-1221,1517-1543`; `app/folha/export.py:802-856`.

O trecho de código completo da captura central e as referências foram enviados ao agente principal. A duração integral na frota permanece [nao verificado]. A execução deve ter limite temporal inferior a cinco minutos e indicar explicitamente qualquer cobertura parcial. Nenhum arquivo foi alterado e nenhuma sonda foi executada.

## 20/12 18:07 · sessao c51670ce288d · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 4 | fila 7 | proximo: fechar as corridas restantes da célula, a cobertura da pauta e certificar novamente | onde: app/ponto/portas/celula.py:272

## 1. Achados bloqueantes

### BLOQUEIA 1 — A guarda da regeneração composta continua sem proteção contra pagamento concorrente

`ato_autonomo` é falso dentro de atomic externo. Sem cobrança viva, a regeneração consulta K9 sem adquirir Empresa nem Colaborador. Com Colaborador anteriormente registrado, também pode consultar K9 sem Empresa. `app/ponto/portas/celula.py:272–294`.

Contraexemplo pela porta de produção

1. O administrador altera um calendário de folgas. A porta trava o vínculo e as células futuras. `app/escala/views.py:589–591`, `app/escala/folgas.py:668–688`.
2. A regeneração consulta K9 e encontra a competência aberta.
3. Outra transação confirma a marca de pagamento, adquirindo somente Empresa. `app/folha/services/competencia_paga.py:101–119`.
4. A primeira transação reescreve o DNA usando `_exp` anterior ao pagamento. `app/ponto/portas/celula.py:351–374`.

A lei ferida é o contrato de K10, que exige Empresa travada quando sua resposta decide uma escrita. D3 permanece incompleta. `app/folha/services/competencia_paga.py:40–46`.

### BLOQUEIA 2 — A competência corrente paga pode perder dias das duas superfícies

Contraexemplo

1. A competência corrente de A é paga e recebe uma pauta com um colaborador.
2. Outro colaborador com beco válido é transferido para A, mantendo um corte compatível.
3. C11 exclui a competência paga. `app/escala/services/cadastro_realidade.py:648–650`.
4. Nova execução da pauta encontra o segundo colaborador, mas a cabeça anterior impede qualquer nova escrita para aquela âncora, inclusive quando já feita pelo DP. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:152–156`.

O segundo colaborador fica fora da lista aberta e das filhas gravadas. Na m5, o universo da competência corrente ainda permitia sua presença no C11. `app/ponto/services/he_pendente_lavrado.py:341–346`, `x_2_diff_so_m7.patch` [nao verificado: numeração do anexo].

A lei ferida é a destinação do beco ao admin ou ao DP, declarada em `app/escala/services/cadastro_realidade.py:492–498`.

### BLOQUEIA 3 — Transferência concorrente pode derrubar a edição pela tela

Considere A e B com competências abertas.

- A edição identifica A antes da aquisição das travas. `app/ponto/portas/celula.py:727–734`.
- O cadastro transfere o colaborador para B por `salvar_inteiro`. `app/colaboradores/services/colaborador.py:152–160`.
- A edição adquire C, relê B e exige que B esteja registrada como travada. A exceção `EntregaNaoTravada` sobe. `app/ponto/portas/celula.py:735–737`, `app/folha/export.py:650–659`.
- A tela de feriado chama diretamente a porta e trata seus retornos, sem tratamento dessa exceção. `app/ponto/views.py:3649–3666`.

A mesma estrutura aparece na regeneração autônoma e na reversão. `app/ponto/portas/celula.py:285–291`, `:1389–1395`.

É regressão da m6 em uma operação válida com produtor cadastral existente. A borda precisa resolver a mudança de empresa antes de prosseguir. `CLAUDE.md:162–167`.

### BLOQUEIA 4 — A publicação de holerite pode vencer a guarda K9 depois da leitura protegida

Mesmo na operação autônoma com Empresa e Colaborador travados, a publicação do holerite pode confirmar entre a consulta K9 e a escrita da célula.

O publicador trava `LoteHolerite` e grava `publicado_em`. A proteção da célula utiliza outras linhas. `app/holerite/management/commands/processar_lote_holerite.py:125–147`, `app/ponto/portas/celula.py:732–778`.

Contraexemplo concreto. O lote já contém o holerite individual, ainda sem publicação. A edição lê K9 aberta. O publicador confirma o lote. A edição grava o dia usando a resposta anterior, embora K9 já o considere lavrado. `app/folha/export.py:731–740`.

É uma corrida anterior à m6 que permanece no caminho de produção abrangido pela entrega da guarda. A lei ferida é a proteção da competência lavrada, expressa em `app/ponto/portas/celula.py:157–165`.

A incidência dos quatro contraexemplos em produção está [nao verificado].

## 2. Novos achados de fila

| Fila | Contraexemplo e contrato afetado |
|---|---|
| 1 — Lista admin | Uma marca confirma depois da seleção das janelas e antes da carga das células. O C11 ainda pode apresentar o dia como pertencente ao universo aberto. A releitura da filiação não reconfirma K10. `app/escala/services/cadastro_realidade.py:648–656`, `:539–560`. |
| 2 — Manifesto da reata | A primeira execução registra P, mas descarta sua reata por pagamento. Depois do desfazimento da marca, outra execução reata P ao mesmo pai. Reverter o primeiro manifesto tenta desfazer o ato da segunda execução. O critério identifica o destino atual, sem identificar qual execução o escreveu. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:98–102`, `:128–137`, `:148–155`. A efetivação dessa reversão depende da porta de costura [nao verificado]. |
| 3 — Troca e permuta | Uma marca confirma depois da leitura aberta de um lado da troca e antes da edição. C já está travado, E não é adquirida. O mesmo vale para a permuta composta. `app/ponto/portas/celula.py:897–933`, `:1186–1263`, `:727–739`. Chamador produtivo externo dessas portas [nao verificado]. |
| 4 — Cadastro anterior à trava | A extensão do horizonte é calculada antes da aquisição de Empresa. Um corte que muda de 15 para 21 pode deixar a extensão no dia 14, enquanto a guarda posterior utiliza o corte novo. O restante da regeneração ainda recebe o vínculo original. `app/ponto/portas/celula.py:231–240`, `:290–294`, `:357–374`. |
| 5 — Ampliação de travas | Uma regeneração autônoma futura, sem cobrança e até com `apesar_da_lavra`, espera Empresa. O lote do fechamento também passou a travar empresas do escopo sem colaboradores elegíveis. `app/ponto/portas/celula.py:272–294`, `app/ponto/services/fechamento.py:748–765`. Contrato de escala da decisão LIBERA-E4B-0612-1550, `app/docs/RELATO.md:467`. |
| 6 — Recusa pelo corte sem motivo na tela | Se o corte mudar durante a apuração avulsa, o serviço devolve `empresa_alterada`, mas o botão apresenta apenas “Recalculo concluido: 0 colaboradores processados.” A trilha genérica também enquadra a recusa como guarda. `app/ponto/services/fechamento.py:1137–1142`, `:1587–1598`, `app/ponto/views.py:1275–1276`. |
| 7 — Contrato textual desatualizado | `fonte_da_lavra` ainda descreve somente exportação e holerite, embora já tenha terceira fonte. A documentação de `_competencias_exportadas` conserva descrição equivalente. `app/ponto/management/commands/gerar_celulas.py:135–159`, `:194–218`. |

## 3. Parte A — m7 e m7d

### A1. Bloqueio da m5

**A troca de filiação entre as duas cargas foi curada nas três escritas.** A assinatura conserva a empresa esperada, e o corpo comum confere a empresa e a situação do colaborador. `app/escala/services/cadastro_realidade.py:548–560`.

| Fronteira | Transferência ou inativação | Pagamento ou desfazimento |
|---|---|---|
| Cabeça da pauta | Antes da trava C, o cadastro divergente é descartado. Depois dela, o escritor cadastral espera. | A fonte K10 é consultada sob E. |
| Filhas | As mesmas travas protegem a lista definitiva e todas as filhas. | E permanece travada até terminar o atomic. |
| Reata | Confere novamente dono, atividade, fila, dia e pergunta. | K10 é consultado novamente sob E e C. |
| Admin | Detecta a transferência ou inativação entre as cargas. Uma mudança posterior à releitura ainda pode envelhecer a resposta. | Permanece a FILA 1. |

Fontes das quatro fronteiras. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–169`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112–139`, `app/escala/services/cadastro_realidade.py:539–560`.

### A2. Ordem de travas

- Pauta: E, depois C por PK crescente. O atomic é individual por empresa. Na execução ordinária, as travas são liberadas antes da empresa seguinte. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–128`.
- Reata: E, C, Chamado. A costura readquire o mesmo C e o mesmo destino, de forma reentrante. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:115–118`, `app/chamados/services/fio.py:1183–1190`, `:1040–1046`.
- Chamador produtivo desses comandos com atomic ancestral e travas anteriores [nao verificado].

### A3. Custo, instante e dias

A releitura ocorre por pai, mas filtra a empresa e o único colaborador antes de alimentar as portas. O custo adicional cresce com a quantidade de pais e suas janelas. Uma nova varredura integral da frota por pai não aparece nesse caminho. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112–131`, `app/escala/services/cadastro_realidade.py:539–546`.

O `agora` é o mesmo. As janelas são reconstruídas pelo cadastro atual, portanto uma mudança de corte pode modificar a janela concreta. A reata exige que a pergunta permaneça associada ao mesmo dia e pai em competência aberta. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:53–54`, `:128–132`.

Uma pergunta possui uma única FK `celula`, e `alimentar_portas` a indexa por essa FK. A hipótese de uma mesma pergunta aparecer simultaneamente em dois dias não se confirma nesse produtor. `app/chamados/models.py:3013`, `app/chamados/juizes.py:1864–1873`.

### A4 e A5. Cobertura e reversão

A pauta aceita a competência corrente paga quando chamada para seu mês e ano. Sua execução é um ato avulso por competência. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:75–81`, `:110–123`, `app/config/crons.py:914–921`.

A cobertura de novos dias após a primeira pauta permanece bloqueada pelo achado 2.

O manifesto de uma pergunta descartada é inofensivo enquanto ela não aponta para o pai registrado. A possibilidade de confundir uma reata posterior permanece na FILA 2. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:148–155`.

### A6. REDs e mutantes

| Caso | Asserção discriminante na cópia |
|---|---|
| T6d | Zero cabeça, filha e arquivo. `app/folha/tests/test_consumidores_competencia_paga.py:708–722` |
| T6f | Dois pontos de espera comprovados por PID e duas pautas gravadas. `app/folha/tests/test_consumidores_competencia_paga.py:788–794` |
| T6f releitura | Ausência de pauta após retirada do protesto. `app/folha/tests/test_consumidores_competencia_paga.py:796–815` |
| T6g | Destino original conservado e motivo específico contado. `app/folha/tests/test_consumidores_competencia_paga.py:840–858` |
| T6h | Exclusão do transferido, exclusão no lote multiempresa e exclusão do inativo antes da alimentação. `app/folha/tests/test_consumidores_competencia_paga.py:876–910` |

Os nove REDs e os oito mutantes possuem correspondência entre o nome do teste que caiu e a asserção esperada. `x_7_placares.txt:13–21`. A identificação da linha que efetivamente encerrou cada teste está [nao verificado]. [nao verificado]

Os dublês da m7 receberam os atributos e as portas necessários, preservando inclusive as contagens do relógio e da fila. As travas reais são testemunhadas pelo teste concorrente específico. `app/chamados/tests/test_e3_r3_c11_sem_banco.py:235–257`, `app/folha/tests/test_consumidores_competencia_paga.py:744–794`.

A m7d mantém as duas asserções de conteúdo do card, com a frase da tela atualizada. `app/ponto/tests/test_tela_gestao_he_filtros.py:392`, `:397`, `app/templates/relatorios/index.html:129–130`.

## 4. Parte B — m6

### B1. D1 e D2 — K9 e consumidores

| Leitor | Resultado |
|---|---|
| `_competencias_exportadas` | Usa o booleano de K9 e inclui marcas no universo candidato. `app/ponto/management/commands/gerar_celulas.py:172–191` |
| `fonte_da_lavra` | Reconhece as três fontes. `app/ponto/management/commands/gerar_celulas.py:213–218` |
| Cartório | Usa o booleano para impedir a lavra fora do vínculo em competência fechada. `app/ponto/services/cartorio.py:1296–1314` |
| `aplicar_col900` | Usa o booleano para preparar a reversão. `app/ponto/management/commands/aplicar_col900.py:59–79` |

A busca estática não revelou leitor produtivo de K9 que compare a lista com `['exportacao']` ou interprete a frase para decidir a escrita. Os comparadores encontrados são testes de fontes específicas. `app/folha/tests/test_k6_fechada_para_celula.py:71`, `app/ponto/tests/test_contract_competencia_lavrada.py:385–403`.

O ciclo de importação na carga dos módulos é evitado pela importação local de K10 dentro de K9. `app/folha/export.py:728`, `app/folha/services/competencia_paga.py:20`.

A ampliação do veto aos dias exclusivamente marcados alcança também o cartório. É consequência da composição solicitada de K9. `app/ponto/services/cartorio.py:1305–1314`.

### B2. D3 — Proteção real de cada ato

`get_autocommit()` distingue o estado da conexão. Uma regeneração chamada dentro de atomic recebe `False`, independentemente de possuir ou não as travas necessárias. Isso inclui `ATOMIC_REQUESTS`, `TestCase` transacional e comandos que abram atomic externo. Configuração produtiva de `ATOMIC_REQUESTS` [nao verificado]. `app/ponto/portas/celula.py:272–291`, `app/ponto/management/commands/gerar_celulas.py:349–353`.

| Ato composto | Classificação | Corrida e borda necessária |
|---|---|---|
| Cadastro futuro | BLOQUEIA 1 | A célula fica travada, pagamento confirma após K9. Adquirir E e C antes da seleção travada das células. `app/ponto/services/cadastro_futuro.py:30–65` |
| Calendário | BLOQUEIA 1 | Vínculo e células precedem a regeneração. Proteger a empresa e os donos na borda do calendário. `app/escala/folgas.py:648–688` |
| Restauração de vínculo | BLOQUEIA 1 | Referências travadas antes do suplemento futuro. Proteger antes de selecionar e restaurar vínculos. `app/colaboradores/services/vinculo.py:1061–1071` |
| Template | BLOQUEIA 1 | Cada propagação entra por atomic externo da invalidação mensal. A proteção deve abranger a seleção do lote antes das travas dos colaboradores. `app/escala/services/cadastro_tipo.py:342–372`, `app/ponto/portas/celula.py:118–133` |
| Gerador em lote | BLOQUEIA 1 | O command compartilha um atomic. Pode reler K9 aberta e reescrever após a confirmação do pagamento. `app/ponto/management/commands/gerar_celulas.py:327–353` |
| Troca e permuta | FILA 3 | Adquirir as empresas antes dos donos, cartas e células. `app/ponto/portas/celula.py:897–933`, `:1186–1263` |
| Desligamento | BLOQUEIA 1 | A cascata já possui C e as linhas de atendimento. A regeneração futura pode concorrer com a marcação. A borda é anterior à aquisição dos donos da cascata. `app/colaboradores/services/desligamento.py:158–184`, `:232`, `app/colaboradores/services/vinculo.py:685–691` |
| Plano de Folgas | Ordem prevista presente | Adquire E antes de C e dos vínculos, com abertura motivada da guarda. `app/escala/views_plano_folgas.py:115–123`, `app/escala/folgas.py:393–414` |

Quem chega com C registrado e sem E recebe uma leitura atualizada da filiação, mas continua exposto à marcação concorrente. Na regeneração com cobrança, a mudança também retirou a aquisição tardia de E anteriormente existente. A corrida anterior à guarda permanece aberta, enquanto a inversão por aquisição tardia foi evitada nesse ramo. `app/ponto/portas/celula.py:278–294`, `:727–739`, `:1387–1399`.

A guarda usa `_emp_id` relido. O horizonte anterior e partes do restante do ato ainda utilizam as instâncias originais, conforme a FILA 4. `app/ponto/portas/celula.py:231–240`, `:410–427`, `:477–483`, `:807–815`, `:1441–1446`.

### B3. Escala e ordem

Nas entradas autônomas examinadas, a aquisição nova precede a trava da célula. A reversão conserva o UPDATE condicional que protege contra DNA alterado desde a leitura inicial. `app/ponto/portas/celula.py:732–762`, `:1382–1415`.

A regeneração composta evita aquisição indiscriminada porque `get_autocommit()` retorna falso. Assim, a frota sem cobrança continua no ramo anterior. Toda regeneração autônoma, entretanto, passou a adquirir Empresa, inclusive quando dispensa a guarda. A ampliação desnecessária está na FILA 5. `app/ponto/portas/celula.py:272–294`, `app/docs/RELATO.md:467`.

Ausência universal de inversão envolvendo travas adquiridas por chamadores fora dos caminhos examinados [nao verificado].

### B4. D4 e D5 — Exportação e fechamento

A exportação usa a Empresa relida para abertura da porta, integração, classificação e montagem posterior. O corte anterior à trava saiu dessa decisão. `app/folha/views.py:157–210`.

O lote adquire Empresa antes de materializar o universo quando escreve em competência da GUARDA e chega sem colaboradores travados. O escopo passou a incluir empresas sem colaboradores elegíveis, conforme FILA 5. `app/ponto/services/fechamento.py:748–765`, `:789–796`.

No avulso, a janela calculada é comparada à janela relida. A divergência impede a gravação. `app/ponto/services/fechamento.py:1137–1142`.

Os consumidores do veto são:

- Trilha com `motivos_por_colaborador`. `app/ponto/services/fechamento.py:1597–1598`.
- Efeito financeiro no atomic, que levanta falha para veto diferente de `competencia_entregue`. `app/ponto/services/fechamento.py:2245–2250`.
- Outbox da regeneração, que conserva o pedido para nova tentativa. `app/chamados/reconciliador.py:1772–1782`.
- Tela que retorna a quantidade processada, conforme FILA 6. `app/ponto/views.py:1275–1276`.

**GUARDA-10-B-2511 preservada.** A proteção do mensal continua consultando a exportação vigente por K6. `app/ponto/services/fechamento.py:1872–1896`, `:1916`, `:1937–1949`, `app/docs/PROMPTS.md:2967`.

### B5. D6 e D7 — Migration e vocabulário

A migration tem dois caminhos coerentes. Em banco novo delega a criação ao `CreateModel`. Na tabela preexistente, confere as três colunas de FK e seus destinos declarados no modelo histórico. `app/folha/migrations/0014_competenciapagaforadosistema.py:11–45`.

A reaplicação independente sobre uma tabela preexistente correta está [nao verificado].

Os leitores produtivos localizados da recusa automática e do card acompanham `paga`, `MOTIVO_PAGA` e `todas_pagas`. `app/ponto/portas/he.py:411`, `app/ponto/services/ponta_pequena.py:35–64`, `app/ponto/services/gestao_he.py:519`, `app/templates/relatorios/index.html:129–130`.

Os usos residuais de `entregue` encontrados referem-se, entre outros, à entrega de cobrança e à exportação real. `app/chamados/services/cobranca.py:194–206`, `app/escala/folgas.py:755–808`.

Persistência histórica do motivo e consumidores em aplicativos móveis distribuídos [nao verificado].

### B6. REDs e mutantes da m6

| Caso | Mordida identificada |
|---|---|
| L1 / M1 e M2 | Fonte K9, retorno da operação e identidade integral da célula antes/depois. `app/folha/tests/test_competencia_paga_lote2.py:67–91` |
| L2 / M3, M4 e M5 | Marca confirmada entre leitura e escrita, precedência E→C, retorno barrado e foto intacta. `app/folha/tests/test_competencia_paga_lote2.py:100–141` |
| L3 / M6 | Linha de falta produzida pelo corte confirmado. `app/folha/tests/test_competencia_paga_lote2.py:168–187` |
| L4 / M7 | Mensal, DiaPago e janela da lavra. `app/folha/tests/test_competencia_paga_lote2.py:189–208` |
| L4b / M8 | Motivo `empresa_alterada` e mensal intacto. `app/folha/tests/test_competencia_paga_lote2.py:210–220` |
| L5 | Controle de recálculo em competência paga exclusivamente por marca. `app/folha/tests/test_competencia_paga_lote2.py:222–231` |
| L6 / M9 | Exige exceção específica para cada FK retirada. `app/folha/tests/test_competencia_paga_lote2.py:235–259` |

O placar registra 12 falhas esperadas na base e mortes nos nove mutantes. A numeração do placar desdobra L4 e L4b, enquanto o relato do construtor agrupava suas mutações. `x_7_placares.txt:2–11`, `x_4_construtor_m6.md` [nao verificado: numeração do anexo].

Os tracebacks e os diffs efetivamente executados dos mutantes da m6 estão [nao verificado].

Os dublês ajustados conservam as asserções anteriores. O selo da frota sem cobrança passa explicitamente pelo ambiente composto, com `get_autocommit=False`. Sua mordida permanece nesse regime

[truncado em 20000 de 21532 caracteres]

_5862 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
