# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 08:21** · publicado em **21/12/2026 08:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 08:21 · sessao 9bdd1a7810cc · - · - · origem=Ronald (tmux)

- O laço da MAIN calcula cada período diretamente e não contém a implementação de pausas preparadas da INTERVALO da qual dependiam as quatro correções mypy de e4. `app/ponto/motor_calculo_v2.py:2659`, `:2743`
- A composição congelada não contém as três funções acrescentadas por e4. O juiz calcula as pausas internamente. Não importar aquelas funções nem alterar a catraca por causa delas. `app/core/tests/test_medida_turno_do_par.py:133`, `app/ponto/juiz_batida.py:267`
- O censo da MAIN espera zero tomadores. Manter o gabarito. `app/escala/tests/test_contract_juiz_escala.py:70`, `:125`
- Aplicar o predicado existente da cauda às duas pontas de 12x36 e Comercial, separando entrada integral da entrada da base HE, inclusive nos leitores e no julgamento da pontualidade comercial. `app/ponto/motor_calculo_v2.py:1944`, `:1950`, `:3057`, `:3513`, `:3600`, `app/ponto/calculador/alimentacao.py:169`, `app/ponto/calculador/periodo.py:759`
- Preservar o adicional noturno na folga bloqueada sem liberar as demais rubricas bloqueadas. Preservar também na releitura e na projeção da partição FT. `app/ponto/motor_calculo_v2.py:1656`, `app/ponto/calculador/periodo.py:774`, `app/ponto/calculador/alimentacao.py:371`
- Deduplicar exclusivamente a parcela recuperada, pela identidade dia e par cru, ainda no motor. O total v2 soma ambos os objetos, e o deduplicador existente da releitura cobre o par colapsado. `app/ponto/motor_calculo_v2.py:342`, `app/ponto/calculador/periodo.py:692`, `:737`
- RED do par de 30/10, 02:00–06:00, devolvido duas vezes apesar de inexistir batida duplicada. Adicional de 205 minutos uma vez, jamais 410. Unidade exata e cadastro da pausa [nao verificado]. `app/docs/RELATO.md:13125`

## 21/12 08:20 · sessao 075d54618fa1 · - · - · origem=Ronald (tmux)

**Achado:** a ordem está presente no Plano de Folgas confirmado, porém ainda falta nas origens compartilhadas. A regeneração adquire Empresa e Colaborador somente quando há cobrança viva, potencialmente depois de escritas e travas de vínculo ou célula. `app/escala/views_plano_folgas.py:115-124`, `app/ponto/portas/celula.py:267-284`.

| Escritor | Estado na cópia |
|---|---|
| Plano de Folgas avulso/lote | Empresas ordenadas → colaboradores ordenados → vínculos relidos. Revalidação de empresa transferida precisa de prova. `app/escala/views_plano_folgas.py:115-124,135-174,182-244` |
| Edição de dia | Colaborador → célula. Guarda exportada consultada anteriormente. `app/ponto/portas/celula.py:707-737` |
| Troca e permuta | Colaboradores por PK → cartas → células. Empresa ausente. `app/ponto/portas/celula.py:868-889,1159-1181` |
| Vínculo | Escrita antes da aquisição pela regeneração. `app/colaboradores/services/vinculo.py:198-226,244-367` |
| Fechar vigência | UPDATE antes do suplemento futuro. `app/colaboradores/services/vinculo.py:660-692` |
| Calendário no vínculo | SAVE antes da sincronização. `app/colaboradores/services/vinculo.py:478-495` |
| Snapshot e desfazer ajuste | Vínculo → célula, sem aquisição prévia de Empresa/Colaborador. `app/colaboradores/services/vinculo.py:1053-1074,1168-1177` |
| Folga manual, alteração e lote | Foto gravada antes da regeneração. `app/escala/folgas.py:350-361,425-470` |
| Declaração e validação | Colaborador ou universo do fio adquiridos antes da declaração. Empresa ausente. `app/ponto/services/declarar_dia.py:180-194`, `app/chamados/services/validacao.py:589-597` |
| Foto mensal/futura | Trava vínculo inicialmente. Futura trava células e continua com objeto anterior. `app/escala/folgas.py:173-175,209-234,667-689` |
| Cadastro futuro | Células por `(colaborador,data)` antes de regenerar. `app/ponto/services/cadastro_futuro.py:8-34,52-67` |
| Template | SAVE antes da propagação. Laço passado ordenado por colaborador, futuro sem ordenação global das Empresas. `app/escala/services/cadastro_tipo.py:309-329,342-384` |
| ESCALA-AUTO | Alteração/desfazimento precede regeneração. `app/escala/services/escala_auto_executor.py:101-107,144-148` |
| Desligamento | Colaboradores ordenados e universo de atendimento antes de fechar vínculos. Empresa ausente nessa entrada. `app/colaboradores/services/desligamento.py:156-181,232` |
| Cron de células | Atomic da frota, regen individual por colaborador; gerador cria células sem aquisição prévia. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`, `app/ponto/portas/celula.py:1436-1498` |

Entradas adicionais comprovadas são o calendário aplicado ao tipo em lote, reparentamento de folgas, correção retroativa, sinais após SAVE e alteração da flag de feriado. `app/escala/views.py:625-655`, `app/escala/folgas.py:520-592`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:197-245`, `app/escala/signals.py:34-83,86-134`, `app/colaboradores/services/vinculo.py:897-998`.

**REDs e controles existentes**

- Plano de Folgas testa Empresa → Colaborador → vínculo em `TransactionTestCase`. Ampliar para várias empresas, vários colaboradores e transferência concorrente. `app/escala/tests/test_atomicidade_plano_folgas.py:13-45`.
- Snapshot testa vínculo → célula. Precisa cobrir a coordenação anterior à primeira trava. `app/ponto/tests/test_cadastro_futuro_c3.py:272-283`.
- c29 preserva ausência de despacho desnecessário ao cartório. c30 verifica ausência de trava de colaborador no ramo sem cobrança. Distinguir aquisição obrigatória na origem da aquisição tardia ou redundante na regeneração, preservando a guarda de custo. `app/ponto/tests/test_e4b_c5_sem_banco.py:1490-1512`, `app/chamados/tests/e4b_c7_mutantes.py:151-154`.
- Preservar rollback de vínculo, template e município. `app/ponto/tests/test_cadastro_futuro_c3.py:111-195`.

A ordem canônica e as autoridades existentes estão em `app/folha/export.py:599-665` e `app/chamados/models.py:3239-3306`. O saldo herdado, incluindo os dois crons, entradas residuais e aquisição tardia após transferência consta de `app/docs/RELATO.md:12-13,25`.

