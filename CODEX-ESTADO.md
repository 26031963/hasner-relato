# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 20:37** · publicado em **12/12/2026 20:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 20:37 · sessao b712f4f84366 · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: achado 2 | proximo: medir os erros de leitura em A e B | onde: CLAUDE.md:225

## A · TIPO-NA-FONTE item 3

**Já faz?** O histórico registra `4533b5ae6` como pouso do instrumento do item 1. O código confirma a diferença de escopo. `leitores_de_chave.py` é um censo AST, declara a contagem como cota inferior e deixa a catraca de execução para o item 3. Rodei `--contar-crus CelulaDia.ata` nesta cópia. Saiu com código 2 porque `PARAMS` ainda aponta para `_orfas_da_ata`, função que já saiu. O diff Git do commit está [nao verificado]. [app/docs/RELATO-ARQUIVO.md:55724] [bin/leitores_de_chave.py:2] [bin/leitores_de_chave.py:78] [bin/leitores_de_chave.py:822]

O leitor em uso já conserva PK, instante e razão quando lavrados. Para legado, conserva a multiplicidade por hora, declara `DESCONHECIDA` e só associa pelo minuto quando resta uma ocorrência e uma batida candidata. O consumidor que recebe o mapa de atas pode buscar a grade viva quando falta foto. O item 3 ainda pede um tipo fechado com estados nomeados, a migração das leituras cruas, uma porta de escrita das sobras e os dois selos com mutantes. Hoje `sobras_da_ata` devolve uma lista, inclusive `[]` quando falta foto, e chamado e plantio ainda abrem as chaves da ata. [app/escala/services/leitor_celula.py:242] [app/escala/services/leitor_celula.py:278] [app/escala/services/leitor_celula.py:314] [app/chamados/juizes.py:580] [app/chamados/services/materializacao.py:471] [app/docs/BACKLOG.md:2105]

**Quanto afeta?**

| Recorte | O que a medida confirma |
|---|---|
| **09 e 10** | **1.528 dias** com diferença só em `supra`, sendo **889** em competência com TXT. A projeção acrescenta a razão legada `DESCONHECIDA` ao detalhe que antes trazia as horas. A lista de horas usada pelo juiz de batida ficou igual. A versão da lavra que grava razão começa na comp 11. Os 889 dias contam exposição à competência, e o efeito observado é de apresentação. [x_medida.txt:5] [x_medida.txt:18] [x_medida.txt:54] [x_medida.txt:62] [x_medida.txt:86] [x_medida.txt:93] [app/ponto/services/cartorio.py:161] [app/ponto/supra_juiz.py:565] |
| **11** | Zero diferenças nos leitores da sonda. O desalinhamento ata/DNA aparece mesmo com `A_diff=0` e é outro contador. [x_medida.txt:29] [x_medida.txt:30] [x_medida.txt:69] [x_medida.txt:70] [x_medida.txt:98] [x_medida.txt:99] [app/ponto/juiz_batida.py:282] |
| **12** | **Dois dias, um colaborador (`col992`), empresa 2**, sem TXT nessa competência. A lista de horas muda de ordem. Com zero ocorrências sem PK, a projeção conseguiu casar cada hora crua com uma ocorrência detalhada, pois uma hora excedente criaria uma ocorrência sem PK. `esmeril=0` confirma a mesma cardinalidade. O detalhamento é ordenado pelo instante na origem. A sonda acusou a lista devolvida por `juiz_batida`, a lista de marcas entregue ao plantio e a lista do diagnóstico de `supra`. [x_medida.txt:42] [x_medida.txt:43] [app/escala/services/leitor_celula.py:247] [app/escala/orfa_classe.py:82] [app/ponto/services/esmeril_espelho.py:132] |

**Retratação, pergunta, folha e TXT.** O texto de `supra` pode mudar onde o diagnóstico é apresentado. O código `BATIDA_ORFA_FORA_TOLERANCIA` pertence ao veredito `discordante`. A retratação pela lavra procura os códigos de `cobranca_indevida`, e a retenção lê o código do protesto. Em dezembro, a guarda de plantio reordena as marcas por minuto antes da atribuição. A permutação das mesmas horas preserva o resultado da guarda. O motor e a exceção de pausa da folha leem bordas, papéis, intervalo e batidas apuráveis. O fechamento que desconta a sobra do turno aberto já usa o leitor de sobras vinculadas e compara instantes em um conjunto. **As diferenças observadas não demonstram erro em retratação, pergunta, folha ou TXT.** A associação real das sobras legadas às batidas candidatas, incluindo o minuto ambíguo da comp 10, e o efeito integral nos consumidores seguem [nao verificado]. [app/escala/models.py:1622] [app/ponto/supra_juiz.py:603] [app/folha/export.py:1368] [app/ponto/propositor.py:138] [app/ponto/propositor.py:254] [app/ponto/motor_calculo_v2.py:680] [app/ponto/motor_calculo_v2.py:708] [app/folha/export.py:1276] [app/ponto/services/fechamento.py:1244] [app/ponto/juiz_dia_aberto.py:12] [x_medida.txt:17]

**Cabe na origem?** A identidade e o instante ausentes ficaram no legado medido de 09/10, preservado pelo horizonte da lavra. A ata nova já recebe os dois, mas ainda publica duas representações da sobra. `ata_do_dia` grava as horas e a contagem da grade e monta a lista detalhada em seguida. Os dois dias de dezembro mostram por que o trabalho na origem continua tendo objeto: publicar uma única ordem e uma única multiplicidade. A sonda não estabelece que esse resíduo justifica uma obra pela entrada. Falta medir o vínculo da sobra legada com a batida real, o resultado dos leitores aplicáveis e o dinheiro exportado. [app/docs/LEIS.md:147] [app/ponto/services/cartorio.py:773] [app/ponto/services/cartorio.py:807] [app/ponto/services/cartorio.py:1605] [x_medida.txt:42] [x_medida.txt:43] [CLAUDE.md:225]

**FALTA MEDIR** — ENTRADA-DE-OBRA e horizonte da lavra. [CLAUDE.md:225] [app/docs/LEIS.md:147]

## B · LASTRO-FAIXA-SEM-DEFAULT

**Já faz?** `fatos_do_periodo` já é o juiz comum, e o cartório já grava a resposta na ata. `faixa_de` ainda devolve `atestado` para qualquer código omitido do mapa. A sonda encontrou **17 de 26 tipos ativos** nessa situação. Faltam a faixa explícita dos ativos, a recusa nomeada do código fora do mapa, o contador de cobertura com caso que morde e o tratamento dos gravados legados. A execução em produção de um vigia com esse contador está [nao verificado]. [app/ponto/precedencia.py:52] [app/ponto/precedencia.py:76] [app/ponto/precedencia.py:259] [app/ponto/services/cartorio.py:2384] [x_medida.txt:3] [app/docs/BACKLOG.md:2243]

**Quanto afeta?** Foram **1.074 colaborador-dias de 305 colaboradores distintos** em que retirar um código muda o vencedor. **397 dias** estão em competências com TXT. O contrafactual pode deixar outro vencedor ou deixar o dia sem fato. A medida agrega essas respostas. Ela também conta ausência não rejeitada no juiz, enquanto o leitor de falta do TXT exige ausência aprovada. [x_medida.txt:6] [x_medida.txt:19] [x_medida.txt:31] [x_medida.txt:44] [x_medida.txt:55] [x_medida.txt:63] [x_medida.txt:71] [x_medida.txt:81] [x_medida.txt:87] [x_medida.txt:94] [x_medida.txt:100] [x_medida.txt:107] [x_medida.txt:111] [app/ponto/precedencia.py:273] [app/ponto/precedencia.py:379] [app/folha/export.py:82]

A regra comum aos códigos abaixo é **férias > afastamento > faixa atestado > feriado efetivo > folga > trabalho**. Férias e afastamento presentes já vencem o fallback. Feriado que só entra no pagamento fica fora da disputa pelo tipo do dia. O juiz mantém o código vencedor em `tipo_do_dia`, separado de `faixa`. A tela pode usar o efeito pelo código, e a revisão de chamados de feriado e folga lê a faixa diretamente. [app/ponto/precedencia.py:45] [app/ponto/precedencia.py:369] [app/ponto/precedencia.py:396] [app/ponto/status_dia.py:308] [app/chamados/services/feriado_reavaliar.py:34]

| Código | Quando há erro ou dependência |
|---|---|
| `folga` | **Erro de faixa confirmado para pelo menos um colaborador.** A ausência 5356, `col993`, empresa 2, comp 11, entrou no juízo e a substituição por `folga → folga` mudou uma resposta, em competência sem TXT. O fallback põe a folga acima de feriado efetivo. Com outra folga, pode mudar o motivo declarado. Contra trabalho previsto, a folga continua vencendo com a faixa `folga`. O concorrente exato da 5356 segue [nao verificado]. [x_medida.txt:41] [app/docs/BACKLOG.md:2104] [app/ponto/precedencia.py:60] [app/ponto/precedencia.py:379] [app/ponto/precedencia.py:511] |
| `falta` | **Erro de classificação se vence num dia que a escala declara sem jornada.** A L-089 e a própria porta explicitam esse caso, e a grade conserva a folga. Em trabalho previsto, retirar uma falta válida e voltar a `trabalho` é dependência. O número de dias da medida com falta vencedora **e** sem jornada segue [nao verificado]. O TXT tem um caminho que merece o cruzamento direto: o bloco de falta recebe as datas aprovadas pelo catálogo, inclusive sem consultar a precedência nesse trecho. [app/docs/LEIS.md:123] [app/ponto/precedencia.py:536] [app/escala/utils.py:1328] [app/folha/export.py:169] [app/folha/export.py:844] |
| `abono`, `aviso_home_office`, `licenca_luto`, `treinamento` | O catálogo da cópia os declara abonáveis. Sobre trabalho previsto, tirar a cobertura pode devolver `trabalho` corretamente. Em dia sem jornada, a L-089 veda efeito de abono. A política da faixa para o fato gravado e a ocorrência de efeito financeiro indevido nesses cruzamentos seguem [nao verificado]. A política atual de precedência prevê que uma ausência humana vença feriado e folga. [app/ponto/catalogo/ausencias.py:95] [app/ponto/precedencia.py:48] [app/docs/LEIS.md:123] |
| `declaracao` | O catálogo a declara abonável e parcial. Em trabalho previsto, a cobertura pode coexistir com o restante da jornada. O crédito parcial abate atraso do próprio dia. A combinação em que o fallback teria tomado indevidamente o dia inteiro, e seu efeito no TXT, seguem [nao verificado]. [app/ponto/catalogo/ausencias.py:96] [app/ponto/catalogo/ausencias.py:288] [app/escala/utils.py:1346] [app/ponto/services/fechamento.py:1228] |
| `saida_antecipada` | O catálogo a declara parcial e sem abono. A folha apura o desvio em horas na 8069. Usar o vencedor da precedência como supressão da jornada inteira seria outra decisão. A sonda mediu a dependência do vencedor. Supressão ou desconto indevido nos casos medidos seguem [nao verificado]. [app/ponto/catalogo/ausencias.py:91] [app/folha/export.py:400] [app/escala/utils.py:1346] |
| `tipo18`, `tipo19`, `tipo21`, `tipo22`, `tipo23`, `tipo26` | A medida viu ocorrências, mas o alias só identifica o cadastro. A faixa correta, inclusive se algum deveria ficar junto de `afastamento` ou `folga`, segue [nao verificado]. `atraso`, `tipo25` e `tipo27` aparecem entre os ativos sem mapa, sem linhas `B_tipo` na medida fornecida. [x_medida.txt:3] [x_medida.txt:25] [x_medida.txt:28] [x_medida.txt:40] [x_medida.txt:78] [app/ponto/models.py:580] |

**Contagem confirmada:** o piso é **1 colaborador com classificação divergente**, no caso 5356. O total de colaboradores com resposta errada e o total com dinheiro errado já exportado estão [nao verificado]. Para fechar os dois números, o cruzamento mínimo é por **colaborador e dia**, com código, estado da ausência, fatos concorrentes, jornada prevista, vencedor atual e vencedor pela regra explícita. Nos casos exportados, junte a retenção, a lavra de `DiaPago` e o TXT entregue. Para falta sem jornada, a data no registro `11` da rubrica 8792 permite localizar o débito no arquivo. Para rubrica mensal, compare o TXT por colaborador e rubrica, com retenção e valores recalculados sobre os insumos da entrega. O TXT arquivado preserva a saída. A sonda fornecida não traz a fotografia dos insumos daquele ato. [x_medida.txt:41] [app/ponto/precedencia.py:387] [app/folha/export.py:224] [app/folha/export.py:795] [app/folha/export.py:1302] [app/ponto/models.py:318] [app/folha/models.py:75]

**Cabe na origem?** Uma guarda em `gravar_tipo_ausencia` pode impedir novas ativações sem faixa. A porta hoje salva os campos recebidos, e o modelo cadastra efeito, parcialidade e atividade. A precedência consulta um mapa de código separado. A guarda prospectiva deixa os gravados sujeitos ao fallback, inclusive o `folga` legado. Aviso ao DP pode encaminhar a correção de um cadastro ou lançamento específico. A resposta dos gravados continua dependendo da regra de leitura. [app/ponto/services/ausencia.py:1761] [app/ponto/models.py:574] [app/ponto/models.py:608] [app/ponto/precedencia.py:76] [app/docs/BACKLOG.md:3370]

**FALTA MEDIR** — ENTRADA-DE-OBRA, L-089 e o contrato de faixa explícita. [CLAUDE.md:225] [app/docs/LEIS.md:123] [app/docs/BACKLOG.md:2243]

## O 19/20 neste hash

**Chamado × um juiz por pergunta já está verde** em `app/core/contratos_estruturais.py:269`. O aval de 07/12 levantou a dependência de A e B. As duas exceções estão vazias no código: `PENDENTES['chamado']` e `JUIZES_POR_VARREDURA`. O RELATO registra o merge e deploy de `a0311aab1`. Para `1b3a42487`, registra correção de teste da obra de cron e a inteira verde da c26. A atribuição do diff exato aos hashes fica [nao verificado], pois a cópia está sem metadados Git. [app/core/contratos_estruturais.py:265] [app/core/juizes.py:491] [app/config/crons.py:2170] [app/config/crons.py:2235] [app/docs/RELATO.md:1169] [app/docs/RELATO.md:3887] [app/docs/RELATO.md:3898]

**Falta turno/marcos × um juiz por pergunta.** Contei **49 sítios `J` em 44 linhas** do registro, expandindo os ordinais como `_registro()` faz. Para 20/20, é preciso zerar `DIVIDA_DIA_DA_BATIDA`, migrando os juízos paralelos para a autoridade do dia da batida ou retirando os sítios que deixaram de julgar. As classes `P` e `E` ficam fora dessa dívida. Com as duas exceções da célula vazias, o selo permite declarar `verde=True`, e o placar conta o vigésimo verde. [app/ponto/tests/test_contract_no_batida_date.py:151] [app/ponto/tests/test_contract_no_batida_date.py:427] [app/ponto/tests/test_contract_no_batida_date.py:572] [app/ponto/turnos.py:3036] [app/core/contratos_estruturais.py:225] [app/core/contratos_estruturais.py:1058] [app/core/tests/test_selo_contratos_estruturais.py:81] [nao verificado]

## Sonda B para `bin/sonda_leitura.sh`

Passe o `.py` ao envelope. O bloco usa uma transação `REPEATABLE READ, READ ONLY`, um núcleo no Python, zero workers paralelos na consulta e alarme de 150 s. `comb` conta concorrentes e vencedor atual para todos os códigos. `erro` calcula os dois contrafactuais fundamentados acima. `txt_8792_sem_jornada_atual` cruza as datas efetivamente exportadas com a jornada da fotografia atual. Para os demais códigos, a faixa aprovada e a prova de dinheiro histórico continuam [nao verificado]. Compilei a sintaxe em memória. Execução no banco e tempo de ponta a ponta [nao verificado]. O envelope exige um arquivo do chamador e mantém a própria trilha. [bin/sonda_leitura.sh:54] [bin/sonda_leitura.sh:84] [bin/sonda_leitura.sh:216] [bin/sonda_leitura.sh:245] [app/ponto/precedencia.py:259] [app/folha/export.py:224]

```python
import logging
import os
import signal
import sys
from collections import defaultdict
from datetime import date
from itertools import groupby
from unittest.mock import patch


def prazo(*_):
    print("completa=0 prazo=1", flush=True)
    raise SystemExit(124)


def erro(_tipo, _valor, tb):
    while tb.tb_next:
        tb = tb.tb_next
    print(f"completa=0 erro_linha={tb.tb_lineno}", flush=True)


signal.signal(signal.SIGALRM, prazo)
signal.setitimer(signal.ITIMER_REAL, 150)
sys.excepthook = erro
sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)
os.sched_setaffinity(0, {min(os.sched_getaffinity(0))})

from django.db import connection, transaction
from django.db.models import Q

from colaboradores.models import Colaborador, Empresa
from core import feriados
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, folgas_do_periodo
from folha.export import datas_no_periodo, janela_competencia, partes_da_linha
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto import precedencia as p
from ponto.catalogo.ausencias import CATALOGO, descontam_vigentes
from ponto.models import Ausencia, DiaPago, TipoAusencia

ANO, MESES, EMPRESAS = 2026, (9, 10, 11, 12), (2, 3, 4)


def chave(fato):
    return fato["tipo_do_dia"], fato["faixa"]


def concorrentes(resposta, tipo):
    fatos = resposta["fatos"]
    faixas = {p.faixa_de(t) for t in fatos["ausencias"] if t != tipo}
    if fatos["feriado"]:
        faixas.add("feriado_so_pagamento" if fatos["feriado_so_no_pagamento"] else "feriado")
    if fatos["folga_lancada"] or resposta["era_dia_previsto"] is False:
        faixas.add("folga")
    if resposta["era_dia_previsto"] is True:
        faixas.add("trabalho")
    return "+".join(sorted(faixas)) or "nenhum"


def executa():
    if connection.vendor != "postgresql" or connection.schema_name != "juliani":
        raise RuntimeError
    cont = defaultdict(set)
    erros = set()
    txt = set()
    with transaction.atomic(), connection.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cur.execute("SET LOCAL max_parallel_workers_per_gather = 0")
        cur.execute("SET LOCAL statement_timeout = '10s'")
        aliases = {t: f"tipo{pk}" for pk, t in TipoAusencia.objects.values_list("pk", "codigo")}
        aliases.update({t: t for t in (*CATALOGO, "folga")})
        descontam = descontam_vigentes()

        for emp in Empresa.objects.filter(pk__in=EMPRESAS).order_by("pk"):
            janelas = {m: janela_competencia(emp, m, ANO) for m in MESES}
            ini = min(i for i, _ in janelas.values())
            fim = max(f for _, f in janelas.values())
            feriados_carga = feriados.carregar(ini, fim)
            falta_ro = set()
            erros_emp = set()
            qs = (Ausencia.objects.filter(colaborador__empresa=emp, data__lte=fim)
                  .exclude(status="rejeitada").exclude(tipo__in=tuple(p._FAIXA_DE_TIPO))
                  .filter(Q(data__gte=ini) | Q(data_fim__gte=ini) |
                          Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))
                  .only("colaborador_id", "tipo", "status", "data", "data_fim")
                  .order_by("colaborador_id", "data", "pk"))
            for cid, grupo in groupby(qs.iterator(chunk_size=1000), key=lambda a: a.colaborador_id):
                dias = defaultdict(set)
                aprovadas = defaultdict(set)
                for a in grupo:
                    for d in datas_no_periodo(a, ini, fim):
                        dias[d].add(a.tipo)
                        if a.status == "aprovada":
                            aprovadas[d].add(a.tipo)
                if not dias:
                    continue

                celulas = celulas_do_periodo([cid], ini, fim)
                geradoras = {c.escala_geradora_id for c in celulas.values()} - {None}
                vinculos = escalas_do_periodo(cid, ini, fim, mais=geradoras)
                foto = folgas_do_periodo([v.pk for v in vinculos], ini, fim) if vinculos else {}
                fer = feriados.feriados_do_colab(cid, ini, fim, carregados=feriados_carga,
                                                vinculos=vinculos, celulas=celulas)
                lancadas = p.folgas_lancadas_do_periodo(cid, ini, fim)
                gestor = Ausencia.objects
                filtro = gestor.filter

                def julgar(retirar_falta=False):
                    def consulta(*args, **kwargs):
                        linhas = filtro(*args, **kwargs)
                        return linhas.exclude(tipo="falta") if retirar_falta else linhas
                    with patch.object(p, "folgas_lancadas_do_periodo", lambda *_: lancadas):
                        with patch.object(gestor, "filter", consulta):
                            return p.fatos_do_periodo(
                                cid, ini, fim, feriados=fer, vinculos=vinculos,
                                folgas_foto=foto, celulas_geradoras=celulas)

                base = julgar()
                falta_ganha_sem_jornada = any(
                    chave(base[d])[0] == "falta" and base[d]["era_dia_previsto"] is False
                    for d in dias)
                sem_falta = julgar(True) if falta_ganha_sem_jornada else {}
                como_folga = {}
                if any("folga" in tipos for tipos in dias.values()):
                    with patch.dict(p._FAIXA_DE_TIPO, {"folga": "folga"}):
                        como_folga = julgar()

                for m, (i, f) in janelas.items():
                    prefixo = f"empresa={emp.pk} comp={ANO}-{m:02d}"
              

[truncado em 20000 de 23810 caracteres]

## 12/12 20:33 · sessao 22d74406d724 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: verde | proximo: Code executar os REDs Django e opus verificar a entrega | onde: app/chamados/services/competencia_trancada.py:134

- `competencia_trancada.py` consulta o juiz do dia antes de preencher as duas listas de respostas. A conversa entra em `fora_conversa`, e o dia já julgado é reaproveitado na leitura do toque do admin. A consulta ampla continua trazendo a conversa para o censo. `app/chamados/services/competencia_trancada.py:121` · `app/chamados/services/competencia_trancada.py:134` · `app/chamados/services/competencia_trancada.py:157`
- `test_a27_recusa_com_dono.py` cobre conversa respondida sozinha pelo ato e pelo `--apply`, competência mista com apenas a datada na Pauta e irmã pronta de 26/11 preservada até o POST Regularizar. O último caso confere o instante declarado na entrada gravada. `app/chamados/tests/test_a27_recusa_com_dono.py:785` · `app/chamados/tests/test_a27_recusa_com_dono.py:827` · `app/chamados/tests/test_a27_recusa_com_dono.py:686` · `app/chamados/tests/test_a27_recusa_com_dono.py:751`
- `test_saida_noturna_c35_sem_banco.py` carrega o juiz real do dia. Na c37, o PK da conversa entrou indevidamente na lista tanto sozinho quanto no cenário misto. Na candidata, os 18 testes em memória passaram e os 20 mutantes provocaram falhas de asserção em memória. Os 20 patches passaram em `git apply -p1 --check` na raiz da cópia. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:116` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:251` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/mutantes_38/M01_fecho_sem_guarda_da_tranca.patch:1` · `app/mutantes_38/M20_consulta_descarta_conversa.patch:1`

Suite Django, RED/GREEN das portas com banco, SQL emitido e comportamento em produção [nao verificado]. Para M05–M08, a falha observada veio de uma prova avulsa em memória. A tabela aponta o teste Django correspondente. `app/chamados/tests/test_a27_recusa_com_dono.py:306`

| Mutante | Regra removida ou alterada | Teste que acusa | [nao verificado]
|---|---|---|
| M01 | Pula a guarda no fechamento pela tranca | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:143` |
| M02 | Chama a guarda do fechamento sem janela | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:143` |
| M03 | Mede disputas sem consultar a guarda | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:143` |
| M04 | Grava ocorrência de foto mesmo quando a disputa fica aberta | `test_RED_recibo_da_foto_exige_fecho_efetivo_com_irma_pronta` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` |
| M05 | Retira a ponta prevista do texto da pergunta sem par | `test_RED_nascimento_grava_o_dia_civil_da_ponta_e_preserva_a_identidade` · `app/chamados/tests/test_a27_recusa_com_dono.py:306` |
| M06 | Retira a geometria do texto da pergunta nominal | `test_RED_nascimento_grava_o_dia_civil_da_ponta_e_preserva_a_identidade` · `app/chamados/tests/test_a27_recusa_com_dono.py:306` |
| M07 | Soma um dia à ponta final que cai no dia do turno | `test_RED_nascimento_grava_o_dia_civil_da_ponta_e_preserva_a_identidade` · `app/chamados/tests/test_a27_recusa_com_dono.py:306` |
| M08 | Usa a lâmpada nominal como prova para a pergunta sem par | `test_RED_nascimento_grava_o_dia_civil_da_ponta_e_preserva_a_identidade` · `app/chamados/tests/test_a27_recusa_com_dono.py:306` |
| M09 | Descarta prontas de conversa na guarda | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157` |
| M10 | Descarta prontas com data nula na guarda | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157` |
| M11 | Descarta prontas de conversa e com data nula | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157` |
| M12 | Julga a conversa pronta pelo dia civil | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157` |
| M13 | Exige encerramentos para executar o `--apply` | `test_RED_apply_encaminha_resposta_ao_dp_sem_encerrar` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:194` |
| M14 | Exige encerramentos para o gancho agir | `test_RED_ato_encaminha_resposta_ao_dp_sem_encerrar` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:215` |
| M15 | Soma as respostas do DP em `acoes` | `test_RED_apply_encaminha_resposta_ao_dp_sem_encerrar` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:194` |
| M16 | Libera a conversa pronta anterior à janela | `test_RED_conversa_pronta_com_dia_civil_anterior_segue_segurando_a_disputa` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:181` |
| M17 | Insere a conversa nas duas listas antes do juiz | `test_RED_conversa_respondida_fica_fora_do_encaminhamento`, nos cenários só conversa e misto · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` |
| M18 | Libera a conversa pronta posterior à janela | `test_RED_conversa_pronta_com_dia_civil_posterior_segue_segurando_a_disputa`, em `medir` e `fechar` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:251` |
| M19 | Filtra só no escritor da Pauta e mantém as listas misturadas | `test_RED_conversa_respondida_fica_fora_do_encaminhamento` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` |
| M20 | Filtra `conversa=False` na consulta ampla e perde `fora_conversa` | `test_RED_conversa_respondida_fica_fora_do_encaminhamento` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` |

Comando para o Code, a partir de `app/`. Inclui os REDs Django e os controles da c36 e c37. `app/manage.py:1` · `app/chamados/tests/test_a27_recusa_com_dono.py:207` · `app/chamados/tests/test_a27_recusa_com_dono.py:844` · `app/chamados/tests/test_a27_recusa_com_dono.py:885`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_saida_noturna_c35_sem_banco.TrancaComIrmaProntaTest \
  chamados.tests.test_cef_c1_sem_banco.UploadTest
```

```text
Exclui respostas de conversa do encaminhamento da tranca ao DP

Classifica o dia pelo juiz existente antes de preencher as duas listas de
respostas. Conserva a conversa em fora_conversa e encaminha a resposta
datada ao DP mesmo quando a tranca tem zero encerramentos.

Cobre conversa respondida pelo ato e pelo --apply, competência mista e
a irmã pronta pedida após o corte até o POST Regularizar. Entrega M01 a
M20 reaplicáveis sobre a candidata.

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=competencia_trancada.medir, testemunha=_dia_de_turno_da_pergunta e respostas_sem_veredito, RED=pedido de ancora pelo modal + resposta + trancar_periodo e --apply, quem-mais-le=encerrar / disparar_no_ato / CLI / medir_frota, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 20:31 · sessao 36e8bb505b69 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: conferir as provas na sessão e rodar o seco | onde: x_confere.md:1

O universo sai do Git no momento da execução. O nome e a branch dão indícios de obra. O `OBRA:` do HEAD, o `PROXIMO.md` e os briefs entram no cruzamento. O vínculo e a idade exigem registro de criação ou de lançamento inaugural com caminho exato e data completa. O script aceita essas referências por `--provas`, cruza cada uma com o arquivo na sessão e deixa `FICA` quando falta prova. O anexo de `mtime` fornece indícios. A ordem de criação, os vetos atuais e o tamanho do lote continuam [nao verificado]. (x_confere.md:29–31, bin/disjuntor.py:1500–1519,3132–3153,3203–3226)

O arquivo de provas é um insumo opcional de leitura e pode cobrir qualquer subconjunto do universo. A sessão precisa nele identificar as fontes que conferiu para visibilidade do host e para filas, retomadas e insumos fora da leitura local. A fila da pista tem consulta própria de estado. Sem essas provas, o relatório ainda mostra a triagem e registra os vetos de cobertura. A CRON tem pouso registrado em `8efc5be9a`, com deploy verde e efeito pendente. A retenção da c23 como prova entra separadamente. (bin/suite.sh:499–517, app/docs/RELATO.md:3824,3970, x_confere.md:29–35)

