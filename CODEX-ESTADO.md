# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 12:06** · publicado em **05/12/2026 12:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 12:06 · sessao b276a462ca4f · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

RESUMO: achado 1 | proximo: cruzar a sonda com os carimbos pre-apply | onde: app/docs/RELATO.md:950  
leis lidas: L-085 app/docs/LEIS.md:117, L-097 app/docs/LEIS.md:115, L-099 app/docs/LEIS.md:122, L-113 app/docs/LEIS.md:155

O código permite que o `FechamentoMensal` aberto fique defasado. O cron diário de pré-fechamento grava pauta do DP, e o recálculo dos valores roda por ato do DP ou por evento do colaborador. Isso explica **como** os 48 casos puderam chegar ao apply com valores diferentes. O melhor indício de **qual mudança** entrou no apply é o trio de HE de feriado, compatível com um pouso anterior à RAMO2-B. O dono por colaborador segue [nao verificado]. `app/config/crons.py:405–406`, `app/config/crons.py:1158–1165`, `app/folha/management/commands/pre_fechamento.py:53–61`, `app/ponto/services/fechamento.py:1984–2006`, `app/docs/RELATO.md:18430`, `app/docs/RELATO.md:950`

## Classificação por classe

| Classe | Leitura dos 48 |
|---|---|
| **1. FM defasado** | Mecanismo plausível para as três famílias de números. Projetar de novo depende de um ato ou evento que alcance aquele colaborador e aquela competência. Algumas alterações de insumo só invalidam o carimbo. A idade do FM de cada ID imediatamente antes do apply está [nao verificado]. `app/ponto/services/fechamento.py:1804–1820`, `app/ponto/services/fechamento.py:1836–1844`, `app/ponto/services/fechamento.py:1984–2006` |
| **2. Cadastro ou célula posterior** | **21** mudaram `dias_previstos` ou `minutos_previstos` e **7** mudaram `minutos_abonados`. A primeira hipótese é comparar célula, vínculo e cobertura de ausência para os 21, e criação, aprovação, edição ou retirada de cobertura para os 7. Nos IDs **215, 935 e 975**, a pista é turno, trabalhado ou DSR. O dono **CADASTRO**, **BATIDA** ou **ESTRUTURA** depende do fato por dia. [nao verificado] `fora_c4_delta.out:1`, `app/ponto/services/fechamento.py:778–830`, `app/ponto/services/fechamento.py:1207–1228`, `app/ponto/management/commands/e6_oraculo.py:53–70` |
| **3. Regra de código anterior incorporada no apply** | **18** têm delta igual em `horas_extras`, `horas_extras_100` e `horas_extras_100_feriado`. São **17 quedas** e **uma alta**, no **82 (+6,51 h)**. O **1050** também está entre os 21 de previsto. Para as quedas, o candidato mais forte é **FERIADO-SEM-LIMITE-DO-SUPRIMIDO**. O código soma a mesma dobra nas três rubricas e o DIFF anterior registra quedas desse mesmo trio na 11. A alta do 82 precisa de explicação própria. O nexo por ID e o dono **ESTRUTURA** para cada caso estão [nao verificado]. `fora_c4_delta.out:1`, `app/ponto/services/fechamento.py:1113–1132`, `app/ponto/services/dia_pago.py:139–157`, `app/docs/RELATO.md:18430`, `app/docs/RELATO.md:18602` |

### Quem grava o FM aberto

- **Ato do DP.** O botão **Recalcular** e o comando com `--apply` chamam `recalcular_fechamento_mes`. O escritor cria o FM faltante com `status='aberto'` e, no ramo aberto, grava os valores com `derivado_em`. Aprovação e reabertura têm operações próprias para o status. `app/ponto/views.py:1258–1284`, `app/ponto/management/commands/recalcular_fechamento.py:117–133`, `app/ponto/services/fechamento.py:1094–1097`, `app/ponto/services/fechamento.py:1274–1288`, `app/ponto/services/fechamento.py:1488–1519`
- **Evento.** A porta da batida, a edição ou regeneração de célula com recálculo, a decisão de HE e a validação de folga ou disputa podem chamar o escritor para **um colaborador na competência do fato**, normalmente no `on_commit`. Os signals de batida e ausência têm caminhos de recomputação de turno e julgamento do dia. A porta de ausência, quando muda um insumo da folha, invalida a projeção, zerando `derivado_em` e atualizando `atualizado_em`. A regeneração de frota também tem caminho com `recalculo=False`. `app/ponto/registro_batida.py:175–201`, `app/ponto/portas/celula.py:495–510`, `app/ponto/portas/celula.py:675–701`, `app/ponto/portas/he.py:249–250`, `app/chamados/services/validacao.py:641–642`, `app/chamados/services/validacao.py:812–814`, `app/ponto/services/fechamento.py:1984–2028`, `app/ponto/signals.py:19–36`, `app/ponto/signals.py:136–157`, `app/ponto/services/ausencia.py:154–195`, `app/ponto/services/fechamento.py:1840–1844`, `app/escala/services/cadastro_tipo.py:344–356`
- **Cron.** A agenda da cópia registra `pre_fechamento --apply` às **05:25**, que grava pauta. `lavrar_retrato_folha` grava `RetratoFolha`, e `projecoes_vencidas` conta projeções vencidas. `recalcular_fechamento` está explicitamente fora da agenda. Os comentários da porta de evento mencionam um cron de recuperação, mas a agenda da cópia não dá base para esperar um recálculo diário de frota. Crontab efetivamente instalado e execuções em produção [nao verificado]. `app/config/crons.py:405–406`, `app/folha/management/commands/pre_fechamento.py:53–61`, `app/folha/management/commands/lavrar_retrato_folha.py:62–79`, `app/config/crons.py:1158–1165`, `app/config/crons.py:1174–1184`, `app/ponto/services/fechamento.py:2022–2028`

### O que fecharia o dono por colaborador

- **Célula e vínculo.** Na janela de apuração da empresa, cruzar `CelulaDia.data`, `origem`, `editada_em`, `gerada_em` e `regenerada_em` com `trabalha`, `dna_anterior`, `dna` e `escala_geradora_id`. Conferir a vigência e a âncora do vínculo no dia que moveu. Um carimbo posterior localiza a alteração. A comparação do dia e da rubrica é que demonstra seu efeito. `app/ponto/janelas.py:21–32`, `app/ponto/janelas.py:65–68`, `app/escala/models.py:871–876`, `app/escala/models.py:985–988`, `app/escala/models.py:1692–1743`, `app/ponto/services/fechamento.py:797–805`
- **Abono e afastamento.** Em `ponto.Ausencia`, cruzar `data`/`data_fim`, `tipo`, `status`, `minutos`, `hora_ini`/`hora_fim` e `criado_em`, `aprovada_em`, `atualizado_em`. A folha considera as aprovadas, e o catálogo identifica os tipos abonáveis. O afastamento usado pelo ponto vem de `Ausencia`, inclusive `afastamento_inss`. `ferias.Afastamento` tem `data_inicio`, `data_retorno_real`, `criado_em` e `atualizado_em` próprios. Para DSR ou turno, conferir também `Justificativa.data_turno` e `aprovada_em`, e `Batida.criado_em` e `retratada_em`. `app/ponto/models.py:683–686`, `app/ponto/models.py:746–774`, `app/ponto/models.py:812–827`, `app/ponto/turnos.py:2548–2572`, `app/ponto/turnos.py:2781–2802`, `app/ferias/models.py:510–525`, `app/ponto/models.py:139–147`, `app/ponto/models.py:163–183`, `app/ponto/models.py:68–82`
- **Feriado.** A data do `core.Feriado` é a do feriado. O instante da mudança vem de `LogAuditoria.criado_em`, com `modelo='Feriado'`, `objeto_id`, `acao`, `valor_antes` e `valor_depois` nos atos da tela. Cruzar data e abrangência com o local do vínculo **naquele dia**. O signal regenera células futuras com `recalculo=False`. `app/core/models.py:5–28`, `app/core/models.py:285–307`, `app/core/views_config.py:59–94`, `app/core/views_config.py:184–200`, `app/core/feriados.py:135–166`, `app/core/signals.py:28–43`, `app/ponto/services/cadastro_futuro.py:63–89`

### Pousos anteriores ao apply

O `git log --first-parent --since=2026-11-26 HEAD -- app/ponto app/folha` falhou porque a cópia está sem metadados Git. O histórico completo por caminho e a posição de cada pouso em relação à última derivação individual estão [nao verificado]. [nao verificado]

- **`03e430f59` — FERIADO-SEM-LIMITE-DO-SUPRIMIDO.** É o candidato principal para as quedas nas três rubricas. O RELATO registra o deploy e um DIFF da 11 com **17 casos da empresa 2 (-17,89 h)** e **4 da empresa 3 (-4,24 h)**. O padrão bate, e os totais e sinais do anexo diferem. A ligação exige cruzar ID e dia, usando os mesmos insumos antes e depois do pouso. `app/docs/RELATO.md:19401`, `app/docs/RELATO.md:18430`, `app/docs/RELATO.md:18602–18603`, `fora_c4_delta.out:1`
- **`b81fa076e` — FERIADO-L097-MOTOR.** Mudou o tratamento de HE de feriado e é relevante para a investigação. A L-097 registra impacto medido na **10** e **zero na 11 e na 12** naquele DIFF. `app/docs/RELATO.md:18708`, `app/docs/LEIS.md:115`
- **`54f9b267e` — RAMO2-HERANCA-VAO.** Pouso anterior à RAMO2-B que mexe na atribuição do par ao dia da jornada. Pode entrar na comparação de feriado ou DSR. O efeito sobre estes 48 está [nao verificado]. A versão recente **c23** de ABONO aparece aprovada e aguardando a inteira de pouso, com falhas registradas depois. O deploy dela até o apply está [nao verificado]. `app/docs/RELATO.md:20540`, `app/ponto/motor_calculo_v2.py:2629–2638`, `app/docs/RELATO.md:460–461`, `app/docs/RELATO.md:1295–1296`

## Sonda Python para `bin/sonda_leitura.sh`

O apply sobrescreve `derivado_em` e toca `atualizado_em` nos FMs que recalcula. `criado_em` é a criação da linha. Em banco pós-apply, os carimbos vivos respondem sobre o que aconteceu **depois** deles. Para investigar o intervalo anterior ao apply, use uma foto pré-apply que preserve os carimbos ou preencha `PRE` com a derivação anterior por ID e o limite temporal verificado. O RELATO registra `snap.PRE.out`, mas seu conteúdo está [nao verificado]. A foto JSON padrão do comando contém rubricas e omite os carimbos. `app/ponto/models.py:456–482`, `app/ponto/services/fechamento.py:1281–1288`, `app/ponto/services/fechamento.py:1304–1333`, `app/docs/RELATO.md:948–949`, `app/ponto/management/commands/recalcular_fechamento.py:54–70`, `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`

A sonda imprime uma linha TSV por ID. As seis colunas iniciais são **ID**, **FM atualizado**, **FM criado**, **FM derivado**, **maior regeneração na janela** e **base usada**. Depois vêm dois blocos de seis colunas, o primeiro após a base usada e o segundo após `atualizado_em`. Cada bloco traz **maior regeneração**, **células editadas**, **abonos criados**, **abonos com aprovação posterior**, **afastamentos criados em `ponto.Ausencia`** e **afastamentos criados em `ferias.Afastamento`**. As datas saem em microssegundos Unix. `-1` significa carimbo ausente ou comparação indisponível. Os registros atuais preservam a última regeneração da célula, e o recorte `PRE` sobre dados atuais não recupera versões sobrescritas ou linhas removidas. `app/escala/models.py:1713–1743`, `app/ponto/models.py:481–482`, `app/ponto/models.py:823–827`, `app/ferias/models.py:510–525`

O Python está inline. A sintaxe e o conjunto de 48 IDs únicos foram conferidos em memória. Execução com ORM e banco [nao verificado]. O wrapper tem preparação e trilha próprias, por isso fica para o ambiente de sonda. `bin/sonda_leitura.sh:115–164`, `bin/sonda_leitura.sh:191–193`, `bin/sonda_leitura.sh:235–251`