Execução dos testes, cobertura universal e frequência real de concorrências [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 21/12 08:20 · sessao baadfd203cc3 · - · - · origem=Ronald (tmux)

### Arquivos em comum e trava viva

| Obra em voo | Conflito com oc1 |
|---|---|
| DIA grupo (a) | `app/chamados/services/disputa_emissao.py:786-811`. O grupo também tem terceiro sítio, cuja atribuição exata está [nao verificado]. Censo em `app/ponto/tests/test_contract_no_batida_date.py:172-174,233-238`. |
| DIA grupo (b) | `credito_parcial.py` espera `fechamento.py`. A lista integral do diff do grupo está [nao verificado]. `app/docs/CORTES.md:931`. |
| DIA grupo (d) | **Conflito direto:** `app/folha/export.py:478` é o sítio da DIA, e `:599-665` é a autoridade de trava necessária a oc1. `app/docs/RELATO.md:1203`. |
| DIA cl1 | **Conflito direto:** `app/ponto/services/fechamento.py:167` é a fatia cl1, e `:1621-1661,1759-1811` são escritores recebidos em B2. `app/docs/RELATO.md:5`. |
| O50 c21 | Escopo registrado em `app/escala/services/leitor_celula.py:38`, `app/ponto/supra_juiz.py:215` e `app/escala/services/previsto_cego.py:127`. Não há conflito demonstrado com o núcleo de oc1. Junção e inteira em voo, conforme `app/docs/RELATO.md:1123-1125,1258`. |
| ESMERIL c420 | Instrumento `bin/tests/test_censo_antes_da_vaga.sh:810`, sem interseção demonstrada no produto. `app/docs/CORTES.md:932`. |
| RF2b | Conflito caso oc1 migre o consumidor K1 em `app/chamados/services/fio.py`. RF2b recua a leitura do texto do ato e remove teste órfão em `app/folha/tests/test_os6_botao_do_dia_c6.py`. `app/docs/RELATO.md:3,1228`. |
| NOTURNO | Escopo em `app/ponto/motor_calculo_v2.py:1950`, sem interseção demonstrada com as origens de cadastro. `app/docs/RELATO.md:12554,12652`. |

Os diffs integrais das cópias em voo estão [nao verificado]. A trava se julga por arquivo em comum, conforme `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

**Rito obrigatório:** mão única, RED primeiro pela porta real, censo, mutantes, verificador Codex, inteira verde e opus final. `CLAUDE.md:159-174`. A referência vigente do portão LU2-06 é `app/docs/CORTES.md:657`. Moratória mantida pela `app/docs/LEIS.md:140`.

## 21/12 08:19 · sessao 712c4954e0e6 · - · - · origem=Ronald (tmux)

- **Regra:** a entrada anterior ao marco conta no trabalhado e no noturno em 12x36 e Comercial que cruzam a meia-noite. HE conserva sua decisão própria. Folga trabalhada paga adicional noturno mesmo quando HE foi recusada ou está pendente. `app/docs/CORTES.md:755,766`. CLT art. 73, CCT cl. 38-d e leis L-035/L-036 preservam a régua cadastrada. `app/docs/LEIS.md:85-86,667,687`.
- **REDs:** turno 23–05 com batidas 22:30–04:30, sem pausa, entrega 360 minutos trabalhados e noturnos de relógio e desconto zero. `app/docs/RELATO.md:171`, `app/docs/PROMPTS.md:14`. Controles diurno e Partido devem conservar recorte. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:87-89,146-154`.
- **Par duplicado:** em 30/10, o cálculo devolve duas vezes 02:00–06:00, sem batida repetida e faltando a entrada do turno. O registro aponta risco de pagar 205 minutos duas vezes após a cura. Esperado 205 uma vez, jamais 410. Cadastro, pausa, unidade exata do noturno e decisão individual [nao verificado]. `app/docs/RELATO.md:13125`. A chave física do par e a deduplicação existente estão descritas em `app/ponto/calculador/periodo.py:707-744`. A soma real inclui FT em `app/ponto/motor_calculo_v2.py:342`.
- **Vizinhos:** NOITE_COMUM passa a 725/0, col1010 passa a 748/0, RED6 passa a 720/0/420/0/0, RED7 DiaPago passa a `(748+295)/60`, preservando HE zero. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:82-108`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:109-120,291-302`. I28 passa a 744 trabalhados na releitura, mantendo seu gêmeo HE11 e pino v2 HE0. `app/ponto/tests/test_o280_bateria_da_lei.py:5133-5246,5254-5272`. P4c deixa de inverter pela regra V2. Preservar a prova do portão com fixture diurno 07–19, 05:30–06:30, e testar separadamente o turno noturno com 60 minutos efetivos. `app/ponto/tests/test_o280_bateria_da_lei.py:1243-1246,5042-5082`. Execução [nao verificado].
- **Mutantes:** restaurar corte da entrada, alargar a diurno/Partido, pagar HE sem autorização, usar trabalhado recortado no teto, zerar noturno em folga pendente/recusada, contabilizar cópia do par duplicado. Regras em `app/docs/CORTES.md:755,766`, `app/docs/PROMPTS.md:14`, `app/docs/RELATO.md:13125`. Mutantes rodam uma vez na cadeia do opus final. `app/docs/CORTES.md:760`. A regra precede o código. `app/docs/LEIS.md:138`. Nenhuma lei nova. `app/docs/LEIS.md:140`.

## 21/12 08:19 · sessao fa3e2040aa7b · - · - · origem=Ronald (tmux)

- Quatro falhas herdadas da INTERVALO, inclusive a anti-vacuidade da API, estão registradas em `app/docs/RELATO.md:12652`, `:12672`, `:12673` e `:12678`. Somente o ajuste do relógio pertence à NOTURNO.
- A MAIN mantém `TOMADORES = {}` em `app/escala/tests/test_contract_juiz_escala.py:70` e exige igualdade em `:235`. A composição registrada permanece em `app/core/tests/test_medida_turno_do_par.py:133`, com catraca em `:488`. Preservar ambos.
- A fixture da API já entra às 19h, no marco, com saída 07h01 e autoridade documentada de 12,02 contra foto 11,0. Preservá-la e executar o selo novamente. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96`, `:115`, `:120`.
- Nenhuma sobreposição comprovada entre o e5 mínimo e DIA grupo (a), O50, c420 ou RF2b. Os sítios da DIA estão em `app/ponto/tests/test_contract_no_batida_date.py:172`, `:232`, `app/ponto/services/vigia_pareador_celula.py:111` e `app/ponto/turnos.py:1864`. O50 está registrado em `app/docs/RELATO.md:1125`, c420 em `app/docs/CORTES.md:932` e RF2b em `app/docs/CORTES.md:931`, com despacho em `app/docs/RELATO.md:1247`. Diff integral das obras em voo [nao verificado].
- O e5 deve respeitar a fila de vagas já despachadas e a precedência de instrumento, sem adicionar dependência de pouso por arquivo comum. `app/docs/RELATO.md:1247`, `app/docs/CORTES.md:843`.

## 21/12 08:19 · sessao d314b053f217 · - · - · origem=Ronald (tmux)

**BRIEF técnico para l1**

- Corrigir `classe_do_lote` na origem da classificação (`app/chamados/services/validacao.py:1347–1383`), reaproveitando a identidade de irmã de `app/chamados/services/materializacao.py:137–161`. Preservar os filtros de elegibilidade do plantio, inclusive resposta vigente, ausência de materialização, pertencimento ao fato, exclusão de voo e `candidatas_lidas`.
- Exatamente uma batida irmã apurável entra na exceção. Contar batidas, inclusive duas ligadas à mesma pergunta de origem. `app/docs/BACKLOG.md:2940`, `app/ponto/models.py:45–49`.
- Adequar textos da recusa, classificação e interface. `app/chamados/services/validacao.py:1179`, `:1272`, `:1314`, `app/templates/chamados/partials/_lote_preview.html:14`, `app/templates/chamados/painel_gestao.html:17`.

**Respostas esperadas antes do código**

| Caso | Resultado |
|---|---|
| Nenhuma próxima | A |
| Exatamente uma irmã | A |
| Irmã exatamente a ±60 min | A |
| Irmã e batida retratada | A |
| Só batida retratada | A |
| Irmã e outra batida apurável | B |
| Duas batidas ligadas à mesma irmã | B |
| Outra disputa, dia, motivo, sufixo ou PK igual | B |
| Batida próxima sem elo | B |
| Batida alheia exatamente a ±60 min | B |
| Batida alheia a 60 min + 1 s | A |

Fundamento da matriz: `app/docs/BACKLOG.md:2940`, `app/chamados/services/materializacao.py:137–161`, `app/chamados/services/validacao.py:1370–1383`, `app/ponto/turnos.py:2992–3024`.

Provar pelo POST real da prévia que a irmã única entra no lote, a metade faltante grava e a irmã permanece intacta. Inserir uma batida alheia entre prévia e execução, inclusive entre a recusa barata e a classificação sob trava, e exigir recusa sem escrita. Demonstrar também que a irmã única admite a classificação A quando a paridade permanece quebrada, mas o materializador recusa o plantio. `app/chamados/tests/test_fila_validar_lote.py:155–163`, `app/chamados/services/validacao.py:1223–1247`, `app/chamados/services/materializacao.py:1583–1671`.

**Mutantes a matar**

- Retirar cada critério da identidade, aceitar qualquer irmã próxima ou ignorar a segunda batida. `app/chamados/services/materializacao.py:137–161`, `app/docs/BACKLOG.md:2940`.
- Deduplicar pelo elo de origem, excluir os limites de 60 minutos, incluir retratadas ou usar instante civil em lugar do slot. `app/ponto/models.py:45–49`, `app/ponto/turnos.py:2992–3024`, `app/chamados/services/validacao.py:1372–1383`.
- Suprimir a propagação de `DatabaseError`, retirar a reclassificação sob trava ou desarmar a paridade. `app/chamados/tests/test_fila_validar_lote.py:113–126`, `app/chamados/services/validacao.py:1235–1247`, `app/chamados/tests/test_bug_par_projetado.py:175–203`.

O teste de falha de consulta usa atualmente `.exists()`. Adaptar o mock à consulta efetivamente avaliada, preservando a prova da propagação da exceção. `app/chamados/tests/test_fila_validar_lote.py:113–126`.

Preservar as regressões de eleição de irmãs respondidas e ambíguas (`app/chamados/tests/test_bug_par_projetado.py:1362–1401`) e o vínculo do texto da recusa com o envelope vigente (`app/chamados/tests/test_ui_resposta_diz_o_que_e.py:459–474`).

O contador `irma ambigua` na sombra antes é pedido explícito em `app/docs/BACKLOG.md:2940`. Sua execução e os RED/mutantes permanecem [nao verificado].

## 21/12 08:19 · sessao 6b388d0fc251 · - · - · origem=Ronald (tmux)

**LOTE solta.** O RELATO das 08:17 registra a liberação, conforme o corte 0815. Não encontrei interseção nos arquivos de produção declarados pelas obras em voo. (`app/docs/RELATO.md:1`, `:1173`, `:1125`, `:1245–1249`)

| Obra | Conferência |
|---|---|
| DIA (a) | Nove arquivos no patch fornecido, nenhum dos seis arquivos do contrato LOTE. O `turnos.py` é dependência funcional, exigindo prova após junção. (`app/ponto/tests/test_contract_no_batida_date.py:172–238`) |
| DIA (b)/(d)/cl1 | Nenhum sítio J mapeado em `validacao.py` ou `materializacao.py`. O grupo (d) toca `export.py`, cl1d toca `fechamento.py`. (`app/docs/RELATO.md:1172–1173`, `:1250–1251`, `app/docs/CORTES.md:931`) |
| O50 c21 | Três arquivos de produção, `leitor_celula.py`, `supra_juiz.py`, `previsto_cego.py`. (`app/docs/RELATO.md:1123–1125`) |
| ESMERIL c420 | Selo `bin/tests/test_censo_antes_da_vaga.sh:810`. (`app/docs/CORTES.md:932`) |
| RF2b | `fio.py`, projeção da resposta e testes associados; nenhum sítio conhecido em comum. (`app/docs/RELATO.md:3`, `:1211–1212`, `:1228`) |

Os diffs integrais de (b)/(d)/cl1, O50, ESMERIL e RF2b, assim como os logs citados, estão [nao verificado]. A cópia não contém metadados Git para confirmação independente do hash [nao verificado].

P14 e O38 já pousaram. (`app/docs/BACKLOG.md:1143`, `app/docs/RELATO.md:1229`) A construção do LOTE fica liberada, respeitada a fila das duas vagas. (`app/docs/RELATO.md:1247`)

## 21/12 08:19 · sessao bcb879e7d0b8 · - · - · origem=Ronald (tmux)

**ENTRADA-DE-OBRA — aprovada quanto aos três critérios**, com quantidade de dias ainda [nao verificado].

- **Já faz? Não.** Qualquer batida apurável próxima retorna B, inclusive a irmã única. A exceção está expressamente decidida no BACKLOG atual, linha 2940. (`app/chamados/services/validacao.py:1380-1383`, `app/docs/BACKLOG.md:2940`)
- **Quanto afeta?** 50 perguntas, 27 colaboradores, 43 voltas e 7 saídas. São 27,78% dos 180 conflitos e 1,98% do universo de 2.526 perguntas. Supera o limiar de 10 colaboradores. Dias distintos, quantas efetivamente gravarão e impacto monetário [nao verificado]. (`x_2_medida.txt:7-10`, anexo fornecido, `CLAUDE.md:233-238`)
- **Cabe na origem? Sim.** Alterar `classe_do_lote` e compartilhar a identidade da irmã já implementada pelo materializador, preservando as respectivas elegibilidades, a janela inclusiva e o universo apurável. (`app/chamados/services/validacao.py:1347-1383`, `app/chamados/services/materializacao.py:137-161`, `app/ponto/models.py:45`, `app/ponto/turnos.py:2992-3024`)

**DECIDIDO PELA LEI `app/docs/BACKLOG.md:2940`:** exatamente uma batida próxima ligada à irmã pelo `pergunta_origem` permite classe A, cumpridos os demais requisitos. Multiplicidade ou outra batida próxima mantém B. Perguntas de lei: zero. A L-117 permanece respeitada. (`CLAUDE.md:193-203`, `app/docs/LEIS.md:140`)

Linha proposta para o construtor:

`LEI-AKITA: origem=app/chamados/services/validacao.py:1381, testemunha=app/chamados/services/materializacao.py:140 + app/ponto/models.py:45 + app/ponto/turnos.py:2992, RED=app/chamados/tests/test_fila_validar_lote.py:73 (a construir), quem-mais-le=app/chamados/services/validacao.py:1223 + :1244 + :1432; app/chamados/views_cobrar.py:306 + :371 + :384; app/core/views_ia.py:140; app/api/views_mensageria.py:560; app/chamados/services/materializacao.py:206 + :2323, juizes novos=0, padrao=juiz unico`

O padrão consta em `app/docs/GLOSSARIO.md:12` e seu uso é autorizado por `app/docs/PLANO-PADROES.md:55-67`. RED e mutantes, inteira da cópia, opus final e pouso pelo Code seguem `app/docs/LEIS.md:149`.

## 21/12 08:16 · sessao 8b02b7b43933 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda | onde: app/ponto/services/fechamento.py:648

```python
# Executar no ambiente Django inicializado, pelo leitor da sombra.
# Resultado da execução: [nao verificado].

import datetime as dt
import json
import logging
import signal
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch


def medir():
    ANO, MES = 2026, 12
    INI = dt.date(2026, 11, 21)
    FIM = dt.date(2026, 12, 20)
    UM = dt.timedelta(days=1)
    NV = '[nao verificado]'
    RUBRICAS = ('200', '243', 'trabalhadas')

    saida = sys.stdout
    falhas = Counter()
    erros = Counter()
    erros_internos = Counter()
    excecoes_motor = Counter()
    alvos = set()
    emitidos = set()
    comparados = set()
    exportacoes = {}
    varredura_finalizada = False

    class Prazo(BaseException):
        pass

    class Indeterminado(Exception):
        pass

    class HipoteseNaoConsumida(Exception):
        pass

    class Mudo:
        def write(self, texto):
            return len(texto)

        def flush(self):
            pass

    class Coletor(logging.Handler):
        def emit(self, registro):
            if registro.exc_info and registro.exc_info[0]:
                erros_internos[registro.exc_info[0].__name__] += 1
            elif registro.levelno >= logging.ERROR:
                erros_internos['ErroDeLogSemClasse'] += 1

    def emitir(registro, **campos):
        print(json.dumps(
            {'registro': registro, **campos},
            ensure_ascii=False,
            allow_nan=False,
        ), file=saida, flush=True)

    def parar(*_):
        raise Prazo()

    # Mesmo controle de falhas engolidas de x_1.
    # app/core/observ.py:60
    def ler(etapa, funcao):
        antes = engolidos()['total']
        logs_antes = sum(erros_internos.values())
        try:
            with transaction.atomic():
                resposta = funcao()
                if (
                    engolidos()['total'] != antes
                    or sum(erros_internos.values()) != logs_antes
                    or connection.needs_rollback
                ):
                    raise Indeterminado()
            return resposta
        except Exception as exc:
            falhas[etapa] += 1
            erros[type(exc).__name__] += 1
            return NV

    def instante(dia):
        return timezone.make_aware(
            dt.datetime.combine(dia, dt.time.min)
        )

    # app/ponto/turnos.py:2992,3295,3380
    # app/escala/utils.py:2488
    # app/ponto/catalogo/vereditos.py:16
    def identificar(c):
        ini, fim = janela_fechamento(MES, ANO, c.empresa)

        carga = turnos.CargaDaJanela(
            [c], ini, fim, dias_anteriores=1,
        )
        mapa = carga.dia_das_batidas(c, ate=agora)
        historico = carga._batidas_lidas.get(agora, {}).get(c.pk, [])

        if set(mapa) - {b.pk for b in historico}:
            raise Indeterminado()

        grupos = defaultdict(list)
        for b in historico:
            d = mapa.get(b.pk)
            if d is not None and INI <= d <= FIM and ini <= d <= fim:
                grupos[d].append(b)

        if not grupos:
            return []

        marcas = sorted(
            {
                b.pk: b
                for t in carga.turnos(c, ate=agora)
                for b in t.batidas
            }.values(),
            key=lambda b: (b.timestamp, b.pk),
        )

        grade = grade_espelho_janela(
            c, marcas, ini, fim, agora=agora, carga=carga,
        )['dias']

        if len(grade) != (fim - ini).days + 1:
            raise Indeterminado()

        celulas = CelulaDia.objects.filter(
            colaborador=c, data__range=(ini, fim),
        )
        humanas = datas_com_decisao_humana(celulas)
        por_dia = {
            cel.data: cel
            for cel in celulas
        }

        resultado = []
        for d, bs in sorted(grupos.items()):
            bs.sort(key=lambda b: (b.timestamp, b.pk))
            tipo = grade[(fim - d).days].get('tipo_dia')

            if not tipo:
                raise Indeterminado()

            if tipo != 'folga' or d in humanas or len(bs) % 2:
                continue

            alteracoes = {
                b.pk: ('E' if i % 2 == 0 else 'S', b.timestamp)
                for i, b in enumerate(bs)
                if b.tipo != ('E' if i % 2 == 0 else 'S')
            }

            if alteracoes:
                resultado.append({
                    'dia': d,
                    'batidas': bs,
                    'alteracoes': alteracoes,
                    'celula': por_dia.get(d),
                    'janela': (ini, fim),
                })

        return resultado

    def algum(valores):
        if True in valores:
            return True
        if NV in valores:
            return NV
        return False

    # app/folha/models.py:75
    # app/folha/export.py:668
    def exportacao_12(eid):
        if eid not in exportacoes:
            exportacoes[eid] = ler('exportacao_12', lambda: {
                'existe_registro': ExportacaoDominio.objects.filter(
                    empresa_id=eid, mes=MES, ano=ANO,
                ).exists(),
                'vigente': competencia_entregue(eid, MES, ANO),
            })
        return exportacoes[eid]

    # app/ponto/janelas.py:87
    # app/chamados/juizes.py:1092
    # app/escala/alimentacao.py:301
    # app/folha/export.py:668,709
    def guardas(c, r):
        dias = {r['dia']}
        dias |= {timezone.localdate(b.timestamp) for b in r['batidas']}

        detalhes = []
        empresas = {c.empresa_id}

        def estado(empresa, d, origem):
            cc = copy(c)
            cc.empresa = empresa

            fim = janela_atual(d, empresa)[1]
            ts = timezone.make_aware(
                dt.datetime.combine(d, dt.time(12))
            )

            return {
                'data': d.isoformat(),
                'origem': origem,
                'empresa_id': empresa.pk,
                'entregue': competencia_entregue(
                    empresa.pk, fim.month, fim.year,
                ),
                'fechada': bool(competencia_fechada(
                    cc, ts, data_turno=d,
                )),
                'trancada': dia_da_pergunta_trancado(
                    colaborador=cc, dia=d,
                ),
                'fechada_para_celula': competencia_fechada_para_celula(
                    empresa.pk, fim.month, fim.year,
                    colaborador_id=c.pk,
                ),
            }

        for d in sorted(dias):
            detalhes.append(estado(c.empresa, d, 'atual'))
            v = vinculo_do_dia_carregado(c.pk, d)

            if v is None:
                detalhes.append({
                    'data': d.isoformat(),
                    'origem': 'historica',
                    'empresa_id': NV,
                    'entregue': NV,
                    'fechada': NV,
                    'trancada': NV,
                    'fechada_para_celula': NV,
                })
            else:
                empresa = v.posto.empresa
                empresas.add(empresa.pk)
                detalhes.append(estado(empresa, d, 'historica'))

        agregado = {
            chave: algum([x[chave] for x in detalhes])
            for chave in (
                'entregue', 'fechada', 'trancada',
                'fechada_para_celula',
            )
        }
        protegida_x1 = algum([
            agregado['entregue'],
            agregado['fechada'],
            agregado['trancada'],
        ])

        return {
            **agregado,
            'protegida_x1': protegida_x1,
            'protegida': algum([
                protegida_x1, agregado['fechada_para_celula'],
            ]),
            'detalhes': detalhes,
            'exportacoes_12': {
                eid: exportacao_12(eid) for eid in sorted(empresas)
            },
        }

    # app/ponto/services/gestao_he.py:69,98
    # app/ponto/models.py:1315,1322
    def estado_he(c, d):
        vivo = estado_por_dia([c.pk], d, d)
        linha = DecisaoHE.objects.filter(
            colaborador=c, data=d,
        ).values('estado', 'origem', 'revogada_em').first()

        return {
            'estado_vigente': estado_do_dia(vivo, c.pk, d),
            'estado_registrado': linha['estado'] if linha else None,
            'origem': linha['origem'] if linha else None,
            'revogada': bool(linha['revogada_em']) if linha else False,
        }

    def minutos(horas):
        valor = Decimal(str(horas)) * Decimal(60)
        if not valor.is_finite():
            raise Indeterminado()
        return valor

    # Mesmo vetor de x_1, pela rubrica efetiva da empresa.
    # app/folha/export.py:388,421,1154
    def vetor(fech, rubricas):
        if fech is None:
            return {k: NV for k in RUBRICAS}

        valores = defaultdict(Decimal)
        faltantes = 0

        for evento, horas in eventos_do_fechamento_da_competencia(fech):
            if not horas:
                continue

            rub = rubricas.get(evento)
            if (
                rub is None
                or rub.tipo != 'horas'
                or not rub.codigo_fopag.isascii()
                or not rub.codigo_fopag.isdigit()
            ):
                faltantes += 1
                continue

            valores[int(rub.codigo_fopag)] += minutos(horas)

        def n(v):
            return float(v.quantize(Decimal('0.0001')))

        return {
            '200': NV if faltantes else n(valores[200]),
            '243': NV if faltantes else n(valores[243]),
            'trabalhadas': n(minutos(fech.horas_trabalhadas)),
            'eventos_sem_rubrica_mensuravel': faltantes,
        }

    # Projeção exclusivamente em memória dos campos diários consumidos
    # pelo exportador. Reproduz a aritmética da linha DiaPago do motor.
    # app/ponto/services/dia_pago.py:109,139,191-298
    # app/ponto/services/fechamento.py:1450-1486
    def projetar_dia(c, d, insumos):
        resultado = insumos['resultado']
        mapa = resultado.dia_da_jornada

        campos = {
            'horas_trabalhadas': 'minutos_trabalhados',
            'horas_noturnas': 'minutos_noturnos_legais',
            'horas_extras_50': 'minutos_extra_50',
            'horas_extras_100': 'minutos_extra_100',
            'horas_extras_100_feriado': 'minutos_extra_100_feriado',
            'horas_intra_indenizada': 'minutos_intrajornada_indenizada',
            'horas_saida_antecipada': 'minutos_saida_antecipada',
        }
        h = dict.fromkeys(campos, 0.0)
        h['horas_folga_trabalhada'] = 0.0
        h['horas_atraso'] = 0.0
        presente = False

        for p in resultado.periodos:
            if _dia_de(p, mapa) == d:
                presente = True
                for campo, atributo in campos.items():
                    h[campo] += (getattr(p, atributo) or 0) / 60

        for lista, campo in (
            ('_ft_certa', 'horas_folga_trabalhada'),
            ('_ft_sem_escala', 'horas_trabalhadas'),
        ):
            for p in insumos[lista]:
                if _dia_de(p, mapa) == d:
                    presente = True
                    h[campo] += (p.minutos_trabalhados or 0) / 60
                    h['horas_noturnas'] += (p.minutos_noturnos_legais or 0) / 60
                    h['horas_intra_indenizada'] += (
                        p.minutos_intrajornada_indenizada or 0
                    ) / 60

        for (p, _, legais), dobra, _ in dobra_da_folga_feriado(
            insumos['_ft_feriado'], mapa,
        ):
            if _dia_de(p, mapa) == d:
                presente = True
                h['horas_extras_100'] += dobra / 60
                h['horas_extras_100_feriado'] += dobra / 60
                h['horas_noturnas'] += (legais or 0) / 60
                h['horas_intra_indenizada'] += (
                    p.minutos_intrajornada_indenizada or 0
                ) / 60

        atraso = insumos['_atrasos_dia'].get(d, 0) or 0
        credito = insumos['_creditos_dia'].get(d, 0) or 0

        h['horas_atraso'] += max(atraso - min(atraso, credito), 0) / 60
        h['horas_trabalhadas'] += (
            insumos['_orfaos_por_dia'].get(d, 0) or 0
        ) / 60

        presente = presente or any(
            d in insumos[chave] for chave in (
                '_atrasos_dia', '_orfaos_por_dia',
                '_faltas_por_dia', '_abono_dia',
                '_prev_dia_m', '_real_dia_m',
                '_furos_afirmaveis',
            )
        )

        if not presente:
            return None

        return SimpleNamespace(
            colaborador=c, mes=MES, ano=ANO, **h,
        )

    # Captura os insumos da mesma passagem do motor de x_1.
    # app/ponto/services/fechamento.py:648,746,1371,1606
    def calcular(c, d, rubricas):
        captura = {}
        chaves = (
            'resultado', '_ft_certa', '_ft_feriado',
            '_ft_sem_escala', '_orfaos_por_dia',
            '_atrasos_dia', '_creditos_dia',
            '_faltas_por_dia', '_abono_dia',
            '_prev_dia_m', '_real_dia_m', '_furos_afirmaveis',
        )
        excecoes_antes = sum(excecoes_motor.values())

        def local(frame, evento, arg):
            if evento == 'exception':
                classe = arg[0]
                if not issubclass(
                    classe, (StopIteration, GeneratorExit, Prazo),
                ):
                    excecoes_motor[classe.__name__] += 1

            elif evento == 'return':
                for chave in chaves:
                    if chave in frame.f_locals:
                        captura[chave] = frame.f_locals[chave]
            return local

        def rastrear(frame, evento, arg):
            if (
                evento == 'call'
                and frame.f_code is recalcular_fechamento_mes.__code__
            ):
                frame.f_trace_lines = False
                return local
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(rastrear)
            f = recalcular_fechamento_mes(
                MES, ANO,
                colaborador_ids=[c.pk],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            ).get(c.pk)
        finally:
            sys.settrace(anterior)

        if f is None or sum(excecoes_motor.values()) != excecoes_antes:
            raise Indeterminado()

        return {
            'mensal': vetor(f, rubricas),
            'dia': ler('projecao_dia', lambda: vetor(
                projetar_dia(c, d, captura), rubricas,
            )),
            'grade_indeterminada': any(
                getattr(f, campo) is None
                for campo in (
                    'minutos_previstos',
                    'minutos_realizados',
                    'minutos_abonados',
                )
            ),
        }

    # Hipótese E,S,E,S de x_1, limitada às PKs deste dia-alvo.
    # app/ponto/turnos.py:2992
    # app/ponto/services/fechamento.py:868-870
    def calcular_ordenado(c, r, rubricas):
        alteracoes = r['alteracoes']
        li, lf = limites_das_batidas_da_apuracao(*r['janela'])
        recebidas = set()
        real_bap = turnos.batidas_apuraveis

        def bap(colab, ini=None, fim=None, *, batidas=None):
            resposta = real_bap(colab, ini, fim, batidas=batidas)
            carga_motor = (
                getattr(colab, 'pk', colab) == c.pk
                and ini == li and fim == lf
            )

            def copiar(b):
                if b.pk in alteracoes:
                    if carga_motor:
                        recebidas.add(b.pk)
                    copia = copy(b)
                    copia.tipo = alteracoes[b.pk][0]
                    return copia
                return b

            if batidas is not None:
                return [copiar(b) for b in resposta]

            class Copiadas(resposta._iterable_class):
                def __iter__(self):
                    for b in super().__iter__():
                        yield copiar(b)

            resposta._iterable_class = Copiadas
            return resposta

        with patch.object(turnos, 'batidas_apuraveis', bap):
            resposta = calcular(c, r['dia'], rubricas)

        if not set(alteracoes).issubset(recebidas):
            raise HipoteseNaoConsumida()

        return resposta

    def comparar(g, a, o):
        def obter(v, codigo):
            return v.get(codigo, NV) if isinstance(v, dict) else NV

        return {
            codigo: {
                'gravado': obter(g, codigo),
                'devido_atual': obter(a, codigo),
                'devido_ordenado': obter(o, codigo),
            }
            for codigo in RUBRICAS
        }

    # app/ponto/models.py:286,330,403
    def financeiro(c, r):
        d = r['dia']
        rubricas = _rubricas_map(c.empresa)

        gravado = ler('mensal_gravado', lambda: vetor(
            FechamentoMensal.objects.filter(
                colaborador=c, mes=MES, ano=ANO,
            ).first(),
            rubricas,
        ))

        gravado_dia = ler('dia_gravado', lambda: vetor(
            DiaPago.objects.filter(
                colaborador=c, mes=MES, ano=ANO,
                data=d, tipo=DiaPago.TIPO_DIA, versao='motor',
            ).first(),
            rubricas,
        ))

        atual = ordenado = NV

        if r['janela'] == (INI, FIM):
            atual = ler('devido_atual', lambda: calcular(
                c, d, rubricas,
            ))
            ordenado = ler('devido_ordenado', lambda: calcular_ordenado(
                c, r, rubricas,
            ))

        def parte(resposta, chave):
            return resposta[chave] if isinstance(resposta, dict) else NV

        mensal = comparar(
            gravado, parte(atual, 'mensal'), parte(ordenado, 'mensal'),
        )
        diario = comparar(
            gravado_dia, parte(atual, 'dia'), parte(ordenado, 'dia'),
        )

        return {
            'minutos_competencia': mensal,
            'minutos_dia': diario,
            'grade_indeterminada_atual': parte(
                atual, 'grade_indeterminada',
            ),
            'grade_indeterminada_ordenada': parte(
                ordenado, 'grade_indeterminada',
            ),
        }

    def executar():
        ini, fim = turnos.janela_com_pad(INI, FIM)

        ids = list(
            turnos.batidas_apuraveis(None)
            .filter(
                timestamp__gte=instante(ini),
                timestamp__lt=instante(fim + UM),
                timestamp__lte=agora,
            )
            .order_by('colaborador_id')
            .values_list('colaborador_id', flat=True)
            .distinct()
        )

        for cid in ids:
            c = ler('colaborador', lambda: Colaborador.objects
                    .select_related('empresa').get(pk=cid))
            if c == NV:
                continue

            rows = ler('identificacao', lambda: identificar(c))
            if rows == NV:
                continue

            for r in rows:
                d = r['dia']
                alvos.add((cid, d))
                cel = r['celula']

                g = ler('guardas', lambda: guardas(c, r))
                he = ler('decisao_he', lambda: estado_he(c, d))
                f = ler('financeiro', lambda: financeiro(c, r))

                if f != NV and all(
                    v != NV
                    for rubrica in f['minutos_dia'].values()
                    for v in rubrica.values()
                ):
                    comparados.add((cid, d))

                emitir(
                    'DP_comp12',
                    colaborad

[truncado em 20000 de 26205 caracteres]

## 21/12 08:16 · sessao ff4209db4abe · ESMERIL-DA-FABRICA · construtor · origem=Code

**ESMERIL-DA-FABRICA — censo_420: selo verde, meta de tempo não atingida.** [nao verificado]

Alterei exclusivamente `bin/tests/test_censo_antes_da_vaga.sh`, com reaproveitamento dos payloads, preparação dos avais e execução das sondas pelo forno existente. (`:635,727,1532,1809,2164,2265`)

| Medição | Origem | Controle | Mutantes mortos | Tempo | RC |
|---|---:|---:|---:|---:|---:|
| Base | 8 | 8 | 168 | 389,67 s | 0 |
| Curado | 8 | 8 | 168 | 601,84 s | 0 |

Fontes: `censo-validacao.log:14-20` e `bin/tests/test_censo_antes_da_vaga.sh:34,156-161`.

A carga inicial foi de 8,51 na base e 16,19 na candidata. A equivalência das condições de carga ficou **[nao verificado]**. (`censo-validacao.log:19,27`)

**RED comprovado:** substituí `brief.md` por `brief_ruim.md` na devolução do payload reutilizado. O controle falhou em `agent-aval-sem-confere-nega`, e o selo inteiro saiu rc 2. A candidata limpa foi restaurada. (`censo-red.log:5,180-182`; `censo-validacao.log:25`)

- `bash -n` verde. Shellcheck indisponível. (`censo-validacao.log:1-2,26`) [nao verificado]
- Tabela dos 168 mutantes idêntica à base. (`censo-validacao.log:6`)
- SHA-256 do arquivo entregue: `cc745c79bebd2929a47a47759a019723cab284586733b1d5b6d555f276e20f0f`. (`censo-validacao.log:4`)

O commit fica reservado ao wrapper pela proibição expressa nas REGRAS. SHA do commit **[nao verificado]**. [nao verificado]

**Encerrado conforme D4**, pois a medição integral superou 360 s. Certificação e pouso pendentes **[nao verificado]**. [nao verificado]

## 21/12 08:16 · sessao 414100bd9c97 · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

## RF2 — cura construída, certificação pendente

**Base conferida:** `4d7a522c175e33f4605d5f97ec75756ad5f20d67`. Árvore `a3f751dcf74afc91d59f9c2d7ae025db6b05f757`.

Somente os três arquivos autorizados foram alterados.

- Texto vigente da projeção, instante do ato e instância ORM preservada. (`app/chamados/services/fio.py:314–330`)
- RED pelo GET, com controle de textos divergentes, julgamento C6 e validação pelo ato. (`app/api/tests/test_rotulo_da_espera_no_app.py:206–260`)
- Convergência no GET seguinte à janela consulta–prefetch, tanto na resposta quanto na correção. (`app/api/tests/test_rotulo_da_espera_no_app.py:534–602`)
- Órfão `perguntas_julgadas` removido, preservadas as três asserções. (`app/folha/tests/test_os6_botao_do_dia_c6.py:319–326`)

## Evidências de execução

Prova complementar em memória, executando os corpos reais da redução, do wrapper e da espera. (`app/chamados/models.py:5024–5077,5150–5163`, `app/chamados/services/fio.py:252–264,314–330`)

| Execução | Casos | Falhas | RC |
|---|---:|---:|---:|
| Base | 7 | 5 | 1 |
| Cura | 7 | 0 | 0 |
| Mutante | 7 | 5 | 1 |

**Mutante M1:** restaurar `return self._leitura.resposta_colab` em `app/chamados/services/fio.py:326`. Executado em memória. Reproduziu as cinco falhas da base, incluindo `07:13` entregue quando a projeção estava vazia.

**RED pelo GET e módulos:** [nao verificado]. A tentativa antes da cura e a execução posterior dos sete módulos pararam na importação do Django.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  api.tests.test_rotulo_da_espera_no_app \
  chamados.tests.test_e4c_f2_leitura_do_ato \
  chamados.tests.test_e4c_f5_opus_models \
  folha.tests.test_os6_botao_do_dia_c6 \
  api.tests.test_chamados_v2_destino \
  api.tests.test_f2_teto_consultas_app \
  api.tests.test_hx_api_chamado_vivo \
  --settings=config.settings_test
```

Resultado: `ModuleNotFoundError: No module named 'django.core'`, rc 1. (`app/manage.py:11–16`)

Ruff: `command not found`, rc 127 [nao verificado]. Compilação em memória dos três Python e `git diff --check` passaram.

## Censo dos leitores

- GET do app, janela, C6, espera e correção. (`app/chamados/services/janela_colab.py:94–99`, `app/chamados/services/pergunta_no_app.py:86–89`, `app/api/views.py:1098,1124,1152`, `app/chamados/juizes.py:1599`)
- Web, fio administrativo e modelo conservam o caminho de carga convencional. (`app/chamados/views.py:235`, `app/chamados/services/fio.py:349–351,517,567`, `app/chamados/models.py:2725`)
- Aviso, cobrança e consulta avulsa conservam a consulta convencional. (`app/chamados/services/aviso_pendencia.py:9`, `app/chamados/services/cobranca.py:48`, `app/api/views.py:2471`)

## Entrega à sessão coordenadora

Linha para o corpo do commit, conforme `CLAUDE.md:55–65` e `app/docs/GLOSSARIO.md:11`.

```text
LEI-AKITA: origem=chamados/services/fio.py:325, testemunha=DecisaoPergunta.composta, RED=test_RED_RF2_GET_le_instante_do_ato_e_texto_da_projecao, quem-mais-le=GET app/web/C6/janela/fio/cobranca/aviso, juizes novos=0, padrao=Single Source of Truth
```

Registrar na E4D a janela consulta–prefetch aceita pelo aval 2112-0745. (`app/docs/BACKLOG.md:2433`)

Novo SHA, RED-CERTO pelo GET, inteira e opus final permanecem **[nao verificado]**, sujeitos à execução pelo Code. O commit ficou a cargo do wrapper, conforme as restrições expressas do despacho. [nao verificado]

## 21/12 08:13 · sessao 4a64ebd5a5b7 · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda | onde: app/ponto/services/fechamento.py:648

```python
import json
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from escala.servico_jornada import turno_cruza_meia_noite
from escala.utils import marcos_dna_periodo
from folha.export import _rubricas_map
from folha.models import ExportacaoDominio
from ponto import motor_calculo_v2 as motor
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.calculador.regras import particionar_ft
from ponto.janelas import janela_fechamento, periodo_apuracao
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import fechamento
from ponto.turnos import _data_do_turno

MES, ANO = 12, 2026
INI, FIM = periodo_apuracao(MES, ANO, 21)
EPS = 0.00001
MINIMO_LEGAL = 0.6  # 0,01 hora; app/docs/RELATO.md:13115

FONTE_REGRA = (
    "app/docs/CORTES.md:755; app/docs/CORTES.md:766; "
    "app/ponto/motor_calculo_v2.py:1089"
)


def emitir(tipo, dados, fonte):
    print(tipo, json.dumps(
        dict(dados, fonte=fonte),
        ensure_ascii=False, default=str, sort_keys=True,
    ))


def suspeita_d1(m, dia, p):
    # Triagem conservadora pela geometria da vespera.
    # app/ponto/turnos.py:255 e :1241.
    _, dia_juiz = m._dia_do_turno_do_par(p.entrada)
    if dia_juiz is not None and dia_juiz != dia:
        return "D+1: divergencia de dia do turno [nao verificado]"

    if p.saida is None or timezone.localdate(p.entrada) != dia:
        return None

    ontem = dia - timedelta(days=1)
    previsto = m._previsto_do_dia(ontem)
    if previsto is None:
        return "insumo da vespera indisponivel [nao verificado]"
    if previsto <= 0:
        return None

    marcos = marcos_dna_periodo(
        m._colab_do_calculo, ontem, ontem,
        celulas=m.celulas_alimentadas,
    ).get(ontem)

    if not marcos:
        leitor = getattr(m, "_marcos_do_dia_fn", None)
        marcos = leitor(ontem) if callable(leitor) else None

    if not marcos or not all(marcos[:2]):
        return "marcos da vespera indisponiveis [nao verificado]"

    if turno_cruza_meia_noite(*marcos[:2]):
        dia_geometrico = _data_do_turno(
            SimpleNamespace(timestamp=p.entrada),
            marcos[:2],
            SimpleNamespace(timestamp=p.saida),
        )
        if dia_geometrico == ontem:
            return "D+1: possivel fragmento da vespera [nao verificado]"

    return None


def apurar(colab, agora):
    intervalos = {}
    janelas = {}
    mudancas = {}
    apuracoes = []

    bloquear = motor.MotorBase._dia_sem_previsto_fora_da_janela
    janela_original = motor.MotorBase._janela_do_dia
    compor = fechamento.apurar_por_fatia

    def observar_janela(self, entrada, saida=None):
        j = janela_original(self, entrada, saida)
        janelas[id(self), entrada, saida] = (self, j)
        return j

    def observar_periodo(original):
        def calcular(self, entrada, saida, intervalos=(), **kwargs):
            pausas = tuple(intervalos or ())
            p = original(self, entrada, saida, pausas, **kwargs)
            registro_pausas[id(p)] = (p, pausas)
            return p
        return calcular

    registro_pausas = intervalos

    def observar_bloqueio(self, dia, entrada, p):
        antes = len(self._sem_previsto_fora)
        legal = float(p.minutos_noturnos_legais or 0)
        e, s = p.efetivo_entrada, p.efetivo_saida

        bloquear(self, dia, entrada, p)

        motivos = []
        if len(self._sem_previsto_fora) != antes:
            if self.eh_feriado(dia):
                return
            caso, novo = "folga", legal
        else:
            if not (p.entrada and e and s
                    and p.entrada < e and p.entrada < s):
                return

            caso, novo = "entrada", None
            registro = intervalos.get(id(p))
            janela = janelas.get((id(self), p.entrada, p.saida))
            j = janela[1] if janela and janela[0] is self else None

            if j is None:
                motivos.append("janela original indisponivel")
            else:
                if j["dia"] != dia:
                    motivos.append("D+1: dia da janela diverge da apuracao")
                if not (
                    isinstance(self, (motor.Motor12x36, motor.MotorComercial))
                    and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
                    and turno_cruza_meia_noite(j["hi"], j["hf"])
                ):
                    motivos.append("fora do alcance do aval 1915")

            if registro and registro[0] is p:
                pausas = self._intervalos_na_janela(
                    p.entrada, s, registro[1],
                )
                _, novo = self.calcular_noturnas(p.entrada, s, pausas)
            else:
                motivos.append("pausa original indisponivel")

        decisoes = getattr(self, "_he_decisoes", None)
        estado = (
            "incerto" if decisoes is None
            else decisoes.get(dia) or "pendente"
        )

        if estado not in ("nao", "pendente"):
            motivos.append("decisao HE incerta ou incompatível")

        # Analisa a vespera somente para candidatos a deficit.
        if novo is None or novo - float(p.minutos_noturnos_legais or 0) > EPS:
            risco = suspeita_d1(self, dia, p)
            if risco:
                motivos.append(risco)

        mudancas[id(p)] = {
            "periodo": p,
            "caso": caso,
            "novo": novo,
            "estado": estado,
            "fator": self.fator_hora_noturna,
            "motivos": motivos,
        }

    def observar_composicao(*args, **kwargs):
        ap = compor(*args, **kwargs)
        if (args[0].pk == colab.pk
                and kwargs.get("competencia") == (ANO, MES)
                and kwargs.get("carregar_bordas_da_geometria")):
            apuracoes.append(ap)
        return ap

    with ExitStack() as patches:
        for classe in (
            motor.Motor12x36,
            motor.MotorTurnoPartido,
            motor.MotorComercial,
        ):
            patches.enter_context(patch.object(
                classe, "calcular_periodo",
                observar_periodo(classe.calcular_periodo),
            ))

        patches.enter_context(patch.object(
            motor.MotorBase, "_janela_do_dia", observar_janela,
        ))
        patches.enter_context(patch.object(
            motor.MotorBase, "_dia_sem_previsto_fora_da_janela",
            observar_bloqueio,
        ))
        patches.enter_context(patch.object(
            fechamento, "apurar_por_fatia", observar_composicao,
        ))

        mensais = fechamento.recalcular_fechamento_mes(
            MES, ANO,
            empresa_id=colab.empresa_id,
            colaborador_ids=[colab.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            calcular_devido=True,
            propagar_falha=True,
            agora=agora,
        )

    if colab.pk not in mensais or len(apuracoes) != 1:
        return None

    return mensais[colab.pk], apuracoes[0], mudancas


def linhas(colab, leitura, rubrica):
    mensal, ap, mudancas = leitura
    r = ap.resultado

    _, feriados, _ = particionar_ft(
        colab, r, ap.contexto_por_periodo_ft, {},
        competencia=(ANO, MES),
    )
    promovido = {
        id(f.periodo): f.minutos_noturnos_legais for f in feriados
    }

    por_dia = defaultdict(list)
    atuais = defaultdict(float)
    pares = Counter()

    for p in periodos_do_resultado(r):
        dia = r.dia_da_jornada[id(p)]
        por_dia[dia].append(p)
        atuais[dia] += float(
            promovido.get(id(p), p.minutos_noturnos_legais) or 0
        )
        if p.saida is not None:
            pares[p.entrada, p.saida] += 1

    lavra = defaultdict(list)
    for dia, tipo, horas in DiaPago.objects.filter(
        colaborador=colab, mes=MES, ano=ANO, versao="motor",
    ).values_list("data", "tipo", "horas_noturnas"):
        if tipo == DiaPago.TIPO_DIA:
            lavra[dia].append(float(horas or 0) * 60)

    gravado = FechamentoMensal.objects.filter(
        colaborador=colab, mes=MES, ano=ANO,
    ).first()

    total_lavra = round(sum(sum(v) for v in lavra.values()) / 60, 2)
    concilia_mes = (
        gravado is not None
        and abs(total_lavra - float(gravado.horas_noturnas or 0)) < EPS
        and abs(total_lavra - float(mensal.horas_noturnas or 0)) < EPS
    )

    for dia, ps in sorted(por_dia.items()):
        if not INI <= dia <= FIM:
            continue

        candidatos = [
            (p, mudancas[id(p)]) for p in ps if id(p) in mudancas
        ]
        if not candidatos:
            continue

        motivos = {
            motivo
            for _, m in candidatos
            for motivo in m["motivos"]
        }
        admin = set()

        fechados = sorted(
            (p.entrada, p.saida) for p in ps if p.saida is not None
        )

        if any(p.turno_aberto or p.saida is None for p in ps):
            admin.add("par aberto: conferir batida faltante")

        if (any(pares[par] > 1 for par in fechados)
                or any(s > e2 for (_, s), (e2, _) in
                       zip(fechados, fechados[1:]))):
            admin.add(
                "par repetido ou sobreposto: conferir batidas e pareamento"
            )

        if any(id(p) in promovido for p, _ in candidatos):
            motivos.add("promocao de feriado")

        pago = lavra[dia][0] if len(lavra[dia]) == 1 else None
        if (pago is None or abs(pago - atuais[dia]) >= EPS
                or not concilia_mes):
            motivos.add("DiaPago/mensal sem conciliacao")

        codigo = getattr(rubrica, "codigo_fopag", None)
        if not codigo or getattr(rubrica, "tipo", None) != "horas":
            motivos.add("rubrica adicional_noturno ausente ou unidade invalida")

        delta = relogio = None
        if all(m["novo"] is not None for _, m in candidatos):
            parcelas = [
                (float(m["novo"]) - float(p.minutos_noturnos_legais or 0),
                 m["fator"])
                for p, m in candidatos
            ]
            delta = sum(v for v, _ in parcelas)
            relogio = sum(v / fator for v, fator in parcelas)
            if any(v < -EPS for v, _ in parcelas):
                motivos.add("variacao negativa no candidato")
        else:
            motivos.add("deficit nao quantificavel")

        if delta is not None and abs(delta) < EPS and not (motivos or admin):
            continue

        # Categorias mutuamente exclusivas por colaborador e dia.
        # app/docs/CORTES.md:755; app/docs/PROMPTS.md:3992.
        motivos.update(admin)
        confirmado = None

        if any(m.startswith("D+1:") for m in motivos):
            categoria = "EXCLUIDO"
        elif admin:
            categoria = "ADMIN BATIDA L-099"
        elif motivos:
            categoria = "EXCLUIDO"
        elif delta <= EPS:
            continue
        elif delta + EPS < MINIMO_LEGAL:
            categoria = "EXCLUIDO"
            motivos.add("abaixo de 0,01 hora")
            confirmado = delta
        else:
            categoria = "DP"
            confirmado = delta

        yield {
            "categoria": categoria,
            "colab_id": colab.pk,
            "empresa_id": colab.empresa_id,
            "data": dia,
            "rubrica": codigo,
            "casos": sorted({m["caso"] for _, m in candidatos}),
            "he": sorted({m["estado"] for _, m in candidatos}),
            "motivos": sorted(motivos),
            "minutos_legais": confirmado,
            "minutos_relogio": relogio if confirmado is not None else None,
            "estimativa_bruta_nao_confirmada": (
                delta if confirmado is None else None
            ),
        }


def resumo(registros):
    confirmados = [
        x["minutos_legais"] for x in registros
        if x["minutos_legais"] is not None
    ]
    estimativas = [
        x["estimativa_bruta_nao_confirmada"] for x in registros
        if x["estimativa_bruta_nao_confirmada"] is not None
    ]
    return {
        "linhas_colab_dia": len(registros),
        "colabs_distintos": len({x["colab_id"] for x in registros}),
        "linhas_deficit_confirmado": len(confirmados),
        "minutos_legais_confirmados": round(sum(confirmados), 6),
        "linhas_com_estimativa_nao_confirmada": len(estimativas),
        "minutos_legais_estimativa_bruta": (
            round(sum(estimativas), 6) if estimativas else None
        ),
        "linhas_sem_estimativa": (
            len(registros) - len(confirmados) - len(estimativas)
        ),
    }


def main():
    if connection.settings_dict["NAME"] != "sombra":
        raise SystemExit("Esta sonda exige o banco sombra.")

    agora = timezone.now()
    registros = []
    sem_apuracao = []
    rubricas = {}

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )

        exportacoes = list(ExportacaoDominio.objects.filter(
            mes=MES, ano=ANO,
        ).values_list("pk", "empresa_id"))

        emitir("EXP", {
            "mes": MES,
            "ano": ANO,
            "existe": bool(exportacoes),
            "quantidade": len(exportacoes),
            "id_empresa": exportacoes,
        }, "app/folha/models.py:75")

        colabs = list(fechamento.universo_da_competencia(
            MES, ANO,
        ).select_related("empresa").order_by("pk"))

        for colab in colabs:
            empresa_id = colab.empresa_id

            if janela_fechamento(MES, ANO, colab.empresa) != (INI, FIM):
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": "corte da empresa diverge de 21",
                }, "app/ponto/janelas.py:66")
                continue

            if empresa_id not in rubricas:
                rubricas[empresa_id] = _rubricas_map(
                    colab.empresa
                ).get("adicional_noturno")

                rub = rubricas[empresa_id]
                emitir("RUB", {
                    "empresa_id": empresa_id,
                    "codigo": getattr(rub, "codigo_fopag", None),
                    "tipo": getattr(rub, "tipo", None),
                }, "app/folha/export.py:1154")

            try:
                with transaction.atomic():
                    leitura = apurar(colab, agora)
                    if leitura is not None:
                        registros.extend(list(linhas(
                            colab, leitura, rubricas[empresa_id],
                        )))
            except Exception as exc:
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": type(exc).__name__,
                    "estado": "[nao verificado]",
                }, "app/ponto/services/fechamento.py:1562")
                continue

            if leitura is None:
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": "apuracao indisponivel [nao verificado]",
                }, "app/ponto/services/fechamento.py:991")

        grupos = defaultdict(list)
        excluidos = defaultdict(list)

        for x in registros:
            grupos[x["categoria"]].append(x)
            if x["categoria"] == "EXCLUIDO":
                excluidos[tuple(x["motivos"])].append(x)

        emitir("COBERTURA", {
            "inicio": INI,
            "fim": FIM,
            "universo": len(colabs),
            "apurados": len(colabs) - len(sem_apuracao),
            "sem_apuracao": len(sem_apuracao),
            "estado": "incompleto" if sem_apuracao else "medido",
        }, "app/ponto/services/fechamento.py:505")

        emitir("TOTAL", resumo(registros), FONTE_REGRA)

        for categoria in ("DP", "ADMIN BATIDA L-099", "EXCLUIDO"):
            emitir("CONTAGEM", dict(
                resumo(grupos[categoria]), categoria=categoria,
            ), "app/docs/PROMPTS.md:3992; app/docs/LEIS.md:124")

        for motivos, itens in sorted(excluidos.items()):
            emitir("CONTAGEM_EXCLUIDOS", dict(
                resumo(itens), motivos=motivos,
            ), FONTE_REGRA)

        for x in sorted(registros, key=lambda v: (
            v["categoria"], v["empresa_id"], v["colab_id"], v["data"],
        )):
            saida = dict(x)
            for campo in (
                "minutos_legais",
                "minutos_relogio",
                "estimativa_bruta_nao_confirmada",
            ):
                if saida[campo] is not None:
                    saida[campo] = round(saida[campo], 6)

            if x["categoria"] == "DP":
                saida["reconferir_he_antes_de_lancar"] = True

            emitir(x["categoria"], saida, FONTE_REGRA)