```python
#!/usr/bin/env python3
"""
Uso na sessão:
  python3 -IB seco.py --saida /caminho/novo.tsv [--provas /caminho/provas.json]

Formato do insumo de leitura. Cada FONTE é ["arquivo relativo ao repo vivo", linha].
Os campos com datas usam ISO 8601 com fuso. "criacao" aponta o registro
inaugural com o caminho absoluto e a hora. "data" aponta a linha que dá
a data completa desse evento. Pode ser a mesma FONTE.

{
  "copias": {
    "/caminho/wt-...": {
      "criada": "2026-12-12T18:02:00-03:00",
      "criacao": FONTE,
      "data": FONTE,
      "obras": {"ID-DA-OBRA": FONTE}
    }
  },
  "obras": {
    "ID-DA-OBRA": {"estado": "viva", "fonte": FONTE},
    "OUTRA-OBRA": {"estado": "pousada", "fonte": FONTE, "sha": "OID"}
  },
  "vetos": [
    {"copia": "/caminho/wt-...", "motivo": "pouso pendente", "fonte": FONTE} [nao verificado]
  ],
  "cobertura": {
    "inicio": "2026-12-12T18:00:00-03:00",
    "fim": "2026-12-12T18:05:00-03:00",
    "host": FONTE,
    "filas_e_insumos": FONTE
  }
}

A sessão confere o sentido das fontes: criação desta geração do caminho,
todas as obras do comboio, estado vigente (incluindo reabertura), host
inteiro e estado das filas/retomadas/insumos na janela declarada.
Referências sem caminho literal, como um plano ligado só por SHA ou por
receita, entram em "vetos" depois de resolvidas pela sessão.
Fundamento: x_confere.md:6-8,29-35; app/docs/RELATO.md:5198.
"""
import sys

sys.dont_write_bytecode = True

import argparse
import csv
import datetime as dt
import fcntl
import json
import os
import re
import stat
import subprocess
from collections import Counter, defaultdict
from pathlib import Path

R = Path("/home/ronald/saas-hasner")
MAIN = "refs/heads/main"
RESCALDO = "refs/rescaldo/1212"
OID = re.compile(r"[a-f0-9]{40}|[a-f0-9]{64}")
OBRA = re.compile(r"[A-Z0-9][A-Z0-9-]+")
POUSO = re.compile(r'^(Revert ")?(?:RE-)?POUSO ([A-Z0-9-]+)(?=\W|$)') [nao verificado]
CRIACAO = re.compile(
    r"\b(?:criad[oa]|nasceu|lançamento inaugural|lancamento inaugural)\b"
    r"|git\s+worktree\s+add\b", re.I
)
PENDENTE = re.compile(
    r"\bpouso\b.{0,80}\b(?:pendente|armad[oa]|aguarda|espera|a fazer)\b"
    r"|\b(?:pendente|aguarda|espera|falta)\b.{0,80}\bpouso\b", re.I
)
ENV = {k: v for k, v in os.environ.items() if not k.startswith("GIT_")}
ENV.update(GIT_OPTIONAL_LOCKS="0", GIT_NO_REPLACE_OBJECTS="1",
           GIT_NO_LAZY_FETCH="1", LC_ALL="C")
ERROS = (OSError, ValueError, KeyError, TypeError, IndexError,
         OverflowError, subprocess.SubprocessError)


def exige(ok, motivo):
    if not ok:
        raise ValueError(motivo)


def run(*argv, rc_ok=(0,)):
    r = subprocess.run(argv, capture_output=True, env=ENV, timeout=90)
    if r.returncode not in rc_ok or r.stderr:
        raise ValueError(
            f"{argv[0]} {argv[-1]} rc={r.returncode} "
            f"{os.fsdecode(r.stderr).strip()[:250]}"
        )
    return r.returncode, r.stdout


def git(p, *argv, rc_ok=(0,)):
    return run("git", "--no-pager", "-c", "core.fsmonitor=false",
               "-c", "core.untrackedCache=false", "-C", str(p), *argv,
               rc_ok=rc_ok)


def sondar(vetos, nome, fn, *args):
    try:
        return fn(*args)
    except ERROS as e:
        vetos[nome + "_falhou"].add(f"{type(e).__name__}: {e}")
        return None


def registro():
    dados = git(R, "worktree", "list", "--porcelain", "-z")[1]
    exige(dados.endswith(b"\0\0"), "registro incompleto")
    reg = {}
    for bloco in dados[:-2].split(b"\0\0"):
        campos = {}
        for item in bloco.split(b"\0"):
            chave, _, valor = os.fsdecode(item).partition(" ")
            exige(chave and chave not in campos, "campo ambíguo no registro")
            campos[chave] = valor
        p = campos.get("worktree", "")
        exige(os.path.isabs(p) and p not in reg, "caminho inválido ou repetido")
        reg[p] = campos
    exige(str(R) in reg, "raiz viva ausente do registro")
    return reg


def dentro(p, base):
    return p == base or p.startswith(base.rstrip("/") + "/")


def cita(texto, caminho):
    return re.search(r"(?<![\w./-])" + re.escape(caminho) + r"(?![\w.-])",
                     texto) is not None


def menciona(texto, p):
    return cita(texto, p) or re.search(
        r"(?<![\w.-])" + re.escape(Path(p).name) + r"(?![\w.-])", texto
    ) is not None


def identidade(s):
    return s.st_dev, s.st_ino


def assinatura(s):
    return (*identidade(s), s.st_size, s.st_mtime_ns, s.st_ctime_ns)


def ler(p, vistos):
    exige(p.resolve(strict=True) == p, f"fonte não canônica: {p}")
    with os.fdopen(os.open(p, os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK),
                   "rb") as f:
        antes = os.fstat(f.fileno())
        exige(stat.S_ISREG(antes.st_mode), f"fonte não regular: {p}")
        texto = f.read().decode("utf-8")
        marca = assinatura(os.fstat(f.fileno()))
        exige(marca == assinatura(antes) == assinatura(p.lstat()),
              f"fonte mudou durante leitura: {p}")
    exige(vistos.setdefault(p, marca) == marca, f"fonte mudou: {p}")
    return texto


def fonte(ref, vistos, textos):
    arq, n = ref
    exige(type(n) is int and n > 0, f"linha inválida: {ref}")
    p = R / arq
    exige(p.is_relative_to(R) and ".." not in p.parts, f"fonte fora do repo: {p}")
    if p not in textos:
        textos[p] = ler(p, vistos).splitlines()
    linha = textos[p][n - 1]
    exige(linha.strip(), f"fonte vazia: {arq}:{n}")
    return f"{arq}:{n}", linha


def instante(s):
    t = dt.datetime.fromisoformat(s)
    exige(t.utcoffset() is not None, f"data sem fuso: {s}")
    return t


def andar_erro(e):
    raise e


def docs(rows, vistos, textos, geral):
    # Formatos locais de plano e brief: bin/acorda.py:33-104;
    # bin/disjuntor.py:3132-3153. Varre também lançadores fora do 1º nível.
    logs = R / "logs"
    for pasta, dirs, files in os.walk(logs, onerror=andar_erro):
        d = Path(pasta)
        exige(d.resolve(strict=True) == d, f"diretório não canônico: {d}")
        vistos[d] = assinatura(d.lstat())
        for nome in dirs:
            exige(stat.S_ISDIR((d / nome).lstat().st_mode),
                  f"diretório de logs ilegível ou alias: {d / nome}")
        for nome in files:
            tipo = ("PROXIMO.md" if nome == "PROXIMO.md" else
                    "lanca.sh" if nome == "lanca.sh" else
                    "brief" if "brief" in nome.lower() and nome.endswith(".md") else "")
            if not tipo:
                continue
            p = d / nome
            linhas = sondar(geral, "documento", ler, p, vistos)
            if linhas is None:
                continue
            textos[p] = linhas.splitlines()
            rel = p.relative_to(R)
            for n, linha in enumerate(textos[p], 1):
                if "wt-" not in linha:
                    continue
                ref = f"{rel}:{n}"
                for w, row in rows.items():
                    if not menciona(linha, w):
                        continue
                    if tipo in ("PROXIMO.md", "brief"):
                        row["fontes"][tipo].add(ref)
                    if tipo == "lanca.sh":
                        row["vetos"]["lanca.sh"].add(ref)
                    if re.match(r"^\s*(?:-\s*)?travada por\s*:", linha, re.I):
                        row["vetos"]["travada por"].add(ref)
                    if tipo == "PROXIMO.md" and PENDENTE.search(linha):
                        row["vetos"]["pouso pendente"].add(ref) [nao verificado]


def vinculo(p, row, dados, vistos, textos, catalogo, inicio):
    r = row["registro"]
    sha = r.get("HEAD", "")
    exige(OID.fullmatch(sha), f"HEAD inválido no registro: {p}")
    mensagem = os.fsdecode(git(Path(p), "show", "-s", "--format=%B", sha)[1])
    trailer = set(re.findall(r"^OBRA:[ \t]*([A-Z0-9-]+)[ \t]*$",
                             mensagem, re.M))
    if mensagem.count("\nOBRA:") + mensagem.startswith("OBRA:") > len(
        re.findall(r"^OBRA:[ \t]*[A-Z0-9-]+[ \t]*$", mensagem, re.M)
    ):
        row["vetos"]["OBRA do HEAD"].add(f"declaração sem forma reconhecida: {sha}")
    nome = Path(p).name[3:]
    branch = r.get("branch", "").removeprefix("refs/heads/")

    def indicios(slug):
        slug = slug.rsplit("/", 1)[-1].lower()
        slugs = {slug, re.sub(r"^(codex|opus)-", "", slug)}
        return {ob for ob in catalogo if any(
            s == ob.lower() or s.startswith(ob.lower() + "-") for s in slugs
        )}

    pistas = {"nome": indicios(nome), "branch": indicios(branch), "OBRA do HEAD": trailer}
    for k, ids in pistas.items():
        row["fontes"][k].add(", ".join(sorted(ids)) if ids else "sem indicação de ID")
    if dados is None:
        row["vetos"]["vínculo"].add("sem registro de vínculo desta cópia [nao verificado]")
        row["vetos"]["ordem"].add("sem registro inaugural datado [nao verificado]")
        return

    cri = sondar(row["vetos"], "fonte de criação", fonte, dados.get("criacao"), vistos, textos)
    data = sondar(row["vetos"], "fonte de data", fonte, dados.get("data"), vistos, textos)
    obras = dados.get("obras", {})
    exige(isinstance(obras, dict) and obras, "lista de obras ausente ou inválida")
    for ob, ref in obras.items():
        try:
            local, linha = fonte(ref, vistos, textos)
            exige(OBRA.fullmatch(ob) and cita(linha, p)
                  and (menciona(linha, ob) or f"logs/{ob}/" in local),
                  f"{local} não confirma {ob} e o caminho exato")
            row["obras"].add(ob)
            row["fontes"]["vínculo confirmado"].add(f"{ob} {local}")
        except ERROS as e:
            row["vetos"]["vínculo"].add(str(e))
    for k, ids in pistas.items():
        if ids - row["obras"]:
            row["vetos"]["vínculo divergente"].add(f"{k}: {sorted(ids - row['obras'])}")
    exige(cri and data, "sem origem completa para a ordem [nao verificado]")
    onde, linha = cri
    t = instante(dados["criada"])
    exige(t <= inicio and cita(linha, p) and CRIACAO.search(linha)
          and t.strftime("%H:%M:%S") in linha
          and (t.date().isoformat() in data[1] or t.strftime("%d/%m/%Y") in data[1]),
          f"evento inaugural ou data/hora sem confirmação: {onde}, {data[0]}")
    row["criada"] = t
    row["fontes"]["criação"].update((onde, data[0]))


def estados(dados, vistos, textos, main):
    # Último evento reconhecível; regra de assunto em bin/rc_sem_colher.py:183-185,431-446.
    eventos = {}
    log = git(R, "log", "--first-parent", "--format=%H%x09%s", "-E",
              '--grep=^(Revert "|RE-)?POUSO ', main)[1] [nao verificado]
    for linha in os.fsdecode(log).splitlines():
        oid, assunto = linha.split("\t", 1)
        m = POUSO.match(assunto) [nao verificado]
        if m:
            eventos.setdefault(m[2], (oid, bool(m[1])))
    resultado = {}
    for ob, item in dados.items():
        try:
            ref, linha = fonte(item["fonte"], vistos, textos)
            exige(menciona(linha, ob) or f"logs/{ob}/" in ref,
                  f"{ref} não vincula o estado a {ob}")
            estado = item["estado"]
            exige(estado in ("viva", "pousada"), f"estado ambíguo: {ref}")
            if estado == "viva":
                resultado[ob] = (estado, ref, None)
                continue
            sha = item["sha"]
            exige(re.fullmatch(r"[0-9a-f]{7,64}", sha) and cita(linha, sha)
                  and not re.search(r"\bparcial\b", linha, re.I)
                  and re.search(r"\bdeploy\b.{0,18}\b(?:ok|verde)\b", linha, re.I), [nao verificado]
                  f"sem prova de pouso integral com deploy: {ref}") [nao verificado]
            oid = os.fsdecode(git(R, "rev-parse", "--verify", sha + "^{commit}")[1]).strip() [nao verificado]
            exige(git(R, "merge-base", "--is-ancestor", oid, main, rc_ok=(0, 1))[0] == 0,
                  f"pouso fora da main: {ref}, {oid}") [nao verificado]
            if ob in eventos:
                ultimo, revert = eventos[ob]
                rc = git(R, "merge-base", "--is-ancestor", ultimo, oid, rc_ok=(0, 1))[0]
                exige(rc == 0 and (not revert or ultimo != oid),
                      f"pouso/revert posterior exige reconferência: {ultimo}, {ref}") [nao verificado]
            data = os.fsdecode(git(R, "show", "-s", "--format=%cI", oid)[1]).strip()
            resultado[ob] = (estado, f"{ref} main={oid}", instante(data))
        except ERROS as e:
            resultado[ob] = ("incerto", str(e), None)
    return resultado


def sem_mount_escape(p, s):
    exige(stat.S_ISDIR(s.st_mode) and p.resolve(strict=True) == p,
          f"worktree não canônica: {p}")


def lease(p, s):
    fd = os.open(p, os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW | os.O_CLOEXEC)
    try:
        exige(identidade(os.fstat(fd)) == identidade(s) == identidade(p.lstat()),
              f"inode da lease diverge: {p}")
        try:
            fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
        except BlockingIOError:
            return "flock exclusivo já tomado no diretório"
        exige(identidade(os.fstat(fd)) == identidade(p.lstat()),
              f"inode da lease mudou: {p}")
    finally:
        os.close(fd)


def limpa(p, row, refs):
    # x_ato.py:69-105. Toda saída usada abaixo tem rc e stderr conferidos.
    veto = row["vetos"]
    r = row["registro"]
    exige(OID.fullmatch(r.get("HEAD", "")), f"HEAD inválido: {p}")
    sha = r["HEAD"]
    topo, comum, admin, head = os.fsdecode(git(
        p, "rev-parse", "--path-format=absolute", "--show-toplevel",
        "--git-common-dir", "--absolute-git-dir", "HEAD"
    )[1]).splitlines()
    exige(topo == str(p) and Path(comum).resolve(strict=True) == R / ".git"
          and head == sha and dentro(admin, str(R / ".git" / "worktrees")),
          f"HEAD, raiz ou repositório comum diverge: {p}")
    abertos = {
        "MERGE_HEAD", "CHERRY_PICK_HEAD", "REVERT_HEAD", "rebase-merge",
        "rebase-apply", "BISECT_LOG", "index.lock", "sequencer",
    }
    for x in sorted(abertos & set(os.listdir(admin))):
        veto["Git em operação"].add(str(Path(admin) / x))

    # A configuração pode invocar filtro externo ou buscar objetos durante status.
    rc, _ = git(p, "config", "--get-regexp",
                r"^(filter\..*\.(clean|process)|remote\..*\.promisor|extensions\.partialclone)$",
                rc_ok=(0, 1))
    exige(rc == 1, f"status exige conferência de filtros/promisor: {p}")
    flags = git(p, "ls-files", "-v", "-z")[1]
    for item in flags.split(b"\0"):
        if item and (item[:1] == b"S" or item[:1].islower()):
            veto["índice mascara status"].add(os.fsdecode(item))
    indice = git(p, "ls-files", "--stage", "-z")[1]
    for item in indice.split(b"\0"):
        if item.startswith(b"160000 "):
            veto["submódulo sem sonda de limpeza"].add(os.fsdecode(item))
    dados = git(p, "status", "--porcelain=v1", "-z", "--no-renames",
                "--ignored=matching", "--untracked-files=all",
                "--ignore-submodules=all")[1]
    exige(not dados or dados.endswith(b"\0"), f"status truncado: {p}")
    for item in dados.split(b"\0"):
        if not item:
            continue
        exige(len(item) > 3 and item[2:3] == b" ", f"status malformado: {p}")
        xy, rel = item[:2], os.fsdecode(item[3:]).rstrip("/")
        if xy == b"!!" and pycache(p, rel):
            continue
        classe = {b"!!": "ignorado fora da exceção",
                  b"??": "não rastreado"}.get(xy, "cópia suja")
        veto[classe].add(f"{os.fsdecode(xy)} {rel}")
    ref = f"{RESCALDO}/{p.name}"
    volta = refs.get(ref)
    row["ref"] = f"{ref} = {volta or 'ausente'}"
    if volta and volta != sha:
        veto["ref conflitante"].add(row["ref"])

    git(p, "reflog", "exists", "HEAD")
    reflog = set(os.fsdecode(git(p, "reflog", "show", "--format=%H", "HEAD")[1]).split())
    exige(reflog and all(OID.fullmatch(h) for h in reflog), f"reflog sem leitura completa: {p}")
    for oid in sorted(reflog | {sha}):
        # refs/pista são descartáveis: bin/suite.sh:631-636.
        alcance = git(R, "for-each-ref", f"--contains={oid}", "--format=%(refname)")[1]
        if not any(not x.startswith(b"refs/pista/") for x in alcance.splitlines()):
            veto["commit fora de ref"].add(oid) [nao verificado]


def pycache(p, rel):
    q = p / rel
    if "__pycache__" not in Path(rel).parts or q.resolve(strict=True) != q:
        return False

    def pyc_regular(f):
        return f.suffix == ".pyc" and stat.S_ISREG(f.lstat().st_mode)

    if stat.S_ISDIR(q.lstat().st_mode):
        return all(pyc_regular(f) for f in q.iterdir())
    return pyc_regular(q)


def usos(rows, geral):
    # x_ato.py:29-68. Inclui threads e namespaces; erro sem atribuição veta todos.
    raizes = defaultdict(set)
    for w, row in rows.items():
        if row["inode"]:
            raizes[row["inode"]].add(w)

    def marca(valor, classe, detalhe, st=None, ancestral=False):
        valor = valor.removesuffix(" (deleted)")
        for w in rows:
            if dentro(valor, w) or (ancestral and valor and dentro(w, valor)):
                rows[w]["vetos"][classe].add(detalhe)
        if st is not None:
            for w in raizes.get(identidade(st), ()):
                rows[w]["vetos"][classe].add(detalhe)

    def monta(proc, host):
        base = proc / "root"
        for n, linha in enumerate((proc / "mountinfo").read_text().splitlines(), 1):
            esq, dir_ = linha.split(" - ", 1)
            campos, outros = esq.split(), dir_.split()
            exige(len(campos) >= 6 and len(outros) >= 3,
                  f"mountinfo incompleto: {proc}/mountinfo:{n}")

            def descapa(s):
                return re.sub(r"\\([0-7]{3})", lambda m: chr(int(m[1], 8)), s)

            raiz, ponto, origem = map(descapa, (campos[3], campos[4], outros[1]))
            ref = f"{proc}/mountinfo:{n}"
            marca(ponto, "montagem", ref, (base / ponto.lstrip("/")).stat())
            if raiz != "/":
                marca(raiz, "montagem", ref, ancestral=True)
            if origem.startswith("/") and not origem.startswith("/dev/"):
                marca(origem, "montagem", ref, ancestral=True)
            if host:
                exige(not any(x.startswith(("hidepid=", "subset="))
                              for x in (campos[5] + "," + outros[2]).split(",")),
                      f"visibilidade de /proc restrita: {ref}")

    def tarefa(proc, namespaces):
        info = (proc / "stat").read_bytes().rsplit(b")", 1)[1].split()
        if info[0] in (b"Z", b"X") or int(info[6]) & 0x00200000:
            return
        argv = (proc / "cmdline").read_bytes()
        exige(not argv or argv.endswith(b"\0"), f"argv truncado: {proc}")
        for w in rows:
            

[truncado em 20000 de 38530 caracteres]

## 12/12 20:25 · sessao fdc13d5aeb53 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei a c37 em [app/r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920/app/r.md:1), com a revisão do preparo da c36, a matriz RED, os sete mutantes e a mensagem de commit. [nao verificado]

- **D16.** O código do HPD agora tem 17 caracteres. A checagem isolada de `clean()` devolveu apenas a recusa pelo intervalo aos 361 min e aceitou 360 min. O mutante N6 troca `<= 360` por `<= 361` e deve derrubar a asserção de recusa. [Teste do HPD](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920/app/escala/tests/test_intervalo_piso_art71_cadastro.py:226) [nao verificado]
- **D17.** Os dois plantões agora usam colaboradores distintos. A projeção isolada retornou uma ocorrência de 59/60 por tipo. O mutante N7 duplica a ocorrência e deve derrubar a asserção de contagem. [Teste do quadro](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920/app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:303) [nao verificado]

O diff ficou restrito ao preparo dos dois testes, e a comparação por AST confirmou as mesmas asserções. Suíte, REDs históricos, morte dos mutantes e certificação Code/Opus [nao verificado]. [Registro da revisão](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920/app/r.md:8) [nao verificado]

## 12/12 20:24 · sessao e5873c6074b0 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: CONTINUAR e excluir conversa na origem do encaminhamento ao DP | onde: app/chamados/services/competencia_trancada.py:139

**DECIDIDO PELA LEI L-001, L-002 e LEI-AKITA 6: CONTINUAR | contestavel.** O LAÇO disparou com 1 → 2 bloqueios no mesmo arquivo. Na triagem, fica um bloqueio de código. Os 16 patches estão no recorte externo por dado da sessão, com inventário no anexo. A reaplicação dos patches está [nao verificado]. A c38 deve conservar a entrega reaplicável e provar a mordida dos mutantes. `CLAUDE.md:193` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `x_aval_emenda_2015.txt:1` · `x_verif_c36.md:1` · `x_verif_c37.md:1` · `x_lista_mutantes_c37.txt:1`

### 1. O que nasceu na c37 e onde curar

O bloqueio 1 nasceu na c37 **como escrita**. O censo já punha o mesmo PK de conversa em `decidir_pelo_dp` e `fora_conversa`. Na c36, com zero encerramentos, o gancho devolvia `nada`. Na c37, `_tem_trabalho` passou a aceitar a lista do DP sozinha, e a Pauta passou a afirmar que a conversa saiu da fila. O laudo reproduziu essa escrita em memória e identificou as portas reais que geram o caso. Ocorrência em produção [nao verificado]. `x_verif_c37.md:5` · `x_diff_c36_c37.patch:1` · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/competencia_trancada.py:192` · `app/chamados/services/competencia_trancada.py:245`

A menor cura é **antecipar em `medir` a consulta que já existe a `_dia_de_turno_da_pergunta`**, antes de preencher **as duas listas** `perguntas_com_resposta_sem_veredito` e `decidir_pelo_dp`. A conversa continua em `fora_conversa`. O juiz devolve `None` para ela, pois `abrir_conversa` grava o dia civil do pedido. `respostas_sem_veredito` continua sendo a autoridade sobre quem respondeu e ainda espera julgamento, inclusive na supervisão. A consulta SQL ampla ainda serve ao diagnóstico, e `medir_frota` recebe a classificação corrigida pela mesma porta. `app/chamados/services/competencia_trancada.py:120` · `app/chamados/services/competencia_trancada.py:125` · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/competencia_trancada.py:360` · `app/chamados/juizes.py:351` · `app/chamados/models.py:2023` · `app/chamados/models.py:3341`

O outro leitor bruto no módulo é **`reabrir`**. Ele usa `data_evento` para selecionar o carimbo `competencia_trancada` e para descrever o dia na trilha. A porta de reabertura existe, mas esse ramo consome carimbo histórico. A tranca atual tira a pergunta datada da fila por leitura. Conversa com esse carimbo no acervo fornecido [nao verificado]. **Fila.** `app/chamados/services/competencia_trancada.py:273` · `app/chamados/services/competencia_trancada.py:289` · `app/chamados/models.py:3629` · `app/chamados/models.py:4011` · `app/ponto/services/fechamento.py:1752`

### 2. Base e escolha do LAÇO

A mistura já vinha da base **segundo o laudo c37**, e o censo que está na cópia registra expressamente essa dívida. O diff fornecido confirma que a c37 abriu o caminho de escrita com zero ações. A inspeção direta da árvore `main` em `4aeabbf5d` está [nao verificado]. `x_verif_c37.md:5` · `x_diff_c36_c37.patch:1` · `app/chamados/services/fio.py:1906`

| Saída | Efeito |
|---|---|
| **CONTINUAR** | Preserva o caso exigido pela c36. Uma resposta datada sai da fila pelo C6, a irmã pronta mantém a disputa aberta e a resposta chega à Pauta mesmo com `acoes=aplicadas=0`. A c38 corrige a composição da lista na origem. `x_verif_c36.md:5` · `app/chamados/juizes.py:1637` · `app/chamados/tests/test_a27_recusa_com_dono.py:766` |
| **REDUZIR ESCOPO**, retirando a Pauta com zero encerramentos | Suprime a escrita falsa no caso reproduzido e reabre a omissão da c36 para a resposta datada. O problema reaparece tanto no ato quanto no `--apply`. `x_verif_c36.md:5` · `x_brief_c37.md:19` · `app/chamados/tests/test_a27_recusa_com_dono.py:807` |
| **REDESENHAR** | Os laudos já apontam a autoridade do dia, o dono da lista de respostas e o escritor da Pauta. A solução cabe entre essas portas, com a matriz D1–D3 do aval preservada. `app/chamados/juizes.py:351` · `app/chamados/models.py:2023` · `app/chamados/services/competencia_trancada.py:250` · `app/docs/PROMPTS.md:2161` |

### 3. Censo da mesma classe e destino

| Sítio | Destino e motivo |
|---|---|
| `medir`, classificação das respostas e leitura pela frota | **Nesta volta.** É a origem da Pauta falsa e do mesmo PK indevido nos recibos. A consulta ampla também fornece candidatas a disputa, cujo fecho já passa por C7 e pela guarda compartilhada. Fecho indevido motivado só pelo dia civil nesse segundo uso [nao verificado]. `app/chamados/services/competencia_trancada.py:122` · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/competencia_trancada.py:174` · `app/chamados/services/competencia_trancada.py:360` |
| `validacao.validar_pergunta` | **Fila.** A validação real agenda recálculo com o dia civil do pedido. A porta de plantio da âncora lê o instante declarado. O laudo identifica o leitor anterior à volta e o brief põe o item em fila. Escrita errada de valor ou em exportada [nao verificado]. `app/chamados/services/validacao.py:829` · `app/chamados/services/materializacao.py:1794` · `app/ponto/services/fechamento.py:2188` · `x_verif_c36.md:5` · `x_brief_c37.md:23` |
| `ChamadoColaborador._vivas_entre` e `_plano_pergunta_viva` | **Fila.** O gate consulta entrega e procura cobrança sobrevivente pelo dia bruto. São dois leitores já inventariados, no fecho do chamado. Regressão provocada pela c37 nesses ramos [nao verificado]. `app/chamados/models.py:391` · `app/chamados/models.py:417` · `app/chamados/services/fio.py:1906` |
| `veredito_lavrado.lavrar` | **Fila.** `expira_em` recebe o dia civil bruto, embora sua documentação diga que o relógio da conversa fica sem expiração. O acumulado toca a propagação estrita de falha na lavra. Efeito desse relógio sobre uma conversa produzida pelo ramo D2 [nao verificado]. `app/chamados/veredito_lavrado.py:131` · `app/chamados/veredito_lavrado.py:276` · `app/chamados/veredito_lavrado.py:286` · `app/chamados/services/fio.py:1909` |
| `passivo_validado` e ramos de materialização | **Fila de verificação.** O passivo lê a coluna ao admitir o dia e volta a somá-la aos dias do lote. O plantio da âncora já usa o juiz e a data declarada. A materialização também consulta o dia bruto no K6 restrito às metades de intervalo e no cálculo da via sem declaração. Uma escrita errada por conversa admitida nesses ramos [nao verificado]. `app/chamados/services/passivo_validado.py:111` · `app/chamados/services/passivo_validado.py:373` · `app/chamados/services/passivo_validado.py:620` · `app/chamados/services/materializacao.py:642` · `app/chamados/services/materializacao.py:891` · `app/chamados/services/materializacao.py:2244` |
| Vigia | **Fila** para o contador antigo `carimbos_sem_lastro_por_dono`, que atribui competência pelo dia bruto. O Vigia do D3 lê a lâmpada e a elegibilidade compartilhada, cujo teste de tranca já usa o juiz do dia. `app/chamados/services/vigia_fio.py:833` · `app/chamados/services/vigia_fio.py:871` · `app/chamados/juizes.py:1149` · `app/chamados/juizes.py:1997` |

`reabrir` entra na mesma fila de acervo descrita acima. A atribuição exata de cada leitor ao diff acumulado contra `4aeabbf5d` está [nao verificado]. A fila segue anexa ao opus e pode voltar a bloqueio com prova de regressão, violação de dado ou bug pela porta da fatia. `app/chamados/models.py:3629` · `x_aval_emenda_2015.txt:1` · `.claude/skills/cura-e-selos/SKILL.md:42`

### 4. Contrato da c38

1. **D1 — Uma classificação na origem.** Em `app/chamados/services/competencia_trancada.py`, classificar o dia pelo juiz antes de alimentar as duas listas de respostas. **RED pela porta real:** pedir a confirmação de âncora pelo modal, responder pelo núcleo real sem validar e trancar por `trancar_periodo`. Em cenário só com a conversa respondida e zero encerramentos, exigir PK em `fora_conversa`, ausência nas duas listas, conversa viva na supervisão, retorno `nada` e zero Pautas. Repetir pelo comando `--apply` sobre a tranca já existente, com `aplicadas=0`. Em cenário misto da mesma competência, exigir que só o PK da datada entre nas listas e no texto da Pauta. Testes Django em `test_a27_recusa_com_dono.py`. `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/fio.py:779` · `app/chamados/services/disputa_emissao.py:1502` · `app/ponto/services/fechamento.py:1705` · `app/chamados/management/commands/encerrar_por_competencia_trancada.py:20` · `app/chamados/tests/test_a27_recusa_com_dono.py:663`
2. **D2 — Preservar o aceite da c36.** A datada sem veredito que perdeu a fila pelo C6 produz uma Pauta viva com seu PK pelo ato e pelo `--apply`, mesmo com a disputa aberta e `acoes=aplicadas=0`. A segunda passada conserva o PK da Pauta. Reexecutar os REDs existentes e os controles de dry, competência sem tranca, ausência de trabalho e encerramento efetivo. `acoes` segue contando encerramentos para o recibo e o limite do processo. `app/chamados/services/competencia_trancada.py:188` · `app/chamados/services/competencia_trancada.py:256` · `app/chamados/services/competencia_trancada.py:319` · `app/chamados/tests/test_a27_recusa_com_dono.py:766` · `app/chamados/tests/test_a27_recusa_com_dono.py:807`
3. **D3 — Fechar a lacuna da irmã pronta posterior.** Com corte 26, usar colisão datada de 28/10 e conversa aberta civilmente em **26/11**, depois do fim da janela de novembro. Usar relógio fixo, pedido de âncora pelo modal, resposta e validação reais. Pelo serviço de medição e pela porta `DisputaSupervisao.fechar` da tranca, exigir disputa ausente das ações, `False` com `RECUSA_IRMA_PRONTA` e disputa aberta. Pelo POST **Regularizar**, provar que a irmã continua alcançável e que a entrada usa o instante declarado. A guarda de `materializacao.py` já conserva esse caso. O RED é contra o mutante posterior. Manter a irmã anterior e os controles de datada dentro, conversa dentro e data nula. No teste sem banco, carregar o juiz real do dia, pois o dublê atual devolve a coluna bruta. `app/ponto/janelas.py:66` · `app/chamados/services/materializacao.py:2421` · `app/chamados/models.py:2277` · `app/chamados/tests/test_a27_recusa_com_dono.py:663` · `app/chamados/tests/test_a27_recusa_com_dono.py:728` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:105` · `x_verif_c37.md:5`
4. **D4 — Entregar mutantes reaplicáveis sobre a c38.** Reaplicar M01–M16 e registrar o teste que mata cada um. **M17:** recolocar a conversa nas listas antes do juiz, morto pelo RED de conversa só e pelo misto. **M18:** dispensar só a pronta de dia civil posterior, morto pela prova `medir` e `fechar` de 26/11. **M19:** corrigir só o escritor da Pauta e deixar o censo misturado, morto pelas asserções das duas listas. **M20:** filtrar `conversa=False` na consulta inteira, morto pela exigência do PK em `fora_conversa`. Registrar RED na porta, GREEN da candidata e falha de cada mutante reaplicado, com inteira e rito de pouso preservados. `x_lista_mutantes_c37.txt:1` · `x_brief_c37.md:35` · `app/chamados/services/competencia_trancada.py:122` · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/materializacao.py:2421` · `.claude/skills/cura-e-selos/SKILL.md:38` · `x_aval_emenda_2015.txt:1`

### 5. MENOS-E-MAIS

A Pauta `[TRANCA]` já é o encaminhamento do DP previsto para a resposta datada que perde a fila. A c37 tornou esse escritor alcançável com zero encerramentos. A c38 corrige uma classificação de domínio com o juiz existente. O excesso seria acrescentar tratamento especial para a data declarada dentro da Pauta, uma segunda fila ou um mecanismo no fechamento. O caso de 26/11 entra como prova da classe. **Zero juízes novos. Nenhuma pergunta de lei.** `x_aval_menos_e_mais.txt:1` · `app/chamados/services/competencia_trancada.py:245` · `app/chamados/juizes.py:351` · `app/chamados/services/materializacao.py:2421` · `CLAUDE.md:175`

`LEI-AKITA: origem=competencia_trancada.medir, testemunha=_dia_de_turno_da_pergunta e respostas_sem_veredito, RED=pedido de ancora + resposta + trancar_periodo e comando --apply, quem-mais-le=encerrar, disparar_no_ato, CLI e medir_frota, juizes novos=0, padrao=Single Source of Truth` `CLAUDE.md:59` · `app/docs/GLOSSARIO.md:11` · `app/chamados/services/competencia_trancada.py:139`

Execução própria dos REDs Django, reaplicação dos patches, dados gravados em produção, zero do Vigia e desfecho dos casos do aval [nao verificado].

## 12/12 20:24 · sessao 6b7b2914f560 · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: achado 2 | proximo: medir TIPO-NA-FONTE item 3 e LASTRO-FAIXA-SEM-DEFAULT | onde: CLAUDE.md:225

### Critério antes da contagem

- **A — TIPO-NA-FONTE item 3.** Fecha se a leitura já dá a resposta correta nos caminhos aplicáveis e o diff por leitor fica em zero. Vira aviso ou lista ao DP se a origem comporta uma saída simples, ou se o erro residual afeta **menos de 10 colaboradores distintos e zero dinheiro errado já exportado**. Vira obra se há erro de leitura confirmado em **10 ou mais colaboradores**, ou dinheiro errado já exportado, e a correção exige o contrato na origem. A cópia já lê identidade e instante quando lavrados e ainda devolve `[]` para ata sem foto. [CLAUDE.md:225] [app/docs/BACKLOG.md:2105] [app/escala/services/leitor_celula.py:242]
- **B — LASTRO-FAIXA-SEM-DEFAULT.** Fecha se o cadastro ativo está coberto e a leitura dos gravados já dá a resposta correta. Vira cadastro ou aviso se a faixa explícita na origem resolve o caso, ou se o erro residual fica abaixo do mesmo corte. Vira obra se há erro confirmado no julgamento em **10 ou mais colaboradores**, ou dinheiro errado já exportado, e cadastro ou aviso são insuficientes. A cópia ainda usa a faixa `atestado` para códigos fora do mapa. A exposição de um dia a uma competência exportada exige conferência do dinheiro antes de aplicar o corte. [CLAUDE.md:225] [app/ponto/precedencia.py:52] [app/ponto/precedencia.py:76] [app/ponto/services/ausencia.py:1761] [app/docs/BACKLOG.md:2243]

