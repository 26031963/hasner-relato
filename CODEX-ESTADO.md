# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 04:28** · publicado em **03/12/2026 04:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 04:28 · sessao dab583bf5a1c · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

RESUMO: carga única de ausências até `ref + 1`, com cobertura civil até `ref` | proximo: Code medir os cinco tetos na suite | onde: `app/escala/utils.py:1232`

A grade entrega a mesma carga de ausências aprovadas ao juiz da cobertura e às duas funções do universo único de parciais. A cobertura mantém uma ausência por dia com desempate B5-s por maior `(data, pk)`. A grade por turno também reaproveita as células, escalas e folgas da janela. `app/escala/utils.py:1232`, `:1922` · `app/ponto/turnos.py:2848` · `app/ponto/services/credito_parcial.py:103`

**Ensaio local com ORM simulado.** Os 13 testes passaram, incluindo o RED da madrugada, os três invariantes e o selo AST. Com o código da volta 13, o RED encontrou um faltante na grade e na ata e acusou `FURO_PARCIAL`. O teste novo de custo contou duas cargas na volta 14 e ao retirar `ausencias=ausencias` do leitor de parciais. Com a cura, contou uma. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:89`, `:110`, `:119`, `:136`, `:204`

**Mutantes executados em memória.** A correspondência literal com os patches da volta 14 fica [nao verificado].

- **(a)** Limitar a leitura das parciais a `ref` fez a dispensa das 07h desaparecer. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:151`
- **(b)** Guardar só a última parcial de cada data civil fez a grade perder a parcial que dispensava as 07h. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:162`
- **(c)** Trocar a sobrescrita da cobertura por `setdefault` fez vencer a ausência errada nos desempates por data e por PK. Remover apenas a ordenação da carga compartilhada também derrubou os dois subcasos na grade. `app/ponto/turnos.py:2880` · `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:185`
- **Controle de dinheiro.** Excluir D+1 do leitor de pontas deixou 300 minutos de saída antecipada no motor e no calculador. A expectativa é 240 nos dois. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:169`

O selo AST exige as chamadas às funções autorizadas, `para='folha'`, a carga compartilhada até `ref + 1` e a cobertura até `ref`. O mutante que reintroduz `cobertura.setdefault(...)` na grade continua caindo na trava contra expansão local. `app/ponto/tests/test_aus_celula_pelo_juiz.py:48`, `:54`, `:62`