main()
```

**Diferenças para x_1**

- Competência 12/2026, universo integral do fechamento e janela de 21/11 a 20/12. `app/ponto/janelas.py:22`, `app/ponto/services/fechamento.py:505`.
- Removidos os PKs e as exclusões nominais da competência anterior. D+1 passa por triagem conservadora pela geometria da véspera. A atribuição definitiva permanece [nao verificado]. `app/ponto/turnos.py:255`.
- Aplicado o alcance do aval 1915 e mantido o mínimo de 0,01 hora legal. `app/docs/CORTES.md:766`, `app/docs/RELATO.md:13115`.
- Par aberto, repetido ou sobreposto encaminhado para conferência administrativa, inclusive possível duplicação estrutural. `app/docs/PROMPTS.md:3992`, `app/docs/RELATO.md:13116`.
- Rubrica resolvida por empresa, contagens por destino e consulta `ExportacaoDominio` da competência 12. `app/folha/export.py:1154`, `app/folha/models.py:75`.
- Roteiro elaborado somente por leitura. Quantidades, exportação existente e execução na sombra [nao verificado].

## 21/12 08:12 · sessao 1ee39cfa5cfe · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: limpo | bloqueia 0 | fila 0 | proximo: liberar cl1d | onde: app/ponto/services/fechamento.py:319

**1. Bloqueio curado.** O juiz do dia recebe `escalas_ata=None` e volta a ler os vínculos geradores das células, inclusive os do pad. O motor conserva sua alimentação explícita e seu teto. (`fechamento.py:276-290,318-324,463-464`; `turnos.py:1596-1607,1905`).

- Partido: teto de 0 h, com os dois períodos preservados. (`motor_calculo_v2.py:3172`; `test_premarcacao_sem_marcos.py:314-327`).
- Plantão: teto de 8 h preservado. (`motor_calculo_v2.py:3806`).
- 12x36: teto de 3 h e controle de 420 minutos preservados. (`motor_calculo_v2.py:826,3024`; `test_premarcacao_sem_marcos.py:233,576-581`).

Igualdade monetária integral em produção [nao verificado].

**2. RED correto e mutante morto.** O teste usa a geradora encerrada em 20/10, presente na célula do pad e ausente da lista de vínculos passada à competência. Confere os papéis e a recusa tanto do juiz do dia quanto do motor. (`test_premarcacao_sem_marcos.py:243-288`). [nao verificado]

- Controle: 357 testes verdes. (`x_4_placar.txt:1`). [nao verificado]
- RED: falha nominal no teste exigido. (`x_4_placar.txt:2`). [nao verificado]
- M_ata: falha nominal no mesmo teste. (`x_4_placar.txt:3`). [nao verificado]
- Volta integral: 21.141 testes, zero vermelhos, zero fora da catraca, Ruff verde. (`x_5_volta.txt:1`). [nao verificado]

A revisão efetivamente usada na execução do RED é identificada pelo enunciado. Sua confirmação independente [nao verificado].

**3. Escopo atendido conforme a entrega.** A cura e o novo RED correspondem ao corte literal da cl1d. (`fechamento.py:319`; `test_premarcacao_sem_marcos.py:235-288`; `x_2_construtor.md:3-5,44`). O diff isolado contra a cl1c [nao verificado], pois a cópia carece de metadados Git.

| Medida | Resultado | Evidência |
|---|---:|---|
| Dívida J | 29 | `test_contract_no_batida_date.py:173-344,409` |
| Catraca | 47 | `test_medida_turno_do_par.py:131` |
| B1 de `apurar_por_fatia` | 1 | `test_medida_turno_do_par.py:294` |

**4. Dinheiro.** Há um caminho de alteração potencial em relação à base, decorrente da cura original da cl1. Na sobreposição A/B/A, o filtro pela jornada recupera o par de 468 minutos para D. Essa apuração alimenta o fechamento mensal e a lavratura de DiaPago. (`fechamento.py:452-455,1048-1051,1462-1469,1507-1509`; `test_composicao_de_fatias_e_total.py:335-374`).

Nenhuma regressão monetária adicional identificada na cura da cl1d. Impacto monetário efetivo em produção [nao verificado].

**Veredito:** o bloqueio da cl1c está resolvido e o placar fornecido satisfaz o recorte da última volta. (`fechamento.py:319`; `x_4_placar.txt:1-3`; `x_5_volta.txt:1`).

## 21/12 08:12 · sessao 5e788c014c3d · ORDEM-VIVA-1912-1012 · leitura · origem=Code

RESUMO: diverge 3 | proximo: colher O50, despachar as listas e corrigir as tres travas omitidas | onde: app/docs/RELATO.md:1150,1726,1689; app/docs/CORTES.md:931

## Divergências de fundo — 3

1. **FOLGA-TRABALHADA-RESOLVE** espera também a DIA-DA-BATIDA-JUIZ-UNICO. A ORDEM-CADASTRO-CELULA recebeu a parte das travas da COMPETENCIA, mas a dependência da DIA continua. `app/docs/RELATO.md:1726,1202`

2. **ATA-X-TURNO-PAUSA** espera também a fatia da entrada única do juiz da DIA. O contrato do acusador registra expressamente essa dependência. `app/docs/RELATO.md:1689`

3. **EC141** tem passo próprio de leitura e construção suspensa. A comp 01 foi decidida pelo cadastro, com nova sonda em 05/01 e eventual saldo devolvido ao Ronald. Falta explicitar essa condição na raia nova. `app/docs/CORTES.md:929,931`

## Contagem e redação

- A raia anterior tem efetivamente quatro obras. A nova tem onze. `app/docs/BACKLOG.md:9`; `x_1_aval_0815.txt:2`.
- Na VAO, cabe preservar a ressalva de que o sítio `:2691` já passou para a DIA. O restante permanece na ESMERIL-V2 até o 20/20. `app/docs/BACKLOG.md:2416`
- As menções antigas à INTERVALO na EC141 e à COMPETENCIA na FOLGA precisam ser atualizadas conforme os cortes posteriores. `app/docs/BACKLOG.md:2026,1160`; `app/docs/CORTES.md:929,931`

## 1. Conferência dos fatos

| Fato | Resultado | Lastro |
|---|---|---|
| COMPETENCIA encerrada às 02:12 | Confere. Sem pouso. | `app/docs/RELATO.md:1202` |
| VAO estacionada | Confere, com a ressalva do sítio `:2691`. | `app/docs/BACKLOG.md:2416` |
| NOTURNO solta desde 20/12 19:06 | Confere. | `app/docs/CORTES.md:925` |
| e4 sobre a INTERVALO | Confere. Patch guardado sem commit, com falhas herdadas da INTERVALO. | `app/docs/RELATO.md:12643,12664` |
| P14 e O38 pousadas | Confere. Às 03:06 e 03:55, respectivamente. | `app/docs/BACKLOG.md:1143,1500` |
| ABSOLVIDA e BUG-ORFAO no emissor | Confere a origem da cura. | `app/docs/RELATO.md:1772,1926` |
| ORDEM-CADASTRO sem PROXIMO | O anexo x_3 omite esse arquivo. Inexistência em produção [nao verificado]. | |
| `!` da NOTURNO | Existe. A reconstrução está autorizada dentro do escopo dos cortes citados. | `app/docs/PROMPTS.md:2838`; `app/docs/CORTES.md:755,766` |

Quanto à O50, o erro do módulo inexistente e o relançamento das 00:44 estão registrados. O `bloqueia 0` das 00:50, a ausência do novo `r.rc` e sua causa dependem do dado do aval e do laudo original [nao verificado]. `app/docs/RELATO.md:1133,1150`

## 2. LOTE — solta

Nenhum dos 16 sítios registrados da DIA fora do motor pertence a `validacao.py` ou `materializacao.py`. Também não aparece interseção com os escopos documentados da O50, c420 e RF2b. `app/docs/RELATO.md:1172,1124`; `app/docs/CORTES.md:931,932`

O juiz que o contrato da LOTE consome já existe. `app/docs/RELATO.md:1720`; `app/ponto/turnos.py:3070`

**Nenhum grupo da DIA demonstrado como impedimento.** A exclusividade dos dois arquivos no contrato da LOTE e os diffs completos das obras em voo ficam [nao verificado].

## 3. BUG-ORFAO — entrada única

A fatia é **MOTOR-LE-O-TURNO**, incorporada como k/N da DIA-DA-BATIDA-JUIZ-UNICO. Unifica a entrada do juiz usada pelo espelho, fechamento e C9, com os casos da MOTOR como portão.

Estado: pendente, depois das classes fora do motor e antes dos 14 sítios do motor. `app/docs/CORTES.md:855-856,928`; `app/docs/RELATO.md:1192`

Os dois sítios de `disputa_emissao.py` estão registrados na dívida J. A atribuição específica ao grupo (a) consta do aval fornecido, com seu contrato integral [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:172-174`