```python
from datetime import datetime

from django.db import connection, transaction
from django.db.models import Max, Q

from escala.models import CelulaDia
from ferias.models import Afastamento
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, FechamentoMensal
from ponto.turnos import TIPOS_AFASTADO, _q_cobertura

ALVOS = {
    2: (
        207, 212, 215, 236, 243, 263, 346, 384, 389, 398, 399, 473, 493,
        583, 610, 617, 618, 622, 696, 822, 826, 884, 889, 918, 921, 928,
        933, 935, 961, 962, 975, 978, 991, 993, 994, 1015, 1023, 1046, 1050,
    ),
    3: (82, 89, 114, 145, 638, 909, 1022, 1024),
    4: (38,),
}

# Opcional, somente com carimbos recuperados da foto anterior ao apply.
# colab_id -> (derivado_em ISO com fuso, limite PRE ISO com fuso).
PRE = {}


def unix_us(instante):
    return -1 if instante is None else round(instante.timestamp() * 1_000_000)


def depois(campo, base, limite):
    filtro = {f"{campo}__gt": base}
    if limite is not None:
        filtro[f"{campo}__lte"] = limite
    return filtro


def medir(celulas, abonos, afast_ponto, afast_ferias, base, limite=None):
    if base is None:
        return (-1,) * 6
    criadas = depois("criado_em", base, limite)
    max_reg = celulas.filter(
        **depois("regenerada_em", base, limite)
    ).aggregate(maximo=Max("regenerada_em"))["maximo"]
    return (
        unix_us(max_reg),
        celulas.filter(origem="editada", **depois("editada_em", base, limite)).count(),
        abonos.filter(**criadas).count(),
        abonos.filter(status="aprovada", **depois("aprovada_em", base, limite)).count(),
        afast_ponto.filter(**criadas).count(),
        afast_ferias.filter(**criadas).count(),
    )


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    ids = [cid for grupo in ALVOS.values() for cid in grupo]
    fechamentos = {
        cid: (criado, atualizado, derivado)
        for cid, criado, atualizado, derivado in FechamentoMensal.objects.filter(
            mes=11, ano=2026, colaborador_id__in=ids
        ).order_by().values_list(
            "colaborador_id", "criado_em", "atualizado_em", "derivado_em"
        )
    }
    tipos_abono = tuple(Ausencia.TIPOS_PAGOS)

    for empresa, grupo in ALVOS.items():
        inicio, fim = janela_fechamento(11, 2026, empresa)
        cobertura = _q_cobertura(inicio, fim)
        for cid in grupo:
            criado, atualizado, derivado = fechamentos.get(cid, (None, None, None))
            celulas = CelulaDia.objects.filter(colaborador_id=cid, data__range=(inicio, fim))
            ausencias = Ausencia.objects.filter(cobertura, colaborador_id=cid)
            abonos = ausencias.filter(tipo__in=tipos_abono)
            afast_ponto = ausencias.filter(tipo__in=TIPOS_AFASTADO)
            afast_ferias = Afastamento.objects.filter(
                Q(data_retorno_real__isnull=True) | Q(data_retorno_real__gt=inicio),
                colaborador_id=cid, data_inicio__lte=fim,
            )
            max_reg = celulas.aggregate(maximo=Max("regenerada_em"))["maximo"]
            insumos = (celulas, abonos, afast_ponto, afast_ferias)
            base, limite = derivado, None
            if cid in PRE:
                base, limite = map(datetime.fromisoformat, PRE[cid])
            print(
                cid, unix_us(atualizado), unix_us(criado), unix_us(derivado),
                unix_us(max_reg), unix_us(base),
                *medir(*insumos, base, limite),
                *medir(*insumos, atualizado),
                sep="\t",
            )

print("FIM-DA-SONDA")
```

## 05/12 12:06 · sessao f6fdc5f930a9 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

A c7 descarta `option_string` em `_` na origem e preserva a assinatura de `argparse.Action`, inclusive chamadas por palavra-chave. O repositório já usa `_` para descarte explícito. [Correção](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/core/management/commands/crons.py:24) · [Precedente](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/relatorios/tests/test_lote_erro_diz_que_e_erro.py:133)

**RED e mutante.** O contrato existente acusou `unused variable 'option_string'` com rc 3 na `inteira_c6`. O mutante remove a linha `_ = option_string` e recompõe o arquivo da base byte a byte. A execução com Vulture na cura e no mutante fica pendente para o Code. [Log do RED](/home/ronald/saas-hasner/logs/CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c6/suite.log:8017) · [Registro do mutante](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/r.md:7)

**Checagem local.** O contrato parou na importação de `django.test`. O Ruff 0.17.4 disponível localmente passou, e a checagem isolada com `argparse` preservou sete cenários e a chamada por palavra-chave. [Resultado local](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/r.md:8) [nao verificado]

Pela leitura, o diff da obra fica fora do caminho do smoke de clique que falhou no subprocesso do Chromium. O `r.md` registra essa análise, os dois vermelhos do diagrama e a linha LEI-AKITA. [Relatório da c7](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/r.md:1)

## 05/12 11:52 · sessao 863968018ecf · RAMO2-B-EM-TURNO-QUE-CRUZA · sonda · origem=Code

RESUMO: verde | proximo: conferir critérios do apply de 11/2026 | onde: app/ponto/services/fechamento.py:38  
leis lidas: L-097 (app/docs/LEIS.md:115), L-092 (app/docs/LEIS.md:125), L-113 × DINHEIRO 2 (app/docs/LEIS.md:156), DINHEIRO itens 1 e 2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20 e :30).

O conteúdo de `r.md` segue nesta resposta, conforme a restrição de somente leitura. A execução em PROD, o schema efetivo `juliani` e a transação `READ ONLY` ficam [nao verificado].

### JSON fornecido, na íntegra

```json
{"empresas": {"1": {"competencia_fechada": 0, "exportacao_dominio": {"entregue_k6": 0, "nao_invalidadas": 0, "sha256_dos_hashes": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945"}, "fechamento_mensal": {"por_status": {"aberto": 3, "aprovado": 0, "exportado": 0, "outros": 0}, "total": 3}}, "2": {"competencia_fechada": 0, "exportacao_dominio": {"entregue_k6": 0, "nao_invalidadas": 0, "sha256_dos_hashes": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945"}, "fechamento_mensal": {"por_status": {"aberto": 479, "aprovado": 0, "exportado": 0, "outros": 0}, "total": 479}}, "3": {"competencia_fechada": 0, "exportacao_dominio": {"entregue_k6": 0, "nao_invalidadas": 0, "sha256_dos_hashes": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945"}, "fechamento_mensal": {"por_status": {"aberto": 116, "aprovado": 0, "exportado": 0, "outros": 0}, "total": 116}}, "4": {"competencia_fechada": 0, "exportacao_dominio": {"entregue_k6": 0, "nao_invalidadas": 0, "sha256_dos_hashes": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945"}, "fechamento_mensal": {"por_status": {"aberto": 23, "aprovado": 0, "exportado": 0, "outros": 0}, "total": 23}}}, "guarda_competencia": 0}
```

### Competência 11/2026 por empresa

Valores transcritos do JSON fornecido. Conferência independente em PROD [nao verificado].

| Empresa | `entregue_k6` | `ExportacaoDominio` não invalidadas | `FechamentoMensal` aberto | aprovado | exportado | outros | total | `competencia_fechada` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0 | 0 | 3 | 0 | 0 | 0 | 3 | 0 |
| 2 | 0 | 0 | 479 | 0 | 0 | 0 | 479 | 0 |
| 3 | 0 | 0 | 116 | 0 | 0 | 0 | 116 | 0 |
| 4 | 0 | 0 | 23 | 0 | 0 | 0 | 23 | 0 |

O K6 verifica se há uma exportação vigente e válida. O JSON traz `entregue_k6 = 0` nas quatro empresas. Na cópia, `GUARDA_COMPETENCIA` contém somente a entrada de 09/2026. `app/folha/export.py:693`, `app/ponto/services/fechamento.py:38`

nenhuma entregue

## 05/12 11:48 · sessao 44ca9eee54d0 · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir 11/2026 em PROD nas empresas 1–4 | onde: app/docs/BACKLOG.md:2271  
leis lidas: DINHEIRO 1–2 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–39`), L-092 (`app/docs/LEIS.md:125`), L-110 (`app/docs/LEIS.md:136`), L-113 (`app/docs/LEIS.md:155–156`), ESPELHO-ONLINE (`app/docs/CORTES.md:662`).

O pouso de `60b7c7c0a` em 05/12 está comprovado, com deploy às 11:40:41 e smoke HTTP 200. O BACKLOG mantém **apply 11 + reversão + prova de frota** pendentes para o PRONTO. [pouso/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/pouso/r.rc:1) · `app/docs/RELATO.md:939` · `app/docs/BACKLOG.md:2271`

## 1. Sonda `sonda_comp11.py`

Na cópia fornecida, `GUARDA_COMPETENCIA` tem apenas a chave `(9, 2026)`. A sonda confere a chave `(11, 2026)` na árvore carregada pelo executor. As contagens atuais de PROD estão [nao verificado]. `app/ponto/services/fechamento.py:38–52` · `bin/sonda_leitura.sh:226–240`

A saída da sonda traz um JSON com as quatro empresas, inclusive grupos vazios. `nao_invalidadas` conta linhas com `invalidada_em` nulo. `entregue_k6` informa se há TXT vigente segundo o juiz da entrega. O SHA-256 resume a lista ordenada dos hashes armazenados. O mensal sai pelo campo `status`, com `competencia_fechada` pela regra da tranca. `app/folha/models.py:75–99,192–226` · `app/folha/export.py:661–699` · `app/ponto/models.py:401–413` · `app/colaboradores/models.py:321` · `app/ponto/services/fechamento.py:1643–1650`

Invocação na raiz operacional, com o arquivo pertencente ao chamador: `bash bin/sonda_leitura.sh logs/RAMO2-B-EM-TURNO-QUE-CRUZA/apply11_dossie/sonda_comp11.py`. O envelope seleciona `juliani`; ele próprio regrava a credencial e registra a execução. Nesta leitura, validei a sintaxe em memória e entrego o script em texto. Execução no Django e em PROD [nao verificado]. `bin/sonda_leitura.sh:54–59,84–90,115–143,235–251`

```python
import json
from hashlib import sha256

from django.db import connection, transaction
from django.db.models import Count, Q

from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.models import FechamentoMensal
from ponto.services.fechamento import GUARDA_COMPETENCIA, competencia_trancada


MES, ANO = 11, 2026
EMPRESAS = (1, 2, 3, 4)
ESTADOS = ("aberto", "aprovado", "exportado")

if connection.schema_name != "juliani" or connection.in_atomic_block:
    raise SystemExit("Sonda exige schema juliani e transacao propria.")

resultado = {
    "guarda_competencia": int((MES, ANO) in GUARDA_COMPETENCIA),
    "empresas": {},
}

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    exportacoes_por_empresa = {empresa_id: [] for empresa_id in EMPRESAS}
    exportacoes = list(
        ExportacaoDominio.objects
        .filter(mes=MES, ano=ANO, empresa_id__in=EMPRESAS)
        .only("empresa", "mes", "ano", "invalidada_em", "hash_sha256")
        .order_by()
    )
    for registro in anotar_vigencia(exportacoes):
        exportacoes_por_empresa[registro.empresa_id].append(registro)

    linhas_fm = (
        FechamentoMensal.objects
        .filter(mes=MES, ano=ANO, colaborador__empresa_id__in=EMPRESAS)
        .order_by()
        .values("colaborador__empresa_id")
        .annotate(
            total=Count("pk"),
            **{estado: Count("pk", filter=Q(status=estado)) for estado in ESTADOS},
        )
    )
    fm_por_empresa = {linha["colaborador__empresa_id"]: linha for linha in linhas_fm}

    for empresa_id in EMPRESAS:
        registros = exportacoes_por_empresa[empresa_id]
        hashes = sorted(
            registro.hash_sha256 for registro in registros
            if registro.invalidada_em is None
        )
        hashes_serializados = json.dumps(hashes, separators=(",", ":")).encode("utf-8")

        fm = fm_por_empresa.get(empresa_id, {})
        total_fm = fm.get("total", 0)
        por_status = {estado: fm.get(estado, 0) for estado in ESTADOS}
        por_status["outros"] = total_fm - sum(por_status.values())

        resultado["empresas"][empresa_id] = {
            "exportacao_dominio": {
                "nao_invalidadas": len(hashes),
                "sha256_dos_hashes": sha256(hashes_serializados).hexdigest(),
                "entregue_k6": int(
                    competencia_entregue(empresa_id, MES, ANO, exportacoes=registros)
                ),
            },
            "fechamento_mensal": {"total": total_fm, "por_status": por_status},
            "competencia_fechada": int(competencia_trancada(empresa_id, MES, ANO)),
        }

print(json.dumps(resultado, sort_keys=True))
```

## 2. Rito do apply 11

**Se nenhuma das quatro empresas tiver a 11 entregue**, o ato é pré-aprovado pelo DINHEIRO 1. Gere antes, em `logs/`, o snapshot de reversão por colaborador e campo para a 11 e os hashes das competências exportadas do escopo. Use a porta `recalcular_fechamento --mes 11 --ano 2026 --empresa <id> --apply` por empresa. Colha a foto posterior, prove a igualdade dos hashes das exportadas e publique a prova de frota inteira no RELATO no mesmo marco. Registre `aplicado, revise` em PENDENTES. Se o DIFF surpreender antes do ato, registre `PAROU: <motivo>`. A porta de reversão dos campos do mensal é `restaurar_fechamento`, com motivo. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–24` · `app/ponto/management/commands/recalcular_fechamento.py:74–88,127–133` · `app/ponto/services/fechamento.py:1523–1567` · `app/docs/RELATO.md:19419–19426`