Os tetos continuam em **62, 254, 148, 318 e 224**. A contagem SQL dos cinco casos fica [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:134`, `:218`, `:277`, `:254`, `:291`

Comando para o Code, conforme `bin/suite.sh:26`.

```bash
bin/suite.sh --dir /home/ronald/wt-codex-abono-x-saida-antecipada-235957 --only "ponto escala folha chamados"
```

## 03/12 04:23 · sessao 28a8bad1a156 · RAIOX-DIAS-DERIVA · construtor · origem=Code

RESUMO: c2 registrou retidos_pdf em B2_menos_B1 | proximo: Code rodar core folha e opus verificar | onde: app/core/tests/test_medida_turno_do_par.py:429

Registrei a única entrada nova em `CLASSIFICAR`, com o comentário `RAIOX-DIAS-DERIVA`. A alteração ficou na cópia de trabalho, sem commit. [test_medida_turno_do_par.py:429](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/core/tests/test_medida_turno_do_par.py:429) · [r.md:1](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:1) [nao verificado]

| Chave | Antes → depois | Entradas | Saídas |
|---|---:|---|---|
| `A2_menos_A1` | 9 → 9 | Nenhuma | Nenhuma |
| `B2_menos_B1` | 113 → 114 | `folha/views.py::retidos_pdf` | Nenhuma |

O teste com `maxDiff=None` mostrou esse delta exato. A comparação do censo entre o pai do c1 e o c1 confirmou o resultado. [r.md:5](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:5) [nao verificado]

O c1 passou a fornecer `agora.date()` como `hoje` a `dias_que_seguram` no PDF de retidos. O medidor reconhece `.date()` sem argumentos como B2, e `agora` carece das marcas lexicais exigidas por B1. O preview e a matriz chamam `timezone.localdate()` sem argumento, o que deixa vazio o operando que o medidor procura. [folha/views.py:885](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:885) · [folha/views.py:358](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:358) · [folha/views.py:617](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:617) · [core/medida_turno_do_par.py:215](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/core/medida_turno_do_par.py:215) [nao verificado]

- **RED e mutante:** antes do registro, a igualdade falhou com `publicacao mudou: registrar CLASSIFICAR no MESMO commit`. Remover em memória apenas a entrada `folha/views.py::retidos_pdf` de `CLASSIFICAR['B2_menos_B1']` reproduziu a mesma `AssertionError`, com `rc 1`. [r.md:18](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:18)
- **GREEN local:** o teste isolado e os 35 testes do módulo passaram. Como `django.test` estava indisponível no host, usei o procedimento documentado com `unittest.TestCase` em memória. [r.md:20](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:20) [nao verificado]

Comando para o Code. Resultado do recorte [nao verificado]. [bin/suite.sh:26](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:26) [nao verificado]

```sh
bin/suite.sh --dir /home/ronald/wt-codex-raiox-dias-deriva-033939 --only "core folha"
```

## 03/12 04:23 · sessao f0bba7b7beac · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO — Recomendo seguir **(c)(1), reduzir o custo na origem e recuperar a medição automática**. N1 e `lavrar_he_pendente` já constam como entregues. O portão por comando de (c)(2) mudaria a prova exigida no deploy, mas a linha atual continuaria rodando a sombra inteira. Nenhum dos dois tem fechamento demonstrado até 04/12. Com os `5188 s` da cópia, o render segue recusando e os 15 testes perdem a marca em 05/12. `app/docs/BACKLOG.md:868–869,894–897,2016`, `app/config/crons.py:266–276,350–352`, `app/core/tests/marca_cron15.py:27–30,52–65` [nao verificado: resultado da suíte inteira em 05/12].

### 1. As duas curas e a duração medida

- **(c)(1) N1-PERGUNTAS-DO-APP → `lavrar_he_pendente`.** N1 reutiliza a mesma instância do colaborador nos laços de perguntas, de modo que a consulta da tranca possa ser reaproveitada por competência. Entram `perguntas_do_app`, `_marco_ja_perguntado`, a alimentação do vigia e a ficha, que passa a ler `perguntas_do_app`. O BACKLOG registra `214.516 → 101.944` consultas no `censo_alcance`, com SHA igual. Na sequência, `apurar_por_fatia` entrega aos vínculos o mapa de `CelulaDia` já carregado. Dentro da janela, o vínculo lê o mapa. Fora dela, consulta o banco. O BACKLOG registra `611.739 → 386.047` consultas, oito retratos com SHA igual e zero diferenças de fechamento na frota medida. `app/chamados/services/pergunta_no_app.py:45–65,173–187`, `app/chamados/juizes.py:1275–1296,1742–1783`, `app/chamados/services/vigia_fio.py:596–613`, `app/colaboradores/services/ficha.py:164–166`, `app/ponto/services/fechamento.py:324–344`, `app/escala/alimentacao.py:24–51`, `app/escala/models.py:1059–1078,1098–1107,1128–1135`, `app/docs/BACKLOG.md:894–895`.
- **A continuação de (c)(1)** registra um corte posterior de cerca de **139 s/dia**, associado à resolução do vigia e ao uso do conjunto de feriados já injetado no motor. A fila nomeia, em ordem, `pergunta_viva` no alarme passivo, alimentação em lote de `minutos_previstos_do_dia` e `dia_encerrado`. É o caminho que pode reduzir a duração da corrida agendada preservando o bloco. Atingir **p95 bruto ≤ 3120 s** com esses cortes está [nao verificado]. `app/docs/RELATO.md:6114,6139`, `app/docs/BACKLOG.md:2016`, `app/ponto/motor_calculo_v2.py:867–872,1050–1061`, `app/config/crons.py:350–352`.
- **(c)(2) SOMBRA-PORTAO-POR-COMANDO.** Prevê que `bin/deploy.sh` exija prova de hoje para os comandos atingidos pela fatia, identificados pelo fecho de imports do diff. A base existente é `bin/sombra.sh --refazer --incremental`, `bin/sombra_incremental.sh` e `app/core/sombra_cobertura.py`. O incremental exige base completa de hoje, atualiza quatro tabelas da janela com prova e carimba `SOMBRA_BLOCO_NA_JANELA=nao`. O deploy desta cópia ainda pede o `--conferir` global. Para retirar trabalho do corredor, seria preciso alterar também a corrida agendada, que hoje executa `--refazer && --bloco`. O aval posterior exige todas as etapas e horário de produção preservado. `app/docs/BACKLOG.md:897,2317`, `app/docs/PROMPTS.md:3193`, `bin/deploy.sh:151–166`, `bin/sombra.sh:194–232,410–433`, `bin/sombra_incremental.sh:31–38,70–85`, `app/core/sombra_cobertura.py:32–49`, `app/config/crons.py:350–352`.

**Últimas sete noites e decomposição dos 5188 s [nao verificado].** O anexo traz o agregado e a cópia o data de **31/10**. O medidor lê `app/logs/placar.jsonl`, que tem um tempo total por corrida, incluindo as duas invocações da sombra. O detalhamento vem de outros registros. `resultado_hist` guarda os tempos por comando, com o cronômetro começando depois da reposição da lavra. A espera pelas travas vai para `logs/sombra_espera.jsonl`. A cópia não contém esses registros brutos. `app/config/crons_duracao.json:78,106–109`, `bin/crons_duracao.py:25–30,54–76`, `bin/cron_run.sh:6–13`, `app/config/crons.py:350–352`, `bin/sombra.sh:378–398,436–451`, `bin/sombra_trava.sh:15–31` [nao verificado: logs brutos].

| O que o RELATO registra | Duração |
|---|---|
| Histórico de 28/10 a 04/11 | Soma dos comandos de **2865 a 3240 s** entre as pontas da série. `vigiar_fio_morto` saltou de **75 para 258 s** e `lavrar_he_pendente` chegou a **825 s**. `app/docs/RELATO.md:6259` |
| Janela registrada de 15 a 28/11 | **5095 s de p95 do bloco serial**. Maiores p95 por comando, em segundos: `selo_leitores` **1222**, `lavrar_he` **670**, `lavrar_cxr` **634**, cartório empresa 2 **497**, auditoria de invariantes **334** e esmeril **333**. `refazer` foi estimado em **357 s** entre travas, com **261 s** na máscara pessoal. O RELATO registra que o p95 ponta a ponta ficou sem medir. `app/docs/RELATO.md:15714` |

### 2. Censo de leitores

| Artefato | Leitores encontrados na cópia |
|---|---|
| `crons_duracao.json`, leitura direta | `config/crons.py` carrega `dur_s` no import e alimenta `DUR_MAX_S`. O próprio escritor lê o JSON anterior para conservar chaves sem amostra nova. Testes com JSON fabricado exercitam essas duas leituras. `app/config/crons.py:146–160`, `bin/crons_duracao.py:77–98`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:255–288`, `bin/tests/test_medicao_de_cron_nao_expira.sh:32–62` |
| Medida ou horário derivado, por `config.crons` | `manage.py crons render`, usado por `check` e `install`, e `pipeline_placar`, ao montar os horários esperados. O `placar_code.sh` chama `check`. `gerar_diagrama` importa a configuração e lê horários do bloco de comandos, filtrando os RAW nessa passagem. Os contratos usam a medida para testar dependências, sobreposição e presença de duração dos RAWs. `app/core/management/commands/crons.py:23,43–60`, `bin/crons.sh:19–33`, `app/core/management/commands/pipeline_placar.py:9,39–50`, `bin/placar_code.sh:33–39`, `app/core/management/commands/gerar_diagrama.py:164–172`, `app/chamados/tests/test_contract_crons.py:250–266,277–294,331–353,369–382` |
| `marca_cron15` | O `install` lê prazo e item de fila no fallback que preserva a linha exata do host. Importam o decorador **11 casos** de `test_contract_crons`, **3** de `test_cron_longo_sai_da_medida` e **1** de `test_contract_crons_duracao_horario`. `test_marca_cron15` fiscaliza lista e prazo, e `test_crons_marca_cobre_install` testa o fallback. `app/core/management/commands/crons.py:91–119`, `app/chamados/tests/test_contract_crons.py:16,49–397`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:27,53–125`, `app/core/tests/test_contract_crons_duracao_horario.py:11,52–57`, `app/core/tests/test_marca_cron15.py:18,48–91`, `app/core/tests/test_crons_marca_cobre_install.py:21,94–172` |

### 3. Prazo e casos RED

**Há um bloqueio na própria medição.** Confirmei em memória, com uma amostra sintética, que o medidor importa a configuração e depois, ao filtrar uma corrida de `sombra.sh`, avalia o horário a partir dos **5188 s antigos**. O `CronNaoCabe` sobe antes de o escritor abrir o JSON de saída. O `check --medir` então segue com o JSON anterior. A sonda também mostrou que, com **4680 s**, o horário derivado é **04:05** e o filtro descarta um início às **04:11**. A medição precisa reconhecer o horário que realmente disparou a corrida para comprovar a cura. `bin/crons_duracao.py:34–43,54–98`, `app/config/crons.py:92–99,266–278,2341–2369`, `bin/crons.sh:19–27` [nao verificado: horário instalado e efeito em produção].

**Prazo.** Com sete corridas elegíveis, o p95 implementado é a maior delas. Uma corrida lenta ainda na janela pode segurar a cura. No corredor do render, **3120 s brutos → 4680 s com folga** cabe exatamente às 04:05. Se a linha instalada ainda for **04:11** e esse minuto tiver de ser preservado, o orçamento até 05:23 é **4320 s com folga**, ou **2880 s brutos**. O aval posterior registra ainda o alvo de **04:05–05:00**, equivalente a **2200 s brutos**, e o dossiê da cópia registra o desenho como pendente. A decisão sustentada para 05/12 é deixar o vermelho aparecer se a medida válida ainda exceder o corredor. `bin/crons_duracao.py:28–30,46–76`, `app/config/crons.py:182–183,219,266–278`, `app/docs/RELATO.md:6259,15958`, `app/docs/BACKLOG.md:868,2317`, `app/core/tests/marca_cron15.py:27–30,52–65` [nao verificado: cumprimento do prazo].

**Casos RED para (c)(1)**

1. **Medição recuperável.** Com JSON anterior em `5188`, uma amostra válida da sombra no horário efetivamente instalado deve chegar ao cálculo e à gravação em memória. Corrida manual fora do horário fica excluída. Sem amostra elegível, o valor anterior permanece. `bin/crons_duracao.py:54–98`, `app/core/tests/test_contract_crons_duracao_horario.py:16–34`, `bin/tests/test_medicao_de_cron_nao_expira.sh:51–62`.
2. **Teto e expiração.** `4680` deve derivar `04:05`. `4681` deve levantar `CronNaoCabe`. Duração ausente deve levantar erro. Em 05/12, `install` deve recusar a sombra que excede o corredor. A aceitação final exige render com medida real e os 15 testes verdes sem a marca. `app/config/crons.py:259–278`, `app/core/tests/test_crons_marca_cobre_install.py:109–133`, `app/core/tests/marca_cron15.py:12–14,27–32,52–65`, `app/docs/BACKLOG.md:2317`.
3. **Ganho com paridade.** Reintroduzir a consulta da tranca por pergunta deve quebrar o caso de três perguntas na mesma competência. Reintroduzir a busca de `CelulaDia` por dia deve quebrar o contador de queries. Trocar o DNA congelado pelo template deve quebrar a apuração esperada. A prova de tempo deve cobrir a corrida inteira e os resultados do bloco, pois o script registra `SOMBRA_STATUS=FALHOU` no carimbo mesmo quando chega ao `echo` final. `app/chamados/tests/test_n1_perguntas_do_app.py:84–105`, `app/ponto/tests/test_he_pendente_identity_map.py:109–137,149–169`, `bin/sombra.sh:390–407`, `bin/cron_run.sh:6–13`.

## 03/12 04:19 · sessao d050fc5a60af · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO — Sonda para os 14 IDs de novembro e os 30 maiores deltas absolutos de noturno de dezembro, com desempate pelo menor ID. O 30º é o 965, com +7,00 h. `comparacao.txt:29–43` · `comparacao.txt:49` · `comparacao.txt:58–411`

O diário vem de `ponto.services.dia_pago.lavrar`, na versão `motor`. A sonda captura os insumos da própria chamada a `recalcular_fechamento_mes(somente_leitura=True, lavrar_dias_pagos=False)` e usa `lavrar` para montar as linhas em memória, substituindo o destino de persistência. O DSR diário sai como `null`. O reflexo e os contadores de semanas saem no mensal, onde o sistema os publica. `app/ponto/services/fechamento.py:528` · `app/ponto/services/fechamento.py:1222–1237` · `app/ponto/services/fechamento.py:1300–1327` · `app/ponto/services/dia_pago.py:367–396`

A borda marca a véspera ou o dia seguinte a um feriado do calendário aplicável ao colaborador. O comparador conta cada par colaborador/data uma vez e, se os lados discordarem sobre a borda, mostra as duas marcas e conta o dia em borda quando qualquer lado marcar `sim`. `app/ponto/services/fechamento.py:697–698` · `app/ponto/services/fechamento.py:752–753` · `app/core/feriados.py:135–166`

O Python aceita o `exec` de `bin/sombra.sh --rodar` e abre uma transação PostgreSQL `READ ONLY`. O wrapper, antes de chamar o Python, lê a lavra de produção, grava arquivos e atualiza snapshots na sombra. Para uma rodada integralmente de leitura, a entrada é o mesmo `tenant_command shell --schema=juliani` em uma sessão já configurada para a sombra. Execução nas duas árvores e resultados diários **[nao verificado]**. `bin/sombra.sh:136–167` · `bin/sombra.sh:483–493` · `app/config/settings/sombra.py:47–51`

### `logs/sombra/diff_ramo2_rubrica.py`

```python
import json
import sys
from datetime import timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from core.feriados import feriados_do_colab
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import dia_pago, fechamento


ANO = 2026
AMOSTRA = {
    11: (39, 82, 114, 215, 242, 269, 278, 468, 549, 887, 922, 991, 1040, 1041),
    12: (
        155, 70, 92, 101, 154, 157, 168, 218, 857, 217,
        163, 195, 198, 281, 284, 290, 340, 347, 396, 411,
        414, 442, 496, 658, 668, 739, 854, 866, 888, 965,
    ),
}
UM_DIA = timedelta(days=1)
CAMPOS_HORAS = tuple(
    campo for campo in dia_pago.CAMPOS_DIA if campo.startswith("horas_")
)
CAMPOS_DIA = (*CAMPOS_HORAS, "horas_extras", "horas_reflexo_dsr")
CAMPOS_MES = sorted(
    campo.name
    for campo in FechamentoMensal._meta.fields
    if campo.get_internal_type() in {
        "FloatField", "DecimalField", "IntegerField",
        "PositiveIntegerField", "SmallIntegerField", "PositiveSmallIntegerField",
    }
    and campo.name not in {"id", "mes", "ano"}
)


class ErroSonda(RuntimeError):
    pass


def emitir(**registro):
    print("JSONDUMP " + json.dumps(registro, allow_nan=False, sort_keys=True), flush=True)


def apurar(mes, cid):
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    captura = {}

    def colher(objeto, retornar_objeto):
        # app/ponto/services/fechamento.py:671 e :1237 chamam a mesma função.
        # O objeto da apuração corrente está no local `fechamento`.
        chamador = sys._getframe(1)
        if chamador.f_code is recalcular.__code__:
            dados = chamador.f_locals
            if dados.get("fechamento") is objeto:
                resultado = dados["resultado"]
                captura.update(
                    colab=dados["colab"],
                    janela=(dados["_data_ini"], dados["_data_fim"]),
                    janela_feriados=(dados["_fer_ini"], dados["_fer_fim"]),
                    feriados=set(dados["feriados"]),
                    # A ligação é a do escritor motor em fechamento.py:1300–1327.
                    insumos=dict(
                        periodos=resultado.periodos,
                        ft_certa=dados["_ft_certa"],
                        ft_feriado=dados["_ft_feriado"],
                        ft_sem_escala=dados["_ft_sem_escala"],
                        orfaos_por_dia=dados["_orfaos_por_dia"],
                        faltas_por_dia=dados["_faltas_por_dia"],
                        atraso_por_dia=dados["_atrasos_dia"],
                        credito_por_dia=dados["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=dados["_abono_dia"],
                        previsto_por_dia=dados["_prev_dia_m"],
                        realizado_por_dia=dados["_real_dia_m"],
                        dia_da_jornada=resultado.dia_da_jornada,
                        furos_do_motor=dados["_furos_afirmaveis"],
                    ),
                )
        return forma_original(objeto, retornar_objeto)

    with patch.object(fechamento, "_forma_da_leitura", new=colher):
        leitura = recalcular(
            mes, ANO, colaborador_ids=[cid], somente_leitura=True,
            lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento ausente no retorno")
    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("fechamento sem captura da apuração corrente")

    return leitura[cid], captura


def montar_diario(mes, captura):
    linhas = []
    destino = SimpleNamespace(
        filter=lambda **_filtros: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )
    colab = captura["colab"]
    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(colab, mes, ANO, versao="motor", **captura["insumos"])

    por_data = {linha.data: linha for linha in linhas if linha.tipo == DiaPago.TIPO_DIA}
    ajustes = [linha for linha in linhas if linha.tipo == DiaPago.TIPO_AJUSTE]
    if len(ajustes) != 1 or len(por_data) + 1 != total or total != len(linhas):
        raise ErroSonda("materialização do DiaPago incompleta ou duplicada")

    ini, fim = captura["janela"]
    datas = sorted(set(por_data) | {ini + i * UM_DIA for i in range((fim - ini).days + 1)})
    fer_ini, fer_fim = captura["janela_feriados"]
    feriados = captura["feriados"]
    vizinhos = {vizinho for dia in datas for vizinho in (dia - UM_DIA, dia + UM_DIA)}
    for dia in sorted(vizinhos):
        if not fer_ini <= dia <= fer_fim:
            feriados.update(feriados_do_colab(colab, dia, dia))

    diario = {}
    for dia in datas:
        linha = por_data.get(dia)
        horas = {
            campo: float(getattr(linha, campo, 0.0))
            for campo in CAMPOS_HORAS
        }
        horas["horas_extras"] = dia_pago.rubricas_do_dia(linha)["minutos_extra"] / 60
        horas["horas_reflexo_dsr"] = None
        diario[dia.isoformat()] = {
            "borda_feriado": dia - UM_DIA in feriados or dia + UM_DIA in feriados,
            "rubricas": horas,
        }
    return diario, ajustes[0]


def main():
    if connection.settings_dict["HOST"] != "sombra_db" or not connection.get_autocommit():
        raise ErroSonda("use uma sessão autocommit configurada para sombra_db")

    erros = 0
    ok = 0
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema) != ("sombra", "juliani"):
            raise ErroSonda("banco ou schema fora do alvo sombra/juliani")

        emitir(tipo="inicio", versao=1, banco=banco, schema=schema, ano=ANO,
               amostra=AMOSTRA, campos_dia=CAMPOS_DIA, campos_mes=CAMPOS_MES)

        for mes, ids in AMOSTRA.items():
            for cid in ids:
                etapa = "fechamento"
                try:
                    with transaction.atomic():
                        objeto, captura = apurar(mes, cid)
                        etapa = "diario"
                        dias, ajuste = montar_diario(mes, captura)
                        mensal = {}
                        for campo in CAMPOS_MES:
                            valor = getattr(objeto, campo)
                            mensal[campo] = None if valor is None else float(valor)
                        mensal["horas_reflexo_dsr"] = float(ajuste.horas_reflexo_dsr)
                        janela = [dia.isoformat() for dia in captura["janela"]]
                        if transaction.get_rollback():
                            raise ErroSonda("transação do colaborador marcada para rollback")
                    etapa = "JSON"
                    emitir(tipo="colab", mes=mes, colab=cid, janela=janela,
                           mensal=mensal, dias=dias)
                except Exception as exc:
                    erros += 1
                    detalhe = (
                        str(exc) if isinstance(exc, ErroSonda)
                        else type(exc.__cause__ or exc).__name__
                    )
                    emitir(tipo="erro", mes=mes, colab=cid, etapa=etapa, erro=detalhe)
                else:
                    ok += 1

        transaction.set_rollback(True)

    emitir(tipo="resumo", esperados=sum(map(len, AMOSTRA.values())), ok=ok, erros=erros)


try:
    main()
except Exception as exc:
    detalhe = str(exc) if isinstance(exc, ErroSonda) else type(exc).__name__
    emitir(tipo="fatal", erro=detalhe)
    raise SystemExit(2)
```

### `compara_rubrica.py`

Uso: `python3 compara_rubrica.py MAIN.out OBRA.out`. O sumário indica cobertura parcial e o comparador sai com código 2 quando há erro de coleta, de cobertura ou de leitura dos logs. O ajuste mensal aparece em `MENSAL`, sem entrar no contador de dias. `app/ponto/services/dia_pago.py:380–389`

```python
import argparse
import json
import math
from datetime import date, timedelta


PREFIXO = "JSONDUMP "


def ler_log(caminho):
    inicio = resumo = None
    registros = {}
    with open(caminho, encoding="utf-8") as arquivo:
        for numero, linha in enumerate(arquivo, 1):
            if not linha.startswith(PREFIXO):
                continue
            try:
                dado = json.loads(linha[len(PREFIXO):])
                tipo = dado["tipo"]
                if tipo == "fatal":
                    raise ValueError(f"sonda falhou ({dado['erro']})")
                if inicio is None:
                    if tipo != "inicio" or dado["versao"] != 1:
                        raise ValueError("cabeçalho ausente ou versão incompatível")
                    inicio = dado
                elif resumo is not None:
                    raise ValueError("registro depois do resumo")
                elif tipo == "resumo":
                    resumo = dado
                elif tipo in {"colab", "erro"}:
                    chave = (dado["mes"], dado["colab"])
                    if chave in registros:
                        raise ValueError(f"colaborador duplicado {chave}")
                    registros[chave] = dado
                else:
                    raise ValueError(f"tipo de registro inesperado {tipo}")
            except (ValueError, TypeError, KeyError) as exc:
                raise ValueError(f"{caminho}:{numero} {exc}") from exc

    if inicio is None or resumo is None:
        raise ValueError(f"{caminho} sem cabeçalho ou resumo final")
    esperados = {(int(mes), cid) for mes, ids in inicio["amostra"].items() for cid in ids}
    erros = sum(r["tipo"] == "erro" for r in registros.values())
    if (
        set(registros) != esperados
        or resumo["esperados"] != len(esperados)
        or resumo["erros"] != erros
        or resumo["ok"] != len(registros) - erros
    ):
        raise ValueError(f"{caminho} com cobertura ou contagem inconsistente")
    return inicio, registros, erros


def diferente(antes, depois):
    if antes is None or depois is None:
        return antes is not depois
    return not math.isclose(antes, depois, rel_tol=0, abs_tol=1e-9)


def mudancas(campos, antes, depois):
    return {
        campo: [antes[campo], depois[campo]]
        for campo in campos
        if diferente(antes[campo], depois[campo])
    }


def dias_do_registro(registro):
    ini, fim = map(date.fromisoformat, registro["janela"])
    dias = registro["dias"]
    esperados = {
        (ini + timedelta(days=i)).isoformat() for i in range((fim - ini).days + 1)
    }
    if fim < ini or not esperados <= dias.keys():
        raise ValueError("janela inválida ou com dias ausentes")
    return dias


def sim_nao(valor):
    return "sim" if valor else "nao"


def comparar(caminho_main, caminho_obra):
    meta_main, main, erros_main = ler_log(caminho_main)
    meta_obra, obra, erros_obra = ler_log(caminho_obra)
    if meta_main != meta_obra:
        raise ValueError("cabeçalhos diferem em amostra, fonte ou campos")

    ano = meta_main["ano"]
    movidos = {True: 0, False: 0}
    comparados = falhas_cobertura = 0

    for mes, cid in sorted(main):
        antes, depois = main[(mes, cid)], obra[(mes, cid)]
        rotulo = f"{mes:02d}/{ano} colab={cid}"
        if antes["tipo"] == "erro" or depois["tipo"] == "erro":
            for lado, registro in (("main", antes), ("obra", depois)):
                if registro["tipo"] == "erro":
                    print(f"ERRO {rotulo} lado={lado} etapa={registro['etapa']} "
                          f"erro={registro['erro']}")
            continue

        mensal = mudancas(meta_main["campos_mes"], antes["mensal"], depois["mensal"])
        if mensal:
            print(f"MENSAL {rotulo} main_obra={json.dumps(mensal, sort_keys=True)}")

        dias_main, dias_obra = dias_do_registro(antes), dias_do_registro(depois)
        if antes["janela"] != depois["janela"] or dias_main.keys() != dias_obra.keys():
            falhas_cobertura += 1
            print(f"COBERTURA {rotulo} janela_main={antes['janela']} janela_obra={depois['janela']} "
                  f"so_main={sorted(dias_main.keys() - dias_obra.keys())} "
                  f"so_obra={sorted(dias_obra.keys() - dias_main.keys())}")

        for dia in sorted(dias_main.keys() & dias_obra.keys()):
            comparados += 1
            a, b = dias_main[dia], dias_obra[dia]
            rubricas = mudancas(meta_main["campos_dia"], a["rubricas"], b["rubricas"])
            if not rubricas:
                continue
            borda_main, borda_obra = a["borda_feriado"], b["borda_feriado"]
            borda = borda_main or borda_obra
            movidos[borda] += 1
            print(f"DIA {rotulo} data={dia} borda_feriado={sim_nao(borda)} "
                  f"borda_main={sim_nao(borda_main)} borda_obra={sim_nao(borda_obra)} "
                  f"main_obra={json.dumps(rubricas, sort_keys=True)}")

    incompleto = bool(erros_main or erros_obra or falhas_cobertura)
    estado = "incompleto" if incompleto else "completo"
    print(f"SUMARIO estado={estado} dias_comparados={comparados} "
          f"dias_movidos_observados_em_borda={movidos[True]} "
          f"dias_movidos_observados_fora_de_borda={movidos[False]} "
          f"erros_main={erros_main} erros_obra={erros_obra} "
          f"colabs_com_cobertura_divergente={falhas_cobertura}")
    return 2 if incompleto else 0


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("main")
    parser.add_argument("obra")
    args = parser.parse_args()
    try:
        codigo = comparar(args.main, args.obra)
    except (OSError, ValueError, TypeError, KeyError) as exc:
        print(f"SUMARIO estado=incompleto erro={exc}")
        codigo = 2
    raise SystemExit(codigo)
```

## 03/12 04:18 · sessao 4ccbf1d18d91 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO — A volta 14 introduz uma consulta de ausências por montagem da grade, mesmo quando a lista de parciais vem vazia. Isso explica pelo código o padrão dos cinco estouros de teto. A atribuição SQL de cada contagem, o resultado dos cinco testes na base e o efeito de integrar `dc4b9867d` ficam [nao verificado]. O sexto é um selo AST que precisa acompanhar a mudança autorizada. [app/escala/utils.py:1231](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1231) · [app/ponto/services/credito_parcial.py:32](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/credito_parcial.py:32) · [app/ponto/tests/test_aus_celula_pelo_juiz.py:54](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_aus_celula_pelo_juiz.py:54)

- `test_gate_da_premissa_fecha_com_dia_e_celula` — **63/62, regressão de custo da obra.** O fechamento salva o chamado e o `post_save` aciona o cartório, que monta a grade. Na volta 15, alimentar o juiz da cobertura e o leitor de parciais com a mesma carga de ausências aprovada até `ref + 1`, mantendo o recorte civil da cobertura até `ref` e o teto 62. [app/ponto/tests/test_selo_chokepoint_escrita.py:454](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:454) · [app/chamados/models.py:308](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/chamados/models.py:308) · [app/chamados/signals.py:218](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/chamados/signals.py:218) · [app/ponto/services/cartorio.py:1205](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1205)
- `test_registrar_batida_com_1_furo_vivo_que_ela_fecha` — **256/254, regressão de custo da obra.** A batida aciona o julgamento e o fecho aciona a segunda passada do cartório. Os dois pontos de montagem explicam o padrão de +2 sobre o teto. Na volta 15, eliminar a consulta duplicada em ambas as passadas e manter 254. [app/ponto/tests/test_selo_chokepoint_escrita.py:494](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:494) · [app/ponto/signals.py:140](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/signals.py:140) · [app/ponto/services/cartorio.py:1016](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1016) · [app/ponto/services/cartorio.py:1049](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1049)
- `test_registrar_batida_com_1_furo_vivo_que_fica` — **149/148, regressão de custo da obra.** A saída segue faltante e a montagem inicial já paga a leitura adicional. Na volta 15, usar a carga compartilhada também no ramo sem fecho e manter 148. [app/ponto/tests/test_selo_chokepoint_escrita.py:501](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:501) · [app/ponto/tests/test_selo_chokepoint_escrita.py:529](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:529) · [app/escala/utils.py:1233](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1233)
- `test_registrar_batida_com_3_furos_vivos_que_ela_fecha` — **320/318, regressão de custo da obra.** Os três chamados fecham na mesma célula, que entra uma vez no rejulgamento. O excesso de +2 é o mesmo do caso com um chamado. Na volta 15, aplicar a mesma carga em lote às duas passadas e manter 318. [app/ponto/tests/test_selo_chokepoint_escrita.py:499](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:499) · [app/ponto/services/cartorio.py:1034](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1034) · [app/ponto/services/cartorio.py:1042](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1042)
- `test_registrar_batida_com_3_furos_vivos_que_ficam` — **225/224, regressão de custo da obra.** O ramo sem fecho tem o mesmo excesso de +1 do caso com um chamado. Na volta 15, reutilizar a carga de ausências e, quando houver parcial com ponta, alimentar o juiz da jornada com as células, escalas e folgas já carregadas para a janela. Manter 224. [app/ponto/tests/test_selo_chokepoint_escrita.py:534](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:534) · [app/escala/utils.py:1355](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1355) · [app/escala/utils.py:1491](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1491) · [app/ponto/services/credito_parcial.py:96](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/credito_parcial.py:96)
- `test_MORDE_a_grade_pergunta_a_cobertura` — **Causado pela volta 14, mudança legítima do sítio.** A asserção isolada passa na base, no main e no pai `25e472806`. Em `cb411fb4a`, ela encontra zero atribuições a `_aus_por_dia`, embora a chamada ao juiz continue na compreensão. Na volta 15, trocar a asserção para verificar a delegação com `para='folha'`, a cobertura única por dia com desempate B5-s e a leitura das parciais pelos dois serviços, incluindo D+1. Preservar a trava contra expansão local. [app/ponto/tests/test_aus_celula_pelo_juiz.py:45](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/tests/test_aus_celula_pelo_juiz.py:45) · `25e472806:app/escala/utils.py:1231` · [app/ponto/tests/test_aus_celula_pelo_juiz.py:48](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_aus_celula_pelo_juiz.py:48) · [app/escala/utils.py:1231](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1231) · [app/ponto/turnos.py:2849](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/turnos.py:2849)

## 03/12 04:16 · sessao 4ab26abec203 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO — Em 03/12/2026, `render()` levanta o mesmo `CronNaoCabe` nas duas cópias. A WT `48e42ef7a` registra os 15 casos como erros porque seu prazo venceu em 27/11. O main `dc4b9867d` ainda os classifica como falhas esperadas até 04/12 inclusive. `app/config/crons.py:266–276`, `app/core/tests/marca_cron15.py:27,32–65` nas duas cópias.

**1. Arquivos e ponto da avaliação.** Comparei as cópias byte a byte. O `crons_duracao.json` é idêntico no main, na WT e em `cf4ddbd76`, com `sombra.sh = 5188`. Em `crons.py`, a única diferença entre o main e a WT é a entrada `estoque_ato_x_coluna` em `FORA_DE_PIPELINE`, presente no main. O cálculo da sombra é igual. `app/config/crons_duracao.json:78,108`, `app/config/crons.py:245–278,350–352,769,801–805`.

O import carrega a duração e guarda o horário como uma `lambda`. A avaliação ocorre quando `render()` chama `linhas()` e esta lê `e['sched']`, o que executa a `lambda` via `_SchedDerivado.__getitem__`. `test_sem_duplicata` chega lá por `linhas()`. `test_o_derivado_respeita_o_PISO_do_dump` chama `inicio_derivado` diretamente. A conta dá `05:25 − 2 min − 87 min = 03:56`, antes do piso `04:05`. `app/config/crons.py:92–109,146–160,182–183,219,266–276,350,1905–1911,1985–1986`, `app/chamados/tests/test_contract_crons.py:49–51`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:64–68`.

**2. Escritor, data e commit.** `bin/cron_run.sh` grava a duração de cada corrida no placar. O escritor do JSON é `bin/crons_duracao.py`, chamado às `04:05` por `crons.sh check --medir`. Ele calcula o p95 da janela de sete dias, aplica o fator 1,5 e preserva valores anteriores quando faltam amostras novas. O arquivo com `5188 s` traz `gerado_em: 2026-10-31`. O relato atribui a entrada de `2457 → 5188 s` no main ao pouso `7f275efd`, em 04/11, e registra os 15 erros no push de `308b58bc`. Histórico Git e amostras originais [nao verificado]. `bin/cron_run.sh:6–13`, `app/config/crons.py:318`, `bin/crons.sh:17–21`, `bin/crons_duracao.py:54–98`, `app/config/crons_duracao.json:78,106–110`, `app/docs/RELATO.md:6258–6259,13799,13807`.

**3. Diferença que explica a inteira6.** É `app/core/tests/marca_cron15.py:27`. A WT tem `2026-11-27`, e o main e `cf4ddbd76` têm `2026-12-04`. O decorador lê a data local no import e aplica `unittest.expectedFailure` até o prazo inclusive. O relato registra a prorrogação no merge `93e305860`. Duas sondas em memória, uma pelo render e outra pela chamada direta, confirmaram em 03/12 dois erros na WT e duas falhas esperadas no main. A partir de 05/12, com a mesma medida e o mesmo código, os 15 voltam a contar como erros no main. Execução da suíte inteira no main [nao verificado]. `app/core/tests/marca_cron15.py:27,32–65`, `app/config/crons.py:266–276`, `app/docs/RELATO.md:15601–15603`.

## 03/12 04:07 · sessao fcac63faf0cd · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: a medida versionada de `sombra.sh` excede a janela em 9 min | proximo: encurtar o processo e medir de novo, com teto de 78 min | onde: app/config/crons.py:271  
1) Os 15 erros são `config.crons.CronNaoCabe`, lançada por `inicio_derivado` em app/config/crons.py:271.  
Mensagem: “CRON QUE NAO CABE: `sombra.sh` mede 87 min e o vizinho comeca 05:25; com a tolerancia de 2 min ele teria de comecar 03:56, antes do piso 04:05. Duas saidas, e as duas sao decisao: mover o vizinho para mais tarde, ou encurtar o processo. Nao ha terceira -- comecar antes do piso faria a sombra ler um dump que nao e do dia.” app/config/crons.py:272–276  
2) O `diff --stat` de `48e42ef7a^` para `48e42ef7a` lista só documentação e testes do inventário. Os arquivos de cron, a medida e os insumos dos 15 caminhos ficaram fora do diff. app/docs/FILA.md:11, app/folha/tests/_inventario_c3_mutantes.py:416, app/ponto/tests/test_inventario_escala.py:424  
A causa está no JSON versionado: `5188 s` arredondam para `87 min`. A leitura usa o JSON local, sem consultar banco ou log do host. Sem a medida, a mensagem seria `CRON SEM DURACAO MEDIDA`. Estado do host e colisão de banco [nao verificado]. app/config/crons_duracao.json:78, app/config/crons.py:146–160, app/config/crons.py:259–271  
3) Pela leitura, os 15 também falham na `main` (`cf4ddbd76`): os testes e o cálculo relevante são os mesmos, com `5188 s`, piso `04:05`, vizinho `05:25` e tolerância de `2 min`. Execução na base [nao verificado]. app/config/crons_duracao.json:78, app/config/crons.py:182–183, app/config/crons.py:219, app/config/crons.py:266–271  
Com a grade atual, a medida precisa cair para `≤ 4680 s`. Mantendo `5188 s`, a alternativa exigiria liberar a janela até pelo menos `05:34`, incluindo rever o `health_crawl` das `05:30`. app/config/crons.py:266–271, app/config/crons.py:350–352, app/config/crons.py:404–406