## 4. A-TELA-PARTE-2 — continua travada

A leitura `at1`, colhida às 19:27, decidiu que o botão Resolver dia e o texto do calendário dividem juiz com a FOLGA, tornando A-TELA uma fatia posterior ao pouso dela. `app/docs/RELATO.md:3595`

O contrato da FOLGA exige precisamente a alteração da oferta desse botão. O código concentra a decisão em `resolver_dia_oferecido`, consumida pelo calendário e pelo template. `app/docs/BACKLOG.md:1160,2187`; `app/colaboradores/services/calendario.py:93-105,897-901`; `app/templates/colaboradores/partials/_calendario_grade.html:154`

Dossiê original em `logs/` [nao verificado].

## 5. Travas da raia nova

| Obra | Travada por | Lastro |
|---|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | Pré-requisito: colheita cl1d, grupos em curso e vaga para os restantes. | `app/docs/RELATO.md:1246`; `app/docs/CORTES.md:931` |
| O50-CELULA-APOS-DESLIGAMENTO | Nada para colher pelo laudo, conforme item (1). | `x_1_aval_0815.txt:3`; `app/docs/RELATO.md:1150` |
| NOTURNO-NAO-APURADO | Vaga de construtor. Lista liberada. | `app/docs/CORTES.md:925`; `x_1_aval_0815.txt:4` |
| LOTE-CONHECE-A-IRMA | Vaga. | `app/docs/RELATO.md:1172,1246` |
| ABSOLVIDA-PELA-FOLGA | Pré-requisito: grupo (a) da DIA. | `x_1_aval_0815.txt:6`; `app/docs/RELATO.md:1772` |
| BUG-ORFAO-COM-PAR | Pré-requisito: grupo (a) e entrada única da DIA. | `x_1_aval_0815.txt:6`; `app/docs/CORTES.md:856` |
| ORDEM-CADASTRO-CELULA | Vaga. | `app/docs/BACKLOG.md:2217`; `app/docs/CORTES.md:931` |
| FOLGA-TRABALHADA-RESOLVE | Pré-requisito: ORDEM-CADASTRO-CELULA e DIA. | `app/docs/RELATO.md:1202,1726` |
| A-TELA-PARTE-2 | Pré-requisito: FOLGA. | `app/docs/RELATO.md:3595` |
| ATA-X-TURNO-PAUSA | Pré-requisito: NOTURNO e entrada única da DIA. | `x_1_aval_0815.txt:8`; `app/docs/RELATO.md:1689` |
| EC141-JORNADA-42H-1012-1110 | Pré-requisito: roteiro da lista DP. Lei: construção suspensa, ressonda em 05/01. | `app/docs/RELATO.md:1246`; `app/docs/CORTES.md:929,931` |