**Se alguma empresa tiver a 11 entregue e a competência estiver fora da guarda**, a L-113 dá a via de recálculo genérica. Para o ato de frota desta obra, publique antes no RELATO o DIFF da 11 contra o gravado, com o efeito da RAMO2 e o delta esperado do apply. Aguarde o **`!` próprio** para o escopo exportado. Após o ato autorizado, registre a trilha e leve ao DP os dois números, pago e devido. O fluxo ESPELHO-ONLINE manda a lista em Pauta DP, sem TXT de reposição, e prevê `git revert` como volta do código. Se houver reemissão de TXT, a L-113 preserva a versão anterior. `app/docs/LEIS.md:155–156` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33` · `app/docs/PROMPTS.md:3532` · [apply11_dossie/q.md:2](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/apply11_dossie/q.md:2) · `app/docs/CORTES.md:662`

**Se a sonda encontrar entrega e linha na guarda**, vale a via da L-092. O gravado fica protegido do recálculo genérico e eventual mudança exige `!`, DIFF anterior, reversão, prova posterior e a porta `REGEN-EM-EXPORTADA`. `app/docs/LEIS.md:125,156` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:33–39`

### Precedente FERIADO-UM-JUIZ

O recibo do precedente marcou **4/4 empresas com rc 0 e hashes iguais**. Naquele ato, a 11 tinha zero `ExportacaoDominio`. [apply11/apply11.rc:1](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.rc:1) · `app/docs/RELATO.md:19421–19424`

| Arquivo em `logs/FERIADO-UM-JUIZ/` | Reuso para a RAMO2-B |
| --- | --- |
| `apply11/apply11.sh` | Reusar a sequência hash PRE → porta por empresa → hash POS → foto da frota. Trocar obra, pasta, motivo e aval. Fazer qualquer falha por empresa ou divergência de hash sair com rc diferente de zero. O molde grava `rc=0` fixo na última linha. [apply11.sh:4](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:4) · [apply11.sh:15](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:15) |
| `apply11/hash.py`, `hash.PRE.out`, `hash.POS.out` | Reusar o cálculo e o formato da prova. Descobrir as exportadas no momento do ato, pois o molde fixa 06–10, e emitir apenas contagens e hashes. Gerar PRE e POS novos. [hash.py:8](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/hash.py:8) · [hash.py:13](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/hash.py:13) |
| `pouso/rev/snap.py`, `pouso/rev/reversao_antes_deploy_1135.out`, `apply11/snap.POS.out` | Reusar o formato da foto por colaborador e campo, tomando PRE imediatamente antes do apply e POS depois. Na RAMO2-B, a foto da 11 cobre as empresas 1–4. O molde cobre só 2–4 e também fotografa a 12. [snap.py:5](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/pouso/rev/snap.py:5) · [apply11.sh:11](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:11) |
| `apply11/prova_frota11.py`, `apply11/prova_frota11.out`, `d3/diff/compara.tsv` | Reusar o comparador e o formato de prova, com rubricas e critérios da RAMO2-B. Confrontar efetivamente o observado com o delta esperado. O script do precedente carrega `d3` e depois calcula a saída só a partir das fotos. A tabela do d3 distingue efeito do código de delta contra o gravado. [prova_frota11.py:7](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/prova_frota11.py:7) · [prova_frota11.py:14](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/prova_frota11.py:14) · `app/docs/RELATO.md:19409–19416,19424` |

`padrao=CQRS com projecoes reconstruiveis` no apply e `padrao=Shadow mode / Parallel run` na medição. `app/docs/GLOSSARIO.md:22,25` · `app/docs/PLANO-PADROES.md:28–34`

## 3. DIFF de frota e DiaPago

**Sim.** Os dois arquivos do achado 1 do `final_c3` existem e foram colhidos na sombra com `rc=par:0 compara:0`, comparando `c9e7cf39c` com `4d9fbd6e1` no c4. [final_c3/laudo.md:2](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c3/laudo.md:2) · [diff_frota_c4/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/r.rc:1) · [diapago_frota_c4/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/r.rc:1) · `app/docs/RELATO.md:957`

- **Frota** — [`logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:142`](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:142) é a entrada da 11. As entradas da 10 e da 12 estão nas linhas `1` e `299`.
- **DiaPago** — [`logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/comparacao.txt:2`](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/comparacao.txt:2) é a entrada da 11. As entradas da 10 e da 12 estão nas linhas `1` e `3`.

O `APROVA-DIFF` do c7 identifica a árvore de pouso `0bf220e16`. A publicação do DIFF contra o gravado atual para um eventual **apply 11 exportado** segue [nao verificado]. [final_c7/laudo.md:3](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c7/laudo.md:3) · [final_c7/laudo.md:9](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c7/laudo.md:9) · `app/docs/LEIS.md:156`

## 05/12 11:47 · sessao e1992366be2b · - · - · origem=Ronald (tmux)

- A obra pousou em `60b7c7c0a`, com deploy às 11:40:41. O BACKLOG ainda registra APPLY 11, reversão e frota como pendentes do PRONTO, embora o `PROXIMO.md` diga “obra fechada”. `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/pouso/r.rc:1`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/PROXIMO.md:2-3`, `app/docs/BACKLOG.md:2271`.
- **11 não exportada** — DINHEIRO 1 pré-aprova a relavratura pela porta. Gerar reversão por colaborador e campo antes, conferir hashes antes e depois das exportadas e publicar a prova da frota inteira no RELATO no mesmo marco. Registrar `aplicado, revise` em PENDENTES, com a frase de reversão. Se a medida surpreender, registrar `PAROU: <motivo>`. `.claude/skills/dinheiro-e-exportacao/SKILL.md:18-24`, `.claude/skills/paradas-e-avais/SKILL.md:42-46`.
- **11 exportada sem guarda** — L-113 permite o caminho genérico com trilha, DIFF de impacto publicado antes do ato de frota e aviso ao DP com os dois números. O aval do pouso proíbe o apply exportado neste ato, portanto precisa de `!` próprio. Guardar o TXT anterior intacto. A skill também registra ESPELHO-ONLINE, com lista do ato em Pauta DP sem TXT de reposição automático. Se houver reemissão autorizada, o novo TXT substitui mantendo o anterior. `app/docs/PROMPTS.md:3532`, `app/docs/LEIS.md:155-156`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-36`.
- **11 exportada com guarda, se o cadastro mudar** — L-092 e DINHEIRO 2 exigem `!` e REGEN-EM-EXPORTADA, com DIFF antes, reversão, trilha, hashes e prova depois. Nesta cópia a guarda só tem 09/2026. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, `app/ponto/services/fechamento.py:38-52`.

**Precedente físico**, em `/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/`:

- `apply11/apply11.sh:4-15` dá o molde da porta por empresa 1–4, hash antes e depois e foto posterior. Trocar aval, commit, escopo e saída. A linha 15 imprime `rc=0` mesmo que os hashes difiram ou alguma empresa falhe, condições que precisam ser efetivamente conferidas no ato.
- `apply11/hash.py:8-17` dá o molde do hash dos fechamentos e do histórico de exportações. Atualizar o universo das exportadas e emitir só contagens e hashes. `pouso/rev/snap.py:5-15` dá o molde da reversão, que precisa ser refeita para as empresas e o escopo da RAMO2.
- `apply11/prova_frota11.py:5-32` e `apply11/prova_frota11.out:1` dão o molde da comparação das duas fotos por empresa e rubrica. O script carrega `d3/diff/compara.tsv:1`, mas não usa o conteúdo carregado para aferir o delta observado. Na RAMO2, conferir explicitamente contra o DIFF e registrar entradas e saídas do universo. `app/docs/RELATO.md:19407-19426` registra a execução, os três comprovantes e a reversão do precedente.

**DIFF existente.** O achado de `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c3/laudo.md:2` foi medido na sombra em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:1`, `:142`, `:299` e `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/comparacao.txt:1-3`. Os dois `r.rc:1` dão sucesso na comparação `c9e7cf39c` × `4d9fbd6e1`. Houve drill e classificação por motor na revisão posterior, e o final c7 conferiu que a recomposição manteve os 40 arquivos da c6. Um DIFF integral refeito contra a árvore pousada está [nao verificado]. `app/docs/RELATO.md:709`, `:725`, `:732`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c7/laudo.md:3-9`.

`padrao=Backfill / Reprocessing` para o apply. `app/docs/GLOSSARIO.md:24`. O wrapper configura a credencial e grava trilha, enquanto executa o Python como `leitor` no schema `juliani`. Por isso, a sonda pode ser entregue como código somente leitura sem invocar o wrapper na cópia. `bin/sonda_leitura.sh:115-143`, `:235-250`.

## 05/12 11:47 · sessao 9a0cf0073c07 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code registrar o commit e verificar as provas | onde: app/r.md:14  
leis lidas: L-005, L-070, L-123, L-126 e RED-CERTO, com referências em [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/r.md:2). [nao verificado]

O dublê da F8 agora resolve funções e constantes literais sob demanda pela fonte AST. Assim, usa `_PAR_DO_INTERVALO` e `_batidas_na_janela_do_plantio` reais e preserva os dublês explícitos. O padrão é **Architecture Conformance Test**. [Carregador](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/chamados/tests/e4_apoio.py:23) · [Glossário](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/docs/GLOSSARIO.md:15) [nao verificado]

- **Prova local.** `BackfillPortaC3Test` deu `Ran 41 tests` e `OK`. As 87 asserções são idênticas às da base. Os dois módulos adjacentes deram `Ran 59 tests` e `OK`. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/r.md:8) [nao verificado]
- **Mutante.** Omiti em memória somente a injeção de `_PAR_DO_INTERVALO`. Voltaram a `ERROR` `test_RED_hora_em_outubro_barra_janela_de_setembro_antes_da_batida` e `test_RED_previa_da_batida_le_o_dia_civil_do_juiz`, ambos por `NameError` em `materializacao.py:703`. A classe rodou os 41 testes com exatamente esses dois erros. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/r.md:9) [nao verificado]

**Commit e SHA40 pendentes.** O diretório Git da cópia fica na árvore viva, fora de `app/` e `bin/`. O diff está na cópia, com a mensagem solicitada registrada para o Code. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/r.md:14) [nao verificado]

## 05/12 11:46 · sessao 9db59693478b · - · - · origem=Ronald (tmux)

O DIFF de frota e o de DiaPago existem na raiz operacional `/home/ronald/saas-hasner`. Os dois passaram na sombra, com `rc=par:0 compara:0`, comparando `c9e7cf39c` com `4d9fbd6e1`. `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/r.rc:1`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/r.rc:1`.

- Frota 10/11/12 em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:1`, `:142`, `:299`.
- DiaPago 10/11/12 em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/comparacao.txt:1`, `:2`, `:3`.
- O achado original está em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c3/laudo.md:2`. O `APROVA-DIFF` do c7 tem por escopo a árvore de pouso `0bf220e16`, conforme `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c7/laudo.md:3` e `:9`. Publicação do DIFF de impacto para o apply 11 sobre o gravado atual [nao verificado].
- Merge `60b7c7c0a`, rc 0 e deploy às 11:40:41 em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/pouso/r.rc:1`, com smoke 200 em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/PROXIMO.md:2`. O aval veda o apply em competência exportada e o dossiê reproduz a exigência do `!` próprio. `app/docs/PROMPTS.md:3532`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/apply11_dossie/q.md:2`.
- Padrões exatos `Shadow mode / Parallel run` para a sombra e `CQRS com projecoes reconstruiveis` para o apply. `app/docs/GLOSSARIO.md:22`, `app/docs/GLOSSARIO.md:25`, `app/docs/PLANO-PADROES.md:33`.
- Na árvore fornecida, `GUARDA_COMPETENCIA` contém apenas `(9, 2026)`. A leitura live por `bin/sonda_leitura.sh` deve ficar para execução autorizada, pois o wrapper regrava env, reaplica papel/grants e acrescenta uma linha de trilha. `app/ponto/services/fechamento.py:38–52`, `bin/sonda_leitura.sh:115–143`, `:153–181`, `:245–251`.

## 05/12 11:45 · sessao 4b282eb8c52c · - · - · origem=Ronald (tmux)

A sonda deve usar o tenant `juliani` já selecionado pelo envelope e imprimir as quatro empresas, preenchendo com zero os grupos sem registros. A execução fica para a sessão autorizada, pois o envelope reescreve o arquivo da credencial, usa um temporário e acrescenta uma linha à trilha. Os números atuais de produção estão [nao verificado]. `bin/sonda_leitura.sh:121-134`, `bin/sonda_leitura.sh:216-219`, `bin/sonda_leitura.sh:235-251`, `bin/codex_pergunta.sh:21-25`.

- `ExportacaoDominio` admite censo por empresa com `invalidada_em IS NULL` e lista de `hash_sha256`. O juiz `competencia_entregue` deve dar, separadamente, a marca `0/1` usada para o rito. Ele consulta a versão mais recente e depois verifica se foi invalidada. É possível fornecer ao juiz registros pré-anotados com os campos estritamente necessários, sem ler `conteudo`, nome de arquivo ou usuário. `app/folha/models.py:75-99`, `app/folha/models.py:192-226`, `app/folha/export.py:661-699`.
- `FechamentoMensal` agrupa por `colaborador__empresa_id` e pelo `status`, cujas opções são `aberto`, `aprovado` e `exportado`. Para informar se a competência está fechada, o juiz da tranca é `competencia_trancada`. `app/ponto/models.py:401-413`, `app/colaboradores/models.py:321`, `app/ponto/services/fechamento.py:1643-1650`, `app/ponto/services/fechamento.py:1705-1711`.
- A marca numérica `int((11, 2026) in GUARDA_COMPETENCIA)` responde à pergunta sobre a linha da guarda. Nesta árvore a única chave cadastrada é `(9, 2026)`. `app/ponto/services/fechamento.py:38-52`.
- O precedente mediu zero exportações para a 11 na data daquele ato. A menção a 11 exportada sem guarda na E4C-F8 pertence à verificação de uma volta de construção. `app/docs/RELATO.md:19423`, `app/docs/RELATO.md:20265`, `app/docs/RELATO.md:20276`.
- Termos exatos aplicáveis: `projection rebuild / read model replay` para reconstrução e `Shadow mode / Parallel run` para a sombra. `app/docs/PLANO-PADROES.md:28-34`, `app/docs/GLOSSARIO.md:22`.

## 05/12 11:40 · sessao 6244e8668742 · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: vermelho 3 | proximo: ajustar o dublê da F8 e repetir a inteira_pouso na pista3 | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:610  
leis lidas: LEI-AKITA 1, 2, 5 e 8 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`), L-123 (`app/docs/PLANO-PADROES.md:61`), L-128 (`app/docs/PLANO-PADROES.md:97`).