### Sonda

A usa a janela da folha de cada empresa e considera vivida a célula cuja data é anterior ao dia local da execução. Compara o trecho de cada leitor na ata gravada com o mesmo trecho alimentado pelo leitor único. B usa a janela inteira, conta registros gravados antes da seleção do juiz e mede `muda` retirando da consulta, em memória no processo, o código em análise. Para a `Ausencia` 5356, mede também o cenário explícito `folga → folga`. `ja_exportada` considera o histórico de TXT, e `vigente` vem do juiz de entrega. [app/folha/export.py:47] [app/escala/models.py:1845] [app/escala/services/leitor_celula.py:247] [app/ponto/precedencia.py:259] [app/docs/BACKLOG.md:2104] [app/folha/models.py:75] [app/folha/export.py:661]

Códigos conhecidos na cópia saem pelo código técnico. Códigos cadastrados livremente saem como `tipo<pk>`, e legados sem cadastro como `aus<pk>` de um registro testemunha. A tela permite derivar o código do nome do tipo. O Python fica no bloco abaixo. O envelope da cópia prepara a credencial e os grants, cria um temporário e escreve a trilha. Resultados e tempo ponta a ponta em produção **[nao verificado]**. [app/ponto/views_tipos_ausencia.py:89] [bin/sonda_leitura.sh:115] [bin/sonda_leitura.sh:153] [bin/sonda_leitura.sh:216] [bin/sonda_leitura.sh:250]

```python
import os
import signal
import sys


def expirar(*_):
    print("completa=0 prazo=1", file=sys.stderr, flush=True)
    raise SystemExit(124)


def erro(_tipo, _valor, tb):
    while tb.tb_next:
        tb = tb.tb_next
    print(f"completa=0 erro_linha={tb.tb_lineno}", file=sys.stderr, flush=True)


sys.dont_write_bytecode = True
sys.excepthook = erro
signal.signal(signal.SIGALRM, expirar)
signal.setitimer(signal.ITIMER_REAL, 165)
os.sched_setaffinity(0, {min(os.sched_getaffinity(0))})

import ast
import inspect
import logging
from collections import Counter, defaultdict
from datetime import timedelta
from functools import lru_cache
from itertools import groupby
from textwrap import dedent
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import juizes
from chamados.services import materializacao
from colaboradores.models import Empresa
from core import feriados
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, folgas_do_periodo
from escala.models import CelulaDia
from escala.services.leitor_celula import hora_da_sobra, sobras_da_ata, tem_foto_de_sobras
from folha.export import competencia_entregue, datas_no_periodo, janela_competencia
from folha.models import ExportacaoDominio, anotar_vigencia, so_vigentes
from ponto import precedencia as p, supra_juiz
from ponto.catalogo import ausencias as catalogo
from ponto.juiz_batida import periodos_do_dia
from ponto.management.commands import tripwire_celulas as tripwire
from ponto.marcos import estado_da_lampada
from ponto.models import Ausencia, TipoAusencia
from ponto.services import cartorio, cluster_espurio, esmeril_espelho, vigia_pareador_celula

EMPS = (2, 3, 4)
MESES = (9, 10, 11, 12)
ANO = 2026
CHUNK = 1000
UM_DIA = timedelta(days=1)


@lru_cache(maxsize=None)
def arvore(fn):
    linhas, primeira = inspect.getsourcelines(fn)
    return ast.increment_lineno(ast.parse(dedent("".join(linhas))), primeira - 1)


def no(fn, linha, classe):
    unicos = [n for n in ast.walk(arvore(fn))
              if type(n) is classe and n.lineno == linha
              and (classe is not ast.BoolOp or isinstance(n.op, ast.Or))]
    if len(unicos) != 1:
        raise RuntimeError(f"trecho divergente na linha {linha}")
    return unicos[0]


def trecho(fn, *sinais, expressao=False):
    nos = [no(fn, linha, classe) for linha, classe in sinais]
    if expressao:
        n, = nos
        raiz = ast.Expression(n.test if isinstance(n, ast.If) else n)
    else:
        raiz = ast.Module(body=nos, type_ignores=[])
    return compile(raiz, fn.__code__.co_filename, "eval" if expressao else "exec")


def executar(codigo, **escopo):
    exec(codigo, escopo)
    return escopo


# Extrai apenas as expressões de leitura dos chamadores que têm outras ações.
C1227 = trecho(cartorio.julgar_colab, (1227, ast.BoolOp), expressao=True)
C1665 = trecho(cartorio._julgar_colab_corpo, (1665, ast.BoolOp), expressao=True)
FURADA = trecho(juizes._celula_furada, (580, ast.If), expressao=True)
LAMP = trecho(materializacao._plantio_preenche_furo_na_data, (464, ast.Assign))
MARCAS = trecho(materializacao._plantio_preenche_furo_na_data,
                (468, ast.Assign), (471, ast.Assign))
ESMERIL = trecho(esmeril_espelho.assinaturas_do_colab,
                 (132, ast.Assign), (133, ast.AugAssign), (134, ast.For))
VIGIA = trecho(vigia_pareador_celula.censo, (76, ast.Assign))
SUPRA = trecho(supra_juiz.classificar_dia, (565, ast.Assign))
DETALHE = trecho(supra_juiz.classificar_dia, (571, ast.Assign), (572, ast.If))
SITES = ("cartorio1227", "cartorio1665", "cartorio913", "juiz_batida",
         "chamado", "plantio", "cluster", "esmeril", "vigia", "tripwire", "supra")
ESTADOS = ("vividas", "ata_ausente", "ata_objeto_vazio", "sem_chave_orfas",
           "sem_foto", "lavrada_vazia", "sem_pk_dias", "sem_instante_dias",
           "sem_pk_ou_instante_dias", "sem_pk_ocorrencias", "sem_instante_ocorrencias",
           "minutos_ambiguos_na_ata", "foto_parcial", "ata_dna_desalinhados")


def respostas(cel, ata, resposta_periodos, raio):
    a = ata or {}
    x = SimpleNamespace(ata=ata, trabalha=cel.trabalha)
    dna = cel.dna or {}
    marcos = [h for _, _, h in CelulaDia.marcos_presentes(dna.get("marcos"))]
    lamp = executar(LAMP, ata=a)["lamp"]
    plantio = None
    if lamp and not juizes.dia_sem_trabalho(x):
        plantio = executar(MARCAS, ata=a, lamp=lamp,
                           estado_da_lampada=estado_da_lampada)["marcas"]
    es = executar(ESMERIL, x=x, n_orfas=0, a5=Counter(), _hm=esmeril_espelho._hm)
    horas_supra = executar(SUPRA, dia=a)["_orfas"]
    detalhe = executar(DETALHE, _orfas=horas_supra, fonte=a)["detalhe"] if horas_supra else None
    borda = None
    if cel.trabalha is True and a and len(marcos) >= 2:
        borda = tripwire.sobra_na_borda(a.get("lampadas"), a.get("orfas"), marcos, raio=raio)
    return (
        bool(eval(C1227, {"ata": a})),
        bool(eval(C1665, {"dia": {}, "ata_anterior": a})),
        cartorio.insumos_da_ata(ata, dna),
        resposta_periodos,
        bool(eval(FURADA, {"ata": a})),
        plantio,
        cluster_espurio._leitura_da_celula(x),
        (es["n_orfas"], es["a5"]),
        executar(VIGIA, a=a)["orfas"],
        borda,
        (horas_supra, detalhe),
    )


def medir_a(emp, ini, fim, hoje, raio):
    n = Counter()
    por_leitor = Counter()
    colabs = set()
    dias = 0
    qs = (CelulaDia.objects.filter(colaborador__empresa_id=emp, data__range=(ini, fim),
                                   data__lt=hoje).select_related("escala_geradora").order_by())
    for cel in qs.iterator(chunk_size=CHUNK):
        ata = cel.ata
        if ata is not None and not isinstance(ata, dict):
            raise RuntimeError("ata fora do contrato JSON")
        a = ata or {}
        foto = tem_foto_de_sobras(ata)
        sobras = sobras_da_ata(ata)
        sem_pk = sum(s.get("batida_id") is None for s in sobras)
        sem_instante = sum(not s.get("instante") for s in sobras)
        periodos = periodos_do_dia(cel, None, com_intervalo=False)
        n.update(dict(
            vividas=1, ata_ausente=ata is None, ata_objeto_vazio=ata == {},
            sem_chave_orfas=ata is not None and "orfas" not in a,
            sem_foto=ata is not None and not foto, lavrada_vazia=foto and not sobras,
            sem_pk_dias=bool(sem_pk), sem_instante_dias=bool(sem_instante),
            sem_pk_ou_instante_dias=bool(sem_pk or sem_instante),
            sem_pk_ocorrencias=sem_pk, sem_instante_ocorrencias=sem_instante,
            minutos_ambiguos_na_ata=cartorio.medir_razoes_sobras((cel,))["minutos_ambiguos"] if sobras else 0,
            foto_parcial=foto and (not all(k in a for k in ("orfas", "n_orfas"))
                                   or bool(sobras and not a.get("razoes_orfas"))),
            ata_dna_desalinhados=bool(a.get("lampadas")) and periodos["desalinhado"],
        ))
        if not foto:
            continue
        horas = [hora_da_sobra(s) for s in sobras]
        proj = dict(a, orfas=horas, n_orfas=len(sobras), razoes_orfas=sobras)
        if proj == a:
            continue
        antes = respostas(cel, ata, periodos["orfas"], raio)
        depois = respostas(cel, proj, horas, raio)
        mudaram = [site for site, x, y in zip(SITES, antes, depois) if x != y]
        if mudaram:
            colabs.add(cel.colaborador_id)
            dias += 1
            por_leitor.update(mudaram)
    return n, por_leitor, colabs, dias


def chave_vencedora(r):
    return r["tipo_do_dia"], r["faixa"]


def medir_b(emp, janelas, exportadas, aliases):
    ini = min(i for i, _ in janelas.values())
    fim = max(f for _, f in janelas.values())
    mes_do_dia = {}
    for mes, (i, f) in janelas.items():
        for n in range((f - i).days + 1):
            d = i + n * UM_DIA
            if d in mes_do_dia:
                raise RuntimeError("competencias sobrepostas")
            mes_do_dia[d] = mes
    abertos = tuple(Ausencia.TIPOS_EM_ABERTO)
    qs = (Ausencia.objects.filter(colaborador__empresa_id=emp, data__lte=fim)
          .filter(Q(data__gte=ini) | Q(data_fim__gte=ini)
                  | Q(data_fim__isnull=True, tipo__in=abertos))
          .filter(~Q(tipo__in=tuple(p._FAIXA_DE_TIPO)) | Q(pk=5356))
          .order_by("colaborador_id", "pk")
          .values_list("colaborador_id", "pk", "tipo", "data", "data_fim"))
    nums = defaultdict(Counter)
    casos = defaultdict(Counter)
    impacto = defaultdict(set)
    carregados = feriados.carregar(ini, fim)

    for cid, linhas in groupby(qs.iterator(chunk_size=CHUNK), key=lambda r: r[0]):
        dias_tipo = defaultdict(set)
        caso = []
        for _, pk, tipo, data, data_fim in linhas:
            registro = SimpleNamespace(tipo=tipo, data=data, data_fim=data_fim)
            ds = [d for d in datas_no_periodo(registro, ini, fim) if d in mes_do_dia]
            if pk == 5356:
                for mes in {mes_do_dia[d] for d in ds}:
                    casos[mes]["gravada"] += 1
                    casos[mes]["colaborador"] = cid
                if tipo == "folga":
                    caso = ds
            if tipo in p._FAIXA_DE_TIPO or not ds:
                continue
            aliases.setdefault(tipo, f"aus{pk}")
            dias_tipo[tipo].update(ds)
            for mes in {mes_do_dia[d] for d in ds}:
                nums[mes, tipo]["gravadas"] += 1
        if not (dias_tipo or caso):
            continue

        celulas = celulas_do_periodo([cid], ini, fim)
        vinculos = escalas_do_periodo(cid, ini, fim,
                                      mais=[c.escala_geradora_id for c in celulas.values()])
        foto = folgas_do_periodo([v.pk for v in vinculos], ini, fim) if vinculos else {}
        fer = feriados.feriados_do_colab(cid, ini, fim, carregados=carregados,
                                       vinculos=vinculos, celulas=celulas)
        lancadas = p.folgas_lancadas_do_periodo(cid, ini, fim)
        gestor = Ausencia.objects
        filtro = gestor.filter

        def julgar(**retirada):
            def consulta(*args, **kwargs):
                linhas = filtro(*args, **kwargs)
                return linhas.exclude(**retirada) if retirada else linhas

            with patch.object(p, "folgas_lancadas_do_periodo", lambda *_: lancadas):
                with patch.object(gestor, "filter", consulta):
                    return p.fatos_do_periodo(cid, ini, fim, feriados=fer, vinculos=vinculos,
                                             folgas_foto=foto, celulas_geradoras=celulas)

        base = julgar()
        for tipo, dias in dias_tipo.items():
            faixa = p.faixa_de(tipo)
            presentes = [d for d in dias if tipo in base[d]["fatos"]["ausencias"]]
            ganha = {d for d in presentes if chave_vencedora(base[d]) == (tipo, faixa)}
            sem_tipo = julgar(tipo=tipo) if ganha else {}
            for d in presentes:
                mes = mes_do_dia[d]
                exportada = exportadas[mes]
                muda = d in ganha and chave_vencedora(sem_tipo[d]) != chave_vencedora(base[d])
                disputa = (d not in ganha or len(base[d]["fatos"]["ausencias"]) > 1
                           or sem_tipo[d]["tipo_do_dia"] is not None)
                nums[mes, tipo].update(dict(dias=1, disputa=disputa, muda=muda,
                                           muda_em_disputa=muda and disputa,
                                           disputa_exportada=disputa and exportada,
                                           muda_exportada=muda and exportada))
                if muda:
                    impacto[mes].add((cid, d))
        if caso:
            sem_pk = julgar(pk=5356)
            with patch.dict(p._FAIXA_DE_TIPO, {"folga": "folga"}):
                como_folga = julgar()
            for d in caso:
                f = base[d]["fatos"]["ausencias"]
                if f.count("folga") > sem_pk[d]["fatos"]["ausencias"].count("folga"):
                    mes = mes_do_dia[d]
                    muda = chave_vencedora(base[d]) != chave_vencedora(como_folga[d])
                    casos[mes].update(dict(julgada=1, muda_com_folga=muda,
                                           muda_com_folga_exportada=muda and exportadas[mes]))
    return nums, casos, impacto


def campos(n, chaves):
    return " ".join(f"{k}={n[k]}" for k in chaves)


def ids(ids_colab):
    return ",".join(f"col{cid}" for cid in sorted(ids_colab)[:10]) or "0"


def main():
    if connection.vendor != "postgresql" or connection.schema_name != "juliani":
        raise RuntimeError("sessao fora do envelope")
    logging.disable(logging.CRITICAL)
    saida = []
    total_a, total_b = set(), set()
    with transaction.atomic(), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SET LOCAL max_parallel_workers_per_gather = 0")
        cursor.execute("SET LOCAL statement_timeout = '12s'")
        tipos = list(TipoAusencia.objects.order_by().values_list("pk", "codigo", "ativo")
                     .iterator(chunk_size=CHUNK))
        ativos = {c for _, c, ativo in tipos if ativo}
        vigentes = catalogo.codigos_validos()
        if ativos and ativos != vigentes:
            raise RuntimeError("catalogo ativo divergente")
        aliases = {c: f"tipo{pk}" for pk, c, _ in tipos}
        aliases.update({c: c for c in catalogo.CATALOGO})
        aliases["folga"] = "folga"
        ativos_default = {c for c in ativos if c not in p._FAIXA_DE_TIPO}
        for c in ativos:
            p.faixa_de(c)
        saida.append(f"B_ativos={len(ativos)} default={len(ativos_default)} "
                     f"ids={','.join(sorted(aliases[c] for c in ativos_default)) or '0'} "
                     f"catalogo_fallback={int(not ativos)}")
        rs = list(ExportacaoDominio.objects.filter(empresa_id__in=EMPS, ano=ANO, mes__in=MESES)
                  .only("empresa", "mes", "ano", "gerado_em", "invalidada_em").order_by()
                  .iterator(chunk_size=CHUNK))
        historico = {(r.empresa_id, r.mes) for r in rs}
        vig = {(r.empresa_id, r.mes): [r] for r in so_vigentes(anotar_vigencia(rs))}
        hoje = timezone.localdate()
        raio = tripwire._raio_de_atribuicao()
        empresas = list(Empresa.objects.filter(pk__in=EMPS).order_by("pk").iterator(chunk_size=CHUNK))
        if tuple(e.pk for e in empresas) != EMPS:
            raise RuntimeError("empresa fora da copia")
        for e in empresas:
            janelas = {m: janela_competencia(e, m, ANO) for m in MESES}
            exportadas = {m: (e.pk, m) in historico for m in MESES}
            b, casos, impacto = medir_b(e.pk, janelas, exportadas, aliases)
            for m, (i, f) in janelas.items():
                comp = f"empresa={e.pk} comp={ANO}-{m:02d}"
                entregue = competencia_entregue(e.pk, m, ANO, exportacoes=vig.get((e.pk, m), []))
                a, leitores, ca, da = medir_a(e.pk, i, f, hoje, raio)
                cb = {cid for cid, _ in impacto[m]}
                total_a.update(ca)
                total_b.update(cb)
                saida.append(f"A {comp} {campos(a, ESTADOS)}")
                saida.append(f"A_diff {comp} dias={da} colabs={len(ca)} ids={ids(ca)} "
                             f"dias_exportados={da * exportadas[m]} {campos(leitores, SITES)}")
                saida.append(f"B {comp} ja_exportada={int(exportadas[m])} vigente={int(entregue)} "
                             f"muda_dias={len(impacto[m])} colabs={len(cb)} ids={ids(cb)}")
                for mes, tipo in sorted(b, key=lambda k: (k[0], aliases[k[1]])):
                    if mes == m:
                        ch = ("gravadas", "dias", "disputa", "muda", "muda_em_disputa",
                              "disputa_exportada", "muda_exportada")
                        saida.append(f"B_tipo {comp} codigo={aliases[tipo]} {campos(b[mes, tipo], ch)}")
                if casos[m]["gravada"]:
                    caso = casos[m]
                    ch = ("gravada", "julgada", "muda_com_folga", "muda_com_folga_exportada")
                    saida.append(f"B_5356 {comp} col{caso['colaborador']} {campos(caso, ch)}")
    saida.append(f"TOTAL colabs_A={len(total_a)} colabs_B={len(total_b)}")
    saida.append("completa=1")
    print("\n".join(saida), flush=True)


main()
signal.setitimer(signal.ITIMER_REAL, 0)
```

### Leitores e funções reais

As linhas `A_diff` contam colaborador-dia uma vez por leitor. `dias` é a união dos leitores, e `TOTAL` deduplica colaboradores entre empresas e competências. A unicidade da célula é por colaborador e data. [app/escala/models.py:1839]

| Campo | Leitor e efeito medido |
|---|---|
| `cartorio1227`, `cartorio1665`, `cartorio913` | `julgar_colab` seleciona atas para diagnóstico, `_julgar_colab_corpo` lê a sobra anterior na guarda de conservação, e `insumos_da_ata` responde pelos marcos de entrada e saída. Efeito no insumo do cartório para tela e chamado. [app/ponto/services/cartorio.py:1227] [app/ponto/services/cartorio.py:1665] [app/ponto/services/cartorio.py:888] |

[truncado em 20000 de 24285 caracteres]

## 12/12 20:21 · sessao b454d439719a · HOOK-9G-POUSA-1212-2020 · verificador · origem=Code

RESUMO: verde | proximo: corrigir e registrar a mensagem da v15 na mesma árvore, colher os selos e certificar a inteira do SHA de pouso | onde: x_proximo.md:81 [nao verificado]

## DIVERGENCIA DE MERITO

Nenhuma demonstrada na conferência do aval. O corte 20:20 decide a triagem desta obra e preserva as portas de pouso. O verde é da conferência do aval. Inteira certificada, opus final, `APROVA-DIFF`, estado do B3 e efeito real da v15 [nao verificado]. `x_aval.txt:1` `x_proximo.md:80–81` `CLAUDE.md:199–218,285–294` [nao verificado]

| Regra | Onde o corte reduz e o que prevalece |
|---|---|
| **1. Regressão criada pela volta** | O 20:20 define a classe e cita o pedido de 8 MiB da v14. A LEI-AKITA 6 manda curar bug provado no caminho. A EMENDA-V3 também manda barrar regressão da própria volta. O corte prevalece para aposentar o enquadramento pendente de `2N` nesta obra. A LEI-AKITA 6 segue mandando curar uma regressão demonstrada. `x_aval.txt:1` `x_aval_emenda_2015.txt:1` `x_laco_v14.md:14–27` `CLAUDE.md:24–25,199–203` |
| **2. Item do aval ou PRONTO faltante** | A LEI-AKITA 9 e a L-004 exigem a condição literal. A LEI-AKITA 5, o selo de conduta e o CODEX 5 exigem censo e revisão no alcance da mudança. O 20:20 prevalece sobre o procedimento genérico de corrigir e chamar de novo por todo achado procedente: texto e saldo de censo podem ir à fila. Se faltar o censo obrigatório para julgar um efeito do diff, a própria classe 2 barra o pouso. A linha `LEI-AKITA:` continua no commit. `x_aval.txt:1` `CLAUDE.md:22–32,58–66,158–166` `app/docs/LEIS.md:62` `.claude/skills/cura-e-selos/SKILL.md:31–51` |
| **3. Dano real no Stop ou no disjuntor** | O 20:20 reduz a triagem ao efeito desta obra, incluindo bloqueio indevido e leitura sem prova usada como prova. A 7b e a lápide registram a classificação por caminho. A EMENDA-V3 usa essa classificação para o rito e julga o bloqueio por achado, com reprodução por porta de produção ou dado real para bug no caminho. O corte específico já vale para a HOOK. Dúvida material sobre uma dessas classes barra. Hipótese de amostra sem produtor de produção demonstrado vai à fila. A Pétrea continua exigindo o rito completo. `x_aval.txt:1` `x_aval_emenda_2015.txt:1` `CLAUDE.md:158–166,285–294` `app/docs/LAPIDES.md:817` |
| **PARADA 2–4, LAÇO, B3 e APROVA-DIFF** | A PARADA 2 continua exigindo `!` para os atos listados, inclusive pular teste. A PARADA 3 reconhece o corte literal e mantém o LAÇO se o arquivo do `onde` repetir sem queda na contagem, ou se os mesmos testes falharem em duas inteiras seguidas. O LAÇO decide antes de outro construtor. A PARADA 4 mantém as portas de desenho e de liberação do B3. O 20:20 não é uma liberação B3. O merge continua sujeito ao leitor de `OBRA:` e ao recibo do diff que pousa. `CLAUDE.md:181–218` `.claude/skills/paradas-e-avais/SKILL.md:19–38` `bin/commit_msg.sh:20–43` `bin/disjuntor.py:2374–2407,2532–2566` |

O laço da v14 registrou dois bloqueios e deixou `2N` como pergunta de escopo. A v15 registra um bloqueio, e a v15b mantém um com outro arquivo no `onde`. Esses cabeçalhos não demonstram novo disparo por repetição. Repetição dos mesmos testes vermelhos em duas inteiras [nao verificado]. A reclassificação da fila não libera B3 armado. O código conta reprovações finais e voltas Codex triadas como procedentes pelas portas existentes. `x_laco_v14.md:1,5,20` `x_preverif_v15.md:1` `x_preverif_v15b.md:1` `CLAUDE.md:203–210` `bin/disjuntor.py:151–152,1837–1853`

## DIVERGENCIA DE REDACAO

A correção a registrar é **“a decisão usa até 4 MiB da cauda aceita”**. Após o `seek`, o `read()` alcança o fim observado, inclusive bytes acrescentados durante a leitura. Só depois o helper recorta a janela e ajusta o offset. Uma leitura aquém do trecho observado no `tell` é recusada. No piso de compact, **escolhe-se o primeiro turno elegível após o último marco retido. Se a soma de `usage` desse turno for zero ou ausente, devolve-se `None`**. A v15b dá por corrigidos o título, a descrição física e o texto de agentes. A frase do primeiro turno ainda pede ajuste. A atribuição histórica do teto à v12 [nao verificado]. `x_preverif_v15.md:33–34,74` `x_preverif_v15b.md:7–10` `bin/orcamento_contexto.py:290–317`

No censo, `marco_de_clear` entra como escritor do marco externo de `SessionStart`, com leitura do payload e do marco anterior. No estado e na trilha do orçamento, explicitar o mtime lido por `_orcamento`, a cauda lida por `_orc_recado_quebrado_ja_dado`, as saídas `--linha` e os selos apontados na v15b, inclusive DISJUNTOR para `pisos.log`. A gravação do JSONL real e a autoria do trailer [nao verificado]. `x_preverif_v15b.md:16–21` `bin/marco_de_clear.py:23–61` `bin/hook_stop_fila1.py:1203–1259,1288–1332`

**Sim, cabe emenda só da mensagem antes do pouso.** Com a mesma árvore e o mesmo pai, muda o SHA do commit. Isso é correção registrada da v15, sem nova volta de construção. O `PROXIMO` já prevê essa sequência. O digest coberto continua igual se a base do merge e o diff coberto forem iguais. A inteira e a prova integral exigidas para o pouso devem identificar o SHA resultante. O selo automático verifica a forma de `padrao=` e os caminhos, enquanto a revisão confere o conteúdo do censo. A emenda efetiva e a igualdade das árvores [nao verificado]. `x_proximo.md:81` `bin/commit_msg.sh:20–26,42–43` `bin/disjuntor.py:2471–2483` `bin/tests/test_lei_akita.sh:337–365,441–463` `.claude/skills/suite-e-pistas/SKILL.md:46` `app/docs/PROMPTS.md:3804`

## OBSERVACAO

**Citações conferidas.** O `PROXIMO` identifica a v14 como `6be1f44d4` e a v15 como `7a62d90ab`. O laço descreve a v14 com `N = 4 MiB`, pedido `read(2N)` de 8 MiB e recusa do bloco cheio, inclusive no EOF exato. Pergunta se a proibição de “teto novo” abrangia também esse pedido derivado e a recusa. O laudo v15 relata a retirada de ambos, preservada a recusa de leitura curta. A janela devolvida e o pico de RSS são medidas distintas do tamanho pedido ao `read`. Na cópia, agentes ainda usa leitura integral, e o piso chama `_ler_transcript` integral. Objetos Git, diff e recibos da v15 ligados ao SHA [nao verificado]. `x_proximo.md:76–81` `x_laco_v14.md:14–27` `x_preverif_v15.md:6,12–16` `bin/disjuntor.py:494–510` `bin/orcamento_contexto.py:265–317`

**PRONTO da obra, na ordem das portas.**

1. **Contrato mínimo.** Cauda nos dois leitores do hook, pelo padrão existente. Agentes devolve `None` e tenta registrar motivo quando falta prefixo ou leitura aceita, preservando regex, ordem e deduplicação no caso integral. Piso usa a prova retida, conserva a pendência com `None` e preserva a semeadura integral. O laudo dá essas entregas por cumpridas no diff relatado. A ampliação histórica a todos os leitores cedeu ao contrato mínimo. O 1615 condiciona o destino dos demais leitores ao Stop real. `app/docs/PROMPTS.md:3663,3789,3843` `x_preverif_v15.md:62,64–67` `bin/hook_stop_fila1.py:1419–1426`
2. **Selo e evidência pré-pouso.** O laudo relata `test_disjuntor_agentes_em_fluxo.sh` verde, régua de **49.152 KiB** e acréscimos de pico da v15 de **4.096 KiB** em agentes e **13.184 KiB** no piso nas amostras. Relata 16 falhas RED contra a base, sete contra v11, três contra v14 e M1–M11 derrubados. Proveniência dos recibos, anterioridade do RED, volta intermediária e ruff aplicáveis, bateria de host e prova integral dos três selos no SHA final [nao verificado]. O 0715 tolera somente a saída por teto nesses três selos e exige a prova integral por SHA de pouso. `x_preverif_v15.md:63–66,74,80` `CLAUDE.md:145–150` `app/docs/PROMPTS.md:3804`
3. **Inteira, opus final e pouso próprio.** A dispensa antiga da inteira caiu na conferência do 1955. O 1032 recolocou a obra em terceiro, depois da CRON, e o 1615 retirou o 1540. O `PROXIMO` registra a CRON pousada e prevê inteira certificada, opus final completo com `APROVA-DIFF`, pouso próprio e deploy `--sem-migrate`. A inteira verde da v14 pertence à v14. Para o SHA de pouso da v15, certificação, opus final, recibo, estado do B3, trava livre, merge e deploy [nao verificado]. `app/docs/RELATO.md:2315,3816` `app/docs/PROMPTS.md:3818,3843` `x_proximo.md:53,63,79–81` `app/docs/LEIS.md:133–135` `.claude/skills/suite-e-pistas/SKILL.md:46`
4. **Fechamento pós-pouso.** v15, ou a menor volta admissível, no ar, fila registrada e Stop real **abaixo de 100 MB** no `time_stop.log`, com arquivo, hora e número no RELATO. O registro anterior é **1.870.008 kB**. Medida do Stop real da v15 e registro da fila [nao verificado]. Abaixo do limiar, os outros leitores viram fatia no BACKLOG. Acima, continuam na cura da obra. Em 100 MB exatos, a condição “abaixo” segue pendente. `x_aval.txt:1` `app/docs/PROMPTS.md:3843` `app/docs/RELATO.md:2669` `.claude/skills/raias-e-pouso/SKILL.md:67–72`

**Triagem dos dois laudos.** As classes 1, 2 e 3 abaixo são, respectivamente, regressão da volta, entrega obrigatória faltante e dano real no Stop ou no disjuntor. `x_aval.txt:1`

| Achado | Destino |
|---|---|
| Teto `2N` e recusa em EOF exato da v14 | **Classe 1 na v14, fechado na v15 segundo o laudo.** Registrar na fila a pergunta histórica de enquadramento. A v15 lê até o fim observado e deixa de recusar só porque alcançou `2N`. `x_laco_v14.md:16–27` `x_preverif_v15.md:6,12–14,78` |
| Docstrings, cabeçalhos, guarda, B1 e semeadura | **Conferem na v15 segundo o laudo.** O caso C fixa B3 e o candidato B1. Os casos de piso e semeadura chamam os leitores diretamente. Texto residual vai à fila ou à emenda de mensagem. O conjunto não demonstra dano da classe 3. `x_preverif_v15.md:24–32,46` `x_preverif_v15b.md:7–9` |
| Título, tamanho retido, testemunha, `usage` e censo do commit | **Redação da mesma árvore.** A v15b fecha o título, a leitura e agentes. Corrigir a regra de `usage` e os nomes do censo descritos acima. Saldo editorial vai à fila. Falta substantiva de entrega obrigatória **barra pela classe 2** até estar demonstrada. Forma de `OBRA:` e do campo `padrao=` conferem por inspeção do laudo. Execução integral e mensagem gravada [nao verificado]. `x_preverif_v15.md:33–34,68,74–76` `x_preverif_v15b.md:7–10,16–27` `CLAUDE.md:58–66` | [nao verificado]
| Memória durante append e pressão de muitas linhas curtas | **Fila.** A perda do limite físico frente à v14 é demonstrada na amostra e é a retirada do teto acolhida pelo corte. Pico ou falha no Stop real nessa corrida [nao verificado]. Se a prova mostrar regressão da volta ou dano real, reclassificar pela classe 1 ou 3. `x_preverif_v15.md:13,16,52` `x_aval.txt:1` |
| Troca de ciclo entre leituras e descarte de marco inteiro na borda | **Fila.** A seleção do último compact e a corrida com o marco externo já existem na base. O descarte da primeira linha em recorte antecede a v15. A emissão de piso de outro ciclo no Stop real [nao verificado]. Prova de que um piso sem lastro foi usado como prova devolve o item à classe 3. `x_preverif_v15.md:18,78` `bin/hook_stop_fila1.py:1381–1382,1419–1426` `bin/orcamento_contexto.py:303–317` |
| Truncamento, cruzamento de `N` e arquivo estável que cabe inteiro | **Comportamento conferido nas amostras.** A recusa conservadora por truncamento e o `None` quando o prefixo sai da cauda já estavam na v14. A perda de resposta útil ou a diferença sob pressão de memória fica na fila. Ocorrência e efeito real [nao verificado]. `x_preverif_v15.md:12–14,52–54` |
| Ordem e dedup, append além de `2N`, prefixo fora, leitura curta com seek positivo e avisos | **Cobertura entregue segundo o laudo.** Os casos fecharam as lacunas apontadas na v14. Sobram **na fila** o mutante `read(3N)`, que expõe a lacuna além do maior append testado, e o mutante que consumiria `piso_pendente` mesmo com `None`, fora dos consumidores exercitados pelo selo. Execução desses dois mutantes [nao verificado]. `x_preverif_v15.md:40–48,78` `bin/hook_stop_fila1.py:1419–1426` |
| Outros leitores, ordem, selos, recibos e efeito real | **Outros leitores na fila condicional do 1615.** Entrega obrigatória faltante segura pela classe 2 na etapa em que é exigida. Inteira antiga e jobs superados não liberam a v15. Os mecanismos novos alegados foram conferidos no diff fornecido pelo laudo, que relata zero segundo juiz, fallback ou cursor persistido novo. `app/docs/PROMPTS.md:3843,3858` `x_proximo.md:78–81` `x_preverif_v15.md:60–70,78` |