As travas declaradas mortas conferem. A jan4 encerrou sem pouso, a INTERVALO encerrou e a COMPETENCIA transferiu K1 à ORDEM-CADASTRO. `app/docs/RELATO.md:1146,1202`; `app/docs/CORTES.md:925`

## 6. Colisão com a lei

Nenhuma colisão demonstrada, respeitados os limites seguintes.

- **PRECEDENCIA:** SELOS-LENTOS, B3, ESMERIL e PISTA-PESO conservam prioridade nas vagas elegíveis. `app/docs/CORTES.md:843`
- **PROIBIDOS:** motor somente no `!` específico. Exportada, escala e vínculo sujeitos à PARADA 2. As listas seguem liberadas. `CLAUDE.md:119,190-193`
- **PETREA:** c420 exige mão única, opus final e `APROVA-DIFF`, já registrados no despacho. `CLAUDE.md:301-303`; `app/docs/RELATO.md:1245`
- **VAGAS:** duas, conforme configuração da cópia. `bin/codex_vagas.conf:1`
- **L-117:** as correções decorrem dos contratos e cortes existentes. `app/docs/LEIS.md:140`

**Limite da conferência:** laudos originais, diffs das cópias em voo, contagens atuais de produção e arquivos de `logs/` [nao verificado]. Nenhum arquivo foi alterado.