**1. `test_RED_hora_em_outubro_barra_janela_de_setembro_antes_da_batida`**

**Causa — composição E4C-F8 × RESOLVER-F1.** O traceback termina em `RuntimeError: 1 dia(s) recusado(s) por erro` na primeira chamada com `hora=True`. Reproduzi em memória o `NameError: name '_PAR_DO_INTERVALO' is not defined` em `app/chamados/services/materializacao.py:703`. O dublê carrega o corpo da função por AST e deixa a constante fora do namespace. O backfill captura a exceção do dia e lança a recusa agregada. `app/chamados/tests/test_e4_backfill_porta_c3.py:722`, `app/chamados/tests/test_e4_backfill_porta_c3.py:610`, `app/chamados/tests/e4_apoio.py:14`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:562`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:658`.

**Cura na F8.** Carregar em `mat` a constante canônica de `app/chamados/services/materializacao.py:137` e incluir a função real `_batidas_na_janela_do_plantio` na lista de funções carregadas. Ao suprir só a constante, o teste chegou ao controle `guardar=False` e revelou o segundo `NameError`, na consulta de reuso. Preservar as asserções do veto antes da batida e do plantio com a guarda desligada. Padrão **Architecture Conformance Test**. `app/chamados/tests/test_e4_backfill_porta_c3.py:610`, `app/chamados/tests/test_e4_backfill_porta_c3.py:620`, `app/chamados/tests/test_e4_backfill_porta_c3.py:725`, `app/chamados/tests/test_e4_backfill_porta_c3.py:727`, `app/chamados/services/materializacao.py:998`, `app/chamados/services/materializacao.py:1513`, `app/docs/GLOSSARIO.md:15`.

**2. `test_RED_previa_da_batida_le_o_dia_civil_do_juiz`**

**Causa — mesma composição.** O traceback traz `RuntimeError: 1 dia(s) recusado(s) por erro` em `hora=True`, antes de `assert_called_once_with`. Na reprodução, o mesmo `NameError` interrompeu a derivação do instante, antes da chamada ao juiz do dia civil. A injeção da constante canônica no dublê bastou para este teste passar com a asserção original. A linha a curar é `app/chamados/tests/test_e4_backfill_porta_c3.py:610`, da F8, pelo mesmo **Architecture Conformance Test**. `app/chamados/tests/test_e4_backfill_porta_c3.py:732`, `app/chamados/tests/test_e4_backfill_porta_c3.py:733`, `app/chamados/services/materializacao.py:703`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:193`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:199`, `app/docs/GLOSSARIO.md:15`.

**Cruzamento dos dois erros.** O arquivo é `app/chamados/services/materializacao.py`. O RELATO associa os REDs de `hora` à E4C-F8 c6 `7a9ef36014a031a78c75e3be3f58cf6d227fb235` e a leitura do dia civil à c8 `32c1f7226`. No outro lado, registra a RESOLVER-F1 c1 `93cc1068d` com os casos de pausa fixa e batida retratada, ambos exercitados no materializador. A atribuição dos hunks exatos aos commits da árvore `03da34472` fica [nao verificado]. Com as duas dependências supridas apenas em memória, passaram os **41 testes** de `BackfillPortaC3Test`. O resultado da inteira após a cura fica [nao verificado]. `app/docs/RELATO.md:20301`, `app/docs/RELATO.md:20311`, `app/docs/RELATO.md:20350`, `app/docs/RELATO.md:19588`, `app/ponto/tests/test_resolver_f1a.py:355`, `app/ponto/tests/test_resolver_f1a.py:490`, `app/chamados/tests/test_e4_backfill_porta_c3.py:42`.

**3. `test_MORDE_excecao_na_medicao`**