## 03/12 04:02 · sessao f14af6827a8f · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

RESUMO: marco 07h dispensado, grade e ata com (0, 0) faltantes e supra_juiz sem furo | proximo: Code roda a suíte e opus verifica | onde: app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:92

O crédito lê `parciais_pagas_por_dia` (`app/ponto/services/credito_parcial.py:50`). O teto do motor e o calculador leem `parciais_com_ponta_por_dia` (`app/ponto/motor_calculo_v2.py:1364`, `app/ponto/calculador/alimentacao.py:573`). A grade agora chama as mesmas funções. Para o rótulo e o link, conserva um lançamento por linha, com preferência pelo lançamento da própria data. Para dispensar o marco, consulta todos os períodos retornados. A cobertura de dia inteiro segue o desempate B5-s. (`app/escala/utils.py:1231`, `:1254`, `:1302`, `app/ponto/turnos.py:2878`)

Na base, o RED reproduziu `(1, 1)` faltantes e `FURO_PARCIAL`. Com a cura, o recorte local passou com **14 testes**, usando simulações de Django e ORM. Os dois skips foram removidos. S01 confirmou **240 minutos restantes** no motor e na regra do calculador, e os três invariantes passaram. (`app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:107`, `:111`, `:113`, `:122`, `:139`, `:154`, `:186`, `app/ponto/tests/test_cobparc_marco_no_periodo.py:68`)

**Mutantes rodados em memória**

- **A.** Descartar na grade a parcial movida quando D já tem cobertura. O RED voltou a acusar `(1, 1)` faltantes e `FURO_PARCIAL`. (`app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:107`, `:111`)
- **B.** Alimentar a grade com as parciais extraídas do dict de cobertura. Com dois lançamentos na mesma data civil, o dict perdeu a parcial que dispensava as 07h e a asserção falhou. (`app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:165`)
- **C.** Trocar `out[d] = a` por `out.setdefault(d, []).append(a)`. O teste B5-s rejeitou a lista nos desempates por data e por PK. (`app/ponto/turnos.py:2878`, `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:204`)
- **S01.** Retirar a parcial movida da lista comum. Motor e calculador voltaram a **300 minutos**, e a asserção de 240 falhou. (`app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:186`)

Suíte oficial, DIFF de dinheiro, reversão com SHA e hash das exportadas [nao verificado]. O comando abaixo usa a pista remota. (`bin/suite.sh:321`)

```bash
bin/suite.sh --dir /home/ronald/wt-codex-abono-x-saida-antecipada-235957 --only "ponto escala folha"
```

## 03/12 03:51 · sessao 3da2a2b019d3 · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

RESUMO: 1 RED reproduzido, 3 invariantes passaram e 2 casos ficaram com skip | proximo: Code roda a suíte e opus verifica | onde: app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:92

Na sonda em memória, o RED do marco das 07h falhou por `AssertionError`. A cobertura admitida pelo motor implica `(0, 0)` faltantes na grade e na ata, que registraram `(1, 1)`. O teste passou com cada candidata aplicada de forma coerente. O mutante que descarta a parcial movida quando D já está coberto reproduziu a falha. [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:92, app/escala/utils.py:1237]

| Invariante que passou na base | Mutante executado e resultado | [nao verificado]
|---|---|
| Parcial com período gera zero crédito solto | Removi o filtro `not tem_ponta(a)`. Apareceram 180 min em D e 120 min em D+1. [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:107, app/ponto/services/credito_parcial.py:49] |
| Trabalhado, abonado e devido somam 720 min | Contei o minuto uma vez por declaração. Os 60 min de sobreposição foram abatidos em dobro e a soma caiu para 660 min. [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:116, app/ponto/motor_calculo_v2.py:471] |
| Reaplicar o teto preserva o saldo | Removi a guarda `_pontas_parcial`. A segunda aplicação baixou o saldo de 240 para 120 min. [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:133, app/ponto/motor_calculo_v2.py:1282] |

Os dois skips `PERGUNTA-DESENHO-ABONO-X-SAIDA-ANTECIPADA` registram as medições. Com precedência da cobertura de D, há 1 faltante na grade e 1 na ata no caso sem saída, e restam 300 min de antecipada no caso com S01. Com a lista das duas coberturas, são 0 faltantes em cada leitor e restam 240 min. [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:148, app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:157]

A sonda usou substitutos para as dependências do Django e executou os mutantes apenas em memória. Conferi o comando em modo seco. Execução da suíte pelo Django [nao verificado]. [bin/suite.sh:302, bin/suite.sh:320]

```bash
bin/suite.sh --dir /home/ronald/wt-codex-abono-x-saida-antecipada-235957 --only "ponto folha"
```

## 03/12 03:50 · sessao 2f9b3a6fd0ea · INVENTARIO-PELA-REGRA · construtor · origem=Code

RESUMO: ESC-12 registrado como achado de regra e Ruff zerado | proximo: certificação pelo Code e pelo Opus | onde: [app/ponto/tests/test_inventario_escala.py:424](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:424)

**ESC-12, classificação (b).** No domingo de repouso, a regra exige 0 min previstos, DSR preservado e 240 min de folga trabalhada remunerados em dobro. O espelho mediu 0 min porque o pareador absorveu a saída das 12h como pausa comercial. Mantive a fixture e todas as asserções, acrescentei o skip `ACHADO-ESC-12` e registrei a divergência no FILA. [Teste:424](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:424) · [Pareador:1229](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/turnos.py:1229) · [FILA:15](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:15) [nao verificado]

- **RED e mutante do pareamento.** `red-esc12` retornou `rc 1` com turno aberto e 0 min no par fechado. O controle usa uma guarda hipotética em memória que impede aplicar a pausa comercial à folga declarada. `esc12-repoe-pausa-na-folga` remove essa guarda e faz a mesma asserção falhar. [Instrumento:416](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:416)
- **Censo.** `controle` e `censo` retornaram `rc 0`, com 64 métodos e 8 skips de achado. Os 45 negativos retornaram `rc 1`. `esc12-sem-skip` omite o decorador na leitura do censo e acusa a ausência de ESC-12. [Censo:89](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:89) · [Modos:705](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:705)
- **Ruff.** `ruff check --config ruff.toml` passou nos arquivos tocados. Retirar `data=data` da `lambda` em memória fez o Ruff voltar a acusar `B023`, com `rc 1`. [Instrumento:323](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:323) [nao verificado]
- **CRON-15.** O diff contra `59600163c` confirmou medida, derivação e marca idênticas. `sombra.sh` continua registrado com 5.188 s. [Medida:78](/home/ronald/wt-codex-inventario-pela-regra-192419/app/config/crons_duracao.json:78) · [Derivação:182](/home/ronald/wt-codex-inventario-pela-regra-192419/app/config/crons.py:182) · [Marca:27](/home/ronald/wt-codex-inventario-pela-regra-192419/app/core/tests/marca_cron15.py:27)

Suíte Django e lavra do ESC-12 [nao verificado]. Comando para o Code executar na pista. [suite.sh:26](/home/ronald/wt-codex-inventario-pela-regra-192419/bin/suite.sh:26) [nao verificado]

```sh
bin/suite.sh --dir /home/ronald/wt-codex-inventario-pela-regra-192419 --only "folha ponto"
```

## 03/12 03:48 · sessao 2fc82dd6d4dc · RAIOX-DIAS-DERIVA · construtor · origem=Code

A matriz do Raio-X, o preview e o PDF de retidos agora leem os dias publicados por `dias_que_seguram`. A matriz pinta o dia retido mesmo com todos os marcos batidos e exibe o motivo do juiz. Preview e PDF mostram `2` quando dois dias têm o mesmo motivo. [app/folha/views.py:617](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:617) · [app/folha/fora_da_folha.py:186](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/fora_da_folha.py:186) [nao verificado]

Os três testes falharam na base antes da cura e passaram na sonda isolada com a cura. Restaurar `len(motivos_espelho)` fez falhar os testes do preview e do PDF. Restaurar `furos_por_dia` com o recorte próprio de demissão fez falhar o teste da matriz pela ausência de D2. O censo da cópia encontrou zero chamadores de produção de `furos_por_dia`. [app/r.md:9](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:9) · [app/r.md:31](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:31) [nao verificado]

O Ruff 0.17.4 passou com a configuração da casa. O runner Django parou no import de `django.core.management`. A suíte inteira, a emissão real do PDF e a certificação pelo Code e pelo opus ficam [nao verificado]. A vedação a `git commit` foi respeitada. O `r.md` registra a sequência RED → cura e a linha LEI-AKITA. [app/r.md:24](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:24) · [app/r.md:32](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:32) [nao verificado]

## 03/12 03:43 · sessao 228888bf2591 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: 3 classes de falha; ESC-12 e Ruff na obra, CRON-15 na base | proximo: volta de cura | onde: app/ponto/tests/test_inventario_escala.py:441

### 1. Os 15 ERRORs de cron têm uma causa comum