## 21/12 08:10 · sessao 98d982ab14f3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**Cura B1 entregue na cópia autorizada**, sobre a base `5a7e7f6c67165aa3a22b6d55a1c6550c042a6632`, nos nove arquivos previstos.

### Resultado

- **Disputa:** a cobrança segue o dia do turno julgado, inclusive quando ambas as batidas ocorrem na madrugada seguinte. `app/chamados/services/disputa_emissao.py:810`
- **Grade e vigia:** as sobras seguem o mapa por identidade da batida, inclusive nas bordas da janela. `app/escala/utils.py:1970`, `app/ponto/services/vigia_pareador_celula.py:90`
- **Catracas:** dívida J de **30 para 27**. Pareadores permanecem em 9 e derivações de dia passam de 47 para 46. `app/ponto/tests/test_contract_no_batida_date.py:406`, `app/core/tests/test_medida_turno_do_par.py:133`

### RED e mutantes

Execução em memória, com os corpos reais do código e alimentação controlada.

| Execução | Falhas | Erros | RC |
|---|---:|---:|---:|
| Base | 11 | 0 | 1 |
| Cura | 0 | 0 | 0 |
| Disputa pela data civil | 2 | 0 | 1 |
| Grade pela data civil | 10 | 0 | 1 |
| Sobra alinhada pela data civil | 2 | 0 | 1 |
| Reconciliação pela data civil | 2 | 0 | 1 |
| Vigia pela data civil | 1 | 0 | 1 |
| Supressão do mapa julgado | 10 | 0 | 1 |
| Supressão da publicação em lote | 5 | 0 | 1 |
| Supressão da publicação avulsa | 5 | 0 | 1 |