**Registro da fila e anexo ao opus final.** Usar `OBRA: HOOK-STOP-9G-1012-1335` sozinho na linha de identidade do commit e do merge. Registrar `fatia k/N` em campo separado, como metadado no BACKLOG, no PROXIMO e no RELATO. Enquanto `N` estiver indefinido, usar `fatia k/?`, como no PROXIMO. O ordinal efetivo [nao verificado]. O 1640 substituiu o 1620 e vale para registros novos. `app/docs/PROMPTS.md:3844–3847` `app/docs/RELATO.md:6,3858` `app/docs/BACKLOG.md:2941` `x_proximo.md:53` `bin/disjuntor.py:646–665,1500–1518,2201`

Anexar ao pedido do opus final os dois laudos e a triagem, uma linha por item com achado, evidência, motivo da fila e condição de retorno a bloqueio. O opus final decide sobre a fila e grava o próprio `laudo_*.md` em `logs/HOOK-STOP-9G-1012-1335/final/`, com `APROVA-DIFF HOOK-STOP-9G-1012-1335 guardado=<sha256>` em linha própria. Se houver liberação B3 dependente de árvore, o handback usa o mesmo ID e o OID inteiro da árvore aprovada. O B3 verifica o vínculo da árvore à obra nos commits alcançáveis. O APROVA-DIFF verifica o mesmo ID, o diretório resolvido da obra e o digest do diff que o merge grava. Pasta com sufixo de fatia, segundo `OBRA:` ou apêndice na linha do recibo alteram as entradas desses leitores. `.claude/skills/cura-e-selos/SKILL.md:38–48` `.claude/skills/codex-e-agentes/SKILL.md:29–37` `bin/disjuntor.py:1500–1542,2465–2566`

## 12/12 20:20 · sessao 7a59bc51f0e7 · EMENDA-V3-1212-2015 · verificador · origem=Code

RESUMO: verde | proximo: registrar a redação e despachar o opus no rito pétreo | onde: x_aval.txt:1 [nao verificado]

## DIVERGÊNCIA DE MÉRITO

**Nenhuma pendente.** Há uma colisão de autoria, decidida expressamente pelo próprio corte. A CLÁUSULA PÉTREA entrega ao Codex `CLAUDE.md`, `.claude/`, os itens entregues da JUIZ-FECHADA e seus selos em obra aberta depois do 0950. A habilitação mecânica dessa regra geral ainda espera o pouso do wrapper e do disjuntor. O 2015 manda o **opus construir esta obra**, sem esperar o comboio, e exige **outro opus, independente, na leitura final**, com `APROVA-DIFF`. Prevalece o corte posterior e específico para esta obra. O precedente do 0950 antecipou a reescrita da cláusula, construída pelo opus porque o wrapper ainda recusava `CLAUDE.md` ao Codex. `x_aval.txt:1` · `CLAUDE.md:199–203` · `CLAUDE.md:285–299` · `app/docs/RELATO.md:2631–2632` · `app/docs/RELATO.md:3905`

**A linha `ARQUIVOS:` do pacote abaixo passa na guarda da cópia.** Os caminhos `.claude/` casam com `p_claude`, uma das tags que `agente_nega` consulta. `CLAUDE.md` sozinho não abriria a vaga, pois `p_claudemd` está no wrapper, mas fora de `OPUS_CONSTROI_TAGS`. A abertura completa ainda exige `PAPEL: construir`, uma `wt-*` no pedido e modelo compatível com o da sessão. A chamada real está `[nao verificado]`. `bin/disjuntor.py:3900` · `bin/disjuntor.py:4016–4031` · `bin/disjuntor.py:4049–4100` · `bin/codex_pergunta.sh:283–287`

O recorte da **LEI-AKITA 6** também é decisão expressa, já presente às 19:50. A lei viva manda curar todo bug provado no caminho. Para a triagem de pouso, prevalece a definição do corte: reprodução por porta de produção ou dado real. Reprodução só em memória pode ir à fila se a ausência de produtor nas portas pertinentes estiver demonstrada. Quando esse fato decide a classe e falta prova, a dúvida bloqueia. A bateria obrigatória, o RED e os outros motivos de bloqueio valem por si. `x_aval_1950_substituido.txt:1` · `x_aval.txt:1` · `CLAUDE.md:22–25` · `app/docs/LEIS.md:159`

## DIVERGÊNCIA DE REDAÇÃO

- **“Só o rito proporcional”** precisa nomear também o uso de `mao_unica` no B3 do merge, que o aval preserva expressamente. **“Volta nova só por N > 0”** precisa dizer **volta de cura por achado**. A inteira, o LAÇO, as PARADAS 2–4 e o B3 conservam seus gatilhos. O B3 conta voltas Codex triadas como procedentes, uma por chamada, ou reprovação final, conforme seu rito. `N` e `M` contam itens. `x_aval.txt:1` · `CLAUDE.md:181–218` · `bin/disjuntor.py:1563–1566` · `bin/disjuntor.py:1843–1853` · `bin/disjuntor.py:2383–2402`
- **A saída de obra ainda precisa de `vermelho`** quando outro portão reprova. A conferência do aval conserva `verde|vermelho` e o handback do opus final conserva `APROVADO|REPROVADO`. O leitor do handback procura esse veredito na primeira linha. Para gravar a conferência verde, o escritor exige prova da chamada real pelo wrapper. `x_aval.txt:1` · `.claude/skills/codex-e-agentes/SKILL.md:61` · `bin/disjuntor.py:772–788` · `bin/disjuntor.py:3564–3574` · `bin/disjuntor.py:3597–3618`
- **A redação do PRONTO deve explicitar a transição na primeira volta nova após o pouso próprio da emenda.** Esse é o encaixe adotado para “na próxima volta”, dentro do PRONTO do pacote. A classificação nova entra nessa volta, respeitando a ordem, o contrato e as condições de aceite de cada obra. `x_aval.txt:1` · `.claude/skills/raias-e-pouso/SKILL.md:41–55` · `app/docs/LEIS.md:133`

### Texto para gravar

Os cinco itens do laudo das 19:50 **não passam palavra por palavra**. Os destinos continuam, mas os pontos de substituição precisam ser exatos, o contrato geral de saída precisa continuar valendo e a instrução do verificador precisa remeter à regra viva de dinheiro. `x_aval.txt:1` · `CLAUDE.md:158–166` · `.claude/skills/cura-e-selos/SKILL.md:41–51` · `.claude/skills/codex-e-agentes/SKILL.md:61` · `.claude/agents/verificador.md:17–22`

**(a) `CLAUDE.md`, PRINCIPIO 7b.** Substituir o trecho literal abaixo em `CLAUDE.md:158–162`. `FICA` e `PROPORCIONAL` começam em `CLAUDE.md:163`. `x_aval.txt:1` · `bin/disjuntor.py:2383–2402` · `app/docs/LEIS.md:116` · `app/docs/LEIS.md:124` · `app/docs/LEIS.md:139` · `app/docs/LEIS.md:159`

```text
PRINCIPIO (SIMPLIFICA-V3-2211-1726; historia: LAPIDES.md#lap-73). Manda sobre toda regra abaixo.
  MAO UNICA bloqueia o pouso: grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio, nao [nao verificado]
  tem volta. MAO DUPLA pousa com a lista do que falta; a rede e `bin/deploy.sh` + `git revert`. CLASSIFICACAO PADRAO: todo
  diff que toca `ponto/`, `folha/`, fechamento, celula, export ou holerite e MAO UNICA; mao dupla so fora desses caminhos
  (juiz unico `bin/mao_unica.py::mao_unica`, com motor, migrations e apagar arquivo que prod usa; diff ilegivel = mao unica).
```

```text
PRINCIPIO (SIMPLIFICA-V3-2211-1726, emendado pelo corte Ronald EMENDA-V3-1212-2015; historia: LAPIDES.md#lap-73). Manda sobre toda regra abaixo.
  CLASSIFICACAO PADRAO: todo diff que toca `ponto/`, `folha/`, fechamento, celula, export ou holerite e MAO UNICA; mao dupla so fora desses caminhos
  (juiz unico `bin/mao_unica.py::mao_unica`, com motor, migrations e apagar arquivo que prod usa; diff ilegivel = mao unica).
  A classificacao por caminho rege o rito proporcional e a aplicacao do B3 no merge, nos termos da PARADA 4.
  O bloqueio do pouso se julga por achado. Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, [nao verificado]
  corrompe ou mistura dado em silencio ou nao tem volta. Bloqueiam a regressao criada pela volta, o bug provado no caminho
  da fatia e a entrega obrigatoria ou o PRONTO da fatia nao cumpridos (L-096 e L-114 quando couberem).
  Para este portao, o corte define a prova da LEI-AKITA 6 como reproducao por porta de producao ou por dado real.
  Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo.
  Duvida bloqueia.
  Orfao deixado pela volta sai no mesmo commit pela L-111. Achado fora do marco segue o ESMERIL. CADASTRO e BATIDA vao [nao verificado]
  a lista do admin pela L-099. So saldo elegivel de ESTRUTURA vira fatia da mesma obra, com nome canonico e fatia k/N no
  registro. Satisfeitos os demais portoes, a obra pousa com a lista do que falta. A rede e `bin/deploy.sh` + `git revert`.
```

**(b) `.claude/skills/cura-e-selos/SKILL.md`, CODEX 5(b).** Substituir somente o trecho literal entre o fim de (a) e o início de (c), em `.claude/skills/cura-e-selos/SKILL.md:41–44`. `x_aval.txt:1` · `.claude/skills/cura-e-selos/SKILL.md:23–29` · `.claude/skills/cura-e-selos/SKILL.md:44–51` · `app/docs/PROMPTS.md:3847`

```text
(b)
     Achado: confere arquivo:linha; procedente -> corrige e chama de novo; descartado ("fila", "fora do escopo", "nao
     procede") -> 1 linha de motivo E vai ANEXO ao opus (resposta + linha da triagem), que decide fila ou bloqueio; sem opus,
     vai a lista do que falta.
```

```text
(b)
     A sessao confere cada achado no escopo do (e), aplica o PRINCIPIO 7b e registra classe, motivo e arquivo:linha.
     Bloqueio confirmado volta para cura e nova verificacao. Registre os itens de fila e seus destinos no mesmo ato.
     Anexe a resposta e a triagem ao opus final, quando exigido. O opus final pode devolver item de fila a bloqueio.
     Sem opus, a sessao registra a lista. Registre tambem o motivo de cada item julgado improcedente.
     Registre fatia k/N fora do campo de identidade. Use o RESUMO da verificacao de obra definido em CODEX-FECHA-A-VOLTA-VIVA.
     Por achado, abra nova volta de cura so com N > 0. PARADA 2-4, LACO, inteira verde e B3 valem nos proprios termos. [nao verificado]
```

**(c) `.claude/agents/verificador.md`, dinheiro e saída.** Substituir as duas linhas abaixo nos respectivos lugares. A linha 18 fica entre elas, e o bloco B3 começa logo depois da saída, na linha 20. `.claude/agents/verificador.md:17–22` · `.claude/agents/verificador.md:8` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39` · `app/docs/LEIS.md:161` · `x_aval.txt:1`

Trecho literal de `.claude/agents/verificador.md:17` e sua substituição:

```text
8. Dinheiro: se a cura muda valor, ha reversao em logs/ e a competencia exportada esta intacta por hash?
```

```text
8. Dinheiro: se a cura muda valor, confira as provas, as guardas e a reversao exigidas por DINHEIRO 1 e 2 da skill `dinheiro-e-exportacao`, inclusive ESPELHO-ONLINE e a regra aplicavel a competencia na GUARDA_COMPETENCIA ou fora dela.
```

Trecho literal de `.claude/agents/verificador.md:19` e sua substituição:

```text
Saida: primeira linha APROVADO ou REPROVADO; depois no maximo 15 linhas, so os itens com problema, cada um com arquivo:linha e o porque. Sem elogio, sem resumo do que esta certo.
```

```text
Aplique o PRINCIPIO 7b a cada achado. Registre classe, prova, arquivo:linha e destino. Quando o produtor decidir a classe,
cite a porta, o dado real ou a prova de ausencia de produtor. Produtor incerto = [nao verificado] e bloqueia.
Na leitura final, revise a fila anexada e diga quais itens voltam a bloqueio. A primeira linha do handback e APROVADO ou
REPROVADO. Depois, no maximo 15 linhas, so os itens com problema, com arquivo:linha e motivo. A triagem fica no corpo.
Os selos B3 e APROVA-DIFF seguem o rito proprio.
```

**(d) `.claude/skills/codex-e-agentes/SKILL.md`, CODEX-FECHA-A-VOLTA-VIVA.** Substituir exatamente o trecho abaixo da linha 61, entre o ponto e vírgula após o formato geral de `RESUMO` e `Prova:`. O formato geral continua sendo pedido em todo chamado Codex. `.claude/skills/codex-e-agentes/SKILL.md:61` · `.claude/skills/relato-e-pendentes/SKILL.md:33–38` · `x_aval.txt:1`

```text
a colheita le so o rc e essa linha, num unico Bash (COLHEITA-UM-COMANDO), e abre o r.md inteiro so quando a linha disser achado, bloqueia ou vermelho, ou quando a decisao for de lei, `!` ou pouso; pre-verificador e opus final seguem lendo tudo. [nao verificado]
```

```text
na verificacao de obra, use `RESUMO: verde | fila 0` quando todos os portoes estiverem verdes e N=M=0, [nao verificado]
`RESUMO: achado | bloqueia 0 | fila M` quando N=0 e M>0 sem outro portao vermelho,
`RESUMO: bloqueia N | fila M` quando N>0 sem outro portao vermelho, ou
`RESUMO: vermelho | bloqueia N | fila M` quando outro portao reprovar. Feche a primeira linha com
` | proximo: <passo> | onde: arquivo:linha`. N conta bloqueios por achado e M conta itens de fila.
A conferencia de aval usa `verde|vermelho`. O handback do opus final comeca por `APROVADO` ou `REPROVADO`. [nao verificado]
A colheita le so o rc e a primeira linha do r.md, num unico Bash (COLHEITA-UM-COMANDO), e abre o r.md inteiro
so quando a linha disser achado, bloqueia ou vermelho, ou quando a decisao for de lei, `!` ou pouso. [nao verificado]
Pre-verificador e opus final seguem lendo tudo.
```

**(e) `app/docs/LAPIDES.md`, LÁPIDE 73.** Inserir antes da frase literal abaixo, que abre o registro histórico anterior. A linha 817 já guarda a formulação histórica do item (1). A inserção registra a redação que a emenda retira da 7b. `app/docs/LAPIDES.md:817–819` · `CLAUDE.md:158–162` · `CLAUDE.md:304–307` · `x_aval.txt:1`

```text
**Texto antigo, literal (CLAUDE.md, 7b PRINCIPIO; saiu na CLAUDE-MD-ENXUTO-3, aval CONSUMO-0412-1200, 04/12):**
```

```markdown
**Item (1) do V3, antes da EMENDA-V3-1212-2015:** CLASSIFICACAO PADRAO -- diff que toca `ponto/`, `folha/`, fechamento, celula, export ou holerite e MAO UNICA, mao dupla so fora desses caminhos.

**Texto anterior de bloqueio e pouso, literal do CLAUDE.md 7b:** [nao verificado]

> MAO UNICA bloqueia o pouso: grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio, nao [nao verificado]
> tem volta. MAO DUPLA pousa com a lista do que falta; a rede e `bin/deploy.sh` + `git revert`.
```

## OBSERVAÇÃO

**Mudanças literais das 19:50 para as 20:15, com seus efeitos**

| Mudança | Efeito |
|---|---|
| `EMENDA-V3-1212-1950 (12/12 19:50)` → `EMENDA-V3-1212-2015 (12/12 20:15)` | A conferência e o recibo do diff levam o ID novo. `x_aval_1950_substituido.txt:1` · `x_aval.txt:1` · `bin/disjuntor.py:2532–2558` |
| `SUBSTITUI INTEIRO o EMENDA-V3-1212-1850` → `SUBSTITUI INTEIRO o EMENDA-V3-1212-1950 (e o 1850)` | O 2015 passa a ser o texto vigente do aval e continua incorporando a mesma proposta do 1850. `x_aval_1950_substituido.txt:1` · `x_aval.txt:1` · `x_proposta_texto.txt:1–2` |
| Inserção de `QUEM CONSTROI`, entre `PROIBIDO` e `PRONTO` | Opus constrói esta emenda antes do comboio, sob rito pétreo completo. A regra geral de autoria das demais obras continua em `CLAUDE.md:289–297`. `x_aval.txt:1` |
| `PAR` passa a `PAR e HOOK-STOP-9G-1012-1335` no fim da lista do `PRONTO` | A triagem da emenda passa a alcançar também a próxima volta elegível do instrumento. `x_aval_1950_substituido.txt:1` · `x_aval.txt:1` |

**HOOK-STOP-9G.** A cópia registra a v13 já aberta, com dois bloqueios e LAÇO disparado. A inclusão no PRONTO vale para a próxima volta nova após a emenda pousar. A v13 segue com sua colheita, seus portões e a decisão de LAÇO antes de outro construtor. A HOOK segue com opus construtor por ter aberto antes do 0950 e pouso próprio por ser instrumento. O corte das 16:15 ainda condiciona mandar os leitores sem teto para outra fatia à prova de Stop real **abaixo de 100 MB**. A inteira, os selos de host, o opus final e o primeiro efeito real medido continuam exigíveis nos respectivos ritos. A prova de RSS da candidata atual, a decisão do LAÇO e a classificação individual dos dois achados estão `[nao verificado]`. `x_aval.txt:1` · `app/docs/RELATO.md:3688` · `CLAUDE.md:204–213` · `CLAUDE.md:289–297` · `app/docs/PROMPTS.md:3843` · `app/docs/RELATO.md:2315` · `.claude/skills/raias-e-pouso/SKILL.md:46–49` · `.claude/skills/raias-e-pouso/SKILL.md:68–72`

**Lista fechada do diff da emenda.** A linha `ARQUIVOS:` proposta tem estes sete caminhos. Os registros de recebimento, despacho e marco seguem em `PROMPTS.md`, `BACKLOG.md` e `RELATO.md`, conforme a conduta de registro. `x_aval.txt:1` · `CLAUDE.md:261–268` · `.claude/skills/relato-e-pendentes/SKILL.md:15–20` · `bin/tests/test_claude_md_regras_preservadas.sh:116–150`

```text
ARQUIVOS: CLAUDE.md .claude/skills/cura-e-selos/SKILL.md .claude/agents/verificador.md .claude/skills/codex-e-agentes/SKILL.md app/docs/LAPIDES.md bin/tests/claude_md_linhas.ref bin/tests/claude_md_regras.ref
```

**Selo e recibo.** Reusar `bin/tests/test_claude_md_regras_preservadas.sh`. Regravar `bin/tests/claude_md_linhas.ref` no mesmo commit e acrescentar `EMENDA-V3-1212-2015` a `bin/tests/claude_md_regras.ref`. Caso que morde o texto: retirar a linha `Duvida bloqueia.` de uma cópia com a referência nova mantida. O selo deve acusar `LINHA DE LEI SUMIDA`. Para provar a aplicação da conduta, conferir o mesmo achado apenas em memória nos dois casos: ausência de produtor demonstrada dá `achado | bloqueia 0 | fila 1`, produtor incerto dá `bloqueia 1`. Uma triagem que mande ambos à fila falha nesse par. Os `.ref` sob `bin/` acionam a cobrança mecânica de `APROVA-DIFF EMENDA-V3-1212-2015 guardado=<sha256>` no laudo do opus final independente, sobre o diff que pousa, excluído `app/docs/` do digest. Execução, digest e recibo `[nao verificado]`. `bin/tests/test_claude_md_regras_preservadas.sh:116–150` · `bin/tests/test_claude_md_regras_preservadas.sh:196–205` · `app/docs/LEIS.md:99` · `bin/disjuntor.py:2460` · `bin/disjuntor.py:2471–2483` · `bin/disjuntor.py:2532–2567` · `.claude/agents/verificador.md:8`

**Vigência nas seis obras.** INTERVALO, DIA, SAÍDA, FOLHA, PAR e HOOK-STOP-9G entram na regra na **primeira volta nova de cada uma após o pouso próprio da emenda**, se ainda houver volta. O 2015 autoriza construir a emenda sem esperar o comboio e preserva a ordem de pouso das obras. A primeira aplicação real fornece a prova de efeito do instrumento. O pouso da emenda, a volta efetiva de cada obra e o resultado dessa aplicação estão `[nao verificado]`. `x_aval.txt:1` · `app/docs/BACKLOG.md:8–9` · `.claude/skills/raias-e-pouso/SKILL.md:41–55` · `.claude/skills/raias-e-pouso/SKILL.md:68–72`

## 12/12 20:20 · sessao ef264c46d0b8 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: excluir conversa do encaminhamento da tranca, provar pela porta real e entregar os patches | onde: app/chamados/services/competencia_trancada.py:139

## BLOQUEIO

1. **A c37 passa a abrir Pauta DP para uma conversa que segue na supervisão.** `medir` seleciona pelo `data_evento` bruto e inclui a resposta em `decidir_pelo_dp` antes de reconhecer a conversa. Na conversa, essa coluna guarda o **dia civil do pedido**. Reproduzi em memória uma âncora respondida e ainda sem validação, com `acoes=0`: o mesmo PK caiu em `fora_conversa` e `decidir_pelo_dp`. Com as condições da c36, o gancho retornou `nada` e escreveu zero Pautas. Na c37, retornou `no_ato` e gravou uma Pauta dizendo que a resposta saiu da fila. A mistura no censo vinha da base. A escrita com zero ações nasceu nesta volta. As portas reais de pedido de âncora, resposta e tranca produzem o caminho. O efeito direto é uma Pauta com informação falsa. Esse ramo grava Pauta e trilha, sem gravar batida, dinheiro ou exportada. Ocorrência em produção [nao verificado]. [Medição e classificação](/home/ronald/codex_ws/ab19d827181dae1b6f3c37959407c82cc0f966ce/app/chamados/services/competencia_trancada.py:121) · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/models.py:2073` · `app/chamados/models.py:3341` · `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/services/disputa_emissao.py:1563` · `app/ponto/services/fechamento.py:1732` · `app/pautas/services.py:203`
2. **Faltam os 16 `.patch` na cópia entregue.** O diretório `app/mutantes_37/` está ausente. O anexo registra as 16 falhas, mas os resultados não permitem reaplicar os mutantes pedidos para esta volta. É uma pendência de entrega, sem produtor em runtime ou efeito em folha, exportada ou dado de produção. A existência dos arquivos em outra árvore Git está [nao verificado]. `x_brief_c37.md:35` · `x_red_c37.txt:2`

## 1. Bloqueio do laudo da c36

**Fechado para a resposta datada do laudo.** `_tem_trabalho` une encerramentos e respostas para o DP, `encerrar` e o gancho leem essa decisão, e `acoes` continua contando só encerramentos. Os REDs `test_RED_trancar_no_ato_encaminha_ao_dp_com_zero_encerramentos` e `test_RED_comando_apply_encaminha_ao_dp_com_zero_encerramentos` exigem disputa aberta, `acoes=0`, `aplicadas=0` e uma Pauta viva com o PK após duas passadas. A prova do comando inclui dry, competência sem tranca e caso com encerramento. Os dois equivalentes em memória passaram nesta verificação. [Decisão compartilhada](/home/ronald/codex_ws/ab19d827181dae1b6f3c37959407c82cc0f966ce/app/chamados/services/competencia_trancada.py:192) · `app/chamados/services/competencia_trancada.py:188` · `app/chamados/services/competencia_trancada.py:245` · `app/chamados/services/competencia_trancada.py:314` · `app/chamados/tests/test_a27_recusa_com_dono.py:766` · `app/chamados/tests/test_a27_recusa_com_dono.py:807` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:183` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:204`

## 2. Matriz da guarda

Com colisão reconhecida, uma irmã pronta e as demais condições de fecho satisfeitas, a guarda decide assim. Uma pronta é validada, tem uma das faces de resposta do inventário e está sem materialização. [Inventário e guarda](/home/ronald/codex_ws/ab19d827181dae1b6f3c37959407c82cc0f966ce/app/chamados/services/materializacao.py:2388) · `app/chamados/models.py:2273`

| `conversa` | `data_evento` nula | Dentro da janela | Fora da janela |
|---|---|---|---|
| Sim | Fica | Fica | Fica |
| Não | Fica | Fecha | Fica |

Com **zero** prontas elegíveis, a guarda libera. Com **duas ou mais**, basta uma que fique pela matriz. Sem colisão reconhecida, libera. Com **uma** pergunta reconhecida como colisão, a guarda exclui seu próprio PK das prontas. Com **duas ou mais colisões**, essa exclusão não roda. Fora da porta da tranca, qualquer pronta elegível segura o fecho, pois a guarda recebe chamada sem janela. `app/chamados/services/materializacao.py:2409` · `app/chamados/services/materializacao.py:2417` · `app/chamados/models.py:2277`

**SQL e Python concordam para nulo.** A forma exigida pelo teste Django é `NOT (NOT conversa AND data_evento BETWEEN ini AND fim AND data_evento IS NOT NULL)`. O `IS NOT NULL` torna falsa a conjunção para data nula e conserva a linha. O dublê também deixa o nulo fora do conjunto excluído. O RED com captura de SQL usa conversa com data preenchida. A linha nula é exercitada em memória. Execução própria em PostgreSQL [nao verificado]. `app/chamados/models.py:2955` · `app/chamados/tests/test_a27_recusa_com_dono.py:709` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:21` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:146`

## 3–4. Fecho posterior, repetição e chamadores

- **O evento que libera é a irmã sair das prontas.** O POST **Regularizar** planta ou reaproveita a batida e carimba a irmã. A cauda tenta fechar quando C7 e a guarda liberam. Um novo `save` de pergunta também pode disparar o beco após o commit. O RED da âncora exige a batida no instante declarado, a irmã materializada e a disputa fechada. Se o plantio continuar barrado por competência aprovada ou exportada, a guarda pode manter a disputa aberta indefinidamente. Há saída por regularização ou pelas portas explícitas de fecho onde cabíveis. Caso permanentemente preso no acervo [nao verificado]. `app/chamados/services/fio.py:941` · `app/chamados/services/materializacao.py:2530` · `app/chamados/signals.py:242` · `app/chamados/tests/test_a27_recusa_com_dono.py:728` · `app/ponto/janelas.py:100` · `app/chamados/models.py:2277` · `app/chamados/models.py:2364`
- **A mesma Pauta viva é reutilizada a cada passada estável.** O gancho pode devolver `no_ato` de novo, mas `trancar_periodo` só o chama ao trancar ou retrancar. Se a Pauta for dada como feita ou cancelada enquanto o PK seguir pendente, um novo `--apply` pode criar outra. A política de procurar só a viva já existia. A c37 passa a alcançá-la também com zero encerramentos. O beco pode repetir a consulta sob trava, mas retorna antes do ato enquanto a irmã segura. Nova tentativa com a mesma recusa só anota de novo se mudar o motivo ou se o carimbo passar a ser aceito. `app/chamados/services/competencia_trancada.py:256` · `app/chamados/services/competencia_trancada.py:314` · `app/ponto/services/fechamento.py:1716` · `app/pautas/models.py:57` · `app/chamados/services/becos.py:63` · `app/chamados/services/materializacao.py:1937`
- **A guarda é a mesma nos três chamadores.** `medir` calcula a janela da empresa pedida e omite a disputa barrada. `encerrar` chama `medir`, passa `(empresa_id, mes, ano)` e soma `aplicadas` só no retorno verdadeiro. `fechar` relê dono e tranca sob trava, recalcula pela mesma `janela_fechamento` e devolve `False` com `RECUSA_IRMA_PRONTA`. A fórmula e a empresa autorizada coincidem. Uma edição concorrente do corte pode mudar os limites entre as leituras. O CLI publica o recibo e o gancho usa só `acoes` para o limite do processo. `app/chamados/services/competencia_trancada.py:101` · `app/chamados/services/competencia_trancada.py:185` · `app/chamados/services/competencia_trancada.py:241` · `app/chamados/models.py:2183` · `app/chamados/models.py:2261` · `app/chamados/models.py:2283` · `app/colaboradores/views.py:549` · `app/chamados/management/commands/encerrar_por_competencia_trancada.py:41` · `app/chamados/services/competencia_trancada.py:319`
- **Nas outras portas**, o beco classifica como `AGUARDA_REGULARIZACAO` e reconfere sob trava. A cauda, o S128 e o comando de fato contam só fecho efetivo. O upload grava a ocorrência só com fecho verdadeiro. O JSON do upload e `remover_motivo` ainda têm o problema de recibo listado na fila. `app/chamados/services/becos.py:37` · `app/chamados/services/becos.py:63` · `app/chamados/services/materializacao.py:2318` · `app/chamados/services/disputa_emissao.py:2312` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/api/foto_recebida.py:119` · `app/chamados/models.py:2518`

## 5. Campos e significados

| Campo | Escrita e leitura |
|---|---|
| `data_evento`, `conversa`, `contexto_json.data_turno`, `data_conferida_em/por` | `abrir` grava **dia do turno**, `abrir_conversa` grava **dia civil do pedido**, e `gravar_dia_do_fato` concentra a atribuição da coluna. `data_do_fato_de` compara o dia da pergunta datada com o dia do chamado. A conferência humana grava **instante e autor**, lidos no veto `DATA_EM_DISPUTA`. A guarda respeita `conversa`; o encaminhamento DP e o recálculo de validação ainda leem a coluna bruta. `app/chamados/models.py:3323` · `app/chamados/models.py:3341` · `app/chamados/services/fio.py:1077` · `app/chamados/services/fio.py:85` · `app/chamados/services/validacao.py:1111` · `app/chamados/services/materializacao.py:174` · `app/chamados/services/materializacao.py:2421` · `app/chamados/services/competencia_trancada.py:122` · `app/chamados/services/validacao.py:829` |
| `pergunta`, `motivo`, `origem_marco`, `tipo_resposta`, `celula`, DNA e ata | O emissor fornece identidade e texto. O nascimento corrige a data no texto para o **dia civil da ponta**, que a API e o Fio exibem. O DNA dá a geometria e a ata dá a lâmpada do próprio marco. A pergunta sem par conserva o leitor próprio de prova. `app/chamados/services/disputa_emissao.py:892` · `app/chamados/models.py:3558` · `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:1203` · `app/chamados/juizes.py:1062` · `app/chamados/juizes.py:1110` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` |
| `timestamp`, `tipo`, `data_turno` | O plantador de hora passa o **instante** e o **dia do turno** separadamente. O registrador grava `Batida.timestamp` e `tipo`, usa `data_turno` para o evento e T1 lê a pertença da batida. A âncora usa o **instante declarado na resposta**. `app/chamados/services/materializacao.py:1702` · `app/chamados/services/materializacao.py:1794` · `app/ponto/registro_batida.py:221` · `app/ponto/turnos.py:3079` |
| Resposta, validação, carimbo e lavra | A resposta grava texto e `respondida_em`. A validação grava **instante e autor**. `carimbar` grava `materializada_em/por` e `via_resolucao` com o ato. A lavra grava veredito, **instante** em `julgado_em` e **dia local** em `janela_expira_em`. `_carimbar_recusa` escreve motivo e ocorrência no destino. A guarda lê PK, via, motivo e prontidão. C6, reabertura e Vigia leem essas projeções. `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:3668` · `app/chamados/models.py:3792` · `app/chamados/veredito_lavrado.py:283` · `app/chamados/services/materializacao.py:1942` · `app/chamados/services/materializacao.py:2410` · `app/chamados/juizes.py:1617` · `app/chamados/juizes.py:2008` · `app/chamados/services/vigia_fio.py:871` |
| Empresa, corte, fecho e Pauta | O cadastro escreve o corte. `trancar_periodo` escreve a tranca por empresa/mês/ano. `fechar` escreve **instante**, autor, motivo e resolução da disputa, e o Fio usa `fechada_em` para localizar a aberta. `recusa_do_fechamento` fica em memória. `medir` produz os PKs e `acoes`, `encerrar` conta `aplicadas`, e o escritor da Pauta grava âncora, destinatário, autor e texto. `app/colaboradores/views.py:549` · `app/ponto/services/fechamento.py:1713` · `app/chamados/models.py:2285` · `app/chamados/models.py:2334` · `app/chamados/services/fio.py:161` · `app/chamados/services/competencia_trancada.py:188` · `app/chamados/services/competencia_trancada.py:244` · `app/chamados/services/competencia_trancada.py:250` · `app/pautas/services.py:203` |