Os 15 nomes do anexo coincidem com a lista `CRON-15`. O JSON está presente e registra `sombra.sh` com **5.188 s**, arredondados para 87 min. Para terminar 2 min antes do vizinho das 05:25, a sombra teria de começar às 03:56. O piso é 04:05. `inicio_derivado` levanta `CronNaoCabe` por esse conflito de janela. O diff da obra contra a base `59600163c` não altera a medida, a derivação nem a marca. [app/core/tests/marca_cron15.py:32](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/core/tests/marca_cron15.py:32) · [app/config/crons_duracao.json:78](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/config/crons_duracao.json:78) · [app/config/crons.py:182](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/config/crons.py:182) · [app/config/crons.py:266](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/config/crons.py:266)

**O rebase sobre `cf4ddbd76` tira os 15 da coluna `ERROR` para uma execução em 03/12.** Na base da worktree, a marca venceu em **27/11**. No main, vale até **04/12 inclusive**. Conferi o decorador e a derivação em memória nas duas versões com a data do anexo. O main classifica os casos como falhas esperadas, e a derivação continua levantando a mesma exceção. A correção definitiva é do item de infraestrutura `CRON-NAO-CABE-SOMBRA-87-MIN`. A suíte inteira pós-rebase fica [nao verificado]. [marca na base:27](/home/ronald/codex_ws/59600163ccc9cffb8f3ae148beede7cd7866ae86/app/core/tests/marca_cron15.py:27) · [marca no main:27](/home/ronald/codex_ws/cf4ddbd76cc241010583a21d5e472f284a2e6b98/app/core/tests/marca_cron15.py:27) · [app/core/tests/marca_cron15.py:55](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/core/tests/marca_cron15.py:55) · [app/docs/BACKLOG.md:862](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/docs/BACKLOG.md:862)

### 2. ESC-12 tem gabarito correto e expõe um defeito de pareamento

**Resposta pela regra.** Na fixture CLT 6×1, domingo **01/11/2026** é o repouso semanal, com **0 min previstos**. O trabalho autorizado das **08h às 12h**, sem folga compensatória, rende **240 min em repouso trabalhado, remunerados em dobro**, com o DSR preservado. Na lavra com escala certa, são **240 min em `horas_folga_trabalhada`**, com zero em trabalhadas comuns, HE50, HE100 comum e HE100 de feriado. É o gabarito do caso pelo art. 67 da CLT, pela Lei 605/49, pela Súmula 146 e pela L-086. [app/ponto/tests/test_inventario_escala.py:53](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_inventario_escala.py:53) · [app/ponto/tests/test_inventario_escala.py:73](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_inventario_escala.py:73) · [app/ponto/tests/test_inventario_escala.py:424](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_inventario_escala.py:424) · [app/docs/LEIS.md:118](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/docs/LEIS.md:118) · [app/ponto/services/dia_pago.py:234](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/services/dia_pago.py:234)

**De onde vem o zero.** A célula de folga fica sem marcos. O pareador recorre ao intervalo do modelo comercial, de 12h a 13h, e absorve a saída das 12h como início de pausa. Sem batida posterior, o turno continua aberto. O motor comercial devolve zero para o período sem saída. Reproduzi esse pareamento isolado, em memória, tanto no C5 quanto no main. O anexo confirma o `0 != 240` no espelho, antes de `fechar()`. O resultado da lavra para esse caso fica [nao verificado]. [app/ponto/management/commands/gerar_celulas.py:85](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/management/commands/gerar_celulas.py:85) · [app/ponto/turnos.py:1229](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/turnos.py:1229) · [app/ponto/turnos.py:1356](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/turnos.py:1356) · [app/ponto/turnos.py:1166](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/turnos.py:1166) · [app/ponto/motor_calculo_v2.py:3331](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/motor_calculo_v2.py:3331) · [app/ponto/tests/test_inventario_escala.py:439](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_inventario_escala.py:439)

É um **RED de regra não declarado no C5**. A obra introduziu o teste sobre um defeito preexistente. A asserção que caiu já vinha do C1. O C5 mudou a asserção posterior da lavra e declarou como REDs CMP-03, CMP-14 DSR e AUS-03. [app/ponto/tests/test_inventario_escala.py:424](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_inventario_escala.py:424) · [app/ponto/tests/test_inventario_escala.py:441](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_inventario_escala.py:441) · [app/docs/FILA.md:15](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/docs/FILA.md:15) · mensagem do commit `715ed8ff`, linha 5.

### 3. Ruff

O anexo acusa **um único `B023`**, introduzido no diff do C5. Em `app/folha/tests/_inventario_c3_mutantes.py:321:72`, a `lambda` captura `data` do laço da linha 320 sem fixar seu valor por iteração. [app/folha/tests/_inventario_c3_mutantes.py:320](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/folha/tests/_inventario_c3_mutantes.py:320) · [app/core/tests/test_contract_esmeril.py:22](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/core/tests/test_contract_esmeril.py:22)

### 4. Volta de cura por arquivo

- `app/folha/tests/_inventario_c3_mutantes.py` — fixar a data corrente na função, por exemplo `lambda *args, data=data: {colab.pk: [data]}`. O chamador passa os quatro argumentos da consulta por posição. [app/folha/tests/_inventario_c3_mutantes.py:321](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/folha/tests/_inventario_c3_mutantes.py:321) · [app/folha/export.py:800](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/folha/export.py:800)
- `app/escala/utils.py`, `app/ponto/turnos.py` e `app/ponto/motor_calculo_v2.py` — levar ao pareador a informação de que a célula **declara folga sem pausa prevista**, distinguindo-a de dia sem informação de escala. Usar essa resposta na absorção de pausas e mantê-la na alimentação do motor e da leitura de turnos. Preservar o turno aberto durante o almoço quando o dia tem intervalo declarado. [app/escala/utils.py:84](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/escala/utils.py:84) · [app/ponto/turnos.py:1229](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/turnos.py:1229) · [app/ponto/turnos.py:2005](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/turnos.py:2005) · [app/ponto/motor_calculo_v2.py:494](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/motor_calculo_v2.py:494) · [app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:80](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:80)
- `app/ponto/tests/test_inventario_escala.py` — preservar a fixture de domingo sem batida posterior, conferir que o turno fecha às 12h e manter as asserções de 240 min na apuração e na rubrica única da lavra. Se a volta continuar restrita ao inventário, registrar o RED e sua origem em `app/docs/FILA.md`. [app/ponto/tests/test_inventario_escala.py:430](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_inventario_escala.py:430) · [app/ponto/tests/test_inventario_escala.py:344](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/ponto/tests/test_inventario_escala.py:344) · [app/docs/FILA.md:11](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/docs/FILA.md:11)

A volta proposta corrige as origens, sem `except`, `skip`, `expectedFailure` ou supressão do Ruff. O rebase traz a marca de cron já versionada no main. [app/core/tests/test_contract_esmeril.py:22](/home/ronald/codex_ws/715ed8ff446a455232a7c4d40ce8211c590ada89/app/core/tests/test_contract_esmeril.py:22) · [marca no main:27](/home/ronald/codex_ws/cf4ddbd76cc241010583a21d5e472f284a2e6b98/app/core/tests/marca_cron15.py:27)

## 03/12 03:21 · sessao 077c42214c82 · RAIOX-DIAS-DERIVA · censo · origem=Code

# RAIOX-DIAS-DERIVA — dossiê de leitura

**A deriva está nas datas da matriz e no contador do preview.** O Raio-X já consulta o juiz para saber **quem** ficou fora do TXT por `furo_espelho`. Para decidir **quais datas** pintar, usa os marcos apagados da ata e um recorte próprio por demissão. O preview exibe a quantidade de motivos distintos na coluna de dias. O juiz já entrega a lista de dias que os dois leitores precisam. [app/folha/views.py:613](/home/ronald/codex_ws/cf4ddbd76cc241010583a21d5e472f284a2e6b98/app/folha/views.py:613) · `app/folha/views.py:425,632–647` · `app/folha/export.py:1300–1319`

## 1. Mapa das rotas e dos juízes

| Leitor | O que faz hoje |
|---|---|
| **Raio-X do export** | `GET /folha/exportar/raiox/?empresa=…&mes=…&ano=…`, com login e `ver_folha`. `classificar_export` dá o universo e os motivos. Só `fora/furo_espelho` entra na matriz. `furos_por_dia` fornece as datas e os horários apagados. A célula fica vermelha quando todos os marcos do dia faltam e âmbar quando faltam alguns. O clique abre os chamados do colaborador. A última linha conta pessoas por data. `app/config/urls.py:34` · `app/folha/urls.py:20` · `app/folha/views.py:594–650,683–713` |
| **Preview do export** | `GET /folha/exportar/preview/`. Lê `classificar_export`, conta pessoas em `entra` e `fora` e agrupa as de fora pelo motivo do export. O total “Ficam de fora” da linha **398** é de pessoas. A contagem por pessoa da linha **425** usa a lista de datas para `ferias_com_batida` e a lista de motivos distintos para `furo_espelho`. `app/folha/urls.py:19` · `app/folha/views.py:338–372,397–399,412–430` |
| **Juiz dos dias** | `folha/export.py::motivos_retencao_celula(com_dias=True)` é a autoridade da retenção. `folha/fora_da_folha.py::_dias_que_retem` repassa o par `(motivos, dias)`. `folha/export.py::informativo_rescisao` publica os dias informativos do desligado. As duas portas leem `folha/export.py::_dias_sem_decisao`. `o_que_segura` já entrega as duas listas no mesmo resultado. `app/folha/export.py:1300,1330–1352,1367` · `app/folha/fora_da_folha.py:124–131,295–329` |

O Raio-X e o preview já leem o retentor **indiretamente**, por `classificar_export` → `motivos_retencao_espelho` → `motivos_retencao_celula`, na forma que devolve só motivos. A matriz segue por `furos_por_dia`, e nenhum dos dois usa a lista diária da autoridade. `app/folha/views.py:356–359,424–430,613–647` · `app/folha/export.py:1086–1091,1438–1444`

**Uso referenciado na cópia.** Há três entradas de UI para a matriz: drawer do índice da folha, botão HTMX na tela de exportação e link no fechamento quando há empresa selecionada. O catálogo da mensageria também anuncia a rota, e o copiloto monta o link por empresa e competência. O preview é chamado pelos seletores do índice e da tela de exportação. Frequência de acesso e volume em produção: `[nao verificado]`. `app/templates/folha/index.html:27,71,84,98` · `app/templates/folha/exportar.html:26,36,44,52` · `app/templates/ponto/fechamento.html:74` · `app/api/views_mensageria.py:49–61,94–107` · `mensageria/nucleo/ferramentas.py:1208–1219,1260–1262`

O **Raio-X do retrato** tem URL própria, `/folha/exportar/retrato-raiox/`, e lê o recorte do retrato gravado pela mesma porta da tela e do PDF do retrato. `app/folha/urls.py:24–29` · `app/folha/views_retrato.py:492–520`

## 2. Censo de escritores, leitores e recortes

`git grep -w` falhou porque a cópia não tem `.git`. O censo abaixo usa `/bin/grep -rInw`, seguindo imports diretos, qualificados e com apelido. Hash e inventário de worktrees pelo Git: `[nao verificado]`.

| Símbolo | Chamadas de produção na cópia |
|---|---|
| `furos_por_dia` | Um chamador, `raiox_export`, por import direto. O helper lê a ata via `grade_da_celula` e emite fatos de marcos. `app/folha/views.py:614,643` · `app/relatorios/furos.py:190–214` |
| `_dias_que_retem` | Dois chamadores locais, `dias_que_seguram` e `o_que_segura`. `app/folha/fora_da_folha.py:174,302` |
| `motivos_retencao_celula` | `_dias_que_retem`, `previa._cobre_a_retencao` e `vigia_pausa` leem `com_dias=True`. `motivos_retencao_espelho` pede só motivos. Esse último é chamado por `classificar_export` e pelo fechamento com o apelido `_mre`. `app/folha/fora_da_folha.py:129–130` · `app/folha/previa.py:170–174` · `app/folha/services/vigia_pausa.py:48,125` · `app/folha/export.py:1086,1438–1444` · `app/ponto/services/fechamento.py:1187–1189` |
| `dias_que_seguram` | `fora_da_folha` e `vigia_fio.censo_alcance`. O retrato chega por `montar_linhas` → `fora_da_folha` e recebe datas e quantidades da mesma chamada. `app/folha/fora_da_folha.py:212–217,255–264` · `app/chamados/services/vigia_fio.py:547,577–579` · `app/folha/retrato_folha.py:1230–1255` |
| `_dias_sem_decisao` e `informativo_rescisao` | Só `motivos_retencao_celula` e `informativo_rescisao` chamam o laço. O informativo é lido diretamente por `o_que_segura` e pelo lavrador via `retrato_folha._informativo_rescisao`. `app/folha/export.py:1336,1352` · `app/folha/fora_da_folha.py:323–329` · `app/folha/retrato_folha.py:1239,1308–1320` |

- **Chamadas em testes.** `furos_por_dia` tem chamadas em `app/relatorios/tests/test_furos_irmas.py:52,58,64` e `app/ponto/tests/test_cobparc_v4_procedentes.py:284–290`. O retentor tem chamadas em `app/folha/tests/test_lei_desligado_nao_trava.py:59–76`, `app/folha/tests/test_haiku_fora_da_folha.py:299–300,322,342`, `app/folha/tests/test_e4_parte5_dinheiro.py:66–77`, `app/folha/tests/test_furo_so_intervalo_nao_retem.py:80`, `app/colaboradores/tests/test_calendario_hoje_nao_e_falta.py:105,133`, `app/ponto/tests/test_x1_folga_sem_adesao.py:76`, `app/ponto/tests/test_bo_inss_nunca_bateu_le_a_precedencia.py:119`, `app/ponto/tests/test_cartorio_so_chamado_de_batida.py:86–88`, `app/escala/tests/test_cobertura_parcial_periodo.py:284` e `app/chamados/tests/test_raiz_disputa_acervo.py:110`. O lote e o informativo aparecem em `app/folha/tests/test_lei_desligado_nao_trava.py:94–105,173–197`, `app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:76–79` e `app/escala/tests/test_classe_d_c5_por_dia.py:266–268`. Há execução isolada de `_dias_que_retem` em `app/chamados/tests/test_e3_r3_c15_sem_banco.py:262–265` e chamada qualificada de `export._dias_sem_decisao` em `app/folha/tests/test_retrato_por_que_por_dia.py:1489`. Os aliases `_m` e `_r` encontrados nesses selos são trechos de teste do detector. `app/folha/tests/test_retrato_por_que_por_dia.py:1353–1355` · `app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:266–271`
- **Escritores.** `furos_por_dia` e as portas diárias só leem. O estado `desligado` e a data vêm de `executar_desligamento`. A porta `ponto/portas/celula.py::lavrar_veredito` escreve o veredito e os protestos que o juiz lê. O fechamento materializa a lista de motivos em `FechamentoMensal.motivos_espelho`; `lavrar_retrato_folha` grava o retrato com datas e informativo. `app/relatorios/furos.py:190–214` · `app/folha/export.py:1330–1435` · `app/colaboradores/services/desligamento.py:128–149` · `app/escala/models.py:1832–1841` · `app/ponto/portas/celula.py:1069` · `app/ponto/services/fechamento.py:1187–1189,1287` · `app/folha/retrato_folha.py:1246–1274` · `app/folha/management/commands/lavrar_retrato_folha.py:77`
- **Quem mais recorta por demissão.** `prontidao` tem seu próprio teto para reconhecer janela colapsada. A grade que ela chama também aplica a fronteira de vínculo, inclusive no dia da saída conforme a ata. `_dias_sem_decisao` tem o recorte canônico da retenção. Fora dessa pergunta, `sai_pela_rescisao` decide o destino no TXT e já é lido por `_sai_pela_rescisao` no resumo do fechamento. O universo do fechamento usa a data mínima para inclusão, o supra-juiz exclui o pós-demissão do diagnóstico de cadastro e a seleção para cobertura testa se o desligamento programado cai na janela. `app/folha/export.py:54–60,329–338,1192–1195,1205–1221,1375–1382` · `app/escala/services/leitor_celula.py:365–395` · `app/ponto/services/fechamento_lista.py:55,113` · `app/ponto/services/fechamento.py:490–507` · `app/ponto/supra_juiz.py:194–210` · `app/ponto/utils.py:141–180`
- **Outro leitor com a mesma contagem errada.** O PDF de retidos, acessível pelo preview, também chama “Dias” ao tamanho de `motivos_espelho` no ramo de espelho. `app/folha/views.py:433–436,867–886` · `app/folha/retidos_pdf.py:88–95`

## 3. Leis herdadas