Testemunhas em `app/chamados/tests/test_cross_meianoite_nucleo.py:58`, `app/escala/tests/test_razao_sobra_fonte.py:85` e `app/ponto/tests/test_vigia_pareador_celula.py:17`.

As duas catracas passaram em memória, **54 testes verdes**, com os detectores e critérios originais. `app/core/tests/test_medida_turno_do_par.py:519`, `app/ponto/tests/test_contract_no_batida_date.py:427`

### Censo de leitores

Disputa, cartório, fechamento, espelho, calendário, PDF, simulação e reconciliador da grade. `app/chamados/services/disputa_emissao.py:879`, `app/ponto/services/cartorio.py:1388`, `app/ponto/services/fechamento.py:600`, `app/ponto/services/espelho.py:512`, `app/colaboradores/services/calendario.py:447`, `app/relatorios/pdf_espelho.py:280`, `app/ponto/services/simular_dia.py:7`, `app/ponto/management/commands/reconciliar_grade.py:117`

`LEI-AKITA: origem=disputa_emissao.py:786 e escala/utils.py:1960, testemunha=dia_das_batidas e Turno.data_turno, RED=DiaDaCobrancaTest/DiaDaSobraTest/VigiaDiaJulgadoTest, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico`

### Pendências de certificação

- Ruff indisponível no ambiente. Sintaxe dos nove Python e `git diff --check` passaram.
- Módulos Django completos bloqueados pela ausência de `django.test`. [nao verificado]
- DIFF monetário das competências 10, 11 e 12 depende do banco, vedado neste despacho. [nao verificado]
- Commit reservado ao wrapper pela proibição expressa de `git commit`. SHA do commit final e homologação Code/opus [nao verificado]. [nao verificado]

**Perguntas de lei abertas: 0.**

## 21/12 08:10 · sessao 58e8d3992337 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: identificar nominalmente os 5 dias de 5 colabs da comp 12 para lançamento pelo DP | onde: x_2_medida.txt:21,28

### (a) Contagem confirmada

Na competência 12/2026, a medida registra:

- 7 dias com pares fora da ordem, envolvendo 6 colaboradores.
- **5 dias sem veredito humano, de 5 colaboradores distintos.**
- 2 dias com veredito humano.
- 5 de 5 dias-alvo medidos.

`x_1_contrato_ft6.md:21`, `x_2_medida.txt:21,28`.

A ausência de veredito humano da célula e o estado da decisão de HE são perguntas diferentes. O estado individual da HE está [nao verificado]. `app/ponto/portas/he.py:178-189`.