## 6–8. Escopo, folha e provas

- **Escopo.** No delta c36→c37, zero `except` novos, zero fallback novo e zero derivação nova do dia. `_tem_trabalho` decide se há trabalho para executar. C7 continua julgando a disputa e a guarda compartilhada decide se o ato automático deve esperar. No acumulado, o texto reutiliza a geometria, o D2 reutiliza a lâmpada, e a recusa usa savepoint com restauração da instância. A lavra estrita propaga pelo `except` existente. O `batida_id` opcional vem do objeto real de colisão. `app/chamados/services/competencia_trancada.py:192` · `app/chamados/models.py:2078` · `app/chamados/services/materializacao.py:2399` · `app/ponto/juiz_batida.py:125` · `app/chamados/models.py:3711` · `app/chamados/services/materializacao.py:1916` · `app/chamados/veredito_lavrado.py:276` · `app/ponto/registro_batida.py:158`
- **Folha.** O ramo de zero encerramentos da c37 escreve a Pauta, sem tocar números de folha. No acumulado há caminho indireto pela irmã preservada → Regularizar → batida → recálculo da competência do fato → `FechamentoMensal` → TXT. Fechar também pode retomar regularizações externas. No passivo, a exportada só chega à porta de regeneração após plantio efetivo. Nenhum valor, rubrica, TXT ou competência exportada alterada foi demonstrado no dado [nao verificado]. `app/chamados/services/competencia_trancada.py:245` · `app/chamados/services/fio.py:941` · `app/ponto/registro_batida.py:228` · `app/ponto/services/fechamento.py:2188` · `app/ponto/services/fechamento.py:1385` · `app/folha/export.py:825` · `app/chamados/signals.py:127` · `app/chamados/services/passivo_validado.py:528`
- **Mutante sobrevivente.** Em memória, acrescentei uma exclusão indevida só para a conversa pronta com dia civil **posterior ao fim da janela**. Os mesmos 20 testes passaram antes e depois. Na testemunha adicional, conversa de 26/11 com corte 26 e colisão de 28/10, o original deu `([], False)` em `medir`/`fechar` e o mutante deu `([21], True)`. O M16 cobre a conversa **anterior** à janela. Esta lacuna de prova já existia e o predicado da candidata preserva a conversa posterior. Há produtor pela data civil gravada na abertura. O mutante, se aplicado, retiraria o Regularizar, sem escrita direta de dinheiro ou exportada pela guarda. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:62` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:170` · `app/chamados/services/materializacao.py:2421` · `app/chamados/models.py:3341` · `app/chamados/services/fio.py:174`
- **Prova da base e dublês.** O BUG-PAR conserva a colisão real e o rollback da irmã, mas o terminal agora depende de `True` injetado na lâmpada. A Central semeia o terminal via `update`, portanto prova a leitura de legado. O A27 prova separadamente o S148 com lâmpada real. O RED da âncora adia a primeira tentativa com dublê e usa o POST real no plantio final. O anexo informa **739 testes passando e 16 mutantes falhando**. Conferi os blobs dos principais arquivos contra o diff e executei 20 testes em memória. A árvore Git da base, a reaplicação dos 16 patches e a execução local dos REDs Django ficam [nao verificado]. `app/chamados/tests/test_bug_par_projetado.py:297` · `app/chamados/tests/test_bug_par_projetado.py:954` · `app/chamados/tests/test_a27_recusa_com_dono.py:355` · `app/chamados/tests/test_a27_recusa_com_dono.py:691` · `app/chamados/tests/test_a27_recusa_com_dono.py:728` · `x_red_c37.txt:1` · `x_diff_c36_c37.patch:1`

## FILA

| Item | Origem, produtor e efeito direto |
|---|---|
| JSON `disputas_fechadas` | A base já contava disputas **tratadas**. A guarda acrescentou uma recusa alcançável pelos dois endpoints, e o RED confirma `1` com disputa aberta. O efeito direto é o recibo HTTP falso. O contador não grava folha nem exportada. `app/api/foto_recebida.py:104` · `app/api/foto_recebida.py:119` · `app/api/views.py:853` · `app/api/views_core.py:832` · `app/chamados/tests/test_cef_c1_sem_banco.py:311` |
| `remover_motivo` | A base já ignorava o booleano do fecho. Signals de escala e colaboradores chamam a porta. Ela grava motivos e contexto e pode devolver `fechada` com a disputa aberta. O defeito direto é esse recibo. Dinheiro ou exportada alterados por ele [nao verificado]. `app/chamados/models.py:2509` · `app/chamados/models.py:2518` · `app/escala/signals.py:174` · `app/colaboradores/signals.py:77` |
| Duas recusadas sem terminal | Nasceu no acumulado anterior à c37 e ficou expressamente em fila. Lote e passivo podem conservar validações após recusa. Com duas colisões a guarda pode conservar as duas prontas e segurar a disputa até plantio ou intervenção. A guarda só lê. Efeito financeiro, exportada alterada ou corrupção silenciosa [nao verificado]. `app/chamados/services/materializacao.py:2417` · `app/chamados/services/passivo_validado.py:648` · `app/chamados/tests/test_a27_recusa_com_dono.py:423` |
| Acervo fechado ou trancado | A base produzia `fato_ocupado` sem exigir a lâmpada. O Vigia atual mede esses terminais, e a supervisão corrige os elegíveis pela porta com trilha. Fechadas e trancadas ficam fora dessa porta. A medição só lê. Zero em produção, recuperação dos casos citados no aval e efeito na folha [nao verificado]. `app/chamados/models.py:3711` · `app/chamados/juizes.py:1997` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/vigia_fio.py:871` |
| Recálculo ao validar conversa | A base já passava `data_evento` bruto pela validação real. O recálculo pode mirar a competência do pedido enquanto o plantio usa a data declarada. Valor errado, mudança de exportada ou corrupção silenciosa [nao verificado]. `app/chamados/models.py:3341` · `app/chamados/services/validacao.py:829` · `app/chamados/services/materializacao.py:1794` · `app/ponto/services/fechamento.py:2188` |

## 12/12 20:15 · sessao 732a8a0b6ace · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: provar o dia gravado e certificar a inteira do mesmo hash | onde: app/ponto/tests/test_contract_no_batida_date.py:627

**O saldo da A32 bate.** O diff anexado altera um arquivo de teste. No registro, só a linha 287 muda. O mesmo sítio, ordinal `1`, passa de `J` para `P` e ganha uma justificativa sobre a carga civil. Contei **48 J, 14 do motor e 34 fora**, usando o parser da cópia. Ao restaurar em memória a linha anterior do anexo, contei **49 J, 14 do motor e 35 fora**. A ocorrência continua em B1 com contagem `1`. O diff anexado tem **zero alteração de produção**. A identidade Git e o pai da cópia são [nao verificado], pois a cópia veio sem `.git`. `x_diff_a32.patch:23` · `app/ponto/tests/test_contract_no_batida_date.py:287` · `app/ponto/tests/test_contract_no_batida_date.py:427` · `app/core/tests/test_medida_turno_do_par.py:285`

**A data civil é carga.** O pareador escreve `Turno.data_turno`. A janela de `par_completo` indexa as PKs por turno encerrado e devolve o primeiro dia em que as duas pertencem ao mesmo turno. Para o par das 05:40–05:45 em D+1, `varrer_pares_embutidos` usa a data civil para montar o intervalo de marcas, passa o D julgado como `ref` para `par_embutido_retratavel` e agrupa por D. A simulação lê esse `ref` nas duas chamadas à geometria, com e sem o par. `app/ponto/turnos.py:325` · `app/ponto/turnos.py:2164` · `app/ponto/turnos.py:2173` · `app/ponto/management/commands/detectar_par_relampago.py:178` · `app/ponto/management/commands/detectar_par_relampago.py:145`

O `handle` entrega D a `classificar_par_novo` nos dois ramos. O classificador lê D para consultar a competência entregue. Em `apply` com competência aberta, reconfirma o dia sob trava e só então chama `lavrar`. A lavra usa D para derivar a competência e gravar `data_ref` e `data_ini`. A lista lê `data_ref` como dia lavrado e publica o dia vivo em outro campo. `app/ponto/management/commands/detectar_par_relampago.py:245` · `app/ponto/management/commands/detectar_par_relampago.py:260` · `app/ponto/services/par_relampago_na_lista.py:236` · `app/ponto/services/par_relampago_na_lista.py:246` · `app/ponto/services/par_relampago_na_lista.py:250` · `app/ponto/services/par_relampago_na_lista.py:153` · `app/ponto/services/par_relampago_na_lista.py:371`

1. **BLOQUEIA — o selo morde na candidatura e na entrega ao classificador, mas deixa passar a lavra em D+1.** Em memória, fiz o classificador validar D e passar o dia civil da entrada a `lavrar`. O selo continuou verde. Também sobreviveram uma janela real que devolve D+1 e uma simulação real que troca `ref` por D+1. O teste injeta a janela, a carga e a seleção do relâmpago, força a simulação a aceitar e substitui o classificador inteiro. A cópia já tem testes pelo comando que exigem `data_ref == D` nos dois ramos. Falta evidência de que esses testes matam a troca na lavra no mesmo hash. É a condição explícita da seção 5. `x_contrato_laco_a31.md:66` · `app/ponto/tests/test_contract_no_batida_date.py:592` · `app/ponto/tests/test_contract_no_batida_date.py:618` · `app/ponto/tests/test_contract_no_batida_date.py:627` · `app/ponto/services/par_relampago_na_lista.py:254` · `app/ponto/tests/test_revisar_par_relampago.py:547` · `app/ponto/tests/test_revisar_par_relampago.py:576`

2. **BLOQUEIA — falta a evidência exigida para pousar.** O anexo relata **57 testes Django verdes** para o hash candidato. Nesta verificação, os quatro testes focados passaram em memória com `unittest.TestCase` no lugar de `SimpleTestCase`. A inteira do mesmo hash, o estado do comboio e eventual trava B3 seguem [nao verificado]. `x_red_recorte.txt:1` · `x_contrato_laco_a31.md:56` · `x_contrato_laco_a31.md:66` · `CLAUDE.md:146` [nao verificado]

**Mutantes.** Reproduzi o RED na base reconstituída pelo motivo certo, `J != P`. Os cinco mutantes falharam nas asserções esperadas: M1 no dia devolvido, M2 na presença da vizinha de D+2, M3 no controle de dia aberto, M4 na classe do sítio e M5 no argumento de classificação. As duas metades de M5 também falharam isoladamente. Falta matar a troca **depois** da validação, na chamada que grava. A troca dentro da janela real e a troca dentro da simulação completam a cobertura das fronteiras hoje substituídas. `app/ponto/tests/test_contract_no_batida_date.py:609` · `app/ponto/tests/test_contract_no_batida_date.py:610` · `app/ponto/tests/test_contract_no_batida_date.py:614` · `app/ponto/tests/test_contract_no_batida_date.py:627` · `app/ponto/tests/test_contract_no_batida_date.py:633` · `app/ponto/services/par_relampago_na_lista.py:254`

**Fila — a candidatura pode sair com dia antigo no código atual.** Reproduzi em memória o par das 05:40–05:45 com duas janelas: a leitura inicial atribuiu D+1 com a véspera diurna, e a releitura atribuiu D com a véspera noturna. Com a janela inicial, o `dry` aceitou a candidatura em D+1. O `apply` em competência aberta recusou com `o turno do par mudou`. Se a consulta pelo D+1 retorna competência entregue, o classificador encaminha antes da reconfirmação. Nos três casos houve zero lavras. É um caminho herdado que a janela fixa do selo não exercita. Incidência em produção [nao verificado]. `app/ponto/turnos.py:294` · `app/ponto/turnos.py:308` · `app/ponto/management/commands/detectar_par_relampago.py:240` · `app/ponto/management/commands/detectar_par_relampago.py:257` · `app/ponto/services/par_relampago_na_lista.py:246`

**Classes já reprovadas.** O diff anexado acrescenta zero juízes, escritores ou derivações em produção e zero alterações na ordem de trava. A trava existente segue empresa, colaborador, batidas. Dia civil, dia julgado e dia lavrado têm papéis identificáveis. **Fila para o relógio herdado:** a janela do juiz corta em `agora`, mas a busca do embutido omite `ate`. Uma aprovada posterior ao ato pode entrar na simulação. O efeito dessa marca sobre uma candidatura real é [nao verificado]. Selo sem mordida na lavra e pouso antes dos pré-requisitos são os dois bloqueios acima. `x_diff_a32.patch:23` · `app/ponto/services/par_relampago_na_lista.py:172` · `app/ponto/services/par_relampago_na_lista.py:343` · `app/ponto/turnos.py:2164` · `app/ponto/management/commands/detectar_par_relampago.py:170` · `app/ponto/management/commands/detectar_par_relampago.py:195`

**O commit diz a verdade sobre o saldo.** `Fatia: 1/?` deixa a mãe aberta e a célula declara `verde=False`. A linha LEI-AKITA tem os seis campos, o padrão consta do glossário e o RED indicado foi reproduzido. O `quem-mais-le` é parcial como censo do dia julgado. Também o leem a reconfirmação na lavra e a revisão do sinal. Fica na **fila** completar essa referência no relato. `x_diff_a32.patch:13` · `x_diff_a32.patch:19` · `CLAUDE.md:58` · `app/docs/GLOSSARIO.md:11` · `app/core/contratos_estruturais.py:225` · `app/ponto/services/par_relampago_na_lista.py:250` · `app/ponto/services/par_relampago_na_lista.py:328`

Na revisão, excedi a janela de leitura pedida em um trecho de 157 linhas dos testes de lavra. `app/ponto/tests/test_revisar_par_relampago.py:539` · `app/ponto/tests/test_revisar_par_relampago.py:695`

## 12/12 20:14 · sessao e1d4c4c60845 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: voltar ao chat para decidir o rito e o PRONTO, e reconferir o lote e as guardas antes de qualquer baixa | onde: x_aval.txt:1

## DIVERGENCIA DE MERITO

1. **Quem constrói a linha da skill.** A fatia de petrea foi aberta depois do 0950. Pela cláusula vigente na cópia, `.claude/` cabe ao Codex, com opus final completo e `APROVA-DIFF`. O BACKLOG registra a cláusula no ar às 16:20 e a mudança do wrapper ainda pendente. O 0950 antecipou a entrada da própria cláusula e manteve o rito antigo para obras já abertas. O aval das 20:10 manda o opus construir já. É preciso confirmar essa ordem como exceção pontual ao rito vigente ou seguir o pré-requisito do wrapper. O opus final e o `APROVA-DIFF` são devidos nas duas vias. (x_aval.txt:1, x_cortes.txt:682, CLAUDE.md:285–297, app/docs/BACKLOG.md:3306–3308)
2. **O universo do ato mudou.** A máquina aceita somente subconjuntos das 77 linhas do `seco_c6` e confere os alvos contra a identidade daquele inventário. O novo aval alcança excedentes de obras vivas e cópias de obras pousadas. Isso exige um inventário atual, vínculo e ordem de criação provados, e um novo lote fechado e publicado. O piso antigo de **10 cópias e 1 GiB** também precisa constar do aceite do novo ato. A máquina recusaria a republicação isolada da cópia que ficou, prevista no PROXIMO. (x_aval_1745.txt:1, x_aval.txt:1, x_ato.py:10–16,114–117, x_proximo.md:31, app/docs/RELATO.md:3828)
3. **A máquina ainda não prova todos os vetos do novo universo.** Ela reconfere identidade, limpeza, uso e ref, mas não lê o estado vigente da obra, os lançadores pendentes, as dependências de prova nem o lote publicado no RELATO. O `flock` cobre quem toma a mesma lease por inode. Para outros usuários do caminho, o contrato exige uma janela efetiva de exclusão. Há também leituras de `/proc` e retornos de Git e Docker que o trecho ignora. Uma leitura incompleta precisa deixar o item de fora quando impede provar desuso, limpeza ou identidade. (x_ato.py:18–23,29–105,108–133, x_laco_c6.md:32–34, bin/codex_admissao.py:219–221,265–268,295)
4. **O PRONTO é um teto absoluto no texto.** Com três cópias de uma obra viva, se a terceira mais nova estiver protegida, o veto manda conservá-la e o PRONTO continua pendente. Baixar uma das duas mais novas para fechar a conta sairia do critério do aval. A redação a decidir é se vetos registrados podem contar como exceção ao PRONTO. Até lá, registrar no RELATO o total real por obra, as duas preservadas por idade e cada excedente com caminho, SHA, ref ou estado dela, motivo, prova, dono e condição de rechecagem. (x_aval.txt:1, CLAUDE.md:37–38, x_laco_c6.md:33–35, app/docs/RELATO.md:3777)

## DIVERGENCIA DE REDACAO

- **“Uma cópia por obra”** vem da SIMPLIFICA de 22/11. O V3 substituiu o V2 e manteve registrada a suspensão do rito de *pousar a obra inteira com várias cópias*. O texto histórico registra a passagem a uma cópia por obra nesse rito. A referência do aval deve dizer isso. O teto de duas cópias físicas de obra viva vem do corte de 20:10. A árvore certificada continua sendo a que o pouso usa. (app/docs/CORTES.md:633,638, app/docs/LEIS.md:215–220, app/docs/LAPIDES.md:811,817, .claude/skills/raias-e-pouso/SKILL.md:41–45, x_aval.txt:1)
- **PROXIMO e ato anterior.** Às 18:02 o PROXIMO registrou a cura na origem como próxima fatia. O BACKLOG descreve a intenção anterior de retirar a cópia no fim da volta ou no pouso. O corte de 20:10 acrescenta o gatilho de criação e a regra das duas mais novas. O ato das 18:01 confirma a forma da baixa, com ref prévia e `git worktree remove` sem `--force`. Foram 36 de 37, 2,61 GiB, de 83G para 85G livres. Uma ficou por processo ilegível. (x_proximo.md:31, app/docs/BACKLOG.md:3306, app/docs/RELATO.md:3777–3778, x_aval.txt:1)
- **Referência ao 0950.** A comparação correta é com a entrada antecipada da cláusula no `CLAUDE.md`, com rito completo. A atribuição do construtor para esta fatia é a decisão de mérito do item 1. (x_cortes.txt:682, app/docs/RELATO.md:3905, CLAUDE.md:289–297)
- **Contagens do aval.** Identificar os números de 19:51 como os números citados no aval. A lista anexada tem 19 linhas no prefixo DIA, 13 em FOLHA e 12 em INTERVALO-ABAIXO, contra 18, 12 e 11 no aval. O motivo da diferença, os 62,6 GB, a taxa de +2,2 GB/h e a ocupação atual do dispositivo de prod estão [nao verificado]. (x_aval.txt:1, x_copias.txt:155–173,216–228,239–250)

## OBSERVACAO

**Linha proposta, condicionada à decisão de mérito.** Inserir no fim do item 1 de `raias-e-pouso`, após a linha 40 e antes de `4. SUITE UMA VEZ POR ARVORE`. No pouso, a baixa vem depois da última leitura da cópia e do deploy do item 5. A linha é conduta de worktree. A cerca, os contêineres e os dados de prod seguem as guardas da infra. Inventário proibido ou falho do Codex segue a via própria da `.recusa`. Em `LEASE_PERDIDA`, a cópia fica. (.claude/skills/raias-e-pouso/SKILL.md:36–50, .claude/skills/codex-e-agentes/SKILL.md:43–57, .claude/skills/infra-operacional/SKILL.md:14–17, CLAUDE.md:301–307)

> Ao criar `wt-*`, quem cria baixa no mesmo ato as cópias da obra além das duas mais novas e, após o pouso, baixa as da obra, sob lease exclusiva, com limpeza e desuso provados, insumos preservados e ref exata relida antes de `git worktree remove` sem `--force`. Registre cada veto no RELATO. [nao verificado]

**Selo.** Usar `bin/tests/test_claude_md_regras_preservadas.sh` e regravar `bin/tests/claude_md_linhas.ref` no mesmo commit pelo escritor `--escrever-linhas`. O texto proposto dispensa token novo em `claude_md_regras.ref`. O caso que morde, pela cobrança do MORDE 7, é retirar só a nova linha da skill com a `.ref` congelada. O juiz de linhas deve dar vermelho por linha sumida. Na prova operacional pelo seco existente, a terceira cópia limpa e livre entra no lote. A mesma cópia com lease tomada ou lançador pendente fica. O selo de texto prova preservação da linha. O seco prova a aplicação da regra ao caso. Ambos [nao verificado] nesta conferência. (bin/tests/test_claude_md_regras_preservadas.sh:116–150,196–206, x_ato.py:108–125, x_laco_c6.md:32–34)

**Prova e guardas por item**

| Ponto | A máquina já tem | Falta para o novo ato |
|---|---|---|
| Obra, idade e lote | Nome sem repetição e pertencente ao seco antigo, caminho canônico, dispositivo/inode, registro, repositório comum, HEAD, branch, `locked/prunable` e aninhamento. (x_ato.py:10–16,69–87) | Cruzar branch e `OBRA:` do commit com registro de criação ou lançamento que cite o caminho exato. Usar data completa do evento de criação para ordenar. Sufixo `HHMMSS`, `mtime` e data do commit são indícios. Confirmar vínculo, ordem, reabertura e todas as obras de um comboio. Reconferir sob exclusão o mesmo lote publicado, com bytes alocados por item. (bin/disjuntor.py:1500–1519,3203–3226, bin/rc_sem_colher.py:431–462, x_laco_c6.md:32–34, app/docs/RELATO.md:5198) |
| Processo, contêiner, lançador e lease | Sonda `argv`, `cwd`, `root`, `fd`, `maps`, montagens Docker inclusive de contêineres parados e `mountinfo` próprio. Toma `flock` exclusivo no apply e repete a sonda. (x_ato.py:29–68,119–125) | Conferir retornos e visibilidade de `/proc` e Docker, mounts ancestrais e namespaces relevantes. Conferir também lançadores, jobs enfileirados e receitas de retomada que citem o caminho, inclusive `--dir` e `lanca.sh`. Provar lease livre no seco e mantê-la sobre o mesmo inode até a retirada, em janela que exclua quem opera fora dela. (x_ato.py:36–67,119–125, x_laco_c6.md:32–34, .claude/skills/raias-e-pouso/SKILL.md:57–65) |
| Limpeza, ignorados e ref | Veta estados Git abertos, commits só no reflog fora do alcance protegido, status sujo e ignorados fora da exceção de `.pyc` regular em `__pycache__`. Veta ref conflitante, cria a ausente no SHA inteiro, relê antes da baixa, usa `git worktree remove` sem `--force` e confirma que caminho e registro sumiram. Emite resultado por item e mede espaço antes/depois. (x_ato.py:81–105,118–136) | Provar no mesmo inode que status, ignorados e reflog foram lidos integralmente e que a árvore permaneceu estável até a baixa. Tratar erro relevante como veto. Publicar o resultado no RELATO, inclusive baixa parcial e diferença entre bytes do lote e espaço efetivamente liberado. Ref ausente no seco pode ser criada no apply. A baixa exige a ref exata já relida. (x_ato.py:88–105,125–136, x_laco_c6.md:33–36) | [nao verificado]

O trecho raspado contém `[nome]=re.compile(...)` e `[nome].match(cm)`. Tomados literalmente, a atribuição tenta desempacotar um `re.Pattern` e a chamada tenta usar `.match` numa lista. A grafia do arquivo executável original está [nao verificado]. Isso precisa ser conferido antes de reaproveitar a máquina. (x_ato.py:17,55)

**Cópias antigas que servem de insumo.** A CRON deixou expressamente a wt do construtor c23 como prova. O registro posterior confirma o pouso, com o primeiro efeito ainda pendente. A FOLHA usou a `integra-173724` para merge staged, DIFF e inteira, e usou árvores separadas para recorte e DIFF da c90. O comboio `wt-comboio-0412-0350` carregava quatro obras e tinha inteira certificada para o pouso. O ABONO tem controles e mutantes em cópias que compartilham SHA. Compartilhar SHA não prova que os arquivos locais ou o papel de controle sejam dispensáveis. O uso atual desses caminhos está [nao verificado]. Conservar base, mutante, controle, inteira e prova relida pelo pouso até o leitor registrar consumo, cancelamento ou substituição com a prova preservada. (app/docs/RELATO.md:3970,3824,1386,3923,5198, x_copias.txt:22–42, .claude/skills/raias-e-pouso/SKILL.md:41–45,67–72)

**Contagem nominal da lista.** A coluna de baixa é a aplicação aritmética do corte dentro de cada grupo nominal, antes dos vetos. A classificação completa por obra, a ordem cronológica e a liberação efetiva por caminho estão [nao verificado]. (x_aval.txt:1, x_laco_c6.md:32–35)

| Grupo na lista | Cópias | Pela regra, se vínculo e guardas fecharem |
|---|---:|---|
| PAR, prefixo `wt-codex-par-pelo-turno-` | 26 | 24 candidatas e 2 reservadas. O RELATO também vincula `wt-par-sobre-main-1012-1951` à PAR. (x_copias.txt:291–316, app/docs/RELATO.md:1502) |
| DIA, prefixo `wt-codex-dia-da-batida-juiz-unico-` | 19 | 17 candidatas e 2 reservadas na leitura de obra viva do aval. O BACKLOG também registra pouso parcial. (x_copias.txt:155–173, app/docs/BACKLOG.md:1917, x_aval.txt:1) |
| FOLHA, prefixo `wt-codex-folha-online-defasagem-do-gravado-` | 13 | 11 candidatas e 2 reservadas, com retenção adicional para insumos. Há árvores de DIFF e sonda fora do prefixo a conferir. (x_copias.txt:216–228, app/docs/RELATO.md:1386,3881,3923,3972) |
| INTERVALO-ABAIXO-DO-MINIMO | 12 | 10 candidatas e 2 reservadas. As 5 linhas de INTERVALO-PRE-ASSINALADO pertencem a outro grupo. (x_copias.txt:239–255, app/docs/BACKLOG.md:2885,2930) |
| CRON-NAO-CABE, prefixo longo | 12 | As 12 entram na triagem de pousada. O pouso consta às 17:53, com efeito pendente. Há vínculos fora do prefixo e prova de construtor expressamente retida. (x_copias.txt:129–140, app/docs/RELATO.md:3824,3887,3956,3970) |
| LIMPEZA-3 e ABONO | 4 no prefixo da LIMPEZA-3 e 42 no grupo `wt-abono-c1*` | Na LIMPEZA-3, 2 candidatas e 2 reservadas se os quatro vínculos fecharem. No ABONO, o grupo contém bases, controles e mutantes. O corte por obra e as baixas ficam [nao verificado]. (x_copias.txt:1–42,271–274, app/docs/BACKLOG.md:3306) |

O único `FICA` nominal comprovado do ato anterior é `wt-codex-ramo2-heranca-vao-184823`, por processo ilegível. Para o novo ato, nenhuma baixa nominal está comprovada com o dado entregue. (app/docs/RELATO.md:3777, x_aval.txt:1)

## 12/12 20:13 · sessao 996d471081a1 · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: corrigir o censo e explicitar a regra do primeiro turno | onde: x_msg_nova.txt:16, x_msg_nova.txt:21

### 1. Bloqueio 1 do laudo v15

| Item | Veredito |
|---|---|
| Título, leitura física e tamanho da fatia | **Fechado.** O título fala da decisão pela cauda. O corpo descreve o `seek`, o `read()` até o fim observado, os bytes do append passando pela memória, a retenção de **até** 4 MiB com o offset correspondente e a exceção por leitura curta. O aval proíbe teto novo. A atribuição do teto anterior à v12 fica [nao verificado]. `x_msg_nova.txt:1,5–9` `bin/orcamento_contexto.py:65,99–108,153–161` `x_aval_corrigido.txt:3` |
| Agentes, trilha, guarda e B1 | **Fechado.** Prefixo fora da fatia ou falha ao obtê-la dá `None` e tentativa de aviso. Desde o byte zero, valem as regex, a ordem da primeira ocorrência e a deduplicação. A guarda consulta DIFF/apply primeiro. `None` deixa a guarda sem impedimento por agente e o B1 sem candidato a `TaskStop`. `x_msg_nova.txt:11–14` `bin/disjuntor.py:220–231,494–527` `bin/hook_stop_fila1.py:1275–1285,1715–1719` |
| Piso, `usage`, clear e semeadura | **Parcial.** Conferem os registros retidos, o último marco de compact retido, a exigência do byte zero para clear, a manutenção de `piso_pendente` com `None` e a semeadura integral. A frase do compact ainda permite ler `usage` positivo como filtro de seleção. A regra é **escolher o primeiro turno elegível após o marco e devolver `None` se a soma de `usage` desse turno for zero ou ausente**. A amostra põe um turno de 120.000 logo depois do turno zero e exige `None`. `x_msg_nova.txt:16–19` `bin/orcamento_contexto.py:297–299,314–330,345–410,501–505` `bin/hook_stop_fila1.py:1419–1426` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:67,149–159` |
| Censo da LEI-AKITA | **Parcial.** A nova linha recupera os escritores do orçamento e a maior parte dos leitores apontados no laudo. Ainda sobra `marco_de_clear` como leitor do transcript, e faltam consumidores comprovados da trilha e do estado. `x_msg_nova.txt:21` `bin/marco_de_clear.py:23–61` `bin/hook_stop_fila1.py:1246–1259,1316,1678` `bin/orcamento_contexto.py:506–508` |

### 2. Conferência do censo e das demais frases