**Causa — ambiente/infra da medição Chromium.** O Python recebeu `AssertionError: 1 != 0` do processo Node. O stderr contém `Error: Chromium encerrou (0)` e erros de conexão ao socket `/run/dbus/system_bus_socket`. A falha ocorreu em `_mede`, antes de `_confere_medidas`, onde o teste esperava a exceção simulada. O RELATO registra o mesmo teste com a mesma assinatura em outra árvore e uma repetição verde no mesmo SHA. O motivo do encerramento do Chromium nesta rodada e o nexo causal com D-Bus ficam [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:767`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/docs/RELATO.md:20453`, `app/docs/RELATO.md:20470`.

| Teste | Causa | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_RED_hora_em_outubro_barra_janela_de_setembro_antes_da_batida` | Composição E4C-F8 × RESOLVER-F1, dependências ausentes no dublê | `app/chamados/tests/test_e4_backfill_porta_c3.py:722`, `app/chamados/services/materializacao.py:703`, `app/chamados/services/materializacao.py:1513` |
| `test_RED_previa_da_batida_le_o_dia_civil_do_juiz` | Composição E4C-F8 × RESOLVER-F1, constante ausente no dublê | `app/chamados/tests/test_e4_backfill_porta_c3.py:732`, `app/chamados/services/materializacao.py:703` |
| `test_MORDE_excecao_na_medicao` | Ambiente/infra, subprocesso de medição Chromium | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/smoke_feriado_chromium.js:41` |

**Contador == 3**

## 05/12 11:37 · sessao de3a0b8ff25c · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

O placar agora usa `config.crons.deslocamento`. O teste confirmou os horários do cartório para as empresas 2, 3 e 4 em **06:27, 06:42 e 06:47**. No HEAD, a soma de um inteiro com a tupla levantava `TypeError`. [Cura](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/core/management/commands/pipeline_placar.py:47) · [RED observado](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:11) [nao verificado]

Os **62 casos locais passaram**, incluindo o B6. Os cinco mutantes caíram pelas asserções esperadas: zerar o deslocamento no placar, recalculá-lo sem chamar o juiz, zerar o retorno da tupla, ignorar o índice no passo inteiro e trocar o padrão de 2 por 0. [Mutantes e resultados](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:13)

O wrapper aceitou os rótulos em `--seco`. A execução integrada pelo Code segue pendente, incluindo `test_fio_mudo_placar` e os dois testes de registro de comandos no Django. O relatório reúne o censo de leitores, os horários antigos na documentação e a linha LEI-AKITA. [Execução e pendências](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:19) · [Censo e LEI-AKITA](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:25) [nao verificado]

## 05/12 11:37 · sessao 0d7a92a265ba · CRON-15-FIM-B-0512-1102 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o alcance do aval sobre os crons fixos sem dependencia da sombra | onde: app/config/crons.py:240
leis lidas: DOSSIE-ANTES-DO-CONSTRUTOR (.claude/skills/fila-e-dossie/SKILL.md:32), lampada 4a e CORRENTE SEM MINUTO (.claude/skills/crons-e-tabuleiro/SKILL.md:11,25), GATE TEMPORAL / L-078 (app/docs/LEIS.md:105), B6 (app/chamados/tests/test_contract_crons.py:200,229,291,364), L-002, L-007, L-020, L-061, L-117, L-123 (app/docs/LEIS.md:60,65,71,95,138,144), PARADA 5 (.claude/skills/paradas-e-avais/SKILL.md:35), LEI-SO-QUANDO-NOVA (CLAUDE.md:183)

## 1. Mapa da cópia

- **Sombra às 00:13.** A entrada `RAW` deriva o início com piso `00:13`, vizinho `calcular_metricas` às `03:20` e `cedo=True`. O derivador arredonda a duração para cima, reserva 120 s antes do vizinho e só devolve o piso se couber. Com os 5.188 s do JSON, o fim orçado é `01:39:28` e a conta arredondada com tolerância fecha às `01:42`. A nota da trilha A que calcula `04:05 + 87 + 2` diverge da entrada executável. (`app/config/crons.py:187–188,239–240,265–301,373–375,423–432`; `app/config/crons_duracao.json:81`)
- **Execução.** O envelope `cron_run.sh sombra.sh -` roda `sombra.sh --refazer --dump-agora && sombra.sh --bloco`. O primeiro processo tira dumps frescos de `juliani` e `public`, restaura no banco lateral, mascara e mede divergência. O segundo lê `manage.py crons sombra` e ensaia os comandos em sequência. Cada invocação pega a trava existente da sombra, com padrão de 1.800 s para adquirir a trava. (`app/config/crons.py:373–375,1562–1569,1960–1967`; `bin/sombra.sh:327–351,393–431,454–484,504–520,568–583`; `bin/sombra_trava.sh:15–35`)
- **Noturno às 05:03.** `eval/noturno.py` é outro `RAW`, com piso `04:06`, vizinho literal `05:35` e duração de 1.800 s. A conta é `05:35 − 02 − 30`. O eval tem execução própria e a declaração registra que ele prescinde do dump, da sombra e do banco do dia. (`app/config/crons.py:265–301,610–628`; `app/config/crons_duracao.json:56`)

## 2. Corrente existente

| Ponto | Comportamento observado na fonte |
|---|---|
| Declaração e disparo | `ENC` mora em `ENCADEADOS`, sem minuto próprio. `gatilho` seleciona o carimbo esperado e ordena a travessia. `depende=` declara as dependências do DAG e pode listar outros comandos. O shell espera os arquivos do `gatilho`. `linhas()` anexa `; encadeado.sh --corrente <raiz>` à linha de cada empresa da raiz `C`. `manage.py crons corrente` entrega a lista ordenada e o log de cada elo. (`app/config/crons.py:41–59,1907–1950,1960–1989`; `app/core/management/commands/crons.py:37–43`; `bin/encadeado.sh:84–90`) |
| Espera e deduplicação | Cada elo captura o dia civil do host, disputa um `flock` por comando, verifica seu próprio `cmd.-.<dia>` e aguarda todos os carimbos requeridos, consultando a cada 10 s. O primeiro elo do cartório espera `2,3,4`; elos globais esperam `-`. Teto padrão de 900 s desde o começo da espera. `lavrar_he_pendente` declara 1.800 s. (`app/config/crons.py:17,41,1592–1597,1641–1643,1942–1949`; `bin/encadeado.sh:71–97`) |
| Falha e alarme | Com elo invocado e carimbo ausente, ele deixa o comando sem rodar, grava `ALARME` em `logs/encadeado/<cmd>.log` e sai 2. O runner da corrente registra o retorno e segue percorrendo. Raiz que nunca dispara deixa a corrente sem invocação e, portanto, sem alarme próprio de espera. Erro de execução de comando envelopado, com RC diferente de 0 e 2, aciona `cron_quebrado` para a pauta de TI. Leitor operacional do log de timeout do ENC [nao verificado]. (`bin/encadeado.sh:40–68,84–104`; `app/config/crons.py:1976–1989`; `bin/cron_run.sh:27–38`; `app/core/management/commands/cron_quebrado.py:21–38`) |
| Raiz sombra | Hoje `corrente('sombra.sh')` é vazia. Adicionar apenas `ENC(..., gatilho='sombra.sh')` deixaria dois furos: o ramo `RAW` sai antes do despacho e `_por_empresa_da_raiz()` procura só `cmd`. No ensaio, `bloco_da_manha()` exclui o `RAW` e só encaixa elos cujo gatilho já está no bloco. Migrar apenas as declarações tiraria `pre_fechamento` e `health_crawl` da cobertura atual do ensaio. (`app/config/crons.py:1592–1881,1899–1904,1942–1949,1960–1989,1993–2037`) |

## 3. Censo de horários e dependências

| Escritor ou leitor | O que usa |
|---|---|
| `app/config/crons.py` e crontab | A fonte declara `pre_fechamento --apply` às `05:35` e `health_crawl` às `05:37`. O eval repete `05:35` como vizinho literal. `crons.sh check` compara o render com o host. `install` é o escritor do crontab. (`app/config/crons.py:427–432,625–628,1960–1989`; `bin/crons.sh:18–30`) |
| Selos e `orcamento_cron` | O selo do pré-fechamento procura a entrada diretamente em `CRONS` e exige `--apply`. Os selos de estágio, DAG, sobreposição, derivação e cobertura leem a agenda ou o bloco ensaiado. `orcamento_cron.disparos_diarios()` lê `linhas()` para obter início e fim orçados, inclusive dos RAWs e de cada disparo por empresa. (`app/folha/tests/test_pre_fechamento.py:60–64`; `app/chamados/tests/test_contract_crons.py:63–105,209–216,229–311,385–422`; `app/chamados/tests/test_cron_longo_sai_da_medida.py:65–106`; `app/config/orcamento_cron.py:6–37`) |
| Medidor e `pipeline_placar` | `cron_run.sh` escreve início, fim, duração e RC no JSONL. `crons_duracao.py` lê a agenda instalada para filtrar amostras e escreve o JSON de duração, com p95 de 7 dias × 1,5 e piso de 30 s. O placar calcula frequência e último minuto de `CRONS`, agrupa corrida pelo **dia do início**, usa 30 min para acusar ausência e classifica corridas de elos como `ORFAO` quando seus nomes saem de `CRONS`. (`bin/cron_run.sh:5–13`; `bin/crons_duracao.py:28–63,81–119`; `app/config/crons.py:2396–2424`; `app/core/management/commands/pipeline_placar.py:9–15,39–51,61–81,110–137`) |
| Documentação e diagrama | `CRONS.md` mostra `04:53` e `05:30` e omite o pré-fechamento nessa lista. `INFRA.md` ainda cita pré às `05:25`. O diagrama conserva `05:25`/`05:30`. O gerador lê a declaração, imprime `apos <gatilho>` para ENC e hoje só desenha arestas cujas duas pontas estão entre os nós que reconhece. (`app/docs/CRONS.md:7–11,25–29`; `app/docs/INFRA.md:46–53`; `app/docs/ARQUITETURA.mmd:22–23`; `app/core/management/commands/gerar_diagrama.py:161–205`; `app/core/tests/test_selo_diagrama_do_codigo.py:32–47`) |
| `deploy.sh` e `placar_code.sh` | `deploy.sh --conferir` pula o portão e confere migrations. A publicação normal e o reload de cópia exigem `sombra.sh --conferir`. O reload agendado das `03:30` fica fora desse portão pelo fluxo atual. `placar_code.sh` conta linhas do diff de `crons.sh check` e, separadamente, mede `sombra_nao_verde_hoje` pela mesma conferência do ensaio. (`bin/deploy.sh:63–65,124–126,151–168,185–200,238–240`; `app/config/crons.py:349–350`; `bin/placar_code.sh:33–39,151–161,558`) |

**Quem depende de fato.** A leitura das 89 entradas de `CRONS` e 16 de `ENCADEADOS` encontrou zero arestas de horário ou de dado declaradas via `gatilho`/`depende` saindo de `sombra.sh`, `pre_fechamento` ou `health_crawl`. Os dois alvos da trilha B ganham ordem pelo aval. Hoje, `pre_fechamento` consulta bloqueios do dia e grava pautas do DP por empresa ativa. `health_crawl` percorre HTTP de `saas_core` e cria sessões no DB. Nenhum dos dois lê o carimbo. `calcular_metricas` é vizinho de orçamento, com `depende=()`. O rodapé das `05:45` e a abertura da grade às `05:47` têm ordem de estágio própria. (`app/config/crons.py:338–339,423–452,1588–1896`; `app/folha/management/commands/pre_fechamento.py:41–61,85–112`; `app/core/management/commands/health_crawl.py:21–47,78–89`)

**Consumidores efetivos do OK.** Publicação normal e reload de cópia, portão da raia de dinheiro, DIFFs de folha e janelas de HE, e a medição `sombra_nao_verde_hoje` do Code. Os DIFFs também conferem cobertura. A corrente matinal de produção que já existe parte de `processar_cartorio` e usa a lavra dele como insumo. (`bin/deploy.sh:151–168`; `bin/trava.sh:40–53`; `bin/simular_folha.sh:61–73`; `bin/diff_janela_he_total.sh:15–22`; `bin/placar_code.sh:151–161`; `app/config/crons.py:1588–1603,1713–1721,1850–1879`)

## 4. Contrato de entrada

- **Prova de OK.** A autoridade existente é `.sombra_stamp` na raiz, com `SOMBRA_DIA=YYYYMMDD` do dia civil e `SOMBRA_STATUS=OK`. A conferência também exige resposta positiva de `juliani.django_migrations` no banco lateral. A unidade é **um estado de ensaio do tenant `juliani` por dia**, compartilhado, sem chave por empresa nem por tentativa. Nos envelopes, `-` representa a corrida global. O host usa `date` local. O fuso efetivo do host está [nao verificado]. (`bin/sombra.sh:67–97,327–337,423–431,526–565`; `app/config/crons.py:16–19,1566–1569`; `bin/deploy.sh:151–166`)
- **O outro carimbo.** `logs/fim/sombra.sh.-.<YYYYMMDD>` contém o timestamp do encerramento do envelope e nasce com RC 0 ou 2, pela data da conclusão. `--bloco` pode gravar `FALHOU` e retornar 0 pelo `echo` final. Uma falha de escrita do stamp também pode chegar a esse `echo`. Logo, a existência do arquivo de fim libera um ENC genérico, inclusive nesses casos. Com falta de carimbo, um ENC invocado espera até o teto e alarma. (`bin/sombra.sh:526–540`; `bin/cron_run.sh:11–25`; `bin/encadeado.sh:81–104`)
- **Leis herdadas.** A lâmpada 4a e L-002/L-061 mandam o consumidor ler o fato lavrado. O GATE TEMPORAL e a CORRENTE SEM MINUTO dão o mecanismo de espera por arquivo. B6.1 mantém o elo declarado, B6.2 verifica ordem e orçamento dos fixos, e B6.3 vigia a execução declarada. A folga de medição de 1,5, os 120 s da derivação e o teto de espera do ENC são grandezas distintas. (`.claude/skills/crons-e-tabuleiro/SKILL.md:11–27`; `app/docs/LEIS.md:60,95,105`; `app/chamados/tests/test_contract_crons.py:200–216,229–311,364–382`; `bin/crons_duracao.py:28–33`; `app/config/crons.py:41,187–188`)
- **Ausência observável.** O placar do Code detecta falta de verde quando consultado. O `pipeline_placar` deveria acusar um fixo ausente, mas a função `esperados(2026-12-05)` da cópia reproduziu `TypeError` em `int + tuple` ao ler `passo` por empresa, antes de julgar as corridas. A autoridade existente para esse cálculo é `deslocamento()`. (`bin/placar_code.sh:151–157`; `app/core/management/commands/pipeline_placar.py:39–50,110–132`; `app/config/crons.py:514,655,1572–1578`)

## 5. Matriz RED

Casos descritos para o construtor. Execução dos REDs [nao verificado]. O precedente de espera, carimbo e teto do ENC está em `bin/tests/test_furo_encadeado_ao_cartorio.sh:45–76`.

| Caso | Asserção que deve morder |
|---|---|
| **1. OK cedo** | Com verde válido em D e término antes de `05:35`, os dois alvos ficam elegíveis pelo término. Cada um roda uma vez, inclusive sob despacho repetido no mesmo dia. O RED pega a espera residual por `05:35`/`05:37` e a duplicação. (`app/config/crons.py:427–432`; `bin/sombra.sh:542–565`; `bin/encadeado.sh:73–89`) |
| **2. OK tarde** | Com os antigos minutos já passados, zero elos antes do OK de D e uma corrida por elo depois do OK. Rodar antes do fato ou perder o disparo porque passou do minuto são os vermelhos. A travessia do vizinho fixo `03:20` é a pergunta 1. (`app/config/crons.py:239–240,287–301,427–432`; `bin/encadeado.sh:84–104`) |
| **3. Falhou** | `SOMBRA_STATUS=FALHOU` com RC 0 e arquivo genérico presente deve deixar zero elos. Provar também falha real sem carimbo e repetição em D com OK antigo: esse arquivo pode sobreviver a um `--refazer` que falhe cedo e, sozinho, não prova o desfecho da nova tentativa. (`bin/sombra.sh:327–349,427–431,526–565`; `bin/cron_run.sh:19–25`; `bin/encadeado.sh:84–94`) |
| **4. Não rodou** | Sem corrida e com carimbo ausente ou só de D−1, zero elos. Se a corrente for invocada, provar timeout e alarme existentes. Se a raiz jamais disparar, provar a ausência pelo vigia do verde, pois o ENC sequer recebeu chamada. (`bin/encadeado.sh:71–97`; `app/config/crons.py:1976–1989`; `bin/sombra.sh:542–565`; `bin/placar_code.sh:151–157`) |
| **5. Dois dias** | OK próprio em D e D+1 permite uma corrida por elo em cada dia. Se um bloco iniciado em D terminar em D+1, o envelope pode gravar fim em D+1 enquanto o stamp ainda diz D. Se a virada ocorrer entre `--refazer` e `--bloco`, o bloco recusa o dia divergente. Em ambos, só o OK válido de D+1 autoriza os elos de D+1. (`bin/sombra.sh:81–83,427–431,454–456,526–565`; `bin/cron_run.sh:22–25`; `app/config/crons.py:373–375`; `bin/encadeado.sh:73–89`) |

## 6. Arquivos tocados × obra em voo

- **Interseção informada com `CRON-NAO-CABE-SOMBRA-87-MIN`** em `app/config/crons.py` e `app/core/management/commands/pipeline_placar.py`. A cópia confirma o `c3` na agenda e o defeito do placar com `passo` em tupla. O diff vivo da outra raia está [nao verificado]. A regra de raias usa arquivo em comum como critério de coordenação. (`app/config/crons.py:424,633,702,731,749,793`; `app/core/management/commands/pipeline_placar.py:39–50`; `.claude/skills/raias-e-pouso/SKILL.md:36–38`)
- **Superfície a acertar no desenho** inclui despacho de raiz RAW, leitura do OK, manutenção dos dois comandos no ensaio, expectativa e observabilidade no placar, selos e consultas geradas. O selo de cobertura atual percorre os fixos de `CRONS` e, sozinho, deixaria passar o sumiço dos dois novos elos do ensaio. (`app/config/crons.py:1899–1904,1960–2037`; `bin/sombra.sh:542–565`; `app/core/management/commands/pipeline_placar.py:39–51,110–137`; `app/chamados/tests/test_contract_crons.py:385–422`; `app/docs/CRONS.md:7–11`)

## 7. Perguntas de lei

**1. O aval de eliminar o corredor autoriza serializar também os crons fixos independentes com a sombra?** Tirar os minutos dos dois alvos deixa a sombra com `00:13 → 03:20`. Com a tolerância vigente, o derivador recusa acima de 185 min arredondados. B6 também veda sobreposição de disparos fixos. É preciso definir quais fixos independentes podem ficar sujeitos à espera ou à ausência do OK. Escolher um minuto para `calcular_metricas` segue sendo decisão técnica e deixaria outra borda finita. (`app/config/crons.py:187–188,239–240,287–301,423–432`; `app/chamados/tests/test_contract_crons.py:291–311`; `.claude/skills/paradas-e-avais/SKILL.md:35–41`)

- **Lampada 4a, L-002, L-007 e L-061** — não responde porque indicam quem lavra e como se lê o fato, sem definir quais rotinas independentes devem esperá-lo. (`.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`; `app/docs/LEIS.md:60,65,95`)
- **Célula soberana / L-020** — não responde porque governa dia e marcos de trabalho, sem reger a agenda do ensaio. (`app/docs/LEIS.md:71`)
- **GATE TEMPORAL / L-078 e CORRENTE SEM MINUTO** — não responde porque governam a espera de quem já é dependente. O `gatilho` precisa estar declarado. (`app/docs/LEIS.md:105`; `.claude/skills/crons-e-tabuleiro/SKILL.md:18–27`; `app/config/crons.py:1930–1949`)
- **B6** — não responde porque reprova a sobreposição e dispensa o minuto do elo declarado, sem autorizar a conversão dos fixos independentes em elos. (`app/chamados/tests/test_contract_crons.py:255–275,291–311`)
- **Cortes anteriores e PARADA 5** — não responde porque tratam custo na origem, cobertura, minuto e encaixe. A virada anterior preservou um corredor. O aval desta trilha manda disparar pelo OK e identifica expressamente o pré-fechamento. O alcance sobre os fixos independentes segue sem lista autorizada [nao verificado]. (`app/docs/CORTES.md:493`; `app/docs/PROMPTS.md:1313,1614,3467`; `app/docs/RELATO.md:611–613`; `.claude/skills/paradas-e-avais/SKILL.md:35–41`; `CLAUDE.md:177–187`)

## 8. Padrão

`padrao=Event-driven architecture` — termo exato do glossário para disparar pelo término. `lampada` é o alias exato para ler o sinal persistido que autoriza o elo. (`app/docs/GLOSSARIO.md:13,16`; `app/docs/PLANO-PADROES.md:53–62`)

Verificação de leitura sobre a cópia: render, corrente, orçamento, composição do bloco e reprodução isolada de `esperados()`. Crontab instalado, carimbos reais e estado da raia em voo [nao verificado]. (`app/config/crons.py:1907–2041`; `app/config/orcamento_cron.py:26–37`; `app/core/management/commands/pipeline_placar.py:39–51`)

## 05/12 11:36 · sessao 7c175a047a70 · - · - · origem=Ronald (tmux)

### Censo da cópia

- `app/config/crons.py:373-375,423-432,625-628` declara a sombra às **00:13**, `calcular_metricas` às **03:20**, o eval `noturno.py` às **05:03**, `pre_fechamento --apply` às **05:35** e `health_crawl` às **05:37**. O recálculo somente leitura de `disparos_diarios()` encontrou fim orçado da sombra às 01:39:28, sem sobreposições entre os fixos e sem arestas `depende` ou `gatilho` ligadas a sombra, pré-fechamento ou crawler. A nota das 05:34 em `app/config/crons.py:427-432` descreve o corredor antigo das 04:05. O vizinho efetivo da sombra continua sendo `calcular_metricas`, por encaixe. [app/config/crons.py:224-240] [app/config/crons.py:265-301] [app/config/crons.py:1885-1950] [app/config/orcamento_cron.py:26-37] [app/config/crons_duracao.json:36,56,60,81]
- `noturno.py` tem um leitor do horário do pré-fechamento por literal duplicado, `vizinho='05:35'`. O eval roda o próprio harness e juiz, com independência da sombra e do dump. `pre_fechamento` escreve Pauta do DP por empresa ativa, com o dia local. `health_crawl` sonda HTTP e cria sessão no banco do processo. Os dois entram no encadeamento por autorização do aval, sem dependência de dados observada no código atual. [app/config/crons.py:611-628] [app/folha/management/commands/pre_fechamento.py:36-61,85-112] [app/core/management/commands/health_crawl.py:21-47,78-88]
- Quem consome o verde efetivamente hoje é o deploy que publica código, a trava da raia dinheiro, os DIFFs de folha e o placar Code. O comando `bin/deploy.sh --conferir` pula os portões e sai após a leitura de migrações. O portão do deploy que publica chama `bin/sombra.sh --conferir`. O `--reload-agendado` das 03:30 dispõe de isenção já existente para o ensaio. [bin/deploy.sh:63-65,121-169,238-246] [app/config/crons.py:349-350] [bin/trava.sh:40-53,57-73] [bin/simular_folha.sh:61-73] [bin/diff_janela_he_total.sh:15-22] [bin/placar_code.sh:152-161,558]
- Os demais marcos da manhã têm dependências próprias. `calcular_metricas` é o primeiro vizinho de capacidade, `tickets_rodape` é RAW às 05:45, `lavrar_foto_folgas` abre a grade após a madrugada, `gerar_celulas` lê a foto e `termometro_regua` e `tripwire_celulas` dependem do gerador. `pipeline_placar` às 07:47 depende do auditor e observa corridas pelo JSONL. Nenhum desses é elo declarado da sombra. [app/config/crons.py:239-240,338-339,423-426,442-455,793] [app/core/management/commands/pipeline_placar.py:9-15,39-81,110-137]

### Escritores, leitores e conflito

| Sítio | Papel e impacto |
|---|---|
| Horário e crontab | `app/config/crons.py:29-38,429-432,1960-1990,2040-2041` declara e renderiza. `bin/crons.sh:14-30` compara o render ao instalado e escreve o crontab somente em `install`. `bin/placar_code.sh:33-39` consome o diff, e só conta linhas `>` e `<`. |
| B6 e medição | `bin/cron_run.sh:5-13` escreve a corrida. `bin/crons_duracao.py:40-63,74-96,113-119` filtra pelos minutos instalados, mede p95 × 1,5 e regrava o JSON. ENC conta em qualquer minuto pela regra atual. `app/config/orcamento_cron.py:6-37` usa o nome do runner, empresa e duração para obter os disparos fixos. `app/chamados/tests/test_contract_crons.py:87-105,229-311,337-361` sela ordem, DAG e sobreposição. [app/config/crons.py:2396-2424] [app/core/tests/test_contract_crons_duracao_horario.py:34-48] |
| Ensaio | O cálculo somente leitura encontrou 82 entradas no bloco, incluindo pré-fechamento e crawler. Migrá-los diretamente para `ENC(..., 'sombra.sh')` apaga ambos do ensaio atual porque a raiz RAW fica fora do bloco e `_fim` fica vazio. `linhas()` também pula o gancho `--corrente` para RAW, e `corrente()` só encontra raiz via campo `cmd`. [app/config/crons.py:1899-1904,1942-1949,1963-1967,1987-1988,1993-2037] [app/core/management/commands/crons.py:44-48] [bin/sombra.sh:472-512] |
| Selos e mapas | `app/folha/tests/test_pre_fechamento.py:60-64` lê `CRONS` diretamente e perderia o pré-fechamento migrado. O selo de cobertura do ensaio só cobra os fixos declarados hoje. `gerar_diagrama.py` imprime `apos <gatilho>` para ENC, mas exclui RAW dos nós, de modo que a aresta da sombra também sumiria. `CRONS.md` e o diagrama salvo têm horários antigos. [app/chamados/tests/test_contract_crons.py:385-422] [app/core/management/commands/gerar_diagrama.py:163-205] [app/docs/CRONS.md:7-16,25-28,65] [app/docs/ARQUITETURA.mmd:19-23,73] |
| `pipeline_placar` | Só lê `CRONS` e julga o dia pelo início da corrida. Elo migrado cairia como `ORFAO`, e copiar para ele `ultimo + 30` inventaria minuto. A cópia já contém um defeito independente, reproduzido ao avaliar em memória as funções puras do arquivo: `esperados(2026-12-05)` lança `TypeError` em `int + tuple`, porque usa `i * passo` e os passos de geofence e cartório são tuplas. A autoridade para isso já existe em `deslocamento`. [app/core/management/commands/pipeline_placar.py:9-15,39-51,61-81,110-137] [app/config/crons.py:514,655,1572-1578] |

A sobreposição com a obra em voo é `app/config/crons.py` e `app/core/management/commands/pipeline_placar.py` conforme o pedido. A cópia mostra os ajustes c3/c6 no primeiro e a falha de leitura de `passo` no segundo. O diff vivo da outra raia e a situação instalada em produção ficam [nao verificado]. [app/config/crons.py:424-426,512-514,633-641,702-704,731,749] [app/core/management/commands/pipeline_placar.py:39-51] [app/docs/RELATO.md:19074-19080,19138]

## 05/12 11:36 · sessao da6ea91d9fb6 · - · - · origem=Ronald (tmux)

A cópia executa a sombra às 00:13, com dump próprio seguido de `--bloco`, e ainda exige que a duração caiba antes de `calcular_metricas` às 03:20. A medida versionada de 5.188 s produz fim orçado às 01:39:28. O comentário da trilha A sobre 04:05–05:34 diverge da declaração executável. O `noturno.py` deriva 05:03 de um vizinho literal às 05:35 e roda independentemente da sombra. `pre_fechamento` e `health_crawl` rodam por relógio às 05:35 e 05:37, com `depende=()`. `app/config/crons.py:239-240,265-301,373-375,423-432,625-628` · `app/config/crons_duracao.json:36,56,60,81`

O carimbo de aceite é `.sombra_stamp`, com `SOMBRA_DIA` civil do host e `SOMBRA_STATUS=OK`. O ensaio é global do schema `juliani`, sem chave por empresa. `sombra.sh --conferir` também exige que o banco lateral responda com migrations. Esse é o leitor chamado pelo deploy normal e pelo reload de cópia. O `deploy.sh --conferir` pula o portão, assim como o reload agendado segue a isenção já declarada. `bin/sombra.sh:67-97,327-337,423-431,526-565` · `bin/deploy.sh:120-126,151-168,238-240`

`logs/fim/sombra.sh.-.<dia>` prova saída 0 ou 2 do envelope no dia civil da saída. O `--bloco` pode gravar `FALHOU` e ainda retornar 0 porque termina em `echo`. O selo de fim por existência, usado sozinho, deixaria passar a sombra vermelha. Se a corrida atravessar a meia-noite, o `HOJE` do bloco pode pertencer a D e o envelope carimbar D+1. Se a virada separar `--refazer` de `--bloco`, este recusa o stamp de D. `app/config/crons.py:1562-1569,1964-1967` · `bin/cron_run.sh:11-25` · `bin/sombra.sh:82-83,454-456,526-539`

A migração direta para `ENC(gatilho='sombra.sh')` tem três falhas verificáveis. O ramo `RAW` pula a anexação da corrente, a descoberta de empresa da raiz procura somente `cmd`, e a projeção do ensaio encaixa apenas elos cujo gatilho já está dentro do bloco, dos quais `RAW` é excluído. `app/config/crons.py:1899-1904,1942-1949,1964-1967,1987-1988,1993-2037`

Na rotina ENC, um elo acionado sem o carimbo esperado aguarda no máximo 900 s por padrão, consulta a cada 10 s, registra `ALARME` e sai 2 sem rodar o comando. Sem disparo da raiz, a corrente sequer é chamada. `placar_code.sh` tem leitura independente da sombra do dia e conta vermelho ou ausente. `bin/encadeado.sh:71-104` · `app/config/crons.py:1987-1988` · `bin/placar_code.sh:151-161,558`

O limite de 185 minutos, ou 11.100 s medidos, permanece mesmo com os dois elos fora do relógio. A primeira duração acima do limite, 11.101 s, arredonda a 186 min e recusa a renderização. A decisão que pode precisar de corte é qual obrigação governa a sobreposição com fixos independentes, como `calcular_metricas`, quando a sombra ultrapassar 03:20. A lâmpada e a corrente respondem como disparar um consumidor que depende do fato. O GATE TEMPORAL responde como observar o fato. O B6 continua cobrando sobreposição de fixos e o aval da virada manteve um corredor explícito. `app/config/crons.py:188,239-240,287-301,423` · `app/chamados/tests/test_contract_crons.py:291-310` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11-26` · `app/docs/PROMPTS.md:3467` · `app/docs/RELATO.md:611-613`

## 05/12 11:35 · sessao 541a99b6e643 · - · - · origem=Ronald (tmux)

- **Leis herdadas.** 4a manda o evento carimbar e o consumidor ler a lâmpada. GATE TEMPORAL exige arquivo de sinal. CORRENTE SEM MINUTO exige o carimbo de fim e conserva a idempotência. `.claude/skills/crons-e-tabuleiro/SKILL.md:11–31`, `app/docs/LEIS.md:94–95,105`.
- **B6.** Cadastro de comandos em `app/chamados/tests/test_contract_crons.py:200–216`, DAG e duração dos fixos em `:229–289`, sobreposição dos fixos, inclusive RAW e empresas, em `:291–311`, dependência quebrada em `:364–382`. Duração medida e folga em `app/config/crons.py:117–129,151–165`. `padrao=Event-driven architecture` é a grafia exata do mecanismo e `lampada` é o alias do sinal persistido. `app/docs/GLOSSARIO.md:13–16`, `app/docs/PLANO-PADROES.md:53–62`.
- **Candidatas lidas.** L-020 “nao responde porque” trata dia e marcos congelados. L-007 “nao responde porque” exige escritor canônico sem indicar qual estado prova sucesso. L-073 “nao responde porque” exige instante ou fato encerrado no turno, sem identificar o artefato da sombra. L-060/L-101 “nao responde porque” tratam papéis de cron vigia, juiz e prazo. L-078 “nao responde porque” exige espera por arquivo sem definir o status de sucesso. CORTES “nao responde porque” trata custo na origem. A corrente genérica “nao responde porque” aceita saída 2 como execução concluída. `app/docs/LEIS.md:65,71,94,100,105,127`, `app/docs/CORTES.md:493`, `bin/cron_run.sh:15–25`.
- **Perguntas de lei.** 0 para o gatilho estrito pelo OK do dia, já determinado pelo pedido, pela lâmpada 4a e pela autoridade existente do ensaio. O encaixe é PARADA 5. Se o escopo exigir retirar também a exclusão dos demais fixos, a cópia não oferece texto para autorizar sobreposição com `calcular_metricas`, nem para transformar esse produtor independente em consumidor de sucesso da sombra. `CLAUDE.md:177–187`, `.claude/skills/paradas-e-avais/SKILL.md:35–41`, `bin/sombra.sh:542–565`, `bin/deploy.sh:151–166`, `app/config/crons.py:239–240,423–432`, `app/chamados/tests/test_contract_crons.py:291–311`.
- **Principal achado de encaixe.** `linhas()` retorna cedo para RAW e só anexa a corrente em `C`. `_por_empresa_da_raiz` aceita apenas `cmd`; `bloco_da_manha` descarta elos de gatilho ausente do ensaio. Os dois comandos são ensaiados hoje como `C` da madrugada, e a troca ingênua perde cobertura. `pipeline_placar` só espera `CRONS`, então execução de ENC aparece órfã e ausência de ENC fica invisível ali. `app/config/crons.py:427–432,1899–1904,1960–1989,1993–2037`, `app/core/management/commands/pipeline_placar.py:9–15,39–51,110–137`.
- **Corredor real.** A sombra é derivada às 00:13 com vizinho `calcular_metricas` às 03:20. O `05:35` serve de vizinho de `noturno.py`. Mudar só os dois horários de 05:35/05:37 deixa de pé a janela da sombra. O aval da virada já manda executar cedo com dump fresco e fazer o primeiro pouso esperar o verde. `app/config/crons.py:224–240,373–375,427–432,622–628`, `app/docs/PROMPTS.md:3467`, `app/docs/RELATO.md:611–613`.
- **Dia civil.** `.sombra_stamp` traz `SOMBRA_DIA` da invocação. `logs/fim` usa a data civil da saída. O JSON do placar conta pela data do início. Uma execução que atravessa meia-noite pode parecer concluída no marcador genérico de D+1 enquanto o OK continua pertencendo a D. Um incremental preserva o OK da base completa, e um `--refazer` posterior pode rebaixá-lo. `bin/sombra.sh:81–98,194–215,424–431,454–456,542–565`, `bin/cron_run.sh:7–25`, `app/core/management/commands/pipeline_placar.py:69–73`, `app/docs/BACKLOG.md:2353`.

## 05/12 11:23 · sessao b47818c3aaae · UI-RESCISAO · construtor · origem=Code

Corrigi o dublê da c1t. A cadeia `fechamentos.filter(...).order_by(...).values(...).first()` agora retorna `None`, e o teste da borda verifica que `dados['saldo_banco']` é `None`, o campo que o template lê para exibir “sem fechamento”. O censo encontrou um único dublê a corrigir. [Teste](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/tests/test_rescisao_periodo.py:42) · [Template](/home/ronald/wt-codex-ui-rescisao-001531/app/templates/folha/_rescisao_posicao.html:38) · [Censo](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:5) [nao verificado]

- `folha.tests.test_rescisao_periodo` passou **3 de 3**. Em memória, retirar `fechamentos=fechamentos` reproduziu o `AttributeError` da base. Trocar o saldo retornado por `0` fez a nova asserção falhar com `0 is not None`. [Resultados e mutantes](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:6) [nao verificado]
- `folha.tests.test_rescisao` parou na importação de `django.conf`. O resultado dos testes desse módulo fica [nao verificado]. [Importação](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/tests/test_rescisao.py:6) [nao verificado]
- O commit ficou pendente porque o brief também veda `git commit` e alterações em `.git`. A mensagem pedida está no relatório. [r.md](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:13) [nao verificado]

## 05/12 11:06 · sessao 88da1db5a879 · CATRACA-SEM-LINHA · construtor · origem=Code

**Verde para a recomposição da catraca.** O censo real mediu 789 arquivos, 9 itens de pareamento e 74 de derivação de dia. A única baixa foi o B1 de `folha/porta_export.py::medir`. O censo coincidiu com o da RAMO2-B nos pares e nas linhas medidas, com zero ocorrências novas ausentes dos dois pais. O relatório lista cada deslocamento e sua origem. [Registros atualizados](/home/ronald/wt-codex-catraca-sem-linha-105812/app/core/tests/test_medida_turno_do_par.py:115) · [Relatório](/home/ronald/wt-codex-catraca-sem-linha-105812/app/r.md:6)

- **Módulo:** 6 falhas antes do ajuste e 43 testes `OK` depois. Em memória, voltar a comparar listas de linhas rejeitou o deslocamento. Apagar a igualdade deixou passar a terceira chamada e derrubou o teste. Reusei os testes existentes. [RED e mutantes](/home/ronald/wt-codex-catraca-sem-linha-105812/app/r.md:41) [nao verificado]
- **C12:** `9/9 mortos`, rc 0. A execução direta parou ao importar `django.db`. A repetição usou uma fixture em memória que falharia se chamada. [Saída do C12](/home/ronald/wt-codex-catraca-sem-linha-105812/app/r.md:43)
- **Feriado:** 49 testes estruturais e 61 de controle `OK`. O mutante que aumenta de 1 para 2 o registro de `dias_ferias_com_batida` derrubou o selo. Na rodada ampliada, 69 de 93 casos retornaram rc 0. Os outros 24 repetiram o mesmo código com a leitura do arquivo alterado bloqueada, incluindo três que requerem `ruff`. Os 17 casos da via com banco ficaram fora da rodada. [Saída do feriado](/home/ronald/wt-codex-catraca-sem-linha-105812/app/r.md:44) [nao verificado]

Inteira da árvore do pouso, certificação pelo Code e pelo opus e produção: [nao verificado]. [nao verificado]

## 05/12 10:57 · sessao 6255978f8f3e · UI-RESCISAO · construtor · origem=Code

**c1r.** O `patch.dict(sys.modules)` ficava preso ao cleanup do teste e provocava o erro de serialização. Com a asserção comum, a unidade falhou em c1p com `7.25 is not None : rubrica=total_trabalhadas` e passou em c1q. Os subtestes agora aparecem como `[drawer]` e `[PDF]`. O drawer exige `—` em trabalhadas e extras. O PDF exige `—` em trabalhadas e a ausência dos indicadores de extras. [Teste unitário](/home/ronald/wt-codex-ui-rescisao-001531/app/relatorios/tests/test_lavratura_parcial.py:96) · [Testes de apresentação](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/tests/test_rescisao.py:236) [nao verificado]

**c1s.** O drawer lê o saldo gravado do fechamento aprovado ou exportado mais recente do colaborador. Exibe `Saldo em DD/MM/AAAA` com o fim da competência pelo corte da empresa, preserva o zero gravado e mostra `sem fechamento` quando falta um fechamento elegível. As horas da janela continuam vindo do espelho. [Leitura](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/services/rescisao.py:87) · [Template](/home/ronald/wt-codex-ui-rescisao-001531/app/templates/folha/_rescisao_posicao.html:38)

**RED-CERTO.** Seis testes unitários passaram. MQ remove o `resumo.update` e morreu na unidade. MP troca o travessão do PDF por `0h`, e MV troca o saldo gravado pelo saldo do resumo. Ambos foram detectados nas sondas locais. MT troca cada travessão do drawer por `0,00 h`, ML omite o rótulo com a data, MA troca `sem fechamento` por zero e MZ trata zero gravado como ausência. A suíte Django em paralelo e os mutantes de template ficaram **[nao verificado]** para certificação pelo Code e pelo opus. [Tabela RED-CERTO](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:10) [nao verificado]

Entregues [msg_c1r.txt](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1r.txt), [msg_c1s.txt](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1s.txt) e [r.md](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md).

## 05/12 10:56 · sessao a79d39ca3676 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

A c5 grava e lê o orçamento por `nome:empresa`. A reconstrução em segundos inteiros dos carimbos do anexo gerou **880 s, 254 s e 50 s** para as empresas 2, 3 e 4. [crons_duracao.json](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/config/crons_duracao.json:63) · [Conta e censo](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:8)

Na grade da cópia, o **B6 acusou 10 colisões** para o opus reencaixar. O B6.2 passou, e o selo 0627 passou com **590 s** entre os fins modelados para o teto de **900 s**. Os métodos rodaram com `unittest`. Suíte Django completa [nao verificado]. [Colisões](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:31) · [Execução](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:56) [nao verificado]

O teste novo falhou na c4 porque o agrupamento por nome misturava as empresas e passou na c5. O mesmo teste derrubou os dois mutantes em memória: agrupar o placar só por nome e consultar o orçamento só por nome. A evidência segue para certificação pelo Code e pelo opus. [RED-CERTO](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:50) · [msg_c5.txt](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/msg_c5.txt:1) [nao verificado]

## 05/12 10:56 · sessao 8c334e91ceae · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Implementei as duas correções da c17 na cópia.

- O detector consulta a lavra pelo mesmo dia canônico que o gate de fechamento. No RED, a entrada de hoje deixa aberta a cobrança com `CSF_MARCO_PENDENTE` na FK de ontem. [Detector](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/ponto/management/commands/detectar_ausencias.py:407)
- O cartório inclui na passada síncrona a cobrança cujo dia vem só da FK. No RED, com os quatro marcos casados após o teto, a lavra precede a baixa por `transicionar_com_pauta`. [Cartório](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/ponto/services/cartorio.py:150) · [Teste](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/ponto/tests/test_e4b_c5_sem_banco.py:985) [nao verificado]

Os dois REDs falharam em c16 pelo motivo esperado e passaram na cópia. O mutante do detector volta a passar a data do JSON ao lastro. O do cartório volta a excluir o chamado cujo dia existe só na FK. Cada mutante morreu pela mesma asserção do RED correspondente. [Tabela RED-CERTO](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:8)

Verificação local em memória com **99 testes verdes, 44/44 mutantes mortos e 35 testes da catraca verdes**. A catraca mediu 9 pareadores e 80 derivações, com os mesmos endereços registrados. Suite inteira, ORM real e produção **[nao verificado]**. A certificação fica com o Code e o opus verificador. [Verificação local](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:22) [nao verificado]

Entregues [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:1), com o censo de leitores, e [msg_c17.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/msg_c17.txt:1), com a linha `LEI-AKITA`.

## 05/12 10:42 · sessao d2f6fa451461 · E4B-SCA-25-COBRANCA-INDEVIDA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: usar o dia canônico no detector e garantir a lavra para chamado com dia só na FK | onde: app/ponto/management/commands/detectar_ausencias.py:341, app/ponto/services/cartorio.py:151
leis lidas: LEI-AKITA 2, 5, 7, 8, 9 e 11 (`CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:26`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:35`), L-061, L-128 e L-130 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:150`, `app/docs/LEIS.md:151`), E4B-DESENHO-0412-2120 e O168 (`app/docs/CORTES.md:522`, `app/docs/CORTES.md:523`).

### 1. Bloqueio anterior e autoridade do fechamento

**O bloqueio específico da c12e foi curado.** `dia_do_fato` prioriza a FK. Cartório e `supra_juiz` agrupam pelo dia forte e entregam a célula desse dia a `pode_executar_csf`. O cartório exige também uma data declarada para incluir o chamado na passada síncrona. No comando, `classificar_dia` alimenta o placar, e a decisão de retratar vem da lavra consultada pelo juiz. `app/chamados/juizes.py:101`, `app/ponto/services/cartorio.py:148`, `app/ponto/services/cartorio.py:1188`, `app/ponto/management/commands/supra_juiz.py:173`, `app/ponto/management/commands/supra_juiz.py:196`, `app/ponto/management/commands/supra_juiz.py:217`.

**Ainda há uma saída que contorna a decisão do CSF.** O detector seleciona pelo `contexto_json__data_turno` e passa a mesma data a `marcos_acesos_do_dia`. Esse leitor consulta a lavra da data recebida, enquanto o gate final consulta a premissa do dia forte. Um único escritor pode, assim, fechar com base em duas células diferentes. A absolvição genérica de turno também tem seu predicado próprio, mas exclui expressamente a lavra de CSF antes de autorizar a retratação. `app/ponto/management/commands/detectar_ausencias.py:341`, `app/ponto/management/commands/detectar_ausencias.py:406`, `app/ponto/services/lastro.py:193`, `app/chamados/models.py:799`, `app/chamados/models.py:1337`, `app/chamados/reconciliador.py:1161`, `app/chamados/reconciliador.py:1173`.

### 2. LEI-AKITA 7

**Sim, nos sítios produtivos do diff fornecido.** `reconciliar` chama `_gravar_estado`, que atribui `status_local`, `resolvido_em` e `via_encerramento`, registra `estado_chamado` e salva. A catraca de escritor cobre `status_local`. `app/chamados/models.py:679`, `app/chamados/models.py:242`, `app/chamados/models.py:258`, `app/chamados/models.py:306`, `app/chamados/models.py:313`, `app/chamados/tests/test_contract_status_nucleo.py:18`.

| Sítio produtivo | Porta usada |
|---|---|
| CSF do cartório, consumidor, comando, lastro e premissa morta | `retratar` ou `_retratar` → `retratar_com_motivo` → `transicionar_com_pauta(ato=ch.reconciliar)`. A absolvição genérica e a premissa morta fora do CSF usam a mesma porta. `app/ponto/services/cartorio.py:1191`, `app/chamados/reconciliador.py:1648`, `app/ponto/management/commands/supra_juiz.py:223`, `app/ponto/services/lastro.py:428`, `app/chamados/reconciliador.py:1719`, `app/chamados/reconciliador.py:1147`, `app/chamados/reconciliador.py:1725`, `app/chamados/reconciliador.py:555`, `app/chamados/reconciliador.py:609`. |
| Cartório por marco adiado, marco aceso, marco inexistente e os dois fechos de deduplicação do fio | `transicionar_com_pauta(ato=…reconciliar)` nos cinco. `app/ponto/services/cartorio.py:1024`, `app/ponto/services/cartorio.py:1606`, `app/ponto/services/cartorio.py:1626`, `app/ponto/services/cartorio.py:1712`, `app/ponto/services/cartorio.py:1728`. |
| Lastro ordinário, detector, entrada sincronizada, espelho e ato do admin | Mesma porta. A entrada também pode fechar a disputa pelo C7, e o signal pede o fechamento do pai pelo mesmo gate. `app/ponto/services/lastro.py:435`, `app/ponto/management/commands/detectar_ausencias.py:849`, `app/ponto/services/entrada_sincronizada.py:32`, `app/ponto/services/entrada_sincronizada.py:59`, `app/chamados/signals.py:45`, `app/ponto/services/triagem_batida.py:611`, `app/ponto/services/veredito_celula.py:242`. |
| `celula_absolveu` | Cartório e consumidor chamam o E2. O E2 lê C6 e grava via `PerguntaDisputa.carimbar` → `_escrever_carimbo`. `app/ponto/services/cartorio.py:1951`, `app/chamados/reconciliador.py:1586`, `app/chamados/reconciliador.py:801`, `app/chamados/reconciliador.py:705`, `app/chamados/models.py:3616`, `app/chamados/models.py:3670`. |

A relavra da folga grava a ata da célula e emite evento. A aprovação parcial grava estado e período da ausência no mesmo `save`. O `try` acrescentado no lote de conversas usa `finally` para restaurar o contexto. `app/ponto/portas/celula.py:1048`, `app/ponto/services/ausencia.py:989`, `app/ponto/services/ausencia.py:1102`, `app/ponto/supra_juiz.py:684`.

### 3. Dois contraexemplos além do golden

**1. O detector pode fechar uma cobrança cuja lavra canônica ainda está retida.** Caso sintético. Em jornada 07h–12h/13h–19h, um `batida_ausente` cobra E 07h, tem FK em **ontem** e `data_turno` de **hoje**. Na célula de ontem, uma ausência parcial dispensa E 07h e a lavra gravada de CSF ainda tem S 19h `pendente`. Hoje há E 07h registrada, lâmpada acesa e lavra sem CSF. Às 08h, o detector pode entrar no ramo de fecho de hoje, enquanto a lavra de ontem continua retida por `CSF_MARCO_PENDENTE`, mesmo após a virada do dia. `app/ponto/services/cartorio.py:796`, `app/ponto/services/cartorio.py:922`, `app/ponto/management/commands/detectar_ausencias.py:321`, `app/ponto/management/commands/detectar_ausencias.py:461`, `app/ponto/supra_juiz.py:611`.

Uma resposta sem veredito da disputa de origem, redirecionada a outra disputa viva, segura o gate comum enquanto estiver vigente. Depois que o admin devolve a resposta, e sem outra pergunta ancorada no chamado original, o detector lê o lastro de **hoje** e chega ao gate. O gate aceita E 07h dispensada em **ontem** como premissa regularizada, sem reaplicar a guarda de marco pendente do CSF. O fechamento pode gravar `fechado_por_batida` apontando para a batida do outro dia. Execução ORM e ocorrência em produção [nao verificado]. `app/ponto/supra_juiz.py:719`, `app/chamados/services/disputa_emissao.py:1717`, `app/chamados/models.py:368`, `app/chamados/models.py:714`, `app/chamados/models.py:1356`, `app/ponto/management/commands/detectar_ausencias.py:406`, `app/ponto/management/commands/detectar_ausencias.py:852`.

**2. O evento pode baixar e deixar aberta uma cobrança cujo dia só existe na FK.** Caso sintético. Na mesma jornada, em dia de trabalho posterior ao feriado, há batidas E 07h, S 12h, E 13h e S 19h, todos os marcos casados, sem conversa pendente. A cobrança legada `batida_ausente` está viva, com FK nesse dia e sem data declarada nem `marcos_faltantes`. Após o teto, o cartório exclui o chamado da lista usada para lavrar. Com a célula `concorde` e sem reescrita para folga, mesmo um evento entregue para o dia fica fora da busca de CSF. O lastro devolve `None` sem marcos nomeados, a absolvição genérica varre módulos de turno e a premissa morta conserva `batida_ausente` quando o fato não foi coletado. O comando `supra_juiz` encontra o chamado pela FK, mas lê `concorde` e também o preserva. `app/ponto/services/cartorio.py:150`, `app/ponto/services/cartorio.py:1515`, `app/ponto/services/cartorio.py:1519`, `app/escala/models.py:1635`, `app/chamados/reconciliador.py:1623`, `app/ponto/services/lastro.py:170`, `app/ponto/services/lastro.py:424`, `app/chamados/reconciliador.py:1139`, `app/chamados/reconciliador.py:302`, `app/chamados/catalogo/premissa.py:58`, `app/chamados/catalogo/premissa.py:128`, `app/ponto/management/commands/supra_juiz.py:217`, `app/ponto/supra_juiz.py:603`.

Na variante de **folga reescrita**, há caminho de recuperação. A porta emite evento e o consumidor relavra a cobrança sem marcos antes de consultar o juiz. O defeito acima é a delegação ao evento para um dia comum em que o próprio filtro síncrono suprimiu o insumo da lavra. Execução ORM e ocorrência em produção [nao verificado]. `app/ponto/portas/celula.py:1013`, `app/chamados/reconciliador.py:1623`, `app/chamados/reconciliador.py:1640`, `app/ponto/services/cartorio.py:2165`.

### 4. REDs, relógio, custo e CATRACA

| Volta | O que o RED distingue |
|---|---|
| c13, dia do cartório e do comando | `cartorio_le_dia_do_contexto` e `comando_le_dia_do_contexto` trocam o dia entregue ao juiz. Os REDs conferem dia lido, estado e nota com retratador simulado. `cartorio_ignora_contexto_sem_fk` quebra o controle positivo do cartório no teste que também percorre o comando. `app/chamados/tests/e4b_c7_mutantes.py:211`, `app/chamados/tests/e4b_c7_mutantes.py:216`, `app/chamados/tests/e4b_c7_mutantes.py:223`, `app/ponto/tests/test_e4b_c5_sem_banco.py:570`, `app/ponto/tests/test_e4b_c5_sem_banco.py:612`. |
| c13, relógio do vigia e do detector | `vigia_lastro_perde_instante`, `consulta_do_gate_perde_instante`, `detector_perde_instante_na_chamada` e `detector_perde_instante_no_gate` mudam a classificação ou impedem o fecho simulado. Mordem a propagação do instante, com o gate simulado. O RED do detector também depende de três âncoras literais para extrair o trecho. `app/chamados/tests/e4b_c7_mutantes.py:232`, `app/chamados/tests/e4b_c7_mutantes.py:239`, `app/ponto/tests/test_e4b_c5_sem_banco.py:662`, `app/ponto/tests/test_e4b_c5_sem_banco.py:680`. |
| c14, carga da FK | `cartorio_prefetch_da_fk_em_select_separado` derruba a asserção de `select_related`. O agrupamento tem asserção de resultado. A escolha de JOIN é verificada por forma, com `Mock`, sem medir SQL. `app/chamados/tests/e4b_c7_mutantes.py:226`, `app/ponto/tests/test_e4b_c5_sem_banco.py:626`. |
| c15, dia só na FK | `cartorio_inclui_dia_so_na_fk` derruba a igualdade da lista síncrona. O teste prova a exclusão, e termina antes da lavra, da entrega do evento e do estado final. `app/chamados/tests/e4b_c7_mutantes.py:249`, `app/ponto/tests/test_e4b_c5_sem_banco.py:644`. |
| c16, CATRACA | O anexo muda cinco endereços B1, `171→172`, `276→277`, `205→206`, `202→195` e `1252/1411→1247/1406`, isto é, cinco **registros** com seis posições movidas. A medição estática na cópia conferiu endereços, identidades, critérios e totais de 9 pareadores e 80 derivações. A igualdade da catraca continua estrita. `app/core/medida_turno_do_par.py:448`, `app/core/tests/test_medida_turno_do_par.py:265`, `app/core/tests/test_medida_turno_do_par.py:300`, `app/core/tests/test_medida_turno_do_par.py:322`, `app/core/tests/test_medida_turno_do_par.py:555`, `app/core/tests/test_medida_turno_do_par.py:569`. |

Os REDs c13–c15 usam instante fixo. O golden congela o relógio duas vezes. A asserção textual do feriado cobre uma nota que o histórico exibe. Os fechos ordinários do cartório, do espelho e da entrada sincronizada ainda chamam o gate sem repassar o instante do leitor. `app/ponto/tests/test_e4b_c5_sem_banco.py:33`, `app/ponto/tests/test_e4b_c5_sem_banco.py:43`, `app/ponto/tests/test_e4b_c5_sem_banco.py:624`, `app/ponto/tests/test_o_outbox_celula.py:802`, `app/chamados/services/historico.py:84`, `app/ponto/services/cartorio.py:1606`, `app/ponto/services/triagem_batida.py:611`, `app/ponto/services/entrada_sincronizada.py:32`.

**Há N+1.** A FK vem em JOIN no cartório e em prefetch no comando. A conversa é carregada em lote no consumidor e no lote CSF do cartório, mas comando e vigia ainda consultam conversa por chamado elegível. O encerramento de dia no consumidor também pode recarregar turno e escala por candidato. Lastro e premissa morta consultam célula dentro dos laços, e a reentrega deduplica os pares antes de buscar cada célula separadamente. Contagem SQL dos caminhos completos [nao verificado]. `app/ponto/services/cartorio.py:148`, `app/ponto/management/commands/supra_juiz.py:172`, `app/chamados/reconciliador.py:1634`, `app/ponto/services/cartorio.py:1957`, `app/ponto/supra_juiz.py:622`, `app/ponto/supra_juiz.py:712`, `app/ponto/turnos.py:2112`, `app/ponto/services/lastro.py:335`, `app/ponto/services/lastro.py:423`, `app/chamados/reconciliador.py:1716`, `app/chamados/models.py:3852`.

### 5. Leitores fora do diff

- **Fechadores e vigias com migração pendente.** `detectar_intervalo_ausente` chama o gate comum sem consultar CSF, inclusive na simulação do `--alarme` agendado. `reconciliar_grade` preserva a retratação por `--apply`, com premissa e texto próprios, e roda sem essa flag na configuração. O vigia `reconciliar_chamados` simula a premissa morta sem o novo ramo CSF. O vigia de absolvição e a semeadura ainda partem do universo de turnos. `app/ponto/management/commands/detectar_intervalo_ausente.py:133`, `app/config/crons.py:491`, `app/ponto/management/commands/reconciliar_grade.py:298`, `app/config/crons.py:462`, `app/chamados/management/commands/reconciliar_chamados.py:76`, `app/chamados/reconciliador.py:1368`, `app/chamados/reconciliador.py:1442`, `app/chamados/reconciliador.py:1462`.
- **Fio e reentrega.** O receiver de save, a devolução, a validação e o registrador de decisões usam a captura ampliada. A costura comum já usa o helper. No ramo `religar_celula`, a foto anterior ainda guarda somente o par da pergunta, o que pode omitir a célula do antigo destino quando ele muda no mesmo ato. `app/chamados/signals.py:275`, `app/chamados/services/disputa_emissao.py:1686`, `app/chamados/services/validacao.py:484`, `app/chamados/models.py:5118`, `app/chamados/services/fio.py:1123`, `app/chamados/services/fio.py:1173`.
- **APIs, ato humano e ausência.** As duas APIs chegam pela entrada sincronizada, cujo C8 já seleciona o dia forte. `declarar_dia` e o aceite de folga continuam usando a porta com o parâmetro opcional. Os receivers de ausência recebem o `save` conjunto. `app/api/views.py:801`, `app/api/views_core.py:793`, `app/ponto/services/entrada_sincronizada.py:29`, `app/chamados/juizes.py:2394`, `app/ponto/services/declarar_dia.py:206`, `app/chamados/services/validacao.py:577`, `app/ponto/signals.py:149`, `app/ponto/signals.py:281`.
- **Folha, placar e documentação.** A folha lê veredito principal e `chamados_acusadores`. O placar continua extraindo `(a2)` com a frase preservada pelo comando. `JUIZES.md` ainda descreve a guarda como exclusiva dos pais. O contador `pais_segurados_pela_conversa` também ficou sem filtro de categoria após a ampliação de quem pode gravar a mesma recusa. Leitor de produção desse contador [nao verificado]. `app/folha/export.py:1366`, `app/folha/export.py:1410`, `bin/placar_code.sh:115`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:62`, `app/docs/JUIZES.md:113`, `app/chamados/juizes.py:2738`, `app/chamados/models.py:739`.

O dado fornecido relata **43/43 mutantes mortos** e **18.984 testes, 15 erros `CronNaoCabe` e zero falhas**. O código confirma a expiração da marca em 04/12. Logs brutos, resultados individuais dos mutantes, identidade Git do HEAD, merge-base e incidência em produção [nao verificado]. `app/core/tests/marca_cron15.py:27`, `app/core/tests/marca_cron15.py:60`.

_10646 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