### (b) Lista do DP — 21/11 a 20/12/2026

| Caso | ID colab | Data | Minutos devidos | Rubrica | Unidade |
|---|---|---|---|---|---|
| 1 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 2 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 3 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 4 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 5 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |

Os cinco registros são posições na lista pendente de identificação. Os anexos fornecem contagens e totais financeiros agregados. `x_2_medida.txt:21,28,65-77`.

\* Rubrica padrão da folga trabalhada remunerada a 100%. O enquadramento individual e a configuração efetiva da rubrica por empresa estão [nao verificado]. `app/folha/migrations/0008_folga_trabalhada_rubrica_200.py:1-10`, `app/folha/export.py:1154-1161`.

**Caminho do dinheiro no código**

- Motor: `resultado.periodos_ft`, campo `minutos_trabalhados`. `app/ponto/motor_calculo_v2.py:2752-2778`.
- Partição pela escala certa, feriado e regime. `app/ponto/calculador/regras.py:370-455`.
- Fechamento: `horas_folga_trabalhada = round(soma_minutos / 60, 2)`. `app/ponto/services/fechamento.py:1243-1244`.
- Exportação: evento `folga_trabalhada_diurna`, rubrica padrão 200, formatada como 0200, em horas centesimais no TXT. `app/folha/export.py:34-45,458-460,840-849`.

**Regra aplicável, conforme registrada na cópia**

- Repouso trabalhado sem compensação: remuneração em dobro, conforme CLT art. 67, Lei 605/49 e Súmula 146, com L-086. `app/docs/FILA.md:19`, `app/docs/LEIS.md:120`.
- Folga com escala certa: adicional de 100%. Sem escala certa, no caso de folga comum, as horas entram em trabalhadas sem esse adicional. `app/ponto/calculador/regras.py:370-377`, `app/ponto/services/fechamento.py:1243-1252`.
- Noturno e intrajornada devidos seguem suas regras próprias, inclusive CLT arts. 71 e 73, CCT cl. 38-d quando aplicável, L-036 e L-084. `app/ponto/services/dia_pago.py:215-244`, `app/docs/LEIS.md:86,118`, `app/docs/PROMPTS.md:299`.

**Limite da medida financeira**

| Indicador da ordenação simulada | Delta em minutos | Fonte |
|---|---:|---|
| Horas trabalhadas, líquido | +548,4 | `x_2_medida.txt:77` |
| Empresa 2 — rubrica 200 | 0 | `x_2_medida.txt:67` |
| Empresa 2 — rubrica 243 | −49,8 | `x_2_medida.txt:68` |
| Empresa 3 — rubrica 200 | −49,2 | `x_2_medida.txt:70` |

O acréscimo de 548,4 minutos em trabalhadas é uma diferença agregada da simulação, envolvendo três colaboradores. Os minutos efetivamente lançáveis para cada um dos cinco casos estão [nao verificado]. `x_2_medida.txt:77`.

### (c) Risco de pagamento duplicado

**Existe risco.** A cura permitirá corrigir os pares mediante ato administrativo, e a autorização de HE pode liberar os minutos bloqueados pela L-097 e disparar novo cálculo da competência. `app/docs/BACKLOG.md:1160`, `app/ponto/motor_calculo_v2.py:1627-1629,1656-1675`, `app/ponto/portas/he.py:249-251`.

O DP deve conciliar o lançamento manual com a rubrica posteriormente apurada, por colaborador e dia, antes do pagamento. A L-095 exige uma única lavratura financeira, e o exportador mantém a folga separada das demais HE para evitar duplicidade. `app/docs/LEIS.md:115`, `app/folha/export.py:454-460`.

### (d) A competência 12 já foi exportada?

- **Na medida fornecida:** nenhum dos sete dias com pares fora da ordem estava entregue ou protegido. `x_2_medida.txt:21`.
- **Exportação vigente da competência inteira, no momento atual:** [nao verificado]. A confirmação depende do registro `ExportacaoDominio` vigente por empresa, mês e ano, consultado pela autoridade K6. `app/folha/export.py:668-709`.

**Pendência para o DP:** obter os cinco pares `(colaborador_id, data)`, suas batidas, minutos apurados, estado da HE e rubrica efetiva. Esses dados individuais estão [nao verificado].

## 21/12 08:10 · sessao d328bbdf54ba · - · - · origem=Ronald (tmux)

**LOTE** solta para a fila de vaga. Os 16 sítios da DIA fora do motor estão enumerados em `app/docs/RELATO.md:1172`, sem `validacao.py` ou `materializacao.py`. O50-c21 e RF2b também não apresentam esses arquivos nos respectivos escopos documentados (`RELATO.md:1122`, `1246`; `CORTES.md:931`). Diffs completos e testes compartilhados [nao verificado].

- P14 fechada após pouso às 03:06 (`app/docs/RELATO.md:1251`).
- O38 pousada em `a682f237e`, deploy às 03:55:50 (`app/docs/RELATO.md:1228`).
- ABSOLVIDA toca `disputa_emissao.py` e `fabrica_da_celula.py` (`app/docs/RELATO.md:1772`).
- BUG-ORFAO volta ao emissor (`app/docs/RELATO.md:1926`), onde os dois sítios J constam em `app/ponto/tests/test_contract_no_batida_date.py:172-174`. A atribuição desses sítios especificamente ao grupo (a) [nao verificado] sem o texto integral do aval 0205.

**Entrada única** é a fatia k/N da DIA que incorporou MOTOR-LE-O-TURNO, encerrada sem pouso. Unifica a entrada do juiz utilizada pelo espelho, fechamento e C9, com os REDs e casos da MOTOR. Aguarda as classes fora do motor, conforme `app/docs/CORTES.md:855-856`, `928` e `app/docs/RELATO.md:1192`, `1246`.

A jan4 encerrou sem pouso (`RELATO.md:1146`). APP-MSG-0 pousou e soltou ABSOLVIDA (`RELATO.md:1070`, `1496`). DESLIGADO teve sua fatia de prevenção pousada (`RELATO.md:13203`), restando o tratamento do passivo (`BACKLOG.md:2370`). Dependência desse passivo para BUG-ORFAO [nao verificado]. [nao verificado]

A lista de competências entregues segue vinculada ao `!` (`BACKLOG.md:2748`; `RELATO.md:1986`).

## 21/12 08:10 · sessao 55a3034b76a8 · - · - · origem=Ronald (tmux)

- Rubrica `adicional_noturno` vem de `FechamentoMensal.horas_noturnas`; seu código efetivo é resolvido por empresa, com fallback global. TXT usa horas centesimais. `app/folha/export.py:35-45`, `:461`, `:844-854`, `:1154-1161`.
- Minutos legais = minutos de relógio descontados os intervalos × fator 1 ou 60/52,5. O campo mensal divide por 60 e arredonda em duas casas. `app/ponto/motor_calculo_v2.py:1089-1112`, `:324-341`, `app/ponto/services/fechamento.py:1215`.
- Excluir diferença inferior a 0,6 minuto legal (0,01 h), conforme lista anterior. `app/docs/RELATO.md:13115`.
- Folga com HE recusada ou pendente e entrada antecipada somente em turno previsto que cruza meia-noite, 12x36 ou Comercial. `app/docs/CORTES.md:755`, `:766`, `app/escala/servico_jornada.py:104`.
- Par aberto/repetido segue ao admin. Duplicação causada pelo motor também exige tratamento estrutural e bloqueia lançamento. `app/docs/PROMPTS.md:3992`, `app/docs/RELATO.md:13116`.
- HE autorizada posteriormente pode recompor o noturno. Registrar estado efetivamente lido pelo motor, distinguindo consulta ausente de decisão pendente. `app/ponto/motor_calculo_v2.py:1569-1592`, `:1613-1620`, `:1880-1893`.
- Conciliação diária usa minutos legais armazenados como horas sem arredondamento diário; a mensal usa duas casas. `app/ponto/services/dia_pago.py:197-203`, `:238-240`, `app/ponto/models.py:332`, `:418`.

## 21/12 08:10 · sessao 2442e6aadd2c · - · - · origem=Ronald (tmux)

- NOTURNO solta desde 20/12 19:06 e reconstrução sobre a main procede. O e4 herdou falhas da INTERVALO, ficando o patch guardado sem commit. `app/docs/CORTES.md:925`, `app/docs/RELATO.md:802,12529,12643,12664`.
- O `!` NOTURNO-NAO-APURADO-V2-2311-1700 existe e autoriza a cura dentro do mesmo pareamento. Os cortes posteriores explicitam folga e entrada, limitando esta aos turnos Comercial e 12x36 que cruzam meia-noite. O diff completo do e4 permanece [nao verificado]. `app/docs/PROMPTS.md:2838`, `app/docs/CORTES.md:755,766`, `CLAUDE.md:119`.
- NOTURNO **travada por: vaga** para construção. Lista de leitura liberada pelo x1. `app/docs/CORTES.md:925`.
- ATA-X-TURNO-PAUSA **travada por: entrada única da DIA + NOTURNO**. O aval omite a primeira dependência, expressamente registrada em `app/docs/RELATO.md:1689`. ABONO já pousou (`app/docs/BACKLOG.md:2330`). O pouso exige também 10/10 pausas explicadas e dinheiro igual, pelo `!` próprio (`app/docs/CORTES.md:531`).
- EC141 **travada por: roteiro da lista DP** conforme x3. A leitura é imediata e a comp 01 foi decidida pelo cadastro. Construção permanece suspensa, com nova medida em 05/01 e sobra remetida ao chat. `app/docs/CORTES.md:929,931`. A menção antiga à INTERVALO no `app/docs/BACKLOG.md:2026` é redação residual. A precedência da B3 para trabalhos que tomem vaga segue escrita em `app/docs/CORTES.md:843`.
- O código confirma recorte da entrada e tratamento da saída em `app/ponto/janela_he.py:107,174`. A EC141 confirma o uso de `legais` na régua CCT (`app/core/regua_cct.py:378`) e do teto semanal no saldo de banco (`app/ponto/motor_calculo_v2.py:3745`).

## 21/12 08:09 · sessao ede47457eb5e · - · - · origem=Ronald (tmux)

- Folga comum trabalhada paga noturno com HE pendente ou recusada. A entrada antecipada entra somente em turno previsto que cruza a meia-noite, nos motores 12x36 e Comercial. `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`.
- Reutilizar `turno_cruza_meia_noite(j['hi'], j['hf'])` e a flag `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO`, conforme o tratamento da saída. `app/ponto/motor_calculo_v2.py:1944`.
- Detectar possível D+1 consultando `_data_do_turno` com os marcos previstos da véspera. Excluir quando a resposta indicar véspera, mas a apuração atribuir o período ao dia civil. `app/ponto/turnos.py:292`, `app/ponto/turnos.py:1241`. A certeza da atribuição individual permanece [nao verificado].
- Par aberto, repetido ou sobreposto impede lançamento manual e segue para conferência administrativa. `app/docs/LEIS.md:124`, `app/docs/RELATO.md:13115`.
- Resolver rubrica por empresa, com fallback global. `app/folha/export.py:1154`. Excluir diferenças inferiores a 0,6 minuto legal, conforme o critério de 0,01 hora do anexo x₂. [nao verificado]

_6081 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