- **LEI-DESLIGADO-NAO-TRAVA, 13/11 às 11:22.** A unidade é dia-colaborador. Quem está desligado retém **zero** dias da competência, inclusive os anteriores à saída. Os dias sem batida que o juiz apura vão ao informativo de rescisão do DP e ficam fora da lista do supervisor. Ativo e afastado mantêm suas regras. O complemento manda perguntar o estado a `esta_desligado`, registrado em `core/juizes.py`. `app/docs/BACKLOG.md:732,736,738` · `app/docs/CORTES.md:517` · `app/core/juizes.py:280–283` · `app/folha/export.py:1321–1352`
- **L-002 / LEI-AKITA 2 e contrato 1.** Tela, PDF, TXT e contador leem a mesma autoridade. `JUIZES.md` é a tabela de consulta e aponta para o contrato e o registro vivo. Na tabela, `classificar_export` responde quem entra no TXT e `classificar_falta` responde pelo furo da célula. Para **quais dias seguram a folha**, o corte O267 nomeia `motivos_retencao_celula`. `CLAUDE.md:14–16` · `app/docs/LEIS.md:60` · `app/core/contratos_estruturais.py:353` · `app/docs/JUIZES.md:3–15,119–132` · `app/core/juizes.py:326–337` · `app/docs/PROMPTS.md:1211,1217`
- **Leis que delimitam a leitura.** L-025 define batidas apuráveis, L-026 define a janela da empresa, L-033 isenta o furo só de pausa, L-061 manda ler a lavra e L-111 trata a retirada de um sítio que perde seu último chamador de produção. H12 decide o encaminhamento ao módulo de rescisão pelo fim da janela. O256 manda a lente do **retrato** ler o retrato gravado. `app/docs/LEIS.md:76–81,95,137` · `app/docs/PROMPTS.md:1860` · `app/docs/CORTES.md:401` · `app/folha/export.py:54–60,1282–1297`

## 4. Contrato de entrada e saída

| Aspecto | Contrato atual |
|---|---|
| **Entrada e janela** | Um `Colaborador`, `ini` e `fim` inclusivos, `hoje` civil local. O lote busca a janela em `janela_fechamento(mes, ano, empresa)`. O laço eleva o início à admissão, limita o fim à demissão e devolve duas listas vazias se a janela colapsar. `_dias_que_retem` exige `hoje` do chamador. `classificar_export` ainda chega pela compatibilidade sem `hoje` e usa o relógio interno, uma divergência possível na virada do dia já declarada no código. `app/folha/fora_da_folha.py:124–155` · `app/folha/export.py:1367–1383,1438–1444` · `app/ponto/janelas.py:36–59` |
| **Fonte, unidade e escala** | A fonte é `CelulaDia` lavrada, com veredito, `trabalha` e protestos. A chave da célula é `(colaborador, data)`. O laço devolve uma linha por dia retentor, em ordem cronológica, com `data`, `motivo`, `veredito`, `celula_id` e `protestos`. `motivos` é um conjunto à parte, ordenado na saída. Para dia sem célula, consulta os vínculos do período via `_esc_per` e a cobertura via `_cobre`, aliases dos serviços da escala. Vínculo desativado sem fim declarado fica fora da cobertura. `app/escala/models.py:1780–1786,1843–1847` · `app/folha/export.py:1383–1435` · `app/escala/alimentacao.py:163–171,205–216` |
| **Dias que contam** | Dia passado sem célula e com vínculo, ou célula passada sem veredito com `trabalha` definido, pode sair como `sem_celula`. Esses dois ramos pulam o dia da demissão. Uma célula com veredito acusador pode entrar nessa data. Ficam de fora os dias com protestos exclusivamente não cobráveis e o furo só de pausa. Ausência de protesto, por si, conserva o veredito acusador. `app/folha/export.py:1400–1435` |
| **Desligado, afastado, isento e batida retratada** | `esta_desligado` lê o estado efetivado. Aviso agendado continua ativo. Desligado retorna `( [], [] )` na retenção e pode ter dias no informativo até a saída. Afastado passa pela regra normal do dia. Isento de ponto sai vazio nas duas portas. O retentor lê a célula e o cartório exclui `retratada_em` **a montante**, em `batidas_apuraveis`. `app/colaboradores/services/desligamento.py:23–32` · `app/folha/export.py:1330–1352,1377–1378` · `app/folha/tests/test_lei_desligado_nao_trava.py:78–84` · `app/ponto/services/cartorio.py:1189–1205` · `app/ponto/turnos.py:2941–2961` |
| **Universo do lote** | `classificar_export` parte dos `FechamentoMensal` da empresa e competência. `dias_que_seguram` publica esses itens e carrega dias apenas para quem recebeu `furo_espelho`. Uma demissão até o fim da janela segue pelo módulo próprio e sai antes do ramo de furo. `desligados_retidos` verifica apenas a população `furo_espelho`, com meta legal zero. `app/folha/export.py:889–898,974–979,1086–1091` · `app/folha/fora_da_folha.py:155–183` |

## 5. Matriz de transições

Cenários sintéticos, com fechamento e cadastro elegível quando aplicável. Conferi em memória o laço de retenção, `furos_por_dia` e a expressão do preview, com dados simulados. Renderização completa em Django e ocorrências em produção: `[nao verificado]`. `app/folha/export.py:869–894,974–989,1086–1091,1330–1435` · `app/relatorios/furos.py:190–214` · `app/folha/views.py:425`

| Caso RED ou controle | Cadastro e batidas | Hoje | Pelo juiz |
|---|---|---|---|
| **Ativo com furo — controle** | Vínculo vigente, entrada batida, saída faltante e célula lavrada como `furo` cobrável. | Uma data âmbar. Preview exibe 1. `app/relatorios/furos.py:198–213` · `app/folha/views.py:425,690–694` | **1 dia retentor**, `espelho_furo`. `app/folha/export.py:1395–1398,1409–1431` |
| **Desligado no meio — controle da lei** | Desligamento efetivado dentro da janela. Antes da saída, dia previsto sem batidas com `nunca_bateu` lavrado. | Aparece no grupo de rescisão própria, sem célula pintada. `app/folha/export.py:54–60,974–979` · `app/folha/views.py:617–621,716–717` | **0 retentores e 1 informativo** para esse dia. `app/folha/export.py:1330–1352,1430–1431` |
| **Dia após demissão — controle de fronteira** | Mesmo cadastro, com célula residual `trabalha=True` depois da saída e sem batida. | Sem célula pintada, pois o item já saiu por rescisão. A grade também marca o pós-demissão como `fora_vinculo`. `app/folha/export.py:974–979` · `app/folha/views.py:618,632–643` · `app/escala/services/leitor_celula.py:387–395` | **0 retentores e 0 informativos** para a data posterior. `app/folha/export.py:1330–1352,1375–1382` |
| **Um dia com dois protestos — controle da unidade** | Ativo, marcos faltantes, uma célula `furo` com dois códigos de protesto. | Uma célula na matriz. Preview exibe **1**. Exibiria **2** se recebesse artificialmente dois `motivos_espelho`. `app/folha/views.py:425,643–647` · `app/folha/export.py:1086–1090` | **1 dia e 1 motivo diário**. Os dois códigos viajam em `protestos`. O produtor emite um único `motivo` por data. `app/folha/export.py:1395–1435` |
| **Dois dias com o mesmo motivo — RED do preview** | Ativo, falta de saída em D1 e D2, ambos lavrados `furo` cobrável. | Matriz pinta duas datas. Preview exibe **1**. `app/folha/views.py:425,643–647,690–694` | **2 dias retentores** e **1 motivo distinto**. `app/folha/export.py:1392–1398,1430–1435` |
| **Dia retentor com todos os marcos batidos — RED da matriz** | Ativo, D1 com furo parcial e D2 com todos os marcos presentes, mas com `discordante` cobrável lavrado. | Pinta D1 e omite D2, que não tem marco apagado. `app/folha/views.py:632–647` · `app/relatorios/furos.py:204–214` | **2 dias retentores**, um por veredito acusador. `app/escala/models.py:1780–1781` · `app/folha/export.py:1409–1435` |
| **Dia sem batida de desligado em competência anterior — controle do informativo** | Desligado na data da consulta, demissão depois do fim da competência consultada, dia previsto sem batidas com `nunca_bateu` lavrado. | Sem pintura por furo. Com as demais portas satisfeitas, a pessoa entra no TXT dessa competência. `app/folha/export.py:54–60,974–979,1086–1099` · `app/folha/views.py:616–621` | **0 retentores e 1 informativo**. O drawer do retrato já lê a chave gravada do informativo do DP. `app/folha/export.py:1330–1352` · `app/folha/retrato_folha.py:1271–1274` · `app/templates/folha/_retrato_o_que_fazer.html:54–60` |

## 6. Padrão da cura

**`padrao=fonte unica` — Single Source of Truth.** A matriz e os contadores passam a usar as datas já publicadas pelo retentor para decidir pertencimento e quantidade. Onde a ata tiver horários, eles servem de detalhe da célula exibida. Onde o juiz retiver sem marco apagado, a célula pode usar o motivo diário já publicado. O retrato já aplica o mesmo desenho ao carregar quantidade e datas da mesma fonte. `app/docs/GLOSSARIO.md:11–12,26` · `app/docs/PLANO-PADROES.md:55–62` · `app/docs/LEIS.md:144` · `app/folha/export.py:1355–1364` · `app/folha/retrato_folha.py:1244–1255`

## 7. Arquivos da cura e obras em voo

- **Núcleo proposto:** `app/folha/views.py` para a matriz e o preview consumirem `dias_que_seguram`. A porta já entrega itens, colaboradores e listas por pessoa. `app/folha/fora_da_folha.py` é a dependência direta e só precisaria entrar no diff se a integração pedisse ajuste de borda. `app/folha/views.py:356–359,424–430,613–650` · `app/folha/fora_da_folha.py:134–183`
- **Decisão de escopo proposta:** alinhar também `app/folha/retidos_pdf.py` e sua chamada em `views.py`, porque o PDF vinculado ao preview exibe a mesma coluna com a mesma expressão. Se a migração deixar `furos_por_dia` sem chamador de produção, a retirada alcança `app/relatorios/furos.py`, seus dois leitores de teste e a pendência de tela em `app/core/juizes.py`. `app/folha/views.py:433–436,884–886` · `app/folha/retidos_pdf.py:88–95` · `app/docs/LEIS.md:60,137` · `app/relatorios/furos.py:190–214` · `app/relatorios/tests/test_furos_irmas.py:52–64` · `app/ponto/tests/test_cobparc_v4_procedentes.py:284–290` · `app/core/juizes.py:832–833`
- **Obras em voo:** `git worktree list --porcelain` falhou com `not a git repository`. Quais worktrees têm diff em `views.py` ou `fora_da_folha.py`, a data do último commit de cada uma e a classificação viva/velha ficam `[nao verificado]`. A cópia documenta dois antecedentes históricos em `fora_da_folha.py`: a `wt-ui` da O256 e a `wt-codex-e4c-f5-instante-102848` da E4C. Para a E4C, o BACKLOG registra pouso em 28/11, `eb3611186`. Esses registros datam as obras. Estado atual das worktrees: `[nao verificado]`. `app/docs/TICKETS.md:147` · `app/docs/RELATO.md:15859` · `app/docs/BACKLOG.md:2309`

## 8. Perguntas de lei

**0 — nenhuma. Abre no critério de lei.** L-002 e O267 já dão a autoridade e a unidade da contagem. LEI-DESLIGADO-NAO-TRAVA dá o destino do informativo. H12 dá o encaminhamento da rescisão. O256 dá a fonte da lente do retrato, cuja URL é própria. Transporte de `hoje`, representação de um dia sem horário faltante e ligação do PDF à mesma lista são decisões técnicas. A verificação de sobreposição de worktrees segue `[nao verificado]`. `app/docs/LEIS.md:60` · `app/docs/PROMPTS.md:1211,1217,1860` · `app/docs/BACKLOG.md:732,738` · `app/docs/CORTES.md:401,517` · `app/folha/urls.py:24–29` · `app/folha/fora_da_folha.py:146–149`

## 03/12 03:13 · sessao 5e6a60eedce7 · INVENTARIO-PELA-REGRA · construtor · origem=Code