| Trecho de `x_msg_nova.txt:21` | Conferência |
|---|---|
| `origem`, `testemunha` e leitores da cauda | **Conferem.** `le_cauda` e `linhas_da_cauda` servem `agentes_sem_entrega` e `_ler_cauda`. Os consumidores de agentes são `_guarda_clear` e `_disjuntor_contido` no B1. `_ler_cauda` serve `piso_do_ciclo`, chamado por `_orcamento_travado` via `_orcamento` nas duas bordas. `_ler_transcript` serve `semear_pisos`, que compartilha `_registros`, `_marcos_do_transcript` e `_primeiro_turno` com o piso. `bin/disjuntor.py:509–520,4310–4319,4359` `bin/orcamento_contexto.py:99–118,302–410,501–505` `bin/hook_stop_fila1.py:1282,1332,1422,1645–1654,1715–1719,1887` |
| `disjuntor.log` | **Conferem os nomes.** `trilha` é o escritor. `ler` e `_censo_24h` leem eventos selecionados para o ESTADO, acessível por `gerar_estado` e `disjuntor --linha`. `_prova_arquivo` consulta metadados no caminho usado pelo Stop e por `rc_sem_colher`. Os seis selos nomeados leem a trilha. O leitor explícito do novo `AVISO` de agentes é AGENTES-EM-FLUXO. `bin/disjuntor.py:220–231,4428–4436,4498,4502,4543–4547,4809–4811` `bin/gerar_estado.py:295–301` `bin/hook_stop_fila1.py:799–813,1018,1035,1908` `bin/rc_sem_colher.py:778` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:94,255–261` `bin/tests/test_disjuntor.sh:116–121` `bin/tests/test_b3_solta_sozinho.sh:34,141` `bin/tests/test_censo_antes_da_vaga.sh:249` `bin/tests/test_mao_unica.sh:174` `bin/tests/test_agente_no_modelo.sh:328` |
| Estado e trilha do orçamento | **Escritores corretos, leitores imprecisos e incompletos.** `_orc_salva` publica o JSON com `piso_pendente`. `_orc_trilha` grava `PISO` em `orcamento.log` após a publicação do estado. O valor do piso vai para `pisos.log`. `_orcamento_travado` lê o estado. `orcamento_contexto.ler` e `disjuntor.ler` leem `ultima_medida` e selecionam outros eventos da trilha. `_prova_arquivo` consulta metadados. Faltam `_orcamento` pelo mtime do estado, `_orc_recado_quebrado_ja_dado` pela cauda da trilha, as saídas CLI `--linha` e os selos que leem essas saídas em arquivo, incluindo ORÇAMENTO-CONTEXTO e DISJUNTOR, que conferem `PISO`. B3-SOLTA-SOZINHO também lê estado e trilha. `bin/hook_stop_fila1.py:799–813,1203–1259,1316,1365–1371,1419–1429,1678` `bin/orcamento_contexto.py:447–474,506–508` `bin/disjuntor.py:4428–4436,4471–4474,4809–4811` `bin/tests/test_orcamento_contexto.sh:128–130,182` `bin/tests/test_disjuntor.sh:156,165` `bin/tests/test_b3_solta_sozinho.sh:599–619` |
| Outros leitores do transcript | **Sobra `marco_de_clear`.** Ele lê o payload de `SessionStart` e o `ultimo_clear.json` anterior, e grava o novo marco externo. Conferem `medir_contexto`, `inicio_do_transcript`, `ultima_fala` e seus três consumidores nomeados, `_cache_do_dia`, `gerar_sessao` e o mtime no alarme. O diff preserva esses leitores. Escritor do JSONL real [nao verificado]. `bin/marco_de_clear.py:23–61` `bin/orcamento_contexto.py:132–161,198–211` `bin/disjuntor.py:2758–2800,3970–3975,4385–4416` `bin/gerar_sessao.py:33–55` `bin/alarme_sessao_ociosa.py:49–64` `x_diff_inteiro_v15.patch:1` |
| `pisos.log` | **Conferem os nomes.** `registrar_piso` escreve, chamado pelo hook e pela semeadura. `ultimo_piso` lê para `gatilho_tokens` e `disjuntor.ler`. `_prova_arquivo` consulta metadados. Como o censo também nomeia selos, falta o DISJUNTOR, que semeia e confere o conteúdo desse arquivo. `bin/orcamento_contexto.py:260–294,390–409` `bin/hook_stop_fila1.py:799–813,1422–1426` `bin/disjuntor.py:4491–4493` `bin/tests/test_disjuntor.sh:173–178` |
| `RED`, juízes, padrão e autoria | O caminho do selo existe e o laudo fornecido relata os RED contra base, v11 e v14. Os caminhos exatos dos recibos, a anterioridade do RED e o vínculo com o SHA ficam [nao verificado]. `juizes novos=0` e `padrao=n/a (instrumento)` conferem com o diff fornecido. A autoria do trailer fica [nao verificado]. `x_laudo_preverif_v15.md`, seção 7 `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2,75–99` `x_diff_inteiro_v15.patch:1` `CLAUDE.md:58–66` `x_msg_nova.txt:21,23` |

### 3. Selos

- **`LEI-AKITA` passa no predicado automático, por inspeção.** A linha tem um único `padrao=n/a (instrumento)` e os três caminhos do diff estão em `bin/`. O predicado julga o campo `padrao` e os caminhos. A validade do censo é exigida pela revisão de conteúdo, que segue parcial. `x_msg_nova.txt:21` `x_diff_inteiro_v15.patch:1` `bin/tests/test_lei_akita.sh:151–153,337–365,441–463` `CLAUDE.md:58–66`
- **`OBRA` passa na forma da porta de merge.** `HOOK-STOP-9G-1012-1335` coincide com o aval e é um único ID aceito pelo reconhecedor. A porta fica em `commit_msg.sh` e é chamada quando há `MERGE_HEAD`. O resultado do merge depende também do estado B3 e da árvore julgada [nao verificado]. `x_msg_nova.txt:3` `x_aval_corrigido.txt:2` `bin/commit_msg.sh:29–43` `bin/disjuntor.py:184–195,677–682,1517–1520,2218,2390–2419`
- **Execução.** `bash -n` passou nos dois scripts. A execução integral e a mensagem gravada no objeto Git ficam [nao verificado]. `bin/tests/test_lei_akita.sh:30–33,1029–1046` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:22–28`

## 12/12 20:12 · sessao 010ced6fae6e · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei a c36 em [app/r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-200327/app/r.md:1), com a matriz RED, o comando de teste e a mensagem de commit. [nao verificado]

- **D12.** O piso julga a soma das pausas explícitas do plantão integral mesmo com sete HPDs. O quadro mostra uma ocorrência por tipo. [Implementação](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-200327/app/escala/models.py:822)
- **D13.** O quadro do DP mostra o código e o motivo da semanal curta com CSV ilegível. O teste do wizard exige que o mesmo cadastro continue gravando. [Projeção](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-200327/app/relatorios/pendencias.py:138) [nao verificado]
- **D14.** O teste exige recusa para HPD sem pausa de 361 min e gravação aos 360 min. [Teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-200327/app/escala/tests/test_intervalo_piso_art71_cadastro.py:226) [nao verificado]

Os sete patches passaram em `git apply --check -p1`. N1 volta a exigir um dia sem HPD, N2 mede só a primeira pausa, N3 recusa o integral coberto sem pausa padrão, N4 omite o aviso da semanal curta, N5 lê o CSV na escrita curta, N6 deixa passar 361 min sem pausa e N7 duplica a ocorrência no quadro. [Mutantes e testes](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-200327/app/r.md:41) [nao verificado]

Suíte, REDs históricos, mortes dos mutantes, reaplicação dos 34 patches da c35 e certificação Code/Opus [nao verificado]. [nao verificado]

## 12/12 20:11 · sessao ad686ce35f3f · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: achado 2 | proximo: sondar o impacto do TIPO-NA-FONTE item 3 | onde: app/escala/models.py:1791

**1. Os quatro passos**

| Passo | Estado nesta cópia |
|---|---|
| 1. TIPO-NA-FONTE item 3 | **Falta.** `CelulaDia.ata` ainda é JSON anulável e `sobras_da_ata` lê chaves cruas, com `[]` para ausência de foto. O desenho pede tipo fechado, operações por estado, escritor `gravar_orfas` e dois selos. A ATELA entregou a leitura da lâmpada lavrada da ponta. O acessor tipado da ata continua pendente. `app/escala/models.py:1791` `app/escala/services/leitor_celula.py:247` `app/docs/BACKLOG.md:2105` `app/ponto/marcos.py:20` `app/ponto/marcos.py:32` |
| 2. Órfã com instante na fonte | **Absorvido pela RAZAO-DA-SOBRA.** `razao_da_sobra` produz `batida_id`, instante ISO, data, tipo e razão. O cartório inclui essas ocorrências em `razoes_orfas` na lavra. O leitor conserva a multiplicidade do legado e só vincula por minuto quando há uma ocorrência e uma candidata. `app/docs/BACKLOG.md:2233` `app/escala/orfa_classe.py:115` `app/ponto/services/cartorio.py:807` `app/escala/services/leitor_celula.py:278` |
| 3. LASTRO-FAIXA-SEM-DEFAULT | **Falta.** `faixa_de` ainda manda código fora do mapa para `atestado`. O desenho registrado pede faixa explícita para cada tipo ativo, recusa nomeada e contador `tipos_ativos_sem_faixa` em zero. `app/ponto/precedencia.py:52` `app/ponto/precedencia.py:76` `app/docs/BACKLOG.md:2243` |
| 4. Célula verde pelo selo | **Feito em `a0311aab1`.** A célula `chamado × um juiz por pergunta` está verde. A matriz registra a liberação da condição dos passos 1–3 com as listas de chamado em zero. O recorte `p4_c3` rodou 12 testes com o verde declarado, incluindo o R6. `app/core/contratos_estruturais.py:265` `app/docs/PROMPTS.md:3627` `app/docs/RELATO.md:1139` `app/docs/RELATO.md:1169` |

A baixa no BACKLOG corresponde ao pouso do passo 4. A ORDEM-VIVA ainda carrega a trava antiga da ATELA, cujo pouso em `effbd15e4` consta do registro e do anexo. A trava caiu. Os dois resíduos técnicos continuam visíveis no código. `app/docs/BACKLOG.md:2001` `app/docs/BACKLOG.md:2106` `app/docs/RELATO.md:1611` `app/escala/models.py:1791` `app/ponto/precedencia.py:79`

**2. O vermelho do 19/20**

É **`turno/marcos × um juiz por pergunta`**, da **DIA-DA-BATIDA-JUIZ-UNICO**. `PENDENTES_TURNO` está vazio. O que segura o vermelho é `DIVIDA_DIA_DA_BATIDA`, com **49 sítios `J`** no registro desta cópia, 14 no motor e 35 nos demais arquivos. O selo exige vermelho enquanto houver dívida. `app/core/contratos_estruturais.py:225` `app/core/juizes.py:417` `app/ponto/tests/test_contract_no_batida_date.py:330` `app/ponto/tests/test_contract_no_batida_date.py:446` `app/ponto/tests/test_contract_no_batida_date.py:572` `app/docs/BACKLOG.md:1917`

**3. ENTRADA-DE-OBRA**

- **Já faz?** A lavra já tem identidade e instante por ocorrência. Faltam o contrato de leitura fechado e a recusa de faixa desconhecida. No catálogo estático, **8 dos 17 códigos** usam o default de faixa. Isso mede código, e os tipos ativos reais são **[nao verificado]**. `app/escala/orfa_classe.py:115` `app/escala/services/leitor_celula.py:247` `app/ponto/catalogo/ausencias.py:87` `app/ponto/catalogo/ausencias.py:240` `app/ponto/precedencia.py:52`
- **Quanto afeta?** Colaboradores, dias e dinheiro já exportado afetados são **[nao verificado]**. A sonda do **TIPO** deve contar por empresa, competência e colaborador-dia as atas ausentes, vazias, parciais, descasadas e órfãs sem PK ou instante, incluindo minutos ambíguos. Deve comparar a resposta de cada leitor. A sonda do **LASTRO** deve cruzar o catálogo ativo e os códigos gravados em `Ausencia` com o mapa, reproduzir o caso registrado `#5356` e comparar, em sombra somente leitura, precedência, retenção, DiaPago e TXT por rubrica. O corte de menos de 10 colaboradores e zero dinheiro errado exportado depende dessa medida. `CLAUDE.md:225` `app/ponto/services/cartorio.py:813` `app/ponto/catalogo/ausencias.py:240` `app/docs/BACKLOG.md:2104` `app/ponto/services/diff_frota.py:45` `app/docs/LEIS.md:159`
- **Cabe na origem?** Sim. O TIPO cabe na montagem e na leitura da ata, pela lavra existente. Para a FAIXA, validar criação e ativação na porta `gravar_tipo_ausencia` cobre o cadastro novo. `faixa_de` é a origem para tratar o código desconhecido que já chega ao julgamento. Se a sonda reduzir o impacto a cadastro, aplica-se a saída simples da PARADA 3. `app/ponto/services/cartorio.py:763` `app/ponto/portas/celula.py:1203` `app/ponto/services/ausencia.py:1761` `app/ponto/views_tipos_ausencia.py:80` `app/ponto/precedencia.py:381` `CLAUDE.md:225`

**Censo estático dos caminhos relevantes**

- **Ata, escritores.** `escala/utils.py` monta as razões na grade e também fabrica uma ata em memória para o pareador. `cartorio.py::ata_do_dia` monta a foto com `orfas`, `n_orfas` e `razoes_orfas`. `lavrar_veredito` persiste pela porta da célula. `carimbar_precedencia` escreve a chave vizinha no mesmo JSON. `app/escala/utils.py:1053` `app/escala/utils.py:2037` `app/ponto/services/cartorio.py:777` `app/ponto/services/cartorio.py:809` `app/ponto/services/cartorio.py:2183` `app/ponto/portas/celula.py:1282` `app/ponto/portas/celula.py:1398`
- **Ata, leitores.** A projeção compartilhada atende grade, calendário, espelho, fechamento e cartão. Há leituras cruas em cartório, juiz da batida, juiz de chamado, materialização, cluster, esmeril, vigia e tripwire. O supra-juiz também examina `razoes_orfas`. Total exaustivo **[nao verificado]**. O instrumento oficial retornou `rc=2` porque ainda declara `_orfas_da_ata`, enquanto a função presente é `sobras_da_ata`. `app/escala/services/leitor_celula.py:546` `app/colaboradores/services/calendario.py:458` `app/ponto/services/espelho.py:508` `app/ponto/services/fechamento.py:609` `app/relatorios/cartao_pela_celula.py:281` `app/ponto/services/cartorio.py:1227` `app/ponto/juiz_batida.py:236` `app/chamados/juizes.py:580` `app/chamados/services/materializacao.py:472` `app/ponto/services/cluster_espurio.py:31` `app/ponto/services/esmeril_espelho.py:132` `app/ponto/services/vigia_pareador_celula.py:76` `app/ponto/management/commands/tripwire_celulas.py:266` `app/ponto/supra_juiz.py:572` `bin/leitores_de_chave.py:78` `bin/leitores_de_chave.py:824` `app/escala/services/leitor_celula.py:247`
- **Faixa.** Os quatro acessos diretos de `faixa_de` estão na própria precedência, no rótulo, na seleção do fato vencedor e em dois pontos do veto. O catálogo ativo vem de `TipoAusencia`. A UI chama `gravar_tipo_ausencia` para gravá-lo. Os efeitos chegam ao cartório, espelho, calendário e folha pelo juiz de fatos do dia ou período. `app/ponto/precedencia.py:103` `app/ponto/precedencia.py:381` `app/ponto/precedencia.py:497` `app/ponto/precedencia.py:518` `app/ponto/catalogo/ausencias.py:249` `app/ponto/views_tipos_ausencia.py:82` `app/ponto/services/cartorio.py:2384` `app/ponto/services/espelho.py:650` `app/colaboradores/services/calendario.py:648` `app/folha/services/sem_furo.py:28`

**REDs e arquivos em voo**

- **TIPO.** RED pela porta real para distinguir ata ausente, lavrada vazia e legado incompleto. Cobrir duas órfãs no mesmo minuto e saída após meia-noite. Os dois selos devem morder acesso cru e escrita fora da porta, com mutantes que reintroduzam `or []` e escrita direta. O teste novo deve falhar pela asserção prevista na base, passar na cura e matar o mutante. A execução desses REDs é **[nao verificado]**. `app/docs/BACKLOG.md:2105` `app/escala/tests/test_razao_sobra_fonte.py:101` `app/escala/tests/test_razao_sobra_fonte.py:113` `app/escala/tests/test_razao_sobra_fonte.py:132` `app/docs/PROMPTS.md:3225`
- **LASTRO.** REDs do `#5356` e do tipo fantasma pela porta real, com recusa nomeada, controle de tipo mapeado e catálogo ativo integralmente coberto. Mutante que repõe o default `atestado`. A execução é **[nao verificado]**. `app/docs/BACKLOG.md:2104` `app/docs/BACKLOG.md:2243` `app/ponto/precedencia.py:76` `app/docs/PROMPTS.md:3225`
- **Motor e raias.** O recorte de origem pode ter zero edição direta no motor. O motor consome `periodos_do_dia`, então entra na prova de paridade. As sobreposições documentadas a conferir são `leitor_celula.py` com **PAR**, `fechamento.py` com **INTERVALO** se a migração alcançar esse leitor, `portas/celula.py` e `folha/export.py` com **FOLHA**, `chamados/juizes.py` e `materializacao.py` com **SAIDA**, e `cartorio.py` com **DIA**. O diff atual das cópias em voo é **[nao verificado]**. A regra compara arquivo por arquivo. `CLAUDE.md:119` `app/ponto/motor_calculo_v2.py:664` `app/docs/RELATO.md:2456` `app/docs/RELATO.md:1553` `app/docs/RELATO.md:2255` `app/docs/RELATO.md:3874` `app/docs/RELATO.md:1536` `app/docs/RELATO.md:3649` `app/docs/RELATO.md:3735` `.claude/skills/raias-e-pouso/SKILL.md:36`

**4. Fechamento** — O texto de fechamento integral fica pendente pelos passos 1 e 3. O fechamento do passo 4 já consta da linha. `app/docs/BACKLOG.md:2106` `app/escala/models.py:1791` `app/ponto/precedencia.py:79`

**5. Perguntas de lei: 0.** O desenho do tipo fechado e a recusa de faixa já estão registrados. A9 foi respondida pela L-133 e pertence à DIA. O próximo passo que abre é a sonda da ENTRADA-DE-OBRA. `app/docs/BACKLOG.md:2105` `app/docs/BACKLOG.md:2243` `app/docs/LEIS.md:156` `CLAUDE.md:225`

## 12/12 20:10 · sessao c2561b8a389b · PETREA-CODEX-1212-0945 · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 12/12 20:08 · sessao eff3d1b61af2 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

O sítio de `varrer_pares_embutidos` passou de J para P, com delta de produção zero. A dívida caiu de **49 para 48 J**, sendo 14 no motor e 34 fora. A célula continua exigindo vermelho e a obra-mãe segue aberta. [Registro](/home/ronald/wt-codex-dia-da-batida-juiz-unico-200327/app/ponto/tests/test_contract_no_batida_date.py:287) · [Selo da célula](/home/ronald/wt-codex-dia-da-batida-juiz-unico-200327/app/ponto/tests/test_contract_no_batida_date.py:636) [nao verificado]

Com `unittest.TestCase` em memória, o selo novo falhou na base com `'J' != 'P'` e passou na cópia alterada. Os cinco patches passaram individualmente no `git apply --check -p1` e fizeram o selo falhar nas asserções previstas. [Prova RED-CERTO](/home/ronald/wt-codex-dia-da-batida-juiz-unico-200327/app/r.md:11) [nao verificado]

- **M1** candidata em D+1. Falha na igualdade que exige `[(DIA, par)]`. `app/ponto/tests/test_contract_no_batida_date.py:609`
- **M2** ancora o recorte em `dia_turno`. Falha na chamada da simulação que exige a marca vizinha na carga. `app/ponto/tests/test_contract_no_batida_date.py:610`
- **M3** candidata pelo dia civil quando `par_completo` devolve `None`. Falha na igualdade que exige lista vazia com a janela aberta. `app/ponto/tests/test_contract_no_batida_date.py:614`
- **M4** restaura J no registro. Falha na igualdade que exige `ALLOWLIST[sitio][0] == 'P'`. `app/ponto/tests/test_contract_no_batida_date.py:633`
- **M5** entrega D+1 ao classificador. Falha na comparação de `classificar.call_args_list`, que exige D nos dois ramos. `app/ponto/tests/test_contract_no_batida_date.py:627`

O comando com os labels e a mensagem de commit estão no [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-200327/app/r.md:25). Execução via Django, suíte inteira e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 12/12 20:05 · sessao bf20a9a589f1 · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: completar o censo da LEI-AKITA e corrigir a descrição da leitura no commit | onde: CLAUDE.md:59, bin/orcamento_contexto.py:104

## 1. Bloqueios da v14

- **BLOQUEIO 1 — texto e censo. Parcial.** A docstring de agentes agora promete a **tentativa** de gravar o aviso e delimita o efeito de `None` à guarda por agente e ao candidato B1. A de `_ler_cauda` agora deixa a decisão com o chamador. C confirma os efeitos sobre guarda e B1. F confirma a escrita na trilha da amostra. `compact_dentro=120000` confirma que descartar a primeira linha ainda pode deixar prova suficiente. O censo passou a incluir `_prova_arquivo`, mas o commit ainda omite consumidores do estado e da trilha do orçamento e descreve a fatia como se ela limitasse o pedido de leitura. O produtor da omissão é a mensagem v15. O dano é certificar um limite físico inexistente e deixar consumidores do piso fora da revisão. `x_laudo_preverif_v14.md:3–13` `x_msg_commit.txt:1–19` `bin/disjuntor.py:220–231,494–527` `bin/orcamento_contexto.py:99–108,320–330` `bin/hook_stop_fila1.py:795–813,1275–1285` `x_green.txt:4–6`
- **Bloqueio 2 — teto de `2N`. Fechado.** A v15 faz `read()` sem tamanho, como `medir_contexto`, e elimina a recusa de bloco cheio. A condição de leitura curta continua. O mesmo append de `cresce_alem` dá `OSError` na v14 e entrega bytes e offset corretos na v15. A v15 removeu o teto que gerava a recusa. `x_aval_corrigido.txt:3` `bin/orcamento_contexto.py:99–108,153–161` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:250–253` `x_red_contra_v14.txt:6–10` `x_green.txt:6`

## 2. Respostas que mudam da v14 para a v15

| Corrida | Mudança e efeito |
|---|---|
| Após o seek, o `read` alcança menos de `2N` e completa o trecho observado no `tell` | Com os mesmos bytes, agentes e piso dão as mesmas respostas. Os appends pequenos completam o ID e o segundo marco. Ao cruzar `N`, o recorte passa a impedir a decisão nas três amostras correspondentes. `x_delta_v14_v15.patch` `bin/orcamento_contexto.py:99–108` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:233–249` `x_red_contra_v14.txt:6` `x_green.txt:6` |
| Append deixa `2N` ou mais bytes após o seek, inclusive EOF exato em `2N` | Na v14, o helper recusava. Na v15, devolve a última janela e o offset positivo. **Agentes continua `None`**, agora com aviso de prefixo fora. **Clear continua `None`. Compact pode passar de `None` para um piso positivo**, se o último marco válido e o primeiro turno elegível com soma positiva ficaram na fatia. Esse resultado atende ao contrato da cauda. F prova o helper e agentes nessa corrida. Um compact positivo com esse volume de append fica [nao verificado] por execução. `x_aval_corrigido.txt:5–6` `x_laudo_preverif_v14.md:13` `bin/disjuntor.py:509–519` `bin/orcamento_contexto.py:99–108,333–387` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:250–265` |
| Truncamento deixa menos bytes que `tam − ini` | O helper continua lançando `OSError`, inclusive com seek positivo. Agentes e piso continuam devolvendo `None`. O aviso de agentes passa a dizer `read curto`, com bytes lidos, início e tamanho observado. `bin/orcamento_contexto.py:99–106,375–387` `bin/disjuntor.py:509–515` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:265–280` `x_red_contra_v14.txt:6` `x_green.txt:6` |

**FILA — memória durante append.** A v15 reabre em relação à v14 a alocação sem limite físico nessa corrida. O append de F prova o produtor em amostra, e o código guarda todos os bytes alcançados em `cru` antes de cortar. Um append grande pode aumentar o pico ou causar falha de leitura, com perda de resposta. A base já lia o arquivo integralmente e o padrão exigido também lê até EOF. O recibo A mede o arquivo grande estável. Volume de append real, RSS nessa corrida e efeito no Stop [nao verificado]. `x_diff_inteiro_v15.patch:1` `x_aval_corrigido.txt:3` `bin/orcamento_contexto.py:99–108,153–161` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–108,221–226,250–253` `x_green.txt:1–2`

**FILA — troca de ciclo entre as leituras.** O hook lê o marco externo e depois pede ao transcript o último compact por origem. Um compact novo entre as duas leituras pode fornecer o piso de outro ciclo para a referência que o hook já tinha lido. A base já fazia essa seleção. A recusa da v14 só impedia essa resposta quando a leitura enchia `2N`. O escritor do marco existe na cópia. A ocorrência dessa sobreposição em produção [nao verificado]. `bin/marco_de_clear.py:2–8` `bin/hook_stop_fila1.py:1381–1382,1411–1426` `bin/orcamento_contexto.py:333–342,375–387` `x_diff_inteiro_v15.patch:1`

## 3. Docstrings, cabeçalho e mensagem

| Trecho | Veredito |
|---|---|
| `agentes_sem_entrega`, frases de retorno, recorte e trilha | **Verdadeiras.** Os IDs vêm das marcas que as regex reconhecem. Recorte e falha ao obter a fatia dão `None` e tentam gravar o motivo. `bin/disjuntor.py:220–231,494–527` |
| `agentes_sem_entrega`, frases sobre texto integral, ordem, dedup e `[]` | **Verdadeiras.** “Nenhum ID corresponder” significa nenhum ID sobrevivente ao filtro de fim. `bin/disjuntor.py:501–503,520–527` |
| `agentes_sem_entrega`, frases sobre guarda, B1 e DIFF/apply | **Verdadeiras.** A guarda consulta DIFF/apply primeiro. O consumidor B1 converte `None` em conjunto vazio. `bin/hook_stop_fila1.py:1275–1285,1715–1719` |
| `_ler_cauda`, frases sobre tupla, offset, descarte, ordem e decisão | **Verdadeiras.** Em caso de sucesso, entrega os dicionários em ordem e o indicador de offset positivo. O descarte ocorre mesmo se a primeira linha estiver inteira. O chamador decide se há prova. `bin/orcamento_contexto.py:111–118,302–330,375–387` |
| Demais docstrings alteradas | **Verdadeiras no domínio descrito.** `le_cauda` descreve a fatia de até `nbytes`, o fim observado, a recusa por comprimento e a possibilidade de aceitar uma reescrita longa o suficiente. `linhas_da_cauda` descreve a normalização e a última entrada quando retida. `_ler_transcript` descreve a leitura integral usada pelo CLI. `piso_do_ciclo` descreve o último compact válido retido, o primeiro `/clear` reconhecido entre os 15 primeiros dicionários ou o início, os casos de `None`, o tratamento de JSON e a pendência. `bin/orcamento_contexto.py:84–118,297–387,390–410,496–505` `bin/hook_stop_fila1.py:1419–1426` |
| Cabeçalho, identificação, saídas explícitas e chamadas | **Verdadeiras.** O código tem as saídas controladas descritas e os dois leitores compartilham a janela de 4 MiB. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:1–30,284–285` `bin/disjuntor.py:509–512` `bin/orcamento_contexto.py:65,320–330` `bin/hook_stop_fila1.py:1280–1285,1419–1426,1645–1654,1715–1719,1885–1887` |
| Cabeçalho A e B | **Verdadeiras.** A subtrai dois picos de RSS por chamada e checa `49152 KiB` antes de `None` e do aviso em agentes. B exige só `a2222222`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–120` |
| Cabeçalho C | **Verdadeiro para as amostras.** O teste fixa o candidato `a2222222` e B3. A asserção do caso grande verifica a ausência de `TaskStop a2222222` no primeiro recado B1. A exclusão de **todo** candidato decorre do código do consumidor. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:122–140` `bin/hook_stop_fila1.py:1715–1719` |
| Cabeçalho D, E e F | **Verdadeiros como descrição do código e das amostras.** D mede o retorno, e o chamador prova que `None` mantém a pendência. E chama `semear_pisos` diretamente. F cobre bytes, offset, leitura curta e os dois avisos descritos. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159,185–281` `bin/hook_stop_fila1.py:1419–1426` |
| Commit, título, obra e parágrafo da leitura | Obra e janela compartilhada **verdadeiras**. Título **impreciso** sobre a leitura física. O corpo descreve corretamente o seek, o `read()` e a retirada de `2N`. “Ficam os últimos 4 MiB lidos” é **impreciso** para append que ainda deixa menos de 4 MiB. “Até 4 MiB, após ler até o fim observado” corresponde ao código. `x_msg_commit.txt:1–8` `x_aval_corrigido.txt:3` `bin/orcamento_contexto.py:65,99–108,153–161` |
| Commit, parágrafos de agentes e piso | Em geral **verdadeiros**. “Compact usa o último marco retido e o primeiro turno elegível posterior” é **impreciso como condição suficiente**. Esse turno precisa ter soma positiva de `usage`. A asserção `compact_sem_usage=None` prova a diferença. Autoria do trailer e vínculo do texto ao objeto Git [nao verificado]. `x_msg_commit.txt:10–21` `bin/disjuntor.py:509–527` `bin/orcamento_contexto.py:345–387,496–505` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:67,148–159` |

## 4. Mordida do selo e mutantes sobreviventes

| Caso novo ou reforçado | O que morde |
|---|---|
| `sem_quebra_no_fim` | Exige uma ocorrência de cada ID, na ordem `a2222222,a1111111`. M9 morre. Fecha a lacuna de ordenação da v14. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:194–199,276–281` `x_mutantes.txt:9` |
| `cresce_alem` | Exige os bytes exatos e o offset após ler mais de `2N`. Derruba a v14 e M2, M5, M6 e M11. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:250–253,279–281` `x_red_contra_v14.txt:7` `x_mutantes.txt:2,5–6,11` |
| `prefixo_fora` | Exige `None` e um aviso novo com o tamanho observado e a janela. A v14 já dava `None`, com outro motivo. Derruba M2, M5, M6 e M11. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:254–264,279–281` `x_red_contra_v14.txt:6–8` `x_mutantes.txt:2,5–6,11` |
| `curto_recortado` | Exige `OSError` do helper. O seek inicial é 18 e ficam só 2 bytes disponíveis a partir dele depois do truncate. A v14 já passa. M3 e M4 morrem. Fecha a lacuna de seek positivo da v14. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:227–229,239–246,265,279–281` `x_red_contra_v14.txt:6` `x_mutantes.txt:3–4` |
| `truncado`, com aviso atualizado | Exige `None`, exatamente um `AVISO` novo e o motivo com os três números. Derruba a v14 no texto do aviso e M3, M7 e M8. `piso_truncado` segue exigindo `None` e também derruba M3. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:254–272,279–281` `x_red_contra_v14.txt:6–9` `x_mutantes.txt:3,7–8` |

**O dublê de F preserva o caminho de produção dos leitores.** Ele altera somente o arquivo do caso, delega `tell`, `seek`, `read` e iteração ao arquivo real e deixa a trilha na porta real. C chama os consumidores reais com B3 e o candidato B1 fixados. D/E chama piso e semeadura diretamente, sem exercitar a gravação de `piso_pendente`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:122–159,200–229,254–272` `bin/disjuntor.py:214–231`

**FILA — dois mutantes sobrevivem por inspeção.** Trocar `read()` por `read(3 * nbytes)` passa pelos apêndices do selo, pois o maior bloco exercitado é `2N + len(um_so)`, menor que `3N`. Um append além de `3N` faria o mutante calcular a fatia a partir de um fim prematuro, podendo medir o compact errado. Essa lacuna acompanha a nova promessa de ler até EOF. Já consumir `piso_pendente` mesmo com `None` também sobreviveria, pois nenhum caso de piso chama `_orcamento_travado`. Essa lacuna já existia. O produtor seria uma leitura inicial sem turno elegível, e o dano seria perder a tentativa seguinte no mesmo ciclo. Execução desses dois mutantes [nao verificado]. `bin/orcamento_contexto.py:99–108,375–387` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:122–159,233–281` `bin/hook_stop_fila1.py:1419–1426`

## 5. Arquivo que cabe inteiro frente à base

- **Estável, com leitura concluída.** A normalização recompõe para agentes o mesmo texto sobre o qual rodavam as regex. Para piso, o separador de linha retirado é whitespace do JSON e os dicionários seguem na mesma ordem. Os recibos coincidem em LF, CRLF, CR, JSON aberto, arquivo vazio, ordem e dedup. O diff acrescenta alocações de bytes, texto e lista de linhas. Um arquivo denso em linhas curtas pode pressionar mais a memória mesmo dentro de `N`. Diferença de resposta por essa pressão [nao verificado]. `x_diff_inteiro_v15.patch:1` `bin/disjuntor.py:520–527` `bin/orcamento_contexto.py:99–118,302–330` `x_red_contra_base.txt:13` `x_green.txt:6`
- **Truncamento ainda abaixo de `N`.** A base responde `a1111111` e piso `5` após sumirem, respectivamente, a entrega e o segundo compact. A v15 responde `None` nos dois. Nesses exemplos a base oferece uma decisão mais fraca. Se o truncamento remover só whitespace final, a base pode conservar uma resposta útil que a v15 recusa. A recusa já existia na v14. O produtor do selo é `os.truncate`, e o custo é a perda conservadora de resposta. Truncamento real [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:227–229,265–272` `bin/orcamento_contexto.py:99–108` `x_red_contra_base.txt:13` `x_red_contra_v14.txt:6` `x_green.txt:6`
- **Cabia no `tell` e cruzou `N` com append.** A base vê o prefixo e devolve `a2222222` ou piso clear `9` nas amostras. A v15 devolve `None`. A base dá mais informação nesse caso sintético. O recorte com perda de disponibilidade é o comportamento pedido pelo aval e já estava na v14. `x_aval_corrigido.txt:5–6` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:238–249` `x_red_contra_base.txt:13–16` `x_red_contra_v14.txt:6` `x_green.txt:6`

## 6. Aval corrigido, linha por linha

| Linha | Entrega |
|---|---|
| 1. Rito do aval | **Parcial.** O texto fornecido trata ordem e escopo como hipótese, conforme o rito. Conferência e registro no RELATO [nao verificado]. `x_aval_corrigido.txt:1` `CLAUDE.md:196–218` |
| 2. Obra, substituição e pouso próprio | **Parcial.** Obra identificada. O 1615 retira o 1540 e mantém a ordem do 1032. Aplicação da ordem viva e pouso próprio [nao verificado]. `x_aval_corrigido.txt:2` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2` |
| 3. MANTIDO | **Entregue no diff.** Dois caminhos de cauda, janela existente, seek seguido de leitura até EOF e três arquivos no escopo. Equivalência histórica à v6, composição do pouso, trava livre e deploy `--sem-migrate` [nao verificado]. `x_aval_corrigido.txt:3,8` `x_diff_inteiro_v15.patch:1` `bin/orcamento_contexto.py:65,99–108,153–161` `bin/deploy.sh:31,64` |
| 4. Corrigido 1 | **Parcial.** Recibo do selo ajustado verde e pré-verificação entregue. Host, inteira na pista3 no SHA de pouso, opus final, `APROVA-DIFF`, RSS real e registro no RELATO [nao verificado]. Os resultados externos de host e suite ficam fora da contagem deste laudo. `x_aval_corrigido.txt:4` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` `x_green.txt:1–8` `CLAUDE.md:285–294` | [nao verificado]
| 5. Corrigido 2 | **Entregue.** Recorte devolve `None` e tenta gravar o motivo pela porta existente. A fatia integral conserva regex, ordem, dedup e `[]`. `x_aval_corrigido.txt:5` `bin/disjuntor.py:220–231,509–527` `x_green.txt:3–6` |
| 6. Corrigido 3 | **Entregue.** Cauda no hook, `None` quando falta prova, pendência conservada nessa resposta e semeadura integral. `x_aval_corrigido.txt:6` `bin/orcamento_contexto.py:314–330,345–410,496–505` `bin/hook_stop_fila1.py:1419–1426` `x_green.txt:5` |
| 7. Corrigido 4 | **Entregue nos recibos.** A checa RSS antes da semântica. Base → v15, em acréscimo de pico, agentes `152448 → 4096 KiB` e piso `79616 → 13184 KiB`. B exige só `a2222222`. Proveniência histórica em `a78af99f9` [nao verificado]. `x_aval_corrigido.txt:7` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–120` `x_red_contra_base.txt:1–7` `x_green.txt:1–3` |
| 8. Arquivos | **Entregue no diff fornecido.** Os três caminhos previstos são os três que aparecem no diff. `x_aval_corrigido.txt:8` `x_diff_inteiro_v15.patch:1` |
| 9. Commit | **Parcial.** Os seis campos estão presentes, e o censo segue incompleto. `x_aval_corrigido.txt:9` `x_msg_commit.txt:19` `CLAUDE.md:58–66` | [nao verificado]

**Mecanismos.** Zero segundo juiz, fallback novo, `except` adicional ou cursor persistido novo. O diff compartilha o I/O e o parser, valida tamanho, recusa clear recortado e reaproveita o `except` de agentes para o aviso. O `-1` de clear e o tratamento por linha de JSON já existiam. `x_diff_inteiro_v15.patch:1` `bin/disjuntor.py:509–527` `bin/orcamento_contexto.py:99–118,302–387`

## 7. LEI-AKITA

**Completa na forma, parcial no conteúdo.** `origem`, `juizes novos=0` e `padrao=n/a (instrumento)` conferem. `testemunha` precisa de **até** `_CAUDA_BYTES` e da condição de leitura aceita. `RED` tem recibos de 16 falhas contra a base, 7 contra v11 e 3 contra v14. O GREEN dá `rc=0` e M1–M11 dão `rc=2`. O script pega a base por `merge-base HEAD main` e o GREEN da cópia de trabalho. A identidade dos objetos, a anterioridade histórica do RED e o vínculo dos recibos ao SHA pedido ficam [nao verificado]. `x_msg_commit.txt:19` `x_prova.sh:1–13` `x_red_contra_base.txt:23–24` `x_red_contra_v11.txt:13–14` `x_red_contra_v14.txt:10–11` `x_green.txt:7–8` `x_mutantes.txt:1–11` `bin/tests/test_lei_akita.sh:151–153,337–351`

**O que falta no censo do bloqueio 1.** O commit acertou os leitores diretos dos avisos de agentes, inclusive `_prova_arquivo` por metadados. Ficaram de fora `_orc_salva` e `_orc_trilha`, produtores do estado e do evento `PISO`, e os leitores correspondentes no hook, em `orcamento_contexto.ler`, `disjuntor.ler`, `gerar_estado` e `_prova_arquivo`. O censo do mesmo insumo também precisa localizar `medir_contexto`, `inicio_do_transcript`, `ultima_fala`, o cache diário, `gerar_sessao` e a consulta de mtime do alarme. Esses produtores e leitores já existiam. A omissão é do texto entregue e deixa sem exame onde um piso medido ou pendente repercute. O escritor do JSONL real [nao verificado]. `x_msg_commit.txt:19` `bin/hook_stop_fila1.py:795–813,1203–1259,1365–1371,1419–1426` `bin/orcamento_contexto.py:132–161,198–211,416–435,447–469` `bin/disjuntor.py:2758–2768,4385–4416,4428–4436,4471–4474` `bin/gerar_estado.py:289–301` `bin/gerar_sessao.py:33–55` `bin/alarme_sessao_ociosa.py:49–64`

**FILA do laço.** O descarte de um marco inteiro na borda permanece desde antes da v15. Um seek alinhado no início desse marco pode perder um piso que a leitura integral obteria. A recusa por EOF exato em `2N` saiu, e as lacunas de ordem e leitura curta com seek positivo ganharam casos que mordem. Os outros leitores do Stop seguem o 1615. Abaixo de 100 MB no Stop real, vão ao BACKLOG. Acima disso, a cura continua nesta obra. Medição e destino efetivo [nao verificado]. `x_decisao_laco_v14.md:9–16` `x_aval_hook_9g_retoma_1212_1615.txt:1` `bin/orcamento_contexto.py:99–118,320–330` `bin/disjuntor.py:909–937,2758–2768` `x_mutantes.txt:4,9`

`bash -n` passou. Os resultados funcionais e de RSS citados são dos anexos. Reexecução integral do selo [nao verificado]. O selo cria e remove temporários. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:22–28` `x_green.txt:1–8`

## 12/12 19:59 · sessao a7e9ee4a7863 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir o piso do plantão integral, restaurar o diagnóstico do DP e registrar os REDs nas portas | onde: app/escala/models.py:637

Os 12 blobs da cópia conferem com os prefixos do diff anexado. O recorte registra 160 testes verdes para `1de80bb3ccd6d3ae7e9bb77decfd0daaf4607b6a`. A cópia veio sem `.git`, `app/r.md` e `app/mutantes_35/`. Identidade integral dos commits, reposição byte a byte das fixtures e resultado dos 34 mutantes [nao verificado]. Usei sondagens em memória sobre os corpos da cópia, sem ORM e sem escrever arquivos. `x_diff_base_c35.patch:1` · `x_red_recorte.txt:1` · `x_entrega_c35.md:24`

## BLOQUEIO

1. **D1/D4 — o padrão integral de 59 min escapa quando o HPD cobre a semana.** Em 24x48, padrão `07:00–07:00`, pausas `11:00–11:30` e `15:00–15:29`, flag desligada e sete HPDs válidos de `07:00–19:00` com 60 min, `clean()` aceita e o quadro fica vazio. Confirmei em memória. O piso antigo calcula zero de jornada pelas pontas iguais. A passagem nova reconhece 24 h, mas só chega ao padrão se sobrar um dia sem HPD. Sem os sete HPDs, a mesma passagem recusa pelos 59 min. A base já deixava passar o padrão integral nesse caso. A c35 deixou de cumprir a correção exigida em D4. Admin, POST do wizard e derivação conseguem fornecer os campos. A lacuna permite gravar o cadastro abaixo do piso em silêncio. Com os sete HPDs do exemplo, os marcos operacionais vêm deles. Dinheiro errado, alteração de exportada e ocorrência no estoque [nao verificado]. `app/escala/models.py:637` · `app/escala/models.py:774` · `app/escala/models.py:822` · `app/escala/models.py:847` · `app/escala/models.py:337` · `app/escala/admin.py:20` · `app/escala/views_wizard.py:53` · `app/escala/services/cadastro_tipo.py:425`

2. **D7 — semanal curta ilegível some da lista do DP.** Com `08:00–13:00`, pausa de 15 min e CSV `'0,1,'`, a escrita conserva o aceite da base e o leitor direto lança `ValueError`. O quadro devolve lista vazia, pois corta em 360 antes do trecho que detecta o CSV ilegível. Confirmei em memória. A exigência de exibir código e motivo vem do contrato do quadro. O teste de GET só cobre a semanal ilegível longa. O CSV defeituoso é herdado e o wizard tem teste que prova sua gravação. A omissão é da projeção da c35. O GET só lê, portanto a omissão por si não grava dinheiro, célula ou exportação. Ocorrência na sonda [nao verificado]. `app/escala/models.py:826` · `app/escala/models.py:844` · `app/escala/models.py:997` · `app/relatorios/pendencias.py:143` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:435` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:242`

3. **RED-CERTO — faltou a prova nas portas contra as versões que falham.** A entrega registra sondagens de `clean()` e a matriz dos alvos. O anexo Django registra só a c35 verde. Continuam sem registro os cinco REDs executados contra a c34 nas portas pedidas e, em particular, o primeiro escalar inválido contra a base pelo POST do wizard e pelo `full_clean()` fixo. A lacuna é da entrega c35. É de prova, sem produtor de dados e sem efeito de gravação ou exportação. A suíte inteira, o Opus final e o retorno dos 34 mutantes seguem pendentes conforme o pedido. `x_contrato_brief_c35.md:32` · `x_entrega_c35.md:34` · `x_red_recorte.txt:1` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460`

## D1 a D11

| Decisão | Estado e prova |
|---|---|
| **D1** | **Parcial.** Semanal → entradas do HPD na ordem do mapa → piso do padrão → geometria original → tipo base/hierarquia → colisão → segundo par → piso novo. O piso da chave `'01'`, o par explícito em folga e o padrão explícito por baixo de HPD válido foram preservados. A exceção do padrão integral está no bloqueio 1. `app/escala/models.py:349` · `app/escala/models.py:721` · `app/escala/tests/test_hpd_art71.py:47` · `app/escala/tests/test_hpd_art71.py:169` · `app/escala/tests/test_hpd_art71.py:191` |
| **D2** | **Entregue na passagem dos casos descobertos.** Seleciona a jornada longa antes de ler o calendário, considera qualquer weekday em 12x36/24x48, mede zero no fixo sem janela e usa a duração aplicável no modo duração. O caso do padrão integral **explícito** fica no bloqueio 1. `app/escala/models.py:810` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:529` · `app/escala/tests/test_hpd_art71.py:150` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:53` |
| **D3** | **Entregue.** A flag dispensa o piso 60. O teste de 360 mantém a recusa por 14 e aceita 15, e os testes de 59 cobrem padrão e HPD. `app/escala/models.py:616` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:32` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:178` · `app/escala/tests/test_hpd_art71.py:133` |
| **D4** | **Parcial.** Soma 30+29 e 30+30 no padrão longo comum, conserva o primeiro par na faixa curta, aceita contiguidade e recusa sobreposição, inversão e saída do turno. O retorno à entrada continua recusado. Falta julgar sempre a soma explícita do integral, conforme o bloqueio 1. `app/escala/models.py:647` · `app/escala/models.py:693` · `app/escala/models.py:788` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:213` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:243` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:276` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:419` |
| **D5** | **Entregue na candidata para valores que chegam à validação.** O tipo dos escalares protege a leitura, e o HPD devolve erro de forma antes de medir o item. O POST Admin confere erro do formulário. A edição no wizard e o `full_clean()` conferem o erro do campo para as quatro pontas, com e sem flag. A prova histórica segue no bloqueio 3. `app/escala/models.py:355` · `app/escala/models.py:379` · `app/escala/models.py:730` · `app/escala/models.py:780` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:372` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460` · `app/escala/tests/test_hpd_art71.py:210` |
| **D6** | **Entregue.** Há um derivador para o Admin antes da validação do modelo e para `save()`. O POST diferencia o modo enviado do derivado e confere o motivo para 59, duração zero e a gravação de `fixo`. `app/escala/admin.py:8` · `app/escala/models.py:234` · `app/escala/models.py:959` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:336` |
| **D7** | **Parcial.** O GET usa modo gravado, data local, ambas as pontas inclusivas, uma linha por PK e todas as ocorrências encontradas. Os testes cobrem deduplicação, início e fim hoje, exclusão do supervisor e isolamento de HPD ilegível. Faltam o diagnóstico do bloqueio 2 e a ocorrência do bloqueio 1. `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:191` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:217` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:235` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:261` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:298` |
| **D8** | **Entregue.** O novo ramo do leitor só tem chamadores no cadastro/quadro. O ramo histórico e `eh_dia_trabalho()` preservam o comportamento da base. O62 continua passando `celula.data`. As provas com e sem data conferem número e fonte. `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:375` · `app/ponto/juiz_batida.py:417` · `app/escala/models.py:983` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` |
| **D9** | **Entregue como recorte.** Escrita parcial, saneamento de chaves legadas, SDF, CCT, motor e células ficam na fila. A colisão canônica tem a exceção expressa de D10. `x_contrato_brief_c35.md:30` · `x_contrato_laco_c34.md:48` · `x_diff_base_c35.patch:1` |
| **D10** | **Entregue.** A colisão é recusada depois das checagens antigas. Os testes cobrem ambas as ordens, pares iguais, prioridade do piso de 59, dispensa da flag seguida da recusa de forma e inteiros isolados na segunda e no sábado. `{'0': None}` ainda significa presença na leitura e erro de forma na escrita. `app/escala/models.py:762` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:126` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:154` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:504` |
| **D11** | **Entregue.** O teste relê tipo e valor de `None`, `{}`, `[]`, `False`, `0` e `''`. O nulo interno segue recusado. `app/escala/models.py:716` · `app/escala/models.py:728` · `app/escala/tests/test_hpd_art71.py:226` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:319` |

## Laudo da c34 e FILA

Os cinco bloqueios funcionais específicos estão **fechados na c35**. A origem, a porta e o efeito de cada um eram estes. `x_laudo_c34.md:7` · `x_contrato_laco_c34.md:7`

| Caso | Fecho e efeito |
|---|---|
| Retorno às 07h do plantão integral | A c34 abriu o aceite e expôs um defeito herdado da geração. O POST volta a recusar pela geometria. O gerador ainda usa `t < hi`, que colocaria o retorno em D se recebesse esse cadastro. Efeito em pagamento ou exportada [nao verificado]. `app/escala/models.py:693` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:419` · `app/ponto/management/commands/gerar_celulas.py:67` |
| Segundo escalar isolado na personalizada curta | A c34 criou a recusa. O Admin volta a gravar o HPD de 15 e conserva o segundo par isolado. O leitor operacional só acrescenta o segundo quando há primeiro par aplicável. `app/escala/models.py:306` · `app/escala/models.py:783` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:385` |
| `'01'` com 59 | A c34 retirou a recusa. A c35 volta a barrar 59 e a gravar 60 pelo modelo usado por Admin e derivação. A chave continua fora da seleção operacional canônica. `app/escala/models.py:224` · `app/escala/models.py:758` · `app/escala/tests/test_hpd_art71.py:169` |
| CSV curto com vírgula final | A c34 levou o defeito herdado do leitor para a escrita. O wizard volta a gravar e reler o CSV. O leitor direto segue na fila. A falta de aviso no quadro é o bloqueio 2. `app/escala/models.py:826` · `app/escala/models.py:997` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:435` |
| Segundo horário inválido | A c34 abriu o caminho de exceção antes de gravar. O POST de edição devolve o erro do campo e relê a linha intacta. A c35 também protege o primeiro par, cujo caminho de exceção já existia na base. HTTP 500 histórico observado [nao verificado]. `app/escala/models.py:355` · `app/escala/models.py:780` · `app/escala/views_wizard.py:108` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460` |

- **Escrita parcial e legado.** `save(update_fields=...)`, `update`/`bulk_create`, SQL, sincronização externa, chaves legadas, CSV/folgas, meio par, ampliação do piso 15, SDF/CCT e edição de célula ficaram na fila. A porta de reclassificação grava só `tipo_base`. O CSV `'0,7'` ainda pode derrubar a lista antiga ao indexar o rótulo, e a mensagem ainda trunca 361 min para “6h”. São caminhos herdados. Produtor real desses contraexemplos, dinheiro errado e exportada [nao verificado]. `x_contrato_laco_c34.md:48` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/models.py:438` · `app/escala/models.py:625` · `app/templates/escala/tipos_lista.html:116`
- **Geometria de HPD exposta pela dispensa autorizada.** Um Admin pode gravar, com flag ligada, HPD `08:00–17:00` com pausa `06:00–06:30`. A base barrava esses 30 min pelo piso e já deixava passar uma janela igualmente fora do turno com 60 min. A c35 aplica D3 e o gerador pode gravar a saída para a pausa antes da entrada, sem erro de escrita. O defeito de geometria é herdado e o aceite desse exemplo é novo por contrato. Dinheiro, exportada e ocorrência na sonda [nao verificado]. `app/escala/admin.py:20` · `app/escala/models.py:619` · `app/escala/models.py:659` · `app/escala/models.py:750` · `app/ponto/management/commands/gerar_celulas.py:62` · `app/ponto/portas/celula.py:337`

## Chamadores, campos e efeitos

| Caminho | Escrita, leitura e efeito |
|---|---|
| **`clean()`, `save()` e derivação de modo** | Wizard de criação/edição, Admin, cópia, derivação e aceite de folga chegam ao modelo. Wizard e Admin recebem pontas em hora civil, HPD por weekday, ciclo, CSV semanal e folgas. O Admin recebe a flag booleana. A cópia leva escalares, ciclo e CSVs e usa os defaults para os campos omitidos. A derivação clona o tipo e pode ajustar pontas, duração e folga. `save()` deriva e grava o modo. Uma recusa nova barra a gravação em vez de trocar o dia de um vínculo existente. `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:263` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/escala_auto_executor.py:61` · `app/chamados/services/limbo_folgas.py:92` · `app/escala/models.py:959` |
| **Piso, forma, geometria e quadro** | Os auxiliares novos de forma, hierarquia, geometria e seleção têm chamadas internas no modelo. O teste W6x1 já chamava `_validar_horarios_por_dia()` diretamente. O GET chama `escalas_intervalo_abaixo_do_minimo()` → `_intervalos_a_conferir()` → `violacoes_intervalo_piso_legal()`. Jornada bruta, duração declarada e piso são minutos. O weekday seleciona HPD ou padrão. A data civil local seleciona os vínculos que cobrem hoje, pelos campos `tipo_escala`, `data_inicio`, `data_fim` e `ativa`, escritos pela porta de vínculos. O único resultado novo desse caminho é o quadro. `app/escala/models.py:378` · `app/escala/models.py:810` · `app/escala/models.py:861` · `app/escala/tests/test_w6x1_horario_por_dia.py:36` · `app/escala/urls.py:12` · `app/escala/views.py:121` · `app/relatorios/pendencias.py:135` · `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:841` |
| **Dia, célula e ata** | Vínculo com e sem foto, propositor e comando de comparação continuam chamando `eh_dia_trabalho()` da base. A geração usa a data da célula para marcos e pausas, congela `intervalo_livre` e copia `minutos_jornada`, que o wizard deriva na criação quando aplicável. A ata lê a flag e o intervalo em minutos. Sobre o mesmo cadastro já gravado, esses leitores retornam os mesmos valores da base. Uma edição aceita ainda pode regenerar células pelo caminho existente. `app/escala/models.py:1497` · `app/escala/models.py:1544` · `app/escala/services/propositor.py:225` · `app/escala/management/commands/celulas_contra_o_template.py:36` · `app/escala/services/cadastro_tipo.py:281` · `app/escala/services/cadastro_tipo.py:334` · `app/ponto/management/commands/gerar_celulas.py:88` · `app/ponto/juiz_batida.py:434` |
| **`intervalo_cadastrado()`, folha, espelho e exportada** | Motor, régua do calculador, alimentação, `diff_calculador` e a leitura inicial da ata continuam usando a chamada histórica sem dia. O62 usa a data da célula. Cadastro × realidade, motor e retenção de folha continuam consumindo a ata, esta última com tipo `None`. Não encontrei alteração numérica direta para o mesmo dado gravado. O efeito indireto possível passa por um cadastro recém-aceito ou recusado e pela geração que o seguiria. A porta barra regeneração em data exportada e o download lê o TXT gravado. Diferença efetiva de folha, espelho ou competência exportada [nao verificado]. `app/ponto/motor_calculo_v2.py:664` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/calculador/periodo.py:514` · `app/ponto/calculador/alimentacao.py:471` · `app/ponto/calculador/alimentacao.py:579` · `app/ponto/management/commands/diff_calculador.py:170` · `app/ponto/juiz_batida.py:375` · `app/ponto/juiz_batida.py:417` · `app/escala/services/cadastro_realidade.py:300` · `app/folha/export.py:1276` · `app/ponto/portas/celula.py:331` · `app/folha/views.py:549` |

**Sonda e 500.** A sonda traz 407 tipos, 48 HPDs sem abrir valores, um tipo com dois pares, `548`, nenhum par sobreposto e `590` com modo `fixo`, duração zero e flag desligada. As pontas atuais do 548, o vínculo entre 590 e 157 e um cadastro válido da sonda que passe a ser recusado estão [nao verificado]. A recusa por piso vira mensagem no wizard, na cópia e no aceite de folga. A derivação aborta antes de trocar o vínculo. O Admin valida no formulário e chama `save()` novamente sem captura local. Uma exceção exclusiva dessa segunda validação escaparia como 500, mas um POST concreto novo com esse efeito está [nao verificado]. Na criação pelo wizard, um escalar malformado que quebre o cálculo de jornada antes do modelo ainda pode escapar do `except ValidationError`. Esse caminho é herdado. `x_sonda_prod_1606.txt:2` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:33` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:336` · `app/escala/admin.py:24` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:285` · `app/escala/views.py:162` · `app/chamados/services/limbo_folgas.py:92` · `app/escala/services/escala_auto_executor.py:101`

**Mecanismos.** Há uma tabela de pisos e um derivador de modo. O novo ramo de `intervalo_cadastrado()` repete a aritmética de minutos dentro da função histórica, e a medição inline antiga do padrão/HPD ainda é calculada antes de ser substituída na faixa longa. O resultado longo usado no piso vem do juiz existente. A seleção semanal tem dois caminhos: a escrita usa o conjunto tolerante ao CSV e o quadro usa o leitor histórico para diagnosticar `ValueError`. Contra a base, o `except` novo está em `pendencias.py`, previsto para o quadro. O `except Exception` e o fallback do leitor histórico são herdados. O aviso SDF é texto e a segunda fixa serve à consulta por weekday. `app/escala/models.py:6` · `app/escala/models.py:234` · `app/escala/models.py:637` · `app/escala/models.py:749` · `app/escala/models.py:820` · `app/escala/models.py:842` · `app/ponto/juiz_batida.py:153` · `app/ponto/juiz_batida.py:165` · `app/relatorios/pendencias.py:151` · `app/templates/escala/tipos_lista.html:35` · `app/core/datas_cravadas.py:39`

## Mutantes e asserções

- **Sobrevivente por inspeção do recorte:** trocar só o corte da guarda nova de `<= 360` para `<= 361`. Em memória, a mutação conservou a recusa do teste de 361 com par explícito e passou a aceitar um HPD de 361 sem par que a c35 recusa. O teste de fronteira usa pares explícitos, e o outro caso de 361 usa a flag ligada. Isso demonstra a lacuna na guarda nova. O conteúdo do `M6.patch` e o resultado da execução Django desse mutante estão [nao verificado]. `app/escala/models.py:826` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:178` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460`
- **Cobertura declarada de M1–M12:** M1 retorno à entrada, M2 segundo isolado, M3 `'01'`, M4 CSV curto, M5 escalares inválidos, M6/M7 fronteira explícita e piso 15, M8 domingo de 24x48, M9 soma longa, M10 Admin, M11 fim inclusivo e M12 colisão. As asserções estão na cópia. Mortes Django [nao verificado]. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:126` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:178` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:213` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:336` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:385` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:419` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:435` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460` · `app/escala/tests/test_hpd_art71.py:150` · `app/escala/tests/test_hpd_art71.py:169` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:221`
- **Asserções da base.** O teste de `'00'` caracteriza o aceite e também fica verde se a regra ignorar essa entrada. A

[truncado em 20000 de 20664 caracteres]

## 12/12 19:58 · sessao 59295676bec9 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: REDUZIR ESCOPO: pousar só a reclassificação do par-relâmpago, com selo próprio | onde: app/ponto/services/cartorio.py:1683

**DECIDIDO PELA LEI L-001, L-002, L-004, L-073 e L-124 — REDUZIR ESCOPO | contestável.** A29 e A31 deram quatro bloqueios no mesmo arquivo, disparando a PARADA 3(c). A próxima volta pode baixar um J sem alterar código de produção. Cartório e P13 voltam à construção como recortes separados da mesma obra, cada qual com os bloqueios do seu caminho como condições de entrada. A mãe segue viva até **zero J e 20/20 no mesmo commit**. `x_laudo_a29.md:1` · `x_laudo_a31.md:1` · `CLAUDE.md:185` · `CLAUDE.md:193` · `app/docs/BACKLOG.md:1913` · `x_aval_1750.txt:1`

## 1. Os quatro bloqueios da A31

| Bloqueio | Origem, entrada de produção e efeito |
|---|---|
| **1 · D5 usa compatibilidade parcial como prova** | **O diff cria o filtro e o novo falso negativo para decisão humana.** A base já autorizava o complemento por igualdade nominal, portanto já podia aceitar foto técnica vencida com hash igual. A31 acrescenta a leitura da ponta antiga. Com `ata.batida_sem_par`, o predicado pode responder `(None, None)` e aceitar `FURO_PARCIAL` antigo quando a lavra do ato, sem ponta, acusaria `FURO_PRE_ADOCAO` ou `FURO_SEM_COBRANCA`. No sentido inverso, um protesto técnico conservado pode mandar o veredito humano válido à fila. A entrada é `lavrar_status_competencia`, lote manual sob ordem. Dry conta completável ou fila. Em apply, o falso aceite grava `status_dia` e `status_rotulo` ao lado da lavra antiga. A falsa recusa deixa os dois campos vazios. `app/ponto/management/commands/lavrar_status_competencia.py:56` · `app/config/crons.py:1454` · `app/ponto/services/cartorio.py:995` · `app/ponto/services/cartorio.py:1640` · `app/ponto/services/cartorio.py:1683` · `app/ponto/portas/celula.py:1179` · `app/ponto/portas/celula.py:1251` |
| **2 · Piso e grade de fotos diferentes** | **A grade sem teto é da base. A combinação de piso cortado e grade aberta, e a substituição da primeira PK por outra, são do diff.** Chega pelo cron `processar_cartorio --apply`, pelo lote D5 e pela unidade `julgar_celula`, inclusive a chamada pelo signal. A marca futura pode entrar em `bs` e na impressão, ou alterar marco e par na grade, enquanto piso e encerramento a excluem. Na lavra há caminho para gravar impressão, `julgada_em`, ata e veredito diferentes. A A31 ainda descreve a folga com a única viva futura fora da janela local do hash. A mudança para `sem_adesao:1` pode recarimbar o mesmo `concorde`. `app/config/crons.py:616` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/cartorio.py:1366` · `app/ponto/services/cartorio.py:1463` · `app/ponto/services/cartorio.py:2487` · `app/ponto/signals.py:159` · `app/escala/utils.py:1584` · `app/ponto/services/adesao.py:39` · `app/ponto/portas/celula.py:1374` |
| **3 · P13 deixa a falha avulsa calar a trilha** | **A consulta avulsa já podia falhar. A avaliação das candidatas `hora` e o mapa por PK são falhas novas nesse caminho.** A A31 recolocou a vinculada no `try`. A avulsa fica depois dele e antes da trilha. A validação entra no materializador dentro do `atomic`. A exceção pode desfazer a batida ou o vínculo do ato, impedir `materializada_em` e registrar a recusa pela porta existente. Para pergunta já carimbada, o C6 devolve `False` para vitalidade se a exceção escapar. A porta de veredito pode gravar `indeterminado`. `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` · `app/chamados/juizes.py:1685` · `app/chamados/services/validacao.py:864` · `app/chamados/services/materializacao.py:2174` · `app/chamados/services/materializacao.py:2240` · `app/chamados/services/tarefa_do_dia.py:677` · `app/chamados/veredito_lavrado.py:263` |
| **4 · Testemunha depende da porta e do relógio** | **A chamada sem relógio e a consulta suplementar já existiam. O diff põe um novo julgamento por PK nesses caminhos. A paridade pedida segue por provar.** O materializador e o fio do Cartório chegam sem passar o instante. O C6 entrega `carga.agora`, mas usa mapa com margem de período e vínculos carregados. O avulso pede o histórico sem janela. Uma segunda marca futura pode mudar a atribuição da primeira e, pelo materializador, mudar se ficam gravados batida, vínculo e carimbo. No TSV, a releitura pode levantar depois de o juiz já ter devolvido avulsa ou trilha. Como o comando monta todas as linhas antes de imprimir, uma exceção pode perder a saída inteira daquele lote de leitura. `app/chamados/services/materializacao.py:2187` · `app/ponto/services/cartorio.py:1614` · `app/chamados/juizes.py:292` · `app/ponto/turnos.py:3237` · `app/ponto/turnos.py:3352` · `app/chamados/management/commands/medir_ramo_slot_celula.py:123` · `app/chamados/management/commands/medir_ramo_slot_celula.py:268` |

O recorte anexado relata **342 testes verdes e nove mutantes mortos**. Os danos acima são contraprovas dos laudos ou consequências das portas no código. Incidência real, quantidade de gravações, rubricas, bytes de TXT, resultado em 09/2026 e suíte inteira [nao verificado]. A comparação byte a byte com `7f73a7391` vem da A31. A identidade Git é [nao verificado]. `x_red_recorte.txt:1` · `x_laudo_a31.md:3` · `app/folha/export.py:1368` · `app/ponto/portas/celula.py:1374`

## 2. Peças do diff

Os números `−` são os inícios dos hunks no lado base do anexo. B1–B4 são os bloqueios A31. Uma baixa pertence à peça que muda o leitor, mesmo quando vários hunks a sustentam. `app/ponto/tests/test_contract_no_batida_date.py:415` · `app/ponto/tests/test_contract_no_batida_date.py:431`