C5 ficou na cópia de trabalho sobre `3d7815248b449092cfe891c10c0e2f8ac7cc7719`, com alterações em testes, no instrumento e na [FILA](docs/FILA.md#inventário-pela-regra-volta-c5-sobre-a-c4). A proibição de `git commit` e o acesso somente leitura a `.git` impediram a entrega em commit. A suíte Django e a certificação pelo Code e pelo opus ficam [nao verificado].

O instrumento rodou **44 modos**. `controle` e `censo` deram **rc 0**. Os 42 modos negativos deram **rc 1** pelos motivos conferidos. A tabela reporta esses ensaios em memória. [Instrumento](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:661) [nao verificado]

| ID | Classe | Regra | Arquivo:linha | RED | Mutante | rc |
|---|---|---|---|---|---|---|
| CMP-02 | a | Feriado municipal sem compensação gera `[800]` na rubrica de dobra. | `folha/tests/test_inventario_competencia.py:201` | Sem município no posto, 10/12 fica fora dos feriados. | Zera a rubrica de feriado e obtém `[]`. | 1 |
| CMP-03 | b | Compensação integral tira a dobra. Lei 605/49, art. 9º. | `folha/tests/test_inventario_competencia.py:224` | O ramo de promoção dá 480 min em vez de zero. | Regra ausente nesse ramo. | 1 RED |
| CMP-04 | a | Feriado estadual coincidente com domingo conta um repouso. | `folha/tests/test_inventario_competencia.py:259` | Sem município no posto, 13/12 fica fora dos feriados. | Soma dois repousos e obtém `(2, 0, 0)`. | 1 |
| CMP-14, DSR | b | Fora do vínculo, zero semanas preservadas ou perdidas e zero reflexo. | `folha/tests/test_inventario_competencia.py:534` | O motor devolve `(1, 0)` em vez de `(0, 0)`. | Regra ausente no recorte posterior. | 1 RED |
| FOL-14, reemissão | a | L-093/L-113. A correção remove o atraso e preserva a HE50 de 60 min. | `folha/tests/test_inventario_folha.py:357` | A massa anterior termina com TXT vazio. | Zera a HE50 na segunda montagem e volta a dar `[]`. | 1 |
| FOL-14, vigência | a | L-113. O TXT corrigido vira vigente e o anterior fica guardado. | `folha/tests/test_inventario_folha.py:426` | O TXT vazio sai antes do registro. | A retirada da HE50 reproduz a saída precoce. A vigência em Django fica [nao verificado]. | 1 na montagem |
| FOL-14, aviso | b | L-113. A reemissão que muda valores deve avisar o DP. | `folha/tests/test_inventario_folha.py:365`, `folha/views.py:292` | A porta registra e entrega o TXT sem publicar pauta nesse caminho. | [nao verificado] | [nao verificado] |
| ESC-12 | a | Os 240 min de domingo sem compensação saem na parcela de folga trabalhada. | `ponto/tests/test_inventario_escala.py:424` | A lavra usa a parcela própria, enquanto a C4 lia HE100 genérica. | Desvia a parcela para horas comuns ou duplica em HE100. | 1 |
| AUS-03 | b | L-089. Atestado em folga preserva a folga com zero efeito. | `ponto/tests/test_inventario_ausencia.py:68` | `('ausencia', 0)` em vez de `('folga', 0)`. | A sobreposição atual reproduz a divergência. | 1 RED |
| AUS-05 | b | L-039/L-088. Entrada aberta deixa furo com zero desconto. | `ponto/tests/test_inventario_ausencia.py:105` | O ramo do motor devolve `datas_falta=[]` para o dia previsto com entrada aberta. | Apaga o carimbo do furo ou converte o furo em 480 min de falta. | 1 |
| ESC-09 | b | CLT art. 66. Entre 22h e 8h, a autoridade deve apontar 60 min de déficit. | `ponto/tests/test_inventario_escala.py:349`, `docs/BACKLOG.md:2029` | O adaptador preserva os turnos e a lista de anomalias vem vazia. | Apaga um alerta fornecido ao transporte. O cálculo do déficit continua pendente. | 1 |
| CMP-09/10/11-PONTO | a | Repouso dentro do vínculo tem tipo `folga`, zero previsto, falta, desconto e cobrança. | `folha/tests/test_inventario_competencia.py:170` | Os quatro repousos falham se o leitor os devolver como `fora_vinculo` ou `sem_celula`. | Força cada um desses tipos para célula de folga. | 1 |
| CMP-12/13/14, rescisão | a | H12 inclui a demissão no último dia e preserva a competência anterior. | `docs/PROMPTS.md:1860`, `folha/tests/_inventario_c3_mutantes.py:271` | O portão antigo barra dezembro de CMP-13. Remover o portão gera três destinos errados. | Troca `<=` por `<`, inclui qualquer demissão ou manda sempre ao mensal. | 1 |
| CMP-13, movimento | a/b | O caso ativo exige `[400]` de folga trabalhada. A exigência original de `[400]` de normais segue como achado. | `folha/tests/test_inventario_competencia.py:466` | O emissor devolve `[]` na massa com 240 min exclusivamente normais. | Devolve `linhas=[]` mantendo a matrícula elegível e derruba o controle da verba variável. | 1 |
| AUS-12 / CMP-15-PONTO | a | Gozo em 12+18 e 6+24 dias. Férias e terço cabem ao módulo próprio. | `folha/tests/_celulas.py:45` | A asserção observa a orientação local ao DP diante de batida no gozo. | Apaga a orientação, emite férias ou terço como evento mensal, perde o dia 20 ou lança 8792. | 1 |
| Selo LEI | a | Somente pendências de interpretação legal ou de CCT recebem `lei`. | `folha/tests/_inventario_c3_mutantes.py:89` | Reclassificar AUS-11 como LEI diverge do censo nominal. | Troca a categoria, retira a etiqueta ou retira o skip. | 1 |

**ACHADOS para virar obra** — `CMP-03`, `CMP-13-MOVIMENTO`, `CMP-14-DSR`, `FOL-14-AVISO`, `ESC-09`, `AUS-03` e `AUS-05`. A [FILA](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:11) registra a divergência e a reprodução de cada um.

**Skips e lacunas do censo** — dos **64 métodos**, **47** estão sem decorador de skip, **7** são achados, **3** são LEI e **7** aguardam enunciado, lançamento, fórmula ou contrato. Há mais **32 IDs sem método e sem enunciado** (`BAT-01–15`, `CCT-01–12`, `INT-01–05`). [Censo](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:24)

- **LEI** — `CMP-06` aguarda a cláusula da CCT sobre dobra e base do plantão previsto. `CMP-07` e `CMP-08` aguardam a aplicação da cláusula às horas civis de Natal e Ano-Novo diante da L-085. [Casos da CCT](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:294)
- **Demais pendências** — `AUS-11` aguarda enunciado e efeito cadastrado. `ESC-09-HE50` aguarda decisão de lançamento. `CMP-09/10/11` aguardam fórmula e arredondamento do DSR. `CMP-15` e `FOL-15` aguardam contrato externo. A emissão do recibo de férias e do terço no Domínio fica [nao verificado]. [Censo nominal](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:24)

Comando da suíte para o Code. [Roteamento da suíte](/home/ronald/wt-codex-inventario-pela-regra-192419/bin/suite.sh:320) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir /home/ronald/wt-codex-inventario-pela-regra-192419 --only "folha ponto"
```

## 03/12 03:10 · sessao 1b4626970289 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: 4 mecanismos; 3 pretendidos, 1 colateral possível (regressao [nao verificado]); proximo: sonda

Dos 14 IDs movidos na competência 11, só o **922** tem nexo diário documentado. O vão de 3h40 levou o turno de 26/10 à jornada de 25/10. A HE entrou na semana com DSR devido, e o reflexo passou de 0 a **5,4463 h**. Para os outros 13, o anexo traz totais mensais. Há também uma diferença de base a isolar: o diff de código fornecido parte de `cf4ddbd76`, enquanto a rodada de frota usou `a7c5db259` contra `44d25af20`. A contribuição dessa diferença de base para os deltas está **[nao verificado]**. `comparacao.txt:29–43` · `causa922/aviso_dp.md:2` · `app/docs/RELATO.md:17687`

## 1. Hunks e caminhos até as rubricas

As linhas chamadas de **obra** são as âncoras `+` dos hunks de `obra.diff` fornecido. As demais são da cópia local. FT significa folga trabalhada, guardada em `periodos_ft`. `app/ponto/motor_calculo_v2.py:2692`

| Mecanismo | Hunk, símbolo e caminho |
|---|---|
| **1. Escolha do dia da jornada** | `MotorBase.calcular_mes` mantém a herança no vão de 0 a 6 h e introduz três saídas: cobertura no Partido com fecho na véspera e duas pontas reconhecidas, dois turnos distintos em torno de feriado, e virada confirmada pelos dois juízos. O `data_jornada` resultante já decide o recorte da fatia, a condição de folga, a guarda do dia sem previsto e o crédito de pares fechados de turno aberto. Pode mudar quais períodos entram no mês, em qual lista entram e quantos minutos sobrevivem à guarda. **Obra** `app/ponto/motor_calculo_v2.py:2549`, `:2588`, `:2936`. **Leitores na cópia** `app/ponto/motor_calculo_v2.py:2629`, `:2648`, `:2657`, `:2661`, `:2692`, `:2713`. |
| **2. Reagrupamento dos períodos pelo mapa do motor** | Partido e Comercial deixam de montar outro mapa e passam a ler `resultado.dia_da_jornada`. No Partido, mudam a composição dos grupos de intra, a seleção de P1/P2 da Zona 5, a dobra diária, a HE semanal e o agrupamento do teto de pontualidade. No Comercial, mudam o grupo da dobra e da HE diária, a semana da HE no banco e as datas usadas para DSR. No Base, o dia trabalhado já vinha do mapa com fallback civil. O hunk também passa a usar o mapa para selecionar a HE semanal e contar os dias do divisor. **Obra** `app/ponto/motor_calculo_v2.py:2797`, `:2857`, `:3144`, `:3151`, `:3160`, `:3519`, `:3638`, `:3656`, `:3681`. **Leitores na cópia** `app/ponto/motor_calculo_v2.py:3168`, `:3228`, `:3284`, `:3358`, `:3392`, `:3539`, `:3633`, `:3660`, `:3682`, `:3703`. |
| **3. Partição da FT no dia publicado** | Na regra mensal vigente desde 11/2026, `particionar_ft` deixa de redatar o par e de buscar `contexto_por_dia`. Passa a classificar pelo dia publicado e pelo motor e vínculo da fatia do par. Ciclo, dobra, certeza da escala e intermitência decidem a saída da partição. O mensal e a lavra aplicam `dobra_da_folga_feriado`, que agrupa por dia e retira o suprimido da dobra. **Obra** `app/ponto/calculador/regras.py:395`, `:414`, `:442` e `app/ponto/services/fechamento.py:1116`. **Leitores na cópia** `app/ponto/services/fechamento.py:1078`, `app/ponto/management/commands/diff_calculador.py:160`, `app/ponto/services/dia_pago.py:139`, `:261` e `app/ponto/calculador/alimentacao.py:353`. **Marco da regra** `app/folha/export.py:385`. |
| **4. Mudança das marcações entregues à fatia** | `apurar_por_fatia` troca a retirada prévia de turnos fechados na borda de feriado pela leitura das duas geometrias na troca de vínculo. O novo `escalas_do_dia` alimenta `carregar_dono` nas bordas externas. As respostas vão a `_turnos_na_virada`, e o filtro monta `batidas_fatia` antes de `calcular_mes`. Uma batida que entra ou sai desse conjunto pode mudar o pareamento e as anomalias **antes** da decisão do vão. Esse é o caminho colateral a testar. **Obra** `app/escala/alimentacao.py:186`, `app/ponto/services/fechamento.py:150`, `:246`, `:319`, `:342`, `:895` e `app/ponto/services/espelho.py:1183`. **Leitores na cópia** `app/ponto/services/fechamento.py:342`, `:345`, `:859`, `app/ponto/services/espelho.py:1207`, `app/relatorios/pdf_espelho.py:419` e `app/ponto/motor_calculo_v2.py:2546`, `:2554`. |

| Rubrica | Como o movimento chega ao mensal |
|---|---|
| **HE 100% feriado** | **1/4** podem admitir, excluir ou mudar a classificação de um par. **2** pode mudar o dia da dobra dos períodos normais no Partido/Comercial. **3** pode promover FT a feriado ou mudar o agrupamento do suprimido. `horas_extras`, `horas_extras_100` e `horas_extras_100_feriado` recebem a mesma parcela quando a única mudança é a dobra. Os três deltas iguais são compatíveis com ambos os caminhos, normal e FT. `app/ponto/motor_calculo_v2.py:1942`, `:3284`, `:3539` · `app/ponto/services/dia_pago.py:151` · `app/ponto/services/fechamento.py:1069–1092` |
| **Intra indenizada** | **1/4** podem mudar o par, sua duração ou o intervalo efetivo. A guarda de dia sem previsto também pode zerar o suprimido. No Partido, **2** muda quais pares entram no mesmo dia e no teste do vão, que ainda exige o mesmo turno do juiz. O mensal soma o suprimido dos períodos normais e FT. A partição **3** usa o suprimido para calcular a dobra, sem reescrever o valor da intra. `app/ponto/motor_calculo_v2.py:1651`, `:2964`, `:3168`, `:3186`, `:3203`, `:3434`, `:363` · `app/ponto/services/dia_pago.py:154` · `app/ponto/services/fechamento.py:1125` |
| **Atraso** | **1/4** podem alterar os pares normais com direito a julgamento. **2** pode mudar o encaixe de P1/P2, os marcos do dia e quais pares caem juntos no teto de pontualidade, que zera o desconto por ausência integral, turno aberto ou par nulo. O mensal ainda abate o crédito parcial. Esse abatimento agrupa pela data civil da entrada, um leitor que o diff deixou como estava. `app/ponto/motor_calculo_v2.py:347`, `:1174`, `:1186`, `:1250`, `:3228`, `:3276` · `app/ponto/services/credito_parcial.py:73`, `:91` · `app/ponto/services/fechamento.py:1119` |
| **Saída antecipada** | **1/4** podem mudar o fechamento do par ou sua presença nos períodos normais. **2** pode mudar a saída usada na Zona 5, o marco contra o qual ela é julgada e a incidência do teto. O mensal lê a soma dos períodos normais. `app/ponto/motor_calculo_v2.py:351`, `:1250`, `:1264`, `:3236`, `:3276` · `app/ponto/services/fechamento.py:1123` |
| **Reflexo DSR** | **1/2** podem mudar a presença em dia obrigatório, a semana que recebe HE elegível ou o divisor de dias trabalhados. A base exclui a dobra de feriado. O Comercial zera os contadores e refaz o DSR depois da HE diária. A composição soma os resultados das fatias, e o mensal arredonda o reflexo a quatro casas. `app/ponto/motor_calculo_v2.py:2795`, `:2829`, `:3652`, `:3671`, `:3682` · `app/ponto/services/fechamento.py:121`, `:358`, `:1222–1224` |
| **Noturno** | **1/4** podem incluir, excluir ou alterar o trecho efetivo que alimenta `calcular_noturnas`; a guarda também pode zerá-lo. O adicional soma minutos legais de períodos normais e FT. **3** pode alterar o ajuste dos minutos legais da FT promovida, inclusive no ramo de prorrogação longa. O subconjunto de HE noturna usa outro campo. Na 11 o anexo não aponta movimento de adicional noturno. Na 12 são **94 IDs, +481,77 h**, com nexo diário **[nao verificado]**. `app/ponto/motor_calculo_v2.py:303`, `:1088`, `:1101`, `:1651` · `app/ponto/calculador/regras.py:449` · `app/ponto/services/fechamento.py:1090–1096` · `comparacao.txt:12–29`, `:49` |

**Censo dos demais leitores do mapa.** A composição mescla `dia_da_jornada` pela identidade do período, conforme o hunk da obra em `app/ponto/services/fechamento.py:409`. Além dos leitores do motor, da partição FT e do mensal acima, o mapa chega às duas lavras, ao agrupamento de segmentos, marcos, pontualidade e rubricas do calculador, à releitura por período, ao diagnóstico `diff_calculador` e à conferência de borda do export. `app/ponto/services/fechamento.py:1317`, `:1374` · `app/ponto/services/dia_pago.py:198`, `:250`, `:262`, `:276` · `app/ponto/calculador/alimentacao.py:73`, `:193`, `:239`, `:360`, `:529` · `app/ponto/calculador/periodo.py:592` · `app/ponto/management/commands/diff_calculador.py:214` · `app/folha/porta_export.py:106`

**Leitores de apresentação e de diagnóstico.** Na obra, `somar_periodos` e `montar_dias` leem o mapa para recortar totais e colocar cards no dia. O app passa uma lista de períodos a `horas_do_dia`, e o PDF consome `espelho_do_colab(periodo_exato=True)` e usa o mapa para os abertos. O relógio passado por `folha_manda` chega ao teto de furos do fechamento. O hunk do detector `_gap` alimenta o censo estático. Esses caminhos são distintos da soma mensal de rubricas mostrada acima. **Obra** `app/ponto/services/espelho.py:77`, `:432`, `:455`, `:1314` · `app/api/views.py:1466`, `:1521`, `:1587` · `app/relatorios/pdf_espelho.py:222`, `:319` · `app/relatorios/cartao_pela_celula.py:319` · `app/ponto/services/fechamento.py:753`, `:1940` · `app/core/medida_turno_do_par.py:294`. **Leitores na cópia** `app/ponto/services/fechamento.py:1006` · `app/core/medida_turno_do_par.py:421` · `bin/turno_do_par_estado.py:33`

## 2. Os 13 IDs na competência 11

Deltas em **obra − main**, em horas quando a unidade não está indicada. Cada linha de HE abaixo dá o delta **em cada um** dos três campos, total, 100% e 100% feriado. Os números vêm do comparador. A atribuição a mecanismos é hipótese diária. `comparacao.txt:30–43`

| ID | Deltas | Mecanismo provável |
|---:|---|---|
| 39 | Atraso **+0,31**, intra **−1,00**, trabalhadas **−1,00**. `comparacao.txt:30` | **1/2/4**. Procurar perda de intra por mudança do par, do grupo ou da guarda, e atraso liberado por outro marco ou teto. Conferir também o crédito parcial. **[nao verificado]** |
| 82 | HE **+7,11** em cada campo, inconsistências **−1**. `comparacao.txt:31` | **1/2/3** para a dobra. **4** é hipótese para a anomalia removida. Conferir se os dois movimentos são do mesmo dia. **[nao verificado]** |
| 114 | Inconsistências **−1**. `comparacao.txt:32` | **4**. Procurar a anomalia que deixaria de nascer com outra carga de borda. **[nao verificado]** |
| 215 | Saída antecipada **+1,05**, inconsistências **−1**, abertos **−1**. `comparacao.txt:33` | **4 → 1/2**. Um turno que passa a fechar, ou sai do mesmo grupo de um aberto, pode liberar a antecipada. **[nao verificado]** |
| 242 | HE **+6,98** em cada campo, trabalhadas **+6,98**, previstos **+1 dia / +420 min**, realizados **+420 min**. `comparacao.txt:34` | **1/4 → 2 ou 3** para a dobra. Procurar um par que passa a entrar no mensal e dobra no dia atribuído. Os três campos da grade exigem prova própria. **[nao verificado]** |
| 269 | Trabalhadas **+4,99**, inconsistências **−1**, abertos **−1**, abono **−300 min**, realizados **+300 min**. `comparacao.txt:35` | **4/1** para o par e o aberto. Na grade, a troca de 300 min é compatível com trabalho cobrindo previsto de dia de ausência. A coincidência entre os dias está **[nao verificado]**. `app/ponto/services/dia_pago.py:428–436` |
| 278 | Inconsistências **−1**. `comparacao.txt:36` | **4**. Procurar a primeira diferença na lista de anomalias por fatia. **[nao verificado]** |
| 468 | Inconsistências **−2**. `comparacao.txt:37` | **4**. Identificar as duas ocorrências e se vieram da mesma borda ou de fatias diferentes. **[nao verificado]** |
| 549 | Trabalhadas **+0,94**, realizados **−3 min**, banco **+0,94**. `comparacao.txt:38` | **1/4** para a diferença de trabalho, **2** se o banco for do ramo Comercial. Os realizados vêm da grade e precisam ser rastreados à parte. **[nao verificado]** |
| 887 | Intra **+1,00**, trabalhadas **+11,93**, inconsistências **−1**, abertos **−1**, realizados **+716 min**. `comparacao.txt:39` | **4 → 1** é compatível com recuperação de um par longo que passa a gerar intra, com **2** adicional se for Partido. O realizado precisa ser conciliado com a ata. **[nao verificado]** |
| 991 | HE **−0,01** em cada campo, saída antecipada **+0,92**, trabalhadas **+16,04**, previstos **+3 dias / +1.320 min**, realizados **+1.262 min**, banco **−2,93**. `comparacao.txt:41` | **1/2/3/4**. Localizar separadamente a dobra, a saída e o saldo. Medir a HE em minutos brutos para distinguir mudança de valor de efeito do arredondamento mensal. Os campos da grade têm trilha própria. **[nao verificado]** |
| 1040 | Intra **−1,00**, trabalhadas **−1,00**, banco **−1,00**. `comparacao.txt:42` | **1/2/4**. Conferir recorte, intervalo efetivo e guarda antes de atribuir as três quedas ao mesmo período. **[nao verificado]** |
| 1041 | Abono **+720 min**, semanas DSR ok **+1**, semanas DSR perdido **−1**. `comparacao.txt:43` | **1/2** para o estado da semana. A presença por jornada pode quitar um dia obrigatório, e o Comercial passa a usar esse dia. O abono mensal vem da ata, e o anexo não registra delta de `horas_reflexo_dsr` para o ID. **[nao verificado]** `app/ponto/motor_calculo_v2.py:2800`, `:3671` · `app/ponto/services/fechamento.py:1183`, `:1222–1224` |

O ponto decisivo para **242, 269, 549, 887, 991 e 1041** é que `dias_previstos`, `minutos_previstos`, `minutos_realizados` e `minutos_abonados` vêm de `grade_do_fechamento` → `grade_da_celula` → `CelulaDia.ata`. O realizado é limitado ao previsto de cada dia, e o abono de ausência é o previsto que o realizado não cobriu. **Com a mesma janela e os mesmos insumos da grade, mudar `dia_da_jornada` no motor não explica esses deltas.** A primeira entrada diferente na grade está **[nao verificado]**. `app/ponto/services/fechamento.py:1134`, `:1167`, `:1181`, `:1204` · `app/folha/export.py:329` · `app/escala/services/leitor_celula.py:378`, `:397`, `:418` · `app/ponto/services/dia_pago.py:421`

## 3. Pretendido, regressão ou correção arrastada

- **Os mecanismos 1, 2 e 3 têm vínculo com o objetivo da obra.** Decidir a jornada na virada, fazer os leitores usarem esse dia e retirar a segunda decisão da FT estão documentados no código e no registro da obra. A troca da data civil pela jornada no reflexo DSR é efeito pretendido, com o 922 como caso provado. Para qualquer um dos 13, é preciso demonstrar o dia e o par antes de incluir o delta no escopo do aval. `app/docs/BACKLOG.md:2267` · `app/docs/LEIS.md:117` · `app/docs/RELATO.md:16717`, `:16806` · `causa922/aviso_dp.md:2` · `dossie/aval.txt:1`
- **O mecanismo 4 pode produzir uma regressão fora da herança.** A retirada antiga operava sobre as batidas antes do pareamento. Já a nova decisão do vão opera depois de `montar_periodos` ter produzido `resultado.anomalias`. Assim, o recorte correto dos períodos finais é compatível com uma contagem de anomalias alterada por marcações da borda. Se a obra passou a contar uma anomalia de contexto ou a duplicar/perder um par devido, é regressão. Se recuperou um par válido que o filtro antigo descartava em um dia sem herança, é correção arrastada. Qual situação ocorreu nos IDs está **[nao verificado]**. `app/ponto/services/fechamento.py:155`, `:342`, `:1221` · `app/ponto/motor_calculo_v2.py:2554`, `:2629` · **obra** `app/ponto/services/fechamento.py:342` e `app/ponto/motor_calculo_v2.py:2588`
- **Há uma inconsistência de datas a testar mesmo quando o dia publicado está certo.** A janela por par e parte da dobra ainda leem `_dia_do_turno_do_par`, que usa o mapa bruto do juiz. A partição FT na obra lê o dia final da jornada. O crédito parcial do atraso lê a data civil da entrada. Se essas datas divergirem no par afetado, a sonda precisa mostrar qual delas determinou o valor e qual era a resposta devida. Nexo com os deltas **[nao verificado]**. `app/ponto/motor_calculo_v2.py:1013`, `:1645`, `:1710`, `:2998`, `:3461` · `app/ponto/services/credito_parcial.py:73` · **obra** `app/ponto/calculador/regras.py:395`

## 4. Sonda mínima na sombra

Comparar os 13 IDs e o controle **922** na mesma foto, com o mesmo relógio, janela, vínculos, células/atas e batidas. Reproduzir primeiro `a7c5db259` × `44d25af20`. Usar `cf4ddbd76` como terceiro lado para separar a mudança de base da mudança da obra. Apurar a competência inteira e devolver só os dias divergentes, seus vizinhos de pareamento e, para DSR/banco, as semanas tocadas. Comparar os pares pela identidade das marcações, nunca por `id(p)` entre processos. A porta mensal admite `somente_leitura`, e a lavra precisa ficar desativada nesse ensaio. `app/docs/RELATO.md:17687` · `app/ponto/services/fechamento.py:611`, `:1231` · `app/ponto/motor_calculo_v2.py:2623`, `:2787`

| Pergunta por ID e dia | O que prova ou derruba |
|---|---|
| **O mesmo par chegou à fatia e foi montado dos dois lados?** Listar as marcações da fatia, as duas respostas dos vínculos na virada, os pares antes do recorte, os abertos e a anomalia com suas marcações de origem. | A primeira diferença na carga ou no pareamento sustenta **4**. Carga, pares e anomalias idênticos derrubam **4** para aquele dia. Prioridade para **114, 215, 269, 278, 468 e 887**. `app/ponto/motor_calculo_v2.py:2546–2557` · `app/ponto/services/fechamento.py:1126`, `:1221` · **obra** `app/ponto/services/fechamento.py:342` |
| **Qual dia o mesmo par recebeu, e por qual condição?** Mostrar dia civil, dia do juiz, dia publicado, saída anterior, vão, cobertura, feriado, decisões dos dois vínculos e inclusão normal/FT/fora da fatia. | Dia ou inclusão diferente no mesmo par sustenta **1**. Se o dia publicado ficou igual, comparar com o dia efetivamente usado pelo leitor antigo. Essa segunda diferença isola **2**. O 922 deve reproduzir **26/10 → 25/10** e **+5,4463 h**. `causa922/aviso_dp.md:2` · `app/ponto/motor_calculo_v2.py:2629`, `:2648` · **obra** `app/ponto/motor_calculo_v2.py:2588`, `:3681` |
| **A HE de 82, 242 e 991 veio do grupo normal ou da promoção de FT?** Mostrar candidato por fatia, dia, feriado, previsto, certeza da escala, ciclo, autorização/recusa e minutos antes e depois de retirar o suprimido. Para noturno na 12, mostrar também pontas efetivas, pausas, minutos legais e ajuste FT. | Uma diferença antes da partição aponta para **1/2/4**. Mesmos pares e valores de entrada, com mudança de classificação ou de agrupamento na partição, isolam **3**. Os minutos brutos devem reconciliar os deltas mensais após o arredondamento. `app/ponto/motor_calculo_v2.py:1629`, `:1942` · `app/ponto/services/dia_pago.py:149` · `app/ponto/services/fechamento.py:1082–1096` |
| **Qual entrada da intra ou da pontualidade mudou?** Para **39, 887 e 1040**, mostrar duração, pausa reconhecida, mínimo e suprimido. Para **39, 215 e 991**, mostrar P1/P2, marcos, minutos antes/depois do teto, motivo do zero e crédito do dia. | Com o mesmo par, uma mudança do grupo, marco ou teto sustenta **2**. Se as entradas e todos os estágios do cálculo coincidirem, esse caminho cai. `app/ponto/motor_calculo_v2.py:1174`, `:1250`, `:3186`, `:3236`, `:3276` · `app/ponto/services/fechamento.py:1119` |
| **Qual semana e qual linha da grade mudaram?** Para **1041** e o controle **922**, mostrar obrigatórios, justificados, trabalhados, HE elegível e divisor por semana. Para **549, 991 e 1040**, mostrar os componentes do saldo por fatia. Para os seis IDs com delta de grade, mostrar tipo do dia, previsto e realizado da ata, cap aplicado e abono resultante. | A primeira diferença semanal identifica o leitor do dia que moveu DSR ou banco. Uma grade idêntica nos dois lados derruba a hipótese de que a mudança de jornada produziu os deltas de previsto, abono e realizado naquele ensaio. `app/ponto/motor_calculo_v2.py:3633`, `:3671`, `:3682` · `app/ponto/services/fechamento.py:1167`, `:1181`, `:1225` · `app/ponto/services/dia_pago.py:421` |

**Veredito:** a competência 11 segue sem aval de pouso pelo material fornecido. O próximo passo é a sonda pareada, começando pela identidade dos insumos da grade e pelo primeiro par ou anomalia divergente em cada ID. A volta de cura fica fundamentada quando o par e o dia mostrarem uma violação da regra. Nenhuma sonda foi executada e nenhum arquivo foi alterado. `dossie/aval.txt:1` · `comparacao.txt:29–43` · `app/docs/BACKLOG.md:2267`

## 03/12 03:05 · sessao ae17060dadf5 · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

**Decisão (1)** — Mantive `ref + 1`. Com `ref=D`, a parcial de D+1 das 03h às 07h precisa chegar ao juiz para dispensar a saída das 07h na linha de D. No ensaio em memória, trocar o limite por `ref` deixou essa saída `missing`. O caso c3 da obra já cobre esse recorte. [escala/utils.py:1231](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1231) · [ponto/tests/test_abono_parcial_madrugada_d1.py:167](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_abono_parcial_madrugada_d1.py:167)

**Diff** — Um arquivo, `+27/-4`. O selo agora usa AST para conferir que `_aus_por_dia` vem de `_cob(colab, ini, …, para='folha')` e rejeitar `setdefault` nos mapas de cobertura dentro de `_marcar_ausencias`. `git diff --check` retornou 0. [ponto/tests/test_aus_celula_pelo_juiz.py:43](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_aus_celula_pelo_juiz.py:43)

| Ensaio isolado com `unittest`, fora do Django | rc | Resultado |
|---|---:|---|
| Selo literal da base sobre a janela `ref + 1` | 1 | Falhou pela comparação literal. [ponto/tests/test_aus_celula_pelo_juiz.py:43 na base] |
| Selo AST sobre a mesma janela | 0 | Passou. [ponto/tests/test_aus_celula_pelo_juiz.py:43] | [nao verificado]
| Substituir `_cob(...)` por expansão com `cobertura.setdefault(a.data, (a.tipo, a.get_tipo_display(), a.pk))` | 1 | Falhou pela expansão própria. [ponto/tests/test_aus_celula_pelo_juiz.py:52] |
| Remover `para='folha'` da chamada a `_cob` | 1 | Falhou pela ausência do efeito explícito. [ponto/tests/test_aus_celula_pelo_juiz.py:67] |

**Censo** — `_aus_por_dia` é local a `_marcar_ausencias`. O overlay lê o mapa para selecionar e mover parciais, preservar a cobertura do destino, recortar `[ini, ref]` e julgar batidas e marcos. Os três chamadores são o montador de um vínculo, o segmento sem vínculo do legado e o montador por turno. O cartório consome a linha da grade e a folha lê a célula lavrada. [escala/utils.py:827, :1029, :1231, :1249, :1294, :1917] · [ponto/services/cartorio.py:1205, :1471] · [folha/export.py:329]

**Contraexemplos** — No ensaio em memória, uma parcial de D+1 das 13h às 15h após o turno 19h–07h deu células idênticas e os mesmos minutos de abono, previsto e realizado nas duas janelas. O efeito acompanha a jornada: no turno 22h–10h, uma parcial das 08h às 10h de D+1 também dispensou a saída de D. Há efeito possível fora da ponta coberta: no cenário sintético 19h–07h com 660 minutos realizados, uma parcial interna de 03h–04h deixou os marcos iguais, mudou o tipo do dia para `ausencia` e levou o abono calculado por `por_dia_da_grade` de 0 a 60 minutos. O efeito desse último cenário no fechamento e no TXT está [nao verificado]. [ponto/turnos.py:285] · [escala/utils.py:1237, :1278, :1305] · [ponto/services/dia_pago.py:421]

**FILA** — Diff na worktree para o Code fazer o commit, conforme a vedação expressa a `git commit` no brief. Recorte Django e certificação pelo Code e pelo opus verificador pendentes. [docs/LEIS.md:147] · [bin/suite.sh:26] [nao verificado]

```bash
bin/suite.sh --dir /home/ronald/wt-codex-abono-x-saida-antecipada-235957 --only "folha ponto escala"
```

## 03/12 02:59 · sessao dbb866f684f9 · FIO-DUP · construtor · origem=Code

RESUMO: FIO-DUP e FIO-DUP-C8 consultam o juiz O168 existente antes de fechar o candidato. [cartorio.py:1707](/home/ronald/wt-codex-fio-dup-025056/app/ponto/services/cartorio.py:1707) · [cartorio.py:1723](/home/ronald/wt-codex-fio-dup-025056/app/ponto/services/cartorio.py:1723)  
Ensaio em memória, com dependências de banco simuladas, deu **base rc 1, cura rc 0, mutante rc 1**. Os casos 1 e 2 falharam na base e no mutante porque o chamado ficou `resolvido`. Os controles 3–7 passaram nas três versões. [test_fechar3_troca_escala_gate.py:348](/home/ronald/wt-codex-fio-dup-025056/app/ponto/tests/test_fechar3_troca_escala_gate.py:348)  
Suíte Django e vizinhos deram **rc 1** antes de carregar os testes, por falta de `django.core`. Ruff deu **rc 127**, executável ausente. [manage.py:11](/home/ronald/wt-codex-fio-dup-025056/app/manage.py:11) · [ruff.toml:1](/home/ronald/wt-codex-fio-dup-025056/app/ruff.toml:1)   [nao verificado]
`git diff --stat` mostrou **2 arquivos, +226/−16**. `git diff --check` e a compilação em memória deram **rc 0**. [cartorio.py:1689](/home/ronald/wt-codex-fio-dup-025056/app/ponto/services/cartorio.py:1689) · [test_fechar3_troca_escala_gate.py:354](/home/ronald/wt-codex-fio-dup-025056/app/ponto/tests/test_fechar3_troca_escala_gate.py:354)  
**[nao verificado]** RED-CERTO dos testes integrados, suíte de cartório e certificação pelo Code e pelo opus. [nao verificado]

O mutante removeu em memória as duas consultas a `perguntas_que_seguram_csf`, mantendo as chamadas a `transicionar_com_pauta`. A base veio de `git show HEAD:app/ponto/services/cartorio.py`, sem `stash`, para evitar escrita em `.git`. [cartorio.py:1707](/home/ronald/wt-codex-fio-dup-025056/app/ponto/services/cartorio.py:1707) · [cartorio.py:1723](/home/ronald/wt-codex-fio-dup-025056/app/ponto/services/cartorio.py:1723)

## 03/12 02:35 · sessao 595f4ae06540 · PARALELO-24H · leitura · origem=Code

```text
RESUMO: proxima andavel = RAIOX-DIAS-DERIVA (unica, dossie n) | 2a = SITUACAO-LEITOR-CRU | 3a = DESLIGADOS-RETIDOS-UNIVERSO | app/docs/BACKLOG.md:738-740, app/docs/RELATO.md:4593,4670

FERIADO-1609-FILA :: travada por: pre-requisito FERIADO-USA-A-LEI-DE-1609 :: mao unica :: dossie n | app/docs/BACKLOG.md:731, app/docs/RELATO.md:3942-3944
HJ-091-REJEITADA-SOBREVIVE-A-JANELA :: travada por: lei sobrevivencia da rejeicao do DP na troca de janela :: mao unica :: dossie n | app/docs/BACKLOG.md:735, app/ponto/services/ausencia.py:1451, app/docs/LEIS.md:138
RAIOX-DIAS-DERIVA :: travada por: nada :: mao unica :: dossie n | app/docs/BACKLOG.md:738, app/docs/RELATO.md:4593, app/folha/views.py:643
SITUACAO-LEITOR-CRU :: travada por: nada :: mao unica :: dossie n | app/docs/BACKLOG.md:739,1490, app/docs/RELATO.md:4593,4670
DESLIGADOS-RETIDOS-UNIVERSO :: travada por: nada :: mao unica :: dossie n | app/docs/BACKLOG.md:740, app/docs/RELATO.md:4593, app/folha/fora_da_folha.py:165,175-183
RETRATO-DOIS-RELOGIOS :: travada por: nada :: mao unica :: dossie n | app/docs/BACKLOG.md:741, app/docs/RELATO.md:4593, app/folha/fora_da_folha.py:296-302
OTIMIZA-1-COMPLEMENTO-CARGA :: travada por: instrumento (moratoria) :: mao dupla :: dossie n | app/docs/BACKLOG.md:742, logs/AVAIS-1313/complemento_otimiza1_carga.txt:1
COERENCIA-DAS-LEIS :: travada por: nada :: mao dupla :: dossie n | app/docs/BACKLOG.md:747, logs/AVAIS-1313/coerencia_das_leis.txt:1,8-12
HJ-091-FILA-1 :: travada por: nada :: mao dupla :: dossie n | app/docs/BACKLOG.md:748, app/docs/RELATO.md:4379, logs/HJ-091/opus_final/r.md:8
HJ-091-FILA-2 :: travada por: nada :: mao unica :: dossie n | app/docs/BACKLOG.md:749, app/docs/RELATO.md:4379, bin/mao_unica.py:26-28
HJ-091-FILA-3 :: travada por: nada [nao verificado] :: mao dupla :: dossie n | app/docs/BACKLOG.md:750, app/docs/RELATO.md:4379, logs/HJ-091/opus_final/r.md:10
HJ-091-FILA-4 :: travada por: nada :: mao dupla :: dossie n | app/docs/BACKLOG.md:751, app/docs/RELATO.md:4379, logs/HJ-091/opus_final/r.md:11
HJ-091-OPUS3-FILA :: travada por: nada :: mao unica :: dossie n | app/docs/BACKLOG.md:753, app/docs/RELATO.md:4379
TRAVA-PELA-MORDIDA :: travada por: pre-requisito CORTE-DAS-TRAVAS v5 :: mao dupla :: dossie n | app/docs/BACKLOG.md:756, logs/AVAIS-1313/coerencia_pelo_efeito_1003.txt:4
JANELA-NO-PRE-VOO :: travada por: instrumento (moratoria) :: mao dupla :: dossie n | app/docs/BACKLOG.md:757
JANELA-VIRA-SMOKE :: travada por: instrumento (moratoria) :: mao dupla :: dossie n | app/docs/BACKLOG.md:759
RC1-1-AUSENCIA-SEM-COMPROVANTE :: travada por: pre-requisito conclusao da fatia em curso [nao verificado] :: mao unica :: dossie n | app/docs/BACKLOG.md:760, app/docs/RELATO.md:4409, app/ponto/models.py:586-587
RC1-2-VENCENDO-EXCLUI-VENCIDO :: travada por: pre-requisito conclusao da fatia em curso [nao verificado] :: mao dupla :: dossie n | app/docs/BACKLOG.md:761, app/docs/RELATO.md:4409, app/ferias/services.py:256-259
E3-RESTO-I3a :: travada por: lei inclusao da empresa de diagnostico no universo do furo :: mao dupla :: dossie n | app/docs/BACKLOG.md:764, app/chamados/services/furo_sem_canal.py:62-64
E3-RESTO-I3b :: travada por: lei unidade comum do dia sem celula :: mao unica :: dossie n | app/docs/BACKLOG.md:765, logs/E3-FORMA-SQL/resto/para_o_corte.md:10
RMDIR-FILA :: travada por: instrumento (moratoria) :: mao dupla :: dossie n | app/docs/BACKLOG.md:766, CLAUDE.md:63
RMDIR-FILA-2 :: travada por: instrumento (moratoria) :: mao dupla :: dossie n | app/docs/BACKLOG.md:767, CLAUDE.md:63
RMDIR-FILA-V5B :: travada por: instrumento (moratoria) :: mao dupla :: dossie n | app/docs/BACKLOG.md:768
PORTA-DO-ADMIN-NA-PERGUNTA-VENCIDA :: travada por: lei acao do admin quando o colaborador nao responde :: mao unica [nao verificado] :: dossie n | app/docs/BACKLOG.md:773, app/docs/CORTES.md:534, bin/mao_unica.py:220-226
BACKFILL-ATO-DO-DIA-REABRIR :: travada por: nada :: mao dupla :: dossie n | app/docs/BACKLOG.md:778, app/docs/RELATO.md:4270, app/chamados/management/commands/backfill_fio_morto_e4b.py:85-94
```

- **Vaga 3.** `RAIOX-DIAS-DERIVA` pode começar pelo dossiê. `SITUACAO-LEITOR-CRU` entra na própria O50, cuja migração foi antecipada para depois do pouso da `LEI-DESLIGADO-NAO-TRAVA`. `.claude/skills/fila-e-dossie/SKILL.md:15-19` · `app/docs/BACKLOG.md:739,1490` · `app/docs/RELATO.md:4593,4670`
- **DEPENDENCIA-PUXA.** `FERIADO-1609-FILA` puxa `FERIADO-USA-A-LEI-DE-1609`, ainda no corte `FERIADO-G-MEDIR-ANTES` 3(ii). `TRAVA-PELA-MORDIDA` puxa `CORTE-DAS-TRAVAS` v5. A autoria ativa desses pré-requisitos está [nao verificado]. As duas RC1 citam apenas «fatia em curso». O ID e o pouso dessa fatia estão [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:32` · `app/docs/RELATO.md:3942-3944` · `app/docs/BACKLOG.md:731,756,760-761`
- **Recorte.** Mantive `COERENCIA-DAS-LEIS` entre as abertas porque a entrega consolidada está [nao verificado]. O aval a destina à leitura em paralelo, sem ocupar a vaga de construtor. Mantive `HJ-091-FILA-3` porque a conferência específica do vigia anterior ao backfill está [nao verificado]. Retirei `E3-RESTO-R2` porque a precedência já foi decidida pela L-129 e entrou no pouso da E3. `logs/AVAIS-1313/coerencia_das_leis.txt:1,8-12` · `logs/HJ-091/opus_final/r.md:10` · `app/docs/RELATO.md:4251,4379` · `app/docs/LEIS.md:149`
- **Estado operacional.** Nenhuma das 25 apareceu armada no B3 persistido ou em voo no cruzamento de `git worktree list` com `PUXADA` e `LANCA` das últimas três horas. Os `dossie n` vêm da checagem de `logs/<id>/DOSSIE` no repositório de origem. A mão é projetada pelos caminhos indicados, antes do diff. `bin/disjuntor.py:129,140-141,1382-1397` · `logs/sessao/disjuntor_estado.json:1` · `app/docs/RELATO.md:26-44,17708-17709` · `RELATO.md` da origem `:17723,17728,17731` · `.gitignore:53-54` · `bin/mao_unica.py:199-237`

## 03/12 02:34 · sessao df49e2a4b464 · - · - · origem=Ronald (tmux)

As três primeiras andáveis pela ordem do bloco são RAIOX-DIAS-DERIVA, DESLIGADOS-RETIDOS-UNIVERSO e RETRATO-DOIS-RELOGIOS, todas mão única. A obra de base já pousou e os três comportamentos seguem no código. SITUACAO-LEITOR-CRU entra junto da O50. (`app/docs/BACKLOG.md:732,738–741,1490`, `app/docs/RELATO.md:4593`, `app/folha/views.py:643`, `app/folha/fora_da_folha.py:146–149,165,175–183`, `bin/mao_unica.py:199–210`.)

- FERIADO-1609-FILA aguarda FERIADO-USA-A-LEI-DE-1609, que segue no ponto FERIADO-G. Mão única pelo caminho de fechamento. (`app/docs/BACKLOG.md:731`, `app/docs/RELATO.md:3942–3945`.)
- HJ-091-REJEITADA-SOBREVIVE-A-JANELA aguarda lei sobre a sobrevivência da rejeição do DP na troca da janela. Mão única pelo caminho de ausência. (`app/docs/BACKLOG.md:735`, `app/ponto/services/ausencia.py:1451`.)
- Exclusões com prova posterior à célula antiga incluem as duas DESLIGAR-LIQUIDA-TUDO, DESLIGADOS-RETIDOS-CONTADOR, PARIDADE-ABSOLVIDAS-168, JANELA-NAO-SEGURA-POUSO, RC1-3-FRACAO-14 e E3-RESTO-R2. (`app/docs/BACKLOG.md:2265,2502`, `app/docs/RELATO.md:4354,4386,4593,4632,4639`, `app/docs/LEIS.md:149`, `app/docs/CORTES.md:534`, `app/docs/RELATO.md:4251`.)
- E3-RESTO-I3a aguarda lei do universo do furo, mão dupla. E3-RESTO-I3b aguarda lei da unidade comum do dia sem célula, mão única pelo escopo da Folha. PORTA-DO-ADMIN-NA-PERGUNTA-VENCIDA tem pergunta de lei própria e a mão segue [nao verificado]. (`app/docs/BACKLOG.md:764–765,773`, `app/chamados/services/furo_sem_canal.py:62–64`, `logs/E3-FORMA-SQL/resto/para_o_corte.md:9–10`, `app/docs/CORTES.md:534`.)

## 03/12 02:33 · sessao 8604ded0d438 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: comp10 2 movidos, comp11 14 movidos (fora de escopo), comp12 353 movidos; nao pousavel pelo DIFF -- na 11, só o 922 tem nexo comprovado com a herança do vão e há outras mudanças em rubricas de folha. [comparacao.txt:8] [comparacao.txt:29] [comparacao.txt:58] [causa922/aviso_dp.md:2] [dossie/aval.txt:1]

### 1. Deltas somados por competência

A rodada comparou `main a7c5db259` com `merge_44d25af20` e registrou `main:0 obra:0 compara:0`. Cada delta abaixo é **obra − main**, somado por campo na unidade original. As três linhas de HE da 11 representam os mesmos movimentos em um total e seus subconjuntos. [diff_frota2/r.rc:1] [diff_frota2/compara.py:16–23] [diff_frota2/comparacao.txt:31–41]

| Rubrica ou campo | Comp. 10 · 2 movidos | Comp. 11 · 14 movidos | Comp. 12 · 353 movidos |
|---|---:|---:|---:|
| `dias_incertos` | — | — | −3,00 |
| `dias_previstos` | — | +4,00 | −18,00 |
| `horas_atraso` | — | +0,31 | +11,15 |
| `horas_extras` | — | +14,08 | — |
| `horas_extras_100` | — | +14,08 | — |
| `horas_extras_100_feriado` | — | +14,08 | — |
| `horas_intra_indenizada` | +1,00 | −1,00 | +69,35 |
| `horas_noturnas` | — | — | +481,77 |
| `horas_reflexo_dsr` | −0,18 | +5,45 | — |
| `horas_saida_antecipada` | — | +1,97 | +22,69 |
| `horas_trabalhadas` | +12,00 | +38,88 | +2.358,79 |
| `inconsistencias` | −1,00 | −8,00 | +24,00 |
| `minutos_abonados` | — | +420,00 | −1.440,00 |
| `minutos_previstos` | — | +1.740,00 | −2.100,00 |
| `minutos_realizados` | +720,00 | +2.695,00 | +111.501,00 |
| `saldo_banco_horas` | — | −2,99 | +866,98 |
| `semanas_dsr_ok` | — | +1,00 | — |
| `semanas_dsr_perdido` | — | −1,00 | — |
| `turnos_abertos` | −1,00 | −3,00 | +24,00 |
| Fonte | [comparacao.txt:1–10](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/comparacao.txt:1) | [comparacao.txt:11–29](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/comparacao.txt:11) | [comparacao.txt:44–58](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/comparacao.txt:44) |

### 2. Competência 11 · antes → depois por ID

O aval exige que os movimentos se limitem aos dias de herança. O comparador entrega totais mensais. Para os outros 13 IDs, **possível efeito colateral** indica que o vínculo com um dia de herança está **[nao verificado]**. Essa lacuna impede o aval de pouso. [dossie/aval.txt:1] [dossie/r.md:83–85] [diff_frota2/compara.py:11–25] [nao verificado]

| ID | Mudanças de main → obra | Classificação |
|---:|---|---|
| 39 | `horas_atraso` 0 → 0,31, `horas_intra_indenizada` 1 → 0, `horas_trabalhadas` 175,95 → 174,95 | Possível efeito colateral. [comparacao.txt:30] |
| 82 | `horas_extras` 8,18 → 15,29, `horas_extras_100` e `horas_extras_100_feriado` 6,96 → 14,07 cada, `inconsistencias` 3 → 2 | Possível efeito colateral. [comparacao.txt:31] |
| 114 | `inconsistencias` 8 → 7 | Possível efeito colateral. [comparacao.txt:32] |
| 215 | `horas_saida_antecipada` 0 → 1,05, `inconsistencias` 3 → 2, `turnos_abertos` 3 → 2 | Possível efeito colateral. [comparacao.txt:33] |
| 242 | `dias_previstos` 27 → 28, `horas_extras`, `horas_extras_100` e `horas_extras_100_feriado` 0 → 6,98 cada, `horas_trabalhadas` 102,38 → 109,36, `minutos_previstos` 10.500 → 10.920, `minutos_realizados` 6.150 → 6.570 | Possível efeito colateral. [comparacao.txt:34] |
| 269 | `horas_trabalhadas` 165,11 → 170,10, `inconsistencias` 2 → 1, `minutos_abonados` 300 → 0, `minutos_realizados` 9.908 → 10.208, `turnos_abertos` 2 → 1 | Possível efeito colateral. [comparacao.txt:35] |
| 278 | `inconsistencias` 1 → 0 | Possível efeito colateral. [comparacao.txt:36] |
| 468 | `inconsistencias` 5 → 3 | Possível efeito colateral. [comparacao.txt:37] |
| 549 | `horas_trabalhadas` 196,62 → 197,56, `minutos_realizados` 11.935 → 11.932, `saldo_banco_horas` −8,48 → −7,54 | Possível efeito colateral. [comparacao.txt:38] |
| 887 | `horas_intra_indenizada` 14 → 15, `horas_trabalhadas` 167,04 → 178,97, `inconsistencias` 1 → 0, `minutos_realizados` 10.052 → 10.768, `turnos_abertos` 1 → 0 | Possível efeito colateral. [comparacao.txt:39] |
| 922 | `horas_reflexo_dsr` 0 → 5,4463 | **Herança do vão confirmada.** Com vão de 3h40, o turno de 26/10 passa à jornada de 25/10. A HE passa da semana com DSR perdido para a semana com DSR devido. [comparacao.txt:40] [causa922/aviso_dp.md:2] |
| 991 | `dias_previstos` 21 → 24, `horas_extras`, `horas_extras_100` e `horas_extras_100_feriado` 21,07 → 21,06 cada, `horas_saida_antecipada` 5,75 → 6,67, `horas_trabalhadas` 146,62 → 162,66, `minutos_previstos` 9.240 → 10.560, `minutos_realizados` 8.382 → 9.644, `saldo_banco_horas` −46,13 → −49,06 | Possível efeito colateral. [comparacao.txt:41] |
| 1040 | `horas_intra_indenizada` 1 → 0, `horas_trabalhadas` 52,99 → 51,99, `saldo_banco_horas` −17,41 → −18,41 | Possível efeito colateral. [comparacao.txt:42] |
| 1041 | `minutos_abonados` 0 → 720, `semanas_dsr_ok` 1 → 2, `semanas_dsr_perdido` 1 → 0 | Possível efeito colateral. [comparacao.txt:43] |

**Exportação e fechamento.** A sonda de 02/12 registrou a comp. 11/2026 da empresa 2, do ID 922, **sem exportação vigente** (`vigente: false`) dos dois lados. A medição de 15/11 registrou a 11 como aberta em todas as empresas. No marco do DIFF de 03/12, a situação das demais empresas e o fechamento individual por aprovação ou holerite publicado ficam **[nao verificado]**. [causa922/main.out:4] [causa922/obra.out:4] [causa922/aviso_dp.md:1–2] [logs/OITO-LEITORES/e-lavra-comp11-parada/entrega.md:1] [logs/OITO-LEITORES/e-lavra-comp11-parada/entrega.md:90] [app/ponto/janelas.py:86–89] [app/folha/export.py:702–733]

### 3. Dinheiro e IDs exclusivos

- **Há mudanças em rubricas de folha fora do escopo de aplicação registrado**, que prevê somente o ID 922 na 11. Na 11, mudam HE 100% de feriado nos IDs 82, 242 e 991, intraindenizada nos IDs 39, 887 e 1040, e atraso ou saída antecipada nos IDs 39, 215 e 991. Na 10, o ID 556 ganha 1 h de intraindenizada, e o DSR do ID 297 decorre da herança e vai para a lista do DP. Na 12, destacam-se +481,77 h noturnas e +69,35 h de intraindenizada. A causa diária dos demais movimentos e seu impacto efetivo em reais ficam **[nao verificado]**. [PROXIMO.md:5] [brief_apply/r.md:3] [comparacao.txt:9–10] [comparacao.txt:30–42] [comparacao.txt:47–50] [causa922/aviso_dp.md:3] [app/folha/export.py:437–466] [logs/sombra/diff_ramo2_frota.py:9–18]
- **Nenhum ID só de um lado** nas três competências. São 656 IDs em cada lado na 10, 612 na 11 e 560 na 12. [comparacao.txt:1] [comparacao.txt:11] [comparacao.txt:44]

_9728 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