| Peça e hunks | J, dependência e bloqueios |
|---|---|
| `chamados/juizes.py` −243, −814, −847, −901 | **1 J**, `_plantio_na_hora_do_slot`. −243 troca a prova por PK e acrescenta a seleção avulsa de candidatas. −814 troca a explicação do ramo. −847 mantém a vinculada sob recuperação. −901 decide a avulsa e acrescenta teto em `data_hora`. Depende da alimentação por PK e da paridade C6. **B3, B4.** `app/chamados/juizes.py:245` · `app/chamados/juizes.py:824` · `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` |
| `medir_ramo_slot_celula.py` −83, −102, −122, −157, −188, −197, −208 | **0 J. Só TSV.** −83 e −157 tratam a observação das janelas. Os outros cinco propagam o terceiro retorno até a coluna. O terceiro retorno já existia e pode ser publicado separadamente da migração P13. A releitura de vinculada visada pelo **B4** sobrevive no contexto do patch. `app/chamados/management/commands/medir_ramo_slot_celula.py:86` · `app/chamados/management/commands/medir_ramo_slot_celula.py:109` · `app/chamados/management/commands/medir_ramo_slot_celula.py:123` · `app/chamados/management/commands/medir_ramo_slot_celula.py:199` |
| `carga_pergunta_viva.py` −74, −121, −164 | **0 J.** Import e limites retiram D/D+1 da busca sem origem, preservando a busca das vinculadas pela origem. `todas=` serve à avulsa P13 em lote. Dependem do teste de paridade da alimentação real. **B3, B4.** `app/chamados/services/carga_pergunta_viva.py:74` · `app/chamados/services/carga_pergunta_viva.py:110` · `app/chamados/services/carga_pergunta_viva.py:152` |
| `escala/utils.py` −1628 | **0 J.** Âncora intermitente lê as batidas da carga. Sustenta a mesma foto de `reconciliar_grade` e seria necessária no Cartório que passasse a usar essa carga. **B2.** `app/escala/utils.py:1584` · `app/escala/utils.py:1639` |
| `emitir_furo_retroativo.py` −30, −67 e comando `supra_juiz.py` −66, −113 | **1 J cada**, os dois pisos em `Command.handle`. Cada par de hunks troca import e leitor. Independentes entre si, dependentes de adesão por primeira PK estrita. Entram na família **B2** pelo fallback compartilhado. `app/ponto/management/commands/emitir_furo_retroativo.py:33` · `app/ponto/management/commands/emitir_furo_retroativo.py:70` · `app/ponto/management/commands/supra_juiz.py:69` · `app/ponto/management/commands/supra_juiz.py:118` |
| `marcar_abandono_provisorio.py` −43 | **1 J.** Lê `aberto.data_turno`, conserva o limite de 72 horas pelo instante da entrada e, no mesmo hunk, passa a cortar os turnos. Independe das demais peças e dos quatro contraexemplos, mas altera a seleção e as datas de faltas provisórias. O segundo relógio de `hoje` já era da base. `app/ponto/management/commands/marcar_abandono_provisorio.py:24` · `app/ponto/management/commands/marcar_abandono_provisorio.py:46` · `app/ponto/management/commands/marcar_abandono_provisorio.py:72` |
| `reconciliar_grade.py` −34, −81, −110 | **1 J**, piso do comando. −34 ajusta imports. −81 migra universo e piso e encapsula a consulta de chamados. −110 alimenta a montagem com o histórico do plano. Depende de `adesao`, `turnos` e da âncora em `escala/utils.py`. Fecha a futura do comando na A29. **B2** é a mesma família, mas a grade que ainda vaza na A31 é a do Cartório. `app/ponto/management/commands/reconciliar_grade.py:83` · `app/ponto/management/commands/reconciliar_grade.py:103` · `app/ponto/management/commands/reconciliar_grade.py:130` |
| `adesao.py` −21 e `turnos.py` −3033, −3058 | **0 J próprios.** API do piso e passagem de `ate` ao juiz. Sustentam os quatro leitores de adesão. **B2**, inclusive a primeira PK faltante e o mapa recebido sem prova de origem. `app/ponto/services/adesao.py:28` · `app/ponto/turnos.py:3036` |
| `turnos.py` −3148, −3164, −3310, −3332, −3349, −3372 | **0 J.** `ids_da_carga`, cache de batidas, teto padrão da carga e recorte para a grade. Sustentam a montagem de `reconciliar_grade`. A janela e a alimentação de vínculos usadas pelo C6 precisam de prova própria antes de servir ao P13. **B2, B4.** `app/ponto/turnos.py:3149` · `app/ponto/turnos.py:3314` · `app/ponto/turnos.py:3352` · `app/ponto/turnos.py:3375` |
| `cartorio.py` −1033, −1096, −1268, −1407 | **1 J**, piso de `_julgar_colab_corpo`. Os três primeiros retiram a passagem do modelo. O último liga a autoridade de adesão. Precisa do corte comum aos demais leitores do ato. **B2.** `app/ponto/services/cartorio.py:1095` · `app/ponto/services/cartorio.py:1270` · `app/ponto/services/cartorio.py:1366` · `app/ponto/services/cartorio.py:1410` |
| `cartorio.py` −985, −1476, −1640, −1678, −1719 e `ponto/supra_juiz.py` −224, −302, −355, −443, −499 | **0 J. Só a expansão do D5 motiva esse conjunto.** Os hunks documentam e alteram o complemento, movem seus portões e insumos, extraem `efeito_do_piso`, religam a lavra e simplificam guardas da classificação. **B1.** Reverter em conjunto permite devolver a classificação à forma da base. `app/ponto/services/cartorio.py:987` · `app/ponto/services/cartorio.py:1473` · `app/ponto/services/cartorio.py:1634` · `app/ponto/services/cartorio.py:1683` · `app/ponto/supra_juiz.py:227` · `app/ponto/supra_juiz.py:412` · `app/ponto/supra_juiz.py:442` |
| Registro e selo do par-relâmpago | **1 J → P.** Esta é a peça pronta para certificação isolada. A data civil delimita o recorte da simulação. `par_completo` dá o dia usado para simular, agrupar e entregar a candidatura à lavra. O contador B1 continua incluindo a ocorrência civil. **Nenhum dos quatro bloqueios entra na peça.** `app/ponto/management/commands/detectar_par_relampago.py:178` · `app/ponto/management/commands/detectar_par_relampago.py:260` · `app/ponto/tests/test_contract_no_batida_date.py:286` · `app/ponto/tests/test_contract_no_batida_date.py:556` · `app/core/tests/test_medida_turno_do_par.py:221` |

## 3. D5 e a foto do Cartório

**O complemento D5 existe por contrato. A expansão da A31 é dispensável para trocar o leitor do dia.** Voltar o complemento à forma da base preserva o lote manual, inclusive para entregue, e a lavra ordinária continua escrevendo status no ato do veredito. O status já lavrado continua disponível a calendário, espelho e app. Para células ainda sem status, volta a decisão por carimbo nominal. Isso perde a recusa específica do nominal vencido, do cadastro que deixou de acusar e da pré-adoção vencida com hash igual. Também retira a recusa nova por protesto técnico residual em decisão humana. Quando a célula segue sem status, o D4 pode mostrar `sem_certidao` no ramo pertinente. A folha decide retenção por veredito e protestos. `app/docs/ADR/0002-celula-e-o-dia.md:69` · `app/ponto/services/cartorio.py:995` · `app/ponto/services/cartorio.py:1683` · `app/ponto/portas/celula.py:1179` · `app/ponto/status_dia.py:287` · `app/colaboradores/services/calendario.py:726` · `app/ponto/services/espelho.py:168` · `app/api/views.py:1455` · `app/folha/export.py:1428`

**Se mantiver a expansão**, o aceite `test_D5_prova_a_lavra_do_mesmo_ato_e_respeita_o_admin` deve tirar da **mesma autoridade da lavra**, com os mesmos insumos, a prova de validade técnica. Deve incluir a ponta efetiva, as lâmpadas, o fio, o teto, a cobertura e a precedência do ato, sem usar a ponta antiga como veto. Insuficiência de prova técnica dá fila. Uma decisão humana válida usa a resposta da porta para o veredito humano e conserva seu protesto técnico histórico. Comparar com a lavra disparada em outra cópia da célula é prova do teste. Em execução, o D5 faz zero chamadas a `classificar_dia`, zero relavras e, se autorizado, escreve só os dois campos de status. O teste precisa cruzar ponta antiga removida e ponta atual surgida, nominal e pré-adoção nos dois sentidos, cadastro com e sem fato, parciais e integral, entregue, dry/apply e repetição. Matar a aceitação de códigos extras ou ponta antiga como prova, e a aplicação do filtro técnico ao admin. `app/ponto/services/cartorio.py:833` · `app/ponto/services/cartorio.py:1683` · `app/ponto/services/cartorio.py:1730` · `app/ponto/portas/celula.py:1179` · `app/ponto/portas/celula.py:1267` · `app/ponto/tests/test_e3_status_lavrado.py:287` · `x_contrato_laco_a29.md:1`

**O menor corte coerente do B2 fica no corpo comum do Cartório.** Por passada, carregar uma vez o histórico apurável em `(timestamp, pk)` com `timestamp <= agora`. Usar dali a primeira PK e seu mapa **completo**, os turnos para encerramento, o recorte civil de `bs` para impressão e a grade, inclusive a âncora intermitente. A janela da grade pode recortar a apresentação. Ela não pode recortar o mapa usado para provar a primeira viva. Reutilizar a carga existente e renovar a alimentação em conjunto se uma passada intermediária produzir fato novo. São **cinco chamadores diretos de `julgar_colab`**, atendidos pelo mesmo corpo, sem exigir nova assinatura de nenhum deles. São **quatro chamadores de `data_de_adesao`** no delta inteiro. `app/ponto/services/cartorio.py:1112` · `app/ponto/services/cartorio.py:1147` · `app/ponto/services/cartorio.py:1204` · `app/ponto/services/cartorio.py:1325` · `app/ponto/management/commands/processar_cartorio.py:68` · `app/ponto/management/commands/lavrar_status_competencia.py:56` · `app/ponto/management/commands/celula_veredito_velho.py:172` · `app/escala/regua_defesa.py:690` · `app/ponto/services/cartorio.py:2487` · `app/ponto/management/commands/reconciliar_grade.py:103` · `app/ponto/management/commands/supra_juiz.py:118` · `app/ponto/management/commands/emitir_furo_retroativo.py:70`

**Sem viva, `None`. Com viva e primeira PK sem resposta, falha explícita antes de escrever aquele julgamento.** O dia de outra marca, o mínimo das datas e a data civil não provam o piso. O teste `test_cartorio_mesma_foto_inclusive_primeira_pk_obrigatoria` deve rodar pela porta inteira, com futura que mudaria a PK, marca no limite, mapa incompleto com segunda PK presente e âncora intermitente. Separar os mutantes que tiram o teto de cada leitor, reconsultam batidas e substituem a primeira PK. Na unidade, provar também a escolha real dos dias afetados pelo save e o callback com o mesmo relógio. Hoje a lista de dias do save vem de histórico sem corte, e o teste substitui essa seleção. Antes de pousar o piso, provar a folga já lavrada que manteria `concorde` com `sem_adesao:1` diferente, além do controle com fato novo. **Piso cortado sozinho deixa a mistura da A31.** `app/ponto/services/adesao.py:28` · `app/ponto/turnos.py:3114` · `app/ponto/turnos.py:3256` · `app/ponto/signals.py:120` · `app/ponto/services/cartorio.py:1463` · `app/ponto/services/cartorio.py:2433` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:900` · `app/docs/LEIS.md:145`

## 4. P13 e TSV

Para o próximo recorte funcional do P13, limitar a migração ao **slot `hora`**. As janelas físicas carregam candidatas e o mesmo juiz confirma o dia por PK. Vinculada conserva a ordem por PK, avulsa usa `(timestamp, pk)`. C6 e avulso precisam da mesma alimentação canônica do histórico até o ato, com prova sem mapas injetados. Reaproveitar o `try` existente por tentativa de leitura. Vinculada indisponível segue para avulsa. Falha nova na avulsa ainda consulta a trilha pela via existente. Se a trilha também não prova, preservar a indisponibilidade na porta que já a trata, em vez de publicar uma negativa técnica por falta de leitura. Verificar também erro de consulta real sob o `atomic` do materializador, no qual a recuperação precisa de transação utilizável. A seleção bruta do plantio, `data_hora`, os demais ramos e suas decisões podem voltar à forma da base. `app/chamados/juizes.py:245` · `app/chamados/juizes.py:261` · `app/chamados/juizes.py:759` · `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` · `app/chamados/services/materializacao.py:2174` · `app/chamados/veredito_lavrado.py:263`

No materializador, capturar um instante na prova depois do plantio e reutilizá-lo para o carimbo. No Cartório, encaminhar o relógio que o ato já tem. Restringir o novo corte à prova por batida `hora` se passar `agora` ao juiz inteiro alterar vigência, ramo sem slot ou outro lastro. Para o TSV, basta projetar o terceiro retorno do próprio julgamento. A releitura do seletor e as consultas suplementares de vinculada que podem derrubar uma decisão já obtida saem da linha de prova. Candidata bruta disponível pode aparecer como diagnóstico, com fonte explícita. `app/chamados/juizes.py:382` · `app/chamados/juizes.py:753` · `app/chamados/juizes.py:1708` · `app/chamados/services/materializacao.py:2187` · `app/chamados/services/materializacao.py:2198` · `app/ponto/services/cartorio.py:1614` · `app/chamados/management/commands/medir_ramo_slot_celula.py:109` · `app/chamados/management/commands/medir_ramo_slot_celula.py:173`

Os aceites desse recorte são `test_P13_hora_mesma_PK_com_carga_avulso_e_materializador` e `test_P13_falha_avulsa_preserva_trilha_e_TSV`. Cobrir saída pareada em D+1 atribuída a D, isolada julgada em D+1, legado com dia no contexto, empate de instante, futura que mudaria o par e a borda inclusiva. Injetar falha de consulta e de mapa em cada tentativa, com e sem trilha, e testar as portas de gravação. No TSV, a PK aceita acompanha o ramo real mesmo quando a vinculada falha. No caso do anexo, `sim / slot_janela / 2`, com PK 1 retratada como sonda se publicada, e testemunha vazia quando o juiz responde sem prova. Mutantes específicos: data civil, desempate instável, teto removido só do mapa, carga que dá outro dia, exceção avulsa que corta trilha e sonda que substitui a testemunha ou derruba a linha. `app/chamados/tests/test_selo_batida_com_origem.py:99` · `app/chamados/tests/test_c6_p13_sem_banco.py:88` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:423` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:459`

## 5. Contrato da próxima volta e conferência dos laudos

- **Arquivo do próximo pouso parcial:** `app/ponto/tests/test_contract_no_batida_date.py`. Ficam a linha `J → P` do par-relâmpago e seu selo. Saem todos os hunks de produção, as seis remoções J correspondentes, os testes e dublês dessas peças e as alterações de censo em `app/core/tests/test_medida_turno_do_par.py`. O registro da A31 tem **42 J, 14 do motor e 28 fora**. A próxima volta fica em **49 → 48, 14 do motor e 34 fora**, com a célula vermelha. A baixa é reclassificação de um sítio, sem reivindicar uma migração operacional. `app/ponto/tests/test_contract_no_batida_date.py:286` · `app/ponto/tests/test_contract_no_batida_date.py:316` · `app/ponto/t

[truncado em 20000 de 26499 caracteres]

## 12/12 19:58 · sessao 24315ee2c542 · EMENDA-V3-1212-1950 · verificador · origem=Code

RESUMO: verde | proximo: registrar os ajustes de redacao e puxar a habilitacao petrea | onde: x_aval.txt:1 [nao verificado]

## DIVERGÊNCIA DE MÉRITO

**Nenhuma.** A frase sobre reprodução só em memória **define a prova para esse portão e reduz o alcance do texto anterior da LEI-AKITA 6**. A regra viva manda curar na hora todo bug provado no caminho da fatia, sem limitar a forma da prova. O próprio Ronald fez o recorte no aval das 19:50, com a expressão `corte Ronald`. A redação precisa atribuir a redução ao corte e circunscrevê-la à triagem de pouso. `x_aval.txt:1` · `x_proposta_texto.txt:2` · `CLAUDE.md:24` · `CLAUDE.md:199–203` [nao verificado]

**Produtor `[nao verificado]` bloqueia** quando a existência dele decide a classe do achado. Reprodução em memória só pode ir à fila por essa exceção quando a ausência de produtor nas portas pertinentes estiver demonstrada. Uma reprodução pela porta em banco de teste pode cumprir o critério, e dado real também pode demonstrar o bug. O RED, a bateria obrigatória e os demais motivos de bloqueio continuam valendo por si. A existência ou ausência de produtor para um caso concreto das cinco obras fica `[nao verificado]`. `x_aval.txt:1` · `CLAUDE.md:22–25` · `CLAUDE.md:150–154` · `app/docs/LEIS.md:159`

## DIVERGÊNCIA DE REDAÇÃO

| Item do laudo das 18:50 | Situação às 19:50 |
|---|---|
| **1. LEI-AKITA 6** | **Resolvida pelo corte.** O bug provado no caminho entra expressamente no bloqueio. Na gravação, explicitar que a fila exige ausência demonstrada de produtor e que produtor incerto cai em `duvida = bloqueia`. `x_laudo_confere_1850.md:5` · `x_aval.txt:1` · `CLAUDE.md:24–25` |
| **2. CODEX 5(b)** | **Resolvida.** O aval nomeia a fonte, exige conferência e motivo por achado e dá ao opus final a revisão da fila. A redação deve preservar o escopo do 5(e), a reconferência depois da cura e o destino quando o rito dispensa opus. `x_laudo_confere_1850.md:7` · `x_aval.txt:1` · `.claude/skills/cura-e-selos/SKILL.md:38–51` |
| **3. Entrega obrigatória e PRONTO** | **Resolvida.** Entrega contratada e PRONTO entram no bloqueio. A L-096 exige troca inteira onde aplicável. A L-114 dá à bateria pela regra o papel de certificado. A inteira verde segue como portão próprio. `x_laudo_confere_1850.md:9` · `x_aval.txt:1` · `app/docs/LEIS.md:116` · `app/docs/LEIS.md:159` · `.claude/skills/cura-e-selos/SKILL.md:44–45` |
| **4. ESMERIL e L-111** | **Resolvida.** Achado fora do marco segue o ESMERIL. Órfão deixado pela volta sai no mesmo commit, com zero chamador de produção provado, lapidação no sítio, retirada dos testes que o sustentavam e do pendente. A prova de zero chamador é própria da L-111. `x_laudo_confere_1850.md:11` · `x_aval.txt:1` · `.claude/skills/cura-e-selos/SKILL.md:14` · `.claude/skills/cura-e-selos/SKILL.md:23–28` · `app/docs/LEIS.md:139` |
| **5. L-099** | **Resolvida.** CADASTRO e BATIDA vão à lista do admin. Só saldo elegível de ESTRUTURA vira fatia da obra. Escrever `fatia k/N` fora do campo de identidade, como já manda o corte das 16:40. `x_laudo_confere_1850.md:13` · `x_aval.txt:1` · `app/docs/LEIS.md:124` · `app/docs/PROMPTS.md:3847` · `app/docs/RELATO.md:3858` |
| **6. Precedência do aval das 18:40** | **Deixou de se aplicar.** A RETIRA-1212-1851 retirou expressamente os avais das 18:40 e 18:45 sem execução. O das 19:50 substitui o das 18:50. O literal da RETIRA em `logs/` está `[nao verificado]`. `x_laudo_confere_1850.md:15` · `app/docs/PROMPTS.md:3857` · `app/docs/RELATO.md:3712–3713` · `x_aval.txt:1` |
| **7. Formato de saída** | **Continua em parte, como redação.** `proximo:` e `onde:` voltaram, e conferência de aval e opus final ganharam formatos próprios. Falta explicitar `vermelho` na verificação de obra quando outro portão reprova. O contrato vivo já prevê esse estado e o aval preserva os portões. `x_laudo_confere_1850.md:17` · `x_aval.txt:1` · `.claude/skills/codex-e-agentes/SKILL.md:61` |
| **8. “Só por N > 0” e classificação por caminho** | **Continua em parte, como redação.** Escrever “volta de cura **por achado**” e “pousa **com os demais portões satisfeitos**”. A ressalva expressa ao B3 preserva o uso de `mao_unica` no merge. Nomear esse uso junto do rito proporcional resolve o “só” sem mudar a porta. `x_laudo_confere_1850.md:19` · `x_aval.txt:1` · `bin/disjuntor.py:2383–2402` · `.claude/skills/paradas-e-avais/SKILL.md:20–34` |

## OBSERVAÇÃO

**Citações e alcance.** A LÁPIDE 73 existe. O item (1) da linha 817 institui a classificação por caminho. `CLAUDE.md:158–162` contém também a frase antiga sobre bloqueio de mão única e pouso de mão dupla, que a emenda substitui. `bin/mao_unica.py::mao_unica` existe e continua sendo a fonte da classe por caminho. O aval das 19:50 incorpora os pontos da proposta e acrescenta o recorte da prova de produção. O anexo `x_proposta_texto.txt` permite conferir o conteúdo incorporado. A igualdade com o arquivo em `logs/` e o literal do V3 nesse diretório ficam `[nao verificado]`. `x_aval.txt:1` · `x_aval_1850_substituido.txt:1` · `x_proposta_texto.txt:1–2` · `app/docs/LAPIDES.md:807–819` · `app/docs/CORTES.md:646` · `bin/mao_unica.py:220–237`

**O que muda na regra.** Os quatro danos materiais coincidem com o PRINCÍPIO antigo. Julgar o bloqueio por achado, incluir a regressão criada pela volta e aplicar `duvida = bloqueia` são mudanças expressas de rito. L-096, L-114, L-111, ESMERIL e L-099 dão os limites e destinos já escritos. DINHEIRO 1 e 2 valem pela skill, incluindo ESPELHO-ONLINE e a distinção entre exportada guardada e fora da guarda. PARADA 2–4, LAÇO, inteira verde e B3 mantêm suas condições próprias. O corte autoriza mudar a conduta e manda corrigir e registrar redação antes da execução. `x_aval.txt:1` · `CLAUDE.md:158–166` · `CLAUDE.md:181–218` · `app/docs/LEIS.md:116` · `app/docs/LEIS.md:124` · `app/docs/LEIS.md:139–140` · `app/docs/LEIS.md:159–161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39`

### Quem lê `RESUMO`

- **`grava_confere`.** A conferência conserva `RESUMO: verde` ou `RESUMO: vermelho` na primeira linha. O código também reconhece `confere` e só grava verde com prova da chamada real pelo wrapper e hash da resposta. `achado` ou `bloqueia 0` na primeira linha da conferência resultam em `rc=1`. `bin/disjuntor.py:3314` · `bin/disjuntor.py:3564–3574` · `bin/disjuntor.py:3597–3618`
- **Colheita.** Com `N=0` e `M>0`, usar `RESUMO: achado | bloqueia 0 | fila M | proximo: ... | onde: ...`. `achado` faz a sessão abrir o corpo, conferir e registrar os destinos. Com outro portão vermelho, usar `RESUMO: vermelho | bloqueia 0 | fila M | proximo: ... | onde: ...` quando houver zero bloqueio por achado. Nomear o portão no corpo e indicar o próximo passo no cabeçalho. A linha continua legível pelos leitores identificados. Outros leitores ficam `[nao verificado]`. `.claude/skills/codex-e-agentes/SKILL.md:61` · `.claude/skills/relato-e-pendentes/SKILL.md:28–38` · `x_aval.txt:1`
- **LAÇO.** Compara o arquivo em `onde:` e a contagem de bloqueios da mesma obra. Dois zeros comprovados com o mesmo arquivo satisfazem o literal “não tiver caído”. Sem prova de arquivo ou contagem, esse ramo fica `[nao verificado]`. A repetição dos mesmos testes vermelhos em duas inteiras é gatilho independente. Exigir `N>0` para o LAÇO mudaria o corte vigente. `CLAUDE.md:204–213` [nao verificado]
- **B3.** O handback do opus final começa com `APROVADO` ou `REPROVADO`. Se começar com `RESUMO`, o leitor ignora o veredito. O B3 conta uma reprovação final ou três **voltas Codex triadas como procedentes**, conforme a triagem existente. `N` e `M` não são esse contador. A liberação segue o rito próprio, inclusive `ERRO-BOBO` do opus independente na árvore aprovada quando couber. No merge, mão dupla recebe aviso e mão única passa pela decisão do B3. `bin/disjuntor.py:151–154` · `bin/disjuntor.py:688–711` · `bin/disjuntor.py:772–788` · `bin/disjuntor.py:1563–1566` · `bin/disjuntor.py:1843–1853` · `bin/disjuntor.py:2383–2402` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`

### Texto proposto para gravar

**(a) `CLAUDE.md`, PRINCÍPIO 7b.** Substituir o trecho de bloqueio e manter a definição da classificação por caminho e os parágrafos FICA e PROPORCIONAL. `CLAUDE.md:158–166` · `x_aval.txt:1` · `bin/disjuntor.py:2383–2402`

> PRINCIPIO (SIMPLIFICA-V3-2211-1726, emendado pelo corte Ronald EMENDA-V3-1212-1950; historia: LAPIDES.md#lap-73). A CLASSIFICACAO PADRAO por caminho rege o rito proporcional e a aplicacao do B3 no merge. Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio, nao tem volta, e a regressao criada pela volta. Bloqueiam tambem bug provado no caminho da fatia e entrega obrigatoria ou PRONTO da fatia faltante (L-096 e L-114 quando couberem). Para este portao, o corte define a prova da LEI-AKITA 6: reproducao por porta de producao ou dado real. Reproducao so em memoria, com ausencia de produtor nas portas pertinentes demonstrada, segue o destino do saldo. Duvida bloqueia. L-111, ESMERIL e L-099 regem o destino. So saldo elegivel de ESTRUTURA vira fatia da obra. Satisfeitos os portoes, a obra pousa com a lista do que falta. A rede e `bin/deploy.sh` + `git revert`.

**(b) `cura-e-selos`, CODEX 5(b).** Substituir só o inciso (b). `.claude/skills/cura-e-selos/SKILL.md:41–48` · `.claude/skills/cura-e-selos/SKILL.md:23–28` · `x_aval.txt:1` · `app/docs/PROMPTS.md:3847`

> (b) A sessao confere cada achado no escopo do (e), aplica o PRINCIPIO e registra classe, motivo e arquivo:linha. Bloqueio confirmado volta para cura e nova verificacao. Registre no mesmo ato os itens de fila com seu destino e anexe a resposta e a triagem ao opus final, quando exigido. O opus pode devolver item de fila a bloqueio. Sem opus, a sessao registra a lista. `fatia k/N` fica fora da identidade canonica. Por achado, abra nova volta de cura so com N > 0. PARADA 2–4, LACO, inteira verde e B3 valem nos proprios termos. [nao verificado]

**(c) `.claude/agents/verificador.md`.** Acrescentar à instrução de saída. `.claude/agents/verificador.md:8–11` · `.claude/agents/verificador.md:17–22` · `x_aval.txt:1`

> Aplique o PRINCIPIO 7b a cada achado. Registre classe, prova, arquivo:linha e destino. Quando o produtor decidir a classe, cite a porta, o dado ou a prova de ausencia. Produtor incerto: `[nao verificado]`, bloqueia. Confira DINHEIRO 1 e 2 pela skill `dinheiro-e-exportacao`. Na leitura final, revise a fila anexada e diga quais itens voltam a bloqueio. Primeira linha do handback: APROVADO ou REPROVADO. A triagem fica no corpo e os selos B3 e APROVA-DIFF seguem o rito proprio.

**(d) `codex-e-agentes`, CODEX-FECHA-A-VOLTA-VIVA.** Completar o contrato existente aqui. O 5(b) e a colheita remetem a esta fonte. `.claude/skills/codex-e-agentes/SKILL.md:61` · `.claude/skills/relato-e-pendentes/SKILL.md:33–38` · `x_aval.txt:1`

> Na verificacao de obra, a primeira linha do `r.md` usa um destes estados: `verde | fila 0`, `achado | bloqueia 0 | fila M` para M > 0 sem portao vermelho, `bloqueia N | fila M` para N > 0, ou `vermelho | bloqueia N | fila M` quando outro portao reprova. Anteponha `RESUMO: ` e feche com ` | proximo: <passo> | onde: arquivo:linha`. N conta bloqueios por achado e M conta itens de fila. A conferencia de aval conserva `verde|vermelho`. O opus final conserva `APROVADO|REPROVADO` na primeira linha. A colheita abre o corpo em achado, bloqueia, vermelho ou decisao de lei, `!` ou pouso. [nao verificado]

**(e) `app/docs/LAPIDES.md`, LÁPIDE 73.** Acrescentar sob o registro do V3. `app/docs/LAPIDES.md:817–819` · `CLAUDE.md:159–162` · `x_aval.txt:1`

> **Item (1) do V3, texto anterior à EMENDA-V3-1212-1950:** CLASSIFICACAO PADRAO -- diff que toca `ponto/`, `folha/`, fechamento, celula, export ou holerite e MAO UNICA, mao dupla so fora desses caminhos.

Arquivar junto, em citação literal, as duas frases antigas de bloqueio e pouso de `CLAUDE.md:159–160`. Elas também são substituídas pela emenda. `x_aval.txt:1` · `CLAUDE.md:304–307` [nao verificado]

### Selo, autoria e vigência

- **Selo.** Atualizar `bin/tests/claude_md_linhas.ref` no mesmo commit. Com o identificador novo da redação proposta, acrescentá-lo também a `bin/tests/claude_md_regras.ref`. O selo `bin/tests/test_claude_md_regras_preservadas.sh` prova a preservação do texto congelado. Um caso que morde a emenda é retirar `Duvida bloqueia` com a referência da emenda mantida e exigir vermelho. Para provar a triagem, usar o mesmo achado em memória em duas voltas: ausência de produtor demonstrada dá `achado | bloqueia 0 | fila 1`, produtor `[nao verificado]` dá `bloqueia 1`. O mutante que manda ambos à fila deve falhar. A escolha do arquivo do caso funcional fica para a execução. Execução dos selos `[nao verificado]`. `bin/tests/test_claude_md_regras_preservadas.sh:8–12` · `bin/tests/test_claude_md_regras_preservadas.sh:116–138` · `bin/tests/test_claude_md_regras_preservadas.sh:197–205` · `app/docs/LEIS.md:72` · `x_aval.txt:1`
- **Quem constrói.** O Codex constrói `CLAUDE.md`, as duas skills e `.claude/agents/verificador.md` depois do pouso da habilitação pétrea. As duas referências são `bin/` comum e cabem ao Codex. Se o selo funcional nomear um item entregue da lista fechada, segue o rito pétreo, inclusive se for misto. A sessão integra a LÁPIDE 73 e os registros em `app/docs/` no mesmo marco e faz o pouso próprio do instrumento. O opus final independente confere o diff completo e grava `APROVA-DIFF EMENDA-V3-1212-1950 guardado=<sha256>` no laudo da obra. O ajuste em `bin/tests/` aciona a cobrança mecânica no merge, com digest do diff inteiro fora de `app/docs/`. `CLAUDE.md:269–275` · `CLAUDE.md:285–297` · `bin/codex_pergunta.sh:279–302` · `.claude/skills/raias-e-pouso/SKILL.md:46–55` · `.claude/agents/verificador.md:8` · `bin/disjuntor.py:2471–2483` · `bin/disjuntor.py:2532–2567`
- **Quando vale.** A cláusula de autoria já vale. A cópia registra o pouso do texto às 16:20 e ainda traz a recusa do wrapper para `CLAUDE.md` e `.claude/`. A habilitação fica para depois do comboio e só vale após o próprio pouso. Seu pouso posterior está `[nao verificado]`. Obras pétreas abertas antes das 09:50 seguem com opus construtor. `bin/deploy.sh`, `bin/raspar_publico.py`, seus selos exclusivos e `.git*` também ficam com o opus. `CLAUDE.md:289–299` · `app/docs/BACKLOG.md:3308` · `app/docs/RELATO.md:3905` · `bin/codex_pergunta.sh:279–290`
- **As cinco obras.** Minha leitura de implantação é julgar INTERVALO, DIA, SAÍDA, FOLHA e PAR pela emenda **na primeira volta de cada uma após o pouso próprio do instrumento**. O aval dá o corte e manda conferir antes de executar. A expressão “na próxima volta” está no PRONTO do pacote, e o texto não traz vigência antecipada como a que foi registrada no FATIA-NO-NOME. Antes do pouso, as obras andam pelos portões vigentes e pelos seus cortes próprios. A próxima volta efetiva e os laudos das cinco estão `[nao verificado]`. `x_aval.txt:1` · `CLAUDE.md:31–32` · `.claude/skills/raias-e-pouso/SKILL.md:41–49` · `app/docs/RELATO.md:3682–3684` · `app/docs/RELATO.md:3858`

_2560 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
